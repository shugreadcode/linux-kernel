# 00 网络协议栈整体架构

> **对应源码**:`net/socket.c`、`net/core/`(`dev.c`、`skbuff.c`、`sock.c`、`neighbour.c`、`rtnetlink.c`、`net_namespace.c`、`gro.c`、`gso.c`)、`net/ipv4/`(`af_inet.c`、`ip_input.c`、`ip_output.c`、`tcp*.c`、`udp.c`、`route.c`)、`net/sched/sch_generic.c`、`net/netfilter/core.c`、`net/netlink/af_netlink.c`、`net/xdp/`、`include/linux/netdevice.h`、`include/net/sock.h`、`include/net/net_namespace.h`、`include/net/hotdata.h`
> **内核版本**:v7.3.9

## 1. 概述

网络协议栈要解决的问题是:**把用户进程交给内核的字节流可靠(或不可靠但高效)地送到另一台主机的进程**,中间跨越 socket 抽象、传输层协议、网络层寻址与路由、链路层邻居解析、流量整形,最后交给网卡驱动;反方向则把网卡收到的帧逐层上交到进程。它还要提供一整套**控制面**(配置设备、地址、路由、规则、队列)和若干**旁路**(netfilter、tc、XDP),让同一份数据面可以被策略 arbitrarily 地改写。

Linux 把这套东西放在 `net/` 下:`net/` 本身约 130 万行 C 代码(含头文件),分成 68 个子目录;与它直接配套的网卡驱动在 `drivers/net/ethernet/<vendor>/`(106 个厂商目录)。整个协议栈在内核中的位置是:

- **向上**:通过 `net/socket.c` 暴露 BSD socket 系统调用(`socket(2)`、`sendmsg(2)` …),socket 同时也是一个 VFS 文件;
- **向下**:通过 `struct net_device` 与 `netdev_ops` 对接 `drivers/net/` 中的驱动,收包入口是 NAPI 轮询,发包出口是 `ndo_start_xmit`;
- **横向**:依赖软中断(`NET_TX_SOFTIRQ`/`NET_RX_SOFTIRQ`)、RCU、per-CPU 变量、slab/page_pool 等基础设施。

本篇是 `docs/net/` 系列的总览:给出分层结构、贯穿收发的两条主干路径、初始化顺序、协议栈级的核心对象与分发表、命名空间、控制面与旁路的分布,以及各子模块的索引;每个子模块的细节在 01–14 篇展开。

### 1.1 分层架构

```mermaid
flowchart TD
    U["用户态进程<br/>socket / sendmsg / recvmsg / setsockopt"]
    V["VFS + socket 文件<br/>net/socket.c:__sys_socket、sock_read_iter、sock_sendmsg"]
    P["协议族与协议实现层<br/>net/ipv4/af_inet.c(inet_create、inetsw_array)<br/>net/ipv4/tcp*.c、udp.c、raw.c、ping.c<br/>net/ipv6/*(对照)<br/>net/unix、net/packet、net/netlink"]
    I["IP 层<br/>net/ipv4/ip_input.c、ip_output.c、ip_forward.c<br/>ICMP、分片/重组、选项、devinet"]
    R["路由与邻居<br/>net/ipv4/route.c、fib_*.c、nexthop.c<br/>net/core/neighbour.c、net/ipv4/arp.c、net/ipv6/ndisc.c"]
    D["设备核心层<br/>net/core/dev.c(dev_queue_xmit、net_rx_action)<br/>net/core/skbuff.c、page_pool.c、net/sched/sch_generic.c"]
    X["旁路与控制面<br/>net/netfilter(钩子)、net/sched(qdisc/classifier)<br/>net/core/filter.c + net/xdp(XDP/BPF)<br/>net/netlink + net/core/rtnetlink.c、sysctl、/proc"]
    K["网卡驱动<br/>drivers/net/ethernet/<vendor>/"]
    H["硬件:网卡 / 交换机 / 对端主机"]
    U --> V --> P --> I --> R --> D --> K --> H
    X -.-> P
    X -.-> I
    X -.-> D
    X -.-> K
```

| 层 | 职责 | 代表文件 | 本系列文档 |
| -- | ---- | -------- | ---------- |
| socket 层 | 把 fd 映射到 `struct socket`/`struct sock`,分发到协议族的 `proto_ops`;通用 socket 选项;`struct sock` 生命周期与锁 | `net/socket.c`、`net/core/sock.c` | [04-net-socket.md](./04-net-socket.md) |
| 数据载体 | `sk_buff` 的布局、分配/释放/克隆/分段;`page_pool` 与 `netmem` | `net/core/skbuff.c`、`net/core/page_pool.c` | [01-net-skbuff.md](./01-net-skbuff.md) |
| 传输层 | TCP 连接/收发/拥塞控制;UDP/RAW/PING | `net/ipv4/tcp*.c`、`net/ipv4/udp.c`、`raw.c`、`ping.c` | [09-net-tcp.md](./09-net-tcp.md)、[10-net-tcp-cong.md](./10-net-tcp-cong.md)、[11-net-udp.md](./11-net-udp.md) |
| 网络层 | IP 输入/输出/转发/分片、ICMP、地址管理;IPv6 对照 | `net/ipv4/ip_input.c`、`ip_output.c`、`icmp.c`、`devinet.c` | [06-net-ip.md](./06-net-ip.md) |
| 路由 | FIB(LC-trie)、策略路由、nexthop、`rtable`/`dst` | `net/ipv4/route.c`、`fib_trie.c`、`fib_semantics.c`、`nexthop.c` | [07-net-route.md](./07-net-route.md) |
| 邻居 | L3 地址到 L2 地址的解析与状态机;ARP/NDISC | `net/core/neighbour.c`、`net/ipv4/arp.c`、`net/ipv6/ndisc.c` | [08-net-neighbour.md](./08-net-neighbour.md) |
| 设备核心 | `net_device` 注册/状态/队列/NAPI 对象;收发主干与 GRO/GSO/TSO | `net/core/dev.c`、`gro.c`、`gso.c`、`tso.c` | [02-net-device.md](./02-net-device.md)、[03-net-tx-rx.md](./03-net-tx-rx.md) |
| 流量控制 | qdisc/class/filter/action 对象模型与 tc | `net/sched/` | [12-net-sched.md](./12-net-sched.md) |
| 防火墙/NAT | netfilter 钩子、conntrack、NAT、xtables、nftables | `net/netfilter/`、`net/ipv4/netfilter/` | [13-net-netfilter.md](./13-net-netfilter.md) |
| XDP/BPF | XDP 程序、redirect、AF_XDP;BPF 网络钩子总览 | `net/core/xdp.c`、`net/core/filter.c`、`net/xdp/` | [14-net-xdp.md](./14-net-xdp.md) |
| 控制面 | netlink 协议族、genetlink、rtnetlink;nlmsg/nla 格式 | `net/netlink/`、`net/core/rtnetlink.c` | [05-net-netlink.md](./05-net-netlink.md) |

**一个贯穿全栈的约定**:每一层只认自己的"下一跳"对象 —— socket 层只认 `sock->sk_prot->sendmsg`,传输层只认 `ip_queue_xmit()`/`dst`,IP 层只认 `dst->output`,邻居层只认 `neigh->ops->output`,设备层只认 `dev->netdev_ops->ndo_start_xmit`。层与层之间通过函数指针和 `sk_buff` 中的元数据(`skb->_skb_refdst`、`skb->dev`、`skb->cb[]`、`skb->transport_header`)衔接,而不是直接互相 include。这是协议栈能用一套核心代码同时服务 IPv4/IPv6/多种 L4 的根本原因。

### 1.2 一个 TCP 段的两条旅程

**发送方向(应用 → 驱动)**,以 IPv4 TCP 为例:

```text
write(2)/sendmsg(2)
  └─ net/socket.c: sock_write_iter()/__sys_sendmsg() → sock_sendmsg()
      └─ net/ipv4/af_inet.c: inet_sendmsg() → sk->sk_prot->sendmsg
          └─ net/ipv4/tcp.c:1119(tcp_sendmsg_locked)     把用户数据拷进 write_queue
              └─ net/ipv4/tcp_output.c:2964(tcp_write_xmit)  拥塞窗口/发送窗口/pacing/Nagle 检查
                  └─ tcp_output.c:1731(tcp_transmit_skb)      构造 TCP 头、选项、校验和
                      └─ net/ipv4/ip_output.c:545(ip_queue_xmit) → :462(__ip_queue_xmit)
                          └─ ip_output.c:427(ip_output) → :317(ip_finish_output) → :199(ip_finish_output2)
                              └─ include/net/neighbour.h:547(neigh_output)   解析下一跳 L2 地址(ARP)
                                  └─ include/linux/netdevice.h:3476(dev_queue_xmit)
                                      └─ net/core/dev.c:4885(__dev_queue_xmit)
                                          ├─ net/core/dev.c:4286(__dev_xmit_skb)  → net/sched/sch_generic.c:479(__qdisc_run)
                                          └─ net/sched/sch_generic.c:383(sch_direct_xmit)
                                              └─ net/core/dev.c:3974(dev_hard_start_xmit) → dev->netdev_ops->ndo_start_xmit
```

**接收方向(驱动 → 应用)**:

```text
网卡中断 / NAPI
  └─ net/core/dev.c:6855(__napi_schedule)        挂到本 CPU softnet_data->poll_list,raise NET_RX_SOFTIRQ
      └─ net/core/dev.c:8093(net_rx_action)      软中断上下文,受 netdev_budget 限制
          └─ net/core/dev.c:7965(napi_poll)      调用驱动的 napi->poll
              └─ include/linux/netdevice.h:4360(napi_gro_receive) → net/core/gro.c:497(dev_gro_receive)
                  └─ net/core/dev.c:6599(netif_receive_skb) → :6440(__netif_receive_skb)
                      └─ net/core/dev.c:6105(__netif_receive_skb_core)
                          ├─ tc ingress / nf_ingress / generic XDP / rx_handler
                          └─ net/core/dev.c:6339(__netif_receive_skb_one_core) → :6347 INDIRECT_CALL_INET(pt_prev->func, ipv6_rcv, ip_rcv, ...)
                              └─ net/ipv4/ip_input.c:609(ip_rcv) → :484(ip_rcv_finish) → :256(ip_local_deliver)
                                  └─ ip_input.c:235(ip_local_deliver_finish) → :189(ip_protocol_deliver_rcu)
                                      └─ net/ipv4/tcp_ipv4.c:2080(tcp_v4_rcv) → :1838(tcp_v4_do_rcv)
                                          └─ net/ipv4/tcp_input.c:6550(tcp_rcv_established) → :5640(tcp_data_queue)
                                              └─ sk->sk_data_ready → sock_def_readable()  唤醒等待的进程
                                                  └─ net/ipv4/tcp.c:2670(tcp_recvmsg_locked) → :1169(sock_recvmsg)
```

两条路径上的每一站都对应本系列的一篇文档;上面括号里的"文件:行号(函数)"都用 `rg -n` 核实过,可直接作为阅读入口。

### 1.3 核心对象一览

| 对象 | 定义位置 | 一句话职责 | 详见 |
| ---- | -------- | ---------- | ---- |
| `struct sk_buff` | `include/linux/skbuff.h` | 一个包在内核中的全部表示:线性区 + 页片段 + 元数据;收发路径上所有层共享 | 01 |
| `struct net_device` | `include/linux/netdevice.h` | 一块网卡(或虚拟设备):状态、特性、队列、`netdev_ops`、NAPI 链表 | 02 |
| `struct netdev_queue` / `netdev_rx_queue` | `include/linux/netdevice.h` | 发送队列(挂 qdisc、`xmit_lock`、BQL)与接收队列(RPS/XPS、sysfs) | 02/03 |
| `struct napi_struct` | `include/linux/netdevice.h` | 一个轮询实例:`poll` 回调、`poll_list`、GRO 节点 `gro` | 02/03 |
| `struct softnet_data` | `include/linux/netdevice.h:3625` | 每 CPU 的收发状态:`poll_list`、`input_pkt_queue`、`process_queue`、`backlog` | 03 |
| `struct net_hotdata` | `include/net/hotdata.h:19` | 只读热数据:TCP/UDP 的 `net_protocol`/`net_offload`、`skbuff_cache`、budget 值 | 03/09 |
| `struct Qdisc` | `include/net/sch_generic.h` | 队列规则:`enqueue`/`dequeue`、`flags`、`dev_queue` | 12 |
| `struct dst_entry` / `struct rtable` | `include/net/dst.h`、`include/net/route.h` | 路由结果:`dev`、`input`/`output`、metrics、`lwtstate` | 07 |
| `struct neighbour` | `include/net/neighbour.h` | 下一跳 L2 地址与 NUD 状态 | 08 |
| `struct socket` / `struct sock` | `include/linux/net.h`、`include/net/sock.h` | socket 层与协议层的两个端点对象 | 04 |
| `struct tcp_sock` / `inet_connection_sock` | `include/linux/tcp.h`、`include/net/inet_connection_sock.h` | TCP 连接全部状态:窗口、序号、cwnd、定时器 | 09/10 |
| `struct netlink_sock` | `net/netlink/af_netlink.h` | netlink 端点:portid、组播掩码、dump 上下文 | 05 |
| `struct nf_conn` | `include/net/netfilter/nf_conntrack.h` | 一条连接跟踪表项 | 13 |
| `struct xdp_buff` / `xdp_frame` | `include/net/xdp.h` | XDP 程序看到的包;redirect 时用的帧 | 14 |
| `struct net` | `include/net/net_namespace.h:62` | 一个网络命名空间的全部 per-netns 状态 | 本篇 §3.7 |

### 1.4 v7.3.9 与"教科书内核"的命名差异

本仓库的 v7.3.9 相比常见的 5.x/6.x 资料有不少改名和重组。读源码时若按旧名 `rg` 不到,先查下面这张表(每条都在对应篇章中有详细说明):

| 旧名/旧说法 | v7.3.9 实际情况 | 所在篇 |
| ----------- | --------------- | ------ |
| `skbuff_head_cache` | `net_hotdata.skbuff_cache`(`include/net/hotdata.h`) | 01 |
| netmem 头文件在 include/linux/ 下 | 实际为 `include/net/netmem.h` | 01 |
| `skb->xmit_more` | `netdev_xmit_more()`(`include/linux/netdevice.h:5425`;非 RT 用每 CPU `softnet_data.xmit.more`,RT 用 `current->net_xmit.more`) | 03 |
| `__dev_xmit_skb()` 用 `skb->next` 串包 | 用 llist `defer_list` 批处理 | 03 |
| `napi_struct.gro_list`/`gro_hash` | `napi_struct.gro`(`struct gro_node`) | 02/03 |
| `dev_open()`/`dev_close()`/`dev_change_flags()` | `netif_*()` + `net/core/dev_api.c` 包装 | 02 |
| `netlink_sock.nl_pid`、`nl_table[].nl_kern_sock` | `portid`;内核 socket 以 portid 0 入同一 rhashtable | 05 |
| 逐条 `rtnl_register()` | `rtnl_register_many()` | 05 |
| `net_protocol.early_demux` 字段 | 已删除;`udp_v4_early_demux()` 仍由 `ip_rcv_finish_core()` 直接调用 | 06/11 |
| 输出分片在 `ip_fragment.c` | `ip_fragment()`/`ip_do_fragment()` 在 `net/ipv4/ip_output.c` | 06 |
| 独立的 sock_common 头文件 | 不存在;`sock_common` 在 `include/net/sock.h` | 04 |
| `sock_init()` 在 `start_kernel()` 中 | `core_initcall(sock_init)`(`net/socket.c:3438`) | 本篇 |
| `snd_wl2`、`__inet_hash_nolisten`、`tcp_rcvspace_adjust` | 由 `snd_wl1`+`snd_wnd` 表达;`inet_ehash_nolisten`;`tcp_rcv_space_adjust` | 09 |
| `tcp_tasklet_func`(TSQ tasklet) | 改走 `system_bh_wq` 工作队列 | 09/10 |
| 独立的 tcp_rate.c | 已删除,速率采样拆入 `tcp_input.c`/`tcp_output.c`/`tcp.c` | 10 |
| FACK | 已删除 | 10 |
| `udp_sock.corkflag` | `udp_flags` 位图;UDP-Lite 协议实现已整体删除 | 11 |
| `neigh_ops.hh_output`/`queue_xmit` | `neigh_ops` 只有 `solicit`/`error_report` 等;`hh_cache` 仅 `hh_len`/`hh_lock`/`hh_data` | 08 |
| `register_netevent_notifier()` 之外的名字 | 实际为 `register_netevent_notifier()`,事件仅 6 种 | 08 |
| `xdp_rxq_info.napi`、`xdp_frame.mem` | `napi` 字段已删;`mem` 改为 `mem_type` | 14 |
| per-CPU `bpf_redirect_info` | 每任务 `struct bpf_net_context` | 14 |
| `ingress_enqueue()`/`clsact_enqueue()` | 由 `mini_Qdisc` + `mini_Qdisc_pair_swap()` 机制替代 | 12 |
| `nf_conntrack_l3proto_register()`/`l4proto_register()` | 已删除,L3/L4 proto 以静态表注册 | 13 |

## 2. 关键数据结构:协议栈级的"全局状态"

单篇文档讲的是各自的对象;这里只列**横跨所有层**的三类全局状态:每个命名空间一份的 `struct net`、每个 CPU 一份的 `softnet_data`、以及四张全局分发表。

### 2.1 `struct net`:每个网络命名空间一份

`include/net/net_namespace.h:62`

```c
struct net {
	refcount_t		passive;	/* To decide when the network
						 * namespace should be freed.
						 */
	/* ... */
	unsigned int		dev_base_seq;	/* protected by rtnl_mutex */
	atomic_t		dev_unreg_pending; /* devices in netdev_run_todo() */
	u32			ifindex;
	/* ... */
	struct ns_common	ns;
	/* ... */
	struct list_head 	dev_base_head;
	struct proc_dir_entry 	*proc_net;
	struct proc_dir_entry 	*proc_net_stat;
	/* ... */
	struct sock 		*rtnl;			/* rtnetlink socket */
	struct sock		*genl_sock;
	/* ... */
	struct hlist_head 	*dev_name_head;
	struct hlist_head	*dev_index_head;
	struct xarray		dev_by_index;
	struct raw_notifier_head	netdev_chain;
	/* ... */
	struct net_device       *loopback_dev;          /* The loopback */
	/* ... */
	struct netns_core	core;
	struct netns_mib	mib;
	struct netns_ipv4	ipv4;
	struct netns_ipv6	ipv6;
	struct netns_nf		nf;
	struct netns_ct		ct;
	struct netns_nftables	nft;
	struct netns_bpf	bpf;
	struct netns_xfrm	xfrm;
	struct netns_xdp	xdp;
	/* ... */
};
```

字段分四组:

| 分组 | 字段 | 含义 | 消费者 |
| ---- | ---- | ---- | ------ |
| 命名空间本体 | `passive`/`active` 引用计数、`ns`、`user_ns`、`ucounts`、`list`/`exit_list`、`net_cookie` | 生命周期与归属;`list` 挂在全局 `net_namespace_list` | [59-namespace.md](../process/59-namespace.md)、本篇 §3.7 |
| 设备索引 | `dev_base_head`(所有设备)、`dev_name_head`/`dev_index_head`(按名/按 ifindex 的哈希)、`dev_by_index`(xarray)、`netdev_chain`(通知链)、`loopback_dev`、`dev_base_seq` | `dev_get_by_name()`/`dev_get_by_index()`、`register_netdevice()`、`call_netdevice_notifiers()` | 02 |
| 控制面端点 | `rtnl`、`genl_sock`、`diag_nlsk`、`uevent_sock`、`sysctls`(`ctl_table_set`)、`proc_net`/`proc_net_stat` | rtnetlink/genetlink 的内核 socket、sysctl 与 `/proc/net` 的 per-netns 视图 | 05 |
| 子系统 per-netns 状态 | `core`、`mib`、`ipv4`(`netns_ipv4`:路由表、fnhe、sysctl、`fib_multipath`…)、`ipv6`、`nf`、`ct`、`nft`、`bpf`、`xfrm`、`xdp` 等 | 每个子系统用 `register_pernet_subsys()`/`register_pernet_device()` 注册自己的 `init`/`exit`,把自己的状态挂在 `struct net` 的对应字段上 | 06/07/13/14 |

### 2.2 每 CPU 状态:`softnet_data` 与 `net_hotdata`

- `struct softnet_data`(`include/linux/netdevice.h:3625`):`poll_list`(待轮询的 NAPI)、`input_pkt_queue`/`process_queue`(非 NAPI 路径的 backlog)、`backlog`(`backlog_napi`,其 `poll` 为 `process_backlog()`)、`completion_queue`/`output_queue`(发送完成与重新调度)、`xmit`(非 RT 内核下的 `netdev_xmit_more()` 状态位 `more`,`include/linux/netdevice.h:5425`;RT 内核改为 `current->net_xmit.more`)、`xfrm_backlog`。它在 `net_dev_init()` 中为每个可能的 CPU 初始化(见 §4.3)。
- `struct net_hotdata`(`include/net/hotdata.h:19`):只读的"热数据",把收发路径上频繁读取、几乎不写的全局变量集中到一个结构里,减少缓存行 misses:`tcp_protocol`/`udp_protocol`(`inet_init()` 填充)、`tcpv4_offload`/`udpv4_offload`、`offload_base`、`skbuff_cache`/`skbuff_fclone_cache`/`skb_small_head_cache`、`netdev_budget`/`netdev_budget_usecs`/`dev_tx_weight`/`dev_rx_weight`、`gro_normal_batch`、`max_backlog`、`qdisc_max_burst`、`sysctl_max_skb_frags` 等 —— sysctl 的值最终写到这里而不是散落的变量。

### 2.3 四张分发表

协议栈里"按类型分发"的地方很多,最重要的四张表决定了"一个 socket()/一个包 该交给谁":

| 表 | 位置 | 键 | 填充者 | 查找者 | 详见 |
| -- | ---- | -- | ------ | ------ | ---- |
| `net_families[]` | `net/socket.c` | `family`(`AF_INET`、`AF_NETLINK`…) | `sock_register()`(如 `inet_init()` 中 `sock_register(&inet_family_ops)`) | `__sock_create()`(`net/socket.c:1605`) | 04 |
| `inetsw[SOCK_MAX]` | `net/ipv4/af_inet.c` | `type`(`SOCK_STREAM`/`SOCK_DGRAM`/`SOCK_RAW`)+ `protocol` | `inet_register_protosw()`,数据来自 `inetsw_array[]`(`net/ipv4/af_inet.c:1161`:TCP、UDP、PING、RAW 四项) | `inet_create()`(`net/ipv4/af_inet.c:259`) | 04 |
| `inet_protos[]` | `net/ipv4/protocol.c` | IP 协议号(`IPPROTO_TCP`…) | `inet_add_protocol()`(`net/ipv4/protocol.c:32`),`inet_init()` 注册 ICMP/UDP/TCP/IGMP | `ip_protocol_deliver_rcu()`(`net/ipv4/ip_input.c:189`) | 06 |
| `ptype_base[]` / `ptype_all` | `net/core/dev.c`、`struct net` | `skb->protocol`(`ETH_P_IP`…)/"全部" | `dev_add_pack()`(`ip_packet_type`、`arp_packet_type`、packet socket) | `__netif_receive_skb_core()`(`net/core/dev.c:6105`) | 03 |

四张表层层筛选:`socket(AF_INET, SOCK_STREAM, IPPROTO_TCP)` 依次命中 `net_families[AF_INET]` → `inetsw[SOCK_STREAM]`(匹配 `protocol`)→ 得到 `tcp_prot` + `inet_stream_ops`;收包则按 `skb->protocol` → `ptype_base` → `ip_rcv` → `inet_protos[IPPROTO_TCP]` → `tcp_v4_rcv`。

### 2.4 `socket`、`sock`、`sk_buff`、`net_device` 的关系

```mermaid
flowchart LR
    F["struct file<br/>(VFS)"] -->|"file->private_data"| S["struct socket<br/>type / state / ops(proto_ops)"]
    S -->|"sock->sk"| K["struct sock<br/>(tcp_sock / udp_sock ...)<br/>sk_prot / sk_receive_queue / sk_lock"]
    K -. "skb->sk, skb_set_owner_w/r" .-> B["struct sk_buff<br/>head / data / frags / shinfo"]
    B -->|"skb->dev"| D["struct net_device<br/>flags / features / qdisc / netdev_ops"]
    D -->|"dev->_tx[]" Q["netdev_queue<br/>qdisc / xmit_lock / dql"]
    Q -->|"txq->qdisc"| T["struct Qdisc<br/>enqueue / dequeue"]
    B -->|"skb->_skb_refdst"| R["dst_entry / rtable<br/>dev / output / metrics"]
    R -->|"rt_gw4 / neigh_lookup"| N["struct neighbour<br/>ha / nud_state / ops->output"]
    N -->|"dev"| D
```

- `file → socket → sock` 是控制关系(一个 fd 一个 socket 一个 sock);`sock → sk_buff` 是所有权关系(`sk_wmem_alloc`/`sk_rmem_alloc` 记账,`skb->destructor` 回收)。
- `sk_buff → net_device → netdev_queue → Qdisc` 是发送路径的链路;`sk_buff → dst → neighbour → net_device` 是"选路后"的结果链。
- 这三组关系分别由 04、01、02/03/07/08 篇展开。

## 3. 核心流程

### 3.1 初始化顺序

网络栈**不**在 `start_kernel()` 里直接初始化,而是靠 initcall 分级完成:

| initcall 级别 | 函数 | 位置 | 做什么 |
| ------------- | ---- | ---- | ------ |
| `core_initcall` | `sock_init()` | `net/socket.c:3389`,注册于 `:3438` | `net_sysctl_init()`、`skb_init()`(创建 skbuff 缓存)、`init_inodecache()`、注册并挂载 `sock_fs_type`、`netfilter_init()`、`ptp_classifier_init()` |
| `subsys_initcall` | `net_dev_init()` | `net/core/dev.c:13606`,注册于 `:13712` | `/proc/net/dev`、netdev kobject、`ptype_base[]`、`register_pernet_subsys(&netdev_net_ops)`、每 CPU `softnet_data` 初始化、backlog 线程、`loopback_net_ops` |
| `subsys_initcall` | `neigh_init()` | `net/core/neighbour.c`,注册于 `:3978` | 注册 `neigh_table` 哈希表与 GC 工作队列 | 08 |
| `subsys_initcall` | `pktsched_init()` | `net/sched/sch_api.c:2562` | 注册 qdisc/class/filter 的 rtnetlink 处理器 | 12 |
| `fs_initcall` | `inet_init()` | `net/ipv4/af_inet.c:1884`,注册于 `:2019` | 见 §4.2:`proto_register`×4、`sock_register`、`inet_add_protocol`×4、`inet_register_protosw`、`arp_init`、`ip_init`、`tcp_init`、`udp_init`…、`dev_add_pack(&ip_packet_type)` |
| `fs_initcall` | `xsk_init()` | `net/xdp/xsk.c:2304` | 注册 `AF_XDP` 协议族 | 14 |
| `late_initcall` | `sch_default_qdisc()`、`bpf_kfunc_init()`、`init_subsystem()` | `net/sched/sch_api.c:255`、`net/core/filter.c:13026`/`:13091` | 设置默认 qdisc、BPF kfunc/子系统 | 12/14 |

`sock_init()` 自己的注释写得很明白("The real protocol initialization is performed in later initcalls"):它只搭基础设施,协议在更晚的级别里注册。驱动则在 `device_initcall`/模块加载时调用 `register_netdevice()`,此时 `dev_boot_phase` 已为 0,设备走异步的 `netdev_run_todo()` 路径(02 篇 §3)。

### 3.2 创建一个 TCP socket

```text
socket(AF_INET, SOCK_STREAM, IPPROTO_TCP)
  └─ net/socket.c:1813(__sys_socket)
      ├─ :1732(sock_create) → :1605(__sock_create)
      │     ├─ rcu_dereference(net_families[AF_INET]) → inet_family_ops.create = inet_create()
      │     │     └─ net/ipv4/af_inet.c:259(inet_create):遍历 inetsw[SOCK_STREAM] 匹配 protocol
      │     │           → answer->prot = &tcp_prot, answer->ops = &inet_stream_ops
      │     │           → sk_alloc() 分配 struct tcp_sock → sk->sk_prot->init = tcp_v4_init_sock()
      │     └─ sock->ops = answer->ops
      └─ :578(sock_map_fd) → :550(sock_alloc_file) → fd_install()
```

从此 `fd` → `file` → `socket` → `sock`,`sock->ops` 是 `inet_stream_ops`(`net/ipv4/af_inet.c:1059`),`sk->sk_prot` 是 `tcp_prot`(`net/ipv4/tcp_ipv4.c:3358`)。后续 `sendmsg` 走 `inet_sendmsg()`(`:856`)→ `tcp_sendmsg`,`recvmsg` 走 `inet_recvmsg()`(`:883`)→ `tcp_recvmsg。` 详见 04 篇。

### 3.3 发送路径的分层检查点

§1.2 的发送链路上,每一站都做一类"检查",理解这些检查点比记住函数名更重要:

| 检查点 | 函数 | 检查什么 | 失败/等待时的行为 | 详见 |
| ------ | ---- | -------- | ------------------ | ---- |
| socket 层 | `sock_sendmsg()` | `sock->ops`、`msg->msg_name`、`flags` | 返回负 errno | 04 |
| TCP 发送 | `tcp_sendmsg_locked()`(`tcp.c:1119`) | 连接状态、`sk_err`、发送缓冲(`sk_stream_wait_memory`)、`sk_wmem_queued` | 阻塞等待 `sk_write_space` 或 `-EAGAIN` | 09 |
| 拥塞/窗口 | `tcp_write_xmit()`(`tcp_output.c:2964`) | `tcp_cwnd_test`(`:2324`)、发送窗口、`tcp_pacing_check`(`:2815`)、Nagle、TSO 分段数 | 停止发送,等 ACK 或 pacing 定时器 | 09/10 |
| 路由 | `ip_queue_xmit()` → `ip_route_output_flow()`(`route.c:2976`) | 是否有缓存路由、`dst->obsolete`、`dst_check` | 重新 `fib_lookup` | 07 |
| 分片/MTU | `ip_finish_output()`(`ip_output.c:317`) | `skb->len > mtu`、GSO 能力、DF 标志 | `ip_fragment()`(`:575`)或丢包并发 ICMP | 06 |
| 邻居 | `neigh_output()`(`neighbour.h:547`) | `neigh->nud_state` 是否 `NUD_VALID` | `neigh_resolve_output()` 发 ARP 并把 skb 排入 `arp_queue` | 08 |
| 队列规则 | `__dev_xmit_skb()`(`dev.c:4286`) | `q->enqueue` 是否存在、`qdisc_run_begin`、`TCQ_F_NOLOCK` | 入队后 `__qdisc_run()`,或直接 `sch_direct_xmit()` | 03/12 |
| 驱动 | `dev_hard_start_xmit()`(`dev.c:3974`) | `netif_xmit_stopped`、`ndo_start_xmit` 返回值、`NETDEV_TX_BUSY` | `dev_requeue_skb()` 或丢包 | 03 |
| 特性协商 | `validate_xmit_skb()`(`dev.c:4102`) | `netif_skb_features`、`skb_needs_linearize`、`skb_checksum_help`、GSO 回调 | 软件 GSO(`__skb_gso_segment`,`gso.c:88`)或丢包 | 03 |

### 3.4 接收路径的分层检查点

| 检查点 | 函数 | 检查什么 | 详见 |
| ------ | ---- | -------- | ---- |
| NAPI 调度 | `napi_schedule()` → `__napi_schedule()`(`dev.c:6855`) | `napi_schedule_prep()`:`NAPI_STATE_SCHED`/`NAPI_STATE_DISABLE` | 02/03 |
| 软中断预算 | `net_rx_action()`(`dev.c:8093`) | `netdev_budget`、`netdev_budget_usecs`、`need_resched` | 03 |
| 驱动轮询 | `napi_poll()`(`dev.c:7965`) | `napi->poll` 返回值、`budget`、`gro_normal_list` 批量上送 | 03 |
| GRO 合并 | `dev_gro_receive()`(`gro.c:497`) | 同一 flow、`gso_size`、校验和、header 一致性 | 03 |
| 协议分发 | `__netif_receive_skb_core()`(`dev.c:6105`) | VLAN、`rx_handler`、tc ingress、`nf_ingress`、generic XDP、`ptype_all`(抓包)、`ptype_base[protocol]` | 03 |
| IP 合法性 | `ip_rcv()`(`ip_input.c:609`) | 版本、头长度、校验和、`skb->pkt_type`、长度、`nf_hook(PRE_ROUTING)` | 06 |
| 路由决策 | `ip_rcv_finish()`(`:484`) | `ip_route_input_noref` → 本机/转发/丢弃;`ip_forward()`(`ip_forward.c:83`) | 06/07 |
| L4 分发 | `ip_local_deliver_finish()`(`:235`) → `inet_protos[]` | `raw_local_deliver`、`ipprot->handler` | 06/11 |
| TCP 查找与状态 | `tcp_v4_rcv()`(`tcp_ipv4.c:2080`) | ehash 查找、TIME_WAIT、syncookie、`tcp_filter`、`tcp_v4_do_rcv()`(`:1838`)、`tcp_rcv_established()`(`tcp_input.c:6550`) | 09 |
| 接收队列 | `tcp_data_queue()`(`tcp_input.c:5640`) | 序号、窗口、乱序、`sk_rcvbuf`、`tcp_data_ready` | 09 |
| 唤醒 | `sock_def_readable()` → `tcp_recvmsg_locked()`(`tcp.c:2670`) | `sk_wait_data`、信号、`MSG_PEEK` | 04/09 |

### 3.5 控制面:用户态如何配置协议栈

```mermaid
flowchart LR
    U["ip / tc / ss / ethtool / 自定义程序"]
    N["netlink AF_NETLINK<br/>net/netlink/af_netlink.c"]
    R["rtnetlink RTM_*<br/>net/core/rtnetlink.c"]
    G["genetlink<br/>net/netlink/genetlink.c"]
    S["sysctl /proc/sys/net/**<br/>net/core/sysctl_net_core.c、net/ipv4/sysctl_net_ipv4.c"]
    O["ioctl SIOC*<br/>net/core/dev_ioctl.c"]
    P["/proc/net/*<br/>net/core/net-procfs.c 等"]
    N --> R
    N --> G
    R --> D["net_device 注册/地址/路由/邻居/qdisc"]
    R --> F["FIB / fib_rules / nexthop"]
    R --> Q["Qdisc / tcf_block"]
    G --> E["ethtool / devlink / netdev-genl / psample"]
    S --> H["net_hotdata / netns_ipv4 / neigh_parms ..."]
    O --> D
    U --> N
    U --> S
    U --> O
    U --> P
```

四条入口中 netlink 是主通道:`rtnl_lock`(`rtnl_mutex`)串行化所有 `RTM_*` 的 `doit` 回调,`RTNL_FLAG_DOIT_UNLOCKED` 的处理器可以并行(05 篇 §3.8)。rtnetlink 之上,设备(`rtnl_link_ops`)、IPv4 地址(`inet_rtm_newaddr`)、路由(`inet_rtm_newroute`)、邻居(`RTM_*NEIGH`)、qdisc(`tc_modify_qdisc`)各自注册一张 handler 表。sysctl 是"参数"入口,ioctl 是历史入口(仍在 `SIOCGIF*`/`SIOCSIF*` 使用),`/proc/net` 是只读观测入口。

### 3.6 旁路:netfilter、tc、XDP 在主干上的位置

```text
发送(sendmsg → ndo_start_xmit)                       接收(ndo_start_xmit 的对端 → recvmsg)
  tcp_sendmsg_locked                                   驱动 NAPI → net_rx_action
    └ tcp_transmit_skb                                   └ __netif_receive_skb_core
        └ ip_queue_xmit                                      ├ generic XDP(do_xdp_generic)      ← 14
            └ ip_local_out                                   ├ rx_handler(macvlan/bridge/bonding)
                ├ NF_INET_LOCAL_OUT          ← 13            ├ tc ingress(sch_handle_ingress)    ← 12
                └ ip_output                                   ├ nf_ingress                        ← 13
                    └ ip_finish_output                        └ ptype_base[ETH_P_IP] → ip_rcv
                        └ ip_finish_output2                         ├ NF_INET_PRE_ROUTING          ← 13
                            └ neigh_output                             └ ip_rcv_finish → ip_route_input
                                └ dev_queue_xmit                             ├ 本机: ip_local_deliver
                                    ├ nf_hook_egress       ← 13              │   └ NF_INET_LOCAL_IN   ← 13
                                    ├ sch_handle_egress    ← 12              │       └ tcp_v4_rcv
                                    └ __dev_xmit_skb(qdisc)← 12              └ 转发: ip_forward
                                        └ sch_direct_xmit                             ├ NF_INET_FORWARD     ← 13
                                            └ dev_hard_start_xmit                       └ ip_output → POST_ROUTING
                                                ├ 驱动 XDP(TX 侧 xdp_xmit)← 14
                                                └ ndo_start_xmit
  驱动收包上下文: 驱动 XDP(ndo_bpf 加载的程序,在 skb 分配之前)  ← 14
```

三类旁路的根本区别:

| 旁路 | 执行位置 | 看到的数据结构 | 典型用途 | 开销 |
| ---- | -------- | -------------- | -------- | ---- |
| **XDP** | 驱动 NAPI 轮询内、`skb` 分配之前(或 generic 模式下 `__netif_receive_skb_core` 开头) | `xdp_buff`(无 skb) | DDoS 过滤、负载均衡、AF_XDP 零拷贝 | 最低 |
| **tc ingress/egress/qdisc** | `__netif_receive_skb_core` 开头 / `__dev_queue_xmit` 中 | `sk_buff` | 分类、标记、限速、整形、镜像 | 中 |
| **netfilter** | IP 层的五个钩子点 | `sk_buff` + `nf_hook_state` | 防火墙、NAT、conntrack | 中高 |

### 3.7 网络命名空间

`struct net` 的生命周期由 `net/core/net_namespace.c` 管理,核心是 **pernet 操作链表**:

- `pernet_list`(`net_namespace.c:35`):所有已注册的 `struct pernet_operations`,以 `first_device`(`:36`)为界,前面是 `register_pernet_subsys()` 注册的"子系统"操作,后面是 `register_pernet_device()` 注册的"设备"操作(`:1444`、`:1490`)。设备类操作在 `net_dev_init()` 之后才允许注册,因为它们依赖设备核心。
- 创建:`copy_net_ns()`(`:557`)在 `clone(2)`/`unshare(2)` 带 `CLONE_NEWNET` 时被 `copy_namespaces()` 调用 → `net_alloc()` → `setup_net()`(`:438`,见 §4.4)按 `pernet_list` 顺序逐个调用 `ops->init(net)`,失败则逆序 `ops_exit_list()` 回滚。
- 销毁:最后一个引用 `put_net()` → `__put_net()` 把 net 挂到 `cleanup_list` llist 并调度 `net_cleanup_work`;`cleanup_net()`(`:673`)在 `netns_wq` 工作队列中**批量**处理待删命名空间:先从 `net_namespace_list` 摘除并标记 `is_dying`,再用 `ops_undo_list(&pernet_list, NULL, &net_exit_list, true)` 逆序调用 `ops->exit`,然后 `rcu_barrier()` 等待 RCU 读者退出,最后释放 `struct net`。
- 没有开启 `CONFIG_NET_NS` 时整个系统只有一个 `init_net`,`copy_net_ns()` 退化为 `get_net(old_net)`。

每个子系统注册的 pernet 操作,就是它把 per-netns 状态挂到 `struct net` 上的时机:IPv4 在 `fib_net_init`/`devinet_init_net` 中初始化 `net->ipv4`,netfilter 初始化 `net->nf`/`net->ct`,XDP 初始化 `net->xdp`,以此类推。命名空间的总体框架见 [59-namespace.md](../process/59-namespace.md)。

## 4. 关键代码走读

### 4.1 `net/socket.c:3389(sock_init)` —— 只搭基础设施

```c
static int __init sock_init(void)
{
	int err;
	/* Initialize the network sysctl infrastructure. */
	err = net_sysctl_init();
	if (err)
		goto out;

	/* Initialize skbuff SLAB cache */
	skb_init();

	/* Initialize the protocols module. */
	init_inodecache();

	err = register_filesystem(&sock_fs_type);
	if (err)
		goto out;
	sock_mnt = kern_mount(&sock_fs_type);
	/* ... */

	/* The real protocol initialization is performed in later initcalls. */
#ifdef CONFIG_NETFILTER
	err = netfilter_init();
	/* ... */
#endif

	ptp_classifier_init();
out:
	return err;
	/* ... */
}
```

- `net_sysctl_init()` 先于一切:后面所有子系统的 sysctl 表都注册到这张全局表里。
- `skb_init()` 创建 `net_hotdata.skbuff_cache` 等 slab(01 篇),这是整个收发路径的内存基础,必须在任何协议注册之前完成。
- `register_filesystem(&sock_fs_type)` + `kern_mount()` 建立 sockfs,使 `socket()` 返回的 fd 背后有一个真正的 inode(04 篇 §3)。
- 注释明确说明协议本身在后续 initcall 中初始化,这就是为什么 `core_initcall` 级别里看不到任何 `proto_register`。

### 4.2 `net/ipv4/af_inet.c:1884(inet_init)` —— 注册的顺序本身就是依赖关系

```c
static int __init inet_init(void)
{
	struct inet_protosw *q;
	struct list_head *r;
	int rc;

	sock_skb_cb_check_size(sizeof(struct inet_skb_parm));

	raw_hashinfo_init(&raw_v4_hashinfo);

	rc = proto_register(&tcp_prot, 1);
	/* ... udp_prot / raw_prot / ping_prot 同样注册 ... */

	/* Tell SOCKET that we are alive... */
	(void)sock_register(&inet_family_ops);

#ifdef CONFIG_SYSCTL
	ip_static_sysctl_init();
#endif

	/* Add all the base protocols. */
	if (inet_add_protocol(&icmp_protocol, IPPROTO_ICMP) < 0)
		pr_crit("%s: Cannot add ICMP protocol\n", __func__);

	net_hotdata.udp_protocol = (struct net_protocol) {
		.handler =	udp_rcv,
		.err_handler =	udp_err,
		.no_policy =	1,
	};
	if (inet_add_protocol(&net_hotdata.udp_protocol, IPPROTO_UDP) < 0)
		pr_crit("%s: Cannot add UDP protocol\n", __func__);

	net_hotdata.tcp_protocol = (struct net_protocol) {
		.handler	=	tcp_v4_rcv,
		.err_handler	=	tcp_v4_err,
		.no_policy	=	1,
		.icmp_strict_tag_validation = 1,
	};
	/* ... ip_packet_type 在函数末尾 dev_add_pack() ... */
```

- **`proto_register()` 先于 `sock_register()`**:socket 层一旦可见,`inet_create()` 就可能被调用,此时 `tcp_prot` 的 slab 必须已经建好。
- **`inet_add_protocol()` 填 `inet_protos[]`**:收包路径 `ip_local_deliver_finish()` 按 IP 协议号查这张表;TCP/UDP 的 `net_protocol` 结构体放在 `net_hotdata` 中(§2.2),而不是各自的 `.c` 文件里。
- **`inet_register_protosw()` 填 `inetsw[]`**:数据来自 `inetsw_array[]`(`:1161`),决定 `socket(AF_INET, SOCK_STREAM/SOCK_DGRAM/SOCK_RAW, …)` 各得到哪个 `proto` 与 `proto_ops`。
- 函数后半段依次 `arp_init()` → `ip_init()` → `tcp_init()` → `udp_init()` → `raw_init()` → `ping_init()` → `icmp_init()` → `ipfrag_init()`,最后 `dev_add_pack(&ip_packet_type)`(`:2003`):只有在这之后,网卡收到的 IP 包才会被 `ip_rcv()` 处理 —— 注册顺序就是"收包路径从前到后"的顺序。

### 4.3 `net/core/dev.c:13606(net_dev_init)` —— 每 CPU 收发状态的初始化

```c
static int __init net_dev_init(void)
{
	int i, rc = -ENOMEM;

	BUG_ON(!dev_boot_phase);

	net_dev_struct_check();

	if (dev_proc_init())
		goto out;

	if (netdev_kobject_init())
		goto out;

	for (i = 0; i < PTYPE_HASH_SIZE; i++)
		INIT_LIST_HEAD(&ptype_base[i]);

	if (register_pernet_subsys(&netdev_net_ops))
		goto out;

	/* Initialise the packet receive queues. */
	for_each_possible_cpu(i) {
		struct softnet_data *sd = &per_cpu(softnet_data, i);

		skb_queue_head_init(&sd->input_pkt_queue);
		skb_queue_head_init(&sd->process_queue);
		/* ... */
		INIT_LIST_HEAD(&sd->poll_list);
		/* ... */
		gro_init(&sd->backlog.gro);
		sd->backlog.poll = process_backlog;
		sd->backlog.weight = weight_p;
		INIT_LIST_HEAD(&sd->backlog.poll_list);
		/* ... */
	}
	dev_boot_phase = 0;
	/* ... loopback_net_ops / default_device_ops 的 pernet_device 注册 ... */
```

- `dev_boot_phase` 是"启动阶段"标志:为 1 时 `register_netdevice()` 走同步路径,为 0 之后走 `netdev_run_todo()` 异步路径(02 篇)。它在所有 per-CPU 状态初始化完成后才清零。
- `ptype_base[]` 是 §2.3 的协议分发表,`ip_packet_type`/`arp_packet_type` 都挂在里面。
- 每个 CPU 的 `softnet_data` 都有一个 `backlog`(`backlog_napi`),其 `poll` 是 `process_backlog()`(`:6789`):这是 `netif_rx()` 这种非 NAPI 路径(环回、隧道、虚拟设备)的入口(03 篇 §3.12)。
- `register_pernet_subsys(&netdev_net_ops)` 把设备核心的 per-netns 状态初始化挂到命名空间机制上,之后 `register_pernet_device()` 才被允许使用。

### 4.4 `net/core/net_namespace.c:438(setup_net)` —— pernet 操作的执行顺序

```c
static __net_init int setup_net(struct net *net)
{
	/* Must be called with pernet_ops_rwsem held */
	const struct pernet_operations *ops;
	LIST_HEAD(net_exit_list);
	int error = 0;

	net->net_cookie = ns_tree_gen_id(net);

	list_for_each_entry(ops, &pernet_list, list) {
		error = ops_init(ops, net);
		if (error < 0)
			goto out_undo;
	}
	down_write(&net_rwsem);
	list_add_tail_rcu(&net->list, &net_namespace_list);
	up_write(&net_rwsem);
	/* Without CONFIG_NET_NS init_net isn't exposed as a namespace. */
	if (IS_ENABLED(CONFIG_NET_NS))
		ns_tree_add_raw(net);
out:
	return error;

out_undo:
	/* Walk through the list backwards calling the exit functions
	 * for the pernet modules whose init functions did not fail. */
	list_add(&net->exit_list, &net_exit_list);
	ops_undo_list(&pernet_list, ops, &net_exit_list, false);
	rcu_barrier();
	goto out;
}
```

- `ops_init()`(`:120`)先分配 `ops->id` 对应的 per-netns 槽位(子系统通用指针 `net->gen`),再调用 `ops->init(net)`;因此 `init` 回调里可以安全地使用 `net_generic()`。
- 注册顺序决定初始化顺序:先注册的先初始化、后退出。IPv4 依赖 `net_dev_init` 建立的设备基础设施,所以 `inet_init`(`fs_initcall`)晚于 `net_dev_init`(`subsys_initcall`)。
- 失败回滚只调用**已经成功初始化**的操作的 `exit`,并用 `rcu_barrier()` 等待并发的 `pernet_ops_rwsem` 读者 —— `copy_net_ns()` 是在 `down_read(&pernet_ops_rwsem)` 下调用它的。

### 4.5 `net/core/dev.c:4885(__dev_queue_xmit)` —— 发送主干的分叉点

```c
int __dev_queue_xmit(struct sk_buff *skb, struct net_device *sb_dev)
{
	struct net_device *dev = skb->dev;
	struct netdev_queue *txq = NULL;
	/* ... */
	struct Qdisc *q;

	skb_reset_mac_header(skb);
	skb_assert_len(skb);
	/* ... 时间戳、qdisc_pkt_len_segs_init(skb) ... */
	rcu_read_lock_bh();

	skb_update_prio(skb);

	tcx_set_ingress(skb, false);
#ifdef CONFIG_NET_EGRESS
	if (static_branch_unlikely(&egress_needed_key)) {
		bool skip_txq;

		if (nf_hook_egress_active()) {
			skb = nf_hook_egress(skb, &rc, dev);
			if (!skb)
				goto out;
		}
		/* ... sch_handle_egress() ... */
	}
#endif
	/* If device/qdisc don't need skb->dst, release it right now. */
	if (dev->priv_flags & IFF_XMIT_DST_RELEASE)
		skb_dst_drop(skb);
	else
		skb_dst_force(skb);

	if (!txq)
		txq = netdev_core_pick_tx(dev, skb, sb_dev);

	q = rcu_dereference_bh(txq->qdisc);

	trace_net_dev_queue(skb);
	if (q->enqueue) {
		rc = __dev_xmit_skb(skb, q, dev, txq);
		goto out;
	}
	/* The device has no queue. Common case for software devices:
	 * loopback, all the sorts of tunnels... */
```

- `rcu_read_lock_bh()` 关软中断并进入 RCU 读侧:下面的 `txq->qdisc`、`dev->netdev_ops` 都是 RCU 保护的对象,且 `__qdisc_run()` 需要在 BH 关闭下运行。
- `nf_hook_egress()`/`sch_handle_egress()` 是 §3.6 的两类 egress 旁路,用 `static_branch_unlikely` 做零开销开关 —— 没人注册时这个分支几乎不占周期。
- `IFF_XMIT_DST_RELEASE`:大多数设备发出前不再需要 `skb->_skb_refdst`,趁 `dst` 还在本 CPU 缓存里立刻放掉;需要路由的设备(如隧道)通过 `skb_dst_force()` 强制保留。
- **`q->enqueue` 是否存在决定分叉**:有队列的设备走 `__dev_xmit_skb()`(`:4286`);`noqueue_qdisc`(环回、隧道等 `tx_queue_len == 0` 的设备)没有 `enqueue`,直接走 `dev_direct_xmit`/`sch_direct_xmit()` 把包交给驱动。这是 03 篇 §3.3 的核心分支。

### 4.6 `net/core/dev.c:6105(__netif_receive_skb_core)` —— 协议无关层的最后一站

```c
static int __netif_receive_skb_core(struct sk_buff **pskb, bool pfmemalloc,
				    struct packet_type **ppt_prev)
{
	/* ... */
	struct packet_type *ptype, *pt_prev;
	rx_handler_func_t *rx_handler;
	struct sk_buff *skb = *pskb;
	struct net_device *orig_dev;
	bool deliver_exact = false;
	int ret = NET_RX_DROP;
	__be16 type;

	net_timestamp_check(!READ_ONCE(net_hotdata.tstamp_prequeue), skb);
	trace_netif_receive_skb(skb);

	orig_dev = skb->dev;
	/* ... headroom 检查、reset network/transport header ... */

	/* ... VLAN 循环:skb->protocol 为 802.1Q/802.1AD 时剥标签 ... */

	/* ... 通用 XDP: do_xdp_generic() ... */

	/* ... rx_handler: macvlan/bridge/bonding 等接管 ... */

	/* ... tc ingress: sch_handle_ingress() ... */

	/* ... nf_ingress() ... */

	/* deliver only exact match when indicated */
	if (likely(!deliver_exact)) {
		deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type,
				       &ptype_base[ntohs(type) & PTYPE_HASH_MASK]);
	}
	/* ... net->ptype_specific、dev->ptype_specific ... */
	if (pt_prev) {
		*ppt_prev = pt_prev;
		/* ... */
	}
	/* ... */
```

- `pt_prev` 技巧:遍历 `deliver_ptype_list_skb()`(`:2533`)时**不立即投递**,只记下"上一个" `packet_type`;直到所有链表遍历完,`__netif_receive_skb_core()` 通过 `ppt_prev` 把它交还给调用者 `__netif_receive_skb_one_core()`(`:6339`,`netif_receive_skb()` 与列表批量路径都经过它),后者才对最后一个 `pt_prev` 调用 `INDIRECT_CALL_INET(pt_prev->func, ipv6_rcv, ip_rcv, ...)`(`:6347`)。这样最后一个处理者拿到的 skb 无需额外引用,而前面所有处理者(抓包、tap)只拿到克隆。
- `INDIRECT_CALL_INET` 把间接调用 `pt_prev->func` 展开成"先比较是否等于 `ipv6_rcv`/`ip_rcv` 再直接调用"的形式,让编译器能对最常见的两个目标做内联与 CFI 友好的去虚化。
- 在到达 `ptype_base` 之前依次经过 VLAN 剥离、generic XDP、`rx_handler`、tc ingress、`nf_ingress` —— 这就是 §3.6 中"旁路在主干上的位置"的接收侧实现。

## 5. 配置与开关

### 5.1 Kconfig 总览

| 选项 | 位置 | 作用 |
| ---- | ---- | ---- |
| `NET` | `net/Kconfig:5`(`menuconfig`) | 网络总开关;`select NLATTR`/`GENERIC_NET_UTILS`/`BPF` |
| `SKB_EXTENSIONS` | `net/Kconfig:66` | `skb->active_extensions`,每 skb 可附加的扩展块(01 篇) |
| `NET_INGRESS`/`NET_EGRESS` | `net/Kconfig:49`/`:52` | `sch_handle_ingress()`/`nf_hook_egress()`+`sch_handle_egress()` 的静态键(12/13 篇) |
| `NET_DEVMEM` | `net/Kconfig:69` | 以 devmem(netmem)作为 skb 页片段的来源(01 篇) |
| `INET` | `net/Kconfig:113` | IPv4 协议族(含 TCP/UDP/RAW/PING) |
| `IPV6` | `net/ipv6/Kconfig:6`(`menuconfig`) | IPv6 协议族 |
| `NETFILTER` | `net/Kconfig:164`(`menuconfig`) | netfilter 框架;具体表/目标在 `net/netfilter/Kconfig` 与 `net/ipv4/netfilter/Kconfig` |
| `NF_CONNTRACK`、`NF_TABLES` | `net/netfilter/Kconfig:82`、`:455` | 连接跟踪、nftables(13 篇) |
| `RPS`/`XPS`/`NET_RX_BUSY_POLL`/`BQL` | `net/Kconfig:304`/`:324`/`:349`/`:353` | 接收/发送处理器选择、busy poll、字节队列限制(02/03 篇) |
| `PAGE_POOL`/`PAGE_POOL_STATS` | `net/Kconfig:490`/`:493` | 页池分配器及其统计(01 篇) |
| `NET_DEVLINK`/`ETHTOOL_NETLINK` | `net/Kconfig:486`/`:519` | devlink、ethtool netlink 家族(05 篇提及) |
| `NET_NS` | `init/Kconfig:1473` | 网络命名空间(§3.7) |
| `IP_MULTIPLE_TABLES`/`IPV6_MULTIPLE_TABLES` | `net/ipv4/Kconfig:63`、`net/ipv6/Kconfig:237` | 策略路由(07 篇) |
| `TCP_CONG_CUBIC`/`TCP_CONG_BBR`/`DEFAULT_TCP_CONG` | `net/ipv4/Kconfig:495`/`:666`/`:729` | 拥塞控制算法与默认算法(10 篇) |
| `NET_SCHED`(`menuconfig`)、`NET_CLS`、`NET_CLS_ACT`、`NET_SCH_HTB`、`NET_SCH_FQ_CODEL`、`DEFAULT_NET_SCH` | `net/sched/Kconfig:6`、`:481`、`:702`、`:48`、`:277`、`:469` | 流量控制(12 篇) |
| `UNIX`、`PACKET`、`NETLINK_DIAG`、`XDP_SOCKETS`、`XDP_SOCKETS_DIAG` | `net/unix/Kconfig:6`、`net/packet/Kconfig:6`、`net/netlink/Kconfig:6`、`net/xdp/Kconfig:2`、`:10` | 其余协议族与诊断(04/05/14 篇) |
| `VETH`、`TUN`、`MACVLAN`、`BRIDGE`、`VLAN_8021Q`、`NET_L3_MASTER_DEV` | `drivers/net/Kconfig:435`/`:391`/`:165`、`net/bridge/Kconfig:6`、`net/8021q/Kconfig:6`、`net/l3mdev/Kconfig:6` | 虚拟设备(02 篇提及,不在本系列展开) |

### 5.2 sysctl 与 `/proc`

| 入口 | 实现文件 | 典型条目 | 详见 |
| ---- | -------- | -------- | ---- |
| `net.core.*` | `net/core/sysctl_net_core.c` | `somaxconn`、`rmem_max`/`wmem_max`、`dev_weight`、`netdev_budget`、`netdev_max_backlog`、`gro_normal_batch`、`default_qdisc`、`max_skb_frags` | 03/04/12 |
| `net.ipv4.*` | `net/ipv4/sysctl_net_ipv4.c`、`net/ipv4/devinet.c`、`net/ipv4/route.c`、`net/ipv4/tcp_*` | `ip_forward`、`icmp_*`、`tcp_*`(内存、定时器、拥塞)、`udp_mem`、`conf.*.*`、`neigh.default.*`、`route.*` | 06/08/09/10/11 |
| `net.ipv6.*` | `net/ipv6/sysctl_net_ipv6.c`、`addrconf.c`、`route.c` | `conf.*.*`、`neigh.default.*`、`route.gc_*` | 06/07/08 |
| `net.netfilter.*` | `net/netfilter/nf_conntrack_standalone.c` 等 | `nf_conntrack_max`/`buckets`/`timeout_*`、`nf_log_all_netns` | 13 |
| `/proc/net/dev`、`softnet_stat`、`ptype`、`dev_mcast` | `net/core/net-procfs.c` | 设备统计、每 CPU 收发统计、已注册的 `packet_type` | 02/03 |
| `/proc/net/snmp`、`netstat`、`sockstat`、`protocols`、`netlink` | `net/ipv4/proc.c`、`net/core/sock.c`、`net/netlink/af_netlink.c` | IP/TCP/UDP/ICMP MIB、socket 内存、已注册 `proto`、netlink socket | 04/05/06/09 |
| `/proc/net/tcp`、`udp`、`raw`、`icmp`、`route`、`fib_trie`、`ipv6_route`、`arp`、`nf_conntrack` | 各子系统 | 连接/监听、路由表、邻居表、conntrack 表 | 07/08/09/11/13 |

## 6. 与其他模块的交互

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [00-net-overview.md](./00-net-overview.md) | 网络协议栈整体架构(分层、收发主干、初始化、控制面、命名空间) | `net/socket.c`、`net/core/dev.c`、`net/ipv4/af_inet.c`、`net/core/net_namespace.c` |
| 01 | [01-net-skbuff.md](./01-net-skbuff.md) | sk_buff 与 page_pool(布局、分配/释放/克隆/分段、netmem) | `net/core/skbuff.c`、`net/core/page_pool.c`、`include/linux/skbuff.h`、`include/net/netmem.h` |
| 02 | [02-net-device.md](./02-net-device.md) | 网络设备层(`net_device`、注册状态机、开关、地址/多播、特性协商、NAPI 对象、sysfs/proc) | `net/core/dev.c`、`include/linux/netdevice.h`、`net/core/net-sysfs.c` |
| 03 | [03-net-tx-rx.md](./03-net-tx-rx.md) | 核心收发路径(`dev_queue_xmit` → qdisc → 驱动;NAPI → GRO → `netif_receive_skb`;GSO/TSO) | `net/core/dev.c`、`net/sched/sch_generic.c`、`net/core/gro.c`、`gso.c`、`tso.c` |
| 04 | [04-net-socket.md](./04-net-socket.md) | socket 层与 BSD 系统调用(`socket`/`sock`、协议族注册、`struct sock` 生命周期、通用选项) | `net/socket.c`、`net/core/sock.c`、`net/ipv4/af_inet.c` |
| 05 | [05-net-netlink.md](./05-net-netlink.md) | netlink 与 rtnetlink(寻址、单播/广播、dump、genetlink、RTNL、link 配置、nlmsg/nla) | `net/netlink/af_netlink.c`、`genetlink.c`、`net/core/rtnetlink.c` |
| 06 | [06-net-ip.md](./06-net-ip.md) | IP 层(输入/本地交付/转发/输出/cork/分片/重组/选项/ICMP/devinet;IPv6 对照) | `net/ipv4/ip_input.c`、`ip_output.c`、`ip_forward.c`、`icmp.c`、`devinet.c` |
| 07 | [07-net-route.md](./07-net-route.md) | 路由与 FIB(flowi、rtable、fib_trie、fib_rules、nexthop、dst;IPv6 对照) | `net/ipv4/route.c`、`fib_trie.c`、`fib_semantics.c`、`nexthop.c`、`net/core/fib_rules.c` |
| 08 | [08-net-neighbour.md](./08-net-neighbour.md) | 邻居子系统(`neighbour`/NUD 状态机、定时器/GC、ARP、NDISC、netevent) | `net/core/neighbour.c`、`net/ipv4/arp.c`、`net/ipv6/ndisc.c` |
| 09 | [09-net-tcp.md](./09-net-tcp.md) | TCP 连接管理与数据收发(握手、散列表、接收/发送路径、定时器、socket 接口) | `net/ipv4/tcp.c`、`tcp_input.c`、`tcp_output.c`、`tcp_timer.c`、`tcp_ipv4.c` |
| 10 | [10-net-tcp-cong.md](./10-net-tcp-cong.md) | TCP 拥塞控制与丢失恢复(`tcp_congestion_ops`、`tcp_ack`、RACK/TLP、ECN、CUBIC/BBR) | `net/ipv4/tcp_cong.c`、`tcp_recovery.c`、`tcp_cubic.c`、`tcp_bbr.c` |
| 11 | [11-net-udp.md](./11-net-udp.md) | UDP、RAW 与 PING(端口查找、cork、checksum、ICMP 差错、权限模型;IPv6 对照) | `net/ipv4/udp.c`、`raw.c`、`ping.c`、`datagram.c` |
| 12 | [12-net-sched.md](./12-net-sched.md) | 流量控制(Qdisc/class/filter/action、ingress/clsact、rtnetlink、fq_codel/HTB) | `net/sched/sch_api.c`、`sch_generic.c`、`cls_api.c`、`act_api.c` |
| 13 | [13-net-netfilter.md](./13-net-netfilter.md) | netfilter 与连接跟踪(钩子框架、conntrack、NAT、xtables、nftables) | `net/netfilter/core.c`、`nf_conntrack_core.c`、`nf_nat_core.c`、`nf_tables_core.c` |
| 14 | [14-net-xdp.md](./14-net-xdp.md) | XDP 与 BPF 网络钩子(`xdp_buff`/`xdp_frame`、驱动/generic 模式、redirect、AF_XDP、`sk_filter`) | `net/core/xdp.c`、`net/core/filter.c`、`net/xdp/` |

### 6.2 与其他子系统的关系

- **软中断**:`NET_RX_SOFTIRQ`/`NET_TX_SOFTIRQ` 是收发路径的两个执行上下文,`net_rx_action()`/`net_tx_action()` 在其中运行;`local_bh_disable()`、`ksoftirqd` 的预算机制直接影响收包时延 —— 见 [08-softirq.md](../interrupt/08-softirq.md)。
- **硬中断与线程化**:NAPI 由驱动中断处理程序通过 `napi_schedule()` 触发;中断亲和性、`irqbalance`、线程化中断都会影响 RSS 到 CPU 的映射 —— 见 [07-irq.md](../interrupt/07-irq.md)。
- **RCU**:`dev_hold()`/`dev_get_by_name_rcu()`、FIB 查找、`inet_protos[]`/`net_families[]`、`qdisc` 替换、`nf_hook_entries` 全部依赖 RCU;`nf_hook_entries` 的替换与 `call_rcu` 回收见 13 篇,RCU 基础见 [20-rcu.md](../sync/20-rcu.md)。
- **锁**:`rtnl_mutex` 是整个控制面的全局锁(05 篇);`sk_lock.slock`/`lock_sock()`/`release_sock()` 的 backlog 语义(04 篇);`qdisc` 的 `root_lock`/`running` seqlock(03/12 篇);`spin_lock_bh()` 家族见 [19-lock.md](../sync/19-lock.md)。
- **等待队列与完成量**:`sk_wait_data()`/`sock_def_readable()`、`sk_stream_wait_memory()`、`inet_csk_wait_for_connect()` 都建立在 `wait_queue_head` 与 `wq_has_sleeper()` 之上 —— 见 [49-wait-queue.md](../sync/49-wait-queue.md)。
- **工作队列**:TSQ 的 `system_bh_wq`(09/10 篇)、`neigh_periodic_work`/`gc_worker`(08 篇)、`cleanup_net`(本篇)、`netdev_run_todo` 的 `netdev_work`(02 篇)—— 见 [21-workqueue.md](../sync/21-workqueue.md)。
- **per-CPU 与内存屏障**:`softnet_data`、`net_hotdata`、`page_pool` 的 per-CPU 缓存、`dataref` 原子计数、`seqlock`(`dst` 的 `rt_genid`)—— 见 [55-percpu-sync.md](../sync/55-percpu-sync.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md)。
- **内存管理**:skbuff head 的 `kmalloc` 缓存、`page_pool` 的页分配与 DMA 映射、`tcp_sock`/`udp_sock` 的 slab、`xdp_umem` 的 pin 用户页 —— 见 [13-mm-slub.md](../memory/13-mm-slub.md)、[12-mm-buddy.md](../memory/12-mm-buddy.md)、[48-mm-gup.md](../memory/48-mm-gup.md)。
- **调度与信号**:接收/发送阻塞时通过 `sk_wait_event` + `signal_pending()` 被信号打断(04/09 篇);`sk->sk_uid`、cgroup(`net_cls`/`net_prio`)与调度器优先级影响 `sk_pacing` —— 见 [58-signal.md](../process/58-signal.md)、[05-sched.md](../process/05-sched.md)。
- **VFS 与系统调用**:socket 是一个文件(`sockfs`),`socket_file_ops` 的 `read_iter`/`write_iter`/`poll`/`ioctl` 对接 VFS;系统调用表的参数编组见 [17-vfs-file.md](../vfs/17-vfs-file.md)、[18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[10-syscall.md](../syscall/10-syscall.md)、[09-user-kernel.md](../syscall/09-user-kernel.md)。
- **设备驱动模型**:`net_device` 嵌入 `struct device`,`netdev_register_kobject()` 把设备挂到 `/sys/class/net/`,PM 回调经 `dev_pm_ops` 影响设备开关 —— 见 [22-driver-overview.md](../driver/22-driver-overview.md)、[23-driver-model.md](../driver/23-driver-model.md)、[29-driver-pm.md](../driver/29-driver-pm.md)。
- **命名空间**:`copy_net_ns()` 由 `copy_namespaces()` 调用;`CLONE_NEWNET` 的语义、`setns()`/`unshare()` 两段式见 [59-namespace.md](../process/59-namespace.md)。

## 7. 参考资料

- `Documentation/networking/index.rst` —— 网络文档总入口(含 `device_drivers/`、`devlink/`、`ethtool-netlink`、`diagnostic/`)
- `Documentation/networking/kapi.rst` —— 面向驱动开发者的内核网络 API 概览(`net_device`、NAPI、`sk_buff`)
- `Documentation/networking/driver.rst` —— 网卡驱动工作流程
- `Documentation/networking/skbuff.rst`、`napi.rst`、`netdev-features.rst`、`segmentation-offloads.rst`、`checksum-offloads.rst`、`multiqueue.rst`、`scaling.rst`、`net_dim.rst`、`operstates.rst`、`page_pool.rst` —— 01/02/03 篇的官方依据
- `Documentation/networking/generic_netlink.rst`、`Documentation/userspace-api/netlink/index.rst` —— netlink/genetlink 规范(05 篇)
- `Documentation/networking/ip-sysctl.rst`、`ipv6.rst`、`fib_trie.rst`、`proc_net_tcp.rst` —— IP/路由/TCP 的 sysctl 与 `/proc` 说明(06/07/09 篇)
- `Documentation/networking/filter.rst`、`af_xdp.rst`、`xdp-rx-metadata.rst`、`xsk-tx-metadata.rst` —— BPF/XDP/AF_XDP(14 篇)
- `Documentation/networking/nf_conntrack-sysctl.rst`、`netfilter-sysctl.rst`、`nf_flowtable.rst` —— netfilter/conntrack(13 篇)
- `Documentation/networking/tc-queue-filters.rst`、`tc-actions-env-rules.rst`、`dctcp.rst` —— tc 与拥塞控制(10/12 篇)
- 相关文档:本系列 01–14 篇见 §6.1;基础机制见 [08-softirq.md](../interrupt/08-softirq.md)、[20-rcu.md](../sync/20-rcu.md)、[19-lock.md](../sync/19-lock.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[59-namespace.md](../process/59-namespace.md)
