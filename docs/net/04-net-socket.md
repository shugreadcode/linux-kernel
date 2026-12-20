# 04 socket 层与 BSD 系统调用

> **对应源码**:`net/socket.c`、`net/core/sock.c`、`net/core/datagram.c`、`net/compat.c`、`net/ipv4/af_inet.c`、`net/ipv4/protocol.c`、`include/linux/net.h`、`include/net/sock.h`、`include/net/protocol.h`、`include/net/inet_sock.h`
> **内核版本**:v7.3.9

## 1. 概述

BSD socket API(`socket/bind/connect/listen/accept/sendmsg/recvmsg/shutdown/setsockopt/…`)是用户态访问内核网络协议栈的**唯一**入口。socket 层(`net/socket.c` + `net/core/sock.c`)不实现任何具体协议,它解决三个通用问题:

1. **把 socket 变成文件**:每个 `struct socket` 内嵌在一个 sockfs inode 里,再绑定到 `struct file`,于是 `read/write/poll/close/ioctl` 这些 VFS 接口对 socket 同样有效;
2. **协议无关与协议相关分两层解耦**:协议族(AF_INET/AF_UNIX/AF_NETLINK…)通过 `net_families[]` 注册,族内的具体协议(TCP/UDP/RAW…)通过 `struct proto_ops` 与 `struct proto` 两张操作表接入,系统调用的通用路径只认这两张表;
3. **提供所有协议共享的 `struct sock` 基础设施**:分配/释放、引用计数、socket 锁与 backlog、等待队列与唤醒、接收队列与内存记账、`SOL_SOCKET` 级套接字选项。

入口有两类:**系统调用**(`__sys_socket` 等,由 `SYSCALL_DEFINE` 直接导出)与**内核内部调用**(`sock_create_kern`、`kernel_sendmsg` 等,供 netlink、NFS、l2tp 等内核 socket 使用),两者最终汇合到同一组函数。

```mermaid
flowchart TD
    U["用户态<br/>socket / bind / sendmsg / poll / close"]
    V["VFS<br/>fd → struct file → socket_file_ops"]
    S["net/socket.c<br/>__sys_* · __sock_create · sock_from_file · 通用 msghdr 拷贝"]
    O["struct proto_ops<br/>inet_stream_ops / inet_dgram_ops / inet_sockraw_ops"]
    I["net/ipv4/af_inet.c<br/>inet_create · inet_bind · inet_accept · inet_sendmsg …"]
    P["struct proto<br/>tcp_prot / udp_prot / raw_prot / ping_prot"]
    T["协议实现<br/>tcp_sendmsg · udp_sendmsg · inet_csk_accept …"]
    K["net/core/sock.c<br/>struct sock 生命周期 · 锁/backlog · 接收队列 · SOL_SOCKET"]
    U --> V --> S --> O --> I --> P --> T
    S --> K
    I --> K
    T --> K
```

```text
 用户态            fd → file → socket(BSD 层)  →  sock(网络层)   → inet_sock → tcp_sock
 ────────          ────────────────────────────    ───────────────────────────────────────
 file.private_data ──────► struct socket ──sk───► struct sock ──► struct inet_sock ─► tcp_sock
 socket.file      ◄───────▲                 ◄──sk_socket───┘
 SOCK_INODE(sock) ─ sockfs inode ─► struct socket_alloc { struct socket; struct inode; }
 sk->sk_wq ─────► &socket->wq   (sk_sleep(sk) == &socket->wq.wait)
```

**关于旧资料与 v7.3.9 的命名差异**(本文均已 `rg` 核实):头文件 include/net/sock_common.h **不存在**(`struct sock_common` 在 `include/net/sock.h:156`);`sock_init()` 不在 `start_kernel()` 中直接调用(`init/main.c` 里没有它),而是 `core_initcall`;`sock_getsockopt()` 已改名为 `sk_getsockopt()`,`kernel_setsockopt()`/`kernel_getsockopt()` 已被删除;`inet_poll()`、`__sys_getpeername()`、`__sys_send()`/`__sys_recv()`、`sk_has_sleeper()`、`sk_has_backlog()`、`sk_backlog_tail`、`sk_rx_skb_cache` 均不存在,后文在对应位置给出实际实现。

## 2. 关键数据结构

### 2.1 `struct socket` 与 `struct socket_wq`(BSD 层对象)

`include/linux/net.h:160`

```c
struct socket {
	socket_state		state;      /* SS_UNCONNECTED / SS_CONNECTING / SS_CONNECTED / SS_DISCONNECTING */
	short			type;       /* SOCK_STREAM / SOCK_DGRAM / SOCK_RAW … */
	unsigned long		flags;      /* enum socket_flags */
	struct file		*file;      /* 绑定到的 VFS 文件,可为 NULL(内核 socket 未装 fd) */
	struct sock		*sk;        /* 协议无关的网络层对象 */
	const struct proto_ops	*ops;       /* Might change with MPTCP. */
	struct socket_wq	wq;         /* 内嵌,不是指针 */
};
```

| 字段 | 含义与注意点 |
| ---- | ------------ |
| `state` | BSD 层连接状态,取值 `include/uapi/linux/net.h:49` 的 `SS_FREE`/`SS_UNCONNECTED`/`SS_CONNECTING`/`SS_CONNECTED`/`SS_DISCONNECTING`;由 `__sock_create`/`inet_create` 置 `SS_UNCONNECTED`,`__inet_stream_connect` 置 `SS_CONNECTING`/`SS_CONNECTED`,`__inet_accept` 置 `SS_CONNECTED`。它独立于 `sk->sk_state`(TCP 状态机) |
| `type` | `enum sock_type`(`include/linux/net.h:108`),`SOCK_MAX = SOCK_PACKET + 1`,`SOCK_TYPE_MASK 0xf`;高位的 `SOCK_CLOEXEC`/`SOCK_NONBLOCK` 在 `__sys_socket_create()` 里被剥离后才存入 |
| `flags` | `enum socket_flags`(`include/linux/net.h:83`)。v7.3.9 中真正放在 `sock->flags` 的是 `SOCK_NOSPACE`、`SOCK_SUPPORT_ZC`(accept 时从监听 socket 复制)、`SOCK_CUSTOM_SOCKOPT`(unix/vsock/UDP 标记"SOL_SOCKET 也交给协议层处理",`do_sock_setsockopt()` 据此分流);`SOCKWQ_ASYNC_NOSPACE`/`SOCKWQ_ASYNC_WAITDATA` 虽在同一个枚举里,却存放在 `wq->flags`,只能通过 `sk_set_bit()`/`sk_clear_bit()` 修改 |
| `file` / `sk` / `ops` | 三个互指指针:file 由 `sock_alloc_file()` 设置;`sk` 由 `sock_init_data()` 设置、`inet_release()`/`__sock_release()` 清空;`ops` 在 `inet_create()` 中**先于** `sk_alloc()` 赋值,所以 `__sock_create()` 可以随后 `try_module_get(sock->ops->owner)` |
| `wq` | `struct socket_wq`(`include/linux/net.h:142`):`wait`(必须是第 0 个字段,`sk_sleep()` 有 `BUILD_BUG_ON`)、`fasync_list`、`flags`、`rcu`。软中断上下文通过 `rcu_dereference(sk->sk_wq)` 拿到它并唤醒 |

**没有 `fs` 字段**,也没有 `sock_inode_info`;socket 与 inode 的绑定靠 `struct socket_alloc`(`include/net/sock.h:1533`,`struct socket` + `struct inode vfs_inode`)和 `SOCKET_I()`/`SOCK_INODE()`(`include/net/sock.h:1539`/`:1544`,`container_of` 双向换算)。sockfs 实际分配的是再包一层的 `struct sockfs_inode`(`net/socket.c:315`,多了 xattr 链表与限额)。

### 2.2 `struct sock_common`:`sock` 与 `inet_timewait_sock` 的公共头

`include/net/sock.h:156`。设计目标是让 `struct sock` 与 `struct inet_timewait_sock` 共享前缀,这样 TCP 的 ehash 可以用同一套 `sk_nulls_for_each_rcu()` 遍历 full socket 与 TIME_WAIT socket,并以 `skc_state`(`TCP_TIME_WAIT`)区分。它**只包含查找与标识字段**——旧资料里常被误归入 `sock_common` 的 `skc_receive_queue`/`skc_write_queue`/`skc_error_queue`/`skc_shutdown`/`skc_callback`/`skc_wq`/`skc_rmem_alloc`/`skc_wmem_alloc`/`skc_sndbuf`/`skc_rcvbuf`/`skc_lock` 在 v7.3.9 中**都不存在**,对应的 `sk_*` 成员属于 `struct sock` 本体(见 §2.3)。

| 字段 | 含义 |
| ---- | ---- |
| `skc_daddr` / `skc_rcv_saddr` / `skc_addrpair` | 对端与本端 IPv4 地址,并成一个 8 字节对齐的 `__addrpair`,TCP/UDP 查找时一次比较 8 字节 |
| `skc_hash` / `skc_u16hashes[2]` | 协议 hash 表的桶号;UDP 把它拆成两个 u16 用 |
| `skc_dport` / `skc_num` / `skc_portpair` | 对端端口与本端端口(主机序),同样并成 `__portpair` |
| `skc_family` / `skc_state` | 地址族;`volatile unsigned char` 的 TCP 状态(`include/net/tcp_states.h`) |
| `skc_reuse`(4 位) / `skc_reuseport` / `skc_ipv6only` / `skc_net_refcnt` / `skc_bypass_prot_mem` | `SO_REUSEADDR`(`SK_CAN_REUSE`/`SK_NO_REUSE`)、`SO_REUSEPORT`、是否持有 `struct net` 引用(kernel socket 为 0)、是否跳过协议级内存记账(`net.core.bypass_prot_mem`) |
| `skc_bound_dev_if` | `SO_BINDTODEVICE`/`SO_BINDTOIFINDEX` 设置的 ifindex |
| `skc_bind_node` / `skc_portaddr_node` | bind hash / UDP portaddr hash 的链表节点(union) |
| `skc_prot` / `skc_net` | 所属 `struct proto` 与 `struct net`(`possible_net_t`,无 `CONFIG_NET_NS` 时为空) |
| `skc_cookie` | `sock_gen_cookie()`(`include/linux/sock_diag.h:36`)惰性生成的 64 位 cookie,供 sock_diag/BPF/tracepoint 使用 |
| `skc_flags` | `enum sock_flags`(`include/net/sock.h:991`)位图,与 `skc_listener`(request_sock)/`skc_tw_dr`(timewait)union |
| `skc_node` / `skc_nulls_node` | 主 hash 链表节点(普通 hlist / nulls hlist);`skc_dontcopy_begin/end` 之间的字段在 `sock_copy()`(克隆)时**不复制**,`skc_refcnt` 被固定在 64 位架构偏移 128 字节处 |

### 2.3 `struct sock`:网络层 socket 对象

`include/net/sock.h:365`。第一个成员必须是 `__sk_common`(源码注释:"don't add nothing before this first member"),其后用 `#define sk_xxx __sk_common.skc_xxx` 把公共字段"拉平"成 `sk_family`、`sk_state`、`sk_prot`、`sk_net`、`sk_refcnt`、`sk_flags` 等。v7.3.9 用 `__cacheline_group_begin/end(sock_write_rx / sock_read_rx / sock_read_rxtx / sock_write_rxtx / sock_write_tx / sock_read_tx)` 把字段按读/写路径分到不同缓存行组。

| 字段组 | 字段 | 说明 |
| ------ | ---- | ---- |
| 接收侧(写) | `sk_drops`、`sk_peek_off`、`sk_error_queue`、`sk_receive_queue`、`sk_backlog{rmem_alloc,len,head,tail}` | 三个 `struct sk_buff_head`;**`sk_backlog` 是一个结构体**而不是零散指针,`sk_backlog.tail` 即旧版的 `sk_backlog_tail`,并通过 `#define sk_rmem_alloc sk_backlog.rmem_alloc` 把接收记账塞进结构体空洞。v7.3.9 **没有** `sk_rx_skb_cache` |
| 接收侧(读) | `sk_rx_dst`/`sk_rx_dst_ifindex`/`sk_rx_dst_cookie`(early demux 缓存的路由)、`sk_ll_usec`/`sk_napi_id`/`sk_busy_poll_budget`/`sk_prefer_busy_poll`(`CONFIG_NET_RX_BUSY_POLL`)、`sk_userlocks`、`sk_rcvbuf`、`sk_filter`、`sk_wq`(`struct socket_wq __rcu *`)、`sk_data_ready`、`sk_rcvtimeo`、`sk_rcvlowat` | 软中断收包路径最常读的字段;`sk_wq` 在 `sock_orphan()` 后为 `NULL`,所以唤醒都要先 `rcu_dereference` 再 `skwq_has_sleeper()` |
| 错误/归属 | `sk_err`、`sk_err_soft`、`sk_socket`、`sk_memcg`、`sk_policy[]`、`psp_assoc` | `sk_err` 是待报告的异步错误(`SO_ERROR` 读取并清零),`sk_err_soft` 是"不导致失败但会持续超时"的软错误 |
| 发送侧(写) | `sk_lock`、`sk_reserved_mem`、`sk_forward_alloc`、`sk_tsflags`、`sk_write_pending`、`sk_omem_alloc`、`sk_wmem_queued`、`sk_wmem_alloc`(**`refcount_t`**)、`sk_tsq_flags`、`sk_send_head`/`tcp_rtx_queue`、`sk_write_queue`、`sk_frag`、`sk_timer`、`sk_pacing_rate`、`sk_zckey`、`sk_tskey` | `sk_wmem_alloc` 初值为 `SK_WMEM_ALLOC_BIAS`(1,`include/net/sock.h:2379`),充当"socket 本体"的引用,`sk_free()` 减这个 1;`sk_wmem_queued` 是发送队列 truesize 之和 |
| 发送侧(读) | `sk_dst_pending_confirm`、`sk_pacing_status`、`sk_max_pacing_rate`、`sk_sndtimeo`、`sk_priority`、`sk_mark`、`sk_uid`、`sk_protocol`、`sk_type`、`sk_dst_cache`、`sk_route_caps`、`sk_validate_xmit_skb`、`sk_gso_type/max_segs/max_size`、`sk_allocation`、`sk_txhash`、`sk_sndbuf`、`sk_pacing_shift`、`sk_use_task_frag` | 路由/GSO/ pacing 相关 |
| 标志与锁 | `sk_gso_disabled`/`sk_kern_sock`/`sk_no_check_tx`/`sk_no_check_rx`(位域)、`sk_shutdown`、`sk_lingertime`、`sk_prot_creator`、`sk_callback_lock`(**rwlock_t**)、`sk_ack_backlog`/`sk_max_ack_backlog`、`sk_ino`、`sk_peer_lock`、`sk_bind_phc`、`sk_peer_pid`/`sk_peer_cred`、`sk_stamp`、`sk_disconnects`、`sk_txrehash`/`sk_scm_*`、`sk_clockid`、`sk_txtime_*`、`sk_bpf_cb_flags` | `sk_prot_creator` 记录创建时的 `struct proto`(IPv6 `IPV6_ADDRFORM` 后 `sk_prot` 会换成 IPv4 版本,但释放必须用原 slab);`sk_userlocks` 的 `SOCK_SNDBUF_LOCK`/`SOCK_RCVBUF_LOCK`/`SOCK_BINDADDR_LOCK`/`SOCK_BINDPORT_LOCK`(`include/net/sock.h:1527`)阻止协议自动调整 |
| 回调 | `sk_state_change`、`sk_write_space`、`sk_error_report`、`sk_backlog_rcv`、`sk_destruct` | 默认实现 `sock_def_wakeup`/`sock_def_write_space`/`sock_def_error_report`/`sock_def_destruct`(`net/core/sock.c:3643`–`:3726`);`sk_backlog_rcv` 在 `inet_create()` 中设为 `sk->sk_prot->backlog_rcv`(TCP 为 `tcp_v4_do_rcv`) |
| 其他 | `sk_user_data`、`sk_security`(`CONFIG_SECURITY`)、`sk_cgrp_data`、`sk_reuseport_cb`、`sk_bpf_storage`(`CONFIG_BPF_SYSCALL`)、`sk_drop_counters`、`sk_rcu`/`sk_freeptr`(union)、`ns_tracker`、`sk_user_frags`、`sk_owner` | `sk_user_data` 低 2 位是 `SK_USER_DATA_NOCOPY/BPF/PSOCK` 标记 |

### 2.4 `socket_lock_t`:一把 spinlock + 一个"拥有者"位

`include/net/sock.h:83`

```c
typedef struct {
	union {
		struct slock_owned {
			int		owned;      /* 进程上下文是否持有 socket 锁 */
			spinlock_t	slock;      /* 用户上下文与软中断之间的真正的锁 */
		};
		long	combined;           /* 64 位平台把两者合成一个 long,供 try_cmpxchg 一次完成 */
	};
	wait_queue_head_t	wq;            /* 等待 owned 归零的进程 */
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map dep_map;
#endif
} socket_lock_t;
```

它同时扮演两个角色:`slock` 是**短临界区**的 spinlock(软中断用它保护 `sk_receive_queue`、backlog、状态位),`owned` 是**长临界区**的"类 mutex"(进程持锁期间软中断不能改状态,只能把 skb 塞进 backlog)。`lock_sock_nested()` 在 64 位平台用 `try_cmpxchg(&sk->sk_lock.combined, …)` 把"拿 slock + 置 owned"合成一次原子操作(§4.4)。

### 2.5 `struct proto_ops` 与 `struct proto`:两张操作表的分工

`struct proto_ops`(`include/linux/net.h:204`)面向 **BSD socket 层**,以 `struct socket *` 为第一参数,由协议族实现(`inet_stream_ops`/`inet_dgram_ops`/`inet_sockraw_ops`);`struct proto`(`include/net/sock.h:1291`)面向 **协议实现**,以 `struct sock *` 为第一参数,由传输协议实现(`tcp_prot`/`udp_prot`/`raw_prot`/`ping_prot`)。

| `proto_ops` 成员 | 说明 |
| ---------------- | ---- |
| `family` / `owner` | 协议族号;模块引用计数由 `__sock_create()` 与 `__sock_release()` 维护 |
| `release` / `bind` / `connect` / `listen` / `accept` / `shutdown` / `getname` | 与同名系统调用一一对应;`bind`/`connect` 收 `struct sockaddr_unsized *`(`include/linux/socket.h:53`,只有 `sa_family`,长度由参数给出);`accept(sock, newsock, struct proto_accept_arg *arg)`(`include/net/sock.h:1281`:`flags/err/is_empty/kern`) |
| `poll` / `ioctl` / `compat_ioctl` / `gettstamp` | `poll` 直接复用协议实现(`tcp_poll`/`udp_poll`/`datagram_poll`,**没有 `inet_poll`**);`gettstamp` 为 `SO_TIMESTAMPING` 的时间戳 ioctl |
| `sendmsg` / `recvmsg` / `sendmsg_locked` / `read_sock` / `read_skb` / `splice_read` / `splice_eof` / `mmap` | 数据通路;`*_locked` 系列要求调用者已持有 socket 锁(供 kernel_sendmsg 以外的内部用户,如 TLS、sockmap) |
| `setsockopt(sock, level, optname, sockptr_t, optlen)` / `getsockopt` / `getsockopt_iter(sock, level, optname, sockopt_t *)` | v7.3.9 新增 `getsockopt_iter`:参数是 `struct sockopt`(`include/linux/net.h:44`,`iov_iter iter_in/iter_out` + `optlen`),同时支持用户/内核缓冲;老的 `getsockopt` 只接受 `__user` 指针 |
| `show_fdinfo` / `peek_len` / `set_peek_off` / `set_rcvlowat` / `set_rcvbuf` | `show_fdinfo` 输出到 `/proc/<pid>/fdinfo/<n>`;`peek_len` 供 `splice`/`io_uring` 预估可读量;`set_rcvbuf` 让 `SO_RCVBUF` 变化能同步到 TCP 接收窗口(`tcp_set_rcvbuf`,`include/net/tcp.h:516`) |
| `socketpair` | 只有 AF_UNIX 等实现,INET 用 `sock_no_socketpair` |

| `struct proto` 成员(核心) | 说明 |
| ------------------------- | ---- |
| `close(sk, timeout)` / `connect` / `disconnect` / `pre_connect` / `accept(sk, arg)` | TCP:`tcp_close`/`tcp_v4_connect`/`tcp_disconnect`/`inet_csk_accept`;UDP:`udp_lib_close`/`udp_connect`/`udp_disconnect`。**没有 `listen`**:listen 是 `__inet_listen_sk()` 直接调 `inet_csk_listen_start()` |
| `init` / `destroy` / `shutdown` / `keepalive` | `init` 在 `inet_create()` 末尾调用;`destroy` 在 `sk_common_release()` 开头调用;`keepalive` 供 `SO_KEEPALIVE` 与 `sock_set_keepalive()` |
| `sendmsg` / `recvmsg` / `splice_eof` | `tcp_sendmsg`/`tcp_recvmsg`、`udp_sendmsg`/`udp_recvmsg`;**v7.3.9 没有 `sendpage`**(已改为 `sendmsg_locked` + splice) |
| `setsockopt` / `getsockopt` / `bpf_bypass_getsockopt` / `compat_ioctl` / `ioctl(sk, cmd, int *karg)` | 协议级选项(`IPPROTO_TCP`/`IPPROTO_IP`/`IPPROTO_UDP`);`ioctl` 已改为内核指针参数 |
| `bind` / `bind_add` / `backlog_rcv` / `release_cb` | 只有 RAW/ping 实现 `bind`;`backlog_rcv` 是软中断在 socket 被占用时的"延迟处理"回调;`release_cb` 在 `release_sock()` 中运行(TCP 用它处理 ack/timer/retransmit) |
| `hash` / `unhash` / `rehash` / `get_port` / `put_port` | 端口占用与 hash 表插入;`no_autobind` 为真(只有 TCP)时 `inet_send_prepare()` 不自动分配端口,由 `connect()` 负责 |
| `stream_memory_free` / `sock_is_readable` | 内存压力下是否还能写;BPF/`sk_is_readable()` 的协议级判断 |
| `memory_allocated` / `per_cpu_fw_alloc` / `sockets_allocated` / `memory_pressure` / `sysctl_mem` / `sysctl_wmem` / `sysctl_rmem` / `sysctl_wmem_offset` / `sysctl_rmem_offset` | 协议级内存记账:`proto_register()` 强制要求 `memory_allocated` ⇒ 必须有 `sysctl_mem` 与 `per_cpu_fw_alloc`;`sysctl_*mem_offset` 是相对 `struct net` 的偏移(per-netns 的 `tcp_rmem[0]` 等) |
| `max_header` / `obj_size` / `slab` / `slab_flags` / `freeptr_offset` / `useroffset` / `usersize` / `ipv6_pinfo_offset` | slab 创建参数:TCP `obj_size = sizeof(struct tcp_sock)`、`SLAB_TYPESAFE_BY_RCU` |
| `rsk_prot` / `twsk_prot` / `h.hashinfo` / `h.raw_hash` | request_sock / timewait_sock 的操作表与 hash 表 |
| `inuse_idx` / `owner` / `name[32]` / `node` / `diag_destroy` | `/proc/net/protocols` 与 `sock_diag` 的 `SOCK_DESTROY` 用;**没有 `orphan_count`、`err_handler`、`do_rcv`、`poll`、`clear_sk`** |

两者的桥接关系:`inet_stream_ops.sendmsg = inet_sendmsg` → `sk->sk_prot->sendmsg = tcp_sendmsg`;`inet_stream_ops.setsockopt = sock_common_setsockopt` → `sk->sk_prot->setsockopt = tcp_setsockopt`。族层只做地址族相关的公共工作(自动绑定、LSM、BPF 钩子),协议层做真正的事。

### 2.6 `struct net_proto_family` 与 `net_families[]`

`include/linux/net.h:278`:`family`、`create(net, sock, protocol, kern)`、`owner`。`net/socket.c:230` 的 `net_families[NPROTO]` 是 RCU 数组,写侧由 `net_family_lock`(`net/socket.c:229`)保护,读侧 `rcu_dereference()`。

### 2.7 `struct inet_protosw` 与 `inetsw[SOCK_MAX]`

`include/net/protocol.h:79`:`list`、`type`、`protocol`(两者是查找键)、`prot`、`ops`、`flags`(`INET_PROTOSW_REUSE`/`PERMANENT`/`ICSK`)。**没有 `no_check` 与 `init` 字段**。`af_inet.c:135` 的 `inetsw[SOCK_MAX]` 是按 socket 类型索引的链表数组,由 `inetsw_lock` 保护,写用 `list_add_rcu()`,读用 `list_for_each_entry_rcu()`。

`inetsw_array[]`(`net/ipv4/af_inet.c:1161`):

| type | protocol | prot | ops | flags | 含义 |
| ---- | -------- | ---- | --- | ----- | ---- |
| `SOCK_STREAM` | `IPPROTO_TCP` | `tcp_prot` | `inet_stream_ops` | `PERMANENT \| ICSK` | 不可被模块覆盖 |
| `SOCK_DGRAM` | `IPPROTO_UDP` | `udp_prot` | `inet_dgram_ops` | `PERMANENT` | |
| `SOCK_DGRAM` | `IPPROTO_ICMP` | `ping_prot` | `inet_sockraw_ops` | `REUSE` | ping socket(`net.ipv4.ping_group_range`) |
| `SOCK_RAW` | `IPPROTO_IP`(通配) | `raw_prot` | `inet_sockraw_ops` | `REUSE` | `socket(AF_INET, SOCK_RAW, N)` 走这里 |

`net/ipv4/protocol.c` 中的 `inet_protos[]`(`net/ipv4/protocol.c:27`、`inet_add_protocol()` `:32`)是**另一张表**:它按 IP 头的协议号分发**收到的 skb**(`struct net_protocol.handler`,如 `tcp_v4_rcv`),与 socket 创建无关。

### 2.8 `struct inet_sock`:AF_INET 的私有扩展

`include/net/inet_sock.h:218`。第一个成员是 `struct sock sk`,`inet_sk()`(`:362`)是 `container_of_const` 宏。`inet_daddr`/`inet_rcv_saddr`/`inet_dport`/`inet_num` 是映射到 `sock_common` 的宏;`inet_saddr`(发送源地址,多播/广播时可为 0 而与 `inet_rcv_saddr` 不同)、`inet_sport`、`inet_opt`、`tos`、`pmtudisc`、`inet_flags`(`INET_FLAGS_FREEBIND`、`HDRINCL`、`IS_ICSK`、`BIND_ADDRESS_NO_PORT` 等位)。

## 3. 核心流程

### 3.1 初始化与注册:`sock_init` → `sock_register` → `inet_init`

- `sock_init()`(`net/socket.c:3389`)是 `core_initcall`(`net/socket.c:3438`),顺序:`net_sysctl_init()` → `skb_init()` → `init_inodecache()`(创建 `sock_inode_cache`)→ `register_filesystem(&sock_fs_type)` → `sock_mnt = kern_mount(&sock_fs_type)` → `netfilter_init()` → `ptp_classifier_init()`。此时没有任何协议族注册。
- `sock_register()`(`net/socket.c:3333`):检查 `family < NPROTO`,持 `net_family_lock` 写入 `net_families[family]`(已存在返回 `-EEXIST`),打印 `NET: Registered PF_INET protocol family`。`sock_unregister()`(`:3370`)置 NULL 后 `synchronize_rcu()`。
- `inet_init()`(`net/ipv4/af_inet.c:1884`,**`fs_initcall`**,`:2019`)的顺序:`proto_register(&tcp_prot/udp_prot/raw_prot/ping_prot, 1)` → `sock_register(&inet_family_ops)` → `ip_static_sysctl_init()` → `inet_add_protocol(icmp/udp/tcp/igmp)` → `INIT_LIST_HEAD(inetsw[])` → `inet_register_protosw(inetsw_array[i])` → `arp_init()` → `ip_init()` → `init_ipv4_mibs()` → `tcp_init()`/`udp_init()`/`raw_init()`/`ping_init()` → `icmp_init()` → `init_inet_pernet_ops()` → `ipv4_proc_init()` → `ipfrag_init()` → `dev_add_pack(&ip_packet_type)`。
- `proto_register()`(`net/core/sock.c:4265`):校验 `memory_allocated ⇒ sysctl_mem && per_cpu_fw_alloc`;`alloc_slab` 时 `kmem_cache_create(prot->name, prot->obj_size, &args, SLAB_HWCACHE_ALIGN | SLAB_ACCOUNT | prot->slab_flags)` 并 `req_prot_init()`/`tw_prot_init()` 建 request/timewait slab;然后在 `proto_list_mutex` 下 `assign_proto_idx()`(分配 `/proc/net/protocols` 的 `inuse_idx`)并 `list_add(&prot->node, &proto_list)`(`:4308`)。`proto_unregister()`(`:4327`)反向。

### 3.2 `socket()` 的完整路径

```mermaid
sequenceDiagram
    participant U as 用户态
    participant S as net/socket.c
    participant I as af_inet.c
    participant C as net/core/sock.c
    participant T as tcp_ipv4.c
    U->>S: socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0)
    S->>S: __sys_socket → __sys_socket_create(剥离 SOCK_CLOEXEC/NONBLOCK)
    S->>S: sock_create → __sock_create(sock_alloc + LSM + request_module)
    S->>I: pf->create = inet_create(net, sock, protocol, kern=0)
    I->>I: 遍历 inetsw[SOCK_STREAM] → tcp_prot / inet_stream_ops
    I->>C: sk_alloc(tcp_prot) → sk_prot_alloc(slab)
    I->>C: sock_init_data(sock, sk):队列、回调、rcvbuf/sndbuf、sk_wq、sock->sk
    I->>T: sk->sk_prot->init = tcp_v4_init_sock
    I-->>S: 0(sock->ops / sock->sk 已就绪)
    S->>S: try_module_get(sock->ops->owner), security_socket_post_create
    S->>S: sock_map_fd → get_unused_fd_flags → sock_alloc_file → fd_install
    S-->>U: fd
```

`__sys_socket()`(`net/socket.c:1813`)先把 `type & ~SOCK_TYPE_MASK` 里的 `SOCK_CLOEXEC`/`SOCK_NONBLOCK` 剥出来,`__sys_socket_create()`(`:1756`)做 `BUILD_BUG_ON` 一致性检查并调用 `sock_create()`(`:1732`,以 `current->nsproxy->net_ns` 为命名空间)。`sock_create_kern()`(`:1750`)则 `kern = 1`,`sk->sk_kern_sock = 1`、不持有 netns 引用、LSM 用不同的钩子语义。`sock_create_lite()`(`:1465`)只分配 `struct socket` 并设 `type`,**不**调用 `pf->create`,`kernel_accept()` 用它给新连接准备外壳。

### 3.3 `inet_create` 的查表规则

`inet_create()`(`net/ipv4/af_inet.c:259`)在 `inetsw[sock->type]` 上线性扫描,匹配规则是:

- 用户 `protocol == answer->protocol` 且不是 `IPPROTO_IP`:精确命中;
- 用户未指定(`IPPROTO_IP`):取第一个表项的协议(`SOCK_STREAM → TCP`,`SOCK_DGRAM → UDP`,`SOCK_RAW → raw_prot` 的通配项);
- 表项协议为通配(`IPPROTO_IP`,只有 SOCK_RAW 项):命中,实际协议号就是用户给的值(`inet->inet_num = protocol`,`IPPROTO_RAW` 再置 `HDRINCL`)。

未命中时最多两次 `request_module()`:先 `"net-pf-%d-proto-%d-type-%d"`,再 `"net-pf-%d-proto-%d"`,然后 `goto lookup_protocol` 重试。之后 `SOCK_RAW` 需要 `CAP_NET_RAW`;`sock->ops = answer->ops`;`sk_alloc()`;`INET_PROTOSW_REUSE` ⇒ `sk_reuse = SK_CAN_REUSE`;`INET_PROTOSW_ICSK` ⇒ `inet_init_csk_locks()`;`sock_init_data()`;`sk->sk_destruct = inet_sock_destruct`;`sk->sk_backlog_rcv = sk->sk_prot->backlog_rcv`;RAW 已有协议号则 `sk->sk_prot->hash()`;最后 `sk->sk_prot->init()` 与 `BPF_CGROUP_RUN_PROG_INET_SOCK()`。失败路径 `sk_common_release(sk); sock->sk = NULL;`——`__sock_create()` 用 `DEBUG_NET_WARN_ONCE` 要求所有 `->create` 失败时必须清空 `sock->sk`。

### 3.4 `struct sock` 的生命周期与引用计数

```text
 sk_alloc ──► sk_prot_alloc ──► security_sk_alloc / try_module_get(prot->owner)
   │  sk_prot = sk_prot_creator = prot; sock_lock_init; sock_net_set; sk_wmem_alloc = 1
   ▼
 sock_init_data_uid(sock, sk)     三个队列、回调、sysctl 默认值、sk_refcnt = 1、sock->sk = sk
   │
   ├─ sk_clone() (TCP 收到 SYN / accept 前) ──► 新 sk,sk_refcnt = 2 (skb 与 listener 各持一个)
   │
   ▼
 sk_common_release() ──► prot->destroy ──► prot->unhash ──► sock_orphan(sk) ──► sock_put(sk)
   │   TCP 经 __tcp_close():先等发送完成,在 adjudge_to_death 阶段 sock_orphan
   │   sock_orphan:SOCK_DEAD, sk_socket=NULL, sk_wq=NULL(socket 可以先走,sk 留下)
   ▼
 sock_put() ──► refcount_dec_and_test(&sk_refcnt) ──► sk_free()
   │
   ▼ refcount_dec_and_test(&sk_wmem_alloc)(为 0 说明发送队列已空)
 __sk_free() ──► sk_destruct() ──► __sk_destruct()(SOCK_RCU_FREE 时经 call_rcu)
   │                   sk_destruct 回调、过滤器 uncharge、put_net
   ▼
 sk_prot_free() ──► kmem_cache_free / module_put
```

两套计数各司其职:`sk_refcnt`(`refcount_t`,`sock_hold()`/`sock_put()`,`include/net/sock.h:837`/`:2018`)跟踪所有指向 `struct sock` 的引用(每个排队 skb、hash 表、`struct socket`、timer);`sk_wmem_alloc`(`refcount_t`)跟踪发送队列中 skb 的 truesize 之和,外加 1 的偏置——`sk_free()` 只做 `refcount_dec_and_test(&sk->sk_wmem_alloc)`,只要还有报文在 qdisc/驱动队列里(`sock_wfree()` 尚未调用),`__sk_free()` 就不会执行。这正是 `sock_orphan()` 注释所说的:协议可以在 `struct socket` 消失后继续使用 `struct sock`(TCP 关闭要等数据发完)。

`sk_clone()`(`net/core/sock.c:2488`,`sk_clone_lock()` 是它的 inline 包装,`include/net/sock.h:1847`)用 `sock_copy()`(`net/core/sock.c:2213`)做两次 `memcpy`(跳过 `sk_dontcopy_begin/end` 区间),重新初始化锁、队列(`sk_init_common()`)、backlog、内存计数、`sk_refcnt = 2`、`sk_socket = NULL`、`sk_wq = NULL`,并共享过滤器(`sk_filter_charge()`)与 xfrm 策略。

### 3.5 BSD 层状态机:`SS_*` 与 inet 族的 connect/listen/accept/shutdown

```mermaid
stateDiagram-v2
    [*] --> SS_UNCONNECTED: __sock_create / inet_create
    SS_UNCONNECTED --> SS_CONNECTING: __inet_stream_connect (sk_prot->connect 发 SYN)
    SS_CONNECTING --> SS_CONNECTED: 三次握手完成 / 阻塞等待返回
    SS_CONNECTING --> SS_UNCONNECTED: RST/超时/ICMP (sock_error)
    SS_UNCONNECTED --> SS_CONNECTED: __inet_accept 对 newsock
    SS_CONNECTING --> SS_DISCONNECTING: shutdown() 时仍为 SYN_SENT/SYN_RECV
    SS_DISCONNECTING --> SS_CONNECTED: shutdown() 时已建立
    SS_CONNECTED --> SS_UNCONNECTED: close → inet_release → sk_prot->close
```

- `inet_listen()`(`net/ipv4/af_inet.c:237`):要求 `sock->state == SS_UNCONNECTED && type == SOCK_STREAM`,再调 `__inet_listen_sk()`(`:198`):状态必须是 `TCP_CLOSE`/`TCP_LISTEN`,写 `sk_max_ack_backlog`,首次进入 LISTEN 时处理 TFO 并调用 `inet_csk_listen_start()`(`net/ipv4/inet_connection_sock.c:1369`)。
- `__inet_stream_connect()`(`net/ipv4/af_inet.c:630`)按 `sock->state` 分支:`SS_CONNECTED → -EISCONN`、`SS_CONNECTING → -EALREADY/-EINPROGRESS`、`SS_UNCONNECTED` 下调 `sk->sk_prot->connect()` 后置 `SS_CONNECTING`,阻塞模式用 `inet_wait_for_connect()`(`:602`)等待;成功置 `SS_CONNECTED`,失败走 `sock_error` 分支并 `disconnect`。
- `inet_dgram_connect()`(`net/ipv4/af_inet.c:575`):`AF_UNSPEC` 表示断开(`prot->disconnect`),否则先 `inet_autobind()` 再 `prot->connect`,**不改** `sock->state`。
- `inet_shutdown()`(`net/ipv4/af_inet.c:898`):`how++` 把 `SHUT_RD/WR/RDWR` 映射成 `RCV_SHUTDOWN`/`SEND_SHUTDOWN` 位,见 §4.9。
- `inet_release()`(`net/ipv4/af_inet.c:418`):`SO_LINGER` 且进程非 `PF_EXITING` 时 `timeout = sk_lingertime`,调 `sk->sk_prot->close(sk, timeout)`(`tcp_close`/`udp_lib_close`/`raw_close`/`ping_close`),最后 `sock->sk = NULL`。

### 3.6 `bind()`:`inet_bind` → `__inet_bind`

`inet_bind()`(`net/ipv4/af_inet.c:472`)→ `inet_bind_sk()`(`:449`):若协议实现了 `sk_prot->bind`(RAW、ping)则直接委托;否则先跑 `BPF_CGROUP_RUN_PROG_INET_BIND_LOCK`(可修改地址/端口并返回 `BIND_*` 标志,`include/net/inet_common.h:47`),再 `__inet_bind()`(`net/ipv4/af_inet.c:478`):地址校验 → 端口权限 → `sk_prot->get_port()` → `BPF_CGROUP_RUN_PROG_INET4_POST_BIND` → 设置 `sk_userlocks`、`sk_dst_reset()`。细节见 §4.11。

### 3.7 socket 锁与 backlog

| 接口 | 上下文 | 语义 |
| ---- | ------ | ---- |
| `lock_sock()` / `lock_sock_nested()`(`include/net/sock.h:1711`/`net/core/sock.c:3841`) | 进程上下文,可睡眠 | `owned = 1`,期间软中断不能改 socket 状态;已被占用则在 `sk_lock.wq` 上**独占**等待(`__lock_sock()`,`:3244`) |
| `release_sock()`(`net/core/sock.c:3871`) | 进程上下文 | 先处理 backlog(`__release_sock()`),再 `release_cb`,`owned = 0`,唤醒 `sk_lock.wq` |
| `bh_lock_sock()` / `bh_unlock_sock()`(`include/net/sock.h:1720`/`:1724`) | 软中断(或已禁 BH) | 只拿 `slock`,**不**改 `owned`;若 `sock_owned_by_user()` 则把 skb 放入 backlog |
| `lock_sock_fast()` / `unlock_sock_fast()`(`include/net/sock.h:1741`/`:1765`) | 进程上下文,极短临界区 | 无竞争时只持 `slock` 且禁 BH(返回 false);有竞争退化为完整 `lock_sock`(返回 true) |
| `sock_owned_by_user()`(`include/net/sock.h:1810`) / `sock_owned_by_user_nocheck()` | 任意 | 读 `sk_lock.owned`,前者附 lockdep 断言 |

软中断侧的核心是 `__sk_receive_skb()`(`net/core/sock.c:545`):`sk_filter_trim_cap()` 过滤 → `sk_rcvqueues_full()`(backlog.len + sk_rmem_alloc 对比 sk_rcvbuf)→ `bh_lock_sock()` → 未被占用则直接 `sk_backlog_rcv()`(`include/net/sock.h:1185`,经 `INDIRECT_CALL_INET` 去虚化到 `tcp_v4_do_rcv`),否则 `sk_add_backlog()`(`:1161`,返回 `-ENOBUFS`/`-ENOMEM` 时丢包并计 drops)。`release_sock()` 调 `__release_sock()` 把整条 backlog 摘下后逐个 `sk_backlog_rcv()`,每 16 个 `cond_resched()` 一次。

### 3.8 等待与唤醒

- `sk_sleep(sk)`(`include/net/sock.h:2125`)返回 `&rcu_dereference_raw(sk->sk_wq)->wait`,即 `&sock->wq.wait`。
- 等待方先 `add_wait_queue()` 再 `sk_wait_event()`(`include/net/sock.h:1225`):`release_sock` → 检查条件 → `wait_woken()` 睡眠(可被信号/超时打断)→ `lock_sock` → 若期间 `sk_disconnects` 变化则返回 `-EPIPE`。`sk_wait_data()`(`net/core/sock.c:3321`)用它等待 `skb_peek_tail(&sk->sk_receive_queue) != skb`,并设置 `SOCKWQ_ASYNC_WAITDATA` 位。
- 唤醒方(`sock_def_readable()` `net/core/sock.c:3666`、`sock_def_write_space()` `:3681`、`sock_def_error_report()` `:3654`、`sock_def_wakeup()` `:3643`):`rcu_read_lock()` → `skwq_has_sleeper(wq)`(`include/net/sock.h:2444`,封装 `wq_has_sleeper()`,`include/linux/wait.h:151`,用 `smp_mb()` 与等待侧 `prepare_to_wait*` 的状态切换配对,避免丢失唤醒)→ `wake_up_interruptible_sync_poll(wq->wait, EPOLLIN|…)` → `sk_wake_async_rcu()`(`include/net/sock.h:2629`,仅在 `SOCK_FASYNC` 时调 `sock_wake_async()` `net/socket.c:1564` 发 `SIGIO`/`SIGURG`)。
- `sk_error_report()`(`net/core/sock.c:347`)调 `sk->sk_error_report()` 后再打 tracepoint;`sock_error()`(`include/net/sock.h:2570`)用 `xchg(&sk->sk_err, 0)` 取出并清零错误。
- `sk_callback_lock` 是 `rwlock_t`:写侧(`sock_orphan`/`sock_graft`/替换 `sk_user_data`/`sk_data_ready` 等回调)用 `write_lock_bh`,读侧(软中断取 `sk_wq`、回调指针)用 `rcu_dereference_check(..., lockdep_is_held(&sk->sk_callback_lock))` 或 `read_lock`。

### 3.9 接收队列:从 `sock_queue_rcv_skb` 到 `skb_recv_datagram`

- `sock_queue_rcv_skb()`(`include/net/sock.h:2547`)是 `sock_queue_rcv_skb_reason()`(`net/core/sock.c:525`)的包装:先 `sk_filter_reason()`(`include/linux/filter.h:1193`,经典 BPF 过滤器),再 `__sock_queue_rcv_skb()`(`:489`,§4.5),把 `SKB_DROP_REASON_SOCKET_RCVBUFF`→`-ENOMEM`、`PROTO_MEM`→`-ENOBUFS`、其余→`-EPERM`。RAW(`raw_rcv_skb()`,`net/ipv4/raw.c:303`)与 ping(`__ping_queue_rcv_skb()`,`net/ipv4/ping.c:931`)先做自己的检查再调 `sock_queue_rcv_skb_reason()`;**UDP 不走这条路径**——v7.3.9 的 `__udp_enqueue_schedule_skb()`(`net/ipv4/udp.c:1677`)用自己的无锁入队与 `sk_rmem_alloc` 记账,见 [11-net-udp.md](./11-net-udp.md)。
- `sock_queue_err_skb()`(`net/core/skbuff.c:5548`)把 ICMP 错误放进 `sk_error_queue`,`destructor = sock_rmem_free`,然后 `sk_error_report()`;用户态用 `recvmsg(MSG_ERRQUEUE)` 经 `sock_recv_errqueue()`(`net/core/sock.c:3985`)读取。
- 数据报 socket 的用户侧读取统一走 `skb_recv_datagram()`(`net/core/datagram.c:312`)→ `__skb_recv_datagram()`(`:287`):循环 `__skb_try_recv_datagram()`(`:242`,`sock_error` 检查、队列锁内 `__skb_unlink` 或 `MSG_PEEK` 时 `skb_set_peeked` + 引用计数、`sk_busy_loop`)→ `-EAGAIN` 时 `__skb_wait_for_more_packets()`(`:89`,`prepare_to_wait_exclusive` + POSIX 规定的错误检查顺序)。TCP 则用自己的 `tcp_recvmsg()` 直接在 `sk_receive_queue` 上工作(见 [09-net-tcp.md](./09-net-tcp.md))。

### 3.10 系统调用层的通用路径

所有 `__sys_*` 都遵循同一模板:`CLASS(fd, f)(fd)` 取 `struct file`(作用域结束自动 `fput`)→ `sock_from_file()`(`net/socket.c:604`,检查 `file->f_op == &socket_file_ops`,否则 `-ENOTSOCK`)→ `READ_ONCE(sock->ops)->xxx()`。地址参数一律先 `move_addr_to_kernel()`(`:249`)拷到栈上 `sockaddr_storage`,返回时 `move_addr_to_user()`(`:277`)。

| 系统调用 | 通用层函数 | 要点 |
| -------- | ---------- | ---- |
| `socket` | `__sys_socket`(`net/socket.c:1813`) | §3.2 |
| `socketpair` | `__sys_socketpair`(`:1839`) | 先预留两个 fd 并 `put_user` 给用户,再 `sock_create()` 两次、`ops->socketpair()` |
| `bind` / `listen` | `__sys_bind_socket`(`:1937`)/`__sys_listen_socket`(`:1989`) | listen 先用 `net.core.somaxconn` 夹紧 backlog,再过 LSM |
| `connect` | `__sys_connect_file`(`:2157`)→ `connect_socket`(`:2131`) | 把 `sock->file->f_flags` 作为 `flags` 传下去(非阻塞来自 `O_NONBLOCK`) |
| `accept4` | `__sys_accept4_file`(`:2082`)→ `do_accept`(`:2022`) | `do_accept` 返回 `struct file *`,由 `FD_ADD(flags, …)` 安装 fd |
| `getsockname` / `getpeername` | `__sys_getsockname(fd, addr, len, peer)`(`:2215`) | 两个系统调用共用,`peer` 为 0/1 |
| `sendto` / `send` | `__sys_sendto`(`:2246`);`send` 是直接 `SYSCALL_DEFINE4`(`:2295`) | `import_ubuf` 建 iov_iter,`O_NONBLOCK` → `MSG_DONTWAIT` |
| `recvfrom` / `recv` | `__sys_recvfrom`(`:2306`);`recv` 为 `SYSCALL_DEFINE4`(`:2353`) | 地址仅在用户传入 `addr` 时拷回 |
| `sendmsg` | `__sys_sendmsg`(`:2783`)→ `___sys_sendmsg`(`:2750`)→ `____sys_sendmsg`(`:2656`) | 见下 |
| `recvmsg` | `__sys_recvmsg`(`:2992`)→ `___sys_recvmsg`(`:2961`)→ `____sys_recvmsg`(`:2908`) | 结果地址、`msg_flags`、`msg_controllen` 回写用户态 |
| `sendmmsg` / `recvmmsg` | `__sys_sendmmsg`(`:2812`)/`__sys_recvmmsg`(`:3130`) | 循环复用同一个 `sock` 与 `msghdr`;`sendmmsg` 用 `used_address` 跳过同地址的重复 LSM 检查并给非最后一个包加 `MSG_BATCH`;`recvmmsg` 支持 `MSG_WAITFORONE` |
| `shutdown` | `__sys_shutdown_sock`(`:2548`) | LSM → `ops->shutdown(sock, how)` |
| `setsockopt` / `getsockopt` | `do_sock_setsockopt`(`:2364`)/`do_sock_getsockopt`(`:2466`) | 见 §4.10 与下文 |

`sendmsg` 的三层数据拷贝:`sendmsg_copy_msghdr()`(`net/socket.c:2730`)根据 `MSG_CMSG_COMPAT` 选择 `get_compat_msghdr()`(`net/compat.c:82`)或 `copy_msghdr_from_user()`(`net/socket.c:2635`),把 `struct user_msghdr` 翻译成 `struct msghdr`,`import_iovec()` 把 iovec 数组钉到 `iovstack[UIO_FASTIOV]` 或堆上;`____sys_sendmsg()` 再把控制消息(`msg_control`)拷到栈上 36 字节或 `sock_kmalloc()` 缓冲,兼容进程走 `cmsghdr_from_user_compat_to_kern()`(`net/compat.c:138`)转换 `scm_rights`/`scmcreds` 布局,最后 `__sock_sendmsg()`(`net/socket.c:810`,LSM `security_socket_sendmsg`)→ `sock_sendmsg_nosec()`(`:798`,`INDIRECT_CALL_INET` 对 `inet_sendmsg`/`inet6_sendmsg` 去虚化)。

`do_sock_getsockopt()` 对 `SOL_SOCKET` 调 `sk_getsockopt()`;对协议层优先用 `ops->getsockopt_iter()`(`sockptr_to_sockopt()` `net/socket.c:2440` 把用户缓冲区同时映射成只读 `iter_in` 与只写 `iter_out`),没有则回退到 `ops->getsockopt()`,最后跑 `BPF_CGROUP_RUN_PROG_GETSOCKOPT`。

### 3.11 通用套接字选项(`SOL_SOCKET`,`net/core/sock.c`)

`sock_setsockopt()`(`net/core/sock.c:1686`)只是 `sk_setsockopt()`(`:1196`)的薄包装;`sk_setsockopt()` 分三段:`SO_BINDTODEVICE` 单独处理(参数是字符串);无需加锁的选项(`SO_PRIORITY`、`SO_{SND,RCV}TIMEO_*`、`SO_BUSY_POLL`、`SO_MAX_PACING_RATE`、`SO_TXREHASH`、`SO_PEEK_OFF`、`SO_DEVMEM_DONTNEED`)直接改;其余在 `sockopt_lock_sock()`(`:1146`,BPF 程序内调用时不再重复加锁)下处理。`sk_getsockopt()`(`:1733`)用 `sockptr_t` 同时支持用户/内核缓冲。

| 选项 | 作用字段 | 说明 |
| ---- | -------- | ---- |
| `SO_RCVBUF` / `SO_SNDBUF` | `sk_rcvbuf` / `sk_sndbuf` | `min(val, sysctl_rmem_max/wmem_max)` 后 **翻倍** 存储,下限 `SOCK_MIN_RCVBUF`/`SOCK_MIN_SNDBUF`(`include/net/sock.h:2642`);置 `SOCK_RCVBUF_LOCK`/`SOCK_SNDBUF_LOCK`,协议自动调优不再改动;`getsockopt` 返回翻倍后的值 |
| `SO_RCVBUFFORCE` / `SO_SNDBUFFORCE` | 同上 | 需要 `CAP_NET_ADMIN`(`sockopt_capable()`),跳过 `*_max` 夹紧 |
| `SO_RCVLOWAT` / `SO_SNDLOWAT` | `sk_rcvlowat` / 无(`SNDLOWAT` 不可设置) | `SO_RCVLOWAT`:负值视为 `INT_MAX`,0 视为 1;若 `ops->set_rcvlowat` 存在则交给协议(TCP 据此调整接收窗口)。`SO_SNDLOWAT` 设置返回 `-ENOPROTOOPT`,`getsockopt` 固定返回 1 |
| `SO_REUSEADDR` / `SO_REUSEPORT` | `sk_reuse`(`SK_CAN_REUSE`/`SK_NO_REUSE`)/ `sk_reuseport` | `SO_REUSEPORT` 仅 inet 族允许;后者配合 `sk_reuseport_cb` 分组(`net/core/sock_reuseport.c`) |
| `SO_KEEPALIVE` / `SO_BROADCAST` / `SO_OOBINLINE` / `SO_DONTROUTE` | `SOCK_KEEPOPEN` / `SOCK_BROADCAST` / `SOCK_URGINLINE` / `SOCK_LOCALROUTE` | `SO_KEEPALIVE` 先调 `sk_prot->keepalive()`(TCP 计时器);`SO_DONTROUTE` 顺带 `sk_dst_reset()` |
| `SO_PRIORITY` | `sk_priority` | 值域 `TC_PRIO_BESTEFFORT..TC_PRIO_INTERACTIVE`,否则需 `CAP_NET_ADMIN`/`CAP_NET_RAW` |
| `SO_MARK` | `sk_mark` | 需 `CAP_NET_RAW`/`CAP_NET_ADMIN`;变化时 `sk_dst_reset()`(`__sock_set_mark()` `net/core/sock.c:1006`) |
| `SO_BINDTODEVICE` / `SO_BINDTOIFINDEX` | `sk_bound_dev_if` | `sock_setbindtodevice()`(`net/core/sock.c:679`)用名字查 ifindex;已绑定后再改需要 `CAP_NET_RAW`;`sk_prot->rehash()` + `sk_dst_reset()`(`sock_bindtoindex_locked()` `:635`) |
| `SO_LINGER` | `SOCK_LINGER` + `sk_lingertime` | `l_onoff` 开关,`l_linger` 秒数转 jiffies,上限 `MAX_SCHEDULE_TIMEOUT`;影响 `inet_release()` 的 `timeout` |
| `SO_ERROR` | `sk_err` / `sk_err_soft` | 只读:`-sock_error(sk)`,为 0 时取 `sk_err_soft` |
| `SO_TYPE` / `SO_PROTOCOL` / `SO_DOMAIN` / `SO_ACCEPTCONN` | `sk_type` / `sk_protocol` / `sk_family` / `sk_state == TCP_LISTEN` | 只读 |
| `SO_PASSCRED` / `SO_PASSSEC` / `SO_PASSPIDFD` / `SO_PASSRIGHTS` | `sk_scm_credentials`/`sk_scm_security`/`sk_scm_pidfd`/`sk_scm_rights` | 控制 `recvmsg` 是否附带 `SCM_CREDENTIALS`/`SCM_SECURITY`/`SCM_PIDFD`/`SCM_RIGHTS`;`SO_PEERCRED`/`SO_PEERSEC`/`SO_PEERNAME`/`SO_PEERGROUPS` 读取对端信息 |
| `SO_TIMESTAMP*` / `SO_TIMESTAMPING*` | `SOCK_TSTAMP_NEW`、`sk_tsflags` | `sock_set_timestamp()`(`net/core/sock.c:838`)/`sock_set_timestamping()`(`:893`);`AF_UNIX`/`AF_UNSPEC` 之外的 socket 开启时 `net_enable_timestamp()` |
| `SO_TXTIME` | `SOCK_TXTIME`、`sk_clockid`、`sk_txtime_deadline_mode`、`sk_txtime_report_errors` | `struct sock_txtime`;非 `CLOCK_MONOTONIC` 需 `CAP_NET_ADMIN` |
| `SO_RCVTIMEO*` / `SO_SNDTIMEO*` | `sk_rcvtimeo` / `sk_sndtimeo` | `sock_set_timeout()`(`net/core/sock.c:427`)把 timeval 转成 jiffies,负数视为 0 并限速警告;`MAX_SCHEDULE_TIMEOUT` 表示无限 |
| `SO_BUSY_POLL` / `SO_PREFER_BUSY_POLL` / `SO_BUSY_POLL_BUDGET` | `sk_ll_usec` / `sk_prefer_busy_poll` / `sk_busy_poll_budget` | `CONFIG_NET_RX_BUSY_POLL`,驱动 NAPI 忙轮询 |
| `SO_MAX_PACING_RATE` / `SO_INCOMING_CPU` / `SO_INCOMING_NAPI_ID` | `sk_max_pacing_rate` / `sk_incoming_cpu` / `sk_napi_id` | `SO_INCOMING_CPU` 转给 `reuseport_update_incoming_cpu()`;`SO_MEMINFO` 用 `sk_get_meminfo()`(`net/core/sock.c:4094`)返回 9 个 `SK_MEMINFO_*` 值(`include/uapi/linux/sock_diag.h:16`) |
| `SO_ZEROCOPY` | `SOCK_ZEROCOPY` | 仅 TCP/UDP(或 `PF_RDS`);`SOCK_SUPPORT_ZC` 由 `tcp_init_sock()`/`udp_init_sock()` 置位、`__inet_accept()` 复制到新 socket、ULP(如 TLS)挂载时清除,io_uring 的 zerocopy receive 用它做能力判断;机制本身见 [09-net-tcp.md](./09-net-tcp.md) |
| `SO_ATTACH_FILTER` / `SO_ATTACH_BPF` / `SO_DETACH_FILTER` / `SO_LOCK_FILTER` / `SO_GET_FILTER` | `sk_filter`、`SOCK_FILTER_LOCKED` | `sk_attach_filter()`(`net/core/filter.c:1553`)/`sk_attach_bpf()`(`:1599`)/`sk_detach_filter()`(`:11762`);TCP 上附加过滤器需要 `CAP_NET_ADMIN` |
| `SO_ATTACH_REUSEPORT_CBPF` / `SO_ATTACH_REUSEPORT_EBPF` / `SO_DETACH_REUSEPORT_BPF` | `sk_reuseport_cb` | `sk_reuseport_attach_filter()`(`net/core/filter.c:1571`)/`sk_reuseport_attach_bpf()`(`:1616`)/`reuseport_detach_prog()`(`net/core/sock_reuseport.c:737`) |
| `SO_NO_CHECK` | `sk_no_check_tx` | 仅影响发送校验和 |
| `SO_BUF_LOCK` / `SO_RESERVE_MEM` / `SO_TXREHASH` / `SO_RCVMARK` / `SO_RCVPRIORITY` / `SO_RXQ_OVFL` / `SO_WIFI_STATUS` / `SO_SELECT_ERR_QUEUE` / `SO_CNX_ADVICE` | 见源码 | 较新或较少用的选项;`SO_CNX_ADVICE=1` 调 `dst_negative_advice()` |

协议族可以设置 `SOCK_CUSTOM_SOCKOPT`(`include/linux/net.h:88`),使 `SOL_SOCKET` 也交给 `ops->setsockopt`——AF_UNIX(`net/unix/af_unix.c:1157`)用它拦截 `SO_INQ`/`SO_RIGHTS_NOTRUNC` 这两个自己处理的 `SOL_SOCKET` 选项(`unix_setsockopt()`,其余仍转交 `sock_setsockopt()`),vsock 与 UDP 也设置了该位。

### 3.12 与 VFS 的衔接:sockfs

- sockfs 是一个 `pseudo_fs`(`init_pseudo(fc, SOCKFS_MAGIC)`,`net/socket.c:500`),`sock_fs_type.kill_sb = kill_anon_super`;`sock_mnt`(`:511`)是 `sock_init()` 中 `kern_mount()` 的内核内部挂载,用户态不可见。
- `sockfs_ops.alloc_inode = sock_alloc_inode()`(`net/socket.c:326`)从 `sock_inode_cache` 分配 `struct sockfs_inode`,初始化 `wq.wait`、把 `socket.state = SS_UNCONNECTED`、其余指针置 NULL;`free_inode = sock_free_inode()`(`:357`)。**没有 `sock_destroy_inode`**。
- `sock_alloc()`(`net/socket.c:705`)`new_inode_pseudo(sock_mnt->mnt_sb)`,`i_mode = S_IFSOCK | S_IRWXUGO`,`i_uid/gid` 取 `current_fsuid/fsgid()`,`i_op = &sockfs_inode_ops`。
- `sockfs_dname()`(`net/socket.c:393`)让 `d_path()`/`readlink /proc/<pid>/fd/n` 显示 `socket:[inode号]`;`sockfs_setattr()`(`:673`)允许 `chown` 并同步 `sk->sk_uid`。还支持 `system.sockprotoname` 与 `user.*` xattr(`sock_read_xattr()`)。
- `sock_alloc_file()`(`net/socket.c:550`)`alloc_file_pseudo(SOCK_INODE(sock), sock_mnt, dname, O_RDWR | O_NONBLOCK, &socket_file_ops)`,`dname` 取 `sk_prot_creator->name`(即 "TCP"/"UDP");`file->private_data = sock`,`sock->file = file`,`stream_open()`(无文件偏移),`FMODE_NOWAIT`,`FMODE_NONOTIFY_PERM`。
- `sock_map_fd()`(`net/socket.c:578`)= `get_unused_fd_flags` + `sock_alloc_file` + `fd_install`;失败时 `sock_release()`。
- `socket_file_ops`(`:157`):`read_iter = sock_read_iter`(`:1226`,构造 `msghdr` 后 `sock_recvmsg`,`ki_pos != 0` 返回 `-ESPIPE`)、`write_iter = sock_write_iter`(`:1247`,`SOCK_SEQPACKET` 加 `MSG_EOR`,`IOCB_NOSIGNAL` → `MSG_NOSIGNAL`)、`poll = sock_poll`(`:1496`,busy poll 后 `ops->poll`)、`unlocked_ioctl = sock_ioctl`(`:1352`,先处理 `FIOSETOWN`/`SIOCSPGRP`/`FIOGETOWN`/`SIOCGPGRP`/`SIOCGIFCONF` 以及网桥、VLAN、`SIOCGSTAMP*` 等命令,再 `sock_do_ioctl()` → `ops->ioctl`,返回 `-ENOIOCTLCMD` 时落到 `dev_ioctl()`;`FIOASYNC` 不经过它,由 VFS 的 `ioctl_fioasync()` 直接调 `.fasync = sock_fasync()`)、`compat_ioctl`、`uring_cmd = io_uring_cmd_sock`、`mmap`、`release = sock_close`(`:1524` → `__sock_release(SOCKET_I(inode), inode)`)、`fasync`、`splice_write = splice_to_socket`、`splice_read`、`splice_eof`、`show_fdinfo`。

## 4. 关键代码走读

### 4.1 `net/socket.c:1605(__sock_create)`

```c
	if (family < 0 || family >= NPROTO)
		return -EAFNOSUPPORT;
	if (type < 0 || type >= SOCK_MAX)
		return -EINVAL;
	if (family == PF_INET && type == SOCK_PACKET) { /* 历史兼容:改写为 PF_PACKET */ }
	err = security_socket_create(family, type, protocol, kern);
	sock = sock_alloc();                        /* sockfs inode + struct socket */
	sock->type = type;
#ifdef CONFIG_MODULES
	if (rcu_access_pointer(net_families[family]) == NULL)
		request_module("net-pf-%d", family);    /* 例如 net-pf-2 → af_packet */
#endif
	rcu_read_lock();
	pf = rcu_dereference(net_families[family]);
	err = -EAFNOSUPPORT;
	if (!pf)
		goto out_release;
	if (!try_module_get(pf->owner))             /* 拿到模块引用后才能退出 RCU */
		goto out_release;
	rcu_read_unlock();
	err = pf->create(net, sock, protocol, kern); /* AF_INET: inet_create */
	/* ... 失败:DEBUG_NET_WARN_ONCE(sock->sk) 要求 create 清空 sock->sk ... */
	if (!try_module_get(sock->ops->owner))      /* create 之后 ops 已确定 */
		goto out_module_busy;
	module_put(pf->owner);                       /* 换成 ops->owner 的引用 */
	err = security_socket_post_create(sock, family, type, protocol, kern);
	*res = sock;
```

为什么这样写:协议族可能是可卸载模块,`pf->create` 可能就在模块里,所以必须在 RCU 读锁内 `try_module_get(pf->owner)`;`create()` 完成后 `sock->ops` 指向的具体协议模块可能与 `pf->owner` 不同(例如 SCTP 模块在 AF_INET 下注册 `inet_protosw`),因此改持 `sock->ops->owner`,这个引用在 `__sock_release()` 末尾 `module_put(owner)` 归还。`security_socket_create` 在分配前、`security_socket_post_create` 在分配后,给 LSM 两次介入机会。

### 4.2 `net/ipv4/af_inet.c:259(inet_create)`

```c
	sock->state = SS_UNCONNECTED;
lookup_protocol:
	err = -ESOCKTNOSUPPORT;  rcu_read_lock();
	list_for_each_entry_rcu(answer, &inetsw[sock->type], list) {
		err = 0;
		if (protocol == answer->protocol) {       /* 精确匹配 */
			if (protocol != IPPROTO_IP) break;
		} else {
			if (IPPROTO_IP == protocol) {        /* 用户没指定:用表项的协议 */
				protocol = answer->protocol;
				break;
			}
			if (IPPROTO_IP == answer->protocol)  /* 表项通配(SOCK_RAW) */
				break;
		}
		err = -EPROTONOSUPPORT;
	}
	/* ... 未命中:两次 request_module 后 goto lookup_protocol ... */
	if (sock->type == SOCK_RAW && !kern && !ns_capable(net->user_ns, CAP_NET_RAW))
		goto out_rcu_unlock;
	sock->ops = answer->ops;                      /* proto_ops 在此确定;源码同时拷出 answer->prot/flags */
	rcu_read_unlock();
	sk = sk_alloc(net, PF_INET, GFP_KERNEL, answer->prot, kern); /* 再按 flags 置 sk_reuse / inet_init_csk_locks */
	sock_init_data(sock, sk);
	sk->sk_destruct	   = inet_sock_destruct;
	sk->sk_protocol	   = protocol;
	sk->sk_backlog_rcv = sk->sk_prot->backlog_rcv;
	/* ... hash(若有 inet_num)/sk_prot->init()/BPF_CGROUP_RUN_PROG_INET_SOCK ... */
out_sk_release:
	sk_common_release(sk);  sock->sk = NULL;
```

为什么这样写:三张表(`inetsw`/`proto`/`proto_ops`)在一次 `inet_create` 中被"焊接"到同一个对象上——`sock->ops` 面向系统调用层,`sk->sk_prot` 面向协议实现,`sk->sk_backlog_rcv` 则把协议的 `backlog_rcv` 提前复制到 `struct sock` 里,让软中断路径不必再经过 `sk_prot` 间接寻址(并可用 `INDIRECT_CALL_INET` 去虚化)。`sock_init_data()` 之前 `sock->ops` 已经赋值,`sock_init_data_uid()` 内部 `sk_set_socket()` 需要通过 `SOCK_INODE(sock)` 取 inode 的 uid,所以 `sock` 必须是 sockfs 中的合法 inode。

### 4.3 `net/core/sock.c:2306(sk_alloc)`

```c
	sk = sk_prot_alloc(prot, priority | __GFP_ZERO, family);   /* slab 或 kmalloc(obj_size) */
	if (sk) {
		sk->sk_family = family;
		sk->sk_prot = sk->sk_prot_creator = prot;             /* 记住创建者,供 sk_prot_free */
		if (READ_ONCE(net->core.sysctl_bypass_prot_mem))
			sk->sk_bypass_prot_mem = 1;
		sk->sk_kern_sock = kern;
		sock_lock_init(sk);                                   /* 锁 + lockdep 类名(按族区分 kern/user) */
		sk->sk_net_refcnt = kern ? 0 : 1;
		if (likely(sk->sk_net_refcnt)) {
			get_net_track(net, &sk->ns_tracker, priority);    /* 用户 socket 持有 netns 引用 */
			sock_inuse_add(net, 1);
		} else {
			net_passive_inc(net);                             /* kernel socket 只计数,不阻止 netns 退出 */
			__netns_tracker_alloc(net, &sk->ns_tracker, false, priority);
		}
		sock_net_set(sk, net);
		refcount_set(&sk->sk_wmem_alloc, SK_WMEM_ALLOC_BIAS); /* 1:代表 sock 自身 */
		mem_cgroup_sk_alloc(sk);  cgroup_sk_alloc(&sk->sk_cgrp_data);
		sk_tx_queue_clear(sk);
	}
```

为什么这样写:`sk_prot_alloc()`(`net/core/sock.c:2241`)优先用 `prot->slab`(TCP 带 `SLAB_TYPESAFE_BY_RCU`,允许在 RCU 宽限期内复用内存,因为查找方只读 `sock_common` 前缀并用 `sk_nulls` 标记检测),`__GFP_ZERO` 省去逐字段清零,但 slab 路径下 `want_init_on_alloc()` 时要用 `sk_prot_clear_nulls()` 避免破坏 nulls 标记;`security_sk_alloc()` 与 `try_module_get(prot->owner)` 也在那里完成。kernel socket 不持 netns 引用是刻意设计——netns 退出时由各子系统的 pernet ops 负责 `sock_release()` 这些 socket,`ns_tracker` 只是用来排查泄漏。

### 4.4 `net/core/sock.c:3841(lock_sock_nested)` 与 `:3871(release_sock)`

```c
void noinline lock_sock_nested(struct sock *sk, int subclass)
{
	mutex_acquire(&sk->sk_lock.dep_map, subclass, 0, _RET_IP_);
	might_sleep();
#ifdef CONFIG_64BIT
	if (sizeof(struct slock_owned) == sizeof(long)) {
		socket_lock_t tmp = { .slock = __SPIN_LOCK_UNLOCKED(tmp.slock), .owned = 1, };
		socket_lock_t old = { .slock = __SPIN_LOCK_UNLOCKED(old.slock), .owned = 0, };
		if (likely(try_cmpxchg(&sk->sk_lock.combined, &old.combined, tmp.combined)))
			return;                 /* 无竞争:一条 CMPXCHG 同时拿锁并置 owned */
	}
#endif
	spin_lock_bh(&sk->sk_lock.slock);
	if (unlikely(sock_owned_by_user_nocheck(sk)))
		__lock_sock(sk);             /* 别的进程持有:独占等待,直到 owned == 0 */
	sk->sk_lock.owned = 1;
	spin_unlock_bh(&sk->sk_lock.slock);
}

void release_sock(struct sock *sk)
{
	spin_lock_bh(&sk->sk_lock.slock);
	if (unlikely(sk->sk_backlog.tail))
		__release_sock(sk);          /* 摘下整条 backlog,逐个 sk_backlog_rcv() */
	if (sk->sk_prot->release_cb && !tcp_release_cb_cond(sk))
		sk->sk_prot->release_cb(sk);       /* TCP:处理被延迟的 ack/timer */
	sock_release_ownership(sk);         /* owned = 0 + lockdep mutex_release */
	if (unlikely(waitqueue_active(&sk->sk_lock.wq))) wake_up(&sk->sk_lock.wq);
	spin_unlock_bh(&sk->sk_lock.slock);
}
```

为什么这样写:`lock_sock` 是进程上下文最常执行的同步操作,无竞争时(绝大多数情况)只需一次原子操作,比"拿自旋锁 → 改 owned → 放自旋锁"省一对 `spin_lock_bh`;`combined` 联合体要求 `owned` 与 `slock` 恰好填满一个 `long`。`release_sock` 把 backlog 处理放在**持 slock 但 owned 仍为 1** 的窗口里进行:先在锁内把 `head/tail` 清空(之后新到的软中断看到 `owned == 1` 会继续往 backlog 里放,但不会和正在处理的链表混淆),再放锁逐个处理,处理期间允许软中断运行,每 16 个 `cond_resched()`。

### 4.5 `net/core/sock.c:489(__sock_queue_rcv_skb)`

```c
	struct sk_buff_head *list = &sk->sk_receive_queue;
	if (atomic_read(&sk->sk_rmem_alloc) >= READ_ONCE(sk->sk_rcvbuf)) {
		sk_drops_inc(sk);  trace_sock_rcvqueue_full(sk, skb);
		return -ENOMEM;                  /* socket 级接收缓冲已满 */
	}
	if (!sk_rmem_schedule(sk, skb, skb->truesize)) {
		sk_drops_inc(sk);
		return -ENOBUFS;                 /* 协议级(tcp_mem/udp_mem)记账失败 */
	}
	skb->dev = NULL;
	skb_set_owner_r(skb, sk);            /* sk_rmem_alloc += truesize, destructor = sock_rfree */
	skb_dst_force(skb);                  /* 即将离开 RCU 区,dst 必须持引用 */
	spin_lock_irqsave(&list->lock, flags);
	sock_skb_set_dropcount(sk, skb);     /* SO_RXQ_OVFL 用的 dropcount */
	__skb_queue_tail(list, skb);
	spin_unlock_irqrestore(&list->lock, flags);
	if (!sock_flag(sk, SOCK_DEAD))
		sk->sk_data_ready(sk);           /* 默认 sock_def_readable */
	return 0;
```

为什么这样写:两道限额检查分别对应两个 sysctl 体系——`sk_rcvbuf`(`SO_RCVBUF`,每 socket)与 `prot->sysctl_mem`(`tcp_mem`,每协议全局,`__sk_rmem_schedule()` 用 `sk_forward_alloc` 做预分配缓存避免每包都走全局计数)。`skb_set_owner_r()`(`include/net/sock.h:2489`)在入队**之前**设置 `sk` 与析构函数,这样任何路径 `kfree_skb()` 都会经 `sock_rfree()`(`net/core/sock.c:2814`)减账;`skb_dst_force()` 是因为入队后 skb 可能长期存活到 RCU 宽限期之后。`SOCK_DEAD` 检查避免向已 `sock_orphan()` 的 socket 调 `sk_data_ready`(此时 `sk_wq == NULL`)。

### 4.6 `net/core/sock.c:2441(sk_free)`、`:2430(__sk_free)`、`:2415(sk_destruct)`

```c
void sk_free(struct sock *sk)
{
	if (refcount_dec_and_test(&sk->sk_wmem_alloc))   /* 减掉 SK_WMEM_ALLOC_BIAS */
		__sk_free(sk);
}
static void __sk_free(struct sock *sk)
{
	if (likely(sk->sk_net_refcnt))
		sock_inuse_add(sock_net(sk), -1);
	if (unlikely(sk->sk_net_refcnt && sock_diag_has_destroy_listeners(sk)))
		sock_diag_broadcast_destroy(sk);           /* 通知 sock_diag:有人等 SOCK_DESTROY 回执 */
	else
		sk_destruct(sk);
}
void sk_destruct(struct sock *sk)
{
	bool use_call_rcu = sock_flag(sk, SOCK_RCU_FREE);
	if (rcu_access_pointer(sk->sk_reuseport_cb)) {
		reuseport_detach_sock(sk);
		use_call_rcu = true;
	}
	if (use_call_rcu)
		call_rcu(&sk->sk_rcu, __sk_destruct);       /* UDP/TCP listener:等宽限期 */
	else
		__sk_destruct(&sk->sk_rcu);
}
```

为什么这样写:`sk_refcnt` 归零(`sock_put`)后并不立刻释放——TCP 发送队列中的 skb 还引用着它(`skb->sk`),它们的 `sock_wfree()` 最后一次把 `sk_wmem_alloc` 减到 0 时才触发 `__sk_free()`。`SOCK_RCU_FREE` 的协议(TCP listener、UDP)允许无锁查找方在 RCU 读侧拿到 `sk` 后用 `refcount_inc_not_zero()` 复活,因此真正的释放必须推迟一个宽限期;`__sk_destruct()`(`net/core/sock.c:2353`)依次调用 `sk->sk_destruct()`(inet_sock_destruct 清队列与 dst)、`sk_filter_uncharge()`、`bpf_sk_storage_free()`、`put_cred/put_pid`、`put_net_track()`,最后 `sk_prot_free()`(`:2277`,`cgroup_sk_free`/`security_sk_free`/`sk_owner_put`/`kmem_cache_free`/`module_put`)。

### 4.7 `net/socket.c:2022(do_accept)` 与 `net/ipv4/af_inet.c:788(inet_accept)`

```c
	sock = sock_from_file(file);
	newsock = sock_alloc();                       /* 新的 BSD socket(inode),还没有 sk */
	newsock->type = sock->type;
	newsock->ops = ops;                           /* 继承监听 socket 的 proto_ops */
	__module_get(ops->owner);                     /* 监听 socket 已持模块引用,这里只加计数 */
	newfile = sock_alloc_file(newsock, flags, sock->sk->sk_prot_creator->name);
	err = security_socket_accept(sock, newsock);
	arg->flags |= sock->file->f_flags;
	err = ops->accept(sock, newsock, arg);        /* inet_accept */
	if (upeer_sockaddr) {
		len = ops->getname(newsock, (struct sockaddr *)&address, 2);
		err = move_addr_to_user(&address, len, upeer_sockaddr, upeer_addrlen);
	}
	return newfile;                               /* 失败:fput(newfile) → sock_close → __sock_release */
```

`__inet_accept()`(`net/ipv4/af_inet.c:762`)在 `inet_accept()`(`:788`)拿到 `sk2 = sk1->sk_prot->accept(sk1, arg)` 并 `lock_sock(sk2)` 之后执行:

```c
	if (mem_cgroup_sockets_enabled) { mem_cgroup_sk_alloc(newsk); __sk_charge(newsk, GFP_KERNEL); }
	sock_rps_record_flow(newsk);
	if (test_bit(SOCK_SUPPORT_ZC, &sock->flags))
		set_bit(SOCK_SUPPORT_ZC, &newsock->flags);
	sock_graft(newsk, newsock);                   /* sk_wq = &newsock->wq; newsock->sk = newsk */
	newsock->state = SS_CONNECTED;
```

为什么这样写:`accept` 系统调用先分配 `struct socket` + `struct file` 再去等连接(`inet_csk_accept()` 可能阻塞),这样失败时直接 `fput()` 走统一的释放路径;`sock_graft()`(`include/net/sock.h:2146`)把孤儿状态的 `newsk`(由 `sk_clone()` 创建,`sk_socket == NULL`、`sk_wq == NULL`、"嫁接")到新的 BSD socket 上,此后数据到达才能通过 `newsock->wq` 唤醒应用;`getname(..., 2)` 的 `peer = 2` 表示"即使 `TCP_SYN_SENT`/`TCP_CLOSE` 也返回对端地址",这是 `accept4` 在连接已被 RST 时仍能填地址的原因。

### 4.8 `net/core/sock.c:1338(SO_SNDBUF 分支)` 与 `:968(__sock_set_rcvbuf)`

```c
	case SO_SNDBUF:
		val = min_t(u32, val, READ_ONCE(sysctl_wmem_max));  /* 普通用户受 wmem_max 限制 */
set_sndbuf:
		val = min_t(int, val, INT_MAX / 2);                    /* 防止 *2 溢出 */
		sk->sk_userlocks |= SOCK_SNDBUF_LOCK;                  /* 协议自动调优不再改动 */
		WRITE_ONCE(sk->sk_sndbuf, max_t(int, val * 2, SOCK_MIN_SNDBUF));
		sk->sk_write_space(sk);                                /* 调大后立刻唤醒写者 */
		break;
	case SO_SNDBUFFORCE:
		if (!sockopt_capable(CAP_NET_ADMIN)) { ret = -EPERM; break; }
		if (val < 0) val = 0;
		goto set_sndbuf;                                       /* 跳过 wmem_max 夹紧 */
```

```c
static void __sock_set_rcvbuf(struct sock *sk, int val)
{
	val = min_t(int, val, INT_MAX / 2);
	sk->sk_userlocks |= SOCK_RCVBUF_LOCK;
	WRITE_ONCE(sk->sk_rcvbuf, max_t(int, val * 2, SOCK_MIN_RCVBUF));  /* 翻倍留 sk_buff 开销 */
	if (sock) {
		const struct proto_ops *ops = READ_ONCE(sock->ops);
		if (ops->set_rcvbuf)
			ops->set_rcvbuf(sk, sk->sk_rcvbuf);           /* TCP:同步接收窗口 */
	}
}
```

为什么这样写:BSD 把 `SO_RCVBUF`/`SO_SNDBUF` 当作"提示",Linux 不报错而是静默夹紧,并且**翻倍**存储——应用以为设的是净荷大小,内核实际按 truesize(含 `sk_buff` 头部与共享信息)记账,翻倍让应用大致得到它要的数据量,`getsockopt` 也返回翻倍后的值以免应用困惑。`SOCK_MIN_SNDBUF = 2 * TCP_SKB_MIN_TRUESIZE` 保证至少能构建两个 skb。`sk_userlocks` 让 `tcp_rcv_space_adjust()` 之类的自动调优知道用户已显式设置。

### 4.9 `net/ipv4/af_inet.c:898(inet_shutdown)`

```c
	how++;                                  /* SHUT_RD→1, SHUT_WR→2, SHUT_RDWR→3 */
	if ((how & ~SHUTDOWN_MASK) || !how)
		return -EINVAL;
	lock_sock(sk);
	if (sock->state == SS_CONNECTING) {
		if ((1 << sk->sk_state) & (TCPF_SYN_SENT | TCPF_SYN_RECV | TCPF_CLOSE))
			sock->state = SS_DISCONNECTING;
		else
			sock->state = SS_CONNECTED;
	}
	switch (sk->sk_state) {
	case TCP_CLOSE:
		err = -ENOTCONN;                     /* 但仍走 default:让 poll 看到 EPOLLHUP */
		fallthrough;
	default:
		WRITE_ONCE(sk->sk_shutdown, sk->sk_shutdown | how);
		if (sk->sk_prot->shutdown)
			sk->sk_prot->shutdown(sk, how);  /* TCP: tcp_shutdown 发 FIN */
		break;
	case TCP_LISTEN:
		if (!(how & RCV_SHUTDOWN))
			break;
		fallthrough;
	case TCP_SYN_SENT:
		err = sk->sk_prot->disconnect(sk, O_NONBLOCK);  /* 未完成的连接直接断开 */
		sock->state = err ? SS_DISCONNECTING : SS_UNCONNECTED;
		break;
	}
	sk->sk_state_change(sk);                 /* 唤醒 poll/read 等待者 */
	release_sock(sk);
```

为什么这样写:`SHUT_RD`/`SHUT_WR` 的值恰好加 1 后对应 `RCV_SHUTDOWN`(1)/`SEND_SHUTDOWN`(2),`sk_shutdown` 是位掩码,可以分两次 shutdown;`TCP_CLOSE` 分支返回 `-ENOTCONN` 但仍然 fallthrough 设置 `sk_shutdown`,源码注释解释这是为了让 `poll()` 对"未连接的 UDP socket"也能返回 `EPOLLHUP`(RR 的历史需求);`TCP_SYN_SENT` 时 `tcp_disconnect()`(`net/ipv4/tcp.c:3375`)会撤回已发出的 SYN 并唤醒 `connect()` 中的等待者;类似地,`__inet_stream_connect()` 遇到 `connect(AF_UNSPEC)` 断开时 `sk_disconnects++`,让 `sk_wait_event` 的等待者得到 `-EPIPE`。

### 4.10 `net/socket.c:2364(do_sock_setsockopt)`

```c
	if (optlen < 0) return -EINVAL;
	err = security_socket_setsockopt(sock, level, optname);
	if (!compat)
		err = BPF_CGROUP_RUN_PROG_SETSOCKOPT(sock->sk, &level, &optname,
						     optval, &optlen, &kernel_optval);
	if (err < 0) goto out_put;
	if (err > 0) { err = 0; goto out_put; }        /* 1:BPF 程序已自行处理 */
	if (kernel_optval) optval = KERNEL_SOCKPTR(kernel_optval);  /* BPF 改写了参数 */
	ops = READ_ONCE(sock->ops);
	if (level == SOL_SOCKET && !sock_use_custom_sol_socket(sock))
		err = sock_setsockopt(sock, level, optname, optval, optlen);    /* 通用层 */
	else if (unlikely(!ops->setsockopt))
		err = -EOPNOTSUPP;
	else
		err = ops->setsockopt(sock, level, optname, optval, optlen);    /* 协议层 */
	kfree(kernel_optval);
```

为什么这样写:`sockptr_t` 让同一份代码同时服务 `__sys_setsockopt()`(`USER_SOCKPTR`)与内核调用者(`KERNEL_SOCKPTR`),`copy_from_sockptr()` 按位标记选择 `copy_from_user()` 或 `memcpy()`;cgroup BPF 钩子(`Documentation/bpf/prog_cgroup_sockopt.rst`)可以改写 `optval/optlen` 甚至直接返回"已处理",所以它必须排在通用层之前,并且通用层/协议层都不得缓存 `optval` 指针。`SOCK_CUSTOM_SOCKOPT` 让 AF_UNIX 等自己接管 `SOL_SOCKET`,避免通用层与族层对同一选项做两遍处理。

### 4.11 `net/ipv4/af_inet.c:478(__inet_bind)`

```c
	tb_id = l3mdev_fib_table_by_index(net, sk->sk_bound_dev_if) ? : tb_id;
	chk_addr_ret = inet_addr_type_table(net, addr->sin_addr.s_addr, tb_id);
	err = -EADDRNOTAVAIL;
	if (!inet_addr_valid_or_nonlocal(net, inet, addr->sin_addr.s_addr, chk_addr_ret))
		goto out;                       /* 非 local/mcast/bcast 且未开 nonlocal_bind/IP_FREEBIND */
	snum = ntohs(addr->sin_port);
	err = -EACCES;
	if (!(flags & BIND_NO_CAP_NET_BIND_SERVICE) && snum &&
	    inet_port_requires_bind_service(net, snum) &&
	    !ns_capable(net->user_ns, CAP_NET_BIND_SERVICE))
		goto out;                       /* 端口 < net.ipv4.ip_unprivileged_port_start */
	if (flags & BIND_WITH_LOCK) lock_sock(sk);
	err = -EINVAL;
	if (sk->sk_state != TCP_CLOSE || inet->inet_num)
		goto out_release_sock;          /* 重复 bind 或已连接 */
	inet->inet_rcv_saddr = inet->inet_saddr = addr->sin_addr.s_addr;
	if (chk_addr_ret == RTN_MULTICAST || chk_addr_ret == RTN_BROADCAST)
		inet->inet_saddr = 0;           /* 发送源地址由路由决定 */
	if (snum || !(inet_test_bit(BIND_ADDRESS_NO_PORT, sk) ||
		      (flags & BIND_FORCE_ADDRESS_NO_PORT))) {
		err = sk->sk_prot->get_port(sk, snum);    /* TCP: inet_csk_get_port; UDP: udp_v4_get_port */
		if (err) { inet->inet_saddr = inet->inet_rcv_saddr = 0; goto out_release_sock; }
		/* ... 非 BPF 发起时跑 BPF_CGROUP_RUN_PROG_INET4_POST_BIND,失败则 put_port ... */
	}
	if (inet->inet_rcv_saddr) sk->sk_userlocks |= SOCK_BINDADDR_LOCK;
	if (snum)                sk->sk_userlocks |= SOCK_BINDPORT_LOCK;
	inet->inet_sport = htons(inet->inet_num);
	inet->inet_daddr = 0;  inet->inet_dport = 0;
	sk_dst_reset(sk);
```

为什么这样写:`inet_can_nonlocal_bind()`(`include/net/inet_sock.h:433`)把三个开关(`net.ipv4.ip_nonlocal_bind`、`IP_FREEBIND`、`IP_TRANSPARENT`)收口成一个判断;地址类型查询先看 `sk_bound_dev_if` 所在 l3sdev 的路由表,支持 VRF;`BIND_ADDRESS_NO_PORT`(`IP_BIND_ADDRESS_NO_PORT`)让 `bind(fd, addr, 0)` 只绑地址不占端口,端口推迟到 `connect()` 时分配,客户端从而可以在每次连接时得到新的临时端口(配合 `tcp_tw_reuse` 避开 TIME_WAIT 对固定源端口的限制);`BIND_WITH_LOCK`/`BIND_FROM_BPF`/`BIND_FORCE_ADDRESS_NO_PORT`/`BIND_NO_CAP_NET_BIND_SERVICE` 由 `bpf_bind()`(`net/core/filter.c:6310`)组合使用,BPF 程序运行时已持有 socket 锁,故不能重复加锁。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_NET` | `net/Kconfig:6` | 没有它整个网络栈不存在;`net/socket.c`、`net/core/sock.c` 始终编译(`obj-y`) |
| `CONFIG_INET` | `net/Kconfig:113` | 是否有 AF_INET:`inet_init`、`inetsw_array`、`/proc/net/sockstat`、`/proc/net/protocols` 中的 TCP/UDP/RAW/PING 行 |
| `CONFIG_UNIX` | `net/unix/Kconfig:6` | AF_UNIX,本文仅作对照(`SOCK_CUSTOM_SOCKOPT` 的使用者) |
| `CONFIG_COMPAT` | `arch/x86/Kconfig:3125`(各架构各自定义) | `proto_ops.compat_ioctl`、`struct proto.compat_ioctl`、`net/compat.c`(32 位 `msghdr`/`cmsghdr` 转换)、`MSG_CMSG_COMPAT` 路径 |
| `CONFIG_SECURITY_NETWORK` | `security/Kconfig:99` | `security_socket_*()`、`security_sk_alloc()`、`security_sock_graft()` 是否为空实现;`sk->sk_security` 字段(`CONFIG_SECURITY`) |
| `CONFIG_BPF_SYSCALL` | `kernel/bpf/Kconfig:27` | `SO_ATTACH_BPF`、`SO_ATTACH_REUSEPORT_EBPF`、`sk->sk_bpf_storage`、`proto.psock_update_sk_prot`;cgroup 钩子另需 `CONFIG_CGROUP_BPF`(`init/Kconfig:1369`) |
| `CONFIG_SOCK_CGROUP_DATA` | `init/Kconfig:1408` | `sk->sk_cgrp_data` 的 classid/prioidx 用途(net_cls/net_prio),`CONFIG_CGROUP_NET_CLASSID`/`CONFIG_CGROUP_NET_PRIO` 选中它 |
| `CONFIG_NET_NS` | `init/Kconfig:1473` | `possible_net_t` 是否为真指针、`sk_net_refcnt`/`get_net_track()`、`net_families` 之外的每 netns sysctl |
| `CONFIG_NET_RX_BUSY_POLL` | `net/Kconfig:349` | `sk_ll_usec`/`sk_napi_id`/`sk_busy_poll_budget` 字段与 `SO_BUSY_POLL`/`SO_INCOMING_NAPI_ID` 选项 |
| `CONFIG_SOCK_RX_QUEUE_MAPPING` / `CONFIG_SOCK_VALIDATE_XMIT` | `net/Kconfig:321`/`:468` | `skc_rx_queue_mapping` 字段 / `sk_validate_xmit_skb` 回调 |
| `CONFIG_PROC_FS` | `fs/proc/Kconfig:2` | `/proc/net/protocols`、`/proc/net/sockstat`、`/proc/<pid>/fd/*`、`proto.inuse_idx` |
| `CONFIG_SYSCTL` | `fs/proc/Kconfig:83` | `net.core.*` sysctl 节点 |
| `CONFIG_MODULES` | `kernel/module/Kconfig:2` | `request_module("net-pf-%d")`、`try_module_get()`、`pf->owner` |
| `CONFIG_MEMCG` | `init/Kconfig:1090` | `sk->sk_memcg` 与 socket 内存 cgroup 记账(`mem_cgroup_sk_*`) |

### 5.2 sysctl(`net.core.*`,`net/core/sysctl_net_core.c`)

| 节点 | 默认 | 影响点 |
| ---- | ---- | ------ |
| `net.core.rmem_default` / `wmem_default` | `SK_RMEM_DEFAULT`/`SK_WMEM_DEFAULT`(`include/net/sock.h:3089`,= `SKB_TRUESIZE(256) * 256`,约 200 KB+) | `sock_init_data_uid()` 中 `sk_rcvbuf`/`sk_sndbuf` 初值;TCP 随后在 `tcp_init_sock()` 改用 `tcp_rmem[1]`/`tcp_wmem[1]` |
| `net.core.rmem_max` / `wmem_max` | 4 MiB(`net/core/sock.c:285`) | `SO_RCVBUF`/`SO_SNDBUF` 上限;`SO_*FORCE` 不受限;非 init netns 中只读 |
| `net.core.somaxconn` | 4096 | `__sys_listen_socket()` 夹紧 `backlog`,再写入 `sk_max_ack_backlog` |
| `net.core.busy_read` / `busy_poll` | 0 | 新 socket 的 `sk_ll_usec` 初值 / `sk_busy_loop()` 全局预算 |
| `net.core.txrehash` | 启用 | `inet_create()` 中 `sk->sk_txrehash` 初值,决定 `sk_rethink_txhash()` 是否重算 `sk_txhash` |
| `net.core.bypass_prot_mem` | 0 | `sk_alloc()` 中置 `sk_bypass_prot_mem`,跳过 `prot->sysctl_mem` 记账 |
| `net.ipv4.ip_nonlocal_bind` / `ip_unprivileged_port_start` | 0 / 1024 | `__inet_bind()` 的地址与端口权限(`net/ipv4/sysctl_net_ipv4.c`) |

### 5.3 `/proc` 与 fd 链接

| 节点 | 内容 |
| ---- | ---- |
| `/proc/net/sockstat` | `sockstat_seq_show()`(`net/ipv4/proc.c:51`):`sockets: used N`(`sock_inuse_get()`,所有族的用户 socket 计数)、`TCP: inuse N orphan N tw N alloc N mem N`、`UDP:`、`RAW:`、`FRAG:` |
| `/proc/net/protocols` | `proto_seq_show()`(`net/core/sock.c:4432`):每行 `protocol size sockets memory press maxhdr slab module cl co di ac io in de sh ss gs se re bi br ha uh gp em`,后 19 列是 `struct proto` 各回调是否实现(`proto_seq_printf()`) |
| `/proc/<pid>/fd/<n>` | `readlink` 显示 `socket:[inode号]`(`sockfs_dname()`);`fdinfo/<n>` 调 `ops->show_fdinfo`(目前只有 AF_UNIX 的 `unix_show_fdinfo` 实现,TCP 的队列信息仍要通过 `ss`/`/proc/net/tcp`) |
| `/proc/sys/net/core/*` | §5.2 |

## 6. 与其他模块的交互

- **协议栈总览与分层**:socket 层在整个协议栈中的位置见 [00-net-overview.md](./00-net-overview.md);IP 层输入路径(`ip_rcv` → `ip_local_deliver` → `inet_protos[]` 分发到 `tcp_v4_rcv`/`udp_rcv`)与输出路径(`inet_sendmsg` 之下的 `ip_make_skb`/`ip_output`)见 [06-net-ip.md](./06-net-ip.md)。
- **sk_buff 与内存记账**:`sock_queue_rcv_skb()`/`skb_set_owner_r()`/`sock_wfree()` 与 `sk_rmem_alloc`/`sk_wmem_alloc` 的关系见 [01-net-skbuff.md](./01-net-skbuff.md);`sk_prot_alloc()` 的 slab 来自 SLUB,见 [../memory/13-mm-slub.md](../memory/13-mm-slub.md)。
- **设备层与软中断**:软中断中调用 `__sk_receive_skb()`/`sk_add_backlog()` 的入口(`netif_receive_skb` → `ip_rcv_core` …)以及 `sk_busy_loop()` 依赖的 NAPI 见 [03-net-tx-rx.md](./03-net-tx-rx.md)、[02-net-device.md](./02-net-device.md)、[../interrupt/08-softirq.md](../interrupt/08-softirq.md)。
- **TCP / UDP / RAW / ping**:`tcp_prot`、`udp_prot`、`raw_prot`、`ping_prot` 的内部实现(`inet_csk_accept`、`tcp_sendmsg`、`udp_sendmsg`、hash 表、端口选择)见 [09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md);拥塞控制对 `sk_sndbuf`/`sk_pacing_rate` 的使用见 [10-net-tcp-cong.md](./10-net-tcp-cong.md)。
- **netlink 与 rtnetlink**:`AF_NETLINK` 同样通过 `sock_register(&netlink_family_ops)` 接入本层,内核 socket 用 `sock_create_kern()`;`ss` 工具通过 sock_diag(`SOCK_DIAG_BY_FAMILY`)读取 `struct sock`,见 [05-net-netlink.md](./05-net-netlink.md)。
- **netfilter / XDP**:netfilter 在 IP 层的钩子与本层无关,但 `SO_ATTACH_FILTER`/`SO_ATTACH_BPF` 附加的过滤器在 `__sock_queue_rcv_skb()` 之前执行;XDP 在驱动层更早,见 [13-net-netfilter.md](./13-net-netfilter.md)、[14-net-xdp.md](./14-net-xdp.md)。
- **系统调用与用户/内核边界**:`CLASS(fd, f)`、`copy_from_user`/`sockptr_t`、`in_compat_syscall()` 见 [../syscall/10-syscall.md](../syscall/10-syscall.md)、[../syscall/09-user-kernel.md](../syscall/09-user-kernel.md)。
- **VFS**:`sock_alloc_file()`/`alloc_file_pseudo()`、`socket_file_ops`、`stream_open()`、`fput()` → `sock_close()` 见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md);`read_iter`/`write_iter`/`iov_iter` 与 `import_iovec()` 见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **同步原语**:等待队列(`wq_has_sleeper()` 的内存屏障语义、`wait_woken()`、`wake_up_interruptible_sync_poll()`)见 [../sync/49-wait-queue.md](../sync/49-wait-queue.md);`sk_callback_lock` 的 `rwlock_t` 与 `socket_lock_t` 的"spinlock + owned"设计见 [../sync/51-rwlock-rwsem.md](../sync/51-rwlock-rwsem.md)、[../sync/19-lock.md](../sync/19-lock.md);`sock_orphan()` 后通过 RCU 访问 `sk_wq`、`SLAB_TYPESAFE_BY_RCU` 的 slab 见 [../sync/20-rcu.md](../sync/20-rcu.md)。
- **信号**:`sk_wake_async()` → `kill_fasync()` 发 `SIGIO`/`SIGURG`,`sk_wait_event()` 被 `signal_pending()` 打断返回 `-ERESTARTSYS`,见 [../process/58-signal.md](../process/58-signal.md)。
- **命名空间**:`sock_create()` 用 `current->nsproxy->net_ns`,`sock_net_set()`、`get_net_track()`/`put_net_track()` 与 kernel socket 的被动计数,见 [../process/59-namespace.md](../process/59-namespace.md)。
- **cgroup / BPF**:`sk_cgrp_data`、`BPF_CGROUP_RUN_PROG_INET_SOCK/BIND/CONNECT/GETSOCKOPT/SETSOCKOPT` 钩子、`sk_reuseport_cb`、`sk_bpf_storage`;sockmap/skmsg 会替换 `sk_data_ready`/`sk_write_space` 并通过 `proto.psock_update_sk_prot` 换 `sk_prot`(本文不展开)。
- **io_uring / splice**:`socket_file_ops.uring_cmd = io_uring_cmd_sock`(`io_uring/cmd_net.c:180`)、`splice_to_socket()`(`fs/splice.c:798`)、`ops->splice_read`(TCP `tcp_splice_read`)复用 `sock_sendmsg`/`read_sock` 接口。

## 7. 参考资料

- `Documentation/networking/net_cachelines/index.rst`、`Documentation/networking/net_cachelines/inet_sock.rst`、`Documentation/networking/net_cachelines/inet_connection_sock.rst` —— `struct sock`/`inet_sock`/`inet_connection_sock` 的缓存行布局说明(对应 `__cacheline_group_*`)
- `Documentation/admin-guide/sysctl/net.rst` —— `net.core.rmem_max`/`wmem_max`/`somaxconn`/`busy_poll` 等 sysctl 说明
- `Documentation/networking/ip-sysctl.rst` —— `ip_nonlocal_bind`、`ip_unprivileged_port_start`
- `Documentation/networking/timestamping.rst` —— `SO_TIMESTAMPING`、`SO_TXTIME` 与 `sock_gettstamp` ioctl
- `Documentation/networking/msg_zerocopy.rst` —— `SO_ZEROCOPY`/`MSG_ZEROCOPY` 的用户态契约
- `Documentation/networking/filter.rst`、`Documentation/bpf/prog_cgroup_sockopt.rst`、`Documentation/bpf/map_sockmap.rst` —— socket 过滤器、cgroup setsockopt/getsockopt 钩子、sockmap
- `Documentation/networking/proc_net_tcp.rst`、`Documentation/networking/scaling.rst` —— `/proc/net/tcp` 字段与 RPS/aRFS(与 `sk_rxhash`/`sk_incoming_cpu` 相关)
- `Documentation/networking/skbuff.rst` —— sk_buff 与 socket 记账(`skb->sk`/`destructor`)
- `Documentation/core-api/netlink.rst` —— 内核开发者使用 `sock_create_kern()`/`kernel_sendmsg()` 的例子
- 相关文档(本系列):[00-net-overview.md](./00-net-overview.md) —— 协议栈整体架构;[01-net-skbuff.md](./01-net-skbuff.md) —— `skb_set_owner_*` 与内存记账;[05-net-netlink.md](./05-net-netlink.md) —— netlink 作为协议族的使用者;[06-net-ip.md](./06-net-ip.md) —— `inet_protos[]` 的输入侧分发;[09-net-tcp.md](./09-net-tcp.md) —— `tcp_prot` 与 `tcp_close`;[11-net-udp.md](./11-net-udp.md) —— `udp_prot`/`raw_prot`/`ping_prot`;[13-net-netfilter.md](./13-net-netfilter.md)、[14-net-xdp.md](./14-net-xdp.md) —— 过滤与 XDP
- 其他目录:[../syscall/10-syscall.md](../syscall/10-syscall.md) —— 系统调用路径;[../vfs/17-vfs-file.md](../vfs/17-vfs-file.md) —— `struct file` 与 `alloc_file_pseudo()`;[../sync/49-wait-queue.md](../sync/49-wait-queue.md) —— 等待队列;[../sync/20-rcu.md](../sync/20-rcu.md) —— RCU 与 `SLAB_TYPESAFE_BY_RCU`;[../process/58-signal.md](../process/58-signal.md) —— `SIGIO`/`SIGURG`
