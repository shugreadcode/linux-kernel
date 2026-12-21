# 00 块层整体架构

> **对应源码**:`block/`(`blk-core.c`、`blk-mq.c`、`bio.c`、`bdev.c`、`fops.c`、`genhd.c`、`blk-merge.c`、`blk-flush.c`、`blk-settings.c`、`elevator.c`、`blk-mq-sched.c`、`blk-cgroup.c`、`blk-rq-qos.c`、`partitions/core.c`)、`include/linux/blkdev.h`、`include/linux/blk_types.h`、`include/linux/blk-mq.h`、`include/linux/bio.h`、`include/linux/blk_plug.h`
> **内核版本**:v7.3.9

## 1. 概述

块层(block layer)要解决的问题是:**在"按字节寻址、可以随机读写、有页缓存的文件"与"按扇区寻址、只能整块提交、深度异步的存储设备"之间做一个统一的中间层**。向上它给文件系统、`ioctl`、`/dev` 节点提供块设备文件与 `submit_bio()` 接口;向下它用 `blk_mq_ops->queue_rq` 对接 SCSI、NVMe、MMC、virtio-blk、dm/md 等驱动;中间负责 I/O 调度、合并/拆分、限速、超时、flush 语义、完整性校验、内联加密、分区与 zoned 设备等横切功能。

Linux 把这套东西放在 `block/` 下:`block/` 本身约 6.7 万行 C 代码(含 `partitions/`),加上 `include/linux/blk*.h`、`bio.h` 等约 5700 行头文件;与它直接配套的驱动在 `drivers/block/`(以及 `drivers/nvme/`、`drivers/scsi/`、`drivers/md/` 中通过 `blk_mq_*` 接入)。整个块层在内核中的位置是:

- **向上**:通过 `block/fops.c` 的 `blkdev_fops` 把每个块设备暴露为 bdev 伪文件系统上的一个 inode(即 `/dev/sda`、`/dev/sda1` 背后的 `struct file`);文件系统与 direct I/O 都以 `struct bio` 为单位经 `submit_bio()` 进入块层;
- **向下**:通过 `struct request_queue` + `struct blk_mq_ops` 对接驱动,请求出口是 `queue_rq`/`queue_rqs`,完成入口是 `blk_mq_complete_request()`;
- **横向**:依赖软中断(`BLOCK_SOFTIRQ`)、per-CPU 变量、sbitmap、workqueue(`kblockd`)、percpu_ref、cgroup v2 io 控制器、debugfs/sysfs 等基础设施。

本篇是 `docs/block/` 系列的总览:给出分层结构、贯穿提交与完成的两条主干路径、初始化顺序、协议栈级的核心对象与所有权关系、控制面与旁路的分布,以及各子模块的索引;每个子模块的细节在 01–11 篇展开。

### 1.1 分层架构

```mermaid
flowchart TD
    U["用户态进程 / 文件系统<br/>read(2)/write(2)/fsync/ioctl、ext4/xfs/btrfs、dm/md、swap"]
    V["块设备文件层 block/bdev.c、fops.c、genhd.c<br/>gendisk / block_device / bdev inode<br/>缓冲读写(页缓存)、O_DIRECT、ioctl、claim/freeze"]
    B["bio 层 block/bio.c、blk-merge.c(拆分)<br/>struct bio / bio_vec / bio_set<br/>分配、克隆、拆分、完成回调"]
    C["通用提交入口 block/blk-core.c<br/>submit_bio → submit_bio_noacct<br/>合法性检查、分区重映射、cgroup 关联、throttle"]
    M["blk-mq 核心块层 block/blk-mq.c、blk-mq-tag.c<br/>blk_mq_submit_bio → plug → dispatch → queue_rq<br/>tag 分配、hctx 运行、完成(IPI/软中断)、超时、freeze"]
    S["横切功能 elevator.c、blk-mq-sched.c、blk-flush.c、blk-settings.c<br/>I/O 调度器(deadline/kyber/bfq)、flush 状态机、queue_limits 校验与堆叠"]
    Q["rq_qos 族 blk-cgroup.c、blk-rq-qos.c、blk-throttle.c、blk-iolatency.c、blk-iocost.c、blk-wbt.c<br/>cgroup io 控制器、throttle/latency/cost 比例控制、回写节流"]
    X["bio 附加数据 blk-integrity*.c、t10-pi.c、blk-crypto*.c、blk-zoned.c<br/>T10 PI 完整性、内联加密、zone write plugging"]
    D["块设备驱动 drivers/block、drivers/nvme、drivers/scsi、drivers/md<br/>blk_mq_ops: queue_rq / complete / timeout / poll"]
    H["硬件:NVMe / SATA / SAS / eMMC / 虚拟盘"]
    U --> V --> B --> C --> M --> D --> H
    S -.-> M
    Q -.-> C
    Q -.-> M
    X -.-> B
    X -.-> M
```

| 层 | 职责 | 代表文件 | 本系列文档 |
| -- | ---- | -------- | ---------- |
| 块设备文件层 | `gendisk`/`block_device`/bdev inode 的生命周期;`add_disk`/`del_gendisk`;打开、claim、freeze;缓冲读写与 O_DIRECT;`/dev`、sysfs、`/proc/partitions` | `block/bdev.c`、`block/fops.c`、`block/genhd.c`、`block/ioctl.c` | [01-block-bdev.md](./01-block-bdev.md) |
| bio | `struct bio` 的布局、分配(per-CPU 缓存 + slab + mempool)、加页、克隆/链、拆分、`bio_endio` | `block/bio.c`、`include/linux/bio.h` | [02-block-bio.md](./02-block-bio.md) |
| 通用提交入口 | `submit_bio()` 的检查与递归控制;plug 的创建/刷出;队列引用计数(`blk_queue_enter`) | `block/blk-core.c` | [02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md) |
| blk-mq 核心 | `request_queue`/`blk_mq_ctx`/`blk_mq_hw_ctx`/`blk_mq_tags`;请求分配、plug、下发、`queue_rq`、完成、超时、requeue、freeze/quiesce、CPU 热插拔、`nr_hw_queues` 更新 | `block/blk-mq.c`、`block/blk-mq-tag.c`、`block/blk-mq-cpumap.c`、`block/blk-timeout.c`、`block/blk-mq-dma.c` | [03-block-blk-mq.md](./03-block-blk-mq.md) |
| 队列限制与合并 | `queue_limits` 的字段、校验、堆叠、sysfs;bio/request 合并;flush 状态机;`blkdev_issue_discard/zeroout/flush`;passthrough 缓冲映射 | `block/blk-settings.c`、`block/blk-sysfs.c`、`block/blk-merge.c`、`block/blk-flush.c`、`block/blk-lib.c`、`block/blk-map.c` | [04-block-queue-limits.md](./04-block-queue-limits.md) |
| I/O 调度器 | elevator 框架、`blk_mq_sched_*`、io_context/io_cq;mq-deadline、kyber、BFQ | `block/elevator.c`、`block/blk-mq-sched.c`、`block/mq-deadline.c`、`block/kyber-iosched.c`、`block/bfq-*.c`、`block/blk-ioc.c` | [05-block-iosched.md](./05-block-iosched.md) |
| cgroup IO 控制器与 rq_qos | `blkcg`/`blkcg_gq`;`rq_qos` 钩子链;throttle、iolatency、iocost、ioprio;wbt 回写节流;`blk_stat` | `block/blk-cgroup*.c`、`block/blk-rq-qos.c`、`block/blk-throttle.c`、`block/blk-iolatency.c`、`block/blk-iocost.c`、`block/blk-ioprio.c`、`block/blk-wbt.c`、`block/blk-stat.c` | [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md) |
| 分区 | `check_part[]` 表、MBR/GPT 解析、`add_partition`、BLKPG、`blkdevparts=`、`root=` 早期查找 | `block/partitions/`、`block/early-lookup.c` | [07-block-partitions.md](./07-block-partitions.md) |
| 完整性 | T10 PI/DIX 元数据在 bio 上的生成与校验;limits/sysfs | `block/bio-integrity*.c`、`block/t10-pi.c`、`block/blk-integrity.c` | [08-block-integrity.md](./08-block-integrity.md) |
| Zoned 设备 | zone 报告/管理、zone write plugging、QD=1 模式 | `block/blk-zoned.c`、`include/uapi/linux/blkzoned.h` | [09-block-zoned.md](./09-block-zoned.md) |
| 内联加密 | `blk_crypto_profile`/keyslot、`bio_crypt_ctx`、fallback | `block/blk-crypto*.c`、`include/linux/blk-crypto*.h` | [10-block-crypto.md](./10-block-crypto.md) |
| 辅助子模块 | badblocks、disk events、SED Opal、bsg、IA ranges、错误注入、PM、`/sys/.../mq`、debugfs | `block/badblocks.c`、`block/disk-events.c`、`block/sed-opal.c`、`block/bsg*.c`、`block/blk-ia-ranges.c`、`block/error-injection.c`、`block/blk-pm.c`、`block/blk-mq-sysfs.c`、`block/blk-mq-debugfs.c` | [11-block-misc.md](./11-block-misc.md) |

**一个贯穿块层的约定**:每一层只认自己的"下一跳"对象 —— 文件层只认 `submit_bio()`,提交入口只认 `bdev_get_queue(bio->bi_bdev)`,`blk_mq_submit_bio()` 只认 `q->mq_ops->queue_rq`,完成路径只认 `bio->bi_end_io`。层与层之间通过 `struct bio`/`struct request` 中的元数据(`bi_opf`、`bi_iter`、`rq->cmd_flags`、`rq->elv`、`rq->flush`)和函数指针衔接;所有横切功能(调度器、rq_qos、完整性、加密、zone)都是在 `bio`/`request` 这两个对象上挂字段、在主干的固定检查点插钩子,而不是各自另起一条路径。这是块层能用一套核心代码同时服务十几类设备、又能按 Kconfig 裁剪的根本原因。

### 1.2 一次写 I/O 的两条旅程

**提交方向(文件系统 → 驱动)**,以 ext4 对 `/dev/sda1` 的一次 128 KiB 回写为例(带 `REQ_PREFLUSH` 的情况在 §3.6 说明):

```text
ext4 writepages → submit_bio(bio)
  └─ block/blk-core.c:956(submit_bio)                 统计、bio_set_ioprio(:935)
      └─ :817(submit_bio_noacct)                      REQ_NOWAIT/crypt/只读/越界/分区重映射/能力检查
          ├─ block/blk-cgroup.c:2220(blk_cgroup_bio_start)   在 :762(submit_bio_noacct_nocheck) 中:关联 blkg、记账
          ├─ block/blk-throttle.c:1814(__blk_throtl_bio)     cgroup 硬限速(超限则排队,不再往下走)
          └─ :762(submit_bio_noacct_nocheck) → :749(__submit_bio_noacct_mq) → :670(__submit_bio)
              └─ block/blk-mq.c:3115(blk_mq_submit_bio)
                  ├─ block/blk.h:90(bio_queue_enter)               q_usage_counter 引用,防队列被删
                  ├─ block/blk-merge.c:479(bio_split_to_limits)   超过 max_sectors/chunk_sectors 则拆分
                  ├─ block/blk-mq.c:3027(blk_mq_attempt_bio_merge) 与 plug/sched 中的请求合并(04/05 篇)
                  ├─ :3039(blk_mq_get_new_requests)
                  │     ├─ block/blk-rq-qos.c:62(__rq_qos_throttle)      rq_qos 链:wbt/iolatency/iocost(06 篇)
                  │     └─ :561(__blk_mq_alloc_requests)
                  │           ├─ :417(blk_mq_rq_ctx_init)                 选 ctx/hctx、初始化 request
                  │           └─ block/blk-mq-tag.c:145(blk_mq_get_tag)   分配调度器 tag 或驱动 tag(可能睡眠)
                  ├─ :2678(blk_mq_bio_to_request)                 bio 挂到 rq、段数/扇区数/ioprio
                  ├─ block/blk-flush.c:390(blk_insert_flush)       PREFLUSH/FUA 决策(04 篇)
                  ├─ :1397(blk_add_rq_to_plug)                     常态:挂到 current->plug 的 mq_list
                  │     └─ (调度/直接下发/返回点被推迟到 blk_finish_plug)
                  └─ blk-core.c:1294(blk_finish_plug) → :1266(__blk_flush_plug)
                        └─ block/blk-mq.c:2962(blk_mq_flush_plug_list) → :2904(blk_mq_dispatch_list)
                              ├─ 有 elevator:blk-mq.c:2616(blk_mq_insert_request)/insert_requests → :2345(blk_mq_run_hw_queue)
                              │     └─ block/blk-mq-sched.c:317(blk_mq_sched_dispatch_requests)   ← 05 篇
                              └─ 无 elevator:block/blk-mq.c:2109(blk_mq_dispatch_rq_list)
                                    ├─ :2038(blk_mq_prep_dispatch_rq)   驱动 tag + budget
                                    └─ include/linux/blk-mq.h:584(queue_rq)  → 驱动(NVMe: nvme_queue_rq)
                                          └─ 驱动调用 :1357(blk_mq_start_request) → block/blk-timeout.c:128(blk_add_timer)
```

**完成方向(驱动 → 文件系统)**:

```text
设备中断 / 轮询 → 驱动调用 blk_mq_complete_request(rq)
  └─ block/blk-mq.c:1342(blk_mq_complete_request)
      ├─ :1308(blk_mq_complete_request_remote)      提交 CPU 不同则 :1288(blk_mq_complete_send_ipi)(IPI)或 :1297(blk_mq_raise_softirq)
      │     └─ :1245(blk_done_softirq) → blk_complete_reqs          BLOCK_SOFTIRQ 中逐个调 ->complete
      └─ q->mq_ops->complete(rq)                     驱动自选:blk_mq_end_request 或 blk_mq_end_request_batch
            └─ block/blk-mq.c:1165(blk_mq_end_request) → :974(blk_update_request)
                  ├─ 推进 rq->bio、bio_advance、按 bi_end_io 逐个结束 bio
                  │     └─ block/bio.c:1909(bio_endio)               完整性校验(08 篇)、解密 fallback(10 篇)、zone wplug 完成(09 篇)
                  │           └─ 文件系统的 bi_end_io(如 ext4_finish_bio)→ 页缓存解锁
                  ├─ rq_qos_done/wbt_done、blkcg 记账、调度器 completed_request
                  └─ :819(__blk_mq_free_request) → block/blk-mq-tag.c:241(blk_mq_put_tag)、唤醒等待 tag 的进程
```

两条路径上的每一站都对应本系列的一篇文档;上面括号里的"文件:行号(函数)"都用 `rg -n` 核实过,可直接作为阅读入口。

### 1.3 核心对象一览

| 对象 | 定义位置 | 一句话职责 | 详见 |
| ---- | -------- | ---------- | ---- |
| `struct gendisk` | `include/linux/blkdev.h:144` | 一块磁盘:`part0`、`part_tbl`、`fops`、`queue`、`open_mutex`、`state`(GD_* 位)、`bb`、`ev`、`diskseq`、zoned 字段 | 01 |
| `struct block_device` | `include/linux/blk_types.h:41` | 整盘或一个分区:`bd_start_sect/bd_nr_sectors`、`bd_disk`、`bd_queue`、`bd_partno`(`__bd_flags`)、`bd_openers`、holder、freeze 计数、`bd_device` | 01 |
| `struct request_queue` | `include/linux/blkdev.h:488` | 一个设备的队列:`limits`、`mq_ops`、`queue_ctx`/`queue_hw_ctx`、`tag_set`、`elevator`、`rq_qos`、`fq`、`queue_flags`、`q_usage_counter` | 03/04 |
| `struct queue_limits` | `include/linux/blkdev.h:380` | 设备能力与上限:`BLK_FEAT_*`、`max_*_sectors`、段边界、块大小、discard、zoned、atomic writes、integrity | 04 |
| `struct blk_mq_tag_set` / `blk_mq_ops` | `include/linux/blk-mq.h:537` / `:580` | 驱动对队列的"模板":`nr_hw_queues`、`queue_depth`、`cmd_size`,以及 `queue_rq`/`complete`/`timeout`/`poll` 回调 | 03 |
| `struct blk_mq_ctx` / `blk_mq_hw_ctx` | `block/blk-mq.h:19` / `include/linux/blk-mq.h:322` | 软件队列(per-CPU,`rq_lists[]`)与硬件队列(`dispatch`、`tags`、`sched_tags`、`cpumask`、`run_work`) | 03 |
| `struct blk_mq_tags` | `include/linux/blk-mq.h:778` | tag 位图(`sbitmap_queue`)与 `rqs[]` 静态请求数组;分驱动 tag 与调度器 tag 两套 | 03 |
| `struct request` | `include/linux/blk-mq.h:105` | 一个请求:`cmd_flags`/`rq_flags`、`tag`、`bio/biotail`、`__sector`、`mq_ctx/mq_hctx`、`state`、`elv`、`flush`、`end_io` | 03 |
| `struct bio` | `include/linux/blk_types.h:210` | 一个块层 I/O:`bi_bdev`、`bi_opf`、`bi_iter`、`bi_io_vec`、`bi_end_io`、`bi_blkg`、`bi_integrity`、`bi_crypt_context` | 02 |
| `struct bio_set` | `include/linux/bio.h:714` | bio/bvec 的 slab 池 + mempool + per-CPU 缓存 | 02 |
| `struct blk_plug` / `rq_list` | `include/linux/blk_plug.h:27` / `:10` | 每任务插批:`mq_list`、`cached_rqs`、`nr_ios`、`rq_count`、`multiple_queues`、`has_elevator` | 03 |
| `struct elevator_type` / `elevator_queue` | `block/elevator.h:97` / `:146` | 调度器的类型(ops 表、属性)与每队列实例 | 05 |
| `struct io_context` / `io_cq` | `include/linux/iocontext.h:99` / `:73` | 每进程 I/O 上下文与每 (ioc, queue) 的调度器私有状态 | 05 |
| `struct blkcg` / `blkcg_gq` | `block/blk-cgroup.h:92` / `:56` | cgroup io 控制器的 cgroup 侧与 (cgroup × 队列) 侧对象 | 06 |
| `struct rq_qos` / `rq_qos_ops` | `block/blk-rq-qos.h:27` / `:37` | 挂在 `q->rq_qos` 上的钩子链节点:throttle/track/issue/done | 06 |
| `struct bio_integrity_payload` | `include/linux/bio-integrity.h:23` | bio 上的 T10 PI 元数据缓冲 | 08 |
| `struct blk_zone` / `blk_zone_wplug` | `include/uapi/linux/blkzoned.h:129` / `block/blk-zoned.c:67` | zone 描述;每个 zone 的写插头(bio 链表 + WP 偏移) | 09 |
| `struct blk_crypto_key` / `blk_crypto_profile` | `include/linux/blk-crypto.h:112` / `include/linux/blk-crypto-profile.h:126` | 内联加密密钥;设备的 keyslot 管理器 | 10 |
| `struct badblocks` | `include/linux/badblocks.h:28` | 坏扇区区间表 | 11 |

### 1.4 v7.3.9 与"教科书内核"的命名差异

本仓库的 v7.3.9 相比常见的 5.x/6.x 资料有不少改名和重组。读源码时若按旧名 `rg` 不到,先查下面这张表(每条都在对应篇章中有详细说明;本篇只给结论):

| 旧名/旧说法 | v7.3.9 实际情况 | 所在篇 |
| ----------- | --------------- | ------ |
| `blkdev_get_by_dev()`/`blkdev_put()` | 改为 `bdev_file_open_by_dev()`/`bdev_file_open_by_path()` 返回 `struct file *`,用 `bdev_fput()` 释放;写权限由 `bd_writers` 与 `bdev_claim_write_access()` 管理 | 01 |
| `genhd.h` | 已不存在,`struct gendisk` 在 `include/linux/blkdev.h:144` | 01 |
| `bd_contains`/`bd_part_count` | 删除;用 `bdev_whole()`/`bdev_is_partition()`/`disk->open_partitions` | 01 |
| `blk_mq_alloc_disk()` 直接 `add_disk()` | `add_disk()` 仍是 `device_add_disk()` 的宏;`add_disk_fwnode()` 内部先 `__add_disk()` 再 `add_disk_final()`(`block/genhd.c:405`)做分区扫描与 uevent | 01 |
| `bio->bi_iter.bi_bvec_done` | 字段名为 `bi_offset`(`include/linux/bvec.h:113`) | 02 |
| `bio->bi_phys_segments`、`bi_cpu`、`bi_inc_count` | 删除;段数在 `__bi_nr_segments`(与 `bi_cookie` 共用 union),引用计数用 `__bi_remaining`/`bio_get()` | 02 |
| `bio_for_each_folio` | 实际名为 `bio_for_each_folio_all` | 02 |
| `REQ_OP_PASSTHROUGH` | 不存在;passthrough 用 `REQ_OP_DRV_IN/OUT` | 02/04 |
| `bio_split_to_limits()` 在 `blk-merge.c` | `bio_split_to_limits()`(`block/blk-merge.c:479`)只是包装,分派逻辑在 `block/blk.h:443(__bio_split_to_limits)` | 02/04 |
| `blk_mq_complete_request()` 直接调 `->complete` | 先经 `blk_mq_complete_request_remote()`,可能改走 IPI/软中断 | 03 |
| plug 用 `list_head mq_list` | 改为单链表 `struct rq_list`(`include/linux/blk_plug.h:10`),并新增 `cached_rqs` 预分配请求缓存 | 03 |
| `"none"` 调度器是一个 elevator | `"none"` 表示 `q->elevator == NULL`;请求是否走调度器由 `RQF_USE_SCHED` 决定 | 03/05 |
| `blk_mq_quiesce_queue()` 置 `BLK_MQ_S_STOPPED` | quiesce 用 `q->quiesce_depth`,`BLK_MQ_S_STOPPED` 只用于驱动 `blk_mq_stop_hw_queue()` | 03 |
| `blk_mq_map_queues()` 只有一种策略 | 保留默认策略,另有 `blk_mq_map_hw_queues()` 供驱动自定义(`block/blk-mq-cpumap.c:108`) | 03 |
| 驱动自己 `dma_map_sg()` | 新增 `block/blk-mq-dma.c`:blk-mq 预先做物理段合并,驱动用 `blk_rq_map_sg()` 或 `blk_rq_dma_map_iter_*` | 03 |
| `/sys/.../queue/poll`、`poll_delay` | 属性名为 `io_poll`、`io_poll_delay`,写入已无实际作用 | 04 |
| `max_hw_sectors_kb` 可写 | 本版只读(`QUEUE_LIM_RO_ENTRY`,`block/blk-sysfs.c:615`) | 04 |
| `struct blk_integrity_profile`、`blk_integrity_register()` | 已删除;设备完整性能力是 `queue_limits.integrity` 中的 `struct blk_integrity`(`include/linux/blkdev.h:119`),sysfs 在 `/sys/block/<dev>/integrity/`(不在 `queue/` 下) | 08 |
| `include/linux/blkzoned.h` | 不存在,只有 `include/uapi/linux/blkzoned.h`;新增 `BLKREPORTZONEV2`、`BLK_ZONE_COND_ACTIVE`、全盘 QD=1 kthread 模式 `QUEUE_FLAG_ZONED_QD1_WRITES` | 09 |
| blk-crypto 支持 `RAW_WRAPPED`、`HWESS` | 密钥类型只有 `RAW`/`HW_WRAPPED`,模式为 AES-256-XTS、AES-128-CBC-ESSIV、Adiantum、SM4-XTS;`blk_crypto_get_keyslot()` 从空闲 LRU 链表取槽,不做 LRU 驱逐 | 10 |
| `badblocks` 用多页链表 | 单页设计:`page`/`count`,`MAX_BADBLOCKS = 512` | 11 |
| SED Opal ioctl 在 `block/ioctl.c` 分发 | 实际在 `sd_ioctl()`/`nvme_ctrl_ioctl()` 中经 `is_sed_ioctl()` 分发到 `sed_ioctl()` | 11 |
| `/sys/.../mq/cpu<N>/` 有属性 | 只有 `mq/<hctx>/{nr_tags,nr_reserved_tags,cpu_list}` | 11 |
| `error_inject` debugfs | 文件名为 `error_injection`,选项 `add/removeall,op=,status=,start=,nr_sectors=,chance=` | 11 |
| `check_partition()` 多个解析器命中时 WARN | 按 `check_part[]` 顺序取第一个返回 >0 的;`aix_partition` 不在 `check_part[]`,由 `msdos_partition()` 转调 | 07 |
| `struct partition`(MBR) | 实际名为 `struct msdos_partition`(`include/linux/msdos_partition.h`) | 07 |
| `get_current_io_context()`、`ioc_cq_free_empty()` | 本版无;查找用 `ioc_find_get_icq()` | 05 |
| `elevator=` 启动参数切换默认调度器 | `elevator_setup()` 只打印警告;默认选择在 `elevator_set_default()`(`block/elevator.c:729`) | 05 |
| `wbt_account`、`io.cost.stat` | 不存在 | 06 |
| `io_cgrp_subsys` 在 `include/linux/cgroup-defs.h` | 定义在 `block/blk-cgroup.c:1539` | 06 |

## 2. 关键数据结构:块层的"全局骨架"

单篇文档讲的是各自的对象;这里只列**横跨所有层**的三类骨架:对象的所有权关系(谁拥有谁、谁引用谁)、请求的两级队列与 tag,以及横切子系统挂在 `bio`/`request` 上的字段。

### 2.1 gendisk / block_device / request_queue / tag_set 的所有权关系

```mermaid
flowchart LR
    TS["struct blk_mq_tag_set<br/>(驱动所有,可被多个队列共享)<br/>ops / nr_hw_queues / queue_depth / cmd_size / tags[]"]
    Q["struct request_queue<br/>q->tag_set → TS<br/>limits / elevator / rq_qos / fq<br/>queue_ctx[] / queue_hw_ctx[] / q_usage_counter"]
    G["struct gendisk<br/>disk->queue → Q<br/>part_tbl(xarray) / part0 / fops / open_mutex / state"]
    B0["struct block_device (part0)<br/>bd_disk → G, bd_queue → Q<br/>bd_openers / bd_holder / bd_writers<br/>bd_device(struct device → /sys/block/sda)"]
    BN["struct block_device (分区)<br/>bd_partno > 0, bd_start_sect<br/>bd_device → /sys/block/sda/sda1"]
    I["bdev inode (bdev 伪文件系统)<br/>i_rdev = dev_t, i_mapping = bd_mapping"]
    F["struct file (/dev/sda1)<br/>file->private_data → bdev_file → B"]
    H["struct blk_mq_hw_ctx<br/>hctx->queue → Q, hctx->tags → TS->tags[i]<br/>dispatch / cpumask / run_work / sched_tags"]
    C["struct blk_mq_ctx (per-CPU)<br/>ctx->queue → Q, ctx->hctxs[] → H<br/>rq_lists[]"]
    TS -->|"blk_mq_alloc_queue / blk_mq_init_allocated_queue"| Q
    Q -->|"__blk_mq_alloc_disk"| G
    G -->|"bdev_alloc(disk, 0)"| B0
    G -->|"add_partition → bdev_alloc(disk, n)"| BN
    B0 --- I
    BN --- I
    I --- F
    Q --> H
    Q --> C
```

| 关系 | 建立位置 | 销毁位置 | 要点 |
| ---- | -------- | -------- | ---- |
| `tag_set → request_queue` | `block/blk-mq.c:4445(blk_mq_alloc_queue)` → `:4659(blk_mq_init_allocated_queue)`;`blk_mq_add_queue_tag_set()` 把 `q` 挂到 `set->tag_list` | `blk_mq_destroy_queue()`/`blk_mq_exit_queue()` → `blk_mq_del_queue_tag_set()` | 一个 `tag_set` 可服务多个队列(dm/multipath 共享 tag),`BLK_MQ_F_TAG_QUEUE_SHARED` |
| `request_queue → gendisk` | `block/blk-mq.c:4498(__blk_mq_alloc_disk)`:`q->disk = disk; disk->queue = q; disk->fops = set->ops`? 实际 `disk->fops` 由驱动填 | `blk_mq_destroy_queue()` | `GD_OWNS_QUEUE` 决定 `del_gendisk()` 是否连带释放队列 |
| `gendisk → part0` | `__blk_alloc_disk()` → `bdev_alloc(disk, 0)`;`add_disk_final()` 中 `bdev_add(part0, devt)`(`block/genhd.c:405`) | `__del_gendisk()` → `bdev_unhash()`/`bdev_drop()` | `gendisk` 的生命周期由 `part0` 的 inode 引用计数决定(`disk_to_dev()` 就是 `part0->bd_device`) |
| `gendisk → 分区` | `block/partitions/core.c:295(add_partition)` → `bdev_alloc()` + `bdev_add()` + `xa_insert(&disk->part_tbl, partno, bdev)` | `drop_partition()`(`:273`)/`bdev_del_partition()`(`:459`) | 分区 `block_device` 的 `bd_disk` 指向整盘,`bd_queue` 与整盘共用同一个 `request_queue` |
| `block_device ↔ bdev inode` | `block/bdev.c:501(bdev_alloc)`:`inode->i_bdev = bdev; bdev->bd_inode = inode`;`bdev_add()`(`:540`)把 inode 插入 `bdev_superblock` 的 `s_inodes` 哈希(`bdev_lookup()`/`blkdev_get_no_open()`) | `bdev_unhash()`(`:551`)/`kill_bdev()` | dev_t → `block_device` 的查找走 inode 哈希,而不是独立的全局表 |
| `file → block_device` | `bdev_file_open_by_dev()`(`:1079`)→ `bdev_open()`(`:971`)→ `alloc_file_pseudo()`;`file_bdev(file)` | `bdev_release()`(`:1153`)/`bdev_fput()`(`:1238`) | 每个 open 一个 `file`;`bd_openers` 计数;holder/claim 另算 |
| `request_queue → hctx/ctx` | `blk_mq_alloc_ctxs()`/`blk_mq_init_hctx()`(`:4006`)、`blk_mq_map_swqueue()`(`:4186`)建立 `ctx->hctxs[type]` 与 `hctx->ctxs[]` 双向映射 | `blk_mq_exit_hw_queues()`/`blk_mq_release()` | `nr_hw_queues` 可在线变更(`__blk_mq_update_nr_hw_queues()`),旧 hctx 回收到 `q->unused_hctx_list` |

### 2.2 请求的两级队列与 tag

blk-mq 的核心是**软件队列(每 CPU 一个)→ 硬件队列(每设备中断一个)→ tag(设备可同时处理的请求数上限)** 三级结构:

```text
per-CPU blk_mq_ctx                blk_mq_hw_ctx(每个硬件队列一个)            blk_mq_tags
┌──────────────────────┐          ┌───────────────────────────────┐          ┌──────────────────────────┐
│ rq_lists[DEFAULT]    │──map──▶  │ dispatch(已出调度器、待发驱动)  │          │ static_rqs[]/rqs[]       │
│ rq_lists[READ]       │ (ctx->   │ sched_tags(调度器用)            │─────────▶│ bitmap_tags (sbitmap_queue)│
│ rq_lists[POLL]       │  hctxs[])│ tags(驱动用)                   │─────────▶│ reserved_tags            │
│ index_hw[type]       │          │ ctx_map(哪些 ctx 有请求)        │          │ nr_reserved_tags          │
└──────────────────────┘          │ cpumask / next_cpu / run_work │          └──────────────────────────┘
         ▲                         │ dispatch_from / dispatch_busy │
         │ blk_mq_map_queue_type() │ state: STOPPED/TAG_ACTIVE/    │
         │ (cpu → hctx index)      │       SCHED_RESTART/INACTIVE  │
         └─────────────────────────└───────────────────────────────┘
```

- **两级 tag**:有调度器时,请求在分配阶段就拿到 `sched_tags`(`RQF_SCHED_TAGS`),进入调度器排序;下发时再从 `hctx->tags` 拿驱动 tag(`__blk_mq_alloc_driver_tag()`,`block/blk-mq.c:1860`),拿不到就挂到 `hctx->dispatch` 等待。没有调度器时只用驱动 tag。调度器 tag 的数量由 `q->nr_requests` 决定,驱动 tag 由 `set->queue_depth` 决定。
- **ctx → hctx 的映射**:`blk_mq_map_queue_type()`(`block/blk-mq.h:83`)用 `set->map[type].mq_map[cpu]` 查表;默认映射由 `blk_mq_map_queues()`(`block/blk-mq-cpumap.c:59`)按 IRQ 亲和性/NUMA 均匀分配,NVMe 等驱动可通过 `ops->map_queues` 覆盖(`blk_mq_map_hw_queues()`,`:108`)。
- **运行硬件队列**:`blk_mq_run_hw_queue()`(`block/blk-mq.c:2345`)检查 `BLK_MQ_S_STOPPED`/是否已有 `run_work` 在跑,决定立即运行还是 `queue_delayed_work(hctx->run_work)`;`run_work` 被安排到 `hctx->cpumask` 中的 CPU(`blk_mq_hctx_next_cpu()`,`:2261`,批量轮转 `BLK_MQ_CPU_WORK_BATCH`)。

### 2.3 横切子系统挂在 bio / request 上的字段

| 字段 | 定义位置 | 谁设置 | 谁消费 | 详见 |
| ---- | -------- | ------ | ------ | ---- |
| `bio->bi_blkg`、`issue_time_ns`、`bi_iocost_cost` | `include/linux/blk_types.h`(`CONFIG_BLK_CGROUP`) | `blk_cgroup_bio_start()`(`block/blk-cgroup.c:2220`) | 记账(`blkcg_iostat_update`)、iocost、iolatency | 06 |
| `bio->bi_ioprio` | 同上 | `bio_set_ioprio()`(`block/blk-core.c:935`)→ `get_current_ioprio()` + `blkcg_set_ioprio()` | 调度器(BFQ/deadline 的 prio) | 01/05/06 |
| `bio->bi_integrity` | 同上(`bi_integrity` 指针) | 文件系统/`bio_integrity_prep()` | `bio_integrity_verify()`、`blk_rq_count_integrity_sg()` | 08 |
| `bio->bi_crypt_context` | 同上(`CONFIG_BLK_INLINE_ENCRYPTION`) | `bio_crypt_set_ctx()`(fscrypt) | `__blk_crypto_submit_bio()`、`blk_crypto_rq_get_keyslot()` | 10 |
| `bio->bi_flags` 中的 `BIO_ZONE_WRITE_PLUGGING` | `:323` | `blk_zone_plug_bio()`(`block/blk-zoned.c:1589`) | `blk_mq_submit_bio()` 直通、完成时归还 wplug | 09 |
| `BIO_COMPLETE_IN_TASK` | `:325` | `bio_endio()` 在 IRQ 等不允许睡眠的上下文设置 | 把 `bi_end_io` 推迟到任务上下文(`bio_await` 等) | 02 |
| `request->elv.icq`、`elv.priv[2]` | `include/linux/blk-mq.h` | 调度器 `init_icq`/`prepare_request` | BFQ/deadline 的每进程状态 | 05 |
| `request->flush.seq`/`saved_end_io` | 同上 | `blk_rq_init_flush()`(`block/blk-flush.c:377`) | `blk_flush_complete_seq()`(`:148`) | 04 |
| `request->crypt_ctx`/`crypt_keyslot` | 同上 | `blk_crypto_rq_get_keyslot()`(`block/blk-mq.c:3209`) | `__blk_crypto_free_request()` | 10 |
| `request->wbt_flags`、`stats_sectors`、`start_time_ns`/`io_start_time_ns` | 同上 | `blk_mq_bio_to_request()`、`blk_mq_start_request()` | wbt、blk-stat、blkcg 统计 | 03/06 |

## 3. 核心流程

### 3.1 初始化顺序

块层**不**在 `start_kernel()` 里直接初始化,而是靠 initcall 分级完成:

| initcall 级别 | 函数 | 位置 | 做什么 |
| ------------- | ---- | ---- | ------ |
| `subsys_initcall` | `genhd_device_init()` | `block/genhd.c:999`,注册于 `:1015` | `class_register(&block_class)`;调用 `blk_dev_init()`(`block/blk-core.c:1314`:创建 `kblockd` 工作队列、`request_queue` slab、`/sys/kernel/debug/block`);注册 `BLOCK_EXT_MAJOR`;创建 `/sys/block` 过渡目录 |
| `subsys_initcall` | `init_bio()` | `block/bio.c:2196`,注册于 `:2243` | 初始化 `bio_split`/`fs_bio_set` 等 bioset、`bio_integrity` slab、`bio_alloc_cache` 的 cpuhp 回调 |
| `subsys_initcall` | `blk_mq_init()` | `block/blk-mq.c:5353`,注册于 `:5374` | per-CPU `blk_cpu_done`/`blk_cpu_csd`、注册 `BLOCK_SOFTIRQ` → `blk_done_softirq`、cpuhp 状态(`blk_mq_hctx_notify_online/offline/dead`) |
| `subsys_initcall` | `blk_ioc_init()` | `block/blk-ioc.c:436`,注册于 `:442` | `iocontext` slab | 05 |
| `subsys_initcall` | `bio_integrity_initfn()`、`blk_integrity_auto_init()` | `block/bio-integrity.c:566`(注册于 `:573`)、`block/bio-integrity-auto.c:108`(注册于 `:127`) | `bip` slab、`kintegrityd_wq` 等完整性工作队列 | 08 |
| `subsys_initcall` | `bio_crypt_ctx_init()`、`blk_crypto_sysfs_init()` | `block/blk-crypto.c:67`(注册于 `:99`)、`block/blk-crypto-sysfs.c:208` | `bio_crypt_ctx` mempool、`/sys/block/<dev>/queue/crypto/` 属性组 | 10 |
| `subsys_initcall` | `blkcg_punt_bio_init()` | `block/blk-cgroup.c:270`,注册于 `:279` | `CONFIG_BLK_CGROUP_PUNT_BIO` 的工作队列 | 06 |
| (cgroup 框架) | `io_cgrp_subsys` | `block/blk-cgroup.c:1539` | 不是 initcall:由 cgroup 子系统框架在 `cgroup_init()`/`css_alloc` 时驱动;`blkcg_policy_register()` 由各策略的 `module_init` 调用 | 06 |
| `fs_initcall` | `fs_bio_integrity_init()` | `block/bio-integrity-fs.c:76`,注册于 `:86` | 文件系统侧 PI 缓冲 slab | 08 |
| `device_initcall` | `bsg_init()` | `block/bsg.c:284`,注册于 `:311` | `bsg_class`、`/dev/bsg/` 的字符设备号 | 11 |
| `late_initcall` | `blk_timeout_init()`、`sed_opal_init()`、`fail_*_debugfs()` | `block/blk-timeout.c:93`(注册于 `:109`)、`block/sed-opal.c:3727`、`block/blk-core.c:563`、`block/blk-timeout.c:37` | `blk_rq_timeout` sysctl、Opal、fault injection 的 debugfs 入口 | 03/11 |
| `module_init` | `blkdev_init()`、`proc_genhd_init()`、`throtl_init()`、`ioc_init()`、`iolatency_init()`、`ioprio_init()`、`deadline_init()`、`kyber_init()`、`bfq_init()` | `block/fops.c:1029`(注册于 `:1035`)、`block/genhd.c:1437`、`block/blk-throttle.c:1933`、`block/blk-iocost.c:3696`、`block/blk-iolatency.c:1089`、`block/blk-ioprio.c:178`、`block/mq-deadline.c:1025`、`block/kyber-iosched.c:1031`、`block/bfq-iosched.c:7619`(注册于 `:7673`) | DIO bioset、`/proc/partitions`;各 cgroup 策略与调度器都是可独立编译/加载的模块 | 01/05/06 |

`genhd_device_init()` 先于 `blk_mq_init()`:同一级别内按链接顺序执行,但 `blk_mq_init()` 只设置 per-CPU 完成队列与软中断,不依赖 `kblockd`;真正创建队列的驱动在 `device_initcall`/模块加载时才调用 `blk_mq_alloc_disk()` → `add_disk()`。磁盘本身的注册顺序(哪个先出现为 `/dev/sda`)由驱动探测顺序决定,`diskseq`(`block/genhd.c` 的 `diskseq_show`)记录每个 gendisk 的 generation,用于区分同名设备的多次出现。

### 3.2 一个磁盘从创建到 `/dev/sda`

```text
驱动(SD/NVMe/virtio)probe
  └─ 填 struct blk_mq_tag_set:ops、nr_hw_queues、queue_depth、cmd_size、flags
      └─ block/blk-mq.c:4895(blk_mq_alloc_tag_set)         校验参数、blk_mq_alloc_set_map_and_rqs、mq_map
          └─ :4498(__blk_mq_alloc_disk)                     __alloc_disk_node(gendisk + part0) + :4445(blk_mq_alloc_queue)
                └─ :4659(blk_mq_init_allocated_queue)       ctxs、hctx、tags、cpuhp;blk_queue_flag_set(QUEUE_FLAG_INIT_DONE)
      └─ 驱动填 disk->disk_name、fops、major/minors(可选)、set_capacity(disk)
      └─ block/genhd.c:627(device_add_disk) → :588(add_disk_fwnode)
            └─ :427(__add_disk)
                  ├─ 校验:mq 驱动不得有 fops->submit_bio;zoned 设备强制 GENHD_FL_NO_PART
                  ├─ 分配 dev_t(显式 major/minors 或 BLOCK_EXT_MAJOR 动态 minor)
                  ├─ device_add(disk_to_dev(disk))            /sys/block/<name> 出现(uevent 被抑制)
                  ├─ disk_alloc_events、holders/、slaves/ 目录
                  ├─ block/blk-sysfs.c:950(blk_register_queue)   /sys/block/<name>/queue/*、elevator、blkcg_init_disk、
                  │                                                   blk_mq_sysfs_register、blk-mq-debugfs.c:644(blk_mq_debugfs_register)
                  └─ bdi_register + /sys/block/<name>/bdi 链接
            └─ :405(add_disk_final)
                  ├─ bdev_add(part0, devt)                   dev_t 可被查找
                  ├─ :363(disk_scan_partitions)              bdev_open(part0, BLK_OPEN_READ) → blk_add_partitions → check_part[](07 篇)
                  ├─ dev_set_uevent_suppress(0);disk_uevent(KOBJ_ADD)   udev 收到"add"后创建 /dev/sda 与 /dev/sda1…
                  ├─ blk_apply_bdi_limits                    页缓存回写看到设备的 limits
                  └─ disk_add_events;set_bit(GD_ADDED)
```

关键顺序:**`device_add()` 之前抑制 uevent,分区扫描完之后才发 `KOBJ_ADD`**(`block/genhd.c:405`)。这样 udev 第一次看到磁盘时,所有分区的 `block_device` 都已经建好,用户态不会看到"先有盘、几毫秒后才有分区"的中间态。`del_gendisk()`(`:813`)→ `__del_gendisk()`(`:697`)按相反顺序:`blk_mark_disk_dead()`(`:689`)置 `GD_DEAD`、取消 in-flight、删分区、`blk_unregister_queue()`(`block/blk-sysfs.c:1036`)、`device_del()`。

### 3.3 提交路径的分层检查点

§1.2 的提交链路上,每一站都做一类"检查",理解这些检查点比记住函数名更重要:

| 检查点 | 函数 | 检查什么 | 失败/等待时的行为 | 详见 |
| ------ | ---- | -------- | ------------------ | ---- |
| 文件层 | `blkdev_write_iter()`(`block/fops.c:757`)、`blkdev_read_iter()`(`:844`) | 对齐(`blkdev_dio_invalid`)、`O_DIRECT` 走 `blkdev_direct_IO()`(`:409`),否则走页缓存/iomap;`bd_writers == 0` 时只读 | 返回 `-EINVAL`/`-EROFS`,或退化到缓冲写 | 01 |
| cgroup 关联 | `blk_cgroup_bio_start()`(`block/blk-cgroup.c:2220`) | `bio->bi_blkg` 是否已关联;`io.stat` 记账起点 | 无失败路径 | 06 |
| throttle | `blk_throtl_bio()` → `__blk_throtl_bio()`(`block/blk-throttle.c:1814`) | cgroup 的 bps/iops 上限(`io.max`) | 超限则 bio 挂到 `throtl_grp` 队列,定时器到期再下发(`throtl_pending_timer_fn`) | 06 |
| 通用合法性 | `submit_bio_noacct()`(`block/blk-core.c:817`) | `REQ_NOWAIT` 支持、只读设备(`bio_check_ro`)、越界(`bio_check_eod`)、分区重映射(`blk_partition_remap`)、flush 过滤、按 op 的能力检查(discard/write_zeroes/zoned…) | `bio_endio_status()` 以 `BLK_STS_NOTSUPP/IOERR/INVAL` 结束 | 02 |
| 递归控制 | `submit_bio_noacct_nocheck()`(`:762`) | `current->bio_list` 非空(当前在某个 `->submit_bio` 内) | 不递归,先攒到 `bio_list`,返回后按层级排序再提交 | 02 |
| 队列存活 | `bio_queue_enter()`(`block/blk.h:90`)→ `blk_queue_enter()`(`block/blk-core.c:347`) | `q_usage_counter` 是否已 dead/dying;`REQ_NOWAIT` 时不等待 | `-ENODEV` 或 `BLK_STS_AGAIN` | 03 |
| 对齐/能力 | `bio_unaligned()`(`block/blk-mq.c:3091`) | 逻辑块大小、`dma_alignment`、`REQ_POLLED` 是否有 poll 队列 | `EIO`/`NOTSUPP` | 03 |
| 拆分 | `__bio_split_to_limits()`(`block/blk.h:443`) | `max_sectors`、`chunk_sectors`、`max_segment_size`、段边界 | 拆成多个 bio 并 chain(`bio_chain`),只提交第一个 | 02/04 |
| 合并 | `blk_mq_attempt_bio_merge()`(`:3027`)→ `blk_attempt_plug_merge()`(`block/blk-merge.c:1082`)/`blk_mq_sched_try_merge()`(`:1138`) | 同 bdev、同 op、扇区连续、段数不超限、`bio_seg_gap` | 合并则 bio 直接结束(`BIO_*` 标志保留),不再分配请求 | 04 |
| zone 写插头 | `blk_zone_plug_bio()`(`block/blk-zoned.c:1589`) | 顺序写 zone 是否已有 in-flight 写 | 挂到 `blk_zone_wplug->bio_list`,等完成时再下发 | 09 |
| rq_qos | `rq_qos_throttle()`(`block/blk-rq-qos.h:160`)→ `__rq_qos_throttle()`(`block/blk-rq-qos.c:62`) | wbt 的在途阈值、iolatency 的 cookie、iocost 的 vtime 债务 | `rq_qos_wait()` 睡眠等待 | 06 |
| 请求分配 | `__blk_mq_alloc_requests()`(`block/blk-mq.c:561`) | plug 缓存请求是否可用;调度器 `limit_depth`;tag 是否有空闲 | 等待 tag(`blk_mq_get_tag`);`REQ_NOWAIT` 时 `BLK_STS_AGAIN` | 03 |
| 完整性 | `bio_integrity_prep()` | 元数据缓冲、`REQ_OP` 与 generate/verify 方向 | `BIO_...` 标志决定完成时校验 | 08 |
| 加密 | `blk_crypto_rq_get_keyslot()`(`:3209`) | keyslot 是否可获取 | `blk_mq_end_request(rq, ret)` | 10 |
| flush | `blk_insert_flush()`(`block/blk-flush.c:390`) | `REQ_PREFLUSH`/`REQ_FUA` 与 `BLK_FEAT_WRITE_CACHE/FUA` 的组合 | 改排到 `fq->flush_list`,或等 `flush_rq` 完成后再发数据 | 04 |
| plug | `blk_add_rq_to_plug()`(`:1397`) | `rq_count >= BLK_MAX_REQUEST_COUNT`、`BLK_PLUG_FLUSH_SIZE`、跨队列 | 立刻 `blk_mq_flush_plug_list()` 刷出 | 03 |
| 下发 | `blk_mq_dispatch_rq_list()`(`:2109`) | budget(`get_budget`)、驱动 tag、`queue_rq` 返回值 | `BLK_STS_RESOURCE/DEV_RESOURCE` → 回 `hctx->dispatch` + 延迟重跑;其他错误 → 立即结束请求 | 03 |
| 驱动 | `blk_mq_start_request()`(`:1357`) | 置 `MQ_RQ_IN_FLIGHT`、启动超时定时器、`rq_qos_issue` | — | 03 |

### 3.4 完成路径的分层检查点

| 检查点 | 函数 | 做什么 | 详见 |
| ------ | ---- | -------- | ---- |
| 完成路由 | `blk_mq_complete_request()`(`block/blk-mq.c:1342`)→ `blk_mq_complete_request_remote()`(`:1308`) | 提交 CPU 是否在本 CPU/同缓存域且同容量;否则 IPI(`blk_mq_complete_send_ipi`,`:1288`)或 `BLOCK_SOFTIRQ`(`blk_mq_raise_softirq`,`:1297`) | 03 |
| 驱动完成 | `q->mq_ops->complete` → `blk_mq_end_request()`(`:1165`)或 `blk_mq_end_request_batch()`(`:1186`) | 单个或批量(`io_comp_batch`);批量时 tag 延迟批量释放 | 03 |
| 分段完成 | `blk_update_request()`(`:974`) | 按已完成字节数推进 `rq->bio`,逐个 `bio_endio()`;`BLK_STS_*` 错误码转换与打印(`blk_print_req_error`) | 03 |
| 完整性 | `bio_endio()`(`block/bio.c:1909`)→ `__bio_integrity_endio()` | 读请求校验 PI,失败置 `BLK_STS_PROTECTION` | 08 |
| 加密 | `blk_crypto_fallback_decrypt_bio()` | fallback 模式下读完成后解密并拷回 | 10 |
| zone | `blk_zone_write_plug_complete_request`/`disk_zone_wplug_update_cond` | 更新 WP 偏移、zone 状态缓存,派发 `bio_list` 中的后续写 | 09 |
| rq_qos | `rq_qos_done()`/`wbt_done()`/`ioc_rqos_done()` | 唤醒等待者、记延迟、vtime 偿还 | 06 |
| 调度器 | `ops.completed_request`、`finish_request` | BFQ 的 service 记账、deadline 的统计 | 05 |
| 记账 | `blk_account_io_done()`、`blk_cgroup_io_start` 配对的 `blkg_iostat_update` | `/sys/block/*/stat`、`io.stat`、PSI | 01/06 |
| 释放 | `__blk_mq_free_request()`(`:819`)→ `blk_mq_put_tag()`(`block/blk-mq-tag.c:241`) | 放回 tag、唤醒 `sbitmap_queue` 等待者(`blk_mq_tag_wakeup_all`)、请求回 plug 缓存或 slab | 03 |
| 任务上下文完成 | `BIO_COMPLETE_IN_TASK` | 若 `bi_end_io` 可能睡眠,`bio_endio()` 不在 IRQ 中直接调用 | 02 |

### 3.5 控制面:用户态如何配置与观测块层

```mermaid
flowchart LR
    U["blockdev / mkfs / parted / fio / iostat / udev"]
    S["sysfs /sys/block/<dev>/<br/>queue/* scheduler nr_requests max_sectors_kb ...<br/>stat inflight size ro badblocks events<br/>mq/<hctx>/{nr_tags,cpu_list} integrity/ queue/crypto/ queue/independent_access_ranges/"]
    P["/proc/partitions、/proc/diskstats"]
    D["debugfs /sys/kernel/debug/block/<dev>/<br/>state requeue_list hctx*/dispatch|busy|tags sched/ rqos/ error_injection"]
    C["cgroup v2 io.stat io.max io.latency io.weight io.prio.class io.cost.*"]
    I["ioctl(2) block/ioctl.c<br/>BLKPG_* BLKRRPART BLKROSET BLKBSZSET BLKDISCARD BLKZEROOUT BLKFLSBUF<br/>BLKREPORTZONE* BLK*ZONE BLKCRYPTO* SG_IO(bsg)"]
    T["启动参数 blkdevparts= bdev_allow_write_mounted= root=PARTUUID="]
    U --> S
    U --> P
    U --> D
    U --> C
    U --> I
    U --> T
    S --> Q["request_queue.limits / nr_requests / elevator"]
    C --> R["rq_qos 链(blkcg 策略)"]
    I --> B["bdev.c / partitions / blk-zoned / blk-crypto / bsg"]
```

- **sysfs 是主通道**:所有限制类属性(`max_sectors_kb`、`nomerges`、`rq_affinity`、`io_timeout`、`write_cache`…)的写入都经 `queue_limits_commit_update()`(`block/blk-settings.c:551`)在冻结队列后更新 `q->limits`,保证并发 I/O 看到一致的 limits;`scheduler` 的写入经 `elv_iosched_store()`(`block/elevator.c:786`)切换调度器。
- **cgroup v2 `io.*`** 是策略入口:`io.max`(硬限)、`io.latency`、`io.weight`、`io.prio.class` 分别启用 throttle/iolatency/iocost/ioprio 策略(06 篇)。
- **ioctl** 是历史入口但仍在广泛使用:`BLKPG_*`(分区)、`BLKDISCARD`/`BLKZEROOUT`(映射到 `blkdev_issue_discard/zeroout`)、`BLKFLSBUF`(`invalidate_bdev`)、`BLKREPORTZONE*`/`BLK*ZONE`(zoned)、`BLKCRYPTO*`(加密密钥管理)、SG_IO(经 bsg 或 SCSI)。分发函数是 `blkdev_ioctl()`(`block/ioctl.c:747`)→ `blkdev_common_ioctl()`(`:648`)。
- **debugfs** 用于诊断:队列/hctx 的实时状态、调度器内部、rqos、错误注入(11 篇)。

### 3.6 旁路:调度器、rq_qos、flush、zone write plugging 在主干上的位置

```text
submit_bio                                                     blk_mq_complete_request
  └ submit_bio_noacct                                            └ blk_mq_end_request
      ├ blk_cgroup_bio_start            ← 06                         ├ bio_endio ×N
      ├ blk_throtl_bio(io.max)          ← 06                         │   ├ __bio_integrity_endio       ← 08
      └ submit_bio_noacct_nocheck                                     │   ├ blk_crypto_fallback_decrypt ← 10
          └ blk_mq_submit_bio                                         │   └ bi_end_io(fs)
              ├ bio_queue_enter                                       ├ rq_qos_done / wbt_done / ioc_rqos_done ← 06
              ├ __bio_split_to_limits        ← 04                    ├ elevator->completed_request        ← 05
              ├ bio_integrity_prep            ← 08                   ├ blk_zone_write_plug_complete_*    ← 09
              ├ blk_mq_attempt_bio_merge       ← 04/05               └ __blk_mq_free_request → put_tag
              ├ blk_zone_plug_bio              ← 09
              ├ blk_mq_get_new_requests
              │     ├ rq_qos_throttle(wbt/iolatency/iocost) ← 06
              │     └ alloc(sched tag 或 driver tag;elevator->limit_depth ← 05)
              ├ blk_crypto_rq_get_keyslot       ← 10
              ├ blk_insert_flush(PREFLUSH/FUA)  ← 04    排到 fq->flush_list,先发 flush_rq 再发数据
              ├ blk_add_rq_to_plug              (常态)
              └ blk_finish_plug
                    ├ 有 elevator:insert_requests → 调度器排序 → dispatch_request ← 05
                    └ 无 elevator / 直通:blk_mq_dispatch_rq_list → queue_rq
```

三类旁路的根本区别:

| 旁路 | 执行位置 | 看到的数据结构 | 典型用途 | 开销 |
| ---- | -------- | -------------- | -------- | ---- |
| **cgroup 策略(throttle/iolatency/iocost)** | `submit_bio_noacct()` 早期(throttle)或请求分配前(rq_qos) | `bio` + `blkg` | 多租户隔离、QoS | 中(可能睡眠) |
| **wbt** | rq_qos 链上,非 cgroup | `bio` + `rq_wb` | 抑制后台回写导致的延迟抖动 | 低 |
| **I/O 调度器** | 请求入队/下发之间 | `request` + `io_cq` | 排序、合并、按 prio 分配 tag、公平性 | 低–中 |
| **flush 状态机** | 请求分配后、入队前 | `request->flush` | 把 `REQ_PREFLUSH` 翻译成设备命令序列 | 低 |
| **zone write plugging** | `blk_mq_submit_bio()` 早期与完成路径 | `bio` + `blk_zone_wplug` | 保证每个 zone 只有一个 in-flight 顺序写 | 低 |
| **完整性 / 加密** | bio 级(提交前准备、完成后校验/解密) | `bio` + 元数据 | 端到端数据保护、静态加密 | 中 |

## 4. 关键代码走读

### 4.1 `block/genhd.c:999(genhd_device_init)` —— 一切的起点

```c
static int __init genhd_device_init(void)
{
	int error;

	error = class_register(&block_class);
	if (unlikely(error))
		return error;
	blk_dev_init();

	register_blkdev(BLOCK_EXT_MAJOR, "blkext");

	/* create top-level block dir */
	block_depr = kobject_create_and_add("block", NULL);
	return 0;
}

subsys_initcall(genhd_device_init);
```

- `class_register(&block_class)`:`/sys/class/block/` 先于任何磁盘存在;`disk_type`/`part_type` 两个 `device_type` 让同一个 class 下能区分整盘与分区(01 篇 §5)。
- `blk_dev_init()`(`block/blk-core.c:1314`)只做三件事:创建 `kblockd` 工作队列(`WQ_MEM_RECLAIM | WQ_HIGHPRI | WQ_PERCPU` —— unplug 影响时延,所以高优先级)、创建 `request_queue` 的 slab、创建 `/sys/kernel/debug/block`。注意它**不是**独立 initcall,而是被这里调用,所以 `blk_mq_init()`(同级别、链接顺序在后)运行时 `kblockd` 已就绪。
- `register_blkdev(BLOCK_EXT_MAJOR, "blkext")`:动态设备号的"宿主"主设备号;没有显式 major 的驱动(绝大多数现代驱动)都从 `blk_alloc_ext_minor()`(`:327`)拿 `(BLOCK_EXT_MAJOR, minor)`,`__add_disk()` 中 `disk->major = BLOCK_EXT_MAJOR`。
- `block_depr` 是 `/sys/block` 过渡目录,每个磁盘在其中放一个到 `/sys/devices/...` 的符号链接(`__add_disk()` 中 `sysfs_create_link(block_depr, ...)`),兼容旧工具。

### 4.2 `block/blk-core.c:817(submit_bio_noacct)` —— 第一道闸门

```c
void submit_bio_noacct(struct bio *bio)
{
	struct block_device *bdev = bio->bi_bdev;
	blk_status_t status = BLK_STS_IOERR;
	if ((bio->bi_opf & REQ_NOWAIT) && !bdev_nowait(bdev))
		goto not_supported;
	/* ... crypt ctx / should_fail_bio / bio_check_ro 检查 ... */
	if (!bio_flagged(bio, BIO_REMAPPED)) {
		if (unlikely(bio_check_eod(bio)))
			goto end_io;
		if (bdev_is_partition(bdev) &&
		    unlikely(blk_partition_remap(bio)))
			goto end_io;
	}
	if (op_is_flush(bio->bi_opf)) {
		if (!bdev_write_cache(bdev)) {
			bio->bi_opf &= ~(REQ_PREFLUSH | REQ_FUA);
			if (!bio_sectors(bio)) {	/* 纯 flush:直接当成功 */
				status = BLK_STS_OK;
				goto end_io;
			}
		}
	}
	/* ... switch (bio_op(bio)) 逐 op 检查设备能力 ... */
	if (blk_throtl_bio(bio))
		return;
	submit_bio_noacct_nocheck(bio, false);
	return;
/* ... */
}
```

- 这个函数是文件系统与 dm/md **重提交**的公共入口(`submit_bio()` 只是加了统计和 ioprio 的薄包装);所有"设备能不能做这件事"的判断都在这里一次做完,后面 `blk_mq_submit_bio()` 只需处理 blk-mq 自己的事。
- **`BIO_REMAPPED` 与分区重映射**:分区上的 bio 第一次进入时 `bi_iter.bi_sector` 是分区相对扇区,`blk_partition_remap()`(`:621`)加上 `bd_start_sect` 并把 `bi_bdev` 换成整盘后置位 `BIO_REMAPPED`;堆叠设备(dm)重提交时保留该标志,避免二次偏移。
- **flush 早过滤**:没有写缓存的设备收到 `REQ_PREFLUSH` 直接剥掉;纯 flush(`!bio_sectors`)当成功返回 —— 这让 bio-based 驱动(`BD_HAS_SUBMIT_BIO`)不必理解 flush 语义。
- `blk_throtl_bio()` 是唯一可能在这里"截留" bio 的地方(throttle 队列),所以它在 `submit_bio_noacct_nocheck()` 之前、在所有检查之后。

### 4.3 `block/blk-core.c:762(submit_bio_noacct_nocheck)` —— 递归控制与两条栈式设备的路径

```c
void submit_bio_noacct_nocheck(struct bio *bio, bool split)
{
	if (unlikely(blk_error_inject(bio)))
		return;

	blk_cgroup_bio_start(bio);

	if (!bio_flagged(bio, BIO_TRACE_COMPLETION)) {
		trace_block_bio_queue(bio);
		bio_set_flag(bio, BIO_TRACE_COMPLETION);
	}

	/*
	 * We only want one ->submit_bio to be active at a time, else stack
	 * usage with stacked devices could be a problem.  Use current->bio_list
	 * to collect a list of requests submitted by a ->submit_bio() method
	 * while it is active, and then process them after it returned.
	 */
	if (current->bio_list) {
		if (split)
			bio_list_add_head(&current->bio_list[0], bio);
		else
			bio_list_add(&current->bio_list[0], bio);
	} else if (!bdev_test_flag(bio->bi_bdev, BD_HAS_SUBMIT_BIO)) {
		__submit_bio_noacct_mq(bio);
	} else {
		__submit_bio_noacct(bio);
	}
}
```

- `current->bio_list` 是块层的**递归深度控制**:dm/md 这类堆叠驱动在自己的 `->submit_bio`/`queue_rq` 里会再次调用 `submit_bio()` 向下层提交;若允许递归,深层堆叠会耗尽内核栈。这里把嵌套提交攒到 `bio_list`,等当前 `->submit_bio` 返回后在 `__submit_bio_noacct()`(`:705`)的循环里按"下层优先、同层其次、更早提交的最后"排序后再处理(`lower`/`same` 两个链表)。
- `BD_HAS_SUBMIT_BIO`(`__add_disk()` 中对非 mq 驱动置位)区分两类设备:有 `->submit_bio` 的 bio-based 驱动(如 loop 旧模式、某些 dm 目标、zram)走 `__submit_bio_noacct()`,在 `__submit_bio()`(`:670`)中直接调 `disk->fops->submit_bio`;blk-mq 驱动则走更简单的 `__submit_bio_noacct_mq()`(`:749`),直接进入 `blk_mq_submit_bio()`。两类设备共享前面所有的检查。
- `split` 参数:拆分产生的"剩余" bio 必须**先于**本次新提交的 bio 处理(保证同一次写按序到达设备),所以加到链表头。

### 4.4 `block/blk-mq.c:3115(blk_mq_submit_bio)` —— 尾部的三分叉决策

```c
	if (op_is_flush(bio->bi_opf) && blk_insert_flush(rq))
		return;

	if (plug) {
		blk_add_rq_to_plug(plug, rq);
		return;
	}

	hctx = rq->mq_hctx;
	if ((rq->rq_flags & RQF_USE_SCHED) ||
	    (hctx->dispatch_busy && (q->nr_hw_queues == 1 || !is_sync))) {
		blk_mq_insert_request(rq, 0);
		blk_mq_run_hw_queue(hctx, true);
	} else {
		blk_mq_run_dispatch_ops(q, blk_mq_try_issue_directly(hctx, rq));
	}
	return;
```

- 前面的步骤(§1.2)都是"准备";这里是决定请求去哪的三分叉:
  1. **有 plug(常态)**:挂到 `current->plug->mq_list`,等 `blk_finish_plug()` 在提交者返回用户态/调度离开前统一刷出。这样一次 `writepages` 产生的几十个请求可以合并、批量取 tag(`nr_ios`)、并尽量以 `queue_rqs` 批量交给驱动。
  2. **无 plug 且走调度器**(`RQF_USE_SCHED`)或 **设备忙**(`dispatch_busy` 用 EWMA 跟踪驱动返回 `BLK_STS_RESOURCE` 的频率;单队列设备或异步 I/O 时不直接下发):插入调度器/ctx 队列并异步运行 hctx,避免提交者被驱动的资源等待阻塞。
  3. **无 plug 且设备空闲、同步 I/O**:`blk_mq_try_issue_directly()`(`:2761`)在提交者上下文直接 `queue_rq`,省去一次 hctx 运行与 `run_work` 调度 —— 这是 `O_DIRECT` + 高性能 NVMe 延迟最低的路径。
- `blk_mq_run_dispatch_ops()`(`block/blk-mq.h:458` 的宏)用 srcu 读锁(`BLK_MQ_F_BLOCKING` 驱动)或普通 RCU 读锁包裹 `queue_rq`;`blk_mq_quiesce_queue()` 借 `blk_mq_wait_quiesce_done()` 等待所有正在下发的请求退出读侧临界区。

### 4.5 `block/blk-mq.c:2109(blk_mq_dispatch_rq_list)` —— 把请求交给驱动

```c
	do {
		struct blk_mq_queue_data bd;
		rq = list_first_entry(list, struct request, queuelist);
		prep = blk_mq_prep_dispatch_rq(rq, get_budget);
		if (prep != PREP_DISPATCH_OK)
			break;
		list_del_init(&rq->queuelist);
		bd.rq = rq;
		bd.last = list_empty(list);
		ret = q->mq_ops->queue_rq(hctx, &bd);
		switch (ret) {
		case BLK_STS_OK:
			queued++;
			break;
		case BLK_STS_RESOURCE:
			needs_resource = true;
			fallthrough;
		case BLK_STS_DEV_RESOURCE:
			blk_mq_handle_dev_resource(rq, list);
			goto out;
		default:
			blk_mq_end_request(rq, ret);
		}
	} while (!list_empty(list));
out:
	/* If we didn't flush the entire list, we could have told the driver
	 * there was more coming, but that turned out to be a lie.  */
	if (!list_empty(list) || ret != BLK_STS_OK)
		blk_mq_commit_rqs(hctx, queued, false);
	/* ... 剩余请求 splice 到 hctx->dispatch;按 needs_restart/no_tag 决定立刻或延迟重跑 hctx ... */
```

- `bd.last`:告诉驱动"这是本批最后一个",驱动据此决定是否立刻写硬件 doorbell;若后面因 `BLK_STS_RESOURCE` 中断,`blk_mq_commit_rqs()` 补一次 `commit_rqs`,避免驱动等一个不会到来的"最后一个"。
- 三种"没发出去"的结果各有归宿:`BLK_STS_RESOURCE`(系统资源,如 DMA 映射失败)与 `BLK_STS_DEV_RESOURCE`(设备资源,如 NVMe 命令槽满)都把剩余请求放回 `hctx->dispatch`,但后者保证"在途 I/O 完成时会重跑队列",所以只在 `SCHED_RESTART` 置位时延迟 `BLK_MQ_RESOURCE_DELAY` 重跑,避免无谓的定时器;其他错误码(如 `BLK_STS_INVAL`)直接结束请求。
- 这段循环是 I/O 调度器与驱动之间唯一的接口:调度器的 `dispatch_request()`(05 篇)把请求从自己的结构中取出组成 `list`,最终也经此函数下发。

### 4.6 `block/blk-mq.c:1342(blk_mq_complete_request)` —— 完成路由

```c
bool blk_mq_complete_request_remote(struct request *rq)
{
	WRITE_ONCE(rq->state, MQ_RQ_COMPLETE);

	/* hctx 只映射一个 ctx,或轮询请求:总是本地完成 */
	if ((rq->mq_hctx->nr_ctx == 1 &&
	     rq->mq_ctx->cpu == raw_smp_processor_id()) ||
	     rq->cmd_flags & REQ_POLLED)
		return false;

	if (blk_mq_complete_need_ipi(rq)) {
		blk_mq_complete_send_ipi(rq);
		return true;
	}

	if (rq->q->nr_hw_queues == 1) {
		blk_mq_raise_softirq(rq);
		return true;
	}
	return false;
}

void blk_mq_complete_request(struct request *rq)
{
	if (!blk_mq_complete_request_remote(rq))
		rq->q->mq_ops->complete(rq);
}
```

- **为什么要路由**:完成路径要调 `bio_end_io`,它可能操作文件系统的 per-inode 状态、页缓存锁,这些数据在提交 CPU 上更热;并且 `QUEUE_FLAG_SAME_COMP`(`QUEUE_FLAG_MQ_DEFAULT` 默认置位)希望完成发生在提交 CPU(或至少同 cache 域、同容量 CPU,见 `blk_mq_complete_need_ipi()`,`:1261`)。
- **两种远程方式**:多队列设备用 IPI(`smp_call_function_single_async`,per-CPU `blk_cpu_csd`,第一个入队者触发),目标 CPU 的 `__blk_mq_complete_request_remote()` 把 `rq` 放进本 CPU `blk_cpu_done` 并 `raise_softirq(BLOCK_SOFTIRQ)`;单队列设备直接本 CPU 软中断。软中断里 `blk_done_softirq()`(`:1245`)批量 `blk_complete_reqs()`,摊薄了每个请求的开销。
- 返回 `false` 时在当前 CPU 直接 `->complete`,这是驱动最常用的 `blk_mq_end_request()`/`blk_mq_end_request_batch()` 入口。

## 5. 配置与开关

### 5.1 Kconfig 总览

| 选项 | 位置 | 作用 |
| ---- | ---- | ---- |
| `BLOCK` | `block/Kconfig:5`(`menuconfig`) | 块层总开关;`select FS_IOMAP`、`SBITMAP` |
| `BLOCK_LEGACY_AUTOLOAD` | `block/Kconfig` | 访问 `/dev` 节点时按 dev_t 自动 `request_module()`(`blk_probe_dev`) |
| `BLK_DEV_WRITE_MOUNTED` | `block/Kconfig` | 允许向已挂载的块设备缓冲区写入;`bdev_allow_write_mounted=` 启动参数 |
| `BLK_DEV_INTEGRITY` | `block/Kconfig` | T10 PI 完整性;`select CRC_T10DIF`、`CRC64`(08 篇) |
| `BLK_DEV_ZONED` | `block/Kconfig` | Zoned 块设备(09 篇) |
| `BLK_DEV_THROTTLING`、`BLK_CGROUP_IOLATENCY`、`BLK_CGROUP_IOCOST`、`BLK_CGROUP_IOPRIO` | `block/Kconfig` | 四个 cgroup io 策略(均 `depends on BLK_CGROUP`;throttle/iocost `select BLK_CGROUP_RWSTAT`/`BLK_RQ_ALLOC_TIME`)(06 篇) |
| `BLK_WBT`、`BLK_WBT_MQ` | `block/Kconfig` | 回写节流及其默认开启(06 篇) |
| `BLK_DEBUG_FS` | `block/Kconfig` | `/sys/kernel/debug/block/`(11 篇) |
| `BLK_SED_OPAL` | `block/Kconfig` | TCG Opal(11 篇) |
| `BLK_INLINE_ENCRYPTION`、`BLK_INLINE_ENCRYPTION_FALLBACK` | `block/Kconfig` | 内联加密及 crypto API 回退(10 篇) |
| `BLK_ERROR_INJECTION` | `block/Kconfig` | debugfs 错误注入(11 篇) |
| `BLK_PM` | `block/Kconfig`(`def_bool PM`) | 运行时 PM 钩子(11 篇) |
| `BLK_DEV_BSG_COMMON`、`BLK_DEV_BSGLIB` | `block/Kconfig` | bsg 字符设备与传输库(11 篇) |
| `BLK_ICQ`、`BLK_RQ_ALLOC_TIME`、`BLK_CGROUP_RWSTAT`、`BLK_CGROUP_PUNT_BIO`、`BLK_MQ_STACKING`、`BLOCK_HOLDER_DEPRECATED` | `block/Kconfig` | 由其他选项 `select` 的内部开关 |
| `MQ_IOSCHED_DEADLINE`(默认 y)、`MQ_IOSCHED_KYBER`、`IOSCHED_BFQ`、`BFQ_GROUP_IOSCHED`、`BFQ_CGROUP_DEBUG` | `block/Kconfig.iosched` | 三个调度器(05 篇) |
| `BLK_CGROUP` | `init/Kconfig` | cgroup io 控制器(06 篇) |
| `MSDOS_PARTITION`、`EFI_PARTITION`、`CMDLINE_PARTITION`、`PARTITION_ADVANCED` 及十余种 `*_PARTITION` | `block/partitions/Kconfig` | 分区表解析器(07 篇) |
| `FAIL_MAKE_REQUEST` | `lib/Kconfig.debug` | `/sys/kernel/debug/fail_make_request` 故障注入(11 篇) |

### 5.2 sysfs / proc / debugfs / 模块参数

| 入口 | 实现文件 | 典型条目 | 详见 |
| ---- | -------- | -------- | ---- |
| `/sys/block/<dev>/` | `block/genhd.c` | `size`、`ro`、`removable`、`hidden`、`range`、`capability`、`stat`、`inflight`、`alignment_offset`、`discard_alignment`、`diskseq`、`partscan`、`badblocks`、`events`、`events_async`、`events_poll_msecs`、`device/`、`slaves/`、`holders/`、`bdi` | 01/11 |
| `/sys/block/<dev>/<part>/` | `block/genhd.c`、`block/partitions/core.c` | `partition`、`start`、`size`、`ro`、`stat`、`inflight`、`whole_disk`、`uevent` | 01/07 |
| `/sys/block/<dev>/queue/` | `block/blk-sysfs.c`、`block/elevator.c` | `scheduler`、`nr_requests`、`async_depth`、`read_ahead_kb`、`max_sectors_kb`、`max_hw_sectors_kb`(只读)、`max_segments`、`max_segment_size`、`discard_*`、`write_zeroes_unmap_max_bytes`、`write_cache`、`fua`、`rotational`、`add_random`、`iostats`、`nomerges`、`rq_affinity`、`io_poll`、`io_timeout`、`zoned`、`nr_zones`、`chunk_sectors`、`zone_append_max_bytes`、`max_open_zones`、`max_active_zones`、`write_granularity`、`zoned_qd1_writes`、`wbt_lat_usec`、`iosched/*`、`crypto/*`、`independent_access_ranges/*` | 04/05/06/09/10/11 |
| `/sys/block/<dev>/integrity/` | `block/blk-integrity.c` | `format`、`tag_size`、`protection_interval_bytes`、`read_verify`、`write_generate`、`device_is_integrity_capable` | 08 |
| `/sys/block/<dev>/mq/<hctx>/` | `block/blk-mq-sysfs.c` | `nr_tags`、`nr_reserved_tags`、`cpu_list` | 11 |
| `/sys/block/<dev>/queue/crypto/` | `block/blk-crypto-sysfs.c` | 内联加密能力 | 10 |
| `/proc/partitions`、`/proc/diskstats` | `block/genhd.c` | 分区表与统计快照 | 01 |
| `/sys/kernel/debug/block/<dev>/` | `block/blk-mq-debugfs.c` | `state`、`requeue_list`、`pm_only`、`hctx<N>/{dispatch,busy,state,flags,type,ctx_map,tags,tags_bitmap,sched_tags,sched_tags_bitmap,active,dispatch_busy,...}`、`sched*/`、`rqos/`、`error_injection` | 03/05/06/11 |
| 模块参数 | 各文件 | `events_dfl_poll_msecs`(disk-events)、`blkcg_debug_stats`(blk-cgroup)、`num_prealloc_crypt_ctxs`/`num_keyslots`/`num_prealloc_bounce_pg`/`num_prealloc_fallback_crypt_ctxs`(blk-crypto) | 06/10/11 |
| 启动参数 | | `blkdevparts=`(cmdline 分区)、`root=PARTUUID=/PARTLABEL=/dev/...`(early_lookup)、`bdev_allow_write_mounted=` | 07 |

## 6. 与其他模块的交互

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [00-block-overview.md](./00-block-overview.md) | 块层整体架构(分层、提交/完成主干、初始化、所有权关系、控制面、v7.3.9 差异) | `block/blk-core.c`、`block/blk-mq.c`、`block/genhd.c` |
| 01 | [01-block-bdev.md](./01-block-bdev.md) | 块设备文件层(`gendisk`/`block_device`/bdev inode、`add_disk`/`del_gendisk`、打开/claim/freeze、缓冲读写与 O_DIRECT、ioctl、ioprio、sysfs/proc) | `block/bdev.c`、`block/fops.c`、`block/genhd.c`、`block/holder.c`、`block/ioctl.c`、`block/ioprio.c` |
| 02 | [02-block-bio.md](./02-block-bio.md) | bio(字段、`bio_vec`/`bvec_iter`、`bio_set` 与分配、加页/用户页/bounce、clone/chain、拆分、`bio_endio`、`submit_bio` 检查) | `block/bio.c`、`include/linux/bio.h`、`include/linux/blk_types.h` |
| 03 | [03-block-blk-mq.md](./03-block-blk-mq.md) | blk-mq 核心(`request_queue`/`ctx`/`hctx`/`tags`、队列与 tag set 建立、提交/plug/下发、运行队列、tag、完成(IPI/软中断/批量)、同步执行、超时、requeue、freeze/quiesce、CPU 热插拔、`nr_hw_queues` 更新、DMA 辅助) | `block/blk-mq.c`、`block/blk-mq-tag.c`、`block/blk-mq-cpumap.c`、`block/blk-timeout.c`、`block/blk-mq-dma.c` |
| 04 | [04-block-queue-limits.md](./04-block-queue-limits.md) | `request_queue` 与队列限制(`queue_limits` 全字段、校验、堆叠、sysfs、合并、拆分、flush 状态机、`blk-lib`、`blk-map`) | `block/blk-settings.c`、`block/blk-sysfs.c`、`block/blk-merge.c`、`block/blk-flush.c`、`block/blk-lib.c`、`block/blk-map.c` |
| 05 | [05-block-iosched.md](./05-block-iosched.md) | I/O 调度器(elevator 框架、切换、`blk_mq_sched_*`、io_context/io_cq、mq-deadline、kyber、BFQ/WF2Q+) | `block/elevator.c`、`block/blk-mq-sched.c`、`block/mq-deadline.c`、`block/kyber-iosched.c`、`block/bfq-*.c`、`block/blk-ioc.c` |
| 06 | [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md) | cgroup IO 控制器与 rq_qos(`blkcg`/`blkg`、策略注册、throttle、iolatency、iocost、ioprio、wbt、blk-stat) | `block/blk-cgroup*.c`、`block/blk-rq-qos.c`、`block/blk-throttle.c`、`block/blk-iolatency.c`、`block/blk-iocost.c`、`block/blk-wbt.c` |
| 07 | [07-block-partitions.md](./07-block-partitions.md) | 分区(`check_part[]`、MBR/GPT、`add_partition`、BLKPG、`blkdevparts=`、`early_lookup_bdev`) | `block/partitions/`、`block/early-lookup.c` |
| 08 | [08-block-integrity.md](./08-block-integrity.md) | 数据完整性(T10 PI/DIX、`bio_integrity_payload`、生成/校验、fs/auto、limits/sysfs) | `block/bio-integrity*.c`、`block/t10-pi.c`、`block/blk-integrity.c` |
| 09 | [09-block-zoned.md](./09-block-zoned.md) | Zoned 块设备(zone 模型、报告/管理、zone write plugging、QD=1 模式) | `block/blk-zoned.c`、`include/uapi/linux/blkzoned.h` |
| 10 | [10-block-crypto.md](./10-block-crypto.md) | 内联加密(`blk_crypto_profile`/keyslot、`bio_crypt_ctx`、ioctl 密钥管理、fallback) | `block/blk-crypto*.c`、`include/linux/blk-crypto*.h` |
| 11 | [11-block-misc.md](./11-block-misc.md) | 辅助子模块(badblocks、disk events、SED Opal、bsg、IA ranges、错误注入、PM、`mq` sysfs、debugfs) | `block/badblocks.c`、`block/disk-events.c`、`block/sed-opal.c`、`block/bsg*.c`、`block/blk-ia-ranges.c`、`block/error-injection.c`、`block/blk-pm.c`、`block/blk-mq-sysfs.c`、`block/blk-mq-debugfs.c` |

### 6.2 与其他子系统的的关系

- **软中断与 IPI**:`BLOCK_SOFTIRQ` → `blk_done_softirq()` 是多队列设备完成路径的默认执行上下文;`smp_call_function_single_async()` 把完成路由到提交 CPU —— 见 [08-softirq.md](../interrupt/08-softirq.md)。
- **硬中断**:驱动中断处理程序调用 `blk_mq_complete_request()`;NVMe 的每 CPU 中断、线程化中断(`force_irqthreads()` 会让 `blk_mq_complete_need_ipi()` 改为本地完成)影响路由决策 —— 见 [07-irq.md](../interrupt/07-irq.md)。
- **RCU**:`blk_mq_complete_request_remote()`、`blkcg_gq` 的释放、`elevator` 切换、`blk_crypto_profile` 的销毁、`zones_cond` 缓存都依赖 RCU;`blk_mq_freeze_queue()` 的 `q_usage_counter` 则用 percpu_ref —— 见 [20-rcu.md](../sync/20-rcu.md)、[55-percpu-sync.md](../sync/55-percpu-sync.md)。
- **锁**:`q->q_usage_counter` + `mq_freeze_lock`(freeze 与 `blk_queue_enter` 的协议)、`hctx->lock`(dispatch 链表)、`q->elevator_lock`/`sysfs_lock`/`limits_lock`(配置变更)、`disk->open_mutex`(打开/删除/分区扫描)、`bd_holder_lock`(claim)、sbitmap 的 `wq_lock` —— 见 [19-lock.md](../sync/19-lock.md)。
- **等待队列与完成量**:`blk_mq_get_tag()` 等待 tag(`sbitmap_queue` 的 `ws[]`)、`rq_qos_wait()`、`blk_mq_freeze_queue_wait()`、`blk_execute_rq()` 的 `completion`、`blk_zone_wplug` 的等待 —— 见 [49-wait-queue.md](../sync/49-wait-queue.md)、[50-completion-semaphore.md](../sync/50-completion-semaphore.md)。
- **工作队列与内核线程**:`kblockd`(`WQ_HIGHPRI`,unplug/requeue)、每 hctx 的 `run_work`、`kintegrityd_wq`、`blk_crypto_wq`、`zone_wplugs_wq` 及其 kthread、`ioc_timer_fn` 的 timer、`throtl_pending_timer` —— 见 [21-workqueue.md](../sync/21-workqueue.md)、[62-kthread.md](../process/62-kthread.md)。
- **per-CPU 与原子**:`blk_cpu_done`/`blk_cpu_csd`、`bio_alloc_cache`、`blk_mq_ctx`、`hctx->dispatch_busy` 的 EWMA、`sbitmap_queue` 的 ` wakeup` 批次(`blk_mq_update_wake_batch`)、`bio->__bi_remaining` 的 `atomic_dec_and_test` 触发 `bio_endio` —— 见 [54-atomic-barrier.md](../sync/54-atomic-barrier.md)。
- **内存管理**:bio/bvec 的 slab 与 mempool、`blk_rq_map_user()` 对用户页的 pin(GUP)、bounce 页、大 folio 支持(`bio_add_folio`)、页缓存回写(`writeback` → `submit_bio`)与 `BDI` limits(`blk_apply_bdi_limits`)—— 见 [13-mm-slub.md](../memory/13-mm-slub.md)、[48-mm-gup.md](../memory/48-mm-gup.md)、[35-mm-page-cache.md](../memory/35-mm-page-cache.md)。
- **进程与调度**:`current->plug`(插批绑定在 `task_struct` 上,`schedule()` 时 `blk_flush_plug()`)、`io_context` 按进程缓存调度器状态、ioprio 从 nice 值推导(`get_current_ioprio`)、PSI 的 `io.pressure` —— 见 [06-task-struct.md](../process/06-task-struct.md)、[05-sched.md](../process/05-sched.md)。
- **VFS 与系统调用**:块设备文件是 bdev 伪文件系统上的 inode,`blkdev_fops` 对接 VFS(`read_iter`/`write_iter`/`fsync`/`fallocate`/`mmap`/`splice`/`uring_cmd`);缓冲写走 iomap 到页缓存;`blkdev_ioctl` 经 `->unlocked_ioctl` 分发 —— 见 [15-vfs-inode.md](../vfs/15-vfs-inode.md)、[17-vfs-file.md](../vfs/17-vfs-file.md)、[18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[10-syscall.md](../syscall/10-syscall.md)。
- **文件系统**:ext4/xfs/btrfs 通过 `submit_bio()` 回写,用 `REQ_PREFLUSH`/`REQ_FUA` 实现日志落盘、`blkdev_issue_flush()`/`blkdev_issue_zeroout()`/`blkdev_issue_discard()` 实现持久化与 fallocate、`bio_integrity`/fs PI、fscrypt 的 `bio_crypt_set_ctx()`;iomap 见 [12-fs-netfs-iomap.md](../fs/12-fs-netfs-iomap.md)、[06-fs-ext4.md](../fs/06-fs-ext4.md)。
- **设备驱动模型**:`gendisk` 通过 `part0->bd_device` 嵌入 `struct device`,注册到 `/sys/class/block`、`/sys/block/<dev>`、`/sys/dev/block/<major>:<minor>`;devtmpfs 自动创建 `/dev/<name>`;uevent 由 `disk_uevent()`/`part_uevent()` 发出;PM 回调经 `blk_pre/post_runtime_suspend/resume()` 与 `q->pm_only` —— 见 [22-driver-overview.md](../driver/22-driver-overview.md)、[23-driver-model.md](../driver/23-driver-model.md)、[25-sysfs.md](../driver/25-sysfs.md)、[29-driver-pm.md](../driver/29-driver-pm.md)、[30-chardev.md](../driver/30-chardev.md)。
- **内核模块**:调度器、cgroup 策略、分区解析器都可以是模块;`elv_iosched_load_module()` 在写 `scheduler` 时 `request_module()`;`BLOCK_LEGACY_AUTOLOAD` 的 `blk_request_module()` —— 见 [00-module-overview.md](../module/00-module-overview.md)。

## 7. 参考资料

- `Documentation/block/index.rst` —— 块层文档总入口
- `Documentation/block/blk-mq.rst` —— blk-mq 的设计、tag/CPU 映射、驱动 API(`queue_rq`/`complete`/`map_queues`)
- `Documentation/block/biovecs.rst` —— 多页 bvec 与 `bio_vec` 迭代规则(02 篇)
- `Documentation/block/writeback_cache_control.rst` —— 写缓存控制(`write_cache`/`fua`/flush 语义,04 篇)
- `Documentation/block/switching-sched.rst`、`deadline-iosched.rst`、`kyber-iosched.rst`、`bfq-iosched.rst` —— 调度器(05 篇)
- `Documentation/block/ioprio.rst` —— I/O 优先级(01/05/06 篇)
- `Documentation/block/stat.rst` —— `blk-stat` 回调与延迟统计(06 篇)
- `Documentation/block/cmdline-partition.rst` —— `blkdevparts=`(07 篇)
- `Documentation/block/data-integrity.rst` —— T10 PI(08 篇)
- `Documentation/block/inline-encryption.rst` —— blk-crypto(10 篇)
- `Documentation/block/error-injection.rst`、`null_blk.rst`、`ublk.rst`、`pr.rst` —— 测试与辅助(11 篇;`null_blk` 是学习 blk-mq 驱动写的最佳样例)
- `Documentation/admin-guide/cgroup-v2.rst`(io 控制器)、`Documentation/admin-guide/cgroup-v1/blkio-controller.rst` —— cgroup IO(06 篇)
- `Documentation/admin-guide/blockdev/`(`zoned_loop.rst`、`zram.rst`、`nbd.rst` 等)、`Documentation/filesystems/zonefs.rst` —— zoned 与块设备驱动(09 篇)
- 相关文档:本系列 01–11 篇见 §6.1;基础机制见 [08-softirq.md](../interrupt/08-softirq.md)、[20-rcu.md](../sync/20-rcu.md)、[19-lock.md](../sync/19-lock.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[21-workqueue.md](../sync/21-workqueue.md)
