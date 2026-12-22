# 15 任务上下文与 task_work:完成如何回到提交者

> **对应源码**:`io_uring/tw.c`、`io_uring/tw.h`、`io_uring/mpscq.h`、`io_uring/tctx.c`、`io_uring/tctx.h`、`io_uring/io_uring.c`、`io_uring/io_uring.h`、`include/linux/io_uring_types.h`、`include/linux/io_uring.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 的请求可能在硬/软中断(块层完成回调、协议栈)、io-wq 工作线程或 SQPOLL 线程里"做完",但把 `req->cqe` 搬进 CQ 环、推进链接链、`fput()`/`put_cred()`、把请求还给缓存这些收尾工作不能在任意上下文执行:它们要求持有 `ctx->uring_lock`、允许睡眠,要求请求的 `tctx`(每任务上下文 `struct io_uring_task`,即 `current->io_uring`)及其 `task_struct` 仍然有效,在 `IORING_SETUP_DEFER_TASKRUN` 下更被约束为"只能由提交者任务本人执行"。内核通用的 task_work(任务工作队列:`task_work_add()` 把回调挂到目标任务,目标任务在返回用户态前 `task_work_run()`)是把回调"送回某个任务"的标准机制;io_uring 在其上叠了两条队列——普通路径用 `tctx->task_list`(mpscq)+ `tctx->task_work`(内核 task_work 节点),`DEFER_TASKRUN` 路径用 ring 本地的 `ctx->work_list`,由提交者在 `io_uring_enter(2)` 中显式运行。

本篇讲 `struct io_uring_task` 的生命周期(懒创建、`io_tctx_node` 双向登记、fork/exec/exit 钩子、fallback)、两条队列的投递(`io_req_task_work_add()`)与运行(`tctx_task_work_run()` / `__io_run_local_work()`)、IPI 策略(`notify_method`)与惰性唤醒(`cq_wait_nr`),以及 `io_req_task_complete()` 等回调如何最终把 CQE 交还给应用。它是 io_uring 中**所有完成路径的汇聚点**:上游是 [03-io-uring-request.md](./03-io-uring-request.md) 的请求生命周期与 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) 的 io-wq,下游是 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) 的 CQE 投递与 `io_cqring_wait()`。入口分三组:投递入口 `io_req_task_work_add()`(`io_uring/tw.h:48(io_req_task_work_add)`),运行入口 `io_run_task_work()`(`io_uring/tw.h:53(io_run_task_work)`)与 `io_run_local_work()`(`io_uring/tw.c:388(io_run_local_work)`),生命周期入口 `io_uring_add_tctx_node()`(`io_uring/tctx.h:26(io_uring_add_tctx_node)`)以及 `kernel/exit.c:926(io_uring_files_cancel)`。

全文按"数据结构(§2)→ 端到端流程(§3)→ 逐函数走读(§4)→ 配置与 tracepoint(§5)→ 模块交互(§6)"展开。

## 2. 关键数据结构

### 2.1 `struct io_uring_task`:任务的 io_uring 侧影

定义于 `include/linux/io_uring_types.h:142(struct io_uring_task)`,由 `io_uring_alloc_task_context()` 懒创建(任务第一次向某个 ring 提交、创建 ring 或注册 ring fd 时),经 `current->io_uring` 访问。字段按用途分组(行号均指 `include/linux/io_uring_types.h`):

| 字段 | 行号 | 含义与读写者 |
| ---- | ---- | ----------- |
| `cached_refs` | `:144` | `task_struct` 引用的批量缓存。提交路径 `io_get_task_refs()`(`io_uring/io_uring.h:573(io_get_task_refs)`)只做减法,减到负数由 `io_task_refs_refill()`(`io_uring/io_uring.c:667(io_task_refs_refill)`)一次补 `IO_TCTX_REFS_CACHE_NR` = 1024(`io_uring/io_uring.c:114(IO_TCTX_REFS_CACHE_NR)`)并同步累加 `inflight`;只有 `tctx->task == current` 才碰它 |
| `last` | `:145` | 上一次经提交路径登记的 ring。`io_uring_add_tctx_node()` 用它做快路径:`tctx->last == ctx` 就不必查 xarray;摘除节点时清零(`io_uring/tctx.c:239`) |
| `task` | `:146` | 拥有者任务。`io_put_task()` 用 `tctx->task == current` 判断能否走 `cached_refs++` 快路径;`io_fallback_tw()` 对它 `get_task_struct()` 以保证 drain 期间不释放 |
| `io_wq` | `:147` | 该任务的 io-wq 线程池(所有 ring 共享),`io_init_wq_offload()` 创建,见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) |
| `task_head` | `:152` | `->task_list` 的**消费者游标**(最老尚未交出的节点),与队列结构体分开放置,避免消费者写操作干扰生产者 cacheline。只有任务自己或 `fallback_work` 弹出 |
| `registered_rings[IO_RINGFD_REG_MAX]` | `:153`、`:140` | `IORING_REGISTER_RING_FDS` 注册的 ring 文件(`io_uring/tctx.c:324(io_ringfd_register)`),供 `io_uring_enter(IORING_ENTER_REGISTERED_RING)` 时 `io_uring_ctx_get_file()`(`io_uring/io_uring.c:2665(io_uring_ctx_get_file)`)免 `fget()`;exec/exit 时 `io_uring_unreg_ringfd()`(`io_uring/tctx.c:269(io_uring_unreg_ringfd)`)全部 `fput()` |
| `xa` | `:155` | 以 `struct io_ring_ctx *` 为索引存放 `struct io_tctx_node`,即"这个任务用过哪些 ring"。退出/取消路径 `xa_for_each` 遍历它找到所有需要取消的 ring |
| `wait` / `in_cancel` | `:156`、`:157` | 任务在 `io_uring_cancel_generic()` 中等待在途请求归零的等待队列;"正在取消"标志,非提交者完成请求(`io_put_task()`)或 `tctx_task_work_run()` 结束时据此唤醒/归还引用 |
| `inflight` / `inflight_tracked` | `:159`、`:158` | 全部在途请求数(含 `cached_refs` 预取的部分):`current_pending_io()`(`io_uring/wait.c:48(current_pending_io)`)用它决定是否置 `in_iowait`,`tctx_inflight()`(`io_uring/cancel.c:594(tctx_inflight)`)用它判断是否可以退出;`inflight_tracked` 单独数带 `REQ_F_INFLIGHT` 的请求(`io_req_track_inflight()`(`io_uring/io_uring.c:339(io_req_track_inflight)`)递增、`io_clean_op()` 递减),这些请求必须被可靠取消(exec 不能带着它们走) |
| `fallback_work` / `rcu` | `:162`、`:165` | 任务已无法再运行 task_work(`task_work_add()` 返回 `-ESRCH`)时,由 `system_dfl_wq` 代为清空 `->task_list` 的 work;`io_uring_free_tctx()` 用 `kfree_rcu()` 延迟释放,保证并发的 `io_put_task()` 读者安全 |
| `task_list` / `task_work` | `:168`–`:169` | 普通 task_work 队列本体(`struct mpscq`)与挂在 `task_struct->task_works` 上的唯一节点(回调固定为 `tctx_task_work`);整块 `____cacheline_aligned_in_smp`,因为它是跨 CPU 弹跳最频繁的数据 |

tctx 与 `task_struct` 之间是**单向指针 + 引用计数**关系:`task_struct->io_uring`(`include/linux/sched.h:1212`)指向 tctx,而 tctx 不持有 `task_struct` 的引用——每个在途请求持有一个(`io_get_task_refs()` 预取),`io_put_task()` 归还。因此 `io_uring_free_tctx()` 断言 `cached_refs == 0`(`io_uring/tctx.c:64`),`io_uring_cancel_generic()` 每轮都先 `io_uring_drop_tctx_refs(current)`(`io_uring/io_uring.c:676(io_uring_drop_tctx_refs)`)把缓存还给计数,否则 `tctx_inflight()` 永远看不到 0。

### 2.2 `struct io_tctx_node`:任务 ↔ ring 的双向登记

```c
struct io_tctx_node {
	struct list_head	ctx_node;
	struct task_struct	*task;
	struct io_ring_ctx	*ctx;
};
```

`io_uring/tctx.h:3(struct io_tctx_node)`。同一个对象挂在两处:`tctx->xa[(unsigned long)ctx]`(任务视角:我提交过哪些 ring)和 `ctx->tctx_list`(`include/linux/io_uring_types.h:514`,受 `ctx->tctx_lock` 保护,嵌套在 `uring_lock` 之下;ring 视角:哪些任务在我这里有请求)。ring 销毁时 `io_ring_exit_work()`(`io_uring/io_uring.c:2409(io_ring_exit_work)`)遍历 `tctx_list`,向每个任务投递 `io_tctx_exit_cb`(`io_uring/io_uring.c:2391(io_tctx_exit_cb)`)让它自己摘掉节点(`io_uring_del_tctx_node()`)——节点只能由所属任务在自己的上下文中删除,因为 `tctx->last` 与 `xa` 都只被该任务修改。

### 2.3 task_work 节点与回调签名

```c
struct io_tw_state {
	bool cancel;
};
typedef struct io_tw_state io_tw_token_t;   /* Alias to use in code that doesn't instantiate */

struct io_tw_req {
	struct io_kiocb *req;
};
typedef void (*io_req_tw_func_t)(struct io_tw_req tw_req, io_tw_token_t tw);

struct io_task_work {
	struct llist_node		node;
	io_req_tw_func_t		func;
};
```

`include/linux/io_uring_types.h:572(struct io_tw_state)`、`:576(io_tw_token_t)`、`:720(struct io_tw_req)`、`:724(io_req_tw_func_t)`、`:726(struct io_task_work)`。三点约定:

- **`io_tw_token_t` 是"上下文令牌"**:持有它的回调被承诺"`ctx->uring_lock` 已持有、产生的完成会被统一 flush"(`include/linux/io_uring_types.h:567` 注释),`io_tw_lock()`(`io_uring/tw.h:101(io_tw_lock)`)只是 `lockdep_assert_held(&ctx->uring_lock)`,把这一承诺显式写进代码。只有 `io_uring.c`/`tw.c` 的核心循环才能实例化它。
- **`tw.cancel`** 表示"以取消模式运行":`io_should_terminate_tw()`(`io_uring/tw.h:22(io_should_terminate_tw)`)在当前任务 `PF_EXITING`/`PF_KTHREAD` 或 ring 的 `percpu_ref` 已 dying 时返回 true。各回调据此走失败路径(如 `io_req_task_submit()` 改为 `io_req_defer_failed(req, -EFAULT)`、`io_poll_check_events()` 返回 `-ECANCELED`)。
- **`io_tw_req` 把 `req` 包了一层**,好处是 msg_ring 的"伪造请求"(`io_msg_remote_post()`)、zcrx 的通知(`io_uring/zcrx.c:1369`)等复用 `io_kiocb` 的对象也能用同一签名;`req->io_task_work`(`include/linux/io_uring_types.h:814`)与 `iopoll_start` 共用一个 union——IOPOLL 请求不排 task_work。

### 2.4 `struct mpscq`:无锁多生产者单消费者 FIFO

`include/linux/io_uring_types.h:79(struct mpscq)`(只有生产者侧的 `tail` 与 `stub`),实现在 `io_uring/mpscq.h`。它同时被 `tctx->task_list` 与 `ctx->work_list` 使用。设计要点(见 `io_uring/mpscq.h:7` 起的注释):

```text
 空:       head ──► stub ◄── tail                              mpscq_empty() == true
 非空:     head ──► A ──► B ──► C ◄── tail                     A 最老、C 最新
 push(N):  N.next = NULL; prev = xchg(&tail, N); prev->next = N   (无重试)
           └ 两条指令之间 tail == N 而 C.next == NULL:pop() 返回 NULL 但 empty() == false
 pop():    head == &stub ?  head = stub.next(NULL → 返回 NULL);stub.next = NULL;*headp = head
           head->next 非空 ?  *headp = next;返回 head                (常规路径,不写 tail)
           否则              try_cmpxchg(&tail, head → &stub):成功 → *headp = &stub,返回 head
                              失败(生产者已发布未链接)→ 返回 NULL
```

- 生产者可以是任意上下文(任务、软中断、硬中断),一次 push 只有 `preempt_disable()` + `xchg()` + 一个 store;多个生产者之间的 FIFO 顺序由 `xchg()` 在 `->tail` 上的串行化决定。消费者**同一时刻只能有一个**,由调用者保证串行:`tctx->task_list` 由任务本身(或 fallback kworker)串行消费,`ctx->work_list` 由 `uring_lock` 串行化。
- `stub` 让消费者能摘下最后一个节点而不与生产者的链接写竞争:最后一个节点的 `->next` 为 NULL,只有 `try_cmpxchg(&tail, head, &stub)` 成功才能把它交出去;失败说明队列又长了,下次再取。
- 与 `llist`(LIFO,需要 O(n) 的 `llist_reverse_order()` 才能按提交顺序处理)相比,mpscq 直接按入队顺序交出节点;代价是"已发布未链接"的窗口,消费者对 `pop() == NULL && !empty()` 的处理都是**先放锁、`cond_resched()`、再试**。

### 2.5 `struct io_ring_ctx` 中与 task_work 相关的字段

| 字段 | 位置(`include/linux/io_uring_types.h`) | 含义 |
| ---- | ---- | ---- |
| `submitter_task` | `:342` | `IORING_SETUP_SINGLE_ISSUER` 的唯一提交者。`io_uring_create()` 在非 `R_DISABLED` 时 `get_task_struct(current)`(`io_uring/io_uring.c:3166`),否则在 `io_register_enable_rings()`(`io_uring/register.c:283`)启用时设置;`io_ring_ctx_free()` `put_task_struct()` |
| `notify_method` | `:351` | `task_work_add()` 的通知方式:`SQPOLL|COOP_TASKRUN` → `TWA_SIGNAL_NO_IPI`,否则 `TWA_SIGNAL`(`io_uring/io_uring.c:3130`) |
| `work_head` / `work_list` | `:396`、`:455` | 本地 task_work 队列(`struct mpscq`)及其消费者游标;`io_ring_ctx_alloc()` 中 `mpscq_init(&ctx->work_list, &ctx->work_head)`(`io_uring/io_uring.c:284`),游标受 `uring_lock` 保护并放在提交侧 cacheline 里 |
| `rings_rcu` | `:454` | `struct io_rings __rcu *`。DEFER_TASKRUN 支持在线 resize(`io_uring/register.c:526` 限制只对 DEFER_TASKRUN 开放),中断上下文的投递方不能持 `uring_lock` 读 `ctx->rings`,所以 `io_ctx_mark_taskrun()` 用 `rcu_dereference(ctx->rings_rcu)` |
| `check_cq` | `:456` | `IO_CHECK_CQ_OVERFLOW_BIT` / `IO_CHECK_CQ_DROPPED_BIT`(`io_uring/io_uring.h:641(IO_CHECK_CQ_OVERFLOW_BIT)`),非零表示 CQ 环有需要用户介入的状态;`io_has_work()`(`io_uring/io_uring.h:645(io_has_work)`)把 OVERFLOW 位与本地 task_work 一起当作"有事可做" |
| `cq_wait_nr` / `cq_timeouts` / `cq_wait` | `:457`–`:459` | 惰性唤醒计数(§3.7,初值 `IO_CQ_WAKE_INIT`,`io_uring/io_uring.c:254`)、超时请求计数、`io_cqring_wait()` 的等待队列(DEFER_TASKRUN 不用它);另有 `poll_wq`/`poll_wq_task_work`/`poll_wq_rcu`(`:491`、`:526`–`:529`,epoll 等待队列及其延迟激活/延迟唤醒节点,§3.6、§4.7)与 `tctx_list`/`tctx_lock`(`:514`–`:515`,§2.2) |

### 2.6 `task_struct` 侧字段与通知模式

`include/linux/sched.h:1211` 的 `#ifdef CONFIG_IO_URING` 下每个任务增加两个指针:`struct io_uring_task *io_uring`(`:1212`,本篇主角,懒创建)和 `struct io_restriction *io_uring_restrict`(`:1213`,`IORING_REGISTER_RESTRICTIONS_TASK` 设置的操作限制,fork 时由 `__io_uring_fork()` 深拷贝)。内核 task_work 本身只占 `task_struct->task_works` 一个指针与 `TIF_NOTIFY_SIGNAL`/`TIF_NOTIFY_RESUME` 两个线程标志。

`enum task_work_notify_mode`(`include/linux/task_work.h:16(task_work_notify_mode)`)与 io_uring 相关的两个值:

| 模式 | `task_work_add()` 的动作 | io_uring 何时使用 |
| ---- | ----------------------- | ---------------- |
| `TWA_SIGNAL` | `set_notify_signal(task)`(`include/linux/sched/signal.h:371(set_notify_signal)`):置 `TIF_NOTIFY_SIGNAL`,若首次置位且任务不在可中断睡眠则 `kick_process()`(`kernel/sched/core.c:3542(kick_process)`)发 IPI | 默认 |
| `TWA_SIGNAL_NO_IPI` | `__set_notify_signal(task)`(`include/linux/sched/signal.h:361(__set_notify_signal)`):只置标志,不发 IPI;任务下次**自己**进入内核(系统调用、异常、时间片中断)时才运行 | `IORING_SETUP_COOP_TASKRUN` 或 `IORING_SETUP_SQPOLL`(`io_uring/io_uring.c:3130`) |

两种模式下任务返回用户态时都走同一条路:`exit_to_user_mode_loop()`(`kernel/entry/common.c:97(exit_to_user_mode_loop)`)看到 `_TIF_NOTIFY_SIGNAL` 后调用 `arch_do_signal_or_restart()` → `get_signal()`(`kernel/signal.c:2878(get_signal)`)→ `clear_notify_signal()` + `task_work_run()`。细节见 [../syscall/09-user-kernel.md](../syscall/09-user-kernel.md) 与 [../process/58-signal.md](../process/58-signal.md)。

### 2.7 标志位与常量

| 名字 | 位置 | 含义 |
| ---- | ---- | ---- |
| `IOU_F_TWQ_LAZY_WAKE` | `include/linux/io_uring_types.h:23(IOU_F_TWQ_LAZY_WAKE)` | 投递标志:提示"不必立刻唤醒等待者"。仅对 DEFER_TASKRUN 有意义;只允许用于只产生一个 CQE 的请求;链中的请求会被强制清除 |
| `IOU_F_TWQ_IN_WAKE` | `include/linux/io_uring_types.h:31(IOU_F_TWQ_IN_WAKE)` | 投递标志:从等待队列唤醒回调里投递(持有某个 waitqueue 锁),内联触发 eventfd 可能经 epoll 递归回同一把锁,必须延迟 |
| `IO_RING_F_TASK_COMPLETE` | `include/linux/io_uring_types.h:321(IO_RING_F_TASK_COMPLETE)` | 内部状态:"所有 CQE 都只由提交者任务投递"。`DEFER_TASKRUN && !IOPOLL` 时置位(`io_uring/io_uring.c:3096`),进而隐含 `IO_RING_F_LOCKLESS_CQ`(`:322`,投递 CQE 不需要 `completion_lock`)、延迟激活 `poll_wq`(`IO_RING_F_POLL_ACTIVATED`,`:324`;非 TASK_COMPLETE 的 ring 创建时就置位,`io_uring/io_uring.c:3108`)、msg_ring 走远端投递 |
| `IO_LOCAL_TW_DEFAULT_MAX` / `IO_CQ_WAKE_INIT` | `io_uring/tw.h:11(IO_LOCAL_TW_DEFAULT_MAX)`、`io_uring/wait.h:15(IO_CQ_WAKE_INIT)` | 本地 task_work 一轮的默认上限 20(防止 `io_uring_enter()` 返回过慢)/ `cq_wait_nr == -1`:没有等待者,或本次等待周期的唤醒已被认领 |
| `IORING_SETUP_COOP_TASKRUN` / `TASKRUN_FLAG` | `include/uapi/linux/io_uring.h:189`、`:196` | 协作式 task_work:不发 IPI;`TASKRUN_FLAG` 允许内核在 `sq_flags` 中置 `IORING_SQ_TASKRUN`,必须与 COOP/DEFER 之一同用 |
| `IORING_SETUP_SINGLE_ISSUER` / `DEFER_TASKRUN` | `include/uapi/linux/io_uring.h:202`、`:209` | 只允许一个任务提交 / task_work 只由提交者在 `io_uring_enter()` 中运行;后者要求前者 |
| `IORING_SQ_TASKRUN` | `include/uapi/linux/io_uring.h:578` | `sq_flags` 位:"任务应进入内核运行 task_work"。`IORING_SQ_NEED_WAKEUP` 是给 SQPOLL 线程的,二者独立 |

## 3. 核心流程

### 3.1 为什么完成要回到提交者

(1)**锁与上下文**。`__io_submit_flush_completions()`(`io_uring/io_uring.c:1221(__io_submit_flush_completions)`)填 CQE、`io_free_batch_list()`(`io_uring/io_uring.c:1158(io_free_batch_list)`)释放请求、`io_queue_next()`(`io_uring/io_uring.c:1138(io_queue_next)`)推进链接都要 `uring_lock`(非 LOCKLESS_CQ 的 ring 填 CQE 还要 `completion_lock`),而块层完成回调运行在中断上下文、`->cleanup()` 可能 `fput()`/`put_cred()`(可睡眠),所以完成回调只能"把请求排进队列",由任务上下文统一处理。

(2)**任务生命周期**。每个请求在 `io_init_req()` 里记录 `req->tctx = current->io_uring`(`io_uring/io_uring.c:1820`),提交时预取一个 `task_struct` 引用;`io_put_task()` 只有在 `tctx->task == current` 时才能走 `cached_refs++` 快路径,否则要 `percpu_counter_sub()` + `put_task_struct()`。把释放放回提交者任务,绝大多数情况下就是一次普通的整数加法。

(3)**DEFER_TASKRUN 的契约**。应用承诺只有它自己会调用 `io_uring_enter()`,内核据此把 CQ 环变成单写者(`IO_RING_F_TASK_COMPLETE` → `LOCKLESS_CQ`,`io_lockdep_assert_cq_locked()`(`io_uring/io_uring.h:242(io_lockdep_assert_cq_locked)`)用 `current == ctx->submitter_task` 做断言),投递 CQE 后不再唤醒 `cq_wait`(`__io_cq_unlock_post()` 对 TASK_COMPLETE 的 ring 跳过 `io_cqring_wake()`,`io_uring/io_uring.c:553(__io_cq_unlock_post)`),也不需要向自己发信号——完成只需把请求挂到 `ctx->work_list`,提交者下次 `io_uring_enter()` 时一并处理。`io_allowed_run_tw()`(`io_uring/tw.h:111(io_allowed_run_tw)`)把这一契约推广到所有入口:DEFER_TASKRUN 的 ring 上,非提交者调用 `io_cqring_wait()`/`io_iopoll_check()` 直接返回 `-EEXIST`。

### 3.2 两条队列:普通 task_work 与本地 task_work

`__io_req_task_work_add()`(`io_uring/tw.h:40(__io_req_task_work_add)`)只看一个条件:`req->ctx->flags & IORING_SETUP_DEFER_TASKRUN`。

| | 普通 task_work(`io_req_normal_work_add`) | 本地 task_work(`io_req_local_work_add`) |
| - | --------------------------------------- | -------------------------------------- |
| 队列 | `tctx->task_list`(跨所有 ring 共享) | `ctx->work_list`(每 ring 一个) |
| 消费者 | `tctx->task` 本人;它退出后由 `fallback_work` 的 kworker | `ctx->submitter_task` 本人,持 `uring_lock`;ring 销毁时由 `io_cancel_local_task_work()` 以取消模式清空 |
| 通知 | `task_work_add(tctx->task, &tctx->task_work, notify_method)` → `TIF_NOTIFY_SIGNAL`(±IPI);SQPOLL ring 的提交者就是 sq 线程(`req->tctx` 是它的 tctx),不挂内核 task_work,只 `__set_notify_signal()` 把在 `sqd->wait` 上睡眠的 sq 线程叫醒(`io_uring/sqpoll.c:399`) | 有等待者(`cq_wait_nr > 0`)时 `wake_up_state(submitter_task)`;否则只置 `IORING_SQ_TASKRUN` 等它下次进入内核 |
| 运行点 | 返回用户态(`get_signal()`)、`io_run_task_work()` 的所有调用者、io-wq worker 的 `PF_IO_WORKER` 分支、SQPOLL 的 `io_sq_tw()` | `io_uring_enter()` 提交后 `io_run_local_work_locked()`(`io_uring/io_uring.c:2758`)、`io_cqring_wait()`、`io_iopoll_check()`、取消路径 `io_run_local_work(ctx, INT_MAX, INT_MAX)`(`io_uring/cancel.c:580`) |
| 每轮上限 | `UINT_MAX`(`io_run_task_work()`);SQPOLL 线程按 32 分批(`io_uring/sqpoll.c:285(io_sq_tw)`) | `max(IO_LOCAL_TW_DEFAULT_MAX, min_events)`,`min_events` 由等待的 CQE 数决定 |
| 完成时 | 切换 ctx 或结束时 `ctx_flush_and_put()` → `io_submit_flush_completions()` | 每轮结束 `io_submit_flush_completions()` |
| 跨任务投递 | 天然支持(目标由 `req->tctx` 决定) | 只允许 `io_req_task_work_add_remote()`(`io_uring/tw.c:273(io_req_task_work_add_remote)`),供 msg_ring 向 TASK_COMPLETE 的目标 ring 投 CQE |

### 3.3 tctx 生命周期:创建、登记、fork、exec、exit

```mermaid
flowchart TD
    S["io_uring_enter() / io_uring_setup() / io_run_loop()"] --> A["io_uring_add_tctx_node()<br/>(tctx.h:26)"]
    A -->|"tctx &amp;&amp; tctx->last == ctx"| FAST["快路径返回 0"]
    A -->|否则| N["__io_uring_add_tctx_node_from_submit()<br/>SINGLE_ISSUER 检查 → __io_uring_add_tctx_node()"]
    N -->|"current->io_uring == NULL"| C["io_uring_alloc_task_context()<br/>kzalloc + percpu_counter + io_wq + mpscq_init + INIT_WORK + init_task_work"]
    N --> I["io_tctx_install_node()<br/>xa_store(&amp;tctx->xa, ctx) + list_add(&amp;ctx->tctx_list)"]
    I --> L["tctx->last = ctx"]
    F["copy_process() (fork.c:2015)"] -.->|"p->io_uring = NULL; io_uring_fork(p)"| R["__io_uring_fork():只克隆 io_uring_restrict<br/>子任务没有 tctx"]
    E["begin_new_exec() (exec.c:1136)"] -->|"io_uring_task_cancel()"| X["__io_uring_cancel(true)<br/>→ io_uring_cancel_generic(cancel_all=true)"]
    D["do_exit() (exit.c:926)"] -->|"io_uring_files_cancel()"| Y["__io_uring_cancel(false)<br/>→ io_uring_cancel_generic(cancel_all=false)"]
    X --> CL["io_uring_clean_tctx():逐个 io_uring_del_tctx_node()<br/>xa_destroy + io_wq_put_and_exit"]
    Y --> CL
    X -->|"cancel_all"| FT["io_uring_free_tctx():WARN 残留,percpu_counter_destroy,kfree_rcu<br/>(exec 路径;或 __put_task_struct() → io_uring_free() → __io_uring_free())"]
```

要点:

- **懒创建**:`io_uring_alloc_task_context()` 只在 `current->io_uring == NULL` 时分配(`io_uring/tctx.c:151`),同时创建 io-wq;失败则整个提交失败,不会留下半初始化的 tctx(`io_uring/tctx.c:185(err_free)` 回滚)。**fork 不继承 tctx**:`copy_process()` 把 `p->io_uring` 置 NULL 后调用 `io_uring_fork(p)`(`kernel/fork.c:2229(io_uring_fork)`),后者只在父任务有 `io_uring_restrict` 时克隆限制(`io_uring/tctx.c:416(__io_uring_fork)`);子任务第一次使用 io_uring 时会创建自己的 tctx 与 io-wq。
- **exec 等价于"取消全部"**:`begin_new_exec()`(`fs/exec.c:1136`)在 `de_thread()` 之前调用 `io_uring_task_cancel()`(`fs/exec.c:1168(io_uring_task_cancel)`),因为 task_work 可能还会创建 io-wq 线程,必须趁线程组还在时处理掉。`cancel_all = true` 让 `REQ_F_INFLIGHT` 之外的请求也被取消,并在最后 `io_uring_free_tctx(current)`(`io_uring/cancel.c:716`)。
- **exit 在 `PF_EXITING` 之前取消**:`do_exit()` 第一步就是 `io_uring_files_cancel()`(`kernel/exit.c:926(io_uring_files_cancel)`),此时文件表还在(ring fd 可找)、`PF_EXITING` 未置位(`exit_signals()` 在 `kernel/exit.c:928(exit_signals)`),因此取消循环里 `io_run_task_work()` 仍以**正常模式**完成请求,只有真正无法完成的才被取消。tctx 本身延迟到 `__put_task_struct()` → `io_uring_free()`(`kernel/fork.c:773(io_uring_free)`)才释放。
- **ring 销毁走另一条路**:`io_ring_exit_work()` 不直接删节点,而是向 `tctx_list` 里每个任务 `task_work_add(node->task, &exit.task_work, TWA_SIGNAL)`(`io_uring/io_uring.c:2486`)投递 `io_tctx_exit_cb` 并等待完成;节点由任务自己删除。`io_uring_free_tctx()` 对 `xa` 非空只 `WARN_ON_ONCE`(`io_uring/tctx.c:59`),说明正常情况下节点已先行摘除。
- **注册 ring fd 属于 tctx**:`IORING_REGISTER_RING_FDS`(`include/uapi/linux/io_uring.h:681`)把 ring 文件指针存进 `tctx->registered_rings[]`(`io_ring_add_registered_fd()`(`io_uring/tctx.c:297(io_ring_add_registered_fd)`)用 `fget()` 并以 `io_is_uring_fops()` 校验,`io_ring_add_registered_file()`(`io_uring/tctx.c:282(io_ring_add_registered_file)`)在 `[start, end)` 找空槽),`io_uring_ctx_get_file()` 的 registered 分支直接取槽免 `fget()`;`io_ringfd_register()`(`io_uring/tctx.c:336`)要先放下 `uring_lock` 再 `__io_uring_add_tctx_node()`(内部 `io_init_wq_offload()` 要拿该锁且可睡眠);`io_uring_unreg_ringfd()` 在 `__io_uring_cancel()`(`io_uring/cancel.c:459(__io_uring_cancel)`)开头无条件 `fput()` 全部 16 个槽,避免 ring 退出被 exec/exit 拖住。

### 3.4 投递:`io_req_task_work_add()` 的分流

```mermaid
flowchart TD
    R["完成方:IRQ / io-wq worker / 其它任务<br/>req->io_task_work.func = xxx;<br/>io_req_task_work_add(req) 或 __io_req_task_work_add(req, flags)"] --> Q{"ctx->flags &amp; DEFER_TASKRUN?"}
    Q -->|否| N["io_req_normal_work_add(req)<br/>guard(rcu);mpscq_push(&amp;tctx->task_list)"]
    N -->|首项| F1["TASKRUN_FLAG → atomic_or(IORING_SQ_TASKRUN, &amp;ctx->rings->sq_flags)"]
    F1 --> SQ{"SQPOLL?"}
    SQ -->|是| NS["__set_notify_signal(tctx->task)<br/>sq 线程通过 io_sq_tw() 自己跑"]
    SQ -->|否| TA["task_work_add(tctx->task, &amp;tctx->task_work, ctx->notify_method)<br/>-ESRCH → io_fallback_tw():queue_work(system_dfl_wq)"]
    Q -->|是| L["io_req_local_work_add(req, flags)<br/>guard(rcu);链接请求清 LAZY_WAKE;mpscq_push(&amp;ctx->work_list)"]
    L -->|首项| M["io_ctx_mark_taskrun():RCU 读 rings_rcu,置 IORING_SQ_TASKRUN<br/>HAS_EVFD → io_eventfd_signal(deferrable)<br/>POLL_ACTIVATED → io_local_work_wake_poll()"]
    L --> W["nr_wait = atomic_read(&amp;ctx->cq_wait_nr)"]
    W -->|"LAZY: atomic_dec_and_test(&amp;cq_wait_nr) 归零 / 非 LAZY: atomic_xchg(&amp;cq_wait_nr, IO_CQ_WAKE_INIT) 旧值 > 0"| WK["wake_up_state(ctx->submitter_task, TASK_INTERRUPTIBLE)"]
    W -->|"否则:无人在等、倒数未到或唤醒已被认领"| RET["返回"]
```

两个细节:① **RCU 读侧**(`guard(rcu)`)与 `io_ring_exit_work()` 末尾的 `synchronize_rcu()`(`io_uring/io_uring.c:2516(synchronize_rcu)`)配对,保证 ring 退出后不会再有投递方访问 `ctx->rings`/`ctx->work_list`;② `io_req_task_work_add_remote()` 只是带 `WARN_ON_ONCE(DEFER_TASKRUN)` 的包装,专供 `io_msg_remote_post()`(`io_uring/msg_ring.c:83(io_msg_remote_post)`)在目标 ring 上投递 CQE——它把 `req->tctx` 置 NULL,所以只能走不依赖 tctx 的本地队列。

### 3.5 运行:谁来跑 task_work

| 运行者 | 入口 | 处理的队列 | 说明 |
| ------ | ---- | ---------- | ---- |
| 提交者/任意任务返回用户态 | `exit_to_user_mode_loop()` → `get_signal()` → `task_work_run()` → `tctx_task_work()` | `tctx->task_list` | 最常见路径;`TWA_SIGNAL` 时由 IPI 提前触发 |
| `io_uring_enter()` / `io_cqring_wait()` / `io_iopoll_check()` | `io_run_task_work()`、`io_run_local_work*()`、`io_run_task_work_sig()`(`io_uring/wait.c:34(io_run_task_work_sig)`) | 两者 | 在返回用户态之前就处理,减少一次往返 |
| io-wq worker(`PF_IO_WORKER`) | `io_run_task_work()` 的 `PF_IO_WORKER` 分支:直接 `tctx_task_work_run(current->io_uring, UINT_MAX, ...)` | worker 所属任务的 `tctx->task_list` | worker 永不返回用户态,没有 `get_signal()` 机会;`io_assign_current_work()`(`io_uring/io-wq.c:598(io_assign_current_work)`)在每件工作前调用 |
| SQPOLL 线程 | `io_sq_tw()`(`io_uring/sqpoll.c:285(io_sq_tw)`) | 自己的 `tctx->task_list` | SQPOLL ring 的请求由 sq 线程提交,完成也就投递到它自己的队列;完成方 `__set_notify_signal()` 把它在 `sqd->wait` 上叫醒,`io_sq_tw_pending()`(`io_uring/sqpoll.c:296(io_sq_tw_pending)`)为真时按 32 分批运行,`create_worker_cb` 等也在此处理 |
| fallback kworker | `io_tctx_fallback_work()`(`io_uring/tw.c:31(io_tctx_fallback_work)`) | `tctx->task_list` | 任务已退出,以取消模式运行 |
| ring 退出路径 | `io_cancel_local_task_work()`(`io_uring/tw.c:280(io_cancel_local_task_work)`) | `ctx->work_list` | 提交者可能已不在,以取消模式运行 |

`tctx_task_work_run()` 的锁模型:它**按 ctx 分组**——连续弹出的请求若属于同一个 ring,只取一次 `uring_lock` + `percpu_ref_get()`;切换 ring 时 `ctx_flush_and_put()` 先 `io_submit_flush_completions()` 再放锁放引用。每个请求的回调都通过 `INDIRECT_CALL_2()` 做间接调用优化,热目标是 `io_poll_task_func` 与 `io_req_rw_complete`。

### 3.6 完成路径全景:从 IRQ 到 CQE 再到唤醒

```mermaid
sequenceDiagram
    participant W as 块层完成回调 / io-wq worker
    participant T as 提交者任务
    W->>W: io_complete_rw(kiocb, res)(硬/软中断里或 worker 同步完成时)<br/>io_req_set_res(),func = io_req_rw_complete,__io_req_task_work_add(req, IOU_F_TWQ_LAZY_WAKE)
    alt 非 DEFER_TASKRUN
        W->>W: io_req_normal_work_add(): mpscq_push(tctx->task_list)
        W->>T: task_work_add(T, &amp;tctx->task_work, TWA_SIGNAL[_NO_IPI])<br/>set_notify_signal → TIF_NOTIFY_SIGNAL(+IPI)
        T->>T: 返回用户态 get_signal() → task_work_run() → tctx_task_work()
        T->>T: tctx_task_work_run(): mutex_lock(uring_lock),percpu_ref_get
        T->>T: io_req_rw_complete() → io_req_task_complete() → io_req_complete_defer()
        T->>T: ctx_flush_and_put(): 清 IORING_SQ_TASKRUN,__io_submit_flush_completions()<br/>→ io_fill_cqe_req(),io_cqring_wake(),eventfd/超时/poll_wq flush
    else DEFER_TASKRUN(本地队列)
        W->>W: io_req_local_work_add(): mpscq_push(ctx->work_list),置 IORING_SQ_TASKRUN
        W->>T: cq_wait_nr 减到 0(或被强制)→ wake_up_state(submitter_task)
        T->>T: io_cqring_wait() 醒来 → io_run_local_work(ctx, nr_wait, nr_wait)
        T->>T: __io_run_local_work(): 持 uring_lock 弹出并运行回调 → io_submit_flush_completions()
    end
```

完成回调分三类(详见 §4.12、§4.16):**`io_req_task_complete()`** 把请求挂入延迟完成列表;**`io_req_task_submit()`** 在任务上下文重新发起(armed poll 命中、`-EAGAIN` 后的 page 等待、链接的后继);**opcode 专属回调**(`io_req_rw_complete`、`io_poll_task_func`、`io_notif_tw_complete`、`zcrx_notif_tw`、`io_msg_tw_complete` 等)做完自己的收尾后再调前两者之一。无论哪条,只要回调返回时请求已在 `compl_reqs` 上,本轮结束的 `io_submit_flush_completions()` 就会把 CQE 真正写进环并执行 `io_commit_cqring_flush()`(`io_uring/io_uring.h:567(io_commit_cqring_flush)`):唤醒 `poll_wq`、flush 超时、触发 eventfd。

`io_uring_poll()`(`io_uring/io_uring.c:2344(io_uring_poll)`)把 `io_has_work(ctx)` 也报告为 `EPOLLIN`——因为这些工作需要一次内核进入才能变成 CQE。为此 TASK_COMPLETE 的 ring 维护 `IO_RING_F_POLL_ACTIVATED`:没有 epoll 等待者时投递方跳过 `poll_wq` 的唤醒;第一次有人 poll 时 `io_activate_pollwq()`(`io_uring/io_uring.c:2322(io_activate_pollwq)`)通过向提交者投递 `poll_wq_task_work` 来原子地置位并 `wake_up_all()`,之后 `io_req_local_work_add()` 首项入队时经 `io_local_work_wake_poll()` 通知。从唤醒回调里(`IOU_F_TWQ_IN_WAKE`)不能直接 `__wake_up()`,改用 `call_rcu_hurry()` 延迟到干净上下文(§4.7)。

### 3.7 DEFER_TASKRUN 的本地队列与惰性唤醒

`ctx->cq_wait_nr` 是一个三态计数(`io_uring/wait.h:7` 起的注释):

| 值 | 含义 | 谁设置 |
| -- | ---- | ------ |
| `IO_CQ_WAKE_INIT`(-1) | 没有等待者,或本次等待周期的唤醒已被认领 | 创建时;`io_cqring_wait()` 每轮醒来后;非懒入队 `atomic_xchg()` 认领时;`io_loop_wait_finish()`(`io_uring/loop.c:13(io_loop_wait_finish)`) |
| 0 | 倒数已完成,唤醒已发出 | 懒入队 `atomic_dec_and_test()` 归零 |
| n > 0 | 等待者还需要 n 个懒入队 | `io_cq_wait_arm(ctx, nr_wait)`(`io_uring/wait.h:24(io_cq_wait_arm)`) |

流程:`io_cqring_wait()` 在每轮睡前先 `__set_current_state(TASK_INTERRUPTIBLE)`、`atomic_set_release(&cq_wait_nr, nr_wait)`、`smp_mb()`,再检查队列(`io_cqring_wait_schedule()`(`io_uring/wait.c:184(io_cqring_wait_schedule)`));生产者 `mpscq_push()` 里的 `xchg()` 与这个 `smp_mb()` 配对,保证"要么生产者看到新的 `cq_wait_nr`,要么睡眠者看到已入队的工作",不会丢失唤醒。生产者入队后读 `cq_wait_nr`:≤ 0 直接返回;带 `IOU_F_TWQ_LAZY_WAKE` 的(块层完成、poll 命中、zerocopy 通知的最后一片)`atomic_dec_and_test()`,归零才 `wake_up_state()`;不带的(drain、链接、取消等必须及时处理的)用 `atomic_xchg(&cq_wait_nr, IO_CQ_WAKE_INIT)` 抢占唤醒权,旧值 > 0 才唤醒——否则说明懒入队已经唤醒过或别人抢先,不多叫一次。一个慢生产者可能把下一次等待周期的计数提前减掉,结果是"早醒"而非"丢失",可以接受(`io_uring/tw.c:221` 注释)。

懒唤醒的收益:`io_cqring_wait(enter, min_complete = N)` 时,前 N-1 个完成只在队列里累积,第 N 个才把任务叫醒,然后 `io_run_local_work(ctx, nr_wait, nr_wait)` 一轮处理 N 个并批量投递 CQE。`IORING_SETUP_TASKRUN_FLAG` 配合 `io_run_local_work_continue()`(`io_uring/tw.c:310(io_run_local_work_continue)`):当本地工作还有剩余但 `min_events` 已满足时置 `IORING_SQ_TASKRUN`,告诉应用"还有没变成 CQE 的工作,处理完请再进来一次";`__io_run_local_work()` 开始时清掉它。

### 3.8 任务退出、exec 与 ring 销毁:fallback 与 cancel 模式

- **`task_work_add()` 失败**(`-ESRCH`,目标任务的 `task_works == &work_exited`,即它已过 `exit_task_work()`):`io_req_normal_work_add()` 转入 `io_fallback_tw()`(`io_uring/tw.c:46(io_fallback_tw)`),对 `tctx->task` 取一个引用后排到 `system_dfl_wq`。`io_tctx_fallback_work()` 在 kworker(PF_KTHREAD)里运行 `tctx_task_work_run()`,每个请求的 `ts.cancel` 为 true,最后 `put_task_struct()`。
- **任务退出**:`io_uring_cancel_generic()`(`io_uring/cancel.c:605(io_uring_cancel_generic)`)置 `in_cancel`,循环 `io_uring_drop_tctx_refs()` → 对每个登记的 ring `io_uring_try_cancel_requests()`(`io_uring/cancel.c:537(io_uring_try_cancel_requests)`)→ `io_run_task_work()` → 在 `tctx->wait` 上等待 `inflight` 归零。`io_uring_try_cancel_requests()` 对 DEFER_TASKRUN 的 ring 先 `atomic_set(&ctx->cq_wait_nr, 1)` 让本地入队能叫醒自己(`io_uring/cancel.c:548`),并 `io_run_local_work(ctx, INT_MAX, INT_MAX)`。循环退出后 `io_uring_clean_tctx()`(`io_uring/tctx.c:247(io_uring_clean_tctx)`)摘除所有节点并关闭 io-wq;exec 路径(`cancel_all`)再 `io_uring_free_tctx()`。细节归 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)。
- **ring 销毁**:`io_ring_exit_work()` 在等待引用归零的循环里,对 DEFER_TASKRUN ring 调用 `io_cancel_local_task_work()`(`io_uring/io_uring.c:2438`)以取消模式清空 `ctx->work_list`——提交者可能已经退出,不能再指望它来运行。`io_iopoll_try_reap_events()`(`io_uring/io_uring.c:1271(io_iopoll_try_reap_events)`)末尾对 DEFER_TASKRUN ring 也这样做。

### 3.9 与旧版本的差异

以下"本树"事实均已用 `rg` 核实;"旧版"指 6.x 系列,凭记忆描述,标注「推测」处请以旧源码为准:

- **队列是 `mpscq` 而非 `llist`**:`struct io_task_work.node` 虽仍是 `llist_node`,容器却是 `struct mpscq`;`io_uring/mpscq.h:10` 的注释明确对比"LIFO 的 `llist` 需要 `llist_reverse_order()`",本树 `io_uring/` 下没有任何 `llist_add()`/`llist_del_all()` 调用。
- **回调签名是 `io_req_tw_func_t`**:投递前先写 `req->io_task_work.func`,再调用只带 `req`(+`flags`)的 `io_req_task_work_add()`/`__io_req_task_work_add()`;回调参数是 `struct io_tw_req` + `io_tw_token_t`。推测旧版是 `io_req_task_work_add(req, func, ...)` 把回调作为参数、回调收 `struct io_kiocb *` + `bool`/`u32`。
- **没有 `IORING_FEAT_TASKRUN_FLAG`**:`include/uapi/linux/io_uring.h:630`–`:647` 的 features 列表里不存在该位(`rg` 无命中),`IORING_SETUP_TASKRUN_FLAG` 直接可用;推测旧版需要先探测该 feature 位。
- **fallback 工作队列是 `system_dfl_wq`**(`io_uring/tw.c:54`),ring 退出用私有 `iou_wq`(`io_uring/io_uring.c:128(iou_wq)`);`io_uring/` 下没有 `system_wq` 的引用。**tctx 释放用 `kfree_rcu()`**(`io_uring/tctx.c:67`),`io_put_task()` 慢路径用 `guard(rcu)` 读 `req->tctx`(`include/linux/io_uring_types.h:164` 注释"see io_put_task()");推测旧版直接 `kfree()`。
- **poll 等待队列延迟激活**:`IO_RING_F_POLL_ACTIVATED`/`io_activate_pollwq()`/`poll_wq_rcu` 这一整套是 TASK_COMPLETE ring 的配套机制(`io_uring/io_uring.c:3104` 注释);推测旧版 `poll_wq` 总是直接唤醒。

## 4. 关键代码走读

### 4.1 `io_uring/tctx.c:82(io_uring_alloc_task_context)` —— 懒创建 tctx

```c
__cold struct io_uring_task *io_uring_alloc_task_context(struct task_struct *task,
							struct io_ring_ctx *ctx)
{
	struct io_uring_task *tctx;
	int ret;

	tctx = kzalloc_obj(*tctx);
	if (unlikely(!tctx))
		return ERR_PTR(-ENOMEM);
	ret = percpu_counter_init(&tctx->inflight, 0, GFP_KERNEL);   /* 失败则 kfree(tctx) 并返回 */
	tctx->io_wq = io_init_wq_offload(ctx, task);
	if (IS_ERR(tctx->io_wq)) { /* ... percpu_counter_destroy()、kfree(tctx) ... */ }
	tctx->task = task;
	/* ... xa_init_flags(&tctx->xa, XA_FLAGS_ACCOUNT);init_waitqueue_head(&tctx->wait);
	 *     atomic_set(&tctx->in_cancel, 0);atomic_set(&tctx->inflight_tracked, 0); ... */
	mpscq_init(&tctx->task_list, &tctx->task_head);
	INIT_WORK(&tctx->fallback_work, io_tctx_fallback_work);
	init_task_work(&tctx->task_work, tctx_task_work);
	return tctx;
}
```

- 调用者 `__io_uring_add_tctx_node()` 已确认 `current->io_uring == NULL`;分配上下文可睡眠(`GFP_KERNEL`),所以调用点都在进程上下文。`io_init_wq_offload()`(`io_uring/tctx.c:16(io_init_wq_offload)`)会短暂持有 `ctx->uring_lock` 取/建 `ctx->hash_map`,再 `io_wq_create()`(并发上限 `min(sq_entries, 4 * num_online_cpus())`,`io_uring/tctx.c:41`)。
- `task_work` 节点只初始化一次,之后反复 `task_work_add()`/被 `task_work_run()` 取走;`mpscq_init()` 把游标 `task_head` 与 `tail` 都指向 `stub`。
- 返回 `ERR_PTR` 或 tctx;此时**尚未**挂到 `current->io_uring`,由调用者在 `io_tctx_install_node()` 之前才赋值(`io_uring/tctx.c:180`),失败则完整回滚。

### 4.2 `io_uring/tctx.c:145(__io_uring_add_tctx_node)` / `io_uring/tctx.c:199(__io_uring_add_tctx_node_from_submit)` / `io_uring/tctx.h:26(io_uring_add_tctx_node)` —— 登记"此任务用过此 ring"

```c
int __io_uring_add_tctx_node(struct io_ring_ctx *ctx)
{
	struct io_uring_task *tctx = current->io_uring;
	bool new_tctx = false;
	int ret;

	if (unlikely(!tctx)) {                 /* 懒创建 */
		tctx = io_uring_alloc_task_context(current, ctx);
		if (IS_ERR(tctx))
			return PTR_ERR(tctx);
		new_tctx = true;
	}
	/* Re-activate io-wq keepalive on any new io_uring usage. */
	if (tctx->io_wq)
		io_wq_set_exit_on_idle(tctx->io_wq, false);
	if (new_tctx)
		current->io_uring = tctx;
	ret = io_tctx_install_node(ctx, tctx);
	if (!ret)
		return 0;
err_free:
	/* ... new_tctx:清 current->io_uring,销毁 io_wq、xa、inflight ... */
	return ret;
}
```

- 三层包装:`io_uring_add_tctx_node()`(inline)在 `tctx->last == ctx` 时 O(1) 返回,这是每次 `io_uring_enter()` 提交前都要走的热路径(`io_uring/io_uring.c:2740`);`__io_uring_add_tctx_node_from_submit()` 额外做 SINGLE_ISSUER 检查(`io_uring/tctx.c:203`,非提交者得 `-EEXIST`)并更新 `last`;`__io_uring_add_tctx_node()` 是真正干活的,也被 `io_uring_create()`(`io_uring/io_uring.c:3176`)、`io_ringfd_register()`(`io_uring/tctx.c:336`)等非提交路径直接调用(这些路径不更新 `last`)。
- `io_tctx_install_node()`(`io_uring/tctx.c:117(io_tctx_install_node)`)先 `xa_load()` 去重,再 `kmalloc_obj()` 节点、`xa_store()`,最后在 `ctx->tctx_lock` 下 `list_add()`;`node->task = current`。
- `io_wq_set_exit_on_idle(false)`:tctx 在最后一个 ring 节点摘除时会让 io-wq 空闲即退出(`io_uring_del_tctx_node()`),再次使用时必须撤销。`IO_RING_F_IOWQ_LIMITS_SET`(`io_uring/tctx.c:157`):`IORING_REGISTER_IOWQ_MAX_WORKERS` 可能早于本任务首次使用该 ring,新建的 io-wq 要套用 `ctx->iowq_limits`。

### 4.3 `io_uring/tctx.c:218(io_uring_del_tctx_node)` / `io_uring/tctx.c:46(io_uring_free_tctx)` —— 摘除与释放

```c
__cold void io_uring_del_tctx_node(unsigned long index)
{
	struct io_uring_task *tctx = current->io_uring;
	struct io_tctx_node *node;

	/* ... if (!tctx) return;node = xa_erase(&tctx->xa, index);if (!node) return; ... */
	WARN_ON_ONCE(current != node->task);

	mutex_lock(&node->ctx->tctx_lock);
	list_del(&node->ctx_node);
	/* keeps the ctx until the unlock is done, see io_ring_ctx_free() */
	rcu_read_lock();
	mutex_unlock(&node->ctx->tctx_lock);
	rcu_read_unlock();

	if (tctx->last == node->ctx)
		tctx->last = NULL;
	kfree(node);
	if (xa_empty(&tctx->xa) && tctx->io_wq)
		io_wq_set_exit_on_idle(tctx->io_wq, true);
}
```

- 只能由节点所属任务调用(`WARN_ON_ONCE(current != node->task)`),调用者有三:`io_uring_clean_tctx()`(exec/exit)、`io_tctx_exit_cb()`(ring 销毁时投给任务的 task_work)、`__io_uring_add_tctx_node()` 失败回滚。`rcu_read_lock()` 包住 `mutex_unlock()`:ctx 的释放路径在 `mutex_lock(&ctx->tctx_lock)`/`spin_lock(&ctx->completion_lock)` 之间用 RCU 保险(`io_ring_exit_work()` 末尾 `spin_lock(&ctx->completion_lock); spin_unlock(...)`,`io_uring/io_uring.c:2511`),这里保证 `node->ctx` 在放锁前不被回收。
- `io_uring_clean_tctx()` 先 `xa_for_each` 逐个摘除(每个之间 `cond_resched()`),`xa_destroy()` 清理可能的残留,最后 `io_wq_put_and_exit()`——顺序不能反,注释指出 `io_uring_try_cancel_iowq()` 依赖节点在 `uring_lock` 下移除。
- `io_uring_free_tctx()` 断言 `xa` 为空、`io_wq` 为空、`cached_refs` 为 0,然后 `percpu_counter_destroy()` + `kfree_rcu(tctx, rcu)`,并清 `tsk->io_uring`。它在 exec(`cancel_all`)时由任务自己调用,否则由 `__put_task_struct()` → `io_uring_free()` → `__io_uring_free()`(`io_uring/tctx.c:72(__io_uring_free)`,顺带释放 `io_uring_restrict`)调用。

### 4.4 `io_uring/tctx.c:416(__io_uring_fork)` / `include/linux/io_uring.h:32(io_uring_fork)` —— fork 只继承限制

```c
int __io_uring_fork(struct task_struct *tsk)
{
	struct io_restriction *res, *src = tsk->io_uring_restrict;

	/* Don't leave it dangling on error */
	tsk->io_uring_restrict = NULL;

	res = kzalloc_obj(*res, GFP_KERNEL_ACCOUNT);
	if (!res)
		return -ENOMEM;

	tsk->io_uring_restrict = res;
	io_restriction_clone(res, src);
	return 0;
}
```

- `io_uring_fork()`(`include/linux/io_uring.h:32(io_uring_fork)`)只在 `tsk->io_uring_restrict` 非空时调用它,`CONFIG_IO_URING` 关闭时是空 stub(`include/linux/io_uring.h:57`);`copy_process()`(`kernel/fork.c:2015(copy_process)`)在 `dup_task_struct()` 之后 `p->io_uring = NULL; retval = io_uring_fork(p);`(`kernel/fork.c:2228`)。
- 父任务的 tctx、io-wq、task_work 队列一概不继承:子任务没有任何在途请求。继承的只有 `io_uring_restrict`(寄存器/opcode 白名单与 BPF filter,`io_restriction_clone()` 做写时复制),这是安全策略而非资源。
- 失败(`-ENOMEM`)会让 fork 失败(`bad_fork_cleanup_delayacct` → `io_uring_free(p)` 清理半成品,`kernel/fork.c:2662`)。

### 4.5 `io_uring/mpscq.h:68(mpscq_push)` / `io_uring/mpscq.h:98(mpscq_pop)` —— 无锁 FIFO 的一进一出

```c
static inline struct llist_node *mpscq_pop(struct mpscq *q,
					   struct llist_node **headp)
{
	struct llist_node *head = *headp, *next;
	if (head == &q->stub) {
		head = READ_ONCE(head->next);
		if (!head)
			return NULL;
		q->stub.next = NULL;
		*headp = head;
	}
	next = READ_ONCE(head->next);
	if (next) {
		*headp = next;
		return head;
	}
	if (try_cmpxchg(&q->tail, &head, &q->stub)) {
		*headp = &q->stub;
		return head;
	}
	return NULL;
}
```

- `mpscq_push()`(`io_uring/mpscq.h:68(mpscq_push)`)只有 `node->next = NULL; preempt_disable(); prev = xchg(&q->tail, node); WRITE_ONCE(prev->next, node); preempt_enable();`,返回 `prev == &q->stub`,即"入队前队列为空"——这是投递方决定"要不要通知/唤醒"的依据:非空说明已有人通知过,消费者迟早会看到我这一项。`preempt_disable()` 把两步发布之间的窗口限制在不可抢占的几条指令内(中断仍可能插入,所以消费者仍需重试逻辑,但不能自旋等待,见 `io_uring/mpscq.h:73` 注释)。
- pop 的常规路径(`next` 非空)不写 `tail`,只推进游标;只有摘最后一个节点时才 `try_cmpxchg()` 改 `tail`。失败时 `head` 会被更新为新 tail,但函数直接返回 NULL,调用者下次再来;`mpscq_empty()`(`io_uring/mpscq.h:58(mpscq_empty)`)看 `tail == &stub` 不受这个窗口影响。
- `mpscq_pop_emptied()`(`io_uring/mpscq.h:137(mpscq_pop_emptied)`)检查游标是否回到 stub:`tctx_task_work_run()` 据此提前结束一轮("这有助于限制 task_work 运行时间,也保护了正常的 task_work 添加"——即避免消费者长期占着 `uring_lock`)。

### 4.6 `io_uring/tw.h:40(__io_req_task_work_add)` / `io_uring/tw.c:242(io_req_normal_work_add)` —— 分流与普通投递

```c
void io_req_normal_work_add(struct io_kiocb *req)
{
	struct io_uring_task *tctx = req->tctx;
	struct io_ring_ctx *ctx = req->ctx;

	guard(rcu)();   /* SQPOLL can retire the request on push */

	if (!mpscq_push(&tctx->task_list, &req->io_task_work.node))
		return;   /* tw run already pending */

	if (ctx->flags & IORING_SETUP_TASKRUN_FLAG)
		atomic_or(IORING_SQ_TASKRUN, &ctx->rings->sq_flags);
	/* SQPOLL doesn't need the task_work added, it'll run it itself */
	if (ctx->flags & IORING_SETUP_SQPOLL) {
		__set_notify_signal(tctx->task);
		return;
	}

	if (likely(!task_work_add(tctx->task, &tctx->task_work, ctx->notify_method)))
		return;

	io_fallback_tw(tctx);
}
```

- `__io_req_task_work_add()` 只是按 `IORING_SETUP_DEFER_TASKRUN` 二选一,`io_req_task_work_add(req)` 是 `flags = 0` 的快捷方式。输入:`req->io_task_work.func` 已设好;可在任意上下文调用(硬中断、io-wq、其他任务)。`req->tctx` 是**提交时**记录的任务(`io_init_req()`),不是 `current`——所以 io-wq worker 或 SQPOLL 线程完成请求时,投递目标仍是原提交者。
- 只有队列为空时的首项才通知:`tctx->task_work` 是单个 `callback_head`,不能重复挂入;`task_work_run()` 取走后如果队列又非空,下一个 push 会再次 `task_work_add()`。这里直接用 `ctx->rings`(不用 `rings_rcu`),因为非 DEFER_TASKRUN 不支持 resize。
- SQPOLL ring 根本不挂内核 task_work,只置 `TIF_NOTIFY_SIGNAL`:此时 `req->tctx->task` 是 sq 线程自己(SQPOLL ring 的请求由它提交),`__set_notify_signal()` 顺带的 `wake_up_state(TASK_INTERRUPTIBLE)` 把在 `sqd->wait` 上睡眠的它叫醒,由 `io_sq_tw()` 统一运行——sq 线程持有 `uring_lock` 做提交,不需要再与自己竞争。`task_work_add()` 返回 `-ESRCH` 表示任务已过 `exit_task_work()`,转 `io_fallback_tw()`(`io_uring/tw.c:46(io_fallback_tw)`):`get_task_struct(tctx->task)` 后 `queue_work(system_dfl_wq, &tctx->fallback_work)`,已排队则放回引用。任务引用同时保证 `__io_uring_free()` 不会在 drain 完成前释放 tctx。

### 4.7 `io_uring/tw.c:182(io_req_local_work_add)` —— 本地投递与惰性唤醒

```c
void io_req_local_work_add(struct io_kiocb *req, unsigned flags)
{
	struct io_ring_ctx *ctx = req->ctx;
	int nr_wait;

	guard(rcu)();   /* pairs with synchronize_rcu() in io_ring_exit_work() */
	if (req->flags & IO_REQ_LINK_FLAGS)
		flags &= ~IOU_F_TWQ_LAZY_WAKE;

	if (mpscq_push(&ctx->work_list, &req->io_task_work.node)) {
		io_ctx_mark_taskrun(ctx);
		if (data_race(ctx->int_flags) & IO_RING_F_HAS_EVFD)
			io_eventfd_signal(ctx, false, flags & IOU_F_TWQ_IN_WAKE);
		if (data_race(ctx->int_flags) & IO_RING_F_POLL_ACTIVATED)
			io_local_work_wake_poll(ctx, flags);
	}

	nr_wait = atomic_read(&ctx->cq_wait_nr);
	if (nr_wait <= 0)
		return;
	if (flags & IOU_F_TWQ_LAZY_WAKE) {
		if (!atomic_dec_and_test(&ctx->cq_wait_nr))
			return;
	} else if (atomic_xchg(&ctx->cq_wait_nr, IO_CQ_WAKE_INIT) <= 0) {
		return;
	}
	wake_up_state(ctx->submitter_task, TASK_INTERRUPTIBLE);
}
```

- 链接请求强制去掉 `IOU_F_TWQ_LAZY_WAKE`:链接完成会连带推进后继,产生的 CQE 数不确定,不能参与"数够 N 个再醒"的计数。首项入队时的三个通知都面向**不在 `io_cqring_wait()` 里睡着**的观察者:`IORING_SQ_TASKRUN`(轮询 `sq_flags` 的应用,`io_ctx_mark_taskrun()`(`io_uring/tw.c:140(io_ctx_mark_taskrun)`)用 `rcu_dereference(ctx->rings_rcu)`,因为 DEFER_TASKRUN 允许 resize 而投递方可能在 IRQ 里)、eventfd(`IOU_F_TWQ_IN_WAKE` 时经 `call_rcu_hurry` 延迟触发,`io_uring/eventfd.c:54(__io_eventfd_signal)`)、`poll_wq`(epoll)。
- `io_local_work_wake_poll()`(`io_uring/tw.c:165(io_local_work_wake_poll)`):正常上下文直接 `io_poll_wq_wake()`;来自唤醒回调时若 `poll_wq` 有睡眠者且没有 pending 的 RCU 回调(`atomic_xchg(&ctx->poll_wq_rcu_pending, 1)`),`percpu_ref_get()` 后 `call_rcu_hurry(&ctx->poll_wq_rcu, io_poll_wq_wake_rcu)`(`io_uring/tw.c:151(io_poll_wq_wake_rcu)`)在干净上下文里唤醒并放引用。
- 最后一段是 §3.7 的三态计数;`wake_up_state()`(`kernel/sched/core.c:4588(wake_up_state)`)直接叫醒提交者,不经过 `cq_wait`,也不设 `TIF_NOTIFY_SIGNAL`——提交者本来就在 `io_cqring_wait()` 的 `schedule()` 里。

### 4.8 `io_uring/tw.c:63(tctx_task_work_run)` / `io_uring/tw.c:19(ctx_flush_and_put)` —— 按 ctx 分组、批量运行

```c
	struct io_ring_ctx *ctx = NULL;
	struct io_tw_state ts = { };

	while (*count < max_entries) {
		struct llist_node *node = mpscq_pop(&tctx->task_list, &tctx->task_head);
		struct io_kiocb *req;

		if (!node) {            /* 队列空则 break;生产者已发布未链接则放锁、ctx = NULL、cond_resched() */
			if (mpscq_empty(&tctx->task_list))
				break;
			ctx_flush_and_put(ctx, ts);
			cond_resched();
			continue;
		}
		req = container_of(node, struct io_kiocb, io_task_work.node);
		if (req->ctx != ctx) {  /* 按 ctx 分组:换 ring 才重新取 uring_lock */
			ctx_flush_and_put(ctx, ts);
			ctx = req->ctx;
			mutex_lock(&ctx->uring_lock);
			percpu_ref_get(&ctx->refs);
			ts.cancel = io_should_terminate_tw(ctx);
		}
		INDIRECT_CALL_2(req->io_task_work.func, io_poll_task_func, io_req_rw_complete,
				(struct io_tw_req){req}, ts);
		(*count)++;
		/* mpscq_pop_emptied() 为真则 break;need_resched() 则放锁并 cond_resched() */
	}
	ctx_flush_and_put(ctx, ts);
	/* ... in_cancel 时 io_uring_drop_tctx_refs(current);trace_io_uring_task_work_run() ... */
```

- **锁上下文**:进入时不持锁;每个 ctx 第一次出现时 `mutex_lock(&ctx->uring_lock)` + `percpu_ref_get()`;`ctx_flush_and_put()` 负责清 `IORING_SQ_TASKRUN`、`io_submit_flush_completions()` → `mutex_unlock()` → `percpu_ref_put()`。回调通过 `ts` 得知"uring_lock 已持"。
- `ts.cancel` 在换 ctx 时重新计算:任务正在退出(`PF_EXITING`)、当前是 kworker(`PF_KTHREAD`,fallback)或 ring 正在死(`percpu_ref_is_dying`)。三个退出/让出条件:达到 `max_entries`、队列被清空(`pop_emptied`)、`need_resched()`;`max_entries` 由调用者给(`io_run_task_work()` 与 fallback 用 `UINT_MAX`,SQPOLL 用 32/`UINT_MAX`)。
- `tctx_task_work()`(`io_uring/tw.c:127(tctx_task_work)`)只是 `tctx_task_work_run(tctx, UINT_MAX, &count)` 的薄包装,是 `tctx->task_work` 的回调。结尾的 `io_uring_drop_tctx_refs()`:取消过程中本任务每完成一个请求只是 `cached_refs++`,`tctx_inflight()` 看不到,所以 `in_cancel` 时把缓存一次性还给 `percpu_counter`;kworker 没有 tctx 引用可还,故用 `current->io_uring == tctx` 限定。

### 4.9 `io_uring/tw.h:53(io_run_task_work)` / `io_uring/wait.c:34(io_run_task_work_sig)` —— 运行入口

```c
static inline int io_run_task_work(void)
{
	bool ret = false;

	if (test_thread_flag(TIF_NOTIFY_SIGNAL))     /* 可能有标志无工作,先清 */
		clear_notify_signal();
	if (current->flags & PF_IO_WORKER) {          /* worker 永不返回用户态 */
		if (test_thread_flag(TIF_NOTIFY_RESUME)) {
			__set_current_state(TASK_RUNNING);
			resume_user_mode_work(NULL);
		}
		if (current->io_uring) {
			unsigned int count = 0;
			__set_current_state(TASK_RUNNING);
			tctx_task_work_run(current->io_uring, UINT_MAX, &count);
			if (count)
				ret = true;
		}
	}
	if (task_work_pending(current)) {
		__set_current_state(TASK_RUNNING);
		task_work_run();
		ret = true;
	}
	return ret;
}
```

- 先无条件清 `TIF_NOTIFY_SIGNAL`:信号式通知可能在 `task_work_run()` 之后才被设置(`set_notify_signal` 与 `task_work_add` 的 cmpxchg 不原子),留下一个"有标志无工作"的假告警,不清掉会让下次 `io_cqring_wait_schedule()` 误判。`PF_IO_WORKER` 分支:io-wq worker 永不返回用户态,既没有 `get_signal()` 也没有 `exit_to_user_mode_loop()`,所以直接运行自己 tctx 的队列(与 `TIF_NOTIFY_RESUME` 的处理并列)。普通任务:只要 `task_works` 非空就 `task_work_run()`(`kernel/task_work.c:200(task_work_run)`),内核会调用 `tctx_task_work()`。
- 返回"是否做了事":`io_cqring_wait()` 用它决定是否重新检查 `io_should_wake()`;`io_uring_try_cancel_requests()` 把它或进"还有进展"的返回值(`io_uring/cancel.c:590`)。
- `io_run_task_work_sig()`:先处理本地队列(`io_run_local_work(ctx, INT_MAX, IO_LOCAL_TW_DEFAULT_MAX)`),再 `io_run_task_work()`,最后 `task_sigpending()` 时返回 `-EINTR`——供 `io_sync_cancel()` 等需要在内核里循环等待的路径既推进 task_work 又能被信号打断。
- `current_pending_io()`(`io_uring/wait.c:48(current_pending_io)`):`percpu_counter_read_positive(&tctx->inflight)`,`__io_cqring_wait_schedule()`(`io_uring/wait.c:161(__io_cqring_wait_schedule)`)在睡前据此置 `current->in_iowait = 1`,让调度器把它当 IO 等待(唤醒时 `kernel/sched/fair.c:8252` 以 `SCHED_CPUFREQ_IOWAIT` 更新 cpufreq);`IORING_ENTER_NO_IOWAIT` 可关闭(`io_uring/io_uring.c:2592`)。

### 4.10 `io_uring/tw.c:344(__io_run_local_work)` —— 本地队列的运行与 `IORING_SQ_TASKRUN` 的清除

```c
static int __io_run_local_work(struct io_ring_ctx *ctx, io_tw_token_t tw,
			       int min_events, int max_events)
{
	unsigned int loops = 0;
	int ret = 0;

	if (WARN_ON_ONCE(ctx->submitter_task != current))
		return -EEXIST;
	if (ctx->flags & IORING_SETUP_TASKRUN_FLAG)
		atomic_andnot(IORING_SQ_TASKRUN, &ctx->rings->sq_flags);
again:
	if (unlikely(loops && !ret))
		cond_resched();
	tw.cancel = io_should_terminate_tw(ctx);
	min_events -= ret;
	ret = __io_run_local_work_loop(ctx, tw, max_events);
	loops++;

	if (io_run_local_work_continue(ctx, ret, min_events))
		goto again;
	io_submit_flush_completions(ctx);
	if (io_run_local_work_continue(ctx, ret, min_events))
		goto again;

	trace_io_uring_local_work_run(ctx, ret, loops);
	return ret;
}
```

- 前置条件:`ctx->submitter_task == current` 且已持 `uring_lock`。两个入口:`io_run_local_work()` 自己拿锁(`io_uring/cancel.c:580`、`io_cqring_wait()`),`io_run_local_work_locked()`(`io_uring/tw.c:378(io_run_local_work_locked)`)要求调用者持有(`io_uring_enter()` 提交后、`io_iopoll_check()`、`io_run_loop()`(`io_uring/loop.c:66`)),且无本地工作时直接返回 0。
- `__io_run_local_work_loop()`(`io_uring/tw.c:322(__io_run_local_work_loop)`)最多运行 `max_events` 个,`pop()` 返回 NULL 即停;`io_run_local_work_continue()`(`io_uring/tw.c:310(io_run_local_work_continue)`)在"还有待办且未达 `min_events`"时要求再来一轮,否则(已达 `min_events` 但仍有剩余)置 `IORING_SQ_TASKRUN` 让应用稍后再进来。每轮后 `io_submit_flush_completions()`:把本轮完成变成 CQE,然后再判断是否需要继续——有些"完成"要等 flush 后才能满足等待条件(例如 drain)。`loops && !ret` 时 `cond_resched()`:上一轮一个都没弹出但队列非空,说明生产者卡在两步发布之间,让出 CPU 而不是持锁自旋。
- `max_events` 的选择:`io_run_local_work_locked()` 用 `max(IO_LOCAL_TW_DEFAULT_MAX, min_events)`,`io_cqring_wait()` 用 `nr_wait`(等待的 CQE 数),取消路径用 `INT_MAX`。

### 4.11 `io_uring/tw.c:280(io_cancel_local_task_work)` / `io_uring/tw.c:31(io_tctx_fallback_work)` —— 两条队列的兜底

```c
__cold void io_cancel_local_task_work(struct io_ring_ctx *ctx)
{
	struct io_tw_state ts = { .cancel = true };
	struct llist_node *node;

	guard(mutex)(&ctx->uring_lock);
	while (!mpscq_empty(&ctx->work_list)) {
		struct io_kiocb *req;
		node = mpscq_pop(&ctx->work_list, &ctx->work_head);
		if (!node) {        /* a producer is mid-push, wait for it to link */
			cond_resched();
			continue;
		}
		req = container_of(node, struct io_kiocb, io_task_work.node);
		req->io_task_work.func((struct io_tw_req){req}, ts);
	}
	io_submit_flush_completions(ctx);
}
```

- `io_cancel_local_task_work()`:ring 退出(`io_uring/io_uring.c:2438`)或 `io_iopoll_try_reap_events()`(`io_uring/io_uring.c:1295`)时调用,以取消模式清空本地队列;`mpscq_pop()` 返回 NULL 时 `cond_resched()` 等生产者完成链接(这里持 `uring_lock`,但生产者不需要该锁,所以能推进)。注释指出消费者侧本来就被 `uring_lock` 串行化,拿锁即可与正常的 `__io_run_local_work()` 互斥。
- `io_tctx_fallback_work()`(`io_uring/tw.c:31(io_tctx_fallback_work)`):`tctx_task_work_run(tctx, UINT_MAX, &count)` 后 `put_task_struct(tctx->task)`。kworker 的 `PF_KTHREAD` 让 `io_should_terminate_tw()` 为 true,所有请求以取消完成;任务引用保证 `__io_uring_free()` 不会在 drain 完成前释放 tctx(任务本身的 `task_struct` 释放时才调用它)。
- 这两个兜底分别对应"提交者没了但 ring 还在"(本地队列)与"任务没了且不再有 ring 侧流程"(普通队列)。

### 4.12 `io_uring/io_uring.c:1366(io_req_task_complete)` / `io_uring/io_uring.c:1111(io_req_task_submit)` / `io_uring/io_uring.c:1103(io_req_task_cancel)` —— 三个核心回调

```c
static void io_req_task_cancel(struct io_tw_req tw_req, io_tw_token_t tw)
{
	struct io_kiocb *req = tw_req.req;
	io_tw_lock(req->ctx, tw);
	io_req_defer_failed(req, req->cqe.res);
}

void io_req_task_submit(struct io_tw_req tw_req, io_tw_token_t tw)
{
	struct io_kiocb *req = tw_req.req;
	struct io_ring_ctx *ctx = req->ctx;
	io_tw_lock(ctx, tw);
	if (unlikely(tw.cancel))
		io_req_defer_failed(req, -EFAULT);
	else if (req->flags & REQ_F_FORCE_ASYNC)
		io_queue_iowq(req);
	else
		io_queue_sqe(req, 0);
}

void io_req_task_complete(struct io_tw_req tw_req, io_tw_token_t tw)
{
	io_req_complete_defer(tw_req.req);
}
```

- **`io_req_task_complete()`**:最常见。`io_req_complete_defer()`(`io_uring/io_uring.h:554(io_req_complete_defer)`)只是 `wq_list_add_tail(&req->comp_list, &state->compl_reqs)`,真正的 CQE 由随后的 `io_submit_flush_completions()` 批量填写。`io_req_queue_tw_complete()`(`io_uring/io_uring.h:608(io_req_queue_tw_complete)`)是"设置结果 + 挂此回调 + 投递"的组合快捷方式;`io_req_complete_post()`(`io_uring/io_uring.c:981(io_req_complete_post)`)在 LOCKLESS_CQ ring 或 io-wq 完成 drain 请求时也走它(`io_uring/io_uring.c:1001`)。
- **`io_req_task_submit()`**:`io_req_task_queue()`(`io_uring/io_uring.c:1132(io_req_task_queue)`)的搭档,把请求送回提交流程——armed poll 命中后重新 `->issue()`,或 `-EAGAIN` 等待的 page 就绪后重试;`io_queue_next()` 推进链接后继也用它。`REQ_F_FORCE_ASYNC` 的直接给 io-wq。`tw.cancel` 时以 `-EFAULT` 失败。
- **`io_req_task_cancel()`**:`io_req_task_queue_fail()`(`io_uring/io_uring.c:1125(io_req_task_queue_fail)`)先把结果写进 `cqe.res` 再挂它,用于延迟提交失败(drain 被取消、`io_queue_deferred()` 发现前序失败、`cancel.c` 的 defer 链表清理)。它在任务上下文里调用 `io_req_defer_failed()`,完成链接失败传播。
- 三者都以 `io_tw_lock()` 声明依赖 `uring_lock`;`io_req_task_complete()` 不显式调用是因为 `io_req_complete_defer()` 自带 `lockdep_assert_held()`。其它使用者:`io_req_queue_iowq_tw()`(`io_uring/io_uring.c:426(io_req_queue_iowq_tw)`,非 tctx 拥有者要把请求交给 io-wq 时先投回拥有者)、`io_free_req()`(`io_uring/io_uring.c:1067(io_free_req)`)、`io_req_tw_fail_links`(`io_uring/timeout.c:246`)、`io_futex_complete`/`io_futexv_complete`(`io_uring/futex.c:100`)、`io_waitid_cb`(`io_uring/waitid.c:209`)、`io_notif_tw_complete`(`io_uring/notif.c:66`)、uring_cmd 的 `task_work_cb`(`io_uring/uring_cmd.c:136`)等。

### 4.13 `io_uring/io_uring.c:651(io_put_task)` / `io_uring/io_uring.c:667(io_task_refs_refill)` —— 任务引用的批量缓存

```c
static inline void io_put_task(struct io_kiocb *req)
{
	struct io_uring_task *tctx = req->tctx;

	if (likely(tctx->task == current)) {
		tctx->cached_refs++;
	} else {
		guard(rcu)();

		percpu_counter_sub(&tctx->inflight, 1);
		if (unlikely(atomic_read(&tctx->in_cancel)))
			wake_up(&tctx->wait);
		put_task_struct(tctx->task);
	}
}
```

- `io_get_task_refs(nr)`(提交路径每个请求一次)`cached_refs -= nr`,为负时 `io_task_refs_refill()`(`io_uring/io_uring.c:667(io_task_refs_refill)`)一次补 1024 个:`percpu_counter_add(&tctx->inflight, refill)` + `refcount_add(refill, &current->usage)`——`inflight` 统计的是"预取的引用数",不是请求本身。
- `io_put_task()` 由 `io_free_batch_list()`(`io_uring/io_uring.c:1193`)在每个请求释放时调用:提交者本人完成时只是一次整数加法;io-wq worker 或 SQPOLL 线程完成别人的请求时走慢路径——`percpu_counter_sub()`、任务正在取消则 `wake_up(&tctx->wait)` 让 `io_uring_cancel_generic()` 重新统计、`put_task_struct()`。`guard(rcu)` 保护 `req->tctx` 不被 `kfree_rcu()` 回收;`io_uring_drop_tctx_refs()`(`io_uring/io_uring.c:676(io_uring_drop_tctx_refs)`)把缓存一次性归还,是取消循环能看到 `inflight == 0` 的前提。

### 4.14 `kernel/task_work.c:59(task_work_add)` / `include/linux/sched/signal.h:371(set_notify_signal)` —— `TWA_SIGNAL` 与 `TWA_SIGNAL_NO_IPI` 的差别

```c
int task_work_add(struct task_struct *task, struct callback_head *work,
		  enum task_work_notify_mode notify)
{
	struct callback_head *head;

	head = READ_ONCE(task->task_works);
	do {
		if (unlikely(head == &work_exited))
			return -ESRCH;
		work->next = head;
	} while (!try_cmpxchg(&task->task_works, &head, work));
	switch (notify) {
	case TWA_SIGNAL:
		set_notify_signal(task);
		break;
	case TWA_SIGNAL_NO_IPI:
		__set_notify_signal(task);
		break;
	/* ... TWA_NONE / TWA_RESUME / TWA_NMI_CURRENT ... */
	}
	return 0;
}
```

```c
static inline bool __set_notify_signal(struct task_struct *task)
{
	return !test_and_set_tsk_thread_flag(task, TIF_NOTIFY_SIGNAL) &&
	       !wake_up_state(task, TASK_INTERRUPTIBLE);
}
static inline void set_notify_signal(struct task_struct *task)
{
	if (__set_notify_signal(task))
		kick_process(task);
}
```

- `task_works` 是无锁 LIFO 单链表;`work_exited` 哨兵让 `task_work_run()` 在任务退出后把链表头固定住(`kernel/task_work.c:214`),此后 `task_work_add()` 返回 `-ESRCH`。
- `TWA_SIGNAL`:`set_notify_signal()` → `__set_notify_signal()`(`include/linux/sched/signal.h:361(__set_notify_signal)`)用 `test_and_set_tsk_thread_flag(TIF_NOTIFY_SIGNAL)`,若首次置位且任务不在 `TASK_INTERRUPTIBLE` 睡眠(`!wake_up_state()` 失败)则 `kick_process()` 发 IPI,迫使运行在用户态或不可中断睡眠中的任务尽快经过 `exit_to_user_mode_loop()`。
- `TWA_SIGNAL_NO_IPI`:只置标志。任务正在用户态运行时不会被中断,要等它下次系统调用/异常/时间片中断;正在 `io_cqring_wait()` 里 `schedule()` 时由别的唤醒机制(例如 `io_cqring_wake()`)叫醒。这就是 `IORING_SETUP_COOP_TASKRUN`"省一个 IPI、不打断用户态"的全部实现——队列与运行逻辑完全不变。`IORING_SETUP_SQPOLL` 也把 `notify_method` 设为 `NO_IPI`(`io_uring/io_uring.c:3126` 注释:"For SQPOLL, we just need a wakeup, always"),不过 `io_req_normal_work_add()` 对 SQPOLL ring 在 `task_work_add()` 之前就返回了,实际只依颞 `__set_notify_signal()` 叫醒 sq 线程。

### 4.15 `io_uring/wait.c:207(io_cqring_wait)` / `io_uring/wait.h:24(io_cq_wait_arm)` —— 惰性唤醒的消费者侧

```c
	do {
		unsigned long check_cq;

		if (ctx->flags & IORING_SETUP_DEFER_TASKRUN) {
			io_cq_wait_arm(ctx, nr_wait);
		} else {
			prepare_to_wait_exclusive(&ctx->cq_wait, &iowq.wq,
							TASK_INTERRUPTIBLE);
		}
		ret = io_cqring_wait_schedule(ctx, &iowq, ext_arg, start_time);
		__set_current_state(TASK_RUNNING);
		atomic_set(&ctx->cq_wait_nr, IO_CQ_WAKE_INIT);

		if (io_local_work_pending(ctx))
			io_run_local_work(ctx, nr_wait, nr_wait);
		io_run_task_work();
		/* ... ret < 0 则 break;check_cq 处理;io_should_wake() 则返回 0;重算 nr_wait ... */
	} while (1);
```

- 非 DEFER_TASKRUN 挂到 `ctx->cq_wait`(`finish_wait()` 在循环后);DEFER_TASKRUN 则用 `cq_wait_nr` 计数替代等待队列,唤醒由 `io_req_local_work_add()` 的 `wake_up_state()` 完成。`io_cq_wait_arm()`(`io_uring/wait.h:24(io_cq_wait_arm)`)的 `__set_current_state(TASK_INTERRUPTIBLE)` + `atomic_set_release(&cq_wait_nr, nr_wait)` + `smp_mb()` 与 `mpscq_push()` 的 `xchg()` 配对:任务状态先于计数可见,生产者要么看到新的 `cq_wait_nr`,要么睡眠者看到已入队的工作。
- 醒来后先把 `cq_wait_nr` 重置为 `IO_CQ_WAKE_INIT`(本次等待周期结束),再按 `nr_wait` 运行本地队列——一轮处理 N 个并批量投递 CQE,然后 `io_run_task_work()` 处理普通队列。注释说明无论超时与否都要在 `io_should_wake()` 之前跑 task_work,避免把已就绪的请求拖到下一次等待。进入循环前 `io_allowed_run_tw()` 失败返回 `-EEXIST`(`io_uring/wait.c:217`),并先 `io_run_local_work(ctx, min_events, max(IO_LOCAL_TW_DEFAULT_MAX, min_events))` + `io_run_task_work()`(`io_uring/wait.c:219`)。主循环的其余部分归 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)。

### 4.16 `io_uring/rw.c:580(io_complete_rw)` / `io_uring/rw.c:567(io_req_rw_complete)` / `io_uring/io_uring.c:1525(io_poll_issue)` —— 两类典型使用者

```c
static void io_complete_rw(struct kiocb *kiocb, long res)
{
	struct io_rw *rw = container_of(kiocb, struct io_rw, kiocb);
	struct io_kiocb *req = cmd_to_io_kiocb(rw);
	if (kiocb->ki_flags & IOCB_WRITE)   /* ring owner may block in freeze_super() */
		io_req_end_write(req);
	__io_complete_rw_common(req, res);
	io_req_set_res(req, io_fixup_rw_res(req, res), 0);
	req->io_task_work.func = io_req_rw_complete;
	__io_req_task_work_add(req, IOU_F_TWQ_LAZY_WAKE);
}

void io_req_rw_complete(struct io_tw_req tw_req, io_tw_token_t tw)
{
	struct io_kiocb *req = tw_req.req;
	io_req_io_notify(req);
	/* ... 归还 provided buffer(io_put_kbuf)、io_req_rw_cleanup() ... */
	io_req_task_complete(tw_req, tw);
}
```

- **rw 侧**:`io_complete_rw()` 是 `kiocb->ki_complete`,在块层完成路径(通常是硬/软中断)或 io-wq worker 同步完成时调用:只做结果修正与 `IOU_F_TWQ_LAZY_WAKE` 投递,不碰任何锁;写请求提前 `io_req_end_write()`,注释说明 ring 拥有者可能在 task_work 运行前卡在 `freeze_super()`。`io_req_rw_complete()` 在 task_work 中执行:归还选中的 buffer、清理 `async_data`,最后 `io_req_task_complete()`;它是 `INDIRECT_CALL_2` 的两个热目标之一。
- **poll 侧**:`__io_poll_execute()`(`io_uring/poll.c:223(__io_poll_execute)`)被唤醒回调调用时写 `io_poll_task_func` 并(除非 `REQ_F_POLL_NO_LAZY`)带 `IOU_F_TWQ_LAZY_WAKE` 投递(`io_uring/poll.c:233`),这是 DEFER_TASKRUN 惰性唤醒的主要来源之一;`io_poll_task_func()`(`io_uring/poll.c:360(io_poll_task_func)`)在 task_work 里调 `io_poll_check_events()`(`io_uring/poll.c:254(io_poll_check_events)`)用 `vfs_poll()` 复核事件,再对 multishot/armed poll 请求调用 `io_poll_issue()`(`io_uring/io_uring.c:1525(io_poll_issue)`,`io_uring/poll.c:337`)重新执行 opcode。`io_poll_issue()` 以 `IO_URING_F_NONBLOCK | IO_URING_F_MULTISHOT | IO_URING_F_COMPLETE_DEFER` 调 `__io_issue_sqe()`:`COMPLETE_DEFER` 要求完成必须走 `io_req_complete_defer()`,`NONBLOCK` 让 `-EAGAIN` 可以再次排队——因为此时持有 `uring_lock`。
- 其它投递点:`io_notif_tw_complete` 只有在最后一片时才带 `IOU_F_TWQ_LAZY_WAKE`(`io_uring/notif.c:65`);waitid/futex 的唤醒回调带 `IOU_F_TWQ_IN_WAKE`(`io_uring/waitid.c:284`、`io_uring/futex.c:202`);`io_msg_remote_post()` 伪造 `tctx = NULL` 的请求后用 `io_req_task_work_add_remote()` 投到目标 ring 的本地队列,回调 `io_msg_tw_complete()`(`io_uring/msg_ring.c:73(io_msg_tw_complete)`)用 `io_add_aux_cqe()` 在提交者上下文投 CQE 并 `kfree_rcu(req, rcu_head)`。

## 5. 配置与开关

| Kconfig / 选项 | 位置 | 影响 |
| -------------- | ---- | ---- |
| `CONFIG_IO_URING` | `init/Kconfig:1965` | 默认 `y`,`select IO_WQ`。关闭后 `include/linux/io_uring.h:39` 起的 stub 生效:`io_uring_task_cancel()`/`io_uring_files_cancel()`/`io_uring_free()`/`io_uring_fork()` 全为空,`task_struct` 不再有 `io_uring`/`io_uring_restrict` 字段(`include/linux/sched.h:1211`) |
| `CONFIG_IO_WQ` | 由 `IO_URING` `select` | `io_init_wq_offload()` → `io_wq_create()`;关闭 io_uring 时 tctx 根本不存在 |
| `CONFIG_PROVE_LOCKING` / `CONFIG_IRQ_WORK` | — | 前者启用 `io_tw_lock()` 的 `lockdep_assert_held(&ctx->uring_lock)`、`io_lockdep_assert_cq_locked()` 的 `current == ctx->submitter_task` 断言、`io_ctx_mark_taskrun()` 的 `lockdep_assert_in_rcu_read_lock()`;后者是 `task_work_add()` 的 `TWA_NMI_CURRENT` 分支,io_uring 不使用 |

`IORING_SETUP_*` 对 task_work 路径的影响(`io_uring_sanitise_params()`(`io_uring/io_uring.c:2897(io_uring_sanitise_params)`)校验组合,`io_uring_create()`(`io_uring/io_uring.c:3074(io_uring_create)`)推导内部状态):

| flag | 校验 | 对 task_work 的影响 |
| ---- | ---- | ------------------ |
| (无) | — | `notify_method = TWA_SIGNAL`;完成投递到 `tctx->task_list`,`task_work_add()` 发 IPI |
| `IORING_SETUP_COOP_TASKRUN` | 不能与 SQPOLL 同用(`io_uring/io_uring.c:2917`) | `notify_method = TWA_SIGNAL_NO_IPI`:不发 IPI,任务下次进入内核才跑;可与 `TASKRUN_FLAG` 同用 |
| `IORING_SETUP_TASKRUN_FLAG` | 必须与 COOP/DEFER 之一同用(`io_uring/io_uring.c:2923`) | 允许内核置 `IORING_SQ_TASKRUN`;`io_req_normal_work_add()` 首项、`io_ctx_mark_taskrun()`、`io_run_local_work_continue()`、resize(`io_uring/register.c:729`)都会置位,`ctx_flush_and_put()`/`__io_run_local_work()` 清除 |
| `IORING_SETUP_SINGLE_ISSUER` | — | `submitter_task = get_task_struct(current)`(`io_uring/io_uring.c:3166`);其他任务提交得 `-EEXIST`(`io_uring/tctx.c:203`) |
| `IORING_SETUP_DEFER_TASKRUN` | 必须与 SINGLE_ISSUER 同用(`io_uring/io_uring.c:2937`),不能与 SQPOLL 同用 | 投递改走 `ctx->work_list`;`!IOPOLL` 时 `IO_RING_F_TASK_COMPLETE` + `LOCKLESS_CQ`(`io_uring/io_uring.c:3096`),延迟激活 `poll_wq`;`io_uring_enter()` 提交后 `io_run_local_work_locked()`;`io_cqring_wait()` 用 `cq_wait_nr` 惰性唤醒;允许 `IORING_REGISTER_RESIZE_RINGS`(`io_uring/register.c:526`) |
| `IORING_SETUP_SQPOLL` | 不能与 COOP/TASKRUN_FLAG/DEFER 同用 | `io_req_normal_work_add()` 不挂内核 task_work,只 `__set_notify_signal()`,由 `io_sq_thread()` 的 `io_sq_tw()` 运行;`io_ring_exit_work()` 末尾也会 `synchronize_rcu()`(`io_uring/io_uring.c:2515`) |
| `IORING_ENTER_NO_IOWAIT` | `io_get_ext_arg()`(`io_uring/io_uring.c:2586(io_get_ext_arg)`) | 默认 `ext_arg->iowait = true`,`io_cqring_wait()` 睡前若 `current_pending_io()` 则 `current->in_iowait = 1`;该标志让应用声明"别把我算作 IO 等待",`IORING_FEAT_NO_IOWAIT` 对外通告此能力(`include/uapi/linux/io_uring.h:647`) |

tracepoint(`include/trace/events/io_uring.h`):

| tracepoint | 位置 | 触发点 | 字段 |
| ---------- | ---- | ------ | ---- |
| `io_uring_task_work_run` | `include/trace/events/io_uring.h:601(io_uring_task_work_run)` | `tctx_task_work_run()` 结束(`io_uring/tw.c:124(trace_io_uring_task_work_run)`),fallback 路径也会触发 | `tctx`、`count` |
| `io_uring_local_work_run` | `include/trace/events/io_uring.h:653(io_uring_local_work_run)` | `__io_run_local_work()` 结束(`io_uring/tw.c:374(trace_io_uring_local_work_run)`) | `ctx`、`count`、`loops` |
| `io_uring_task_add` | `include/trace/events/io_uring.h:449(io_uring_task_add)` | `__io_poll_execute()` 投递 poll task_work 前(`io_uring/poll.c:230(trace_io_uring_task_add)`) | `req`、`user_data`、`opcode`、`mask` |
| `io_uring_complete` / `io_uring_cqring_wait` | `include/trace/events/io_uring.h:321(io_uring_complete)`、`include/trace/events/io_uring.h:255(io_uring_cqring_wait)` | CQE 真正写入环时(见 02)/ `io_cqring_wait()` 进入循环前(`io_uring/wait.c:273`) | 与上面几个对照可以看出"投递 → 运行 → CQE"的延迟,评估惰性唤醒效果 |

## 6. 与其他模块的交互

### 6.1 上下游关系

- **task_work 核心**(`kernel/task_work.c`):`task_work_add()`/`task_work_run()`/`task_work_cancel_match()`;信号返回路径 `exit_to_user_mode_loop()` → `arch_do_signal_or_restart()` → `get_signal()` 见 [../syscall/09-user-kernel.md](../syscall/09-user-kernel.md),`TIF_NOTIFY_SIGNAL`/`kick_process()` 见 [../process/58-signal.md](../process/58-signal.md)。
- **进程生命周期**:`copy_process()`/`__put_task_struct()` 的钩子(`kernel/fork.c:2228`、`kernel/fork.c:773(io_uring_free)`)见 [../process/04-process.md](../process/04-process.md);`task_struct->io_uring`/`PF_IO_WORKER`/`PF_EXITING` 字段见 [../process/06-task-struct.md](../process/06-task-struct.md);`do_exit()` 中 `io_uring_files_cancel()` 位于 `exit_signals()` 之前、`exit_files()`/`exit_task_work()` 之前的顺序决定了取消循环能以正常模式完成请求。
- **工作队列**:tctx 的 `fallback_work` 排到 `system_dfl_wq`(unbound),ring 的 `exit_work` 排到私有 `iou_wq`(`io_uring/io_uring.c:2539`);io-wq worker 创建请求本身也是通过向拥有者任务投递 task_work(`io_queue_worker_create()`(`io_uring/io-wq.c:394(io_queue_worker_create)`)→ `task_work_add(..., TWA_SIGNAL)`(`io_uring/io-wq.c:417`);退出时 `io_wq_cancel_tw_create()`(`io_uring/io-wq.c:1462(io_wq_cancel_tw_create)`)用 `io_task_work_match()`(`io_uring/io-wq.c:1439(io_task_work_match)`)按 wq 匹配并 `task_work_cancel_match()`,单个 worker 退出用 `io_task_worker_match()`(`io_uring/io-wq.c:229(io_task_worker_match)`)。workqueue 概念见 [../sync/21-workqueue.md](../sync/21-workqueue.md),io-wq 细节见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md)。
- **同步原语**:`mpscq` 的 `xchg()`/`try_cmpxchg()` 与 `io_cq_wait_arm()` 的 `smp_mb()`/`atomic_set_release()` 配对见 [../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md);`ctx->rings_rcu`/`kfree_rcu(tctx)`/`call_rcu_hurry()`/`synchronize_rcu()` 见 [../sync/20-rcu.md](../sync/20-rcu.md);`ctx->cq_wait`/`tctx->wait`/`poll_wq` 与 `wake_up_state()` 见 [../sync/49-wait-queue.md](../sync/49-wait-queue.md);`uring_lock`/`tctx_lock`/`completion_lock` 的层级见 [01-io-uring-setup.md](./01-io-uring-setup.md)。
- **io_uring 内部**:请求对象与 `io_put_task()`/`cached_refs` 见 [03-io-uring-request.md](./03-io-uring-request.md);CQE 投递与 `io_cqring_wait()` 主循环见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md);SQPOLL 线程的 `io_sq_tw()` 与 NAPI 忙轮询见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md);eventfd 见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md);取消/退出循环 `io_uring_cancel_generic()`、`io_sync_cancel()` 的 `io_run_task_work_sig()` 见 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md);zerocopy 通知的 `IOU_F_TWQ_LAZY_WAKE` 见 [11-io-uring-net.md](./11-io-uring-net.md);zcrx 要求 DEFER_TASKRUN 见 [12-io-uring-zcrx.md](./12-io-uring-zcrx.md);`io_run_loop()`(BPF loop)也用 `io_cq_wait_arm()`/`io_run_local_work_locked()` 见 [16-io-uring-bpf.md](./16-io-uring-bpf.md);`IORING_REGISTER_RING_FDS` 与 `IORING_REGISTER_RESTRICTIONS_TASK` 的注册入口见 [17-io-uring-misc.md](./17-io-uring-misc.md)。

### 6.2 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建 / mmap / 销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers / files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写 / splice / fsync / advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close、文件系统元数据操作、uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll / epoll / timeout / eventfd / clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work(本篇) |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- `Documentation/networking/iou-zcrx.rst:76` —— 零拷贝接收对 `IORING_SETUP_SINGLE_ISSUER` + `IORING_SETUP_DEFER_TASKRUN` 的硬性要求
- `Documentation/admin-guide/sysctl/kernel.rst:496(io_uring_disabled)` —— `io_uring_disabled`/`io_uring_group` 全局开关
- `Documentation/RCU/whatisRCU.rst` —— `call_rcu()`/`synchronize_rcu()` 的语义(`call_rcu_hurry()`/`kfree_rcu()` 同族);unbound workqueue 见 `Documentation/core-api/workqueue.rst`
- `include/uapi/linux/io_uring.h` —— `IORING_SETUP_COOP_TASKRUN`(`include/uapi/linux/io_uring.h:189`)、`IORING_SETUP_TASKRUN_FLAG`(`:196`)、`IORING_SETUP_SINGLE_ISSUER`(`:202`)、`IORING_SETUP_DEFER_TASKRUN`(`:209`)、`IORING_SQ_TASKRUN`(`:578`)、`IORING_ENTER_NO_IOWAIT`(`:609`)、`IORING_REGISTER_RING_FDS`(`:681`)的 uAPI 定义与注释
- `include/linux/io_uring_types.h`、`io_uring/mpscq.h`、`io_uring/tw.h`、`io_uring/wait.h`、`include/trace/events/io_uring.h` —— 数据结构与算法的头部注释本身就是最权威的设计说明;tracepoint 定义见 §5
- 相关文档(本系列):[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)、[03-io-uring-request.md](./03-io-uring-request.md)、[05-io-uring-io-wq.md](./05-io-uring-io-wq.md)、[06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md)、[13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)、[16-io-uring-bpf.md](./16-io-uring-bpf.md)、[17-io-uring-misc.md](./17-io-uring-misc.md)
- 跨目录:[../syscall/09-user-kernel.md](../syscall/09-user-kernel.md)、[../process/04-process.md](../process/04-process.md)、[../process/06-task-struct.md](../process/06-task-struct.md)、[../process/58-signal.md](../process/58-signal.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)、[../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/49-wait-queue.md](../sync/49-wait-queue.md)、[../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md)
