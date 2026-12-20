# 12 流量控制:qdisc、class 与 filter

> **对应源码**:`net/sched/sch_api.c`、`net/sched/sch_generic.c`、`net/sched/cls_api.c`、`net/sched/act_api.c`、`net/sched/sch_htb.c`、`net/sched/sch_fq_codel.c`、`net/sched/sch_ingress.c`、`net/sched/sch_frag.c`、`net/sched/sch_mq.c`、`net/core/dev.c`、`include/net/sch_generic.h`、`include/net/pkt_sched.h`、`include/net/pkt_cls.h`、`include/net/act_api.h`、`include/net/tcx.h`、`include/net/codel.h`、`include/net/codel_impl.h`、`include/uapi/linux/pkt_sched.h`、`include/uapi/linux/pkt_cls.h`
> **内核版本**:v7.3.9

## 1. 概述

Linux 的流量控制(traffic control,简称 tc)由三类可配置对象组成:**qdisc**(queueing discipline,排队规则)决定一个包**何时、以什么顺序**从设备队列发出;**class** 把一个有类(classful)qdisc 内部的流量切成若干彼此隔离的子流,每个 class 可以再挂自己的叶子 qdisc;**filter**(分类器)在入队时判断包属于哪个 class,并且可以附带 **action**(动作)对包做丢弃、标记、镜像、重定向等处理。三者在内核里都是"对象 + 操作表":`struct Qdisc` + `Qdisc_ops`/`Qdisc_class_ops`、`struct tcf_proto` + `tcf_proto_ops`、`struct tc_action` + `tc_action_ops`,而 `tcf_block`/`tcf_chain` 则是把分类器挂到 qdisc(或 class、或 ingress 钩子)上的容器。

本文讲的是这套**对象模型与控制面**:qdisc 如何分配、如何嫁接(graft)到设备或父 class、如何随设备 up/carrier 变化而激活与停用(`net/sched/sch_generic.c`);分类器与动作如何组织并在数据面被 `tcf_classify()`/`tcf_action_exec()` 执行(`net/sched/cls_api.c`、`net/sched/act_api.c`);rtnetlink 的 `RTM_*QDISC`/`RTM_*TCLASS`/`RTM_*TFILTER`/`RTM_*ACTION` 如何落到这些对象上(`net/sched/sch_api.c` 等);最后以 `fq_codel` 与 `HTB` 为例看一个真实 qdisc 如何用这套接口实现算法,并简述硬件 offload 的回调接口。qdisc 的数据面驱动器(`__dev_xmit_skb()`/`qdisc_run()`/`sch_direct_xmit()`)已在 [03-net-tx-rx.md](./03-net-tx-rx.md) 展开,这里只讲接口与调用关系。

```mermaid
flowchart TB
    subgraph CP[控制面:RTNL 下执行]
        NL["rtnetlink<br/>RTM_NEWQDISC / NEWTCLASS / NEWTFILTER / NEWACTION"]
        SA["sch_api.c<br/>tc_modify_qdisc() · tc_ctl_tclass()"]
        CA["cls_api.c<br/>tc_new_tfilter() · tc_ctl_chain()"]
        AA["act_api.c<br/>tc_ctl_action()"]
    end
    subgraph DEV[net_device]
        Q0["netdev_queue[0]<br/>.qdisc / .qdisc_sleeping"]
        QN["netdev_queue[n]<br/>.qdisc / .qdisc_sleeping"]
        IQ["ingress_queue<br/>.qdisc_sleeping = ingress/clsact"]
    end
    subgraph TREE[qdisc 树]
        ROOT["根 qdisc<br/>mq / pfifo_fast / fq_codel / htb ..."]
        C1["class 1:1(struct htb_class)"]
        L1["叶子 qdisc<br/>pfifo / fq_codel"]
        C2["class 1:2"]
        L2["叶子 qdisc"]
    end
    subgraph TC[分类器与动作]
        B0["tcf_block(qdisc 级)"]
        CH0["chain 0"]
        TP0["tcf_proto prio=1<br/>flower / u32 / bpf"]
        A0["tc_action *actions[]<br/>mirred · police · ct ..."]
        B1["tcf_block(class 级)"]
        CH1["chain 0 ... n"]
        TP1["tcf_proto"]
        B2["tcf_block(ingress/egress)<br/>可按 block index 共享"]
        CH2["chain 0"]
        TP2["tcf_proto"]
    end
    NL --> SA
    NL --> CA
    NL --> AA
    SA --> Q0
    SA --> IQ
    CA --> B0
    Q0 --> ROOT
    QN --> ROOT
    ROOT --> C1 --> L1
    ROOT --> C2 --> L2
    B0 --> CH0 --> TP0 --> A0
    C1 -.-> B1 --> CH1 --> TP1
    IQ -.-> B2 --> CH2 --> TP2
    TP2 -.-> A0
    TX["数据面:__dev_xmit_skb()"] -->|"q->enqueue()"| ROOT
    ROOT -->|"qdisc_run() → q->dequeue()"| DRV["sch_direct_xmit() → 驱动"]
    RX["__netif_receive_skb_core()"] -->|"sch_handle_ingress() → tc_run()"| TP2
    L1 -.->|"tcf_classify_qdisc()"| TP0
```

对象模型有三个容易混淆的点,先在这里点明:

- **`txq->qdisc` 与 `txq->qdisc_sleeping`**:前者是数据面实际解引用的 qdisc(`rcu_dereference_bh(txq->qdisc)`),后者是"链路 up 时应该生效"的 qdisc。设备 down 或 carrier 丢失时 `dev_deactivate()` 把 `txq->qdisc` 换成 `noop_qdisc`(所有包被丢弃并计数),但 `qdisc_sleeping` 保留用户配置;`dev_activate()` 再把它换回来。整个切换不需要重新分配 qdisc。
- **ingress/clsact 不是队列**:`ingress_qdisc_ops`/`clsact_qdisc_ops` 没有 `enqueue`/`dequeue`,它们借用一个伪 `netdev_queue`(`dev->ingress_queue`,`dev_ingress_queue_create()`)挂在设备上,只是为了复用 qdisc 的 handle、dump 与 rtnetlink 路径;真正的数据面入口是 `net/core/dev.c` 中的 `sch_handle_ingress()`/`sch_handle_egress()` → `tc_run()` → `tcf_classify()`。
- **旧名称与本版本的差异**(均已 `rg` 核实):v7.3.9 中只有 `pfifo_fast` 设置 `TCQ_F_NOLOCK`;`ingress_enqueue()`/`clsact_enqueue()`/`clsact_dequeue()` 已不存在(ingress 不再有"入队"概念);`Qdisc_ops` 没有 `detach` 回调,`graft`/`leaf`/`qlen_notify` 属于 `Qdisc_class_ops`;`struct Qdisc` 没有 `list`、`align`、`pkt_len`、`privid` 字段(`pkt_len` 在 `qdisc_skb_cb` 里,链表挂接用 `hash` 与 `next_sched`);`tcf_block` 没有 `exts`/`head` 字段。

## 2. 关键数据结构

### 2.1 总表

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct Qdisc` | 一个 qdisc 实例:`enqueue`/`dequeue`/`flags`/`ops`/`dev_queue`/`handle`/`parent`;运行时字段 `q`(通用 FIFO 队列)、`state`、`running`、`seqlock`、`gso_skb`、`skb_bad_txq`、`to_free`;统计 `bstats`/`qstats`/`cpu_bstats`/`cpu_qstats`/`rate_est`;`stab`、`refcnt`、`defer_list`/`defer_count` | `include/net/sch_generic.h:69` |
| `enum qdisc_state_t` / `QDISC_STATE_NON_EMPTY` | `__QDISC_STATE_SCHED`(已挂到 `output_queue`)、`DEACTIVATED`、`MISSED`、`DRAINING`;无锁 qdisc 用 `MISSED|DRAINING` 表示"非空" | `include/net/sch_generic.h:40`、`include/net/sch_generic.h:50` |
| `TCQ_F_*` | qdisc 标志位(见 2.2) | `include/net/sch_generic.h:75` |
| `struct qdisc_skb_head` | 类似 `sk_buff_head` 但 `skb->prev` 未定义:`head`/`tail`/`qlen`/`lock`;`Qdisc.q` 与 HTB 的 `direct_queue` 用它 | `include/net/sch_generic.h:62` |
| `struct qdisc_skb_cb` | 复用 `skb->cb`:`pkt_len`(线上字节数)、`pkt_segs`、`tc_classid`、`data[20]`(qdisc 私有区,`QDISC_CB_PRIV_LEN`)、`slave_dev_queue_mapping`、`post_ct*` | `include/net/sch_generic.h:455` |
| `struct tc_skb_cb` | 在 `qdisc_skb_cb` 之后追加 `drop_reason`、`zone`、`mru`;`tcf_set_drop_reason()`/`tcf_set_qdisc_drop_reason()` 共用这个槽位 | `include/net/sch_generic.h:1183` |
| `struct Qdisc_ops` | qdisc 类型操作表:`id`、`priv_size`、`static_flags`、`enqueue`/`dequeue`/`peek`、`init`/`reset`/`destroy`/`change`/`attach`、`change_tx_queue_len`/`change_real_num_tx`、`dump`/`dump_stats`、`ingress_block_set/get`、`egress_block_set/get`、`cl_ops`、`owner` | `include/net/sch_generic.h:308` |
| `struct Qdisc_class_ops` | 有类 qdisc 的操作表:`flags`、`select_queue`、`graft`、`leaf`、`qlen_notify`、`find`/`change`/`delete`/`walk`、`tcf_block`、`bind_tcf`/`unbind_tcf`、`dump`/`dump_stats` | `include/net/sch_generic.h:267` |
| `struct Qdisc_class_common` / `struct Qdisc_class_hash` | class 的公共头(`classid`、`filter_cnt`、`hnode`)与设备内 class 哈希表(`hash`/`hashsize`/`hashmask`/`hashelems`) | `include/net/sch_generic.h:646`、`include/net/sch_generic.h:652` |
| `struct qdisc_size_table` | stab(size table,尺寸表):`szopts`(`tc_sizespec`)+ `data[]`,引用计数后全局共享 | `include/net/sch_generic.h:53` |
| `struct qdisc_watchdog` | qdisc 用的 hrtimer:`timer` + `qdisc`,到期回调 `__netif_schedule(qdisc_root(wd->qdisc))` | `include/net/pkt_sched.h:61` |
| `struct mini_Qdisc` / `struct mini_Qdisc_pair` | ingress/clsact 数据面热路径的"迷你 qdisc":`filter_list`、`block`、per-CPU 统计;双缓冲切换 | `include/net/sch_generic.h:1504`、`include/net/sch_generic.h:1523` |
| `struct tcf_result` | 分类结果:`class`(有类 qdisc 的 class 指针)、`classid`;与 `goto_tp`(GOTO_CHAIN 的目标链表头)共用一个 union | `include/net/sch_generic.h:346` |
| `struct tcf_proto` | 一个"分类器协议实例":`next`(链表)、`root`(分类器私有根)、`classify`、`protocol`、`prio`、`ops`、`chain`、`lock`、`refcnt` | `include/net/sch_generic.h:427` |
| `struct tcf_proto_ops` | 分类器操作表:`kind`、`classify`/`init`/`destroy`、`get`/`put`/`change`/`delete`、`walk`、`reoffload`/`hw_add`/`hw_del`、`bind_class`、`tmplt_*`、`get_exts`、`dump`/`terse_dump`、`flags`(`TCF_PROTO_OPS_DOIT_UNLOCKED`) | `include/net/sch_generic.h:358` |
| `struct tcf_chain` | 过滤器链:`filter_chain_lock`、`filter_chain`(`tcf_proto` 单链表)、`index`、`refcnt`/`action_refcnt`、`explicitly_created`、`flushing`、`tmplt_ops`/`tmplt_priv` | `include/net/sch_generic.h:470` |
| `struct tcf_block` | 分类器容器:`chain_list`、`chain0`(chain 0 指针 + `filter_chain_list` 回调)、`index`(共享 block 的 id)、`q`、`classid`、`owner_list`、`flow_block`、`cb_lock`、`lock`、`useswcnt`/`offloadcnt`、`ports` | `include/net/sch_generic.h:486` |
| `struct tcf_exts` | 过滤器携带的动作列表:`actions[]`(`TCA_ACT_MAX_PRIO`=32)、`nr_actions`、`type`(`TCA_OLD_COMPAT`)、`net`、`miss_cookie_node`;`action`/`police` 把分类器私有属性号映射到通用动作属性 | `include/net/pkt_cls.h:237` |
| `struct tc_action` | 一个动作实例:`ops`、`type`、`idrinfo`、`tcfa_index`/`tcfa_refcnt`/`tcfa_bindcnt`、`tcfa_action`(控制动作)、`goto_chain`、`tcfa_bstats*`/`tcfa_lock`、`tcfa_flags`(`SKIP_HW`/`SKIP_SW`/`BIND`/...)、`in_hw_count` | `include/net/act_api.h:24` |
| `struct tc_action_ops` | 动作类型操作表:`kind`、`id`(`enum tca_id`,v7.3.9 中仍存在)、`size`、`act`、`dump`、`cleanup`、`lookup`、`init`、`walk`、`stats_update`、`get_dev`、`offload_act_setup` | `include/net/act_api.h:115` |
| `struct tcmsg` | tc 的 netlink 消息头:`tcm_ifindex`、`tcm_handle`、`tcm_parent`(共享 block 时别名 `tcm_block_index`)、`tcm_info`(高 16 位 prio、低 16 位 protocol) | `include/uapi/linux/rtnetlink.h:640` |
| `TC_H_*` | 句柄宏:`TC_H_MAJ`/`TC_H_MIN`/`TC_H_MAKE`/`TC_H_ROOT`/`TC_H_UNSPEC`/`TC_H_INGRESS`/`TC_H_CLSACT`/`TC_H_MIN_PRIORITY`/`TC_H_MIN_INGRESS`/`TC_H_MIN_EGRESS` | `include/uapi/linux/pkt_sched.h:68` |
| `TC_ACT_*` | 分类/动作 verdict:`OK`/`RECLASSIFY`/`SHOT`/`PIPE`/`STOLEN`/`QUEUED`/`REPEAT`/`REDIRECT`/`TRAP`,扩展 opcode `TC_ACT_JUMP`/`TC_ACT_GOTO_CHAIN` | `include/uapi/linux/pkt_cls.h:63` |
| `struct tc_ratespec` / `struct tc_sizespec` | 速率表(`cell_log`/`overhead`/`mpu`/`rate`/`linklayer`)与尺寸表参数(`tsize`/`cell_log`/`size_log`/`overhead`/`mtu`/`mpu`) | `include/uapi/linux/pkt_sched.h:91`、`include/uapi/linux/pkt_sched.h:102` |
| `enum tc_setup_type` | 硬件 offload 回调类型:`TC_QUERY_CAPS`、`TC_SETUP_BLOCK`、`TC_SETUP_ROOT_QDISC`、`TC_SETUP_QDISC_{MQPRIO,CBS,RED,PRIO,MQ,ETF,GRED,TAPRIO,ETS,TBF,FIFO,HTB}`、`TC_SETUP_CLS{U32,FLOWER,MATCHALL,BPF}`、`TC_SETUP_FT`、`TC_SETUP_ACT` | `include/linux/netdevice.h:963` |

### 2.2 `struct Qdisc` 的字段

`include/net/sch_generic.h:69` 的 `struct Qdisc` 按访问模式分成几组(内核用 `__cacheline_group_*` 标注):

- **类型相关(只读)**:`enqueue`/`dequeue` 是从 `ops` 复制出来的函数指针(`qdisc_alloc()` 中 `sch->enqueue = ops->enqueue`),数据面直接调用,省去一次 `ops->` 间接寻址;`flags` 初始值是 `ops->static_flags`;`limit` 是通用的"队列上限"(单位由 qdisc 决定:`pfifo`/`fq_codel`/`cake` 是包数,`bfifo`/TBF 用字节);`ops`、`handle`、`parent`、`depth`(嵌套深度,`qdisc_graft()` 限制 ≤ 7)、`dev_queue`(所属 `netdev_queue`,单队列/`TCQ_F_ONETXQUEUE` qdisc 固定一个)。
- **统计**:`bstats`(字节/包)、`qstats`(`qlen`/`backlog`/`drops`/`requeues`/`overlimits`)、`cpu_bstats`/`cpu_qstats`(`TCQ_F_CPUSTATS` 时 per-CPU)、`rate_est`(`TCA_RATE` 的速率估计器)。热路径上只更新 `qstats.backlog` 与 `q.qlen`,其余在 `qdisc_qstats_*()` 辅助函数里按需更新。
- **出队热路径(`Qdisc_write` 组)**:`q`(`qdisc_skb_head`,通用 FIFO,`qdisc_enqueue_tail()`/`qdisc_dequeue_head()` 操作它)、`state`(`__QDISC_STATE_*` 位图)、`running`(有锁 qdisc 的"正在运行"标志,必须在 `qdisc_lock` 下写)、`to_free`(出队时决定丢弃的包,`TCQ_F_DEQUEUE_DROPS`)。
- **调度相关(`Qdisc_read_mostly` 组)**:`gso_skb`(驱动 `NETDEV_TX_BUSY` 后由 `dev_requeue_skb()` 放回的包)、`next_sched`(挂在 `softnet_data.output_queue` 上)、`skb_bad_txq`(批量出队时队列号不一致的包)。
- **无锁与批量**:`seqlock`(`TCQ_F_NOLOCK` 的 `qdisc_run_begin()`/`qdisc_run_end()` 对它 `spin_trylock`,所以注释说它"与 busylock 同范围")、`defer_list`/`defer_count`(带锁 qdisc 的 llist 批量入队,见 03 篇 3.2)。
- **其余**:`stab`(`qdisc_size_table`,`qdisc_calculate_pkt_len()` 用)、`hash`(挂在 `net_device.qdisc_hash` 上)、`refcnt`(builtin qdisc 不计数)、`rcu`(经 `qdisc_free_rcu()` 释放)、`root_lock_key`(lockdep)、`privdata[]`(`ops->priv_size`,用 `qdisc_priv()` 取)。

`TCQ_F_*` 标志(`include/net/sch_generic.h:75`):

| 标志 | 含义 | 谁设置 |
| ---- | ---- | ------ |
| `TCQ_F_BUILTIN` | 静态 qdisc(`noop_qdisc`),不参与引用计数与销毁 | `noop_qdisc` 定义 |
| `TCQ_F_INGRESS` | ingress/clsact 伪 qdisc:不能作为 class 的子 qdisc,不进 qdisc hash | `ingress_qdisc_ops`/`clsact_qdisc_ops` 的 `static_flags` |
| `TCQ_F_CAN_BYPASS` | 空队列时允许 `__dev_xmit_skb()` 直接发送(无整形的 qdisc 才设;一旦挂了过滤器,`tc_new_tfilter()` 就清掉它) | `pfifo_fast_init()`、`fq_codel_init()` 等 |
| `TCQ_F_MQROOT` | 多队列根 qdisc(`mq`/`mqprio`):它不挂在任何 `txq->qdisc_sleeping` 上,`qdisc_root_sleeping_lock()` 找不到它,所以 `sch_tree_lock()` 改锁自己的锁;并且不允许 `TCA_RATE` | `mq_init_common()`、`mqprio_init()` |
| `TCQ_F_ONETXQUEUE` | 所有包都属于 `q->dev_queue`,`dequeue_skb()` 可以放心批量出队 | 单队列设备的 qdisc、`mq` 的子 qdisc |
| `TCQ_F_WARN_NONWC` | 已对"非工作 conserving"的 `dequeue()` 返回空的情况告警过一次(`qdisc_warn_nonwc()`) | 运行时 |
| `TCQ_F_CPUSTATS` | 使用 per-CPU 统计 | `pfifo_fast_ops`、ingress/clsact |
| `TCQ_F_NOPARENT` | 层次根:`qdisc_tree_reduce_backlog()` 到此为止 | 单队列根、`mq` 子 qdisc |
| `TCQ_F_INVISIBLE` | 默认 `dump` 不显示(自动创建的子 qdisc) | `qdisc_hash_add(q, invisible=true)` |
| `TCQ_F_NOLOCK` | 无锁 qdisc,用 `seqlock` 代替 `root_lock`;**v7.3.9 中仅 `pfifo_fast_ops.static_flags` 设置** | `pfifo_fast_ops` |
| `TCQ_F_OFFLOADED` | 已 offload 到硬件 | `qdisc_offload_dump_helper()` |
| `TCQ_F_DEQUEUE_DROPS` | `->dequeue()` 可能在 `to_free` 链上丢包(`fq_codel`、`cake`) | `fq_codel_init()`、`cake` |

### 2.3 `struct Qdisc_ops` 与 `struct Qdisc_class_ops`

`Qdisc_ops`(`include/net/sch_generic.h:308`)是每个 qdisc 类型一个的静态常量,`register_qdisc()`(`net/sched/sch_api.c:133(register_qdisc)`)把它们串成 `qdisc_base` 单链表,并做三项补默认值:`enqueue` 为空补 `noop_enqueue`,`dequeue` 为空补 `noop_dequeue`,`peek` 为空时:若也没有 `dequeue` 就补 `noop_dequeue`,有 `dequeue` 却没给 `peek` 视为非法(能延迟发送的 qdisc 必须实现 `peek`);`cl_ops` 非空时必须有 `find`/`walk`/`leaf`,有 `tcf_block` 就必须有 `bind_tcf`/`unbind_tcf`。几个回调的调用时机:

- `init(sch, opt, extack)`:qdisc 分配后、嫁接前,解析 `TCA_OPTIONS`;`qdisc_create_dflt()` 以 `opt = NULL` 调用它创建默认 qdisc。
- `attach(sch)`:根 qdisc 嫁接到设备时调用(`qdisc_graft()` 中 `new->ops->attach(new)`),只给 `mq`/`mqprio`/`taprio`/`htb`/多队列版 `cake` 这类需要"把子 qdisc 挂到每个硬件队列"的根 qdisc 使用;有 `attach` 的 qdisc 不走逐队列 `dev_graft_qdisc()` 的通用路径。
- `reset(sch)`:清空所有包但保留配置(`qdisc_reset()`);`destroy(sch)`:释放 `init` 分配的资源;`change(sch, opt, extack)`:修改参数(`qdisc_change()`)。
- `change_tx_queue_len`/`change_real_num_tx`:设备 `tx_queue_len` 或 `real_num_tx_queues` 变化时通知(`dev_qdisc_change_tx_queue_len()`、`dev_qdisc_change_real_num_tx()`)。
- `ingress_block_set/get`、`egress_block_set/get`:支持 `TCA_INGRESS_BLOCK`/`TCA_EGRESS_BLOCK` 共享 block 的 qdisc(ingress/clsact)。

`Qdisc_class_ops`(`include/net/sch_generic.h:267`)只对有类 qdisc 存在,`sch_api.c` 与 `cls_api.c` 通过它操作 class:`find(sch, classid)` 把 classid 变成不透明的 `unsigned long cl`;`change()`/`delete()` 创建/删除 class;`graft(sch, cl, new, &old, extack)` 把子 qdisc 嫁接到 class 上并返回旧的;`leaf(sch, cl)` 返回 class 当前叶子 qdisc(`qdisc_leaf()` 用它把 `parent = X:Y` 解析成 qdisc);`qlen_notify(sch, cl)` 在子 qdisc 变空时通知父类(HTB 用它把 class 移出活跃链表);`tcf_block(sch, cl, extack)` 返回 class 级的 `tcf_block`;`bind_tcf`/`unbind_tcf` 在过滤器引用 class 时增减引用(`qdisc_class_get()` 维护 `filter_cnt`);`walk()` 枚举所有 class 供 dump 与 `tc_bind_tclass()` 使用。

### 2.4 class 哈希表

有类 qdisc 不自己维护 class 查找表,而是内嵌 `struct Qdisc_class_hash`(HTB 是 `htb_sched.clhash`),每个 class 以 `struct Qdisc_class_common` 开头:

- `qdisc_class_hash_init()`(`net/sched/sch_api.c:733(qdisc_class_hash_init)`)分配 4 个桶;`qdisc_class_hash_insert()`(`net/sched/sch_api.c:753(qdisc_class_hash_insert)`)头插;`qdisc_class_hash_grow()`(`net/sched/sch_api.c:697(qdisc_class_hash_grow)`)在负载因子超过 0.75 时在 `sch_tree_lock()` 下扩容一倍并全部重新散列;`qdisc_class_find()`(`include/net/sch_generic.h:666`)按 `classid` 查找,`id == 0` 直接返回 `NULL`。散列函数 `qdisc_class_hash()` 对 id 做 `id ^= id >> 8; id ^= id >> 4` 再取掩码,把 major 的位混进低位,让 classid 的每一位都参与桶的选择。

### 2.5 分类器对象:`tcf_block` → `tcf_chain` → `tcf_proto`

```text
Qdisc / class / ingress 钩子
  └─ tcf_block                    (include/net/sch_generic.h:486)
       ├─ chain_list ──► tcf_chain 0 ──► tcf_chain 1 ──► ...
       │      (index=0 的链表头也缓存在 block->chain0.chain)
       │      chain->filter_chain ──► tcf_proto(prio=1) ──► tcf_proto(prio=10) ──► NULL
       │                                   tp->root: 分类器私有的规则树(u32 的 trie、flower 的 hash ...)
       │                                   每条规则 -> tcf_exts.actions[]
       ├─ owner_list:哪些 (qdisc, binder_type) 拥有这个 block(共享 block 可有多个)
       ├─ cb_lock + flow_block.cb_list:硬件 offload 驱动注册的回调
       └─ ports:共享 block 跟踪的 netdev(按 ifindex)
```

- **`tcf_block`**:一个 block 对应"一处可以挂过滤器的位置"——qdisc 自身、某个 class、ingress/clsact 的 ingress 侧或 egress 侧。`block->q` 指向拥有它的 qdisc(共享 block 为 `NULL`,所以 `tcf_bind_filter()` 对共享 block 直接返回,不能把过滤器绑定到 class);`block->index` 非零表示共享 block,`tcf_block_get_ext()`(`net/sched/cls_api.c:1479(tcf_block_get_ext)`)先用 `tcf_block_refcnt_get()` 在 netns 的 idr 里查找,找不到再 `tcf_block_create()` 并 `tcf_block_insert()` 登记。`block->classid` 记录最近一次过滤器请求的 parent。
- **`tcf_chain`**:block 内的过滤器链,`chain_index` 就是 `TC_ACT_GOTO_CHAIN` 跳转的目标。`refcnt` 与 `action_refcnt` 分开计:只被 action 的 goto 引用的链(`tcf_chain_get_by_act()`)对用户不可见(`tcf_chain_held_by_acts_only()`)。`filter_chain_lock` 保护 `filter_chain` 链表的修改;数据面用 `rcu_dereference_bh(tp->next)` 无锁遍历。`tcf_chain0_head_change()`(`net/sched/cls_api.c:540(tcf_chain0_head_change)`)在 chain 0 的链表头变化时回调所有注册者 —— ingress/clsact 用它把新的链表头写进 `mini_Qdisc_pair`(`mini_qdisc_pair_swap()`),`tcf_block_get()` 的默认回调把它写进 qdisc 的 `filter_list`。
- **`tcf_proto`**:同一链上"同一种分类器 + 同一优先级 + 同一协议"的实例,按 `prio` 数值**升序**挂在单链表上(`tcf_chain_tp_find()`(`net/sched/cls_api.c:2026`)从头找第一个 `prio >=` 请求值的位置插入),所以数值小的先匹配 —— 与 iproute2 的 `pref` 语义一致(`pref 1` 先于 `pref 10`);用户不给 prio 时 `tcf_auto_prio()` 从 0xC0000000 起递减分配。`classify` 是从 `ops->classify` 复制出来的快指针;`protocol` 是 `ETH_P_*`(`htons(ETH_P_ALL)` 表示匹配所有协议);`root` 是分类器私有的规则树;`lock` 供 `TCF_PROTO_OPS_DOIT_UNLOCKED` 的分类器保护自己的数据。
- **`tcf_result`**:分类器返回的结果。`classid` 是用户看到的 class 句柄,`class` 是通过 `bind_tcf()` 解析后的内核指针(直接放在结果里,数据面不需要再查哈希);`TC_ACT_GOTO_CHAIN` 时这个 union 被解释为 `goto_tp`(目标链的链表头)。
- **`tcf_exts`**:规则携带的动作列表。`actions[]` 最多 32 项(`TCA_ACT_MAX_PRIO`),`nr_actions` 是实际数量;`action`/`police` 是分类器各自的 nlattr 编号(例如 flower 用 `TCA_FLOWER_ACT`),`tcf_exts_validate_ex()` 据此解析动作;`type == TCA_OLD_COMPAT` 表示旧式 `police` 写法,`tcf_exts_dump()` 会按旧格式回填。

### 2.6 动作:`struct tc_action` 与 `struct tc_action_ops`

`struct tc_action`(`include/net/act_api.h:24`)既表示"被过滤器绑定的动作"也表示"通过 `RTM_NEWACTION` 独立创建、可被多个过滤器按 index 共享的动作":`tcfa_index` 是用户可见的 index,`tcfa_refcnt` 是总引用,`tcfa_bindcnt` 是被过滤器绑定的次数(`__tcf_action_put()` 只有在 refcnt 归零时才真正销毁,`__tcf_idr_release()` 在 `strict` 模式下拒绝删除仍被绑定的动作)。每个动作类型一个 `pernet` 的 `tcf_idrinfo`(`idr` + `lock`),所有动作实例按 `tcfa_index` 放在里面。`tcfa_action` 是 gact/police 这类动作要返回的"控制动作"(由 `TCA_GACT_PARMS.tcf_action` 等配置,典型值 `TC_ACT_SHOT`/`TC_ACT_OK`/`TC_ACT_RECLASSIFY`/`TC_ACT_GOTO_CHAIN`),`goto_chain` 是 `TC_ACT_GOTO_CHAIN` 对应的目标链(由 `tcf_action_check_ctrlact()` 在配置时解析并持有引用)。`tcfa_flags` 低 16 位留给用户(`TCA_ACT_FLAGS_NO_PERCPU_STATS`),高位是内核内部标志:`SKIP_HW`/`SKIP_SW`(只走软件或只走硬件)、`BIND`(由分类器创建而非独立创建)、`REPLACE`、`NO_RTNL`、`AT_INGRESS`/`AT_INGRESS_OR_CLSACT`。

`struct tc_action_ops`(`include/net/act_api.h:115`)的 `id` 字段在 v7.3.9 中仍然存在(`enum tca_id`,与 `kind` 字符串一一对应,`TCA_ID_*` 定义在 `include/uapi/linux/pkt_cls.h:120`),但内核内部几乎不用它:只在 `tcf_register_action()`(`net/sched/act_api.c:1026`)用 `act->id == a->id || strcmp(kind) == 0` 做类型唯一性检查;数据面与用户态都靠 `kind` 与 `ops->act` 函数指针(例如 `tc_act()` 的 retpoline 包装按指针比较)。`act(skb, a, res)` 在 RCU 读锁 + 关 BH 下执行,返回 `TC_ACT_*`。

### 2.7 uapi:句柄与 verdict

**句柄**(`include/uapi/linux/pkt_sched.h:68`):qdisc/class 的句柄是 32 位 `major:minor`。`TC_H_MAJ(h)` 是 qdisc 号(`X:0` 唯一标识一个 qdisc),`TC_H_MIN(h)` 是 class 号(`X:Y`,同一 qdisc 下唯一)。约定:`TC_H_ROOT`(0xFFFFFFFF)表示设备根;`TC_H_UNSPEC` 为 0;`TC_H_INGRESS`(0xFFFFFFF1)保留给 ingress/clsact,既当 parent 也当 handle(`qdisc_create()` 把它变成 `TC_H_MAKE(TC_H_INGRESS, 0)`),`TC_H_CLSACT` 是它的别名;`TC_H_MIN_PRIORITY`(0xFFE0)+ tc 号:mqprio 类设备与驱动用它约定"classid 直接指硬件 traffic class",驱动用 `tc_classid_to_hwtc()`(`include/net/sch_generic.h:708`)把 flower 规则的 classid 换算成 tc 号,核心发送路径的 priority→tc 映射则用 `netdev_get_prio_tc_map()`;`TC_H_MIN_INGRESS`/`TC_H_MIN_EGRESS`(0xFFF2/0xFFF3)是 clsact 的两个"伪 class",用来区分过滤器挂在 ingress block 还是 egress block。内核自动分配的 qdisc 号从 0x8000 起(`qdisc_alloc_handle()`,`net/sched/sch_api.c:776`),分类器优先级从 0xC0000000 起递减(`tcf_auto_prio()`)。

**verdict**(`include/uapi/linux/pkt_cls.h:63`):

| 值 | 名称 | 在分类器链 `__tcf_classify()` 中 | 在动作链 `tcf_action_exec()` 中 | 在 clsact `tc_run()` 的调用者 `sch_handle_ingress()`/`sch_handle_egress()` 中 |
| - | ---- | ---- | ---- | ---- |
| 0 | `TC_ACT_OK` | 返回给调用者:qdisc 用 `res.class` 选 class;clsact 置 `skb->tc_index = TC_H_MIN(res.classid)` 后继续正常路径 | 终止动作链 | 继续协议栈 |
| 1 | `TC_ACT_RECLASSIFY` | 从链头重新分类(最多 16 次,否则按 `SHOT` 丢) | 终止动作链 | 同 `OK` |
| 2 | `TC_ACT_SHOT` | 返回,调用者丢包并计数(`qdisc_qstats_drop()` / `mini_qdisc_qstats_cpu_drop()`) | 终止动作链 | `kfree_skb_reason()`,返回 `NULL`,`*ret = NET_RX_DROP`/`NET_XMIT_DROP` |
| 3 | `TC_ACT_PIPE` | — | 继续执行下一个动作 | — |
| 4 | `TC_ACT_STOLEN` | 返回 | 终止 | `consume_skb()`,返回 `NULL`,调用者按成功处理 |
| 5 | `TC_ACT_QUEUED` | 返回(qdisc 视为"被偷走",不计 drop) | 终止 | 同 `STOLEN` |
| 6 | `TC_ACT_REPEAT` | — | 重跑当前动作,最多 32 次 | — |
| 7 | `TC_ACT_REDIRECT` | `tcf_classify_qdisc()` 把它改成 `SHOT`(qdisc 过滤器不允许重定向) | 终止 | `skb_do_redirect()`;ingress 侧返回 `-EAGAIN` 表示"回到本设备重新入栈"(`another_round`) |
| 8 | `TC_ACT_TRAP` | 返回 | 终止 | 软件路径等价于 `STOLEN` |
| `1<<28` | `TC_ACT_JUMP` | — | 向后跳 N 个动作(低 9 位 `TCA_ACT_MAX_PRIO_MASK`,且不能超过动作总数) | — |
| `2<<28` | `TC_ACT_GOTO_CHAIN` | 跳到目标链的链表头继续分类,`last_executed_chain` 记录链号 | 把 `res->goto_tp` 设为目标链头后终止 | — |
| `TC_ACT_VALUE_MAX+1` | `TC_ACT_CONSUMED`(内核内部,`include/net/pkt_cls.h:12`) | — | 由 `act_mirred`(重定向的是原 skb 本身,所有权已交给目标设备)或 `act_ct`(包被 conntrack/flowtable 接管)返回,表示"包已被别处消费" | `consume_skb()`,返回 `NULL`,调用者按成功处理 |

表中 `TC_ACT_CONSUMED` 只在内核内部使用,用户态不能把它配成控制动作(`tcf_action_valid()` 拒绝);tcx BPF 程序的 `TCX_NEXT` 被 `tcx_action_code()` 映射成 `TC_ACT_UNSPEC`(`include/net/tcx.h:145`),而不是 `CONSUMED`。

## 3. 核心流程

### 3.1 qdisc 的生命周期:分配 → 初始化 → 嫁接 → 销毁

```text
qdisc_alloc(dev_queue, ops)                     net/sched/sch_generic.c:1021
  ├─ kzalloc(sizeof(Qdisc) + ops->priv_size)   私有区紧跟在结构体后面
  ├─ sch->flags = ops->static_flags;enqueue/dequeue 从 ops 复制
  ├─ TCQ_F_CPUSTATS → 分配 cpu_bstats / cpu_qstats
  └─ refcnt = 1,netdev_hold(dev)
        │
        ├─ qdisc_create_dflt()                 net/sched/sch_generic.c:1080
        │     bpf_try_module_get(ops) → qdisc_alloc → ops->init(sch, NULL) → 成功返回
        │     失败:qdisc_put()
        │
        └─ qdisc_create()                      net/sched/sch_api.c:1274(rtnetlink 路径)
              qdisc_lookup_ops(TCA_KIND) → qdisc_alloc → handle/parent/ONETXQUEUE
              → qdisc_block_indexes_set → qdisc_get_stab(TCA_STAB) → ops->init(TCA_OPTIONS)
              → gen_new_estimator(TCA_RATE) → qdisc_hash_add()
                    │
                    ▼
qdisc_graft()  把 new 挂到设备(parent == NULL)或某个 class      net/sched/sch_api.c:1108
                    │
                    ▼
qdisc_put() / qdisc_put_unlocked() → __qdisc_destroy()
                                   net/sched/sch_generic.c:1180 / :1198 / :1145
  ├─ qdisc_hash_del();qdisc_put_stab(stab);gen_kill_estimator()
  ├─ qdisc_reset():ops->reset + 清空 gso_skb/skb_bad_txq
  ├─ ops->destroy();qdisc_lock_uninit();bpf_module_put();netdev_put()
  └─ qdisc_free_rcu():call_rcu(qdisc_free_cb) 释放 per-CPU 统计与内存
```

几个要点:

- **引用计数**:`qdisc_refcount_inc/dec_if_one/inc_nz()` 对 `TCQ_F_BUILTIN` 直接返回,`noop_qdisc` 永远不会被释放。`dev->qdisc`、每个 `txq->qdisc_sleeping`、`cl->leaf.q`、过滤器请求(`__tcf_qdisc_find()` 用 `qdisc_refcount_inc_nz()`)各持一份引用。`qdisc_put_unlocked()` 用 `refcount_dec_and_rtnl_lock()`:只有在计数归零时才拿 RTNL,让无锁的过滤器请求在常见情况下不必加锁。
- **`qdisc_reset()` 与 `qdisc_purge_queue()`**:`qdisc_reset()`(`net/sched/sch_generic.c:1111`)调用 `ops->reset()` 后清空 `gso_skb`/`skb_bad_txq` 并把 `qlen`/`backlog` 归零,但不通知父类;`qdisc_purge_queue()`(`include/net/sch_generic.h:1093`)在此基础上调 `qdisc_tree_reduce_backlog()` 把减少的包数/字节数逐级上报给父 qdisc,这是"销毁或替换子 qdisc 时父类统计保持一致"的正确方式。
- **qdisc hash**:`qdisc_hash_add()`(`net/sched/sch_api.c:282`)只对非根、非 ingress 的 qdisc 生效,把 `q->hash` 挂到 `net_device->qdisc_hash`(以 handle 为键);`qdisc_lookup()`(`net/sched/sch_api.c:302`)先看根 qdisc 的 handle 是否匹配,再查哈希,最后查 ingress 队列;`qdisc_lookup_rcu()` 是 RCU 版本,供无锁过滤器请求使用。`mq_change_real_num_tx()` 在 `real_num_tx_queues` 变化时增删那些 handle 为 0 的默认子 qdisc。
- **`qdisc_tree_reduce_backlog()`**(`net/sched/sch_api.c:793`):沿 `sch->parent` 向上,直到 `TC_H_ROOT` 或 `TCQ_F_NOPARENT`;每一级用 `qdisc_lookup_rcu(TC_H_MAJ(parentid))` 找到父 qdisc,若子 qdisc 刚变空则调 `cops->qlen_notify()`,然后扣减父 qdisc 的 `qlen`/`backlog` 并累加 `drops`。HTB 的 `htb_qlen_notify()` 就靠它在子 qdisc 空时把 class 从 `row` 中移走。

### 3.2 设备与 qdisc 的粘合

```text
register_netdevice() ─► dev_init_scheduler()                 net/sched/sch_generic.c:1543
     所有 txq->qdisc = txq->qdisc_sleeping = &noop_qdisc;dev->qdisc = &noop_qdisc
     timer_setup(&dev->watchdog_timer, dev_watchdog)
                                │
 netif_open() / linkwatch(carrier on) ─► dev_activate()       net/sched/sch_generic.c:1329
     ├─ dev->qdisc == &noop_qdisc → attach_default_qdiscs()   :1267
     │     单队列或 IFF_NO_QUEUE:attach_one_default_qdisc() 每队列一个默认 qdisc
     │     多队列:qdisc_create_dflt(mq) + mq_attach() 每硬件队列一个子 qdisc
     ├─ !netif_carrier_ok(dev) → 返回,等 carrier-on 再激活
     └─ transition_one_qdisc() 每队列:清 DEACTIVATED,txq->qdisc = qdisc_sleeping
           若 qdisc 非空 netif_schedule_queue();需要时 netdev_watchdog_up()
                                │
 netif_close() / linkwatch(carrier off) / 改 qdisc ─► dev_deactivate_many()  :1416
     ├─ dev_deactivate_queue():置 DEACTIVATED,txq->qdisc = &noop_qdisc    :1365
     ├─ netdev_watchdog_down();synchronize_net()(等待 RCU 读者退出)
     ├─ reset_needed 时 dev_reset_queue():qdisc_reset(qdisc_sleeping)   include/net/sch_generic.h:739
     └─ while (some_qdisc_is_busy(dev)) schedule_timeout_uninterruptible(1)   :1381
                                │
 unregister_netdevice() ─► dev_shutdown()                     net/sched/sch_generic.c:1553
     shutdown_scheduler_queue():换回 &noop_qdisc 并 qdisc_put(旧的 sleeping qdisc)
     qdisc_put(dev->qdisc);dev->qdisc = &noop_qdisc
```

- **`dev_init_scheduler()`** 在设备注册时把所有队列(含 `ingress_queue`,如果 `CONFIG_NET_CLS_ACT` 下驱动调用了 `dev_ingress_queue_create()`)指向 `noop_qdisc`:此时设备尚未 up,任何发送都被 `noop_enqueue()` 丢弃并计入 `dev_core_stats_tx_dropped`。
- **`dev_activate()`**(`net/sched/sch_generic.c:1329`)是"进入活跃状态"的唯一入口:首次激活时 `attach_default_qdiscs()` 按 `default_qdisc_ops` 建默认 qdisc,`IFF_NO_QUEUE` 设备(loopback、veth、tunnel)用 `noqueue_qdisc_ops`,`ARPHRD_CAN` 用 `pfifo_fast`;多队列设备用 `mq_qdisc_ops` 作为根,`mq_attach()`(`net/sched/sch_mq.c:120(mq_attach)`)把 `mq_init_common()` 预先为每个硬件队列创建的子 qdisc 挂到 `txq->qdisc_sleeping`。如果默认 qdisc 创建失败(根仍是 `noop_qdisc`),回退到 `noqueue` 并打印告警。注意 carrier 未就绪时它只建 qdisc 不激活,等 linkwatch 再次调用。
- **`transition_one_qdisc()`**(`net/sched/sch_generic.c:1308`)是激活的实际动作:清 `__QDISC_STATE_DEACTIVATED`、`rcu_assign_pointer(dev_queue->qdisc, qdisc_sleeping)`、刷新 `trans_start`、若 qdisc 里有包就 `netif_schedule_queue()` 把它跑起来(停用期间积累的 backlog 不会丢)。`dev->qdisc` 指向根 qdisc,与 `txq[0]->qdisc_sleeping` 在单队列时是同一个对象。
- **`dev_deactivate_many()`** 先把所有队列切到 `noop_qdisc` 并标记 `DEACTIVATED`(`__dev_xmit_skb()` 看到该标记会把 `defer_list` 上的包全部丢弃),然后 `synchronize_net()` 等待正在进行的 `enqueue` 退出,`reset_needed` 时复位,最后轮询 `some_qdisc_is_busy()`(`qdisc_is_running()` 或 `__QDISC_STATE_SCHED` 置位)等所有 `qdisc_run()` 结束 —— 这里用 `schedule_timeout_uninterruptible(1)` 而不是等待队列,源码注释解释是为了不在热路径上加昂贵的检查。
- **`dev_graft_qdisc(dev_queue, qdisc)`**(`net/sched/sch_generic.c:1210`)是"换 qdisc"的原子操作:在旧 `qdisc_sleeping` 的 `root_lock` 下,`qdisc_sleeping = new`(`NULL` 表示 `noop_qdisc`),同时把数据面的 `dev_queue->qdisc` 设成 `&noop_qdisc` —— 新 qdisc 要等 `dev_activate()`/`transition_one_qdisc()` 才对数据面可见。返回旧 qdisc,调用者负责 `qdisc_put()`。
- **`dev_reset_queue()`**(`include/net/sch_generic.h:739`)对 `qdisc_sleeping` 加锁后 `qdisc_reset()`;对 `TCQ_F_NOLOCK` qdisc 额外加 `seqlock` 并清 `MISSED`/`DRAINING`。`dev_reset_queue` 以函数指针形式传给 `netdev_for_each_tx_queue()`。

### 3.3 默认 qdisc:`noop`、`noqueue`、`pfifo_fast`、`mq`

| qdisc | 定义 | 用途 |
| ----- | ---- | ---- |
| `noop_qdisc` | `net/sched/sch_generic.c:751` | 静态单例,`TCQ_F_BUILTIN`;`noop_enqueue()` 丢包并计数。设备未激活、队列被停用时数据面看到的就是它 |
| `noqueue_qdisc_ops` | `net/sched/sch_generic.c:783` | 无队列设备。`noqueue_init()` 把 `enqueue` 清成 `NULL`,`__dev_queue_xmit()` 以 `q->enqueue == NULL` 判定"无队列",直接 `dev_hard_start_xmit()` |
| `pfifo_fast_ops` | `net/sched/sch_generic.c:1003` | 默认 qdisc;三个 band 的 `skb_array` 环形队列,`TCQ_F_NOLOCK | TCQ_F_CAN_BYPASS | TCQ_F_CPUSTATS` |
| `mq_qdisc_ops` | `net/sched/sch_mq.c:304` | 多队列设备的默认根,自己不排队,每个硬件队列一个子 qdisc(`get_default_qdisc_ops()`:`real_num_tx_queues` 以内用 `default_qdisc_ops`,超出部分用 `pfifo_fast`) |

`default_qdisc_ops` 全局指针初始为 `pfifo_fast_ops`,由 `CONFIG_DEFAULT_NET_SCH`(`sch_default_qdisc()` 是 `late_initcall`)或 sysctl `net.core.default_qdisc` 通过 `qdisc_set_default()`(`net/sched/sch_api.c:221`)改写;`qdisc_lookup_default()` 找不到时 `request_module("sch-<name>")`。`pfifo_fast_enqueue()` 用 `sch_default_prio2band[skb->priority & TC_PRIO_MAX]`(`net/sched/sch_generic.c:793`,内容 `{1, 2, 2, 2, 1, 2, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1}`)选 band:优先级 6、7(`TC_PRIO_INTERACTIVE`/`TC_PRIO_CONTROL`)进 band 0;优先级 1、2、3、5(`TC_PRIO_FILLER`/`TC_PRIO_BULK` 等)进 band 2;优先级 0(`TC_PRIO_BESTEFFORT`)、4(`TC_PRIO_INTERACTIVE_BULK`)以及 8–15 进 band 1;`pfifo_fast_dequeue()` 从 band 0 开始顺序找,只有高优先级 band 空才轮到下一个;band 满时丢掉新入队的包(`skb_array_produce()` 失败即丢,tail-drop)。

### 3.4 发送入口与 qdisc 的关系(接口层)

03 篇 3.2/3.4 讲了 `__dev_xmit_skb()` 的实现,这里只列 qdisc 实现者需要遵守的契约:

- **`enqueue(skb, sch, to_free)`**:返回 `NET_XMIT_SUCCESS`(包已入队,`q.qlen`/`backlog` 已更新)或非零错误码;要丢的包挂在 `*to_free` 上(`__qdisc_drop()`),由 `__dev_xmit_skb()` 末尾 `tcf_kfree_skb_list()` 统一释放,避免 qdisc 在热路径上自己 `kfree_skb()`;被分类器"偷走"(`TC_ACT_STOLEN`/`QUEUED`/`TRAP`)时返回 `NET_XMIT_SUCCESS | __NET_XMIT_STOLEN`,让上层不计 drop(`net_xmit_drop_count()`)。
- **`dequeue(sch)`**:返回下一个要发的包或 `NULL`。`NULL` 不一定表示队列空(非工作 conserving 的 qdisc 只是想等),所以 `dequeue_skb()` 之后 `qdisc_restart()` 以 `sch_direct_xmit()` 的返回值决定是否继续,`qdisc_peek_dequeued()` 用 `gso_skb` 暂存"看一眼"的包。
- **锁**:数据面在 `qdisc_run()` 期间持有 `root_lock`(无锁 qdisc 用 `seqlock`),`enqueue`/`dequeue` 必须能在该锁下运行;配置路径用 `sch_tree_lock()`/`sch_tree_unlock()`(`include/net/sch_generic.h:616`)拿同一个锁。`sch_direct_xmit()` 调驱动前会释放 `root_lock`,所以 `qdisc_lock` 与 `netif_tx_lock` 永不同时持有。
- **`qdisc_run_begin()`/`qdisc_run_end()`**(`include/net/sch_generic.h:203`/`include/net/sch_generic.h:229`):有锁 qdisc 看着 `running` 字段;无锁 qdisc 对 `seqlock` `spin_trylock`,失败时置 `__QDISC_STATE_MISSED` 让持有者结束时重新调度。`qdisc_run_end()` 对 `TCQ_F_DEQUEUE_DROPS` 的 qdisc 把 `to_free` 链返回给调用者释放。

### 3.5 stab、`pkt_len` 与 watchdog

- **`pkt_len`**:`qdisc_pkt_len_segs_init()`(`net/core/dev.c:4201`)在进入发送路径时把 `skb->len`(加 GSO 段头重复部分)写入 `qdisc_skb_cb(skb)->pkt_len`,`qdisc_calculate_pkt_len()`(`include/net/sch_generic.h:939`)再按 `sch->stab` 换算。`__qdisc_calculate_pkt_len()`(`net/sched/sch_api.c:590`)的算法:`pkt_len = skb->len + overhead`,加上 `cell_align` 后右移 `cell_log` 得到槽位,槽位在表内就直接取 `data[slot]`,超出表则用 `data[tsize-1] * (slot / tsize) + data[slot % tsize]` 线性外推,最后左移 `size_log`;结果被夹在 `1..QDISC_PKT_LEN_MAX`(1 MiB,`include/net/pkt_sched.h:15`),防止恶意尺寸表让 DRR/ETS 的 deficit 循环不终止。所有 qdisc 的 `limit`/`backlog`/deficit 都以 `qdisc_pkt_len()` 为单位,`bstats_update()` 也按它计字节。
- **stab 的来源**:`qdisc_get_stab()`(`net/sched/sch_api.c:496`)解析 `TCA_STAB`(`TCA_STAB_BASE` 是 `tc_sizespec`,`TCA_STAB_DATA` 是 `u16[]`),与全局 `qdisc_stab_list` 比较后共享同一张表(`refcnt`),`qdisc_put_stab()` 归零时 `kfree_rcu`。只有根 qdisc(或 `mq` 根的直接子 qdisc —— 它们是各自队列的实际根,父 qdisc 带 `TCQ_F_MQROOT` 时豁免)可以带 stab,其他非根 qdisc 带 stab 会被 `qdisc_graft()` 拒绝。
- **`qdisc_watchdog`**(`include/net/pkt_sched.h:61`):非工作 conserving 的 qdisc(TBF、HTB、fq、netem、taprio 等)用它在"下一个可发送时刻"唤醒自己:`qdisc_watchdog_init()` 把 hrtimer 回调设为 `qdisc_watchdog()`(`net/sched/sch_api.c:621`),回调里 `__netif_schedule(qdisc_root(wd->qdisc))` 把根 qdisc 挂到 `output_queue`;`qdisc_watchdog_schedule_range_ns()` 在根 qdisc 已 `DEACTIVATED` 时不再武装定时器。

### 3.6 分类器:`tcf_classify()` 的遍历与 verdict

数据面三个入口都汇聚到 `tcf_classify()`(`net/sched/cls_api.c:1820(tcf_classify)`):

1. 有类 qdisc 在 `enqueue` 里调用 `tcf_classify_qdisc(skb, tp, &res, false)`(HTB、fq_codel、DRR 等),拿到 `res.class` 后把包交给该 class 的叶子 qdisc。
2. ingress/clsact 由 `tc_run()`(`net/core/dev.c:4505`)调用 `tcf_classify(skb, miniq->block, miniq->filter_list, &res, false)`,只用 verdict,不用 `res.class`。
3. 共享 block 的硬件 miss(`CONFIG_NET_TC_SKB_EXT`):硬件把未命中的包连同 `tc_skb_ext`(链号或 miss cookie)送上 CPU,`tcf_classify()` 从 `skb_ext_find(skb, TC_SKB_EXT)` 恢复"上次执行到哪条链",再调 `__tcf_classify()`。

`__tcf_classify()`(`net/sched/cls_api.c:1727`)沿 `tp->next` 遍历:先比较 `tp->protocol`(等于 `skb->protocol` 或 `ETH_P_ALL`),再调 `tc_classify()`(`include/net/tc_wrapper.h:154`)+ `tp->classify(skb, tp, res)`。分类器自己的 `classify()`(例如 `fl_classify`、`u32_classify`)在规则命中时先调 `tcf_exts_exec()` 执行动作,再返回 verdict:`TC_ACT_UNSPEC`(-1)表示"没匹配,继续下一个 `tcf_proto`",`>= 0` 则立即返回;`TC_ACT_RECLASSIFY` 回到 `orig_tp`,`TC_ACT_GOTO_CHAIN` 跳到 `res->goto_tp`;两者都把 `*last_executed_chain` 更新为新链号。`compat_mode` 为真的调用者(硬件 miss 重放、某些 qdisc)把 `RECLASSIFY` 当成普通返回值。

分类器的增删经 `tc_new_tfilter()`/`tc_del_tfilter()`/`tc_get_tfilter()`/`tc_dump_tfilter()`,链的增删经 `tc_ctl_chain()`/`tc_dump_chain()`(同在 `net/sched/cls_api.c`,`tc_filter_init()` 用 `rtnl_register_many()` 注册,`RTM_*TFILTER` 带 `RTNL_FLAG_DOIT_UNLOCKED`)。`tc_new_tfilter()` 的关键步骤:`__tcf_qdisc_find()`(`net/sched/cls_api.c:1195`)按 `tcm_parent` 找 qdisc 并 `qdisc_refcount_inc_nz()` 持引用(`tcm_ifindex == TCM_IFINDEX_MAGIC_BLOCK` 时直接用共享 block);`__tcf_block_find()` 拿 block;`tcf_chain_get(block, chain_index, create=true)` 拿链;`mutex_lock(&chain->filter_chain_lock)` 下 `tcf_chain_tp_find()` 定位 `tcf_proto`,不存在则 `tcf_proto_create()` 后 `tcf_chain_tp_insert_unique()` 插入(并发竞争时销毁自己新建的那个);然后 `tp->ops->change()` 创建规则(内部调 `tcf_exts_validate_ex()` 解析动作),成功后 `tfilter_notify()` 发 `RTM_NEWTFILTER`,`q->flags &= ~TCQ_F_CAN_BYPASS`(有过滤器后不能再旁路)。若 qdisc 或分类器不支持无锁(`QDISC_CLASS_OPS_DOIT_UNLOCKED`/`TCF_PROTO_OPS_DOIT_UNLOCKED`),整个函数在 `rtnl_lock()` 下执行。

### 3.7 动作:`tcf_action_exec()` 与动作对象管理

`tcf_exts_exec()`(`include/net/pkt_cls.h:357`)直接转调 `tcf_action_exec(skb, exts->actions, exts->nr_actions, res)`(`net/sched/act_api.c:1135`),后者是动作链的解释器:顺序执行 `actions[i]->ops->act()`,`TC_ACT_PIPE` 继续下一个,其他 verdict 终止;`TC_ACT_REPEAT` 重跑当前动作(最多 32 次);`TC_ACT_JUMP` 向后跳 N 个(最多跳 `TCA_ACT_MAX_PRIO` 次防止成环);`TC_ACT_GOTO_CHAIN` 通过 `tcf_action_goto_chain_exec()` 把 `res->goto_tp` 设为目标链头后终止,由 `__tcf_classify()` 接着跳。`tc_act_skip_sw()` 的动作(只走硬件)在软件路径直接跳过;`skb_skip_tc_classify()` 为真(IFB 设备对已经在真实设备 ingress 上分类过的包设置)整个动作链直接返回 `TC_ACT_OK`。

动作对象的创建有两条路:

- **独立动作**(`RTM_NEWACTION`,`tc_ctl_action()` → `tcf_action_add()`):用户给 index,`tcf_action_init_1()` → `a_o->init()`(如 `tcf_gact_init()`)内部用 `tcf_idr_check_alloc()`(`net/sched/act_api.c:877`)在 netns 的 `idr` 里查找或占位(先放 `ERR_PTR(-EBUSY)` 防止并发重复创建),再分配动作对象;之后可被多个过滤器按 index 引用(`ACT_P_BOUND`),引用时 `tcfa_bindcnt++`。
- **过滤器内联动作**(`TCA_FLOWER_ACT`/`TCA_U32_ACT` 等嵌套属性):`tcf_exts_validate_ex()`(`net/sched/cls_api.c:3429`)→ `tcf_action_init()`(`net/sched/act_api.c:1477`):第一遍 `tc_action_load_ops()` 解析每个嵌套属性的 `TCA_ACT_KIND` 并取模块引用,第二遍 `tcf_action_init_1()` 调 `a_o->init()` 创建/查找动作(`init_res` 记录 `ACT_P_CREATED`/`ACT_P_BOUND`),全部成功后 `tcf_idr_insert_many()` 一次性提交 idr —— 任何一步失败都不会留下半成品。

释放:`tcf_action_destroy()` 对每个动作调 `tcf_idr_release(a, bind)`(归零才真正 `cleanup`);调用者如 `tcf_action_put_many()` 在 `tcf_action_put()` 返回 1(动作已释放)时才 `module_put()`。`tcf_action_dump()` 把每个动作作为嵌套属性输出,`tcf_action_dump_old()` 是旧式 `police` 格式;`tcf_action_check_ctrlact()`(`net/sched/act_api.c:68`)在配置时校验控制动作的合法性,并为目标链取引用。

代表性动作(`kind`/`id` 已核实):

| `kind` | `TCA_ID_*` | 核心思想 |
| ------ | ---------- | ------- |
| `gact` | `TCA_ID_GACT` | 通用动作:按概率丢包/镜像,返回指定的控制动作 |
| `mirred` | `TCA_ID_MIRRED` | 把包镜像或重定向到另一设备(`tcf_mirred_dev`),ingress 上用 `skb_set_redirected()` |
| `police` | `TCA_ID_POLICE` | 令牌桶限速:超速则丢或标记(`TCA_POLICE_RESULT`),可用 `psample` 采样 |
| `pedit` | `TCA_ID_PEDIT` | 按 (offset, mask, value) 元组改写包头 |
| `vlan` | `TCA_ID_VLAN` | 弹出/添加/修改 VLAN 头 |
| `tunnel_key` | `TCA_ID_TUNNEL_KEY` | 设置/释放隧道元数据(`skb_tunnel_info`) |
| `ct` | `TCA_ID_CT` | 触发 netfilter conntrack/NAT(配合 flowtable 卸载),设置 `mru` 时触发 `sch_fragment()` |
| `sample` | `TCA_ID_SAMPLE` | psample 采样上送 |
| `bpf` | `TCA_ID_BPF` | 执行 `BPF_PROG_TYPE_ACT` 程序 |
| `skbedit` | `TCA_ID_SKBEDIT` | 改 `skb->priority`/`queue_mapping`/`mark`/`tc_index` |
| `skbmod` | `TCA_ACT_SKBMOD` | 改 MAC 头 |
| `csum` | `TCA_ID_CSUM` | 重算 L4 校验和 |
| `nat` | `TCA_ID_NAT` | 地址转换(遗留,推荐 `ct`) |
| `connmark` | `TCA_ID_CONNMARK` | 在 `skb->mark` 与 conntrack mark 之间复制/保存/恢复 |

### 3.8 ingress/clsact

ingress/clsact 的数据面由三部分拼成:

- **挂载点**:`ingress_init()`/`clsact_init()`(`net/sched/sch_ingress.c:77`/`net/sched/sch_ingress.c:243`)要求 `sch->parent == TC_H_INGRESS`/`TC_H_CLSACT`,`net_inc_ingress_queue()`(clsact 再 `net_inc_egress_queue()`)打开 `ingress_needed_key`/`egress_needed_key` 静态分支;然后 `tcx_entry_fetch_or_create()` 取得设备的 `tcx_entry`(它内嵌 BPF mprog 与 `miniq` 指针),`mini_qdisc_pair_init()` 把双缓冲的 `mini_Qdisc_pair` 挂到 `tcx_entry(entry)->miniq`;`tcf_block_get_ext()` 以 `FLOW_BLOCK_BINDER_TYPE_CLSACT_INGRESS`/`CLSACT_EGRESS` 取 block,并注册 `clsact_chain_head_change()` 作为 chain 0 的回调。**v7.3.9 中没有 `ingress_enqueue`/`clsact_enqueue`/`clsact_dequeue`**,也没有 `dev->miniq_ingress`:数据面直接从 `dev->tcx_ingress`/`dev->tcx_egress` 的 `tcx_entry` 读 `miniq`。
- **数据面**:`sch_handle_ingress()`(`net/core/dev.c:4579`)先 `qdisc_pkt_len_segs_init()`、`tcx_set_ingress(skb, true)`,有 tcx BPF 程序时先跑 `tcx_run()`(`net/core/dev.c:4558`,`TCX_NEXT` 才继续),然后 `tc_run()`:`miniq->filter_list` 为空、`tcf_sw_enabled_key` 关闭(没有任何软件过滤器)或 `tcf_block_bypass_sw()` 为真(block 的过滤器全部 offload)时直接返回 `TC_ACT_UNSPEC`,零分类开销;否则 `mini_qdisc_bstats_cpu_update()`、`tcf_classify()`。verdict 处理见 2.7 的表。egress 对称:`sch_handle_egress()`(`net/core/dev.c:4643`),区别只是 `TC_ACT_REDIRECT` 不需要 push L2 头。
- **过滤器更新时的平滑切换**:`tcf_chain0_head_change()` → `mini_qdisc_pair_swap()`(`net/sched/sch_generic.c:1626`):新链表头写进另一个 `mini_Qdisc`,等一个 RCU 宽限期(`start_poll_synchronize_rcu()`/`cond_synchronize_rcu()`),再 `rcu_assign_pointer(*p_miniq, miniq)`;旧的那份记录 `rcu_state`,下次再轮到它时才复用。热路径只读 `miniq->filter_list` 与 `miniq->block` 两个指针。
- **`sch_fragment()`**(`net/sched/sch_frag.c:89`):这是 IP 分片而不是 GSO 分段。`act_ct` 在 ingress 上处理 flowtable 卸载时,`nf_ct_handle_fragments()` 会把 `mru` 写进 `tc_skb_cb`;之后动作若调用 `tcf_dev_queue_xmit()`(`net/sched/act_api.c:33`)重定向出去,`sch_frag_xmit_hook()`(`net/sched/sch_frag.c:148`)发现 `skb->len > mru + hard_header_len` 就在每 CPU 的 `sch_frag_data` 里保存 L2 头、`qdisc_skb_cb`、VLAN 标签与目的路由,调 `ip_do_fragment()`/`ip6_fragment()`,每个分片由 `sch_frag_xmit()` 补回 L2 头与元数据后交给同一个 `xmit()`。

### 3.9 rtnetlink 配置路径

```mermaid
flowchart LR
    A["RTM_NEWQDISC / DELQDISC / GETQDISC"] --> MQ["tc_modify_qdisc() / tc_get_qdisc()<br/>sch_api.c"]
    A --> DQ["tc_dump_qdisc()"]
    B["RTM_NEWTCLASS / DELTCLASS / GETTCLASS"] --> CT["tc_ctl_tclass() / tc_dump_tclass()<br/>sch_api.c"]
    C["RTM_NEWTFILTER / DELTFILTER / GETTFILTER<br/>RTM_NEWCHAIN / DELCHAIN / GETCHAIN"] --> NT["tc_new_tfilter() / tc_del_tfilter() / tc_get_tfilter()<br/>tc_dump_tfilter() / tc_ctl_chain() — cls_api.c"]
    E["RTM_NEWACTION / DELACTION / GETACTION"] --> CA["tc_ctl_action() / tc_dump_action()<br/>act_api.c"]
    MQ --> QC["qdisc_create() → ops->init()"]
    MQ --> QG["qdisc_graft()"]
    QG --> DG["dev_graft_qdisc() / ops->attach() / cl_ops->graft()"]
    QG --> DA["dev_deactivate() … dev_activate()"]
    QC --> QH["qdisc_hash_add()"]
    CT --> CC["cl_ops->change() / cl_ops->delete() / cl_ops->walk()"]
    CC --> TB["tc_bind_tclass():tp->ops->bind_class() 重新绑定过滤器"]
    NT --> BL["__tcf_qdisc_find() → __tcf_block_find() → tcf_chain_get()"]
    BL --> TP["tcf_chain_tp_find() → tcf_proto_create() → tcf_chain_tp_insert_unique()"]
    TP --> CH["tp->ops->change() → tcf_exts_validate_ex() → tcf_action_init()"]
    CH --> CB["tc_setup_cb_add():tp->ops->reoffload() → ndo_setup_tc(TC_SETUP_CLS*)"]
    CA --> AI["tcf_action_init_1() → ops->init();tcf_idr_insert_many()"]
```

- **qdisc**:`tc_modify_qdisc()`(`net/sched/sch_api.c:1825`)先 `request_qdisc_module()` 按 `TCA_KIND` 自动加载模块,再在 `netdev_lock_ops()` 下调 `__tc_modify_qdisc()`(`net/sched/sch_api.c:1611`)。后者按 `tcm_parent` 分三种情况:`TC_H_ROOT` 替换根;`X:Y` 找到父 qdisc 后 `qdisc_leaf()` 得到该 class 当前的叶子 qdisc;`TC_H_INGRESS` 替换 ingress/clsact(`dev_ingress_queue_create()` 按需创建伪队列)。已有的 qdisc 若 `handle == 0`(默认 qdisc)被视为"不存在",允许直接替换;指定 handle 时要求 `TC_H_MIN == 0`、不能移动到其他 parent、`check_loop()` 防止把自己嫁接到自己的子孙上(`-ELOOP`)。走创建路径时 `qdisc_create()` 后立即 `qdisc_graft()`;走修改路径时 `qdisc_change()` 调 `ops->change()` 并换 stab/速率估计器。`NLM_F_CREATE`/`NLM_F_EXCL`/`NLM_F_REPLACE` 的组合决定了"改"还是"建",源码注释里有一段专门解释这个"API 上的洞"。
- **`qdisc_graft()`**(`net/sched/sch_api.c:1108`):见 4.4。class 级嫁接时要求父 qdisc 有 `cl_ops->graft`、子 qdisc 不能是 `noqueue`、非根不能带 stab、深度不超过 7;如果子 qdisc 是 `TCQ_F_NOLOCK` 而父不是,`qdisc_clear_nolock()` 把它降级为有锁。
- **class**:`tc_ctl_tclass()`(`net/sched/sch_api.c:2330`)→ `__tc_ctl_tclass()`(`net/sched/sch_api.c:2200`)把 `tcm_parent`/`tcm_handle` 中的 major 对齐后 `qdisc_lookup()`,再 `cops->find()`/`cops->change()`/`cops->delete()`;删除 class 后 `tc_bind_tclass(q, portid, clid, 0)`(`net/sched/sch_api.c:2176`)遍历该 qdisc 所有 block/链/proto,对每条规则调 `tp->ops->bind_class()` 把指向被删 class 的过滤结果清零;新建 class 时用 `new_cl` 做"反向绑定"。`tc_dump_tclass()` 对每个 qdisc 调 `cl_ops->walk()`。
- **注册**:`pktsched_init()`(`net/sched/sch_api.c:2537`)是 `subsys_initcall`,`rtnl_register_many(psched_rtnl_msg_handlers)` 注册 `RTM_{NEW,DEL,GET}QDISC` 与 `RTM_{NEW,DEL,GET}TCLASS`(v7.3.9 没有 `tc_init()`,也没有直接调用 `rtnl_register()`),并注册 `pfifo_fast`/`pfifo`/`bfifo`/`pfifo_head_drop`/`mq`/`noqueue`;`tc_filter_init()`(cls_api.c)与 `tc_action_init()`(act_api.c)各自注册过滤器、链与动作的处理器。

### 3.10 代表性 qdisc:fq_codel

fq_codel = **按流哈希的 FIFO 队列数组** + 每个流一个 **CoDel** 控制器 + 流之间的 **DRR(deficit round robin)** 调度。

- **流表**:`fq_codel_init()`(`net/sched/sch_fq_codel.c:508`)默认 `flows_cnt = 1024`、`limit = 10240` 包、`memory_limit = 32 MiB`、`drop_batch_size = 64`、`quantum = MTU`(夹在 256..`FQ_CODEL_QUANTUM_MAX`)、`target = 5 ms`、`interval = 100 ms`、`ecn = true`,并置 `TCQ_F_CAN_BYPASS | TCQ_F_DEQUEUE_DROPS`。每个 `fq_codel_flow` 只有 64 字节:`head`/`tail`、`flowchain`(挂在 `new_flows` 或 `old_flows` 上)、`deficit`、`cvars`(CoDel 状态)。入队时间戳存在 `qdisc_skb_cb(skb)->data` 里(`codel_set_enqueue_time()`,`include/net/codel_qdisc.h:72`)。
- **分类**:`fq_codel_classify()`(`net/sched/sch_fq_codel.c:76`)先看 `skb->priority` 是否是 `major == 自己 handle` 且 `1 <= minor <= flows_cnt`,是则直接当流号;否则有外部过滤器就 `tcf_classify_qdisc()` 取 `res.classid` 的 minor;再否则 `reciprocal_scale(skb_get_hash(), flows_cnt)`。
- **入队**:`fq_codel_enqueue()`(`net/sched/sch_fq_codel.c:185`)把包追加到流的 FIFO,新流进 `new_flows` 且 `deficit = quantum`;超过 `limit` 或 `memory_limit` 时 `fq_codel_drop()`(`net/sched/sch_fq_codel.c:137`)线性扫描 `backlogs[]` 找最胖的流,一次从它队首丢到"剩一半"为止(最多 `drop_batch_size` 个),摊薄扫描成本;若丢的正是当前流,返回 `NET_XMIT_CN`。
- **出队**:`fq_codel_dequeue()` → `__fq_codel_dequeue()`(`net/sched/sch_fq_codel.c:284`):先服务 `new_flows`,再服务 `old_flows`;`deficit <= 0` 的流补 `quantum` 并移到 `old_flows` 尾部;否则对该流调 `codel_dequeue()`(`include/net/codel_impl.h:151`):用"队头包的逗留时间(sojourn)"是否持续超过 `target` 达 `interval` 来判断是否该进入丢包状态,丢包间隔按 `interval / sqrt(count)` 递减(`codel_Newton_step()` 用倒数平方根的牛顿迭代避免开方与除法),能标记 ECN 就标记而不丢(`ecn_mark`),否则丢队头(`drop_func()` → `qdisc_dequeue_drop()`,这就是 `TCQ_F_DEQUEUE_DROPS` 的用法)。`ce_threshold` 启用时逗留时间超过阈值的包直接标 CE(`ce_mark`),可选按 DSCP 位掩码过滤。出一个包后 `deficit -= pkt_len`,流空了就 `list_del_init`。
- **变更**:`fq_codel_change()`(`net/sched/sch_fq_codel.c:405`)在 `sch_tree_lock()` 下改参数,新 `limit`/`memory_limit` 更小时用 `qdisc_dequeue_internal()` 从队头多丢一些包并 `qdisc_tree_reduce_backlog()` 上报。

### 3.11 代表性 qdisc:HTB

HTB(Hierarchical Token Bucket,层次令牌桶)用 **class 树 + 两套令牌桶(rate/ceil)+ DRR + 事件优先队列** 实现"保证带宽 + 允许借用"的层次整形。

- **class**:`struct htb_class`(`net/sched/sch_htb.c:94`)以 `Qdisc_class_common` 开头(进 `htb_sched.clhash`),字段有 `rate`/`ceil`(`psched_ratecfg`,已预算好倒数乘法)、`buffer`/`cbuffer`(令牌桶深度)、`level`(叶子 0,根 `TC_HTB_MAXDEPTH - 1`)、`parent`、`prio`(0..`TC_HTB_NUMPRIO - 1`,8 个优先级)、`quantum`(DRR 配额)、`tokens`/`ctokens`/`t_c`(当前令牌与时间戳)、`cmode`(`HTB_CANT_SEND`/`HTB_MAY_BORROW`/`HTB_CAN_SEND`)、`prio_activity`、`node[]`(自身或 feed 树的 rb 节点)、`pq_node`(等待事件队列的节点);叶子另有 `leaf.q`(子 qdisc)与 `leaf.deficit[]`。
- **全局**:`struct htb_sched`(`net/sched/sch_htb.c:150`)有 `clhash`、`defcls`(默认 class)、`rate2quantum`、`direct_queue`/`direct_qlen`(`X:0` 直通流量,不整形)、`hlevel[TC_HTB_MAXDEPTH]`(每层一个 `wait_pq` 事件红黑树 + `hprio[8]` 的 row/feed 树)、`row_mask[]`、`near_ev_cache[]`、`watchdog`、`work`(`htb_work_func` 在事件太多时把剩余工作推到工作队列)。
- **分类**:`htb_classify()`(`net/sched/sch_htb.c:220`):`skb->priority == handle` → `HTB_DIRECT`;`skb->priority` 是叶子 class → 直接用;否则从 qdisc(或某个内节点)的 `filter_list` 调 `tcf_classify_qdisc()`,沿 `res.class` 的 `parent` 向上找内节点的过滤器,最多 8 跳;都没命中用 `defcls`,再不行走 `direct_queue`。过滤器返回 `SHOT`/`STOLEN` 等则丢包或"偷走"。
- **入队**:`htb_enqueue()`(`net/sched/sch_htb.c:625`)把包交给 `cl->leaf.q->enqueue()`(叶子 qdisc 通常是 `pfifo`),成功后 `htb_activate()`(`net/sched/sch_htb.c:599`):若 class 尚未活跃,`prio_activity = 1 << prio` 并 `htb_activate_prios()`:class 自己是 `HTB_CAN_SEND` 就直接加入本层的 row 树;否则沿 parent 链向上,把它加进每个处于 `HTB_MAY_BORROW`(自己额度用完、需要向上借)的祖先的 feed 树,直到遇到一个 `HTB_CAN_SEND` 的祖先,把它加入那一层的 row 树。
- **出队**:`htb_dequeue()`(`net/sched/sch_htb.c:945`)先发 `direct_queue`;否则对每一层(level 0 → 根):`htb_do_events()` 处理 `wait_pq` 里到期的 class(令牌恢复到可以发送的时刻,`htb_change_class_mode()` 改变模式并把它移回/移出 feed 树),再按 `row_mask` 从高优先级到低优先级调 `htb_dequeue_tree()`(`net/sched/sch_htb.c:879`):`htb_lookup_leaf()` 沿 feed 树找当前轮到的叶子,`cl->leaf.q->dequeue()`;`deficit[level] -= pkt_len`,减到负数就补 `quantum` 并把 feed 树的指针移到下一个 class(DRR);叶子空了 `htb_deactivate()`;最后 `htb_charge_class()`(`net/sched/sch_htb.c:703`)把这个包的字节数按 `ceil` 令牌桶(`htb_accnt_ctokens()`)记到叶子和所有祖先上,按 `rate` 令牌桶(`htb_accnt_tokens()`)只记到借出带宽的那一层及更高层,然后 `htb_class_mode()`(`net/sched/sch_htb.c:539`)重算每个祖先的模式(`ctokens < 0` 不能发;`tokens >= 0` 可按自己的 rate 发;否则只能借)。所有层都取不到包时,`qdisc_watchdog_schedule_ns(next_event)` 在最近的令牌恢复时刻唤醒。模块参数 `htb_hysteresis` 开启模式切换的迟滞(`htb_lowater()`/`htb_hiwater()`)以减少状态切换。
- **配置**:`htb_init()`(`net/sched/sch_htb.c:1055`)解析 `TCA_HTB_INIT`(`tc_htb_glob`:`rate2quantum`、`defcls`),带 `TCA_HTB_OFFLOAD` 时走硬件 offload(`htb_offload()` → `ndo_setup_tc(TC_SETUP_QDISC_HTB)`,叶子 class 直接对应硬件队列);`htb_change_class()`(`net/sched/sch_htb.c:1765`)创建/修改 class:叶子 class 第一次创建时用 `qdisc_create_dflt(pfifo_qdisc_ops)` 建叶子 qdisc;若给已有叶子的 class 添加子 class,就把这个 class 变成内节点(`htb_parent_to_leaf()` 的逆操作:`level` 提升、`leaf.q` 清空)。`htb_rate_est` 模块参数可为每个 class 默认挂速率估计器。

### 3.12 其他 qdisc 一览

| qdisc | 定义位置 | 结构 | 核心思想 |
| ----- | -------- | ---- | ------- |
| `fq` | `net/sched/sch_fq.c:1379` | 无类,流哈希 | 按流 pacing(每个流独立发送时刻)+ 可选 `rate`/`maxrate`;用 `qdisc_watchdog` 控制下一次可发时刻 |
| `cake` | `net/sched/sch_cake.c:3244` | 有类(`cake_class_ops`,class 是 tin) | Common Applications Kept Enhanced:flow isolation + 多种队列管理(cobalt/fq_codel 风格)+ 带宽整形 + ACK 过滤/NAT 补偿等;`TCQ_F_DEQUEUE_DROPS`;多队列版本 `cake_mq_qdisc_ops` |
| `taprio` | `net/sched/sch_taprio.c:2551` | 有类 | 时间感知整形(TSN):按门控列表(gate control list)在时间片内允许某些 traffic class 的队列发送;软件模式靠 `qdisc_watchdog`,全卸载模式(`TCA_TAPRIO_ATTR_FLAGS` 的 `TCA_TAPRIO_ATTR_FLAG_FULL_OFFLOAD`)只是把配置下给硬件 |
| `mqprio` | `net/sched/sch_mqprio.c:768` | 有类 | 多队列优先级:把 `num_tc` 个 traffic class 映射到硬件队列区间(`tc_to_txq[]`),自身不排队;`hw 1` 时 `ndo_setup_tc(TC_SETUP_QDISC_MQPRIO)` 让硬件做 prio;支持帧抢占(`TCA_MQPRIO_TC_ENTRY_FP`) |
| `netem` | `net/sched/sch_netem.c:1402` | 有类(`netem_class_ops`,唯一子 class) | 网络模拟:延迟(`qdisc_watchdog`)、抖动、丢包/相关丢包、乱序、重复、损坏、速率限制(内嵌 TBF) |
| `drr` | `net/sched/sch_drr.c:475` | 有类 | Deficit Round Robin:每个 class 一个 `quantum`,轮到时 `deficit += quantum`,发到 `deficit < 0` 为止 |
| `tbf` | `net/sched/sch_tbf.c:608` | 无类 | 令牌桶限速(`psched_l2t_ns()` 按字节数换算时间),超速则丢/标记 |
| `prio`/`qfq`/`ets`/`cbs`/`etf`/`red`/`gred`/`codel`/`fq_pie`/`pie`/`hhf`/`sfb`/`choke`/`hfsc`/`sfq` | `net/sched/` 下同名文件 | 多为有类 | 严格优先级、QFQ、ETS、CBS(信用整形)、ETF(最早截止时间)、RED/GRED、单流 CoDel、PIE 系列、HHF、SFB、CHOKe、HFSC、SFQ |

### 3.13 硬件 offload 接口(简述)

offload 的统一入口是 `net_device_ops->ndo_setup_tc(dev, enum tc_setup_type type, void *type_data)`,前提是设备带 `NETIF_F_HW_TC`(`tc_can_offload()`,`include/net/pkt_cls.h:705`)。qdisc 侧的三个辅助函数在 `net/sched/sch_api.c`:

- `qdisc_offload_dump_helper()`(`net/sched/sch_api.c:833`):在 dump 时向驱动重放配置(`TC_SETUP_QDISC_*`),成功则置 `TCQ_F_OFFLOADED`,`tc qdisc show` 显示的 `hw_offload` 标志(`TCA_HW_OFFLOAD`)就来自它。
- `qdisc_offload_graft_helper()`(`net/sched/sch_api.c:854`):qdisc 被嫁接/删除时通知驱动(`sch`、`new`、`old` 三者中有任一已 offload 时才把错误报告给用户)。
- `qdisc_offload_query_caps()`(`net/sched/sch_api.c:883`):`TC_QUERY_CAPS` 查询驱动能力(taprio/mqprio 用它判断是否支持 `queueMaxSDU`、帧抢占等)。

根 qdisc 变化时 `qdisc_offload_graft_root()`(`net/sched/sch_api.c:900`)发 `TC_SETUP_ROOT_QDISC`(`tc_root_qopt_offload`,`TC_ROOT_GRAFT`),让驱动知道整棵树被替换。过滤器与 block 的 offload 走 `cls_api.c`:`tcf_block_offload_bind()`(`net/sched/cls_api.c:870`)发 `TC_SETUP_BLOCK`(`flow_block_offload`,命令 `FLOW_BLOCK_BIND`/`UNBIND`,驱动通过 `flow_block_cb_list` 回调注册到 `block->cb_list`);每条规则增删时 `tc_setup_cb_add()`/`tc_setup_cb_replace()`/`tc_setup_cb_destroy()`/`tc_setup_cb_reoffload()` 调分类器的 `ops->reoffload()` 把规则翻译成 `flow_rule` 并经 `TC_SETUP_CLSU32`/`TC_SETUP_CLSFLOWER`/`TC_SETUP_CLSMATCHALL`/`TC_SETUP_CLSBPF` 下发;动作单独卸载用 `TC_SETUP_ACT`;`TC_SETUP_FT` 用于 netfilter flowtable 的硬件卸载(`nf_flow_table_offload.c` 经 `flow_indr_dev_setup_offload()` 送给 DSA/交换芯片驱动)。共享 block 被多个设备拥有时 `block->ports` 跟踪每个设备的 offload 计数(`nooffloaddevcnt`/`lockeddevcnt`),硬件 miss 的包靠 `TC_SKB_EXT` 回到正确的链(`CONFIG_NET_TC_SKB_EXT`)。

## 4. 关键代码走读

### 4.1 `net/sched/sch_generic.c:1021(qdisc_alloc)`:qdisc 的诞生

```c
	sch = kzalloc_node(size, GFP_KERNEL, netdev_queue_numa_node_read(dev_queue));
	if (!sch)
		goto errout;
	__skb_queue_head_init(&sch->gso_skb);
	__skb_queue_head_init(&sch->skb_bad_txq);
	gnet_stats_basic_sync_init(&sch->bstats);
	qdisc_lock_init(sch, ops);

	if (ops->static_flags & TCQ_F_CPUSTATS) {
		sch->cpu_bstats =
			netdev_alloc_pcpu_stats(struct gnet_stats_basic_sync);
		/* ... 失败则回滚;cpu_qstats 同样 alloc_percpu ... */
	}

	/* seqlock has the same scope of busylock, for NOLOCK qdisc */
	spin_lock_init(&sch->seqlock);
	lockdep_set_class(&sch->seqlock,
			  dev->qdisc_tx_busylock ?: &qdisc_tx_busylock);

	sch->ops = ops;
	sch->flags = ops->static_flags;
	sch->enqueue = ops->enqueue;
	sch->dequeue = ops->dequeue;
	sch->dev_queue = dev_queue;
	netdev_hold(dev, &sch->dev_tracker, GFP_KERNEL);
	refcount_set(&sch->refcnt, 1);

	return sch;
```

- `size = sizeof(*sch) + ops->priv_size`:私有区与 `Qdisc` 一次分配,`qdisc_priv()`(`include/net/pkt_sched.h:24`,一个 `_Generic` 宏)就是 `&q->privdata`;按 `netdev_queue` 所在 NUMA 节点分配,让 enqueue/dequeue 访问的内存与驱动一致。
- `qdisc_lock_init()`(`include/net/pkt_sched.h:312`)给 `q.lock` 注册 lockdep key —— 每个 qdisc 有独立的锁类,这样嵌套的 qdisc 层级(父锁下再拿子锁)在锁依赖检查里是合法的;ingress/noqueue 不会嵌套,直接跳过。
- `enqueue`/`dequeue` 从 `ops` 复制到实例:`__dev_xmit_skb()` 每包都要读 `q->enqueue`,放在同一缓存行里比 `q->ops->enqueue` 少一次访存;`flags` 以 `static_flags` 为初值,`TCQ_F_CAN_BYPASS` 这类运行时会清的位由 `init()` 再置。
- `netdev_hold()` 让 qdisc 的生命周期总是不长于设备;`dev_tracker` 供 refcount 跟踪调试。

### 4.2 `net/sched/sch_generic.c:1267(attach_default_qdiscs)`:默认 qdisc 怎么挂上去

```c
	txq = netdev_get_tx_queue(dev, 0);

	if (!netif_is_multiqueue(dev) ||
	    dev->priv_flags & IFF_NO_QUEUE) {
		netdev_for_each_tx_queue(dev, attach_one_default_qdisc, NULL);
		qdisc = rtnl_dereference(txq->qdisc_sleeping);
		rcu_assign_pointer(dev->qdisc, qdisc);
		qdisc_refcount_inc(qdisc);
	} else {
		qdisc = qdisc_create_dflt(txq, &mq_qdisc_ops, TC_H_ROOT, NULL);
		if (qdisc) {
			rcu_assign_pointer(dev->qdisc, qdisc);
			qdisc->ops->attach(qdisc);
		}
	}
	qdisc = rtnl_dereference(dev->qdisc);

	/* Detect default qdisc setup/init failed and fallback to "noqueue" */
	if (qdisc == &noop_qdisc) {
		/* ... 打印告警;shutdown_scheduler_queue() 全部换回 noop;
		 * 置 IFF_NO_QUEUE 后重新 attach_one_default_qdisc(),再清掉该标志 ... */
	}
```

- 单队列(或 `IFF_NO_QUEUE`)设备:每个 txq 一个默认 qdisc,`dev->qdisc` 就是 `txq[0]->qdisc_sleeping`,并额外 `qdisc_refcount_inc()` —— `dev->qdisc` 与 `txq[0]->qdisc_sleeping` 各持一份引用。`attach_one_default_qdisc()` 给非多队列设备置 `TCQ_F_ONETXQUEUE | TCQ_F_NOPARENT`,前者让 `dequeue_skb()` 可以批量出队,后者让 `qdisc_tree_reduce_backlog()` 在这里停下。
- 多队列设备:根是 `mq`,`mq_init_common()` 已经为每个 txq 创建了子 qdisc,`mq_attach()` 把它们挂到各 `qdisc_sleeping`;`mq` 自己没有 `enqueue`/`dequeue`(补的是 `noop_*`),数据面永远只看到叶子。
- 失败兜底:`default_qdisc_ops`(可能是 sysctl 改成的 `fq_codel` 等模块)初始化失败时退回 `noqueue`,设备仍能收发。

### 4.3 `net/sched/sch_generic.c:1416(dev_deactivate_many)`:怎样安全地停下来

```c
	list_for_each_entry(dev, head, close_list) {
		netdev_for_each_tx_queue(dev, dev_deactivate_queue, &sync_needed);
		if (dev_ingress_queue(dev))
			dev_deactivate_queue(dev, dev_ingress_queue(dev), &sync_needed);
		netdev_watchdog_down(dev);
	}

	/* Wait for outstanding qdisc enqueuing calls. */
	if (sync_needed)
		synchronize_net();

	if (reset_needed) {
		list_for_each_entry(dev, head, close_list) {
			netdev_for_each_tx_queue(dev, dev_reset_queue, NULL);
			if (dev_ingress_queue(dev))
				dev_reset_queue(dev, dev_ingress_queue(dev), NULL);
		}
	}

	/* Wait for outstanding qdisc_run calls. */
	list_for_each_entry(dev, head, close_list) {
		while (some_qdisc_is_busy(dev)) {
			schedule_timeout_uninterruptible(1);
		}
	}
```

- 第一步只改指针与标志:`dev_deactivate_queue()` 置 `DEACTIVATED` 并把 `txq->qdisc` 指向 `noop_qdisc`,此后新的发送进 `noop_enqueue()`;已经在 RCU 读侧临界区里的发送者仍可能调用旧 qdisc 的 `enqueue`,所以有 `sync_needed` 时必须 `synchronize_net()`。`ingress_queue` 也要停,否则 clsact 的配置路径与数据面竞争。
- 第二步才复位:复位必须在读者退出之后,否则 `qdisc_reset()` 清空队列时另一个 CPU 正在 `enqueue`。
- 第三步等 `qdisc_run()` 退出:`some_qdisc_is_busy()` 在 `root_lock` 下检查 `running`(或无锁 qdisc 的 `seqlock`)与 `SCHED` 位;`qdisc_restart()` 期间 `sch_direct_xmit()` 会释放 `root_lock`,所以不能靠锁等待,只能轮询睡眠。`reset_needed` 为假的调用者(如 `qdisc_graft()` 换根 qdisc)自己负责复位。

### 4.4 `net/sched/sch_api.c:1108(qdisc_graft)`:把新 qdisc 换上去

```c
	if (parent == NULL) {
		/* ... ingress 判定省略:ingress 走"先 destroy 旧 qdisc、再 graft 新 qdisc"的单独分支 ... */
		if (dev->flags & IFF_UP)
			dev_deactivate(dev, false);			/* 1. 先停 */
		qdisc_offload_graft_root(dev, new, old, extack);
		if (new && new->ops->attach && !ingress)
			goto skip;					/* 2. mq/mqprio/taprio/htb 自己挂 */
		if (!ingress) {					/* 3. 通用:逐队列嫁接 */
			for (i = 0; i < num_q; i++) {
				dev_queue = netdev_get_tx_queue(dev, i);
				old = dev_graft_qdisc(dev_queue, new);
				if (new && i > 0)
					qdisc_refcount_inc(new);
				qdisc_put(old);
			}
		}
skip:
		if (!ingress) {					/* 4. 换 dev->qdisc,通知,attach */
			old = rtnl_dereference(dev->qdisc);
			if (new && !new->ops->attach)
				qdisc_refcount_inc(new);
			rcu_assign_pointer(dev->qdisc, new ? : &noop_qdisc);
			notify_and_destroy(net, skb, n, classid, old, new, extack);
			if (new && new->ops->attach)
				new->ops->attach(new);
		}
		if (dev->flags & IFF_UP)
			dev_activate(dev);				/* 5. 再启 */
	}
```

- 设备 up 时整个过程包在 `dev_deactivate()`/`dev_activate()` 之间:数据面先看到 `noop`,换完再 `transition_one_qdisc()` 把新 qdisc 投入使用,中间不会出现"半个树"。
- 没有 `attach` 的 qdisc(`fq_codel`、`tbf`、`sfq` 等)逐队列 `dev_graft_qdisc()`:每个队列都挂同一个 qdisc 实例(引用计数 = 队列数 + 1),这是单队列语义的 qdisc 在多队列设备上的用法 —— `qdisc_create()` 对非多队列设备才置 `ONETXQUEUE`,多队列上同一 qdisc 服务的包可能属于不同 `txq`。
- 有 `attach` 的 qdisc(`mq`/`mqprio`/`taprio`/`htb`,后者在软件模式下由 `htb_attach_software()` 把自己嫁接到每个队列,与通用路径等价)自己决定每个队列挂什么,跳过通用路径。
- ingress 分支先销毁旧的再挂新的:`mini_qdisc_pair_swap()` 会改 tcx entry 的 `miniq` 指针(源码注释里的 `miniq_{in,e}gress` 是旧字段名,v7.3.9 已移入 `tcx_entry`),旧 qdisc 的 `destroy()` 必须先跑完,否则两个 clsact 实例会同时改同一个入口。`qdisc_notify()` 在 `qdisc_destroy()` 之前发出,因为 destroy 之后对象就不存在了。

### 4.5 `net/sched/act_api.c:1135(tcf_action_exec)`:动作链解释器

```c
restart_act_graph:
	for (i = 0; i < nr_actions; i++) {
		const struct tc_action *a = actions[i];
		if (jmp_prgcnt > 0) {		/* TC_ACT_JUMP 的剩余跳数 */
			jmp_prgcnt -= 1;
			continue;
		}
		if (tc_act_skip_sw(a->tcfa_flags))
			continue;
		repeat_ttl = 32;
repeat:
		ret = tc_act(skb, a, res);	/* a->ops->act(skb, a, res) 的包装 */
		if (unlikely(ret == TC_ACT_REPEAT)) {
			if (--repeat_ttl != 0)
				goto repeat;
			return TC_ACT_OK;	/* 32 次后仍 REPEAT:告警并放弃 */
		}
		if (TC_ACT_EXT_CMP(ret, TC_ACT_JUMP)) {
			jmp_prgcnt = ret & TCA_ACT_MAX_PRIO_MASK;
			if (!jmp_prgcnt || (jmp_prgcnt > nr_actions))
				return TC_ACT_OK;	/* faulty opcode */
			if (--jmp_ttl > 0)	/* jmp_ttl 初值 TCA_ACT_MAX_PRIO */
				goto restart_act_graph;
			return TC_ACT_OK;	/* faulty graph */
		}
		/* TC_ACT_GOTO_CHAIN 分支省略(见下方说明) */
		if (ret != TC_ACT_PIPE)
			break;
	}
	return ret;
```

- 这实际上是一个小程序虚拟机:动作列表是程序,`PIPE` 顺序执行,`JUMP` 是相对跳转(只能向后跳,所以 `jmp_ttl` 用 `TCA_ACT_MAX_PRIO` 限制总跳数),`GOTO_CHAIN` 把控制权交回分类器层:`chain = rcu_dereference_bh(a->goto_chain)`,为 `NULL`(动作没有解析出目标链 —— 例如目标链已被删,或控制动作未经 `tcf_action_check_ctrlact()` 登记)则记 `SKB_DROP_REASON_TC_CHAIN_NOTFOUND` 并返回 `TC_ACT_SHOT`,否则 `tcf_action_goto_chain_exec(chain, res)` 把 `res->goto_tp` 设成目标链头,`__tcf_classify()` 看到 `TC_ACT_GOTO_CHAIN` 后 `goto reset` 从那条链继续分类。
- `tc_act()` 在 `CONFIG_MITIGATION_RETPOLINE` 下对内置动作按 `ops->act` 指针做直接调用(`include/net/tc_wrapper.h:47`),避免 indirect call;`tc_wrapper_init()`(`include/net/tc_wrapper.h:203`)在 CPU 不需要 retpoline 时打开 `tc_skip_wrapper_act` 静态分支,直接跳到 `a->ops->act()`。
- `TC_ACT_REPEAT` 与跳转都有限额:动作是用户可加载的内核模块,不能让它在这里无限循环。

### 4.6 `net/core/dev.c:4505(tc_run)` 与 `net/core/dev.c:4579(sch_handle_ingress)`:ingress 的数据面

`tc_run()` 的函数体位于 `CONFIG_NET_CLS_ACT` 内(`#ifdef`/`#endif` 已省略):

```c
static int tc_run(struct tcx_entry *entry, struct sk_buff *skb,
		  enum skb_drop_reason *drop_reason)
{
	int ret = TC_ACT_UNSPEC;
	struct mini_Qdisc *miniq = rcu_dereference_bh(entry->miniq);
	struct tcf_result res;
	if (!miniq)
		return ret;
	if (!static_branch_likely(&tcf_sw_enabled_key))	/* Global bypass */
		return ret;
	if (tcf_block_bypass_sw(miniq->block))		/* Block-wise bypass */
		return ret;
	tc_skb_cb(skb)->mru = 0;
	qdisc_skb_cb(skb)->post_ct = false;
	tcf_set_drop_reason(skb, *drop_reason);
	mini_qdisc_bstats_cpu_update(miniq, skb);
	ret = tcf_classify(skb, miniq->block, miniq->filter_list, &res, false);
	switch (ret) {
	case TC_ACT_SHOT:
		*drop_reason = tcf_get_drop_reason(skb);
		mini_qdisc_qstats_cpu_drop(miniq);
		break;
	case TC_ACT_OK:
	case TC_ACT_RECLASSIFY:
		skb->tc_index = TC_H_MIN(res.classid);
		break;
	}
	return ret;
}
```

```c
	sch_ret = tc_run(tcx_entry(entry), skb, &drop_reason);
ingress_verdict:
	switch (sch_ret) {
	case TC_ACT_REDIRECT:
		__skb_push(skb, skb->mac_len);
		if (skb_do_redirect(skb) == -EAGAIN) {
			__skb_pull(skb, skb->mac_len);
			*another = true;
			break;
		}
		*ret = NET_RX_SUCCESS;
		bpf_net_ctx_clear(bpf_net_ctx);
		return NULL;
	case TC_ACT_SHOT:
		kfree_skb_reason(skb, drop_reason);
		*ret = NET_RX_DROP;
		bpf_net_ctx_clear(bpf_net_ctx);
		return NULL;
	case TC_ACT_STOLEN:
	case TC_ACT_QUEUED:
	case TC_ACT_TRAP:
		consume_skb(skb);
		fallthrough;
	case TC_ACT_CONSUMED:
		*ret = NET_RX_SUCCESS;
		bpf_net_ctx_clear(bpf_net_ctx);
		return NULL;
	}
```

- 两级旁路让"没有过滤器"的设备几乎零开销:`entry == NULL` 时 `sch_handle_ingress()` 第一行就返回;有 tcx entry(比如只挂了 tcx BPF 程序)但没有软件过滤器时 `tcf_sw_enabled_key` 为假;有过滤器但全部 offload 到硬件时 `tcf_block_bypass_sw()` 为真(`useswcnt` 统计 block 中需要软件执行的 `tcf_proto` 数,`tcf_proto_count_usesw()` 维护)。
- `miniq->filter_list` 就是 chain 0 的链表头,由 `mini_qdisc_pair_swap()` 维护;`miniq->block` 给 `tcf_classify()` 做 GOTO_CHAIN 查链。`tc_skb_cb(skb)->mru` 与 `post_ct` 每包清零,`act_ct` 再按需填写。
- `TC_ACT_SHOT` 的丢包原因来自 `tc_skb_cb(skb)->drop_reason`(分类器可用 `tcf_set_drop_reason()` 指定更精确的原因,默认 `SKB_DROP_REASON_TC_INGRESS`),`drop_reason` 也是 ingress/clsact qdisc `drops` 统计的来源(`mini_qdisc_qstats_cpu_drop()`,`tc -s qdisc show` 可见)。
- `TC_ACT_REDIRECT` 在 ingress 侧要把 L2 头 push 回去(`__skb_push(skb, skb->mac_len)`),因为分类器/动作是在 `eth_type_trans()` 之后运行的;`skb_do_redirect()` 返回 `-EAGAIN` 表示目标设备就是本设备的 ingress,`*another = true` 让 `__netif_receive_skb_core()` 走 `another_round` 重新入栈。`STOLEN`/`QUEUED`/`TRAP`/`CONSUMED` 都是"包已不归我管",对调用者按成功处理。

### 4.7 `net/sched/sch_fq_codel.c:284(__fq_codel_dequeue)`:DRR 与 CoDel 的衔接

```c
begin:
	head = &q->new_flows;
	if (list_empty(head)) {
		head = &q->old_flows;
		if (list_empty(head))
			return NULL;
	}
	flow = list_first_entry(head, struct fq_codel_flow, flowchain);
	if (flow->deficit <= 0) {
		WRITE_ONCE(flow->deficit, flow->deficit + q->quantum);
		list_move_tail(&flow->flowchain, &q->old_flows);
		goto begin;
	}

	skb = codel_dequeue(sch, &sch->qstats.backlog, &q->cparams,
			    &flow->cvars, &q->cstats, qdisc_pkt_len,
			    codel_get_enqueue_time, drop_func, dequeue_func);

	if (!skb) {
		/* force a pass through old_flows to prevent starvation */
		if ((head == &q->new_flows) && !list_empty(&q->old_flows))
			list_move_tail(&flow->flowchain, &q->old_flows);
		else
			list_del_init(&flow->flowchain);
		goto begin;
	}
	qdisc_bstats_update(sch, skb);
	WRITE_ONCE(flow->deficit, flow->deficit - qdisc_pkt_len(skb));

	return skb;
```

- `new_flows`/`old_flows` 两条链:新出现的流优先(交互式流量刚起来时不用和后台大流排队),`deficit` 用完的流被移到 `old_flows` 尾部。`codel_dequeue()` 把队头丢掉后流可能已空,返回 `NULL`,此时若它是 `new_flows` 里的最后一个而 `old_flows` 非空,也移到 `old_flows` 去 —— 否则一个不断有小包的新流会让老流饿死。
- `codel_dequeue()` 的 `backlog` 参数指向 `sch->qstats.backlog`:CoDel 的"队列是否够长(> mtu)"用的是整个 qdisc 的 backlog 而不是单流的,因为拥塞是链路级别的。`drop_func()` 用 `qdisc_dequeue_drop()` 把包挂到根 qdisc 的 `to_free` 链上,`qdisc_run_end()` 返回给 `__dev_xmit_skb()` 统一释放。
- `fq_codel_dequeue()` 在 `__fq_codel_dequeue()` 返回后调 `fq_codel_dequeue_drop()` 把 `cstats.drop_count/drop_len` 通过 `qdisc_tree_reduce_backlog()` 上报 —— 它自己就是根 qdisc 时这一步只是把 `drops` 统计补上。

### 4.8 `net/sched/sch_htb.c:879(htb_dequeue_tree)`:feed 树上的 DRR

```c
	start = cl = htb_lookup_leaf(hprio, prio);
	do {
		if (unlikely(!cl))
			return NULL;
		/* 叶子为空(子 qdisc 被 graft 空/enqueue 时丢了最后一个包):
		 * htb_deactivate(q, cl);若 row_mask[level] 已无该 prio 的活跃 class 则 return NULL,
		 * 否则 cl = htb_lookup_leaf(hprio, prio) 换下一个叶子 */
		skb = cl->leaf.q->dequeue(cl->leaf.q);
		if (likely(skb != NULL))
			break;
		qdisc_warn_nonwc("htb", cl->leaf.q);	/* 非工作 conserving 的子 qdisc */
		htb_next_rb_node(level ? &cl->parent->inner.clprio[prio].ptr :
					 &q->hlevel[0].hprio[prio].ptr);
		cl = htb_lookup_leaf(hprio, prio);
	} while (cl != start);

	if (likely(skb != NULL)) {
		bstats_update(&cl->bstats, skb);
		cl->leaf.deficit[level] -= qdisc_pkt_len(skb);
		if (cl->leaf.deficit[level] < 0) {	/* DRR:配额用完,补 quantum 并轮转 */
			cl->leaf.deficit[level] += cl->quantum;
			htb_next_rb_node(level ? &cl->parent->inner.clprio[prio].ptr :
						 &q->hlevel[0].hprio[prio].ptr);
		}
		if (!cl->leaf.q->q.qlen)
			htb_deactivate(q, cl);
		htb_charge_class(q, cl, level, skb);
	}
```

- `htb_lookup_leaf()` 沿着 `hprio->ptr`/`inner.clprio[prio].ptr` 一路向下找到当前轮到的叶子;`htb_next_rb_node()` 把当前层的 rb 指针移到下一个兄弟 —— 这就是每一层的 round robin 指针,`htb_activate_prios()`/`htb_deactivate_prios()` 维护树结构时用 `last_ptr_id` 记住上次的位置,防止指针指向已删除的节点。
- 叶子 qdisc 可能"有 backlog 却 dequeue 不到包"(非工作 conserving 的子 qdisc,或并发被 graft 空),所以 `htb_deactivate()` 后换下一个;`qdisc_warn_nonwc()` 只告警一次。
- DRR 在每一层独立进行:`deficit[level]` 按 `qdisc_pkt_len()` 扣,扣成负数补 `cl->quantum` 并让出本轮。`htb_charge_class()` 是 HTB 的核心:扣令牌 → 可能改变自己和祖先的 `cmode` → 若变成 `CANT_SEND`/`MAY_BORROW`,`htb_add_to_wait_tree()` 按 `pq_key`(令牌恢复时刻)插入该层的 `wait_pq`,等 `htb_do_events()` 到期再唤醒。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_NET_SCHED` | tc 子系统总开关(`menuconfig`),自动选中 `NET_SCH_FIFO`;关闭时 `dev_init_scheduler()` 仍存在但只能用 `pfifo_fast`,qdisc hash/offload 辅助变成空函数 | `net/sched/Kconfig:6`、`include/net/sch_generic.h:766` |
| `CONFIG_NET_INGRESS` / `CONFIG_NET_EGRESS` / `CONFIG_NET_XGRESS` | 使能 `__netif_receive_skb_core()` 的 ingress 段与 `__dev_queue_xmit()` 的 egress 段(`ingress_needed_key`/`egress_needed_key` 静态分支);`NET_XGRESS` 由 `NET_SCH_INGRESS`、`NET_CLS_ACT` 选中 | `net/Kconfig:49`、`net/Kconfig:52`、`net/Kconfig:55` |
| `CONFIG_NET_SCH_INGRESS` | `ingress`/`clsact` qdisc 模块(`sch_ingress`),依赖 `NET_CLS_ACT` | `net/sched/Kconfig:347` |
| `CONFIG_NET_CLS` | 分类器框架(`cls_api.c` 的 `tcf_block`/`tcf_chain` 管理代码),被 `NET_CLS_ACT` 选中 | `net/sched/Kconfig:481` |
| `CONFIG_NET_CLS_ACT` | 动作子系统(`act_api.c`、`tcf_exts` 的 `actions[]`、`tcf_sw_enabled_key`、`dev_ingress_queue_create()` 的实现) | `net/sched/Kconfig:702` |
| `CONFIG_NET_CLS_U32` / `FLOWER` / `BPF` / `MATCHALL` / `BASIC` / `FW` / `ROUTE4` / `FLOW` / `CGROUP` | 各分类器模块(`cls_u32`、`cls_flower`、`cls_bpf`、`cls_matchall` ...) | `net/sched/Kconfig:516`、`net/sched/Kconfig:572`、`net/sched/Kconfig:562`、`net/sched/Kconfig:582` |
| `CONFIG_NET_EMATCH`(+`CMP`/`NBYTE`/`U32`/`META`/`TEXT`/`IPT`/`IPSET`/`CANID`) | 扩展匹配(`tcf_ematch`),供 basic/flow/cgroup/bpf 分类器的 `ematch` 语法使用(u32 自带自己的匹配树) | `net/sched/Kconfig:592` |
| `CONFIG_NET_ACT_POLICE` / `GACT` / `MIRRED` / `SAMPLE` / `NAT` / `PEDIT` / `CSUM` / `VLAN` / `BPF` / `CONNMARK` / `TUNNEL_KEY` / `CT` / `SKBEDIT` / `SKBMOD` / `IFE` / `SIMP` / `GATE` / `MPLS` / `CTINFO` | 各动作模块 | `net/sched/Kconfig:715` 起 |
| `CONFIG_NET_SCH_HTB` / `FQ_CODEL` / `FQ` / `CAKE` / `TAPRIO` / `MQPRIO` / `NETEM` / `DRR` / `TBF` / `PRIO` / `FQ_PIE` / `CODEL` / `PIE` / `RED` / `GRED` / `ETS` / `CBS` / `ETF` / `QFQ` / `HFSC` / `HHF` / `SFB` / `CHOKE` / `SFQ` | 各 qdisc 模块;`mq`/`fifo`/`noqueue` 始终内建 | `net/sched/Kconfig:48`、`net/sched/Kconfig:277`、`net/sched/Kconfig:299`、`net/sched/Kconfig:288`、`net/sched/Kconfig:172`、`net/sched/Kconfig:218`、`net/sched/Kconfig:195` |
| `CONFIG_DEFAULT_NET_SCH`(+ choice `DEFAULT_PFIFO_FAST`/`FQ`/`FQ_CODEL`/`FQ_PIE`/`SFQ`) | 编译期默认 qdisc 名,`late_initcall sch_default_qdisc()` 调 `qdisc_set_default()`;默认 `pfifo_fast` | `net/sched/Kconfig:469`、`net/sched/sch_api.c:251` |
| `CONFIG_NET_TC_SKB_EXT` | `TC_SKB_EXT` skb 扩展:硬件 miss / OvS 之间的链号与 miss cookie 传递 | `net/sched/Kconfig:954`、`net/sched/cls_api.c:1820` |
| `CONFIG_MITIGATION_RETPOLINE` | 使能 `tc_act()`/`tc_classify()` 的直接调用包装(`tc_skip_wrapper_act`/`tc_skip_wrapper_cls` 静态键在 `net/sched/sch_api.c` 定义) | `net/sched/sch_api.c:2522`、`include/net/tc_wrapper.h:47` |

| sysctl / 参数 / 节点 | 默认值 | 影响点 |
| ------------- | ------ | ------ |
| `net.core.default_qdisc` | `pfifo_fast`(或 `CONFIG_DEFAULT_NET_SCH`) | `set_default_qdisc()`(`net/core/sysctl_net_core.c:297`)→ `qdisc_set_default()`;只影响**之后**激活的设备的默认 qdisc,已存在的设备不变 |
| 模块参数 `sch_htb.htb_hysteresis` | 0 | HTB 模式切换迟滞,降低 CPU 开销 |
| 模块参数 `sch_htb.htb_rate_est` | 0 | 给每个新 HTB class 默认创建速率估计器 |
| `net.core.dev_weight` / `dev_weight_tx_bias` | 64 / 1 | `net_hotdata.dev_tx_weight`,`__qdisc_run()` 每轮配额(见 03 篇) |
| `net.core.qdisc_max_burst` | 1000 | `__dev_xmit_skb()` 的 `defer_list` 上限(见 03 篇) |
| `/proc/net/psched`(`psched_show()`,`net/sched/sch_api.c:2480`) | 4 个十六进制数 | `NSEC_PER_USEC`、`PSCHED_TICKS2NS(1)`、1000000、`NSEC_PER_SEC / hrtimer_resolution`:旧版 iproute2 用它换算 `PSCHED` 时间单位,现代内核只剩兼容作用 |
| `/sys/class/net/<dev>/queues/tx-N/byte_queue_limits/`、`tx_maxrate`、`trans_timeout` | — | BQL 与队列级限速/超时计数,见 [02-net-device.md](./02-net-device.md)、[03-net-tx-rx.md](./03-net-tx-rx.md) |
| ethtool `hw-tc-offload` | 驱动决定 | `NETIF_F_HW_TC`,`tc_can_offload()` 为假时 `ndo_setup_tc` 相关 offload 一律拒绝,已在硬件里的过滤器不受影响但 block 禁止再绑定 |

## 6. 与其他模块的交互

- **收发路径**:`__dev_xmit_skb()`/`qdisc_run()`/`__qdisc_run()`/`dequeue_skb()`/`sch_direct_xmit()`/`dev_requeue_skb()` 的实现细节,`netif_tx_stop_queue()`/BQL 与 qdisc 调度的状态机,见 [03-net-tx-rx.md](./03-net-tx-rx.md);本文只讲它们对 `Qdisc` 的接口契约。
- **设备对象**:`register_netdevice()` 调 `dev_init_scheduler()`、`__dev_open()` 调 `dev_activate()`、linkwatch 在 carrier 变化时激活/停用 qdisc、`dev_watchdog()`/`ndo_tx_timeout` 的调用关系,见 [02-net-device.md](./02-net-device.md);整体分层见 [00-net-overview.md](./00-net-overview.md)。
- **netlink**:`rtnetlink` 的消息分发、`RTNL_FLAG_DOIT_UNLOCKED`、`rtnl_register_many()` 与 `netdev_lock_ops()` 的语义见 [05-net-netlink.md](./05-net-netlink.md);本文只讲 `RTM_*QDISC`/`TCLASS`/`TFILTER`/`ACTION` 处理函数内部的逻辑。
- **netfilter**:`act_ct` 与 conntrack/flowtable 的交互、`nf_ingress()` 与 `sch_handle_ingress()` 的先后顺序、`nf_skip_egress()` 的用途,见 [13-net-netfilter.md](./13-net-netfilter.md)。
- **BPF**:`cls_bpf` 分类器、`act_bpf` 动作、tcx 链(`tcx_run()`、`bpf_mprog`)与 `TCX_*` 返回码的 BPF 侧,见 [14-net-xdp.md](./14-net-xdp.md)。
- **sk_buff**:`qdisc_skb_cb`/`tc_skb_cb` 对 `skb->cb` 的复用、`tc_index`/`tc_at_ingress`/`tc_skip_classify` 字段、`TC_SKB_EXT` 扩展,见 [01-net-skbuff.md](./01-net-skbuff.md)。
- **IP 层**:`act_ct` 触发的 `sch_fragment()` 最终调用 `ip_do_fragment()`/`ip6_fragment()`,见 [06-net-ip.md](./06-net-ip.md)。
- **软中断与同步**:qdisc 的 `__QDISC_STATE_SCHED` 与 `net_tx_action()`、`NET_TX_SOFTIRQ` 的关系见 [08-softirq.md](../interrupt/08-softirq.md);`qdisc_run_begin()` 的 `seqlock`/`test_and_set_bit` 内存序、per-CPU 统计与 `mini_Qdisc` 双缓冲的 RCU 用法见 [55-percpu-sync.md](../sync/55-percpu-sync.md)、[20-rcu.md](../sync/20-rcu.md);`tcf_queue_work()` 把过滤器销毁推到有序工作队列 `tc_filter_workqueue` 见 [21-workqueue.md](../sync/21-workqueue.md)。
- **工作队列**:`htb_work_func()` 在事件过多时把剩余的 `htb_do_events()` 推到进程上下文,避免在 `dequeue()` 里占用过长 CPU。

## 7. 参考资料

- `Documentation/networking/tc-queue-filters.rst` —— 用 tc 过滤器把流量导向硬件队列(skbedit priority/queue_mapping、mqprio)
- `Documentation/networking/tc-actions-env-rules.rst` —— 编写新 tc action 的"环境规则"(克隆、引用计数、goto chain 等)
- `Documentation/admin-guide/sysctl/net.rst` —— `net.core.default_qdisc` 等 sysctl 说明
- `Documentation/networking/switchdev.rst` —— 交换设备模型中 `TC_SETUP_BLOCK`/`ndo_setup_tc` 的使用场景
- 相关文档(本系列):[00-net-overview.md](./00-net-overview.md)(整体架构)、[01-net-skbuff.md](./01-net-skbuff.md)(`skb->cb` 与 skb 扩展)、[02-net-device.md](./02-net-device.md)(设备注册、linkwatch、watchdog)、[03-net-tx-rx.md](./03-net-tx-rx.md)(`__dev_xmit_skb()`/`qdisc_run()`/`sch_direct_xmit()`)、[05-net-netlink.md](./05-net-netlink.md)(rtnetlink 分发)、[06-net-ip.md](./06-net-ip.md)(IP 分片)、[13-net-netfilter.md](./13-net-netfilter.md)(`act_ct` 与 netfilter)、[14-net-xdp.md](./14-net-xdp.md)(tcx/BPF 分类器与动作)
- 跨目录:[08-softirq.md](../interrupt/08-softirq.md)(`NET_TX_SOFTIRQ` 与 `net_tx_action()`)、[55-percpu-sync.md](../sync/55-percpu-sync.md)(per-CPU 统计与无锁 qdisc)、[20-rcu.md](../sync/20-rcu.md)(qdisc/分类器的 RCU 生命周期)、[21-workqueue.md](../sync/21-workqueue.md)(`tc_filter_workqueue`)
