# 06 IP 层:输入、输出、转发与分片

> **对应源码**:`net/ipv4/ip_input.c`、`net/ipv4/ip_output.c`、`net/ipv4/ip_forward.c`、`net/ipv4/ip_fragment.c`、`net/ipv4/ip_options.c`、`net/ipv4/protocol.c`、`net/ipv4/icmp.c`、`net/ipv4/devinet.c`、`net/ipv4/ip_sockglue.c`、`net/ipv4/datagram.c`、`net/ipv4/sysctl_net_ipv4.c`、`net/ipv6/ip6_input.c`、`net/ipv6/ip6_output.c`、`net/ipv6/exthdrs.c`、`net/ipv6/reassembly.c`
> **内核版本**:v7.3.9

## 1. 概述

IP 层(Internet Protocol)是协议栈的"邮局":它不关心载荷是什么,只负责把一个带 `struct iphdr` 头的数据报从入口(网卡、隧道、回环)送到出口(本机的某个传输层协议,或者另一个网卡)。围绕这一目标,本篇讲清五件事:

1. **输入**:从 `ip_rcv()` 进入,校验头部、查路由(`ip_route_input_noref()`)、交给 `dst->input`——要么本地交付(`ip_local_deliver()` → 重组 → `ip_protocol_deliver_rcu()` 按 `inet_protos[]` 分派),要么转发;
2. **转发**:`ip_forward()` 做 TTL 递减、MTU 检查、重定向,然后复用输出路径;
3. **输出**:三条入口——TCP 用 `__ip_queue_xmit()` 带着路由缓存直接构头;UDP/RAW/ping/ICMP 用 cork 机制 `ip_append_data()` 把多次 `sendmsg()` 攒成一个大数据报再由 `__ip_make_skb()` 构头;内核回包用 `ip_send_unicast_reply()`。三者最终都汇入 `ip_local_out()` → `ip_output()` → `ip_finish_output()` → `neigh_output()`;
4. **分片与重组**:超过 MTU 时 `ip_fragment()`/`ip_do_fragment()` 切分;收到分片时 `ip_defrag()` 用 rhashtable + 红黑树重组;
5. **配套机制**:IP 选项(`ip_options.c`)、ICMP 差错与回应(`icmp.c`)、地址管理(`devinet.c`:每设备 `in_device`/`in_ifaddr` 与 `net.ipv4.conf.*`)、套接字选项与 cmsg(`ip_sockglue.c`)。

最后用约 15% 篇幅对照 IPv6(`ip6_input.c`/`ip6_output.c`/`exthdrs.c`/`reassembly.c`):主干相同,差别集中在扩展头、分片头的位置、以及转发开关的检查位置。

```mermaid
flowchart TD
    subgraph RX["接收(软中断上下文,见 03-net-tx-rx.md)"]
        A["ip_rcv / ip_list_rcv<br/>net/ipv4/ip_input.c"] --> B["ip_rcv_core<br/>版本/长度/校验和"]
        B --> C["NF_INET_PRE_ROUTING<br/>(13-net-netfilter.md)"]
        C --> D["ip_rcv_finish<br/>ip_route_input_noref (07-net-route.md)"]
        D --> E{"skb_dst(skb)->input"}
        E --> F["ip_local_deliver<br/>ip_defrag → NF_INET_LOCAL_IN<br/>ip_protocol_deliver_rcu → inet_protos[]"]
        E --> G["ip_forward<br/>net/ipv4/ip_forward.c"]
    end
    subgraph TX["发送"]
        T1["__ip_queue_xmit (TCP)"] --> L["ip_local_out → NF_INET_LOCAL_OUT"]
        T2["ip_append_data → ip_push_pending_frames<br/>(UDP / RAW / ping / ICMP)"] --> L
        T3["ip_send_unicast_reply<br/>(RST / ACK)"] --> T2
        L --> O["ip_output → NF_INET_POST_ROUTING"]
        G --> O
        O --> FO["ip_finish_output<br/>GSO 分段 / ip_fragment"]
        FO --> F2["ip_finish_output2<br/>ip_neigh_for_gw → neigh_output (08-net-neighbour.md)"]
    end
```

一个先记住的事实:**IPv4 的路由查找结果决定"本地交付还是转发"**。`rt_dst_alloc()` 给本地路由装上 `dst.input = ip_local_deliver`(`net/ipv4/route.c:1714`),给可转发路由装上 `dst.input = ip_forward`(`net/ipv4/route.c:1939`);`ip_forward()` 本身**不再**检查 `net.ipv4.ip_forward`——那是 `ip_route_input_slow()` 在 FIB 命中非本地地址后用 `IN_DEV_FORWARD()` 判定的(`net/ipv4/route.c:2426`)。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct iphdr` | IPv4 头:`version/ihl`、`tos`、`tot_len`、`id`、`frag_off`(DF/MF/offset)、`ttl`、`protocol`、`check`、`saddr`、`daddr`;`ihl` 以 4 字节为单位,选项紧跟其后 | `include/linux/ip.h` |
| `struct inet_skb_parm`(即 `IPCB(skb)`) | 每个 skb 的 IP 层控制块:`iif`、编译后的 `opt`、`flags`(`IPSKB_*`)、`frag_max_size` | `include/net/ip.h:47` |
| `struct net_protocol` / `inet_protos[256]` | 传输层协议注册表:`handler`、`err_handler`、`no_policy`、`icmp_strict_tag_validation`、`secret` | `include/net/protocol.h:37`、`net/ipv4/protocol.c:27` |
| `struct inet6_protocol` / `inet6_protos[]` | IPv6 版本,多一个 `flags`(`INET6_PROTO_NOPOLICY`/`INET6_PROTO_FINAL`),扩展头也注册在这里 | `include/net/protocol.h:53`、`net/ipv6/protocol.c:25` |
| `struct inet_cork` | cork(软木塞)状态:`flags`、`addr`、`opt`、`fragsize`、`length`、`dst`、`tx_flags`、`ttl`、`tos`、`priority`、`gso_size`、`ts_opt_id`、`transmit_time`、`mark` | `include/net/inet_sock.h:169` |
| `struct ip_options` / `struct ip_options_rcu` | 编译后的选项:`faddr`、`nexthop`、`optlen`、`srr`/`rr`/`ts`/`router_alert`/`cipso` 各选项在头内的偏移、`is_strictroute` 等 6 个 need 标志;`__data[]` 存原始字节 | `include/net/inet_sock.h:42`、`include/net/inet_sock.h:61` |
| `struct inet_frag_queue` + `struct ipq` | 重组队列:`key`、`timer`、`lock`、红黑树 `rb_fragments`、`len`/`meat`、`flags`;`ipq` 额外有 `ecn`、`max_df_size`、`iif`、`peer` | `include/net/inet_frag.h:86`、`net/ipv4/ip_fragment.c:61` |
| `struct fqdir` / `struct inet_frags` | 每 netns 的重组目录:`high_thresh`/`low_thresh`/`timeout`/`max_dist` + rhashtable;`inet_frags` 是协议回调表(`constructor`/`frag_expire`) | `include/net/inet_frag.h:13`、`include/net/inet_frag.h:109` |
| `struct in_device` / `struct in_ifaddr` | 设备的 IPv4 状态(`cnf`、`ifa_list`、`arp_parms`、`mc_list`)/ 一个地址(`ifa_local`、`ifa_address`、`ifa_mask`、`ifa_scope`、`ifa_flags`、`ifa_label`、生命周期) | `include/linux/inetdevice.h:25`、`include/linux/inetdevice.h:143` |
| `struct ipv4_devconf` | 每 `in_device` 的 `data[IPV4_DEVCONF_MAX]` 配置数组,`net.ipv4.conf.<dev>.*` 直接指向它 | `include/linux/inetdevice.h` |
| `struct icmp_bxm` | 待发送 ICMP 报文的参数:原 `skb`、`offset`、`data_len`、`icmphdr`、`times[3]`、`replyopts` | `net/ipv4/icmp.c:106` |

### 2.1 `IPCB(skb)`:每个数据报的 IP 层私有信息

`include/net/ip.h:47`

```c
struct inet_skb_parm {
	int			iif;                /* 入接口 ifindex,dst 释放后仍可用 */
	struct ip_options	opt;		/* Compiled IP options		*/
	u16			flags;

#define IPSKB_FORWARDED		BIT(0)   /* 已经过 ip_forward() */
#define IPSKB_XFRM_TUNNEL_SIZE	BIT(1)
#define IPSKB_XFRM_TRANSFORMED	BIT(2)
#define IPSKB_FRAG_COMPLETE	BIT(3)   /* 完整数据报(重组完成/将作为整体分片) */
#define IPSKB_REROUTED		BIT(4)   /* SNAT 后需要重新路由,跳过 POST_ROUTING */
#define IPSKB_DOREDIRECT	BIT(5)   /* 路由器:可向源发 ICMP REDIRECT */
#define IPSKB_FRAG_PMTU		BIT(6)   /* DF 分片重组出的包:按收到的分片大小再分 */
#define IPSKB_L3SLAVE		BIT(7)
#define IPSKB_NOPOLICY		BIT(8)   /* 跳过 xfrm 策略检查 */
#define IPSKB_MULTIPATH		BIT(9)   /* 路由是多路径的,不能给同批 skb 当 hint */
#define IPSKB_MCROUTE		BIT(10)

	u16			frag_max_size;  /* 重组时见过的最大分片 */
};
```

**为什么放在 `skb->cb`**:控制块随 skb 走,不占额外内存,且在 `ip_rcv_core()` 里被整体清零。注意 `sock_skb_cb_check_size(sizeof(struct inet_skb_parm))` 在 `inet_init()` 中断言它不超过 `sizeof(struct skb->cb)`。后面会看到这些标志在转发(`IPSKB_FORWARDED` 影响 MTU 选择)、分片(`IPSKB_FRAG_PMTU`/`frag_max_size`)、netfilter(`IPSKB_REROUTED`)中被反复读取。

### 2.2 协议表 `struct net_protocol`

`include/net/protocol.h:37`

```c
struct net_protocol {
	int			(*handler)(struct sk_buff *skb);
	/* This returns an error if we weren't able to handle the error. */
	int			(*err_handler)(struct sk_buff *skb, u32 info);
	unsigned int		no_policy:1,
				/* does the protocol do more stringent
				 * icmp tag validation than simple socket lookup? */
				icmp_strict_tag_validation:1;
	u32			secret;
};
```

- `handler`:收到本地交付的数据报时调用(TCP 的 `tcp_v4_rcv`、UDP 的 `udp_rcv`、ICMP 的 `icmp_rcv`、IGMP 的 `igmp_rcv`,以及隧道协议);
- `err_handler`:ICMP 差错报文携带的内层协议是本协议时调用(`tcp_v4_err`/`udp_err`/`icmp_err`),把 `ICMP_DEST_UNREACH` 等翻译成 socket 错误;
- `no_policy`:为 1 表示 IPsec 入策略检查对它没有意义(策略在传输层按 socket 做),`ip_protocol_deliver_rcu()` 据此跳过 `xfrm4_policy_check()`。TCP/UDP/ICMP 都置 1;
- `icmp_strict_tag_validation`:只有 TCP 置 1(`net/ipv4/af_inet.c:1935`),供 `ip_no_pmtu_disc=3` 时判断 ICMP FRAG_NEEDED 是否可信,见 §3.3。

v7.3.9 的注册/注销**没有锁**:`inet_add_protocol()`(`net/ipv4/protocol.c:32`)用 `cmpxchg()` 把空槽换成 `prot`,`inet_del_protocol()`(`net/ipv4/protocol.c:46`)用 `cmpxchg()` 摘除后 `synchronize_net()` 等待 RCU 宽限期。读侧在 `rcu_read_lock()` 下 `rcu_dereference(inet_protos[protocol])`。早期内核的 `early_demux` 回调字段已经不在结构里——early demux 现在直接写在 `ip_rcv_finish_core()` 里(§3.1)。

## 3. 核心流程

### 3.1 输入:`ip_rcv` → `ip_rcv_finish` → `dst_input`

```text
__netif_receive_skb_list_core → pt->list_func = ip_list_rcv (批量) ─┐
                                     或 pt->func = ip_rcv (单个)  ─┤
                                                                   ▼
ip_rcv_core: OTHERHOST 丢弃 → skb_share_check → 拉入 IP 头 → 版本/ihl →
             校验和(ip_fast_csum) → tot_len 截断 → 设置 transport_header →
             清零 IPCB,记录 iif → skb_orphan(非 prefetch)
      │
      ▼
NF_HOOK(NF_INET_PRE_ROUTING) ──► ip_rcv_finish: l3mdev_ip_rcv(VRF)
      │
      ▼
ip_rcv_finish_core:
   ├─ ip_can_use_hint? ──► ip_route_use_hint(复用同批前一个 skb 的 dst)
   ├─ early demux(TCP/UDP:提前查 socket,填 skb->sk)
   ├─ 无 dst ──► ip_route_input_noref(07)
   ├─ ihl > 5 ──► ip_rcv_options → ip_options_compile → 源路由 ip_options_rcv_srr
   └─ 组播/广播统计、DROP_UNICAST_IN_L2_MULTICAST
      │
      ▼
dst_input(skb) = INDIRECT_CALL_INET(dst->input, ip6_input, ip_local_deliver)
      ├─ ip_local_deliver: ip_is_fragment? → ip_defrag;NF_HOOK(LOCAL_IN)
      │       └─ ip_local_deliver_finish: __skb_pull(IP 头) → ip_protocol_deliver_rcu
      │              raw_local_deliver(11) → inet_protos[p]->handler;未知协议 → ICMP PROT_UNREACH
      └─ ip_forward (§3.4)
```

#### `ip_rcv_core()`:只做"能不能解析"的检查

`net/ipv4/ip_input.c:505(ip_rcv_core)`,逐段解释见 §4.1。要点:

- **顺序有讲究**:先 `pskb_may_pull(sizeof(struct iphdr))` 保证 20 字节在线性区,才能读 `ihl`/`version`;再按 `ihl*4` 二次 pull 保证选项在线性区;校验和 `ip_fast_csum()` 用 `ihl` 作长度参数——所以必须在确认 `ihl >= 5` 之后再算;
- **长度三检查**:`skb->len < tot_len` → `IPSTATS_MIB_INTRUNCATEDPKTS`;`tot_len < ihl*4` → 头部错误;然后 `pskb_trim_rcsum()` 把以太网填充字节裁掉。`iph_totlen()`(`include/linux/ip.h:39`)对 GSO 大包(`tot_len == 0`)改用 `skb->len`;
- **不做的事**:不看 TTL、不看选项内容、不查路由——这些都在 PRE_ROUTING 之后,让 netfilter 能先看到原始包。

#### `ip_rcv_finish_core()`:路由、early demux 与选项

`net/ipv4/ip_input.c:367(ip_rcv_finish_core)`:

1. **路由 hint**。GRO 批量接收时,同一个流(同 `daddr`/`tos`)的连续 skb 很可能命中同一条路由。`ip_can_use_hint()`(`net/ipv4/ip_input.c:321`)要求 hint 存在、本 skb 还没有 dst 且 `daddr`/`tos` 相同;`ip_route_use_hint()`(`net/ipv4/route.c:2236`)仍然做源地址合法性检查(martian source、rp_filter),然后 `skb_dst_copy()`。hint 的来源见 `ip_extract_route_hint()`(`net/ipv4/ip_input.c:633`):有自定义策略规则、目的地址是广播/零网、或者多路径路由(`IPSKB_MULTIPATH`)时不提供 hint。
2. **early demux**。`sysctl_ip_early_demux` 打开、无 dst、无 `sk`、**非分片**时,按协议调用 `tcp_v4_early_demux()`(`net/ipv4/ip_input.c:328`)或 `udp_v4_early_demux()`(`net/ipv4/udp.c:2806`):提前查 established socket 填 `skb->sk`、顺带把 `sk_rx_dst` 装到 skb 上。好处是 netfilter 和路由都能看到 `skb->sk`,省一次 socket 查找;代价是 `pskb_may_pull()` 可能重新分配 `skb->head`,所以之后必须 `iph = ip_hdr(skb)` 重新加载指针。
3. **路由查找**。没有 dst 就 `ip_route_input_noref()`(`net/ipv4/route.c:2593`);若已有 dst(early demux 带来的),只补 `IPSKB_NOPOLICY`。细节在 [07-net-route.md](./07-net-route.md)。
4. **选项**。`ihl > 5` 时 `ip_rcv_options()`(`net/ipv4/ip_input.c:275`)先 `skb_cow()`(因为 `ip_options_compile()` 会往头里写 RR/TS 项),然后 `ip_options_compile()`;若带源路由选项,`IN_DEV_SOURCE_ROUTE()`(即 `accept_source_route`)为 0 时按 `log_martians` 决定是否打印并丢弃,否则 `ip_options_rcv_srr()`(§3.8)。
5. **组播/广播**:更新 `IPSTATS_MIB_INMCAST`/`INBCAST`;L2 广播/组播帧里装着单播 IP 地址时,`drop_unicast_in_l2_multicast` 打开则丢弃(防 802.11 "hole-196" 攻击)。

#### 本地交付:`ip_local_deliver` 与协议分派

`net/ipv4/ip_input.c:256(ip_local_deliver)`:

```c
	if (ip_is_fragment(ip_hdr(skb))) {
		if (ip_defrag(net, skb, IP_DEFRAG_LOCAL_DELIVER))
			return 0;
	}
	return NF_HOOK(NFPROTO_IPV4, NF_INET_LOCAL_IN, net, NULL, skb, skb->dev, NULL,
		       ip_local_deliver_finish);
```

`ip_is_fragment()`(`include/net/ip.h:413`)只看 `MF` 或 offset 非 0。`ip_defrag()` 返回非 0 表示"包已被重组队列吃掉(排队、完成、或失败)",本函数直接返回;返回 0 表示不需要重组或已拼好,继续走 LOCAL_IN。**先重组再过 LOCAL_IN 钩子**,这样 netfilter 看到的总是完整数据报(conntrack 自己会在更早的钩子里以 `IP_DEFRAG_CONNTRACK_IN` 重组)。

`ip_local_deliver_finish()`(`net/ipv4/ip_input.c:235`)把 IP 头拉掉(`__skb_pull(skb, skb_network_header_len(skb))`,所以传输层 `skb->data` 就是传输头;`ip_hdr()` 靠 `network_header` 仍可用),然后 `ip_protocol_deliver_rcu()`(§4.2):先 `raw_local_deliver()`(`net/ipv4/raw.c:207`)给 RAW socket 发克隆,再查 `inet_protos[]` 调 `handler`。`handler` 返回负值表示"这不是给我的,是协议号 `-ret`,请重新分派"——隧道协议(IPIP/GRE/SIT 的 `tunnel4_rcv`/`gre_rcv`)解封装后就这样把内层交回 IP 层,`goto resubmit`。

#### 批量接收:`ip_list_rcv`

`net/ipv4/ip_input.c:693(ip_list_rcv)` 处理 GRO/GFP 批量(`__netif_receive_skb_list_core`,`net/core/dev.c:6399`,把同一 `packet_type` 的 skb 攒成链表后调 `list_func`)。它对每个 skb 调 `ip_rcv_core()`,按 **(dev, netns)** 切分子链表交给 `ip_sublist_rcv()`(`net/ipv4/ip_input.c:684`):`NF_HOOK_LIST()` 让 netfilter 对整批只做一次 `rcu_read_lock()`/钩子遍历,幸存者进入 `ip_list_rcv_finish()`(`net/ipv4/ip_input.c:647`),这里再按 **相同 `dst`** 切分子链表——同 dst 的后续 skb 走 `ip_can_use_hint()` 免路由,最后 `ip_sublist_rcv_finish()` 逐个 `dst_input()`。

### 3.2 转发:`ip_forward` → `ip_forward_finish`

`net/ipv4/ip_forward.c:83(ip_forward)`,代码见 §4.3。流程:

| 步骤 | 检查/动作 | 失败后果 |
| ---- | --------- | -------- |
| 1 | `pkt_type == PACKET_HOST`、`skb->sk == NULL`、`skb_warn_if_lro()`(LRO 聚合包不能转发) | 丢弃 |
| 2 | `xfrm4_policy_check(XFRM_POLICY_FWD)` | 丢弃 |
| 3 | 带 Router Alert 选项且 `ip_call_ra_chain()` 有监听者 | 交给 RAW socket,不再转发 |
| 4 | `skb_forward_csum()`:把 `CHECKSUM_COMPLETE` 降级为 `NONE`(转发后可能分片/改写,内核无法可靠地维护整包校验和) | — |
| 5 | `ttl <= 1` | `IPSTATS_MIB_INHDRERRORS` + `ICMP_TIME_EXCEEDED/EXC_TTL` |
| 6 | `xfrm4_route_forward()`(IPsec 可换路由) | 丢弃 |
| 7 | 严格源路由 + 路由经网关 | `ICMP_DEST_UNREACH/SR_FAILED` |
| 8 | `IPSTATS_MIB_OUTFORWDATAGRAMS`;置 `IPSKB_FORWARDED` | — |
| 9 | `mtu = ip_dst_mtu_maybe_forward(&rt->dst, true)`;`ip_exceeds_mtu()` | `FRAGFAILS` + `ICMP_FRAG_NEEDED` |
| 10 | `skb_cow(LL_RESERVED_SPACE + header_len)` 后 `ip_decrease_ttl()` | — |
| 11 | `IPSKB_DOREDIRECT` 且无源路由、无 IPsec:发 `ICMP_REDIRECT` | — |
| 12 | `sysctl_ip_fwd_update_priority`:`skb->priority = rt_tos2priority(tos)` | — |
| 13 | `NF_HOOK(NF_INET_FORWARD)` → `ip_forward_finish()` | — |

几个值得注意的设计:

- **TTL 递减用增量校验和**:`ip_decrease_ttl()`(`include/net/ip.h:424`)把 `check` 加上 `htons(0x0100)` 再处理进位,不重算整个头的校验和;但放在 `skb_cow()` 之后,避免改到共享数据。
- **MTU 检查在分片之前**:`ip_exceeds_mtu()`(`net/ipv4/ip_forward.c:43`)只在 **DF 置位** 时才报错;没置 DF 的大包直接放行,由后面 `ip_finish_output()` → `ip_fragment()` 切分。`IPSKB_FORWARDED` 让 `ip_skb_dst_mtu()` 走 `ip_dst_mtu_maybe_forward(dst, true)` 分支:除非 `ip_forward_use_pmtu` 打开或 MTU 被锁定,转发时**忽略**路由缓存里的 PMTU(`rt_pmtu`),只用路由/设备 MTU——PMTU 是发送端与路径之间的事,中间路由器不该替源站缩小分片。
- **`ip_forward_finish()`**(`net/ipv4/ip_forward.c:65`):switchdev 已硬件转发的包(`offload_l3_fwd_mark`)直接 `consume_skb()`;有选项则 `ip_forward_options()` 补 RR/TS 项;`skb_clear_tstamp()`(转发包的时间戳语义对出口没有意义);最后 `dst_output()` → `ip_output()`。**转发路径不做 GSO 分段**以外的任何分段,也不经过 `ip_local_out()`/LOCAL_OUT 钩子。

### 3.3 ICMP:接收、差错上报与限速

**接收** `net/ipv4/icmp.c:1450(icmp_rcv)`:

1. `xfrm4_policy_check(XFRM_POLICY_IN)`,对 IPsec 隧道里的 ICMP 有特殊处理(`XFRM_STATE_ICMP` 时把网络头临时挪到内层再做反向策略检查);
2. `ICMP_MIB_INMSGS`;`skb_checksum_simple_validate()` 失败 → `ICMP_MIB_CSUMERRORS`;`pskb_pull(sizeof(icmphdr))`;
3. `ICMPMSGIN_INC_STATS(type)`(即 `/proc/net/snmp` 的 `Icmp InTypeN`);
4. `ICMP_EXT_ECHO`(RFC 8335 PROBE,类型 42 超出表长)直接走 `icmp_echo()`;
5. 广播/组播路由上的包:只允许 ECHO/TIMESTAMP/ADDRESS/ADDRESSREPLY,且 ECHO/TIMESTAMP 受 `icmp_echo_ignore_broadcasts` 控制;
6. `ECHOREPLY`/`EXT_ECHOREPLY` 交给 `ping_rcv()`(发给 ping socket,见 [11-net-udp.md](./11-net-udp.md));
7. 类型 > `NR_ICMP_TYPES`(18)静默丢弃;否则 `icmp_pointers[type].handler(skb)`。

**分派表** `net/ipv4/icmp.c:1651`(`icmp_pointers[NR_ICMP_TYPES + 1]`):`handler` + `error` 标志。`DEST_UNREACH`/`SOURCE_QUENCH`/`TIME_EXCEEDED`/`PARAMETERPROB`/`REDIRECT` → `icmp_unreach()`/`icmp_redirect()`,它们最终调用 `icmp_socket_deliver()`(`net/ipv4/icmp.c:1071`):保证内层 IP 头 + 8 字节在线性区,`raw_icmp_error()` 通知 RAW socket,再调内层协议的 `err_handler(skb, info)`。传输层用 `icmp_err_convert[]`(`net/ipv4/icmp.c:124`)把 code 翻成 errno(`NET_UNREACH`→`ENETUNREACH`、`HOST_UNREACH`→`EHOSTUNREACH`、`PORT_UNREACH`→`ECONNREFUSED`、`FRAG_NEEDED`→`EMSGSIZE`、`SR_FAILED`→`EOPNOTSUPP`…)并区分 `fatal`。

`icmp_unreach()`(`net/ipv4/icmp.c:1115`)的两个要点:`FRAG_NEEDED` 时按 `ip_no_pmtu_disc` 取 MTU——0(默认)照单全收,1 忽略,2 连错误也不报,3 只在 `icmp_tag_validation()`(内层协议的 `icmp_strict_tag_validation`,目前仅 TCP)通过时接受;`icmp_ignore_bogus_error_responses` 打开时,目的地址是广播的"差错"直接丢(一些路由器会对广播回 bogus 差错)。

**发送**——两条路径:

- `__icmp_send()`(`net/ipv4/icmp.c:817`)由内核各处主动发差错(`icmp_send()` 是内联包装(`include/net/icmp.h:41`),`icmp_ndo_send()` 供 netfilter 拒绝路径在 skb 没有路由时使用,借助 conntrack 信息恢复 netns 与选项);代码见 §4.6。
- `icmp_reply()`(`net/ipv4/icmp.c:416`)回应 ECHO/TIMESTAMP/PROBE:`ip_options_echo()` 构造回复选项,`ip_route_output_key()`,`icmpv4_xrlim_allow()` 后 `icmp_push_reply()`。

两者共用 **两级限速**:

- 全局令牌桶 `icmp_global_allow()`(`net/ipv4/icmp.c:236`):`icmp_global_credit` 为 0 时按 `icmp_msgs_per_sec` × 经过时间补充,上限 `icmp_msgs_burst`;`icmp_global_consume()` 每发一个随机扣 0~2 个信用。`icmpv4_mask_allow()`(`net/ipv4/icmp.c:277`)决定哪些类型**不受**此限:`icmp_ratemask`(默认 `0x1818` = 类型 3/4/11/12)中置位的才限,且 `FRAG_NEEDED` 永远不限(PMTU 发现不能被饿死);
- 按目的 peer 的 `icmpv4_xrlim_allow()`(`net/ipv4/icmp.c:311`):`icmp_ratelimit`(默认 1 秒)内同一 peer 只放行;回环设备不限。

`icmp_push_reply()`(`net/ipv4/icmp.c:382`)把 `icmp_bxm` 交给 cork 机制:`ip_append_data(sk, fl4, icmp_glue_bits, …)`,每个分片的校验和由 `icmp_glue_bits()`(`net/ipv4/icmp.c:361`)用 `skb_copy_and_csum_bits()` 从原 skb 拷贝并累加,最后把所有分片的 `csum` 相加折叠进首分片的 `icmph->checksum`,再 `ip_push_pending_frames()`。发送用的 socket 是 `icmp_init()`(`net/ipv4/icmp.c:1758`)为每个 CPU 创建的 RAW ICMP 控制 socket(`ipv4_icmp_sk`,`sk_sndbuf` 足够放两个 64K 包,`pmtudisc = IP_PMTUDISC_DONT`),`icmp_xmit_lock()`(`net/ipv4/icmp.c:206`)用 `spin_trylock` 保证每个 CPU 同时只有一个发送者,失败就放弃(重入发生在输出路径触发 `dst_link_failure()` 再发 ICMP 时)。

### 3.4 输出:从 `ip_local_out` 到邻居

```text
TCP: tcp_transmit_skb → icsk_af_ops->queue_xmit = ip_queue_xmit → __ip_queue_xmit ─┐
SYNACK: tcp_v4_send_synack → ip_build_and_send_pkt(已带路由,直接构头)           ─┤
UDP/RAW/ping/ICMP: ip_append_data…→ ip_push_pending_frames → ip_send_skb ────────┤
                                                                                 ▼
                                         ip_local_out → __ip_local_out
                              OUTREQUESTS++ ; iph_set_totlen ; ip_send_check ; l3mdev_ip_out
                                                 │
                                    nf_hook(NF_INET_LOCAL_OUT, okfn = dst_output)
                                                 │
                     ip_output(dst->output): NF_HOOK_COND(NF_INET_POST_ROUTING, ip_finish_output, !IPSKB_REROUTED)
                                                 │
                     ip_finish_output: BPF cgroup egress → __ip_finish_output
                          ├─ dst->xfrm(SNAT 后新策略)→ 回到 dst_output(IPSKB_REROUTED)
                          ├─ GSO skb → ip_finish_output_gso: skb_gso_segment 后每段 ip_fragment
                          ├─ skb->len > mtu 或 frag_max_size → ip_fragment → ip_finish_output2
                          └─ 否则 ip_finish_output2: 统计 → 扩 headroom(hh_len)→ lwtunnel → ip_neigh_for_gw → neigh_output
```

**`__ip_queue_xmit()`**(`net/ipv4/ip_output.c:462`)是 TCP 的出口(`ipv4_specific.queue_xmit`,`net/ipv4/tcp_ipv4.c:2368`)。它先看 `skb_rtable(skb)`(SCTP 等已路由),否则 `__sk_dst_check(sk, 0)` 用 socket 缓存路由,再不行 `inet_sk_init_flowi4()` + `ip_route_output_flow()` 并 `sk_setup_caps()` 把路由和 GSO 能力缓存到 socket。构头时 `*((__be16 *)iph) = htons((4 << 12) | (5 << 8) | tos)` 一次写入版本/ihl/tos;`ip_dont_fragment() && !skb->ignore_df` 置 DF;`ip_select_ident_segs()`(`include/net/ip.h:564`)优先用 **每 socket 的 `inet_id` 计数器**(TCP 持锁时不需原子操作,按 `gso_segs` 递增)以避免可预测的全局 IPID 侧信道。

**`ip_build_and_send_pkt()`**(`net/ipv4/ip_output.c:151`)用于 SYNACK 等没有 socket 锁、但路由已在 skb 上的场景:直接 `skb_push` 构头,选项由 `opt` 参数带入;`skb->len <= IPV4_MIN_MTU`(576)或 DF 时 `id = 0`——小包不会分片,IPID 没有意义,省一次哈希。

**`ip_finish_output2()`**(`net/ipv4/ip_output.c:199`)是 IP 层的终点:`IPSTATS_MIB_OUT` 在分片**之后**统计,所以每个分片都计一次;`skb_headroom(skb) < LL_RESERVED_SPACE(dev)` 时用 `skb_expand_head()` 扩头(不是重新分配整包);`ip_neigh_for_gw(rt, skb, &is_v6gw)` 取网关邻居(IPv4 over IPv6 网关时 `is_v6gw`),`sock_confirm_neigh()` 后交给 `neigh_output()`(见 [08-net-neighbour.md](./08-net-neighbour.md))。邻居解析失败返回 `NEIGH_CREATEFAIL` 丢包原因。

**组播输出 `ip_mc_output()`**(`net/ipv4/ip_output.c:367`):`RTCF_MULTICAST` 且 `sk_mc_loop(sk)` 时克隆一份经 POST_ROUTING 后 `ip_mc_finish_output()` → `dev_loopback_xmit()` 送回本机(给同主机的接收者),TTL 为 0 则不再向外发;广播同样回环一份。

### 3.5 cork 机制:UDP/RAW/ping/ICMP 的攒包发送

"塞住瓶口,攒够了再倒"——`ip_append_data()` 把用户数据切成不超过 `cork->fragsize` 的块挂在 `sk->sk_write_queue` 上,`ip_push_pending_frames()` 时再合成一个大数据报。

```text
udp_sendmsg / raw_sendmsg / ping_v4_sendmsg / icmp_push_reply
   │
   ├─ 队列为空 → ip_setup_cork: fragsize(ip_sk_use_pmtu ? dst4_mtu : dev->mtu)、
   │             复制 ipc->opt 到 cork->opt(IPCORK_OPT)、gso_size、偷走 rt、ttl/tos/mark/时间戳
   │
   ├─ __ip_append_data(sk, fl4, &sk->sk_write_queue, &inet->cork.base, sk_page_frag(sk), getfrag, …)
   │     ├─ mtu = gso_size ? IP_MAX_MTU : fragsize;maxfraglen 按 8 字节对齐
   │     ├─ 总长超 maxnonfragsize → ip_local_error(EMSGSIZE)
   │     ├─ 首片能装进 MTU 且网卡支持硬件校验和 → csummode = CHECKSUM_PARTIAL
   │     ├─ MSG_ZEROCOPY / MSG_SPLICE_PAGES 分支
   │     └─ 循环:尾 skb 还有空间 → 追加;否则分配新 skb(fraggap 把上一块溢出的 <8 字节挪过来)
   │               getfrag(from, to, offset, len, odd, skb) 回调拷贝数据并累加校验和
   │               大块数据用 sk_page_frag 的页 frags,不拷贝
   │
   └─ ip_push_pending_frames → ip_finish_skb → __ip_make_skb
         ├─ 队首 skb 作头,其余挂到 frag_list
         ├─ skb->ignore_df = ip_sk_ignore_df(sk);DF 决策;填 iphdr;ip_select_ident_segs;ip_options_build
         └─ ip_cork_release(释放 opt/dst) → ip_send_skb → ip_local_out
```

`getfrag` 回调是这套机制通用性的来源:`ip_generic_getfrag()`(`net/ipv4/ip_output.c:940`)从 `msghdr` 拷贝(`copy_from_iter_full` 或 `csum_and_copy_from_iter_full`,后者在非 `CHECKSUM_PARTIAL` 时顺带算校验和并 `csum_block_add` 处理奇偶偏移);`raw_getfrag`(RAW socket 允许用户提供部分 IP 头)、`ping_getfrag`、`icmp_glue_bits`、`ip_reply_glue_bits()`(`net/ipv4/ip_output.c:1608`,从内核缓冲区拷贝)都是同一原型。

`ip_make_skb()`(`net/ipv4/ip_output.c:1571`)是**无锁**变体:`udp_sendmsg()` 在非 corking(`!corkreq`)的快路径上用它,用局部 `queue` 和 `current->task_frag` 代替 `sk->sk_write_queue` 与 `sk_page_frag`,返回构好头的 skb 让调用者在 `ip_send_skb()` 之前做 UDP 校验和/GSO 设置。

`__ip_make_skb()`(`net/ipv4/ip_output.c:1403`)里 `skb->ignore_df = ip_sk_ignore_df(sk)`:`pmtudisc` 为 `DONT`/`WANT`/`OMIT` 时允许本机分片;DF 位只在 `IP_PMTUDISC_DO`/`PROBE`,或包能装进 MTU 且 `ip_dont_fragment()` 时置位。UDP GSO(`cork->gso_size`)按段数预留 IPID。ICMP 类型在这里通过 `icmp_out_count()` 计数。

`ip_flush_pending_frames()`(`net/ipv4/ip_output.c:1566`)丢弃队列并 `ip_cork_release()`;`ip_append_data()` 失败时调用者必须调用它,否则 cork 的 `dst`/`opt` 会泄漏。

### 3.6 分片:输出侧 `ip_fragment`/`ip_do_fragment`

> 注意:v7.x 的**输出分片**代码已移到 `net/ipv4/ip_output.c`;`net/ipv4/ip_fragment.c` 只剩**重组**(`ip_defrag` 等)和 `ipfrag_*` sysctl。

`net/ipv4/ip_output.c:575(ip_fragment)`,代码见 §4.4。分三条路:

1. **无 DF** → `ip_do_fragment()`(以后简称"允许分片");
2. **DF 且不允许本机分片**(`!skb->ignore_df`,或 `frag_max_size > mtu` 即重组出的 DF 包比收到的分片还大)→ `IPSTATS_MIB_FRAGFAILS`、`icmp_send(ICMP_DEST_UNREACH, ICMP_FRAG_NEEDED, mtu)`、返回 `-EMSGSIZE`;
3. **DF 但 `ignore_df`**(本机产生、`IP_PMTUDISC_DONT`/`WANT`)→ 仍 `ip_do_fragment()`,但每个分片保留 DF(`state->DF`)。

`ip_do_fragment()`(`net/ipv4/ip_output.c:760`)先处理 `CHECKSUM_PARTIAL`(`skb_checksum_help()` 算完整校验和,分片后偏移就错了),`mtu = ip_skb_dst_mtu()` 并被 `IPCB->frag_max_size` 封顶,`mtu < hlen + 8` 直接失败。然后二选一:

- **快路径(frag_list)**:`__ip_make_skb()` 产出的 skb 本身就是一个头 + 若干 `frag_list` 成员,每个成员都已经是一个合法分片的载荷。只要几何形状合法(每段 ≤ mtu、8 字节对齐、headroom 足够、未克隆、不是分片的分片),`ip_fraglist_init()`(`net/ipv4/ip_output.c:597`)把头 skb 改成第一个分片(置 MF),循环 `ip_fraglist_prepare()`(`net/ipv4/ip_output.c:617`)给下一段压入 IP 头、填 offset/MF、`ip_send_check()`,发完上一段再准备下一段(`ip_fraglist_next()`),**零拷贝**;
- **慢路径(拷贝)**:`ip_frag_init()`(`net/ipv4/ip_output.c:642`)算出 `left`/`ptr`,`ip_frag_next()`(`net/ipv4/ip_output.c:677`)每轮 `alloc_skb` + `skb_copy_bits()` 复制 `hlen + len`,`len` 向下对齐到 8 字节;原 skb 最后 `consume_skb()`。

两条路径都通过 `ip_frag_ipcb()`/`ip_options_fragment()`(`net/ipv4/ip_options.c:195`)处理选项:**只有第一个分片**保留"必须复制"(`IPOPT_COPIED`)的选项,其余选项被 `IPOPT_NOOP` 覆盖;`IPCB(skb)->flags` 复制到每个分片。统计:`FRAGCREATES` 每片一次,成功 `FRAGOKS`,失败 `FRAGFAILS`。

### 3.7 重组:`ip_defrag` → `ip_frag_queue` → `ip_frag_reasm`

```text
ip_local_deliver / ip_call_ra_chain / conntrack / AF_PACKET …
   └─ ip_defrag(net, skb, user)                   net/ipv4/ip_fragment.c:476
        └─ ip_find: key = {saddr, daddr, id, protocol, user, vif}
             └─ inet_frag_find                    net/ipv4/inet_fragment.c:424
                  ├─ 内存超 high_thresh → NULL;rhashtable_lookup 命中则直接返回
                  └─ inet_frag_create: 分配 ipq、rhashtable_lookup_get_insert_key、mod_timer(timeout)
        └─ spin_lock(&qp->q.lock); ip_frag_queue(qp, skb, &refs)
             ├─ 已 COMPLETE → DUP_FRAG
             ├─ ip_frag_too_far(peer rid 距离 > max_dist) → ip_frag_reinit 清空重来
             ├─ 解析 offset/flags;末片记录 q.len;非末片 end 向下对齐 8 字节,校验和状态降为 NONE(UNNECESSARY 保留)
             ├─ pskb_pull(IP 头)、pskb_trim_rcsum
             ├─ inet_frag_queue_insert(红黑树,检测重叠 → IPFRAG_OVERLAP/DUP → 丢弃整个队列)
             └─ FIRST_IN|LAST_IN 且 meat == len → ip_frag_reasm
                    ├─ inet_frag_reasm_prepare(把刚到的 skb 换成/克隆成头)
                    ├─ inet_frag_reasm_finish(frag_list 化;LOCAL_DELIVER 时尽量合并进头的 tailroom)
                    ├─ IPCB->frag_max_size = max(max_df_size, max_size)
                    ├─ 全是 DF 分片 → IPSKB_FRAG_PMTU + 置 DF
                    └─ ip_send_check;REASMOKS
   定时器到期: ip_expire → REASMFAILS/REASMTIMEOUT;若首片已到(conntrack/AF_PACKET 场景还要求目的是本机)→ ICMP_TIME_EXCEEDED/EXC_FRAGTIME
```

- **键值**:`struct frag_v4_compare_key` 里的 `user` 区分不同调用者(conntrack 与本地交付各自重组,互不干扰),`vif` 是 VIF/L3 master 索引;
- **红黑树**:`inet_frag_queue_insert()`(`net/ipv4/inet_fragment.c:442`)按 offset 排序,`fragments_tail` 指向最高偏移的片;重叠(分片风暴攻击)直接 `inet_frag_kill()` 整个队列;
- **`ip_frag_too_far()`**(`net/ipv4/ip_fragment.c:220`)借助 `inet_peer` 的 `rid` 计数,同一 peer 发来的分片 ID 跨度超过 `ipfrag_max_dist`(默认 64)就认为对端换了 ID 空间,清空队列,避免把不同数据报拼在一起;
- **合并优化**:`inet_frag_reasm_finish()`(`net/ipv4/inet_fragment.c:669`)对本地交付(`ip_frag_coalesce_ok()`,即 `user == IP_DEFRAG_LOCAL_DELIVER`)尽量把后续分片拷进首片的 tailroom,得到一个线性 skb,省掉后面 `pskb_may_pull()` 的拷贝;转发(conntrack 重组后转发)不合并;
- **`IPSKB_FRAG_PMTU`**:`ip_frag_reasm()`(`net/ipv4/ip_fragment.c:400`)若收到的最大分片带 DF,就把 `frag_max_size` 带到出口,`ip_do_fragment()` 以它封顶 MTU——防止把 f 字节的分片重组后以 s 字节的 DF 包转发出去被丢弃。

### 3.8 IP 选项

选项是 IPv4 头里 20~40 字节的可变部分,`ip_options.c` 把它分成"编译"(把字节流解析成 `struct ip_options` 的偏移)、"构建"(发送时写回)、"回应"(构造回复的选项)、"分片处理"四步。

| 函数 | 用途 | 位置 |
| ---- | ---- | ---- |
| `ip_options_get()` | 从 setsockopt/cmsg 拷入,补 `IPOPT_EOL` 到 4 字节对齐,`ip_options_compile(skb=NULL)` 校验;源路由选项要求 `CAP_NET_RAW` | `net/ipv4/ip_options.c:512` |
| `__ip_options_compile()` | 逐项解析:`EOL` 后全填 EOL;`NOP` 跳过;`LSRR`/`SSRR` 记录 `srr` 偏移与 `is_strictroute`(本地构造时把第一跳挪到 `faddr`);`RR`/`TIMESTAMP` 在 `skb != NULL` 时填入本机地址(`fib_compute_spec_dst`)与时间并推进指针,`is_changed=1`;`RA` 记录 `router_alert`;`CIPSO` 交 `cipso_v4_validate()`;`SEC`/`SID` 等未知类型本地构造需 `CAP_NET_RAW`。任何非法项返回 `-EINVAL`,`info` 指向出错字节 | `net/ipv4/ip_options.c:241` |
| `ip_options_compile()` | 包装:失败时 `icmp_send(ICMP_PARAMETERPROB)` | `net/ipv4/ip_options.c:465` |
| `ip_options_build()` | 发送时把 `__data` 拷到 IP 头后,把真实目的地址写进 SRR 的第一跳,RR/TS 若 `needaddr`/`needtime` 则用 `ip_rt_get_source()` 填出口地址与时间 | `net/ipv4/ip_options.c:44` |
| `__ip_options_echo()` | 为 ICMP 回复构造选项:RR/TS 原样复制并预留一个空位,SRR 反转成回复路径(RFC 1812:非法源路由要修正),CIPSO 复制,结尾补 EOL | `net/ipv4/ip_options.c:77` |
| `ip_options_undo()` | `getsockopt(IP_OPTIONS)` 前还原 `compile` 对本地选项的改动(把 `faddr` 放回 SRR 第一项、RR/TS 指针回退) | `net/ipv4/ip_options.c:482` |
| `ip_options_fragment()` | 非首分片把非 COPY 选项覆盖成 NOP,并清掉 `rr`/`ts` 及 need 标志 | `net/ipv4/ip_options.c:195` |
| `ip_forward_options()` | 转发时填 RR 项、推进 SRR 指针(命中则改 `daddr` 为 `nexthop`)、填 TS 项,有改动则重算校验和 | `net/ipv4/ip_options.c:542` |
| `ip_options_rcv_srr()` | 收到源路由:路由类型必须是 `RTN_LOCAL`(否则严格路由报参数错),逐个地址 `ip_route_input()`;下一跳非本机则记 `srr_is_hit`/`nexthop` 交给 `ip_forward_options()` | `net/ipv4/ip_options.c:589` |

选项类型常量在 `include/uapi/linux/ip.h:57-66`:`IPOPT_END=0`、`IPOPT_NOOP=1`、`IPOPT_LSRR=131`、`IPOPT_SSRR=137`、`IPOPT_RR=7`、`IPOPT_TIMESTAMP=68`、`IPOPT_RA=148`、`IPOPT_CIPSO=134`;最高位 `IPOPT_COPIED`(`include/uapi/linux/ip.h:48`)决定分片时是否复制。

### 3.9 套接字选项与控制消息

`ip_setsockopt()`(`net/ipv4/ip_sockglue.c:1409`)先调 `do_ip_setsockopt()`(`net/ipv4/ip_sockglue.c:892`),返回 `-ENOPROTOOPT` 时再让 netfilter 试一次(`nf_setsockopt`,iptables 的 `IPT_SO_SET_*`;`ip_getsockopt()` 同理,`nf_getsockopt()` 处理 `IPT_SO_GET_INFO`/`SO_ORIGINAL_DST` 等)。`do_ip_setsockopt()` 分三段:

1. **取值**:多数 int 型选项兼容 1 字节写法(`optlen >= sizeof(char)` 时读 `ucval`);
2. **无锁段**:纯标志位用 `inet_assign_bit()` 原子写——`IP_PKTINFO`/`IP_RECVTTL`/`IP_RECVOPTS`/`IP_RECVTOS`/`IP_RETOPTS`/`IP_PASSSEC`/`IP_RECVORIGDSTADDR`/`IP_RECVFRAGSIZE`/`IP_RECVERR`(关闭时清空错误队列)/`IP_FREEBIND`/`IP_HDRINCL`(仅 `SOCK_RAW`)/`IP_MULTICAST_LOOP`/`IP_MULTICAST_ALL`/`IP_TRANSPARENT`(需 `CAP_NET_RAW`/`CAP_NET_ADMIN`)/`IP_NODEFRAG`(仅 RAW)/`IP_BIND_ADDRESS_NO_PORT`;数值型:`IP_TTL` → `inet->uc_ttl`(0~255 或 -1 表默认),`IP_MINTTL` → `inet->min_ttl` 并打开 `ip4_min_ttl` 静态键(`tcp_v4_rcv` 用它过滤),`IP_MULTICAST_TTL` → `inet->mc_ttl`,`IP_MTU_DISCOVER` → `ip_sock_set_mtu_discover()`(`net/ipv4/ip_sockglue.c:621`,范围 `IP_PMTUDISC_DONT`~`IP_PMTUDISC_OMIT`),`IP_TOS` → `__ip_sock_set_tos()`(`net/ipv4/ip_sockglue.c:586`,流套接字保留 ECN 位,同步 `sk_priority` 并 `sk_dst_reset()`),`IP_LOCAL_PORT_RANGE` → `inet->local_port_range`(高 16 位/低 16 位);`IP_ROUTER_ALERT` 走 `ip_ra_control()`;`MRT_*` 走 `ip_mroute_setsockopt()`;
3. **持锁段**(`sockopt_lock_sock`,多播相关还要 `rtnl_lock`):`IP_OPTIONS`(`optlen <= 40`,`ip_options_get()`,替换 `inet->inet_opt`,TCP 同步 `icsk_ext_hdr_len` 与 MSS),`IP_CHECKSUM`,`IP_UNICAST_IF`(网络序 ifindex → `inet->uc_index`,与 VRF 校验),`IP_MULTICAST_IF`,成员关系 `IP_ADD/DROP_MEMBERSHIP`、`IP_MSFILTER`、`IP_BLOCK/UNBLOCK_SOURCE`、`IP_ADD/DROP_SOURCE_MEMBERSHIP`、`MCAST_*`(转入 IGMP,见 [11-net-udp.md](./11-net-udp.md)),`IP_XFRM_POLICY`/`IP_IPSEC_POLICY`(需 `CAP_NET_ADMIN`)。

`do_ip_getsockopt()`(`net/ipv4/ip_sockglue.c:1507`)同样先无锁读标志;`IP_OPTIONS` 要 `ip_options_undo()` 后再拷回;`IP_MTU` 读缓存路由的 `dst4_mtu()`,无连接返回 `ENOTCONN`;`IP_PKTOPTIONS` 把流套接字当前的 pktinfo/ttl/tos 以 cmsg 形式返回;值 ≤ 255 且用户只给了 1 字节缓冲时按 `unsigned char` 返回(兼容 BSD)。

**cmsg**:`ip_cmsg_send()`(`net/ipv4/ip_sockglue.c:242`)解析 `sendmsg()` 的控制消息——`IP_RETOPTS`(选项)、`IP_PKTINFO`(出口 `oif`/源地址 `ipc.addr`)、`IP_TTL`、`IP_TOS`(同时算 `priority`)、`IP_PROTOCOL`,以及 `IPV6_PKTINFO` 里的 v4-mapped 地址。接收侧 `ip_cmsg_recv_offset()`(`net/ipv4/ip_sockglue.c:169`)按 `inet_cmsg_flags()`(上述 `IP_RECV*` 标志的集合)依次 `put_cmsg()`;`IP_RETOPTS` 经 `ip_options_echo()` + `ip_options_undo()` 构造;`IP_CHECKSUM` 只在 `CHECKSUM_COMPLETE` 时返回。`ipv4_pktinfo_prepare()`(`net/ipv4/ip_sockglue.c:1376`)在 dst 释放前把 `ipi_ifindex`/`ipi_spec_dst` 存进 `skb->cb`(覆盖 `IPCB`),避免接收路径再碰路由。

**`net/ipv4/datagram.c`**:`__ip4_datagram_connect()`(`net/ipv4/datagram.c:19`)是无连接 socket `connect()` 的 IPv4 实现:组播目的优先用 `mc_index`/`mc_addr`,单播用 `uc_index`;`ip_route_connect()`(`include/net/route.h:345`)查路由(地址未定时先做一次通配查找以确定源地址);广播路由要求 `SOCK_BROADCAST`;然后更新 `inet_daddr`/`inet_dport`/源地址,必要时 `rehash`,状态置 `TCP_ESTABLISHED`,`sk_dst_set()` 缓存路由。`ip4_datagram_release_cb()`(`net/ipv4/datagram.c:102`)在 `release_sock()` 末尾检查缓存 dst 是否过期,过期则在 RCU 下重查——因为 UDP 发送路径不持锁就会改 `sk_dst_cache`。

### 3.10 地址管理:`devinet.c`

每个net_device 对应一个 `in_device`(`dev->ip_ptr`,RCU 指针),`in_device->ifa_list` 挂所有 `in_ifaddr`,地址同时按地址值哈希到 `net->ipv4.inet_addr_lst` 供 `inet_lookup_ifaddr_rcu()` 快速反查。

| 函数 | 职责 | 位置 |
| ---- | ---- | ---- |
| `inetdev_init()` | 分配 `in_device`,从 `devconf_dflt` 复制 `cnf`,`neigh_parms_alloc(&arp_tbl)`,`devinet_sysctl_register()`(创建 `net/ipv4/conf/<dev>/`),`ip_mc_init_dev()`/`ip_mc_up()`,**最后**才 `rcu_assign_pointer(dev->ip_ptr)`(收包路径一旦看到 `ip_ptr` 就会访问其余字段) | `net/ipv4/devinet.c:266` |
| `inetdev_destroy()` | `dead = 1`,`ip_ptr = NULL`,`ip_mc_destroy_dev()`,删光地址,注销 sysctl 与 `neigh_parms`,`arp_ifdown()` | `net/ipv4/devinet.c:314` |
| `inetdev_event()` | netdevice 通知:见下表 | `net/ipv4/devinet.c:1580` |
| `__inet_insert_ifa()` | 判定主/从地址(同掩码同网段 → `IFA_F_SECONDARY`),跑 `inetaddr_validator_chain`,插到最后一个主地址之后,`inet_hash_insert()`,调度 `addr_chk_work`,`rtmsg_ifa(RTM_NEWADDR)`,`inetaddr_chain` 通知 FIB | `net/ipv4/devinet.c:490` |
| `__inet_del_ifa()` | 删主地址时连带删除从地址,除非 `promote_secondaries`——此时把第一个从地址提升为主地址 | `net/ipv4/devinet.c:370` |
| `inet_rtm_newaddr()`/`inet_rtm_deladdr()` | rtnetlink `RTM_NEWADDR`/`RTM_DELADDR`(见 [05-net-netlink.md](./05-net-netlink.md)) | `net/ipv4/devinet.c:960`、`net/ipv4/devinet.c:652` |
| `check_lifetime()` | 延迟工作:遍历地址哈希,`preferred_lft` 到期标 `IFA_F_DEPRECATED`,`valid_lft` 到期删除 | `net/ipv4/devinet.c:709` |
| `devinet_ioctl()` | `SIOCSIFADDR`/`SIOCGIFADDR`/`SIOCSIFBRDADDR`/`SIOCSIFDSTADDR`/`SIOCSIFNETMASK` 等 ioctl 路径 | `net/ipv4/devinet.c:1062` |
| `inet_select_addr()` | 选源地址:跳过从地址,scope 匹配且目的在本网段则命中;否则依次退到 L3 master 设备、所有设备 | `net/ipv4/devinet.c:1359` |
| `inet_addr_type()` / `inet_addr_type_dev_table()` | 在 `RT_TABLE_LOCAL` 做 FIB 查询判断地址类型(`RTN_LOCAL`/`RTN_BROADCAST`/…) | `net/ipv4/fib_frontend.c:264`、`net/ipv4/fib_frontend.c:282` |
| `devinet_sysctl_register()` | 注册 `net/ipv4/conf/<dev>/` 下全部 `devinet_vars` 和 `neigh/<dev>`;设备名含非法字符拒绝 | `net/ipv4/devinet.c:2774` |

`inetdev_event()` 处理的事件(`ASSERT_RTNL()`):

| 事件 | 动作 |
| ---- | ---- |
| `NETDEV_REGISTER`(无 `in_device`) | `inetdev_init()`;回环设备再置 `NOXFRM`/`NOPOLICY` |
| `NETDEV_CHANGEMTU`(无 `in_device`) | MTU 重新合法时重建 `in_device`(重新启用 IPv4) |
| `NETDEV_UP` | 回环设备自动配 `127.0.0.1/8`(`RT_SCOPE_HOST`);`ip_mc_up()`;`ARP_NOTIFY` 时发免费 ARP |
| `NETDEV_CHANGEADDR` / `NETDEV_NOTIFY_PEERS` | `arp_notify` 打开时对每个地址发免费 ARP(`inetdev_send_gratuitous_arp()`) |
| `NETDEV_DOWN` | `ip_mc_down()` |
| `NETDEV_PRE_TYPE_CHANGE` / `NETDEV_POST_TYPE_CHANGE` | `ip_mc_unmap()` / `ip_mc_remap()` |
| `NETDEV_CHANGEMTU`(MTU < 68)/ `NETDEV_UNREGISTER` | `inetdev_destroy()` |
| `NETDEV_CHANGENAME` | `inetdev_changename()` 改 `ifa_label`,重新注册 sysctl(路径含设备名) |

**sysctl 的实现技巧**:`devinet_sysctl`(`net/ipv4/devinet.c:2675`)是一张模板表,`.data` 指向全局 `ipv4_devconf.data[]`;`__devinet_sysctl_register()`(`net/ipv4/devinet.c:2725`)为每个 `in_device` 复制一份,并把 `.data` 指针整体平移 `(char *)p - (char *)&ipv4_devconf`,这样同一套表能服务 `all`/`default`/每设备三份配置。`net.ipv4.ip_forward`(`ctl_forward_entry`,`net/ipv4/devinet.c:2799`)不在这张表里:它指向 `ipv4_devconf.data[FORWARDING-1]`,由 `devinet_sysctl_forward()`(`net/ipv4/devinet.c:2607`)处理,写 `all` 时调 `inet_forward_change()`(`net/ipv4/devinet.c:2523`)把值刷到所有设备、关闭 LRO、翻转 `accept_redirects`,并通过 `RTM_NEWNETCONF` 通知用户态;写单个设备只关该设备的 LRO。`all` 与 `default` 的区别:`all` 是全局开关(多数 `IN_DEV_*` 宏取 `all || dev`),`default` 是新设备的初值。

### 3.11 IPv6 对照

#### 输入与交付

```text
ipv6_list_rcv / ipv6_rcv → ip6_rcv_core → NF_HOOK(PRE_ROUTING, ip6_rcv_finish)
   → l3mdev_ip6_rcv → ip6_rcv_finish_core(early demux; ip6_route_input) → dst_input = ip6_input
   → NF_HOOK(LOCAL_IN, ip6_input_finish) → ip6_protocol_deliver_rcu(net, skb, 0, false)
        resubmit: nexthdr = skb_network_header(skb)[IP6CB->nhoff]
          raw6_local_deliver → inet6_protos[nexthdr]
             handler 返回 > 0 → 再来一轮(扩展头);FINAL 协议返回 > 0 → 当作nexthdr(UDP 封装)
             扩展头计数 > IP6_MAX_EXT_HDRS_CNT(12)→ 丢弃
```

`ip6_rcv_core()`(`net/ipv6/ip6_input.c:188`)与 IPv4 的差别:检查 `idev->cnf.disable_ipv6`;版本 6;源/目的是 `::1` 但入口不是回环/L3 master → 丢;接口本地作用域的组播(`scope == 1`)来自外部 → 丢;组播目的 scope 0 或组播源 → 丢;`drop_unicast_in_l2_multicast`;`ipv6_payload_len()` 截断(jumbo 载荷 `payload_len == 0` 除外);**Hop-by-Hop 选项在这里就解析**(`ipv6_parse_hopopts()`,`net/ipv6/exthdrs.c:1054`,受 `max_hbh_opts_len`/`max_hbh_opts_cnt` 限制),因为后面路由可能需要 jumbo/RA 信息。IPv6 头固定 40 字节,没有校验和,所以没有 `ip_fast_csum` 这一步。

`ip6_protocol_deliver_rcu()`(`net/ipv6/ip6_input.c:403`)的 `resubmit` 循环是 IPv6 独有的:每个扩展头本身就是一个 `inet6_protocol`(`destopt_protocol`、`rthdr_protocol`、`frag_protocol`),处理完返回 1 表示"继续看下一个 nexthdr"。`INET6_PROTO_FINAL` 标志防止在 TCP/UDP 之后再接非 FINAL 协议(UDP 封装例外,其 handler 返回 nexthdr 直接 `goto resubmit_final`)。第一个 FINAL 协议处才做组播成员检查(`ipv6_chk_mcast_addr`)和 `skb_postpull_rcsum()`。

批量与组播: `ipv6_list_rcv()`(`net/ipv6/ip6_input.c:365`)与 `ip_list_rcv()` 同构,但 `ip6_list_rcv_finish()`(`net/ipv6/ip6_input.c:149`)在 `ip6_can_use_hint()` 成立时直接 `skb_dst_copy(skb, hint)`,不像 IPv4 那样经 `ip_route_use_hint()` 重做源地址检查(源地址合法性已在 `ip6_route_input()` 里对该流的第一个 skb 做过)。组播包的 `dst->input` 是 `ip6_mc_input()`(`net/ipv6/ip6_input.c:558`):`ipv6_chk_mcast_addr()` 判断本机是否在组内,`mc_forwarding` 打开时,带 MLD Router Alert 的 MLD 报文只本地交付、不送组播转发;其他组播包则既交付又 `ip6_mr_input()`(`net/ipv6/ip6mr.c:2366`)尝试组播转发。IPv4 的对应逻辑拆在路由层(`ip_route_input_mc()`,`net/ipv4/route.c:1787`)和 `ip_mr_input()` 里,没有单独的 `ip_mc_input()`。

#### 扩展头:`exthdrs.c`

| 方面 | IPv4 选项 | IPv6 扩展头 |
| ---- | --------- | ----------- |
| 位置 | 头内 `ihl*4 - 20`,最多 40 字节 | 独立头链,`nexthdr` 串联,长度 `(hdrlen+1)*8`,无总长上限 |
| 分片时 | 仅 COPY 选项进首片,其余填 NOP | 分片头**之前**的(Hop-by-Hop、目的选项、路由头)随每个分片复制;**之后**的(目的选项)只进首片 |
| 接收处理 | `ip_options_compile()` 在路由前一次解析 | 逐头回调:`ipv6_rthdr_rcv()`(`net/ipv6/exthdrs.c:645`,含 SRH `ipv6_srh_rcv()`、RPL)、`ipv6_destopt_rcv()`(`net/ipv6/exthdrs.c:296`,含 HAO `ipv6_dest_hao()`)、Hop-by-Hop 选项 `ipv6_hop_ra()`/`ipv6_hop_jumbo()` |
| 发送侧表示 | `struct ip_options`(偏移) | `struct ipv6_txoptions`(`include/net/ipv6.h:294`):`hopopt`、`dst0opt`、`srcrt`、`dst1opt` 指针 + `opt_nflen`(分片头前)/`opt_flen`(分片头后)/`tot_len` |
| 设置 | `setsockopt(IP_OPTIONS)` → `ip_options_get()` | `setsockopt(IPV6_HOPOPTS/IPV6_RTHDR/…)` → `ipv6_renew_options()`(`net/ipv6/exthdrs.c:1287`,只替换一种类型,重新分配整块);`__ipv6_fixup_options()`(`net/ipv6/exthdrs.c:1344`)在无路由头时丢掉 `dst0opt` |
| 构头 | `ip_options_build()` | `ip6_xmit()` 里 `ipv6_push_nfrag_opts()`/`ipv6_push_frag_opts()`(`net/ipv6/exthdrs.c:1201`、`net/ipv6/exthdrs.c:1219`) |
| 通用解析 | — | `ipv6_ext_hdr()`/`ipv6_skip_exthdr()`/`ipv6_find_tlv()`(`net/ipv6/exthdrs_core.c:13`、`net/ipv6/exthdrs_core.c:72`、`net/ipv6/exthdrs_core.c:119`),供 netfilter/ICMPv6 跳过头链 |

#### 输出与转发

- **`ip6_xmit()`**(`net/ipv6/ip6_output.c:291`)对应 `__ip_queue_xmit()`:差别是为 `opt_nflen + opt_flen` 扩 headroom,用 `ipv6_push_frag_opts()` 先压分片头后的选项,再 `ipv6_push_nfrag_opts()` 压分片头前的;流标签由 `ip6_flow_hdr()` + `ip6_make_flowlabel()`(`include/net/ipv6.h:876`)写入,显式标签(`IPV6_FLOWLABEL_MGR`)由 `net/ipv6/ip6_flowlabel.c` 管理(`ipv6_flowlabel_opt()`,`net/ipv6/ip6_flowlabel.c:755`)。
- **`ip6_output()`**(`net/ipv6/ip6_output.c:228`)比 `ip_output()` 多一步 `idev->cnf.disable_ipv6` 检查;`ip6_finish_output()` → `__ip6_finish_output()`(`net/ipv6/ip6_output.c:190`)结构与 IPv4 相同(BPF egress、xfrm 重路由、GSO、`ip6_fragment`)。
- **`ip6_fragment()`**(`net/ipv6/ip6_output.c:887`):路由器**不**做分片(RFC 2460 只有源端分片),所以 `!skb->ignore_df && skb->len > mtu` 直接 `fail_toobig`;`ip6_find_1stfragopt()`(`net/ipv6/output_core.c:57`)找到第一个不可分片选项之后的插入点,每个分片都要插入 8 字节 `frag_hdr`(快路径由 `ip6_fraglist_init()`/`ip6_fraglist_prepare()`、慢路径由 `ip6_frag_next()` 负责),ID 用 `ipv6_select_ident()`;`np->frag_size` 允许 socket 自定分片大小。
- **`ip6_forward()`**(`net/ipv6/ip6_output.c:521`)**显式检查** `net->ipv6.devconf_all->forwarding`,或者入接口的 `force_forwarding`(两者都是 `net.ipv6.conf.*` 下的 sysctl,`forwarding` 在 `net/ipv6/addrconf.c:6872` 注册;关闭 `all.forwarding` 会同时清掉各设备的 `force_forwarding`)——这是与 IPv4 最大的结构差异:IPv4 把"能不能转发"交给 FIB 查找(`IN_DEV_FORWARD()` 决定是否给出可转发的路由),IPv6 则在转发函数入口判定。hop limit ≤ 1 回 `ICMPV6_TIME_EXCEED`;同接口进出且无路由头时发 NDISC redirect(`ndisc_send_redirect`);源地址为链路本地/组播/回环的包不转发。
- **cork**:`ip6_append_data()`/`__ip6_append_data()`(`net/ipv6/ip6_output.c:1456`)/`__ip6_make_skb()`(`net/ipv6/ip6_output.c:1927`)与 IPv4 一一对应,用 `struct inet_cork_full`(`base` + `fl` + `base6`);差别是 `ip6_setup_cork()`(`net/ipv6/ip6_output.c:1377`)要复制 `ipv6_txoptions`,`__ip6_append_data()` 额外区分 `dst_exthdrlen`(目的选项等需在构头时写)与 `exthdrlen`,并用 `ip6_append_data_mtu()` 考虑 `np->frag_size`。

#### 重组:`reassembly.c`

`ipv6_frag_rcv()`(`net/ipv6/reassembly.c:333`)以 `frag_protocol`(`net/ipv6/reassembly.c:421`)注册在 `inet6_protos[NEXTHDR_FRAGMENT]`,因此重组发生在 `ip6_protocol_deliver_rcu()` 的扩展头循环里,而不是像 IPv4 那样在 `ip_local_deliver()` 入口。原子分片(offset 0 且无 MF)只把 `transport_header` 跳过 `frag_hdr`,记 `IP6SKB_FRAGMENTED` 与 `frag_max_size` 后返回 1 继续;真正的分片由 `fq_find()`(`net/ipv6/reassembly.c:85`,键为 `{id, saddr, daddr, iif}`,非组播/链路本地目的时 `iif = 0`)→ `inet_frag_find()` 找队列,`ip6_frag_queue()`(`net/ipv6/reassembly.c:107`)插入红黑树,齐了就 `ip6_frag_reasm()`(`net/ipv6/reassembly.c:262`)拼装并把 `nhoff` 指回第一个非分片头的 nexthdr。公共逻辑(rhashtable、内存阈值、定时器、`inet_frag_reasm_prepare/finish`)全部复用 `net/ipv4/inet_fragment.c`——这正是 `ip_fragment.c` 开头注释要求的"与 `ipv6/reassembly.c` 保持平行"。超时由 `ip6_frag_expire()` → `ip6frag_expire_frag_queue()`(`include/net/ipv6_frag.h`)处理,首片已到则回 `ICMPV6_TIME_EXCEED`。sysctl `ip6frag_high_thresh`/`low_thresh`/`time`(`net/ipv6/reassembly.c:427`),**没有** `max_dist` 对应项。RFC 8200 要求首片必须包含直到上层头为止的所有头,`ipv6frag_thdr_truncated()` 不满足时回 `ICMPV6_HDR_INCOMP`。与 `ip_frag_queue()` 相比的细节差异:上层头的偏移 `nhoffset` 只在首片(`offset == 0`)到达时记录一次(`net/ipv6/reassembly.c:220`),因为后续分片不含上层头;`frag_hdr` 后面若还有被截断的头,`ip6_frag_queue()` 通过 `prob_offset` 参数让调用者回 `ICMPV6_PARAMPROB/HDR_FIELD`;没有 `inet_peer` 与 `max_dist` 机制,`frag_queue` 只有 `iif`/`nhoffset`/`ecn` 三个私有字段。

#### IPv4 与 IPv6 的 IP 层差异速查

| 方面 | IPv4 | IPv6 |
| ---- | ---- | ---- |
| 头部 | 20~60 字节可变,头部校验和 | 固定 40 字节,无校验和 |
| 可选项 | 头内选项,`ip_options_compile()` 一次解析 | 扩展头链,逐头 `inet6_protocol` 回调,最多 12 个 |
| 输入校验 | `ihl`/`version`/校验和/`tot_len` | `version`/`payload_len`/回环与组播 scope 规则 |
| 重组入口 | `ip_local_deliver()` → `ip_defrag()` | `ip6_protocol_deliver_rcu()` 遇 `NEXTHDR_FRAGMENT` → `ipv6_frag_rcv()` |
| 路由器分片 | 允许(DF 未置位时 `ip_forward` → `ip_fragment`) | 不允许,只回 `ICMPV6_PKT_TOOBIG` |
| 转发开关 | FIB 查找阶段(`IN_DEV_FORWARD`) | `ip6_forward()` 入口(`devconf_all->forwarding`/`force_forwarding`) |
| 标识符 | `ip_select_ident_segs()`(每 socket `inet_id` 或 peer 哈希) | `ipv6_select_ident()`(按源/目的哈希) |
| 重新分派 | `handler` 返回负协议号 | 扩展头 handler 返回 1;FINAL 协议返回正 nexthdr |
| cork 结构 | `struct inet_cork` | `struct inet_cork_full`(`base` + `fl` + `base6`) |
| ICMP | 独立协议,差错与 echo | ICMPv6 另含 NDISC/MLD,是 IPv6 不可分割的一部分 |
| 重组 sysctl | `ipfrag_{high,low}_thresh`/`time`/`max_dist` | `ip6frag_{high,low}_thresh`/`time`,无 `max_dist` |

#### ICMPv6 与其他

ICMPv6(`net/ipv6/icmp.c`)承载了 IPv4 里由 ARP/IGMP/ICMP 分担的大量功能(NDISC、MLD、PMTU 发现),入口 `icmpv6_rcv()`(`net/ipv6/icmp.c:1106`),发送 `icmp6_send()`(`net/ipv6/icmp.c:641`),详见 [08-net-neighbour.md](./08-net-neighbour.md)。IPv6 路由查找 `ip6_route_input()`(`net/ipv6/route.c:2639`)在 [07-net-route.md](./07-net-route.md)。

## 4. 关键代码走读

### 4.1 `net/ipv4/ip_input.c:505(ip_rcv_core)`

```c
	if (iph->ihl < 5 || iph->version != 4)
		goto inhdr_error;
	/* ... 按 ECN 统计 IPSTATS_MIB_NOECTPKTS/ECT1PKTS/ECT0PKTS/CEPKTS ... */
	if (!pskb_may_pull(skb, iph->ihl*4))
		goto inhdr_error;
	iph = ip_hdr(skb);

	if (unlikely(ip_fast_csum((u8 *)iph, iph->ihl)))
		goto csum_error;

	len = iph_totlen(skb, iph);
	if (skb->len < len) {
		drop_reason = SKB_DROP_REASON_PKT_TOO_SMALL;
		__IP_INC_STATS(net, IPSTATS_MIB_INTRUNCATEDPKTS);
		goto drop;
	} else if (len < (iph->ihl*4))
		goto inhdr_error;

	/* Now we know it is IP we can trim to the true length of the frame. */
	if (pskb_trim_rcsum(skb, len)) { /* ... */ }
	iph = ip_hdr(skb);
	skb->transport_header = skb->network_header + iph->ihl*4;

	/* Remove any debris in the socket control block */
	memset(IPCB(skb), 0, sizeof(struct inet_skb_parm));
	IPCB(skb)->iif = skb->skb_iif;
	/* Must drop socket now because of tproxy. */
	if (!skb_sk_is_prefetched(skb))
		skb_orphan(skb);
	return skb;
```

- **三次 `iph = ip_hdr(skb)`** 不是冗余:`pskb_may_pull()` 可能 `pskb_expand_head()` 重新分配线性区,旧指针随之失效。
- `ip_fast_csum()`(体系结构相关,`include/asm-generic/checksum.h:26`)只校验头部,不计载荷——IPv4 不校验载荷,这是与 TCP/UDP 校验和的分工。
- `pskb_trim_rcsum()` 裁掉以太网最小帧填充,裁剪时修正 `CHECKSUM_COMPLETE` 的校验和。
- `skb_orphan()` 在**路由之前**解除与 socket 的归属(源码注释:"Must drop socket now because of tproxy");唯一的例外是 `skb_sk_is_prefetched()`(`include/net/sock.h:3031`,判据是 `skb->destructor == sock_pfree`,即由 `udp_v4_early_demux()`/BPF `sk_lookup` 预取的 socket)为真的 skb,这类预取 socket 需要保持有效。
- 所有失败路径都走 `kfree_skb_reason()` 并带 `SKB_DROP_REASON_*`,`/proc/net/` 的 drop 监控(见 [03-net-tx-rx.md](./03-net-tx-rx.md))据此归类。

### 4.2 `net/ipv4/ip_input.c:189(ip_protocol_deliver_rcu)`

```c
resubmit:
	raw = raw_local_deliver(skb, protocol);

	ipprot = rcu_dereference(inet_protos[protocol]);
	if (ipprot) {
		/* if (!ipprot->no_policy) { xfrm4_policy_check(XFRM_POLICY_IN); nf_reset_ct(skb); } */
		ret = INDIRECT_CALL_2(ipprot->handler, tcp_v4_rcv, udp_rcv, skb);
		if (ret < 0) {
			if (unlikely(skb_headroom(skb) > SKB_MAX_RX_HEADROOM)) {
				__IP_INC_STATS(net, IPSTATS_MIB_INDISCARDS);
				kfree_skb_reason(skb,
						 SKB_DROP_REASON_SKB_RX_HEADROOM);
				return;
			}
			protocol = -ret;
			goto resubmit;
		}
		__IP_INC_STATS(net, IPSTATS_MIB_INDELIVERS);
	} else {
		if (!raw) {
			if (xfrm4_policy_check(NULL, XFRM_POLICY_IN, skb)) {
				__IP_INC_STATS(net, IPSTATS_MIB_INUNKNOWNPROTOS);
				icmp_send(skb, ICMP_DEST_UNREACH, ICMP_PROT_UNREACH, 0);
			}
			kfree_skb_reason(skb, SKB_DROP_REASON_IP_NOPROTO);
		} else {
			/* 已被 RAW socket 消费:INDELIVERS++ 后 consume_skb() */
		}
	}
```

- **RAW 先于协议**:RAW socket 拿的是 `skb_clone()`,原 skb 继续交给内核协议栈,两者互不影响;`raw` 返回值只用来决定"无人认领时"要不要回 ICMP。
- `INDIRECT_CALL_2()` 把两个最热的 `handler` 做成直接调用,配合 retpoline 缓解推测执行攻击的性能损失(见 [../interrupt/07-irq.md](../interrupt/07-irq.md) 相关讨论);`nf_reset_ct()` 则在进入传输层前断开 conntrack 引用,避免 socket 接收队列里的 skb 持有 conntrack 条目。
- **负返回值 = 重新分派**:隧道解封装后把内层协议号取负返回,这里 `goto resubmit` 重新走 RAW 分发 + 协议表,所以隧道内层的 TCP 也能被 RAW 抓到;`skb_headroom` 检查防止多层隧道把 headroom 耗尽后还无限递归。

### 4.3 `net/ipv4/ip_forward.c:83(ip_forward)`

```c
	if (ip_hdr(skb)->ttl <= 1)
		goto too_many_hops;
	if (!xfrm4_route_forward(skb)) { /* ... */ }
	rt = skb_rtable(skb);
	if (opt->is_strictroute && rt->rt_uses_gateway)
		goto sr_failed;
	__IP_INC_STATS(net, IPSTATS_MIB_OUTFORWDATAGRAMS);
	IPCB(skb)->flags |= IPSKB_FORWARDED;
	mtu = ip_dst_mtu_maybe_forward(&rt->dst, true);
	if (ip_exceeds_mtu(skb, mtu)) {
		IP_INC_STATS(net, IPSTATS_MIB_FRAGFAILS);
		icmp_send(skb, ICMP_DEST_UNREACH, ICMP_FRAG_NEEDED, htonl(mtu));
		SKB_DR_SET(reason, PKT_TOO_BIG);
		goto drop;
	}
	/* We are about to mangle packet. Copy it! */
	if (skb_cow(skb, LL_RESERVED_SPACE(rt->dst.dev)+rt->dst.header_len))
		goto drop;
	iph = ip_hdr(skb);
	/* Decrease ttl after skb cow done */
	ip_decrease_ttl(iph);
	if (IPCB(skb)->flags & IPSKB_DOREDIRECT && !opt->srr &&
	    !skb_sec_path(skb))
		ip_rt_send_redirect(skb);
	if (READ_ONCE(net->ipv4.sysctl_ip_fwd_update_priority))
		skb->priority = rt_tos2priority(iph->tos);

	return NF_HOOK(NFPROTO_IPV4, NF_INET_FORWARD,
		       net, NULL, skb, skb->dev, rt->dst.dev,
		       ip_forward_finish);
```

- `ip_call_ra_chain()`(`net/ipv4/ip_input.c:150`,即 §3.2 表第 3 步)让 RSVP 等协议的 RAW socket 收到带 Router Alert 的包;返回 true 表示已消费。`skb_forward_csum()` 紧随其后,把 `CHECKSUM_COMPLETE` 降级。
- **TTL 检查在 `xfrm4_route_forward()` 之前**,IPsec 换路由不影响"这个包该不该活着"。
- `skb_cow()` 的 headroom 用 `LL_RESERVED_SPACE + header_len`,为出口设备的链路层头和 IPsec 头留位置;TTL 的递减放在 COW 之后,注释 "Decrease ttl after skb cow done" 就是为防止改到别人也在用的数据。
- `IPSKB_DOREDIRECT` 由 `ip_mkroute_input()` 在入接口 == 出接口且 `send_redirects`(需同时开转发)打开时设置(`net/ipv4/route.c:1896`),带源路由或 IPsec 的包不发重定向。
- 钩子的 `outdev` 是 `rt->dst.dev`,`indev` 是 `skb->dev`——FORWARD 钩子由此区分方向。

### 4.4 `net/ipv4/ip_output.c:575(ip_fragment)` 与 `:760(ip_do_fragment)` 的分片判定

```c
static int ip_fragment(struct net *net, struct sock *sk, struct sk_buff *skb,
		       unsigned int mtu,
		       int (*output)(struct net *, struct sock *, struct sk_buff *))
{
	struct iphdr *iph = ip_hdr(skb);

	if ((iph->frag_off & htons(IP_DF)) == 0)
		return ip_do_fragment(net, sk, skb, output);

	if (unlikely(!skb->ignore_df ||
		     (IPCB(skb)->frag_max_size &&
		      IPCB(skb)->frag_max_size > mtu))) {
		IP_INC_STATS(net, IPSTATS_MIB_FRAGFAILS);
		icmp_send(skb, ICMP_DEST_UNREACH, ICMP_FRAG_NEEDED, htonl(mtu));
		kfree_skb(skb);
		return -EMSGSIZE;
	}

	return ip_do_fragment(net, sk, skb, output);
}
```

- 第一个分支:没 DF 就是允许分片,与 socket 的 PMTU 设置无关——这正是转发无 DF 大包时的路径。
- 第二个分支的两种情况:`ignore_df` 为 0(本机产生、要求 PMTU 发现,或转发的 DF 包),以及重组后 `frag_max_size > mtu`。回给源的 `ICMP_FRAG_NEEDED` 带 `mtu`,源站据此更新 PMTU(`ipv4_update_pmtu`)。
- `ip_do_fragment()` 里快/慢路径的选择(§3.6)对调用者透明,`output` 回调通常就是 `ip_finish_output2`,GSO 分段后则是每段调用一次。

### 4.5 `net/ipv4/ip_output.c:1298(ip_setup_cork)`

```c
	cork->fragsize = ip_sk_use_pmtu(sk) ?
			 dst4_mtu(&rt->dst) : READ_ONCE(rt->dst.dev->mtu);
	cork->fragsize = min(cork->fragsize, IP_MAX_MTU);
	if (!inetdev_valid_mtu(cork->fragsize))
		return -ENETUNREACH;

	/* setup for corking. */
	opt = ipc->opt;
	if (opt) {
		if (!cork->opt) {
			cork->opt = kmalloc(sizeof(struct ip_options) + 40,
					    sk->sk_allocation);
			if (unlikely(!cork->opt))
				return -ENOBUFS;
		}
		memcpy(cork->opt, &opt->opt, sizeof(struct ip_options) + opt->opt.optlen);
		cork->flags |= IPCORK_OPT;
		cork->addr = ipc->addr;
	}
	cork->gso_size = ipc->gso_size;
	cork->dst = &rt->dst;
	/* We stole this route, caller should not release it. */
	*rtp = NULL;
	cork->length = 0;
	/* ... ttl / tos / mark / priority / transmit_time / tx_flags ... */
```

- `fragsize` 在 **cork 开始时**固定:同一批数据报的所有分片一样大;`ip_sk_use_pmtu()`(`include/net/ip.h:462`)为真(`pmtudisc < IP_PMTUDISC_PROBE`)时用路由的 PMTU(`dst4_mtu()` → `ipv4_mtu()`,含 `rt_pmtu`),否则直接用设备 MTU——这是 `IP_PMTUDISC_INTERFACE`/`PROBE`/`OMIT` 忽略 PMTU 的实现点。
- 选项复制到 `cork->opt` 自己的缓冲区(`ipc->opt` 可能是栈上的),`cork->addr` 记录 SRR 第一跳;`IPCORK_OPT` 让 `ip_cork_release()` 知道要 `kfree`。
- **偷路由**:`*rtp = NULL` 后调用者不再 `ip_rt_put()`,省一对引用计数操作,`ip_cork_release()`/`__ip_make_skb()` 负责最终释放。

### 4.6 `net/ipv4/icmp.c:817(__icmp_send)` 的守卫条件

```c
	iph = ip_hdr(skb_in);
	if ((u8 *)iph < skb_in->head ||
	    (skb_network_header(skb_in) + sizeof(*iph)) > skb_tail_pointer(skb_in))
		goto out;

	/* No replies to physical multicast/broadcast */
	if (skb_in->pkt_type != PACKET_HOST)
		goto out;
	if (rt->rt_flags & (RTCF_BROADCAST | RTCF_MULTICAST))
		goto out;
	/* Only reply to fragment 0. */
	if (iph->frag_off & htons(IP_OFFSET))
		goto out;

	/* If we send an ICMP error to an ICMP error a mess would result.. */
	if (icmp_pointers[type].error) {
		if (iph->protocol == IPPROTO_ICMP) {
			/* ... 取内层 type ... */
			if (*itp > NR_ICMP_TYPES || icmp_pointers[*itp].error)
				goto out;
		}
	}

	local_bh_disable();
	if (!(skb_in->dev && (skb_in->dev->flags&IFF_LOOPBACK)) &&
	      !icmpv4_global_allow(net, type, code, &apply_ratelimit))
		goto out_bh_enable;
	sk = icmp_xmit_lock(net);
	if (!sk)
		goto out_bh_enable;
```

- 前几条是对"别给自己找麻烦"的防御:IP 头必须在 skb 里(调用者可能从奇怪的设备来)、不对链路层广播/组播回错、只对分片 0 回错、不对 ICMP 差错回差错(防止两个网关互相"ping-pong"报错)。
- `local_bh_disable()` 是因为后面 `icmp_xmit_lock()` 用 `spin_trylock` 且 `ip_append_data()` 需要 BH 关闭保证 per-CPU socket 不被软中断抢占切换。
- 回环入接口跳过全局限速——本机测试(如 `ping 127.0.0.1` 大包触发 frag needed)不应被限速影响。

### 4.7 `net/ipv4/ip_fragment.c:262(ip_frag_queue)` 的完成条件

```c
	/* Determine the position of this fragment. */
	end = offset + skb->len - skb_network_offset(skb) - ihl;

	/* Is this the final fragment? */
	if ((flags & IP_MF) == 0) {
		if (end < qp->q.len ||
		    ((qp->q.flags & INET_FRAG_LAST_IN) && end != qp->q.len))
			goto discard_qp;
		qp->q.flags |= INET_FRAG_LAST_IN;
		qp->q.len = end;
	} else {
		if (end&7) {
			end &= ~7;
			if (skb->ip_summed != CHECKSUM_UNNECESSARY)
				skb->ip_summed = CHECKSUM_NONE;
		}
		/* ... */
	}
	/* ... pskb_pull(IP 头)、pskb_trim_rcsum、inet_frag_queue_insert ... */
	if (qp->q.flags == (INET_FRAG_FIRST_IN | INET_FRAG_LAST_IN) &&
	    qp->q.meat == qp->q.len) {
		unsigned long orefdst = skb->_skb_refdst;

		skb->_skb_refdst = 0UL;
		err = ip_frag_reasm(qp, skb, prev_tail, dev, refs);
		skb->_skb_refdst = orefdst;
		if (err)
			inet_frag_kill(&qp->q, refs);
		return err;
	}
```

- 末片(`MF == 0`)给出数据报总长 `q.len`;若末片先到、首片后到,只要 `meat`(已收字节)等于 `len` 且首末标志齐备,就拼装——**不要求按序到达**。
- 非末片长度必须是 8 的倍数,否则向下截断;截断后 `CHECKSUM_COMPLETE`/`CHECKSUM_PARTIAL` 的校验和不再对应实际长度,降级为 `CHECKSUM_NONE`(`CHECKSUM_UNNECESSARY` 由网卡保证,不受影响,予以保留)。
- 拼装前暂时把 `skb->_skb_refdst` 清零并在返回后恢复:重组过程中这个 skb 会被 `skb_clone()`/`skb_morph()`,而 `skb_release_head_state()`(`net/core/skbuff.c:1170`)会随之 `skb_dst_drop()`;清零可避免路由引用在变形中被释放或多减,恢复后重组头仍带着进入 `ip_defrag()` 时的路由继续走 LOCAL_IN 钩子。

### 4.8 `net/ipv6/ip6_input.c:403(ip6_protocol_deliver_rcu)` 的扩展头循环

```c
resubmit:
	nhoff = IP6CB(skb)->nhoff;
	if (!have_final) {
		if (!pskb_pull(skb, skb_transport_offset(skb)))
			goto discard;
		nexthdr = skb_network_header(skb)[nhoff];
	}
resubmit_final:
	raw = raw6_local_deliver(skb, nexthdr);
	ipprot = rcu_dereference(inet6_protos[nexthdr]);
	if (ipprot) {
		/* idev = ip6_dst_idev(skb_dst(skb));FINAL 协议的组播检查、skb_postpull_rcsum */
		if (!(ipprot->flags & INET6_PROTO_NOPOLICY)) {
			if (!xfrm6_policy_check(NULL, XFRM_POLICY_IN, skb)) { /* ... */ }
			nf_reset_ct(skb);
		}
		ret = INDIRECT_CALL_2(ipprot->handler, tcp_v6_rcv, udpv6_rcv, skb);
		if (ret > 0) {
			if (ipprot->flags & INET6_PROTO_FINAL) {
				nexthdr = ret;          /* UDP 封装:返回值即内层协议号 */
				goto resubmit_final;
			} else {
				if (unlikely(exthdr_cnt++ >= IP6_MAX_EXT_HDRS_CNT))
					goto discard;
				goto resubmit;            /* 扩展头:继续读下一个 nexthdr */
			}
		} else if (ret == 0) {
			__IP6_INC_STATS(net, idev, IPSTATS_MIB_INDELIVERS);
		}
	} else { /* 无 handler 且无 RAW → ICMPV6_PARAMPROB/ICMPV6_UNK_NEXTHDR */
```

- 与 IPv4 的"负返回值重新分派"不同,IPv6 用**正返回值**表示继续:扩展头 handler 改好 `IP6CB->nhoff` 后返回 1;FINAL 协议的正返回值被解释为新的 nexthdr。
- `pskb_pull(skb, skb_transport_offset(skb))` 把刚处理完的那个头拉掉,使 `skb_network_header(skb)[nhoff]` 指向下一个头;每一轮 RAW socket 都有机会拿到克隆。
- `exthdr_cnt` 上限 12(`IP6_MAX_EXT_HDRS_CNT`,`include/net/ipv6.h:94`)防止超长头链耗尽 CPU。

### 4.9 `net/ipv6/reassembly.c:333(ipv6_frag_rcv)`:原子分片与队列查找

```c
	if (!(fhdr->frag_off & htons(IP6_OFFSET | IP6_MF))) {
		/* It is not a fragmented frame */
		skb->transport_header += sizeof(struct frag_hdr);
		__IP6_INC_STATS(net, idev, IPSTATS_MIB_REASMOKS);

		IP6CB(skb)->nhoff = (u8 *)fhdr - skb_network_header(skb);
		IP6CB(skb)->flags |= IP6SKB_FRAGMENTED;
		IP6CB(skb)->frag_max_size = ntohs(hdr->payload_len) +
					    sizeof(struct ipv6hdr);
		return 1;
	}
	/* ... 首片必须含完整上层头:ipv6frag_thdr_truncated() → ICMPV6_HDR_INCOMP ... */
	iif = skb->dev ? skb->dev->ifindex : 0;
	rcu_read_lock();
	fq = fq_find(net, fhdr->identification, hdr, iif);
	if (fq) {
		u32 prob_offset = 0;
		int ret, refs = 0;

		spin_lock(&fq->q.lock);
		fq->iif = iif;
		ret = ip6_frag_queue(net, fq, skb, fhdr, IP6CB(skb)->nhoff,
				     &prob_offset, &refs, idev);
		spin_unlock(&fq->q.lock);
```

- 发送端在 IPv6 里可以预先插一个**空的分片头**(offset 0、无 MF)只为携带分片 ID(RFC 8200 §4.5)。这种"原子分片"不需重组,只需跳过分片头、记下 `frag_max_size`(供出口分片封顶),返回 1 让 `ip6_protocol_deliver_rcu()` 继续处理上层。
- 与 IPv4 的 `ip_find()` 总是带 `vif` 不同,`fq_find()` 对非组播/非链路本地目的把 `iif` 置 0,所以普通单播的分片可以跨接口重组;`prob_offset` 让 `ipv6_frag_rcv()` 在首片上层头被截断时精确指出出错字节。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `CONFIG_INET` | IPv4 协议栈 | `net/ipv4/` 整体 |
| `CONFIG_IPV6` | IPv6 协议栈 | `net/ipv6/` 整体;`CONFIG_IPV6_SIT`/`CONFIG_NET_IPIP` 为 IPv6-in-IPv4 / IPv4-in-IPv4 隧道(通过 `inet_protos[]` 的负返回值重新分派) |
| `CONFIG_IP_MULTICAST` | 组播发送/IGMP | `ip_mc_output()`、`in_device` 组播字段 |
| `CONFIG_IP_ADVANCED_ROUTER` | 打开路由相关子选项 | `net/ipv4/Kconfig` |
| `CONFIG_IP_MULTIPLE_TABLES` | 策略路由(多张 FIB 表) | `fib4_has_custom_rules()` 为真时关闭路由 hint |
| `CONFIG_IP_ROUTE_MULTIPATH` | 多路径路由 | `IPSKB_MULTIPATH`,同样关闭 hint |
| `CONFIG_IP_ROUTE_VERBOSE` | 记录 martian destination 等详细日志 | `net/ipv4/route.c:2519` 附近的 `net_warn_ratelimited` |
| `CONFIG_IP_ROUTE_CLASSID` | 按 tclassid 统计流量 | `ip_rcv_finish_core()` 中 `ip_rt_acct` 计数 |
| `CONFIG_IP_PNP` | 启动时由 DHCP/BOOTP/RARP 配 IP | `ip_auto_config()` |
| `CONFIG_IP_MROUTE` / `CONFIG_IP_MROUTE_MULTIPLE_TABLES` | 组播路由 | `ip_mc_output()` 的回环判断、`ip_mroute_setsockopt()` |
| `CONFIG_SYSCTL` | sysctl 支持 | `ipfrag_*`、`net.ipv4.conf.*` |
| `CONFIG_XFRM` | IPsec | `xfrm4_policy_check()`、`xfrm4_route_forward()` |
| `CONFIG_NETLABEL` | CIPSO 选项 | `IPOPT_CIPSO` 校验 |
| `CONFIG_NET_L3_MASTER_DEV` | VRF | `l3mdev_ip_rcv()`、`raw_l3mdev_accept` |

### 5.2 sysctl

| sysctl | 位置 | 作用 |
| ------ | ---- | ---- |
| `net.ipv4.ip_forward` | `net/ipv4/devinet.c:2799` | 全局转发开关,写时同步所有设备并禁 LRO(§3.10) |
| `net.ipv4.conf.{all,default,<dev>}.forwarding` | `devinet_sysctl` | 每设备转发开关,FIB 查找据此决定是否给 `RTN_UNICAST` |
| `…accept_redirects` / `send_redirects` / `secure_redirects` / `shared_media` | `devinet_sysctl` | 接收/发送 ICMP 重定向 |
| `…rp_filter` | `devinet_sysctl` | 反向路径过滤,在 `fib_validate_source()` 中生效(07) |
| `…accept_source_route` | `devinet_sysctl` | `IN_DEV_SOURCE_ROUTE()`,关闭时丢弃带 LSRR/SSRR 的包 |
| `…route_localnet` / `accept_local` / `bootp_relay` / `log_martians` / `ignore_routes_with_linkdown` / `drop_unicast_in_l2_multicast` / `drop_gratuitous_arp` / `promote_secondaries` / `mc_forwarding` / `bc_forwarding` | `devinet_sysctl` | 见各自名字;`log_martians` 影响源路由丢弃日志 |
| `…arp_*` / `proxy_arp` | `devinet_sysctl` | 邻居子系统(见 [08-net-neighbour.md](./08-net-neighbour.md)) |
| `net.ipv4.ip_forward_use_pmtu` | `net/ipv4/sysctl_net_ipv4.c:851` | 为 1 时转发路径也采用路由缓存的 PMTU(`ip_dst_mtu_maybe_forward()`) |
| `net.ipv4.ip_forward_update_priority` | `net/ipv4/sysctl_net_ipv4.c:858` | 为 1 时 `ip_forward()` 把 `skb->priority` 设为 `rt_tos2priority(tos)` |
| `net.ipv4.ip_default_ttl` / `ip_no_pmtu_disc` | `net/ipv4/sysctl_net_ipv4.c` | 默认 TTL;PMTU 发现模式(0/1/2/3) |
| `net.ipv4.route.min_pmtu` | `net/ipv4/route.c:3634` | `ipv4_update_pmtu()` 接受的最小 PMTU(默认 552),防止伪造的 ICMP FRAG_NEEDED 把 MTU 压到极小 |
| `net.ipv4.ip_local_port_range` / `ip_local_reserved_ports` / `ip_local_port_step_width` | `net/ipv4/sysctl_net_ipv4.c:823` 起 | 自动绑定端口范围、保留位图、哈希步长 |
| `net.ipv4.ip_nonlocal_bind` / `ip_autobind_reuse` / `ip_dynaddr` | `net/ipv4/sysctl_net_ipv4.c` | 允许绑定非本机地址;`bind 0` 复用;动态地址时 `connect()` 重查源地址 |
| `net.ipv4.ip_early_demux` / `tcp_early_demux` / `udp_early_demux` | `net/ipv4/sysctl_net_ipv4.c:784` 起 | `ip_rcv_finish_core()`/`ip6_rcv_finish_core()` 的 early demux 开关 |
| `net.ipv4.icmp_echo_ignore_all` / `icmp_echo_ignore_broadcasts` / `icmp_echo_enable_probe` | `net/ipv4/sysctl_net_ipv4.c:639` 起 | 是否响应 echo / 广播 echo / RFC 8335 PROBE |
| `net.ipv4.icmp_ignore_bogus_error_responses` / `icmp_errors_use_inbound_ifaddr` / `icmp_errors_extension_mask` | `net/ipv4/sysctl_net_ipv4.c` | 丢弃对广播的 bogus 差错;差错源地址用入接口地址;RFC 4884 扩展对象掩码 |
| `net.ipv4.icmp_ratelimit` / `icmp_ratemask` | `net/ipv4/sysctl_net_ipv4.c:693` | 每对端限速间隔;哪些类型参与限速(默认 3/4/11/12) |
| `net.ipv4.icmp_msgs_per_sec` / `icmp_msgs_burst` | `net/ipv4/sysctl_net_ipv4.c:707` | 全局令牌桶速率与桶深 |
| `net.ipv4.ipfrag_high_thresh` / `ipfrag_low_thresh` / `ipfrag_time` / `ipfrag_max_dist` | `net/ipv4/ip_fragment.c:556` 起 | 重组内存上限/下限(默认 4MB/3MB)、超时(30s)、ID 距离(64) |
| `net.ipv6.conf.*.*` | `net/ipv6/addrconf.c` | IPv6 每设备配置,含 `forwarding`、`disable_ipv6`、`drop_unicast_in_l2_multicast`、`max_hbh_opts_*` |
| `net.ipv6.ip6frag_high_thresh` / `ip6frag_low_thresh` / `ip6frag_time` | `net/ipv6/reassembly.c:427` | IPv6 重组阈值(默认 4MB/3MB/60s) |

### 5.3 `/proc` 与统计

| 路径 | 内容 |
| ---- | ---- |
| `/proc/net/snmp` | `Ip:` 行即 `IPSTATS_MIB_*`(`InReceives`/`InHdrErrors`/`ForwDatagrams`/`ReasmOKs`/`FragCreates`…),`Icmp:` 行含 `InTypeN`/`OutTypeN` |
| `/proc/net/netstat` | `IpExt:`(ECN 计数、`InMcastPkts`、`InNoRoutes` 等)与 `IcmpExt:`(RFC 4884 扩展) |
| `/proc/net/sockstat` | TCP/UDP/RAW socket 数与 skb 内存(`sockstat_seq_show`,`net/ipv4/proc.c:51`) |
| `/proc/net/dev_snmp6/<dev>` | 每设备 IPv6 `Ip6InReceives` 等(`snmp6_dev_seq_show`,`net/ipv6/proc.c:221`) |

丢包原因(`SKB_DROP_REASON_*`,如 `IP_INHDR`、`IP_CSUM`、`PKT_TOO_SMALL`、`IP_RPFILTER`、`UNICAST_IN_L2_MULTICAST`)由 drop 监控导出,见 [03-net-tx-rx.md](./03-net-tx-rx.md)。

## 6. 与其他模块的交互

- **收包入口**:NAPI/GRO 批量收包后 `__netif_receive_skb_list_core()` 调 `ip_packet_type.list_func = ip_list_rcv()`(`net/ipv4/af_inet.c:1878`);GRO 聚合/分段回调在 `ip_packet_offload`(`inet_gro_receive`/`inet_gso_segment`,`net/ipv4/af_inet.c:1864`)。见 [03-net-tx-rx.md](./03-net-tx-rx.md)、[02-net-device.md](./02-net-device.md)、[../interrupt/08-softirq.md](../interrupt/08-softirq.md)。
- **路由/FIB**:`ip_route_input_noref()`、`ip_route_output_flow()`、`dst_input()`/`dst_output()`、`ip_rt_send_redirect()`、`fib_validate_source()` 见 [07-net-route.md](./07-net-route.md)。
- **邻居/ARP**:`ip_finish_output2()` → `ip_neigh_for_gw()` → `neigh_output()`;`in_device->arp_parms` 与 `arp_*` sysctl 见 [08-net-neighbour.md](./08-net-neighbour.md)。
- **netfilter**:五个钩子 `NF_INET_PRE_ROUTING`/`LOCAL_IN`/`FORWARD`/`LOCAL_OUT`/`POST_ROUTING`(`include/uapi/linux/netfilter.h:43`)的语义、`NF_HOOK()` 返回值约定、conntrack 对 `ip_defrag()` 的使用见 [13-net-netfilter.md](./13-net-netfilter.md)。
- **传输层**:TCP 的 `tcp_v4_rcv`/`tcp_v4_err`/`ip_queue_xmit` 见 [09-net-tcp.md](./09-net-tcp.md);UDP/RAW/ping 对 cork 机制的使用见 [11-net-udp.md](./11-net-udp.md)。
- **socket 层**:各协议 `proto_ops` 的 `setsockopt` 回调(`tcp_setsockopt`/`udp_setsockopt`/`raw_setsockopt`,ping 直接挂 `ip_setsockopt`)在 `level == SOL_IP` 时转入 `ip_setsockopt()`/`ip_getsockopt()`;`IPCB`/`skb->cb` 布局见 [04-net-socket.md](./04-net-socket.md) 与 [01-net-skbuff.md](./01-net-skbuff.md)。
- **netlink**:`inet_rtm_newaddr()`/`inet_rtm_deladdr()`/`inet_netconf_*` 见 [05-net-netlink.md](./05-net-netlink.md)。
- **设备模型**:`inetdev_event()` 通过 `register_netdevice_notifier()` 订阅设备事件,地址变更经 `inetaddr_chain` 通知 FIB;设备 up/down 见 [02-net-device.md](./02-net-device.md) 与 [../driver/23-driver-model.md](../driver/23-driver-model.md)。
- **IGMP/多播路由**:`ip_mc_init_dev()`/`ip_mc_up()`/`ip_mc_destroy_dev()`、`IP_ADD_MEMBERSHIP` 等选项、`ip_mr_input()` 只在本文提及,详见 [11-net-udp.md](./11-net-udp.md)。
- **隧道与 IPsec**:IPIP/GRE/SIT 解封装后经 `ip_protocol_deliver_rcu()` 的 `resubmit` 重新分派,`xfrm4_policy_check()`/`xfrm4_route_forward()` 只在本文提及,不展开。
- **整体定位**:[00-net-overview.md](./00-net-overview.md)。

## 7. 参考资料

- `Documentation/networking/ip-sysctl.rst` —— `net.ipv4.*` 全部 sysctl 的权威说明(含 `ip_no_pmtu_disc` 各值含义)
- `Documentation/networking/snmp_counter.rst` —— `/proc/net/snmp` 与 `/proc/net/netstat` 中每个计数器的含义与增长点
- `Documentation/networking/ipv6.rst` —— IPv6 sysctl 与操作说明
- `Documentation/networking/ip_dynaddr.rst` —— `ip_dynaddr` 的行为
- `Documentation/networking/proc_net_tcp.rst` —— `/proc/net/tcp` 字段(含 `IPCB`/`IP_PKTINFO` 相关的接口索引)
- `Documentation/networking/pktgen.rst` —— 用 pktgen 压测 IP 层的脚本与参数
- 相关文档:
  - [00-net-overview.md](./00-net-overview.md) —— 协议栈整体架构
  - [03-net-tx-rx.md](./03-net-tx-rx.md) —— `ip_rcv` 的上游与 `ip_finish_output2` 的下游
  - [07-net-route.md](./07-net-route.md) —— 路由查找、FIB、`rtable`
  - [08-net-neighbour.md](./08-net-neighbour.md) —— `neigh_output()`、ARP、NDISC
  - [13-net-netfilter.md](./13-net-netfilter.md) —— 五个 IPv4 钩子
  - [11-net-udp.md](./11-net-udp.md) —— cork 机制的典型用户
  - [../interrupt/08-softirq.md](../interrupt/08-softirq.md) —— IP 层运行所在的软中断上下文
