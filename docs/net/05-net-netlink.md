# 05 netlink 与 rtnetlink:网络控制面

> **对应源码**:`net/netlink/af_netlink.c`、`net/netlink/af_netlink.h`、`net/netlink/genetlink.c`、`net/netlink/policy.c`、`include/linux/netlink.h`、`include/net/netlink.h`、`include/uapi/linux/netlink.h`、`include/uapi/linux/genetlink.h`、`include/net/genetlink.h`、`net/core/rtnetlink.c`、`include/uapi/linux/rtnetlink.h`、`include/linux/rtnetlink.h`、`include/net/rtnetlink.h`、`net/ipv4/devinet.c`、`net/core/netdev-genl.c`、`lib/nlattr.c`
> **内核版本**:v7.3.9

## 1. 概述

网络协议栈的数据面(收发包)在内核内部闭环,控制面(配置设备、地址、路由、邻居、qdisc,订阅链路事件,查询 socket 状态,接收设备 uevent)则需要一条**内核与用户态之间的双向消息通道**。netlink 就是这条通道:它是一个独立的地址族 `AF_NETLINK`,复用 BSD socket 的 `socket/sendmsg/recvmsg/poll` 系统调用,用**消息头 + TLV(Type-Length-Value,类型-长度-值)属性**描述结构化数据,既支持请求/应答,也支持内核主动组播通知。内核子系统之间也通过它通信——内核自己创建"kernel socket"向用户态广播事件。

在 netlink 之上建立了两套分发框架:

- **rtnetlink**(`net/core/rtnetlink.c`,协议号 `NETLINK_ROUTE`):固定消息类型(`RTM_NEWLINK`、`RTM_GETADDR` …),按"协议族:消息类型"二维表分发到 handler,是 `ip`/`bridge`/`tc` 等传统工具的入口;
- **generic netlink / genetlink**(`net/netlink/genetlink.c`,协议号 `NETLINK_GENERIC`):把 netlink 消息类型用作"家族 ID",每个家族再用命令号 `cmd` 区分操作,家族可在运行期注册,是 netdev、ethtool、devlink、nl80211 等现代接口的标准入口。

```mermaid
flowchart TD
    U["用户态<br/>ip / ss / udev / nl80211 / 自定义守护进程"]
    SY["BSD socket 层<br/>socket / bind / sendmsg / recvmsg / poll"]
    AF["af_netlink.c<br/>portid 寻址 · rhashtable 查找 · unicast/broadcast · dump · ACK/extack"]
    U --> SY --> AF
    AF -->|"NETLINK_ROUTE (0)"| RT["rtnetlink.c<br/>rtnl_msg_handlers(family, type) · RTNL"]
    AF -->|"NETLINK_GENERIC (16)"| GE["genetlink.c<br/>genl_fam_idr · nlctrl 家族 · CTRL_CMD_GETPOLICY"]
    AF -->|"NETLINK_KOBJECT_UEVENT (15)"| KO["lib/kobject_uevent.c"]
    AF -->|"NETLINK_SOCK_DIAG (4)"| SD["net/core/sock_diag.c"]
    AF -->|"NETLINK_NETFILTER (12) / XFRM (6) / ..."| OT["nfnetlink / xfrm_user / ..."]
    RT --> DEV["net_device 配置<br/>newlink / setlink / dellink"]
    RT --> ADDR["IPv4/IPv6 地址<br/>devinet.c / addrconf.c"]
    RT --> FIB["路由 / 邻居 / qdisc"]
    GE --> FAM["netdev / ethtool / devlink / nl80211 ..."]
    DEV --> EVT["RTM_NEWLINK 组播 → RTNLGRP_LINK"]
    FAM --> EVT2["家族组播通知 → mcgrp_offset + group"]
    KO --> EVT3["uevent → group 1"]
```

主要协议号(`include/uapi/linux/netlink.h:9` 起,`MAX_LINKS` 为 32):

| 协议号 | 宏 | 用途 | kernel socket(每 netns) |
| ------ | -- | ---- | ------------------------ |
| 0 | `NETLINK_ROUTE` | 设备/地址/路由/邻居/qdisc 配置与事件 | `net->rtnl`,`rtnetlink_net_init()` |
| 2 | `NETLINK_USERSOCK` | 用户态自定义协议,无内核 handler | 无(`netlink_add_usersock_entry()` 只登记表项) |
| 4 | `NETLINK_SOCK_DIAG`(`NETLINK_INET_DIAG`) | socket 诊断(`ss`) | `net->diag_nlsk` |
| 6 | `NETLINK_XFRM` | IPsec SA/SPolicy | `net->xfrm.nlsk` |
| 9 | `NETLINK_AUDIT` | 审计日志与规则 | — |
| 12 | `NETLINK_NETFILTER` | iptables/nftables(conntrack、nfqueue) | — |
| 15 | `NETLINK_KOBJECT_UEVENT` | 设备模型 uevent(udev/mdev) | `lib/kobject_uevent.c:786` |
| 16 | `NETLINK_GENERIC` | generic netlink | `net->genl_sock`,`genl_pernet_init()` |

## 2. 关键数据结构

### 2.1 寻址:`struct sockaddr_nl`、portid 与 group

`include/uapi/linux/netlink.h:37`

```c
struct sockaddr_nl {
	__kernel_sa_family_t	nl_family;	/* AF_NETLINK	*/
	unsigned short	nl_pad;		/* zero		*/
	__u32		nl_pid;		/* port ID	*/
       	__u32		nl_groups;	/* multicast groups mask */
};
```

- **portid**(`nl_pid`):socket 在"协议号 + 网络命名空间"内的唯一标识。**0 保留给 kernel socket**(`__netlink_kernel_create()` 以 `netlink_insert(sk, 0)` 插入);用户 socket 第一次 `bind()/connect()/sendmsg()` 时由 `netlink_autobind()` 分配,默认取当前进程的 tgid(`task_tgid_vnr(current)`),冲突时改用随机负数(`[S32_MIN, -4097]`)。`nlmsg_pid` 字段现在只是"发送者 portid"的回显,**不再用于寻址**,接收方应用应忽略它而以 `recvmsg()` 返回的 `msg_name` 为准。
- **group**:用户态用 **32 位位掩码**(`nl_groups` 的第 n-1 位对应组 n);内核内部(`nlk->dst_group`、`netlink_broadcast()` 的 `group` 参数、`netlink_bind` 回调的参数)用的是 **1 起始的组号**。两者通过 `ffs()`(掩码→组号)与 `netlink_group_mask()`(`net/netlink/af_netlink.c:161`,组号→掩码)互转。

### 2.2 `struct netlink_sock`:每 socket 的 netlink 私有状态

`net/netlink/af_netlink.h:26`。`struct sock` 必须是第一个成员,`nlk_sk()` 用 `container_of()` 换算。

| 字段 | 含义 |
| ---- | ---- |
| `flags` | `NETLINK_F_*` 位图(见 §5.3):`KERNEL_SOCKET`、`RECV_PKTINFO`、`BROADCAST_SEND_ERROR`、`RECV_NO_ENOBUFS`、`LISTEN_ALL_NSID`、`CAP_ACK`、`EXT_ACK`、`STRICT_CHK` |
| `portid` / `bound` | 本端 portid;`bound` 在 `netlink_insert()` 中以 `WRITE_ONCE` 置为 portid,供无锁读取方配对 |
| `dst_portid` / `dst_group` | `connect()` 设置的默认目的地;`sendmsg()` 不带地址时使用 |
| `ngroups` / `groups` | 组位图大小与位图本体(`groups[0]` 对应组 1–32);`netlink_realloc_groups()` 可扩大 |
| `subscriptions` | 已加入的组数;非 0 时 socket 挂在 `nl_table[protocol].mc_list` 上 |
| `state` | `NETLINK_S_CONGESTED` 位:接收队列曾溢出,在队列读空前不再唤醒写者 |
| `max_recvmsg_len` | 用户最近 `recvmsg()` 缓冲区大小(上限 32 KiB),供 `netlink_dump()` 决定一次性分配多大的 skb |
| `wait` | 写者等待接收缓冲区空间的等待队列 |
| `cb_running` / `dump_done_errno` / `cb` / `nl_cb_mutex` | dump 状态机:`cb` 保存回调与上下文,`nl_cb_mutex` 串行化同一 socket 上的 dump 操作(每个协议号一把独立的 lockdep key) |
| `netlink_rcv` | **仅 kernel socket 使用**的接收函数(`cfg->input`);用户 socket 该字段为 `NULL` |
| `netlink_bind` / `netlink_unbind` / `netlink_release` | 从 `nl_table[protocol]` 复制来的协议级回调(如 `genl_bind()`) |
| `module` | 协议所属模块,`netlink_create()` 时 `try_module_get()`,`netlink_release()` 时 `module_put()` |
| `node` / `rcu` | rhashtable 节点与 RCU 回调头 |

注意几个**容易按旧资料写错的字段名**:没有 `nl_pid`(是 `portid`)、没有 `nl_groups`(是 `ngroups` + `groups[]`)、锁叫 `nl_cb_mutex` 而不是 `cb_mutex`、没有 `rx_ring/tx_ring`(mmap ring 已被移除,`netlink_ops.mmap = sock_no_mmap`),也没有 `recv_owner`。

### 2.3 `struct netlink_table` 与 `struct listeners`:每协议号一张表

`net/netlink/af_netlink.h:63`;`nl_table` 是 `MAX_LINKS` 项的全局数组(`net/netlink/af_netlink.c:91`),`netlink_proto_init()` 为每项初始化一个 rhashtable。

| 字段 | 含义 |
| ---- | ---- |
| `hash` | 该协议号所有 socket(kernel + user,跨 netns)的 rhashtable,键为 `{net_cookie, portid}` |
| `mc_list` | 至少加入了一个组的 socket 链表(`sk_add_bind_node()`),广播时遍历 |
| `listeners` | "汇总位图":某组只要有任意一个订阅者,对应位就为 1,`netlink_has_listeners()` 用它做 O(1) 判断 |
| `flags` | `NL_CFG_F_NONROOT_RECV` / `NL_CFG_F_NONROOT_SEND`:非 root 能否加入组 / 指定目的地 |
| `groups` | 该协议支持的组数(最少 32,genetlink 随家族注册动态扩大) |
| `module` / `bind` / `unbind` / `release` | kernel socket 注册时从 `struct netlink_kernel_cfg` 复制 |
| `registered` | kernel socket 引用计数;`netlink_create()` 据此判断协议是否可用;`NETLINK_USERSOCK` 固定为 1 |
| `cb_mutex` | 遗留字段,当前代码没有任何使用者 |

`struct listeners`(`net/netlink/af_netlink.c:78`)是一个 `rcu_head` + 柔性 `masks[]`,由 `netlink_update_listeners()`(`net/netlink/af_netlink.c:530(netlink_update_listeners)`)在持有 `nl_table_lock` 时重算,读侧(`netlink_has_listeners()`、`do_one_broadcast()` 之前的检查)用 RCU。

### 2.4 `struct netlink_skb_parms`:skb 上的 netlink 控制块

`include/linux/netlink.h:25`,通过 `NETLINK_CB(skb)`(`include/linux/netlink.h:35`)访问,存放在 `sk_buff.cb` 中(`netlink_proto_init()` 里有 `BUILD_BUG_ON` 保证不越界)。

| 字段 | 含义 |
| ---- | ---- |
| `creds` | 发送者的 `scm_creds`(uid/gid/pid 等凭证) |
| `portid` | 发送者 portid;handler 用它回复(`nlmsg_put_answer()`、`netlink_ack()`) |
| `dst_group` | 目的组号(单播为 0) |
| `flags` | `NETLINK_SKB_DST`:本次 `sendmsg()` 显式带了目的地址 |
| `sk` | **发送者 socket**;`netlink_unicast_kernel()` 在把 skb 交给 kernel socket 前设置,handler 据此做能力检查(`netlink_net_capable()`)、判断严格模式(`netlink_strict_get_check()`) |
| `nsid` / `nsid_is_set` | 跨 netns 监听时,消息来源 netns 在接收者眼中的 nsid |

### 2.5 消息格式:`struct nlmsghdr` 与 `struct nlattr`

`include/uapi/linux/netlink.h:52`

```c
struct nlmsghdr {
	__u32		nlmsg_len;	/* 含头部的总长度 */
	__u16		nlmsg_type;	/* 消息类型:rtnetlink 的 RTM_*,genetlink 的 family id */
	__u16		nlmsg_flags;	/* NLM_F_* */
	__u32		nlmsg_seq;	/* 序号,应答原样回显,用户态用于匹配请求 */
	__u32		nlmsg_pid;	/* 发送者 portid(已弃用于寻址) */
};
```

长度 16 字节,4 字节对齐(`NLMSG_HDRLEN`)。一个 skb 可以串联多条消息,用 `nlmsg_for_each_msg()`(`include/net/netlink.h:1212(nlmsg_for_each_msg)`)/`nlmsg_next()`(`include/net/netlink.h:681(nlmsg_next)`)遍历,`nlmsg_ok()` 先校验 `nlmsg_len` 不越界。常用宏:`nlmsg_msg_size()`/`nlmsg_total_size()`/`nlmsg_data()`/`nlmsg_len()`/`nlmsg_attrdata()`/`nlmsg_attrlen()`(`include/net/netlink.h:581`–`:655`)。

常用标志(`include/uapi/linux/netlink.h:62`–`:87`):

| 标志 | 语义 |
| ---- | ---- |
| `NLM_F_REQUEST` | 必须置位,否则 `netlink_rcv_skb()` 不调用 handler(仅在同时带 `NLM_F_ACK` 时回一个 ACK) |
| `NLM_F_MULTI` | 多部消息的一部分;dump 的每条消息与结尾的 `NLMSG_DONE` 都带此标志 |
| `NLM_F_ACK` | 请求成功也回 ACK |
| `NLM_F_ECHO` | 把本次操作产生的通知也单播回显给请求者(`nlmsg_report()`) |
| `NLM_F_DUMP` = `NLM_F_ROOT|NLM_F_MATCH` | GET 类消息请求 dump |
| `NLM_F_DUMP_INTR` / `NLM_F_DUMP_FILTERED` | 应答标志:dump 期间对象集发生变化 / dump 应用了过滤条件 |
| `NLM_F_REPLACE` / `NLM_F_EXCL` / `NLM_F_CREATE` / `NLM_F_APPEND` | NEW 类消息的修饰 |
| `NLM_F_BULK` | DEL 类消息批量删除 |
| `NLM_F_CAPPED` / `NLM_F_ACK_TLVS` | ACK 专用:错误消息未附原文 / 带有 extack TLV |

控制消息类型(`< NLMSG_MIN_TYPE` = 0x10):`NLMSG_NOOP`、`NLMSG_ERROR`(payload 为 `struct nlmsgerr { int error; struct nlmsghdr msg; }`)、`NLMSG_DONE`(payload 为 4 字节错误码)、`NLMSG_OVERRUN`。

`struct nlattr`(`include/uapi/linux/netlink.h:229`)只有 4 字节头:`nla_len`(含头部的长度)、`nla_type`。`nla_type` 高 2 位是标志:`NLA_F_NESTED`(payload 是嵌套属性流)与 `NLA_F_NET_BYTEORDER`(payload 为网络序),其余 14 位才是类型;读取时要用 `nla_type()`(`include/net/netlink.h:1276(nla_type)`)屏蔽标志。每个属性按 4 字节对齐,遍历用 `nla_for_each_attr()`(`include/net/netlink.h:2419(nla_for_each_attr)`)/`nla_next()`(`include/net/netlink.h:1319(nla_next)`)。

### 2.6 `struct nla_policy`:属性校验策略

`include/net/netlink.h:346`。策略是一个按属性类型索引的数组,`nla_parse()` 系列在解析时顺带校验:

| 字段 | 含义 |
| ---- | ---- |
| `type` | `NLA_U8`…`NLA_U64`、`NLA_S8`…`NLA_S64`、`NLA_STRING`、`NLA_NUL_STRING`、`NLA_FLAG`、`NLA_MSECS`、`NLA_BINARY`、`NLA_NESTED`/`NLA_NESTED_ARRAY`、`NLA_BITFIELD32`、`NLA_REJECT`、`NLA_BE16/32`、`NLA_SINT`/`NLA_UINT`(`include/net/netlink.h:177`) |
| `validation_type` | `NLA_VALIDATE_NONE`/`RANGE`/`MIN`/`MAX`/`MASK`/`RANGE_PTR`/`FUNCTION`(`include/net/netlink.h:213`) |
| `len` | 类型相关:字符串/二进制的最大长度,或嵌套策略的最大属性号;整型留 0 表示"必须精确等于该类型宽度" |
| union | `min`/`max`(均为 `s16`)、`range`/`range_signed` 指针、`mask`、`nested_policy`、`validate()` 函数、`reject_message`、`bitfield32_valid`;索引 0 的 `strict_start_type` 表示从该类型起启用严格校验 |

构造宏:`NLA_POLICY_RANGE()`(`include/net/netlink.h:431(NLA_POLICY_RANGE)`)、`NLA_POLICY_MIN()`/`MAX()`/`MASK()`/`FULL_RANGE()`/`VALIDATE_FN()`、`NLA_POLICY_EXACT_LEN()`(`include/net/netlink.h:475(NLA_POLICY_EXACT_LEN)`)、`NLA_POLICY_MIN_LEN()`(`include/net/netlink.h:482(NLA_POLICY_MIN_LEN)`)、`NLA_POLICY_NESTED()`(`include/net/netlink.h:396(NLA_POLICY_NESTED)`)。校验严格度由 `enum netlink_validation`(`include/net/netlink.h:518`)的位组合决定:`nla_parse()` 用最严格的 `NL_VALIDATE_STRICT`(拒绝尾随垃圾、未知类型、`NLA_UNSPEC`、长度不精确、`NLA_F_NESTED` 不匹配),`nla_parse_deprecated()` 用 `NL_VALIDATE_LIBERAL`,`*_deprecated_strict` 介于两者之间。rtnetlink 的旧 handler 普遍使用 `nlmsg_parse_deprecated()`,genetlink 新家族使用 `nla_parse()`。

### 2.7 dump 相关:`struct netlink_callback`、`struct netlink_dump_control`、`struct netlink_ext_ack`

`struct netlink_callback`(`include/linux/netlink.h:284`)嵌在 `netlink_sock.cb` 中,贯穿一次 dump 的生命周期:

| 字段 | 含义 |
| ---- | ---- |
| `skb` / `nlh` | 原始请求 skb(持有引用)与请求头,用于生成应答的 portid/seq(`nlmsg_put_answer()`) |
| `dump` / `done` | 核心回调:`netlink_dump()` 反复调用的实际是 `dump()`;结束时调用一次 `done()` |
| `data` | `netlink_dump_control.data` 的拷贝,通常指向 handler 自己的上下文 |
| `ctx[48]` | 内嵌的 48 字节上下文区,handler 可用 `NL_ASSERT_CTX_FITS()` 把自己的状态结构体覆盖在上面;`args[6]` 是兼容别名 |
| `module` | dump 回调所属模块,dump 期间持引用 |
| `extack` | 当前这一轮 `dump()` 调用可用的 extack(`netlink_dump()` 在栈上分配) |
| `family` / `prev_seq` / `seq` / `answer_flags` / `flags` / `strict_check` / `min_dump_alloc` | 族相关状态;`seq` 与 `prev_seq` 配合 `nl_dump_check_consistent()`(`include/net/netlink.h:1233(nl_dump_check_consistent)`)检测 dump 期间对象集变化并置 `NLM_F_DUMP_INTR` |

`struct netlink_dump_control`(`include/linux/netlink.h:323`)是 handler 启动 dump 时的参数包:`start()`(在 `__netlink_dump_start()` 内同步调用一次,可失败)、`dump()`、`done()`、`extack`、`data`、`module`、`min_dump_alloc`(单个对象的最小 skb 尺寸)、`flags`(rtnetlink 的 `RTNL_FLAG_*`)。它**没有** `ctx` 字段——上下文由 `data` 传入或由 handler 在 `cb->ctx` 中自行维护。

`struct netlink_ext_ack`(`include/linux/netlink.h:85`)是扩展错误报告:`_msg`(人类可读消息,`NL_SET_ERR_MSG()` 设置,`include/linux/netlink.h:101`)、`bad_attr`(出错的属性指针)、`policy`(该属性对应的策略,用于 `CTRL_CMD_GETPOLICY` 式的内联策略导出)、`miss_type`/`miss_nest`(缺失的必需属性及其所在嵌套)、`cookie`(成功时返回的子系统自定义数据)。只有发送方 socket 置位了 `NETLINK_EXT_ACK` 时,`netlink_ack()` 才会把这些内容序列化成 `NLMSGERR_ATTR_*`。

### 2.8 genetlink:`struct genl_family`、`struct genl_split_ops`、`struct genl_info`

`include/net/genetlink.h:78`。一个家族就是 `NETLINK_GENERIC` 上的一个"消息类型"(`family->id`):

| 字段 | 含义 |
| ---- | ---- |
| `name` / `id` / `version` | 名字(≤16 字节,`GENL_NAMSIZ`)、分配到的 family id、接口版本 |
| `hdrsize` | 家族私有头长度,紧跟在 4 字节 `struct genlmsghdr`(`include/uapi/linux/genetlink.h:13`:`cmd`/`version`/`reserved`)之后 |
| `maxattr` / `policy` | 家族级属性上限与策略;op 级策略优先 |
| `netnsok` | 是否在非 init_net 中可见 |
| `parallel_ops` | 为真时核心不再用 `genl_mutex` 串行化 op 调用 |
| `pre_doit` / `post_doit` | 所有 doit op 共用的前后处理(如取锁/放锁) |
| `ops` / `small_ops` / `split_ops` | 三种 op 定义形式,见下 |
| `mcgrps` / `n_mcgrps` / `mcgrp_offset` | 组播组名数组、数量,以及分配到的全局组号起点(`NETLINK_GENERIC` 的组号空间是所有家族共享的) |
| `resv_start_op` | 从此 cmd 起校验 `genlmsghdr.reserved == 0` 与 nlmsg_flags,并要求提供策略 |
| `sock_priv_size` / `sock_priv_init` / `sock_priv_destroy` / `sock_privs` | 每.socket 私有数据(xarray 以 `struct sock *` 为键),`genl_sk_priv_get()` 懒分配 |

op 的三种形式:`struct genl_ops`(全功能,`include/net/genetlink.h:213`)、`struct genl_small_ops`(精简,`:194`)、`struct genl_split_ops`(`:253`,do/dump 拆成相邻两项,各自带策略与 `GENL_CMD_CAP_DO`/`GENL_CMD_CAP_DUMP`,必须按 `cmd` 排序)。核心统一用 `genl_get_cmd()`(`net/netlink/genetlink.c:299(genl_get_cmd)`)把它们折叠成内部迭代器 `struct genl_op_iter`。op 的 `flags` 可带 `GENL_ADMIN_PERM`(init user ns 的 `CAP_NET_ADMIN`)、`GENL_UNS_ADMIN_PERM`(socket 所在 netns 的 `CAP_NET_ADMIN`);`validate` 可带 `GENL_DONT_VALIDATE_STRICT`/`_DUMP`/`_DUMP_STRICT`(`include/net/genetlink.h:183`)。

`struct genl_info`(`include/net/genetlink.h:131`)是传给 `doit()` 的请求上下文:`snd_portid`/`snd_seq`(用于回复)、`family`、`nlhdr`、`genlhdr`、`attrs[]`(已按策略解析的属性数组)、`_net`、`ctx[48]`、`extack`。dump 路径用 `cb->data` 指向的 `struct genl_dumpit_info`,通过 `genl_info_dump(cb)` 取得同样的 `genl_info`。

### 2.9 rtnetlink:`struct rtnl_link`、`struct rtnl_msg_handler`、`struct rtnl_link_ops`

- `struct rtnl_link`(`net/core/rtnetlink.c:68`):`doit`、`dumpit`、`owner`、`flags`(`RTNL_FLAG_DOIT_UNLOCKED`、`RTNL_FLAG_BULK_DEL_SUPPORTED`、`RTNL_FLAG_DUMP_UNLOCKED`、`RTNL_FLAG_DUMP_SPLIT_NLM_DONE`,`include/net/rtnetlink.h:13`)。二维表 `rtnl_msg_handlers[protocol][msgtype - RTM_BASE]`(`net/core/rtnetlink.c:391`)在 RTNL 下用 RCU 指针发布,`rtnl_get_link()`(`net/core/rtnetlink.c:398(rtnl_get_link)`)先按请求的 `rtgen_family` 查,再回退到 `PF_UNSPEC`。
- `struct rtnl_msg_handler`(`include/net/rtnetlink.h:45`):静态注册项,`rtnl_register_many()`(`net/core/rtnetlink.c:555(rtnl_register_many)`)一次登记一批,内部走 `rtnl_register_internal()`(`net/core/rtnetlink.c:412(rtnl_register_internal)`),同一 `(protocol, msgtype)` 可多次登记以分别补 `doit` 与 `dumpit`。
- `struct rtnl_link_ops`(`include/net/rtnetlink.h:140`):一种"可由 netlink 创建的设备类型"(vlan、bridge、veth、bond …),关键字段 `kind`(对应 `IFLA_INFO_KIND`)、`netns_refund`、`maxtype`/`policy`/`validate`、`alloc`/`setup`/`newlink`/`changelink`/`dellink`、`get_size`/`fill_info`、`get_num_tx_queues`/`get_num_rx_queues`、`slave_*`/`get_slave_size`/`fill_slave_info`、`get_link_net`、`get_linkxstats_size`/`fill_linkxstats`。全局链表由 `link_ops_mutex` + RCU/SRCU 保护(`rtnl_link_ops_get()`,`net/core/rtnetlink.c:591`)。
- `struct ifinfomsg`(`include/uapi/linux/rtnetlink.h:596`):`RTM_{NEW,DEL,GET,SET}LINK` 的家族头:`ifi_family`、`ifi_type`、`ifi_index`、`ifi_flags`、`ifi_change`。通用 dump 请求只有 1 字节 `struct rtgenmsg { rtgen_family }`(`include/uapi/linux/rtnetlink.h:583`)。

## 3. 核心流程

### 3.1 socket 生命周期:`netlink_create` → `bind/connect` → `sendmsg/recvmsg` → `netlink_release`

```mermaid
sequenceDiagram
    participant U as 用户进程
    participant S as af_netlink.c
    participant T as nl_table (每个协议号一项)
    participant K as kernel socket (rtnl / genl_sock)
    U->>S: socket(AF_NETLINK, SOCK_RAW, protocol)
    S->>T: 检查 registered, try_module_get(module)
    S->>S: __netlink_create(): sk_alloc, 初始化 nl_cb_mutex/wait, sk_destruct
    U->>S: bind(sockaddr_nl: nl_pid, nl_groups)
    S->>T: netlink_allowed(NONROOT_RECV) → netlink_realloc_groups
    S->>T: nlk->netlink_bind(net, group) 逐组调用(如 genl_bind)
    S->>T: netlink_insert(portid) 或 netlink_autobind()
    S->>T: netlink_update_subscriptions + netlink_update_listeners
    U->>S: sendmsg(请求)
    S->>K: netlink_unicast → netlink_unicast_kernel → nlk->netlink_rcv
    K-->>U: netlink_ack / dump 数据 → sk_receive_queue → recvmsg
    U->>S: close()
    S->>T: netlink_remove, netlink_release 回调, 终止 dump, module_put
```

`netlink_create()`(`net/netlink/af_netlink.c:645(netlink_create)`)只接受 `SOCK_RAW`/`SOCK_DGRAM`,协议号用 `array_index_nospec()` 夹紧后在 `nl_table_lock` 读锁下检查 `nl_table[protocol].registered`;未注册时先 `request_module("net-pf-%d-proto-%d")`。注册成功则 `try_module_get()`,并把表项中的 `bind/unbind/release` 指针复制到 `nlk` —— 之后协议级回调通过 socket 而非表项调用,避免表项变化带来的竞争。`__netlink_create()`(`net/netlink/af_netlink.c:619(__netlink_create)`)完成 `sk_alloc()`、`sock_init_data()`、`mutex_init(&nlk->nl_cb_mutex)`(带每协议号的 lockdep key)、`init_waitqueue_head(&nlk->wait)`、`sk->sk_destruct = netlink_sock_destruct`。**用户 socket 的 `nlk->netlink_rcv` 保持为 NULL**,只有 kernel socket 才设置它。

`netlink_bind()`(`net/netlink/af_netlink.c:989(netlink_bind)`)的要点:

1. 带组掩码时必须通过 `netlink_allowed(sock, NL_CFG_F_NONROOT_RECV)`(`net/netlink/af_netlink.c:905`):协议允许或具备 netns 的 `CAP_NET_ADMIN`;然后 `netlink_realloc_groups()` 把位图扩到表项的 `groups` 大小。
2. 已绑定过则要求 `nl_pid` 与现有 `portid` 一致,否则 `-EINVAL`。
3. 对每个请求的组调用 `nlk->netlink_bind(net, group + 1)`,返回 `-ENOENT` 表示"没有子系统拥有该组"(`include/linux/netlink.h:47` 的注释):`bind()` 跳过该组继续处理其余组,`setsockopt(NETLINK_ADD_MEMBERSHIP)` 则把错误返回给用户;其他错误调用 `netlink_undo_bind()` 回滚已绑定的组。
4. 未绑定时 `netlink_insert(sk, nl_pid)`(显式 portid)或 `netlink_autobind()`;最后在 `netlink_table_grab()` 下更新 `subscriptions` 与 `listeners` 位图。

`bind()` 只能设置前 32 个组(`nl_groups` 是 `u32`),更多组用 `setsockopt(NETLINK_ADD_MEMBERSHIP)`(`netlink_setsockopt()`,`net/netlink/af_netlink.c:1678`,内部走 `netlink_update_socket_mc()`)。`netlink_connect()`(`net/netlink/af_netlink.c:1084(netlink_connect)`)只是记录 `dst_portid`/`dst_group`(`ffs()` 转组号)并把 `sk_state` 置为 `NETLINK_CONNECTED`;带了非零目的地时要求 `NL_CFG_F_NONROOT_SEND`。`netlink_getsockbyportid()`(`net/netlink/af_netlink.c:1163(netlink_getsockbyportid)`)对已连接的目标 socket 会检查"对方只接受来自我的消息",否则 `-ECONNREFUSED`。

`netlink_release()`(`net/netlink/af_netlink.c:718(netlink_release)`):`netlink_remove()`(从 rhashtable 删除并放掉插入时的引用;若有订阅则从 `mc_list` 摘除并重算 `listeners`)→ `sock_orphan()` → 协议级 `nlk->netlink_release()`(genetlink 用它释放 per-socket 私有数据)→ 对每个已加入的组调用 `netlink_unbind()` → 若有未完成的 dump 则调用 `cb.done()`、`module_put(cb.module)`、释放 `cb.skb` → `module_put(nlk->module)` → `sock_prot_inuse_add(-1)` → `call_rcu(deferred_put_nlk_sk)` 延迟释放 `groups` 位图与 `sock`。如果是 kernel socket,还会递减 `registered`,减到 0 时清空表项的 `listeners/module/bind/unbind/flags`。

### 3.2 查找:rhashtable 与 `netlink_lookup`

`nl_table[protocol].hash` 的键是 `struct netlink_compare_arg { u64 net_cookie; u32 portid; }`(`net/netlink/af_netlink.c:469`),即**跨 netns 共用一张表,靠 `net_cookie` 区分命名空间**。`netlink_rhashtable_params`(`net/netlink/af_netlink.c:2930`)指定 `obj_hashfn = netlink_hash()`(`jhash2` 对键做哈希)与 `obj_cmpfn = netlink_compare()`(比较 `portid` 与 `sock_net()->net_cookie`),并开启 `automatic_shrinking`。`netlink_lookup()`(`net/netlink/af_netlink.c:513(netlink_lookup)`)在 RCU 读锁下 `rhashtable_lookup_fast()` 后 `sock_hold()`;`netlink_insert()`(`net/netlink/af_netlink.c:553(netlink_insert)`)用 `rhashtable_lookup_insert_key()` 保证唯一性,`-EEXIST` 映射为 `-EADDRINUSE`。表级写操作(kernel socket 注册/注销、`listeners` 重算、组数变化)通过 `netlink_table_grab()`/`netlink_table_ungrab()`(`net/netlink/af_netlink.c:414(netlink_table_ungrab)`)取 `nl_table_lock` 写锁并等待 `nl_table_users` 归零;读侧 `netlink_lock_table()` 只递增计数,使广播遍历 `mc_list` 期间表不会被改写。

### 3.3 发送路径:`netlink_sendmsg` → 单播或广播

`netlink_sendmsg()`(`net/netlink/af_netlink.c:1848(netlink_sendmsg)`):

1. 目的地来自 `msg->msg_name`(`struct sockaddr_nl`)或 `connect()` 保存的 `dst_portid/dst_group`;显式指定非零目的地时要求 `NL_CFG_F_NONROOT_SEND`,并置 `NETLINK_SKB_DST`。
2. 未绑定则 `netlink_autobind()`;长度不得超过 `sk_sndbuf - 32`。
3. `netlink_alloc_large_skb(len, broadcast)`(`net/netlink/af_netlink.c:1204`):大于一页且非广播时用 `kvmalloc()` 分配线性缓冲(配 `netlink_skb_destructor` 负责 `vfree`),广播仍用普通 `alloc_skb()` 以便 `skb_clone()` 共享。
4. 填 `NETLINK_CB(skb)`:`portid`、`dst_group`、`creds`(`scm_send()` 得到)、`flags`;拷贝用户数据;`security_netlink_send()`(LSM 钩子)。
5. 若 `dst_group` 非零:`refcount_inc(&skb->users)` 后 `netlink_broadcast()`,再对 `dst_portid` 单播(允许"既组播又单播给某个 socket")。

**单播 `netlink_unicast()`**(`net/netlink/af_netlink.c:1354`):`netlink_trim()` 去掉多余 tailroom → `netlink_getsockbyportid()` 查目标(找不到 `-ECONNREFUSED`)→ 若目标是 kernel socket,`netlink_unicast_kernel()`(`net/netlink/af_netlink.c:1332(netlink_unicast_kernel)`)**在发送者进程上下文中直接调用 `nlk->netlink_rcv(skb)`**(同步执行 handler,不经过接收队列;`sk_data_ready` 被设为会 `BUG()` 的 `netlink_data_ready`,因为内核 socket 的接收队列永远为空)→ 否则 `sk_filter()` 后 `netlink_attachskb()` 预留接收缓冲,`netlink_sendskb()` 挂到 `sk_receive_queue` 并调 `sk_data_ready()`。

**广播 `netlink_broadcast()`**(`net/netlink/af_netlink.c:1590`)→ `netlink_broadcast_filtered()`(`net/netlink/af_netlink.c:1538(netlink_broadcast_filtered)`):在 `netlink_lock_table()` 保护下遍历 `mc_list`,对每个 socket 调 `do_one_broadcast()`(`net/netlink/af_netlink.c:1451(do_one_broadcast)`)。注意参数 `group` 是**组号**(`do_one_broadcast()` 里用 `test_bit(p->group - 1, nlk->groups)` 判断),`portid` 是要排除的发送者 portid。返回值:`0` 成功、`-ESRCH` 没有任何订阅者、`-ENOBUFS` 有订阅者设置了 `NETLINK_F_BROADCAST_SEND_ERROR` 且投递失败。跨 netns 投递只对设置了 `NETLINK_F_LISTEN_ALL_NSID` 且在来源 netns 具备 `CAP_NET_BROADCAST` 的 socket 进行,并在 `NETLINK_CB(skb2).nsid` 填入来源 netns 的 id。

**接收缓冲与拥塞**:`netlink_attachskb()`(`net/netlink/af_netlink.c:1236(netlink_attachskb)`)先把 `skb->truesize` 加到目标 `sk_rmem_alloc`;若未超 `sk_rcvbuf` 且目标未处于 `NETLINK_S_CONGESTED`,则 `netlink_skb_set_owner_r()` 完成;非阻塞发送时超限则返回 `-EAGAIN`,且**仅当发送者是 kernel socket**(或没有发送者)时调用 `netlink_overrun(sk)`(`net/netlink/af_netlink.c:351`:给**接收方**置 `sk_err = ENOBUFS` 并 `sk_error_report()`,除非它设了 `NETLINK_F_RECV_NO_ENOBUFS`;无论是否设置都计 `sk_drops`)——用户态发送者自己已拿到 `-EAGAIN`,不必再给接收方报错;阻塞发送则在目标 `nlk->wait` 上等待 `netlink_rcv_wake()`(`net/netlink/af_netlink.c:363`:接收队列读空时清除 `CONGESTED` 并唤醒)。广播路径的 `netlink_broadcast_deliver()`(`net/netlink/af_netlink.c:1417(netlink_broadcast_deliver)`)从不阻塞,超限即丢,并以"占用超过 `rcvbuf` 一半"作为拥塞信号让广播者在可睡眠时 `yield()`。

**tap 抓包**:`netlink_add_tap()`/`netlink_remove_tap()`(`net/netlink/af_netlink.c:193`、`:238`)注册 `ARPHRD_NETLINK` 类型的虚拟设备;`__netlink_sendskb()` 与 `netlink_unicast_kernel()` 都调用 `netlink_deliver_tap()`,把 skb 克隆一份(或转换成线性 skb)后 `dev_queue_xmit()` 到 tap 设备,`pkt_type` 区分 `PACKET_KERNEL`/`PACKET_USER`,`protocol` 字段放 netlink 协议号。`netlink_filter_tap()`(`net/netlink/af_netlink.c:264(netlink_filter_tap)`)只放行 ROUTE/USERSOCK/SOCK_DIAG/NFLOG/XFRM/FIB_LOOKUP/NETFILTER/GENERIC,内核到内核的单播不走 tap。

### 3.4 接收与分发:`netlink_recvmsg`、`netlink_rcv_skb`、`netlink_ack`

用户态 `recvmsg()` → `netlink_recvmsg()`(`net/netlink/af_netlink.c:1937(netlink_recvmsg)`):`skb_recv_datagram()` 取出一条 skb;记录 `max_recvmsg_len = clamp(len, .., 32KiB)` 供后续 dump 分配用;`msg_name` 填入 `{AF_NETLINK, nl_pid = NETLINK_CB(skb).portid, nl_groups = netlink_group_mask(dst_group)}`;按 `NETLINK_F_RECV_PKTINFO`/`NETLINK_F_LISTEN_ALL_NSID` 附加 cmsg;若 dump 仍在进行且 `sk_rmem_alloc <= sk_rcvbuf / 2`,立刻调用 `netlink_dump(sk, false)` 续传下一批。`.poll` 直接复用 `datagram_poll`(`net/core/datagram.c:1003`),`.ioctl` 返回 `-ENOIOCTLCMD`。

内核侧每个 kernel socket 的 `input` 函数(`rtnetlink_rcv`、`genl_rcv`、`sock_diag_rcv` …)几乎都只是把 skb 交给 `netlink_rcv_skb()`(`net/netlink/af_netlink.c:2568(netlink_rcv_skb)`):

```mermaid
flowchart LR
    A["skb 中可能有多条消息"] --> B{"nlmsg_len 合法?"}
    B -->|"否"| X["静默丢弃剩余数据, return 0"]
    B -->|"是"| C{"NLM_F_REQUEST?"}
    C -->|"否"| ACK["netlink_ack() 回应后继续"]
    C -->|"是"| D{"nlmsg_type >= NLMSG_MIN_TYPE?"}
    D -->|"否(控制类型)"| ACK
    D -->|"是"| E["cb(skb, nlh, &extack)<br/>rtnetlink_rcv_msg / genl_rcv_msg"]
    E -->|"-EINTR(dump 已启动)"| SKIP["不 ACK, 处理下一条"]
    E -->|"其他返回值"| F{"err != 0 或 NLM_F_ACK?"}
    F -->|"是"| G["netlink_ack(skb, nlh, err, &extack)"]
    G --> SKIP
    F -->|"否"| SKIP
```

`netlink_ack()`(`net/netlink/af_netlink.c:2507(netlink_ack)`)构造 `NLMSG_ERROR` 应答:`struct nlmsgerr.error` 为错误码(成功为 0),后跟原始请求头;出错且发送方未设 `NETLINK_F_CAP_ACK` 时还附上原始 payload,便于用户态定位;若发送方设了 `NETLINK_F_EXT_ACK`,再按 `netlink_ack_tlv_len()`(`net/netlink/af_netlink.c:2197(netlink_ack_tlv_len)`)/`netlink_ack_tlv_fill()`(`net/netlink/af_netlink.c:2234(netlink_ack_tlv_fill)`)追加 `NLMSGERR_ATTR_MSG`、`NLMSGERR_ATTR_COOKIE`(始终可带),以及仅出错时的 `NLMSGERR_ATTR_OFFS`、`NLMSGERR_ATTR_POLICY`、`NLMSGERR_ATTR_MISS_TYPE`、`NLMSGERR_ATTR_MISS_NEST`(`include/uapi/linux/netlink.h:150`)。应答通过 `nlmsg_unicast(in_skb->sk, skb, NETLINK_CB(in_skb).portid)` 送回。

### 3.5 dump 机制:分批、有状态、可续传

一次 dump 把"一个请求"变成"多条 `NLM_F_MULTI` 应答 + 一条 `NLMSG_DONE`",核心在 `netlink_sock.cb` 中维护状态,每条应答的大小受用户 `recvmsg()` 缓冲区限制。

```text
handler(GET + NLM_F_DUMP)
  └─ netlink_dump_start(ctl)                      include/linux/netlink.h:337
       └─ __netlink_dump_start()                  net/netlink/af_netlink.c:2430
            ├─ netlink_lookup(请求者 portid)      找到接收方 socket(可能在别的线程 recvmsg)
            ├─ mutex_lock(nlk->nl_cb_mutex); 已有 dump → -EBUSY
            ├─ try_module_get(ctl->module); 填 cb(dump/done/nlh/data/module/min_dump_alloc/flags); cb->strict_check = 发送方是否 STRICT_CHK
            ├─ ctl->start(cb)                     失败则回滚
            └─ cb_running = true; dump_done_errno = INT_MAX; netlink_dump(sk, lock_taken=true)  第一批
                 ├─ alloc skb: max(min_dump_alloc, NLMSG_GOODSIZE),可尝试到 max_recvmsg_len(≤32K, NORETRY)
                 ├─ sk_rmem_alloc 超过 sk_rcvbuf → -ENOBUFS(用户需先读走队列)
                 ├─ skb_reserve 把可用 tailroom 收紧到 alloc_size,避免 2 的幂过度分配
                 ├─ dump_done_errno > 0 时调 cb->dump(skb, cb)
                 │     返回 skb->len(>0)=skb 已满还有数据; 0=结束; <0=出错
                 ├─ >0 或放不下 DONE → 直接发送本批, return 0(等下一次 recvmsg 再续)
                 └─ 否则追加 NLMSG_DONE(payload = dump_done_errno) → 发送 → cb->done() → cb_running=false
用户态每次 recvmsg() 读完后:cb_running && rmem <= rcvbuf/2 → netlink_dump(sk, false) 续传
```

设计取舍:

- **为什么每次 `recvmsg()` 都续传而不是内核一口气发完**?dump 可能有数万条对象(路由表、全部 socket),一次性生成会占用巨大内存且无法控制;把节奏交给用户态的 `recvmsg()` 调用,天然实现背压。
- **`-EMSGSIZE` 的特殊处理**:handler 把 skb 填满后应返回 `skb->len`;若返回 `-EMSGSIZE` 且 skb 已有数据,`netlink_dump()` 把它改写成 `skb->len`,视为"还有更多"。
- **`NLMSG_DONE` 与 `cb->done()` 在同一轮**:只有当 `dump()` 返回 0/负数且 skb 还能放下 DONE 头时才结束;否则下一轮再补 DONE。`RTNL_FLAG_DUMP_SPLIT_NLM_DONE` 则是 rtnetlink 为兼容老应用保留的"DONE 单独一次 recvmsg"行为。
- **一致性**:handler 每产出一条消息调用 `nl_dump_check_consistent()`,若期间 `cb->seq` 变化(rtnetlink 用 `net->dev_base_seq`),应答带 `NLM_F_DUMP_INTR`,用户态应重新 dump。
- **`__netlink_dump_start()` 返回 `-EINTR`** 是约定:告诉 `netlink_rcv_skb()` "dump 已启动,不要再发 ACK"。

### 3.6 能力检查

| 函数 | 检查 |
| ---- | ---- |
| `__netlink_ns_capable()`(`net/netlink/af_netlink.c:848(__netlink_ns_capable)`) | `NETLINK_SKB_DST` 未置位时要求**打开该 socket 的 file** 在 `user_ns` 内具备 `cap`(`file_ns_capable(nsp->sk->sk_socket->file)`),**并且**当前发送进程在 `user_ns` 内具备 `cap`(`ns_capable()`)。前者防止把 netlink fd 传给低权限进程后继续配置网络 |
| `netlink_ns_capable()`(`:867`) | 上面的 skb 封装 |
| `netlink_capable()`(`:883`) | 对 `init_user_ns` 检查(全局 root) |
| `netlink_net_capable()`(`:899`) | 对 `sock_net(skb->sk)->user_ns` 检查(rtnetlink 非 GET 操作的门槛) |

genetlink 的 `GENL_ADMIN_PERM`/`GENL_UNS_ADMIN_PERM` 分别映射到 `netlink_capable()`/`netlink_ns_capable()`;rtnetlink 在 `rtnetlink_rcv_msg()` 统一要求 `RTNL_KIND_GET` 之外的操作具备 `netlink_net_capable(skb, CAP_NET_ADMIN)`。

### 3.7 genetlink:家族注册与消息分发

```mermaid
flowchart TD
    subgraph REG["家族注册"]
    R["genl_register_family(family)"] --> V["genl_validate_ops(): cmd 唯一、split_ops 有序、DO/DUMP 二选一"]
    V --> L["genl_lock_all(): cb_lock 写 + genl_mutex"]
    L --> ID["idr_alloc_cyclic(genl_fam_idr, GENL_START_ALLOC..GENL_MAX_ID)"]
    ID --> MG["genl_validate_assign_mc_groups(): 分配连续组号 → mcgrp_offset<br/>并扩大 net->genl_sock 的组数"]
    MG --> EV["genl_ctrl_event(NEWFAMILY / NEWMCAST_GRP) → nlctrl notify 组"]
    end
    subgraph DISP["消息分发"]
    A["genl_rcv()"] --> B["down_read(cb_lock); netlink_rcv_skb(skb, genl_rcv_msg)"]
    B --> C["genl_rcv_msg(): family = idr_find(nlmsg_type)"]
    C --> D["genl_op_lock(family)  非 parallel_ops 时取 genl_mutex"]
    D --> E["genl_family_rcv_msg(): netnsok / 头长 / genl_header_check / genl_get_cmd / 权限"]
    E -->|"doit"| F["genl_family_rcv_msg_doit(): 解析属性 → pre_doit → doit → post_doit"]
    E -->|"dump"| G["genl_family_rcv_msg_dumpit(): netlink_dump_control(start=genl_start, dump=genl_dumpit, done=genl_done)"]
    end
```

`genl_register_family()`(`net/netlink/genetlink.c:777(genl_register_family)`)在 `genl_lock_all()` 下保证名字唯一、分配 family id(`idr_alloc_cyclic`,范围 `GENL_START_ALLOC`–`GENL_MAX_ID`,三个历史遗留家族 `nlctrl`/`VFS_DQUOT`/`pmcraid` 使用保留 id `GENL_ID_CTRL`/`GENL_ID_VFS_DQUOT`/`GENL_ID_PMCRAID`,`include/uapi/linux/genetlink.h:30`),然后 `genl_validate_assign_mc_groups()`(`net/netlink/genetlink.c:457(genl_validate_assign_mc_groups)`)在全局位图 `mc_groups` 中分配**连续**的组号段(所以 `genlmsg_multicast_netns()` 里 `group = family->mcgrp_offset + group`),并通过 `__netlink_change_ngroups()` 扩大各 netns `genl_sock` 的组数。注册完成后向 `nlctrl` 的 `notify` 组广播 `CTRL_CMD_NEWFAMILY`。注销 `genl_unregister_family()`(`net/netlink/genetlink.c:852(genl_unregister_family)`)要先 `up_write(&cb_lock)` 并等待 `genl_sk_destructing_cnt` 归零——因为 `genl_release()` 释放 per-socket 私有数据时需要读 `genl_fam_idr`,不能与家族删除并发。

两把锁的分工:`cb_lock`(rwsem)保护"正在处理消息/dump 的家族不会被注销"(`genl_rcv()` 读锁、注销写锁);`genl_mutex` 串行化非 `parallel_ops` 家族的 op 调用。dump 路径在调用 `__netlink_dump_start()` 前后要 `genl_op_unlock()/lock()`,因为后续每轮 `genl_dumpit()` 会自行取锁。

`genl_family_rcv_msg()`(`net/netlink/genetlink.c:1157(genl_family_rcv_msg)`)先检查 `netnsok`、`nlmsg_len >= GENL_HDRLEN + hdrsize`、`genl_header_check()`(`net/netlink/genetlink.c:1127`:仅对 `cmd >= resv_start_op` 的新命令强制 `reserved == 0` 且 `nlmsg_flags` 只含 `REQUEST/ACK/ECHO/DUMP`),再按 `NLM_F_DUMP` 选 `GENL_CMD_CAP_DUMP`/`GENL_CMD_CAP_DO` 调 `genl_get_cmd()`。属性解析 `genl_family_rcv_msg_attrs_parse()`(`net/netlink/genetlink.c:921(genl_family_rcv_msg_attrs_parse)`)按 op 的 `validate` 选择严格/宽松,`maxattr == 0` 且策略为 `genl_policy_reject_all`(全 `NLA_REJECT`)时只校验不产出 `tb[]`——这是新命令"未声明策略则拒绝所有属性"的实现。

`nlctrl` 家族(`genl_ctrl`,`net/netlink/genetlink.c:1813`):`CTRL_CMD_GETFAMILY` 的 `doit` 为 `ctrl_getfamily()`(`net/netlink/genetlink.c:1430`,按 `CTRL_ATTR_FAMILY_ID`/`CTRL_ATTR_FAMILY_NAME` 查找,找不到时 `request_module("net-pf-16-proto-16-family-<name>")`),`dumpit` 为 `ctrl_dumpfamily()`(`net/netlink/genetlink.c:1354(ctrl_dumpfamily)`);`CTRL_CMD_GETPOLICY` 是 dump-only,`ctrl_dumppolicy_start()`(`net/netlink/genetlink.c:1532(ctrl_dumppolicy_start)`)用 `netlink_policy_dump_add_policy()`(`net/netlink/policy.c:126(netlink_policy_dump_add_policy)`)登记要导出的策略,`ctrl_dumppolicy()`(`net/netlink/genetlink.c:1713(ctrl_dumppolicy)`)逐属性调用 `netlink_policy_dump_write()`(`net/netlink/policy.c:434(netlink_policy_dump_write)`)把 `struct nla_policy` 序列化成 `NL_POLICY_TYPE_ATTR_*`(`type`、`min/max`、`mask`、嵌套策略索引等),让用户态(如 ynl 代码生成器)在运行时发现属性类型与取值范围。`ctrl_fill_info()`(`net/netlink/genetlink.c:1230(ctrl_fill_info)`)则输出家族的 name/id/version/hdrsize/maxattr、每个 op 的 `CTRL_ATTR_OP_ID`/`CTRL_ATTR_OP_FLAGS`(`GENL_CMD_CAP_HASPOL` 表示该 op 有策略可查)、组播组名与 id。

**家族注册示例:`netdev` 家族**(`net/core/netdev-genl-gen.c` 由 `Documentation/netlink/specs/netdev.yaml` 经 ynl 生成)。`netdev_nl_ops[]`(`net/core/netdev-genl-gen.c:145`)是 `genl_split_ops` 数组,每个命令一对条目,如 `NETDEV_CMD_DEV_GET` 的 doit 为 `netdev_nl_dev_get_doit()`(`net/core/netdev-genl.c:112`,策略 `netdev_dev_get_nl_policy`,`GENL_CMD_CAP_DO`),dumpit 为 `netdev_nl_dev_get_dumpit()`(`net/core/netdev-genl.c:147`,`GENL_CMD_CAP_DUMP`)。`netdev_nl_family`(`net/core/netdev-genl-gen.c:270`)设置 `netnsok`、`parallel_ops`、`split_ops`、`mcgrps`(`NETDEV_NLGRP_MGMT` 等)以及 `sock_priv_size/sock_priv_init/sock_priv_destroy`(为每个 netlink socket 维护一份 devmem binding 列表)。`netdev_genl_init()`(`net/core/netdev-genl.c:1513(netdev_genl_init)`)在 `subsys_initcall` 中先注册 netdevice notifier 再 `genl_register_family()`;设备注册/注销/变化时 `netdev_genl_dev_notify()`(`net/core/netdev-genl.c:88(netdev_genl_dev_notify)`)用 `genl_has_listeners()`(`include/net/genetlink.h:638(genl_has_listeners)`)跳过无订阅者的构造,用 `genl_info_init_ntf()` 伪造一个 `genl_info` 后 `genlmsg_multicast_netns()` 发通知。

### 3.8 rtnetlink:RTNL、handler 表与消息分发

**RTNL(RTNL lock)** 是网络配置的全局互斥锁 `rtnl_mutex`(`net/core/rtnetlink.c:76`)。`rtnl_lock()`(`:78`)是普通 `mutex_lock()`,但 `rtnl_unlock()`(`:154`)**不是**简单解锁:它调用 `netdev_run_todo()`,先处理 `net_todo_list` 上等待完成注册/注销的设备,再 `__rtnl_unlock()` 放锁——这是 `register_netdevice()`/"两阶段注销"能在一个 RTNL 区间内完成的原因(见 [02-net-device.md](./02-net-device.md))。其他变体:`rtnl_trylock()`(`:161`)、`rtnl_is_locked()`(`:167`,`ASSERT_RTNL()` 基于它)、`rtnl_lock_killable()`(`:89`)。`CONFIG_DEBUG_NET_SMALL_RTNL` 时还有 `rtnl_net_lock()`(`:205`):全局 RTNL + 每 netns 的 `net->rtnl_mutex`,是 RTNL 向 per-netns 演进的过渡方案,`rtnl_nets_lock()` 按固定顺序锁住多个 netns。

```mermaid
flowchart TD
    M["NETLINK_ROUTE 请求到达 rtnl"] --> R["rtnetlink_rcv() → netlink_rcv_skb(rtnetlink_rcv_msg)"]
    R --> P["type -= RTM_BASE; family = rtgenmsg.rtgen_family; kind = type & 3"]
    P --> CAP{"kind != GET?"}
    CAP -->|"是"| ADM["netlink_net_capable(CAP_NET_ADMIN) 否则 -EPERM"]
    CAP -->|"否"| D{"GET 且 NLM_F_DUMP?"}
    D -->|"是"| L1["rtnl_get_link(family, type) 回退 PF_UNSPEC"]
    L1 --> DS["netlink_dump_control(dumpit, min_dump_alloc = rtnl_calcit(RTM_GETLINK), module, flags)<br/>rtnetlink_dump_start() 包装成 rtnl_dumpit()"]
    D -->|"否"| D2["rtnl_get_link(family, type) 回退 PF_UNSPEC → link->doit"]
    ADM --> D2
    D2 --> U{"RTNL_FLAG_DOIT_UNLOCKED?"}
    U -->|"是"| H1["doit(skb, nlh, extack)  handler 自行决定锁(如 rtnl_net_lock)"]
    U -->|"否"| H2["rtnl_lock(); 重新查表; doit(); rtnl_unlock()"]
```

`rtnetlink_rcv_msg()`(`net/core/rtnetlink.c:7042(rtnetlink_rcv_msg)`)的几个细节:消息类型以 `RTM_BASE`(16)为基准,低两位编码操作种类(`RTNL_KIND_NEW/DEL/GET/SET`,`include/net/rtnetlink.h:22`);`NLM_F_BULK` 删除要求 handler 声明 `RTNL_FLAG_BULK_DEL_SUPPORTED`;handler 查找先按请求中的地址族(`AF_INET`、`AF_BRIDGE`…)再回退 `PF_UNSPEC`,所以 `RTM_GETLINK` 既能落到通用 `rtnl_dump_ifinfo()`,也能落到 `PF_BRIDGE` 的 `rtnl_bridge_getlink()`。`try_module_get(owner)` 保证 handler 所在模块在调用期间不卸载;非 UNLOCKED 的 `doit` 在取 RTNL 后**重新查表**,避免表项在等锁期间被注销。

dump 的锁由 `rtnl_dumpit()`(`net/core/rtnetlink.c:6996(rtnl_dumpit)`)负责:每轮调用 `dumpit()` 前后取放 RTNL,除非 handler 声明 `RTNL_FLAG_DUMP_UNLOCKED`;`rtnetlink_dump_start()`(`:7028`)把这个包装函数塞进 `netlink_dump_control.dump`,原 `dumpit` 放到 `data`。

注册入口 `rtnetlink_init()`(`net/core/rtnetlink.c:7281(rtnetlink_init)`):`register_pernet_subsys()` 为每个 netns 创建 `NETLINK_ROUTE` kernel socket(`rtnetlink_net_init()`,`:7215`,`groups = RTNLGRP_MAX`,`NL_CFG_F_NONROOT_RECV`,`bind = rtnetlink_bind` 限制 `RTNLGRP_*_MROUTE_R`),注册 netdevice notifier,再用 `rtnl_register_many()` 登记内置 handler 表 `rtnetlink_rtnl_msg_handlers[]`(`:7243`)。各协议族再登记自己的项,如 `devinet_rtnl_msg_handlers[]`(`net/ipv4/devinet.c:2951`,在 `devinet_init()` 中注册)、IPv6、FIB、邻居、qdisc 等。`rtnl_dump_all()`(`net/core/rtnetlink.c:4531(rtnl_dump_all)`)是 `RTM_GETADDR`/`RTM_GETROUTE` 的兜底 dumpit:遍历所有协议族表,依次调用同类型的 `dumpit`,用 `cb->family` 记录进度。

### 3.9 链路配置路径:`RTM_{NEW,SET,DEL,GET}LINK`

| 请求 | handler | 要点 |
| ---- | ------- | ---- |
| `RTM_NEWLINK` | `rtnl_newlink()`(`net/core/rtnetlink.c:4111(rtnl_newlink)`) | 存在则 change,不存在且 `NLM_F_CREATE` 则 create |
| `RTM_SETLINK` | `rtnl_setlink()`(`:3565`) | 找到设备后 `do_setlink()`(`:3153`) |
| `RTM_DELLINK` | `rtnl_dellink()`(`:3667`) | `rtnl_delete_link()` → `ops->dellink()` |
| `RTM_GETLINK`(doit) | `rtnl_getlink()`(`:4285`) | 单设备 `rtnl_fill_ifinfo()` + `rtnl_unicast()` |
| `RTM_GETLINK`(dumpit) | `rtnl_dump_ifinfo()`(`:2553`) | 遍历 `for_each_netdev_dump()`,每设备一条 `RTM_NEWLINK` |

创建路径:`rtnl_newlink()` 用 `nlmsg_parse_deprecated()` 解析 `IFLA_*`(`ifla_policy`),`IFLA_LINKINFO` 嵌套里的 `IFLA_INFO_KIND` 决定 `rtnl_link_ops`(`rtnl_link_ops_get()`,找不到时 `request_module("rtnl-link-%s")`),`IFLA_INFO_DATA` 用 `ops->policy` 解析成 `data[]`,再调 `ops->validate()`。目标 netns 由 `rtnl_link_get_net_capable()`(`IFLA_NET_NS_FD`/`IFLA_TARGET_NETNSID`,要求目标 netns 的 `CAP_NET_ADMIN`)决定,`IFLA_LINK_NETNSID` 决定 link netns。加锁后进入 `__rtnl_newlink()`(`net/core/rtnetlink.c:4049(__rtnl_newlink)`):按 `ifi_index` 或 `IFLA_IFNAME`/`IFLA_ALT_IFNAME` 找已有设备——找到则转 `rtnl_changelink()`;没找到且无 `NLM_F_CREATE` 则 `-ENODEV`(带 `IFLA_GROUP` 时走组修改);否则 `rtnl_newlink_create()`(`:3937`):`rtnl_create_link()` → `ops->newlink(dev, &params, extack)`(没有则直接 `register_netdevice()`)→ `rtnl_configure_link()`(`:3719`,按 `ifi_flags/ifi_change` 调 `__dev_change_flags()` 并 `__dev_notify_flags()` 发出通知)→ `IFLA_MASTER` 则 `do_set_master()`。失败路径用 `ops->dellink()` 或 `unregister_netdevice()` 回滚。

`rtnl_create_link()`(`net/core/rtnetlink.c:3749(rtnl_create_link)`):队列数取 `IFLA_NUM_TX_QUEUES`/`IFLA_NUM_RX_QUEUES` 或 `ops->get_num_*_queues()`,范围 1–4096;`ops->alloc()` 或 `alloc_netdev_mqs(ops->priv_size, ifname, name_assign_type, ops->setup, ...)`;`validate_linkmsg()`;`dev_net_set()`、`dev->rtnl_link_ops = ops`;应用 `IFLA_MTU`、`IFLA_ADDRESS`、`IFLA_BROADCAST`、`IFLA_TXQLEN`、`IFLA_OPERSTATE`、`IFLA_LINKMODE`、`IFLA_GROUP`、`IFLA_GSO_MAX_SIZE`/`IFLA_GSO_MAX_SEGS`/`IFLA_GSO_IPV4_MAX_SIZE`/`IFLA_GRO_*` 等早期属性。

删除路径:`rtnl_dellink()` 在 `rtnl_net_lock()` 下找到设备,`rtnl_delete_link()`(`:3651`)调用 `dev->rtnl_link_ops->dellink(dev, &list_kill)`——`rtnl_link_register()`(`:622`)会为没有自定义 `dellink` 的 ops 默认填 `unregister_netdevice_queue`,把设备挂到 `list_kill`,然后 `unregister_netdevice_many_notify(&list_kill, portid, nlh)` 批量注销并发通知。按 `IFLA_GROUP` 删除走 `rtnl_group_dellink()`。

`rtnl_fill_ifinfo()`(`net/core/rtnetlink.c:2114(rtnl_fill_ifinfo)`)是链路信息的唯一序列化函数,GET 应答与事件通知共用:写 `ifinfomsg` 与 `IFLA_IFNAME`/`IFLA_MTU`/`IFLA_OPERSTATE`/`IFLA_LINKMODE`/`IFLA_QDISC`/`IFLA_ADDRESS`/`IFLA_BROADCAST`/`IFLA_PERM_ADDRESS` 等;`IFLA_EXT_MASK`(`RTEXT_FILTER_*`,`include/uapi/linux/rtnetlink.h:860`)控制可选项:`RTEXT_FILTER_SKIP_STATS` 跳过 `rtnl_fill_stats()`(`:1547`),`RTEXT_FILTER_VF` 启用 `rtnl_fill_vfinfo()`(`:1571`),`RTEXT_FILTER_NAME_ONLY` 让 `rtnl_getlink()`/`rtnl_dump_ifinfo()` 完全不取 RTNL(只需 RCU 读设备名);此外还有 `rtnl_fill_link_netnsid()`(`:1933`)、`rtnl_fill_link_af()`(`:1955`,调用各 `rtnl_af_ops->fill_link_af`,如 IPv4 的 `inet_fill_link_af` 输出 `IFLA_AF_SPEC` 里的 per-device sysctl)、`rtnl_fill_link_ifmap()`(`:1755`)、`rtnl_link_fill()`(输出 `IFLA_LINKINFO`,调用 `ops->fill_info()`)。消息大小由 `if_nlmsg_size()`(`:1340`)预估,`rtnl_getlink()` 用 `nlmsg_new_large()` 分配以免 `-EMSGSIZE`;dump 则用 `rtnl_calcit()`(`:4491`)按 `IFLA_EXT_MASK` 算出 `min_dump_alloc`。

事件通知:`rtmsg_ifinfo()`(`net/core/rtnetlink.c:4637(rtmsg_ifinfo)`)→ `rtmsg_ifinfo_build_skb()`(`:4578`,若请求带 `NLM_F_ECHO` 则沿用其 seq/portid)→ `rtmsg_ifinfo_send()`(`:4613`)→ `rtnl_notify(skb, net, portid, RTNLGRP_LINK, nlh, flags)`(`:993`)→ `nlmsg_notify()`(`net/netlink/af_netlink.c:2622(nlmsg_notify)`):有组则组播到 `RTNLGRP_LINK`,`-ESRCH`(无人监听)视为成功;`nlmsg_report(nlh)` 为真(请求带 `NLM_F_ECHO`)再单播回请求者。内核内部的设备事件由 `rtnetlink_event()`(`:7183`)把 `NETDEV_CHANGEADDR`/`NETDEV_CHANGEMTU`/`NETDEV_REBOOT` 等转换为带 `IFLA_EVENT` 的 `RTM_NEWLINK`;设备注册/注销、flags 变化则由 `netdev` 核心直接调用 `rtmsg_ifinfo()`(见 [02-net-device.md](./02-net-device.md))。

### 3.10 IPv4 地址配置:`inet_rtm_newaddr` / `inet_rtm_deladdr` / `inet_dump_ifaddr`

`devinet_rtnl_msg_handlers[]`(`net/ipv4/devinet.c:2951`)在 `PF_INET` 上登记 `RTM_NEWADDR`/`RTM_DELADDR`(`RTNL_FLAG_DOIT_PERNET`,handler 自行 `rtnl_net_lock()`)、`RTM_GETADDR`(`dumpit = inet_dump_ifaddr`,`RTNL_FLAG_DUMP_UNLOCKED | RTNL_FLAG_DUMP_SPLIT_NLM_DONE`)、`RTM_GETNETCONF`、`RTM_GETMULTICAST`。v7.3.9 中**没有** `inet_rtm_getaddr`(单条查询通过 dump 加过滤完成)。

`inet_rtm_newaddr()`(`net/ipv4/devinet.c:960(inet_rtm_newaddr)`):`inet_validate_rtm()`(`:844`)用 `ifa_ipv4_policy` 解析 `IFA_LOCAL`/`IFA_ADDRESS`/`IFA_PREFIXLEN` 并读出 `IFA_CACHEINFO` 的 preferred/valid 生命周期;`inet_rtm_to_ifa()`(`:882`)构造 `struct in_ifaddr`;`find_matching_ifa()` 查重——不存在则 `__inet_insert_ifa(ifa, nlh, portid, extack)`(内部走 fib 路径并 `rtmsg_ifa(RTM_NEWADDR)` 组播到 `RTNLGRP_IPV4_IFADDR`);存在时 `NLM_F_EXCL` 或缺少 `NLM_F_REPLACE` 返回 `-EEXIST`,否则更新 metric/协议/生命周期并重新通知。`inet_rtm_deladdr()`(`:652`)在 `in_device->ifa_list` 中按 `IFA_LOCAL`/`IFA_LABEL`/`IFA_ADDRESS` 匹配后 `__inet_del_ifa()`。`inet_dump_ifaddr()`(`:1989`)→ `inet_dump_addr(skb, cb, RTM_NEWADDR)`,每条地址用 `inet_fill_ifaddr()`(`:1706`)序列化。地址本身的内部语义(生命周期、FIB 联动)见 [06-net-ip.md](./06-net-ip.md)。路由(`inet_rtm_newroute` 等)、邻居、qdisc 的 handler 只是同一分发框架的更多使用方,分别在 [07-net-route.md](./07-net-route.md)、[08-net-neighbour.md](./08-net-neighbour.md)、[12-net-sched.md](./12-net-sched.md) 中讨论。

## 4. 关键代码走读

### 4.1 `net/netlink/af_netlink.c:1848(netlink_sendmsg)`

```c
	if (msg->msg_namelen) {
		/* ... 校验 namelen / nl_family ... */
		dst_portid = addr->nl_pid;
		dst_group = ffs(addr->nl_groups);          /* 位掩码 → 组号 */
		if ((dst_group || dst_portid) &&
		    !netlink_allowed(sock, NL_CFG_F_NONROOT_SEND))
			goto out;
		netlink_skb_flags |= NETLINK_SKB_DST;
	} else {
		dst_portid = READ_ONCE(nlk->dst_portid);   /* connect() 保存的默认目的地 */
		dst_group = READ_ONCE(nlk->dst_group);
	}
	/* ... autobind, 长度检查 ... */
	skb = netlink_alloc_large_skb(len, dst_group);
	NETLINK_CB(skb).portid	= nlk->portid;
	NETLINK_CB(skb).dst_group = dst_group;
	NETLINK_CB(skb).creds	= scm.creds;
	NETLINK_CB(skb).flags	= netlink_skb_flags;
	/* ... 拷贝数据, security_netlink_send() ... */
	if (dst_group) {
		refcount_inc(&skb->users);
		netlink_broadcast(sk, skb, dst_portid, dst_group, GFP_KERNEL);
	}
	err = netlink_unicast(sk, skb, dst_portid, msg->msg_flags & MSG_DONTWAIT);
```

为什么这样写:netlink 复用了 SCM 凭证机制(`scm_send()`),发送者身份在发送时刻固化到 `NETLINK_CB(skb).creds`,`netlink_recvmsg()` 再通过 `scm_recv()` 以 `SCM_CREDENTIALS` cmsg 交给设置了 `SO_PASSCRED` 的接收方;`ffs()` 把用户给的掩码翻译成内核内部的组号;组播与单播共用同一个 skb(组播前加引用计数),所以"发到组 + 回显给某个 portid"只需一次拷贝。

### 4.2 `net/netlink/af_netlink.c:1236(netlink_attachskb)`

```c
	nlk = nlk_sk(sk);
	rmem = atomic_add_return(skb->truesize, &sk->sk_rmem_alloc);

	if ((rmem == skb->truesize || rmem <= READ_ONCE(sk->sk_rcvbuf)) &&
	    !test_bit(NETLINK_S_CONGESTED, &nlk->state)) {
		netlink_skb_set_owner_r(skb, sk);
		return 0;
	}
	atomic_sub(skb->truesize, &sk->sk_rmem_alloc);

	if (!*timeo) {                         /* 非阻塞 */
		if (!ssk || netlink_is_kernel(ssk))
			netlink_overrun(sk);   /* 发送者是内核时才提醒接收方 */
		sock_put(sk);
		kfree_skb(skb);
		return -EAGAIN;
	}
	/* ... 阻塞:在 nlk->wait 上 schedule_timeout(),被信号打断返回 sock_intr_errno() ... */
	return 1;                              /* 让调用方重新查找目标 socket */
```

为什么这样写:先加后减的方式避免"检查-再加"的竞争;`rmem == skb->truesize` 允许在缓冲区已满时仍能放入第一条消息(与 UDP 的行为一致);返回 1 要求 `netlink_unicast()` 重新 `netlink_getsockbyportid()`,因为睡眠期间目标 socket 可能已被释放。`netlink_overrun()` 只在发送方是 kernel socket 时才给接收方报错——内核发送者拿不到 `-EAGAIN`,只能靠置 `sk_err` 提醒接收方尽快排空队列(推测:用户态发送者自己已能感知拥塞,故不重复报错)。

### 4.3 `net/netlink/af_netlink.c:1451(do_one_broadcast)`

```c
	if (p->exclude_sk == sk)
		return;
	if (nlk->portid == p->portid || p->group - 1 >= nlk->ngroups ||
	    !test_bit(p->group - 1, nlk->groups))
		return;
	/* 非本 netns:需 LISTEN_ALL_NSID + peernet_has_id + 来源 netns 的 CAP_NET_BROADCAST,否则 return */
	if (p->failure) {                      /* 之前克隆失败 */
		netlink_overrun(sk);
		return;
	}
	sock_hold(sk);
	if (p->skb2 == NULL) {                 /* 懒克隆:上一跳已消费则重新克隆 */
		if (skb_shared(p->skb))
			p->skb2 = skb_clone(p->skb, p->allocation);
		else
			p->skb2 = skb_get(p->skb);
	}
	/* ... tx_filter, sk_filter, 填 nsid ... */
	val = netlink_broadcast_deliver(sk, p->skb2);
	if (val < 0) {
		netlink_overrun(sk);
		if (nlk_test_bit(BROADCAST_SEND_ERROR, sk))
			p->delivery_failure = 1;
	} else {
		p->congested |= val;
		p->delivered = 1;
		p->skb2 = NULL;                 /* 所有权已转移给接收方 */
	}
out:
	sock_put(sk);
```

为什么这样写:一个 skb 在多个接收者之间以克隆方式共享负载区,只有在"上一个接收者真的收下了"之后才需要为下一个接收者再克隆一次(`skb2 == NULL`),失败被跳过的接收者不会引起额外分配;`failure` 标志表示克隆失败,后续所有订阅者都被标记 overrun,只有设置了 `BROADCAST_SEND_ERROR` 的订阅者才会让广播最终返回 `-ENOBUFS`。

### 4.4 `net/netlink/af_netlink.c:2568(netlink_rcv_skb)`

```c
	while (skb->len >= nlmsg_total_size(0)) {
		memset(&extack, 0, sizeof(extack));
		nlh = nlmsg_hdr(skb);
		err = 0;

		if (nlh->nlmsg_len < NLMSG_HDRLEN || skb->len < nlh->nlmsg_len)
			return 0;                /* 长度非法:丢弃剩余,不回应 */
		if (!(nlh->nlmsg_flags & NLM_F_REQUEST))
			goto ack;
		if (nlh->nlmsg_type < NLMSG_MIN_TYPE)
			goto ack;                 /* 控制类型由核心处理,handler 不见 */
		err = cb(skb, nlh, &extack);
		if (err == -EINTR)
			goto skip;                /* dump 已启动,ACK 由 dump 数据代替 */
ack:
		if (nlh->nlmsg_flags & NLM_F_ACK || err)
			netlink_ack(skb, nlh, err, &extack);
skip:
		msglen = NLMSG_ALIGN(nlh->nlmsg_len);
		if (msglen > skb->len)
			msglen = skb->len;
		skb_pull(skb, msglen);
	}
	return 0;
```

为什么这样写:一个 skb 可含多条消息,逐条处理、逐条 `skb_pull()`;`NLM_F_REQUEST` 是协议约定(应答/通知不允许回灌内核),`-EINTR` 把"dump 启动成功"与"出错"区分开;长度非法时静默返回而不是 `netlink_ack()`,避免对伪造的 `nlh` 解引用。

### 4.5 `net/netlink/af_netlink.c:2293(netlink_dump)`

```c
	cb = &nlk->cb;
	alloc_min_size = max_t(int, cb->min_dump_alloc, NLMSG_GOODSIZE);

	max_recvmsg_len = READ_ONCE(nlk->max_recvmsg_len);
	if (alloc_min_size < max_recvmsg_len)   /* 先试大缓冲,NORETRY 不触发内存回收 */
		skb = alloc_skb(max_recvmsg_len, (GFP_KERNEL & ~__GFP_DIRECT_RECLAIM) |
				__GFP_NOWARN | __GFP_NORETRY);
	if (!skb) {
		alloc_size = alloc_min_size;
		skb = alloc_skb(alloc_size, GFP_KERNEL);
	}
	/* ... 检查 sk_rmem_alloc 是否已达 sk_rcvbuf ... */
	skb_reserve(skb, skb_tailroom(skb) - alloc_size);   /* 收紧 tailroom */
	netlink_skb_set_owner_r(skb, sk);

	if (nlk->dump_done_errno > 0) {
		cb->extack = &extack;
		nlk->dump_done_errno = cb->dump(skb, cb);
		if (nlk->dump_done_errno == -EMSGSIZE && skb->len)
			nlk->dump_done_errno = skb->len;
		cb->extack = NULL;
	}
	if (nlk->dump_done_errno > 0 ||
	    skb_tailroom(skb) < nlmsg_total_size(sizeof(nlk->dump_done_errno))) {
		/* 本批已满:sk_filter 后 __netlink_sendskb() 发送并返回,下一次 recvmsg() 续传 */
		return 0;
	}
	if (netlink_dump_done(nlk, skb, cb, &extack))   /* 追加 NLMSG_DONE */
		goto errout_skb;
	/* ... 发送; cb->done(cb); cb_running = false; module_put; 释放 cb->skb ... */
```

为什么这样写:`skb_reserve()` 把"分配到的 tailroom"与"允许使用的 tailroom"分开——`alloc_skb()` 会向上取整到 2 的幂,若直接让 handler 用完,用户按 `min_dump_alloc` 准备的缓冲区会频繁遇到 `MSG_TRUNC`;`dump_done_errno` 用 `INT_MAX` 表示"尚未调用过",`>0` 统一表示"还有数据",这样 0(结束)与负数(出错)都可以直接作为 `NLMSG_DONE` 的 payload。

### 4.6 `net/netlink/af_netlink.c:2037(__netlink_kernel_create)`

```c
	if (sock_create_lite(PF_NETLINK, SOCK_DGRAM, unit, &sock))
		return NULL;
	if (__netlink_create(net, sock, unit, 1) < 0)
		goto out_sock_release_nosk;
	sk = sock->sk;
	/* groups = max(cfg ? cfg->groups : 0, 32); 最少 32 组 */
	listeners = kzalloc(sizeof(*listeners) + NLGRPSZ(groups), GFP_KERNEL);
	sk->sk_data_ready = netlink_data_ready;          /* BUG() */
	if (cfg && cfg->input)
		nlk_sk(sk)->netlink_rcv = cfg->input;
	if (netlink_insert(sk, 0))                       /* portid == 0 */
		goto out_sock_release;
	nlk = nlk_sk(sk);
	set_bit(NETLINK_F_KERNEL_SOCKET, &nlk->flags);

	netlink_table_grab();
	if (!nl_table[unit].registered) {                /* 第一个 kernel socket 定义协议 */
		nl_table[unit].groups = groups;
		rcu_assign_pointer(nl_table[unit].listeners, listeners);
		nl_table[unit].module = module;
		/* bind/unbind/release/flags 从 cfg 复制 */
		nl_table[unit].registered = 1;
	} else {
		kfree(listeners);
		nl_table[unit].registered++;
	}
	netlink_table_ungrab();
```

为什么这样写:kernel socket 与用户 socket 走同一个 `__netlink_create()`,区别只在 `NETLINK_F_KERNEL_SOCKET` 标志与 `netlink_rcv`;它也插入同一张 rhashtable(portid 0),所以用户态 `sendto(portid=0)` 与内核 `netlink_lookup()` 用同一条路径找到它。`struct netlink_kernel_cfg`(`include/linux/netlink.h:47`)的 `input/bind/unbind/release/flags/groups` 只在**第一个**注册者时生效(之后只计数),这就是为什么每个协议号只能有一个 `input`——多 netns 时每个 netns 各有一个 socket,但共享表项配置。释放用 `netlink_kernel_release()`(`net/netlink/af_netlink.c:2109(netlink_kernel_release)`),它只是 `sock_release(sk->sk_socket)`,真正的工作由 `netlink_release()` 的 kernel 分支完成。

### 4.7 `lib/nlattr.c:393(validate_nla)`

```c
	u16 strict_start_type = policy[0].strict_start_type;
	int minlen = 0, attrlen = nla_len(nla), type = nla_type(nla);

	if (strict_start_type && type >= strict_start_type)
		validate |= NL_VALIDATE_STRICT;
	if (type <= 0 || type > maxtype)
		return 0;                               /* 未知类型由调用方决定是否拒绝 */
	pt = &policy[type];

	if (nla_attr_len[pt->type] && attrlen != nla_attr_len[pt->type]) {
		/* 长度不精确:只在 STRICT_ATTRS 下报错,否则仅警告 */
	}
	switch (pt->type) {
	case NLA_REJECT:   /* ... extack 带 reject_message ... */
	case NLA_FLAG:     if (attrlen > 0) goto out_err; break;
	case NLA_NUL_STRING: /* 必须含 NUL,再 fallthrough */
	case NLA_STRING:   /* 长度上限 pt->len */
	case NLA_NESTED:   /* 递归 __nla_validate_parse(nested_policy) */
	/* ... 其余类型按 nla_attr_minlen 检查最小长度;NL_VALIDATE_NESTED 另查 NLA_F_NESTED ... */
	}
	switch (pt->validation_type) {                /* 再做范围/掩码/自定义校验 */
	case NLA_VALIDATE_RANGE_PTR: case NLA_VALIDATE_RANGE:
	case NLA_VALIDATE_MIN: case NLA_VALIDATE_MAX:
		err = nla_validate_int_range(pt, nla, extack, validate); break;
	case NLA_VALIDATE_MASK:  /* ... */
	case NLA_VALIDATE_FUNCTION: if (pt->validate) err = pt->validate(nla, extack);
	}
out_err:
	NL_SET_ERR_MSG_ATTR_POL(extack, nla, pt, "Attribute failed policy validation");
```

为什么这样写:策略既是"解析时的过滤器"也是"可导出的元数据"(`CTRL_CMD_GETPOLICY` 直接把 `struct nla_policy` 序列化),所以把长度、范围、掩码、嵌套策略都塞进一个 12 字节的结构里;`strict_start_type` 让老家族可以对新加属性立即启用严格校验而不破坏老属性;出错时把 `bad_attr` 与 `policy` 一起写进 extack,用户态能精确指出第几个属性不合法及其期望类型。

### 4.8 `net/netlink/genetlink.c:1157(genl_family_rcv_msg)`

```c
	struct net *net = sock_net(skb->sk);
	struct genlmsghdr *hdr = nlmsg_data(nlh);
	if (!family->netnsok && !net_eq(net, &init_net))
		return -ENOENT;
	hdrlen = GENL_HDRLEN + family->hdrsize;
	if (nlh->nlmsg_len < nlmsg_msg_size(hdrlen))
		return -EINVAL;
	if (genl_header_check(family, nlh, hdr, extack))
		return -EINVAL;

	flags = (nlh->nlmsg_flags & NLM_F_DUMP) == NLM_F_DUMP ?
		GENL_CMD_CAP_DUMP : GENL_CMD_CAP_DO;
	if (genl_get_cmd(hdr->cmd, flags, family, &op))
		return -EOPNOTSUPP;

	if ((op.flags & GENL_ADMIN_PERM) && !netlink_capable(skb, CAP_NET_ADMIN))
		return -EPERM;
	if ((op.flags & GENL_UNS_ADMIN_PERM) &&
	    !netlink_ns_capable(skb, net->user_ns, CAP_NET_ADMIN))
		return -EPERM;

	if (flags & GENL_CMD_CAP_DUMP)
		return genl_family_rcv_msg_dumpit(family, skb, nlh, extack, &op, hdrlen, net);
	else
		return genl_family_rcv_msg_doit(family, skb, nlh, extack, &op, hdrlen, net);
```

为什么这样写:`genlmsghdr` 只有 4 字节(`cmd`/`version`/`reserved`),家族私有头紧随其后,所以 `hdrlen = GENL_HDRLEN + family->hdrsize` 后面才是属性流;`NLM_F_DUMP` 的两位必须同时置位(`== NLM_F_DUMP`)才算 dump,这是 netlink 核心的约定;权限检查放在核心层,op 只需声明 `GENL_ADMIN_PERM`/`GENL_UNS_ADMIN_PERM`,避免各家族各自实现。

### 4.9 `net/core/rtnetlink.c:7042(rtnetlink_rcv_msg)`(doit 分支)

```c
	type = nlh->nlmsg_type - RTM_BASE;           /* > RTM_MAX 则 -EOPNOTSUPP */
	if (nlmsg_len(nlh) < sizeof(struct rtgenmsg)) return 0;
	family = ((struct rtgenmsg *)nlmsg_data(nlh))->rtgen_family;
	kind = rtnl_msgtype_kind(type);
	if (kind != RTNL_KIND_GET && !netlink_net_capable(skb, CAP_NET_ADMIN))
		return -EPERM;
	rcu_read_lock();
	link = rtnl_get_link(family, type);          /* 找不到则回退 PF_UNSPEC */
	if (!link || !link->doit) {
		family = PF_UNSPEC;
		link = rtnl_get_link(PF_UNSPEC, type);
		if (!link || !link->doit)
			goto out_unlock;
	}
	owner = link->owner;
	if (!try_module_get(owner)) { err = -EPROTONOSUPPORT; goto out_unlock; }
	flags = link->flags;                         /* ... NLM_F_BULK 检查 ... */
	if (flags & RTNL_FLAG_DOIT_UNLOCKED) {
		doit = link->doit;
		rcu_read_unlock();
		if (doit) err = doit(skb, nlh, extack);
		module_put(owner);
		return err;
	}
	rcu_read_unlock();
	rtnl_lock();
	link = rtnl_get_link(family, type);          /* 取锁后重新查表 */
	if (link && link->doit) err = link->doit(skb, nlh, extack);
	rtnl_unlock();
	module_put(owner);
```

为什么这样写:表项是 RCU 指针,`rtnl_unregister()` 可能在 `rtnl_lock()` 之前就释放了它,所以必须在 RCU 读锁内拷贝 `doit/owner/flags`,并在拿到 RTNL 后重新查表;`RTNL_FLAG_DOIT_UNLOCKED` 让已经改造为 `rtnl_net_lock()`(per-netns)的 handler 不必被全局 RTNL 包裹——这是 RTNL 瘦身的进行时(`rtnl_newlink`/`rtnl_dellink`/`rtnl_setlink` 都已标记 `RTNL_FLAG_DOIT_PERNET`)。

### 4.10 `net/core/rtnetlink.c:4049(__rtnl_newlink)`

```c
	/* 创建时,只在目标 netns 查找已有设备(CREATE|EXCL),否则在发送者 netns */
	device_net = (nlh->nlmsg_flags & NLM_F_CREATE) &&
		     (nlh->nlmsg_flags & NLM_F_EXCL) ? tgt_net : net;
	ifm = nlmsg_data(nlh);
	if (ifm->ifi_index > 0) {
		link_specified = true;
		dev = __dev_get_by_index(device_net, ifm->ifi_index);
	} else if (tb[IFLA_IFNAME] || tb[IFLA_ALT_IFNAME]) {
		link_specified = true;
		dev = rtnl_dev_get(device_net, tb);
	} else {
		link_specified = false;
		dev = NULL;
	}
	if (dev)
		return rtnl_changelink(skb, nlh, ops, dev, tgt_net, tbs, data, extack);
	if (!(nlh->nlmsg_flags & NLM_F_CREATE)) {
		if (link_specified || !tb[IFLA_GROUP])
			return -ENODEV;
		return rtnl_group_changelink(skb, net, tgt_net, nla_get_u32(tb[IFLA_GROUP]), ifm, extack, tb);
	}
	if (!ops) {
		NL_SET_ERR_MSG(extack, "Unknown device type");
		return -EOPNOTSUPP;
	}
	return rtnl_newlink_create(skb, ifm, ops, tgt_net, link_net, peer_net, nlh, tb, data, extack);
```

为什么这样写:`RTM_NEWLINK` 同时承担"创建"与"修改"两种语义,靠 `NLM_F_CREATE`/`NLM_F_EXCL` 区分,这是 iproute2 `ip link add` 与 `ip link set` 共用一条消息类型的历史原因;`IFLA_GROUP` 允许一次修改一组设备;`rtnl_newlink()` 已经把需要的 netns 全部收集到 `rtnl_nets` 并按固定顺序加锁,这里不再关心锁。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `CONFIG_NET` | netlink 核心总是随网络栈编入(`obj-y := af_netlink.o genetlink.o policy.o`);**不存在** `CONFIG_NET_NETLINK` 或 `CONFIG_GENERIC_NETLINK` | `net/netlink/Makefile:6` |
| `CONFIG_NETLINK_DIAG` | netlink socket 的 sock_diag 处理器,供 `ss -f netlink` 使用 | `net/netlink/diag.c` |
| `CONFIG_NET_NS` | 每 netns 独立的 `rtnl/genl_sock/diag_nlsk`、hash 键中的 `net_cookie`、跨 netns 监听 | `net/netlink/af_netlink.c:493`、`include/net/net_namespace.h:111` |
| `CONFIG_CHECKPOINT_RESTORE` | 与 `NETLINK_LISTEN_ALL_NSID` **无关**(该选项只检查 `CAP_NET_BROADCAST`,`netlink_setsockopt()`),此处仅为澄清 | `net/netlink/af_netlink.c:1732` |
| `CONFIG_PROC_FS` | 创建 `/proc/net/netlink` | `netlink_net_init()`(`net/netlink/af_netlink.c:2879(netlink_net_init)`) |
| `CONFIG_COMPAT_NETLINK_MESSAGES` | 32 位兼容进程通过 `frag_list` 收到不同格式的消息 | `netlink_recvmsg()`、`netlink_dump()` 中的 `CONFIG_COMPAT_NETLINK_MESSAGES` 分支 |
| `CONFIG_MODULES` | `request_module("net-pf-%d-proto-%d")`、`try_module_get()` 保护 | `netlink_create()`、`rtnetlink_rcv_msg()`、`genl_register_family()` |
| `CONFIG_DEBUG_NET_SMALL_RTNL` | RTNL 之下再加每 netns `rtnl_mutex`(`rtnl_net_lock()`),用于验证 per-netns 改造 | `net/core/rtnetlink.c:205`、`net/Kconfig.debug:28` |
| `CONFIG_DEBUG_NET` / `CONFIG_PROVE_LOCKING` | `ASSERT_RTNL()`、`lockdep_rtnl_is_held()` | `include/linux/rtnetlink.h:55` |
| `CONFIG_NET_DEVLINK` / `CONFIG_ETHTOOL_NETLINK` | 在 genetlink 之上注册 `devlink`/`ethtool` 家族(本文不展开) | `net/devlink/`、`net/ethtool/` |

### 5.2 sysctl 与 `/proc`

| 节点 | 作用 |
| ---- | ---- |
| `net.core.rmem_default` / `net.core.wmem_default` | 新建 socket 的 `sk_rcvbuf`/`sk_sndbuf` 初值(`sock_init_data()`,默认 `SK_RMEM_DEFAULT`/`SK_WMEM_DEFAULT` ≈ 256 个包的 truesize),netlink kernel socket 与用户 socket 都适用 |
| `net.core.rmem_max` / `net.core.wmem_max` | `SO_RCVBUF`/`SO_SNDBUF` 的上限(`__sock_set_rcvbuf()` 用 `min_t(u32, val, sysctl_rmem_max)` 夹紧);事件密集(如大量路由变化)时守护进程常需调大接收缓冲 |
| `/proc/net/netlink` | 每 netns 一份,遍历所有协议号的 rhashtable,列出 `sk Eth Pid Groups Rmem Wmem Dump Locks Drops Inode`(`netlink_native_seq_show()`,`net/netlink/af_netlink.c:2737`):`Eth` 为协议号,`Pid` 为 portid,`Groups` 为前 32 组掩码,`Dump` 为 `cb_running`,`Drops` 为 `sk_drops`;同样数据可经 bpf iter `netlink` 读取 |

### 5.3 套接字选项(`SOL_NETLINK`,`netlink_setsockopt()`)

| 选项 | 对应 `NETLINK_F_*` | 效果 |
| ---- | ------------------ | ---- |
| `NETLINK_ADD_MEMBERSHIP` / `NETLINK_DROP_MEMBERSHIP` | — | 按**组号**加入/退出(不限 32 组),调用协议级 `bind/unbind` 回调 |
| `NETLINK_PKTINFO` | `RECV_PKTINFO` | `recvmsg()` 附加 `struct nl_pktinfo { group }` cmsg |
| `NETLINK_BROADCAST_ERROR` | `BROADCAST_SEND_ERROR` | 广播投递失败时让内核发送者得到 `-ENOBUFS` |
| `NETLINK_NO_ENOBUFS` | `RECV_NO_ENOBUFS` | 接收队列溢出时不置 `sk_err = ENOBUFS`(内核仍计 drops);`netlink_set_err()` 对其跳过 |
| `NETLINK_LISTEN_ALL_NSID` | `LISTEN_ALL_NSID` | 接收其他 netns 的组播(需 `CAP_NET_BROADCAST`),cmsg 携带来源 nsid |
| `NETLINK_LIST_MEMBERSHIPS` | — | 只读:返回已加入的组位图 |
| `NETLINK_CAP_ACK` | `CAP_ACK` | 错误 ACK 不附原始 payload(`NLM_F_CAPPED`) |
| `NETLINK_EXT_ACK` | `EXT_ACK` | ACK 中携带 `NLMSGERR_ATTR_*` TLV |
| `NETLINK_GET_STRICT_CHK` | `STRICT_CHK` | 请求 dump/GET 时拒绝未知属性(`netlink_strict_get_check()`) |
| `NETLINK_RX_RING` / `NETLINK_TX_RING` | — | 仅保留在 uapi(非 `__KERNEL__`),内核返回 `-ENOPROTOOPT`,`mmap` 亦不可用 |

## 6. 与其他模块的交互

- **socket 层与系统调用**:`netlink_ops`(`net/netlink/af_netlink.c:2853`)挂到 `proto_ops`,`netlink_family_ops.create = netlink_create` 由 `sock_register()` 注册;`socket()`/`sendmsg()`/`recvmsg()`/`poll()` 的通用路径见 [04-net-socket.md](./04-net-socket.md)、[../syscall/10-syscall.md](../syscall/10-syscall.md)。
- **设备层**:`rtnl_newlink/create/dellink` 最终调用 `alloc_netdev_mqs()`、`register_netdevice()`、`unregister_netdevice_many_notify()`;设备事件经 `rtmsg_ifinfo()` 回到 netlink;RTNL 与 `netdev_run_todo()` 的关系见 [02-net-device.md](./02-net-device.md)。
- **IP / 路由 / 邻居 / 流量控制**:`inet_rtm_newaddr` 等是 rtnetlink 在各子系统的入口,内部逻辑分别见 [06-net-ip.md](./06-net-ip.md)、[07-net-route.md](./07-net-route.md)、[08-net-neighbour.md](./08-net-neighbour.md)、[12-net-sched.md](./12-net-sched.md)。
- **netfilter**:`NETLINK_NETFILTER` 上的 nfnetlink 自己实现了一套基于 `nfgenmsg` 的消息分发,但复用 `netlink_unicast/broadcast`、`nla_*` 与 `netlink_extack`;见 [13-net-netfilter.md](./13-net-netfilter.md)。
- **XDP/BPF**:netdev 家族导出 XDP 特性(`netdev_nl_dev_fill()`),bpf iter `netlink` 遍历所有 netlink socket;见 [14-net-xdp.md](./14-net-xdp.md)。
- **设备模型与 uevent**:`kobject_uevent_env()` 通过 `NETLINK_KOBJECT_UEVENT` 的 group 1 广播 uevent,`netlink_has_listeners()` 为 0 时跳过构造 skb;与 sysfs 的对比见 [../driver/25-sysfs.md](../driver/25-sysfs.md)、[../driver/22-driver-overview.md](../driver/22-driver-overview.md)。
- **命名空间**:`net_cookie` 参与 hash 键、`netnsok`/`rtnl_link_get_net_capable()`/`NETLINK_F_LISTEN_ALL_NSID` 决定跨 netns 可见性,`rtnl_net_lock()` 为 per-netns RTNL 铺路;见 [../process/59-namespace.md](../process/59-namespace.md)。
- **同步原语与等待**:rhashtable 查找用 RCU(`__netlink_lookup()`),`nl_table_lock` 读写锁 + `nl_table_users` 计数实现"写者等待读者归零",`genl_mutex`/`cb_lock` 的 mutex + rwsem 组合;`netlink_attachskb()` 用 `schedule_timeout()` + `signal_pending()` 把阻塞发送变为可中断,`sk_error_report()` 唤醒 `poll()`;见 [../sync/19-lock.md](../sync/19-lock.md)、[../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/51-rwlock-rwsem.md](../sync/51-rwlock-rwsem.md)、[../sync/49-wait-queue.md](../sync/49-wait-queue.md)、[../process/58-signal.md](../process/58-signal.md)。
- **sock_diag**:`sock_diag_rcv()`(`net/core/sock_diag.c:290(sock_diag_rcv)`)同样以 `netlink_rcv_skb()` 驱动,`SOCK_DIAG_BY_FAMILY` 按 `sdiag_family` 查 `sock_diag_handlers[]`(`sock_diag_register()`,`net/core/sock_diag.c:202`),各协议的 `inet_diag` 等再调用 `netlink_dump_start()` 输出;本文只做交叉引用。
- **devlink / ethtool netlink**:都是 genetlink 家族(`devlink` 家族、`ethtool` 家族),机制同 §3.7,详见 `Documentation/networking/devlink/` 与 `Documentation/networking/ethtool-netlink.rst`。

## 7. 参考资料

- `Documentation/userspace-api/netlink/intro.rst`、`Documentation/userspace-api/netlink/netlink-raw.rst` —— 消息格式、portid、组播、extack 与原始 netlink API 的用户态视角
- `Documentation/userspace-api/netlink/genetlink-legacy.rst` —— genetlink 家族、`nlctrl`、组播组
- `Documentation/userspace-api/netlink/intro-specs.rst`、`Documentation/userspace-api/netlink/specs.rst`、`Documentation/userspace-api/netlink/c-code-gen.rst` —— YAML 规范与 ynl 代码生成(`netdev.yaml` 等即由此生成 `net/core/netdev-genl-gen.c`)
- `Documentation/core-api/netlink.rst`、`Documentation/networking/generic_netlink.rst` —— 内核开发者须知(策略、extack、命令编号约定)与 generic netlink 概览
- `Documentation/admin-guide/sysctl/net.rst` —— `net.core.rmem_max` 等 sysctl 说明
- `Documentation/netlink/specs/netdev.yaml` —— netdev 家族的规范源文件
- `Documentation/networking/ethtool-netlink.rst`、`Documentation/networking/devlink/devlink-port.rst` —— 基于 genetlink 的两个家族
- 相关文档(本系列):
  - [00-net-overview.md](./00-net-overview.md) —— 协议栈整体架构与控制面位置
  - [02-net-device.md](./02-net-device.md) —— `net_device`、注册/注销与 `netdev_run_todo()`;[04-net-socket.md](./04-net-socket.md) —— socket 层与 BSD 系统调用
  - [06-net-ip.md](./06-net-ip.md) —— IP 地址与 `in_ifaddr` 的内部逻辑
  - [07-net-route.md](./07-net-route.md) —— 路由与 FIB;[08-net-neighbour.md](./08-net-neighbour.md) —— 邻居子系统(`RTM_*NEIGH`)
  - [12-net-sched.md](./12-net-sched.md) —— qdisc/class/filter 的 rtnetlink 接口;[13-net-netfilter.md](./13-net-netfilter.md) —— netfilter 与 nfnetlink
  - [25-sysfs.md](../driver/25-sysfs.md) —— sysfs/uevent 与 netlink 的配合;[59-namespace.md](../process/59-namespace.md) —— 网络命名空间;[10-syscall.md](../syscall/10-syscall.md) —— 系统调用路径
