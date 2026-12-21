# 04 request_queue:队列限制、合并、flush 与 blk-lib

> **对应源码**:`include/linux/blkdev.h`(`struct queue_limits`、`struct request_queue`、`BLK_FEAT_*`/`BLK_FLAG_*`/`QUEUE_FLAG_*`、`queue_*`/`bdev_*` 内联访问器)、`block/blk-settings.c`、`block/blk-sysfs.c`、`block/blk-merge.c`、`block/blk-flush.c`、`block/blk-lib.c`、`block/blk-map.c`、`block/blk.h`
> **内核版本**:v7.3.9

## 1. 概述

块层介于"提交任意大小、任意对齐的 bio"的上层与"只能接受受限大小、段数、对齐的请求"的设备驱动之间,这段落差由三组机制填补:

1. **队列限制(queue limits)**:每个 `struct request_queue` 持有一份 `struct queue_limits`,记录设备的块大小、最大 I/O、段数、discard/zeroes/zoned/atomic writes 能力等。驱动通过 `blk_set_default_limits()`/`queue_limits_set()` 建立,用户通过 `/sys/block/<dev>/queue/*` 调整,dm/md 通过 `blk_stack_limits()` 合并底层设备的限制;所有路径最终都要经过 `blk_validate_limits()` 校验。
2. **拆分与合并**:`bio_split_to_limits()` 把超出限制的 bio 切成合法片段;`blk_attempt_plug_merge()`/`blk_mq_sched_try_merge()` 等则把相邻的小 I/O 合成一个请求以减少下发次数。
3. **flush 状态机与同步原语**:`blk-flush.c` 把 `REQ_PREFLUSH`/`REQ_FUA` 分解为 PREFLUSH → DATA → POSTFLUSH 序列并合并同一硬件队列上的 flush 请求;`blk-lib.c` 提供 discard/zeroout/flush 的"造 bio 并同步等待"封装;`blk-map.c` 为 passthrough 请求(SCSI SG_IO 等)映射用户/内核缓冲。

本篇是 [03-block-blk-mq.md](./03-block-blk-mq.md) 的"策略层"补充:03 篇讲 bio 如何变成 request 并下发,本篇讲 request 在变成之前被怎样裁剪、合并、排序。

## 2. 关键数据结构

### 2.1 `struct request_queue`:本篇关注的字段

`struct request_queue` 定义于 `include/linux/blkdev.h:488`(struct request_queue),全貌见 [03-block-blk-mq.md](./03-block-blk-mq.md)。与本篇相关的字段:

| 字段 | 含义 | 受谁保护 |
| ---- | ---- | -------- |
| `limits` | `struct queue_limits`,设备能力与限制的**唯一真相** | `q->limits_lock` |
| `queue_flags` | `unsigned long` 位图,`QUEUE_FLAG_*`(`include/linux/blkdev.h:663` 起) | 原子位操作 `blk_queue_flag_set/clear` |
| `limits_lock` | 互斥锁,"Protects queue limits and also sysfs attribute read_ahead_kb" | — |
| `elevator_lock` | 保护 `nr_requests`、`async_depth`、elevator 切换 | — |
| `nr_requests` / `async_depth` | 可分配请求数上限 / 异步请求数上限(`nr_requests` 的子集) | `elevator_lock` |
| `queue_depth` | 驱动报告的硬件队列深度 | 驱动设置,`blk_set_queue_depth` |
| `rq_timeout` | 请求超时 jiffies,对应 sysfs `io_timeout` | `WRITE_ONCE`/`READ_ONCE` |
| `last_merge` | 最近一次合并成功的 request,调度器插入时的快速合并候选 | `q->queue_lock` |
| `fq` / `flush_list` | flush 机制:`fq` 是 `struct blk_flush_queue`,`flush_list` 是等待下发的 flush 请求 | `fq->mq_flush_lock` / `requeue_lock` |

### 2.2 `struct queue_limits`:分组讲解

定义于 `include/linux/blkdev.h:380`(struct queue_limits),约 60 个字段。按用途分组如下。

#### 2.2.1 能力位 `features`(`blk_features_t`)

驱动在 `features` 中声明"支持什么"。`include/linux/blkdev.h:315` 起逐位定义:

| 位 | 宏 | 含义 / 谁消费 |
| -- | -- | ------------- |
| 0 | `BLK_FEAT_WRITE_CACHE` | 设备有易失写缓存;flush 状态机据此决定是否需要 PREFLUSH/POSTFLUSH(`blk_queue_write_cache`) |
| 1 | `BLK_FEAT_FUA` | 支持 FUA(Force Unit Access,写完成即落盘);没有 WRITE_CACHE 时在校验阶段被清掉 |
| 2 | `BLK_FEAT_ROTATIONAL` | 旋转介质;影响 `blk_apply_bdi_limits` 的预读计算与 `zoned_qd1_writes` 默认值 |
| 3 | `BLK_FEAT_ADD_RANDOM` | 为内核熵池贡献随机数 |
| 4 | `BLK_FEAT_IO_STAT` | 做磁盘/分区级 I/O 统计(`part_stat`) |
| 5 | `BLK_FEAT_STABLE_WRITES` | 回写期间不得修改页内容(bcache 等);`bdev_stable_writes()` 还会把 T10 PI 校验也视为需要稳定写 |
| 6 | `BLK_FEAT_SYNCHRONOUS` | 总在提交上下文完成(如 nullb 的 memory backend) |
| 7 | `BLK_FEAT_NOWAIT` | 支持 `REQ_NOWAIT`;堆叠时需全部底层设备支持 |
| 8 | `BLK_FEAT_DAX` | 支持 DAX |
| 9 | `BLK_FEAT_POLL` | 支持 I/O 轮询;堆叠时需全部底层支持 |
| 10 | `BLK_FEAT_ZONED` | zoned 设备(`blk_queue_is_zoned()` 同时要求 `CONFIG_BLK_DEV_ZONED`) |
| 12 | `BLK_FEAT_PCI_P2PDMA` | 支持 PCI(e) P2P 请求;堆叠时需全部底层支持 |
| 13 | `BLK_FEAT_SKIP_TAGSET_QUIESCE` | 在 `blk_mq_(un)quiesce_tagset` 中跳过此队列(驱动自行管理) |
| 14 | `BLK_FEAT_ATOMIC_WRITES` | 支持原子写 |
| 15 | `BLK_FEAT_RAID_PARTIAL_STRIPES_EXPENSIVE` | "undocumented magic for bcache":条带部分写代价高 |

`BLK_FEAT_INHERIT_MASK`(`include/linux/blkdev.h:363`)是 `blk_stack_limits()` 直接按位或继承的子集:WRITE_CACHE、FUA、ROTATIONAL、STABLE_WRITES、ZONED、RAID_PARTIAL_STRIPES_EXPENSIVE。NOWAIT/POLL/PCI_P2PDMA 则采用"顶层先置位、任一底层不支持就清掉"的与逻辑(`block/blk-settings.c:786(blk_stack_limits)`)。

#### 2.2.2 内部标志 `flags`(`blk_flags_t`)

| 宏 | 定义 | 含义 |
| -- | ---- | ---- |
| `BLK_FLAG_WRITE_CACHE_DISABLED` | `include/linux/blkdev.h:372` | 用户通过 sysfs `write_cache` 关闭了写缓存:仍宣称 WRITE_CACHE,但 `blk_queue_write_cache()` 返回 false,不再下发 FLUSH/FUA |
| `BLK_FLAG_MISALIGNED` | `include/linux/blkdev.h:375` | 堆叠对齐失败,`alignment_offset` 无定义;`bdev_alignment_offset()` 返回 -1 |
| `BLK_FLAG_IOSTATS_PASSTHROUGH` | `include/linux/blkdev.h:378` | 对 passthrough 请求也做 I/O 统计(sysfs `iostats_passthrough`) |

#### 2.2.3 尺寸类限制(单位:512B 扇区)

| 字段 | 含义 | 由谁设置 |
| ----- | ---- | -------- |
| `max_hw_sectors` | 单个请求硬件上限 | 驱动;默认 `BLK_SAFE_MAX_SECTORS`(255) |
| `max_dev_sectors` | 设备级额外上限(SCSI ULP 设置,常为 0 = 不限) | 驱动/ULP |
| `max_user_sectors` | 用户通过 `max_sectors_kb` 设置的上限,0 = 未设置 | sysfs |
| `max_sectors` | **派生值**:`min(min_not_zero(max_hw_sectors, max_dev_sectors), 上限)`,见 §4.1 | `blk_validate_limits` 计算 |
| `chunk_sectors` | 边界:请求不得跨越 `chunk_sectors` 的整数倍(RAID 条带、zone 大小) | 驱动;堆叠时取 gcd |

#### 2.2.4 段边界类限制

| 字段 | 含义 |
| ----- | ---- |
| `seg_boundary_mask` | 同一段(segment)内相邻 bvec 的物理地址必须满足 `(addr1 \| mask) == ((addr2 + len - 1) \| mask)`,默认 `BLK_SEG_BOUNDARY_MASK`(0xFFFFFFFF) |
| `virt_boundary_mask` | 若非 0,bvec 起止地址都必须对齐到该掩码+1(无 SG gap 的设备,如 virtio);合并与拆分时用 `bvec_gap_to_prev()` 检查 |
| `max_segment_size` | 单段最大字节数;默认 `BLK_MAX_SEGMENT_SIZE`(64 KiB) |
| `max_fast_segment_size` | 快速路径判定阈值,`min(min(max_segment_size, seg_boundary_mask+1), PAGE_SIZE)`,供 `bio_may_need_split()`/`bio_split_io_at()` 用 |
| `max_segments` | 单请求最多物理段数(`unsigned short`),默认 `BLK_MAX_SEGMENTS`(128) |
| `max_integrity_segments` | 完整性数据最多段数 |
| `dma_alignment` | DMA 地址与长度对齐掩码(如 511 = 512B 对齐);默认 `SECTOR_SIZE - 1` |
| `dma_pad_mask` | DMA 长度的额外填充掩码,与 `dma_alignment` 一起构成 `blk_lim_dma_alignment_and_pad()` |

#### 2.2.5 块大小与对齐(单位:字节)

| 字段 | 含义 |
| ----- | ---- |
| `logical_block_size` | 逻辑块大小,所有 I/O 的最小寻址单位;默认 512,合法范围 `[512, BLK_MAX_BLOCK_SIZE]` 且为 2 的幂(`include/linux/blkdev.h:290`(BLK_MAX_BLOCK_SIZE),THP 开启时 64 KiB,否则 PAGE_SIZE) |
| `physical_block_size` | 物理块大小,≥ 逻辑块,2 的幂;`get_max_io_size()` 尽量让请求结尾对齐到它 |
| `alignment_offset` | 分区/设备起点相对物理块边界的偏移,`< physical_block_size` |
| `io_min` | 最小 I/O 大小,默认 = `physical_block_size` |
| `io_opt` | 最优 I/O 大小(RAID 条带),按物理块大小向下取整;影响预读与 `max_sectors` 上限 |

#### 2.2.6 discard / write zeroes / zone / atomic writes / write streams / integrity

| 组 | 字段 | 说明 |
| -- | ---- | ---- |
| discard | `max_hw_discard_sectors`、`max_user_discard_sectors`、`max_discard_sectors`(= min(hw, user))、`discard_granularity`、`discard_alignment`、`max_discard_segments`、`max_secure_erase_sectors` | `max_discard_sectors == 0` 表示不支持;此时 `discard_granularity` 被强制清 0。`max_discard_segments > 1` 时驱动可一次接收多个不连续 range(`blk_discard_mergable()`) |
| write zeroes | `max_write_zeroes_sectors`、`max_hw_wzeroes_unmap_sectors`、`max_user_wzeroes_unmap_sectors`、`max_wzeroes_unmap_sectors`(= min(hw, user)) | unmap 三元组表示"写零时解除映射"的上限;hw 值必须为 0 或等于 `max_write_zeroes_sectors` |
| zone | `max_hw_zone_append_sectors`、`max_zone_append_sectors`、`zone_write_granularity`、`max_open_zones`、`max_active_zones` | `max_zone_append_sectors` 是派生值:`min_not_zero(hw, min(chunk_sectors, max_hw_sectors))`;hw 为 0 时块层模拟 zone append(`queue_emulates_zone_append()`)。非 zoned 设备上这些字段必须全 0 |
| atomic writes | `atomic_write_hw_max`、`atomic_write_max_sectors`、`atomic_write_hw_boundary`、`atomic_write_boundary_sectors`、`atomic_write_hw_unit_min`、`atomic_write_unit_min`、`atomic_write_hw_unit_max`、`atomic_write_unit_max` | `hw_*` 由驱动设置,其余由 `blk_atomic_writes_update_limits()` 派生;单位为字节(`*_sectors` 除外)。任一校验失败则整组清零 |
| write streams | `max_write_streams`(unsigned short)、`write_stream_granularity` | 写流(FFU 流)能力,分区上 `bdev_max_write_streams()` 返回 0 |
| integrity | `struct blk_integrity integrity`(`include/linux/blkdev.h:119`(struct blk_integrity)):`flags`、`csum_type`、`metadata_size`、`pi_offset`、`interval_exp`、`tag_size`、`pi_tuple_size` | T10 PI/CRC64 元数据格式;细节见 [08-block-integrity.md](./08-block-integrity.md) |

### 2.3 内联访问器

`include/linux/blkdev.h:1228`(blk_default_limits)之后是一组单行访问器。`queue_*()` 接受 `struct request_queue *`,`bdev_*()` 接受 `struct block_device *` 并通过 `bdev_limits()`(`include/linux/blkdev.h:1235`(bdev_limits))取 `bdev_get_queue(bdev)->limits`:

- 尺寸/边界:`queue_max_sectors()`(`include/linux/blkdev.h:1250`(queue_max_sectors))、`queue_max_bytes()`、`queue_max_hw_sectors()`、`queue_max_segments()`、`queue_max_segment_size()`、`queue_segment_boundary()`、`queue_virt_boundary()`、`queue_dma_alignment()`;块大小:`bdev_logical_block_size()`、`bdev_physical_block_size()`、`bdev_io_min()`、`bdev_io_opt()`。
- 能力:`blk_queue_write_cache()`(`include/linux/blkdev.h:1414`(blk_queue_write_cache))= `WRITE_CACHE && !WRITE_CACHE_DISABLED`;`bdev_write_cache()`、`bdev_fua()`(`include/linux/blkdev.h:1425`(bdev_fua))、`bdev_nowait()`、`bdev_stable_writes()`(`include/linux/blkdev.h:1408`(bdev_stable_writes))、`bdev_rot()`、`bdev_synchronous()`。
- zoned/discard/zeroes/atomic:`blk_queue_is_zoned()`(`include/linux/blkdev.h:748`(blk_queue_is_zoned))要求 `CONFIG_BLK_DEV_ZONED`;`bdev_is_zoned()`(`include/linux/blkdev.h:1435`(bdev_is_zoned))、`bdev_zone_sectors()`(= `chunk_sectors`)、`queue_emulates_zone_append()`(`include/linux/blkdev.h:1280`(queue_emulates_zone_append));`bdev_max_discard_sectors()`、`bdev_discard_granularity()`、`bdev_write_zeroes_sectors()`;`queue_atomic_write_*_bytes()`、`bdev_can_atomic_write()`(`include/linux/blkdev.h:1766`(bdev_can_atomic_write),分区起点必须对齐)。

### 2.4 flush 状态机的承载结构

- `struct blk_flush_queue`(`block/blk.h:35`(blk_flush_queue)):每个 blk-mq 硬件队列(`hctx->fq`)一个。字段 `flush_pending_idx`/`flush_running_idx`(双缓冲索引)、`flush_queue[2]`(等待 flush 的请求链表)、`flush_data_in_flight`(正在执行 DATA 步骤的请求数)、`flush_pending_since`(C3 超时起点)、`flush_rq`(预分配的 flush 请求)、`rq_status`。
- `rq->flush`(`include/linux/blk-mq.h:207`):`seq` 记录已完成的步骤位图,`saved_end_io` 保存进入状态机前的 `end_io`。
- `RQF_FLUSH_SEQ`:标记请求正处于 flush 序列中;`req_bio_endio()` 据此避免在 DATA 完成时提前结束 bio。
- 步骤常量 `block/blk-flush.c:78`(enum):`REQ_FSEQ_PREFLUSH`(1<<0)、`REQ_FSEQ_DATA`(1<<1)、`REQ_FSEQ_POSTFLUSH`(1<<2)、`REQ_FSEQ_DONE`(1<<3);`FLUSH_PENDING_TIMEOUT = 5 * HZ`。
- 请求标志来源:`REQ_PREFLUSH`/`REQ_FUA`(`include/linux/blk_types.h:426` 起)属于 `REQ_NOMERGE_FLAGS`,带它们的 bio/request 永不参与普通合并;`op_is_flush()` 只看这两位。

### 2.5 sysfs 条目 `struct queue_sysfs_entry`

`block/blk-sysfs.c:24`(struct queue_sysfs_entry):`attr`(名字/权限)、`show`/`store`(直接读写队列状态)或 `show_limit`/`store_limit`(读写 limits)。后者由分发函数统一加 `limits_lock`、走 `queue_limits_start_update()` → 修改副本 → `queue_limits_commit_update_frozen()` 的原子更新流程。

### 2.6 passthrough 映射辅助结构

- `struct rq_map_data`(`include/linux/blk-mq.h:1064`):调用方(sg、SCSI)预先分配好的页数组(`pages`/`page_order`/`nr_entries`)及 `null_mapped`、`from_user` 标志;提供时强制走拷贝路径。
- `struct bio_map_data`(`block/blk-map.c:14`):记录 `iov_iter` 副本、`is_our_pages`(页由块层分配,完成后需释放)、`is_null_mapped`(不拷回)。

## 3. 核心流程

### 3.1 限制的生命周期:建立 → 校验 → 提交

```mermaid
flowchart LR
    subgraph 建立
        A[驱动填 queue_limits lim] --> B[blk_alloc_queue<br/>blk_set_default_limits]
        B --> C[q->limits = *lim]
    end
    subgraph 原子更新
        D[queue_limits_start_update<br/>lock limits_lock, 返回副本] --> E[调用方修改副本<br/>sysfs store_limit / 驱动 revalidate]
        E --> F[queue_limits_commit_update<br/>blk_validate_limits]
        F -->|OK| G[q->limits = *lim<br/>blk_apply_bdi_limits]
        F -->|EINVAL| H[保持旧值]
    end
    C -.设备运行中.-> D
```

- 建立:`blk_alloc_queue()`(`block/blk-core.c:436`(blk_alloc_queue))调用 `blk_set_default_limits()`(`block/blk-settings.c:528`(blk_set_default_limits))把用户上限字段置 `UINT_MAX` 后校验,再整体复制到 `q->limits`。驱动若在运行中重设(如 revalidate),使用 `queue_limits_set()`(`block/blk-settings.c:615`(queue_limits_set))。
- 原子更新:`queue_limits_start_update()`(`include/linux/blkdev.h:1096`(queue_limits_start_update))持锁并返回快照;`queue_limits_commit_update()` 校验后写入;`queue_limits_commit_update_frozen()` 额外在更新期间冻结队列,sysfs 与多数驱动用它。
- 锁规则:`limits_lock` 既保护 limits,也保护 `read_ahead_kb`(因为它由 limits 派生,见 `block/blk-settings.c:63(blk_apply_bdi_limits)`)。

### 3.2 堆叠设备的限制合并

```text
dm (dm-table.c): blk_set_stacking_limits(lim) ← 全部置"最宽松", 显式置 IO_STAT|NOWAIT|POLL
                   对每个底层设备: blk_stack_limits(lim, &q->limits, start_sect)
                                    queue_limits_stack_integrity(lim, &ti_limits)
md (md.c):        blk_set_stacking_limits(lim); 置 WRITE_CACHE|FUA
                   对每个 rdev: queue_limits_stack_bdev(lim, rdev->bdev, data_offset, name)
                                  └─ blk_stack_limits(...) 失败则 pr_notice "misaligned"
                                queue_limits_stack_integrity_bdev(...)
最后: queue_limits_set / commit → blk_validate_limits
```

`blk_set_stacking_limits()`(`block/blk-settings.c:37(blk_set_stacking_limits)`)把 `max_sectors`、`max_hw_sectors`、`max_segments`、`max_segment_size` 等置 `UINT_MAX`/`USHRT_MAX`,把块大小、`io_min`、`discard_granularity` 置 512,使后续 `min_not_zero()`/`max()` 能正确收敛。dm 在 `drivers/md/dm-table.c:608` 调用它并显式置 `IO_STAT|NOWAIT|POLL`,随后由 `blk_stack_limits()` 逐个底层设备收紧 NOWAIT/POLL;md 在 `drivers/md/md.c:6330` 调用它。

### 3.3 bio 提交路径上的拆分与合并(总览)

```text
blk_mq_submit_bio (block/blk-mq.c:3115)
  ├─ bio_unaligned()                      逻辑块对齐检查,失败即 bio_io_error
  ├─ __bio_split_to_limits()              block/blk-mq.c:3168   ← 按 limits 切分,见 §3.3.1
  ├─ blk_mq_attempt_bio_merge()           block/blk-mq.c:3027   ← 合并成功则结束
  │     ├─ blk_attempt_plug_merge()       本进程 plug 链表尾部
  │     └─ blk_mq_sched_bio_merge()       调度器 bio_merge 或 ctx->rq_lists 最近 8 个
  ├─ bio_needs_zone_write_plugging → blk_zone_plug_bio()        [09-block-zoned.md]
  ├─ 分配 request, blk_recalc_rq_segments() 设置 nr_phys_segments
  ├─ op_is_flush(bio->bi_opf) → blk_insert_flush()              block/blk-mq.c:3215
  └─ 加入 plug / 调度器 / 直接下发
```

拆分发生在合并之前:先保证每个 bio 片段自身合法,再尝试把它挂到已有 request 上。切出来的后半段通过 `bio_submit_split_bioset()`(`block/blk-merge.c:119`(bio_submit_split_bioset))重新进入 `submit_bio_noacct_nocheck()`,并打上 `REQ_NOMERGE` 防止二次拆分循环(见 `bio_submit_split()`)。

#### 3.3.1 拆分点如何确定

`__bio_split_to_limits()`(`block/blk.h:443(__bio_split_to_limits)`)按操作分派:

| 操作 | 函数 | 切分依据 |
| ---- | ---- | -------- |
| READ/WRITE | `bio_split_rw()` → `bio_split_rw_at()` → `bio_split_io_at()` | `max_bytes = get_max_io_size() << 9`,再受 `max_segments`、`virt_boundary_mask`、`max_fast_segment_size` 约束 |
| ZONE_APPEND | `bio_split_zone_append()` | 只做段数统计与合法性检查;若计算结果需要切分则 `-EINVAL`(块层从不切 zone append) |
| DISCARD/SECURE_ERASE | `bio_split_discard()` → `__bio_split_discard()` | `max_discard_sectors`/`max_secure_erase_sectors`,并向下对齐到 `discard_granularity`,保证下一段起点对齐 |
| WRITE_ZEROES | `bio_split_write_zeroes()` | `get_max_io_size()` 已取 `max_write_zeroes_sectors` |
| 其他(FLUSH 等) | 不切 | `*nr_segs = 0` |

为什么在这些点切:
- **`max_sectors`/`chunk_sectors`/`atomic_write_boundary_sectors`**:`get_max_io_size()`(`block/blk-merge.c:229(get_max_io_size)`)先按操作取上限,再用 `blk_boundary_sectors_left()`(`include/linux/blkdev.h:1076`(blk_boundary_sectors_left))裁到最近的边界,最后尽量让结尾落在物理块边界,否则按逻辑块向下取整。
- **段数与段大小**:`bio_split_io_at()`(`block/blk-merge.c:335(bio_split_io_at)`)逐 bvec 累计 `nsegs`/`bytes`,超过 `max_segments`、`max_bytes`、`max_fast_segment_size` 之一即切开(详见 §4.6);`bvec_split_segs()`(`block/blk-merge.c:282(bvec_split_segs)`)按 `get_max_segment_size()`(`block/blk.h:476(get_max_segment_size)`)在 bvec 中间切段。
- **`virt_boundary_mask`**:相邻 bvec 若在虚拟边界处产生空洞(`bvec_gap_to_prev()`),必须在 bios 之间切开(`goto split`),因为设备不接受 SG gap。
- **拆分长度对齐**:`bio_split_alignment()`(`block/blk-merge.c:308(bio_split_alignment)`)对写操作返回 `zone_write_granularity`(若非 0),否则返回 `logical_block_size`;`REQ_ATOMIC` bio 超限 → `-EINVAL`,`REQ_NOWAIT` bio 需拆分 → `-EAGAIN`。

### 3.4 合并的四个层级

```mermaid
flowchart TB
    B[bio] --> P[① plug 级<br/>blk_attempt_plug_merge<br/>只看 plug->mq_list 尾部, 不问调度器]
    P -->|未合并| S[② 调度器 bio 级<br/>blk_mq_sched_bio_merge<br/>iosched->bio_merge 或 blk_bio_list_merge 扫 ctx->rq_lists 最近 8 个]
    S -->|未合并| N[分配新 request]
    N --> D[③ request-request 级<br/>blk_mq_sched_try_merge 在 dispatch 时<br/>attempt_merge: 邻接请求两两合并]
    N -.插入调度器.-> L[④ last_merge 快速路径<br/>elevator.c elv_attempt_insert_merge<br/>blk_attempt_req_merge]
```

所有层级最终收敛到两个判定函数:

- **`blk_rq_merge_ok()`**(`block/blk-merge.c:895(blk_rq_merge_ok)`)——"这两个东西允许合并吗":
  1. `rq_mergeable(rq)`(`block/blk.h:183(rq_mergeable)`):非 passthrough、非 FLUSH/WRITE_ZEROES/ZONE_APPEND、无 `REQ_NOMERGE_FLAGS`、无 `RQF_NOMERGE_FLAGS`(STARTED/FLUSH_SEQ/SPECIAL_PAYLOAD)。
  2. `bio_mergeable(bio)`(`block/blk-mq-sched.h:75`):`!(bi_opf & REQ_NOMERGE_FLAGS)`,即无 `REQ_NOMERGE|REQ_PREFLUSH|REQ_FUA`。
  3. 操作相同(`req_op`)。
  4. cgroup 可合并(`blkcg` 相同)、完整性 profile 可合并、内联加密上下文兼容。
  5. `bi_write_hint`、`bi_write_stream`、`bi_ioprio` 相同。
  6. 两者的 `REQ_ATOMIC` 位必须一致(原子写不与非原子写合并)。
- **`blk_try_merge()`**(`block/blk-merge.c:921(blk_try_merge)`)——"以何种方向合并":`ELEVATOR_DISCARD_MERGE`(`blk_discard_mergable()` 且 `max_discard_segments > 1`,range 可不连续)、`ELEVATOR_BACK_MERGE`(request 尾 == bio 头)、`ELEVATOR_FRONT_MERGE`(bio 尾 == request 头)、否则 `ELEVATOR_NO_MERGE`。

"same bdev" 并不在 `blk_rq_merge_ok()` 中显式检查:plug 级只在 `rq->q == q` 时尝试,调度器级按 `ctx->rq_lists` 归属天然同队列;写与 discard/zeroes 因 `req_op` 不同自然不会混合。

方向确定后,`bio_attempt_back_merge()`(`block/blk-merge.c:941(bio_attempt_back_merge)`)调用 `ll_back_merge_fn()`(`block/blk-merge.c:573(ll_back_merge_fn)`)做硬件约束检查(`req_gap_back_merge` 虚拟边界空洞、完整性空洞、加密可回合并、总长不超过 `blk_rq_get_max_sectors()`、段数不超过 `max_segments`),通过后把 bio 挂到 `rq->biotail`、累加 `__data_len`、更新 `phys_gap_bit`。`bio_attempt_front_merge()`(`block/blk-merge.c:972(bio_attempt_front_merge)`)额外禁止对 zone write plugging 中的请求做前合并(乱序写应失败而不是被吞掉),并更新 `rq->__sector`。`bio_attempt_discard_merge()`(`block/blk-merge.c:1010(bio_attempt_discard_merge)`)只检查 `max_discard_segments` 与长度。

request 与 request 的合并(`attempt_merge()`,`block/blk-merge.c:774(attempt_merge)`)复用同一套 `ll_merge_requests_fn()`(`block/blk-merge.c:628(ll_merge_requests_fn)`)/`req_attempt_discard_merge()`,此外要处理 failfast 属性不一致时的"mixed merge"标记(`blk_rq_set_mixed_merge`)与 `start_time_ns` 取小。合并失败时 `req_set_nomerge()`(`block/blk.h:503(req_set_nomerge)`)给 request 打 `REQ_NOMERGE` 并清 `q->last_merge`,避免反复尝试。

`blk_recalc_rq_segments()`(`block/blk-merge.c:487(blk_recalc_rq_segments)`)在 request 生成/修改后重新计算 `nr_phys_segments`:discard 按 bio 数计(若 `max_discard_segments > 1`),write zeroes 记 0,其他用 `bvec_split_segs()` 遍历全部 bvec(不设上限)。

### 3.5 flush 状态机

`REQ_PREFLUSH`/`REQ_FUA` 的来源:
- 纯 flush:`blkdev_issue_flush()`(`block/blk-flush.c:476(blkdev_issue_flush)`)构造 `REQ_OP_WRITE | REQ_PREFLUSH` 的空 bio;`blkdev_fsync()`(`block/fops.c:610`)在写回页缓存后调用它;文件系统 `sync_fs`/`fsync` 路径亦直接调用。
- 带数据的 FUA:iomap 直写路径在 `fs/iomap/direct-io.c:497` 对写穿透(`IOMAP_DIO_WRITE_THROUGH`)且设备支持 FUA 的 bio 置 `REQ_FUA`,省去完成后的 cache flush。
- `submit_bio_noacct()`(`block/blk-core.c:817`)入口处过滤:没有写缓存的设备直接剥掉 `REQ_PREFLUSH|REQ_FUA`,空 flush 直接以成功结束。

```text
blk_insert_flush(rq)                                   block/blk-flush.c:390
  policy = DATA(有数据) | PREFLUSH(有 REQ_PREFLUSH) | POSTFLUSH(REQ_FUA 且设备无 FUA)
  ── 仅当 blk_queue_write_cache(q) 为真才加入 PREFLUSH/POSTFLUSH
  清 REQ_PREFLUSH;设备无 FUA 则清 REQ_FUA;置 REQ_SYNC
  ┌──────────────────────────┬──────────────────────────────────────────────┐
  │ policy                   │ 处理                                          │
  ├──────────────────────────┼──────────────────────────────────────────────┤
  │ 0                        │ blk_mq_end_request(rq,0);return true(吞掉)   │
  │ DATA                     │ return false → 走普通路径                     │
  │ DATA|POSTFLUSH           │ blk_rq_init_flush;seq|=PREFLUSH(视为已做);   │
  │                          │ flush_data_in_flight++;return false          │
  │ 其他(含 PREFLUSH)       │ blk_rq_init_flush;                            │
  │                          │ blk_flush_complete_seq(ACTIONS & ~policy);   │
  │                          │ return true(交给状态机)                       │
  └──────────────────────────┴──────────────────────────────────────────────┘
```

`blk_flush_complete_seq()`(`block/blk-flush.c:148(blk_flush_complete_seq)`)记录已完成位,取下一个未完成位(`blk_flush_cur_seq = 1 << ffz(seq)`):
- 下一步是 PREFLUSH/POSTFLUSH → 挂到 `fq->flush_queue[flush_pending_idx]`(链表原为空时记录 `flush_pending_since`);下一步是 DATA → `flush_data_in_flight++`,移到 `q->requeue_list` 重新入队,数据完成时 `mq_flush_data_end_io()`(`block/blk-flush.c:344(mq_flush_data_end_io)`)回调 `blk_flush_complete_seq(DATA)`;全部完成 → `blk_flush_restore_request()`(`block/blk-flush.c:108(blk_flush_restore_request)`)恢复 `rq->bio`/`end_io`、清 `RQF_FLUSH_SEQ`,然后 `blk_mq_end_request()`。
- 每次状态变化都调用 `blk_kick_flush()`(`block/blk-flush.c:282(blk_kick_flush)`)尝试下发(条件与借 tag 细节见 §4.8)。
- `flush_end_io()`(`block/blk-flush.c:201(flush_end_io)`)在 flush 完成时遍历上一批等待者,各自推进到下一步。`is_flush_rq()`(`block/blk-flush.c:264(is_flush_rq)`)通过 `rq->end_io == flush_end_io` 识别 flush 请求。

```mermaid
sequenceDiagram
    participant R1 as rq1 (PREFLUSH|DATA)
    participant R2 as rq2 (DATA|POSTFLUSH)
    participant FQ as blk_flush_queue
    participant H as 驱动
    R1->>FQ: complete_seq(PREFLUSH) → pending;  kick_flush → flush_rq #1
    R2->>FQ: insert_flush → DATA 直接下发, data_in_flight=1
    H-->>FQ: flush_end_io(#1) → rq1 推进到 DATA, 入 requeue_list;  kick_flush 因 C2 推迟
    H-->>R2: 数据完成 → mq_flush_data_end_io → complete_seq(DATA) → pending
    H-->>R1: 数据完成 → complete_seq(DONE) 结束;  data_in_flight=0 → kick_flush → flush_rq #2
    H-->>FQ: flush_end_io(#2) → rq2 DONE
```

### 3.6 blk-lib:同步原语

| 函数 | 作用 | 切分/回退策略 |
| ---- | ---- | ------------- |
| `blkdev_issue_discard()`(`block/blk-lib.c:84(blkdev_issue_discard)`) | 同步 discard:`blk_start_plug` → `__blkdev_issue_discard()` → `submit_bio_wait()`;`-EOPNOTSUPP` 视为成功 | `blk_alloc_discard_bio()`(`block/blk-lib.c:38(blk_alloc_discard_bio)`)每次分配一个 0 向量 bio,长度 = `min(剩余, bio_discard_limit())`;`bio_discard_limit()`(`block/blk-lib.c:14(bio_discard_limit)`)把 `BIO_MAX_SIZE` 向下对齐到 `discard_granularity`,并减去分区起点在粒度内的偏移,使每个 bio 都在粒度边界结束 |
| `blkdev_issue_zeroout()`(`block/blk-lib.c:295(blkdev_issue_zeroout)`) | 同步写零:检查逻辑块对齐与只读;优先 `blkdev_issue_write_zeroes()`,返回 `-EOPNOTSUPP` 再 `blkdev_issue_zero_pages()` | `__blkdev_issue_write_zeroes()`(`block/blk-lib.c:119(__blkdev_issue_write_zeroes)`)按 `bio_write_zeroes_limit()`(`block/blk-lib.c:105(bio_write_zeroes_limit)`,`min(max_write_zeroes_sectors, BIO_MAX_SECTORS & ~lbs_mask)`)切分,`BLKDEV_ZERO_NOUNMAP` 置 `REQ_NOUNMAP`;不支持时 `__blkdev_issue_zero_pages()`(`block/blk-lib.c:187(__blkdev_issue_zero_pages)`)用 `largest_zero_folio()` 填充 `REQ_OP_WRITE` bio,页数由 `__blkdev_sectors_to_bio_pages()` 限制在 `BIO_MAX_VECS` |
| `__blkdev_issue_zeroout()`(`block/blk-lib.c:260(__blkdev_issue_zeroout)`) | 只构造并提交 bio 链,不等待(`biop` 锚点,`bio_chain_and_submit()`);`BLKDEV_ZERO_NOFALLBACK` 时无硬件写零即 `-EOPNOTSUPP` | 同上 |
| `blkdev_issue_secure_erase()`(`block/blk-lib.c:316(blkdev_issue_secure_erase)`) | 同步安全擦除 | 单 bio 上限 `min(max_secure_erase_sectors, BIO_MAX_SECTORS)` 并按逻辑块掩码取整;`blk_next_bio()` 链式提交后 `submit_bio_wait()` |
| `blkdev_issue_flush()` | 见 §3.5 | — |

`BLKDEV_ZERO_KILLABLE` 使 `bio_submit_or_kill()`(`block/bio.c:1638(bio_submit_or_kill)`)在致命信号挂起时中断等待。这些函数被 `fallocate`(discard/zeroout)、`BLKDISCARD`/`BLKZEROOUT`/`BLKSECDISCARD` ioctl、文件系统 resize/mkfs 路径调用;ioctl 入口见 [07-block-partitions.md](./07-block-partitions.md)。

### 3.7 passthrough 请求的数据映射

```text
SCSI sg / SG_IO
   └─ blk_rq_map_user_io()        block/blk-map.c:570   (vec=1: iovec 数组; vec=0: 单一 ubuf)
        └─ blk_rq_map_user() / blk_rq_map_user_iov()   block/blk-map.c:556 / :500
             决定 copy 还是 map: map_data 非空 / 不满足 dma_alignment|dma_pad_mask / 非 bvec 且非 user-backed /
               virt_boundary 与 iov gap 冲突 → copy;  iov_iter_is_bvec → blk_rq_map_user_bvec() 复用 bvec
             ┌ map:  bio_map_user_iov()   bio_iov_iter_get_pages 钉住用户页, 零拷贝
             └ copy: bio_copy_user_iov()  分配页, WRITE 时 copy_page_from_iter
                  └─ blk_rq_append_bio()   block/blk-map.c:427   校验 max_hw_sectors/段数, 否则 -EREMOTEIO → 回退 copy
   ... I/O 完成 ...
   └─ blk_rq_unmap_user(rq->bio)   block/blk-map.c:615
        bi_private 非空 → bio_uncopy_user(): READ 拷回用户, 释放自分配页
        否则          → bio_release_pages()
```

内核缓冲:`blk_rq_map_kern()`(`block/blk-map.c:653(blk_rq_map_kern)`)在地址满足 `blk_rq_aligned()`(`include/linux/blkdev.h:1528(blk_rq_aligned)`)且不在栈上时用 `bio_map_kern()`(`block/blk-map.c:312(bio_map_kern)`)直接映射(vmalloc 地址走 `bio_add_vmalloc()`,完成后 `bio_invalidate_vmalloc_pages()` 使读入的 vmap 缓存失效);否则 `bio_copy_kern()`(`block/blk-map.c:366(bio_copy_kern)`)分配页并拷贝。

## 4. 关键代码走读

### 4.1 `blk_validate_limits()`:逐条校验与派生

`block/blk-settings.c:346(blk_validate_limits)`。它是所有限制的**唯一收口**,按顺序做四件事:填默认值、检查合法性、派生依赖值、调用子校验器。

```c
if (!lim->logical_block_size)
    lim->logical_block_size = SECTOR_SIZE;
else if (blk_validate_block_size(lim->logical_block_size))
    return -EINVAL;                           /* 512B..BLK_MAX_BLOCK_SIZE, 2 的幂 */
/* ... io_min 默认 = physical_block_size; io_opt 向下对齐到 physical_block_size ... */
if (!lim->max_hw_sectors)
    lim->max_hw_sectors = BLK_SAFE_MAX_SECTORS;            /* 255 */
if (WARN_ON_ONCE(lim->max_hw_sectors < PAGE_SECTORS))
    return -EINVAL;
/* ... max_hw_sectors 向下对齐到逻辑块 ... */
max_hw_sectors = min_not_zero(lim->max_hw_sectors, lim->max_dev_sectors);
if (lim->max_user_sectors) {
    if (lim->max_user_sectors < BLK_MIN_SEGMENT_SIZE / SECTOR_SIZE)
        return -EINVAL;
    lim->max_sectors = min(max_hw_sectors, lim->max_user_sectors);
} else if (lim->io_opt > (BLK_DEF_MAX_SECTORS_CAP << SECTOR_SHIFT)) {
    lim->max_sectors = min(max_hw_sectors, lim->io_opt >> SECTOR_SHIFT);
/* ... io_min 同理, 否则 BLK_DEF_MAX_SECTORS_CAP(4 MiB) ... */
lim->max_sectors = round_down(lim->max_sectors, logical_block_sectors);
```

解释:块大小必须在 512B 到 `BLK_MAX_BLOCK_SIZE` 之间且为 2 的幂;`max_hw_sectors` 至少一页且不小于一个逻辑块;`max_sectors` **永远由 `max_hw_sectors`、`max_dev_sectors`、`max_user_sectors`(或 `io_opt`/`io_min`/4 MiB 兜底)三者算出**,直接写 `lim->max_sectors` 没有意义——这就是 sysfs `max_sectors_kb` 的 store 只写 `max_user_sectors` 的原因(`block/blk-sysfs.c:314(queue_max_sectors_store)`)。后续规则摘要:

| 规则 | 违反时 |
| ---- | ------ |
| `max_hw_wzeroes_unmap_sectors` 为 0 或 == `max_write_zeroes_sectors` | `-EINVAL` |
| `max_discard_sectors = min(hw, user)`;不支持 discard 时 `discard_granularity = 0`,否则 ≥ `physical_block_size` | 自动修正 |
| `seg_boundary_mask` 默认 `0xFFFFFFFF`,且必须 ≥ `BLK_MIN_SEGMENT_SIZE - 1`(4095) | `-EINVAL` |
| 设置了 `virt_boundary_mask` 则 `max_segment_size` 默认 `UINT_MAX`(堆叠设备可同时有两者);否则默认 64 KiB 且 ≥ 4096 | `-EINVAL` |
| `max_fast_segment_size = min(min(max_segment_size, seg_boundary_mask + 1), PAGE_SIZE)` | 派生 |
| `dma_alignment` 默认 511,且 `<= PAGE_SIZE` | `-EINVAL` |
| `alignment_offset &= physical_block_size - 1`,并清 `BLK_FLAG_MISALIGNED` | 自动修正 |
| 无 `WRITE_CACHE` 则清 `FUA` | 自动修正 |
| `blk_validate_atomic_write_limits()`(`block/blk-settings.c:276(blk_validate_atomic_write_limits)`) | 失败则整组清零 |
| `blk_validate_integrity_limits()`(`block/blk-settings.c:126(blk_validate_integrity_limits)`) | `-EINVAL` |
| `blk_validate_zoned_limits()`(`block/blk-settings.c:88(blk_validate_zoned_limits)`) | `-EINVAL` |

几个值得单独说明的子规则:
- **atomic writes**:`atomic_write_hw_max == UINT_MAX` 表示尚未堆叠任何底层设备,视为不支持;`unit_min/unit_max` 必须是 2 的幂且 `unit_min <= unit_max <= hw_max`;若设备有 `chunk_sectors`,则 `hw_max_sectors <= chunk_sectors`;若设了 `atomic_write_hw_boundary`,它必须 ≥ `hw_max`、与 `chunk_sectors` 互为整除(`blk_valid_atomic_writes_boundary`)、且为 2 的幂。通过后 `blk_atomic_writes_update_limits()`(`block/blk-settings.c:237(blk_atomic_writes_update_limits)`)用 `blk_queue_max_guaranteed_bio()`(`block/blk-settings.c:225(blk_queue_max_guaranteed_bio)`)把 unit 收紧到"一个 bio 保证能装下"的大小(前两段按逻辑块、其余按 PAGE_SIZE 估算)。
- **integrity**:`pi_offset + pi_tuple_size <= metadata_size`;`pi_tuple_size` 必须与 `csum_type` 对应(T10 PI 8 字节,CRC64 16 字节);控制器不能跨 bvec 切分数据区间时抬高 `dma_alignment`;最后 `max_sectors` 被 `max_integrity_io_size()`(`include/linux/blkdev.h:1815(max_integrity_io_size)`)封顶——单个完整性缓冲段(最多 2 MiB)必须能覆盖整个 I/O 的元数据。
- **zoned**:`max_open_zones <= max_active_zones`;`zone_write_granularity` 至少为逻辑块大小;派生 `max_zone_append_sectors`。

### 4.2 `queue_limits_commit_update()` / `_frozen`:提交

`block/blk-settings.c:551(queue_limits_commit_update)`:

```c
lockdep_assert_held(&q->limits_lock);
error = blk_validate_limits(lim);            /* 失败则保持旧值 */
if (error)
    goto out_unlock;
/* ... CONFIG_BLK_INLINE_ENCRYPTION: 硬件加密 profile 与 integrity.tag_size 互斥 ... */
q->limits = *lim;                            /* 整体一次性赋值 */
if (q->disk)
    blk_apply_bdi_limits(q->disk->bdi, lim);
out_unlock:
    mutex_unlock(&q->limits_lock);
```

解释:校验失败则 `q->limits` 保持原样,仅释放锁;整份结构体一次性赋值,读者不会看到半新半旧的 limits。`blk_apply_bdi_limits()`(`block/blk-settings.c:63(blk_apply_bdi_limits)`)把 limits 换算成回写设备的预读参数:`ra_pages = max3(旧值, io_opt * 2 >> PAGE_SHIFT, VM_READAHEAD_PAGES)`(旋转设备无 `io_opt` 时用 `max_sectors`;只增不减,尊重用户通过 `read_ahead_kb` 设的更大值),`io_pages = max_sectors >> PAGE_SECTORS_SHIFT`。`queue_limits_commit_update_frozen()`(`block/blk-settings.c:590(queue_limits_commit_update_frozen)`)只是在外面套了 `blk_mq_freeze_queue()`(`include/linux/blk-mq.h:956(blk_mq_freeze_queue)`)/`blk_mq_unfreeze_queue()`,保证没有 I/O 正在使用旧 limits;本版本它**不**调用 `blk_mq_update_nr_requests`,该函数只在 sysfs `nr_requests` 写路径使用。`blk_set_queue_depth()`(`block/blk-settings.c:1032(blk_set_queue_depth)`)只记录 `q->queue_depth` 并通过 `rq_qos_queue_depth_changed()`(`block/blk-rq-qos.h:184(rq_qos_queue_depth_changed)`)通知 rq_qos,不影响 limits。

### 4.3 `blk_stack_limits()`:堆叠规则

`block/blk-settings.c:786(blk_stack_limits)`,签名 `(t=top, b=bottom, start)`。按字段分为三类规则:

| 规则类型 | 字段 |
| -------- | ---- |
| **取 min(更严)** | `max_sectors`、`max_user_sectors`、`max_hw_sectors`、`max_dev_sectors`、`max_write_zeroes_sectors`、`max_*_wzeroes_unmap_sectors`、`max_hw_zone_append_sectors`、`seg_boundary_mask`、`virt_boundary_mask`、`max_segments`、`max_discard_segments`、`max_integrity_segments`、`max_segment_size`、`max_discard_sectors`、`max_hw_discard_sectors`、`max_secure_erase_sectors`(多数用 `min_not_zero`,使 0 表示"尚未设置") |
| **取 max(更保守)** | `logical_block_size`、`physical_block_size`、`io_min`、`dma_alignment`、`discard_granularity`、`zone_write_granularity` |
| **取 lcm / gcd** | `io_opt = lcm_not_zero(t, b)`;`chunk_sectors = gcd(t, b)`(注释:"Set non-power-of-2 compatible chunk_sectors boundary");`alignment_offset = lcm_not_zero(...) % max(physical, io_min)`;`discard_alignment` 同法对 `discard_granularity` 取模 |

对齐检查片段:

```c
alignment = queue_limit_alignment_offset(b, start);
/* Bottom device has different alignment.  Check that it is
 * compatible with the current top alignment.  */
if (t->alignment_offset != alignment) {
    top = max(t->physical_block_size, t->io_min) + t->alignment_offset;
    bottom = max(b->physical_block_size, b->io_min) + alignment;
    /* Verify that top and bottom intervals line up */
    if (max(top, bottom) % min(top, bottom)) {
        t->flags |= BLK_FLAG_MISALIGNED;
        ret = -1;
    }
}
```

解释:`queue_limit_alignment_offset()`(`block/blk-settings.c:622(queue_limit_alignment_offset)`)算出底层设备从 `start` 扇区起"到最近一个 (physical/io_min 对齐点 + alignment_offset) 的距离";顶层的对齐间隔与底层的对齐间隔必须一个是另一个的整数倍,否则标记 `BLK_FLAG_MISALIGNED` 并返回 -1。此后还要检查 `physical_block_size % logical_block_size == 0`、`io_min % physical == 0`、`io_opt % physical == 0`、`chunk_sectors % (physical >> 9) == 0`、`alignment_offset` 落在逻辑块边界,任一不满足都置 MISALIGNED;`blk_round_down_sectors()`(`block/blk-settings.c:654(blk_round_down_sectors)`)再把 `max_sectors`/`max_hw_sectors`/`max_dev_sectors` 向下取整到逻辑块且不低于一页,discard 对齐用 `queue_limit_discard_alignment()`(`block/blk-settings.c:632(queue_limit_discard_alignment)`)按粒度折算分区内偏移。最后 `blk_stack_atomic_writes_limits()`(`block/blk-settings.c:735(blk_stack_atomic_writes_limits)`)处理原子写:底层必须支持且 `start` 对齐(`blk_atomic_write_start_sect_aligned`);第一个底层设备直接复制(`blk_stack_atomic_writes_head`),后续设备要求 boundary 相同、unit 区间有交集(`blk_stack_atomic_writes_tail`);再按 `chunk_sectors` 把 unit_max 收紧到 chunk 的最大 2 的幂因子(`blk_stack_atomic_writes_chunk_sectors`)。任一失败整组清零。

`queue_limits_stack_bdev()`(`block/blk-settings.c:956(queue_limits_stack_bdev)`)是 md 使用的包装:用 `bdev_limits(bdev)` 和 `get_start_sect(bdev) + offset` 调用,失败时打印 "Device %pg is misaligned"。`queue_limits_stack_integrity()`(`block/blk-settings.c:980(queue_limits_stack_integrity)`)只在底层 profile 完全一致时保留,否则清空顶层 integrity 并返回 false。

### 4.4 sysfs 分发:`queue_attr_show()` / `queue_attr_store()`

`block/blk-sysfs.c:857(queue_attr_show)` 与 `block/blk-sysfs.c:878(queue_attr_store)`:

```c
if (entry->store_limit) {
    ssize_t res;
    struct queue_limits lim = queue_limits_start_update(q);   /* lock + 快照 */
    res = entry->store_limit(disk, page, length, &lim);       /* 只改副本 */
    if (res < 0) {
        queue_limits_cancel_update(q);                        /* 解锁, 丢弃 */
        return res;
    }
    res = queue_limits_commit_update_frozen(q, &lim);         /* 校验+冻结+提交 */
    if (res)
        return res;
    return length;
}
return entry->store(disk, page, length);
```

解释:`store_limit` 系列把"解析用户输入"与"生效"分离:各属性的 store 只改 `lim` 副本中的一个字段,统一由 `queue_limits_commit_update_frozen()` 校验,非法组合在副本阶段就被拒绝,队列不会进入中间状态;`show_limit` 系列统一在 `limits_lock` 下读取。附加约束:`queue_max_discard_sectors_store()`(`block/blk-sysfs.c:276`)要求按 `discard_granularity` 对齐且不超过 `UINT_MAX` 字节;`queue_max_wzeroes_unmap_sectors_store()`(`block/blk-sysfs.c:296`)只能写 0 或 hw 值;`queue_feature_store()`(`block/blk-sysfs.c:329(queue_feature_store)`)被 `rotational`/`add_random`/`iostats`/`stable_writes` 共用;`queue_wc_store()`(`block/blk-sysfs.c:564`)把 `write back` 映射为清 `BLK_FLAG_WRITE_CACHE_DISABLED`、`write through`/`none` 映射为置位(`fua` 只读);`queue_iostats_passthrough_store()`(`block/blk-sysfs.c:429`)置/清 `BLK_FLAG_IOSTATS_PASSTHROUGH`。读侧:`queue_poll_show()`(`block/blk-sysfs.c:373(queue_poll_show)`)对 mq 队列改报 `blk_mq_can_poll()`;`queue_zoned_show()`(`block/blk-sysfs.c:382(queue_zoned_show)`)输出 `host-managed`/`none`;`queue_async_depth_show()`(`block/blk-sysfs.c:137(queue_async_depth_show)`)在 `elevator_lock` 下读 `async_depth`。

不走 limits 的属性:`queue_requests_store()`(`block/blk-sysfs.c:65(queue_requests_store)`)在 `set->update_nr_hwq_lock` 写锁下检查 `nr > reserved_tags`、不超过 `MAX_SCHED_RQ`(调度器)或 `set->queue_depth`(none),必要时预分配调度器 tag,然后冻结队列调用 `blk_mq_update_nr_requests()`(`block/blk-mq.c:5041(blk_mq_update_nr_requests)`)调整 sbitmap;`queue_async_depth_store()`(`block/blk-sysfs.c:144`)要求有调度器,`async_depth = min(nr_requests, nr)` 并通知 `depth_updated`;`queue_ra_store()`(`block/blk-sysfs.c:188`)持 `limits_lock` 写 `bdi->ra_pages`;`queue_nomerges_store()`(`block/blk-sysfs.c:452(queue_nomerges_store)`)把 0/1/2 映射为无标志/`QUEUE_FLAG_NOXMERGES`/`QUEUE_FLAG_NOMERGES`;`queue_zoned_qd1_writes_store()`(`block/blk-sysfs.c:400`)在 freeze+quiesce 下置/清 `QUEUE_FLAG_ZONED_QD1_WRITES`。

### 4.5 `blk_rq_merge_ok()` / `blk_try_merge()` 与 `ll_back_merge_fn()`:合并的判定链

`block/blk-merge.c:895(blk_rq_merge_ok)` 先回答"允许合并吗":`rq_mergeable(rq)`(`block/blk.h:183(rq_mergeable)`,非 passthrough/FLUSH/WRITE_ZEROES/ZONE_APPEND,无 `REQ_NOMERGE_FLAGS`/`RQF_NOMERGE_FLAGS`)、`bio_mergeable(bio)`(`block/blk-mq-sched.h:75`,无 `REQ_NOMERGE|REQ_PREFLUSH|REQ_FUA`)、`req_op` 相同、cgroup/完整性/加密可合并、`bi_write_hint`/`bi_write_stream`/`bi_ioprio` 相同、`REQ_ATOMIC` 位一致;方向判定仅做扇区算术(`blk_rq_pos(rq) + blk_rq_sectors(rq) == bio->bi_iter.bi_sector` 为后合并,`blk_rq_pos(rq) - bio_sectors(bio) == bio->bi_iter.bi_sector` 为前合并)。方向确定后由 `ll_back_merge_fn()` 把关硬件约束:

`block/blk-merge.c:573(ll_back_merge_fn)`:

```c
int ll_back_merge_fn(struct request *req, struct bio *bio, unsigned int nr_segs)
{
    if (req_gap_back_merge(req, bio))              /* virt_boundary 空洞 */
        return 0;
    if (blk_integrity_rq(req) && integrity_req_gap_back_merge(req, bio))
        return 0;
    if (!bio_crypt_ctx_back_mergeable(req, bio))
        return 0;
    if (blk_rq_sectors(req) + bio_sectors(bio) >
        blk_rq_get_max_sectors(req, blk_rq_pos(req))) {   /* 含 chunk 边界 */
        req_set_nomerge(req->q, req);
        return 0;
    }
    return ll_new_hw_segment(req, bio, nr_segs);
}
```

解释:`req_gap_back_merge()`(`block/blk-merge.c:87`)→ `bio_will_gap()`(`block/blk-merge.c:51(bio_will_gap)`):只在 `queue_virt_boundary(q)` 非 0 时生效;若前一个 bio 的**第一个** bvec 起点就不对齐虚拟边界,直接拒绝(否则无法保证合并后仍无空洞);否则比较 prev 的最后一个 bvec 与 next 的第一个 bvec 是否物理相邻(`biovec_phys_mergeable`,`block/blk.h:120(biovec_phys_mergeable)`),不相邻时检查 `__bvec_gap_to_prev()`(`block/blk.h:164(__bvec_gap_to_prev)`)。`blk_rq_get_max_sectors()`(`block/blk-merge.c:520(blk_rq_get_max_sectors)`)对非 discard 请求还要减去到 `chunk_sectors`(或 atomic boundary)边界的剩余量。`ll_new_hw_segment()`(`block/blk-merge.c:542(ll_new_hw_segment)`)最后检查 `nr_phys_segments + nr_segs <= blk_rq_get_max_segments()`,失败同样 `req_set_nomerge()`。前合并 `ll_front_merge_fn()`(`block/blk-merge.c:591`)逻辑对称,边界检查以 bio 起点为基准。

### 4.6 `bio_split_io_at()`:拆分点的选择

`block/blk-merge.c:335(bio_split_io_at)`:

```c
bio_for_each_bvec(bv, bio, iter) {
    if (bv.bv_offset & start_align_mask || bv.bv_len & len_align_mask)
        return -EINVAL;                              /* 起始/长度不对齐, 不可切 */
    if (bvprvp) {
        if (bvec_gap_to_prev(lim, bvprvp, bv.bv_offset))
            goto split;                              /* SG gap: 在 bvec 之间切 */
        gaps |= bvec_seg_gap(bvprvp, &bv);
    }
    /* 快速路径: 整个 bvec 算一段; 否则 bvec_split_segs() 可能在 bvec 中间切段 */
    if (nsegs < lim->max_segments && bytes + bv.bv_len <= max_bytes &&
        bv.bv_offset + bv.bv_len <= lim->max_fast_segment_size) {
        nsegs++;
        bytes += bv.bv_len;
    } else if (bvec_split_segs(lim, &bv, &nsegs, &bytes, lim->max_segments, max_bytes))
        goto split;
    bvprv = bv; bvprvp = &bvprv;
}
*segs = nsegs;
bio->bi_bvec_gap_bit = ffs(gaps);
return 0;                                            /* 无需拆分 */
split:
if (bio->bi_opf & REQ_ATOMIC) return -EINVAL;
if (bio->bi_opf & REQ_NOWAIT) return -EAGAIN;
bytes = ALIGN_DOWN(bytes, bio_split_alignment(bio, lim));
/* ... 返回 bytes >> SECTOR_SHIFT, 为 0 则 -EINVAL ... */
```

解释:`start_align_mask = lim->dma_alignment`(加上内联加密的 `data_unit_size - 1`),只约束第一个 bvec 的偏移;`len_align_mask` 约束每个 bvec 长度(`blk_rq_append_bio()` 传 0 以支持任意 passthrough 命令)。`gaps` 记录"相邻 bvec 物理不连续"的位,存入 `bio->bi_bvec_gap_bit`,合并时 `bio_seg_gap()`(`block/blk-merge.c:752(bio_seg_gap)`)只需比较两个 bio 的首尾 bvec,不必重扫。`bio_clear_polled()` 在拆分时关闭 iopoll,避免同步轮询大 I/O 时因拆分导致挂起(注释原话)。

### 4.7 `blk_insert_flush()`:决策表

`block/blk-flush.c:390(blk_insert_flush)`:

```c
bool supports_fua = q->limits.features & BLK_FEAT_FUA;
unsigned int policy = 0;
WARN_ON_ONCE(rq->bio != rq->biotail);               /* FLUSH/FUA 请求永不合并 */
if (blk_rq_sectors(rq))
    policy |= REQ_FSEQ_DATA;
if (blk_queue_write_cache(q)) {
    if (rq->cmd_flags & REQ_PREFLUSH)
        policy |= REQ_FSEQ_PREFLUSH;
    if ((rq->cmd_flags & REQ_FUA) && !supports_fua)
        policy |= REQ_FSEQ_POSTFLUSH;
}
rq->cmd_flags &= ~REQ_PREFLUSH;                     /* 驱动不再看到 PREFLUSH */
if (!supports_fua)
    rq->cmd_flags &= ~REQ_FUA;
rq->cmd_flags |= REQ_SYNC;                          /* 补偿统计口径 */
switch (policy) {
case 0:            blk_mq_end_request(rq, 0); return true;
case REQ_FSEQ_DATA:                              return false;
case REQ_FSEQ_DATA | REQ_FSEQ_POSTFLUSH:
                   blk_rq_init_flush(rq); rq->flush.seq |= REQ_FSEQ_PREFLUSH;
                   /* flush_data_in_flight++ */    return false;
default:           blk_rq_init_flush(rq);
                   blk_flush_complete_seq(rq, fq, REQ_FSEQ_ACTIONS & ~policy, 0);
                   return true;
}
```

解释:`blk_queue_write_cache()` 为 false 时 `policy` 只可能是 0 或 DATA——"无写缓存 → 剥离"。`default` 分支把不需要的步骤一次性标记为"已完成",于是 `blk_flush_complete_seq()` 内部算出的"下一步"就是第一个真正需要的步骤:纯 flush 直接进 pending 等待 `blk_kick_flush()`;`DATA|PREFLUSH` 同样先排队,flush 完成后才被移到 `requeue_list` 作为数据请求下发。`DATA|POSTFLUSH` 则立即作为普通请求下发,只靠 `mq_flush_data_end_io()` 在数据完成后触发 POSTFLUSH。`REQ_SYNC` 的补设是因为 `bio_sync()` 把 `REQ_FUA|REQ_PREFLUSH` 视为同步,清掉后要维持 `STAT_WRITE` 与 `STAT_FLUSH` 的统计一致。

### 4.8 `blk_kick_flush()` 与 `flush_end_io()`

`block/blk-flush.c:282(blk_kick_flush)`:

```c
/* C1 described at the top of this file */
if (fq->flush_pending_idx != fq->flush_running_idx || list_empty(pending))
    return;
/* C2 and C3 */
if (fq->flush_data_in_flight &&
    time_before(jiffies, fq->flush_pending_since + FLUSH_PENDING_TIMEOUT))
    return;
fq->flush_pending_idx ^= 1;                        /* 翻转后 pending != running ⇒ 在飞 */
blk_rq_init(q, flush_rq);
flush_rq->mq_ctx = first_rq->mq_ctx;
flush_rq->mq_hctx = first_rq->mq_hctx;
if (!q->elevator) flush_rq->tag = first_rq->tag;          /* 借第一个等待者的 tag */
else              flush_rq->internal_tag = first_rq->internal_tag;
flush_rq->cmd_flags = REQ_OP_FLUSH | REQ_PREFLUSH |
                      (flags & (REQ_DRV | REQ_FAILFAST_MASK));
flush_rq->rq_flags |= RQF_FLUSH_SEQ;
flush_rq->end_io = flush_end_io;
smp_wmb(); req_ref_set(flush_rq, 1);
spin_lock(&q->requeue_lock);
list_add_tail(&flush_rq->queuelist, &q->flush_list);
spin_unlock(&q->requeue_lock);
blk_mq_kick_requeue_list(q);
```

解释:C1 保证同一 hctx 同时只有一个 flush 在飞,双缓冲够用;C2 让已经共享了 PREFLUSH 的 FUA 请求先完成数据、避免额外的 POSTFLUSH;C3 防止持续的 FUA 流把 flush 饿死。`flush_rq` 不占独立 tag——它借第一个等待者的 tag,因为两者不可能同时在飞;`req_ref_set(…, 1)` 与其后的 `smp_wmb()` 保证超时路径通过 `blk_mq_find_and_get_req()` 看到完整的 `end_io`。`flush_list` 由 `blk_mq_get_new_requests()`/requeue 路径取走并下发。

`flush_end_io()`(`block/blk-flush.c:201(flush_end_io)`)在 `fq->mq_flush_lock` 下:`req_ref_put_and_test()` 失败说明超时路径仍持有引用,仅记录 `fq->rq_status`;成功则归还借来的 tag、翻转 `flush_running_idx`,然后遍历 `flush_queue[旧 running_idx]`,对每个请求调用 `blk_flush_complete_seq(rq, fq, 当前步, error)`——错误码会传播给所有等待者,使它们跳到 DONE 并以错误结束。

### 4.9 `blkdev_issue_zeroout()`:优先硬件写零

`block/blk-lib.c:295(blkdev_issue_zeroout)`:

```c
if ((sector | nr_sects) & ((bdev_logical_block_size(bdev) >> 9) - 1))
    return -EINVAL;
if (bdev_read_only(bdev))
    return -EPERM;
if (bdev_write_zeroes_sectors(bdev)) {
    ret = blkdev_issue_write_zeroes(bdev, sector, nr_sects, gfp_mask, flags);
    if (ret != -EOPNOTSUPP)
        return ret;
}
return blkdev_issue_zero_pages(bdev, sector, nr_sects, gfp_mask, flags);
```

解释:`blkdev_issue_write_zeroes()`(`block/blk-lib.c:146(blkdev_issue_write_zeroes)`)在出错后若发现 `bdev_write_zeroes_sectors()` 已被驱动清零(SCSI 的 WRITE SAME 没有非破坏性的探测手段,只能在失败时关闭),把错误改报为 `-EOPNOTSUPP`,于是这里回退到用零页写。`blkdev_issue_zero_pages()`(`block/blk-lib.c:220(blkdev_issue_zero_pages)`)在 `BLKDEV_ZERO_NOFALLBACK` 时直接 `-EOPNOTSUPP`。`__blkdev_issue_zeroout()` 是供调用方自行 `submit_bio_wait()` 的版本,两者共享切分逻辑。

### 4.10 `blk_rq_map_user_iov()`:copy 还是 map

`block/blk-map.c:500(blk_rq_map_user_iov)`:

```c
bool copy = false, map_bvec = false;
unsigned long align = blk_lim_dma_alignment_and_pad(&q->limits);
if (map_data)                       copy = true;
else if (iov_iter_alignment(iter) & align)   copy = true;      /* DMA 对齐不满足 */
else if (iov_iter_is_bvec(iter))    map_bvec = true;          /* 复用 bvec */
else if (!user_backed_iter(iter))   copy = true;
else if (queue_virt_boundary(q))
    copy = queue_virt_boundary(q) & iov_iter_gap_alignment(iter);
if (map_bvec) {
    ret = blk_rq_map_user_bvec(rq, iter);
    if (!ret) return 0;
    if (ret != -EREMOTEIO) goto fail;
    copy = true;                    /* 超限则退化为拷贝 */
}
i = *iter;
do {
    ret = copy ? bio_copy_user_iov(rq, map_data, &i, gfp_mask)
               : bio_map_user_iov(rq, &i, gfp_mask);
    /* ... -EREMOTEIO → -EINVAL; 失败则 blk_rq_unmap_user(bio) ... */
    if (!bio) bio = rq->bio;
} while (iov_iter_count(&i));
```

解释:五个条件任一成立就走 bounce buffer。`blk_rq_map_user_bvec()`(`block/blk-map.c:464`)直接复用迭代器中的 bvec(`bio_iov_iter_set`),零拷贝且不分配向量,但 `blk_rq_append_bio()`(`block/blk-map.c:427(blk_rq_append_bio)`)发现需要拆分时返回 `-EREMOTEIO`(passthrough 请求不能拆),于是退回拷贝。循环处理单个 bio 装不下的超大缓冲:`bio_map_user_iov()`(`block/blk-map.c:261`)按 `iov_iter_npages(iter, BIO_MAX_VECS)` 分配,通过 `bio_iov_iter_get_pages()` 钉住用户页;每轮新 bio 都经 `blk_rq_append_bio()` 用 `ll_back_merge_fn()` 追加到同一请求。`bio_copy_user_iov()`(`block/blk-map.c:150`)分配页并在 WRITE 时 `copy_page_from_iter()`,`bio->bi_private = bmd` 以便完成后 `bio_uncopy_user()`(`block/blk-map.c:128(bio_uncopy_user)`)在 READ 时拷回并释放页;若在无 `mm` 的工作队列上下文中完成(请求被孤儿化),则不拷回并返回 `-EINTR`。`blk_rq_unmap_user()`(`block/blk-map.c:615(blk_rq_unmap_user)`)以 `bi_private` 是否非空区分两种 bio,并顺带 `bio_integrity_unmap_user()`。

## 5. 配置与开关

### 5.1 Kconfig(`block/Kconfig`)

| 选项 | 作用 |
| ---- | ---- |
| `BLOCK` | 块层总开关;关闭后块设备文件不可用 |
| `BLK_DEV_WRITE_MOUNTED` | 默认 y。允许打开已挂载的块设备进行写(绕过文件系统);可用启动参数 `bdev_allow_write_mounted=` 覆盖,见 `block/bdev.c:34`。与本篇的 discard/zeroout ioctl 相关:为 N 时这些操作在已挂载设备上被拒绝 |
| `BLK_DEV_ZONED` | `BLK_FEAT_ZONED` 校验的前提(`blk_validate_zoned_limits` 中 `WARN_ON_ONCE(!IS_ENABLED(...))`) |
| `BLK_DEV_INTEGRITY` | 关闭时任何非空 integrity 设置都被拒绝 |
| `BLK_INLINE_ENCRYPTION` | 开启时 `queue_limits_commit_update` 检查 integrity tag 与硬件加密互斥 |
| `BLK_WBT` | 提供 `wbt_lat_usec` 属性,见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md) |

启动参数:`bdev_allow_write_mounted=<bool>`,条目位于 `Documentation/admin-guide/kernel-parameters.txt`(本版本 `.rst` 文件中**没有**该条目)。

### 5.2 `/sys/block/<dev>/queue/` 属性一览

权限由宏决定:`QUEUE_SYSFS_FEATURE`(`block/blk-sysfs.c:346`)为可写 feature 位生成 show/store;`QUEUE_LIM_RW_ENTRY`(`block/blk-sysfs.c:604`)为 0644 且走 limits 原子更新,`QUEUE_LIM_RO_ENTRY`(`block/blk-sysfs.c:598`)为 0444 并在 `limits_lock` 下读,`QUEUE_RW_ENTRY`(`block/blk-sysfs.c:591`)为 0644 但直接改队列状态,`QUEUE_RO_ENTRY`(`block/blk-sysfs.c:585`)为 0444。所有 bio-based 与 request-based 队列共有的属性在 `queue_attrs[]`(`block/blk-sysfs.c:734`),仅 blk-mq 的在 `blk_mq_queue_attrs[]`(`block/blk-sysfs.c:790`),后者通过 `blk_mq_queue_attr_visible()`(`block/blk-sysfs.c:830`)对非 mq 队列隐藏。

| 属性 | 权限 | 读/写的 limits 字段或队列状态 | 备注 |
| ---- | ---- | ---------------------------- | ---- |
| `max_sectors_kb` | RW | `max_user_sectors`(写),`max_sectors`(读) | 写值 < 4 KiB 被校验拒绝;最小 8 扇区 |
| `max_hw_sectors_kb` | **RO** | `max_hw_sectors` | 本版本不可写(旧内核曾有 `queue_max_hw_sectors_store`),驱动通过 `queue_limits_set` 修改 |
| `max_segments` / `max_discard_segments` / `max_integrity_segments` | RO | 同名字段 | |
| `max_segment_size` / `max_write_streams` / `write_stream_granularity` | RO | 同名字段 | 字节 |
| `logical_block_size`(`hw_sector_size` 为别名)/ `physical_block_size` | RO | 同名字段 | |
| `chunk_sectors` / `minimum_io_size` / `optimal_io_size` | RO | `chunk_sectors` / `io_min` / `io_opt` | 后两者字节 |
| `discard_max_bytes` | RW | `max_user_discard_sectors` | 必须 `discard_granularity` 对齐 |
| `discard_max_hw_bytes` / `discard_granularity` | RO | `max_hw_discard_sectors` / `discard_granularity` | |
| `discard_zeroes_data` / `write_same_max_bytes` | RO | 常量 0 | 已废弃 |
| `write_zeroes_max_bytes` / `write_zeroes_unmap_max_hw_bytes` | RO | `max_write_zeroes_sectors` / `max_hw_wzeroes_unmap_sectors` | |
| `write_zeroes_unmap_max_bytes` | RW | `max_user_wzeroes_unmap_sectors` | 只能写 0 或 hw 值 |
| `zone_append_max_bytes` / `zone_write_granularity` | RO | `max_zone_append_sectors` / `zone_write_granularity` | |
| `zoned` / `nr_zones` | RO | `features & ZONED` → `host-managed`/`none`;`disk_nr_zones()` | 非 limits |
| `max_open_zones` / `max_active_zones` / `zoned_qd1_writes` | RO / RO / RW | 同名字段 / `QUEUE_FLAG_ZONED_QD1_WRITES` | 非 zoned 设备上隐藏(`queue_attr_visible`,`block/blk-sysfs.c:815`) |
| `atomic_write_max_bytes` / `atomic_write_boundary_bytes` / `atomic_write_unit_max_bytes` / `atomic_write_unit_min_bytes` | RO | 同名字段 | |
| `rotational` / `add_random` / `iostats` / `stable_writes` | RW | `BLK_FEAT_*` | `queue_feature_store` |
| `write_cache` | RW | `BLK_FLAG_WRITE_CACHE_DISABLED` | 读显示 `write back`/`write through` |
| `fua` / `dax` | RO | `BLK_FEAT_FUA` / `BLK_FEAT_DAX` | |
| `iostats_passthrough` | RW | `BLK_FLAG_IOSTATS_PASSTHROUGH` | passthrough 请求也计入 `part_stat` |
| `virt_boundary_mask` / `dma_alignment` | RO | 同名字段 | |
| `read_ahead_kb` | RW | `bdi->ra_pages` | 持 `limits_lock` |
| `nomerges` | RW | `QUEUE_FLAG_NOXMERGES`(1)/`QUEUE_FLAG_NOMERGES`(2) | 0 = 全部允许 |
| `io_poll` / `io_poll_delay` | RW | — | 本版本写入被忽略并打印提示(`queue_poll_store`,`block/blk-sysfs.c:518`);`io_poll_delay` 的 store 直接返回 `count` |
| `nr_requests` | RW | `q->nr_requests` | 仅 mq;走 `blk_mq_update_nr_requests` |
| `async_depth` | RW | `q->async_depth` | 仅 mq 且有调度器 |
| `rq_affinity` | RW | `QUEUE_FLAG_SAME_COMP`/`SAME_FORCE` | 仅 mq;2 = 强制同 CPU 组完成 |
| `io_timeout` | RW | `q->rq_timeout`(ms) | 仅当驱动提供 `timeout` 回调 |
| `scheduler` | RW | `q->elevator` | 见 [05-block-iosched.md](./05-block-iosched.md) |
| `wbt_lat_usec` | RW | wbt | 见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md) |

注册与注销:`blk_register_queue()`(`block/blk-sysfs.c:950(blk_register_queue)`)把 `disk->queue_kobj` 以 `queue` 名挂在设备 kobj 下,创建 debugfs 目录,对 blk-mq 旋转 zoned 设备默认置 `QUEUE_FLAG_ZONED_QD1_WRITES`,设默认调度器,置 `QUEUE_FLAG_REGISTERED` 与 `QUEUE_FLAG_INIT_DONE`;`blk_unregister_queue()`(`block/blk-sysfs.c:1036(blk_unregister_queue)`)先清 `REGISTERED` 阻止新的 `scheduler` 写入,再删属性、发 `KOBJ_REMOVE`。`blk_queue_ktype`(`block/blk-sysfs.c:925`)的 `sysfs_ops` 即 `queue_sysfs_ops`(`block/blk-sysfs.c:909`)。

### 5.3 其他接口

- `blk_set_queue_depth()`:驱动报告硬件队列深度,`q->queue_depth` 可在 debugfs 中观察。
- `blk_queue_rq_timeout()`(`block/blk-settings.c:24`):`io_timeout` 的底层实现。
- `blk_queue_disable_discard()`/`_write_zeroes()`/`_secure_erase()`(`include/linux/blkdev.h:1126` 起):驱动在完成路径中发现设备实际不支持时直接清零对应 limits,注释明确指出这是有竞争的"逃生口"。
- ioctl:`BLKDISCARD`、`BLKZEROOUT`、`BLKSECDISCARD`、`BLKFLSBUF` 调用 §3.6 的函数,入口见 [07-block-partitions.md](./07-block-partitions.md)。

## 6. 与其他模块的交互

```text
上层(文件系统 / io_uring / direct I/O) ── bio(可能带 REQ_PREFLUSH/FUA, 任意大小)
   ▼
submit_bio_noacct (block/blk-core.c) ── 过滤无写缓存设备的 flush 位
   ▼
blk_mq_submit_bio ──► __bio_split_to_limits (blk-merge.c) ──► bio_submit_split_bioset ──┐(回送)
   ├──► blk_attempt_plug_merge / blk_mq_sched_bio_merge (blk-merge.c / blk-mq-sched.c)   │
   ├──► blk_zone_plug_bio (blk-zoned.c)                                                │
   ├──► blk_insert_flush (blk-flush.c) ──► flush_rq ──► 驱动                            │
   └──► request → 调度器 (elevator.c) → blk_mq_sched_try_merge ──► 驱动                  │
              ▲ 所有拆分/合并/flush 决策都依赖 q->limits                                   │
q->limits 的来源: 驱动 (blk_set_default_limits / queue_limits_set)、sysfs (queue_limits_commit_update_frozen)、
                   dm/md (blk_stack_limits) → blk_apply_bdi_limits → backing_dev_info.ra_pages (页缓存预读)
```

- **limits 的生产者**:驱动(如 nvme、scsi `sd_revalidate_disk`)、sysfs、堆叠设备。消费者:blk-merge(拆分/合并)、blk-flush(WRITE_CACHE/FUA)、blk-zoned、blk-integrity、blk-crypto、`backing_dev_info`(预读,见 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md))。
- **bio 与 blk-mq 核心**:本篇所有拆分/合并都操作 `struct bio` 与 `bio_vec`,基础见 [02-block-bio.md](./02-block-bio.md)(`bio_split()`、`bio_chain()`、`fs_bio_set` 由 `block/bio.c` 提供);`blk_mq_submit_bio`、request 分配、requeue、freeze 见 [03-block-blk-mq.md](./03-block-blk-mq.md),flush 的 `flush_rq` 借用 tag 的机制依赖该篇的 tag 分配模型。
- **I/O 调度器**:`elv_merge()`(`block/elevator.c:268`)、`bio_merge`/`allow_merge` 回调、`last_merge` 见 [05-block-iosched.md](./05-block-iosched.md);`blk_mq_sched_try_merge()` 只被 mq-deadline/bfq 在 dispatch 时调用。
- **rq_qos / wbt / cgroup**:`rq_qos_merge()` 在每次 bio 合并时通知rq_qos;`blk_cgroup_mergeable()` 要求同一 blkcg;见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)。
- **完整性**:`blk_integrity_merge_bio/rq`、`integrity_req_gap_*_merge`、`max_integrity_io_size` 见 [08-block-integrity.md](./08-block-integrity.md);`queue_limits_stack_integrity()` 供 dm/md 使用。
- **zoned**:`blk_validate_zoned_limits`、`bio_split_zone_append`、`RQF_ZONE_WRITE_PLUGGING` 对前合并的禁止、`zoned_qd1_writes` 见 [09-block-zoned.md](./09-block-zoned.md)。
- **内联加密**:`bio_crypt_*_mergeable`、拆分时的 `data_unit_size` 对齐、与 integrity tag 的互斥,见 [10-block-crypto.md](./10-block-crypto.md)。
- **设备模型**:`queue_kobj`、`kobject_add`、`KOBJ_ADD` uevent 见 [../driver/25-sysfs.md](../driver/25-sysfs.md)。
- **passthrough 上游**:`blk_rq_map_user*()`/`blk_rq_unmap_user()` 被 SCSI `sg`、`sg_io()`、`scsi_ioctl` 以及 nvme passthrough ioctl 使用;`blk_rq_map_kern()` 被内核内部的命令下发(如 `scsi_execute`、ATA pass-through)使用。

## 7. 参考资料

- `Documentation/block/blk-mq.rst`:blk-mq 设计与 sysfs 接口概述。
- `Documentation/block/writeback_cache_control.rst`:`REQ_PREFLUSH`/`REQ_FUA` 语义、驱动如何声明 `BLK_FEAT_WRITE_CACHE`/`BLK_FEAT_FUA`、`write_cache` sysfs。
- `Documentation/block/biovecs.rst`:多页 bvec(`bio_for_each_bvec`)与段/边界规则。
- `Documentation/admin-guide/kernel-parameters.txt`:`bdev_allow_write_mounted=` 条目(本版本 `.rst` 中缺失)。
- 本系列:[00-block-overview.md](./00-block-overview.md)、[01-block-bdev.md](./01-block-bdev.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[05-block-iosched.md](./05-block-iosched.md)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)、[07-block-partitions.md](./07-block-partitions.md)、[08-block-integrity.md](./08-block-integrity.md)、[09-block-zoned.md](./09-block-zoned.md)、[10-block-crypto.md](./10-block-crypto.md)。
- 页缓存回写与预读:[../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md);sysfs 机制:[../driver/25-sysfs.md](../driver/25-sysfs.md)。
