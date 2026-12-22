# 14 取消框架与等待类操作:cancel、waitid、futex、msg_ring

> **对应源码**:`io_uring/cancel.c`、`io_uring/cancel.h`、`io_uring/waitid.c`、`io_uring/futex.c`、`io_uring/msg_ring.c`、`io_uring/io_uring.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 里"取消"要解决的问题是:一个已经提交、可能正在 io-wq 里阻塞、可能挂在 poll / timeout / waitid / futex 等待队列上的请求,如何按用户给定的键(user_data、fd、opcode 或"任意")被找到、被标记为 `-ECANCELED`,并最终在它所属任务的上下文里产生 CQE。`io_uring/cancel.c` 是这套框架的中枢:它定义匹配规则(`io_uring/cancel.c:39(io_cancel_req_match)`),提供两个用户态入口——`IORING_OP_ASYNC_CANCEL`(`io_uring/cancel.c:234(io_async_cancel)`,SQE 形式,立即返回)与 `IORING_REGISTER_SYNC_CANCEL`(`io_uring/cancel.c:292(io_sync_cancel)`,系统调用形式,阻塞到目标请求真正结束)——以及两个内核内部入口:ring 退出时 `io_ring_exit_work()`(`io_uring/io_uring.c:2409(io_ring_exit_work)`)的循环,和进程 exec / 进程退出 / SQPOLL 线程退出时收敛到的 `io_uring_cancel_generic()`(`io_uring/cancel.c:605(io_uring_cancel_generic)`)。取消框架自己不"杀"任何请求:它只是拿着 `struct io_cancel_data` 依次到各个"停靠点"(io-wq 的队列与正在运行的 worker、`cancel_table` 里的 poll、`timeout_list`、`defer_list`,以及本篇的 `waitid_list` 与 `futex_list`)查找并调用各模块自己的取消回调,请求真正停下来靠的是回调排入的 task_work。

本篇的另一半是三族"等别人"的 opcode:`IORING_OP_WAITID`(等子进程退出/停止/继续)、`IORING_OP_FUTEX_WAIT` / `FUTEX_WAITV` / `FUTEX_WAKE`(在用户态 futex 上睡眠与唤醒)和 `IORING_OP_MSG_RING`(向另一个 ring 投递 CQE 或 fixed file)。前两族是取消框架的"客户":它们的 `->issue()` 遵循同一模式——在 `ctx->uring_lock` 下把自己挂到 ctx 链表,然后用 `io_wq_cancel_seen()`(`io_uring/io_uring.h:470(io_wq_cancel_seen)`)检查取消者是否在挂表之前就已来过;MSG_RING 则是反向的"把完成送到别的 ring",它与取消的交点在于:投递的 aux CQE 会让在 `ctx->cq_wait` 上等待的 `SYNC_CANCEL` 醒来重试,而 MSG_RING 请求自身因为引用了目标 ring 的 file 而被 `REQ_F_INFLIGHT` 追踪,是进程退出时"必须取消"的那一类。

全文按"数据结构(§2)→ 流程(§3)→ 逐函数走读(§4)→ 配置与 tracepoint(§5)→ 模块交互与索引(§6)"展开。poll / timeout 的取消回调内部、io-wq 匹配的内部、task_work 的运行机制分别归 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[05-io-uring-io-wq.md](./05-io-uring-io-wq.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md),本篇只在调用点处引用。

## 2. 关键数据结构

### 2.1 取消入口与停靠点总览

```mermaid
flowchart LR
    SQE["IORING_OP_ASYNC_CANCEL<br/>io_async_cancel()"] --> CAC["__io_async_cancel()"]
    REG["IORING_REGISTER_SYNC_CANCEL<br/>io_sync_cancel()"] --> CAC
    CAC --> TC["io_try_cancel()<br/>按 tctx 逐子系统查找"]
    EXIT["io_ring_exit_work()<br/>tctx = NULL, cancel_all = true"] --> TCR["io_uring_try_cancel_requests()"]
    GEN["io_uring_cancel_generic()<br/>exec / exit / SQPOLL 线程"] --> TCR
    TC --> STOPS["停靠点: io-wq 队列与运行中 worker<br/>cancel_table(poll) / timeout_list / defer_list<br/>waitid_list / futex_list / cancelable_uring_cmd"]
    TCR --> STOPS
    STOPS -.->|"各模块的取消回调 → task_work → CQE"| DONE["io_req_task_complete()"]
```

### 2.2 `struct io_cancel_data`(`io_uring/cancel.h:7`)

一次取消操作的"查询条件",在栈上构造,贯穿整个查找过程:

| 字段 | 含义 |
| ---- | ---- |
| `ctx` | 只匹配本 ring 的请求:`req->ctx != cd->ctx` 直接不匹配,多 ring 场景下取消不会"串门" |
| `data` | 要匹配的 `user_data`,来自 SQE 的 `addr` 或 `io_uring_sync_cancel_reg.addr` |
| `file` | `IORING_ASYNC_CANCEL_FD` 时的目标 `struct file *`。ASYNC_CANCEL 把它存进取消请求自己的 `req->file`,随取消请求的释放路径一起 `fput()`;SYNC_CANCEL 用 `fget()`/`io_rsrc_node_lookup()` 自行管理 |
| `opcode` | `IORING_ASYNC_CANCEL_OP` 时的目标 opcode(SQE 的 `len`) |
| `flags` | `IORING_ASYNC_CANCEL_*` 的组合,`CANCEL_FLAGS`(`io_uring/cancel.c:32(CANCEL_FLAGS)`)限定合法位 |
| `seq` | 本次取消的序号:`atomic_inc_return(&ctx->cancel_seq)`;`SYNC_CANCEL` 每次醒来重试都会换一个新序号(§3.3) |
| `running` | io-wq 发现目标**正在运行**并已给它打上 `IO_WQ_WORK_CANCEL`,对应返回 `-EALREADY`;慢路径据此把最终的 `-ENOENT` 改回 `-EALREADY`(§4.4) |

### 2.3 `struct io_cancel`(`io_uring/cancel.c:24`)与 SQE 字段映射

`IORING_OP_ASYNC_CANCEL` 的私有命令区(`io_kiocb_to_cmd(req, struct io_cancel)`)只有 5 个字段:`file`、`addr`、`flags`、`fd`、`opcode`。SQE 的用法(`io_uring/cancel.c:151(io_async_cancel_prep)`):

| SQE 字段 | 去向 | 说明 |
| -------- | ---- | ---- |
| `sqe->addr` | `cancel->addr` | 要匹配的 `user_data` |
| `sqe->cancel_flags` | `cancel->flags` | `IORING_ASYNC_CANCEL_*`,含非法位 → `-EINVAL` |
| `sqe->fd` | `cancel->fd` | 仅 `IORING_ASYNC_CANCEL_FD` 时读取 |
| `sqe->len` | `cancel->opcode` | 仅 `IORING_ASYNC_CANCEL_OP` 时读取,须 `< IORING_OP_LAST` |
| `sqe->off` / `sqe->splice_fd_in` / `IOSQE_BUFFER_SELECT` | — | 任一非零 → `-EINVAL` |

### 2.4 取消标志 `IORING_ASYNC_CANCEL_*`(`include/uapi/linux/io_uring.h:396`–`401`)

| 标志 | 值 | 语义(以 `io_cancel_req_match()` 的实现为准) |
| ---- | -- | ---- |
| `IORING_ASYNC_CANCEL_ALL` | `1U << 0` | 取消**所有**匹配者,返回匹配个数;开启 `cancel_seq` 去重 |
| `IORING_ASYNC_CANCEL_FD` | `1U << 1` | 以 `file` 为键而不是 `user_data`;此时默认**不**比较 `user_data` |
| `IORING_ASYNC_CANCEL_ANY` | `1U << 2` | 任意请求:跳过所有键比较,但同样做 `cancel_seq` 去重;与 `_FD`/`_OP` 同用 → `-EINVAL` |
| `IORING_ASYNC_CANCEL_FD_FIXED` | `1U << 3` | `sqe->fd` 是 fixed file 索引;只有 `_FD` 同时置位时才被读取(源码不拒绝单独使用,但单独使用没有任何效果) |
| `IORING_ASYNC_CANCEL_USERDATA` | `1U << 4` | 与 `_FD`/`_OP` 组合时**额外**要求 `user_data` 相等;单独使用等价于默认行为 |
| `IORING_ASYNC_CANCEL_OP` | `1U << 5` | 以 opcode 为键(`sqe->len`),与 `_ANY` 同用 → `-EINVAL` |

本树 uapi 中第 6 个标志是 `IORING_ASYNC_CANCEL_OP`,没有名为 `IORING_ASYNC_CANCEL_MATCH` 的常量(`rg` 无命中)。

### 2.5 `struct io_uring_sync_cancel_reg`(`include/uapi/linux/io_uring.h:1007`)

`IORING_REGISTER_SYNC_CANCEL` 的参数:`addr`(user_data)、`fd`、`flags`(同上表)、`timeout`(`__kernel_timespec`,`tv_sec == tv_nsec == -1` 表示无限等待)、`opcode`、`pad[7]`、`pad2[3]`;两个 pad 数组任一非零都返回 `-EINVAL`(`io_uring/cancel.c:309`–`:314`),为将来扩展保留。

### 2.6 `cancel_seq`(取消序号)相关的三个字段

| 字段 | 位置 | 说明 |
| ---- | ---- | ---- |
| `ctx->cancel_seq` | `include/linux/io_uring_types.h:379` | `atomic_t` 计数器,每次构造 `io_cancel_data` 时 `atomic_inc_return()` 取新值,ring 内单调递增 |
| `req->work.cancel_seq` | `include/linux/io_uring_types.h:88` | 嵌在 `struct io_wq_work` 里,注释说明只是借 padding 省 4 字节;记录"最近一次匹配到本请求的取消序号" |
| `req->cancel_seq_set` | `include/linux/io_uring_types.h:811` | 上面那个序号是否有效;`io_init_req()` 每次复用请求时清零(`io_uring/io_uring.c:1821`),`io_cancel_cb()` 在 io-wq 命中运行中请求时也清零(§3.4) |

### 2.7 WAITID:`struct io_waitid` / `io_waitid_async` / `wait_opts`

| 结构 | 位置 | 字段 |
| ---- | ---- | ---- |
| `struct io_waitid`(`io_kiocb_to_cmd`) | `io_uring/waitid.c:24` | `which`(`P_ALL`/`P_PID`/`P_PGID`/`P_PIDFD`)、`upid`、`options`(`WEXITED` 等)、`refs`(低 31 位引用计数 + `IO_WAITID_CANCEL_FLAG` = `BIT(31)`,`:21`–`:22`)、`head`(当前挂着的 `wait_queue_head *`)、`infop`(用户态 `siginfo __user *`)、`info`(`struct waitid_info`:内核侧结果) |
| `struct io_waitid_async` | `io_uring/waitid.h:5` | `req` + `struct wait_opts wo`;由 `io_uring_alloc_async_data()` 按 `io_issue_defs[WAITID].async_size` 分配(`io_uring/opdef.c:464`) |
| `struct wait_opts` | `kernel/exit.h:12` | `wo_type`、`wo_flags`、`wo_pid`(持有 pid 引用)、`wo_info`(指向 `iw->info`)、`wo_rusage`(io_uring 传 NULL)、`child_wait`(挂在 `wait_chldexit` 上的等待项,回调为 `io_waitid_wait`)、`notask_error` |
| `struct waitid_info` | `kernel/exit.h:5` | `pid`、`uid`、`status`、`cause`,即 `siginfo` 的四个有效字段 |

SQE 映射(`io_uring/waitid.c:288(io_waitid_prep)`):`sqe->len` → `which`,`sqe->fd` → `upid`,`sqe->file_index` → `options`,`sqe->addr2` → `infop`;`addr`/`buf_index`/`addr3`/`waitid_flags` 必须为 0。uapi 中没有 `IORING_WAITID_*` 标志(`rg` 无命中),`sqe->waitid_flags` 字段预留但必须为 0。

### 2.8 FUTEX:`struct io_futex` / `io_futex_data` / `io_futexv_data`

| 结构 | 位置 | 字段与用途 |
| ---- | ---- | ---- |
| `struct io_futex`(`io_kiocb_to_cmd`) | `io_uring/futex.c:15` | `uaddr`、`futex_val`、`futex_mask`(bitset)、`futex_flags`(内核内部 `FLAGS_*` 形式)、`futex_nr`(仅 WAITV)、`futexv_unqueued`(仅 WAITV) |
| `struct io_futex_data` | `io_uring/futex.c:25` | `struct futex_q q` + `req`;来自 `ctx->futex_cache`(`IO_FUTEX_ALLOC_CACHE_MAX` = 32,`:35`),`io_futex_cache_init()`(`io_uring/futex.c:37(io_futex_cache_init)`)在 ctx 创建时初始化(`io_uring/io_uring.c:269`) |
| `struct io_futexv_data` | `io_uring/futex.c:30` | `owned`(claim 位) + 柔性数组 `futexv[]`(`struct futex_vector`:`w` 用户态 `struct futex_waitv` + `q`),`kzalloc_flex()` 分配 |
| `struct futex_q` | `kernel/futex/futex.h:208` | `task`、`lock_ptr`、`wake`(`futex_wake_fn *`)、`wake_data`、`key`、`bitset`;`futex_queue()` 的注释明说 `task` 可为 NULL、"for async usage of futexes"(`:313`–`:327`) |

SQE 映射:`FUTEX_WAIT`(`io_uring/futex.c:174(io_futex_wait_prep)`):`addr` → `uaddr`,`addr2` → 期望值 `val`,`addr3` → bitset 掩码(必须非零),`fd` → futex2 标志(`FUTEX2_VALID_MASK`);`FUTEX_WAKE`(`io_uring/futex.c:128(io_futex_prep)`):同上,`addr2` 是唤醒个数、`addr3` 是 bitset;`FUTEX_WAITV`(`io_uring/futex.c:205(io_futexv_prep)`):`addr` → `struct futex_waitv __user *`,`len` → 个数(1..`FUTEX_WAITV_MAX` = 128),不支持任何标志。其余字段都必须为 0。

### 2.9 MSG_RING:`struct io_msg`(`io_uring/msg_ring.c:20`)与 uapi

| 字段 | 含义 |
| ---- | ---- |
| `file` / `src_file` | `file` 是目标 ring 的 file(`needs_file`);`src_file` 是 `IORING_MSG_SEND_FD` 从源 ring 文件表取出、等待安装到目标的 `struct file *`(`get_file()` 过) |
| `tw` | 仅 `IORING_MSG_SEND_FD` 的远程路径使用:挂到目标 ring 提交者任务上的 `callback_head` |
| `user_data` / `len` / `cmd` / `src_fd` | 目标 CQE 的 `user_data`(`sqe->off`)、`res`(`sqe->len`)、命令(`sqe->addr`:`IORING_MSG_DATA` / `IORING_MSG_SEND_FD`,`include/uapi/linux/io_uring.h:463`)、源 fixed file 索引(`sqe->addr3`) |
| `dst_fd` \| `cqe_flags` | `union`:`SEND_FD` 时是目标槽位(`sqe->file_index`,`IORING_FILE_INDEX_ALLOC` 表示自动分配);`DATA` + `IORING_MSG_RING_FLAGS_PASS` 时是要透传的 CQE flags(同一个 `sqe->file_index`) |
| `flags` | `sqe->msg_ring_flags`,合法位 `IORING_MSG_RING_CQE_SKIP` / `IORING_MSG_RING_FLAGS_PASS`(`include/uapi/linux/io_uring.h:474`–`:476`) |

### 2.10 `struct io_ring_ctx` 与 `struct io_uring_task` 上的相关字段

| 字段 | 位置 | 保护 | 说明 |
| ---- | ---- | ---- | ---- |
| `cancel_table` | `include/linux/io_uring_types.h:412` | `uring_lock` | `struct io_hash_table`(`:106`):`hbs[]` + `hash_bits`。`io_alloc_hash_table()`(`io_uring/io_uring.c:194(io_alloc_hash_table)`)按 `clamp(ilog2(cq_entries) - 5, 1, 8)` 建桶,即 2…256 个桶,满载时平均每桶约 32 项(`io_uring/io_uring.c:244`–`:246`);桶按 cacheline 对齐,分配失败时桶数逐级减半。**只有 poll 请求**挂在这里,waitid/futex 用普通链表 |
| `cancel_seq` | `:379` | atomic | 取消序号发生器 |
| `waitid_list` | `:474` | `uring_lock` | 已武装的 WAITID 请求(`hash_node`) |
| `futex_list` / `futex_cache` | `:477` / `:478`(`CONFIG_FUTEX`) | `uring_lock` / 无锁缓存 | 已入队的 FUTEX_WAIT/WAITV 请求;缓存 `struct io_futex_data` |
| `cq_wait` / `cq_wait_nr` | `:459` / `:457` | waitqueue / atomic | `io_sync_cancel()` 在 `cq_wait` 上等任意 CQE;`cq_wait_nr` 是 DEFER_TASKRUN 唤醒节流计数,退出路径把它设为 1 以便被本地工作唤醒(§4.9) |
| `defer_list` / `nr_drained` | `:530` | `uring_lock` | drain 延迟的请求,`io_cancel_defer_files()` 负责失败它们 |
| `tctx_list` / `tctx_lock` | `:514` / `:515` | `tctx_lock`,嵌套于 `uring_lock` 之下 | 使用本 ring 的所有任务,`__io_async_cancel()` 慢路径遍历 |
| `cancelable_uring_cmd` | `:425` | `uring_lock` | 由 `io_uring_try_cancel_uring_cmd()`(`io_uring/uring_cmd.c:51(io_uring_try_cancel_uring_cmd)`)处理,见 10 |
| `tctx->inflight` / `inflight_tracked` | `include/linux/io_uring_types.h:159` / `:158` | percpu_counter / atomic | 全部在途请求 vs. 其中带 `REQ_F_INFLIGHT` 的;退出路径据此判断"是否还有活要干"(§3.6) |
| `tctx->in_cancel` / `wait` / `xa` | `:157` / `:156` / `:155` | atomic / waitqueue / xarray | 正在取消标志、取消循环的睡眠队列、本任务用过的所有 ring(`struct io_tctx_node`,`io_uring/tctx.h:3`) |

## 3. 核心流程

### 3.1 四个取消入口

| 入口 | 上下文与锁 | 匹配范围 | 返回语义 |
| ---- | --------- | -------- | -------- |
| `IORING_OP_ASYNC_CANCEL` → `io_async_cancel()` | 普通的 `->issue()`,内联提交或 io-wq;`io_try_cancel()` 内部按需拿 `uring_lock` | 先查**提交者自己的 tctx** 的 io-wq 与本 ctx 的各链表;`_ALL`/`_ANY` 时再扫 `ctx->tctx_list` 上其它任务的 io-wq | `0`:取消了一个;`-ENOENT`:没找到;`-EALREADY`:目标正在运行,已发信号,完成稍后到;`_ALL`/`_ANY`:匹配个数 |
| `IORING_REGISTER_SYNC_CANCEL` → `io_sync_cancel()` | `io_uring_register()` 持 `uring_lock`(`io_uring/register.c:1124`),循环中放锁睡眠 | 同上,但以 `current->io_uring` 为 tctx | `0`:目标已完成(含超时前完成、原本不存在);`-ETIME`:超时;`-EINTR`:被信号打断;其它负值为参数/查找错误 |
| `io_uring_try_cancel_requests(ctx, tctx, cancel_all, is_sqpoll_thread)` | 退出路径;内部拿 `uring_lock` 与 `tctx_lock` | `tctx != NULL`:该任务在本 ctx 上的请求;`tctx == NULL`:本 ctx 的全部请求 | `true` 表示本轮有动作(取消了东西或收割了完成),调用者据此循环 |
| `io_uring_cancel_generic(cancel_all, sqd)` | `do_exit()`(`kernel/exit.c:926`)、exec(`fs/exec.c:1168`)、`io_sq_thread()`(`io_uring/sqpoll.c:456`) | 任务用过的**所有** ring | 无返回;循环直到 `tctx_inflight()` 为零 |

### 3.2 ASYNC_CANCEL:匹配顺序

```mermaid
flowchart TD
    A["io_async_cancel(): 填 io_cancel_data<br/>seq = atomic_inc_return(&ctx->cancel_seq)"] --> B["__io_async_cancel()"]
    S["io_sync_cancel(): 同样构造 io_cancel_data"] --> B
    B --> C["io_try_cancel(tctx, cd)"]
    C --> D["io_async_cancel_one()<br/>io_wq_cancel_cb(io_cancel_cb)"]
    D -->|"0 / -EALREADY(记 cd->running)"| E["io_poll_cancel()"]
    D -->|"-ENOENT"| E
    E -->|"非 -ENOENT → 返回"| R[结果]
    E -->|"-ENOENT"| F["io_waitid_cancel()"]
    F -->|"非 -ENOENT → 返回"| R
    F -->|"-ENOENT"| G["io_futex_cancel()"]
    G -->|"非 -ENOENT → 返回"| R
    G -->|"-ENOENT"| H["io_timeout_cancel()<br/>(不带 _FD 时, completion_lock)"]
    H --> R
    R --> I{"ret == -ENOENT ?"}
    I -->|是| J["跳出循环;慢路径扫 ctx->tctx_list 上其它任务的 io-wq"]
    I -->|否| K{"_ALL / _ANY ?"}
    K -->|否| L["返回 0 或 -EALREADY"]
    K -->|是| M["nr += max(ret, 1)"] --> C
```

要点:(1)`io_try_cancel()` 开头 `WARN_ON_ONCE(!io_wq_current_is_worker() && tctx != current->io_uring)`(`io_uring/cancel.c:120`)——取消必须运行在被取消任务的上下文(或 io-wq worker)里,SQPOLL 线程退出路径传 `is_sqpoll_thread = true` 则是为了让它替 `io_uring_enter()` 收割 iopoll(§4.9);(2)io-wq 返回 `-EALREADY` 时**不**直接返回,而是记下 `cd->running` 继续查链表,因为目标可能已经从 io-wq 停靠到 poll/waitid/futex/timeout 的链表上;(3)poll/waitid/futex 的链表回调返回"个数",timeout 只返回 0/-ENOENT,所以 `_ALL` 的循环对 timeout 是"一轮一个";(4)带 `_FD` 时跳过 timeout,因为 timeout 请求没有文件。

### 3.3 `cancel_seq`:同一次 `_ALL`/`_ANY` 不重复命中

`__io_async_cancel()` 的 `do { } while (1)` 要跑到 `-ENOENT` 才停,而被取消的请求**不一定立刻从链表消失**:poll 请求被 `io_poll_cancel_req()` 标记后要等它的 task_work 跑过才摘链(`io_uring/poll.c:843`–`:847` 的注释:"Cancelled requests stay hashed until their task work runs")。若不去重,下一轮会把同一个请求再"取消"一次,循环永远到不了 `-ENOENT`。`io_cancel_match_sequence()`(`io_uring/cancel.h:41(io_cancel_match_sequence)`)的做法是:请求第一次被序号 N 命中时记下 `req->work.cancel_seq = N`、`cancel_seq_set = true`,同一序号再来就返回"已见过"。下一次取消拿到 N+1,又能重新命中它。`io_poll_find()` 在 `_ALL` 时也直接调用它跳过(`io_uring/poll.c:804`–`:807`);`io_cancel_req_match()` 只在 `_ALL`/`_ANY` 时才进入这一步,单目标取消不需要去重。

### 3.4 "cancel seen":挂表后的自查

io-wq 匹配器 `io_cancel_cb()`(`io_uring/cancel.c:70(io_cancel_cb)`)命中一个**正在运行**的请求时,除了让 io-wq 置 `IO_WQ_WORK_CANCEL`(`io_uring/io-wq.c:1211`,`io_wq_worker_cancel()` 完成)之外,还在 `_ALL`/`_ANY` 时清掉 `req->cancel_seq_set`,注释给出的理由:运行中的请求可能在同一次取消"接下来要查的链表"上停靠,不能让它因为上一轮记过的序号而被跳过。反方向的竞态由各 opcode 的"挂表后自查"兜底:`__io_wq_cancel_seen()`(`io_uring/io_uring.h:463(__io_wq_cancel_seen)`)只看 `issue_flags & IO_URING_F_IOWQ` 与 `work.flags & IO_WQ_WORK_CANCEL`,注释把契约说得很清楚——取消者若在请求挂表之前查过链表,它"已经找过、不会再回来",所以请求必须在**持有链表锁**的前提下(这样取消者的"先置标志再查表"对请求可见)自查:poll 在 `io_poll_add_hash()` 之后(`io_uring/poll.c:648`)、timeout 在 `timeout_lock` 下(`io_uring/timeout.c:698`)、WAITID 在 `io_waitid_drop_issue_ref()` 归零后(`io_uring/waitid.c:355`)、FUTEX 在 `hlist_add_head()` 之后(`io_uring/futex.c:349`、`:307`)。

### 3.5 SYNC_CANCEL:阻塞等到目标完成

`io_sync_cancel()` 先做一次与 ASYNC_CANCEL 相同的查找。返回 `-EALREADY` 说明目标存在但仍在收尾,于是进入循环:每轮换新序号(这样下一轮 `cancel_seq` 不会把目标当成"已处理")→ `prepare_to_wait(&ctx->cq_wait, TASK_INTERRUPTIBLE)` → 再查一次 → 放 `uring_lock` → 若仍 `-EALREADY` 则 `io_run_task_work_sig()`(跑本地工作、有信号返回 `-EINTR`)→ `schedule_hrtimeout()` 到期返回 0 则 `-ETIME` → 回锁重试。任何请求投递 CQE 都会唤醒 `cq_wait`,所以"目标完成"与"无关请求完成"都会触发重试,重试靠 `-ENOENT` 判定目标已不在:`-ENOENT` 或正数最终都归一为 `0`(§4.6)。固定文件每轮重新查找,因为中间放过锁(`__io_sync_cancel()` 的注释,`io_uring/cancel.c:276`)。

### 3.6 退出路径:exec、exit、SQPOLL 线程、ring 销毁

四个入口最终都汇到 `io_uring_try_cancel_requests()`:`do_exit()` 经 `io_uring_files_cancel()` → `__io_uring_cancel(false)`(`include/linux/io_uring.h:17(io_uring_files_cancel)`),exec 经 `io_uring_task_cancel()` → `__io_uring_cancel(true)`(`include/linux/io_uring.h:22(io_uring_task_cancel)`),二者再调 `io_uring_cancel_generic(cancel_all, NULL)`;SQPOLL 线程退出直接 `io_uring_cancel_generic(true, sqd)`;ring 销毁由 `io_ring_exit_work()` 以 `tctx = NULL, cancel_all = true, is_sqpoll_thread = false` 循环调用(`io_uring/io_uring.c:2440`)。两条路径的"取消范围"不同,由 `cancel_all` 区分:

- **进程退出**(`cancel_all == false`):只保证带 `REQ_F_INFLIGHT` 的请求被取消——它们持有 file 引用(`io_file_get_normal()` 发现是 io_uring 文件时 `io_req_track_inflight()`,`io_uring/io_uring.c:1697`–`:1698`)或 mm 私有 futex 哈希(`io_futex_prep_private()`),这些资源在 `exit_files()` 之后可能消失;`tctx_inflight(tctx, tracked = true)` 只数 `inflight_tracked`,`io_match_task_safe()` 用 `io_match_linked()` 检查整条链接链是否有这样的请求(§4.8)。循环结束后 `in_cancel` 保持置位,注释说明退出后不应再跑 task_work。
- **exec**(`cancel_all == true`):所有请求,结束后 `io_uring_free_tctx()` 释放 `io_uring_task`,新程序从零开始。
- **SQPOLL 线程**:`sqd` 非 NULL 时遍历 `sqd->ctx_list`,`is_sqpoll_thread = true` 让 `io_uring_try_cancel_requests()` 替 SQ 线程收割 `iopoll_list`;调用期间持 `sqd->lock`,睡眠前放开(`io_uring/cancel.c:658`–`:662`、`:698`–`:702`)。
- **ring 销毁**:`tctx == NULL`、`cancel_all = true`,由 `io_uring_try_cancel_iowq()`(`io_uring/cancel.c:511(io_uring_try_cancel_iowq)`)用 `io_cancel_ctx_cb()` 按 ctx 匹配每个任务的 io-wq;`while` 循环直到没有任何动作。

`tctx->inflight` 是批量的:`io_task_refs_refill()` 一次给 `inflight` 加 `IO_TCTX_REFS_CACHE_NR`(`io_uring/io_uring.c:114`,1024)个引用暂存在 `cached_refs`,所以读数前必须 `io_uring_drop_tctx_refs()` 把余量扣掉;唤醒源是 `io_put_task()`(`io_uring/io_uring.c:651(io_put_task)`)在非本任务上下文完成时 `in_cancel` 置位则 `wake_up(&tctx->wait)`。

### 3.7 WAITID:武装、回调、task_work 与三方竞态

WAITID 把同步 `waitid(2)` 的"睡眠"换成了"等待队列回调 + task_work":`kernel_waitid_prepare()`(`kernel/exit.c:1747(kernel_waitid_prepare)`)负责校验 options、解析 `which`/`upid` 为 `wo_pid`(`find_get_pid()`/`pidfd_get_pid()` 取引用,`pidfd` 带 `O_NONBLOCK` 时追加 `WNOHANG`);`__do_wait()`(`kernel/exit.c:1675(__do_wait)`)是同步路径共用的"尝试回收"主体,没有可回收对象且无 `WNOHANG` 时返回 `-ERESTARTSYS`。io_uring 版本把这个 `-ERESTARTSYS` 当作"停靠信号":提交者把签发引用 `refs` 从 1 减到 0(`io_waitid_drop_issue_ref()`),请求留在 `wait_chldexit` 和 `ctx->waitid_list` 上,返回 `IOU_ISSUE_SKIP_COMPLETE`;子进程退出时 `__wake_up_parent()`(`kernel/exit.c:1629(__wake_up_parent)`)以 `key = p` 调用 `io_waitid_wait()`,后者用 `atomic_fetch_inc(&iw->refs)` 从 0 抢到所有权,把 `io_waitid_cb` 排进 task_work 再调一次 `__do_wait()`;取消者 `__io_waitid_cancel()` 同样用 `atomic_fetch_inc()` 争所有权,输掉的一方只留下 `IO_WAITID_CANCEL_FLAG`,由赢的一方在各自路径上看到后完成。三方(提交路径、唤醒回调、取消)对请求所有权的争夺完全由 `iw->refs` 的原子操作裁决(§4.12、§4.13)。

### 3.8 FUTEX_WAIT / FUTEX_WAITV / FUTEX_WAKE

- **FUTEX_WAIT**:`io_futex_wait()` 从 `ctx->futex_cache` 取一个 `io_futex_data`,把 `futex_q` 的 `wake` 回调设为 `io_futex_wake_fn()`、`bitset` 设为掩码,然后调用 `futex_wait_setup(uaddr, val, flags, &q, NULL, NULL)`(`kernel/futex/waitwake.c:622(futex_wait_setup)`):成功意味着 `q` 已挂到 futex 哈希桶并且 hb 锁已释放,**不**改当前任务的状态(`task` 参数为 NULL)。接着挂到 `ctx->futex_list`、自查 `io_wq_cancel_seen()`、返回 `IOU_ISSUE_SKIP_COMPLETE`。值不相等 → `-EWOULDBLOCK`,地址不可读 → `-EFAULT`,都立即完成。
- **唤醒**:`FUTEX_WAKE`(任何任务,内核态 `futex_wake(2)` 也一样)→ `futex_wake()`(`kernel/futex/waitwake.c:178(futex_wake)`)在 hb 锁下对每个匹配的 `q` 调 `this->wake(&wake_q, this)`(`:218`),即 io_uring 的 `io_futex_wake_fn()`:`__futex_wake_mark()`(`kernel/futex/waitwake.c:110(__futex_wake_mark)`)把 `q` 摘链并以 `smp_store_release()` 清 `lock_ptr`,这是与取消方争夺所有权的原子点;赢的一方负责完成请求。
- **FUTEX_WAITV**:`futex_parse_waitv()`(`kernel/futex/syscalls.c:223(futex_parse_waitv)`)在 prep 阶段把用户态数组拷进 `ifd->futexv[]`;`io_futexv_wait()` 调 `futex_wait_multiple_setup()`(`kernel/futex/waitwake.c:431(futex_wait_multiple_setup)`)一次入队多个 `q`,返回 1 表示入队过程中就有某个 futex 被唤醒(此时 setup 已把前面的都摘掉),返回 0 才停靠。多个 `q` 各自都有唤醒回调,用 `ifd->owned` 的 claim 位保证只有一个回调/取消者负责最终完成;完成回调 `io_futexv_complete()` 用 `futex_unqueue_multiple()` 把剩余的 `q` 全部摘掉,返回值是最后被摘掉的下标。

### 3.9 MSG_RING:数据消息与 fd 消息

```mermaid
flowchart TD
    SQE["IORING_OP_MSG_RING<br/>sqe->fd = 目标 ring fd"] --> M["io_msg_ring(): io_is_uring_fops() 校验"]
    M -->|"sqe->addr = IORING_MSG_DATA"| D["__io_msg_ring_data()"]
    M -->|"sqe->addr = IORING_MSG_SEND_FD"| F["io_msg_send_fd(): 目标 != 源"]
    D -->|"目标 IO_RING_F_TASK_COMPLETE<br/>(DEFER_TASKRUN 且非 IOPOLL)"| R1["io_msg_data_remote():<br/>从 req_cachep 分配一个 opcode = NOP 的伪请求"]
    R1 --> RP["io_msg_remote_post():<br/>io_req_task_work_add_remote(req, IOU_F_TWQ_LAZY_WAKE)"]
    RP --> TW1["目标提交者的 task_work: io_msg_tw_complete()<br/>io_add_aux_cqe(); kfree_rcu(伪请求)"]
    D -->|"否则"| L1["目标为 IOPOLL: io_lock_external_ctx()<br/>trylock 失败 → -EAGAIN, 交给 io-wq 重试"]
    L1 --> P1["io_post_aux_cqe(target, off, len, 透传 flags)<br/>失败 → -EOVERFLOW"]
    F --> G["io_msg_grab_file(): 源 ring 文件表取 fixed file<br/>get_file(); REQ_F_NEED_CLEANUP"]
    G -->|"目标 IO_RING_F_TASK_COMPLETE"| R2["io_msg_fd_remote():<br/>task_work_add(目标 submitter_task, msg->tw)"]
    R2 --> TW2["目标提交者的 task_work: io_msg_tw_fd_complete()<br/>io_msg_install_complete(UNLOCKED)"]
    G -->|"否则"| I["io_msg_install_complete()"]
    TW2 --> I
    I --> INS["__io_fixed_fd_install(target, src_file, dst_fd)"]
    INS -->|"IORING_MSG_RING_CQE_SKIP"| DONE["源请求以 slot(自动分配时)或 0 完成"]
    INS --> P2["io_post_aux_cqe(target, off, slot, 0)<br/>失败 → -EOVERFLOW"]
    P2 --> DONE
```

两条路径的分支点都是 `io_msg_need_remote()`(`io_uring/msg_ring.c:68(io_msg_need_remote)`):目标 ring 带 `IO_RING_F_TASK_COMPLETE`(由 `IORING_SETUP_DEFER_TASKRUN` 且非 IOPOLL 置位,`io_uring/io_uring.c:3097`–`:3098`)时,它的 CQ 只能在提交者自己的任务上下文里填(无锁 CQ),所以必须把一个"伪请求"排进目标的本地工作队列。数据消息的伪请求由 `io_msg_tw_complete()` 投递 aux CQE 后 `kfree_rcu()`;fd 消息因为要改目标的文件表(需要 `uring_lock`),伪路径用的是真正的 `task_work_add()` 到目标提交者任务,再在 `io_msg_tw_fd_complete()` 里以 `IO_URING_F_UNLOCKED` 调 `io_msg_install_complete()`。`IORING_MSG_RING_CQE_SKIP` 只能用于 `SEND_FD`:文件已经装进目标,但不发 CQE,用于"批量安装、最后一个才通知"。没有源 ring 时可用 `IORING_REGISTER_SEND_MSG_RING`(`io_uring/register.c:1037(io_uring_register_send_msg_ring)`,走 `fd == -1` 的 blind 路径 `io_uring/register.c:1079(io_uring_register_blind)`)把一个 `IORING_MSG_DATA` 的 SQE 直接投给 `sqe->fd` 指定的目标(`io_uring_sync_msg_ring()`,§4.17)。

### 3.10 linked timeout、取消与完成三者的竞态

```mermaid
flowchart LR
    C["取消者<br/>io_cancel_remove() / io_kill_timeouts()<br/>持 uring_lock"]
    W["唤醒方<br/>futex_wake() 持 hb->lock<br/>__wake_up_parent() 持 wait_chldexit 锁"]
    LT["linked timeout<br/>io-wq worker 置 REQ_F_LINK_TIMEOUT<br/>timeout_lock 下武装 / 解除"]
    C -->|"futex_unqueue() / io_futexv_claim()<br/>atomic_fetch_inc(&iw->refs)"| OW{"抢到所有权 ?"}
    W --> OW
    OW -->|"是"| DONE["完成请求: 摘链表, 投 CQE"]
    OW -->|"否"| SKIP["另一方负责; 取消回调返回 false → -ENOENT"]
    C -->|"exec: io_match_task_safe()"| ML["timeout_lock 下遍历链接链<br/>看 REQ_F_INFLIGHT, 不看 REQ_F_LINK_TIMEOUT"]
    LT -.->|"与 ML 互斥"| ML
    C -->|"timeout: completion_lock → timeout_lock"| LT
```

取消要处理的三类并发:(1)**取消 vs 完成**:链表上的请求可能在取消者拿到锁之前就被唤醒方抢走,所以每个取消回调都先做一次原子的所有权判定——`futex_unqueue()` 返回 0 表示唤醒方已摘链、`io_futexv_claim()` 失败表示别人已认领、`__io_waitid_cancel()` 的 `atomic_fetch_inc()` 非零表示对方持引用;判定失败就返回 `false`,`io_cancel_remove()` 对此的结果是 `-ENOENT`(或继续下一个)。(2)**取消 vs linked timeout 武装**:`io_match_task_safe()` 的注释指出 `REQ_F_LINK_TIMEOUT` 不可靠——io-wq worker 可能在遍历链的过程中才置上它;因此 exec 路径判定"是否必须取消"时不看这个标志,而是在 `timeout_lock` 下遍历整条链接链看 `REQ_F_INFLIGHT`,与 `__io_disarm_linked_timeout()`/`io_req_task_link_timeout()` 的 `timeout_lock` 互斥。(3)**锁序**:`io_try_cancel()` 对 timeout 用 `completion_lock` → `timeout_lock`(`io_uring/cancel.c:144`–`:147`),`io_kill_timeouts()` 的注释说明同样顺序(`io_uring/timeout.c:804`–`:808`);`io_cancel_remove_all()` 要求 `uring_lock`,`io_match_task_safe()` 要求调用者**不**持 `timeout_lock`(会自己拿)。推测:这两个锁序约束是为了让 `io_cqring_events()`(`completion_lock` 下读 CQ 尾)与超时计数 `cq_timeouts` 的更新保持一致。

### 3.11 与旧版本的差异

以下只列本树中用 `rg`/源码核实到的事实,阅读 5.15/6.x 资料时需注意:

- 本树 `struct io_cancel_data`(`io_uring/cancel.h:7`)只有 `data`/`file`/`opcode`/`flags`/`seq`/`running`,没有 `cancel_all`/`match_any` 之类的独立 bool 字段(`rg "match_any"` 在 `io_uring/` 无命中);匹配维度全部由 `IORING_ASYNC_CANCEL_*` 位表达,其中 `_OP`(按 opcode)与 `_USERDATA` 是第 5、6 个标志。
- 本树 `io_cancel_remove()`/`io_cancel_remove_all()` 的回调类型是 `bool (*)(struct io_kiocb *)`(`io_uring/cancel.h:31`、`:34`),回调必须自己判定所有权并返回是否真的完成了请求;退出循环只有 `io_uring_cancel_generic(cancel_all, sqd)` 一个实现(`rg "io_uring_cancel_files"` 无命中)。
- 本树 `struct io_waitid` 带 `atomic_t refs` + `IO_WAITID_CANCEL_FLAG`,`io_waitid_cb()` 以 `struct io_tw_req`/`io_tw_token_t` 为参数并处理 `tw.cancel`(`include/linux/io_uring_types.h:720`、`:576`);旧资料中 `io_task_work.func(req, bool *)` 形式的回调签名在本树不存在(`rg "io_req_task_work_func"` 无命中)。
- 本树 `io_futexv` 的完成是 `io_futexv_claim()` + `io_futexv_complete()` 两段式,并用 `futexv_unqueued` 标记"setup 期间被唤醒";`futex_wait_setup()` 的 `task` 参数可为 NULL,`futex_queue()` 的注释明确支持异步用法(`kernel/futex/futex.h:328`–`:345`)。
- 本树 `msg_ring.c` 只有 `io_lock_external_ctx()`/`io_double_unlock_ctx()`,没有 `io_double_lock_ctx()`(`rg` 无命中);向 DEFER_TASKRUN 目标投递时用 `kfree_rcu()` 释放从 `req_cachep` 分配的伪请求,并已有 `IORING_MSG_RING_FLAGS_PASS` 与 `IORING_REGISTER_SEND_MSG_RING`。

## 4. 关键代码走读

### 4.1 `io_uring/cancel.c:39(io_cancel_req_match)` —— 键匹配的唯一实现

```c
bool io_cancel_req_match(struct io_kiocb *req, struct io_cancel_data *cd)
{
	bool match_user_data = cd->flags & IORING_ASYNC_CANCEL_USERDATA;
	if (req->ctx != cd->ctx)
		return false;
	/* 没有 FD/OP 键时默认按 user_data 匹配 */
	if (!(cd->flags & (IORING_ASYNC_CANCEL_FD | IORING_ASYNC_CANCEL_OP)))
		match_user_data = true;
	if (cd->flags & IORING_ASYNC_CANCEL_ANY)
		goto check_seq;
	if (cd->flags & IORING_ASYNC_CANCEL_FD) {
		if (req->file != cd->file)
			return false;
	}
	if (cd->flags & IORING_ASYNC_CANCEL_OP) {
		if (req->opcode != cd->opcode)
			return false;
	}
	if (match_user_data && req->cqe.user_data != cd->data)
		return false;
	if (cd->flags & IORING_ASYNC_CANCEL_ALL) {
check_seq:
		if (io_cancel_match_sequence(req, cd->seq))
			return false;
	}
	return true;
}
```

无锁,纯读;被 io-wq 匹配器、`io_cancel_remove()`、`io_poll_file_find()`/`io_poll_cancel_all()`、`io_timeout_find()` 共用。注意 `_ANY` 的 `goto` 直接跳到序号去重,所以 `_ANY` 也会被 `cancel_seq` 过滤;`_FD`/`_OP` 单独出现时 `user_data` 完全不参与比较,这是与"默认按 user_data"最容易混淆的一点。

### 4.2 `io_uring/cancel.h:41(io_cancel_match_sequence)` / `io_uring/cancel.c:70(io_cancel_cb)` —— 序号去重与 io-wq 匹配器

```c
static inline bool io_cancel_match_sequence(struct io_kiocb *req, int sequence)
{
	if (req->cancel_seq_set && sequence == req->work.cancel_seq)
		return true;
	req->cancel_seq_set = true;
	req->work.cancel_seq = sequence;
	return false;
}
static bool io_cancel_cb(struct io_wq_work *work, void *data)
{
	struct io_kiocb *req = container_of(work, struct io_kiocb, work);
	struct io_cancel_data *cd = data;

	if (!io_cancel_req_match(req, cd))
		return false;
	/* ... Work that is running may park the request where the same
	 * cancellation looks next. Don't make it skip the request ... */
	if (cd->flags & (IORING_ASYNC_CANCEL_ALL | IORING_ASYNC_CANCEL_ANY))
		req->cancel_seq_set = false;
	return true;
}
```

第一个函数在 `req->ctx == cd->ctx` 的前提下工作(调用者已保证),同一请求对同一序号只返回一次 `false`。第二个是传给 `io_wq_cancel_cb()` 的 `work_cancel_fn`:它在 io-wq 的 `acct->lock`/`worker->lock` 下被调用,**不能**睡眠;返回 `true` 让 io-wq 对该 work 置 `IO_WQ_WORK_CANCEL`——队列里的会被 `io_run_cancel()` 直接以 `-ECANCELED` 失败(返回 `IO_WQ_CANCEL_OK`),正在运行的只打标记(返回 `IO_WQ_CANCEL_RUNNING`)。清 `cancel_seq_set` 是为运行中的请求:它停靠到链表后,本次取消的链表扫描仍能命中它(§3.4)。

### 4.3 `io_uring/cancel.c:114(io_try_cancel)` —— 逐个子系统查找

```c
	WARN_ON_ONCE(!io_wq_current_is_worker() && tctx != current->io_uring);
	ret = io_async_cancel_one(tctx, cd);
	/* Fall-through even for -EALREADY, as we may have poll armed ... */
	if (!ret)
		return 0;
	if (ret == -EALREADY)
		cd->running = true;
	ret = io_poll_cancel(ctx, cd, issue_flags);
	if (ret != -ENOENT)
		return ret;
	ret = io_waitid_cancel(ctx, cd, issue_flags);
	if (ret != -ENOENT)
		return ret;
	ret = io_futex_cancel(ctx, cd, issue_flags);
	if (ret != -ENOENT)
		return ret;
	spin_lock(&ctx->completion_lock);
	if (!(cd->flags & IORING_ASYNC_CANCEL_FD))
		ret = io_timeout_cancel(ctx, cd);
	spin_unlock(&ctx->completion_lock);
	return ret;
```

`io_async_cancel_one()`(`io_uring/cancel.c:87(io_async_cancel_one)`)把 `io_wq_cancel_cb()` 的三态映射为 `0`/`-EALREADY`/`-ENOENT`,`all` 参数为 `_ALL|_ANY`。每个链表函数(`io_poll_cancel()`、`io_waitid_cancel()`、`io_futex_cancel()`)自己用 `io_ring_submit_lock()` 处理 `IO_URING_F_UNLOCKED`,返回"取消了个数"或 `-ENOENT`;`io_timeout_cancel()`(`io_uring/timeout.c:367(io_timeout_cancel)`)要求 `completion_lock`,内部再拿 `timeout_lock`,`hrtimer_try_to_cancel()` 返回 -1 说明定时器正在触发 → `-EALREADY`。

### 4.4 `io_uring/cancel.c:185(__io_async_cancel)` —— 循环直到 `-ENOENT`,再扫其它任务的 io-wq

```c
	bool all = cd->flags & (IORING_ASYNC_CANCEL_ALL|IORING_ASYNC_CANCEL_ANY);
	do {
		ret = io_try_cancel(tctx, cd, issue_flags);
		if (ret == -ENOENT)
			break;
		if (!all)
			return ret;
		nr += max(ret, 1);
	} while (1);
	__set_current_state(TASK_RUNNING);
	io_ring_submit_lock(ctx, issue_flags);
	mutex_lock(&ctx->tctx_lock);
	ret = -ENOENT;
	list_for_each_entry(node, &ctx->tctx_list, ctx_node) {
		if (all && node->task->io_uring == tctx)
			continue;
		ret = io_async_cancel_one(node->task->io_uring, cd);
		if (ret != -ENOENT) {
			if (!all)
				break;
			nr++;
		}
	}
	mutex_unlock(&ctx->tctx_lock);
	io_ring_submit_unlock(ctx, issue_flags);
	if (all)
		return nr;
	if (ret == -ENOENT && cd->running)
		ret = -EALREADY;
	return ret;
```

函数开头先 `cd->running = false`。`_ALL`/`_ANY` 时每命中一轮就把 `max(ret, 1)` 累加(`-EALREADY` 也算命中),直到 `-ENOENT`。慢路径的理由:io-wq 是**每任务**一个实例,而一个 ring 可以被多个任务使用,所以还要对 `ctx->tctx_list` 上其它任务的 io-wq 各调一次 `io_async_cancel_one()`(各链表是按 ctx 的,前半已经扫过;io-wq 却是按任务的)。慢路径持 `uring_lock` + `tctx_lock`,字段注释说明 `tctx_lock` 嵌套在 `uring_lock` 之下(`include/linux/io_uring_types.h:511`–`:513`)。`__set_current_state(TASK_RUNNING)` 推测是防御 `io_futex_wait()` 路径残留的 `TASK_INTERRUPTIBLE`。

### 4.5 `io_uring/cancel.c:151(io_async_cancel_prep)` / `:234(io_async_cancel)` —— SQE 入口

`io_async_cancel_prep()` 只读 SQE、不碰文件表:拒绝 `IOSQE_BUFFER_SELECT`、非零的 `sqe->off`/`sqe->splice_fd_in`、超出 `CANCEL_FLAGS` 的标志位;`_FD` 与 `_OP` 都不允许和 `_ANY` 同用,`_FD` 时读 `sqe->fd`,`_OP` 时读 `sqe->len` 并要求 `< IORING_OP_LAST`。`->issue()` 时才构造查询条件并碰文件表:

```c
	struct io_cancel_data cd = {
		.ctx	= req->ctx,
		.data	= cancel->addr,
		.flags	= cancel->flags,
		.opcode	= cancel->opcode,
		.seq	= atomic_inc_return(&req->ctx->cancel_seq),
	};
	if (cd.flags & IORING_ASYNC_CANCEL_FD) {
		if (req->flags & REQ_F_FIXED_FILE ||
		    cd.flags & IORING_ASYNC_CANCEL_FD_FIXED) {
			req->flags |= REQ_F_FIXED_FILE;
			req->file = io_file_get_fixed(req, cancel->fd, issue_flags);
		} else {
			req->file = io_file_get_normal(req, cancel->fd);
		}
		if (!req->file) {
			ret = -EBADF;
			goto done;
		}
		cd.file = req->file;
	}
	ret = __io_async_cancel(&cd, tctx, issue_flags);
	/* done: ret < 0 → req_set_fail();io_req_set_res(req, ret, 0);返回 IOU_COMPLETE */
```

prep 只读 SQE、不碰文件表。`_FD` 时把目标文件挂在取消请求自己的 `req->file` 上(`REQ_F_FIXED_FILE` 决定释放时是否 `fput`),所以 `io_cancel_req_match()` 比较的是 `struct file *` 指针——同一文件的不同 fd 也能匹配;`REQ_F_FIXED_FILE` 是 `IOSQE_FIXED_FILE` 原样拷贝的,所以带 `IOSQE_FIXED_FILE` 的取消 SQE 等价于 `_FD_FIXED`。`-EBADF` 走 `goto done`,直接产生失败的 CQE。

### 4.6 `io_uring/cancel.c:292(io_sync_cancel)` —— 阻塞取消

```c
	ret = __io_sync_cancel(current->io_uring, &cd, sc.fd);
	if (ret != -EALREADY)		/* found something, done! */
		goto out;
	/* ... sc.timeout 非 -1 时换算为绝对 ktime,否则保持 KTIME_MAX ... */
	do {
		cd.seq = atomic_inc_return(&ctx->cancel_seq);
		prepare_to_wait(&ctx->cq_wait, &wait, TASK_INTERRUPTIBLE);
		ret = __io_sync_cancel(current->io_uring, &cd, sc.fd);
		mutex_unlock(&ctx->uring_lock);
		if (ret != -EALREADY)
			break;
		ret = io_run_task_work_sig(ctx);
		if (ret < 0)
			break;
		ret = schedule_hrtimeout(&timeout, HRTIMER_MODE_ABS);
		if (!ret) {
			ret = -ETIME;
			break;
		}
		mutex_lock(&ctx->uring_lock);
	} while (1);
	finish_wait(&ctx->cq_wait, &wait);
	mutex_lock(&ctx->uring_lock);
	if (ret == -ENOENT || ret > 0)
		ret = 0;
```

函数带 `__must_hold(&ctx->uring_lock)`,普通文件在循环前 `fget()` 一次,固定文件每轮由 `__io_sync_cancel()`(`io_uring/cancel.c:271(__io_sync_cancel)`)用 `io_rsrc_node_lookup()` 重查;结尾 `out:` 处 `fput(file)`。`prepare_to_wait()` 在重查**之前**做,避免"CQE 已投递、唤醒已发出、自己才去睡"的丢失唤醒。`-ENOENT` 归一为 `0` 表示"目标不存在或已完成";`-ETIME` 只在超时字段不是 -1 时可能出现;`io_run_task_work_sig()`(`io_uring/wait.c:34(io_run_task_work_sig)`)顺手跑本地工作,有未决信号返回 `-EINTR`。

### 4.7 `io_uring/cancel.c:381(io_cancel_remove_all)` / `:402(io_cancel_remove)` —— 链表遍历的两个通用骨架

```c
	io_ring_submit_lock(ctx, issue_flags);
	hlist_for_each_entry_safe(req, tmp, list, hash_node) {
		if (!io_cancel_req_match(req, cd))
			continue;
		if (cancel(req))
			nr++;
		if (!(cd->flags & IORING_ASYNC_CANCEL_ALL))
			break;
	}
	io_ring_submit_unlock(ctx, issue_flags);
	return nr ?: -ENOENT;
```

`io_cancel_remove()` 服务用户取消:自己处理 `IO_URING_F_UNLOCKED`,回调负责摘链——因为要等所有权判定通过才能摘,否则唤醒方会摘空;非 `_ALL` 命中一个就 `break`。`io_cancel_remove_all()`(`io_uring/cancel.c:381(io_cancel_remove_all)`)服务退出路径:`lockdep_assert_held(&ctx->uring_lock)`,按 `io_match_task_safe()` 匹配,**先** `hlist_del_init()` 再调回调,这样即使回调没抢到所有权,请求也不会再被本轮后续扫描看到;返回 `found`(是否有回调返回 `true`)。两者都用 `hlist_for_each_entry_safe`,允许回调摘除当前节点。

### 4.8 `io_uring/cancel.c:438(io_match_task_safe)` —— exec 时的"必须取消"判定

```c
bool io_match_task_safe(struct io_kiocb *head, struct io_uring_task *tctx,
			bool cancel_all)
{
	struct io_ring_ctx *ctx = head->ctx;
	bool matched;

	if (tctx && head->tctx != tctx)
		return false;
	if (cancel_all)
		return true;
	/* Protect against races with linked timeouts. REQ_F_LINK_TIMEOUT can't
	 * tell if there is one: an io-wq worker may set it during the walk. */
	raw_spin_lock_irq(&ctx->timeout_lock);
	matched = io_match_linked(head);
	raw_spin_unlock_irq(&ctx->timeout_lock);
	return matched;
}
```

与 `timeout.c` 里的 `io_match_task()`(`io_uring/timeout.c:779`,要求调用者持 `timeout_lock`)逻辑相同,只是自己拿锁。`io_match_linked()`(`io_uring/cancel.c:423(io_match_linked)`)用 `io_for_each_link()`(`io_uring/io_uring.h:279`)遍历以 `head` 为头的整条链接链,任一请求带 `REQ_F_INFLIGHT` 即返回 `true`——链接链中任一请求持有 file 引用,整条链都必须取消,否则链的后继可能在 `exit_files()` 之后还要用那个文件。poll/waitid/futex/defer 的 `*_remove_all()` 都经它过滤;`io_kill_timeouts()` 用的是不带锁的版本,因为它已在 `timeout_lock` 下。

### 4.9 `io_uring/cancel.c:537(io_uring_try_cancel_requests)` —— 退出路径的统一取消入口

```c
	struct io_task_cancel cancel = { .tctx = tctx, .all = cancel_all, };
	/* set it so io_req_local_work_add() would wake us up */
	if ((ctx->flags & IORING_SETUP_DEFER_TASKRUN) &&
	    io_allowed_defer_tw_run(ctx)) {
		atomic_set(&ctx->cq_wait_nr, 1);
		smp_mb();
	}
	if (!tctx) {
		ret |= io_uring_try_cancel_iowq(ctx);
	} else if (tctx->io_wq) {
		/* Cancels requests of all rings, not only @ctx ... */
		cret = io_wq_cancel_cb(tctx->io_wq, io_cancel_task_cb, &cancel, true);
		ret |= (cret != IO_WQ_CANCEL_NOTFOUND);
	}
	/* ... 非 SQPOLL 且 cancel_all,或本线程就是 SQ 线程:循环收割 iopoll_list;
	 * DEFER_TASKRUN 且允许时 io_run_local_work(ctx, INT_MAX, INT_MAX) ... */
	mutex_lock(&ctx->uring_lock);
	ret |= io_cancel_defer_files(ctx, tctx, cancel_all);
	ret |= io_poll_remove_all(ctx, tctx, cancel_all);
	ret |= io_waitid_remove_all(ctx, tctx, cancel_all);
	ret |= io_futex_remove_all(ctx, tctx, cancel_all);
	ret |= io_uring_try_cancel_uring_cmd(ctx, tctx, cancel_all);
	ret |= io_kill_timeouts(ctx, tctx, cancel_all);
	mutex_unlock(&ctx->uring_lock);
	if (tctx)
		ret |= io_run_task_work() > 0;
	return ret;
```

参数:`tctx` 为 NULL 表示"本 ctx 的所有请求"(ring 销毁);非 NULL 时只处理该任务的请求(`cancel_all` 决定是全部还是仅 `INFLIGHT`);`is_sqpoll_thread` 表示当前就是 SQ 线程,由它代替 `io_uring_enter()` 收割 iopoll。开头 `!ctx->rings` 直接返回 `false`(初始化失败的 ring 不可能有请求)。顺序:io-wq → iopoll 收割 → 本地 task_work → `uring_lock` 下六张"表" → 跑 task_work 让取消落地。`cq_wait_nr = 1` 让 DEFER_TASKRUN ring 后续的本地工作入队能唤醒即将睡眠的调用者(`io_uring/tw.c:182(io_req_local_work_add)` 末尾的 `wake_up_state`)。返回 `true` 的含义是"本轮做了某件事",`io_uring_cancel_generic()` 与 `io_ring_exit_work()` 据此再转一圈。`io_cancel_task_cb()`(`io_uring/cancel.c:470(io_cancel_task_cb)`)和 `io_cancel_ctx_cb()`(`io_uring/cancel.c:504(io_cancel_ctx_cb)`)分别是按任务、按 ctx 的 io-wq 匹配器;`io_cancel_defer_files()`(`io_uring/cancel.c:478(io_cancel_defer_files)`)把 `defer_list` 上匹配的 drain 延迟项整体 `list_cut_position()` 出来,逐个 `io_req_task_queue_fail(-ECANCELED)` 并修正 `nr_drained`。

### 4.10 `io_uring/cancel.c:605(io_uring_cancel_generic)` / `:594(tctx_inflight)` —— 任务退出循环

```c
	if (tctx->io_wq)
		io_wq_exit_start(tctx->io_wq);
	atomic_inc(&tctx->in_cancel);
	do {
		bool loop = false;
		io_uring_drop_tctx_refs(current);
		if (!tctx_inflight(tctx, !cancel_all))
			break;
		inflight = tctx_inflight(tctx, false);
		if (!sqd) {
			xa_for_each(&tctx->xa, index, node) {
				if (node->ctx->sq_data)	/* SQPOLL ring 由 SQ 线程自己负责 */
					continue;
				loop |= io_uring_try_cancel_requests(node->ctx,
							current->io_uring, cancel_all, false);
			}
		} else {
			list_for_each_entry(ctx, &sqd->ctx_list, sqd_list)
				loop |= io_uring_try_cancel_requests(ctx,
							     current->io_uring, cancel_all, true);
		}
		if (loop) {
			if (sqd)
				mutex_unlock(&sqd->lock);
			cond_resched();
			if (sqd)
				mutex_lock(&sqd->lock);
			continue;
		}
```

`tctx_inflight(tctx, tracked)`(`io_uring/cancel.c:594(tctx_inflight)`):`tracked` 为真读 `atomic_t inflight_tracked`,否则 `percpu_counter_sum(&tctx->inflight)`(为 0 直接退出循环);调用处 `tracked = !cancel_all`——进程退出只等 `inflight_tracked`,exec 等全部。`io_wq_exit_start()`(`io_uring/io-wq.c:1449(io_wq_exit_start)`)先禁止再创建 worker。跳过 `sq_data` 非空的 ring 是因为那些 ring 的请求由 SQ 线程自己负责(`is_sqpoll_thread` 分支)。`loop` 为真时 `continue` 而不睡,给被取消的请求一个运行的机会;否则进入睡眠段:`prepare_to_wait(&tctx->wait, ...)` → `io_run_task_work()` → 再 `io_uring_drop_tctx_refs()` → 对每个 DEFER_TASKRUN 且本任务可跑的 ring 置 `cq_wait_nr = 1` 并 `io_local_work_pending()` 检查(有本地工作则 `goto end_wait`,注释:"Ask again now that it can't be missed")→ 若 `inflight` 与本轮开头读数相同才 `schedule()`(睡前放开 `sqd->lock`)→ `finish_wait()`。循环结束后 `io_uring_clean_tctx()`(`io_uring/tctx.c:247(io_uring_clean_tctx)`)删掉所有 `io_tctx_node` 并 `io_wq_put_and_exit()`;`cancel_all` 时再 `in_cancel--` 并 `io_uring_free_tctx()`(`io_uring/tctx.c:46(io_uring_free_tctx)`)。

### 4.11 `io_uring/waitid.c:310(io_waitid)` —— 武装

```c
	ret = kernel_waitid_prepare(&iwa->wo, iw->which, iw->upid, &iw->info,
					iw->options, NULL);
	if (ret)
		goto done;
	/* Mark the request as busy upfront, in case we're racing with the wakeup. */
	atomic_set(&iw->refs, 1);
	io_ring_submit_lock(ctx, issue_flags);
	iw->head = &current->signal->wait_chldexit;
	hlist_add_head(&req->hash_node, &ctx->waitid_list);
	init_waitqueue_func_entry(&iwa->wo.child_wait, io_waitid_wait);
	iwa->wo.child_wait.private = req->tctx->task;
	add_wait_queue(iw->head, &iwa->wo.child_wait);
	ret = __do_wait(&iwa->wo);
	if (ret == -ERESTARTSYS) {
		if (!io_waitid_drop_issue_ref(req)) {
			if (io_wq_cancel_seen(req, issue_flags))
				__io_waitid_cancel(req, true);
			io_ring_submit_unlock(ctx, issue_flags);
			return IOU_ISSUE_SKIP_COMPLETE;
		}
		io_ring_submit_unlock(ctx, issue_flags);
		return IOU_ISSUE_SKIP_COMPLETE;
	}
	/* ... 摘 waitid_list、io_waitid_remove_wq()、io_waitid_finish(),解锁;
	 * done:失败则 req_set_fail(),io_req_set_res(),返回 IOU_COMPLETE ... */
```

`refs = 1` 是"签发引用",让并发的唤醒回调无法抢到所有权。`iw->head` 指向 `current->signal->wait_chldexit`——`current` 是提交者或它的 io-wq worker(`create_io_thread()` 带 `CLONE_SIGHAND|CLONE_THREAD`,`kernel/fork.c:2729`),共享同一个 `signal_struct`。`child_wait.private = req->tctx->task` 供 `pid_child_should_wake()` 的 `__WNOTHREAD` 判断。`-ERESTARTSYS` 分支:`io_waitid_drop_issue_ref()`(`io_uring/waitid.c:196(io_waitid_drop_issue_ref)`)把引用减回 0;返回 `false` 说明减到 0(无人竞争),再看 `io_wq_cancel_seen()`;返回 `true` 说明减完仍非 0——唤醒回调已拿到引用并会自己排 task_work,这里什么都不做。两条路都返回 `IOU_ISSUE_SKIP_COMPLETE`,请求留在链表上。同步路径里的 `-EAGAIN` 转换(`kernel_waitid()` 对 `O_NONBLOCK` pidfd 的处理,`kernel/exit.c:1818`–`:1819`)在这里没有对应代码。

### 4.12 `io_uring/waitid.c:258(io_waitid_wait)` / `:214(io_waitid_cb)` —— 等待队列回调与 task_work

```c
	struct wait_opts *wo = container_of(wait, struct wait_opts, child_wait);
	struct io_waitid_async *iwa = container_of(wo, struct io_waitid_async, wo);
	struct io_kiocb *req = iwa->req;
	struct io_waitid *iw = io_kiocb_to_cmd(req, struct io_waitid);
	struct task_struct *p = key;

	if (!pid_child_should_wake(wo, p))
		return 0;
	list_del_init(&wait->entry);
	/* Cancel or issue is in progress. Leave ->head alone ... */
	if (atomic_fetch_inc(&iw->refs) & IO_WAITID_REF_MASK)
		return 1;
	/* pairs with the smp_load_acquire() in io_waitid_remove_wq() */
	smp_store_release(&iw->head, NULL);
	req->io_task_work.func = io_waitid_cb;
	__io_req_task_work_add(req, IOU_F_TWQ_IN_WAKE);
	return 1;
```

```c
	io_tw_lock(ctx, tw);
	if (unlikely(tw.cancel)) {	/* ring 正在销毁 */
		/* ... io_waitid_complete(req, -ECANCELED, false);io_req_task_complete();return; ... */
	}
	ret = __do_wait(&iwa->wo);
	if (unlikely(ret == -ERESTARTSYS)) {
		struct io_waitid *iw = io_kiocb_to_cmd(req, struct io_waitid);
		ret = -ECANCELED;
		if (!(atomic_read(&iw->refs) & IO_WAITID_CANCEL_FLAG)) {
			iw->head = &current->signal->wait_chldexit;
			add_wait_queue(iw->head, &iwa->wo.child_wait);
			ret = __do_wait(&iwa->wo);
			if (ret == -ERESTARTSYS) {
				io_waitid_drop_issue_ref(req);	/* retry armed, drop our ref */
				return;
			}
		}
	}
	io_waitid_complete(req, ret, true);
	io_req_task_complete(tw_req, tw);
```

`io_waitid_wait()` 运行在 `wait_chldexit->lock` 下(任意上下文,通常是退出的子进程)。`pid_child_should_wake()`(`kernel/exit.c:1605(pid_child_should_wake)`)过滤掉不属于等待范围的孩子;先把自己从 waitqueue 摘掉(只触发一次);`atomic_fetch_inc()` 从 0 变 1 才算抢到所有权(若提交路径的签发引用还在,或取消者已认领,则只摘 waitqueue 并返回——所有者完成时必须先拿 waitqueue 锁摘 `child_wait`,与这里互斥,所以不会释放后访问)。`IOU_F_TWQ_IN_WAKE` 让 eventfd 信号延后到干净的上下文(`io_uring/tw.c:165(io_local_work_wake_poll)`)。task_work 回调 `io_waitid_cb()` 中 `tw.cancel` 为真表示 ring 正在销毁(`io_cancel_local_task_work()`,`io_uring/tw.c:280(io_cancel_local_task_work)`),此时不写用户态 `siginfo`;再次 `-ERESTARTSYS`(例如子进程只是 `ptrace` 停止而 `options` 没有 `WSTOPPED`)就重新武装,此时 `refs` 已经是 1(回调持有),`io_waitid_drop_issue_ref()` 把它当作新的签发引用减掉。`io_waitid_complete()`(`io_uring/waitid.c:128(io_waitid_complete)`)摘 `waitid_list`、`io_waitid_remove_wq()`,需要时 `io_waitid_finish()`(`:97`)拷 `siginfo`(compat 经 `io_waitid_compat_copy_si()`,`:43`)并 `put_pid()`。

### 4.13 `io_uring/waitid.c:149(__io_waitid_cancel)` / `:183(io_waitid_cancel)` —— 所有权判定

```c
	lockdep_assert_held(&req->ctx->uring_lock);
	/* Mark us canceled regardless of ownership. ... */
	if (atomic_fetch_or(IO_WAITID_CANCEL_FLAG, &iw->refs) & IO_WAITID_CANCEL_FLAG)
		return false;
	/* claim ownership */
	if (atomic_fetch_inc(&iw->refs) & IO_WAITID_REF_MASK)
		return false;
	io_waitid_complete(req, -ECANCELED, copy_si);
	io_req_queue_tw_complete(req, -ECANCELED);
	return true;
```

持 `uring_lock`。两个原子操作各司其职:先置 `CANCEL_FLAG`(第二次取消直接返回 `false`),再尝试把引用从 0 加到 1——非零说明签发路径或唤醒回调正持有请求,它们会在各自路径上看到 `CANCEL_FLAG`(签发路径通过 `io_wq_cancel_seen()`,回调路径通过 `io_waitid_cb()` 的 `atomic_read(&iw->refs) & IO_WAITID_CANCEL_FLAG`),由它们完成。抢到所有权后 `io_waitid_complete()` 做实际清理(此时请求既不在 `waitid_list` 也不在 waitqueue 上),再 `io_req_queue_tw_complete()`(`io_uring/io_uring.h:608(io_req_queue_tw_complete)`)排 task_work 投 CQE。`copy_si` 的两个封装:`io_waitid_cancel_cb()`(用户取消,拷 `siginfo`)与 `io_waitid_cancel_nocopy_cb()`(退出路径 `tctx == NULL`,进程可能在别的上下文,不碰用户内存,`:189`);`io_waitid_cancel()` 就是 `io_cancel_remove(ctx, cd, issue_flags, &ctx->waitid_list, io_waitid_cancel_cb)`。

### 4.14 `io_uring/futex.c:319(io_futex_wait)` / `:251(io_futex_wake_fn)` —— 单个 futex

```c
	io_ring_submit_lock(ctx, issue_flags);
	ifd = io_cache_alloc(&ctx->futex_cache, GFP_NOWAIT);
	if (!ifd) {
		ret = -ENOMEM;
		goto done_unlock;
	}
	req->flags |= REQ_F_ASYNC_DATA;
	req->async_data = ifd;
	ifd->q = futex_q_init;
	ifd->q.bitset = iof->futex_mask;
	ifd->q.wake = io_futex_wake_fn;
	ifd->req = req;
	ret = futex_wait_setup(iof->uaddr, iof->futex_val, iof->futex_flags,
			       &ifd->q, NULL, NULL);
	if (!ret) {
		hlist_add_head(&req->hash_node, &ctx->futex_list);
		if (io_wq_cancel_seen(req, issue_flags))
			__io_futex_cancel(req);
		io_ring_submit_unlock(ctx, issue_flags);
		return IOU_ISSUE_SKIP_COMPLETE;
	}
	/* done_unlock:解锁;done:失败则 req_set_fail(),设 res,释放 async_data,IOU_COMPLETE */
```

```c
static void io_futex_wake_fn(struct wake_q_head *wake_q, struct futex_q *q)
{
	struct io_futex_data *ifd = container_of(q, struct io_futex_data, q);
	struct io_kiocb *req = ifd->req;

	if (unlikely(!__futex_wake_mark(q)))
		return;
	io_req_set_res(req, 0, 0);
	req->io_task_work.func = io_futex_complete;
	__io_req_task_work_add(req, IOU_F_TWQ_IN_WAKE);
}
```

`GFP_NOWAIT` 是因为持锁;`futex_wait_setup()` 成功时 `q` 已在哈希桶上(`futex_queue()` 顺手放 hb 锁),`q.task == NULL`。唤醒回调在 hb 锁下被 `futex_wake()` 调用:`__futex_wake_mark()` 失败说明这个 `q` 已不在哈希桶上(典型情况是被取消方先用 `futex_unqueue()` 摘掉;此时 `req->async_data` 可能已归还缓存,**不能**再碰 `req`),所以直接返回;成功则 `res = 0`,交 `io_futex_complete()`(`:54`)在 `uring_lock` 下把 `ifd` 还给缓存(`io_cache_free()`)并 `io_req_task_complete()`。私有 futex 在 prep 阶段经 `io_futex_prep_private()`(`io_uring/futex.c:162(io_futex_prep_private)`)调 `futex_hash_allocate_default()` 并 `io_req_track_inflight()`,注释解释:等待私有 futex 不阻塞提交者,单线程进程也可能之后才由 `clone()`/`prctl()` 装 mm 私有哈希,而新哈希不会收留旧等待者。

### 4.15 `io_uring/futex.c:92(__io_futex_cancel)` / `:65(io_futexv_complete)` —— 取消与多 futex 的收尾

```c
static bool __io_futex_cancel(struct io_kiocb *req)
{
	/* futex wake already done or in progress */
	if (req->opcode == IORING_OP_FUTEX_WAIT) {
		struct io_futex_data *ifd = req->async_data;
		if (!futex_unqueue(&ifd->q))
			return false;
		req->io_task_work.func = io_futex_complete;
	} else {
		struct io_futexv_data *ifd = req->async_data;
		if (!io_futexv_claim(ifd))
			return false;
		req->io_task_work.func = io_futexv_complete;
	}
	hlist_del_init(&req->hash_node);
	req_set_fail(req);
	io_req_set_res(req, -ECANCELED, 0);
	io_req_task_work_add(req);
	return true;
}
```

`futex_unqueue()`(`kernel/futex/core.c:887(futex_unqueue)`)返回 1 表示自己摘掉了、0 表示唤醒方已摘——后者不能再访问 `ifd`。WAITV 不在这里摘链:`io_futexv_claim()`(`io_uring/futex.c:85(io_futexv_claim)`)用 `test_bit()` 快路径 + `test_and_set_bit_lock()` 抢 `owned`,真正的 `futex_unqueue_multiple()`(`kernel/futex/waitwake.c:403(futex_unqueue_multiple)`)推迟到 task_work 里 `io_futexv_complete()`(`:65`)完成:若 `!futexv_unqueued`,`res = futex_unqueue_multiple(...)`,非 -1 时作为 CQE 结果(最后摘掉的下标);随后 `io_req_async_data_free()` 与 `__io_futex_complete()`(摘 `futex_list` + `io_req_task_complete()`)。两个入口 `io_futex_cancel()`/`io_futex_remove_all()`(`:116`/`:122`)直接复用 §4.7 的骨架。

### 4.16 `io_uring/futex.c:264(io_futexv_wait)` / `:188(io_futex_wakev_fn)` —— 多 futex 入队

```c
	io_ring_submit_lock(ctx, issue_flags);
	ret = futex_wait_multiple_setup(ifd->futexv, iof->futex_nr, &woken);
	if (unlikely(ret < 0)) {
		/* ... 解锁、req_set_fail、设 res、释放 async_data,返回 IOU_COMPLETE ... */
	}
	if (!ret) {
		__set_current_state(TASK_RUNNING);
		hlist_add_head(&req->hash_node, &ctx->futex_list);
		if (io_wq_cancel_seen(req, issue_flags))
			__io_futex_cancel(req);
	} else {
		iof->futexv_unqueued = 1;
		if (woken != -1)
			io_req_set_res(req, woken, 0);
	}
	io_ring_submit_unlock(ctx, issue_flags);
	return IOU_ISSUE_SKIP_COMPLETE;
```

`futex_wait_multiple_setup()` 内部会 `set_current_state(TASK_INTERRUPTIBLE)`(`kernel/futex/waitwake.c:470`),返回 0 时必须手动恢复 `TASK_RUNNING`;返回 1 时它已调 `futex_unqueue_multiple()` 摘掉前面入队的,所以 `futexv_unqueued = 1`,`woken` 是被唤醒的下标。唤醒回调 `io_futex_wakev_fn()`(`io_uring/futex.c:188(io_futex_wakev_fn)`)对每个 `q` 各触发一次:没抢到 `owned`(另一个 futex 的回调或取消者已认领)的回调只对自己的 `q` 调 `__futex_wake_mark(q)`;抢到的那一个若 `__futex_wake_mark()` 失败(这个 `q` 已被摘)也返回——此时 `owned` 已置位,而真正认领的那一方会处理整个请求;成功则 `res = 0`,`io_futexv_complete()` 排 task_work。`io_futex_wake()`(`io_uring/futex.c:366(io_futex_wake)`)则是纯同步:`futex_wake(uaddr, FLAGS_STRICT | flags, NULL, val, mask)`,注释说明 `FLAGS_STRICT` 让"唤醒 0 个"返回 0 而不是可能的 `-EFAULT`(`kernel/futex/waitwake.c:195`),结果直接进 CQE。

### 4.17 `io_uring/msg_ring.c:132(__io_msg_ring_data)` / `:83(io_msg_remote_post)` —— 数据消息

```c
	if (msg->src_fd || msg->flags & ~IORING_MSG_RING_FLAGS_PASS)
		return -EINVAL;
	if (!(msg->flags & IORING_MSG_RING_FLAGS_PASS) && msg->dst_fd)
		return -EINVAL;
	if (smp_load_acquire(&target_ctx->flags) & IORING_SETUP_R_DISABLED)
		return -EBADFD;
	if (io_msg_need_remote(target_ctx))
		return io_msg_data_remote(target_ctx, msg);
	ret = io_msg_ring_cqe_flags(target_ctx, msg, &flags);
	if (ret)
		return ret;
	ret = -EOVERFLOW;
	if (target_ctx->flags & IORING_SETUP_IOPOLL) {
		if (unlikely(io_lock_external_ctx(target_ctx, issue_flags)))
			return -EAGAIN;
	}
	if (io_post_aux_cqe(target_ctx, msg->user_data, msg->len, flags))
		ret = 0;
	if (target_ctx->flags & IORING_SETUP_IOPOLL)
		io_double_unlock_ctx(target_ctx);
	return ret;
```

```c
static void io_msg_remote_post(struct io_ring_ctx *ctx, struct io_kiocb *req,
			      int res, u32 cflags, u64 user_data)
{
	req->opcode = IORING_OP_NOP;
	req->cqe.user_data = user_data;
	io_req_set_res(req, res, cflags);
	percpu_ref_get(&ctx->refs);
	req->ctx = ctx;
	req->tctx = NULL;
	req->io_task_work.func = io_msg_tw_complete;
	io_req_task_work_add_remote(req, IOU_F_TWQ_LAZY_WAKE);
}
```

`io_msg_ring_cqe_flags()`(`:96`)处理 `FLAGS_PASS`:透传 `cqe_flags`,但带 `IORING_CQE_F_32` 而目标不是 `CQE32`/`CQE_MIXED` → `-EINVAL`。IOPOLL 目标要拿它的 `uring_lock`——`io_uring/io_uring.c:995` 的注释写明 "IOPOLL protects with uring_lock";`io_lock_external_ctx()`(`io_uring/msg_ring.c:40(io_lock_external_ctx)`)在自己已持 `uring_lock` 时只 `mutex_trylock()`,失败返回 `-EAGAIN`,由 `io_msg_ring()` 原样上抛,io-wq 重试时以 `IO_URING_F_UNLOCKED` 阻塞加锁(避免两个 ring 的锁序死锁)。远程投递时 `io_msg_data_remote()`(`:113`)从 `req_cachep` 分配伪请求后调 `io_msg_remote_post()`,`io_req_task_work_add_remote()`(`io_uring/tw.c:273(io_req_task_work_add_remote)`)把它推进目标的 `work_list`;目标提交者运行 `io_msg_tw_complete()`(`:73`)时 `io_add_aux_cqe()`(`io_uring/io_uring.c:911(io_add_aux_cqe)`,要求 `uring_lock` + 无锁 CQ)投递,然后 `kfree_rcu()` 释放伪请求——这就是 `io_kiocb` 的 `rcu_head` 与 `hash_node` 共用 union 的原因(03)。`io_uring_sync_msg_ring()`(`io_uring/msg_ring.c:335(io_uring_sync_msg_ring)`)供 `IORING_REGISTER_SEND_MSG_RING` 使用:只接受 `IORING_MSG_DATA`,用 `CLASS(fd, f)` 取 `sqe->fd` 的目标 ring(`io_uring_register_send_msg_ring()` 已检查 `sqe->flags == 0`、opcode 与任务限制/BPF filter)后调 `__io_msg_ring_data(..., IO_URING_F_UNLOCKED)`。

### 4.18 `io_uring/msg_ring.c:254(io_msg_send_fd)` / `:196(io_msg_install_complete)` —— fd 消息

```c
	if (msg->len)
		return -EINVAL;
	if (target_ctx == ctx)
		return -EINVAL;
	if (smp_load_acquire(&target_ctx->flags) & IORING_SETUP_R_DISABLED)
		return -EBADFD;
	if (!msg->src_file) {
		int ret = io_msg_grab_file(req, issue_flags);
		if (unlikely(ret))
			return ret;
	}
	if (io_msg_need_remote(target_ctx))
		return io_msg_fd_remote(req);
	return io_msg_install_complete(req, issue_flags);
```

```c
	if (unlikely(io_lock_external_ctx(target_ctx, issue_flags)))
		return -EAGAIN;
	ret = __io_fixed_fd_install(target_ctx, src_file, msg->dst_fd);
	if (ret < 0)
		goto out_unlock;
	msg->src_file = NULL;
	req->flags &= ~REQ_F_NEED_CLEANUP;
	if (msg->flags & IORING_MSG_RING_CQE_SKIP)
		goto out_unlock;
	if (!io_post_aux_cqe(target_ctx, msg->user_data, ret, 0))
		ret = -EOVERFLOW;
out_unlock:
	io_double_unlock_ctx(target_ctx);
	return ret;
```

`io_msg_grab_file()`(`io_uring/msg_ring.c:176(io_msg_grab_file)`)在源 ring 的 `uring_lock` 下 `io_rsrc_node_lookup()` + `io_slot_file()` + `get_file()`,并置 `REQ_F_NEED_CLEANUP`——若后续任何一步失败,`io_msg_ring_cleanup()`(`:57`)会 `fput(msg->src_file)`;`msg->src_file` 非空的情况是 `-EAGAIN` 重试。远程分支 `io_msg_fd_remote()`(`:241`)把 `msg->tw` 挂到 `ctx->submitter_task` 的 task_work 上(`task_work_add(..., TWA_SIGNAL)`),任务已退出则 `-EOWNERDEAD`;`io_msg_tw_fd_complete()`(`:228`)在目标提交者的 task_work 里以 `IO_URING_F_UNLOCKED` 调 `io_msg_install_complete()`,最后 `io_req_queue_tw_complete()` 把**源**请求的完成排回源任务。`__io_fixed_fd_install()`(`io_uring/filetable.c:90(__io_fixed_fd_install)`)返回槽位下标(`IORING_FILE_INDEX_ALLOC` 时)或 0;成功后文件所有权转给目标,源请求不再清理。`-EOVERFLOW` 时文件已安装但目标没收到通知,注释提醒发送方必须再发一条消息。

## 5. 配置与开关

| Kconfig / 开关 | 位置 | 影响 |
| -------------- | ---- | ---- |
| `CONFIG_IO_URING` | `init/Kconfig:1965` | 默认 `y`;关闭后 `io_uring/cancel.c`、`waitid.c`、`msg_ring.c` 不编译,`io_uring_files_cancel()`/`io_uring_task_cancel()` 退化为空函数(`include/linux/io_uring.h:40`) |
| `CONFIG_FUTEX` | `init/Kconfig:1881` | 关闭后 `io_uring/futex.c` 不编译(`io_uring/Makefile:21`),三个 FUTEX opcode 的 prep 变成 `io_eopnotsupp_prep`(`io_uring/opdef.c:469`),`io_futex_cancel()`/`io_futex_remove_all()` 变为返回 0/false 的桩(`io_uring/futex.h:20`),ctx 中的 `futex_list`/`futex_cache` 字段不存在(`include/linux/io_uring_types.h:476`) |
| `CONFIG_FUTEX_PRIVATE_HASH` | `init/Kconfig:1896` | 关闭后 `futex_hash_allocate_default()` 为内联 0(`include/linux/futex.h:89`),`io_futex_prep_private()` 只剩 `io_req_track_inflight()` |
| `CONFIG_COMPAT` | — | `io_is_compat()`(`io_uring/io_uring.h:267`)为真时 WAITID 用 `io_waitid_compat_copy_si()`(`io_uring/waitid.c:43`)写 `compat_siginfo` |
| `IORING_SETUP_DEFER_TASKRUN` / `IORING_SETUP_IOPOLL` | `include/uapi/linux/io_uring.h:209` / `:174` | 前者置 `IO_RING_F_TASK_COMPLETE`(`io_uring/io_uring.c:3098`),决定 MSG_RING 是否走远程路径、退出循环是否设置 `cq_wait_nr`;后者使 MSG_RING 必须拿目标 `uring_lock`,并让 `io_uring_try_cancel_requests()` 在 `cancel_all` 时主动收割 `iopoll_list` |
| `kernel.io_uring_disabled` | `Documentation/admin-guide/sysctl/kernel.rst` | 与 01 相同,间接决定是否存在可取消的 ring |

tracepoint:`include/trace/events/io_uring.h` 中**没有**取消专用事件(`rg -i cancel` 只命中 `io_uring_fail_link` 的注释)。可用来观察本篇流程的间接事件:

| tracepoint | 位置 | 触发点 | 用途 |
| ---------- | ---- | ------ | ---- |
| `io_uring_fail_link` | `:283` | 链接链因取消/超时失败时 | linked timeout 触发或取消导致整链失败 |
| `io_uring_req_failed` | `:490` | `io_submit_fail_init()` | 取消请求自身的 SQE 非法(标志位、opcode 越界) |
| `io_uring_register` | `:69` | `io_uring_register()` 返回前 | `IORING_REGISTER_SYNC_CANCEL`/`SEND_MSG_RING` 的 opcode 与返回值 |
| `io_uring_complete` | `:321` | `io_fill_cqe_req()`/`io_fill_cqe_aux()` | 目标请求的 `-ECANCELED` CQE 与 MSG_RING 投递的 aux CQE |
| `io_uring_task_work_run` / `io_uring_local_work_run` | `:601` / `:653` | task_work 批次 | 取消回调的 task_work 何时真正执行 |
| `io_uring_poll_arm` / `io_uring_defer` | `:408` / `:184` | 武装 poll / drain 延迟 | 哪些请求进入了 `cancel_table`/`defer_list` |

## 6. 与其他模块的交互

- **请求生命周期(03)与 opdef(04)**:`io_async_cancel`/`io_waitid`/`io_futex_*`/`io_msg_ring` 都通过 `io_issue_defs[]` 分派;取消请求自己也是普通请求,`cancel_seq_set` 在 `io_init_req()` 清零;`IOU_ISSUE_SKIP_COMPLETE` 的语义见 03。
- **io-wq(05)**:`io_wq_cancel_cb()` 的 pending/running 两步在 05 §3.7;本篇只关心三个匹配器(`io_cancel_cb`、`io_cancel_task_cb`、`io_cancel_ctx_cb`)与 `IO_WQ_WORK_CANCEL` 的消费者(`io_wq_cancel_seen()`、`io_wq_submit_work()` 的失败分支)。
- **poll / timeout(13)**:`io_poll_cancel()`(`io_uring/poll.c:895(io_poll_cancel)`)、`io_poll_remove_all()`(`:768`)、`io_poll_cancel_all()` 的批量语义、`io_timeout_cancel()`、`io_kill_timeouts()` 的内部归 13;本篇提供它们共用的 `io_cancel_req_match()`、`io_cancel_match_sequence()`、`io_cancel_remove*()`、`io_match_task_safe()`。
- **task_work(15)**:`io_req_task_work_add()`/`__io_req_task_work_add()`(带 `IOU_F_TWQ_IN_WAKE`)、`io_req_task_work_add_remote()`、`io_tw_lock()`、`io_req_task_complete()`、`io_req_queue_tw_complete()`、`tw.cancel`;WAITID/FUTEX/MSG_RING 的完成全部经由它们。
- **注册资源(07)与 register(17)**:fixed file 查找 `io_file_get_fixed()`/`io_rsrc_node_lookup()`/`io_slot_file()`,文件表安装 `__io_fixed_fd_install()`,归 07;`IORING_REGISTER_SYNC_CANCEL`、`IORING_REGISTER_SEND_MSG_RING` 的注册命令总览与 blind 路径归 17;ring 退出时 `io_ring_exit_work()` 的完整流程归 01。
- **futex 核心**(`kernel/futex/`):`futex_wait_setup()`、`futex_wait_multiple_setup()`、`futex_unqueue()`/`futex_unqueue_multiple()`、`futex_wake()`、`__futex_wake_mark()`、`futex_parse_waitv()`、`futex_hash_allocate_default()`,哈希桶与 `futex_q` 的数据结构见 [53-futex.md](../sync/53-futex.md);futex2 的 uAPI 文档 `Documentation/userspace-api/futex2.rst`。
- **进程退出与 wait**:`do_exit()` 的 `io_uring_files_cancel()` 位置、`exit_notify()` → `__wake_up_parent()`、`do_wait()`/`__do_wait()`、`release_task()` 见 [04-process.md](../process/04-process.md);`siginfo` 布局见 [58-signal.md](../process/58-signal.md);等待队列回调与 `add_wait_queue()`/`prepare_to_wait()` 的语义见 [49-wait-queue.md](../sync/49-wait-queue.md)。
- **文件**:`fget()`/`fput()`、`get_file()`、`FMODE_PATH` 文件不能安装为 fixed file,见 [17-vfs-file.md](../vfs/17-vfs-file.md)。

### 6.1 本系列文档索引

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
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring(本篇) |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- 本树的 `Documentation/` 下没有 `io_uring/` 子目录(`ls` 核实),取消、WAITID、FUTEX、MSG_RING 的行为描述全部以源码与源码注释为依据。
- `Documentation/userspace-api/futex2.rst` —— futex2 标志(`FUTEX2_PRIVATE`/`SIZE`/`NUMBER` 等)与 `futex_waitv()` 的 uAPI,`IORING_OP_FUTEX_*` 的 SQE 字段语义与之对齐。
- `Documentation/locking/pi-futex.rst`、`Documentation/locking/robust-futexes.rst` —— PI 与 robust futex 背景;io_uring 的 FUTEX_WAIT 不支持 PI(`__futex_wake_mark()` 对 `pi_state` 直接 `WARN`)。
- `Documentation/admin-guide/sysctl/kernel.rst` —— `io_uring_disabled`、`io_uring_group`。
- `include/uapi/linux/io_uring.h` —— `IORING_OP_ASYNC_CANCEL`/`WAITID`/`FUTEX_*`/`MSG_RING` 的枚举、`IORING_ASYNC_CANCEL_*`、`IORING_MSG_*`、`struct io_uring_sync_cancel_reg`、`IORING_REGISTER_SYNC_CANCEL`/`SEND_MSG_RING`。
- 相关文档(本系列):[00-io-uring-overview.md](./00-io-uring-overview.md)、[01-io-uring-setup.md](./01-io-uring-setup.md)、[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)、[03-io-uring-request.md](./03-io-uring-request.md)、[04-io-uring-opdef.md](./04-io-uring-opdef.md)、[05-io-uring-io-wq.md](./05-io-uring-io-wq.md)、[07-io-uring-rsrc.md](./07-io-uring-rsrc.md)、[13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md)、[17-io-uring-misc.md](./17-io-uring-misc.md)
- 跨目录:[53-futex.md](../sync/53-futex.md)、[04-process.md](../process/04-process.md)、[58-signal.md](../process/58-signal.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[17-vfs-file.md](../vfs/17-vfs-file.md)
