# 13 netfilter 与连接跟踪

> **对应源码**:`net/netfilter/core.c`、`include/linux/netfilter.h`、`include/uapi/linux/netfilter.h`、`net/netfilter/nf_conntrack_core.c`、`net/netfilter/nf_conntrack_proto.c`、`net/netfilter/nf_conntrack_proto_tcp.c`、`net/netfilter/nf_conntrack_proto_udp.c`、`net/netfilter/nf_conntrack_proto_icmp.c`、`net/netfilter/nf_conntrack_proto_icmpv6.c`、`net/netfilter/nf_conntrack_proto_generic.c`、`net/netfilter/nf_conntrack_ecache.c`、`net/netfilter/nf_conntrack_seqadj.c`、`net/netfilter/nf_conntrack_helper.c`、`net/netfilter/nf_conntrack_expect.c`、`net/netfilter/nf_conntrack_ftp.c`、`net/netfilter/nf_conntrack_standalone.c`、`net/netfilter/nf_nat_core.c`、`net/netfilter/nf_nat_proto.c`、`net/netfilter/nf_nat_helper.c`、`net/netfilter/nf_nat_ftp.c`、`net/netfilter/x_tables.c`、`net/ipv4/netfilter/ip_tables.c`、`net/ipv4/netfilter/iptable_filter.c`、`net/ipv4/netfilter/iptable_nat.c`、`net/netfilter/nf_tables_core.c`、`net/netfilter/nf_tables_api.c`、`net/netfilter/nft_chain_filter.c`、`net/netfilter/nfnetlink.c`、`net/netfilter/nf_conntrack_netlink.c`、`net/netfilter/nf_queue.c`、`net/netfilter/nf_log.c`、`net/netfilter/utils.c`
> **内核版本**:v7.3.9

## 1. 概述

netfilter(网络过滤器)是 Linux 内核在协议栈路径上预留的一组"钩子点"(hook point):IP 层在五个固定位置调用 `NF_HOOK()`,把 `sk_buff` 连同 `nf_hook_state`(钩子号、netns、入/出设备、socket、`okfn`)交给按优先级排好序的钩子函数链,由它们决定包是继续(`NF_ACCEPT`)、丢弃(`NF_DROP`)、被接管(`NF_STOLEN`)还是送到用户态(`NF_QUEUE`)。钩子框架本身(`net/netfilter/core.c`)是协议无关的;在它之上,本篇讲四件事:

1. **连接跟踪(conntrack)**:在 `PRE_ROUTING`/`LOCAL_OUT` 用五元组(源/目的地址、协议、端口、ICMP id/type)查哈希表,为每条"连接"维护一个 `struct nf_conn`,交给 L4 协议状态机(TCP 窗口与标志检查、UDP 双向超时、ICMP 差错关联)更新状态与超时,并在包离开本机的最后一个钩子(`LOCAL_IN`/`POST_ROUTING`)把新连接**确认**(confirm)进哈希表;
2. **NAT**:基于 conntrack 的 reply tuple 改写数据包——`PRE_ROUTING`/`LOCAL_OUT` 做 DNAT,`LOCAL_IN`/`POST_ROUTING` 做 SNAT,并负责改写后的校验和、重新路由,以及 FTP 这类把地址写进载荷的协议的"应用层网关"(helper);
3. **xtables/iptables 与 nftables**:两个用户态前端。iptables 用 `ipt_do_table()` 顺序遍历线性规则数组;nftables 用 `nft_do_chain()` 遍历编译后的 rule blob 并求值表达式;两者最终都只是注册到钩子链上的 `nf_hook_ops`;
4. **控制面**:nfnetlink(`NETLINK_NETFILTER`)的消息/批次分发,以及 ctnetlink 对 conntrack 表的增删查与事件订阅。

```mermaid
flowchart TD
    subgraph RX["接收路径(见 03-net-tx-rx.md / 06-net-ip.md)"]
        L2["__netif_receive_skb_core"] --> ING["nf_ingress(): NF_NETDEV_INGRESS / NF_INET_INGRESS"]
        ING --> H1["NF_INET_PRE_ROUTING<br/>defrag(-400) raw(-300) conntrack(-200) mangle(-150) DNAT(-100)"]
        H1 --> RT["ip_rcv_finish: 路由查找"] --> LI["ip_local_deliver"]
        LI --> H2["NF_INET_LOCAL_IN<br/>filter(0) security(50) SNAT(100) confirm(INT_MAX)"]
        RT --> FW["ip_forward"] --> H3["NF_INET_FORWARD: filter(0) security(50)"]
    end
    subgraph TX["发送路径"]
        L4["TCP/UDP/RAW → ip_local_out"] --> H4["NF_INET_LOCAL_OUT<br/>raw(-300) conntrack(-200) mangle(-150) DNAT(-100) filter(0)"]
        H4 --> OUT["ip_output"]
        FW --> OUT
        OUT --> H5["NF_INET_POST_ROUTING<br/>mangle(-150) SNAT(100) confirm(INT_MAX)"]
        H5 --> FIN["ip_finish_output → dev_queue_xmit"] --> EG["nf_hook_egress(): NF_NETDEV_EGRESS"]
    end
    H1 -.-> CT["nf_conntrack_in → nf_conn / L4 状态机"]
    H4 -.-> CT
    H2 -.-> CF["nf_confirm → __nf_conntrack_confirm"]
    H5 -.-> CF
    H1 -.-> NAT["nf_nat_inet_fn → nf_nat_setup_info / nf_nat_manip_pkt"]
    H5 -.-> NAT
    H2 -.-> XT["ipt_do_table / nft_do_chain"]
    H3 -.-> XT
    H4 -.-> XT
    CT -.->|"ctinfo / skb->_nfct"| XT
    XT -.->|"-j SNAT/DNAT 或 nft nat 链"| NAT
```

先记住一个贯穿全文的事实:**钩子函数看到的"连接"只是 `skb->_nfct` 里编码的一个指针加 3 位 `ctinfo`**(§2.2)。conntrack 在 `PRE_ROUTING`/`LOCAL_OUT` 把它填上,后面的 filter/NAT 钩子只读不查表;而 NAT 决策(`nf_nat_setup_info()`)改的是 conntrack 的 **reply tuple**,数据包改写(`nf_nat_manip_pkt()`)在每个钩子上按"要变成另一个方向的模样"即时完成。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct nf_hook_ops` | **注册用**描述:`hook` 函数、`pf`、`hooknum`、`priority`(升序)、`priv`、`dev`(仅 netdev 钩子)、`hook_ops_type`(`NF_HOOK_OP_NF_TABLES`/`BPF`/`NFT_FT`/`NAT`) | `include/linux/netfilter.h:99` |
| `struct nf_hook_state` | **单次调用**的上下文:`hook`、`pf`、`in`、`out`、`sk`、`net`、`okfn`;v7.3.9 没有 `hook_index` 字段 | `include/linux/netfilter.h:78` |
| `struct nf_hook_entry` | **数据路径**用的极简条目:`hook` + `priv` | `include/linux/netfilter.h:114` |
| `struct nf_hook_entries` | 某个(钩子点 × netns)的全部钩子:`num_hook_entries` + `hooks[]`,尾部隐藏 `orig_ops[]` 与 RCU 头 | `include/linux/netfilter.h:124` |
| `struct netns_nf` | 每 netns 的钩子头:`hooks_ipv4[5]`、`hooks_ipv6[5]`、`hooks_arp[3]`、`hooks_bridge[5]`、`hook_base_seq` | `include/net/netns/netfilter.h:11` |
| `enum nf_inet_hooks` | `NF_INET_PRE_ROUTING`/`LOCAL_IN`/`FORWARD`/`LOCAL_OUT`/`POST_ROUTING`/`INGRESS` | `include/uapi/linux/netfilter.h:39` |
| `struct nf_conn` | 一条连接:`ct_general`(引用计数)、`tuplehash[2]`、`status`(`IPS_*`)、`timeout`、`zone`、`master`、`mark`/`secmark`、`ext`、`proto`(L4 私有数据) | `include/net/netfilter/nf_conntrack.h:74` |
| `struct nf_conntrack_tuple` | 五元组:`src{u3,u,l3num}` + `dst{u3,u,protonum,dir}` | `include/net/netfilter/nf_conntrack_tuple.h:37` |
| `struct nf_conntrack_tuple_hash` | 哈希链表节点 + tuple;`NF_CT_DIRECTION(h)` 取方向 | `include/net/netfilter/nf_conntrack_tuple.h:122` |
| `struct nf_conntrack_l4proto` | L4 协议的**元数据**:`l4proto`、`allow_clash`、`can_early_drop`、netlink 序列化、`print_conntrack`;v7.3.9 已无 `packet()` 回调 | `include/net/netfilter/nf_conntrack_l4proto.h:20` |
| `struct ip_ct_tcp` / `struct ip_ct_tcp_state` | TCP 私有:`seen[2]{td_end,td_maxend,td_maxwin,td_maxack,td_scale,flags}`、`state`、`last_*`、`retrans` | `include/linux/netfilter/nf_conntrack_tcp.h:8` |
| `struct nf_ct_ext` | 变长扩展区:`offset[NF_CT_EXT_NUM]` + `len` + `data[]` | `include/net/netfilter/nf_conntrack_extend.h:38` |
| `struct nf_conn_help` / `struct nf_conntrack_helper` | 每连接的 helper 实例(`helper`、`expectations`、`data[32]`)/ 注册的 helper(`name`、`help()`、`expect_policy[]`) | `include/net/netfilter/nf_conntrack_helper.h:64`、`include/net/netfilter/nf_conntrack_helper.h:35` |
| `struct nf_conntrack_expect` | 期望:`tuple`+`mask`、`master_tuple`、`master`、`expectfn`、`helper`/`assign_helper`、`timeout`、`saved_addr`/`saved_proto`(NAT 用) | `include/net/netfilter/nf_conntrack_expect.h:19` |
| `struct nf_conntrack_ecache` | 事件缓存:`cache`(待发事件位图)、`ctmask`/`expmask`(订阅掩码)、`missed`、`portid` | `include/net/netfilter/nf_conntrack_ecache.h:22` |
| `struct nf_conn_seqadj` / `struct nf_ct_seqadj` | 每方向的序列号修正:`correction_pos`、`offset_before`、`offset_after` | `include/net/netfilter/nf_conntrack_seqadj.h:14` |
| `struct xt_table` / `struct xt_table_info` | iptables 表(`valid_hooks`、`private`、`ops`、`priority`)/ 规则块(`hook_entry[]`、`underflow[]`、`jumpstack`、`entries[]`) | `include/linux/netfilter/x_tables.h:232`、`include/linux/netfilter/x_tables.h:257` |
| `struct ipt_entry` / `struct xt_action_param` | 一条 iptables 规则(`ip`、`target_offset`、`next_offset`、`counters`、`elems[]`)/ 匹配与目标的公共参数(`state`、`thoff`、`fragoff`、`hotdrop`) | `include/uapi/linux/netfilter_ipv4/ip_tables.h`、`include/linux/netfilter/x_tables.h:30` |
| `struct nft_chain` / `struct nft_base_chain` / `struct nft_chain_type` | nftables 链(`blob_gen_0/1`、`rules`、`table`)/ 基链(`ops`、`type`、`policy`、`stats`)/ 链类型(`hook_mask`、`hooks[]`、`ops_register`) | `include/net/netfilter/nf_tables.h:1135`、`include/net/netfilter/nf_tables.h:1240`、`include/net/netfilter/nf_tables.h:1176` |
| `struct nft_rule` / `struct nft_rule_dp` / `struct nft_rule_blob` | 控制面规则 / 数据平面规则(`is_last`、`dlen`、`handle`、`data[]`)/ 一条链编译后的 blob | `include/net/netfilter/nf_tables.h:995`、`include/net/netfilter/nf_tables.h:1066`、`include/net/netfilter/nf_tables.h:1086` |
| `struct nft_expr` / `struct nft_expr_ops` | 表达式(`ops` + `data`)/ 表达式操作(`eval`、`init`、`destroy`、`dump`、`size`) | `include/net/netfilter/nf_tables.h:409`、`include/net/netfilter/nf_tables.h:948` |
| `struct nft_regs` / `struct nft_pktinfo` | 20 个 32 位寄存器(前 4 个与 verdict 别名)/ 包信息(`skb`、`state`、`thoff`、`fragoff`、`tprot`) | `include/net/netfilter/nf_tables.h:122`、`include/net/netfilter/nf_tables.h:29` |
| `struct nf_queue_entry` | 送往用户态的包:`skb`、`state`、`hook_index`(重注入时从哪个钩子继续)、保存的路由键 | `include/net/netfilter/nf_queue.h:13` |

### 2.1 钩子表 `nf_hook_entries` 的内存布局

注册 API 用 `nf_hook_ops`(字段多、便于用户填写),数据路径用 `nf_hook_entry`(只有两个指针,缓存友好)。一次分配里同时放两者:

```text
kvzalloc: struct nf_hook_entries                       (net/netfilter/core.c:43 allocate_hook_entries_size)
┌──────────────────────────────────────────────────────┐
│ u16 num_hook_entries = n                             │
├──────────────────────────────────────────────────────┤
│ struct nf_hook_entry hooks[0..n-1] { hook, priv }    │ ◄── nf_hook_slow() 只顺序读这一段
├──────────────────────────────────────────────────────┤ ◄── nf_hook_entries_get_hook_ops(e) = &hooks[n]
│ const struct nf_hook_ops *orig_ops[0]                │     (慢路径:注销时按 ops 指针查找)
│ ...                                                  │
├──────────────────────────────────────────────────────┤
│ struct nf_hook_entries_rcu_head { rcu_head, *allocation } │ ◄── call_rcu 后 kvfree 整块
└──────────────────────────────────────────────────────┘
```

**为什么要两套指针**:`nf_hook_entry.hook` 可以被原地改写——注销时把它换成 `accept_all`、`orig_ops[i]` 换成 `&dummy_ops`(`net/netfilter/core.c:473(nf_remove_net_hook)`),正在遍历旧数组的 CPU 看到的仍是合法函数指针,不需要停机;`orig_ops` 只在注销/收缩时使用,所以放在尾部、不拖慢数据路径。

### 2.2 `struct nf_conn` 与 `skb->_nfct` 的编码

`skb->_nfct` 是一个 `unsigned long`:低 3 位(`NFCT_INFOMASK = 7`)存 `ctinfo`,其余位是 `struct nf_conn *` 指针(`include/linux/netfilter/nf_conntrack_common.h:24`)。这就是为什么 `nf_conntrack_cachep` 以 `NFCT_INFOMASK + 1` 对齐创建(`net/netfilter/nf_conntrack_core.c:2670`)——`struct nf_conn` 的地址低 3 位必为 0。

- `ctinfo`(枚举 `ip_conntrack_info`,`include/uapi/linux/netfilter/nf_conntrack_common.h:7`):`IP_CT_ESTABLISHED`(0)、`IP_CT_RELATED`(1,ICMP 差错或 expectation 派生)、`IP_CT_NEW`(2,首包)、`IP_CT_IS_REPLY`(3,方向位);`IP_CT_ESTABLISHED_REPLY`/`IP_CT_RELATED_REPLY` 是对应值 + 3;`IP_CT_UNTRACKED`(7)表示"查过,决定不跟踪",此时指针位为 0。`CTINFO2DIR()` 用 `ctinfo % IP_CT_IS_REPLY` 取方向。
- `status`(位图 `IPS_*`):`IPS_EXPECTED`、`IPS_SEEN_REPLY`(双向流量都见过)、`IPS_ASSURED`(不会被 early drop)、`IPS_CONFIRMED`(已在哈希表中)、`IPS_SRC_NAT`/`IPS_DST_NAT`、`IPS_SEQ_ADJUST`、`IPS_SRC_NAT_DONE`/`IPS_DST_NAT_DONE`、`IPS_DYING`、`IPS_FIXED_TIMEOUT`、`IPS_TEMPLATE`(是一个"模板"而非真实连接)、`IPS_HELPER`、`IPS_OFFLOAD`/`IPS_HW_OFFLOAD`。
- 引用计数 `ct_general.use`:哈希表持有 1、每个引用它的 skb 持有 1、作为 `master` 的每个 expectation 持有 1。`nf_ct_get()` 只解码**不加引用**;`nf_ct_put()`/`nf_conntrack_put()` 递减,归零时 `nf_ct_destroy()`。`skb->_nfct` 的复制必须走 `nf_copy()`/`nf_ct_attach()`,释放走 `nf_reset_ct()`(都在 `include/linux/skbuff.h:5154` 附近)。
- `tuplehash[IP_CT_DIR_ORIGINAL]`/`[IP_CT_DIR_REPLY]`:同一连接在哈希表中出现两次,一次按原始方向 tuple 哈希、一次按回复方向 tuple 哈希,因此任一方向的包都能一次查到。`nf_conntrack_tuple_hash.tuple.dst.dir` 记录这条链表节点对应的方向。

### 2.3 tuple:`nf_conntrack_man` 与 NAT 的分界

`struct nf_conntrack_tuple` 被刻意拆成"可被 NAT 改写的部分"(`src`,即 `struct nf_conntrack_man`:地址、端口/icmp id、`l3num`)和"固定的部分"(`dst`:地址、端口/`icmp.type`+`code`、`protonum`、`dir`)。NAT 改写源时只需替换 `src.u3`/`src.u`,改写目的时替换 `dst.u3`/`dst.u`;`nf_ct_invert_tuple()`(`net/netfilter/nf_conntrack_core.c:429`)对调 src/dst 并翻转 `dir`,ICMP/ICMPv6 则用 `invmap[]` 把 type 映射为 reply 类型(`net/netfilter/nf_conntrack_proto_icmp.c:43`)。哈希只覆盖到 `dst.protonum`(`hash_conntrack_raw()` 用 `offsetofend(..., dst.__nfct_hash_offsetend)`),`dir` 不参与,并把 `zone id` 和 `net_hash_mix(net)` 混进 siphash 密钥——不同 netns、不同 zone 的相同五元组天然落在不同桶。

### 2.4 扩展区 `nf_ct_ext`

`struct nf_conn` 本身不包含 acct/ecache/timeout/labels 等可选字段,它们按需挂到 `ct->ext`(`enum nf_ct_ext_id`:`NF_CT_EXT_HELPER`、`NAT`、`SEQADJ`、`ACCT`、`ECACHE`、`TSTAMP`、`TIMEOUT`、`LABELS`、`SYNPROXY`、`ACT_CT`)。`nf_ct_ext_add()`(`net/netfilter/nf_conntrack_extend.c:93`)用 `krealloc` 把新项追加到尾部并记录 `offset[id]`;`nf_ct_ext_find()` 就是 `ct->ext + ext->offset[id]`。两个约束:**只能在 confirm 之前添加**(`WARN_ON(nf_ct_is_confirmed(ct))`,否则无锁读者会看到指针搬家),以及添加 `NF_CT_EXT_HELPER` 时一次性分配到 `total_extension_size()`——因为 expectation 链表头的 `pprev` 会指进这块内存,之后不能再 `krealloc` 搬家。

## 3. 核心流程

### 3.1 钩子框架:从 `NF_HOOK` 到 `nf_hook_slow`

**调用点**。IPv4 的五处调用分别是:`net/ipv4/ip_input.c:618`(`ip_rcv()` → `NF_INET_PRE_ROUTING`,`okfn = ip_rcv_finish`)、`net/ipv4/ip_input.c:268`(`ip_local_deliver()` → `LOCAL_IN`)、`net/ipv4/ip_input.c:687`(`ip_sublist_rcv()` → `NF_HOOK_LIST`,GRO 批量)、`net/ipv4/ip_forward.c:162`(`ip_forward()` → `FORWARD`)、`net/ipv4/ip_output.c:120`(`__ip_local_out()` → `LOCAL_OUT`)、`net/ipv4/ip_output.c:421`(`ip_output()` → `NF_HOOK_COND(POST_ROUTING, cond = !IPSKB_REROUTED)`)。IPv6 在 `net/ipv6/ip6_input.c:351`/`:549`、`net/ipv6/ip6_output.c:248`/`:381`、`net/ipv6/ip6_output.c:692` 一一对应。设备层的 `NF_NETDEV_INGRESS`/`EGRESS` 不走 `NF_HOOK`,而是 `net/core/dev.c:6086(nf_ingress)` → `nf_hook_ingress()`(`include/linux/netfilter_netdev.h:19`)和 `nf_hook_egress()`(`include/linux/netfilter_netdev.h:86`),钩子头挂在 `net_device->nf_hooks_ingress/egress` 上(按设备),见 [03-net-tx-rx.md](./03-net-tx-rx.md)。

**`nf_hook()` 与 `NF_HOOK()`**(`include/linux/netfilter.h:234`、`:319`)。`nf_hook()` 的流程:

1. `CONFIG_JUMP_LABEL` 下,若 `pf`/`hook` 都是编译期常量且该钩子点的静态分支 `nf_hooks_needed[pf][hook]` 为 false,直接返回 1——没有任何钩子的系统只付一个 nop 的代价;
2. `rcu_read_lock()`,按 `pf` 从 `net->nf.hooks_ipv4[hook]`/`hooks_ipv6[hook]`/`hooks_arp[hook]`/`hooks_bridge[hook]` 取 `nf_hook_entries *`;
3. `nf_hook_state_init()` 填 `state`,调用 `nf_hook_slow(skb, &state, hook_head, 0)`;
4. 返回 1 表示"请调用者执行 `okfn`",其他值表示包已被钩子消费(或返回负 errno)。

`NF_HOOK()` = `ret = nf_hook(...); if (ret == 1) ret = okfn(...)`;`NF_HOOK_COND()` 多一个 `cond`,`cond` 为假时跳过钩子直接 `okfn`。**返回值约定**(源码注释里 RR 与 AK 的对话提醒你别过度信任它):负值 = 丢弃并给出 errno;0 = 被 queue/stolen/accept 但 `okfn` 已由别人调用或不再需要;`okfn` 的返回值原样透传。

**`nf_hook_slow()` 与 verdict**(`net/netfilter/core.c:626`,代码见 §4.1)。从下标 `s` 起逐个调用 `nf_hook_entry_hookfn()`,按 `verdict & NF_VERDICT_MASK` 分派:

| verdict | 值 | `nf_hook_slow` 的处理 |
| ------- | -- | --------------------- |
| `NF_DROP` | 0 | `kfree_skb_reason(skb, SKB_DROP_REASON_NETFILTER_DROP)`;返回 `NF_DROP_GETERR(verdict)`(高 16 位编码的 errno,`NF_DROP_ERR(x)`),为 0 时返回 `-EPERM` |
| `NF_ACCEPT` | 1 | 继续下一个钩子;全部通过返回 1 |
| `NF_STOLEN` | 2 | 返回 `NF_DROP_GETERR(verdict)`(通常 0);skb 归钩子所有(例如 `ipv4_conntrack_defrag` 把分片交给重组队列后返回 `NF_STOLEN`) |
| `NF_QUEUE` | 3 | `nf_queue(skb, state, s, verdict)` 把包和当前下标 `s` 交给用户态;若返回 1(`NF_VERDICT_FLAG_QUEUE_BYPASS` 且无监听者)则继续下一个钩子 |
| `NF_REPEAT` / `NF_STOP` | 4 / 5 | **内核钩子路径不处理**:落入 `default`,`WARN_ON_ONCE` 并返回 0。`NF_REPEAT` 只在用户态队列重注入 `nf_iterate()`(`net/netfilter/nfnetlink_queue.c:268`)里表示"重新执行当前钩子";`NF_STOP` 已废弃 |

`NF_DROP_REASON(skb, reason, err)`(`include/linux/netfilter.h:26`)是给内核钩子用的便捷写法:释放 skb 并返回 `(err << 16) | NF_STOLEN`,让 `nf_hook_slow` 走 `NF_STOLEN` 分支把 errno 带回给 `NF_HOOK` 的调用者(`nft_do_chain` 对 `NF_DROP` 就是这样做的)。

**批量路径 `NF_HOOK_LIST()`**(`include/linux/netfilter.h:330` → `nf_hook_slow_list()`,`net/netfilter/core.c:661`):对链表里每个 skb 单独 `nf_hook_slow(skb, state, e, 0)`,通过的放到临时 `sublist`,最后 `list_splice` 回原链表。好处是整批只做一次 `rcu_read_lock()` 和一次 `nf_hook_entries` 取值;注意被丢的 skb 不会进 `sublist`,调用者(`ip_list_rcv_finish()`)只看到幸存者。

**注册/注销**。`nf_register_net_hook()`(`net/netfilter/core.c:564`)→ `__nf_register_net_hook()`(`:398`):

1. `NFPROTO_INET` 的钩子会被展开:普通钩子同时注册到 IPv4 与 IPv6 两张表(后者失败则回滚前者);`NF_INET_INGRESS` 只走 `NFPROTO_INET` 分支,最终落到 `dev->nf_hooks_ingress`;
2. `nf_hook_entry_head()`(`:272`)按 `pf`/`hooknum`/`dev` 找到 `nf_hook_entries __rcu **pp`;
3. 持 `nf_hook_mutex`,`nf_hook_entries_grow(p, reg)`(`:97`,§4.2)分配**新数组**并把旧数组(跳过 `dummy_ops` 占位项)与 `reg` 按优先级归并,`hooks_validate()`(开 `CONFIG_DEBUG_MISC` 时)断言单调,`rcu_assign_pointer(*pp, new_hooks)` 后 `nf_hook_entries_free(p)` 用 `call_rcu` 释放旧数组;
4. `bump_hook_base_seq()` 推进 `net->nf.hook_base_seq`(供 `nfnetlink_hook` 的 dump 判断世代),`nf_static_key_inc()` 打开 `nf_hooks_needed` 静态分支,ingress/egress 钩子还要 `net_inc_ingress_queue()`/`net_inc_egress_queue()`(打开 `net/core/dev.c` 的 `ingress_needed_key`/`egress_needed_key`,让 `__netif_receive_skb_core()`/`__dev_queue_xmit()` 进入 tc/netfilter 处理段)。

注销 `nf_unregister_net_hook()`(`:536`)→ `__nf_unregister_net_hook()`(`:491`)**不能失败**,所以分两步:先 `nf_remove_net_hook()` 原地把目标槽位替换为 `accept_all`/`&dummy_ops`(§2.1),再 `__nf_hook_entries_try_shrink()`(`:227`)尝试分配一个去掉占位项的新数组(分配失败就带着占位项继续跑,下次再试;全部都是占位项时直接把头置 NULL)。因此注册/注销期间数据路径永远看到一致的数组,不需要任何读写锁——这正是 RCU 的典型用法([../sync/20-rcu.md](../sync/20-rcu.md))。`nf_hook_entries_insert_raw()`/`nf_hook_entries_delete_raw()`(`:190`/`:551`)是同一套 grow/shrink 去掉 mutex/静态分支处理的版本(调用者持自己的锁),专供 NAT 核心在 `nf_nat_register_fn()` 里把"查表钩子"插入自己的私有链(§3.5)。

> v7.3.9 中已无 `nf_hook_entries_active()`/`nf_hook_entries_get_hook()`,判断钩子链是否为空用 `e->num_hook_entries` 或静态分支;取 `orig_ops` 用 `nf_hook_entries_get_hook_ops()`(`include/linux/netfilter.h:145`)。

**钩子点与优先级**。IPv4 的优先级常量在 `include/uapi/linux/netfilter_ipv4.h:29`(`enum nf_ip_hook_priorities`),IPv6 的在 `include/uapi/linux/netfilter_ipv6.h:31`(`NF_IP6_PRI_*`,值相同,只是 `NF_IP6_PRI_LAST = INT_MAX` 用于 confirm)。常驻用户的分布如下:

| 优先级常量 | 值 | 典型注册者 |
| ---------- | -- | ---------- |
| `NF_IP_PRI_RAW_BEFORE_DEFRAG` | -450 | `iptables -t raw` 且 `raw_before_defrag=1`(`net/ipv4/netfilter/iptable_raw.c:28`) |
| `NF_IP_PRI_CONNTRACK_DEFRAG` | -400 | `ipv4_conntrack_defrag()`(`net/ipv4/netfilter/nf_defrag_ipv4.c:92`),IPv6 为 `ipv6_defrag()` |
| `NF_IP_PRI_RAW` | -300 | `raw` 表(`-j CT --notrack`、`--zone`);nftables `priority raw` 链 |
| `NF_IP_PRI_CONNTRACK` | -200 | `ipv4_conntrack_in()`/`ipv4_conntrack_local()`(`net/netfilter/nf_conntrack_proto.c:242`) |
| `NF_IP_PRI_MANGLE` | -150 | `mangle` 表 |
| `NF_IP_PRI_NAT_DST` | -100 | DNAT:`nf_nat_ipv4_pre_routing()`/`nf_nat_ipv4_local_fn()`(`net/netfilter/nf_nat_proto.c:587`/`:730`) |
| `NF_IP_PRI_FILTER` | 0 | `filter` 表(`net/ipv4/netfilter/iptable_filter.c:28`),nftables 默认 |
| `NF_IP_PRI_SECURITY` | 50 | `security` 表 |
| `NF_IP_PRI_NAT_SRC` | 100 | SNAT:`nf_nat_ipv4_out()`/`nf_nat_ipv4_local_in()` |
| `NF_IP_PRI_CONNTRACK_HELPER` | 300 | 预留给用户态 helper(`NF_CT_HELPER_F_USERSPACE` 场景) |
| `NF_IP_PRI_CONNTRACK_CONFIRM` | `INT_MAX` | `nf_confirm()`;synproxy 挂在 `CONFIRM - 1` |

ARP 有 3 个钩子(`NF_ARP_IN/OUT/FORWARD`,`include/uapi/linux/netfilter_arp.h:15`),桥有 6 个(多一个 `NF_BR_BROUTING`,`include/uapi/linux/netfilter_bridge.h:21`),表头分别在 `net->nf.hooks_arp[]`/`hooks_bridge[]`。nftables 自定义优先级数值可以直接指定,但 `nft_chain_parse_hook()`(`net/netfilter/nf_tables_api.c:2552`)禁止 NAT 类型链使用 `<= NF_IP_PRI_CONNTRACK` 的优先级——NAT 必须在 conntrack 之后看到包。

### 3.2 conntrack:按需注册、查找、状态机、确认、GC

**按需注册**。conntrack 的四个 IPv4 钩子(`ipv4_conntrack_ops[]`,`net/netfilter/nf_conntrack_proto.c:242`)不是模块加载时就挂上的:第一个需要 conntrack 的用户(iptables 的 `state`/`conntrack`/`nat` 匹配或 nat 表、`xt_CT`、nft `ct` 表达式、`enable_hooks=1` 模块参数等)调用 `nf_ct_netns_get(net, NFPROTO_INET)`(`:587`),`nf_ct_netns_do_get()`(`:443`)对 `cnet->users4`/`users6` 计数,**首次**才 `nf_defrag_ipv4_enable()`(注册 -400 的重组钩子)并 `nf_register_net_hooks()`;最后一个用户 `nf_ct_netns_put()` 时反向注销。这样做的原因是 conntrack 对每个 skb 都有可观的固定开销,不用它的系统不应付费。

**输入:`nf_conntrack_in()`**(`net/netfilter/nf_conntrack_core.c:2004`,§4.3):

```text
PRE_ROUTING: ipv4_conntrack_defrag(-400, 分片→NF_STOLEN) → ipv4_conntrack_in(-200);LOCAL_OUT 同构
        ▼
nf_conntrack_in
  ├─ skb 已带非模板 ct,或 ctinfo == IP_CT_UNTRACKED(raw 表 --notrack) → NF_ACCEPT
  ├─ get_l4proto(): ipv4_get_l4proto / ipv6_get_l4proto → dataoff, protonum(失败 → 不跟踪,ACCEPT)
  ├─ ICMP/ICMPv6 → nf_conntrack_handle_icmp → nf_conntrack_icmpv4_error / icmpv6_error:
  │      差错报文取内层 IP 头 → nf_conntrack_inet_error():内层 tuple 取反映查找
  │      命中 → nf_ct_set(skb, ct, IP_CT_RELATED[_REPLY]);未命中 → 不跟踪
  ├─ resolve_normal_ct:
  │      nf_ct_get_tuple → hash_conntrack_raw → __nf_conntrack_find_get(含 reply zone id 的第二次查找)
  │      未命中 → init_conntrack:__nf_conntrack_alloc(SLAB_TYPESAFE_BY_RCU)→ 添加 timeout/acct/tstamp/
  │                labels/ecache 扩展 → nf_ct_find_expectation(IPS_EXPECTED、继承 master 的
  │                mark/helper)或 __nf_ct_try_assign_helper(tmpl)→ refcount_set(1)
  │      命中 → 按 NF_CT_DIRECTION(h)/IPS_SEEN_REPLY/IPS_EXPECTED 决定 ctinfo
  ├─ nf_conntrack_handle_packet: switch(protonum) → nf_conntrack_tcp_packet / udp / icmp / icmpv6 /
  │      sctp / gre,其余 generic_packet();返回 ≤0 表示无效(nf_ct_put、清 skb->_nfct;
  │      -NF_REPEAT 表示 TCP 要求重新建连接 → goto repeat)
  └─ 首次 IP_CT_ESTABLISHED_REPLY → IPS_SEEN_REPLY + 缓存 IPCT_REPLY 事件
```

**查找**。`____nf_conntrack_find()`(`:753`)在 `rcu_read_lock()` 下遍历 `hlist_nulls` 链:遇到过期项顺手 `nf_ct_gc_expired()`;匹配用 `nf_ct_key_equal()`(`:704`)——tuple 相等、zone 相等、**已 confirm**、同一 netns 四个条件。`__nf_conntrack_find_get()`(`:792`)找到后 `refcount_inc_not_zero()` 再复查 key(`SLAB_TYPESAFE_BY_RCU` 允许对象在被回收后立刻重用,引用计数可能对一条"新"连接成功)。链表末尾的 nulls 值不等于桶号说明遍历中表被扩容,`search_restart` 计数并重来。锁是 `nf_conntrack_locks[1024]`(`CONNTRACK_LOCKS`)按桶取模共享,`nf_conntrack_lock()`(`:104`)配合 `nf_conntrack_locks_all` 标志让扩容时的"锁全部"与正常"锁一个"之间用 acquire/release 配对避免自旋。

**状态机与超时**。每个 L4 协议在自己的 `*_packet()` 中更新 `ct->proto` 并用 `nf_ct_refresh_acct()` 刷新 `ct->timeout`(`__nf_ct_refresh_acct()`,`:2090`:未 confirm 时存相对值,confirm 时再加 `nfct_time_stamp`;`IPS_FIXED_TIMEOUT` 时不刷新)。**v7.3.9 没有每连接定时器**,`death_by_timeout()` 已不存在:超时由 `gc_worker()`(`:1499`,`system_power_efficient_wq` 上的 `delayed_work`)从 `next_bucket` 起逐桶扫描,`nf_ct_is_expired()` 为真的条目交给 `nf_ct_gc_expired()` → `nf_ct_kill()`;扫描一轮的时间上限 `GC_SCAN_MAX_DURATION`(10ms),下次唤醒间隔根据本轮见到的平均剩余超时自适应(1s~60s)。

**确认**。钩子 `nf_confirm()`(`net/netfilter/nf_conntrack_proto.c:134`,§4.6)挂在 `LOCAL_IN` 与 `POST_ROUTING` 的 `INT_MAX` 优先级,先执行 helper 的 `help()` 与 `nf_ct_seq_adjust()`,再 `nf_conntrack_confirm()`(`include/net/netfilter/nf_conntrack_core.h:55` 的内联包装)→ `__nf_conntrack_confirm()`(`net/netfilter/nf_conntrack_core.c:1179`,§4.4):对原始/回复两个桶加锁、检查重复(`nf_ct_key_equal`)、链长超限(`MIN_CHAINLEN + random < 80`)则丢、`IPS_DYING` 则丢;通过后 `ct->timeout += nfct_time_stamp`、`__nf_conntrack_insert_prepare()` 把引用计数加 1(skb 的 1 + 哈希表的 1 = 2)、`__nf_conntrack_hash_insert()` 挂入两条链,**最后**才 `set_bit(IPS_CONFIRMED_BIT)`(无锁查找依赖这个顺序)。`out:` 标签处理冲突:`nf_ct_resolve_clash()`(`:1145`)先看 L4 的 `allow_clash`(UDP/ICMP/ICMPv6/GRE/generic 允许,TCP/SCTP 不允许),`__nf_ct_resolve_clash()` 尝试把 skb 重新挂到赢家的 ct 上,`nf_ct_resolve_clash_harder()` 处理 NAT 元组冲突;都不行就 `NF_DROP`。确认成功后 `nf_conntrack_confirm()` 调用 `nf_ct_deliver_cached_events()`(`net/netfilter/nf_conntrack_ecache.c:214`)把缓存的事件位图一次性发给 ctnetlink(§3.4)。

**删除与清理**。`nf_ct_delete()`(`:662`)置 `IPS_DYING`,上报 `IPCT_DESTROY`(失败则挂到 `cnet->ecache.dying_list` 由 `ecache_work()` 重发),`clean_from_lists()` 摘链并删除 expectation,`nf_ct_put()` 归零后 `nf_ct_destroy()`(`:592`)→ `nf_conntrack_free()`(`:1718`,释放 NAT bysource 挂接、`ct->ext`,slab 回收)。表满时 `__nf_conntrack_alloc()`(`:1650`)先 `early_drop()`(`:1427`):从冲突桶起向后最多 8 个桶里找一个**非 `IPS_ASSURED`** 的连接删掉;找不到就置 `gc_work.early_drop`,让 GC 以 `nf_conntrack_max` 的 95% 为阈值优先清理 `gc_worker_can_early_drop()` 的条目(TCP 的 FIN_WAIT/LAST_ACK/TIME_WAIT/CLOSE/CLOSE_WAIT),并返回 `-ENOMEM` 丢包。netns 退出时 `nf_conntrack_cleanup_net_list()`(`:2481`)用 `kill_all` 迭代删除直到计数为 0;模块卸载 `nf_ct_iterate_destroy()`(`:2403`)先让队列中的包落地再清理。`nf_conntrack_buckets` sysctl 写入触发 `nf_conntrack_hash_resize()`(`:2548`):持 `nf_conntrack_mutex`、`nf_conntrack_all_lock()` 全锁、`write_seqcount_begin(&nf_conntrack_generation)` 后逐桶 rehash,读者通过 `nf_conntrack_get_ht()` 的 seqcount 重试看到新表。

### 3.3 L4 协议状态跟踪

> v7.3.9 中已无 `nf_conntrack_l3proto_register()`/`nf_conntrack_l4proto_register()` 与 `struct nf_conntrack_l3proto`:L3 解析是 `nf_conntrack_core.c` 里的静态函数 `ipv4_get_l4proto()`(`:338`,拒绝非首分片、校验 `ihl`)/`ipv6_get_l4proto()`(`:368`,`ipv6_skip_exthdr` 跳过扩展头),由 `get_l4proto()`(`:396`)按 `state->pf` 分派;L4 处理函数由 `nf_conntrack_handle_packet()`(`:1969`)的 `switch (nf_ct_protonum(ct))` **直接调用**。`struct nf_conntrack_l4proto` 退化为 netlink 序列化与 GC/打印的元数据表,`nf_ct_l4proto_find()`(`net/netfilter/nf_conntrack_proto.c:103`)是一个 switch。

**TCP**(`net/netfilter/nf_conntrack_proto_tcp.c:1001(nf_conntrack_tcp_packet)`,状态表 `tcp_conntracks[2][6][TCP_CONNTRACK_MAX]` 在 `:134`):

1. `tcp_error()`(`:840`):头部长度/标志组合(`tcp_valid_flags[]`)非法、或 `PRE_ROUTING` 上 `nf_conntrack_checksum=1` 且 `nf_checksum()` 失败 → `-NF_ACCEPT`(包本身被放行,只是不跟踪);
2. 未 confirm 的 ct 先 `tcp_new()`(`:876`):SYN 进入 `SYN_SENT` 并记录 `td_end/td_maxwin`;非 SYN 的首包按 `tcp_loose`(默认 1)"捡起"中途连接,并假设 SACK + 宽松窗口;`tcp_loose=0` 则拒绝;
3. `new_state = tcp_conntracks[dir][index][old_state]`,`index` 由 `get_conntrack_index()`(`:275`)按 RST/SYN(+ACK)/FIN/ACK/none 归为 6 类。表里 `sIV`(= `TCP_CONNTRACK_MAX`,无效)、`sIG`(=`TCP_CONNTRACK_IGNORE`,忽略)是两个特殊目标。主要转移(ORIGINAL 方向):

| 当前状态 \ 收到 | SYN | SYN+ACK | FIN | ACK | RST |
| --------------- | --- | ------- | --- | --- | --- |
| `NONE` | `SYN_SENT` | `sIV` | `sIV` | `ESTABLISHED`(loose) | `sIV` |
| `SYN_SENT` | `SYN_SENT` | `sIV` | `sIV` | `sIV` | `CLOSE` |
| `SYN_RECV` | `sIG` | `SYN_RECV` | `FIN_WAIT` | `ESTABLISHED` | `CLOSE` |
| `ESTABLISHED` | `sIG` | `sIV` | `FIN_WAIT` | `ESTABLISHED` | `CLOSE` |
| `FIN_WAIT` / `CLOSE_WAIT` | `sIG` | `sIV` | `LAST_ACK` | `CLOSE_WAIT` | `CLOSE` |
| `LAST_ACK` | `sIG` | `sIV` | `LAST_ACK` | `TIME_WAIT` | `CLOSE` |
| `TIME_WAIT` / `CLOSE` | `SYN_SENT`(重开) | `sIV` | `TIME_WAIT`/`CLOSE` | `TIME_WAIT`/`CLOSE` | `CLOSE` |

   REPLY 方向的表处理服务器视角:客户端 SYN 后服务器也发 SYN → `SYN_SENT2`(同时打开),随后任一方向的 SYN+ACK 进入 `SYN_RECV`。
4. 特殊状态的处理:`SYN_SENT` 目标且旧状态是 `TIME_WAIT`/`CLOSE` 时,若见过 `CLOSE_INIT` 或上一个包是 RST,说明客户端**重开**连接——`nf_ct_kill()` 删掉旧 ct 并返回 `-NF_REPEAT`,让 `nf_conntrack_in()` 重新建一条;`IGNORE` 分支记录 `last_*` 并记下 SYN 的窗口缩放/SACK 选项,等 SYN+ACK 回来时重新同步(处理防火墙自己失步的情况);`TCP_CONNTRACK_MAX` 分支除 synproxy keep-alive 外都是无效;`LAST_ACK` 下收到带 `IP_CT_EXP_CHALLENGE_ACK` 标记的 ACK 不当作最后一个 ACK(RFC 5961 challenge ACK);`CLOSE` 状态下的 RST 要通过序列号检查(`td_maxack`),`tcp_ignore_invalid_rst` 可关掉;
5. `tcp_in_window()`(`:554`)做 RFC 793 窗口检查:数据上界 `seq <= sender.td_maxend`(I)、下界 `end >= sender.td_end - receiver.td_maxwin`(II)、ACK 上界 `sack <= receiver.td_end`(III)、下界 `sack >= receiver.td_end - MAXACKWINDOW`(IV);失败按严重程度返回 `NFCT_TCP_INVALID`(`-NF_ACCEPT`,ct 被丢弃,并可能用 `nf_tcp_handle_invalid()` 缩短 FIN/RST 包的超时加速淘汰)或 `NFCT_TCP_IGNORE`(放行但不改状态);`tcp_be_liberal=1` 只把窗口外的 RST 判为无效。通过后更新 `td_end/td_maxwin/td_maxend/td_maxack`,`DATA_UNACKNOWLEDGED` 标记影响超时;
6. 超时选择:默认 `tn->timeouts[new_state]`(`ESTABLISHED` 5 天、`SYN_SENT` 2 分钟、`TIME_WAIT` 2 分钟、`CLOSE` 10 秒…);重传数 ≥ `tcp_max_retrans`(3)或零窗口 → 用 `RETRANS`(5 分钟);有未确认数据 → `UNACK`(5 分钟);没见过 reply 时 ESTABLISHED 也按 `UNACK`,SYN 重传不续期;`SYN_RECV→ESTABLISHED` 的有效 ACK 置 `IPS_ASSURED`。状态变化缓存 `IPCT_PROTOINFO`。

**UDP**(`net/netfilter/nf_conntrack_proto_udp.c:95`):`udp_error()`(`:56`)检查长度与校验和;没有状态机,只有两个超时 `UDP_CT_UNREPLIED`(30s)/`UDP_CT_REPLIED`(120s)。首包设 `stream_ts = now + 2s`;见过 reply 后若 `jiffies > stream_ts` 就按"流"续期并置 `IPS_ASSURED`(`IPS_NAT_CLASH` 的连接除外)。`allow_clash = true`:同一 socket 从两个线程发出相同五元组时允许冲突解决。

**ICMP / ICMPv6**。只有 query 类(`ECHO`/`TIMESTAMP`/`INFO`/`ADDRESS`,ICMPv6 为 `ECHO_REQUEST`/`NI_QUERY`)能新建连接,tuple 用 `src.u.icmp.id` + `dst.u.icmp.type/code`,reply 的 type 由 `invmap[]` 给出;`nf_conntrack_icmp_packet()`(`net/netfilter/nf_conntrack_proto_icmp.c:70`)只刷新超时(30s)。差错报文由 `nf_conntrack_icmpv4_error()`(`:204`)/`nf_conntrack_icmpv6_error()`(`net/netfilter/nf_conntrack_proto_icmpv6.c:184`)在 `nf_conntrack_in()` 开头单独处理:校验和、类型范围后,`nf_conntrack_inet_error()`(`:106`)从 ICMP 载荷里取**内层 IP 头**,用内层 tuple 的反转向量查找已有连接——找到则 `nf_ct_set(skb, ct, IP_CT_RELATED[_REPLY])`,这个 ICMP 报文就被归为"与某连接相关"(iptables 的 `--state RELATED`、`INVALID` 判定由此而来)。它还要求外层目的地址等于所找连接该方向的目的地址,防止伪造的 ICMP 差错把无关连接标成 RELATED。ICMPv6 的 130~135 类型(MLD 与 NDISC 的 RS/RA/NS 等)直接标 `IP_CT_UNTRACKED`。

**其他**。SCTP/GRE 各有自己的状态机;剩余协议走 `generic_packet()`(`nf_conntrack_core.c:1956`),超时 `nf_conntrack_generic_timeout`(600s)。

### 3.4 扩展与辅助:事件、序列号修正、helper 与 expectation

**事件缓存(ecache)**。`CONFIG_NF_CONNTRACK_EVENTS` 下,`init_conntrack()` 给新连接挂 `nf_conntrack_ecache`(订阅掩码 `ctmask`/`expmask` 来自模板或 `net->ct.sysctl_events`)。数据路径只调用 `nf_conntrack_event_cache(event, ct)`(`include/net/netfilter/nf_conntrack_ecache.h:102`)——检查 netns 是否注册了 notifier(`ctnetlink_init` 时 `nf_conntrack_register_notifier()` 注册 `ctnl_notifier`),有则 `set_bit(event, &e->cache)`,**不发消息**。等包到达 confirm 钩子,`nf_ct_deliver_cached_events()` 用 `xchg(&e->cache, 0)` 取出位图,连同之前发送失败而记在 `e->missed` 里的事件一起 `notify->ct_event()` 发给 ctnetlink(`ctnetlink_conntrack_event()`,`net/netfilter/nf_conntrack_netlink.c:744`)。`IPCT_DESTROY` 事件由 `nf_ct_delete()` 直接调用 `nf_conntrack_eventmask_report()`(`net/netfilter/nf_conntrack_ecache.c:173`);若 netlink 发送失败(`-EAGAIN`),事件位记入 `missed`,ct 挂到 `cnet->ecache.dying_list`,`ecache_work()`(`:106`)定时重试——保证 conntrackd 等用户态同步工具最终能看到删除事件。事件类型:`IPCT_NEW`/`RELATED`/`DESTROY`/`REPLY`/`ASSURED`/`PROTOINFO`/`HELPER`/`MARK`/`SEQADJ`/`SECMARK`/`LABEL`/`SYNPROXY`,expectation 有 `IPEXP_NEW`/`IPEXP_DESTROY`。

**序列号修正(seqadj)**。NAT helper 改变了 TCP 载荷长度后,同一条流后续报文的序列号都要平移。`nf_ct_seqadj_set()`(`net/netfilter/nf_conntrack_seqadj.c:52`)在 `ct->lock` 下记录 `correction_pos`(修正点)与 `offset_before/after`,并置 `IPS_SEQ_ADJUST`;数据路径在 confirm 钩子里 `nf_ct_seq_adjust()`(`:187`)改写 `seq`/`ack_seq`(`after(seq, correction_pos)` 决定用哪个偏移)并用 `inet_proto_csum_replace4()` 增量修校验和,SACK 块由 `nf_ct_sack_adjust()`(`:137`)逐块修正;`tcp_in_window()` 则用 `nf_ct_seq_offset()`(`:246`)把看到的 ack 换算回"真实"序列号再做窗口比较。`nf_nat_setup_info()` 在连接有 helper 时自动添加 seqadj 扩展。

**helper 与 expectation(以 FTP 为例)**。helper 是"能看懂应用层协议、为 conntrack 补充信息"的模块,它解决的是**相关连接**问题:FTP 数据连接由控制连接里的 `PORT`/`PASV`/`EPRT`/`EPSV` 命令协商,防火墙若不解析这些命令,数据连接的首包就是 `NEW`(或者被 NAT 到错误地址)。

```text
控制连接 ct-A(tcp/21)在 LOCAL_OUT 建立,模板带 helper "ftp"(iptables -j CT --helper ftp / nft ct helper set,
或 ctnetlink 注入)→ init_conntrack: __nf_ct_try_assign_helper → help->helper = ftp
   │
   │ 控制连接的每个包到达 confirm 钩子:nf_confirm → ftp.help()(net/netfilter/nf_conntrack_ftp.c:361)
   │     skb_linearize → 匹配 "PORT"/"EPRT"(ORIGINAL)或 "227 "/"229 "(REPLY)→ 解析出地址+端口 cmd
   ▼
exp = nf_ct_expect_alloc(ct-A) ; nf_ct_expect_init(exp, class 0, l3num, 对端地址, dst, IPPROTO_TCP, port)
   ├─ 未 NAT:nf_ct_expect_related() → __nf_ct_expect_check(配额 max_expected=1, timeout 300s)
   │                           → nf_ct_expect_insert():挂到 nf_ct_expect_hash 与 master 的 help->expectations
   └─ 有 NAT:nf_nat_ftp_hook = nf_nat_ftp()(net/netfilter/nf_nat_ftp.c:63):nf_nat_exp_find_port() 挑端口
             → exp->expectfn = nf_nat_follow_master;nf_nat_mangle_tcp_packet() 改写载荷 → nf_ct_seqadj_set()
   ▼
数据连接首包(例如 A→B:端口 P)到达 PRE_ROUTING → resolve_normal_ct → init_conntrack:
   nf_ct_find_expectation() 命中 exp → IPS_EXPECTED、ct->master = ct-A、继承 mark、
   exp->expectfn(ct, exp) = nf_nat_follow_master()(net/netfilter/nf_nat_helper.c:179):
        用 master 的对端地址/端口做 SNAT+DNAT 的 nf_nat_setup_info()
   → ctinfo = IP_CT_RELATED,iptables 看到的是 RELATED 而不是 NEW
```

helper 的注册:`nf_ct_helper_init()`(`net/netfilter/nf_conntrack_helper.c:479`)填 `name`/`l4proto`/`help()`/`expect_policy`,`nf_conntrack_helper_register()`(`:409`)复制一份并按 `(name, l3num, protonum)` 哈希到 `nf_ct_helper_hash`。分配到连接的唯一途径是 `__nf_ct_try_assign_helper(ct, tmpl, gfp)`(`:196`)**从模板复制**:v7.3.9 中已无 `net.netfilter.nf_conntrack_helper`(auto helper)sysctl 与 `CONFIG_NF_CONNTRACK_HELPER`,helper 只在显式指定(iptables `CT --helper`、nft `ct helper set`、ctnetlink `CTA_HELP`)或 expectation 的 `assign_helper` 时才被赋给连接。`nf_ct_helper_ext_add()`(`:183`)添加 `NF_CT_EXT_HELPER` 扩展并置 `IPS_HELPER`。用户态 helper(`NF_CT_HELPER_F_USERSPACE`)由 `nf_queue` 送到用户态处理,包重注入后 `nf_conntrack_update()`(`net/netfilter/nf_conntrack_core.c:2255`)→ `nf_confirm_cthelper()` 完成未竟的 seqadj 与 confirm。

**其他扩展(brief)**:`nf_ct_acct_ext_add()`(`include/net/netfilter/nf_conntrack_acct.h:30`)按 `nf_conntrack_acct` sysctl 添加每方向 64 位包/字节计数;`nf_ct_tstamp_ext_add()` 记录连接起止纳秒时间(`nf_conntrack_timestamp`);`nf_ct_labels_ext_add()` 给每连接附加位图标签(`nft ct label`);`nf_ct_timeout_ext_add()` 让连接绑定一个 `nf_ct_timeout` 对象(`nfnetlink_cttimeout`/`nft ct timeout`),`nf_ct_timeout_lookup()` 优先用它;`nf_ct_add_synproxy()`(`include/net/netfilter/nf_conntrack_synproxy.h:32`)保存 synproxy 的 ISN/时间戳偏移。

### 3.5 NAT:决策与改写分离

NAT 的核心设计是**只在连接的第一次经过时决定映射,之后每个包按映射改写**:

- 决策:`nf_nat_setup_info(ct, range, maniptype)`(`net/netfilter/nf_nat_core.c:759`,§4.8)用 `get_unique_tuple()`(`:683`)在 `range` 里选一个可用的 tuple,然后 `nf_conntrack_alter_reply()` **只修改 reply tuple**;原始方向 tuple 不变。于是后续包查找 conntrack 时:原始方向的包命中 ORIGINAL 节点,改写目标 = reply tuple 取反;回复方向的包命中 REPLY 节点(它本身就是映射后的地址),改写目标 = original tuple。
- 改写:`nf_nat_packet()`(`:855`)按钩子算 `maniptype`(`HOOK2MANIP`:只有 `POST_ROUTING`/`LOCAL_IN` 是 `NF_NAT_MANIP_SRC`)与方向,检查对应状态位(回复方向要取反:回复包做的是逆操作)后调用 `nf_nat_manip_pkt()`(`net/netfilter/nf_nat_proto.c:357`):`target = invert(tuplehash[!dir].tuple)`,L3 层 `nf_nat_ipv4_manip_pkt()`/`nf_nat_ipv6_manip_pkt()` 用 `csum_replace4()` 改地址,L4 层 `l4proto_manip_pkt()` 按协议改端口/ICMP id(GRE 改 call id),校验和用 `inet_proto_csum_replace2/4()` 增量更新;UDP 校验和为 0 则保持 0。

**`nf_nat_inet_fn()`**(`:893`,§4.7)是所有 NAT 钩子的公共主体:

1. `IP_CT_RELATED*` 且是 ICMP 差错 → `nf_nat_icmp_reply_translation()`(`net/netfilter/nf_nat_proto.c:497`)先把**内层** IP 头按被引用连接的映射改写(用 `!manip`),再改外层 ICMP 头(目的/源对调到 reply 的视角),重算 ICMP 校验和;`ICMP_REDIRECT` 在任何 NAT 下都不改;
2. `IP_CT_NEW`/`RELATED` 且该方向尚未初始化(`nf_nat_initialized()` 看 `IPS_SRC_NAT_DONE`/`IPS_DST_NAT_DONE`):遍历 `lpriv->entries` 里由 `nf_nat_register_fn()` 插入的**查表钩子**(iptables nat 表的 `ipt_do_table`、nftables nat 链的 `nft_nat_do_chain`),每个钩子内部会对匹配的包调用 `nf_nat_setup_info()`;一旦初始化就停止;全部没命中则 `nf_nat_alloc_null_binding()`(`:848`)——分配一个"地址不变、端口按需唯一"的 **null binding**,它让这条连接在后续钩子里走 `nf_nat_packet()`(实际不改地址),但保证了 `nf_conntrack_tuple_taken()` 的唯一性检查与 `nat_bysource` 挂接,也让 masquerade 等后续决定有统一的路径;
3. 已初始化(`ESTABLISHED` 或已 setup)则检查 `nf_nat_oif_changed()`(masquerade 的连接换出口设备 → 丢弃重建);
4. `do_nat:` → `nf_nat_packet()`。

**唯一 tuple 的选取**(`get_unique_tuple()`):源 NAT 时先试原 tuple(`nf_nat_used_tuple_new()`),再查 `find_appropriate_src()`(同一内网源此前用过的映射,尽量复用以维持端口一致性),然后 `find_best_ips_proto()` 在 range 里选最少用的地址,最后 `nf_nat_l4proto_unique_tuple()`(`:559`)在端口范围内随机起点试探(`NF_NAT_RANGE_PROTO_RANDOM_ALL` 时总是走这里),每轮最多 `NF_NAT_MAX_ATTEMPTS` 次并逐轮减半,避免软中断里长时间自旋。"已占用"的判断是 `nf_nat_used_tuple()`(`:202`)→ `nf_conntrack_tuple_taken()`:把候选 tuple 取反后去 conntrack 表里找,**只有 confirmed 的连接才算占用**——这就是为什么 confirm 时要再查一次冲突。

**钩子的两层结构**。`nf_nat_ipv4_register_fn()`(`net/netfilter/nf_nat_proto.c:801`)→ `nf_nat_register_fn()`(`net/netfilter/nf_nat_core.c:1178`):每个 netns 的 IPv4 只注册**一份**共享的 `nf_nat_ipv4_ops[]`(`net/netfilter/nf_nat_proto.c:770`:`pre_routing`、`out`、`local_fn`、`local_in`,优先级 ±100,`hook_ops_type = NF_HOOK_OP_NAT`),它们除了调用 `nf_nat_inet_fn()` 还各带一段与钩子位置相关的善后:`pre_routing` 改了目的地址就 `skb_dst_drop()`(让 IP 层重新路由)、`local_fn` 改了目的地址就 `ip_route_me_harder()`、`out`/`local_fn` 在地址被改写时 `nf_xfrm_me_harder()` 重新做 xfrm 查找、`local_in` 在源地址/端口被改写时 `skb_orphan()` 丢掉 early demux 找错的 socket。调用者(iptable_nat、nft_chain_nat)自己的 `nf_hook_ops`(`hook = ipt_do_table`,`priv = table`)则被 `nf_hook_entries_insert_raw()` 插进对应钩子点的 `nf_nat_lookup_hook_priv.entries` 链,由上面的第 2 步遍历。

> 因此 v7.3.9 中 `net/ipv4/netfilter/iptable_nat.c` **不再自己注册** `nf_nat_ipv4_in/out/local_fn` 四个钩子:它只定义 nat 表(`nf_nat_ipv4_table`,`:22`)和四个 `ipt_do_table` 钩子模板(`nf_nat_ipv4_ops[]`,`:32`),`ipt_nat_register_lookups()`(`:59`)用 `nf_nat_ipv4_register_fn()` 逐个插入;同一 netns 里 nftables 的 nat 链与 iptables nat 表可以共存,按各自优先级依次被遍历。

**NAT helper**。`__nf_nat_mangle_tcp_packet()`(`net/netfilter/nf_nat_helper.c:86`)在载荷里替换一段字节(`mangle_contents()` 用 `memmove` 挪动后续数据并修正 IP/IPv6 长度),`nf_nat_csum_recalc()` 把校验和改为 `CHECKSUM_PARTIAL` 形式,若长度变化则 `nf_ct_seqadj_set()` 记录偏移;`nf_nat_mangle_udp_packet()` 同理并更新 UDP 长度。`nf_nat_follow_master()`(`:179`)是 expectation 的 `expectfn`:数据连接建立时,把源地址映射到 master 连接"发往的方向"、目的地址/端口映射到 master 对端期望的值,使两侧看到的都是它们协商过的地址。

### 3.6 xtables/iptables

**对象模型**:`struct xt_table` 是一张表(`filter`/`nat`/`mangle`/`raw`/`security`),`valid_hooks` 决定它挂在哪些钩子;`struct xt_table_info` 是编译后的规则块:`hook_entry[hook]` 是该钩子的入口偏移、`underflow[hook]` 是用户链 `XT_RETURN` 时的回退点(即内建链的 policy)、`jumpstack` 是每 CPU 的跳转栈、`entries[]` 是 `struct ipt_entry` 的线性数组。每条 `ipt_entry` = `struct ipt_ip`(源/目的地址掩码、入/出接口名、协议、flags)+ 若干 `xt_entry_match` + 一个 `xt_entry_target` + 每 CPU 计数器,`next_offset` 指向下一条。

**表的注册**:模块(`iptable_filter`)只调用 `xt_register_template(&packet_filter, iptable_filter_table_init)`(`net/netfilter/x_tables.c:1967`),每个 netns 创建时按模板实例化:`ipt_alloc_initial_table()`(`net/ipv4/netfilter/ip_tables.c:34`)生成三条内建链,`ipt_register_table()`(`:1724`)→ `translate_table()`(`:661`,逐条 `find_check_entry()` 解析 match/target、`mark_source_chains()` 检测用户链环路、`check_entry_size_and_hooks()` 算出 `hook_entry/underflow`)→ `xt_register_table()`(`net/netfilter/x_tables.c:1555`,用 `bootstrap` 占位、`do_replace_table()` 切换、`nf_register_net_hooks()` 注册模板钩子)。钩子模板由 `xt_hook_ops_alloc(&packet_filter, ipt_do_table)`(`:1938`)按 `valid_hooks` 生成,`priv = table`。用户态 `iptables-restore` 替换规则走 setsockopt(`do_ipt_set_ctl()`,`net/ipv4/netfilter/ip_tables.c:1619`)→ `do_replace()` → `__do_replace()` → `xt_replace_table()`(`net/netfilter/x_tables.c:1539`):`do_replace_table()`(`:1479`)在关 BH 下 `table->private = newinfo`,`smp_mb()`,然后等待所有 CPU 的 `xt_recseq` seqcount 偶数(读者 `ipt_do_table` 在 `xt_write_recseq_begin()/end()` 之间)——这是无锁读 + 延迟释放的经典做法。表销毁分两步:`xt_unregister_table_pre_exit()`(`:1658`)先摘钩子,`xt_unregister_table_exit()`(`:1694`)再从 netns 的表链表摘除并 `__ipt_unregister_table()` 释放。

**执行:`ipt_do_table()`**(`:223`,§4.9)。从 `hook_entry[hook]` 开始顺序执行:`ip_packet_match()`(`:43`)先比 `ipt_ip`(接口名用 `strcmp` 按掩码、分片时忽略 L4 字段),再逐个 `match->match()`,命中则累加计数器并执行 `ipt_get_target_c()`(`:118`)。标准 target 的 `verdict < 0` 表示 `NF_DROP`/`NF_ACCEPT` 等绝对判决(`-v - 1` 还原,`XT_RETURN` 弹栈),`>= 0` 表示跳到偏移 `v`(压栈,`IPT_F_GOTO` 则不压栈);非标准 target 返回 `XT_CONTINUE` 继续下一条,否则作为 verdict 返回。跳转栈深度 `stacksize` 等于用户链数,所以不可能溢出;`xt_tee_enabled` 时为 `TEE` target 的重复包切换到备用栈。所有这些在关 BH 下完成,`hotdrop` 置位时返回 `NF_DROP`。

### 3.7 nftables:对象模型与 `nft_do_chain`

nftables 把 iptables 的"match + target"统一为**表达式**(expression):一条规则是表达式的序列,每个表达式读写的只是 20 个 32 位寄存器 `struct nft_regs`(前 4 个与 verdict 寄存器 `nft_verdict{code, chain}` 别名)。匹配是 `cmp`/`range`/`payload`/`meta`/`ct` 等表达式写寄存器,动作是 `immediate`/`counter`/`nat`/`reject` 等表达式,最后由 verdict 寄存器里的 `NFT_ACCEPT`/`NFT_DROP`/`NFT_JUMP`/`NFT_GOTO`/`NFT_RETURN`/`NFT_CONTINUE`/`NFT_BREAK` 决定走向。

| 对象 | 结构 | 说明 |
| ---- | ---- | ---- |
| table | `struct nft_table` | 一个 family 下的一组 chain/set/object/flowtable,`NFT_TABLE_F_DORMANT` 时钩子全部摘除 |
| chain | `struct nft_chain` | `blob_gen_0/1` 两份编译后的 rule blob(当前/下一代),`rules` 链表是控制面形态;`NFT_CHAIN_BASE` 的是基链,带 `struct nft_base_chain`(`ops` 即注册到 netfilter 的 `nf_hook_ops`,`policy`) |
| chain type | `struct nft_chain_type` | `"filter"`/`"route"`/`"nat"`,`hook_mask` 限定可用钩子,`hooks[]` 是每个钩子号对应的 `nf_hookfn`(`nft_do_chain_ipv4`/`inet`/`ipv6`…),`ops_register` 可替换注册函数(nat 类型用 `nf_nat_ipv4_register_fn` 以接入 NAT 查表链) |
| rule | `struct nft_rule`(控制面)/ `struct nft_rule_dp`(数据面) | 控制面带 `handle`/`genmask`/`list`;数据面只保留 `is_last`/`dlen`/`handle`(trace 用)+ 表达式数组,由 `nf_tables_commit_chain()` 预先构造成一整块 `nft_rule_blob` |
| expr | `struct nft_expr` + `struct nft_expr_ops` | `expr->ops->eval(expr, regs, pkt)`;`ops->size` 决定下一个表达式的位置 |

**基链如何挂到 netfilter**:`nf_tables_newchain()`(`net/netfilter/nf_tables_api.c:3114`)→ `nf_tables_addchain()`(`:2751`)用 `nft_chain_parse_hook()`(`:2552`)解析 `hooknum`/`priority`/`type`,`nf_tables_register_hook()`(`:425`)`:type->ops_register` 存在就走它(nat),netdev 钩子走 `nft_netdev_register_hooks()`,否则 `nf_register_net_hook(net, &basechain->ops)`。`ops.hook` 是链类型按钩子号选出的包装函数,例如 IPv4 filter 链的 `nft_do_chain_ipv4()`(`net/netfilter/nft_chain_filter.c:15`):在栈上填 `nft_pktinfo`(`nft_set_pktinfo()`/`nft_set_pktinfo_ipv4()`:记录 `thoff`、`fragoff`、`tprot`)再调 `nft_do_chain(&pkt, priv)`,`priv` 是基链。`inet` family 的 `nft_do_chain_inet()`(`:144`)按 `state->pf` 填 IPv4 或 IPv6 的 pktinfo;`nft_do_chain_inet_ingress()`(`:165`)把 netdev ingress 的包按 `skb->protocol` 伪装成 `NFPROTO_IPV4/IPV6 + NF_INET_INGRESS`。

**执行:`nft_do_chain()`**(`net/netfilter/nf_tables_core.c:250`,§4.10)。按 `net->nft.gencursor` 选 `blob_gen_0` 或 `blob_gen_1`(双缓冲:commit 时切换游标,读者无锁),顺序遍历 `nft_rule_dp`:对每个表达式,`nft_cmp_fast_ops`/`nft_cmp16_fast_ops`/`nft_bitwise_fast_ops`/`nft_payload_fast_ops` 这几个热路径直接内联求值,其余走 `expr_call_ops_eval()`(`:203`,retpoline 下对常见 `eval` 函数做直接调用)。verdict 为 `NFT_CONTINUE` 继续下一条表达式/规则;`NFT_BREAK` 跳到下一条规则;`NFT_JUMP` 把下一条规则压入 `NFT_JUMP_STACK_SIZE` 深的本地栈并切到目标链(`NFT_GOTO` 不压栈);`NFT_RETURN` 或链末尾弹栈;栈空则返回基链 `policy`。绝对 verdict 原样返回给 `nf_hook_slow`(`NF_DROP` 用 `NF_DROP_REASON(..., EPERM)`)。`nft_trace_*` 只在 `nft_trace_enabled` 静态分支打开时记录轨迹。

**控制面**:所有 nftables 消息类型(`NFT_MSG_NEWTABLE`/`NEWCHAIN`/`NEWRULE`/`NEWSETELEM`…)在 `nf_tables_cb[]`(`:9942`)里映射到 `nf_tables_newtable()`(`:1574`)、`nf_tables_newchain()`、`nf_tables_newrule()`(`:4317`)等回调,类型为 `NFNL_CB_BATCH`(在 nfnetlink 批次里执行,只把改动记入 `commit_list` 事务,不直接生效)。批次结束时 `nf_tables_commit()`(`:10924`)校验规则集(`nf_tables_validate()` 检测环路/缺失 set)、为下一代分配 rule blob(`nf_tables_commit_chain_prepare()`),`smp_store_release(&net->nft.base_seq)` 后切换 `gencursor`,再用 `call_rcu` 回收旧 blob;任一消息失败则 `nf_tables_abort()`(`:11499`)回滚事务。`nf_tables_valid_genid()`(`:11532`)在批次开始时校验用户态提供的 `NFNL_BATCH_GENID` 与 `base_seq` 一致,防止在过期视图上提交。

### 3.8 nfnetlink 与 ctnetlink(简述)

`nfnetlink.c` 为每个 netns 创建一个 `NETLINK_NETFILTER` socket(`nfnetlink_net_init()`,`net/netfilter/nfnetlink.c:766`),`nfnetlink_rcv()`(`:650`)先检查 `CAP_NET_ADMIN`(`netlink_net_capable()`),再按消息类型分流:`NFNL_MSG_BATCH_BEGIN` → `nfnetlink_rcv_skb_batch()`(`:612`,取 `res_id` = 子系统号与可选 `genid`)→ `nfnetlink_rcv_batch()`(`:369`);普通消息 → `netlink_rcv_skb(skb, nfnetlink_rcv_msg)`。消息类型高 8 位是子系统号(`NFNL_SUBSYS_NFTABLES`/`CTNETLINK`/`CTNETLINK_EXP`/`QUEUE`/`LOG`…),低 8 位是子系统内的命令;`table[subsys_id].subsys` 指向 `struct nfnetlink_subsystem`,由 `nfnetlink_subsys_register()`(`:114`)登记(nftables 的 `nf_tables_subsys`,`net/netfilter/nf_tables_api.c:11548`)。每条消息解析 `nfgenmsg` + 属性数组后调用 `cb[type].call()`;`NFNL_CB_RCU` 在 RCU 读锁下执行,`NFNL_CB_MUTEX` 在 `nfnl_lock(subsys_id)` 下执行(`nfnl_lock()`/`nfnl_unlock()` 是每子系统一把 mutex,`:94`/`:100`)。批次路径要求子系统提供 `valid_genid`/`commit`/`abort`:逐条执行,全部成功(看到 `NFNL_MSG_BATCH_END`)则 `commit()`,否则 `abort()`;`-EAGAIN` 触发重放。回包用 `nfnetlink_unicast()`(`:191`)/`nfnetlink_send()`(`:174`)/`nfnetlink_broadcast()`(`:204`),它们只是 `nlmsg_unicast`/`nlmsg_notify`/`netlink_broadcast` 的薄包装(netlink 本身见 [05-net-netlink.md](./05-net-netlink.md))。

ctnetlink(`net/netfilter/nf_conntrack_netlink.c`)注册两个子系统 `ctnl_subsys`(`NFNL_SUBSYS_CTNETLINK`,`:3850`)与 `ctnl_exp_subsys`,回调全部是 `NFNL_CB_MUTEX`:`IPCTNL_MSG_CT_NEW` → `ctnetlink_new_conntrack()`(`:2405`,解析 `CTA_TUPLE_ORIG/REPLY`/`CTA_ZONE`/`CTA_STATUS`/`CTA_TIMEOUT`/`CTA_MARK`/`CTA_HELP` 等,`NLM_F_CREATE` 时用 `ctnetlink_create_conntrack()` 从用户态**注入**一条连接——conntrackd 同步的状态恢复就靠它,随后 `nf_conntrack_hash_check_insert()` 插表并广播 `IPCT_NEW`),`IPCTNL_MSG_CT_GET` → `ctnetlink_get_conntrack()`(`:1668`,支持 `CTA_FILTER` 过滤与 `dump`),`IPCTNL_MSG_CT_DELETE` → `ctnetlink_del_conntrack()`(`:1615`),以及 `GET_STATS`/`GET_STATS_CPU`/`GET_DYING`/`GET_UNCONFIRMED`。事件方向:`ctnl_notifier.ct_event = ctnetlink_conntrack_event()`(`:744`)把 §3.4 的事件编码成 `IPCTNL_MSG_CT_NEW/DELETE` 多播到 `NFNLGRP_CONNTRACK_NEW/UPDATE/DESTROY` 组。

### 3.9 日志、队列与工具函数(简述)

- **日志**:`nf_log_register(pf, logger)`(`net/netfilter/nf_log.c:79`)按协议族登记日志后端(`nf_log_syslog`、`xt_LOG`、`nft_log`),`nf_log_bind_pf()` 把选中的 logger 写入 `net->nf.nf_loggers[pf]`(由 `net.netfilter.nf_log.<pf 编号>` sysctl 选择,如 `nf_log.2` 为 IPv4)。`nf_log_packet()`(`:237`)查 `net->nf.nf_loggers[pf]` 或 `loginfo->type` 指定的 logger,格式化前缀后调 `logger->logfn()`。`nf_log_all_netns` sysctl 控制非 init_net 是否允许打日志到内核日志。
- **队列**:`NF_QUEUE` verdict 带 16 位队列号(`NF_QUEUE_NR()`),`nf_queue()`(`net/netfilter/nf_queue.c:253`)→ `__nf_queue()`(`:173`)分配 `struct nf_queue_entry`(保存 `state`、`hook_index = s`、路由键),交给 `nf_queue_handler`(由 `nfnetlink_queue` 模块 `nf_register_queue_handler()` 注册)发到用户态;用户态裁决后 `nf_reinject()`(`net/netfilter/nfnetlink_queue.c:364`)重新取钩子表,`NF_REPEAT` 重新执行第 `hook_index` 个钩子,`NF_ACCEPT` 则用 `nf_iterate()` 从 `hook_index + 1` 继续并最终执行 `okfn`。钩子注销/表释放时 `nf_queue_nf_hook_drop()` 通知队列实现丢弃相关条目,避免模块卸载后悬空。
- **工具函数**:`net/netfilter/utils.c`:`nf_checksum()`(`:123`)/`nf_checksum_partial()`(`:142`)按 family 分派到 `nf_ip_checksum()`(`:10`)/`nf_ip6_checksum()`(`:64`)——它们利用 `skb->ip_summed`:网卡已验证的(`CHECKSUM_COMPLETE` 且只在 `PRE_ROUTING`/`LOCAL_IN`)直接折算成伪头部校验,否则 `__skb_checksum_complete()` 现算;`nf_route()`(`:163`)按 family 调 `nf_ip_route()`(`net/ipv4/netfilter.c:91`)。`skb->_nfct` 相关:`nf_ct_get()`/`nf_ct_set()`(§2.2)、`nf_reset_ct()`/`nf_reset_trace()`(`include/linux/skbuff.h:5154`/`:5162`,分别放掉 conntrack 引用与清 `nf_trace`)、`nf_copy()`/`nf_ct_attach()`(`net/netfilter/core.c:705`,给 `ipt_REJECT` 生成的 ICMP/RST 挂上 `IP_CT_RELATED*`)。

## 4. 关键代码走读

### 4.1 `net/netfilter/core.c:626(nf_hook_slow)`

```c
	for (; s < e->num_hook_entries; s++) {
		verdict = nf_hook_entry_hookfn(&e->hooks[s], skb, state);
		switch (verdict & NF_VERDICT_MASK) {
		case NF_ACCEPT:
			break;
		case NF_DROP:
			kfree_skb_reason(skb, SKB_DROP_REASON_NETFILTER_DROP);
			ret = NF_DROP_GETERR(verdict);
			if (ret == 0)
				ret = -EPERM;
			return ret;
		case NF_QUEUE:
			ret = nf_queue(skb, state, s, verdict);
			if (ret == 1)
				continue;
			return ret;
		case NF_STOLEN:
			return NF_DROP_GETERR(verdict);
		default:
			WARN_ON_ONCE(1);
			return 0;
		}
	}

	return 1;
}
```

- **释放 skb 的责任在这里**:`NF_DROP` 时由框架 `kfree_skb_reason()` 并带 `SKB_DROP_REASON_NETFILTER_DROP`,钩子函数只需返回 verdict;而 `NF_STOLEN` 把所有权交给钩子(分片重组、队列、tunnel 接管都是这样),框架不再碰 skb。两者都通过 `NF_DROP_GETERR()` 把高 16 位的 errno 带回——`NF_DROP_ERR(x)` 与 `NF_DROP_REASON()` 分别是两种填法。
- `NF_QUEUE` 分支传入当前下标 `s`,用户态裁决后 `nf_reinject()` 才能从**下一个**钩子继续;`nf_queue()` 返回 1 仅在"无人监听但 verdict 带 `QUEUE_BYPASS`"时发生,等价于 ACCEPT。
- 循环不持任何锁:调用者(`nf_hook()`/`NF_HOOK_LIST()`/`nf_hook_ingress()`)已经 `rcu_read_lock()`,`e` 是 RCU 指针;数组本身的替换靠 `rcu_assign_pointer()` + `call_rcu()`。
- `default` 分支覆盖 `NF_REPEAT`/`NF_STOP`:内核钩子不应返回它们;返回 0 让 `NF_HOOK` 不再执行 `okfn`(skb 没有被释放,这是钩子写错时的 bug 信号,`WARN_ON_ONCE` 用来暴露它)。

### 4.2 `net/netfilter/core.c:97(nf_hook_entries_grow)`:写时复制的有序归并

```c
	while (i < old_entries) {
		if (orig_ops[i] == &dummy_ops) {   /* 跳过已注销的占位项 */
			++i;
			continue;
		}

		if (inserted || reg->priority > orig_ops[i]->priority) {
			new_ops[nhooks] = (void *)orig_ops[i];
			new->hooks[nhooks] = old->hooks[i];
			i++;
		} else {                           /* 插入点:保持稳定排序 */
			new_ops[nhooks] = (void *)reg;
			new->hooks[nhooks].hook = reg->hook;
			new->hooks[nhooks].priv = reg->priv;
			inserted = true;
		}
		nhooks++;
	}
```

- 每次注册都分配新数组并归并,老数组留给正在遍历的 CPU,`call_rcu` 到期后 `kvfree`——典型的写时复制。归并条件 `reg->priority > orig_ops[i]->priority` 用严格大于,所以同优先级的新钩子排在已有钩子**之后**(稳定顺序);`hooks_validate()` 在调试构建里断言结果单调。函数开头还拒绝 BPF 钩子与现有钩子同优先级(`-EBUSY`),并限制条目数不超过 `MAX_HOOK_COUNT`(1024)。
- 新条目只复制 `hook` 与 `priv` 两个字段到热路径结构;`reg` 本身只在 `orig_ops[]` 里作为身份标识用于注销。
- 删除时 `nf_remove_net_hook()`(`:473`)不搬数组,而是 `WRITE_ONCE(old->hooks[i].hook, accept_all)` 与 `WRITE_ONCE(orig_ops[i], &dummy_ops)`:两次写之间读者可能看到"新 hook + 旧 orig_ops"或反之,都无害——`orig_ops` 只有持 mutex 的慢路径读。随后的 `__nf_hook_entries_try_shrink()`(`:227`)再用同样的跳过逻辑尝试缩容。

### 4.3 `net/netfilter/nf_conntrack_core.c:2004(nf_conntrack_in)`

```c
	tmpl = nf_ct_get(skb, &ctinfo);
	if (tmpl || ctinfo == IP_CT_UNTRACKED) {
		/* Previously seen (loopback or untracked)?  Ignore. */
		if ((tmpl && !nf_ct_is_template(tmpl)) ||
		     ctinfo == IP_CT_UNTRACKED)
			return NF_ACCEPT;
		skb->_nfct = 0;
	}
	/* ... get_l4proto();ICMP/ICMPv6 → nf_conntrack_handle_icmp(),已关联则 goto out ... */
repeat:
	ret = resolve_normal_ct(tmpl, skb, dataoff, protonum, state);
	/* ... */
	ct = nf_ct_get(skb, &ctinfo);
	if (!ct) {
		NF_CT_STAT_INC_ATOMIC(state->net, invalid);
		ret = NF_ACCEPT;
		goto out;
	}

	ret = nf_conntrack_handle_packet(ct, skb, dataoff, ctinfo, state);
	if (ret <= 0) {
		nf_ct_put(ct);
		skb->_nfct = 0;
		if (ret == -NF_REPEAT)   /* TCP 重开:删掉旧连接后重建 */
			goto repeat;
		NF_CT_STAT_INC_ATOMIC(state->net, invalid);
		if (ret == NF_DROP)
			NF_CT_STAT_INC_ATOMIC(state->net, drop);
		ret = -ret;
		goto out;
	}
```

- 开头的"已见过"检查:回环包会再次经过 `PRE_ROUTING`,已带 ct 的 skb 不重复处理;`IP_CT_UNTRACKED`(raw 表 `--notrack` 或 MLD)直接放行;带着**模板**(template,`IPS_TEMPLATE`,由 `xt_CT`/nft `ct` 为新连接准备的"期望属性")时清掉 `skb->_nfct`,模板留在局部变量 `tmpl` 里供 `init_conntrack()` 参考(zone、helper、timeout、labels、synproxy、事件掩码),函数末尾 `nf_ct_put(tmpl)`。
- **无效包不丢弃**:L4 状态机返回 `-NF_ACCEPT` 表示"这个包没法归类",conntrack 只是把它标为不跟踪(`skb->_nfct = 0`)并返回 `NF_ACCEPT`——要不要丢是 filter 表的事(无 ct 的包在 `-m state --state INVALID` 或 nft `ct state invalid` 看来是 INVALID)。
- `-NF_REPEAT` 是 TCP 状态机的特殊请求:收到重开连接的 SYN 时它已 `nf_ct_kill()` 旧 ct,需要重新走一遍 `resolve_normal_ct()`。
- `resolve_normal_ct()`(`:1862`)命中后按**命中的节点方向**决定 `ctinfo`:命中 ORIGINAL 节点且未 `IPS_SEEN_REPLY` 为 `IP_CT_NEW`(expectation 派生为 `IP_CT_RELATED`),已 `IPS_SEEN_REPLY` 一律 `IP_CT_ESTABLISHED`,命中 REPLY 节点为 `IP_CT_ESTABLISHED_REPLY`;方向不需要比较地址。

### 4.4 `net/netfilter/nf_conntrack_core.c:1179(__nf_conntrack_confirm)` 的插入与冲突

```c
	if (unlikely(nf_ct_is_dying(ct))) {
		NF_CT_STAT_INC(net, insert_failed);
		goto dying;
	}

	max_chainlen = MIN_CHAINLEN + get_random_u32_below(MAX_CHAINLEN);
	/* See if there's one in the list already, including reverse */
	hlist_nulls_for_each_entry(h, n, &nf_conntrack_hash[hash], hnnode) {
		if (nf_ct_key_equal(h, &ct->tuplehash[IP_CT_DIR_ORIGINAL].tuple,
				    zone, net))
			goto out;
		if (chainlen++ > max_chainlen)
			goto chaintoolong;
	}
	/* ... 对 reply_hash 做同样检查 ... */

	/* Timeout is relative to confirmation time, not original setting time */
	ct->timeout += nfct_time_stamp;

	__nf_conntrack_insert_prepare(ct);

	__nf_conntrack_hash_insert(ct, hash, reply_hash);

	smp_mb__before_atomic();
	set_bit(IPS_CONFIRMED_BIT, &ct->status);
	/* ... 解锁;缓存 IPCT_RELATED/IPCT_NEW 事件 ... */
out:
	ret = nf_ct_resolve_clash(skb, h, reply_hash);
```

- 函数开头就排除了非原始方向的包:只有**发起方向的某个包**到达 confirm 钩子才会插入(回包不可能先于首包到达本机出口)。`nf_ct_is_dying` 检查放在加锁之后,防止与用户态 `nf_ct_get_next_corpse()` 遍历删除竞争。
- `hash` 不是重算的,而是 `__nf_conntrack_alloc()`(`:1650`)时"偷"存在 `tuplehash[REPLY].hnnode.pprev` 里的原始哈希值(`scale_hash()` 后再用)——省一次 siphash。
- 链长上限随机化(50~80)是对哈希碰撞 DoS 的缓解:按默认 `nf_conntrack_max = 桶数`、每条连接两个节点计算,平均链长约 2;超过上限宁可丢包也不让查找退化成线性扫描。
- 顺序 `timeout → insert → IPS_CONFIRMED`:无锁查找的 `nf_ct_key_equal()` 要求 `IPS_CONFIRMED`,而 `nf_ct_should_gc()` 在 `is_confirmed()` 之后用 `smp_acquire__after_ctrl_dep()` 配对这里的 `smp_mb__before_atomic()`,保证读者看到 CONFIRMED 时 `timeout` 与链表节点已就绪。
- 冲突时 `goto out` 把赢家的 `h` 交给 `nf_ct_resolve_clash()`(`:1145`):TCP 不允许 clash 直接丢;UDP/ICMP 尝试把当前 skb 重新关联到赢家(所以两个线程同五元组的 UDP 不会丢包)。

### 4.5 `net/netfilter/nf_conntrack_proto_tcp.c:1001(nf_conntrack_tcp_packet)`:状态转移与超时

```c
	spin_lock_bh(&ct->lock);
	old_state = ct->proto.tcp.state;
	dir = CTINFO2DIR(ctinfo);
	index = get_conntrack_index(th);
	new_state = tcp_conntracks[dir][index][old_state];

	switch (new_state) {
	case TCP_CONNTRACK_SYN_SENT:
		/* ... TIME_WAIT/CLOSE 下重开:nf_ct_kill(ct) 后 return -NF_REPEAT ... */
	case TCP_CONNTRACK_IGNORE:
		/* ... 记录 last_* 供后续重新同步 ... */
		spin_unlock_bh(&ct->lock);
		return NF_ACCEPT;
	case TCP_CONNTRACK_MAX:
		spin_unlock_bh(&ct->lock);          /* 无效(除 synproxy keep-alive) */
		return -NF_ACCEPT;
	case TCP_CONNTRACK_CLOSE:
		/* ... RST 的序列号校验 ... */
	/* ... */
	}

	res = tcp_in_window(ct, dir, index, skb, dataoff, th, &log);
	switch (res) {
	case NFCT_TCP_IGNORE:
		spin_unlock_bh(&ct->lock);
		return NF_ACCEPT;
	case NFCT_TCP_INVALID:
		lowered_timeout = nf_tcp_handle_invalid(ct, dir, index);
		spin_unlock_bh(&ct->lock);
		return -NF_ACCEPT;
	case NFCT_TCP_ACCEPT:
		break;
	}
     in_window:
	ct->proto.tcp.state = new_state;
	/* ... 选 timeout:retrans >= tcp_max_retrans → RETRANS;DATA_UNACKNOWLEDGED → UNACK ... */
	spin_unlock_bh(&ct->lock);

	if (new_state != old_state)
		nf_conntrack_event_cache(IPCT_PROTOINFO, ct);
	/* ... 无 SEEN_REPLY 时 RST → nf_ct_kill_acct();SYN 重传不续期 ... */
	nf_ct_refresh_acct(ct, ctinfo, skb, timeout);
```

- 所有对 `ct->proto.tcp` 的读写都在 `ct->lock` 下(同一连接的包可能在不同 CPU 并发处理)。
- 状态表给出的是"表驱动"结果,`switch` 再叠加表表达不了的例外(重开、失步重新同步、challenge ACK、RST 校验),最后 `tcp_in_window()` 独立判断序列号是否在窗口内——**状态合法不等于窗口合法**,两者都通过才更新 `ct->proto.tcp.state`。
- `INVALID` 的包不与 ct 关联(`-NF_ACCEPT` → `nf_conntrack_in()` 清掉 `skb->_nfct` 并归还引用:尚未 confirm 的 ct 引用归零即被释放,已 confirm 的留在表中直到超时)。对已 `IPS_ASSURED` 的连接,`nf_tcp_handle_invalid()`(`:765`)还会把 FIN/RST 引发的无效缩短到 `UNACK` 超时——让状态机已经失步的连接尽快被 GC 淘汰,同时不因一次乱序立刻删掉活跃连接。

### 4.6 `net/netfilter/nf_conntrack_proto.c:134(nf_confirm)`

```c
	ct = nf_ct_get(skb, &ctinfo);
	if (!ct || in_vrf_postrouting(state))
		return NF_ACCEPT;

	help = nfct_help(ct);

	seqadj_needed = test_bit(IPS_SEQ_ADJUST_BIT, &ct->status) && !nf_is_loopback_packet(skb);
	if (!help && !seqadj_needed)
		return nf_conntrack_confirm(skb);

	/* helper->help() do not expect ICMP packets */
	if (ctinfo == IP_CT_RELATED_REPLY)
		return nf_conntrack_confirm(skb);
	/* ... 按 nf_ct_l3num 算出 L4 头偏移 protoff ... */

	if (help) {
		helper = rcu_dereference(help->helper);
		if (helper) {
			helper_cb = rcu_dereference(helper->help);
			if (helper_cb) {
				ret = helper_cb(skb, protoff, ct, ctinfo);
				if (ret != NF_ACCEPT)
					return ret;
			}
		}
	}

	if (seqadj_needed &&
	    !nf_ct_seq_adjust(skb, ct, ctinfo, protoff)) {
		NF_CT_STAT_INC_ATOMIC(nf_ct_net(ct), drop);
		return NF_DROP;
	}

	/* We've seen it coming out the other side: confirm it */
	return nf_conntrack_confirm(skb);
```

- 为什么 helper 与 seqadj 放在 confirm 钩子而不是 conntrack 钩子:它们必须看到**NAT 改写之后**的包(NAT 在 ±100 优先级,confirm 在 `INT_MAX`),helper 算出的期望地址、序列号偏移才与线上一致;而且此时包已经通过 filter,不会给将被丢弃的包建立 expectation。
- `nf_is_loopback_packet()` 排除回环:本机到本机的包不会跨 NAT,不需要 seqadj。
- 快路径 `!help && !seqadj_needed` 直接跳到 `nf_conntrack_confirm()`(`include/net/netfilter/nf_conntrack_core.h:55`:未 confirm 则 `__nf_conntrack_confirm()`,成功后 `nf_ct_deliver_cached_events()`),对绝大多数连接只多一次位测试。
- `helper_cb` 可能 `skb_linearize()` 并改写载荷(FTP),失败即 `NF_DROP`;helper 的返回值直接作为 verdict。

### 4.7 `net/netfilter/nf_nat_core.c:893(nf_nat_inet_fn)`

```c
	enum nf_nat_manip_type maniptype = HOOK2MANIP(state->hook);

	ct = nf_ct_get(skb, &ctinfo);
	if (!ct || in_vrf_postrouting(state))
		return NF_ACCEPT;

	nat = nfct_nat(ct);

	switch (ctinfo) {
	case IP_CT_RELATED:
	case IP_CT_RELATED_REPLY:
	case IP_CT_NEW:
		if (!nf_nat_initialized(ct, maniptype)) {
			struct nf_nat_lookup_hook_priv *lpriv = priv;
			struct nf_hook_entries *e = rcu_dereference(lpriv->entries);
			unsigned int ret;
			int i;

			if (!e)
				goto null_bind;

			for (i = 0; i < e->num_hook_entries; i++) {
				ret = e->hooks[i].hook(e->hooks[i].priv, skb, state);
				if (ret != NF_ACCEPT)
					return ret;
				if (nf_nat_initialized(ct, maniptype))
					goto do_nat;
			}
null_bind:
			ret = nf_nat_alloc_null_binding(ct, state->hook);
			if (ret != NF_ACCEPT)
				return ret;
		} else {
			if (nf_nat_oif_changed(state->hook, ctinfo, nat, state->out))
				goto oif_changed;
		}
		break;
	default: /* ESTABLISHED */
		if (nf_nat_oif_changed(state->hook, ctinfo, nat, state->out))
			goto oif_changed;
	}
do_nat:
	return nf_nat_packet(ct, ctinfo, state->hook, skb);

oif_changed:
	nf_ct_kill_acct(ct, ctinfo, skb);
	return NF_DROP;
```

- 查表钩子链 `lpriv->entries` 是**每个钩子点一条**(由 `nf_nat_register_fn()`(`:1178`)按钩子号分配 `priv`),里面是按优先级排好的 `ipt_do_table`/`nft_nat_do_chain`;每个钩子自己决定要不要对该包调用 `nf_nat_setup_info()`,一旦某方向的 `_DONE` 位置上就停止遍历——这就是"iptables nat 表与 nftables nat 链谁先注册谁先匹配"的实现。`RELATED`(ICMP 差错)也走这条路径,是因为非 ICMP 的 RELATED 包由 `nf_nat_ipv4_fn()` 放行至此,而 ICMP 差错在那里就被 `nf_nat_icmp_reply_translation()` 翻译并返回了。
- 没有任何规则命中时仍要 `null_bind`:即使地址不变,也要保证 tuple 唯一并登记到 `nat_bysource`,这样后续同一 socket 的连接能通过 `find_appropriate_src()` 复用同一个源映射,masquerade 也能在 `nat->masq_index` 变化时作出正确决定。
- `oif_changed`:masquerade 连接从另一个设备出去说明路由已变,继续用旧映射会把回复引到错误接口,直接丢弃让客户端重连。

### 4.8 `net/netfilter/nf_nat_core.c:759(nf_nat_setup_info)`

```c
	if (nf_ct_is_confirmed(ct))        /* 已在表中,reply tuple 不能再改 */
		return NF_ACCEPT;
	/* 当前包看起来的样子 = reply tuple 取反(此前的 manip 已反映在 reply 里) */
	nf_ct_invert_tuple(&curr_tuple, &ct->tuplehash[IP_CT_DIR_REPLY].tuple);

	get_unique_tuple(&new_tuple, &curr_tuple, range, ct, maniptype);

	if (!nf_ct_tuple_equal(&new_tuple, &curr_tuple)) {
		struct nf_conntrack_tuple reply;

		/* Alter conntrack table so will recognize replies. */
		nf_ct_invert_tuple(&reply, &new_tuple);
		nf_conntrack_alter_reply(ct, &reply);

		if (maniptype == NF_NAT_MANIP_SRC)
			ct->status |= IPS_SRC_NAT;
		else
			ct->status |= IPS_DST_NAT;

		if (nfct_help(ct) && !nfct_seqadj(ct))   /* 有 helper 就预分配 seqadj */
			if (!nfct_seqadj_ext_add(ct))
				return NF_DROP;
	}

	if (maniptype == NF_NAT_MANIP_SRC) {
		/* hash_by_src → nf_nat_bysource 链表头,持 nf_nat_locks[] 自旋锁挂入 */
		hlist_add_head_rcu(&ct->nat_bysource, &nf_nat_bysource[srchash]);
	}

	if (maniptype == NF_NAT_MANIP_DST)
		ct->status |= IPS_DST_NAT_DONE;
	else
		ct->status |= IPS_SRC_NAT_DONE;
```

- **只改 reply tuple** 是整个 NAT 的基石:原始 tuple 保持客户端的真实地址,所以 `SO_ORIGINAL_DST`(`getorigdst()`,`net/netfilter/nf_conntrack_proto.c:272`)、日志、`conntrack -L` 都能看到真实源;回复方向的包查表命中的是 REPLY 节点,其 tuple 就是映射后的地址,改写目标自然就是客户端真实地址。
- `IPS_SRC_NAT`/`IPS_DST_NAT` 与 `*_DONE` 是两组位:前者表示"真的改了地址",`nf_nat_packet()`(`:855`)据此决定是否改写;后者表示"该方向已经决策过",`nf_nat_inet_fn()` 据此跳过查表。null binding 在地址不变时只有 `_DONE` 没有 `NAT`。同一连接可以先后做 DNAT(`PRE_ROUTING`/`LOCAL_OUT`)和 SNAT(`POST_ROUTING`/`LOCAL_IN`),第二次以当前 reply 取反为基础,叠加在第一次之上。
- 源 NAT 的连接挂到 `nf_nat_bysource`(`nf_nat_cleanup_conntrack()`,`:984` 在 ct 销毁时摘除),供 `find_appropriate_src()`、`nf_nat_proto_clean()`(`:994`,卸载某个 NAT 协议模块时清理相关连接)遍历。

### 4.9 `net/ipv4/netfilter/ip_tables.c:223(ipt_do_table)`

```c
	e = get_entry(table_base, private->hook_entry[hook]);

	do {
		if (!ip_packet_match(ip, indev, outdev, &e->ip, acpar.fragoff)) {
 no_match:
			e = ipt_next_entry(e);
			continue;
		}

		xt_ematch_foreach(ematch, e) {          /* 逐个 match */
			acpar.match     = ematch->u.kernel.match;
			acpar.matchinfo = ematch->data;
			if (!acpar.match->match(skb, &acpar))
				goto no_match;
		}

		counter = xt_get_this_cpu_counter(&e->counters);   /* 命中即计数 */
		ADD_COUNTER(*counter, skb->len, 1);

		t = ipt_get_target_c(e);
		/* Standard target? */
		if (!t->u.kernel.target->target) {
			int v;

			v = ((struct xt_standard_target *)t)->verdict;
			if (v < 0) {                       /* 绝对判决 */
				if (v != XT_RETURN) {
					verdict = (unsigned int)(-v) - 1;
					break;
				}
				if (stackidx == 0) {           /* 内建链 RETURN → policy */
					e = get_entry(table_base, private->underflow[hook]);
				} else {                       /* 用户链 RETURN → 弹栈 */
					e = jumpstack[--stackidx];
					e = ipt_next_entry(e);
				}
				continue;
			}
			if (table_base + v != ipt_next_entry(e) &&
			    !(e->ip.flags & IPT_F_GOTO)) { /* -j 跳转压栈,-g 不压 */
				if (unlikely(stackidx >= private->stacksize)) {
					verdict = NF_DROP;
					break;
				}
				jumpstack[stackidx++] = e;
			}

			e = get_entry(table_base, v);
			continue;
		}

		verdict = t->u.kernel.target->target(skb, &acpar);
		if (verdict == XT_CONTINUE) {
			ip = ip_hdr(skb);                /* target 可能改了包 */
			e = ipt_next_entry(e);
		} else {
			break;
		}
	} while (!acpar.hotdrop);
```

- 表在用户态是"链"的集合,在内核里是**一个扁平数组**,跳转就是偏移:`verdict >= 0` 是目标规则相对 `table_base` 的偏移,`XT_RETURN` 是特殊的负值;用户链没有环路(`mark_source_chains()` 保证),所以 `stacksize = 用户链数` 的栈够用。`underflow[hook]` 是该钩子入口链的 policy 规则,`-j RETURN` 从内建链返回时直接落到它。
- 计数器在匹配成功后、target 之前累加,所以 `-j RETURN`/`DROP` 的规则也计数;每 CPU 计数器在 `get_entries()` 读侧求和。
- `xt_write_recseq_begin()/end()` 包住整个循环(为 `xt_replace_table()` 的等待服务),`local_bh_disable()` 保证不被同 CPU 的软中断抢占;`table->private` 用 `READ_ONCE()` 读取一次,与后面的 `private->*` 构成地址依赖。`hotdrop`:match 发现包头不完整时置位,循环退出后返回 `NF_DROP`——对畸形包宁可丢弃也不让后面的 match 读到越界数据。

### 4.10 `net/netfilter/nf_tables_core.c:250(nft_do_chain)`

```c
	bool genbit = READ_ONCE(net->nft.gencursor);   /* regs 为 20 个 32 位寄存器 */
	struct nft_jumpstack jumpstack[NFT_JUMP_STACK_SIZE];
do_chain:
	blob = genbit ? rcu_dereference(chain->blob_gen_1)
		      : rcu_dereference(chain->blob_gen_0);
	rule = (struct nft_rule_dp *)blob->data;
next_rule:
	regs.verdict.code = NFT_CONTINUE;
	for (; !rule->is_last ; rule = nft_rule_next(rule)) {
		nft_rule_dp_for_each_expr(expr, last, rule) {
			if (expr->ops == &nft_cmp_fast_ops)          /* 快路径 */
				nft_cmp_fast_eval(expr, &regs);
			else if (expr->ops == &nft_cmp16_fast_ops)
				nft_cmp16_fast_eval(expr, &regs);
			else if (expr->ops == &nft_bitwise_fast_ops)
				nft_bitwise_fast_eval(expr, &regs);
			else if (expr->ops != &nft_payload_fast_ops ||
				 !nft_payload_fast_eval(expr, &regs, pkt))
				expr_call_ops_eval(expr, &regs, pkt);

			if (regs.verdict.code != NFT_CONTINUE)
				break;
		}

		switch (regs.verdict.code) {
		case NFT_BREAK:
			regs.verdict.code = NFT_CONTINUE;
			continue;
		case NFT_CONTINUE:
			continue;
		}
		break;
	}

	switch (regs.verdict.code & NF_VERDICT_MASK) {
	case NF_ACCEPT:
	case NF_QUEUE:
	case NF_STOLEN:
		return regs.verdict.code;
	case NF_DROP:
		return NF_DROP_REASON(pkt->skb, SKB_DROP_REASON_NETFILTER_DROP, EPERM);
	}

	switch (regs.verdict.code) {
	case NFT_JUMP:
		if (unlikely(stackptr >= NFT_JUMP_STACK_SIZE))
			return NF_DROP_REASON(pkt->skb, SKB_DROP_REASON_NETFILTER_DROP, ELOOP);
		jumpstack[stackptr].rule = nft_rule_next(rule);
		stackptr++;
		fallthrough;
	case NFT_GOTO:
		chain = regs.verdict.chain;
		goto do_chain;
	case NFT_CONTINUE:
	case NFT_RETURN:
		break;
	}

	if (stackptr > 0) {
		stackptr--;
		rule = jumpstack[stackptr].rule;
		goto next_rule;
	}
	/* ... nft_update_chain_stats();返回基链 policy ... */
```

- 与 iptables 的"verdict 是偏移"不同,nftables 的 verdict 是 `NFT_JUMP`/`NFT_GOTO` + 目标 `chain` 指针,跳转栈存的是"回来后要执行的下一条规则",栈深 `NFT_JUMP_STACK_SIZE` 有界(commit 时 `nft_chain_validate()` 已排除环路)。
- 双缓冲 blob:`genbit` 在函数入口读一次,同一次遍历里即使 commit 切换了游标,各链看到的仍是同一代规则,避免半新半旧;旧 blob 在 `synchronize_rcu()` 后释放。
- 第一个 `switch` 用 `& NF_VERDICT_MASK` 区分**netfilter verdict**(直接返回给 `nf_hook_slow`,与 iptables/conntrack 共享同一套语义)与 **nftables 内部控制码**(`NFT_JUMP` 等,值 > 255)。`NF_DROP` 走 `NF_DROP_REASON`,释放 skb 并把 `EPERM` 编进返回值。
- 快路径内联:最常用的 `cmp`(单 32 位比较)、`cmp16`、`bitwise`、`payload` 提取直接写成函数调用而不是间接 `eval`,配合 `expr_call_ops_eval()`(`:203`)的直接调用表,缓解 retpoline 开销。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `CONFIG_NETFILTER` | 钩子框架;为 n 时 `NF_HOOK()` 退化为直接调用 `okfn` | `net/Kconfig:164`,`include/linux/netfilter.h:416` 起的桩函数 |
| `CONFIG_NETFILTER_ADVANCED` | 显示并允许选择更多 netfilter 选项(events、timestamp 等依赖它) | `net/Kconfig:219` |
| `CONFIG_NETFILTER_INGRESS` / `CONFIG_NETFILTER_EGRESS` / `CONFIG_NETFILTER_SKIP_EGRESS` | 设备层 ingress/egress 钩子;后者决定 `nf_skip_egress()` 是否真的设置 `skb->nf_skip_egress` | `net/netfilter/Kconfig:5`、`:13`、`:19`,`include/linux/netfilter_netdev.h` |
| `CONFIG_NETFILTER_XTABLES`,`CONFIG_NETFILTER_XT_TARGET_TRACE` | xtables 核心(`x_tables.c`),被 `IP_NF_*`/`IP6_NF_*` 选中;`iptables -j TRACE` 的 `nf_trace` 路径 | `net/netfilter/Kconfig:729`、`:1089` |
| `CONFIG_IP_NF_IPTABLES` / `FILTER` / `NAT` / `MANGLE` / `RAW` / `SECURITY` | iptables 核心与五张内建表(`CONFIG_IP_NF_NAT` 选中 `NF_NAT`) | `net/ipv4/netfilter/Kconfig:130`–`:313` |
| `CONFIG_IP6_NF_IPTABLES`(及 `IP6_NF_FILTER/NAT/MANGLE/RAW`) | ip6tables | `net/ipv6/netfilter/Kconfig:80` |
| `CONFIG_NF_CONNTRACK` | conntrack 核心(默认 `m`);选中 `NF_DEFRAG_IPV4`/`IPV6` | `net/netfilter/Kconfig:82` |
| `CONFIG_NF_CONNTRACK_PROCFS` | `/proc/net/nf_conntrack` 与 `/proc/net/stat/nf_conntrack`(标注 OBSOLETE,默认关) | `net/netfilter/Kconfig:148`,`net/netfilter/nf_conntrack_standalone.c:484` |
| `CONFIG_NF_CONNTRACK_EVENTS` | 事件缓存与 notifier(ctnetlink 的事件多播依赖它) | `net/netfilter/Kconfig:157`,`nf_conntrack_ecache.c` |
| `CONFIG_NF_CONNTRACK_TIMEOUT` / `TIMESTAMP` / `LABELS` / `MARK` / `SECMARK` / `ZONES` / `ACCT`(由 `NETFILTER_XT_MATCH_CONNTRACK` 等选中) | 各类扩展 | `net/netfilter/Kconfig:114`–`:188` |
| `CONFIG_NF_CT_PROTO_SCTP` / `GRE` | SCTP/GRE 状态机 | `net/netfilter/Kconfig:198`、`:201` |
| `CONFIG_NF_CONNTRACK_FTP`(及其他 `NF_CONNTRACK_<proto>`) | 应用层 helper | `net/netfilter/Kconfig:227` |
| `CONFIG_NETFILTER_NETLINK`,`CONFIG_NETFILTER_NETLINK_HOOK` | nfnetlink 核心;`nfnetlink_hook` 可 dump 钩子链(读 `net->nf.hook_base_seq`) | `net/netfilter/Kconfig:24`、`:32` |
| `CONFIG_NETFILTER_NETLINK_QUEUE` / `LOG` / `ACCT` / `GLUE_CT` | nfnetlink_queue、ulogd、nfacct、queue 与 ctnetlink 的粘合(`nfnl_ct_hook`) | `net/netfilter/Kconfig:54`–`:82`、`:398` |
| `CONFIG_NF_NAT` | NAT 核心(`nf_nat_inet_fn`);各 `NF_NAT_<proto>` 是 NAT helper | `net/netfilter/Kconfig:407` |
| `CONFIG_NF_NAT_MASQUERADE` / `REDIRECT` / `FTP` 等 | `-j MASQUERADE`/`REDIRECT` 与各协议 NAT helper | `net/netfilter/Kconfig` |
| `CONFIG_NETFILTER_SYNPROXY` | SYN proxy(`nf_synproxy_core.c`、`IPS_SEQ_ADJUST` 的另一用户) | `net/netfilter/Kconfig:450` |
| `CONFIG_NF_TABLES` / `_INET` / `_IPV4` / `_IPV6` / `_ARP` / `_BRIDGE` / `_NETDEV`,`CONFIG_NFT_*`,`CONFIG_NFT_COMPAT` | nftables 核心与各 family 的 filter/nat 链类型、各表达式、与 xtables 的兼容层 | `net/netfilter/Kconfig:455`–`:591` |
| `CONFIG_NF_FLOW_TABLE` | flowtable 卸载/offload(`IPS_OFFLOAD`,本文不展开) | `net/netfilter/Kconfig:711` |

> v7.3.9 中已无 `CONFIG_NF_CONNTRACK_HELPER` 与 `CONFIG_NF_CONNTRACK_CHAIN_EVENTS`。

### 5.2 模块参数与 sysctl

| 名称 | 位置 | 作用 |
| ---- | ---- | ---- |
| `nf_conntrack.enable_hooks` | `net/netfilter/nf_conntrack_standalone.c:30` | 为真时每个 netns 初始化即 `nf_ct_netns_get(NFPROTO_INET)`,不等用户 |
| `nf_conntrack.hashsize` | `net/netfilter/nf_conntrack_proto.c:697` | 启动参数指定哈希桶数(之后经 `nf_conntrack_set_hashsize()` 可在线调整) |
| `nf_conntrack_acct.acct` / `nf_conntrack_tstamp.tstamp` | `net/netfilter/nf_conntrack_acct.c:22`、`nf_conntrack_timestamp.c:19` | 新 netns 的 `nf_conntrack_acct`/`nf_conntrack_timestamp` 初值 |
| `iptable_filter.forward` / `iptable_raw.raw_before_defrag` | `net/ipv4/netfilter/iptable_filter.c:34`、`net/ipv4/netfilter/iptable_raw.c:15` | 新 netns 的 FORWARD 链默认 DROP / raw 表挂到 -450 优先级(在 conntrack 重组之前) |
| `net.netfilter.nf_conntrack_max` / `nf_conntrack_count` | `nf_conntrack_standalone.c:647`/`:656` | 表上限(默认 = 桶数,`net.nf_conntrack_max`(`:926`)是旧路径)/ 当前条目数(只读) |
| `net.netfilter.nf_conntrack_buckets` | `:662` | 写入触发 `nf_conntrack_hash_resize()` |
| `net.netfilter.nf_conntrack_checksum` | `:669` | 为 1 时 `PRE_ROUTING` 上 TCP/UDP/ICMP 校验和错误包不跟踪 |
| `net.netfilter.nf_conntrack_log_invalid` | `:678` | 非 0 时记录 INVALID 原因(协议号,255 = 全部);写入时若无 logger 自动加载 `nf_log_syslog` |
| `net.netfilter.nf_conntrack_expect_max` | `:685` | 每 netns expectation 上限 |
| `net.netfilter.nf_conntrack_acct` / `events` / `timestamp` | `:694`–`:715` | 新连接是否分配对应扩展 |
| `net.netfilter.nf_conntrack_generic_timeout`、`tcp_timeout_{syn_sent,syn_recv,established,fin_wait,close_wait,last_ack,time_wait,close,max_retrans,unacknowledged}`、`tcp_loose`、`tcp_be_liberal`、`tcp_ignore_invalid_rst`、`tcp_max_retrans`、`udp_timeout`、`udp_timeout_stream`、`icmp_timeout`、`icmpv6_timeout`、`sctp_timeout_*`、`gre_timeout(_stream)` | `:725`–`:935` | 各协议超时与开关,`.data` 在 `nf_conntrack_standalone_init_tcp_sysctl()` 等处指向每 netns 的 `nf_tcp_net`/`nf_udp_net`/… |
| `net.netfilter.nf_flowtable_tcp_timeout` / `nf_flowtable_udp_timeout` | 同上表 | flowtable 卸载连接的超时(`CONFIG_NF_FLOW_TABLE`) |
| `net.netfilter.nf_conntrack_frag6_{timeout,low_thresh,high_thresh}` | `net/ipv6/netfilter/nf_conntrack_reasm.c:48`–`:60` | conntrack 自己的 IPv6 重组队列 |
| `net.netfilter.nf_log_all_netns` | `net/netfilter/nf_log.c:429` | 允许非 init_net 向内核日志写 netfilter 日志 |
| `net.netfilter.nf_log.<pf 编号>` | `nf_log.c:519` 附近注册 | 为 IPv4(2)/IPv6(10)/ARP(3)/bridge(7) 选择 logger |

非 init_net 中 `nf_conntrack_max`/`expect_max`/`buckets` 为只读(`nf_conntrack_standalone_init_sysctl()`,`:1006`)。v7.3.9 中已无 `net.netfilter.nf_conntrack_helper`。

### 5.3 `/proc`

| 路径 | 内容 | 条件 |
| ---- | ---- | ---- |
| `/proc/net/nf_conntrack` | 每行一条连接:`l3proto 编号 l4proto 编号 剩余超时 [l4 状态] src= dst= sport= dport= [zone] [acct] [UNREPLIED] 回复 tuple … [ASSURED]/[OFFLOAD] mark= secctx= use=`,由 `ct_seq_show()`(`nf_conntrack_standalone.c:302`)输出 | `CONFIG_NF_CONNTRACK_PROCFS` |
| `/proc/net/stat/nf_conntrack` | 每 CPU 统计 `entries clashres found new invalid ignore delete chainlength insert insert_failed drop early_drop icmp_error expect_new expect_create expect_delete search_restart`(`ct_cpu_seq_show()`,`:440`),对应 `ip_conntrack_stat` | 同上 |
| `/proc/net/nf_conntrack_expect` | expectation 列表(`exp_seq_show`,`nf_conntrack_expect.c:713`) | 始终(`CONFIG_PROC_FS`) |
| `/proc/net/ip_tables_names` / `ip_tables_matches` / `ip_tables_targets` | 已加载的表 / match / target(`xt_proto_init()`,`x_tables.c:2019`,`xt_prefix[af]` 拼出名字);ip6 对应 `ip6_tables_*` | `CONFIG_PROC_FS` |
| `/proc/sys/net/netfilter/` | 每 netns 的 `nf_log_*` sysctl 目录(即 `net.netfilter.*` 所在处) | `CONFIG_SYSCTL` |

## 6. 与其他模块的交互

- **IP 层**:五处 `NF_HOOK()` 调用点、`IPSKB_REROUTED`(SNAT 后重路由跳过 POST_ROUTING)、`ip_route_me_harder()`、`ip_defrag()` 的 `IP_DEFRAG_CONNTRACK_IN/OUT` 用户、`ICMP` 差错的 `icmp_send()` 见 [06-net-ip.md](./06-net-ip.md)。
- **收发主干**:GRO 批量的 `NF_HOOK_LIST()`、`__dev_queue_xmit()`/`__netif_receive_skb_core()` 里的 `nf_hook_egress()`/`nf_skip_egress()`/`nf_ingress()`、`net_inc_egress_queue()` 的作用见 [03-net-tx-rx.md](./03-net-tx-rx.md);`skb->_nfct`、`skb->cb` 与 `nf_reset_ct()` 的调用时机见 [01-net-skbuff.md](./01-net-skbuff.md)。
- **socket 层**:`IPT_SO_SET_REPLACE` 等 setsockopt 入口、`SO_ORIGINAL_DST`/`IP6T_SO_ORIGINAL_DST`(`nf_sockopt_ops` 的注册与分发 `nf_setsockopt()`)、early demux 带来的 `skb->sk` 与 `nf_nat_ipv4_local_in()` 的 `skb_orphan()` 见 [04-net-socket.md](./04-net-socket.md)。
- **netlink**:nfnetlink 复用的 `nlmsg_*`/`netlink_kernel_create()`/`nla_*`/`netlink_extack` 见 [05-net-netlink.md](./05-net-netlink.md)。
- **路由**:DNAT 后的 `skb_dst_drop()` + `ip_route_input_noref()` 重查、`ip_route_me_harder()`、`nf_route()`、`ip_rt_info` 保存与 `nf_reroute()` 见 [07-net-route.md](./07-net-route.md)。
- **邻居**:NAT 后的包经 `ip_finish_output2()` → `neigh_output()`,bridge family 钩子(`NF_BR_*`)与 `br_netfilter` 见 [08-net-neighbour.md](./08-net-neighbour.md)。
- **TCP**:`nf_conntrack_tcp_packet()` 的窗口检查是 [09-net-tcp.md](./09-net-tcp.md) 里真实 TCP 输入处理的简化镜像(没有 TIME_WAIT 定时器、按 `tcp_timeouts[]` 近似);`REJECT` target 构造 RST/ICMP 时调用 `nf_ct_set_closing()`(`net/ipv4/netfilter/nf_reject_ipv4.c:313`),经 `nf_ct_hook->set_closing` 进入 `nf_conntrack_tcp_set_closing()` 把连接直接标为 `CLOSE`。
- **UDP/RAW/ping**:`nf_conntrack_udp_packet()`、ICMP echo 的 tuple、`IP_NODEFRAG`(`ipv4_conntrack_local()` 放行)见 [11-net-udp.md](./11-net-udp.md)。
- **流量控制**:tc 的 `act_ct`(`net/sched/act_ct.c`,自己调用 `nf_conntrack_in()`/`nf_conntrack_confirm()` 并使用 `nf_ct_deliver_cached_events()`)与 `nf_conntrack_ovs.c`;ingress 上 tc 与 netfilter 的先后顺序见 [12-net-sched.md](./12-net-sched.md)。
- **同步原语**:钩子数组的 RCU 替换、conntrack 的 `hlist_nulls` + `SLAB_TYPESAFE_BY_RCU`、`nf_conntrack_generation` seqcount、`xt_recseq` 见 [../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/52-seqlock.md](../sync/52-seqlock.md);per-CPU 统计与 `xt_write_recseq_begin()` 见 [../sync/55-percpu-sync.md](../sync/55-percpu-sync.md);`nf_conntrack_lock()` 的 acquire/release 配对与 [../sync/19-lock.md](../sync/19-lock.md)。
- **命名空间**:每 netns 的钩子头、`nf_ct_netns_get()` 的用户计数、`nf_conntrack_pernet_init()`/`nf_conntrack_cleanup_net_list()`、`net_hash_mix()` 参与哈希、`nf_conntrack_net_id` pernet 数据见 [../process/59-namespace.md](../process/59-namespace.md)。
- **软中断与工作队列**:钩子在软中断上下文运行(`GFP_ATOMIC` 分配、`local_bh_disable()`),GC 与事件重试用 `system_power_efficient_wq` 上的 `delayed_work`(`gc_worker`、`ecache_work`)见 [../interrupt/08-softirq.md](../interrupt/08-softirq.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)。
- **IPsec**:`nf_xfrm_me_harder()`、`xfrm4_policy_check()` 只在本文提及,不展开。
- **XDP/BPF**:`NF_HOOK_OP_BPF` 钩子类型与 `nf_bpf_link.c`、`nf_conntrack_bpf.c` 见 [14-net-xdp.md](./14-net-xdp.md);整体定位见 [00-net-overview.md](./00-net-overview.md)。

## 7. 参考资料

- `Documentation/networking/nf_conntrack-sysctl.rst` —— `net.netfilter.nf_conntrack_*` 全部 sysctl 的含义
- `Documentation/networking/netfilter-sysctl.rst` —— `nf_log_all_netns`
- `Documentation/networking/nf_flowtable.rst` —— flowtable 卸载(本文未展开);`Documentation/netlink/specs/conntrack.yaml`、`Documentation/netlink/specs/nftables.yaml` —— ctnetlink 与 nftables netlink 消息的规范
- 相关文档:
  - [00-net-overview.md](./00-net-overview.md) —— 协议栈整体架构
  - [03-net-tx-rx.md](./03-net-tx-rx.md) —— `nf_ingress()`/`nf_hook_egress()` 的调用点与批量收发
  - [05-net-netlink.md](./05-net-netlink.md) —— nfnetlink 之外的 netlink 基础设施
  - [06-net-ip.md](./06-net-ip.md) —— 五个 IPv4 钩子所在的 IP 层路径
  - [07-net-route.md](./07-net-route.md) —— NAT 后重新路由的 FIB 侧
  - [09-net-tcp.md](./09-net-tcp.md) —— 真正的 TCP 状态机
  - [11-net-udp.md](./11-net-udp.md) —— UDP 与 ICMP echo
  - [12-net-sched.md](./12-net-sched.md) —— tc 与 netfilter 在 ingress/egress 上的协作
  - [../sync/20-rcu.md](../sync/20-rcu.md) —— 钩子数组与 conntrack 查找所依赖的 RCU;[../sync/55-percpu-sync.md](../sync/55-percpu-sync.md) —— per-CPU 统计与 seqcount
  - [../process/59-namespace.md](../process/59-namespace.md) —— 每 netns 的 netfilter 状态
