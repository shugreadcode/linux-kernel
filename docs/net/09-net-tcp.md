# 09 TCP:连接管理与数据收发

> **对应源码**:`net/ipv4/tcp.c`、`net/ipv4/tcp_input.c`、`net/ipv4/tcp_output.c`、`net/ipv4/tcp_timer.c`、`net/ipv4/tcp_ipv4.c`、`net/ipv4/tcp_minisocks.c`、`net/ipv4/inet_connection_sock.c`、`net/ipv4/inet_hashtables.c`、`net/ipv4/inet_timewait_sock.c`、`include/linux/tcp.h`、`include/net/tcp.h`、`include/net/inet_connection_sock.h`、`include/net/inet_timewait_sock.h`、`include/net/tcp_states.h`
> **内核版本**:v7.3.9

## 1. 概述

TCP(Transmission Control Protocol,传输控制协议)在 IP 的"尽力而为"数据报服务之上提供**可靠、有序、全双工的字节流**。本篇讲四条主线:**连接**(`connect()`/`listen()`/`accept()`/`close()` 与 11 个状态之间的迁移)、**收包**(`tcp_v4_rcv()` → `sk_receive_queue`)、**发包**(`tcp_sendmsg()` → IP 层)与**定时器**(重传、延迟 ACK、保活)。状态拆成四层嵌套 `struct sock` → `inet_sock` → `inet_connection_sock` → `tcp_sock`,访问靠 `inet_sk()`/`inet_csk()`/`tcp_sk()` 做 `container_of` 转换。**拥塞控制与丢包恢复的算法细节**见 [10-net-tcp-cong.md](./10-net-tcp-cong.md),本篇只说明交接点 `tcp_ack()` → `tcp_cong_control()`。

两个必须先记住的事实:(1) **v7.3.9 中重传队列 `sk->tcp_rtx_queue` 与乱序队列 `tp->out_of_order_queue` 都是红黑树**,而 `sk->sk_write_queue` 仍是双向链表;(2) **`tcp_sock` 里没有 `snd_wl2`**——RFC793 的 SND.WL2 由 `snd_wl1` + `snd_wnd` + `tcp_may_update_window()` 表达(该函数只比较 `ack`/`ack_seq`/`nwin`,见 `net/ipv4/tcp_input.c:3891`)。同理,`tcp_tasklet_func()`、`do_tcp_sendpages()`、`__inet_hash_nolisten()`、`inet_csk_delete_keepalive_timer()`、`tcp_rcv_nxt32_update()`、`tcp_rcvspace_adjust()`、`tcp_incr_quickack_mode()`、`tcp_rcv_wnd_update()` 在 v7.3.9 中都不存在,下文逐个给出实际替代。

```mermaid
flowchart TD
    subgraph SOCK["socket 层 (04-net-socket.md)"]
        A1["tcp_sendmsg / tcp_recvmsg"]
        A2["tcp_setsockopt / tcp_getsockopt / tcp_poll / tcp_ioctl"]
        A3["tcp_close / tcp_shutdown / tcp_disconnect"]
    end
    subgraph TX["发送"]
        T1["tcp_sendmsg_locked<br/>拷贝数据到 write_queue"] --> T2["tcp_push / __tcp_push_pending_frames"]
        T2 --> T3["tcp_write_xmit<br/>Nagle/cwnd/rwnd/TSQ 判定"]
        T3 --> T4["__tcp_transmit_skb<br/>构头 + 窗口 + 选项"]
        T4 --> T5["icsk_af_ops->queue_xmit<br/>= ip_queue_xmit (06-net-ip.md)"]
    end
    subgraph RX["接收 (软中断)"]
        R1["ip_protocol_deliver_rcu<br/>→ inet_protos(IPPROTO_TCP)"] --> R2["tcp_v4_rcv<br/>查散列表 / csum / 过滤"]
        R2 --> R3["tcp_v4_do_rcv"]
        R3 --> R4["tcp_rcv_established<br/>(快路径 + 慢路径)"]
        R3 --> R5["tcp_rcv_state_process<br/>(非 ESTABLISHED 状态机)"]
        R4 --> R6["tcp_data_queue → tcp_queue_rcv"]
        R5 --> R6
        R6 --> R7["sk_receive_queue + tcp_data_ready()"]
    end
    subgraph TIMER["定时器"]
        M1["tcp_write_timer<br/>→ tcp_retransmit_timer / tcp_probe_timer"]
        M2["tcp_delack_timer<br/>→ tcp_delack_timer_handler"]
        M3["tcp_keepalive_timer"]
    end
    A1 --> T1
    R7 --> A1
    T3 -.重置.-> M1
    R4 -.调度.-> M2
```

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: connect()/tcp_connect
    CLOSED --> LISTEN: listen()
    LISTEN --> SYN_RECV: SYN → tcp_conn_request
    SYN_SENT --> ESTABLISHED: SYN+ACK → tcp_rcv_synsent_state_process
    SYN_RECV --> ESTABLISHED: ACK → tcp_check_req
    ESTABLISHED --> FIN_WAIT1: close()/tcp_send_fin
    ESTABLISHED --> CLOSE_WAIT: 收到 FIN → tcp_fin
    FIN_WAIT1 --> FIN_WAIT2: 自己的 FIN 被确认
    FIN_WAIT1 --> CLOSING: 同时关闭
    FIN_WAIT2 --> TIME_WAIT: 收到对端 FIN → tcp_time_wait
    CLOSE_WAIT --> LAST_ACK: close()
    CLOSING --> TIME_WAIT: 自己的 FIN 被确认
    LAST_ACK --> CLOSED: 自己的 FIN 被确认
    TIME_WAIT --> CLOSED: 2*MSL 超时 / 收到 RST
```

## 2. 关键数据结构

### 2.1 四层嵌套与 `struct tcp_sock`

`include/linux/tcp.h:200(struct tcp_sock)`(节选,按源码顺序)

```c
struct tcp_sock {
	struct inet_connection_sock	inet_conn;   /* → icsk_inet.sk 即 struct sock */

	u32	max_window, rcv_ssthresh, reordering, notsent_lowat;
	u32	snd_wnd;         /* 对端通告的窗口(已按 snd_wscale 左移) */
	u32	mss_cache, snd_cwnd, lost_out, sacked_out;
	u16	tcp_header_len;  /* 要发送的 TCP 头长度 */
	u32	copied_seq;      /* 尚未读完的数据头 */
	u32	snd_wl1;         /* 上次窗口更新对应的 seq */
	u32	retrans_out, snd_ssthresh;
	u16	advmss, urg_data;
	struct rb_root	out_of_order_queue;   /* 乱序段 */
	u32	write_seq, pushed_seq, snd_sml;   /* 缓冲尾 / 上次 push / 最近小包尾 */
	u32	rtt_seq, mdev_us;
	struct sk_buff *highest_sack;
	u32	rcv_nxt;         /* 期望接收的下一个序号 */
	u32	snd_nxt;         /* 下一个要发送的序号 */
	u32	snd_una;         /* 最早未被确认的序号 */
	u32	window_clamp;    /* 通告窗口上限 */
	u32	srtt_us;         /* 平滑 RTT,<<3,微秒 */
	u32	packets_out;     /* 在网报文数 */
	u32	snd_up;          /* 紧急指针 */
	u32	rcv_wnd, rcv_wup, rcv_mwnd_seq;    /* 通告窗口 / 更新点 / 最大窗口序号 */
	/* ... rx_opt / rcv_rtt_est / rcvq_space / snd_cwnd_cnt / snd_cwnd_clamp /
	     urg_seq / keepalive_* / linger2 / pacing_timer / rack ... */
};
```

**为什么嵌套而不是平铺**:上层结构把下层作为**第一个成员**,`container_of` 退化为指针转换,零开销;同时让"INET 通用部分"(`inet_sock`)与"面向连接的 INET 部分"(`inet_connection_sock`,SCTP/DCCP 也用)可以独立复用。

`include/net/inet_connection_sock.h:81(inet_connection_sock)` 是状态机的"机械部分":

| 字段 | 含义 |
| ---- | ---- |
| `icsk_inet` | 内嵌的 `struct inet_sock`,再内嵌 `struct sock` |
| `icsk_accept_queue` | 监听套接字的 accept 队列(`struct request_sock_queue`),`rskq_lock` 保护 |
| `icsk_bind_hash` / `icsk_bind2_hash` | 指向 `inet_bind_bucket` / `inet_bind2_bucket`(见 §3.2) |
| `icsk_delack_timer` / `icsk_keepalive_timer` | 延迟 ACK 与保活定时器(后者与 mptcp 定时器 union) |
| `icsk_rto` / `icsk_rto_min` / `icsk_rto_max` / `icsk_delack_max` | 重传超时及其上下限、延迟 ACK 上限 |
| `icsk_pmtu_cookie` / `unhashed_state` | 最近一次看到的 PMTU(由 ICMP 或 `tcp_v4_mtu_reduced()` 更新)/ 被 `inet_unhash()` 摘链前的状态 |
| `icsk_ca_ops` / `icsk_af_ops` / `icsk_sync_mss` | 拥塞控制回调表 / 地址族回调表(IPv4 为 `ipv4_specific`)/ 同步 MSS 的回调 |
| `icsk_ulp_ops` / `icsk_ulp_data` | ULP(Upper Layer Protocol,如 TLS offload)钩子 |
| `icsk_ca_state` 等 5 个位域 | 拥塞状态机状态、是否已初始化 CA、是否由 setsockopt/dst 锁定 |
| `icsk_retransmits` / `icsk_backoff` / `icsk_syn_retries` / `icsk_probes_out` | 未恢复的 RTO 次数 / 指数退避次数 / SYN 重试上限 / 未应答零窗口探测数 |
| `icsk_pending` | 已排定的定时器事件(`ICSK_TIME_*`) |
| `icsk_ext_hdr_len` / `icsk_user_timeout` | IP 选项长度 / `TCP_USER_TIMEOUT` |
| `icsk_ack` / `icsk_mtup` / `icsk_probes_tstamp` | 延迟 ACK 控制块(见下)/ MTU 探测区间与当前探测 / 探测时间戳(被非零窗口 ACK 清零) |
| `icsk_ca_priv[]` | 拥塞控制算法的私有存储(104 字节) |

`icsk_ack` 与两组常量决定了定时器行为:

```c
	struct {
		__u8		  pending;	 /* ACK is pending */
		__u8		  quick;	 /* Scheduled number of quick acks */
		__u8		  pingpong;	 /* The session is interactive */
		__u8		  retry;	 /* Number of attempts */
		__u32		  ato:ATO_BITS,	 /* Predicted tick of soft clock */
				  lrcv_flowlabel:20, dst_quick_ack:1, unused:3;
		__u32		  lrcvtime;	 /* 最后收到数据包的时间戳 */
		__u16		  last_seg_size, rcv_mss;
	} icsk_ack;
```

`ICSK_TIME_RETRANS`/`DACK`/`PROBE0`/`LOSS_PROBE`/`REO_TIMEOUT` 是 `icsk_pending` 的取值(`include/net/inet_connection_sock.h:146` 起);`ICSK_ACK_SCHED`/`TIMER`/`PUSHED`/`PUSHED2`/`NOW`/`NOMEM` 是 `icsk_ack.pending` 的位(`include/net/inet_connection_sock.h:165` 起)。**两个"pending"不要混淆**:`icsk_pending` 决定重传定时器到期时做什么,`icsk_ack.pending` 决定要不要发 ACK、是否已排定延迟 ACK 定时器。

### 2.2 发送/接收窗口的核心字段

| RFC793 变量 | `tcp_sock` 字段 | 说明 |
| ----------- | --------------- | ---- |
| SND.UNA | `snd_una` | 最早未确认序号;`tcp_wnd_end()` = `snd_una + snd_wnd` 是发送窗口右边界 |
| SND.NXT | `snd_nxt` | 下一个要写的序号;`snd_nxt - snd_una` 即 `SIOCOUTQ` |
| SND.WND | `snd_wnd` | 对端通告的窗口 |
| SND.WL1 | `snd_wl1` | 上次窗口更新所用 ACK 的序号;`tcp_may_update_window()` 用它防止旧 ACK 回退窗口 |
| (SND.WL2) | **v7.3.9 中无 `snd_wl2`** | 已并入 `tcp_may_update_window()` |
| SND.UP | `snd_up` | 紧急指针,`tcp_mark_urg()` 在 `MSG_OOB` 时置为 `write_seq` |
| RCV.NXT | `rcv_nxt` | 期望收到的下一个序号;由 `tcp_rcv_nxt_update()` 推进 |
| RCV.WND | `rcv_wnd` | 当前通告窗口;`tcp_receive_window()` = `rcv_wup + rcv_wnd - rcv_nxt` |
| (RCV.WUP) | `rcv_wup` | 上次发窗口更新时的 `rcv_nxt`,防窗口收缩 |
| 接收窗口上限 | `rcv_ssthresh` | `tcp_adjust_rcv_ssthresh()` 在内存压力下收紧 |
| 通告上限 | `window_clamp` | `TCP_WINDOW_CLAMP`;`__tcp_select_window()` 用它截断 `full_space` |
| 应用读指针 | `copied_seq` | `tcp_recvmsg_locked()` 已拷给用户的字节;`rcv_nxt - copied_seq` 即 `SIOCINQ` |
| 发送缓冲尾 | `write_seq` | 应用已写入但未必发出的尾序号;`write_seq - snd_nxt` 即 notsent 字节 |

**为什么 `rcv_wup` 与 `rcv_wnd` 分开存**:TCP 头里的 `window` 是"相对 `rcv_nxt` 的量",而通告窗口是"绝对量"。用 `rcv_wup` 记录"上次通告时的 `rcv_nxt`",`tcp_receive_window()` 才能算出**当前仍然有效**的窗口,`tcp_select_window()` 也才能在需要时拒绝缩小。

### 2.3 `struct tcp_skb_cb`、`tcp_request_sock`、TIME_WAIT

`include/net/tcp.h:1113(tcp_skb_cb)`,通过 `TCP_SKB_CB(skb)`(`include/net/tcp.h:1163`)访问:

```c
struct tcp_skb_cb {
	__u32		seq;		/* 起始序号 */
	__u32		end_seq;	/* SEQ + FIN + SYN + datalen */
	union {
		u32	tcp_tw_isn;	/* 仅输入路径:由 TIME-WAIT 选出的 ISN */
		struct { u16 tcp_gso_segs; u16 tcp_gso_size; };  /* 仅发送队列 */
	};
	__u16		tcp_flags;	/* TCP 头标志 */
	__u8		sacked;		/* SACK 状态位 */
	__u8		ip_dsfield;	/* IPv4 tos / IPv6 dsfield */
	__u32		ack_seq;	/* 被确认的序号 */
	union {
		struct { /* ... */ } tx;	/* 仅发送 skb */
		union {
			struct inet_skb_parm	h4;
			struct inet6_skb_parm	h6;
		} header;	/* 仅入包 */
	};
};
```

`tcp_tw_isn` 与 `tcp_gso_segs/size` 共用 union:同一个 skb 不会既是入包又是待发包,省 4 字节。`tcp_v4_fill_cb()`(`net/ipv4/tcp_ipv4.c:2055`)用 `memmove()` 把 IP 层的 `IPCB(skb)` 搬到 `TCP_SKB_CB(skb)->header.h4`,所以 TCP 自己的 `seq`/`end_seq` 覆盖了 `skb->cb` 开头——这正是 `tcp_v4_iif()`/`tcp_v4_sdif()` 必须走 `TCP_SKB_CB(skb)->header.h4` 的原因。

`include/linux/tcp.h:150(tcp_request_sock)` 是半连接:`req`(内嵌 `inet_request_sock`)、`af_specific`、`snt_synack`、`tfo_listener`、`txhash`、`rcv_isn`、**`snt_isn`**(我们选的 ISN)、`ts_off`、`snt_tsval_first/last`、`rcv_nxt`、`syn_tos`。`tcp_rsk(req)->snt_isn` 在建子套接字时用来初始化 `snd_una`/`snd_nxt`。`TCP_NEW_SYN_RECV` 状态的 `sk` 其实就是 `req_to_sk(req)`,所以 `tcp_v4_rcv()` 要先换回 listener。

`include/net/inet_timewait_sock.h:33(inet_timewait_sock)`:

```c
struct inet_timewait_sock {
	struct sock_common	__tw_common;   /* 与 struct sock 共用前缀 */
#define tw_state		__tw_common.skc_state
#define tw_node			__tw_common.skc_nulls_node
#define tw_hash			__tw_common.skc_hash
#define tw_dr			__tw_common.skc_tw_dr   /* 指回 inet_timewait_death_row */
	__u32			tw_mark;
	unsigned char		tw_substate;   /* TCP_TIME_WAIT 或 TCP_FIN_WAIT2 */
	unsigned char		tw_rcv_wscale;
	__be16			tw_sport;
	unsigned int		tw_transparent:1, tw_flowlabel:20, tw_usec_ts:1,
				tw_connect_bind:1, tw_pad:1, tw_tos:8;
	u32			tw_txhash, tw_priority, tw_entry_stamp;
	struct timer_list	tw_timer;      /* 每个 tw 一个定时器 */
	struct inet_bind_bucket	*tw_tb;
	struct inet_bind2_bucket *tw_tb2;
};
```

`struct tcp_timewait_sock`(`include/linux/tcp.h:575`)在其后追加 `tw_rcv_wnd`、`tw_ts_offset`、`tw_ts_recent`、`tw_last_oow_ack_time`、`tw_ts_recent_stamp`、`tw_tx_delay`,以及可选的 `tw_md5_key`/`ao_info`;`tw_rcv_nxt`/`tw_snd_nxt` 是宏,映射到 `__tw_common.skc_tw_rcv_nxt`/`skc_tw_snd_nxt`(放在 `sock_common` 里,以便无锁读)。

**为什么 TIME_WAIT 用缩小版结构**:高负载服务器上 TIME_WAIT 数量远超 ESTABLISHED,完整 `tcp_sock` 有几百字节;`inet_timewait_sock` 只有 `sock_common` + 少量字段,且回应 ACK 不需要拥塞状态。`tw_timer` 是**每 socket 一个**的 `timer_list`(v7.3.9 已不再用早期内核的 `tcp_death_row` slot 轮转数组),`inet_twsk_alloc()` 里 `timer_setup(&tw->tw_timer, tw_timer_handler, 0)`。

### 2.4 散列表、状态与延迟标志

`include/net/inet_hashtables.h:149(inet_hashinfo)`

| 字段 | 含义 |
| ---- | ---- |
| `ehash` / `ehash_mask` / `ehash_locks` / `ehash_locks_mask` | established 哈希表(nulls 链表 + 每桶自旋锁),存四元组完整的套接字 |
| `bind_bucket_cachep` / `bind2_bucket_cachep` | `inet_bind_bucket` / `inet_bind2_bucket` 的 slab |
| `bhash` / `bhash_size` | 按本地端口散列的绑定表 |
| `bhash2` | 按本地端口 + `sk_rcv_saddr` 散列的第二张绑定表(加速冲突判定),紧随 `bhash` 之后分配 |
| `lhash2_mask` / `lhash2` | 按本地端口 + 地址散列的监听表(**v7.3.9 中没有 `listening_hash`/`portaddr_hash` 字段**,只有 `lhash2`) |
| `pernet` | 是否为 per-netns 分配 |

`net->ipv4.tcp_death_row.hashinfo` 指向它,`tcp_get_hashinfo()` 是统一入口(`include/net/inet_hashtables.h:182`)。`tcp_init()`(`net/ipv4/tcp.c:5323`)用 `alloc_large_system_hash()` 分配 `ehash`(每 128 KB 内存一个桶)与 `bhash`(一次分配 `2 * sizeof(struct inet_bind_hashbucket)`,`bhash2 = bhash + bhash_size`),并打印 `Hash tables configured (established %u bind %u)`。

`include/net/tcp_states.h:13` 起:`TCP_ESTABLISHED`、`TCP_SYN_SENT`、`TCP_SYN_RECV`、`TCP_FIN_WAIT1`、`TCP_FIN_WAIT2`、`TCP_TIME_WAIT`、`TCP_CLOSE`、`TCP_CLOSE_WAIT`、`TCP_LAST_ACK`、`TCP_LISTEN`、`TCP_CLOSING`、`TCP_NEW_SYN_RECV`、`TCP_BOUND_INACTIVE`(`inet_diag` 用的伪状态)。`TCPF_*` 是对应位掩码,`tcp_set_state()` 里用 `BUILD_BUG_ON` 断言它们与 BPF UAPI 的 `BPF_TCP_*` 数值一致。

`sk->sk_tsq_flags`(`include/linux/tcp.h:536` 的 `enum tsq_enum`)是**"我在 softirq 里想做事但 socket 被用户占着"的延迟队列**:`TSQ_THROTTLED`、`TSQ_QUEUED`、`TCP_TSQ_DEFERRED`、`TCP_WRITE_TIMER_DEFERRED`、`TCP_DELACK_TIMER_DEFERRED`、`TCP_MTU_REDUCED_DEFERRED`、`TCP_ACK_DEFERRED`;`tcp_release_cb()` 在 `release_sock()` 末尾一次性清掉并补做工作。

## 3. 核心流程

### 3.1 协议注册:三张表

TCP 在 v7.3.9 中要往三个地方登记:

1. **`struct proto tcp_prot`**(`net/ipv4/tcp_ipv4.c:3358`)——`proto_register()` 时建立 slab、登记到 `/proc/net/protocols`。关键成员:`close`/`connect`/`disconnect`/`accept`/`init`/`destroy`/`shutdown`/`setsockopt`/`getsockopt`/`sendmsg`/`recvmsg`/`ioctl`/`poll`、`backlog_rcv = tcp_v4_do_rcv`、`release_cb = tcp_release_cb`、`hash = inet_hash`、`unhash = inet_unhash`、`get_port = inet_csk_get_port`、`stream_memory_free = tcp_stream_memory_free`、`rsk_prot = &tcp_request_sock_ops`、`twsk_prot = &tcp_timewait_sock_ops`、`memory_allocated`/`sockets_allocated`/`sysctl_mem`/`sysctl_wmem_offset`/`sysctl_rmem_offset`、`max_header = MAX_TCP_HEADER`、`obj_size = sizeof(struct tcp_sock)`、`slab_flags = SLAB_TYPESAFE_BY_RCU`、`diag_destroy = tcp_abort`。注意 `h.hashinfo = NULL`——hashinfo 已改为 per-netns。
2. **`inetsw_array[]`**(`net/ipv4/af_inet.c:1161`)——`inet_init()`(`net/ipv4/af_inet.c:1884`)先 `proto_register(&tcp_prot, 1)`,再把 `{ SOCK_STREAM, IPPROTO_TCP, &tcp_prot, &inet_stream_ops, INET_PROTOSW_PERMANENT | INET_PROTOSW_ICSK }` 逐项 `inet_register_protosw()`,供 `socket(AF_INET, SOCK_STREAM, 0)` 在 `inet_create()` 里查表。
3. **`net_protocol`**——`net_hotdata.tcp_protocol = { .handler = tcp_v4_rcv, .err_handler = tcp_v4_err, .no_policy = 1, .icmp_strict_tag_validation = 1 }`,`inet_add_protocol()` 后进入 `inet_protos[IPPROTO_TCP]`。

`tcp_init()`(`net/ipv4/tcp.c:5323`)由 `inet_init()` 调用,负责分配散列表、初始化 `tcp_orphan_timer`、`tcp_init_mem()` 设置 `tcp_rmem`/`tcp_wmem` 初值、注册 `tcp_reno`、`tcp_tsq_work_init()` 初始化每 CPU 的 TSQ work、`tcp_v4_init()`、`tcp_metrics_init()`、`mptcp_init()`。

**每 netns 初始化**:`tcp_sk_init()`(`net/ipv4/tcp_ipv4.c:3448`)设置全部 sysctl 默认值并调 `tcp_set_hashinfo()`(`net/ipv4/tcp_ipv4.c:3418`)。后者在非 `init_net` 且 `sysctl_tcp_child_ehash_entries` 非零时为该 netns **单独分配** ehash(`inet_pernet_hashinfo_alloc()`),失败则回落到全局 `tcp_hashinfo`;同时把 `tcp_death_row.sysctl_max_tw_buckets` 设为 `ehash_entries / 2`、`sysctl_max_syn_backlog` 设为 `max(128, ehash_entries / 128)`。

`tcp_v4_init_sock()`(`net/ipv4/tcp_ipv4.c:2406`)只做两件事:调通用的 `tcp_init_sock()`(`net/ipv4/tcp.c:420`)、把 `icsk_af_ops` 设为 `&ipv4_specific`;后者在 `net/ipv4/tcp_ipv4.c:2368`(`queue_xmit = ip_queue_xmit`、`rebuild_header = inet_sk_rebuild_header`、`sk_rx_dst_set = inet_sk_rx_dst_set`、`conn_request = tcp_v4_conn_request`、`syn_recv_sock = tcp_v4_syn_recv_sock`、`net_header_len = sizeof(struct iphdr)`、`setsockopt/getsockopt = ip_setsockopt/ip_getsockopt`、`mtu_reduced = tcp_v4_mtu_reduced`)。

**关于 early demux**:`net_protocol` 结构里确实没有 `early_demux` 回调(见 [06-net-ip.md](./06-net-ip.md) §2.2),但 TCP 的 early demux 仍然存在,只是搬到了 IP 层:`tcp_v4_early_demux()` 定义在 `net/ipv4/ip_input.c:328`,由 `ip_rcv_finish_core()` 在 `sysctl_tcp_early_demux` 打开时直接调用。它提前查 established 表,把 `skb->sk` 与 `sk_rx_dst` 装到 skb 上。

### 3.2 散列表与端口

**established 查找**:`__inet_lookup_established()`(`net/ipv4/inet_hashtables.c:530`)先算 `hash = inet_ehashfn(net, daddr, hnum, saddr, sport)`,取 `hash & ehash_mask` 的桶,然后 `sk_nulls_for_each_rcu()` 遍历。它用 `INET_ADDR_COOKIE`/`INET_COMBINED_PORTS` 把四元组压成两个整数,并且**先比 `sk->sk_hash` 再比完整四元组**——哈希值存在 `sk->sk_hash` 里,一次比较就能排除绝大多数假阳性。找到后 `refcount_inc_not_zero_acquire()` + 二次校验 `hlist_nulls_unhashed_lockless()`,失败则重走;链尾 nulls 值不等于 slot 号也要重走(说明遍历中元素被移到了别的桶)。

**监听查找**:`__inet_lookup_listener()`(`net/ipv4/inet_hashtables.c:465`)先试 BPF `bpf_sk_lookup`,再按 `ipv4_portaddr_hash(net, daddr, hnum)` 查 `lhash2`,**查不到再退化为 `INADDR_ANY`** 查一次。两次查 `lhash2` 而不是一次遍历,是因为监听表按"端口+地址"散列,通配监听与特定地址监听在不同的桶里。`inet_lhash2_lookup()` 用 `compute_score()` 给每个候选打分(设备匹配、地址匹配、`reuseport`),`inet_lookup_reuseport()`(`net/ipv4/inet_hashtables.c:390`)在 `sk_reuseport` 时用 `reuseport_select_sock()` 按 skb 哈希选一个。

**插入**:`inet_ehash_insert()`(`net/ipv4/inet_hashtables.c:709`)算 `sk->sk_hash`、加桶锁、`__sk_nulls_add_node_rcu()`;若传入 `osk`(要替换的旧 socket,用于 TIME-WAIT 复活),走 `sk_nulls_replace_node_init_rcu()`。`inet_ehash_nolisten()`(`net/ipv4/inet_hashtables.c:746`)是包装:成功则 `sock_prot_inuse_add()`,失败则 `tcp_orphan_count_inc()` + `inet_sk_set_state(sk, TCP_CLOSE)` + `inet_csk_destroy_sock()`。**v7.3.9 中没有 `__inet_hash_nolisten()`**,名字就是 `inet_ehash_nolisten()`。

**`inet_hash()` / `inet_unhash()`**(`net/ipv4/inet_hashtables.c:784`、`:833`):`inet_hash()` 对非 LISTEN 状态直接 `inet_ehash_nolisten()`;对 LISTEN 状态取 `inet_lhash2_bucket_sk()`,`sk_reuseport` 时先 `inet_reuseport_add_sock()`,然后 `sock_set_flag(sk, SOCK_RCU_FREE)` 并 `__sk_nulls_add_node_rcu()`。`inet_unhash()` 先记录 `unhashed_state = sk->sk_state`,再按状态从 `lhash2` 或 `ehash` 摘链——这个记录是必要的,因为摘链后可能被重新 `listen()`,需要知道上次摘链时处于什么状态。

**端口绑定**:`inet_csk_get_port()`(`net/ipv4/inet_connection_sock.c:511`)。`snum == 0` 时先 `inet_csk_find_open_port()` 从 `bhash` 挑一个可用端口(`inet_bhashfn(net, port, bhash_size)`);然后查找/创建 `inet_bind_bucket`(按端口)与 `inet_bind2_bucket`(按端口+地址);最后 `inet_csk_bind_conflict()`(`net/ipv4/inet_connection_sock.c:227`)判冲突,通过则 `inet_csk_update_fastreuse()` 更新 `fastreuse`/`fastreuseport` 计数并 `inet_bind_hash()` 把 `sk` 挂进 `tb->owners`/`tb2->owners`。

**`listen()` 与 `accept()`**:`inet_csk_listen_start()`(`net/ipv4/inet_connection_sock.c:1369`)先 `reqsk_queue_alloc()` 分配 accept 队列数组、清 `sk_ack_backlog`、`inet_csk_delack_init()`,然后**先** `inet_sk_state_store(sk, TCP_LISTEN)` 再调 `sk->sk_prot->get_port()`。源码注释解释了这个"先宣布再验证"的竞态窗口:端口校验完成前就进入 LISTEN,可能已经有 req 排进来,所以失败路径要 `inet_sk_set_state(sk, TCP_CLOSE)` + `inet_csk_listen_stop()`。成功后 `sk->sk_prot->hash(sk)` 把 socket 挂进 `lhash2`。

`inet_csk_accept()`(`net/ipv4/inet_connection_sock.c:660`)在 `lock_sock()` 下检查 `sk_state == TCP_LISTEN`,队列空则调 `inet_csk_wait_for_connect()`(`:612`)——**wake-one** 等待:`prepare_to_wait_exclusive()` 只唤醒一个进程(避免惊群),循环里 `release_sock()` → `schedule_timeout()` → `lock_sock()`,用 `reqsk_queue_empty()` 防虚假唤醒。取到 `req` 后 `reqsk_queue_remove()`、`newsk = req->sk`;若 `tcp_sk(newsk)->syn_fastopen_child` 且 `tcp_rsk(req)->tfo_listener`,则置 `req->sk = NULL`(3WHS 未完成,req 不能现在释放),最后 `inet_init_csk_locks(newsk)`。`inet_csk_listen_stop()`(`:1519`)在关闭监听套接字时排空 accept 队列:能 `reuseport_migrate_sock()` 就迁移,否则 `inet_child_forget()` + `sock_orphan()` + `tcp_orphan_count_inc()` + `inet_csk_destroy_sock(child)`。

### 3.3 主动打开:`connect()` → `tcp_connect()`

`net/ipv4/tcp_ipv4.c:221(tcp_v4_connect)` 的六个步骤:

```c
	/* 1. 路由:先用临时端口做一次,拿到 saddr */
	rt = ip_route_connect(fl4, nexthop, inet->inet_saddr,
			      sk->sk_bound_dev_if, IPPROTO_TCP, orig_sport,
			      orig_dport, sk);
	/* 2. 记录源地址(可能触发 bhash2 重散列) */
	if (!inet->inet_saddr) {
		err = inet_bhash2_update_saddr(sk, &fl4->saddr, AF_INET);
	} else { sk_rcv_saddr_set(sk, inet->inet_saddr); }
	/* 3. 状态先置 SYN-SENT,再选源端口并挂进散列表 */
	tcp_set_state(sk, TCP_SYN_SENT);
	err = inet_hash_connect(tcp_death_row, sk);
	/* 4. 用真实端口重做路由,并缓存 GSO 能力 */
	rt = ip_route_newports(fl4, rt, orig_sport, orig_dport,
			       inet->inet_sport, inet->inet_dport, sk);
	sk->sk_gso_type = SKB_GSO_TCPV4;
	sk_setup_caps(sk, &rt->dst);
	/* 5. 生成 ISN 与时间戳偏移 */
	st = secure_tcp_seq_and_ts_off(net, inet->inet_saddr, inet->inet_daddr,
				       inet->inet_sport, usin->sin_port);
	if (!tp->write_seq) WRITE_ONCE(tp->write_seq, st.seq);
	WRITE_ONCE(tp->tsoffset, st.ts_off);
	/* 6. 发 SYN */
	err = tcp_connect(sk);
```

**为什么先 `TCP_SYN_SENT` 再选端口**:源码注释说"socket 身份仍然未知(sport 可能是 0),但我们仍置 SYN-SENT 并在不释放 socket 锁的情况下选源端口、把自己插入散列表"——因为 `inet_hash_connect()` 内部要调 `inet_csk_get_port()`,而后者依赖 `sk->sk_state` 判断是否允许 `SO_REUSE`。若先选端口再置状态,并发的 `bind()` 会看到错误状态。

**为什么路由要做两次**:第一次 `ip_route_connect()` 时源端口还是 0 或临时端口,而路由结果可能依赖四元组(策略路由、多路径),所以先用临时端口拿源地址,再用真实端口 `ip_route_newports()` 重查。见 [07-net-route.md](./07-net-route.md) 的 `flowi4_init_output()`/`inet_sk_init_flowi4()`。

`tcp_connect()`(`net/ipv4/tcp_output.c:4301`)调 `tcp_connect_init()`(`net/ipv4/tcp_output.c:4104`)完成状态初始化:`tcp_header_len` 按时间戳选项调整、`tcp_sync_mss()`、`tcp_ca_dst_init()`、`window_clamp` 从 `RTAX_WINDOW` 取、`tcp_select_initial_window()` 协商接收窗口与 `rcv_wscale`、`rcv_ssthresh = rcv_wnd`、`snd_una = snd_nxt = snd_up = write_seq`、`copied_seq = rcv_nxt`、`rcv_wup = rcv_nxt`、`icsk_rto = tcp_timeout_init(sk)`。然后分配一个 skb、`tcp_init_nondata_skb(buff, sk, tp->write_seq, TCPHDR_SYN)`、`tcp_connect_queue_skb()`、`tcp_rbtree_insert(&sk->tcp_rtx_queue, buff)`,最后 `tcp_transmit_skb(sk, buff, 1, ...)`。若配置了 Fast Open 则走 `tcp_send_syn_data()` 在 SYN 里捎带数据。

### 3.4 被动打开与三次握手

收到 SYN 时,`tcp_rcv_state_process()` 的 `TCP_LISTEN` 分支在 `rcu_read_lock()` + `local_bh_disable()` 下调用 `icsk->icsk_af_ops->conn_request()`,即 `tcp_v4_conn_request()`(`net/ipv4/tcp_ipv4.c:1658`)。它只做一件事:拒绝广播/多播,然后 `tcp_conn_request(&tcp_request_sock_ops, &tcp_request_sock_ipv4_ops, sk, skb)`。

`tcp_conn_request()`(`net/ipv4/tcp_input.c:7679`)是握手的核心:

1. **SYN flood 判定**:`isn = TCP_SKB_CB(skb)->tcp_tw_isn`。若 `isn == 0`(不是从 TIME_WAIT 复活来的),则 `syncookies == 2 || inet_csk_reqsk_queue_is_full(sk)` 时 `want_cookie = tcp_syn_flood_action()`,`!want_cookie` 直接 drop。**`isn != 0` 时跳过所有队列限制与 syncookie 检查**——源码注释说明"TW socket 转成 open request 没有限制",正在被重新打开的连接比新连接优先。
2. **accept 队列满**:`sk_acceptq_is_full(sk)` → `LINUX_MIB_LISTENOVERFLOWS` + drop。
3. `inet_reqsk_alloc(rsk_ops, sk, !want_cookie)` 分配 request_sock,`tcp_parse_options()` 解析 MSS/SACK/时间戳/窗口扩大。
4. `tcp_openreq_init()` 把解析结果填进 `tcp_rsk(req)`,`tcp_rsk(req)->snt_isn = isn`。
5. `af_ops->route_req()` 取路由;`want_cookie` 时 `cookie_init_sequence()` 生成 ISN。
6. `inet_csk_reqsk_queue_hash_add(sk, req)` 把 req 挂进 ehash(成为 `TCP_NEW_SYN_RECV`),`af_ops->send_synack()` 发 SYN-ACK。**syncookie 模式下不保存 req**,直接 `reqsk_free()`——这就是 syncookie 能抗 flood 的原因:不占内存。

`tcp_v4_send_synack()`(`net/ipv4/tcp_ipv4.c:1165`)调 `tcp_make_synack()` 构造 skb、`__tcp_v4_send_check()` 打校验和、`ip_build_and_send_pkt()` 发出(不是 `ip_queue_xmit`,因为还没有完整的 socket 路由缓存)。

**第三次握手**:`tcp_v4_rcv()` 查到的 `sk` 可能处于 `TCP_NEW_SYN_RECV`(即 `req_to_sk(req)`)。它先把 `sk` 换回 `req->rsk_listener`,过 `tcp_inbound_hash()`(MD5/AO)与 `tcp_filter()`,`tcp_v4_fill_cb()` 填控制块,然后 `tcp_check_req()`(`net/ipv4/tcp_minisocks.c:687`)校验 ACK 序号/PAWS/时间戳回显,通过后 `icsk_af_ops->syn_recv_sock()` 建**完整套接字**。

`tcp_v4_syn_recv_sock()`(`net/ipv4/tcp_ipv4.c:1677`):`sk_acceptq_is_full()` 再查一次 → `tcp_create_openreq_child()`(`net/ipv4/tcp_minisocks.c:546`,从 listener `inet_csk_clone_lock()` 出 `tcp_sock` 并用 req 里的 ISN/选项初始化)→ `inet_sk_rx_dst_set()` → `inet_csk_route_child_sock()` → `sk_setup_caps()` → `tcp_ca_openreq_child()` → `tcp_sync_mss()` → `newtp->advmss = tcp_mss_clamp(...)` → `__inet_inherit_port()` 绑定端口 → `*own_req = inet_ehash_nolisten(newsk, req_to_sk(req_unhash), &found_dup_sk)`。

**注意 `req_unhash` 参数**:它就是 ehash 里那个 `TCP_NEW_SYN_RECV` 的假 socket。`inet_ehash_insert(newsk, osk = req_to_sk(req_unhash))` 会走 `sk_nulls_replace_node_init_rcu()` **原地替换**,而不是先摘后挂——避免两次加锁之间的查找空洞。这是 v7.3.9 里"原子替换"式的建连方式。

回到 `tcp_check_req()`,它最终返回 `inet_csk_complete_hashdance()`(`net/ipv4/inet_connection_sock.c:1470`):`inet_csk_reqsk_queue_drop()` 把 req 从 ehash 摘掉、`reqsk_queue_removed()` 减计数、`inet_csk_reqsk_queue_add()`(`net/ipv4/inet_connection_sock.c:1446`)把 `req->sk = child` 挂进 listener 的 accept 队列。若 `sk != req->rsk_listener`(reuseport 迁移),还要 `inet_reqsk_clone()` 克隆一份 req 给新 listener。随后 `tcp_child_process()`(`net/ipv4/tcp_minisocks.c:998`)在**子套接字**上跑 `tcp_rcv_state_process()`(把当前这个 ACK 消化掉,推进到 ESTABLISHED),状态从 `TCP_SYN_RECV` 变化时唤醒 listener 的 `sk_data_ready`;若子套接字被用户占用则 `__sk_add_backlog(child, skb)` 留到 `release_sock()`。

### 3.5 关闭与 TIME_WAIT

`tcp_close()`(`net/ipv4/tcp.c:3322`)只是 `lock_sock()` + `__tcp_close()` + `release_sock()` + `sock_put()` 的壳;`__tcp_close()`(`net/ipv4/tcp.c:3151`)是真正的逻辑,见 §4.7。状态迁移由 `tcp_close_state()`(`net/ipv4/tcp.c:3067`)查 `new_state[16]` 表决定:`TCP_ESTABLISHED → TCP_FIN_WAIT1 | TCP_ACTION_FIN`、`TCP_CLOSE_WAIT → TCP_LAST_ACK | TCP_ACTION_FIN`、`TCP_SYN_SENT/TCP_LISTEN → TCP_CLOSE`(不发 FIN)、`TCP_FIN_WAIT1/2 → 原状态`(已经发过)。

**`tcp_time_wait()`**(`net/ipv4/tcp_minisocks.c:326`)把 `tcp_sock` 压缩成 `tcp_timewait_sock`:

```c
	tw = inet_twsk_alloc(sk, &net->ipv4.tcp_death_row, state);
	if (tw) {
		const int rto = (icsk->icsk_rto << 2) - (icsk->icsk_rto >> 1);  /* 3.5*RTO */
		tw->tw_mark = sk->sk_mark;  tw->tw_priority = READ_ONCE(sk->sk_priority);
		tw->tw_rcv_wscale = tp->rx_opt.rcv_wscale;
		tcptw->tw_rcv_nxt = tp->rcv_nxt;   tcptw->tw_snd_nxt = tp->snd_nxt;
		tcptw->tw_rcv_wnd = tcp_receive_window(tp);
		tcptw->tw_ts_recent = tp->rx_opt.ts_recent;
		tcptw->tw_ts_offset = tp->tsoffset;
		/* ... */
		if (timeo < rto) timeo = rto;                        /* 至少 3.5 个 RTO */
		if (state == TCP_TIME_WAIT) timeo = TCP_TIMEWAIT_LEN; /* 60s */
		inet_twsk_hashdance_schedule(tw, sk, net->ipv4.tcp_death_row.hashinfo, timeo);
	} else {
		NET_INC_STATS(net, LINUX_MIB_TCPTIMEWAITOVERFLOW);
	}
	tcp_update_metrics(sk);
	tcp_done(sk);
```

`inet_twsk_alloc()`(`net/ipv4/inet_timewait_sock.c:170`)先检查 `dr->tw_refcount - 1 >= dr->sysctl_max_tw_buckets`,超限返回 `NULL`(此时只打印计数,连接直接 CLOSE——`tcp_max_tw_buckets` 打满的后果)。`inet_twsk_hashdance_schedule()`(`net/ipv4/inet_timewait_sock.c:103`)做三件事:把 tw 挂进 `bhash`(继承 `tw_tb`/`tw_tb2`)、`refcount_set_release(&tw->tw_refcnt, 3)`(bhash 一份、ehash 一份、timer 一份)、`hlist_nulls_replace_init_rcu(&sk->sk_nulls_node, &tw->tw_node)` **在 ehash 里原地替换**掉原 socket。这就是"hashdance":一次操作完成从 `tcp_sock` 到 `inet_timewait_sock` 的换防,查找方不会看到空档。

**TIME_WAIT 中的报文**:`tcp_v4_rcv()` 见到 `TCP_TIME_WAIT` 就跳到 `do_time_wait`,`tcp_timewait_state_process()`(`net/ipv4/tcp_minisocks.c:101`)处理,返回 `tcp_tw_status`(`include/net/tcp.h:467`:`TCP_TW_SUCCESS` 静默丢弃 / `TCP_TW_RST` 回 RST / `TCP_TW_ACK`、`TCP_TW_ACK_OOW` 回 ACK / `TCP_TW_SYN` 交给 listener):

- `tw_substate == TCP_FIN_WAIT2`:重复 `tcp_rcv_state_process()` 的检查——窗口外或 PAWS 失败 → 限速回 ACK;RST → `kill`;新 SYN → `TCP_TW_RST`;对端 FIN → `tw_substate = TCP_TIME_WAIT` 并 `inet_twsk_reschedule(tw, TCP_TIMEWAIT_LEN)`。
- 真 TIME_WAIT:窗口内的纯 ACK/RST → RST 直接杀掉(除非 `sysctl_tcp_rfc1337` 打开,则忽略,防"TIME_WAIT 暗杀")。
- 窗口外:一律立刻回 ACK,唯独**新的 SYN**例外——若 `seq > rcv_nxt` 或 PAWS 判定为新连接,返回 `TCP_TW_SYN` 并给出 `isn = tcptw->tw_snd_nxt + 65535 + 2`,`tcp_v4_rcv()` 据此 `inet_lookup_listener()` 找到监听者后跳回 `process`,把它当作一次新的 `conn_request()`。

### 3.6 接收路径

```text
ip_protocol_deliver_rcu → inet_protos[IPPROTO_TCP].handler
  └─ tcp_v4_rcv()                                    net/ipv4/tcp_ipv4.c:2080
       ├─ pskb_may_pull / doff 检查 / skb_checksum_init
       ├─ __inet_lookup_skb()  → sk 或 NULL
       ├─ TCP_TIME_WAIT   → tcp_timewait_state_process()
       ├─ TCP_NEW_SYN_RECV→ tcp_check_req() + tcp_child_process()
       ├─ xfrm4_policy_check / tcp_inbound_hash / nf_reset_ct / tcp_filter
       ├─ tcp_v4_fill_cb()  → 填 TCP_SKB_CB
       └─ tcp_v4_do_rcv()  或 tcp_add_backlog()(socket 被占用时)
            └─ TCP_ESTABLISHED → tcp_rcv_established()
               其他状态        → tcp_rcv_state_process()
```

`tcp_v4_do_rcv()`(`net/ipv4/tcp_ipv4.c:1838`)分三路:`TCP_ESTABLISHED` 快路径(`tcp_rcv_established()`)、`TCP_LISTEN`(先试 syncookie `tcp_v4_cookie_check()`,再 `tcp_child_process()` 或 `tcp_rcv_state_process()`)、其余(`tcp_rcv_state_process()`)。它还负责 `sk_rx_dst` 的有效性检查(`dst->ops->check()`),以及失败时 `tcp_v4_send_reset()`。

**`tcp_rcv_established()`**(`net/ipv4/tcp_input.c:6550`)的第一段是**头部预测(header prediction)**:`pred_flags` 的构造是 `(tcp_header_len/4 << 16) | snd_wnd`(见 `__tcp_fast_path_on()`),一次 32 位比较就同时验证了"TCP 头长度(隐含选项集合)一致"和"窗口未变",再加上 `seq == rcv_nxt` 与 `ack_seq ∈ [snd_una, snd_nxt]` 两个条件(详见 §4.2)。预测命中后分两支:

- **纯 ACK**(`len == tcp_header_len`):`tcp_parse_aligned_timestamp()` 校验时间戳,`tcp_ack(sk, skb, flag)` 处理确认,`tcp_data_snd_check()`,`return`。**快路径确实直接处理纯 ACK**,不经过 `tcp_data_queue()`。
- **带数据**:`tcp_checksum_complete()` → 窗口检查 → `tcp_queue_rcv()` → `tcp_event_data_recv()` → 若 `ack_seq != snd_una` 才 `tcp_ack(..., FLAG_DATA)`,否则只 `tcp_update_wl()` → `__tcp_ack_snd_check()` → `tcp_data_ready()`。

预测失败(`slow_path:`)则走 RFC793 的标准步骤:`tcp_validate_incoming()`(PAWS → 序号 → RST → SYN 挑战 ACK,见 `net/ipv4/tcp_input.c:6371`)→ `tcp_ack()` → `tcp_rcv_rtt_measure_ts()` → `tcp_urg()` → `tcp_data_queue()`。

**`tcp_data_queue()`**(`net/ipv4/tcp_input.c:5640`)按 `seq` 与 `rcv_nxt` 的关系分五类,见 §4.3。`tcp_data_queue_ofo()`(`:5405`)把 skb 插进 `tp->out_of_order_queue` 红黑树:`RB_EMPTY_ROOT` 时直接 `rb_link_node()` + `rb_insert_color()` 并生成第一个 SACK 块;否则先试 `tcp_ooo_try_coalesce(sk, tp->ooo_last_skb, ...)`(常见情形是追加到尾部,`ooo_last_skb` 缓存避免 O(log N) 查找),再退化为 `while (*p)` 二分查找并处理与已有段的重叠。插入后 `tcp_grow_window()`、`tcp_measure_rcv_mss()`,并 `tp->pred_flags = 0` 关闭头部预测。`tcp_ofo_queue()`(`:5316`)则相反:从 `rb_first()` 开始,把 `seq <= rcv_nxt` 的段逐个 `rb_erase()`、`tcp_try_coalesce()` 到接收队列尾、`tcp_rcv_nxt_update()` 推进 `rcv_nxt`,遇到 FIN 就 `tcp_fin()` 并立刻退出(它会清空 `out_of_order_queue`)。

**内存管理**:接收路径用 `tcp_try_rmem_schedule()`(`net/ipv4/tcp_input.c:5374`)向 socket 记账;失败则 `tcp_prune_queue()`(`net/ipv4/tcp_input.c:6030`)。后者按代价递增顺序尝试:`tcp_clamp_window()` 收紧窗口 → `tcp_adjust_rcv_ssthresh()` → `tcp_collapse_ofo_queue()` 合并乱序段 → `tcp_collapse()`(`net/ipv4/tcp_input.c:5806`,把接收队列里连续的 skb 合并成一个大 skb,释放 `sk_rmem_alloc`)→ `tcp_prune_ofo_queue()` 直接丢弃乱序段。`rcv_collapse_credit` 保证两次 collapse 之间至少有 `sk_rcvbuf/8` 的新数据,避免每个包触发一次 O(n) 遍历。

**`tcp_fin()`**(`net/ipv4/tcp_input.c:4932`)是状态迁移的关键:`ESTABLISHED/SYN_RECV → CLOSE_WAIT` 并 `inet_csk_enter_pingpong_mode()`;`FIN_WAIT1 → CLOSING` 并 `tcp_send_ack()`;`FIN_WAIT2 → tcp_time_wait(sk, TCP_TIME_WAIT, 0)`;同时置 `RCV_SHUTDOWN` 与 `SOCK_DONE`。**紧急数据**由 `tcp_urg()`(`:6324`)在快路径上处理,只在 `th->urg` 时调 `tcp_check_urg()`(`:6258`)更新 `urg_seq`/`urg_data`(`TCP_URG_NOTYET`/`VALID`/`READ`)并置 `pred_flags = 0`;`tcp_stdurg` 影响 `ptr--` 的兼容行为。

### 3.7 发送路径

```text
tcp_sendmsg() → tcp_sendmsg_locked()
  ├─ sk_stream_wait_connect()  等连接建立
  ├─ tcp_send_mss() → mss_now / size_goal
  └─ while (msg_data_left(msg()))
       ├─ tcp_write_queue_tail() 可追加?→ copy = size_goal - skb->len
       ├─ 否则 sk_stream_memory_free() → tcp_stream_alloc_skb() → tcp_skb_entail()
       ├─ skb_copy_to_page_nocache() / skb_zerocopy_iter_stream() / skb_splice_from_iter()
       ├─ write_seq += copy;  TCP_SKB_CB(skb)->end_seq += copy
       └─ forced_push() ? __tcp_push_pending_frames() : tcp_push_one()
  └─ tcp_push() → tcp_write_xmit() → tcp_transmit_skb() → icsk_af_ops->queue_xmit()
```

`tcp_sendmsg_locked()`(`net/ipv4/tcp.c:1119`)见 §4.5。要点:

- **`size_goal`** 由 `tcp_send_mss()`(`net/ipv4/tcp.c:981`)给出 = `tcp_xmit_size_goal()` 的结果,即 `tp->gso_segs * mss_now`,并受 `tcp_bound_to_half_wnd(tp, sk_gso_max_size)` 限制。它决定"一个 skb 应该装多少字节才能填满一个 TSO 大包",从而在拷贝阶段就避免产生过多小 skb。
- **追加优先**:`copy = size_goal - skb->len`,只要当前尾 skb 还能装且 `tcp_skb_can_collapse_to()` 成立就不新建 skb。`skb_copy_to_page_nocache()` 直接把用户数据拷进 `sk_page_frag(sk)` 的页里,所以 `skb->len` 与 `skb->data_len` 分开增长——线性区留给头部。
- **`tcp_wmem_schedule()`**(`net/ipv4/tcp.c:1026`):`sk_wmem_schedule()` 失败时,允许用 `tcp_wmem[0]` 的剩余量 `sk_forced_mem_schedule()` 强行记账,保证"至少能发一点"。
- **push 时机**:`forced_push(tp)` 即 `write_seq > pushed_seq + max_window/2` 时 `tcp_mark_push()` + `__tcp_push_pending_frames(sk, mss_now, TCP_NAGLE_PUSH)`;否则若该 skb 是 `tcp_send_head()` 就 `tcp_push_one()`。循环结束统一 `tcp_push(sk, flags, mss_now, tp->nonagle, size_goal)`。

**v7.3.9 中 `do_tcp_sendpages()` 已不存在**:它被拆成两条路——`sendfile`/splice 走 `MSG_SPLICE_PAGES` 标志进入 `tcp_sendmsg_locked()` 的 `skb_splice_from_iter()` 分支;`tcp_splice_eof()`(`net/ipv4/tcp.c:1471`)在 splice 结束时补 push。

`tcp_write_xmit()`(`net/ipv4/tcp_output.c:2964`)的判定顺序是:`tcp_pacing_check()` → `tcp_cwnd_test()` → `tcp_snd_wnd_test()` → (`tso_segs == 1` ? `tcp_nagle_test()` : `tcp_tso_should_defer()`)→ `tcp_mss_split_point()` → `tso_fragment()` → `tcp_small_queue_check()` → `tcp_transmit_skb()` → `tcp_event_new_data_sent()`,详见 §4.4。任何一步不通过就 `break`,剩余工作交给定时器或 TSQ 回调。

**TSQ(TCP Small Queues)**:`tcp_small_queue_check()`(`net/ipv4/tcp_output.c:2857`)限制每条流在 qdisc+网卡里的字节数:`limit = max(2 * skb->truesize, sk_pacing_rate >> sk_pacing_shift)`,再与 `sysctl_tcp_limit_output_bytes` 取小;超过则 `set_bit(TSQ_THROTTLED, ...)` 并停止发送。skb 被 qdisc/驱动释放时 `tcp_wfree()`(`net/ipv4/tcp_output.c:1387`)把 socket 挂到本 CPU 的 `tsq_work.head` 并 `queue_work(system_bh_wq, &tsq->work)`,`tcp_tsq_workfn()` → `tcp_tsq_handler()`(`net/ipv4/tcp_output.c:1289`)→ `tcp_tsq_write()` 重新调用 `tcp_write_xmit()`。**`tcp_wfree()` 里不能直接发包**(可能已持有 qdisc 锁),所以必须走 workqueue;`include/linux/tcp.h:542` 注释里的 `tcp_tasklet_func()` 是历史遗留,v7.3.9 中已无此函数。

**`__tcp_transmit_skb()`**(`net/ipv4/tcp_output.c:1536`)见 §4.6。**窗口选择**由 `tcp_select_window()`(`net/ipv4/tcp_output.c:275`)完成:`ICSK_ACK_NOMEM` 时直接通告 0;`__tcp_select_window()`(`net/ipv4/tcp_output.c:3314`)算出的新窗口小于当前时拒绝收缩(除非 `sysctl_tcp_shrink_window` 打开且有 `rcv_wscale`);更新 `rcv_wnd`/`rcv_wup` 与 `rcv_mwnd_seq`(`tcp_update_max_rcv_wnd_seq()`,`include/net/tcp.h:954`);最后按 `rcv_wscale` 右移并做 65535 上限截断。

**ACK 的发送**:`__tcp_ack_snd_check()`(`net/ipv4/tcp_input.c:6162`)决定"立刻 ACK"还是"延迟 ACK"。立刻 ACK 的条件:收到超过一个完整 MSS 且窗口右沿推进够多、处于 quickack 模式、或 `ICSK_ACK_NOW` 置位。若 `sock_owned_by_user_nocheck()` 且 `sysctl_tcp_backlog_ack_defer` 打开,则置 `TCP_ACK_DEFERRED` 交给 `tcp_release_cb()`;否则 `tcp_send_delayed_ack()`(`net/ipv4/tcp_output.c:4420`)启动延迟 ACK 定时器。SACK 压缩(`compressed_ack`)也在这里处理:累计到 `sysctl_tcp_comp_sack_nr` 个 dup ACK 才发一次。

### 3.8 定时器框架

`tcp_init_xmit_timers()`(`net/ipv4/tcp_timer.c:899`)注册三个 `timer_list` 与两个 hrtimer:

| 定时器 | 字段 | 回调 | 到期处理 |
| ------ | ---- | ---- | -------- |
| 重传 | `sk->tcp_retransmit_timer` | `tcp_write_timer()`(`net/ipv4/tcp_timer.c:733`) | `tcp_write_timer_handler()`(`:698`)按 `icsk_pending` 分派 |
| 延迟 ACK | `icsk->icsk_delack_timer` | `tcp_delack_timer()`(`net/ipv4/tcp_timer.c:363`) | `tcp_delack_timer_handler()`(`net/ipv4/tcp_timer.c:309`) |
| 保活 | `icsk->icsk_keepalive_timer` | `tcp_keepalive_timer()`(`net/ipv4/tcp_timer.c:782`) | 直接处理 |
| pacing | `tp->pacing_timer`(hrtimer) | `tcp_pace_kick()` | `tcp_tsq_handler()` |
| ACK 压缩 | `tp->compressed_ack_timer`(hrtimer) | `tcp_compressed_ack_kick()` | `tcp_send_ack()` |

**一个 timer_list 多种事件**是关键设计:`inet_csk_reset_xmit_timer(sk, what, when, max_when)` 把 `what` 存进 `icsk->icsk_pending`,到期时 `tcp_write_timer_handler()` 用 `switch (event)` 分派到 `tcp_rack_reo_timeout()`(RACK 重排)、`tcp_send_loss_probe()`(TLP)、`tcp_retransmit_timer()`(RTO)、`tcp_probe_timer()`(零窗口探测)。**省了 4 个 timer_list 与 `sk_stop_timer()` 的开销**,代价是同一时刻只能排定一种事件,所以调用者必须自己保证优先级。`tcp_write_timer()`/`tcp_delack_timer()` 都是 `bh_lock_sock()` + `sock_owned_by_user()` 判断:被占用则**只置位不处理**(`TCP_WRITE_TIMER_DEFERRED`/`TCP_DELACK_TIMER_DEFERRED`)并 `sock_hold()`,等 `tcp_release_cb()` 补做——这正是 §2.4 所说延迟标志的用途。

**保活定时器**:`tcp_keepalive_timer()`(`net/ipv4/tcp_timer.c:782`)在 `bh_lock_sock()` 下运行,被占用则 `tcp_reset_keepalive_timer(sk, HZ/20)` 稍后重试。`TCP_FIN_WAIT2 + SOCK_DEAD` 时按 `linger2` 决定转 TIME_WAIT 还是 RST。正常情况:`!sock_flag(SOCK_KEEPOPEN)` 或 `CLOSE/SYN_SENT` 直接返回;`tp->packets_out` 或写队列非空说明还有流量,直接重排;`elapsed >= keepalive_time_when(tp)` 时,若 `icsk_probes_out >= keepalive_probes(tp)`(或 `TCP_USER_TIMEOUT` 到期)则 `tcp_send_active_reset()` + `tcp_write_err()`,否则 `tcp_write_wakeup(sk, LINUX_MIB_TCPKEEPALIVE)` 发探测包。`tcp_write_wakeup()`(`net/ipv4/tcp_output.c:4565`)优先重发窗口内的数据,窗口外则 `tcp_xmit_probe_skb()`(`:4532`)。**v7.3.9 中没有 `inet_csk_delete_keepalive_timer()`**,实际是 `tcp_timer.c` 里的 `static void tcp_delete_keepalive_timer()`(`:765`),只被 `tcp_set_keepalive()`(`:769`)调用。

**`tcp_out_of_resources()`**(`net/ipv4/tcp_timer.c:107`)是孤儿 socket 的资源保护:`shift` 按"多久没发数据""是否收到过 ICMP 差错"加权,`tcp_check_oom(sk, shift)`(`net/ipv4/tcp.c:3137`)判断孤儿数或内存是否超限;超限则 RST(若最近发过数据或窗口关闭)+ `tcp_done()`。

### 3.9 socket 层接口

| 接口 | 实现 | 要点 |
| ---- | ---- | ---- |
| `sendmsg` | `tcp_sendmsg()`(`net/ipv4/tcp.c:1459`)→ `tcp_sendmsg_locked()` | `lock_sock()` + `tcp_rate_check_app_limited()` + `sk_stream_wait_connect()`;支持 `MSG_ZEROCOPY`/`MSG_SPLICE_PAGES`/`MSG_OOB`/`MSG_FASTOPEN` |
| `recvmsg` | `tcp_recvmsg()`(`net/ipv4/tcp.c:2945`)→ `tcp_recvmsg_locked()`(`:2670`) | 遍历 `sk_receive_queue`,以 `copied_seq` 为游标;`MSG_PEEK` 用 `peek_seq`;紧急数据处会提前停(`urg_hole` 记录跳过的字节);`sk_wait_data()` 等待;结束 `tcp_cleanup_rbuf()`(`:1616`) |
| `poll` | `tcp_poll()`(`net/ipv4/tcp.c:532`) | `TCP_LISTEN` → `inet_csk_listen_poll()`;`SHUTDOWN_MASK`/`TCP_CLOSE` → `EPOLLHUP`;`RCV_SHUTDOWN` → `EPOLLIN\|EPOLLRDNORM\|EPOLLRDHUP`;`tcp_stream_is_readable()` → `EPOLLIN`;`__sk_stream_is_writeable()` → `EPOLLOUT`,否则置 `SOCK_NOSPACE`;`TCP_URG_VALID` → `EPOLLPRI` |
| `ioctl` | `tcp_ioctl()`(`net/ipv4/tcp.c:639`) | `SIOCINQ` → `tcp_inq()`;`SIOCATMARK` → `urg_data && urg_seq == copied_seq`;`SIOCOUTQ` → `write_seq - snd_una`;`SIOCOUTQNSD` → `write_seq - snd_nxt` |
| `setsockopt` / `getsockopt` | `tcp_setsockopt()`(`net/ipv4/tcp.c:4187`) / `tcp_getsockopt()`(`:4882`) | `level != SOL_TCP` 转给 `icsk_af_ops` 的 `ip_setsockopt`/`ip_getsockopt`;否则 `do_tcp_setsockopt()`(`:3852`)/`do_tcp_getsockopt()`(`:4496`),后者在 `TCP_INFO` 时调 `tcp_get_info()` |
| `close` / `shutdown` | `tcp_close()`(`net/ipv4/tcp.c:3322`) / `tcp_shutdown()`(`:3084`) | 前者见 §3.5;后者只有 `SEND_SHUTDOWN` 有意义,`TCPF_ESTABLISHED\|SYN_SENT\|CLOSE_WAIT` 时由 `tcp_close_state()` 决定是否发 FIN |
| `disconnect` | `tcp_disconnect()`(`net/ipv4/tcp.c:3375`) | 重置全部状态供复用;`write_seq += max_window + 2` 保证新旧连接序号空间不重叠 |
| abort | `tcp_abort()`(`net/ipv4/tcp.c:5131`) | `TCP_NEW_SYN_RECV` 丢 req;`TCP_TIME_WAIT` 直接 `inet_twsk_deschedule_put()`;否则 `tcp_send_active_reset()` + `tcp_done_with_error()`;`diag_destroy` 也用它 |

`do_tcp_setsockopt()` 支持(按代码顺序):`TCP_CONGESTION`、`TCP_ULP`、`TCP_FASTOPEN_KEY`、`TCP_SYNCNT`、`TCP_USER_TIMEOUT`、`TCP_KEEPINTVL`、`TCP_KEEPCNT`、`TCP_LINGER2`、`TCP_DEFER_ACCEPT`、`TCP_RTO_MAX_MS`、`TCP_RTO_MIN_US`、`TCP_DELACK_MAX_US`、`TCP_MAXSEG`、`TCP_NODELAY`、`TCP_THIN_LINEAR_TIMEOUTS`、`TCP_THIN_DUPACK`、`TCP_REPAIR`、`TCP_REPAIR_QUEUE`、`TCP_QUEUE_SEQ`、`TCP_REPAIR_OPTIONS`、`TCP_CORK`、`TCP_KEEPIDLE`、`TCP_SAVE_SYN`、`TCP_WINDOW_CLAMP`、`TCP_QUICKACK`、`TCP_AO_*`、`TCP_MD5SIG`/`_EXT`、`TCP_FASTOPEN`/`_CONNECT`/`_NO_COOKIE`、`TCP_TIMESTAMP`、`TCP_REPAIR_WINDOW`、`TCP_NOTSENT_LOWAT`、`TCP_INQ`、`TCP_TX_DELAY`。核心几个的行为:

- `TCP_NODELAY` → `__tcp_sock_set_nodelay()`(`net/ipv4/tcp.c:3683`),置/清 `tp->nonagle` 的 `TCP_NAGLE_OFF` 位。
- `TCP_CORK` → `__tcp_sock_set_cork()`(`net/ipv4/tcp.c:3655`),操作 `TCP_NAGLE_CORK`,关闭时立刻 push。
- `TCP_MAXSEG` → `tcp_sock_set_maxseg()`,写入 `tp->rx_opt.user_mss`,并在 `TCP_CLOSE` 以外状态下立即 `tcp_sync_mss()`。
- `TCP_KEEPIDLE` → `tcp_sock_set_keepidle_locked()`(`net/ipv4/tcp.c:3749`),更新 `tp->keepalive_time` 并重排保活定时器。
- `TCP_WINDOW_CLAMP` → `tcp_set_window_clamp()`(`net/ipv4/tcp.c:3804`),同时收紧 `rcv_ssthresh`。
- `TCP_NOTSENT_LOWAT` → 直接 `WRITE_ONCE(tp->notsent_lowat, val)` 后调 `sk_write_space()`,让 epoll 边沿触发者立即感知。
- `TCP_QUICKACK` → `__tcp_sock_set_quickack()`(`net/ipv4/tcp.c:3701`),进入/退出 quickack 模式。
- `TCP_REPAIR` 系列 → CRIU 用的"冻结"模式,`tcp_recvmsg_locked()`/`tcp_sendmsg_locked()` 都有对应分支(`recv_sndq`/`repair_queue`)。
- `TCP_INQ` → `tp->recvmsg_inq`,让 `recvmsg()` 通过 `cmsg` 报告 `TCP_CMSG_INQ`。

`tcp_get_info()`(`net/ipv4/tcp.c:4225`)是 `ss -i` 的数据源,把 `tcp_sock` 快照填进 `struct tcp_info`:`tcpi_state`(`inet_sk_state_load()`)、`tcpi_pacing_rate`/`max_pacing_rate`、`tcpi_reordering`、`tcpi_snd_cwnd`、`tcpi_ca_state`、`tcpi_retransmits`/`probes`/`backoff`、`tcpi_options`(WSCALE/SACK/TIMESTAMPS/ECN/TFO)、`tcpi_rto`/`ato`、`tcpi_snd_mss`/`rcv_mss`、`tcpi_unacked`(= `packets_out`)/`sacked`/`lost`/`retrans`、`tcpi_last_data_sent/recv/ack_recv`、`tcpi_pmtu`、`tcpi_rcv_ssthresh`、`tcpi_rtt`(`srtt_us >> 3`)、`tcpi_rttvar`(`mdev_us >> 2`)、`tcpi_snd_ssthresh`、`tcpi_advmss`、`tcpi_rcv_space`、`tcpi_bytes_acked/received`、`tcpi_notsent_bytes`、`tcpi_busy_time`/`rwnd_limited`/`sndbuf_limited`、`tcpi_segs_out/in`。监听套接字有两个字段被复用:`tcpi_unacked = sk_ack_backlog`、`tcpi_sacked = sk_max_ack_backlog`。`tcp_diag_get_info()`(`net/ipv4/tcp_diag.c:21`)先填 `inet_diag_msg` 通用字段,再在 `idiag_ext` 请求 `INET_DIAG_INFO` 时调它。

### 3.10 IPv6 对照

`net/ipv6/tcp_ipv6.c` 与 v4 一一对应,差别集中在地址族回调:

| IPv4 | IPv6 | 差异 |
| ---- | ---- | ---- |
| `tcp_v4_connect()`(`net/ipv4/tcp_ipv4.c:221`) | `tcp_v6_connect()`(`net/ipv6/tcp_ipv6.c:133`) | 用 `flowi6`;处理 `sin6_scope_id`、`ipv6_addr_any()` 时的源地址选择 |
| `tcp_v4_conn_request()`(`net/ipv4/tcp_ipv4.c:1658`) | `tcp_v6_conn_request()`(`net/ipv6/tcp_ipv6.c:1320`) | 额外校验 `ipv6_addr_any()` 与 `sin6_scope_id`;传 `tcp_request_sock_ipv6_ops` |
| `tcp_v4_send_synack()`(`net/ipv4/tcp_ipv4.c:1165`) | `tcp_v6_send_synack()`(`net/ipv6/tcp_ipv6.c:553`) | `ip6_build_and_send_pkt()`、`fl6` |
| `tcp_v4_syn_recv_sock()`(`net/ipv4/tcp_ipv4.c:1677`) | `tcp_v6_syn_recv_sock()`(`net/ipv6/tcp_ipv6.c:1386`) | 处理 `np->pktoptions`、`ipv6_dup_options()`、`flow_label`;`opt_child_init` 回调用于分离 IPv6 状态 |
| `tcp_v4_do_rcv()`(`net/ipv4/tcp_ipv4.c:1838`) | `tcp_v6_do_rcv()`(`net/ipv6/tcp_ipv6.c:1571`) | 结构完全相同 |
| `tcp_v4_rcv()`(`net/ipv4/tcp_ipv4.c:2080`) | `tcp_v6_rcv()`(`net/ipv6/tcp_ipv6.c:1735`) | 用 `__inet6_lookup_skb()`、`xfrm6_policy_check()`、`ip6_compute_pseudo` |
| `tcp_v4_init_sock()`(`net/ipv4/tcp_ipv4.c:2406`) | `tcp_v6_init_sock()`(`net/ipv6/tcp_ipv6.c:2081`) | `icsk_af_ops = &ipv6_specific` |

两套 `ipv4_specific`/`ipv6_specific` 都在 `inet_connection_sock_af_ops` 表里,`__tcp_transmit_skb()` 用 `INDIRECT_CALL_INET(icsk_af_ops->queue_xmit, inet6_csk_xmit, ip_queue_xmit, ...)` 做间接调用并保留编译期分支预测提示。

## 4. 关键代码走读

### 4.1 `tcp_v4_rcv()`:从 IP 层到 socket

`net/ipv4/tcp_ipv4.c:2080(tcp_v4_rcv)`(节选)

```c
	if (skb->pkt_type != PACKET_HOST) goto discard_it;
	__TCP_INC_STATS(net, TCP_MIB_INSEGS);
	if (!pskb_may_pull(skb, sizeof(struct tcphdr))) goto discard_it;
	th = (const struct tcphdr *)skb->data;
	if (unlikely(th->doff < sizeof(struct tcphdr) / 4)) {
		drop_reason = SKB_DROP_REASON_PKT_TOO_SMALL;
		goto bad_packet;
	}
	if (!pskb_may_pull(skb, th->doff * 4)) goto discard_it;
	if (skb_checksum_init(skb, IPPROTO_TCP, inet_compute_pseudo)) goto csum_error;
	th = (const struct tcphdr *)skb->data;
	iph = ip_hdr(skb);
lookup:
	sk = __inet_lookup_skb(skb, __tcp_hdrlen(th), th->source,
			       th->dest, sdif, &refcounted);
	if (!sk) goto no_tcp_socket;
	if (sk->sk_state == TCP_TIME_WAIT) goto do_time_wait;
```

- `skb->pkt_type != PACKET_HOST`:不是发给本机的(广播/多播/其他主机的)直接丢,TCP 只处理单播。两次 `pskb_may_pull()` 分别保证 `tcphdr` 与选项(`doff * 4`,`doff` 以 4 字节为单位、最小 5)在线性区;第二次之后必须重新取 `th`——`pskb_may_pull()` 可能重新分配 `skb->head`。
- `skb_checksum_init()` **不算校验和**,只把伪首部(saddr/daddr/protocol/长度)记进 `skb->csum`,真正计算推迟到 `tcp_checksum_complete()`——很多路径(如发 RST)根本不需要校验和。
- `__inet_lookup_skb()`(`include/net/inet_hashtables.h:487`)返回 `sk` 与 `refcounted`:若 `skb->sk` 已由 early demux 预取则 `refcounted = false`(不需要 `sock_put()`)。
- **`TCP_TIME_WAIT` 用 `sk_state` 判断而不是查另一张表**:`inet_timewait_sock` 与 `struct sock` 共用 `sock_common` 前缀,所以 `sk->sk_state` 可以无锁读;该判断必须在 `sock_owned_by_user()` 之前,因为 tw 没有 socket 锁。

```c
	if (sk->sk_state == TCP_NEW_SYN_RECV) {
		struct request_sock *req = inet_reqsk(sk);
		bool req_stolen = false;
		struct sock *nsk;
		sk = req->rsk_listener;
		drop_reason = tcp_inbound_hash(sk, req, skb, &iph->saddr,
					       &iph->daddr, AF_INET, dif, sdif);
		if (unlikely(drop_reason)) { sk_drops_skbadd(sk, skb); reqsk_put(req); goto discard_it; }
		if (tcp_checksum_complete(skb)) { reqsk_put(req); goto csum_error; }
		if (unlikely(sk->sk_state != TCP_LISTEN)) {
			nsk = reuseport_migrate_sock(sk, req_to_sk(req), skb);
			if (!nsk) { inet_csk_reqsk_queue_drop_and_put(sk, req); goto lookup; }
			sk = nsk;
		} else { sock_hold(sk); }
		refcounted = true;
		nsk = NULL;
		drop_reason = tcp_filter(sk, skb);
		if (!drop_reason) {
			th = (const struct tcphdr *)skb->data;
			iph = ip_hdr(skb);
			tcp_v4_fill_cb(skb, iph, th);
			nsk = tcp_check_req(sk, skb, req, false, &req_stolen, &drop_reason);
		}
		if (!nsk) { reqsk_put(req); if (req_stolen) goto relookup; goto discard_and_relse; }
		nf_reset_ct(skb);
		if (nsk == sk) { reqsk_put(req); tcp_v4_restore_cb(skb); }
		else { drop_reason = tcp_child_process(sk, nsk, skb); /* ... */ }
	}
```

- `tcp_inbound_hash()`(`net/ipv4/tcp.c:5040`)校验 TCP-MD5/TCP-AO:没有签名选项但配置了 key 就丢弃(`TCP_MD5NOTFOUND`/`TCP_AONOTFOUND`),有签名则验签。
- `tcp_filter()` 跑 `sk->sk_filter` 上的 cBPF 程序;它可能 `pskb_may_pull()`,所以之后必须重新取 `th`/`iph`。
- `req_stolen` 表示"另一个 CPU 抢先建好了完整 socket",此时要 `tcp_v4_restore_cb()` 把 `IPCB` 搬回去然后**重查表**,让包交给那个新 socket。
- `tcp_child_process()` 返回 drop reason 时要给**子 socket** 发 RST,因为它已经被 `tcp_check_req()` 挂进 ehash 了。

```c
	skb->dev = NULL;
	if (sk->sk_state == TCP_LISTEN) { ret = tcp_v4_do_rcv(sk, skb); goto put_and_return; }
	sk_incoming_cpu_update(sk);
	bh_lock_sock_nested(sk);
	tcp_segs_in(tcp_sk(sk), skb);
	ret = 0;
	if (!sock_owned_by_user(sk)) {
		ret = tcp_v4_do_rcv(sk, skb);
	} else if ((drop_reason = tcp_add_backlog(sk, skb)) != 0) {
		goto discard_and_relse;      /* 用户持有 socket,转 backlog */
	}
	bh_unlock_sock(sk);
```

- `skb->dev = NULL`:TCP 自己缓存 `sk_rx_dst`,不再需要 `skb->dev`;而且 `dev` 与 `skb->rbnode.rb_left` 是别名,重传队列用红黑树时必须清掉。
- `TCP_LISTEN` 特判:监听套接字**没有** backlog(它不该有数据),直接 `tcp_v4_do_rcv()`。`sk_incoming_cpu_update()` 记录该流最近的 CPU,供 RPS/aRFS 选择。
- `sock_owned_by_user()` 为真 → `tcp_add_backlog()`(`net/ipv4/tcp_ipv4.c:1909`):用户正持有 socket(如在 `recvmsg()` 里),不能在 softirq 里抢锁。它会尝试与 backlog 尾部的 skb 合并(要求 `end_seq` 连续、`ip_dsfield` 相同、都有 ACK 且无 SYN/RST/URG),把多段校验和一次算完。

### 4.2 `tcp_rcv_established()`:头部预测的两条快路径

`net/ipv4/tcp_input.c:6550(tcp_rcv_established)`(节选)

```c
	tp->rx_opt.saw_tstamp = 0;
	tp->rx_opt.accecn = 0;
	if ((tcp_flag_word(th) & TCP_HP_BITS) == tp->pred_flags &&
	    TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&
	    between(TCP_SKB_CB(skb)->ack_seq, tp->snd_una, tp->snd_nxt)) {
		int tcp_header_len = tp->tcp_header_len;
		s32 delta = 0;
		int flag = 0;
		if (tcp_header_len == sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED) {
			if (!tcp_parse_aligned_timestamp(tp, th)) goto slow_path;
			delta = tp->rx_opt.rcv_tsval - tp->rx_opt.ts_recent;
			if (delta < 0) goto slow_path;
		}
		if (len == tcp_header_len) {          /* 纯 ACK:快路径直接处理 */
			if (tcp_header_len ==
			    (sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED) &&
			    tp->rcv_nxt == tp->rcv_wup)
				flag |= __tcp_replace_ts_recent(tp, delta);
			tcp_ecn_received_counters(sk, skb, 0);
			tcp_ack(sk, skb, flag);
			__kfree_skb(skb);
			tcp_data_snd_check(sk);
			tp->rcv_rtt_last_tsecr = tp->rx_opt.rcv_tsecr;
			return;
		}
		if (len < tcp_header_len) { reason = SKB_DROP_REASON_PKT_TOO_SMALL; goto discard; }
		/* ... 带数据分支:tcp_queue_rcv() + tcp_event_data_recv() ... */
	}
slow_path:
	if (len < (th->doff << 2) || tcp_checksum_complete(skb)) goto csum_error;
```

- `TCP_HP_BITS` 只比较"头部长度 + 窗口"这两位域,忽略 PSH 等不影响解析的标志;`pred_flags` 由 `__tcp_fast_path_on()` 在建连时按 `tcp_header_len` 与 `snd_wnd` 生成。三个条件(头长度/窗口匹配、`seq == rcv_nxt` 无空洞、`ack_seq ∈ [snd_una, snd_nxt]`)必须同时成立,任一不满足就 `slow_path`。
- **时间戳必须单独验证**:`tcp_parse_aligned_timestamp()`(`net/ipv4/tcp_input.c:4709`)只解析"固定偏移的时间戳选项",比 `tcp_parse_options()`(`:4571`)快得多;`delta < 0` 说明 PAWS 失败,必须走慢路径用完整的 `tcp_paws_check()` 再判一次。
- **纯 ACK 分支**:`tcp_ack()` + `tcp_data_snd_check()` + 直接 `__kfree_skb()`——这就是"快速路径直接处理 pure ACK"的实现,不进入 `tcp_data_queue()`。`tp->rcv_rtt_last_tsecr` 的赋值代替了 `tcp_rcv_rtt_measure_ts()`(`net/ipv4/tcp_input.c:894`),省一次调用。
- `slow_path:` 后的 `len < (th->doff << 2)` 检查:实际数据长度小于头长度,属于畸形包。

### 4.3 `tcp_data_queue()`:按序/乱序/重复/越界

`net/ipv4/tcp_input.c:5640(tcp_data_queue)`(节选)

```c
	__skb_pull(skb, tcp_hdr(skb)->doff * 4);
	tp->rx_opt.dsack = 0;
	if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt) {
		if (tcp_receive_window(tp) == 0 && !(skb->len == 0 &&
		    (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)))   /* 零窗口仍放行 bare FIN */
			goto out_of_window;
queue_and_out:
		if (tcp_try_rmem_schedule(sk, skb, skb->truesize)) {
			inet_csk(sk)->icsk_ack.pending |= (ICSK_ACK_NOMEM | ICSK_ACK_NOW);
			inet_csk_schedule_ack(sk);
			READ_ONCE(sk->sk_data_ready)(sk);
			if (skb_queue_len(&sk->sk_receive_queue) && skb->len)
				goto drop;             /* 队列非空才丢,空则强行收下 */
			sk_forced_mem_schedule(sk, skb->truesize);
		}
		eaten = tcp_queue_rcv(sk, skb, &fragstolen);
		if (skb->len) tcp_event_data_recv(sk, skb);
		if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN) tcp_fin(sk);
		if (!RB_EMPTY_ROOT(&tp->out_of_order_queue)) {
			tcp_ofo_queue(sk);       /* 填空洞后 RFC5681 §4.2 要求立即 ACK */
			if (RB_EMPTY_ROOT(&tp->out_of_order_queue))
				inet_csk(sk)->icsk_ack.pending |= ICSK_ACK_NOW;
		}
		if (tp->rx_opt.num_sacks) tcp_sack_remove(tp);
		tcp_fast_path_check(sk);      /* 乱序清空后重开头部预测 */
		if (eaten > 0) kfree_skb_partial(skb, fragstolen);
		if (!sock_flag(sk, SOCK_DEAD)) tcp_data_ready(sk);
		return;
	}
```

- 开头的 `seq == end_seq`:零长度段(纯 SYN/纯 FIN 已被上层处理),直接释放。**零窗口时仍接受 bare FIN**——注释解释"有些协议栈会循环发裸 FIN 即使我们通告了 RWIN 0;接受它不会加重内存压力,因为 FIN 会被合并到接收队列尾"。
- `tcp_try_rmem_schedule()` 失败时:先置 `ICSK_ACK_NOMEM | ICSK_ACK_NOW` 让下一个 ACK 通告零窗口并唤醒应用;若接收队列非空且本包有数据就丢弃(`TCPRCVQDROP`),**只有队列已空时才 `sk_forced_mem_schedule()` 强行收下**——保证"至少能收一个包",避免死锁。
- `tcp_ofo_queue()` 之后若乱序队列变空则置 `ICSK_ACK_NOW`(RFC5681 §4.2),并由 `tcp_fast_path_check()`(`include/net/tcp.h:1983`)重新打开头部预测。

按序分支之后的四类情况(`end_seq <= rcv_nxt` 完全重复、`seq >= rcv_nxt + rcv_wnd` 越界、`seq < rcv_nxt < end_seq` 部分重叠、否则乱序)分别走 `out_of_window`/`drop`/`queue_and_out`/`tcp_data_queue_ofo()`:

- **完全重复**(`end_seq <= rcv_nxt`):记 D-SACK,并 `tcp_enter_quickack_mode()`(`net/ipv4/tcp_input.c:324`)——对端可能在重传,快速 ACK 能让它尽早恢复。
- **越界**(`seq >= rcv_nxt + rcv_wnd`):典型场景是对端的零窗口探测,回 ACK 让它知道当前窗口。
- **部分重叠**:先 `tcp_dsack_set()` 记录重复的头,再走 `queue_and_out` 排队剩余部分;否则交给 `tcp_data_queue_ofo()`。

### 4.4 `tcp_write_xmit()`:发送前的五道闸门

`net/ipv4/tcp_output.c:2964(tcp_write_xmit)`(节选)

```c
	while ((skb = tcp_send_head(sk))) {
		if (tcp_pacing_check(sk)) break;         /* 闸门 1:pacing */
		cwnd_quota = tcp_cwnd_test(tp);          /* 闸门 2:cwnd */
		if (!cwnd_quota) {
			if (push_one == 2) cwnd_quota = 1;   /* 强制发一个 TLP 探测包 */
			else break;
		}
		cwnd_quota = min(cwnd_quota, max_segs);
		tso_segs = tcp_set_skb_tso_segs(skb, mss_now);
		if (unlikely(!tcp_snd_wnd_test(tp, skb, mss_now))) { is_rwnd_limited = true; break; }
		if (tso_segs == 1) {                      /* 闸门 4:Nagle / TSO 延迟 */
			if (unlikely(!tcp_nagle_test(tp, skb, mss_now,
						     (tcp_skb_is_last(sk, skb) ?
						      nonagle : TCP_NAGLE_PUSH))))
				break;
		} else if (!push_one && tcp_tso_should_defer(sk, skb, &is_cwnd_limited,
							      &is_rwnd_limited, max_segs))
			break;
		limit = mss_now;                          /* 闸门 5:TSO 切分点 */
		if (tso_segs > 1 && !tcp_urg_mode(tp))
			limit = tcp_mss_split_point(sk, skb, mss_now, cwnd_quota, nonagle);
		if (skb->len > limit && unlikely(tso_fragment(sk, skb, limit, mss_now, gfp))) break;
		if (tcp_small_queue_check(sk, skb, 0)) break;   /* 闸门 6:TSQ */
		if (TCP_SKB_CB(skb)->end_seq == TCP_SKB_CB(skb)->seq) break;  /* 空 skb */
		if (unlikely(tcp_transmit_skb(sk, skb, 1, gfp))) break;
repair:
		tcp_event_new_data_sent(sk, skb);      /* 推进 send_head,packets_out++ */
		sent_pkts += tcp_skb_pcount(skb);
	}
```

五道闸门按"代价从低到高"排列:

1. **`tcp_pacing_check()`**(`net/ipv4/tcp_output.c:2815`):需要内部 pacing 且 `tcp_wstamp_ns > tcp_clock_cache` 时启动 hrtimer 并停止发送。放最前是因为它最便宜(两次比较)。
2. **`tcp_cwnd_test()`**(`net/ipv4/tcp_output.c:2324`):`tcp_snd_cwnd(tp) - tcp_packets_in_flight(tp)`,返回可发的段数。`push_one == 2` 是 TLP 的特例——即使 cwnd 为 0 也要挤出一个探测包。
3. **`tcp_snd_wnd_test()`**(`net/ipv4/tcp_output.c:2381`):`end_seq <= tcp_wnd_end(tp)`。不通过则 `is_rwnd_limited = true`,循环结束后 `tcp_chrono_start(sk, TCP_CHRONO_RWND_LIMITED)` 记录"受限于对端窗口"的时间(供 `ss -i` 的 `tcpi_rwnd_limited`)。
4. **Nagle / TSO 延迟**:`tso_segs == 1` 走 `tcp_nagle_test()`(`net/ipv4/tcp_output.c:2358`),它内部调 `tcp_nagle_check()`(`net/ipv4/tcp_output.c:2234`,判断"是否是满 MSS 包"、"是否是最后一个小包"、`TCP_NAGLE_OFF/CORK/PUSH` 状态,并用 `tcp_minshall_check()` `net/ipv4/tcp_output.c:2206`);`tso_segs > 1` 走 `tcp_tso_should_defer()`,判断是否值得现在发这个大包。注意 `tcp_skb_is_last(sk, skb) ? nonagle : TCP_NAGLE_PUSH`——**非最后一个 skb 一律按 PUSH 处理**,因为后面还有数据,不能等。
5. **`tcp_mss_split_point()`**(`net/ipv4/tcp_output.c:2290`):TSO 大包不能超过 `cwnd_quota` 个 MSS 也不能超过窗口,算出实际可发长度 `limit`,`tso_fragment()` 按需切分。

- `tcp_grow_skb(sk, skb, missing_bytes)`:cwnd 配额有富余时把写队列里的后续数据并入本 skb(GSO 优化)。
- `TCP_SKB_CB(skb)->end_seq == seq` 的空 skb 检查:`tcp_sendmsg_locked()` 可能刚建了 skb 还没填数据就阻塞在 `sk_stream_wait_memory()`,此时不能发(会产生"空包"污染重传队列)。
- `tcp_event_new_data_sent()` 推进 `sk_send_head` 并 `packets_out++`;`tcp_minshall_update()` 维护 `snd_sml`。
- 循环结束后:`is_cwnd_limited |= (tcp_packets_in_flight(tp) >= tcp_snd_cwnd(tp))`,`tcp_cwnd_validate()` 判断是否降 cwnd;`tcp_in_cwnd_reduction()` 时 `tp->prr_out += sent_pkts`(PRR);最后 `tcp_schedule_loss_probe(sk, false)` 安排 TLP。

### 4.5 `tcp_sendmsg_locked()`:把用户数据搬进写队列

`net/ipv4/tcp.c:1119(tcp_sendmsg_locked)`(节选)

```c
	tcp_rate_check_app_limited(sk);  /* 必须在推进 write_seq 之前 */
restart:
	mss_now = tcp_send_mss(sk, &size_goal, flags);
	while (msg_data_left(msg)) {
		skb = tcp_write_queue_tail(sk);
		copy = skb ? size_goal - skb->len : 0;    /* 尾 skb 还能装多少 */
		if (copy <= 0 || !tcp_skb_can_collapse_to(skb)) {
			if (!sk_stream_memory_free(sk)) goto wait_for_space;
			/* 每建 16 个 skb 强制处理一次 backlog,避免软中断饿死 */
			if (++process_backlog >= 16) { process_backlog = 0; if (sk_flush_backlog(sk)) goto restart; }
			skb = tcp_stream_alloc_skb(sk, sk->sk_allocation, tcp_rtx_and_write_queues_empty(sk));
			if (!skb) goto wait_for_space;
			tcp_skb_entail(sk, skb);
			copy = size_goal;
		}
		if (copy > msg_data_left(msg)) copy = msg_data_left(msg);
		/* ... 拷贝数据(skb_copy_to_page_nocache / zerocopy / splice)... */
		WRITE_ONCE(tp->write_seq, tp->write_seq + copy);
		TCP_SKB_CB(skb)->end_seq += copy;
		tcp_skb_pcount_set(skb, 0);                /* 迫使重算 TSO 段数 */
		copied += copy;
		if (!msg_data_left(msg)) goto out;
		if (skb->len < size_goal || (flags & MSG_OOB) || unlikely(tp->repair)) continue;
		if (forced_push(tp)) {                     /* 已攒过半窗口,必须 push */
			tcp_mark_push(tp, skb);
			__tcp_push_pending_frames(sk, mss_now, TCP_NAGLE_PUSH);
		} else if (skb == tcp_send_head(sk)) tcp_push_one(sk, mss_now);
	}
out:
	if (copied) tcp_push(sk, flags, mss_now, tp->nonagle, size_goal);
```

- `tcp_rate_check_app_limited()`:在开始发送前记录"应用是否受限于自己(而非 cwnd)",供速率采样;必须在拷贝数据**之前**调用,否则 `write_seq` 已推进就判断不准。
- `restart:` 标签的存在是因为 `sk_flush_backlog()` 可能处理了大量 ACK(改变 `snd_wnd`/`mss`),需要重新算 `mss_now`/`size_goal`;`process_backlog >= 16` 则避免用户进程长时间独占 socket 导致软中断积压。
- **`copy = size_goal - skb->len` 的追加策略**:尾 skb 还有空间就追加,避免为每个 `sendmsg()` 都分配新 skb;`tcp_skb_can_collapse_to()` 保证追加后的 skb 仍能被 GSO 正确切分。
- `tcp_stream_alloc_skb()`(`net/ipv4/tcp.c:926`):`alloc_skb_fclone(MAX_TCP_HEADER)` + `skb_reserve(MAX_TCP_HEADER)`(头部空间留在前面,便于各层 `__skb_push()`)+ `sk_wmem_schedule()`;写队列为空时用 `sk_forced_mem_schedule()`,保证"总能发出第一个包"。
- `tcp_skb_entail()`(`net/ipv4/tcp.c:696`)设 `seq = end_seq = write_seq`、`tcp_flags = TCPHDR_ACK`、挂到 `sk_write_queue` 尾、记账并清 `TCP_NAGLE_PUSH`;`tcp_skb_pcount_set(skb, 0)` 清零 TSO 段数,迫使重算。
- **`forced_push(tp)`** = `after(write_seq, pushed_seq + max_window/2)`:已攒了超过半个窗口的数据,必须立刻 push(否则对端窗口可能关掉)。
- `wait_for_space:`:`tcp_remove_empty_skb()` 清掉刚建的空 skb,把已拷贝的数据 push 出去,然后 `sk_stream_wait_memory()`(`net/core/stream.c:121`)睡眠等内存;它用 `sk_stream_memory_free()` 与 `SOCK_NOSPACE` 配合,被 `tcp_check_space()`(`include/net/tcp.h:786`)唤醒后 `goto restart`。

### 4.6 `__tcp_transmit_skb()`:构头与发送

`net/ipv4/tcp_output.c:1536(__tcp_transmit_skb)`(节选)

```c
	tp = tcp_sk(sk);
	prior_wstamp = tp->tcp_wstamp_ns;
	tp->tcp_wstamp_ns = max(tp->tcp_wstamp_ns, tp->tcp_clock_cache);
	skb_set_delivery_time(skb, tp->tcp_wstamp_ns, SKB_CLOCK_MONOTONIC);
	if (clone_it) {
		oskb = skb;
		tcp_skb_tsorted_save(oskb) {
			if (unlikely(skb_cloned(oskb))) skb = pskb_copy(oskb, gfp_mask);
			else skb = skb_clone(oskb, gfp_mask);
		} tcp_skb_tsorted_restore(oskb);
		skb->dev = NULL;
	}
	tcb = TCP_SKB_CB(skb);
	tcp_get_current_key(sk, &key);
	if (unlikely(tcb->tcp_flags & TCPHDR_SYN))
		tcp_options_size = tcp_syn_options(sk, skb, &opts, &key);
	else {
		tcp_options_size = tcp_established_options(sk, skb, &opts, &key);
		if (tcp_skb_pcount(skb) > 1) tcb->tcp_flags |= TCPHDR_PSH;
	}
	tcp_header_size = tcp_options_size + sizeof(struct tcphdr);
	skb->ooo_okay = sk_wmem_alloc_get(sk) < SKB_TRUESIZE(1) || tcp_rtx_queue_empty(sk);
	skb->pfmemalloc = 0;
	__skb_push(skb, tcp_header_size);
	skb_reset_transport_header(skb);
	skb_orphan(skb);
	skb->sk = sk;
	skb->destructor = skb_is_tcp_pure_ack(skb) ? __sock_wfree : tcp_wfree;
	refcount_add(skb->truesize, &sk->sk_wmem_alloc);
```

- `tcp_wstamp_ns = max(tcp_wstamp_ns, tcp_clock_cache)`:**发送时间戳单调不回退**。`tcp_clock_cache` 是 `tcp_mstamp_refresh_inline()` 缓存的"现在",这样多个包在同一时刻发出时 `tcp_wstamp_ns` 仍递增,pacing 的 `skb_set_delivery_time()` 才有意义。
- `clone_it`:发送队列里的 skb **保留原件**(用于重传),发出的是克隆。`skb_cloned()` 时用 `pskb_copy()`(需要写头部)否则 `skb_clone()`;`tcp_skb_tsorted_save/restore` 保护 `tcp_tsorted_anchor`,因为 `pskb_copy()` 会清空 `skb->next/prev`。
- `skb->dev = NULL`:重传队列是红黑树,`rbnode` 占用了 `dev` 的位置(别名)。
- `tcp_skb_pcount(skb) > 1` 时强制 PSH:让接收端 GRO 尽快 flush;非 GSO 包不加 PSH,因为高丢包时延迟交付 1-MSS 包更好。
- `skb->ooo_okay`:允许选与前面不同的 TX 队列(XPS),条件是"qdisc/网卡里没有本流的数据包"或"重传队列已空"——避免自己制造乱序。
- `skb->pfmemalloc = 0`:环回时对端 socket 可能没有 `SOCK_MEMALLOC`。
- `skb->destructor` 纯 ACK 用 `__sock_wfree`(不触发 TSQ),数据包用 `tcp_wfree`(触发 TSQ 回调)。

```c
	th = (struct tcphdr *)skb->data;
	th->source = inet->inet_sport;   th->dest = inet->inet_dport;
	th->seq = htonl(tcb->seq);       th->ack_seq = htonl(rcv_nxt);
	*(((__be16 *)th) + 6) = htons(((tcp_header_size >> 2) << 12) |
				      (tcb->tcp_flags & TCPHDR_FLAGS_MASK));
	th->check = 0;                   th->urg_ptr = 0;
	skb_shinfo(skb)->gso_type = sk->sk_gso_type;
	if (likely(!(tcb->tcp_flags & TCPHDR_SYN))) {
		th->window = htons(tcp_select_window(sk));   /* 非SYN:协商后的窗口 */
		tcp_ecn_send(sk, skb, th, tcp_header_size);
	} else {
		th->window = htons(min(tp->rcv_wnd, 65535U)); /* RFC1323:不缩放 */
	}
	tcp_options_write(th, tp, NULL, &opts, &key);     /* 最后写选项 */
	/* ... 紧急指针(0x10000/0xFFFF 两档)、v4/v6 校验和、统计、清 skb->cb ... */
	err = INDIRECT_CALL_INET(icsk->icsk_af_ops->queue_xmit,
				 inet6_csk_xmit, ip_queue_xmit,
				 sk, skb, &inet->cork.fl);
```

- `*(((__be16 *)th) + 6)` 一次写入 `doff`(高 4 位)与 flags(低 12 位),避免两次字节赋值。
- **SYN 与 SYN-ACK 的窗口不做缩放**(RFC1323);其他包走 `tcp_select_window()`,它保证不收缩、处理 `ICSK_ACK_NOMEM`、按 `rcv_wscale` 右移。紧急指针只有 16 位,`snd_up - seq` 超过 65535 时只能发 `0xFFFF`。
- `tcp_options_write()` 是最后一步写头部,之后 MD5/AO 签名与 BPF 的 `bpf_skops_write_hdr_opt()` 才能覆盖选项。
- **`memset(skb->cb, 0, ...)`** 清掉 `TCP_SKB_CB()`,因为 IP 层要用同一个 `cb` 放 `IPCB(skb)`——这正是 `tcp_v4_fill_cb()` 要在接收侧做 `memmove()` 的原因。
- `INDIRECT_CALL_INET()` 展开为带 `CONFIG_IPV6` 判断的间接调用,并给编译器两个可能目标的提示。

地址族的判断用 `net_header_len == sizeof(struct ipv6hdr)` 而不是 `sk->sk_family`,因为前者已在 `icsk_af_ops` 的缓存行里。

### 4.7 `tcp_retransmit_timer()`:一个定时器四种用途

`net/ipv4/tcp_timer.c:538(tcp_retransmit_timer)`(节选)

```c
	req = rcu_dereference_protected(tp->fastopen_rsk, lockdep_sock_is_held(sk));
	if (req) {                       /* Fast Open:只重传 SYN-ACK */
		tcp_fastopen_synack_timer(sk, req);
		return;
	}
	if (!tp->packets_out) return;
	skb = tcp_rtx_queue_head(sk);
	if (WARN_ON_ONCE(!skb)) return;

	if (!tp->snd_wnd && !sock_flag(sk, SOCK_DEAD) &&
	    !((1 << sk->sk_state) & (TCPF_SYN_SENT | TCPF_SYN_RECV))) {
		u32 rtx_delta = tcp_time_stamp_ts(tp) - (tp->retrans_stamp ?:
				tcp_skb_timestamp_ts(tp->tcp_usec_ts, skb));
		if (tp->tcp_usec_ts) rtx_delta /= USEC_PER_MSEC;
		if (tcp_rtx_probe0_timed_out(sk, skb, rtx_delta)) { tcp_write_err(sk); goto out; }
		tcp_enter_loss(sk);              /* 退化为零窗口探测 */
		tcp_retransmit_skb(sk, skb, 1);
		__sk_dst_reset(sk);              /* 窗口长期关闭,清路由缓存 */
		goto out_reset_timer;
	}
	__NET_INC_STATS(sock_net(sk), LINUX_MIB_TCPTIMEOUTS);
	if (tcp_write_timeout(sk)) goto out;
	tcp_enter_loss(sk);
	tcp_update_rto_stats(sk);
	if (tcp_retransmit_skb(sk, tcp_rtx_queue_head(sk), 1) > 0) {
		tcp_reset_xmit_timer(sk, ICSK_TIME_RETRANS, TCP_RESOURCE_PROBE_INTERVAL, false);
		goto out;                  /* 本地资源不足,稍后重试 */
	}
	/* out_reset_timer: 细流保持线性 RTO,否则 icsk_backoff++ 且 rto <<= 1,
	   最后 tcp_reset_xmit_timer(ICSK_TIME_RETRANS, tcp_clamp_rto_to_user_timeout()) */
```

- **Fast Open 的 SYN-ACK 重传**优先处理:此时 `sk_state` 是 `TCP_SYN_RECV`(被动打开方在等第三次 ACK),重发后直接返回。`!tp->packets_out` 则说明没有在外的包,定时器可能是残留的。
- **零窗口探测分支**:`!tp->snd_wnd` 且 socket 不是孤儿且不在 SYN 阶段。重传"退化"为零窗口探测:`tcp_enter_loss()` 置 `TCP_CA_Loss`,`tcp_retransmit_skb()` 发一个探测段,`__sk_dst_reset()` 清路由缓存(窗口长期关闭可能是路径问题)。
- 正常 RTO:`tcp_write_timeout()`(`net/ipv4/tcp_timer.c:243`)判断是否彻底放弃(是则 `tcp_write_err()` → `tcp_done_with_error(sk, ETIMEDOUT)`),否则 `tcp_enter_loss()` + `tcp_retransmit_skb()`;后者返回 >0 说明本地资源不足,用 `TCP_RESOURCE_PROBE_INTERVAL` 重试。
- **细流线性超时**:交互式流(如 ssh)只有一两个包在飞,指数退避会让延迟爆炸,所以 `TCP_THIN_LINEAR_RETRIES` 次内保持 RTO 不变;`SYN_SENT` 在 `sysctl_tcp_syn_linear_timeouts` 次内也保持线性(初始 RTO 1s,连续 4 次后才翻倍);最后 `tcp_clamp_rto_to_user_timeout()` 把 RTO 截断到 `TCP_USER_TIMEOUT` 剩余时间内。

`__tcp_close()` 的后半段(`adjudge_to_death:` 之后)在 §3.5 已逐段说明:`sock_orphan()` → `__release_sock()` 排空 backlog → `TCP_FIN_WAIT2` 按 `linger2`/`tcp_fin_time()` 三选一 → `tcp_check_oom()` 与 `check_net()` 兜底 → `inet_csk_destroy_sock()`(`net/ipv4/inet_connection_sock.c:1291`)。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_INET` | `net/Kconfig:113` | TCP/IP 协议栈总开关 |
| `CONFIG_SYN_COOKIES` | `net/ipv4/Kconfig:268` | 编译 `cookie_v4_check()`/`cookie_init_sequence()`(`net/ipv4/tcp_input.c:7595` 起)。**注意**:`CONFIG_SYN_COOKIES` 未开时 `sysctl_tcp_syncookies` 仍然存在但 `tcp_conn_request()` 里 `want_cookie` 永远为假 |
| `CONFIG_TCP_MD5SIG` / `CONFIG_TCP_AO` | `net/ipv4/Kconfig:759` / `:744` | RFC2385 MD5 签名(`tcp_sock.af_specific`、`tw_md5_key`)/ RFC5925 TCP-AO(`tcp_rsk(req)->used_tcp_ao`、`tcp_inbound_ao_hash()`) |
| `CONFIG_INET_TCP_DIAG` | `net/ipv4/Kconfig:435` | `tcp_diag.c`(`ss -i` 的 `inet_diag` 支持) |
| `CONFIG_TCP_CONG_*` | `net/ipv4/Kconfig:481` 起 | 各拥塞控制算法(见 [10-net-tcp-cong.md](./10-net-tcp-cong.md)) |

**v7.3.9 中已不存在的选项**:`CONFIG_TCP_FASTOPEN`、`CONFIG_TCP_ULP`、`CONFIG_TCP_COMP`——`tcp_fastopen.c`/`tcp_ulp.c` 已无条件编入 `obj-y`(`net/ipv4/Makefile:11`–`12`),源码里也没有 `IS_ENABLED(CONFIG_TCP_FASTOPEN)` 之类的判断。

### 5.2 sysctl(`net.ipv4.*`)

| sysctl | 默认值(v7.3.9) | 影响点 |
| ------ | -------------- | ------ |
| `tcp_syncookies` | 1 | `tcp_conn_request()` 的 `want_cookie` 判定;2 = 强制 |
| `tcp_abort_on_overflow` | 0 | `tcp_check_req()` 的 `listen_overflow` 分支:1 时 accept 队列满直接 RST |
| `tcp_syn_retries` / `tcp_synack_retries` | 6 / 5 | `tcp_write_timeout()` 的 SYN 重试上限 |
| `tcp_retries1` / `tcp_retries2` / `tcp_orphan_retries` | 3 / 15 / 0(=8) | RTO 次数阈值(前者触发 MTU 探测,后者放弃)与孤儿重试上限 |
| `tcp_fin_timeout` | 60 | `tcp_fin_time()` 的 FIN_WAIT2 超时 |
| `tcp_keepalive_time`/`_intvl`/`_probes` | 7200/75/9 | `keepalive_time_when()` 等三个 inline |
| `tcp_max_orphans` / `tcp_max_tw_buckets` | `ehash_entries / 2` | `tcp_too_many_orphans()` / `inet_twsk_alloc()` 上限(超限则 TIME_WAIT 溢出为 CLOSE) |
| `tcp_tw_reuse` / `tcp_tw_reuse_delay` | 2 / 1000ms | tw 复用(仅 outbound) |
| `tcp_slow_start_after_idle` | 1 | RFC2861 的 idle 后 cwnd 重置(`tcp_cwnd_restart()`) |
| `tcp_window_scaling` / `tcp_sack` / `tcp_timestamps` | 1 / 1 / 1 | 建连时的选项协商(`tcp_connect_init()`/`tcp_conn_request()`) |
| `tcp_moderate_rcvbuf` | 1 | `tcp_rcvbuf_grow()` 的 DRS |
| `tcp_rmem` / `tcp_wmem` / `tcp_mem` | 见 §3.1 | 三元组(min/default/max);`tcp_init_mem()` 与 `tcp_init()` 设置 |
| `tcp_ecn` | 1(`TCP_ECN_IN_ECN_OUT_NOECN`) | `tcp_ecn_send()`(`net/ipv4/tcp_output.c:342`)/`tcp_ecn_create_request()` |
| `tcp_fastopen` | 1(`TFO_CLIENT_ENABLE`) | `TCP_FASTOPEN*` 选项与 `tcp_try_fastopen()` |
| `tcp_notsent_lowat` / `tcp_limit_output_bytes` | `UINT_MAX` / `4 << 20` | `tcp_stream_memory_free()` / `tcp_small_queue_check()` 的 TSQ 上限 |
| `tcp_rfc1337` / `tcp_stdurg` | 0 / 0 | TIME_WAIT 收到 RST 是否忽略 / `tcp_check_urg()` 的 `ptr--` 兼容行为 |
| `tcp_adv_win_scale` / `tcp_app_win` | 1 / 31 | `tcp_win_from_space()` 与窗口计算 |
| `tcp_backlog_ack_defer` / `tcp_early_demux` | 1 / 1 | `__tcp_ack_snd_check()` 的 `TCP_ACK_DEFERRED` / `tcp_v4_early_demux()`(`net/ipv4/ip_input.c:328`) |
| `tcp_shrink_window` | 0 | `tcp_select_window()`/`__tcp_select_window()` 是否允许收缩窗口 |
| `tcp_rto_min_us` / `tcp_rto_max_ms` | `TCP_RTO_MIN` / 120000 | `icsk_rto_min`/`icsk_rto_max` |
| `tcp_syn_linear_timeouts` / `tcp_pingpong_thresh` | 4 / 1 | SYN 阶段线性 RTO 次数 / `inet_csk_enter_pingpong_mode()` 阈值 |
| `tcp_child_ehash_entries` | 0 | 每 netns 独立 ehash 的桶数(`tcp_set_hashinfo()`) |
| `tcp_base_mss` / `tcp_mtu_probing` / `tcp_min_snd_mss` | 1024 / 0 / 48 | MTU 探测;`tcp_pacing_*_ratio` 与 CA 相关项见 [10-net-tcp-cong.md](./10-net-tcp-cong.md) |

### 5.3 `/proc` 与 `/sys`

- `/proc/net/tcp`、`/proc/net/tcp6`:`tcp4_seq_show()`(`net/ipv4/tcp_ipv4.c`)按 listener → `ehash` → `bhash` 顺序遍历,输出 `sl local_address rem_address st tx_queue rx_queue tr tm->when retrnsmt uid timeout inode`,字段含义见 `Documentation/networking/proc_net_tcp.rst`。
- `/proc/net/sockstat`(TCP 的 `inuse`/`orphan`/`tw`/`alloc`/`mem`)、`/proc/net/protocols`(`proto_register()` 登记的 `tcp_prot` 信息)、`/proc/sys/net/ipv4/*`(上表的 sysctl)。

## 6. 与其他模块的交互

- **上游(IP 层)**:`inet_protos[IPPROTO_TCP].handler = tcp_v4_rcv`,由 `ip_protocol_deliver_rcu()` 调用;early demux 在 `ip_rcv_finish_core()` 里(`tcp_v4_early_demux()` 定义在 `net/ipv4/ip_input.c:328` 而非 `tcp_ipv4.c`)。见 [06-net-ip.md](./06-net-ip.md)。
- **下游(路由)**:`tcp_v4_connect()` 的 `ip_route_connect()`/`ip_route_newports()`、`inet_csk_route_child_sock()`、`sk_setup_caps()`,见 [07-net-route.md](./07-net-route.md)。**邻居/输出**:`icsk_af_ops->queue_xmit = ip_queue_xmit` → `ip_local_out()` → `neigh_output()`,见 [08-net-neighbour.md](./08-net-neighbour.md)。
- **收包引擎**:`tcp_v4_rcv()` 在软中断上下文运行(NAPI/`NET_RX`),`tcp_add_backlog()` 的合并逻辑与 GRO 的交互见 [03-net-tx-rx.md](./03-net-tx-rx.md)。
- **socket 层**:`inet_stream_ops` 的 `sendmsg`/`recvmsg`/`poll`/`ioctl`/`close` 最终落到 `tcp_prot` 的对应成员,见 [04-net-socket.md](./04-net-socket.md)。**netfilter**:`tcp_v4_rcv()` 之前已过 `NF_INET_PRE_ROUTING`/`LOCAL_IN`,`nf_reset_ct(skb)` 在交给 socket 前解除 conntrack 引用,见 [13-net-netfilter.md](./13-net-netfilter.md)。
- **拥塞控制与丢包恢复**:`tcp_ack()`(`net/ipv4/tcp_input.c:4277`)→ `tcp_cong_control()`(`net/ipv4/tcp_input.c:3859`)是唯一交接点;`icsk_ca_ops->cong_control` 回调若非空则完全接管(如 BBR)。RACK/TLP/F-RTO、`tcp_enter_loss()`、`tcp_cwnd_reduction()`、ECN 状态机全部见 [10-net-tcp-cong.md](./10-net-tcp-cong.md)。
- **同步原语**:softirq 与进程上下文的互斥靠 `bh_lock_sock()`/`lock_sock()` 与 backlog 机制,见 [19-lock.md](../sync/19-lock.md);`sk_wait_data()`/`sk_stream_wait_memory()` 的等待队列见 [49-wait-queue.md](../sync/49-wait-queue.md)。
- **RCU**:散列表用 `hlist_nulls` + `SLAB_TYPESAFE_BY_RCU`,`sk_nulls_for_each_rcu()` 的重试逻辑见 [20-rcu.md](../sync/20-rcu.md)。
- **workqueue 与调度**:TSQ 用 `system_bh_wq`(`tcp_tsq_workfn()`),见 [21-workqueue.md](../sync/21-workqueue.md);`tcp_pacing_check()` 的 hrtimer(`HRTIMER_MODE_ABS_PINNED_SOFT`)与 `sk_pacing_rate` 见 [05-sched.md](../process/05-sched.md)。
- **整体定位与其他传输层**:[00-net-overview.md](./00-net-overview.md)、[01-net-skbuff.md](./01-net-skbuff.md)、[11-net-udp.md](./11-net-udp.md)(对照 UDP 的无连接模型)。

**有意不在本篇展开**:`tcp_metrics`、`tcp_fastopen`(除握手流程外的 cookie 机制)、`tcp_ulp`/`tls`、`tcp_ao`、`mptcp`、`tcp_bpf`/sockmap、`tcp_plb`、`tcp_recovery.c`(RACK/TLP 算法)、`tcp_cong.c` 与各 CA 算法、`tcp_diag` 的 `inet_diag` 协议细节。

## 7. 参考资料

- `Documentation/networking/ip-sysctl.rst` —— `net.ipv4.tcp_*` 全部 sysctl 的官方解释
- `Documentation/networking/proc_net_tcp.rst` —— `/proc/net/tcp` 字段含义
- `Documentation/networking/tcp-thin.rst` —— 细流(`tcp_thin_lto`/`tcp_thin_dupack`)的说明
- `Documentation/networking/tcp_ao.rst` —— TCP-AO(RFC5925)
- `Documentation/networking/net_cachelines/tcp_sock.rst` —— `struct tcp_sock` 的 cacheline 布局(源码注释要求加字段时同步更新);同目录还有 `inet_connection_sock.rst`、`inet_sock.rst`
- `Documentation/networking/mptcp.rst` —— MPTCP(本篇未展开)
- 本系列:[00-net-overview.md](./00-net-overview.md)、[01-net-skbuff.md](./01-net-skbuff.md)、[03-net-tx-rx.md](./03-net-tx-rx.md)、[04-net-socket.md](./04-net-socket.md)、[06-net-ip.md](./06-net-ip.md)、[07-net-route.md](./07-net-route.md)、[08-net-neighbour.md](./08-net-neighbour.md)、[10-net-tcp-cong.md](./10-net-tcp-cong.md)、[11-net-udp.md](./11-net-udp.md)、[13-net-netfilter.md](./13-net-netfilter.md)
- 其他目录:[19-lock.md](../sync/19-lock.md)、[20-rcu.md](../sync/20-rcu.md)、[21-workqueue.md](../sync/21-workqueue.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[05-sched.md](../process/05-sched.md)、[08-softirq.md](../interrupt/08-softirq.md)
