# 04 操作码定义表:io_issue_def 与 io_cold_def

> **对应源码**:`io_uring/opdef.c`、`io_uring/opdef.h`、`io_uring/nop.c`、`io_uring/io_uring.c`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 把每一类异步操作抽象成一个 opcode(操作码),v7.3.9 的 `include/uapi/linux/io_uring.h:255(io_uring_op)` 共定义了 **65** 个 `IORING_OP_*`(`IORING_OP_NOP` = 0 … `IORING_OP_URING_CMD128` = 64,`IORING_OP_LAST` = 65)。每个 opcode 在内核侧要回答同一组问题:要不要文件?能不能 buffer select?能不能跑在 `IORING_SETUP_IOPOLL` 的 ring 上?SQE 由谁解析、由谁执行、失败或回收时还要做什么?这些答案没有散落在核心代码的 `switch (opcode)` 里,而是集中写成两张按 opcode 下标索引的常量表 —— `io_issue_defs[]`(热表,元素类型 `struct io_issue_def`,声明于 `io_uring/opdef.c:54(io_issue_defs)`)和 `io_cold_defs[]`(冷表,`struct io_cold_def`,声明于 `io_uring/opdef.c:596(io_cold_defs)`)。核心路径只"查表":`io_init_req` 校验属性位并调用 `def->prep`,`__io_issue_sqe` 调用 `def->issue`,`io_clean_op` 调用 `def->cleanup`,`io_req_defer_failed` 调用 `def->fail`;各 op 的实现文件(`rw.c`、`net.c`、`fs.c` …)只需提供函数并在表里登记。因此这两张表就是 io_uring 的"注册表":新增一个 op 的最小改动是 ① 在 uapi 枚举尾部追加一项,② 在两张表各填一个条目,③ 实现 prep/issue。

本篇结构:§2 讲两张表的结构体、每个字段的消费点,并给出全部 65 个 opcode 的全景对照表;§3 沿请求生命周期梳理属性位在哪里被检查,以及条件编译、128 字节 SQE、`IOSQE_*` 标志与 BPF filter 对表的影响;§4 以 `nop.c` 为"最小 op"逐行走读关键函数;各 op 自身的实现细节留给 09/10/11/12/13/14 篇。

## 2. 关键数据结构

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_issue_def` | 热表条目:14 个属性位 + `async_size`/`filter_pdu_size` + `issue`/`prep`/`filter_populate` 三个函数指针 | `io_uring/opdef.h:7` |
| `struct io_cold_def` | 冷表条目:`name` + `sqe_copy`/`cleanup`/`fail` 三个函数指针 | `io_uring/opdef.h:44` |
| `io_issue_defs[]` / `io_cold_defs[]` | 两张 `const` 表,长度都等于 `IORING_OP_LAST`(65),用 `[IORING_OP_X] = {...}` 指定初始化器按下标填入 | `io_uring/opdef.c:54(io_issue_defs)`、`io_uring/opdef.c:596(io_cold_defs)` |
| `io_uring_op_supported()` / `io_uring_optable_init()` / `io_uring_get_opcode()` | 表的三个辅助入口:支持性判定、启动期校验、opcode 转名字 | `io_uring/opdef.h:55`、`io_uring/opdef.c:861(io_uring_op_supported)`、`io_uring/opdef.c:869(io_uring_optable_init)`、`io_uring/opdef.c:854(io_uring_get_opcode)` |
| `req->opcode` | 查表用的下标,`u8`,由 `io_init_req` 从 `sqe->opcode` 拷入并做范围检查 | `include/linux/io_uring_types.h:777`、`io_uring/io_uring.c:1805(io_init_req)` |
| `enum io_uring_op` | uAPI 的 opcode 枚举,数值即表下标;表与枚举的长度一致性由 `BUILD_BUG_ON` 保证 | `include/uapi/linux/io_uring.h:255(io_uring_op)`、`io_uring/opdef.c:869(io_uring_optable_init)` |

### 2.1 `struct io_issue_def`:热表条目

热表在**每个请求**的提交路径上都会被读取(属性位在 `io_init_req`/`__io_issue_sqe`/`io_prep_async_work` 里逐个检查),所以字段全是"是否"类的小位域。下表按源码顺序列出(`io_uring/opdef.h:9`–`:41`),"消费点"一列给出核心代码里第一次读到该字段的位置(形如 `io_uring/io_uring.c:1896` 的引用位于同格注明的函数内)。

| 字段 | 含义(源码注释意译) | 消费点 |
| ---- | ------------------ | ------ |
| `needs_file : 1` | 需要 `req->file` 被赋值 | `io_init_req` 在 `io_uring/io_uring.c:1896` 把 `sqe->fd` 存进 `req->cqe.fd`;`io_uring/io_uring.c:411(io_assign_file)` 在 issue 前按 `REQ_F_FIXED_FILE` 选 `io_file_get_fixed`(`io_uring/io_uring.c:1671(io_file_get_fixed)`)或 `io_file_get_normal`(`io_uring/io_uring.c:1690(io_file_get_normal)`)取文件;`io_uring/io_uring.c:437(io_queue_iowq)` 投递 io-wq 前也先调用它(SPLICE 除外) |
| `plug : 1` | 允许块层 plug(合并下发) | `io_init_req` 在 `io_uring/io_uring.c:1905` 仅当 `state->need_plug`(本批剩余 > 2,见 `io_uring/io_uring.c:2042(io_submit_state_start)`)时调用 `blk_start_plug_nr_ios()`;由 `io_uring/io_uring.c:2027(io_submit_state_end)` 收尾 |
| `ioprio : 1` | 允许 `sqe->ioprio` 非零 | `io_init_req` 在 `io_uring/io_uring.c:1891`:该位为 0 时 `sqe->ioprio != 0` 直接 `-EINVAL`。ACCEPT 把它当作"`sqe->ioprio` 可当 flag 位"的许可(`io_uring/opdef.c:182` 注释 `/* used for flags */`,实现在 `io_uring/net.c:1666`);读写家族则真正用 `__io_prep_rw`(`io_uring/rw.c:245(__io_prep_rw)`)设置 Kiocb 优先级 |
| `iopoll : 1` | 可在 `IORING_SETUP_IOPOLL` ring 上提交 | `io_init_req` 在 `io_uring/io_uring.c:1893`:ring 开了 IOPOLL 而 op 不支持时 `-EINVAL` |
| `buffer_select : 1` | 支持 `IOSQE_BUFFER_SELECT` | `io_init_req` 在 `io_uring/io_uring.c:1864`:不支持则 `-EOPNOTSUPP`;支持时 `req->buf_index = sqe->buf_group` |
| `hash_reg_file : 1` | 文件是普通文件时,按 inode 哈希把工作插入 io-wq(同一文件的写串行) | `io_prep_async_work`(`io_uring/io_uring.c:361(io_prep_async_work)`)在 `io_uring/io_uring.c:379` 计算、`:386` 调 `io_wq_hash_work()`(`io_uring/io-wq.c:1198(io_wq_hash_work)`);O_DIRECT 且 `FOP_DIO_PARALLEL_WRITE` 时不哈希 |
| `unbound_nonreg_file : 1` | 文件不是普通文件(或没有文件)时投到 io-wq 的 unbound 池 | `io_prep_async_work` 在 `io_uring/io_uring.c:388` 置 `IO_WQ_WORK_UNBOUND`,`io_work_get_acct()`(`io_uring/io-wq.c:185(io_work_get_acct)`)据此选 `IO_WQ_ACCT_UNBOUND` |
| `pollin : 1` | 该 op 等待"读就绪" | `io_uring/poll.c:739(io_arm_poll_handler)`(加 `EPOLLIN|EPOLLRDNORM|EPOLLPRI`);`io_wq_submit_work` 在 `io_uring/io_uring.c:1625` 对 `IOSQE_ASYNC` 请求先试 poll |
| `pollout : 1` | 该 op 等待"写就绪" | 同上,`io_uring/poll.c:757` 加 `EPOLLOUT|EPOLLWRNORM` |
| `poll_exclusive : 1` | poll 时加 `EPOLLEXCLUSIVE`(仅 ACCEPT) | `io_uring/poll.c:759` |
| `audit_skip : 1` | 跳过 audit 钩子 | `__io_issue_sqe`(`io_uring/io_uring.c:1457(__io_issue_sqe)`)在 `io_uring/io_uring.c:1472`/`:1477` 判断,未置位才调用 `audit_uring_entry()`/`audit_uring_exit()` |
| `vectored : 1` | `sqe->addr` 指向 iovec 数组,**且** handler 需要据此区分 | `__io_import_rw_buffer`(`io_uring/rw.c:96(__io_import_rw_buffer)`)在 `io_uring/rw.c:105`:置位且未 buffer select 时走 `io_import_vec()`;SEND/RECV 内部虽是 msghdr 但对用户是单缓冲,所以不置位 |
| `is_128 : 1` | 该 op 占用 128 字节 SQE | `io_init_req` 在 `io_uring/io_uring.c:1831`(混合 SQ 的双 entry 逻辑)、`io_uring/register.c:499(io_sqe_is_128)`(ring 扩容时避免 128B 条目跨界)、`io_uring/fdinfo.c:115`(dump SQ 时多走一格) |
| `async_size : 16` | `req->async_data` 的大小,0 表示不需要 | `io_uring/io_uring.h:393(io_uring_alloc_async_data)`:没有 alloc cache 时 `kmalloc(def->async_size)` |
| `filter_pdu_size : 16` | BPF filter 可见的附加数据(PDU)大小 | `io_uring_populate_bpf_ctx`(`io_uring/bpf_filter.c:26(io_uring_populate_bpf_ctx)`)在 `io_uring/bpf_filter.c:42`;`io_bpf_filter_import`(`io_uring/bpf_filter.c:314(io_bpf_filter_import)`)注册时校验用户给的 `pdu_size` |
| `issue` | 执行函数,返回 `IOU_COMPLETE`/`IOU_ISSUE_SKIP_COMPLETE`/`IOU_RETRY` 或负错误码 | `__io_issue_sqe` 在 `io_uring/io_uring.c:1475` |
| `prep` | 解析 SQE、把 op 私有数据写进 `req->cmd`(`io_kiocb_to_cmd`,`include/linux/io_uring_types.h:755(io_kiocb_to_cmd)`) | `io_init_req` 末尾 `io_uring/io_uring.c:1928` `return def->prep(req, sqe)` |
| `filter_populate` | 把 op 私有信息填进 `struct io_uring_bpf_ctx`(`include/uapi/linux/io_uring/bpf_filter.h:13(io_uring_bpf_ctx)`) | `io_uring/bpf_filter.c:44` |

### 2.2 `struct io_cold_def`:冷表条目

冷表的字段只在慢路径(失败、回收、SQE 复制、打印名字)被访问,所以放的都是字符串与"善后"回调。

| 字段 | 含义 | 填了什么的 op | 消费点 |
| ---- | ---- | ------------ | ------ |
| `name` | opcode 的可读名,**每个条目必须填** | 全部 65 项;注意 `EPOLL_CTL` 的名字是 `"EPOLL"`(`io_uring/opdef.c:716`) | `io_uring/opdef.c:854(io_uring_get_opcode)` → `io_uring/fdinfo.c:135`(`__io_uring_show_fdinfo`,头在 `io_uring/fdinfo.c:60(__io_uring_show_fdinfo)`)、`include/trace/events/io_uring.h:155` 等 tracepoint 的 `op_str` |
| `sqe_copy` | 请求离开提交上下文前,把仍在引用的 SQE 内容拷到 `req->async_data` | `URING_CMD`、`URING_CMD128`(`io_uring_cmd_sqe_copy`) | `io_uring/io_uring.c:1702(io_req_sqe_copy)` |
| `cleanup` | 请求释放前的 op 私有清理;仅在 `REQ_F_NEED_CLEANUP` 置位时调用 | READV/WRITEV/READ/WRITE/`READ_/WRITEV_FIXED`/`READ_MULTISHOT`(`io_readv_writev_cleanup`)、SENDMSG/RECVMSG/SEND/RECV(`io_sendmsg_recvmsg_cleanup`)、SEND_ZC/SENDMSG_ZC(`io_send_zc_cleanup`)、OPENAT/OPENAT2、STATX、SPLICE/TEE、RENAMEAT/UNLINKAT/MKDIRAT/SYMLINKAT/LINKAT、MSG_RING、4 个 XATTR、URING_CMD(×2) | `io_clean_op`(`io_uring/io_uring.c:312(io_clean_op)`) |
| `fail` | 请求以 `io_req_defer_failed()` 走向完成时的结果修正 | 读写 9 项(`io_rw_fail`)、SENDMSG/RECVMSG/SEND/RECV/SEND_ZC/SENDMSG_ZC(`io_sendrecv_fail`) | `io_req_defer_failed`(`io_uring/io_uring.c:1021(io_req_defer_failed)`) |

### 2.3 为什么拆成热/冷两张表

源码里**没有**注释解释拆分动机,下面是结合字段访问频率得出的推测(标注:推测):

- **访问频率不同**(这点可从消费点直接核实):`io_issue_def` 的每个字段都在 `io_init_req`/`__io_issue_sqe`/`io_prep_async_work` 的同步路径上被读;`io_cold_def` 只在 `io_clean_op`、`io_req_defer_failed`、`io_req_sqe_copy`、打印名字时被读。
- **cacheline 局部性**(推测):按 64 位机器推算,`struct io_issue_def` = 14 个位域挤在一个 `unsigned`(4 字节)+ 两个 `u16` + 3 个指针 = 32 字节;`struct io_cold_def` = 4 个指针 = 32 字节。热表 65 × 32 = 2080 字节,相邻两个条目恰好共享一条 64 字节 cacheline;若把 `name`/`cleanup`/`fail` 也塞进同一结构体,每条目至少 48 字节,同步路径会无谓地带入冷数据。
- **可读性**:属性位与 `prep`/`issue` 写在一起,一眼看出"这个 op 能做什么、由谁做";善后逻辑单独一张表,与提交路径解耦。

### 2.4 两张表如何被索引

- 下标来自 `req->opcode`(`u8`,`include/linux/io_uring_types.h:777`)。`io_init_req` 在 `io_uring/io_uring.c:1824` 先对 `>= IORING_OP_LAST` 回 `-EINVAL`,再做 `array_index_nospec()` 防 Spectre 推测,之后所有 `&io_issue_defs[req->opcode]` 都无需再判界。
- 直接取热表的地方:`io_init_req`(`io_uring/io_uring.c:1830`)、`io_prep_async_work`(`io_uring/io_uring.c:363`)、`io_queue_iowq`(`io_uring/io_uring.c:466`)、`io_issue_sqe`(`io_uring/io_uring.c:1490(io_issue_sqe)`)与 `io_poll_issue`(`io_uring/io_uring.c:1538`)、`io_wq_submit_work`(`io_uring/io_uring.c:1575(io_wq_submit_work)`)、`io_arm_poll_handler`(`io_uring/poll.c:741`)、`__io_import_rw_buffer`(`io_uring/rw.c:100`)、`io_uring_alloc_async_data`(`io_uring/io_uring.h:399`)、`io_uring_populate_bpf_ctx`(`io_uring/bpf_filter.c:29`)、`io_bpf_filter_import`(`io_uring/bpf_filter.c:339`)、`io_sqe_is_128`(`io_uring/register.c:507`)、fdinfo(`io_uring/fdinfo.c:115`)。
- 直接取冷表的地方只有三处:`io_clean_op`(`io_uring/io_uring.c:318`)、`io_req_defer_failed`(`io_uring/io_uring.c:1024`)、`io_req_sqe_copy`(`io_uring/io_uring.c:1704`),再加 `io_uring_get_opcode` 按数值取 `name`。
- SQPOLL 线程与 io-wq worker 走的是同一批函数(`io_submit_sqes` 被 `io_uring/sqpoll.c:252` 调用;`io_wq_submit_work` 在 worker 里调用 `io_issue_sqe`),表没有"上下文专属"的分支,上下文差异全部体现在 `issue_flags` 上。

### 2.5 全景:65 个 opcode 对照表

按 `include/uapi/linux/io_uring.h:255(io_uring_op)` 的枚举顺序编号;两张表的条目行号用 `rg -n "^\s*\[IORING_OP_" io_uring/opdef.c` 逐条核对,均为 65 项。列含义:

- **属性位**缩写:`nf`=`needs_file`,`hash`=`hash_reg_file`,`unb`=`unbound_nonreg_file`,`pin`=`pollin`,`pout`=`pollout`,`pex`=`poll_exclusive`,`aud`=`audit_skip`,`bsel`=`buffer_select`,`prio`=`ioprio`,`vec`=`vectored`,`128`=`is_128`;`plug`/`iopoll` 同名;`async=T` 表示 `async_size = sizeof(struct T)`;`pdu=X` 表示 `filter_pdu_size = sizeof_field(struct io_uring_bpf_ctx, X)` 并配有 `filter_populate`。
- **cleanup / fail**:冷表回调,`—` 表示没有。**行号**:`io_uring/opdef.c` 中"热表条目 / 冷表条目"的起始行。**篇**:实现细节所在的本系列文档(§6.4)。
- 上标 ¹ = prep/issue 受 `CONFIG_NET` 保护;² = prep/issue 函数体受 `CONFIG_ADVISE_SYSCALLS && CONFIG_MMU` 保护;³ = `CONFIG_EPOLL`;⁴ = `CONFIG_FUTEX`。未启用时 `prep` 落到 `io_eopnotsupp_prep`、`issue` 为空(§3.3)。

| # | opcode(`IORING_OP_`) | prep | issue | cleanup / fail | 属性位 | 实现 | 行号 | 篇 |
| - | ------ | ---- | ----- | -------------- | ------ | ---- | ---- | -- |
| 0 | `NOP` | `io_nop_prep` | `io_nop` | — / — | aud iopoll | `nop.c` | 55 / 597 | 04 |
| 1 | `READV` | `io_prep_readv` | `io_read` | `io_readv_writev_cleanup` / `io_rw_fail` | nf unb pin bsel plug aud prio iopoll vec;async=`io_async_rw` | `rw.c` | 61 / 600 | 09 |
| 2 | `WRITEV` | `io_prep_writev` | `io_write` | `io_readv_writev_cleanup` / `io_rw_fail` | nf hash unb pout plug aud prio iopoll vec;async=`io_async_rw` | `rw.c` | 75 / 605 | 09 |
| 3 | `FSYNC` | `io_fsync_prep` | `io_fsync` | — / — | nf aud | `sync.c` | 89 / 610 | 09 |
| 4 | `READ_FIXED` | `io_prep_read_fixed` | `io_read_fixed` | `io_readv_writev_cleanup` / `io_rw_fail` | nf unb pin plug aud prio iopoll;async=`io_async_rw` | `rw.c` | 95 / 613 | 09 |
| 5 | `WRITE_FIXED` | `io_prep_write_fixed` | `io_write_fixed` | `io_readv_writev_cleanup` / `io_rw_fail` | nf hash unb pout plug aud prio iopoll;async=`io_async_rw` | `rw.c` | 107 / 618 | 09 |
| 6 | `POLL_ADD` | `io_poll_add_prep` | `io_poll_add` | — / — | nf unb aud | `poll.c` | 120 / 623 | 13 |
| 7 | `POLL_REMOVE` | `io_poll_remove_prep` | `io_poll_remove` | — / — | aud | `poll.c` | 127 / 626 | 13 |
| 8 | `SYNC_FILE_RANGE` | `io_sfr_prep` | `io_sync_file_range` | — / — | nf aud | `sync.c` | 132 / 629 | 09 |
| 9 | `SENDMSG`¹ | `io_sendmsg_prep` | `io_sendmsg` | `io_sendmsg_recvmsg_cleanup` / `io_sendrecv_fail` | nf unb pout prio;async=`io_async_msghdr` | `net.c` | 138 / 632 | 11 |
| 10 | `RECVMSG`¹ | `io_recvmsg_prep` | `io_recvmsg` | `io_sendmsg_recvmsg_cleanup` / `io_sendrecv_fail` | nf unb pin bsel prio;async=`io_async_msghdr` | `net.c` | 151 / 639 | 11 |
| 11 | `TIMEOUT` | `io_timeout_prep` | `io_timeout` | — / — | aud;async=`io_timeout_data` | `timeout.c` | 165 / 646 | 13 |
| 12 | `TIMEOUT_REMOVE` | `io_timeout_remove_prep` | `io_timeout_remove` | — / — | aud | `timeout.c` | 171 / 649 | 13 |
| 13 | `ACCEPT`¹ | `io_accept_prep` | `io_accept` | — / — | nf unb pin pex prio(复用作 flags) | `net.c` | 177 / 652 | 11 |
| 14 | `ASYNC_CANCEL` | `io_async_cancel_prep` | `io_async_cancel` | — / — | aud | `cancel.c` | 190 / 655 | 14 |
| 15 | `LINK_TIMEOUT` | `io_link_timeout_prep` | `io_no_issue` | — / — | aud;async=`io_timeout_data` | `timeout.c` | 195 / 658 | 13 |
| 16 | `CONNECT`¹ | `io_connect_prep` | `io_connect` | — / — | nf unb pout;async=`sockaddr_storage`;pdu=`connect` | `net.c` | 201 / 661 | 11 |
| 17 | `FALLOCATE` | `io_fallocate_prep` | `io_fallocate` | — / — | nf hash | `sync.c` | 215 / 664 | 10 |
| 18 | `OPENAT` | `io_openat_prep` | `io_openat` | `io_open_cleanup` / — | pdu=`open` | `openclose.c` | 221 / 667 | 10 |
| 19 | `CLOSE` | `io_close_prep` | `io_close` | — / — | — | `openclose.c` | 227 / 671 | 10 |
| 20 | `FILES_UPDATE` | `io_files_update_prep` | `io_files_update` | — / — | aud iopoll | `rsrc.c` | 231 / 674 | 07 |
| 21 | `STATX` | `io_statx_prep` | `io_statx` | `io_statx_cleanup` / — | aud | `statx.c` | 237 / 677 | 10 |
| 22 | `READ` | `io_prep_read` | `io_read` | `io_readv_writev_cleanup` / `io_rw_fail` | nf unb pin bsel plug aud prio iopoll;async=`io_async_rw` | `rw.c` | 242 / 681 | 09 |
| 23 | `WRITE` | `io_prep_write` | `io_write` | `io_readv_writev_cleanup` / `io_rw_fail` | nf hash unb pout plug aud prio iopoll;async=`io_async_rw` | `rw.c` | 255 / 686 | 09 |
| 24 | `FADVISE` | `io_fadvise_prep` | `io_fadvise` | — / — | nf aud | `advise.c` | 268 / 691 | 09 |
| 25 | `MADVISE`² | `io_madvise_prep` | `io_madvise` | — / — | aud | `advise.c` | 274 / 694 | 09 |
| 26 | `SEND`¹ | `io_sendmsg_prep` | `io_send` | `io_sendmsg_recvmsg_cleanup` / `io_sendrecv_fail` | nf unb pout aud prio bsel;async=`io_async_msghdr` | `net.c` | 279 / 697 | 11 |
| 27 | `RECV`¹ | `io_recvmsg_prep` | `io_recv` | `io_sendmsg_recvmsg_cleanup` / `io_sendrecv_fail` | nf unb pin bsel aud prio;async=`io_async_msghdr` | `net.c` | 294 / 704 | 11 |
| 28 | `OPENAT2` | `io_openat2_prep` | `io_openat2` | `io_open_cleanup` / — | pdu=`open` | `openclose.c` | 309 / 711 | 10 |
| 29 | `EPOLL_CTL`³ | `io_epoll_ctl_prep` | `io_epoll_ctl` | — / — | unb aud | `epoll.c` | 315 / 715 | 13 |
| 30 | `SPLICE` | `io_splice_prep` | `io_splice` | `io_splice_cleanup` / — | nf hash unb aud | `splice.c` | 325 / 718 | 09 |
| 31 | `PROVIDE_BUFFERS` | `io_provide_buffers_prep` | `io_manage_buffers_legacy` | — / — | aud iopoll | `kbuf.c` | 333 / 722 | 08 |
| 32 | `REMOVE_BUFFERS` | `io_remove_buffers_prep` | `io_manage_buffers_legacy` | — / — | aud iopoll | `kbuf.c` | 339 / 725 | 08 |
| 33 | `TEE` | `io_tee_prep` | `io_tee` | `io_splice_cleanup` / — | nf hash unb aud | `splice.c` | 345 / 728 | 09 |
| 34 | `SHUTDOWN`¹ | `io_shutdown_prep` | `io_shutdown` | — / — | nf | `net.c` | 353 / 732 | 11 |
| 35 | `RENAMEAT` | `io_renameat_prep` | `io_renameat` | `io_renameat_cleanup` / — | — | `fs.c` | 362 / 735 | 10 |
| 36 | `UNLINKAT` | `io_unlinkat_prep` | `io_unlinkat` | `io_unlinkat_cleanup` / — | — | `fs.c` | 366 / 739 | 10 |
| 37 | `MKDIRAT` | `io_mkdirat_prep` | `io_mkdirat` | `io_mkdirat_cleanup` / — | — | `fs.c` | 370 / 743 | 10 |
| 38 | `SYMLINKAT` | `io_symlinkat_prep` | `io_symlinkat` | `io_link_cleanup` / — | — | `fs.c` | 374 / 747 | 10 |
| 39 | `LINKAT` | `io_linkat_prep` | `io_linkat` | `io_link_cleanup` / — | — | `fs.c` | 378 / 751 | 10 |
| 40 | `MSG_RING` | `io_msg_ring_prep` | `io_msg_ring` | `io_msg_ring_cleanup` / — | nf iopoll | `msg_ring.c` | 382 / 755 | 14 |
| 41 | `FSETXATTR` | `io_fsetxattr_prep` | `io_fsetxattr` | `io_xattr_cleanup` / — | nf | `xattr.c` | 388 / 759 | 10 |
| 42 | `SETXATTR` | `io_setxattr_prep` | `io_setxattr` | `io_xattr_cleanup` / — | — | `xattr.c` | 393 / 763 | 10 |
| 43 | `FGETXATTR` | `io_fgetxattr_prep` | `io_fgetxattr` | `io_xattr_cleanup` / — | nf | `xattr.c` | 397 / 767 | 10 |
| 44 | `GETXATTR` | `io_getxattr_prep` | `io_getxattr` | `io_xattr_cleanup` / — | — | `xattr.c` | 402 / 771 | 10 |
| 45 | `SOCKET`¹ | `io_socket_prep` | `io_socket` | — / — | aud;pdu=`socket` | `net.c` | 406 / 775 | 11 |
| 46 | `URING_CMD` | `io_uring_cmd_prep` | `io_uring_cmd` | `io_uring_cmd_cleanup` / —;sqe_copy=`io_uring_cmd_sqe_copy` | bsel nf plug iopoll;async=`io_async_cmd` | `uring_cmd.c` | 417 / 778 | 10 |
| 47 | `SEND_ZC`¹ | `io_send_zc_prep` | `io_sendmsg_zc` | `io_send_zc_cleanup` / `io_sendrecv_fail` | nf unb pout aud prio;async=`io_async_msghdr` | `net.c` | 426 / 783 | 11 |
| 48 | `SENDMSG_ZC`¹ | `io_send_zc_prep` | `io_sendmsg_zc` | `io_send_zc_cleanup` / `io_sendrecv_fail` | nf unb pout prio;async=`io_async_msghdr` | `net.c` | 440 / 790 | 11 |
| 49 | `READ_MULTISHOT` | `io_read_mshot_prep` | `io_read_mshot` | `io_readv_writev_cleanup` / — | nf unb pin bsel aud;async=`io_async_rw` | `rw.c` | 453 / 797 | 09 |
| 50 | `WAITID` | `io_waitid_prep` | `io_waitid` | — / — | async=`io_waitid_async` | `waitid.c` | 463 / 801 | 14 |
| 51 | `FUTEX_WAIT`⁴ | `io_futex_wait_prep` | `io_futex_wait` | — / — | — | `futex.c` | 468 / 804 | 14 |
| 52 | `FUTEX_WAKE`⁴ | `io_futex_prep` | `io_futex_wake` | — / — | — | `futex.c` | 476 / 807 | 14 |
| 53 | `FUTEX_WAITV`⁴ | `io_futexv_prep` | `io_futexv_wait` | — / — | — | `futex.c` | 484 / 810 | 14 |
| 54 | `FIXED_FD_INSTALL` | `io_install_fixed_fd_prep` | `io_install_fixed_fd` | — / — | nf | `openclose.c` | 492 / 813 | 10 |
| 55 | `FTRUNCATE` | `io_ftruncate_prep` | `io_ftruncate` | — / — | nf hash | `truncate.c` | 497 / 816 | 10 |
| 56 | `BIND`¹ | `io_bind_prep` | `io_bind` | — / — | nf;async=`sockaddr_storage` | `net.c` | 503 / 819 | 11 |
| 57 | `LISTEN`¹ | `io_listen_prep` | `io_listen` | — / — | nf | `net.c` | 513 / 822 | 11 |
| 58 | `RECV_ZC`¹ | `io_recvzc_prep` | `io_recvzc` | — / — | aud nf unb pin prio | `net.c` | 522 / 825 | 12 |
| 59 | `EPOLL_WAIT`³ | `io_epoll_wait_prep` | `io_epoll_wait` | — / — | nf aud pin | `epoll.c` | 535 / 828 | 13 |
| 60 | `READV_FIXED` | `io_prep_readv_fixed` | `io_read` | `io_readv_writev_cleanup` / `io_rw_fail` | nf unb pin plug aud prio iopoll vec;async=`io_async_rw` | `rw.c` | 546 / 831 | 09 |
| 61 | `WRITEV_FIXED` | `io_prep_writev_fixed` | `io_write` | `io_readv_writev_cleanup` / `io_rw_fail` | nf hash unb pout plug aud prio iopoll vec;async=`io_async_rw` | `rw.c` | 559 / 836 | 09 |
| 62 | `PIPE` | `io_pipe_prep` | `io_pipe` | — / — | — | `openclose.c` | 573 / 841 | 10 |
| 63 | `NOP128` | `io_nop_prep` | `io_nop` | — / — | aud iopoll 128 | `nop.c` | 577 / 844 | 04 |
| 64 | `URING_CMD128` | `io_uring_cmd_prep` | `io_uring_cmd` | `io_uring_cmd_cleanup` / —;sqe_copy=`io_uring_cmd_sqe_copy` | bsel nf plug iopoll 128;async=`io_async_cmd` | `uring_cmd.c` | 584 / 847 | 10 |

从表中可以直接读出几条规律:

- **属性位是"能力"而不是"行为"**:`iopoll = 1` 只表示允许在 IOPOLL ring 上提交,是否真走 iopoll 由 `req->flags & REQ_F_IOPOLL` 决定,所以 NOP、FILES_UPDATE、PROVIDE_BUFFERS 这类不碰文件 I/O 的 op 也可以置 `iopoll`。
- **读写家族的"三件套"**:`plug` + `ioprio` + `iopoll` 总是同时出现;读操作再配 `pollin` + `buffer_select`,写操作配 `pollout` + `hash_reg_file`(同一普通文件的写在 io-wq 里按 inode 串行)。`READV_FIXED`/`WRITEV_FIXED`(60/61)复用 `io_read`/`io_write` 做 issue、只换 prep,与单缓冲的 `READ_FIXED`/`WRITE_FIXED`(4/5,独立 issue)区分开。
- **`is_128` 只有两项**(NOP128、URING_CMD128),与 64 字节版本共用同一对 `prep`/`issue`,差异完全由 `io_init_req` 的双 entry 逻辑与 `sqe_copy` 的拷贝大小吸收(§3.5)。
- **`LINK_TIMEOUT` 是唯一用 `io_no_issue` 当 issue 的 op**:它从不被"执行",只作为链接中的超时哨兵在 `__io_issue_sqe` 之前被 `__io_prep_linked_timeout()` 取走(`io_uring/io_uring.c:1469`)。

## 3. 核心流程

### 3.1 表的构造:纯指定初始化器,没有宏

用 `rg -n "__IO_OP_DEFS|IOOP|DEFINE_IOOP|__IO_OP" io_uring/ include/` 核实:**本树没有任何封装宏**,`io_uring/opdef.c` 的 54–854 行就是两个数组字面量,每个条目形如 `[IORING_OP_X] = { .needs_file = 1, .async_size = sizeof(...), .prep = io_x_prep, .issue = io_x, }`(§4.2 有完整样例)。写法有三条固定规律:

1. **属性位永远写在 `#if` 之外**:例如 SENDMSG 的 `needs_file`/`pollout`/`ioprio` 不依赖 `CONFIG_NET`(`io_uring/opdef.c:139`–`:142`)。属性位描述的是 uAPI 契约,即便内核没编网络栈,提交侧的检查语义也不该变化。
2. **`prep`/`issue`/`async_size`/`filter_*` 写在 `#if defined(CONFIG_XXX)` 内**,`#else` 分支只留 `.prep = io_eopnotsupp_prep`,`issue` 保持 NULL。
3. **冷表的 `name` 无条件填写,`cleanup`/`fail` 跟随同一组 `#if`**:SENDMSG 的冷条目在 `CONFIG_NET` 下才有 `io_sendmsg_recvmsg_cleanup`/`io_sendrecv_fail`(`io_uring/opdef.c:634`–`:637`)。

启动时 `io_uring_optable_init` 对这套写法做一次性校验(§3.4),"漏填 issue"这类错误在 boot 阶段就会 `BUG_ON`。

### 3.2 属性位在请求生命周期中的检查点

```text
io_submit_sqes()  io_uring/io_uring.c:2108(io_submit_sqes)
├─ io_get_sqe()   SQE128 ring 时 head <<= 1        io_uring/io_uring.c:2076(io_get_sqe)
└─ io_submit_sqe()                                 io_uring/io_uring.c:1968(io_submit_sqe)
   ├─ io_init_req()                                io_uring/io_uring.c:1805(io_init_req)
   │   ├─ opcode >= IORING_OP_LAST → -EINVAL;array_index_nospec();def = &io_issue_defs[opcode]
   │   ├─ def->is_128        → 混合 SQ:需 SQE_MIXED + 两个连续 entry(§4.3)
   │   ├─ sqe_flags & ~SQE_COMMON_FLAGS → SQE_VALID_FLAGS / def->buffer_select / DRAIN
   │   ├─ io_check_restriction()                    io_uring/io_uring.h:221(io_check_restriction)
   │   ├─ def->ioprio && sqe->ioprio → -EINVAL;def->iopoll vs IORING_SETUP_IOPOLL
   │   ├─ def->needs_file → req->cqe.fd = sqe->fd;def->plug && need_plug → blk_start_plug_nr_ios()
   │   ├─ personality → REQ_F_CREDS
   │   └─ return def->prep(req, sqe)                (§4.4)
   ├─ io_uring_run_bpf_filters()                    (ctx->bpf_filters 非空时,16 篇)
   └─ 分流
      ├─ io_queue_sqe() → io_issue_sqe()            io_uring/io_uring.c:1490(io_issue_sqe)
      │     ├─ io_assign_file()        def->needs_file   io_uring/io_uring.c:411(io_assign_file)
      │     └─ __io_issue_sqe()        !audit_skip → audit;def->issue   io_uring/io_uring.c:1457(__io_issue_sqe)
      ├─ io_queue_async() (-EAGAIN) → io_req_sqe_copy()  def->sqe_copy   io_uring/io_uring.c:1702(io_req_sqe_copy)
      └─ io_queue_iowq() / fallback → io_prep_async_link() → io_prep_async_work()
            ├─ def->hash_reg_file        → io_wq_hash_work(&req->work, inode)   io_uring/io_uring.c:361(io_prep_async_work)
            └─ def->unbound_nonreg_file  → IO_WQ_WORK_UNBOUND
            (worker) io_wq_submit_work()  def->pollin || def->pollout   io_uring/io_uring.c:1575(io_wq_submit_work)
收尾:
   io_uring_alloc_async_data()  def->async_size                io_uring/io_uring.h:393(io_uring_alloc_async_data)
   io_arm_poll_handler()        def->pollin/pollout/poll_exclusive   io_uring/poll.c:739(io_arm_poll_handler)
   __io_import_rw_buffer()      def->vectored                  io_uring/rw.c:96(__io_import_rw_buffer)
   io_clean_op()                def->cleanup                   io_uring/io_uring.c:312(io_clean_op)
   io_req_defer_failed()        def->fail                      io_uring/io_uring.c:1021(io_req_defer_failed)
```

要点:**`prep` 在提交上下文(持有 `ctx->uring_lock`)同步执行**,**`issue` 可能在提交上下文、task_work、poll 回调或 io-wq worker 中执行**,所以 `prep` 可以直接读 SQE,而 `issue` 只能依赖 `req->cmd`/`req->async_data` —— 这正是 `sqe_copy` 回调存在的原因。属性位只在图中这些固定位置被读,核心里按 opcode 写死的地方极少(SPLICE 在 `io_queue_iowq` 中的特判 `io_uring/io_uring.c:465` 是一个,因为它可能永远等待输入)。

### 3.3 条件编译对表的影响

| Kconfig | 保护的 op(§2.5 上标) | 未启用时热表条目 | 未启用时冷表条目 |
| ------- | ------------------- | ---------------- | ---------------- |
| `CONFIG_NET` | SENDMSG、RECVMSG、ACCEPT、CONNECT、SEND、RECV、SHUTDOWN、SOCKET、SEND_ZC、SENDMSG_ZC、BIND、LISTEN、RECV_ZC(共 13 个;`#if` 共 19 处含冷表) | `.prep = io_eopnotsupp_prep`,`issue = NULL`;属性位照旧(`io_uring/opdef.c:147`–`:149`) | 仅剩 `name`(`io_uring/opdef.c:632`–`:638`) |
| `CONFIG_EPOLL` | EPOLL_CTL(`io_uring/opdef.c:318`)、EPOLL_WAIT(`io_uring/opdef.c:539`) | 同上 | 仅剩 `name` |
| `CONFIG_FUTEX` | FUTEX_WAIT/WAKE/WAITV(`io_uring/opdef.c:469`、`:477`、`:485`) | 同上 | 仅剩 `name` |
| `CONFIG_ADVISE_SYSCALLS` | **不出现在 opdef.c**;MADVISE 的 `io_madvise_prep`/`io_madvise` 函数体在 `CONFIG_ADVISE_SYSCALLS && CONFIG_MMU` 下才存在,否则 `return -EOPNOTSUPP`(`io_uring/advise.c:31(io_madvise_prep)`) | 表不变 | 表不变 |
| `CONFIG_IO_URING_ZCRX` | **不出现在 opdef.c**;`zcrx.o` 单独编译(`io_uring/Makefile:19`),`io_uring/zcrx.h:96` 以下为 stub | RECV_ZC 条目只看 `CONFIG_NET`;无 ZCRX 时 `io_register_zcrx`/`io_zcrx_recv` 的 stub 返回 `-EOPNOTSUPP`(`io_uring/zcrx.h:108`–`:125`),`io_recvzc_prep` 因找不到 ifq 而回 `-EINVAL`(`io_uring/net.c:1341`) | 表不变 |
| `CONFIG_COMPAT` | **不出现在 opdef.c**;只影响 compat(32 位用户态)下 iovec/msghdr 的导入(`io_is_compat`,`io_uring/io_uring.h:267(io_is_compat)`),即对 `vectored` 读写家族与网络家族生效 | 表不变 | 表不变 |

一个值得注意的后果:`io_uring_op_supported()` 以 `prep != io_eopnotsupp_prep` 判定"支持",所以 **MADVISE 在没有 `CONFIG_ADVISE_SYSCALLS` 的内核上仍会被 `IORING_REGISTER_PROBE` 报告为支持**,但在 `prep` 阶段以 `-EOPNOTSUPP` 失败;真正被 `#if` 掉的 op 在 probe 里就是"不支持"。

### 3.4 辅助函数

| 函数 | 位置 | 做什么 | 谁调用 |
| ---- | ---- | ------ | ------ |
| `io_no_issue()` | `io_uring/opdef.c:42(io_no_issue)` | `WARN_ON_ONCE(1)` 后返回 `-ECANCELED`;给永远不该被 issue 的 op 占位 | 仅 `IORING_OP_LINK_TIMEOUT` 的 `.issue` |
| `io_eopnotsupp_prep()` | `io_uring/opdef.c:48(io_eopnotsupp_prep)` | 固定返回 `-EOPNOTSUPP`;同时是"该 op 未编入"的**标记**(靠指针比较) | `#else` 分支的 `.prep`;`io_uring_op_supported` 与 `io_uring_optable_init` 用它做判据 |
| `io_uring_get_opcode()` | `io_uring/opdef.c:854(io_uring_get_opcode)` | `opcode < IORING_OP_LAST` 时返回 `io_cold_defs[opcode].name`,否则 `"INVALID"` | `io_uring/fdinfo.c:135`、`include/trace/events/io_uring.h:155` 等 7 处 tracepoint。`CONFIG_IO_URING` 关闭时 `include/linux/io_uring.h:49(io_uring_get_opcode)` 是返回 `""` 的 stub |
| `io_uring_op_supported()` | `io_uring/opdef.c:861(io_uring_op_supported)` | 范围内且 `prep != io_eopnotsupp_prep` 即支持 | `io_probe()`(`io_uring/register.c:41(io_probe)`):`IORING_REGISTER_PROBE` 对 `0 .. IORING_OP_LAST-1` 逐项判定,支持者打 `IO_URING_OP_SUPPORTED`(`io_uring/register.c:63`),并把 `last_op = IORING_OP_LAST - 1` 回给用户态(`io_uring/register.c:59`)—— 这是用户态跨版本兼容的正确依据 |
| `io_uring_optable_init()` | `io_uring/opdef.c:869(io_uring_optable_init)` | **只校验、不修补**:`BUILD_BUG_ON` 两表长度 == `IORING_OP_LAST`;逐项 `BUG_ON(!prep)`、支持的 op `BUG_ON(!issue)`、`WARN_ON_ONCE(!name)`(§4.12) | `io_uring_init()`(`io_uring/io_uring.c:3258(io_uring_init)`)在 `io_uring/io_uring.c:3346` 调用;该函数由 `__initcall(io_uring_init)`(`io_uring/io_uring.c:3371`)在 boot 期执行 |

### 3.5 128 字节 SQE 与 `is_128`

- **uAPI 侧**:`struct io_uring_sqe`(`include/uapi/linux/io_uring.h:32(io_uring_sqe)`)是 64 字节,`cmd[0]` 起始于偏移 48(`include/uapi/linux/io_uring.h:118`),注释说明 `IORING_SETUP_SQE128` ring 上它可用作 80 字节的命令数据(128 − 48)。三个 setup 标志:`IORING_SETUP_SQE128`(`include/uapi/linux/io_uring.h:197(IORING_SETUP_SQE128)`,所有 SQE 都是 128B)、`IORING_SETUP_SQE_MIXED`(`include/uapi/linux/io_uring.h:241(IORING_SETUP_SQE_MIXED)`,64B/128B 混用)、二者互斥(`io_uring/io_uring.c:2952`,`io_uring_sanitise_params`,头在 `io_uring/io_uring.c:2897(io_uring_sanitise_params)`)。ring 内存按 `SQE128 ? 2 : 1` 倍分配(`rings_size`,`io_uring/io_uring.c:2174(rings_size)`)。
- **提交侧**:`io_get_sqe`(`io_uring/io_uring.c:2076(io_get_sqe)`)对 SQE128 ring 把 `head <<= 1`,每项天然占两个 slot;对混合 SQ,`io_init_req` 在 `def->is_128` 时要求 ① ring 开了 `SQE_MIXED`,② 当前 entry 不是最后一个(防跨环回绕),③ 还有至少两个 entry 可消费 —— 满足后 `cached_refs++`、`(*left)--`、`ctx->cached_sq_head++`,把第二个 entry 一并吞掉(§4.3)。
- **其他消费者**:`io_sqe_is_128`(`io_uring/register.c:499(io_sqe_is_128)`)供 `io_register_resize_rings`(`io_uring/register.c:510(io_register_resize_rings)`)复制旧 SQ 时避免把 128B 条目放到新环最后一格(`io_uring/register.c:646`);`__io_uring_show_fdinfo`(`io_uring/fdinfo.c:60(__io_uring_show_fdinfo)`)在非 SQE128 ring 上按 `is_128` 多走一格(`io_uring/fdinfo.c:115`),并用 `io_uring_get_opcode` 打印名字(`io_uring/fdinfo.c:135`),所以 `/proc/<pid>/fdinfo/<fd>` 里的名字来自冷表。
- **`sqe_copy` 回调**:`io_uring_cmd_prep`(`io_uring/uring_cmd.c:186(io_uring_cmd_prep)`)把 `ioucmd->sqe` 指向 SQ 环中的原 SQE(`io_uring/uring_cmd.c:215`);当请求要离开提交上下文(成为链接一员 `io_uring/io_uring.c:1996`、因 `-EAGAIN` 转 async `:1726`、或走 fallback `:1772`)时,`io_req_sqe_copy` 调 `def->sqe_copy` 把它复制到 `req->async_data` 里的 `ac->sqes`(`io_uring/uring_cmd.c:231(io_uring_cmd_sqe_copy)`),大小由 `uring_sqe_size`(`io_uring/uring_cmd.c:223(uring_sqe_size)`)决定:SQE128 ring 或 `URING_CMD128` 为 2 × `sizeof(struct io_uring_sqe)`。细节归 03/10 篇。

### 3.6 `IOSQE_*` 标志与 op 属性的关系

`enum io_uring_sqe_flags_bit`(`include/uapi/linux/io_uring.h:143(io_uring_sqe_flags_bit)`)定义 7 个 `sqe->flags` 位。内核把同一组位号复用为 `REQ_F_*`(`include/linux/io_uring_types.h:578(REQ_F_FIXED_FILE_BIT)`),所以 `io_init_req` 可以直接 `req->flags = sqe_flags`(`io_uring/io_uring.c:1817`)。

| 标志 | 对应 `REQ_F_` | 与 op 属性的关系 / 消费点 |
| ---- | ------------ | ------------------------ |
| `IOSQE_FIXED_FILE` | `REQ_F_FIXED_FILE` | 与 `needs_file` 配合:`io_assign_file` 据此选 `io_file_get_fixed` 还是 `io_file_get_normal`(`io_uring/io_uring.c:418`) |
| `IOSQE_IO_LINK` / `IOSQE_IO_HARDLINK` | `REQ_F_LINK` / `REQ_F_HARDLINK` | 任何 op 都可用;由 `io_submit_sqe` 组链(`io_uring/io_uring.c:1994`) |
| `IOSQE_ASYNC` | `REQ_F_FORCE_ASYNC` | 任何 op 都可用;`io_wq_submit_work` 对 `pollin || pollout` 的 op 先试 poll(`io_uring/io_uring.c:1624`);`io_prep_async_work` 置 `IO_WQ_WORK_CONCURRENT`(`io_uring/io_uring.c:372`) |
| `IOSQE_BUFFER_SELECT` | `REQ_F_BUFFER_SELECT` | **必须 `def->buffer_select`**,否则 `-EOPNOTSUPP`(`io_uring/io_uring.c:1864`);同时 `req->buf_index = sqe->buf_group`。URING_CMD 要求 `IORING_URING_CMD_MULTISHOT` 与之同设(`io_uring/uring_cmd.c:204`) |
| `IOSQE_IO_DRAIN` | `REQ_F_IO_DRAIN` | 任何 op 都可用;`io_init_drain`(`io_uring/io_uring.c:1780(io_init_drain)`) |
| `IOSQE_CQE_SKIP_SUCCESS` | `REQ_F_CQE_SKIP` | 任何 op 都可用;`io_req_complete_post`(`io_uring/io_uring.c:981(io_req_complete_post)`)在 `io_uring/io_uring.c:1007` 不填 CQE,失败时 `req_set_fail`(`io_uring/io_uring.h:344(req_set_fail)`)改为跳过链接的 CQE |

- `SQE_VALID_FLAGS`(`io_uring/io_uring.h:87(SQE_VALID_FLAGS)`)是全部 7 个位;`SQE_COMMON_FLAGS`(`io_uring/io_uring.c:102(SQE_COMMON_FLAGS)`,在 `io_uring.c` 而非 `io_uring.h`)= `FIXED_FILE | IO_LINK | IO_HARDLINK | ASYNC`。`io_init_req` 只在出现非 common 位时才进慢路径检查(`io_uring/io_uring.c:1859`),再对 `~SQE_VALID_FLAGS` 做"前向兼容"拒绝。`io_uring_init` 用 `BUILD_BUG_ON` 保证两组标志都塞得进一个字节且 common ⊆ valid(`io_uring/io_uring.c:3335`–`:3337`),因为 `sqe->flags` 是 `__u8`。BPF filter 看到的 `bctx->sqe_flags` 也是 `req->flags & SQE_VALID_FLAGS`(`io_uring/bpf_filter.c:32`)。
- 对 NOP 的两个澄清:NOP 条目**没有** `.buffer_select`,所以 `IOSQE_BUFFER_SELECT` + NOP 会在 `io_init_req` 得到 `-EOPNOTSUPP`;`IORING_NOP_FIXED_BUFFER` 是另一回事 —— 它让 `io_nop` 去 `io_find_buf_node`(`io_uring/rsrc.c:1258(io_find_buf_node)`)校验一个已注册缓冲区的下标(§4.10)。`REQ_F_CQE_SKIP` 完全由通用完成路径处理,`nop.c` 里没有任何相关代码。

### 3.7 BPF filter 的 `filter_populate` / `filter_pdu_size`(简述)

只有 4 个 op 提供 PDU:CONNECT(`connect`)、OPENAT/OPENAT2(`open`)、SOCKET(`socket`),大小用 `sizeof_field(struct io_uring_bpf_ctx, X)`(`include/linux/stddef.h:24(sizeof_field)`)取自 `struct io_uring_bpf_ctx` 的对应 union 成员。`io_uring_populate_bpf_ctx`(`io_uring/bpf_filter.c:26(io_uring_populate_bpf_ctx)`)在运行 filter 前先清零 `pdu_size` 及其后的区域,再按 `def->filter_pdu_size` 设 `bctx->pdu_size` 并调用 `def->filter_populate(bctx, req)`(`io_uring/bpf_filter.c:42`);注册 filter 时 `io_bpf_filter_import` 用 `def->filter_pdu_size` 校验用户声明的 `pdu_size`(严格模式下不一致即 `-EMSGSIZE`,`io_uring/bpf_filter.c:343`–`:353`)。cBPF 程序的校验、struct_ops 与 io_uring loop 归 [16-io-uring-bpf.md](./16-io-uring-bpf.md)。

### 3.8 与旧版本的差异

以下仅列在本树源码中核实过的事实;涉及"旧版如何"的部分依据公开资料,未在旧版源码树逐一核对,标注为推测:

- **opcode 数量**:`IORING_OP_LAST` = 65,枚举尾部 `FIXED_FD_INSTALL`(54)… `URING_CMD128`(64)共 11 项排在 `FUTEX_WAITV` 之后(`include/uapi/linux/io_uring.h:310`–`:320`)。推测:常见 5.15/6.x 资料里的 `IORING_OP_LAST` 数值更小,用户态应以 `IORING_REGISTER_PROBE` 的 `last_op`(`io_uring/register.c:59`)而不是硬编码常量判断。
- **两张表**:本树是 `io_issue_def` + `io_cold_def`(推测:旧版为单一 `struct io_op_def`,含 `name`/`cleanup` 等);冷表的 `sqe_copy` 回调与热表的 `is_128` 位都是本树特有的字段。
- **`io_uring_optable_init` 不做运行期修补**:函数体只有校验(`io_uring/opdef.c:869`–`:882`),没有任何对表项的赋值。
- **`SQE_COMMON_FLAGS` 的位置**:本树定义在 `io_uring/io_uring.c:102`,而 `SQE_VALID_FLAGS` 在 `io_uring/io_uring.h:87`;`IOSQE_CQE_SKIP_SUCCESS` 已是第 7 个标志位。

## 4. 关键代码走读

### 4.1 `io_uring/opdef.c:42(io_no_issue)` —— 两个兜底桩:`io_no_issue` 与 `io_eopnotsupp_prep`

```c
static int io_no_issue(struct io_kiocb *req, unsigned int issue_flags)
{
	WARN_ON_ONCE(1);
	return -ECANCELED;
}

static __maybe_unused int io_eopnotsupp_prep(struct io_kiocb *kiocb,
					     const struct io_uring_sqe *sqe)
{
	return -EOPNOTSUPP;
}
```

- `io_no_issue` 只给 `LINK_TIMEOUT` 用:链接超时请求在 `__io_issue_sqe` 之前就被 `__io_prep_linked_timeout()` 摘走(`io_uring/io_uring.c:1468`),正常永远到不了 `issue`;真到了说明状态机出错,所以 `WARN_ON_ONCE`。
- `io_eopnotsupp_prep` 标了 `__maybe_unused`(所有条件编译都打开时没人引用它)。它的重要性在于**指针值本身是标记**:`io_uring_op_supported` 和 `io_uring_optable_init` 都用 `prep != io_eopnotsupp_prep` 区分"未编入"与"已实现"。

### 4.2 `io_uring/opdef.c:54(io_issue_defs)` —— 以 READV 看"满属性"条目,再看两个 `is_128` 条目

```c
	[IORING_OP_READV] = {
		.needs_file		= 1,
		.unbound_nonreg_file	= 1,
		.pollin			= 1,
		.buffer_select		= 1,
		.plug			= 1,
		.audit_skip		= 1,
		.ioprio			= 1,
		.iopoll			= 1,
		.vectored		= 1,
		.async_size		= sizeof(struct io_async_rw),
		.prep			= io_prep_readv,
		.issue			= io_read,
	},
```

逐位解释:`needs_file` 读文件;`unbound_nonreg_file` 让对 socket/pipe 的读进 io-wq 的 unbound 池(不占住绑定到提交者 CPU 的 bound worker);`pollin` 让 `io_arm_poll_handler` 用 `EPOLLIN` 武装异步 poll,这是读操作"先非阻塞试、不行再 poll、再不行才 io-wq"三级回退的基础;`buffer_select` 允许 provided buffer;`plug` 让同一批提交的多个读合并成一次块层下发;`audit_skip` 因为 `io_read` 内部走 `read_iter` 时 VFS 自己会 audit;`ioprio`/`iopoll` 允许设优先级与在 IOPOLL ring 上跑;`vectored` 告诉 `__io_import_rw_buffer` 走 `io_import_vec()` 解析 iovec 数组。冷表配套 `io_readv_writev_cleanup`(释放 `io_import_vec` 分配的 iovec)与 `io_rw_fail`(把部分读的结果修正后回填 CQE)。

两个 `is_128` 条目 NOP128(`io_uring/opdef.c:577`)、URING_CMD128(`io_uring/opdef.c:584`)除多出 `.is_128 = 1` 外,分别与 `NOP`(`io_uring/opdef.c:55`)、`URING_CMD`(`io_uring/opdef.c:417`)完全相同(后者同样有 `buffer_select`/`needs_file`/`plug`/`iopoll`、`async_size = sizeof(struct io_async_cmd)` 与冷表的 `sqe_copy`/`cleanup`)—— 多出来的 64 字节对 `issue` 透明:`io_init_req` 负责吞掉第二个 entry,`uring_sqe_size` 负责在 `sqe_copy` 时按 128B 拷贝,`io_uring_cmd` 则据 `req->opcode == IORING_OP_URING_CMD128` 给驱动传 `IO_URING_F_SQE128`(`io_uring/uring_cmd.c:257`)。

### 4.3 `io_uring/io_uring.c:1805(io_init_req)` —— 属性位的检查点(上:opcode、`is_128`)

```c
	req->opcode = READ_ONCE(sqe->opcode);
	/* same numerical values with corresponding REQ_F_*, safe to copy */
	sqe_flags = READ_ONCE(sqe->flags);
	req->flags = (__force io_req_flags_t) sqe_flags;
	/* ... cqe.user_data / file / tctx / async_data 初始化 ... */

	if (unlikely(req->opcode >= IORING_OP_LAST)) {
		req->opcode = 0;
		return io_init_fail_req(req, -EINVAL);
	}
	req->opcode = array_index_nospec(req->opcode, IORING_OP_LAST);

	def = &io_issue_defs[req->opcode];
	if (def->is_128 && !(ctx->flags & IORING_SETUP_SQE128)) {
		if (!(ctx->flags & IORING_SETUP_SQE_MIXED) ||
		    (unsigned)(sqe - ctx->sq_sqes) >= ctx->sq_entries - 1)
			return io_init_fail_req(req, -EINVAL);
		if (*left >= 2) {
			current->io_uring->cached_refs++;
			(*left)--;
		} else if (!(ctx->flags & IORING_SETUP_SQPOLL) ||
			   !__io_sqring_entries(ctx)) {
			return io_init_fail_req(req, -EINVAL);
		}
		/* else: SQPOLL 线程的单批上限是内核私事,直接多取一格 */
		ctx->cached_sq_head++;
	}
```

- 越界时先把 `req->opcode` 归零再失败,是为了让后续 `io_clean_op` 按 `io_cold_defs[0]` 清理时安全;`sqe_flags` 与 `req->flags` 数值相同,直接拷贝(§3.6)。
- `is_128` 分支只在**非** SQE128 ring 上生效:SQE128 ring 本身每个 slot 已是 128B。混合 SQ 上要同时满足"开了 `SQE_MIXED`"和"不是最后一格"(源码注释:128b op 需要两个连续 entry);`*left` 是本批剩余 entry 数(`io_submit_sqes` 的 `do { ... } while (--left)`),减一是把被吞掉的第二个 entry 计入,否则 `io_commit_sqring` 会少推进一格;SQPOLL 线程单批上限不够时允许"超额"取第二个 entry。

### 4.4 `io_uring/io_uring.c:1805(io_init_req)` —— 属性位的检查点(下:标志、`ioprio`、`iopoll`、`needs_file`、`prep`)

```c
	if (unlikely(sqe_flags & ~SQE_COMMON_FLAGS)) {
		if (sqe_flags & ~SQE_VALID_FLAGS)
			return io_init_fail_req(req, -EINVAL);
		if (sqe_flags & IOSQE_BUFFER_SELECT) {
			if (!def->buffer_select)
				return io_init_fail_req(req, -EOPNOTSUPP);
			req->buf_index = READ_ONCE(sqe->buf_group);
		}
		/* ... IOSQE_CQE_SKIP_SUCCESS / IOSQE_IO_DRAIN ... */
	}
	/* ... io_check_restriction() 与 drain 状态 ... */

	if (!def->ioprio && sqe->ioprio)
		return io_init_fail_req(req, -EINVAL);
	if (!def->iopoll && (ctx->flags & IORING_SETUP_IOPOLL))
		return io_init_fail_req(req, -EINVAL);

	if (def->needs_file) {
		struct io_submit_state *state = &ctx->submit_state;
		req->cqe.fd = READ_ONCE(sqe->fd);
		/* 本批剩余 > 2 且 def->plug 时才启动块层 plug */
		if (state->need_plug && def->plug) {
			state->plug_started = true;
			state->need_plug = false;
			blk_start_plug_nr_ios(&state->plug, state->submit_nr);
		}
	}
	/* ... personality → req->creds / REQ_F_CREDS ... */

	return def->prep(req, sqe);
```

- `sqe_flags` 的检查顺序是"未知位 → buffer_select 合法性 → drain 语义",全部在 `prep` 之前完成,`prep` 看到的是一个已通过通用校验的 SQE。
- `def->needs_file` 只是**把 fd 存下来**(`req->cqe.fd`),真正的 `fget` 推迟到 `io_assign_file`(`io_uring/io_uring.c:411(io_assign_file)`)—— 这样链接中前一个请求(如 OPENAT)产出的文件可以立刻被后一个请求通过 direct descriptor 使用。
- plug 的启动条件是"本批提交数 > 2(`need_plug`,`io_uring/io_uring.c:2046`)且这是第一个带 `plug` 的 `needs_file` 请求",整批结束时 `blk_finish_plug`(`io_uring/io_uring.c:2036`)。

### 4.5 `io_uring/io_uring.c:1457(__io_issue_sqe)` —— `audit_skip` 与 `def->issue`

```c
	if (unlikely(req->flags & REQ_ISSUE_SLOW_FLAGS)) {
		if ((req->flags & REQ_F_CREDS) && req->creds != current_cred())
			creds = override_creds(req->creds);
		if (req->flags & REQ_F_ARM_LTIMEOUT)
			link = __io_prep_linked_timeout(req);
	}

	if (!def->audit_skip)
		audit_uring_entry(req->opcode);

	ret = def->issue(req, issue_flags);

	if (!def->audit_skip)
		audit_uring_exit(!ret, ret);
	/* ... revert_creds(creds); io_queue_linked_timeout(link) ... */
```

- `issue` 的返回值约定(`io_uring/io_uring.h:104`–`:114`):`IOU_COMPLETE`(0)表示结果已写入 `req->cqe`,由调用者 `io_issue_sqe`(`io_uring/io_uring.c:1500`)负责投递 CQE;`IOU_ISSUE_SKIP_COMPLETE`(`-EIOCBQUEUED`)表示 op 自己安排了完成(multishot、task_work);`IOU_RETRY`(`-EAGAIN`)交给 `io_queue_async`(`io_uring/io_uring.c:1717(io_queue_async)`)/`io_wq_submit_work` 走 poll 或 io-wq 回退;其他负值为错误码。
- `audit_skip = 0` 的 op(FALLOCATE、OPENAT、CLOSE、RENAMEAT 等文件系统元数据类)会在 `issue` 前后各记一笔 audit,这正是它们不置位的原因;读写类由 VLS/VFS 自己 audit,所以置位跳过。

### 4.6 `io_uring/io_uring.c:361(io_prep_async_work)` —— `hash_reg_file` / `unbound_nonreg_file`

```c
	if (req->file && (req->flags & REQ_F_ISREG)) {
		bool should_hash = def->hash_reg_file;

		/* don't serialize this request if the fs doesn't need it */
		if (should_hash && (req->file->f_flags & O_DIRECT) &&
		    (req->file->f_op->fop_flags & FOP_DIO_PARALLEL_WRITE))
			should_hash = false;
		if (should_hash || (req->flags & REQ_F_IOPOLL))
			io_wq_hash_work(&req->work, file_inode(req->file));
	} else if (!req->file || !S_ISBLK(file_inode(req->file)->i_mode)) {
		if (def->unbound_nonreg_file)
			atomic_or(IO_WQ_WORK_UNBOUND, &req->work.flags);
	}
```

- `REQ_F_ISREG` 来自 `io_file_get_flags`(`io_uring/io_uring.c:1418(io_file_get_flags)`)。普通文件 + `hash_reg_file` → 以 inode 指针哈希(`io_wq_hash_work`,`io_uring/io-wq.c:1198(io_wq_hash_work)`)设 `IO_WQ_WORK_HASHED`,io-wq 把同一哈希桶的工作串行执行,保证同一文件的写顺序;支持并行 O_DIRECT 写的文件系统(`FOP_DIO_PARALLEL_WRITE`)免于串行化。
- 非普通文件 + `unbound_nonreg_file` → `IO_WQ_WORK_UNBOUND`,`io_work_get_acct`(`io_uring/io-wq.c:185(io_work_get_acct)`)据此选 unbound 账户/线程池,让可能长时间阻塞的 socket/pipe 操作不占住 bound worker。块设备(`S_ISBLK`)例外,因为对块设备的读写同样按 inode 哈希即可。
- 这两位的消费点是 `io_prep_async_work`(由 `io_queue_iowq` → `io_prep_async_link`(`io_uring/io_uring.c:393(io_prep_async_link)`)调用),**不是** `io_wq_submit_work`;后者消费的是 `pollin`/`pollout`(§4.7)。

### 4.7 `io_uring/io_uring.c:1575(io_wq_submit_work)` —— worker 里的 `pollin`/`pollout`

```c
	if (req->flags & REQ_F_FORCE_ASYNC) {
		bool opcode_poll = def->pollin || def->pollout;

		if (opcode_poll && io_file_can_poll(req)) {
			needs_poll = true;
			issue_flags |= IO_URING_F_NONBLOCK;
		}
	}

	do {
		ret = io_issue_sqe(req, issue_flags);
		if (ret != -EAGAIN)
			break;
		if (req->flags & REQ_F_NOWAIT)
			break;
		if (!needs_poll) {
			if (!(req->flags & REQ_F_IOPOLL))
				break;
			if (io_wq_worker_stopped())
				break;
			cond_resched();
			continue;
		}
		if (io_arm_poll_handler(req, issue_flags) == IO_APOLL_OK)
			return;
		/* aborted or ready, in either case retry blocking */
		needs_poll = false;
		issue_flags &= ~IO_URING_F_NONBLOCK;
	} while (1);
```

- 这段解释了为什么 `pollin`/`pollout` 要放在热表:io-wq worker 执行 `IOSQE_ASYNC` 请求时,若 op 支持 poll 且文件可 poll,会先用非阻塞方式 issue,`-EAGAIN` 则武装 poll 而不是傻等;poll 武装失败再退回阻塞执行。非 poll 类 op 的 `-EAGAIN` 只有 iopoll 请求才在 worker 里重试。
- `io_arm_poll_handler`(`io_uring/poll.c:739(io_arm_poll_handler)`)则直接读 `def->pollin`/`pollout`/`poll_exclusive` 决定 `EPOLLIN` 还是 `EPOLLOUT`(以及是否加 `EPOLLEXCLUSIVE`),对两者都没有的 op 直接返回 `IO_APOLL_ABORTED`。

### 4.8 `io_uring/io_uring.c:1702(io_req_sqe_copy)` —— 冷表 `sqe_copy` 的唯一入口

```c
static int io_req_sqe_copy(struct io_kiocb *req, unsigned int issue_flags)
{
	const struct io_cold_def *def = &io_cold_defs[req->opcode];

	if (req->flags & REQ_F_SQE_COPIED)
		return 0;
	req->flags |= REQ_F_SQE_COPIED;
	if (!def->sqe_copy)
		return 0;
	if (WARN_ON_ONCE(!(issue_flags & IO_URING_F_INLINE)))
		return -EFAULT;
	def->sqe_copy(req);
	return 0;
}
```

- 三个调用点:成为链接成员(`io_uring/io_uring.c:1996`)、`-EAGAIN` 转 async(`io_queue_async`,`io_uring/io_uring.c:1726`)、强制异步/失败的 fallback(`io_queue_sqe_fallback`(`io_uring/io_uring.c:1759(io_queue_sqe_fallback)`),`:1772`),都要求 `IO_URING_F_INLINE`(`include/linux/io_uring_types.h:42`)—— 因为只有提交上下文才能安全读 SQ 环。没有填 `sqe_copy` 的 op 直接返回 0,这个回调对它们是零成本的。

### 4.9 `io_uring/io_uring.c:312(io_clean_op)` —— 冷表 `cleanup` 与 `fail`

```c
	if (req->flags & REQ_F_NEED_CLEANUP) {
		const struct io_cold_def *def = &io_cold_defs[req->opcode];

		if (def->cleanup)
			def->cleanup(req);
	}
	/* ... INFLIGHT 计数 / put_cred / kfree(async_data) ... */
	req->flags &= ~IO_REQ_CLEAN_FLAGS;
}

void io_req_defer_failed(struct io_kiocb *req, s32 res)
{
	const struct io_cold_def *def = &io_cold_defs[req->opcode];

	req_set_fail(req);
	io_req_set_res(req, res, io_put_kbuf(req, res, NULL));
	if (def->fail)
		def->fail(req);
	io_req_complete_defer(req);
}
```

- `cleanup` 只在 `REQ_F_NEED_CLEANUP` 置位时调用,该位由 op 的 prep/issue 自己置(例如 `io_import_vec` 分配了 iovec 时 `io_uring/rw.c:90`,`io_uring_cmd_prep` 的 async cache 带 iovec 时 `io_uring/uring_cmd.c:214`),所以"有 cleanup 回调"与"需要清理"是两件事。
- `fail` 给"请求已产生部分结果但要失败"的场景做修正:`io_rw_fail`(`io_uring/rw.c:1232(io_rw_fail)`)用 `io_fixup_rw_res` 把已传输字节数写回 `req->cqe.res`;`io_sendrecv_fail`(`io_uring/net.c:1640`)同理。

### 4.10 `io_uring/nop.c:27(io_nop_prep)` —— 最小 op 的 prep

```c
int io_nop_prep(struct io_kiocb *req, const struct io_uring_sqe *sqe)
{
	struct io_nop *nop = io_kiocb_to_cmd(req, struct io_nop);

	nop->flags = READ_ONCE(sqe->nop_flags);
	if (nop->flags & ~NOP_FLAGS)
		return -EINVAL;

	if (nop->flags & IORING_NOP_INJECT_RESULT)
		nop->result = READ_ONCE(sqe->len);
	else
		nop->result = 0;
	if (nop->flags & IORING_NOP_FILE)
		nop->fd = READ_ONCE(sqe->fd);
	else
		nop->fd = -1;
	if (nop->flags & IORING_NOP_FIXED_FILE)
		req->flags |= REQ_F_FIXED_FILE;
	if (nop->flags & IORING_NOP_FIXED_BUFFER)
		req->buf_index = READ_ONCE(sqe->buf_index);
	if (nop->flags & IORING_NOP_CQE32) {
		struct io_ring_ctx *ctx = req->ctx;

		if (!(ctx->flags & (IORING_SETUP_CQE32|IORING_SETUP_CQE_MIXED)))
			return -EINVAL;
		nop->extra1 = READ_ONCE(sqe->off);
		nop->extra2 = READ_ONCE(sqe->addr);
	}
	return 0;
}
```

1. `io_kiocb_to_cmd(req, struct io_nop)` 把 `req->cmd.data`(56 字节,`include/linux/io_uring_types.h:748`)解释为 40 字节的 `struct io_nop`(`io_uring/nop.c:14`),宏里的 `BUILD_BUG_ON` 保证不越界。
2. `sqe->nop_flags`(`include/uapi/linux/io_uring.h:77`;`IORING_NOP_*` 定义在 `include/uapi/linux/io_uring.h:490`–`:495`)只允许 `NOP_FLAGS`(`io_uring/nop.c:23(NOP_FLAGS)`)里的 6 个位,其余 `-EINVAL` —— 这是 NOP 作为"测试/练习用 op"的扩展口。
3. `IORING_NOP_INJECT_RESULT`:`sqe->len` 作为将来的 CQE 结果;`IORING_NOP_FILE` 记下 fd(默认 -1);`IORING_NOP_FIXED_FILE` 直接置 `REQ_F_FIXED_FILE`,让 `io_nop` 走 `io_file_get_fixed`;`IORING_NOP_FIXED_BUFFER` 记下 `buf_index`,供 `io_nop` 校验注册缓冲区。
4. `IORING_NOP_CQE32` 要求 ring 开了 `CQE32` 或 `CQE_MIXED`,把 `sqe->off`/`sqe->addr` 存为将来 big CQE 的 `extra1`/`extra2`。prep 阶段不碰任何可能失败的外部资源,所以除参数校验外不会失败。

### 4.11 `io_uring/nop.c:58(io_nop)` —— 最小 op 的 issue

```c
int io_nop(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_nop *nop = io_kiocb_to_cmd(req, struct io_nop);
	int ret = nop->result;
	if (nop->flags & IORING_NOP_FILE) {
		if (req->flags & REQ_F_FIXED_FILE)
			req->file = io_file_get_fixed(req, nop->fd, issue_flags);
		else
			req->file = io_file_get_normal(req, nop->fd);
		if (!req->file) {
			ret = -EBADF;
			goto done;
		}
	}
	/* IORING_NOP_FIXED_BUFFER:io_find_buf_node() 校验 buf_index,失败 -EFAULT(省略) */
done:
	if (ret < 0)
		req_set_fail(req);
	if (nop->flags & IORING_NOP_CQE32)
		io_req_set_res32(req, ret, 0, nop->extra1, nop->extra2);
	else
		io_req_set_res(req, ret, 0);
	if (nop->flags & IORING_NOP_TW) {
		req->io_task_work.func = io_req_task_complete;
		io_req_task_work_add(req);
		return IOU_ISSUE_SKIP_COMPLETE;
	}
	return IOU_COMPLETE;
}
```

- NOP 条目没有 `needs_file`,所以 `io_assign_file` 不会替它取文件;`IORING_NOP_FILE` 是 op 自己在 issue 里取,用来演练"op 自己管理文件"的写法。`IORING_NOP_FIXED_BUFFER` 用 `io_find_buf_node`(`io_uring/rsrc.c:1258(io_find_buf_node)`)校验 `buf_index` 指向的注册缓冲区。
- 结果通过 `io_req_set_res`(`io_uring/io_uring.h:353(io_req_set_res)`)或 `io_req_set_res32`(`io_uring/io_uring.h:366(io_req_set_res32)`,额外填 `req->big_cqe.extra1/extra2`,混合 ring 上加 `IORING_CQE_F_32`)写回 `req->cqe`,负值先 `req_set_fail`。
- `IORING_NOP_TW` 演练"经 task_work 完成":挂上 `io_req_task_complete`(`io_uring/io_uring.c:1366(io_req_task_complete)`)后返回 `IOU_ISSUE_SKIP_COMPLETE`,`io_issue_sqe` 据此不再投递 CQE(`io_uring/io_uring.c:1514`)。其余情况返回 `IOU_COMPLETE`,由 `io_issue_sqe` 完成。两种返回路径覆盖了 issue 返回值的两类约定,这就是 NOP 作为"示例 op"的价值。

### 4.12 `io_uring/opdef.c:861(io_uring_op_supported)` —— 支持性判定与 `io_uring_optable_init` 的校验

```c
bool io_uring_op_supported(u8 opcode)
{
	if (opcode < IORING_OP_LAST &&
	    io_issue_defs[opcode].prep != io_eopnotsupp_prep)
		return true;
	return false;
}

void __init io_uring_optable_init(void)
{
	int i;

	BUILD_BUG_ON(ARRAY_SIZE(io_cold_defs) != IORING_OP_LAST);
	BUILD_BUG_ON(ARRAY_SIZE(io_issue_defs) != IORING_OP_LAST);

	for (i = 0; i < ARRAY_SIZE(io_issue_defs); i++) {
		BUG_ON(!io_issue_defs[i].prep);
		if (io_issue_defs[i].prep != io_eopnotsupp_prep)
			BUG_ON(!io_issue_defs[i].issue);
		WARN_ON_ONCE(!io_cold_defs[i].name);
	}
}
```

- `BUILD_BUG_ON(ARRAY_SIZE(...) != IORING_OP_LAST)` 把"枚举长度 == 表长度"钉死在编译期:有人在 uapi 加了 opcode 却忘了填表,数组长度仍是 65 而枚举变成 66,编译失败(指定初始化器不会自动补齐到 `IORING_OP_LAST`)。
- 运行期循环保证:每项有 `prep`(可以是桩),非桩的 `prep` 必须配 `issue`,冷表必须有 `name`。**没有任何对表项的赋值**,即"校验而非修补"。
- `io_uring_get_opcode`(`io_uring/opdef.c:854(io_uring_get_opcode)`)则是 `opcode < IORING_OP_LAST ? io_cold_defs[opcode].name : "INVALID"`;`CONFIG_IO_URING=n` 时链接到 `include/linux/io_uring.h:49(io_uring_get_opcode)` 的 `return ""` 版本。

## 5. 配置与开关

| Kconfig | 位置 | 影响 |
| ------- | ---- | ---- |
| `CONFIG_IO_URING` | `init/Kconfig:1965`(`select IO_WQ`,`default y`) | 整个 `io_uring.o`/`opdef.o` 是否编译(`io_uring/Makefile:8`);关闭时 `include/linux/io_uring.h:49(io_uring_get_opcode)` 等 stub 顶替,表不存在 |
| `CONFIG_NET` | 网络 | `net.o`/`cmd_net.o` 是否编译(`io_uring/Makefile:20`);opdef.c 中 19 处 `#if defined(CONFIG_NET)`:SENDMSG、RECVMSG、ACCEPT、CONNECT、SEND、RECV、SHUTDOWN、SOCKET、SEND_ZC、SENDMSG_ZC、BIND、LISTEN、RECV_ZC 的 `prep`/`issue`/`async_size`/`filter_*` 与对应冷表 `cleanup`/`fail` |
| `CONFIG_EPOLL` | `init/Kconfig`(被 `EVENTPOLL` 选中) | `epoll.o`(`io_uring/Makefile:15`);EPOLL_CTL、EPOLL_WAIT 两个条目 |
| `CONFIG_FUTEX` | `init/Kconfig` | `futex.o`(`io_uring/Makefile:16`);FUTEX_WAIT、FUTEX_WAKE、FUTEX_WAITV 三个条目 |
| `CONFIG_ADVISE_SYSCALLS` | `mm/Kconfig` | 不影响表;`io_madvise_prep`/`io_madvise` 的函数体(`io_uring/advise.c:33`、`:53`),关闭时 MADVISE 在 prep 阶段返回 `-EOPNOTSUPP` |
| `CONFIG_IO_URING_ZCRX` | `io_uring/Kconfig:6`(`def_bool y`,依赖 `PAGE_POOL`/`INET`/`NET_RX_BUSY_POLL`) | 不影响表;决定 `zcrx.o` 是否编译(`io_uring/Makefile:19`)以及 `io_uring/zcrx.h:96` 起是真实实现还是 `-EOPNOTSUPP` stub。RECV_ZC 的条目只受 `CONFIG_NET` 保护 |
| `CONFIG_COMPAT` | arch | 不影响表;`io_is_compat`(`io_uring/io_uring.h:267(io_is_compat)`)在 `IS_ENABLED(CONFIG_COMPAT)` 下才生效,影响 `vectored` 读写家族与网络家族导入 iovec 时的布局解释,以及 `io_uring/register.c:328`、`io_uring/wait.c:259` 的 compat 参数转换 |
| `CONFIG_IO_URING_BPF` / `CONFIG_IO_URING_BPF_OPS` | `io_uring/Kconfig:12`、`:17` | 不影响表;决定 `bpf_filter.o`/`bpf-ops.o`(`io_uring/Makefile:22`–`:23`),即 `filter_pdu_size`/`filter_populate` 的消费者是否存在(16 篇) |
| `CONFIG_PROC_FS` / `CONFIG_NET_RX_BUSY_POLL` | fs / net | `fdinfo.o`(`io_uring/Makefile:21`,即 `io_uring_get_opcode` 的 fdinfo 消费者)/ `napi.o`(`io_uring/Makefile:17`,NAPI 忙轮询,06 篇) |

运行期开关:`kernel.io_uring_disabled`(`Documentation/admin-guide/sysctl/kernel.rst:496`)只控制能否 `io_uring_setup()`,不影响表内容。

## 6. 与其他模块的交互

### 6.1 上游:谁读表

- **提交主干**(02/03 篇):`io_submit_sqes` → `io_submit_sqe` → `io_init_req`(属性位 + `prep`)→ `io_issue_sqe` → `__io_issue_sqe`(`audit_skip` + `issue`)。SQPOLL 线程(06 篇)与 io-wq(05 篇)复用同一条路径。
- **异步回退**:`io_queue_async`/`io_queue_sqe_fallback`/`io_submit_sqe` 读冷表 `sqe_copy`;`io_prep_async_work` 读 `hash_reg_file`/`unbound_nonreg_file` 并与 io-wq 的 `IO_WQ_WORK_HASHED`/`UNBOUND`/`CONCURRENT` 标志对接;`io_wq_submit_work` 读 `pollin`/`pollout`。
- **poll**(13 篇):`io_arm_poll_handler` 读 `pollin`/`pollout`/`poll_exclusive`。**资源与缓冲区**(07/08 篇):`buffer_select` 与 `REQ_F_BUFFER_SELECT`、`req->buf_index`;`needs_file` 与 fixed file 表。**BPF**(16 篇):`io_uring_populate_bpf_ctx`/`io_bpf_filter_import` 读 `filter_pdu_size`/`filter_populate`。**fdinfo/trace**(17 篇):`io_uring_get_opcode`、`is_128`。
- **外部依赖**:audit(`audit_uring_entry()`/`audit_uring_exit()`,由 `audit_skip` 控制);块层(`blk_start_plug_nr_ios()`/`blk_finish_plug()`,由 `plug` + `need_plug` 控制;`ioprio_check_cap()` 由 `ioprio` 放行);io-wq(`io_wq_hash_work()`、`IO_WQ_WORK_UNBOUND`/`CONCURRENT`,见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md));LSM(`security_uring_override_creds()`,`io_uring/io_uring.c:1920`,与表无关但同在 `io_init_req`)。

### 6.2 下游:表指向的实现文件

| 实现文件 | 承担的 op | 篇 |
| -------- | -------- | -- |
| `nop.c` | NOP、NOP128 | 04 |
| `rw.c`;`sync.c`、`advise.c`、`splice.c` | 读写 9 项;FSYNC、SYNC_FILE_RANGE、FALLOCISE;FADVISE、MADVISE;SPLICE、TEE | 09/10 |
| `openclose.c`、`fs.c`、`xattr.c`、`statx.c`、`truncate.c`、`uring_cmd.c` | OPENAT/OPENAT2/CLOSE/PIPE/FIXED_FD_INSTALL;RENAMEAT 等 5 个;4 个 XATTR;STATX;FTRUNCATE;URING_CMD(×2) | 10 |
| `net.c`、`zcrx.c`;`poll.c`、`epoll.c`、`timeout.c` | 13 个 `CONFIG_NET` op、RECV_ZC;POLL_ADD/POLL_REMOVE、EPOLL_CTL/EPOLL_WAIT、TIMEOUT/TIMEOUT_REMOVE/LINK_TIMEOUT | 11/12;13 |
| `cancel.c`、`waitid.c`、`futex.c`、`msg_ring.c`;`rsrc.c`、`kbuf.c` | ASYNC_CANCEL、WAITID、3 个 FUTEX、MSG_RING;FILES_UPDATE、PROVIDE/REMOVE_BUFFERS | 14;07/08 |

与传统 AIO 的对照:libaio 只支持 `pread/pwrite/fsync` 三类 `io_submit()` 操作,io_uring 通过本表把 65 种操作统一到同一个 SQE/CQE 接口,见 [../fs/04-fs-aio.md](../fs/04-fs-aio.md);系统调用入口 `io_uring_setup/enter/register` 见 [../syscall/10-syscall.md](../syscall/10-syscall.md)。

### 6.3 本系列文档索引

| 篇 | 文档 | 主题 |
| -- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表(本篇) |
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
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

相关跨目录文档:[../ebpf/00-ebpf-overview.md](../ebpf/00-ebpf-overview.md)(BPF 总览,16 篇的前置)、[../net/14-net-xdp.md](../net/14-net-xdp.md)(NAPI busy poll 与 XDP,与 06/12 篇相关)。

## 7. 参考资料

- `Documentation/admin-guide/sysctl/kernel.rst:496`(`io_uring_disabled`):运行期禁用 io_uring 实例创建的开关。
- `Documentation/networking/iou-zcrx.rst`:io_uring zero copy Rx(RECV_ZC,12 篇)的设计说明。
- `Documentation/networking/napi.rst:270`:NAPI busy polling 与 io_uring 接口的关系(06 篇)。
- `Documentation/filesystems/fuse/fuse-io-uring.rst`、`Documentation/filesystems/fuse/uapi/fuse-uapi-io-uring.rst`:基于 `IORING_OP_URING_CMD` 的 FUSE over io_uring(10 篇)。
- `Documentation/block/ublk.rst:436`:ublk 驱动如何消费 `uring_cmd`(10 篇);`Documentation/filesystems/vfs.rst:1041`:file_operations 的 `->uring_cmd`/`->uring_cmd_iopoll` 回调。
- 本树中**没有** `Documentation/userspace-api/io_uring/` 目录,opcode 的权威定义只能以 `include/uapi/linux/io_uring.h:255(io_uring_op)` 为准。
- 相关文档:[03-io-uring-request.md](./03-io-uring-request.md)(`io_init_req`/`io_issue_sqe` 所在的请求主干)、[../syscall/10-syscall.md](../syscall/10-syscall.md)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)。
