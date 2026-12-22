# 00 io_uring 整体架构

> **对应源码**:`io_uring/`(`io_uring.c`、`io_uring.h`、`opdef.c`、`register.c`、`memmap.c`、`tw.c`、`tctx.c`、`io-wq.c`、`sqpoll.c`、`wait.c`、`rsrc.c`、`kbuf.c`、`rw.c`、`net.c`、`poll.c`、`timeout.c`、`cancel.c` 等)、`include/linux/io_uring_types.h`、`include/linux/io_uring.h`、`include/linux/io_uring/cmd.h`、`include/uapi/linux/io_uring.h`、`include/trace/events/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 要解决的问题是:**让应用与内核用两块共享内存环 —— SQ ring(submission queue,提交队列)与 CQ ring(completion queue,完成队列)—— 批量地交换异步 I/O 请求和完成事件,而不再为每个请求付一次系统调用的代价**。应用把 `struct io_uring_sqe`(64 字节)写进 SQ、推进 `sq.tail`;内核取走后把它变成内部的 `struct io_kiocb`,按操作码(opcode)分发给 VFS、块层、网络协议栈或驱动的 `->uring_cmd`,完成时把 `struct io_uring_cqe` 写进 CQ、推进 `cq.tail`;整个过程只需要 `io_uring_setup(2)` 建一次 ring、`io_uring_enter(2)` 提交/收割、`io_uring_register(2)` 注册资源与调整参数三个系统调用。

Linux 把这套东西放在 `io_uring/` 下:约 2.58 万行 C 代码(不含头文件),加上 `include/linux/io_uring_types.h`(851 行,核心结构体)、`include/uapi/linux/io_uring.h`(1065 行,用户态 ABI)、`include/linux/io_uring/cmd.h`(驱动侧 `uring_cmd` API)。它在内核中的位置是:

- **向上**:三个系统调用 `io_uring_setup()`/`io_uring_enter()`/`io_uring_register()`(`io_uring/io_uring.c:3246`、`:2694`、`io_uring/register.c:1102`),一个可 `mmap(2)` 的匿名文件(`io_uring_fops`,`io_uring/io_uring.c:2807`),以及 `/proc/<pid>/fdinfo/<fd>` 的观测输出;
- **向下**:VFS 的 `->read_iter`/`->write_iter`/`->poll`/`->uring_cmd`,块层的 `bio_poll()`(IOPOLL),网络协议栈的 `sock_sendmsg()`/`sock_recvmsg()`/`tcp_read_sock()`,以及 page_pool 的 memory provider 接口(零拷贝接收);
- **横向**:每个任务一份的 `struct io_uring_task`(经 `current->io_uring` 访问)、内核的 `task_work`(任务工作队列)机制、自带的 io-wq 线程池、可选的 SQPOLL 内核线程、hrtimer、eventfd、cBPF/eBPF 过滤器与 struct_ops。

本篇是 `docs/io_uring/` 系列的总览:给出分层结构、贯穿提交与完成的两条主干路径、核心对象与所有权关系、提交/完成路径上的检查点、执行模型(IOPOLL/SQPOLL/DEFER_TASKRUN)的组合、控制面、目录地图,以及各子模块的索引;每个子模块的细节在 01–17 篇展开。

### 1.1 分层架构

```mermaid
flowchart TD
    U["用户态应用 / liburing<br/>io_uring_setup / io_uring_enter / io_uring_register / mmap"]
    S["系统调用入口层 io_uring/io_uring.c、register.c<br/>io_uring_create、io_uring_enter、__io_uring_register<br/>io_uring_fops、fdinfo"]
    R["共享环与提交/完成核心 io_uring/io_uring.c、io_uring.h、wait.c、memmap.c<br/>io_rings / io_uring_sqe / io_uring_cqe / struct io_cqe<br/>io_submit_sqes、io_init_req、CQE 填充与溢出、io_cqring_wait"]
    Q["请求与执行模型 io_uring/io_uring.c、tw.c、tctx.c、io-wq.c、sqpoll.c<br/>io_kiocb、链接、drain、task_work、io_uring_task、io-wq、SQPOLL"]
    O["操作码层 opdef.c + 各 op 实现文件<br/>io_issue_defs[] / io_cold_defs[]:rw.c、fs.c、openclose.c、net.c、poll.c、timeout.c、cancel.c、uring_cmd.c ..."]
    X["资源与缓冲 rsrc.c、filetable.c、kbuf.c<br/>fixed files / fixed buffers / provided buffers / pbuf ring"]
    C["横切:cancel.c(取消)、napi.c(忙轮询)、bpf_filter.c + bpf-ops.c + loop.c(BPF)、zcrx.c(零拷贝接收)、query.c、alloc_cache.c"]
    V["下游子系统:VFS(iov_iter/kiocb/poll)、块层(bio_poll)、网络协议栈(sock_sendmsg/tcp_read_sock)<br/>驱动 f_op->uring_cmd(NVMe/FUSE/ublk/socket)、page_pool memory provider、kernel/futex、kernel/exit(waitid)"]
    U --> S --> R --> Q --> O
    O --> V
    X -.-> O
    C -.-> Q
    C -.-> O
    R -.-> X
```

| 层 | 职责 | 代表文件 | 本系列文档 |
| -- | ---- | -------- | ---------- |
| 系统调用入口与 ring 生命周期 | `io_uring_setup(2)` 的参数校验、`io_ring_ctx` 与共享内存的创建、匿名 fd、`mmap` 布局、关闭时的取消/等待/释放;`io_uring_register(2)` 框架与 ring 本体相关命令 | `io_uring/io_uring.c`、`io_uring/memmap.c`、`io_uring/register.c` | [01-io-uring-setup.md](./01-io-uring-setup.md) |
| 共享环与提交/完成主干 | `io_rings` 的所有权与内存序、`io_uring_enter(2)` 三分支、`io_submit_sqes()` 骨架、CQE 填充/批量发布/溢出、`io_cqring_wait()` 等待循环、`IORING_ENTER_*` 参数 | `io_uring/io_uring.c`、`io_uring/io_uring.h`、`io_uring/wait.c` | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) |
| 请求与链接 | `io_kiocb` 的分配/初始化/发起/异步执行/完成/释放,link/hardlink/drain,`REQ_F_*` 标志 | `io_uring/io_uring.c`、`io_uring/refs.h`、`io_uring/alloc_cache.h` | [03-io-uring-request.md](./03-io-uring-request.md) |
| 操作码注册表 | `io_issue_defs[]`/`io_cold_defs[]` 的属性位与回调,65 个 `IORING_OP_*` 全景 | `io_uring/opdef.c`、`io_uring/nop.c` | [04-io-uring-opdef.md](./04-io-uring-opdef.md) |
| 异步执行引擎 | io-wq 线程池(bound/unbound worker、hash 串行、数量调节、取消、亲和性) | `io_uring/io-wq.c`、`io_uring/slist.h` | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) |
| 内核侧驱动 | SQPOLL 内核线程与 NAPI 忙轮询 | `io_uring/sqpoll.c`、`io_uring/napi.c` | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) |
| 注册资源 | fixed files(位图表、`io_rsrc_node`)与 fixed buffers(pin 页、bvec、记账、clone) | `io_uring/rsrc.c`、`io_uring/filetable.c` | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) |
| provided buffers | legacy 链表与 pbuf ring、`IOSQE_BUFFER_SELECT` 的选择/消费/回收/增量消费 | `io_uring/kbuf.c` | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) |
| 文件读写与 IOPOLL | READ/WRITE 家族、短读/重试、`bio_poll` 轮询完成、HYBRID_IOPOLL、splice/tee、fsync/fallocate/advise | `io_uring/rw.c`、`io_uring/splice.c`、`io_uring/sync.c`、`io_uring/advise.c` | [09-io-uring-rw.md](./09-io-uring-rw.md) |
| 文件系统类操作与 passthrough | open/close/fixed fd 安装、rename/unlink/mkdir/symlink/link、statx/xattr/truncate、`IORING_OP_URING_CMD` 与驱动侧 API、mock_file | `io_uring/openclose.c`、`io_uring/fs.c`、`io_uring/uring_cmd.c`、`include/linux/io_uring/cmd.h`、`io_uring/mock_file.c` | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) |
| 网络操作 | send/recv 家族、multishot、bundle、SEND_ZC 与 notif、accept/connect/socket/bind/listen/shutdown、socket 上的 uring_cmd | `io_uring/net.c`、`io_uring/notif.c`、`io_uring/cmd_net.c` | [11-io-uring-net.md](./11-io-uring-net.md) |
| 零拷贝接收 | area/`net_iov`/page_pool 钩子、rbuf ring、refill queue、收包路径 | `io_uring/zcrx.c` | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) |
| 等事件 | POLL_ADD/REMOVE、armed poll、epoll、TIMEOUT/LINK_TIMEOUT、eventfd、时钟 | `io_uring/poll.c`、`io_uring/epoll.c`、`io_uring/timeout.c`、`io_uring/eventfd.c` | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) |
| 取消与等待类 op | ASYNC_CANCEL/SYNC_CANCEL/退出时全量取消、`cancel_seq`、WAITID、FUTEX、MSG_RING | `io_uring/cancel.c`、`io_uring/waitid.c`、`io_uring/futex.c`、`io_uring/msg_ring.c` | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) |
| 任务上下文与 task_work | `io_uring_task`、fork/exit 钩子、普通/本地两条 task_work 队列、IPI 策略、惰性唤醒、fallback | `io_uring/tw.c`、`io_uring/mpscq.h`、`io_uring/tctx.c` | [15-io-uring-task-work.md](./15-io-uring-task-work.md) |
| BPF 扩展 | SQE 的 cBPF 过滤器、驱动 `io_uring_enter` 内部循环的 struct_ops | `io_uring/bpf_filter.c`、`io_uring/bpf-ops.c`、`io_uring/loop.c` | [16-io-uring-bpf.md](./16-io-uring-bpf.md) |
| 控制面与辅助设施 | `io_uring_register(2)` 命令总表、fdinfo、alloc_cache、slist、QUERY、ring fd 的 poll、tracepoint | `io_uring/register.c`、`io_uring/fdinfo.c`、`io_uring/alloc_cache.c`、`io_uring/query.c` | [17-io-uring-misc.md](./17-io-uring-misc.md) |

**一个贯穿 io_uring 的约定**:用户态只认 SQ/CQ 两条环和 `io_uring_sqe`/`io_uring_cqe` 两个 64 字节结构;内核内部只认 `struct io_kiocb` 这一个对象 —— 每个 opcode 的私有数据以 union 的方式覆盖在 `io_kiocb.cmd`(`struct io_cmd_data`,`include/linux/io_uring_types.h:745`)上,用 `io_kiocb_to_cmd()` 取回;所有横切功能(链接、drain、poll、超时、取消、资源引用、缓冲区选择、BPF 过滤)都是在这个对象上挂字段、在提交/发起/完成的固定检查点插钩子,而不是各自另起一条路径。这是 io_uring 能用一套核心代码同时服务 65 个 opcode、又能按 Kconfig 裁剪的根本原因。

### 1.2 一次 READ 的两条旅程

以一个普通文件上的 `IORING_OP_READ`(非 IOPOLL、非 SQPOLL、应用自己提交)为例。**提交方向(应用 → 文件系统)**:

```text
io_uring_enter(fd, to_submit, min_complete, flags, argp, argsz)     io_uring/io_uring.c:2694(SYSCALL_DEFINE6)
  ├─ io_uring_ctx_get_file()                 :2665   fget(fd) 或 IORING_ENTER_REGISTERED_RING 的 registered_rings[]
  ├─ [已安装 BPF loop_ops] io_run_loop()     :2717 → io_uring/loop.c:75(io_run_loop)           ← 16 篇
  ├─ [SQPOLL] 唤醒 SQ 线程 / io_sqpoll_wait_sq(),ret = to_submit   :2728–2737                   ← 06 篇
  ├─ io_uring_add_tctx_node()                :2740 → io_uring/tctx.c:145                        ← 15 篇
  └─ mutex_lock(&ctx->uring_lock); io_submit_sqes()   :2745 → :2108
       ├─ io_get_task_refs()                 io_uring/io_uring.h:573   批量取 task 引用
       ├─ io_submit_state_start()            :2042                    准备 plug
       ├─ do { io_alloc_req()                io_uring/io_uring.h:598   从缓存/slab 取 io_kiocb
       │      io_get_sqe()                   :2076                    sq_array 校验,sq_dropped 计数
       │      io_submit_sqe()                :1968
       │        ├─ io_init_req()             :1805   opcode/flags/限制/ioprio/personality → def->prep   ← 03/04 篇
       │        ├─ io_uring_run_bpf_filters()                                             ← 16 篇
       │        ├─ 链接组装(submit_state.link)→ io_queue_sqe_fallback()                        ← 03 篇
       │        └─ io_queue_sqe()            :1742
       │             └─ io_issue_sqe()       :1490 → __io_issue_sqe() :1457 → io_issue_defs[op].issue
       │                  ├─ 返回 IOU_COMPLETE → io_req_complete_defer()   io_uring/io_uring.h:554
       │                  └─ 返回 -EAGAIN     → io_queue_async()  :1717
       │                       ├─ IO_APOLL_READY    → io_req_task_queue()           排回本任务发起
       │                       ├─ IO_APOLL_OK       → io_arm_poll_handler()  io_uring/poll.c:739   ← 13 篇
       │                       └─ IO_APOLL_ABORTED  → io_queue_iowq()  :437
       │                                               └─ io_wq_enqueue()  io_uring/io-wq.c:1144  ← 05 篇
       │      io_wq worker:io_wq_submit_work()  :1575 → io_issue_sqe(IO_URING_F_IOWQ) → io_read()  io_uring/rw.c:1011
       │      } while (--left)
       ├─ io_submit_state_end()               :2027 → __io_submit_flush_completions()  :1221
       └─ io_commit_sqring()                  :2052   smp_store_release(&rings->sq.head, cached_sq_head)
  └─ [IORING_ENTER_GETEVENTS] io_cqring_wait()  io_uring/wait.c:207(或 IOPOLL:io_iopoll_check()  :1298)
```

**完成方向(设备/协议栈 → 应用)**,io-wq worker 提交的 bio 在设备中断后完成,`bio_endio()` 调用 `kiocb->ki_complete`:

```text
设备 IRQ / softirq → bio_endio() → ki_complete = io_complete_rw()      io_uring/rw.c:580
  └─ req->io_task_work.func = io_req_rw_complete;__io_req_task_work_add(req, IOU_F_TWQ_LAZY_WAKE)
       ├─ [DEFER_TASKRUN] io_req_local_work_add()   io_uring/tw.c:182  → ctx->work_list,唤醒 submitter_task
       └─ [普通]         io_req_normal_work_add()   :242  → tctx->task_list;task_work_add(notify_method)→ 信号/IPI
提交者任务再次进入内核(io_uring_enter/io_cqring_wait 中的 io_run_task_work(),或返回用户态前的 task_work)
  └─ tctx_task_work()  io_uring/tw.c:127 → tctx_task_work_run()  :63
       ├─ mpscq_pop(&tctx->task_list)      按请求所属 ctx 分组,持 ctx->uring_lock
       └─ io_req_rw_complete()  io_uring/rw.c:567 → io_req_task_complete()  io_uring/io_uring.c:1366
            └─ io_req_complete_defer()     io_uring/io_uring.h:554   挂到 submit_state.compl_reqs
       ctx_flush_and_put()  io_uring/tw.c:19 → __io_submit_flush_completions()  io_uring/io_uring.c:1221
            ├─ io_fill_cqe_req()           io_uring/io_uring.h:320 → io_get_cqe()  :305   写 cqes[tail]
            ├─ __io_cq_unlock_post()       io_uring/io_uring.c:553 → io_commit_cqring()  io_uring/io_uring.h:478
            │     └─ io_cqring_wake()      io_uring/io_uring.h:502 → io_eventfd_signal()  io_uring/eventfd.c:76
            │                                 wake_up(&ctx->cq_wait) → io_wake_function()  io_uring/wait.c:19
            ├─ 链接推进:io_queue_next()   io_uring/io_uring.c:1138 → io_req_find_next()  :1086     ← 03 篇
            └─ io_free_batch_list()        :1158 → io_clean_op()  :312 → 放回文件/任务引用、请求缓存
io_cqring_wait():io_should_wake()  io_uring/io_uring.h:154 为真 → 返回用户态,应用读 cqes[head] 并推进 head
```

两条路径上的每一站都对应本系列的一篇文档;上面括号里的"文件:行号(函数)"都用 `rg -n` 核实过,可直接作为阅读入口。注意两条不变量:(1)**除 io-wq 的直接完成路径 `io_req_complete_post()`**(`io_uring/io_uring.c:981`)外,所有 CQE 都在提交者任务(或 SQPOLL 线程)的 task_work 中批量投递;(2)提交者持 `ctx->uring_lock` 的期间,完成只是被挂到 `submit_state.compl_reqs`,真正的 CQE 写入统一发生在 `__io_submit_flush_completions()`。

### 1.3 核心对象一览

| 对象 | 定义位置 | 一句话职责 | 详见 |
| ---- | -------- | ---------- | ---- |
| `struct io_ring_ctx` | `include/linux/io_uring_types.h:334(io_ring_ctx)` | 一个 ring:`flags`/`int_flags`、`rings`、`sq_sqes`/`sq_array`、`uring_lock`、`submit_state`、CQ 缓存、`work_list`(本地 task_work)、`timeout_list`、`file_table`/`buf_table`、`io_bl_xa`、`cancel_table`、`sq_data`、三个 `io_mapped_region`、`exit_work` | 01 |
| `struct io_uring_task` | `include/linux/io_uring_types.h:142(io_uring_task)` | 每任务上下文(`current->io_uring`):`io_wq`、`task_list`/`task_work`、`cached_refs`、`registered_rings[]`、`inflight`、`fallback_work` | 15 |
| `struct io_rings` | `include/linux/io_uring_types.h:193(io_rings)` | 与应用共享的环头部:`sq.head/tail`、`cq.head/tail`、mask/entries、`sq_dropped`、`sq_flags`/`cq_flags`、`cq_overflow`、`cqes[]` | 02 |
| `struct io_uring_sqe` / `io_uring_cqe` | `include/uapi/linux/io_uring.h:32(io_uring_sqe)` / `:500(io_uring_cqe)` | 用户态 ABI:64 字节的提交项与完成项;`IORING_SETUP_SQE128/CQE32` 时为 128/32 字节 | 02 |
| `struct io_kiocb` | `include/linux/io_uring_types.h:765(io_kiocb)` | 一个请求:`file`/`cmd`(union)、`opcode`、`flags`(`io_req_flags_t`)、`cqe`(`struct io_cqe`)、`ctx`/`tctx`、`refs`、`io_task_work`、`link`、`creds`、`work`(io-wq)、`big_cqe` | 03 |
| `struct io_cqe` | `include/linux/io_uring_types.h:731(io_cqe)` | 内核内的"待投递 CQE":`user_data`、`res`、`flags`/`fd` union | 02 |
| `struct io_issue_def` / `io_cold_def` | `io_uring/opdef.h:5(io_issue_def)` / `:48(io_cold_def)` | opcode 的热表(属性位 + `prep`/`issue`)与冷表(`name`/`sqe_copy`/`cleanup`/`fail`) | 04 |
| `struct io_wq` / `io_wq_acct` / `io_worker` | `io_uring/io-wq.c:120(io_wq)` 等 | 每任务线程池、bound/unbound 账本、worker | 05 |
| `struct io_sq_data` | `io_uring/sqpoll.h:3(io_sq_data)` | SQPOLL 线程及其服务的多个 ctx | 06 |
| `struct io_rsrc_node` / `io_rsrc_data` / `io_file_table` | `io_uring/rsrc.h:17(io_rsrc_node)`、`include/linux/io_uring_types.h:91(io_rsrc_data)` / `:96(io_file_table)` | 注册资源节点(fixed file/buffer)、资源表、带位图的文件表 | 07 |
| `struct io_mapped_ubuf` / `iou_vec` | `io_uring/rsrc.h:32(io_mapped_ubuf)`、`include/linux/io_uring_types.h:173(iou_vec)` | 注册缓冲区的 bvec 与向量 | 07 |
| `struct io_buffer_list` / `io_br_sel` | `io_uring/kbuf.h:15(io_buffer_list)`、`include/linux/io_uring_types.h:121(io_br_sel)` | 一个 buffer group(legacy 链表或 pbuf ring);选择结果 | 08 |
| `struct io_mapped_region` | `include/linux/io_uring_types.h:111(io_mapped_region)` | 一块可 mmap 的页(ring、SQE、pbuf ring、zcrx 区域、参数区) | 01 |
| `struct io_task_work` / `io_tw_req` / `io_tw_token_t` | `include/linux/io_uring_types.h:726(io_task_work)`、`:720(io_tw_req)`、`:572(io_tw_state)` | 请求上的 task_work 节点、回调参数、持有 `uring_lock` 的令牌 | 15 |
| `struct mpscq` | `include/linux/io_uring_types.h:79(mpscq)` | 多生产者单消费者无锁队列(`tctx->task_list`、`ctx->work_list`) | 15 |
| `struct io_async_rw` / `io_async_msghdr` | `io_uring/rw.h:12(io_async_rw)`、`io_uring/net.h:8(io_async_msghdr)` | 读写/网络 op 的 `async_data` | 09/11 |
| `struct io_poll` / `async_poll` / `io_timeout_data` | `io_uring/poll.h:13(io_poll)`、`:21(async_poll)`、`io_uring/timeout.h` | poll 与 timeout 的私有数据 | 13 |
| `struct io_cancel_data` | `io_uring/cancel.h:7(io_cancel_data)` | 取消请求的匹配键(`user_data`/`fd`/`opcode`/flags) | 14 |
| `struct io_uring_cmd` | `include/linux/io_uring/cmd.h:14(io_uring_cmd)` | `IORING_OP_URING_CMD` 传给驱动的命令载体(pdu、`cmd_op`、flags) | 10 |
| `struct io_zcrx_ifq` / `io_zcrx_area` | `io_uring/zcrx.h:60(io_zcrx_ifq)` / `:31(io_zcrx_area)` | 零拷贝接收的网卡队列对象与用户内存区 | 12 |
| `struct io_restriction` / `io_bpf_filters` | `include/linux/io_uring_types.h:272(io_restriction)` | opcode/注册命令限制位图与 BPF 过滤器集合(每 ring 与每任务各一份) | 01/16 |

### 1.4 v7.3.9 与"教科书内核"的命名差异

本仓库的 v7.3.9 相比常见的 5.15/6.x 资料有不少改名和重组。读源码时若按旧名 `rg` 不到,先查下面这张表(本篇只给结论,细节与源码依据见对应篇章;"旧名"一列来自常见资料,未在旧版源码树逐一核对):

| 旧名/旧说法 | v7.3.9 实际情况 | 所在篇 |
| ----------- | --------------- | ------ |
| `io_op_defs[]` / `struct io_op_def` | 拆成两张表:`io_issue_defs[]`(`struct io_issue_def`:属性位 + `prep`/`issue`/`filter_populate`)与 `io_cold_defs[]`(`struct io_cold_def`:`name`/`sqe_copy`/`cleanup`/`fail`),见 `io_uring/opdef.h:5`、`:48` | 04 |
| 回调 `int (*issue)(req, issue_flags)` 返回 0 表示完成 | op 的 `issue()` 返回 `IOU_COMPLETE`(交由核心投递 CQE)或 `IOU_ISSUE_SKIP_COMPLETE`(op 自己完成/异步等待),`io_issue_sqe()` 据此分流(`io_uring/io_uring.c:1490`) | 03 |
| `io_fill_cqe_req(ctx, req, res, cflags)` 四参数 | 请求内嵌 `struct io_cqe`,三参数 `io_fill_cqe_req(ctx, req)` 直接 `memcpy`;multishot 用 `io_req_post_cqe()`(`io_uring/io_uring.c:928`)、无 `io_kiocb` 的 CQE 用 `io_post_aux_cqe()`(`:892`) | 02 |
| task_work 回调 `(struct io_kiocb *, bool *locked)` | `(struct io_tw_req, io_tw_token_t tw)`:tw 是 `struct io_tw_state { bool cancel; }`,令牌本身表示"已持 `uring_lock`"(`io_tw_lock()`,`io_uring/tw.h:101`) | 15 |
| `io_run_task_work(&ctx, &locked)` | `io_run_task_work()`(`io_uring/tw.h:53`)+ 本地队列 `io_run_local_work()`/`io_run_local_work_locked()`(`io_uring/tw.c:388`/`:378`) | 15 |
| `ctx->check_cq` 的 `IO_CHECK_CQ_OVERFLOW`/`IO_CHECK_CQ_DROPPED` 布尔 | 位图 `IO_CHECK_CQ_OVERFLOW_BIT`/`IO_CHECK_CQ_DROPPED_BIT`(`io_uring/io_uring.h:641`),新增 `cq_wait_nr` 惰性唤醒计数 | 02/15 |
| `struct io_poll_iocb` | `struct io_poll`(`io_uring/poll.h:13`),multishot poll 走 `io_poll_check_events()`(`io_uring/poll.c:254`) | 13 |
| `io_rsrc_ref` / `io_rsrc_ref_quiesce()` 惰性切换 | 已不存在:`struct io_rsrc_data` 只有 `nr`/`nodes`,释放靠纯引用计数 + tag CQE(`io_uring/rsrc.c:600(io_free_rsrc_node)`) | 07 |
| `io_mem_alloc()` / `io_mem_free()` | 统一为 `struct io_mapped_region` + `io_create_region()`/`io_free_region()`(`io_uring/memmap.c:215`/`:106`),支持 `IORING_SETUP_NO_MMAP`、`IORING_REGISTER_MEM_REGION`、`RESIZE_RINGS` | 01 |
| `IORING_REGISTER_PBUF_RING` 只有 ring | 新增 `IORING_REGISTER_PBUF_STATUS`(`io_uring/kbuf.c:748`)与增量消费 `IORING_CQE_F_BUF_MORE` | 08 |
| 限制只能按 ring 注册 | 还有任务级:`current->io_uring_restrict`(`include/linux/sched.h:1213`),新 ring 创建时继承(`io_ctx_restriction_clone()`);`io_uring_register_blind()`(`io_uring/register.c:1079`)允许无 ring 注册 | 01/17 |
| 没有 SQ 重放 | `IORING_SETUP_SQ_REWIND`(`include/uapi/linux/io_uring.h:253`):每轮提交从 SQ 头部重放,配合 `IORING_SETUP_NO_SQARRAY` | 02 |
| SQE 只能 64 字节 | `IORING_SETUP_SQE128`/`SQE_MIXED`、`IORING_OP_NOP128`/`URING_CMD128` 占两格(`is_128` 属性位);`CQE32`/`CQE_MIXED` 同理(`struct io_big_cqe`) | 02/04 |
| `io_uring_register(2)` 只有 20 余个命令 | 38 个 opcode(0–37,`IORING_REGISTER_LAST`=38):新增 `PBUF_STATUS`、`CLONE_BUFFERS`、`SEND_MSG_RING`、`ZCRX_IFQ`/`ZCRX_CTRL`、`RESIZE_RINGS`、`MEM_REGION`、`QUERY`、`BPF_FILTER` 等 | 17 |
| 没有 BPF | cBPF SQE 过滤器(`IORING_REGISTER_BPF_FILTER`,`io_uring/bpf_filter.c`)与 struct_ops `io_uring_bpf_ops.loop_step`(`io_uring/bpf-ops.c`、`io_uring/loop.c`) | 16 |
| `IORING_OP_RECV_ZC`/zcrx 不存在 | `io_uring/zcrx.c`(1974 行):基于 page_pool memory provider 的零拷贝接收 | 12 |
| 没有 `URING_CMD` 的 cancel/multishot/128B | `cancelable_uring_cmd` 链表、`io_uring_cmd_post_mshot_cqe32()`、`URING_CMD128`(`io_uring/uring_cmd.c`) | 10 |
| 没有 `READV_FIXED`/`WRITEV_FIXED`、`PIPE`、`FIXED_FD_INSTALL`、`EPOLL_WAIT`、`BIND`/`LISTEN`、`FTRUNCATE`、`READ_MULTISHOT` | 均已存在,`enum io_uring_op` 共 65 项(`include/uapi/linux/io_uring.h:255`) | 04 |
| `io_wq_cancel_cb()` 取消 io-wq work | 新增 `cancel_seq` 序号去重:被取消的请求在 task_work 跑过前仍可能挂在 `cancel_table` 上,用 `req->cancel_seq_set` 与 `ctx->cancel_seq` 比对(`io_uring/cancel.c:39(io_cancel_req_match)`) | 14 |
| 测试只能靠真实设备 | `CONFIG_IO_URING_MOCK_FILE`:通过 uring_cmd 创建模拟延迟/支持注册缓冲的 mock file(`io_uring/mock_file.c`) | 10 |

## 2. 关键数据结构:io_uring 的"全局骨架"

### 2.1 对象所有权关系

| 关系 | 建立 | 拆除 | 备注 |
| ---- | ---- | ---- | ---- |
| `task_struct → io_uring_task` | 任务第一次 `io_uring_enter` 时 `io_uring_alloc_task_context()`(`io_uring/tctx.c:82`)懒创建,`current->io_uring` 指向它 | `__io_uring_free()`(`io_uring/tctx.c:72`),经 RCU 释放 | `io_uring_task` 与 task 同寿;fork 时不复制,只继承 `io_uring_restrict`(`__io_uring_fork()`,`:416`) |
| `io_uring_task → io_wq` | `io_init_wq_offload()`(`io_uring/tctx.c:16`)→ `io_wq_create()`(`io_uring/io-wq.c:1384`) | `io_wq_put_and_exit()`(`io_uring/io-wq.c:1555`) | 每任务一个线程池,多个 ring 共享;`IORING_SETUP_ATTACH_WQ` 共享的是 SQPOLL 线程而不是 io-wq |
| `io_uring_task ↔ io_ring_ctx` | `__io_uring_add_tctx_node()`(`io_uring/tctx.c:145`)把 `struct io_tctx_node` 同时挂到 `tctx->xa` 与 `ctx->tctx_list` | `io_uring_del_tctx_node()`(退出路径 `io_tctx_exit_cb`,`io_uring/io_uring.c:2391`) | 双向登记:按任务取消遍历 `xa`,按 ring 退出遍历 `tctx_list` |
| `file → io_ring_ctx` | `io_uring_get_file()`(`io_uring/io_uring.c:2890`)的 `anon_inode_create_getfile("[io_uring]", ...)`,`file->private_data = ctx` | `io_uring_release()`(`:2542`)→ `io_ring_ctx_wait_and_kill()`(`:2521`) | ctx 的生命线是 `percpu_ref refs`;`io_ring_exit_work()`(`:2409`)在 `iou_exit` 工作队列上等引用归零后 `io_ring_ctx_free()`(`:2250`) |
| `io_ring_ctx → io_rings / sq_sqes` | `io_allocate_scq_urings()`(`:2825`)建 `ring_region`/`sq_region` 两个 `io_mapped_region` | `io_rings_free()`(`:2164`) | 应用通过 `mmap` 偏移 `IORING_OFF_SQ_RING`/`CQ_RING`/`SQES` 看到同一块页;`IORING_SETUP_NO_MMAP` 时反过来 pin 用户的页 |
| `io_ring_ctx → io_kiocb` | `io_alloc_req()`(`io_uring/io_uring.h:598`):先取 `submit_state.free_list` 缓存,不够再从 `req_cachep` 批量分配 | `io_free_batch_list()`(`io_uring/io_uring.c:1158`)→ `io_clean_op()`(`:312`)→ 回缓存 | `req_cachep` 是 `SLAB_TYPESAFE_BY_RCU`(`io_uring_init()` 中的 `kmem_cache_create`,`:3358`),`cmd.data` 区域允许 usercopy |
| `io_kiocb → file` | `io_assign_file()`(`io_uring/io_uring.c:411`):普通 fd 走 `fget()`,fixed file 取 `file_table` 中的 `io_rsrc_node` | `io_put_file()`(`io_uring/io_uring.h:427`) | `REQ_F_FIXED_FILE` 决定是 `fput()` 还是放节点引用 |
| `io_kiocb → creds` | `io_init_req()` 中 `personality` 查 `ctx->personalities`,经 `security_uring_override_creds()` | `io_clean_op()` | 真正切换在 `__io_issue_sqe()`(`:1457`) |
| `io_kiocb → async_data` | op 在 prep/issue 期 `io_uring_alloc_async_data()`(`io_uring/io_uring.h:393`),从 `rw_cache`/`netmsg_cache`/`cmd_cache` 等 alloc_cache 取 | `io_clean_op()` | `REQ_F_ASYNC_DATA`;缓存按对象类型分,只清对象头部(`init_clear`) |
| `io_kiocb → 链` | `io_submit_sqe()` 把带 `IOSQE_IO_LINK`/`IO_HARDLINK` 的请求串成单链表 | `io_queue_next()`(`io_uring/io_uring.c:1138`)/`io_fail_links()`(`io_uring/timeout.c:227`) | 链必须在同一批提交内闭合,否则整链 `io_queue_sqe_fallback()` 交给 io-wq |
| `io_kiocb → task_work` | `io_req_task_work_add()`(`io_uring/tw.h:48`):push 到 `tctx->task_list` 或 `ctx->work_list` | `tctx_task_work_run()`(`io_uring/tw.c:63`)pop 后调用 `io_task_work.func` | 每请求一个 `io_task_work` 节点,复用 `comp_list`/`apoll_events` 之外的 union 槽位 |

### 2.2 `io_ring_ctx` 的 cacheline 分区与锁

`struct io_ring_ctx`(`include/linux/io_uring_types.h:334`)用若干 `____cacheline_aligned_in_smp` 的匿名结构体把字段按"谁在什么上下文访问"分区;配合的锁只有三把半:

| 分区 | 主要字段 | 谁访问 | 保护 |
| ---- | -------- | ------ | ---- |
| 只读热数据 | `flags`、`int_flags`、`submitter_task`、`rings`、`refs`、`clockid`、`notify_method`、`sq_thread_idle` | 所有路径 | 创建后只读(`int_flags` 的少数位用 `data_race`/原子更新) |
| 提交侧 | `uring_lock`、`sq_array`/`sq_sqes`/`cached_sq_head`、`iopoll_list`、`work_head`、`file_table`/`buf_table`、`submit_state`、`io_bl_xa`、`cancel_table`、各 alloc_cache | 提交者、`io_uring_register`、SQPOLL 线程 | `mutex uring_lock`(也是 `io_wq_submit_work` 等异步路径重新进入时用 `io_ring_submit_lock()` 获取的锁,`io_uring/io_uring.h:441`) |
| 完成侧 | `cqe_cached`/`cqe_sentinel`/`cached_cq_tail`、`cq_entries`、`io_ev_fd`、`cq_wait_arg` | 投递 CQE 的任务 | `completion_lock`(`io_cq_lock()`,`io_uring/io_uring.c:547`);`IO_RING_F_LOCKLESS_CQ` 时省略,因为已完成串行化于 `uring_lock` 或单一任务 |
| task_work 通知 | `rings_rcu`、`work_list`、`check_cq`、`cq_wait_nr`、`cq_timeouts`、`cq_wait` | 任意完成上下文(生产者)+ 提交者(消费者) | `mpscq` 无锁 push;`cq_wait_nr` 原子计数;`rings_rcu` 供 resize 期间的 RCU 读者 |
| timeouts | `timeout_lock`、`timeout_list`、`ltimeout_list` | hrtimer 回调、提交者 | `raw_spinlock_t timeout_lock` |
| 退出 | `exit_work`、`rcu`、`ref_comp`、`tctx_list`/`tctx_lock` | `iou_exit` kworker | `tctx_lock` 嵌套在 `uring_lock` 之内 |
| 映射 | `mmap_lock`、`sq_region`/`ring_region`/`param_region` | `mmap` 与 `RESIZE_RINGS` | `mmap_lock` 排斥 resize 与 mmap 的竞争 |

`int_flags`(`IO_RING_F_*`,`include/linux/io_uring_types.h:313`)里最影响行为的是三个在创建时推导的位:`IO_RING_F_TASK_COMPLETE`(`DEFER_TASKRUN && !IOPOLL`:所有 CQE 只由提交者投递)、`IO_RING_F_LOCKLESS_CQ`(`TASK_COMPLETE || IOPOLL`:投递 CQE 不拿 `completion_lock`)、`IO_RING_F_SYSCALL_IOPOLL`(`IOPOLL && !SQPOLL`:`io_uring_enter` 在系统调用里收割),见 `io_uring/io_uring.c:3094`–`:3120`。

### 2.3 一个 SQE 的三种化身

```text
用户态 io_uring_sqe(64B,uapi)                 内核 io_kiocb(include/linux/io_uring_types.h:765)
┌──────────────────────────────┐             ┌──────────────────────────────────────────────────┐
│ opcode flags ioprio fd       │──io_init_req─▶│ opcode buf_index flags(io_req_flags_t)            │
│ off addr2/cmd_op len rw_flags│   :1805      │ cqe{user_data res flags|fd}   ← 结果在这里预填    │
│ addr user_data               │              │ ctx tctx kbuf|buf_node comp_list|apoll_events      │
│ buf_index buf_group          │              │ file_node refs cancel_seq_set io_task_work|iopoll_start│
│ personality splice_fd_in ... │              │ hash_node|iopoll_node|rcu_head apoll async_data       │
│ addr3 / cmd[] / attr_*       │              │ poll_refs link creds work(io_wq_work) big_cqe       │
└──────────────────────────────┘              │ file ─┐                                            │
                                              │ cmd: io_cmd_data{file, data[56]} ◀── 每个 op 的私有结构 │
                                              │       (io_rw/io_sr_msg/io_poll/io_open/...)覆盖于此      │
                                              └──────────────────────────────────────────────────┘
      issue 期需要异步执行时,再分配 async_data:io_async_rw / io_async_msghdr / io_async_cmd / io_timeout_data ...
```

- `io_kiocb.cmd`(`struct io_cmd_data`)与 `file` 共享第一个字:每个 op 的私有结构都把 `struct file *file` 放在首位,所以 `req->file` 对任何 op 都有效(注释明确要求这一点)。
- `cqe` 字段(`struct io_cqe`)在 prep 期就填好 `user_data`,issue 期填 `res` 与 `flags`(或安装 fd 时的 `fd`);完成时 `io_fill_cqe_req()` 一次 `memcpy` 进环。`fd` 与 `flags` 共用一个 union,是因为 `io_install_fixed_fd` 之类需要把"待安装的 fd"暂存在请求上。
- `work`(`struct io_wq_work`)嵌入在 `io_kiocb` 里,io-wq 不需要额外分配;`cancel_seq`/`flags` 两个 `atomic_t` 就在 `work` 里,供取消路径与 io-wq 使用。
- `big_cqe`(`extra1`/`extra2`)只在 CQE32(128 字节 SQE 的 uring_cmd、`IORING_OP_NOP128` 等)时有效。

## 3. 核心流程

### 3.1 初始化顺序

io_uring 不在 `start_kernel()` 里直接初始化,而是靠 initcall 分级完成:

| initcall 级别 | 函数 | 位置 | 做什么 |
| ------------- | ---- | ---- | ------ |
| `subsys_initcall` | `io_wq_init()` | `io_uring/io-wq.c:1673`,注册于 `:1684` | 分配 io-wq 的 unbound 工作队列(供从 worker 上下文创建新线程等场合) |
| `__initcall` | `io_uring_init()` | `io_uring/io_uring.c:3258`,注册于 `:3371` | 校验 `io_uring_sqe` 的偏移/大小(`BUILD_BUG_SQE_ELEM`)、创建 `req_cachep`(`SLAB_TYPESAFE_BY_RCU | SLAB_ACCOUNT`,`:3358`)、`iou_exit` 工作队列(`:3362`)、`io_uring_optable_init()`(`io_uring/opdef.c:869`)、注册 sysctl 表(`:3366`) |
| `__initcall` | `io_uring_bpf_init()` | `io_uring/bpf-ops.c:285`,注册于 `:297` | `register_bpf_struct_ops()` 注册 `io_uring_bpf_ops`(需 `CONFIG_IO_URING_BPF_OPS`) |
| `module_init` | `io_mock_init()` | `io_uring/mock_file.c:329`,注册于 `:346` | 注册 `/dev/io_uring_mock` misc 设备(需 `CONFIG_IO_URING_MOCK_FILE`,可编译为模块) |
| (按需) | `io_uring_alloc_task_context()` | `io_uring/tctx.c:82` | 不是 initcall:任务第一次使用 ring 时创建 `io_uring_task` 与 io-wq |

`io_uring_init()` 在 `subsys_initcall` 之后运行,所以 `io_wq_init()` 的工作队列对它可见;但两者之间没有真正的依赖 —— io-wq 的创建发生在任务级(`io_init_wq_offload()`),与 `req_cachep` 的创建无关。ring 本身不依赖任何 initcall:`io_uring_setup(2)` 第一次被调用时,`req_cachep`、`iou_wq`、optable 都已就绪。

### 3.2 一个 ring 从创建到关闭

```text
io_uring_setup(entries, params)                               io_uring/io_uring.c:3246
  └─ io_uring_allowed()  sysctl io_uring_disabled/io_uring_group + security_uring_allowed   :3224
  └─ io_uring_setup()    copy_from_user(params),resv 必须为 0                              :3207
      └─ io_uring_create(&config)                                                          :3074
          ├─ io_prepare_config()      sanitise → fill_params → rings_size → sq_off/cq_off   :3003
          ├─ io_ring_ctx_alloc(p)     kzalloc、cancel_table、percpu_ref、alloc cache          :226
          ├─ int_flags / notify_method / restriction 继承 / mmgrab(current->mm)              :3094–3148
          ├─ io_allocate_scq_urings() 两个 io_create_region()                                :3151
          ├─ io_sq_offload_create()  SQPOLL:io_sq_data + create_io_thread                    :3155 → io_uring/sqpoll.c:485
          ├─ copy_to_user(params)     回填 sq_off/cq_off/features                            :3161
          ├─ io_uring_get_file()      anon_inode_create_getfile("[io_uring]")                :3170
          ├─ __io_uring_add_tctx_node()  绑定 current->io_uring                             :3176
          └─ io_uring_install_fd() / io_ring_add_registered_file()  最后一步才暴露 fd        :3186–3188
close(fd) → io_uring_release()  :2542 → io_ring_ctx_wait_and_kill()  :2521(percpu_ref_kill + queue_work(iou_exit))
  └─ io_ring_exit_work()  :2409
       ├─ io_terminate_zcrx()                                      :2419
       ├─ 循环:io_cqring_overflow_kill()、io_cancel_local_task_work()、
       │        io_uring_try_cancel_requests(ctx, NULL, true, false)   :2431–2440
       ├─ SQPOLL:io_sq_thread_park() 后取消其 io-wq 中的本 ctx work                      :2446
       ├─ 等 ref_comp;逐个 tctx 节点投递 io_tctx_exit_cb 清理;synchronize_rcu()
       └─ io_ring_ctx_free()  :2250  注销 buffers/files/zcrx/eventfd、释放 region、kfree_rcu(ctx)
```

关键顺序:**fd 安装是最后一步**(`io_uring/io_uring.c:3186` 附近的注释 "so we don't risk someone having it closed before we finish setup"),任何中间步骤失败都走 `io_ring_ctx_wait_and_kill(ctx)`(`:3195`),与正常关闭共用同一条异步销毁链。销毁在 `iou_exit` 工作队列上进行,因为退出必须**不可中断地**等到所有 in-flight 请求完成或被取消,不能占用调用 `close(2)` 的任务(详见 01 篇 §3.5)。

### 3.3 提交路径的分层检查点

§1.2 的提交链路上,每一站都做一类"检查":

| 检查点 | 函数 | 检查什么 | 失败/等待时的行为 | 详见 |
| ------ | ---- | -------- | ------------------ | ---- |
| ring 存活 | `io_uring_ctx_get_file()`(`io_uring/io_uring.c:2665`) | `f_op == &io_uring_fops`;`IORING_SETUP_R_DISABLED` 时 `-EBADFD` | 返回 `-EBADF`/`-EOPNOTSUPP`/`-EBADFD` | 01/17 |
| 任务登记 | `io_uring_add_tctx_node()`(`io_uring/tctx.c:145`) | 当前任务是否已有 `io_uring_task`、是否已登记到本 ctx | 失败 `-ENOMEM`;SQPOLL/DEFER_TASKRUN 的所有权检查 | 15 |
| SQ 容量 | `io_submit_sqes()`(`:2108`)→ `__io_sqring_entries()`(`io_uring/io_uring.h:533`) | SQ 中有多少未消费项;`IORING_SETUP_SQ_REWIND` 时为整个环 | 0 项直接返回 0 | 02 |
| 请求缓存 | `io_alloc_req()`(`io_uring/io_uring.h:598`) | `free_list`/批量缓存是否为空 | 为空则 `-EAGAIN`(若一个都没提交) | 03 |
| SQE 合法性 | `io_get_sqe()`(`:2076`) | `sq_array[]` 索引是否越界 | `sq_dropped++`,跳过该项 | 02 |
| opcode/标志 | `io_init_req()`(`:1805`) | `opcode < IORING_OP_LAST`、`is_128` 的双 entry、`SQE_VALID_FLAGS`、`IOSQE_BUFFER_SELECT` 需 `buffer_select`、drain 合法性、`ioprio`/`iopoll` 属性、restriction 位图、`personality` | `io_init_fail_req()`(`:1798`),经 `io_submit_fail_init()`(`:1931`)投递失败 CQE 并传播到链接 | 03/04 |
| op 私有校验 | `def->prep()` | 各 op 自己检查 SQE 字段(fd 合法、地址对齐、标志组合等) | 同上 | 04 及各 op 篇 |
| BPF 过滤 | `io_uring_run_bpf_filters()`(`io_uring/bpf_filter.h:18`) | cBPF 程序对 `io_uring_bpf_ctx` 的判定 | 非零即拒绝提交(`-EACCES`) | 16 |
| 链接组装 | `io_submit_sqe()`(`:1968`) | `link->head` 是否存在、本项是否闭合链接、`REQ_F_FORCE_ASYNC`/`REQ_F_FAIL` | 未闭合/需异步的链走 `io_queue_sqe_fallback()`(`:1759`) | 03 |
| 文件获取 | `io_assign_file()`(`:411`)/`io_file_get_normal()`(`:1690`)/`io_file_get_fixed()`(`:1671`) | 普通 fd 是否存在(且不是 io_uring fd 的 inflight 追踪)、fixed file 槽位是否有文件 | `-EBADF`;fixed file 还要看 `IO_URING_F_NONBLOCK` | 03/07 |
| 凭证/审计 | `__io_issue_sqe()`(`:1457`) | `REQ_F_CREDS` 则 `override_creds()`;`audit_skip` 决定是否 `audit_uring_entry()` | — | 03 |
| 内联发起 | `def->issue(req, IO_URING_F_NONBLOCK|COMPLETE_DEFER|INLINE)` | op 以非阻塞方式尝试一次 | `IOU_COMPLETE` → 延迟完成;`-EAGAIN` → `io_queue_async()` | 03/09 |
| `-EAGAIN` 分流 | `io_queue_async()`(`:1717`) | `REQ_F_NOWAIT`/其他错误 → 延迟失败;`io_arm_poll_handler()` 的三态 | `IO_APOLL_READY` 排回任务;`IO_APOLL_OK` 等 poll;`IO_APOLL_ABORTED` 交给 io-wq | 03/13 |
| io-wq 入队 | `io_queue_iowq()`(`:437`)→ `io_wq_enqueue()`(`io_uring/io-wq.c:1144`) | 必须由 tctx 所属任务入队;`IO_WQ_WORK_CANCEL`;hash 还是 unbound | 失败路径 `io_req_task_queue_fail(-ECANCELED)` | 05 |
| 批量发布 | `io_submit_state_end()`(`:2027`)→ `__io_submit_flush_completions()`(`:1221`) | 内联完成的请求统一填 CQE;`REQ_F_REISSUE` 的不投;drain 推进 | CQ 满 → 溢出链表 | 02 |
| SQ 头发布 | `io_commit_sqring()`(`:2052`) | `smp_store_release(&rings->sq.head)` | — | 02 |

### 3.4 完成路径的分层检查点

| 检查点 | 函数 | 做什么 | 详见 |
| ------ | ---- | -------- | ---- |
| 结果预填 | `io_req_set_res()`(`io_uring/io_uring.h:353`)/`req_set_fail()`(`:344`) | op 把 `res`/`cflags` 写进 `req->cqe`;负值置 `REQ_F_FAIL` | 02 |
| 内联完成 | `io_issue_sqe()`(`io_uring/io_uring.c:1490`) | 返回 `IOU_COMPLETE` 且带 `IO_URING_F_COMPLETE_DEFER` → `io_req_complete_defer()` 挂到 `compl_reqs` | 03 |
| 异步完成 → task_work | `__io_req_task_work_add()`(`io_uring/tw.h:40`) | 任意上下文(IRQ/softirq/io-wq/poll 唤醒)把请求挂到提交者的 task_work;`IOU_F_TWQ_LAZY_WAKE` 允许攒批 | 15 |
| task_work 运行 | `tctx_task_work_run()`(`io_uring/tw.c:63`) | 按 ctx 分组取 `uring_lock`、`percpu_ref_get()`;`ts.cancel = io_should_terminate_tw()` | 15 |
| 请求级完成 | `io_req_task_complete()`(`io_uring/io_uring.c:1366`)/`io_req_task_submit()`(`:1111`)/`io_req_task_cancel()`(`:1103`) | 分别对应"已完成"、"需在任务上下文重新发起(armed poll 就绪/链接下一环)"、"被取消" | 03 |
| 链接推进 | `io_queue_next()`(`:1138`)→`io_req_find_next()`(`:1086`)/`io_disarm_next()`(`io_uring/timeout.c:259`) | 摘下一环、解除 linked timeout;失败经 `io_fail_links()`(`:227`)以 `-ECANCELED` 整链完成 | 03/13 |
| CQE 写入 | `io_fill_cqe_req()`(`io_uring/io_uring.h:320`)→`io_get_cqe()`(`:305`) | 从 `cqe_cached..cqe_sentinel` 缓存区间取槽;CQE32 取两格 | 02 |
| 溢出 | `io_cqe_overflow()`(`io_uring/io_uring.c:871`)/`io_cqring_add_overflow()`(`:688`) | CQ 满时挂到 `cq_overflow_list`,`IO_CHECK_CQ_OVERFLOW_BIT`;`IORING_FEAT_NODROP` 保证不丢 | 02 |
| 发布 | `__io_cq_unlock_post()`(`:553`)→`io_commit_cqring()`(`io_uring/io_uring.h:478`) | `smp_store_release(&rings->cq.tail, cached_cq_tail)` | 02 |
| 唤醒 | `io_cqring_wake()`(`io_uring/io_uring.h:502`)→`__io_wq_wake()`(`:484`) | `wake_up(&ctx->cq_wait, key = EPOLLIN|EPOLL_URING_WAKE)`;eventfd 由 `__io_commit_cqring_flush()`(`:531`)触发 | 02/13 |
| 等待者判定 | `io_wake_function()`(`io_uring/wait.c:19`)→`io_should_wake()`(`io_uring/io_uring.h:154`) | 按 `cq_tail - cq_head >= target` 决定是否真的唤醒 | 02 |
| io-wq 直接完成 | `io_req_complete_post()`(`io_uring/io_uring.c:981`) | 唯一允许在 io-wq 上下文直接写 CQE 的路径(持 `completion_lock`);`LOCKLESS_CQ`/`REISSUE`/drain 仍改走 task_work | 03 |
| multishot | `io_req_post_cqe()`(`:928`)/`io_post_aux_cqe()`(`:892`) | `IORING_CQE_F_MORE` 的追加投递;无 `io_kiocb` 的 aux CQE(eventfd、msg_ring、zcrx 通知) | 02/13 |
| IOPOLL 收割 | `io_do_iopoll()`(`io_uring/rw.c:1313`) | 在 `uring_lock` 下对 `iopoll_list` 逐个 `bio_poll()`,`io_comp_batch` 批量完成 | 09 |
| 释放 | `io_free_batch_list()`(`io_uring/io_uring.c:1158`)→`io_clean_op()`(`:312`)→`io_put_file`/`io_put_task`(`:651`)/`io_req_add_to_cache` | 批量放引用、归还请求缓存;`REQ_F_REFCOUNT` 的链接节点等引用归零 | 03 |

### 3.5 执行模型:IOPOLL、SQPOLL、DEFER_TASKRUN 的组合

io_uring 的"谁来提交、谁来收割、完成在哪里运行"由 `IORING_SETUP_*` 决定,几种常见组合:

| 模式 | 设置 | 提交者 | 完成收割者 | task_work/IPI | 关键位与函数 | 详见 |
| ---- | ---- | ------ | ---------- | ------------- | ---------- | ---- |
| 默认 | 无 | 应用任务在 `io_uring_enter` 中 `io_submit_sqes()` | 应用任务 `io_cqring_wait()`;完成经 `task_work_add(TWA_SIGNAL)` 回到提交者(可能发 IPI) | `notify_method = TWA_SIGNAL`(`io_uring/io_uring.c:3133`) | 02/15 |
| IOPOLL | `IORING_SETUP_IOPOLL` | 应用任务;只有支持 `bio_poll` 的文件(块设备等) | 应用任务在 `io_uring_enter` 中 `io_iopoll_check()`(`:1298`)→`io_do_iopoll()` 主动轮询,不睡眠、不收中断 | `IO_RING_F_SYSCALL_IOPOLL`;`IO_RING_F_LOCKLESS_CQ` | 09 |
| HYBRID_IOPOLL | `IOPOLL | HYBRID_IOPOLL` | 同上 | 先睡 `hybrid_poll_time` 再轮询(`io_uring_hybrid_poll()`,`io_uring/rw.c:1291`),自适应平均值 | — | 09 |
| SQPOLL | `IORING_SETUP_SQPOLL` | 内核线程 `io_sq_thread()`(`io_uring/sqpoll.c:303`)轮询 SQ;应用只需在 `IORING_SQ_NEED_WAKEUP` 时 `IORING_ENTER_SQ_WAKEUP` | SQ 线程:普通 ring 靠 task_work 回应用;`IOPOLL` 时线程自己 `io_do_iopoll(ctx, true)` | `TWA_SIGNAL_NO_IPI`;与 COOP/DEFER_TASKRUN 互斥(`io_uring_sanitise_params()`,`io_uring/io_uring.c:2897`) | 06 |
| COOP_TASKRUN | `IORING_SETUP_COOP_TASKRUN` | 应用任务 | 应用任务;task_work 只在 `io_uring_enter/io_cqring_wait` 内运行,不向其他 CPU 发 IPI | `TWA_SIGNAL_NO_IPI` | 15 |
| DEFER_TASKRUN | `IORING_SETUP_DEFER_TASKRUN` + `SINGLE_ISSUER` | 唯一提交者 `submitter_task` | 只有提交者能跑 task_work:完成挂到 `ctx->work_list`,`io_req_local_work_add()`(`io_uring/tw.c:182`)按 `cq_wait_nr` 惰性唤醒;`io_run_local_work_locked()`(`:378`)在 `io_uring_enter` 中显式调用 | `IO_RING_F_TASK_COMPLETE`/`LOCKLESS_CQ`;`poll_wq` 延迟激活 | 15/01 |
| SINGLE_ISSUER | `IORING_SETUP_SINGLE_ISSUER` | `ctx->submitter_task`(`io_uring/io_uring.c:3168`) | — | 是 DEFER_TASKRUN 的前提 | 01 |

这些模式的共同点是**完成路径永远回到"拥有 tctx 的那个任务"**(SQPOLL 时是 SQ 线程),区别只在于用什么办法把该任务叫醒:IPI 信号、不发 IPI 的信号、还是根本不发信号而由任务自己在 `io_uring_enter` 里顺手跑(`io_run_task_work()`、`io_run_local_work()`)。

### 3.6 控制面:用户态如何配置与观测 io_uring

```mermaid
flowchart LR
    U["应用 / liburing / fio / iouring 工具"]
    A["io_uring_setup(2)<br/>IORING_SETUP_* 21 个标志、sq_entries/cq_entries、sq_thread_cpu/idle、wq_fd"]
    B["io_uring_enter(2)<br/>to_submit/min_complete、IORING_ENTER_* 8 个标志、sigset/ts/min_wait_usec、注册等待区"]
    C["io_uring_register(2)<br/>38 个 opcode:资源、eventfd、pbuf ring、限制、io-wq 参数、时钟、resize、zcrx、BPF filter、QUERY..."]
    M["mmap(fd, IORING_OFF_SQ_RING/CQ_RING/SQES/PBUF_RING/ZCRX 区域/参数区)"]
    P["/proc/<pid>/fdinfo/<fd>、/proc/<pid>/fdinfo 的 SqThread*/Timeouts 等"]
    S["sysctl kernel.io_uring_disabled / kernel.io_uring_group"]
    T["tracepoint io_uring:* (17 个)"]
    U --> A --> R["io_ring_ctx"]
    U --> B --> R
    U --> C --> R
    U --> M
    U --> P
    U --> S
    U --> T
```

- **setup 标志**(`include/uapi/linux/io_uring.h:174`–`:253`,合法集合 `IORING_SETUP_FLAGS`,`io_uring/io_uring.h:55`)决定 ring 的基本形态;它们之间的约束在 `io_uring_sanitise_params()` 中逐条检查(01 篇 §4.2)。
- **enter 标志**(`include/uapi/linux/io_uring.h:602`–`:609`):`GETEVENTS`、`SQ_WAKEUP`、`SQ_WAIT`、`EXT_ARG`(带 `struct io_uring_getevents_arg`)、`REGISTERED_RING`、`ABS_TIMER`、`EXT_ARG_REG`(注册等待区 `struct io_uring_reg_wait`)、`NO_IOWAIT`(等待时不记 `in_iowait`,见 `current_pending_io()`,`io_uring/wait.c:48`)。
- **register 命令**(`include/uapi/linux/io_uring.h:652`,38 项)由 `__io_uring_register()`(`io_uring/register.c:800`)分发,受 `IO_RING_F_REG_RESTRICTED` 与 `io_check_restriction()`(`io_uring/io_uring.h:221`)约束;完整命令表见 17 篇 §3.2。
- **观测**:`/proc/<pid>/fdinfo/<fd>`(`io_uring_show_fdinfo`,`io_uring/fdinfo.c:265`)输出环偏移、SQ 线程 CPU/用量、NAPI 配置等;17 个 tracepoint(`include/trace/events/io_uring.h`)覆盖创建、提交、链接、文件获取、完成、task_work 运行等事件。
- **开关**:`kernel.io_uring_disabled`(0 允许、1 仅 `CAP_SYS_ADMIN` 或 `io_uring_group` 成员、2 全禁)与 `kernel.io_uring_group`(`io_uring/io_uring.c:134` 的 sysctl 表,`io_uring_allowed()` `:3224` 消费),再加 LSM 钩子 `security_uring_allowed()`。

### 3.7 目录地图

| 文件 | 行数 | 主题 | 详见 |
| ---- | ---- | ---- | ---- |
| `io_uring/io_uring.c` | 3371 | 系统调用入口、`io_ring_ctx` 创建/销毁、提交/完成核心、`io_kiocb` 生命周期 | 01/02/03 |
| `io_uring/io_uring.h` | 650 | 核心内联(`io_fill_cqe_req`、`io_get_cqe`、`io_sqring_entries`、`io_ring_submit_lock` 等)、`io_wait_queue`、`IO_CHECK_CQ_*` | 02/03 |
| `io_uring/opdef.c` | 882 | `io_issue_defs[]`/`io_cold_defs[]` 两张 opcode 表 | 04 |
| `io_uring/register.c` | 1134 | `io_uring_register(2)` 框架与 38 个命令;resize、restrictions、iowq 参数、时钟、mem region | 01/17 |
| `io_uring/memmap.c` | 470 | `io_mapped_region`、pin 页、`mmap`、`get_unmapped_area`、nommu | 01 |
| `io_uring/tw.c` + `tw.h` + `mpscq.h` | 397 + 117 + 142 | task_work 投递/运行、本地队列、惰性唤醒、fallback、无锁队列 | 15 |
| `io_uring/tctx.c` | 430 | `io_uring_task` 生命周期、tctx 节点、fork/exit、ring fd 注册 | 15 |
| `io_uring/io-wq.c` + `io-wq.h` + `slist.h` | 1684 + 86 + 90 | io-wq 线程池 | 05 |
| `io_uring/sqpoll.c` | 613 | SQPOLL 线程、park 协议、共享 `io_sq_data` | 06 |
| `io_uring/napi.c` | 410 | NAPI busy poll | 06 |
| `io_uring/rsrc.c` + `filetable.c` | 1779 + 161 | fixed files/buffers、clone、向量注册缓冲、记账 | 07 |
| `io_uring/kbuf.c` | 782 | provided buffers 与 pbuf ring | 08 |
| `io_uring/rw.c` | 1385 | READ/WRITE 家族、IOPOLL、HYBRID_IOPOLL、PI 元数据 | 09 |
| `io_uring/splice.c` / `sync.c` / `advise.c` | 149 / 114 / 108 | splice/tee、fsync/fallocate/sync_file_range、madvise/fadvise | 09 |
| `io_uring/openclose.c` / `fs.c` / `statx.c` / `xattr.c` / `truncate.c` | 454 / 306 / 68 / 197 / 48 | open/close/fixed fd/pipe、路径与目录操作、属性类 | 10 |
| `io_uring/uring_cmd.c` + `include/linux/io_uring/cmd.h` | 408 + 217 | `IORING_OP_URING_CMD` 与驱动侧 API | 10 |
| `io_uring/mock_file.c` | 351 | 测试桩 `/dev/io_uring_mock` | 10 |
| `io_uring/net.c` + `cmd_net.c` + `notif.c` | 2028 + 201 + 141 | 网络 op、socket uring_cmd、zerocopy 发送通知 | 11 |
| `io_uring/zcrx.c` + `zcrx.h` | 1974 + 140 | 零拷贝接收 | 12 |
| `io_uring/poll.c` / `epoll.c` / `timeout.c` / `eventfd.c` | 1051 / 103 / 820 / 173 | poll、epoll、timeout、eventfd | 13 |
| `io_uring/cancel.c` / `waitid.c` / `futex.c` / `msg_ring.c` | 718 / 379 / 381 / 358 | 取消框架、WAITID、FUTEX、MSG_RING | 14 |
| `io_uring/wait.c` | 350 | `io_cqring_wait()`、min timeout 定时器 | 02 |
| `io_uring/bpf_filter.c` / `bpf-ops.c` / `loop.c` | 458 / 297 / 90 | cBPF SQE 过滤器、struct_ops loop | 16 |
| `io_uring/fdinfo.c` / `query.c` / `alloc_cache.c` | 278 / 155 / 44 | fdinfo、QUERY、对象缓存 | 17 |
| `include/linux/io_uring_types.h` | 851 | `io_ring_ctx`、`io_kiocb`、`io_uring_task`、`io_rings`、`mpscq`、`REQ_F_*` | 全系列 |
| `include/uapi/linux/io_uring.h` | 1065 | 用户态 ABI:SQE/CQE/params/65 个 opcode/38 个 register opcode/标志 | 全系列 |

(行数为 v7.3.9 的 `wc -l`,仅作参考。)

## 4. 关键代码走读

### 4.1 `io_uring/io_uring.c:3258(io_uring_init)` —— 一切的起点

```c
static int __init io_uring_init(void)
{
	struct kmem_cache_args kmem_args = {
		.useroffset = offsetof(struct io_kiocb, cmd.data),
		.usersize = sizeof_field(struct io_kiocb, cmd.data),
		.freeptr_offset = offsetof(struct io_kiocb, work),
		.use_freeptr_offset = true,
	};
	/* ... 40 余条 BUILD_BUG_SQE_ELEM()/BUILD_BUG_ON():锁定 SQE 布局与标志位范围 ... */
	io_uring_optable_init();

	req_cachep = kmem_cache_create("io_kiocb", sizeof(struct io_kiocb), &kmem_args,
				SLAB_HWCACHE_ALIGN | SLAB_PANIC | SLAB_ACCOUNT |
				SLAB_TYPESAFE_BY_RCU);
	iou_wq = alloc_workqueue("iou_exit", WQ_UNBOUND, 64);
	/* ... register_sysctl_init("kernel", kernel_io_uring_disabled_table) ... */
	return 0;
};
__initcall(io_uring_init);
```

- `kmem_args` 把 `io_kiocb` 的 `cmd.data`(56 字节)声明为 usercopy 区域:openclose 的 `openat2` 需要把用户的 `struct open_how` 直接拷进请求对象,HARDENED_USERCOPY 才不会报警;`freeptr_offset = work` 让 slab 的空闲链表指针藏在 `work` 字段里,省掉单独的指针空间。
- `SLAB_TYPESAFE_BY_RCU` 允许请求对象在没有真正 `kfree` 的情况下被类型安全地复用 —— 这是 io-wq/取消路径能在 RCU 读侧查到请求、而不必持锁的前提(03 篇 §2.5)。
- 编译期断言把 `struct io_uring_sqe` 固定为 64 字节并逐字段核对偏移:用户态 ABI 一旦变化,内核在编译期就会发现。

### 4.2 `io_uring/io_uring.c:2694(io_uring_enter)` —— 提交、等待与 IOPOLL 三分支的汇合点

```c
	file = io_uring_ctx_get_file(fd, flags & IORING_ENTER_REGISTERED_RING);
	/* ... R_DISABLED 检查 ... */
	if (io_has_loop_ops(ctx)) {              /* struct_ops 安装了 BPF loop */
		ret = io_run_loop(ctx);
		goto out;
	}
	ret = 0;
	if (ctx->flags & IORING_SETUP_SQPOLL) {  /* SQ 线程代为提交 */
		if (unlikely(ctx->sq_data->thread == NULL)) {
			ret = -EOWNERDEAD;
			goto out;
		}
		if (flags & IORING_ENTER_SQ_WAKEUP)
			wake_up(&ctx->sq_data->wait);
		if (flags & IORING_ENTER_SQ_WAIT)
			io_sqpoll_wait_sq(ctx);
		ret = to_submit;
	} else if (to_submit) {
		ret = io_uring_add_tctx_node(ctx);
		mutex_lock(&ctx->uring_lock);
		ret = io_submit_sqes(ctx, to_submit);
		if (ret != to_submit) { /* ... */ }
		if (flags & IORING_ENTER_GETEVENTS) {
			if (ctx->int_flags & IO_RING_F_SYSCALL_IOPOLL)
				goto iopoll_locked;
			if (ctx->flags & IORING_SETUP_DEFER_TASKRUN)
				(void)io_run_local_work_locked(ctx, min_complete);
		}
		mutex_unlock(&ctx->uring_lock);
	}
```

- 顺序是固定的:先取 ring 文件 → 看是否 BPF loop → SQPOLL 分支 → 普通提交;提交返回值不等于 `to_submit` 时直接返回错误,不再进入等待。
- 提交成功后,若带 `GETEVENTS`:`SYSCALL_IOPOLL` 环在持锁状态跳到 `io_iopoll_check()`;`DEFER_TASKRUN` 环先顺手跑一轮本地 task_work(`io_run_local_work_locked`),很多情况下 CQE 已经就绪,后面的 `io_cqring_wait()` 就不会真的睡;其余情况释放锁后进入 `io_cqring_wait()`(02 篇 §4.11)。
- `ret` 的语义:返回实际提交数;若提交数为 0 且等待阶段出错,则返回等待阶段的错误码。

### 4.3 `io_uring/io_uring.c:2108(io_submit_sqes)` —— 取 SQE 与提交循环的骨架

```c
	if (ctx->flags & IORING_SETUP_SQ_REWIND)
		entries = ctx->sq_entries;
	else
		entries = __io_sqring_entries(ctx);
	entries = min(nr, entries);
	/* ... */
	ret = left = entries;
	io_get_task_refs(left);
	io_submit_state_start(&ctx->submit_state, left);

	do {
		const struct io_uring_sqe *sqe;
		struct io_kiocb *req;

		if (unlikely(!io_alloc_req(ctx, &req)))
			break;
		if (unlikely(!io_get_sqe(ctx, &sqe))) {
			io_req_add_to_cache(req, ctx);
			break;
		}
		if (unlikely(io_submit_sqe(ctx, req, sqe, &left)) &&
		    !(ctx->flags & IORING_SETUP_SUBMIT_ALL)) {
			left--;
			break;
		}
	} while (--left);
	/* ... 归还多余的 task 引用 ... */
	io_submit_state_end(ctx);
	io_commit_sqring(ctx);
```

- 一次 `io_uring_enter` 最多消费 `min(to_submit, SQ 中可用项)` 个 SQE;`SQ_REWIND` 环不推进 `sq.head`,每轮都从头部重放(供用户态复用固定的 SQE 序列)。
- `io_submit_sqe()` 返回非零(初始化失败)时,除非设置了 `IORING_SETUP_SUBMIT_ALL`,否则停止消费后续 SQE —— 但已失败的这一个仍会收到 CQE(经 `io_submit_fail_init()`)。
- 请求对象的分配失败(`io_alloc_req()` 返回 false)只结束循环,不算错误;若一个都没提交且缓存为空,返回 `-EAGAIN` 让用户态重试。
- `io_submit_state_end()` 先处理未闭合的链接,再 `io_submit_flush_completions()` 批量投递内联完成的 CQE,最后 `blk_finish_plug()`;`io_commit_sqring()` 用 `smp_store_release` 发布新的 `sq.head`,此后应用可以复用这些 SQE 槽位。

### 4.4 `io_uring/io_uring.c:1490(io_issue_sqe)` —— 一次发起的三种结局

```c
static int io_issue_sqe(struct io_kiocb *req, unsigned int issue_flags)
{
	const struct io_issue_def *def = &io_issue_defs[req->opcode];
	int ret;
	if (unlikely(!io_assign_file(req, def, issue_flags)))
		return -EBADF;
	ret = __io_issue_sqe(req, issue_flags, def);

	if (ret == IOU_COMPLETE) {
		if (unlikely(req->cqe.res < 0)) {
			if (req->cqe.res <= -ERESTARTSYS)
				req->cqe.res = io_fixup_restart_res(req->cqe.res);
			req_set_fail(req);
		}
		if (issue_flags & IO_URING_F_COMPLETE_DEFER)
			io_req_complete_defer(req);
		else
			io_req_complete_post(req, issue_flags);
		return 0;
	}
	if (ret == IOU_ISSUE_SKIP_COMPLETE) {
		ret = 0;
		if (req->flags & REQ_F_IOPOLL)
			io_iopoll_req_issued(req, issue_flags);
	}
	if (unlikely(ret <= -ERESTARTSYS))
		ret = io_fixup_restart_res(ret);
	return ret;
}
```

- op 的 `issue()` 有三种结局:**`IOU_COMPLETE`**(结果已在 `req->cqe`,核心负责投递)、**`IOU_ISSUE_SKIP_COMPLETE`**(op 自己安排了完成:armed poll、io-wq 重试、异步 `ki_complete`、multishot,核心不再管)、**负错误码**(交给 `io_queue_async()` 决定是失败还是重试)。
- `IO_URING_F_COMPLETE_DEFER` 是内联路径的默认(挂到 `compl_reqs` 批量投递);只有 io-wq 用 `io_req_complete_post()` 直接写 CQE,因为 worker 不参与提交者的批量刷出。
- `IO_URING_F_NONBLOCK` 由调用方按上下文设置:内联路径有,io-wq 没有(worker 可以阻塞),IOPOLL 路径另有 `IO_URING_F_IOPOLL` 让 op 选择 `ki_complete = io_complete_rw_iopoll`(09 篇)。

### 4.5 `io_uring/io_uring.c:1717(io_queue_async)` —— `-EAGAIN` 的三种去向

```c
static void io_queue_async(struct io_kiocb *req, unsigned int issue_flags, int ret)
{
	if (ret != -EAGAIN || (req->flags & REQ_F_NOWAIT)) {
fail:
		io_req_defer_failed(req, ret);
		return;
	}
	ret = io_req_sqe_copy(req, issue_flags);
	if (unlikely(ret))
		goto fail;

	switch (io_arm_poll_handler(req, 0)) {
	case IO_APOLL_READY:
		io_req_task_queue(req);
		break;
	case IO_APOLL_ABORTED:
		io_queue_iowq(req);
		break;
	case IO_APOLL_OK:
		break;
	}
}
```

- 只有 `-EAGAIN`(且没有 `IOSQE_ASYNC` 带来的 `REQ_F_NOWAIT` 语义)才值得重试;其他错误立即经 `io_req_defer_failed()` 延迟失败(保证 CQE 在任务上下文按序投递)。
- `io_arm_poll_handler()`(13 篇)尝试把请求挂到文件的等待队列上(armed poll,`IORING_FEAT_FAST_POLL`):文件已经就绪(`IO_APOLL_READY`)就排回本任务的 task_work 立即重发;文件可 poll 但未就绪(`IO_APOLL_OK`)就等唤醒;文件不可 poll 或 op 不支持(`IO_APOLL_ABORTED`)就交给 io-wq 阻塞执行。
- `io_req_sqe_copy()` 只对带 `sqe_copy` 的 op(128 字节 SQE 的 uring_cmd)有意义:一旦离开内联上下文,SQE 内存可能被应用复用,必须先把用户数据复制进 `async_data`。

### 4.6 `io_uring/tw.c:63(tctx_task_work_run)` —— 完成如何回到提交者

```c
	struct io_ring_ctx *ctx = NULL;
	struct io_tw_state ts = { };
	while (*count < max_entries) {
		struct llist_node *node = mpscq_pop(&tctx->task_list, &tctx->task_head);
		struct io_kiocb *req;
		if (!node) {
			if (mpscq_empty(&tctx->task_list))
				break;
			ctx_flush_and_put(ctx, ts);     /* 生产者尚未链接完,让出 CPU */
			ctx = NULL;
			cond_resched();
			continue;
		}
		req = container_of(node, struct io_kiocb, io_task_work.node);
		if (req->ctx != ctx) {              /* 按 ctx 分组取锁,避免频繁加解锁 */
			ctx_flush_and_put(ctx, ts);
			ctx = req->ctx;
			mutex_lock(&ctx->uring_lock);
			percpu_ref_get(&ctx->refs);
			ts.cancel = io_should_terminate_tw(ctx);
		}
		INDIRECT_CALL_2(req->io_task_work.func,
				io_poll_task_func, io_req_rw_complete,
				(struct io_tw_req){req}, ts);
		(*count)++;
		if (mpscq_pop_emptied(&tctx->task_list, tctx->task_head))
			break;
		/* ... need_resched 时放锁让出 ... */
	}
	ctx_flush_and_put(ctx, ts);
```

- 一个任务的所有 ring 共用一条 `tctx->task_list`;运行时按请求所属 ctx 分组持 `uring_lock`,切换 ctx 时先 `ctx_flush_and_put()` 把上一组积累的完成(`compl_reqs`)刷成 CQE 再放锁。
- `ts.cancel` 来自 `io_should_terminate_tw()`:ring 正在退出/被取消时,回调看到 `tw.cancel` 为真应走取消而不是正常完成(例如 `io_req_queue_iowq_tw()`、`io_req_task_submit()`)。
- `INDIRECT_CALL_2` 把最常见的两个回调(`io_poll_task_func`、`io_req_rw_complete`)做直接调用优化;其它回调经函数指针。
- 这段代码在三种地方被调用:返回用户态前的 task_work(`tctx_task_work()` 作为 `callback_head`)、`io_uring_enter`/`io_cqring_wait` 内的 `io_run_task_work()`、SQ 线程的 `io_sq_tw()`;任务退出后由 `io_tctx_fallback_work()` 在 `system_wq` 上代跑(15 篇 §3.6)。

### 4.7 `io_uring/io_uring.c:1221(__io_submit_flush_completions)` —— 批量把 CQE 写进环

```c
	__io_cq_lock(ctx);
	__wq_list_for_each(node, &state->compl_reqs) {
		struct io_kiocb *req = container_of(node, struct io_kiocb, comp_list);

		if (!(req->flags & (REQ_F_CQE_SKIP | REQ_F_REISSUE)) &&
		    unlikely(!io_fill_cqe_req(ctx, req))) {
			if (ctx->int_flags & IO_RING_F_LOCKLESS_CQ)
				io_cqe_overflow(ctx, &req->cqe, &req->big_cqe);
			else
				io_cqe_overflow_locked(ctx, &req->cqe, &req->big_cqe);
		}
	}
	__io_cq_unlock_post(ctx);
	/* ... drain 请求的完成检查 ... */
	if (!wq_list_empty(&state->compl_reqs)) {
		io_free_batch_list(ctx, state->compl_reqs.first);
		INIT_WQ_LIST(&state->compl_reqs);
	}
```

- 一次持锁完成三件事:遍历 `compl_reqs` 填 CQE → `__io_cq_unlock_post()` 发布 `cq.tail` 并唤醒 `cq_wait`/eventfd/poll_wq → 批量释放请求(`io_free_batch_list()` 内部处理链接推进与缓存回收)。
- `REQ_F_CQE_SKIP`(`IOSQE_CQE_SKIP_SUCCESS`)的请求不投 CQE 但仍释放;`REQ_F_REISSUE` 的请求不投 CQE 且会被 `io_free_batch_list()` 重新交给 io-wq(03 篇 §4.13)。
- CQ 满时走溢出链表而不是丢事件:`io_cqe_overflow()` 挂到 `cq_overflow_list` 并置 `IO_CHECK_CQ_OVERFLOW_BIT`,之后 `__io_cqring_overflow_flush()`(`:575`)在 CQ 有空位时按序回填;应用看到 `rings->cq_overflow` 非零或 `IORING_SQ_CQ_OVERFLOW` 后应主动 `io_uring_enter` 收割(02 篇 §3.4)。

## 5. 配置与开关

### 5.1 Kconfig 总览

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_IO_URING` | `init/Kconfig:1965`,默认 y,`select IO_WQ` | 编译 `io_uring.o` 及全部核心对象(`io_uring/Makefile`);关闭后 `include/linux/io_uring.h` 只剩空 stub |
| `CONFIG_IO_WQ` | 由 `IO_URING` select | 编译 `io-wq.o` |
| `CONFIG_GCOV_PROFILE_URING` | `init/Kconfig:1976` | `io_uring/Makefile` 对 io_uring.o 开启 gcov |
| `CONFIG_IO_URING_MOCK_FILE` | `init/Kconfig:1987`,tristate | `mock_file.o`:`/dev/io_uring_mock` 测试桩(10 篇) |
| `CONFIG_IO_URING_ZCRX` | `io_uring/Kconfig`,`def_bool y`,依赖 `PAGE_POOL`/`INET`/`NET_RX_BUSY_POLL` | `zcrx.o` 与 `IORING_OP_RECV_ZC`(12 篇) |
| `CONFIG_IO_URING_BPF` / `CONFIG_IO_URING_BPF_OPS` | `io_uring/Kconfig`,`def_bool y`,依赖 `BPF && NET` / `BPF_SYSCALL && BPF_JIT && DEBUG_INFO_BTF` | `bpf_filter.o`(cBPF 过滤器)/ `bpf-ops.o`(struct_ops loop,16 篇) |
| `CONFIG_NET` | `io_uring/Makefile` | `net.o`、`cmd_net.o`:全部网络 opcode 与 socket uring_cmd(11 篇);关闭后相应 op 落到 `io_eopnotsupp_prep`(04 篇) |
| `CONFIG_EPOLL` / `CONFIG_FUTEX` / `CONFIG_NET_RX_BUSY_POLL` | `io_uring/Makefile` | `epoll.o` / `futex.o` / `napi.o`(13/14/06 篇) |
| `CONFIG_PROC_FS` | `io_uring/Makefile` | `fdinfo.o`:`/proc/<pid>/fdinfo` 输出(17 篇) |
| `CONFIG_MMU` | 代码路径 | nommu 下 `io_uring_mmap()`(`io_uring/memmap.c:419`)与 `io_uring_get_unmapped_area()`(`:454`)的替代实现(01 篇) |
| `CONFIG_ADVISE_SYSCALLS` / `CONFIG_BLOCK` / `CONFIG_COMPAT` | 代码路径 | `io_madvise`/`io_fadvise` 的实现(09 篇);IOPOLL 依赖块层;compat 的 msghdr/SQE 解释(11/02 篇) |

### 5.2 sysctl、tracepoint 与 fdinfo

- **sysctl**(`io_uring/io_uring.c:134` 的 `kernel_io_uring_disabled_table`,`io_uring_init()` 中 `register_sysctl_init`):`kernel.io_uring_disabled`(0/1/2)与 `kernel.io_uring_group`(gid,默认 -1),由 `io_uring_allowed()`(`io_uring/io_uring.c:3224`)在每次 `io_uring_setup(2)` 时检查;文档见 `Documentation/admin-guide/sysctl/kernel.rst:496`。
- **tracepoint**:`include/trace/events/io_uring.h` 定义 17 个 `TRACE_EVENT`(`io_uring_create`、`io_uring_submit_sqe`、`io_uring_link`、`io_uring_file_get`、`io_uring_queue_async_work`、`io_uring_complete`、`io_uring_task_work_run` 等),完整列表见 17 篇 §3.7。
- **fdinfo**:`/proc/<pid>/fdinfo/<fd>` 对 io_uring fd 输出 `_sq_ring`/`_cq_ring`/`_sqes` 的偏移与大小、`SqThread`/`SqThreadCpu`/`SqTotalTime`/`SqWorkTime`、NAPI 配置段等(`io_uring_show_fdinfo`,`io_uring/fdinfo.c:265`),格式见 17 篇 §3.3。

## 6. 与其他模块的交互

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构(本篇) |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建、mmap 与销毁:`io_uring_setup(2)`、`io_ring_ctx`、`io_mapped_region`、`io_ring_exit_work`、restrictions/personality/resize |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环:`io_rings`、`io_submit_sqes` 骨架、CQE 填充/批量发布/溢出、`io_cqring_wait`、`IORING_ENTER_*` |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接:`io_kiocb`、`io_init_req`、`io_queue_sqe`、`io_issue_sqe`、`-EAGAIN` 分流、link/hardlink/drain |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表:`io_issue_defs[]`/`io_cold_defs[]`、65 个 opcode 全景、`nop.c` |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed files 与 fixed buffers |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写、IOPOLL、splice、sync/advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close、路径与属性操作、`uring_cmd`、mock_file |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll、epoll、timeout、eventfd、clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | 取消框架与 WAITID/FUTEX/MSG_RING |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF 扩展:cBPF 过滤器、struct_ops loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | 控制面:register 总表、fdinfo、alloc_cache、slist、query、ring fd 的 poll |

### 6.2 与其他子系统的关系

| 子系统 | 接口 | 说明 | 相关文档 |
| ------ | ---- | ---- | -------- |
| 系统调用机制 | `SYSCALL_DEFINE2(io_uring_setup)`/`DEFINE6(io_uring_enter)`/`DEFINE4(io_uring_register)` | 与普通系统调用相同的入口/出口;返回用户态前的 task_work 是完成回传的另一条通道 | [10-syscall.md](../syscall/10-syscall.md)、[09-user-kernel.md](../syscall/09-user-kernel.md) |
| 进程生命周期 | `kernel/fork.c`(`io_uring_fork`)、`kernel/exit.c`(`__io_uring_free`/`io_uring_files_cancel`)、`fs/exec.c`(`io_uring_task_cancel`)、`fs/file.c`(`exit_files`) | fork 继承限制、exec/exit 时的全量取消 | [04-process.md](../process/04-process.md)、[06-task-struct.md](../process/06-task-struct.md) |
| task_work / 调度器 | `task_work_add(TWA_SIGNAL*)`、`io_wq_worker_running/sleeping`、`in_iowait` | 完成通知与 io-wq worker 的数量调节 | [21-workqueue.md](../sync/21-workqueue.md)、[05-sched.md](../process/05-sched.md)、[62-kthread.md](../process/62-kthread.md) |
| 等待队列 / 信号 / 定时器 | `cq_wait`、`poll_wq`、`sigset_t`、hrtimer(timeout、min wait、hybrid poll、mock 延迟) | `io_cqring_wait` 与 armed poll 的基础 | [49-wait-queue.md](../sync/49-wait-queue.md)、[58-signal.md](../process/58-signal.md) |
| RCU / percpu_ref / 原子 | `SLAB_TYPESAFE_BY_RCU`、`ctx->refs`、`llist`/`mpscq`、`io_req_flags_t` 位域 | 无锁完成队列与对象生命周期 | [20-rcu.md](../sync/20-rcu.md)、[55-percpu-sync.md](../sync/55-percpu-sync.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md) |
| 内存管理 | `pin_user_pages_fast`(fixed buffers、zcrx area)、`alloc_pages_bulk`/复合页(ring 内存)、`vmap`/`vm_insert_pages`、`RLIMIT_MEMLOCK` 记账、`mmgrab(mm_account)` | 共享环与注册缓冲的物理页来源 | [48-mm-gup.md](../memory/48-mm-gup.md)、[14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)、[12-mm-buddy.md](../memory/12-mm-buddy.md)、[13-mm-slub.md](../memory/13-mm-slub.md) |
| VFS | `fget`/`fput`、anon inode、`->read_iter`/`->write_iter`、`->poll`、`->uring_cmd`、`getname`、`open`/`close`/`rename`/`xattr`/`statx` | 绝大多数文件类 opcode 的最终落点 | [17-vfs-file.md](../vfs/17-vfs-file.md)、[18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[32-vfs-namei.md](../vfs/32-vfs-namei.md) |
| 页缓存与块层 | `bio_poll()`(IOPOLL)、`blk_start_plug`(提交批)、`sb_start_write`(写冻结保护)、`ki_complete` | 读写 op 的异步完成来源 | [35-mm-page-cache.md](../memory/35-mm-page-cache.md)、[02-block-bio.md](../block/02-block-bio.md)、[03-block-blk-mq.md](../block/03-block-blk-mq.md) |
| eventpoll / pipe / splice | `epoll_sendevents`/`do_epoll_ctl_file`(`EPOLL_CTL`/`EPOLL_WAIT` op)、pipe 创建、`do_splice`/`do_tee` | 文件类 op 的直接使用者 | [03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)、[02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md) |
| 传统 AIO | 对比对象:`fs/aio.c` 的 `io_submit`/`io_getevents` 与 io_uring 的设计差异 | 理解 io_uring 为何自建线程池与完成机制 | [04-fs-aio.md](../fs/04-fs-aio.md) |
| 网络协议栈 | `sock_sendmsg`/`sock_recvmsg`/`tcp_read_sock`/`sk_data_ready`、`MSG_ZEROCOPY` 的 `ubuf_info`、`napi_busy_loop`、page_pool memory provider | 网络 op、zerocopy、忙轮询、zcrx | [04-net-socket.md](../net/04-net-socket.md)、[09-net-tcp.md](../net/09-net-tcp.md)、[01-net-skbuff.md](../net/01-net-skbuff.md)、[14-net-xdp.md](../net/14-net-xdp.md) |
| futex / waitid | `kernel/futex/`(queue/wake 回调)、`kernel/exit.c`(`kernel_waitid_prepare`/`__wake_up_parent`) | `IORING_OP_FUTEX_*`、`IORING_OP_WAITID` | [53-futex.md](../sync/53-futex.md)、[04-process.md](../process/04-process.md) |
| eBPF | `bpf_prog_create_from_user`(cBPF)、`register_bpf_struct_ops`、verifier 的 `is_valid_access`/`btf_struct_access` | SQE 过滤器与 loop 程序 | [00-ebpf-overview.md](../ebpf/00-ebpf-overview.md)、[10-ebpf-struct-ops.md](../ebpf/10-ebpf-struct-ops.md) |
| 驱动(NVMe/FUSE/ublk) | `file_operations.uring_cmd`、`io_uring_cmd_done()`、`io_uring_cmd_import_fixed*()`、`io_buffer_register_bvec()` | passthrough 命令 | [11-fs-fuse.md](../fs/11-fs-fuse.md) |
| 安全 | `security_uring_allowed/override_creds/sqpoll/fixed_file` 等 LSM 钩子、`audit_uring_entry/exit`、seccomp 式的 cBPF 过滤器权限 | 创建许可、凭证切换、SQPOLL 许可 | [61-cred.md](../process/61-cred.md) |

## 7. 参考资料

- `Documentation/admin-guide/sysctl/kernel.rst`:`io_uring_disabled`、`io_uring_group` 两个 sysctl。
- `Documentation/networking/iou-zcrx.rst`:零拷贝接收的用户态接口与驱动要求(12 篇)。
- `Documentation/filesystems/fuse/fuse-io-uring.rst`、`Documentation/filesystems/fuse/uapi/fuse-uapi-io-uring.rst`:FUSE 对 `IORING_OP_URING_CMD` 的使用(10 篇)。
- `Documentation/block/ublk.rst`:ublk 基于 uring_cmd 的用户态块设备(10 篇)。
- `Documentation/netlink/specs/netdev.yaml`:netdev 族 `page-pools` dump(zcrx 的 page_pool 可观测性,12 篇)。
- 相关文档:[01-io-uring-setup.md](./01-io-uring-setup.md)(ring 生命周期)、[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)(提交/完成主干)、[03-io-uring-request.md](./03-io-uring-request.md)(请求生命周期)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)(传统 AIO)、[../syscall/10-syscall.md](../syscall/10-syscall.md)(系统调用机制)。
