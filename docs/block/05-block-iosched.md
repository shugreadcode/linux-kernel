# 05 I/O 调度器:elevator 框架与 mq-deadline/kyber/BFQ

> **对应源码**:`block/elevator.c`、`block/elevator.h`、`block/blk-mq-sched.c`、`block/blk-mq-sched.h`、`block/blk-ioc.c`、`include/linux/iocontext.h`、`block/mq-deadline.c`、`block/kyber-iosched.c`、`block/bfq-iosched.c`、`block/bfq-iosched.h`、`block/bfq-wf2q.c`、`block/bfq-cgroup.c`、`block/blk-mq-debugfs.c`(调度器 debugfs 部分)、`block/blk-mq.c`(接缝调用点)、`block/blk-sysfs.c`、`block/Kconfig.iosched`、`block/Kconfig`
> **内核版本**:v7.3.9

## 1. 概述

blk-mq 在没有调度器("none")时,请求被平铺在各 CPU 的软件队列 `ctx->rq_lists[]` 里,硬件队列运行时按轮转逐个取出(`block/blk-mq-sched.c:213(blk_mq_do_dispatch_ctx)`)。这种"FIFO + 轮转"对 NVMe 这类高速设备开销最低,但对机械盘、eMMC、或需要按进程/cgroup 分配带宽与保证延迟的场景就不够了。I/O 调度器(I/O scheduler,历史上叫 elevator,"电梯"算法)就是插在「请求已分配」与「请求下发给驱动」之间的**可选策略层**:它接管请求的插入、排序、合并、限深与选取,并以 `struct elevator_mq_ops` 回调表的形式挂到 `q->elevator` 上。

本篇分三层:

1. **框架**:`block/elevator.c` 负责调度器类型的注册(`elv_register`)、`/sys/block/<dev>/queue/scheduler` 的切换、通用的合并哈希与 rb 树工具;`block/blk-mq-sched.c` 负责与 blk-mq 的接缝——调度器独占的 `sched_tags`、提交侧的 `limit_depth`/合并钩子、派发侧的 `blk_mq_sched_dispatch_requests()` 循环;`block/blk-ioc.c` 提供 `io_context`/`io_cq`,让调度器(BFQ)能按进程维护状态。
2. **三个内置调度器**:`mq-deadline`(默认,按截止时间排序的批处理)、`kyber`(按目标延迟自适应限深)、`bfq`(按权重公平分配带宽 + 低延迟保障,约 7700 行)。
3. **本版值得注意的实现特点**(以 v7.3.9 源码为准,与多数旧版文档描述不同):调度器私有数据与 sched tags 被打包进 `struct elevator_resources`,在**冻结队列之前**由 `alloc_sched_data`/`free_sched_data` 回调配合分配与释放;切换分两阶段,sysfs `iosched/` 目录与 debugfs 推迟到 `elevator_change_done()` 才注册;`blk_mq_init_sched()` 本身不设置 `q->elevator`,由各调度器的 `init_sched` 回调完成。

## 2. 关键数据结构

### 2.1 框架对象

| 结构/字段 | 含义 | 定义位置 |
| ---- | ---- | ---- |
| `struct elevator_type` | 一种调度器的"类":`ops`、`icq_size/icq_align`、`elevator_attrs`(sysfs)、`queue_debugfs_attrs/hctx_debugfs_attrs`、`elevator_name/alias/owner`;核心管理的 `icq_cache`、`icq_cache_name`、挂入 `elv_list` 的 `list` | `block/elevator.h:97(struct elevator_type)` |
| `struct elevator_mq_ops` | 调度器回调表,见下表 | `block/elevator.h:57(struct elevator_mq_ops)` |
| `struct elevator_queue` | 一个队列上的调度器**实例**:`type`、`et`(调度 tags)、`elevator_data`(调度器私有)、`kobj`(sysfs `iosched/` 目录)、`sysfs_lock`、`flags`(`ELEVATOR_FLAG_REGISTERED`/`ELEVATOR_FLAG_DYING`)、`hash`(合并哈希,`ELV_HASH_BITS`=6) | `block/elevator.h:146(struct elevator_queue)` |
| `struct elevator_tags` | 每个 hw queue 一份(共享 tags 时只有 `tags[0]`)的 `struct blk_mq_tags *` 柔性数组,记录 `nr_hw_queues`/`nr_requests` | `block/elevator.h:26(struct elevator_tags)` |
| `struct elevator_resources` | 切换前预分配的资源:`data`(调度器私有数据)+ `et` | `block/elevator.h:35(struct elevator_resources)` |
| `struct elv_change_ctx` | 一次切换的上下文:`name`、`no_uevent`、`old`/`new` elevator、`type`、`res` | `block/elevator.h:43(struct elv_change_ctx)` |
| `struct elv_fs_entry` | 一个 `iosched/*` 属性:`attr` + 以 `struct elevator_queue *` 为参数的 `show/store` | `block/elevator.h:88(struct elv_fs_entry)` |

`struct elevator_mq_ops` 的回调按用途分组(`block/elevator.h:58`–`:83`):

| 分组 | 回调 | 说明 |
| ---- | ---- | ---- |
| 生命周期 | `init_sched` / `exit_sched` / `init_hctx` / `exit_hctx` | 队列级与 hw queue 级(`hctx->sched_data`)初始化与销毁 |
| | `alloc_sched_data` / `free_sched_data`、`depth_updated` | 冻结前分配/释放私有数据(kyber 使用);`nr_requests`/`async_depth` 变更后重算限深 |
| 深度控制 | `limit_depth` | 在分配 tag 之前设置 `data->shallow_depth`(sbitmap 的浅位图) |
| 合并 | `allow_merge` / `bio_merge` / `request_merge` / `request_merged` / `requests_merged` | 是否允许、bio 合并、前合并查找、合并后通知、两请求合并后通知 |
| 请求生命周期 | `prepare_request` / `finish_request` / `completed_request` / `requeue_request` | 分配后、释放前、完成时、重入时 |
| 入队/派发 | `insert_requests` / `dispatch_request` / `has_work` | 必选的前两个 + 查询是否有待派发请求 |
| 排序邻居 | `former_request` / `next_request` | 查询前后请求(通常填 `elv_rb_former_request`/`elv_rb_latter_request`) |
| 进程状态 | `init_icq` / `exit_icq` | `io_cq` 创建/销毁时初始化私有尾巴 |

`elv_register()` 强制要求 `finish_request`、`insert_requests`、`dispatch_request` 三个回调存在(`block/elevator.c:498(elv_register)`)。

### 2.2 blk-mq 侧的接缝字段

| 字段 | 含义 | 定义位置 |
| ---- | ---- | ---- |
| `q->elevator` | 当前调度器实例;为 `NULL` 即 "none" | `include/linux/blkdev.h:495` |
| `q->elevator_lock` | 保护调度器切换、`nr_requests`、`async_depth`;锁序:先 freeze 再取它 | `include/linux/blkdev.h:611` |
| `q->sched_shared_tags` | 共享 tags 模式(`BLK_MQ_F_TAG_HCTX_SHARED`)下全局唯一的 sched tags | `include/linux/blkdev.h:576` |
| `q->nr_requests` / `q->async_depth` | 调度器可容纳的请求数 / 异步请求数上限 | `include/linux/blkdev.h:563`、`:564` |
| `q->last_merge`、`q->icq_list`、`q->requeue_list` | 一次性合并缓存、挂在队列上的所有 icq、重入链表 | `include/linux/blkdev.h:524`、`:578`、`:589` |
| `QUEUE_FLAG_SQ_SCHED` / `QUEUE_FLAG_NO_ELV_SWITCH` | "单队列风格"调度器(mq-deadline/BFQ,所有 hctx 共享状态)/ 一次切换正在进行或磁盘即将删除 | `include/linux/blkdev.h:676`、`:678` |
| `hctx->sched_tags` / `hctx->sched_data` | 调度器独占的 tag 池 / 每 hw queue 私有数据 | `include/linux/blk-mq.h:428` |
| `hctx->dispatch` / `dispatch_busy` / `dispatch_from` | 已从调度器取出但驱动没收的请求 / EWMA 忙闲度 / 无调度器时下次轮转的 ctx | `include/linux/blk-mq.h:333`、`:394`、`:389` |
| `BLK_MQ_S_SCHED_RESTART` | hctx 状态位:tag 空出后需要重新运行队列 | `include/linux/blk-mq.h:725` |
| `rq->rq_flags`:`RQF_SCHED_TAGS`、`RQF_USE_SCHED`、`RQF_HASHED` | 使用 sched tag / 该请求要经过调度器 / 在合并哈希中 | `include/linux/blk-mq.h:74`、`:75` |
| `rq->elv.icq`、`rq->elv.priv[0..1]`、`rq->hash`、`rq->rb_node`、`rq->fifo_time` | 调度器可用的 3 个指针(与 `ipi_list`/`special_vec` 复用联合体)、FIFO 截止时间 | `include/linux/blk-mq.h:202`、`:183`、`:194`、`:212` |
| `set->flags & BLK_MQ_F_NO_SCHED_BY_DEFAULT` | 注册时默认选 none 而非 mq-deadline | `include/linux/blk-mq.h:713` |

两级 tag 的关系:`hctx->tags` 是驱动 tag,在请求**下发**时才分配(`blk_mq_get_driver_tag`,`block/blk-mq.h:374`);`hctx->sched_tags` 是调度器 tag,在请求**分配**时就占用(`block/blk-mq.h:234(blk_mq_tags_from_data)` 按 `RQF_SCHED_TAGS` 选择)。默认 `nr_requests = 2 × min(queue_depth, 128)`(`block/blk-mq.h:120(blk_mq_default_nr_requests)`),上限 `MAX_SCHED_RQ = 16 × 128`(`block/blk-mq-sched.h:8`)。

### 2.3 io_context / io_cq

| 结构 | 关键字段 | 定义位置 |
| ---- | ---- | ---- |
| `struct io_context` | `refcount`、`active_ref`(共享该 ioc 的任务数)、`ioprio`;`CONFIG_BLK_ICQ` 下还有 `lock`、`icq_tree`(以 `q->id` 为键的 radix 树)、`icq_hint`(上次命中的 icq)、`icq_list`、`release_work` | `include/linux/iocontext.h:99(struct io_context)` |
| `struct io_cq` | `q`、`ioc`;`q_node`(挂 `q->icq_list`,释放后复用为 `__rcu_icq_cache`)、`ioc_node`(挂 `ioc->icq_list`,复用为 `__rcu_head`)、`flags`(`ICQ_EXITED`/`ICQ_DESTROYED`) | `include/linux/iocontext.h:73(struct io_cq)` |
| `struct bfq_io_cq` | `icq` 必须是第一个成员;`bfqq[2][BFQ_MAX_ACTUATORS]`(sync/async × 执行器)、`ioprio`、`requests`、`bfqq_data[]`(保存/恢复队列状态的 `bfq_iocq_bfqq_data`) | `block/bfq-iosched.h:477(struct bfq_io_cq)`、`:417(struct bfq_iocq_bfqq_data)` |

icq 的生命周期规则见 `include/linux/iocontext.h:52` 起的注释:icq 不计数,随 ioc 或 q 消亡而销毁;每个带 `elv.icq` 的请求额外持有一个 ioc 引用;锁序 ioc lock 嵌套在 `q->queue_lock` 之内。

### 2.4 mq-deadline

| 结构/常量 | 含义 | 定义位置 |
| ---- | ---- | ---- |
| `struct deadline_data` | `dispatch`(at_head/直插请求)、`per_prio[DD_PRIO_COUNT]`、`last_dir`、`batching`、`starved`(读饿死写的次数)、`fifo_expire[2]`、`fifo_batch`、`writes_starved`、`front_merges`、`prio_aging_expire`、`lock` | `block/mq-deadline.c:66(struct deadline_data)` |
| `struct dd_per_prio` | 每个优先级一组:`sort_list[2]`(按扇区的 rb 树)、`fifo_list[2]`、`latest_pos[2]`、`stats`(inserted/merged/dispatched/completed) | `block/mq-deadline.c:73(struct dd_per_prio)` |
| `enum dd_prio` | `DD_RT_PRIO`/`DD_BE_PRIO`/`DD_IDLE_PRIO`,由 `ioprio_class_to_prio[]` 从 `IOPRIO_CLASS_*` 映射 | `block/mq-deadline.c:48(enum dd_prio)`、`:106(ioprio_class_to_prio)` |
| 默认值 | `read_expire = HZ/2`、`write_expire = 5*HZ`、`prio_aging_expire = 10*HZ`、`writes_starved = 2`、`fifo_batch = 16` | `block/mq-deadline.c:29`–`:34` |

### 2.5 kyber

| 结构/常量 | 含义 | 定义位置 |
| ---- | ---- | ---- |
| 调度域 enum | `KYBER_READ`/`KYBER_WRITE`/`KYBER_DISCARD`/`KYBER_OTHER`/`KYBER_NUM_DOMAINS` | `block/kyber-iosched.c:29` |
| `kyber_depth[]`、`kyber_latency_targets[]`、`kyber_batch_size[]` | 各域最大深度 256/128/64/16;目标延迟 2ms/10ms/5s;批量大小 16/8/1/1 | `block/kyber-iosched.c:59`、`:69`、`:79` |
| `struct kyber_queue_data` | `domain_tokens[4]`(全设备范围的 `sbitmap_queue` 令牌)、percpu `cpu_latency`、`timer`、聚合后的 `latency_buckets`、`latency_timeout`、`domain_p99`、可调的 `latency_targets` | `block/kyber-iosched.c:149(struct kyber_queue_data)` |
| `struct kyber_hctx_data` | `rqs[4]`(从 ctx 刷出的请求)、`cur_domain`、`batching`、`kcqs`(每 ctx 一个 `kyber_ctx_queue`)、`kcq_map[4]`(哪些 ctx 非空)、`domain_wait[4]`(等令牌) | `block/kyber-iosched.c:174(struct kyber_hctx_data)` |
| `struct kyber_ctx_queue` / `struct kyber_cpu_latency` | `lock` + `rq_list[4]`,与 `blk_mq_ctx` 一一对应 / `atomic_t buckets[KYBER_OTHER][2][KYBER_LATENCY_BUCKETS]`(每 CPU、每域、总延迟与 I/O 延迟、8 个桶) | `block/kyber-iosched.c:140(struct kyber_ctx_queue)`、`:132(struct kyber_cpu_latency)` |

### 2.6 BFQ

| 结构 | 关键字段 | 定义位置 |
| ---- | ---- | ---- |
| `struct bfq_data` | `queue`、`dispatch`、`root_group`、`in_service_queue`、`idle_slice_timer`(hrtimer)、`active_list[]`/`idle_list`、`bfq_fifo_expire[2]`、`bfq_back_penalty`/`bfq_back_max`、`bfq_slice_idle`、`bfq_timeout`、`strict_guarantees`、`low_latency`、`bfq_wr_coeff`、`oom_bfqq`、`lock`、`async_depths[2][2]`、`num_actuators` | `block/bfq-iosched.h:512(struct bfq_data)` |
| `struct bfq_queue`(bfqq) | `ref`/`stable_ref`、`bfqd`、`ioprio`/`ioprio_class`/`new_*`、`new_bfqq`(合并链)、`sort_list`(rb 树)、`next_rq`、`queued[2]`、`fifo`、**`entity`**、`weight_counter`、`max_budget`、`budget_timeout`、`dispatched`、`pid`、`bic`、`wr_coeff`、`soft_rt_next_start`、`waker_bfqq`/`woken_list`、`actuator_idx` | `block/bfq-iosched.h:246(struct bfq_queue)` |
| `struct bfq_entity` | 调度实体:`rb_node`、`on_st_or_in_serv`、`start`/`finish`(B-WF2Q+ 时间戳)、`tree`、`min_start`、`service`、`budget`、`allocated`、`weight`/`new_weight`/`orig_weight`/`dev_weight`、`parent`、`my_sched_data`(组实体才有)、`sched_data`、`prio_changed` | `block/bfq-iosched.h:151(struct bfq_entity)` |
| `struct bfq_service_tree` / `struct bfq_sched_data` | `active`/`idle` 两棵 rb 树、`first_idle`/`last_idle`、`vtime`、`wsum` / `in_service_entity`、`next_in_service`、`service_tree[BFQ_IOPRIO_CLASSES]`、`bfq_class_idle_last_service` | `block/bfq-iosched.h:53(struct bfq_service_tree)`、`:99(struct bfq_sched_data)` |
| `struct bfq_group` | `pd`(`blkg_policy_data`)、`ref`、`entity`、`sched_data`、`async_bfqq[2][IOPRIO_NR_LEVELS][BFQ_MAX_ACTUATORS]`、`my_entity`、`rq_pos_tree`、`stats` | `block/bfq-iosched.h:1001(struct bfq_group)` |
| `enum bfqq_state_flags` / `enum bfqq_expiration` | `BFQQF_busy`/`wait_request`/`fifo_expire`/`has_short_ttime`/`sync`/`IO_bound`…;`BFQQE_BUDGET_TIMEOUT`/`BUDGET_EXHAUSTED`/`PREEMPTED`… | `block/bfq-iosched.h:855`、`:903` |

层次关系:`bfq_queue` 是叶子实体,`bfq_group` 是中间实体,两者都内嵌 `bfq_entity` 并通过 `parent`/`my_sched_data` 形成树;每个 `bfq_sched_data` 有 RT/BE/IDLE 三棵服务树。权重与 ioprio 的换算:`weight = (8 - ioprio) × 10`(`block/bfq-wf2q.c:505(bfq_ioprio_to_weight)`,`BFQ_WEIGHT_CONVERSION_COEFF`=10),反向为 `block/bfq-wf2q.c:518(bfq_weight_to_ioprio)`。

## 3. 核心流程

### 3.1 注册与默认选择

```text
模块加载   deadline_init / kyber_init / bfq_init
  └─ elv_register(&mq_deadline)               block/elevator.c:498
       ├─ WARN: finish_request / insert_requests / dispatch_request 必须存在
       └─ icq_size != 0 → kmem_cache_create("<name>_io_cq")(仅 BFQ);重名检查后挂入 elv_list

设备注册   blk_register_queue                  block/blk-sysfs.c:950
  └─ elevator_set_default(q)                   block/elevator.c:729
       ├─ 清 QUEUE_FLAG_NO_ELV_SWITCH(允许切换);BLK_MQ_F_NO_SCHED_BY_DEFAULT → 保持 none
       └─ elevator_find_get("mq-deadline");nr_hw_queues == 1 或共享 tags → elevator_change(q, &ctx)
          (多队列设备默认 none;失败也回落 none)

设备删除   del_gendisk → disable_elv_switch     block/genhd.c:784(disable_elv_switch)
            blk_unregister_queue → elevator_set_none   block/blk-sysfs.c:1073
```

### 3.2 运行时切换:`/sys/block/<dev>/queue/scheduler`

```mermaid
flowchart TD
    A["elv_iosched_store<br/>block/elevator.c:786"] --> B["elv_iosched_load_module(name) → elevator_find_get<br/>down_read_trylock(update_nr_hwq_lock) + test_and_set_bit(NO_ELV_SWITCH)"]
    B --> D["elevator_change<br/>block/elevator.c:653"]
    D --> E["name != none: blk_mq_alloc_sched_res<br/>sched tags + 私有数据(冻结前分配)"]
    E --> F["blk_mq_freeze_queue → blk_mq_cancel_work_sync → mutex_lock(elevator_lock)"]
    F --> G["elevator_switch (block/elevator.c:562): quiesce →<br/>旧 elevator_exit → ioc_clear_queue + blk_mq_exit_sched<br/>新 blk_mq_init_sched → init_sched/init_hctx(或 none) → unquiesce"]
    G --> H["mutex_unlock → blk_mq_unfreeze_queue"]
    H --> I["elevator_change_done (block/elevator.c:627):<br/>旧 elv_unregister_queue + blk_mq_free_sched_res + kobject_put<br/>新 elv_register_queue:sysfs iosched/* + debugfs sched/ + uevent"]
```

要点:

- **互斥与锁序**:`set->update_nr_hwq_lock` 用读锁(切换)或写锁(`nr_requests`/`nr_hw_queues` 变更)串行化;由于读锁可共享,再用 `QUEUE_FLAG_NO_ELV_SWITCH` 保证同一队列一次只有一个切换;两者都用 `trylock`,避免与 `del_gendisk` 的 kernfs 引用形成 AB-BA 死锁(注释见 `block/elevator.c:806`–`:820`)。
- **冻结前分配**:`blk_mq_alloc_sched_res()`(`block/blk-mq-sched.c:552`)在 freeze 之前完成 `blk_mq_alloc_sched_tags()` 与 `alloc_sched_data`,防止在冻结状态下分配内存导致死锁;失败则直接返回、不碰旧调度器。
- **两阶段**:冻结期间只做"旧实例退出 + 新实例初始化";sysfs 目录(`kobject_add(..., "iosched")`)、debugfs、`KOBJ_ADD` uevent 都在解冻后由 `elv_register_queue()`(`block/elevator.c:457`)完成,新实例此时才置 `ELEVATOR_FLAG_REGISTERED`。
- **同一调度器重复写入**会被 `elevator_match(q->elevator->type, ctx->name)` 跳过(`block/elevator.c:679`)。
- `elv_iosched_show()`(`block/elevator.c:844`)遍历 `elv_list`,当前项用 `[]` 括起(无调度器时打印 `[none]`);内核参数 `elevator=` 已失效,`elevator_setup()` 只打印警告(`block/elevator.c:897(elevator_setup)`)。

### 3.3 提交路径:bio → request → 调度器

```text
blk_mq_submit_bio                              block/blk-mq.c:3115
  ├─ blk_mq_attempt_bio_merge                  block/blk-mq.c:3027
  │    ├─ blk_attempt_plug_merge               block/blk-merge.c:1082  (plug 尾部请求)
  │    └─ blk_mq_sched_bio_merge               block/blk-mq-sched.c:335
  │         └─ ops.bio_merge → blk_mq_sched_try_merge   block/blk-merge.c:1138 → elv_merge
  │            (无回调则在 ctx->rq_lists[] 里反向检查 8 个请求)
  ├─ __blk_mq_alloc_requests                   block/blk-mq.c:561
  │    ├─ blk_mq_limit_depth:置 RQF_SCHED_TAGS,ops.limit_depth → data->shallow_depth   block/blk-mq.c:504
  │    ├─ blk_mq_get_tag → hctx->sched_tags(sbitmap_queue_get_shallow)   block/blk-mq-tag.c:145
  │    └─ blk_mq_rq_late_init:置 RQF_USE_SCHED、ops.prepare_request     block/blk-mq.c:542
  ├─ 有 plug → blk_add_rq_to_plug              block/blk-mq.c:1397  (RQF_SCHED_TAGS → has_elevator)
  │    └─ blk_mq_flush_plug_list → blk_mq_dispatch_list   block/blk-mq.c:2904
  │         ├─ passthrough → hctx->dispatch;否则 q->elevator → ops.insert_requests
  └─ 无 plug:RQF_USE_SCHED → blk_mq_insert_request   block/blk-mq.c:2616 → ops.insert_requests
            否则 blk_mq_try_issue_directly          block/blk-mq.c:2761(RQF_USE_SCHED 仍走插入)
```

调度器内部在 `insert_requests` 里通常先调用 `blk_mq_sched_try_insert_merge()`(`block/blk-mq-sched.c:370`)→ `elv_attempt_insert_merge()`,尝试把新请求**尾合并**进已在调度器中的请求(省一次分配)。

### 3.4 派发路径:运行 hw queue → 调度器 → 驱动

```text
blk_mq_run_hw_queue                            block/blk-mq.c:2345(或 run_work: block/blk-mq.c:2550)
  └─ blk_mq_sched_dispatch_requests            block/blk-mq-sched.c:317(stopped/quiesced 直接返回;-EAGAIN 则再试一次,仍失败则重新运行队列)
       └─ __blk_mq_sched_dispatch_requests     block/blk-mq-sched.c:268
            ├─ hctx->dispatch 有残留 → 先派发并置 BLK_MQ_S_SCHED_RESTART
            ├─ q->elevator != NULL → blk_mq_do_dispatch_sched   block/blk-mq-sched.c:176
            │    └─ __blk_mq_do_dispatch_sched                  block/blk-mq-sched.c:85
            │         loop ≤ nr_requests(或 busy 时 1):ops.has_work → 取 budget → ops.dispatch_request
            │         → blk_mq_get_driver_tag(拿不到就停)→ rq_list;多 hctx 混合则按 hctx 排序分组
            │         → blk_mq_dispatch_rq_list   block/blk-mq.c:2109 → mq_ops->queue_rq
            └─ 否则 → blk_mq_do_dispatch_ctx   block/blk-mq-sched.c:213(dispatch_from 轮转)
                      或 blk_mq_flush_busy_ctxs 一次性刷出

blk_mq_dispatch_rq_list:blk_mq_prep_dispatch_rq(budget + driver tag;失败 → blk_mq_mark_tag_wait 置 SCHED_RESTART)
  → mq_ops->queue_rq;BLK_STS_RESOURCE → 剩余请求塞回 hctx->dispatch;需要 restart 且无人等待 → 重新运行队列
```

`blk_mq_hctx_has_pending()`(`block/blk-mq.c:61`)在 `dispatch`、`ctx_map` 之外还询问 `blk_mq_sched_has_work()`,因此调度器的 `has_work` 必须在无锁情况下可靠返回"是否有请求"。

### 3.5 完成、重入与释放

```text
完成  __blk_mq_end_request_acct                block/blk-mq.c:1139
        → blk_mq_sched_completed_request      block/blk-mq-sched.h:93 → ops.completed_request(kyber 采样延迟)
释放  blk_mq_free_request                      block/blk-mq.c:840 → blk_mq_finish_request  block/blk-mq.c:802 → ops.finish_request(清 RQF_USE_SCHED)
        → __blk_mq_free_request               block/blk-mq.c:819:归还 driver tag + sched tag → blk_mq_sched_restart  block/blk-mq-sched.h:69
重入  blk_mq_requeue_request                   block/blk-mq.c:1539 → blk_mq_sched_requeue_request → ops.requeue_request
        → q->requeue_list → blk_mq_requeue_work  block/blk-mq.c:1558 → blk_mq_insert_request(重新入调度器)
```

### 3.6 `nr_requests` / `nr_hw_queues` 变更时的调度器重建

- **`nr_requests`**:`queue_requests_store()`(`block/blk-sysfs.c:66`)持写锁;若新值超过 `q->elevator->et->nr_requests` 先调 `blk_mq_alloc_sched_tags()` 预分配,再 freeze 并在 `elevator_lock` 下进入 `blk_mq_update_nr_requests()`(`block/blk-mq.c:5041`):quiesce → resize 或整体替换 `hctx->sched_tags`/`q->sched_shared_tags` → 等比调整 `async_depth` → `ops.depth_updated`。`async_depth` 单独修改走 `queue_async_depth_store()`(`block/blk-sysfs.c:145`),同样触发 `depth_updated`。
- **`nr_hw_queues`**:`__blk_mq_update_nr_hw_queues()`(`block/blk-mq.c:5163`)先用 `blk_mq_alloc_sched_res_batch()` 为每个队列预分配新资源,然后对每个队列 `blk_mq_elv_switch_none()`(`block/blk-mq.c:5123`)——记录旧名字与类型、取模块引用、`elevator_set_none()`;重建 hctx 与 sw→hw 映射后 `blk_mq_elv_switch_back()`(`block/blk-mq.c:5104`)→ `elv_update_nr_hw_queues()`(`block/elevator.c:700`)→ 复用 `elevator_switch()` + `elevator_change_done()` 切回原调度器。

## 4. 关键代码走读

### 4.1 `block/elevator.c:498(elv_register)`

```c
int elv_register(struct elevator_type *e)
{
	/* finish request is mandatory */
	if (WARN_ON_ONCE(!e->ops.finish_request))
		return -EINVAL;
	/* insert_requests and dispatch_request are mandatory */
	if (WARN_ON_ONCE(!e->ops.insert_requests || !e->ops.dispatch_request))
		return -EINVAL;

	/* create icq_cache if requested */
	if (e->icq_size) {
		if (WARN_ON(e->icq_size < sizeof(struct io_cq)) || ...)
			return -EINVAL;
		snprintf(e->icq_cache_name, sizeof(e->icq_cache_name),
			 "%s_io_cq", e->elevator_name);
		e->icq_cache = kmem_cache_create(e->icq_cache_name, e->icq_size,
						 e->icq_align, 0, NULL);
		if (!e->icq_cache)
			return -ENOMEM;
	}
	/* ... 加 elv_list_lock,重名返回 -EBUSY,list_add_tail ... */
	printk(KERN_INFO "io scheduler %s registered\n", e->elevator_name);
	return 0;
}
```

解释:注册就是"校验必选回调 + 按需建 icq slab + 挂链表"。`icq_size`/`icq_align` 由调度器声明(只有 BFQ 设置为 `sizeof(struct bfq_io_cq)`),核心据此为每个 icq 多分配调度器私有尾巴。`elv_unregister()`(`block/elevator.c:537`)摘链后要 `rcu_barrier()` 再销毁 slab,因为 icq 通过 `kfree_rcu` 释放。

### 4.2 `block/elevator.c:562(elevator_switch)`

```c
static int elevator_switch(struct request_queue *q, struct elv_change_ctx *ctx)
{
	struct elevator_type *new_e = NULL;
	int ret = 0;
	if (strncmp(ctx->name, "none", 4)) {
		new_e = elevator_find_get(ctx->name);
		if (!new_e)
			return -EINVAL;
	}
	blk_mq_quiesce_queue(q);
	if (q->elevator) {
		ctx->old = q->elevator;
		elevator_exit(q);
	}
	if (new_e) {
		ret = blk_mq_init_sched(q, new_e, &ctx->res);
		if (ret)
			goto out_unfreeze;
		ctx->new = q->elevator;
	} else {
		blk_queue_flag_clear(QUEUE_FLAG_SQ_SCHED, q);
		q->elevator = NULL;
		q->nr_requests = q->tag_set->queue_depth;
		q->async_depth = q->tag_set->queue_depth;
	}
	/* out_unfreeze: blk_mq_unquiesce_queue;失败时打印 falling back to "none" */
	return ret;
}
```

解释:必须在 freeze(外层)与 `elevator_lock` 之下执行(函数开头的 `WARN_ON_ONCE`/`lockdep_assert_held` 已省略);`quiesce` 保证没有并发的 `blk_mq_sched_dispatch_requests()` 在跑。旧实例经 `elevator_exit()`(`block/elevator.c:152`)先 `ioc_clear_queue()` 销毁所有 icq(触发 `exit_icq`),再 `blk_mq_exit_sched()`。切到 none 时 `nr_requests` 回到驱动 `queue_depth`。失败时旧实例已经退出,所以注释明说会停留在 none。

### 4.3 `block/blk-mq-sched.c:618(blk_mq_init_sched)`

```c
int blk_mq_init_sched(struct request_queue *q, struct elevator_type *e,
		struct elevator_resources *res)
{
	/* ... */
	eq = elevator_alloc(q, e, res);          /* 接管 res->et / res->data,取模块引用 */
	if (!eq)
		return -ENOMEM;
	q->nr_requests = et->nr_requests;
	if (blk_mq_is_shared_tags(flags)) {      /* 共享 tags 只有一份,放在 tags[0] */
		q->sched_shared_tags = et->tags[0];
		blk_mq_tag_update_sched_shared_tags(q, et->nr_requests);
	}
	/* queue_for_each_hw_ctx: hctx->sched_tags = et->tags[i](共享时为 q->sched_shared_tags) */
	ret = e->ops.init_sched(q, eq);          /* 调度器在此设置 q->elevator = eq */
	if (ret)
		goto out;
	queue_for_each_hw_ctx(q, hctx, i) {
		if (e->ops.init_hctx) {               /* 失败则 exit_sched + put kobj */
			/* ... */
		}
	}
	return 0;
out:
	blk_mq_sched_tags_teardown(q, flags);
	kobject_put(&eq->kobj);
	q->elevator = NULL;
	return ret;
}
```

解释:这一步把预分配的 `elevator_tags` 接到每个 hctx(或共享 tags)并把 `q->nr_requests` 设为调度器深度,然后依次调用队列级 `init_sched` 与每 hw queue 的 `init_hctx`。`blk_mq_exit_sched()`(`block/blk-mq-sched.c:691`)对称地执行 `exit_hctx`、`exit_sched`、`blk_mq_sched_tags_teardown()`,置 `ELEVATOR_FLAG_DYING` 并清 `q->elevator`;实例本身的内存由 `kobject_put` → `elevator_release()` 释放。

### 4.4 `block/blk-mq.c:504(blk_mq_limit_depth)` 与浅位图

```c
	/* If no I/O scheduler has been configured, don't limit requests */
	if (!data->q->elevator) {
		blk_mq_tag_busy(data->hctx);
		return;
	}
	/* All requests use scheduler tags when an I/O scheduler is enabled. */
	data->rq_flags |= RQF_SCHED_TAGS;
	/* Flush/passthrough requests ... go directly to the dispatch list */
	if (blk_op_bypass_sched(data->cmd_flags))
		return;
	/* ... */
	ops = &data->q->elevator->type->ops;
	if (ops->limit_depth)
		ops->limit_depth(data->cmd_flags, data);
```

解释:有调度器时**所有**请求都用 sched tag,但只有普通请求受 `limit_depth` 约束。`limit_depth` 通过设置 `data->shallow_depth` 让 `__blk_mq_get_tag()`(`block/blk-mq-tag.c:117`)走 `sbitmap_queue_get_shallow()`:每个 64 位字只考虑前 `word_depth × shallow_depth / depth` 个 bit(`__map_depth_with_shallow`,`lib/sbitmap.c:211`),相当于按比例把 tag 分区,为高优先级(同步读)保留后段 tag。`dd_limit_depth`(`block/mq-deadline.c:485`)与 `kyber_limit_depth`(`block/kyber-iosched.c:547`)都只做一件事——非同步读写入 `data->shallow_depth = q->async_depth`;`bfq_limit_depth`(`block/bfq-iosched.c:693`)则按 `async_depths[wr][sync]` 四档,并在 bfqq 已超配额时把深度压到 1。

### 4.5 `block/blk-mq-sched.c:85(__blk_mq_do_dispatch_sched)`

```c
static int __blk_mq_do_dispatch_sched(struct blk_mq_hw_ctx *hctx)
{
	/* ... */
	max_dispatch = hctx->dispatch_busy ? 1 : hctx->queue->nr_requests;
	do {
		struct request *rq;
		int budget_token;
		if (e->type->ops.has_work && !e->type->ops.has_work(hctx))
			break;
		if (!list_empty_careful(&hctx->dispatch)) { busy = true; break; }
		budget_token = blk_mq_get_dispatch_budget(q);
		if (budget_token < 0)
			break;
		rq = e->type->ops.dispatch_request(hctx);
		if (!rq) {
			blk_mq_put_dispatch_budget(q, budget_token);
			run_queue = true;
			break;
		}
		blk_mq_set_rq_budget_token(rq, budget_token);
		list_add_tail(&rq->queuelist, &rq_list);
		count++;
		multi_hctxs |= (rq->mq_hctx != hctx);
		/* 拿不到 driver tag 就停止:避免给调度器"设备还能吃"的假象 */
		if (!blk_mq_get_driver_tag(rq))
			break;
	} while (count < max_dispatch);
	/* ... 单 hctx: blk_mq_dispatch_rq_list;多 hctx: list_sort 后分组派发 ... */
	return busy ? -EAGAIN : !!dispatched;
}
```

解释:这是调度器与驱动之间的"泵"。`has_work` 为假或 `hctx->dispatch` 非空(优先派发残留)就停;每个请求先拿 SCSI 的 budget、再从调度器取出、再拿 driver tag。外层 `blk_mq_do_dispatch_sched()`(`block/blk-mq-sched.c:176`)在返回 1 且未超时(1 秒)且不需要调度时继续循环。mq-deadline/BFQ 是队列级调度(`QUEUE_FLAG_SQ_SCHED`),返回的请求可能属于其他 hctx,所以要先按 `mq_hctx` 排序再逐组下发(`blk_mq_dispatch_hctx_list`,`block/blk-mq-sched.c:56`)。

### 4.6 `block/elevator.c:268(elv_merge)`

```c
enum elv_merge elv_merge(struct request_queue *q, struct request **req,
		struct bio *bio)
{
	struct elevator_queue *e = q->elevator;
	struct request *__rq;
	/* First try one-hit cache. */
	if (q->last_merge && elv_bio_merge_ok(q->last_merge, bio)) {
		enum elv_merge ret = blk_try_merge(q->last_merge, bio);
		if (ret != ELEVATOR_NO_MERGE) {
			*req = q->last_merge;
			return ret;
		}
	}
	if (blk_queue_noxmerges(q))
		return ELEVATOR_NO_MERGE;
	/* See if our hash lookup can find a potential backmerge. */
	__rq = elv_rqhash_find(q, bio->bi_iter.bi_sector);
	if (__rq && elv_bio_merge_ok(__rq, bio)) {
		*req = __rq;
		if (blk_discard_mergable(__rq))
			return ELEVATOR_DISCARD_MERGE;
		return ELEVATOR_BACK_MERGE;
	}
	if (e->type->ops.request_merge)
		return e->type->ops.request_merge(q, req, bio);
	return ELEVATOR_NO_MERGE;
}
```

解释:开头先检查 `blk_queue_nomerges()` 与 `bio_mergeable()`(已省略),然后三级合并查找——`q->last_merge` 一次性缓存 → 合并哈希(键为 `blk_rq_pos + blk_rq_sectors`,`block/elevator.c:54(rq_hash_key)`,所以只能命中**尾合并**)→ 调度器的 `request_merge`(前合并,mq-deadline 用 `elv_rb_find` 在对应优先级的 rb 树里找扇区恰好等于 `bio_end_sector` 的请求)。真正把 bio 拼进请求由 `blk_mq_sched_try_merge()`(`block/blk-merge.c:1138`)完成,若合并后 `next` 请求变为空则触发 `attempt_back_merge()` 的请求级合并并调用 `elv_merged_request()`/`elv_merge_requests()` 通知调度器。`elv_bio_merge_ok()`(`block/elevator.c:74`)还会询问 `ops.allow_merge`(BFQ 用它禁止跨 cgroup 合并)。

### 4.7 `block/mq-deadline.c:620(dd_insert_request)`

```c
static void dd_insert_request(struct blk_mq_hw_ctx *hctx, struct request *rq,
			      blk_insert_t flags, struct list_head *free)
{
	struct request_queue *q = hctx->queue;
	struct deadline_data *dd = q->elevator->elevator_data;
	const enum dd_data_dir data_dir = rq_data_dir(rq);
	struct dd_per_prio *per_prio;
	enum dd_prio prio;
	prio = ioprio_class_to_prio[IOPRIO_PRIO_CLASS(req_get_ioprio(rq))];
	per_prio = &dd->per_prio[prio];
	if (!rq->elv.priv[0])
		per_prio->stats.inserted++;
	rq->elv.priv[0] = per_prio;
	if (blk_mq_sched_try_insert_merge(q, rq, free))
		return;
	if (flags & BLK_MQ_INSERT_AT_HEAD) {
		list_add(&rq->queuelist, &dd->dispatch);
		rq->fifo_time = jiffies;
	} else {
		deadline_add_rq_rb(per_prio, rq);
		if (rq_mergeable(rq)) {
			elv_rqhash_add(q, rq);
			if (!q->last_merge)
				q->last_merge = rq;
		}
		/* set expire time and add to fifo list */
		rq->fifo_time = jiffies + dd->fifo_expire[data_dir];
		list_add_tail(&rq->queuelist, &per_prio->fifo_list[data_dir]);
	}
}
```

解释(节选,ioprio 的两步取值已并为一行,`lockdep_assert_held`/`trace_block_rq_insert` 略):ioprio 来自 `req_get_ioprio()`(`include/linux/blk-mq.h:239`,读 `rq->bio->bi_ioprio`,由 `bio_set_ioprio()` 在提交时按任务 nice/`ionice` 填好),`IOPRIO_CLASS_NONE` 被视作 BE。请求同时挂在 rb 树(按扇区排序,用于顺序派发)和 FIFO(按截止时间),`elv.priv[0]` 记住所属优先级,`finish_request` 据此递增 `completed` 计数。`BLK_MQ_INSERT_AT_HEAD`(重入)直接进 `dd->dispatch`,下一次 `dispatch_request` 优先返回。

### 4.8 `block/mq-deadline.c:322(__dd_dispatch_request)` 与 `dd_dispatch_request`

```c
static struct request *__dd_dispatch_request(struct deadline_data *dd,
					     struct dd_per_prio *per_prio,
					     unsigned long latest_start)
{
	/* 先试:rq = deadline_next_request(per_prio, dd->last_dir),batching < fifo_batch 则继续上一批 */
	if (!list_empty(&per_prio->fifo_list[DD_READ])) {
		if (deadline_fifo_request(per_prio, DD_WRITE) &&
		    (dd->starved++ >= dd->writes_starved))
			goto dispatch_writes;  /* 写被饿死太多次 */
		data_dir = DD_READ;
		goto dispatch_find_request;
	}
	/* 否则若写 FIFO 非空:dd->starved = 0; data_dir = DD_WRITE; goto dispatch_find_request */
	return NULL;
dispatch_find_request:
	next_rq = deadline_next_request(per_prio, data_dir);
	if (deadline_check_fifo(per_prio, data_dir) || !next_rq)
		rq = deadline_fifo_request(per_prio, data_dir);   /* 有人过期:回到 FIFO 头 */
	else
		rq = next_rq;                                    /* 否则继续顺序 */
	/* ... 记录 last_dir、batching 清零 ... */
dispatch_request:
	if (started_after(dd, rq, latest_start))
		return NULL;                   /* 仅用于优先级老化:只派发旧请求 */
	dd->batching++;
	deadline_move_request(per_prio, rq);   /* 摘 rb 树 + FIFO + 哈希 */
	return dd_start_request(dd, data_dir, rq);
}
```

解释:决策顺序是「继续当前批 → 有读则读(除非写已饿死 `writes_starved` 次)→ 写」;确定方向后,若该方向 FIFO 头已过期(`deadline_check_fifo`,`block/mq-deadline.c:259`)就放弃顺序派发改取 FIFO 头,否则沿 `latest_pos` 向后找下一个请求(`deadline_from_pos`,`block/mq-deadline.c:132`)。外层 `dd_dispatch_request()`(`block/mq-deadline.c:449`)在 `dd->lock` 下:先返回 `dd->dispatch` 里的请求;再调 `dd_dispatch_prio_aged_requests()`(`block/mq-deadline.c:417`,两个以上优先级有积压时,给 BE/IDLE 中等待超过 `prio_aging_expire` 的请求一次机会,通过 `started_after` 过滤);最后严格按 RT → BE → IDLE 顺序挑选。

### 4.9 kyber:令牌、直方图与自适应

```c
/* block/kyber-iosched.c:692(kyber_get_domain_token),节选 */
	nr = __sbitmap_queue_get(domain_tokens);
	if (nr < 0 && list_empty_careful(&wait->wait.entry)) {
		ws = sbq_wait_ptr(domain_tokens, &khd->wait_index[sched_domain]);
		khd->domain_ws[sched_domain] = ws;
		sbitmap_add_wait_queue(domain_tokens, ws, wait);
		nr = __sbitmap_queue_get(domain_tokens);   /* 再试一次 */
	}
	if (nr >= 0 && !list_empty_careful(&wait->wait.entry)) {
		/* ... 从等待队列摘除自己 ... */
	}
```

解释:kyber 的限深有两级。第一级与 deadline 相同:`kyber_limit_depth()`(`block/kyber-iosched.c:547`)让非同步读只能用 `async_depth` 的浅位图(`q->async_depth = nr_requests × 75%`,`block/kyber-iosched.c:403(kyber_init_sched)`)。第二级是**全设备**的 `domain_tokens`:派发前必须拿到当前域的令牌(`kyber_dispatch_cur_domain`,`block/kyber-iosched.c:740`),拿不到就把自己挂到该域的等待队列,令牌释放(`kyber_finish_request` → `rq_clear_domain_token`,`block/kyber-iosched.c:533`)时由 `kyber_domain_wake()`(`block/kyber-iosched.c:681`)唤醒 hw queue。`kyber_dispatch_request()`(`block/kyber-iosched.c:789`)按 READ → WRITE → DISCARD → OTHER 轮转域,每域连续派发 `kyber_batch_size[]` 个;请求先在每 ctx 的 `kcq->rq_list[域]` 里(便于 `kyber_bio_merge` 合并),派发时才批量刷到 `khd->rqs[]`。

```c
/* block/kyber-iosched.c:270(kyber_timer_fn),节选 */
	for_each_possible_cpu(cpu) {                 /* 1. 汇总 per-CPU 直方图 */
		/* flush_latency_buckets() ... */
	}
	for (sched_domain = 0; sched_domain < KYBER_OTHER; sched_domain++) {
		p90 = calculate_percentile(kqd, sched_domain, KYBER_IO_LATENCY, 90);
		if (p90 >= KYBER_GOOD_BUCKETS)          /* 2. 任一域 I/O 延迟差 → 拥塞 */
			bad = true;
	}
	for (sched_domain = 0; sched_domain < KYBER_OTHER; sched_domain++) {
		p99 = calculate_percentile(kqd, sched_domain, KYBER_TOTAL_LATENCY, 99);
		/* ... 用 domain_p99 缓存上次的 p99 ... */
		if (bad || p99 >= KYBER_GOOD_BUCKETS) {  /* 3. 按比例调整令牌数 */
			orig_depth = kqd->domain_tokens[sched_domain].sb.depth;
			depth = (orig_depth * (p99 + 1)) >> KYBER_LATENCY_SHIFT;
			kyber_resize_domain(kqd, sched_domain, depth);
		}
	}
```

解释:每次完成(`kyber_completed_request`,`block/kyber-iosched.c:625`)把"从分配到完成"与"从下发到完成"两种延迟按目标延迟的 1/4、1/2、3/4、1、5/4… 分桶记入 per-CPU 计数器,并用 `timer_reduce` 保证最迟 100ms 后运行定时器。`calculate_percentile()`(`block/kyber-iosched.c:219`)在样本 ≥500 或超时 1 秒后才给出分位桶。若 p90 的 I/O 延迟已超标说明设备拥塞,则所有域按各自 p99 线性收缩(新深度 = 旧深度 × (p99+1) / 4);延迟好的域则放宽,上限 `kyber_depth[]`。

### 4.10 `block/bfq-iosched.c:6928(bfq_init_rq)` 与 `bfq_insert_request`

```c
static struct bfq_queue *bfq_init_rq(struct request *rq)
{
	struct request_queue *q = rq->q;
	struct bio *bio = rq->bio;
	struct bfq_data *bfqd = q->elevator->elevator_data;
	struct bfq_io_cq *bic;
	const int is_sync = rq_is_sync(rq);
	struct bfq_queue *bfqq;
	unsigned int a_idx = bfq_actuator_index(bfqd, bio);
	if (unlikely(!rq->elv.icq))
		return NULL;
	if (RQ_BFQQ(rq))                        /* 已初始化(例如被合并) */
		return RQ_BFQQ(rq);
	bic = icq_to_bic(rq->elv.icq);
	bfq_check_ioprio_change(bic, bio);
	bfq_bic_update_cgroup(bic, bio);
	bfqq = bfq_get_bfqq_handle_split(bfqd, bic, bio, a_idx, is_sync);
	bfqq_request_allocated(bfqq);
	bfqq->ref++;
	bic->requests++;
	rq->elv.priv[0] = bic;
	rq->elv.priv[1] = bfqq;
	/* ... 若 bfqq 仅被本 bic 引用则 bfqq->bic = bic;burst 检测 ... */
	return bfqq;
}
```

解释:`bfq_prepare_request()`(`block/bfq-iosched.c:6807`)在请求分配时只做 `rq->elv.icq = ioc_find_get_icq(q)` 并清 `priv[]`;真正的"绑定 bfqq"推迟到插入或合并时(`bfq_init_rq`),因为请求在 plug 里可能被合并掉,提前分配 bfqq 浪费。`bfq_get_bfqq_handle_split()`(`block/bfq-iosched.c:6852`)→ `__bfq_get_bfqq_handle_split()`(`block/bfq-iosched.c:6738`)取 `bic->bfqq[is_sync][actuator]`,不存在则 `bfq_get_queue()`(`block/bfq-iosched.c:5830`)从 `bfq_pool` slab 分配(async 请求则共享 group 内同 ioprio 的 `async_bfqq`),并 `bic_set_bfqq()`(`block/bfq-iosched.c:390`)记录到 bic;若该 bfqq 与别的进程合作过且变得 seeky,则 `bfq_split_bfqq()`(`block/bfq-iosched.c:6718`)拆分。`bfq_insert_request()`(`block/bfq-iosched.c:6237`)在 `bfqd->lock` 下调用它,然后 `blk_mq_sched_try_insert_merge()`,再进 `__bfq_insert_request()`(`block/bfq-iosched.c:6148`):`bfq_setup_cooperator()` 尝试把合作队列合并、更新 think time/seek 统计、`bfq_add_request()`(`block/bfq-iosched.c:2206`,入 `sort_list`、算 `next_rq`、首次变忙则 `bfq_bfqq_handle_idle_busy_switch()` 做权重提升判定并激活实体)、挂 FIFO、`bfq_rq_enqueued()` 决定是否取消 idle 定时器;最后 `elv_rqhash_add()`。at_head 或无 bfqq 的请求进 `bfqd->dispatch`。

### 4.11 `block/bfq-iosched.c:5157(__bfq_dispatch_request)`

```c
static struct request *__bfq_dispatch_request(struct blk_mq_hw_ctx *hctx)
{
	struct bfq_data *bfqd = hctx->queue->elevator->elevator_data;
	struct request *rq = NULL;
	struct bfq_queue *bfqq = NULL;
	if (!list_empty(&bfqd->dispatch)) {       /* 1. 直插/旁路请求优先 */
		/* ... */
		goto start_rq;
	}
	if (bfq_tot_busy_queues(bfqd) == 0)
		goto exit;
	/* 2. strict_guarantees: 设备里还有请求就不再派发,保证顺序 */
	if (bfqd->strict_guarantees && bfqd->tot_rq_in_driver > 0)
		goto exit;
	bfqq = bfq_select_queue(bfqd);            /* 3. 选队列 */
	if (!bfqq)
		goto exit;
	rq = bfq_dispatch_rq_from_bfqq(bfqd, bfqq);  /* 4. 从队列取请求 */
	if (rq) {
inc_in_driver_start_rq:
		bfqd->rq_in_driver[bfqq->actuator_idx]++;
		bfqd->tot_rq_in_driver++;
start_rq:
		rq->rq_flags |= RQF_STARTED;
	}
exit:
	return rq;
}
```

解释:`bfq_select_queue()`(`block/bfq-iosched.c:4799`)决定"继续服务当前 `in_service_queue` 还是换人":预算超时(`bfq_may_expire_for_budg_timeout`)→ 过期;有 `next_rq` 但预算不够 → 过期;否则保留(并可能取消 idle 定时器);队列为空但正在等请求(idle)则尝试注入同进程 async 队列 / waker 队列 / 其他队列的 I/O 以提升吞吐;都不行就 `bfq_get_next_queue()`(`block/bfq-wf2q.c:1454`)从服务树选下一个实体,必要时抢占(`next_queue_may_preempt`)。`bfq_dispatch_rq_from_bfqq()`(`block/bfq-iosched.c:5101`)取 `next_rq`,用 `bfq_serv_to_charge()` 折算扇区数并 `bfq_bfqq_served()` 记账;若 `bfq_check_fifo()`(`block/bfq-iosched.c:998`)发现 FIFO 头已超时,`bfq_find_next_rq()`(`block/bfq-iosched.c:1017`)会把 `next_rq` 换成过期请求。IDLE 队列在还有其他忙队列时派发一个请求后立即过期。

### 4.12 `block/bfq-wf2q.c:927(__bfq_activate_entity)` 与服务树选取

```c
static void __bfq_activate_entity(struct bfq_entity *entity,
				  bool non_blocking_wait_rq)
{
	struct bfq_service_tree *st = bfq_entity_service_tree(entity);
	bool backshifted = false;
	unsigned long long min_vstart;
	/* 非阻塞等待新请求的队列,允许把起点往前挪,补偿它"想来却被挡"的时间 */
	if (non_blocking_wait_rq && bfq_gt(st->vtime, entity->finish)) {
		backshifted = true;
		min_vstart = entity->finish;
	} else
		min_vstart = st->vtime;
	if (entity->tree == &st->idle) {
		bfq_idle_extract(st, entity);
		entity->start = bfq_gt(min_vstart, entity->finish) ?
			min_vstart : entity->finish;
	} else {
		entity->start = min_vstart;
		st->wsum += entity->weight;
		bfq_get_entity(entity);
		entity->on_st_or_in_serv = true;
	}
	bfq_update_fin_time_enqueue(entity, st, backshifted);
}
```

解释:B-WF2Q+(Budget-based Worst-case Fair Weighted Fair Queueing+)给每个实体两个时间戳:`start`(可开始服务的虚拟时间)与 `finish = start + budget / weight`(`bfq_calc_finish`,`block/bfq-wf2q.c:296`;`bfq_delta` 把扇区按 `WFQ_SERVICE_SHIFT`=22 放大后除以权重)。激活时若实体在 idle 树里则保留原 `finish`(为了公平),否则 `start = vtime`。实体按 `finish` 排入 `active` 树,并维护子树 `min_start` 以便快速找"已满足 start ≤ vtime 的最小 finish"。选取:`bfq_lookup_next_entity()`(`block/bfq-wf2q.c:1390`)先看 IDLE 类是否超过 `BFQ_CL_IDLE_TIMEOUT` 未被服务,否则从 RT 向下找第一个非空类;`__bfq_lookup_next_entity()`(`block/bfq-wf2q.c:1349`)把 `vtime` 推进到 `min_start`(`bfq_update_vtime`,`block/bfq-wf2q.c:1276`)并忘掉 idle 实体,然后 `bfq_first_active_entity()` 选出。每次服务后 `bfq_bfqq_served()`(`block/bfq-wf2q.c:787`)沿 `parent` 链更新 `service`,并把每层 `vtime += bfq_delta(served, wsum)`。`bfq_get_next_queue()` 把 `next_in_service` 提升为 `in_service_entity`,再 `bfq_update_next_in_service()`(`block/bfq-wf2q.c:74`)自底向上刷新父层的下一个服务对象。

### 4.13 `block/blk-ioc.c:355(ioc_create_icq)` 与 `ioc_find_get_icq`

```c
/* block/blk-ioc.c:355(ioc_create_icq),节选 */
	icq = kmem_cache_alloc_node(et->icq_cache, GFP_ATOMIC | __GFP_ZERO, q->node);
	if (!icq)
		return NULL;
	/* ... radix_tree_maybe_preload(GFP_ATOMIC);填 icq->ioc/q,初始化链表节点 ... */
	/* lock both q and ioc and try to link @icq */
	spin_lock_irq(&q->queue_lock);
	spin_lock(&ioc->lock);
	if (likely(!radix_tree_insert(&ioc->icq_tree, q->id, icq))) {
		hlist_add_head(&icq->ioc_node, &ioc->icq_list);
		list_add(&icq->q_node, &q->icq_list);
		if (et->ops.init_icq)
			et->ops.init_icq(icq);
	} else {
		/* 竞争失败:释放并查找已存在的那一个 */
	}
	/* ... unlock, radix_tree_preload_end() ... */
	return icq;
```

解释:调用方 `ioc_find_get_icq()`(`block/blk-ioc.c:399`)在提交路径上执行:先确保 `current->io_context` 存在(没有则 `alloc_io_context` 并挂到 task),`get_io_context()`(`block/blk-ioc.c:29`)加引用,再 `ioc_lookup_icq()`(`block/blk-ioc.c:318`)用 `icq_hint` + radix 树在 RCU 读侧查找;找不到才创建。这样 `rq->elv.icq` 在整个请求生命周期内有效,BFQ 用它拿到 `bic->bfqq` 并在 `bfq_finish_request()` 里 `put_io_context()` 归还引用。销毁有两条路:任务退出 `exit_io_context()`(`block/blk-ioc.c:207`)→ `ioc_release_fn()` 在工作队列里按"先 q->queue_lock 再 ioc->lock"的次序逐个 `ioc_destroy_icq()`;调度器退出/切换 `elevator_exit()` → `ioc_clear_queue()`(`block/blk-ioc.c:164`)遍历 `q->icq_list` 销毁全部 icq(触发 `exit_icq`,BFQ 在 `bfq_exit_icq()` 里断开 bfqq 与 bic 的关系)。`ioc_destroy_icq()`(`block/blk-ioc.c:66`)把 slab 指针存进 `__rcu_icq_cache` 后 `kfree_rcu`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 类型/默认 | 作用 | 位置 |
| ---- | ---- | ---- | ---- |
| `MQ_IOSCHED_DEADLINE` | tristate,y | mq-deadline(`block/mq-deadline.o`) | `block/Kconfig.iosched:4` |
| `MQ_IOSCHED_KYBER` | tristate,y | kyber(`block/kyber-iosched.o`) | `block/Kconfig.iosched:10` |
| `IOSCHED_BFQ` | tristate,`select BLK_ICQ` | BFQ(`bfq-iosched.o bfq-wf2q.o bfq-cgroup.o`) | `block/Kconfig.iosched:19`、`block/Makefile:28` |
| `BFQ_GROUP_IOSCHED` | bool,y,依赖 `IOSCHED_BFQ && BLK_CGROUP`,`select BLK_CGROUP_RWSTAT` | BFQ 层级调度(cgroup v1 blkio / v2 io) | `block/Kconfig.iosched:30` |
| `BFQ_CGROUP_DEBUG` | bool | 额外导出 `bfq.io_merged`、`bfq.io_queued`、`bfq.time_recursive`、`bfq.avg_queue_size` 等统计 | `block/Kconfig.iosched:40` |
| `BLK_ICQ` | bool | 启用 `io_cq`(radix 树、`ioc_find_get_icq` 等);mq-deadline/kyber 不依赖 | `block/Kconfig:51` |
| `BLK_DEBUG_FS` | bool | `queue_debugfs_attrs/hctx_debugfs_attrs` 与 `sched/` 目录 | `block/Kconfig:173` |
| `BLK_MQ_F_NO_SCHED_BY_DEFAULT` | 驱动 flag(非 Kconfig) | 注册时默认 none 而非 mq-deadline(本版设置者:null_blk、loop;NVMe 靠多 hw queue 自然得到 none) | `include/linux/blk-mq.h:713`、`drivers/block/loop.c:2068` |

### 5.2 sysfs(`/sys/block/<dev>/queue/`)

| 属性 | 说明 | 实现 |
| ---- | ---- | ---- |
| `scheduler` | 读:可用列表、当前项 `[name]`;写:`none` 或已注册名(自动 `request_module("<name>-iosched")`),`EBUSY` 表示正在切换或磁盘删除中 | `block/blk-sysfs.c:621`,`block/elevator.c:786(elv_iosched_store)`、`:844(elv_iosched_show)` |
| `nr_requests` | 调度器深度;有调度器时上限 `MAX_SCHED_RQ`,写大时先预分配 tags;触发 `depth_updated` | `block/blk-sysfs.c:66(queue_requests_store)` |
| `async_depth` | 异步上限;仅在有调度器时可写 | `block/blk-sysfs.c:145(queue_async_depth_store)` |
| `iosched/read_expire`、`write_expire`、`prio_aging_expire` | mq-deadline 超时,毫秒 | `block/mq-deadline.c:784(deadline_attrs)` |
| `iosched/writes_starved`、`fifo_batch`、`front_merges` | mq-deadline 批处理参数 | 同上 |
| `iosched/read_lat_nsec`、`write_lat_nsec` | kyber 目标延迟(本版只有这两个;文档里的 `target_lat_nsec`/`discard_lat_nsec` 不存在) | `block/kyber-iosched.c:878(kyber_sched_attrs)` |
| `iosched/fifo_expire_sync`、`fifo_expire_async`、`back_seek_max`、`back_seek_penalty`、`slice_idle`、`slice_idle_us`、`max_budget`、`timeout_sync`、`strict_guarantees`、`low_latency` | BFQ 可调项(默认 `fifo_expire` 250/125ms、`slice_idle` 8ms、`timeout_sync` 125ms、`low_latency`=1) | `block/bfq-iosched.c:7575(bfq_attrs)`、`:165`、`:174`、`:204` |

`iosched/` 目录属于 `struct elevator_queue` 的 kobject,切换期间旧目录被 `elv_unregister_queue()` 删除、新目录由 `elv_register_queue()` 创建;读写经 `e->sysfs_lock` 并检查 `ELEVATOR_FLAG_DYING`(`block/elevator.c:411(elv_attr_show)`)。

### 5.3 debugfs(`/sys/kernel/debug/block/<dev>/`)

| 路径 | 内容 | 实现 |
| ---- | ---- | ---- |
| `sched/` | 调度器队列级属性:mq-deadline 的 `read0_fifo_list`…`write2_fifo_list`、`*_next_rq`、`batching`、`starved`、`dispatch`、`owned_by_driver`、`queued`;kyber 的 `{read,write,discard,other}_tokens`;BFQ 未定义 | `block/blk-mq-debugfs.c:722(blk_mq_debugfs_register_sched)`,`block/mq-deadline.c:963(deadline_queue_debugfs_attrs)` |
| `hctxN/sched/` | 每 hw queue 属性:kyber 的 `{read,write,discard,other}_rqs`、`*_waiting`、`cur_domain`、`batching` | `block/blk-mq-debugfs.c:797(blk_mq_debugfs_register_sched_hctx)`,`block/kyber-iosched.c:981(kyber_hctx_debugfs_attrs)` |
| `hctxN/sched_tags`、`sched_tags_bitmap`、`state` | 调度器 tag 池与 `BLK_MQ_S_SCHED_RESTART` 状态位(通用 hctx 属性) | `block/blk-mq-debugfs.c:601(blk_mq_debugfs_hctx_attrs)`、`:165(hctx_state_name)` |

注册/注销入口是 `blk_mq_sched_reg_debugfs()`/`blk_mq_sched_unreg_debugfs()`(`block/blk-mq-sched.c:394`、`:407`),由 `elv_register_queue()`/`elv_unregister_queue()` 调用;列表型文件用 `blk_mq_debugfs_rq_show()`(`block/blk-mq-debugfs.c:298`)逐请求打印 `op/cmd_flags/rq_flags/tag/internal_tag`,细节见 [11-block-misc.md](./11-block-misc.md)。

### 5.4 其他

- 启动参数 `elevator=`:仅打印"已无效,请用 sysfs"警告(`block/elevator.c:897(elevator_setup)`)。
- ioprio:`ionice`/`IOPRIO_PRIO_VALUE` 写入 `task->io_context->ioprio`(`block/blk-ioc.c:244(set_task_ioprio)`),提交时由 `bio_set_ioprio()`(`block/blk-core.c:935`)带入 bio;mq-deadline 只用其 class,BFQ 同时用 level 算权重。详见 [01-block-bdev.md](./01-block-bdev.md)。
- cgroup:`io.bfq.weight`(v2)/`blkio.bfq.weight`(v1)由 `block/bfq-cgroup.c:1265(blkcg_policy_bfq)` 的 cftype 提供,见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)。

## 6. 与其他模块的交互

- **blk-mq 核心**:调度器只通过 `struct elevator_mq_ops` 与 blk-mq 交互;blk-mq 保证 `insert_requests` 在提交上下文、`dispatch_request` 在 `blk_mq_run_dispatch_ops()`(RCU/SRCU 读锁)上下文调用。派发循环、`hctx->dispatch` 残留优先、`BLK_MQ_S_SCHED_RESTART` 的配对屏障(`__blk_mq_sched_restart`,`block/blk-mq-sched.c:31` ↔ `blk_mq_dispatch_rq_list`)都在 [03-block-blk-mq.md](./03-block-blk-mq.md) 讲述的框架内。
- **合并层**:调度器的 `bio_merge`/`request_merge` 复用 [04-block-queue-limits.md](./04-block-queue-limits.md) 介绍的 `blk_mq_sched_try_merge()`、`blk_bio_list_merge()`(`block/blk-merge.c:1113`),并依赖 `q->last_merge` 与合并哈希;`elv_rb_*`/`elv_rqhash_*` 是框架提供给调度器的 rb 树与哈希工具(`block/elevator.c:219(elv_rb_add)`、`:178(elv_rqhash_add)`)。
- **ioprio 与 cgroup**:`include/linux/ioprio.h` 的 `get_current_ioprio()`、`block/blk-ioprio.c` 的 `blkcg_set_ioprio()` 决定 `bio->bi_ioprio`;BFQ 的层级调度构建在 blk-cgroup 的 `blkcg_policy` 之上(`bfq_pd_alloc`/`bfq_pd_offline`,`block/bfq-cgroup.c:512`、`:880`),`bfq_bio_bfqg()`(`block/bfq-cgroup.c:607`)由 bio 的 blkg 决定 bfqq 所属的 `bfq_group`。
- **统计与 wbt**:kyber 与 BFQ 用 `blk_stat_enable_accounting()` 打开 `QUEUE_FLAG_STATS` 以获得 `start_time_ns`/`io_start_time_ns`;BFQ 初始化时置 `QUEUE_FLAG_DISABLE_WBT_DEF` 并 `wbt_disable_default()`(`block/bfq-iosched.c:7351`),因为 BFQ 自己做限深,wbt 的节流会与之冲突,见 [06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)。
- **debugfs/sysfs 基础设施**:`struct elv_fs_entry` 与 `struct blk_mq_debugfs_attr`(`block/blk-mq-debugfs.h:11`)分别落到 kobject/sysfs 与 debugfs,机制见 [../driver/25-sysfs.md](../driver/25-sysfs.md)。
- **与 CPU 调度器的类比**:BFQ 的 `bfq_entity`/`bfq_service_tree`/`vtime`/`weight` 与进程调度器 EEVDF 的 `sched_entity`/`cfs_rq`/`vlag`/`load` 思路相近——都用虚拟时间把"按权重分配服务"变成"选最小虚拟截止时间的实体";差别在于 BFQ 以扇区(预算)为服务单位,并通过 idling、weight raising 等启发式弥补旋转设备的寻道代价。进程调度器见 `../process/05-sched.md`。

## 7. 参考资料

- `Documentation/block/switching-sched.rst`:如何通过 `queue/scheduler` 切换。
- `Documentation/block/deadline-iosched.rst`:mq-deadline 各 tunable 的语义。
- `Documentation/block/kyber-iosched.rst`:kyber 的两个目标延迟 tunable。
- `Documentation/block/bfq-iosched.rst`:BFQ 的设计目标、weight raising 与使用建议。
- `Documentation/block/ioprio.rst`:IOPRIO_CLASS_RT/BE/IDLE 与 `ionice`。
- `Documentation/block/blk-mq.rst`:blk-mq 与调度器、software/hardware queue 的关系。
- 本系列:[00-block-overview.md](./00-block-overview.md)(整体架构)、[03-block-blk-mq.md](./03-block-blk-mq.md)(提交/派发/完成路径)、[04-block-queue-limits.md](./04-block-queue-limits.md)(合并与 `nr_requests`)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)(cgroup IO 控制器与 wbt)、[01-block-bdev.md](./01-block-bdev.md)(gendisk 注册与 ioprio)、[11-block-misc.md](./11-block-misc.md)(debugfs)。
- 其他目录:[../driver/25-sysfs.md](../driver/25-sysfs.md)(sysfs/debugfs 机制)、进程调度器 `../process/05-sched.md`(EEVDF,仅作类比)。
