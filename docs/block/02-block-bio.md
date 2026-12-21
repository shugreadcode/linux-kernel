# 02 bio:block 层的基本 I/O 单元

> **对应源码**:`block/bio.c`、`include/linux/bio.h`、`include/linux/blk_types.h`、`include/linux/bvec.h`、`block/blk-merge.c`(仅 bio 拆分部分)、`block/blk-core.c`(仅 `submit_bio` 入口与合法性检查)、`block/blk.h`
> **内核版本**:v7.3.9

## 1. 概述

bio(block I/O,块层基本 I/O 单元)是 Linux 块层描述一次 I/O 的核心数据结构:它回答五个问题——对哪个设备(`bi_bdev`)、从哪个扇区开始(`bi_iter.bi_sector`)、做什么操作(`bi_opf`)、传多少字节(`bi_iter.bi_size`)、数据落在哪些页上(`bi_io_vec[]`)。文件系统、页缓存回写、直接 I/O、swap 以及 dm/md 等堆叠设备都通过构造 bio 并调用 `submit_bio()` 把 I/O 交给块层;blk-mq 随后把一个或多个 bio 串进 `struct request` 交给驱动(见 [03-block-blk-mq.md](./03-block-blk-mq.md))。

`block/bio.c` 负责 bio 的整个生命周期:分配(`bio_alloc_bioset`,含 per-CPU 缓存与 mempool 后备)、初始化/重置、加页(`bio_add_page`、`bio_iov_iter_get_pages`)、克隆与链接(`bio_alloc_clone`、`bio_chain`)、推进(`bio_advance`)、完成(`bio_endio`)与释放(`bio_put`)。bio 本身不做合并/拆分决策,这些在 `block/blk-merge.c` 中基于 `queue_limits` 完成(见 [04-block-queue-limits.md](./04-block-queue-limits.md))。

本版本(v7.3.9)与旧文档常见的差异:`bi_iter` 的字段叫 `bi_offset` 而非 `bi_bvec_done`;`struct bio` 中**没有** `bi_cpu`/`bi_phys_segments`;`bi_cookie` 与 `__bi_nr_segments` 共用一个 union;新增 `bio_reuse`、`bio_add_vmalloc`、`bio_iov_iter_bounce`、`BIO_COMPLETE_IN_TASK` 等机制;`enum req_op` 中没有 `REQ_OP_PASSTHROUGH`,驱动私有操作仍是 `REQ_OP_DRV_IN/OUT`。下文均以实际源码为准。

## 2. 关键数据结构

### 2.1 `struct bio`(`include/linux/blk_types.h:210`)

按用途把字段分成六组(行号为 `blk_types.h` 中的定义位置):

| 分组 | 字段 | 说明 |
|---|---|---|
| 链接 | `bi_next`(211) | 单链指针,用于把 bio 挂到 `request->bio` 链或 `struct bio_list` |
| 目标与操作 | `bi_bdev`(212) | 目标 `block_device`,可以是分区;提交时若未置 `BIO_REMAPPED` 会加上分区起始扇区 |
| | `bi_opf`(213) | 低 8 位为 `REQ_OP_*`,高 24 位为 `REQ_*` 标志(`REQ_OP_BITS`/`REQ_FLAG_BITS`,331–333) |
| | `bi_ioprio`(217) | `IOPRIO_PRIO_VALUE(class, level)`;0 表示未设置,`submit_bio` 用进程 nice 补默认值 |
| | `bi_write_hint`(218)/`bi_write_stream`(219) | 写提示:前者是 `enum rw_hint` 的写生命周期提示(`RWH_WRITE_LIFE_*`),后者是 u8 的 write stream(如 NVMe FDP placement);两者不一致的 bio 不能合并(`block/blk-merge.c:785`) |
| | `bi_flags`(216) | `BIO_*` 位图,通过 `bio_flagged/bio_set_flag/bio_clear_flag` 访问(`include/linux/bio.h:49–62`) |
| | `bi_bvec_gap_bit`(231) | 所有 bvec 偏移中最低置位位的位置(`ffs`),仅在拆分到硬件限制后由 `bio_split_io_at` 填写,复制到 `request->phys_gap_bit` 供 DMA 映射优化(`include/linux/blk-mq.h:224(req_phys_gap_mask)`) |
| 状态 | `bi_status`(220) | 完成时的 `blk_status_t`,由 `bio_endio_status()` 设置 |
| 迭代器 | `bi_iter`(237) | `struct bvec_iter`:当前扇区、剩余字节、当前 bvec 下标与 bvec 内偏移,见 §2.4 |
| 载体 | `bi_io_vec`(236)/`bi_vcnt`(270)/`bi_max_vecs`(282) | bvec 数组指针、已用条目数、数组容量。`bi_max_vecs` 及其后的字段在 `bio_reset` 时保留(`BIO_RESET_BYTES`,289) |
| | `bi_cookie`/`__bi_nr_segments`(239–244) | union:轮询用的 `blk_qc_t` cookie,或 zone write plugging 缓存 bio 的段数(仅提交者使用) |
| 完成 | `bi_end_io`(245)/`bi_private`(246)/`__bi_remaining`(233) | 完成回调、调用者私有数据、链式完成计数(`BIO_CHAIN` 生效时使用) |
| 引用 | `__bi_cnt`(284) | 仅当置了 `BIO_REFFED` 时才参与计数,`bio_get`/`bio_put` 维护 |
| 所有权 | `bi_pool`(286) | 来自哪个 `bio_set`,决定释放路径;`bio_kmalloc`/栈上 `bio_init` 的 bio 该字段为 NULL |
| 可选 | `bi_blkg`/`issue_time_ns`/`bi_iocost_cost`(247–260) | `CONFIG_BLK_CGROUP`/`BLK_CGROUP_IOCOST`:cgroup 关联与计费 |
| | `bi_crypt_context`(263) | `CONFIG_BLK_INLINE_ENCRYPTION`:内联加密上下文 |
| | `bi_integrity`(267) | `CONFIG_BLK_DEV_INTEGRITY`:完整性载荷 |

几个与版本相关的细节:

- `BIO_MAX_SIZE` 为 `UINT_MAX`(290),所以 `bi_size` 是 `unsigned int`,单条 bio 最大 4GiB-1;`BIO_MAX_VECS` 为 256(`include/linux/bio.h:13`)。
- 内联 bvec:`bio_inline_vecs()`(293)返回 `(struct bio_vec *)(bio + 1)`,即 bio 结构体尾部的 `back_pad` 空间,`bio_set` 用 `BIOSET_NEED_BVECS` 时 `back_pad = 4 * sizeof(struct bio_vec)`(`block/bio.c:2107`)。
- 「有数据」的判定 `bio_has_data()`(`include/linux/bio.h:67`):`bi_size != 0` 且操作不是 DISCARD/SECURE_ERASE/WRITE_ZEROES;`bio_no_advance_iter()`(79)对这三种操作跳过 bvec 推进,因为它们的 `bi_size` 只表示长度、不对应真实页。

### 2.2 操作类型 `enum req_op`(`include/linux/blk_types.h:348`)与判定函数

| 操作 | 值 | 含义 | 能否通过 bio 提交 |
|---|---|---|---|
| `REQ_OP_READ` | 0 | 读 | 可以 |
| `REQ_OP_WRITE` | 1 | 写 | 可以 |
| `REQ_OP_FLUSH` | 2 | 刷 volatile 写缓存 | **不能**,仅由 flush 状态机合成到 request(`block/blk-core.c:877`) |
| `REQ_OP_DISCARD` | 3 | 丢弃 | 可以,需设备支持 |
| `REQ_OP_SECURE_ERASE` | 5 | 安全擦除 | 可以,需设备支持 |
| `REQ_OP_ZONE_APPEND` | 7 | 区块追加写 | 可以,仅 zoned 设备 |
| `REQ_OP_WRITE_ZEROES` | 9 | 写零 | 可以,需设备支持 |
| `REQ_OP_ZONE_OPEN/CLOSE/FINISH/RESET/RESET_ALL` | 11–19 | 区块管理 | 可以,需 zoned 设备 |
| `REQ_OP_DRV_IN/OUT` | 34/35 | 驱动私有 | 不能,仅用于 passthrough request(`block/blk-core.c:912`) |

判定函数(均在 `blk_types.h`):`bio_op()`(455)取低 8 位;`op_is_write()`(460)看最低位——奇数为写、偶数为读,所以 `bio_data_dir()`(`include/linux/bio.h:46`)直接用它映射到 READ/WRITE;`op_is_flush()`(469)检查 `REQ_FUA | REQ_PREFLUSH`;`op_is_sync()`(479)对 READ、`REQ_SYNC`、FUA、PREFLUSH 返回真;`op_is_discard()`(485)与 `op_is_zone_mgmt()`(493)分别服务于统计和 zoned 路径。

`enum req_flag_bits`(`include/linux/blk_types.h:383`)定义了 24 个标志位,与 bio 生命周期关系最密切的:`REQ_NOWAIT`(不允许阻塞,拆分/分配失败时以 `BLK_STS_AGAIN` 结束)、`REQ_SYNC`(`bio_await` 会强制置上)、`REQ_NOMERGE`(P2PDMA 页、拆分出的 bio、zone append 都会置上)、`REQ_POLLED`(`bio_poll` 依赖,拆分时会清除)、`REQ_ALLOC_CACHE`(bio 来自 per-CPU 缓存,释放时归还)、`REQ_PREFLUSH`/`REQ_FUA`(flush 过滤)、`REQ_ATOMIC`(原子写,禁止拆分)。

### 2.3 `BIO_*` 标志(`include/linux/blk_types.h:301`)与 `blk_status_t`(`include/linux/blk_types.h:96`)

| 标志 | 含义 |
|---|---|
| `BIO_PAGE_PINNED` | 页由 `iov_iter_extract_bvecs` pin 住,完成时需 `__bio_release_pages` 解 pin |
| `BIO_CLONED` | 不拥有 bvec,禁止 `bio_add_page`(复用他人 `bi_io_vec` 的 bio 也置此位) |
| `BIO_QUIET` | 不打印错误 |
| `BIO_CHAIN` | 已被 `bio_chain` 链接,`__bi_remaining` 生效 |
| `BIO_REFFED` | `__bi_cnt` 引用计数生效 |
| `BIO_BPS_THROTTLED` / `BIO_QOS_THROTTLED`(=`BIO_TG_BPS_THROTTLED`)/ `BIO_QOS_MERGED` | blk-throttle 与 rq_qos 的节流/合并状态 |
| `BIO_TRACE_COMPLETION` | 已 trace 入队,完成时也要 trace |
| `BIO_CGROUP_ACCT` | 已计入 cgroup 统计 |
| `BIO_REMAPPED` | 已做过分区→整盘重映射,再次提交时不再加偏移 |
| `BIO_ZONE_WRITE_PLUGGING` | bio 正在 zone write plug 中缓存 |
| `BIO_EMULATES_ZONE_APPEND` | 块层把 zone append 改写成普通写,完成时需回写写指针 |
| `BIO_COMPLETE_IN_TASK` | `bi_end_io` 必须在可抢占的进程上下文中执行 |

`blk_status_t` 是 `u8 __bitwise`,`BLK_STS_OK`=0,其余值(`BLK_STS_NOTSUPP`、`BLK_STS_IOERR`、`BLK_STS_AGAIN`、`BLK_STS_INVAL` 等,98–171)由 `blk_status_to_errno()`(`block/blk-core.c:200`)转换为 errno。`bio_endio_status()`(`include/linux/bio.h:419`)是「设置状态并结束」的标准入口,`bio_io_error()`(425)与 `bio_wouldblock_error()`(430)是它的两个常用封装。

### 2.4 `struct bio_vec`、`struct bvec_iter` 与多页 bvec(`include/linux/bvec.h`)

```c
/* include/linux/bvec.h:28 */
struct bio_vec {
	struct page	*bv_page;	/* 起始页 */
	unsigned int	bv_len;		/* 字节数,可跨页 */
	unsigned int	bv_offset;	/* 相对 bv_page 的偏移 */
};

/* include/linux/bvec.h:92 */
struct bvec_iter {
	sector_t		bi_sector;	/* 当前设备扇区 */
	unsigned int		bi_size;	/* 剩余字节数 */
	unsigned int		bi_idx;		/* 当前 bvec 下标 */
	unsigned int		bi_offset;	/* 在当前 bvec 内的偏移 */
} __packed __aligned(4);
```

解释:一个 `bio_vec` 描述一段**物理连续**的内存,可以跨多个页(多页 bvec,multi-page bvec);`bvec_set_folio()`(`include/linux/bvec.h:56`)会把 folio 偏移换算成 `folio_page(folio, off / PAGE_SIZE)` 与 `off % PAGE_SIZE`。`bvec_iter` 是"只改迭代器、不改 bvec"原则的核心:部分完成时只推进 `bi_sector/bi_size/bi_idx/bi_offset`,`bi_io_vec[]` 保持不可变,这样克隆 bio 可以安全共享同一份 bvec 数组(见 `Documentation/block/biovecs.rst`)。

两套迭代宏的粒度不同,这是理解 bio 代码的关键:

| 宏/函数 | 位置 | 粒度 | 典型用途 |
|---|---|---|---|
| `bio_for_each_segment(bvl, bio, iter)` | `include/linux/bio.h:164` | **单页**:每次最多到页尾 | 驱动/SCSI 逐页映射 |
| `bio_for_each_bvec(bvl, bio, iter)` | `include/linux/bio.h:174` | **多页**:整个 bvec | 拆分、段数计算、DMA 映射 |
| `bio_for_each_folio_all(fi, bio)` | `include/linux/bio.h:313` | folio(`struct folio_iter`,266) | 提交者释放页、标脏 |
| `bio_for_each_segment_all` / `bio_for_each_bvec_all` | `include/linux/bio.h:108` / 181 | 忽略 `bi_iter`,遍历全部 bvec | 仅提交者在完成回调中使用 |
| `rq_for_each_segment(bvl, rq, iter)` | `include/linux/blk-mq.h:1096` | 遍历 request 上所有 bio 的单页段 | 驱动 |
| `bio_iter_iovec(bio, iter)` | `include/linux/bio.h:23` | 由任意 `bvec_iter` 构造单页 `bio_vec` | 老代码兼容 |

推进相关:`bio_advance()`(`include/linux/bio.h:149`)在 `nbytes == bi_size` 时直接清零,否则调用 `__bio_advance()`(`block/bio.c:1678`)依次推进完整性迭代器、加密 DUN(`bio_crypt_advance`)和数据迭代器 `bio_advance_iter()`(`include/linux/bio.h:111`);`bvec_iter_advance()`(`include/linux/bvec.h:195`)是底层实现,`bvec_iter_advance_single()`(223)是其「不跨 bvec」的简化版,供迭代宏的步进表达式使用。`bio_sectors()`(`include/linux/bio.h:40`)就是 `bi_iter.bi_size >> 9`。

### 2.5 `struct bio_set`、per-CPU 缓存与 slab 表(`include/linux/bio.h:714`、`block/bio.c:31–86`)

```c
/* include/linux/bio.h:714 */
struct bio_set {
	struct kmem_cache *bio_slab;	/* 按 front_pad+sizeof(bio)+back_pad 共享的 slab */
	unsigned int front_pad;		/* bio 前的私有空间(如 dm 把 bio 嵌入自己的结构) */
	struct bio_alloc_cache __percpu *cache;	/* BIOSET_PERCPU_CACHE */
	mempool_t bio_pool;		/* bio 后备内存池(BIO_POOL_SIZE=2 个预分配) */
	mempool_t bvec_pool;		/* bvec 后备内存池(BIOSET_NEED_BVECS) */
	unsigned int back_pad;		/* bio 后的内联 bvec 空间 */
	spinlock_t		rescue_lock;		/* 以下四项用于 rescuer */
	struct bio_list		rescue_list;
	struct work_struct	rescue_work;
	struct workqueue_struct	*rescue_workqueue;
	struct hlist_node cpuhp_dead;	/* CPU 热插拔时清理 per-CPU 缓存 */
};
```

解释:`bio_set` 让各子系统拥有私有的 bio 内存池。相关数据结构:

- `struct bio_alloc_cache`(`block/bio.c:31`):每 CPU 一份,含进程上下文链表 `free_list`/`nr` 与硬中断链表 `free_list_irq`/`nr_irq`;阈值 `ALLOC_CACHE_THRESHOLD`=16(开始接纳中断链表)、`ALLOC_CACHE_MAX`=256(超过则真正释放)(`block/bio.c:28–29`)。
- `struct bio_slab`(`block/bio.c:79`):按对象大小在 xarray `bio_slabs`(86)中共享的 slab,带引用计数 `slab_ref`;`bio_find_or_create_slab()`(125)查找或调用 `create_bio_slab()`(88)创建,后者使用 `SLAB_TYPESAFE_BY_RCU`(这就是 `iocb_bio_iopoll` 注释中提到 bio 可能被 RCU 复用的原因)。
- `bvec_slabs[]`(`block/bio.c:40`):全局四档 bvec slab——16/64/128/256(`BIO_MAX_VECS`)个 `bio_vec`,`biovec_slab()`(51)按 `nr_vecs` 选档,5~16 向上取 16,依此类推;≤4 个直接用内联 bvec(`BIO_INLINE_VECS`,`block/bio.c:38`)。
- `fs_bio_set`(`block/bio.c:73`):全局默认池,`bio_alloc()`(`include/linux/bio.h:363`)就是对它调用 `bio_alloc_bioset`;在 `init_bio()`(`block/bio.c:2196`)中以 `BIOSET_NEED_BVECS | BIOSET_PERCPU_CACHE` 初始化,由 `subsys_initcall` 触发(2243)。每个 gendisk 另有 `disk->bio_split`(`block/genhd.c:1463`,标志 0,即无 bvec 池),专供块层拆分出的克隆 bio 使用。

### 2.6 `struct bio_list`(`include/linux/bio.h:579`)

```c
struct bio_list {
	struct bio *head;
	struct bio *tail;	/* 缓存尾指针,尾插 O(1) */
};
```

解释:借 `bi_next` 串成的单链表,全部是 `static inline`(`bio_list_add` 610、`bio_list_add_head` 622、`bio_list_merge` 632、`bio_list_pop` 671)。它在 bio 路径中有四个用途:① `current->bio_list`(`include/linux/sched.h:1315`)把递归提交转为迭代;② `bio_set->rescue_list` 收集被 punt 的 bio;③ blkcg 的 `blkg->async_bios`(`block/blk-cgroup.c:248`)、blk-throttle 的 `bios_bps/bios_iops` 等延迟提交队列;④ `bio_complete_batch.list`(`block/bio.c:1829`)缓存需要在进程上下文完成的 bio。

## 3. 核心流程

### 3.1 bio 生命周期总览

```mermaid
flowchart LR
    A["bio_alloc_bioset<br/>per-CPU 缓存 / slab / mempool"] --> B["bio_init<br/>设置 bdev / opf"]
    B --> C["加页<br/>bio_add_page / bio_iov_iter_get_pages / bio_add_vmalloc"]
    C --> D["submit_bio<br/>blk-core.c"]
    D --> E["submit_bio_noacct<br/>合法性与能力检查"]
    E --> F["blk_mq_submit_bio<br/>bio_split_to_limits"]
    F --> G["request 交给驱动"]
    G --> H["bio_endio<br/>chain / integrity / zone / rq_qos"]
    H --> I["bi_end_io 回调"]
    I --> J["bio_put<br/>归还缓存或 bio_free"]
```

### 3.2 分配:`bio_alloc_bioset()`(`block/bio.c:535`)的三级来源

```mermaid
flowchart TD
    S(["bio_alloc_bioset(bdev, nr_vecs, opf, gfp, bs)"]) --> W{"bs 无 bvec 池<br/>且 nr_vecs 大于 0?"}
    W -- 是 --> X["WARN 并返回 NULL"]
    W -- 否 --> G["gfp 含 DIRECT_RECLAIM?<br/>改为 try_alloc_gfp 快速尝试"]
    G --> C{"bs->cache 且<br/>nr_vecs 不超过 4?"}
    C -- 是 --> P["bio_alloc_percpu_cache<br/>opf 置 REQ_ALLOC_CACHE"]
    C -- 否 --> K["kmem_cache_alloc bio_slab"]
    P -- 命中 --> I
    P -- 未命中 --> K
    K -- 成功 --> V{"nr_vecs 大于 4?"}
    V -- 是 --> BV["kmem_cache_alloc biovec_slab"]
    V -- 否 --> I["bio_init_inline / bio_init<br/>bi_pool 指向 bs"]
    BV -- 成功 --> I
    K -- 失败 --> R{"gfp 原本允许<br/>DIRECT_RECLAIM?"}
    BV -- 失败 --> R
    R -- 否 --> N["返回 NULL"]
    R -- 是 --> PU["punt_bios_to_rescuer<br/>清除 REQ_ALLOC_CACHE"] --> M["mempool_alloc bio_pool<br/>以及 bvec_pool(BIO_MAX_VECS)"] --> I
```

要点:① 快路径 `bio_alloc_percpu_cache()`(`block/bio.c:476`)在禁用抢占的前提下从本 CPU 链表弹出,若链表空且 `nr_irq >= 16` 先把中断链表拼进来(`bio_alloc_irq_cache_splice`,460);② 中路径用 `try_alloc_gfp()`(174)去掉 `__GFP_DIRECT_RECLAIM|__GFP_IO`、加上 `NORETRY|NOWARN|NOMEMALLOC`,不触发回收;③ 慢路径才动用 mempool,并且**先**调用 `punt_bios_to_rescuer()`(419)把 `current->bio_list` 中属于本 `bio_set` 的 bio 交给 rescuer 工作队列(`bio_alloc_rescue`,388),保证 mempool 的保留元素能被归还——这是避免「在 `submit_bio_noacct` 之下分配多个 bio 导致死锁」的关键(详见 §4.1)。④ bvec 数量向上取整到 slab 档位(`block/bio.c:578`),`bio_free()`(195)按 `bi_max_vecs` 反向释放:`== BIO_MAX_VECS` 还给 `bvec_pool`,`> 4` 还给 `biovec_slab`,否则内联无需释放。

### 3.3 提交入口:`submit_bio()`(`block/blk-core.c:956`)→ `submit_bio_noacct()`(`block/blk-core.c:817`)

```mermaid
sequenceDiagram
    participant FS as 提交者(fs / dm / ioctl)
    participant SB as submit_bio (956)
    participant SN as submit_bio_noacct (817)
    participant NN as submit_bio_noacct_nocheck (762)
    participant MQ as blk_mq_submit_bio (blk-mq.c:3115)
    FS->>SB: submit_bio(bio)
    SB->>SB: PGPGIN/PGPGOUT 统计, bio_set_ioprio
    SB->>SN: submit_bio_noacct(bio)
    SN->>SN: REQ_NOWAIT 能力 / crypt / should_fail_bio / bio_check_ro
    SN->>SN: bio_check_eod, blk_partition_remap (置 BIO_REMAPPED)
    SN->>SN: flush 过滤, 按 op 检查设备能力
    SN->>SN: blk_throtl_bio (可能截留 bio 并返回)
    SN->>NN: submit_bio_noacct_nocheck(bio, false)
    NN->>NN: trace_block_bio_queue, 置 BIO_TRACE_COMPLETION
    alt current 的 bio_list 非空(正处于某驱动的 submit_bio 之中)
        NN->>NN: bio_list_add 到 current 的 bio_list[0]
    else 驱动无 submit_bio 回调
        NN->>MQ: __submit_bio_noacct_mq, __submit_bio, blk_mq_submit_bio
    else 驱动有 submit_bio 回调
        NN->>NN: __submit_bio_noacct(两级链表), disk 的 fops.submit_bio
    end
```

`submit_bio_noacct` 的检查顺序(每一步失败都走 `bio_endio_status`,**消费掉 bio 的引用**):

1. `REQ_NOWAIT` 但 `bdev` 不支持 → `BLK_STS_NOTSUPP`(829)。
2. 带加密上下文却没有数据 → `WARN` + 结束;`blk_crypto_supported()`(`block/blk-crypto-internal.h:86`)为假——设备不支持该加密配置,且 bio 没有经过 `blk_crypto_submit_bio()`(`include/linux/blk-crypto.h:209`)的软件 fallback 转换——→ `NOTSUPP`(832–837)。
3. `should_fail_bio()`(586,`fail_make_request` 故障注入)返回真 → 以默认的 `BLK_STS_IOERR` 结束。
4. `bio_check_ro()`(566)只警告不拒绝;对无数据的纯 flush 放行。
5. 未置 `BIO_REMAPPED` 时:`bio_check_eod()`(599)拒绝越过设备末尾的 I/O,`blk_partition_remap()`(621)把分区相对扇区换成整盘扇区并置 `BIO_REMAPPED`。
6. flush 过滤(854):flush 必须伴随 WRITE/ZONE_APPEND;设备无写缓存时清掉 `REQ_PREFLUSH|REQ_FUA`,若 bio 不再含数据则以 `BLK_STS_OK` 直接完成。
7. 按操作检查能力(867–921):原子写要满足 `blk_validate_atomic_write_op_size()`(796);DISCARD/SECURE_ERASE/WRITE_ZEROES 需要对应 limits 非零;ZONE_APPEND 走 `blk_check_zone_append()`(640),它要求 zoned 设备、起始扇区是 zone 起点、不跨 zone、不超过 `max_zone_append_sectors`,并强制 `REQ_NOMERGE`;zone 管理操作要求目标 zone 是 sequential;`REQ_OP_FLUSH` 与 `REQ_OP_DRV_*` 一律 `NOTSUPP`。
8. `blk_throtl_bio()`(`block/blk-throttle.h:194`)若截留 bio 则直接返回,否则 `submit_bio_noacct_nocheck(bio, false)`。

`submit_bio_noacct_nocheck()`(762)是递归控制点:`current->bio_list` 非空说明当前正运行在某驱动的 `->submit_bio` 回调中,新 bio 只入队不下发;否则根据 `BD_HAS_SUBMIT_BIO` 选择 `__submit_bio_noacct_mq()`(749,单链表循环)或 `__submit_bio_noacct()`(705,双链表:把新产生的 bio 分成「更低层」与「同层」,先处理更低层,防止栈溢出)。`__submit_bio()`(670)对无 `->submit_bio` 的设备调用 `blk_mq_submit_bio()`——这就是 bio → request 的边界,细节见 [03-block-blk-mq.md](./03-block-blk-mq.md)。

### 3.4 拆分:在 blk-mq 中按 limits 切开 bio

`blk_mq_submit_bio()` 在 `bio_unaligned` 与 poll 检查之后调用 `__bio_split_to_limits()`(`block/blk-mq.c:3168` → `block/blk.h:443`),按操作分派:

| 操作 | 函数 | 位置 |
|---|---|---|
| READ/WRITE | `bio_may_need_split()` 快速判断后 `bio_split_rw()` | `block/blk.h:411`、`block/blk-merge.c:421` |
| ZONE_APPEND | `bio_split_zone_append()`——只计算段数,**禁止**拆分,需拆分则 `-EINVAL` | `block/blk-merge.c:436` |
| DISCARD/SECURE_ERASE | `bio_split_discard()` → `__bio_split_discard()`,按 `discard_granularity` 对齐 | `block/blk-merge.c:195`、`block/blk-merge.c:159` |
| WRITE_ZEROES | `bio_split_write_zeroes()` | `block/blk-merge.c:448` |

`bio_split_rw()` 用 `get_max_io_size()`(`block/blk-merge.c:229`)算出字节数上限(取 `max_sectors`、`chunk_sectors` 边界,并尽量对齐到物理块大小),再经 `bio_split_rw_at()`(`include/linux/blkdev.h:1797`)调用核心 `bio_split_io_at()`(`block/blk-merge.c:335`)。返回负值表示错误,0 表示无需拆分,正值表示应在前多少扇区处切开。随后 `bio_submit_split()`(142)调用 `bio_submit_split_bioset()`(119):`bio_split()` 切出前段、`bio_chain(split, bio)` 把前段链接到剩余部分、立即重提剩余部分,并把前段返回给 blk-mq 继续生成 request,同时置 `REQ_NOMERGE`(153)。`bio_allowed_max_sectors()`(101)给 discard 提供「按逻辑块大小向下取整的 `BIO_MAX_SIZE`」上限。

### 3.5 完成:`bio_endio()`(`block/bio.c:1909`)

```mermaid
flowchart TD
    E(["bio_endio(bio)"]) --> R{"bio_remaining_done<br/>BIO_CHAIN 计数归零?"}
    R -- 否 --> X1(["返回,等待其余链上 bio"])
    R -- 是 --> I{"bio_integrity_endio<br/>返回 true?"}
    I -- "否(异步校验中)" --> X1
    I -- 是 --> Z["blk_zone_bio_endio"]
    Z --> Q["rq_qos_done_bio"]
    Q --> T{"BIO_TRACE_COMPLETION?"}
    T -- 是 --> TR["trace_block_bio_complete"]
    T -- 否 --> C{"bi_end_io == bio_chain_endio?"}
    TR --> C
    C -- 是 --> P["__bio_chain_endio: 传播状态<br/>bio_put 子 bio, bio 改为父 bio"] --> R
    C -- 否 --> B{"BIO_COMPLETE_IN_TASK<br/>且 bio_in_atomic?"}
    B -- 是 --> D["__bio_complete_in_task<br/>入 per-CPU 队列, 工作线程调用 bi_end_io"]
    B -- 否 --> CB(["调用 bi_end_io"])
```

解释:链式 bio 的完成语义——`bio_chain(child, parent)` 让 parent 的 `__bi_remaining` 变成 2 并置 `BIO_CHAIN`,child 的 `bi_end_io` 被设为只会 `BUG()` 的哨兵 `bio_chain_endio`(`block/bio.c:337`);child 完成时 `__bio_chain_endio()`(323)把错误状态传播给 parent、`bio_put(child)` 并返回 parent,`bio_endio` 用 `goto again` 迭代处理而**不递归**。只有当 parent 自身也完成后,提交者的 `bi_end_io` 才被调用一次,由它负责 `bio_put(parent)`。这就是拆分后「原始 bio 的回调恰好触发一次」的保证。

## 4. 关键代码走读

### 4.1 `bio_alloc_bioset()`(`block/bio.c:535`)与 rescuer 死锁避免

```c
/* block/bio.c:535,节选 */
struct bio *bio_alloc_bioset(struct block_device *bdev, unsigned short nr_vecs,
			     blk_opf_t opf, gfp_t gfp, struct bio_set *bs)
{
	gfp_t saved_gfp = gfp;
	if (saved_gfp & __GFP_DIRECT_RECLAIM)
		gfp = try_alloc_gfp(gfp);
	if (bs->cache && nr_vecs <= BIO_INLINE_VECS) {
		/* 即使缓存为空也置 REQ_ALLOC_CACHE,完成时归还缓存 */
		opf |= REQ_ALLOC_CACHE;
		bio = bio_alloc_percpu_cache(bs);
	} else {
		opf &= ~REQ_ALLOC_CACHE;
	}
	/* ... 中路径:kmem_cache_alloc(bs->bio_slab) + biovec_slab ... */
	if (unlikely(!bio)) {
		if (!(saved_gfp & __GFP_DIRECT_RECLAIM))
			return NULL;
		punt_bios_to_rescuer(bs);
		opf &= ~REQ_ALLOC_CACHE;	/* 内存紧张时不还回缓存 */
		/* ... mempool_alloc(&bs->bio_pool),nr_vecs > 4 时再取 bvec_pool ... */
	}
	if (nr_vecs && nr_vecs <= BIO_INLINE_VECS)
		bio_init_inline(bio, bdev, nr_vecs, opf);
	else
		bio_init(bio, bdev, bvecs, nr_vecs, opf);
	bio->bi_pool = bs;
	return bio;
}
```

解释:函数开头的 `WARN_ON_ONCE` 要求没有 bvec 池的 `bio_set`(如 `disk->bio_split`)只能分配 `nr_vecs == 0` 的克隆 bio。`punt_bios_to_rescuer()`(419)的注释说明了问题:`submit_bio_noacct()` 把递归变成迭代,意味着在它之下分配并提交的 bio 要等当前 `->submit_bio` 返回后才被真正下发;如果堆叠驱动在一次调用里从同一个 `bio_set` 分配多个 bio,可能在 mempool 耗尽时互相等待。解决办法是在阻塞等待 mempool 之前,把 `current->bio_list[0..1]` 中 `bi_pool == bs` 的 bio 挪到 `bs->rescue_list`,并唤醒 `rescue_workqueue`(`BIOSET_NEED_RESCUER`,`bioset_init` 2127)去 `submit_bio_noacct` 它们,让 mempool 元素得以归还。注意 rescuer 只处理**本 `bio_set`** 的 bio,避免在自己的 rescuer 里再次从本 `bio_set` 分配。

释放端 `bio_put()`(`block/bio.c:842`):`BIO_REFFED` 时先减 `__bi_cnt`;`REQ_ALLOC_CACHE` 时进 `bio_put_percpu_cache()`(800)——进程上下文放 `free_list`,硬中断放 `free_list_irq`,软中断等其他原子上下文或超过 `ALLOC_CACHE_MAX` 则直接 `bio_free()`;`bio_free()` 先 `bio_uninit()`(180,释放 blkg 引用、完整性载荷、加密上下文)再按 §3.2 的规则归还 bvec 与 bio 对象。per-CPU 缓存的回收由 `bio_alloc_cache_prune()`(759)完成,CPU 下线时 `bio_cpu_dead()`(769)排空该 CPU 缓存,`bioset_exit()`(2064)经 `bio_alloc_cache_destroy()`(782)销毁。

### 4.2 `bio_init()`(`block/bio.c:217`)、`bio_reset()`(274)与 `bio_reuse()`(304)

```c
/* block/bio.c:217,节选 */
void bio_init(struct bio *bio, struct block_device *bdev, struct bio_vec *table,
	      unsigned short max_vecs, blk_opf_t opf)
{
	bio->bi_next = NULL;
	bio->bi_bdev = bdev;
	bio->bi_opf = opf;
	bio->bi_flags = 0;
	/* ... ioprio / write_hint / write_stream / status / bvec_gap_bit 清零 ... */
	bio->bi_iter.bi_sector = 0;
	bio->bi_iter.bi_size = 0;
	bio->bi_iter.bi_idx = 0;
	bio->bi_iter.bi_offset = 0;
	bio->bi_end_io = NULL;
	bio->bi_private = NULL;
#ifdef CONFIG_BLK_CGROUP
	bio->bi_blkg = NULL;
	bio->issue_time_ns = 0;
	if (bdev)
		bio_associate_blkg(bio);	/* 建立 cgroup 关联 */
#endif
	bio->bi_vcnt = 0;
	atomic_set(&bio->__bi_remaining, 1);
	atomic_set(&bio->__bi_cnt, 1);
	bio->bi_cookie = BLK_QC_T_NONE;
	bio->bi_max_vecs = max_vecs;
	bio->bi_io_vec = table;
	bio->bi_pool = NULL;
}
```

解释:`bio_init` 是「调用者自备内存」(栈上、`bio_kmalloc`、嵌入其他结构)时的初始化入口,配套的清理是 `bio_uninit()`,内核头文件明确要求二者配对(`block/bio.c:213–216` 注释)。`bio_reset()` 用 `memset(bio, 0, BIO_RESET_BYTES)` 把 `bi_max_vecs` 之前的字段全部归零、保留 `bi_io_vec` 指针并重新关联 blkg——因此 `bio_reset` 后 bvec 容量不变,但原来的页引用若已 pin 必须先 `bio_release_pages`。`bio_reuse()` 是本版本的新接口:在保留 `bi_io_vec`/`bi_vcnt`/`bi_end_io`/`bi_private` 的前提下换成新操作(典型用法是「读出后原样写到另一位置」,如 `fs/xfs/xfs_zone_gc.c:877`),它拒绝 `BIO_CLONED`、带完整性或加密上下文的 bio,并通过重新累加各 bvec 的 `bv_len` 恢复 `bi_size`。

与「设备末尾」相关的两个辅助函数:`guard_bio_eod()`(718)在 bio 起点未越界但长度越过设备末尾时调用 `bio_truncate()`(666)截断,若为 READ 则把缓冲区被截掉的部分清零,使挂载时 `bread()` 读到最后几个扇区仍能成功;`zero_fill_bio()`(646)则对整个 bio 的每一页 `memzero_bvec`。

### 4.3 `bio_add_page()`(`block/bio.c:1047`)与 `bvec_try_merge_page()`(951)

```c
/* block/bio.c:1047,节选 */
int bio_add_page(struct bio *bio, struct page *page,
		 unsigned int len, unsigned int offset)
{
	if (WARN_ON_ONCE(bio_flagged(bio, BIO_CLONED)))
		return 0;
	if (WARN_ON_ONCE(len == 0))
		return 0;
	if (bio->bi_iter.bi_size > BIO_MAX_SIZE - len)
		return 0;

	if (bio->bi_vcnt > 0) {
		struct bio_vec *bv = &bio->bi_io_vec[bio->bi_vcnt - 1];

		if (!zone_device_pages_compatible(bv->bv_page, page))
			return 0;
		if (zone_device_pages_have_same_pgmap(bv->bv_page, page) &&
		    bvec_try_merge_page(bv, page, len, offset)) {
			bio->bi_iter.bi_size += len;
			return len;
		}
	}

	if (bio->bi_vcnt >= bio->bi_max_vecs)
		return 0;
	__bio_add_page(bio, page, len, offset);
	return len;
}
```

解释:`bio_add_page` 先尝试把新页**合并进最后一个 bvec**(物理连续时 `bv_len += len`,不增加段数),失败再追加新 bvec(`__bio_add_page`,`block/bio.c:1006`:对 P2PDMA 页置 `REQ_NOMERGE`,`bvec_set_page`,`bi_size += len`,`bi_vcnt++`);返回 0 表示 bio 已满或不可合并,调用者应新开一条 bio——这是提交者侧的「填 bio」逻辑,与块层的 request 合并无关。`bvec_try_merge_page()`(951)的合并条件:① 上一 bvec 末字节物理地址 + 1 等于新页 `off` 处的物理地址;② Xen 下额外要求 `xen_biovec_phys_mergeable`;③ 跨页时要求两页在同一个复合页(`bv_page + bv_end/PAGE_SIZE == page + off/PAGE_SIZE`),KMSAN 下不允许跨页合并。`zone_device_pages_compatible()`(`block/blk.h:156`)禁止在同一个 bio 中混用不同 pgmap 的 P2PDMA 页,因为 DMA 迭代器只缓存第一段的 P2PDMA 映射状态。

其他加页封装:`bio_add_virt_nofail()`(1031,直接映射地址,调用者保证有空间)、`bio_add_folio()`(1100)/`bio_add_folio_nofail()`(1076,folio 版本,`off` 可大于 `PAGE_SIZE`)、`bio_add_vmalloc_chunk()`(1125,每次最多一页,`vmalloc_to_page` 后 `bio_add_page`,写操作额外 `flush_kernel_vmap_range`)、`bio_add_vmalloc()`(1151,循环直到加完,返回是否全部成功);`bio_add_max_vecs()`(`include/linux/bio.h:504`)用来预估 vmalloc 区域需要的 bvec 数。`bvec_try_merge_hw_page()`(982)是带 `queue_segment_boundary`/`max_segment_size` 检查的变体,目前只给完整性元数据使用(注释 974–981)。

### 4.4 `bio_iov_iter_get_pages()`(`block/bio.c:1310`):从 `iov_iter` 填充 bio

```c
/* block/bio.c:1310,节选 */
int bio_iov_iter_get_pages(struct bio *bio, struct iov_iter *iter,
			   unsigned mem_align_mask, unsigned len_align_mask)
{
	iov_iter_extraction_t flags = 0;
	struct iov_iter saved_iter;
	if (WARN_ON_ONCE(bio_flagged(bio, BIO_CLONED)))
		return -EIO;
	if (bio_iov_iter_set(bio, iter)) {	/* ITER_BVEC:直接复用调用者的 bvec */
		/* ... 检查 bvec 对齐后 iov_iter_advance,返回 0 ... */
	}
	/* ... 用户页:置 BIO_PAGE_PINNED;队列支持 P2PDMA 时 flags |= ITER_ALLOW_P2PDMA ... */
	saved_iter = *iter;
	do {
		ssize_t ret;
		ret = iov_iter_extract_bvecs(iter, bio->bi_io_vec,
				BIO_MAX_SIZE - bio->bi_iter.bi_size,
				&bio->bi_vcnt, bio->bi_max_vecs,
				mem_align_mask, flags);
		if (ret <= 0) {	/* -EINVAL:释放已 pin 页、bi_vcnt 归零、回滚 iter */
			if (!bio->bi_vcnt)
				return ret;
			break;
		}
		bio->bi_iter.bi_size += ret;
	} while (iov_iter_count(iter) && !bio_full(bio, 0));
	/* ... 首页是 P2PDMA 页则置 REQ_NOMERGE ... */
	return bio_iov_iter_align_down(bio, iter,
			&bio->bi_io_vec[bio->bi_vcnt - 1], len_align_mask);
}
```

解释:这是直接 I/O 的主力接口,调用者包括 `block/fops.c:63`(块设备直接 I/O,要求 DMA 对齐和逻辑块长度对齐)、`fs/iomap/direct-io.c:359`、`block/blk-map.c:278`。① 若 `iter` 本身是 `ITER_BVEC`,`bio_iov_iter_set()`(1185)直接把 `iter->bvec` 挂到 `bi_io_vec` 并置 `BIO_CLONED`,不拷贝;② 对用户页,`iov_iter_extract_bvecs()`(`lib/iov_iter.c:1923`)pin 页并把同一 folio 内物理连续的范围合并为一个多页 bvec,`BIO_PAGE_PINNED` 记录「完成时需要解 pin」;③ `bio_full()`(942)判定「bvec 用完或再加就超 `BIO_MAX_SIZE`」;④ 返回 0 表示成功(加入的字节数体现在 `bio->bi_iter.bi_size`),负值为错误;末尾由 `bio_iov_iter_align_down()`(1220)按 `len_align_mask` 向下对齐 `bi_size`,并把多加的部分从 iter 回退、多 pin 的页解 pin。完成时用 `bio_release_pages()`(`include/linux/bio.h:535`)→ `__bio_release_pages()`(1166,按 folio `unpin_user_folio`,可先标脏)。

当文件系统需要对直接 I/O 数据做校验和等要求一致性的操作时,用 `bio_iov_iter_bounce()`(1520)走 bounce buffer:**写**方向 `bio_iov_iter_bounce_write()`(1395)用 `folio_alloc_greedy()`(1366,从大到小尝试 2 的幂次分配)分配 folio、`bio_add_folio_nofail` 挂到 bio,再把用户数据拷入;**读**方向 `bio_iov_iter_bounce_read()`(1459)把第 0 个 bvec 留给 bounce folio,用户页从第 1 个 bvec 开始填;完成后 `bio_iov_iter_unbounce()`(1568)对读把数据 `copy_to_iter` 回用户页、解 pin、释放 folio,对写直接 `bio_free_folios()`(1382)。`bio_iov_bounce_nr_vecs()`(`include/linux/bio.h:456`)为读多算一个 bvec。当前调用者是 iomap 的 `IOMAP_DIO_BOUNCE` 路径(`fs/iomap/direct-io.c:356`)。

### 4.5 克隆与链接:`bio_alloc_clone()`(`block/bio.c:894`)、`bio_chain()`(353)

```c
/* block/bio.c:856 */
static int __bio_clone(struct bio *bio, struct bio *bio_src, gfp_t gfp)
{
	bio_set_flag(bio, BIO_CLONED);
	bio->bi_ioprio = bio_src->bi_ioprio;
	bio->bi_write_hint = bio_src->bi_write_hint;
	bio->bi_write_stream = bio_src->bi_write_stream;
	bio->bi_bvec_gap_bit = bio_src->bi_bvec_gap_bit;
	bio->bi_iter = bio_src->bi_iter;	/* 复制迭代器 = 从当前位置开始 */
	bio->bi_io_vec = bio_src->bi_io_vec;	/* 共享,不复制 */

	if (bio->bi_bdev) {
		if (bio->bi_bdev == bio_src->bi_bdev &&
		    bio_flagged(bio_src, BIO_REMAPPED))
			bio_set_flag(bio, BIO_REMAPPED);
		bio_clone_blkg_association(bio, bio_src);
	}
	if (bio_crypt_clone(bio, bio_src, gfp) < 0)
		return -ENOMEM;
	if (bio_integrity(bio_src) &&
	    bio_integrity_clone(bio, bio_src, gfp) < 0)
		return -ENOMEM;
	return 0;
}
```

解释:`bio_alloc_clone()` 用 `bio_alloc_bioset(bdev, 0, ...)` 分配一个**不带 bvec** 的新 bio,再由 `__bio_clone` 让它指向源 bio 的 `bi_io_vec`,并复制 `bi_iter`(因此克隆从源 bio **当前**位置开始,而非从头);它不复制 `bi_status`、`bi_end_io`、`bi_private`,这些由调用者重新设置。调用者拥有克隆 bio 但不拥有 bvec,必须保证克隆先于源 bio 释放。`bio_init_clone()`(921)是调用者自备内存的版本。同设备且源已 `BIO_REMAPPED` 时克隆继承该标志,避免分区偏移被加两次。

`bio_chain()`(353)要求 bio 尚未设置 `bi_private`/`bi_end_io`,然后把 `bi_private` 指向 parent、`bi_end_io` 指向哨兵、`bio_inc_remaining(parent)`(`include/linux/bio.h:699`,置 `BIO_CHAIN` 并增加 `__bi_remaining`)。`bio_chain_and_submit()`(372)和 `blk_next_bio()`(381)是「把上一条 bio 链到新 bio 上并提交上一条」的惯用封装,`block/blk-lib.c:68` 的 `__blkdev_issue_discard` 就用它把多条 discard bio 串起来,最后只 `submit_bio_wait` 最后一条。

### 4.6 `bio_split()`(`block/bio.c:1972`)与 `bio_split_io_at()`(`block/blk-merge.c:335`)

```c
/* block/bio.c:1972,节选 */
struct bio *bio_split(struct bio *bio, int sectors, gfp_t gfp, struct bio_set *bs)
{
	struct bio *split;

	if (WARN_ON_ONCE(sectors <= 0))
		return ERR_PTR(-EINVAL);
	if (WARN_ON_ONCE(sectors >= bio_sectors(bio)))
		return ERR_PTR(-EINVAL);
	/* Zone append commands cannot be split */
	if (WARN_ON_ONCE(bio_op(bio) == REQ_OP_ZONE_APPEND))
		return ERR_PTR(-EINVAL);
	/* atomic writes cannot be split */
	if (bio->bi_opf & REQ_ATOMIC)
		return ERR_PTR(-EINVAL);

	split = bio_alloc_clone(bio->bi_bdev, bio, gfp, bs);
	if (!split)
		return ERR_PTR(-ENOMEM);

	split->bi_iter.bi_size = sectors << 9;
	if (bio_integrity(split))
		bio_integrity_trim(split);
	bio_advance(bio, split->bi_iter.bi_size);
	/* gap bit 只对切出的前段有效,剩余部分下次拆分时重新计算 */
	bio->bi_bvec_gap_bit = 0;
	/* ... BIO_TRACE_COMPLETION 标志复制给前段 ... */
	return split;
}
```

解释:`bio_split` 本身**不做链接**,它只负责:克隆出前段、把前段 `bi_size` 设为 `sectors << 9`、用 `bio_advance` 把源 bio 推进到剩余部分(共享 bvec,各自迭代器不同)。链接与重提由 `bio_submit_split_bioset()`(`block/blk-merge.c:119`)完成:`bio_chain(split, bio)` 后对剩余 bio 做 `should_fail_bio`/`blk_throtl_bio`,再 `submit_bio_noacct_nocheck(bio, true)`——`split=true` 让剩余部分插到 `current->bio_list[0]` **头部**,使得它比本次提交产生的其他 bio 更早被处理,保持顺序。

```c
/* block/blk-merge.c:335,节选(上半:遍历与统计) */
int bio_split_io_at(struct bio *bio, const struct queue_limits *lim,
		unsigned *segs, unsigned max_bytes, unsigned len_align_mask)
{
	struct bio_vec bv, bvprv, *bvprvp = NULL;
	unsigned nsegs = 0, bytes = 0, gaps = 0;
	struct bvec_iter iter;
	unsigned start_align_mask = lim->dma_alignment;
	/* ... 有加密上下文时,两个对齐掩码再叠加 data_unit_size-1 ... */
	bio_for_each_bvec(bv, bio, iter) {
		if (bv.bv_offset & start_align_mask || bv.bv_len & len_align_mask)
			return -EINVAL;
		if (bvprvp) {
			if (bvec_gap_to_prev(lim, bvprvp, bv.bv_offset))
				goto split;	/* 设备不允许 SG gap */
			gaps |= bvec_seg_gap(bvprvp, &bv);
		}
		if (nsegs < lim->max_segments && bytes + bv.bv_len <= max_bytes &&
		    bv.bv_offset + bv.bv_len <= lim->max_fast_segment_size) {
			nsegs++;			/* 整个 bvec 能放进当前 bio */
			bytes += bv.bv_len;
		} else if (bvec_split_segs(lim, &bv, &nsegs, &bytes,
				lim->max_segments, max_bytes))
			goto split;	/* bvec 本身要在中间切开 */
		bvprv = bv;
		bvprvp = &bvprv;
	}
	*segs = nsegs;
	bio->bi_bvec_gap_bit = ffs(gaps);
	return 0;	/* 无需拆分;需要拆分时跳到下方 split: */
```

```c
/* block/blk-merge.c:382,节选(下半:需要拆分时的返回值计算) */
split:
	if (bio->bi_opf & REQ_ATOMIC)
		return -EINVAL;		/* 原子写禁止拆分 */
	if (bio->bi_opf & REQ_NOWAIT)
		return -EAGAIN;		/* 拆分需要分配内存 */
	*segs = nsegs;
	bytes = ALIGN_DOWN(bytes, bio_split_alignment(bio, lim));
	if (!bytes)
		return -EINVAL;
	bio_clear_polled(bio);	/* 拆分后关闭 iopoll */
	bio->bi_bvec_gap_bit = ffs(gaps);
	return bytes >> SECTOR_SHIFT;
```

解释:遍历**多页 bvec**,统计在 `max_segments`/`max_bytes`/`max_fast_segment_size` 约束下能放下的段数与字节数;超大 bvec 由 `bvec_split_segs()`(282)按 `max_segment_size` 与 `virt_boundary_mask` 切成多段。需要拆分时,把字节数按 `bio_split_alignment()`(308:zoned 设备的写按 `zone_write_granularity`,否则按 `logical_block_size`)向下对齐,避免切出不合逻辑块尺寸的 bio;`REQ_ATOMIC` 禁止拆分,`REQ_NOWAIT` 因拆分需要分配内存而返回 `-EAGAIN`。`bi_bvec_gap_bit` 记录所有偏移里最低的置位,合并时由 `bio_seg_gap()`(`block/blk-merge.c:752`)取两条 bio 及其衔接处的最小非零值,最终经 `req_phys_gap_mask()` 变成掩码供 DMA 地址对齐优化。`*segs` 在两条路径上都会输出,`blk_mq_bio_to_request()`(`block/blk-mq.c:2678`)把它直接写入 `rq->nr_phys_segments`,省去重新计算。

### 4.7 `bio_endio()`(`block/bio.c:1909`)、`bio_await()`(1594)与延迟完成

```c
/* block/bio.c:1909,节选 */
void bio_endio(struct bio *bio)
{
again:
	if (!bio_remaining_done(bio))
		return;
	if (!bio_integrity_endio(bio))
		return;

	blk_zone_bio_endio(bio);
	rq_qos_done_bio(bio);

	if (bio->bi_bdev && bio_flagged(bio, BIO_TRACE_COMPLETION)) {
		trace_block_bio_complete(bdev_get_queue(bio->bi_bdev), bio);
		bio_clear_flag(bio, BIO_TRACE_COMPLETION);
	}
	/* 链式 bio 用迭代而非递归,避免栈溢出 */
	if (bio->bi_end_io == bio_chain_endio) {
		bio = __bio_chain_endio(bio);
		goto again;
	}
	/* ... CONFIG_BLK_CGROUP: blkg_put(bio->bi_blkg) 并置空(为忘记 bio_uninit 的调用者兜底) ... */
	if (bio_flagged(bio, BIO_COMPLETE_IN_TASK) && bio_in_atomic())
		__bio_complete_in_task(bio);
	else if (bio->bi_end_io)
		bio->bi_end_io(bio);
}
```

解释:`bio_remaining_done()`(1877)在无 `BIO_CHAIN` 时恒返回真,否则递减 `__bi_remaining` 并在归零时清标志;`bio_integrity_endio()`(`block/blk.h:261`)在块层代为生成的完整性校验异步进行时返回假,本次调用到此为止,校验完成后会再次调用 `bio_endio`;`blk_zone_bio_endio()`(`block/blk.h:561`)唤醒 zone write plugging 或处理 zone 管理操作完成;`rq_qos_done_bio()`(`block/blk-rq-qos.h:138`)通知 wbt/iocost 等策略。注意 `blkg` 的释放在此处兜底,因为不少 `bio_init` 的调用者忘了 `bio_uninit`。

同步等待:`bio_await()`(1594)在栈上声明 `completion`,覆盖 `bi_private`/`bi_end_io`(设为 `bio_wait_end_io`,1576),置 `REQ_SYNC`,调用 `submit` 回调(默认 `submit_bio`)后 `blk_wait_io`;`submit_bio_wait()`(1622)在此基础上把 `bi_status` 转成 errno 并返回,**不释放 bio 引用**。`bio_submit_or_kill()`(1638)在 `BLKDEV_ZERO_KILLABLE` 且进程收到致命信号时改用 `bio_endio_cb`(1629)直接结束 bio 并返回 `-EINTR`,否则等同 `submit_bio_wait`。调用者是 `blkdev_issue_zeroout`(`block/blk-lib.c:158`、`block/blk-lib.c:233`)与 `blk_ioctl_discard`(`block/ioctl.c:165`)。

延迟到进程上下文:若 `BIO_COMPLETE_IN_TASK` 置位且 `bio_in_atomic()`(`include/linux/bio.h:377`)为真,`__bio_complete_in_task()`(1860)把 bio 放入本 CPU 的 `bio_complete_batch.list` 并在队列由空变非空时排队 `bio_complete_work_fn`(1838)到 `bio_complete_wq`(2213 创建,`WQ_MEM_RECLAIM`);提交者可静态置位(如 `fs/buffer.c:1131`),或在完成回调中动态调用 `bio_complete_in_task()`(`include/linux/bio.h:399`,该函数用 `BIO_COMPLETE_IN_TASK` 兼作「已延迟」哨兵)。CPU 热插拔时 `bio_complete_batch_cpu_down_prep`/`bio_complete_batch_cpu_dead`(2161/2171)负责停用并排空工作项。

### 4.8 `__submit_bio_noacct()`(`block/blk-core.c:705`):递归转迭代

```c
/* block/blk-core.c:705,节选 */
static void __submit_bio_noacct(struct bio *bio)
{
	struct bio_list bio_list_on_stack[2];
	BUG_ON(bio->bi_next);
	bio_list_init(&bio_list_on_stack[0]);
	current->bio_list = bio_list_on_stack;
	do {
		struct request_queue *q = bdev_get_queue(bio->bi_bdev);
		struct bio_list lower, same;

		/* [1] 保存上一轮未处理的;[0] 作为本轮 ->submit_bio 的新队列 */
		bio_list_on_stack[1] = bio_list_on_stack[0];
		bio_list_init(&bio_list_on_stack[0]);
		__submit_bio(bio);
		bio_list_init(&lower);
		bio_list_init(&same);
		while ((bio = bio_list_pop(&bio_list_on_stack[0])) != NULL)
			if (q == bdev_get_queue(bio->bi_bdev))
				bio_list_add(&same, bio);
			else
				bio_list_add(&lower, bio);
		/* 先处理更低层,再同层,最后上一轮剩下的 */
		bio_list_merge(&bio_list_on_stack[0], &lower);
		bio_list_merge(&bio_list_on_stack[0], &same);
		bio_list_merge(&bio_list_on_stack[0], &bio_list_on_stack[1]);
	} while ((bio = bio_list_pop(&bio_list_on_stack[0])));

	current->bio_list = NULL;
}
```

解释:这是 `bio_list` 最精妙的使用。堆叠设备(dm/md)的 `->submit_bio` 在处理一条 bio 时可能产生并「提交」多条子 bio;如果让它们递归下发,层数一深就会耗尽内核栈。`submit_bio_noacct_nocheck` 看到 `current->bio_list` 非空就只把子 bio 挂到 `[0]`,等当前 `->submit_bio` 返回后由本循环统一处理。「先 lower 后 same」保证下层的 bio 先于同层的 bio 下发,维持每层 `->submit_bio` 不重入。对无 `->submit_bio` 的纯 blk-mq 设备,`__submit_bio_noacct_mq()`(749)只需一个链表。`punt_bios_to_rescuer()`(§4.1)操作的就是这两个链表。

## 5. 配置与开关

bio 本身几乎没有可调参数,相关开关主要是决定 `struct bio` 可选字段与旁路功能的编译选项:

| Kconfig | 位置 | 影响 |
|---|---|---|
| `BLOCK` | `block/Kconfig:5` | 整个块层;关闭后 bio 代码不存在 |
| `BLK_DEV_INTEGRITY` | `block/Kconfig:63` | `bi_integrity` 字段;`bio_uninit`/`__bio_clone`/`bio_endio`/`__bio_advance`/`bio_split` 中的完整性分支 |
| `BLK_INLINE_ENCRYPTION` / `BLK_INLINE_ENCRYPTION_FALLBACK` | `block/Kconfig:195` / 202 | `bi_crypt_context` 字段;`submit_bio_noacct` 中的 `blk_crypto_supported` 检查;fallback 允许无硬件时用 crypto API(此时 `enc_bio_set` 用 `BIOSET_NEED_BVECS`,`block/blk-crypto-fallback.c:547`) |
| `BLK_DEV_ZONED` | `block/Kconfig:97` | `BIO_ZONE_WRITE_PLUGGING`/`BIO_EMULATES_ZONE_APPEND` 的处理(`blk_zone_bio_endio`)、`bio_split_zone_append`、`bio_split_alignment` 的 `zone_write_granularity` |
| `BLK_CGROUP` / `BLK_CGROUP_IOCOST` | `init/Kconfig:1130` / `block/Kconfig:154` | `bi_blkg`、`issue_time_ns` 字段 / `bi_iocost_cost` 字段 |
| `BLK_DEV_THROTTLING` | `block/Kconfig:106` | `blk_throtl_bio` 真正生效,否则是 `include` 内的恒假桩(`block/blk-throttle.h:148`) |
| `FAIL_MAKE_REQUEST` | `block/Kconfig` | `should_fail_bio` 故障注入 |
| `CONFIG_DEBUG_KERNEL` | — | `bio_iov_bvec_aligned` 做全量对齐检查(`block/bio.c:1254`),否则只检查首段 |
| `CONFIG_KMSAN` | — | `bvec_try_merge_page` 禁止跨页合并(`block/bio.c:964`) |

运行时接口:

- **故障注入**:`fail_make_request=<interval>,<probability>,...` 启动参数,或 debugfs `/sys/kernel/debug/fail_make_request/`(`block/blk-core.c:543–558`);只对设置了 `BD_MAKE_IT_FAIL` 的设备(通过 `/sys/block/<dev>/make-it-fail`)生效,`should_fail_bio()`(586)据此让 bio 以 `BLK_STS_IOERR` 结束。
- **sysfs limits**(详见 [04-block-queue-limits.md](./04-block-queue-limits.md)):`/sys/block/<dev>/queue/max_segments`、`max_sectors`、`max_fast_segment_size`、`virt_boundary_mask`(`block/blk-sysfs.c:665`)、`dma_alignment`、`chunk_sectors`、`discard_granularity` 等,直接决定 §3.4/§4.6 的拆分结果。
- **tracepoints**(`/sys/kernel/tracing/events/block/`):`block_bio_queue`(`submit_bio_noacct_nocheck`)、`block_split`(`bio_submit_split_bioset`)、`block_bio_remap`(`blk_partition_remap`)、`block_bio_complete`(`bio_endio`)、`block_getrq`(`blk_mq_submit_bio`),配合 `BIO_TRACE_COMPLETION` 使用。
- **`bio_alloc` 相关的调优**没有模块参数;per-CPU 缓存阈值是编译期常量(`block/bio.c:28–29`)。

## 6. 与其他模块的交互

| 方向 | 模块 | 接口 / 说明 |
|---|---|---|
| 上游 | VFS 读写、直接 I/O | `fs/iomap/direct-io.c` 与 `block/fops.c` 用 `bio_iov_vecs_to_alloc`(`include/linux/bio.h:440`)估 bvec 数,再 `bio_iov_iter_get_pages`/`bio_iov_iter_bounce` 填页;见 [18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[12-fs-netfs-iomap.md](../fs/12-fs-netfs-iomap.md) |
| 上游 | 页缓存回写 | `fs/buffer.c`、`fs/iomap/ioend.c` 构造 bio 并用 `BIO_COMPLETE_IN_TASK` 保证回调在进程上下文;见 [35-mm-page-cache.md](../memory/35-mm-page-cache.md) |
| 上游 | 内存管理 | 用户页 pin 走 `iov_iter_extract_pages`→GUP([48-mm-gup.md](../memory/48-mm-gup.md));bio/bvec 对象来自 slab/mempool([13-mm-slub.md](../memory/13-mm-slub.md));bounce buffer 用 `folio_alloc`([12-mm-buddy.md](../memory/12-mm-buddy.md)) |
| 上游 | ioctl/库函数 | `blk_alloc_discard_bio`(`block/blk-lib.c:38`)、`blkdev_issue_discard`、`bdev_rw_virt`(`block/bio.c:1659`)、`bio_submit_or_kill` 服务于 `blkdev_issue_zeroout`(`block/blk-lib.c:158`)与 `blk_ioctl_discard`(`block/ioctl.c:122`)等可被致命信号打断的同步路径;见 [01-block-bdev.md](./01-block-bdev.md) |
| 旁路 | cgroup / rq_qos / throttle | `bio_associate_blkg`(`block/blk-cgroup.c:2175`)在 `bio_init` 中建立关联;`blk_cgroup_bio_start`(`block/blk-cgroup.h:483`)计费;`blk_throtl_bio` 可截留 bio;`rq_qos_done_bio` 在完成时通知;`blkcg_punt_bio_submit`(`block/blk-cgroup.c:248`)用 `bio_list` 把 bio 交给每 blkg 的工作项;见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md) |
| 旁路 | 完整性 | `bi_integrity` 的分配/克隆/推进/裁剪/完成校验全在 `block/bio-integrity.c`;见 [08-block-integrity.md](./08-block-integrity.md) |
| 旁路 | 内联加密 | `bio_crypt_set_ctx`(`block/blk-crypto.c:101`)、`bio_crypt_clone`/`bio_crypt_advance`/`bio_crypt_free_ctx`(`block/blk-crypto-internal.h:153–164`)、`blk_crypto_submit_bio`(`include/linux/blk-crypto.h:209`);见 [10-block-crypto.md](./10-block-crypto.md) |
| 旁路 | zoned | `blk_zone_bio_endio`(`block/blk.h:561`)、`BIO_ZONE_WRITE_PLUGGING`、`blk_check_zone_append`;见 [09-block-zoned.md](./09-block-zoned.md) |
| 下游 | blk-mq | `blk_mq_submit_bio`(`block/blk-mq.c:3115`)消费 bio:`__bio_split_to_limits`、`blk_mq_attempt_bio_merge`(3027)、`blk_mq_bio_to_request`(2678);`bio_poll`(982)/`iocb_bio_iopoll`(1028)用 `bi_cookie` 驱动 `blk_mq_poll`(5297);见 [03-block-blk-mq.md](./03-block-blk-mq.md) |
| 下游 | 合并/limits | `block/blk-merge.c` 的拆分与 `blk_rq_append_bio`(`block/blk-map.c:427`)把 bio 挂到 request;见 [04-block-queue-limits.md](./04-block-queue-limits.md) |
| 下游 | 堆叠驱动(dm/md/bcache) | 私有 `bio_set`(如 `drivers/md/dm-table.c:1091`)、`BIOSET_NEED_RESCUER`(bcache)、`bio_alloc_clone`+`bio_chain`+`submit_bio_noacct`;`blk_steal_bios`(`block/blk-mq.c:3416`)从 request 中「偷」bio |
| 下游 | 工作队列 | `rescue_workqueue`、`bio_complete_wq` 均为 `WQ_MEM_RECLAIM`;见 [21-workqueue.md](../sync/21-workqueue.md) |

整体位置参考 [00-block-overview.md](./00-block-overview.md)。

## 7. 参考资料

- `Documentation/block/biovecs.rst`——不可变 bvec 与 `bvec_iter` 设计、多页 bvec、`bio_for_each_bvec` 的官方说明。
- `Documentation/block/blk-mq.rst`——blk-mq 概览(bio 如何进入 request)。
- `Documentation/block/inline-encryption.rst`、`Documentation/block/data-integrity.rst`——`bi_crypt_context` 与 `bi_integrity` 的用户视角说明。
- `Documentation/block/error-injection.rst`——基于 debugfs、按扇区范围注入指定 `blk_status_t` 的可配置错误注入(与 `fail_make_request` 是两套机制)。
- 本系列:[00-block-overview.md](./00-block-overview.md)、[01-block-bdev.md](./01-block-bdev.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)、[08-block-integrity.md](./08-block-integrity.md)、[09-block-zoned.md](./09-block-zoned.md)、[10-block-crypto.md](./10-block-crypto.md)。
- 其他目录:[18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[12-fs-netfs-iomap.md](../fs/12-fs-netfs-iomap.md)、[35-mm-page-cache.md](../memory/35-mm-page-cache.md)、[48-mm-gup.md](../memory/48-mm-gup.md)、[13-mm-slub.md](../memory/13-mm-slub.md)、[21-workqueue.md](../sync/21-workqueue.md)。
