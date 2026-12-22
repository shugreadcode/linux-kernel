# 13 poll、epoll、timeout 与 eventfd

> **对应源码**:`io_uring/poll.c`、`io_uring/poll.h`、`io_uring/epoll.c`、`io_uring/timeout.c`、`io_uring/timeout.h`、`io_uring/eventfd.c`、`io_uring/register.c`、`io_uring/io_uring.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 里绝大多数"等某件事发生"的请求最终都落到本篇的四个机制上:**POLL_ADD**(在文件的等待队列上挂一个回调,事件到达时投 CQE,支持 multishot)、**armed poll(预设轮询)**(`IORING_FEAT_FAST_POLL`:任何返回 `-EAGAIN` 的 op 先被挂到等待队列,就绪后在 task_work 里重新发起,而不是立刻退化到 io-wq 阻塞执行)、**TIMEOUT / LINK_TIMEOUT**(hrtimer 驱动的纯超时、按 CQE 个数计数的超时,以及给链接请求加的"看门狗")与 **eventfd 注册**(有新 CQE 时通知应用)。`EPOLL_CTL` / `EPOLL_WAIT` 把 epoll 的控制面与非阻塞收割搬进 SQE;`IORING_REGISTER_CLOCK` 决定 ring 等待 CQE 时用哪只时钟。

入口:各 opcode 的 prep/issue 在 `io_uring/opdef.c:120`、`:165`、`:318`、`:539` 一带登记(`io_poll_add_prep`/`io_poll_add`、`io_timeout_prep`/`io_timeout`、`io_epoll_ctl_prep`/`io_epoll_ctl` 等);armed poll 从 `io_queue_async()`(`io_uring/io_uring.c:1717(io_queue_async)`)与 `io_wq_submit_work()`(`io_uring/io_uring.c:1575(io_wq_submit_work)`)进入 `io_arm_poll_handler()`(`io_uring/poll.c:739(io_arm_poll_handler)`);eventfd 与 ring 时钟由 `io_uring_register(IORING_REGISTER_EVENTFD / _EVENTFD_ASYNC / _CLOCK)` 进入 `io_uring/register.c`。

本篇结构:§2 数据结构(重点是串起 poll 请求生命周期的 `poll_refs` 所有权协议)→ §3 流程(POLL_ADD 生命周期与 multishot 状态机、armed poll 的结构、POLL_REMOVE、epoll、TIMEOUT 的计数语义、linked timeout 竞态、eventfd、ring 时钟)→ §4 逐函数走读 → §5 Kconfig / tracepoint / fdinfo → §6 上下游、与旧版本差异、系列索引 → §7 参考资料。task_work 的投递与运行归 [15-io-uring-task-work.md](./15-io-uring-task-work.md),取消框架归 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md),等待队列与 epoll 内部归 [../sync/49-wait-queue.md](../sync/49-wait-queue.md) 与 [../fs/03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)。

## 2. 关键数据结构

### 2.1 poll 侧:三组对象

| 结构 | 字段与含义 | 定义位置 |
| --- | --- | --- |
| `struct io_poll` | 一个挂在某个 `wait_queue_head` 上的轮询:`file`;`head`(等待队列头,用 `smp_load_acquire` / `smp_store_release` 访问,`NULL` 表示不再碰该队列);`events`(经 `io_poll_unmask()` 补全的 EPOLL 位,高位同时含 `EPOLLET` / `EPOLLONESHOT` / `EPOLLEXCLUSIVE` 行为标志);`retries`(仅 armed poll 使用,从 `APOLL_MAX_RETRY` 递减);`wait`(`struct wait_queue_entry`,回调 `io_poll_wake`,`private` 的最低位用 `IO_WQE_F_DOUBLE` 标记"这是第二个条目") | `io_uring/poll.h:13`、`io_uring/poll.c:44`–`:54` |
| `struct async_poll` | armed poll 的容器:`poll`(第一个条目)+ `double_poll`(文件用两个等待队列时 `kmalloc_obj(GFP_ATOMIC)` 出来的第二个 `io_poll`) | `io_uring/poll.h:21` |
| `struct io_poll_table` | arm 期间在栈上的 `poll_table_struct` 扩展:`pt._qproc` = `io_poll_queue_proc`(POLL_ADD)或 `io_async_queue_proc`(armed poll),`pt._key` = 感兴趣的事件;`req`;`nr_entries`(被挂到几个等待队列);`error`;`owning`(是否持有 `poll_refs` 所有权);`result_mask`(仅当 arm 返回 `>0` 时有效) | `io_uring/poll.c:34` |
| `struct io_poll_update` | `POLL_REMOVE` 的命令区:`old_user_data`(`sqe->addr`)、`new_user_data`(`sqe->off`)、`events`、`update_events`、`update_user_data` | `io_uring/poll.c:25` |

两种布局:**POLL_ADD** 的第一个 `io_poll` 放在请求的命令区(`io_kiocb_to_cmd(req, struct io_poll)`),第二个放在 `req->async_data`(`io_poll_queue_proc()` 把 `(struct io_poll **)&req->async_data` 当作 `poll_ptr` 传入,`io_uring/poll.c:543(io_poll_queue_proc)`);**armed poll** 的两者分别在 `req->apoll->poll` 与 `req->apoll->double_poll`(`io_async_queue_proc()` 做同样的事,`io_uring/poll.c:671(io_async_queue_proc)`)。`io_poll_get_single()`(`io_uring/poll.c:114(io_poll_get_single)`)/ `io_poll_get_double()`(`io_uring/poll.c:106(io_poll_get_double)`)按 opcode 区分布局;`REQ_F_SINGLE_POLL` / `REQ_F_DOUBLE_POLL` 记录对应条目此刻是否真的挂在等待队列上,`io_poll_remove_entries()`(`io_uring/poll.c:183(io_poll_remove_entries)`)只摘除置位的那些。

### 2.2 `poll_refs`:所有权协议

`req->poll_refs`(`include/linux/io_uring_types.h:835`)是一个把"引用计数 + 两个标志"打包在一起的 `atomic_t`:

| 位 | 名称 | 含义 | 源码依据 |
| --- | --- | --- | --- |
| 29:0 | `IO_POLL_REF_MASK` | 引用计数。**0** = 无人拥有,请求安静地挂在等待队列上;**1** = 唯一所有者(正在跑 task_work、正在 arm、或正在取消);**≥2** = 所有者之外还有人"投了一票"(并发的 `io_poll_wake()`、`io_poll_multishot_retry()`),所有者释放前必须重新检查 | `io_uring/poll.c:46(IO_POLL_REF_MASK)`、注释 `io_uring/poll.c:87-92` |
| 30 | `IO_POLL_RETRY_FLAG` | 慢路径在计数已非零时设置,提醒所有者"状态可能变了,重新 `vfs_poll()`" | `io_uring/poll.c:45(IO_POLL_RETRY_FLAG)`、`io_uring/poll.c:73(io_poll_get_ownership_slowpath)` |
| 31 | `IO_POLL_CANCEL_FLAG` | `io_poll_mark_cancelled()` 置位;所有者看到后以 `-ECANCELED` 完成请求 | `io_uring/poll.c:44(IO_POLL_CANCEL_FLAG)`、`io_uring/poll.c:101(io_poll_mark_cancelled)` |
| — | `IO_POLL_REF_BIAS`(128) | 计数 ≥128(或带任一标志位)时走慢路径,避免计数部分溢出 | `io_uring/poll.c:52(IO_POLL_REF_BIAS)` |

规则写在 `io_uring/poll.c:87-92` 的注释里:**没有所有权就不许改请求**——这同时避免了"两个上下文并发投 task_work"和"arm 与唤醒之间的竞争"。取所有权的唯一入口是 `io_poll_get_ownership()`(`io_uring/poll.c:94(io_poll_get_ownership)`):快路径在计数 <128 时一次 `atomic_fetch_inc`,旧值的计数部分为 0 即成为所有者;否则只是把计数抬高。慢路径先 `atomic_fetch_or(IO_POLL_RETRY_FLAG)`,计数非零直接返回假,为 0 再 `fetch_inc` 抢所有权。释放是 `io_poll_check_events()` 末尾的 `atomic_cmpxchg(&req->poll_refs, v, 0)`:成功才放手,失败说明有人在此期间又投了一票,必须再循环一次。

### 2.3 `struct io_kiocb` 与 `struct io_ring_ctx` 的相关字段

| 字段 | 含义 | 定义位置 |
| --- | --- | --- |
| `req->apoll` / `req->apoll_events` | armed poll 的 `struct async_poll`;`apoll_events` 是 arm 时缓存的 `poll->events`,与完成批量的 `comp_list` 共用 union(armed poll 请求不进完成批量链) | `include/linux/io_uring_types.h:831`、`:805` |
| `req->hash_node` / `req->async_data` | 挂进 `ctx->cancel_table` 的节点(与 `iopoll_node` / `rcu_head` 共用 union);POLL_ADD 的第二个 `io_poll`、timeout 的 `io_timeout_data` | `include/linux/io_uring_types.h:824`、`:833` |
| `ctx->cancel_table` | `struct io_hash_table { hbs; hash_bits }`,桶数 `clamp(ilog2(cq_entries) - 5, 1, 8)`;`io_poll_req_insert()` 用 `hash_long(user_data)` 选桶,修改需持 `uring_lock` | `include/linux/io_uring_types.h:106`、`:412`;`io_uring/io_uring.c:244`;`io_uring/poll.c:121(io_poll_req_insert)` |
| `ctx->apoll_cache` | `struct async_poll` 的 `alloc_cache`,上限 `IO_POLL_ALLOC_CACHE_MAX`(32) | `include/linux/io_uring_types.h:413`;`io_uring/io_uring.c:258`;`io_uring/poll.h:5` |
| `ctx->timeout_lock` / `timeout_list` / `ltimeout_list` / `cq_last_tm_flush` | 超时子系统:按 `target_seq` 排序的 TIMEOUT 链表、linked timeout 链表、上次 flush 时的 CQE 序号;用 `raw_spinlock_t` 是因为 hrtimer 回调在硬中断上下文取它 | `include/linux/io_uring_types.h:464`–`:467` |
| `ctx->cq_timeouts` | 已触发(到期或被取消)的超时个数,单调递增;用来把它们自己的 CQE 从"事件计数"中剔除,并唤醒等 CQE 的 `io_cqring_wait()` | `include/linux/io_uring_types.h:458`;`io_uring/io_uring.h:169` |
| `ctx->io_ev_fd` / `IO_RING_F_HAS_EVFD` | eventfd 注册(`__rcu`);`SHOULD_FLUSH_MASK` 让 CQ 提交后只在"有 eventfd / 带计数的 timeout / ring 被 poll"时才进入 `__io_commit_cqring_flush()` | `include/linux/io_uring_types.h:443`、`:319`;`io_uring/io_uring.h:564`;`io_uring/io_uring.c:531(__io_commit_cqring_flush)` |
| `ctx->clockid` / `ctx->clock_offset` | ring 时钟,默认 `CLOCK_MONOTONIC` + `0`(走 `ktime_get()`),可改为 `CLOCK_BOOTTIME` + `TK_OFFS_BOOT` | `include/linux/io_uring_types.h:348`;`io_uring/io_uring.c:3090`;`io_uring/io_uring.h:632(io_get_time)` |
| `ctx->poll_wq` / `IO_RING_F_POLL_ACTIVATED` | ring 自己的等待队列(供 poll/epoll 监听 io_uring fd);`__io_wq_wake()` 以 `EPOLLIN \| EPOLL_URING_WAKE` 为 key 唤醒 | `io_uring/io_uring.c:277`、`:2311`;`io_uring/io_uring.h:484(__io_wq_wake)` |

### 2.4 timeout 与 eventfd 侧结构

| 结构 / 符号 | 字段与含义 | 定义位置 |
| --- | --- | --- |
| `struct io_timeout` | `off`(`sqe->off`:计数模式需要的 CQE 个数,或 multishot 的重复次数)、`target_seq`(计数模式的目标 CQE 序号)、`repeats`(multishot 剩余次数)、`list`(挂在 `timeout_list` 或 `ltimeout_list`)、`head`(linked timeout 反向指向被守护的请求)、`prev`(定时器触发时暂存 head) | `io_uring/timeout.c:17` |
| `struct io_timeout_data` | 放在 `req->async_data`:`req`、`timer`(`struct hrtimer`)、`time`、`mode`(`HRTIMER_MODE_ABS` / `REL`)、`flags`(`sqe->timeout_flags`) | `io_uring/timeout.h:3` |
| `struct io_timeout_rem` | `TIMEOUT_REMOVE` 的命令区:`addr`(目标 user_data)、`time`、`flags`、`ltimeout`(是否带 `IORING_LINK_TIMEOUT_UPDATE`) | `io_uring/timeout.c:29` |
| `IO_RING_F_OFF_TIMEOUT_USED` | ring 上出现过带 `off` 的 timeout,此后每次 CQ 提交后要调 `io_flush_timeouts()` | `include/linux/io_uring_types.h:317`;`io_uring/timeout.c:635` |
| `struct io_ev_fd` | `cq_ev_fd`(`eventfd_ctx`)、`eventfd_async`(只允许 io-wq 触发)、`last_cq_tail`(受 `completion_lock` 保护,保证"只有新 CQE 才计数")、`refs`、`ops`(`IO_EVENTFD_OP_SIGNAL_BIT` 用于去重延迟信号)、`rcu` | `io_uring/eventfd.c:14` |
| `IORING_CQ_EVENTFD_DISABLED` | 应用写 `cq_ring->cq_flags` 置位即可临时关闭通知,内核在 `io_eventfd_signal()` 里读它 | `include/uapi/linux/io_uring.h:597`;`io_uring/eventfd.c:87` |

### 2.5 uAPI 速查

| opcode / register | SQE 字段 | flags | 位置 |
| --- | --- | --- | --- |
| `IORING_OP_POLL_ADD` | `fd`、`poll32_events`(32 位 epoll 事件集)、`len` | `IORING_POLL_ADD_MULTI`(multishot)、`IORING_POLL_ADD_LEVEL`(电平触发,即不加 `EPOLLET`) | `include/uapi/linux/io_uring.h:262`、`:380`、`:383` |
| `IORING_OP_POLL_REMOVE` | `addr` = 旧 user_data、`off` = 新 user_data、`poll32_events`、`len` | `IORING_POLL_UPDATE_EVENTS` / `_USER_DATA`(带任一则变为"更新"),可叠加 `_MULTI` | `include/uapi/linux/io_uring.h:263`、`:381`、`:382` |
| `IORING_OP_TIMEOUT` | `addr`(`struct __kernel_timespec *`,或 `IMMEDIATE_ARG` 时的纳秒数)、`off`、`len` 必须为 1、`timeout_flags` | `IORING_TIMEOUT_ABS` / `BOOTTIME` / `REALTIME` / `ETIME_SUCCESS` / `MULTISHOT` / `IMMEDIATE_ARG` | `include/uapi/linux/io_uring.h:267`、`:351`–`:358` |
| `IORING_OP_TIMEOUT_REMOVE` | `addr` = 目标 user_data、`addr2` = 新时间、`timeout_flags` | `IORING_TIMEOUT_UPDATE`、`IORING_LINK_TIMEOUT_UPDATE` | `include/uapi/linux/io_uring.h:268`、`:352`、`:360` |
| `IORING_OP_LINK_TIMEOUT` | 同 TIMEOUT,但 `off` 必须为 0,且必须紧跟在被守护的请求之后 | — | `include/uapi/linux/io_uring.h:271` |
| `IORING_OP_EPOLL_CTL` / `IORING_OP_EPOLL_WAIT` | 前者:`fd` = epfd、`off` = 目标 fd、`len` = op、`addr` = `struct epoll_event __user *`;后者:`fd` = epfd、`addr` = `struct epoll_event __user *`、`len` = maxevents | — | `include/uapi/linux/io_uring.h:285`、`:315` |
| `IORING_REGISTER_EVENTFD`(4) / `_EVENTFD_ASYNC`(7) / `IORING_UNREGISTER_EVENTFD` | `arg` 指向一个 `__s32` 的 eventfd | — | `include/uapi/linux/io_uring.h:657`、`:660` |
| `IORING_REGISTER_CLOCK`(29) | `struct io_uring_clock_register { __u32 clockid; __u32 __resv[3]; }` | `CLOCK_MONOTONIC` 或 `CLOCK_BOOTTIME` | `include/uapi/linux/io_uring.h:701`、`:838` |

### 2.6 请求标志

| 标志 | 置位点 | 含义 |
| --- | --- | --- |
| `REQ_F_SINGLE_POLL` / `REQ_F_DOUBLE_POLL` | `__io_queue_proc()`(`io_uring/poll.c:486(__io_queue_proc)`);`io_poll_wake()` 与 `io_poll_add()`/`io_arm_apoll()` 清除 | 第一 / 第二个条目当前挂在等待队列上,摘除时据此决定要动哪个 `io_poll` |
| `REQ_F_POLLED` | `io_arm_apoll()`(`io_uring/poll.c:713(io_arm_apoll)`) | 已是 armed poll;重试时复用 `req->apoll` 而不是重新分配 |
| `REQ_F_APOLL_MULTISHOT` | rw / net / uring_cmd 的 multishot prep(`io_uring/rw.c:452`、`io_uring/net.c:843`) | armed poll 不加 `EPOLLONESHOT`;就绪后重新发起 op 而不是直接完成 |
| `REQ_F_POLL_NO_LAZY` | `__io_arm_poll_handler()`(`EPOLLEXCLUSIVE`)、`io_uring/net.c:1438` | 投 task_work 时不带 `IOU_F_TWQ_LAZY_WAKE`,每个事件都要及时唤醒 |
| `REQ_F_CAN_POLL` / `REQ_F_CLEAR_POLLIN` | `io_file_can_poll()`(`io_uring/io_uring.h:615(io_file_can_poll)`)缓存 `file_can_poll()` / `io_uring/net.c:826`(`MSG_ERRQUEUE`) | 避免重复调用 `->poll` / arm 时去掉 `EPOLLIN` |
| `REQ_F_ARM_LTIMEOUT` / `REQ_F_LINK_TIMEOUT` | `__io_timeout_prep()` / `__io_prep_linked_timeout()`(`io_uring/io_uring.c:347(__io_prep_linked_timeout)`) | 被守护请求"待武装" / "已武装" linked timeout |

`IOU_F_TWQ_LAZY_WAKE` / `IOU_F_TWQ_IN_WAKE`(`include/linux/io_uring_types.h:23`、`:31`)是投 task_work 时的两个提示位:前者只在 `IORING_SETUP_DEFER_TASKRUN` 下有意义,表示"攒够等待者需要的 CQE 数再唤醒";后者表示"本次投递发生在某个等待队列的唤醒回调里,持有提供者的锁",此时不能内联去敲 eventfd。

## 3. 核心流程

### 3.1 POLL_ADD:从提交到挂上等待队列

```text
io_uring_enter(IORING_OP_POLL_ADD)                                   (03 篇:io_init_req → io_queue_sqe)
 ├─ io_poll_add_prep()           io_uring/poll.c:953   buf_index/off/addr 必须为 0;len ⊆ IORING_POLL_ADD_MULTI;events = io_poll_parse_events()
 └─ io_poll_add()                io_uring/poll.c:970   清掉上一轮的 async_data 与 SINGLE/DOUBLE_POLL 标志
     └─ __io_arm_poll_handler(req, poll, &ipt, poll->events)        io_uring/poll.c:574
         ├─ io_init_poll_iocb():head = NULL,events |= io_poll_unmask(),wait.func = io_poll_wake   :144
         ├─ ipt->owning = issue_flags & IO_URING_F_UNLOCKED;atomic_set(poll_refs, owning)
         ├─ mask = vfs_poll(req->file, &ipt.pt) & poll->events          include/linux/poll.h:78
         │    ├─ poll_wait(file, wq, pt) → ipt.pt._qproc = io_poll_queue_proc() → __io_queue_proc()   :543 / :486
         │    │     └─ add_wait_queue(head, &poll->wait);REQ_F_SINGLE_POLL;nr_entries++
         │    └─ 返回文件当前就绪的事件位
         ├─ ipt->error || nr_entries == 0 → io_poll_remove_entries();拿不到所有权则 mark_cancelled 返回 0
         ├─ mask && ET+ONESHOT → 能内联完成:摘条目,ipt->result_mask = mask,返回 1
         ├─ io_poll_add_hash():uring_lock 下插入 ctx->cancel_table     :559
         ├─ mask && ET && 有所有权 → __io_poll_execute(mask):投 task_work  :223
         └─ owning(io-wq 发起)→ cmpxchg(poll_refs,1→0);失败说明期间被唤醒,也投 task_work
```

`io_poll_parse_events()`(`io_uring/poll.c:906(io_poll_parse_events)`)决定 `events` 的默认行为:不带 `IORING_POLL_ADD_MULTI` 就补 `EPOLLONESHOT`,不带 `IORING_POLL_ADD_LEVEL` 就补 `EPOLLET`,再用 `demangle_poll()` 把 `POLL*` 位转成 `EPOLL*` 位(`include/linux/poll.h:130`)。`io_init_poll_iocb()`(`io_uring/poll.c:144(io_init_poll_iocb)`)再经 `io_poll_unmask()`(`io_uring/poll.c:133(io_poll_unmask)`)把 `EPOLLERR|EPOLLHUP|EPOLLNVAL`(读方向再加 `EPOLLRDHUP`)无条件加进去——用户没有要求也要报告这些"异常"事件,而"对端不再发送"只对读者算事件。`__io_arm_poll_handler()` 的返回值约定(注释 `io_uring/poll.c:568-573`):**0** = 已交给 poll 或 task_work,调用者不得再碰请求;**>0** = 在 arm 处内联完成,掩码在 `ipt->result_mask`;**<0** = 错误码。

### 3.2 三种结束方式:唤醒、取消、POLL_REMOVE

**唤醒**。文件状态变化时,等待队列的 `__wake_up_common()`(`kernel/sched/wait.c:93`)在持 `head->lock` 的情况下调用每个条目的回调,`io_poll_wake()`(`io_uring/poll.c:422(io_poll_wake)`)在该上下文里做四件事:(1)key 含 `POLLFREE` → `io_pollfree_wake()`(`io_uring/poll.c:413(io_pollfree_wake)`);(2)key 非零但与请求的事件不交(排除 `EPOLLONESHOT|EPOLLPRI`)→ 返回 0;(3)key 含 `EPOLL_URING_WAKE` → 强制 `EPOLLONESHOT`(§3.5);(4)`io_poll_get_ownership()` 成功 → 单发请求顺手把条目从队列摘掉并清 `SINGLE/DOUBLE_POLL` 标志,然后 `__io_poll_execute(req, mask, IOU_F_TWQ_IN_WAKE)`(`io_uring/poll.c:223(__io_poll_execute)`:写 `cqe.res`、设 `io_task_work.func = io_poll_task_func`、`trace_io_uring_task_add`、按 `REQ_F_POLL_NO_LAZY` 决定是否加 `IOU_F_TWQ_LAZY_WAKE`、投 task_work)。拿不到所有权也没关系:计数已被抬高,所有者会在 `cmpxchg` 时发现。返回 1 只对 `EPOLLEXCLUSIVE` 的独占条目有意义(`__wake_up_common()` 用它递减 `nr_exclusive`)。

**task_work**。`io_poll_task_func()`(`io_uring/poll.c:360(io_poll_task_func)`)先调 `io_poll_check_events()`(§3.3);返回 `IOU_POLL_NO_ACTION` 就直接返回(请求继续 armed);返回 `IOU_POLL_REQUEUE` 就 `__io_poll_execute(req, 0, 0)` 把 task_work 排到队尾;否则 `io_poll_remove_entries()` 摘条目、`hash_del`(task_work 持 `uring_lock`),然后分流:单发 POLL_ADD 把 `cqe.res` 用 `mangle_poll()` 转回 `POLL*` 位后 `io_req_task_complete()`;`IOU_POLL_REISSUE` → `io_req_task_submit()` 重新 arm;其他负值作为错误完成。armed poll 的请求在 `IOU_POLL_DONE`/`REISSUE` 时 `io_req_task_submit()` 回到 `io_issue_sqe()` 重发 op,`REMOVE_POLL_USE_RES` 用已写好的结果完成,其余 `io_req_defer_failed()`。

**取消**。`io_poll_cancel_req()`(`io_uring/poll.c:404(io_poll_cancel_req)`)只做两步:`io_poll_mark_cancelled()` 置 `CANCEL` 标志,`io_poll_execute(req, 0, 0)`(`io_uring/poll.c:237(io_poll_execute)`)尝试取所有权并投 task_work。于是无论谁持有请求,`io_poll_check_events()` 开头都会看到标志并以 `-ECANCELED` 结束。取消框架(`io_try_cancel()` → `io_poll_cancel()`,`io_uring/cancel.c:114(io_try_cancel)`、`io_uring/poll.c:895(io_poll_cancel)`)与退出时的批量清理(`io_uring_cancel_generic()` → `io_poll_remove_all()`、`io_kill_timeouts()`,`io_uring/cancel.c:605(io_uring_cancel_generic)`)见 14 篇,§4.7 只讲 `io_poll_cancel*` 的匹配规则。**POLL_REMOVE** 见 §3.6。

### 3.3 multishot POLL_ADD 状态机

```mermaid
stateDiagram-v2
    direction TB
    [*] --> New : io_poll_add()
    New --> Inline : vfs_poll 已就绪且 ET+ONESHOT 单发 → CQE = mask
    New --> Armed : 挂到 waitqueue,插入 cancel_table,poll_refs = 0
    Armed --> Armed : io_poll_remove 更新 events 或 user_data 后重新 arm
    Armed --> Owned : io_poll_wake 取得所有权 → __io_poll_execute
    Armed --> Owned : io_poll_cancel_req 置 CANCEL 标志并投 task_work
    Armed --> Owned : key 含 EPOLL_URING_WAKE → 强制 ONESHOT
    Owned --> Posted : io_poll_check_events 中 vfs_poll 有事件 → io_req_post_cqe 带 MORE
    Owned --> Armed : vfs_poll 无事件 伪唤醒 → 释放所有权继续等
    Owned --> Owned : poll_refs 被抬高 并发唤醒 或 multishot_retry → 再循环一次
    Posted --> Armed : cmpxchg 把 poll_refs 归零成功,条目仍在 waitqueue 上
    Posted --> Final : CQ 满且不允许溢出 → 最终 CQE = mask 无 MORE
    Owned --> Final : CANCEL 标志 → CQE = -ECANCELED
    Owned --> Final : 被强制 ONESHOT → CQE = mask
    Inline --> [*]
    Final --> [*] : io_poll_remove_entries + hash_del + io_req_task_complete
```

multishot 的本质只有一句话:**请求永远留在等待队列上,每次事件到达就 post 一条带 `IORING_CQE_F_MORE` 的 CQE,然后释放所有权继续等**。`io_poll_check_events()` 的循环(`io_uring/poll.c:254-358`)按顺序做:

1. `tw.cancel` → `-ECANCELED`。读 `poll_refs`;若 `!= 1`:计数为 0 是 bug(`WARN_ON_ONCE`);`CANCEL` → `-ECANCELED`;计数 ≥2 说明掩码可能过期 → `cqe.res = 0`;`RETRY` → 清标志并同样置 0。
2. `cqe.res == 0` 时做一次**不注册等待队列**的 `vfs_poll(req->file, &pt)`(`pt._qproc` 为 `NULL`,`_key = apoll_events`),结果与 `apoll_events` 相与。为 0:multishot(`!EPOLLONESHOT`)直接 `continue`,循环末尾释放所有权后返回 `NO_ACTION`;带 `EPOLLONESHOT` 的请求(单发 armed poll 或被伪唤醒的单发 POLL_ADD)返回 `IOU_POLL_REISSUE`。
3. `apoll_events & EPOLLONESHOT` → `IOU_POLL_DONE`,掩码留在 `cqe.res`。
4. 否则是 multishot。**POLL_ADD**(无 `REQ_F_APOLL_MULTISHOT`):`io_req_post_cqe(req, mangle_poll(res & apoll_events), IORING_CQE_F_MORE)`(`io_uring/io_uring.c:928(io_req_post_cqe)`),失败则把掩码写入 `cqe.res` 并返回 `REMOVE_POLL_USE_RES`——这条最终 CQE 不带 `MORE`。**armed poll 驱动的 multishot op**(recv/read multishot 等):若 `HUP` 且计数 >1,先放掉多余引用并 `again = true`;然后 `io_poll_issue(req, tw)`(`io_uring/io_uring.c:1525(io_poll_issue)`)以 `IO_URING_F_NONBLOCK|MULTISHOT|COMPLETE_DEFER` 重新执行 op——op 自己 post CQE;`IOU_COMPLETE` 表示 op 已自行收尾 → `REMOVE_POLL_USE_RES`;`IOU_REQUEUE` → `IOU_POLL_REQUEUE`;`IOU_RETRY`(`-EAGAIN`,不再就绪)→ 落到循环末尾;其他负值为错误。
5. `cqe.res = 0` 强制下一轮重新 `vfs_poll()`,然后 `atomic_cmpxchg(&req->poll_refs, v, 0)`:成功则退出循环(`io_napi_add()` 后返回 `NO_ACTION`),失败说明有人在此期间又投了一票(`io_poll_multishot_retry()`,`io_uring/poll.h:30`,被 multishot read 在"还有数据"时调用,`io_uring/rw.c:1080`),再来一轮。

### 3.4 armed poll:把 `-EAGAIN` 的 op 挂到等待队列

```text
 struct io_kiocb req   REQ_F_POLLED | REQ_F_SINGLE_POLL [, REQ_F_DOUBLE_POLL]   apoll_events = EPOLLET|EPOLLONESHOT|EPOLLIN|EPOLLRDNORM|EPOLLPRI|...
   ├─ apoll ──► struct async_poll
   │             ├─ poll (struct io_poll)                  double_poll ──► struct io_poll(kmalloc,GFP_ATOMIC)
   │             │    head ─────► wait_queue_head A         │    head ─────► wait_queue_head B
   │             │    events                                 │    events(同 A)
   │             │    retries = APOLL_MAX_RETRY             │    retries
   │             │    wait ─ wait_queue_entry               │    wait ─ wait_queue_entry
   │             │      .private = req | 0                  │      .private = req | IO_WQE_F_DOUBLE
   │             │      .func    = io_poll_wake             │      .func    = io_poll_wake
   │             │      .entry ──► 挂在 A 的链表上           │      .entry ──► 挂在 B 的链表上
   │             └─ double_poll ─────────────────────────────┘
   └─ hash_node ──► ctx->cancel_table.hbs[hash_long(user_data, hash_bits)]   (uring_lock)
   poll_refs:0 = 无人拥有(等 wake);1 = task_work / arm / 取消方持有;+CANCEL/+RETRY 标志
```

三级回退与状态:`io_queue_async()`(`io_uring/io_uring.c:1717`)在 op 返回 `-EAGAIN` 后调 `io_arm_poll_handler()`(`io_uring/poll.c:739(io_arm_poll_handler)`),`IO_APOLL_READY` → `io_req_task_queue()` 立刻重发,`IO_APOLL_ABORTED` → `io_queue_iowq()` 阻塞执行,`IO_APOLL_OK` → 留在队列;`io_wq_submit_work()`(`io_uring/io_uring.c:1575`)对 `IOSQE_ASYNC` 与 multishot 请求有对称的逻辑(`:1609`–`:1625`)。要点:

- **掩码来源**:`io_arm_poll_handler()` 只认 `def->pollin` / `pollout` / `poll_exclusive`(`io_uring/opdef.h:23`)——读 op 加 `EPOLLIN|EPOLLRDNORM|EPOLLPRI`(带 `REQ_F_CLEAR_POLLIN` 时去掉 `EPOLLIN`),写 op 加 `EPOLLOUT|EPOLLWRNORM`,`accept` 这类加 `EPOLLEXCLUSIVE`(`io_uring/opdef.c:180`);两者都没有的 op 直接 `IO_APOLL_ABORTED`。
- **`_qproc` 在 `->poll` 回调里执行**:`vfs_poll()` → `file->f_op->poll` → `poll_wait()`(`include/linux/poll.h:42`)→ `io_async_queue_proc()`,所以 `__io_queue_proc()` 里第二个条目用 `GFP_ATOMIC` 分配(推测:不能假定 `->poll` 的调用上下文可睡眠)。
- **谁拥有请求**:arm 时 `ipt->owning = issue_flags & IO_URING_F_UNLOCKED`——只有 io-wq 发起才取所有权,提交上下文靠"同一个 task 串行"省掉这次原子操作,但仍可能与 `io_poll_wake()` 竞争,所以每个要内联完成/投递的分支都先问 `io_poll_can_finish_inline()`(`io_uring/poll.c:553(io_poll_can_finish_inline)`):`pt->owning || io_poll_get_ownership(req)`。
- **io-wq 的取消竞争**:`__io_arm_poll_handler()` 末尾若 `owning` 且 `req->work.flags & IO_WQ_WORK_CANCEL`,说明取消者在请求入表前找过它、不会再回来,于是主动 `io_poll_mark_cancelled()`(`io_uring/poll.c:649-651`)。timeout 侧的对应物是 `__io_wq_cancel_seen()`(`io_uring/io_uring.h:463`)。
- **重发与上限**:就绪后 `io_poll_task_func()` → `io_req_task_submit()` → `io_issue_sqe()`;若 op 再次 `-EAGAIN`,`io_queue_async()` 再走一遍 `io_arm_poll_handler()`,`io_req_alloc_apoll()`(`io_uring/poll.c:688(io_req_alloc_apoll)`)复用 `req->apoll` 并递减 `retries`,到 0 返回 `NULL` → `IO_APOLL_ABORTED` → io-wq,这是"poll 说就绪、op 却总是 `-EAGAIN`"循环的兜底(`APOLL_MAX_RETRY` = 128,`io_uring/poll.c:686`)。`trace_io_uring_poll_arm` 只在 `io_arm_apoll()` 里触发(`io_uring/poll.c:735`),POLL_ADD 本身没有 tracepoint。

### 3.5 双等待队列、`EPOLL_URING_WAKE` 与 `wake_up_pollfree`

- **双 poll**:有的文件(典型是 pipe/socket 的读写两个队列,或某些驱动)在 `->poll` 里对不同的 `wait_queue_head` 各调一次 `poll_wait()`。`__io_queue_proc()` 用 `ipt->nr_entries` 计数:第一次直接挂并置 `REQ_F_SINGLE_POLL`;第二次 `kmalloc` 一个新 `io_poll`、`io_poll_double_prepare()`(`io_uring/poll.c:461(io_poll_double_prepare)`)在第一个队列的锁下置 `REQ_F_DOUBLE_POLL`(+ POLL_ADD 的 `REQ_F_ASYNC_DATA`);第三次 → `ipt->error = -EINVAL`;同一队列重复 add 则忽略。`poll->wait.private` 的低位区分条目(`wqe_to_req()` / `wqe_is_double()`,`io_uring/poll.c:59`、`:66`)。
- **`EPOLL_URING_WAKE`**(`include/uapi/linux/eventpoll.h:48`):io_uring 唤醒自己的 `poll_wq` 时把该位放进 key(`__io_wq_wake()`,`io_uring/io_uring.h:484`),eventfd 被敲时也带上它(`io_eventfd_do_signal()`,`io_uring/eventfd.c:47`)。如果一条 multishot POLL_ADD 监听的正是 io_uring fd 或它的 eventfd,就会形成"投 CQE → 唤醒 poll → 投 CQE"的环,所以 `io_poll_wake()` 看到该位后把 `poll->events` 与 `apoll_events` 都加上 `EPOLLONESHOT`,让这一轮成为最后一轮(`io_uring/poll.c:441-444`)。
- **队列要消失**:等待队列的生命周期可能绑在 task 上而非 file,销毁方调用 `wake_up_pollfree()`(`include/linux/wait.h:263`),它要求调用者 **RCU 延迟真正释放**队列内存。`io_poll_wake()` 收到 `POLLFREE`(`include/uapi/asm-generic/poll.h:32`)后走 `io_pollfree_wake()`:标记取消、投 task_work、立即 `list_del_init` 自己的条目并 `smp_store_release(poll->head, NULL)`——此后 `io_poll_remove_entry()`(`io_uring/poll.c:172(io_poll_remove_entry)`)看到 `head == NULL` 就不会再取队列锁。`io_poll_remove_entries()` 用 `rcu_read_lock()` 包住整个摘除过程,与 `wake_up_pollfree()` 的约定配对(注释 `io_uring/poll.c:192-206`)。

### 3.6 POLL_REMOVE:删除与更新

`io_poll_remove_prep()`(`io_uring/poll.c:923(io_poll_remove_prep)`)要求 `buf_index`/`splice_fd_in` 为 0,`len ⊆ {UPDATE_EVENTS, UPDATE_USER_DATA, MULTI}`,只带 `MULTI` 没有意义(`-EINVAL`),`off` 为新 user_data(不更新时必须为 0),更新 events 时从 `poll32_events` 解析。`io_poll_remove()`(`io_uring/poll.c:995(io_poll_remove)`)在 `uring_lock` 下:

1. `io_poll_find(ctx, true, &cd)` 按 `user_data` 只在 **POLL_ADD** 请求中找(armed poll 不能用 POLL_REMOVE 摘);找不到 → `-ENOENT`。
2. `io_poll_disarm()`(`io_uring/poll.c:832(io_poll_disarm)`):`io_poll_get_ownership()` 失败 → `-EALREADY`(请求正在被别人完成);否则摘条目、`hash_del`,此后我们拥有它。
3. 若是更新:只改 `poll->events` 的低 16 位(事件位),保留 `EPOLLET`/`ONESHOT`/`EXCLUSIVE` 行为位,再补 `io_poll_unmask()`;改 `cqe.user_data`;然后 `io_poll_add(preq, issue_flags & ~IO_URING_F_UNLOCKED)` 重新 arm(重新入表,`hash_long` 用的是新 user_data)。重 arm 返回 `IOU_ISSUE_SKIP_COMPLETE` → 继续等,POLL_REMOVE 以 0 完成;返回 `IOU_COMPLETE`(新事件已就绪)→ 用该掩码完成 poll 请求。
4. 纯删除:`io_req_set_res(preq, -ECANCELED, 0)` + `req_set_fail()`,以 `io_req_task_complete` 投 task_work 完成它;POLL_REMOVE 自身以 0 完成。

### 3.7 EPOLL_CTL / EPOLL_WAIT

| opcode | 行为 | 完成语义(`cqe.res`) |
| --- | --- | --- |
| `IORING_OP_EPOLL_CTL` | `io_epoll_ctl_prep()`(`io_uring/epoll.c:29(io_epoll_ctl_prep)`)把 `struct epoll_event` 从 `sqe->addr` 拷进命令区(仅 `op != EPOLL_CTL_DEL`);`io_epoll_ctl()` 对 epfd 与目标 fd 各做一次 `CLASS(fd, ...)`,再 `do_epoll_ctl_file(fd_file(f), op, &key, &event, force_nonblock)`(`fs/eventpoll.c:2654(do_epoll_ctl_file)`)。`force_nonblock` 使 `ep_ctl_lock()` 用 `mutex_trylock` 拿 `ep->mtx`(`fs/eventpoll.c:2566`),拿不到返回 `-EAGAIN`,io_uring 原样返回 `-EAGAIN` 走 `io_queue_async()`:该 op 没有 `pollin/pollout` → `IO_APOLL_ABORTED` → `io_queue_iowq()` 在 io-wq 里阻塞重试 | `epoll_ctl(2)` 的返回值;负值 `req_set_fail()` |
| `IORING_OP_EPOLL_WAIT` | `io_epoll_wait_prep()`(`io_uring/epoll.c:78(io_epoll_wait_prep)`):`off`/`rw_flags`/`buf_index`/`splice_fd_in` 必须为 0,`maxevents = sqe->len`、`events = sqe->addr`;`io_epoll_wait()` 调 `epoll_sendevents()`(`fs/eventpoll.c:2798(epoll_sendevents)`):`ep_check_params()` 校验后,**仅当 `ep_events_available()` 时**才 `ep_send_events()` 搬运就绪事件,否则返回 0 → io_uring 返回 `-EAGAIN` → `io_queue_async()`;opdef 里它带 `pollin = 1`(`io_uring/opdef.c:538`),于是被 armed poll 挂到 epoll 文件的等待队列(`ep_eventpoll_poll`,`fs/eventpoll.c:1351`),就绪后 `io_poll_task_func()` → `io_req_task_submit()` 重发,再次调用 `epoll_sendevents()` | 正数 = 本次写入用户数组的 `epoll_event` 个数(一次、非 multishot);负值为错误码 |

两点值得注意:`IORING_OP_EPOLL_WAIT` **从不阻塞等待事件**,它是"非阻塞收割 + poll 回退",要超时请配 `LINK_TIMEOUT`;但 `ep_send_events()` 内部会 `mutex_lock(&ep->mtx)`(`fs/eventpoll.c:2161`),这一步可能短暂睡眠,并不遵守 `IO_URING_F_NONBLOCK`。

### 3.8 TIMEOUT:计数语义与 `io_flush_timeouts()`

```text
io_timeout()  io_uring/timeout.c:686                                 (timeout_lock)
 ├─ __io_wq_cancel_seen(req) → io_req_task_queue_fail(-ECANCELED)   入表前已被 io-wq 取消
 ├─ 无 off 或 multishot(noseq)→ 挂到 timeout_list 尾部,跳过计数
 ├─ tail = cached_cq_tail - cq_timeouts                              已投递且"不是超时自己"的 CQE 数
 ├─ first 为空或 noseq 时 cq_last_tm_flush = tail;base = cq_last_tm_flush
 ├─ target_seq = tail + off;从尾部向前跳过 noseq 项,找到第一个 target_seq 不大于自己的项插在它后面
 └─ list_add + hrtimer_start(&data->timer, data->time, data->mode) → IOU_ISSUE_SKIP_COMPLETE

每次 CQ 提交后(__io_commit_cqring_flush,IO_RING_F_OFF_TIMEOUT_USED)
 └─ io_flush_timeouts()  :166   seq = cached_cq_tail - cq_timeouts(不小于 cq_last_tm_flush)
      从头部遍历,遇 noseq 或 events_got < events_needed 即停;io_kill_timeout() 把到期的移到局部链表
      cq_last_tm_flush = seq;io_flush_killed_timeouts(&list, 0):CQE res = 0(计数满足,而非 -ETIME)

定时器到期 io_timeout_fn()  :309 → list_del,cq_timeouts++,res = -ETIME(ETIME_SUCCESS 不置 fail)→ task_work io_timeout_complete()
```

所以带 `off` 的 TIMEOUT 有两种结束:**先到计数** → CQE 为 0;**先到时间** → CQE 为 `-ETIME`。`cq_timeouts` 的作用是让超时自己的 CQE 不被算作"事件"(`tail = cached_cq_tail - cq_timeouts`,`io_uring/timeout.c:714`、`:174`),同时也让正在 `io_cqring_wait()` 的应用在有超时触发时立刻返回(`io_uring/io_uring.h:169`)。`io_is_timeout_noseq()`(`io_uring/timeout.c:80(io_is_timeout_noseq)`)为真的请求(multishot 或无 `off`)总在链表尾部且不参与 flush 判断,所以链表头部永远是"最早需要处理的那个"。

### 3.9 multishot TIMEOUT 与 TIMEOUT_REMOVE

- **multishot**:`IORING_TIMEOUT_MULTISHOT` 必须是相对时间(`__io_timeout_prep()` 拒绝同时带 `ABS`);`off > 0` 表示重复 `off` 次(`repeats`),`off == 0` 表示无限。到期后 `io_timeout_complete()`(`io_uring/timeout.c:110(io_timeout_complete)`)先问 `io_timeout_finish()`(`io_uring/timeout.c:96(io_timeout_finish)`):还要继续就 `io_req_post_cqe(req, -ETIME, IORING_CQE_F_MORE)`,成功则在 `timeout_lock` 下重新挂到尾部并 `hrtimer_start()`;失败或 `tw.cancel` 则 `io_req_task_complete()` 投最后一条不带 `MORE` 的 CQE。
- **TIMEOUT_REMOVE**:不带 `IORING_TIMEOUT_UPDATE` 时是删除:`completion_lock` 下 `io_timeout_cancel()`(`io_uring/timeout.c:367(io_timeout_cancel)`)——`io_timeout_extract()`(`io_uring/timeout.c:348(io_timeout_extract)`)按 `user_data` 找、`hrtimer_try_to_cancel()`(回调正在运行则 `-EALREADY`)、出链、`cq_timeouts++`,再 `io_req_task_queue_fail(req, -ECANCELED)`;结果 0 / `-ENOENT` / `-EALREADY` 写进 CQE。带 `UPDATE` 时在 `timeout_lock` 下按 `IORING_LINK_TIMEOUT_UPDATE` 分流到 `io_linked_timeout_update()`(`io_uring/timeout.c:464`)或 `io_timeout_update()`(`io_uring/timeout.c:493(io_timeout_update)`):取消旧定时器、改 `data->time`(绝对时间先经 `timens_ktime_to_host()` 转换)、非 multishot 的变成 noseq(`off = 0`)、`hrtimer_setup()` 重设时钟与回调后 `hrtimer_start()`。

### 3.10 linked timeout:谁先完成谁取消对方

```mermaid
sequenceDiagram
    participant H as 被守护请求 head
    participant T as LINK_TIMEOUT
    participant TL as ctx->timeout_lock
    participant TW as task_work
    Note over H,T: __io_timeout_prep(T):T.head = H,H 置 REQ_F_ARM_LTIMEOUT
    Note over H,T: __io_prep_linked_timeout(H):H 置 REQ_F_LINK_TIMEOUT,两者各持 2 个引用
    H->>TL: io_queue_linked_timeout(T):H.head 非空时 hrtimer_start + 挂 ltimeout_list
    alt head 先完成(任意原因)
        H->>TL: io_disarm_next(H) → __io_disarm_linked_timeout(H, T):T.head = NULL,try_to_cancel
        TL-->>TW: 取消成功(返回值 != -1)→ io_req_queue_tw_complete(T, -ECANCELED)
        Note over T: T 的 CQE = -ECANCELED;H 按自己的结果完成
    else 定时器先到期
        T->>TL: io_link_timeout_fn():prev = H,T.head = NULL,req_ref_inc_not_zero(H),出链
        TL-->>TW: io_req_task_link_timeout():把 T 从 H 的链上摘下(timeout_lock)
        TW->>H: io_try_cancel(H.user_data):取消 H(poll / timeout / waitid / futex ...)
        Note over T: T 的 CQE = -ETIME(取消失败则为错误码);io_put_req(H) 放掉多持的引用
    end
```

关键点:

- **LINK_TIMEOUT 自己从不被 issue**:opdef 中它的 `.issue = io_no_issue`(`io_uring/opdef.c:199`),prep 时 `timeout->head = link->last` 并给被守护请求置 `REQ_F_ARM_LTIMEOUT`(`io_uring/timeout.c:666-669`)。
- **武装时机**:`__io_issue_sqe()`(`io_uring/io_uring.c:1457`)在调 `def->issue()` 之前看到 `REQ_F_ARM_LTIMEOUT` 就调 `__io_prep_linked_timeout()` 拿到 link,issue 返回后 `io_queue_linked_timeout()`(`io_uring/io_uring.c:1484`、`io_uring/timeout.c:758(io_queue_linked_timeout)`)。这样定时器一定在 op 发出之后才启动,且 `timeout->head` 为 `NULL` 时(op 已经在 io-wq 上完成)直接跳过。
- **head 先完成**:`io_req_find_next()` → `__io_req_find_next_prep()` 在 `completion_lock` 下调 `io_disarm_next()`(`io_uring/io_uring.c:1077`、`io_uring/timeout.c:259(io_disarm_next)`):`REQ_F_ARM_LTIMEOUT`(还没武装,例如 prep/issue 失败)→ 直接把它从链上摘下并以 `-ECANCELED` 完成;`REQ_F_LINK_TIMEOUT` → `timeout_lock` 下 `__io_disarm_linked_timeout()`(§4.13)。同一函数末尾处理 `REQ_F_FAIL && !HARDLINK` → `io_fail_links()`(`io_uring/timeout.c:227(io_fail_links)`):给后续链接打 `REQ_F_CQE_SKIP`(若 `REQ_F_SKIP_LINK_CQES`),把 `io_req_tw_fail_links()`(`io_uring/timeout.c:209`)挂到第一个链接上,由它在 `uring_lock` 下逐个以 `-ECANCELED`(或已带的 `REQ_F_FAIL` 结果)完成。锁序:`io_kill_timeouts()`(`io_uring/timeout.c:798`)先 `completion_lock` 再 `timeout_lock`(注释 `io_uring/timeout.c:804-807`);`io_disarm_next()` 在 `completion_lock` 内取 `timeout_lock`,`io_timeout_fn()` / `io_link_timeout_fn()` 只取 `timeout_lock`;`io_prep_async_link()` 对带 `REQ_F_LINK_TIMEOUT` 的链在 `timeout_lock` 下 `io_prep_async_work()`(`io_uring/io_uring.c:393-404`)。
- **定时器先到期**:`io_link_timeout_fn()` 在 `timeout_lock` 下把 `head` 转存到 `prev` 并清空,`req_ref_inc_not_zero(prev)` 失败说明 head 正在释放 → 放弃取消;然后投 `io_req_task_link_timeout()`(`io_uring/timeout.c:385(io_req_task_link_timeout)`):先把 T 自己从 prev 的链上摘下(注释说明 io-wq 取消路径只持 `timeout_lock` 走链),`io_try_cancel()` 取消 head,结果 `ret ?: -ETIME` 作为 T 的 CQE,最后 `io_put_req(prev)`。`prev == NULL` 时只以 `-ETIME` 完成 T。

### 3.11 eventfd:注册、信号与延迟

```text
io_uring_register(IORING_REGISTER_EVENTFD / _EVENTFD_ASYNC)     io_uring/register.c:858 / :864
 └─ io_eventfd_register(ctx, &fd, async)   io_uring/eventfd.c:120   (uring_lock)
     已注册 → -EBUSY;eventfd_ctx_fdget(fd);last_cq_tail = cached_cq_tail(completion_lock)
     IO_RING_F_HAS_EVFD;refs = 1;rcu_assign_pointer(ctx->io_ev_fd)
     注销 io_eventfd_unregister()(io_uring/eventfd.c:159):rcu_assign_pointer(NULL) + io_eventfd_put()

信号来源(两处)
 ├─ CQ 提交后:__io_commit_cqring_flush(ctx) → io_eventfd_signal(ctx, cqe_event=true, defer=false)   io_uring/io_uring.c:538
 └─ DEFER_TASKRUN 本地任务队列首次入队:io_req_local_work_add() → io_eventfd_signal(ctx, false, flags & IOU_F_TWQ_IN_WAKE)   io_uring/tw.c:207

io_eventfd_signal(ctx, cqe_event, defer)   io_uring/eventfd.c:76
 ├─ rcu_read_lock;rings->cq_flags & IORING_CQ_EVENTFD_DISABLED → 返回
 ├─ ev_fd = rcu_dereference(ctx->io_ev_fd);io_eventfd_trigger():非 async 或当前是 io-wq worker;refcount_inc_not_zero
 ├─ cqe_event:completion_lock 下 skip = (cached_cq_tail == last_cq_tail);更新 last_cq_tail
 └─ __io_eventfd_signal(ev_fd, defer)   :54
     ├─ !defer && eventfd_signal_allowed()(current->in_eventfd == 0)→ eventfd_signal_mask(cq_ev_fd, EPOLL_URING_WAKE) 直接敲
     └─ 否则 atomic_fetch_or(SIGNAL_BIT):第一个抢到的 call_rcu_hurry(io_eventfd_do_signal),其它直接返回
```

- **`cqe_event` 与 `eventfd_async`**:应用依赖"eventfd 计数变化 ⇔ 有新 CQE"(`io_uring/eventfd.c:101-109` 注释),所以 CQ 提交路径用 `last_cq_tail` 去重;DEFER_TASKRUN 路径传 `false`,因为它通知的是"有本地任务要跑",与 CQE 无关。`eventfd_async` 则只在 io-wq worker 完成的请求上触发(`io_eventfd_trigger()` = `!eventfd_async || io_wq_current_is_worker()`,`io_uring/eventfd.c:71(io_eventfd_trigger)`),内联完成不敲,这是 `IORING_REGISTER_EVENTFD_ASYNC` 的全部含义。
- **`defer`**:`eventfd_signal_mask()`(`fs/eventfd.c:56`)会 `wake_up_locked_poll()` eventfd 的等待队列,队列上可能挂着 epoll 的回调或另一条 io_uring poll;如果此时正处在某个等待队列的唤醒回调里(持有提供者的锁,例如 `io_poll_wake()` 所在的 `head->lock`),内联再敲 eventfd 可能递归回同一把锁。所以 `IOU_F_TWQ_IN_WAKE` 为真时必须经 `call_rcu_hurry()` 在干净上下文里敲;`eventfd_signal_mask()` 自身用 `current->in_eventfd` + `WARN_ON_ONCE` 防递归(`fs/eventfd.c:64`)。
- **生命周期**:`io_eventfd_put()`(`io_uring/eventfd.c:36(io_eventfd_put)`)归零后 `call_rcu(io_eventfd_free)`(`io_uring/eventfd.c:28(io_eventfd_free)`)释放 `eventfd_ctx` 引用;延迟信号路径里 rcu 回调负责 put,`__io_eventfd_signal()` 的返回值告诉调用者"要不要由你来 put"。

### 3.12 ring 时钟:`IORING_REGISTER_CLOCK` 与 `io_get_time()`

`io_register_clock()`(`io_uring/register.c:443(io_register_clock)`)只接受 `CLOCK_MONOTONIC`(`clock_offset = 0`)与 `CLOCK_BOOTTIME`(`TK_OFFS_BOOT`),`__resv` 必须全零,随后改写 `ctx->clockid` / `ctx->clock_offset`;创建时默认 `CLOCK_MONOTONIC`(`io_uring/io_uring.c:3090`)。`io_get_time()`(`io_uring/io_uring.h:632(io_get_time)`)据此选 `ktime_get()` 或 `ktime_get_with_offset(clock_offset)`(`include/linux/timekeeping.h:66(enum tk_offsets)`)。

本树中 `io_get_time()` 只有两个使用者:`io_cqring_wait()`(`io_uring/wait.c:247`)用 `start_time` 把相对超时换成绝对截止时间,并把 `ctx->clockid` 作为 hrtimer 的时钟基(`io_uring/wait.c:176`、`:133`);`io_napi_blocking_busy_loop()` 用它算忙轮询截止(`io_uring/napi.c:376`)。**它不影响 `IORING_OP_TIMEOUT` / `LINK_TIMEOUT`**——那两个用各自 `timeout_flags` 里的 `BOOTTIME` / `REALTIME` 经 `io_flags_to_clock()`(`io_uring/timeout.c:39(io_flags_to_clock)`)选时钟。`IORING_ENTER_ABS_TIMER` 的绝对时间也按 `ctx->clockid` 做 `timens_ktime_to_host()` 转换(`io_uring/wait.c:250-253`)。

## 4. 关键代码走读

### 4.1 `io_uring/poll.c:574(__io_arm_poll_handler)` —— 一次 arm 的全部决策

```c
static int __io_arm_poll_handler(struct io_kiocb *req, struct io_poll *poll,
				 struct io_poll_table *ipt, __poll_t mask,
				 unsigned issue_flags)
{
	io_init_poll_iocb(poll, mask);		/* head = NULL,events 补全,wait.func = io_poll_wake */
	req->apoll_events = poll->events;
	/* ipt:pt._key = mask,req = req,error = 0,nr_entries = 0 */
	ipt->owning = issue_flags & IO_URING_F_UNLOCKED;
	atomic_set(&req->poll_refs, (int)ipt->owning);
	/* poll->events & EPOLLEXCLUSIVE → req->flags |= REQ_F_POLL_NO_LAZY */
	mask = vfs_poll(req->file, &ipt->pt) & poll->events;
	if (unlikely(ipt->error || !ipt->nr_entries)) {
		io_poll_remove_entries(req);
		if (!io_poll_can_finish_inline(req, ipt)) {
			io_poll_mark_cancelled(req);
			return 0;
		} else if (mask && (poll->events & EPOLLET)) {
			ipt->result_mask = mask;
			return 1;
		}
		return ipt->error ?: -EINVAL;
	}
```

输入:请求、要初始化的 `io_poll`、栈上的 `ipt`、用户掩码、`issue_flags`。锁上下文:提交路径持 `uring_lock`;io-wq 路径不持,入表时由 `io_poll_add_hash()`(`io_uring/poll.c:559(io_poll_add_hash)`)自己加。`atomic_set(&req->poll_refs, owning)` 把初始所有权设成"io-wq 发起则 1,否则 0",是整个协议的起点。`vfs_poll()` 之后若文件没有挂任何等待队列(`_qproc` 报错或返回 `DEFAULT_POLLMASK`),先摘掉可能挂上的条目,再判断能否内联完成:拿不到所有权说明 wake 路径已经在完成它,只需打上取消标记;拿得到且是 `EPOLLET` 带掩码就直接返回 1。后半段依次是:"`ET+ONESHOT` 且已就绪 → 入表后摘条目、`result_mask`、返回 1(拿不到所有权则只入表)"→ 入表 → "io-wq 已被取消(`IO_WQ_WORK_CANCEL`)→ 打标记" → "`EPOLLET` 且有掩码且有所有权 → `__io_poll_execute()`" → "io-wq 发起则 `atomic_cmpxchg(&req->poll_refs, 1, 0)` 放所有权,失败说明被唤醒过,投 task_work"。
### 4.2 `io_uring/poll.c:486(__io_queue_proc)` —— 挂等待队列与双 poll

```c
static void __io_queue_proc(struct io_poll *poll, struct io_poll_table *pt,
			    struct wait_queue_head *head, struct io_poll **poll_ptr)
{
	struct io_kiocb *req = pt->req;
	unsigned long wqe_private = (unsigned long) req;
	if (unlikely(pt->nr_entries)) {		/* 文件用了第二个等待队列 */
		struct io_poll *first = poll;
		if (first->head == head)	/* 同一队列重复 add:忽略;已有两个则 -EINVAL */
			return;
		poll = kmalloc_obj(*poll, GFP_ATOMIC);	/* 失败 → pt->error = -ENOMEM */
		wqe_private |= IO_WQE_F_DOUBLE;
		io_init_poll_iocb(poll, first->events);
		if (!io_poll_double_prepare(req)) {
			kfree(poll);		/* 请求正在完成,放弃 */
			return;
		}
		*poll_ptr = poll;
	} else {
		req->flags |= REQ_F_SINGLE_POLL;	/* 还没有条目可与之竞争 */
	}
	pt->nr_entries++;
	poll->head = head;
	poll->wait.private = (void *) wqe_private;
	if (poll->events & EPOLLEXCLUSIVE)
		add_wait_queue_exclusive(head, &poll->wait);
	else
		add_wait_queue(head, &poll->wait);
}
```

调用上下文:文件 `->poll` 回调内部(经 `poll_wait()`),`ipt->nr_entries` 告诉我们这是第几个队列。第二个条目用 `GFP_ATOMIC` 分配,`io_poll_double_prepare()` 在第一个队列的锁下改 `req->flags`(第一个条目已经可能被 wake),返回假表示请求已完成(`head == NULL`)。无返回值,错误经 `pt->error` 带回 `__io_arm_poll_handler()`。

### 4.3 `io_uring/poll.c:422(io_poll_wake)` —— 等待队列回调

```c
static int io_poll_wake(struct wait_queue_entry *wait, unsigned mode, int sync,
			void *key)
{
	struct io_kiocb *req = wqe_to_req(wait);
	struct io_poll *poll = container_of(wait, struct io_poll, wait);
	__poll_t mask = key_to_poll(key);
	if (unlikely(mask & POLLFREE))
		return io_pollfree_wake(req, poll);
	/* for instances that support it check for an event match first */
	if (mask && !(mask & (poll->events & ~IO_ASYNC_POLL_COMMON)))
		return 0;
	if (io_poll_get_ownership(req)) {
		if (mask & EPOLL_URING_WAKE) {	/* 自己的 CQ 唤醒了 poll,防环 */
			poll->events |= EPOLLONESHOT;
			req->apoll_events |= EPOLLONESHOT;
		}
		if (mask && poll->events & EPOLLONESHOT) {	/* optional:单发顺手摘条目 */
			io_poll_remove_waitq(poll);
			if (wqe_is_double(wait))
				req->flags &= ~REQ_F_DOUBLE_POLL;
			else
				req->flags &= ~REQ_F_SINGLE_POLL;
		}
		__io_poll_execute(req, mask, IOU_F_TWQ_IN_WAKE);
	}
	return 1;
}
```

上下文:任意唤醒者的上下文(可能是硬中断/软中断),持有 `head->lock`,不能睡眠。`key_to_poll()`(`include/linux/wait.h:237`)把 key 转成事件位,`key == 0` 总是被接受;匹配检查排除 `EPOLLONESHOT`(行为位而非事件)与 `EPOLLPRI`(推测:读 op 的 armed poll 总带 `EPOLLPRI`,只带 `POLLPRI` 的唤醒不应被视为读就绪)。单发请求在取得所有权后立刻把自己从队列摘掉(`io_poll_remove_waitq()` 先 `list_del_init` 再 `smp_store_release(head, NULL)`,`io_uring/poll.c:153(io_poll_remove_waitq)`),task_work 不必再取队列锁。返回 1 对独占等待者意味着消耗一个唤醒名额。

### 4.4 `io_uring/poll.c:254(io_poll_check_events)` —— task_work 里的检查循环

```c
	if (unlikely(tw.cancel))
		return -ECANCELED;
	do {
		again = false;
		v = atomic_read(&req->poll_refs);
		if (unlikely(v != 1)) {
			/* 计数为 0 → WARN_ON_ONCE;CANCEL → -ECANCELED;多引用或 RETRY → cqe.res = 0 并清 RETRY */
		}
		if (!req->cqe.res) {			/* 掩码由 __io_poll_execute() 暂存 */
			__poll_t events = req->apoll_events;
			struct poll_table_struct pt = { ._key = events };
			req->cqe.res = vfs_poll(req->file, &pt) & events;
			if (unlikely(!req->cqe.res)) {
				if (!(events & EPOLLONESHOT))	/* Multishot armed need not reissue */
					continue;
				return IOU_POLL_REISSUE;
			}
		}
		if (req->apoll_events & EPOLLONESHOT)
			return IOU_POLL_DONE;
		/* multishot:POLL_ADD → io_req_post_cqe(mask, IORING_CQE_F_MORE),失败 → REMOVE_POLL_USE_RES;
		 * APOLL_MULTISHOT → io_poll_issue():IOU_COMPLETE → REMOVE_POLL_USE_RES,IOU_REQUEUE → IOU_POLL_REQUEUE */
		req->cqe.res = 0;	/* force the next iteration to vfs_poll() */
		v &= IO_POLL_REF_MASK;
	} while (again || atomic_cmpxchg(&req->poll_refs, v, 0) != v);
	io_napi_add(req);
	return IOU_POLL_NO_ACTION;
```

输入:请求 + task_work 令牌 `tw`(持 `uring_lock`;`tw.cancel` 表示带取消投递)。五类返回值见注释 `io_uring/poll.c:244-253`:`-ECANCELED`、`IOU_POLL_NO_ACTION`(伪唤醒或已服务 multishot CQE,继续 armed)、`IOU_POLL_DONE`(单发完成,掩码在 `cqe.res`)、`IOU_POLL_REMOVE_POLL_USE_RES`(multishot 终止,结果已在 `cqe`)、`IOU_POLL_REISSUE` / `IOU_POLL_REQUEUE`。这里的 `vfs_poll()` 带的 `pt._qproc == NULL`,只查询不注册;返回 0 对单发 armed poll 意味着"唤醒时的事件已被别人拿走",需要重发 op;对 multishot 只需 `continue` 到循环末尾释放所有权。调用者 `io_poll_task_func()` 的分流见 §3.2。

### 4.5 `io_uring/poll.c:713(io_arm_apoll)` —— armed poll 的入口

```c
int io_arm_apoll(struct io_kiocb *req, unsigned issue_flags, __poll_t mask)
{
	struct async_poll *apoll;
	struct io_poll_table ipt;
	int ret;

	mask |= EPOLLET;
	if (!io_file_can_poll(req))
		return IO_APOLL_ABORTED;
	if (!(req->flags & REQ_F_APOLL_MULTISHOT))
		mask |= EPOLLONESHOT;

	apoll = io_req_alloc_apoll(req, issue_flags);
	if (!apoll)
		return IO_APOLL_ABORTED;
	req->flags &= ~(REQ_F_SINGLE_POLL | REQ_F_DOUBLE_POLL);
	req->flags |= REQ_F_POLLED;
	ipt.pt._qproc = io_async_queue_proc;

	ret = __io_arm_poll_handler(req, &apoll->poll, &ipt, mask, issue_flags);
	if (ret)
		return ret > 0 ? IO_APOLL_READY : IO_APOLL_ABORTED;
	trace_io_uring_poll_arm(req, mask, apoll->poll.events);
	return IO_APOLL_OK;
}
```

`io_arm_apoll()` 也被 `uring_cmd` 与网络 multishot 的 prep 直接调用以传入自定义掩码(10/11 篇)。每次进入都清 `SINGLE/DOUBLE_POLL`("上一轮的第二个条目不能被当作第三个队列"),`io_req_alloc_apoll()`(`io_uring/poll.c:688`)在 `REQ_F_POLLED` 已置位时复用 `req->apoll` 并 `kfree(double_poll)`,否则从 `ctx->apoll_cache`(提交上下文)或 `kmalloc_obj(GFP_ATOMIC)`(io-wq)分配,`retries` 每次递减,归零返回 `NULL`。`io_queue_async()` 对 `IO_APOLL_READY` 用 `io_req_task_queue()`(`io_uring/io_uring.c:1132`)排一次重发而不是直接完成,是为了保持"结果由 task_work 投递"的统一路径。

### 4.6 `io_uring/poll.c:995(io_poll_remove)` —— 删除与更新

```c
int io_poll_remove(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_poll_update *poll_update = io_kiocb_to_cmd(req, struct io_poll_update);
	struct io_ring_ctx *ctx = req->ctx;
	struct io_cancel_data cd = { .ctx = ctx, .data = poll_update->old_user_data, };
	struct io_kiocb *preq;
	int ret2, ret = 0;
	io_ring_submit_lock(ctx, issue_flags);
	preq = io_poll_find(ctx, true, &cd);	/* 只找 IORING_OP_POLL_ADD */
	ret2 = io_poll_disarm(preq);
	if (ret2) {				/* -ENOENT / -EALREADY */
		ret = ret2;
		goto out;
	}
	/* 更新:只改 poll->events 低 16 位并补 io_poll_unmask();改 preq->cqe.user_data;
	 * io_poll_add(preq, issue_flags & ~IO_URING_F_UNLOCKED) 重新 arm:SKIP_COMPLETE → goto out;COMPLETE → goto complete */
	io_req_set_res(preq, -ECANCELED, 0);
complete:
	/* preq->cqe.res < 0 → req_set_fail;func = io_req_task_complete;io_req_task_work_add(preq) */
out:
	io_ring_submit_unlock(ctx, issue_flags);
	if (ret < 0) {
		req_set_fail(req);
		return ret;
	}
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
}
```

整个过程持 `uring_lock`(`io_ring_submit_lock()` 在 `IO_URING_F_UNLOCKED` 时自己加锁,`io_uring/io_uring.h:441`),因此 `io_poll_find()`(`io_uring/poll.c:793(io_poll_find)`)的哈希遍历与 `hash_del` 都是安全的。`io_poll_disarm()` 的 `-ENOENT`/`-EALREADY` 原样成为 POLL_REMOVE 的 CQE 结果;更新时以 `issue_flags & ~IO_URING_F_UNLOCKED` 重 arm 是因为此时已经持锁。被操作的 poll 请求通过它自己的 task_work 完成(`io_req_task_complete`),不在 POLL_REMOVE 的上下文里直接投 CQE;源码在 `io_poll_disarm()` 之后还有一处 `WARN_ON_ONCE(preq->opcode != IORING_OP_POLL_ADD)` 兜底(`io_uring/poll.c:1010`)。

### 4.7 `io_uring/poll.c:876(__io_poll_cancel)` / `io_uring/poll.c:832(io_poll_disarm)` —— 取消的匹配规则

```c
static int __io_poll_cancel(struct io_ring_ctx *ctx, struct io_cancel_data *cd)
{
	struct io_kiocb *req;

	if (cd->flags & (IORING_ASYNC_CANCEL_ALL | IORING_ASYNC_CANCEL_ANY))
		return io_poll_cancel_all(ctx, cd);
	if (cd->flags & (IORING_ASYNC_CANCEL_FD | IORING_ASYNC_CANCEL_OP))
		req = io_poll_file_find(ctx, cd);
	else
		req = io_poll_find(ctx, false, cd);

	if (req) {
		io_poll_cancel_req(req);
		return 0;
	}
	return -ENOENT;
}
static int io_poll_disarm(struct io_kiocb *req)
{
	if (!req)
		return -ENOENT;
	if (!io_poll_get_ownership(req))
		return -EALREADY;
	io_poll_remove_entries(req);
	hash_del(&req->hash_node);
	return 0;
}
```

`io_poll_cancel()`(`io_uring/poll.c:895`)在 `uring_lock` 下调用它。`ALL`/`ANY` → `io_poll_cancel_all()`(`io_uring/poll.c:848`)一次扫完所有匹配项(只按 `user_data` 时只扫一个桶),返回个数;`FD`/`OP` → `io_poll_file_find()`(`io_uring/poll.c:814`)用 `io_cancel_req_match()`(`io_uring/cancel.c:39`)扫全部桶;否则按 `user_data` 定位一个桶,`poll_only = false` 所以 armed poll 也能被取消,`CANCEL_ALL` 时用 `io_cancel_match_sequence()`(`io_uring/cancel.h:41`)跳过本序列已匹配过的请求。被取消的请求留在哈希表里直到其 task_work 运行(所以 `cancel_all` 要一次遍历,注释 `io_uring/poll.c:843-847`)。`io_poll_disarm()` 与取消的区别:它要**拿到所有权并把请求交还给调用者**(给 POLL_REMOVE 用),拿不到就 `-EALREADY`。

### 4.8 `io_uring/epoll.c:51(io_epoll_ctl)` / `io_uring/epoll.c:90(io_epoll_wait)` —— epoll 的两个 opcode

```c
int io_epoll_ctl(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_epoll *ie = io_kiocb_to_cmd(req, struct io_epoll);
	bool force_nonblock = issue_flags & IO_URING_F_NONBLOCK;
	struct epoll_key key;
	int ret;

	CLASS(fd, f)(ie->epfd);		/* 作用域结束自动 fdput;fd_empty → -EBADF */
	CLASS(fd, tf)(ie->fd);
	key.file = fd_file(tf);
	key.fd = ie->fd;
	ret = do_epoll_ctl_file(fd_file(f), ie->op, &key, &ie->event, force_nonblock);
	if (force_nonblock && ret == -EAGAIN)
		return -EAGAIN;
	/* ret < 0 → req_set_fail(req);io_req_set_res(req, ret, 0);IOU_COMPLETE */
	return IOU_COMPLETE;
}

int io_epoll_wait(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_epoll_wait *iew = io_kiocb_to_cmd(req, struct io_epoll_wait);
	int ret;
	ret = epoll_sendevents(req->file, iew->events, iew->maxevents);
	if (ret == 0)			/* 没有就绪事件 → 走 poll 回退 */
		return -EAGAIN;
	/* ret < 0 → req_set_fail(req) */
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
}
```

`io_epoll_ctl()` 用 `CLASS(fd, ...)` 的清理属性在作用域结束时自动 `fdput()`;`-EAGAIN` 只在 `IO_URING_F_NONBLOCK` 下向上透传,io-wq 里重试时 `force_nonblock` 为假,`mutex_lock` 可以睡。`io_epoll_wait()` 的 `req->file` 来自 opdef 的 `needs_file`(`sqe->fd` 即 epfd),`epoll_sendevents()` 返回 0 表示"此刻没有就绪事件",io_uring 把它翻译成 `-EAGAIN` 进入 §3.4 的 poll 回退,而不是完成一个 0 结果。

### 4.9 `io_uring/timeout.c:604(__io_timeout_prep)` —— 参数、时钟与链接约束

```c
static int __io_timeout_prep(struct io_kiocb *req,
			     const struct io_uring_sqe *sqe,
			     bool is_timeout_link)
{
	struct io_timeout *timeout = io_kiocb_to_cmd(req, struct io_timeout);
	struct io_timeout_data *data;
	unsigned flags;
	u32 off = READ_ONCE(sqe->off);
	int ret;
	if (sqe->addr3 || sqe->__pad2[0])
		return -EINVAL;
	if (sqe->buf_index || sqe->len != 1 || sqe->splice_fd_in)
		return -EINVAL;
	if (off && is_timeout_link)
		return -EINVAL;
	flags = READ_ONCE(sqe->timeout_flags);
	/* flags ⊆ ABS|CLOCK_MASK|ETIME_SUCCESS|MULTISHOT|IMMEDIATE_ARG;CLOCK_MASK 至多一位;MULTISHOT 与 ABS 互斥 */
	INIT_LIST_HEAD(&timeout->list);
	timeout->off = off;
	if (unlikely(off && !(req->ctx->int_flags & IO_RING_F_OFF_TIMEOUT_USED)))
		req->ctx->int_flags |= IO_RING_F_OFF_TIMEOUT_USED;
	timeout->repeats = 0;
	if ((flags & IORING_TIMEOUT_MULTISHOT) && off > 0)
		timeout->repeats = off;
	/* data = io_uring_alloc_async_data(NULL, req);io_parse_user_time(&data->time, sqe->addr, flags);
	 * data->mode = io_translate_timeout_mode(flags);链接时 timeout->head = link->last、
	 * link->last->flags |= REQ_F_ARM_LTIMEOUT、hrtimer_setup(io_link_timeout_fn),否则 hrtimer_setup(io_timeout_fn) */
```

`io_timeout_prep()` / `io_link_timeout_prep()`(`io_uring/timeout.c:676`、`:681`)只是 `is_timeout_link` 的两个包装。`io_parse_user_time()`(`io_uring/timeout.c:55(io_parse_user_time)`)按 `IORING_TIMEOUT_IMMEDIATE_ARG` 决定 `sqe->addr` 是纳秒数还是 `__kernel_timespec` 指针,负值 `-EINVAL`,`ABS` 时经 `timens_ktime_to_host()`(`kernel/time/namespace.c:25`)把时间命名空间的绝对时间换成宿主时钟;时钟由 `io_flags_to_clock()` 从 `IORING_TIMEOUT_BOOTTIME`/`REALTIME` 位选出,`WARN_ON_ONCE` 兜底不合法组合。链接分支要求 `link->head` 存在且 `link->last` 不是另一条 LINK_TIMEOUT,回调换成 `io_link_timeout_fn`。

### 4.10 `io_uring/timeout.c:686(io_timeout)` —— 插入排序并启动定时器

```c
int io_timeout(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_timeout *timeout = io_kiocb_to_cmd(req, struct io_timeout);
	struct io_ring_ctx *ctx = req->ctx;
	struct io_timeout_data *data = req->async_data;
	struct list_head *entry;
	u32 tail, base, off = timeout->off;

	raw_spin_lock_irq(&ctx->timeout_lock);
	/* the list is searched under ->timeout_lock, see io_wq_cancel_seen() */
	if (__io_wq_cancel_seen(req, issue_flags)) {
		raw_spin_unlock_irq(&ctx->timeout_lock);
		io_req_task_queue_fail(req, -ECANCELED);
		return IOU_ISSUE_SKIP_COMPLETE;
	}
	if (io_is_timeout_noseq(req)) {
		entry = ctx->timeout_list.prev;
		goto add;
	}
	tail = data_race(ctx->cached_cq_tail) - atomic_read(&ctx->cq_timeouts);
	/* first 为空或 noseq → cq_last_tm_flush = tail;base = cq_last_tm_flush;tail = max(tail, base);target_seq = tail + off;
	 * list_for_each_prev 从尾部向前,跳过 noseq,第一个满足 target_seq - base >= nextt->target_seq - base 的项之后 break */
add:
	list_add(&timeout->list, entry);
	hrtimer_start(&data->timer, data->time, data->mode);
	raw_spin_unlock_irq(&ctx->timeout_lock);
	return IOU_ISSUE_SKIP_COMPLETE;
}
```

整段在 `timeout_lock`(关中断)下完成,因为 `io_flush_timeouts()` 与两个定时器回调都在这把锁下走链表。`__io_wq_cancel_seen()` 必须在持锁时判断(注释 `io_uring/io_uring.h:455-462`:取消者若先于入表搜索,看到的 `IO_WQ_WORK_CANCEL` 标志此时必然可见)。计数模式下 `target_seq = tail + off`,用减去 `base` 后的差值比较而不是直接比较,使序号回绕时仍然正确(代码与注释 `io_uring/timeout.c:734-748`)。返回 `IOU_ISSUE_SKIP_COMPLETE`:完成由定时器或 flush 路径负责。

### 4.11 `io_uring/timeout.c:166(io_flush_timeouts)` —— 计数到期

```c
__cold void io_flush_timeouts(struct io_ring_ctx *ctx)
{
	struct io_timeout *timeout, *tmp;
	LIST_HEAD(list);
	u32 seq;

	raw_spin_lock_irq(&ctx->timeout_lock);
	seq = READ_ONCE(ctx->cached_cq_tail) - atomic_read(&ctx->cq_timeouts);
	/* 刚触发的 timeout 先加 cq_timeouts 再投 CQE,seq 可能落后于上次 flush,此时取 cq_last_tm_flush */
	if ((s32)(seq - ctx->cq_last_tm_flush) < 0)
		seq = ctx->cq_last_tm_flush;

	list_for_each_entry_safe(timeout, tmp, &ctx->timeout_list, list) {
		struct io_kiocb *req = cmd_to_io_kiocb(timeout);
		u32 events_needed, events_got;

		if (io_is_timeout_noseq(req))
			break;
		events_needed = timeout->target_seq - ctx->cq_last_tm_flush;
		events_got = seq - ctx->cq_last_tm_flush;
		if (events_got < events_needed)
			break;

		io_kill_timeout(req, &list);
	}
	ctx->cq_last_tm_flush = seq;
	raw_spin_unlock_irq(&ctx->timeout_lock);
	io_flush_killed_timeouts(&list, 0);
}
```

`io_flush_timeouts()` 由 `__io_commit_cqring_flush()` 在 CQ 提交后调用(`io_uring/io_uring.c:536`),此时 `cached_cq_tail` 已更新。比较时两边都减去 `cq_last_tm_flush`,所以序号回绕不影响大小关系(注释 `io_uring/timeout.c:190-196`)。`io_kill_timeout()`(`io_uring/timeout.c:152(io_kill_timeout)`)用 `hrtimer_try_to_cancel()`(`kernel/time/hrtimer.c:1645`)判断:返回 `-1` 表示回调正在运行——由定时器那一侧以 `-ETIME` 完成请求,这里不能动它;否则 `cq_timeouts++` 并移到局部链表。出锁后 `io_flush_killed_timeouts()`(`io_uring/timeout.c:132`)以 `io_req_queue_tw_complete(req, 0)` 完成——**结果 0 表示"等待的 CQE 个数已满足"**。`io_kill_timeouts()`(退出时批量取消,`:798`)复用同一函数但传 `-ECANCELED`。

### 4.12 `io_uring/timeout.c:110(io_timeout_complete)` / `io_uring/timeout.c:309(io_timeout_fn)` —— 到期与 multishot 重 arm

```c
static void io_timeout_complete(struct io_tw_req tw_req, io_tw_token_t tw)
{
	struct io_kiocb *req = tw_req.req;
	struct io_timeout *timeout = io_kiocb_to_cmd(req, struct io_timeout);
	struct io_timeout_data *data = req->async_data;
	struct io_ring_ctx *ctx = req->ctx;

	if (!io_timeout_finish(timeout, data)) {
		if (!tw.cancel &&
		    io_req_post_cqe(req, -ETIME, IORING_CQE_F_MORE)) {
			/* re-arm timer */
			raw_spin_lock_irq(&ctx->timeout_lock);
			list_add(&timeout->list, ctx->timeout_list.prev);
			hrtimer_start(&data->timer, data->time, data->mode);
			raw_spin_unlock_irq(&ctx->timeout_lock);
			return;
		}
	}

	io_req_task_complete(tw_req, tw);
}
```

定时器回调 `io_timeout_fn()` 在硬中断上下文运行,只做"出链、`cq_timeouts++`、写 `-ETIME`(`IORING_TIMEOUT_ETIME_SUCCESS` 时不置 `REQ_F_FAIL`)、把 `io_task_work.func` 设为 `io_timeout_complete` 并投 task_work",返回 `HRTIMER_NORESTART`。`io_timeout_complete()` 对非 multishot 直接 `io_req_task_complete()`;对 multishot 先问 `io_timeout_finish()`(`io_uring/timeout.c:96`):`off == 0` 或 `repeats` 还没减到 0 就继续,`!tw.cancel` 且 `io_req_post_cqe()` 成功时在 `timeout_lock` 下重新挂到 `timeout_list` 尾部并 `hrtimer_start()`(`REL` 模式从"现在"重新计时);否则以当前结果做最终 CQE。

### 4.13 `io_uring/timeout.c:426(io_link_timeout_fn)` / `io_uring/timeout.c:287(__io_disarm_linked_timeout)` —— linked timeout 的两边

```c
static enum hrtimer_restart io_link_timeout_fn(struct hrtimer *timer)
{
	struct io_timeout_data *data = container_of(timer, struct io_timeout_data, timer);
	struct io_kiocb *prev, *req = data->req;
	struct io_timeout *timeout = io_kiocb_to_cmd(req, struct io_timeout);
	struct io_ring_ctx *ctx = req->ctx;
	unsigned long flags;

	raw_spin_lock_irqsave(&ctx->timeout_lock, flags);
	prev = timeout->head;
	timeout->head = NULL;		/* 我认领了 head */
	if (prev) {
		if (!req_ref_inc_not_zero(prev)) {	/* head 正在释放 */
			io_remove_next_linked(prev);
			prev = NULL;
		}
	}
	list_del(&timeout->list);
	timeout->prev = prev;
	raw_spin_unlock_irqrestore(&ctx->timeout_lock, flags);

	req->io_task_work.func = io_req_task_link_timeout;
	io_req_task_work_add(req);
	return HRTIMER_NORESTART;
}
```

定时器侧用 `timeout->head` 做"认领"标记:在锁内把 `head` 转存到 `prev` 并清空,`req_ref_inc_not_zero(prev)` 失败说明对方正在释放(此时 `io_remove_next_linked(prev)` 把 T 自己从 prev 的链上摘下,`prev = NULL`);不写结果、不动 `cq_timeouts`(linked timeout 不参与 CQE 计数)。完成侧 `__io_disarm_linked_timeout()`(`io_uring/timeout.c:287(__io_disarm_linked_timeout)`)由 `io_disarm_next()` 在 `completion_lock` 内持 `timeout_lock` 调用:`io_remove_next_linked(req)` 后看到 `timeout->head == NULL` 就返回 `NULL`(定时器已认领,由它完成 T),否则清空 `head` 并 `hrtimer_try_to_cancel(&io->timer)`:返回值 `!= -1` 则 `list_del` 并把 T 交给调用者以 `-ECANCELED` 完成,`-1`(回调正在运行)同样返回 `NULL`。随后 `io_req_task_link_timeout()`(`io_uring/timeout.c:385`)在 task_work 里:持 `timeout_lock` 把 T 从 prev 的链上摘下,`!tw.cancel` 时 `io_try_cancel(req->tctx, &cd, 0)` 以 `prev->cqe.user_data` 取消对方(futex/waitid 返回正数也视为成功),`io_req_set_res(req, ret ?: -ETIME, 0)` 后完成自己并 `io_put_req(prev)` 放掉 `__io_prep_linked_timeout()` 多持的引用。

### 4.14 `io_uring/timeout.c:575(io_timeout_remove)` / `io_uring/timeout.c:493(io_timeout_update)` —— 删除或改期

```c
int io_timeout_remove(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_timeout_rem *tr = io_kiocb_to_cmd(req, struct io_timeout_rem);
	struct io_ring_ctx *ctx = req->ctx;
	int ret;
	if (!(tr->flags & IORING_TIMEOUT_UPDATE)) {
		struct io_cancel_data cd = { .ctx = ctx, .data = tr->addr, };
		spin_lock(&ctx->completion_lock);
		ret = io_timeout_cancel(ctx, &cd);
		spin_unlock(&ctx->completion_lock);
	} else {
		enum hrtimer_mode mode = io_translate_timeout_mode(tr->flags);

		raw_spin_lock_irq(&ctx->timeout_lock);
		if (tr->ltimeout)
			ret = io_linked_timeout_update(ctx, tr->addr, tr->time, mode);
		else
			ret = io_timeout_update(ctx, tr->addr, tr->time, mode);
		raw_spin_unlock_irq(&ctx->timeout_lock);
	}

	if (ret < 0)
		req_set_fail(req);
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
}
```

删除走 `completion_lock` 是因为 `io_timeout_cancel()` 是 `io_try_cancel()` 链上的一环、要求与 `completion_lock` 同序;更新只碰 `timeout_lock`。`io_timeout_update()`(`io_uring/timeout.c:493`)先 `io_timeout_find()`(`io_uring/timeout.c:333`),multishot 带绝对时间直接 `-EINVAL`;`io_timeout_extract()` 返回 `-EALREADY` 表示定时器回调正在运行;非 multishot 改为 noseq(`timeout->off = 0`),写 `data->time` 后 `list_add_tail` 到尾部并 `hrtimer_setup()` + `hrtimer_start()`。`io_linked_timeout_update()`(`:464`)遍历 `ltimeout_list`,不改变 `off`,回调固定 `io_link_timeout_fn`。prep 侧 `io_timeout_remove_prep()`(`io_uring/timeout.c:526`)对新时间的解析故意去掉 `ABS` 位,因为"时钟属于被更新的那条 timeout",绝对时间到找到目标后再转换(注释 `io_uring/timeout.c:550-553`)。

### 4.15 `io_uring/eventfd.c:76(io_eventfd_signal)` / `io_uring/eventfd.c:54(__io_eventfd_signal)` —— 去重与延迟

```c
void io_eventfd_signal(struct io_ring_ctx *ctx, bool cqe_event, bool defer)
{
	bool skip = false;
	guard(rcu)();
	rings = rcu_dereference(ctx->rings_rcu);
	if (!rings)
		return;
	if (READ_ONCE(rings->cq_flags) & IORING_CQ_EVENTFD_DISABLED)
		return;
	ev_fd = rcu_dereference(ctx->io_ev_fd);
	if (!ev_fd)
		return;
	if (!io_eventfd_trigger(ev_fd) || !refcount_inc_not_zero(&ev_fd->refs))
		return;
	if (cqe_event) {		/* 只有新 CQE 才计数 */
		spin_lock(&ctx->completion_lock);
		skip = ctx->cached_cq_tail == ev_fd->last_cq_tail;
		ev_fd->last_cq_tail = ctx->cached_cq_tail;
		spin_unlock(&ctx->completion_lock);
	}
	if (skip || __io_eventfd_signal(ev_fd, defer))
		io_eventfd_put(ev_fd);
}
```

`io_eventfd_signal()` 的两把"读锁":RCU 读侧保护 `ctx->io_ev_fd` 与 `rings_rcu`(注销后 `call_rcu` 释放,§2.4),`refcount_inc_not_zero` 让并发注销安全。`__io_eventfd_signal()`(`io_uring/eventfd.c:54(__io_eventfd_signal)`)的返回值语义是"调用者是否需要 put":`!defer && eventfd_signal_allowed()` 时直接 `eventfd_signal_mask(cq_ev_fd, EPOLL_URING_WAKE)` 并返回真;否则 `atomic_fetch_or(BIT(IO_EVENTFD_OP_SIGNAL_BIT), &ev_fd->ops)`,只有第一个抢到位的调用者 `call_rcu_hurry(&ev_fd->rcu, io_eventfd_do_signal)` 并返回假——由 `io_eventfd_do_signal()`(`io_uring/eventfd.c:42`)在 rcu 回调里清位、敲 eventfd 并 put;位已被占说明已有排队,直接返回真。`eventfd_signal_allowed()`(`include/linux/eventfd.h:43`)即 `!current->in_eventfd`。

### 4.16 `io_uring/register.c:443(io_register_clock)` / `io_uring/io_uring.h:632(io_get_time)` —— ring 时钟

```c
static int io_register_clock(struct io_ring_ctx *ctx,
			     struct io_uring_clock_register __user *arg)
{
	struct io_uring_clock_register reg;
	if (copy_from_user(&reg, arg, sizeof(reg)))
		return -EFAULT;
	if (memchr_inv(&reg.__resv, 0, sizeof(reg.__resv)))
		return -EINVAL;

	switch (reg.clockid) {
	case CLOCK_MONOTONIC:
		ctx->clock_offset = 0;
		break;
	case CLOCK_BOOTTIME:
		ctx->clock_offset = TK_OFFS_BOOT;
		break;
	default:
		return -EINVAL;
	}

	ctx->clockid = reg.clockid;
	return 0;
}
```

`IORING_REGISTER_CLOCK` 在 `__io_uring_register()` 的 switch 里只要求 `arg` 非空、`nr_args == 0`(`io_uring/register.c:983`),没有"ring 必须静止"的前置条件,持 `uring_lock` 即可随时切换。`io_get_time()`:`ctx->clockid == CLOCK_MONOTONIC` 时 `ktime_get()`,否则 `ktime_get_with_offset(ctx->clock_offset)`——所以 `BOOTTIME` 的"含挂起时间"语义来自 timekeeping 的偏移量。用途见 §3.12。

## 5. 配置与开关

| 选项 / 开关 | 影响 | 位置 |
| --- | --- | --- |
| `CONFIG_IO_URING` | `poll.o`、`timeout.o`、`eventfd.o` 随 `io_uring.o` 一起编译,没有单独开关 | `init/Kconfig:1965`、`io_uring/Makefile:9` |
| `CONFIG_EPOLL` | 决定 `epoll.o` 是否编译;关闭时 `opdef.c` 的 `IORING_OP_EPOLL_CTL`/`EPOLL_WAIT` 退化为 `io_eopnotsupp_prep`(提交得 `-EOPNOTSUPP`),`io_uring/epoll.h` 不导出符号 | `io_uring/Makefile:22`、`io_uring/opdef.c:318`、`:539`、`io_uring/epoll.h:3` |
| `CONFIG_EVENTFD` | 关闭时 `eventfd_ctx_fdget()` 返回 `-ENOSYS`、`eventfd_signal_mask()` 为空函数,`IORING_REGISTER_EVENTFD` 注册失败 | `init/Kconfig:1937`、`include/linux/eventfd.h:43`–`:80` |
| `CONFIG_PROC_FS` | `fdinfo.o` 仅在开启时编译 | `io_uring/Makefile:25` |
| `kernel.io_uring_disabled` | 2 全禁;1 仅 `CAP_SYS_ADMIN` 或 `io_uring_group` 成员;本篇没有额外的 LSM 钩子 | `io_uring/io_uring.c:130`、`Documentation/admin-guide/sysctl/kernel.rst:496` |

tracepoint(`include/trace/events/io_uring.h`;本树 `timeout.c` 没有专用的 timeout tracepoint,`eventfd.c` 没有任何 `trace_*` 调用):

| tracepoint | 用途 | 触发点 |
| --- | --- | --- |
| `io_uring_poll_arm` | 记录 armed poll 的 `user_data`、opcode、请求掩码与最终事件集 | `io_uring/poll.c:735`(仅 `io_arm_apoll()`,POLL_ADD 不触发) |
| `io_uring_task_add` | 每次为 poll 请求投 task_work 时的掩码(含 `io_poll_wake()` 的唤醒掩码) | `io_uring/poll.c:230` |
| `io_uring_fail_link` | 链接请求被批量失败时的父子关系 | `io_uring/timeout.c:241` |
| `io_uring_register` | `opcode` 4/5/7(eventfd)与 29(clock),`ret` 可见 | `io_uring/register.c:1127` |

fdinfo(`/proc/<pid>/fdinfo/<fd>`,归 17 篇):本树的 `io_uring/fdinfo.c` **不再输出** `Timeouts:` 字段(旧版有,推测),`SqThread`/`SqThreadCpu`/`SqTotalTime`/`SqWorkTime` 来自 `sqd`(见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) §5)。

## 6. 与其他模块的交互

### 6.1 上下游调用关系

| 方向 | 模块 | 交互 |
| --- | --- | --- |
| 上游 | 提交引擎 | `io_init_req()` 调 prep、`io_issue_sqe()` 调 issue(`io_uring/io_uring.c:1490`);`io_queue_async()` 用 `IO_APOLL_*` 三态决定"重发 / io-wq / 留在队列"(`:1717`);`__io_issue_sqe()` 在 issue 前后武装 linked timeout(`:1457`);见 [03-io-uring-request.md](./03-io-uring-request.md)、[04-io-uring-opdef.md](./04-io-uring-opdef.md) |
| 上游 | `io_uring_register()` | `IORING_REGISTER_EVENTFD`/`_EVENTFD_ASYNC`/`IORING_UNREGISTER_EVENTFD`(`io_uring/register.c:858`–`:873`)、`IORING_REGISTER_CLOCK`(`:983`);总览见 [17-io-uring-misc.md](./17-io-uring-misc.md) |
| 上游 | io-wq | `io_wq_submit_work()` 对 `IOSQE_ASYNC` 与 multishot 请求先试 `io_arm_poll_handler()`(`io_uring/io_uring.c:1609`–`:1631`);`IO_URING_F_UNLOCKED` 决定 arm 时是否取所有权;`IO_WQ_WORK_CANCEL` 与 `__io_wq_cancel_seen()`;见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) |
| 下游 | task_work / CQ 提交 | `__io_req_task_work_add()`(`io_uring/tw.h:40`)按 `DEFER_TASKRUN` 分流到本地队列或 `task_work_add()`,`IOU_F_TWQ_LAZY_WAKE` 与 `cq_wait_nr` 配合(见 [15-io-uring-task-work.md](./15-io-uring-task-work.md));CQ 提交后 `io_cq_unlock_post()` → `io_commit_cqring_flush()` → `io_flush_timeouts()` / `io_eventfd_signal()` / `io_poll_wq_wake()`(`io_uring/io_uring.c:553`–`:572`,见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)) |
| 下游 | VFS poll / 等待队列 | `vfs_poll()`、`poll_wait()`、`add_wait_queue*()`、`wake_up_pollfree()`(`include/linux/poll.h:78`、`:42`,`include/linux/wait.h:263`);见 [../sync/49-wait-queue.md](../sync/49-wait-queue.md)、[../net/04-net-socket.md](../net/04-net-socket.md)(`->poll`) |
| 下游 | hrtimer / timekeeping | `hrtimer_setup/start/try_to_cancel`;`ktime_get_with_offset()`;`timens_ktime_to_host()`(`kernel/time/namespace.c:25`);见 [../interrupt/07-irq.md](../interrupt/07-irq.md) |
| 下游 | eventpoll / eventfd | `do_epoll_ctl_file()`、`epoll_sendevents()`、`ep_eventpoll_poll()`(io_uring fd 自身可被 epoll 监听,`ctx->poll_wq`,见 [../fs/03-fs-eventpoll.md](../fs/03-fs-eventpoll.md));`eventfd_ctx_fdget/put`、`eventfd_signal_mask()`(`fs/eventfd.c:56`、`:348`),`current->in_eventfd` 防递归 |
| 平行 | 取消框架 | `io_try_cancel()` 依次问 poll → waitid → futex → timeout(`io_uring/cancel.c:114`);退出时 `io_poll_remove_all()` + `io_kill_timeouts()`(`:583`、`:587`);linked timeout 通过 `io_try_cancel()` 取消被守护请求;见 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) |
| 平行 | NAPI | `io_napi_add()` 在 arm 与重 arm 两处被调用(`io_uring/poll.c:658`、`:356`);`io_get_time()` 也服务于忙轮询截止;见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) |
| 平行 | multishot op | `REQ_F_APOLL_MULTISHOT`、`io_poll_issue()`、`IOU_REQUEUE`/`IOU_RETRY`/`io_poll_multishot_retry()` 的使用方在 rw / net / uring_cmd / zcrx;见 [09-io-uring-rw.md](./09-io-uring-rw.md)、[11-io-uring-net.md](./11-io-uring-net.md)、[10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md)、[12-io-uring-zcrx.md](./12-io-uring-zcrx.md) |

### 6.2 与旧版本的差异

以下每条先说本树可核实的现状;"旧版如何"来自常见的 5.15/6.x 资料,未在本树核对,标为「推测」。

1. **`poll_refs` 的所有权协议**:本树 `__io_arm_poll_handler()` 只在 `IO_URING_F_UNLOCKED` 时把 `poll_refs` 初始化为 1,提交上下文初始化为 0 并靠 `io_poll_can_finish_inline()` 补救(`io_uring/poll.c:588-599` 注释明确"作为优化跳过取所有权")。推测:6.x 早期版本无条件置 1。
2. **`EPOLL_URING_WAKE` 防环**:本树 `__io_wq_wake()` 与 `io_eventfd_do_signal()` 都把 `EPOLL_URING_WAKE` 放进唤醒 key,`io_poll_wake()` 据此把 multishot 强制降为单发(`io_uring/poll.c:441-444`)。推测:5.15 没有 `EPOLL_URING_WAKE`(`include/uapi/linux/eventpoll.h:48`)。
3. **POLL_ADD 的 flags**:本树 `IORING_POLL_ADD_LEVEL`(bit 3)与 `IORING_POLL_UPDATE_EVENTS/_USER_DATA` 都在 `sqe->len`(`include/uapi/linux/io_uring.h:380`–`:383`),`io_poll_parse_events()` 对不带 `LEVEL` 的一律加 `EPOLLET`。推测:`LEVEL` 是 6.x 后期新增。
4. **TIMEOUT 的 `IORING_TIMEOUT_IMMEDIATE_ARG`**(`include/uapi/linux/io_uring.h:358`):`sqe->addr` 直接存纳秒;`io_parse_user_time()` 据此跳过 `get_timespec64()`。推测:6.x 早期只有 timespec 指针一种形式。
5. **eventfd 信号的三参数形态**:本树 `io_eventfd_signal(ctx, cqe_event, defer)`(`io_uring/eventfd.c:76`)由 CQ 提交路径与 DEFER_TASKRUN 的本地队列两处调用,`defer` 来自 `IOU_F_TWQ_IN_WAKE`,延迟信号经 `call_rcu_hurry()`。推测:旧版只有两参数形态,且没有 `IOU_F_TWQ_IN_WAKE`。
6. **epoll opcode**:`IORING_OP_EPOLL_CTL`/`IORING_OP_EPOLL_WAIT` 与 `do_epoll_ctl_file()`/`epoll_sendevents()`/`struct epoll_key` 接口(`include/linux/eventpoll.h:69`、`:29`)在本树存在;`EPOLL_WAIT` 是"非阻塞收割 + `pollin` 回退"的单发 op。推测:`EPOLL_WAIT` 为较新加入的 opcode。
7. **`IORING_REGISTER_CLOCK`**(29)与 `io_get_time()`:本树只影响 `io_cqring_wait()` 与 NAPI 忙轮询,不影响 TIMEOUT op 的时钟;推测旧版 `ctx->clockid` 只服务于 `IORING_ENTER_EXT_ARG` 的时间戳。
8. **取消匹配**:本树 `io_poll_cancel_all()` 单次遍历(注释 `io_uring/poll.c:843-847`)、`io_poll_file_find()` 与通用的 `io_cancel_req_match()`/`io_cancel_match_sequence()`;推测 6.x 早期 poll 取消有自己的匹配代码。fdinfo 方面,本树 `io_uring/fdinfo.c` 没有 `Timeouts:` 输出(推测旧版打印 `ctx->timeout_list` 的长度)。

### 6.3 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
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
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close / 文件系统元数据操作 / uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll / epoll / timeout / eventfd / clock(本篇) |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- `Documentation/admin-guide/sysctl/kernel.rst:496`:`io_uring_disabled`、`io_uring_group`;`Documentation/filesystems/proc.rst`:`/proc/<pid>/fdinfo` 的通用说明(io_uring 专有字段见 `io_uring/fdinfo.c`,归 17 篇)。
- `include/uapi/linux/io_uring.h`:`IORING_OP_POLL_ADD`(262)、`IORING_TIMEOUT_*`(351–360)、`IORING_POLL_*`(380–383)、`IORING_CQ_EVENTFD_DISABLED`(597)、`IORING_REGISTER_CLOCK`(701)、`struct io_uring_clock_register`(838);`include/uapi/linux/eventpoll.h:48`:`EPOLL_URING_WAKE`。
- `fs/eventfd.c:56`:`eventfd_signal_mask()` 的递归/死锁注释;`include/linux/wait.h:252`:`wake_up_pollfree()` 的 RCU 约定;`include/linux/io_uring_types.h:15`:`IOU_F_TWQ_*` 的注释。本树没有 `Documentation/io_uring/` 与 `Documentation/userspace-api/io_uring/` 目录,opcode 的 uAPI 语义以头文件注释与 liburing 的 man 页为准。
- 相关文档:[../fs/03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)(epoll 内部)、[../sync/49-wait-queue.md](../sync/49-wait-queue.md)(等待队列 / `poll_table`)、[../process/58-signal.md](../process/58-signal.md)(信号唤醒与 `TWA_SIGNAL`)、[../interrupt/07-irq.md](../interrupt/07-irq.md)(hrtimer 的中断上下文)、[../net/04-net-socket.md](../net/04-net-socket.md)(socket `->poll`)、[../process/04-process.md](../process/04-process.md)(waitid,与本篇 `io_try_cancel()` 链相邻)、[../sync/53-futex.md](../sync/53-futex.md)。
