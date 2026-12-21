# 07 eBPF 网络钩子(非 XDP):程序类型如何接入协议栈

> **对应源码**:`net/core/filter.c`、`net/bpf/test_run.c`、`net/sched/cls_bpf.c`、`net/sched/act_bpf.c`、`net/core/lwt_bpf.c`、`net/core/flow_dissector.c`、`net/core/sock_reuseport.c`、`net/core/sock_map.c`、`net/core/skmsg.c`、`net/netfilter/nf_bpf_link.c`、`kernel/bpf/tcx.c`、`kernel/bpf/mprog.c`、`kernel/bpf/net_namespace.c`、`drivers/net/netkit.c`、`include/linux/filter.h`、`include/net/netns/bpf.h`
> **内核版本**:v7.3.9

## 1. 概述

网络是 eBPF 程序类型最多的一族:`SOCKET_FILTER`、`SCHED_CLS`/`SCHED_ACT`、`SK_SKB`、`SK_MSG`、`SK_REUSEPORT`、`SK_LOOKUP`、`FLOW_DISSECTOR`、`LWT_*`、`NETFILTER`,以及 cgroup 侧的 `CGROUP_SKB`/`CGROUP_SOCK*`/`SOCK_OPS`(见 [08](./08-ebpf-cgroup-lsm.md))。XDP 的收包路径、redirect、AF_XDP 已在 [net/14-net-xdp.md](../net/14-net-xdp.md) 详述,本篇不再重复。

本篇回答的是 eBPF 视角的问题:**一个网络程序类型是如何"接入"协议栈的**——verifier 侧的三个回调(`is_valid_access` / `convert_ctx_access` / `get_func_proto`)如何把 `struct __sk_buff` 这种"虚拟上下文"翻译成真实 `sk_buff` 字段;运行时用哪个 `bpf_prog_run_*()` 变体、`cb[]` 与 `bpf_net_context` 如何处理;各类型当前(v7.3.9)的挂载接口是什么;以及 `BPF_PROG_TEST_RUN` 如何在没有真实网卡的情况下跑 skb 程序。

## 2. 关键数据结构

| 结构 / 符号 | 位置 | 作用 |
| ----------- | ---- | ---- |
| `struct __sk_buff` | `include/uapi/linux/bpf.h` | 用户态看到的"虚拟 `sk_buff`":`len`、`data`/`data_end`/`data_meta`、`mark`、`priority`、`cb[5]`、`ingress_ifindex`、`ifindex`、`protocol`、`hash`、`tstamp`、`tstamp_type`、`wire_len`、`gso_segs`、`hwtstamp`…;字段集合是 **uapi**,内核实现可变 |
| `struct bpf_context` / `bpf_context_access` | `net/core/filter.c` | 按 prog type 定义的 ctx 访问规则表 |
| `<type>_verifier_ops` / `<type>_prog_ops` | `net/core/filter.c:11619-12304` | 见 §3.1 表 |
| `prog->cb_access` | `struct bpf_prog` | verifier 在程序读写 `__sk_buff.cb[]` 时置位;决定运行时是否保存/清零 `skb->cb` |
| `struct bpf_net_context` | `include/linux/filter.h:863` | 每任务的网络上下文:`bpf_net_ctx_set()`/`bpf_net_ctx_clear()`(`:870`/`:882`)把它挂到 `current->bpf_net_context`(嵌套时返回 NULL,故不可重入);内含 `bpf_redirect_info ri`(`bpf_redirect()` 的目标 map/ifindex/flag,取代了旧的 per-CPU 变量)与 cpumap/devmap/xskmap 的批量 flush 链表 |
| `struct netns_bpf` | `include/net/netns/bpf.h` | 每 netns 的 `flow_dissector`、`sk_lookup` 程序数组 `run_array[MAX_NETNS_BPF_ATTACH_TYPE]`,由 `__skb_flow_dissect()`/socket 查找路径用 `bpf_prog_run_array()` 遍历;`struct bpf_netns_link`(`kernel/bpf/net_namespace.c:12`) |
| `struct bpf_mprog_entry` | `include/linux/bpf_mprog.h` | tcx/netkit 的多程序链(含每程序 flags:builtin/bypass);`bpf_mprog_attach()`(`kernel/bpf/mprog.c:225`) |
| `struct bpf_nf_ctx` / `struct bpf_nf_link` | `net/netfilter/nf_bpf_link.c` | netfilter 钩子上的 ctx(`state`、`skb`)与 link |

## 3. 核心流程

### 3.1 一张表看清"程序类型 → ops → 运行点"

| 程序类型 | verifier ops(`net/core/filter.c`) | 挂载接口(v7.3.9) | 运行点 | 详见 |
| -------- | --------------------------------- | ----------------- | ------ | ---- |
| `SOCKET_FILTER` | `sk_filter_verifier_ops`(`:11619`),ctx `__sk_buff` | `SO_ATTACH_BPF`/`SO_ATTACH_FILTER` → `sk_attach_bpf()`(`:1599`)/`sk_attach_filter()`(`:1553`),经 `__get_filter()`(`:1507`)把 cBPF 转成 eBPF | `sk_filter_trim_cap()`(`:137`)→ `bpf_prog_run_save_cb()` | [net/14 §3.10](../net/14-net-xdp.md)、[net/04](../net/04-net-socket.md) |
| `SK_REUSEPORT` | `sk_reuseport_verifier_ops`(`:12092`),ctx `__sk_buff` | `SO_ATTACH_REUSEPORT_BPF`/`_CBPF` → `sk_reuseport_attach_bpf()`(`:1616`) | `reuseport_select_sock()`(`net/core/sock_reuseport.c:582`)→ `bpf_prog_run_save_cb(prog, skb)`(`:530`)返回 sk 数组下标 | [net/04](../net/04-net-socket.md) |
| `SCHED_CLS` / `SCHED_ACT` | `tc_cls_act_verifier_ops`(`:11630`),ctx `__sk_buff`,读写 `cb`、`mark`、`priority`,helper `bpf_skb_*` 族 | tc legacy:`cls_bpf`/`act_bpf`;tcx:`BPF_LINK_CREATE` + `BPF_TCX_INGRESS/EGRESS` → `tcx_link_attach()`(`kernel/bpf/tcx.c:310`)/`tcx_prog_attach()`(`:10`);netkit:`netkit_link_attach()`(`drivers/net/netkit.c:1000`)/`netkit_prog_attach()`(`:745`) | `cls_bpf_classify()`(`net/sched/cls_bpf.c:81`)、`tcf_bpf_act()`(`net/sched/act_bpf.c:35`),`bpf_prog_run_data_pointers()`;tcx 链由 `sch_handle_ingress/egress()` 遍历 `bpf_mprog_entry` | [net/12](../net/12-net-sched.md) |
| `SK_SKB` / `SK_MSG` | `sk_skb_verifier_ops`(`:11732`)/`sk_msg_verifier_ops`(`:11742`),ctx `__sk_buff` / `struct sk_msg` | sockmap:`BPF_MAP_UPDATE_ELEM` 写 fd;程序经 `BPF_PROG_ATTACH` 或 `BPF_LINK_CREATE`(`sock_map_link_create()`,`net/core/sock_map.c:1881`,`BPF_LINK_TYPE_SOCKMAP`) | `sk_psock_msg_verdict()`(`net/core/skmsg.c:920`)等 `sk_psock_*` 路径,`bpf_prog_run_pin_on_cpu()` | `Documentation/bpf/map_sockmap.rst` |
| `FLOW_DISSECTOR` | `flow_dissector_verifier_ops`(`:11752`),ctx `struct __sk_buff`( narrowed:只允许读 header 字段) | netns:`netns_bpf_prog_attach()`(`kernel/bpf/net_namespace.c:291`)或 `netns_bpf_link_create()`(`:471`) | `bpf_flow_dissect()`(`net/core/flow_dissector.c:1004`)← `__skb_flow_dissect()`,`bpf_prog_run_pin_on_cpu()` | [net/03](../net/03-net-tx-rx.md)、[net/01](../net/01-net-skbuff.md) |
| `SK_LOOKUP` | `sk_lookup_verifier_ops`(`:12304`),ctx `struct bpf_sk_lookup` | netns(同上) | `bpf_sk_lookup_run_v4()`/`bpf_sk_lookup_run_v6()`(`include/linux/filter.h:1795`/`:1832`),由 `__inet_lookup_listener()`、UDP 查找调用;程序用 `bpf_sk_lookup_assign()` 选 sk | [net/09](../net/09-net-tcp.md)、[net/11](../net/11-net-udp.md) |
| `LWT_IN` / `LWT_OUT` / `LWT_XMIT` / `LWT_SEG6LOCAL` | `lwt_in_verifier_ops`(`:11665`)等,ctx `__sk_buff`;helper 集合 `lwt_in_func_proto()`(`:9129`)/`lwt_out_func_proto()`(`:9102`)/`lwt_xmit_func_proto()`(`:9140`)/`lwt_seg6local_func_proto()`(`:9179`) | 路由 encap 元数据:`ip route ... encap bpf prog_fd N` | `bpf_input()`(`net/core/lwt_bpf.c:150`)/`bpf_output()`(`:188`)/`bpf_xmit()`(`:169`)→ `bpf_prog_run_save_cb()` | 源码 |
| `NETFILTER` | `netfilter_verifier_ops`(`net/netfilter/nf_bpf_link.c:329`),ctx `struct bpf_nf_ctx` | `BPF_LINK_CREATE` + `netfilter{pf,hooknum,priority,flags}` → `bpf_nf_link_attach()`(`:210`) | `nf_hook_run_bpf()`(`:11`)→ `bpf_prog_run_pin_on_cpu(prog, &ctx)` | [net/13](../net/13-net-netfilter.md) |
| `XDP` | `xdp_verifier_ops`(`:11643`),ctx `xdp_md` | `BPF_LINK_CREATE` → `bpf_xdp_link_attach()`(`net/core/dev.c:10859`) | `bpf_prog_run_xdp()`(`include/net/xdp.h:694`) | [net/14](../net/14-net-xdp.md) |

### 3.2 verifier 侧的三个回调

每个网络类型的 `bpf_verifier_ops` 都遵循同一套模式:

```c
/* net/core/filter.c:11630 */
const struct bpf_verifier_ops tc_cls_act_verifier_ops = {
	.get_func_proto		= tc_cls_act_func_proto,          /* :8756 */
	.is_valid_access	= tc_cls_act_is_valid_access,      /* :9568 */
	.convert_ctx_access	= tc_cls_act_convert_ctx_access,  /* :10716 */
};
```

**(1) `is_valid_access(off, size, type, prog, info)`** 决定 `ctx + off` 处能否读/写、以何种宽度:例如 `sk_filter_is_valid_access()`(`:9263`)只允许写 `cb[0..4]`(`__sk_buff.cb`),`bpf_skb_is_valid_access()`(`:9197`)是所有 `__sk_buff` 类型的通用实现,`data`/`data_meta`/`data_end` 只能读且必须是 4 字节,`tc_cls_act_is_valid_access()` 才放开 `mark`/`priority` 的写。verifier 把放行的 `ctx` 访问交给 `convert_ctx_access()` 展开——**所以用户态程序里从来没有真正的"读 `ctx->len`"指令,它们在校验期就被替换了**。

**(2) `convert_ctx_access(type, si, insn_buf, prog, target_size)`** 把 `si`(对 `__sk_buff` 字段的访问)翻译成对 `struct sk_buff` 的真实访问:

```c
/* net/core/filter.c:10174(bpf_convert_ctx_access),节选 */
case offsetof(struct __sk_buff, len):
	*insn++ = BPF_LDX_MEM(BPF_W, si->dst_reg, si->src_reg,
			      bpf_target_off(struct sk_buff, len, 4, target_size));
	break;
case offsetof(struct __sk_buff, mark):                      /* :10234 */
	if (type == BPF_WRITE)
		*insn++ = BPF_EMIT_STORE(BPF_W, si, bpf_target_off(struct sk_buff, mark, 4, target_size));
	else
		*insn++ = BPF_LDX_MEM(BPF_W, si->dst_reg, si->src_reg, bpf_target_off(struct sk_buff, mark, 4, target_size));
	break;
```

大多数字段是直接 load/store;少数需要 helper(`data`/`data_end` 的可写形式 → `bpf_skb_load_bytes()` 系列,`bpf_convert_ctx_access` 对 `bpf_skb_load_helper_*` 用 `BPF_EMIT_CALL`)。`bpf_target_off()` 顺带把"目标结构体里该字段的真实大小"记到 `target_size`,供 32 位/64 位差异的编译目标做兼容。`xdp_convert_ctx_access()`(`:10740`)、`sock_addr_convert_ctx_access()`(`:10864`)、`sk_msg_convert_ctx_access()`(`:11477`)、`sk_lookup_convert_ctx_access()`(`:12203`)、`sk_reuseport_convert_ctx_access()`(`:12043`)同理。verifier 调用点在 `bpf_convert_ctx_accesses()`(`kernel/bpf/fixups.c:810`)。

**(3) `get_func_proto(func_id, prog)`** 按"基础集合 → 类型集合"分层:所有网络类型先到 `bpf_sk_base_func_proto()`(`:98`,时钟、随机数、`bpf_tail_call`、`bpf_sk_fullsock()`、`bpf_tcp_sock()`、`bpf_get_listener_sock()`、`bpf_skc_to_*()` 等),再叠加各自的 helper:

| 类型 | func_proto | 特有 helper 示例 |
| ---- | ---------- | ---------------- |
| `SOCKET_FILTER` | `sk_filter_func_proto()`(`:8683`) | 只读 skb 字节:`bpf_skb_load_bytes()`(`:1781`) |
| `SCHED_CLS/ACT` | `tc_cls_act_func_proto()`(`:8756`) | 改包:`bpf_skb_store_bytes()`(`:1737`)、`bpf_skb_adjust_room()`(`:3952`)、`bpf_skb_pull_data()`(`:1897`)、`bpf_skb_change_head/tail/proto`、`bpf_lwt_push_encap()`、`bpf_redirect()`(`:2592`) |
| `CGROUP_SKB` | `cg_skb_func_proto()`(`:8707`) | 只读 + `bpf_skb_under_cgroup()`、`bpf_get_local_storage()` |
| `SK_SKB` / `SK_MSG` | `sk_skb_func_proto()`(`:9050`)/`sk_msg_func_proto()`(`:9016`) | `bpf_sk_redirect_map/hash()`、`bpf_msg_redirect_map/hash()`、`bpf_msg_apply_bytes()` |
| `SK_LOOKUP` | `sk_lookup_func_proto()`(`:12143`) | `bpf_sk_lookup_assign()`(BPF_FUNC_sk_assign,选定 socket)、`bpf_sk_release()`(BPF_FUNC_sk_release)、`bpf_perf_event_output()` |
| `SK_REUSEPORT` | `sk_reuseport_func_proto()`(`:11956`) | `bpf_skb_load_bytes_relative()`(`:11940`)、`bpf_get_current_ancestor_cgroup_id()` |
| `FLOW_DISSECTOR` | `flow_dissector_func_proto()`(`:9091`) | `bpf_flow_dissector_load_bytes()`(`:1816`) |
| `LWT_*` | `lwt_*_func_proto()` | `bpf_lwt_seg6_*`、`bpf_lwt_push_encap()`、`bpf_redirect` |
| `XDP` | `xdp_func_proto()`(`:8893`) | 见 [net/14](../net/14-net-xdp.md) |

### 3.3 运行时的几个统一约定

- **`cb[]` 的归属**:`__sk_buff.cb[]` 是"调用者私有区",tc/lwt 等类型**拥有** `cb`,直接 `bpf_prog_run_clear_cb()`(`include/linux/filter.h:1085`)清零;`SOCKET_FILTER` 的调用者可能自己在用 `cb`,于是 `bpf_prog_run_save_cb()`(`:1074`)在 `prog->cb_access` 时先保存、清零,运行完再恢复——程序永远拿不到调用者的 `cb` 内容。
- **`bpf_net_context`**:`bpf_redirect()` 等 helper 把结果存在每任务的 `struct bpf_net_context` 中而不是 per-CPU 变量(这样可抢占上下文也安全,也不用 `migrate_disable()`)。NAPI 轮询(`net/core/dev.c:4590`)、netkit 的 `netkit_xmit()`(`drivers/net/netkit.c:92`;`bpf_net_ctx_set/clear` 在 `:102/142`)、lwt 等入口都先 `bpf_net_ctx_set(&ctx)`,结束 `bpf_net_ctx_clear()`;没有上下文时 `bpf_redirect()` 会失败。
- **`bpf_prog_run_pin_on_cpu()`**(`:797`):skmsg、netfilter、flow dissector、sk_lookup 在可抢占上下文用 `migrate_disable()` 钉住 CPU,因为 `bpf_redirect`/per-CPU map 等依赖 CPU 号。
- **多程序链**:tcx/netkit(`bpf_mprog`)、netns(`run_array`)、cgroup —— 都是 `bpf_prog_array` + `bpf_prog_run_array_*()`,每项可带 `bpf_cookie`。

### 3.4 `BPF_PROG_TEST_RUN`:`bpf_prog_test_run_skb()`

`net/bpf/test_run.c:1035`。让用户态在没有流量、没有特权的情况下验证 skb 程序:

```text
bpf_prog_test_run_skb(prog, kattr, uattr)
 ├─ 校验 prog 类型(SOCKET_FILTER / SCHED_CLS / SCHED_ACT / CGROUP_SKB / LWT / FLOW_DISSECTOR ...)
 ├─ ctx = bpf_ctx_init(kattr, sizeof(struct __sk_buff))        :854,拷入用户给的 __sk_buff
 │     校验 data_end ≤ data_size_in、data/data_meta 必须为 0
 ├─ data = bpf_test_init(kattr, linear_sz, ..., headroom, tailroom)   :663,分配并填入包内容
 ├─ 按 prog 类型设置 headroom(SCHED_CLS/ACT 需要,以模拟 skb_reserve)
 ├─ alloc_skb → __skb_put(skb, linear_sz);超过一页的部分用 nr_frags 追加
 ├─ convert___skb_to_skb(skb, ctx)                              :925,先校验 __sk_buff 中不允许设置的字段全为 0,再把 mark/priority/tstamp/wire_len/gso_segs 等填进真实 skb
 │     (SK_LOOKUP 类型还要准备 net/sock 等对象)
 ├─ ret = bpf_test_run(prog, skb, repeat, &retval, &duration, false)   :388,repeat 次运行并计时
 ├─ bpf_test_finish(kattr, uattr, skb->data, skb_shinfo(skb), skb->len, ...)   :436,回写数据/上下文/retval/duration
 ├─ bpf_ctx_finish(kattr, uattr, ctx, ...)                      :885,回写修改后的 __sk_buff
 └─ kfree_skb(skb)
```

`bpf_test_run()` 对 `repeat > 1` 用 `struct bpf_test_timer`(`:31`,`bpf_test_timer_enter/continue/leave`)控制单次运行的最长时间,防止死循环拖住系统调用;`BPF_F_TEST_XDP_LIVE_FRAMES` 是 XDP 专有的扩展(见 [net/14 §3.9](../net/14-net-xdp.md))。其他类型:`bpf_prog_test_run_flow_dissector()`(`:1516`)、`bpf_prog_test_run_sk_lookup()`(`:1585`)、`bpf_prog_test_run_tracing()`(`:685`)、`bpf_prog_test_run_raw_tp()`(`:782`)、`bpf_prog_test_run_syscall()`(`:1684`)、`bpf_prog_test_run_nf()`(`:1782`)。

## 4. 关键代码走读

### 4.1 `sk_filter_trim_cap()`:`SOCKET_FILTER` 的运行与 `cb` 保护

`net/core/filter.c:137`,完整代码与说明见 [net/14 §3.10](../net/14-net-xdp.md)。顺序值得记住:cgroup ingress(`BPF_CGROUP_RUN_PROG_INET_INGRESS`,见 [08](./08-ebpf-cgroup-lsm.md))→ `security_sock_rcv_skb()`(LSM,可被 BPF LSM 程序接管,见 [08](./08-ebpf-cgroup-lsm.md))→ `rcu_dereference(sk->sk_filter)` → `skb->sk = sk` → `bpf_prog_run_save_cb(filter->prog, skb)` → `pskb_trim(skb, max(cap, pkt_len))`,返回 0 即丢包。

### 4.2 tcx:`tcx_link_attach()` 与 `bpf_mprog`

`kernel/bpf/tcx.c:310`。tcx 把 `SCHED_CLS` 程序直接挂在 netdev 的 ingress/egress 上(不经 qdisc),支持多条程序组成链、每条带 flags:

```text
tcx_link_attach(attr, prog)
 ├─ dev = __dev_get_by_index(net, attr->link_create.target_ifindex)
 ├─ tcx_link_init(tcx, &link_primer, attr, dev, prog)      :298,bpf_link_init(BPF_LINK_TYPE_TCX) + bpf_link_prime
 ├─ tcx_link_prog_attach(&tcx->link, attr->link_create.flags, attr->link_create.tcx.relative_fd, ...)
 │      → bpf_mprog_attach(entry, ..., relative_fd, flags)   kernel/bpf/mprog.c:225:按 relative_fd(锚点程序)与
 │        BPF_F_LINK/BPF_F_BEFORE/BPF_F_AFTER/BPF_F_ID/BPF_F_REPLACE 决定插入或替换的位置
 ├─ 以 RCU 替换 dev->tcx_ingress / dev->tcx_egress 上的 bpf_mprog_entry
 └─ bpf_link_settle(&link_primer)
```

数据面在 `sch_handle_ingress()`/`sch_handle_egress()`(`net/core/dev.c:4579`/`:4643`,`CONFIG_NET_XGRESS`,见 [net/12 §3](../net/12-net-sched.md)):`tcx_run(entry, skb, needs_mac)`(`net/core/dev.c:4558`)先 `__skb_push(skb, skb->mac_len)` 让程序看到 L2 头,`bpf_mprog_foreach_prog` 遍历链上每条程序,`bpf_compute_data_pointers()` + `bpf_prog_run(prog, skb)`;**返回 `TCX_NEXT` 则继续下一条,其他任何值终止链**并经 `tcx_action_code()` 归一化:`TC_ACT_REDIRECT` 走 `skb_do_redirect()`,`TC_ACT_SHOT` 丢包,`TC_ACT_STOLEN/QUEUED/TRAP/CONSUMED` 消费 skb,`TC_ACT_UNSPEC`/`TC_ACT_OK` 则继续走普通 tc 链。整个过程中用 `bpf_net_ctx_set()` 提供重定向上下文。`tcx_prog_query()`(`:122`)通过 `BPF_PROG_QUERY` 枚举链。netkit(`drivers/net/netkit.c`)是同一套 `bpf_mprog` 在虚拟设备上的实例,`BPF_LINK_TYPE_NETKIT`。

### 4.3 `nf_hook_run_bpf()`:netfilter 钩子

`net/netfilter/nf_bpf_link.c:11`。`struct bpf_nf_ctx{state, skb}` 作为 ctx;程序返回 `NF_DROP/ACCEPT/STOLEN/QUEUE/REPEAT` 之一。`bpf_nf_link_attach()`(`:210`)把 `link->hook_ops`(`hook = nf_hook_run_bpf`、`hook_ops_type = NF_HOOK_OP_BPF`、`pf`/`hooknum`/`priority`)用 `nf_register_net_hook()` 注册到 netns;`BPF_F_NETFILTER_IP_DEFRAG` 要求先重组分片。与 nftables/iptables 的关系见 [net/13](../net/13-net-netfilter.md)。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_NET` | 启用 `SOCKET_FILTER`、`SCHED_CLS/ACT`、`XDP`、`LWT_*`、`SOCK_OPS`、`SK_SKB`、`SK_MSG`、`FLOW_DISSECTOR` 程序类型(`include/linux/bpf_types.h:4-37`) |
| `CONFIG_INET` | 启用 `SK_REUSEPORT`、`SK_LOOKUP` 程序类型(`include/linux/bpf_types.h:63-67`) |
| `CONFIG_CGROUP_BPF` | 启用 `CGROUP_SKB`/`CGROUP_SOCK`/`CGROUP_SOCK_ADDR` 程序类型,见 [08](./08-ebpf-cgroup-lsm.md) |
| `CONFIG_NET_CLS_BPF` / `CONFIG_NET_ACT_BPF`(`net/sched/Kconfig:562/841`) | tc 的 `cls_bpf`/`act_bpf`;tcx 依赖 `NET_CLS_BPF` |
| `CONFIG_NETKIT`(`drivers/net/Kconfig:463`) | netkit 设备与 `BPF_LINK_TYPE_NETKIT` |
| `CONFIG_BPF_STREAM_PARSER`(`net/Kconfig:360`) | `SK_MSG`/sockmap 的消息解析器 |
| `CONFIG_NETFILTER_BPF_LINK` | `NETFILTER` 程序类型与 `nf_bpf_link.o` |
| `CONFIG_LWTUNNEL_BPF`(`net/Kconfig:452`) | `LWT_*` 程序类型(依赖 `LWTUNNEL`) |
| `CONFIG_BPF_JIT` | tcx/netkit 程序可用 JIT;非必须 |

### 5.1 sysctl

| sysctl | 作用 |
| ------ | ---- |
| `net.core.bpf_jit_*` | 见 [05](./05-ebpf-runtime.md) |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):`is_valid_access`/`convert_ctx_access`/`get_func_proto` 的通用机制;`bpf_convert_ctx_accesses()` 的调用时机。
- **系统调用**([03](./03-ebpf-syscall.md)):`link_create()` 对 `SCHED_CLS`/`XDP`/`NETFILTER`/`FLOW_DISSECTOR`/`SK_LOOKUP`/`SK_MSG`/`SK_SKB` 的分发;`BPF_PROG_TEST_RUN`。
- **运行时**([05](./05-ebpf-runtime.md)):`bpf_prog_run_*()` 族、`BPF_DISPATCHER_FUNC(xdp)`。
- **map**([04](./04-ebpf-maps.md)):`SOCKMAP`/`SOCKHASH`、`REUSEPORT_SOCKARRAY`、`DEVMAP`/`CPUMAP`/`XSKMAP`。
- **网络子系统**:[net/03](../net/03-net-tx-rx.md)(NAPI/GRO)、[net/12](../net/12-net-sched.md)(tc)、[net/13](../net/13-net-netfilter.md)、[net/14](../net/14-net-xdp.md)、[net/04](../net/04-net-socket.md)、[net/09](../net/09-net-tcp.md)、[net/11](../net/11-net-udp.md)。

## 7. 参考资料

- `Documentation/bpf/prog_flow_dissector.rst`、`prog_sk_lookup.rst`、`map_sockmap.rst`、`redirect.rst`。
- `Documentation/networking/filter.rst`:经典 socket filter(cBPF)与 `SO_ATTACH_FILTER` 的说明。
- `include/linux/skbuff.h`:`sk_buff` 字段注释,是 `__sk_buff` 转换的目标。

## 7.1 名词对照(与旧文档/旧内核的差异)

| 旧名称 | v7.3.9 | 说明 |
| ------ | ------ | ---- |
| `BPF_PROG_RUN(prog, ctx)` 宏 | `bpf_prog_run(prog, ctx)` | 见 [net/14 §3.11](../net/14-net-xdp.md) |
| per-CPU `bpf_redirect_info` | 每任务 `struct bpf_net_context` | 见 net/14 §7 的"v7.3.9 命名差异表" |
| `BPF_PROG_ATTACH` 到 tc | tcx: `BPF_LINK_CREATE` + `BPF_TCX_INGRESS/EGRESS` | 旧接口仍可用 |

## 7.2 本篇未展开的细节

- tcx 链中每程序的 `bpf_mprog_flags` 与 `TC_ACT_*` 语义的精确映射:见 `include/linux/bpf_mprog.h` 与 `net/sched/sch_generic.c` 的 `sch_handle_ingress/egress`。详见 [net/12](../net/12-net-sched.md)。
