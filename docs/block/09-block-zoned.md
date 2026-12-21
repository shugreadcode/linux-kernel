# 09 Zoned 块设备:zone 模型、管理命令与 zone write plugging

> **对应源码**:`block/blk-zoned.c`、`include/uapi/linux/blkzoned.h`、`include/linux/blkdev.h`(`struct gendisk` 的 zone 字段、`queue_limits` 的 zoned 字段、内联访问器)、`include/linux/blk_types.h`、`include/linux/blk-mq.h`、`block/blk-settings.c`、`block/blk-core.c`、`block/blk-merge.c`、`block/blk-mq.c`、`block/ioctl.c`、`block/blk-sysfs.c`、`block/blk-mq-debugfs.c`、`block/blk.h`
> **内核版本**:v7.3.9

> 说明:本版本的 `struct blk_zone` 定义在 `include/uapi/linux/blkzoned.h`,内核侧没有 `include/linux/blkzoned.h`;下文行号均已对 v7.3.9 源码核实。

## 1. 概述

SMR(Shingled Magnetic Recording,叠瓦式磁记录)硬盘与 ZNS(Zoned Namespace,NVMe 规范中的 zoned 命名空间)把地址空间切成等大的 **zone**:conventional zone 可随机写;sequential zone 只能从 **write pointer(WP,写指针)** 处开始按顺序写,写满为止;设备还限制同时处于 open/active 状态的 zone 数量。用户态与文件系统靠 *Report Zones* 查询 WP、靠 *Reset/Open/Close/Finish Zone* 管理 zone 状态、靠 *Zone Append*(设备自行决定写入位置并把位置返回给调用者)避免"先查 WP 再写"的竞态。

块层的 zoned 支持集中在 `block/blk-zoned.c`,做三件事:

1. **zone 模型与缓存**:驱动探测时调用 `block/blk-zoned.c:2325(blk_revalidate_disk_zones)` 报告全部 zone,校验 zone size / capacity / 状态,把每个 zone 的状态压缩成 1 字节缓存到 `disk->zones_cond`;
2. **用户态接口**:`BLKREPORTZONE`/`BLKREPORTZONEV2`/`BLKRESETZONE`/`BLKOPENZONE`/`BLKCLOSEZONE`/`BLKFINISHZONE` ioctl、`/sys/block/<dev>/queue/*` 属性、tracepoint 与 debugfs;
3. **zone write plugging(本篇重点)**:为每个正在被写的 sequential zone 维护一个 `struct blk_zone_wplug`,保证同一 zone 同时只有一个写在途、其余写 bio 排队等待;同时在块层跟踪 WP,从而在不支持 Zone Append 的设备(SCSI ZBC 的 SMR 盘、zloop、null_blk、dm 等)上**模拟** Zone Append。

入口分布:`block/blk-core.c:817(submit_bio_noacct)` 对 Zone Append 做合法性检查;`block/blk-mq.c:3115(blk_mq_submit_bio)` 在切分、合并之后调用 `block/blk-zoned.c:1589(blk_zone_plug_bio)` 决定"放行"还是"排队";完成路径从 `block/bio.c:1909(bio_endio)` 与 `block/blk-mq.c:802(blk_mq_finish_request)` 回到 `blk-zoned.c`。驱动侧只需设置 limits 并调用 revalidate,代表有 `drivers/nvme/host/zns.c:108(nvme_update_zone_info)` 与 `drivers/scsi/sd_zbc.c:594(sd_zbc_read_zones)`。

## 2. 关键数据结构

### 2.1 zone 模型:`struct blk_zone`、类型与状态

`include/uapi/linux/blkzoned.h:129(struct blk_zone)`(64 字节,与 ZBC/ZAC/ZNS 的 zone descriptor 对齐):

```c
struct blk_zone {
	__u64	start;		/* Zone start sector */
	__u64	len;		/* Zone length in number of sectors */
	__u64	wp;		/* Zone write pointer position */
	__u8	type;		/* Zone type */
	__u8	cond;		/* Zone condition */
	__u8	non_seq;	/* Non-sequential write resources active */
	__u8	reset;		/* Reset write pointer recommended */
	__u8	resv[4];
	__u64	capacity;	/* Zone capacity in number of sectors */
	__u8	reserved[24];
};
```

- `start`/`len`/`wp`/`capacity` 一律以 512B 扇区为单位,与设备逻辑块大小无关;`wp == ULLONG_MAX` 表示 WP 无效(conventional / 只读 / 离线 / 已满)。
- **`zone_capacity` vs `zone_size`**:`len` 是 zone 大小,即地址空间步长(等于 `lim->chunk_sectors`);`capacity` 是可用容量。ZNS 允许 `capacity < len`(zone 尾部保留),块层用 `disk->zone_capacity` / `last_zone_capacity` 分别记录普通 zone 与最后一个(可能更小)zone 的容量,`block/blk-zoned.c:495(disk_zone_wplug_is_full)` 以 `wp_offset >= capacity` 判满,而不是 zone size。
- `type`(`enum blk_zone_type`,include/uapi/linux/blkzoned.h:32):`BLK_ZONE_TYPE_CONVENTIONAL`(0x1,无 WP)、`BLK_ZONE_TYPE_SEQWRITE_REQ`(0x2,必须顺序写)、`BLK_ZONE_TYPE_SEQWRITE_PREF`(0x3,host-aware)。revalidate 时 `block/blk-zoned.c:2243(blk_revalidate_zone_cb)` 把 0x3 视为非法——块层只支持 host-managed 模型。
- `cond`(`enum blk_zone_cond`,include/uapi/linux/blkzoned.h:74),对应 ZBC/ZAC 的 ZC1–ZC7:`NOT_WP`(0x0,conventional)、`EMPTY`(0x1,WP == start)、`IMP_OPEN`(0x2,写入后隐式打开,占 open 与 active 资源)、`EXP_OPEN`(0x3,OPEN ZONE 命令显式打开)、`CLOSED`(0x4,关闭,WP 不变,只占 active 资源)、`READONLY`(0xD)、`FULL`(0xE,WP == start + capacity)、`OFFLINE`(0xF);`ACTIVE`(0xFF)只用于缓存报告,是 IMP_OPEN/EXP_OPEN/CLOSED 的合称(include/uapi/linux/blkzoned.h:84)。
- open/active 限制通过 `max_open_zones` / `max_active_zones`(include/linux/blkdev.h:429)暴露;超出时驱动返回 `include/linux/blk_types.h:144(BLK_STS_ZONE_OPEN_RESOURCE)`(映射为 `-ETOOMANYREFS`)或 `include/linux/blk_types.h:153(BLK_STS_ZONE_ACTIVE_RESOURCE)`(`-EOVERFLOW`)。

**`zones_cond` 缓存编码**:`block/blk-zoned.c:138(blk_zone_set_cond)` 把设备报告的 cond 写入 `disk->zones_cond[zno]` 时做了一层有损压缩:

```c
	switch (cond) {
	case BLK_ZONE_COND_IMP_OPEN:
	case BLK_ZONE_COND_EXP_OPEN:
	case BLK_ZONE_COND_CLOSED:
		zones_cond[zno] = BLK_ZONE_COND_ACTIVE;
		return;
	case BLK_ZONE_COND_NOT_WP:
	case BLK_ZONE_COND_EMPTY:
	case BLK_ZONE_COND_FULL:
	case BLK_ZONE_COND_OFFLINE:
	case BLK_ZONE_COND_READONLY:
	default:
		zones_cond[zno] = cond;
		return;
	}
```

解释:块层无法区分一个 zone 是隐式 open、显式 open 还是 closed(用户随时可能发 OPEN/CLOSE 命令),因此把三者统一缓存为 `ACTIVE`;EMPTY/FULL 则由块层根据 WP 推断,NOT_WP/READONLY/OFFLINE 永不改变。`block/blk-zoned.c:161(disk_zone_set_cond)` 在 RCU 读侧更新单个 zone,并跳过这三种"永不变"的 zone。`block/blk-zoned.c:196(bdev_zone_is_seq)` 就是用 `zones_cond[zno] != BLK_ZONE_COND_NOT_WP` 判断扇区是否落在 sequential zone——这是写路径上最频繁的查询,因此查 RCU 数组而不是向设备发 Report Zones。

### 2.2 `struct blk_zone_wplug`:每个 zone 的写插头

`block/blk-zoned.c:67(struct blk_zone_wplug)`:

```c
struct blk_zone_wplug {
	struct hlist_node	node;		/* 挂入 disk->zone_wplugs_hash 桶 */
	struct list_head	entry;		/* 挂入 disk->zone_wplugs_list(QD1 模式) */
	struct bio_list		bio_list;	/* 排队等待的写 bio */
	struct work_struct	bio_work;	/* 异步下发排队 bio 的工作项 */
	struct rcu_head		rcu_head;	/* RCU 延迟释放 */
	struct gendisk		*disk;
	spinlock_t		lock;
	refcount_t		ref;
	unsigned int		flags;
	unsigned int		zone_no;
	unsigned int		wp_offset;	/* WP 相对 zone 起点的 512B 扇区数 */
	enum blk_zone_cond	cond;
};
```

- `flags`(block/blk-zoned.c:115):`BLK_ZONE_WPLUG_PLUGGED`(bit 0,zone 当前被"插住"——有写在途或 `bio_list` 非空)、`BLK_ZONE_WPLUG_NEED_WP_UPDATE`(bit 1,写错误后丢失 WP 位置,需用户 Report/Reset/Finish 恢复)、`BLK_ZONE_WPLUG_DEAD`(bit 2,zone 已满或被 reset/finish,hash 引用已放下,最后一个引用释放时摘链)。
- `ref`:wplug 被 hash 期间至少为 1("hash 引用",由 `block/blk-zoned.c:616(disk_mark_zone_wplug_dead)` 释放);每个排队/在途 bio、每个关联 request、每个挂起的工作项或链表项各持 1 个引用(详见 §3.6)。
- `wp_offset`:块层自己维护的 WP,`block/blk-zoned.c:1366(blk_zone_wplug_prepare_bio)` 用它校验顺序写并把模拟的 Zone Append 转成普通写。
- `cond`:供缓存报告使用的粗粒度状态,只取 `EMPTY`/`ACTIVE`/`FULL`(`block/blk-zoned.c:761(disk_zone_wplug_update_cond)`)。
- 生命周期:从内存池 `disk->zone_wplugs_pool` 分配,经 `call_rcu` 后归还(`block/blk-zoned.c:577(disk_free_zone_wplug_rcu)`),因为 `block/blk-zoned.c:546(disk_get_hashed_zone_wplug)` 在 RCU 读侧无锁遍历 hash 链表。

### 2.3 `struct gendisk` 与 `queue_limits` 的 zoned 字段

`include/linux/blkdev.h:144(struct gendisk)` 的 `CONFIG_BLK_DEV_ZONED` 块(include/linux/blkdev.h:191 起)与 `include/linux/blkdev.h:380(struct queue_limits)` 中相关字段("位置"列省略了 `include/linux/blkdev.h` 前缀):

| 字段 | 位置 | 含义 |
| ---- | ---- | ---- |
| `gendisk.nr_zones` / `zone_capacity` / `last_zone_capacity` | :198–:200 | zone 总数(含 conventional);普通 zone / 最后一个 zone 的可用容量(扇区) |
| `gendisk.zones_cond`(`u8 __rcu *`) | :201 | 每 zone 1 字节的状态缓存;revalidate 时整体替换(`block/blk-zoned.c:1966(disk_set_zones_cond_array)`) |
| `gendisk.zone_wplugs_hash_bits` / `zone_wplugs_hash` / `zone_wplugs_hash_lock` / `nr_zone_wplugs` | :202–:206 | wplug hash 表:`1 << bits` 个 `hlist_head`、桶锁、当前 wplug 数(快速判空) |
| `gendisk.zone_wplugs_pool` / `zone_wplugs_wq` | :205 / :207 | `blk_zone_wplug` 内存池(大小 = max(open, active) 限值,无限制时为 128);非 QD1 模式执行 `bio_work` 的工作队列 |
| `gendisk.zone_wplugs_list` / `zone_wplugs_list_lock` / `zone_wplugs_worker` / `zone_wplugs_worker_bio_done` | :208–:211 | QD1 模式:有待处理 wplug 的链表 + 每盘一个 kthread + 完成量 |
| `GD_ZONE_APPEND_USED`(`gendisk.state` 位) | :176 | 盘上是否用过原生 Zone Append;用过之后块层的 WP 跟踪不可靠,缓存报告要回退(§3.2) |
| `limits.features & BLK_FEAT_ZONED` | :345 | 设备是 zoned;`include/linux/blkdev.h:748(blk_queue_is_zoned)` 即检查此位,可随 stacking 继承 |
| `limits.chunk_sectors` | :388 | **zone 大小**(扇区),必须是 2 的幂;同时是普通写的切分边界(`block/blk-merge.c:208(blk_boundary_sectors)`) |
| `limits.max_hw_zone_append_sectors` / `max_zone_append_sectors` | :406 / :407 | 硬件 Zone Append 上限 / 生效上限;前者为 0 表示设备不支持,由块层模拟(`include/linux/blkdev.h:1280(queue_emulates_zone_append)`) |
| `limits.zone_write_granularity` | :410 | 写粒度(字节),ZBC 要求等于物理块大小;块层保证 ≥ 逻辑块大小 |
| `limits.max_open_zones` / `max_active_zones` | :429 / :430 | 设备资源上限,0 表示无限制 |

`QUEUE_FLAG_ZONED_QD1_WRITES`(include/linux/blkdev.h:681;`blk_queue_zoned_qd1_writes()` 在 :719):"QD=1 写"模式,见 §3.7。

### 2.4 bio / request 上的标记与操作码

| 标记 | 位置 | 含义 |
| ---- | ---- | ---- |
| `REQ_OP_ZONE_APPEND` / `OPEN` / `CLOSE` / `FINISH` / `RESET` / `RESET_ALL` | include/linux/blk_types.h:360 起 | zoned 操作码;`include/linux/blk_types.h:493(op_is_zone_mgmt)` 识别后五个 |
| `BIO_ZONE_WRITE_PLUGGING` | include/linux/blk_types.h:323 | bio 已经过 wplug 处理(排队或放行),持有一个 wplug 引用 |
| `BIO_EMULATES_ZONE_APPEND` | include/linux/blk_types.h:324 | 此 bio 原本是 Zone Append,已被改写为普通写;完成时恢复操作码 |
| `bio->__bi_nr_segments` | include/linux/blk_types.h:243 | 复用 poll cookie 字段,保存排队 bio 的段数,释放时直接建 request |
| `RQF_ZONE_WRITE_PLUGGING` | include/linux/blk-mq.h:84 | request 持有 wplug 引用,完成时需走 `blk_zone_write_plug_finish_request()` |

## 3. 核心流程

### 3.1 初始化:limits 设置与 `blk_revalidate_disk_zones()`

驱动设置 limits 时只需做两件事:`lim->features |= BLK_FEAT_ZONED`,并把 zone 大小写进 `lim->chunk_sectors`。`block/blk-settings.c:346(blk_validate_limits)` 末尾调用 `block/blk-settings.c:88(blk_validate_zoned_limits)` 做校验(规则见 §4.8)。然后驱动在容量确定后调用 `block/blk-zoned.c:2325(blk_revalidate_disk_zones)`:

```mermaid
sequenceDiagram
    participant Drv as 驱动(sd_zbc / nvme / zloop / null_blk …)
    participant RV as blk_revalidate_disk_zones
    participant Res as disk_revalidate_zone_resources
    participant CB as blk_revalidate_zone_cb
    participant Upd as disk_update_zone_resources
    Drv->>RV: blk_revalidate_disk_zones(disk)
    RV->>RV: 校验 chunk_sectors 非零且为 2 的幂
    RV->>Res: nr_zones = DIV_ROUND_UP(capacity, chunk_sectors)<br/>kzalloc(zones_cond);首次调用时分配 hash / mempool / wq / kthread
    RV->>Drv: fops->report_zones(disk, 0, UINT_MAX, rep_args)
    loop 对设备报告的每个 zone
        Drv-->>CB: 回调(驱动通常经 disk_report_zone())
        CB->>CB: 检查 gap、len == zone size、capacity、cond 与 type 一致性
        CB->>CB: blk_zone_set_cond() 写缓存;seq zone 非空非满则预建 wplug
    end
    RV->>Upd: 冻结队列 → 发布 nr_zones / zone_capacity / zones_cond,resize mempool,修正 limits
```

要点:

1. **zone size 必须是 2 的幂**——`include/linux/blkdev.h:754(disk_zone_no)` 用移位算 zone 号,`include/linux/blkdev.h:1454(bdev_zone_start)` 用掩码取 zone 起点。
2. `block/blk-zoned.c:2017(disk_revalidate_zone_resources)` 先分配 `nr_zones` 字节的 `zones_cond`;`block/blk-zoned.c:82(disk_need_zone_resources)` 决定是否需要 wplug 资源:**所有 blk-mq 设备**以及**需要模拟 Zone Append 的 BIO-based 设备**需要;不需要模拟的 BIO-based 驱动(如普通 dm)自己负责顺序写,不分配。`block/blk-zoned.c:1872(disk_alloc_zone_resources)` 建立桶数为 `1 << min(ilog2(pool_size)+1, 9)` 的 hash(`BLK_ZONE_WPLUG_MAX_HASH_BITS`),内存池大小为 max(open, active) 限值,否则 128(`BLK_ZONE_WPLUG_DEFAULT_POOL_SIZE`),同时创建 wq 与 kthread。报告过程处于 `memalloc_noio_save()`,保证不会递归触发 I/O。
3. `block/blk-zoned.c:2243(blk_revalidate_zone_cb)` 对每个 zone 做几何校验:`start` 必须等于预期(无洞)、非末 zone 的 `len` 必须等于 `chunk_sectors`、`capacity` 在 `(0, len]` 内;`block/blk-zoned.c:2134(blk_revalidate_zone_cond)` 检查 cond 与 type 匹配并拒绝 `SEQWRITE_PREF`;`block/blk-zoned.c:2178(blk_revalidate_conv_zone)` 要求 conventional zone 的 `capacity == len`;`block/blk-zoned.c:2197(blk_revalidate_seq_zone)` 要求所有非末 seq zone 容量一致,并对"非空且未满"的 seq zone 预建 wplug(仅当有 hash 时),这样后续写同一 zone 的 bio 才能与已有 WP 对上。
4. `block/blk-zoned.c:2063(disk_update_zone_resources)` 在 `blk_mq_freeze_queue()` 下一次性发布 `nr_zones`、`zone_capacity`、`last_zone_capacity`,用 `rcu_replace_pointer` 换入新的 `zones_cond`;若设备报告的 open/active 限值 ≥ 顺序 zone 数则清零(视为无限制),并把内存池 resize 到新限值。失败则 `block/blk-zoned.c:1978(disk_free_zone_resources)` 释放全部资源。
5. 再次调用(例如 NVMe 命名空间重新扫描,`drivers/nvme/host/core.c:2403(nvme_update_ns_info_block)`)时 hash/wq/kthread 复用,`block/blk-zoned.c:819(disk_zone_wplug_sync_wp_offset)` 把设备报告的真实 WP 同步回已有 wplug。

### 3.2 zone 报告:真实路径与缓存路径

- **真实报告**:`block/blk-zoned.c:261(blkdev_report_zones)` → `block/blk-zoned.c:227(blkdev_do_report_zones)` → `disk->fops->report_zones()`(include/linux/blkdev.h:1590)。驱动对每个 zone 调用 `block/blk-zoned.c:853(disk_report_zone)`:先用 `disk_zone_wplug_sync_wp_offset()` 修正带 `NEED_WP_UPDATE` 的 wplug,再调用用户回调。
- **缓存报告**(`BLKREPORTZONEV2` + `BLK_ZONE_REP_CACHED`,`enum blk_zone_report_flags` 在 include/uapi/linux/blkzoned.h:99):`block/blk-zoned.c:1043(blkdev_report_zones_cached)` 逐 zone 调用 `block/blk-zoned.c:936(blkdev_get_zone_info)`,不发任何设备命令:从 `zones_cond` 取 cond、从 `disk->zone_capacity` 取容量;若有 wplug 再用锁内快照的 `zwplug->cond` / `wp_offset` 填 `wp`;没有 wplug 则按 cond 推断 WP(EMPTY → start,FULL → `ULLONG_MAX`)。
- 何时可以缓存由 `block/blk-zoned.c:914(blkdev_has_cached_report_zones)` 决定:设备需要 zone 资源,且(模拟 Zone Append,或从未用过原生 Zone Append)。否则——以及遇到 `NEED_WP_UPDATE` 的 wplug 时——走 `block/blk-zoned.c:890(blkdev_report_zone_fallback)`,并把 IMP_OPEN/EXP_OPEN/CLOSED 折叠成 `ACTIVE` 返回,保证接口语义一致。

### 3.3 zone 管理命令:`blkdev_zone_mgmt()`

`block/blk-zoned.c:452(blkdev_zone_mgmt_ioctl)` 要求 `BLK_OPEN_WRITE` 权限,把 ioctl 翻译成操作码后调用 `block/blk-zoned.c:297(blkdev_zone_mgmt)`;`BLKRESETZONE` 先经 `block/blk-zoned.c:420(blkdev_reset_zone)` 持有 inode 锁与 invalidate 锁、调用 `truncate_bdev_range()` 使页缓存失效,再 reset。

`blkdev_zone_mgmt()` 的逻辑:

1. 检查 zoned、非只读、`op_is_zone_mgmt(op)`、范围 `(sector, sector + nr_sectors]` 在容量内且起止都对齐 zone 起点(末尾允许等于容量末尾以兼容更小的末 zone)。
2. `REQ_OP_ZONE_RESET` 且范围覆盖全盘 → `block/blk-zoned.c:273(blkdev_zone_reset_all)` 发一个 `REQ_OP_ZONE_RESET_ALL` bio。
3. 否则用 `blk_next_bio()` 链式地为**每个 zone** 分配一个 bio(`bi_sector` = zone 起点,`REQ_SYNC`),最后一次性 `submit_bio_wait()`。
4. 完成时 `block/blk-zoned.c:1169(blk_zone_mgmt_bio_endio)`(由 `block/blk.h:561(blk_zone_bio_endio)` 调用)更新缓存:Reset 把 wplug 的 `wp_offset` 置 0(无 wplug 则 cond 置 EMPTY),Finish 置为 zone 大小(→ FULL),Reset All 遍历 hash 中全部 wplug 并清空 cond 数组、清除 `GD_ZONE_APPEND_USED`。`block/blk-zoned.c:780(disk_zone_wplug_set_wp_offset)` 同时 **abort 该 zone 所有排队的 bio**——reset/finish 时仍有写在途本来就是非法用法。
5. 写零(`blkdev_issue_zeroout()`)在硬件不支持写零 offload 时,首次失败的写零可能已推进 WP,`block/blk-zoned.c:2416(blk_zone_issue_zeroout)` 先用 Report Zones 修正 wplug,再用普通写重试。

### 3.4 写路径:zone write plugging 的决策

```mermaid
flowchart TD
    A["blk_mq_submit_bio"] --> B{"bio_zone_write_plugging?"}
    B -- "是:从 wplug 释放的 bio" --> R["直接建 request"]
    B -- 否 --> S["__bio_split_to_limits:按 chunk_sectors 切到 zone 边界"]
    S --> M["blk_mq_attempt_bio_merge"]
    M -- "后向合并进在途 request" --> MM["blk_zone_write_plug_bio_merged:取 wplug 引用,wp_offset += bio 长度"]
    M -- 未合并 --> N{"bio_needs_zone_write_plugging?"}
    N -- 否 --> R
    N -- 是 --> P["blk_zone_plug_bio"]
    P -- "原生 Zone Append" --> NA["blk_zone_wplug_handle_native_zone_append:置 GD_ZONE_APPEND_USED,杀掉该 zone 的 wplug"]
    P -- "WRITE / WRITE_ZEROES / 模拟 APPEND" --> H["blk_zone_wplug_handle_write"]
    H -- "zone 空闲且非 QD1:返回 false" --> R
    H -- "zone 忙 / REQ_NOWAIT / QD1:返回 true" --> X["bio 挂入 zwplug->bio_list"]
    R --> I["blk_zone_write_plug_init_request:request 持引用,尝试把排队 bio 后向合并进来"]
```

逐步说明:

1. **切分与检查**:`block/blk-mq.c:3115(blk_mq_submit_bio)` 调用 `block/blk.h:443(__bio_split_to_limits)`,普通写走 `block/blk-merge.c:421(bio_split_rw)`,`block/blk-merge.c:229(get_max_io_size)` 通过 `block/blk-merge.c:208(blk_boundary_sectors)` 把 `chunk_sectors` 当作边界,因此 bio 永不跨 zone;Zone Append 走 `block/blk-merge.c:436(bio_split_zone_append)`,**不允许切分**(超过 `max_zone_append_sectors` 即以 `-EINVAL` 结束)。更早在 `submit_bio_noacct()` 中 `block/blk-core.c:640(blk_check_zone_append)` 要求 Zone Append 的扇区必须是 zone 起点、不跨 zone、不超过 `max_zone_append_sectors`,并加 `REQ_NOMERGE`。
2. **合并快路径**:`block/blk-mq.c:3027(blk_mq_attempt_bio_merge)` 先尝试 plug/scheduler 合并。若新写 bio 恰好接在某个带 `RQF_ZONE_WRITE_PLUGGING` 的在途 request 尾部,`block/blk-merge.c:941(bio_attempt_back_merge)` 调用 `block/blk-zoned.c:1265(blk_zone_write_plug_bio_merged)`:给 bio 打上 `BIO_ZONE_WRITE_PLUGGING`、取 wplug 引用、推进 `wp_offset`。连续写不会因为 wplug 的"忙"状态而排队。
3. **是否需要 plugging**:`include/linux/blkdev.h:881(bio_needs_zone_write_plugging)` 要求:盘有 wplug hash、`op_is_write()`、不是无数据的 flush bio、bio 尚未带 `BIO_ZONE_WRITE_PLUGGING`,且操作码是 APPEND/WRITE/WRITE_ZEROES/FINISH/RESET/RESET_ALL 之一(后三者进入 `blk_zone_plug_bio()` 后走 `default` 分支直接返回 false,不插;原生 Zone Append 走 `block/blk-zoned.c:1533(blk_zone_wplug_handle_native_zone_append)`,置 `GD_ZONE_APPEND_USED` 并杀掉该 zone 已有的 wplug)。
4. **`blk_zone_wplug_handle_write()`**(block/blk-zoned.c:1423) 是核心决策(详见 §4.4):跨 zone 的 bio(只可能来自 BIO-based 驱动)直接 `bio_io_error()`;conventional zone 的写不插(但 Zone Append 到 conventional zone 报错);`block/blk-zoned.c:667(disk_get_or_alloc_zone_wplug)` 查找/创建 wplug(创建时 `ref = 2`:hash 引用 + 调用者引用,`wp_offset` 取 `include/linux/blkdev.h:1460(bdev_offset_from_zone_start)`);若 wplug 已 DEAD 且不是"刚 reset 完又来新写"的假阳性(`block/blk-zoned.c:626(disk_check_zone_wplug_dead)`),说明用户在向满 zone 写或未同步 reset,报 EIO;给 bio 打上 `BIO_ZONE_WRITE_PLUGGING`;`REQ_NOWAIT` 的 bio、QD1 模式、或 zone 已 `PLUGGED` → 挂入 `bio_list`;否则 `blk_zone_wplug_prepare_bio()` 校验并推进 WP、置 `PLUGGED`,返回 false 放行。
5. **放行的 bio 建完 request 后**调用 `block/blk-zoned.c:1304(blk_zone_write_plug_init_request)`:置 `RQF_ZONE_WRITE_PLUGGING` 并持引用(`blk_queue_nomerges()` 时到此为止);然后在锁内把 `bio_list` 头部**连续**的排队 bio 尝试 `bio_attempt_back_merge()` 进本 request(每合并一个就推进 `wp_offset`、释放其队列引用),减少 request 数量。

### 3.5 完成路径:解锁下一个写

```mermaid
flowchart LR
    subgraph request 完成
        F["blk_mq_finish_request"] --> ZF["blk_zone_finish_request"] --> FR["blk_zone_write_plug_finish_request"]
    end
    subgraph bio 完成
        E["bio_endio"] --> ZB["blk_zone_bio_endio"] --> BE["blk_zone_write_plug_bio_endio"]
    end
    FR --> U["disk_zone_wplug_unplug_bio"]
    BE -- "仅 BIO-based 驱动" --> U
    U -->|"bio_list 非空"| W["queue_work:zone_wplugs_wq"]
    U -- QD1 模式 --> C["complete:zone_wplugs_worker_bio_done"]
    U -- "wp_offset == 0 或已满" --> D["disk_mark_zone_wplug_dead"]
    W --> WK["blk_zone_wplug_bio_work"] --> SB["disk_zone_wplug_submit_bio"]
    C --> K["zone_wplugs_worker kthread"] --> SB
    SB --> SM["blk_mq_submit_bio / fops->submit_bio"]
```

- `block/bio.c:1909(bio_endio)` → `block/blk.h:561(blk_zone_bio_endio)`:zone 管理 bio 走 `blk_zone_mgmt_bio_endio()`;带 `BIO_ZONE_WRITE_PLUGGING` 的走 `block/blk-zoned.c:1669(blk_zone_write_plug_bio_endio)`:清标志、若是模拟 Append 则恢复 `REQ_OP_ZONE_APPEND`、失败则 `block/blk-zoned.c:726(disk_zone_wplug_abort)` 丢弃同 zone 所有排队 bio 并置 `NEED_WP_UPDATE`;放下 bio 持有的引用;**BIO-based 设备**没有 request 完成钩子,在这里直接 `disk_zone_wplug_unplug_bio()`。
- blk-mq 设备在 `block/blk-mq.c:802(blk_mq_finish_request)` 中经 `block/blk.h:585(blk_zone_finish_request)` → `block/blk-zoned.c:1718(blk_zone_write_plug_finish_request)`:放下 request 的引用,再 `block/blk-zoned.c:1629(disk_zone_wplug_unplug_bio)`:`bio_list` 空则清 `PLUGGED`;QD1 模式唤醒 kthread,否则若有排队 bio 则 `block/blk-zoned.c:1190(disk_zone_wplug_schedule_work)` 挂 `bio_work`;若 WP 回到 0(reset)或 zone 已满则标记 DEAD。
- `block/blk-zoned.c:651(blk_zone_wplug_bio_work)` → `block/blk-zoned.c:1741(disk_zone_wplug_submit_bio)`:弹出队首 bio → `blk_zone_wplug_prepare_bio()` 推进 WP → `blk_mq_submit_bio()`(此时 bio 已带 `BIO_ZONE_WRITE_PLUGGING`,走 `new_request` 快路径)或 `fops->submit_bio()`,然后放下工作项引用。
- **Zone Append 实际写入位置的回写**:驱动在完成时填好真实 `rq->__sector`,`block/blk-zoned.c:1655(blk_zone_append_update_request_bio)` 在 `block/blk-mq.c:905(blk_complete_request)`/`block/blk-mq.c:974(blk_update_request)` 中被调用,把 `bio->bi_iter.bi_sector` 改成实际写入扇区;模拟 Append 时该值即 zone 起点 + 发出时的 `wp_offset`。

### 3.6 wplug 的生命周期与引用计数

```text
 disk_get_or_alloc_zone_wplug(ref = 2:hash 引用 + 调用者引用)
        │
        ▼
 ┌──────────────────┐   新写到达且 wp_offset == 0、bio_list 空
 │ LIVE(hash 中)    │◄──────────────────────────────┐
 └──────────────────┘  (disk_check_zone_wplug_dead 复活)   │
        │                                                  │
        │  每个排队/在途 bio、关联 request、           │
        │  工作项/链表项各 +1,对应完成路径 -1          │
        ▼                                                  │
 zone 满 / reset / finish 完成路径 ──► disk_mark_zone_wplug_dead:置 DEAD,放下 hash 引用
        │
        ▼ 最后一个引用归零
 disk_free_zone_wplug:回写 zones_cond、hlist_del_rcu、call_rcu → mempool_free
```

- `block/blk-zoned.c:616(disk_mark_zone_wplug_dead)` 可被多次调用,只放一次 hash 引用。`block/blk-zoned.c:626(disk_check_zone_wplug_dead)` 处理竞态:reset 完成后 wplug 被标 DEAD,但 worker 还没放下最后一个引用,此时新写 bio 看到 DEAD——若 `wp_offset == 0 && bio_list` 空,则清 DEAD 并补回引用,视为复活。
- 盘移除/revalidate 失败:`block/blk-zoned.c:1978(disk_free_zone_resources)` 先 `kthread_stop()`、`drain_workqueue()`,再由 `block/blk-zoned.c:1933(disk_destroy_zone_wplugs_hash_table)` 把所有 wplug 标 DEAD 并等待 `rcu_barrier()` 后销毁内存池。`block/blk-zoned.c:1997(disk_release_zone_resources)` 在 `block/genhd.c:1280(disk_release)` 中调用,额外 `destroy_workqueue()`;wq 在 `disk_free_zone_resources()` 中只 drain 不销毁,是为了 revalidate 复用。初始化则在 `block/genhd.c:1454(__alloc_disk_node)` 中调用 `block/blk-zoned.c:1855(disk_init_zone_resources)` 完成。

### 3.7 QD=1 模式(`QUEUE_FLAG_ZONED_QD1_WRITES`)

SMR HDD(rotational)盘内缓存有限,多个 zone 并发写会触发盘内整理而严重抖动,因此需要"全盘同时只有一个写在途"。`block/blk-sysfs.c:950(blk_register_queue)` 对 blk-mq + rotational + zoned 设备默认打开该标志(block/blk-sysfs.c:981),用户可通过 `zoned_qd1_writes` 切换。该模式下:

- `blk_zone_wplug_handle_write()` 把**所有** seq zone 写 bio 入队,`block/blk-zoned.c:1210(disk_zone_wplug_add_bio)` 顺带把 wplug 挂到 `disk->zone_wplugs_list`,新入队的 wplug 唤醒 kthread;
- `block/blk-zoned.c:1806(disk_zone_wplugs_worker)` 每次取链表头一个 wplug,循环 `disk_zone_wplug_submit_bio()` 提交**一个** bio 后 `block/blk.h:102(blk_wait_io)` 等它完成(`disk_zone_wplug_unplug_bio()` 在此模式下 `complete()`),直到该 zone 没有排队 bio 再换下一个 zone;
- `disk_zone_wplug_schedule_work()` 在此模式下断言不使用(每 zone 的 `bio_work` 不再排队)。非 QD1 模式(ZNS SSD 等非旋转设备)各 zone 独立并行,只有同一 zone 内串行。

## 4. 关键代码走读

### 4.1 `blk_revalidate_disk_zones()`

`block/blk-zoned.c:2325(blk_revalidate_disk_zones)`(节选):

```c
	noio_flag = memalloc_noio_save();
	ret = disk_revalidate_zone_resources(disk, &args);
	if (ret) { /* ... */ }
	ret = disk->fops->report_zones(disk, 0, UINT_MAX, &rep_args);
	/* ... */
	memalloc_noio_restore(noio_flag);
	if (ret <= 0)
		goto free_resources;
	if (args.sector != capacity) {   /* 报告必须覆盖整个容量 */
		/* ... */
		goto free_resources;
	}
	ret = disk_update_zone_resources(disk, &args);
	if (ret)
		goto free_resources;
	return 0;
free_resources:
	kfree(args.zones_cond);
	memflags = blk_mq_freeze_queue(q);
	disk_free_zone_resources(disk);
	blk_mq_unfreeze_queue(q, memflags);
	return ret;
```

解释:进入前先要求 `blk_queue_is_zoned()`、容量非零、zone size 是 2 的幂(否则 `-ENODEV`)。`args.sector` 由回调每报告一个 zone 就加上其 `len`,结束后必须恰好等于容量,否则说明报告有洞或设备容量不一致。任何失败都回到 `free_resources`:释放全部资源并冻结队列后清空 `nr_zones`,让设备退化为不可用而不是带着错误元数据运行。

### 4.2 `blkdev_zone_mgmt()`:把范围展开成 bio 链

`block/blk-zoned.c:297(blkdev_zone_mgmt)`(节选):

```c
	/* ... 各种检查:zoned、非只读、op_is_zone_mgmt、范围、对齐 ... */
	/* 全盘 reset 用一条 RESET_ALL */
	if (op == REQ_OP_ZONE_RESET && sector == 0 && nr_sectors == capacity)
		return blkdev_zone_reset_all(bdev);

	while (sector < end_sector) {
		bio = blk_next_bio(bio, bdev, 0, op | REQ_SYNC, GFP_KERNEL);
		bio->bi_iter.bi_sector = sector;
		sector += zone_sectors;
		cond_resched();		/* 大盘可能有很多 zone */
	}

	trace_blkdev_zone_mgmt(bio, nr_sectors);
	ret = submit_bio_wait(bio);
	bio_put(bio);
	return ret;
```

解释:每个 zone 一个 bio,`blk_next_bio()` 把它们用 `bi_next` 串成链,`submit_bio_wait()` 一次提交整条链并同步等待;管理命令不携带数据,bio 以 0 页分配。管理命令不经过 wplug(由用户保证写完成后再 reset/finish),但它们的完成回调会更新 wplug 与缓存。

### 4.3 `blkdev_get_zone_info()`:不发命令拼出 zone 描述符

`block/blk-zoned.c:936(blkdev_get_zone_info)`(节选):

```c
	sector = bdev_zone_start(bdev, sector);
	if (!blkdev_has_cached_report_zones(bdev))
		return blkdev_report_zone_fallback(bdev, sector, zone);
	rcu_read_lock();
	zones_cond = rcu_dereference(disk->zones_cond);
	if (!disk->zone_wplugs_hash || !zones_cond) { /* ... 解锁并回退 ... */ }
	zone->cond = zones_cond[disk_zone_no(disk, sector)];
	rcu_read_unlock();
	zone->start = sector;
	zone->len = zone_sectors;
	/* conventional / 只读 / 离线 zone:无 WP,直接返回(略)*/
	zwplug = disk_get_zone_wplug(disk, sector);
	if (!zwplug) {
		if (zone->cond == BLK_ZONE_COND_FULL)
			zone->wp = ULLONG_MAX;
		else
			zone->wp = sector;
		return 0;
	}
	spin_lock_irqsave(&zwplug->lock, flags);
	if (zwplug->flags & BLK_ZONE_WPLUG_NEED_WP_UPDATE) { /* ... 解锁、放引用、回退 ... */ }
	zone->cond = zwplug->cond;
	zone->wp = sector + zwplug->wp_offset;
	spin_unlock_irqrestore(&zwplug->lock, flags);
	disk_put_zone_wplug(zwplug);
	return 0;
```

解释:"有 wplug 的 zone 一定非空且未满"(revalidate 只为这类 zone 预建;写满/reset 时标 DEAD 并最终释放),所以没有 wplug 时只需区分 FULL(`ULLONG_MAX`)与 EMPTY(`start`);有 wplug 则取锁内快照。`NEED_WP_UPDATE` 表示块层已不知道 WP,只能回退到真实报告。

### 4.4 `blk_zone_wplug_handle_write()`:放行还是排队

`block/blk-zoned.c:1423(blk_zone_wplug_handle_write)` 决策部分(节选,省略错误处理):

```c
	zwplug = disk_get_or_alloc_zone_wplug(disk, sector, gfp_mask);
	/* ... */
	spin_lock_irqsave(&zwplug->lock, flags);
	if (disk_check_zone_wplug_dead(zwplug)) { /* ... 放引用, bio_io_error ... */ }
	/* Indicate that this BIO is being handled using zone write plugging. */
	bio_set_flag(bio, BIO_ZONE_WRITE_PLUGGING);
	/* REQ_NOWAIT 的 bio 一律排队,避免放行后出现 BLK_STS_AGAIN */
	if (bio->bi_opf & REQ_NOWAIT) {
		bio->bi_opf &= ~REQ_NOWAIT;
		goto queue_bio;
	}
	/* rotational(QD1 模式)设备一律交给 kthread */
	if (blk_queue_zoned_qd1_writes(disk->queue))
		goto queue_bio;
	/* zone 已被占用:排队 */
	if (zwplug->flags & BLK_ZONE_WPLUG_PLUGGED)
		goto queue_bio;
	/* 校验顺序写 / 转换模拟 Append,并推进 WP */
	if (!blk_zone_wplug_prepare_bio(zwplug, bio)) { /* ... bio_io_error ... */ }
	/* 否则:占用 zone 并放行 */
	zwplug->flags |= BLK_ZONE_WPLUG_PLUGGED;
	spin_unlock_irqrestore(&zwplug->lock, flags);
	return false;
```

解释:返回 `false` 表示"zone 由本 bio 占用,调用者继续正常提交";`true` 表示"bio 已被接管(入队或已报错),调用者应退出"。`queue_bio` 标号处调用 `block/blk-zoned.c:1210(disk_zone_wplug_add_bio)` 入队,若此时 `PLUGGED` 尚未置位(典型情况:空闲 zone 收到 `REQ_NOWAIT` 写,或 QD1 模式下的任何写),必须在这里置位并 `wake_up_process(zone_wplugs_worker)` 或 `block/blk-zoned.c:1190(disk_zone_wplug_schedule_work)`,否则 bio 会永远滞留;已置位则说明有在途写,其完成路径负责推进。`disk_zone_wplug_add_bio()` 还做三件事:`percpu_ref_get(&q->q_usage_counter)`(供日后 `blk_mq_submit_bio()` 快路径复用,避免与队列冻结死锁)、`bio_clear_polled()`(排队期间轮询无意义)、把段数记入 `__bi_nr_segments`。

### 4.5 `blk_zone_wplug_prepare_bio()`:WP 跟踪与模拟 Zone Append

`block/blk-zoned.c:1366(blk_zone_wplug_prepare_bio)`(节选):

```c
	lockdep_assert_held(&zwplug->lock);
	/* 写错误后 WP 不可信:用户须先 Report / Reset / Finish */
	if (zwplug->flags & BLK_ZONE_WPLUG_NEED_WP_UPDATE)
		return false;
	/* 向满 zone 写必定失败,且会让 wp_offset 溢出 */
	if (disk_zone_wplug_is_full(disk, zwplug))
		return false;
	if (bio_op(bio) == REQ_OP_ZONE_APPEND) {
		/* 用普通写从当前 WP 开始;与原生 Append 一样禁止合并 */
		bio->bi_opf &= ~REQ_OP_MASK;
		bio->bi_opf |= REQ_OP_WRITE | REQ_NOMERGE;
		bio->bi_iter.bi_sector += zwplug->wp_offset;
		bio_set_flag(bio, BIO_EMULATES_ZONE_APPEND);
	} else {
		/* 非顺序写:起点必须等于 WP */
		if (bio_offset_from_zone_start(bio) != zwplug->wp_offset)
			return false;
	}
	/* Advance the zone write pointer offset. */
	zwplug->wp_offset += bio_sectors(bio);
	disk_zone_wplug_update_cond(disk, zwplug);
	return true;
```

解释:这就是块层版本的"WP 表"。普通写的 `bi_sector` 相对 zone 起点的偏移必须等于 `wp_offset`,否则 EIO——乱序写 sequential zone 在块层即被拒绝,而不是等设备报错。模拟 Append 把操作码改成 WRITE、扇区改为 zone 起点 + `wp_offset`、打上 `BIO_EMULATES_ZONE_APPEND`;完成后 `blk_zone_write_plug_bio_endio()` 恢复为 `REQ_OP_ZONE_APPEND`,而 `blk_zone_append_update_request_bio()` 已把实际扇区写回 `bi_iter.bi_sector`,上层(btrfs/f2fs 等)无需感知设备是否原生支持 Append。

### 4.6 `disk_zone_wplug_unplug_bio()` 与 `disk_zone_wplug_submit_bio()`

`block/blk-zoned.c:1629(disk_zone_wplug_unplug_bio)`:

```c
	spin_lock_irqsave(&zwplug->lock, flags);
	/*
	 * For rotational devices, signal the BIO completion to the zone write
	 * plug work. Otherwise, schedule submission of the next plugged BIO
	 * if we have one.
	 */
	if (bio_list_empty(&zwplug->bio_list))
		zwplug->flags &= ~BLK_ZONE_WPLUG_PLUGGED;
	if (blk_queue_zoned_qd1_writes(disk->queue))
		complete(&disk->zone_wplugs_worker_bio_done);
	else if (!bio_list_empty(&zwplug->bio_list))
		disk_zone_wplug_schedule_work(disk, zwplug);
	if (!zwplug->wp_offset || disk_zone_wplug_is_full(disk, zwplug))
		disk_mark_zone_wplug_dead(zwplug);
	spin_unlock_irqrestore(&zwplug->lock, flags);
```

解释:`unplug` 只在"在途 bio/request 完成"时调用,负责清 `PLUGGED`(无人排队时)、触发下一步、以及在 WP 回到 0 或 zone 满(按 `zone_capacity` 判断)时标 DEAD。

`disk_zone_wplug_submit_bio()`(block/blk-zoned.c:1741)则是"取出下一个":在锁内 `bio_list_pop()` 队首 bio(队列为空则清 `PLUGGED` 并返回 `false`),解锁后调用 `blk_zone_wplug_prepare_bio()` 推进 WP,准备失败的 bio 用 `blk_zone_wplug_bio_io_error()` 直接以错误完成并 `goto again` 取下一个;成功则按设备类型调用 `fops->submit_bio()`(之后 `blk_queue_exit()` 归还入队时借用的队列引用)或 `blk_mq_submit_bio()`(快路径复用该引用),QD1 模式下先 `reinit_completion()`,最后返回 `true`。每次只放一个 bio 保证 zone 内 QD=1;返回值告诉调用者"本次提交了一个 bio",QD1 worker 据此决定等待完成还是换 zone。

### 4.7 `disk_zone_wplugs_worker()`:QD1 模式的全盘写线程

`block/blk-zoned.c:1806(disk_zone_wplugs_worker)`(节选):

```c
	noio_flag = memalloc_noio_save();
	set_user_nice(current, MIN_NICE);
	set_freezable();
	for (;;) {
		set_current_state(TASK_INTERRUPTIBLE | TASK_FREEZABLE);
		zwplug = disk_get_zone_wplugs_work(disk);
		if (zwplug) {
			set_current_state(TASK_RUNNING);
			while (disk_zone_wplug_submit_bio(disk, zwplug))
				blk_wait_io(&disk->zone_wplugs_worker_bio_done);
			disk_put_zone_wplug(zwplug);	/* 放下链表项引用 */
			continue;
		}
		/* ... 空闲:try_to_freeze() / kthread_should_stop() / schedule() ... */
	}
```

解释:典型的 kthread 无锁轮询模式(先 `set_current_state` 再检查条件,避免丢失唤醒)。`block/blk-zoned.c:1792(disk_get_zone_wplugs_work)` 从 `zone_wplugs_list` 取头并摘链,`while` 保证把该 zone 的所有排队 bio 一个接一个(每个等完成)发完,再处理下一个 zone;线程以 `MIN_NICE` 运行且可冻结。这就是 SMR 盘"全盘写 QD=1"的实现。

### 4.8 `blk_validate_zoned_limits()` 与 `blk_check_zone_append()`

`block/blk-settings.c:88(blk_validate_zoned_limits)`(节选):

```c
	if (WARN_ON_ONCE(!IS_ENABLED(CONFIG_BLK_DEV_ZONED)))
		return -EINVAL;
	/* active 包含 open,open 上限不能大于 active 上限 */
	if (lim->max_active_zones &&
	    lim->max_open_zones > lim->max_active_zones)
		return -EINVAL;
	if (lim->zone_write_granularity < lim->logical_block_size)
		lim->zone_write_granularity = lim->logical_block_size;
	/* Append 大小受 zone size 与 max_hw_sectors 限制;无硬件支持则为 0 → 模拟 */
	lim->max_zone_append_sectors =
		min_not_zero(lim->max_hw_zone_append_sectors,
			min(lim->chunk_sectors, lim->max_hw_sectors));
	return 0;
```

解释:非 zoned 设备不得携带任何 zoned 限值(`max_open_zones`/`max_active_zones`/`zone_write_granularity`/`max_zone_append_sectors` 必须为 0,否则 `-EINVAL`);zoned 设备要求 `CONFIG_BLK_DEV_ZONED` 已启用。**zone size 必须为 2 的幂**这一检查不在这里,而在 `blk_revalidate_disk_zones()`——`chunk_sectors` 对非 zoned 设备也合法(RAID stripe);对 `virt_boundary_mask` 也没有 zoned 特有的要求。`block/blk-settings.c:786(blk_stack_limits)` 叠加 limits 时取 `zone_write_granularity` 的最大值,顶层非 zoned 时把 zoned 相关限值清零(block/blk-settings.c:929)。

`block/blk-core.c:640(blk_check_zone_append)` 在 `submit_bio_noacct()` 中执行:非 zoned 设备返回 `BLK_STS_NOTSUPP`;bio 扇区不是 zone 起点、长度超过 `chunk_sectors`(跨 zone)或超过 `max_zone_append_sectors`(会被切分)均返回 `BLK_STS_IOERR`;通过后加 `REQ_NOMERGE`。注意块层**不会**把 Zone Append 的 `bi_sector` 改写为 zone 起点,而是要求调用者填 zone 起点扇区;完成时 `bi_iter.bi_sector` 被替换为设备实际写入的扇区,调用者据此得到追加位置。

## 5. 配置与开关

### 5.1 Kconfig / Makefile

- `BLK_DEV_ZONED`(block/Kconfig:97):bool,开启后编入 `block/blk-zoned.o`(block/Makefile:33)。`struct gendisk` 的 zone 字段、`block/blk.h` 中的原型都在 `#ifdef CONFIG_BLK_DEV_ZONED` 内;关闭时 `bio_needs_zone_write_plugging()` / `blk_zone_plug_bio()` 等退化为内联空实现(include/linux/blkdev.h:948 起),zone ioctl 返回 `-ENOTTY`。
- 依赖它的 Kconfig:`ZONEFS_FS`(fs/zonefs/Kconfig:4)、`BLK_DEV_ZONED_LOOP`(drivers/block/Kconfig:358,即 zloop)、`DM_ZONED`(drivers/md/Kconfig:677);`XFS_RT` 默认跟随它(fs/xfs/Kconfig:108)。null_blk / virtio_blk / ublk 的 zoned 支持通过 `#ifdef` 或 `IS_ENABLED(CONFIG_BLK_DEV_ZONED)` 控制。

### 5.2 sysfs(`block/blk-sysfs.c`)

| 属性 | 模式 | show / store | 说明 |
| --- | --- | --- | --- |
| `/sys/block/<dev>/queue/zoned` | RO | `block/blk-sysfs.c:382(queue_zoned_show)` | 固定输出 `host-managed` 或 `none` |
| `.../nr_zones` | RO | `block/blk-sysfs.c:389(queue_nr_zones_show)` | `disk_nr_zones()` |
| `.../chunk_sectors` | RO | `block/blk-sysfs.c:625(queue_chunk_sectors)` | zone 大小(扇区) |
| `.../zone_append_max_bytes` | RO | `block/blk-sysfs.c:647(queue_max_zone_append_sectors)` | `max_zone_append_sectors` 换算为字节(模拟时为 `min(chunk_sectors, max_hw_sectors)`) |
| `.../zone_write_granularity` | RO | `block/blk-sysfs.c:648(queue_zone_write_granularity)` | 字节 |
| `.../max_open_zones` / `max_active_zones` | RO | `block/blk-sysfs.c:653(queue_max_open_zones)`/ `block/blk-sysfs.c:654(queue_max_active_zones)` | 0 = 无限制 |
| `.../zoned_qd1_writes` | RW | `block/blk-sysfs.c:394(queue_zoned_qd1_writes_show)`/ `block/blk-sysfs.c:400(queue_zoned_qd1_writes_store)` | QD1 模式开关;store 在 freeze + quiesce 队列后改 flag |

`block/blk-sysfs.c:815(queue_attr_visible)` 只对 zoned 设备暴露 `max_open_zones`、`max_active_zones`、`zoned_qd1_writes`;`nr_zones`、`chunk_sectors` 等始终存在(非 zoned 时为 0)。没有 `zone_capacity` 属性——容量要通过 `BLKREPORTZONE` 获取。

### 5.3 debugfs 与 tracepoint

- `/sys/kernel/debug/block/<dev>/zone_wplugs`(`CONFIG_BLK_DEBUG_FS`):`block/blk-mq-debugfs.c:155(blk_mq_debugfs_queue_attrs)` 注册,`block/blk-zoned.c:2472(queue_zone_wplugs_show)` 逐个 wplug 输出 `Zone no / flags / ref / cond / wp ofst / pending BIO`,排障时非常有用。
- tracepoint(include/trace/events/block.h):`blkdev_zone_mgmt`(:670,管理命令)、`disk_zone_wplug_add_bio`(:723,bio 入队)、`blk_zone_wplug_bio`(:731,bio 从插头释放)、`blk_zone_append_update_request_bio`(:472,Append 位置回写)。

### 5.4 ioctl 一览

| ioctl | 参数 | 处理函数 | 说明 |
| --- | --- | --- | --- |
| `BLKREPORTZONE`(0x12,130) | `struct blk_zone_report` + 数组 | `block/blk-zoned.c:373(blkdev_report_zones_ioctl)` | 真实报告;输出 `flags` 含 `BLK_ZONE_REP_CAPACITY`。头文件注明 DEPRECATED |
| `BLKREPORTZONEV2`(0x12,142) | 同上 | 同上 | 输入 `flags` 可带 `BLK_ZONE_REP_CACHED`,走 `blkdev_report_zones_cached()` |
| `BLKRESETZONE`(131)/ `BLKOPENZONE`(134)/ `BLKCLOSEZONE`(135)/ `BLKFINISHZONE`(136) | `struct blk_zone_range` | `block/blk-zoned.c:452(blkdev_zone_mgmt_ioctl)`;reset 另经 `block/blk-zoned.c:420(blkdev_reset_zone)` 使页缓存失效 | 均需写权限,最终调用 `blkdev_zone_mgmt()` |
| `BLKGETZONESZ`(132)/ `BLKGETNRZONES`(133) | `__u32` | `block/ioctl.c:648(blkdev_common_ioctl)` 直接 `put_uint` | 不要求写权限 |

以上均不要求 `CAP_SYS_ADMIN`;分发入口 `blkdev_ioctl()` 在 block/ioctl.c:747,ioctl 号定义在 include/uapi/linux/blkzoned.h:202。

### 5.5 测试设备

- `null_blk`:`zoned=1 zone_size=MB zone_nr_conv=N` 模块参数(Documentation/block/null_blk.rst),注册于 `drivers/block/null_blk/zoned.c:181(null_register_zoned_dev)`。
- `zloop`(drivers/block/zloop.c):用每个 zone 一个普通文件模拟 zoned 设备(Documentation/admin-guide/blockdev/zoned_loop.rst),`drivers/block/zloop.c:1201(zloop_ctl_add)` 创建设备后调用 `blk_revalidate_disk_zones()`。
- virtio_blk zoned(`virtblk_probe()` 调用 revalidate,drivers/block/virtio_blk.c:1606)、NVMe ZNS 模拟器、`ublk`。

## 6. 与其他模块的交互

- **bio 与提交入口**:bio 的构造、`bio_endio()`、`submit_bio_noacct()` 的检查见 [02-block-bio.md](./02-block-bio.md);Zone Append 的 `bi_iter.bi_sector` 回写依赖 bio 完成路径中 `blk_zone_bio_endio()` 的位置。
- **blk-mq**:zone write plugging 的放行/排队决策嵌在 `blk_mq_submit_bio()` 中,释放的 bio 复用 `blk_mq_submit_bio()` 快路径(跳过 `bio_queue_enter()`、切分、合并);request 完成钩子在 `blk_mq_finish_request()`。详见 [03-block-blk-mq.md](./03-block-blk-mq.md)。
- **queue limits**:`chunk_sectors`、`max_zone_append_sectors` 等的设置、校验、叠加见 [04-block-queue-limits.md](./04-block-queue-limits.md);`blk-merge.c` 的按 zone 切分也依赖这些限值。
- **gendisk / ioctl**:`struct gendisk` 的生命周期(`__alloc_disk_node()` 初始化 zone 资源、`disk_release()` 释放)与 ioctl 分发见 [01-block-bdev.md](./01-block-bdev.md);整体位置见 [00-block-overview.md](./00-block-overview.md)。
- **同步原语**:`zones_cond` 与 wplug hash 的 RCU 保护见 [../sync/20-rcu.md](../sync/20-rcu.md);`zone_wplugs_wq` / `bio_work` 见 [../sync/21-workqueue.md](../sync/21-workqueue.md);QD1 模式的 kthread 与 `blk_wait_io()` 见 [../process/62-kthread.md](../process/62-kthread.md);wplug 自旋锁与 `refcount_t` 见 [../sync/19-lock.md](../sync/19-lock.md)、[../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md);内存池底层是 slab,见 [../memory/13-mm-slub.md](../memory/13-mm-slub.md)。
- **上游驱动**:`drivers/nvme/host/zns.c`(ZNS,原生 Zone Append)、`drivers/scsi/sd_zbc.c`(ZBC/ZAC,SCSI 无原生 Append → 块层模拟)、`drivers/block/null_blk/zoned.c`、`drivers/block/zloop.c`、`drivers/block/virtio_blk.c`、`drivers/block/ublk_drv.c`。驱动在完成路径把 `rq->__sector` 更新为 Append 实际位置,并可用 `BLK_STS_ZONE_OPEN_RESOURCE` / `ZONE_ACTIVE_RESOURCE` 报告资源耗尽。
- **dm**:BIO-based 驱动,`drivers/md/dm.c:1819(dm_zone_plug_bio)` 在克隆 bio 前调用 `blk_zone_plug_bio()`;只有模拟 Zone Append 的 dm 设备才有 wplug hash(`disk_need_zone_resources()`),否则由 dm 自己保证顺序。`dm-zoned` 目标把常规设备包装成 zoned,见 Documentation/admin-guide/device-mapper/dm-zoned.rst。
- **文件系统与用户态**:f2fs/btrfs/zonefs(Documentation/filesystems/zonefs.rst)用 `BLKREPORTZONE(V2)` 查 WP,优先用 Zone Append(不支持时由块层模拟,或如 btrfs 回退到"先 Report 再 Write")。io_uring 的 `IORING_OP_URING_CMD` 直通 NVMe Zone Append 时不经过块层 bio,推测此时 wplug 不介入、`GD_ZONE_APPEND_USED` 也不会被置位,块层 WP 跟踪可能与实际不一致(推测,未在源码中核实)。
- **页缓存**:`BLKRESETZONE` 前调用 `truncate_bdev_range()`,见 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md)。

## 7. 参考资料

- `Documentation/admin-guide/blockdev/zoned_loop.rst`:zloop 模拟 zoned 设备(本树中唯一的块层 zoned 专门文档;`Documentation/block/zoned-device.rst` 在 v7.3.9 中不存在,已用 `ls` 确认)。
- `Documentation/filesystems/zonefs.rst`:zonefs,把每个 zone 暴露为文件。
- `Documentation/admin-guide/device-mapper/dm-zoned.rst`:dm-zoned 目标。
- `Documentation/block/null_blk.rst`:null_blk 的 zoned 参数。`Documentation/block/blk-mq.rst` 在本版本中没有 zoned 段落。
- 本系列:[00-block-overview.md](./00-block-overview.md)、[01-block-bdev.md](./01-block-bdev.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)
