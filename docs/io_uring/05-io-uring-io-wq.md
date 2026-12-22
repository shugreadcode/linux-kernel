# 05 io-wq:io_uring 的工作线程池

> **对应源码**:`io_uring/io-wq.c`、`io_uring/io-wq.h`、`io_uring/slist.h`、`io_uring/tctx.c`、`io_uring/register.c`、`include/linux/io_uring_types.h`
> **内核版本**:v7.3.9

## 1. 概述

io-wq(io_uring worker pool)是 io_uring 自己的异步执行引擎:当请求无法在提交路径上非阻塞完成(例如普通文件的读写在 `io_issue_sqe` 中返回 `-EAGAIN`),或 SQE 带了 `IOSQE_ASYNC`,`io_uring/io_uring.c:437(io_queue_iowq)` 就把 `io_kiocb` 内嵌的 `struct io_wq_work` 交给 io-wq,由一组**属于同一个进程**的线程(名为 `iou-wrk-<pid>`,用 `kernel/fork.c:2727(create_io_thread)` 以 `CLONE_VM|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD|CLONE_IO` 等标志派生)在可睡眠的进程上下文里执行 `io_uring/io_uring.c:1575(io_wq_submit_work)`。它与 workqueue 的 kworker([../sync/21-workqueue.md](../sync/21-workqueue.md))的根本区别在于:worker 必须能直接访问提交者的地址空间、cred 与 cpuset,所以不能走 `kthread_create` + `kthread_use_mm` 那一套(对比见 [../process/62-kthread.md](../process/62-kthread.md))。

组织方式:每个 task 一个 `struct io_wq`(`include/linux/io_uring_types.h:147` 的 `tctx->io_wq`),内含 `IO_WQ_ACCT_BOUND`/`IO_WQ_ACCT_UNBOUND` 两套独立的 `struct io_wq_acct`,每套各有待办链表 `work_list`、空闲 worker 表 `free_list`、全体 worker 表 `all_list` 以及 `nr_workers`/`max_workers`/`nr_running` 计数;hash 位图 `struct io_wq_hash` 则按 `io_ring_ctx` 共享(`ctx->hash_map`),用于把同一 inode 上的缓冲写串行化。数据面入口是 `io_uring/io-wq.c:1144(io_wq_enqueue)`,worker 主循环是 `io_uring/io-wq.c:769(io_wq_worker)`,创建入口是 `io_uring/tctx.c:16(io_init_wq_offload)` → `io_uring/io-wq.c:1384(io_wq_create)`,控制面是 `io_uring/register.c:299(__io_register_iowq_aff)` 与 `io_uring/register.c:352(io_register_iowq_max_workers)`。

本篇结构:§2 数据结构 → §3 创建、入队、worker 生命周期、hash 串行化、调度器钩子、取消与退出的整体流程 → §4 逐函数走读 → §5 Kconfig/tracepoint → §6 与 task_work、调度器、取消框架的交互及本系列索引。

## 2. 关键数据结构

### 2.1 对象关系图

```mermaid
flowchart LR
    TCTX["struct io_uring_task<br/>(每个 task 一个)<br/>io_wq / task"]
    WQ["struct io_wq<br/>task(拥有者, 持引用) / state / hash / cpu_mask<br/>worker_refs + worker_done / wait / hash_tail[64]"]
    ACCT_B["acct[IO_WQ_ACCT_BOUND]<br/>work_list / lock / free_list / all_list / workers_lock<br/>nr_workers / max_workers / nr_running / flags"]
    ACCT_U["acct[IO_WQ_ACCT_UNBOUND]<br/>(字段同上, max_workers 默认 RLIMIT_NPROC)"]
    WK["struct io_worker<br/>task / wq / acct / flags / cur_work / next_work<br/>nulls_node(free_list) / all_list / create_work / ref"]
    HASH["struct io_wq_hash<br/>(每个 io_ring_ctx 一个, ctx->hash_map)<br/>map(64 个 hash 位) / wait"]
    REQ["struct io_kiocb<br/>.work : struct io_wq_work<br/>list / flags / cancel_seq"]
    TCTX -->|io_wq| WQ
    WQ --> ACCT_B
    WQ --> ACCT_U
    ACCT_B -->|free_list / all_list| WK
    ACCT_U -->|free_list / all_list| WK
    WQ -->|hash| HASH
    ACCT_B -->|work_list| REQ
    WK -->|cur_work / next_work| REQ
    WK -->|task->worker_private| WK
```

### 2.2 结构体一览

| 结构体 / 枚举 | 定义位置 | 作用 |
|---|---|---|
| `struct io_wq` | `io_uring/io-wq.c:120` | 一个 task 的整个线程池 |
| `struct io_wq_acct` | `io_uring/io-wq.c:84` | 一类 worker 的账本(accounting,计数 + 队列),bound/unbound 各一个 |
| `struct io_worker` | `io_uring/io-wq.c:50` | 一个 worker 线程的描述符,与 `task_struct` 一一对应 |
| `struct io_wq_hash` | `io_uring/io-wq.h:25` | 按 ctx 共享的 hash 位图与等待队列 |
| `struct io_wq_work_node` / `io_wq_work_list` | `include/linux/io_uring_types.h:63` | 单链表节点与"带尾指针的单链表",`acct->work_list` 的容器 |
| `struct io_wq_work` | `include/linux/io_uring_types.h:84` | 挂在 io-wq 上的工作项,内嵌于 `io_kiocb->work`(`include/linux/io_uring_types.h:839`) |
| `struct io_wq_data` | `io_uring/io-wq.h:37` | `io_wq_create` 的入参:`hash` + `task` |
| `struct io_cb_cancel_data` | `io_uring/io-wq.c:143` | 取消匹配器:`work_cancel_fn` + `data` + `nr_running`/`nr_pending` + `cancel_all` |
| `enum io_wq_cancel` | `io_uring/io-wq.h:19` | `IO_WQ_CANCEL_OK`(未启动即取消)/`IO_WQ_CANCEL_RUNNING`(已找到并尝试取消)/`IO_WQ_CANCEL_NOTFOUND` |
| `work_cancel_fn` | `io_uring/io-wq.h:64` | `typedef bool (work_cancel_fn)(struct io_wq_work *, void *)`,由 cancel.c 提供的匹配回调 |

### 2.3 `struct io_wq`(`io_uring/io-wq.c:120`)

| 字段 | 含义 |
|---|---|
| `state` | 位域:`IO_WQ_BIT_EXIT`(池正在退出,`io_uring/io-wq.c:39`)、`IO_WQ_BIT_EXIT_ON_IDLE`(空闲即退出,`io_uring/io-wq.c:40`) |
| `hash` | 指向 `ctx->hash_map`;`refcount_t refs` 由 ctx(初值 1)与每个 wq 各持一个引用,归零时 `io_wq_put_hash` 释放 |
| `worker_refs` / `worker_done` | 引用计数:每个 worker、每个挂起的"创建 worker"task_work 各占 1 个,创建时再额外置 1;归零时 `complete(&wq->worker_done)`,退出路径靠它等待 |
| `cpuhp_node` | 挂到 `io_wq_online` 这个 cpuhp state 的实例节点 |
| `task` | 拥有者 task(`get_task_struct` 持引用);创建 worker 的 task_work 都投递到它;退出时置 NULL |
| `acct[IO_WQ_ACCT_NR]` | 两套账本,见 §2.4 |
| `wait` | `wait_queue_entry`,挂在 `hash->wait` 上,回调 `io_wq_hash_wake`(`io_uring/io-wq.c:1365`) |
| `hash_tail[IO_WQ_NR_HASH_BUCKETS]` | 每个 hash 值当前在 `work_list` 上的链尾(64 位系统 64 个桶,`IO_WQ_HASH_ORDER`=6) |
| `cpu_mask` | 允许 worker 运行的 CPU 集合,初值 `cpu_possible_mask`,由 `IORING_REGISTER_IOWQ_AFF` 修改、CPU 热插拔回调增删 |

### 2.4 `struct io_wq_acct`(`io_uring/io-wq.c:84`)与 `IO_WQ_ACCT_*`

| 字段 | 保护 | 含义 |
|---|---|---|
| `workers_lock` | — | 保护 `nr_workers`、`max_workers`、`free_list`、`all_list` 的写侧 |
| `nr_workers` / `max_workers` | `workers_lock` | 当前/上限 worker 数;`io_wq_create_worker` 先占名额(`nr_workers++`)再创建 |
| `nr_running` | atomic | "被计入正在运行"的 worker 数:`IO_WORKER_F_RUNNING` 置位的 worker + 已占名额但尚未启动的创建中的 worker |
| `free_list`(`hlist_nulls_head`) | `workers_lock` 写、RCU 读 | 空闲 worker,`io_acct_activate_free_worker` 在 RCU 读侧遍历 |
| `all_list` | `workers_lock` 写、RCU 读 | 全体 worker,取消/唤醒/热插拔时遍历 |
| `lock` / `work_list` | `lock` | 待办队列,取 work 时必须持有 `lock` |
| `flags` | `lock` | `IO_ACCT_STALLED_BIT`:队列里只剩"正在别处运行的同 hash"work,worker 不必再看队列 |

`IO_WQ_ACCT_BOUND`/`IO_WQ_ACCT_UNBOUND`/`IO_WQ_ACCT_NR` 定义在 `io_uring/io-wq.c:111`,`io_wq_max_workers` 用 `BUILD_BUG_ON` 保证它们与 uapi 的 `IO_WQ_BOUND`/`IO_WQ_UNBOUND`(`include/uapi/linux/io_uring.h:735`)同序。一个 work 归哪套账本由 `io_uring/io-wq.c:185(io_work_get_acct)` 决定:没有 `IO_WQ_WORK_UNBOUND` 就是 bound。要注意本版本 bound/unbound 的差别**只有**两套独立的队列与上限:bound 的 `max_workers` 初值是 `min(sq_entries, 4 * num_online_cpus())`,`unbound` 的是 `RLIMIT_NPROC`;CPU 亲和性对两类 worker 一视同仁(`io_init_new_worker` 与 `io_wq_for_each_worker` 都不区分 acct,见 §3.8)。

### 2.5 `struct io_worker`(`io_uring/io-wq.c:50`)

| 字段 | 含义 |
|---|---|
| `ref`(`refcount_t`)/ `ref_done` | worker 描述符的引用计数;`io_worker_exit` 释放自己的引用后等待 `ref_done`,保证没有任何人还在引用它时才 `kfree_rcu` |
| `flags` | `IO_WORKER_F_UP`(已启动且未退役)、`IO_WORKER_F_RUNNING`(计入 `acct->nr_running`)、`IO_WORKER_F_FREE`(挂在 `free_list` 上),定义在 `io_uring/io-wq.c:32` |
| `task` / `wq` / `acct` | 对应线程、所属池、所属账本 |
| `cur_work` / `next_work` / `lock` | 正在执行的 work 与同 hash 链上的下一个;取消路径在 `lock` 下读取 |
| `create_state` / `create_work` / `init_retries` | "创建 worker"task_work 的状态位(bit 0 = 已排队)、`callback_head`、重试次数 |
| `nulls_node` / `all_list` | 分别挂在 `free_list`、`all_list` 上 |
| `rcu` ∪ `work`(`delayed_work`) | 释放用 RCU 头,或创建失败重试时的延迟工作项(与 `rcu` 复用同一块内存) |

`task_struct` 侧只有两个字段与 io-wq 有关:`worker_private`(`include/linux/sched.h:1131`,指向 `struct io_worker`)与 `PF_IO_WORKER`(`include/linux/sched.h:1802`,由 `kernel/fork.c:2156` 在 `copy_process` 中置位)。`io_uring/io-wq.h:81(io_wq_current_is_worker)` 就是"在进程上下文 + `PF_IO_WORKER` + `worker_private` 非空"三者同时成立。

### 2.6 `struct io_wq_work`、链表与标志

```c
struct io_wq_work_node {            /* include/linux/io_uring_types.h:63 */
	struct io_wq_work_node *next;
};
struct io_wq_work_list {
	struct io_wq_work_node *first;
	struct io_wq_work_node *last;
};
struct io_wq_work {                 /* include/linux/io_uring_types.h:84 */
	struct io_wq_work_node list;
	atomic_t flags;
	/* place it here instead of io_kiocb as it fills padding and saves 4B */
	int cancel_seq;
};
```

- `acct->work_list` 是单向 FIFO,但保留了 `last` 指针以 O(1) 尾插(`io_uring/slist.h:31(wq_list_add_tail)`);删除需要前驱,所以遍历宏 `wq_list_for_each(pos, prv, head)`(`io_uring/slist.h:10`)同时携带前驱;`io_uring/slist.h:44(wq_list_cut)` 把 `[首, last]` 一段整体切下来并令 `last->next = NULL`,这是"一次取走整条 hash 链"的基础;`io_uring/slist.h:82(wq_next_work)` 从 `list.next` 取下一个 work。`io_uring/slist.h:59(wq_stack_add_head)`/`io_uring/slist.h:74(wq_stack_extract)` 的栈操作在 io-wq.c 中不使用,它们服务于 `io_kiocb` 请求缓存的空闲栈(`io_uring/io_uring.c:184` 与 `io_uring/io_uring.h:594`),详见 [03-io-uring-request.md](./03-io-uring-request.md)。
- `flags`(`atomic_t`)低 8 位是 `io_uring/io-wq.h:10` 的标志,高位是 hash 键:

| 标志 | 值 | 含义 | 设置者 |
|---|---|---|---|
| `IO_WQ_WORK_CANCEL` | 1 | 不再执行,直接按取消处理 | `io_run_cancel`、取消路径、`io_wq_submit_work` 的失败分支 |
| `IO_WQ_WORK_HASHED` | 2 | 已 hash,同类串行执行 | `io_uring/io-wq.c:1198(io_wq_hash_work)` |
| `IO_WQ_WORK_UNBOUND` | 4 | 走 unbound 账本 | `io_uring/io_uring.c:361(io_prep_async_work)`,由 opdef 的 `unbound_nonreg_file` 决定 |
| `IO_WQ_WORK_CONCURRENT` | 16 | 入队时即使有 worker 在运行也新开一个 | `io_prep_async_work`,对应 `REQ_F_FORCE_ASYNC`(`IOSQE_ASYNC`) |
| `IO_WQ_HASH_SHIFT` | 24 | bit 24–31 存 `hash_ptr()` 的结果 | `io_wq_hash_work` 用 `atomic_or` 一次性置 `HASHED | bit << 24` |

- `cancel_seq`:用于 `IORING_ASYNC_CANCEL_ALL` 的取消序号匹配,放在这里只是为了填 `io_kiocb` 的 padding;语义归 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)。

## 3. 核心流程

### 3.1 锁与不变量

| 锁 | 保护对象 | 典型持有者 |
|---|---|---|
| `acct->lock`(raw_spinlock) | `work_list`、`acct->flags`、`wq->hash_tail[]` | `io_wq_enqueue` 写侧、`io_worker_handle_work` 读侧、`io_acct_cancel_pending_work` |
| `acct->workers_lock`(raw_spinlock) | `nr_workers`、`max_workers`、`free_list`、`all_list` 的写侧 | `io_wq_create_worker`、`__io_worker_busy/idle`、`io_wq_max_workers` |
| RCU 读侧 | `free_list`、`all_list` 的读侧 | `io_acct_activate_free_worker`、`io_wq_for_each_worker` |
| `worker->lock` | `cur_work`、`next_work` | `__io_assign_current_work`、`io_wq_worker_cancel` |
| `wq->hash->wait.lock`(spinlock,关中断) | `hash->map` 位图与 `hash->wait` 队列,保证清位与唤醒原子 | `io_wait_on_hash`、`io_worker_handle_work` 末尾、`io_wq_exit_workers` |
| `ctx->uring_lock` | `ctx->hash_map` 的创建 | `io_init_wq_offload` |

关键不变量:(1) `nr_workers` 在 `create_io_thread` **之前**就加一,失败再回退(`io_uring/io-wq.c:1017` 的 `fail:` 标签),因此 `max_workers` 是严格上限;(2) `nr_running` 在 `create_io_worker` 前由调用方加一(`io_uring/io-wq.c:346`/`io_uring/io-wq.c:481`),worker 启动时置 `IO_WORKER_F_RUNNING` 与之配对,若最终没创建则由 `create_worker_cb`/`create_worker_cont`/`io_queue_worker_create` 减回;(3) 一个 work 要么在 `work_list` 上、要么是某 worker 的 `cur_work`/`next_work`、要么已经交给 `io_wq_submit_work`,取消路径靠"先查队列再查 worker"覆盖所有状态。

### 3.2 创建链:从 task 第一次使用 io_uring 到线程池就位

```text
__io_uring_add_tctx_node()                 io_uring/tctx.c:145
  └─ io_uring_alloc_task_context()         io_uring/tctx.c:82   (current->io_uring == NULL 时)
       └─ io_init_wq_offload()             io_uring/tctx.c:16
            ├─ 在 ctx->uring_lock 下懒创建 ctx->hash_map (struct io_wq_hash)
            └─ io_wq_create(concurrency, {hash, task})      io_uring/io-wq.c:1384
                 (cpu_mask = cpu_possible_mask; acct[BOUND].max_workers = concurrency;
                  acct[UNBOUND].max_workers = RLIMIT_NPROC; wq->task 持引用; worker_refs = 1)
  └─ 若 ctx->int_flags & IO_RING_F_IOWQ_LIMITS_SET: io_wq_max_workers() 套用 ring 级上限
  └─ io_wq_set_exit_on_idle(tctx->io_wq, false)   io_uring/tctx.c:177
```

此时**一个 worker 都没有**,线程池是惰性的:第一个请求入队时才在提交者上下文里同步创建第一个 worker(`io_wq_enqueue` → `io_wq_create_worker` → `create_io_worker`)。`io_wq_online` 由 `io_uring/io-wq.c:1673(io_wq_init)` 在 `subsys_initcall` 中通过 `cpuhp_setup_state_multi(CPUHP_AP_ONLINE_DYN, ...)` 注册,`_nocalls` 变体表示添加实例时不回调上线函数。

### 3.3 入队:谁来执行这个 work

```mermaid
flowchart TD
    A["io_queue_iowq(req)<br/>io_uring.c:437<br/>须持 ctx->uring_lock, 且 current == tctx->task"] -->|否则| TW["io_req_task_work_add()<br/>转交给 tctx->task 自己做 (io_req_queue_iowq_tw)"]
    A --> P["io_prep_async_link() -> io_prep_async_work()<br/>置 UNBOUND / CONCURRENT / hash"]
    P --> E["io_wq_enqueue(wq, &req->work)<br/>io-wq.c:1144"]
    E -->|EXIT 置位 或 WORK_CANCEL| RC["io_run_cancel(): 置 CANCEL 后直接 io_wq_submit_work -> 失败路径"]
    E --> I["io_wq_insert_work(): 尾插或接在同 hash 链尾; 清 STALLED"]
    I --> F{"io_acct_activate_free_worker()<br/>free_list 上有能 ref 的 worker?"}
    F -->|是| W["wake_up_process(worker)"]
    F -->|否| C{"CONCURRENT 或 nr_running == 0?"}
    C -->|否| X["留在队列, 由正在运行的 worker 回来取"]
    C -->|是| CR["io_wq_create_worker()<br/>nr_workers < max_workers? -> nr_workers++, nr_running++, create_io_worker()"]
    CR -->|失败且 acct->nr_workers == 0| CP["io_acct_cancel_pending_work(): 致命, 取消该 work"]
    CR -->|失败但还有别的 worker| X
```

`io_acct_activate_free_worker`(`io_uring/io-wq.c:299`)并不把 worker 从 `free_list` 摘下来,只是 `wake_up_process`:worker 醒来后自己在 `io_worker_handle_work` 里通过 `__io_worker_busy` 摘除。若某个 free worker 已在退出(`io_worker_get` 失败),就继续找下一个。`nr_running == 0` 这个条件保证"有活干但没人在跑"时一定补人;`IO_WQ_WORK_CONCURRENT` 让 `IOSQE_ASYNC` 请求即使有人在跑也新开一个,以获得真正的并行。

### 3.4 worker 生命周期与数量调节

```mermaid
stateDiagram-v2
    [*] --> Creating: io_wq_create_worker()<br/>nr_workers++ / nr_running++ / worker_refs++
    Creating --> Running: create_io_thread() 成功<br/>io_init_new_worker(): 挂 free_list+all_list, F_UP|F_RUNNING, wake_up_new_task
    Creating --> Retrying: create_io_thread() 失败且可重试<br/>delayed_work -> io_workqueue_create -> task_work -> create_worker_cont
    Creating --> [*]: 失败且不可重试<br/>回退计数; 若 nr_workers==0 则取消全部 pending
    Running --> Running: io_worker_handle_work()<br/>取 work, __io_worker_busy(摘 free_list), 执行整条链
    Running --> Idle: 无 work: __io_worker_idle(挂 free_list)<br/>清 F_RUNNING, nr_running--<br/>schedule_timeout(5s)
    Idle --> Running: 被 wake_up_process 唤醒且 io_acct_run_queue()<br/>io_wq_worker_running(): F_RUNNING, nr_running++
    Idle --> Idle: 超时但 (nr_workers==1 且 CPU 仍在掩码内)
    Idle --> Retiring: 超时且 nr_workers>1 或 CPU 已不在掩码内<br/>或 EXIT_ON_IDLE / EXIT<br/>nr_workers--, 摘 free_list, io_worker_retire()
    Retiring --> Running: retire 发现队列非空且名额未被别人占<br/>nr_workers++ 回滚
    Retiring --> Exiting: io_worker_exit()<br/>取消未决 create task_work, 等 ref 归零<br/>io_wq_dec_running, worker_private=NULL<br/>kfree_rcu, worker_refs--, do_exit(0)
```

三个计数的关系:`nr_workers ≤ max_workers` 是硬上限(`workers_lock` 下比较后自增);`nr_running` 是"能干活的人"的近似值,`io_wq_enqueue` 只在它为 0 时才主动创建;空闲 worker 在 `free_list` 上,超过 `WORKER_IDLE_TIMEOUT`(5 s,`io_uring/io-wq.c:29`)且不是最后一个、或者所在 CPU 已不在允许集合内时退出。调度器钩子(§3.6)在 worker 睡眠时递减 `nr_running`,归零且有积压时通过 task_work 让**拥有者 task**去补人。

### 3.5 hash 串行化:同一 inode 的缓冲写不并行

```text
入队顺序 W1(h=3), W2(h=7), W3(h=3), W4(h=3), W5(无 hash) 后的 acct->work_list (同 hash 物理连续):
    [W1(h=3)] -> [W3(h=3)] -> [W4(h=3)] -> [W2(h=7)] -> [W5]
                              ^hash_tail[3]=W4     ^hash_tail[7]=W2
io_wq_insert_work(W6, h=3): 插到 hash_tail[3]=W4 之后 -> W1 W3 W4 W6(h=3) W2 W5, hash_tail[3]=W6
io_get_next_work(): 首项 W1, test_and_set_bit(3, hash->map) 成功 -> wq_list_cut 掉 [W1..W6] 整段,
                    hash_tail[3]=NULL, 返回 W1; worker 沿 next_work 把 W3/W4/W6 跑完后清 bit 3
                   若 bit 3 已被别的 wq 占用: 记 stall_hash=3, node 跳到 W6 之后继续找非 hash 项 (W5),
                   都没有则置 IO_ACCT_STALLED_BIT, io_wait_on_hash(3) 后睡在 hash->wait 上
```

- hash 的来源:`io_uring/io_uring.c:386` 对常规文件(`def->hash_reg_file`,O_DIRECT 且 `FOP_DIO_PARALLEL_WRITE` 除外)或 `REQ_F_IOPOLL` 请求调用 `io_wq_hash_work(&req->work, file_inode(req->file))`;`hash_ptr`(`include/linux/hash.h:85`)取 6 位。
- `hash->map` 属于 `io_ring_ctx`,所以**共享同一个 ring 的所有 task** 的 worker 之间也串行;`hash_tail[]` 属于 `io_wq`,因为 `work_list` 是每个 wq 自己的。
- 清位在 `io_worker_handle_work` 末尾(`io_uring/io-wq.c:695`):`next_hashed == NULL` 表示链跑完,在 `hash->wait.lock` 下 `clear_bit` 并清 `STALLED`,再 `wake_up(&wq->hash->wait)`;回调 `io_wq_hash_wake` 会对每个置了 `STALLED` 的账本 `test_and_clear_bit` 后唤醒一个 free worker 去重看队列。
- `io_wq_hash_defer`(`io_uring/io-wq.c:440`):worker 即将睡眠时,若它手里的 work 与队列头的下一个 work 同 hash,就不补人——新 worker 只会在 `io_wait_on_hash` 上空等。

### 3.6 调度器钩子:worker 一睡眠就考虑补人

```text
worker 线程 (PF_IO_WORKER, worker_private = io_worker)
  io_wq_submit_work() -> io_issue_sqe() -> 阻塞 (例如 file_read_iter 睡在页上)
    schedule()                                   kernel/sched/core.c:7403
      ├─ sched_submit_work(tsk)                  kernel/sched/core.c:7347
      │     └─ PF_IO_WORKER -> io_wq_worker_sleeping(tsk)     io_uring/io-wq.c:879
      │           清 F_RUNNING; io_wq_dec_running()           io_uring/io-wq.c:463
      │             nr_running 减到 0 且 io_acct_run_queue() 有货 且不 hash_defer:
      │             nr_running++/worker_refs++, io_queue_worker_create() -> task_work_add(wq->task, create_worker_cb, TWA_SIGNAL)
      ├─ __schedule_loop()  ... 真正睡眠 ...
      └─ sched_update_worker(tsk)                kernel/sched/core.c:7384
            └─ io_wq_worker_running(tsk)         io_uring/io-wq.c:861
                  重新置 F_RUNNING, nr_running++

拥有者 task (wq->task) 收到 TWA_SIGNAL 信号, 回到用户态前跑 task_work:
  create_worker_cb()                             io_uring/io-wq.c:358
    ├─ 先试 io_acct_activate_free_worker(): 唤醒一个空闲 worker
    └─ 否则 nr_workers < max_workers 时 nr_workers++ 并 create_io_worker(); 都不行则归还预约
```

设计要点:`io_wq_worker_sleeping` 只做计数与"预约",真正的 `create_io_thread` 发生在拥有者 task 的上下文(task_work),这样 exec/exit 时能用 `task_work_cancel_match` 把未决的创建请求一并取消(§3.7)。worker 自己主动睡眠(`io_wq_worker` 的 `schedule_timeout`)前会**手动**清 `F_RUNNING`、减 `nr_running`(`io_uring/io-wq.c:830`),再看一次队列:这样 `io_wq_enqueue` 不会把新 work 交给一个"已经准备睡"的 worker 而不补人;醒来后若又有活,`io_wq_worker_running(current)` 把状态补回来。`IO_WORKER_F_UP` 清掉后(退役中)两个钩子都变成空操作。`io_uring/io-wq.c:202(io_wq_worker_stopped)` 供 `io_wq_submit_work` 在 IOPOLL 重试循环里检查池是否正在退出。

### 3.7 取消与退出

- **取消单个/一批 work**:`io_wq_cancel_cb(wq, fn, data, cancel_all)`(`io_uring/io-wq.c:1328`)先 `io_wq_cancel_pending_work` 遍历两套账本的 `work_list`,命中就 `io_wq_remove_pending` 摘下并 `io_run_cancel` 直接走失败路径(返回 `IO_WQ_CANCEL_OK`,"如新返回",不会再有 CQE);再 `io_wq_cancel_running_work` 遍历每个 worker 的 `cur_work`/`next_work`,命中则置 `IO_WQ_WORK_CANCEL`,对 `cur_work` 还用 `__set_notify_signal`(`include/linux/sched/signal.h:361`,置 `TIF_NOTIFY_SIGNAL` 并 `wake_up_state(TASK_INTERRUPTIBLE)`)打断其阻塞等待(返回 `IO_WQ_CANCEL_RUNNING`:请求仍由 worker 侧走完成路径,最终错误码取决于 opcode 与打断时机,归 §14)。`cancel_all` 为真时两步都做。调用方:`io_uring/cancel.c:87(io_async_cancel_one)`(`IORING_OP_ASYNC_CANCEL`,匹配器 `io_cancel_cb`)、`io_uring/cancel.c:511(io_uring_try_cancel_iowq)`(ring 退出,匹配器 `io_cancel_ctx_cb`)、`io_uring/cancel.c:563` 处的 `io_uring/cancel.c:537(io_uring_try_cancel_requests)`(task 退出/exec,匹配器 `io_cancel_task_cb`)。
- **退出**:`io_uring/cancel.c:619` 在 `io_uring_cancel_generic` 开头调用 `io_wq_exit_start`(置 `EXIT` + 取消创建用的 task_work),循环取消直到无在途请求后 `io_uring_clean_tctx` → `io_wq_put_and_exit` → `io_wq_exit_workers`(唤醒全部 worker、放下初始引用、等待 `worker_done`)→ `io_wq_destroy`(摘 cpuhp 实例、取消残余 pending、释放)。`do_exit` 的入口是 `kernel/exit.c:926` 的 `io_uring_files_cancel`,exec 的入口是 `fs/exec.c:1168` 的 `io_uring_task_cancel`。
- **空闲即退**:`io_uring_del_tctx_node` 在最后一个 ring 被注销时 `io_wq_set_exit_on_idle(wq, true)`(`io_uring/tctx.c:244`),让空闲 worker 在下一次醒来时退出;再次使用 io_uring 时 `io_uring/tctx.c:177` 关闭它。`tctx->io_wq` 本身保留,直到 task 退出。

### 3.8 CPU 亲和性与上限

- `io_init_new_worker` 对每个新 worker 调用 `io_wq_worker_cpus`(`io_uring/io-wq.c:747`):取 cpuset 允许的 CPU,与 `wq->cpu_mask` 有交集就取交集,否则用 cpuset 的;`alloc_cpumask_var` 失败则沿用创建者的亲和性。
- 运行中只影响**新** worker 与空闲超时判定:5 s 超时后 `io_wq_worker_off_cpus`(`io_uring/io-wq.c:756`)检查当前 CPU 是否还在允许集合内,不在则退出(`exit_mask`);`io_wq_cpu_affinity` 与热插拔回调只改 `cpu_mask`,不调用 `set_cpus_allowed_ptr`。
- CPU 上下线:`io_wq_cpu_online`/`io_wq_cpu_offline`(`io_uring/io-wq.c:1592`/`io_uring/io-wq.c:1599`)→ `__io_wq_cpu_online` → 对每个 worker 执行 `io_wq_worker_affinity`,在 `cpu_mask` 上置位/清位该 CPU。
- `io_wq_max_workers`(`io_uring/io-wq.c:1637`):新值超过 `RLIMIT_NPROC` 的被截断;0 表示只查询;返回旧值。`io_register_iowq_max_workers` 还把值存进 `ctx->iowq_limits[2]` 并置 `IO_RING_F_IOWQ_LIMITS_SET`(`include/linux/io_uring_types.h:327`),之后新加入该 ring 的 task 在 `__io_uring_add_tctx_node` 中自动套用,并且会传播到 `ctx->tctx_list` 上的所有 task(`io_uring/register.c:420`)。

### 3.9 与旧版本的差异

以下只列本树中核实到的事实,阅读旧资料(5.15/6.x 文章)时需注意:

- 旧版的 per-node 结构 `struct io_wqe`/`io_wqe_node`、`io_wqe_enqueue`/`io_wqe_worker` 在本树中不存在(`rg` 无命中);现在的层次是 `io_wq` → `io_wq_acct[2]` → `io_worker`,`wq_list` 直接挂在 `acct` 上。
- `io_wq_create` 不再按 `CAP_SYS_ADMIN` 分流到 `kthread_create`:整个 `io-wq.c` 中没有 `kthread`/`capable` 调用,所有 worker 都由 `kernel/fork.c:2727(create_io_thread)` 派生为拥有者进程的线程;`IORING_SETUP_ATTACH_WQ` 在本版本只用于 SQPOLL 的 `io_sq_data` 共享(`io_uring/sqpoll.c:164`),与 io-wq 无关。
- `struct io_wq_data`(`io_uring/io-wq.h:37`)只剩 `hash` 与 `task` 两个字段,旧资料里的 `io_wq_data.do_work/free_work` 回调在本树 `rg` 无命中:`io_worker_handle_work` 直接调用 `io_uring.c` 中的 `io_wq_submit_work`/`io_wq_put_work`/`io_wq_free_work`,io-wq 与 `io_kiocb` 的耦合更紧,io-wq 不再是可独立复用的通用线程池。
- 旧资料里用于在睡眠钩子中反查 worker 的 `wq->worker_list` 在本树不存在,现在由 `task_struct->worker_private` 直接定位;`io_wq_current_is_worker` 用 `PF_IO_WORKER` 判定。
- bound 与 unbound 的区别只剩两套计数/队列(§2.4),所有 worker 都按同一个 `cpu_mask` 设亲和性;旧资料中"unbound worker 不绑 CPU、bound worker 绑到某个 node/CPU"的描述不适用于本树。
- `io_uring/fdinfo.c` 中没有任何 iowq 相关输出;io-wq 的状态只能通过 `/proc/<pid>/task/` 下的 `iou-wrk-*` 线程名与 §5 的 tracepoint 观察。

## 4. 关键代码走读

### 4.1 `io_uring/tctx.c:16(io_init_wq_offload)` —— 懒创建共享 hash,并决定 bound 上限

```c
	mutex_lock(&ctx->uring_lock);
	hash = ctx->hash_map;
	if (!hash) {
		hash = kzalloc_obj(*hash);
		/* ... 失败返回 ERR_PTR(-ENOMEM) ... */
		refcount_set(&hash->refs, 1);
		init_waitqueue_head(&hash->wait);
		ctx->hash_map = hash;
	}
	mutex_unlock(&ctx->uring_lock);
	data.hash = hash;
	data.task = task;
	/* Do QD, or 4 * CPUS, whatever is smallest */
	concurrency = min(ctx->sq_entries, 4 * num_online_cpus());
	return io_wq_create(concurrency, &data);
```

调用者 `io_uring/tctx.c:82(io_uring_alloc_task_context)` 已处于进程上下文(提交路径或 `io_ringfd_register`),这里只拿 `uring_lock` 保护 `hash_map` 的创建;hash 的第一个引用归 ctx,`io_ring_ctx_free` 在 `io_uring/io_uring.c:2296` 放下。bound 上限取"SQ 深度与 4 倍 CPU 数的较小者":SQ 越深,允许并行执行常规文件 I/O 的 worker 越多,但不超过 4×CPU。

### 4.2 `io_uring/io-wq.c:1384(io_wq_create)` —— 初始化两套账本,初值不创建任何 worker

```c
	wq = kzalloc_obj(struct io_wq);
	if (!wq)
		return ERR_PTR(-ENOMEM);
	refcount_inc(&data->hash->refs);
	wq->hash = data->hash;
	cpumask_copy(wq->cpu_mask, cpu_possible_mask);   /* 先 alloc_cpumask_var */
	wq->acct[IO_WQ_ACCT_BOUND].max_workers = bounded;
	wq->acct[IO_WQ_ACCT_UNBOUND].max_workers =
				task_rlimit(current, RLIMIT_NPROC);
	INIT_LIST_HEAD(&wq->wait.entry);
	wq->wait.func = io_wq_hash_wake;
	for (i = 0; i < IO_WQ_ACCT_NR; i++) {
		struct io_wq_acct *acct = &wq->acct[i];
		atomic_set(&acct->nr_running, 0);
		raw_spin_lock_init(&acct->workers_lock);
		INIT_HLIST_NULLS_HEAD(&acct->free_list, 0);
		INIT_LIST_HEAD(&acct->all_list);
		INIT_WQ_LIST(&acct->work_list);
		raw_spin_lock_init(&acct->lock);
	}
	wq->task = get_task_struct(data->task);
	atomic_set(&wq->worker_refs, 1);
	init_completion(&wq->worker_done);
	ret = cpuhp_state_add_instance_nocalls(io_wq_online, &wq->cpuhp_node);
```

输入:`bounded` 不能为 0(`WARN_ON_ONCE`),`data->task` 是即将成为 `wq->task` 的 task。返回 `struct io_wq *` 或 `ERR_PTR`;失败路径释放 cpumask、放下 hash 引用、`kfree(wq)`。`unbound` 上限取**当前 task**的 `RLIMIT_NPROC`,与 `create_io_thread` 走 `copy_process` 时的线程数限制(`kernel/fork.c:2186`)一致。`worker_refs` 的初值 1 由 `io_wq_exit_workers` 放下。

### 4.3 `io_uring/io-wq.c:1008(create_io_worker)` —— 分配 `io_worker` 并派生线程,失败可延迟重试

```c
	__set_current_state(TASK_RUNNING);
	worker = kzalloc_obj(*worker);
	if (!worker) {
fail:
		atomic_dec(&acct->nr_running);
		raw_spin_lock(&acct->workers_lock);
		acct->nr_workers--;
		raw_spin_unlock(&acct->workers_lock);
		io_worker_ref_put(wq);
		return false;
	}
	refcount_set(&worker->ref, 1);
	worker->wq = wq;
	worker->acct = acct;
	raw_spin_lock_init(&worker->lock);
	init_completion(&worker->ref_done);

	tsk = create_io_thread(io_wq_worker, worker, NUMA_NO_NODE);
	if (!IS_ERR(tsk)) {
		io_init_new_worker(wq, acct, worker, tsk);
	} else if (!io_should_retry_thread(worker, PTR_ERR(tsk))) {
		kfree(worker);
		goto fail;
	} else {
		INIT_DELAYED_WORK(&worker->work, io_workqueue_create);
		queue_create_worker_retry(worker);
	}
	return true;
```

前置条件:仅有的两个调用方 `io_wq_create_worker` 与 `create_worker_cb` 都已经 `nr_workers++`、`nr_running++`、`worker_refs++`,本函数只负责"把它们兑现成一个线程"。返回 `true` 表示名额已被占用(线程已建或正在重试),`false` 表示名额已回退。开头的 `__set_current_state(TASK_RUNNING)` 推测是防御性的:确保调用者(可能是状态仍为 `TASK_INTERRUPTIBLE` 的 worker 或正要睡眠的拥有者 task)以 RUNNING 状态进入 `copy_process`。`io_should_retry_thread`(`io_uring/io-wq.c:921`):有致命信号时不再重试;`-EAGAIN` 最多重试 `WORKER_INIT_LIMIT`(3)次;`-ERESTART*` 总是重试。重试通过 `delayed_work` 延迟 `5*retries` 毫秒后走 `io_workqueue_create`。

### 4.4 `io_uring/io-wq.c:894(io_init_new_worker)` —— 绑定 task 与 worker,设亲和性,挂到 free_list 后唤醒

```c
	tsk->worker_private = worker;
	worker->task = tsk;
	/* Without a mask, the worker keeps its creator's CPUs. */
	if (alloc_cpumask_var(&cpus, GFP_KERNEL)) {
		io_wq_worker_cpus(wq, tsk, cpus);
		set_cpus_allowed_ptr(tsk, cpus);
		free_cpumask_var(cpus);
	}

	raw_spin_lock(&acct->workers_lock);
	hlist_nulls_add_head_rcu(&worker->nulls_node, &acct->free_list);
	list_add_tail_rcu(&worker->all_list, &acct->all_list);
	set_bit(IO_WORKER_F_FREE, &worker->flags);
	raw_spin_unlock(&acct->workers_lock);
	wake_up_new_task(tsk);
```

新线程一创建就被当作"空闲 worker"挂到 `free_list` 头部,这样 `io_acct_activate_free_worker` 能找到它;它自己在 `io_wq_worker` 中置 `F_UP|F_RUNNING` 后开始取活。`wake_up_new_task`(`kernel/sched/core.c:4978`)之前完成所有初始化,因此 worker 侧不需要额外同步。`create_worker_cont` 走的是同一个函数。

### 4.5 `io_uring/io-wq.c:1144(io_wq_enqueue)` —— 入队主入口:退出/取消判断、挑 worker、必要时创建

```c
	unsigned int work_flags = atomic_read(&work->flags);
	struct io_wq_acct *acct = io_work_get_acct(wq, work_flags);
	/* match = { .fn = io_wq_work_match_item, .data = work } */
	if (test_bit(IO_WQ_BIT_EXIT, &wq->state) ||
	    (work_flags & IO_WQ_WORK_CANCEL)) {
		io_run_cancel(work, wq);
		return;
	}
	raw_spin_lock(&acct->lock);
	io_wq_insert_work(wq, acct, work, work_flags);
	clear_bit(IO_ACCT_STALLED_BIT, &acct->flags);
	raw_spin_unlock(&acct->lock);
	rcu_read_lock();
	do_create = !io_acct_activate_free_worker(acct);
	rcu_read_unlock();
	if (do_create && ((work_flags & IO_WQ_WORK_CONCURRENT) ||
	    !atomic_read(&acct->nr_running))) {
		did_create = io_wq_create_worker(wq, acct);
		if (likely(did_create))
			return;
		raw_spin_lock(&acct->workers_lock);
		if (acct->nr_workers) {
			raw_spin_unlock(&acct->workers_lock);
			return;
		}
		raw_spin_unlock(&acct->workers_lock);
		io_acct_cancel_pending_work(wq, acct, &match);	/* 致命: 第一个 worker 都建不出来 */
	}
```

无返回值。三个分支:(1) 池在退出或 work 已标 `CANCEL`:在**调用者上下文**直接 `io_run_cancel`(置 `CANCEL` 后 `io_wq_submit_work` → `io_req_task_queue_fail(-ECANCELED)`),避免再创建 worker;(2) 入队后先找空闲 worker;(3) 找不到且(`CONCURRENT` 或 `nr_running == 0`)就 `io_wq_create_worker`(`io_uring/io-wq.c:330`):`max_workers == 0` 时 `pr_warn_once` 提示"未配置 unbound",名额满时直接返回 `true`(交给现有 worker),否则占名额并 `create_io_worker`。只有"一个 worker 都建不出来"(`nr_workers == 0`)才视为致命错误,取消刚入队的这个 work。

### 4.6 `io_uring/io-wq.c:1118(io_wq_insert_work)` —— 非 hash 尾插,hash 接在同 hash 链尾

```c
	hash = __io_get_work_hash(work_flags);
	tail = wq->hash_tail[hash];
	wq->hash_tail[hash] = work;
	if (!tail)
		goto append;            /* append: wq_list_add_tail(&work->list, &acct->work_list) */

	wq_list_add_after(&work->list, &tail->list, &acct->work_list);
```

持 `acct->lock`。`hash_tail[hash]` 为空说明该 hash 当前没有在队列上的链(可能正在被某个 worker 执行),直接尾插;否则用 `io_uring/slist.h:19(wq_list_add_after)` 插到旧尾之后,保证同 hash 的 work 在链表上**物理连续**——这是 `io_get_next_work` 能一次 `wq_list_cut` 整条链、且取消时 `io_wq_remove_pending` 能正确回退 `hash_tail` 的前提。

### 4.7 `io_uring/io-wq.c:769(io_wq_worker)` —— worker 主循环:取活、空闲、超时退出、信号处理

```c
	set_mask_bits(&worker->flags, 0,
		      BIT(IO_WORKER_F_UP) | BIT(IO_WORKER_F_RUNNING));
	snprintf(buf, sizeof(buf), "iou-wrk-%d", wq->task->pid);
	set_task_comm(current, buf);
	while (!test_bit(IO_WQ_BIT_EXIT, &wq->state)) {
		set_current_state(TASK_INTERRUPTIBLE);
		while (io_acct_run_queue(acct))	/* 有活则带着 acct->lock 返回 */
			io_worker_handle_work(acct, worker);
		raw_spin_lock(&acct->workers_lock);
		if (((last_timeout && (exit_mask || acct->nr_workers > 1)) ||
		     test_bit(IO_WQ_BIT_EXIT_ON_IDLE, &wq->state)) &&
		    !test_bit(0, &worker->create_state)) {
			acct->nr_workers--;
			if (test_and_clear_bit(IO_WORKER_F_FREE, &worker->flags))
				hlist_nulls_del_init_rcu(&worker->nulls_node);
			raw_spin_unlock(&acct->workers_lock);
			__set_current_state(TASK_RUNNING);
			if (io_worker_retire(acct, worker))
				break;
			last_timeout = false;
			continue;
		}
		last_timeout = false;
		__io_worker_idle(acct, worker);	/* 挂回 free_list */
		raw_spin_unlock(&acct->workers_lock);
		if (io_run_task_work())
			continue;
		/* ... 下方: 清 F_RUNNING、减 nr_running、再查队列、schedule_timeout, 见下 ... */
```

```c
		clear_bit(IO_WORKER_F_RUNNING, &worker->flags);
		atomic_dec(&acct->nr_running);
		if (io_acct_run_queue(acct)) {
			io_wq_worker_running(current);
			io_worker_handle_work(acct, worker);
			continue;
		}
		ret = schedule_timeout(WORKER_IDLE_TIMEOUT);
		if (signal_pending(current)) {
			struct ksignal ksig;

			if (!get_signal(&ksig))	/* 仅 TIF_NOTIFY_SIGNAL 之类, 继续循环 */
				continue;
			break;			/* 真信号 (SIGKILL): 整个线程组要退出 */
		}
		if (!ret) {			/* 5s 超时 */
			last_timeout = true;
			exit_mask = io_wq_worker_off_cpus(wq);
		}
	}

	if (test_bit(IO_WQ_BIT_EXIT, &wq->state) && io_acct_run_queue(acct))
		io_worker_handle_work(acct, worker);
	io_worker_exit(worker);
```

- 退出条件只有三个:`IO_WQ_BIT_EXIT`;`get_signal` 返回真(worker 的信号屏蔽只放行 `SIGKILL`/`SIGSTOP`,见 `kernel/fork.c:2153`,`SIGKILL` 意味着整个线程组要死);超时且不是最后一个 worker 或 CPU 已不在掩码内。在没有亲和性变化(`exit_mask` 为假)时,`acct->nr_workers > 1` 保证每个账本至少留一个 worker,避免每次空闲后都要重建。
- `IO_WQ_BIT_EXIT_ON_IDLE` 由 `io_wq_set_exit_on_idle` 置位,并先用 `io_wq_worker_wake` 给所有 worker 发 `notify` 信号让它们尽快回到循环顶部。
- `!test_bit(0, &worker->create_state)`:还有未决的"替我创建"task_work 时不退出,因为它被计在 `nr_running` 里,别人指望它。
- 循环因 `EXIT` 退出后若队列里还有活(`io_acct_run_queue`),再调一次 `io_worker_handle_work`:此时 `do_kill` 为真,unbound work 被标 `CANCEL`,bound work 通过 `set_notify_signal(current)` 让自身的阻塞调用被 `signal_pending` 打断而尽快收尾(§4.9),然后才 `io_worker_exit`。
- 信号处理:`__set_notify_signal` 只置 `TIF_NOTIFY_SIGNAL`,不进 `get_signal` 的真信号分支,所以不会误退出。

### 4.8 `io_uring/io-wq.c:529(io_get_next_work)` —— 优先取非 hash 项;hash 项整链取;其余则停等

```c
	wq_list_for_each(node, prev, &acct->work_list) {
		work = container_of(node, struct io_wq_work, list);
		work_flags = atomic_read(&work->flags);
		if (!__io_wq_is_hashed(work_flags)) {	/* not hashed, can run anytime */
			wq_list_del(&acct->work_list, node, prev);
			return work;
		}
		hash = __io_get_work_hash(work_flags);
		tail = wq->hash_tail[hash];	/* all items with this hash lie in [work, tail] */
		if (!test_and_set_bit(hash, &wq->hash->map)) {	/* can run if not already running */
			wq->hash_tail[hash] = NULL;
			wq_list_cut(&acct->work_list, &tail->list, prev);
			return work;
		}
		if (stall_hash == -1U)
			stall_hash = hash;
		node = &tail->list;	/* fast forward, for-each will fix up @prev */
	}
	if (stall_hash != -1U) {
		set_bit(IO_ACCT_STALLED_BIT, &acct->flags);
		raw_spin_unlock(&acct->lock);
		unstalled = io_wait_on_hash(wq, stall_hash);
		raw_spin_lock(&acct->lock);
		if (unstalled) {
			clear_bit(IO_ACCT_STALLED_BIT, &acct->flags);
			if (wq_has_sleeper(&wq->hash->wait))
				wake_up(&wq->hash->wait);
		}
	}
	return NULL;
```

持 `acct->lock` 进入,返回时仍持锁(中间可能短暂放锁)。遍历顺序即优先级:先遇到的非 hash 项立即返回;遇到 hash 项则 `test_and_set_bit` 抢该 hash 的"运行权",抢到就连同 `[work, hash_tail[hash]]` 整段切走,并把 `hash_tail[hash]` 置空;抢不到就把 `node` 跳到链尾继续找后面的项。若只遇到被占用的 hash,则置 `STALLED`、把自己挂到 `hash->wait` 上(`io_wait_on_hash`:先挂再检查位,位已清则立刻返回 `true`),返回 NULL 让 worker 去睡。`STALLED` 让 `io_acct_run_queue` 对该账本直接返回假,避免每次睡眠/唤醒都重新扫一遍注定取不到的队列。

### 4.9 `io_uring/io-wq.c:612(io_worker_handle_work)` —— 执行整条 hash 链/链接链,结束后清 hash 位并唤醒

```c
	do {
		work = io_get_next_work(acct, wq);
		if (work)
			/* 让取消路径在解锁后也能看到它 */
			__io_assign_current_work(worker, work);
		raw_spin_unlock(&acct->lock);
		if (!work)
			break;
		__io_worker_busy(acct, worker);		/* 从 free_list 摘除 */
		io_assign_current_work(worker, work);
		__set_current_state(TASK_RUNNING);

		/* handle a whole dependent link */
		do {
			/* ... 内层循环, 见下 ... */
		} while (work);
		if (!__io_acct_run_queue(acct))
			break;
		raw_spin_lock(&acct->lock);
	} while (1);
```

```c
			bool do_kill = test_bit(IO_WQ_BIT_EXIT, &wq->state);
			struct io_wq_work *next_hashed, *linked, *done = work;
			/* ... work_flags = atomic_read(&work->flags); hash = hashed ? key : -1U ... */
			next_hashed = wq_next_work(work);
			if (do_kill && (work_flags & IO_WQ_WORK_UNBOUND))
				atomic_or(IO_WQ_WORK_CANCEL, &work->flags);
			else if (do_kill)
				set_notify_signal(current);
			req = container_of(work, struct io_kiocb, work);
			kcov_remote_start_common(req->ctx->kcov_handle);
			io_wq_submit_work(work);
			kcov_remote_stop();
			io_assign_current_work(worker, NULL);
			last = io_wq_put_work(work, &linked);
			work = next_hashed;
			/* ... 若 next 为空而 linked 不带 hash, 就地继续执行 linked ... */
			io_assign_current_work(worker, work);
			if (linked)
				io_wq_enqueue(wq, linked);
			if (last)
				io_wq_free_work(done);
			if (hash != -1U && !next_hashed) {
				/* serialize hash clear with wake_up() */
				spin_lock_irq(&wq->hash->wait.lock);
				clear_bit(hash, &wq->hash->map);
				clear_bit(IO_ACCT_STALLED_BIT, &acct->flags);
				spin_unlock_irq(&wq->hash->wait.lock);
				if (wq_has_sleeper(&wq->hash->wait))
					wake_up(&wq->hash->wait);
			}
```

外层循环:持锁取 work → 解锁 → 执行 → 无锁地再查队列(`__io_acct_run_queue` 只读 `flags` 与 `first`),有则加锁重来。内层循环处理"一条链":hash 链(同 inode 的多个请求)与 `io_wq_put_work` 返回的 `linked`(请求链接的下一个,见 [03-io-uring-request.md](./03-io-uring-request.md))在同一个 worker 上顺序执行;`linked` 若也带 hash 则不能就地执行,重新 `io_wq_enqueue` 让它排到对应链上。`cur_work` 的赋值顺序很讲究:先把下一个设成 `cur_work` 再 `io_wq_free_work(done)`,保证取消者不会拿到一个已释放的 work。退出时(`do_kill`):unbound work 直接标 `CANCEL`,由 `io_wq_submit_work` 开头的检查走失败路径;bound work 只对 worker 自己 `set_notify_signal`,让当前阻塞调用被 `signal_pending` 打断(`signal_pending` 同时看 `TIF_SIGPENDING` 与 `TIF_NOTIFY_SIGNAL`),后续由 `io_wq_submit_work` 的循环收尾。`io_assign_current_work` 在切到新 work 前先 `io_run_task_work()` + `cond_resched()`,给调度器与 task_work(包括替自己创建 worker 的 task_work)运行机会。

### 4.10 `io_uring/io-wq.c:463(io_wq_dec_running)` —— worker 睡眠/退出时递减计数,归零且有积压则预约创建

```c
	if (!test_bit(IO_WORKER_F_UP, &worker->flags))
		return;

	if (!atomic_dec_and_test(&acct->nr_running))
		return;
	if (!io_acct_run_queue(acct))
		return;
	if (worker->cur_work && io_wq_hash_defer(worker->cur_work, acct)) {
		raw_spin_unlock(&acct->lock);
		return;
	}

	raw_spin_unlock(&acct->lock);
	atomic_inc(&acct->nr_running);
	atomic_inc(&wq->worker_refs);
	io_queue_worker_create(worker, acct, create_worker_cb);
```

调用者只有两处:`io_wq_worker_sleeping`(经 `schedule()` 入口的 `sched_submit_work`,此时任务已被标记为即将睡眠)与 `io_worker_exit`;因此本函数虽然运行在进程上下文,却只能用 raw spinlock 与 atomic,不能睡眠。递减到 0 且队列非空:先在锁下用 `io_wq_hash_defer` 排除"下一个 work 与我正在跑的同 hash"的情况(新 worker 只会停等),否则把 `nr_running`/`worker_refs` 加回去作为"预约",交给 `io_queue_worker_create`。

### 4.11 `io_uring/io-wq.c:394(io_queue_worker_create)` —— 用 worker 自己的 `create_work` 向拥有者 task 投递一个 task_work

```c
	if (test_bit(IO_WQ_BIT_EXIT, &wq->state))
		goto fail;
	if (!io_worker_get(worker))
		goto fail;
	/* create_state bit 0: 每个 worker 同时只允许一个创建请求 */
	if (test_bit(0, &worker->create_state) ||
	    test_and_set_bit_lock(0, &worker->create_state))
		goto fail_release;

	atomic_inc(&wq->worker_refs);
	init_task_work(&worker->create_work, func);
	if (!task_work_add(wq->task, &worker->create_work, TWA_SIGNAL)) {
		if (test_bit(IO_WQ_BIT_EXIT, &wq->state))	/* 投递后再查一次 EXIT */
			io_wq_cancel_tw_create(wq);
		io_worker_ref_put(wq);
		return true;
	}
	io_worker_ref_put(wq);
	clear_bit_unlock(0, &worker->create_state);
fail_release:
	io_worker_release(worker);
fail:
	atomic_dec(&acct->nr_running);
	io_worker_ref_put(wq);
	return false;
```

输入的 `func` 决定第二步做什么:`create_worker_cb`(从 `io_wq_dec_running` 来,先找空闲再创建)或 `create_worker_cont`(重试路径,直接 `create_io_thread`)。`task_work_add` 到 `wq->task` 而不是当前 worker,原因见 §3.6;`TWA_SIGNAL` 让拥有者 task 即便在睡眠中也会被 `TIF_NOTIFY_SIGNAL` 唤醒去跑 task_work。返回 `true` 表示预约成功(计数保持增加,由回调或 `io_worker_cancel_cb` 归还),`false` 表示全部回退。`worker->ref` 的作用是保证 task_work 排队期间 `io_worker` 不会被释放。

### 4.12 `io_uring/io-wq.c:358(create_worker_cb)` —— 拥有者 task 上下文里兑现"预约":唤醒空闲或创建新线程

```c
	worker = container_of(cb, struct io_worker, create_work);
	wq = worker->wq;
	acct = worker->acct;

	rcu_read_lock();
	activated_free_worker = io_acct_activate_free_worker(acct);
	rcu_read_unlock();
	if (activated_free_worker)
		goto no_need_create;

	raw_spin_lock(&acct->workers_lock);
	if (acct->nr_workers < acct->max_workers) {
		acct->nr_workers++;
		do_create = true;
	}
	raw_spin_unlock(&acct->workers_lock);
	if (do_create) {
		create_io_worker(wq, acct);
	} else {
no_need_create:
		atomic_dec(&acct->nr_running);
		io_worker_ref_put(wq);
	}
	clear_bit_unlock(0, &worker->create_state);
	io_worker_release(worker);
```

运行在 `wq->task` 的 task_work 中(`io_run_task_work` 在返回用户态、`io_uring_enter`、等待 CQE 等处触发)。因为从预约到真正执行之间可能有 worker 空闲下来,所以先再找一次空闲 worker;找到就不创建并把预约归还。`create_state` 的 bit 0 用 `test_and_set_bit_lock`/`clear_bit_unlock` 配对,让 `io_queue_worker_create` 与 `io_wq_cancel_tw_create` 能无锁地判断该 task_work 是否仍有效。

### 4.13 `io_uring/io-wq.c:861(io_wq_worker_running)` / `io_uring/io-wq.c:879(io_wq_worker_sleeping)` —— 调度器进入/离开睡眠时的计数开关

```c
void io_wq_worker_sleeping(struct task_struct *tsk)
{
	struct io_worker *worker = tsk->worker_private;

	if (!worker)
		return;
	if (!test_bit(IO_WORKER_F_UP, &worker->flags))
		return;
	if (!test_bit(IO_WORKER_F_RUNNING, &worker->flags))
		return;

	clear_bit(IO_WORKER_F_RUNNING, &worker->flags);
	io_wq_dec_running(worker);
}
```

`io_wq_worker_running` 是它的镜像:同样的三道检查后 `set_bit(IO_WORKER_F_RUNNING)` 并 `io_wq_inc_running`。调用点在 `kernel/sched/core.c:7365`(`sched_submit_work`,`schedule()` 入口)与 `kernel/sched/core.c:7384`(`sched_update_worker`,`schedule()` 出口与 `rt_mutex_post_schedule`)。`RUNNING` 位是幂等的:主动睡眠前 worker 已手动清掉它,`sleeping` 钩子就成了空操作;被唤醒后 `running` 钩子重新置位并 `nr_running++`。这样 `nr_running` 近似等于"此刻没在睡眠的 worker 数",`io_wq_enqueue` 用它判断是否需要补人。`io_wq_worker_stopped`(`io_uring/io-wq.c:202`)也借助 `worker_private` 找到所属 `io_wq`。

### 4.14 `io_uring/io-wq.c:1328(io_wq_cancel_cb)` —— 先清队列,再打断正在运行的

```c
	struct io_cb_cancel_data match = {
		.fn		= cancel,
		.data		= data,
		.cancel_all	= cancel_all,
	};

	io_wq_cancel_pending_work(wq, &match);
	if (match.nr_pending && !match.cancel_all)
		return IO_WQ_CANCEL_OK;

	io_wq_cancel_running_work(wq, &match);
	if (match.nr_running && !match.cancel_all)
		return IO_WQ_CANCEL_RUNNING;

	if (match.nr_running)
		return IO_WQ_CANCEL_RUNNING;
	if (match.nr_pending)
		return IO_WQ_CANCEL_OK;
	return IO_WQ_CANCEL_NOTFOUND;
```

`io_wq_cancel_pending_work`(`io_uring/io-wq.c:1293`)对两套账本各调一次 `io_acct_cancel_pending_work`(`io_uring/io-wq.c:1269`):在 `acct->lock` 下遍历,命中一个就 `io_wq_remove_pending` 摘下(若是 hash 链尾则把 `hash_tail` 回退到前驱或 NULL)、放锁、`io_run_cancel`、`nr_pending++` 并返回;`cancel_all` 时 `goto retry` 直到没有。`io_wq_cancel_running_work` 在 RCU 读侧对每个 worker 调 `io_wq_worker_cancel`(`io_uring/io-wq.c:1219`):持 `worker->lock` 检查 `cur_work`,再沿 `next_work` 扫整条尚未开始的 hash 链,命中则置 `CANCEL`、`__set_notify_signal(worker->task)` 打断阻塞,并 `nr_running++`。返回值语义见 §2.2;`cancel.c` 把 `OK` 映射为 0、`RUNNING` 为 `-EALREADY`、`NOTFOUND` 为 `-ENOENT`。

### 4.15 `io_uring/io-wq.c:1498(io_wq_exit_workers)` —— 唤醒所有 worker 并等待它们退出

```c
	if (!wq->task)
		return;

	io_wq_cancel_tw_create(wq);

	rcu_read_lock();
	io_wq_for_each_worker(wq, io_wq_worker_wake, NULL);
	rcu_read_unlock();
	io_worker_ref_put(wq);

	timeout = sysctl_hung_task_timeout_secs * HZ / 2;
	if (!timeout)
		timeout = MAX_SCHEDULE_TIMEOUT;
	warn_timeout = jiffies + IO_URING_EXIT_WAIT_MAX;
	do {
		if (wait_for_completion_timeout(&wq->worker_done, timeout))
			break;
		if (time_after(jiffies, warn_timeout))
			DO_ONCE_LITE(io_wq_show_stuck_workers, wq);
	} while (1);

	spin_lock_irq(&wq->hash->wait.lock);
	list_del_init(&wq->wait.entry);
	spin_unlock_irq(&wq->hash->wait.lock);

	put_task_struct(wq->task);
	wq->task = NULL;
```

前置:`io_wq_exit_start`(`io_uring/io-wq.c:1449`)已置 `EXIT`,所以 worker 醒来后会在循环顶部退出,并且 `io_worker_handle_work` 会把剩余 work 按 `do_kill` 处理。`io_wq_cancel_tw_create`(`io_uring/io-wq.c:1462`)用 `task_work_cancel_match(wq->task, io_task_work_match, wq)` 把两类创建 task_work 摘掉,逐个 `io_worker_cancel_cb`(归还 `nr_running`/`nr_workers`/`worker_refs`),`create_worker_cont` 的那类还要 `kfree(worker)`。等待时每次最多睡 `hung_task_timeout/2`,超过 `IO_URING_EXIT_WAIT_MAX`(5 分钟,`io_uring/io_uring.h:101`)打印一次卡住的 worker 堆栈(`io_wq_show_stuck_workers`,`io_uring/io-wq.c:1489`),避免被 hung task 检测器误报。`wq->wait` 可能还挂在 `hash->wait` 上,这里统一摘除——同一 ctx 的其他 wq 仍可能存活。

### 4.16 `io_uring/io-wq.c:1606(io_wq_cpu_affinity)` / `io_uring/io-wq.c:1637(io_wq_max_workers)` —— 控制面最终落点

```c
/* io_wq_cpu_affinity: 在 rcu_read_lock() 下调用 cpuset_cpus_allowed() */
	if (mask) {
		if (cpumask_subset(mask, allowed_mask))
			cpumask_copy(tctx->io_wq->cpu_mask, mask);
		else
			ret = -EINVAL;
	} else {
		cpumask_copy(tctx->io_wq->cpu_mask, cpu_possible_mask);
	}
/* io_wq_max_workers: 返回旧值, 0 表示只查询 */
	for (i = 0; i < IO_WQ_ACCT_NR; i++) {
		if (new_count[i] > task_rlimit(current, RLIMIT_NPROC))
			new_count[i] = task_rlimit(current, RLIMIT_NPROC);
	}
	for (i = 0; i < IO_WQ_ACCT_NR; i++) {
		acct = &wq->acct[i];
		raw_spin_lock(&acct->workers_lock);
		prev[i] = max_t(int, acct->max_workers, prev[i]);
		if (new_count[i])
			acct->max_workers = new_count[i];
		raw_spin_unlock(&acct->workers_lock);
	}
	for (i = 0; i < IO_WQ_ACCT_NR; i++)
		new_count[i] = prev[i];
```

`io_wq_cpu_affinity` 要求新掩码是拥有者 task 当前 cpuset 允许集合的子集,否则 `-EINVAL`;`mask == NULL`(`IORING_UNREGISTER_IOWQ_AFF`)恢复为全部可能 CPU。只改 `cpu_mask`,既有 worker 不会立刻迁移,靠新建 worker 时的 `io_init_new_worker` 与空闲超时时的 `io_wq_worker_off_cpus` 逐步收敛。`io_wq_max_workers` 同时处理两套账本,`new_count[]` 入参是新值、出参是旧值;降低上限不会杀掉已有 worker,只是不再新建。

## 5. 配置与开关

| 选项 | 位置 | 影响 |
|---|---|---|
| `CONFIG_IO_WQ` | `fs/Kconfig:421`(`bool`,无提示,由 `init/Kconfig:1967` 的 `config IO_URING` `select`) | 决定 `io_uring/Makefile:20` 是否编译 `io-wq.o`;关闭时 `io_uring/io-wq.h:69` 把 `io_wq_worker_running/sleeping` 提供为空内联函数,`kernel/sched/core.c` 的钩子随之变成空操作。实际上 `IO_URING` 默认 `y`,因此总是开启 |
| `CONFIG_IO_URING` | `init/Kconfig:1965` | 见上;`io_uring_disabled` sysctl(`Documentation/admin-guide/sysctl/kernel.rst`)控制非特权进程能否 `io_uring_setup`,间接决定 io-wq 能否被创建 |

sysctl:io-wq 没有专属 sysctl;退出路径读取 `sysctl_hung_task_timeout_secs` 决定单次等待时长(§4.15)。进程的 `RLIMIT_NPROC` 同时约束 unbound 上限与 `create_io_thread` 本身(`kernel/fork.c:2186`),超限时 `create_io_worker` 走重试路径。

tracepoint:`include/trace/events/io_uring.h` 中没有专门的 io-wq tracepoint(用 `rg -n "wq|worker"` 核实,只有 `struct io_wq_work` 作为字段类型出现)。与本篇相关的是 `io_uring_queue_async_work`(`include/trace/events/io_uring.h:140`),在 `io_uring/io_uring.c:481` 由 `io_queue_iowq` 记录 `ctx`/`req`/`user_data`/`opcode`/`flags`/`work`/`hashed`,可用 `echo 1 > /sys/kernel/tracing/events/io_uring/io_uring_queue_async_work/enable` 观察每次入队及其是否 hash;完成侧看 `io_uring_task_work_run`。`/proc/<pid>/fdinfo` 中没有 iowq 字段(§3.9),worker 只能通过 `/proc/<pid>/task/*/comm` 中的 `iou-wrk-<pid>` 观察,见 [17-io-uring-misc.md](./17-io-uring-misc.md)。

## 6. 与其他模块的交互

- **上游:io_kiocb 侧**。`io_uring/io_uring.c:437(io_queue_iowq)` 负责最后查文件、对整条链接 `io_prep_async_link`、打 tracepoint 后 `io_wq_enqueue`;它要求 `current == tctx->task`,否则改投 task_work(`io_req_queue_iowq_tw`)。`io_uring/io_uring.c:361(io_prep_async_work)` 决定 `UNBOUND`/`CONCURRENT`/hash 三个标志。细节归 [03-io-uring-request.md](./03-io-uring-request.md)、[04-io-uring-opdef.md](./04-io-uring-opdef.md)。
- **下游:执行与完成**。io-wq 调用 `io_uring/io_uring.c:1575(io_wq_submit_work)`(`IO_URING_F_UNLOCKED | IO_URING_F_IOWQ`,失败统一走 `io_uring/io_uring.c:1125(io_req_task_queue_fail)`)、`io_uring/io_uring.c:1549(io_wq_put_work)`(放引用并取出链接的下一个)、`io_uring/io_uring.c:1570(io_wq_free_work)`。完成事件经 `io_req_task_work_add`(非 `IORING_SETUP_DEFER_TASKRUN` 时走 `io_uring/tw.c:242(io_req_normal_work_add)`,否则走 ctx 本地队列)→ `mpscq_push(&tctx->task_list)` + `task_work_add(tctx->task, &tctx->task_work)` 回到**拥有者 task**,由 `io_uring/tw.c:127(tctx_task_work)` 填 CQE;io-wq 自身从不写 CQ 环。`IO_URING_F_IOWQ` 让各 opcode 实现知道自己运行在 io-wq 里(例如 `io_uring/eventfd.c:73` 只在 `eventfd_async` 时才向 eventfd 发信号)。task_work 归 [15-io-uring-task-work.md](./15-io-uring-task-work.md)。
- **调度器**。`kernel/sched/core.c:7347(sched_submit_work)`/`kernel/sched/core.c:7384(sched_update_worker)` 按 `PF_IO_WORKER` 调用 `io_wq_worker_sleeping/running`;`io-wq.c` 中没有任何 `sched_set_*` 调用,worker 沿用 `copy_process` 经 `sched_fork`/`sched_cgroup_fork`(`kernel/fork.c:2289`/`kernel/fork.c:2442`)继承的策略与优先级,与调度器的交互见 [../process/05-sched.md](../process/05-sched.md);`wake_up_new_task`/`wake_up_process` 见 `kernel/sched/core.c:4978`。
- **进程创建/退出**。`kernel/fork.c:2727(create_io_thread)` 派生线程;`kernel/exit.c:926` 的 `io_uring_files_cancel` → `io_uring/cancel.c:605(io_uring_cancel_generic)` → `io_wq_exit_start` … → `io_uring/tctx.c:247(io_uring_clean_tctx)` → `io_wq_put_and_exit`;`kernel/fork.c:773` 的 `io_uring_free(tsk)` 在 `__put_task_struct` 中释放 tctx(此时 `tctx->io_wq` 必须已为 NULL,`io_uring/tctx.c:63` 有 `WARN_ON_ONCE`)。见 [../process/04-process.md](../process/04-process.md)、[../process/62-kthread.md](../process/62-kthread.md)。
- **取消框架**。`io_wq_cancel_cb` 的三个调用点与 `IO_WQ_CANCEL_*` 到 errno 的映射归 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md);`work.cancel_seq` 的匹配逻辑(`io_cancel_cb`,`io_uring/cancel.c:70`)亦归该篇。
- **CPU 热插拔与 cpuset**。`cpuhp_setup_state_multi`/`cpuhp_state_add_instance_nocalls`(`include/linux/cpuhotplug.h:352`)与 `cpuset_cpus_allowed`;见 `Documentation/core-api/cpu_hotplug.rst`。
- **同步原语**。`hlist_nulls` 的 RCU 遍历、`refcount_t`、`test_and_set_bit_lock`、`wait_queue_entry` 自定义回调(`io_wq_hash_wake`)分别见 [../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md)、[../sync/49-wait-queue.md](../sync/49-wait-queue.md);raw spinlock 见 [../sync/19-lock.md](../sync/19-lock.md)。
- **对比**。workqueue 的 kworker 与 `wq_worker_running/sleeping` 钩子与 io-wq 同构但目的不同(kworker 睡眠时补人是为了并发度,且不区分进程),见 [../sync/21-workqueue.md](../sync/21-workqueue.md);传统 AIO 用 `kioctx` 自带的 `rq` workqueue 处理非 `IOCB_NOIO` 场景,见 [../fs/04-fs-aio.md](../fs/04-fs-aio.md)。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
|---|---|---|
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池(本篇) |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers/files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写/splice/fsync/advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close/文件系统元数据操作/uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll/epoll/timeout/eventfd/clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel/waitid/futex/msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- 源码注释:`io_uring/io-wq.c` 文件头与各函数前的注释(特别是 `io_worker_retire`、`io_wq_exit_workers` 的设计说明);`include/linux/io_uring_types.h:72` 起关于 `mpscq` 的注释以及紧随其后的 `io_wq_work` 定义。
- `Documentation/core-api/workqueue.rst`:对比 workqueue 的并发管理模型(`wq_worker_running/sleeping` 与 io-wq 钩子的同构之处)。
- `Documentation/core-api/cpu_hotplug.rst`:`cpuhp_setup_state_multi`/`cpuhp_state_add_instance_nocalls` 与 `io_wq_cpu_online/offline` 的调用时机。
- `Documentation/admin-guide/sysctl/kernel.rst`:`hung_task_timeout_secs`(影响 `io_wq_exit_workers` 的等待节奏)与 `io_uring_disabled`。
- `Documentation/scheduler/sched-design-CFS.rst`:worker 作为普通任务被调度时的行为;`create_io_thread` 的 `CLONE_IO` 使 worker 与拥有者共享 io_context(`kernel/fork.c:2729`)。
- 本仓库相关篇目:[03-io-uring-request.md](./03-io-uring-request.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md)、[14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)、[../process/62-kthread.md](../process/62-kthread.md)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)。
