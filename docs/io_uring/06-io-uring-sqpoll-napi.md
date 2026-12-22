# 06 SQPOLL 与 NAPI 忙轮询

> **对应源码**:`io_uring/sqpoll.c`、`io_uring/sqpoll.h`、`io_uring/napi.c`、`io_uring/napi.h`、`io_uring/io_uring.c`、`io_uring/register.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 的常规用法是应用自己调用 `io_uring_enter(2)` 提交 SQE、收割 CQE。本篇讲两个"让内核代替应用去驱动/等待"的机制。**SQPOLL**(SQ polling,提交队列轮询)创建一个专用内核线程 `iou-sqp-<pid>`,由它代替应用轮询 SQ ring:发现新 SQE 就在内核态代为提交;在 `IORING_SETUP_IOPOLL` 模式下还代为轮询块设备收割完成;应用只需在 `sq_flags` 中看到 `IORING_SQ_NEED_WAKEUP` 时调用 `io_uring_enter(IORING_ENTER_SQ_WAKEUP)` 把它叫醒。**NAPI busy poll**(忙轮询)则让 `io_cqring_wait()`(或 SQ 线程空闲时)直接调用网卡的 `napi->poll()`,绕开"硬中断 → 软中断 `net_rx_action()` → 唤醒"的路径,用 CPU 周期换延迟。

入口:SQPOLL 的线程在 `io_uring_setup()` → `io_uring_create()` → `io_uring/sqpoll.c:485(io_sq_offload_create)` 中创建,主循环是 `io_uring/sqpoll.c:303(io_sq_thread)`;NAPI 的控制面是 `io_uring_register(IORING_REGISTER_NAPI)`(`io_uring/register.c:971`),数据面是 `io_uring/napi.h:29(io_napi_busy_loop)`(应用等待 CQE 时)与 `io_uring/napi.c:393(io_napi_sqpoll_busy_poll)`(SQ 线程每轮)。

本篇结构:§2 数据结构 → §3 流程(创建握手、主循环状态机、应用侧 `NEED_WAKEUP` 握手、销毁三阶段、park 协议、NAPI 注册/追踪/轮询)→ §4 逐函数走读 → §5 Kconfig/sysctl/tracepoint/fdinfo → §6 上下游、与旧版本差异、系列索引 → §7 参考资料。io-wq 内部归 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md),`io_submit_sqes()`/`io_do_iopoll()` 内部归 02/09 篇,task_work 归 [15-io-uring-task-work.md](./15-io-uring-task-work.md),网络 opcode 归 [11-io-uring-net.md](./11-io-uring-net.md)。

## 2. 关键数据结构

### 2.1 `struct io_sq_data`:SQ 线程与它的"主人"们

定义于 `io_uring/sqpoll.h:3`。一个 `io_sq_data`(下文简称 sqd)代表一个 SQ 线程,**可被同进程的多个 ring 共享**(`IORING_SETUP_ATTACH_WQ`),因此它从 `io_ring_ctx` 中拆出来单独管理,并由 `ctx->sq_data` 反向引用。以源码为准:本树**没有** `parked`、`stop`、`pending_kthread`、`completion`、`workdt_ms` 这类字段,park 状态由 `park_pending` 计数 + `SHOULD_PARK` 位表达,线程退出时没有任何 `completion` 可等(见 §4.7)。

| 字段 | 含义 | 源码依据 |
| --- | --- | --- |
| `refs` / `free_refs` | 两个计数:`refs` 是 ring 侧引用(新建置 1,`ATTACH_WQ` 共享时 `refcount_inc`),归零时 `io_put_sq_data` 通知线程停止;`free_refs` 是释放计数,初值 2——"一份属于所有 ring,一份属于线程,最后放手者 `kfree`",双方互不等待 | `io_uring/sqpoll.c:180`、`:181`、`:154`、`:71(io_sq_data_release)` 及注释 `:67-70` |
| `park_pending` | 正在请求 park 的调用者个数;线程在 `wait_event(sqd->wait, !park_pending)` 上等它归零 | `io_uring/sqpoll.c:274` |
| `lock` | 保护 `thread` 与 `ctx_list` 的 mutex;`sqpoll_task_locked()` 要求持有它 | `io_uring/sqpoll.h:35(sqpoll_task_locked)` |
| `ctx_list` | 共享此线程的所有 ctx,节点是 `ctx->sqd_list` | `io_uring/sqpoll.c:116`、`:365`、`:378`、`:403` |
| `thread` / `task_pid` / `task_tgid` | `__rcu` 的 `task_struct *`,线程退出时置 `NULL`,此后 `io_uring_enter()` 返回 `-EOWNERDEAD`;`task_pid` 先存创建者 pid 用于线程名,线程启动后改成自己的 pid(供 fdinfo);`task_tgid` 用于 `ATTACH_WQ` 的同进程校验 | `io_uring/sqpoll.c:457`、`io_uring/io_uring.c:2729`、`io_uring/sqpoll.c:320-324`、`:151`、`:559-560` |
| `wait` | 线程睡眠的等待队列;应用 `IORING_ENTER_SQ_WAKEUP`、`io_iopoll_req_issued()`、`io_register_enable_rings()`、`io_sq_thread_unpark()` 都 `wake_up` 它 | `io_uring/io_uring.c:1412`、`:2734`、`io_uring/register.c:295`、`io_uring/sqpoll.c:48` |
| `sq_thread_idle` | 空闲多少 jiffies 后睡眠;取所有 ctx 的 `ctx->sq_thread_idle` 最大值 | `io_uring/sqpoll.c:111(io_sqd_update_thread_idle)` |
| `sq_cpu` | `SQ_AFF` 时由应用指定;否则线程启动后填 `raw_smp_processor_id()`,每次 park/睡眠醒来都刷新,供 fdinfo 输出 | `io_uring/sqpoll.c:326-331`、`:276`、`:361`、`:435` |
| `work_time` | 线程累计工作时间(系统态 CPU,微秒),由 `io_sq_update_worktime()` 累加,fdinfo `SqWorkTime` 输出 | `io_uring/sqpoll.c:207`、`io_uring/fdinfo.c:205` |
| `state` | 位图:`IO_SQ_THREAD_SHOULD_STOP`(0)、`IO_SQ_THREAD_SHOULD_PARK`(1)、`IO_SQ_THREAD_EXITING`(2) | `io_uring/sqpoll.c:29` |

### 2.2 `struct io_ring_ctx` 中与 SQPOLL 相关的字段

| 字段 | 含义 | 定义位置 |
| --- | --- | --- |
| `sq_data` / `sqd_list` | 所属 sqd(`io_sq_thread_finish()` 释放后置 `NULL`)/ 挂到 `sqd->ctx_list` 的节点 | `include/linux/io_uring_types.h:482`、`:485` |
| `sq_creds` | SQ 线程提交时 `override_creds()` 用的凭据 = 创建 ring 时的 `get_current_cred()`;`io_ring_ctx_free()` 中 `put_cred` | `include/linux/io_uring_types.h:481`、`io_uring/sqpoll.c:515`、`io_uring/io_uring.c:2265` |
| `sq_thread_idle` | 本 ring 的空闲阈值(毫秒转 jiffies,0 则 `HZ`) | `include/linux/io_uring_types.h:352`、`io_uring/sqpoll.c:517-519` |
| `sqo_sq_wait` | SQ 满时应用睡眠的等待队列;`__io_sq_thread()` 取走 SQE 后唤醒 | `include/linux/io_uring_types.h:484`、`io_uring/sqpoll.c:255-256` |
| `notify_method` | SQPOLL(或 `COOP_TASKRUN`)下固定为 `TWA_SIGNAL_NO_IPI`;且 `io_req_normal_work_add()` 对 SQPOLL 根本不 `task_work_add()`,只 `__set_notify_signal()` | `io_uring/io_uring.c:3129-3133`、`io_uring/tw.c:262-264` |
| `submitter_task` | 仅 `IORING_SETUP_SINGLE_ISSUER` 时记录创建者;SQPOLL 下 `io_uring_enter()` 不经 `io_uring_add_tctx_node()`,它主要影响 `io_uring_register()` 的 `-EEXIST` 检查与 `msg_ring` 的跨环投递 | `io_uring/io_uring.c:3166-3168`、`io_uring/register.c:814`、`io_uring/msg_ring.c:245` |
| `iopoll_list` | IOPOLL 请求链表;注释明确 SQPOLL 下只有 `io_sq_thread()` 操作它,不需要额外锁 | `include/linux/io_uring_types.h:380-388` |
| `napi_list` / `napi_lock` / `napi_busy_poll_dt` / `napi_prefer_busy_poll` / `napi_track_mode` / `napi_ht` | NAPI 追踪:按插入顺序的链表、自旋锁、默认轮询时长(ktime)、是否偏好 busy poll、追踪模式、16 桶哈希表(`DECLARE_HASHTABLE(napi_ht, 4)`);整段在 `CONFIG_NET_RX_BUSY_POLL` 下 | `include/linux/io_uring_types.h:538-547` |

`IORING_SETUP_CQE_MIXED` 与 SQPOLL 无关——它只允许在 `IORING_SETUP_CQE32` ring 上投递 16 字节 CQE,`io_uring_sanitise_params()` 仅禁止它与 `CQE32` 同时出现(`io_uring/io_uring.c:2945`)。

### 2.3 NAPI 侧的结构与常量

| 结构 / 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `struct io_napi_entry` / `NAPI_TIMEOUT` | 一个被追踪的 NAPI:`napi_id`、`list`(挂在 `ctx->napi_list`)、`timeout`(过期时刻,`60 * HZ`)、`node`(哈希节点)、`rcu` | `io_uring/napi.c:11`、`:9` |
| `struct io_uring_napi` / `enum io_uring_napi_op` | uAPI 参数:`busy_poll_to`(微秒)、`prefer_busy_poll`、`opcode`(`IO_URING_NAPI_REGISTER_OP`=0 向后兼容、`STATIC_ADD_ID`=1、`STATIC_DEL_ID`=2)、`op_param`(REGISTER 时是追踪模式;ADD/DEL 时是 napi_id)、`pad`/`resv` 必须为 0 | `include/uapi/linux/io_uring.h:936`、`:919` |
| `IO_URING_NAPI_TRACKING_DYNAMIC`(0)/ `_STATIC`(1)/ `_INACTIVE`(255) | 追踪模式:动态 = arm poll 时自动记录 socket 的 `sk_napi_id` 并会过期;静态 = 应用显式 ADD/DEL、永不过期;INACTIVE = 未启用 | `include/uapi/linux/io_uring.h:928`、`io_uring/napi.c:253` |
| `struct io_wait_queue` 的 `napi_busy_poll_dt` / `napi_busy_poll_end` / `napi_prefer_busy_poll` | 每次 `io_cqring_wait()` 的局部状态:本次允许的轮询时长、绝对截止时间、是否偏好 busy poll | `io_uring/io_uring.h:140-143` |
| `sk->sk_napi_id` | socket 最近一次收包所在 NAPI 的 id,由收包路径 `skb_mark_napi_id()` 写入;`io_napi_add()` 读它 | `include/net/sock.h:438`、`include/net/busy_poll.h:153` |
| `napi_id_valid()` / `BUSY_POLL_BUDGET` | id 必须 ≥ `MIN_NAPI_ID`(`NR_CPUS + 1`);每次驱动 poll 的预算 8 个包 | `include/net/busy_poll.h:27`、`:32` |

### 2.4 uAPI 标志速查

| 标志 | 方向 | 含义 | 位置 |
| --- | --- | --- | --- |
| `IORING_SETUP_SQPOLL` / `IORING_SETUP_SQ_AFF` / `IORING_SETUP_ATTACH_WQ` | setup | 创建 SQ 线程 / `sq_thread_cpu` 有效且线程绑定该 CPU / `wq_fd` 指向同进程的另一个 SQPOLL ring,共享其线程 | `include/uapi/linux/io_uring.h:175-176`、`:179` |
| `IORING_SQ_NEED_WAKEUP` | sq_flags | 线程即将睡眠;应用写完 tail 后若看到它,需 `IORING_ENTER_SQ_WAKEUP`。同组的 `IORING_SQ_TASKRUN`(`:578`)需要 `IORING_SETUP_TASKRUN_FLAG`,该标志与 SQPOLL 互斥(`io_uring/io_uring.c:2915-2922`),所以 SQPOLL 下不会出现 | `include/uapi/linux/io_uring.h:576` |
| `IORING_ENTER_SQ_WAKEUP` / `IORING_ENTER_SQ_WAIT` | enter | 唤醒线程 / 等到 SQ 不满 | `include/uapi/linux/io_uring.h:603-604` |
| `IORING_FEAT_SQPOLL_NONFIXED` | features | SQPOLL 下允许非 fixed 文件;本树无条件置位 | `include/uapi/linux/io_uring.h:637`、`io_uring/io_uring.h:43` |
| `IORING_REGISTER_NAPI`(27)/ `IORING_UNREGISTER_NAPI`(28) | register | NAPI 控制面 | `include/uapi/linux/io_uring.h:698-699` |

## 3. 核心流程

### 3.1 创建:`io_uring_setup()` → `io_sq_offload_create()` → 线程握手

```text
io_uring_setup(entries, params)                          io_uring/io_uring.c:3246(SYSCALL_DEFINE2)
 └─ io_uring_create(config)                              io_uring/io_uring.c:3074
     ├─ io_uring_sanitise_params():SQPOLL 与 COOP_TASKRUN/TASKRUN_FLAG/DEFER_TASKRUN 互斥(:2915),与 SQ_REWIND 互斥(:2904)
     ├─ io_ring_ctx_alloc(p) → io_napi_init(ctx)         :226 / :295
     ├─ IO_RING_F_SYSCALL_IOPOLL 仅在 IOPOLL && !SQPOLL 时置位(:3116-3118);notify_method = TWA_SIGNAL_NO_IPI(:3129-3133)
     ├─ io_sq_offload_create(ctx, p)                      io_uring/sqpoll.c:485
     │   ├─ security_uring_sqpoll()                       security/security.c:5685
     │   ├─ io_get_sq_data()                              :158  ATTACH_WQ → io_attach_sq_data() 共享;否则 kzalloc(refs=1, free_refs=2)
     │   ├─ sq_creds = get_current_cred();sq_thread_idle = msecs_to_jiffies(p->sq_thread_idle) ?: HZ
     │   ├─ park → list_add(ctx->sqd_list) → io_sqd_update_thread_idle() → 查线程是否将死 → unpark
     │   ├─ SQ_AFF:cpu 在线且在 cpuset 允许集内 → sqd->sq_cpu;否则 sq_cpu = -1
     │   ├─ create_io_thread(io_sq_thread, sqd, NUMA_NO_NODE)   kernel/fork.c:2727
     │   └─ sqd->thread = tsk;io_uring_alloc_task_context(tsk, ctx) → tsk->io_uring(io_uring/tctx.c:82);wake_up_new_task(tsk)
     └─ SINGLE_ISSUER && !R_DISABLED → submitter_task = current                                 :3166-3168
```

"握手"指:`create_io_thread()` 返回的 task 尚未运行,创建者在 `sqd->lock` 下把 `sqd->thread` 指向它(`io_uring/sqpoll.c:567-569`),`get_task_struct()` 多持一份引用(`:572`),再给它分配 `io_uring_task`(`tctx->io_wq` 在此时创建),最后 `wake_up_new_task()`(`:578`);线程启动后若发现 `current->io_uring == NULL`(tctx 分配失败),在锁内置 `thread = NULL`、`put_task_struct(current)` 后退出(`:312-318`),应用随后得到 `-EOWNERDEAD`。参数合法性:`sq_thread_idle` 为 0 时替换为 `HZ`(1 秒),无上限检查;`sq_thread_cpu` 只在 `SQ_AFF` 时校验(`< nr_cpu_ids`、`cpu_online()`、`cpuset_cpus_allowed()`),不带 `SQ_AFF` 时忽略(`:537-557`);`SQ_AFF` 不带 `SQPOLL` 返回 `-EINVAL`(`:581-585`);只带 `ATTACH_WQ` 不带 `SQPOLL` 时,为兼容旧行为仍校验 `wq_fd` 是 io_uring fd,但不共享任何东西(`:490-498`)。

### 3.2 SQ 线程主循环:状态机

```mermaid
stateDiagram-v2
    [*] --> Running : wake_up_new_task()
    Running : 持有 sqd->lock。遍历 ctx_list 调 __io_sq_thread(),io_sq_tw(32),io_napi_sqpoll_busy_poll()
    Running --> Event : io_sqd_events_pending() 或 signal_pending()
    Event : io_sqd_handle_event():放开 sqd->lock,处理信号,wait_event(park_pending==0)
    Event --> Exiting : 返回 true(SHOULD_STOP 或致命信号)
    Event --> Running : 返回 false,timeout = jiffies + sq_thread_idle
    Running --> Running : sqt_spin 或未超时:cond_resched() 后 continue
    Running --> Sleeping : 空闲超过 sq_thread_idle
    Sleeping : prepare_to_wait(TASK_INTERRUPTIBLE),置 IORING_SQ_NEED_WAKEUP,smp_mb__after_atomic,再查 iopoll_list / SQ tail
    Sleeping --> Running : schedule() 返回,清除所有 ctx 的 NEED_WAKEUP,重置 timeout
    Exiting : 置 IO_SQ_THREAD_EXITING,io_uring_cancel_generic(true, sqd),thread = NULL,所有 ctx 置 NEED_WAKEUP
    Exiting --> [*] : io_sq_data_release() + do_exit(0)
```

每一轮(`io_uring/sqpoll.c:342-444`)除标注"放开锁"处外都持有 `sqd->lock`,因此 `sqpoll_task_locked()` 与 `ctx_list` 遍历始终安全:

1. **事件优先**:`io_sqd_events_pending()`(`:188`)只是 `READ_ONCE(sqd->state)`,任一位置位或有待处理信号就进 `io_sqd_handle_event()`(`:264`),它在放开锁的情况下处理信号、等 park 结束,回来后刷新 `sqd->sq_cpu`;返回真则 `break` 退出循环。
2. **替用户态做 return-to-user 工作**:`TIF_NOTIFY_RESUME` 置位时放开锁调用 `resume_user_mode_work(NULL)`(`:357-362`)——SQ 线程永不返回用户态,memory.high 回收之类的工作只能在这里做,且可能睡很久,所以必须放锁。
3. **遍历所有 ctx 提交**:`cap_entries = !list_is_singular(&sqd->ctx_list)`,多 ring 共享时每 ctx 每轮最多提交 `IORING_SQPOLL_CAP_ENTRIES_VALUE`(8)个以保证公平(`:229-232`);每个 ctx 用 `kcov_remote_start_common()`/`kcov_remote_stop()` 包裹。随后 `io_sq_tw(IORING_TW_CAP_ENTRIES_VALUE)`(`:285`)最多跑 32 条 task_work,剩下的留给下一轮,只要跑了就 `sqt_spin = true`。
4. **NAPI**:`io_napi(ctx)`(链表非空)时 `io_napi_sqpoll_busy_poll()`(`:378-383`)。
5. **自旋或睡眠**:`sqt_spin` 或未到 `timeout` 就 `continue`(`need_resched()` 时放锁 `cond_resched()`);否则 `prepare_to_wait()` 后**先置 `IORING_SQ_NEED_WAKEUP`,`smp_mb__after_atomic()`,再读 `iopoll_list`/SQ tail**(`:403-429`)——应用要么在置位前写 tail(线程能看到),要么在置位后看到 flag(会唤醒)。`IORING_SETUP_R_DISABLED` 的 ring 跳过 tail 检查,因为启用时会伴随一次唤醒(`io_uring/register.c:294-295`);IOPOLL ring 若 `iopoll_list` 非空则不睡。

### 3.3 应用侧:SQPOLL 下的提交、等待与唤醒

```text
 应用线程                                SQ 线程 iou-sqp-N                     io-wq worker            完成路径(IRQ / task_work)
    │ 填 SQE,smp_store_release(sq.tail)        │                                   │                          │
    │ smp_mb();读 sq_flags                     │                                   │                          │
    │  NEED_WAKEUP == 0 ── 不进内核 ───────────┤ (轮询中,io_sqring_entries() > 0)   │                          │
    │  NEED_WAKEUP != 0 → io_uring_enter(SQ_WAKEUP):wake_up(&sqd->wait) ─────────→│ 从 schedule() 返回,清标志 │                          │
    │                                           │ override_creds(sq_creds);mutex_lock(uring_lock)                 │                          │
    │                                           │ io_submit_sqes(n) ── 不能同步完成 ─→│ io_wq_enqueue → issue     │                          │
    │ SQ 满:io_uring_enter(SQ_WAIT)            │ mutex_unlock                       │                          │
    │   io_sqpoll_wait_sq() 睡在 sqo_sq_wait ←─┤ 取走 SQE 后 wake_up                │                          │
    │                                           │ IOPOLL:io_do_iopoll(ctx, true) 收割 iopoll_list ←────────────────┤
    │                                           │ ←── io_iopoll_req_issued()(io-wq 侧入队)wake_up ────────────────┤
    │                                           │ io_sq_tw(32):跑 tctx->task_list 中的 io_task_work               │
    │ io_cqring_wait():睡在 cq_wait ←──────────┼────────────────── io_commit_cqring → 唤醒 cq_wait ─────────────┤
    │ io_napi_busy_loop():SQPOLL 下直接 return │                                   │                          │
```

- `io_uring_enter()`(`io_uring/io_uring.c:2694`)的 SQPOLL 分支**不提交任何 SQE**,只做三件事:线程已死返回 `-EOWNERDEAD`;`IORING_ENTER_SQ_WAKEUP` 则唤醒;`IORING_ENTER_SQ_WAIT` 则 `io_sqpoll_wait_sq()` 等到 SQ 不满;然后 `ret = to_submit`(`:2728-2737`)。`IORING_ENTER_GETEVENTS` 仍进入 `io_cqring_wait()`(`io_uring/wait.c:207`):SQPOLL 下没有 `IO_RING_F_SYSCALL_IOPOLL`,不会走 `io_iopoll_check()`,应用只是"等 CQE",收割由 SQ 线程的 `io_do_iopoll()` 代劳。
- 应用侧的内存屏障约定写在文件头注释(`io_uring/io_uring.c:25-27`):写 tail 后再查 `IORING_SQ_NEED_WAKEUP`,中间需要 `smp_mb()`;与 §3.2 第 5 步的 `smp_mb__after_atomic()` 配对。
- 应用把 SQ 填满时,`io_sqpoll_wait_sq()`(`io_uring/sqpoll.c:468`)在 `ctx->sqo_sq_wait` 上睡;`io_sqring_full()`(`io_uring/io_uring.h:527`)用真实 `sq.head` 而不是 `cached_sq_head`(`:513` 注释解释:SQPOLL 下线程可能已取走但未提交,缓存头会误导)。它没有超时,被信号打断即返回,`io_uring_enter()` 不感知该中断。

### 3.4 销毁:三个阶段

```text
close(fd) / 进程退出
 └─ io_uring_release()                                  io_uring/io_uring.c:2542
     └─ io_ring_ctx_wait_and_kill()                     :2521  percpu_ref_kill(&ctx->refs) + queue_work(iou_wq, exit_work)
         └─ io_ring_exit_work()(kworker 上下文)         :2409
             循环,直到 ref_comp 或超时(interval = HZ / 20):
               ├─ io_uring_try_cancel_requests(ctx, NULL, true, false)
               ├─ if (ctx->sq_data):io_sq_thread_park(sqd) → sqpoll_task_locked(sqd)
               │     → io_wq_cancel_cb(tsk->io_uring->io_wq, io_cancel_ctx_cb, ctx, true) → io_sq_thread_unpark(sqd)
               └─ wait_for_completion_interruptible_timeout(&ctx->ref_comp, interval)
             处理 tctx_list 的 task_work,synchronize_rcu(),然后 io_ring_ctx_free()      :2250
                 ├─ io_sq_thread_finish(ctx)            io_uring/sqpoll.c:121:park → list_del_init → 更新 idle → unpark → io_put_sq_data
                 │     io_put_sq_data:refs 归零 → io_sq_thread_stop(sqd) + io_sq_data_release(sqd)
                 ├─ put_cred(sq_creds)                  io_uring/io_uring.c:2264
                 └─ io_napi_free(ctx)                   :2297
```

`io_sq_thread_stop()`(`io_uring/sqpoll.c:85`)置 `SHOULD_STOP` 并 `wake_up_process()`,**不等待**线程退出:注释说明被停止/冻结的线程只有用户放行才会退出,等待会占住 workqueue 槽位;此时所有 ctx 已离开 `ctx_list`,线程再也碰不到它们。线程自己跑到 `io_sq_thread()` 尾部(`:446-462`)才:把剩余 task_work 跑完、置 `IO_SQ_THREAD_EXITING`、`io_uring_cancel_generic(true, sqd)`(`io_uring/cancel.c:605`)取消所有仍挂着的 ctx 的请求、`rcu_assign_pointer(sqd->thread, NULL)`、`put_task_struct(current)`、给所有 ctx 置 `NEED_WAKEUP`,然后 `io_sq_data_release()` 放掉线程那一份 `free_refs`,`do_exit(0)`。

`io_ring_exit_work()` 里 park 线程的目的:让 `io_sq_thread()` 停在 `io_sqd_handle_event()` 的 `wait_event()` 处、不持有任何 `uring_lock`,`io_wq_cancel_cb()`(`io_uring/io-wq.c:1328`)因此可以安全地取消 SQ 线程 tctx 所属 io-wq 中属于本 ctx 的工作(`io_cancel_ctx_cb`,`io_uring/cancel.c:504`)。注释"The SQPOLL thread never reaches this path"说明 exit_work 不能指望线程替它收割,所以 kworker 自己反复 `io_uring_try_cancel_requests()`。

### 3.5 park 协议:谁会让 SQ 线程停下

| 调用者 | 场景 | 持 `sqd->lock` 期间做什么 |
| --- | --- | --- |
| `io_sq_offload_create()` | 新 ctx 挂到(可能共享的)sqd 上 | `list_add`、检查 `SHOULD_STOP`/`EXITING`(`io_uring/sqpoll.c:521-530`) |
| `io_sq_thread_finish()` | ctx 离开 sqd | `list_del_init`、更新 idle(`:126-129`) |
| `io_sqpoll_wq_cpu_affinity()`(`:595`) | `IORING_REGISTER_IOWQ_AFF`,由 `__io_register_iowq_aff()`(`io_uring/register.c:299`)在放开 `uring_lock` 后调用 | `io_wq_cpu_affinity(tsk->io_uring, mask)` |
| `io_ring_exit_work()` | 退出时取消 io-wq 中的请求 | `io_wq_cancel_cb()` |

协议(`io_uring/sqpoll.c:51`/`:35`):`io_sq_thread_park()` 先 `atomic_inc(&park_pending)` + `set_bit(SHOULD_PARK)`,再 `mutex_lock(&sqd->lock)`,`wake_up_process()` 线程,然后**带着锁返回**(`__acquires`)。线程在 `io_sqd_handle_event()` 看到 `SHOULD_PARK` 就 `mutex_unlock(&sqd->lock)`,在 `wait_event(sqd->wait, !park_pending)` 上睡。调用者做完事后 `io_sq_thread_unpark()`:`clear_bit(SHOULD_PARK)`;若 `atomic_dec_return(&park_pending)` 仍非 0(还有别的 park 请求)就重新 `set_bit`;`mutex_unlock` 后 `wake_up(&sqd->wait)`。它故意不用条件 `clear_bit()`,以免与并发 `io_sq_thread_park()` 的"inc + set_bit"竞争(注释 `:40-43`)。

### 3.6 NAPI busy poll:注册 → 追踪 → 轮询

```text
控制面  io_uring_register(fd, IORING_REGISTER_NAPI, &arg, 1)     io_uring/register.c:971(uring_lock 下,submitter_task 校验 :814)
         └─ io_register_napi()                                    io_uring/napi.c:301:IOPOLL ring → -EINVAL;先 copy_to_user 回填当前配置
             ├─ opcode REGISTER_OP     → io_napi_register_napi():模式合法 → INACTIVE → io_napi_free() 清表
             │                            → busy_poll_to 上限 10 ms → napi_busy_poll_dt / napi_prefer_busy_poll / napi_track_mode
             ├─ opcode STATIC_ADD_ID  → 要求已是 STATIC 模式 → __io_napi_add_id(ctx, op_param, STATIC)
             └─ opcode STATIC_DEL_ID  → __io_napi_del_id(ctx, op_param)
        io_uring_register(fd, IORING_UNREGISTER_NAPI, arg?, 1)  io_uring/register.c:977 → io_unregister_napi():回填旧值,dt = 0,清表

追踪面  DYNAMIC 模式:arm poll 时                                   io_uring/poll.c:658(__io_arm_poll_handler)/ :356(io_poll_check_events)
            └─ io_napi_add(req)                                    io_uring/napi.h:43 → __io_napi_add_id(ctx, sk->sk_napi_id, DYNAMIC)  io_uring/napi.c:41
         条目 60 s(NAPI_TIMEOUT)无刷新即 stale,轮询结束后 __io_napi_remove_stale() 删除

数据面  !SQPOLL:io_cqring_wait() → io_napi_busy_loop() → __io_napi_busy_loop() → io_napi_blocking_busy_loop()
            └─ __io_napi_do_busy_loop() → static / dynamic_tracking_do_busy_loop()
                 └─ napi_busy_loop_rcu(id, loop_end, arg, prefer, BUSY_POLL_BUDGET)   net/core/dev.c:7183
                      └─ __napi_busy_loop():cmpxchg 抢占 NAPI → napi->poll() 循环      net/core/dev.c:7099
         SQPOLL:io_sq_thread() 每轮 → io_napi_sqpoll_busy_poll() → __io_napi_do_busy_loop(ctx, NULL, NULL)
```

两种追踪模式(`io_uring/napi.c:164`/`:177`):**动态**模式零配置,ring 上任何 socket 请求在 arm poll 时(含 `io_arm_apoll()` 的异步尝试),就把该 socket 最近收包的 NAPI 加进来,并以 60 秒为过期时间;**静态**模式由应用(通常配合 `SO_INCOMING_NAPI_ID`)显式 ADD/DEL,永不过期。`__io_napi_add_id()` 用 `GFP_NOWAIT`(它在 arm poll 热路径上被调用),先在 RCU 读侧查重并刷新超时,再持 `napi_lock` 二次查重后同时挂入哈希表与链表(`:53-86`);若模式在此期间被改了就放弃(`:73-77`)。轮询的终止条件:

- `io_cqring_wait()` 路径:`io_napi_blocking_busy_loop()`(`:210`)把 `ctx->napi_busy_poll_dt`(与用户超时取小,`:374-381`)换算成绝对截止 `iowq->napi_busy_poll_end`;**只有链表里恰好一个 NAPI 时**才把 `loop_end` 回调传给 `napi_busy_loop_rcu()`(注释:单 NAPI 会被 `__napi_busy_loop()` 独占整个自旋周期,需要能提前返回;多 NAPI 时每个只 poll 一个 budget),外层 `do { } while (!io_napi_busy_loop_should_end(iowq, 0))` 直到有信号、CQE 够数、有 task_work 或超时(`:146-159`)。
- SQ 线程路径:`io_napi_sqpoll_busy_poll()`(`:393`)不传 `loop_end`,每个 NAPI poll 一个 budget 就回来,是否继续由 `io_sq_thread()` 的 `sqt_spin`/`timeout` 逻辑决定;它没有自己的时长限制,完全受线程空闲阈值控制。`__io_napi_busy_loop()` 对 SQPOLL ring 直接返回(`:371`),避免应用与线程争抢同一个 NAPI。

## 4. 关键代码走读

### 4.1 `io_uring/sqpoll.c:485(io_sq_offload_create)` —— 参数校验、挂链、建线程

```c
 if (ctx->flags & IORING_SETUP_SQPOLL) {
        /* ... security_uring_sqpoll();sqd = io_get_sq_data(p, &attached); ... */
        ctx->sq_creds = get_current_cred();
        ctx->sq_data = sqd;
        ctx->sq_thread_idle = msecs_to_jiffies(p->sq_thread_idle);
        if (!ctx->sq_thread_idle)               /* 0 → 1 秒 */
                ctx->sq_thread_idle = HZ;
        io_sq_thread_park(sqd);
        list_add(&ctx->sqd_list, &sqd->ctx_list);
        io_sqd_update_thread_idle(sqd);
        ret = 0;
        if (attached && (!sqd->thread ||
            test_bit(IO_SQ_THREAD_SHOULD_STOP, &sqd->state) ||
            test_bit(IO_SQ_THREAD_EXITING, &sqd->state)))
                ret = -ENXIO;                    /* don't attach to a dying thread */
        io_sq_thread_unpark(sqd);
        if (ret < 0)
                goto err;
        if (attached)
                return 0;                      /* 共享:线程已存在,到此为止 */
        /* ... SQ_AFF:cpu 须在线且在 cpuset 允许集内 → sqd->sq_cpu = cpu;否则 -1 ... */
        sqd->task_pid = current->pid;
        sqd->task_tgid = current->tgid;
        tsk = create_io_thread(io_sq_thread, sqd, NUMA_NO_NODE);
        mutex_lock(&sqd->lock);
        rcu_assign_pointer(sqd->thread, tsk);
        mutex_unlock(&sqd->lock);
        get_task_struct(tsk);
        /* ... io_uring_alloc_task_context(tsk, ctx) → tsk->io_uring;失败则 ret = PTR_ERR ... */
        wake_up_new_task(tsk);
```

输入:`ctx` 已分配好 ring 内存,`p->flags` 已通过 `io_uring_sanitise_params()`;函数在 `uring_lock` 下由 `io_uring_create()` 调用(`io_uring/io_uring.c:3155`)。关键分支:(1)`attached` 为真时不再建线程,只挂链,并拒绝挂到线程已死/将死的 sqd;(2)`err_sqpoll`(`:587`)表示线程没建成,先 `io_sq_data_release()` 放掉"线程那一份"`free_refs`,再走 `err` 的 `io_sq_thread_finish()` 放掉 ring 那一份;(3)`get_task_struct(tsk)` 的引用由线程自己 `put_task_struct(current)` 归还(`:315` 或 `:458`)。返回 0 或负 errno。

### 4.2 `io_uring/sqpoll.c:158(io_get_sq_data)` 与 `:136(io_attach_sq_data)` —— 新建还是共享

```c
static struct io_sq_data *io_attach_sq_data(struct io_uring_params *p)
{
        CLASS(fd, f)(p->wq_fd);
        if (fd_empty(f))
                return ERR_PTR(-ENXIO);
        if (!io_is_uring_fops(fd_file(f)))
                return ERR_PTR(-EINVAL);
        ctx_attach = fd_file(f)->private_data;
        sqd = ctx_attach->sq_data;
        if (!sqd)
                return ERR_PTR(-EINVAL);
        if (sqd->task_tgid != current->tgid)     /* 只允许同进程 */
                return ERR_PTR(-EPERM);
        refcount_inc(&sqd->refs);
        return sqd;
}
static struct io_sq_data *io_get_sq_data(struct io_uring_params *p, bool *attached)
{
        *attached = false;
        if (p->flags & IORING_SETUP_ATTACH_WQ) {
                sqd = io_attach_sq_data(p);
                if (!IS_ERR(sqd)) { *attached = true; return sqd; }
                /* fall through for EPERM case, setup new sqd/task */
                if (PTR_ERR(sqd) != -EPERM)
                        return sqd;
        }
        sqd = kzalloc_obj(*sqd);
        /* ... refs = 1(ring 侧),free_refs = 2(rings + thread),初始化 lock/wait/ctx_list ... */
        return sqd;
}
```

`-EPERM`(跨进程)时故意落到新建分支(注释 "fall through for EPERM case"),这是为兼容旧行为:别的进程的 ring 不能共享,于是当前进程自己起一个线程;其他错误直接上报。目标 ring 必须本身是 SQPOLL ring(`ctx_attach->sq_data` 非空)。io-wq 的共享并不由 `ATTACH_WQ` 单独完成:共享的是 SQ 线程,而 io-wq 属于线程的 tctx(`io_uring/tctx.c:16(io_init_wq_offload)` 在 `io_uring_alloc_task_context()` 中调用),所以共享线程的 ring 自然共享其 io-wq。

### 4.3 `io_uring/sqpoll.c:303(io_sq_thread)` —— 主循环骨架

```c
 snprintf(buf, sizeof(buf), "iou-sqp-%d", sqd->task_pid);
 set_task_comm(current, buf);
 sqd->task_pid = current->pid;                 /* fdinfo 用线程自己的 pid */
 if (sqd->sq_cpu != -1) {
         set_cpus_allowed_ptr(current, cpumask_of(sqd->sq_cpu));
 } else {
         set_cpus_allowed_ptr(current, cpu_online_mask);
         sqd->sq_cpu = raw_smp_processor_id();
 }
 audit_uring_entry(IORING_OP_NOP); audit_uring_exit(true, 0);   /* 预建 audit 上下文 */
 mutex_lock(&sqd->lock);
 while (1) {
         bool cap_entries, sqt_spin = false; struct io_sq_time ist = { };
         if (io_sqd_events_pending(sqd) || signal_pending(current)) {
                 if (io_sqd_handle_event(sqd))
                         break;                      /* SHOULD_STOP 或致命信号 */
                 timeout = jiffies + sqd->sq_thread_idle;
         }
         cap_entries = !list_is_singular(&sqd->ctx_list);
         list_for_each_entry(ctx, &sqd->ctx_list, sqd_list) {
                 ret = __io_sq_thread(ctx, sqd, cap_entries, &ist);
                 if (!sqt_spin && (ret > 0 || !list_empty(&ctx->iopoll_list)))
                         sqt_spin = true;
         }
         if (io_sq_tw(IORING_TW_CAP_ENTRIES_VALUE))
                 sqt_spin = true;
         list_for_each_entry(ctx, &sqd->ctx_list, sqd_list)
                 if (io_napi(ctx)) { io_sq_start_worktime(&ist); io_napi_sqpoll_busy_poll(ctx); }
         io_sq_update_worktime(sqd, &ist);
 }
```

线程名、CPU 亲和、audit 上下文都在进入循环前完成;每个 ctx 的 `kcov_remote_start_common()`/`kcov_remote_stop()` 包裹、`TIF_NOTIFY_RESUME` 分支与自旋/睡眠部分(`:357-443`,见 §3.2)已省略。CPU 用量统计:`struct io_sq_time`(`:193`)只在栈上活一轮,第一次有活干时 `io_sq_start_worktime()`(`:215`)记录起点,每轮结束 `io_sq_update_worktime()`(`:207`)把差值累加进 `sqd->work_time`;`io_sq_cpu_usec()`(`:198`)只取 `task_cputime_adjusted()` 的 `stime` 再除以 1000(SQ 线程没有用户态时间),单位微秒,fdinfo 用它输出 `SqTotalTime`/`SqWorkTime`。

### 4.4 `io_uring/sqpoll.c:223(__io_sq_thread)` —— 单个 ctx 的一轮提交与收割

```c
 to_submit = io_sqring_entries(ctx);
 /* if we're handling multiple rings, cap submit size for fairness */
 if (cap_entries && to_submit > IORING_SQPOLL_CAP_ENTRIES_VALUE)
         to_submit = IORING_SQPOLL_CAP_ENTRIES_VALUE;
 if (to_submit || !list_empty(&ctx->iopoll_list)) {
         const struct cred *creds = NULL;
         io_sq_start_worktime(ist);
         if (ctx->sq_creds != current_cred())
                 creds = override_creds(ctx->sq_creds);    /* 用创建者的 creds 提交 */
         mutex_lock(&ctx->uring_lock);
         if (!list_empty(&ctx->iopoll_list))
                 io_do_iopoll(ctx, true);                   /* IOPOLL:替应用收割 */
         /* Don't submit if refs are dying:relied upon by io_uring_register() and io_ring_exit_work() */
         if (to_submit && likely(!percpu_ref_is_dying(&ctx->refs)) &&
             !(ctx->flags & IORING_SETUP_R_DISABLED))
                 ret = io_submit_sqes(ctx, to_submit);
         mutex_unlock(&ctx->uring_lock);
         if (to_submit && wq_has_sleeper(&ctx->sqo_sq_wait))
                 wake_up(&ctx->sqo_sq_wait);                /* 应用在等 SQ 腾空间 */
         if (creds)
                 revert_creds(creds);
 }
 return ret;
```

输入:已持 `sqd->lock`;函数内部再取 `ctx->uring_lock`,与非 SQPOLL 的 `io_uring_enter()` 提交路径互斥。`io_do_iopoll(ctx, true)`(`io_uring/rw.c:1313`)的 `force_nonspin` 为真,表示块层只用 `BLK_POLL_ONESHOT`、不自旋等待,因为线程下一轮还会来。`percpu_ref_is_dying()` 让 `io_uring_register()` 与 `io_ring_exit_work()` 不必等线程;`R_DISABLED` 表示 ring 启用前不提交(启用时唤醒,`io_uring/register.c:294-295`)。返回 `ret > 0` 表示本轮有提交,驱动 `sqt_spin`;`io_sqring_entries()`(`io_uring/io_uring.h:543`)用 `smp_load_acquire(sq.tail)` 配对应用侧的 `smp_store_release`。

### 4.5 `io_uring/sqpoll.c:51(io_sq_thread_park)` / `:35(io_sq_thread_unpark)` —— park 的请求与释放

```c
void io_sq_thread_park(struct io_sq_data *sqd) __acquires(&sqd->lock)
{
        struct task_struct *tsk;
        atomic_inc(&sqd->park_pending);
        set_bit(IO_SQ_THREAD_SHOULD_PARK, &sqd->state);
        mutex_lock(&sqd->lock);
        tsk = sqpoll_task_locked(sqd);
        if (tsk) {
                WARN_ON_ONCE(tsk == current);
                wake_up_process(tsk);
        }
}
void io_sq_thread_unpark(struct io_sq_data *sqd) __releases(&sqd->lock)
{
        WARN_ON_ONCE(sqpoll_task_locked(sqd) == current);
        clear_bit(IO_SQ_THREAD_SHOULD_PARK, &sqd->state);
        if (atomic_dec_return(&sqd->park_pending))
                set_bit(IO_SQ_THREAD_SHOULD_PARK, &sqd->state);
        mutex_unlock(&sqd->lock);
        wake_up(&sqd->wait);
}
```

先 `inc` + `set_bit` 再取锁的原因:线程若正在 `io_sqd_handle_event()` 里判断条件,要么看到位已置位(进入 `wait_event`),要么还没放锁——而我们拿到锁时它要么已在 `wait_event` 里睡着,要么尚未到检查点;两种情况下 `wake_up_process()` 后它都会走到 `wait_event` 并睡眠,直到 `park_pending` 归零。`unpark()` 故意不用条件 `clear_bit()`,以免与并发的 `inc + set_bit` 竞争(注释 `:40-43`):`dec` 后仍非 0 说明还有别的 park 请求,重新置位。

### 4.6 `io_uring/sqpoll.c:264(io_sqd_handle_event)` —— 线程侧的 park/信号处理

```c
static bool io_sqd_handle_event(struct io_sq_data *sqd)
{
        bool did_sig = false;
        struct ksignal ksig;
        if (test_bit(IO_SQ_THREAD_SHOULD_PARK, &sqd->state) ||
            signal_pending(current)) {
                mutex_unlock(&sqd->lock);
                if (signal_pending(current))
                        did_sig = get_signal(&ksig);
                wait_event(sqd->wait, !atomic_read(&sqd->park_pending));
                mutex_lock(&sqd->lock);
                sqd->sq_cpu = raw_smp_processor_id();
        }
        return did_sig || test_bit(IO_SQ_THREAD_SHOULD_STOP, &sqd->state);
}
```

调用时持有 `sqd->lock`,返回时仍持有。`get_signal()` 返回真表示致命信号,线程据此退出;非致命信号被吞掉(线程不向任何人转发信号)。`wait_event()` 不可被信号打断,所以 park 期间线程即便收到 SIGKILL 也要等 unpark——这正是 `io_sq_thread_stop()` 注释"A thread that is stopped or frozen exits only when a user lets it run again"的来源。回来后刷新 `sqd->sq_cpu`,因为 `schedule()` 可能把它迁到别的 CPU。

### 4.7 `io_uring/sqpoll.c:85(io_sq_thread_stop)` / `:101(io_put_sq_data)` / `:121(io_sq_thread_finish)` —— 释放

```c
void io_sq_thread_stop(struct io_sq_data *sqd)
{
        struct task_struct *tsk;
        WARN_ON_ONCE(test_bit(IO_SQ_THREAD_SHOULD_STOP, &sqd->state));
        set_bit(IO_SQ_THREAD_SHOULD_STOP, &sqd->state);
        mutex_lock(&sqd->lock);
        tsk = sqpoll_task_locked(sqd);
        if (tsk)
                wake_up_process(tsk);
        mutex_unlock(&sqd->lock);            /* 不等待线程退出 */
}
void io_put_sq_data(struct io_sq_data *sqd)
{
        if (refcount_dec_and_test(&sqd->refs)) {
                io_sq_thread_stop(sqd);      /* 通知线程停 */
                io_sq_data_release(sqd);     /* 放掉 "rings" 那一份 free_refs */
        }
}
void io_sq_thread_finish(struct io_ring_ctx *ctx)
{
        struct io_sq_data *sqd = ctx->sq_data;
        if (sqd) {
                io_sq_thread_park(sqd);
                list_del_init(&ctx->sqd_list);
                io_sqd_update_thread_idle(sqd);
                io_sq_thread_unpark(sqd);
                io_put_sq_data(sqd);
                ctx->sq_data = NULL;
        }
}
```

两套计数的分工:`refs` 决定"是否该通知线程停"(`io_put_sq_data` 此时还会 `WARN_ON_ONCE(park_pending)`,即不应有人在 park 一个已无人持有的 sqd);`free_refs` 决定"何时 `kfree`"。`io_sq_data_release()`(`:71`)被 `io_put_sq_data()`(ring 侧)和 `io_sq_thread()` 尾部(`:464`,线程侧)各调一次,谁后到谁释放。`io_sq_thread_stop()` 开头的 `WARN_ON_ONCE(test_bit(SHOULD_STOP))` 说明它对每个 sqd 只应被调用一次——`refs` 归零只发生一次。若 `io_sq_offload_create()` 建线程失败走 `err_sqpoll`,它先 `io_sq_data_release()` 再 `io_sq_thread_finish()`,于是两份 `free_refs` 都被放掉而不会调用 `io_sq_thread_stop()`(线程从未存在)。

### 4.8 `io_uring/io_uring.c:2694(io_uring_enter)` —— SQPOLL 分支与 `io_uring/sqpoll.c:468(io_sqpoll_wait_sq)`

```c
 ret = 0;
 if (ctx->flags & IORING_SETUP_SQPOLL) {
         if (unlikely(ctx->sq_data->thread == NULL)) {
                 ret = -EOWNERDEAD;              /* 线程已退出 */
                 goto out;
         }
         if (flags & IORING_ENTER_SQ_WAKEUP)
                 wake_up(&ctx->sq_data->wait);
         if (flags & IORING_ENTER_SQ_WAIT)
                 io_sqpoll_wait_sq(ctx);
         ret = to_submit;                        /* 假装都提交了 */
 } else if (to_submit) {
         ret = io_uring_add_tctx_node(ctx);      /* SQPOLL 下不走这里 */
         /* ... mutex_lock(uring_lock);io_submit_sqes() ... */
 }
 if (flags & IORING_ENTER_GETEVENTS) {
         /* SQPOLL 下无 IO_RING_F_SYSCALL_IOPOLL → io_cqring_wait(ctx, min_complete, flags, &ext_arg) */
 }
```

```c
void io_sqpoll_wait_sq(struct io_ring_ctx *ctx)
{
        DEFINE_WAIT(wait);
        do {
                if (!io_sqring_full(ctx))
                        break;
                prepare_to_wait(&ctx->sqo_sq_wait, &wait, TASK_INTERRUPTIBLE);
                if (!io_sqring_full(ctx))         /* 入队后再查一次,防丢失唤醒 */
                        break;
                schedule();
        } while (!signal_pending(current));
        finish_wait(&ctx->sqo_sq_wait, &wait);
}
```

`io_sqpoll_wait_sq()` 不取 `uring_lock`、没有超时,用 `prepare_to_wait` 的"先入队再检查"模式防止丢失唤醒;`io_sqring_full()`(`io_uring/io_uring.h:527`)读真实 `sq.head` 而非 `cached_sq_head`(`:513` 注释解释原因)。被信号打断时直接返回,`io_uring_enter()` 不感知。入口处的 `smp_load_acquire(&ctx->flags) & IORING_SETUP_R_DISABLED` 检查放在 `submitter_task` 加载之前(`:2711-2713`),与 `io_register_enable_rings()`(`io_uring/register.c:277`)的 `smp_store_release` 配对;启用 ring 时若线程在睡就唤醒(`:294-295`)。另外 `io_iopoll_req_issued()`(`io_uring/io_uring.c:1377`)在 io-wq 侧把 IOPOLL 请求挂入 `iopoll_list` 时也会唤醒线程(`:1405-1412`),让它来收割。

### 4.9 `io_uring/io_uring.c:2409(io_ring_exit_work)` —— 退出时如何与 SQ 线程道别

```c
 do {
         /* ... io_cqring_overflow_kill() ... */
         do {
                 if (ctx->flags & IORING_SETUP_DEFER_TASKRUN)
                         io_cancel_local_task_work(ctx);
                 cond_resched();
         } while (io_uring_try_cancel_requests(ctx, NULL, true, false));
         /* The SQPOLL thread never reaches this path */
         if (ctx->sq_data) {
                 struct io_sq_data *sqd = ctx->sq_data;
                 struct task_struct *tsk;
                 io_sq_thread_park(sqd);           /* 让线程停在 wait_event */
                 tsk = sqpoll_task_locked(sqd);
                 if (tsk && tsk->io_uring && tsk->io_uring->io_wq)
                         io_wq_cancel_cb(tsk->io_uring->io_wq,
                                         io_cancel_ctx_cb, ctx, true);
                 io_sq_thread_unpark(sqd);
         }
         io_req_caches_free(ctx);
         /* ... wait_for_completion_interruptible_timeout(&ctx->ref_comp, interval) ... */
 } while (!wait_for_completion_interruptible_timeout(&ctx->ref_comp, interval));
```

`exit_work` 运行在 `iou_wq` 上(`io_ring_ctx_wait_and_kill()` 入队,`:2521`),每 `HZ/20` 重来一次直到 `ctx->refs` 归零,超时 `IO_URING_EXIT_WAIT_MAX` 后把间隔拉长到 60 秒。park 期间线程停在 `io_sqd_handle_event()`,不持有任何 ctx 的 `uring_lock`,`io_wq_cancel_cb()`(`io_uring/io-wq.c:1328`)因此可以安全地取消 SQ 线程 tctx 所属 io-wq 里属于本 ctx 的工作(`io_cancel_ctx_cb`,`io_uring/cancel.c:504`)。循环结束后 `io_ring_ctx_free()` → `io_sq_thread_finish()` 才真正让 ctx 离开 sqd;最后 `synchronize_rcu()`(`:2515-2516`)与 task_work 添加路径的 RCU 读侧配对。

### 4.10 `io_uring/napi.h:43(io_napi_add)` 与 `io_uring/napi.c:41(__io_napi_add_id)` —— 把 NAPI 挂进表

```c
static inline void io_napi_add(struct io_kiocb *req)
{
        struct io_ring_ctx *ctx = req->ctx;
        unsigned int mode = IO_URING_NAPI_TRACKING_DYNAMIC;
        if (READ_ONCE(ctx->napi_track_mode) != mode)
                return;                         /* 只有 DYNAMIC 模式才自动追踪 */
        sock = sock_from_file(req->file);
        if (sock && sock->sk)
                __io_napi_add_id(ctx, READ_ONCE(sock->sk->sk_napi_id), mode);
}
```

`__io_napi_add_id()` 分两步:先在 RCU 读侧查重(命中就只刷新超时),再分配并持锁插入:

```c
int __io_napi_add_id(struct io_ring_ctx *ctx, unsigned int napi_id, unsigned int mode)
{
        if (!napi_id_valid(napi_id))             /* >= MIN_NAPI_ID = NR_CPUS + 1 */
                return -EINVAL;
        hash_list = &ctx->napi_ht[hash_min(napi_id, HASH_BITS(ctx->napi_ht))];
        scoped_guard(rcu) {                      /* 无锁快路径查重 */
                e = io_napi_hash_find(hash_list, napi_id);
                if (e) { WRITE_ONCE(e->timeout, jiffies + NAPI_TIMEOUT); return -EEXIST; }
        }
        e = kmalloc_obj(*e, GFP_NOWAIT);         /* 热路径,不睡眠 */
        e->napi_id = napi_id;
        e->timeout = jiffies + NAPI_TIMEOUT;
        spin_lock(&ctx->napi_lock);
        if (unlikely(READ_ONCE(ctx->napi_track_mode) != mode)) { /* 模式被改 */
                spin_unlock(&ctx->napi_lock); kfree(e); return -EINVAL;
        }
        if (unlikely(io_napi_hash_find(hash_list, napi_id))) {
                spin_unlock(&ctx->napi_lock); kfree(e); return -EEXIST;
        }
        hlist_add_tail_rcu(&e->node, hash_list);
        list_add_tail_rcu(&e->list, &ctx->napi_list);
        spin_unlock(&ctx->napi_lock);
        return 0;
}
```

`io_napi_add()` 在本树只有两个调用点,都在 `poll.c`:`__io_arm_poll_handler()`(`io_uring/poll.c:574`,所有 arm poll 的请求,含 `io_arm_apoll()` 的异步尝试)末尾的 `:658`,以及 `io_poll_check_events()`(`:254`)重新 arm 前的 `:356`。也就是说 **NAPI 追踪发生在 socket 被加入 poll 等待队列时**,而不是在 opcode 的 prep 函数里(见 §6.2)。`-EEXIST` 被调用者忽略——它只是"刷新过期时间"的副作用。`__io_napi_del_id()`(`:90`)与 `__io_napi_remove_stale()`(`:111`)都用 `list_del_rcu`/`hash_del_rcu` + `kfree_rcu`,读者侧 `list_for_each_entry_rcu` 不必持锁;`io_napi_hash_find()`(`:21`)是哈希桶上的 RCU 查找。

### 4.11 `io_uring/napi.c:301(io_register_napi)` 与 `:274(io_napi_register_napi)` —— 控制面

```c
int io_register_napi(struct io_ring_ctx *ctx, void __user *arg)
{
        const struct io_uring_napi curr = {
                .busy_poll_to     = ktime_to_us(ctx->napi_busy_poll_dt),
                .prefer_busy_poll = ctx->napi_prefer_busy_poll,
                .op_param         = ctx->napi_track_mode };
        struct io_uring_napi napi;
        if (ctx->flags & IORING_SETUP_IOPOLL)
                return -EINVAL;                    /* IOPOLL 与 NAPI 轮询互斥 */
        if (copy_from_user(&napi, arg, sizeof(napi))) return -EFAULT;
        if (napi.pad[0] || napi.pad[1] || napi.resv) return -EINVAL;
        if (copy_to_user(arg, &curr, sizeof(curr))) return -EFAULT;   /* 回填旧值 */
        switch (napi.opcode) {
        case IO_URING_NAPI_REGISTER_OP:
                return io_napi_register_napi(ctx, &napi);
        case IO_URING_NAPI_STATIC_ADD_ID:
                if (curr.op_param != IO_URING_NAPI_TRACKING_STATIC) return -EINVAL;
                return __io_napi_add_id(ctx, napi.op_param, IO_URING_NAPI_TRACKING_STATIC);
        case IO_URING_NAPI_STATIC_DEL_ID:
                if (curr.op_param != IO_URING_NAPI_TRACKING_STATIC) return -EINVAL;
                return __io_napi_del_id(ctx, napi.op_param);
        default:
                return -EINVAL;
        }
}
```

```c
static int io_napi_register_napi(struct io_ring_ctx *ctx, struct io_uring_napi *napi)
{
        switch (napi->op_param) {                 /* 只接受 DYNAMIC / STATIC */
        case IO_URING_NAPI_TRACKING_DYNAMIC:
        case IO_URING_NAPI_TRACKING_STATIC: break;
        default: return -EINVAL;
        }
        WRITE_ONCE(ctx->napi_track_mode, IO_URING_NAPI_TRACKING_INACTIVE);
        io_napi_free(ctx);                        /* 先清空旧表 */
        napi->busy_poll_to = min(10000, napi->busy_poll_to);   /* 上限 10 ms */
        WRITE_ONCE(ctx->napi_busy_poll_dt, napi->busy_poll_to * NSEC_PER_USEC);
        WRITE_ONCE(ctx->napi_prefer_busy_poll, !!napi->prefer_busy_poll);
        WRITE_ONCE(ctx->napi_track_mode, napi->op_param);     /* 最后才启用 */
        return 0;
}
```

调用点:`io_uring/register.c:971`(`IORING_REGISTER_NAPI`,要求 `nr_args == 1 && arg`),在 `__io_uring_register()`(`:800`)的 `uring_lock` 下执行,且 `submitter_task != current` 时被 `-EEXIST` 挡下(`:814`)。"先 INACTIVE、清表、再设参数、最后启用模式"的顺序让并发的 `__io_napi_add_id()` 要么看到 INACTIVE 放弃,要么看到新参数。`io_unregister_napi()`(`:345`,`io_uring/register.c:977`,允许 `arg == NULL`)回填旧值后把 `dt` 置 0 并清表;`io_napi_sqpoll_busy_poll()` 与 `io_napi_busy_loop_timeout()` 都把 `dt == 0` 当作"不轮询/立即超时"。

### 4.12 `io_uring/napi.c:210(io_napi_blocking_busy_loop)` 与 `:146(io_napi_busy_loop_should_end)` —— 等待 CQE 时轮询

```c
static bool io_napi_busy_loop_should_end(void *data, unsigned long start_time)
{
        struct io_wait_queue *iowq = data;
        if (signal_pending(current)) return true;
        if (io_should_wake(iowq) || io_has_work(iowq->ctx)) return true;  /* CQE 够了 / 有 tw */
        if (io_napi_busy_loop_timeout(iowq)) return true;                /* 绝对截止 */
        return false;
}
static void io_napi_blocking_busy_loop(struct io_ring_ctx *ctx, struct io_wait_queue *iowq)
{
        ktime_t now = net_to_ktime(busy_loop_current_time());
        bool (*loop_end)(void *, unsigned long) = NULL;
        void *loop_end_arg = NULL;
        bool is_stale = false;
        iowq->napi_busy_poll_end = ktime_add(now, iowq->napi_busy_poll_dt);
        /*
         * A single NAPI is held by __napi_busy_loop() for the whole spin. It
         * may return early on need_resched(), loop until our own deadline.
         */
        if (list_is_singular(&ctx->napi_list)) {
                loop_end = io_napi_busy_loop_should_end;
                loop_end_arg = iowq;
        }
        scoped_guard(rcu) {
                do {
                        is_stale = __io_napi_do_busy_loop(ctx, loop_end, loop_end_arg);
                } while (!io_napi_busy_loop_should_end(iowq, 0));
        }
        io_napi_remove_stale(ctx, is_stale);
}
```

`net_to_ktime()`(`:35`)把 `busy_loop_current_time()`(`ktime_get_ns() >> 10`,约微秒,`include/net/busy_poll.h:76`)还原成 ktime;`io_napi_busy_loop_timeout()`(`:137`)在 `dt == 0` 时直接返回 true。`start_time` 参数未使用——用绝对截止时间,函数注释说明"so the napi loop can be re-entered"。单 NAPI 时 `loop_end` 传给 `napi_busy_loop_rcu()`,驱动 poll 每跑完一个 budget 就被问一次"该停了吗";多 NAPI 时每个只 poll 一个 budget,外层 `do/while` 负责续轮。`io_cqring_wait()` 在 `trace_io_uring_cqring_wait()` 之前、`prepare_to_wait_exclusive()` 之前调用它(`io_uring/wait.c:271`),此时 `iowq.timeout` 已算好,`__io_napi_busy_loop()`(`:369`)据此把 `napi_busy_poll_dt` 收窄到不超出用户超时(`:374-381`),并且 **SQPOLL ring 直接 return**(`:371`)——SQPOLL 下的轮询由线程负责。

### 4.13 `io_uring/napi.c:393(io_napi_sqpoll_busy_poll)` 与 `:196(__io_napi_do_busy_loop)` —— SQ 线程里的轮询

```c
int io_napi_sqpoll_busy_poll(struct io_ring_ctx *ctx)
{
        bool is_stale = false;
        if (!READ_ONCE(ctx->napi_busy_poll_dt))
                return 0;                            /* 未注册 / 已注销 */
        if (list_empty_careful(&ctx->napi_list))
                return 0;
        scoped_guard(rcu) {
                is_stale = __io_napi_do_busy_loop(ctx, NULL, NULL);
        }
        io_napi_remove_stale(ctx, is_stale);
        return 1;
}
static inline bool __io_napi_do_busy_loop(struct io_ring_ctx *ctx,
               bool (*loop_end)(void *, unsigned long), void *loop_end_arg)
{
        switch (READ_ONCE(ctx->napi_track_mode)) {
        case IO_URING_NAPI_TRACKING_STATIC:
                return static_tracking_do_busy_loop(ctx, loop_end, loop_end_arg);
        case IO_URING_NAPI_TRACKING_DYNAMIC:
                return dynamic_tracking_do_busy_loop(ctx, loop_end, loop_end_arg);
        default:
                return false;
        }
}
/* dynamic_tracking_do_busy_loop():对链表每项 napi_busy_loop_rcu(e->napi_id, loop_end, loop_end_arg,
 * ctx->napi_prefer_busy_poll, BUSY_POLL_BUDGET),超时项记为 is_stale 并返回;static 版本恒返回 false */
```

返回值 1 只表示"确实轮询了",调用者 `io_sq_thread()` 并不使用它(`io_uring/sqpoll.c:381`),线程是否继续自旋由 `sqt_spin`/`timeout` 决定。`loop_end == NULL` 时 `__napi_busy_loop()` 在 `napi_poll()` 跑完一个 budget 后 `if (!loop_end || ...) break`(`net/core/dev.c:7160`),所以每个 NAPI 最多 poll 8 个包;`napi_busy_loop_rcu()` 带 `NAPI_F_END_ON_RESCHED`,`need_resched()` 时立即返回而不是自旋等调度,线程随后自己 `cond_resched()`。过期项在轮询结束后由 `__io_napi_remove_stale()` 持 `napi_lock` 批量删除。

### 4.14 `net/core/dev.c:7099(__napi_busy_loop)` —— 抢占 NAPI 并直接调用驱动 poll

```c
 for (;;) {
        int work = 0;
        local_bh_disable();
        bpf_net_ctx = bpf_net_ctx_set(&__bpf_net_ctx);
        if (!napi_poll) {
                unsigned long val = READ_ONCE(napi->state);
                if (val & (NAPIF_STATE_DISABLE | NAPIF_STATE_SCHED |
                           NAPIF_STATE_IN_BUSY_POLL)) {
                        /* 已被软中断/别的 busy poller 抢占:不碰 state */
                        if (flags & NAPI_F_PREFER_BUSY_POLL)
                                set_bit(NAPI_STATE_PREFER_BUSY_POLL, &napi->state);
                        goto count;
                }
                if (cmpxchg(&napi->state, val, val | NAPIF_STATE_IN_BUSY_POLL |
                            NAPIF_STATE_SCHED) != val) { /* ... goto count; */ }
                have_poll_lock = netpoll_poll_lock(napi);
                napi_poll = napi->poll;
        }
        work = napi_poll(napi, budget);            /* 直接调驱动 poll */
        trace_napi_poll(napi, work, budget);
        gro_normal_list(&napi->gro);
count:
        /* ... BUSYPOLLRXPACKETS 统计;bpf_net_ctx_clear();local_bh_enable() ... */
        if (!loop_end || loop_end(loop_end_arg, start_time))
                break;
        if (unlikely(need_resched())) { /* ... END_ON_RESCHED 则 break;否则放锁 cond_resched 后 restart ... */ }
        cpu_relax();
 }
 if (napi_poll)
         busy_poll_stop(napi, have_poll_lock, flags, budget);
```

这是 io_uring 与 NAPI 的真正交界面:`napi_busy_loop_rcu()`(`:7183`)只是加 `NAPI_F_END_ON_RESCHED` 标志并要求调用者已持 RCU 读锁;`napi_busy_loop()`(`:7195`)自己加 RCU 锁,`need_resched()` 时放锁重试而非退出(`sk_busy_loop()` 走这条路,`include/net/busy_poll.h:118`)。`cmpxchg` 一次同时拿到 `IN_BUSY_POLL` 与 `SCHED` 两个位,硬中断的 `napi_schedule_prep()` 因此看到 `SCHED` 已置位而放弃调度软中断(见 [../net/03-net-tx-rx.md](../net/03-net-tx-rx.md) §3.11)。收到的包在 `local_bh_disable()` 下由驱动 poll 直接送进协议栈,唤醒睡在 socket 上的请求。退出时 `busy_poll_stop()`(`:7043`)清 `IN_BUSY_POLL`,再调一次 `napi->poll()` 让驱动重新开中断,或按 `NAPI_F_PREFER_BUSY_POLL` 延后硬中断并启动 `napi_timer`。

## 5. 配置与开关

| 选项 / 开关 | 影响 | 位置 |
| --- | --- | --- |
| `CONFIG_IO_URING` | io_uring 全部;`sqpoll.o` 随 `io_uring.o` 一起编译,没有单独开关 | `init/Kconfig:1965`、`io_uring/Makefile:8` |
| `CONFIG_NET_RX_BUSY_POLL` | `napi.o` 仅在开启时编译;关闭时 `io_uring/napi.h:57-88` 提供桩函数:`io_register_napi()` 返回 `-EOPNOTSUPP`,`io_napi()` 恒 false,`ctx` 中也没有 `napi_*` 字段。默认 `y if !PREEMPT_RT \|\| (PREEMPT_RT && !NETCONSOLE)`,用户不可直接配置(`bool` 无 prompt) | `net/Kconfig:349`、`io_uring/Makefile:23` |
| `CONFIG_SMP` / `CONFIG_AUDIT` | `sqpoll.c`/`napi.c` 没有任何 `#ifdef CONFIG_SMP`,`SQ_AFF` 的 cpumask 校验与 `set_cpus_allowed_ptr()` 在 UP 上退化为单 CPU(推测:UP 上 `sqd->sq_cpu` 恒为 0);audit 上下文由 `audit_uring_entry(IORING_OP_NOP)`/`audit_uring_exit(true, 0)` 预建(`io_uring/sqpoll.c:333-339`),避免 prep 侧异步操作先触发 audit | — |
| `CONFIG_PREEMPT_RT` | `__napi_busy_loop()` 在 RT 上不 `preempt_disable()`(`net/core/dev.c:7118`);`napi_busy_loop_rcu()` 的 `NAPI_F_END_ON_RESCHED` 让 io_uring 的轮询在需要调度时退出重试 | `net/core/dev.c:7183` |
| `kernel.io_uring_disabled` | 2 全禁;1 仅 `CAP_SYS_ADMIN` 或 `io_uring_group` 成员;0 仅 LSM。SQPOLL 另有独立 LSM 钩子 `security_uring_sqpoll()` | `io_uring/io_uring.c:130`、`Documentation/admin-guide/sysctl/kernel.rst:496` |
| `net.core.busy_poll`(微秒) | `io_napi_init()` 用它作为 `ctx->napi_busy_poll_dt` 的**初值**(`io_uring/napi.c:247`),但 `napi_track_mode` 初值为 INACTIVE,所以未 `IORING_REGISTER_NAPI` 前 io_uring 不会轮询;`net.core.busy_read` 只影响 `SO_BUSY_POLL` 默认值,与 io_uring 无直接关系 | `net/socket.c:118`、`Documentation/admin-guide/sysctl/net.rst:194` |

tracepoint(`include/trace/events/io_uring.h`;本树**没有** `io_uring_sq_thread_wake` 之类 SQPOLL 专用 tracepoint,`sqpoll.c`/`napi.c` 中没有任何 `trace_*` 调用):

| tracepoint | 用途 | 触发点 |
| --- | --- | --- |
| `io_uring_create` | 带 `flags`,可筛出 `IORING_SETUP_SQPOLL` 的 ring | `io_uring/io_uring.c:3192` |
| `io_uring_register` | `opcode` 为 27/28 即 NAPI 注册/注销,`ret` 可见 | `io_uring/register.c:1127` |
| `io_uring_submit_req` | 记录 `sq_thread` 字段,区分 SQ 线程提交与应用提交 | `io_uring/io_uring.c:1985` |
| `io_uring_poll_arm` / `io_uring_task_work_run` | 每次 arm poll(即 DYNAMIC 追踪可能发生的时刻)/ `io_sq_tw()` 跑的每批 task_work | `io_uring/poll.c:735`、`io_uring/tw.c:124` |
| `io_uring_cqring_wait` | 在 busy loop **之后**、睡眠之前触发,因此看不到轮询本身 | `io_uring/wait.c:273` |
| `napi_poll` | 每次 `__napi_busy_loop()` 调驱动 poll | `include/trace/events/napi.h:14` |

fdinfo(`/proc/<pid>/fdinfo/<fd>`,`io_uring/fdinfo.c:60(__io_uring_show_fdinfo)`):SQPOLL 段(`:183-214`)输出 `SqThread`(线程 pid,经 RCU 读 `sq->thread`,与线程退出竞争时为 -1)、`SqThreadCpu`(`sqd->sq_cpu`)、`SqTotalTime`(`io_sq_cpu_usec(tsk)`)、`SqWorkTime`(`sqd->work_time`);NAPI 段由 `io_uring/fdinfo.c:34(napi_show_fdinfo)` 输出 `NAPI: enabled|disabled`、`napi tracking: dynamic|static`、`napi_busy_poll_dt`(纳秒)、`napi_prefer_busy_poll`。

## 6. 与其他模块的交互

### 6.1 上下游调用关系

| 方向 | 模块 | 交互 |
| --- | --- | --- |
| 上游 | `io_uring_setup()` / `io_uring_enter()` / `io_uring_register()` | 创建线程;唤醒/等待 SQ;注册 NAPI 参数(`io_uring/register.c:971-983`);`IORING_REGISTER_IOWQ_AFF` 经 `__io_register_iowq_aff()`(`:299`)→ `io_sqpoll_wq_cpu_affinity()`(`io_uring/sqpoll.c:595`) |
| 上游 | 进程/线程子系统 | `create_io_thread()`(`kernel/fork.c:2727`)以 `CLONE_THREAD\|CLONE_VM\|CLONE_FILES\|CLONE_SIGHAND\|CLONE_IO` 创建 user worker,线程属于应用的线程组;`set_cpus_allowed_ptr()`、`wake_up_process()`、`get_signal()`、`wake_up_new_task()`;见 [../process/62-kthread.md](../process/62-kthread.md)、[../process/05-sched.md](../process/05-sched.md) |
| 上游 | cred / LSM / audit | `override_creds(sq_creds)`(`io_uring/sqpoll.c:240`,见 [../process/61-cred.md](../process/61-cred.md));`security_uring_sqpoll()`(`security/security.c:5685`);`audit_uring_entry/exit` |
| 下游 | 提交引擎 | `io_submit_sqes()`(02 篇)、`io_do_iopoll()`(`io_uring/rw.c:1313`,09 篇) |
| 下游 | io-wq | SQ 线程的 `tctx->io_wq` 在 `io_uring_alloc_task_context()`(`io_uring/tctx.c:82`)中创建;`io_wq_cancel_cb()`(`io_uring/io-wq.c:1328`)在退出时取消;`io_wq_cpu_affinity()`(`io_uring/io-wq.c:1606`);见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) |
| 下游 | task_work | `io_sq_tw()` → `tctx_task_work_run()`(`io_uring/tw.c:63`)跑 `tctx->task_list`;`io_req_normal_work_add()`(`:242`)对 SQPOLL 用 `__set_notify_signal()`(`include/linux/sched/signal.h:361`)而非 `task_work_add()`;见 [15-io-uring-task-work.md](./15-io-uring-task-work.md) |
| 下游 | poll | `io_napi_add()` 的两个调用点都在 arm poll 路径;SQPOLL 下 poll 请求的 task_work 由线程执行;见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) |
| 下游 | NAPI 核心层 | `napi_busy_loop_rcu()`/`__napi_busy_loop()`(`net/core/dev.c:7183`/`:7099`)、`napi_by_id()`(`:818`)、`busy_poll_stop()`(`:7043`);`sk->sk_napi_id` 由收包路径记录(`include/net/busy_poll.h:153`);见 [../net/02-net-device.md](../net/02-net-device.md) §2.4/§3.8、[../net/03-net-tx-rx.md](../net/03-net-tx-rx.md) §3.11 |
| 平行 | 等待队列 / 传统 AIO | `sqd->wait`、`ctx->sqo_sq_wait`、`ctx->cq_wait` 都是 `wait_queue_head_t`,见 [../sync/49-wait-queue.md](../sync/49-wait-queue.md);传统 AIO 的 `io_submit()` 没有常驻提交线程,也不做 busy poll,见 [../fs/04-fs-aio.md](../fs/04-fs-aio.md) |

### 6.2 与旧版本的差异

以下各条描述的是本树可核实的现状;涉及"旧版如何"的对照来自常见 5.15/6.x 资料,未在本树内核实,标为「推测」。

1. **`io_sq_data` 的形态**:本树用 `refs`(ring 侧)+ `free_refs`(ring 侧与线程侧各一份)两个 refcount、`park_pending` 原子计数和 `state` 位图,**没有** `parked` 布尔、`pending_kthread`、`completion` 字段(`io_uring/sqpoll.h:3-23`);`io_sq_thread_stop()` 明确"不等待"线程退出(`io_uring/sqpoll.c:77-84` 注释)。推测:6.x 及以前的实现有 `sqd->parked` 与 `sqd->completion`,退出路径要 `wait_for_completion()`。
2. **IOPOLL 收割函数**:SQ 线程调用的是 `io_do_iopoll(ctx, true)`(`io_uring/sqpoll.c:244`),不是 `io_iopoll_check()`;后者只在 `io_uring_enter()` 的 `IO_RING_F_SYSCALL_IOPOLL` 路径使用(`io_uring/io_uring.c:2766-2773`),而该标志在 SQPOLL 下不会被置位(`:3116-3118`)。
3. **task_work 载体**:SQ 线程跑的是 `tctx->task_list`(mpsc 队列)上的 `io_task_work`,由 `io_sq_tw()` 限额 32 条(`io_uring/sqpoll.c:285-294`、`io_uring/tw.c:63`);`io_req_normal_work_add()` 对 SQPOLL 不调用 `task_work_add()`,只 `__set_notify_signal()`(`io_uring/tw.c:262-264`),`notify_method` 在创建时固定为 `TWA_SIGNAL_NO_IPI`。
4. **NAPI 追踪入口**:本树 `io_napi_add()` 只在 `poll.c` 的 arm poll 路径被调用(`io_uring/poll.c:356`、`:658`),不在 `recv`/`accept`/`connect` 等 opcode 的 prep 函数里(全树 `rg io_napi_add` 只有声明、两个内联定义与这两个调用)。推测:6.1 引入时是在 `io_recvmsg_prep()`/`io_accept_prep()` 等处调用。
5. **NAPI 控制面 opcode 与互斥**:`IO_URING_NAPI_STATIC_ADD_ID`/`STATIC_DEL_ID` 与 `op_param` 字段是比 `REGISTER_OP` 更新的扩展(uAPI 注释 "register/ungister backward compatible opcode"、`TRACKING_DYNAMIC = 0` "must be 0 for backward compatibility",`include/uapi/linux/io_uring.h:919-933`);`io_register_napi()` 拒绝 `IORING_SETUP_IOPOLL` ring(`io_uring/napi.c:310`)。
6. **SQPOLL 可搭配的 setup 标志被收紧**:`io_uring_sanitise_params()` 拒绝 SQPOLL 与 `COOP_TASKRUN`/`TASKRUN_FLAG`/`DEFER_TASKRUN` 共存(`io_uring/io_uring.c:2915-2922`),`SQ_REWIND` 也与 SQPOLL 互斥(`:2904-2907`),所以 SQPOLL 下 `IORING_SQ_TASKRUN` 永远不会置位。线程死亡后 `io_uring_enter()` 返回 `-EOWNERDEAD`(`:2729-2731`),由 `io_sq_thread()` 退出时 `rcu_assign_pointer(sqd->thread, NULL)`(`io_uring/sqpoll.c:457`)保证,退出时还会给所有 ctx 置 `NEED_WAKEUP`(`:459-460`),让睡眠中的应用醒来并看到错误。

### 6.3 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建 / mmap / 销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询(本篇) |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers / files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写 / splice / fsync / advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close / 文件系统元数据操作 / uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll / epoll / timeout / eventfd / clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- `Documentation/networking/napi.rst:260-273`:"Busy polling" 一节,说明 busy polling 的代价,以及 `SO_BUSY_POLL`/`net.core.busy_poll`/io_uring API 三种启用方式;`Documentation/admin-guide/sysctl/net.rst:180-203`:`busy_read`、`busy_poll` 的含义与推荐值;`Documentation/admin-guide/sysctl/kernel.rst:496`:`io_uring_disabled`、`io_uring_group`。
- `include/uapi/linux/io_uring.h`:`IORING_SETUP_SQPOLL`(175)、`IORING_SQ_NEED_WAKEUP`(576)、`struct io_uring_params`(612)、`struct io_uring_napi`(936);`io_uring/io_uring.c:25-27` 文件头注释:SQPOLL 下应用侧的内存屏障约定。
- 本树没有 `Documentation/userspace-api/io_uring/` 目录,`io_uring_setup(2)`/`io_uring_enter(2)`/`io_uring_register(2)` 的 uAPI 说明以头文件注释与 liburing 项目的 man 页为准。
- 相关文档:[../net/02-net-device.md](../net/02-net-device.md)(NAPI 对象)、[../net/03-net-tx-rx.md](../net/03-net-tx-rx.md)(NAPI 调度与 `net_rx_action`)、[../net/14-net-xdp.md](../net/14-net-xdp.md)(驱动 NAPI poll 内的 XDP)、[../process/62-kthread.md](../process/62-kthread.md)(内核线程与 user worker)、[../sync/49-wait-queue.md](../sync/49-wait-queue.md)(等待队列)。
