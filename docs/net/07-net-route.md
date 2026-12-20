# 07 路由与 FIB

> **对应源码**:`net/ipv4/route.c`、`net/ipv4/fib_frontend.c`、`net/ipv4/fib_trie.c`、`net/ipv4/fib_semantics.c`、`net/ipv4/nexthop.c`、`net/ipv4/fib_rules.c`、`net/ipv4/fib_notifier.c`、`net/ipv4/fib_lookup.h`、`net/core/fib_rules.c`、`net/core/fib_notifier.c`、`net/core/dst.c`、`net/core/dst_cache.c`、`include/net/route.h`、`include/net/ip_fib.h`、`include/net/nexthop.h`、`include/net/fib_rules.h`、`include/net/dst.h`、`include/net/dst_ops.h`、`include/net/dst_cache.h`、`include/net/flow.h`、`net/ipv6/route.c`、`net/ipv6/ip6_fib.c`、`net/ipv6/fib6_rules.c`、`include/net/ip6_fib.h`
> **内核版本**:v7.3.9

## 1. 概述

路由子系统要回答两个问题:**"这个目的地址该从哪个设备、经哪个网关发出去"(输出方向)**,以及 **"这个刚收到的包是交给本机、转发还是丢弃(输入方向)"**。前者由 FIB(Forwarding Information Base,转发信息库)提供"控制面"答案 —— 一张由用户态 `ip route` 配置、以 LC-trie 组织的前缀表;后者在查表结果之上生成一个**路由对象**(`struct rtable` / `struct rt6_info`,内嵌 `struct dst_entry`),挂在 `skb->_skb_refdst` 上,供 IP 输出、邻居解析、netfilter、TCP/UDP 读取 `dst->dev`、MTU、`input`/`output` 回调。

本篇的入口有三类:

1. **输出查找**:`ip_route_output_flow()`(`net/ipv4/route.c:2976`),被 TCP 的 `ip_queue_xmit()`、UDP 的 `__ip4_datagram_connect()`/`udp_sendmsg()` 路径、ping 等调用;它把 `flowi4` 交给 `fib_lookup()`,再把 `fib_result` 变成 `rtable`。
2. **输入查找**:`ip_route_input_noref()`(`net/ipv4/route.c:2593`),由 `ip_rcv_finish()` 在 `ip_rcv()` 之后调用;它根据 `fib_result` 的 `type` 决定 `dst.input` 是 `ip_local_deliver` 还是 `ip_forward`。
3. **配置入口**:`inet_rtm_newroute` / `inet_rtm_delroute` / `inet_dump_fib`(`net/ipv4/fib_frontend.c`)与 `inet_rtm_getroute`(`net/ipv4/route.c`),把 `RTM_*ROUTE` netlink 消息翻译成 `fib_config`,交给 `fib_semantics.c` 创建 `fib_info`、`fib_trie.c` 插入 trie。

与很多教材不同,**v7.3.9 的 IPv4 没有全局路由缓存**(3.6 内核已移除 `rt_hash_table`),也没有通用 `dst` 垃圾回收(`net/core/dst.c` 里已无 `dst_gc_task`)。取而代之的是**挂在下一跳对象上的缓存**:每个 `fib_nh_common` 持有一个输入方向的 `nhc_rth_input` 和每 CPU 的 `nhc_pcpu_rth_output`,PMTU/ICMP 重定向产生的"例外"则记录在 `fib_nh_exception`(fnhe)中。因此本篇把 "FIB 查找 → 下一跳缓存 → dst 生命周期" 作为主线,并把 IPv6(`ip6_pol_route()`、`rt6_info`、`fib6_info`)作为对照放在 §3.11。

```mermaid
flowchart TD
    subgraph DATA["数据面(每次发包/收包)"]
        SK["socket / 传输层<br/>ip_queue_xmit · udp_sendmsg"]
        OUT["ip_route_output_flow()<br/>net/ipv4/route.c:2976"]
        IN["ip_rcv_finish() → ip_route_input_noref()<br/>net/ipv4/route.c:2593"]
        RT["struct rtable<br/>(dst_entry + rt_gw4/rt_pmtu ...)"]
        OUT --> LK
        IN --> LK
        LK["fib_lookup()<br/>include/net/ip_fib.h:374"]
        LK -->|"CONFIG_IP_MULTIPLE_TABLES<br/>且有自定义规则"| RULES["fib_rules_lookup()<br/>net/core/fib_rules.c:311"]
        RULES -->|"ops->action = fib4_rule_action"| TRIE
        LK -->|"无自定义规则:main → default"| TRIE["fib_table_lookup()<br/>net/ipv4/fib_trie.c:1421"]
        TRIE --> RES["struct fib_result<br/>fi / nhc / type / scope / prefixlen"]
        RES --> MK["__mkroute_output() / __mkroute_input()<br/>rt_dst_alloc() → rt_set_nexthop()"]
        MK --> RT
    end
    subgraph CTRL["控制面(配置,RTNL)"]
        NL["rtnetlink: RTM_NEWROUTE / RTM_DELROUTE<br/>inet_rtm_newroute()<br/>net/ipv4/fib_frontend.c:930"]
        CFG["rtm_to_fib_config()<br/>→ struct fib_config"]
        SEM["fib_create_info() / fib_nh_init() / fib_check_nh()<br/>net/ipv4/fib_semantics.c:1379"]
        INS["fib_table_insert()<br/>net/ipv4/fib_trie.c:1195"]
        NTF["call_fib_entry_notifiers()<br/>→ 驱动/交换芯片同步"]
        NL --> CFG --> SEM --> INS --> NTF
    end
    subgraph CACHE["下一跳缓存与例外"]
        NHC["fib_nh_common<br/>nhc_pcpu_rth_output / nhc_rth_input"]
        FNHE["fib_nh_exception<br/>fnhe_pmtu / fnhe_gw / fnhe_expires"]
        MK -. "rt_cache_route() / rt_bind_exception()" .-> NHC
        ICMP["ICMP Frag Needed / Redirect<br/>__ip_rt_update_pmtu() / __ip_do_redirect()"] --> FNHE
    end
    CTRL -. "fib_release_info() 置 fib_dead<br/>rt_cache_flush() 递增 rt_genid" .-> DATA
    CACHE -. "rt_cache_valid()" .-> MK
```

**读图要点**:

- 数据面的查找是**纯 RCU 读侧**(`rcu_read_lock()` 内完成),不取任何锁;控制面修改在 RTNL 下进行,用 RCU 发布新 `fib_alias`/`fib_info`,旧对象经 `kfree_rcu()` 回收。
- `fib_lookup()` 在 `include/net/ip_fib.h` 里是 inline,有两条路径:`net->ipv4.fib_has_custom_rules` 为真时走 `__fib_lookup()`(策略路由),否则直接查 `fib_main` 再查 `fib_default`。`rtable` 是"每流量"分配的 slab 对象,但**尽量复用**下一跳上的缓存:查到缓存且 `rt_cache_valid()` 就直接返回,不再分配。

## 2. 关键数据结构

### 2.1 查找键:`flowi` / `flowi4` / `flowi6`

| 结构/字段 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct flowi_common` | 协议无关的公共部分:`flowic_oif`/`flowic_iif`/`flowic_l3mdev`/`flowic_mark`/`flowic_dscp`/`flowic_scope`/`flowic_proto`/`flowic_flags`/`flowic_secid`/`flowic_uid`/`flowic_multipath_hash`/`flowic_tun_key` | `include/net/flow.h:31` |
| `struct flowi4` | `flowi_common` + `saddr`/`daddr`(必须相邻,与 IP 头同序)+ `union flowi_uli`(端口/ICMP 类型/GRE key) | `include/net/flow.h:68(struct flowi4)` |
| `struct flowi6` / `struct flowi` | `flowi6`:`flowi_common` + `daddr`/`saddr`/`flowlabel` + `uli` + `mp_hash`;`flowi` 是 `u.ip4`/`u.ip6` 的 union,供 `fib_rules_lookup()` 等协议无关代码使用 | `include/net/flow.h:131`、`include/net/flow.h:157` |
| `flowi4_init_output()` | 输出路径的 `flowi4` 初始化模板 | `include/net/flow.h:96(flowi4_init_output)` |

**v7.x 与老文档的差异**:v7.3.9 中没有 `flowidn`(DECnet 早已删除);也没有 `flowi4_tos`,取而代之的是 `dscp_t flowi4_dscp`(`flowi4_init_output()` 用 `inet_dsfield_to_dscp(tos)` 转换,只保留 DSCP 6 位);`flowi4_multipath_hash` 存在,由调用方预置 multipath 哈希(为 0 时现算);没有 `flowi4_rule` 字段,LSM 相关只有 `flowi4_secid`(由 `security_sk_classify_flow()` 填)。

`flowi4_init_output()` 的字段顺序即其语义:`oif`/`mark`/`tos`/`scope`/`proto`/`flags` 来自 socket(`inet_sk_init_flowi4()` 从 `sk_bound_dev_if`、`sk_mark`、`inet_tos`、`SOCK_LOCALROUTE`、`sk_protocol` 取),`daddr`/`saddr`/`dport`/`sport` 来自报文,`uid` 来自 `sk_uid()`;`flowi4_l3mdev`、`flowi4_secid`、`flowi4_tun_key`、`flowi4_multipath_hash` 一律清零,由后续路径(`l3mdev_update_flow()`、LSM、隧道、`fib_multipath_hash()`)按需填充。

**为什么 `flowi4_iif = LOOPBACK_IFINDEX`**:输出方向的 `iif` 没有物理含义,但策略路由用 `iif == LOOPBACK_IFINDEX` 识别本机发出的流量(`fib_rule_requires_fldissect()` 据此决定是否解析 L4),所以统一填回环口的 ifindex。`flowic_flags` 的四个位 —— `FLOWI_FLAG_ANYSRC`(允许非本机源地址)、`FLOWI_FLAG_KNOWN_NH`(已知邻居,跳过网关解析)、`FLOWI_FLAG_L3MDEV_OIF`、`FLOWI_FLAG_ANY_SPORT` —— 都直接影响后面 `__mkroute_output()` 的缓存决策。

### 2.2 查找结果:`fib_result` 与 `fib6_result`

`include/net/ip_fib.h:173(struct fib_result)`:

```c
struct fib_result {
	__be32			prefix;		/* 命中的前缀(主机序倒回网络序) */
	unsigned char		prefixlen;	/* 前缀长度 */
	unsigned char		nh_sel;		/* 多路径选中的下一跳序号 */
	unsigned char		type;		/* RTN_UNICAST/RTN_LOCAL/RTN_BROADCAST... */
	unsigned char		scope;		/* 作用域,来自 fib_info->fib_scope */
	u32			tclassid;	/* CONFIG_IP_ROUTE_CLASSID:规则/路由的 tag */
	dscp_t			dscp;		/* 匹配别名上的 DSCP */
	struct fib_nh_common	*nhc;		/* 选中的下一跳( legacy multipath 或 nexthop 对象) */
	struct fib_info		*fi;		/* 共享的路由信息 */
	struct fib_table	*table;		/* 命中的表,RTM_F_LOOKUP_TABLE 用 */
	struct hlist_head	*fa_head;	/* 指向 trie 叶子的别名链,供 fib_select_default() 二次扫描 */
};
```

要点:

- `fi`/`nhc` 是 **RCU 借用指针**,不加引用计数 —— 查找路径设置 `FIB_LOOKUP_NOREF`,调用方必须在同一个 `rcu_read_lock()` 区间内把需要的信息拷贝进 `rtable`。`fib_result_assign()`(`net/ipv4/fib_lookup.h:50`)的注释直言 "we used to play games with refcounts, but we now use RCU"。
- v7.3.9 的字段是 `table`(早期内核叫 `t`)、`nhc`(`fib_nh_common *`,兼容 IPv6 网关的 `fib_nh`),没有 `fa_scope`/`fa_tos`;`fib_props[fa->fa_type].error` 把"路由类型"映射成错误码:`RTN_BLACKHOLE → -EINVAL`,`RTN_UNREACHABLE → -EHOSTUNREACH`,`RTN_PROHIBIT → -EACCES`,`RTN_THROW → -EAGAIN`(`net/ipv4/fib_semantics.c:88` 的 `fib_props` 表,类型定义在 `net/ipv4/fib_lookup.h:58(struct fib_prop)`)。`-EAGAIN` 在 `fib_lookup()` 中表示"这张表没命中,换下一张",到最外层转成 `-ENETUNREACH`。

IPv6 对应物是 `include/net/ip6_fib.h:222(struct fib6_result)`:`nh`(`fib6_nh *`)、`f6i`(`fib6_info *`)、`fib6_flags`、`fib6_type`、`rt6`(规则路径里承载结果 `rt6_info`)。差别在于 IPv6 的 `fib6_info` 只带**一个** `fib6_nh`,多路径是"多条同 metric 的 `fib6_info` 以 `fib6_siblings` 链表并列",而 IPv4 的 `fib_info` 内嵌 `fib_nh[]` 数组。

### 2.3 路由对象:`rtable` / `rt6_info` 与 `dst_entry`

`include/net/route.h:57(struct rtable)`:

```c
struct rtable {
	struct dst_entry	dst;		/* 必须是第一个成员,dst_rtable() 用 container_of 还原 */

	int			rt_genid;	/* 创建时的 net->ipv4.rt_genid 快照 */
	unsigned int		rt_flags;	/* RTCF_LOCAL/BROADCAST/MULTICAST/REDIRECTED/NOTIFY */
	__u16			rt_type;	/* RTN_* */
	__u8			rt_is_input;	/* 1 = 输入路由 */
	__u8			rt_uses_gateway;	/* 下一跳是网关而非直连 */
	int			rt_iif;		/* 原始请求的 oif(输出)/ 入口 ifindex */

	u8			rt_gw_family;	/* 0 / AF_INET / AF_INET6 */
	union {
		__be32		rt_gw4;		/* 网关 IPv4 */
		struct in6_addr	rt_gw6;		/* 网关 IPv6(6in4 场景) */
	};
	u32			rt_mtu_locked:1,	/* PMTU 被锁定(低于 min_pmtu) */
				rt_pmtu:31;	/* 来自 fnhe 的 PMTU */
};
```

- **`rt_gw4`/`rt_gw6` 确实是 union**,由 `rt_gw_family` 判别;`rt_nexthop()`(`include/net/route.h:101`)在无网关时退回 `daddr`。邻居子系统用 `rt_gw4` 作为 ARP 查找键。
- 早期内核的 `rt_dst`/`rt_src` 已不存在,源/目的地址直接从 `ip_hdr(skb)` 取;`rt_gw4 == 0` 在 `rt_set_nexthop()` 里被当作"未设置网关"的哨兵。
- `dst_entry`(`include/net/dst.h:26(struct dst_entry)`)核心字段:`dev`/`ops`、`_metrics`(低位带 `DST_METRICS_READ_ONLY`/`REFCOUNTED` 标志的 `struct dst_metrics *`)、`expires`、`input`/`output` 回调、`flags`、`obsolete`、`__rcuref`(引用计数,**必须独占缓存行**)、`__use`/`lastuse`、`error`、`tclassid`、`lwtstate`、`rt_uncached`/`rt_uncached_list`(未缓存 `rtable` 的链表,供 `rt_flush_dev()` 扫描)。`struct dst_ops`(`include/net/dst_ops.h:15(struct dst_ops)`)是协议回调表:`gc`/`check`/`mtu`/`default_advmss`/`cow_metrics`/`destroy`/`ifdown`/`negative_advice`/`link_failure`/`update_pmtu`/`redirect`/`local_out`/`neigh_lookup`/`confirm_neigh`。IPv4 的实例是 `net/ipv4/route.c:154(ipv4_dst_ops)`,**没有 `.gc`**;IPv6 的 `ip6_dst_ops_template`(`net/ipv6/route.c:272`)有 `.gc = ip6_dst_gc`。

IPv6 的 `struct rt6_info`(`include/net/ip6_fib.h:207(struct rt6_info)`)同样以 `dst_entry dst` 开头,但多了一个 **`struct fib6_info __rcu *from`** 指针 —— `rt6_info` 是 `fib6_info` 的"实例化副本",路由属性(网关、flags、metrics)通过 `rt6_set_from()`(`net/ipv6/route.c:1195`)从 `from` 拷贝,并持有 `from` 的引用(`fib6_info_hold_safe()`)。

### 2.4 FIB 条目:`fib_info` / `fib_nh_common` / `fib_nh` / `fib_alias`

| 结构 | 作用 | 关键字段 | 定义位置 |
| ---- | ---- | -------- | -------- |
| `fib_info` | 一条"路由"的共享信息,可被多个 `fib_alias` 引用 | `fib_net`、`fib_treeref`(trie 引用)/`fib_clntref`(缓存引用)、`fib_flags`(`RTNH_F_DEAD`/`LINKDOWN`)、`fib_dead`、`fib_protocol`、`fib_scope`、`fib_type`、`fib_prefsrc`、`fib_tb_id`、`fib_priority`、`fib_metrics`、`fib_nhs`、`nh`(指向 `nexthop` 对象时非 NULL)、`fib_nh[]` 柔性数组 | `include/net/ip_fib.h:136(struct fib_info)` |
| `fib_nh_common` | 协议无关的下一跳,IPv4/IPv6 共用 | `nhc_dev`、`nhc_oif`、`nhc_scope`、`nhc_family`、`nhc_gw_family`、`nhc_flags`(`RTNH_F_DEAD`/`LINKDOWN`/`OFFLOAD`/`TRAP`)、`nhc_lwtstate`、`nhc_gw`(v4/v6 union)、`nhc_weight`、`nhc_upper_bound`、`nhc_pcpu_rth_output`、`nhc_rth_input`、`nhc_exceptions` | `include/net/ip_fib.h:83(struct fib_nh_common)` |
| `fib_nh` | `fib_nh_common` + IPv4 专有:挂在 `net_device->fib_nh_head` 哈希上的 `nh_hash`、回指 `nh_parent`、`nh_tclassid`、`nh_saddr`/`nh_saddr_genid`(缓源地址) | — | `include/net/ip_fib.h:107(struct fib_nh)` |
| `fib_alias` | trie 叶子上的一个"别名":前缀长度 + DSCP + 表号 + 类型 + 指向 `fib_info` | `fa_list`、`fa_info`、`fa_dscp`、`fa_type`、`fa_state`(`FA_S_ACCESSED`)、`fa_slen`(= 32 − prefixlen)、`tb_id`、`fa_default`、`offload`/`trap`/`offload_failed` | `net/ipv4/fib_lookup.h:11(struct fib_alias)` |
| `nexthop` | 用户可见的独立"下一跳对象",可被多条 `fib_info` 共享 | 见 §2.6 | `include/net/nexthop.h:144(struct nexthop)` |

**为什么拆成 `fib_info` + `fib_alias` 两层**:同一个下一跳(例如 `via 10.0.0.1 dev eth0`)可以服务多个不同前缀,`fib_info` 用 `fib_info_hash` 去重后共享;`fib_alias` 只记录"某前缀 + 某 DSCP + 某表"指向哪个 `fib_info`,删除时只需 `fib_release_info()` 递减 `fib_treeref`。`fib_info` 内部的 `fib_nh[]` 是 `__counted_by(fib_nhs)` 的柔性数组,单路径 `fib_nhs == 1`;使用 `nexthop` 对象时 `fib_nhs == 0`、`fi->nh != NULL`,所有下一跳信息来自 `nexthop` 对象(`fib_info_nhc()` 对两种情况做了统一,`include/net/nexthop.h:491(fib_info_nhc)`)。

`fib_metrics` 是 `struct dst_metrics`(`include/net/dst.h:100(struct dst_metrics)`)—— `u32 metrics[RTAX_MAX]` + `refcnt`。`fib_info` 的宏 `fib_mtu`/`fib_window`/`fib_rtt`/`fib_advmss` 是对 `RTAX_*` 下标的别名。`rtable` 通过 `ip_dst_init_metrics()`(`include/net/ip.h:543`)直接**共享**这组 metrics(置 `DST_METRICS_READ_ONLY | DST_METRICS_REFCOUNTED`),只有写路径 `dst_metrics_write_ptr()` 才经 `cow_metrics()` 拷贝。

### 2.5 容器:IPv4 `fib_table`/`trie`/`key_vector` 与 IPv6 `fib6_table`/`fib6_node`

**IPv4**(`net/ipv4/fib_trie.c`):

| 结构 | 字段 | 说明 |
| ---- | ---- | ---- |
| `struct fib_table`(`include/net/ip_fib.h:257(struct fib_table)`) | `tb_hlist`、`tb_id`、`tb_num_default`、`tb_data`、`__data[]` | 挂在 `net->ipv4.fib_table_hash[]`;`tb_data` 指向紧跟其后的 `struct trie`(或别名表的 `__data`,实现 local 表与 main 表合并) |
| `struct trie`(`net/ipv4/fib_trie.c:168`) | `kv[1]` | 只有一个根 `key_vector` |
| `struct key_vector`(`net/ipv4/fib_trie.c:122(struct key_vector)`) | `key`、`pos`、`bits`、`slen`,union `{ leaf; tnode[] }` | trie 的节点:`bits == 0` 为叶子(`IS_LEAF`),`leaf` 是 `fib_alias` 链;`bits > 0` 为内部节点,`tnode[]` 是 `2^bits` 个子指针;`slen` 是"本子树中最大的 `fa_slen`",用于回溯剪枝 |
| `struct tnode`(`net/ipv4/fib_trie.c:135`) | `rcu`、`empty_children`、`full_children`、`parent`、`kv[1]` | 内部节点的"外壳",`key_vector` 是其第一个元素,`tn_info()` 用 `container_of` 还原 |
| `fib_props[]` | `error`、`scope` | 见 §2.2 |

**v7.x 与老文档的差异**:字段名是 `key`/`pos`/`bits`/`slen`/`leaf`/`tnode`,不是 `tn_key`/`tn_bits`/`tn_children`/`tn_info`;`fib_alias` 在 `net/ipv4/fib_lookup.h`,字段是 `fa_dscp`/`tb_id`,没有 `fa_tos`/`fa_scope`/`fa_flags`。`fib_table_dump`/`fib_table_flush`/`fib_table_insert`/`fib_table_delete`/`fib_table_lookup` 全部在 `fib_trie.c`。

**IPv6**(`include/net/ip6_fib.h`)是一棵**按位区分的二叉树**,而不是 LC-trie:

| 结构 | 关键字段 | 位置 |
| ---- | -------- | ---- |
| `struct fib6_table` | `tb6_id`、`tb6_lock`、`tb6_root`、`tb6_gc_hlist`、`RT6_TABLE_HAS_DFLT_ROUTER` | `include/net/ip6_fib.h:391(struct fib6_table)` |
| `struct fib6_node` | `parent`/`left`/`right`(`CONFIG_IPV6_SUBTREES` 时多 `subtree`)、`leaf`、`fn_bit`、`fn_flags`(`RTN_ROOT`/`RTN_RTINFO`/`RTN_TL_ROOT`)、`fn_sernum`、`rr_ptr` | `include/net/ip6_fib.h:67(struct fib6_node)` |
| `struct fib6_info` | `fib6_table`、`fib6_next`、`fib6_node`、`fib6_siblings`/`nh_list`、`fib6_nsiblings`、`fib6_ref`、`expires`、`fib6_metrics`、`fib6_dst`/`fib6_src`/`fib6_prefsrc`(`rt6key`)、`fib6_flags`、`fib6_metric`、`nh`、`fib6_nh[]` | `include/net/ip6_fib.h:158(struct fib6_info)` |
| `struct fib6_nh` | `fib_nh_common` + `rt6i_pcpu`(每 CPU 缓存)+ `rt6i_exception_bucket` | `include/net/ip6_fib.h:147(struct fib6_nh)` |

一个 `fib6_node` 对应一个前缀长度 `fn_bit`,其 `leaf` 链上挂着所有前缀恰为 `fn_bit` 位、且沿该位路径落到此节点的 `fib6_info`;左右子树分别对应下一位取 0/1。IPv6 的每 CPU 路由缓存和例外缓存挂在 `fib6_nh` 上(对应 IPv4 的 `nhc_pcpu_rth_output`/`nhc_exceptions`),例外桶是 `FIB6_EXCEPTION_BUCKET_SIZE = 1024` 的哈希表(`struct rt6_exception`,保存完整的 `rt6_info`,而不只是 PMTU/网关)。

### 2.6 nexthop 对象:`nexthop` / `nh_info` / `nh_group` / `nh_res_table`

| 结构 | 作用 | 关键字段 | 定义位置 |
| ---- | ---- | -------- | -------- |
| `struct nexthop` | 一个可共享、可引用的下一跳;单播下一跳或组 | `rb_node`(按 `id` 挂在 `net->nexthop.rb_root` 红黑树)、`fi_list`/`f6i_list`/`fdb_list`/`grp_list`(四类使用者)、`net`、`id`、`protocol`、`nh_flags`、`is_group`、`dead`、`lock`、`refcnt`,union `nh_info *` / `nh_group *` | `include/net/nexthop.h:144(struct nexthop)` |
| `struct nh_info` | 单个下一跳的实体 | `dev_hash`、`nh_parent`、`family`、`reject_nh`、`fdb_nh`、`dst_port`,union `fib_nhc`/`fib_nh`/`fib6_nh` | `include/net/nexthop.h:60(struct nh_info)` |
| `struct nh_group` | 下一跳组 | `spare`(替换用的备用组)、`num_nh`、`is_multipath`、`hash_threshold`、`resilient`、`fdb_nh`、`has_v4`、`hw_stats`、`res_table`、`nh_entries[]` | `include/net/nexthop.h:130(struct nh_group)` |
| `struct nh_grp_entry` | 组内成员 | `nh`、`stats`(percpu 包计数)、`weight`,union `hthr.upper_bound` / `res.{uw_nh_entry,count_buckets,wants_buckets}`,`nh_parent`、`packets_hw` | `include/net/nexthop.h:107(struct nh_grp_entry)` |
| `struct nh_res_table` / `struct nh_res_bucket` | resilient(弹性)组的桶表 | `nhg_id`、`upkeep_dw`(延时工作)、`idle_timer`/`unbalanced_timer`、`num_nh_buckets`、`nh_buckets[]`(每桶 `nh_entry`/`used_time`/`occupied`) | `include/net/nexthop.h:84`、`include/net/nexthop.h:76(struct nh_res_bucket)` |

**v7.x 核实结论**:v7.3.9 的 `nexthop` 没有 `nh_id`/`nh_net`/`nh_dev`/`nh_groups`/`nh_fg`/`nh_spare`/`nh_rhp_*` 这些字段 —— 它们是 5.x 早期版本或猜想的名字;`id`/`net`/`nh_flags` 才是真实字段,设备信息在 `nh_info.fib_nh`(`fib_nh_common.nhc_dev`)里。**resilient hashing 已存在**(`nh_res_table`、`nh_res_bucket`、`nexthop_select_path_res()`),`hash_threshold` 与 `resilient` 两种组互斥。`nexthop_is_multipath()`(`include/net/nexthop.h:309`)、`nexthop_cmp()`(`:277`)、`nexthop_get()`(`:266`)是 inline 快速判断/引用接口。

### 2.7 策略路由:`fib_rule` / `fib4_rule` / `fib_rules_ops` / `fib_lookup_arg`

| 结构 | 关键字段 | 定义位置 |
| ---- | -------- | -------- |
| `struct fib_rule` | `list`、`iifindex`/`oifindex`、`mark`/`mark_mask`、`flags`(`FIB_RULE_INVERT`/`UNRESOLVED`/`IIF_DETACHED`/`OIF_DETACHED`/`FIND_SADDR`)、`table`、`action`(`FR_ACT_TO_TBL`/`GOTO`/`NOP`/`BLACKHOLE`/`UNREACHABLE`/`PROHIBIT`)、`l3mdev`、`proto`、`ip_proto`、`target`、`tun_id`、`ctarget`、`fr_net`、`refcnt`、`pref`、`suppress_ifgroup`/`suppress_prefixlen`、`iifname`/`oifname`、`uid_range`、`sport_range`/`dport_range`/`sport_mask`/`dport_mask`、`iif_is_l3_master`/`oif_is_l3_master` | `include/net/fib_rules.h:20(struct fib_rule)` |
| `struct fib4_rule` | `common` + `dst_len`/`src_len`/`dscp`/`dscp_mask`/`dscp_full`/`src`/`srcmask`/`dst`/`dstmask`/`tclassid` | `net/ipv4/fib_rules.c:36(struct fib4_rule)` |
| `struct fib_rules_ops` | `family`、`list`、`rule_size`、`addr_size`、`unresolved_rules`、`nr_goto_rules`、`fib_rules_seq`,回调 `action`/`suppress`/`match`/`configure`/`delete`/`compare`/`fill`/`nlmsg_payload`/`flush_cache`/`need_rtnl`,`nlgroup`、`rules_list`、`owner`、`fro_net`、`lock` | `include/net/fib_rules.h:64(struct fib_rules_ops)` |
| `struct fib_lookup_arg` | `lookup_ptr`/`lookup_data`(IPv6 用)、`result`、`rule`、`table`、`flags`(`FIB_LOOKUP_NOREF`/`IGNORE_LINKSTATE`) | `include/net/fib_rules.h:53(struct fib_lookup_arg)` |

`fib_rules_ops` 是每个协议族(实际上每个 netns 一份)注册到 `net->rules_ops` 链表上的"规则实现";`fib_rules_lookup()` 只做通用匹配与遍历,协议相关部分通过 `INDIRECT_CALL_MT(ops->match, fib6_rule_match, fib4_rule_match, ...)` 间接调用,配合 `INDIRECT_CALLABLE_DECLARE` 把间接调用编译成带比较的直接跳转(性能考虑)。

### 2.8 异常缓存:`fib_nh_exception` 与 `fnhe_hash_bucket`

`include/net/ip_fib.h:61(struct fib_nh_exception)` 的字段分三组:**标识**(`fnhe_daddr` 例外的目的主机地址、`fnhe_genid` 创建/刷新时的 `net->fnhe_genid`、`fnhe_stamp` 最近使用时间);**学到的信息**(`fnhe_pmtu`、`fnhe_mtu_locked`、`fnhe_gw` 重定向后的新网关、`fnhe_expires` 过期时间);**缓存槽位**(`fnhe_rth_input`/`fnhe_rth_output` 该主机地址的输入/输出 `rtable`)。`fnhe_next` 串成单链,`rcu` 供 `kfree_rcu()`。

每个 `fib_nh_common` 懒分配一张 `FNHE_HASH_SIZE = 2048` 桶的哈希表 `nhc_exceptions`,按 `fnhe_hashfun(daddr)`(`siphash`)散列,每条链深度超过 `FNHE_RECLAIM_DEPTH = 5`(加随机抖动)时淘汰最旧。fnhe 的两个用途:**(1)** PMTU 发现和 ICMP 重定向需要"针对某个目的主机而非整个前缀"的信息,而 FIB 是按前缀组织的;**(2)** 把该主机地址对应的 `rtable` 缓存进来,下次直接复用。

### 2.9 `dst_cache`(隧道用的每 CPU 路由缓存)

`include/net/dst_cache.h:11(struct dst_cache)` 只有两个字段:`struct dst_cache_pcpu __percpu *cache` 与 `reset_ts`。每 CPU 项 `struct dst_cache_pcpu`(`net/core/dst_cache.c:17`)含 `refresh_ts`、`dst`、`bh_lock`(local_lock)、`cookie` 与源地址。它是**用户级缓存**(`CONFIG_DST_CACHE`,由 `NET_IP_TUNNEL`、`IPV6_SIT`、`VXLAN` 等选中),与 FIB 本身无关:隧道每次封装都要查一次路由,用它避免反复走 `ip_route_output_flow()`。见 §3.10。

## 3. 核心流程

### 3.1 两条查找路径的总览

```text
输出                                     输入
ip_route_output_flow() :2976             ip_rcv_finish() → ip_route_input_noref() :2593
 └ ip_route_output_key_hash() :2738        └ ip_route_input_rcu() :2540
    └ ip_route_output_key_hash_rcu() :2759    ├ 组播 → ip_route_input_mc() :1786(不查 FIB)
       ├ 源地址/oif/daddr=0 特判               └ ip_route_input_slow() :2307
       ├ fib_lookup() ──→ fib_result              ├ martian 检查 → flowi4 → fib_lookup()
       ├ RTN_LOCAL → lo/l3mdev                    ├ RTN_BROADCAST/LOCAL → local_input(缓存 nhc_rth_input)
       ├ fib_select_path() :2237                  └ RTN_UNICAST → ip_mkroute_input() :2213
       └ __mkroute_output() :2609                     └ __mkroute_input() :1856
          ├ find_exception / nhc_pcpu_rth_output         ├ fib_validate_source()(rp_filter)
          │   rt_cache_valid() → 直接返回               ├ find_exception / nhc_rth_input
          └ rt_dst_alloc() :1691 → rt_set_nexthop() :1632 └ rt_dst_alloc() → dst.input = ip_forward
               └ rt_cache_route() / rt_bind_exception()
```

两条路径的**公共骨架**相同:构造 `flowi4` → `fib_lookup()` 得到 `fib_result` → 在下一跳缓存里找可复用的 `rtable` → 没有就 `rt_dst_alloc()` + `rt_set_nexthop()` 并挂缓存。差别在于:输出路径多一步 `fib_select_path()`(选下一跳、选源地址),输入路径多一步 `fib_validate_source()`(rp_filter)和按 `type` 决定 `dst.input`。

### 3.2 输出路径:`ip_route_output_flow()` → `__mkroute_output()`

**第 1 步:`ip_route_output_flow()`**(`net/ipv4/route.c:2976`)只是壳:先调 `__ip_route_output_key()`(`include/net/route.h:172`)→ `ip_route_output_key_hash(net, flp, NULL)`,然后**仅当 `flp4->flowi4_proto != 0`** 时再过一遍 `xfrm_lookup_route()`,把策略 IPsec 的 `xfrm_dst` 叠在 `rtable` 之上。`proto == 0` 时跳过 xfrm —— 例如 `ip_route_output()`(`include/net/route.h:192`)这类只填地址不填协议号的便捷封装,以及大多数内核内部的路由查询。`sk` 参数在本函数内**没有用到**;socket 的 `sk_bound_dev_if`/`sk_mark`/tos 已经由调用方通过 `inet_sk_init_flowi4()`(`include/net/route.h:140`)或 `flowi4_init_output()` 填进 `flowi4` 了。

**第 2 步:`ip_route_output_key_hash()`**(`net/ipv4/route.c:2738`)把 `flowi4_iif` 设为 `LOOPBACK_IFINDEX`,在 `rcu_read_lock()` 下调用 `ip_route_output_key_hash_rcu()`(`net/ipv4/route.c:2759`)。`_rcu` 版本单独导出是给 `inet_rtm_getroute()`(`net/ipv4/route.c:3340`)用的 —— 它需要在同一个 RCU 区间里继续读 `res.table->tb_id`。

**第 3 步:`ip_route_output_key_hash_rcu()`** 的逻辑分支:

1. **源地址检查**:若 `saddr` 是组播/广播 → `-EINVAL`;若 `oif == 0` 且目的是组播/受限广播,按 `saddr` 找设备(`__ip_dev_find()`),直接 `make_route`;否则若非 `FLOWI_FLAG_ANYSRC`,`saddr` 必须是本机地址。
2. **指定 `oif`**:取 `dev_out`;若目的是本地组播/受限广播或 `IGMP`,不查 FIB,源地址用 `inet_select_addr(dev_out, 0, RT_SCOPE_LINK)`,直接 `make_route`。
3. **`daddr == 0`**:回环,`res->type = RTN_LOCAL`,`flags |= RTCF_LOCAL`。
4. **查 FIB**:`fib_lookup(net, fl4, res, 0)`。失败时若指定了 `oif`(且非 VRF),**假设目的直连**(`res->type = RTN_UNICAST`)继续 —— 这是 `MSG_DONTROUTE`/`SO_BINDTODEVICE` 能在没有路由的情况下发包的原因(源码注释 "We are allowed to send to iface even if it has NO routes")。
5. **`RTN_LOCAL`**:`saddr` 取 `fib_prefsrc` 或 `daddr`,`dev_out` 取 `l3mdev_master_dev_rcu()` 或 `loopback_dev`,`orig_oif` 改成 FIB 结果的 `oif`(这样 `IP_PKTINFO` 报告的是真实设备而不是 `lo`)。
6. **一般单播**:`fib_select_path()` → `dev_out = FIB_RES_DEV(*res)` → `make_route`。

**第 4 步:`fib_select_path()`**(`net/ipv4/fib_semantics.c:2237`)负责三件事:多路径选下一跳、多条等价默认路由中选一条、补齐源地址。详见 §3.5。

**第 5 步:`__mkroute_output()`**(`net/ipv4/route.c:2609`)先做几处"类型修正":`lbcast → RTN_BROADCAST`(并把 `fi` 清空防止解析网关)、`multicast → RTN_MULTICAST`、`zeronet → -EINVAL`;组播时若本机已加入该组(`ip_check_mc_rcu()`)就置 `RTCF_LOCAL`,同时 `do_cache = false`;`lo` 设备强制 `RTCF_LOCAL`。然后是缓存查找:

```c
	fnhe = NULL;
	do_cache &= fi != NULL;
	if (fi) {
		struct fib_nh_common *nhc = FIB_RES_NHC(*res);
		struct rtable __rcu **prth;

		fnhe = find_exception(nhc, fl4->daddr);
		if (!do_cache)
			goto add;
		if (fnhe) {
			prth = &fnhe->fnhe_rth_output;		/* 例外槽位 */
		} else {
			if (unlikely(fl4->flowi4_flags & FLOWI_FLAG_KNOWN_NH &&
				     !(nhc->nhc_gw_family &&
				       nhc->nhc_scope == RT_SCOPE_LINK))) {
				do_cache = false;			/* 已知邻居但非 link 网关:不缓存 */
				goto add;
			}
			prth = raw_cpu_ptr(nhc->nhc_pcpu_rth_output);	/* 每 CPU 槽位 */
		}
		rth = rcu_dereference(*prth);
		if (rt_cache_valid(rth) && dst_hold_safe(&rth->dst))
			return rth;
	}
```

- 缓存槽位二选一:有 fnhe 用 `fnhe_rth_output`,否则用**当前 CPU** 的 `nhc_pcpu_rth_output`(`raw_cpu_ptr` 不禁抢占,因为外层已在 `rcu_read_lock()` 中)。
- `FLOWI_FLAG_KNOWN_NH` 由 `IP_HDRINCL` 的 raw 发送路径(`net/ipv4/raw.c:621`)、`nf_dup_ipv4`、IPVS 等设置,表示调用方自己决定链路层邻居;若下一跳不是 link-scope 网关就不能缓存(否则会把直连路由错误地缓存给所有目的)。
- `rt_cache_valid()`(`net/ipv4/route.c:1625`)要求 `obsolete == DST_OBSOLETE_FORCE_CHK` 且 `rt_genid` 未变;`dst_hold_safe()` 用 `rcuref_get()` 在对象可能正被释放时安全加引用。

未命中则 `rt_dst_alloc(dev_out, flags, type, NOXFRM)`(`net/ipv4/route.c:1691`):`dst_alloc(&ipv4_dst_ops, dev, DST_OBSOLETE_FORCE_CHK, ...)` 分配 `rtable`,填 `rt_genid = rt_genid_ipv4(dev_net(dev))`、清零 `rt_pmtu`/`rt_mtu_locked`/`rt_uses_gateway`/`rt_gw_family`,并设默认回调 `dst.output = ip_output`,`RTCF_LOCAL` 时 `dst.input = ip_local_deliver`。随后组播场景改 `output = ip_mc_output`,`CONFIG_IP_MROUTE` 下多播路由器改 `input/output = ip_mr_input/ip_mr_output`。最后 `rt_set_nexthop()`(§4.3)填网关、metrics、lwtstate 并挂缓存;`lwtunnel_set_redirect()` 把需要封装的 `dst.input/output` 改成 `lwtunnel_input/output`。

### 3.3 输入路径:`ip_route_input_noref()` → `ip_route_input_rcu()`

v7.3.9 的输入路径返回 `enum skb_drop_reason`,把"丢包原因"直接编码进返回值(`SKB_NOT_DROPPED_YET == 0` 表示继续)。`ip_route_input_noref()`(`net/ipv4/route.c:2593`)只是 `rcu_read_lock()` + `ip_route_input_rcu()`(`net/ipv4/route.c:2540`)+ `rcu_read_unlock()`。`ip_route_input_rcu()` 做**组播识别**:如果 `daddr` 是组播,先看本机是否加入(`ip_check_mc_rcu()`,VRF 从设备再查一次 L3 master)或多播路由器(`IN_DEV_MFORWARD`),是则 `ip_route_input_mc()`,否则返回 `SKB_DROP_REASON_NOT_SPECIFIED` 丢包 —— **组播不查 FIB**。源码注释解释了原因:很多网卡没有硬件组播过滤,若让组播进入 FIB/缓存会产生大量无用条目。

非组播走 `ip_route_input_slow()`(`net/ipv4/route.c:2307`):

1. **Martian 检查**(先于 FIB):源地址是组播/广播/零网 → `martian_source`;目的零网或本机回环地址但 `route_localnet` 关闭 → `martian_destination`。
2. **构造 `flowi4`**:`iif = dev->ifindex`、`mark = skb->mark`、`scope = RT_SCOPE_UNIVERSE`、`uid = sock_net_uid(net, NULL)`;`flowi4_tun_key` 来自 `skb_tunnel_info()`。若 `fib4_rules_early_flow_dissect()` 返回真(存在按端口/协议匹配的规则),提前解析 `flow_keys` 填 `fl4_sport/dport/proto`;否则端口清零。
3. **`fib_lookup()`**;失败时若 `IN_DEV_FORWARD` 关闭则 `-EHOSTUNREACH`,统一走 `no_route` → 构造 `RTN_UNREACHABLE` 的 `rtable`(`dst.input = ip_error`),这样 ICMP 错误能正常发回。
4. **按类型分派**:`RTN_BROADCAST` → `brd_input`(若 `bforward` 则 `make_route`);`RTN_LOCAL` → `fib_validate_source_reason()` 后 `local_input`;非 `RTN_UNICAST` → `martian_destination`;否则 `make_route` → `ip_mkroute_input()`。
5. **`local_input`**:先查 `nhc->nhc_rth_input` 缓存(命中则 `skb_dst_set_noref()` 免引用挂到 skb);否则 `rt_dst_alloc(ip_rt_get_dev(net, res), flags | RTCF_LOCAL, res->type, false)`,`dst.output = ip_rt_bug`(输入路由不该被用来发包),`rt_is_input = 1`,再 `rt_cache_route()` 挂缓存。

`ip_mkroute_input()`(`net/ipv4/route.c:2213`)只多了一步:**多路径时用 `fib_multipath_hash(res->fi->fib_net, NULL, skb, hkeys)` 算哈希、`fib_select_multipath()` 选下一跳,并置 `IPCB(skb)->flags |= IPSKB_MULTIPATH`**(让 ICMP 错误按原路径返回)。然后 `__mkroute_input()`(`net/ipv4/route.c:1856`):

- `fib_validate_source(skb, saddr, daddr, dscp, FIB_RES_OIF(*res), in_dev->dev, in_dev, &itag)` —— **反向路径过滤(rp_filter)**,见下;
- 若 `out_dev == in_dev`、发送 redirects 开启、且(共享介质或 `saddr` 与网关同网段)→ `IPCB(skb)->flags |= IPSKB_DOREDIRECT`,让 `ip_forward()` 发 ICMP Redirect;
- 非 IPv4 以太网帧(如 ARP 走 `arp_rcv` → `ip_route_input` 代理 ARP 场景)禁止同口回送,除非 `PROXY_ARP_PVLAN`;
- 查缓存(fnhe 的 `fnhe_rth_input` 或 `nhc_rth_input`),命中 `skb_dst_set_noref()`;否则 `rt_dst_alloc(out_dev->dev, 0, res->type, NOXFRM)`,`rt_is_input = 1`,`dst.input = ip_forward`,再 `rt_set_nexthop()`。

**`fib_validate_source()` 与 rp_filter**(`net/ipv4/fib_frontend.c:449`):先走快速路径 —— 若 `rp_filter == 0`、没有 tclassid 用户、且不是 `TX_REDIRECTS` 场景,则只需 `inet_lookup_ifaddr_rcu(net, src)` 确认源地址不是本机地址(否则 `IP_LOCAL_SOURCE`);否则 `__fib_validate_source()`(`net/ipv4/fib_frontend.c:365`)把 `src` 当目的地址、`dst` 当源地址**反向查一次 FIB**:`res.type == RTN_LOCAL` 且 `ACCEPT_LOCAL` 关闭 → 拒;`fib_info_nh_uses_dev(res.fi, dev)` 为真(反向路由的出口就是入口设备)→ 通过;否则 `rpf == 1` → `-IP_RPFILTER`,`rpf == 2`(松散模式)再以 `oif = dev->ifindex` 查一次,命中单播即通过。`itag` 是给 `CONFIG_IP_ROUTE_CLASSID` 用的 tag;`do_cache &= res->fi && !itag` —— 有 tag 的路由不缓存到下一跳(否则 tag 会串)。

### 3.4 FIB 查找核心:`fib_lookup()` → `fib_rules_lookup()` → `fib_table_lookup()`

#### 3.4.1 `fib_lookup()` 的两个版本

`include/net/ip_fib.h` 中 `fib_lookup()` 是 inline,由 `CONFIG_IP_MULTIPLE_TABLES` 决定形态(§4.1 详述):

- **未开启**:`fib_get_table()` 是数组直取(`FIB_TABLE_HASHSZ == 2`),直接查 `RT_TABLE_MAIN`,`-EAGAIN → -ENETUNREACH`。没有策略路由。
- **开启**:`flags |= FIB_LOOKUP_NOREF`;`net->ipv4.fib_has_custom_rules` 为真 → `__fib_lookup()`(`include/net/ip_fib.h:371`,实现在 `net/ipv4/fib_rules.c:84`);否则**模拟默认规则**:先查 `net->ipv4.fib_main`,返回 `-EAGAIN`(命中 `RTN_THROW` 或未命中)再查 `fib_default`。`fib_has_custom_rules` 在 `fib4_rules_init()` 里置 false,用户 `ip rule add` 一条非默认规则(`fib4_rule_default()` 判定)后置 true —— 这是**快路径优化**:绝大多数系统只有三条默认规则,没必要每次都遍历规则链。

#### 3.4.2 `__fib_lookup()` 与 `fib_rules_lookup()`

`__fib_lookup()`(`net/ipv4/fib_rules.c:84`)构造 `fib_lookup_arg{ .result = res, .flags = flags }`,先 `l3mdev_update_flow()`(若 `oif/iif` 是 VRF 从设备,把 `flowi4_l3mdev` 设为 master ifindex),然后 `fib_rules_lookup(net->ipv4.rules_ops, flowi4_to_flowi(flp), 0, &arg)`。返回 `-ESRCH`(所有规则都没命中)时转为 `-ENETUNREACH`;`CONFIG_IP_ROUTE_CLASSID` 下从 `arg.rule` 取 `tclassid`。

`fib_rules_lookup()`(`net/core/fib_rules.c:311`,§4.2)在 RCU 下按 `pref` 升序遍历 `ops->rules_list`:每条规则先过 `fib_rule_match()`(`net/core/fib_rules.c:276`,通用匹配 `iifindex`/`oifindex`/`mark & mark_mask`/`tun_id`/`l3mdev`/`uid_range`,再 `INDIRECT_CALL_MT(ops->match, ...)`,`FIB_RULE_INVERT` 取反),命中后按 `action` 分派:`FR_ACT_GOTO` 跳到 `ctarget`,`FR_ACT_NOP` 跳过,其余调 `ops->action()`;`action` 返回 0 且未被 `ops->suppress()` 否决即成功并记录 `arg->rule`,返回 `-EAGAIN` 表示"这张表不命中,继续下一条规则"(空表或 `throw` 路由),其他错误码直接返回。

`fib4_rule_match()`(`net/ipv4/fib_rules.c:180`)在通用匹配之上检查:`(saddr ^ src) & srcmask`、`(daddr ^ dst) & dstmask`、DSCP(`dscp_full` 决定用 6 位还是 legacy TOS 的掩码匹配)、`ip_proto`、端口范围。`fib4_rule_action()`(`net/ipv4/fib_rules.c:111`)把 `FR_ACT_*` 映射为错误码(`UNREACHABLE → -ENETUNREACH`、`PROHIBIT → -EACCES`、`BLACKHOLE → -EINVAL`),`FR_ACT_TO_TBL` 时 `tb_id = fib_rule_get_table(rule, arg)`(`l3mdev` 规则取 `arg->table`),`fib_get_table()` 后调用 `fib_table_lookup()`。`fib4_rule_suppress()`(`net/ipv4/fib_rules.c:147`)实现 `suppress_prefixlen`/`suppress_ifgroup`:结果前缀太短或出口设备属于禁止的组就视为未命中 —— 典型用途是"默认路由不满足 TUN 规则时回落到下一条"。

**默认规则**(`fib_default_rules_init()`,`net/ipv4/fib_rules.c:488`):`pref 0 → RT_TABLE_LOCAL`,`pref 0x7FFE(32766) → RT_TABLE_MAIN`,`pref 0x7FFF(32767) → RT_TABLE_DEFAULT`,均由 `fib_default_rule_add()`(`net/core/fib_rules.c:55`)创建,`proto = RTPROT_KERNEL`。IPv6 只有前两条(`fib6_rules_net_init()`,`net/ipv6/fib6_rules.c:618`)。

#### 3.4.3 `fib_table_lookup()`:LC-trie 三步法

`fib_table_lookup()`(`net/ipv4/fib_trie.c:1421`)在 RCU 下执行,**不允许睡眠**。LC-trie(level compressed trie,层压缩 trie)的每个节点用 `pos`(起始比较位)和 `bits`(本节点覆盖的位数)描述;从目的地址 `key` 中取 `(key ^ node->key) >> pos` 得到子索引 `cindex`(`get_cindex`,`net/ipv4/fib_trie.c:220`)。三步:

- **Step 1:向下走到底**。每到一个节点算 `index = get_cindex(key, n)`;若 `index >= 1 << n->bits` 说明在"跳跃位"上已经不匹配,跳出;若 `IS_LEAF(n)` 进入 Step 3;否则若 `n->slen > n->pos`(该子树里存在比 `pos` 短的前缀,回溯时可能需要)记录 `pn`/`cindex`,然后 `n = get_child_rcu(n, index)`;子指针为空进入 Step 2。
- **Step 2:回溯找最长前缀**。`cindex &= cindex - 1` 剥掉最低位的 1,逐个尝试**更短**的前缀(父节点方向);`cindex == 0` 则上升到父节点;到达 `IS_TRIE(pn)` 根仍无 → `-EAGAIN`。`prefix_mismatch(key, n)`(`net/ipv4/fib_trie.c:1397`)用 `(key ^ prefix) & (prefix | -prefix)` 一条位运算判断 key 是否与该子树的前缀冲突 —— `prefix | -prefix` 把最低有效 1 位及以下全部置 1,因此只需比较那一组位。
- **Step 3:叶子上的语义匹配**。遍历 `n->leaf` 上的 `fib_alias` 链(按 `fa_slen` 降序、`tb_id`、DSCP、priority 排好序):

```c
	hlist_for_each_entry_rcu(fa, &n->leaf, fa_list) {	/* 省略:nexthop 对象分支、trace */
		struct fib_info *fi = fa->fa_info;
		struct fib_nh_common *nhc;
		int nhsel, err;
		if (index >= (1ul << fa->fa_slen))	/* 前缀位有不匹配 */
			continue;
		if (fa->fa_dscp && !fib_dscp_masked_match(fa->fa_dscp, flp))
			continue;
		if (READ_ONCE(fi->fib_dead))	/* 与 fib_release_info() 的 WRITE_ONCE 配对 */
			continue;
		if (fa->fa_info->fib_scope < flp->flowi4_scope)
			continue;
		fib_alias_accessed(fa);
		err = fib_props[fa->fa_type].error;
		if (unlikely(err < 0))		/* blackhole/unreachable/prohibit/throw */
			return err;
		if (fi->fib_flags & RTNH_F_DEAD)
			continue;
		for (nhsel = 0; nhsel < fib_info_num_path(fi); nhsel++) {
			nhc = fib_info_nhc(fi, nhsel);	/* legacy 多路径;nexthop 对象走 nexthop_get_nhc_lookup() */
			if (!fib_lookup_good_nhc(nhc, fib_flags, flp))
				continue;
set_result:
			if (!(fib_flags & FIB_LOOKUP_NOREF))
				refcount_inc(&fi->fib_clntref);
			res->prefix = htonl(n->key);
			res->prefixlen = KEYLENGTH - fa->fa_slen;
			res->nh_sel = nhsel;
			res->nhc = nhc;
			/* ... res->type/scope/dscp/fi/table/fa_head 取自 fa 与 fi;未命中则 miss: goto backtrace ... */
			return err;
		}
	}
```

解释:

- `index = key ^ n->key` 携带了 Step 1 的异或结果;`fa_slen` 是"后缀长度"(32 − prefixlen),`index >= 1 << fa_slen` 说明该别名的前缀位里有不匹配的位(源码还用 `fa->fa_slen < KEYLENGTH` 守护 32 位平台上的移位,这里省略)。
- 拒绝类型(`blackhole`/`unreachable`/`prohibit`)直接返回错误码,**不进入回溯** —— 一旦命中更长的拒绝路由,较短的路由不能"救回"。`RTN_THROW` 例外:它返回 `-EAGAIN`,在 `fib_rules_lookup()` 里触发"试下一条规则"。
- `fib_lookup_good_nhc()`(`net/ipv4/fib_trie.c:1403`)过滤掉 `RTNH_F_DEAD`、(非 `IGNORE_LINKSTATE` 时的)`RTNH_F_LINKDOWN`、以及与请求 `oif` 不符的下一跳;这保证**所有成员都失效的多路径路由**不会被选中(`goto miss` → 继续回溯更短前缀)。
- `fib_alias_accessed()` 把 `FA_S_ACCESSED` 写入 `fa_state` —— `fib_table_insert()` 替换别名时若旧别名被访问过就 `rt_cache_flush()`,防止下一跳缓存里的旧 `rtable` 继续被复用;`fi->fib_flags & RTNH_F_DEAD`(所有成员都死)的 `fib_info` 整体跳过。

**维护侧**:`fib_table_insert()`(`net/ipv4/fib_trie.c:1195`)流程是 `fib_create_info()` → `fib_find_node()`(`:931`)定位/创建叶子 → `fib_find_alias()`(`:980`)找到插入点 → 处理 `NLM_F_EXCL`/`NLM_F_REPLACE`/`NLM_F_APPEND` → `fib_insert_alias()`(`:1155`,必要时 `fib_insert_node()` 建新节点并 `node_push_suffix()` 更新祖先的 `slen`)→ `trie_rebalance()`(`:1099`,通过 `resize()`/`inflate()`/`halve()` 调整 `bits` 使节点既不过满也不过空)→ `call_fib_entry_notifiers()` + `rtmsg_fib()` 广播 → `rt_cache_flush()`。**同一前缀 + DSCP + metric 的多条别名构成一个等价类**(即 ECMP 的表达方式):`NLM_F_EXCL` 下等价类已存在即 `-EEXIST`;`NLM_F_REPLACE` 用 `hlist_replace_rcu()` 原位替换 `fa_match`(`fa_type` 与 `fa_info` 都相同的那条),旧别名若带 `FA_S_ACCESSED` 则追加一次 `rt_cache_flush()`;默认新别名插到等价类开头(`fib_find_alias(find_first)` 将返回它),`NLM_F_APPEND` 则插到末尾。`fib_table_delete()`(`:1691`)对称地调用 `fib_remove_alias()` 并在叶子空了之后 `trie_rebalance()` 收缩。`fib_trie_unmerge()`(`:1879`)用于把合并的 local/main 表拆开(用户向 local 表添加自定义路由时 `fib_unmerge()`)。

#### 3.4.4 `fib_semantics.c`:`fib_create_info()` / `fib_check_nh()`

`fib_create_info()`(`net/ipv4/fib_semantics.c:1379`)在 RTNL 下:

1. 校验 `fc_type`/`fc_scope` 与 `fib_props` 一致,拒绝 `RTNH_F_DEAD`/`LINKDOWN` 用户标志。
2. `fc_nh_id` 非零 → `fib_find_info_nh()` 去重或 `nexthop_find_by_id()` 取 nexthop 对象,`nhs = 0`;否则 `fc_mp`(legacy 多路径 `RTA_MULTIPATH`)→ `fib_count_nexthops()`。
3. `kzalloc_flex(*fi, fib_nh, nhs)`;`ip_fib_metrics_init()`(`net/ipv4/metrics.c:71`)解析 `RTA_METRICS`(`RTAX_MTU`/`RTAX_WINDOW`/`RTAX_RTT`/`RTAX_ADVMSS`/`RTAX_LOCK`/`RTAX_FEATURES`...)。
4. 填 `fib_protocol`/`fib_scope`/`fib_flags`/`fib_priority`/`fib_prefsrc`/`fib_type`/`fib_tb_id`;有 nexthop 对象则 `nexthop_get()` 并把 `fi` 挂到 `nh->fi_list`,否则 `fib_get_nhs()`(`:745`)逐个 `fib_nh_init()`(`:676`)解析 `rtnexthop`,再对每个 `fib_nh` 调 `fib_check_nh()`(`:1303`)。
5. 计算 `fib_nh_upper_bound`(加权多路径的上界,`nh_upper_bound` 前缀和);`fib_info_hash` 去重插入。

`fib_check_nh()` 分两种:**网关型** `fib_check_nh_v4_gw()`(`:1174`)和**直连型** `fib_check_nh_nongw()`(`:1268`)。网关型对 `RTNH_F_ONLINK` 直接按 `oif` 找设备;否则**递归查一次 FIB**(`daddr = gw`,`scope + 1`,`FIB_LOOKUP_IGNORE_LINKSTATE`),取结果的 `dev`/`oif`/`scope` 作为本下一跳的出口 —— 这就是 "gateway resolution":FIB 里只存网关地址,出口设备在配置时解析一次并存进 `nhc_dev`。解析失败(`Nexthop has invalid gateway`)整条路由添加失败。`netif_carrier_ok()` 为假时置 `RTNH_F_LINKDOWN`。

### 3.5 多路径选择:`fib_select_path()` / `fib_select_multipath()` / `nexthop_select_path()`

`fib_select_path()`(`net/ipv4/fib_semantics.c:2237`)的决策顺序:`flowi4_oif` 非零 → 直接 `check_saddr`;否则 `fib_info_num_path(res->fi) > 1`(`CONFIG_IP_ROUTE_MULTIPATH`)→ `h = fib_multipath_hash()` 后 `fib_select_multipath(res, h, fl4)`;再否则 `prefixlen == 0 && table->tb_num_default > 1 && type == RTN_UNICAST` → `fib_select_default(fl4, res)`;最后补源地址:`dev_get_by_index_rcu(net, flowi4_l3mdev)` 取 VRF master,若它为空或等于 `FIB_RES_DEV(*res)` 的 master,`saddr = fib_result_prefsrc(net, res)`,否则 `saddr = inet_select_addr(l3mdev, 0, RT_SCOPE_LINK)`。

- 指定了 `oif` 就**不做多路径**(保证 `SO_BINDTODEVICE` 语义)。
- `fib_multipath_hash()`(`net/ipv4/route.c:2111`)按 `net.ipv4.fib_multipath_hash_policy` 取 0(L3 二元组)/1(L4 四元组)/2(封装内层)/3(自定义字段 `fib_multipath_hash_fields`),哈希用 `siphash`,密钥由 `fib_multipath_hash_seed` 派生(`fib_multipath_hash_from_keys()`);若 `fl4->flowi4_multipath_hash` 已非零则直接用(转发路径 `ip_multipath_l3_keys()` 用**内层**地址算,保证 ICMP 回程走原路径)。
- 多条等价**默认路由**(`prefixlen == 0` 且 `tb_num_default > 1`)走 `fib_select_default()`(`net/ipv4/fib_semantics.c:2013`):在 `res->fa_head` 别名链上找同 `slen`/DSCP/表中优先级最高的一组,按 `nh_upper_bound` 哈希;`fa_default` 记录上次选中的别名。
- 源地址:`fib_result_prefsrc()`(`:1336`)优先 `fib_prefsrc`,其次 `fib_info_update_nhc_saddr()` 缓存的 `nh_saddr`;VRF 场景用 `inet_select_addr(l3mdev)`。

`fib_select_multipath()`(`net/ipv4/fib_semantics.c:2191`)对 nexthop 对象直接转 `nexthop_path_fib_result()`(`include/net/nexthop.h:388`);对 legacy `fib_nh[]` 则遍历所有下一跳,给每个候选打分:与请求 `saddr` 匹配 +2、`hash <= nh_upper_bound` +1,得 3 分立即返回;`sysctl_fib_multipath_use_neigh` 开启时还要 `fib_good_nh()`(邻居可达)。

`nexthop_select_path()`(`net/ipv4/nexthop.c:1500`)按组类型分派:`hash_threshold` → `nexthop_select_path_hthr()`(`:1450`,与 `fib_select_multipath()` 同款的 `upper_bound` 比较,但用 `nexthop_is_good_nh()` 而非 sysctl);`resilient` → `nexthop_select_path_res()`(`:1483`,`hash % num_nh_buckets` 查桶表,桶的迁移由 `nh_res_table_upkeep()`(`:1855`)周期性维护,见 `Documentation/networking/nexthop-group-resilient.rst`)。

### 3.6 路由缓存与异常缓存:`rt_cache_valid()` / `rt_cache_route()` / `update_or_create_fnhe()`

**缓存槽位与挂载**。`rt_set_nexthop()`(`net/ipv4/route.c:1632`,§4.3)在 `do_cache` 为真时:有 fnhe → `rt_bind_exception()`(`:1481`),否则 `rt_cache_route()`(`:1529`)。两者都用 **cmpxchg/RCU 发布**,替换下来的旧 `rtable` 用 `rt_add_uncached_list()`(`:1566`)挂到**当前 CPU** 的 `rt_uncached_list` 上并释放引用 —— 这样旧路由的持有者(TCP 的 `sk_dst_cache`、正在处理的 skb)仍能用,设备注销时 `rt_flush_dev()`(`:1594`)扫描这些链表把 `dst.dev` 换成 `blackhole_netdev`。

**有效性判定**。`rt_cache_valid()` = `obsolete == DST_OBSOLETE_FORCE_CHK && !rt_is_expired()`,而 `rt_is_expired()`(`:395`)比较 `rt_genid` 与 `net->ipv4.rt_genid`(`include/net/net_namespace.h:544(rt_genid_ipv4)`)。`rt_cache_flush()`(`:407`)**只做一件事**:`rt_genid_bump_ipv4()`(`atomic_inc`)。于是所有缓存 `rtable` 瞬间失效,无需遍历。触发点:FIB 变更(`fib_table_insert()`/`fib_table_delete()` 在别名被访问过时)、`fib_flush()`、规则变更(`fib4_rule_flush_cache()`)、`/proc/sys/net/ipv4/route/flush`(`ipv4_sysctl_rtcache_flush()`,`:3521`,同时 `fnhe_genid_bump()`)。地址增删则由 `fib_inetaddr_event()`(`net/ipv4/fib_frontend.c:1475`)递增另一套 `net->ipv4.dev_addr_genid`,使 `fib_nh` 缓存的 `nh_saddr` 失效。socket 端 `sk_dst_check()` 调用 `dst->ops->check` = `ipv4_dst_check()`(`:1246`):`obsolete != FORCE_CHK || rt_is_expired()` → NULL,socket 重新查路由。

**fnhe 的建立与刷新**。两条路径会创建 fnhe:

- **PMTU**:`ipv4_update_pmtu()`(`:1126`,转发路径,由 ICMP `Frag Needed` 处理调用)/ `ipv4_sk_update_pmtu()`(`:1162`,本机 socket)→ `__ip_rt_update_pmtu()`(`:1057`):`ip_mtu_locked()` 已锁则返回;`mtu < ip_rt_min_pmtu` 时置 `lock` 并抬到 `min(old_mtu, ip_rt_min_pmtu)`;重新 `fib_lookup()` + `fib_select_path()`(多路径时**每个**下一跳都建 fnhe),`update_or_create_fnhe(nhc, daddr, 0, mtu, lock, jiffies + ip_rt_mtu_expires)`。
- **重定向**:`ip_do_redirect()`(`:867`)→ `__ip_do_redirect()`(`:782`):校验 ICMP code、旧网关必须是当前 `rt_gw4`、新网关在链路上(`inet_addr_onlink`)或是本机默认网关、`sec_redirects`;邻居有效(`NUD_VALID`)才 `update_or_create_fnhe(nhc, daddr, new_gw, 0, false, jiffies + ip_rt_gc_timeout)` —— 注意 IPv4 重定向的过期时间复用了 `ip_rt_gc_timeout`(`net.ipv4.route.gc_timeout`,默认 300 s),这是该 sysctl 在无路由 GC 的今天仍然"有效"的原因。

`update_or_create_fnhe()`(`:653`,§4.5)用 `fnhe_lock` 保护:找到同 `daddr` 的 fnhe 就地更新并对已缓存的 `fnhe_rth_input/output` 调 `fill_route_from_fnhe()`(`:639`)把 `rt_pmtu`/`rt_mtu_locked`/`rt_gw4`/`RTCF_REDIRECTED` 同步进去;新建时若链过深先 `fnhe_remove_oldest()`,并把 `nhc_rth_input` 和所有 CPU 的 `nhc_pcpu_rth_output` 标为 `DST_OBSOLETE_KILL`,迫使后续查找改走 fnhe 槽位。

**PMTU 在 `rtable` 上的消费**:`ipv4_mtu()`(`:132`)→ `ip_dst_mtu_maybe_forward()`(`include/net/ip.h:474`):优先 `rt_pmtu`(未过期),其次 `RTAX_MTU` 路由 metric,最后 `dev->mtu`;转发(`forwarding = true`)时若 `sysctl_ip_fwd_use_pmtu` 关闭(默认)则**不看 `rt_pmtu`**,只信路由 metric 里锁定的 MTU,见 `Documentation/networking/ip-sysctl.rst`。`ip_mtu_from_fib_result()`(`:1456`)是同一逻辑的 FIB 版本(给 `ip_forward` 的初始 mtu 用)。设备 MTU 变化时 `fib_sync_mtu()`(`net/ipv4/fib_semantics.c:1927`)遍历 `dev->fib_nh_head` 上所有 `fib_nh`,对每个 fnhe 调 `fnhe_update_pmtu()`(`:766`)—— 它保证 `fnhe_pmtu` 与 `fnhe_mtu_locked` 在同一把锁下一致更新。

### 3.7 配置面:rtnetlink 入口 → `fib_config` → FIB

```text
RTM_NEWROUTE → inet_rtm_newroute() :930 ─┐
RTM_DELROUTE → inet_rtm_delroute() :896 ─┴→ rtm_to_fib_config() :754 → fib_new_table()/fib_get_table() :77/:129
                                                 → fib_table_insert()/fib_table_delete() fib_trie.c:1195/:1691
                                                 → fib_create_info()/fib_release_info() fib_semantics.c:1379/:249 → fib_check_nh() :1303
                                                 → call_fib_entry_notifiers() → call_fib_notifiers() net/core/fib_notifier.c:30
                                                 → rtmsg_fib() 多播 RTM_NEWROUTE(05 篇)
内核自动:fib_add_ifaddr() :1152 → fib_magic() :1112 ──→ fib_table_insert()
RTM_GETROUTE → inet_rtm_getroute() route.c:3340 → ip_route_input_rcu()/ip_route_output_key_hash_rcu()
             → rt_fill_info() :2996(RTM_F_FIB_MATCH 时改为 fib_dump_info())
RTM_GETROUTE dump → inet_dump_fib() :1033 → fib_table_dump() fib_trie.c:2333 → fib_dump_info()/fib_dump_info_fnhe() route.c:3177
```

`rtm_to_fib_config()`(`net/ipv4/fib_frontend.c:754`)用 `nlmsg_validate_deprecated()` 解析 `struct rtmsg` + `RTA_*`:校验 `rtm_tos` 的 ECN 位必须为 0(`inet_validate_dscp`),填 `fc_dst_len`/`fc_table`/`fc_protocol`/`fc_scope`/`fc_type`/`fc_flags`/`fc_nlflags`,再遍历属性:`RTA_DST`、`RTA_SRC`(`fc_prefsrc`)、`RTA_GATEWAY`(v4 或 v6,设 `fc_gw_family`)、`RTA_OIF`、`RTA_PRIORITY`、`RTA_TABLE`(覆盖 `rtm_table`,支持 >255 的表号)、`RTA_METRICS`(`fc_mx`)、`RTA_MULTIPATH`(`fc_mp`)、`RTA_RTFLAGS`、`RTA_VIA`(`fib_gw_from_via()`)、`RTA_NH_ID`(`fc_nh_id`)、`RTA_ENCAP` + `RTA_ENCAP_TYPE`。`struct fib_config`(`include/net/ip_fib.h:28`)没有单独的 `fib_nh_config` —— 下一跳属性要么整条路由一组(`fc_gw4`/`fc_oif`),要么 `RTA_MULTIPATH` 里的 `struct rtnexthop` 数组由 `fib_get_nhs()` 解析。

`inet_rtm_newroute()` 在 `rtnl_net_lock()` 下 `fib_new_table()`(不存在则创建,`fib_trie_table()`)后 `fib_table_insert()`;`RTN_LOCAL` 类型时置 `fib_has_custom_local_routes`。`inet_rtm_delroute()` 要求表已存在。`inet_rtm_getroute()`(`net/ipv4/route.c:3340`)根据有无 `RTA_IIF` 选择走输入路径(`ip_route_input_rcu()`,用一个临时 `skb`)或输出路径(`ip_route_output_key_hash_rcu()`),然后 `rt_fill_info()` 生成 `rtmsg` 回复;`RTM_F_FIB_MATCH` 时改为 `fib_dump_info()` 返回 FIB 原始条目而非解析后的 `rtable`,`RTM_F_LOOKUP_TABLE` 时附带 `RTA_TABLE`。`inet_dump_fib()` 遍历 `fib_table_hash`,对每张表 `fib_table_dump()`,可带 `fib_dump_filter`(`RTA_TABLE`/`RTA_OIF`/`rtm_protocol`/`rtm_type`/`RTM_F_CLONED` 导出 fnhe)。

**内核自动路由**:`fib_add_ifaddr()`(`net/ipv4/fib_frontend.c:1152`)在地址配置时调用 `fib_magic()`(`:1112`)—— 为 `ifa_local/32` 在 local 表加 `RTN_LOCAL`(scope host),为 `prefix/plen` 在 main 表加 `RTN_UNICAST`(scope link,带 `ifa_prefsrc`),再按需加广播/网络广播路由,全部标 `RTPROT_KERNEL`。`fib_del_ifaddr()`/`fib_modify_prefix_metric()` 对称删除/替换。设备事件:`fib_netdev_event()`(`:1506`)在 `NETDEV_DOWN`/`UNREGISTER` 时 `fib_sync_down_dev()`(`net/ipv4/fib_semantics.c:1946`,把该设备上的 `fib_nh` 标 `RTNH_F_DEAD`/`LINKDOWN`,所有成员都死则整条 `fib_info` 标 `fib_flags |= RTNH_F_DEAD`),有变化则 `fib_flush()` 或 `fib_disable_ip()`(`:1465`);`NETDEV_UP` 时 `fib_sync_up()`(`:2095`)清 `DEAD/LINKDOWN`;`NETDEV_CHANGE` 只切 `LINKDOWN`;地址删除时 `fib_sync_down_addr()`(`:1847`)把 `fib_prefsrc == local` 的路由标死(`pfsrc_removed`)。这些标志在查找时被 `fib_lookup_good_nhc()`/`fib_table_lookup()` 检查,**不删除路由条目** —— 设备恢复时路由原样可用。

**通知链**:`call_fib_entry_notifiers()` → `call_fib4_notifiers()`(`net/ipv4/fib_notifier.c:19`)→ `call_fib_notifiers()`(`net/core/fib_notifier.c:30`,`atomic_notifier_call_chain`),事件类型 `FIB_EVENT_ENTRY_REPLACE/DEL/APPEND`、`FIB_EVENT_NH_ADD/DEL`、`FIB_EVENT_RULE_ADD/DEL`。消费者是交换芯片驱动(Mellanox mlx5、Marvell prestera 等):`fib_notifier_ops_register()`(`net/core/fib_notifier.c:141`)按协议族注册 `fib_dump` 回调,注册时先 dump 一遍现有条目,再比对 `fib_seq_sum()` 确保一致 —— `register_fib_notifier()` `:98`)。驱动把 `fa->offload`/`trap` 置位后,`fib_alias_hw_flags_set()`(`net/ipv4/fib_trie.c:1041`)更新别名并广播,用户态 `ip -d route` 可见 `offload`。

**`NETLINK_FIB_LOOKUP`**:`nl_fib_lookup_init()`(`net/ipv4/fib_frontend.c:1445`)创建一个内核 netlink socket,接收 `struct fib_result_nl`(`include/net/ip_fib.h` 的 `fib_result_nl`),`nl_fib_lookup()`(`:1382`)直接按指定表号查 `fib_table_lookup()` 并把结果原样回填 —— 这是 glibc 时代的 `NETLINK_FIB_LOOKUP` 兼容接口,不走规则。

### 3.8 nexthop 对象管理(简述)

`ip nexthop add id 1 via 10.0.0.1 dev eth0` → `RTM_NEWNEXTHOP` → `rtm_new_nexthop()`(`net/ipv4/nexthop.c:3319`):`rtm_to_nh_config()`(`:3111`)解析 `NHA_ID`/`NHA_GROUP`/`NHA_GATEWAY`/`NHA_OIF`/`NHA_ENCAP`/`NHA_BLACKHOLE`/`NHA_FDB`/`NHA_RES_GROUP`/`NHA_RES_BUCKET` 等;`rtnl_net_lock()` 下 `nexthop_add()`(`:3010`)按 `id` 在红黑树里查找:已存在且 `NLM_F_REPLACE` → `replace_nexthop()`(`:2576`);否则 `insert_nexthop()`(`:2636`)。单下一跳由 `nexthop_create()`(`:2951`)构造,IPv4 成员经 `nh_create_ipv4()`(`:2878`)调 `fib_check_nh()` 解析网关设备;组由 `nexthop_create_group()`(`:2771`)构造,再由 `nh_hthr_group_rebalance()`(`:2014`)计算 `upper_bound` 或 `nh_res_group_rebalance()`(`:1930`)填充桶表。成功后 `nexthop_notify()`(`:1089`)向 `RTNLGRP_NEXTHOP` 多播 `NEXTHOP_EVENT_REPLACE`,并遍历 `nh->fi_list`/`f6i_list` 通知所有引用它的路由(`fib_info_notify_update()`)。删除 `rtm_del_nexthop()` → `remove_nexthop()` 把 `dead` 置位、从树摘除、通知后经 RCU 释放。`register_nexthop_notifier()`(`:4039`)给驱动用:先 `nexthops_dump()` 回放现有对象,再注册 `blocking_notifier_chain`。路由引用 nexthop 对象的方式是 `ip route add ... nhid 1`(`RTA_NH_ID` → `fc_nh_id`),`fib_create_info()` 中 `fi->nh = nexthop_get(nh)`,`fib_info_nhc()` 对 `fi->nh` 调 `nexthop_fib_nhc()`。

### 3.9 dst 生命周期

```text
分配   dst_alloc(ops, dev, obsolete, flags)        net/core/dst.c:80
         ├─ ops->gc && entries > gc_thresh → ops->gc(ops)   (只有 IPv6 注册了 .gc)
         ├─ kmem_cache_alloc(ops->kmem_cachep, GFP_ATOMIC)
         └─ dst_init() :47  netdev_hold; metrics = dst_default_metrics(只读); input/output = dst_discard*
                          rcuref_init(&__rcuref, 1); INIT_LIST_HEAD(&rt_uncached); dst_entries_add()
持有   dst_hold()/dst_hold_safe()/dst_clone()   rcuref_get()      include/net/dst.h:240
       skb_dst_set_noref()   _skb_refdst |= SKB_DST_NOREF(输入路径缓存命中,不加引用)
释放   dst_release() :166  rcuref_put() 归零 → call_rcu_hurry(dst_destroy_rcu)
       dst_destroy() :100  ops->destroy → netdev_put → lwtstate_put → kmem_cache_free
失效   dst_dev_put() :145  obsolete = DST_OBSOLETE_DEAD, dev 换成 blackhole_netdev
       rt_flush_dev() net/ipv4/route.c:1594  扫描 rt_uncached_list,处理未缓存的路由
       ipv4_dst_check() :1246  obsolete != FORCE_CHK 或 rt_genid 变 → NULL(socket 重查)
       ipv4_negative_advice() :884  obsolete > 0 / 被重定向 / 有 expires → sk_dst_reset()
```

设计要点:

- **引用计数 `rcuref_t`**:允许在 RCU 读侧无锁地"尝试获取"(`rcuref_get()`),解决"查到缓存指针时对象可能正被释放"的问题;释放必须经 RCU 宽限期,保证并发读者看到完整对象。详见 [20-rcu.md](../sync/20-rcu.md)。
- **`DST_NOCOUNT`**:IPv6 的 per-CPU 副本不计入 `dst_entries`,因为它们不受 GC 约束;IPv4 的缓存 `rtable` 计数但无 GC,数量由下一跳数 × CPU 数自然约束。
- **`dst->_metrics` 共享**:`ip_dst_init_metrics()` 直接指向 `fib_metrics->metrics` 并置只读标志;`ipv4_cow_metrics()` 是 `WARN_ON(1); return NULL;`(`net/ipv4/route.c:143`)—— IPv4 路由的 metrics **不可写**(PMTU 走 `rt_pmtu` 字段而非 `RTAX_MTU`),IPv6 用 `dst_cow_metrics_generic()` 允许写(`rt6_do_update_pmtu()`(`net/ipv6/route.c:2906`)对例外副本 `dst_metric_set(RTAX_MTU)`)。**`dst_confirm`** 是空函数(邻居确认在 `dst_confirm_neigh()` 中由 `ops->confirm_neigh` 完成,见 [08-net-neighbour.md](./08-net-neighbour.md))。

### 3.10 `dst_cache`:隧道封装的每 CPU 路由缓存

`dst_cache_init()`(`net/core/dst_cache.c:163`)分配 percpu 数组并 `local_lock_init()`;`dst_cache_get()`(`:67`)在 `local_lock_nested_bh()` 下读当前 CPU 的 `dst`,若 `refresh_ts` 与 `reset_ts` 不一致(`dst_cache_per_cpu_get()` 内部比较)说明已被 reset,释放旧 `dst` 返回 NULL;`dst_cache_set_ip4()`(`:103`)存 `dst` 和源地址;`dst_cache_get_ip4()`(`:81`)同时返回源地址(隧道外层源地址必须与路由匹配)。`dst_cache_reset_now()`(`:193`)遍历所有 CPU 释放 `dst`。它**不与 FIB 同步** —— 隧道每次发包前仍要 `dst_check()`,`ipv4_dst_check()` 会在 `rt_genid` 变化后让缓存失效。详见 06 篇隧道一节与 `Documentation/networking/`。

### 3.11 IPv6 对照

#### 3.11.1 结构差异

| 维度 | IPv4 | IPv6 |
| ---- | ---- | ---- |
| FIB 组织 | LC-trie(`key_vector`,`pos`/`bits`/`slen`),每叶子一条 `fib_alias` 链 | 按位二叉树(`fib6_node`,`fn_bit`),每节点一条 `fib6_info` 链;`CONFIG_IPV6_SUBTREES` 支持源前缀子树 |
| 路由条目 | `fib_info` + 内嵌 `fib_nh[]`(多路径)/ `nexthop` 对象 | `fib6_info` + 单个 `fib6_nh`;多路径 = 多条同 metric 的 `fib6_info` 以 `fib6_siblings` 串联;或 `nexthop` 对象 |
| 查找结果 | `fib_result`:扁平结构 | `fib6_result`:`nh`/`f6i`/`fib6_flags`/`fib6_type`/`rt6` |
| 路由对象 | `rtable`:属性直接存在 `rtable` 内 | `rt6_info`:属性通过 `from` 指针引用 `fib6_info`(`rt6_set_from()`),并持有其引用 |
| 表结构 | `fib_table` + `trie`,表间可 alias(local/main 合并) | `fib6_table` 内嵌 `tb6_root`(`fib6_node`)+ `tb6_lock` + `tb6_gc_hlist` |
| 规则 | `fib4_rule`:v4 地址掩码 + DSCP | `fib6_rule`:v6 前缀 + DSCP + flowlabel |
| 缓存 | `nhc_pcpu_rth_output`(每 CPU)/`nhc_rth_input`;fnhe 只存 PMTU/网关 | `fib6_nh->rt6i_pcpu`(每 CPU `rt6_info`);例外桶存**完整 `rt6_info`**(`rt6_exception`) |
| 有效性 | `rt_genid`(每 netns) | `rt6_info->sernum` vs `fib6_sernum`(`rt_genid_ipv6()`)或 `from` 的 `fib6_node->fn_sernum` cookie |
| GC | 无 | 有:`ip6_dst_gc()` 由 `dst_alloc()` 在超过 `gc_thresh` 时触发,`fib6_run_gc()` 遍历 `tb6_gc_hlist` 过期路由 |

#### 3.11.2 输出查找:`ip6_route_output_flags()` → `ip6_pol_route()`

```text
ip6_route_output_flags() net/ipv6/route.c:2712
 └ ip6_route_output_flags_noref() :2679   组播/link-local 先问 l3mdev_link_scope_lookup();
     │                                   按 sk_bound_dev_if / rt6_need_strict / oif 置 RT6_LOOKUP_F_IFACE
     └ fib6_rule_lookup() net/ipv6/fib6_rules.c:99
         ├ 有自定义规则 → fib_rules_lookup() → fib6_rule_action() :271 → __fib6_rule_action() :203
         │                 (arg->lookup_ptr = ip6_pol_route_output,逐表直接生成 rt6_info)
         └ 默认 → ip6_pol_route_output() :2670 → ip6_pol_route() :2272(local 表未命中再查 main)
              ├ fib6_table_lookup() :2245 → fib6_node_lookup() ip6_fib.c:1716 → rt6_select() :929 → find_match() :796
              ├ fib6_select_path() :461(siblings 或 nexthop 组)
              └ rt6_find_cached_rt() :1854(例外)→ rt6_get_pcpu_route() :1474 → rt6_make_pcpu_route() :1497
```

与 IPv4 的主要差别:

1. **`strict` 标志代替 `flowi4_oif` 隐式语义**:`RT6_LOOKUP_F_IFACE`(设备必须匹配)/`RT6_LOOKUP_F_REACHABLE`(未开启转发时强制,要求网关邻居可达)/`RT6_LOOKUP_F_HAS_SADDR`/`RT6_LOOKUP_F_IGNORE_LINKSTATE`/`RT6_LOOKUP_F_DST_NOREF`(`include/net/ip6_route.h:32`)。`find_match()`/`rt6_score_route()`(`net/ipv6/route.c:774`)据此给每条候选打分:`oif` 匹配 +2、`CONFIG_IPV6_ROUTER_PREF` 的偏好值 `<< 2`、`REACHABLE` 时邻居不可达返回 `RT6_NUD_FAIL_PROBE`/`DO_RR`。
2. **选择在 `fib6_info` 粒度**:`rt6_select()`(`:929`)在节点 `leaf` 链上从 `rr_ptr` 起做 round-robin(`find_rr_leaf()`),`fib6_select_path()`(`:461`)再处理 `fib6_siblings` 的 multipath 哈希(与 IPv4 `fib_select_multipath()` 同款 `fib_nh_upper_bound` 比较)或 `nexthop` 组。
3. **`fib6_table_lookup()` 总是返回 0**,用 `res->f6i == fib6_null_entry` 表示未命中;`fib6_backtrack()` 沿父节点回溯(`CONFIG_IPV6_SUBTREES` 时查子树),仍为空且 `REACHABLE` 则放宽再查一次。
4. **规则层返回的是 `rt6_info`**:`fib6_rule_lookup()` 把 `ip6_pol_route_*` 作为 `lookup_ptr` 传给规则层,`__fib6_rule_action()` 在每张表上**直接生成路由对象**并做 `fib6_rule_saddr()`(源地址选择需满足规则的源前缀),失败放回引用继续下一条规则;`fib6_lookup()`(`:68`)是纯 FIB 查询版(`lookup_ptr = fib6_table_lookup`,`lookup_data = &oif`)。
5. **引用语义**:`RT6_LOOKUP_F_DST_NOREF` 下 `ip6_pol_route()` 对 per-CPU 缓存命中不加引用(调用者在 RCU 区间内用完),未缓存路由(例外或新建)则已持一个引用;`ip6_route_output_flags()` 在 `rcu_read_unlock()` 前对 per-CPU 缓存路由 `dst_hold_safe()`,失败则退回 `ip6_null_entry`。

#### 3.11.3 输入查找:`ip6_route_input()`

`ip6_route_input()`(`net/ipv6/route.c:2639`)从 `ipv6_hdr` 构造 `flowi6`(`flowlabel = ip6_flowinfo(iph)`,`proto = nexthdr`),`ICMPv6` 时预先算 `mp_hash`;`flags = RT6_LOOKUP_F_HAS_SADDR | RT6_LOOKUP_F_DST_NOREF`;`ip6_route_input_lookup()`(`:2353`)对需要严格匹配的目的(`rt6_need_strict()`,`include/net/ip6_route.h:64`:组播、link-local、回环地址;PIM 注册设备除外)加 `RT6_LOOKUP_F_IFACE`,然后 `fib6_rule_lookup(..., ip6_pol_route_input)`,结果 `skb_dst_set_noref()`。**没有 IPv4 那样的 `ip_route_input_slow()` 大杂烩**:组播、本机交付、转发的区分不在路由层,而在 `ip6_input()`/`ip6_input_finish()`(见 06 篇);IPv6 没有 rp_filter(`net/ipv6/` 下没有对应 sysctl),源地址合法性只在 `ip6_rcv()`/`ndisc_rcv()` 按地址类型检查,是否转发由 `ip6_forward()` 读 `devconf_all->forwarding` 决定(06 篇);IPv6 也没有广播路由。

#### 3.11.4 缓存与例外

- **per-CPU 副本**:`rt6_make_pcpu_route()`(`:1497`)→ `ip6_rt_pcpu_alloc()`(`:1440`)用 `ip6_dst_alloc(..., flags | DST_NOCOUNT)` 分配,`ip6_rt_copy_init()`(`:1203`)从 `fib6_result` 拷贝 `rt6i_dst`/`rt6i_gateway`/`rt6i_flags`/`rt6i_idev`,`rt6_set_from()` 持有 `fib6_info` 引用并共享 `fib6_metrics`;置 `RTF_PCPU`,nexthop 组场景记录 `sernum`。`ip6_dst_check()`(`:2811`)对 `sernum != 0` 的直接比较 `rt_genid_ipv6()`,否则比较 `rt->from` 的 `fn_sernum` cookie(`fib6_get_cookie_safe()`)与 `rt6_check_expired()`。
- **例外**:`rt6_insert_exception()`(`:1719`)把一个 `RTF_CACHE` 的 `rt6_info`(由 PMTU/redirect 产生,`rt6i_dst.plen = 128`)插入 `fib6_nh->rt6i_exception_bucket` 的哈希桶(深度上限 `FIB6_MAX_DEPTH = 5`),`rt6_find_cached_rt()`(`:1854`)在每次查找时按目的(和源前缀)匹配;`rt6_age_exceptions()`/`fib6_run_gc()`(`net/ipv6/ip6_fib.c:2475`)负责过期。与 IPv4 的差异:IPv6 例外保存**整个路由副本**,PMTU 直接写进副本的 `RTAX_MTU`(`rt6_do_update_pmtu()` `:2906`),因此 `ip6_mtu()`(`:3287`)对例外路由直接 `dst_metric_raw(dst, RTAX_MTU)`。**重定向**同样走例外:`ip6_redirect()`(`:3216`)→ `__ip6_route_redirect()`(`:3118`)按 ICMPv6 头部的源/目的找回原路由 → `dst_redirect()` → `rt6_do_redirect()`(`:4247`,`ops->redirect`):校验 target 必须是 link-local 单播(或与 dest 相同)、本机非路由器且 `accept_redirects`,`ndisc_update()` 更新邻居为 `NUD_STALE`,再用 `ip6_rt_cache_alloc()` 生成以 target 为网关的 `RTF_CACHE` 副本并 `rt6_insert_exception()` 插入例外。
- **GC**:`ip6_dst_gc()`(`:3371`)受 `net.ipv6.route.gc_min_interval`/`gc_elasticity`/`gc_timeout` 控制,实际清理由 `fib6_run_gc()` 遍历每张表的 `tb6_gc_hlist`,对 `RTF_EXPIRES` 的 `fib6_info` 调 `fib6_del()`,`fib6_age_examine_exception()` 顺带清理例外。`fib6_net_init()`(`net/ipv6/ip6_fib.c:2515`)设置 `ip6_fib_timer`,`fib6_gc_timer_cb()` 周期触发。

#### 3.11.5 配置面

`inet6_rtm_newroute()`(`net/ipv6/route.c:5688`)/`inet6_rtm_delroute()`(`:5659`)/`inet6_rtm_getroute()`(`:6247`)/`inet6_dump_fib()`(`net/ipv6/ip6_fib.c:668`)与 IPv4 对应物结构一致:`fib6_config` → `ip6_route_add()` → `ip6_route_info_create()` → `fib6_add()`(`net/ipv6/ip6_fib.c:1459`,插入 `fib6_node` 链并维护 `fib6_nsiblings`/`rr_ptr`)/`fib6_del()`(`:2089`,`fib6_repair_tree()` `:1876` 收缩空节点)。地址配置(`addrconf`)通过 `fib6_add_rt2node()` 自动添加 prefix/local 路由,等价于 IPv4 的 `fib_magic()`。规则默认只有 `LOCAL(0)` 和 `MAIN(0x7FFE)` 两条,没有 `DEFAULT`。`/proc/net/ipv6_route` 由 `net/ipv6/route.c:6825` 的 `proc_create_net("ipv6_route")` 创建,输出每条 `fib6_info` 的 `dst/plen`、`prefsrc`、`gateway`、`metric`、`flags`、`dev`(`ipv6_route_seq_show()`,`net/ipv6/ip6_fib.c:2841`)。

## 4. 关键代码走读

### 4.1 `include/net/ip_fib.h:374(fib_lookup)` —— 快路径 inline

```c
static inline int fib_lookup(struct net *net, struct flowi4 *flp,
			     struct fib_result *res, unsigned int flags)
{
	struct fib_table *tb;
	int err = -EAGAIN;

	flags |= FIB_LOOKUP_NOREF;
	if (net->ipv4.fib_has_custom_rules)
		return __fib_lookup(net, flp, res, flags);

	rcu_read_lock();

	res->tclassid = 0;
	tb = rcu_dereference_rtnl(net->ipv4.fib_main);
	if (tb)
		err = fib_table_lookup(tb, flp, res, flags);
	if (err != -EAGAIN)
		goto out;

	tb = rcu_dereference_rtnl(net->ipv4.fib_default);
	if (tb)
		err = fib_table_lookup(tb, flp, res, flags);
	if (err == -EAGAIN)
		err = -ENETUNREACH;
out:
	rcu_read_unlock();

	return err;
}
```

**为什么这样写**:

- `flags |= FIB_LOOKUP_NOREF` 强制免引用 —— 这个 inline 版本在 `rcu_read_lock()` 返回后就结束,任何引用都没有意义;需要长期持有 `fib_info` 的调用方应走 `fib_table_lookup()` 并不置 `NOREF`。
- `fib_has_custom_rules` 为真时直接 `return __fib_lookup()`,**不在外层加 RCU 锁**,因为 `fib_rules_lookup()` 自己会 `rcu_read_lock()`(可嵌套);否则 `rcu_dereference_rtnl(net->ipv4.fib_main)` 取表 —— `fib_main`/`fib_default` 是 `fib_new_table()` 在 `fib_table_hash_lock` 下 `rcu_assign_pointer` 的。
- `-EAGAIN` 是"表未命中"的内部约定,只在最外层转成 `-ENETUNREACH`,让 `fib_rules_lookup()` 能把它当作"试下一条规则"。
- 这个快路径**不单独查 local 表**:无自定义规则时 `fib_new_table()` 把 local 表(`RT_TABLE_LOCAL = 255`)建为 main 表(`254`)的 `alias`(`tb_data` 指向 main 的 trie),所以 `fib_main` 的 trie 里已经含有 local 路由(`/32` 的 `RTN_LOCAL` 比任何更短前缀都靠前)。用户添加第一条自定义规则时 `fib4_rule_configure()`(`net/ipv4/fib_rules.c:271`)调 `fib_unmerge()`(`net/ipv4/fib_frontend.c:174`)把两张表拆开,此后 `fib_has_custom_rules` 为真,这个 inline 版本就不再执行表查找。

### 4.2 `net/core/fib_rules.c:311(fib_rules_lookup)` —— 规则遍历

```c
	/* 函数体节选:外层为 rcu_read_lock() / rcu_read_unlock() */
	list_for_each_entry_rcu(rule, &ops->rules_list, list) {
jumped:
		if (!fib_rule_match(rule, ops, fl, flags, arg))
			continue;
		if (rule->action == FR_ACT_GOTO) {
			struct fib_rule *target = rcu_dereference(rule->ctarget);

			if (target == NULL)		/* 未解析的 goto 视同 NOP */
				continue;
			rule = target;
			goto jumped;			/* 跳转目标不再 match */
		} else if (rule->action == FR_ACT_NOP)
			continue;
		else
			err = INDIRECT_CALL_MT(ops->action, fib6_rule_action,
					       fib4_rule_action, rule, fl, flags, arg);
		if (!err && ops->suppress && INDIRECT_CALL_MT(ops->suppress,
							      fib6_rule_suppress,
							      fib4_rule_suppress,
							      rule, flags, arg))
			continue;			/* 命中但被 suppress:试下一条 */
		if (err != -EAGAIN) {			/* 0 或规则自身的裁决 */
			if ((arg->flags & FIB_LOOKUP_NOREF) ||
			    likely(fib_rule_get_safe(rule))) {
				arg->rule = rule;
				goto out;
			}
			break;
		}
	}
	err = -ESRCH;					/* 没有任何规则命中 */
```

- `goto jumped` 实现 `FR_ACT_GOTO`:跳转目标**不重新做 match**(落点在 match 之后),直接执行目标规则的 action。
- `ops->action` 的三种结果:`0` 成功;`-EAGAIN` 本表未命中(或 `throw`),继续下一条规则;其他错误码(`-ENETUNREACH`/`-EACCES`/`-EINVAL`)是规则本身的裁决,**立即返回**并记录 `arg->rule`。`suppress` 回调让"命中但前缀太短"的路由继续往下找(`suppress_prefixlen 0` 排除默认路由)。
- 非 `NOREF` 模式下要 `fib_rule_get_safe()` 给规则加引用,因为 `arg->rule` 会在 RCU 区间外被读取(例如 `inet_rtm_getroute()` 要用 `res.tclassid`);加引用失败说明规则正被删除,只能 `break` 返回 `-ESRCH`。

### 4.3 `net/ipv4/route.c:1632(rt_set_nexthop)` —— 把 `fib_result` 灌进 `rtable`

```c
	if (fi) {
		struct fib_nh_common *nhc = FIB_RES_NHC(*res);

		if (nhc->nhc_gw_family && nhc->nhc_scope == RT_SCOPE_LINK) {
			rt->rt_uses_gateway = 1;
			rt->rt_gw_family = nhc->nhc_gw_family;
			if (likely(nhc->nhc_gw_family == AF_INET))
				rt->rt_gw4 = nhc->nhc_gw.ipv4;
			else
				rt->rt_gw6 = nhc->nhc_gw.ipv6;	/* IPv6 网关的 v4 路由 */
		}

		ip_dst_init_metrics(&rt->dst, fi->fib_metrics);
		/* ... CONFIG_IP_ROUTE_CLASSID: rt->dst.tclassid ... */
		rt->dst.lwtstate = lwtstate_get(nhc->nhc_lwtstate);
		if (unlikely(fnhe))
			cached = rt_bind_exception(rt, fnhe, daddr, do_cache);
		else if (do_cache)
			cached = rt_cache_route(nhc, rt);
		if (unlikely(!cached)) {	/* 没能挂上缓存:加入 uncached 链表 */
			if (!rt->rt_gw4) {
				rt->rt_gw_family = AF_INET;
				rt->rt_gw4 = daddr;
			}
			rt_add_uncached_list(rt);
		}
	} else
		rt_add_uncached_list(rt);
	/* ... set_class_tag(rt, itag) ... */
```

- **网关判定要求 `nhc_scope == RT_SCOPE_LINK`**:`fib_check_nh_v4_gw()` 把查网关所得的 `res.scope` 存进 `nhc_scope`,直连网关为 `LINK`;若网关本身还要经另一网关到达(递归解析),`nhc_scope` 为 `UNIVERSE`,这里就不把它当网关 —— 包直接发往目的地址、走解析出的设备。这是 IPv4 "递归路由" 的真实语义:只解析一层,不做无限递归。
- `ip_dst_init_metrics()` 共享 `fib_metrics`;`lwtstate_get()` 给封装状态加引用(释放时 `ipv4_dst_destroy()` → `dst_destroy()` 的 `lwtstate_put()`)。
- `fi == NULL`(广播、或组播无路由)时路由**永不缓存**,直接挂 `rt_uncached_list`;`fnhe` 存在时优先绑定到例外的槽位,而不是下一跳的通用槽位。
- 未缓存成功时若 `rt_gw4 == 0` 则填 `daddr`,这样 `rt_nexthop()` 与 `ipv4_confirm_neigh()`(`net/ipv4/route.c:441`)看到的 `rt_gw4` 总是有效。注意它只检查 `rt_gw4` 不检查 `rt_gw_family`(推测:依赖 `rt_gw6` 的低 32 位非零这一经验事实,内核未对 IPv6 网关单独处理)。

### 4.4 `net/ipv4/fib_semantics.c:2191(fib_select_multipath)` —— 加权选择下一跳

```c
	use_neigh = READ_ONCE(net->ipv4.sysctl_fib_multipath_use_neigh);
	saddr = fl4 ? fl4->saddr : 0;
	genid = saddr ? atomic_read(&net->ipv4.dev_addr_genid) : 0;

	change_nexthops(fi) {
		int nh_upper_bound, nh_score = 0;

		nh_upper_bound = atomic_read(&nexthop_nh->fib_nh_upper_bound);
		if (nh_upper_bound == -1 ||
		    (use_neigh && !fib_good_nh(nexthop_nh)))
			continue;

		if (saddr && fib_nh_saddr(net, fi, nexthop_nh, genid) == saddr)
			nh_score += 2;
		if (hash <= nh_upper_bound)
			nh_score++;
		if (score < nh_score) {
			res->nh_sel = nhsel;
			res->nhc = &nexthop_nh->nh_common;
			if (nh_score == 3 || (!saddr && nh_score == 1))
				return;
			score = nh_score;
		}

	} endfor_nexthops(fi)
```

- 函数开头对 `res->fi->nh` 非 NULL(nexthop 对象)的情形直接转 `nexthop_path_fib_result()`,下面只看 legacy `fib_nh[]`。`nh_upper_bound` 是 `fib_create_info()` 末尾算出的**加权前缀和**(第 i 个下一跳 = 前 i+1 个 `weight` 之和 × 常数),因此 `hash <= upper_bound` 第一次成立处即按权重选中的成员;`-1` 是 `ignore_routes_with_linkdown` 下无载波成员的哨兵,`use_neigh` 时还要求邻居可达。
- 评分机制解决"调用方已指定源地址"的问题:某下一跳的源地址(`nh_saddr` 缓存,按 `dev_addr_genid` 校验)等于请求的 `saddr` 得 2 分,压过哈希选中的 1 分,两者兼得 3 分直接返回 —— 这保证 `bind()` 到某地址的 socket 一定从该地址的设备出去。
- 外层 `fib_select_path()`(§3.5)只在 `fib_info_num_path(fi) > 1` 时算哈希,且 `flowi4_oif` 非零时整个跳过(`SO_BINDTODEVICE` 优先于多路径)。

### 4.5 `net/ipv4/route.c:653(update_or_create_fnhe)` —— 例外的建立

```c
	genid = fnhe_genid(dev_net(nhc->nhc_dev));
	hval = fnhe_hashfun(daddr);
	spin_lock_bh(&fnhe_lock);
	/* ... nhc_exceptions 为空时 kzalloc_objs(FNHE_HASH_SIZE, GFP_ATOMIC) 懒分配 ... */
	hash = rcu_dereference(nhc->nhc_exceptions) + hval;
	/* ... for (depth = 0, fnhe = hash->chain; fnhe; fnhe = fnhe->fnhe_next, depth++)
	 *     if (fnhe->fnhe_daddr == daddr) break;  沿桶链找同 daddr 的例外 ... */
	if (fnhe) {				/* 已有:就地刷新,并同步到已缓存的 rtable */
		if (gw)
			fnhe->fnhe_gw = gw;
		if (pmtu) {
			fnhe->fnhe_pmtu = pmtu;
			fnhe->fnhe_mtu_locked = lock;
		}
		fnhe->fnhe_expires = max(1UL, expires);
		rt = rcu_dereference(fnhe->fnhe_rth_input);	/* fnhe_rth_output 同理 */
		if (rt)
			fill_route_from_fnhe(rt, fnhe);
	} else {
		/* Randomize max depth to avoid some side channels attacks. */
		int max_depth = FNHE_RECLAIM_DEPTH +
				get_random_u32_below(FNHE_RECLAIM_DEPTH);

		while (depth > max_depth) {	/* 超深则淘汰最旧 */
			fnhe_remove_oldest(hash);
			depth--;
		}
		/* ... 分配 fnhe 挂到链头,并把 nhc_rth_input 与所有 CPU 的
		 * nhc_pcpu_rth_output 标为 DST_OBSOLETE_KILL ... */
	}
	fnhe->fnhe_stamp = jiffies;
out_unlock:
	spin_unlock_bh(&fnhe_lock);
```

- 全局单锁 `fnhe_lock` 保护所有 fnhe 链 —— 写入频率极低(只在 PMTU/重定向变化时),读侧完全无锁(`find_exception()` 用 `rcu_dereference`);`GFP_ATOMIC` 是因为调用方可能在软中断(转发路径处理 ICMP)里。
- 链深上限随机化(5~9)是为了防止通过哈希碰撞推断内核行为(源码注释 "side channels")。
- 新建例外时把下一跳上的通用缓存标 `DST_OBSOLETE_KILL`,而 `rt_cache_valid()` 要求 `FORCE_CHK`,所以下次查找会落入 `fnhe_rth_*` 槽位,新 `rtable` 带上 PMTU/网关信息;`fnhe_genid` 在 `rt_bind_exception()` 里比对,`/proc/sys/net/ipv4/route/flush` 会 `fnhe_genid_bump()` 让所有例外失效。

### 4.6 `net/ipv6/route.c:2272(ip6_pol_route)` —— IPv6 查找主体

```c
	int strict = flags & (RT6_LOOKUP_F_IFACE | RT6_LOOKUP_F_IGNORE_LINKSTATE);
	if (READ_ONCE(net->ipv6.devconf_all->forwarding) == 0)
		strict |= RT6_LOOKUP_F_REACHABLE;		/* 主机模式:网关必须可达 */
	rcu_read_lock();
	fib6_table_lookup(net, table, oif, fl6, &res, strict);
	if (res.f6i == net->ipv6.fib6_null_entry)
		goto out;
	fib6_select_path(net, &res, fl6, oif, have_oif_match, skb, strict);
	/*Search through exception table */
	rt = rt6_find_cached_rt(&res, &fl6->daddr, &fl6->saddr);
	if (rt) {
		goto out;
	} else if (unlikely((fl6->flowi6_flags & FLOWI_FLAG_KNOWN_NH) &&
			    !res.nh->fib_nh_gw_family)) {
		rt = ip6_rt_cache_alloc(&res, &fl6->daddr, NULL);	/* RTF_CACHE 副本 */
		if (rt) {
			rt6_uncached_list_add(rt);
			rcu_read_unlock();
			return rt;
		}
	} else {					/* Get a percpu copy */
		local_bh_disable();
		rt = rt6_get_pcpu_route(&res);
		if (!rt)
			rt = rt6_make_pcpu_route(net, &res);
		local_bh_enable();
	}
out:
	if (!rt)
		rt = net->ipv6.ip6_null_entry;
	if (!(flags & RT6_LOOKUP_F_DST_NOREF))
		ip6_hold_safe(net, &rt);
	rcu_read_unlock();
	return rt;
```

- 与 IPv4 不同,IPv6 的"路由对象生成"与"表查找"是**两个层次**:`fib6_table_lookup()` 只产出 `fib6_result`,由 `ip6_pol_route()` 统一做例外查询与 per-CPU 副本生成,规则层(`fib6_rule_lookup()`)直接拿 `rt6_info`。
- `devconf_all->forwarding == 0` 时强制 `RT6_LOOKUP_F_REACHABLE`:主机模式下网关必须邻居可达,否则回退到其他路由(相当于 IPv4 `fib_multipath_use_neigh` 的全局强制版)。
- `local_bh_disable()` 保护 per-CPU 指针访问(`rt6_get_pcpu_route()` 中 `raw_cpu_ptr`);IPv4 的 `__mkroute_output()` 省略了这一步,靠外层 `rcu_read_lock()` 在非 PREEMPT_RT 下隐式关抢占,即便读错 CPU 的槽位也会被 `rt_cache_valid()`/`dst_hold_safe()` 过滤掉(推测)。`RT6_LOOKUP_F_DST_NOREF` 下,`ip6_rt_cache_alloc()` 返回的对象仍带引用(注释说明),因为 `rt6_uncached_list_add()` 不消耗引用;per-CPU 命中的副本则不取引用,调用方必须在 RCU 区间内用完。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `CONFIG_IP_ADVANCED_ROUTER` | 开启 `IP_MULTIPLE_TABLES`/`IP_ROUTE_MULTIPATH`/`IP_ROUTE_VERBOSE`/`IP_FIB_TRIE_STATS` 的前提 | `net/ipv4/Kconfig:15` |
| `CONFIG_IP_MULTIPLE_TABLES` | 策略路由:启用 `net/core/fib_rules.c`(`select FIB_RULES`)、`net/ipv4/fib_rules.c`,`FIB_TABLE_HASHSZ = 256`,`fib_lookup()` 走 `__fib_lookup()`;关闭时 `fib_get_table()` 退化为数组直取 | `include/net/ip_fib.h:316` 与 `:374` 的两个 `fib_lookup()` |
| `CONFIG_IP_ROUTE_MULTIPATH` | 等价多路径:启用 `fib_select_multipath()`、`fib_multipath_hash()`、`RTA_MULTIPATH` 解析、`nhc_weight`/`nhc_upper_bound` | `net/ipv4/fib_semantics.c:2191` |
| `CONFIG_IP_ROUTE_VERBOSE` | 记录 martian source/destination 日志、重定向日志 | `ip_handle_martian_source()`、`ip_route_input_slow()` |
| `CONFIG_IP_ROUTE_CLASSID` | 路由 tag(`RTA_FLOW`):`fib_nh.nh_tclassid`、`fib4_rule.tclassid`、`dst.tclassid`、`/proc/net/rt_acct` | `net/ipv4/route.c:313(rt_acct_proc_show)` |
| `CONFIG_IP_FIB_TRIE_STATS` | `/proc/net/fib_triestat` 与 `trie_use_stats` | `net/ipv4/fib_trie.c:2617(fib_triestat_seq_show)` |
| `CONFIG_IP_MROUTE` | 多播路由:`ip_route_input_mc()` 中 `ip_mr_input`、`__mkroute_output()` 中 `ip_mr_output` | `net/ipv4/route.c:1786(ip_route_input_mc)` |
| `CONFIG_NET_L3_MASTER_DEV` / `CONFIG_DST_CACHE` | VRF(`fib_rule.l3mdev`、`l3mdev_update_flow()`、`fib_rule_get_table()` 取 `arg->table`)/ 隧道每 CPU 路由缓存(由 `NET_IP_TUNNEL` 等选中) | `include/net/fib_rules.h:128(fib_rule_get_table)`、`net/core/dst_cache.c` |
| `CONFIG_IPV6_MULTIPLE_TABLES` | IPv6 策略路由与 local 表(`fib6_local_tbl`) | `net/ipv6/fib6_rules.c` |
| `CONFIG_IPV6_SUBTREES` | 按源前缀路由:`fib6_node.subtree`、`fib6_info.fib6_src` | `include/net/ip6_fib.h:67(struct fib6_node)` |
| `CONFIG_IPV6_ROUTER_PREF` / `CONFIG_IPV6_ROUTE_INFO` | 路由器偏好(RFC 4191,`rt6_score_route()` 的 `m |= pref << 2`)/ 处理 RA 中的 `RTA_INFO` 路由信息选项 | `net/ipv6/route.c:774(rt6_score_route)`、`net/ipv6/route.c:993(rt6_route_rcv)` |

### 5.2 sysctl

| 路径 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `net.ipv4.route.flush`(只写) | `rt_cache_flush()` + `fnhe_genid_bump()` | `net/ipv4/route.c:3521(ipv4_sysctl_rtcache_flush)` |
| `net.ipv4.route.min_pmtu` / `mtu_expires` / `min_adv_mss` | PMTU 下限(低于则 `rt_mtu_locked`)、fnhe 过期时间(`DEFAULT_MTU_EXPIRES = 10 min`)、`ipv4_default_advmss()` 下限 | `DEFAULT_MIN_PMTU = 552`;`__ip_rt_update_pmtu()`;`net/ipv4/route.c:1369(ipv4_default_advmss)` |
| `net.ipv4.route.gc_thresh` / `max_size` / `gc_min_interval(_ms)` / `gc_timeout` / `gc_interval` / `gc_elasticity` | **IPv4 已无路由 GC**(见 §3.9),这些是历史遗留:`gc_thresh` 对应 `ipv4_dst_ops.gc_thresh`,但 `ipv4_dst_ops.gc == NULL`,`dst_alloc()` 不会调用;`gc_timeout` 仅被 `__ip_do_redirect()` 用作 fnhe 过期;其余无人读取 | `net/ipv4/route.c:3535` 的 `ipv4_route_table[]` |
| `net.ipv4.route.redirect_load` / `redirect_number` / `redirect_silence` / `error_cost` / `error_burst` | 发送 ICMP Redirect/错误的限流 | `ip_rt_send_redirect()`、`ip_error()` |
| `net.ipv4.conf.*.rp_filter` / `accept_local` | 反向路径过滤(0 关/1 严格/2 松散);是否接受源地址为本机地址的包 | `fib_validate_source()`、`__fib_validate_source()` |
| `net.ipv4.conf.*.route_localnet` / `bc_forwarding` / `ignore_routes_with_linkdown` | 允许 127/8 在非 lo 上路由;广播转发;无载波下一跳视为不可用(`nhc_upper_bound == -1`) | `ip_route_input_slow()`、`__mkroute_output()`;`fib_sync_down_dev()`、`fib_select_multipath()` |
| `net.ipv4.fib_multipath_hash_policy`(0–3)/ `fib_multipath_hash_fields` | 多路径哈希策略与策略 3 的字段掩码 `FIB_MULTIPATH_HASH_FIELD_*` | `fib_multipath_hash()`、`fib_multipath_custom_hash_*()` |
| `net.ipv4.fib_multipath_hash_seed` / `fib_multipath_use_neigh` | 哈希种子(`user_seed`/`mp_seed`);选择下一跳时要求邻居可达 | `fib_multipath_hash_from_keys()`、`fib_select_multipath()` |
| `net.ipv4.fib_sync_mem` | trie 节点释放前 `tnode_free_size` 超过此值才 `synchronize_rcu()` | `net/ipv4/fib_trie.c:183` |
| `net.ipv4.ip_fwd_use_pmtu` | 转发时是否使用 `rt_pmtu` | `ip_dst_mtu_maybe_forward()` |
| `net.ipv6.route.gc_thresh` / `max_size` / `gc_min_interval(_ms)` / `gc_timeout` / `gc_interval` / `gc_elasticity` | IPv6 **真实生效**的 dst GC 参数 | `ip6_dst_gc()`、`net/ipv6/route.c:6611` 的 `ipv6_route_table_template[]` |
| `net.ipv6.route.flush` | `rt_genid_bump_ipv6()` | `ipv6_sysctl_rtcache_flush` |
| `net.ipv6.route.mtu_expires` / `min_adv_mss` / `skip_notify_on_dev_down` | 例外过期、MSS 下限、设备 down 时是否通知 | `rt6_age_examine_exception()` 等 |
| `net.ipv6.fib_multipath_hash_policy` / `fib_multipath_hash_fields` | IPv6 多路径哈希(默认 3 元组 `FIB_MULTIPATH_HASH_FIELD_DEFAULT_MASK`) | `rt6_multipath_hash()`、`net/ipv6/fib6_rules.c` 同名文件 `net/ipv6/sysctl_net_ipv6.c:214` |
| `net.ipv6.conf.all.forwarding` | 为 0 时查找强制 `RT6_LOOKUP_F_REACHABLE` | `ip6_pol_route()` |

### 5.3 `/proc` 节点

| 节点 | 内容 | 实现 |
| ---- | ---- | ---- |
| `/proc/net/route` | 旧式路由表(`Iface Destination Gateway Flags RefCnt Use Metric ...`),**每条 FIB 别名一行**而非缓存路由;`Flags` 为 `RTF_*`,`SpecDst` 为 `fib_prefsrc` | `fib_route_seq_show()`(`net/ipv4/fib_trie.c:2948`),由 `fib_proc_init()`(`:3017`)创建 |
| `/proc/net/fib_trie`、`/proc/net/fib_triestat` | 前者是整棵 trie 的结构(`|--` 缩进表示节点,`/32 host LOCAL` 等)与每叶子的别名;后者是 trie 统计(节点数、最大深度、`sizeof` 分布),需 `CONFIG_IP_FIB_TRIE_STATS` | `fib_trie_seq_show()`(`net/ipv4/fib_trie.c:2778`)、`fib_triestat_seq_show()`(`net/ipv4/fib_trie.c:2617`) |
| `/proc/net/rt_cache`、`/proc/net/stat/rt_cache` | 前者**只剩表头**(`rt_cache_seq_show()` 只在 `SEQ_START_TOKEN` 时打印一行,缓存路由不再全局枚举);后者是每 CPU `rt_cache_stat`:`in_slow_tot in_slow_mc in_no_route in_brd in_martian_dst in_martian_src out_slow_tot out_slow_mc`,其余列(`in_hit`、`gc_*`、`*_hlist_search`)固定为 0 | `net/ipv4/route.c:217(rt_cache_seq_show)`、`net/ipv4/route.c:270(rt_cpu_seq_show)` |
| `/proc/net/rt_acct` | `CONFIG_IP_ROUTE_CLASSID` 下按 tclassid 的收发字节/包计数 | `net/ipv4/route.c:313(rt_acct_proc_show)` |
| `/proc/net/ipv6_route` | 全部 `fib6_info`:`dst/plen prefsrc gateway metric refcnt use flags dev` | `ipv6_route_seq_show()`(`net/ipv6/ip6_fib.c:2841`),创建于 `net/ipv6/route.c:6825` |

`/proc/net/route` 与 `ip route` 的差异:前者遍历 trie 打印 `fib_alias`(包括 local 表、`linkdown`/`dead` 条目),后者经 netlink dump(`inet_dump_fib()`)还能附带 `RTA_MULTIPATH`、metrics、`offload` 标志与 fnhe。没有 `/proc/net/fib_trie6` 这个文件。

## 6. 与其他模块的交互

- **IP 层输入/输出**(整体定位见 [00-net-overview.md](./00-net-overview.md)):`ip_rcv_finish()` → `ip_route_input_noref()`;`ip_queue_xmit()`/`ip_send_icmp()`/`udp` 发送 → `ip_route_output_flow()`;`ip_forward()` 消费 `IPSB_DOREDIRECT`/`IPSB_MULTIPATH`;`ip_output`/`ip_mc_output`/`ip_local_deliver`/`ip_forward` 作为 `dst.input`/`dst.output`。见 [06-net-ip.md](./06-net-ip.md)。
- **邻居子系统**:`rt_gw4`/`rt_gw6` 是 `ipv4_neigh_lookup()`/`ip6_neigh_lookup()` 的查找键;`rt_set_nexthop()` 不解析邻居,推迟到 `ip_finish_output2()`;`__ip_do_redirect()` 需要 `NUD_VALID` 邻居;`dst_confirm_neigh()`/`ops->confirm_neigh`。见 [08-net-neighbour.md](./08-net-neighbour.md)。
- **传输层**:`sk_dst_cache` 与 `sk_dst_check()`(`dst->ops->check` = `ipv4_dst_check`/`ip6_dst_check`);ICMP `Frag Needed` 经 `net/ipv4/icmp.c:1641(ipv4_update_pmtu)`/`net/ipv6/icmp.c:82(ip6_update_pmtu)` 更新 fnhe/例外,再由 `ipv4_sk_update_pmtu()`/`ip6_sk_update_pmtu()` 刷新 socket 的缓存路由;`dst_metric_advmss()`/`dst_metric_rtt()` 供 TCP 初始化。见 [09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md)。
- **netfilter**:在 `ip_route_input_slow()` 之前由 `ip_rcv()` 的 `PREROUTING` 决定是否进入;`ip_rt_get_source()` 为 SNAT 后的 ICMP 提供 `fib_result_prefsrc`;`dst.tclassid` 配合 `CONFIG_IP_ROUTE_CLASSID`/tc 过滤器。见 [13-net-netfilter.md](./13-net-netfilter.md)。
- **rtnetlink 控制面**:`RTM_NEWROUTE`/`DELROUTE`/`GETROUTE` 处理器由 `ip_fib_init()` 注册(`fib_rtnl_msg_handlers`,`RTNL_FLAG_DOIT_PERNET`),`RTM_NEWRULE`/`DELRULE` 由 `net/core/fib_rules.c` 的 `fib_nl_newrule()`/`fib_nl_delrule()` 处理,`RTM_*NEXTHOP` 由 `net/ipv4/nexthop.c` 注册;`rtmsg_fib()`/`fib_notify()`/`nexthop_notify()` 的多播由 05 篇讲分发。见 [05-net-netlink.md](./05-net-netlink.md)。
- **socket 层**:`inet_sk_init_flowi4()`/`flowi4_init_output()` 从 `sk_bound_dev_if`/`sk_mark`/`inet_tos` 构造查找键;`ip_route_output_ports()`/`ip_route_output()` 包装。见 [04-net-socket.md](./04-net-socket.md)。
- **设备与地址管理**:`devinet_init()`/`fib_add_ifaddr()` 自动路由;`fib_netdev_notifier`/`fib_inetaddr_notifier` 监听设备事件;`net_device->fib_nh_head` 是按设备索引的 `fib_nh` 哈希,`fib_sync_*()` 据此遍历。见 [02-net-device.md](./02-net-device.md)。
- **RCU**:FIB 查找全程 `rcu_read_lock()`;`fib_alias`/`fib_info`/`fib_rule`/`key_vector` 经 `kfree_rcu()`/`call_rcu_hurry()` 回收;`dst` 用 `rcuref_t` 引用计数(`rcuref_get`/`rcuref_put`);`fib_notifier` 注册用 `fib_seq_sum()` 比对序列号保证 dump 与通知无缝衔接。见 [20-rcu.md](../sync/20-rcu.md)。
- **per-CPU 与锁**:`nhc_pcpu_rth_output`、`rt_uncached_list`、`dst_cache_pcpu` 都是 per-CPU 结构;`fnhe_lock`/`rt6_exception_lock` 是全局 `spin_lock_bh`,`fib_table_hash_lock`/`tb6_lock` 保护表/树结构,`rtnl_net_lock()` 串行化配置;`nh_res_table_upkeep_dw` 是 `delayed_work`。见 [55-percpu-sync.md](../sync/55-percpu-sync.md)、[21-workqueue.md](../sync/21-workqueue.md)。
- **net namespace**:每 netns 独立的 `fib_table_hash`、`rules_ops`、`rt_genid`、`fnhe_genid`、`nexthop.rb_root`;`fib_net_init()`/`fib_net_exit()` 与 `fib4_rules_init()` 是 pernet 操作;`fib_rule.fr_net`/`fib_info.fib_net` 标记归属,`fib_sync_down_addr()` 用 `net_eq()` 过滤。见 [59-namespace.md](../process/59-namespace.md)。
- **lwtunnel / xfrm / 隧道**(只提调用点,不展开):`nhc_lwtstate` 由 `fib_nh_common_init()` 经 `lwtunnel_build_state()` 构造,`lwtunnel_set_redirect()` 改写 `dst.input/output`;`ip_route_output_flow()` 末尾的 `xfrm_lookup_route()` 与 `xfrm4_route_forward()`(输入转发前)把 `xfrm_dst` 套在 `rtable` 上,`ipv4_dst_check()` 的 `cookie` 即 xfrm 的 `policy->index`;`dst_cache` 由 `ip_tunnel`、`vxlan`、`geneve`、`sit` 等使用(`ip_tunnel_init_flow()` + `dst_cache_get_ip4()` + `ip_route_output_flow()`)。

## 7. 参考资料

- `Documentation/networking/fib_trie.rst` —— LC-trie 的设计与 `slen`/`pos`/`bits` 含义
- `Documentation/networking/nexthop-group-resilient.rst` —— resilient nexthop group 的桶迁移与定时器
- `Documentation/networking/ip-sysctl.rst` —— `route/*`、`fib_multipath_*`、`rp_filter` 等条目
- `Documentation/networking/ipv6.rst`、`Documentation/networking/vrf.rst` —— IPv6 路由与 sysctl 概览;`l3mdev` 与 `ip rule ... l3mdev`
- `Documentation/RCU/rcu_dereference.rst`、`Documentation/RCU/rcuref.rst`、`Documentation/core-api/workqueue.rst` —— FIB 查找依赖的 RCU 原语与 `rcuref_t`;`nh_res_table_upkeep_dw` 所用的 delayed workqueue
- 相关文档:[06-net-ip.md](./06-net-ip.md)(路由结果的消费者)、[05-net-netlink.md](./05-net-netlink.md)(`RTM_*ROUTE`/`RULE`/`NEXTHOP` 分发)、[08-net-neighbour.md](./08-net-neighbour.md)(`rt_gw4` 如何变成 ARP 请求)、[09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md)、[13-net-netfilter.md](./13-net-netfilter.md)、[20-rcu.md](../sync/20-rcu.md)(无锁读的基础)、[59-namespace.md](../process/59-namespace.md)(每 netns 独立的 FIB 与规则)
