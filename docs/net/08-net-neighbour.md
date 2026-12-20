# 08 邻居子系统:ARP 与 NDISC

> **对应源码**:`net/core/neighbour.c`、`include/net/neighbour.h`、`include/uapi/linux/neighbour.h`、`include/net/neighbour_tables.h`、`net/ipv4/arp.c`、`include/net/arp.h`、`net/ipv6/ndisc.c`、`include/net/ndisc.h`、`net/core/netevent.c`、`include/net/netevent.h`
> **内核版本**:v7.3.9

## 1. 概述

路由子系统(07 篇)只回答"下一跳是哪个**IP 地址**、从哪个设备出去";真正把一个 skb 交给设备之前,还需要把下一跳的协议地址翻译成链路层地址(以太网 MAC),并且**持续确认这个映射是否仍然有效**。这就是邻居子系统(neighbour subsystem)要解决的两个问题:**地址解析**(IPv4 用 ARP,IPv6 用 NDISC,Neighbour Discovery)与**邻居不可达检测**(NUD,Neighbour Unreachability Detection)。在此基础上它还提供:解析期间的报文排队、`hh_cache` 链路层头模板缓存、代理 ARP/代理 NDP、`NTF_MANAGED`/`NTF_EXT_LEARNED` 等由控制面托管的条目,以及通过 netevent 通知驱动同步硬件邻居表。

代码分两层:**协议无关核心** `net/core/neighbour.c`(`struct neighbour`、`neigh_table`、NUD 状态机、定时器、GC、rtnetlink/sysctl/proc)和**两个协议实例**——ARP 的 `arp_tbl`(`net/ipv4/arp.c:152`)与 NDISC 的 `nd_tbl`(`net/ipv6/ndisc.c:109`),它们用 `struct neigh_ops` 与 `neigh_table` 的回调(`hash`/`key_eq`/`constructor`/`proxy_redo`)把自己接到核心上。状态机、定时器与 GC 全在核心层,协议层只负责"怎么发探测报文"(`solicit`)、"解析失败怎么报错"(`error_report`)和"收到报文后怎么更新表项"(`arp_process()`/`ndisc_recv_ns()`)。

入口有三类:

1. **发送**:`ip_finish_output2()`(`net/ipv4/ip_output.c:199`)/`ip6_finish_output2()`(`net/ipv6/ip6_output.c:60`)→ `ip_neigh_for_gw()`(`include/net/route.h:420`)→ `neigh_output()`(`include/net/neighbour.h:547`);未解析时经 `neigh_event_send()` 进入状态机。
2. **接收**:ARP 以 `packet_type`(`ETH_P_ARP`,`net/ipv4/arp.c:1376`)挂入 `dev_add_pack()`,由 `arp_rcv()`(`net/ipv4/arp.c:967`)处理;NDISC 报文是 ICMPv6 类型 133–137,由 `icmpv6_rcv()`(`net/ipv6/icmp.c:1106`)转交 `ndisc_rcv()`(`net/ipv6/ndisc.c:1808`)。
3. **控制面**:rtnetlink `RTM_NEWNEIGH`/`DELNEIGH`/`GETNEIGH`/`GETNEIGHTBL`/`SETNEIGHTBL`(`neigh_rtnl_msg_handlers`,`net/core/neighbour.c:3961`)、ioctl `SIOCSARP`/`SIOCGARP`/`SIOCDARP`(`arp_ioctl()`,`net/ipv4/arp.c:1265`)、sysctl `net.{ipv4,ipv6}.neigh.*`。

> **v7.3.9 命名核实(与旧内核/教材不同)**:`struct neigh_ops` 只有 `family`/`solicit`/`error_report`/`output`/`connected_output` 四个回调,**没有** `hh_output`/`queue_xmit`/`confirm`;`struct hh_cache` 只有 `hh_len`/`hh_lock`/`hh_data[]`,**没有** `hh_output`/`hh_refcnt`/`hh_next`,且作为**单个字段内嵌**在 `struct neighbour` 中而不是链表;`neigh_table` 用 RCU 指针 `nht`(`struct neigh_hash_table`,`hash_heads`/`hash_shift`/`hash_rnd[4]`)而非 `hash_buckets`/`hash_mask`/`hash_rnd_seqlock`;netevent 的注册函数是 `register_netevent_notifier()`;`neigh_xmit()` 的第一个参数是**表下标**而非协议族。清单中的 `neigh_lookup_nodev`/`neigh_lookup_create`/`neigh_sync`/`neigh_update_ext`/`dst_neigh_output`/`pneigh_lookup_and_create`/`arp_confirm`/`arp_fwd`/`arp_redo`/`arp_send_skb`/`arp_proto_init`/`ipv4_neigh_table`/`ndisc_tbl`/`ndisc_recv_redirect`/`__ndisc_recv_ns` 在 v7.3.9 中**均不存在**(`rg` 全树为 0),`CONFIG_ARPD` 也已被删除。对应关系见 §2.9。

```mermaid
flowchart TD
    subgraph TX["发送路径(每次发包)"]
        IP["ip_finish_output2() / ip6_finish_output2()"]
        GW["ip_neigh_for_gw() / rt6_nexthop()<br/>__ipv4_neigh_lookup_noref / __ipv6_neigh_lookup_noref"]
        OUT["neigh_output() include/net/neighbour.h:547"]
        HH["neigh_hh_output()<br/>memcpy 缓存头 + dev_queue_xmit()"]
        RES["neigh_resolve_output()<br/>neigh_event_send → neigh_hh_init → dev_hard_header"]
        CON["neigh_connected_output()<br/>dev_hard_header → dev_queue_xmit"]
        EV["neigh_event_send() → __neigh_event_send()<br/>NUD_NONE→INCOMPLETE / STALE→DELAY,skb 入 arp_queue"]
        PROBE["neigh_probe() → ops->solicit"]
        IP --> GW --> OUT
        OUT -->|"NUD_CONNECTED 且 hh_len"| HH
        OUT -->|"否则 n->output"| RES
        OUT --> CON
        RES -->|"未解析"| EV
        EV --> PROBE
    end
    subgraph RX["接收路径"]
        ARPRCV["arp_rcv() → arp_process()"]
        NDRCV["icmpv6_rcv() → ndisc_rcv()<br/>ndisc_recv_ns / ndisc_recv_na / ndisc_recv_rs / ndisc_redirect_rcv"]
        NSE["neigh_event_ns() / ndisc_update()"]
        UPD["__neigh_update()<br/>状态转换 + ha + hh + 放行 arp_queue"]
        ARPRCV --> NSE --> UPD
        NDRCV --> NSE
    end
    subgraph CORE["核心层(net/core/neighbour.c)"]
        TBL["arp_tbl / nd_tbl<br/>nht 哈希表 + gc_list + managed_list + proxy_queue"]
        TIMER["neigh_timer_handler()<br/>每条目 timer_list"]
        GC["neigh_periodic_work() / neigh_forced_gc()<br/>neigh_managed_work()"]
        NL["neigh_add()/neigh_delete()/neightbl_set()<br/>arp_ioctl()/neigh_sysctl_*"]
    end
    PROBE -->|"arp_solicit / ndisc_solicit 发出探测"| PEER["对端:ARP Reply / NA"]
    PEER --> ARPRCV
    PEER --> NDRCV
    UPD -.->|"call_netevent_notifiers(NETEVENT_NEIGH_UPDATE)"| DRV["驱动:mlxsw/mlx5/rocker/nfp..."]
    TIMER --> UPD
    EV --> TBL
    UPD --> TBL
    GC --> TBL
    NL --> TBL
```

**读图要点**:发送热路径**不取任何锁**——`ip_neigh_for_gw()` 在 `rcu_read_lock()` 内查找/创建邻居(`want_ref = false`,只靠 RCU 保护),`neigh_output()` 用 `READ_ONCE` 读 `nud_state`/`hh_len`/`output`,`neigh_hh_output()` 用 `hh_lock` seqlock 读缓存头;只有进入状态机(`__neigh_event_send`、`__neigh_update`、`neigh_timer_handler`)才拿 `neigh->lock` 写锁。

## 2. 关键数据结构

### 2.1 NUD 状态与 NTF 标志

`include/uapi/linux/neighbour.h:63` 定义状态位,`include/net/neighbour.h:37` 定义三个组合:

| 状态/组合 | 值 | 含义 |
| --------- | -- | ---- |
| `NUD_NONE` | 0x00 | 刚创建、尚未发起解析(`neigh_alloc()` 的初始态) |
| `NUD_INCOMPLETE` | 0x01 | 正在解析:已发探测、尚无应答;skb 排在 `arp_queue` |
| `NUD_REACHABLE` | 0x02 | 最近被确认(收到应答/单向流量),走 `connected_output` 快路径 |
| `NUD_STALE` | 0x04 | 曾经可达,但超过 `reachable_time` 未确认;**仍可发包**,发第一个包时转 `NUD_DELAY` |
| `NUD_DELAY` | 0x08 | `STALE` 且最近有流量使用,等 `delay_first_probe_time` 看是否有"证据"(如收到对方的报文)再决定探测 |
| `NUD_PROBE` | 0x10 | 正在单播探测,`probes` 从 0 计数 |
| `NUD_FAILED` | 0x20 | 解析失败/被管理面删除;新包直接丢弃,直到被 `neigh_update()` 复活 |
| `NUD_NOARP` | 0x40 | 伪状态:设备无 `header_ops`、组播/广播地址、`IFF_NOARP`/`IFF_POINTOPOINT`/回环,**不需要解析** |
| `NUD_PERMANENT` | 0x80 | 伪状态:静态条目,永不超时、不被 GC 回收 |
| `NUD_IN_TIMER` | — | `INCOMPLETE|REACHABLE|DELAY|PROBE`:有定时器在跑 |
| `NUD_VALID` | — | `PERMANENT|NOARP|REACHABLE|PROBE|STALE|DELAY`:有可用 `ha`,可以直接封装 |
| `NUD_CONNECTED` | — | `PERMANENT|NOARP|REACHABLE`:最快路径,可使用 `hh_cache` |

标志位(`include/uapi/linux/neighbour.h:46`–`:53`):`NTF_USE`("请立刻解析一次")、`NTF_SELF`/`NTF_MASTER`/`NTF_STICKY`/`NTF_OFFLOADED`(网桥 FDB 使用,核心层不读写)、`NTF_PROXY`(== `ATF_PUBL`,表示这是 `pneigh_entry` 代理条目而非普通邻居)、`NTF_EXT_LEARNED`(由用户态控制面学习,不参与 GC、载波丢失时会被清)、`NTF_ROUTER`(NDISC:对端是路由器)。扩展标志经 `NDA_FLAGS_EXT` 传入,在内核内左移 8 位存放(`NTF_EXT_SHIFT`、`NTF_MANAGED`、`NTF_EXT_VALIDATED`,`include/net/neighbour.h:273`);`NTF_EXT_LOCKED` 只用于网桥 MAB,邻居核心不涉及。

```text
                  neigh_event_send / __neigh_update(REACHABLE)
   ┌──────────┐  ────────────────────────────────────────────┐
   │NUD_NONE  │                                                   ▼
   └────┬─────┘            ┌──────────────┐  confirmed+reachable_time  ┌──────────────┐
        │ MCAST_PROBES>0   │NUD_REACHABLE │◄───────────────────────────┤ NUD_PROBE    │
        ▼                  │ (IN_TIMER)   │  应答 / DELAY 内有证据       │ probes=0     │
  ┌─────────────┐  应答    │              │                            │ (IN_TIMER)   │
  │NUD_INCOMPLETE├────────►└──────┬───────┘                            └──────┬───────┘
  │ (IN_TIMER)  │                 │ 超时                                     │ 应答
  │ arp_queue   │                 │ 最近 used<delay_probe_time:→DELAY     │ 超时 probes>=max
  └──────┬──────┘                 │ 否则:→STALE(notify)                   │ EXT_VALIDATED→STALE
         │ 超时 probes>=max       ▼                                        │ 否则→FAILED
         ▼                 ┌──────────┐  超时无证据 ┌──────────┐             ▼
  ┌────────────┐           │NUD_STALE │────────────►│NUD_DELAY │      ┌────────────┐
  │NUD_FAILED  │◄──────────┴──────────┘             └──────────┘      │NUD_FAILED  │
  │ 丢弃新包   │  timer: probes 耗尽               event_send:STALE→DELAY      │neigh_invalidate
  └────────────┘                                                        └────────────┘
  NUD_NOARP / NUD_PERMANENT:由 constructor / 管理面设置,不参与上述状态机
```

### 2.2 `struct neighbour`

`include/net/neighbour.h:140(struct neighbour)`,以 `__randomize_layout` 声明(启用 randstruct 插件时字段顺序随机化):

| 字段 | 含义 |
| ---- | ---- |
| `hash` / `dev_list` | 分别挂在 `nht->hash_heads[]`(按 `primary_key`+`dev` 哈希)与 `dev->neighbours[family]`(`net_device.neighbours[]`,`include/linux/netdevice.h:2653`;`neigh_flush_dev()` 按设备遍历用) |
| `tbl` / `parms` / `dev` | 所属表、**每条目参数**(从设备级 `neigh_parms` `neigh_parms_clone()` 而来,`arp_constructor()`/`ndisc_constructor()` 会换成 `in_device->arp_parms`/`inet6_dev->nd_parms`)、出口设备(持有 `netdev_hold`) |
| `confirmed` / `updated` / `used` | 三个 jiffies 时间戳:`confirmed` 最近一次"证明可达"的时间(REACHABLE 定时器以此为准);`updated` 状态/地址变化时间(`locktime` 窗口、`neigh_forced_gc()` 的 5 秒判定);`used` 最近被发包路径使用的时间(`neigh_event_send_probe()` 每次发包刷新,GC 用 `gc_stale_time` 比较它) |
| `lock`(`rwlock_t`)/ `ha_lock`(`seqlock_t`) | `lock` 串行化 `ha`、`nud_state`、`timer`、`arp_queue`、`output` 的修改(文件头注释明确:锁内不得回调协议后端或发包,最复杂只允许 `dev->hard_header`);`ha_lock` 让 `neigh_resolve_output()`/`neigh_ha_snapshot()` 无锁读 `ha` |
| `refcnt` | 引用计数;`neigh_release()` 归零即 `neigh_destroy()` |
| `arp_queue` / `arp_queue_len_bytes` | 未解析期间排队的 skb,**只有字节计数**(没有包数上限,旧版 `unres_qlen` 只是 `unres_qlen_bytes` 的换算视图) |
| `timer` | 每条目 `timer_list`,回调 `neigh_timer_handler()`;持有一个引用(`neigh_add_timer()`/`neigh_del_timer()` 配对) |
| `probes`(`atomic_t`)/ `nud_state`/`type`/`dead`/`protocol` | 已发探测数;状态;路由类型 `RTN_*`(决定 `NUD_NOARP`);`dead = 1` 表示已从表中摘除、等待最后一个引用释放;`protocol` 为 `RTPROT_*` 来源 |
| `flags` | §2.1 的 `NTF_*`(含左移后的扩展位) |
| `ha[ALIGN(MAX_ADDR_LEN, sizeof(long))]` | 链路层地址,**没有 `ha_len` 字段**,长度一律取 `dev->addr_len` |
| `hh`(`struct hh_cache`) | 链路层头模板(§2.6) |
| `output` / `ops` | 当前输出函数(`WRITE_ONCE` 切换于 `ops->output` 与 `ops->connected_output` 之间,见 `neigh_suspect()`/`neigh_connect()`)与协议回调表 |
| `gc_list` / `managed_list` | 挂在 `tbl->gc_list`(受 GC 管理的证据)与 `tbl->managed_list`(`NTF_MANAGED`,由 `neigh_managed_work()` 周期探测) |
| `rcu` / `primary_key[]` | `kfree_rcu()` 用;柔性数组,长度 `tbl->key_len`(IPv4 为 4,IPv6 为 16) |

**每条目私有区**:`neigh_alloc()`(`net/core/neighbour.c:493`)用 `kzalloc(tbl->entry_size + dev->neigh_priv_len, GFP_ATOMIC)` 分配;`entry_size` 默认是 `offsetof(struct neighbour, primary_key) + key_len` 向上对齐到 `NEIGH_PRIV_ALIGN`(8 字节,`neigh_table_init()`),私有区由 `neighbour_priv()`(`include/net/neighbour.h:257`)取出,供 i40e、IPoIB、6LoWPAN 等驱动(`ndo_neigh_construct()`/`ndo_neigh_destroy()`)存放自己的邻居状态。

### 2.3 `struct neigh_parms`:三级参数

`include/net/neighbour.h:72(struct neigh_parms)`:`net`、`dev`、`list`、`neigh_setup`(驱动的 `ndo_neigh_setup()` 回调存放在此,创建条目时调用)、`tbl`、`sysctl_table`、`dead`、`refcnt`、`rcu_head`、`reachable_time`、`qlen`、`data[NEIGH_VAR_DATA_MAX]`、`data_state` 位图。

可调参数**不是具名字段**,而是 `data[]` 数组按下标 `NEIGH_VAR_*` 访问(`include/net/neighbour.h:47`):`MCAST_PROBES`(`mcast_solicit`)、`UCAST_PROBES`(`ucast_solicit`)、`APP_PROBES`(`app_solicit`)、`MCAST_REPROBES`(`mcast_resolicit`)、`RETRANS_TIME`(`retrans_time(_ms)`)、`BASE_REACHABLE_TIME`(`base_reachable_time(_ms)`)、`DELAY_PROBE_TIME`(`delay_first_probe_time`)、`INTERVAL_PROBE_TIME_MS`(`interval_probe_time_ms`)、`GC_STALETIME`(`gc_stale_time`)、`QUEUE_LEN_BYTES`(`unres_qlen_bytes`;`QUEUE_LEN`/`unres_qlen` 是同一存储的别名)、`PROXY_QLEN`(`proxy_qlen`)、`ANYCAST_DELAY`(`anycast_delay`)、`PROXY_DELAY`(`proxy_delay`)、`LOCKTIME`(`locktime`)。**v7.3.9 没有 `ucast_probes` 这个变量名**(那是 `ndisc` 文档里的术语,内核叫 `UCAST_PROBES`),也没有 `delay_first_probe_time`/`queue_len` 字段,只有对应的 `NEIGH_VAR_*` 下标。读用 `NEIGH_VAR(p, ATTR)`(`READ_ONCE`),写用 `NEIGH_VAR_SET()`(`neigh_var_set()` 置 `data_state` 位并 `WRITE_ONCE`),驱动初始化用 `NEIGH_VAR_INIT()`。

三个层级:**模板** `tbl->parms`(`arp_tbl`/`nd_tbl` 静态初始化的默认值,`net` 固定为 `init_net`)→ **每设备** `in_device->arp_parms`(`net/ipv4/devinet.c:280`)/`inet6_dev->nd_parms`(`net/ipv6/addrconf.c:403`),由 `neigh_parms_alloc()`(`net/core/neighbour.c:1760`)`kmemdup` 模板并挂入 `tbl->parms_list` → **每条目** `neigh_parms_clone()` 共享设备级参数的引用。`data_state` 位图记录"该设备的这个参数被用户显式设置过",`neigh_copy_dflt_parms()`(`:3635`)在修改 `default` 时只把值传播给**未设置过**的设备级参数;`inetdev_event()` 在给 `lo` 配置 `127.0.0.1` 时调用 `neigh_parms_data_state_setall()`(`net/ipv4/devinet.c:1626`)把回环口的参数全部标记为"已设置",此后改 `default` 不再影响 `lo`。`reachable_time` 是从 `BASE_REACHABLE_TIME` 派生的随机值(`neigh_set_reach_time()`),`qlen` 是 `pneigh_enqueue()` 用的代理队列计数。

### 2.4 `struct neigh_table` 与 `neigh_hash_table`

`include/net/neighbour.h:209(struct neigh_table)`。**整张表是全局的**(每个协议一份静态实例),不按 netns 复制;netns 隔离靠的是条目键含 `dev`、`dev` 属于某个 netns,以及 `pneigh_entry` 自带 `net` 字段。

| 字段 | 说明 |
| ---- | ---- |
| `family` / `entry_size` / `key_len` / `protocol` | `AF_INET`/`AF_INET6`;条目大小;键长(4/16);`ETH_P_IP`/`ETH_P_IPV6`,决定 `hh_cache` 的以太类型 |
| `hash(pkey, dev, hash_rnd)` / `key_eq(n, pkey)` | 哈希与键比较回调。ARP:`arp_hash()`(`net/ipv4/arp.c:211`)→ `arp_hashfn()`(`include/net/arp.h:13`,`key ^ hash32_ptr(dev)` 乘 `hash_rnd[0]`),`neigh_key_eq32`;NDISC:`ndisc_hash()`(`net/ipv6/ndisc.c:314`)→ `ndisc_hashfn()`(`include/net/ndisc.h:345`,4 个字各乘一个随机数),`neigh_key_eq128` |
| `constructor` / `pconstructor` / `pdestructor` / `proxy_redo` / `is_multicast` / `allow_add` | 创建条目/代理条目时的协议回调(`arp_constructor()`、`pndisc_constructor()` 加入 solicited-node 组播组、`parp_redo()`/`pndisc_redo()` 重放延迟的代理请求、`ndisc_allow_add()` 拒绝在已禁用 IPv6 的设备上添加) |
| `id` / `parms` / `parms_list` | `"arp_cache"`/`"ndisc_cache"`,也是 `/proc/net/stat/<id>` 的文件名;默认参数与所有设备级参数链表 |
| `gc_interval` / `gc_thresh1/2/3` / `last_flush` | `gc_interval` **只被读写、没有任何消费者**(`Documentation/networking/ip-sysctl.rst`:"Unused since kernel v2.6.8");三个阈值的语义见 §3.9 |
| `gc_work` / `managed_work` / `proxy_timer` / `proxy_queue` | 周期 GC 与 managed 探测两个 `delayed_work`;代理 ARP/NDP 的延迟发送定时器与队列 |
| `entries` / `gc_entries` / `gc_list` / `managed_list` | 条目总数 / 受 GC 管理的条目数(不含 `NUD_PERMANENT`、`NTF_EXT_LEARNED`、`NTF_EXT_VALIDATED`、回环设备条目)及对应链表 |
| `lock` / `last_rand` / `stats` | 保护哈希桶与各链表的自旋锁;上次重算 `reachable_time` 的时间;每 CPU `neigh_statistics`(`include/net/neighbour.h:118`) |
| `nht`(`struct neigh_hash_table __rcu *`) | 当前哈希表:`hash_heads[]`、`hash_shift`(桶数 = `1 << hash_shift`,初始 3)、`hash_rnd[NEIGH_NUM_HASH_RND = 4]`、`rcu`。扩容时整体替换并用 `call_rcu()` 释放旧表(`neigh_hash_grow()`,`net/core/neighbour.c:588`) |
| `phash_lock` / `phash_buckets` | 代理条目哈希(固定 16 桶,`PNEIGH_HASHMASK`,`net/core/neighbour.c:51`),`mutex` 保护写、RCU 保护读 |

### 2.5 `struct neigh_ops` 与六份实例

`include/net/neighbour.h:172(struct neigh_ops)`:`family`、`solicit(neigh, skb)`(发探测)、`error_report(neigh, skb)`(解析失败时处理排队的 skb)、`output`(慢路径)、`connected_output`(快路径)。

| 实例 | `solicit` / `error_report` | `output` | `connected_output` | 何时选用 |
| ---- | ------------------------- | -------- | ------------------ | -------- |
| `arp_generic_ops`(`net/ipv4/arp.c:130`)/ `ndisc_generic_ops`(`net/ipv6/ndisc.c:86`) | `arp_solicit`/`arp_error_report`;`ndisc_solicit`/`ndisc_error_report` | `neigh_resolve_output` | `neigh_connected_output` | 设备有 `header_ops` 但**没有** `header_ops->cache` |
| `arp_hh_ops`(`:138`)/ `ndisc_hh_ops`(`:94`) | 同上 | `neigh_resolve_output` | **`neigh_resolve_output`** | 设备支持 `hh_cache`(以太网);`connected_output` 也走 resolve 是为了在首次发送时懒初始化 `hh`,之后由 `neigh_output()` 直接走 `neigh_hh_output()` |
| `arp_direct_ops`(`:146`)/ `ndisc_direct_ops`(`:103`) | 无 | `neigh_direct_output` | `neigh_direct_output` | 设备没有 `header_ops`(无需链路层头),同时状态置 `NUD_NOARP` |

### 2.6 `struct hh_cache`:链路层头模板

`include/linux/netdevice.h:282(struct hh_cache)`:

```c
struct hh_cache {
	unsigned int	hh_len;		/* 0 = 未填充;以太网为 ETH_HLEN */
	seqlock_t	hh_lock;	/* 写侧(neigh_update_hhs/neigh_hh_init)与无锁读侧 */
#define HH_DATA_MOD	16			/* 头按 16 字节对齐 */
#define HH_DATA_OFF(__len)	(HH_DATA_MOD - (((__len - 1) & (HH_DATA_MOD - 1)) + 1))
#define HH_DATA_ALIGN(__len)	(((__len)+(HH_DATA_MOD-1))&~(HH_DATA_MOD - 1))
	unsigned long	hh_data[HH_DATA_ALIGN(LL_MAX_HEADER) / sizeof(long)];
};
```

- 头**存放在 `hh_data` 的末尾对齐位置**:14 字节的以太网头位于第一个 16 字节块的偏移 2(`HH_DATA_OFF(14) == 2`)。这样 `neigh_hh_output()` 只需 `memcpy(skb->data - 16, hh_data, 16)` 再 `__skb_push(skb, 14)`,无需分别对齐目的/源地址字段。
- `hh_len` 是发布标志:`eth_header_cache()`(`net/ethernet/eth.c:214`)在填完头后 `smp_store_release(&hh->hh_len, ETH_HLEN)`,读者(`neigh_resolve_output()`、`neigh_output()`、`neigh_update_hhs()`)用 `READ_ONCE`;`hh_len <= HH_DATA_MOD` 时拷贝 16 字节,否则拷贝 `HH_DATA_ALIGN(hh_len)`(VLAN、PPPoE 等更长的头)。
- 邻居地址变化时 `neigh_update_hhs()`(`net/core/neighbour.c:1290`)在 `write_seqlock_bh(&hh->hh_lock)` 下调用 `dev->header_ops->cache_update()`(`eth_header_cache_update()` 只改目的 MAC,`net/ethernet/eth.c:246`),读者用 `read_seqbegin/read_seqretry` 重试。

### 2.7 `struct pneigh_entry`(代理条目)

`include/net/neighbour.h:180`:`next`(`__rcu`)、`net`、`dev`(可为 NULL,表示整个 netns 的代理)、`free_node`/`rcu` union、`flags`(`NTF_PROXY`/`NTF_ROUTER` 等)、`protocol`、`permanent`、`key[]`。与 `struct neighbour` 完全独立:它只表示"如果有人问这个地址,替它应答",不保存链路层地址,也不参与 NUD 状态机。

### 2.8 `neigh_update()` 的标志

`include/net/neighbour.h:263`–`:271`:

| 标志 | 作用(见 §3.6 的规则) |
| ---- | ---- |
| `NEIGH_UPDATE_F_OVERRIDE` | 允许用新 `lladdr` 覆盖已缓存的地址 |
| `NEIGH_UPDATE_F_WEAK_OVERRIDE` | 已连接(`NUD_CONNECTED`)且地址不同时,不覆盖,改为把条目置 `NUD_STALE` |
| `NEIGH_UPDATE_F_OVERRIDE_ISROUTER` / `NEIGH_UPDATE_F_ISROUTER` | 允许改写 `NTF_ROUTER` / 新值是"路由器" |
| `NEIGH_UPDATE_F_USE` | `NTF_USE`:只清掉 `NUD_PERMANENT`,不改状态;调用方随后 `neigh_event_send()` 触发解析 |
| `NEIGH_UPDATE_F_MANAGED` | `NTF_MANAGED`:同上,并把条目挂入 `managed_list` 周期探测 |
| `NEIGH_UPDATE_F_EXT_LEARNED` / `NEIGH_UPDATE_F_EXT_VALIDATED` | 设置/清除对应扩展标志 |
| `NEIGH_UPDATE_F_ADMIN` | 管理面操作:可以修改 `NUD_NOARP`/`NUD_PERMANENT` 条目,并且"地址未变 + 新状态 STALE"时保留原状态 |

### 2.9 v7.3.9 名称核实表

| 清单中的名字 | v7.3.9 实际情况 |
| ----------- | --------------- |
| `neigh_ops.hh_output` / `queue_xmit` / `confirm` | 不存在;`hh_output` 由 inline `neigh_hh_output()` 承担,`queue_xmit` 由 `dev_queue_xmit()` 直调,`confirm` 是 inline `neigh_confirm()`(`include/net/neighbour.h:331`) |
| `hh_cache.hh_output` / `hh_refcnt` / `hh_next` / `hh_alignment` | 不存在;`hh_cache` 内嵌单个,对齐常量是 `HH_DATA_MOD`/`HH_DATA_ALIGN`/`HH_DATA_OFF` |
| `neighbour.ha_len` / `arp_queue_len` / `neighbour.next` | 不存在;长度用 `dev->addr_len`、队列只有 `arp_queue_len_bytes`、桶链用 `hlist_node hash`(没有 `next` 指针字段) |
| `neigh_parms.retrans_time` / `base_reachable_time` / `mcast_solicit` … | 都是 `data[NEIGH_VAR_*]` 下标,只有 `reachable_time`、`qlen` 是真字段 |
| `neigh_table.hash_buckets` / `hash_mask` / `hash_rnd_seqlock` / `gc_thresh` | 改为 `nht->hash_heads` / `hash_shift` / `hash_rnd[4]`(扩容整体换表,无 seqlock);阈值是 `gc_thresh1/2/3` |
| `neigh_lookup_nodev` / `neigh_lookup_create` / `neigh_sync` / `neigh_update_ext` | 不存在;对应 `___neigh_lookup_noref()`+`neigh_lookup()`、`___neigh_create()`、`neigh_update_hhs()`、`__neigh_update()` |
| `dst_neigh_output` | 不存在;`ip_finish_output2()`/`ip6_finish_output2()` 直接调 `neigh_output()` |
| `pneigh_lookup_and_create` / `pneigh_queue_purge`(导出) | 不存在;`pneigh_lookup()` + `pneigh_create()` 分开;`pneigh_queue_purge()` 是静态函数(`net/core/neighbour.c:352`) |
| `netevent_register_notifier` / `NETEVENT_NEIGH_DEAD` / `NETEVENT_PMTU_UPDATE` | `register_netevent_notifier()`;死亡通过 `NETEVENT_NEIGH_UPDATE` 通知(`neigh_cleanup_and_release()`);PMTU 走路由层,不是 netevent |
| `arp_confirm` / `arp_fwd` / `arp_redo` / `arp_process_request` / `arp_send_skb` / `arp_target_addr` / `arp_changeaddr` / `arp_redirect` / `arp_proto_init` / `ipv4_neigh_table` | 不存在;对应 `__ipv4_confirm_neigh()`(`include/net/arp.h:50`)、`arp_fwd_proxy()`/`arp_fwd_pvlan()`、`parp_redo()`、`arp_process()`、`arp_send_dst()`/`arp_send()`、无、`neigh_changeaddr(&arp_tbl, …)`、`__ip_do_redirect()`(路由层)、`arp_init()`、`arp_tbl` |
| `ndisc_tbl` / `ipv6_neigh_table` / `ndisc_recv_redirect` / `__ndisc_recv_ns` / `ndisc_ifinfo` / `ndisc_update?` | `nd_tbl`;`ndisc_redirect_rcv()`;`ndisc_recv_ns()`;`ndisc_ifinfo_sysctl_change()`;`ndisc_update()` 存在(`net/ipv6/ndisc.c:780`) |
| `CONFIG_ARPD` | 不存在;`app_probes` 现在只是 `neigh_app_ns()` 向 `RTNLGRP_NEIGH` 发一条 `RTM_GETNEIGH`,由用户态决定是否帮忙解析 |

## 3. 核心流程

### 3.1 表注册、每设备参数与 netns

`arp_init()`(`net/ipv4/arp.c:1515`)依次:`neigh_table_init(NEIGH_ARP_TABLE, &arp_tbl)` → `dev_add_pack(&arp_packet_type)` → `register_pernet_subsys(&arp_net_ops)`(每个 netns 创建 `/proc/net/arp`,`arp_net_init()`,`:1497`)→ `neigh_sysctl_register(NULL, &arp_tbl.parms, NULL)`(即 sysctl 目录 `net.ipv4.neigh.default`)→ `register_netdevice_notifier(&arp_netdev_notifier)`。`ndisc_init()`(`net/ipv6/ndisc.c:2005`)则是 `register_pernet_subsys(&ndisc_net_ops)`(创建 `net->ipv6.ndisc_sk`,hop limit 255、关闭组播回环)→ `neigh_table_init(NEIGH_ND_TABLE, &nd_tbl)` → `neigh_sysctl_register(NULL, &nd_tbl.parms, ndisc_ifinfo_sysctl_change)`;`ndisc_late_init()` 再注册设备事件通知链。

`neigh_table_init()`(`net/core/neighbour.c:1821`)把静态表"实例化":初始化各链表、`tbl->parms.net = &init_net`、分配每 CPU 统计、在 **`init_net.proc_net_stat`** 下创建 `/proc/net/stat/<id>`(`:1841`,因此其他 netns 的 `/proc/net/stat/` 里没有 `arp_cache`/`ndisc_cache`)、`nht = neigh_hash_alloc(3)`(8 个桶,随机 `hash_rnd`)、分配 16 个代理桶、默认 `entry_size`、`INIT_DEFERRABLE_WORK(gc_work)` 并在 `parms.reachable_time` 后首次运行、`managed_work` 立即排队、`proxy_timer`,最后 `rcu_assign_pointer(neigh_tables[index], tbl)`。`neigh_table_clear()`(`:1883`)的注释直言它"只在 `ndisc_cleanup()` 中调用,是死代码"(IPv6 模块已不可卸载)。表下标来自 `include/net/neighbour_tables.h`:`NEIGH_ARP_TABLE = 0`、`NEIGH_ND_TABLE = 1`、`NEIGH_LINK_TABLE = 2`(`neigh_xmit()` 的"直接按链路层地址封装"伪表)。

设备级参数在 `inetdev_init()`/`ipv6_add_dev()` 中 `neigh_parms_alloc()`,并随 `devinet_sysctl_register()`(`net/ipv4/devinet.c:2781`)/`addrconf_sysctl_register()`(`net/ipv6/addrconf.c:7417`)调用 `neigh_sysctl_register(dev, parms, handler)` 生成 `net.ipv4.neigh.<dev>` 目录;设备级表**提前终止**于 `NEIGH_VAR_BASE_REACHABLE_TIME_MS + 1`(`neigh_sysctl_register()`,`net/core/neighbour.c:3861`),所以 `gc_thresh*`/`gc_interval` 只在 `default` 下存在——它们是表级属性,不属于某个设备。IPv6 的 handler `ndisc_ifinfo_sysctl_change()`(`net/ipv6/ndisc.c:1932`)对 `retrans_time`/`base_reachable_time`(非 `_ms` 版本)打印弃用警告,写后刷新 `reachable_time` 并发 `RTM_NEWLINK` 通知;IPv4 的 `handler` 为 NULL,由 `neigh_proc_base_reachable_time()`(`net/core/neighbour.c:3751`)承担同样的"写后立即重算 `reachable_time`"。

### 3.2 查找与创建

```text
neigh_lookup(tbl, pkey, dev)                        net/core/neighbour.c:622  (加引用,统计 lookups/hits)
 └ __neigh_lookup_noref(tbl, pkey, dev)                include/net/neighbour.h:324
    └ ___neigh_lookup_noref(tbl, key_eq, hash, pkey, dev)  include/net/neighbour.h:303
       hash(pkey, dev, nht->hash_rnd) >> (32 - nht->hash_shift) → 桶内 RCU 遍历 n->dev == dev && key_eq
 快路径:__ipv4_neigh_lookup_noref(dev, key)   include/net/arp.h:22  (arp_hashfn;lo/ptp 的 key 归一为 INADDR_ANY)
       __ipv6_neigh_lookup_noref(dev, pkey)  include/net/ndisc.h:355 (ndisc_hashfn)
neigh_create → __neigh_create(tbl, pkey, dev, want_ref)   net/core/neighbour.c:735  (loopback 设备 exempt_from_gc)
 └ ___neigh_create(tbl, pkey, dev, flags, exempt_from_gc, want_ref)  :648
    ├ neigh_alloc()            :493  gc_thresh2/3 检查 → neigh_forced_gc();kzalloc;NUD_NONE;output = neigh_blackhole;dead = 1
    ├ tbl->constructor(n)           arp_constructor()/ndisc_constructor():换 parms、定 type/NUD_NOARP、选 ops、设 output
    ├ dev->netdev_ops->ndo_neigh_construct()
    ├ n->parms->neigh_setup(n)      (ndo_neigh_setup 在 parms_alloc 时存入)
    ├ n->confirmed = jiffies - 2 * BASE_REACHABLE_TIME   :684
    └ spin_lock_bh(&tbl->lock):
        entries > 桶数 → neigh_hash_grow(shift + 1)     :690/:588
        桶内再查一遍(与并发创建者竞争,命中则直接返回已有条目)
        dead = 0;非 exempt → gc_list;NTF_MANAGED → managed_list;hlist_add_head_rcu(hash, dev_list)
```

要点:

- `neigh_lookup()` 只是"RCU 查找 + `refcount_inc_not_zero`",并累加 `lookups`/`hits`;`ip_finish_output2()` 走的是 `ip_neigh_gw4()`(`include/net/route.h:408`):`__ipv4_neigh_lookup_noref()` 未命中则 `__neigh_create(&arp_tbl, &daddr, dev, false)`——**不要引用**,因为整个发送过程都在 `rcu_read_lock()` 内,`kfree_rcu()` 保证内存不会消失;`want_ref = false` 时新建条目的 `refcnt = 1` 是表自己的引用。
- `neigh_alloc()` 先递增 `tbl->gc_entries`,若超过 `gc_thresh3`,或超过 `gc_thresh2` 且距上次强制 GC 超过 5 秒,就同步调用 `neigh_forced_gc()`;仍超过 `gc_thresh3` 则打印 "neighbor table overflow"、计入 `table_fulls` 并返回 `-ENOBUFS`。`GFP_ATOMIC` 是因为调用方可能在软中断里。
- 新条目 `dead = 1`、`output = neigh_blackhole`(`:110`,丢包并返回 `-ENETDOWN`):只有成功插入哈希后才 `dead = 0`;任何失败路径 `neigh_release()` 都能看到 `dead` 已置位而正常销毁。`confirmed` 被故意设成"两个 `base_reachable_time` 之前"(与 `__neigh_update()` 中"地址变了但新状态未连接"时设的值相同):新条目被视为"从未被确认过",`ip neigh show` 的 `confirmed` 列与 NUD 定时器都以它为基准,直到某次 `NUD_CONNECTED` 更新把它设为 `jiffies`。
- `arp_constructor()`(`net/ipv4/arp.c:223`):回环/点对点设备把 `primary_key` 改写为 `INADDR_ANY`(与 `__ipv4_neigh_lookup_noref()` 的键归一化对应——所有走 ptp 设备的下一跳共享一条邻居);`neigh->type = inet_addr_type_dev_table()`;换成 `in_dev->arp_parms`;`!dev->header_ops` → `NUD_NOARP` + `arp_direct_ops`;组播 → `NUD_NOARP` + `arp_mc_map()` 映射 MAC;`IFF_NOARP`/`IFF_LOOPBACK` → `NUD_NOARP` + `dev_addr` 作 MAC;广播/ptp → `NUD_NOARP` + `dev->broadcast`;最后按 `header_ops->cache` 选 `arp_hh_ops`/`arp_generic_ops`,并按 `NUD_VALID` 选 `connected_output`/`output`。`ndisc_constructor()`(`net/ipv6/ndisc.c:326`)结构相同,差异是回环设备把 `type` 置 `RTN_LOCAL`、`in6_dev` 不存在直接失败。

### 3.3 发送路径:`neigh_output()` 三条分支

```text
ip_finish_output2()                              net/ipv4/ip_output.c:199
 ├ headroom < LL_RESERVED_SPACE(dev) 且有 header_ops → skb_expand_head()
 ├ lwtunnel_xmit_redirect() → lwtunnel_xmit()(12 篇)
 └ rcu_read_lock();neigh = ip_neigh_for_gw(rt, skb, &is_v6gw)   include/net/route.h:420
     │   rt_gw_family == AF_INET → ip_neigh_gw4(dev, rt_gw4)  │ AF_INET6 → ip_neigh_gw6(dev, rt_gw6), is_v6gw
     │   无网关 → ip_neigh_gw4(dev, ip_hdr(skb)->daddr)
     ├ sock_confirm_neigh(skb, neigh)            include/net/sock.h:2301
     │   skb 带 DST_PENDING_CONFIRM 且 sk_dst_pending_confirm → 清标志并 neigh_confirm(n)
     └ neigh_output(neigh, skb, is_v6gw)          include/net/neighbour.h:547
         ├ !skip_cache && (nud_state & NUD_CONNECTED) && hh_len → neigh_hh_output()  :507
         │     seqlock 读 hh_len → memcpy(skb->data - HH_DATA_MOD 或 -HH_DATA_ALIGN(hh_len))
         │     → __skb_push(skb, hh_len) → dev_queue_xmit()(03 篇)
         └ 否则 READ_ONCE(n->output)(n, skb):
              ├ neigh_connected_output()   net/core/neighbour.c:1631  seqlock 保护下 dev_hard_header() → dev_queue_xmit()
              ├ neigh_resolve_output()     :1596  neigh_event_send()==0 后:懒初始化 hh(neigh_hh_init :1577)→ dev_hard_header() → dev_queue_xmit()
              └ neigh_direct_output()      :1653  dev_queue_xmit()(无链路层头)
```

- **`skip_cache = is_v6gw`**:IPv4 路由经 IPv6 网关(4over6 场景)时,邻居来自 `nd_tbl`,`hh_cache` 里的以太类型是 `ETH_P_IPV6`,不能给 IPv4 包用(源码注释 "if crossing protocols, can not use the cached header"),于是跳过 `hh` 直走 `neigh->output`,由 `dev_hard_header()` 用 `skb->protocol` 现场构头。
- `neigh_hh_output()` 在 `memcpy` 前显式检查 `skb_headroom(skb) >= 16`(否则 `kfree_skb()` + `NET_XMIT_DROP`):源码注释指出 `skb_push()` 对"非对齐长度够、对齐长度不够"的情况会静默通过,这里必须拒绝;`ip_finish_output2()` 已按 `LL_RESERVED_SPACE(dev)`(至少 16 字节对齐,`include/linux/netdevice.h:306`)保证过 headroom,这是对隧道/VLAN 叠加场景的最后一道防线。seqlock 读侧重试覆盖了 `neigh_update_hhs()` 正在改目的 MAC 的情况:循环体内先复制、再 `read_seqretry()`,被打断就整体重抄,最终 `skb->data` 前的 16 字节一定来自同一次一致的写。
- `dev_hard_header()`(`include/linux/netdevice.h:3546`)→ `header_ops->create` = `eth_header()`(`net/ethernet/eth.c:79`):`skb_push(ETH_HLEN)`,写协议/源 MAC/目的 MAC(`neigh->ha`),返回 `ETH_HLEN`。为什么 `neigh_resolve_output()` 要包一层 `ha_lock` seqlock 重试:读 `neigh->ha` 时 `__neigh_update()` 可能正在 `write_seqlock(&neigh->ha_lock)` 下 `memcpy` 新地址,seqlock 保证读到的是完整的新值或完整的旧值。
- `neigh_hh_init()` 只在 `hh_len == 0` 且有 `header_ops->cache` 时执行一次:升级为写锁后调 `dev->header_ops->cache(n, hh, n->tbl->protocol)`,`eth_header_cache()` 用 `neigh->ha` 与 `dev->dev_addr` 填模板并发布 `hh_len`。此后同一条目的所有包都走 `neigh_hh_output()` 的 `memcpy` 快路径,不再进入 `dev_hard_header()`。

### 3.4 解析:`neigh_event_send()` → `__neigh_event_send()`

`neigh_event_send_probe()`(`include/net/neighbour.h:471`)先刷新 `used`,然后只在状态**不属于** `NUD_CONNECTED | NUD_DELAY | NUD_PROBE` 时才进入 `__neigh_event_send()`(`net/core/neighbour.c:1202`,§4.2)——`DELAY` 和 `PROBE` 已经有定时器在推进,不需要重复触发。状态机推进规则:

| 当前状态 | 动作 | 定时器 |
| -------- | ---- | ------ |
| `NUD_NONE` / `NUD_FAILED` | 若 `MCAST_PROBES + APP_PROBES > 0`:`probes = UCAST_PROBES`、`NUD_INCOMPLETE`;否则直接 `NUD_FAILED`,skb 以 `SKB_DROP_REASON_NEIGH_FAILED` 丢弃 | `now + (immediate_ok ? max(RETRANS_TIME, HZ/100) : 1)`;`immediate_ok = false` 用于 `neigh_managed_work()`,避免同一时刻所有 managed 条目一起发探测 |
| `NUD_STALE` | `NUD_DELAY`(**不**立即探测) | `now + DELAY_PROBE_TIME` |
| `NUD_INCOMPLETE`(含上一步刚进入) | skb 入 `arp_queue` 尾:`skb_dst_force()`;总字节超过 `QUEUE_LEN_BYTES` 时从队头丢最旧的(`NEIGH_QUEUEFULL`,`unres_discards` 统计) | — |
| `NUD_CONNECTED`/`DELAY`/`PROBE` | 返回 0,调用方直接发包 | — |
| `neigh->dead` | `STALE` 仍放行(交给 `neigh_resolve_output` 用旧 `ha` 封装),否则丢弃(`NEIGH_DEAD`) | — |

返回值约定:`0` 表示"现在就能发",skb 归调用方;`1` 表示已入队或已丢弃,调用方不得再碰 skb。`immediate_ok` 为真时在释放锁之前调用 `neigh_probe()`(`:1084`):克隆队尾 skb(`skb_peek_tail` + `skb_clone`,保证即使队列溢出探测报文也活着)、放锁、`neigh->ops->solicit(neigh, skb)`、`probes++`、释放克隆。

### 3.5 状态机定时器:`neigh_timer_handler()`

每条目一个 `timer_list`,到期时在 `write_lock(&neigh->lock)` 下按状态处理(`net/core/neighbour.c:1100`,§4.3):

| 状态 | 判定 | 转换 / 动作 |
| ---- | ---- | ----------- |
| `NUD_REACHABLE` | `now <= confirmed + reachable_time` | 仍存活,下一次 `confirmed + reachable_time` |
| | `now <= used + DELAY_PROBE_TIME` | 最近有流量 → `NUD_DELAY`,`neigh_suspect()`(output 切到 `ops->output`),定时 `now + DELAY_PROBE_TIME` |
| | 否则 | `NUD_STALE`,`neigh_suspect()`,`notify` |
| `NUD_DELAY` | `now <= confirmed + DELAY_PROBE_TIME` | 期间收到过对端报文(确认)→ `NUD_REACHABLE`,`neigh_connect()`,`notify` |
| | 否则 | `NUD_PROBE`,`probes = 0`,`notify`,定时 `now + max(RETRANS_TIME, HZ/100)` |
| `NUD_PROBE` / `NUD_INCOMPLETE` | — | 重设定时 `now + max(RETRANS_TIME, HZ/100)`,然后 `neigh_probe()` |
| `INCOMPLETE`/`PROBE` 且 `probes >= neigh_max_probes()` | `PROBE && NTF_EXT_VALIDATED` → `NUD_STALE`(由控制面兜底,不宣告失败);否则 `NUD_FAILED` + `neigh_invalidate()` | `notify`,不再探测 |

- `neigh_max_probes()`(`:1051`)= `UCAST_PROBES + APP_PROBES + (PROBE ? MCAST_REPROBES : MCAST_PROBES)`。配合 §3.4 的初值:`INCOMPLETE` 阶段 `probes` 从 `UCAST_PROBES` 起算,探测全部是组播/广播(ARP 默认 3 次,`MCAST_REPROBES` 默认 0);`PROBE` 阶段 `probes` 从 0 起算,前 `UCAST_PROBES`(3)次**单播**到缓存的 MAC,`APP_PROBES`(默认 0)次交给用户态,再 `MCAST_REPROBES`(默认 0)次组播,因此默认 3 次单播无应答即 `FAILED`。
- `neigh_invalidate()`(`:1059`):`res_failed++`,循环取出 `arp_queue` 中的 skb 调 `ops->error_report()`(`arp_error_report()`/`ndisc_error_report()` 都是 `dst_link_failure(skb)` → `ipv4_link_failure()`/`ip6_link_failure()` 发 ICMP 目的不可达 + 清路由例外,然后释放 skb)。循环中**先放锁再回调**,因为报错路径可能再次命中同一个邻居(源码注释 "very thin place")。
- `__neigh_notify(RTM_NEWNEIGH)` 与 `call_netevent_notifiers(NETEVENT_NEIGH_UPDATE)` 在解锁后执行,避免在锁内分配 netlink skb 或回调驱动。

### 3.6 更新:`__neigh_update()` 的转换规则

`__neigh_update(neigh, lladdr, new, flags, nlmsg_pid, extack)`(`net/core/neighbour.c:1371`,§4.4)是所有"外部信息"进入状态机的唯一入口——ARP 应答、ND NA/NS/RS、rtnetlink、ioctl、重定向都汇聚到这里。规则按源码顺序:

1. `dead` → 返回 `-EPERM`;非 `ADMIN` 且当前为 `NUD_NOARP`/`NUD_PERMANENT` → `-EPERM`(协议报文不能改静态条目)。
2. `neigh_update_flags()` 先处理 `EXT_LEARNED`/`MANAGED`/`EXT_VALIDATED` 三个标志位,变化则 `notify`,并标记 `gc_update`/`managed_update` 以便函数末尾调整 `gc_list`/`managed_list`。
3. `NTF_USE`/`NTF_MANAGED`:`new = old & ~NUD_PERMANENT`,写回即返回(不碰地址与定时器)。
4. `!(new & NUD_VALID)`(目标为 NONE/FAILED/INCOMPLETE):删定时器;原状态 `CONNECTED` 则 `neigh_suspect()`;写新状态;原 `INCOMPLETE|PROBE` 且新为 `FAILED` → `neigh_invalidate()`。
5. 地址比较:`dev->addr_len == 0`(无地址设备)→ `lladdr = neigh->ha`;未提供 `lladdr` 且旧状态无效 → `-EINVAL`("No link layer address given"),否则沿用旧 `ha`;提供了且与旧值相同 → `lladdr = neigh->ha`(标记"地址未变")。
6. `new & NUD_CONNECTED` → `confirmed = jiffies`(即使地址未变,收到 ARP 也算确认)。
7. **覆盖策略**(旧状态有效且地址不同):无 `OVERRIDE` → 有 `WEAK_OVERRIDE` 且旧状态 `CONNECTED` 则放弃新地址并置 `NUD_STALE`(防 ARP 投毒把活跃邻居瞬间改掉),否则返回 0 不做任何修改;有 `OVERRIDE` → 接受新地址。地址未变且 `new == STALE` 且非 `ADMIN` → `new = old`(避免一个广播请求把 REACHABLE 条目降级)。
8. `new != old` → 删旧定时器;`PROBE` 时 `probes = 0`;`IN_TIMER` 则按 `reachable_time` 或 0 起定时;写状态;`notify`。
9. 地址真的变了 → `write_seqlock(&neigh->ha_lock)` 下 `memcpy` 新地址,`neigh_update_hhs()` 刷新 `hh_cache` 的目的 MAC,若新状态非 `CONNECTED` 把 `confirmed` 设回"很久以前"。
10. `new != old` → `NUD_CONNECTED` 则 `neigh_connect()`(output 切到 `connected_output`),否则 `neigh_suspect()`。
11. 旧状态无效(`!(old & NUD_VALID)` 且新有效)→ `process_arp_queue = true`:解锁后 `neigh_update_process_arp_queue()`(`:1309`)把排队 skb 逐个取出,**重新按 `skb_dst()` 查一次顶层邻居**再 `n1->output(n1, skb)`——源码注释解释了原因:sch_teql 之类的 qdisc 可能用另一个邻居对象发包,必须重查而不是直接用当前条目。
12. 解锁后:`neigh_update_gc_list()`(PERMANENT 切换或 `gc_update`)、`neigh_update_managed_list()`、`call_netevent_notifiers(NETEVENT_NEIGH_UPDATE)`。

`locktime` 在 v7.3.9 的 `__neigh_update()` 里**不再使用**,它只在 `arp_process()` 里决定是否给 `NEIGH_UPDATE_F_OVERRIDE`(`net/ipv4/arp.c:925`:距上次 `updated` 超过 `locktime` 或是 gratuitous ARP 才允许覆盖);NDISC 则用 NA 的 `override` 标志位表达同一语义。

### 3.7 接收:ARP

`arp_rcv()`(`net/ipv4/arp.c:967`):`IFF_NOARP`、`PACKET_OTHERHOST`、`PACKET_LOOPBACK` 静默消费;`skb_share_check()`;`pskb_may_pull(arp_hdr_len(dev))`(`include/linux/if_arp.h:30`:`sizeof(struct arphdr) + (addr_len + 4) * 2`);校验 `ar_hln == dev->addr_len && ar_pln == 4`;清零 `NEIGH_CB(skb)`;`NF_HOOK(NFPROTO_ARP, NF_ARP_IN)` → `arp_process()`(`:702`,§4.6):

1. **头部校验**:按 `dev->type` 检查 `ar_hrd`/`ar_pro`(以太网/FDDI/802 接受 `ARPHRD_ETHER` 或 `ARPHRD_IEEE802`,`ar_pro` 必须 `ETH_P_IP`;AX.25/NETROM 另有规定);只接受 `ARPOP_REQUEST`/`ARPOP_REPLY`;按 `dev->addr_len` 解出 `sha`、`sip`、`tha`(IPv4 over IEEE 1394 无 `tha`)、`tip`。
2. **合法性**:`tip` 为组播、或非 `route_localnet` 下的环回地址 → 丢弃;`sip == tip` 且 `drop_gratuitous_arp` → 丢弃。
3. **IPv4 地址冲突检测**(RFC 2131 ACD):`sip == 0` 的请求且 `tip` 是本机地址、`arp_ignore()` 允许 → 回一个 `ARPOP_REPLY`(目标是 `sha`,即探测者),不创建条目。
4. **请求本机地址**:`ip_route_input_noref(skb, tip, sip, 0, dev)` 得 `RTN_LOCAL` → `arp_ignore()`(0–8 级,`IN_DEV_ARP_IGNORE` 取 `all` 与设备的最大值)与 `arp_filter()`(`arp_filter` 开启时反向路由出口必须等于入设备)都放行 → `neigh_event_ns(&arp_tbl, sha, &sip, dev)` 学习请求者并以 `NUD_STALE` 更新 → `arp_send_dst(ARPOP_REPLY, …, reply_dst)`。
5. **请求别人(代理 ARP)**:`IN_DEV_FORWARD` 且 `RTN_UNICAST`,且 `arp_fwd_proxy()`(`proxy_arp` 开启且 `medium_id` 不同)或 `arp_fwd_pvlan()`(`proxy_arp_pvlan`,同口回送)或存在 `pneigh_lookup(&arp_tbl, net, &tip, dev)` 代理条目 → 先学习请求者;若 `PROXY_DELAY == 0`、或包是 `PACKET_HOST`、或 `NEIGH_CB(skb)->flags & LOCALLY_ENQUEUED`(已经是延迟重放的)→ 立即回复,否则 `pneigh_enqueue()` 延迟一个随机时间(§3.11)。
6. **更新表项**(无论请求还是应答):`n = __neigh_lookup(&arp_tbl, &sip, dev, 0)`;若不存在且 `arp_accept()` 允许(`arp_accept` 0/1/2),仅对 gratuitous ARP(`arp_is_garp()`:`sip == tip`,应答还要求 `tha == sha`,且 `sip` 是 `RTN_UNICAST`)或源为单播的 `ARPOP_REPLY` 创建条目;`neigh_update(n, sha, state, override ? OVERRIDE : 0)`——**只有发往本机(`PACKET_HOST`)的单播应答才置 `NUD_REACHABLE`**,请求和广播应答一律 `NUD_STALE`(源码注释:"Broadcast replies and request packets do not assert neighbour reachability")。

`neigh_event_ns()`(`net/core/neighbour.c:1563`)= `__neigh_lookup(creat = lladdr || !dev->addr_len)` + `neigh_update(lladdr, NUD_STALE, OVERRIDE)`。

### 3.8 接收:NDISC

`ndisc_rcv()`(`net/ipv6/ndisc.c:1808`):`suppress_frag_ndisc` 拒绝分片的 ND 报文;`skb_linearize()`;**hop limit 必须是 255**(防止被路由器转发的伪造 ND);`icmp6_code` 必须为 0;按类型分派——`NDISC_NEIGHBOUR_SOLICITATION` 清 `NEIGH_CB` 后 `ndisc_recv_ns()`,`NDISC_NEIGHBOUR_ADVERTISEMENT` → `ndisc_recv_na()`,`NDISC_ROUTER_SOLICITATION` → `ndisc_recv_rs()`,`NDISC_ROUTER_ADVERTISEMENT` → `ndisc_router_discovery()`(06 篇/`addrconf`),`NDISC_REDIRECT` → `ndisc_redirect_rcv()`(校验源为 link-local、`CONFIG_IPV6_NDISC_NODETYPE` 时的 `skb->ndisc_nodetype`,然后 `icmpv6_notify()` 交给路由层 `rt6_do_redirect()`,见 §6)。类型常量在 `include/net/ndisc.h:9`。

`ndisc_recv_ns()`(`:789`,§4.7):

- 校验:长度、`target` 非组播、DAD(`saddr == ::`)时目的地址必须是 solicited-node 组播且**不得**带 SLLAO(RFC 4861 7.1.1);`ndisc_parse_options()`(`:220`,长度单位 8 字节,重复选项只取第一个,未知选项静默忽略,`ndisc_ops_parse_options()` 让 6LoWPAN 等设备自定义选项)。
- `target` 是本机地址:处于 `TENTATIVE`/`OPTIMISTIC` 且是 DAD → 比较 `ND_OPT_NONCE`(`RFC 7527`,自己的回环包忽略),否则 `addrconf_dad_failure(skb, ifp)` 宣告地址冲突;DAD → 向 all-nodes 组播发 NA(`solicited = false`);非 DAD 且本机非 optimistic → 忽略。VRF 从设备上的地址还会到 master 设备上再查一次。
- `target` 不是本机:anycast 地址,或(本机转发且 `proxy_ndp` 且 `pndisc_is_router()` 找到代理条目)→ 与 ARP 相同的 `PROXY_DELAY` 延迟逻辑(`pneigh_enqueue(&nd_tbl, …)`),否则 `SKB_DROP_REASON_IPV6_NDISC_NS_OTHERHOST`。
- 学习发送者:`__neigh_lookup(&nd_tbl, saddr, dev, !inc || lladdr || !dev->addr_len)`(组播 NS 只有带 SLLAO 才创建),`ndisc_update(dev, neigh, lladdr, NUD_STALE, WEAK_OVERRIDE | OVERRIDE, NS, &ndopts)`;只要邻居存在(或设备无 `header_ops`)就回 NA:`solicited = true`,`override = ifp && inc`(应答组播 NS 时不置 override,避免干扰其他主机的缓存)。

`ndisc_recv_na()`(`:988`):`target` 非组播;solicited NA 不得组播;`drop_unsolicited_na` 丢弃非 solicited;`target` 是本机 tentative 地址 → `addrconf_dad_failure()`(别人宣告了我们的地址),否则是本机地址 → 警告 "advertised our address";`neigh_lookup(&nd_tbl, &msg->target, dev)`;**RFC 9131**:条目不存在、带 TLLAO、本机转发且 `accept_untracked_na()`(0 关/1 开/2 需同前缀)→ 新建 `NUD_STALE` 条目;存在则 `ndisc_update(..., solicited ? REACHABLE : STALE, WEAK_OVERRIDE | (override ? OVERRIDE : 0) | OVERRIDE_ISROUTER | (router ? ISROUTER : 0), NA, &ndopts)`;若 `NTF_ROUTER` 由 1 变 0(路由器变成了主机)`rt6_clean_tohost()`(`net/ipv6/route.c:4797`)清掉以它为网关的路由。`ndisc_update()`(`:780`)就是 `neigh_update()` + `ndisc_ops_update()`(设备钩子,6LoWPAN 用)。

### 3.9 发送探测报文

**ARP**:`arp_solicit()`(`net/ipv4/arp.c:333`)先按 `arp_announce` 选源 IP(0:任何本机地址,优先触发探测的那个 skb 的 `saddr`;1:只在同网段时沿用 `saddr`;2:完全忽略 skb 的 `saddr`,由 `inet_select_addr(dev, target, RT_SCOPE_LINK)` 选主地址),再按 `probes` 决定单播/组播:`probes - UCAST_PROBES < 0` → `dst_hw = neigh->ha`(`neigh_ha_snapshot()` 读,状态无效时打印 "trying to ucast probe in NUD_INVALID");再减 `APP_PROBES` 仍 `< 0` → `neigh_app_ns()` 交给用户态;否则 `dst_hw = NULL` → `arp_create()` 用 `dev->broadcast`。`arp_send_dst()`(`:301`)→ `arp_create()`(`:545`):分配 `arp_hdr_len(dev) + LL_RESERVED_SPACE(dev) + needed_tailroom`,`dev_hard_header(…, ETH_P_ARP, dest_hw, src_hw, …)`,填 `arphdr`(`ar_hrd = dev->type`,FDDI 按 RFC 1390 填 `ARPHRD_ETHER`;`ar_pro = ETH_P_IP`;`ar_hln = addr_len`;`ar_pln = 4`;`ar_op`)与 `sha/sip/tha/tip` → `arp_xmit()`(`:661`)→ `NF_HOOK(NFPROTO_ARP, NF_ARP_OUT)` → `dev_queue_xmit()`。触发探测的 skb 的 `dst` 在设备未置 `IFF_XMIT_DST_RELEASE` 时被克隆给 ARP 包(`skb_dst_set(skb, dst_clone(dst))`),让 qdisc 的队列选择与 bonding 这类依赖 `skb_dst` 的驱动拿到同样的路由信息。`IFF_NOARP` 设备直接不发。免费 ARP(`inetdev_send_gratuitous_arp()`,`net/ipv4/devinet.c:1564`)与 ACD 应答也走 `arp_send()`。

**NDISC**:`ndisc_solicit()`(`net/ipv6/ndisc.c:740`):若触发探测的 skb 源地址是本机非 tentative 地址就用它作 NS 的 `saddr`,否则 `ndisc_send_ns()` 自己取 link-local 地址;同样的 `probes` 算术:单播 NS 直接发往 `target`(`ndisc_send_ns(dev, target, target, saddr, 0)`),app 阶段 `neigh_app_ns()`,否则发往 `addrconf_addr_solict_mult(target)`。`ndisc_ns_create()`(`:608`)构造 `struct nd_msg`(`icmp6hdr` + `target`)并附 `ND_OPT_SOURCE_LL_ADDR`(`__ndisc_fill_addr_option()`,8 字节对齐;`saddr == ::` 的 DAD NS 不带)与可选 `ND_OPT_NONCE`;`ndisc_send_skb()`(`:469`)在无 `skb_dst()` 时用 `icmpv6_flow_init()` + `icmp6_dst_alloc()` 取路由,算校验和,`ip6_nd_hdr()`(hop limit 255,traffic class 取 `ndisc_tclass`),`NF_HOOK(NFPROTO_IPV6, NF_INET_LOCAL_OUT)` → `dst_output()`。NA 由 `ndisc_send_na()`(`:525`)构造:`router`/`solicited`/`override` 三个标志位直接来自调用方,`inc_opt || force_tllao` 决定是否带 TLLAO,optimistic DAD 地址强制 `override = false`。邻居子系统发出的 ND 报文都通过 `ndisc_alloc_skb()`(`:414`)分配并把 `skb->sk` 设为 `net->ipv6.ndisc_sk`,绕过 `sock_alloc_send_pskb()` 的发送缓冲区限制。

### 3.10 垃圾回收

**周期 GC** `neigh_periodic_work()`(`net/core/neighbour.c:971`,§4.5):`neigh_table_init()` 在 `reachable_time` 后首次调度,之后每次运行末尾按 `BASE_REACHABLE_TIME >> 1`(默认 15 s)重新排队,在 `system_power_efficient_wq` 上执行。它先每 300 秒为所有 `neigh_parms` 重算一次随机 `reachable_time`;若 `entries < gc_thresh1` 直接结束;否则在 `tbl->lock` 下**遍历全部哈希桶**(不是旧版的"每次扫一部分"),对每个条目:跳过 `NUD_PERMANENT | NUD_IN_TIMER` 与 `NTF_EXT_LEARNED | NTF_EXT_VALIDATED`;修正 `used`;`refcnt == 1` 且(`NUD_FAILED` 或 `now` 不在 `[used, used + GC_STALETIME)` 内)→ 从哈希与设备链表摘除、`neigh_mark_dead()`、`neigh_cleanup_and_release()`;每扫完一个桶就释放 `tbl->lock` 并 `cond_resched()`(重新取 `nht`,允许期间扩容)。

**强制 GC** `neigh_forced_gc()`(`:253`):由 `neigh_alloc()` 在分配路径同步调用,目标是从 `gc_list` 头部(最旧)删除 `refcnt == 1` 且满足"`NUD_FAILED`/`NUD_NOARP`/组播键/`updated` 不在最近 5 秒内"之一的条目,直到达到 `gc_entries - gc_thresh2` 或超过 1 ms 时间预算(每 16 个检查一次 `ktime_get_ns()`);无论结果如何都刷新 `last_flush`。

**GC 名单维护**:`neigh_update_gc_list()`(`:147`)根据 `NUD_PERMANENT`/`NTF_EXT_LEARNED`/`NTF_EXT_VALIDATED` 增删 `gc_list`;`___neigh_create()` 对永久/外部学习条目和回环设备传 `exempt_from_gc = true`,不计入 `gc_entries`。**managed 条目**:`neigh_managed_work()`(`:1658`)每 `INTERVAL_PROBE_TIME_MS`(默认 5 s)遍历 `managed_list`,对每个条目 `neigh_event_send_probe(n, NULL, false)`——`NTF_MANAGED` 条目因此会周期性地经历 `STALE → DELAY → PROBE → REACHABLE`,保持可达(用于交换芯片上的控制面代管条目)。

### 3.11 设备事件与表项清理

| 事件 | ARP:`arp_netdev_event()`(`net/ipv4/arp.c:1324`) | NDISC:`ndisc_netdev_event()`(`net/ipv6/ndisc.c:1859`,`priority = ADDRCONF_NOTIFY_PRIORITY - 5`,先于 addrconf) |
| ---- | ---- | ---- |
| `NETDEV_CHANGEADDR` | `neigh_changeaddr(&arp_tbl, dev)` + `rt_cache_flush()` | `neigh_changeaddr(&nd_tbl, dev)` + `fib6_run_gc()`,再落入 `NETDEV_UP` 分支 |
| `NETDEV_UP` / `NETDEV_NOTIFY_PEERS` | 由 `inetdev_event()` 处理:`arp_notify` 开启时对每个地址发免费 ARP(`net/ipv4/devinet.c:1632`) | `ndisc_notify`(设备与 `all` 任一)→ `ndisc_send_unsol_na()`;`NOTIFY_PEERS` 无条件发非 solicited NA |
| `NETDEV_CHANGE` | `IFF_NOARP` 变化 → `neigh_changeaddr()`;`arp_evict_nocarrier` 且 `!netif_carrier_ok()` → `neigh_carrier_down()` | 同 ARP,但要求 `idev->cnf.ndisc_evict_nocarrier && devconf_all->ndisc_evict_nocarrier` 同时为真 |
| `NETDEV_DOWN` / `UNREGISTER` | `inetdev_destroy()` → `arp_ifdown(dev)`(`net/ipv4/devinet.c:336`);`fib_netdev_event()` 在禁用 IP 时也调 `arp_ifdown()`(`net/ipv4/fib_frontend.c:1472`) | `neigh_ifdown(&nd_tbl, dev)` + `fib6_run_gc()` |

- `neigh_changeaddr()`(`net/core/neighbour.c:454`):在 `tbl->lock` 下 `neigh_flush_dev(tbl, dev, skip_perm = false)`——设备 MAC 变了,所有条目的 `hh_cache` 源地址都失效,**连永久条目一起清**。
- `neigh_ifdown()`(`:487`,`skip_perm = false`)与 `neigh_carrier_down()`(`:481`,`skip_perm = true`,保留 `NUD_PERMANENT` 与 `NTF_EXT_VALIDATED` 条目——与路由子系统 `ignore_routes_with_linkdown` 的语义一致)都调用 `__neigh_ifdown()`(`:461`):flush 设备上的条目 → `pneigh_ifdown()` 删该设备的代理条目 → `pneigh_queue_purge()` 清代理队列 → 删除 `proxy_timer`。`dev == NULL` 时 flush 整张表。
- `neigh_flush_one()`(`:381`):先从哈希与设备链表摘除、删定时器、`neigh_mark_dead()`;若 `refcnt != 1`(还有人用,例如 skb 路由缓存持有的引用),则清空 `arp_queue`、把 `output` 换成 `neigh_blackhole`、状态改为 `NUD_NOARP`(原有效)或 `NUD_NONE`(源码称为 "stray"),让持有者在剩余生命周期里安全地丢包而不是用旧 MAC 发包;最后 `neigh_cleanup_and_release()`。
- `neigh_cleanup_and_release()`(`:116`)是统一的"销毁前通知"入口:`RTM_DELNEIGH` + `NETEVENT_NEIGH_UPDATE` + `neigh_release()`。`neigh_destroy()`(`:914`)在最后一个引用释放时:清 `arp_queue`、`ndo_neigh_destroy()`、`netdev_put`、`neigh_parms_put`、`entries--`、`kfree_rcu()`;若此时 `dead` 未置位则打印 "Destroying alive neighbour"(BUG)。
- `neigh_remove_one()`(`:236`):管理面删除路径(`neigh_delete()`/`arp_invalidate()`)用,只有在 `refcnt == 1` 时才真正摘除,否则什么都不做(条目已先被 `__neigh_update(NUD_FAILED)` 置为失效,等引用归零后由 GC 回收)。

### 3.12 代理 ARP / 代理 NDP(proxy neigh)

代理条目由三条路创建:`ip neigh add … proxy`(`neigh_add()` 看到 `NTF_PROXY` → `pneigh_create(tbl, net, dst, dev, ndm_flags, protocol, permanent = ndm_state & NUD_PERMANENT)`,`net/core/neighbour.c:2010`)、`arp_req_set_public()`(`SIOCSARP` + `ATF_PUBL` + 非零 `arp_netmask` → `pneigh_create(&arp_tbl, …, false)`,否则只是打开设备/全局的 `proxy_arp`,`net/ipv4/arp.c:1079`)、以及 `ip -6 neigh add proxy`(NDP 代理,`pndisc_constructor()` 会 `ipv6_dev_mc_inc()` 加入该地址的 solicited-node 组播组,否则收不到 NS)。两条消费路径:§3.7 第 5 步的 `pneigh_lookup()` 判定,以及 §3.8 的 `pndisc_is_router()`。

- `pneigh_lookup()`(`:754`):`pneigh_hash()`(`:744`,取键末 4 字节做折叠异或后 `& 0xF`)→ RCU 遍历,要求 `key` 相同、`net` 相同、`dev` 相同**或条目的 `dev == NULL`**。
- `pneigh_create()`(`:779`)/`pneigh_delete()`(`:834`):`tbl->phash_lock` 互斥;已存在则只更新 `flags`/`permanent`/`protocol`;删除调用 `pdestructor` 并 `call_rcu()`。
- `pneigh_enqueue()`(`:1719`):`p->qlen > PROXY_QLEN` 直接丢;`sched_next = neigh_proxy_delay()`(`:1708`,`jiffies + random(PROXY_DELAY)`);`NEIGH_CB(skb)->sched_next` 记录到期时间、置 `LOCALLY_ENQUEUED`;`timer_delete()` 旧定时器并取更早的到期时间;`skb_dst_drop()` + `dev_hold()` 后入 `tbl->proxy_queue`,`qlen++`,`mod_timer()`。
- `neigh_proxy_process()`(`:1672`):到期 skb 从队列摘除、`neigh_parms_qlen_dec()`;`netif_running(dev)` 时 `rcu_read_lock()` 下 `tbl->proxy_redo(skb)`(`parp_redo()` → `arp_process()`,`pndisc_redo()` → `ndisc_recv_ns()`),重放时因 `LOCALLY_ENQUEUED` 立即回复;否则释放;再按最早的 `sched_next` 重设定时器。随机延迟的目的(源码注释引用 RFC 2461):anycast/代理场景下多个代理同时应答会造成突发,延迟 0–`proxy_delay` 抹平。

### 3.13 netevent

`net/core/netevent.c` 只有一个 `ATOMIC_NOTIFIER_HEAD(netevent_notif_chain)`:`register_netevent_notifier()`(`:28`)、`unregister_netevent_notifier()`、`call_netevent_notifiers()`(`:59`)。事件(`include/net/netevent.h:26`):`NETEVENT_NEIGH_UPDATE`(`struct neighbour *`)、`NETEVENT_REDIRECT`(`struct netevent_redirect{old, new, neigh, daddr}`,`:19`)、`NETEVENT_DELAY_PROBE_TIME_UPDATE`(`struct neigh_parms *`)、`NETEVENT_IPV4/IPV6_MPATH_HASH_UPDATE`、`NETEVENT_IPV4_FWD_UPDATE_PRIORITY_UPDATE`(`struct net *`)。

`NETEVENT_NEIGH_UPDATE` 的产生点:`__neigh_update()` 末尾(状态/地址/标志有变化)、`neigh_timer_handler()` 末尾、`neigh_cleanup_and_release()`(条目即将销毁,`dead == 1`)、`net/ipv4/route.c:845`(`__ip_do_redirect()` 发现新网关邻居有效时,即便没改条目也通知驱动:新网关的邻居已有效,硬件可以更新下一跳的邻接信息);`NETEVENT_REDIRECT` 由 `rt6_do_redirect()`(`net/ipv6/route.c:4383`)发出;`NETEVENT_DELAY_PROBE_TIME_UPDATE` 由 `neigh_proc_update()`(`net/core/neighbour.c:3652`)在 sysctl 写 `delay_first_probe_time` 时发出(MLX5 用它同步硬件延迟探测定时)。注册者几乎全是交换芯片/网卡驱动与 RDMA:`mlxsw spectrum_router.c`、`mlx5 core/en/rep/neigh.c`、`rocker`、`nfp`、`prestera`、`sfc`、`cxgb4`、`irdma`、`ib_core/addr.c`、`ib_cma`(见 §6)。

### 3.14 控制面与 proc

- **rtnetlink**:`neigh_add()`(`RTM_NEWNEIGH`)默认 flags = `ADMIN | OVERRIDE | OVERRIDE_ISROUTER`;条目不存在且带 `NLM_F_CREATE` → `___neigh_create()`(永久/外部学习/外部验证条目 `exempt_from_gc`),`NTF_EXT_VALIDATED` 要求创建状态必须有效;存在时 `NLM_F_EXCL` → `-EEXIST`,无 `NLM_F_REPLACE` 则去掉两个 `OVERRIDE`;`NTF_USE`/`NTF_MANAGED` 在 `__neigh_update()` 之后再 `neigh_event_send(neigh, NULL)` 触发一次探测。`neigh_delete()`(`:1945`):`NTF_PROXY` → `pneigh_delete()`;否则 `__neigh_update(NULL, NUD_FAILED, OVERRIDE | ADMIN)` 后 `neigh_remove_one()`。`neightbl_set()`(`:2389`,`RTM_SETNEIGHTBL`)改 `gc_thresh1/2/3`、`gc_interval`(`NDTA_*`)与任意 `neigh_parms` 的 `NDTPA_*`;`neigh_get()`/`neigh_dump_info()`/`neightbl_dump_info()` 负责 `RTM_GETNEIGH`/`RTM_GETNEIGHTBL`,`__neigh_fill_info()`(`:2659`)输出 `ndm_state`、`NDA_LLADDR`(`neigh_ha_snapshot()`)、`NDA_CACHEINFO`(used/confirmed/updated/refcnt)、`NDA_PROBES`、`NDA_PROTOCOL`、`NDA_FLAGS_EXT`。
- **ioctl**(`arp_ioctl()`,`net/ipv4/arp.c:1265`,仅 IPv4):`SIOCSARP` → `arp_req_set()`(`:1099`):`ATF_PUBL` → `arp_req_set_public()`;否则 `__neigh_lookup_errno()` 后 `ATF_PERM` → `NUD_PERMANENT`(并隐含 `ATF_COM`),`ATF_COM` 带 MAC → 以该 MAC 更新,否则 `NUD_STALE` 且 `lladdr = NULL`(等解析)。`SIOCGARP` → `arp_req_get()`(`:1169`,`NUD_NOARP` 条目报 `ENXIO`,`arp_state_to_flags()` 把状态映射回 `ATF_PERM|ATF_COM`)。`SIOCDARP` → `arp_req_delete()` → `arp_invalidate(dev, ip, force = true)`(`:1205`:`neigh_update(NUD_FAILED)` + `neigh_remove_one()`;`force = false` 时有效条目直接返回成功,`fib_add_ifaddr()` 用它清理广播地址的旧条目,`net/ipv4/fib_frontend.c:1178`)。
- **`/proc/net/arp`**:`arp_seq_start()`(`:1481`)调 `neigh_seq_start(seq, pos, &arp_tbl, NEIGH_SEQ_SKIP_NOARP)`,`neigh_get_valid()`(`net/core/neighbour.c:3259`)按 `net_eq(dev_net(n->dev), net)` 过滤并跳过纯 `NUD_NOARP` 条目;`arp_seq_show()`(`:1464`)输出 `IP address / HW type / Flags / HW address / Mask / Device`,代理条目以 `ATF_PUBL | ATF_PERM` 与 `00:00:00:00:00:00` 显示。迭代器持有 `rcu_read_lock()` + `tbl->lock`,所以不会在 seq 读取期间扩容。
- **`/proc/net/stat/arp_cache`、`ndisc_cache`**:`neigh_stat_seq_show()`(`:3529`)每 CPU 一行:`entries allocs destroys hash_grows lookups hits res_failed rcv_probes_mcast rcv_probes_ucast periodic_gc_runs forced_gc_runs unresolved_discards table_fulls`(注意 `entries` 每行都打印同一个表级计数)。rtnetlink 的 `NDTA_STATS`(`neightbl_fill_info()`,`:2240`)输出同一组数据。

### 3.15 其他使用者

- `neigh_xmit(index, dev, addr, skb)`(`net/core/neighbour.c:3211`):按**表下标**查全局 `neigh_tables[]`,`NEIGH_ARP_TABLE` 用 `__ipv4_neigh_lookup_noref()` 快路径,其他表用 `__neigh_lookup_noref()`;未命中 `__neigh_create(..., want_ref = false)`;在 RCU 下 `neigh->output(neigh, skb)`。`NEIGH_LINK_TABLE` 是伪表:`dev_hard_header()` 直接用 `addr` 作链路层地址后 `dev_queue_xmit()`。调用方:MPLS(`net/mpls/af_mpls.c:483`、`net/mpls/mpls_iptunnel.c:135`)和 nftables `fwd netdev`(`net/netfilter/nft_fwd_netdev.c:183`)——它们拿到的是下一跳地址而非 MAC,需要邻居子系统替它们完成解析。
- `neigh_for_each()`(`:3160`)在 `rcu_read_lock()` + `tbl->lock` 下遍历所有条目,`mlxsw` 用它在 RIF 同步后回放整张表;`__neigh_for_each_release()`(`:3181`)在树内**没有调用者**(推测是 DECnet 时代遗留)。
- `__neigh_set_probe_once()`(`:1548`):把 `NUD_FAILED` 条目临时改成 `NUD_INCOMPLETE` 且 `probes = max`,只发一次探测;IPv6 路由的 `rt6_probe()`(`net/ipv6/route.c:676`)在 `RT6_LOOKUP_F_REACHABLE` 下发现网关邻居无效时用它做"路由器可达性探测"(经 workqueue 延迟到 `rt6_probe_deferred()` 发 NS,`:664`),这是 07 篇 §3.11 提到的 `rt6_probe` 的邻居侧实现。
- `neigh_hh_bridge()`(`include/net/neighbour.h:490`,`CONFIG_BRIDGE_NETFILTER`):网桥 netfilter 把 ARP/ND 重定向到本机后,出方向用 `hh_data` 恢复以太网头。

## 4. 关键代码走读

### 4.1 `include/net/neighbour.h:303(___neigh_lookup_noref)` —— 无锁查找

```c
	struct neigh_hash_table *nht = rcu_dereference(tbl->nht);
	struct neighbour *n;
	u32 hash_val;

	hash_val = hash(pkey, dev, nht->hash_rnd) >> (32 - nht->hash_shift);
	neigh_for_each_in_bucket_rcu(n, &nht->hash_heads[hash_val])
		if (n->dev == dev && key_eq(n, pkey))
			return n;

	return NULL;
```

**为什么这样写**:

- `hash`/`key_eq` 作为参数传入而不是直接用 `tbl->hash`,是为了让 `__ipv4_neigh_lookup_noref()` 这类每包热路径能传 inline 的 `arp_hashfn`/`neigh_key_eq32`,编译器把整个查找内联进 `ip_neigh_gw4()`,没有任何间接调用;通用路径 `__neigh_lookup_noref()` 则传 `tbl->hash`/`tbl->key_eq`。
- 桶数用 `>> (32 - hash_shift)` 取哈希高位:扩容时 `neigh_hash_grow()` 把同一个哈希值重新右移 `(32 - new_shift)` 位,只是实现里仍是全表 rehash(旧表整体替换、`call_rcu()` 释放)。
- 整个函数没有引用计数,返回的指针只在调用方的 RCU 读侧有效;需要跨出 RCU 区间时由外层 `neigh_lookup()`/`__ipv4_neigh_lookup()` 做 `refcount_inc_not_zero`。
- 返回 `NULL` 不区分"不存在"与"存在但正被销毁":后者的 `refcount` 为 0 且已不在哈希桶里,所以查找结果一定不是它;并发创建重复条目的竞态由 `___neigh_create()` 在 `tbl->lock` 内二次查找解决。

### 4.2 `net/core/neighbour.c:1202(__neigh_event_send)` —— 触发解析与排队

```c
	write_lock_bh(&neigh->lock);
	rc = 0;
	if (neigh->nud_state & (NUD_CONNECTED | NUD_DELAY | NUD_PROBE))
		goto out_unlock_bh;			/* 定时器已在推进 */
	if (neigh->dead)				/* STALE 仍放行,否则丢弃 */
		goto out_dead;
	if (!(neigh->nud_state & (NUD_STALE | NUD_INCOMPLETE))) {
		if (NEIGH_VAR(neigh->parms, MCAST_PROBES) +
		    NEIGH_VAR(neigh->parms, APP_PROBES)) {
			unsigned long next, now = jiffies;
			atomic_set(&neigh->probes, NEIGH_VAR(neigh->parms, UCAST_PROBES));
			neigh_del_timer(neigh);
			WRITE_ONCE(neigh->nud_state, NUD_INCOMPLETE);
			neigh->updated = now;
			/* ... immediate_ok ? next = now + max(RETRANS_TIME, HZ/100)
			 *     并立即 neigh_probe():next = now + 1;否则 FAILED */
			neigh_add_timer(neigh, next);
		}
	} else if (neigh->nud_state & NUD_STALE) {
		/* del_timer; nud_state = NUD_DELAY; add_timer(now + DELAY_PROBE_TIME) */
	}
	if (neigh->nud_state == NUD_INCOMPLETE) {
		if (skb) {
			/* 总字节超过 QUEUE_LEN_BYTES 时从队头丢最旧的 skb */
			skb_dst_force(skb);
			__skb_queue_tail(&neigh->arp_queue, skb);
			neigh->arp_queue_len_bytes += skb->truesize;
		}
		rc = 1;
	}
```

**为什么这样写**:

- `MCAST_PROBES + APP_PROBES == 0` 意味着协议根本不允许探测,此时直接 `NUD_FAILED`、丢弃 skb(`NEIGH_FAILED`),不浪费时间起定时器。
- `probes` 预置为 `UCAST_PROBES` 而不是 0:新条目没有可信的 MAC,前 `UCAST_PROBES` 次"单播"没有意义,预置后 `arp_solicit()` 的第一次判断就落到组播分支;而 `STALE → DELAY → PROBE` 路径由定时器 `atomic_set(&neigh->probes, 0)` 清零,先单播再组播(§3.5)。
- `STALE` 转入 `DELAY` 而**不立刻探测**:RFC 4861 的设计——如果对端正在给我们发数据,`DELAY` 期间 `__neigh_update()`/`neigh_confirm()` 会刷新 `confirmed`,定时器到期就回到 `REACHABLE`,省掉一轮探测;只有这段时间里没有任何"证据"才升级为 `PROBE`。
- `skb_dst_force()` 把 skb 上 `_skb_refdst` 的 `noref` 标志去掉并真正持有 `dst` 引用:skb 要在队列里跨越当前 RCU 区间存活,必须持引用;`neigh_update_process_arp_queue()` 重放时还会用 `dst_neigh_lookup_skb()` 重新查顶层邻居。
- 队列上限按 `truesize` 字节而非包数:GSO 大包与 64 字节小包的内存占用相差几十倍,字节上限才能限制真实内存;丢最旧的(队头)而不是拒绝新包,因为新包更可能是应用正在等待的。
- `immediate_ok` 为真时在持锁状态下直接调 `neigh_probe()`(它内部放锁、发探测、不再重新加锁),避免"先解锁再加锁"之间状态被定时器改掉的窗口;非立即探测路径(`neigh_managed_work()`)则把发探测留给 1 个 jiffie 后的定时器,让 managed 条目的探测错开。

### 4.3 `net/core/neighbour.c:1100(neigh_timer_handler)` —— 状态机推进

```c
	if (state & NUD_REACHABLE) {
		if (time_before_eq(now,
				   neigh->confirmed + neigh->parms->reachable_time)) {
			next = neigh->confirmed + neigh->parms->reachable_time;	/* 仍存活 */
		} else if (time_before_eq(now,
					  neigh->used +
					  NEIGH_VAR(neigh->parms, DELAY_PROBE_TIME))) {
			WRITE_ONCE(neigh->nud_state, NUD_DELAY);	/* 最近用过:等证据 */
			neigh_suspect(neigh);
			next = now + NEIGH_VAR(neigh->parms, DELAY_PROBE_TIME);
		} else {
			WRITE_ONCE(neigh->nud_state, NUD_STALE);
			neigh_suspect(neigh);
			notify = 1;
		}
	} else if (state & NUD_DELAY) {
		/* confirmed 在 DELAY_PROBE_TIME 内被刷新 → NUD_REACHABLE + neigh_connect();否则 → NUD_PROBE,probes = 0,notify */
	} else {
		next = now + max(NEIGH_VAR(neigh->parms, RETRANS_TIME), HZ/100);	/* PROBE|INCOMPLETE */
	}
	if ((neigh->nud_state & (NUD_INCOMPLETE | NUD_PROBE)) &&
	    atomic_read(&neigh->probes) >= neigh_max_probes(neigh)) {
		if (neigh->nud_state == NUD_PROBE && neigh->flags & NTF_EXT_VALIDATED)
			WRITE_ONCE(neigh->nud_state, NUD_STALE);
		else {
			WRITE_ONCE(neigh->nud_state, NUD_FAILED);
			neigh_invalidate(neigh);
		}
		notify = 1; skip_probe = true;
	}
```

**为什么这样写**:

- 函数开头在 `write_lock(&neigh->lock)` 下读 `state = neigh->nud_state`、`now = jiffies`、`next = now + HZ`,若 `!(state & NUD_IN_TIMER)`(定时器已被删除)直接跳出;下面从 `REACHABLE` 分支开始。
- `REACHABLE` 的到期基准是 `confirmed + reachable_time`,但**只有最近 `DELAY_PROBE_TIME` 内被使用过**才进 `DELAY`;没人用的条目直接 `STALE`,因为对它探测是浪费——等下次真要发包时 `__neigh_event_send()` 自然会 `STALE → DELAY`。
- `neigh_suspect()`/`neigh_connect()` 只是 `WRITE_ONCE(neigh->output, …)`,发包路径用 `READ_ONCE(n->output)` 读,所以切换输出函数无需与发包者同步;`neigh_output()` 读 `nud_state` 和 `hh_len` 的顺序以及 `neigh_hh_output()` 内部重读 `hh_len` 共同保证"状态刚变但 hh 还没更新"的窄窗口内也只会多发一个慢路径包。
- `DELAY → REACHABLE` 的判据是 `confirmed` 被 `DELAY_PROBE_TIME` 内刷新过:谁刷新?ARP 收包(`__neigh_update()` 对 `NUD_CONNECTED` 置 `confirmed`)、`neigh_confirm()`(传输层收到 ACK 后 `sock_confirm_neigh()`/`dst_confirm_neigh()`)。这就是 NUD "不需要显式探测也能确认可达"的核心。
- `NTF_EXT_VALIDATED` 条目探测失败退回 `STALE` 而非 `FAILED`:控制面声称它验证过这个条目,内核无权宣告失败,只能标记为可疑并继续用它发包(`STALE` 属于 `NUD_VALID`)。
- 定时器重设定时 `next` 至少离现在 `HZ/100`(源码后半段),防止 `RETRANS_TIME` 配成 0 时定时器立即到期自旋;`mod_timer()` 返回 0(之前未挂起)时要 `neigh_hold()` 配对函数末尾的 `neigh_release()`——定时器本身持有一个引用,保证回调期间条目不会被释放。

### 4.4 `net/core/neighbour.c:1371(__neigh_update)` —— 覆盖与确认

```c
	if (!dev->addr_len) {
		lladdr = neigh->ha;			/* 设备无需地址 */
	} else if (lladdr) {
		if ((old & NUD_VALID) && !memcmp(lladdr, neigh->ha, dev->addr_len))
			lladdr = neigh->ha;		/* 地址未变 */
	} else {
		if (!(old & NUD_VALID)) {
			NL_SET_ERR_MSG(extack, "No link layer address given");
			goto out;				/* err 已置 -EINVAL */
		}
		lladdr = neigh->ha;			/* 沿用旧地址 */
	}
	if (new & NUD_CONNECTED)
		neigh->confirmed = jiffies;
	err = 0;
	update_isrouter = flags & NEIGH_UPDATE_F_OVERRIDE_ISROUTER;
	if (old & NUD_VALID) {
		if (lladdr != neigh->ha && !(flags & NEIGH_UPDATE_F_OVERRIDE)) {
			update_isrouter = 0;
			if ((flags & NEIGH_UPDATE_F_WEAK_OVERRIDE) && (old & NUD_CONNECTED)) {
				lladdr = neigh->ha;
				new = NUD_STALE;
			} else
				goto out;
		} else if (lladdr == neigh->ha && new == NUD_STALE &&
			   !(flags & NEIGH_UPDATE_F_ADMIN)) {
			new = old;
		}
	}
```

**为什么这样写**:

- 用 `lladdr == neigh->ha` 这个**指针相等**而不是再比较一次内容,作为"地址未变"的标记:后面 `if (lladdr != neigh->ha)` 决定是否 `memcpy`、刷 `hh`、把 `confirmed` 设回过去,一次比较贯穿始终。
- `confirmed` 的更新放在覆盖判断**之前**:即使这次更新因为 `locktime`/无 `OVERRIDE` 而被拒绝,一个到达的 ARP 应答本身仍然是"对端活着"的证据(源码注释 "even if it doesn't change IP to MAC binding")。
- `old & NUD_VALID` 分支处理三种"新信息与旧信息冲突"的情形:(1) 地址不同且无权覆盖 → 不改;(2) 地址不同、`WEAK_OVERRIDE`、且旧状态已连接 → 保留旧地址但降为 `STALE`,让定时器走 `DELAY/PROBE` 去验证谁对(NDISC 的 NS/RS、非 solicited NA 都用这个 flag);(3) 地址相同但新状态是 `STALE` → 非管理面操作不得把一个更高的状态(如 `REACHABLE`)拉低,否则每个广播 ARP 请求都会让所有邻居抖动。
- `updated` 只在"真的要改"时才更新(源码紧随其后 `if (new != old || lladdr != neigh->ha)`):否则频繁的无效更新会不断后移 `arp_process()` 里的 `locktime` 窗口,使合法的地址变化永远被拒绝(源码注释 "risk to move the locktime window with noop updates")。

### 4.5 `net/core/neighbour.c:971(neigh_periodic_work)` —— 周期 GC

```c
	if (atomic_read(&tbl->entries) < READ_ONCE(tbl->gc_thresh1))
		goto out;				/* out: 按 BASE_REACHABLE_TIME/2 重新排队 */

	for (i = 0 ; i < (1 << nht->hash_shift); i++) {
		neigh_for_each_in_bucket_safe(n, tmp, &nht->hash_heads[i]) {
			write_lock(&n->lock);
			state = n->nud_state;
			if ((state & (NUD_PERMANENT | NUD_IN_TIMER)) ||
			    (n->flags & (NTF_EXT_LEARNED | NTF_EXT_VALIDATED))) {
				write_unlock(&n->lock);
				continue;
			}
			if (refcount_read(&n->refcnt) == 1 &&
			    (state == NUD_FAILED ||
			     !time_in_range_open(jiffies, n->used,
						 n->used + NEIGH_VAR(n->parms, GC_STALETIME)))) {
				hlist_del_rcu(&n->hash);
				hlist_del_rcu(&n->dev_list);
				neigh_mark_dead(n);
				write_unlock(&n->lock);
				neigh_cleanup_and_release(n);
				continue;
			}
			write_unlock(&n->lock);
		}
		spin_unlock_bh(&tbl->lock);
		cond_resched();			/* 重新取 nht,允许期间扩容 */
		spin_lock_bh(&tbl->lock);
		nht = rcu_dereference_protected(tbl->nht, lockdep_is_held(&tbl->lock));
	}
```

**为什么这样写**:

- 函数在 `spin_lock_bh(&tbl->lock)` 下先做两件事(省略):`time_after(jiffies, tbl->last_rand + 300 * HZ)` 时遍历 `parms_list` 重算 `reachable_time`;然后是下面的 `gc_thresh1` 判定与整表扫描。`reachable_time` 是 `base_reachable_time` 的 `[1/2, 3/2)` 随机值(`neigh_rand_reach_time()`,`:130`),每 5 分钟重抽一次:避免成千上万条目同时过期、同时发探测造成洪峰(RFC 4861 `ReachableTime` 的随机化要求)。
- `gc_thresh1` 是"低于这个数就根本不扫"的阈值,这就是它叫 "Minimum number of entries to keep" 的原因;扫描期间**只删除 `refcnt == 1` 的条目**:引用数 1 是表自己持有的那一个,说明没有路由缓存/skb/驱动还在用它。
- `used` 的修正是为从未发过包、只被收包确认过的条目(`used` 可能落后于 `confirmed`)兜底,保证过期判断不会误删刚确认的条目。
- 定时器在跑的条目(`IN_TIMER`)一定不会被删:它们的状态由 `neigh_timer_handler()` 负责推进到 `FAILED`/`STALE`,GC 只收割"既没人用、又没有定时器"的静默条目。
- 每个桶结束释放 `tbl->lock` 并重新读取 `nht`:几十万条目时整表扫描可能持续数毫秒,期间 `neigh_hash_grow()` 可能换表,重新取指针保证继续扫的是新表的剩余部分(源码注释 "It's fine to release lock here")。`queue_delayed_work` 用 `&tbl->parms` 即模板参数,不受设备级参数影响。

### 4.6 `net/ipv4/arp.c:702(arp_process)` —— 用收到的 ARP 更新表项

```c
	/* Update our ARP tables */
	n = __neigh_lookup(&arp_tbl, &sip, dev, 0);
	addr_type = -1;
	if (n || arp_accept(in_dev, sip)) {
		is_garp = arp_is_garp(net, dev, &addr_type, arp->ar_op,
				      sip, tip, sha, tha);
	}
	if (arp_accept(in_dev, sip)) {
		/* !n 且 (is_garp || (ARPOP_REPLY && sip 是本机 RTN_UNICAST 地址))
		 * → n = __neigh_lookup(&arp_tbl, &sip, dev, 1)  创建条目 */
	}
	if (n) {
		int state = NUD_REACHABLE;
		int override;
		override = time_after(jiffies,
				      n->updated +
				      NEIGH_VAR(n->parms, LOCKTIME)) ||
			   is_garp;
		/* 广播应答与请求报文不断言可达性 */
		if (arp->ar_op != htons(ARPOP_REPLY) ||
		    skb->pkt_type != PACKET_HOST)
			state = NUD_STALE;
		neigh_update(n, sha, state,
			     override ? NEIGH_UPDATE_F_OVERRIDE : 0, 0);
		neigh_release(n);
	}
```

**为什么这样写**:

- 第一段 `__neigh_lookup(..., creat = 0)` 只查找;`arp_accept()` 默认 0,**不主动学习** gratuitous ARP 与未经请求的应答——否则任何人发一个 "IP→我的 MAC" 的免费 ARP 就能劫持本机的出流量。已有条目则无论如何都会被更新(`n != NULL` 时绕过 `arp_accept`)。
- `arp_is_garp()` 要求 `sip == tip`,对 `ARPOP_REPLY` 还要求 `tha == sha`(真正的"免费"应答),且 `sip` 必须是 `RTN_UNICAST` 本机类型——防止用组播/广播地址做 GARP 刷表。
- `override` 由 `locktime` 决定:条目创建/上次变化后 1 秒内(默认 `locktime = 1 * HZ`)拒绝改地址。源码注释解释了动机:多个代理 ARP 同时应答时"取第一个",防止 arp trashing 并选择最快的路由器;`is_garp` 例外是因为地址迁移(主备切换)必须立刻生效。
- `state = NUD_STALE` 的条件是"不是单播应答"或"不是发给我的":只有 `pkt_type == PACKET_HOST` 的 `ARPOP_REPLY` 才算对端对我们探测的回应,其他报文只能证明"发送者存在于这个 MAC",不能证明它可达。
- `neigh_update()` 的 `flags` 只有 `OVERRIDE` 一位:没有 `ADMIN`,所以即使新状态为 `STALE` 而旧状态更高,也会被 §4.4 的规则保留旧状态。

### 4.7 `net/ipv6/ndisc.c:789(ndisc_recv_ns)` —— 学习发送者并应答

```c
	if (dad) {
		ndisc_send_na(dev, &in6addr_linklocal_allnodes, &msg->target,
			      !!is_router, false, (ifp != NULL), true);
		goto out;
	}

	if (inc)
		NEIGH_CACHE_STAT_INC(&nd_tbl, rcv_probes_mcast);
	else
		NEIGH_CACHE_STAT_INC(&nd_tbl, rcv_probes_ucast);

	/*
	 *	update / create cache entry
	 *	for the source address
	 */
	neigh = __neigh_lookup(&nd_tbl, saddr, dev,
			       !inc || lladdr || !dev->addr_len);
	if (neigh)
		ndisc_update(dev, neigh, lladdr, NUD_STALE,
			     NEIGH_UPDATE_F_WEAK_OVERRIDE|
			     NEIGH_UPDATE_F_OVERRIDE,
			     NDISC_NEIGHBOUR_SOLICITATION, &ndopts);
	if (neigh || !dev->header_ops) {
		ndisc_send_na(dev, saddr, &msg->target, !!is_router,
			      true, (ifp != NULL && inc), inc);
		if (neigh)
			neigh_release(neigh);
		reason = SKB_CONSUMED;
	}
```

**为什么这样写**:

- `inc` 表示 NS 是发到组播(通常是 solicited-node 组播)的。组播 NS 可能不带 SLLAO(IPv6 over 没有链路层地址的隧道),此时 `creat = !inc || lladdr || !dev->addr_len` 为假——**不**为无法获得 MAC 的组播 NS 创建条目;单播 NS(`!inc`)则总是创建,因为对方显然已有我们的 MAC 且在直接找我们。
- `WEAK_OVERRIDE | OVERRIDE` 同时给出:地址相同则正常更新;地址不同且条目 `CONNECTED` 时退化为 `STALE`(§4.4 规则 2),随后由定时器用单播 NS 验证新地址,避免一个伪造 NS 把默认网关的 MAC 改掉。`ndisc_update()` 相比 `neigh_update()` 多一步 `ndisc_ops_update()`,让 6LoWPAN 这类设备把 ND 选项里的信息写进私有区。
- NA 的 `solicited = true`、`override = (ifp != NULL && inc)`:`target` 是本机单播地址且请求是组播时置 `override`,让请求者用我们的 MAC 覆盖它可能缓存的旧值;应答 anycast/代理请求时不置 `override`,以免影响其他主机的缓存。`inc_opt = inc` 表示应答组播 NS 时带 TLLAO。
- `rcv_probes_mcast/ucast` 统计对应 `/proc/net/stat/ndisc_cache` 的两列,反映有多少 NS 是"别人在探测我"。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `CONFIG_SYSCTL` | 启用 `neigh_sysctl_register()`/`neigh_sysctl_*` 与整个 `net/*/neigh/` 目录 | `net/core/neighbour.c:3614`–`:3959`;`arp_init()`/`ndisc_init()` 中的条件编译 |
| `CONFIG_NET_NS` | 每 netns 的 `/proc/net/arp`、sysctl 头、`neigh_parms.net`;`pneigh_entry.net` 区分代理条目 | `arp_net_ops`、`register_net_sysctl_sz(neigh_parms_net(p), …)`、`net_eq()` 判定 |
| `CONFIG_PROC_FS` | `/proc/net/stat/arp_cache`、`ndisc_cache` | `neigh_table_init()` 的 `proc_create_seq_data()` |
| `CONFIG_IPV6` | 整个 `ndisc.c`;关闭时 `ip_neigh_gw6()` 返回 `-EAFNOSUPPORT`、`ipv4_confirm_neigh()` 跳过 v6 网关 | `include/net/ndisc.h:384`、`net/ipv4/route.c:447` |
| `CONFIG_IPV6_NDISC_NODETYPE` | 允许隧道/PPPoE 之类链路通过 `skb->ndisc_nodetype` 标记 RA/Redirect 发送者的路由器身份,拒绝主机或非授权路由器发的 Redirect | `net/ipv6/ndisc.c:1603(ndisc_redirect_rcv)`;由 `IPV6_SIT` 自动选中 |
| `CONFIG_BRIDGE_NETFILTER` | `neigh_hh_bridge()`:网桥 netfilter 把 ARP/ND 送入本机后用 `hh_data` 恢复 L2 头 | `include/net/neighbour.h:490` |
| `CONFIG_AX25` / `CONFIG_FDDI` / `CONFIG_FIREWIRE_NET` | `arp_create()`/`arp_rcv()`/`arp_hdr_len()` 中的硬件类型特例(AX.25 的 `ar_pro`、FDDI 的 `ar_hrd`、IEEE 1394 没有 `tha`) | `net/ipv4/arp.c:545`、`include/linux/if_arp.h:30` |
| `CONFIG_ARPD` | **不存在**(旧版 arpd netlink 支持已删除) | `app_probes` 现在只触发 `neigh_app_ns()` 的 `RTM_GETNEIGH` 多播 |

### 5.2 sysctl

**邻居表参数**(`net.{ipv4,ipv6}.neigh.default.*` 与 `net.{ipv4,ipv6}.neigh.<dev>.*`,`neigh_sysctl_register()` 生成;默认值来自 `arp_tbl.parms`/`nd_tbl.parms`):

| 参数 | 默认(IPv4 / IPv6) | 影响点 |
| ---- | ----------------- | ------ |
| `mcast_solicit` / `ucast_solicit` / `app_solicit` / `mcast_resolicit` | 3 / 3 / 0 / 0(两者相同) | `neigh_max_probes()`、`__neigh_event_send()` 的 `probes` 初值、`arp_solicit()`/`ndisc_solicit()` 的三阶段选择 |
| `retrans_time(_ms)` | 1 s / 1 s | 探测间隔与 `NUD_INCOMPLETE`/`NUD_PROBE` 定时器(`max(RETRANS_TIME, HZ/100)`) |
| `base_reachable_time(_ms)` / `gc_stale_time` / `delay_first_probe_time` | 30 s / 60 s / 5 s(两者相同) | `neigh_set_reach_time()` 派生 `reachable_time`;GC 过期窗口;`STALE→DELAY` 与 `DELAY→PROBE` 的等待 |
| `interval_probe_time_ms` | 5000 | `neigh_managed_work()` 对 `NTF_MANAGED` 条目的探测周期(范围 1 ms–24 h,`NTBL_PARM_MS_MAX`) |
| `unres_qlen_bytes` / `unres_qlen`(弃用) | `SK_WMEM_DEFAULT`(≈ `net.core.wmem_default`)/ 由此换算的包数 | `__neigh_event_send()` 的 `arp_queue` 上限;`unres_qlen` 由 `proc_unres_qlen()` 换算,写入时按 `SKB_TRUESIZE(ETH_FRAME_LEN)` 折回字节 |
| `proxy_qlen` / `proxy_delay` / `anycast_delay` / `locktime` | 64 / 0.8 s / 1 s / 1 s(IPv6 的 `locktime`、`app_solicit` 未设置即为 0) | `pneigh_enqueue()`;`neigh_proxy_delay()`;`anycast_delay` 在 v7.3.9 中**无内核消费者**(只能经 sysctl/`NDTPA_ANYCAST_DELAY` 读写,延迟应答实际用的是 `proxy_delay`);`arp_process()` 的覆盖窗口 |
| `gc_thresh1` / `gc_thresh2` / `gc_thresh3` / `gc_interval` | 128 / 512 / 1024 / 30 s(仅 `default`,表级) | `neigh_periodic_work()` 的起扫阈值;`neigh_alloc()` 的强制 GC 与硬上限;`gc_interval` **无消费者** |

写 `default` 的某个参数时,`neigh_proc_update()` 只把它复制到 `data_state` 未置位的设备级参数;`base_reachable_time(_ms)` 写后立即重算 `reachable_time`;`delay_first_probe_time` 写后广播 `NETEVENT_DELAY_PROBE_TIME_UPDATE`。

**ARP 相关**(`net.ipv4.conf.{all,<dev>}.*`,`net/ipv4/devinet.c:2691`–`:2721`;合成规则见 `include/linux/inetdevice.h:111`–`:140`:`arp_ignore`/`arp_announce`/`arp_accept`/`arp_notify` 取 `all` 与设备的最大值(`IN_DEV_MAXCONF`),`proxy_arp*`/`arp_filter`/`drop_gratuitous_arp` 为 `all || dev`(`IN_DEV_ORCONF`),`arp_evict_nocarrier` 要求两者都为 1(`IN_DEV_ANDCONF`),`medium_id` 只看设备自身):

| 参数 | 默认 | 作用 |
| ---- | ---- | ---- |
| `arp_ignore` | 0 | 是否/如何回应请求本机地址的 ARP(`arp_ignore()`,0–8 级) |
| `arp_announce` | 0 | ARP 请求的源 IP 选择策略(`arp_solicit()`,0–2 级) |
| `arp_accept` | 0 | 是否从 gratuitous ARP / 未经请求的应答创建新条目(`arp_accept()`,0–2 级) |
| `arp_filter` | 0 | 只在反向路由出口等于入设备时才回应(`arp_filter()`) |
| `arp_notify` | 0 | 设备 up/MAC 变化/`NETDEV_NOTIFY_PEERS` 时发免费 ARP(`inetdev_event()`) |
| `arp_evict_nocarrier` | 1 | 载波丢失时 `neigh_carrier_down()` 清缓存(无线漫游场景建议关闭) |
| `drop_gratuitous_arp` | 0 | 丢弃 `sip == tip` 的 ARP(有 ARP 代理的 802.11 部署) |
| `proxy_arp` / `proxy_arp_pvlan` / `medium_id` | 0 / 0 / 0 | 代理 ARP 开关与介质隔离(`arp_fwd_proxy()`/`arp_fwd_pvlan()`);`SIOCSARP` 的 `ATF_PUBL` 无掩码时改的就是 `proxy_arp` |

**NDISC 相关**(`net.ipv6.conf.{all,<dev>}.*`,`net/ipv6/addrconf.c`):

| 参数 | 作用 |
| ---- | ---- |
| `proxy_ndp` | 代理 NDP 开关(`ndisc_recv_ns()`;`ndisc_recv_na()` 忽略自己发出的代理 NA) |
| `accept_untracked_na` | RFC 9131:是否为不存在的条目从 NA 创建 `STALE` 条目(需本机转发) |
| `drop_unsolicited_na` | 丢弃非 solicited 的 NA(优先于上一项) |
| `ndisc_notify` | 设备 up/MAC 变化时发非 solicited NA(`NETDEV_UP`/`CHANGEADDR`/`NOTIFY_PEERS`) |
| `ndisc_evict_nocarrier` | 载波丢失时 `neigh_carrier_down()`(需 `all` 与设备同时为真) |
| `force_tllao` | 即便是 anycast/代理应答也在 NA 中附带 TLLAO |
| `suppress_frag_ndisc` | 拒绝分片的 ND 报文(`ndisc_suppress_frag_ndisc()`) |
| `ndisc_tclass` | 内核发出的 ND 报文的 traffic class(`ip6_nd_hdr()`) |
| `forwarding` | 主机模式下 `ndisc_recv_rs()` 不处理 RS、`ndisc_recv_na()` 不创建 untracked 条目;路由模式下 `ndisc_send_unsol_na()` 以 `router = 1` 发 NA |
| `rtr_probe_interval` | `rt6_probe()` 对网关邻居做可达性探测的最小间隔(07 篇) |

### 5.3 `/proc`、netlink、ioctl、tracepoint 与丢包原因

| 入口 | 内容 |
| ---- | ---- |
| `/proc/net/arp` | 每 netns;`IP address HW type Flags HW address Mask Device`,跳过纯 `NUD_NOARP` 条目,含代理条目(`arp_seq_ops`,`net/ipv4/arp.c:1489`) |
| `/proc/net/stat/arp_cache`、`/proc/net/stat/ndisc_cache` | 仅 `init_net`;每 CPU 一行 `neigh_statistics`(`neigh_stat_seq_show()`) |
| `RTM_NEWNEIGH`/`DELNEIGH`/`GETNEIGH`/`GETNEIGHTBL`/`SETNEIGHTBL` | `ip neigh add/del/show`、`ip neightbl show/set`;多播组 `RTNLGRP_NEIGH`(`__neigh_notify()` 发 `RTM_NEWNEIGH`/`RTM_DELNEIGH`,`neigh_app_ns()` 发 `RTM_GETNEIGH`) |
| `SIOCSARP`/`SIOCGARP`/`SIOCDARP` | `arp_ioctl()`,`arpreq` 结构,仅 IPv4,写操作需 `CAP_NET_ADMIN` 与 `rtnl_net_lock()` |
| tracepoint `neigh:*` | `neigh_create`、`neigh_update`、`neigh_update_done`、`neigh_timer_handler`、`neigh_event_send_done`、`neigh_event_send_dead`、`neigh_cleanup_and_release`(`include/trace/events/neigh.h`) |
| `SKB_DROP_REASON_NEIGH_*` | `NEIGH_CREATEFAIL`(`ip_finish_output2()` 建邻居失败)、`NEIGH_FAILED`、`NEIGH_QUEUEFULL`、`NEIGH_DEAD`、`NEIGH_HH_FILLFAIL`(`dev_hard_header()` 失败);NDISC 另有 `IPV6_NDISC_BAD_OPTIONS`/`IPV6_NDISC_HOP_LIMIT`/`IPV6_NDISC_BAD_CODE`/`IPV6_NDISC_FRAG`/`IPV6_NDISC_NS_OTHERHOST` |

## 6. 与其他模块的交互

- **设备层**(整体见 [00-net-overview.md](./00-net-overview.md)、[03-net-tx-rx.md](./03-net-tx-rx.md)):`neigh_hh_output()`/`neigh_direct_output()` 直调 `dev_queue_xmit()`;`neigh_resolve_output()`/`neigh_connected_output()`/`arp_create()` 调 `dev_hard_header()` → `header_ops->create`(`eth_header()`);`hh_cache` 由 `header_ops->cache`/`cache_update` 填充与更新;`LL_RESERVED_SPACE()` 决定 headroom;`net_device->neighbours[]`、`neigh_priv_len`、`ndo_neigh_setup/construct/destroy` 是设备与邻居子系统的四个接口;`netif_carrier_ok()`/`netif_running()` 影响 flush 与代理重放。
- **IP 层**([06-net-ip.md](./06-net-ip.md)):`ip_finish_output2()`/`ip6_finish_output2()` 是唯一的主机发包入口;`ip6_forward()` 在同口进出时调 `ndisc_send_redirect()`(`net/ipv6/ip6_output.c:647`);`icmpv6_rcv()` 把类型 133–137 交给 `ndisc_rcv()`;`ndisc_send_skb()` 经 `NF_INET_LOCAL_OUT` + `dst_output()` 发出;`dst_link_failure()` 最终由 `ipv4_link_failure()`/`ip6_link_failure()` 发 ICMP 不可达并清路由例外。
- **路由子系统**([07-net-route.md](./07-net-route.md)):`dst_ops.neigh_lookup`(`ipv4_neigh_lookup()`/`ip6_dst_neigh_lookup()`)与 `confirm_neigh`(`ipv4_confirm_neigh()`/`ip6_confirm_neigh()`)供 `dst_neigh_lookup()`/`dst_neigh_lookup_skb()`/`dst_confirm_neigh()` 使用;`rt_gw4`/`rt6i_gateway` 是邻居键;`__ip_do_redirect()` 要求新网关的邻居 `NUD_VALID` 才创建 fnhe,否则 `neigh_event_send()` 并在成功后发 `NETEVENT_NEIGH_UPDATE`;`rt6_do_redirect()` 用 `dst_confirm_neigh()` + `ndisc_update(NUD_STALE)` + `NETEVENT_REDIRECT`;`rt_cache_flush()` 与 `neigh_changeaddr()` 在 `NETDEV_CHANGEADDR` 时成对调用;`rt6_probe()` 用 `__neigh_set_probe_once()` 探测网关可达性。
- **传输层**([09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md)):TCP/UDP/raw/ping 在收到对端确认(或 `MSG_CONFIRM`)时 `dst_confirm_neigh()` → `neigh_confirm()` 刷新 `confirmed`;`sk_dst_pending_confirm` 置位时 `ip_finish_output2()` 经 `sock_confirm_neigh()` 确认;传输层看到的只有 `-EHOSTUNREACH` 之类的错误,由 `error_report()` 路径产生。
- **netfilter**([13-net-netfilter.md](./13-net-netfilter.md)):`arp_rcv()` 的 `NF_ARP_IN`、`arp_xmit()` 的 `NF_ARP_OUT`(arptables 用)、`ndisc_send_skb()` 的 `NF_INET_LOCAL_OUT`;`nft_fwd_netdev` 用 `neigh_xmit()` 替代邻居解析;网桥 netfilter 的 `neigh_hh_bridge()`。
- **控制面**([05-net-netlink.md](./05-net-netlink.md)):`RTM_*NEIGH`/`RTM_*NEIGHTBL` 处理器由 `neigh_init()` 注册(`RTNL_FLAG_DOIT_UNLOCKED` 等);`__neigh_notify()` 用 `GFP_ATOMIC` 分配并在 `rcu_read_lock()` 内 `rtnl_notify()`,因为调用点可能在定时器/软中断。
- **地址配置**(`addrconf`,06 篇 brief):DAD 用 `ndisc_send_ns(dev, &ifp->addr, &mcaddr, &in6addr_any, …)`(`net/ipv6/addrconf.c:4339`),冲突由 `addrconf_dad_failure()` 处理;RS 由 `ndisc_send_rs()` 发送;`ndisc_router_discovery()` 处理 RA;`inetdev_event()` 发免费 ARP。
- **同步与并发**:`tbl->lock`(`spin_lock_bh`)保护哈希与链表,`neigh->lock`(rwlock)保护单条目,`ha_lock`/`hh_lock`(seqlock)服务无锁读者,`phash_lock`(mutex)保护代理哈希;RCU 保护查找与 `kfree_rcu()` 回收(`want_ref = false` 的发送路径完全依赖 RCU),见 [20-rcu.md](../sync/20-rcu.md)、[19-lock.md](../sync/19-lock.md)、[51-rwlock-rwsem.md](../sync/51-rwlock-rwsem.md)。`neigh_timer_handler()` 运行在定时器软中断,`arp_rcv()`/`ndisc_rcv()` 运行在 NAPI/软中断,因此所有这些路径都用 `GFP_ATOMIC`,见 [08-softirq.md](../interrupt/08-softirq.md)。`gc_work`/`managed_work` 是 `system_power_efficient_wq` 上的 deferrable work,`rt6_probe_deferred()` 也在 workqueue 上发 NS,见 [21-workqueue.md](../sync/21-workqueue.md)。定时器与 `timer_delete_sync()`/`timer_delete()` 的配对(`neigh_add_timer`/`neigh_del_timer` 的引用计数)是等待-通知的经典模式,见 [49-wait-queue.md](../sync/49-wait-queue.md)。
- **net namespace**([59-namespace.md](../process/59-namespace.md)):`neigh_table` 全局共享,靠 `dev` 归属隐式隔离;`pneigh_entry.net`、`neigh_parms.net` 显式记录;`/proc/net/arp` 与 sysctl 头是 pernet 资源;`/proc/net/stat/*_cache` 只在 `init_net`。
- **驱动与硬件卸载**:`ndo_neigh_construct()`/`ndo_neigh_destroy()`/`ndo_neigh_setup()`(i40e、IPoIB、6LoWPAN 用 `neigh_priv_len`);`register_netevent_notifier()` 的使用者(mlxsw `spectrum_router.c`、mlx5 `en/rep/neigh.c` 与 `en_accel/ipsec.c`、rocker、nfp、prestera、sfc、cxgb4/4uld、cxgb3、irdma、`ib_core/addr.c`、`ib_cma`)监听 `NETEVENT_NEIGH_UPDATE`/`NETEVENT_REDIRECT`/`NETEVENT_DELAY_PROBE_TIME_UPDATE` 把软件邻居表同步到 ASIC,并在驱动侧用 `neigh_event_send(n, NULL)` 触发解析(所以 `__neigh_event_send()` 必须容忍 `skb == NULL`)。
- **MPLS / 轻量隧道**:`neigh_xmit()` 为 MPLS 与 `lwtunnel` 用户提供"按地址直接封装"的能力(`NEIGH_LINK_TABLE` 用 `dev->dev_addr`),`ip_finish_output2()`/`ip6_finish_output2()` 在邻居解析之前先处理 `lwtunnel_xmit_redirect()`;细节见 [12-net-sched.md](./12-net-sched.md) 与 07 篇。

## 7. 参考资料

- `Documentation/networking/ip-sysctl.rst` —— `neigh/default/*`、`conf/*/*arp_*`、`proxy_arp*`、`ndisc_*`、`proxy_ndp`、`accept_untracked_na` 等全部 sysctl 的语义与默认值(含 `gc_interval` "Unused since kernel v2.6.8")
- `Documentation/networking/ipv6.rst` —— IPv6 邻居发现、DAD 与 sysctl 概览
- `Documentation/networking/snmp_counter.rst` —— `/proc/net/stat/` 下各统计文件的通用读法(邻居表两份统计文件的列定义见 §3.14)
- RFC 826(ARP)、RFC 5227(IPv4 地址冲突检测,探测报文格式沿用 RFC 2131,源码注释亦引用 RFC 2131)、RFC 4861/4862(NDISC、SLAAC 与 DAD)、RFC 7527(NOUNCE 选项)、RFC 9131(对 untracked NA 的处理)、RFC 3069(代理 ARP 私有 VLAN)
- 相关文档:[03-net-tx-rx.md](./03-net-tx-rx.md)(`dev_hard_header()`/`header_ops`/`dev_queue_xmit()`)、[06-net-ip.md](./06-net-ip.md)(`ip_finish_output2()`、`icmpv6_rcv()`、`in_device->arp_parms`)、[07-net-route.md](./07-net-route.md)(`dst_ops->neigh_lookup`、重定向、`rt6_probe`)、[05-net-netlink.md](./05-net-netlink.md)(`RTM_*NEIGH` 分发)、[09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md)(`dst_confirm_neigh()` 的调用者)、[13-net-netfilter.md](./13-net-netfilter.md)(`NF_ARP_*`)、[20-rcu.md](../sync/20-rcu.md)(无锁查找)、[21-workqueue.md](../sync/21-workqueue.md)(`gc_work`/`managed_work`)、[49-wait-queue.md](../sync/49-wait-queue.md)、[08-softirq.md](../interrupt/08-softirq.md)(软中断上下文约束)、[59-namespace.md](../process/59-namespace.md)(pernet 资源)
