# 03 blk-mq:多队列块层的核心路径

> **对应源码**:`block/blk-mq.c`、`block/blk-mq-tag.c`、`block/blk-mq-cpumap.c`、`block/blk-mq-dma.c`、`block/blk-mq.h`(内部头)、`include/linux/blk-mq.h`、`include/linux/blk_plug.h`、`block/blk-core.c`(plug 与队列引用计数部分)、`block/blk-timeout.c`、`include/linux/sbitmap.h`;调度器接口只涉及 `block/blk-mq-sched.c`/`.h` 的调用点
> **内核版本**:v7.3.9

## 1. 概述

blk-mq(multi-queue,多队列块层)是 `submit_bio_noacct()` 之后、设备驱动 `->queue_rq()` 之前的全部路径:它把 bio 组装成 `struct request`,为其分配 tag(硬件队列内的唯一编号),在"能直接下发就直接下发、不能就排队等下次运行"的原则下把请求送到驱动,并在驱动报告完成时回收 tag、结束 bio。它解决的是单队列 `request_queue` 在多核上的锁竞争问题:提交侧用 **per-CPU 软件队列**(`struct blk_mq_ctx`),下发侧用 **每硬件队列一个 `struct blk_mq_hw_ctx`**,两者通过 `set->map[type].mq_map[cpu]` 建立映射,提交路径绝大多数时候不需要任何跨 CPU 的锁。

数据面入口是 `block/blk-mq.c:3115(blk_mq_submit_bio)`(由 `block/blk-core.c:670(__submit_bio)` 调用,其上游是 `block/blk-core.c:749(__submit_bio_noacct_mq)`);控制面入口是驱动调用的 `block/blk-mq.c:4895(blk_mq_alloc_tag_set)` 与 `block/blk-mq.c:4445(blk_mq_alloc_queue)`/`block/blk-mq.c:4498(__blk_mq_alloc_disk)`;块层在 `block/blk-core.c:1314(blk_dev_init)` 创建 `kblockd` 工作队列与 `request_queue` slab,在 `block/blk-mq.c:5353(blk_mq_init)` 注册 `BLOCK_SOFTIRQ` 与 CPU 热插拔回调。

本版本(v7.3.9)与旧文档常见的差异,下文均以源码为准:

- `struct blk_plug` 的 `mq_list`/`cached_rqs` 是单链表 `struct rq_list`(`include/linux/blk_plug.h:10`),`struct request` 中 `queuelist` 与 `rq_next` 共用一个 union;plug 里可以**预分配一批请求**(`cached_rqs` + `nr_ios`)供同一批提交复用。
- "none" 调度器就是 **没有调度器**:`q->elevator == NULL`;有调度器时也不是所有请求都走调度器,由 `RQF_USE_SCHED` 逐请求决定(`block/blk-mq.c:542(blk_mq_rq_late_init)`)。
- 冻结用 `q_usage_counter`(percpu_ref)+ `mq_freeze_depth`;静默(quiesce)用队列级 `QUEUE_FLAG_QUIESCED` + RCU/SRCU,**不是** `BLK_MQ_S_STOPPED`(后者是驱动 `blk_mq_stop_hw_queue` 用的硬件队列级开关)。
- `blk_mq_update_nr_requests` 位于 `block/blk-mq.c:5041`,`q->elevator_lock`/`q->limits_lock`/`q->sysfs_lock` 三把锁分工明确。
- 新增 `block/blk-mq-dma.c`:为驱动提供"按块层分段规则"的 DMA 映射迭代器。

## 2. 关键数据结构

### 2.1 四个核心对象总览

```mermaid
flowchart LR
    TS["blk_mq_tag_set<br/>ops / map(每类一个) / tags(每 hctx 一个)<br/>shared_tags(BLK_MQ_F_TAG_HCTX_SHARED)"]
    Q["struct request_queue<br/>queue_ctx(per-CPU) / queue_hw_ctx 指针数组(__rcu)<br/>elevator(NULL = none) / q_usage_counter"]
    CTX["struct blk_mq_ctx(每 CPU 一个)<br/>rq_lists[3] / index_hw[3] / hctxs[3]"]
    HCTX["struct blk_mq_hw_ctx(每硬件队列一个)<br/>dispatch / state / cpumask / ctx_map<br/>tags / sched_tags / run_work"]
    TAG["struct blk_mq_tags<br/>bitmap_tags / breserved_tags(sbitmap_queue)<br/>static_rqs / rqs 指针数组"]
    RQ["struct request<br/>tag / internal_tag / mq_ctx / mq_hctx"]
    TS -->|q->tag_set| Q
    TS -.->|ops->queue_rq| HCTX
    TS -->|map: blk_mq_map_swqueue| CTX
    Q --> CTX
    Q --> HCTX
    CTX -->|hctxs[type]| HCTX
    HCTX -->|ctxs[] / ctx_map| CTX
    TS -->|tags / shared_tags| HCTX
    HCTX -->|tags / sched_tags| TAG
    TAG -->|static_rqs[tag]| RQ
    RQ --> CTX
    RQ --> HCTX
```

驱动视角:`tag_set` 描述"硬件有几类、几个队列,每个队列多深,每个请求带多少私有数据";`blk_mq_alloc_queue` 据此建出 `request_queue` 及其全部 ctx/hctx。请求视角:一个 `request` 同时挂在某个 `ctx`(提交 CPU)、某个 `hctx`(目标硬件队列)和某个 `tags`(驱动 tag 池或调度器 tag 池)上。

### 2.2 `struct request_queue`(`include/linux/blkdev.h:488`)

| 字段 | 含义 |
|---|---|
| `mq_ops` / `tag_set` / `queuedata` | 驱动回调表、所属 tag set、驱动私有指针;`queue_is_mq()` 以 `mq_ops != NULL` 判定 |
| `queue_ctx`(percpu)/ `queue_hw_ctx[]`(`__rcu`,`__counted_by_ptr(nr_hw_queues)`)/ `nr_hw_queues` | 软件队列数组、硬件队列指针数组(RCU 保护,在线更新时整体替换)与数量 |
| `queue_flags`:`QUEUE_FLAG_DYING/QUIESCED/REGISTERED/SAME_COMP/SAME_FORCE/HCTX_ACTIVE/SQ_SCHED/RQ_ALLOC_TIME/BIO_ISSUE_TIME/FAIL_IO/NO_ELV_SWITCH` 等 | 队列级状态位,枚举在 `include/linux/blkdev.h:663`;`QUEUE_FLAG_MQ_DEFAULT` 默认带 `SAME_COMP` |
| `limits` / `elevator` / `rq_qos` / `fq` / `flush_list` | 队列限制、I/O 调度器(可为 NULL)、rq_qos 链、flush 机器与 flush 请求列表 |
| `q_usage_counter`(percpu_ref)/ `mq_freeze_depth` / `mq_freeze_lock` / `mq_freeze_wq` / `mq_freeze_owner*`(仅 LOCKDEP) | 队列引用计数与冻结机制,见 §3.7 |
| `quiesce_depth` | 静默嵌套深度 |
| `timeout` / `timeout_work` / `rq_timeout`;`requeue_lock` / `requeue_list` / `requeue_work` | 超时定时器(前滚式)与超时扫描工作;requeue 队列与其工作项 |
| `elevator_lock` / `sysfs_lock` / `limits_lock` / `queue_lock` | 调度器切换、sysfs 属性、limits 修改、杂项自旋锁;更新 elevator/nr_hw_queues 的顺序是"先冻结再拿 `elevator_lock`" |
| `unused_hctx_list` / `unused_hctx_lock` | 已退出但尚未释放的 hctx,供 `__blk_mq_update_nr_hw_queues` 复用 |
| `nr_requests` / `async_depth` / `nr_active_requests_shared_tags` / `sched_shared_tags` | 调度器深度限制与共享 tag 计数 |

### 2.3 软件队列 `struct blk_mq_ctx`(`block/blk-mq.h:19`)

```c
struct blk_mq_ctx {
	struct {
		spinlock_t		lock;
		struct list_head	rq_lists[HCTX_MAX_TYPES];
	} ____cacheline_aligned_in_smp;

	unsigned int		cpu;
	unsigned short		index_hw[HCTX_MAX_TYPES];
	struct blk_mq_hw_ctx 	*hctxs[HCTX_MAX_TYPES];

	struct request_queue	*queue;
	struct blk_mq_ctxs      *ctxs;
	struct kobject		kobj;
} ____cacheline_aligned_in_smp;
```

每个可能的 CPU 一个(`q->queue_ctx`,由 `struct blk_mq_ctxs`(`block/blk-mq.h:11`)承载并在释放时提供 kobject)。`rq_lists[type]` 是该 CPU 上等待下发的请求,**没有调度器时请求就排在这里**;`hctxs[type]` 是三类硬件队列(默认/读/轮询)各映射到哪个 hctx;`index_hw[type]` 是该 ctx 在目标 hctx 的 `ctxs[]` 数组中的下标,也是 `hctx->ctx_map` 的位号。`lock` 只保护本 CPU 的 `rq_lists`,提交者与运行队列者在最坏情况下才争用。

### 2.4 硬件队列 `struct blk_mq_hw_ctx`(`include/linux/blk-mq.h:322`)

| 字段 | 含义 |
|---|---|
| `lock` + `dispatch` + `state` | 同一缓存行:`dispatch` 是"驱动暂时拒收"的请求列表,下次运行队列优先处理;`state` 为 `BLK_MQ_S_*`(`include/linux/blk-mq.h:721`):`STOPPED`(驱动停队)、`TAG_ACTIVE`(共享 tag 的活跃用户)、`SCHED_RESTART`(调度器要求重跑)、`INACTIVE`(所属 CPU 全部下线) |
| `run_work`(delayed_work)/ `cpumask` / `next_cpu` / `next_cpu_batch` | 异步运行队列的工作项与 kworker CPU 选择(每 `BLK_MQ_CPU_WORK_BATCH`=8 个切换一次 CPU) |
| `flags`(`BLK_MQ_F_*`,继承自 tag set)/ `type`(`enum hctx_type`,`include/linux/blk-mq.h:488`)/ `queue_num` / `numa_node` | 队列行为、类型(DEFAULT/READ/POLL)、编号、NUMA 节点 |
| `ctx_map`(sbitmap)/ `ctxs[]` / `nr_ctx` / `dispatch_from` | 映射到本 hctx 的软件队列位图(有请求则置位)、数组与个数,以及无调度器时轮转出发的 ctx |
| `dispatch_busy` | EWMA(指数加权移动平均)忙闲度,决定提交路径是否跳过"直接下发" |
| `tags` / `sched_tags` | 驱动 tag 池与调度器 tag 池(两类 `struct blk_mq_tags`) |
| `dispatch_wait` / `dispatch_wait_lock` / `wait_index`;`nr_active` | 共享 tag 时挂到 sbitmap 等待队列上的 `wait_queue_entry`(tag 释放时唤醒重跑);共享 tag(`BLK_MQ_F_TAG_QUEUE_SHARED`)时本 hctx 的活跃请求数,用于公平分配 |
| `fq` / `driver_data` / `sched_data` | flush 队列、驱动私有数据、调度器私有数据 |
| `cpuhp_online` / `cpuhp_dead` / `hctx_list` / `kobj` / `debugfs_dir` | CPU 热插拔实例、`unused_hctx_list` 链入点、sysfs/debugfs |

### 2.5 tag 池 `struct blk_mq_tags`(`include/linux/blk-mq.h:778`)与 `sbitmap_queue`

```c
struct blk_mq_tags {
	unsigned int nr_tags;
	unsigned int nr_reserved_tags;
	unsigned int active_queues;

	struct sbitmap_queue bitmap_tags;
	struct sbitmap_queue breserved_tags;

	struct request **rqs;
	struct request **static_rqs;
	struct list_head page_list;

	spinlock_t lock;
	struct rcu_head rcu_head;
};
```

- `bitmap_tags`/`breserved_tags`:两个 `struct sbitmap_queue`(`include/linux/sbitmap.h:109`)。普通 tag 的实际编号 = 位号 + `nr_reserved_tags`,保留 tag(`BLK_MQ_REQ_RESERVED`,供 SCSI EH 等使用)占编号 `[0, nr_reserved_tags)`。
- `sbitmap_queue` 内部是按缓存行分字的位图(每字一个 per-CPU `alloc_hint`,让不同 CPU 优先在不同字上找位)加 `SBQ_WAIT_QUEUES`(8)个 `sbq_wait_state` 等待队列,`wake_batch`/`wake_index` 控制"释放多少个才唤醒、唤醒哪一个队列",避免所有等待者挤在同一个 waitqueue 上。
- `static_rqs[tag]`:每个 tag 对应一个**预分配、常驻**的 `struct request`(+ 驱动 `cmd_size` 私有区,按缓存行对齐),由 `block/blk-mq.c:3610(blk_mq_alloc_rqs)` 分配并经 `block/blk-mq.c:3595(blk_mq_init_request)` 初始化;`rqs[tag]` 在 `blk_mq_start_request` 时指向在途的 request,完成时不清零(遍历方 `block/blk-mq-tag.c:268(blk_mq_find_and_get_req)` 用 `rq->tag == bitnr` + 引用计数校验其有效性),销毁时由 `block/blk-mq.c:3458(blk_mq_clear_rq_mapping)` 清零;它是超时扫描与诊断遍历的反向索引。
- 每个驱动通常有两套:`hctx->tags`(驱动 tag,下发时分配)和 `hctx->sched_tags`(调度器 tag,分配请求时就占用,默认每 hctx `2 * min(queue_depth, 128)` 个,见 `block/blk-mq-sched.c:508(blk_mq_alloc_sched_tags)`)。有调度器时请求先拿 sched tag(`rq->internal_tag`),下发前再拿驱动 tag(`rq->tag`);共享模式(`BLK_MQ_F_TAG_HCTX_SHARED`)下所有 hctx 的 `tags` 指向同一个 `set->shared_tags`,`blk_mq_is_shared_tags()`(`block/blk-mq.h:229`)决定计数走 `q->nr_active_requests_shared_tags` 还是 `hctx->nr_active`。

### 2.6 `struct blk_mq_tag_set`(`include/linux/blk-mq.h:537`)与 `struct blk_mq_ops`(`include/linux/blk-mq.h:580`)

`blk_mq_tag_set`:驱动填写的"模板"——`ops`、`map[HCTX_MAX_TYPES]`(每类一个 `struct blk_mq_queue_map`:`mq_map[]`/`nr_queues`/`queue_offset`,NVMe 用 `queue_offset` 把 READ/POLL 队列映射到不同硬件队列区间)、`nr_maps`、`nr_hw_queues`、`queue_depth`、`reserved_tags`、`cmd_size`、`numa_node`、`timeout`、`flags`(`BLK_MQ_F_TAG_QUEUE_SHARED`/`STACKING`/`TAG_HCTX_SHARED`/`BLOCKING`/`TAG_RR`/`NO_SCHED_BY_DEFAULT`,`include/linux/blk-mq.h:694`)、`driver_data`;块层填的 `tags[]`/`shared_tags`、`tag_list`(使用该 set 的所有队列)、`tag_list_lock`、`quiesce_lock`/`quiesce_depth`、`srcu`(`BLOCKING` 时)、`update_nr_hwq_lock`。

`blk_mq_ops` 回调(除 `queue_rq` 外都可选):

| 回调 | 调用点 | 说明 |
|---|---|---|
| `queue_rq(hctx, {rq, last})` | `blk_mq_dispatch_rq_list`/`__blk_mq_issue_directly` | 下发单个请求;`last` 表示这是本轮最后一个,驱动据此决定是否"敲门" |
| `queue_rqs(rq_list)` | `blk_mq_dispatch_queue_requests` | plug 刷出时批量下发 |
| `commit_rqs(hctx)` | `blk_mq_commit_rqs` | 批量下发被中途打断时通知驱动"没有了,请敲门" |
| `get_budget`/`put_budget`/`set_rq_budget_token`/`get_rq_budget_token` | `blk_mq_prep_dispatch_rq` 等 | SCSI 的"命令预算",必须成对出现 |
| `timeout(rq)` | `blk_mq_rq_timed_out` | 返回 `BLK_EH_DONE` 或 `BLK_EH_RESET_TIMER` |
| `poll(hctx, iob)` | `blk_hctx_poll` | 轮询完成 |
| `complete(rq)` | `blk_mq_complete_request`/`blk_complete_reqs` | 驱动注册的完成函数(通常 `blk_mq_end_request`) |
| `init_hctx`/`exit_hctx`/`init_request`/`exit_request`/`cleanup_rq` | 队列建立/销毁 | 驱动私有结构初始化与清理 |
| `map_queues(set)` | `blk_mq_update_queue_map` | 驱动自定义 CPU→hctx 映射,默认 `blk_mq_map_queues` |

### 2.7 `struct request`(`include/linux/blk-mq.h:105`)

| 字段 | 含义 |
|---|---|
| `q` / `mq_ctx` / `mq_hctx` | 所属队列、提交侧软件队列、目标硬件队列 |
| `cmd_flags`(`blk_opf_t`)/ `rq_flags`(`RQF_*`,`include/linux/blk-mq.h:34`) | 操作+公共标志;内部标志:`RQF_STARTED`、`RQF_SCHED_TAGS`(用的是 sched tag)、`RQF_USE_SCHED`(进调度器)、`RQF_FLUSH_SEQ`、`RQF_IO_STAT`/`RQF_STATS`、`RQF_PM`、`RQF_HASHED`、`RQF_SPECIAL_PAYLOAD`、`RQF_ZONE_WRITE_PLUGGING`、`RQF_TIMED_OUT`、`RQF_RESV`、`RQF_DONTPREP`、`RQF_MIXED_MERGE`、`RQF_QUIET` |
| `tag` / `internal_tag` | 驱动 tag 与调度器 tag,未持有为 `BLK_MQ_NO_TAG`(`-1U`) |
| `__data_len` / `__sector` / `bio` / `biotail` | 剩余字节、扇区游标、bio 链 |
| `queuelist` \| `rq_next`(union) | 双向链表(ctx/elevator/dispatch)与单链表(plug 的 `rq_list`)互斥使用 |
| `state`(`MQ_RQ_IDLE/IN_FLIGHT/COMPLETE`)/ `ref` / `deadline` / `timeout` | 状态机、引用计数、超时截止、超时时长 |
| `hash` \| `ipi_list`(union)/ `rb_node` \| `special_vec`(union) | 调度器合并哈希 vs 完成时的 llist 节点;调度器红黑树 vs 特殊载荷 |
| `elv.{icq,priv[2]}` / `flush.{seq,saved_end_io}` / `fifo_time` / `end_io`+`end_io_data` | 调度器私有、flush 序列、排序键、完成回调(passthrough 请求用) |
| `nr_phys_segments` / `nr_integrity_segments` / `phys_gap_bit`;`alloc_time_ns`(`BLK_RQ_ALLOC_TIME`)/ `start_time_ns` / `io_start_time_ns` / `stats_sectors` / `part` | 分段数与物理地址间隙位(供 DMA 合并判断);统计时间戳与分区 |

### 2.8 `struct blk_plug`(`include/linux/blk_plug.h:27`)与 `struct blk_mq_alloc_data`(`block/blk-mq.h:160`)

```c
struct blk_plug {
	struct rq_list mq_list; /* blk-mq requests */
	struct rq_list cached_rqs;	/* 预分配的请求,可批量分配 tag */
	u64 cur_ktime;
	unsigned short nr_ios;	/* 调用者预告的本批 I/O 数 */
	unsigned short rq_count;
	bool multiple_queues;
	bool has_elevator;
	struct list_head cb_list; /* md requires an unplug callback */
};
```

`mq_list` 是任务私有的待下发请求;`cached_rqs` 是 plug 生命周期内缓存的已分配请求(每个都持有一个 `q_usage_counter` 引用);`nr_ios` 是调用者通过 `blk_start_plug_nr_ios` 预告的"本批 I/O 数",首个请求一次性分配 `nr_tags` 个 tag/request 填入 `cached_rqs`(io_uring 使用);`multiple_queues`/`has_elevator` 在添加时惰性置位,决定刷出时走哪条路径;`cb_list` 给 md/dm 注册 unplug 回调。`blk_mq_alloc_data` 是分配请求的参数包:`q`/`flags`(`BLK_MQ_REQ_NOWAIT|RESERVED|PM`)/`shallow_depth`/`cmd_flags`/`rq_flags`/`nr_tags`/`cached_rqs` 为输入,`ctx`/`hctx` 在分配过程中被反复重算(等待 tag 的任务可能被迁移)。

### 2.9 CPU → hctx 映射:`blk_mq_map_queue_type`(`block/blk-mq.h:83`)

`blk_mq_map_queue_type(q, type, cpu)` 就是 `queue_hctx(q, q->tag_set->map[type].mq_map[cpu])`(`queue_hctx` 在 RCU 读锁下查 `q->queue_hw_ctx[]`)。`blk_mq_get_hctx_type(opf)`(`block/blk-mq.h:90`)按请求属性选类型:`REQ_POLLED` → `HCTX_TYPE_POLL`,`REQ_OP_READ` → `HCTX_TYPE_READ`,其余 `HCTX_TYPE_DEFAULT`;`blk_mq_map_queue(opf, ctx)`(`block/blk-mq.h:108`)即 `ctx->hctxs[type]`。映射表由 `block/blk-mq-cpumap.c:59(blk_mq_map_queues)` 用 `group_cpus_evenly()` 把 CPU 均匀分组生成(驱动可通过 `map_queues` 覆盖,NVMe 用 `block/blk-mq-cpumap.c:108(blk_mq_map_hw_queues)` 按中断亲和性映射),`blk_mq_map_swqueue` 再把它物化到 `ctx->hctxs[]`、`hctx->cpumask`、`hctx->ctxs[]`。

## 3. 核心流程

### 3.1 请求的一生

```mermaid
flowchart TD
    B([bio: submit_bio_noacct]) --> S["blk_mq_submit_bio (3115)"]
    S -->|"plug 缓存请求复用 / __blk_mq_alloc_requests"| R["struct request"]
    R -->|"有 current->plug"| P["blk_add_rq_to_plug (1397)"]
    R -->|"RQF_USE_SCHED 或 dispatch_busy"| I["blk_mq_insert_request (2616)<br/>→ dispatch / elevator / ctx->rq_lists"]
    R -->|"否则"| D1["blk_mq_try_issue_directly (2761)"]
    P -->|"blk_finish_plug / schedule()"| F["blk_mq_flush_plug_list (2962)"]
    F -->|"无 elevator 且非 from_schedule"| D2["blk_mq_dispatch_queue_requests (2883)<br/>queue_rqs 批量 / blk_mq_issue_direct"]
    F -->|"有 elevator 或 from_schedule"| L["blk_mq_dispatch_list (2904)"]
    L -->|"passthrough"| H["hctx->dispatch"]
    L -->|"有 elevator"| E["elevator->insert_requests"]
    L -->|"none"| C["ctx->rq_lists[type]"]
    D1 -->|"BLK_STS_RESOURCE / DEV_RESOURCE"| H
    H & E & C --> RUN["blk_mq_run_hw_queue (2345)<br/>→ blk_mq_sched_dispatch_requests"]
    RUN & D2 --> DL["→ q->mq_ops->queue_rq<br/>(blk_mq_dispatch_rq_list (2109) / blk_mq_issue_direct (2808))"]
    DL --> DRV([驱动 / 硬件])
    DRV --> CMP["blk_mq_complete_request (1342)"]
    CMP --> END["blk_mq_end_request (1165) / _batch (1186)"]
    END --> FREE["blk_mq_free_request (840) → 归还 tag"]
```

三条"入口"汇于同一处:plug 刷出、直接下发、运行队列,最终都经过 `blk_mq_dispatch_rq_list` 或等价的 `block/blk-mq.c:2793(blk_mq_request_issue_directly)` 调用 `->queue_rq`。驱动返回"忙"类状态时,请求落到 `hctx->dispatch`,下次运行队列**优先**处理它。

### 3.2 队列与 tag set 的建立

```mermaid
sequenceDiagram
    participant DRV as 驱动 probe
    participant TS as blk_mq_alloc_tag_set (4895)
    participant SM as blk_mq_alloc_set_map_and_rqs (4781)
    participant Q as blk_mq_alloc_queue (4445) / __blk_mq_alloc_disk (4498)
    participant IA as blk_mq_init_allocated_queue (4659)
    participant MS as blk_mq_map_swqueue (4186)
    DRV->>TS: 填好 ops/nr_hw_queues/queue_depth/cmd_size/flags
    TS->>TS: 校验 queue_rq 存在、depth ≤ BLK_MQ_MAX_DEPTH(10240)、reserved+1 ≤ depth<br/>kdump 时 depth=min(64,·);单 map 时 nr_hw_queues ≤ nr_cpu_ids
    TS->>TS: 分配 tags[]、map[i].mq_map[nr_cpu_ids];BLOCKING 时初始化 srcu<br/>blk_mq_update_queue_map (4811):ops->map_queues 或 blk_mq_map_queues
    TS->>SM: 为每个 hctx 分配 blk_mq_init_tags + static_rqs(深度不够时折半重试)
    DRV->>Q: blk_alloc_queue (blk-core.c:436) 初始化 q_usage_counter 等
    Q->>IA: q->mq_ops = set->ops, q->tag_set = set
    IA->>IA: blk_mq_alloc_ctxs (4389):per-CPU blk_mq_ctx + mq_kobj
    IA->>IA: 持 tag_list_lock:blk_mq_realloc_hw_ctxs (4647)<br/>每个 hctx:blk_mq_alloc_hctx (4042) → blk_mq_init_hctx (4006) → ops->init_hctx<br/>INIT_WORK(timeout_work/requeue_work);nr_requests=queue_depth
    IA->>IA: blk_mq_init_cpu_queues (4102):每个 ctx 的 lock/rq_lists/queue
    IA->>MS: 建立 ctx->hctxs / hctx->cpumask / hctx->ctxs / ctx_map
    IA->>IA: blk_mq_add_queue_tag_set (4356):加入 tag_list,多队列共用时置 BLK_MQ_F_TAG_QUEUE_SHARED<br/>之后 elevator_set_default 为单队列设备挂 mq-deadline
```

要点:

1. `blk_mq_alloc_tag_set` 不校验 `cmd_size`,它在 `blk_mq_alloc_rqs` 里体现:`rq_size = round_up(sizeof(struct request) + set->cmd_size, cache_line_size())`,按最大 4 阶页分配,每个请求调用 `ops->init_request`。`BLK_MQ_F_TAG_HCTX_SHARED` 时只分配一份 `set->shared_tags`,所有 `set->tags[i]` 指向它(`block/blk-mq.c:4152(__blk_mq_alloc_map_and_rqs)`)。
2. `blk_mq_init_hctx` 还为每个 hctx 分配 flush 请求(`fq->flush_rq`)并调用 `init_request`;`block/blk-mq.c:4042(blk_mq_alloc_hctx)` 初始化 `run_work`、`dispatch_wait`(唤醒函数 `block/blk-mq.c:1885(blk_mq_dispatch_wake)`)、`ctx_map`(大小 `nr_cpu_ids`,`map_swqueue` 后缩到 `nr_ctx`)。
3. `blk_mq_map_swqueue` 对每个可能的 CPU、每类 map 查 `mq_map[cpu]`;若该 hctx 的 tags 尚未分配(例如 CPU 拓扑变化后重映射)则现场分配,失败则回退到 hctx 0。没有任何 ctx 映射的 hctx(除 0)会被释放 tags 并 `hctx->tags = NULL`,`blk_mq_hw_queue_mapped`(`block/blk-mq.h:259`)据此判断 hctx 是否可用。
4. 单队列便捷入口:`block/blk-mq.c:4998(blk_mq_alloc_sq_tag_set)` 设置 `nr_hw_queues = nr_maps = 1`;`block/blk-mq.c:4520(blk_mq_alloc_disk_for_queue)` 为已存在的队列再分配一个 gendisk。
5. 销毁:`block/blk-mq.c:4481(blk_mq_destroy_queue)` 置 `QUEUE_FLAG_DYING`、`block/blk-core.c:326(blk_queue_start_drain)`(触发冻结)、等待冻结完成、`blk_sync_queue`、`block/blk-mq.c:5342(blk_mq_cancel_work_sync)`,再 `block/blk-mq.c:4728(blk_mq_exit_queue)`:逐 hctx `block/blk-mq.c:3965(blk_mq_exit_hctx)` 调用 `exit_request`/`exit_hctx`,把 hctx 挂到 `unused_hctx_list`;最后 `block/blk-mq.c:5013(blk_mq_free_tag_set)` 释放 tags 与 `mq_map`。

### 3.3 提交路径 `blk_mq_submit_bio` 的决策链

```mermaid
flowchart TD
    A(["blk_mq_submit_bio (3115)"]) --> B{"plug 有同队列同类型 cached request? (3073)"}
    B -- 是 --> R1["复用:cmd_flags=opf, blk_mq_rq_late_init"]
    B -- 否 --> E1["bio_queue_enter (blk.h:90) → bio_unaligned / REQ_POLLED 检查<br/>→ __bio_split_to_limits (blk.h:443) → integrity_prep / bio_issue_init (408)"]
    E1 --> C4{"blk_mq_attempt_bio_merge (3027)<br/>plug 合并 / 调度器合并?"}
    C4 -- 合并成功 --> X1(["blk_queue_exit"])
    C4 -- 否 --> C5{"需要 zone write plugging?<br/>blk_zone_plug_bio (blk-zoned.c:1589)"}
    C5 -- 已缓存 --> X1
    C5 -- 否 --> R2["blk_mq_get_new_requests (3039)<br/>rq_qos_throttle → __blk_mq_alloc_requests"]
    R1 --> T["rq_qos_track → blk_mq_bio_to_request (2678)<br/>→ blk_crypto_rq_get_keyslot (blk-crypto.c:223)"]
    R2 --> T
    T --> T3{"flush 操作且 blk_insert_flush (blk-flush.c:390) 接管?"}
    T3 -- 是 --> X2(["return"])
    T3 -- 否 --> P1{"current->plug 存在?"}
    P1 -- 是 --> P2(["blk_add_rq_to_plug (1397)"])
    P1 -- 否 --> P3{"RQF_USE_SCHED 或 dispatch_busy 且 (单队列 或 !is_sync)?"}
    P3 -- 是 --> P4["blk_mq_insert_request (2616) + run_hw_queue(async)"]
    P3 -- 否 --> P5(["blk_mq_try_issue_directly (2761)"])
```

几个细节:zone write plugging 释放的 bio 已经做过准备工作并持有队列引用,直接跳到 `new_request`;`queue_exit` 处若手里有未用的 cached request,把它放回 `plug->cached_rqs` 而不是释放;`RQF_USE_SCHED` 的请求永远不直接下发,因为它还要经调度器排序。

### 3.4 plug:攒批、刷出与下发

```mermaid
flowchart TD
    SP(["blk_start_plug (blk-core.c:1218) / blk_start_plug_nr_ios (1169)"]) --> Q{"blk_add_rq_to_plug (1397):rq_count ≥ blk_plug_max_rq_count (1390)<br/>(32 或多队列 64)或末尾请求 ≥ BLK_PLUG_FLUSH_SIZE(128K)?"}
    Q -- 是 --> FL["blk_mq_flush_plug_list (from_schedule=false)"]
    Q -- 否 --> KEEP(["留在 plug->mq_list"])
    KEEP -.->|"blk_finish_plug (1294) / schedule() → __blk_flush_plug (1266)<br/>先 flush_plug_callbacks (1224),之后释放 cached_rqs"| FL
    FL -->|"!has_elevator && !from_schedule<br/>&& multiple_queues"| MQ["blk_mq_dispatch_multiple_queue_requests (2949)<br/>按队列切分 → 逐队列走下面的批量/直接路径"]
    FL -->|"!has_elevator && !from_schedule"| DQ["blk_mq_dispatch_queue_requests (2883)<br/>有 queue_rqs → 一次下发整表<br/>剩余 → blk_mq_issue_direct (2808)"]
    FL -->|"has_elevator 或 from_schedule"| DL["blk_mq_dispatch_list (2904)<br/>按 (hctx, ctx, passthrough) 分组"]
    MQ & DQ -->|"剩余请求"| DL
    DL -->|"passthrough"| HD(["hctx->dispatch + run_hw_queue"])
    DL -->|"有 elevator"| EL(["elevator->insert_requests + run_hw_queue"])
    DL -->|"none"| IR["blk_mq_insert_requests (2579)<br/>不忙 → blk_mq_try_issue_list_directly (2994)<br/>忙 → ctx->rq_lists + 标记 ctx_map + run_hw_queue"]
```

### 3.5 下发到驱动:`blk_mq_dispatch_rq_list` 与运行队列

```mermaid
flowchart TD
    R(["blk_mq_run_hw_queue (2345)"]) --> N{"blk_mq_hw_queue_need_run (2318)<br/>!quiesced 且 (dispatch 非空 / ctx_map 有位 / 调度器有活)"}
    N -- 否 --> DONE(["return"])
    N -- 是 --> M{"async 或当前 CPU ∉ hctx->cpumask?"}
    M --|"是:blk_mq_delay_run_hw_queue (2309) → run_work_fn (2550)"| S
    M -- 否 --> S["blk_mq_sched_dispatch_requests (blk-mq-sched.c:317)<br/>在 rcu/srcu 读锁下"]
    S --> S1{"hctx->dispatch 非空?"}
    S1 -- 是 --> S1a["取出并标记 SCHED_RESTART<br/>blk_mq_dispatch_rq_list(get_budget=true);没发完则 return 0"]
    S1 -- 否 / 发完 --> S2{"有 elevator?"}
    S2 -- 是 --> SCH["blk_mq_do_dispatch_sched (blk-mq-sched.c:176)<br/>调度器 dispatch_request → 逐个 queue_rq"]
    S2 -- 否 --> S3{"dispatch_busy?"}
    S3 -- 是 --> CTX1["blk_mq_do_dispatch_ctx (blk-mq-sched.c:213)<br/>blk_mq_dequeue_from_ctx 逐个取 + queue_rq"]
    S3 -- 否 --> CTX2["blk_mq_flush_busy_ctxs (1810)<br/>整批 → blk_mq_dispatch_rq_list"]
    SCH & CTX1 & CTX2 --> DL
    DL["blk_mq_dispatch_rq_list (2109)"] --> P["blk_mq_prep_dispatch_rq (2038)<br/>get_budget → get_driver_tag(1860) / mark_tag_wait(1912)"]
    P --> QR["q->mq_ops->queue_rq(hctx, rq, last)"]
    QR -- BLK_STS_OK --> MORE{"还有请求?"}
    MORE -- 是 --> P
    QR -- RESOURCE / DEV_RESOURCE --> BACK["放回 list → 剩余全部 splice 到 hctx->dispatch"]
    P -- NO_TAG / NO_BUDGET --> BACK
    MORE -- 否 --> OK(["commit_rqs;dispatch_busy ← EWMA(false);return true"])
    BACK --> RS{"needs_restart 或 (no_tag 且无等待者)?"}
    RS -- 是 --> FIN(["blk_mq_run_hw_queue(async);dispatch_busy ← EWMA(true);return false"])
    RS -- 否且 needs_resource --> DEL(["blk_mq_delay_run_hw_queue(3ms);dispatch_busy ← EWMA(true);return false"])
```

`blk_mq_dispatch_rq_list` 返回"是否还有可能继续干活":全部发完返回 `true`,让调度器继续取;发不完返回 `false` 并已安排重跑。`BLK_MQ_S_SCHED_RESTART` 的配对内存屏障(`block/blk-mq-sched.c:22(blk_mq_sched_mark_restart_hctx)`/`block/blk-mq-sched.c:31(__blk_mq_sched_restart)`)保证"把请求放回 dispatch"与"检查 RESTART 位"不会互相漏看。

### 3.6 tag 分配:快路径与等待

```mermaid
flowchart TD
    A(["blk_mq_get_tag (blk-mq-tag.c:145)"]) --> B["按 BLK_MQ_REQ_RESERVED 选 bt(breserved_tags / bitmap_tags)"]
    B --> F["__blk_mq_get_tag (117)<br/>hctx_may_queue 公平检查 → __sbitmap_queue_get / get_shallow"]
    F -- 拿到 --> INA{"hctx 处于 BLK_MQ_S_INACTIVE?"}
    INA -- 是 --> RET(["归还并返回 NO_TAG,调用方 retry"])
    INA -- 否 --> OK(["返回 tag+offset"])
    F --|"没有;NOWAIT 则直接返回 NO_TAG"| LOOP["bt_wait_ptr 选等待队列;blk_mq_run_hw_queue(false)<br/>sbitmap_prepare_to_wait → 再试 → io_schedule"]
    LOOP -- 被唤醒 --> RE["sbitmap_finish_wait;重算 ctx/hctx 与 bt<br/>换了 bt 则对旧 bt 补一次 wake_up"]
    RE --> F
```

快路径只做一次位图测试设置;慢路径在 `sbitmap_queue` 的 8 个等待队列上轮转(`hctx->wait_index`),释放方按 `wake_batch` 批量唤醒(`block/blk-mq-tag.c:31(blk_mq_update_wake_batch)` 在共享 tag 用户数变化时重算),大量等待者不会同时争抢同一个 `wait_queue_head` 的锁。批量分配 `block/blk-mq-tag.c:130(blk_mq_get_tags)` 用 `__sbitmap_queue_get_batch` 一次拿到一个位掩码,plug 缓存请求走这条路(`block/blk-mq.c:461(__blk_mq_alloc_requests_batch)`)。共享 tag 有两种粒度:`BLK_MQ_F_TAG_HCTX_SHARED`(一个队列内所有 hctx 共用一份 `tags`,计数在 `q->nr_active_requests_shared_tags`,`QUEUE_FLAG_HCTX_ACTIVE` 表示活跃)与 `BLK_MQ_F_TAG_QUEUE_SHARED`(多个 request_queue 共用一个 tag set,如 dm-mq/SCSI,每个 hctx 一个 `tags`,计数在 `hctx->nr_active`,`BLK_MQ_S_TAG_ACTIVE` 表示活跃)。`block/blk-mq-tag.c:49(__blk_mq_tag_busy)`/`block/blk-mq-tag.c:92(__blk_mq_tag_idle)` 维护 `tags->active_queues`,`hctx_may_queue`(`block/blk-mq.h:405`)据此把每个用户的可配额限制在 `max(depth/users, 4)`。

### 3.7 冻结与静默

```mermaid
flowchart LR
    subgraph enter["blk_queue_enter (blk-core.c:347) / bio_queue_enter (blk.h:90)"]
        T["blk_try_enter_queue (blk.h:66):<br/>percpu_ref_tryget_live_rcu(q_usage_counter)"] -- 失败 --> W["wait_event(mq_freeze_wq,<br/>!mq_freeze_depth || dying)"]
    end
    subgraph freeze["blk_mq_freeze_queue (blk-mq.h:956)"]
        F1["blk_freeze_queue_start (182) → __blk_freeze_queue_start (163)<br/>++depth==1: percpu_ref_kill + run_hw_queues"] --> F2["blk_mq_freeze_queue_wait (189)<br/>等 q_usage_counter 归零"]
    end
    subgraph unfreeze["blk_mq_unfreeze_queue (blk-mq.h:964)"]
        U1["__blk_mq_unfreeze_queue (211)<br/>--depth==0: percpu_ref_resurrect + wake_up_all"]
    end
```

上图中冻结侧阻塞新进入、解冻侧放行。冻结(freeze)保证"返回后没有任何新的 `queue_rq`、`->complete`、提交在途",调度器切换、`nr_hw_queues`/`nr_requests` 更新、销毁都依赖它。`percpu_ref_kill` 之后 `tryget` 失败,但已经持有引用的路径可以继续 `put` 到零;`blk_mq_unfreeze_queue` 用 `percpu_ref_resurrect` 让同一个 percpu_ref 重新可用。静默(quiesce,`block/blk-mq.c:299(blk_mq_quiesce_queue)`)要弱得多:只保证"不再有新的 dispatch"——`QUEUE_FLAG_QUIESCED` 置位后 `blk_mq_hw_queue_need_run`/`blk_mq_sched_dispatch_requests`/`blk_mq_try_issue_directly`/`blk_mq_dispatch_queue_requests` 都会在 RCU/SRCU 读锁内检查并放弃,`block/blk-mq.c:273(blk_mq_wait_quiesce_done)` 用 `synchronize_rcu`/`synchronize_srcu` 等在途 dispatch 退出;提交仍可继续(进 ctx/elevator),完成回调仍会执行。`block/blk-mq.c:335(blk_mq_quiesce_tagset)` 对 tag set 上所有队列静默,带 `BLK_FEAT_SKIP_TAGSET_QUIESCE` 的队列跳过。

### 3.8 超时、requeue、CPU 热插拔与在线更新

- **超时**:`blk_mq_start_request` → `block/blk-timeout.c:128(blk_add_timer)` 设置 `rq->deadline`,并把队列级 `q->timeout` 定时器前滚到最早的 deadline(按秒取整以减少定时器修改)。到期后 `block/blk-core.c:425(blk_rq_timed_out_timer)` 调度 `q->timeout_work` = `block/blk-mq.c:1728(blk_mq_timeout_work)`:先用 `blk_mq_queue_tag_busy_iter` + `block/blk-mq.c:1698(blk_mq_check_expired)` 判断有没有过期请求,有则 `blk_mq_wait_quiesce_done` 后用 `block/blk-mq.c:1716(blk_mq_handle_expired)` 逐个调用 `block/blk-mq.c:1647(blk_mq_rq_timed_out)` → `mq_ops->timeout`;返回 `BLK_EH_DONE` 由驱动自行完成,`BLK_EH_RESET_TIMER` 重新 `blk_add_timer`。没有过期请求则把定时器设到最近的 deadline,一个都没有时把所有 hctx 的 tag 标为 idle。驱动可调 `block/blk-timeout.c:79(blk_abort_request)` 把 deadline 设为现在并立刻调度扫描;`CONFIG_FAIL_IO_TIMEOUT` 下 `/sys/block/<dev>/timeout` 配合 `blk_should_fake_timeout` 注入假超时。
- **requeue**:`block/blk-mq.c:1539(blk_mq_requeue_request)` → `block/blk-mq.c:1524(__blk_mq_requeue_request)` 归还驱动 tag、状态改回 IDLE;`blk_mq_sched_requeue_request` 通知调度器;挂到 `q->requeue_list`,`block/blk-mq.c:1595(blk_mq_kick_requeue_list)` 调度 `block/blk-mq.c:1558(blk_mq_requeue_work)`:`RQF_DONTPREP`(驱动已 prepare 过)的请求直接进 `hctx->dispatch`,否则插到调度器/ctx 头部;`q->flush_list` 上的 flush 请求也被重新插入;最后运行所有 hctx。
- **CPU 热插拔**:`block/blk-mq.c:3742(blk_mq_hctx_notify_offline)` 在某个 hctx 映射的最后一个 CPU 要下线时置 `BLK_MQ_S_INACTIVE` 并等待该 hctx 的在途请求清零(`block/blk-mq.c:3700(blk_mq_hctx_has_requests)`);`blk_mq_get_tag` 在分配成功后检查该位,置位则放弃;`block/blk-mq.c:3818(blk_mq_hctx_notify_dead)` 把即将消失的 ctx 上的 `rq_lists` 整体搬到 `hctx->dispatch` 并运行队列;`block/blk-mq.c:3803(blk_mq_hctx_notify_online)` 在又有 CPU 映射回来时清除 `INACTIVE`。
- **在线更新**:`block/blk-mq.c:5267(blk_mq_update_nr_hw_queues)` 持 `update_nr_hwq_lock` 写锁与 `tag_list_lock`,进入 `block/blk-mq.c:5163(__blk_mq_update_nr_hw_queues)`(见 §4.12)。`block/blk-mq.c:5041(blk_mq_update_nr_requests)` 只 quiesce 队列,缩放 `sbitmap_queue` 或替换 `sched_tags`。

## 4. 关键代码走读

### 4.1 `blk_mq_submit_bio`(`block/blk-mq.c:3115`):去向决策

```c
	/* 前半段(cached request 复用、bio_queue_enter、bio_unaligned、
	 * __bio_split_to_limits、bio_integrity_prep、blk_mq_attempt_bio_merge)省略 */
	blk_mq_bio_to_request(rq, bio, nr_segs);
	/* zone write plug / blk_crypto_rq_get_keyslot / blk_insert_flush 省略 */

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

解释:plug 缓存请求(`block/blk-mq.c:3073(blk_mq_get_cached_request)`,要求同队列且 hctx 类型相同,READ 类可用 DEFAULT 类的缓存)**已经持有一个 `q_usage_counter` 引用**,复用时不再 `bio_queue_enter`;否则要先进入队列。对齐检查和轮询能力检查必须在持有引用的前提下做,因为设备重配置可能改变逻辑块大小或轮询队列数。`__bio_split_to_limits` 之后 bio 可能已被拆分/替换,`nr_segs` 是预先算好的分段数。合并尝试先查当前任务的 plug(`block/blk-merge.c:1082(blk_attempt_plug_merge)`),再查调度器(`block/blk-mq-sched.c:335(blk_mq_sched_bio_merge)`);合并成功或 flush 接管后 `blk_queue_exit` 归还引用。分配请求前 `rq_qos_throttle`(可在 wbt/blk-throttle 里睡眠),分配失败 `rq_qos_cleanup`;`rq_qos_track` 把 bio 与 request 关联,`block/blk-mq.c:2678(blk_mq_bio_to_request)` 挂上 bio、设置 `__sector/__data_len/nr_phys_segments`、准备内联加密并 `blk_account_io_start`。有 plug 就进 plug(提交上下文不碰任何队列锁)。没有 plug 时:走调度器的请求,或者"队列忙且(单队列或异步)"的请求,**异步**运行队列,避免在提交者上下文里同步下发太多;其余请求在 `blk_mq_run_dispatch_ops` 的 RCU/SRCU 读锁内直接下发。

### 4.2 `__blk_mq_alloc_requests`(`block/blk-mq.c:561`)

```c
retry:
	data->ctx = blk_mq_get_ctx(q);
	data->hctx = blk_mq_map_queue(data->cmd_flags, data->ctx);

	blk_mq_limit_depth(data);

	/* Try batched alloc if we want more than 1 tag. */
	if (data->nr_tags > 1) {
		rq = __blk_mq_alloc_requests_batch(data);
		if (rq) {
			blk_mq_rq_late_init(rq, alloc_time_ns);
			return rq;
		}
		data->nr_tags = 1;
	}

	tag = blk_mq_get_tag(data);
	if (tag == BLK_MQ_NO_TAG) {
		if (data->flags & BLK_MQ_REQ_NOWAIT)
			return NULL;
		msleep(3);
		goto retry;
	}

	if (!(data->rq_flags & RQF_SCHED_TAGS))
		blk_mq_inc_active_requests(data->hctx);
	rq = blk_mq_rq_ctx_init(data, blk_mq_tags_from_data(data), tag);
	blk_mq_rq_late_init(rq, alloc_time_ns);
	return rq;
```

解释:每次重试都用当前 CPU 重算 ctx/hctx(`blk_mq_get_ctx` 用 `raw_smp_processor_id`,不关心抢占,因为 ctx 是持久的)。`block/blk-mq.c:504(blk_mq_limit_depth)` 的关键决策:**有调度器时所有请求都从 `sched_tags` 分配**(置 `RQF_SCHED_TAGS`,这样调度器能保证它持有的请求都有"名额"),其中 flush/passthrough(`blk_op_bypass_sched`,`block/blk-mq.c:498`)不受调度器 `limit_depth`(mq-deadline 用它限制异步写深度,即 `shallow_depth`)约束;无调度器时只调 `blk_mq_tag_busy`(仅共享 tag 时有动作)。`blk_mq_get_tag` 返回 `NO_TAG` 且不是 NOWAIT 的唯一原因是 hctx `INACTIVE`(CPU 下线),睡眠 3ms 让实时任务被迁移走再重试。`block/blk-mq.c:417(blk_mq_rq_ctx_init)` 从 `tags->static_rqs[tag]` 取出常驻 request,重置 `q/mq_ctx/mq_hctx/cmd_flags/rq_flags/tag/internal_tag/part/end_io` 等,引用计数置 1;`blk_mq_rq_late_init`(`block/blk-mq.c:542`)再决定是否置 `RQF_USE_SCHED`(调度器 tag、非保留、非旁路操作)并调用调度器 `prepare_request`。

### 4.3 plug:`blk_add_rq_to_plug`(`block/blk-mq.c:1397`)

```c
static void blk_add_rq_to_plug(struct blk_plug *plug, struct request *rq)
{
	struct request *last = rq_list_peek(&plug->mq_list);

	if (!plug->rq_count) {
		trace_block_plug(rq->q);
	} else if (plug->rq_count >= blk_plug_max_rq_count(plug) ||
		   (!blk_queue_nomerges(rq->q) &&
		    blk_rq_bytes(last) >= BLK_PLUG_FLUSH_SIZE)) {
		blk_mq_flush_plug_list(plug, false);
		blk_plug_invalidate_ts();
		last = NULL;
		trace_block_plug(rq->q);
	}

	if (!plug->multiple_queues && last && last->q != rq->q)
		plug->multiple_queues = true;
	/*
	 * Any request allocated from sched tags can't be issued to
	 * ->queue_rqs() directly
	 */
	if (!plug->has_elevator && (rq->rq_flags & RQF_SCHED_TAGS))
		plug->has_elevator = true;
	rq_list_add_tail(&plug->mq_list, rq);
	plug->rq_count++;
}
```

解释:刷出阈值有三个——请求数达到 `block/blk-mq.c:1390(blk_plug_max_rq_count)`(`BLK_MAX_REQUEST_COUNT`=32,多队列时翻倍到 64,让 md/raid 有更多合并机会,`block/blk.h:365`)、队列允许合并且**最后一个请求**已 ≥ `BLK_PLUG_FLUSH_SIZE`(128KB,`block/blk.h:366`)。`block/blk-mq.c:2962(blk_mq_flush_plug_list)` 一进来就把 `rq_count` 清零,因为驱动 `queue_rq` 里可能 `schedule()`,递归再进来时不能看到"还有请求"。刷出路径选择:只有"plug 里没有调度器请求(`has_elevator` 为假)**且**不是从 `schedule()` 进来"时才允许批量直接下发(`queue_rqs` 或逐个 `block/blk-mq.c:2808(blk_mq_issue_direct)`),多队列(plug 里混有多个队列的请求)时先按队列切开(`block/blk-mq.c:2854(blk_mq_extract_queue_requests)`),每个队列内部再按 hctx 分组;其他情况一律走 `blk_mq_dispatch_list` 的"插入 + 运行队列"。

### 4.4 `blk_mq_dispatch_list`(`block/blk-mq.c:2904`)→ `blk_mq_insert_requests`(`block/blk-mq.c:2579`)

```c
	/* Try to issue requests directly if the hw queue isn't busy to save an
	 * extra enqueue & dequeue to the sw queue. */
	if (!hctx->dispatch_busy && !run_queue_async) {
		blk_mq_run_dispatch_ops(hctx->queue,
			blk_mq_try_issue_list_directly(hctx, list));
		if (list_empty(list))
			goto out;
	}

	list_for_each_entry(rq, list, queuelist) {
		BUG_ON(rq->mq_ctx != ctx);
		trace_block_rq_insert(rq);
		if (rq->cmd_flags & REQ_NOWAIT)
			run_queue_async = true;
	}

	spin_lock(&ctx->lock);
	list_splice_tail_init(list, &ctx->rq_lists[type]);
	blk_mq_hctx_mark_pending(hctx, ctx);
	spin_unlock(&ctx->lock);
out:
	blk_mq_run_hw_queue(hctx, run_queue_async);
```

解释:`blk_mq_dispatch_list` 每次只处理"同一个 (hctx, ctx, passthrough)"的连续段,其余请求留在 `rqs` 里由调用者循环;分组过程中对 `q_usage_counter` 额外 get/put 一次,与各请求自身的引用相互独立。随后按三类落点:passthrough → `hctx->dispatch`;有 elevator → `ops.insert_requests`;无 elevator → 下面的 `blk_mq_insert_requests`。它是"软队列 + 省一次出队"的折中:硬件队列不忙(`!dispatch_busy`)就先试直接下发(`block/blk-mq.c:2994(blk_mq_try_issue_list_directly)`),驱动拒收的再进 `ctx->rq_lists` 并置位 `ctx_map`(`block/blk-mq.c:71(blk_mq_hctx_mark_pending)`,这样 `blk_mq_hctx_has_pending` 能 O(1) 发现它);只要有一个 `REQ_NOWAIT` 请求就改为异步运行队列,因为 `NOWAIT` 提交者不能在可能睡眠的同步运行路径上被卡住。

### 4.5 `blk_mq_dispatch_rq_list`(`block/blk-mq.c:2109`)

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
	if (!list_empty(list) || ret != BLK_STS_OK)
		blk_mq_commit_rqs(hctx, queued, false);
```

解释:`block/blk-mq.c:2038(blk_mq_prep_dispatch_rq)` 先拿 budget(SCSI 的 `get_budget`,失败则归还已拿的驱动 tag 并返回 `NO_BUDGET`),再 `blk_mq_get_driver_tag`(`block/blk-mq.h:374` → `block/blk-mq.c:1860(__blk_mq_alloc_driver_tag)`,从 `hctx->tags->bitmap_tags` 用 `__sbitmap_queue_get` 拿驱动 tag;有调度器时请求此时只有 `internal_tag`),拿不到则 `block/blk-mq.c:1912(blk_mq_mark_tag_wait)`:共享 tag 把 hctx 的 `dispatch_wait` 挂到 sbitmap 等待队列上(挂上后再试一次拿 tag,防止漏唤醒),非共享 tag 只置 `SCHED_RESTART`。`bd.last` 告诉驱动是否还有后续。返回值:`BLK_STS_OK` 继续;`BLK_STS_RESOURCE`(设备资源,如 NCQ 队列满,通常伴随驱动 `blk_mq_stop_hw_queue`)/`BLK_STS_DEV_RESOURCE`(延迟后会恢复的资源)把当前请求放回 list 并把剩余请求全部送回 `hctx->dispatch`,由 `blk_mq_sched_needs_restart`(`block/blk-mq-sched.h:124`)/`needs_resource` 决定立刻异步重跑还是延迟 3ms(`BLK_MQ_RESOURCE_DELAY`)重跑;其他错误(如 `BLK_STS_IOERR`/`NOTSUPP`)直接结束请求。

### 4.6 `blk_mq_try_issue_directly`(`block/blk-mq.c:2761`)

```c
	if (blk_mq_hctx_stopped(hctx) || blk_queue_quiesced(rq->q)) {
		blk_mq_insert_request(rq, 0);
		blk_mq_run_hw_queue(hctx, false);
		return;
	}

	if ((rq->rq_flags & RQF_USE_SCHED) || !blk_mq_get_budget_and_tag(rq)) {
		blk_mq_insert_request(rq, 0);
		blk_mq_run_hw_queue(hctx, rq->cmd_flags & REQ_NOWAIT);
		return;
	}

	ret = __blk_mq_issue_directly(hctx, rq, true);
	switch (ret) {
	case BLK_STS_OK:
		break;
	case BLK_STS_RESOURCE:
	case BLK_STS_DEV_RESOURCE:
		blk_mq_request_bypass_insert(rq, 0);
		blk_mq_run_hw_queue(hctx, false);
		break;
		/* default: blk_mq_end_request(rq, ret) */
	}
```

解释:直接下发的三道门(其他错误码与 `blk_mq_dispatch_rq_list` 一样直接结束请求):队列被驱动停了或静默了 → 走插入 + 同步运行(运行函数自己会再检查 stopped);请求要走调度器或拿不到 budget/tag(`block/blk-mq.c:2736(blk_mq_get_budget_and_tag)`)→ 插入(`RQF_USE_SCHED` 的请求进调度器,否则进 ctx,`block/blk-mq.c:2616(blk_mq_insert_request)`),`REQ_NOWAIT` 请求异步运行以免其提交者在同步运行路径上睡眠;`block/blk-mq.c:2703(__blk_mq_issue_directly)` 只调一次 `queue_rq` 并按结果更新 `dispatch_busy` EWMA(`block/blk-mq.c:2006(blk_mq_update_dispatch_busy)`,`busy=1` 时 `ewma = (7*old + 16)/8`,持续忙会稳定在 16 附近);驱动拒收的请求进 `hctx->dispatch`(优先级最高的位置)。plug 刷出用的 `blk_mq_issue_direct` 在此基础上按 hctx 分组并在切换 hctx 或结束时调用 `commit_rqs`。

### 4.7 `blk_mq_run_hw_queue`(`block/blk-mq.c:2345`)

```c
	need_run = blk_mq_hw_queue_need_run(hctx);
	if (!need_run) {
		unsigned long flags;

		/* 与 blk_mq_unquiesce_queue() 同步:无锁读到 quiesced 后
		 * 在 queue_lock 下再读一次,避免漏掉重跑 */
		spin_lock_irqsave(&hctx->queue->queue_lock, flags);
		need_run = blk_mq_hw_queue_need_run(hctx);
		spin_unlock_irqrestore(&hctx->queue->queue_lock, flags);

		if (!need_run)
			return;
	}

	if (async || !cpumask_test_cpu(raw_smp_processor_id(), hctx->cpumask)) {
		blk_mq_delay_run_hw_queue(hctx, 0);
		return;
	}

	blk_mq_run_dispatch_ops(hctx->queue,
				blk_mq_sched_dispatch_requests(hctx));
```

解释:`block/blk-mq.c:2318(blk_mq_hw_queue_need_run)` 在 RCU/SRCU 读锁下检查"未静默且 `blk_mq_hctx_has_pending`"(`block/blk-mq.c:61`:dispatch 非空、`ctx_map` 有位、调度器 `has_work`);为假时在 `queue_lock` 下复查,因为 `block/blk-mq.c:315(blk_mq_unquiesce_queue)` 清标志后只运行一次队列,若这里的无锁检查恰好看到旧的 quiesced 状态就会漏掉。异步运行或当前 CPU 不属于该 hctx 的 `cpumask`(NUMA 局部性)时交给 kworker:`block/blk-mq.c:2309(blk_mq_delay_run_hw_queue)` 先看 `BLK_MQ_S_STOPPED`,再用 `block/blk-mq.c:2261(blk_mq_hctx_next_cpu)` 在 `cpumask` 内轮转选 CPU(每 8 个换一个;单队列设备直接 `WORK_CPU_UNBOUND`),工作函数 `block/blk-mq.c:2550(blk_mq_run_work_fn)` 同样调 `blk_mq_sched_dispatch_requests`。`block/blk-mq.c:2478(blk_mq_stop_hw_queue)` 取消 `run_work` 并置 `STOPPED`;`block/blk-mq.c:2523(blk_mq_start_stopped_hw_queue)` 清位 + `smp_mb__after_atomic()` 后运行,与 `blk_mq_hctx_stopped`(`block/blk-mq.h:241`)里的 `smp_mb()` 配对,保证"清 STOPPED"与"请求加入 dispatch"不会互相漏看。

### 4.8 `blk_mq_get_tag`(`block/blk-mq-tag.c:145`):慢路径

```c
	ws = bt_wait_ptr(bt, data->hctx);
	do {
		struct sbitmap_queue *bt_prev;

		/* 踢一下硬件队列,可能顺带完成请求、释放 tag */
		blk_mq_run_hw_queue(data->hctx, false);
		tag = __blk_mq_get_tag(data, bt);
		if (tag != BLK_MQ_NO_TAG)
			break;

		sbitmap_prepare_to_wait(bt, ws, &wait, TASK_UNINTERRUPTIBLE);
		tag = __blk_mq_get_tag(data, bt);		/* 登记后再试一次 */
		if (tag != BLK_MQ_NO_TAG)
			break;

		bt_prev = bt;
		io_schedule();
		sbitmap_finish_wait(bt, ws, &wait);

		/* 任务可能已被迁移:重算 ctx/hctx 与对应的 bitmap */
		data->ctx = blk_mq_get_ctx(data->q);
		data->hctx = blk_mq_map_queue(data->cmd_flags, data->ctx);
		tags = blk_mq_tags_from_data(data);
		/* ... 按是否保留重新选 bt ... */

		/* 换了 bitmap 就给旧的补一次唤醒,让别人不被饿死 */
		if (bt != bt_prev)
			sbitmap_queue_wake_up(bt_prev, 1);
		ws = bt_wait_ptr(bt, data->hctx);
	} while (1);
```

解释:睡之前先同步运行一次目标 hctx,再在 `sbitmap_prepare_to_wait` 之后最后试一次(经典"先登记再检查"模式,防止丢失唤醒);`io_schedule` 醒来后任务可能已被迁移到别的 CPU,因此重新算 ctx/hctx,等待的 bitmap 也可能换了,这时给旧的 bitmap 补一次 `sbitmap_queue_wake_up(bt_prev, 1)`,把本该属于它的唤醒让给别人。释放侧 `block/blk-mq-tag.c:241(blk_mq_put_tag)` → `sbitmap_queue_clear(&bitmap_tags, tag - nr_reserved, ctx->cpu)`;批量释放 `block/blk-mq-tag.c:254(blk_mq_put_tags)` → `sbitmap_queue_clear_batch`。

### 4.9 `blk_mq_complete_request_remote`(`block/blk-mq.c:1308`)

```c
bool blk_mq_complete_request_remote(struct request *rq)
{
	WRITE_ONCE(rq->state, MQ_RQ_COMPLETE);

	/* 只有一个 ctx 映射到该 hctx 且就在本 CPU,或轮询请求:本地完成 */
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
```

解释:完成请求第一步永远是 `state = MQ_RQ_COMPLETE`(防止超时路径误判),然后决定**在哪完成**。`block/blk-mq.c:1261(blk_mq_complete_need_ipi)`:`QUEUE_FLAG_SAME_COMP`(默认置位)且当前 CPU 既不是提交 CPU、也不与它共享缓存/同容量(`cpus_share_cache`/`cpus_equal_capacity`,`SAME_FORCE` 可跳过此放宽)且目标 CPU 在线,才值得 IPI——目的是让 `bio->bi_end_io`、页缓存/文件系统的完成工作在提交 CPU 的缓存热区执行。`block/blk-mq.c:1288(blk_mq_complete_send_ipi)` 把 request 挂到目标 CPU 的 `blk_cpu_done` llist,第一次挂入时 `smp_call_function_single_async` 目标 CPU 的 `blk_cpu_csd`,其回调 `block/blk-mq.c:1256(__blk_mq_complete_request_remote)` 只 `__raise_softirq_irqoff(BLOCK_SOFTIRQ)`;目标 CPU 在软中断里跑 `block/blk-mq.c:1245(blk_done_softirq)` → `block/blk-mq.c:1236(blk_complete_reqs)`(llist 反转恢复提交顺序)→ `mq_ops->complete(rq)`。单队列设备无 IPI 价值,直接本 CPU `raise_softirq`(`block/blk-mq.c:1297(blk_mq_raise_softirq)`);其余情况函数返回 `false`,`block/blk-mq.c:1342(blk_mq_complete_request)` 在当前 CPU 直接调 `mq_ops->complete`。

### 4.10 `blk_update_request`(`block/blk-mq.c:974`):分段完成

```c
	total_bytes = 0;
	while (req->bio) {
		struct bio *bio = req->bio;
		unsigned bio_bytes = min(bio->bi_iter.bi_size, nr_bytes);

		if (unlikely(error))
			bio->bi_status = error;

		if (bio_bytes == bio->bi_iter.bi_size) {
			req->bio = bio->bi_next;		/* 这个 bio 全部完成 */
		} else if (bio_is_zone_append(bio) && error == BLK_STS_OK) {
			/* zone append 不允许部分成功 */
			bio->bi_status = BLK_STS_IOERR;
		}

		bio_clear_flag(bio, BIO_TRACE_COMPLETION);
		bio_advance(bio, bio_bytes);

		/* Don't actually finish bio if it's part of flush sequence */
		if (!bio->bi_iter.bi_size) {
			/* zone append:blk_zone_append_update_request_bio 省略 */
			if (!is_flush)
				bio_endio(bio);
		}

		total_bytes += bio_bytes;
		nr_bytes -= bio_bytes;
		if (!nr_bytes)
			break;
	}
```

解释:驱动可以按任意字节数多次调用 `blk_mq_end_request`,每次进 `blk_update_request` 推进 `nr_bytes`:逐个 bio `bio_advance`,整块完成的 bio 从链上摘下并 `bio_endio`,部分完成的 bio 留在链头(`req->bio` 指向它,`bi_iter` 已前移);错误时把 `bi_status` 设到**每个**受影响的 bio 上,并在此之前用 `block/blk-mq.c:887(blk_print_req_error)` 打印一次(passthrough 与 `RQF_QUIET` 除外);zone append 不允许部分成功。全部完成后 `__data_len = 0` 返回 `false`;否则 `__data_len -= total_bytes`、`__sector` 前移、`RQF_MIXED_MERGE` 时用第一个 bio 的 failfast 属性、重新计算 `nr_phys_segments`,返回 `true` 表示还有剩余。

### 4.11 完成收尾:`blk_mq_end_request`(`block/blk-mq.c:1165`)与批量完成 `blk_mq_end_request_batch`(`block/blk-mq.c:1186`)

```c
	while ((rq = rq_list_pop(&iob->req_list)) != NULL) {
		blk_complete_request(rq);
		if (iob->need_ts)
			__blk_mq_end_request_acct(rq, now);

		blk_mq_finish_request(rq);
		rq_qos_done(rq->q, rq);

		/* end_io 返回 RQ_END_IO_NONE 表示回调仍持有请求 */
		if (rq->end_io && rq->end_io(rq, 0, iob) == RQ_END_IO_NONE)
			continue;

		WRITE_ONCE(rq->state, MQ_RQ_IDLE);
		if (!req_ref_put_and_test(rq))
			continue;

		blk_crypto_free_request(rq);
		blk_pm_mark_last_busy(rq);

		/* 按 hctx 每 32 个 tag 一批归还 */
		if (nr_tags == TAG_COMP_BATCH || cur_hctx != rq->mq_hctx) {
			if (cur_hctx)
				blk_mq_flush_tag_batch(cur_hctx, tags, nr_tags);
			nr_tags = 0;
			cur_hctx = rq->mq_hctx;
		}
		tags[nr_tags++] = rq->tag;
	}
```

解释:非批量路径 `blk_mq_end_request` → `blk_update_request` 全量 → `block/blk-mq.c:1148(__blk_mq_end_request)`(`block/blk-mq.c:1139(__blk_mq_end_request_acct)` 做 blk_stat/调度器 `completed_request`/`blk_account_io_done`)→ `end_io` 回调或 `block/blk-mq.c:840(blk_mq_free_request)`(`block/blk-mq.c:802(blk_mq_finish_request)` 通知 zone 写插拔与调度器 `finish_request`、清 `RQF_USE_SCHED`;状态置 IDLE;`req_ref_put_and_test` 归零)→ `block/blk-mq.c:819(__blk_mq_free_request)`:归还驱动 tag 与 sched tag、`blk_mq_sched_restart`、`blk_queue_exit` 释放提交时的队列引用。批量路径:驱动(如 NVMe)在完成路径用 `include/linux/blk-mq.h:899(blk_mq_add_to_batch)` 把"无错误、无 `end_io`、非调度器 tag"的请求攒进 `io_comp_batch`,中断/轮询返回后一次性 `blk_mq_end_request_batch`:每个请求仍要走 `block/blk-mq.c:905(blk_complete_request)`(结束 bio、释放 keyslot、`blk_account_io_completion`)、`blk_mq_finish_request`、`rq_qos_done`,只是把 tag 释放按 hctx 每 32 个一批(`block/blk-mq.c:1175(blk_mq_flush_tag_batch)`:`blk_mq_sub_active_requests` + `blk_mq_put_tags` + `percpu_ref_put_many`)。

### 4.12 `__blk_freeze_queue_start`(`block/blk-mq.c:163`)与 `__blk_mq_update_nr_hw_queues`(`block/blk-mq.c:5163`)

```c
bool __blk_freeze_queue_start(struct request_queue *q,
			      struct task_struct *owner)
{
	bool freeze;

	mutex_lock(&q->mq_freeze_lock);
	freeze = blk_freeze_set_owner(q, owner);
	if (++q->mq_freeze_depth == 1) {
		percpu_ref_kill(&q->q_usage_counter);
		mutex_unlock(&q->mq_freeze_lock);
		if (queue_is_mq(q))
			blk_mq_run_hw_queues(q, false);
	} else {
		mutex_unlock(&q->mq_freeze_lock);
	}

	return freeze;
}
```

```c
	list_for_each_entry(q, &set->tag_list, tag_set_list)
		blk_mq_freeze_queue_nomemsave(q);
	queues_frozen = true;
	if (new_tags) {
		kfree(set->tags);
		set->tags = new_tags;
	}
	set->nr_hw_queues = nr_hw_queues;

fallback:
	blk_mq_update_queue_map(set);
	list_for_each_entry(q, &set->tag_list, tag_set_list) {
		__blk_mq_realloc_hw_ctxs(set, q);

		if (q->nr_hw_queues != set->nr_hw_queues) {
			int i = prev_nr_hw_queues;

			/* pr_warn("Increasing nr_hw_queues ... fails, fallback ...") */
			for (; i < set->nr_hw_queues; i++)
				__blk_mq_free_map_and_rqs(set, i);

			set->nr_hw_queues = prev_nr_hw_queues;
			goto fallback;
		}
		blk_mq_map_swqueue(q);
	}
```

解释(冻结):第一次冻结 `percpu_ref_kill` 后同步运行一次所有 hctx——否则某个 hctx 的 `run_work` 可能正等着一个将来不会再来的唤醒,请求卡在 dispatch 里让 `q_usage_counter` 永远归不了零。`block/blk-mq.c:116(blk_freeze_set_owner)` 只在 LOCKDEP 下记录冻结者任务与当时的 disk 死亡/队列 dying 状态(`mq_freeze_disk_dead`/`mq_freeze_queue_dying`),返回值决定是否给锁排序加 `blk_freeze_acquire_lock`。`block/blk-core.c:347(blk_queue_enter)` 的循环用 `block/blk.h:66(blk_try_enter_queue)`(`percpu_ref_tryget_live_rcu` + PM 检查),失败后 `smp_rmb()` 与冻结侧的写配对,确保先看到 `PERCPU_REF_DEAD` 再读 `mq_freeze_depth`,否则等待条件可能永远不成立;bio 路径用 `block/blk-core.c:376(__bio_queue_enter)`,区别是 `REQ_NOWAIT` 时返回 `-EAGAIN` 让 `blk_mq_submit_bio` 报 `bio_wouldblock_error`,以及以 `GD_DEAD` 而非 `QUEUE_FLAG_DYING` 判死。

解释(在线更新):顺序是"先切 none(`block/blk-mq.c:5123(blk_mq_elv_switch_none)`)、再预分配 tags、再冻结、再改映射、再重建 hctx、最后 `block/blk-mq.c:5104(blk_mq_elv_switch_back)` 切回(切回时解冻)"。先切 none 是因为调度器的 `sched_tags` 与 hctx 一一对应,hctx 数量变化时必须先释放;预分配新 tags 在冻结前做,避免在所有队列都冻结、无法推进 I/O 的情况下分配大内存。`block/blk-mq.c:4577(__blk_mq_realloc_hw_ctxs)` 对每个索引先 `blk_mq_exit_hctx` 旧 hctx(进 `unused_hctx_list`),再 `block/blk-mq.c:4543(blk_mq_alloc_and_init_hctx)`——优先从 `unused_hctx_list` 找 NUMA 节点相同且已摘掉 cpuhp 实例的(`block/blk-mq.c:4537(blk_mq_hctx_is_reusable)`),新分配失败时退回旧节点重试;扩容失败则释放多出来的 tags、恢复原数量并 `goto fallback` 重新映射。

## 5. 配置与开关

| 项 | 位置 | 作用 |
|---|---|---|
| `CONFIG_BLOCK` | `block/Kconfig:5`(menuconfig) | 整个块层;关闭时 `include/linux/blk_plug.h` 的 plug 接口退化为空函数 |
| `CONFIG_BLK_RQ_ALLOC_TIME` | `block/Kconfig:39` | 编译 `rq->alloc_time_ns`;运行时由 blk-iocost 启用时置位 `QUEUE_FLAG_RQ_ALLOC_TIME`(`block/blk-iocost.c:3353(ioc_qos_write)`,cgroup v2 `io.cost.qos`),`blk_queue_rq_alloc_time`(`include/linux/blkdev.h:702`)据此决定是否记录 |
| `CONFIG_BLK_DEBUG_FS` | `block/Kconfig:173` | `/sys/kernel/debug/block/<dev>/hctx<N>/{cpu<N>/,...}`、`sched/`、`rqos/`(`block/blk-mq-debugfs.c:644(blk_mq_debugfs_register)`),细节见 [11-block-misc.md](./11-block-misc.md) |
| `CONFIG_BLK_MQ_STACKING` | `block/Kconfig:221` | 编译 `block/blk-mq.c:3245(blk_insert_cloned_request)`,供 dm-mq 把上层请求直接下发到下层设备 |
| `CONFIG_BLK_PM` | `block/Kconfig:214` | `q->dev`/`rpm_status`、`blk_pm_*`、`BLK_MQ_REQ_PM`/`RQF_PM` |
| `CONFIG_BLK_DEV_IO_TRACE` | `kernel/trace/Kconfig:731` | `trace_block_*` tracepoint 的 blktrace 支持 |
| `CONFIG_FAIL_MAKE_REQUEST` | `lib/Kconfig.debug:2076` | `should_fail_request()`(`block/blk-core.c:549`)按比例让请求失败,`fail_make_request=` 启动参数,`/sys/kernel/debug/fail_make_request` |
| `CONFIG_FAIL_IO_TIMEOUT` | `lib/Kconfig.debug:2082` | `fail_io_timeout=` 启动参数、`/sys/kernel/debug/fail_io_timeout`;`/sys/block/<dev>/timeout`(`block/blk-timeout.c:48(part_timeout_store)`)置 `QUEUE_FLAG_FAIL_IO` 后 `blk_should_fake_timeout` 生效 |
| `CONFIG_SMP` / `CONFIG_LOCKDEP` | — | 前者关闭时 `blk_mq_complete_need_ipi` 恒为假;后者启用 `mq_freeze_owner*`/`mq_freeze_disk_dead` 记录与锁排序校验 |

sysfs:`/sys/block/<dev>/mq/hctx<N>/{nr_tags,nr_reserved_tags,cpu_list}`(`block/blk-mq-sysfs.c:220(blk_mq_sysfs_register)` 挂到 `disk_to_dev(disk)->kobj` 下的 `mq/`,默认属性组 `block/blk-mq-sysfs.c:117(default_hw_ctx_attrs)`);`/sys/block/<dev>/queue/` 下的 `nr_requests`(`blk_mq_update_nr_requests`)、`io_scheduler`(切换调度器,须先冻结)、`rq_affinity`(`QUEUE_FLAG_SAME_COMP/SAME_FORCE`)、`nomerges`、`iostats`、`wbt_lat_usec`、`poll_delay` 等,见 [05-block-iosched.md](./05-block-iosched.md)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)、[11-block-misc.md](./11-block-misc.md)。debugfs 的 `error_injection` 见 `Documentation/block/error-injection.rst`。blk-mq.c 自身没有模块参数。

## 6. 与其他模块的交互

- **上游**:`submit_bio_noacct` → `__submit_bio_noacct_mq` → `__submit_bio` → `blk_mq_submit_bio`,见 [02-block-bio.md](./02-block-bio.md);拆分/合并依赖 `queue_limits`(`block/blk.h:443(__bio_split_to_limits)`、`blk_attempt_plug_merge`、`blk_mq_sched_bio_merge`),flush 状态机 `block/blk-flush.c:390(blk_insert_flush)`,见 [04-block-queue-limits.md](./04-block-queue-limits.md)。
- **调度器**:`block/blk-mq-sched.c` 是 blk-mq 与 elevator 的胶水层:`insert_requests`/`dispatch_request`/`has_work`/`limit_depth`/`prepare_request`/`finish_request`/`completed_request`/`requeue_request`,`block/blk-mq-sched.c:317(blk_mq_sched_dispatch_requests)` 把"先 dispatch 再调度器/软队列"的策略集中在一处;`RQF_USE_SCHED` 让 flush/passthrough/保留请求绕过调度器,见 [05-block-iosched.md](./05-block-iosched.md)。
- **rq_qos/wbt/cgroup**:`rq_qos_throttle`(分配前,可睡眠)、`rq_qos_track`、`rq_qos_issue`(`blk_mq_start_request`)、`rq_qos_requeue`、`rq_qos_done`;`blk_account_io_start/done/completion` 走 `part_stat_*` 与 `bdev_*_in_flight`,cgroup 侧见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)。
- **完整性/加密/zoned**:`bio_integrity_prep`、`blk_rq_count_integrity_sg`、`blk_integrity_prepare/complete`([08-block-integrity.md](./08-block-integrity.md));`blk_crypto_rq_get_keyslot`/`blk_crypto_free_request`([10-block-crypto.md](./10-block-crypto.md));`block/blk-zoned.c:1589(blk_zone_plug_bio)`/`block/blk-zoned.c:1304(blk_zone_write_plug_init_request)`/`blk_zone_finish_request`/`blk_zone_append_update_request_bio`([09-block-zoned.md](./09-block-zoned.md))。
- **同步原语**:`q_usage_counter` 是 percpu_ref 的 kill/resurrect 用法,见 [../sync/55-percpu-sync.md](../sync/55-percpu-sync.md);`smp_mb()` 配对(`blk_mq_hctx_stopped`/`blk_mq_start_stopped_hw_queue`、`blk_mq_sched_restart`/`blk_mq_dispatch_rq_list`、`blk_mq_mark_tag_wait`)见 [../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md);sbitmap 等待队列与 `blk_mq_complete_send_ipi` 的 llist/CSD 建立在 [../sync/49-wait-queue.md](../sync/49-wait-queue.md) 与 [../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md);`hctx->lock`/`ctx->lock`/`q->elevator_lock`/`mq_freeze_lock` 见 [../sync/19-lock.md](../sync/19-lock.md)。
- **工作队列、软中断与热插拔**:`kblockd`(`WQ_MEM_RECLAIM | WQ_HIGHPRI | WQ_PERCPU`)承载 `run_work`/`requeue_work`/`timeout_work`,见 [../sync/21-workqueue.md](../sync/21-workqueue.md);`BLOCK_SOFTIRQ` 与 `blk_cpu_csd` 的 IPI 见 [../interrupt/08-softirq.md](../interrupt/08-softirq.md);`CPUHP_BLK_MQ_DEAD`/`CPUHP_AP_BLK_MQ_ONLINE`/`CPUHP_BLOCK_SOFTIRQ_DEAD`(`include/linux/cpuhotplug.h:81`、`include/linux/cpuhotplug.h:199`)见 `Documentation/core-api/cpu_hotplug.rst`;`blk_pm_*` 与运行时 PM 见 [../driver/29-driver-pm.md](../driver/29-driver-pm.md)。
- **驱动**:`blk_mq_ops` 是驱动的契约;NVMe(`drivers/nvme/host/pci.c`)是 `map_queues`/`poll`/`queue_rqs`/`commit_rqs` 的参考实现,SCSI(`drivers/scsi/scsi_lib.c`)是 `get_budget`/`put_budget` 与 `BLK_MQ_REQ_RESERVED` 的参考实现,设备模型侧见 [../driver/22-driver-overview.md](../driver/22-driver-overview.md);sysfs 见 [../driver/25-sysfs.md](../driver/25-sysfs.md)。
- **DMA 映射辅助(`block/blk-mq-dma.c`)**:`include/linux/blk-mq.h:1251(blk_rq_map_sg)` → `block/blk-mq-dma.c:289(__blk_rq_map_sg)` 用 `block/blk-mq-dma.c:27(blk_map_iter_next)` 按 `max_segment_size`/`seg_boundary`/`virt_boundary` 把物理连续的段合并后填 scatterlist,驱动在 `queue_rq` 里用它做 `dma_map_sg`;需要 IOVA/P2PDMA 感知的驱动改用 `block/blk-mq-dma.c:228(blk_rq_dma_map_iter_start)`/`block/blk-mq-dma.c:254(blk_rq_dma_map_iter_next)` 逐段映射到 `dma_iova_state`;完整性数据对应 `block/blk-mq-dma.c:343(blk_rq_integrity_dma_map_iter_start)`/`block/blk-mq-dma.c:380(blk_rq_integrity_dma_map_iter_next)`,或传统的 `block/blk-mq-dma.c:404(blk_rq_map_integrity_sg)`。DMA API 本身见 `Documentation/core-api/dma-api.rst`。
- **同步执行与堆叠**:`block/blk-mq.c:681(blk_mq_alloc_request)` 先试 `block/blk-mq.c:650(blk_mq_alloc_cached_request)` 再 `blk_queue_enter` + `__blk_mq_alloc_requests`;`block/blk-mq.c:720(blk_mq_alloc_request_hctx)` 要求 `NOWAIT|RESERVED`,用 hctx `cpumask` 中第一个在线 CPU 的 ctx;`block/blk-mq.c:1436(blk_execute_rq_nowait)` 只接受 passthrough 请求,有 plug 且非 `at_head` 时也进 plug,否则 `blk_mq_insert_request` + 运行;`block/blk-mq.c:1498(blk_execute_rq)` 设 `end_io = blk_end_sync_rq` 后插入并等待(`blk_wait_io`),轮询请求用 `block/blk-mq.c:1480(blk_rq_poll_completion)` 忙等 `block/blk-mq.c:5277(blk_hctx_poll)`(`block/blk-mq.c:5297(blk_mq_poll)`/`block/blk-mq.c:5318(blk_rq_poll)` 同用);`block/blk-mq.c:1470(blk_rq_is_poll)` 看 `mq_hctx->type == HCTX_TYPE_POLL`。dm/md 用 `block/blk-mq.c:3359(blk_rq_prep_clone)`/`block/blk-mq.c:3330(blk_rq_unprep_clone)`/`block/blk-mq.c:3416(blk_steal_bios)` 克隆请求,`blk_insert_cloned_request` 重新检查下层队列的扇区/段数限制后用 `blk_mq_request_issue_directly` 直接下发(绕过下层调度器)。

## 7. 参考资料

- `Documentation/block/blk-mq.rst`:软件队列/硬件队列/调度器/tag 完成模型概述,以及 `include/linux/blk-mq.h`、`block/blk-mq.c` 的 kernel-doc 索引。
- `Documentation/block/null_blk.rst`:blk-mq 的参考"假驱动",`nr_devices`/`hw_queue_depth`/`poll_queues` 等参数可用来观察多队列行为。
- `Documentation/block/stat.rst`(`/sys/block/<dev>/stat` 各字段与 `blk_account_io_*` 的对应关系)、`Documentation/block/error-injection.rst`(`/sys/kernel/debug/block/<dev>/error_injection` 与 `CONFIG_FAIL_IO_TIMEOUT`)。
- `Documentation/core-api/workqueue.rst`(kblockd 所用的 workqueue API)、`Documentation/core-api/cpu_hotplug.rst`(`cpuhp_state_*_multi`/`_nocalls` 与 blk-mq 的 DEAD/ONLINE 回调)。
- `Documentation/core-api/dma-api.rst`:`blk-mq-dma.c` 迭代器与 `dma_map_sg_attrs`/IOVA API 的关系。
- sbitmap 无独立 rst,API 注释在 `include/linux/sbitmap.h` 的 kernel-doc 中(`sbitmap_queue_get`、`sbitmap_queue_clear`、`sbitmap_queue_wake_up`)。
- 本系列:[00-block-overview.md](./00-block-overview.md)、[02-block-bio.md](./02-block-bio.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[05-block-iosched.md](./05-block-iosched.md)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)、[08-block-integrity.md](./08-block-integrity.md)、[09-block-zoned.md](./09-block-zoned.md)、[10-block-crypto.md](./10-block-crypto.md)、[11-block-misc.md](./11-block-misc.md)。
- 外部:Jens Axboe,《Linux Block IO: Introducing Multi-queue SSD Access on Multi-core Systems》(<https://www.kernel.dk/blk-mq.pdf>)。
