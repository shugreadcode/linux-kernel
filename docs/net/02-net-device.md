# 02 网络设备层:net_device、注册与 NAPI

> **对应源码**:`net/core/dev.c`、`include/linux/netdevice.h`、`net/core/dev_ioctl.c`、`net/core/net-sysfs.c`、`net/core/link_watch.c`、`net/core/netdev_queues.c`、`net/core/netdev_rx_queue.c`、`net/core/dev_addr_lists.c`
> **辅助源码**:`net/core/dev_api.c`、`net/core/dev.h`、`net/core/netdev_work.c`、`net/core/net-procfs.c`、`net/sched/sch_generic.c`、`include/linux/netdev_features.h`、`include/net/netdev_rx_queue.h`、`include/net/netdev_lock.h`
> **内核版本**:v7.3.9

## 1. 概述

网络协议栈只认一种设备抽象:`struct net_device`。无论是 PCIe 网卡、loopback、VLAN 子接口还是 bridge,在核心眼里都是一个 `net_device` 加上一组回调(`netdev_ops`)。设备层的职责就是**管理这个对象的全生命周期** —— 分配、注册、打开/关闭、地址与多播列表维护、特性协商、链路状态跟踪、注销与释放 —— 并把它通过 sysfs/proc/ioctl/rtnetlink 暴露给用户态。驱动作者只需要填 `netdev_ops` 与若干字段,再调用 `register_netdev()`;核心负责把它挂进名字空间、创建 `/sys/class/net/<name>/`、广播 `NETDEV_REGISTER` 通知。

本篇讲的是**对象模型与控制面**:`struct net_device` 的字段布局与锁规则(§2)、注册/注销状态机(§3.2–3.3)、开关与 flags 语义(§3.4)、地址列表与 rx_mode 下推(§3.5)、carrier 与 linkwatch(§3.6)、特性协商(§3.7)、NAPI 对象生命周期(§3.8)、引用计数与查找(§3.9)、上下层设备关系(§3.10)、统计与导出接口(§3.11)。数据面(发送、接收、NAPI poll 的执行)留给 [03-net-tx-rx.md](./03-net-tx-rx.md)。

### 1.1 分层与入口

驱动的入口是 `register_netdev()`/`unregister_netdev()`、`netif_carrier_on()`/`off()`、`netif_napi_add()`;用户态的入口是 rtnetlink、ioctl、sysfs、proc,它们最终都汇入 `net/core/dev.c` 中不加锁的 `netif_*()` 内部函数。

```mermaid
flowchart TD
    U["用户态<br/>ip / ethtool / ioctl(SIOCSIFFLAGS…) / sysfs / proc"]
    K["控制面入口<br/>rtnetlink(05) · dev_ioctl() · net-sysfs.c · net-procfs.c"]
    D["设备对象核心 net/core/dev.c<br/>alloc/register/open/close/unregister · dev_addr_lists.c<br/>link_watch.c · 特性协商 · 引用计数 · 通知链"]
    N["NAPI / 队列对象<br/>napi_struct · netdev_queue · netdev_rx_queue"]
    S["调度层 net/sched/sch_generic.c(12)<br/>dev_init_scheduler / dev_activate / dev_deactivate / dev_watchdog"]
    P["协议层 06/08/09…<br/>netdev 通知链 + dev_get_by_*"]
    R["驱动 drivers/net/<br/>ndo_open / ndo_start_xmit / netif_napi_add …"]
    U --> K --> D
    D --> N
    D --> S
    D -- "call_netdevice_notifiers()" --> P
    P -- "dev_hold()/dev_put()" --> D
    R -- "register_netdev() / netif_carrier_on() / netif_napi_add()" --> D
```

### 1.2 命名约定:v7.x 与旧内核的差异

v7.x 把大量 `dev_xxx()` 拆成两层:**不加锁的 `netif_xxx()`**(核心内部使用)和**取锁的 `dev_xxx()` 包装**(多数移到 `net/core/dev_api.c`)。读源码或旧资料时要对上号:

| 旧名(≤6.x) | v7.3.9 中的名字 | 说明 |
| ---------- | --------------- | ---- |
| `dev_open()` / `dev_close()` | `netif_open()` / `netif_close()`(`net/core/dev.c`)+ `dev_open()` / `dev_close()`(`net/core/dev_api.c:197`、`:218`) | 后者多一层 `netdev_lock_ops()` |
| `dev_change_flags()` / `dev_get_flags()` | `netif_change_flags()`(`net/core/dev.c:9996`)+ `dev_change_flags()`(`net/core/dev_api.c:62`) / `netif_get_flags()`(`net/core/dev.c:9874`) | 包装层还会 `netif_rx_mode_sync()` |
| `dev_set_promiscuity()` / `dev_set_allmulti()` | `netif_set_promiscuity()` / `netif_set_allmulti()` + `dev_api.c` 包装 | |
| `dev_change_name()` / `dev_change_net_namespace()` / `dev_set_mtu()` / `dev_change_tx_queue_len()` / `dev_change_proto_down()` | `netif_change_name()` / `__dev_change_net_namespace()` / `netif_set_mtu_ext()` / `netif_change_tx_queue_len()` / `netif_change_proto_down()` + `dev_api.c` 包装 | |
| `rollback_registered_many()` | `unregister_netdevice_many_notify()`(`net/core/dev.c:12588`) | |
| `netdev_wait_allrefs()` | `netdev_wait_allrefs_any()`(`net/core/dev.c:11794`) | 批量等待 |
| `dev_get_by_flags()` / `dev_change_carrier()` | `netdev_get_by_flags_rcu()`(`net/core/dev.c:1326`) / `netif_change_carrier()` | |
| `dev_txq_stats_fold()`、`netdev_queue_num()`、`netdev_freemem()`、`linkwatch_init()` | **不存在** | `dev_txq_stats_fold` 已随 txq stats 合并逻辑移除;释放由 `netdev_release()` 完成 |
| `__LINK_STATE_XOFF` | **不存在**;队列级 `__QUEUE_STATE_DRV_XOFF/STACK_XOFF/FROZEN` 取代 | `include/linux/netdevice.h:654` |

## 2. 关键数据结构

### 2.1 `struct net_device`:核心字段

`include/linux/netdevice.h:2163(struct net_device)` 是一个按缓存行分组(`__cacheline_group_begin(net_device_read_tx)` 等)组织的大结构。下面只挑与对象模型相关的字段,按主题分组;字段保护规则见 `:2594` 起的 `@lock` 注释。

| 主题 | 字段 | 含义与保护 |
| ---- | ---- | ---------- |
| **标识** | `name[IFNAMSIZ]`、`name_node`、`ifindex`、`dev_list`、`index_hlist`、`nd_net`(`dev_net()`/`dev_net_set()`) | `name` 用 `netdev_rename_lock` seqlock 保护读写;`name_node` 是名字哈希节点(`net/core/dev.h:121`),altname 挂在它的 `list` 上;`ifindex` 在每个 netns 内唯一,由 `net->dev_by_index` xarray 保留;`nd_net` "double protected"(rtnl + 实例锁) |
| **状态位图** | `state` | `__LINK_STATE_START`(管理 up)、`PRESENT`(设备存在)、`NOCARRIER`(无载波)、`LINKWATCH_PENDING`(已入 linkwatch 队列)、`DORMANT`、`TESTING`;见 `include/linux/netdevice.h:332(enum netdev_state_t)` |
| **flags** | `flags`(`IFF_*`)、`gflags` | `IFF_UP` 由核心按用户意图维护;`IFF_PROMISC/ALLMULTI` 是**计数驱动**的;`IFF_RUNNING/LOWER_UP/DORMANT` 不存于 `dev->flags`,而是 `netif_get_flags()` 由 `state` 推导(§3.4)。`gflags` 记录用户对 PROMISC/ALLMULTI 的"意愿" |
| **私有 flags** | `priv_flags`(`struct_group(priv_flags_fast, …)`,32 位) | `enum netdev_priv_flags`(`:1770`):`IFF_NO_QUEUE`、`IFF_UNICAST_FLT`、`IFF_L3MDEV_MASTER`、`IFF_XMIT_DST_RELEASE` 等;热路径可读 |
| **运行状态** | `operstate`(`IF_OPER_*`)、`link_mode` | RFC 2863 状态,由 `rfc2863_policy()` 根据 carrier/dormant 推导 |
| **MTU/类型** | `mtu`、`min_mtu`、`max_mtu`、`type`(`ARPHRD_*`)、`hard_header_len`、`min_header_len`、`needed_headroom`、`needed_tailroom` | `mtu` 常无锁读,写者持 RTNL 并用 `WRITE_ONCE` |
| **特性** | `features`、`hw_features`、`wanted_features`、`vlan_features`、`hw_enc_features`、`mpls_features`、`mangleid_features`、`gso_partial_features` | §3.7 |
| **回调表** | `netdev_ops`、`ethtool_ops`、`header_ops`、`rtnl_link_ops`、`stat_ops`、`queue_mgmt_ops`、`ethtool`(ethtool 核心状态) | §2.2–2.3;`rtnl_link_ops` 由 rtnetlink 创建的设备才有 |
| **发送队列** | `qdisc`、`tx_queue_len`、`num_tx_queues`、`real_num_tx_queues`、`_tx[]`、`ingress_queue`、`qdisc_hash`、`tx_global_lock`、`xps_maps[]` | `num_*` 是分配数(不可变),`real_num_*` 是当前启用数(可变,sysfs 随之增删);`qdisc` 是 root qdisc(默认 `noop_qdisc`) |
| **接收队列** | `num_rx_queues`、`real_num_rx_queues`、`_rx[]` | `_rx` 指向 `struct netdev_rx_queue` 数组 |
| **NAPI** | `napi_list`、`threaded`、`napi_config[]`、`num_napi_configs`、`gro_flush_timeout`、`napi_defer_hard_irqs` | §2.4、§3.8;`napi_list` 由实例锁保护 |
| **地址** | `dev_addr`(指针)、`dev_addr_shadow`、`dev_addrs`、`perm_addr`、`broadcast`、`addr_len`、`addr_assign_type`、`uc`、`mc`、`promiscuity`、`allmulti`、`uc_promisc`、`addr_list_lock`、`rx_mode_addr_cache`、`rx_mode_retry_timer` | §2.6、§3.5 |
| **统计** | `stats`(`net_device_stats`)、`pcpu_stat_type` + 联合体 `lstats/tstats/dstats`、`core_stats`、`carrier_up_count`、`carrier_down_count` | §3.11 |
| **引用计数** | `pcpu_refcnt`(`CONFIG_PCPU_DEV_REFCNT`)或 `dev_refcnt`、`refcnt_tracker`、`dev_registered_tracker`、`linkwatch_dev_tracker`、`watchdog_dev_tracker`、`work_tracker` | §3.9 |
| **注册状态** | `reg_state`、`dismantle`、`moving_ns`、`rtnl_link_initializing`、`needs_free_netdev`、`priv_destructor`、`todo_list`、`unreg_list`、`close_list` | §3.2–3.3 |
| **关系** | `adj_list.upper/lower`、`upper_level`、`lower_level`、`iflink`(`ndo_get_iflink`) | §3.10 |
| **链路/看门狗** | `link_watch_list`、`watchdog_timer`、`watchdog_timeo`、`watchdog_lock`、`watchdog_ref_held`、`proto_down`、`proto_down_reason` | §3.6 |
| **延迟工作** | `work_node`、`work_pending`(驱动事件)、`work_core_pending`(`NETDEV_WORK_RX_MODE` 等) | `net/core/netdev_work.c`,§3.5 |
| **设备模型** | `dev`(`struct device`)、`sysfs_groups[]`、`sysfs_rx_queue_group`、`queues_kset`、`fwnode`/`devres`/`parent` 都在 `dev` 内 | `SET_NETDEV_DEV()` 设 parent,`SET_NETDEV_DEVTYPE()` 设 type |
| **XDP** | `xdp_state[__MAX_XDP_MODE]`、`xdp_features`、`xdp_metadata_ops` | 见 [14-net-xdp.md](./14-net-xdp.md) |
| **锁** | `lock`(实例锁 mutex)、`up`、`request_ops_lock` | `netdev_lock()`/`netdev_unlock()`;"ops protected" 字段由 `netdev_lock_ops()` 保护 —— 对 `netdev_need_ops_lock()` 为真的设备取实例锁,否则依赖调用者已持 RTNL(`include/net/netdev_lock.h:28(netdev_need_ops_lock)`) |
| **私有数据** | `priv[]`、`priv_len` | `netdev_priv(dev)` 直接返回 `dev->priv`(`include/linux/netdevice.h:2838(netdev_priv)`),不再有旧的 `NETDEV_ALIGN` 填充算法 |

几个容易混淆的点:

- **`IFF_UP` vs `IFF_RUNNING` vs `__LINK_STATE_START`**:用户态看到的 `IFF_UP` 是管理状态,由 `netif_set_up()`(`net/core/dev.h:192`)同时写 `dev->flags` 和 `dev->up`;`netif_running()` 测的是 `__LINK_STATE_START`,它在 `ndo_open()` 之前就置位、在 `ndo_stop()` 之前就清除,所以 `IFF_UP` 与 `netif_running()` 在 open/close 过程中有短暂不一致。`IFF_RUNNING` 由 `operstate` 推导,表示"可以转发"。
- **`num_*_queues` vs `real_num_*_queues`**:驱动可以分配 64 个队列但只用 8 个;核心只在 `real_num` 范围内选择队列、创建 sysfs 节点。`netif_set_real_num_tx_queues()`(`net/core/dev.c:3248`)在注册后调用时会同步增删 `/sys/class/net/<dev>/queues/tx-N/`。
- **`dev->dev` 嵌入的 `struct device`**:`net_class.dev_release = netdev_release`,设备引用计数归零时才真正 `kvfree(dev)`;`netdev_refcnt` 与 `kobject` 引用是两套计数(§3.9)。

### 2.2 `struct net_device_ops`:驱动的回调表

`include/linux/netdevice.h:1460(struct net_device_ops)`。除非特别说明,调用者已持 RTNL;对 `netdev_need_ops_lock()` 为真的设备还持实例锁(`netdev_lock_ops()`)。

| 回调 | 调用者 / 上下文 | 说明 |
| ---- | --------------- | ---- |
| `ndo_init` / `ndo_uninit` | `register_netdevice()` / 注销与失败回滚 | 一次性资源初始化,不依赖设备 up |
| `ndo_open` / `ndo_stop` | `__dev_open()` / `__dev_close_many()` | 进程上下文(可睡眠);`ndo_stop` 不可失败 |
| `ndo_start_xmit` | `dev_hard_start_xmit()`(03) | 持 `txq->_xmit_lock`,软中断/进程上下文 |
| `ndo_change_mtu` | `__netif_set_mtu()` | 未实现则核心直接 `WRITE_ONCE(dev->mtu)` |
| `ndo_set_rx_mode` / `ndo_set_rx_mode_async` | `__dev_set_rx_mode()` / `netif_rx_mode_run()` | 把 `uc`/`mc`/promisc 下推到硬件过滤表;`_async` 版本拿快照、可在进程上下文睡眠(§3.5) |
| `ndo_change_rx_flags` | `__dev_set_promiscuity()`、`netif_set_allmulti()`、`__dev_change_flags()` | 只告知 flag 差异,老驱动用 |
| `ndo_set_mac_address` | `netif_set_mac_address()` | |
| `ndo_validate_addr` | `__dev_open()` | 返回非 0 则 open 失败 |
| `ndo_do_ioctl` / `ndo_eth_ioctl` / `ndo_siocbond` / `ndo_siocwandev` / `ndo_siocdevprivate` | `dev_ifsioc()`、`dev_eth_ioctl()` | MII 寄存器、bonding、WAN、私有命令 |
| `ndo_get_stats64` / `ndo_get_stats` / `ndo_get_offload_stats` | `dev_get_stats()` | 优先级见 §3.11 |
| `ndo_select_queue` | `netdev_pick_tx()`(03) | 选择发送队列,返回队列索引 |
| `ndo_tx_timeout` | `dev_watchdog()`(§3.6) | 队列停滞后重置硬件 |
| `ndo_fix_features` / `ndo_set_features` / `ndo_features_check` | `__netdev_update_features()` / `netif_skb_features()`(03) | §3.7 |
| `ndo_bpf` / `ndo_xdp_xmit` | `dev_xdp_install()` | XDP 安装与发送,[14-net-xdp.md](./14-net-xdp.md) |
| `ndo_setup_tc` | tc(qdisc clsact) | HW offload,[12-net-sched.md](./12-net-sched.md) |
| `ndo_get_phys_port_name` / `ndo_get_phys_port_id` / `ndo_get_port_parent_id` | `dev_get_phys_port_name()` | sysfs `phys_port_name` 等 |
| `ndo_get_iflink` / `ndo_change_carrier` / `ndo_work` | `dev_get_iflink()` / `netif_change_carrier()` / `netdev_work_proc()` | `iflink` 属性;用户态写 `carrier`;驱动自定义延迟工作(`netdev_work_sched()`) |

### 2.3 `struct header_ops`:链路层头操作

`include/linux/netdevice.h:312(struct header_ops)`:

| 成员 | 作用 | 以太网实现 `eth_header_ops`(`net/ethernet/eth.c:328`) |
| ---- | ---- | -------------------------------------------------- |
| `create(skb, dev, type, daddr, saddr, len)` | 为 skb 构造链路层头 | `eth_header` |
| `parse(skb, dev, haddr)` | 从 skb 中提取源硬件地址 | `eth_header_parse` |
| `cache(neigh, hh, type)` | 为邻居生成缓存的头(`hh_cache`) | `eth_header_cache` |
| `cache_update(hh, dev, haddr)` | 邻居地址变化时更新缓存 | `eth_header_cache_update` |
| `validate(ll_header, len)` | 校验头长度 | 以太网未设置 |
| `parse_protocol(skb)` | 返回以太网类型字段 | `eth_header_parse_protocol` |

`header_ops` 在设备模型中的角色:它由 `ether_setup()`(`net/ethernet/eth.c:342(ether_setup)`)赋值,是 `hard_header_len`/`needed_headroom` 之外对"链路层长什么样"的抽象;`dev_hard_header()`(见 [03-net-tx-rx.md](./03-net-tx-rx.md))在发送路径上调用 `create`/`cache`,`eth_type_trans()` 在接收路径上直接按以太网解析。没有 `header_ops` 的设备(如 `ARPHRD_NONE` 的 tunnel)`hard_header_len` 为 0,协议层不构造链路层头,直接把包交给 `dev_queue_xmit()`。

### 2.4 `struct napi_struct`:NAPI 实例

`include/linux/netdevice.h:383(struct napi_struct)`。注释要求 `state` 必须是第一个成员,因为 `softnet_data.backlog` 把它当作 `napi_struct` 的开头使用。

| 字段 | 含义 |
| ---- | ---- |
| `state` | 位图,`NAPI_STATE_SCHED`(已调度/poll 中)、`NAPI_STATE_MISSED`(poll 期间又被调度)、`NAPI_STATE_DISABLE`(`napi_disable` 进行中)、`NAPI_STATE_NPSVC`(netpoll 服务中或尚未 enable)、`NAPI_STATE_LISTED`(已挂到 `dev->napi_list`)、`NAPI_STATE_NO_BUSY_POLL`(TX-only NAPI 不进 `napi_hash`)、`NAPI_STATE_IN_BUSY_POLL`/`PREFER_BUSY_POLL`、`NAPI_STATE_THREADED`/`SCHED_THREADED`/`THREADED_BUSY_POLL`、`NAPI_STATE_HAS_NOTIFIER`、`NAPI_STATE_DISABLED`(尚未 enable)。位定义见 `:424` 起 |
| `poll_list` | 挂到 `softnet_data.poll_list` 的节点;**只由改变 `SCHED` 位的实体操作** |
| `weight` | 每次 poll 的预算,默认 `NAPI_POLL_WEIGHT`(64) |
| `poll` | 驱动的轮询函数 |
| `dev` / `list_owner` | 所属设备;`list_owner` 记录被挂到哪个 CPU 的 poll_list |
| `skb` | `napi_get_frags()` 使用的碎片缓存 skb |
| `gro` | 内嵌的 `struct gro_node`:8 个哈希桶的 GRO 聚合表、`rx_list`/`rx_count`(旧版本的 `gro_list`/`gro_hash` 已合并到这里) |
| `timer` | hrtimer,用于 `gro_flush_timeout` 到期后重新调度(`napi_watchdog`) |
| `thread` | 线程化 NAPI 的 kthread;`threaded`、`gro_flush_timeout`、`irq_suspend_timeout`、`defer_hard_irqs` 由 `netdev_lock` 保护 |
| `napi_id`、`napi_hash_node`、`dev_list`、`irq`、`notify`、`index`、`config` | 控制面:`napi_hash` 全局哈希(busy-poll 用 `napi_id` 查找)、挂到 `dev->napi_list` 的节点、IRQ 亲和性通知、以及 `dev->napi_config[index]` 持久配置 |

`struct napi_config`(`include/linux/netdevice.h:362` 附近)保存 `gro_flush_timeout`、`irq_suspend_timeout`、`defer_hard_irqs`、`affinity_mask`、`threaded`、`napi_id`,让 NAPI 在 `napi_disable()`/`napi_enable()`(例如 ethtool `-L` 改队列数时驱动重建 NAPI)之间保留用户配置。

### 2.5 队列对象

**发送队列 `struct netdev_queue`**(`include/linux/netdevice.h:680(struct netdev_queue)`),整个结构 `____cacheline_aligned_in_smp`:

| 分区 | 字段 | 说明 |
| ---- | ---- | ---- |
| read-mostly | `dev`、`qdisc`、`qdisc_sleeping`、`kobj`、`groups`、`tx_maxrate`、`trans_timeout`(超时次数,sysfs `tx_timeout`)、`sb_dev`(队列借给哪个 sub-device)、`pool`(XDP_SOCKETS) | `qdisc` 是当前运行的 qdisc,`qdisc_sleeping` 是 attached 的那个,active 时相同 |
| write-mostly | `dql`(`CONFIG_BQL`,字节队列限制)、`_xmit_lock`、`xmit_lock_owner`(-1 表示未锁)、`trans_start`(最后一次发送时刻)、`state` | `state` 位:`__QUEUE_STATE_DRV_XOFF`(驱动 `netif_tx_stop_queue` 停队)、`__QUEUE_STATE_STACK_XOFF`(BQL 停队)、`__QUEUE_STATE_FROZEN`(watchdog 冻结),定义见 `include/linux/netdevice.h:654(enum netdev_queue_state_t)` |
| 控制面 | `napi`(`netif_queue_set_napi()` 关联,`net/core/dev.c:7467(netif_queue_set_napi)`)、`numa_node`(`CONFIG_XPS && CONFIG_NUMA`) | |

**接收队列 `struct netdev_rx_queue`**(`include/net/netdev_rx_queue.h:13(struct netdev_rx_queue)`):`xdp_rxq`、`rps_map`/`rps_flow_table`(`CONFIG_RPS`,对应 sysfs `rps_cpus`/`rps_flow_cnt`)、`kobj`、`groups`、`dev`、`pool`(AF_XDP)、`napi`、`qcfg`/`mp_params`(队列 API / memory provider)、`lease`(队列租借给虚拟设备)。

**归属澄清**:RPS 相关字段在 rx queue;**XPS 映射不在 tx queue 上**,而在 `dev->xps_maps[XPS_CPUS|XPS_RXQS]`,sysfs 的 `queues/tx-N/xps_cpus` 只是按队列过滤展示;`dql` 只在 tx queue。两个队列结构的 `kobj` 都挂在 `dev->queues_kset` 下,名字为 `tx-%u`/`rx-%u`;`kobj` 释放时 `netdev_queue_release()`/`rx_queue_release()` 会 `netdev_put()` 创建时拿的引用。

分配:`netif_alloc_netdev_queues()`(`net/core/dev.c:11418(netif_alloc_netdev_queues)`)用 `kvzalloc` 一次性分配 `num_tx_queues` 个并逐个 `netdev_init_one_queue()`(`:11399`,初始化 `_xmit_lock`、`xmit_lock_owner = -1`、`dql_init`);`netif_alloc_rx_queues()`(`:11351`)同时注册 `xdp_rxq_info`。`net/core/netdev_queues.c` 提供的是队列 API(`netdev_queue_mgmt_ops`)与队列租借的辅助函数,不负责分配。

### 2.6 地址列表与名字节点

`net/core/dev_addr_lists.c` 维护三张表:`dev->dev_addrs`(设备自身的硬件地址,第一个就是 `dev->dev_addr`)、`dev->uc`(辅助单播)、`dev->mc`(多播)。

```c
/* include/linux/netdevice.h:237(struct netdev_hw_addr)、:253(struct netdev_hw_addr_list),节选 */
struct netdev_hw_addr {
	struct list_head	list;		/* 挂到 netdev_hw_addr_list.list,RCU 遍历 */
	struct rb_node		node;		/* 同时挂到 list->tree,加速查找 */
	unsigned char		addr[MAX_ADDR_LEN];
	unsigned char		type;		/* NETDEV_HW_ADDR_T_LAN/SAN/UNICAST/MULTICAST */
	bool			global_use;	/* 全局地址(dev_mc_add_global) */
	int			sync_cnt;	/* 已同步到多少个 lower 设备 */
	int			refcount;	/* 用户数 */
	int			synced;		/* 本条目是同步而来的次数 */
	struct rcu_head		rcu_head;
};

struct netdev_hw_addr_list {
	struct list_head	list;		/* 链表 + rb_root tree(v7.x 新增,按 addr 排序)*/
	int			count;
	struct rb_root		tree;
};
```

为什么同时要链表和红黑树:协议层(`dev_for_each_mc_addr`、驱动 `ndo_set_rx_mode`)需要稳定的遍历顺序和 RCU 读;而 `__hw_addr_add_ex()`(`net/core/dev_addr_lists.c:74(__hw_addr_add_ex)`)在添加时要判断"地址是否已存在",在拥有上万条多播地址(例如 IGMP snooping 场景)时 O(n) 的 `memcmp` 会成为瓶颈,红黑树把查找降到 O(log n)。删除用 `list_del_rcu` + `kfree_rcu`,读者只需 `rcu_read_lock()`。

`dev->dev_addr` 指向 `dev_addrs` 第一个条目的 `addr[]`,**不是**指向 `dev_addr_shadow`。`dev_addr_shadow` 是一份副本,`dev_addr_check()`(`:641(dev_addr_check)`)在 `__dev_open()`、`dev_addr_mod()` 等处比对两者,若驱动绕过 `dev_addr_set()` 直接 `memcpy(dev->dev_addr, …)`,内核会 `WARN` —— 因为直接写会破坏红黑树的排序(见 `:638` 的注释)。

名字节点 `struct netdev_name_node`(`net/core/dev.h:121`):`dev->name_node` 的 `name` 直接指向 `dev->name` 缓冲区,altname(`netdev_name_node_alt_create()`,`net/core/dev.c:346`)各自 `strdup` 并挂在 `dev->name_node->list` 上。名字哈希 `net->dev_name_head` 以 `full_name_hash(net, name)` 为键,所以**同一 netns 内主名与所有 altname 共用一个命名空间**;`__dev_alloc_name()` 用 `sscanf` 扫描所有设备的主名与 altname 来找 `%d` 空位。

### 2.7 注册状态与锁

`include/linux/netdevice.h:1823(enum netdev_reg_state)`:

| 状态 | 含义 | 设置位置 |
| ---- | ---- | -------- |
| `NETREG_UNINITIALIZED` | 已分配、未注册(`kvzalloc` 清零即为 0) | `alloc_netdev_mqs()` |
| `NETREG_REGISTERED` | 注册完成,可被查到 | `register_netdevice()` |
| `NETREG_UNREGISTERING` | 已调用注销,`unlist_netdevice()` 之后 | `unregister_netdevice_many_notify()` |
| `NETREG_UNREGISTERED` | todo 阶段完成,等待引用归零 | `netdev_run_todo()` |
| `NETREG_RELEASED` | `free_netdev()` 已调用,等待 kobject 释放 | `free_netdev()` |
| `NETREG_DUMMY` | `alloc_netdev_dummy()` 创建的伪设备(backlog、netpoll) | `init_dummy_netdev()`(`net/core/dev.c:11718(init_dummy_netdev)`) |

`dev_isalive()`(`net/core/dev.h:415`)定义为 `reg_state <= NETREG_REGISTERED`,是 sysfs 读、`netdev_work_enqueue` 等判断"设备是否还能用"的依据。

涉及的锁:

| 锁 | 保护对象 |
| -- | -------- |
| `rtnl_mutex`(全局) | 注册/注销、改名、flags、地址列表的修改、`net_todo_list`、所有 `netdev_ops` 调用(非 ops-locked 设备) |
| `dev->lock`(实例锁,mutex) | `reg_state`、`threaded`、`napi_list`、`up`、`moving_ns`、`nd_net`、`xdp_features`;对 ops-locked 设备扩展到几乎所有 ndo |
| `dev->addr_list_lock`(`netif_addr_lock_bh()`) | `uc`/`mc`/`dev_addrs` 的修改与 `ndo_set_rx_mode` 调用 |
| `txq->_xmit_lock` | 串行化同一发送队列的 `ndo_start_xmit` |
| `netdev_rename_lock`(seqlock) | 改名时 `dev->name` 与 `dev_get_by_name` 的一致性 |
| `napi_hash_lock`、`lweventlist_lock`、`netdev_work_lock` | 各自的全局链表 |

## 3. 核心流程

### 3.1 分配:`alloc_netdev_mqs()`

```text
alloc_etherdev(sizeof_priv)                 → alloc_etherdev_mqs(priv, 1, 1)
alloc_etherdev_mq(sizeof_priv, n)           → alloc_etherdev_mqs(priv, n, n)
alloc_etherdev_mqs(priv, txqs, rxqs)        → alloc_netdev_mqs(priv, "eth%d", NET_NAME_ENUM, ether_setup, txqs, rxqs)
alloc_netdev(priv, name, type, setup)       → alloc_netdev_mqs(..., 1, 1)
alloc_netdev_mq(priv, name, type, setup, n) → alloc_netdev_mqs(..., n, n)
alloc_netdev_dummy(priv)                    → alloc_netdev(priv, "dummy#", NET_NAME_UNKNOWN, init_dummy_netdev)
```

`net/core/dev.c:12241(alloc_netdev_mqs)` 的步骤:

1. `kvzalloc_flex(*dev, priv, sizeof_priv, …)`:一次性分配 `struct net_device` + 末尾柔性数组 `priv[]`;`netdev_priv()` 就是返回 `dev->priv`。`NETDEV_ALIGN`(32,`include/linux/netdevice.h:2680`)现在只用于保证 `struct net_device` 自身的缓存行对齐以及 mac80211/cfg80211 等子系统自己嵌入时的对齐,与私有区偏移无关。
2. 引用计数初始化:`CONFIG_PCPU_DEV_REFCNT` 下 `alloc_percpu(int)` 并 `__dev_hold(dev)`(当前 CPU 计数 1,总数 1),否则 `refcount_set(&dev->dev_refcnt, 1)`;`ref_tracker_dir_init()`。
3. `dev_addr_init()` 建立 `dev_addrs` 并让 `dev->dev_addr` 指向第一个(全零)条目;`dev_mc_init()`/`dev_uc_init()`。
4. `dev_net_set(dev, &init_net)`;GSO/GRO/TSO 上限(`gso_max_size`、`gro_max_size` 等)设为 legacy 默认值。
5. 初始化链表头(`napi_list`、`unreg_list`、`close_list`、`link_watch_list`、`adj_list`、`ptype_all`…)、`mutex_init(&dev->lock)`、`netif_rx_mode_init()`。
6. `dev->priv_flags = IFF_XMIT_DST_RELEASE | IFF_XMIT_DST_RELEASE_PERM`;调用驱动的 `setup(dev)`(如 `ether_setup()`)填默认值。
7. `IFF_NO_QUEUE` 判定:`setup` 后若 `tx_queue_len == 0`,则设 `IFF_NO_QUEUE` 并把 `tx_queue_len` 设为 `DEFAULT_TX_QUEUE_LEN` —— 虚拟设备默认不排队。
8. 分配队列:`netif_alloc_netdev_queues()`、`netif_alloc_rx_queues()`;分配 `dev->ethtool`、`dev->cfg`(`cfg_pending = cfg`)、`dev->napi_config[max(txqs, rxqs)]`。
9. 复制名字与 `name_assign_type`、`group = INIT_NETDEV_GROUP`、默认 `default_ethtool_ops`。

注意 `alloc_netdev_mqs()` **不**初始化 `dev->dev`(`struct device`),也不设 `reg_state`(为 0 即 `NETREG_UNINITIALIZED`);`dev->dev` 的 `device_initialize()`/class/groups 全部在 `netdev_register_kobject()` 中完成(§3.2)。

### 3.2 注册状态机

```mermaid
stateDiagram-v2
    [*] --> UNINITIALIZED: alloc_netdev_mqs()
    UNINITIALIZED --> REGISTERED: register_netdevice() 成功
    UNINITIALIZED --> UNREGISTERED: register_netdevice() 在 sysfs 之后失败
    REGISTERED --> UNREGISTERING: unregister_netdevice_many_notify() 在 unlist_netdevice() 之后
    UNREGISTERING --> UNREGISTERED: netdev_run_todo()
    UNREGISTERED --> RELEASED: free_netdev()
    RELEASED --> [*]: kobject_put() → netdev_release() → kvfree()
    [*] --> DUMMY: alloc_netdev_dummy()
    DUMMY --> [*]: kvfree(dev)
```

#### 3.2.1 `register_netdevice()`(持 RTNL)

`net/core/dev.c:11520(register_netdevice)`。入口 `BUG_ON(dev->reg_state != NETREG_UNINITIALIZED)`、`ASSERT_RTNL()`。顺序如下:

1. `ethtool_check_ops()`;初始化 `dev->ethtool->rss_ctx`、`addr_list_lock`;`dev_get_valid_name()`(`:1477`):若 `dev->name` 含 `%d` 则 `__dev_alloc_name()`(`:1382(__dev_alloc_name)`)扫描位图找空位,否则检查重名;`netdev_name_node_head_alloc()` 分配 `dev->name_node`(指向 `dev->name`)。
2. `dev->netdev_ops->ndo_init(dev)`。
3. 一致性检查:声明了 `NETIF_F_HW_VLAN_CTAG_FILTER` 却没有 `ndo_vlan_rx_add_vid/kill_vid` → `-EINVAL`;ops-locked 驱动若只有同步 `ndo_set_rx_mode` 则 `netdev_WARN`。
4. `netdev_do_alloc_pcpu_stats()`(`:11452`)按 `dev->pcpu_stat_type` 分配 `lstats/tstats/dstats`;`dev_index_reserve(net, dev->ifindex)`(`:10988(dev_index_reserve)`):`ifindex == 0` 时 `xa_alloc_cyclic(&net->dev_by_index, …, &net->ifindex)`,否则按驱动指定的值 `xa_insert`。
5. 特性初始化:`hw_features |= NETIF_F_SOFT_FEATURES | NETIF_F_SOFT_FEATURES_OFF`,`features |= NETIF_F_SOFT_FEATURES`(GSO/GRO 软件回退默认可用),`wanted_features = features & hw_features`,再补齐 `TSO_MANGLEID`、`HIGHDMA`、`SG` 等可继承位(§3.7);`call_netdevice_notifiers(NETDEV_POST_INIT, dev)` —— 可否决。
6. `netdev_register_kobject(dev)`(`net/core/net-sysfs.c:2319(netdev_register_kobject)`):`device_initialize()`、`dev->class = &net_class`、`platform_data = ndev`、追加 `netstat_group`/`netdev_phys_group`、`dev_set_name()`、`device_add()`,然后 `register_queue_kobjects()` 创建 `queues/` kset 与 `tx-N`/`rx-N`。此时 `KOBJ_ADD` uevent 被 `dev_set_uevent_suppress()` 压住。
7. **置状态**:`reg_state = ret ? NETREG_UNREGISTERED : NETREG_REGISTERED`(实例锁下 `WRITE_ONCE`);`__netdev_update_features()`(ops 锁下)。
8. `set_bit(__LINK_STATE_PRESENT)`、`linkwatch_init_dev()`(处理注册前驱动已调用 `netif_carrier_off()` 的情况)、`dev_init_scheduler()`(`net/sched/sch_generic.c:1543(dev_init_scheduler)`:所有队列挂 `noop_qdisc`,`timer_setup(&dev->watchdog_timer, dev_watchdog, 0)`)。
9. `netdev_hold(dev, &dev->dev_registered_tracker)` + `list_netdevice(dev)`(`net/core/dev.c:409(list_netdevice)`):加入 `net->dev_base_head`、名字哈希(含 altname)、`index_hlist`、`xa_store(&net->dev_by_index)`,`dev_base_seq_inc()`。**从这一刻起设备可被 `dev_get_by_*` 查到**;若 `addr_assign_type == NET_ADDR_PERM`,`memcpy(perm_addr, dev_addr)`。
10. `call_netdevice_notifiers(NETDEV_REGISTER, dev)`;失败则 `unregister_netdevice_queue(dev, NULL)` 走注销流程(驱动需自己 `free_netdev`)。
11. `netdev_uevent_add()` 放行 uevent;`rtmsg_ifinfo(RTM_NEWLINK)`(rtnetlink 创建流程中 `rtnl_link_initializing` 为真时省略,见 [05-net-netlink.md](./05-net-netlink.md))。

`register_netdev()`(`:11748(register_netdev)`)只是 `rtnl_net_lock_killable(net)` + `register_netdevice()` + `rtnl_net_unlock(net)`。

#### 3.2.2 `netdev_run_todo()`:RTNL 释放后的第二阶段

`net/core/rtnetlink.c:154(rtnl_unlock)` 的实现是直接调用 `netdev_run_todo()`(`net/core/dev.c:11891(netdev_run_todo)`),因为注销的第二阶段**不能持 RTNL**:要等待引用计数归零(可睡眠)、要删除 sysfs 对象(会触发 uevent,可能与 keventd 死锁)。

```text
rtnl_unlock()
  └─ netdev_run_todo()
       ├─ list_replace_init(&net_todo_list, &list);  __rtnl_unlock();   ← 先放锁
       ├─ rcu_barrier()                                              ← 等待 unlist 的 RCU 读者退出
       ├─ 对每个 dev: reg_state = NETREG_UNREGISTERED; linkwatch_sync_dev(dev)
       ├─ rt_flush_dev(NULL); rt6_uncached_list_flush_dev(NULL)
       └─ while (!list_empty(&list))
            ├─ netdev_wait_allrefs_any(&list)        ← 阻塞,直到 netdev_refcnt_read(dev) == 1
            ├─ netdev_name_node_alt_flush(); netdev_name_node_free()
            ├─ netdev_do_free_pcpu_stats(); priv_destructor(); needs_free_netdev → free_netdev()
            └─ kobject_put(&dev->dev.kobj)            ← 最后一个 kobject 引用 → netdev_release() → kvfree(dev)
```

`netdev_wait_allrefs_any()`(`:11794(netdev_wait_allrefs_any)`)的等待逻辑:每秒重播一次 `NETDEV_UNREGISTER`(持 RTNL)并 `rcu_barrier()`,顺手清掉可能残留的 linkwatch 事件;睡眠时间从 1 ms 起指数退避到 250 ms(`WAIT_REFS_MIN_MSECS`/`WAIT_REFS_MAX_MSECS`);超过 `netdev_unregister_timeout_secs`(sysctl,默认 10 s)仍不为 1 则 `pr_emerg("unregister_netdevice: waiting for %s to become free. Usage count = %d")` 并打印 refcount tracker。等待的"1"是 `alloc_netdev_mqs()` 留下的、属于分配者的那一份引用,它没有对应的 `dev_put()`,而是随 `free_netdev()` → `put_device()` → `netdev_release()` 释放整个对象而消失;其他所有引用(通知链持有者、socket、路由缓存、`dev_get_by_*` 的调用者)必须已经 `dev_put()`。

#### 3.2.3 设备改名与 netns 迁移

- `netif_change_name()`(`net/core/dev.c:1486(netif_change_name)`):`dev_get_valid_name()` → `device_rename()` → `netdev_adjacent_rename_links()` → **`netdev_name_node_del()` → `synchronize_net()` → `netdev_name_node_add()`**(因为哈希键是名字字符串本身,改名必须重新插入)→ `NETDEV_CHANGENAME`(失败回滚到旧名)。
- `__dev_change_net_namespace()`(`:12849(__dev_change_net_namespace)`)是"迷你版注销 + 注册":`netif_close()`、`unlist_netdevice()`、`dev->moving_ns = true`、`synchronize_net()`、`dev_shutdown()`、`NETDEV_UNREGISTER`、`dev_uc_flush()/dev_mc_flush()`、`KOBJ_REMOVE` uevent、`dev_net_set(dev, net)`、换 `ifindex`、`device_rename()`、`list_netdevice()`、`NETDEV_REGISTER`。**`reg_state` 全程保持 `NETREG_REGISTERED`**,这样 8021q/macvlan 等上层能识别出"只是在搬家"而保留子设备。

### 3.3 注销

`unregister_netdev()`(`net/core/dev.c:12841`)取 `rtnl_net_dev_lock()` 后调用 `unregister_netdevice()`,后者经 `unregister_netdevice_queue(dev, NULL)` 进入批量接口 `unregister_netdevice_many_notify()`。

`unregister_netdevice_many_notify()`(`net/core/dev.c:12588(unregister_netdevice_many_notify)`)在 RTNL 下分三轮:

1. **校验与关闭**:跳过(并 `WARN_ON`)`NETREG_UNINITIALIZED` 的设备;`dev->dismantle = true`。对 `IFF_UP` 的设备:ops-locked 设备先取实例锁,再 `netif_close_many()`(发 `NETDEV_GOING_DOWN`、清 `__LINK_STATE_START`、`dev_deactivate_many()`、`ndo_stop()`、`NETDEV_DOWN`)。
2. **摘链**:对每个设备 `unlist_netdevice()`(从 `dev_base_head`、名字哈希、`index_hlist`、`dev_by_index` 移除),`reg_state = NETREG_UNREGISTERING`。此后 `flush_all_backlogs()` + `synchronize_net()` 保证 packet 处理路径不再引用它。
3. **拆除**:逐个执行 `dev_shutdown()`、`dev_tcx_uninstall()`、`dev_xdp_uninstall()`、`netdev_work_cancel_all()`、`NETDEV_UNREGISTER` 通知、`rtmsg_ifinfo(RTM_DELLINK)`、`dev_uc_flush()`/`dev_mc_flush()`、`NETDEV_PRE_UNINIT`、`ndo_uninit()`、`netdev_unregister_kobject()`(删 sysfs,但先 `kobject_get()` 多持一份引用,直到 `netdev_run_todo()` 末尾 `kobject_put`)、XPS 清理。再 `synchronize_net()`,然后 `netdev_put(dev, &dev->dev_registered_tracker)`、`net_set_todo(dev)` 挂到 `net_todo_list`。

真正等待与释放在 `rtnl_unlock()` 触发的 `netdev_run_todo()` 中完成(§3.2.2)。`free_netdev()`(`:12406(free_netdev)`)负责释放队列数组、`dev->cfg`/`ethtool`、地址表、残留 NAPI(`netdev_napi_exit()`)、percpu 统计;若 `reg_state` 是 `UNINITIALIZED`/`DUMMY` 直接 `kvfree`,否则 `BUG_ON(reg_state != NETREG_UNREGISTERED)`、置 `NETREG_RELEASED`、`put_device(&dev->dev)`。若在 `NETREG_UNREGISTERING` 阶段被调用,只置 `needs_free_netdev` 交给 `netdev_run_todo()` 处理。

### 3.4 打开/关闭与 flags 语义

`__dev_open()`(`net/core/dev.c:1691(__dev_open)`)的顺序:

1. `dev_addr_check()`;`netif_device_present()` 为假时先 `pm_runtime_resume(dev->dev.parent)` 再试。
2. `netpoll_poll_disable()`;`NETDEV_PRE_UP` 通知(**可否决**打开)。
3. `set_bit(__LINK_STATE_START)` —— 此后 `netif_running()` 为真。
4. `ndo_validate_addr()`、`ndo_open()`(失败则清 `START` 位返回)。
5. `netif_set_up(dev, true)`(置 `IFF_UP`、`dev->up`)、`dev_set_rx_mode()`、`dev_activate()`、`add_device_randomness()`。

`netif_open()`(`:1744(netif_open)`)在 `__dev_open()` 成功后发 `rtmsg_ifinfo(RTM_NEWLINK, IFF_UP | IFF_RUNNING)` 和 `NETDEV_UP`。`__dev_close_many()`(`:1762(__dev_close_many)`)则先对每个设备 `netpoll_poll_disable()`、`NETDEV_GOING_DOWN`、清 `__LINK_STATE_START`、`smp_mb__after_atomic()`;然后统一 `dev_deactivate_many(head, true)`(停 qdisc、等 `some_qdisc_is_busy()`);最后逐个 `ndo_stop()`、`netif_set_up(dev, false)`、`netpoll_poll_enable()`。`netif_close_many()`(`:1819(netif_close_many)`)负责发 `NETDEV_DOWN`。

`__dev_change_flags()`(`:9899(__dev_change_flags)`):只接受用户可写的位(`IFF_DEBUG|IFF_NOTRAILERS|IFF_NOARP|IFF_DYNAMIC|IFF_MULTICAST|IFF_PORTSEL|IFF_AUTOMEDIA`),`IFF_UP|IFF_VOLATILE|IFF_PROMISC|IFF_ALLMULTI` 保留内核当前值;`IFF_MULTICAST` 变化通知 `ndo_change_rx_flags`;`dev_set_rx_mode()`;`IFF_UP` 变化走 `__dev_open()`/`__dev_close()`(不发通知);PROMISC/ALLMULTI 通过 `dev->gflags` 翻转并调用 `__dev_set_promiscuity(…, notify=false)`/`netif_set_allmulti(…, notify=false)`。最后由 `netif_change_flags()` 调 `__dev_notify_flags()`(`:9965(__dev_notify_flags)`)统一发 `RTM_NEWLINK`、`NETDEV_UP/DOWN`、`NETDEV_CHANGE`(`flags_changed`)。注释里特别强调 PROMISC 必须在 ALLMULTI 之前处理,因为有些(有 bug 的)驱动在收到 ALLMULTI 请求时会自己顺手打开 PROMISC。

`netif_get_flags()`(`:9874(netif_get_flags)`)揭示了用户态 flags 的真实来源:它先把 `dev->flags` 中的 `IFF_PROMISC/ALLMULTI/RUNNING/LOWER_UP/DORMANT` 全部抹掉,再用 `gflags` 补回 PROMISC/ALLMULTI,最后在 `netif_running()` 为真时按 `netif_oper_up()`/`netif_carrier_ok()`/`netif_dormant()` 逐个置 `IFF_RUNNING`/`IFF_LOWER_UP`/`IFF_DORMANT`。

即:`IFF_PROMISC/ALLMULTI` 反映用户**意愿**(`gflags`),而不是计数;`IFF_RUNNING/LOWER_UP/DORMANT` 完全由 `state`/`operstate` 推导。这就是为什么 `ip link set dev eth0 up` 成功但网线没插时,`ip link` 显示 `UP` 却显示 `NO-CARRIER`。

### 3.5 地址与多播列表

| 操作 | 函数(`net/core/dev_addr_lists.c`) | 说明 |
| ---- | --------------------------------- | ---- |
| 初始化 | `dev_addr_init()`(`:678`) | 建立全零的 `dev_addrs[0]`,`dev->dev_addr` 指向它 |
| 设置 MAC | `dev_addr_set(dev, addr)` → `dev_addr_mod(dev, 0, addr, addr_len)`(`:702`) | 原地修改第一个条目并同步 `dev_addr_shadow`,重插红黑树;不分配新条目,所以 `dev->dev_addr` 指针稳定 |
| 增加/删除硬件地址 | `dev_addr_add()`/`dev_addr_del()`(`:728`/`:756`) | 发 `NETDEV_CHANGEADDR`;`dev_addr_del` 拒绝删除 `dev_addr` 指向的那个 |
| 辅助单播 | `dev_uc_add()`/`dev_uc_del()`/`dev_uc_add_excl()`(`:814`) | 持 `addr_list_lock`,成功后 `__dev_set_rx_mode()` |
| 多播 | `dev_mc_add()`/`dev_mc_add_global()`/`dev_mc_del()`/`dev_mc_del_global()`(`:991(__dev_mc_add)`) | `global` 地址用 `global_use` 标记,`ip maddr add` 的"permanent"地址 |
| 同步到另一设备 | `dev_uc_sync()`/`dev_mc_sync()`/`dev_mc_unsync()`/`_sync_multiple()`(`:1086(dev_mc_sync)`) | 用于 macvlan/vlan 等上层设备在 `ndo_set_rx_mode()` 中把地址推给 lower;靠 `sync_cnt`/`refcount` 判断何时真正删除;`dev_uc_flush()`/`dev_mc_flush()` 在注销时清空 |

地址变化的下游是 `__dev_set_rx_mode()`(`:1361(__dev_set_rx_mode)`):

1. 设备未 `IFF_UP` 或 `!netif_device_present()` → 直接返回。
2. 若驱动实现了 `ndo_set_rx_mode_async`、`ndo_change_rx_flags`,或设备是 ops-locked → `netif_rx_mode_queue(dev)`,即 `__netdev_work_core_sched(dev, NETDEV_WORK_RX_MODE)`,由 `netdev_work_proc()`(`net/core/netdev_work.c:130(netdev_work_proc)`)在 workqueue 中持 RTNL + ops 锁执行 `netif_rx_mode_run()`(`:1276`)。
3. 否则(传统硬件驱动,已持 RTNL):`netif_uc_promisc_update()` 判断是否需要因辅助单播而进入混杂(设备没有 `IFF_UNICAST_FLT` 且 `uc` 非空时 `uc_promisc = true` 并 `__dev_set_promiscuity(dev, +1)`),然后在 `netif_addr_lock_bh()` 下调用 `ndo_set_rx_mode(dev)`。

`netif_rx_mode_run()` 对 `_async` 驱动先对 `uc`/`mc` 做快照(`netif_addr_lists_snapshot`),调用 `ndo_set_rx_mode_async(dev, &uc_snap, &mc_snap)`,再用 `netif_addr_lists_reconcile()` 把期间的变化合并回去;驱动返回错误时 `netif_rx_mode_schedule_retry()` 以 1/2/4/8 秒退避重试(`rx_mode_retry_timer`),最多 4 次。用户态的同步语义由 `netif_rx_mode_sync()`(`:1407(netif_rx_mode_sync)`)保证:`dev_change_flags()`、`dev_set_promiscuity()`、`dev_set_allmulti()` 以及 ioctl 路径在返回前调用它,**抢回**尚未执行的 work 并内联执行,这样 syscall 返回时硬件过滤表已更新。

混杂与 allmulti 是计数器:`__dev_set_promiscuity()`(`net/core/dev.c:9771(__dev_set_promiscuity)`)在 `dev->promiscuity` 跨越 0 时翻转 `dev->flags` 的 `IFF_PROMISC`,记 audit 日志,调用 `ndo_change_rx_flags(dev, IFF_PROMISC)`;`netif_set_promiscuity()`(`:9819`)再 `dev_set_rx_mode()`。`netif_set_allmulti()`(`:9832(netif_set_allmulti)`)同理,并自己调用 `dev_set_rx_mode()`。

### 3.6 链路状态:carrier、linkwatch 与 watchdog

**carrier 不是直接状态,而是事件。** 驱动在 PHY 状态变化时调用 `netif_carrier_on()`/`netif_carrier_off()`(`net/sched/sch_generic.c:670(netif_carrier_on)`、`:690`):翻转 `__LINK_STATE_NOCARRIER`,递增 `carrier_up_count`/`carrier_down_count`,然后 `linkwatch_fire_event()`。真正的响应(qdisc 激活/停用、operstate 更新、通知)被推迟到 linkwatch 工作队列中在 RTNL 下完成,这样驱动中断上下文不需要拿锁。

```text
驱动 IRQ: netif_carrier_on/off(dev)
  └─ 翻转 __LINK_STATE_NOCARRIER;linkwatch_fire_event(dev)                 link_watch.c:319
       ├─ test_and_set_bit(__LINK_STATE_LINKWATCH_PENDING) 成功 → linkwatch_add_event(dev)
       │     挂到全局 lweventlist,netdev_hold(dev, &linkwatch_dev_tracker)
       └─ linkwatch_schedule_work(urgent)                                  link_watch.c:137
             urgent = 设备 running 且 (iflink 非自身 / LAG 端口或 master / carrier ok 且 qdisc 正在切换)
             非 urgent:queue_delayed_work(system_dfl_wq, &linkwatch_work, 到下一个 linkwatch_nextevent)
             urgent:  mod_delayed_work(..., 0)
workqueue: linkwatch_event() → rtnl_lock() → __linkwatch_run_queue(urgent_only)   link_watch.c:311
  └─ 每轮最多处理 100(urgent 200)个设备,非 urgent 事件每秒最多一轮
     └─ linkwatch_do_dev(dev)                                             link_watch.c:166
          ├─ clear_bit(__LINK_STATE_LINKWATCH_PENDING)
          ├─ rfc2863_policy(dev):由 carrier/dormant/testing/iflink 推导 operstate
          └─ 若 IFF_UP:netif_carrier_ok(dev) ? dev_activate(dev) : dev_deactivate(dev, true)
             netif_state_change(dev):NETDEV_CHANGE + RTM_NEWLINK
```

- **限速的理由**(源码注释):失控的驱动不能在 netlink socket 上制造消息风暴;但"up 事件且 qdisc 尚未激活"被视为 urgent,零延迟处理以缩短停机时间。
- `netif_dormant_on()/off()`(`include/linux/netdevice.h:4681(netif_dormant_on)`)同样只是置位 + `linkwatch_fire_event()`(`netif_device_attach/detach()` 操作的则是 `__LINK_STATE_PRESENT`,与 carrier 正交);`operstate` 由 `rfc2863_policy()`(`link_watch.c:78(rfc2863_policy)`)推导:`IF_OPER_DOWN`(无 carrier 且 iflink 指向自己)、`IF_OPER_LOWERLAYERDOWN`(对端也无 carrier)、`IF_OPER_DORMANT`、`IF_OPER_UP`,再按 `link_mode` 修正为 `IF_OPER_TESTING/DORMANT`。
- 注销路径 `netdev_run_todo()` 对每个设备调用 `linkwatch_sync_dev()`(`:291`),把残留事件就地处理掉;`netdev_wait_allrefs_any()` 重播通知时也会 `linkwatch_run_queue()` 防止事件悬挂。

**TX watchdog**(`net/sched/sch_generic.c:564(dev_watchdog)`):`dev_activate()` 在需要时 `netdev_watchdog_up()`(`:630`)启动 `dev->watchdog_timer`(默认 `watchdog_timeo = 5*HZ`,驱动可设)。定时器在 `tx_global_lock` 下扫描每个**被驱动停住**的队列(`netif_xmit_stopped`),若 `jiffies > txq->trans_start + watchdog_timeo` 则 `atomic_long_inc(&txq->trans_timeout)`、`netif_freeze_queues()`(置 `__QUEUE_STATE_FROZEN`)、调用 `ndo_tx_timeout(dev, i)`、`netif_unfreeze_queues()`,并按"最老的 trans_start + timeo"重新武装定时器。`trans_start` 在 `netif_tx_stop_queue()` 和 BQL 停队时写入,与 `dev_watchdog()` 中的 `smp_mb()` 配对。`dev_trans_start()`(`:497`)返回所有发送队列中最新的 `trans_start`。

### 3.7 特性协商

`netdev_features_t` 是 `u64`(`include/linux/netdev_features.h:12`),每个 `NETIF_F_*_BIT` 对应一位。三个层次:

| 字段 | 含义 |
| ---- | ---- |
| `hw_features` | 用户可通过 ethtool 切换的位;注册时核心加入 `NETIF_F_SOFT_FEATURES`(GSO/GRO)、`NETIF_F_SOFT_FEATURES_OFF`、`NETIF_F_NOCACHE_COPY`(非 loopback) |
| `wanted_features` | 用户**想要**的集合(`ethtool -K` 写入,只能落在 `hw_features` 内) |
| `features` | 协商后的**实际生效**集合;`netdev_get_wanted_features()`(`include/linux/netdevice.h:5484(netdev_get_wanted_features)`)= `(features & ~hw_features) | wanted_features`,即不可切换的位保持原样 |
| `vlan_features` / `hw_enc_features` / `mpls_features` / `gso_partial_features` / `mangleid_features` | VLAN 子设备、隧道封装、MPLS、部分 GSO、IP ID 改写场景下可继承的能力,由 `netdev_compute_master_upper_features()`(`net/core/dev.c:13157`)从所有 lower 设备聚合 |

`__netdev_update_features()`(`:11195(__netdev_update_features)`)的流水线:

```text
wanted = netdev_get_wanted_features(dev)
  → dev->netdev_ops->ndo_fix_features(dev, wanted)          驱动按硬件条件修正
  → netdev_fix_features(dev, features)                      net/core/dev.c:11096,修正非法依赖:
        HW_CSUM 与 IP_CSUM/IPV6_CSUM 混用 → 去掉后者;TSO 需 SG 与 CSUM;
        GSO 需 SG;GRO_HW 需 RXCSUM;LRO/GRO_HW 需无 RXFCS;TLS/USO 需 CSUM …
  → netdev_sync_upper_features():所有 upper 的 wanted 都不含 NETIF_F_UPPER_DISABLES(= LRO)时,lower 也去掉
  → 若 features != dev->features:ndo_set_features(dev, features)(失败返回 -1,不更新)
  → netdev_sync_lower_features():upper 关掉的 LRO 必须在所有 lower 上也关掉(递归 __netdev_update_features)
  → 同步 NETIF_F_RX_UDP_TUNNEL_PORT / HW_VLAN_*_FILTER 的协议层状态
  → dev->features = features;返回 1 表示有变化
```

`netdev_update_features()`(`:11298`)在有变化时调用 `netdev_features_change()`(`:1612(netdev_features_change)`)广播 `NETDEV_FEAT_CHANGE`;`netdev_change_features()`(`:11315`)无条件广播(用于 `vlan_features` 可能变化的场合)。`netdev_increment_features()`(`:13132(netdev_increment_features)`)是 upper 设备聚合 lower 能力的工具:`NETIF_F_ONE_FOR_ALL`(GSO 软件回退、SG、HIGHDMA…)任一 lower 支持即可,软件为其余兜底;`NETIF_F_ALL_FOR_ALL`(FSO、NOCACHE_COPY)必须全部支持;校验和位取并集,`HW_CSUM` 覆盖 `IP_CSUM/IPV6_CSUM`。它同时把各 lower 的 `hard_header_len`/`needed_headroom`/`needed_tailroom` 取最大值 —— 这就是 bridge/vlan 设备 headroom 自动变大的原因。

用户态接口:`ethtool -K` 走 `ETHTOOL_SFEATURES` ioctl(`net/ethtool/ioctl.c:124(ethtool_set_features)`)或 `ETHTOOL_MSG_FEATURES_SET` netlink(`net/ethtool/features.c`);两者都是 `dev->wanted_features = (wanted & valid & hw_features)` 后调用 `__netdev_update_features()`。ioctl 返回 `ETHTOOL_F_UNSUPPORTED`(请求了 `hw_features` 之外的位)和 `ETHTOOL_F_WISH`(想要的与最终生效的不同)。详见 [05-net-netlink.md](./05-net-netlink.md)。

### 3.8 NAPI 对象生命周期与调度 API

NAPI(New API,轮询式收包机制)实例由驱动在自己的私有结构中嵌入 `struct napi_struct`,按以下顺序使用(poll 的执行流程见 [03-net-tx-rx.md](./03-net-tx-rx.md)):

```mermaid
sequenceDiagram
    participant D as 驱动
    participant C as net/core/dev.c
    participant S as softnet_data / kthread
    D->>C: netif_napi_add(dev, napi, poll)
    Note over C: netif_napi_add_weight_locked():LISTED=1,SCHED|NPSVC|DISABLED=1<br/>加入 dev->napi_list,尚未入 napi_hash
    D->>C: napi_enable(napi)   (ndo_open 中)
    Note over C: napi_hash_add() 分配 napi_id;清 SCHED/NPSVC/DISABLED
    D->>C: napi_schedule(napi)   (IRQ 中)
    Note over C: napi_schedule_prep():CAS 置 SCHED(已置则设 MISSED)<br/>____napi_schedule():挂 sd->poll_list,raise NET_RX_SOFTIRQ
    S->>D: napi->poll(n, weight)
    D->>C: napi_complete_done(n, work_done)
    Note over C: 摘 poll_list;清 SCHED;若 MISSED 则重新调度并返回 false
    D->>C: napi_disable(napi)   (ndo_stop 中)
    Note over C: 置 DISABLE,等待 SCHED/NPSVC 清零,再置 SCHED|NPSVC|DISABLED;napi_hash_del()
    D->>C: netif_napi_del(napi)
    Note over C: 清 LISTED,摘 dev->napi_list,gro_cleanup,kthread_stop;synchronize_net()
```

**添加**:`netif_napi_add()`(`include/linux/netdevice.h:2925`)→ `netif_napi_add_weight()` → 取 `netdev_lock(dev)` → `netif_napi_add_weight_locked()`(`net/core/dev.c:7729(netif_napi_add_weight_locked)`):`test_and_set_bit(NAPI_STATE_LISTED)` 防止重复添加;初始化 `poll_list`、`napi->timer`(`napi_watchdog`)、`gro`;记录 `poll`/`weight`/`dev`,`list_owner = -1`;置 `SCHED|NPSVC|DISABLED`(新 NAPI 不可调度);按 `napi_id` 有序插入 `dev->napi_list`;从 `dev->gro_flush_timeout`/`dev->napi_defer_hard_irqs` 取默认值;`dev->threaded` 时创建 kthread。变体:`netif_napi_add_tx()` 置 `NAPI_STATE_NO_BUSY_POLL`(TX-only NAPI 不污染 `napi_hash`);`netif_napi_add_config()`(`:2965`)把 `napi->config` 绑到 `dev->napi_config[index]`,用于 ethtool `-L` 重建 NAPI 时保留配置。

**启用**:`napi_enable()`/`napi_enable_locked()`(`:7826(napi_enable_locked)`)先 `napi_restore_config()`(从 `config` 恢复 `defer_hard_irqs`/`gro_flush_timeout`/`irq_suspend_timeout`/亲和性,并用保存的 `napi_id` 入 `napi_hash`)或 `napi_hash_add()`(`:7266`,0..NR_CPUS 留给 `sender_cpu`,`MIN_NAPI_ID` 起循环分配),然后清 `SCHED|NPSVC|DISABLED`,`dev->threaded && n->thread` 时置 `THREADED`。

**调度**:`napi_schedule()`(`include/linux/netdevice.h:562`)= `napi_schedule_prep()` + `__napi_schedule()`。`napi_schedule_prep()`(`net/core/dev.c:6874(napi_schedule_prep)`)用 `try_cmpxchg` 一次性完成"若 `DISABLE` 则拒绝;若已 `SCHED` 则置 `MISSED` 并返回 false;否则置 `SCHED` 返回 true"。`____napi_schedule()`(`:5083(____napi_schedule)`,要求关中断):若 `THREADED` 且 `napi->thread` 非空 → 置 `SCHED_THREADED`,`wake_up_process(napi->thread)`;否则挂到本 CPU `sd->poll_list`、记录 `list_owner`,若不在 `net_rx_action()` 中则 `raise_softirq_irqoff(NET_RX_SOFTIRQ)`。`__napi_schedule_irqoff()` 在非 RT 内核直接走 `____napi_schedule`,RT 下退化为 `__napi_schedule()`(中断可能未真正关闭)。

**完成**:`napi_complete_done()`(`:6929(napi_complete_done)`)在预算未耗尽时由驱动调用:

1. `NPSVC`/`IN_BUSY_POLL` 置位时返回 false(不重新开中断)。
2. 根据 `work_done` 与 `defer_hard_irqs_count` 决定 `timeout`(GRO flush 超时),`gro_flush_normal()` 刷掉过老的分片。
3. 把自己从 `poll_list` 摘下,`list_owner = -1`。
4. CAS 清 `SCHED|MISSED|SCHED_THREADED|PREFER_BUSY_POLL`;若原先 `MISSED` 则保留 `SCHED` 并 `__napi_schedule()` 重新调度,返回 false。
5. 否则按需启动 hrtimer(`napi_watchdog` 到期后用"宽松版 `napi_schedule_prep`"重新调度),返回 `ret`:`false` 表示"驱动**不要**重新开启硬中断"(IRQ suspension 期间)。

**禁用/删除**:`napi_disable_locked()`(`:7776`)置 `DISABLE`,忙等 `SCHED|NPSVC` 清零(poll 退出),然后原子地置 `SCHED|NPSVC|DISABLED`、清 THREADED 位 —— 这样 `napi_schedule_prep()` 永远返回 false;`hrtimer_cancel()`;`napi_save_config()` 或 `napi_hash_del()`;清 `DISABLE`。`__netif_napi_del_locked()`(`:7863`)清 `LISTED`、取消 timer 与 IRQ 通知、`list_del_rcu(&napi->dev_list)`、`napi_free_frags()`、`gro_cleanup()`、`kthread_stop()`;`netif_napi_del()` 再 `synchronize_net()`,之后驱动才可释放包含 `napi_struct` 的内存。

**线程化**:`netif_set_threaded()`(`:7406(netif_set_threaded)`)为所有 NAPI 创建 kthread(`napi/<dev>-<napi_id>`)并置 `NAPI_STATE_THREADED`;`napi_threaded_poll()`(`:8066`)等待 `SCHED_THREADED` 后循环 `__napi_poll()`。切换在下一轮调度时生效,可通过 sysfs `threaded` 属性触发。

此外 `netif_queue_set_napi()`(`net/core/dev.c:7467(netif_queue_set_napi)`)把 NAPI 指针写进 `netdev_rx_queue->napi`/`netdev_queue->napi`,供 ethtool/`netdev-genl` 导出"队列 ↔ NAPI ↔ IRQ"拓扑(`napi->irq` 也用于 `napi_suspend_irqs()`)。

### 3.9 设备查找与引用计数

| 函数 | 锁要求 | 是否取引用 | 底层结构 |
| ---- | ------ | ---------- | -------- |
| `__dev_get_by_name()`(`net/core/dev.c:903`) | RTNL | 否 | `net->dev_name_head` 哈希 → `netdev_name_node` |
| `dev_get_by_name_rcu()`(`:924`) | RCU | 否 | 同上(`hlist_for_each_entry_rcu`) |
| `dev_get_by_name()`(`:934`)/ `netdev_get_by_name()`(`:959`) | 无(内部 RCU) | 是(后者带 tracker) | 新代码用 `netdev_get_by_name()` |
| `__dev_get_by_index()`(`:982`) / `dev_get_by_index_rcu()`(`:1006`) / `dev_get_by_index()`(`:1020`) | RTNL / RCU / 无 | 否 / 否 / 是 | `net->dev_index_head[ifindex & mask]` → `dev->index_hlist` |
| `netdev_get_by_index_lock()`(`:1127`) | 无 | 是,并取实例锁 | |
| `dev_get_by_napi_id()`(`:1065`) / `dev_getbyhwaddr_rcu()`(`:1259`) / `dev_getfirstbyhwtype()`(`:1298`) | RCU / RCU / RTNL | 否 | 全局 `napi_hash`;遍历 `dev_base_head` |
| `netdev_get_by_flags_rcu()`(`:1326`) | RCU | 否 | 按 `flags & mask` 遍历 |

引用计数是**单层**的:`__dev_hold()`/`__dev_put()`(`include/linux/netdevice.h:4529(__dev_hold)`)在 `CONFIG_PCPU_DEV_REFCNT` 下 `this_cpu_inc/dec(*dev->pcpu_refcnt)`,否则 `refcount_inc/dec(&dev->dev_refcnt)` —— 两者由 Kconfig 二选一,并非"percpu + 原子"两级;代价是精确读取(`netdev_refcnt_read()`,`net/core/dev.c:11764(netdev_refcnt_read)`)要遍历所有 CPU。`dev_hold()`/`dev_put()`(`:4594`/`:4606`)是 `netdev_hold(dev, NULL, GFP_ATOMIC)`/`netdev_put(dev, NULL)` 的旧式包装;新代码应传 `netdevice_tracker`(打开 `CONFIG_NET_DEV_REFCNT_TRACKER` 后可定位泄漏者,`netdev_wait_allrefs_any()` 超时会 `ref_tracker_dir_print()`)。`dev->dev_refcnt`/`pcpu_refcnt` 与嵌入 `struct device` 的 kobject 引用相互独立:前者保护"`net_device` 内存与注销流程",后者保护"`dev` 被 sysfs 打开期间不被释放"。

### 3.10 设备间关系:upper/lower

`dev->adj_list.upper` 与 `dev->adj_list.lower` 各挂一组 `struct netdev_adjacent`(`net/core/dev.c:8161`:对端设备指针 + `dev_tracker`、`master` 标志、`ignore`、`ref_nr`、`private`、`list`)。

| API | 作用 |
| -- | ---- |
| `netdev_upper_dev_link(dev, upper_dev, extack)`(`net/core/dev.c:9148(netdev_upper_dev_link)`) | 把 `dev` 挂到非 master 的 upper(如 bridge port、vlan lower) |
| `netdev_master_upper_dev_link()`(`:9176`) | 挂到唯一的 master(bonding/team);已有 master 则 `-EBUSY` |
| `netdev_upper_dev_unlink()`(`:9231(netdev_upper_dev_unlink)`) | 解除 |
| `netdev_master_upper_dev_get()`(`:8268`) | 返回带 `master` 标志的 upper |
| `netdev_has_upper_dev()`(`:8210`)、`netdev_has_any_upper_dev()`(`:8253`)、`netdev_walk_all_upper_dev_rcu()`(`:8435`) | 查询与遍历 |
| `netdev_lower_dev_get_private()`(`:9725(netdev_lower_dev_get_private)`) | 取 upper 在 lower 上挂的 `private` |

`__netdev_upper_dev_link()`(`:9065(__netdev_upper_dev_link)`)的检查与顺序:禁止自环与成环(`__netdev_has_upper_dev(upper_dev, dev)`)、嵌套深度不超过 `MAX_NEST_DEV`、master 唯一性;然后 `NETDEV_PRECHANGEUPPER`(**可否决**)→ `__netdev_adjacent_dev_link_neighbour()`(在双方 `adj_list` 插入条目并建 sysfs 链接 `/sys/class/net/<upper>/lower_<lower>`)→ `NETDEV_CHANGEUPPER` → 更新 `upper_level`/`lower_level`。通知携带 `struct netdev_notifier_changeupper_info`(`include/linux/netdevice.h:3314`):`upper_dev`、`master`、`linking`、`upper_info`,协议层(8021q、macvlan、bonding、switchdev)据此决定是否跟随。`call_netdevice_notifiers_info()`(`:2264(call_netdevice_notifiers_info)`)先跑 per-netns 链,再跑全局链。`dev->iflink`(`ndo_get_iflink`,`dev_get_iflink()` `:710`)是给用户态的"逻辑对端"提示,与 `adj_list` 无直接绑定。

### 3.11 统计与 sysfs/proc/ioctl 导出

**统计合并顺序** —— `dev_get_stats()`(`net/core/dev.c:12082(dev_get_stats)`):

1. `ndo_get_stats64(dev, storage)`;
2. 否则 `ndo_get_stats()` 返回的 `net_device_stats` 经 `netdev_stats_to_stats64()`(`:12024`)逐字段拷贝(`atomic_long_t` → `u64`;32 位内核上这些计数只有 32 位宽);
3. 否则按 `pcpu_stat_type` 用 `dev_get_tstats64()`(`:12175`,`dev->stats` + `dev_fetch_sw_netstats(dev->tstats)`)或 `dev_get_dstats64()`;
4. 否则只用 `dev->stats`。
5. 最后把 `dev->core_stats`(per-CPU 的 `rx_dropped`/`tx_dropped`/`rx_nohandler`/`rx_otherhost_dropped`,由 `dev_core_stats_*_inc()` 在核心丢包点累加)合并进来。

`dev_fetch_sw_netstats()`(`:12140(dev_fetch_sw_netstats)`)逐 CPU 用 `u64_stats_fetch_begin/retry` 读取 `pcpu_sw_netstats` 的四个计数;驱动在收发路径用 `dev_sw_netstats_rx_add()`/`dev_sw_netstats_tx_add()`(`include/linux/netdevice.h:3089`)更新它们。`pcpu_stat_type`(`NETDEV_PCPU_STAT_LSTATS/TSTATS/DSTATS`)由驱动在 `setup()` 中声明,核心在注册时 `netdev_do_alloc_pcpu_stats()` 统一分配,注销与 `free_netdev()` 时统一释放;驱动也可以用 `netdev_alloc_pcpu_stats(type)` 自行分配。loopback/tunnel 常用 `lstats`(只有 packets/bytes,`dev_lstats_read()`)。

**sysfs**(`net/core/net-sysfs.c`):类目录由 `net_class`(`:2256`,`dev_release = netdev_release`、`dev_uevent = netdev_uevent`,按 netns 打标签)描述,`netdev_kobject_init()`(`:2418`)注册。

| 路径 | 内容 | 实现 |
| ---- | ---- | ---- |
| `ifindex`、`iflink`、`address`、`broadcast`、`addr_assign_type`、`mtu`、`tx_queue_len`、`flags`、`type`、`operstate`、`carrier`、`carrier_changes`、`carrier_up_count`/`down_count`、`dormant`、`testing`、`ifalias`、`group`/`netdev_group`、`proto_down`、`threaded`、`gro_flush_timeout`、`napi_defer_hard_irqs`、`speed`/`duplex`、`phys_port_name`… | `NETDEVICE_SHOW_RO/RW` 宏(`:138(NETDEVICE_SHOW)`)生成,`netdev_show()` 在 `rcu_read_lock()` 下检查 `dev_isalive()` 后 `READ_ONCE(dev->field)` | `net_class_attrs[]`(`:767`)、`netdev_phys_group` |
| `statistics/<rtnl_link_stats64 字段名>` | `netstat_show()` 调用 `dev_get_stats()` 后按 `offsetof` 取值 | `NETSTAT_ENTRY` 宏,`netstat_group` |
| `queues/`(`dev->queues_kset`) | `tx-%u`/`rx-%u` kobject;`netif_set_real_num_*_queues()` 时增删 | `register_queue_kobjects()`(`:2087`)、`netdev_queue_update_kobjects()`(`:2027`)、`net_rx_queue_update_kobjects()`(`:1296`) |
| `queues/tx-N/` | `tx_timeout`(超时次数)、`traffic_class`、`tx_maxrate`、`xps_cpus`、`xps_rxqs`(后三者需 `CONFIG_XPS`) | `netdev_queue_default_attrs` |
| `queues/tx-N/byte_queue_limits/` | `limit`、`limit_min`、`limit_max`、`inflight`、`hold_time`、`stall_thrs`、`stall_cnt`、`stall_max` —— 直接读写 `netdev_queue->dql` | `dql_group`(`:1689`),仅 `netdev_uses_bql()` 为真(`CONFIG_BQL` 且非 `IFF_NO_QUEUE`/`lltx`)时创建 |
| `queues/rx-N/` | `rps_cpus`、`rps_flow_cnt`(`CONFIG_RPS`) | `rx_queue_default_attrs`(`:1139`) |

**proc**(`net/core/net-procfs.c`,每个 netns 一份,由 `dev_proc_init()`(`:411`)在 `net_dev_init()` 中注册):`/proc/net/dev`(`dev_seq_printf_stats()` `:44` 调用 `dev_get_stats()`)、`/proc/net/softnet_stat`(每 CPU 一行,见 03)、`/proc/net/ptype`(协议处理函数表)、`/proc/net/dev_mcast`(所有设备的多播地址)。

**ioctl**(`net/core/dev_ioctl.c`):`dev_ioctl()`(`:693(dev_ioctl)`)先截断 `ifr_name` 中的 `:`(VLAN 别名),然后分三类:

| 类别 | 命令 | 处理 |
| ---- | ---- | ---- |
| 无锁只读 | `SIOCGIFHWADDR`(→`netif_get_mac_address()`)、`SIOCGIFFLAGS`、`SIOCGIFMETRIC`、`SIOCGIFMTU`、`SIOCGIFMAP`、`SIOCGIFINDEX`、`SIOCGIFTXQLEN`、`SIOCGIFNAME`(→`dev_ifname()`)、`SIOCGIFSLAVE` | `dev_load()` 后 RCU 下 `dev_ifsioc_locked()`(`:140`),`SIOCGIFFLAGS` 返回 `netif_get_flags()` |
| ethtool | `SIOCETHTOOL` | `dev_ethtool()` |
| 需要 `CAP_NET_ADMIN` + RTNL | `SIOCSIFFLAGS`(→`dev_change_flags()`)、`SIOCSIFMTU`、`SIOCSIFHWADDR`、`SIOCSIFHWBROADCAST`、`SIOCSIFTXQLEN`、`SIOCSIFNAME`、`SIOCADDMULTI`/`SIOCDELMULTI`(→`dev_mc_add_global()`/`dev_mc_del_global()`,要求驱动实现 `ndo_set_rx_mode*`)、`SIOCSIFMAP`、`SIOCSHWTSTAMP`、MII/bonding/私有命令 | `rtnl_net_lock()` 下 `dev_ifsioc()`(`:535`) |
| 批量 | `SIOCGIFCONF` | `dev_ifconf()`(`:40`)遍历 `dev_base_head` |

`dev_load()`(`:657(dev_load)`)在设备不存在时 `request_module("netdev-%s")`,这就是 `ifconfig eth0 up` 能自动加载驱动模块的原因。ioctl 与 rtnetlink 的分工见 [05-net-netlink.md](./05-net-netlink.md):ioctl 最终也调用 `dev_change_flags()`、`dev_set_mtu()` 等 `dev_api.c` 包装,与 `rtnl_newlink`/`rtnl_setlink` 走同一条内部路径。

## 4. 关键代码走读

### 4.1 `net/core/dev.c:12241(alloc_netdev_mqs)`:引用计数与地址表的初始化

```c
	dev = kvzalloc_flex(*dev, priv, sizeof_priv,
			    GFP_KERNEL_ACCOUNT | __GFP_RETRY_MAYFAIL);
	if (!dev)
		return NULL;
	dev->priv_len = sizeof_priv;

	ref_tracker_dir_init(&dev->refcnt_tracker, 128, "netdev");
#ifdef CONFIG_PCPU_DEV_REFCNT
	dev->pcpu_refcnt = alloc_percpu(int);
	if (!dev->pcpu_refcnt)
		goto free_dev;
	__dev_hold(dev);
#else
	refcount_set(&dev->dev_refcnt, 1);
#endif

	if (dev_addr_init(dev))
		goto free_pcpu;
	dev_mc_init(dev);
	dev_uc_init(dev);
	dev_net_set(dev, &init_net);
```

- **`kvzalloc_flex`** 把 `struct net_device` 与 `priv[]` 柔性数组作为一个对象分配,`__GFP_RETRY_MAYFAIL` 允许分配器重试但不触发 OOM 杀进程;`GFP_KERNEL_ACCOUNT` 把内存记入当前任务的 memcg。
- **初始引用 = 1**:这份引用属于"分配者",没有对应的 `dev_put()`,随 `free_netdev()` → `put_device()` 释放整个对象;`netdev_wait_allrefs_any()` 等待的就是计数回到这个 1。
- **地址表先于 `setup()` 建立**:`ether_setup()` 会写 `addr_len`,`dev_addr_init()` 只建立全零条目,长度在 `dev_addr_set()` 时按 `dev->addr_len` 填入。
- `dev_net_set(dev, &init_net)`:默认属于 init netns,驱动可在注册前 `dev_net_set()` 改到别的 netns。

### 4.2 `net/core/dev.c:11520(register_netdevice)`:从可见到通知

```c
	ret = netdev_register_kobject(dev);

	netdev_lock(dev);
	WRITE_ONCE(dev->reg_state, ret ? NETREG_UNREGISTERED : NETREG_REGISTERED);
	netdev_unlock(dev);

	if (ret)
		goto err_uninit_notify;
	/* ...__netdev_update_features()... */
	set_bit(__LINK_STATE_PRESENT, &dev->state);
	linkwatch_init_dev(dev);
	dev_init_scheduler(dev);

	netdev_hold(dev, &dev->dev_registered_tracker, GFP_KERNEL);
	list_netdevice(dev);
	/* ...perm_addr... */
	netdev_lock_ops(dev);
	ret = call_netdevice_notifiers(NETDEV_REGISTER, dev);
	netdev_unlock_ops(dev);
```

- **sysfs 目录在 `device_add()` 后就能被访问,而 show 函数靠 `dev_isalive()`(`reg_state <= REGISTERED`)过滤**,所以必须在 `device_add()` 之后、`list_netdevice()` 之前把 `reg_state` 置为 `REGISTERED`;失败时置 `NETREG_UNREGISTERED` 让随后的 `free_netdev()` 走正常释放路径。
- **`__LINK_STATE_PRESENT` 在此处才置位**(之前 `__dev_open()` 会返回 `-ENODEV`);**`list_netdevice()` 与 `netdev_hold(&dev_registered_tracker)` 成对**:可见性由这份引用保护,直到注销时 `netdev_put()`。
- **`NETDEV_REGISTER` 可否决**:失败走 `unregister_netdevice_queue(dev, NULL)`,驱动被告知(`needs_free_netdev = false`)必须自己 `free_netdev()`。

### 4.3 `net/core/dev.c:11794(netdev_wait_allrefs_any)`:等待所有引用释放

```c
	while (true) {
		if (time_after(jiffies, rebroadcast_time + 1 * HZ)) {
			rtnl_lock();
			/* Rebroadcast unregister notification */
			list_for_each_entry(dev, list, todo_list) {
				struct net *net = dev_net(dev);

				__rtnl_net_lock(net);
				call_netdevice_notifiers(NETDEV_UNREGISTER, dev);
				__rtnl_net_unlock(net);
			}
			__rtnl_unlock();
			rcu_barrier();
			/* ...rtnl_lock(); 若有 LINKWATCH_PENDING 则 linkwatch_run_queue()... */
			rebroadcast_time = jiffies;
		}

		rcu_barrier();

		if (!wait) {
			wait = WAIT_REFS_MIN_MSECS;	/* 1 ms,之后指数退避到 250 ms */
		} else {
			msleep(wait);
			wait = min(wait << 1, WAIT_REFS_MAX_MSECS);
		}

		list_for_each_entry(dev, list, todo_list)
			if (netdev_refcnt_read(dev) == 1)
				return dev;
```

- **为什么每秒重播 `NETDEV_UNREGISTER`**:源码注释的约定是"持有引用的模块应注册通知,并在收到 `UNREGISTER` 时释放引用";重播给尚未释放者第二次机会。重播时**短暂取 RTNL** —— 此时 `netdev_run_todo()` 已放锁,这是允许的。
- **每轮一次 `rcu_barrier()`**:引用可能在 RCU 回调中被释放(例如 `kfree_rcu` 的析构函数里 `dev_put`),必须等所有挂起回调执行完再检查计数;重播块内的那次兼作 `__rtnl_unlock()` 与重新 `rtnl_lock()` 之间的同步。
- **指数退避 1→250 ms**:比旧版固定 `msleep(250)` 更快回收,又能避免忙等;`netdev_refcnt_read()` 对 percpu 计数要遍历所有 CPU,频繁调用代价不小。

### 4.4 `net/core/dev.c:1691(__dev_open)`:open 的严格顺序

```c
	ret = call_netdevice_notifiers_extack(NETDEV_PRE_UP, dev, extack);
	ret = notifier_to_errno(ret);
	if (ret) {			/* 可否决 */
		netpoll_poll_enable(dev);
		return ret;
	}

	set_bit(__LINK_STATE_START, &dev->state);

	netdev_assert_locked_ops_compat(dev);

	if (ops->ndo_validate_addr)
		ret = ops->ndo_validate_addr(dev);
	if (!ret && ops->ndo_open)
		ret = ops->ndo_open(dev);

	netpoll_poll_enable(dev);

	if (ret)
		clear_bit(__LINK_STATE_START, &dev->state);
	else {
		netif_set_up(dev, true);
		dev_set_rx_mode(dev);
		dev_activate(dev);
		add_device_randomness(dev->dev_addr, dev->addr_len);
	}
```

- **`NETDEV_PRE_UP` 是唯一可否决 open 的通知**;`NETDEV_UP` 在之后发送,不能否决。
- **`START` 位先于 `ndo_open()` 置位**:驱动 `ndo_open()` 内部可能调用依赖 `netif_running()` 的辅助函数,失败时再清掉;而 `IFF_UP` 要到 `ndo_open()` 成功后才由 `netif_set_up(dev, true)` 置位,所以 `__dev_set_rx_mode()` 中的 `!(dev->flags & IFF_UP)` 检查在 open 期间成立,驱动在 open 里改地址不会触发半成品硬件的过滤表更新。
- **`dev_activate()` 把 `noop_qdisc` 换成默认 qdisc 并启动 watchdog**(若有 carrier),它是 qdisc 层进入活跃状态的主要入口之一(linkwatch 在 carrier 恢复时也会调用,见 [12-net-sched.md](./12-net-sched.md))。

### 4.5 `net/core/dev_addr_lists.c:1361(__dev_set_rx_mode)`:同步与异步两条路

```c
void __dev_set_rx_mode(struct net_device *dev)
{
	const struct net_device_ops *ops = dev->netdev_ops;
	int promisc_inc;

	/* dev_open will call this function so the list will stay sane. */
	if (!(dev->flags & IFF_UP))
		return;

	if (!netif_device_present(dev))
		return;

	if (ops->ndo_set_rx_mode_async || ops->ndo_change_rx_flags ||
	    netdev_need_ops_lock(dev)) {
		netif_rx_mode_queue(dev);		/* → workqueue */
		return;
	}

	/* Legacy path for non-ops-locked HW devices. */
	promisc_inc = netif_uc_promisc_update(dev);
	if (promisc_inc)
		__dev_set_promiscuity(dev, promisc_inc, false);
	if (ops->ndo_set_rx_mode)
		ops->ndo_set_rx_mode(dev);
}
```

- **三条路由规则**:有 `_async` 回调、或还实现着老的 `ndo_change_rx_flags`(需要用 flag 差异多次调用)、或设备是 ops-locked(必须在进程上下文持实例锁),都走 workqueue;否则直接调用,调用者(`dev_set_rx_mode()`)已持 `addr_list_lock`。
- **`uc_promisc` 的自动升降**:设备没有 `IFF_UNICAST_FLT`(硬件不能过滤辅助单播)而 `uc` 非空时,核心代为进入混杂(`__dev_set_promiscuity(dev, +1, notify=false)`,不单独发通知,由外层 `netif_set_promiscuity`/`netif_change_flags` 统一发);`uc` 清空时再退出。
- 它被 `dev_uc_*`、`dev_mc_*`、`__dev_open`、`__dev_change_flags`、`netif_set_promiscuity` 等十几处调用,是地址变化到硬件的**唯一**汇聚点。

### 4.6 `net/core/link_watch.c:319(linkwatch_fire_event)` 与 `:166(linkwatch_do_dev)`

```c
void linkwatch_fire_event(struct net_device *dev)
{
	bool urgent = linkwatch_urgent_event(dev);

	if (!test_and_set_bit(__LINK_STATE_LINKWATCH_PENDING, &dev->state)) {
		linkwatch_add_event(dev);
	} else if (!urgent)
		return;

	linkwatch_schedule_work(urgent);
}
```

`linkwatch_do_dev()`(`net/core/link_watch.c:166`)只做三件事:`clear_bit(__LINK_STATE_LINKWATCH_PENDING)`、`rfc2863_policy(dev)` 更新 `operstate`、若 `IFF_UP` 则按 carrier 调用 `dev_activate()`/`dev_deactivate()` 并 `netif_state_change()`。

- **`PENDING` 位是去重键**:第一次 `test_and_set_bit` 成功才入队,之后的 carrier 抖动只可能把非 urgent 事件升级为 urgent(`linkwatch_schedule_work(urgent)` 会把延迟改为 0),不会重复排队。这就是为什么 `linkwatch_add_event()` 里 `list_empty(&dev->link_watch_list)` 判断与 `netdev_hold()` 必须在 `lweventlist_lock` 下完成。
- **处理前先清 `PENDING`**:处理期间驱动再次翻转 carrier 会重新入队,不会丢事件;`smp_mb__before_atomic()` 保证清位之前对设备状态的读(如 `__linkwatch_run_queue()` 中的 `netif_device_present()`)已完成。
- **`dev_activate()/dev_deactivate()` 是 linkwatch 存在的根本原因**:carrier 恢复时 qdisc 从"已附着但未激活"切换到运行状态并启动 watchdog;carrier 丢失时停 qdisc 并复位。如果驱动在 IRQ 上下文直接做这件事就需要拿 RTNL,所以必须推迟。
- **只对 `IFF_UP` 设备动作**:down 的设备只需更新 `operstate`,不必碰 qdisc。

### 4.7 `net/core/dev.c:11195(__netdev_update_features)`:协商主干

```c
	features = netdev_get_wanted_features(dev);

	if (dev->netdev_ops->ndo_fix_features)
		features = dev->netdev_ops->ndo_fix_features(dev, features);
	/* driver might be less strict about feature dependencies */
	features = netdev_fix_features(dev, features);
	/* some features can't be enabled if they're off on an upper device */
	netdev_for_each_upper_dev_rcu(dev, upper, iter)
		features = netdev_sync_upper_features(dev, upper, features);

	if (dev->features == features)
		goto sync_lower;

	if (dev->netdev_ops->ndo_set_features)
		err = dev->netdev_ops->ndo_set_features(dev, features);
	/* ...失败:返回 -1,不更新 dev->features... */
sync_lower:
	netdev_for_each_lower_dev(dev, lower, iter)
		netdev_sync_lower_features(dev, lower, features);
	/* ...UDP tunnel port / VLAN filter 同步... */
		dev->features = features;
```

- **三段式**:`ndo_fix_features` 是驱动视角(例如链路速率变化后关掉 TSO),`netdev_fix_features` 是核心视角(修正不可能的组合),upper/lower 同步是拓扑视角。顺序不能颠倒 —— 驱动先给出"硬件能做的",核心再裁掉"协议栈不允许的",最后才与邻居对齐。
- **没有变化就跳过 `ndo_set_features`**,但仍然执行 `sync_lower`:upper 的特性即使没变,lower 也可能刚被改过。
- **`ndo_set_features` 失败不回滚 `wanted_features`**:`ethtool_set_features()` 用 `(wanted ^ features) & valid` 报告 `ETHTOOL_F_WISH`,让用户看到"想要但没生效";返回值 -1 被 `netdev_update_features()` 当作"有变化"处理,宁可多发一次 `NETDEV_FEAT_CHANGE`。

### 4.8 `net/core/dev.c:6929(napi_complete_done)`:完成时的位操作

```c
	val = READ_ONCE(n->state);
	do {
		WARN_ON_ONCE(!(val & NAPIF_STATE_SCHED));

		new = val & ~(NAPIF_STATE_MISSED | NAPIF_STATE_SCHED |
			      NAPIF_STATE_SCHED_THREADED |
			      NAPIF_STATE_PREFER_BUSY_POLL);
		/* If STATE_MISSED was set, leave STATE_SCHED set,
		 * because we will call napi->poll() one more time.
		 */
		new |= (val & NAPIF_STATE_MISSED) / NAPIF_STATE_MISSED *
						    NAPIF_STATE_SCHED;
	} while (!try_cmpxchg(&n->state, &val, new));

	if (unlikely(val & NAPIF_STATE_MISSED)) {
		__napi_schedule(n);
		return false;
	}

	if (timeout)
		napi_timer_start(n, timeout);
	return ret;
```

- **`MISSED` 的用途**:poll 运行期间驱动调用 `napi_schedule()` 时 `napi_schedule_prep()` 发现 `SCHED` 已置,不重复入队而是置 `MISSED`;完成时若看到 `MISSED`,就把 `SCHED` 留下并重新 `__napi_schedule()`,保证这一轮里到达的包不会等到下一个中断。
- **`(val & MISSED) / MISSED * SCHED`** 这种写法是为了让 gcc 生成无分支代码(注释说明了来源),在每包都执行的热路径上省几个周期。
- **返回值是给驱动的契约**:`false` 表示核心已重新调度或正处于 IRQ 抑制期,驱动**不要**再开中断,否则可能与正在进行的 poll 并发;`timeout` 非零时启动 hrtimer(`napi_watchdog` 到期后代替中断重新调度 poll),这是 `gro_flush_timeout`/`irq_suspend_timeout`/`napi_defer_hard_irqs` 支撑的 IRQ 悬挂机制,可通过 sysfs 配置。

### 4.9 `net/sched/sch_generic.c:564(dev_watchdog)`:TX 超时检测

```c
		if (netif_device_present(dev) && netif_running(dev) &&
		    netif_carrier_ok(dev)) {
			for (i = 0; i < dev->num_tx_queues; i++) {
				txq = netdev_get_tx_queue(dev, i);
				if (!netif_xmit_stopped(txq))
					continue;
				smp_mb();
				trans_start = READ_ONCE(txq->trans_start);
				if (time_after(jiffies, trans_start + dev->watchdog_timeo)) {
					timedout_ms = jiffies_to_msecs(jiffies - trans_start);
					atomic_long_inc(&txq->trans_timeout);
					break;
				}
				if (time_after(oldest_start, trans_start))
					oldest_start = trans_start;
			}
			if (unlikely(timedout_ms)) {
				netdev_crit(dev, "NETDEV WATCHDOG: ...\n");
				netif_freeze_queues(dev);
				dev->netdev_ops->ndo_tx_timeout(dev, i);
				netif_unfreeze_queues(dev);
			}
```

- **只看"被停住"的队列**:`netif_xmit_stopped()` 检查 `DRV_XOFF|STACK_XOFF`;`smp_mb()` 与 `netif_tx_stop_queue()` 中的 `WRITE_ONCE(trans_start) + smp_mb__before_atomic()` 配对,保证看到 `XOFF` 已置位时一定能读到对应的(较新的)`trans_start`,避免误报超时。
- **`FROZEN` 的意义**:`netif_freeze_queues()` 把所有队列置 `__QUEUE_STATE_FROZEN`,让 `ndo_tx_timeout()` 期间 `__dev_queue_xmit()` 的包直接丢掉而不是排队;完成后解冻。
- 超时次数通过 `/sys/class/net/<dev>/queues/tx-N/tx_timeout` 暴露,是排查"网卡发死"的第一现场。

## 5. 配置与开关

| Kconfig / sysctl / 节点 | 作用 | 影响点 |
| ----------------------- | ---- | ------ |
| `CONFIG_PCPU_DEV_REFCNT`(`net/Kconfig`,默认 y) | 设备引用计数用 per-CPU 变量 | `__dev_hold()`/`__dev_put()`、`netdev_refcnt_read()`;关闭后便于用 refcount 检测下溢 |
| `CONFIG_NET_DEV_REFCNT_TRACKER`(`net/Kconfig.debug`) | 记录每个 `netdev_hold()` 的调用栈 | `netdevice_tracker`、`netdev_wait_allrefs_any()` 超时时打印泄漏者 |
| `CONFIG_DEBUG_NET` / `CONFIG_DEBUG_NET_SMALL_RTNL` | 通用健全性检查(如 `napi_poll` 重调度断言)/ 每个 netns 额外的 RTNL mutex | `net/core/dev.c:7965` 附近 / `rtnl_net_lock()`、`unreg_list_net`、`net->dev_unreg_head` |
| `CONFIG_RPS` / `CONFIG_RFS_ACCEL` | Receive Packet Steering 及其硬件加速 | `netdev_rx_queue.rps_map/rps_flow_table`、sysfs `rps_cpus`/`rps_flow_cnt`、`dev->rx_cpu_rmap`、sysctl `rps_default_mask` |
| `CONFIG_XPS` | Transmit Packet Steering | `dev->xps_maps[]`、sysfs `xps_cpus`/`xps_rxqs`、`tx_maxrate` |
| `CONFIG_BQL` | 字节队列限制 | `netdev_queue.dql`、`__QUEUE_STATE_STACK_XOFF`、`byte_queue_limits/` |
| `CONFIG_NET_RX_BUSY_POLL` | busy polling(socket 层 `napi_busy_loop()`) | `NAPI_STATE_*BUSY_POLL*`、`napi_complete_done()` 的 PREFER_BUSY_POLL 分支、`napi_hash` 查找 |
| `CONFIG_NETPOLL` / `CONFIG_NET_POLL_CONTROLLER` | netpoll/netconsole | `napi->poll_owner`、`NAPI_STATE_NPSVC`、`netpoll_poll_disable()` |
| `CONFIG_SYSFS` / `CONFIG_PROC_FS` | sysfs 与 proc 导出 | `net_class`、队列 kobject、`dev->queues_kset`;关闭后 `netdev_register_kobject()` 只做 `device_add()`。proc:`net/core/net-procfs.c` |
| `CONFIG_NET_NS` | 名字空间 | `net->dev_base_head`/`dev_name_head`/`dev_by_index`、`__dev_change_net_namespace()`、`dev->netns_immutable` |
| `CONFIG_LOCKDEP` | 锁依赖检查 | `netdev_lockdep_set_classes()`、`dev->unlink_list`、`nested_level` |
| `CONFIG_NET_SCHED` | qdisc | `dev->qdisc_hash`、`dev_init_scheduler()` |
| `CONFIG_NET_CLS_ACT` | ingress qdisc | `dev_ingress_queue_create()` |
| `CONFIG_ETHTOOL_NETLINK` | ethtool netlink(特性、队列、NAPI 配置) | `net/ethtool/features.c`、`dev->napi_config` |
| `CONFIG_NET_DEVLINK` / `CONFIG_DCB` / `CONFIG_NET_SWITCHDEV` / `CONFIG_NET_L3_MASTER_DEV` / `CONFIG_NET_SHAPER` | devlink port、DCB、switchdev、L3 master、shaper | `dev->devlink_port`、`dcbnl_ops`、`l3mdev_ops`;`net_shaper_ops` 使 `netdev_need_ops_lock()` 为真 |
| `CONFIG_NETDEV_ADDR_LISTS` | **不存在**;地址列表始终内建 | — |
| `net.core.dev_weight`、`dev_weight_rx_bias`、`dev_weight_tx_bias`、`netdev_max_backlog`、`netdev_budget`、`netdev_budget_usecs` | backlog NAPI 的 weight 与 RX/TX 偏置、backlog 长度、`net_rx_action()` 预算 | `weight_p` 等,见 [03-net-tx-rx.md](./03-net-tx-rx.md) |
| `net.core.netdev_unregister_timeout_secs` | 注销等待引用归零时打印警告的秒数(默认 10) | `netdev_wait_allrefs_any()` |
| `net.core.devconf_inherit_init_net` | 新 netns 的 IPv4/IPv6 `all`/`default` devconf 是否继承 init_net(`net_inherit_devconf()`) | 与设备对象无关,见 [05-net-netlink.md](./05-net-netlink.md) |
| `net.core.rps_default_mask` | 新 RX 队列默认 RPS 掩码 | `rx_queue_default_mask()`(`net/core/net-sysfs.c:1193`) |
| `/sys/class/net/<dev>/*`、`queues/*`、`byte_queue_limits/*` | 见 §3.11 | |
| `/proc/net/dev`、`/proc/net/softnet_stat`、`/proc/net/dev_mcast`、`/proc/net/ptype` | 见 §3.11 | |

## 6. 与其他模块的交互

- **sk_buff**:`net_device` 是 `skb->dev` 的类型;`needed_headroom`/`needed_tailroom` 决定 skb 预留空间,`gro_flush_timeout`/`napi->gro` 影响 GRO 聚合,见 [01-net-skbuff.md](./01-net-skbuff.md)。
- **收发路径**:`dev_queue_xmit()` 依赖 `dev->_tx[]`、`qdisc`、`features`;`netif_receive_skb()` 依赖 `rx_handler`、`ptype_all`/`ptype_specific`;`net_rx_action()` 消费 `napi->poll_list`、`net_rx_action()` 的预算由 sysctl 控制,见 [03-net-tx-rx.md](./03-net-tx-rx.md)。
- **整体架构**:设备层在协议栈中的位置与初始化顺序(`subsys_initcall(net_dev_init)`),见 [00-net-overview.md](./00-net-overview.md)。
- **rtnetlink**:`rtnl_link_register()`(`net/core/rtnetlink.c:622(rtnl_link_register)`)注册 `rtnl_link_ops`,`rtnl_newlink()` 用 `ops->setup()` 创建设备并置 `dev->rtnl_link_ops`/`rtnl_link_initializing` 后调用 `register_netdevice()`;`rtmsg_ifinfo()` 把本篇所有状态变化广播为 `RTM_NEWLINK`;`RTM_SETLINK` 最终调用 `dev_change_flags()` 等 `dev_api.c` 包装,见 [05-net-netlink.md](./05-net-netlink.md)。
- **qdisc**:`dev_init_scheduler()`/`dev_activate()`/`dev_deactivate()`/`dev_shutdown()` 与 `dev_watchdog()` 都在 `net/sched/sch_generic.c`,本篇只讲调用关系;qdisc 对象模型见 [12-net-sched.md](./12-net-sched.md)。
- **XDP**:`dev->xdp_state[]`、`ndo_bpf`、`dev_xdp_install()`(`net/core/dev.c:10504`)、`dev_change_xdp_fd()`(`:10927(dev_change_xdp_fd)`),见 [14-net-xdp.md](./14-net-xdp.md)。
- **中断与软中断**:`napi_schedule()` → `NET_RX_SOFTIRQ` → `net_rx_action()`;`napi_suspend_irqs()` 依赖 `napi->irq` 与 IRQ 亲和性通知,见 [07-irq.md](../interrupt/07-irq.md)、[08-softirq.md](../interrupt/08-softirq.md)。
- **驱动模型**:`dev->dev` 嵌入 `struct device`,`netdev_register_kobject()` 对应 `device_add()`,`netdev_release()` 对应 `dev_release`;`SET_NETDEV_DEV()` 设 parent 后,sysfs 目录真正位于 `/sys/devices/<parent>/net/<dev>`,`/sys/class/net/<dev>` 只是指向它的符号链接,见 [22-driver-overview.md](../driver/22-driver-overview.md)、[23-driver-model.md](../driver/23-driver-model.md)。
- **电源管理**:`netif_device_detach()`/`netif_device_attach()` 在 suspend/resume 中使用;`__dev_open()` 对已 detach 的设备尝试 `pm_runtime_resume(dev->dev.parent)`,见 [29-driver-pm.md](../driver/29-driver-pm.md)。
- **名字空间**:`dev_net()`/`dev_net_set()`、`__dev_change_net_namespace()`、`netdev_change_owner()`(sysfs 属主随 user ns 变化),见 [59-namespace.md](../process/59-namespace.md)。
- **RCU 与 percpu**:名字哈希、`dev_base_head`、`index_hlist`、地址表、`napi_hash` 都是 RCU 保护的无锁读结构,`synchronize_net()` 在注销、改名、NAPI 删除中反复出现,见 [20-rcu.md](../sync/20-rcu.md);`pcpu_refcnt`、`core_stats`、`lstats/tstats/dstats` 的读取用 `u64_stats_sync`,见 [55-percpu-sync.md](../sync/55-percpu-sync.md)。

## 7. 参考资料

- `Documentation/networking/netdevices.rst` —— 驱动作者视角的 net_device API 与 `ndo_*` 约定
- `Documentation/networking/netdev-features.rst` —— 每个 `NETIF_F_*` 的定义、依赖与继承规则
- `Documentation/networking/napi.rst` —— NAPI 的设计与 `napi_complete_done()` 返回值约定
- `Documentation/networking/operstates.rst` —— RFC 2863 接口状态的内核映射
- `Documentation/networking/multiqueue.rst`、`Documentation/networking/scaling.rst` —— 多队列、RPS/RFS/XPS 的原理与 sysfs 接口
- `Documentation/networking/statistics.rst` —— 统计来源的优先级与 `dev_get_stats()` 约定
- `Documentation/networking/driver.rst`、`Documentation/networking/net_cachelines/net_device.rst` —— 驱动 API 概览、`struct net_device` 缓存行布局
- `Documentation/ABI/testing/sysfs-class-net`、`Documentation/ABI/testing/sysfs-class-net-queues`、`Documentation/ABI/testing/sysfs-class-net-statistics` —— sysfs 属性说明
- 相关文档:
  - [00-net-overview.md](./00-net-overview.md) —— 协议栈整体架构;[01-net-skbuff.md](./01-net-skbuff.md) —— sk_buff 与 page_pool
  - [03-net-tx-rx.md](./03-net-tx-rx.md) —— 核心收发路径(NAPI poll、`net_rx_action()`、GRO/GSO)
  - [05-net-netlink.md](./05-net-netlink.md) —— rtnetlink 控制面
  - [12-net-sched.md](./12-net-sched.md) —— qdisc、`dev_activate()`/`dev_deactivate()` 的实现;[14-net-xdp.md](./14-net-xdp.md) —— XDP
  - [08-softirq.md](../interrupt/08-softirq.md) —— `NET_RX_SOFTIRQ` 的执行上下文
  - [23-driver-model.md](../driver/23-driver-model.md) —— `struct device` 与 kobject
  - [20-rcu.md](../sync/20-rcu.md) —— 设备查找所依赖的 RCU
