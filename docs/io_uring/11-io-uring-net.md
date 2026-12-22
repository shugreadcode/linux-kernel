# 11 网络操作:send/recv 家族、zerocopy 发送与 socket 管理命令

> **对应源码**:`io_uring/net.c`、`io_uring/net.h`、`io_uring/notif.c`、`io_uring/notif.h`、`io_uring/cmd_net.c`、`io_uring/register.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

本篇讲 io_uring 中"socket 型"的操作码族:`IORING_OP_SEND`/`SENDMSG`/`RECV`/`RECVMSG` 四个数据搬运 op(含 multishot(一次提交多次完成)与 bundle(一次操作消费一组 provided buffer)两种变体)、`IORING_OP_SEND_ZC`/`SENDMSG_ZC`(`MSG_ZEROCOPY` 发送,并用一个额外的 `IORING_CQE_F_NOTIF` CQE 报告"用户页何时可以复用")、连接管理 `ACCEPT`/`SOCKET`/`CONNECT`/`BIND`/`LISTEN`/`SHUTDOWN`,以及 socket 文件上的 `IORING_OP_URING_CMD`(`SOCKET_URING_OP_*` 命令)。它们在 io_uring 中的位置是 [04-io-uring-opdef.md](./04-io-uring-opdef.md) 操作码表里带 `pollin`/`pollout` 属性的那一簇:`->prep()` 在提交上下文把 SQE 翻译成 `struct io_sr_msg`/`io_accept`/`io_connect` 等私有结构并导入用户缓冲区,`->issue()` 直接调用 BSD socket 层的 `sock_sendmsg()`/`sock_recvmsg()`/`do_accept()`/`__sys_connect_file()` 等内核内部接口 —— 与 `send(2)`/`recv(2)` 共用 [../net/04-net-socket.md](../net/04-net-socket.md) 讲的同一套 `proto_ops`,只是绕过了系统调用入口、fd 查找与阻塞等待。入口是 `io_uring/net.c`(2028 行,全部 send/recv 与连接管理)、`io_uring/notif.c`(141 行,zerocopy 通知)与 `io_uring/cmd_net.c`(201 行,socket 上的 uring_cmd)。

本篇的难点不是"怎么发一个包",而是三件事:① 同一个 `->issue()` 会在提交上下文(`IO_URING_F_NONBLOCK`)、armed poll(已挂起的轮询)的 task_work(`IO_URING_F_MULTISHOT`)与 io-wq worker(`IO_URING_F_UNLOCKED`)三种上下文里运行,代码如何用返回值 `IOU_COMPLETE`/`-EAGAIN`(与 `IOU_RETRY` 同值)/`IOU_REQUEUE` 把"内联完成、挂 poll 重试、交给 io-wq、排到队尾"分开;② multishot/bundle 如何依据 `msg_inq`(socket 中剩余数据量)、`REQ_F_BL_EMPTY`、`MULTISHOT_MAX_RETRY` 决定每收完一次是"投 CQE 并置 `IORING_CQE_F_MORE` 继续"还是"收尾";③ SEND_ZC 的 notif(通知请求)如何伪装成一个 `IORING_OP_NOP` 请求,借 `ubuf_info` 的引用计数在 skb 释放时触发第二个 CQE。

全文结构:§2 数据结构(`io_sr_msg`/`io_async_msghdr`/`msghdr`/连接管理结构/`io_notif_data`/uAPI 标志)→ §3 流程(请求生命周期、send 的三种缓冲区来源、RECV multishot 流程图、bundle、SEND_ZC 两个 CQE 的时序图、连接管理、socket 上的 uring_cmd、与旧版本差异)→ §4 逐函数走读(13 小节,20 余个函数)→ §5 Kconfig 与 tracepoint → §6 模块交互与系列索引 → §7 参考资料。零拷贝接收 `IORING_OP_RECV_ZC` 的主体(`io_zcrx_recv()`)归 [12-io-uring-zcrx.md](./12-io-uring-zcrx.md),本篇只讲 `io_recvzc_prep()`/`io_recvzc()` 入口;NAPI 忙轮询归 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md);armed poll 内部归 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md);pbuf ring 的选择/commit/回收归 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md);task_work 归 [15-io-uring-task-work.md](./15-io-uring-task-work.md)。

## 2. 关键数据结构

### 2.1 `struct io_sr_msg`:SEND/SENDMSG/RECV/RECVMSG/SEND_ZC 共用的私有数据(`io_uring/net.c:67`)

```c
struct io_sr_msg {
	struct file			*file;
	union {
		struct compat_msghdr __user	*umsg_compat;
		struct user_msghdr __user	*umsg;
		void __user			*buf;
	};
	int				len;
	unsigned			done_io;
	unsigned			msg_flags;
	unsigned			nr_multishot_loops;
	u16				flags;
	/* initialised and used only by !msg send variants */
	u16				buf_group;
	/* per-invocation mshot limit */
	unsigned			mshot_len;
	/* overall mshot byte limit */
	unsigned			mshot_total_len;
	void __user			*msg_control;
	/* used only for send zerocopy */
	struct io_kiocb 		*notif;
};
```

它经 `io_kiocb_to_cmd()` overlay 到 `req->cmd`(`include/linux/io_uring_types.h:745(struct io_cmd_data)`,64 字节),第一个成员必须是 `struct file *`,与 `req->file` 是同一个存储单元(03 篇 §2.2)。六个 opcode 共用这一个结构,靠 `req->opcode` 与 `flags` 区分语义:

| 字段 | 含义 |
| ---- | ---- |
| `file` | 目标 socket 文件;issue 开头用 `sock_from_file()` 取回 `struct socket`,失败即 `-ENOTSOCK` |
| `buf` / `umsg` / `umsg_compat` | union:`RECV`/`SEND` 指向缓冲区;`RECVMSG`/`SENDMSG` 指向用户态 `struct user_msghdr`(compat 进程为 `compat_msghdr`);`IORING_SEND_VECTORIZED` 的 `SEND[_ZC]` 指向 `struct iovec` 数组 |
| `len` | `sqe->len`。非向量 op 是字节数,向量 op 是 iovec 个数;使用 provided buffer 时在选择后被改写为选中缓冲区的长度(`io_uring/net.c:627`) |
| `done_io` | 分段收发时已完成字节数:`MSG_WAITALL` 短收发重试时累加(`io_uring/net.c:579`),完成时加回结果(`io_uring/net.c:588`);`io_sendrecv_fail()` 失败时用它替代错误码 |
| `msg_flags` | `sqe->msg_flags`;send 路径强制 `\| MSG_NOSIGNAL`(与 send(2) 不同,对端关闭不触发 SIGPIPE),compat 环加 `MSG_CMSG_COMPAT`,bundle send 强制 `MSG_WAITALL`,ZC 再加 `MSG_ZEROCOPY` |
| `nr_multishot_loops` | multishot 在同一轮 poll 内连续重试的次数,超过 `MULTISHOT_MAX_RETRY`(32,`io_uring/net.c:111`)则 `IOU_REQUEUE` 排到队尾 —— 注释说明这是为了让洪泛的客户端与其他请求之间公平 |
| `flags` | `sqe->ioprio`:低 8 位是 uAPI 标志(§2.6),高 8 位是内核内部的 `enum sr_retry_flags`(§2.7) |
| `buf_group` | 仅 `SEND`/`RECV`(非 msg 变体)使用:`IOSQE_BUFFER_SELECT` 时的 buffer group,来自 `req->buf_index` |
| `mshot_len` / `mshot_total_len` | multishot 的"每次上限"/"总量上限":`RECV + IORING_RECV_MULTISHOT` 时 `mshot_len = sqe->len`、`mshot_total_len = sqe->optlen`(可选,`io_uring/net.c:837`) |
| `msg_control` / `notif` | `SENDMSG` 保存的用户态 control 指针:`____sys_sendmsg()` 会把 `msg_control` 改成内核栈缓冲区,重试前要恢复(`io_uring/net.c:569`);`notif` 仅 SEND_ZC/SENDMSG_ZC:`io_alloc_notif()` 分配的通知请求,完成第一个 CQE 后由 `io_notif_flush()` 释放 |

### 2.2 `struct io_async_msghdr`:跨异步阶段保存的 `msghdr`(`io_uring/net.h:8`)

```c
struct io_async_msghdr {
#if defined(CONFIG_NET)
	struct iou_vec				vec;

	struct_group(clear,
		int				namelen;
		struct iovec			fast_iov;
		__kernel_size_t			controllen;
		__kernel_size_t			payloadlen;
		struct sockaddr __user		*uaddr;
		struct msghdr			msg;
		struct sockaddr_storage		addr;
	);
#else
	struct_group(clear);
#endif
};
```

它是 `io_issue_defs[]` 中六个收发 op 的 `.async_size`,由 `io_msg_alloc_async()`(`io_uring/net.c:187`)从 per-ring 缓存 `ctx->netmsg_cache` 分配并挂到 `req->async_data`。`struct_group(clear, ...)` 的用处:ring 创建时 `io_alloc_cache_init(&ctx->netmsg_cache, IO_ALLOC_CACHE_MAX, sizeof(struct io_async_msghdr), offsetof(struct io_async_msghdr, clear))`(`io_uring/io_uring.c:260(netmsg_cache)`)把 `init_clear` 设成 `clear` 的偏移,于是从缓存复用旧对象时只清零 `clear` 之后的字段,`vec`(可能缓存着一个大 iovec 数组)保留给 `io_msg_alloc_async()` 显式处理。

| 字段 | 含义 |
| ---- | ---- |
| `vec` | `struct iou_vec`(`include/linux/io_uring_types.h:173(struct iou_vec)`):`{iovec 指针, nr}`。`__import_iovec()` 发现栈上 `fast_iov` 不够用时把堆分配的 iov 数组挂到这里;`io_msg_alloc_async()` 看到 `hdr->vec.iovec` 非空就置 `REQ_F_NEED_CLEANUP`;回收时 `nr > IO_VEC_CACHE_SOFT_CAP`(256,`io_uring/rsrc.h:10(IO_VEC_CACHE_SOFT_CAP)`)则不再缓存直接 `io_vec_free()` |
| `namelen` / `controllen` / `payloadlen` | 只给 multishot `RECVMSG` 用:prep 时记下用户给的 `msg_namelen`/`msg_controllen`(`io_recvmsg_mshot_prep()`),issue 时 `payloadlen` 是扣掉头部后留给 payload 的长度 |
| `fast_iov` | 单段 iovec 的内嵌存储;`io_net_import_vec()`/`io_send_select_buffer()` 都以它为默认 iov |
| `uaddr` | `RECVMSG` 的用户态 `msg_name` 指针:内核把地址收进 `addr` 后由 `____sys_recvmsg()` 搬回用户态;multishot 不用它(直接写进用户缓冲区) |
| `msg` | 真正交给协议栈的 `struct msghdr`;`msg.msg_name` 在 SEND 指向 `&addr`,RECV 由 `____sys_recvmsg()` 改成它自己的栈变量 |
| `addr` | `sockaddr_storage`:SEND 的 `sqe->addr2` 经 `move_addr_to_kernel()` 拷进来的目的地址;`RECVMSG` 的 `msg_name` 也落在这里 |

### 2.3 `struct msghdr` 中与本篇相关的字段(`include/linux/socket.h:71(struct msghdr)`)

| 字段 | 谁写 | 作用 |
| ---- | ---- | ---- |
| `msg_name`/`msg_namelen` | `io_msg_copy_hdr()` → `__copy_msghdr()`(`net/socket.c:2590(__copy_msghdr)`)或 `__get_compat_msghdr()`(`net/compat.c:36(__get_compat_msghdr)`) | 地址;`sock_sendmsg()` 会先把名字拷到栈上再调协议,防止协议栈改写 `kmsg->addr`(`net/socket.c:826(sock_sendmsg)`) |
| `msg_iter` | `import_ubuf()` / `__import_iovec()` / `io_import_reg_buf()` / `io_import_reg_vec()` / `iov_iter_init()` | 数据迭代器,`iov_iter` 细节见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md) |
| `msg_inq` / `msg_get_inq` | io_uring 置 `msg_get_inq = 1`,协议栈回填 `msg_inq` | 接收后 socket 里还剩多少字节;`> 0` → `IORING_CQE_F_SOCK_NONEMPTY`,multishot 用 `> 1` 决定是否继续收 |
| `msg_control` / `msg_control_user` / `msg_control_is_user` | `io_msg_copy_hdr()` 设 `msg_control_user` 与 `msg_control_is_user = 1` | 控制数据(cmsg);`____sys_sendmsg()` 从用户态拷到内核并把 `msg_control` 换成内核指针,`io_recvmsg_multishot()` 则把 `msg_control_user` 指进用户缓冲区尾部 |
| `msg_flags` | send:io_uring 自己写(`io_uring/net.c:691`);recv:协议栈回填 `MSG_TRUNC`/`MSG_CTRUNC`/`MSG_OOB` 等 | `io_recvmsg_multishot()` 只把 `MSG_CMSG_CLOEXEC\|MSG_CMSG_COMPAT` 放进 `msg_flags`,其余标志由 `flags` 参数传给 `sock_recvmsg()`(`io_uring/net.c:996`) |
| `msg_ubuf` | `io_sendmsg_zc()`:`&io_notif_to_data(sr->notif)->uarg`(`io_uring/net.c:1598`) | 非空即"调用者自带 `ubuf_info`",TCP/UDP 不再走 `msg_zerocopy_realloc()`(`net/ipv4/tcp.c:1144(msg_ubuf)`、`net/ipv4/ip_output.c:1017(msg_ubuf)`) |
| `sg_from_iter` | `io_send_zc_prep()`:固定缓冲区用 `io_sg_from_iter`,否则 `io_sg_from_iter_iovec` | 协议栈在 `__zerocopy_sg_from_iter()`(`net/core/datagram.c:749(__zerocopy_sg_from_iter)`)里优先调它把用户页装进 skb frags |

### 2.4 连接管理 op 与 RECV_ZC 的私有结构(`io_uring/net.c:24`–`:118`)

| 结构 / 定义 | opcode | 字段与含义 |
| ---------- | ------ | ---------- |
| `struct io_shutdown`(`io_uring/net.c:24`) / `struct io_listen`(`io_uring/net.c:62`) | `SHUTDOWN` / `LISTEN` | `how`:`sqe->len`(`SHUT_RD`/`SHUT_WR`/`SHUT_RDWR`),prep 时强制 `REQ_F_FORCE_ASYNC`,只在 io-wq 里阻塞执行 / `backlog`:`sqe->len` |
| `struct io_accept`(`io_uring/net.c:29`) | `ACCEPT` | `addr`/`addr_len`(`sqe->addr`/`addr2`,对端地址回填);`flags`:`sqe->accept_flags`,只允许 `SOCK_CLOEXEC`/`SOCK_NONBLOCK`(后者在值不同时换成 `O_NONBLOCK`);`iou_flags`:`sqe->ioprio` 的 `IORING_ACCEPT_*`;`file_slot`:`sqe->file_index`,0 表示返回普通 fd;`nofile`:prep 时读 `rlimit(RLIMIT_NOFILE)` |
| `struct io_socket`(`io_uring/net.c:39`) | `SOCKET` | `domain`/`type`/`protocol`:`sqe->fd`/`off`/`len`;`flags`:`type & ~SOCK_TYPE_MASK`;`file_slot`、`nofile` 同上 |
| `struct io_connect`(`io_uring/net.c:49`) | `CONNECT` | `addr`/`addr_len`:用户态地址;`in_progress`:已收到 `-EINPROGRESS`,再次 issue 前先 `vfs_poll(EPOLLERR)`;`seen_econnaborted`:已容忍过一次 `-ECONNABORTED`。`async_data` 是 `sockaddr_storage`(opdef `.async_size`) |
| `struct io_bind`(`io_uring/net.c:57`) | `BIND` | `addr_len`;地址在 `async_data`(`sockaddr_storage`),prep 时 `move_addr_to_kernel()` 拷入 |
| `struct io_recvzc`(`io_uring/net.c:113`) | `RECV_ZC` | `flags`(`sqe->ioprio`)、`len`(`sqe->len`,剩余预算,被 `io_zcrx_recv()` 原地递减)、`ifq`:`xa_load(&ctx->zcrx_ctxs, sqe->zcrx_ifq_idx)` 得到的 RX 队列 |

### 2.5 `struct io_notif_data`:zerocopy 通知请求的私有数据(`io_uring/notif.h:13`)

```c
#define IO_NOTIF_UBUF_FLAGS	(SKBFL_ZEROCOPY_FRAG | SKBFL_DONT_ORPHAN)

struct io_notif_data {
	struct file		*file;
	struct ubuf_info	uarg;

	struct io_notif_data	*next;
	struct io_notif_data	*head;

	unsigned		account_pages;
	bool			zc_report;
	bool			zc_used;
	bool			zc_copied;
};
```

一个 notif 就是一个 `struct io_kiocb`(`opcode = IORING_OP_NOP`,`file = NULL`),它的 `cmd` 区 overlay 成 `io_notif_data`;第一个成员 `file` 同样是为满足"首成员是 file 指针"的约定,实际恒为 `NULL`。

| 字段 | 含义 |
| ---- | ---- |
| `uarg` | 嵌入的 `struct ubuf_info`(`include/linux/skbuff.h:547(struct ubuf_info)`):`ops = &io_ubuf_ops`(`io_uring/notif.c:109(io_ubuf_ops)`)、`flags = IO_NOTIF_UBUF_FLAGS`、`refcnt = 1`。每个引用了用户页的 skb 持一个引用;发送请求自己持有最初那一个,由 `io_notif_flush()` 归还 |
| `head` / `next` | `io_link_skb()` 把"同一 skb 上追加的多个 notif"串成单链表:`nd->head = prev_nd->head`、`prev_nd->next = nd`,只有 head 的 `uarg` 挂在 skb 上,其余 notif 的 refcount 归零后转发给 head(`io_tx_ubuf_complete()`) |
| `account_pages` | `io_notif_account_mem()` 向 `ctx->user->locked_vm` 预充的页数(`(len >> PAGE_SHIFT) + 2`),`io_notif_tw_complete()` 归还 |
| `zc_report` / `zc_used` / `zc_copied` | `IORING_SEND_ZC_REPORT_USAGE` 时有效:每次 `complete` 回调 `success && skb` 置 `zc_used`(确实零拷贝发出过),`!success` 置 `zc_copied`(被复制/丢弃);完成时 `zc_copied \|\| !zc_used` → `cqe.res \|= IORING_NOTIF_USAGE_ZC_COPIED` |

### 2.6 uAPI 标志与 CQE 标志(`include/uapi/linux/io_uring.h`)

`sqe->ioprio` 对收发 op 不是 I/O 优先级而是标志位(`io_issue_def.ioprio = 1`),低 8 位对用户可见(注释见 `include/uapi/linux/io_uring.h:403`–`:451`):

| 标志 | 值 / 位置 | 用在 | 含义(以 uAPI 注释与源码为准) |
| ---- | -------- | ---- | ---- |
| `IORING_RECVSEND_POLL_FIRST` | `1U << 0`,`include/uapi/linux/io_uring.h:437(IORING_RECVSEND_POLL_FIRST)` | 全部收发 op、`RECV_ZC`、`ACCEPT`(独立位 `IORING_ACCEPT_POLL_FIRST`) | 不先尝试收发,直接挂 poll;实现为"`!(REQ_F_POLLED)` 时 issue 返回 `-EAGAIN`"(`io_uring/net.c:559`) |
| `IORING_RECV_MULTISHOT` | `1U << 1`,`include/uapi/linux/io_uring.h:438(IORING_RECV_MULTISHOT)` | `RECV`/`RECVMSG`/`RECV_ZC` | multishot,必须配合 `IOSQE_BUFFER_SELECT`(RECV/RECVMSG)或必置(RECV_ZC);置 `REQ_F_APOLL_MULTISHOT` |
| `IORING_RECVSEND_FIXED_BUF` | `1U << 2`,`include/uapi/linux/io_uring.h:439(IORING_RECVSEND_FIXED_BUF)` | 仅 `SEND`/`RECV`/`SEND_ZC`/`SENDMSG_ZC` | 用注册缓冲区,索引在 `sqe->buf_index`;prep 只置 `REQ_F_IMPORT_BUFFER`,issue 时才 `io_import_reg_buf()` |
| `IORING_SEND_ZC_REPORT_USAGE` | `1U << 3`,`include/uapi/linux/io_uring.h:440(IORING_SEND_ZC_REPORT_USAGE)` | `SEND_ZC`/`SENDMSG_ZC` | notif CQE 的 `res` 报告是否真的零拷贝 |
| `IORING_RECVSEND_BUNDLE` | `1U << 4`,`include/uapi/linux/io_uring.h:441(IORING_RECVSEND_BUNDLE)` | 仅 `RECV`/`SEND`(msg 变体拒绝) | 一次从 buffer group 取尽量多的缓冲区;send 置 `REQ_F_MULTISHOT`,每次 CQE 一个 bundle |
| `IORING_SEND_VECTORIZED` | `1U << 5`,`include/uapi/linux/io_uring.h:442(IORING_SEND_VECTORIZED)` | `SEND`/`SEND_ZC`(可与 FIXED_BUF 组合);`SENDMSG` 内部强制置位 | `sqe->addr` 指向 `struct iovec` 数组,`sqe->len` 是段数 |
| `IORING_NOTIF_USAGE_ZC_COPIED` | `1U << 31`,`include/uapi/linux/io_uring.h:451(IORING_NOTIF_USAGE_ZC_COPIED)` | notif CQE 的 `res` | 数据被(部分)复制而非零拷贝 |
| `IORING_ACCEPT_MULTISHOT` / `IORING_ACCEPT_DONTWAIT` / `IORING_ACCEPT_POLL_FIRST` | `1U << 0/1/2`,`include/uapi/linux/io_uring.h:456(IORING_ACCEPT_MULTISHOT)`–`:458` | `ACCEPT`(`sqe->ioprio`) | multishot accept(必须用 fixed file 槽位,`io_uring/net.c:1674`);`-EAGAIN` 直接完成不再重试(`REQ_F_NOWAIT`);先 poll |

CQE `flags`(`include/uapi/linux/io_uring.h:539(IORING_CQE_F_MORE)`–`:542`):

| 标志 | 含义 |
| ---- | ---- |
| `IORING_CQE_F_MORE` | 本 SQE 还会有后续 CQE:multishot recv、bundle send/recv、multishot accept,以及 SEND_ZC 的**第一个** CQE(表示 notif CQE 尚未到来) |
| `IORING_CQE_F_SOCK_NONEMPTY` | 收发之后 socket 里还有数据(`msg_inq > 0`);accept 时表示 `is_empty == 0`(accept 队列非空,`net/ipv4/inet_connection_sock.c:691(is_empty)`) |
| `IORING_CQE_F_NOTIF` | 这是 SEND_ZC 的通知 CQE;其 `user_data` 取 `sqe->addr3`,为 0 时沿用 SQE 的 `user_data` |
| `IORING_CQE_F_BUF_MORE` | 增量消费(`IOBL_INC`)的 provided buffer 还没填满,同一 bid 下次继续用(08 篇) |
| `IORING_CQE_F_BUFFER` + 高 16 位 bid | 使用了 provided buffer,起始 buffer id 在 `flags >> 16` |
| `IORING_CQE_F_TSTAMP_HW` / `tstype` | `SOCKET_URING_OP_TX_TIMESTAMP`:bit 16 表示硬件时间戳,bits 17+ 是 `SOF_TIMESTAMPING_TX_*` 类型(`include/uapi/linux/io_uring.h:1054(IORING_CQE_F_TSTAMP_HW)`) |

### 2.7 内部标志 `enum sr_retry_flags`(`io_uring/net.c:94`)与 socket 命令号

uAPI 只用 `sqe->ioprio` 的低 8 位,高 8 位留给内核在重试之间传递状态:

| 标志 | 置位点 | 含义 |
| ---- | ------ | ---- |
| `IORING_RECV_RETRY`(bit 15) | `io_recv_finish()`:bundle 本次填满了映射且 `msg_inq > 1` | 下一次 issue 是"接着上次"的 bundle 重试;完成后把上一次 CQE 的 `cflags` 中 `CQE_F_MASK` 位(`SOCK_NONEMPTY\|MORE\|BUF_MORE`)合并进来 |
| `IORING_RECV_PARTIAL_MAP`(bit 14) | `io_recv_buf_select()`:`arg.partial_map` | 非 INC ring 的最后一块只映射了前半段,该块会被整块消费,重试时不能再碰它的尾部 |
| `IORING_RECV_MSHOT_CAP`(bit 13) | `io_recv_finish()`:`sr->mshot_len && sel->val >= sr->mshot_len` | 本次已达单次上限,不要再原地重试 |
| `IORING_RECV_MSHOT_LIM`(bit 12) / `_DONE`(bit 11) | prep:`sqe->optlen != 0` / `io_recv_finish()`:`mshot_total_len` 归零 | 启用了总量上限 `mshot_total_len` / 总量上限已到,即使有 `IORING_RECV_RETRY` 也不再重试 |
| `IORING_RECV_RETRY_CLEAR` / `IORING_RECV_NO_RETRY` | 组合掩码(`io_uring/net.c:101`、`:102`) | 前者是 `io_mshot_prep_retry()` 每次要清掉的位;后者是"禁止继续 bundle 重试"的全部条件 |

socket 侧的命令号是 `enum io_uring_socket_op`(`include/uapi/linux/io_uring.h:1037(enum io_uring_socket_op)`):`SIOCINQ`(0,可读字节数)、`SIOCOUTQ`、`GETSOCKOPT`、`SETSOCKOPT`、`TX_TIMESTAMP`、`GETSOCKNAME`,各命令的参数见 §3.7。`struct io_uring_recvmsg_out`(`include/uapi/linux/io_uring.h:1027(struct io_uring_recvmsg_out)`:`namelen`/`controllen`/`payloadlen`/`flags` 各一个 `__u32`)是 multishot `RECVMSG` 放在所选 provided buffer 最前面的 16 字节头部,随后是 `namelen` 字节地址、`controllen` 字节 cmsg、再往后才是 payload;`struct io_timespec`(`include/uapi/linux/io_uring.h:1056(struct io_timespec)`)与 `struct io_uring_cqe` 同为 16 字节,`TX_TIMESTAMP` 把它放进 big CQE 的后半。

### 2.8 本篇 opcode 在 `io_issue_defs[]` 中的属性(`io_uring/opdef.c`)

| opcode | 条目 | `pollin`/`pollout`/`poll_exclusive` | `buffer_select` | `.async_size` | prep → issue | cold `cleanup` / `fail` |
| ------ | ---- | ---------------------------------- | --------------- | ------------ | ------------ | ---------------------- |
| `SENDMSG` / `SEND` | `io_uring/opdef.c:138(IORING_OP_SENDMSG)`、`io_uring/opdef.c:279(IORING_OP_SEND)` | pollout | `SEND` ✓ | `io_async_msghdr` | `io_sendmsg_prep` → `io_sendmsg` / `io_send` | `io_sendmsg_recvmsg_cleanup` / `io_sendrecv_fail`(cold 表 `io_uring/opdef.c:697(IORING_OP_SEND)`) |
| `RECVMSG` / `RECV` | `io_uring/opdef.c:151(IORING_OP_RECVMSG)`、`io_uring/opdef.c:294(IORING_OP_RECV)` | pollin | ✓ | `io_async_msghdr` | `io_recvmsg_prep` → `io_recvmsg` / `io_recv` | 同上(`io_uring/opdef.c:704(IORING_OP_RECV)`) |
| `SEND_ZC` / `SENDMSG_ZC` | `io_uring/opdef.c:426(IORING_OP_SEND_ZC)`、`:440` | pollout | – | `io_async_msghdr` | `io_send_zc_prep` → `io_sendmsg_zc` | `io_send_zc_cleanup` / `io_sendrecv_fail` |
| `ACCEPT` | `io_uring/opdef.c:177(IORING_OP_ACCEPT)` | pollin + exclusive | – | – | `io_accept_prep` → `io_accept` | – |
| `CONNECT` | `io_uring/opdef.c:201(IORING_OP_CONNECT)` | pollout | – | `sockaddr_storage` | `io_connect_prep` → `io_connect`(`.filter_populate = io_connect_bpf_populate`) | – |
| `SHUTDOWN` / `SOCKET` / `BIND` / `LISTEN` | `io_uring/opdef.c:353(IORING_OP_SHUTDOWN)`、`io_uring/opdef.c:406(IORING_OP_SOCKET)`、`io_uring/opdef.c:503(IORING_OP_BIND)`、`:513` | – | – | `sockaddr_storage`(仅 BIND) | `io_shutdown_prep`/`io_socket_prep`/`io_bind_prep`/`io_listen_prep` → 同名 issue(`SOCKET`/`CONNECT` 带 `.filter_populate`,`SOCKET` 无 `needs_file`) | – |
| `RECV_ZC` | `io_uring/opdef.c:522(IORING_OP_RECV_ZC)` | pollin | – | – | `io_recvzc_prep` → `io_recvzc` | – |
| `URING_CMD` | `io_uring/opdef.c:417(IORING_OP_URING_CMD)` | –(由 cmd 自己 `io_cmd_poll_multishot()`) | ✓ | `io_async_cmd` | `io_uring_cmd_prep` → `io_uring_cmd` → `f_op->uring_cmd` | `io_uring_cmd_cleanup` |

除 `CONNECT`/`SHUTDOWN`/`BIND`/`LISTEN`/`SOCKET` 外都带 `.ioprio = 1`。`pollin`/`pollout` 决定 armed poll 监听的事件集:`io_arm_poll_handler()` 对 `pollin` 用 `EPOLLIN|EPOLLRDNORM|EPOLLPRI|EPOLLERR`(带 `REQ_F_CLEAR_POLLIN` 时去掉 `EPOLLIN`,只等 `EPOLLPRI` —— 这正是 `MSG_ERRQUEUE` 需要的),对 `pollout` 用 `EPOLLOUT|EPOLLWRNORM|EPOLLERR`(`io_uring/poll.c:739(io_arm_poll_handler)`,`REQ_F_CLEAR_POLLIN` 在 `io_uring/poll.c:754(REQ_F_CLEAR_POLLIN)`)。没有 `CONFIG_NET` 时这些条目的 `.prep` 都是 `io_eopnotsupp_prep`。

## 3. 核心流程

### 3.1 一个收发请求的生命周期

```text
io_submit_sqes() → io_init_req()(IOSQE_BUFFER_SELECT 合法性检查,io_uring.c:1864)
 └─ def->prep():io_sendmsg_prep / io_recvmsg_prep / io_send_zc_prep —— 解析 sqe->ioprio/len/msg_flags 并置
      REQ_F_NOWAIT/MULTISHOT/APOLL_MULTISHOT;io_msg_alloc_async() 取 io_async_msghdr;导入缓冲区(import_ubuf /
      io_net_import_vec / FIXED_BUF 延迟 / provided 推迟到 issue)
io_queue_sqe() → io_issue_sqe() → def->issue(req, IO_URING_F_NONBLOCK|COMPLETE_DEFER)
 ├─ IOU_COMPLETE → io_req_complete_post() 写 CQE(或先缓存到 compl_reqs 批量刷)
 ├─ -EAGAIN(含 IOU_RETRY)→ io_queue_async():REQ_F_NOWAIT → 以 -EAGAIN 失败;文件可 poll → io_arm_poll_handler()
 │     (EPOLLET,非 multishot 加 ONESHOT;就绪后 task_work io_poll_issue() 以 IO_URING_F_MULTISHOT 再调 ->issue())
 │     不可 poll → io_queue_iowq():worker 以 IO_URING_F_UNLOCKED 阻塞执行
 └─ 其他负值 → 失败(def->fail);释放时 io_clean_op():REQ_F_NEED_CLEANUP → def->cleanup()
```

关键约定:`-EAGAIN` 只在 `issue_flags & IO_URING_F_NONBLOCK` 时才被当作"请异步重试"(`include/linux/io_uring_types.h:44(IO_URING_F_NONBLOCK)` 是 `INT_MIN`,靠符号位判断);io-wq 里的 `-EAGAIN` 是真实错误。`REQ_F_POLLED`(`include/linux/io_uring_types.h:660(REQ_F_POLLED)`)在 `io_arm_apoll()`(`io_uring/poll.c:713(io_arm_apoll)`)置位,`IORING_RECVSEND_POLL_FIRST` 的所有 issue 函数开头都是同一段:`!(REQ_F_POLLED) && POLL_FIRST → -EAGAIN`,于是第一次尝试被跳过、直接进入 poll。

### 3.2 send 路径:三种数据来源与 `-EAGAIN` 的去向

```text
prep:io_sendmsg_prep() → FIXED_BUF 只许 SEND;BUNDLE 只许 SEND(MSG_WAITALL + REQ_F_MULTISHOT)
      → io_msg_alloc_async() → io_send_setup()/io_sendmsg_setup():
          普通缓冲区 import_ubuf / io_net_import_vec;FIXED_BUF 置 REQ_F_IMPORT_BUFFER 延迟到 issue;
          provided buffer 推迟到 issue;SENDMSG 经 io_msg_copy_hdr() 解析 user_msghdr 并保存 msg_control
issue:io_send() [SEND]                                   io_sendmsg() [SENDMSG]
 ├─ !REQ_F_POLLED && POLL_FIRST → -EAGAIN(先挂 poll)
 ├─ retry_bundle:io_send_select_buffer()(bundle 用 io_buffers_select,单段 import_ubuf)
 ├─ min_ret = MSG_WAITALL/bundle ? 剩余字节数 : 0
 ├─ sock_sendmsg()                                        __sys_sendmsg_sock()(处理 cmsg)
 ├─ ret < min_ret:-EAGAIN&&NONBLOCK → -EAGAIN;短写 && io_net_retry() → done_io += ret → -EAGAIN/IOU_RETRY
 │               (SEND 另经 io_net_kbuf_recyle());其他 → req_set_fail()
 ├─ ret += done_io → io_send_finish():bundle 未完 → io_req_post_cqe(F_MORE) + io_mshot_prep_retry() → goto retry_bundle
 └─ io_req_msg_cleanup() → io_netmsg_recycle():io_async_msghdr 放回 netmsg_cache(持锁时)
```

`io_net_retry()`(`io_uring/net.c:155(io_net_retry)`)只对 `MSG_WAITALL` 且 `SOCK_STREAM`/`SOCK_SEQPACKET` 为真:流式 socket 的短写是"内核发送缓冲区暂时满了",等 `EPOLLOUT` 后可以继续;数据报的短写没有意义。

### 3.3 RECV multishot:一次提交、多次完成

前提:`RECV`/`RECVMSG` + `IORING_RECV_MULTISHOT` + `IOSQE_BUFFER_SELECT`,且不能带 `MSG_WAITALL`;`RECV` 可用 `sqe->optlen` 指定总字节上限。prep 置 `REQ_F_APOLL_MULTISHOT`,`io_arm_apoll()` 因此不加 `EPOLLONESHOT`。每次 `->issue()` 只收一次,`io_recv_finish()` 决定继续还是收尾:

```mermaid
flowchart TD
    A["io_recvmsg_prep():MULTISHOT+BUFFER_SELECT<br/>REQ_F_APOLL_MULTISHOT;mshot_len=len;mshot_total_len=optlen"] --> B["io_queue_sqe() → io_recv()/io_recvmsg()"]
    B --> C["io_buffer_select():从 buf_group 取一块 buffer<br/>(RECVMSG:io_recvmsg_prep_multishot() 在前面留出头部+name+control)"]
    C -->|没有可用 buffer| E1["-ENOBUFS 失败"]
    C --> D["sock_recvmsg() / io_recvmsg_multishot()<br/>msg_get_inq=1,协议栈回填 msg_inq"]
    D -->|"-EAGAIN 且 NONBLOCK"| P["io_kbuf_recycle() 归还 buffer<br/>return IOU_RETRY → 挂 armed poll(EPOLLIN,无 ONESHOT)"]
    P -->|EPOLLIN 就绪,task_work| B2["io_poll_issue() 以 IO_URING_F_MULTISHOT 再调 ->issue()"] --> C
    D --> F["io_recv_finish()"]
    F --> G{"msg_inq > 0 ?<br/>mshot_total_len 归零?"}
    G -->|"msg_inq>0 → SOCK_NONEMPTY<br/>总量归零 → MSHOT_DONE, mshot_finished=true"| H["io_put_kbuf():commit buffer,flags 带 bid"]
    H --> I{"REQ_F_APOLL_MULTISHOT && !mshot_finished<br/>&amp;&amp; io_req_post_cqe(res, cflags|F_MORE) 成功?"}
    I -->|否| Z["io_req_set_res();清理;multishot 结束<br/>(CQ 溢出 → io_req_post_cqe 返回 false)"]
    I -->|是| J["io_mshot_prep_retry():done_io=0,len=mshot_len,清 RETRY/PARTIAL_MAP"]
    J --> K{"SOCK_NONEMPTY 或 msg_inq<0 ?"}
    K -->|"是:nr_multishot_loops++ < 32 且 !MSHOT_CAP"| L["return false → goto retry_multishot<br/>(同一轮内立即再收,不等下一次 poll)"] --> C
    K -->|"否 / 超过 32 次"| R["poll 上下文:sel->val = IOU_REQUEUE<br/>io_poll_check_events() 把 task_work 重新排队到队尾"] --> B2
```

要点:

- `io_req_post_cqe()`(`io_uring/io_uring.c:928(io_req_post_cqe)`)是 multishot 投 CQE 的唯一入口,持 `uring_lock`、直接 `io_fill_cqe_aux()`;CQ 满返回 `false`,于是 `io_recv_finish()` 走 `finish` 分支用 `IOU_COMPLETE` 结束请求(最后一个 CQE 不带 `IORING_CQE_F_MORE`)。aux CQE 不进溢出队列。
- 继续(返回 `false`)时 `->issue()` 内部 `goto retry_multishot`,同一轮 task_work 里立刻再选 buffer 再收,`nr_multishot_loops` 限制这种"忙循环"最多 32 次,之后在 poll 上下文里返回 `IOU_REQUEUE`,`io_poll_check_events()`(`io_uring/poll.c:340`)把它变成 `IOU_POLL_REQUEUE` 重新排队,给其他请求让路。
- `msg_inq < 0` 表示协议栈没有告知剩余量,也按"可能还有"处理;`ret <= 0`(对端关闭/错误)则 `mshot_finished = true`,无论 `msg_inq` 为何都结束。
- RECVMSG 的 multishot 走 `io_recvmsg_multishot()`:它**不调 `____sys_recvmsg()`**(那样会把地址/cmsg 写回用户给的指针),而是把 `msg_name` 指向栈上 `hdr.addr`、`msg_control_user` 指向所选 buffer 内的控制区,收完再 `copy_to_user()` 一次性写出 `io_uring_recvmsg_out` + 地址。

### 3.4 bundle:一次操作消费一组 provided buffer

`IORING_RECVSEND_BUNDLE` 让 `RECV`/`SEND` 在一次 issue 里从同一个 buffer group 取出**尽量多**的缓冲区拼成一个 `iov_iter`(08 篇 §4.8 的 `io_ring_buffers_peek()`),一次 `sock_recvmsg()`/`sock_sendmsg()` 填/读多块:

- **recv 侧**(`io_recv_buf_select()` 的 bundle 分支,要求持锁即非 `IO_URING_F_UNLOCKED`):`io_buffers_peek()` 只映射不 commit(`REQ_F_BUFFERS_COMMIT`),`max_len` 取 `min(msg_inq, mshot_total_len)`,`KBUF_MODE_EXPAND` 允许按需分配更大的 iovec 数组。收到 `consumed` 字节后 `io_put_kbufs(req, consumed, bl, io_bundle_nbufs(kmsg, consumed))` 只推进实际用到的块数;若本次把映射全部填满(`!iov_iter_count()`)且 `msg_inq > 1`,置 `IORING_RECV_RETRY`、`sr->len = msg_inq`、`done_io += this_ret` 返回 `false` → `goto retry_multishot` 再 peek 一组接着收,上一次的 `cflags` 通过 `req->cqe.flags` 带到下一次 CQE(`CQE_F_MASK` 位合并)。
- **send 侧**:`io_sendmsg_prep()` 把 bundle 变成 `REQ_F_MULTISHOT` + `MSG_WAITALL`(必须把映射的数据全部发完才算成功);`io_send_select_buffer()` 用 `io_buffers_select()` —— 它**立刻 commit** 并置 `REQ_F_BL_NO_RECYCLE`(数据正从这些缓冲区读出,不能归还)。每发完一组 `io_send_finish()` 投一个 CQE(`res` 为字节数,`flags` 带起始 bid 与 `F_MORE`),只要 group 非空(`!REQ_F_BL_EMPTY`)且不经过 poll(`!REQ_F_POLLED`,否则其他请求可能已经拿走了后续缓冲区)就 `io_mshot_prep_retry()` 后 `goto retry_bundle` 再选一组。
- `io_bundle_nbufs()`(`io_uring/net.c:452(io_bundle_nbufs)`):ubuf 恒为 1 段;`ITER_IOVEC` 若全部用完就是指针差,否则逐段累减 `ret` 数出用了几段。

### 3.5 SEND_ZC:两个 CQE 的时序

`IORING_OP_SEND_ZC`/`SENDMSG_ZC` 把用户页直接 pin 成 skb frags(`MSG_ZEROCOPY`),发送完成时投第一个 CQE(`IORING_CQE_F_MORE`),所有引用这些页的 skb 真正释放后再投第二个 CQE(`IORING_CQE_F_NOTIF`,`user_data = sqe->addr3`)。应用在收到第二个 CQE 前不得改写缓冲区。

```mermaid
sequenceDiagram
    participant U as 应用
    participant R as io_uring(提交上下文)
    participant T as 协议栈 tcp_sendmsg_locked / __ip_append_data
    participant K as skb(驱动/NAPI 释放)
    U->>R: SEND_ZC SQE(addr3=notif_user_data)
    R->>R: io_send_zc_prep():io_alloc_notif() 伪请求,refcnt=1<br/>msg_ubuf=&nd->uarg,sg_from_iter=io_sg_from_iter[_iovec]<br/>非 FIXED_BUF:io_notif_account_mem() 预充 RLIMIT_MEMLOCK 页
    R->>T: sock_sendmsg() / __sys_sendmsg_sock(msg_ubuf 非空,MSG_ZEROCOPY)
    T->>T: 设备支持 NETIF_F_SG 才 zc=1;否则退化为复制
    loop 每个 skb
        T->>K: skb_zerocopy_iter_stream() → io_link_skb():net_zcopy_get(&nd->uarg),skb_zcopy_init()
        T->>K: __zerocopy_sg_from_iter() → sg_from_iter():用户页/注册页填进 frags
    end
    T-->>R: ret = 已发送字节数(或 -EAGAIN/错误)
    R->>R: io_notif_flush():io_tx_ubuf_complete(NULL, uarg, true) 归还初始引用
    R-->>U: CQE#1 user_data=sqe->user_data,res=ret,flags=IORING_CQE_F_MORE
    K->>K: skb 释放 → skb_zcopy_clear() → uarg->ops->complete = io_tx_ubuf_complete()
    K->>K: refcount_dec_and_test() 为 0 ?否:等待其他 skb
    K->>R: 为 0 → __io_req_task_work_add(notif, io_notif_tw_complete)[IOU_F_TWQ_LAZY_WAKE]
    R->>R: io_notif_tw_complete():归还 account_pages;res |= ZC_COPIED(若复制过);io_req_task_complete()
    R-->>U: CQE#2 user_data=addr3,res=0|IORING_NOTIF_USAGE_ZC_COPIED,flags=IORING_CQE_F_NOTIF
```

三点细节:

1. **引用计数模型**:`io_alloc_notif()` 置 `refcnt = 1`(发送请求持有);`io_link_skb()` 对每个挂上 `uarg` 的 skb `net_zcopy_get()`;`io_sendmsg_zc()` 结束时 `io_notif_flush()` 放掉那一个,所以 notif CQE 恰好在"最后一个 skb 释放"时到来。在 io-wq(`IO_URING_F_UNLOCKED`)里不能依赖 task_work 顺序,改为留给 `io_send_zc_cleanup()` 在请求释放时 flush(`io_uring/net.c:1628`)。
2. **`io_link_skb()` 的合并**:TCP 把多次 `sendmsg` 的数据追加到同一个 skb 时,新 notif 不能再挂一个 `uarg`(一个 skb 只能指向一个),于是把它链到旧 notif 的链表上并对 head 的 `uarg` 加引用;旧 notif 完成时顺着 `next` 把所有 notif 在同一个 task_work 里一起完成(`io_notif_tw_complete()` 的 `do/while`)。不同 `ctx`/`tctx`、不同 provider(非 `io_ubuf_ops`)、或新旧 notif 自身已是链表时返回 `-EEXIST`,协议栈会换一个新 skb。
3. **两个 CQE 的顺序**:第一个 CQE 由 `io_req_complete_post()` 投递,第二个由 task_work 投递;`io_send_zc_prep()` 置 `REQ_F_POLL_NO_LAZY`,使 poll 唤醒该请求的 task_work 时不使用 `IOU_F_TWQ_LAZY_WAKE` 懒唤醒(`io_uring/poll.c:232(REQ_F_POLL_NO_LAZY)`)—— 因为一个 SEND_ZC 会产生两个 CQE,而懒唤醒按"每个 task_work 对应一个 CQE"倒计数。

### 3.6 连接管理

| op | prep | issue | 异步策略 |
| -- | ---- | ----- | -------- |
| `ACCEPT` | `io_accept_prep()`(`io_uring/net.c:1655(io_accept_prep)`):校验 `accept_flags` 只含 `SOCK_CLOEXEC\|SOCK_NONBLOCK`、`iou_flags` 只含 `ACCEPT_FLAGS`;用 fixed 槽位时禁止 `SOCK_CLOEXEC`;multishot 必须用 fixed 槽位(可为 `IORING_FILE_INDEX_ALLOC`);`IORING_ACCEPT_DONTWAIT` → `REQ_F_NOWAIT`,multishot → `REQ_F_APOLL_MULTISHOT` | `io_accept()`:非 fixed 先 `__get_unused_fd_flags()` 预留 fd → `do_accept(req->file, &arg, addr, addr_len, flags)` → `fd_install()` 或 `io_fixed_fd_install()`;`arg.is_empty == 0` → `IORING_CQE_F_SOCK_NONEMPTY`;multishot 投 CQE 后若队列非空或状态未知就 `goto retry` 原地再 accept,否则 `IOU_RETRY` | `-EAGAIN`(非阻塞 accept 无连接)且非 `DONTWAIT` → `IOU_RETRY` 挂 poll(`poll_exclusive`,`EPOLLEXCLUSIVE` 让多个等待者只唤醒一个) |
| `SOCKET` | `io_socket_prep()`(`io_uring/net.c:1800(io_socket_prep)`):`domain=fd`、`type=off`、`protocol=len`、`file_index`;`type` 中的 flags 只允许 `SOCK_CLOEXEC\|SOCK_NONBLOCK` | `io_socket()`(`io_uring/net.c:1821(io_socket)`):`__sys_socket_file()` 返回 `struct file *`,再 `fd_install()`/`io_fixed_fd_install()` | 同步完成;`-EAGAIN` 与 NONBLOCK 时返回 `-EAGAIN`(不重试) |
| `CONNECT` | `io_connect_prep()`(`io_uring/net.c:1854(io_connect_prep)`):地址 `move_addr_to_kernel()` 到 `async_data` | `io_connect()`:§4.13 | `-EAGAIN`/`-EINPROGRESS`/`-ECONNABORTED` 且非阻塞 → `-EAGAIN` 挂 poll(`pollout`);`in_progress` 后每次先 `vfs_poll(EPOLLERR)` 探测失败 |
| `BIND` | `io_bind_prep()`(`io_uring/net.c:1951(io_bind_prep)`):地址拷入 `async_data`;AF_UNIX 带路径名 → `REQ_F_FORCE_ASYNC`(`io_bind_file_create()`,`io_uring/net.c:1939(io_bind_file_create)`:避免 `filename_create()` 的 `mnt_want_write()` 在提交上下文触发 lockdep 警告) | `io_bind()`(`io_uring/net.c:1976(io_bind)`):`__sys_bind_socket()` | 阻塞型交给 io-wq |
| `LISTEN` | `io_listen_prep()`(`io_uring/net.c:1994(io_listen_prep)`) | `io_listen()`(`io_uring/net.c:2005(io_listen)`):`__sys_listen_socket(backlog)`(内部按 `somaxconn` 截断) | 同步 |
| `SHUTDOWN` | `io_shutdown_prep()`(`io_uring/net.c:125(io_shutdown_prep)`):强制 `REQ_F_FORCE_ASYNC` | `io_shutdown()`(`io_uring/net.c:138(io_shutdown)`):`WARN_ON_ONCE(IO_URING_F_NONBLOCK)`;`__sys_shutdown_sock(sock, how)` | 总是在 io-wq 里阻塞执行 |

fixed 槽位语义:`sqe->file_index` 为 0 → 返回普通 fd;为 `IORING_FILE_INDEX_ALLOC`(`include/uapi/linux/io_uring.h:141(IORING_FILE_INDEX_ALLOC)`)→ `__io_fixed_fd_install()` 从位图分配一个空槽并在 `res` 中返回槽位号;其他值 → 安装到指定槽位(`io_uring/filetable.c:114(io_fixed_fd_install)`)。

### 3.7 socket 上的 `IORING_OP_URING_CMD` 与 `RECV_ZC` 入口

`socket_file_ops.uring_cmd = io_uring_cmd_sock`(`net/socket.c:166(io_uring_cmd_sock)`),`sqe->cmd_op` 取 `enum io_uring_socket_op`,`sqe->level/optname/optval/optlen/addr/addr3` 复用为各命令的参数。通用 `io_uring_cmd()`(`io_uring/uring_cmd.c:243(io_uring_cmd)`)在调 `->uring_cmd()` 前按 ring 设置追加 `IO_URING_F_SQE128/CQE32/COMPAT` 标志;`-EAGAIN` 返回给 io_uring 走 poll 重试。

| `cmd_op` | 参数 | 实现 | 返回 |
| -------- | ---- | ---- | ---- |
| `SIOCINQ` / `SIOCOUTQ` | 无 | `io_uring_cmd_get_sock_ioctl()`(`io_uring/cmd_net.c:10(io_uring_cmd_get_sock_ioctl)`):`sk_prot->ioctl(sk, SIOCINQ/SIOCOUTQ, &arg)`,不支持则 `-EOPNOTSUPP` | 字节数 |
| `GETSOCKOPT` | `level`(只允许 `SOL_SOCKET`)、`optname`、`optval`、`optlen` | `io_uring_cmd_getsockopt()`(`io_uring/cmd_net.c:25(io_uring_cmd_getsockopt)`)→ `do_sock_getsockopt()`,optval 为用户指针、optlen 为内核变量 | 成功返回 `optlen`(而非 0) |
| `SETSOCKOPT` | 同上 | `io_uring_cmd_setsockopt()`(`io_uring/cmd_net.c:52(io_uring_cmd_setsockopt)`)→ `do_sock_setsockopt()` | 0 |
| `GETSOCKNAME` | `addr`、`addr3`(长度指针)、`optlen`(0/1,1 为 getpeername);其余字段必须为 0 | `do_getsockname(sock, peer, uaddr, ulen)`(`net/socket.c:2192(do_getsockname)`) | 0 |
| `TX_TIMESTAMP` | 要求 `IORING_SETUP_CQE32\|CQE_MIXED`;multishot(`IORING_URING_CMD_MULTISHOT`,因此也要求 `IOSQE_BUFFER_SELECT`,`io_uring/uring_cmd.c:186(io_uring_cmd_prep)`) | `io_uring_cmd_timestamp()`:首次 `io_cmd_poll_multishot(cmd, issue_flags, EPOLLERR)` 挂 `EPOLLERR` poll;从 `sk_error_queue` 摘下带 TX 时间戳且无 payload 的 skb,逐个 `io_process_timestamp_skb()` 投 big CQE(`res = tskey`,`flags = F_MORE \| tstype << 17 \| TSTAMP_HW`,`big_cqe = io_timespec`) | 处理完返回 `-EAGAIN` 重新挂 poll;CQ 溢出 `-ENOBUFS` 结束 multishot |

`IORING_OP_RECV_ZC`:`io_recvzc_prep()`(`io_uring/net.c:1331(io_recvzc_prep)`)要求 `sqe->addr/addr2/addr3` 与 `msg_flags` 全为 0、`flags` 只含 `POLL_FIRST|RECV_MULTISHOT` 且 `RECV_MULTISHOT` **必置**,用 `sqe->zcrx_ifq_idx` 从 `ctx->zcrx_ctxs` 取 `ifq`,置 `REQ_F_APOLL_MULTISHOT`(所有数据 CQE 都是 aux CQE);`io_recvzc()`(`io_uring/net.c:1359(io_recvzc)`)同样先过 `POLL_FIRST` 短路,然后调 `io_zcrx_recv(req, zc->ifq, sock, 0, issue_flags, &zc->len)`(`io_uring/net.c:1375`):`zc->len` 预算耗尽则以 `res = 0` 结束 multishot,`IOU_REQUEUE` 透传,其余错误 `-EINTR`/失败后完成,正常返回 `IOU_RETRY` 等下一次 poll。ifq 的注册是 `IORING_REGISTER_ZCRX_IFQ`(`io_uring/register.c:995`),细节见 12 篇。

### 3.8 与旧版本的差异

以下只列本树源码中核实到的、早期 io_uring 资料里通常没有的内容:

- **`IORING_OP_BIND`/`IORING_OP_LISTEN`**(`include/uapi/linux/io_uring.h:312(IORING_OP_BIND)`、`:313`)以及 `ACCEPT` 的 `IORING_ACCEPT_DONTWAIT`/`IORING_ACCEPT_POLL_FIRST`;`IORING_ACCEPT_DONTWAIT` 的实现只是置 `REQ_F_NOWAIT`,让 `io_queue_async()` 把 `-EAGAIN` 当作最终结果(`io_uring/io_uring.c:1717(io_queue_async)`)。
- **bundle**:`IORING_RECVSEND_BUNDLE`、`io_bundle_nbufs()`、`io_net_kbuf_recyle()`、`enum sr_retry_flags` 整套机制,依赖 08 篇的 `io_buffers_peek()`/`REQ_F_BUFFERS_COMMIT`/`IOBL_INC`;**multishot RECV 的总量上限**:`sqe->optlen` → `mshot_total_len`/`IORING_RECV_MSHOT_LIM`,用完即 `IORING_RECV_MSHOT_DONE`;**`IORING_SEND_VECTORIZED`** 与 `SENDMSG` 强制向量化的 `io_sendmsg_setup()`(`io_uring/net.c:366(io_sendmsg_setup)`)。
- **`SOCKET_URING_OP_TX_TIMESTAMP`/`GETSOCKNAME`** 两条 socket 命令与 `io_timespec` big CQE;`TX_TIMESTAMP` 依赖 `IORING_SETUP_CQE32`/`CQE_MIXED`(`include/uapi/linux/io_uring.h:198(IORING_SETUP_CQE32)`)。
- `io_uring/notif.h:11(IO_NOTIF_SPLICE_BATCH)` 仍定义但 `notif.c` 已无使用者 —— 推测是早期"通过 splice 管道投递通知"机制的残留,现在的 notif 完全走 CQE。
- `SENDMSG` 不直接 `sock_sendmsg()`,而是 `__sys_sendmsg_sock()` → `____sys_sendmsg()`(`net/socket.c:2656(____sys_sendmsg)`),由后者负责把 cmsg 从用户态拷进内核;`RECVMSG` 对称地走 `____sys_recvmsg()`(`net/socket.c:2908(____sys_recvmsg)`)。

## 4. 关键代码走读

### 4.1 `io_uring/net.c:394(io_sendmsg_prep)` —— SEND 与 SENDMSG 共用的 prep,以及缓冲区导入

```c
	sr->done_io = 0;
	sr->len = READ_ONCE(sqe->len);
	if (unlikely(sr->len < 0))
		return -EINVAL;
	sr->flags = READ_ONCE(sqe->ioprio);
	if (sr->flags & ~SENDMSG_FLAGS)
		return -EINVAL;
	if (sr->flags & IORING_RECVSEND_FIXED_BUF) {
		/* registered buffer send only supported for plain IORING_OP_SEND */
		if (req->opcode != IORING_OP_SEND ||
		    (req->flags & REQ_F_BUFFER_SELECT) ||
		    (sr->flags & (IORING_RECVSEND_BUNDLE|IORING_SEND_VECTORIZED)))
			return -EINVAL;
		req->buf_index = READ_ONCE(sqe->buf_index);
	}
	sr->msg_flags = READ_ONCE(sqe->msg_flags) | MSG_NOSIGNAL;
	if (sr->msg_flags & MSG_DONTWAIT)
		req->flags |= REQ_F_NOWAIT;
	if (req->flags & REQ_F_BUFFER_SELECT)
		sr->buf_group = req->buf_index;
	/* ... mshot_len/mshot_total_len 清零;BUNDLE → MSG_WAITALL + REQ_F_MULTISHOT ... */
	if (unlikely(!io_msg_alloc_async(req)))
		return -ENOMEM;
	if (req->opcode != IORING_OP_SENDMSG)
		return io_send_setup(req, sqe);
	/* ... SENDMSG 要求 sqe->addr2/file_index 为 0 ... */
	return io_sendmsg_setup(req, sqe);
```

- `SENDMSG_FLAGS`(`io_uring/net.c:391(SENDMSG_FLAGS)`)允许 `POLL_FIRST|BUNDLE|VECTORIZED|FIXED_BUF`,但 `FIXED_BUF` 只对 `SEND` 开放且与 `BUNDLE`/`VECTORIZED` 互斥(VECTORIZED+FIXED_BUF 的组合只对 `SEND_ZC` 成立,§4.8)。bundle 等价于"multishot + `MSG_WAITALL`":`REQ_F_MULTISHOT` 让 `io_wq_submit_work()` 在 io-wq 里看到它时优先挂 poll(`io_uring/io_uring.c:1609`),`MSG_WAITALL` 让短写走重试。
- `io_send_setup()`(`io_uring/net.c:320(io_send_setup)`):`sqe->addr2` 非空时 `move_addr_to_kernel()` 把目的地址拷进 `kmsg->addr` 并让 `msg_name` 指向它;随后三条缓冲区路径 —— ① `FIXED_BUF` 非向量只置 `REQ_F_IMPORT_BUFFER`(issue 时 `io_import_reg_buf()`),向量则 `io_prep_reg_iovec()` 只拷 iovec;② `REQ_F_BUFFER_SELECT` 什么都不做(issue 时 `io_send_select_buffer()`);③ `VECTORIZED` → `io_net_import_vec()`(`io_uring/net.c:213(io_net_import_vec)`,优先用 `fast_iov`/缓存的 `vec`,不够才堆分配),否则 `import_ubuf(ITER_SOURCE)`。
- `io_sendmsg_setup()`(`io_uring/net.c:366(io_sendmsg_setup)`):`sr->flags |= IORING_SEND_VECTORIZED`,`io_msg_copy_hdr()`(`io_uring/net.c:258(io_msg_copy_hdr)`)解析 `user_msghdr`(compat 走 `__get_compat_msghdr()`,否则 `io_copy_msghdr_from_user()` 一次拷 6 个字段后 `__copy_msghdr()`,并把用户的 `msg_flags` 清零只认 `sqe->msg_flags`),保存 `sr->msg_control`,`buffer_select` 时只允许 `msg_iovlen <= 1` 且只取其 `iov_len`。
- `io_msg_alloc_async()`(`io_uring/net.c:187(io_msg_alloc_async)`)经 `io_uring_alloc_async_data()`(`io_uring/io_uring.h:393(io_uring_alloc_async_data)`)从 `netmsg_cache` 取对象(只清 `clear` 段),发现缓存的 `vec.iovec` 就置 `REQ_F_NEED_CLEANUP`;请求结束时 `io_netmsg_recycle()`(`io_uring/net.c:168(io_netmsg_recycle)`)在持锁时把它放回缓存(`nr > IO_VEC_CACHE_SOFT_CAP` 的大数组先 `io_vec_free()`),io-wq(`IO_URING_F_UNLOCKED`)里只释放 iovec、让 `io_clean_op()`(`io_uring/io_uring.c:312(io_clean_op)`)稍后 `kfree`;ring 销毁时 `io_netmsg_cache_free()`(`io_uring/net.c:2022(io_netmsg_cache_free)`)逐个释放。

### 4.2 `io_uring/net.c:643(io_send)` —— SEND 主体

```c
	if (!(req->flags & REQ_F_POLLED) &&
	    (sr->flags & IORING_RECVSEND_POLL_FIRST))
		return -EAGAIN;
	if (req->flags & REQ_F_IMPORT_BUFFER) {
		ret = io_import_reg_buf(req, &kmsg->msg.msg_iter,
					(u64)(uintptr_t)sr->buf, sr->len,
					ITER_SOURCE, issue_flags);
		if (unlikely(ret))
			return ret;
		req->flags &= ~REQ_F_IMPORT_BUFFER;
	}
	flags = sr->msg_flags;           /* NONBLOCK 时再加 MSG_DONTWAIT */
retry_bundle:
	sel.buf_list = NULL;
	if (io_do_buffer_select(req)) {
		ret = io_send_select_buffer(req, issue_flags, &sel, kmsg);
		if (ret)
			return ret;
	}
	/* ... MSG_WAITALL/bundle:min_ret = iov_iter_count(msg_iter) ... */
	flags &= ~MSG_INTERNAL_SENDMSG_FLAGS;
	kmsg->msg.msg_flags = flags;
	ret = sock_sendmsg(sock, &kmsg->msg);
	if (ret < min_ret) {
		if (ret == -EAGAIN && (issue_flags & IO_URING_F_NONBLOCK))
			return -EAGAIN;
		if (ret > 0 && io_net_retry(sock, flags)) {
			sr->len -= ret;
			sr->buf += ret;
```

后半段(省略):短写时 `sr->done_io += ret` 并 `return io_net_kbuf_recyle(req, sel.buf_list, kmsg, ret)`(`io_uring/net.c:501(io_net_kbuf_recyle)`:置 `REQ_F_BL_NO_RECYCLE`,provided buffer 已 commit 不能归还,按已发送量 commit 后返回 `IOU_RETRY`);其他错误 `-ERESTARTSYS → -EINTR`、`req_set_fail()`;`ret += sr->done_io` 后 `sel.val = ret` 交 `io_send_finish()`,返回 `false` 则 `goto retry_bundle` 再选一组,否则 `io_req_msg_cleanup()` 并返回 `sel.val`。

- `MSG_DONTWAIT` 只在非阻塞上下文加;io-wq 里不加,`sock_sendmsg()`(`net/socket.c:826(sock_sendmsg)`)会阻塞等待发送缓冲区。`flags &= ~MSG_INTERNAL_SENDMSG_FLAGS` 清掉 `MSG_SPLICE_PAGES`/`MSG_SENDPAGE_*` 等内核内部位(`include/linux/socket.h:358(MSG_INTERNAL_SENDMSG_FLAGS)`),与 `sendmsg(2)` 一致。
- `io_send_select_buffer()`(`io_uring/net.c:595(io_send_select_buffer)`):非 bundle 只取 1 段,`io_buffers_select()` 返回 1 时走 `import_ubuf` 快路径,否则 `iov_iter_init(ITER_SOURCE, arg.iovs, ret, out_len)`;新分配的 iovec 数组挂到 `kmsg->vec` 并置 `REQ_F_NEED_CLEANUP`。`io_sendmsg()`(`io_uring/net.c:546(io_sendmsg)`)结构相同,差别:不处理 fixed/provided buffer,每次调用前恢复 `kmsg->msg.msg_control_user = sr->msg_control`(`io_uring/net.c:569`),调 `__sys_sendmsg_sock()`(`io_uring/net.c:571`),短写重试时把 `msg_controllen` 清零避免重发 cmsg(`io_uring/net.c:577`)。

### 4.3 `io_uring/net.c:510(io_send_finish)` —— bundle 的收尾判定

```c
	struct io_sr_msg *sr = io_kiocb_to_cmd(req, struct io_sr_msg);
	bool bundle_finished = sel->val <= 0;
	unsigned int cflags;

	/* Committed at selection time, so a bundle needs no buffer count */
	cflags = io_put_kbuf(req, sel->val, sel->buf_list);
	if (!(sr->flags & IORING_RECVSEND_BUNDLE))
		goto finish;
	/*
	 * Don't start new bundles if the buffer list is empty, or if the
	 * current operation needed to go through polling to complete.
	 */
	if (bundle_finished || req->flags & (REQ_F_BL_EMPTY | REQ_F_POLLED))
		goto finish;
	if (io_req_post_cqe(req, sel->val, cflags | IORING_CQE_F_MORE)) {
		io_mshot_prep_retry(req, kmsg);
		return false;
	}
	/* Otherwise stop bundle and use the current result. */
finish:
	io_req_set_res(req, sel->val, cflags);
	sel->val = IOU_COMPLETE;
	return true;
```

- 非 bundle 请求:`io_put_kbuf()` 归还/commit 单个 provided buffer(无则返回 0),然后 `IOU_COMPLETE`。
- bundle 停止条件:本次没发出数据、buffer group 已空(`REQ_F_BL_EMPTY`,由 `io_ring_buffers_peek()` 在 `head == tail` 时置位)、或者本次经过了 poll(`REQ_F_POLLED` —— 期间其他请求可能已取走后面的 buffer,继续会乱序)。继续时先投 CQE(`F_MORE`),再 `io_mshot_prep_retry()`(`io_uring/net.c:202(io_mshot_prep_retry)`):清 `REQ_F_BL_EMPTY`、`done_io = 0`、`len = mshot_len`、清 `RETRY|PARTIAL_MAP`;`io_req_post_cqe()` 失败(CQ 满)则改用当前结果收尾。
- `io_bundle_nbufs()`(`io_uring/net.c:452(io_bundle_nbufs)`):ubuf 恒为 1 段;`ITER_IOVEC` 若全部用完就是 `iter_iov() - iov` 的指针差,否则逐段 `min(iov_len, ret)` 累减数出用了几段。recv 侧用它决定 `io_put_kbufs()` 的 commit 块数;发送侧因为 `io_buffers_select()` 已 commit,不需要。

### 4.4 `io_uring/net.c:798(io_recvmsg_prep)` —— RECV 与 RECVMSG 共用的 prep

```c
	sr->flags = READ_ONCE(sqe->ioprio);
	if (sr->flags & ~RECVMSG_FLAGS)
		return -EINVAL;
	/* ... FIXED_BUF:只许 RECV,不与 MULTISHOT/BUNDLE/BUFFER_SELECT 组合;buf_group = buf_index ... */
	sr->msg_flags = READ_ONCE(sqe->msg_flags);
	if (sr->msg_flags & MSG_DONTWAIT)
		req->flags |= REQ_F_NOWAIT;
	if (sr->msg_flags & MSG_ERRQUEUE)
		req->flags |= REQ_F_CLEAR_POLLIN;
	sr->mshot_total_len = sr->mshot_len = 0;
	if (sr->flags & IORING_RECV_MULTISHOT) {
		if (!(req->flags & REQ_F_BUFFER_SELECT))
			return -EINVAL;
		if (sr->msg_flags & MSG_WAITALL)
			return -EINVAL;
		if (req->opcode == IORING_OP_RECV) {
			sr->mshot_len = sr->len;
			sr->mshot_total_len = READ_ONCE(sqe->optlen);
			if (sr->mshot_total_len)
				sr->flags |= IORING_RECV_MSHOT_LIM;
		} else if (sqe->optlen) {
			return -EINVAL;
		}
		req->flags |= REQ_F_APOLL_MULTISHOT;
	} else if (sqe->optlen) {
		return -EINVAL;
	}
	/* ... BUNDLE 只许 RECV;compat 加 MSG_CMSG_COMPAT ... */
	return io_recvmsg_prep_setup(req);
```

- recv 侧**不**自动加 `MSG_NOSIGNAL`,`MSG_WAITALL` 由用户决定;`MSG_ERRQUEUE` 置 `REQ_F_CLEAR_POLLIN`,让 armed poll 只等 `EPOLLPRI`(错误队列可读)。`FIXED_BUF` 的三个条件与 send 侧对称(只许 `RECV`,不与 `MULTISHOT`/`BUNDLE`/`BUFFER_SELECT` 组合)。
- multishot 三条约束:必须 `IOSQE_BUFFER_SELECT`(每次完成要一块新 buffer)、不能 `MSG_WAITALL`(与"有多少收多少"矛盾)、`optlen` 只对 `RECV` 有意义(非 multishot 时 `optlen != 0` 直接 `-EINVAL`)。
- `io_recvmsg_prep_setup()`(`io_uring/net.c:764(io_recvmsg_prep_setup)`):`RECV` 走与 `io_send_setup()` 对称的路径(`msg_get_inq = 1`,provided/fixed/ubuf 三选一);`RECVMSG` 走 `io_recvmsg_copy_hdr()`(`io_uring/net.c:744(io_recvmsg_copy_hdr)`)→ `io_msg_copy_hdr(..., &iomsg->uaddr)`(地址由 `____sys_recvmsg()` 直接写回用户态)→ 非 buffer-select 时 `io_net_import_vec(ITER_DEST)` → `io_recvmsg_mshot_prep()`(`io_uring/net.c:720(io_recvmsg_mshot_prep)`)记录 `namelen`/`controllen`。

### 4.5 `io_uring/net.c:986(io_recvmsg_multishot)` —— 把头部写进用户缓冲区

```c
	if (kmsg->namelen)
		kmsg->msg.msg_name = &hdr.addr;
	kmsg->msg.msg_flags = flags & (MSG_CMSG_CLOEXEC|MSG_CMSG_COMPAT);
	kmsg->msg.msg_namelen = 0;
	if (sock->file->f_flags & O_NONBLOCK)
		flags |= MSG_DONTWAIT;
	err = sock_recvmsg(sock, &kmsg->msg, flags);
	*finished = err <= 0;
	if (err < 0)
		return err;
	hdr.msg = (struct io_uring_recvmsg_out) {
		.controllen = kmsg->controllen - kmsg->msg.msg_controllen,
		.flags = kmsg->msg.msg_flags & ~MSG_CMSG_COMPAT
	};
	hdr.msg.payloadlen = err;
	if (err > kmsg->payloadlen)
		err = kmsg->payloadlen;
	/* copy_len = 头部 + min(msg_namelen, namelen);namelen 按 1003.1g 记截断前的值 */
	hdr.msg.namelen = kmsg->msg.msg_namelen;
	if (copy_to_user(io->buf, &hdr, copy_len)) {
		*finished = true;
		return -EFAULT;
	}
	return sizeof(struct io_uring_recvmsg_out) + kmsg->namelen +
			kmsg->controllen + err;
```

- 每次重试前 `io_recvmsg_prep_multishot()`(`io_uring/net.c:956(io_recvmsg_prep_multishot)`)把所选 buffer 切成 `[头部|name|control|payload]`:缓冲区长度小于 `hdr` 即 `-EFAULT`;让 `msg_control_user` 直接指向 control 区(协议栈通过 `msg_control_is_user` 直接写用户态),`sr->buf` 记下 buffer 起点,`*buf`/`*len` 改成 payload 区。
- `err <= 0`(0 或错误)即 `mshot_finished = true`:对端关闭或出错时 multishot 必须结束。返回值是从 buffer 起点算起的**总消费长度**(头部 + name + control + 实际 payload),作为 `consumed` 传给 `io_put_kbuf()` 决定 commit 量;`io_recvmsg()` 用 `min(ret, len)` 修正 `res`。`hdr.msg.flags` 回传 `MSG_TRUNC`/`MSG_CTRUNC`/`MSG_OOB` 等;`MSG_TRUNC` 时 `payloadlen = err` 可能大于实际拷贝量,`err` 被截到 `payloadlen`。
- `hdr` 是栈上的 `struct io_recvmsg_multishot_hdr`(`io_uring/net.c:981(struct io_recvmsg_multishot_hdr)`,头部 + `sockaddr_storage`),只拷 `头部 + 实际 namelen`,不把栈上的地址结构全量泄漏给用户。

### 4.6 `io_uring/net.c:1228(io_recv)` 与 `io_uring/net.c:1152(io_recv_buf_select)` —— RECV 主体

```c
retry_multishot:
	sel.buf_list = NULL;
	len = sr->len;
	if (io_do_buffer_select(req)) {
		sel.val = sr->len;
		ret = io_recv_buf_select(req, kmsg, &sel, issue_flags);
		if (unlikely(ret < 0)) {
			kmsg->msg.msg_inq = -1;
			goto out_free;
		}
		len = ret;
		sr->buf = NULL;
	}
	kmsg->msg.msg_flags = 0;
	kmsg->msg.msg_inq = -1;
	if (flags & MSG_WAITALL)
		min_ret = iov_iter_count(&kmsg->msg.msg_iter);
	ret = sock_recvmsg(sock, &kmsg->msg, flags);
	if (ret < min_ret) {
		if (ret == -EAGAIN && force_nonblock) {
			io_kbuf_recycle(req, sel.buf_list, issue_flags);
			return IOU_RETRY;
		}
		if (ret > 0 && io_net_retry(sock, flags) &&
		    io_net_kbuf_can_retry(req, sel.buf_list, kmsg)) {
			sr->len -= ret;
			sr->buf += ret;
			sr->done_io += ret;
			return io_net_kbuf_recyle(req, sel.buf_list, kmsg, ret);
		}
```

- `io_recv_buf_select()` 两条路:持锁且 bundle → `io_buffers_peek()`(`io_uring/net.c:1187`,多块、不 commit,`max_len = min(msg_inq, mshot_total_len)`,`partial_map` → `IORING_RECV_PARTIAL_MAP`),单块走 `import_ubuf` 快路径;否则 `io_buffer_select()`(`io_uring/net.c:1211`)单块(`sel.addr` 为空即 `-ENOBUFS`,长度封顶 `MAX_RW_COUNT`)。后半段(省略):`-ERESTARTSYS → -EINTR`、`req_set_fail()`;`MSG_WAITALL` 下收到 `MSG_TRUNC`/`MSG_CTRUNC` 也算失败(用户要求"完整"却截断);`mshot_finished = ret <= 0`;`consumed = min(ret, len)`(`MSG_TRUNC` 时只算真正填进 buffer 的);`ret += done_io`,无进展则 `io_kbuf_recycle()`;`sel.val = ret` 后交 `io_recv_finish()`,`false` 则 `goto retry_multishot`。
- `io_net_kbuf_can_retry()`(`io_uring/net.c:491(io_net_kbuf_can_retry)`):短收重试的前提是 provided buffer 可以继续写 —— 非 ring 提供(未在选中时 commit)可以;ring 提供时要求不是 `IOBL_INC` 且映射的是单块 ubuf(注释解释:增量消费的尾部、或 bundle 里未用的块都可能已被别人拿走,不能预判)。

### 4.7 `io_uring/net.c:870(io_recv_finish)` —— multishot 与 bundle 的共同收尾

```c
	if (kmsg->msg.msg_inq > 0)
		cflags |= IORING_CQE_F_SOCK_NONEMPTY;
	/* ... MSHOT_LIM:mshot_total_len -= 本次字节数,归零则 MSHOT_DONE + mshot_finished ... */
	if (sr->flags & IORING_RECVSEND_BUNDLE) {
		size_t this_ret = sel->val - sr->done_io;
		cflags |= io_put_kbufs(req, consumed, sel->buf_list, io_bundle_nbufs(kmsg, consumed));
		if (sr->flags & IORING_RECV_RETRY)
			cflags = req->cqe.flags | (cflags & CQE_F_MASK);
		if (sr->mshot_len && sel->val >= sr->mshot_len)
			sr->flags |= IORING_RECV_MSHOT_CAP;
		if (req->flags & REQ_F_BL_EMPTY)
			goto finish;
		/* ... 填满映射且 msg_inq > 1:置 IORING_RECV_RETRY,return false ... */
	} else {
		cflags |= io_put_kbuf(req, consumed, sel->buf_list);
	}
	if ((req->flags & REQ_F_APOLL_MULTISHOT) && !mshot_finished &&
	    io_req_post_cqe(req, sel->val, cflags | IORING_CQE_F_MORE)) {
		sel->val = IOU_RETRY;
		io_mshot_prep_retry(req, kmsg);
		if (cflags & IORING_CQE_F_SOCK_NONEMPTY || kmsg->msg.msg_inq < 0) {
			if (sr->nr_multishot_loops++ < MULTISHOT_MAX_RETRY &&
			    !(sr->flags & IORING_RECV_MSHOT_CAP))
				return false;
			sr->nr_multishot_loops = 0;   /* 并清 MSHOT_CAP */
			if (issue_flags & IO_URING_F_MULTISHOT)
				sel->val = IOU_REQUEUE;
		}
		return true;
	}
```

- 返回 `true` 表示本次 issue 结束(`sel->val` 为 `IOU_COMPLETE`、`IOU_RETRY` 或 `IOU_REQUEUE`,由 `io_issue_sqe()`/`io_poll_check_events()` 解释;`finish:` 标签处 `io_req_set_res()` + `io_req_msg_cleanup()`);`false` 表示调用者立刻 `goto retry_multishot`。
- bundle 分支先按实际用量 commit,再判断"是否立刻再 peek 一组":条件是本次确实填满了映射且 socket 里还有 `> 1` 字节;`IORING_RECV_RETRY` 让下一次 CQE 继承本次的 `SOCK_NONEMPTY|MORE|BUF_MORE`(其余位如 bid 由新一次决定)。
- multishot 分支:`mshot_finished` 由调用者按 `ret <= 0` 或总量上限决定;投完 CQE 后只有在"确定还有数据或不确定"时才原地重试,且受 `MSHOT_CAP`(本次已达 `mshot_len`)与 32 次上限约束;超限后在 poll 上下文用 `IOU_REQUEUE` 把自己排到 task_work 队尾。`sel->val = IOU_RETRY` 时 `io_poll_check_events()` 继续循环再调 `->issue()`,此时 `REQ_F_POLLED` 已置位,`POLL_FIRST` 不再短路。

### 4.8 `io_uring/net.c:1411(io_send_zc_prep)` —— 创建 notif 伪请求

```c
	notif = zc->notif = io_alloc_notif(ctx);
	if (!notif)
		return -ENOMEM;
	user_data = READ_ONCE(sqe->addr3);
	if (!user_data)
		user_data = req->cqe.user_data;
	notif->cqe.user_data = user_data;
	notif->cqe.res = 0;
	notif->cqe.flags = IORING_CQE_F_NOTIF;
	req->flags |= REQ_F_NEED_CLEANUP | REQ_F_POLL_NO_LAZY;
	zc->flags = READ_ONCE(sqe->ioprio);
	if (unlikely(zc->flags & ~IO_ZC_FLAGS_COMMON)) {
		if (zc->flags & ~IO_ZC_FLAGS_VALID)
			return -EINVAL;
		if (zc->flags & IORING_SEND_ZC_REPORT_USAGE) {
			struct io_notif_data *nd = io_notif_to_data(notif);
			nd->zc_report = true;
			nd->zc_used = false;
			nd->zc_copied = false;
		}
	}
	zc->msg_flags = READ_ONCE(sqe->msg_flags) | MSG_NOSIGNAL | MSG_ZEROCOPY;
	/* ... zc->len/buf_index;MSG_DONTWAIT → REQ_F_NOWAIT;compat 加 MSG_CMSG_COMPAT;iomsg = io_msg_alloc_async();
	   SEND_ZC → io_send_setup(),SENDMSG_ZC → io_sendmsg_setup()(复用 §4.1 的导入逻辑)... */
	if (!(zc->flags & IORING_RECVSEND_FIXED_BUF)) {
		iomsg->msg.sg_from_iter = io_sg_from_iter_iovec;
		return io_notif_account_mem(zc->notif, iomsg->msg.msg_iter.count);
	}
	iomsg->msg.sg_from_iter = io_sg_from_iter;
	return 0;
```

- 前面省略的检查(`io_uring/net.c:1422`、`:1425`):`sqe->__pad2[0]` 必须为 0;`REQ_F_CQE_SKIP`(`IOSQE_CQE_SKIP_SUCCESS`)不支持,因为两个 CQE 不能只跳过一个。
- notif 的 CQE 内容在 prep 时就定好:`user_data`(`sqe->addr3`,0 则复用 SQE 的)、`res = 0`、`flags = IORING_CQE_F_NOTIF`;之后 `io_notif_tw_complete()` 只会往 `res` 里或上 `IORING_NOTIF_USAGE_ZC_COPIED`。
- `REQ_F_NEED_CLEANUP` 让 `io_send_zc_cleanup()`(`io_uring/net.c:1394(io_send_zc_cleanup)`)在请求释放时 flush 尚未完成的 notif(失败/取消路径);`REQ_F_POLL_NO_LAZY` 见 §3.5。
- `FIXED_BUF` 时 `sg_from_iter = io_sg_from_iter`(直接引用注册页,`SKBFL_MANAGED_FRAG_REFS`),否则 `io_sg_from_iter_iovec`(pin 用户页)并对总长度做 `io_notif_account_mem()`(`io_uring/notif.h:43(io_notif_account_mem)`,向 `ctx->user->locked_vm` 记 `(len >> PAGE_SHIFT) + 2` 页,受 `RLIMIT_MEMLOCK` 限制,`io_uring/rsrc.c:84(__io_account_mem)`)。

### 4.9 `io_uring/notif.c:114(io_alloc_notif)` 与 `io_uring/notif.c:70(io_link_skb)` —— 伪请求的创建与挂到 skb

`io_alloc_notif()` 从 ring 的请求缓存 `io_alloc_req()` 取一个 `io_kiocb`(所以 `__must_hold(&ctx->uring_lock)`,prep 阶段满足),取一份 task 引用(`io_get_task_refs(1)`,因为完成时要经该任务的 task_work),设 `opcode = IORING_OP_NOP`、`file = NULL`、`nd->head = nd`、`nd->next = NULL`,`uarg.flags = IO_NOTIF_UBUF_FLAGS`、`uarg.ops = &io_ubuf_ops`、`refcnt = 1`。`IO_NOTIF_UBUF_FLAGS = SKBFL_ZEROCOPY_FRAG | SKBFL_DONT_ORPHAN`(`io_uring/notif.h:10(IO_NOTIF_UBUF_FLAGS)`):前者让 skb 带上 zerocopy 标志,后者表示 skb 变成 orphan(离开 socket)时**不**把 frags 复制出来(`skb_orphan_frags()`),页的生命周期完全由 `ubuf_info` 管控。

```c
static int io_link_skb(struct sk_buff *skb, struct ubuf_info *uarg)
{
	struct ubuf_info *prev_uarg = skb_zcopy(skb);
	/* ... */
	if (!prev_uarg) {
		net_zcopy_get(&nd->uarg);
		skb_zcopy_init(skb, &nd->uarg);
		return 0;
	}
	/* handle it separately as we can't link a notif to itself */
	if (unlikely(prev_uarg == &nd->uarg))
		return 0;
	/* 不能把两条链表接在一起(返回 -EEXIST 让协议栈换新 skb);不能混用 zc provider */
	if (unlikely(nd->head != nd || nd->next))
		return -EEXIST;
	if (unlikely(prev_uarg->ops != &io_ubuf_ops))
		return -EEXIST;
	/* ... 校验同 ctx/tctx;nd->head = prev_nd->head;nd->next = prev_nd->next;
	   prev_nd->next = nd;net_zcopy_get(&nd->head->uarg) ... */
	return 0;
}
```

- `link_skb` 是 `ubuf_info_ops` 的可选回调,`skb_zerocopy_iter_stream()`(`net/core/skbuff.c:1920(skb_zerocopy_iter_stream)`)在装数据前先调它:skb 上还没有 `uarg` 就挂上并加一个引用;已有同 provider 的 `uarg` 就把新 notif 链进去(head 的引用数 +1);`-EEXIST` 让协议栈换新 skb。

### 4.10 `io_uring/notif.c:43(io_tx_ubuf_complete)` 与 `io_uring/notif.c:15(io_notif_tw_complete)` —— 通知如何变成 CQE

```c
	if (nd->zc_report) {
		if (success && !nd->zc_used && skb)
			WRITE_ONCE(nd->zc_used, true);
		else if (!success && !nd->zc_copied)
			WRITE_ONCE(nd->zc_copied, true);
	}
	if (!refcount_dec_and_test(&uarg->refcnt))
		return;
	if (nd->head != nd) {
		io_tx_ubuf_complete(skb, &nd->head->uarg, success);
		return;
	}
	tw_flags = nd->next ? 0 : IOU_F_TWQ_LAZY_WAKE;
	notif->io_task_work.func = io_notif_tw_complete;
	__io_req_task_work_add(notif, tw_flags);
}
static void io_notif_tw_complete(struct io_tw_req tw_req, io_tw_token_t tw)
{
	struct io_kiocb *notif = tw_req.req;
	struct io_notif_data *nd = io_notif_to_data(notif);
	lockdep_assert_held(&notif->ctx->uring_lock);   /* 由 io_tw_lock() 保证 */
	do {
		notif = cmd_to_io_kiocb(nd);
		if (unlikely(nd->zc_report) && (nd->zc_copied || !nd->zc_used))
			notif->cqe.res |= IORING_NOTIF_USAGE_ZC_COPIED;
		/* ... __io_unaccount_mem(ctx->user, nd->account_pages) 归还预充的页 ... */
		nd = nd->next;
		io_req_task_complete((struct io_tw_req){notif}, tw);
	} while (nd);
}
```

- 调用者有三种:`skb_zcopy_clear()`(`include/linux/skbuff.h:1855(skb_zcopy_clear)`,skb 最后一个引用释放时,`success` 为真表示零拷贝发出)、`io_notif_flush()`(`io_uring/notif.h:35(io_notif_flush)`,`skb = NULL`)、以及链表中非 head 成员转发给 head。回调可能在任意中断/NAPI 上下文执行,所以只做 `refcount_dec_and_test`,真正的完成经 `__io_req_task_work_add()`(`io_uring/tw.h:40(__io_req_task_work_add)`)切回任务上下文。
- `zc_used` 只在 `skb` 非空且 `success` 时置位 —— flush 传 `NULL` 不会被误判成"零拷贝成功"。
- `io_notif_tw_complete()` 在 `uring_lock` 下运行(`io_tw_lock()`,15 篇),把链表上所有 notif 一起完成:`io_req_task_complete()` → `io_req_complete_defer()`(`io_uring/io_uring.c:1366(io_req_task_complete)`),用 `notif->cqe` 里预置的 `user_data/res/flags` 投 CQE 并把伪请求放回缓存。懒唤醒只给"只完成一个 notif"的情况(`nd->next == NULL`)。

### 4.11 `io_uring/net.c:1491(io_sg_from_iter)` 与 `io_uring/net.c:1569(io_sendmsg_zc)` —— 装页与 ZC 发送主体

```c
	struct skb_shared_info *shinfo = skb_shinfo(skb);
	int frag = shinfo->nr_frags;
	struct bvec_iter bi;
	/* ... */
	if (!frag)
		shinfo->flags |= SKBFL_MANAGED_FRAG_REFS;
	else if (unlikely(!skb_zcopy_managed(skb)))
		return zerocopy_fill_skb_from_iter(skb, from, length);
	bi.bi_size = min(from->count, length);
	bi.bi_offset = from->iov_offset;
	bi.bi_idx = 0;
	while (bi.bi_size && frag < MAX_SKB_FRAGS) {
		struct bio_vec v = mp_bvec_iter_bvec(from->bvec, bi);
		copied += v.bv_len;
		truesize += PAGE_ALIGN(v.bv_len + offset_in_page(v.bv_offset));
		__skb_fill_page_desc_noacc(shinfo, frag++, v.bv_page,
					   v.bv_offset, v.bv_len);   /* 不加页引用 */
		bvec_iter_advance_single(from->bvec, &bi, v.bv_len);
	}
	if (bi.bi_size)
		ret = -EMSGSIZE;
	/* ... 更新 shinfo->nr_frags、推进 from、skb->data_len/len/truesize ... */
	return ret;
```

- 注册缓冲区路径(`io_sg_from_iter`):注册时页已被 pin(07 篇),这里只是把 bvec 逐段填进 `frags[]`,`__skb_fill_page_desc_noacc` 不加页引用;`SKBFL_MANAGED_FRAG_REFS` 告诉 `skb_frag_unref()` 跳过 `put_page`(`include/linux/skbuff.h:1804(skb_zcopy_managed)`),页由注册缓冲区与 `ubuf_info` 共同保活。若 skb 上已有非 managed 的 frags(TCP 把复制数据和零拷贝数据混在一个 skb),退化为 `zerocopy_fill_skb_from_iter()`。`-EMSGSIZE` 表示 `MAX_SKB_FRAGS` 用完,协议栈会截断本次复制量。
- 普通缓冲区路径 `io_sg_from_iter_iovec()`(`io_uring/net.c:1484(io_sg_from_iter_iovec)`):先 `skb_zcopy_downgrade_managed()`(若之前的 frags 是 managed 的,给它们逐个加引用并清标志,保证同一个 skb 内 frags 的引用模型一致),再调通用 `zerocopy_fill_skb_from_iter()`(`net/core/datagram.c:635(zerocopy_fill_skb_from_iter)`):`iov_iter_get_pages2()` pin 用户页放进 frags,skb 释放时 `put_page`。两条路都由 `__zerocopy_sg_from_iter()` 在 `msg_ubuf && sg_from_iter` 时优先调用,TCP 的 `truesize` 记账在那里统一处理。

```c
	if (!test_bit(SOCK_SUPPORT_ZC, &sock->flags))
		return -EOPNOTSUPP;
	if (!(req->flags & REQ_F_POLLED) &&
	    (sr->flags & IORING_RECVSEND_POLL_FIRST))
		return -EAGAIN;
	if (req->flags & REQ_F_IMPORT_BUFFER) {
		ret = io_send_zc_import(req, kmsg, issue_flags);
		if (unlikely(ret))
			return ret;
	}
	msg_flags = sr->msg_flags;
	if (issue_flags & IO_URING_F_NONBLOCK)
		msg_flags |= MSG_DONTWAIT;
	kmsg->msg.msg_ubuf = &io_notif_to_data(sr->notif)->uarg;
	if (req->opcode == IORING_OP_SEND_ZC) {
		msg_flags &= ~MSG_INTERNAL_SENDMSG_FLAGS;
		kmsg->msg.msg_flags = msg_flags;
		ret = sock_sendmsg(sock, &kmsg->msg);
	} else {
		kmsg->msg.msg_control_user = sr->msg_control;
		ret = __sys_sendmsg_sock(sock, &kmsg->msg, msg_flags);
	}
	/* ... ret < min_ret:同 io_sendmsg(),短写重试只累加 done_io 后 return -EAGAIN ... */
	if (!(issue_flags & IO_URING_F_UNLOCKED)) {
		io_notif_flush(sr->notif);
		sr->notif = NULL;
		io_req_msg_cleanup(req, 0);
	}
	io_req_set_res(req, ret, IORING_CQE_F_MORE);
	return IOU_COMPLETE;
```

- `SOCK_SUPPORT_ZC` 由协议设置(TCP `net/ipv4/tcp.c:476(SOCK_SUPPORT_ZC)`、UDP `net/ipv4/udp.c:1838(SOCK_SUPPORT_ZC)`,accept 时继承 `net/ipv4/af_inet.c:776(SOCK_SUPPORT_ZC)`),其他协议直接 `-EOPNOTSUPP`。`io_send_zc_import()`(`io_uring/net.c:1539(io_send_zc_import)`)是 `FIXED_BUF` 的延迟导入:以 notif 为"请求"调 `io_import_reg_buf(notif, ...)`/`io_import_reg_vec(..., notif, ...)`,把 `io_rsrc_node` 的引用挂在 notif 上,与数据同生命周期。
- 与 `io_send()` 的区别:短写重试不移动 `buf/len`(`done_io` 记账),不支持 provided buffer,第一个 CQE 恒带 `IORING_CQE_F_MORE`,即便发送失败(`io_sendrecv_fail()`(`io_uring/net.c:1640(io_sendrecv_fail)`)也会补上,保证应用总能等到 notif CQE;`done_io > 0` 时失败 CQE 的 `res` 换成已完成字节数)。

### 4.12 `io_uring/net.c:1689(io_accept)` 与 `io_uring/net.c:1873(io_connect)` —— 连接管理

```c
retry:
	if (!fixed)                                /* 先预留 fd,失败直接返回 */
		fd = __get_unused_fd_flags(accept->flags, accept->nofile);
	arg.is_empty = -1;
	file = do_accept(req->file, &arg, accept->addr, accept->addr_len,
			 accept->flags);
	if (IS_ERR(file)) {
		if (!fixed)
			put_unused_fd(fd);         /* 失败则归还预留的 fd */
		ret = PTR_ERR(file);
		if (ret == -EAGAIN && force_nonblock &&
		    !(accept->iou_flags & IORING_ACCEPT_DONTWAIT))
			return IOU_RETRY;
		/* ... -ERESTARTSYS → -EINTR ... */
	} else if (!fixed) {
		fd_install(fd, file);
		ret = fd;
	} else {
		ret = io_fixed_fd_install(req, issue_flags, file, accept->file_slot);
	}
	if (!arg.is_empty)                        /* cflags 初值为 0 */
		cflags |= IORING_CQE_F_SOCK_NONEMPTY;
	if (ret >= 0 && (req->flags & REQ_F_APOLL_MULTISHOT) &&
	    io_req_post_cqe(req, ret, cflags | IORING_CQE_F_MORE)) {
		if (cflags & IORING_CQE_F_SOCK_NONEMPTY || arg.is_empty == -1)
			goto retry;
		return IOU_RETRY;
	}
```

- `arg.flags = force_nonblock ? O_NONBLOCK : 0`,`do_accept()`(`net/socket.c:2022(do_accept)`)再或上 `sock->file->f_flags`:非阻塞尝试;`arg.is_empty` 由 `inet_csk_accept()` 设为 `reqsk_queue_empty()`(协议不支持则保持 `-1` 未知)。先预留 fd 再 accept,避免 accept 成功后因 fd 耗尽而丢失连接;失败则 `put_unused_fd()`。
- multishot:每接受一个连接投一个 CQE(`res` 为 fd 或 fixed 槽位号,`F_MORE`),队列确认非空或未知则 `goto retry` 原地继续,否则 `IOU_RETRY` 挂 poll 等下一次 `EPOLLIN`;multishot 下 `-EAGAIN` 的最终 CQE(`res = -EAGAIN`)是正常的结束方式。

```c
	if (connect->in_progress) {
		struct poll_table_struct pt = { ._key = EPOLLERR };
		if (vfs_poll(req->file, &pt) & EPOLLERR)
			goto get_sock_err;
	}
	file_flags = force_nonblock ? O_NONBLOCK : 0;
	ret = __sys_connect_file(req->file, addr, connect->addr_len, file_flags);
	if ((ret == -EAGAIN || ret == -EINPROGRESS || ret == -ECONNABORTED)
	    && force_nonblock) {
		if (ret == -EINPROGRESS) {
			connect->in_progress = true;
		} else if (ret == -ECONNABORTED) {
			if (connect->seen_econnaborted)
				goto out;
			connect->seen_econnaborted = true;
		} else if (req->file->f_flags & O_NONBLOCK) {
			/* ... O_NONBLOCK socket:按 connect(2) 语义以 -EAGAIN 完成 ... */
			goto out;
		}
		return -EAGAIN;
	}
	if (connect->in_progress) {
		if (ret == -EBADFD || ret == -EISCONN) {
get_sock_err:
			ret = sock_error(sock_from_file(req->file)->sk);
		}
	}
	/* ... -ERESTARTSYS → -EINTR;io_req_set_res(req, ret, 0);return IOU_COMPLETE ... */
```

- 第一次非阻塞 `connect()` 通常返回 `-EINPROGRESS`,记 `in_progress`,返回 `-EAGAIN` 挂 `pollout`;poll 就绪后 task_work 再调 `->issue()`,先 `vfs_poll(EPOLLERR)` 看是否失败,失败则 `sock_error()` 取 `SO_ERROR` 作为结果(0 表示成功);再次 `__sys_connect_file()`(`net/socket.c:2157(__sys_connect_file)`)对已连接的 socket 会返回 `-EISCONN`/`-EBADFD`,同样取 `sock_error()`(`include/net/sock.h:2570(sock_error)`)。
- `-ECONNABORTED` 容忍一次(注释解释:协议栈在某些路径会短暂返回它);socket 自身带 `O_NONBLOCK` 时的 `-EAGAIN`(如 AF_UNIX 监听队列满)不再重试,因为 poll 不会等到"重试能成功"的时刻,直接按 `connect(2)` 语义以 `-EAGAIN` 完成。`__sys_connect_file()` 总是或上 `sock->file->f_flags`,所以 `force_nonblock` 只对非 `O_NONBLOCK` socket 有意义。

### 4.13 `io_uring/cmd_net.c:180(io_uring_cmd_sock)` 与 `io_uring/cmd_net.c:106(io_uring_cmd_timestamp)` —— socket 命令分发与 TX 时间戳

```c
int io_uring_cmd_sock(struct io_uring_cmd *cmd, unsigned int issue_flags)
{
	struct socket *sock = cmd->file->private_data;

	switch (cmd->cmd_op) {
	case SOCKET_URING_OP_SIOCINQ:
		return io_uring_cmd_get_sock_ioctl(sock, SIOCINQ);
	case SOCKET_URING_OP_SIOCOUTQ:
		return io_uring_cmd_get_sock_ioctl(sock, SIOCOUTQ);
	/* ... GETSOCKOPT → io_uring_cmd_getsockopt();SETSOCKOPT → io_uring_cmd_setsockopt() ... */
	case SOCKET_URING_OP_TX_TIMESTAMP:
		return io_uring_cmd_timestamp(sock, cmd, issue_flags);
	case SOCKET_URING_OP_GETSOCKNAME:
		return io_uring_cmd_getsockname(sock, cmd, issue_flags);
	default:
		return -EOPNOTSUPP;
	}
}
```

- `io_uring_cmd_timestamp()`(`io_uring/cmd_net.c:106(io_uring_cmd_timestamp)`):先要求 `IO_URING_F_CQE32`(由 `io_uring_cmd()` 按 `IORING_SETUP_CQE32|CQE_MIXED` 设置,big CQE 才能放 `io_timespec`),首次经 `io_cmd_poll_multishot()`(`io_uring/uring_cmd.c:332(io_cmd_poll_multishot)`)置 `REQ_F_APOLL_MULTISHOT` 并 `io_arm_apoll(EPOLLERR)`(不带 `EPOLLONESHOT`),返回 `-EIOCBQUEUED`;之后每次由 poll task_work 调入。错误队列空则 `-EAGAIN` 重新挂 poll;否则在 `q->lock` 下摘下 `skb_has_tx_timestamp()`(`net/socket.c:935(skb_has_tx_timestamp)`)为真且 `skb->len == 0` 的 skb 到局部链表,逐个 `io_process_timestamp_skb()`(`io_uring/cmd_net.c:72(io_process_timestamp_skb)`)后 `consume_skb()`;CQ 满时剩余 skb 放回队列并以 `-ENOBUFS` 结束 multishot(aux CQE 不会溢出、边沿触发的 poll 也不会再唤醒)。
- `io_process_timestamp_skb()`:`skb_get_tx_timestamp()`(`net/socket.c:952(skb_get_tx_timestamp)`)取软件或硬件时间戳,`res = tskey`(`ee_data`),`flags = F_MORE | tstype << IORING_TIMESTAMP_TYPE_SHIFT | (硬件则 TSTAMP_HW)`,`cqe[1]` 为 `io_timespec`,经 `io_uring_cmd_post_mshot_cqe32()`(`io_uring/uring_cmd.c:348(io_uring_cmd_post_mshot_cqe32)`)投 32 字节 CQE。
- `io_uring_cmd_getsockopt()`(`io_uring/cmd_net.c:25(io_uring_cmd_getsockopt)`)只接受 `level == SOL_SOCKET`(`sqe->level`/`optname` 复用 `addr` 字段),返回 `optlen`;`io_uring_cmd_getsockname()`(`io_uring/cmd_net.c:160(io_uring_cmd_getsockname)`)要求 `ioprio/__pad1/len/rw_flags` 全 0,`optlen > 1` 为 `-EINVAL`;`SIOCINQ`/`SIOCOUTQ` 经 `io_uring_cmd_get_sock_ioctl()`(`io_uring/cmd_net.c:10(io_uring_cmd_get_sock_ioctl)`)调 `sk_prot->ioctl()`。

## 5. 配置与开关

| 项 | 位置 | 作用 |
| --- | --- | --- |
| `CONFIG_IO_URING` | `init/Kconfig:1965`(`default y`,`select IO_WQ`) | 整个 io_uring |
| `CONFIG_NET` | `io_uring/Makefile:24`:`obj-$(CONFIG_NET) += net.o cmd_net.o`;`io_uring/net.h:9`、`:26`、`:65` | 无网络时 `net.c`/`cmd_net.c` 不编译,`struct io_async_msghdr` 退化成空的 `struct_group(clear)`,opdef 中所有网络 op 的 `.prep = io_eopnotsupp_prep`;`io_socket_bpf_populate()`/`io_connect_bpf_populate()` 为空实现 |
| `CONFIG_COMPAT` | `io_is_compat()`(`io_uring/io_uring.h:267(io_is_compat)`);`io_msg_copy_hdr()` 的 compat 分支;`sr->msg_flags \|= MSG_CMSG_COMPAT` | 32 位进程的 `compat_msghdr`/compat iovec 布局不同,由 `__get_compat_msghdr()` 与 `__import_iovec(..., compat)` 处理;`MSG_CMSG_COMPAT` 让 `____sys_sendmsg()` 做 cmsg 布局转换 |
| `CONFIG_KASAN` | `io_alloc_cache_vec_kasan()`(`io_uring/rsrc.h:150(io_alloc_cache_vec_kasan)`) | 回收 `io_async_msghdr` 时不缓存 iovec 数组 |
| `CONFIG_IO_URING_ZCRX` / `CONFIG_NET_RX_BUSY_POLL` | `io_uring/Makefile:19`、`:23` | `zcrx.o`(`io_recvzc()` 调用的 `io_zcrx_recv()` 在其中,12 篇)/ `napi.o`(`io_napi_add()` 忙轮询,06 篇) |
| `CONFIG_TRACEPOINTS` | `include/trace/events/io_uring.h` | 下表 |

运行期开关:ring 级 `IORING_SETUP_CQE32`/`IORING_SETUP_CQE_MIXED`(`include/uapi/linux/io_uring.h:198(IORING_SETUP_CQE32)`,`TX_TIMESTAMP` 必需)、`IORING_SETUP_DEFER_TASKRUN`/`COOP_TASKRUN`(影响 task_work 投递与 `IOU_F_TWQ_LAZY_WAKE`,15 篇)、`IORING_SETUP_SINGLE_ISSUER`;SQE 级 `IOSQE_BUFFER_SELECT`(`RECV`/`RECVMSG`/`SEND`、multishot `URING_CMD`)、`IOSQE_FIXED_FILE`、`IOSQE_ASYNC`、`sqe->ioprio`(§2.6 标志)、`sqe->msg_flags`(`MSG_WAITALL`/`MSG_OOB`/`MSG_TRUNC`/`MSG_ERRQUEUE`/`MSG_DONTWAIT`/`MSG_NOSIGNAL`;`MSG_ZEROCOPY` 由 ZC op 自己加)、`sqe->accept_flags`、`sqe->file_index`、`sqe->addr3`(ZC notif 的 user_data;`GETSOCKNAME` 的长度指针)、`sqe->optlen`、`sqe->zcrx_ifq_idx`。socket 级:`O_NONBLOCK`(`io_recvmsg_multishot()`/`do_accept()`/`__sys_connect_file()` 直接读 `f_flags`)、`SOCK_NONBLOCK`、`SOCK_SUPPORT_ZC`、`sk_tsflags`(时间戳);`SO_ZEROCOPY` 对 io_uring 无关紧要(`msg_ubuf` 已由 notif 提供)。

tracepoint:`io_uring/net.c`、`notif.c`、`cmd_net.c` 自身没有埋点,相关事件来自通用路径与协议栈:

| tracepoint | 定义 / 调用点 | 用途 |
| --- | --- | --- |
| `io_uring_complete` | `include/trace/events/io_uring.h:321(io_uring_complete)`;`io_fill_cqe_aux()`(`io_uring/io_uring.c:860`)、`io_fill_cqe_req()`(`io_uring/io_uring.h:320(io_fill_cqe_req)`) | 每个 CQE 的 `user_data/res/cflags`,multishot 的多次 CQE、notif CQE(`opcode = NOP`)都在此可见 |
| `io_uring_poll_arm` | `include/trace/events/io_uring.h:408(io_uring_poll_arm)`;`io_arm_apoll()` | send/recv/accept/connect 挂 armed poll 时的 `mask/events` |
| `io_uring_queue_async_work` | `include/trace/events/io_uring.h:140(io_uring_queue_async_work)`;`io_queue_iowq()`(`io_uring/io_uring.c:437(io_queue_iowq)`) | 请求被交给 io-wq(`SHUTDOWN`/`BIND` 的 `FORCE_ASYNC`,不可 poll 的 socket) |
| `io_uring_req_failed` / `io_uring_cqe_overflow` | `include/trace/events/io_uring.h:490(io_uring_req_failed)`、`include/trace/events/io_uring.h:565(io_uring_cqe_overflow)` | 前者:prep 阶段失败(非法标志组合等);后者:注意 multishot 的 aux CQE **不**走溢出队列,`io_req_post_cqe()` 返回 false 直接结束 multishot |
| `sock_send_length` / `sock_recv_length` | `include/trace/events/sock.h`;`net/socket.c:806`、`:1156` | 每次 `sock_sendmsg()`/`sock_recvmsg()` 的返回值与 `flags`,可对照 io_uring 侧的 `res` |

## 6. 与其他模块的交互

- **上游**:SQE 由 `io_init_req()`(`io_uring/io_uring.c:1805(io_init_req)`)读入并做 `buffer_select` 合法性检查(`io_uring/io_uring.c:1864`),`io_queue_sqe()`(`io_uring/io_uring.c:1742(io_queue_sqe)`)以 `IO_URING_F_NONBLOCK|COMPLETE_DEFER` 调 `->issue()`;`-EAGAIN` 由 `io_queue_async()` 在 armed poll 与 io-wq 间分流;multishot 请求(`REQ_F_MULTISHOT|REQ_F_APOLL_MULTISHOT`)在 io-wq 里若文件可 poll 且非 `O_NONBLOCK`/`FMODE_NOWAIT` 则改挂 poll(`io_uring/io_uring.c:1609`)。操作码表见 [04-io-uring-opdef.md](./04-io-uring-opdef.md);请求生命周期见 [03-io-uring-request.md](./03-io-uring-request.md)。
- **armed poll / task_work**:`io_arm_poll_handler()`、`io_poll_task_func()`、`IOU_REQUEUE` 的处理见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md);`__io_req_task_work_add()`、`IOU_F_TWQ_LAZY_WAKE`、`io_req_complete_defer()` 见 [15-io-uring-task-work.md](./15-io-uring-task-work.md);NAPI 忙轮询 `io_napi_add()` 见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md)。
- **缓冲区管理**:`io_buffer_select()`/`io_buffers_select()`/`io_buffers_peek()`、`io_put_kbuf[s]()`、`io_kbuf_recycle()`、`io_kbuf_commit()`、`IOBL_INC` 与 `IORING_CQE_F_BUF_MORE` 见 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md);注册缓冲区 `io_import_reg_buf()`/`io_import_reg_vec()`/`io_prep_reg_iovec()` 与 pin 页见 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md)、[../memory/48-mm-gup.md](../memory/48-mm-gup.md);`iov_iter`/`import_ubuf()`/`__import_iovec()` 见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **BSD socket 层与协议栈**:`sock_sendmsg()`/`sock_recvmsg()` → `proto_ops->sendmsg/recvmsg`,`____sys_sendmsg()`/`____sys_recvmsg()` 的 cmsg 处理,`do_accept()` → `proto->accept`,`connect_socket()` → `proto_ops->connect`,`__sys_bind_socket()`/`__sys_listen_socket()`/`__sys_shutdown_sock()`,`do_sock_getsockopt()`/`do_sock_setsockopt()`(`net/socket.c:2466(do_sock_getsockopt)`、`:2364`),见 [../net/04-net-socket.md](../net/04-net-socket.md);`socket_file_ops` 与 sockfs 的 `file->private_data` 同在该篇。TCP 的 `tcp_sendmsg_locked()`(`net/ipv4/tcp.c:1119(tcp_sendmsg_locked)`)如何消费 `msg_ubuf`/`MSG_ZEROCOPY`、`skb_zerocopy_iter_stream()` 见 [../net/09-net-tcp.md](../net/09-net-tcp.md);UDP 的 `ip_generic_getfrag`/`__ip_append_data()`(`net/ipv4/ip_output.c:957(__ip_append_data)`)路径见 [../net/11-net-udp.md](../net/11-net-udp.md)、[../net/06-net-ip.md](../net/06-net-ip.md)。
- **skb 与 zerocopy 基础设施**:`struct ubuf_info`、`skb_zcopy_init()`/`net_zcopy_get()`/`skb_zcopy_clear()`、`SKBFL_*` 标志、`skb_release_data()` 中的通知触发、`skb_orphan_frags()` 与 `SKBFL_DONT_ORPHAN` 见 [../net/01-net-skbuff.md](../net/01-net-skbuff.md);发送侧 `__dev_queue_xmit()`/GSO 对 zerocopy frags(`SKBFL_SHARED_FRAG` 影响校验和计算)见 [../net/03-net-tx-rx.md](../net/03-net-tx-rx.md)。
- **文件表**:`io_fixed_fd_install()` 把 `ACCEPT`/`SOCKET` 的新文件装进 fixed file 表,见 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md);`IORING_OP_RECV_ZC` 的 ifq 注册 `IORING_REGISTER_ZCRX_IFQ`(`io_uring/register.c:995`)归 [12-io-uring-zcrx.md](./12-io-uring-zcrx.md)。
- **uring_cmd 通用路径与 BPF filter**:`io_uring_cmd_prep()`/`io_uring_cmd()`/`io_cmd_poll_multishot()`/`io_uring_cmd_post_mshot_cqe32()` 见 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md);CQE32/`IORING_SETUP_CQE_MIXED` 的 big CQE 布局见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md);`SOCKET`/`CONNECT` 的 `.filter_pdu_size`/`.filter_populate`(`io_socket_bpf_populate()`、`io_connect_bpf_populate()`)供 `BPF_PROG_TYPE_IO_URING_FILTER` 程序读取 domain/type/protocol/地址,见 [16-io-uring-bpf.md](./16-io-uring-bpf.md)。
- **与传统 AIO 对比**:[../fs/04-fs-aio.md](../fs/04-fs-aio.md) 的 Linux AIO 面向块设备与文件(推测:对 socket 不支持),网络异步 IO 在 io_uring 之前只能靠 `epoll` + 非阻塞 fd;io_uring 的收发正是把"非阻塞尝试 + poll 重试"这套模式搬进内核。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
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
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知(本篇) |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll/epoll/timeout/eventfd/clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel/waitid/futex/msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- `Documentation/networking/msg_zerocopy.rst`:`MSG_ZEROCOPY` 的语义、"通知可能迟到/合并"、`IORING_OP_SEND_ZC` 与 `IORING_CQE_F_NOTIF` 的用户态约定;`Documentation/networking/iou-zcrx.rst`:零拷贝接收(12 篇);`Documentation/networking/timestamping.rst`:`SOF_TIMESTAMPING_TX_*`、错误队列上的时间戳 skb(`SO_EE_ORIGIN_TIMESTAMPING`),即 `SOCKET_URING_OP_TX_TIMESTAMP` 的数据来源;`Documentation/networking/napi.rst`:忙轮询(06 篇)。
- `include/uapi/linux/io_uring.h`:`sqe` 字段的 union 语义(`addr2`/`addr3`/`optlen`/`accept_flags`/`zcrx_ifq_idx`)、`IORING_RECVSEND_*` 注释(`include/uapi/linux/io_uring.h:403`–`:451`)、`IORING_CQE_F_*` 注释、`enum io_uring_socket_op` 与 `IORING_TIMESTAMP_*`。
- `include/linux/socket.h` 中 `struct msghdr` 的注释(`msg_control_user`/`msg_control_is_user`/`msg_ubuf`/`sg_from_iter` 的约定);`include/linux/skbuff.h` 中 `struct ubuf_info`/`ubuf_info_ops` 与 `SKBFL_*` 的注释。
- `net/socket.c` 中 `____sys_sendmsg()`/`____sys_recvmsg()`、`do_accept()`、`__sys_connect_file()` 的注释;`net/ipv4/tcp.c` 中 `tcp_sendmsg_locked()` 关于 `msg_ubuf` "由调用者 pin 住,不额外加引用"的注释。
- 外部手册页:`io_uring_enter(2)`、`io_uring_setup(2)`、`io_uring_register(2)`(liburing 项目);对照时以本树源码为准。
- 对比阅读:[../net/04-net-socket.md](../net/04-net-socket.md)(socket 层)、[../net/09-net-tcp.md](../net/09-net-tcp.md)(TCP 发送与 `MSG_ZEROCOPY`)、[../net/01-net-skbuff.md](../net/01-net-skbuff.md)(`ubuf_info`/skb 释放)、[../net/11-net-udp.md](../net/11-net-udp.md)(UDP zerocopy 路径)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)(传统 AIO)、[../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)(`iov_iter`)、[../memory/48-mm-gup.md](../memory/48-mm-gup.md)(pin 页)。
