# 03 核心收发路径:从 dev_queue_xmit 到 netif_receive_skb

> **对应源码**:`net/core/dev.c`、`net/sched/sch_generic.c`、`net/core/gro.c`、`net/core/gso.c`、`net/core/tso.c`、`net/ethernet/eth.c`
> **内核版本**:v7.3.9

## 1. 概述

L3 及以上协议栈只认识一个发送出口和一个接收入口:发送时把构好的 `sk_buff` 交给 `dev_queue_xmit()`,接收时由驱动把 `sk_buff` 交给 `netif_receive_skb()`(更常见的是先交给 `napi_gro_receive()`)。两者之间就是本文的主角 —— **协议无关的数据面主干**:发送侧要完成"选队列 → 过 tc/netfilter 钩子 → 入 qdisc → 出队 → 特性协商(GSO/校验和回退)→ 持锁调用驱动 `ndo_start_xmit`",接收侧要完成"NAPI 调度 → 软中断轮询 → GRO 聚合 → 去 VLAN/tap/ingress 钩子/rx_handler → 按 `skb->protocol` 分发到 `ip_rcv()` 等协议处理函数"。

这条主干横跨两种上下文:**进程/系统调用上下文**(`sendmsg()` 直接调用 `dev_queue_xmit()`,或驱动在中断里 `netif_rx()`)**与软中断上下文**(`NET_TX_SOFTIRQ`/`NET_RX_SOFTIRQ`)。理解它,本质上是理解内核如何在"低延迟、高吞吐、公平性与可预测性"之间取舍:NAPI 用轮询代替中断风暴,GSO/GRO 用"大包"减少每包开销,`xmit_more` 批量与 BQL/`netif_tx_stop_queue` 则在驱动与协议栈之间做流控。

```mermaid
flowchart LR
    subgraph TX[发送侧 进程上下文 / 软中断]
        A["ip_finish_output2()<br/>06-net-ip"] --> B["dev_queue_xmit()<br/>__dev_queue_xmit()"]
        B --> C{"txq->qdisc->enqueue?<br/>有队列设备"}
        C -- 是 --> D["__dev_xmit_skb()<br/>入队 / 旁路直发"]
        D --> E["qdisc_run() → __qdisc_run()<br/>sch_direct_xmit()"]
        C -- 否 --> F["validate_xmit_skb()"]
        E --> F
        F --> G["skb_gso_segment()<br/>软件分段(必要时)"]
        G --> H["dev_hard_start_xmit()<br/>xmit_one() → ndo_start_xmit"]
        H -. NETDEV_TX_BUSY .-> D
    end
    subgraph RX[接收侧 硬中断 → 软中断]
        S["网卡中断<br/>napi_schedule_irqoff()"] --> T["NET_RX_SOFTIRQ<br/>net_rx_action()"]
        T --> U["napi->poll()<br/>驱动:eth_type_trans()"]
        U --> V["napi_gro_receive()<br/>dev_gro_receive()"]
        V -- GRO_NORMAL / flush --> W["gro_normal_list()<br/>netif_receive_skb_list_internal()"]
        W --> X["__netif_receive_skb_core()<br/>tap / ingress / rx_handler / ptype"]
        X --> Y["ip_rcv() / ipv6_rcv()<br/>06-net-ip"]
        R["netif_rx()<br/>(非 NAPI 驱动 / loopback)"] --> Q["enqueue_to_backlog()<br/>sd->input_pkt_queue"]
        Q --> P["process_backlog()"] --> X
    end
```

本文按"数据结构 → 发送流程 → 分段卸载(GSO/TSO)→ 接收流程 → 协议分发 → backlog/RPS"的顺序展开。sk_buff 本身(01)、`net_device` 对象与 NAPI 注册(02)、qdisc 对象模型(12)、netfilter 钩子语义(13)只在必要时引用,不展开。

## 2. 关键数据结构

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct net_device` | 发送热路径字段集中在 `net_device_read_tx` 缓存行组:`_tx`、`real_num_tx_queues`、`gso_max_size`/`gso_ipv4_max_size`、`gso_max_segs`、`num_tc`/`tc_to_txq[]`、`xps_maps[]`、`features`、`hw_features`、`vlan_features`、`hw_enc_features`、`mpls_features`、`gso_partial_features`、`header_ops`、`lltx`、`priv_flags`;接收侧有 `rx_handler`、`ptype_all`、`ptype_specific`、`gro_max_size`、`xdp_prog`;另有 `qdisc`(根 qdisc)、`tx_queue_len`、`watchdog_timer` | `include/linux/netdevice.h:2163` |
| `struct netdev_queue` | 一个硬件发送队列:`qdisc`(当前生效的 qdisc)、`qdisc_sleeping`(链路 down 时保存的 qdisc)、`_xmit_lock`、`xmit_lock_owner`、`trans_start`、`state`、`dql`(BQL)、`tx_maxrate` | `include/linux/netdevice.h:680` |
| `enum netdev_queue_state_t` | 队列状态位:`__QUEUE_STATE_DRV_XOFF`(驱动停队列)、`__QUEUE_STATE_STACK_XOFF`(BQL 停队列)、`__QUEUE_STATE_FROZEN`(`netif_tx_lock()` 冻结);组合掩码 `QUEUE_STATE_ANY_XOFF_OR_FROZEN` 等 | `include/linux/netdevice.h:654` |
| `struct Qdisc` | `enqueue`/`dequeue`/`flags`/`dev_queue`;运行时字段:`gso_skb`(被重排队的包)、`skb_bad_txq`(批量出队时队列号不一致、暂放的包)、`next_sched`(挂在 `softnet_data.output_queue` 上)、`q`、`state`、`running`、`qstats`;无锁 qdisc 用 `seqlock`、`defer_list`+`defer_count`(llist 批量入队) | `include/net/sch_generic.h:69` |
| `__QDISC_STATE_{SCHED,MISSED,DEACTIVATED,DRAINING}` | qdisc 状态位:`SCHED` 已挂到 `output_queue`;`MISSED` 表示运行期间又有包入队/被唤醒,需要在 `qdisc_run_end()` 时重新调度 | `include/net/sch_generic.h:41` |
| `TCQ_F_*` 标志 | `TCQ_F_NOLOCK`(无锁 qdisc,7.3.9 中只有 `pfifo_fast` 使用)、`TCQ_F_CAN_BYPASS`(空队列时允许直发)、`TCQ_F_ONETXQUEUE`(所有包同属 `q->dev_queue`,可批量出队)、`TCQ_F_CPUSTATS`(per-CPU 统计)、`TCQ_F_BUILTIN` | `include/net/sch_generic.h:69` |
| `struct qdisc_skb_cb` | 复用 `skb->cb`:`pkt_len`/`pkt_segs`(按线上字节计,含 GSO 段头)供 qdisc 限长,`data[]` 为 qdisc 私有区 | `include/net/sch_generic.h:455` |
| `struct netdev_xmit` | 发送路径的每 CPU(或 RT 下每任务)小状态:`recursion`(`XMIT_RECURSION_LIMIT`=8)、`more`(`xmit_more`)、`skip_txqueue` | `include/linux/netdevice_xmit.h:11` |
| `struct softnet_data` | 每 CPU 收发中枢:`poll_list`(待轮询 NAPI)、`input_pkt_queue`/`process_queue`(backlog)、`output_queue`/`output_queue_tailp`(待运行 qdisc)、`completion_queue`(待释放 skb)、`xmit`、`backlog`(backlog 专用 NAPI)、RPS 相关 `rps_ipi_list`/`csd`/`input_queue_head`/`input_queue_tail`、统计 `processed`/`time_squeeze`/`received_rps` | `include/linux/netdevice.h:3625` |
| `struct napi_struct` | `state`、`poll_list`、`weight`、`poll`、`list_owner`、`dev`、`skb`(frags 复用,`napi_gro_frags()` 的线性头)、`gro`(`struct gro_node`)、`timer`(延迟中断/GRO flush)、`defer_hard_irqs_count`、`thread`(线程化 NAPI) | `include/linux/netdevice.h:383` |
| `NAPI_STATE_*` | `SCHED`(已调度)、`MISSED`(轮询期间又被调度)、`DISABLE`、`NPSVC`、`LISTED`、`IN_BUSY_POLL`、`PREFER_BUSY_POLL`、`THREADED`、`SCHED_THREADED` 等 | `include/linux/netdevice.h:423` |
| `struct gro_node` / `struct gro_list` / `GRO_HASH_BUCKETS` | 每个 NAPI 的 GRO 状态:`hash[8]`(按 flow hash 分桶,每桶一条按年龄排序的链表 + `count`)、`bitmask`(非空桶位图)、`rx_list`/`rx_count`(GRO_NORMAL 批量上送链表) | `include/linux/netdevice.h:360`、`include/linux/netdevice.h:341`、`include/linux/netdevice.h:350` |
| `struct napi_gro_cb` | 复用 `skb->cb` 的 GRO 控制块:`frag0`/`frag0_len`(首 frag 直接访问)、`data_offset`(`skb_gro_offset`)、`flush`、`count`、`same_flow`、`csum`/`csum_valid`/`csum_cnt`、`free`、`age`、`last`、`encap_mark`、`network_offsets[]`、`is_flist` | `include/net/gro.h:17` |
| `enum gro_result` | `GRO_MERGED`、`GRO_MERGED_FREE`、`GRO_HELD`、`GRO_NORMAL`、`GRO_CONSUMED` | `include/linux/netdevice.h:455` |
| `struct packet_type` | 协议处理器:`type`、`func`、`list_func`(批量版,`ip_list_rcv`)、`dev`、`af_packet_net`、`af_packet_priv`/`id_match`(抓包回环过滤)、`ignore_outgoing` | `include/linux/netdevice.h:3028` |
| `struct offload_callbacks` / `struct packet_offload` | 卸载回调三元组 `gso_segment`/`gro_receive`/`gro_complete`,按 `type`(EtherType 或 IP proto)挂在 `net_hotdata.offload_base` | `include/linux/netdevice.h:3047`、`include/linux/netdevice.h:3055` |
| `struct net_hotdata` | 只读热数据集合(独立缓存行):`offload_base`、`gro_normal_batch`、`netdev_budget`/`netdev_budget_usecs`、`tstamp_prequeue`、`max_backlog`、`qdisc_max_burst`、`dev_tx_weight`/`dev_rx_weight`、`rps_sock_flow_table`、`rps_cpu_mask` | `include/net/hotdata.h:20` |
| `struct skb_gso_cb` | GSO 分段期间的状态:`mac_offset`、`encap_level`、`csum`、`csum_start`、`recursion_counter`;位于 `skb->cb` 末尾(`SKB_GSO_CB_OFFSET`),与 `qdisc_skb_cb` 共存 | `include/net/gso.h:15` |
| `struct tso_t` | 驱动侧 TSO 游标:`next_frag_idx`、`size`、`data`、`ip_id`、`tlen`、`ipv6`、`tcp_seq` | `include/net/tso.h:10` |
| `struct header_ops` | L2 头操作:`create`、`parse`、`cache`/`cache_update`(邻居 `hh_cache` 模板)、`validate`、`parse_protocol` | `include/linux/netdevice.h:312` |

几个字段的细节:

- **`netdev_queue.state` 的三类"停"**:`DRV_XOFF` 由驱动调用 `netif_tx_stop_queue()` 置位,表示描述符/内存不足;`STACK_XOFF` 由 BQL(`netdev_tx_sent_queue()`)置位,表示协议栈已排队字节超过 `dql.limit`;`FROZEN` 由 `netif_tx_lock()` 置位,用于在修改队列配置时冻结发送。`netif_xmit_stopped()` 只看两个 XOFF,`netif_xmit_frozen_or_stopped()` 三者都看 —— `sch_direct_xmit()` 用后者,而 `dev_hard_start_xmit()` 的批量循环用 `netif_tx_queue_stopped()` 只看 `DRV_XOFF`。
- **`xmit_lock_owner`**:`__netif_tx_lock()` 记录持有 `_xmit_lock` 的 CPU,`__dev_queue_xmit()` 用 `netif_tx_owned()` 发现"同一个 CPU 在递归发送"(虚拟设备死循环),此时不能自旋等待,否则自己锁死自己。
- **`lltx`**:`NETIF_F_LLTX`,驱动承诺自己的 `ndo_start_xmit` 内部有锁,核心层用 `HARD_TX_LOCK()` 时只做 sparse 标注(`__netif_tx_acquire()`),不真正加锁。
- **`Qdisc.defer_list`**:7.3.9 把"多个 CPU 同时向同一个带锁 qdisc 入队"改成 lock-free llist 批处理 —— 第一个把 `defer_list` 从空变非空的 CPU 负责 `llist_del_all()` 后在 `root_lock` 下批量 `enqueue` 并运行 qdisc,其余 CPU 只需 `llist_add` 就返回。`qdisc_max_burst` 限制链表长度,`__netif_schedule()` 看到 `defer_list` 非空就不再重复调度。

## 3. 核心流程

### 3.1 发送侧:`dev_queue_xmit()` 的六个阶段

`dev_queue_xmit()`(`include/linux/netdevice.h:3476`)是 `__dev_queue_xmit(skb, NULL)` 的内联包装;`dev_queue_xmit_accel()`(`include/linux/netdevice.h:3481`)多一个 `sb_dev`(L2 转发卸载场景下的 subordinate 设备,XPS 用它查表)。`net/core/dev.c:4885(__dev_queue_xmit)` 可以拆成六步:

1. **头部与时间戳**:`skb_reset_mac_header()` 固定 L2 头位置;若 socket 请求了 `SKBTX_SCHED_TSTAMP`(或 BPF 时间戳),立即 `__skb_tstamp_tx(..., SCM_TSTAMP_SCHED)` 报告"进入调度器"时刻 —— 这是软件 TX 时间戳的第一个点,真正的"已发送"时间戳由驱动在完成时调用 `skb_tstamp_tx()`(`net/core/skbuff.c:5830`)报告。
2. **`qdisc_pkt_len_segs_init()`**(`net/core/dev.c:4201`):把 `skb->len`、`gso_segs` 记入 `qdisc_skb_cb`,并把每个 GSO 段重复的 L2/L3/L4 头长累加到 `pkt_len` —— qdisc 看到的是"线上的字节数",而不是一个 64KB 大包。对 `SKB_GSO_DODGY`(来自用户态/虚拟机的不信任 GSO 信息)会重算 `gso_segs`,拒绝超限值。
3. **关闭 BH 并进入 RCU**:`rcu_read_lock_bh()`;`skb_update_prio()`(`net/core/dev.c:4412`)在 `CONFIG_CGROUP_NET_PRIO` 下按 cgroup 优先级补 `skb->priority`。
4. **tc / netfilter egress**(`CONFIG_NET_EGRESS`,由 `NET_XGRESS`/`NETFILTER_EGRESS` 选中):顺序是 `nf_hook_egress()`(`include/linux/netfilter_netdev.h:86`)→ `sch_handle_egress()`(`net/core/dev.c:4643`,先 tcx BPF 链 `tcx_run()`,再 clsact 的 `tc_run()`)。`nf_skip_egress(skb, true)` 包住 `sch_handle_egress()`,是为了让被 `TC_ACT_REDIRECT` 转发到 tunnel 设备的包在下一跳 `__dev_queue_xmit()` 时 netfilter 仍然生效。`act_skbedit` 用 `SKBEDIT_F_QUEUE_MAPPING` 改了队列号时会 `netdev_xmit_skip_txqueue(true)`(`net/sched/act_skbedit.c:76`),这里据此决定是用 `netdev_tx_queue_mapping()` 尊重 skb 的 `queue_mapping`,还是后面重新选队列。
5. **释放/固定路由缓存**:`IFF_XMIT_DST_RELEASE` 设备不需要 `skb->_skb_refdst`,`skb_dst_drop()` 趁热释放;否则 `skb_dst_force()`。
6. **选队列、分流**:`netdev_core_pick_tx()` 选出 `txq`,然后看 `txq->qdisc->enqueue` 是否为 `NULL` —— 是则说明设备**无队列**(`noqueue_qdisc`,见 3.3),直接 `validate_xmit_skb()` + `HARD_TX_LOCK` + `dev_hard_start_xmit()`;否则进入 `__dev_xmit_skb()`。

**选队列:`netdev_core_pick_tx()`**(`net/core/dev.c:4836`)。`real_num_tx_queues == 1` 时直接用队列 0;否则:

- 驱动实现了 `ndo_select_queue` 就交给驱动(例如根据硬件 RSS 表、`skb_get_hash()` 或自定义策略);
- 否则 `netdev_pick_tx()`(`net/core/dev.c:4810`),优先级为:① `sk_tx_queue_get()`(`net/core/dev.c:4784`)—— socket 上次缓存的 `sk_tx_queue_mapping`,带 `txq_reselection_ms` 老化机制;② `get_xps_queue()`(`net/core/dev.c:4735`)—— XPS,先按接收队列(`XPS_RXQS`,`sk_rx_queue_get()`)再按发送 CPU(`XPS_CPUS`,`skb->sender_cpu`)查表,表项可以是单队列也可以是一组队列再用 `skb_get_hash()` 取模;③ `skb_tx_hash()`(`net/core/dev.c:3571`)—— 有 `num_tc` 时先按 `skb->priority` 映射到 traffic class 对应的队列区间,记录了接收队列(`skb_rx_queue_recorded()`)就按接收队列号,否则 `reciprocal_scale(skb_get_hash(), qcount)`。选中后若 socket 是完整 socket 且有 dst 缓存,`sk_tx_queue_set()` 记住该队列。
- 结果经 `netdev_cap_txqueue()` 夹到 `real_num_tx_queues` 内,`skb_set_queue_mapping()` 写回 skb,`netdev_get_tx_queue()` 得到 `netdev_queue`。

### 3.2 `__dev_xmit_skb()`:入队、旁路与批量

`net/core/dev.c:4286(__dev_xmit_skb)` 是带队列设备的主路径,`qdisc_calculate_pkt_len()`(`include/net/sch_generic.h:939`)先按 `stab`(速率表)换算 `pkt_len`,然后分两路:

**无锁 qdisc(`TCQ_F_NOLOCK`,如 `pfifo_fast`)**:

- **旁路直发(fast path)**:同时满足 `TCQ_F_CAN_BYPASS`、`nolock_qdisc_is_empty(q)`、`qdisc_run_begin(q)`(对 `q->seqlock` `spin_trylock`)时,不做 `enqueue`/`dequeue`,直接 `sch_direct_xmit(skb, q, dev, txq, NULL, true)`;若直发后队列非空(其他 CPU 入队了)再 `__qdisc_run()` 清空。这就是"空队列、单包、无竞争"的零排队路径。
- 否则 `dev_qdisc_enqueue()` 然后 `qdisc_run(q)`。

**带锁 qdisc**:先用 llist 把 skb 挂到 `q->defer_list`;如果之前链表非空,说明另一个 CPU 正在(或将要)处理,直接返回 `NET_XMIT_SUCCESS`。第一个 CPU 拿到 `root_lock`,摘下整条链表并逆序恢复 FIFO 顺序;若 qdisc 已 `DEACTIVATED` 则全部丢弃;若满足 `TCQ_F_CAN_BYPASS && !qdisc_qlen(q) && 链表只有一个 skb && qdisc_run_begin(q)` 则直发;否则逐个 `dev_qdisc_enqueue()`(`net/core/dev.c:4274`,调用 `q->enqueue` 并 `trace_qdisc_enqueue`),最后 `qdisc_run(q)`。

两条路最后都通过 `tcf_kfree_skb_list()` 释放 qdisc 在 `enqueue`/`dequeue` 中决定丢弃的 skb(`to_free` 链,避免 qdisc 实现自己在热路径上释放)。

### 3.3 无队列设备:`noqueue_qdisc` 与 `dev_direct_xmit()`

`attach_one_default_qdisc()`(`net/sched/sch_generic.c:1246`)在设备激活时按 `IFF_NO_QUEUE` 选 `noqueue_qdisc_ops`(`net/sched/sch_generic.c:783`)—— 它的 `init` 回调 `noqueue_init()`(`net/sched/sch_generic.c:773`)把 `enqueue` 清成 `NULL`,于是 `__dev_queue_xmit()` 的 `if (q->enqueue)` 判定为假,走"直接发送"分支:检查 `IFF_UP`、`netif_tx_owned()` 检测同 CPU 递归、`dev_xmit_recursion()`(`include/linux/netdevice.h:3697`)检测跨设备递归(上限 `XMIT_RECURSION_LIMIT`=8,典型触发是 bond/vlan/隧道互相转发成环),`validate_xmit_skb()` 之后 `HARD_TX_LOCK()` + `dev_hard_start_xmit()`。loopback、tunnel、veth 等软件设备都是这条路。若驱动返回 `NETDEV_TX_BUSY` 且不是 GSO 列表,内核打印 `Virtual device %s asks to queue packet!` 并返回 `-ENETDOWN` —— 无队列设备不允许"忙"。

另一个完全绕过 qdisc 的入口是 `dev_direct_xmit()`(`include/linux/netdevice.h:3487`)→ `__dev_direct_xmit()`(`net/core/dev.c:5036`):要求设备 `netif_running()` 且 `netif_carrier_ok()`,`validate_xmit_skb_list()` **不允许产生分段**(分段后 `skb != orig_skb` 就丢弃),然后 `HARD_TX_LOCK` 下 `netdev_start_xmit()`。它只给"自己管理队列"的调用者使用:AF_PACKET 的 `PACKET_QDISC_BYPASS`(`net/packet/af_packet.c:286`)、AF_XDP 的 `XSK_TX` 完成路径(`net/xdp/xsk.c:1273`)、generic XDP 的 `XDP_TX`(`generic_xdp_tx()`,`net/core/dev.c:5764`)以及驱动自测。7.3.9 中**不存在** `skb->fast_xmit` 之类的字段;所谓 fast path 就是 3.2 的旁路直发与这里的 direct xmit。

### 3.4 qdisc 运行循环:`qdisc_run()` → `__qdisc_run()` → `sch_direct_xmit()`

```text
qdisc_run(q)                           include/net/pkt_sched.h:118
 ├─ qdisc_run_begin(q)                 include/net/sch_generic.h:203
 │    NOLOCK: spin_trylock(&q->seqlock),失败则置 MISSED
 │    有锁:   READ_ONCE(q->running) 须在 root_lock 下
 ├─ __qdisc_run(q)                     net/sched/sch_generic.c:479
 │    quota = net_hotdata.dev_tx_weight (64 * dev_weight_tx_bias)
 │    while (sch_direct_xmit(dequeue_skb(...)))  { quota -= packets; ... }
 ├─ qdisc_run_end(q)                   include/net/sch_generic.h:225
 │    NOLOCK: 解锁 seqlock;若 MISSED 仍置位 → __netif_schedule(q)
 │    有锁:   q->running = false,返回 to_free 链
```

- `__qdisc_run()`(`net/sched/sch_generic.c:479`)每轮调用 `qdisc_restart()`(`net/sched/sch_generic.c:457`):`dequeue_skb()` 出一个(或一串)skb,`sch_direct_xmit()` 发送;返回 `true` 表示"还可以继续",`false` 表示队列空或被驱动/backlog 节流。配额用尽时:无锁 qdisc 置 `__QDISC_STATE_MISSED`(让 `qdisc_run_end()` 重新调度),有锁 qdisc 直接 `__netif_schedule(q)` 把自己挂到 `output_queue` 尾部,让其他 qdisc 有机会运行。
- `dequeue_skb()`(`net/sched/sch_generic.c:295`)的优先级:**① `q->gso_skb`**(驱动返回 `NETDEV_TX_BUSY` 后由 `dev_requeue_skb()` 放回的包,已做过 `validate_xmit_skb`,除非带 xfrm 卸载信息;必须等 `txq` 不再 stopped 才能重发);**② `q->skb_bad_txq`**(批量出队时发现队列号不一致的包);**③ `q->dequeue(q)`**。出队后若 `TCQ_F_ONETXQUEUE`(`qdisc_may_bulk()`),`try_bulk_dequeue_skb()`(`net/sched/sch_generic.c:239`)继续出队直到 BQL 允许的字节数(`qdisc_avail_bulklimit()` = `netdev_queue_dql_avail()`)或 `budget` 用完,把多个 skb 用 `skb->next` 串成一条链表;否则 `try_bulk_dequeue_skb_slow()`(`net/sched/sch_generic.c:268`)最多串 8 个且必须同一 `txq`。
- `sch_direct_xmit()`(`net/sched/sch_generic.c:383`)是**唯一**在 qdisc 上下文调用驱动的地方(无队列设备的 `__dev_queue_xmit()` 除外)。它先释放 `root_lock`(驱动发送可能很慢,不能占着 qdisc 锁),`validate_xmit_skb_list()` 做分段/校验和回退(所以分段总是在锁外进行),`HARD_TX_LOCK()` 后检查 `netif_xmit_frozen_or_stopped(txq)` —— 停了就不发并 `qdisc_maybe_clear_missed()`(`net/sched/sch_generic.c:65`,决定是否要置 `MISSED`/`DRAINING`);`dev_hard_start_xmit()` 返回未完成的 skb 链则 `dev_requeue_skb()`(`net/sched/sch_generic.c:195`)放回 `gso_skb` 头部(**头部**而不是尾部,否则会被后面排队的包超越)并返回 `false`。
- `dev_requeue_skb()` 对无锁 qdisc 只置 `__QDISC_STATE_MISSED`(正在运行的 CPU 会在 `qdisc_run_end()` 看到),对有锁 qdisc 调 `__netif_schedule(q)`。

### 3.5 `dev_hard_start_xmit()`/`xmit_one()`:驱动入口

`net/core/dev.c:3974(dev_hard_start_xmit)` 遍历 `skb->next` 链表,对每个包调用 `xmit_one()`(`net/core/dev.c:3957`):

1. `dev_nit_active_rcu(dev)`(`net/core/dev.c:2571`,检查 netns 与设备两级 `ptype_all` 链表是否有 tap)为真则 `dev_queue_xmit_nit()`(`net/core/dev.c:2586`)克隆一份(只克隆一次,`pt_prev` 优化与接收侧相同)、`net_timestamp_set()`、`skb_reset_mac_header()`、`pkt_type = PACKET_OUTGOING`,投递给 `AF_PACKET` 的 `packet_rcv()` —— **这就是 tcpdump 看到发送包的来源**;接收方向的抓包不经过 `dev_queue_xmit_nit()`,而是 `__netif_receive_skb_core()` 遍历 `ptype_all`。
2. `netdev_start_xmit()`(`include/linux/netdevice.h:5449`)→ `__netdev_start_xmit()`(`include/linux/netdevice.h:5441`):`netdev_xmit_set_more(more)`(`include/linux/netdevice.h:5420`)把"后面还有包"写入每 CPU `softnet_data.xmit.more`(RT 下是 `current->net_xmit.more`),驱动用 `netdev_xmit_more()`(`include/linux/netdevice.h:5425`)读到它决定是否延迟通知硬件(**7.3.9 已没有 `skb->xmit_more` 字段**),然后 `ops->ndo_start_xmit(skb, dev)`;返回 `NETDEV_TX_OK` 时 `txq_trans_update()`(`include/linux/netdevice.h:4906`)为非 `lltx` 设备更新 `txq->trans_start = jiffies`(`lltx` 设备由驱动自己维护,例如通过 `netdev_tx_sent_queue()` 或 `netif_trans_update()`,否则 `dev_watchdog()` 无法判断超时)。
3. `dev_hard_start_xmit()` 根据 `dev_xmit_complete(rc)`(`include/linux/netdevice.h:144`,即 `rc < NET_XMIT_MASK`)判断驱动是否已接管 skb:`NETDEV_TX_BUSY` 表示驱动没接管,把剩余链表原样返回给调用者重排队;若成功但 `netif_tx_queue_stopped(txq)` 已置位,剩余链表以 `NETDEV_TX_BUSY` 返回 —— 这是批量发送中途被驱动停队列的情况。

### 3.6 停队列、唤醒与重新调度:状态机

```mermaid
stateDiagram-v2
    [*] --> 运行中
    运行中 --> DRV_XOFF : netif_tx_stop_queue()<br/>驱动资源不足
    运行中 --> STACK_XOFF : netdev_tx_sent_queue()<br/>BQL 排队字节 > dql.limit
    运行中 --> FROZEN : netif_tx_lock()<br/>dev_deactivate()/改队列配置
    DRV_XOFF --> 运行中 : netif_tx_wake_queue()<br/>test_and_clear_bit + __netif_schedule(q)
    STACK_XOFF --> 运行中 : netdev_tx_completed_queue()<br/>dql_avail ≥ 0 → netif_schedule_queue()
    FROZEN --> 运行中 : netif_tx_unlock()<br/>netif_schedule_queue()
    运行中 --> QDISC_已调度 : __netif_schedule(q)<br/>output_queue + NET_TX_SOFTIRQ
    QDISC_已调度 --> 运行中 : net_tx_action()<br/>clear_bit(SCHED) + qdisc_run(q)
```

- **驱动停/启**:`netif_tx_stop_queue()`(`include/linux/netdevice.h:3795`)写 `trans_start` 再原子置 `__QUEUE_STATE_DRV_XOFF`;`netif_tx_wake_queue()`(`net/core/dev.c:3491`)在 `test_and_clear_bit` 成功时 `__netif_schedule()` 该队列的 qdisc —— 唤醒的核心不是"发一个包",而是"让 qdisc 再跑一轮"。`netif_stop_queue()`/`netif_start_queue()`/`netif_wake_queue()` 是单队列设备的旧式包装(`include/linux/netdevice.h:3814`、`include/linux/netdevice.h:3756`)。
- **BQL(Byte Queue Limits)**:现代驱动在 `ndo_start_xmit` 里 `netdev_tx_sent_queue(txq, bytes)`(`include/linux/netdevice.h:3920`),完成时 `netdev_tx_completed_queue()`(`include/linux/netdevice.h:4002`);`dql_avail() < 0` 时置 `__QUEUE_STATE_STACK_XOFF`,完成回收后清除并 `netif_schedule_queue()`。qdisc 出队时的批量上限 `qdisc_avail_bulklimit()` 也来自它。
- **重新调度**:`__netif_schedule()`(`net/core/dev.c:3453`)用 `test_and_set_bit(__QDISC_STATE_SCHED)` 去重,`__netif_reschedule()`(`net/core/dev.c:3439`)把 qdisc 挂到本 CPU `softnet_data.output_queue` 尾部并 `raise_softirq_irqoff(NET_TX_SOFTIRQ)`。`net_tx_action()`(`net/core/dev.c:5913`)先清空 `completion_queue`(驱动用 `dev_kfree_skb_irq_reason()`(`net/core/dev.c:3504`)从硬中断投递的待释放 skb,经 `__napi_kfree_skb()` 放回 NAPI skb 缓存或 `skb_attempt_defer_free()` 送回分配 CPU 释放),再把 `output_queue` 整条摘下逐个 `qdisc_run(q)`(有锁 qdisc 先拿 `root_lock`);对已 `DEACTIVATED` 的无锁 qdisc 只清 `SCHED` 位。`netif_schedule_queue()`(`net/core/dev.c:3479`)是驱动与 BQL 的入口:队列没停才调度。
- **超时兜底**:`dev_watchdog()`(`net/sched/sch_generic.c:564`)周期检查 `netif_xmit_stopped()` 的队列是否超过 `watchdog_timeo` 没动过,是则冻结队列、调用 `ndo_tx_timeout`、解冻。详见 [02-net-device.md](./02-net-device.md)。

### 3.7 `validate_xmit_skb()`:特性协商与软件回退

无论是 `sch_direct_xmit()` 还是 `__dev_direct_xmit()`,在交给驱动前都要经过 `net/core/dev.c:4102(validate_xmit_skb)`(列表版 `validate_xmit_skb_list()` 在 `net/core/dev.c:4173`,分段后用 `skb->prev` 指向尾段以便重新串联):

1. **`netif_skb_features()`**(`net/core/dev.c:3926`)算出这个 skb **实际能用**的设备特性:从 `dev->features` 出发;GSO 包先过 `gso_features_check()`(`net/core/dev.c:3868`:`gso_segs > gso_max_segs` 或 `len >= netif_get_gso_max_size()` 就去掉全部 `NETIF_F_GSO_MASK` 走软件分段,`SKB_GSO_PARTIAL` 的处理,IPv4 没有 `IP_DF` 时去掉 `mangleid_features`,IPv6 扩展头使 `NETIF_F_IPV6_CSUM`/`TSO6`/`GSO_UDP_L4` 失效);`skb->encapsulation` 时与 `hw_enc_features` 相交(封装包只能用设备声明支持的封装特性);带 VLAN 标签时与 `vlan_features | NETIF_F_HW_VLAN_CTAG_TX | NETIF_F_HW_VLAN_STAG_TX` 相交(设备不支持硬件 VLAN 就退回软件加标签);驱动的 `ndo_features_check` 或默认 `dflt_features_check()`;最后 `harmonize_features()`(`net/core/dev.c:3803`):`skb_network_protocol()`(`net/core/dev.c:3727`,剥 VLAN/`ETH_P_TEB` 取真正的 L3 协议号)决定 `can_checksum_protocol()` —— 设备不能校验该协议时把 `NETIF_F_CSUM_MASK | NETIF_F_GSO_MASK` 全部去掉(校验和卸载是分段卸载的前提),`NETIF_F_HIGHDMA` 缺失而 frag 页在 highmem 时去掉 `NETIF_F_SG`。
2. `validate_xmit_vlan()`(`net/core/dev.c:4002`):设备不支持该 VLAN 协议的硬件卸载时 `__vlan_hwaccel_push_inside()` 把标签真正写进数据。
3. `sk_validate_xmit_skb()`(`net/core/dev.c:4041`):`CONFIG_SOCK_VALIDATE_XMIT` 下给设备 TLS/KTLS 等上层做回退判断。
4. **分段判定**:`netif_needs_gso()`(`include/linux/netdevice.h:5558`)= `skb_is_gso() && (!skb_gso_ok(skb, features) || ip_summed 既不是 PARTIAL 也不是 UNNECESSARY)`。`skb_gso_ok()`(`include/linux/netdevice.h:5552`)用 `net_gso_ok()`(`include/linux/netdevice.h:5517`,把 `gso_type` 位按 `NETIF_F_GSO_SHIFT` 对齐到 `NETIF_F_GSO_*` 位,BUILD_BUG_ON 保证两张表一致)判断硬件能否处理这些 `SKB_GSO_*` 类型,且 frag_list 需要设备支持 `NETIF_F_FRAGLIST`。需要软件分段就调用 `skb_gso_segment()`(3.8);否则 `skb_needs_linearize()`(`include/linux/skbuff.h:4378`)在不支持 SG/FRAGLIST 时 `__skb_linearize()`,`skb->ip_summed == CHECKSUM_PARTIAL` 时 `skb_csum_hwoffload_help()`(`net/core/dev.c:4011`):SCTP 走 `skb_crc32c_csum_help()`(`net/core/dev.c:3688`),`NETIF_F_HW_CSUM` 直接放行,`NETIF_F_IP_CSUM`/`IPV6_CSUM` 只放行 `csum_offset` 为 TCP/UDP 校验和字段的情况,其余 `skb_checksum_help()`(`net/core/dev.c:3632`:按 `csum_start`/`csum_offset` 用 `skb_checksum()` 计算并写回,`ip_summed` 置 `CHECKSUM_NONE`;GSO 包直接报错,因为软件分段的包由 `tcp_gso_segment()` 负责校验和)。
5. `validate_xmit_xfrm()`(`net/xfrm/xfrm_device.c:115`):硬件 IPsec 包加密卸载;异步加密设备会"偷走" skb 并返回 `ERR_PTR(-EINPROGRESS)`,由 `xfrm_dev_resume()` 续发,`sch_direct_xmit()` 看到 `again` 为真则把剩余链表 `dev_requeue_skb()`。

### 3.8 GSO 软件分段:`__skb_gso_segment()` 与协议回调链

```text
validate_xmit_skb()
 └─ skb_gso_segment(skb, features)   include/net/gso.h:121(tx_path=true)
     └─ __skb_gso_segment()          net/core/gso.c:78(skb_cow_head、GSO_PARTIAL 判定、初始化 SKB_GSO_CB)
         └─ skb_mac_gso_segment()    net/core/gso.c:32(type = skb_network_protocol(),按 type 查 offload_base)
             ├─ ETH_P_IP → inet_gso_segment()            net/ipv4/af_inet.c:1363(剥 IP 头,查 inet_offloads[proto])
             │     ├─ IPPROTO_TCP → tcp4_gso_segment()  net/ipv4/tcp_offload.c:98
             │     │                  └─ tcp_gso_segment() net/ipv4/tcp_offload.c:137 → skb_segment()(01)
             │     ├─ IPPROTO_UDP → udp4_ufo_fragment()  net/ipv4/udp_offload.c:639
             │     └─ 回填每个分段的 iph->id/tot_len,ip_send_check()
             └─ ETH_P_IPV6 → ipv6_gso_segment()          net/ipv6/ip6_offload.c:100
```

- **硬件 vs 软件的分界点**:3.7 的 `netif_needs_gso()`。硬件能做(TSO)时 `skb_gso_segment()` 根本不会被调用,大包原样交给驱动(由驱动用 3.9 的 `tso_*` 构造每个描述符);硬件不能做时才走这条链,把一个 GSO skb 拆成 `gso_segs` 个普通 skb 串成链表。
- `tcp_gso_segment()` 先把 `skb->ip_summed != CHECKSUM_PARTIAL` 的包补上伪头校验和(`__tcp_v4_send_check()`),然后 `skb_gso_ok(skb, features | NETIF_F_GSO_ROBUST)` 为真(来自不可信来源的 DODGY 包,硬件"愿意"接)时只重算 `gso_segs` 并返回 `NULL` 表示"不用分段";否则 `skb_segment()` 真正切分,之后逐段改写 TCP 序号、清掉非末段的 `FIN`/`PSH`、用增量方式修正校验和(`delta = oldlen + thlen + mss` 的反码差),并把 `tcp_wfree` 析构函数从首段挪到末段,让 TCP 小队列(TSQ)在最后一个分段释放时才回调。
- **UDP**:7.3.9 中硬件 UFO(`NETIF_F_UFO`)早已删除,`udp4_ufo_fragment()` 只作为软件回退存在:对 `SKB_GSO_UDP_L4`(UDP GSO,`gso_size` 为每段载荷)调用 `__udp_gso_segment()` 生成带 UDP 头的分段;对旧的 `SKB_GSO_UDP`(IP 分片语义)先算好整个 UDP 校验和再 `skb_segment()`,由 `inet_gso_segment()` 回填 `frag_off`。虚拟化路径(virtio)仍会产生这两种类型。
- 尺寸校验 `skb_gso_validate_mac_len()`/`skb_gso_validate_network_len()`(`net/core/gso.c:262`、`net/core/gso.c:246`)供转发路径检查分段后是否超 MTU,`GSO_BY_FRAGS`(`include/linux/skbuff.h:360`)表示"按现有 frag 切分"。

### 3.9 TSO:驱动侧的分段游标

TSO(TCP Segmentation Offload)是**硬件**在每个描述符里只放一份 L2/L3/L4 头 + 一段载荷,由网卡复制头并递增 IP ID/TCP 序号。当网卡只支持"每描述符 ≤ MTU"的 TSO 时,驱动需要自己把一个大 skb 拆成多个 TSO 描述符,`net/core/tso.c` 提供的就是这个游标:

- `tso_start(skb, tso)`(`net/core/tso.c:67`):记录 IP ID、起始 TCP 序号、传输头长度(`tcp_hdrlen()` 或 `sizeof(udphdr)`,TSO 也用于 UDP GSO),跳过线性区里的头部,`size`/`data` 指向第一块载荷(线性区或第 0 个 frag)。
- `tso_build_hdr(skb, hdr, tso, size, is_last)`(`net/core/tso.c:9`):把原头 `memcpy` 到驱动的头缓冲,改写 `iph->id`(自增)/`tot_len` 或 `ipv6hdr->payload_len`,再改写 `tcph->seq`,非末段清 `PSH`/`FIN`/`RST`;UDP 则更新长度字段。
- `tso_build_data(skb, tso, size)`(`net/core/tso.c:44`):`tcp_seq += size`,`size -= size`,`data += size`,当前 frag 耗尽就切到下一个 frag(`skb_frag_size`/`skb_frag_address`)。
- `tso_count_descs()`(`include/net/tso.h:22`)给出最坏情况的描述符数(`gso_segs * 2 + nr_frags`),供驱动预留。使用者如 `drivers/net/ethernet/sfc/tx_tso.c`、`drivers/net/ethernet/broadcom/bnxt/bnxt_gso.c`。

与 GSO 的关系:**TSO = 硬件分段(驱动只准备头与载荷指针)**,**GSO 软件分段 = 协议栈在 `validate_xmit_skb()` 里完成本该硬件做的事**;两者输入相同(一个带 `gso_size`/`gso_type`/`gso_segs`、`CHECKSUM_PARTIAL` 的 skb),差别只在分段发生在网卡里还是 `skb_segment()` 里。

### 3.10 接收侧总览

```text
硬中断:napi_schedule_irqoff()/napi_schedule()        include/linux/netdevice.h:578 / :562
 ├─ napi_schedule_prep()   置 NAPI_STATE_SCHED(已调度则置 MISSED)  net/core/dev.c:6874
 └─ ____napi_schedule()    挂到 sd->poll_list,raise NET_RX_SOFTIRQ  net/core/dev.c:5083
软中断:net_rx_action() → napi_poll() → __napi_poll() → n->poll(n, weight)
 │                                            net/core/dev.c:8093 / :7965 / :7898
 └─ 驱动 poll:分配 skb、DMA 同步、eth_type_trans()、napi_gro_receive()
     └─ gro_receive_skb() → dev_gro_receive()                  net/core/gro.c:664 / :497
         ├─ 可合并 → skb_gro_receive() 挂到链尾(GRO_MERGED_FREE)
         ├─ 新流   → GRO_HELD,进入 napi->gro.hash[bucket]
         └─ 不可合并 → gro_normal_one() → gro_normal_list()   include/net/gro.h:553 / :535
             └─ netif_receive_skb_list_internal() → __netif_receive_skb_core()
 └─ napi_complete_done(n, work_done) → gro_flush_normal() 刷 GRO 链  net/core/dev.c:6929
__netif_receive_skb_core() → INDIRECT_CALL_INET(pt_prev->func, ipv6_rcv, ip_rcv, ...)
                                                  net/core/dev.c:6105 / :6339
```

### 3.11 NAPI 调度:`napi_schedule()` 与 `NAPI_STATE_MISSED`

NAPI(New API,轮询式收包机制)的核心是"**每个 `napi_struct` 同一时刻只有一个轮询实例在运行**"。`napi_schedule()`(`include/linux/netdevice.h:562`)= `napi_schedule_prep()` + `__napi_schedule()`;前者(`net/core/dev.c:6874`)用 `try_cmpxchg` 原子地置 `NAPIF_STATE_SCHED`:如果原本已经 `SCHED`(另一个 CPU 刚调度、或 `net_rx_action()` 正要轮询),则顺带置 `NAPIF_STATE_MISSED` 并返回 `false`;`NAPIF_STATE_DISABLE` 置位(`napi_disable()` 进行中)也返回 `false`。后者 `__napi_schedule()`(`net/core/dev.c:6855`)关中断后调用 `____napi_schedule()`(`net/core/dev.c:5083`):

- 线程化 NAPI(`NAPI_STATE_THREADED`)则 `wake_up_process(napi->thread)`;
- 否则 `list_add_tail(&napi->poll_list, &sd->poll_list)`,`napi->list_owner = smp_processor_id()`,若当前不在 `net_rx_action()` 里(`!sd->in_net_rx_action`)就 `raise_softirq_irqoff(NET_RX_SOFTIRQ)` —— 已经在 `net_rx_action()` 里时不需要再 raise,因为循环末尾会重新检查 `sd->poll_list`。

`napi_schedule_irqoff()`(`include/linux/netdevice.h:578`)是硬中断已关的变体(`__napi_schedule_irqoff()` 在非 RT 内核直接走 `____napi_schedule()`)。中断处理 → 软中断的衔接见 [08-softirq.md](../interrupt/08-softirq.md)。

### 3.12 `net_rx_action()`:预算与时间片

`net/core/dev.c:8093(net_rx_action)`:

- `budget = net_hotdata.netdev_budget`(默认 300,sysctl `net.core.netdev_budget`),`time_limit = jiffies + usecs_to_jiffies(netdev_budget_usecs)`(默认 `2*USEC_PER_SEC/HZ`,即 2 个 jiffy)。
- 关中断把 `sd->poll_list` 整体 `list_splice_init()` 到本地链表 `list`,然后开中断逐个 `napi_poll(n, &repoll)`;每轮开头 `skb_defer_free_flush()`(`net/core/dev.c:7025`)把其他 CPU 延迟释放到本 NUMA 节点的 skb 清掉。
- `napi_poll()`(`net/core/dev.c:7965`)先把 napi 从链表摘下,`__napi_poll()`(`net/core/dev.c:7898`)在 `napi_is_scheduled()` 为真时调用 `n->poll(n, weight)`(驱动自己的 poll 函数,`weight` 默认 `dev_rx_weight`=64),`xdp_do_check_flushed()` 刷新批量重定向的 XDP 帧。`work < weight` 说明驱动已调用 `napi_complete_done()`,返回;`work == weight` 说明驱动用尽了预算仍有包,核心层 `gro_flush_normal(&n->gro, HZ >= 1000)` 刷掉过老的 GRO 链,并让 `napi_poll()` 把它挂到 `repoll` 链表等待下一轮。
- 预算或时间耗尽:`sd->time_squeeze++`,跳出循环;把 `list`+`repoll` 拼回 `sd->poll_list`,非空则 `__raise_softirq_irqoff(NET_RX_SOFTIRQ)` 自己再触发一轮(`sd->in_net_rx_action` 保持 `true`,期间 `____napi_schedule()` 直接挂链表不再 raise),否则清 `in_net_rx_action`。最后 `net_rps_action_and_irq_enable()`(`net/core/dev.c:6763`)向 RPS 目标 CPU 发 IPI。
- `/proc/net/softnet_stat` 第三列 `time_squeeze` 就是"预算/时间用尽"的次数;持续增长说明收包软中断处理不过来。

### 3.13 `napi_complete_done()`:完成、重调度与 GRO 刷新

`net/core/dev.c:6929(napi_complete_done)`,驱动在 poll 末尾调用:

1. `NAPIF_STATE_NPSVC`(netpoll)或 `NAPIF_STATE_IN_BUSY_POLL` 时不完成,返回 `false`。
2. `work_done > 0` 且 GRO 桶非空时,按设备 `gro_flush_timeout` 决定是否启动 hrtimer 延后刷新;`defer_hard_irqs_count` 让驱动在 `defer_hard_irqs` 轮内不重新开中断(减少 IRQ)。
3. `gro_flush_normal(&n->gro, !!timeout)`:不延迟(`timeout == 0`)时 `flush_old = false`,全部链立即上送;有延迟刷新时 `flush_old = true`,只刷 `age != jiffies` 的"上一轮及更早"的链,避免把刚开始聚合的流立刻切开。
4. 从 `poll_list` 摘除,原子清掉 `SCHED | MISSED | SCHED_THREADED | PREFER_BUSY_POLL`;若 `MISSED` 曾置位,说明完成前又有 `napi_schedule()`,保留 `SCHED` 并 `__napi_schedule()` 重新排队,返回 `false`(驱动据此**不**重新开中断,否则会双重轮询)。
5. `timeout` 非零则 `napi_timer_start()`,到期由 hrtimer 软中断重新调度 NAPI 来刷 GRO。

```mermaid
stateDiagram-v2
    [*] --> 空闲
    空闲 --> 已调度 : napi_schedule_prep() 置 SCHED<br/>____napi_schedule() 挂 poll_list
    已调度 --> 轮询中 : net_rx_action() → napi_poll()
    已调度 --> 已调度 : 再次 napi_schedule() 置 MISSED
    轮询中 --> 已调度 : 轮询期间 napi_schedule() 置 MISSED
    轮询中 --> 空闲 : napi_complete_done() 清 SCHED|MISSED
    轮询中 --> 已调度 : napi_complete_done() 发现 MISSED<br/>保留 SCHED + __napi_schedule()
    轮询中 --> 已调度 : work == weight,repoll
```

### 3.14 GRO:接收聚合

GRO(Generic Receive Offload)在 CPU 上把同一 TCP 流的多个段合并成一个大 skb(带 `frag_list` 或 frags,`gso_size` 记录原始段长),减少上层每包开销;转发出去时若网卡支持 TSO 可原样发送,否则由 3.8 软件分段。每个 NAPI 有一个 `struct gro_node`:`hash[GRO_HASH_BUCKETS=8]` 按原始 flow hash 分桶,每桶最多 `MAX_GRO_SKBS=8`(`net/core/gro.c:9`)条链。

`gro_receive_skb()`(`net/core/gro.c:664`)→ `skb_gro_reset_offset()`(`net/core/gro.c:414`,记录 `frag0` 以便直接访问第一个 frag 中的头)→ `dev_gro_receive()`(`net/core/gro.c:497`):

1. `netif_elide_gro(dev)`(`include/linux/netdevice.h:2673`:设备没有 `NETIF_F_GRO` 或挂了 XDP 程序)则 `GRO_NORMAL`。
2. `gro_list_prepare()`(`net/core/gro.c:369`)遍历同桶的每条链,比较 `skb_get_hash_raw()`、`dev`、`protocol`、`vlan_all`、MAC 头(`compare_ether_header`),`slow_gro` 时再比较 socket、metadata_dst、conntrack、tc ext,结果写进 `NAPI_GRO_CB(p)->same_flow`。
3. 按 `skb->protocol` 在 `net_hotdata.offload_base` 找带 `gro_receive` 的 `packet_offload`(以太网载荷是 `ETH_P_IP` → `ip_packet_offload`,`net/ipv4/af_inet.c:1864`;隧道内层以太网是 `ETH_P_TEB` → `eth_packet_offload`,`net/ethernet/eth.c:461`,`eth_gro_receive()` 在 `net/ethernet/eth.c:390`)。初始化 `NAPI_GRO_CB`:`count = 1`(或 GSO 包的 `gso_segs`,非 TCP/DODGY 的 GSO 包强制 `flush`),`CHECKSUM_COMPLETE` 记下 `csum`,`CHECKSUM_UNNECESSARY` 记 `csum_cnt`。
4. 调用回调链:`inet_gro_receive()`(`net/ipv4/af_inet.c:1470`,要求 `iph->ihl == 5`、非分片、IP 头校验和正确,再按 `protocol` 查 `inet_offloads[]`)→ `tcp4_gro_receive()`(`net/ipv4/tcp_offload.c:438`,校验 TCP 校验和、`tcp_gro_pull_header()`,`NETIF_F_GRO_FRAGLIST` 时决定是否走 frag_list 聚合)→ `tcp_gro_receive()`(`net/ipv4/tcp_offload.c:290`)。
5. 回调返回值 `pp` 是被判定"需要立刻完成上送"的旧链(`p`,即 `flush` 命中的那条链,而不是新包本身):`skb_list_del_init(pp); gro_complete(gro, pp)`。新包若 `same_flow` 为 0 且不 flush,则 `GRO_HELD` —— 记录 `age = jiffies`、`last = skb`、`gso_size = skb_gro_len(skb)`,挂到桶链表头部(最年轻在头);否则 `GRO_NORMAL`。

**TCP 合并判定**(`tcp_gro_receive()`):`tcp_gro_lookup()`(`net/ipv4/tcp_offload.c:269`)先用 `source/dest/seq` 前 16 字节快速筛 `same_flow` 的链;然后 `flush` 条件包括:TCP 标志字差异(忽略 `FIN`/`PSH`)、`ack_seq` 不同、TCP 选项不同、`ack_seq`/窗口等网络层差异(`gro_receive_network_flush`)、GSO 包的 `gso_size` 不等于已有 `mss` 或长度与 `gso_segs` 不符、单帧长度 ≥ `mss`、**序列号不连续**(`ntohl(th2->seq) + skb_gro_len(p) != ntohl(th->seq)`)、解密标记不一致。任一成立 → `mss = 1`、该链 `pp = p` 被刷出。可合并则 `skb_gro_receive(p, skb)`(`net/core/gro.c:92`)把 `skb` 的数据接到 `p` 后面:优先**拷贝 frags**到 `p` 的 `frag_list` 尾成员(`headlen <= offset` 时直接搬 frag 数组,`skb` 只剩 `sk_buff` 头,`free = NAPI_GRO_FREE`);`skb->head_frag`(page_pool 单页)时把头所在页作为新 frag 挂上(`free = NAPI_GRO_FREE_STOLEN_HEAD`); frags 溢出时退化为把整个 `skb` 挂到 `frag_list`(`skb_segment()` 不能切分 frag_list 成员的线性区,所以要求 `headlen <= offset + gso_size`)。然后把新包的 `FIN|PSH` 或入链头的标志字,`NAPI_GRO_CB(p)->count += segs`,`p->len/data_len/truesize` 增加。末尾 `out_check_final`:短于 `mss` 的段、带 `URG/PSH/RST/SYN/FIN` 的段都置 `flush`,让这条链在本包之后完成上送。

**完成上送**:`gro_complete()`(`net/core/gro.c:278`)对 `count == 1` 的链清 `gso_size` 当普通包;否则按 `skb->protocol` 调 `gro_complete` 回调:`inet_gro_complete()`(`net/ipv4/af_inet.c:1596`,改写 `tot_len` 并 `csum_replace2()`)→ `tcp4_gro_complete()`(`net/ipv4/tcp_offload.c:462`)→ `tcp_gro_complete()`(`net/ipv4/tcp_offload.c:380`:设置 `csum_start`/`csum_offset`、`ip_summed = CHECKSUM_PARTIAL`、`gso_segs = count`,AccECN 标记)。最后 `gro_normal_one(gro, skb, count)` 把它放入 `gro->rx_list`,`rx_count >= gro_normal_batch`(默认 8)时 `gro_normal_list()` 整批调用 `netif_receive_skb_list_internal()`。**TCP 收到的 GRO 大包因此总是 `CHECKSUM_PARTIAL` 的 GSO skb**,与发送方向对称。

**刷新时机**:`napi_gro_flush(napi, flush_old)`(`include/net/gro.h:529`)→ `__gro_flush()`(`net/core/gro.c:338`,遍历 `bitmask` 置位的桶)→ `__gro_flush_chain()`(`net/core/gro.c:316`,从最老的开始完成上送;`flush_old` 时跳过 `age == jiffies` 的链)。触发点:`napi_complete_done()`(3.13)、`__napi_poll()` 预算耗尽、驱动停收包队列前的 `napi_gro_flush(napi, false)`(如 `drivers/net/ethernet/hisilicon/hns3/hns3_enet.c:4020`)、hrtimer 超时。桶满时 `gro_flush_oldest()`(`net/core/gro.c:478`)刷最老的一条。UDP GRO(`udp4_gro_receive()` `net/ipv4/udp_offload.c:877` → `udp_gro_receive()` `net/ipv4/udp_offload.c:783`)只聚合 UDP 隧道(VXLAN/Geneve/FoU 等,`udp_sk(sk)->gro_complete` 存在时)或 `SKB_GSO_UDP_L4`,普通 UDP 不聚合。

`napi_gro_frags()`(`net/core/gro.c:803`)是 `napi_gro_receive()` 的"无 skb 头"变体:驱动直接把帧 DMA 到 `napi_alloc_skb()` 分配的页 frag 里,`napi_get_frags()`(`net/core/gro.c:716`)复用 `napi->skb`;`napi_frags_skb()`(`net/core/gro.c:763`)把以太网头复制到线性区后走同一套 `dev_gro_receive()`,`napi_frags_finish()`(`net/core/gro.c:731`)对不能合并的包 `__skb_push(ETH_HLEN)` 后 `eth_type_trans()` 恢复成普通 skb。

### 3.15 协议无关分发:`__netif_receive_skb_core()`

入口有四个层次:`netif_receive_skb()`(`net/core/dev.c:6599`)单包、`netif_receive_skb_list()`(`net/core/dev.c:6622`)批量(来自 GRO 的 `rx_list` 或驱动的 `napi_gro_receive` 批次),内部 `netif_receive_skb_internal()`(`net/core/dev.c:6524`)/`netif_receive_skb_list_internal()`(`net/core/dev.c:6551`)做 RPS 判定(3.17)后 `__netif_receive_skb()`(`net/core/dev.c:6440`,处理 `pfmemalloc` skb 的内存保留)→ `__netif_receive_skb_one_core()`(`net/core/dev.c:6339`)→ `__netif_receive_skb_core()`(`net/core/dev.c:6105`);列表版 `__netif_receive_skb_list_core()`(`net/core/dev.c:6399`)把"同一 `pt_prev` 且同一 `orig_dev`"的连续 skb 攒成子链表,用 `pt_prev->list_func`(`ip_list_rcv`/`ipv6_list_rcv`)一次投递,减少间接调用开销。`netif_receive_skb_core()`(`net/core/dev.c:6367`)是跳过 RPS 与 generic XDP 的精简版。

`__netif_receive_skb_core()` 的处理顺序(可能多轮,`another_round`):

1. `net_timestamp_check(!tstamp_prequeue, skb)`(`net/core/dev.c:2455`):`net.core.netdev_tstamp_prequeue=1`(默认)时时间戳在 `netif_rx_internal()`/`netif_receive_skb_internal()` 入口(backlog 入队前)已打,core 里不再打;为 0 时反过来,只在 core 里对尚无时间戳的包补 `ktime_get_real()`。
2. `skb_reset_network_header()`、`skb_reset_mac_len()`;`skb->skb_iif = skb->dev->ifindex`;`softnet_data.processed++`(`/proc/net/softnet_stat` 第一列)。
3. **generic XDP**:设备挂了 skb 模式 XDP 程序时 `do_xdp_generic()`(`net/core/dev.c:5789`)→ `netif_receive_generic_xdp()`(`net/core/dev.c:5709`),非 `XDP_PASS` 即结束(`XDP_TX` 走 `generic_xdp_tx()` 直发)。见 [14-net-xdp.md](./14-net-xdp.md)。
4. `eth_type_vlan(skb->protocol)` 时 `skb_vlan_untag()`(`net/core/skbuff.c:6424`)把 VLAN 头剥成 `vlan_tci`(硬件卸载的包驱动已这样做)。
5. **抓包 tap**(除非 `skb_skip_tc_classify()` `include/net/sch_generic.h:822` 或 `pfmemalloc`):先遍历 netns 级 `ptype_all`,再遍历设备级 `ptype_all`,用 `pt_prev` 延迟投递。
6. **tc / netfilter ingress**(`CONFIG_NET_INGRESS`):`sch_handle_ingress()`(`net/core/dev.c:4579`,clsact/tcx ingress,`TC_ACT_REDIRECT` 可能 `skb_do_redirect()` 后 `another_round`),然后 `nf_ingress()`(`net/core/dev.c:6086`,包装 `nf_hook_ingress()` `include/linux/netfilter_netdev.h:19`)。见 [12-net-sched.md](./12-net-sched.md)、[13-net-netfilter.md](./13-net-netfilter.md)。
7. `skb_reset_redirect()`;`skb_vlan_tag_present()` 时 `vlan_do_receive()`(`net/8021q/vlan_core.c:10`)—— 若存在对应 VLAN 设备则 `skb->dev` 切换成 VLAN 设备并 `another_round`(VLAN 设备上还可以再有 tap/ingress/rx_handler);找不到则继续。
8. **`rx_handler`**:`netdev_rx_handler_register()`(`net/core/dev.c:6028`)注册的 `dev->rx_handler`(`rcu_dereference`),macvlan、bridge、bonding、team、dsa、ovs 之流借此"接管"设备:返回 `RX_HANDLER_CONSUMED`(吃掉)、`RX_HANDLER_ANOTHER`(`skb->dev` 被改写,再来一轮)、`RX_HANDLER_EXACT`(只投递精确匹配的 ptype)、`RX_HANDLER_PASS`。注销 `netdev_rx_handler_unregister()`(`net/core/dev.c:6054`)用 `synchronize_net()` 保证读者看到 `rx_handler` 非空时 `rx_handler_data` 亦有效。`netdev_is_rx_handler_busy()`(`net/core/dev.c:6007`)供注册时查重(7.3.9 没有 `netdev_is_rx_handler_current()`)。
9. 剩余 VLAN 标签处理:非 0 的 `vlan_tci` 找不到 VLAN 设备 → `pkt_type = PACKET_OTHERHOST`;802.1P(vid 0)外层 + 内层 802.1Q/AD 时剥外层再试。
10. **按协议分发**:`type = skb->protocol`,依次 `deliver_ptype_list_skb()`(`net/core/dev.c:2533`)遍历 `ptype_base[type & PTYPE_HASH_MASK]`(全局,`net/core/dev.c:174`,`PTYPE_HASH_SIZE`=16)、netns 级 `ptype_specific`、`orig_dev->ptype_specific`、`skb->dev->ptype_specific`(两者不同时)。协议处理器通过 `dev_add_pack()`(`net/core/dev.c:626`)挂入,`ptype_head()`(`net/core/dev.c:595`)按 `type`/`dev`/`af_packet_net` 决定挂哪条链;`ip_packet_type`(`net/ipv4/af_inet.c:1878`,`.func = ip_rcv`)、`ipv6_packet_type`、ARP、`ETH_P_ALL` 的 `packet_type` 都在这里。`dev_remove_pack()`(`net/core/dev.c:687`)先 `__dev_remove_pack()` 再 `synchronize_net()`。
11. **`pt_prev` 优化**:每命中一个 `packet_type`,前一个才通过 `deliver_skb()`(`net/core/dev.c:2523`,`refcount_inc(&skb->users)` 后调用 `pt_prev->func`)投递,**最后一个不在 core 里投递**,而是通过 `*ppt_prev` 交回调用者 `__netif_receive_skb_one_core()` 直接 `INDIRECT_CALL_INET(pt_prev->func, ipv6_rcv, ip_rcv, skb, skb->dev, pt_prev, orig_dev)` —— 最常见情形(没有抓包、只有 `ip_rcv`)整个路径只有一次引用计数操作,零 clone。没有任何 ptype 命中则 `kfree_skb`,`rx_dropped`/`rx_nohandler` 计数。

### 3.16 `eth_type_trans()`:从裸帧到带协议号的 skb

驱动在 poll 中对每个完整帧调用 `net/ethernet/eth.c:155(eth_type_trans)`(例如 `drivers/net/ethernet/intel/igc/igc_main.c:1856`),它做四件事:`skb->dev = dev`、`skb_reset_mac_header()`;`eth_skb_pull_mac()`(`include/linux/etherdevice.h:668`)把 `ETH_HLEN` 字节从线性区 pull 掉(`skb->data` 指向 L3);`eth_skb_pkt_type()`(`include/linux/etherdevice.h:651`)比较目的 MAC 与 `dev->dev_addr`/广播地址设置 `pkt_type`(`PACKET_HOST`/`PACKET_BROADCAST`/`PACKET_MULTICAST`/`PACKET_OTHERHOST`);`eth_proto_is_802_3()`(`include/linux/etherdevice.h:248`,值 ≥ `ETH_P_802_3_MIN`=0x0600)成立则 `skb->protocol = eth->h_proto`,否则按 802.2 LLC 的 SAP `0xFFFF` 区分 `ETH_P_802_3`(IPX over 802.3)与 `ETH_P_802_2`;DSA 口固定 `ETH_P_XDSA`。VLAN(802.1Q/802.1AD)在这里**不**剥,留给 3.15 第 4/7 步。

同文件还提供 L2 头模板:`eth_header_ops`(`net/ethernet/eth.c:328`)的 `eth_header()`(`net/ethernet/eth.c:79`,`dev->header_ops->create`,需要邻居解析时构造头,目的地址未知返回 `-ETH_HLEN` 触发 ARP)、`eth_header_parse()`(`net/ethernet/eth.c:196`)、`eth_header_cache()`(`net/ethernet/eth.c:214`)/`eth_header_cache_update()`(`net/ethernet/eth.c:246`,邻居子系统 `hh_cache` 用,见 [08-net-neighbour.md](./08-net-neighbour.md))、`eth_header_parse_protocol()`(`net/ethernet/eth.c:259`)。`ether_setup()`(`net/ethernet/eth.c:342`)把它们装进 `net_device`。

### 3.17 backlog 与 RPS:非 NAPI 路径与跨 CPU 分发

`netif_rx()`(`net/core/dev.c:5897`,进程上下文调用时自行 `local_bh_disable()`)/`__netif_rx()`(`net/core/dev.c:5865`,只能在中断上下文)→ `netif_rx_internal()`(`net/core/dev.c:5825`)→ `enqueue_to_backlog()`(`net/core/dev.c:5500`):目标是某个 CPU 的 `softnet_data.input_pkt_queue`,超过 `netdev_max_backlog`(默认 1000)或触发 `skb_flow_limit()`(`net/core/dev.c:5458`,`CONFIG_NET_FLOW_LIMIT`:backlog 超过一半时对占用过多的 flow 限流)则丢弃(`CPU_BACKLOG`);入队后 `rps_input_queue_tail_incr()`,队列为空时 `napi_schedule_rps()`(`net/core/dev.c:5410`)唤醒目标 CPU 的 `backlog` NAPI —— 本 CPU 直接 `__napi_schedule_irqoff(&mysd->backlog)`;远端 CPU 则把目标 `sd` 挂到本 CPU `rps_ipi_list`,`net_rx_action()` 末尾 `net_rps_send_ipi()` 发 IPI,对端在 `rps_trigger_softirq()`(`net/core/dev.c:5380`)里 `____napi_schedule(sd, &sd->backlog)`。`process_backlog()`(`net/core/dev.c:6789`)是 `backlog` 的 poll:从 `sd->process_queue` 逐个 `__netif_receive_skb()`,`process_queue` 空了就在 `input_queue` 锁保护下 `skb_queue_splice_tail_init()` 搬一批过来;两队列都空则内联完成(清 `SCHED`);`work >= quota` 返回让 `net_rx_action()` 重新轮询。设备注销时 `flush_backlog()`(`net/core/dev.c:6638`)/`flush_all_backlogs()`(`net/core/dev.c:6710`)清掉其 pending 包。启用启动参数 `thread_backlog_napi` 时 `use_backlog_threads()`(`net/core/dev.c:219`)为真,`backlog` 以线程化 NAPI 运行。

**RPS(Receive Packet Steering)** 是软件版的 RSS:驱动用 `skb_record_rx_queue()` 记录接收队列,`get_rps_cpu()`(`net/core/dev.c:5233`)先看该 RX 队列的 `rps_map`(`/sys/class/net/<dev>/queues/rx-N/rps_cpus`,`rxqueue->rps_map`)取 `hash % map->len` 对应 CPU;**RFS** 再查 `rps_sock_flow_table`(sysctl `net.core.rps_sock_flow_entries` 记录的"应用在哪个 CPU 上 `recvmsg()`")与每队列 `rps_dev_flow` 表,把同一 flow 的后续包送到应用所在 CPU(`set_rps_cpu()` `net/core/dev.c:5162` 更新 `rflow->cpu`、`last_qtail`);**aRFS**(`CONFIG_RFS_ACCEL`)通过 `ndo_rx_flow_steer()` 把流导向对应硬件队列,驱动用 `rps_may_expire_flow()`(`net/core/dev.c:5349`)判断过滤器是否过期。sysctl 名为 `net.core.rps_sock_flow_entries`、`net.core.rps_default_mask`;XPS 的 sysfs 为 `/sys/class/net/<dev>/queues/tx-N/xps_cpus`、`xps_rxqs`(`net/core/net-sysfs.c:1896`)。配置细节见 `Documentation/networking/scaling.rst`。

### 3.18 `softnet_data` 一览

| 字段 | 用途 | 访问者 |
| ---- | ---- | ------ |
| `poll_list` | 本 CPU 待轮询的 NAPI 链表 | `____napi_schedule()`、`net_rx_action()` |
| `input_pkt_queue` / `process_queue` | backlog 两段队列:跨 CPU 入队用前者(持 `input_queue` 锁),本 CPU 消费用后者 | `enqueue_to_backlog()`、`process_backlog()` |
| `backlog` | backlog 专用 `napi_struct`(`poll = process_backlog`) | `napi_schedule_rps()`、`process_backlog()` |
| `output_queue` / `output_queue_tailp` | 待运行 qdisc 链表(经 `q->next_sched`) | `__netif_reschedule()`、`net_tx_action()` |
| `completion_queue` | 硬中断中待释放 skb(经 `skb->next`) | `dev_kfree_skb_irq_reason()`、`net_tx_action()` |
| `xmit` | `recursion`、`more`(xmit_more)、`skip_txqueue` | `__dev_queue_xmit()`、`netdev_start_xmit()` |
| `processed` / `time_squeeze` / `received_rps` | 统计 | `/proc/net/softnet_stat`(`softnet_seq_show()` `net/core/net-procfs.c:123`) |
| `rps_ipi_list` / `csd` / `input_queue_head` / `input_queue_tail` | RPS IPI 与队首/队尾序号 | `napi_schedule_rps()`、`get_rps_cpu()` |
| `in_net_rx_action` / `in_napi_threaded_poll` | 正在处理 RX 软中断 / 线程化轮询 | `____napi_schedule()`、`net_rx_action()` |

per-CPU 数据与 `local_lock` 的通用机制见 [55-percpu-sync.md](../sync/55-percpu-sync.md);`xmit` 字段在 RT 内核下移到 `current->net_xmit`。

## 4. 关键代码走读

### 4.1 `__dev_queue_xmit()`:钩子顺序与分流

`net/core/dev.c:4885(__dev_queue_xmit)`(节选)

```c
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

		skip_txq = netdev_xmit_skip_txqueue(false);
		nf_skip_egress(skb, true);
		skb = sch_handle_egress(skb, &rc, dev);	/* 被吃掉则恢复 skip_txq 并返回 */
		nf_skip_egress(skb, false);
		if (netdev_xmit_skip_txqueue(skip_txq))
			txq = netdev_tx_queue_mapping(dev, skb);
	}
#endif
	if (!txq)
		txq = netdev_core_pick_tx(dev, skb, sb_dev);

	q = rcu_dereference_bh(txq->qdisc);
	if (q->enqueue) {			/* 有队列设备 */
		rc = __dev_xmit_skb(skb, q, dev, txq);
		goto out;
	}
```

- `rcu_read_lock_bh()` 一次完成三件事:关 BH(阻止软中断抢入,也就阻止了 `net_tx_action()`/`net_rx_action()` 在本 CPU 并发)、关抢占、持有 RCU 读锁 —— 后面 `rcu_dereference_bh(txq->qdisc)` 无锁读 qdisc、`dev_queue_xmit_nit()` 遍历 `ptype_all`、netfilter 钩子都依赖它。
- 钩子顺序是 **netfilter egress → tc egress**:netfilter 看到的是"原始"包;`nf_skip_egress()` 的包裹保证被 tc 重定向到 tunnel 的包不会跳过下一跳的 netfilter。`static_branch_unlikely(&egress_needed_key)` 让没有钩子的系统只付一个静态分支的代价。
- `netdev_xmit_skip_txqueue()` 把控制流分成"tc 决定队列号"(尊重 `skb->queue_mapping`)与"核心层选队列"两种,这是 `act_skbedit` 改队列映射能生效的前提。
- `q->enqueue` 是否为 `NULL` 是区分"有队列/无队列设备"的唯一开关;`noqueue_init()` 故意把它清空。

### 4.2 `__dev_xmit_skb()`:无锁 qdisc 的旁路

`net/core/dev.c:4286(__dev_xmit_skb)`(节选)

```c
	if (q->flags & TCQ_F_NOLOCK) {
		if (q->flags & TCQ_F_CAN_BYPASS && nolock_qdisc_is_empty(q) &&
		    qdisc_run_begin(q)) {
			/* Retest nolock_qdisc_is_empty() within the protection
			 * of q->seqlock to protect from racing with requeuing.
			 */
			if (unlikely(!nolock_qdisc_is_empty(q))) {
				rc = dev_qdisc_enqueue(skb, q, &to_free, txq);
				__qdisc_run(q);		/* 退化为入队 + 运行 */
				to_free2 = qdisc_run_end(q);
				goto free_skbs;
			}

			qdisc_bstats_cpu_update(q, skb);
			if (sch_direct_xmit(skb, q, dev, txq, NULL, true) &&
			    !nolock_qdisc_is_empty(q))
				__qdisc_run(q);

			to_free2 = qdisc_run_end(q);
			rc = NET_XMIT_SUCCESS;
			goto free_skbs;
		}

		rc = dev_qdisc_enqueue(skb, q, &to_free, txq);
		to_free2 = qdisc_run(q);
		goto free_skbs;
	}
```

- 三个条件缺一不可:`CAN_BYPASS` 表示 qdisc 允许空队列直发(有 shaping 的 qdisc 不设);`nolock_qdisc_is_empty()` 看的是 `state & QDISC_STATE_NON_EMPTY`(`MISSED|DRAINING`),无锁 qdisc 没有 `q.qlen` 可靠读;`qdisc_run_begin()` 对 `seqlock` `trylock`,保证同一时刻只有一个 CPU 在"运行"这个 qdisc。
- 拿到锁后**再查一次**空:在第一次检查与加锁之间可能有其他 CPU 重排队(`dev_requeue_skb()`)。不空则退化为"入队 + 运行",保证 FIFO。
- 直发成功且队列仍空就直接 `qdisc_run_end()`;否则 `__qdisc_run()` 处理期间入队的包。`sch_direct_xmit()` 的 `root_lock` 参数为 `NULL`(无锁),`validate = true`。

### 4.3 `sch_direct_xmit()`:锁外分段、重排队

`net/sched/sch_generic.c:383(sch_direct_xmit)`(节选)

```c
	/* And release qdisc */
	if (root_lock)
		spin_unlock(root_lock);

	/* Note that we validate skb (GSO, checksum, ...) outside of locks */
	if (validate)
		skb = validate_xmit_skb_list(skb, dev, &again);
	/* ... again 为真(xfrm 异步加密偷走整条链):dev_requeue_skb() 后返回 false ... */

	if (likely(skb)) {
		HARD_TX_LOCK(dev, txq, smp_processor_id());
		if (!netif_xmit_frozen_or_stopped(txq))
			skb = dev_hard_start_xmit(skb, dev, txq, &ret);
		else
			qdisc_maybe_clear_missed(q, txq);	/* 队列仍停:记下 MISSED/DRAINING */

		HARD_TX_UNLOCK(dev, txq);
	} else {				/* 包在 validate 中被丢弃 */
		if (root_lock)
			spin_lock(root_lock);
		return true;
	}

	if (root_lock)
		spin_lock(root_lock);

	if (!dev_xmit_complete(ret)) {
		/* Driver returned NETDEV_TX_BUSY - requeue skb */
		dev_requeue_skb(skb, q);
		return false;
	}

	return true;
```

- **qdisc 锁与驱动锁互斥**的约定:`qdisc_lock(q)` 与 `netif_tx_lock` 不能同时持有,否则 `netif_tx_lock()`(它会拿所有 `_xmit_lock`)与某个持有 `_xmit_lock` 又想拿 `qdisc_lock` 的路径会死锁。所以这里先放 `root_lock`,再 `HARD_TX_LOCK()`。
- `validate_xmit_skb_list()` 可能耗时(软件分段、校验和计算),放在锁外让其他 CPU 可以继续 `enqueue`。`again` 为真表示 xfrm 异步加密偷走了包,剩下的链表同样 `dev_requeue_skb()`。
- 队列被停/FROZEN 时不进驱动,而是 `qdisc_maybe_clear_missed()`:若此刻队列其实已经恢复就重新置 `MISSED`(否则这个 qdisc 可能永远没人再调度),否则置 `DRAINING`(让无锁 qdisc 的 `nolock_qdisc_is_empty()` 为假)。
- 驱动返回 `NETDEV_TX_BUSY` 时 `dev_requeue_skb()` 把链表放回 `gso_skb` **头部**,`dequeue_skb()` 下一轮优先重试,而且要等到 `txq` 不再 stopped。

### 4.4 `validate_xmit_skb()`:分段与回退的分叉点

`net/core/dev.c:4102(validate_xmit_skb)`(节选)

```c
	features = netif_skb_features(skb);
	skb = validate_xmit_vlan(skb, features);
	/* ... */
	if (netif_needs_gso(skb, features)) {
		struct sk_buff *segs;

		segs = skb_gso_segment(skb, features);
		if (IS_ERR(segs)) {
			goto out_kfree_skb;
		} else if (segs) {
			consume_skb(skb);
			skb = segs;
		}
	} else {
		if (skb_needs_linearize(skb, features) &&
		    __skb_linearize(skb))
			goto out_kfree_skb;

		if (skb->ip_summed == CHECKSUM_PARTIAL) {
			/* 把传输头对齐到 csum_start(隧道时对齐到内层) */
			if (skb->encapsulation)
				skb_set_inner_transport_header(skb,
							       skb_checksum_start_offset(skb));
			else
				skb_set_transport_header(skb,
							 skb_checksum_start_offset(skb));
			if (skb_csum_hwoffload_help(skb, features))
				goto out_kfree_skb;
		}
	}

	skb = validate_xmit_xfrm(skb, features, again);
```

- `netif_skb_features()`(`net/core/dev.c:3926`)算出的 `features` 是"设备能力 ∩ 本包可用能力",每包都要算一次,所以每一步(GSO 尺寸检查、`hw_enc_features`、`vlan_features`、`ndo_features_check`、`harmonize_features()`)都只是位运算与 `READ_ONCE`。
- 两个分支互斥:**分段**交给 `skb_gso_segment()`(分段后的每个段都已带正确校验和,`tcp_gso_segment()` 负责修正);**不分段**才可能需要线性化与软件校验和。`skb_csum_hwoffload_help()` 返回非零表示校验和计算失败(如 frag 不可写)。
- `skb_set_transport_header(skb, skb_checksum_start_offset(skb))` 把传输头对齐到 `csum_start`,因为驱动 TSO 用 `skb_transport_header()` 定位 TCP 头,而 `csum_start` 可能指向内层(隧道)。
- `harmonize_features()` 的"不能校验和就去掉 GSO"是分段卸载的安全网:`CHECKSUM_PARTIAL` 的 GSO 包交给不支持校验和的网卡会发出校验和错误的帧。

### 4.5 `__skb_gso_segment()`:分段前的准备

`net/core/gso.c:78(__skb_gso_segment)`(节选)

```c
	if (unlikely(skb_needs_check(skb, tx_path))) {
		/* We're going to init ->check field in TCP or UDP header */
		err = skb_cow_head(skb, 0);
		if (err < 0)
			return ERR_PTR(err);
	}

	if (features & NETIF_F_GSO_PARTIAL) {
		/* 只有 gso_partial_features 足以覆盖本包时才保留 PARTIAL 标记 */
		netdev_features_t partial_features = NETIF_F_GSO_ROBUST |
			skb->dev->features & skb->dev->gso_partial_features;
		if (!skb_gso_ok(skb, features | partial_features))
			features &= ~NETIF_F_GSO_PARTIAL;
	}

	SKB_GSO_CB(skb)->mac_offset = skb_headroom(skb);
	SKB_GSO_CB(skb)->encap_level = 0;
	SKB_GSO_CB(skb)->recursion_counter = 0;

	skb_reset_mac_header(skb);
	skb_reset_mac_len(skb);

	segs = skb_mac_gso_segment(skb, features);

	if (segs != skb && unlikely(skb_needs_check(skb, tx_path) && !IS_ERR(segs)))
		skb_warn_bad_offload(skb);
```

- `skb_needs_check()`:发送路径要求 `ip_summed` 为 `PARTIAL`/`UNNECESSARY`,否则要写 L4 校验和字段,先 `skb_cow_head()` 保证线性区可写。
- `SKB_GSO_CB` 保存在 `skb->cb` 的后半段(`SKB_GSO_CB_OFFSET`),不破坏前半段的 `qdisc_skb_cb`(`pkt_len` 在分段后仍被每个段继承,`tcp_gso_segment()` 把析构函数挪到末段也依赖它)。`encap_level`/`recursion_counter` 防止隧道嵌套过深。
- `skb_mac_gso_segment()`(`net/core/gso.c:32`)是"按 EtherType 查表"的通用层:`skb_network_protocol()` 剥掉 VLAN 后得到真正的 L3 协议号,`__skb_pull(vlan_depth)` 让 `skb->data` 指向 L3 头,在 `offload_base` 上找到 `gso_segment` 回调后调用,返回前 `__skb_push` 复位。`offload_base` 按 `priority` 排序(`dev_add_offload()` `net/core/gro.c:25`)。

### 4.6 `tso_build_hdr()`:每段头的最小改写

`net/core/tso.c:9(tso_build_hdr)`

```c
	int hdr_len = skb_transport_offset(skb) + tso->tlen;
	int mac_hdr_len = skb_network_offset(skb);

	memcpy(hdr, skb->data, hdr_len);
	if (!tso->ipv6) {
		struct iphdr *iph = (void *)(hdr + mac_hdr_len);

		iph->id = htons(tso->ip_id);
		iph->tot_len = htons(size + hdr_len - mac_hdr_len);
		tso->ip_id++;
	} else {	/* IPv6 只需改 payload_len */
		((struct ipv6hdr *)(hdr + mac_hdr_len))->payload_len =
			htons(size + tso->tlen);
	}
	hdr += skb_transport_offset(skb);
	if (tso->tlen != sizeof(struct udphdr)) {
		struct tcphdr *tcph = (struct tcphdr *)hdr;

		put_unaligned_be32(tso->tcp_seq, &tcph->seq);

		if (!is_last) {
			/* Clear all special flags for not last packet */
			tcph->psh = 0;
			tcph->fin = 0;
			tcph->rst = 0;
		}
	} else {	/* UDP GSO:只改长度字段 */
		udp_set_len_short((struct udphdr *)hdr, sizeof(struct udphdr) + size);
	}
```

- 一次 `memcpy` 复制 L2+L3+L4 头,然后只改三个字段:IPv4 的 `id`(逐段递增,对应 `inet_gso_segment()` 软件路径的行为)、`tot_len`(本段载荷 + 头长)、TCP `seq`。校验和**不改** —— 网卡在 TSO 时会为每段重算 IP/TCP 校验和(这就是为什么 TSO 依赖 `CHECKSUM_PARTIAL` 与校验和卸载)。
- `put_unaligned_be32()` 因为 `tcph->seq` 可能不在 4 字节对齐地址(头缓冲是驱动提供的)。
- 非末段清 `PSH`/`FIN`/`RST` 与 `tcp_gso_segment()` 中 `th->fin = th->psh = 0` 一致:这些标志只能出现在最后一段。

### 4.7 `napi_schedule_prep()` 与 `____napi_schedule()`:单实例轮询的保证

`net/core/dev.c:6874(napi_schedule_prep)`

```c
	unsigned long new, val = READ_ONCE(n->state);

	do {
		if (unlikely(val & NAPIF_STATE_DISABLE))
			return false;
		new = val | NAPIF_STATE_SCHED;

		/* Sets STATE_MISSED bit if STATE_SCHED was already set */
		new |= (val & NAPIF_STATE_SCHED) / NAPIF_STATE_SCHED *
						   NAPIF_STATE_MISSED;
	} while (!try_cmpxchg(&n->state, &val, new));

	return !(val & NAPIF_STATE_SCHED);
```

`net/core/dev.c:5083(____napi_schedule)` 随后(线程化 NAPI 分支之后)执行 `list_add_tail(&napi->poll_list, &sd->poll_list)`、记录 `list_owner`,并在 `!sd->in_net_rx_action` 时 `raise_softirq_irqoff(NET_RX_SOFTIRQ)`。

- `napi_schedule_prep()` 只在 `val` 原本没有 `SCHED` 时返回 `true`,所以 `poll_list` 里每个 napi 最多出现一次;已经有 `SCHED` 时置 `MISSED`,让正在轮询的 CPU 在 `napi_complete_done()` 时知道"还有新包"。`(val & SCHED) / SCHED * MISSED` 是无分支的位技巧。
- `____napi_schedule()` 必须关中断调用:硬中断可能在 `napi_schedule_prep()` 返回后、`list_add_tail()` 之前打断我们并再次 `napi_schedule()`(返回 `false`),若不关中断,`poll_list` 的操作会与 `net_rx_action()` 的 `list_splice_init()` 竞争。
- `in_net_rx_action` 为真时不再 `raise_softirq_irqoff()`,因为 `net_rx_action()` 在清掉该标志前会再检查一次 `poll_list`(见 4.8)。

### 4.8 `net_rx_action()`:预算、时间片与公平性

`net/core/dev.c:8093(net_rx_action)`(节选)

```c
	unsigned long time_limit = jiffies +
		usecs_to_jiffies(READ_ONCE(net_hotdata.netdev_budget_usecs));
	int budget = READ_ONCE(net_hotdata.netdev_budget);
	LIST_HEAD(list);
	LIST_HEAD(repoll);

start:
	sd->in_net_rx_action = true;
	local_irq_disable();
	list_splice_init(&sd->poll_list, &list);
	local_irq_enable();

	for (;;) {
		struct napi_struct *n;

		skb_defer_free_flush();

		if (list_empty(&list)) {
			if (list_empty(&repoll)) {
				sd->in_net_rx_action = false;
				barrier();
				/* ____napi_schedule() 可能在 in_net_rx_action
				 * 为真期间只挂链表未 raise,这里再查一次 */
				if (!list_empty(&sd->poll_list))
					goto start;
				if (!sd_has_rps_ipi_waiting(sd))
					goto end;
			}
			break;
		}

		n = list_first_entry(&list, struct napi_struct, poll_list);
		budget -= napi_poll(n, &repoll);

		if (unlikely(budget <= 0 ||
			     time_after_eq(jiffies, time_limit))) {
			WRITE_ONCE(sd->time_squeeze, sd->time_squeeze + 1);
			break;
		}
	}
```

- `list_splice_init()` 把 `poll_list` 搬到私有链表,这样新调度的 napi 挂到 `sd->poll_list`,不会被本轮立即处理(否则一个持续有包的队列会饿死其他队列);本轮剩余的 `list` 与需要重轮询的 `repoll` 最后 `list_splice_tail()` 到 `sd->poll_list` **之后**,与硬中断新挂入的按 FIFO 混合。
- `budget` 是**每次软中断**处理的总包数,`time_limit` 是墙钟上限;两者任一触发就 `time_squeeze++` 并退出,由 `__raise_softirq_irqoff(NET_RX_SOFTIRQ)` 续跑 —— 这给了 `ksoftirqd`/调度器介入的机会,避免软中断独占 CPU。
- `in_net_rx_action = false; barrier(); 再查 poll_list` 解决了"清标志后、退出前"的窗口:并发的 `____napi_schedule()` 看到标志为假会 raise 软中断,看到为真则只挂链表,而这里会再查一次。

### 4.9 `dev_gro_receive()`:分桶、回调与结果处理

`net/core/gro.c:497(dev_gro_receive)`(节选)

```c
	u32 bucket = skb_get_hash_raw(skb) & (GRO_HASH_BUCKETS - 1);
	/* ... */
	gro_list_prepare(&gro_list->list, skb);	/* 给同桶各链打 same_flow 标记 */

	/* 按 skb->protocol 在 offload_base 找到 ptype,没有则 goto normal */
found_ptype:
	skb_set_network_header(skb, skb_gro_offset(skb));
	skb_reset_mac_len(skb);
	/* ... 初始化 NAPI_GRO_CB(skb):flush = skb_has_frag_list(skb),count = 1 ... */

	pp = INDIRECT_CALL_INET(ptype->callbacks.gro_receive,
				ipv6_gro_receive, inet_gro_receive,
				&gro_list->list, skb);

	rcu_read_unlock();

	/* ... */
	same_flow = NAPI_GRO_CB(skb)->same_flow;
	ret = NAPI_GRO_CB(skb)->free ? GRO_MERGED_FREE : GRO_MERGED;

	if (pp) {
		skb_list_del_init(pp);
		gro_complete(gro, pp);
		gro_list->count--;
	}

	if (same_flow)
		goto ok;

	if (NAPI_GRO_CB(skb)->flush)
		goto normal;
	/* ... */
	NAPI_GRO_CB(skb)->age = jiffies;
	NAPI_GRO_CB(skb)->last = skb;
	if (!skb_is_gso(skb))
		skb_shinfo(skb)->gso_size = skb_gro_len(skb);
	list_add(&skb->list, &gro_list->list);
	ret = GRO_HELD;
```

- 哈希桶用 `skb_get_hash_raw()`(未归一化的原始 flow hash),只在同一个 `gro_node` 内比较,所以桶数少(8)也无妨。
- 没有注册 `gro_receive` 的协议(如 ARP)直接 `GRO_NORMAL`;`pp` 是回调链决定"要完成"的链(通常因为 `flush`),新包本身若 `same_flow` 则已被合并(`GRO_MERGED`/`GRO_MERGED_FREE`),否则成为新链头(`GRO_HELD`)。
- `skb_gro_offset()` 只是 `NAPI_GRO_CB(skb)->data_offset`,`skb_gro_pull()` 也只是加偏移 —— 在确定要保留(GRO_HELD)之前不做真正的 `pskb_may_pull()`,这是 GRO 快的原因;`gro_try_pull_from_frag0()`(`net/core/gro.c:463`)在保留前才把头部从 frag0 复制进线性区。

### 4.10 `tcp_gro_receive()`:序列号连续性

`net/ipv4/tcp_offload.c:290(tcp_gro_receive)`(节选)

```c
	p = tcp_gro_lookup(head, th);
	if (!p)
		goto out_check_final;

	th2 = tcp_hdr(p);
	flush = (__force int)((flags ^ tcp_flag_word(th2)) &
		  ~(TCP_FLAG_FIN | TCP_FLAG_PSH));
	flush |= (__force int)(th->ack_seq ^ th2->ack_seq);
	for (i = sizeof(*th); i < thlen; i += 4)
		flush |= *(u32 *)((u8 *)th + i) ^
			 *(u32 *)((u8 *)th2 + i);

	flush |= gro_receive_network_flush(th, th2, p);

	mss = skb_shinfo(p)->gso_size;

	/* ... */
	flush |= (ntohl(th2->seq) + skb_gro_len(p)) ^ ntohl(th->seq);
	flush |= skb_cmp_decrypted(p, skb);

	/* ... */
	if (flush || skb_gro_receive(p, skb)) {
		mss = 1;
		goto out_check_final;
	}

	tcp_flag_word(th2) |= flags & (TCP_FLAG_FIN | TCP_FLAG_PSH);
```

- 用 `flush` 累积所有差异位而不是一串 `if`,最后一次比较;`tcp_gro_lookup()` 用 `*(u32 *)&th->source ^ *(u32 *)&th2->source` 一次比较 4 字节端口对。
- 最核心的一行:`th2->seq + skb_gro_len(p) == th->seq` —— 链头 TCP 头的序号加上已聚合的 L4 长度必须等于新包序号,即**只合并严格连续的段**;乱序段交给协议栈处理。
- 合并成功后把新包的 `FIN`/`PSH` 或进链头(链头是最终交付上层的那个 skb),所以 `out_check_final` 里带这些标志的包会强制 flush,保证 flush 后上层的 skb 以带标志的段结尾。

### 4.11 `__netif_receive_skb_core()`:tap 与 `pt_prev`

`net/core/dev.c:6105(__netif_receive_skb_core)`(节选)

```c
	list_for_each_entry_rcu(ptype, &dev_net_rcu(skb->dev)->ptype_all,
				list) {
		if (unlikely(pt_prev))
			ret = deliver_skb(skb, pt_prev, orig_dev);
		pt_prev = ptype;
	}

	list_for_each_entry_rcu(ptype, &skb->dev->ptype_all, list) {
		if (unlikely(pt_prev))
			ret = deliver_skb(skb, pt_prev, orig_dev);
		pt_prev = ptype;
	}

skip_taps:
#ifdef CONFIG_NET_INGRESS
	if (static_branch_unlikely(&ingress_needed_key)) {
		bool another = false;

		nf_skip_egress(skb, true);
		skb = sch_handle_ingress(skb, &pt_prev, &ret, orig_dev,
					 &another);	/* 消耗 skb 前先投递 pt_prev */
		if (another)
			goto another_round;
		if (!skb)
			goto out;

		nf_skip_egress(skb, false);
		if (nf_ingress(skb, &pt_prev, &ret, orig_dev) < 0)
			goto out;
	}
#endif
```

末尾分发:

```c
	type = skb->protocol;

	/* 依次遍历:ptype_base 哈希桶 → netns ptype_specific(仅非 EXACT)
	 * → orig_dev->ptype_specific → skb->dev->ptype_specific */
	if (likely(!deliver_exact)) {
		deliver_ptype_list_skb(skb, &pt_prev, orig_dev, type,
				       &ptype_base[ntohs(type) & PTYPE_HASH_MASK]);
		/* ... */
	}
	/* ... */

	if (pt_prev) {
		*ppt_prev = pt_prev;	/* 最后一个交给调用者直接投递 */
	} else {
drop:
		/* ... kfree_skb_reason(skb, drop_reason) ... */
```

- `pt_prev` 是"待投递的处理器":遍历时只记指针,遇到下一个才投递上一个。这样即使有 3 个 tap + `ip_rcv`,skb 也只在 tap 之间 clone(`deliver_skb()` 递增引用,`packet_rcv()` 自己 `skb_clone` 或共享),而 `ip_rcv` 直接拿到引用计数为 1 的原 skb。
- `sch_handle_ingress()` 与 `nf_ingress()` 可能消耗 skb,它们传入 `&pt_prev` 是为了在消耗前先把积压的 tap 投递掉(`*pt_prev = NULL`),保证 tcpdump 能看到被 tc 丢掉的包。
- `deliver_ptype_list_skb()` 遍历四条链:全局哈希桶、netns 级 `ptype_specific`、`orig_dev` 与 `skb->dev` 的设备级链(分别是"在真实设备上注册"与"在 vlan/macvlan 等虚拟设备上注册")。`RX_HANDLER_EXACT` 时只走后两条。

### 4.12 `eth_type_trans()`:协议号与 `pkt_type`

`net/ethernet/eth.c:155(eth_type_trans)`

```c
	skb->dev = dev;
	skb_reset_mac_header(skb);

	eth = eth_skb_pull_mac(skb);
	eth_skb_pkt_type(skb, dev);

	if (unlikely(netdev_uses_dsa(dev)))
		return htons(ETH_P_XDSA);

	if (likely(eth_proto_is_802_3(eth->h_proto)))
		return eth->h_proto;

	sap = skb_header_pointer(skb, 0, sizeof(*sap), &skb->dev);
	res = (sap && *sap == 0xFFFF) ? htons(ETH_P_802_3) : htons(ETH_P_802_2);

	/* restore skb->dev in case it was mangled by skb_header_pointer(). */
	skb->dev = dev;
	return res;
```

- `skb_reset_mac_header()` 必须在 `skb_pull()` 之前:GRO(`compare_ether_header(skb_mac_header(p), ...)`)、`sch_handle_ingress()` 的 `__skb_push(skb, skb->mac_len)`、`dev_queue_xmit_nit()` 都依赖 `mac_header` 指向帧头。
- `skb_header_pointer(skb, 0, 2, &skb->dev)` 故意借用 `skb->dev` 字段当栈外缓冲(避免 `STACKPROTECTOR_STRONG` 的栈保护开销),用完再恢复 —— 一个以可读性换一点点性能的小技巧。
- 返回值就是 `skb->protocol`,由调用者(驱动)写回;`dev->header_ops->parse_protocol()`(`eth_header_parse_protocol()` `net/ethernet/eth.c:259`)是不改 skb 的只读版本。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_NET_INGRESS` / `CONFIG_NET_EGRESS` | 使能 `__netif_receive_skb_core()` 的 ingress 段 / `__dev_queue_xmit()` 的 egress 段(`ingress_needed_key`/`egress_needed_key` 静态分支);无用户可见提示,由 `CONFIG_NET_XGRESS`(tc clsact/tcx,`net/sched/Kconfig:347`、`net/sched/Kconfig:702` 选中)与 `CONFIG_NETFILTER_INGRESS`/`NETFILTER_EGRESS`(`net/netfilter/Kconfig:4`、`net/netfilter/Kconfig:12`)选中 | `net/Kconfig:49`、`net/Kconfig:52`、`net/Kconfig:55` |
| `CONFIG_RPS` | RPS/RFS:`get_rps_cpu()`、`enqueue_to_backlog()` 的跨 CPU 入队、`rps_cpus`/`rps_flow_cnt` sysfs、`rps_*` sysctl | `net/Kconfig:304` |
| `CONFIG_RFS_ACCEL` | aRFS:`set_rps_cpu()` 调 `ndo_rx_flow_steer()`、`rps_may_expire_flow()` | `net/Kconfig:312` |
| `CONFIG_XPS` | XPS:`get_xps_queue()`、`xps_cpus`/`xps_rxqs` sysfs、`skb->sender_cpu` 维护 | `net/Kconfig:324` |
| `CONFIG_NET_RX_BUSY_POLL` | 忙轮询(`busy_poll`/`busy_read` sysctl、`NAPI_STATE_IN_BUSY_POLL`),非 RT 默认开 | `net/Kconfig:349` |
| `CONFIG_BQL` | 字节队列限制:`netdev_queue.dql`、`QUEUE_STATE_STACK_XOFF`、`qdisc_avail_bulklimit()`、`byte_queue_limits` sysfs 目录 | `net/Kconfig:353` |
| `CONFIG_NET_FLOW_LIMIT` | backlog 的 per-flow 限流(`flow_limit_cpu_bitmap`、`flow_limit_table_len`) | `net/Kconfig:371` |
| `CONFIG_GRO_CELLS` | 隧道/IP-in-IP 用的 `gro_cells` 表(每 CPU napi + gro_node),被 `NET_IPIP`/`IPV6_SIT`/`XFRM`/`NET_IPGRE`/DSA 选中 | `net/Kconfig:464` |
| `CONFIG_DEBUG_NET` | 收发路径上的额外断言(`DEBUG_NET_WARN_ON_ONCE`、`__netif_receive_skb_core()` 中不再重置传输头以暴露 bug) | `net/Kconfig.debug:21` |
| `CONFIG_MAX_SKB_FRAGS` | 每个 `skb_shared_info` 的最大 frag 数(默认 17),决定 GRO 可聚合的 frags 上限 | `net/Kconfig:292` |
| `CONFIG_CGROUP_NET_PRIO` | 使能 `skb_update_prio()` | `net/core/dev.c:4412` |
| `CONFIG_SOCK_VALIDATE_XMIT` | 使能 `sk_validate_xmit_skb()`(设备 TLS 等) | `net/core/dev.c:4041` |
| `CONFIG_XFRM_OFFLOAD` | 使能 `validate_xmit_xfrm()` 与 `sch_direct_xmit()` 的 `again` 路径 | `net/xfrm/xfrm_device.c:115` |
| `CONFIG_PREEMPT_RT` | `xmit` 状态与 `skip_txqueue` 改存 `current->net_xmit`;`__napi_schedule_irqoff()` 走保存中断的版本 | `include/linux/netdevice.h:3715`、`net/core/dev.c:6907` |

| sysctl / 参数 | 默认值 | 影响点 |
| ------------- | ------ | ------ |
| `net.core.netdev_budget` | 300 | `net_rx_action()` 每次软中断的包预算 |
| `net.core.netdev_budget_usecs` | `2*USEC_PER_SEC/HZ` | `net_rx_action()` 的时间片(至少 2 jiffy) |
| `net.core.dev_weight` / `dev_weight_rx_bias` / `dev_weight_tx_bias` | 64 / 1 / 1 | `proc_do_dev_weight()`(`net/core/sysctl_net_core.c:316`)换算出 `dev_rx_weight`(NAPI `napi->weight`、`process_backlog()` 配额)与 `dev_tx_weight`(`__qdisc_run()` 配额) |
| `net.core.gro_normal_batch` | 8 | `gro_normal_one()` 攒够多少段才 `gro_normal_list()` |
| `net.core.netdev_max_backlog` | 1000 | `enqueue_to_backlog()` 的 `input_pkt_queue` 上限 |
| `net.core.qdisc_max_burst` | 1000 | `__dev_xmit_skb()` 的 `defer_list` 长度上限 |
| `net.core.netdev_tstamp_prequeue` | 1 | 为 1 时在 `netif_rx*()`/`netif_receive_skb_internal()` 入口打时间戳;为 0 时改在 `__netif_receive_skb_core()` 打 |
| `net.core.rps_sock_flow_entries` | 0 | RFS 全局流表大小 |
| `net.core.rps_default_mask` | 空 | 新建 RX 队列的默认 RPS CPU 掩码(每 netns) |
| `net.core.flow_limit_cpu_bitmap` / `flow_limit_table_len` | 0 / 4096 | `CONFIG_NET_FLOW_LIMIT` |
| `net.core.busy_poll` / `busy_read` | 0 | socket 忙轮询时长(`NAPI_STATE_IN_BUSY_POLL`,见 [04-net-socket.md](./04-net-socket.md)) |
| `net.core.txq_reselection_ms` | 0 | `sk_tx_queue_get()` 的队列缓存老化 |
| `net.core.skb_defer_max` | 128 | `skb_attempt_defer_free()` 每节点延迟释放链表上限 |
| 启动参数 `thread_backlog_napi` | 关 | backlog 以线程化 NAPI 运行(`use_backlog_threads()`) |

| 节点 | 内容 |
| ---- | ---- |
| `/proc/net/softnet_stat`(`softnet_seq_show()` `net/core/net-procfs.c:123`) | 每 CPU 一行:`processed`、`drop_counters`(backlog 丢包)、`time_squeeze`、`received_rps`、`flow_limit_count`、`input_qlen+process_qlen`、CPU 号、`input_qlen`、`process_qlen` |
| `/sys/class/net/<dev>/queues/rx-N/rps_cpus`、`rps_flow_cnt` | RPS CPU 掩码、每队列 RFS 流表大小(`net/core/net-sysfs.c:1131`) |
| `/sys/class/net/<dev>/queues/tx-N/xps_cpus`、`xps_rxqs` | XPS 映射(`net/core/net-sysfs.c:1826`、`net/core/net-sysfs.c:1896`) |
| `/sys/class/net/<dev>/queues/tx-N/byte_queue_limits/` | BQL 的 `limit`/`limit_max`/`limit_min`/`hold_time`(`net/core/net-sysfs.c:1690`) |
| `/sys/class/net/<dev>/queues/tx-N/tx_maxrate`、`trans_timeout` | 每队列限速与超时计数 |
| `/sys/class/net/<dev>/gro_flush_timeout`、`napi_defer_hard_irqs` | `napi_complete_done()` 的 GRO 延迟刷新与中断推迟(见 [02-net-device.md](./02-net-device.md)) |

## 6. 与其他模块的交互

- **sk_buff**:本文大量依赖 `skb->cb` 复用(`qdisc_skb_cb`/`napi_gro_cb`/`skb_gso_cb`)、`frag_list`/frags、`ip_summed` 三态、`skb_segment()` 与 `napi_consume_skb()`/`skb_attempt_defer_free()` 的释放路径,内部实现见 [01-net-skbuff.md](./01-net-skbuff.md)。
- **net_device 与 NAPI 注册**:`netif_napi_add()`/`napi_disable()`、`dev_activate()` 挂默认 qdisc、`dev_watchdog()`、`netdev_queue` 的创建与 `ndo_select_queue` 见 [02-net-device.md](./02-net-device.md);整体分层见 [00-net-overview.md](./00-net-overview.md)。
- **qdisc/tc**:`__dev_xmit_skb()` 只是 qdisc 的"驱动器",`enqueue`/`dequeue` 的具体策略、`TCQ_F_*` 标志含义、clsact 与 tcx 钩子(`sch_handle_egress()`/`sch_handle_ingress()`)见 [12-net-sched.md](./12-net-sched.md)。设备与队列的 netlink 配置(XPS/RPS 的 `rtnetlink` 接口)见 [05-net-netlink.md](./05-net-netlink.md)。
- **netfilter**:`nf_hook_egress()`/`nf_hook_ingress()` 只负责把包送进 `nf_hook_slow()`,钩子优先级与 verdict 语义见 [13-net-netfilter.md](./13-net-netfilter.md)。
- **IP 层**:`__netif_receive_skb_core()` 的终点 `ip_rcv()`/`ipv6_rcv()`、`inet_gso_segment()`/`inet_gro_receive()` 的 L3 部分、`ip_list_rcv` 批量入口见 [06-net-ip.md](./06-net-ip.md);发送侧 `ip_finish_output2()` → `neigh_output()` → `dev_queue_xmit()` 的衔接与路由见 [08-net-neighbour.md](./08-net-neighbour.md)。
- **TCP/UDP**:`tcp_gso_segment()`/`tcp_gro_receive()` 的判定依据(TSQ、`tcp_wfree`、AccECN)见 [09-net-tcp.md](./09-net-tcp.md);UDP GSO/UFO 回退与 UDP 隧道 GRO 见 [11-net-udp.md](./11-net-udp.md)。
- **XDP**:generic XDP 在 `__netif_receive_skb_core()` 最前面执行,`XDP_TX` 走 `generic_xdp_tx()` 绕过 qdisc;原生 XDP 在驱动 poll 之前执行,见 [14-net-xdp.md](./14-net-xdp.md)。
- **软中断与 per-CPU**:`NET_TX_SOFTIRQ`/`NET_RX_SOFTIRQ` 的触发与 `ksoftirqd` 兜底见 [08-softirq.md](../interrupt/08-softirq.md);`softnet_data`、`netdev_xmit` 的 per-CPU 访问模式与 RT 下的差异见 [55-percpu-sync.md](../sync/55-percpu-sync.md)。
- **XFRM**:`validate_xmit_xfrm()` 的硬件卸载与异步加密,以及 GRO 对 ESP-in-UDP 的处理,由 IPsec 文档覆盖。

## 7. 参考资料

- `Documentation/networking/segmentation-offloads.rst` —— TSO/GSO/GRO 的语义、`SKB_GSO_*` 与 `NETIF_F_*` 的对应关系、`NETIF_F_TSO_MANGLEID`
- `Documentation/networking/napi.rst` —— NAPI 的驱动 API 与 `napi_complete_done()` 契约
- `Documentation/networking/scaling.rst` —— RSS/RPS/RFS/XPS 的原理与配置
- `Documentation/networking/checksum-offloads.rst` —— `CHECKSUM_PARTIAL`/`UNNECESSARY`/`COMPLETE` 的语义
- `Documentation/networking/netdev-features.rst` —— `NETIF_F_*` 特性协商与 `ndo_features_check`
- `Documentation/networking/netdevices.rst`、`Documentation/networking/kapi.rst` —— 驱动 API:发送返回码、`netif_tx_stop_queue`、NAPI
- `Documentation/networking/multiqueue.rst` —— 多队列与 `ndo_select_queue`
- `Documentation/networking/timestamping.rst` —— 软件/硬件时间戳与 `SO_TIMESTAMPING`
- `Documentation/networking/net_cachelines/net_device.rst` —— `net_device` 字段的缓存行布局
- `Documentation/networking/ip-sysctl.rst` —— `net.core.*` sysctl 说明
- 相关文档(本系列):[00-net-overview.md](./00-net-overview.md)(整体架构)、[01-net-skbuff.md](./01-net-skbuff.md)(sk_buff 与 page_pool)、[02-net-device.md](./02-net-device.md)(net_device 与 NAPI 注册)、[05-net-netlink.md](./05-net-netlink.md)(rtnetlink)、[06-net-ip.md](./06-net-ip.md)(IP 层)、[08-net-neighbour.md](./08-net-neighbour.md)(邻居子系统,`eth_header_cache` 的使用者)、[09-net-tcp.md](./09-net-tcp.md)(TCP 与 TSQ)、[11-net-udp.md](./11-net-udp.md)(UDP GSO 与隧道 GRO)、[12-net-sched.md](./12-net-sched.md)(qdisc/tc)、[13-net-netfilter.md](./13-net-netfilter.md)(netfilter)、[14-net-xdp.md](./14-net-xdp.md)(XDP)
- 跨目录:[08-softirq.md](../interrupt/08-softirq.md)(`NET_TX`/`NET_RX` 软中断的调度)、[55-percpu-sync.md](../sync/55-percpu-sync.md)(per-CPU 数据与 `local_lock`)
