# 17 辅助子模块:io_uring_register 总览、fdinfo、alloc_cache、slist、query 与 ring fd 的 poll

> **对应源码**:`io_uring/register.c`、`io_uring/fdinfo.c`、`io_uring/alloc_cache.c`、`io_uring/alloc_cache.h`、`io_uring/slist.h`、`io_uring/query.c`、`io_uring/io_uring.c`、`io_uring/io_uring.h`、`include/linux/io_uring_types.h`、`include/trace/events/io_uring.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 除了由 SQE 驱动的数据面,还有一套**控制面**:应用通过 `io_uring_register(2)` 向一个已创建的 ring 注册固定文件/缓冲区、eventfd、provided buffer ring、限制策略,或者调整 io-wq 亲和性、worker 上限、时钟等运行参数。本篇先把 `io_uring/register.c` 中这条系统调用的**框架**讲清楚 —— `SYSCALL_DEFINE4(io_uring_register)` 如何按 `fd` 是否为 -1 分成"有 ring"与"blind(盲注册,不需要 ring)"两条路径、`__io_uring_register()` 的三道检查与 opcode switch —— 并给出本树全部 **38 个** `IORING_REGISTER_*` 命令的总表(各命令的内部实现归对应篇,本篇只走读其中 6 项)。随后讲四个支撑性的辅助设施:观测面 `/proc/<pid>/fdinfo/<fd>`(`io_uring/fdinfo.c`),per-context 对象缓存 alloc_cache(对象缓存,`io_uring/alloc_cache.[ch]`)与请求对象缓存,侵入式单链表工具 slist(`io_uring/slist.h`),能力查询 `IORING_REGISTER_QUERY`(`io_uring/query.c`),以及 ring fd 自身的 `poll/epoll` 支持(`io_uring_poll()` 与 `poll_wq` 的惰性激活)。最后以 `include/trace/events/io_uring.h` 的 tracepoint 总表收尾。本文结构:§2 数据结构;§3 注册分发流程与完整命令表、fdinfo 输出格式、alloc_cache 生命周期、query 的链表协议、poll 激活时序、tracepoint 总表;§4 逐函数走读;§5 Kconfig;§6 模块交互与系列索引;§7 参考资料。

## 2. 关键数据结构

### 2.1 注册命令、限制与注册 ring fd

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `enum io_uring_register_op` | 38 个注册 opcode(0–37,见 §3.2)+ `IORING_REGISTER_LAST`(=38)+ `IORING_REGISTER_USE_REGISTERED_RING`(`1U << 31`,与 opcode 或运算表示 `fd` 是 `IORING_REGISTER_RING_FDS` 返回的索引而非真实 fd) | `include/uapi/linux/io_uring.h:652`、`:727`、`:730` |
| `struct io_restriction` | 一个 ring 或一个任务的限制集合:`register_op[]`/`sqe_op[]` 两张位图(上界分别为 `IORING_REGISTER_LAST`/`IORING_OP_LAST`)、`sqe_flags_allowed`/`sqe_flags_required`、`op_registered`/`reg_registered`("是否已注册 SQE/REGISTER 类限制")、`bpf_filters`(写时复制指针)与 `bpf_filters_cow` | `include/linux/io_uring_types.h:272` |
| `ctx->restrictions` / `current->io_uring_restrict` | ring 级限制(`IORING_REGISTER_RESTRICTIONS` 有 ring 版写入)与任务级限制(blind 版写入,参数是 `struct io_uring_task_restriction`,`include/uapi/linux/io_uring.h:831`);`io_uring_create()` 时经 `io_ctx_restriction_clone()` 把任务限制复制进新 ring 并置 `IO_RING_F_RESTRICT_INHERITED`,后者使 ring 即使仍处于 `IORING_SETUP_R_DISABLED` 也不豁免 | `include/linux/io_uring_types.h:492`、`:329`、`include/linux/sched.h:1213`、`io_uring/io_uring.c:3059(io_ctx_restriction_clone)` |
| `tctx->registered_rings[IO_RINGFD_REG_MAX]` / `ctx->iowq_limits[2]` | 每 `io_uring_task` 最多 16 个已注册 ring fd(供 `IORING_REGISTER_USE_REGISTERED_RING` 免 fdtable 查找);`IORING_REGISTER_IOWQ_MAX_WORKERS` 设定的 `{bounded, unbounded}` 上限,配 `IO_RING_F_IOWQ_LIMITS_SET` | `include/linux/io_uring_types.h:140`、`:153`、`:524`、`:327` |

### 2.2 alloc_cache 与各缓存实例

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_alloc_cache` | `entries`(指针数组,`kvmalloc_array(max_nr, sizeof(void *))`)、`nr_cached`(当前缓存数,也是栈顶)、`max_cached`、`elem_size`(单个对象大小)、`init_clear`(新对象必须清零的**头部**字节数) | `include/linux/io_uring_types.h:305` |
| `IO_ALLOC_CACHE_MAX` / `IO_POLL_ALLOC_CACHE_MAX` / `IO_FUTEX_ALLOC_CACHE_MAX` | 默认上限 128;apoll、futex 缓存上限 32 | `io_uring/alloc_cache.h:11`、`io_uring/poll.h:5`、`io_uring/futex.c:36` |
| `IO_CACHED_BVECS_SEGS` / `IO_VEC_CACHE_SOFT_CAP` | `imu_cache` 只缓存 bvec 数 ≤ 32 的 `io_mapped_ubuf`;回收 `io_async_rw`/`io_async_msghdr`/`io_async_cmd` 时若缓存的 iovec 数组容量超过 256 就释放掉,不随对象留在缓存里 | `io_uring/rsrc.c:82`、`io_uring/rsrc.c:161(io_alloc_imu)`、`io_uring/rsrc.h:10` |
| `struct_group(clear, ...)` | `io_async_msghdr`/`io_async_rw` 中"每次请求都重新初始化"的字段组;`init_clear = offsetof(..., clear)` 即只清零它**之前**的头部(`iou_vec vec`,`rw` 还含 `bytes_done`) | `io_uring/net.h:12`、`io_uring/rw.h:16`、`io_uring/io_uring.c:260` |

| 缓存 | 对象 | 上限 / `init_clear` | 分配点 | 回收点 |
| ---- | ---- | ---- | ---- | ---- |
| `ctx->apoll_cache` | `struct async_poll` | 32 / 0 | `io_req_alloc_apoll()`(`io_uring/poll.c:688`,`GFP_ATOMIC`) | `io_free_batch_list()`(`io_uring/io_uring.c:1158`) |
| `ctx->netmsg_cache` | `struct io_async_msghdr` | 128 / `offsetof(.., clear)` | `io_msg_alloc_async()`(`io_uring/net.c:187`) | `io_netmsg_recycle()`(`io_uring/net.c:168`) |
| `ctx->rw_cache` | `struct io_async_rw` | 128 / `offsetof(.., clear)` | `io_rw_alloc_async()`(`io_uring/rw.c:190`) | `io_rw_recycle()`(`io_uring/rw.c:133`) |
| `ctx->cmd_cache` | `struct io_async_cmd` | 128 / `sizeof`(整个对象) | `io_uring_cmd_prep()`(`io_uring/uring_cmd.c:210`) | `io_req_uring_cleanup()`(`io_uring/uring_cmd.c:26`) |
| `ctx->node_cache` / `ctx->imu_cache` | `struct io_rsrc_node` / `struct io_mapped_ubuf`(+32 bvec) | 128 / 0 | `io_rsrc_node_alloc()`(`io_uring/rsrc.c:229`)/ `io_alloc_imu()`(`io_uring/rsrc.c:161`) | `io_uring/rsrc.c:617(io_cache_free)` / `io_free_imu()`(`io_uring/rsrc.c:170`) |
| `ctx->futex_cache` | `struct io_futex_data` | 32 / 0 | `io_futex_wait()`(`io_uring/futex.c:319`,`GFP_NOWAIT`) | `__io_futex_complete()`(`io_uring/futex.c:54`) |
| `submit_state.free_list` | `struct io_kiocb`(来自 `SLAB_TYPESAFE_BY_RCU` 的 `req_cachep`,`io_uring/io_uring.c:3358`) | 无显式上限,批量 8 个补充 | `io_alloc_req()`(`io_uring/io_uring.h:598`)→ `__io_alloc_req_refill()` | `io_req_add_to_cache()`(`io_uring/io_uring.c:180`) |

前六个缓存由 `io_ring_ctx_alloc()` 创建(`io_uring/io_uring.c:226`;`node_cache`/`imu_cache` 在 `io_rsrc_cache_init()` 内)、`io_free_alloc_caches()` 释放(`io_uring/io_uring.c:216`);它们都是 **per-context** 的,只在 `uring_lock` 持有者之间流转,不需要原子操作。

### 2.3 slist:`io_wq_work_node` 与 `io_submit_state`

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_wq_work_node` / `io_wq_work_list` | 只有一个 `next` 指针的侵入式节点,既可作链表节点也可作**栈/链表头**;`io_wq_work_list` 是带尾指针(`first` + `last`)的单链表,`wq_list_add_tail()` O(1);`struct io_wq_work` = `list` 节点 + `atomic_t flags` + `cancel_seq`,即 `io_kiocb.work`,io-wq 只认这个子结构,其 `acct->work_list` 就是一条 `io_wq_work_list`(`io_uring/io-wq.c:1384(io_wq_create)` 初始化) | `include/linux/io_uring_types.h:63`、`:67`、`:84` |
| `submit_state.free_list` / `compl_reqs` | 请求缓存栈(`io_extract_req()` 用 `wq_stack_extract()` 弹出)/ 批量完成链表(`io_req_complete_defer()` 尾插,`io_free_batch_list()` 沿 `comp_list.next` 逐个回收) | `include/linux/io_uring_types.h:293`、`:295`、`io_uring/io_uring.h:554(io_req_complete_defer)` |

### 2.4 query 的 uapi:`include/uapi/linux/io_uring/query.h`

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_uring_query_hdr` | 单个查询头:`next_entry`(下一条头的用户地址,NULL 结束)、`query_data`(结果缓冲区)、`query_op`、`size`(入口:用户缓冲区大小;出口:实际写入大小)、`result`(每条独立的返回码)、`__resv[3]`(必须 0);`query_op` 取 `IO_URING_QUERY_OPCODES`/`ZCRX`/`SCQ`/`ZCRX_EVENT` 四值,`__IO_URING_QUERY_MAX` = 4 | `include/uapi/linux/io_uring/query.h:13`、`:22` |
| `struct io_uring_query_opcode` | "不需要 ring"的能力集:请求/注册 opcode 数、`IORING_FEAT_*`/`IORING_SETUP_*`/`IORING_ENTER_*`/`IOSQE_*` 四组合法标志位、查询 opcode 数 | `include/uapi/linux/io_uring/query.h:32` |
| `struct io_uring_query_zcrx` / `_zcrx_event` / `_scq` | zcrx 注册/区域标志、ctrl opcode 数、refill ring 头大小与对齐;zcrx 事件类型与 `zcrx_stats` 大小/对齐;`io_rings` 头大小/对齐 | `include/uapi/linux/io_uring/query.h:50`、`:66`、`:77` |
| `union io_query_data` / `IO_MAX_QUERY_ENTRIES` | 内核侧复用的结果缓冲区,`IO_MAX_QUERY_SIZE = sizeof(union)`;一次 `io_query()` 最多走 1000 条,防止链表成环 | `io_uring/query.c:9`、`:17` |

### 2.5 与 poll/fdinfo 相关的 ctx 字段

| 字段 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `ctx->poll_wq` | ring fd 自己的等待队列,供 `poll/epoll` 挂钩;与 CQ 等待用的 `ctx->cq_wait` 是两个队列 | `include/linux/io_uring_types.h:491`、`:459` |
| `IO_RING_F_POLL_ACTIVATED` / `poll_wq_task_work` | `poll_wq` 已激活:非 `TASK_COMPLETE` 环在创建时直接置位;`TASK_COMPLETE` 环在首次被 poll 后经 `poll_wq_task_work`(`callback_head`,`func` 非空表示"已排队")置位。唤醒路径只在該位置位后才 `io_poll_wq_wake()`。惰性激活的前提是 `IO_RING_F_TASK_COMPLETE`(只有提交者任务完成请求,`DEFER_TASKRUN` 且非 `IOPOLL`),它保证用一次 task_work 就能和唯一的完成者同步 | `include/linux/io_uring_types.h:324`、`:526`、`:321`、`io_uring/io_uring.c:3108`、`:3096` |
| `napi_track_mode` / `napi_busy_poll_dt` / `napi_prefer_busy_poll`;`io_uring_fops` | fdinfo NAPI 段的内容;`io_uring_fops` 的 `.poll = io_uring_poll`,`CONFIG_PROC_FS` 下 `.show_fdinfo = io_uring_show_fdinfo` | `include/linux/io_uring_types.h:543`、`io_uring/io_uring.c:2807`、`:2814`、`:2816` |

## 3. 核心流程

### 3.1 `io_uring_register(2)` 的三条路径

```mermaid
flowchart TD
    A["io_uring_register(fd, opcode, arg, nr_args)  io_uring/register.c:1102"] --> B["剥掉 IORING_REGISTER_USE_REGISTERED_RING<br/>opcode >= IORING_REGISTER_LAST → -EINVAL"]
    B -->|"fd == -1"| C["io_uring_register_blind()  io_uring/register.c:1079<br/>任务级限制:reg_registered 且位图未命中 → -EACCES"]
    C --> D["SEND_MSG_RING(31) / QUERY(35)<br/>RESTRICTIONS(11) / BPF_FILTER(37) → 任务级版本"]
    B -->|"fd != -1"| E["io_uring_ctx_get_file(fd, registered?)  io_uring/io_uring.c:2665<br/>ctx = file->private_data;mutex_lock(&ctx->uring_lock)"]
    E --> G["__io_uring_register()  io_uring/register.c:800<br/>percpu_ref_is_dying → -ENXIO;submitter_task != current → -EEXIST<br/>IO_RING_F_REG_RESTRICTED → 位图检查;switch (opcode):37 个 case"]
    G --> H["trace_io_uring_register(ctx, opcode, nr_files, nr_bufs, ret)  io_uring/register.c:1127"]
    H --> I["mutex_unlock;非 registered 时 fput(file)"]
```

要点:(1)`IORING_REGISTER_USE_REGISTERED_RING` 位在任何检查之前剥离,blind 路径看到的也是纯 opcode;(2)blind 路径**不持锁、不触发 tracepoint**,因为它根本不碰 `io_ring_ctx`;(3)有 ring 的路径全程在 `uring_lock` 下(`__releases/__acquires` 标注表明个别 case 会在内部放锁再取回);(4)返回值就是处理函数的返回值:多数命令成功返回 0,`IORING_REGISTER_PERSONALITY` 返回新 id,`PROBE`/`QUERY` 等把结果写回用户缓冲区后返回 0。

### 3.2 完整命令表

枚举顺序即编号(`include/uapi/linux/io_uring.h:652`)。"锁"一栏指进入处理函数时的状态:有 ring 的命令都在 `uring_lock` 下进入,标"内部放锁"的会临时 `mutex_unlock(&ctx->uring_lock)` 再取回。

| # | opcode | 处理函数(定义位置) | `arg` / `nr_args` 约定 | 锁 / 备注 | 详见 |
| - | ------ | ---- | ---- | ---- | ---- |
| 0 | `IORING_REGISTER_BUFFERS` | `io_sqe_buffers_register()`(`io_uring/rsrc.c:964`) | `struct iovec[]` / 个数 | uring_lock | 07 |
| 1 | `IORING_UNREGISTER_BUFFERS` | `io_sqe_buffers_unregister()`(`io_uring/rsrc.c:700`) | NULL / 0 | uring_lock | 07 |
| 2 | `IORING_REGISTER_FILES` | `io_sqe_files_register()`(`io_uring/rsrc.c:630`) | `__s32[]` / 个数 | uring_lock | 07 |
| 3 | `IORING_UNREGISTER_FILES` | `io_sqe_files_unregister()`(`io_uring/rsrc.c:620`) | NULL / 0 | uring_lock | 07 |
| 4 | `IORING_REGISTER_EVENTFD` | `io_eventfd_register()`(`io_uring/eventfd.c:120`,async=0) | `__s32 *` / 1 | uring_lock | 13 |
| 5 | `IORING_UNREGISTER_EVENTFD` | `io_eventfd_unregister()`(`io_uring/eventfd.c:159`) | NULL / 0 | uring_lock | 13 |
| 6 | `IORING_REGISTER_FILES_UPDATE` | `io_register_files_update()`(`io_uring/rsrc.c:443`) | `struct io_uring_rsrc_update` / 个数 | uring_lock | 07 |
| 7 | `IORING_REGISTER_EVENTFD_ASYNC` | `io_eventfd_register()`(`io_uring/eventfd.c:120`,async=1) | `__s32 *` / 1 | uring_lock | 13 |
| 8 | `IORING_REGISTER_PROBE` | `io_probe()`(`io_uring/register.c:41`) | `struct io_uring_probe`(全 0)/ ops 数 ≤ 256 | uring_lock;返回 `IO_URING_OP_SUPPORTED` 位图 | 04 |
| 9 | `IORING_REGISTER_PERSONALITY` | `io_register_personality()`(`io_uring/register.c:90`) | NULL / 0 | 返回 `xa_alloc_cyclic` 分配的 id | 01 |
| 10 | `IORING_UNREGISTER_PERSONALITY` | `io_unregister_personality()`(`io_uring/register.c:76`) | NULL / id | `xa_erase` + `put_cred`,无则 `-EINVAL` | 01 |
| 11 | `IORING_REGISTER_RESTRICTIONS` | 有 ring:`io_register_restrictions()`(`io_uring/register.c:167`);blind:`io_register_restrictions_task()`(`io_uring/register.c:201`) | `struct io_uring_restriction[]` / 个数;blind 为 `struct io_uring_task_restriction`(数组内联)/ 1 | ring 级要求 `IORING_SETUP_R_DISABLED` 且只许一次;任务级见 §4.6 | 01 / 本篇 |
| 12 | `IORING_REGISTER_ENABLE_RINGS` | `io_register_enable_rings()`(`io_uring/register.c:277`) | NULL / 0 | 清 `R_DISABLED`、发布 `submitter_task` | 01 / 本篇 |
| 13 | `IORING_REGISTER_FILES2` | `io_register_rsrc()`(`io_uring/rsrc.c:472`,`IORING_RSRC_FILE`) | `struct io_uring_rsrc_register` / `sizeof` | uring_lock | 07 |
| 14 | `IORING_REGISTER_FILES_UPDATE2` | `io_register_rsrc_update()`(`io_uring/rsrc.c:458`,`IORING_RSRC_FILE`) | `struct io_uring_rsrc_update2` / `sizeof` | uring_lock | 07 |
| 15 | `IORING_REGISTER_BUFFERS2` | `io_register_rsrc()`(`io_uring/rsrc.c:472`,`IORING_RSRC_BUFFER`) | `struct io_uring_rsrc_register` / `sizeof` | uring_lock | 07 |
| 16 | `IORING_REGISTER_BUFFERS_UPDATE` | `io_register_rsrc_update()`(`io_uring/rsrc.c:458`,`IORING_RSRC_BUFFER`) | `struct io_uring_rsrc_update2` / `sizeof` | uring_lock | 07 |
| 17 | `IORING_REGISTER_IOWQ_AFF` | `io_register_iowq_aff()`(`io_uring/register.c:315`) | cpumask(用户字节流)/ 字节数 | SQPOLL 时内部放锁 | 05 / 本篇 |
| 18 | `IORING_UNREGISTER_IOWQ_AFF` | `io_unregister_iowq_aff()`(`io_uring/register.c:347`) | NULL / 0 | 同上 | 05 / 本篇 |
| 19 | `IORING_REGISTER_IOWQ_MAX_WORKERS` | `io_register_iowq_max_workers()`(`io_uring/register.c:352`) | `__u32[2]` / 2 | SQPOLL 时内部放锁取 `sqd->lock` | 05 / 本篇 |
| 20 | `IORING_REGISTER_RING_FDS` | `io_ringfd_register()`(`io_uring/tctx.c:324`) | `struct io_uring_rsrc_update`(offset/nrs/fds)/ 个数 | 内部放锁以调用 `fget` | 01 / 15 |
| 21 | `IORING_UNREGISTER_RING_FDS` | `io_ringfd_unregister()`(`io_uring/tctx.c:383`) | `struct io_uring_rsrc_update` / 个数 | 同上 | 01 / 15 |
| 22 | `IORING_REGISTER_PBUF_RING` | `io_register_pbuf_ring()`(`io_uring/kbuf.c:636`) | `struct io_uring_buf_reg` / 1 | uring_lock | 08 |
| 23 | `IORING_UNREGISTER_PBUF_RING` | `io_unregister_pbuf_ring()`(`io_uring/kbuf.c:723`) | `struct io_uring_buf_reg` / 1 | uring_lock | 08 |
| 24 | `IORING_REGISTER_SYNC_CANCEL` | `io_sync_cancel()`(`io_uring/cancel.c:292`) | `struct io_uring_sync_cancel_reg` / 1 | 等待阶段内部放锁 | 14 |
| 25 | `IORING_REGISTER_FILE_ALLOC_RANGE` | `io_register_file_alloc_range()`(`io_uring/filetable.c:146`) | `struct io_uring_file_index_range` / 0 | uring_lock | 07 |
| 26 | `IORING_REGISTER_PBUF_STATUS` | `io_register_pbuf_status()`(`io_uring/kbuf.c:748`) | `struct io_uring_buf_status` / 1 | uring_lock | 08 |
| 27 | `IORING_REGISTER_NAPI` | `io_register_napi()`(`io_uring/napi.c:301`) | `struct io_uring_napi` / 1 | `CONFIG_NET_RX_BUSY_POLL` | 06 |
| 28 | `IORING_UNREGISTER_NAPI` | `io_unregister_napi()`(`io_uring/napi.c:345`) | 可为 NULL / 1 | 同上 | 06 |
| 29 | `IORING_REGISTER_CLOCK` | `io_register_clock()`(`io_uring/register.c:443`) | `struct io_uring_clock_register` / 0 | uring_lock | 13 / 本篇 |
| 30 | `IORING_REGISTER_CLONE_BUFFERS` | `io_register_clone_buffers()`(`io_uring/rsrc.c:1473`) | `struct io_uring_clone_buffers` / 1 | 内部放锁取源 ring 锁 | 07 |
| 31 | `IORING_REGISTER_SEND_MSG_RING` | `io_uring_register_send_msg_ring()`(`io_uring/register.c:1037`) | `struct io_uring_sqe` / 1 | **仅 blind**(有 ring 的 switch 没有此 case) | 14 / 本篇 |
| 32 | `IORING_REGISTER_ZCRX_IFQ` | `io_register_zcrx()`(`io_uring/zcrx.c:962`) | `struct io_uring_zcrx_ifq_reg` / 1 | `CONFIG_IO_URING_ZCRX` | 12 |
| 33 | `IORING_REGISTER_RESIZE_RINGS` | `io_register_resize_rings()`(`io_uring/register.c:510`) | `struct io_uring_params` / 1 | park SQ 线程时放锁;`mmap_lock + completion_lock` 下交换 | 01 |
| 34 | `IORING_REGISTER_MEM_REGION` | `io_register_mem_region()`(`io_uring/register.c:752`) | `struct io_uring_mem_region_reg` / 1 | `WAIT_ARG` 要求 ring 尚未启用 | 01 / 13 |
| 35 | `IORING_REGISTER_QUERY` | `io_query()`(`io_uring/query.c:128`) | `struct io_uring_query_hdr` 链表头 / **0** | 有 ring 与 blind 都可用,都不用锁 | 本篇 |
| 36 | `IORING_REGISTER_ZCRX_CTRL` | `io_zcrx_ctrl()`(`io_uring/zcrx.c:1600`) | `struct zcrx_ctrl` / 个数 | `CONFIG_IO_URING_ZCRX` | 12 |
| 37 | `IORING_REGISTER_BPF_FILTER` | 有 ring:`io_register_bpf_filter()`(`io_uring/bpf_filter.c:360`);blind:`io_register_bpf_filter_task()`(`io_uring/register.c:242`) | `struct io_uring_bpf` / 1 | 成功后把 `ctx->restrictions.bpf_filters->filters` 缓存到 `ctx->bpf_filters` | 16 / 本篇 |

### 3.3 fdinfo:从 `/proc/<pid>/fdinfo/<fd>` 到 ring 内部

```text
read("/proc/<pid>/fdinfo/<fd>")                       fs/proc/fd.c:23(seq_show)
 ├─ seq_printf("pos:/flags:/mnt_id:/ino:")              fs/proc/fd.c:57;show_fd_locks()
 └─ if (file->f_op->show_fdinfo) show_fdinfo(m, file)   fs/proc/fd.c:67
     └─ io_uring_show_fdinfo(m, file)                   io_uring/fdinfo.c:265(CONFIG_PROC_FS 下注册,io_uring/io_uring.c:2816)
         ├─ ctx = file->private_data;mutex_trylock(&ctx->uring_lock) 失败 → 不输出 io_uring 段
         └─ __io_uring_show_fdinfo(ctx, m)              io_uring/fdinfo.c:60
             ├─ SqMask/SqHead/SqTail/CachedSqHead/CqMask/CqHead/CqTail/CachedCqTail/SQEs + 每条 SQE 一行
             ├─ CQEs + 每条 CQE 一行(128B SQE / 32B CQE 的尾半部用 e0..e7 / extra1,extra2 展开)
             ├─ SQPOLL 环:SqThread(pid)/SqThreadCpu/SqTotalTime/SqWorkTime
             ├─ UserFiles + 每个固定文件的路径;UserBufs + 每个固定 buffer 的 addr/len
             ├─ PollList(cancel_table 中所有请求);CqOverflowList(completion_lock 下遍历)
             └─ napi_show_fdinfo()                      io_uring/fdinfo.c:34(仅 CONFIG_NET_RX_BUSY_POLL)
```

`seq_read_iter()` 在整个 show 期间持有 `seq_file->lock`(`fs/seq_file.c:183`),所以 `io_uring_show_fdinfo()` 用 `trylock` 而非 `mutex_lock`:注释明说是为了避免 seq 锁与 `uring_lock` 的 ABBA 死锁;代价是 ring 正忙时 `/proc` 读者只看到通用四行。按 `fdinfo.c` 的格式串推导(非实测)的无 SQPOLL、无固定文件、未启用 busy poll 的 io_uring 段(省略号表示逐项列表为空):

```text
SqMask:	0x3    SqHead:	0    SqTail:	0    CachedSqHead:	0
CqMask:	0x7    CqHead:	0    CqTail:	0    CachedCqTail:	0
SQEs:	0    CQEs:	0    UserFiles:	0    UserBufs:	0
SqThread:	-1    SqThreadCpu:	-1    SqTotalTime:	0    SqWorkTime:	0
PollList:
CqOverflowList:
```

(实际输出每个字段独占一行;这里为节省篇幅把字段并排。)有 SQE 时的行格式是 `%5u: opcode:%s, fd:%d, flags:%x, off:%llu, addr:0x%llx, rw_flags:0x%x, buf_index:%d user_data:%llu`(128B SQE 追加 `, e0:0x...` 到 `e7`),CQE 是 `%5u: user_data:%llu, res:%d, flags:%x`(大 CQE 追加 `, extra1:%llu, extra2:%llu`)。SQE 遍历对 `IORING_SETUP_NO_SQARRAY` 环直接用 `entry & sq_mask` 作索引,否则读 `sq_array[]`,索引越界或 opcode 非法则跳过;`SQE_MIXED` 环上 128B SQE 落在最后一项会打印 `corrupted sqe, wrapping 128B entry` 并停止。NAPI 段:`NAPI:\tdisabled`,或 `NAPI:\tenabled` + `napi tracking:\tstatic|dynamic` + `napi_busy_poll_dt:\t%llu` + `napi_prefer_busy_poll:\ttrue|false`(`io_uring/fdinfo.c:21(common_tracking_show_fdinfo)`)。

### 3.4 alloc_cache 的生命周期

```text
io_ring_ctx_alloc()                                   io_uring/io_uring.c:226
 ├─ io_alloc_cache_init(apoll_cache,  32, sizeof(struct async_poll),     0)
 ├─ io_alloc_cache_init(netmsg_cache, 128, sizeof(struct io_async_msghdr), offsetof(.., clear))
 ├─ io_alloc_cache_init(rw_cache,    128, sizeof(struct io_async_rw),    offsetof(.., clear))
 ├─ io_alloc_cache_init(cmd_cache,   128, sizeof(struct io_async_cmd),   sizeof(struct io_async_cmd))
 ├─ io_futex_cache_init()             io_uring/futex.c:37;io_rsrc_cache_init()  io_uring/rsrc.c:243 → node_cache / imu_cache
取:io_cache_alloc(cache, gfp)                       io_uring/alloc_cache.h:54
 ├─ io_alloc_cache_get():nr_cached > 0 → entries[--nr_cached]            io_uring/alloc_cache.h:33
 │    KASAN:kasan_mempool_unpoison_object(entry, elem_size) + memset(entry, 0, init_clear)
 └─ 否则 io_cache_alloc_new():kmalloc(elem_size, gfp);成功且 init_clear → memset 头部   io_uring/alloc_cache.c:36
存:io_cache_free(cache, obj)                        io_uring/alloc_cache.h:64
 ├─ io_alloc_cache_put():nr_cached < max_cached 且 kasan_mempool_poison_object() 成功 → entries[nr_cached++] = obj
 └─ 否则 kvfree(obj)
```

销毁:`io_ring_ctx_free()`(`io_uring/io_uring.c:2250`)→ `io_free_alloc_caches()`(`:216`)→ `io_alloc_cache_free()`(`io_uring/alloc_cache.c:5`),后者循环 `io_alloc_cache_get()` 逐个 `free(entry)` 再 `kvfree(entries)`。与 slab 的关系:alloc_cache 不是 slab 的替代,而是**在 slab 之上**再做一层 per-context 的免锁 LIFO(后进先出)栈 —— 取不到才 `kmalloc`,放不下才 `kvfree`,从而省掉热路径上的 slab 分配/释放(SLUB per-CPU 结构争用、`init_on_free` 清零等)。`io_alloc_cache_init()` 只分配指针数组(最多 128 × 8 字节),返回 `true` 表示失败(与常见约定相反,调用处用 `ret |=` 累加后统一判断)。`init_clear` 的意义是"新对象必须为零的头部":`cmd_cache` 传整个结构大小,因为 `io_uring_cmd_prep()` 直接往里写;`netmsg`/`rw` 只清到 `clear` 组之前,即 `iou_vec`(`rw` 还有 `bytes_done`)—— 这正是缓存对象里**可能仍持有 iovec 数组**(`vec.iovec != NULL`)的部分,清零后它看起来像"从未分配过 iovec";`clear` 组内字段由各 op 的 prep 路径逐个填写(推测:该组名即由此而来)。KASAN 下 `io_alloc_cache_put()` 先把对象标为 poison(`kasan_mempool_poison_object()` 返回 `false` 说明对象已被 poison,即双重释放,此时不入缓存、交给调用者真正释放),`io_alloc_cache_get()` 再 unpoison 并**无条件**重清头部,因为 KASAN 元数据可能占用对象开头;`io_alloc_cache_vec_kasan()`(`io_uring/rsrc.h:150`)在 KASAN 构建下总是释放 `vec`,避免缓存的 iovec 数组引用被 poison 的内存。

### 3.5 `IORING_REGISTER_QUERY`:沿单链表逐条应答

```text
用户态单链表:hdr0 {next_entry=&hdr1, query_data=&buf0, query_op=OPCODES, size=48, result=0}
              └─ hdr1 {next_entry=NULL, query_data=&buf1, query_op=ZCRX, size=64, result=0}
io_query() 沿 next_entry 逐条调用:                      io_uring/query.c:128
io_handle_query_entry(&buf, uhdr, &next)              io_uring/query.c:69
 1 copy_from_user(&hdr, uhdr)                      失败 → -EFAULT(整个系统调用失败)
 2 hdr.size > PAGE_SIZE                            → -E2BIG
 3 usize = hdr.size;hdr.size = min(hdr.size, sizeof(union io_query_data))
 4 query_op >= __IO_URING_QUERY_MAX                → result = -EOPNOTSUPP(仍回写 hdr)
 5 __resv 非 0 / result 非 0 / size 为 0           → result = -EINVAL
 6 copy_from_user(data, query_data, hdr.size)
 7 switch (query_op):io_query_ops / zcrx / zcrx_notif / scq 填 data,返回结构体大小
 8 result = 0;hdr.size = min(usize, res_size)
 9 copy_struct_to_user(query_data, usize, data, hdr.size):拷 hdr.size 字节,usize 其余清零;copy_to_user(uhdr, &hdr)
10 *next_entry = hdr.next_entry;返回 0(整条链失败才是 -EFAULT)
```

协议特点:(1)`nr_args` 必须为 0,所有信息都在用户态的链表里;(2)**每条查询有独立的 `result`**,不支持的 `query_op` 只让该条返回 `-EOPNOTSUPP`,链表继续走;(3)向后兼容靠 `copy_struct_to_user()` —— 用户按自己已知的大小 `usize` 提供缓冲区,内核最多写 `res_size` 字节并把 `[hdr.size, usize)` 清零,新版内核增加字段不会破坏旧程序;(4)`io_query()` 的 `while (uhdr)` 循环(§4.12)用 1000 条上限(`-ERANGE`)与 `fatal_signal_pending()`(`-EINTR`)防止链表成环或久留,每条之间 `cond_resched()`。四种查询的内容见 §4.12。

### 3.6 ring fd 上的 poll:`poll_wq` 的惰性激活

```text
应用 epoll_ctl(ADD, ring_fd) / poll([ring_fd])           内核
  └─ ep_item_poll() → vfs_poll() → io_uring_poll()          io_uring/io_uring.c:2344
       ├─ poll_wait(file, &ctx->poll_wq, wait):把 epoll 的 eppoll_entry 挂到 poll_wq
       ├─ !(int_flags & IO_RING_F_POLL_ACTIVATED) → io_activate_pollwq(ctx)   :2322
       │     completion_lock 下:已激活 或 poll_wq_task_work.func 已置 → 返回
       │     仅 IO_RING_F_TASK_COMPLETE 且 submitter_task 已定:排一个 task_work 给提交者
       ├─ rcu_read_lock():!__io_sqring_full(ctx) → EPOLLOUT | EPOLLWRNORM
       └─ __io_cqring_events_user(ctx) || io_has_work(ctx) → EPOLLIN | EPOLLRDNORM
提交者任务回到内核时运行 task_work:io_activate_pollwq_cb()   io_uring/io_uring.c:2305
 ├─ mutex_lock(uring_lock);int_flags |= IO_RING_F_POLL_ACTIVATED;mutex_unlock
 └─ wake_up_all(&ctx->poll_wq):补发"开始 poll 到激活之间"可能丢失的唤醒;percpu_ref_put
之后的唤醒源(POLL_ACTIVATED 置位后):
 ├─ __io_commit_cqring_flush() → io_poll_wq_wake()   io_uring/io_uring.c:531(io_cq_unlock_post() 每次填完 CQE 后都经过)
 ├─ io_req_local_work_add() → io_local_work_wake_poll()   io_uring/tw.c:182;处在 wake 处理函数内(IOU_F_TWQ_IN_WAKE)时改走 call_rcu_hurry()
 └─ io_register_enable_rings():SINGLE_ISSUER 环设置 submitter_task 后若已有 sleepers 立即激活   io_uring/register.c:288
```

为什么要"惰性激活":`poll_wq` 的每次唤醒都是一次 `__wake_up()`,在没有 poller 的 ring 上是纯开销;而 `IO_RING_F_TASK_COMPLETE` 环(`DEFER_TASKRUN`)的完成只发生在提交者任务自己的 task_work 里,内核无法在其他上下文原子地把"开始唤醒"与"已有 poller 睡眠"对齐,于是用一次 task_work 作为同步点 —— 回调注释原话:"Wake ups for some events between start of polling and activation might've been lost due to loose synchronisation",所以激活后 `wake_up_all()` 兜底,让 poller 醒来重新 `->poll()` 一次。非 `TASK_COMPLETE` 环没有这个同步手段,创建时直接置 `IO_RING_F_POLL_ACTIVATED`(`io_uring/io_uring.c:3108`)。`io_uring_poll()` 的注释还说明它**不**在此 flush CQ 溢出链表,否则会与 `ep->mtx` 形成 ABBA;用户看到 `EPOLLIN` 却没有 CQE 时,应自己调 `io_uring_enter()` 触发 flush。与 eventpoll 的交互遵循通用规则:`ep_poll_callback()`(`fs/eventpoll.c:1491`)按唤醒 key 里的 `EPOLLIN` 过滤事件,`EPOLL_URING_WAKE` 位用于识别 io_uring 自身发起的唤醒(13 篇)。

### 3.7 tracepoint 总表(`include/trace/events/io_uring.h`,共 17 个 `TRACE_EVENT`)

| tracepoint | 参数(`TP_PROTO`) | 触发点 | 说明 |
| ---------- | ---- | ---- | ---- |
| `io_uring_create` | `fd, ctx, sq_entries, cq_entries, flags` | `io_uring/io_uring.c:3192(trace_io_uring_create)` | `io_uring_setup()` 安装 fd 之后 |
| `io_uring_register` | `ctx, opcode, nr_files, nr_bufs, ret` | `io_uring/register.c:1127(trace_io_uring_register)` | 仅有 ring 的注册路径;`nr_files`/`nr_bufs` 是注册后的两张表大小 |
| `io_uring_file_get` | `req, fd` | `io_uring/io_uring.c:1694(trace_io_uring_file_get)` | 非固定文件取引用前 |
| `io_uring_queue_async_work` | `req, hashed` | `io_uring/io_uring.c:481(trace_io_uring_queue_async_work)` | 投递 io-wq 前 |
| `io_uring_defer` | `req` | `io_uring/io_uring.c:1445(trace_io_uring_defer)` | 请求被 drain 延后 |
| `io_uring_link` | `req, target_req` | `io_uring/io_uring.c:1995(trace_io_uring_link)` | 链接建立 |
| `io_uring_cqring_wait` | `ctx, min_events` | `io_uring/wait.c:273(trace_io_uring_cqring_wait)` | 进入 CQ 等待 |
| `io_uring_fail_link` | `req, link` | `io_uring/timeout.c:241(trace_io_uring_fail_link)` | 链接超时导致后续请求失败 |
| `io_uring_complete` | `ctx, req, cqe` | `io_uring/io_uring.c:840(trace_io_uring_complete)`、`:860(trace_io_uring_complete)` | 辅助 CQE(eventfd/msg_ring 等)填入 |
| `io_uring_submit_req` | `req` | `io_uring/io_uring.c:1985(trace_io_uring_submit_req)` | SQE 初始化完成、即将下发 |
| `io_uring_poll_arm` | `req, mask, events` | `io_uring/poll.c:735(trace_io_uring_poll_arm)` | armed poll 挂上 |
| `io_uring_task_add` | `req, mask` | `io_uring/poll.c:230(trace_io_uring_task_add)` | poll 结果经 task_work 投递 |
| `io_uring_req_failed` | `sqe, req, error` | `io_uring/io_uring.c:1938(trace_io_uring_req_failed)` | SQE 初始化失败(整条 SQE 字段都记) |
| `io_uring_cqe_overflow` | `ctx, user_data, res, cflags, ocqe` | `io_uring/io_uring.c:728(trace_io_uring_cqe_overflow)` | CQE 进入溢出链表 |
| `io_uring_task_work_run` | `tctx, count` | `io_uring/tw.c:124(trace_io_uring_task_work_run)` | 一轮 task_work 跑完 |
| `io_uring_short_write` | `ctx, fpos, wanted, got` | `io_uring/rw.c:1183(trace_io_uring_short_write)` | 短写 |
| `io_uring_local_work_run` | `ctx, count, loops` | `io_uring/tw.c:374(trace_io_uring_local_work_run)` | 本地(DEFER_TASKRUN)task_work 跑完 |

全部属于 `TRACE_SYSTEM io_uring`(`include/trace/events/io_uring.h:2`),路径 `/sys/kernel/tracing/events/io_uring/`。

### 3.8 与旧版本的差异

以下"旧版"描述来自公开的 5.15/6.x 资料,**未在本树核实**;7.3.9 的现状均已对照源码:

- 命令表:常见资料的 `IORING_REGISTER_*` 到 `IORING_REGISTER_CLOCK`(29)或 `CLONE_BUFFERS`(30)为止;本树枚举到 37,新增 `SEND_MSG_RING`、`ZCRX_IFQ`、`RESIZE_RINGS`、`MEM_REGION`、`QUERY`、`ZCRX_CTRL`、`BPF_FILTER` 七项,且 `RESTRICTIONS`/`BPF_FILTER`/`QUERY` 多出一个**不需要 ring**(`fd == -1`)的 blind 入口(`io_uring_register_blind()`,`io_uring/register.c:1079`),任务级限制挂在 `current->io_uring_restrict`(`include/linux/sched.h:1213`)而非只在 ctx 上。
- ring fd 的 poll:旧版资料中 `io_uring_poll()` 直接 `poll_wait(&ctx->cq_wait)` 并用 `io_cqring_events()` 判 `EPOLLIN`;本树改为独立的 `ctx->poll_wq` + `IO_RING_F_POLL_ACTIVATED` 惰性激活(§3.6),`EPOLLOUT` 用读真实 head 的 `__io_sqring_full()`。
- fdinfo 与 alloc_cache:本树 fdinfo 的 NAPI 段由 `CONFIG_NET_RX_BUSY_POLL` 控制(`io_uring/fdinfo.c:20`),`CONFIG_IO_URING_ZCRX` 只决定 `zcrx.o` 是否编译(`io_uring/Makefile:19`);`io_alloc_cache_init()` 带 `init_bytes` 参数、`io_alloc_cache_get()` 在 KASAN 下重清头部、`io_alloc_cache_free()` 用 `kvfree()`,旧资料里的版本只有 `max_nr`/`size` 两个参数。

## 4. 关键代码走读

### 4.1 `io_uring/register.c:1102(SYSCALL_DEFINE4)` —— 入口:剥标志、blind 分流、取锁与 trace

```c
SYSCALL_DEFINE4(io_uring_register, unsigned int, fd, unsigned int, opcode,
		void __user *, arg, unsigned int, nr_args)
{
	/* ctx、file、ret、use_registered_ring 为局部变量 */
	use_registered_ring = !!(opcode & IORING_REGISTER_USE_REGISTERED_RING);
	opcode &= ~IORING_REGISTER_USE_REGISTERED_RING;
	if (opcode >= IORING_REGISTER_LAST)
		return -EINVAL;
	if (fd == -1)
		return io_uring_register_blind(opcode, arg, nr_args);
	/* file = io_uring_ctx_get_file(fd, use_registered_ring);IS_ERR → PTR_ERR(file) */
	ctx = file->private_data;

	mutex_lock(&ctx->uring_lock);
	ret = __io_uring_register(ctx, opcode, arg, nr_args);
	trace_io_uring_register(ctx, opcode, ctx->file_table.data.nr,
				ctx->buf_table.nr, ret);
	mutex_unlock(&ctx->uring_lock);

	if (!use_registered_ring)
		fput(file);
	return ret;
}
```

`io_uring_ctx_get_file()`(`io_uring/io_uring.c:2665`)在 registered 模式下从 `current->io_uring->registered_rings[fd]` 取文件(`fd >= IO_RINGFD_REG_MAX` 为 `-EINVAL`),否则 `fget(fd)`;两者都要求 `io_is_uring_fops(file)`(比对 `f_op == &io_uring_fops`),否则 `-EOPNOTSUPP`/`-EBADF`。返回值:处理函数的返回值原样透传;registered 文件归 tctx 所有,只在非 registered 时 `fput`。trace 在 `uring_lock` 内、处理完之后记录,`nr_files`/`nr_bufs` 反映注册后的表大小,一条事件即可看出 `REGISTER_FILES` 等的效果。

### 4.2 `io_uring/register.c:800(__io_uring_register)` —— 三道闸与 37 路 switch

```c
static int __io_uring_register(struct io_ring_ctx *ctx, unsigned opcode,
			       void __user *arg, unsigned nr_args)
{
	int ret;
	if (WARN_ON_ONCE(percpu_ref_is_dying(&ctx->refs)))
		return -ENXIO;
	if (ctx->submitter_task && ctx->submitter_task != current)
		return -EEXIST;
	/* 禁用中的 ring 豁免自身限制,但不豁免从任务继承的限制 */
	if ((ctx->int_flags & IO_RING_F_REG_RESTRICTED) &&
	    (!(ctx->flags & IORING_SETUP_R_DISABLED) ||
	     (ctx->int_flags & IO_RING_F_RESTRICT_INHERITED))) {
		opcode = array_index_nospec(opcode, IORING_REGISTER_LAST);
		if (!test_bit(opcode, ctx->restrictions.register_op))
			return -EACCES;
	}

	switch (opcode) {
	case IORING_REGISTER_BUFFERS:
		ret = io_sqe_buffers_register(ctx, arg, nr_args, NULL);
		break;
	/* ... 其余 36 个 case,参数不合法时 ret = -EINVAL/-EFAULT 并 break ... */
	}
	return ret;
}
```

三道检查:(1)`percpu_ref_is_dying()` → `-ENXIO`,注释说明注册路径不再 quiesce 引用,靠系统调用层持有的 file 引用保证 ctx 不死;(2)`submitter_task` 已定(`IORING_SETUP_SINGLE_ISSUER` 且已 enable)而非本任务 → `-EEXIST`;(3)`IO_RING_F_REG_RESTRICTED` 时 opcode 必须在 `register_op` 位图里,但尚未启用的 ring 豁免**自己**注册的限制,以便创建者先注册限制再启用;`IO_RING_F_RESTRICT_INHERITED` 不豁免。`array_index_nospec()` 防越界 speculation。switch 中每个 case 自带参数校验(`!arg` → `-EFAULT`;`nr_args` 不匹配 → `-EINVAL`),§3.2 表里的"约定"就是这里硬编码的。

### 4.3 `io_uring/register.c:1079(io_uring_register_blind)` / `:1037(io_uring_register_send_msg_ring)` —— 无 ring 的四条命令与同步 MSG_RING

```c
	/* 开头:任务级 reg_registered 位图未命中 → -EACCES */
	switch (opcode) {
	case IORING_REGISTER_SEND_MSG_RING:
		return io_uring_register_send_msg_ring(arg, nr_args);
	case IORING_REGISTER_QUERY:
		return io_query(arg, nr_args);
	case IORING_REGISTER_RESTRICTIONS:
		return io_register_restrictions_task(arg, nr_args);
	case IORING_REGISTER_BPF_FILTER:
		return io_register_bpf_filter_task(arg, nr_args);
	}
	return -EINVAL;
```

```c
	/* sqe、req 为栈上变量;restrictions = current->io_uring_restrict */
	if (!arg || nr_args != 1)
		return -EINVAL;
	if (copy_from_user(&sqe, arg, sizeof(sqe)))
		return -EFAULT;
	/* no flags supported */
	if (sqe.flags)
		return -EINVAL;
	if (sqe.opcode != IORING_OP_MSG_RING)
		return -EINVAL;
	if (restrictions) {
		/* Apply per-task SQE policy to the embedded operation. */
		if (!io_check_restriction(restrictions, sqe.opcode, sqe.flags))
			return -EACCES;
		/* ... 填 req.opcode/flags/user_data 后 io_uring_run_bpf_filters(filters, &req) ... */
	}
	return io_uring_sync_msg_ring(&sqe);
```

blind 路径的限制检查用**任务级**位图,没有 `R_DISABLED` 豁免(没有 ring 也就没有"未启用"概念)。`IORING_REGISTER_SEND_MSG_RING` 不经过任何 SQ,直接向目标 ring 投一条 `IORING_OP_MSG_RING`:`arg` 指向完整的 `struct io_uring_sqe`,`opcode` 必须是 `MSG_RING`、`flags` 必须为 0(不支持 `IOSQE_*`);若任务有 SQE 级限制,先 `io_check_restriction()`(`io_uring/io_uring.h:221`)再用栈上 `io_kiocb` 跑 BPF 过滤器(16 篇)。`io_uring_sync_msg_ring()`(`io_uring/msg_ring.c:335`)只接受 `IORING_MSG_DATA`(`SEND_FD` 需要源 ring),`sqe->fd` 必须是 ring fd(`-EBADF`/`-EBADFD`),然后在 `IO_URING_F_UNLOCKED` 下调 `__io_msg_ring_data()` 投 CQE(14 篇)。返回 0 表示 CQE 已投递,负值为错误。

### 4.4 `io_uring/register.c:277(io_register_enable_rings)` / `:443(io_register_clock)` —— 启用 ring、选择时钟

```c
static int io_register_enable_rings(struct io_ring_ctx *ctx)
{
	if (!(ctx->flags & IORING_SETUP_R_DISABLED))
		return -EBADFD;
	if (ctx->flags & IORING_SETUP_SINGLE_ISSUER) {
		ctx->submitter_task = get_task_struct(current);
		/*
		 * Lazy activation attempts would fail if it was polled before
		 * submitter_task is set.
		 */
		if (wq_has_sleeper(&ctx->poll_wq))
			io_activate_pollwq(ctx);
	}
	/* Keep submitter_task store before clearing IORING_SETUP_R_DISABLED */
	smp_store_release(&ctx->flags, ctx->flags & ~IORING_SETUP_R_DISABLED);
	if (ctx->sq_data && wq_has_sleeper(&ctx->sq_data->wait))
		wake_up(&ctx->sq_data->wait);
	return 0;
}
```

`ENABLE_RINGS` 只对以 `IORING_SETUP_R_DISABLED` 创建的 ring 有效(`-EBADFD`),意义是"先注册限制/资源,再开放提交"。`SINGLE_ISSUER` 环在此确定 `submitter_task`,此后 §4.2 的 `submitter_task != current` 检查开始生效;与本文相关的是 `wq_has_sleeper(&ctx->poll_wq)`:若应用在启用前已 poll 过,`io_activate_pollwq()` 当时因 `submitter_task == NULL` 放弃(§4.14),这里补做。最后 `smp_store_release()` 清 `R_DISABLED`,与 `io_uring_enter()` 侧的 `smp_load_acquire(&ctx->flags)` 配对(01 篇);SQPOLL 线程若在等 ring 启用则唤醒。`REGISTER_CLOCK`:`nr_args` 必须为 0,`__resv[3]` 必须全零(`memchr_inv()`),`switch (reg.clockid)` 只接受 `CLOCK_MONOTONIC`(`ctx->clock_offset = 0`)与 `CLOCK_BOOTTIME`(`TK_OFFS_BOOT`),供绝对超时换算加偏移,其余 `-EINVAL`;`ctx->clockid` 供 `IORING_OP_TIMEOUT` 等读取(13 篇),可在 ring 生命期任何时候更改。

### 4.5 `io_uring/register.c:299(__io_register_iowq_aff)` / `:315(io_register_iowq_aff)` / `:347(io_unregister_iowq_aff)` / `:352(io_register_iowq_max_workers)` —— io-wq 的两组旋钮

```c
static __cold int __io_register_iowq_aff(struct io_ring_ctx *ctx,
					 cpumask_var_t new_mask)
{
	int ret;
	if (!(ctx->flags & IORING_SETUP_SQPOLL)) {
		ret = io_wq_cpu_affinity(current->io_uring, new_mask);
	} else {
		mutex_unlock(&ctx->uring_lock);	/* 锁序 sqd->lock → uring_lock */
		ret = io_sqpoll_wq_cpu_affinity(ctx, new_mask);
		mutex_lock(&ctx->uring_lock);
	}
	return ret;
}

/* io_register_iowq_aff():nr_args 是 cpumask 字节数,截到 cpumask_size();compat 走 compat_get_bitmap() */
	if (len > cpumask_size())
		len = cpumask_size();
#ifdef CONFIG_COMPAT
	if (in_compat_syscall())
		ret = compat_get_bitmap(cpumask_bits(new_mask),
					(const compat_ulong_t __user *)arg, len * 8);
	else
#endif
		ret = copy_from_user(new_mask, arg, len);
```

`io_register_iowq_aff()` 在拷贝失败时返回 `-EFAULT`,成功则调 `__io_register_iowq_aff()` 后 `free_cpumask_var()`。它真正设置的是 `tctx->io_wq->cpu_mask`(`io_wq_cpu_affinity()`,`io_uring/io-wq.c:1606`,要求是当前 cpuset 允许集的子集,否则 `-EINVAL`),新 worker 创建/唤醒时 `io_wq_worker_cpus()`(`io_uring/io-wq.c:747`)取 cpuset 与 `cpu_mask` 的交集再 `set_cpus_allowed_ptr()`。非 SQPOLL 环作用于 `current->io_uring`(调用者自己的 io-wq);SQPOLL 环的 io-wq 属于 SQ 线程,必须 park 它(`io_sqpoll_wq_cpu_affinity()`,`io_uring/sqpoll.c:595`),而 park 需要 `sqd->lock`,锁序是 `sqd->lock → uring_lock`,所以先放 `uring_lock`。`UNREGISTER` 即传 `NULL` 掩码 → 恢复 `cpu_possible_mask`。`io_register_iowq_max_workers()`:`copy_from_user` 两个 `__u32`(0 表示不改)、`> INT_MAX` 拒绝;写入 `ctx->iowq_limits[]` 并置 `IO_RING_F_IOWQ_LIMITS_SET`(供以后加入的任务使用);SQPOLL 环按同样的放锁顺序取 `sqd->lock`、用 SQ 线程的 tctx,否则用 `current->io_uring`;`io_wq_max_workers()`(`io_uring/io-wq.c:1637`)返回旧值并 `copy_to_user` 回填;最后非 SQPOLL 环在 `tctx_lock` 下把新上限传播到 `ctx->tctx_list` 上**所有**已注册任务。

### 4.6 `io_uring/register.c:201(io_register_restrictions_task)` / `:242(io_register_bpf_filter_task)` —— 任务级限制与过滤器

```c
	/* Disallow if task already has registered restrictions */
	if (current->io_uring_restrict)
		return -EPERM;
	/* Similar to seccomp, disallow setting a filter if task_no_new_privs
	 * is false and we're not CAP_SYS_ADMIN. */
	if (!task_no_new_privs(current) &&
	    !ns_capable_noaudit(current_user_ns(), CAP_SYS_ADMIN))
		return -EACCES;
	if (nr_args != 1)
		return -EINVAL;
	if (copy_from_user(&tres, arg, sizeof(tres)))
		return -EFAULT;
	if (tres.flags)
		return -EINVAL;
	if (!mem_is_zero(tres.resv, sizeof(tres.resv)))
		return -EINVAL;
	/* ... kzalloc_obj(*res) → io_parse_restrictions(ures->restrictions, tres.nr_res, res)
	     失败 kfree;成功 current->io_uring_restrict = res ... */
```

两个 blind 命令共享同一套"类似 seccomp"的准入规则:任务必须已 `no_new_privs` 或具备 `CAP_SYS_ADMIN`,否则 `-EACCES`;`nr_args` 必须为 1。`RESTRICTIONS` 版本只允许设置一次(`-EPERM`),之后该任务创建的每个 ring 都继承这份限制(`io_ctx_restriction_clone()`,`io_uring/io_uring.c:3059`),`fork` 时由 `__io_uring_fork()` 深拷贝(15 篇);`ures->restrictions` 是紧跟在头后面的内联数组,`io_parse_restrictions()`(`io_uring/register.c:111`)逐项解析 `REGISTER_OP`/`SQE_OP`/`SQE_FLAGS_ALLOWED`/`SQE_FLAGS_REQUIRED` 四类条目并置 `op_registered`/`reg_registered`。`BPF_FILTER` 版本若任务尚无 `io_restriction` 则新建一份,`io_register_bpf_filter()` 失败时释放新建的那份、保留原有的;成功后任务的 SQE(包括 §4.3 的内嵌 SQE)都要过这些过滤器。

### 4.7 `io_uring/fdinfo.c:265(io_uring_show_fdinfo)` / `:60(__io_uring_show_fdinfo)` / `:34(napi_show_fdinfo)` —— 导出 ring 状态

```c
__cold void io_uring_show_fdinfo(struct seq_file *m, struct file *file)
{
	struct io_ring_ctx *ctx = file->private_data;

	/* Avoid ABBA deadlock between the seq lock and the io_uring mutex */
	if (mutex_trylock(&ctx->uring_lock)) {
		__io_uring_show_fdinfo(ctx, m);
		mutex_unlock(&ctx->uring_lock);
	}
}

/* __io_uring_show_fdinfo():sq_head/sq_tail 等已用 READ_ONCE 从共享环读出 */
	seq_printf(m, "SqMask:\t0x%x\n", sq_mask);
	seq_printf(m, "SqHead:\t%u\n", sq_head);
	/* ... SqTail / CachedSqHead(data_race)/ CqMask / CqHead / CqTail / CachedCqTail ... */
	seq_printf(m, "SQEs:\t%u\n", sq_tail - sq_head);
	sq_entries = min(sq_tail - sq_head, ctx->sq_entries);
	for (i = 0; i < sq_entries; i++) {
		if (ctx->flags & IORING_SETUP_NO_SQARRAY)
			sq_idx = entry & sq_mask;
		else
			sq_idx = READ_ONCE(ctx->sq_array[entry & sq_mask]);
		if (sq_idx > sq_mask)
			continue;
		/* ... 取 sqe、校验 opcode(array_index_nospec)、处理 128B 尾半部、seq_printf 一行、cond_resched() ... */
	}
```

入口由 `fs/proc/fd.c:67` 的 `file->f_op->show_fdinfo(m, file)` 调用,调用者已持 file 引用,不再 `get_file`。`mutex_trylock()` 失败就静默跳过整个 io_uring 段。`__io_uring_show_fdinfo()` 在 `uring_lock` 下读 `cached_sq_head`/`cached_cq_tail` 时仍用 `data_race()` 标注,因为 `sq.tail`/`cq.head` 由用户态改,注释承认"ring 正忙时数值可能不精确,但这些信息主要用于排查卡死"。每条 SQE/CQE 之后 `cond_resched()` 避免长期占 CPU。后半段:`SQPOLL` 环在 RCU 下取 `sq->thread`,`get_task_struct` 后 `io_sq_cpu_usec()`(`io_uring/sqpoll.c:198`)取系统态 CPU 时间,`task_pid_nr_ns()` 按 `/proc` 实例的 pid namespace 输出 pid;`UserFiles` 用 `seq_file_path()`(`fs/seq_file.c:498`)打印路径;`PollList` 遍历 `cancel_table` 的每个 hash bucket;`CqOverflowList` 在 `completion_lock` 下遍历;最后 `napi_show_fdinfo()`:它整体包在 `#ifdef CONFIG_NET_RX_BUSY_POLL`(`io_uring/fdinfo.c:20`)里,未启用时是空函数;启用时 `READ_ONCE(ctx->napi_track_mode)`(收包路径可能在无 `uring_lock` 下改它)为 `INACTIVE` 则输出 `NAPI:\tdisabled`,`DYNAMIC`/`STATIC` 则调 `common_tracking_show_fdinfo()`(`io_uring/fdinfo.c:21`)输出 `NAPI:\tenabled`、`napi tracking`、`napi_busy_poll_dt`(微秒)与 `napi_prefer_busy_poll`,其他值输出 `NAPI:\tunknown mode (%u)`。`napi_track_mode` 由 `IORING_REGISTER_NAPI` 设置(`io_uring/napi.c:301`)。

### 4.8 `io_uring/alloc_cache.h:21(io_alloc_cache_put)` / `io_uring/alloc_cache.h:33(io_alloc_cache_get)` / `io_uring/alloc_cache.c:36(io_cache_alloc_new)` —— 热路径三步

```c
static inline bool io_alloc_cache_put(struct io_alloc_cache *cache,
				      void *entry)
{
	if (cache->nr_cached < cache->max_cached) {
		if (!kasan_mempool_poison_object(entry))
			return false;
		cache->entries[cache->nr_cached++] = entry;
		return true;
	}
	return false;
}

static inline void *io_alloc_cache_get(struct io_alloc_cache *cache)
{
	if (cache->nr_cached) {
		void *entry = cache->entries[--cache->nr_cached];

#if defined(CONFIG_KASAN)
		kasan_mempool_unpoison_object(entry, cache->elem_size);
		if (cache->init_clear)
			memset(entry, 0, cache->init_clear);
#endif
		return entry;
	}

	return NULL;
}

/* io_cache_alloc_new():obj = kmalloc(cache->elem_size, gfp);成功且 init_clear → memset(obj, 0, init_clear) */
```

`io_alloc_cache_put()` 返回 `bool`:**true 表示对象已被缓存接管**,false 表示缓存已满(或 KASAN 检测到对象已被 poison),调用者必须自己释放 —— 这就是 `io_cache_free()`(`io_uring/alloc_cache.h:64`)`if (!io_alloc_cache_put(cache, obj)) kvfree(obj)` 的由来,也是各回收函数(`io_rw_recycle()`、`io_netmsg_recycle()`)在 put 失败时走慢路径清理 `vec` 的原因。`io_alloc_cache_get()` 从栈顶弹出,没有锁:所有访问者都在 `uring_lock` 下(`apoll_cache` 用 `GFP_ATOMIC` 分配但同样只在持锁路径回收)。`io_cache_alloc_new()` 是慢路径:`kmalloc(elem_size)`,随后按 `init_clear` 清头部 —— `kmalloc` 本身不清零,所以这一步是 `vec.iovec == NULL` 语义的来源。`io_cache_alloc()`(`io_uring/alloc_cache.h:54`)把两者组合:先 `get`,没有再 `alloc_new`。

### 4.9 `io_uring/alloc_cache.c:21(io_alloc_cache_init)` / `:5(io_alloc_cache_free)` —— 建栈与销毁

```c
/* returns false if the cache was initialized properly */
bool io_alloc_cache_init(struct io_alloc_cache *cache,
			 unsigned max_nr, unsigned int size,
			 unsigned int init_bytes)
{
	cache->entries = kvmalloc_array(max_nr, sizeof(void *), GFP_KERNEL);
	if (!cache->entries)
		return true;

	cache->nr_cached = 0;
	cache->max_cached = max_nr;
	cache->elem_size = size;
	cache->init_clear = init_bytes;
	return false;
}

/* io_alloc_cache_free(cache, free):entries 为 NULL 直接返回;否则
 *   while ((entry = io_alloc_cache_get(cache)) != NULL) free(entry);
 *   kvfree(cache->entries); cache->entries = NULL; */
```

`io_alloc_cache_init()` 不预分配对象;返回值语义反直觉:`true` 代表失败,`io_ring_ctx_alloc()` 用 `ret |= ...` 累加后 `if (ret) goto free_ref`。`entries` 未初始化(`NULL`)时 `io_alloc_cache_free()` 直接返回,所以 `io_free_alloc_caches()` 可无条件调用。销毁时用 `io_alloc_cache_get()` 而非直接遍历数组,是为了复用 KASAN 的 unpoison;`free` 回调由使用者提供:多数是 `kfree`,`imu_cache` 是 `kvfree`(大 imu 走 `kvmalloc_flex`),`netmsg`/`rw`/`cmd` 是各自的 `io_*_cache_free()` 先释放 `vec` 再 `kfree`(`io_uring/net.c:2022`、`io_uring/rw.c:1379`、`io_uring/uring_cmd.c:18`)。

### 4.10 `io_uring/io_uring.c:180(io_req_add_to_cache)` / `:1041(__io_alloc_req_refill)` —— 请求缓存:借用 `comp_list` 的栈

```c
static inline void io_req_add_to_cache(struct io_kiocb *req, struct io_ring_ctx *ctx)
{
	if (IS_ENABLED(CONFIG_KASAN))
		io_poison_cached_req(req);
	wq_stack_add_head(&req->comp_list, &ctx->submit_state.free_list);
}

__cold bool __io_alloc_req_refill(struct io_ring_ctx *ctx)
	__must_hold(&ctx->uring_lock)
{
	gfp_t gfp = GFP_KERNEL | __GFP_NOWARN | __GFP_ZERO;
	void *reqs[IO_REQ_ALLOC_BATCH];
	int nr_reqs = ARRAY_SIZE(reqs);
	/* 批量分配 all-or-nothing,失败则退化为单个 */
	if (!kmem_cache_alloc_bulk(req_cachep, gfp, nr_reqs, reqs)) {
		reqs[0] = kmem_cache_alloc(req_cachep, gfp);
		if (!reqs[0])
			return false;
		nr_reqs = 1;
	}
	percpu_ref_get_many(&ctx->refs, nr_reqs);
	ctx->nr_req_allocated += nr_reqs;
	while (nr_reqs--)
		io_req_add_to_cache(reqs[nr_reqs], ctx);
	return true;
}
```

请求对象 `io_kiocb` 不走 `io_alloc_cache`:它本身就有 `comp_list`(`io_wq_work_node`),完成的请求在 `io_free_batch_list()`(`io_uring/io_uring.c:1158`)末尾被 `io_req_add_to_cache()` 头插进 `submit_state.free_list`(以头的 `next` 为栈顶的单链表),提交路径 `io_alloc_req()`(`io_uring/io_uring.h:598`)→ `io_extract_req()`(`io_uring/io_uring.h:589`)用 `wq_stack_extract()` 弹出。缓存为空时 `__io_alloc_req_refill()` 一次从 `req_cachep` 批量分配 `IO_REQ_ALLOC_BATCH`(8)个(`__GFP_ZERO`),批量失败则退化为单个;每个请求对应一份 `ctx->refs`,记录在 `nr_req_allocated`,ring 退出时 `__io_req_caches_free()`(`io_uring/io_uring.c:2227`)逐个 `kmem_cache_free()` 并 `percpu_ref_put_many()` 归还。`req_cachep` 带 `SLAB_TYPESAFE_BY_RCU`(`io_uring/io_uring.c:3358`):请求对象经 `kmem_cache_free()` 归还后其内存只会被同类型的分配复用,RCU 读者(如取消表查找)不会读到被改作他用的页;缓存里放"已完成"请求则靠 `uring_lock` 串行化,加上 KASAN 下 `io_poison_cached_req()` 把关键指针写成 `IO_URING_PTR_POISON`,悬垂访问会被立刻发现。

### 4.11 `io_uring/slist.h:44(wq_list_cut)` —— O(1) 摘段,io-wq 取活的核心

```c
static inline void wq_list_cut(struct io_wq_work_list *list,
			       struct io_wq_work_node *last,
			       struct io_wq_work_node *prev)
{
	/* first in the list, if prev==NULL */
	if (!prev)
		WRITE_ONCE(list->first, last->next);
	else
		prev->next = last->next;

	if (last == list->last)
		list->last = prev;
	last->next = NULL;
}
```

slist 的所有操作都要求调用者持有保护该链表的锁(io-wq 的 `acct->lock`、io_uring 的 `uring_lock`),本身不加锁;`WRITE_ONCE(list->first, ...)` 与 `wq_list_empty()` 的 `READ_ONCE` 配对,让锁外窥探队列是否为空的路径不读到撕裂值。`wq_list_cut()` 把 `[first, last]` 一段摘下:`prev == NULL` 时 `last` 就是表头,否则接回 `prev`;若 `last` 是表尾则修正 `last` 指针;最后把 `last->next` 置 NULL 让被摘的一段自成一条链。`io_get_next_work()`(`io_uring/io-wq.c:529`)利用这一性质:`wq_list_for_each(node, prev, &acct->work_list)` 遍历待办队列,非 hash 工作直接 `wq_list_del()`;hash 工作则 `tail = wq->hash_tail[hash]`,在 `test_and_set_bit(hash, &wq->hash->map)` 成功(该 hash 尚无 worker 在跑)时 `wq_list_cut(&acct->work_list, &tail->list, prev)` 把从该项到 `hash_tail[hash]` 的一段同 hash 工作整体摘下并清 `hash_tail[hash]`,失败则记下 `stall_hash` 继续找其他可跑项。入队侧 `io_wq_insert_work()`(`io_uring/io-wq.c:1118`)对非 hash 工作 `wq_list_add_tail()`,对 hash 工作 `wq_list_add_after()` 插到 `hash_tail[hash]` 之后并更新尾指针,因此同 hash 工作总是相邻;worker 跑完一个工作后用 `wq_next_work()`(`io_uring/slist.h:82`)顺着 `list.next` 取链接的下一个(`__io_assign_current_work()`,`io_uring/io-wq.c:587`)。`wq_list_for_each(pos, prv, head)`(`io_uring/slist.h:10`)是唯一同时维护 `prev` 的遍历宏,供需要删除的循环使用;`wq_list_del()` 只是 `wq_list_cut()` 的别名(`io_uring/slist.h:66`)。

### 4.12 `io_uring/query.c:69(io_handle_query_entry)` / `:19(io_query_ops)` —— 单条查询的校验、分发与回写

```c
	usize = hdr.size;                         /* 用户给的缓冲区大小 */
	hdr.size = min(hdr.size, IO_MAX_QUERY_SIZE);
	udata = u64_to_user_ptr(hdr.query_data);
	if (hdr.query_op >= __IO_URING_QUERY_MAX) {
		ret = -EOPNOTSUPP;
		goto out;
	}
	if (!mem_is_zero(hdr.__resv, sizeof(hdr.__resv)) || hdr.result || !hdr.size)
		goto out;                          /* ret 初值 -EINVAL */
	if (copy_from_user(data, udata, hdr.size))
		return -EFAULT;
	switch (hdr.query_op) {
	case IO_URING_QUERY_OPCODES:
		ret = io_query_ops(data);
		break;
	/* ... ZCRX → io_query_zcrx();ZCRX_EVENT → io_query_zcrx_notif();SCQ → io_query_scq() ... */
	}
	if (ret >= 0) {                          /* 负值是错误;非负是结果结构体大小(超过缓冲区则 -EFAULT) */
		res_size = ret;
		ret = 0;
	}
out:
	hdr.result = ret;
	hdr.size = min_t(size_t, usize, res_size);
	/* copy_struct_to_user(udata, usize, data, hdr.size, NULL);copy_to_user(uhdr, &hdr);*next_entry = hdr.next_entry */
```

`io_query()` 不需要 ring,也不需要任何锁 —— 它只读编译期常量;栈上 `union io_query_data entry_buffer` 只清零一次,后续条目复用(本函数按 `hdr.size` 从用户态覆盖前半部分,再由处理函数填满)。返回值:整条链全部成功为 0;任何一条 `copy_from_user`/`copy_to_user` 失败为 `-EFAULT`(此时前面条目可能已回写);`IORING_REGISTER_QUERY` 在有 ring 的 switch 里同样调用它(`io_uring/register.c:1014`),两种方式任选。单条处理:开头 `hdr.size > PAGE_SIZE` 直接 `-E2BIG` 中止整条链;未知 `query_op`、非零 `__resv`、调用者未清零的 `result`、`size == 0` 都只把负值写进**本条**的 `result` 然后 `goto out` 正常回写。`hdr.size` 先被钳到 `sizeof(union io_query_data)`,因为内核缓冲区只有这么大;用户给的 `usize` 更大也没关系 —— `copy_struct_to_user()`(`include/linux/uaccess.h:490`)拷 `min(usize, hdr.size)` 字节并把 `[hdr.size, usize)` 清零。`io_query_ops()` 填 `struct io_uring_query_opcode`:`IORING_OP_LAST`、`IORING_REGISTER_LAST`、四组合法标志位 `IORING_FEAT_FLAGS`(`io_uring/io_uring.h:36`)、`IORING_SETUP_FLAGS`(`:55`)、`IORING_ENTER_FLAGS`(`:77`)、`SQE_VALID_FLAGS`(`:87`)—— 与 `io_uring_setup()`/`io_uring_enter()`/`io_init_req()` 的校验共用同一来源,用户态库据此可在 `io_uring_setup()` 之前得知内核支持哪些 `IORING_SETUP_*`。另外三种查询:`io_query_zcrx()`(`io_uring/query.c:34`)返回 zcrx 注册/区域标志、ctrl opcode 数、refill queue 头大小 `sizeof(struct zcrx_rq_hdr)` 与对齐 `L1_CACHE_BYTES`;`io_query_zcrx_notif()`(`:48`)返回事件类型掩码与 `struct zcrx_stats` 的大小/对齐;`io_query_scq()`(`:60`)返回 `sizeof(struct io_rings)` 与 `SMP_CACHE_BYTES` —— 把用户态必须与内核保持一致的布局常量暴露出来(推测:用于用户态自建 ring 布局或 zcrx 区域映射)。

### 4.13 `io_uring/io_uring.c:2344(io_uring_poll)` —— ring fd 的 `->poll`

```c
static __poll_t io_uring_poll(struct file *file, poll_table *wait)
{
	struct io_ring_ctx *ctx = file->private_data;
	__poll_t mask = 0;

	poll_wait(file, &ctx->poll_wq, wait);   /* 其 smp_mb() 与唤醒侧 wq_has_sleeper() 配对 */
	/* A stale flag only causes a redundant activation attempt. */
	if (unlikely(!(data_race(ctx->int_flags) & IO_RING_F_POLL_ACTIVATED)))
		io_activate_pollwq(ctx);

	rcu_read_lock();
	if (!__io_sqring_full(ctx))
		mask |= EPOLLOUT | EPOLLWRNORM;
	/* 注释:此处不 flush 溢出 CQE,否则与 ep->mtx 形成 ABBA;留给 io_uring_enter() */
	if (__io_cqring_events_user(ctx) || io_has_work(ctx))
		mask |= EPOLLIN | EPOLLRDNORM;
	rcu_read_unlock();
	return mask;
}
```

输入:`wait` 可为 NULL(select/poll 的"只看掩码"调用)。`poll_wait()`(`include/linux/poll.h:42`)把调用者的 `poll_table_entry` 挂到 `ctx->poll_wq`,其 `smp_mb()` 与唤醒侧的 `wq_has_sleeper()` 配对,所以紧接着检查 `IO_RING_F_POLL_ACTIVATED`:`data_race()` 读到旧值只会多做一次无害的激活尝试。掩码:`EPOLLOUT | EPOLLWRNORM` 表示 SQ 未满(`__io_sqring_full()` 刻意读真实的 `sq.head` 而非 `cached_sq_head`,因为 SQPOLL 线程可能已取走条目但未提交 head,`io_uring/io_uring.h:513`);`EPOLLIN | EPOLLRDNORM` 表示 CQ 里有未消费的 CQE(`__io_cqring_events_user()`,`io_uring/wait.h:53`)或内核还有待处理的工作(`io_has_work()`:CQ 溢出待 flush 或本地 task_work 待跑,`io_uring/io_uring.h:645`)—— 后者在 `DEFER_TASKRUN` 环上很重要:CQE 要等提交者进内核跑 task_work 才会出现,poll 把"有本地工作"也报成可读,推应用去调 `io_uring_enter()`。整个函数在 RCU 读锁下读环,不取 `uring_lock`,这是它可以在任何上下文调用的原因。

### 4.14 `io_uring/io_uring.c:2322(io_activate_pollwq)` / `:2305(io_activate_pollwq_cb)` —— 用一次 task_work 完成激活

```c
__cold void io_activate_pollwq(struct io_ring_ctx *ctx)
{
	spin_lock(&ctx->completion_lock);
	/* already activated or in progress */
	if ((ctx->int_flags & IO_RING_F_POLL_ACTIVATED) || ctx->poll_wq_task_work.func)
		goto out;
	if (WARN_ON_ONCE(!(ctx->int_flags & IO_RING_F_TASK_COMPLETE)) || !ctx->submitter_task)
		goto out;
	/* 只有提交者完成任务,注入一次 task_work 即可与它同步 */
	init_task_work(&ctx->poll_wq_task_work, io_activate_pollwq_cb);
	percpu_ref_get(&ctx->refs);
	if (task_work_add(ctx->submitter_task, &ctx->poll_wq_task_work, TWA_SIGNAL))
		percpu_ref_put(&ctx->refs);
out:
	spin_unlock(&ctx->completion_lock);
}

static __cold void io_activate_pollwq_cb(struct callback_head *cb)
{
	struct io_ring_ctx *ctx = container_of(cb, struct io_ring_ctx, poll_wq_task_work);
	mutex_lock(&ctx->uring_lock);
	ctx->int_flags |= IO_RING_F_POLL_ACTIVATED;
	mutex_unlock(&ctx->uring_lock);
	wake_up_all(&ctx->poll_wq);	/* 补发激活前可能丢失的唤醒,见 §3.6 */
	percpu_ref_put(&ctx->refs);
}
```

`io_activate_pollwq()` 在 `completion_lock` 下做全部判断:`poll_wq_task_work` 只有一个槽,`func` 非空就代表"已排队"(`init_task_work()` 之后、task_work 运行前不会被清),这阻止多个 CPU 同时 poll 时重复排队;`completion_lock` 也是 CQE 提交用的锁,保证与 `__io_commit_cqring_flush()` 读 `POLL_ACTIVATED` 的路径串行。三个前提:未激活、`IO_RING_F_TASK_COMPLETE`(`WARN_ON_ONCE` 守卫:其他环创建时就该已激活)、`submitter_task` 已定(`SINGLE_ISSUER` 环启用前为 NULL,启用时补做,§4.4)。`task_work_add()` 带 `TWA_SIGNAL` 让目标任务即使在中断/用户态也尽快回来处理;失败(任务已退出)则放回引用。回调在提交者任务的 task_work 上下文运行:取 `uring_lock` 置位、`wake_up_all()` 补发丢失的唤醒、放回引用 —— 先置位后唤醒的顺序覆盖了"置位与唤醒之间"的窗口:此后任何 CQE 提交都会走 `io_poll_wq_wake()`。

## 5. 配置与开关

| Kconfig | 影响 | 位置 |
| ------- | ---- | ---- |
| `CONFIG_IO_URING` | 整个子系统(`obj-$(CONFIG_IO_URING)` 包含 `register.o`、`alloc_cache.o`、`query.o` 等);`select IO_WQ`;`EXPERT` 下可关闭。`CONFIG_GCOV_PROFILE_URING` 给整个目录开 GCOV 覆盖率;`CONFIG_FUTEX` 决定 `futex.o` 与 `ctx->futex_cache` | `init/Kconfig:1965`、`:1974`、`io_uring/Makefile:9`、`:21`、`include/linux/io_uring_types.h:476` |
| `CONFIG_PROC_FS` | `fdinfo.o` 是否编译、`io_uring_fops.show_fdinfo` 是否注册;关闭后 `/proc/<pid>/fdinfo` 只有通用四行 | `io_uring/Makefile:25`、`io_uring/io_uring.c:2815` |
| `CONFIG_NET_RX_BUSY_POLL` | `napi.o` 编译与 fdinfo 的 NAPI 段;也是 `CONFIG_IO_URING_ZCRX` 的依赖 | `io_uring/Makefile:23`、`io_uring/fdinfo.c:20`、`io_uring/Kconfig:6` |
| `CONFIG_IO_URING_ZCRX` | `zcrx.o`(`IORING_REGISTER_ZCRX_IFQ`/`ZCRX_CTRL` 的实现);`def_bool y`,依赖 `PAGE_POOL`、`INET`、`NET_RX_BUSY_POLL`;fdinfo 无对应条件段 | `io_uring/Kconfig:6`、`io_uring/Makefile:19` |
| `CONFIG_IO_URING_BPF` / `CONFIG_IO_URING_BPF_OPS` | `bpf_filter.o`(`IORING_REGISTER_BPF_FILTER`)/`bpf-ops.o`;关闭时 `io_register_bpf_filter()` 为内联 `-EINVAL`,`io_uring_run_bpf_filters()` 恒返回 0 | `io_uring/Kconfig:13`、`:18`、`io_uring/bpf_filter.h:34` |
| `CONFIG_KASAN` | 缓存对象 put 时 poison、get 时 unpoison 并重清 `init_clear` 头部;`io_req_add_to_cache()` 写毒指针;回收时总是释放 `vec` | `io_uring/alloc_cache.h:43`、`io_uring/rsrc.h:150` |
| `CONFIG_COMPAT` | `IORING_REGISTER_IOWQ_AFF` 的 `compat_get_bitmap()` 分支 | `io_uring/register.c:329` |

tracepoint 见 §3.7,全部无 Kconfig 门控;sysctl `kernel.io_uring_disabled`/`io_uring_group` 只影响 `io_uring_setup()`,见 01 篇。

## 6. 与其他模块的交互

### 6.1 上下游关系

```text
上游(谁调用)
 ├─ 系统调用:io_uring_register(2)(本篇);io_uring_enter(2) 的 REGISTERED_RING 与本篇共用 io_uring_ctx_get_file()
 └─ /proc 与 poll:fs/proc/fd.c seq_show → io_uring_fops.show_fdinfo;vfs_poll → io_uring_fops.poll
    io_uring_setup():io_ctx_restriction_clone() 继承 current->io_uring_restrict;io_ring_ctx_alloc() 建各 alloc_cache
本模块依赖
 ├─ mm:kmalloc/kvmalloc_array/kvfree、kmem_cache_create/alloc_bulk、kasan_mempool_*、copy_struct_to_user(uaccess)
 ├─ VFS:anon_inode 文件、fget/fput、file->private_data、poll_wait、seq_file;同步:uring_lock/completion_lock/tctx_lock/sqd->lock、task_work_add、RCU、percpu_ref
 └─ sched/current:current->io_uring(registered_rings、io_wq)、current->io_uring_restrict、task_no_new_privs
下游(谁被本模块调用)
 ├─ register 命令的实现:rsrc.c(07)、kbuf.c(08)、eventfd.c(13)、napi.c(06)、zcrx.c(12)、tctx.c(15)、cancel.c(14)、bpf_filter.c(16)、filetable.c(07)、io-wq.c(05)、sqpoll.c(06)、msg_ring.c(14)、memmap.c(01)
 └─ 缓存使用者:rw.c/net.c/uring_cmd.c/poll.c/futex.c/rsrc.c 的 async_data 与 rsrc 节点;slist 使用者:io-wq.c、io_uring.c、rw.c
```

| 模块 | 交互点 | 详见 |
| ---- | ---- | ---- |
| SLUB / kmalloc | alloc_cache 在 `kmalloc`/`kvfree` 之上做 per-context 栈;`req_cachep` 是 `SLAB_TYPESAFE_BY_RCU` 的 kmem_cache | [13-mm-slub.md](../memory/13-mm-slub.md) |
| wait queue / poll | `poll_wait()` 把 poller 挂到 `poll_wq`;`__io_wq_wake()` 以 `EPOLLIN \| EPOLL_URING_WAKE` 为 key 唤醒;`wq_has_sleeper()` 与 `smp_mb()` 配对;`data_race()`/`READ_ONCE` 读共享环、`SLAB_TYPESAFE_BY_RCU` | [49-wait-queue.md](../sync/49-wait-queue.md)、[03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md) |
| `/proc` 与 `file_operations` | `fdinfo` 的通用四行与 `show_fdinfo` 回调约定 | [14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)、[17-vfs-file.md](../vfs/17-vfs-file.md) |
| task_work / CQ 主干 | `io_activate_pollwq()` 向提交者注入 task_work;`io_cq_unlock_post()` → `io_commit_cqring_flush()` → `io_poll_wq_wake()` | [15-io-uring-task-work.md](./15-io-uring-task-work.md)、[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) |

### 6.2 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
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
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query(本篇) |

## 7. 参考资料

- `include/uapi/linux/io_uring.h`:`enum io_uring_register_op`(:652 起)每个 opcode 的注释、`struct io_uring_restriction`/`io_uring_task_restriction`、`IORING_REGISTER_USE_REGISTERED_RING`(:218 的注释说明了 `IORING_SETUP_REGISTERED_FD_ONLY`)。
- `include/uapi/linux/io_uring/query.h`:`IORING_REGISTER_QUERY` 的头文件,各结果结构体字段注释即 ABI 说明。
- `Documentation/filesystems/proc.rst` §3.8(`/proc/<pid>/fdinfo/<fd>`,:2032 起):通用四行 `pos/flags/mnt_id/ino` 的定义;io_uring 的专有段未在该文档中列出,以 `io_uring/fdinfo.c` 为准。
- `Documentation/admin-guide/sysctl/kernel.rst`:`io_uring_disabled`(:496)、`io_uring_group`;`Documentation/networking/iou-zcrx.rst`、`Documentation/networking/napi.rst`:zcrx 注册区域与 NAPI busy polling 的用户态视角(06/12 篇)。
- liburing `<git://git.kernel.org/pub/scm/linux/kernel/git/axboe/liburing.git>`:`io_uring_register.c`/`setup.c` 封装展示了 `IORING_REGISTER_USE_REGISTERED_RING` 与各命令参数结构的用法。
- 内核文档站 io_uring 用户态 API `<https://docs.kernel.org/userspace-api/io_uring/index.html>`(本树未包含该目录)。
- 相关文档:[01-io-uring-setup.md](./01-io-uring-setup.md)、[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)、[05-io-uring-io-wq.md](./05-io-uring-io-wq.md)、[13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md);[03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)、[14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)、[17-vfs-file.md](../vfs/17-vfs-file.md)、[13-mm-slub.md](../memory/13-mm-slub.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md)。
