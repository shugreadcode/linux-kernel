# 11 UDP、RAW 与 PING

> **对应源码**:`net/ipv4/udp.c`、`net/ipv4/udp_offload.c`、`net/ipv4/raw.c`、`net/ipv4/ping.c`、`net/ipv4/datagram.c`、`net/ipv6/udp.c`、`net/ipv6/udp_offload.c`、`net/ipv6/raw.c`、`net/ipv6/ping.c`、`net/ipv6/datagram.c`、`net/ipv4/udp_tunnel_core.c`、`net/ipv4/af_inet.c`、`include/linux/udp.h`、`include/net/udp.h`、`include/net/raw.h`、`include/net/ping.h`
> **内核版本**:v7.3.9

## 1. 概述

IPv4/IPv6 之上除了 TCP,还有三个"无连接"的传输层用户:UDP(User Datagram Protocol,用户数据报协议)、RAW(原始 IP 套接字)和 PING(基于 ICMP 的数据报套接字)。它们没有连接状态机、没有重传、没有拥塞控制,只做四件事:**找到 socket**(端口/协议号哈希)、**校验**(checksum)、**排队**(每 socket 接收队列与内存记账)、**把 ICMP 差错翻译成 errno**。正因为足够简单,它们成了隧道(VXLAN/Geneve/IPsec)、DNS、流媒体与诊断工具的基础设施。

本篇的主线:

1. **UDP 数据结构**:`struct udp_sock` 在 v7.3.9 里把早期版本的 `corkflag`、`no_check6_tx` 等散落的布尔字段全部收进了一个 `unsigned long udp_flags` 位图,用 `udp_test_bit()`/`udp_set_bit()` 访问;
2. **端口与查找**:每 netns 一张 `struct udp_table`,三级哈希(`hash`/`hash2`/`hash4`)+ 打分(`compute_score()`)+ reuseport 选择;
3. **接收**:`udp_rcv()` → 校验和初始化 → `inet_steal_sock()`/`__udp4_lib_lookup_skb()` → `udp_queue_rcv_one_skb()`,并在入队时做一套"转发配额"内存记账;
4. **发送**:`udp_sendmsg()` → 非 cork 走无锁 `ip_make_skb()` 快路径,cork 走 `ip_append_data()` 攒包 → `udp_send_skb()` 填 UDP 头、算校验和、设置 GSO;
5. **offload**:`udp_offload.c` 只注册三个协议回调(`gso_segment`/`gro_receive`/`gro_complete`),设备层流程见 03 篇;
6. **RAW / PING**:前者按协议号哈希、复制分发给所有匹配 socket;后者是"非特权 ICMP",靠 `ping_group_range` 授权。

```mermaid
flowchart TD
    subgraph TX["发送"]
        A["sendmsg(2)"] --> B{"SOCK_DGRAM / IPPROTO_UDP"}
        A --> C{"SOCK_RAW / IPPROTO_*"}
        A --> D{"SOCK_DGRAM / IPPROTO_ICMP"}
        B --> E["udp_sendmsg / udpv6_sendmsg"]
        C --> F["raw_sendmsg / rawv6_sendmsg"]
        D --> G["ping_v4_sendmsg / ping_v6_sendmsg"]
        E --> H{"corkreq?"}
        H -->|"否"| I["ip_make_skb (无锁快路径)"]
        H -->|"是"| J["ip_append_data → udp_push_pending_frames"]
        I --> K["udp_send_skb: 填 udphdr + csum + GSO"]
        J --> K
        F --> L{"IP_HDRINCL?"}
        L -->|"是"| M["raw_send_hdrinc: 用户自带 IP 头"]
        L -->|"否"| N["ip_append_data + raw_getfrag"]
        G --> O["ip_append_data + ping_getfrag"]
        K --> P["ip_send_skb → ip_local_out (06-net-ip.md)"]
        M --> P
        N --> P
        O --> P
    end
    subgraph RX["接收(软中断)"]
        Q["ip_protocol_deliver_rcu → inet_protos[]"] --> R["raw_local_deliver (先给 RAW 一份克隆)"]
        Q --> S["udp_rcv / udpv6_rcv"]
        Q --> T["icmp_rcv → ping_rcv"]
        S --> U["inet_steal_sock / __udp4_lib_lookup_skb"]
        U --> V["udp_queue_rcv_skb → udp_queue_rcv_one_skb"]
        V --> W["__udp_enqueue_schedule_skb → sk_receive_queue"]
        W --> X["recvmsg(2): __skb_recv_udp + 惰性校验和"]
    end
```

**一个必须先说清的版本事实**:v7.3.9 的 `struct net_protocol` **没有** `early_demux` 回调字段(见 `include/net/protocol.h:37` 与 06 篇 §2.2)。但 early demux 机制本身还在:它被直接写进了 `ip_rcv_finish_core()`(`net/ipv4/ip_input.c:367`)和 `ip6_rcv_finish_core()`(`net/ipv6/ip6_input.c:88`),由 `net.ipv4.udp_early_demux` 开关控制,调用 `udp_v4_early_demux()`(`net/ipv4/udp.c:2806`)/`udp_v6_early_demux()`(`net/ipv6/udp.c:1228`)。所以"字段没了"≠"机制没了"。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct udphdr` | UDP 头:4 个 16 位字段 `source`/`dest`/`len`/`check` | `include/uapi/linux/udp.h:23` |
| `struct udp_sock` | UDP 私有域:`inet_sock` + `udp_flags` + `pending` + `encap_type` + 四元组哈希 + encap 回调 + GRO 回调 + `reader_queue` | `include/linux/udp.h:78` |
| `struct udp_prod_queue` | 每 NUMA 节点的无锁生产者队列(`ll_root` + `rmem_alloc`) | `include/linux/udp.h:73` |
| `struct udp_table` | 每 netns 哈希表:`hash`/`hash2`/`hash4`/`mask`/`log` | `include/net/udp.h:94` |
| `struct udp_hslot` | 一个哈希槽:`head`(或 `nulls_head`)、`count`、`lock` | `include/net/udp.h:57` |
| `struct udp_hslot_main` | `hash2` 的槽 = `udp_hslot` + `hash4_cnt` | `include/net/udp.h:76` |
| `struct udp_skb_cb` / `struct udp_dev_scratch` | 前者是 `skb->cb` 中的 UDP 私有区(`inet_skb_parm`/`inet6_skb_parm` 的 union);后者借用 `skb->dev_scratch` 缓存 `truesize`/`len`/`is_linear`/`csum_unnecessary`,避免出队时 cache miss | `include/net/udp.h:39`、`include/net/udp.h:459` |
| `struct raw_hashinfo` | RAW 套接字哈希表:`lock` + 256 个 `ht[]`(`RAW_HTABLE_LOG = 8`) | `include/net/raw.h:37` |
| `struct raw_sock` | RAW 私有域:`inet_sock` + `icmp_filter` + `ipmr_table` + `drop_counters` | `include/net/raw.h:79` |
| `struct ping_table` | PING 套接字哈希表:`hash[64]` + `lock`(全局单表) | `net/ipv4/ping.c:52` |
| `struct pingfakehdr` | 待填充的 ICMP 头 + 指向 `msghdr` 的指针 + 累积校验和 `wcheck` | `include/net/ping.h:48` |
| `struct pingv6_ops` | IPv6 作为模块时的函数指针表(`ipv6_recv_error`、`icmpv6_err_convert` 等) | `include/net/ping.h:22` |

### 2.1 `struct udp_sock`:一个位图管所有开关

`include/linux/udp.h:78`

```c
struct udp_sock {
	/* inet_sock has to be the first member */
	struct inet_sock inet;
#define udp_port_hash		inet.sk.__sk_common.skc_u16hashes[0]
#define udp_portaddr_hash	inet.sk.__sk_common.skc_u16hashes[1]
#define udp_portaddr_node	inet.sk.__sk_common.skc_portaddr_node

	unsigned long	 udp_flags;

	int		 pending;	/* Any pending frames ? */
	__u8		 encap_type;	/* Is this an Encapsulation socket? */
#if !IS_ENABLED(CONFIG_BASE_SMALL)
	__u16 udp_lrpa_hash;			/* For UDP 4-tuple hash */
	struct hlist_nulls_node udp_lrpa_node;
#endif
	__u16		 len;		/* total length of pending frames */
	__u16		 gso_size;

	int (*encap_rcv)(struct sock *sk, struct sk_buff *skb);
	void (*encap_err_rcv)(struct sock *sk, struct sk_buff *skb, int err,
			      __be16 port, u32 info, u8 *payload);
	int (*encap_err_lookup)(struct sock *sk, struct sk_buff *skb);
	void (*encap_destroy)(struct sock *sk);
	/* gro_receive / gro_complete / udp_prod_queue / reader_queue /
	 * forward_deficit / forward_threshold / peeking_with_offset /
	 * tunnel_list / drop_counters ... */
};
```

**设计要点**:

- **`udp_flags` 位图**(`include/linux/udp.h:62`)取代了旧版的一堆标量字段:`UDP_FLAGS_CORK`、`UDP_FLAGS_NO_CHECK6_TX`、`UDP_FLAGS_NO_CHECK6_RX`、`UDP_FLAGS_GRO_ENABLED`、`UDP_FLAGS_ACCEPT_FRAGLIST`、`UDP_FLAGS_ACCEPT_L4`、`UDP_FLAGS_ENCAP_ENABLED`。访问一律走 `udp_test_bit(nr, sk)`/`udp_set_bit(nr, sk)`/`udp_assign_bit(nr, sk, val)`——因为发送路径在不持 socket 锁时也要读 `CORK` 位,必须是普通内存访问。旧名对照:`corkflag` → `UDP_FLAGS_CORK`;`no_check6_tx` → `UDP_FLAGS_NO_CHECK6_TX`;`accept_udp_l4` → `UDP_FLAGS_ACCEPT_L4`;`accept_fraglist` → `UDP_FLAGS_ACCEPT_FRAGLIST`。**`accept_remote_icmp` 在 v7.3.9 中不存在**——接收 ICMP 差错只由 `IP_RECVERR`(`inet_test_bit(RECVERR, sk)`)控制。
- **`pending`** 是 cork 的"家族标记"而不是布尔值:`0` 表示没攒包,`AF_INET`/`AF_INET6` 表示正在为该家族攒包。`udpv6_sendmsg()` 用它判断"之前是不是用 IPv4 攒的包",从而决定走 `udp_sendmsg()` 还是继续 IPv6 攒包(`net/ipv6/udp.c:1476`)。
- **`len`** 是"所有待发数据报的总长度(含 UDP 头)",是逻辑长度而非 `sk_write_queue` 的字节数。
- **哈希复用 `skc_u16hashes`**:`udp_port_hash`(本地端口)与 `udp_portaddr_hash`(本地地址+端口的二级哈希)直接借用 `struct sock_common` 里 TCP 用来存 `skc_num`/`skc_dport` 的两个 16 位槽位——UDP 不需要它们,省下一个 cacheline。
- **`encap_*` 四件套**对应隧道的四个钩子:收包(`encap_rcv`)、ICMP 差错(`encap_err_rcv`)、反向查找(`encap_err_lookup`)、析构(`encap_destroy`)。旧版的 `encap_err` 已拆成 `encap_err_rcv` + `encap_err_lookup`。`gro_receive`/`gro_complete` 是本 socket 专属的 GRO 回调(只在隧道 socket 上设置)。

### 2.2 `struct udp_table`:三级哈希

`include/net/udp.h:94`

```c
struct udp_table {
	struct udp_hslot	*hash;    /* (local port)                      */
	struct udp_hslot_main	*hash2;   /* (local port, local address)       */
#if !IS_ENABLED(CONFIG_BASE_SMALL)
	struct udp_hslot	*hash4;   /* (lport, laddr, rport, raddr) 四元组 */
#endif
	unsigned int		mask;
	unsigned int		log;
};
```

**为什么需要三级**:

| 表 | 键 | 用途 | 空间 |
| -- | -- | ---- | ---- |
| `hash` | `udp_hashfn(net, lport, mask)` | 端口冲突检测(`udp_lib_lport_inuse()`)、`bind()` 时的扫描、以及二级/四级查找都落空后的兜底(`udp4_lib_lookup1()`) | `mask+1` 个槽 |
| `hash2` | `ipv4_portaddr_hash(net, laddr, lport) & mask` | 主查找路径:先查 `(daddr, dport)` 再查 `(INADDR_ANY, dport)` | 紧跟在 `hash` 之后,同一块连续内存 |
| `hash4` | `udp_ehashfn(net, laddr, lport, raddr, rport) & mask` | **只存放已连接(非 wildcard)socket** 的四元组哈希,`hlist_nulls` 链表 | 紧跟在 `hash2` 之后 |

三张表在物理上是一块连续分配的内存:`udp_table_init()`(`net/ipv4/udp.c:3705`)先算出 `slot_size = sizeof(struct udp_hslot) + sizeof(struct udp_hslot_main) + udp_hash4_slot_size()`,一次性 `alloc_large_system_hash()` 分配,再把 `hash2` 指到 `hash + (mask+1)`、`hash4` 指到 `hash2 + (mask+1)`(`udp_table_hash4_init()`,`include/net/udp.h:159`)。这样一次大页分配覆盖三张表,减少 TLB 与页表压力。

**`hslot2` 上多一个 `hash4_cnt`**(`struct udp_hslot_main`,`include/net/udp.h:76`):`__udp4_lib_lookup()` 用 `udp_has_hash4(hslot2)` 判断"这个 (laddr,lport) 桶下是否有已连接 socket",只有非零才去查 `hash4`。避免对以 wildcard 监听为主的服务器做无谓的四元组查找。

**每 netns 一张表**:`net->ipv4.udp_table` 指向 `udp_set_table()`(`net/ipv4/udp.c:3806`)分配的表;只有当父 netns 设置了 `net.ipv4.udp_child_hash_entries` 时才为子 netns 单独分配,否则回落到全局 `udp_table`(`net/ipv4/udp.c:124`)。全局表在 `udp_init()` 里初始化,大小由启动参数 `uhash_entries=` 控制(`set_uhash_entries()`,`net/ipv4/udp.c:3688`),最小 `UDP_HTABLE_SIZE_MIN`(非 `CONFIG_BASE_SMALL` 时 256),最大 65536。

### 2.3 `struct udp_skb_cb` 与 `struct udp_dev_scratch`

`include/net/udp.h:39` 的 `udp_skb_cb` 是 `inet_skb_parm`/`inet6_skb_parm` 的 union,存在的唯一理由是**断言**:`udp_queue_rcv_skb()` 在把 GSO 包切片之前有 `BUILD_BUG_ON(sizeof(struct udp_skb_cb) > SKB_GSO_CB_OFFSET)`,保证 GSO 自己的控制块(紧跟在 UDP CB 之后)不会覆盖 IP 层留下的 `IPCB`。

`struct udp_dev_scratch`(`include/net/udp.h:459`)则是纯粹的**性能技巧**:UDP 收包路径把 `skb->truesize`、`skb->len`、`is_linear`、`csum_unnecessary` 塞进 `skb->dev_scratch`(一个否则空闲的 `unsigned long`)。这样 `udp_rmem_release()` 与 `__skb_recv_udp()` 在只需要这几个字段时不必解引用整个 `sk_buff`,少一次 cache miss。64 位平台上 `len` 用 16 位存(UDP 头已校验过),并把 `truesize` 与"无状态"标志位打包进 `_tsize_state`。

### 2.4 RAW 与 PING 的表

- **RAW**:`struct raw_hashinfo`(`include/net/raw.h:37`)是 **256 个桶的静态数组**,哈希函数 `raw_hashfunc(net, proto)`(`include/net/raw.h:43`) = `hash_32(net_hash_mix(net) ^ proto, 8)`,即**只按协议号分桶**(不涉及地址/端口)。IPv4 用 `raw_v4_hashinfo`(`net/ipv4/raw.c:88`),IPv6 用 `raw_v6_hashinfo`(`net/ipv6/raw.c:64`),两者类型相同、通过 `sk->sk_prot->h.raw_hash` 区分。
- **PING**:`struct ping_table`(`net/ipv4/ping.c:52`)是 64 个桶 + 一把自旋锁的**全局单表**,键是 `ping_hashfn(net, ident, 63)`(`net/ipv4/ping.c:60`),即 ICMP 的 `id`。它**不区分 netns 的表**,只在匹配时比较 `net_eq()`。

## 3. 核心流程

### 3.1 端口分配:`bind()` 与自动选端口

`udp_v4_get_port()`(`net/ipv4/udp.c:350`)只做两件事:预计算二级哈希的部分值,然后调用协议无关的 `udp_lib_get_port()`(`net/ipv4/udp.c:232`)。IPv6 版 `udp_v6_get_port()`(`net/ipv6/udp.c:98`)结构完全一致,只是哈希函数换成 `ipv6_portaddr_hash()`。

```text
inet_bind / 自动分配端口
  └─ sk->sk_prot->get_port(sk, snum)      = udp_v4_get_port
       └─ udp_lib_get_port(sk, snum, hash2_nulladdr)
            ├─ snum == 0:随机起点 + 奇数倍步长扫描 bitmap
            │    ├─ udp_lib_lport_inuse()  扫 primary hash 桶，标记被占用端口
            │    └─ inet_is_local_reserved_port() 排除保留端口
            └─ snum != 0:
                 ├─ 若 hslot->count > 10 且 inet_use_hash2_on_bind(sk):
                 │     先查 hash2(udp_lib_lport_inuse2) 再回落 primary
                 └─ udp_lib_lport_inuse() 冲突检测
            found:
              ├─ inet_num = snum; udp_port_hash = snum; udp_portaddr_hash ^= snum
              ├─ 若 sk 未哈希:reuseport 加入 → SOCK_RCU_FREE → sk_add_node_rcu(hash)
              └─ hlist_add_head_rcu(&udp_portaddr_node, hash2)
```

- **`snum == 0` 的随机化**:`first = reciprocal_scale(rand, remaining) + low`,步长 `rand = (rand | 1) * (mask + 1)`。步长是"槽位数的奇数倍",保证内层 `do { snum += rand; } while (snum != first)` 遍历同一哈希槽对应的**全部**端口值(因为 `snum >> log` 不变),同时起点随机。
- **`bitmap` 的作用**:`udp_lib_lport_inuse()`(`net/ipv4/udp.c:134`)在扫描一个桶时把冲突 socket 的端口号记到 `bitmap` 上(`__set_bit(udp_sk(sk2)->udp_port_hash >> log, bitmap)`),于是内层循环只需 `test_bit()` 就能判断,不必对每个候选端口再走一遍链表。
- **`reuseport` 是"同组内共享"**:`udp_reuseport_add_sock()`(`net/ipv4/udp.c:201`)要求同 `sk_family`、同 `ipv6_only_sock()`、同端口、同 `sk_bound_dev_if`、**同 uid** 且 `inet_rcv_saddr_equal(sk, sk2, false)` 才能加入同一组,否则 `reuseport_alloc()` 新建一组。
- **`SOCK_RCU_FREE`**:所有 UDP socket 入链时都置此标志,配合 `sk_del_node_init_rcu()`,让查找侧可以在 `rcu_read_lock()` 下无锁遍历,删除方等待宽限期再释放。

### 3.2 三级查找:`__udp4_lib_lookup`

`net/ipv4/udp.c:677`

```text
__udp4_lib_lookup(net, saddr, sport, daddr, dport, dif, sdif, skb)
  ├─ hash2 = ipv4_portaddr_hash(net, daddr, hnum)
  ├─ ① udp_has_hash4(hslot2)?  → udp4_lib_lookup4()   四元组精确匹配
  │        └─ hlist_nulls 链表 + get_nulls_value() 校验重hash
  ├─ ② udp4_lib_lookup2(hslot2)                     (daddr, dport) 的打分查找
  ├─ ③ bpf_sk_lookup_enabled?  → inet_lookup_run_sk_lookup()   BPF 重定向
  ├─ ④ hash2 = ipv4_portaddr_hash(net, INADDR_ANY, hnum) → 再查一遍 wildcard 桶
  └─ ⑤ udp4_lib_lookup1()                           primary hash 兜底
```

**打分函数 `compute_score()`**(`net/ipv4/udp.c:363`)是整个查找的核心:先做一票否决(netns、端口号、`ipv6_only_sock()`、`sk_rcv_saddr != daddr`),然后 `score = (sk_family == PF_INET) ? 2 : 1`;绑定地址 +4、对端地址 +4、对端端口 +4、绑定设备 +4、`sk_incoming_cpu` 等于当前 CPU 再 +1。规则是"越具体分越高":一个 `connect()` 过的 socket(地址+端口都精确)会稳定胜过一个 wildcard 监听 socket。`udp4_lib_lookup2()` 取最高分者;若最高分 socket 处于 `TCP_ESTABLISHED` 直接返回,否则再走 `inet_lookup_reuseport()` 在 reuseport 组内按四元组哈希选一个。

**第 ⑤ 步为什么还要兜底**:`__ip4_datagram_connect()`(`net/ipv4/datagram.c:19`)先写 `inet_rcv_saddr` 再调 `sk_prot->rehash()`,两步之间不是原子的。查找方可能看到"新的 `sk_rcv_saddr`"但"旧的哈希位置",此时 ②④ 都会落空。primary hash 只依赖端口号,不受这个窗口影响,所以作为最后一道保险(`net/ipv4/udp.c:729` 的注释)。

**为什么必须先 `hash4` 再 `hash2`**:四元组表只收已连接 socket,链表短且用 `hlist_nulls` 保证重哈希安全;`hash2` 桶里可能同时有 wildcard 与非 wildcard socket,需要打分。先查 `hash4` 命中即返回,省掉打分。

### 3.3 接收主路径:`udp_rcv`

`net/ipv4/udp.c:2634`

```text
ip_protocol_deliver_rcu (net/ipv4/ip_input.c:189)
  ├─ raw_local_deliver(skb, protocol)   先给 RAW socket 一份克隆
  └─ ipprot->handler = udp_rcv
        ├─ pskb_may_pull(sizeof(udphdr))
        ├─ ulen = udp_get_len(skb, uh, 0)      /* uh->len == 0 且 GSO → BIG TCP */
        ├─ ulen > skb->len 或 ulen < sizeof(udphdr) → short_packet
        ├─ ulen < skb->len  → pskb_trim_rcsum(skb, ulen) 裁掉以太网填充
        ├─ udp4_csum_init(skb, uh)             初始化 checksum 状态
        ├─ sk = inet_steal_sock(...)           ① 抢 early demux 预取的 sk
        ├─ sk ? udp_sk_rx_dst_set(sk, skb_dst(skb)) : 0
        ├─ sk ? udp_unicast_rcv_skb(sk, skb, uh) : 0
        ├─ rt->rt_flags & (BROADCAST|MULTICAST) → __udp4_lib_mcast_deliver()
        ├─ sk = __udp4_lib_lookup_skb(skb, uh->source, uh->dest)
        │      └─ sk ? udp_unicast_rcv_skb(sk, skb, uh)
        └─ no_sk:  xfrm4_policy_check(NULL) → nf_reset_ct → 校验和 → UDP_MIB_NOPORTS
                   → icmp_send(ICMP_DEST_UNREACH, ICMP_PORT_UNREACH)
```

**`inet_steal_sock()`**(`include/net/inet_hashtables.h:448`)是 v7.3.9 的关键点:early demux 若命中,会把 `skb->sk` 设成目标 socket 并设 `skb->destructor = sock_pfree`。`inet_steal_sock()` 用 `skb_steal_sock()` 取回它,如果该 socket 是未连接的 UDP(`sk_state == TCP_CLOSE`)且属于 reuseport 组,则再用 `inet_lookup_reuseport()` 在组内重新选一个——因为 early demux 在 `ip_rcv_finish_core()` 里选的是"组内第一个",而真正的分发应该按四元组哈希。

**`udp_get_len()` 的 BIG TCP 特例**(`include/linux/udp.h:26`):`uh->len == 0` 且 `skb_is_gso(skb)` 时返回 `skb->len - dataoff`。这是为了支持超过 65535 字节的"大 TCP/UDP"分片:发送侧 `udp_set_len()` 在 `len >= GRO_LEGACY_MAX_SIZE` 时把 `uh->len` 写成 0(见 `include/linux/udp.h:42`),接收侧据此还原真实长度。

**组播分发 `__udp4_lib_mcast_deliver()`**(`net/ipv4/udp.c:2508`):注意 `first` 的用法——第一个匹配的 socket **不克隆**,直接记下来;后续每个匹配 socket 拿一个 `skb_clone()`;循环结束后才把原始 skb 交给 `first`。这样 N 个监听者只做 N-1 次克隆。若 `hslot->count > 10`,改走 `hash2`(先 `(daddr,dport)` 桶,再 `(INADDR_ANY,dport)` 桶)。没有任何匹配者时计 `UDP_MIB_IGNOREDMULTI` 并释放。

### 3.4 入队与内存记账:`__udp_enqueue_schedule_skb`

这是 UDP 相对 RAW/PING 最复杂的地方。设计目标:**软中断上下文不持 `sk_receive_queue` 锁也能入队**。

```text
__udp_enqueue_schedule_skb(sk, skb)          net/ipv4/udp.c:1677
  ├─ rmem = sk_rmem_alloc + udp_prod_queue[numa_node_id()]->rmem_alloc
  ├─ rmem + skb->truesize > sk_rcvbuf  → drop（队列非空，或 rcvbuf 过大时）
  ├─ rmem > rcvbuf/2 → skb_condense()  压成线性 skb
  ├─ udp_set_dev_scratch(skb)           把 truesize/len/csum 状态缓存进 dev_scratch
  ├─ llist_add(&skb->ll_node, &prod_queue->ll_root)
  │     └─ 返回 false（非首节点）→ 直接返回，无锁！
  └─ 首节点：llist_del_all() → llist_reverse_order() → 加锁批量挂到 sk_receive_queue
        ├─ udp_rmem_schedule()   __sk_mem_schedule(sk, delta, SK_MEM_RECV)
        ├─ sk_forward_alloc_add(sk, -size) ; __skb_queue_tail() → sk_data_ready()
```

**两段式记账**:`sk->sk_rmem_alloc` 是"已经 charge 到 socket 的量",`udp_prod_queue->rmem_alloc` 是"已经 charge 但还没挂到队列的量"。判断队列是否满时两者相加(`net/ipv4/udp.c:1701`),保证无锁快路径不会超卖 `sk_rcvbuf`。失败时计 `UDP_MIB_MEMERRORS` + `UDP_MIB_INERRORS` 并用 `SKB_DROP_REASON_PROTO_MEM` 丢包。

**`reader_queue` 与 `forward_deficit`**:`udp_sock` 里有一个 `reader_queue`(`skb_queue_head_init` 于 `udp_lib_init_sock()`,`include/net/udp.h:285`)。`udp_rmem_release()`(`net/ipv4/udp.c:1608`)在释放skb 内存时**不立即**把配额还给 `sk_forward_alloc`,而是累加到 `forward_deficit`;只有累计超过 `forward_threshold`(默认 `sk_rcvbuf >> 2`)才一次性按页对齐归还(`__sk_mem_reduce_allocated()`)。同时它把 `sk_receive_queue` 整体 `splice` 到 `reader_queue`,让后续 `recvmsg()` 只需锁 `reader_queue`,减少锁竞争。

**为什么需要 `llist`**:软中断里每包都要 `spin_lock(&sk_receive_queue->lock)` 是明显瓶颈。`llist_add()` 是 xchg 级别的单生产者操作,只有"队列从空变非空"的那个 CPU 才需要真正加锁做批处理。

### 3.5 校验和:惰性计算

UDP 的校验和策略可以概括为"**能不算就不算,能晚算就晚算**"。

| 阶段 | 函数 | 做什么 |
| ---- | ---- | ------ |
| 收包初始化 | `udp4_csum_init()`(`net/ipv4/udp.c:2582`) | `skb_checksum_init_zero_check()`:若 `uh->check == 0`(IPv4 允许)直接标记无需校验;若硬件已给出 `CHECKSUM_COMPLETE` 但 `csum_valid == 0`,再细分是"软件算错了"还是"硬件说错了" |
| 入队前 | `udp_queue_rcv_one_skb()` | 只在**有 socket filter** 或**要交给 encap_rcv** 时才调 `udp_lib_checksum_complete()` 真正算一遍(`net/ipv4/udp.c:2428`) |
| 出队时 | `udp_recvmsg()` | 若 `copied == ulen` 且非 `MSG_PEEK`,走 `skb_copy_and_csum_datagram_msg()` **边拷贝边算**;否则先算后拷(`net/ipv4/udp.c:2095`) |
| 拉头部 | `udp_csum_pull_header()`(`include/net/udp.h:264`) | `skb_pull_rcsum()` 把 UDP 头从 `skb->csum` 中"减掉",使剩余校验和只覆盖载荷 |

**`udp_lib_checksum_complete()`**(`include/net/udp.h:222`)的短路条件是 `!skb_csum_unnecessary(skb) && __skb_checksum_complete(skb)`——如果网卡/协议栈已经标记了 `CHECKSUM_UNNECESSARY`,直接返回 0。

**发送侧**三个层次:`sk_no_check_tx`(`SO_NO_CHECK`)→ `uh->check = 0`、`CHECKSUM_NONE`;`skb->ip_summed == CHECKSUM_PARTIAL` → `udp4_hwcsum()` 只填伪头和 `csum_start/csum_offset`;否则 `uh->check = csum_tcpudp_magic(saddr, daddr, len, IPPROTO_UDP, udp_csum(skb))`,其中 `udp_csum()`(`include/net/udp.h:244`)把 `frag_list` 上每个分片的 `csum` 累加起来。IPv4 中 `uh->check == 0` 是合法的(表示"未计算"),所以软件算出 0 时要写成 `CSUM_MANGLED_0`;IPv6 中 0 非法,`udp_v6_send_skb()` 同样做这个转换(`net/ipv6/udp.c:1440`)。

### 3.6 ICMP 差错:`udp_err`

`net/ipv4/udp.c:931`。ICMP 差错里携带的是"我们发出去的包"的头,所以查找是**反向**的:`__udp4_lib_lookup(net, iph->daddr /*本地*/, uh->dest /*本地端口*/, iph->saddr, uh->source, ...)`。

```text
udp_err(skb, info)
  ├─ udp_err_update_exception(): FRAG_NEEDED → ipv4_update_pmtu；REDIRECT → ipv4_redirect
  ├─ 反向 __udp4_lib_lookup()
  ├─ !sk 或 encap_type ?  → __udp4_lib_err_encap()
  │     ├─ 先试"不反转端口"的查找（VXLAN/Geneve 两端同端口）
  │     └─ 再遍历 iptun_encaps[] 调每个 err_handler（FoU/GUE 任意端口）
  ├─ type/code → err + harderr（icmp_err_convert[]）
  ├─ tunnel ? encap_err_rcv(sk, skb, err, uh->dest, info, uh+1) : 0
  └─ !RECVERR ?  (harderr && ESTABLISHED) 才报错
               否则 ip_icmp_error() 排进 sk_error_queue → sk_err → sk_error_report()
```

**`harderr` 决定"不订阅错误也要吵"**:`icmp_err_convert[]` 把每个 `ICMP_DEST_UNREACH` 子码标成 `fatal` 或非 fatal。只有 fatal(如 `PORT_UNREACH`、`FRAG_NEEDED`)才会穿过 `IP_RECVERR` 未设置的屏障,且还要求 socket 已连接——未连接的 socket 收到端口不可达无法判断是哪个数据报引起的(UDP 没有序列号)。这实现了 RFC 1122 4.1.3.3。

**`FRAG_NEEDED` 特殊**:`ipv4_sk_update_pmtu()` 更新路由缓存里的 PMTU;若 `pmtudisc == IP_PMTUDISC_DONT`,则不报错直接 `goto out`——应用明确说了"别做 PMTU 发现"。

### 3.7 发送:`udp_sendmsg` 与 cork

```text
udp_sendmsg(sk, msg, len)
  ├─ corkreq = udp_test_bit(CORK, sk) || (msg_flags & MSG_MORE)
  ├─ 已有 pending ? → 加锁 → goto do_append_data（续写同一个数据报）
  ├─ ulen = len + sizeof(struct udphdr)
  ├─ 解析地址（msg_name 或 connected socket）
  ├─ ipcm_init_sk(&ipc, inet)  ;  ipc.gso_size = up->gso_size
  ├─ msg_controllen ? udp_cmsg_send() → 需要时再 ip_cmsg_send()
  ├─ 复制 inet_opt 到栈上 opt_copy（避免持 RCU 走完整个发送）
  ├─ BPF_CGROUP_RUN_PROG_UDP4_SENDMSG_LOCK（仅未连接时）
  ├─ connected ? rt = dst_rtable(sk_dst_check(sk, 0)) : 0
  ├─ !rt → flowi4_init_output() → ip_route_output_flow() → sk_dst_set()
  └─ !corkreq → ip_make_skb() 快路径 → udp_send_skb() → return
     corkreq → lock_sock → pending = AF_INET → ip_append_data()
               → !corkreq ? udp_push_pending_frames() : 0
```

**cork 的两条路径**(06 篇 §3.5 讲了 `ip_append_data` 本身,这里只讲 UDP 如何用它):

- **无 cork 快路径**:`ip_make_skb()` 是 `ip_append_data()` 的无锁变体,用局部队列与 `current->task_frag` 代替 `sk->sk_write_queue`。所以**普通的 `sendto()` 全程不拿 socket 锁**——这是 UDP 相对 TCP 最大的性能优势。开头 `if (READ_ONCE(up->pending))` 的那个 `lock_sock()` 只是"如果别人正在攒包,我要接着攒",正常路径不进。
- **cork 慢路径**:`up->len += ulen`,然后 `ip_append_data()`;若 `corkreq` 为真,传给 `ip_append_data()` 的 flags 强制加上 `MSG_MORE`,让 IP 层不要急着构头。直到 `udp_push_pending_frames()` 或 `UDP_CORK` 清零(`udp_lib_setsockopt()` 的 `case UDP_CORK`)才冲刷。

**`ipcm_init_sk()`**(`include/net/ip.h:100`)把 `inet->tos`、`sk_bound_dev_if`、`inet_saddr`、`inet_num` 拷进 `struct ipcm_cookie`,作为"本次发送的 IP 层参数快照"。`up->len` 由 `udp_push_pending_frames()` 结束时清零,它不参与 `udphdr->len` 的填写——后者由 `udp_send_skb()` 用 `skb->len - offset` 现算。

### 3.8 `udp_send_skb`:填头、校验和、GSO

`net/ipv4/udp.c:1113`。填头三行:`uh->source = inet_sport`、`uh->dest = fl4_dport`、`udp_set_len_short(uh, len)`,然后 `uh->check = 0`。若 `cork->gso_size` 非零,先做四条 `UDP_SEGMENT` 前置检查:

| 检查 | 理由 |
| ---- | ---- |
| `hlen + min(datalen, gso_size) > fragsize` | 一个段连 IP+UDP 头都放不进 MTU,分段必然失败 |
| `datalen > gso_size * UDP_MAX_SEGMENTS`(`1<<7`) | 段数超过 128,`gso_segs` 会溢出,同时保护后续 `skb_segment()` 的循环 |
| `sk_no_check_tx` | 硬件分段要求 `CHECKSUM_PARTIAL`,而 `SO_NO_CHECK` 走的是 `CHECKSUM_NONE`,二者矛盾 |
| `dst_xfrm(skb_dst(skb))` | IPsec 变换会在分段之后重新封装,长度与校验和都会变 |

通过后若 `datalen > gso_size`,就设 `gso_size`/`gso_type = SKB_GSO_UDP_L4`/`gso_segs = DIV_ROUND_UP(datalen, gso_size)` 并 `goto csum_partial`——**载荷的校验和留给分段后的每一段算**。

最后三分支按"代价从低到高"排列:`sk_no_check_tx` → `CHECKSUM_NONE`;`ip_summed == CHECKSUM_PARTIAL` → `udp4_hwcsum()` 只填伪头;否则软件 `csum_tcpudp_magic(..., udp_csum(skb))`。

**`udp_set_len_short()` vs `udp_set_len()`**(`include/linux/udp.h:47` 与 `:42`):前者在 `len >= GRO_LEGACY_MAX_SIZE` 时用 `DEBUG_NET_WARN_ON_ONCE` 警告——发送路径不允许超长;后者在那种情况下写 0 以支持 BIG TCP 接收。这是一对刻意的非对称设计。

### 3.9 early demux:字段没了,机制还在

`udp_v4_early_demux()`(`net/ipv4/udp.c:2806`)返回 `enum skb_drop_reason`,由 `ip_rcv_finish_core()`(`net/ipv4/ip_input.c:367`)在 `sysctl_udp_early_demux` 打开且 `!skb_dst(skb) && !skb->sk && !ip_is_fragment(iph)` 时调用。它做三件事:

1. **多播**:先 `ip_check_mc_rcu()` 确认本机确实加入了该组,再用 `__udp4_lib_mcast_demux_lookup()`(`net/ipv4/udp.c:2745`)找**唯一**匹配者(多于一个就放弃,因为无法在 early 阶段做克隆分发);
2. **单播**:`__udp4_lib_demux_lookup()`(`net/ipv4/udp.c:2780`)只检查 `hash2` 桶的**第一个** socket 是否四元组精确匹配——链表可能很长,不能在 early demux 里遍历;
3. **缓存 dst**:`skb_dst_set_noref(skb, dst)` 把 `sk->sk_rx_dst` 借给这个 skb(不取引用),省掉后面 `ip_route_input_noref()` 的一次路由查找;对未连接多播 socket 还要 `ip_mc_validate_source()` 校验源地址。

**"只对 `PACKET_HOST` 生效"**是安全考虑:对转发流量做 early demux 会把 `skb->sk` 指向本机 socket,破坏转发路径。IPv6 版 `udp_v6_early_demux()`(`net/ipv6/udp.c:1228`)更保守,只处理 `PACKET_HOST`,不处理多播。

### 3.10 RAW:按协议号哈希,克隆分发

**接收**:`ip_protocol_deliver_rcu()` 在调 `ipprot->handler` **之前**先调 `raw_local_deliver()`(`net/ipv4/raw.c:207`)——所以 RAW socket 能看到包括 UDP/TCP 在内的所有协议包,且**早于**协议处理器。

```text
raw_local_deliver(skb, protocol)         net/ipv4/raw.c:207
  └─ raw_v4_input(net, skb, ip_hdr(skb), raw_hashfunc(net, protocol))
        └─ sk_for_each_rcu(sk, &raw_v4_hashinfo.ht[hash])
              ├─ raw_v4_match(): net_eq + inet_num == protocol
              │                  + inet_daddr/inet_rcv_saddr 为 0 或匹配
              │                  + raw_sk_bound_dev_eq(dif, sdif)
              ├─ iph->protocol == IPPROTO_ICMP ? icmp_filter(sk, skb) : 0
              ├─ ip_mc_sf_allow() ; sk_rmem_alloc >= sk_rcvbuf → sk_drops_inc()
              └─ skb_clone(GFP_ATOMIC) → raw_rcv(sk, clone)
                    └─ xfrm4_policy_check → nf_reset_ct → skb_push(network_offset)
                       → raw_rcv_skb → sock_queue_rcv_skb_reason
```

**`icmp_filter()`**(`net/ipv4/raw.c:143`)读 `raw_sk(sk)->filter.data` 的第 `type` 位;只有 `type < 32` 才过滤(未知类型默认放行)。这个位图由 `ICMP_FILTER`(`SOL_RAW`)设置,`raw_seticmpfilter()`(`net/ipv4/raw.c:813`)限制 `inet_num == IPPROTO_ICMP` 才可用。

**发送的两条分支**(`raw_sendmsg()`,`net/ipv4/raw.c:490`):

- **`IP_HDRINCL`**(`inet_test_bit(HDRINCL, sk)`)→ `raw_send_hdrinc()`(`net/ipv4/raw.c:334`):用户自己提供完整 IP 头。内核**只改 4 个字段**:`iph->saddr`(若为 0 则填路由源地址)、`iph->tot_len`、`iph->id`(若为 0 则 `ip_select_ident()`)、`iph->check`(`ip_fast_csum()`)。同时 `ipc.protocol = IPPROTO_RAW`(向后兼容),并用 `FLOWI_FLAG_KNOWN_NH` 告诉路由子系统"下一跳已知,不必再查"。注意 **`IP_HDRINCL` + IP 选项是非法组合**(`net/ipv4/raw.c:583`),因为选项会插在用户给的 IP 头之后,破坏其布局。
- **非 `IP_HDRINCL`** → `ip_append_data()` + `raw_getfrag()`(`net/ipv4/raw.c:459`)。`raw_getfrag()` 先从 `raw_frag_vec` 里拷出 `rfv->hlen` 字节的"探测头"(ICMP 时为 type/code 两字节),再调 `ip_generic_getfrag()` 取用户数据。这样 `raw_probe_proto_opt()`(`net/ipv4/raw.c:439`)能提前把 `fl4_icmp_type`/`fl4_icmp_code` 告诉路由子系统(用于 xfrm 策略选择),而不必先拷整个数据报。

**`raw_close()`**(`net/ipv4/raw.c:691`)会调 `ip_ra_control(sk, 0, NULL)`——RAW socket 可能通过 `IP_ROUTER_ALERT` 之类被内核直接引用(如 mrouted),关闭时必须解除。

### 3.11 PING:非特权 ICMP 的数据报套接字

PING socket 是 `SOCK_DGRAM` + `IPPROTO_ICMP`(`net/ipv4/af_inet.c:1181` 的 `inetsw_array` 条目),`ops = &inet_sockraw_ops`,`flags = INET_PROTOSW_REUSE`。它**不是** RAW socket,所以 `inet_create()` 里那句 `if (sock->type == SOCK_RAW && !ns_capable(net->user_ns, CAP_NET_RAW))` 不生效。

**权限模型**完全在 `ping_init_sock()`(`net/ipv4/ping.c:248`):进程的 **effective gid** 或**任一附加组**落在 `[ping_group_range[0], ping_group_range[1]]` 闭区间内即可;默认 `1 0`(空区间)即默认关闭。这比 `CAP_NET_RAW` 精细得多——可以只给某个组开 ICMP echo,而不给它抓包/伪造 IP 头的能力。函数同时把 `AF_INET6` socket 的 `sk_ipv6only` 置 1。

**收发路径**:

- **发送** `ping_v4_sendmsg()`(`net/ipv4/ping.c:688`):`ping_common_sendmsg()` 先校验 ICMP 头(只允许 `ICMP_ECHO`/`ICMP_EXT_ECHO`,`ping_supported()` `net/ipv4/ping.c:471`),再 `ip_append_data()` + `ping_getfrag()`(`net/ipv4/ping.c:604`)。`ping_getfrag()` 用 `csum_and_copy_from_iter_full()` 边拷边累加校验和到 `pfh->wcheck`;`ping_v4_push_pending_frames()`(`net/ipv4/ping.c:628`)把 ICMP 头本身的校验和加上去、折叠、`memcpy` 回首分片,然后 `ip_push_pending_frames()`。**`pfh.icmph.un.echo.id` 强制写成 `inet->inet_sport`**——内核不允许用户伪造 ICMP id。
- **接收** `ping_rcv()`(`net/ipv4/ping.c:957`):由 `icmp_rcv()` 在看到 `ICMP_ECHOREPLY`/`ICMP_EXT_ECHOREPLY` 时调用(`net/ipv4/icmp.c:1531`)。它 `skb_push()` 把 ICMP 头推回去,按 `icmph->un.echo.id` 查 `ping_lookup()`,命中就 `__ping_queue_rcv_skb()` → `sock_queue_rcv_skb_reason()`。
- **差错** `ping_err()`(`net/ipv4/ping.c:484`):与 `udp_err()` 结构几乎相同,但有两个特例——`ICMP_SOURCE_QUENCH` 和 `ICMP_REDIRECT` 都报 `EREMOTEIO`(ping 想看到这些"不是错误的错误")。

**为什么 PING 不复用 UDP 的表**:PING 的"端口"是 ICMP id(16 位),语义与 UDP 端口不同;且 PING socket 数量极少,用一张 64 桶的全局表足够,不需要 `hash2`/`hash4` 和打分机制。

### 3.12 UDP offload:只讲协议回调

设备层的 GSO/GRO 框架见 03 篇。`udpv4_offload_init()`(`net/ipv4/udp_offload.c:987`)只注册三个回调:`gso_segment = udp4_ufo_fragment`、`gro_receive = udp4_gro_receive`、`gro_complete = udp4_gro_complete`。

- **`udp4_ufo_fragment()`**(`net/ipv4/udp_offload.c:639`)——名字里的 "UFO"(UDP Fragmentation Offload)是历史遗留。v7.3.9 中硬件 UFO(`NETIF_F_UFO`)已删除,这个函数只作为**软件回退**存在:遇到 `SKB_GSO_UDP_L4`(UDP GSO)就调 `__udp_gso_segment()`(`net/ipv4/udp_offload.c:481`);遇到旧的 `SKB_GSO_UDP`(IP 分片语义)则先算好整个 UDP 校验和再 `skb_segment()`,由 `inet_gso_segment()` 回填 `frag_off`。
- **`__udp_gso_segment()`** 是 UDP GSO 的核心:先判断网卡能否直接分段(`skb_gso_ok()`),能就只修正 `gso_segs` 返回 NULL(表示"不用软件分段");否则 `skb_pull()` 掉 UDP 头、`skb_segment()` 切片,然后用 `csum16_add(csum16_sub(uh->check, uh->len), htons(newlen))` **增量修正**每段的校验和——这是 RFC 1624 的经典技巧,避免对每段重算整个载荷。
- **`udp4_gro_receive()`**(`net/ipv4/udp_offload.c:877`)→ `udp_gro_receive()`(`net/ipv4/udp_offload.c:783`):若 `sk` 有 `gro_receive` 回调(隧道 socket),走 `udp_tunnel_gro_rcv()` 让隧道自己解析内层;否则若网卡支持 `NETIF_F_GRO_UDP_FWD` 或 socket 设了 `UDP_GRO`,走 `udp_gro_receive_segment()`(`net/ipv4/udp_offload.c:701`)做 L4 聚合(要求 `uh->check != 0`、`ulen == skb_gro_len()`、上限 `UDP_GRO_CNT_MAX = 64` 段)。**普通 UDP 默认不做 GRO**。
- **`udp4_gro_complete()`**(`net/ipv4/udp_offload.c:962`):fraglist 模式下置 `SKB_GSO_FRAGLIST|SKB_GSO_UDP_L4`;否则补上伪头校验和,调 `udp_gro_complete()`(`net/ipv4/udp_offload.c:925`),后者按 `lookup` 回调找到 socket,有 `gro_complete` 就交给隧道(`SKB_GSO_UDP_TUNNEL_CSUM`),没有就走 `udp_gro_complete_segment()` 置 `CHECKSUM_PARTIAL`。

**接收侧的 `udp_rcv_segment()`**(`include/net/udp.h:580`):如果收到的 GSO 包不是 socket 想要的(`udp_unexpected_gso()`,`include/linux/udp.h:214`),就在协议层把它切开再逐段入队。它**显式丢弃 `SKB_GSO_UDP`**(旧 UFO 类型),并给 `PACKET_LOOPBACK` 的包重置 `ip_summed = CHECKSUM_PARTIAL`(因为 `dev_loopback_xmit()` 会把它改成 `CHECKSUM_UNNECESSARY`)。

### 3.13 IPv6 对照

主干与 IPv4 一一对应,差异集中在地址长度、校验和必选性、扩展头。

| 维度 | IPv4 | IPv6 |
| ---- | ---- | ---- |
| 协议/套接字注册 | `net_hotdata.udp_protocol`(`net/ipv4/af_inet.c:1927`)+ `inetsw_array[]`(`:1161`) | `net_hotdata.udpv6_protocol`(`net/ipv6/udp.c:1960`,`INET6_PROTO_NOPOLICY \| INET6_PROTO_FINAL`)+ `udpv6_protosw`(`:1948`) |
| 哈希 / 查找 | `ipv4_portaddr_hash()`/`udp_ehashfn()`(`net/ipv4/udp.c:406`)/`__udp4_lib_lookup()`(`:677`) | `ipv6_portaddr_hash()`/`udp6_ehashfn()`(`net/ipv6/udp.c:78`)/`__udp6_lib_lookup()`(`:345`) |
| 接收 | `udp_rcv()`(`net/ipv4/udp.c:2634`) | `udpv6_rcv()`(`net/ipv6/udp.c:1083`) |
| 发送 | `udp_sendmsg()`(`net/ipv4/udp.c:1255`) | `udpv6_sendmsg()`(`net/ipv6/udp.c:1476`) |
| 构头+校验和 | `udp_send_skb()`(`net/ipv4/udp.c:1113`) | `udp_v6_send_skb()`(`net/ipv6/udp.c:1373`) |
| ICMP 差错 | `udp_err()`(`net/ipv4/udp.c:931`) | `udpv6_err()`(`net/ipv6/udp.c:705`) |
| early demux | `udp_v4_early_demux()`(多播+单播) | `udp_v6_early_demux()`(仅单播 `PACKET_HOST`) |
| offload | `udpv4_offload_init()`(`net/ipv4/udp_offload.c:987`) | `udpv6_offload_init()`(`net/ipv6/udp_offload.c:191`) |
| RAW | `raw_v4_input()`(`net/ipv4/raw.c:169`) | `ipv6_raw_deliver()`(`net/ipv6/raw.c:142`) |
| PING | `ping_prot`(`net/ipv4/ping.c:979`),`/proc/net/icmp` | `pingv6_prot`(`net/ipv6/ping.c:196`),`/proc/net/icmp6` |

**几个 IPv6 特有的点**:

- **v4-mapped 地址自动降级**:`udpv6_sendmsg()` 发现目的地址是 `::ffff:a.b.c.d` 时,临时把 `msg->msg_name` 换成一个 `sockaddr_in` 然后调 `udp_sendmsg()`,发完再换回来(`net/ipv6/udp.c:1541` 的 `do_udp_sendmsg` 标签)。`ipv6_only_sock(sk)` 为真时直接返回 `-ENETUNREACH`。
- **零校验和**:`UDP_NO_CHECK6_TX`/`UDP_NO_CHECK6_RX`(`UDP_FLAGS_NO_CHECK6_TX`/`RX`)是 IPv6 专属选项。`udpv6_rcv()` 在 `!uh->check && !udp_get_no_check6_rx(sk)` 时调 `udp6_csum_zero_error()`(`net/ipv6/udp.c:937`)并丢弃(RFC 6936 允许隧道场景用零校验和,但必须显式开启)。IPv4 中零校验和是默认合法的。
- **`udpv6_sendmsg()` 没有 `connected` 快路径的路由缓存复用那么直接**:它用 `ip6_sk_dst_lookup_flow()`(`net/ipv6/udp.c:1706`),且要处理 `flowlabel`(`fl6_sock_lookup()`)、sticky pktinfo、scope_id 等。
- **`udpv6_push_pending_frames()`**(`net/ipv6/udp.c:1455`)第一件事是 `if (up->pending == AF_INET) return udp_push_pending_frames(sk);`——因为 v4-mapped 发送把 `pending` 设成了 `AF_INET`。
- **RAWv6 的校验和是强制的**:`rawv6_rcv()`(`net/ipv6/raw.c:389`)里,若 `rp->checksum` 未置位就强制 `ip_summed = CHECKSUM_UNNECESSARY`;否则用 `csum_ipv6_magic()` 校验整个原始数据报(含 IPv6 头),`HDRINCL` 模式下还要 `skb_checksum_complete()`。此外 `ipv6_raw_deliver()` 会按 `nexthdr` 分派过滤:`IPPROTO_ICMPV6` 用 `icmpv6_filter()`,`IPPROTO_MH` 用可注册的 `mh_filter`(`CONFIG_IPV6_MIP6`)。
- **`ip6_datagram_*`**:`net/ipv6/datagram.c` 提供 `__ip6_datagram_connect()`(`:142`)、`ip6_datagram_connect()`(`:279`)、`ip6_datagram_recv_ctl()`(`:793`)、`ip6_datagram_send_ctl()`(`:801`)、`ip6_datagram_release_cb()`(`:122`),分别对应 IPv4 的 `net/ipv4/datagram.c` 与 `ip_sockglue.c` 中的 cmsg 处理。`ping_prot.connect = ip4_datagram_connect`,`pingv6_prot.connect = ip6_datagram_connect_v6_only`(`net/ipv6/datagram.c:290`,拒绝 v4-mapped)。

### 3.14 `/proc`

| 文件 | 生成函数 | 内容 |
| ---- | -------- | ---- |
| `/proc/net/udp` | `udp4_seq_show()`(`net/ipv4/udp.c:3343`)/`udp4_format_sock()`(`:3322`) | `sl local_address rem_address st tx_queue rx_queue tr tm->when retrnsmt uid timeout inode ref pointer drops` |
| `/proc/net/udp6` | `udp6_seq_show()`(`net/ipv6/udp.c:1870`) | 同上,IPv6 格式 |
| `/proc/net/raw` | `raw_seq_show()`(`net/ipv4/raw.c:1068`)/`raw_sock_seq_show()`(`:1049`) | 同上;`rem_address` 端口列固定为 0,`local_address` 端口列是协议号 |
| `/proc/net/raw6` | `raw6_seq_show()`(`net/ipv6/raw.c:1240`) | 同上,IPv6 |
| `/proc/net/icmp` | `ping_v4_seq_show()`(`net/ipv4/ping.c:1109`) | **PING** socket 列表 |
| `/proc/net/icmp6` | `ping_v6_seq_show()`(`net/ipv6/ping.c:232`) | 同上,IPv6 |

注意 **v7.3.9 中没有 `/proc/net/ping`**:PING socket 的 proc 节点名叫 `icmp`/`icmp6`(`ping_v4_proc_init_net()` `net/ipv4/ping.c:1132`、`ping_v6_proc_init_net()` `net/ipv6/ping.c:253`)。这是有意的——这些节点在 ping socket 引入之前就存在(以前是 RAW ICMP socket 的列表),为了兼容保留了名字。

`/proc/net/udp` 的 `rx_queue` 列显示的是 `udp_rqueue_get(sk)`(`include/net/udp.h:380`)= `sk_rmem_alloc_get(sk) - forward_deficit`,即扣掉"尚未归还的转发配额"后的真实占用。

## 4. 关键代码走读

### 4.1 `net/ipv4/udp.c:1255(udp_sendmsg)`

```c
	fl4 = &inet->cork.fl.u.ip4;
	if (READ_ONCE(up->pending)) {
		/* There are pending frames.
		 * The socket lock must be held while it's corked.
		 */
		lock_sock(sk);
		if (likely(up->pending)) {
			if (unlikely(up->pending != AF_INET)) {
				release_sock(sk);
				return -EINVAL;
			}
			goto do_append_data;
		}
		release_sock(sk);
	}
	ulen += sizeof(struct udphdr);
```

**为什么这样写**:这是 cork 的"续写"入口。`up->pending` 用 `READ_ONCE()` 无锁读——如果为 0(绝大多数情况),立刻往下走,**不拿锁**。只有发现非零才加锁重读(double-check),因为另一个线程可能正在攒包。`up->pending != AF_INET` 说明是 IPv6 socket 攒的包,不能混写,返回 `-EINVAL`。

```c
	/* Lockless fast path for the non-corking case. */
	if (!corkreq) {
		struct inet_cork cork;

		skb = ip_make_skb(sk, fl4, ip_generic_getfrag, msg, ulen,
				  sizeof(struct udphdr), &ipc, &rt,
				  &cork, msg->msg_flags);
		err = PTR_ERR(skb);
		if (!IS_ERR_OR_NULL(skb))
			err = udp_send_skb(skb, fl4, &cork);
		goto out;
	}
	/* ... */
do_append_data:
	up->len += ulen;
	err = ip_append_data(sk, fl4, ip_generic_getfrag, msg, ulen,
			     sizeof(struct udphdr), &ipc, &rt,
			     corkreq ? msg->msg_flags|MSG_MORE : msg->msg_flags);
	if (err)
		udp_flush_pending_frames(sk);
	else if (!corkreq)
		err = udp_push_pending_frames(sk);
	else if (unlikely(skb_queue_empty(&sk->sk_write_queue)))
		WRITE_ONCE(up->pending, 0);
```

**为什么这样写**:`ip_make_skb()` 返回的是"构好 IP 头、拉好 UDP 头空间、填好载荷"但**还没发**的 skb。这个缝隙让 `udp_send_skb()` 有机会填 `udphdr`、算校验和、设 `gso_size`——必须在 `ip_local_out()` 之前完成;`cork` 是栈上局部变量,整条快路径不触碰 `sk->sk_write_queue`,天然无锁。慢路径注意 `corkreq ? ... | MSG_MORE`:即使本次没有 `MSG_MORE`,只要 `UDP_CORK` 置位就要加,让 IP 层不要构头;而 `!corkreq` 时若队列意外为空(零长度发送),要把 `pending` 清零,否则 socket 会永远卡在 cork 状态。

### 4.2 `net/ipv4/udp.c:2634(udp_rcv)`

```c
	uh   = udp_hdr(skb);
	ulen = udp_get_len(skb, uh, 0);
	saddr = ip_hdr(skb)->saddr;
	daddr = ip_hdr(skb)->daddr;

	if (ulen > skb->len)
		goto short_packet;
	if (ulen < sizeof(*uh))
		goto short_packet;

	if (ulen < skb->len) {
		if (pskb_trim_rcsum(skb, ulen))
			goto short_packet;
		uh = udp_hdr(skb);
	}
```

**为什么这样写**:三个检查各有含义。`ulen > skb->len` 说明头里声称的长度超过实际收到的字节(截断包);`ulen < sizeof(*uh)` 说明连 UDP 头都不完整;`ulen < skb->len` 说明有填充(以太网最小帧长),需要 `pskb_trim_rcsum()` 裁掉——`_rcsum` 后缀表示裁掉的字节要从 `skb->csum` 中扣除,否则校验和会算错。裁剪后必须**重新取 `uh`**,因为 `pskb_trim_rcsum()` 可能触发 `__pskb_pull_tail()` 改变 `skb->head`。

```c
	sk = inet_steal_sock(net, skb, sizeof(struct udphdr), saddr, uh->source, daddr, uh->dest,
			     &refcounted, udp_ehashfn);
	if (IS_ERR(sk))
		goto no_sk;

	if (sk) {
		struct dst_entry *dst = skb_dst(skb);
		int ret;

		if (unlikely(rcu_dereference(sk->sk_rx_dst) != dst))
			udp_sk_rx_dst_set(sk, dst);

		ret = udp_unicast_rcv_skb(sk, skb, uh);
		if (refcounted)
			sock_put(sk);
		return ret;
	}
```

**为什么这样写**:`inet_steal_sock()`(`include/net/inet_hashtables.h:448`)可能返回 `ERR_PTR`(`skb_steal_sock()` 失败)或 `NULL`(没做 early demux)。若 early demux 预取的 socket 是未连接 UDP 且属于 reuseport 组,它会再用 `inet_lookup_reuseport()` 在组内重选——因为 early demux 在 `ip_rcv_finish_core()` 里选的是"组内第一个",而真正的分发应该按四元组哈希。`udp_sk_rx_dst_set()`(`net/ipv4/udp.c:2491`)用 `xchg()` 而不是 `sk_dst_set()`——注释明确说"For UDP, we use xchg() to guard against concurrent changes"。`refcounted` 表示是否需要 `sock_put()`:early demux 预取的 socket 是 no-ref 的。

### 4.3 `net/ipv4/udp.c:2393(udp_queue_rcv_one_skb)`

```c
	if (!xfrm4_policy_check(sk, XFRM_POLICY_IN, skb)) {
		drop_reason = SKB_DROP_REASON_XFRM_POLICY;
		goto drop;
	}
	nf_reset_ct(skb);

	if (static_branch_unlikely(&udp_encap_needed_key) &&
	    READ_ONCE(up->encap_type)) {
		int (*encap_rcv)(struct sock *sk, struct sk_buff *skb);
		encap_rcv = READ_ONCE(up->encap_rcv);
		if (encap_rcv) {
			int ret;
			/* Verify checksum before giving to encap */
			if (udp_lib_checksum_complete(skb))
				goto csum_error;
			ret = encap_rcv(sk, skb);
			if (ret <= 0) {
				__UDP_INC_STATS(net, UDP_MIB_INDATAGRAMS);
				return -ret;
			}
		}
		/* FALLTHROUGH -- it's a UDP Packet */
	}
```

**为什么这样写**:这是隧道回调的挂载点。旧版的 `udp_encap_recv()` 独立函数在 v7.3.9 中**不存在**,逻辑被内联到这里。返回值约定是 `<0` 表示"请用 `-ret` 作为协议号重新提交"(`ip_protocol_deliver_rcu()` 的 `resubmit` 标签处理),`0` 表示已消费,`>0` 表示"继续当 UDP 包处理"。**先校验再交给 encap** 是必要的:隧道解析器会直接读内层字节,校验和错误会导致它解析垃圾。

```c
	prefetch(&sk->sk_rmem_alloc);
	if (rcu_access_pointer(sk->sk_filter) &&
	    udp_lib_checksum_complete(skb))
			goto csum_error;

	drop_reason = sk_filter_trim_cap(sk, skb, sizeof(struct udphdr));
	if (drop_reason)
		goto drop;

	udp_csum_pull_header(skb);

	ipv4_pktinfo_prepare(sk, skb, true);
	return __udp_queue_rcv_skb(sk, skb);
```

**为什么这样写**:`prefetch()` 把即将读的 `sk_rmem_alloc` 提前拉进 cache——下面 `__udp_enqueue_schedule_skb()` 立刻要读它。只有在**有 BPF filter** 时才提前算校验和,因为 filter 可能要读载荷(`bpf_skb_load_bytes()`)。`sk_filter_trim_cap()` 的第三个参数是"至少保证可线性访问的字节数",这里是 `sizeof(struct udphdr)`,与 06 篇里 TCP 的用法一致。最后 `udp_csum_pull_header()` 把 UDP 头"减"出校验和,`ipv4_pktinfo_prepare()` 为 `IP_PKTINFO` cmsg 准备 `skb->dev`。

### 4.4 `net/ipv4/udp.c:677(__udp4_lib_lookup)`

```c
	hash2 = ipv4_portaddr_hash(net, daddr, hnum);
	hslot2 = udp_hashslot2(udptable, hash2);

	if (udp_has_hash4(hslot2)) {
		result = udp4_lib_lookup4(net, saddr, sport, daddr, hnum,
					  dif, sdif, udptable);
		if (result) /* udp4_lib_lookup4 return sk or NULL */
			return result;
	}
	result = udp4_lib_lookup2(net, saddr, sport, daddr, hnum, dif, sdif, hslot2, skb);
```

**为什么这样写**:`udp_has_hash4()` 读的是 `hslot2` 的 `hash4_cnt`,即"这个 (daddr,dport) 桶下有多少已连接 socket"。它是一个廉价的整数比较,避免对纯 wildcard 监听的服务器(最常见的 DNS 服务器场景)做无谓的四元组查找。`udp4_lib_lookup4()`(`net/ipv4/udp.c:535`)用 `hlist_nulls` 链表 + `get_nulls_value(node) != slot` 检测"遍历过程中是否发生了 rehash",需要重试。

```c
	if (!IS_ERR_OR_NULL(result) && result->sk_state == TCP_ESTABLISHED)
		goto done;

	/* Lookup redirect from BPF */
	if (static_branch_unlikely(&bpf_sk_lookup_enabled)) {
		sk = inet_lookup_run_sk_lookup(net, IPPROTO_UDP, skb, sizeof(struct udphdr),
					       saddr, sport, daddr, hnum, dif, udp_ehashfn);
		if (sk) { result = sk; goto done; }
	}
	if (result)
		goto done;

	hash2 = ipv4_portaddr_hash(net, htonl(INADDR_ANY), hnum);
	hslot2 = udp_hashslot2(udptable, hash2);
	result = udp4_lib_lookup2(net, saddr, sport, htonl(INADDR_ANY), hnum, dif, sdif, hslot2, skb);
```

**为什么这样写**:`result->sk_state == TCP_ESTABLISHED` 表示找到了一个精确的已连接 socket,不必再找 wildcard。BPF 重定向只在"没找到已连接 socket"时才有机会——`bpf_sk_lookup()` 的语义是"如果正常查找会失败,允许 BPF 指定一个",而不是覆盖正常查找结果。注意传给第二次 `udp4_lib_lookup2()` 的 `daddr` 是 `INADDR_ANY`,因为这次要匹配的是 `sk_rcv_saddr == 0` 的 wildcard socket。

### 4.5 `net/ipv4/udp.c:931(udp_err)`

```c
	if (!inet_test_bit(RECVERR, sk)) {
		if (!harderr || sk->sk_state != TCP_ESTABLISHED)
			goto out;
	} else
		ip_icmp_error(sk, skb, err, uh->dest, info, (u8 *)(uh+1));

	sk->sk_err = err;
	sk_error_report(sk);
```

**为什么这样写**:这是 RFC 1122 4.1.3.3 的实现。两层判断:没设 `IP_RECVERR` 时,只有 `harderr && connected` 才报错——因为未连接的 UDP socket 收到"端口不可达"无法判断是哪个数据报引起的(UDP 没有序列号),报错只会误导应用。设了 `IP_RECVERR` 时,额外把完整的 ICMP 错误报文通过 `ip_icmp_error()` 排进 `sk_error_queue`,供 `recvmsg(MSG_ERRQUEUE)` 读取,然后无论 `harderr` 与否都设 `sk_err` 并唤醒。

### 4.6 `net/ipv4/raw.c:169(raw_v4_input)`

```c
	hlist = &raw_v4_hashinfo.ht[hash];
	rcu_read_lock();
	sk_for_each_rcu(sk, hlist) {
		if (!raw_v4_match(net, sk, iph->protocol,
				  iph->saddr, iph->daddr, dif, sdif))
			continue;

		delivered = 1;
		if ((iph->protocol != IPPROTO_ICMP || !icmp_filter(sk, skb)) &&
		    ip_mc_sf_allow(sk, iph->daddr, iph->saddr,
				   skb->dev->ifindex, sdif)) {
			struct sk_buff *clone;

			if (atomic_read(&sk->sk_rmem_alloc) >=
			    READ_ONCE(sk->sk_rcvbuf)) {
				sk_drops_inc(sk);
				continue;
			}

			clone = skb_clone(skb, GFP_ATOMIC);
			/* Not releasing hash table! */
			if (clone)
				raw_rcv(sk, clone);
		}
	}
	rcu_read_unlock();
	return delivered;
```

**为什么这样写**:RAW 是"一对多分发"——同一个 IP 包可能要交给多个 RAW socket(比如一个抓 ICMP、一个抓所有协议)。所以除了 `delivered` 标志,每个匹配者都拿 `skb_clone()`。注意**先检查 `sk_rmem_alloc >= sk_rcvbuf` 再克隆**——克隆要分配内存,队列已满时白克隆一次是浪费。`raw_v4_match()` 只比较协议号 + 可选的对端/本地地址 + 设备,比 UDP 的 `compute_score()` 简单得多,因为 RAW socket 之间不做"最具体者胜"的选择,全部都要收。

### 4.7 `net/ipv4/raw.c:334(raw_send_hdrinc)`

```c
	iphlen = iph->ihl * 4;
	err = -EINVAL;
	if (iphlen > length || iphlen < sizeof(*iph))
		goto error_free;

	if (iphlen >= sizeof(*iph)) {
		if (!iph->saddr) iph->saddr = fl4->saddr;
		iph->check   = 0;
		iph->tot_len = htons(length);
		if (!iph->id) ip_select_ident(net, skb, NULL);
		iph->check = ip_fast_csum((unsigned char *)iph, iph->ihl);
		skb->transport_header += iphlen;
		if (iph->protocol == IPPROTO_ICMP &&
		    length >= iphlen + sizeof(struct icmphdr))
			icmp_out_count(net, ((struct icmphdr *)
				skb_transport_header(skb))->type);
	}
```

**为什么这样写**:`IP_HDRINCL` 让用户完全控制 IP 头,但内核必须守住几条底线。`iphlen = iph->ihl * 4` 若大于 `length`,说明用户声称的头长度超过实际数据——这会让后续 `skb->transport_header += iphlen` 越界。`iph->tot_len` 必须重算(用户可能填错),`iph->check` 必须在改完 `saddr`/`tot_len`/`id` 之后重算。`icmp_out_count()` 维护 `/proc/net/snmp` 的 `Icmp:OutEchoes` 等计数——内核自己发 ICMP 时会计数,用户通过 RAW socket 发也应该计。注意这里直接调 `ip_fast_csum()` 而不是 `ip_send_check()`,因为后者会顺带置 `ip_summed = CHECKSUM_NONE`(这里本来就是)。

### 4.8 `net/ipv4/ping.c:957(ping_rcv)`

```c
	/* Push ICMP header back */
	skb_push(skb, skb->data - (u8 *)icmph);

	sk = ping_lookup(net, skb, ntohs(icmph->un.echo.id));
	if (sk)
		return __ping_queue_rcv_skb(sk, skb);

	kfree_skb_reason(skb, SKB_DROP_REASON_NO_SOCKET);
	return SKB_DROP_REASON_NO_SOCKET;
```

**为什么这样写**:`icmp_rcv()` 在分派前已经 `pskb_pull()` 掉了 ICMP 头(为了用 `icmp_hdr()` 读 type/code)。到了 `ping_rcv()` 需要把头推回去,因为 `ping_recvmsg()` 要把整个 ICMP 报文(含头)交给用户。`skb_push()` 的第二个参数是 `skb->data - (u8 *)icmph`,即"从当前 data 指针回到 ICMP 头起点的距离"——这个写法比硬编码 `sizeof(struct icmphdr)` 稳妥,因为 `icmp_rcv()` 可能因为扩展头而 pull 了更多。返回 `enum skb_drop_reason` 是为了让调用方 `icmp_rcv()` 能把它计入对应的 drop reason 统计。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 影响点 |
| ---- | ------ |
| `CONFIG_INET` | 整个 IPv4/UDP/RAW/PING 的编译开关;`net/ipv4/Makefile` 中 `udp-y`、`raw-y`、`ping-y` 都挂在它下面 |
| `CONFIG_IPV6` | 控制 `net/ipv6/{udp,raw,ping}.c`;`include/net/udp.h` 里大量 `#if IS_ENABLED(CONFIG_IPV6)` 分支(如 `struct udp_skb_cb` 的 `h6` 成员、`udp6_lib_lookup*` 声明) |
| `CONFIG_BASE_SMALL` | 为真时**关闭 `hash4`**(四元组表),`udp4_lib_lookup4()` 变成返回 `NULL` 的桩(`net/ipv4/udp.c:517`),`udp_table_hash4_init()` 变空函数;同时 `UDP_HTABLE_SIZE_MIN` 从 256 降到 128 |
| `CONFIG_NET_L3_MASTER_DEV` | 控制 `net.ipv4.udp_l3mdev_accept` 与 `net.ipv4.raw_l3mdev_accept` 是否存在,以及 `udp_sk_bound_dev_eq()`/`raw_sk_bound_dev_eq()` 是否检查它们 |
| `CONFIG_NET_UDP_TUNNEL` | 控制 `udp_tunnel_sk()` 与 `net->ipv4.udp_tunnel_gro[]`;为假时 `udp_tunnel_sk()` 恒返回 `NULL` |
| `CONFIG_XFRM` | 控制 `set_xfrm_gro_udp_encap_rcv()`(`net/ipv4/udp.c:2905`)与 `UDP_ENCAP_ESPINUDP` 的处理 |
| `CONFIG_PROC_FS` / `CONFIG_INET_UDP_DIAG` / `CONFIG_INET_RAW_DIAG` | 前者控制 `/proc/net/{udp,udp6,raw,raw6,icmp,icmp6}`;后两者是 `net/ipv4/udp_diag.c`、`net/ipv4/raw_diag.c`,供 `ss -u`/`ss -w` 使用 |

### 5.2 sysctl 与启动参数

| sysctl | 默认值 | 作用点 |
| ------ | ------ | ------ |
| `net.ipv4.udp_early_demux` | 1 | `ip_rcv_finish_core()`(`net/ipv4/ip_input.c:396`)与 `ip6_rcv_finish_core()`(`net/ipv6/ip6_input.c:99`)中是否调用 `udp_v4_early_demux()`/`udp_v6_early_demux()`。**`net_protocol` 里已无 `early_demux` 字段**,这个开关直接控制 `ip_rcv_finish_core()` 里的 switch |
| `net.ipv4.udp_l3mdev_accept` | 0 | `udp_sk_bound_dev_eq()`(`include/net/udp.h:385`):为 1 时允许 UDP socket 接收来自 L3 master 设备(如 VRF)的包 |
| `net.ipv4.raw_l3mdev_accept` | 1 | `raw_sk_bound_dev_eq()`(`include/net/raw.h:89`),RAW 的对应开关。**默认值与 UDP 相反**(RAW 默认接受) |
| `net.ipv4.udp_mem` | 由 `nr_free_buffer_pages()/8` 推导 | UDP 全局内存压力线(3 个值:low/pressure/high),`udp_prot.sysctl_mem` |
| `net.ipv4.udp_rmem_min` / `udp_wmem_min` | `PAGE_SIZE` | 单个 UDP socket 的最小收/发缓冲,`udp_prot.sysctl_rmem_offset`/`sysctl_wmem_offset` 指向 |
| `net.ipv4.udp_child_hash_entries` | 0 | 新建 netns 时 UDP 哈希表的槽位数;为 0 时子 netns 共享全局 `udp_table`(`udp_set_table()`,`net/ipv4/udp.c:3806`) |
| `net.ipv4.ping_group_range` | `1 0`(空) | PING socket 的授权区间,见 §3.11 |
| `net.ipv4.ip_local_port_range` | `32768 60999` | `udp_lib_get_port()` 自动选端口的范围(`inet_sk_get_local_port_range()`) |
| `net.ipv4.ip_local_reserved_ports` | 空 | 自动选端口时跳过的端口集合(`inet_is_local_reserved_port()`,`net/ipv4/udp.c:274`) |
| `net.core.rmem_max` / `wmem_max` | 212992 | `SO_RCVBUF`/`SO_SNDBUF` 的上限;`udp_rmem_min`/`udp_wmem_min` 是下限 |

启动参数只有一个:`uhash_entries=`,由 `set_uhash_entries()`(`net/ipv4/udp.c:3688`)解析,设置全局 `udp_table` 的槽位数,小于 `UDP_HTABLE_SIZE_MIN` 时被抬到最小值。

### 5.3 套接字选项

| 选项(层) | 值 | 作用 |
| --------- | -- | ---- |
| `UDP_CORK`(SOL_UDP) | int | 置位 `UDP_FLAGS_CORK`;清零时立刻 `udp_push_pending_frames()`(`udp_lib_setsockopt()`,`net/ipv4/udp.c:2935`) |
| `UDP_ENCAP`(SOL_UDP) | `UDP_ENCAP_ESPINUDP` / `UDP_ENCAP_L2TPINUDP` / 0 | 设置 `up->encap_type` 并 `udp_tunnel_encap_enable(sk)`;`ESPINUDP` 时额外装 `xfrm{4,6}_udp_encap_rcv` |
| `UDP_NO_CHECK6_TX` / `UDP_NO_CHECK6_RX`(SOL_UDP) | int(布尔) | `UDP_FLAGS_NO_CHECK6_TX` / `RX`,IPv6 发送/接受零校验和(RFC 6936) |
| `UDP_SEGMENT`(SOL_UDP) | u16 | `up->gso_size`,发送时按此大小做 UDP L4 GSO;也可用 `cmsg(SOL_UDP, UDP_SEGMENT)` 每次指定 |
| `UDP_GRO`(SOL_UDP) | int(布尔) | 置 `UDP_FLAGS_GRO_ENABLED` + `UDP_FLAGS_ACCEPT_L4`,并 `udp_tunnel_encap_enable(sk)` |
| `IP_HDRINCL`(SOL_IP) | int(布尔) | RAW socket 自己填 IP 头,见 §3.10 |
| `ICMP_FILTER`(SOL_RAW) | `struct icmp_filter` | RAW ICMP socket 的类型位图,见 §3.10 |
| `IP_RECVERR`(SOL_IP) | int(布尔) | 让 ICMP 差错排进 `sk_error_queue`,影响 `udp_err()`/`raw_err()`/`ping_err()` 的行为 |
| `SO_NO_CHECK`(SOL_SOCKET) | int(布尔) | `sk->sk_no_check_tx`,发送时 `uh->check = 0` |

`/proc` 节点见 §3.14。`/proc/net/snmp` 的 `Udp:` 行(`InDatagrams`/`NoPorts`/`InErrors`/`OutDatagrams`/`RcvbufErrors`/`SndbufErrors`/`InCsumErrors`)对应 `UDP_MIB_*`。

## 6. 与其他模块的交互

```text
用户态 sendto/recvfrom/poll/setsockopt
        │
        ▼
[04-net-socket.md] socket 层：inet_dgram_ops / inet_sockraw_ops
        │  sk->sk_prot->sendmsg / recvmsg / poll
        ▼
本篇：udp_prot / raw_prot / ping_prot（net/ipv4/{udp,raw,ping}.c）
        │
        ├──► [06-net-ip.md] ip_append_data / ip_make_skb / ip_push_pending_frames（cork 机制）
        │                       ip_cmsg_send / ip_cmsg_recv（ip_sockglue.c）
        │                       ip_send_skb → ip_local_out
        ├──► [07-net-route.md] ip_route_output_flow / sk_dst_check / sk_rx_dst
        ├──► [03-net-tx-rx.md] GSO 分段与 GRO 聚合的设备层流程
        │                       __skb_gso_segment / skb_gro_receive
        ├──► [13-net-netfilter.md] NF_INET_LOCAL_OUT 钩子（raw_send_hdrinc 里直接 NF_HOOK）
        │                       conntrack：udp_queue_rcv_one_skb 里的 nf_reset_ct
        ├──► [08-net-neighbour.md] dst_output → neigh_output
        └──► [09-net-tcp.md] 对照：TCP 有 inet_hashinfo + ehash，UDP 只有 udp_table
```

- **上游**:socket 层(`[04-net-socket.md](./04-net-socket.md)`)通过 `inetsw_array[]` 找到 `udp_prot`/`raw_prot`/`ping_prot`,把 `sendmsg`/`recvmsg`/`poll`/`setsockopt` 分派下来。`inet_create()`(`net/ipv4/af_inet.c:259`)负责 `CAP_NET_RAW` 检查(仅 `SOCK_RAW`)与 `sk_reuse` 的初值。
- **下游**:所有发送路径最终汇入 `[06-net-ip.md](./06-net-ip.md)` 的 `ip_local_out()`。cork 机制(`ip_append_data()`/`ip_make_skb()`/`ip_push_pending_frames()`)是 06 篇 §3.5 的内容,本篇只讲 UDP/RAW/PING 如何**使用**它。路由与 `sk_rx_dst` 缓存见 `[07-net-route.md](./07-net-route.md)`。
- **netfilter**:`raw_send_hdrinc()` 是唯一一个在传输层直接调 `NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_OUT, ...)` 的地方(`net/ipv4/raw.c:420`),因为它绕过了 `ip_send_skb()`。`udp_queue_rcv_one_skb()` 与 `raw_rcv()` 中的 `nf_reset_ct()` 是为了让 conntrack 不持有 skb 的引用。详见 `[13-net-netfilter.md](./13-net-netfilter.md)`。
- **offload**:`udp4_ufo_fragment()`/`udp4_gro_receive()` 被 `[03-net-tx-rx.md](./03-net-tx-rx.md)` 讲的 `inet_gso_segment()`/`dev_gro_receive()` 框架调用。
- **BPF**:`udp_bpf_update_proto()`(`net/ipv4/udp_bpf.c:163`)在 sockmap 挂载时替换 `sk_prot` 的 `recvmsg`/`ioctl`,`udp_bpf_recvmsg()`(`net/ipv4/udp_bpf.c:63`)改从 `psock->ingress_msg` 取包。`__udp4_lib_lookup()` 里的 `inet_lookup_run_sk_lookup()` 是 `bpf_sk_lookup()` 的入口。详见 `[14-net-xdp.md](./14-net-xdp.md)`。
- **诊断**:`net/ipv4/udp_diag.c`(`CONFIG_INET_UDP_DIAG`)与 `net/ipv4/raw_diag.c`(`CONFIG_INET_RAW_DIAG`)为 `ss -u`/`ss -w` 提供 `NETLINK_SOCK_DIAG` 支持,通过 `udp_prot.diag_destroy = udp_abort` 支持销毁。
- **隧道接口(brief)**:`net/ipv4/udp_tunnel_core.c` 的 `setup_udp_tunnel_sock()`(`:71`)把 `udp_tunnel_sock_cfg` 里的 `encap_type`/`encap_rcv`/`encap_err_rcv`/`encap_err_lookup`/`encap_destroy`/`gro_receive`/`gro_complete` 一次性装进 `udp_sock`;`udp_tunnel_xmit_skb()`(`:168`)是发送侧的对应物——`__skb_push()` 出 UDP 头、`udp_set_csum()`、`iptunnel_xmit()`。`udp_tunnel_encap_enable()`(`include/net/udp_tunnel.h:225`)则置 `UDP_FLAGS_ENCAP_ENABLED` 并 `static_branch_inc(&udp_encap_needed_key)`。

**本篇有意未展开**:`udp_tunnel_*` 系列(`net/ipv4/udp_tunnel_core.c`、`net/ipv4/udp_tunnel_nic.c`)、`udp_bpf.c` 的 sockmap 细节、`udp_diag.c`/`raw_diag.c`、GRO/GSO 的设备层流程(03 篇)、`ip_append_data` 内部(06 篇)、netfilter 钩子(13 篇)。

### 6.1 v7.3.9 中已删除/改名的机制(对照清单)

写作时逐条 `rg` 核实的结果,供读者对照旧版内核或教科书:

| 旧名 | v7.3.9 状态 | 实际替代 |
| ---- | ----------- | -------- |
| `udp_sock.corkflag` | 不存在 | `udp_flags` 位图的 `UDP_FLAGS_CORK`,用 `udp_test_bit(CORK, sk)` |
| `udp_sock.no_check6_tx` / `no_check6_rx` | 不存在 | `UDP_FLAGS_NO_CHECK6_TX` / `UDP_FLAGS_NO_CHECK6_RX` |
| `accept_udp_l4` | 不存在 | `UDP_FLAGS_ACCEPT_L4`(`udp_test_bit(ACCEPT_L4, sk)`) |
| `accept_fraglist` | 不存在 | `UDP_FLAGS_ACCEPT_FRAGLIST` |
| `accept_remote_icmp` | **不存在,也无替代** | 接收 ICMP 差错只由 `IP_RECVERR` 控制 |
| `encap_err` | 不存在 | 拆成 `encap_err_rcv` + `encap_err_lookup` |
| `net_protocol.early_demux` | **结构体字段已删除** | 直接写在 `ip_rcv_finish_core()`/`ip6_rcv_finish_core()` 里;`udp_v4_early_demux()`/`udp_v6_early_demux()` 仍在,但不再是回调 |
| `udp_v4_early_demux_handler` | 不存在 | 同上 |
| `__udp4_lib_lookup3` | 不存在 | `__udp4_lib_lookup()` |
| `udp_lib_lookup2` | 不存在 | `udp4_lib_lookup2()`(`net/ipv4/udp.c:459`) |
| `udp_hash` / `udp_hash2`(全局变量) | 不存在 | `net->ipv4.udp_table`(每 netns),表内成员叫 `hash`/`hash2`/`hash4` |
| `udp_encap_recv()` | 不存在 | 内联进 `udp_queue_rcv_one_skb()`(`net/ipv4/udp.c:2393`) |
| `udp_close()` | 不存在 | `udp_prot.close = udp_lib_close`(`include/net/udp.h:320`)→ `sk_common_release()` |
| `udp_stream_protosw` / `udp_dgram_protosw` | 不存在 | `inetsw_array[]` 静态数组(`net/ipv4/af_inet.c:1161`) |
| `udp_init()` 注册协议 | 不注册 | 协议注册在 `net/ipv4/af_inet.c:1927`(`net_hotdata.udp_protocol`);`udp_init()` 只初始化哈希表与 sysctl |
| `udp_congestion_ctrl` | 不存在 | UDP 无拥塞控制 |
| `udp_read_sock` | 不存在 | `udp_read_skb()`(`net/ipv4/udp.c:2015`) |
| `udp_v4_send_skb` / `udpv6_send_skb` | 不存在 | `udp_send_skb()`(`net/ipv4/udp.c:1113`)/ `udp_v6_send_skb()`(`net/ipv6/udp.c:1373`) |
| `udp_sk_rx_dst_nocache` | 不存在 | 只有 `udp_sk_rx_dst_set()` |
| `udp_v4_check_*` | 不存在 | 校验和由 `udp4_csum_init()` + `udp_lib_checksum_complete()` 完成 |
| `udp_manip_skb` | 不存在 | 无此函数 |
| 硬件 UFO(`NETIF_F_UFO`) | **已删除** | `udp4_ufo_fragment()` 只作为 `net_offload.callbacks.gso_segment` 的软件回退 |
| `raw_v6_input` | 不存在 | `ipv6_raw_deliver()`(`net/ipv6/raw.c:142`)+ `raw6_local_deliver()`(`:212`) |
| `raw4_seq_show` | 不存在 | `raw_seq_show()`(`net/ipv4/raw.c:1068`) |
| `ping_get_sport` | 不存在 | `ping_get_port()`(`net/ipv4/ping.c:74`) |
| `ping_lib_setsockopt` / `ping_lib_getsockopt` | 不存在 | `ping_prot.setsockopt = ip_setsockopt`(`net/ipv4/ping.c:987`) |
| `ping_poll` | 不存在 | `inet_sockraw_ops.poll = datagram_poll`(`net/ipv4/af_inet.c:1136`) |
| `/proc/net/ping` | 不存在 | `/proc/net/icmp`(`net/ipv4/ping.c:1132`) |
| UDP-Lite 源文件(`net/ipv4/`、`net/ipv6/` 下) | **已删除** | v7.3.9 中**没有 UDP-Lite 协议实现**;`IPPROTO_UDPLITE` 只剩常量与 netfilter/sched 的分类用途。`Documentation/networking/udplite.rst` 仍在,但描述的是历史接口。`UDPLITE_SEND_CSCOV`(10)/`UDPLITE_RECV_CSCOV`(11) 在 `include/uapi/linux/udp.h` 中标注为 "Deprecated, reserved" |
| `UDP_MIB_*` | 存在 | `INDATAGRAMS`/`NOPORTS`/`INERRORS`/`OUTDATAGRAMS`/`RCVBUFERRORS`/`SNDBUFERRORS`/`CSUMERRORS`/`IGNOREDMULTI`/`MEMERRORS`(`include/uapi/linux/snmp.h:157`) |

## 7. 参考资料

- `Documentation/networking/ip-sysctl.rst` —— `net.ipv4.*` 各 sysctl 的官方说明(含 `udp_early_demux`、`ping_group_range`、`udp_mem`)
- `Documentation/networking/segmentation-offloads.rst`、`Documentation/networking/checksum-offloads.rst` —— GSO/GRO 总体设计与校验和卸载(TX/LCO/RCO)
- `Documentation/networking/udplite.rst` —— UDP-Lite 的历史接口说明(注意:v7.3.9 中协议实现已删除)
- 相关文档:
  - `[00-net-overview.md](./00-net-overview.md)` —— 协议栈整体架构与分层
  - `[03-net-tx-rx.md](./03-net-tx-rx.md)` —— GSO/GRO 设备层流程、`__skb_gso_segment()`、NAPI 收包
  - `[04-net-socket.md](./04-net-socket.md)` —— socket 层、`inet_create()`、`proto_ops`
  - `[05-net-netlink.md](./05-net-netlink.md)` —— `NETLINK_SOCK_DIAG`(udp_diag)
  - `[06-net-ip.md](./06-net-ip.md)` —— `ip_append_data()`/`ip_make_skb()` cork 机制、`ip_local_out()`、ICMP 差错
  - `[07-net-route.md](./07-net-route.md)` —— `ip_route_output_flow()`、`sk_dst_cache`、`sk_rx_dst`
  - `[08-net-neighbour.md](./08-net-neighbour.md)` —— `dst_output()` → `neigh_output()`
  - `[09-net-tcp.md](./09-net-tcp.md)` —— TCP 的 `inet_hashinfo`/`ehash`(与 `udp_table` 对照)
  - `[13-net-netfilter.md](./13-net-netfilter.md)` —— `NF_INET_LOCAL_OUT`、conntrack 与 `nf_reset_ct()`
  - `[14-net-xdp.md](./14-net-xdp.md)` —— BPF `sk_lookup`、sockmap(`udp_bpf.c`)
  - `[../interrupt/08-softirq.md](../interrupt/08-softirq.md)` —— 软中断上下文(UDP 收包路径运行于此)
  - `[../sync/20-rcu.md](../sync/20-rcu.md)` —— RCU 与 `SOCK_RCU_FREE`、`sk_del_node_init_rcu()`
  - `[../sync/49-wait-queue.md](../sync/49-wait-queue.md)` —— `sk_error_report()` 唤醒机制
