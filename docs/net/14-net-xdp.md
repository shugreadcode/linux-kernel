# 14 XDP 与 BPF 网络钩子

> **对应源码**:`net/core/xdp.c`、`include/net/xdp.h`、`include/net/xdp_priv.h`、`net/core/filter.c`、`net/core/dev.c`、`net/bpf/test_run.c`、`net/xdp/xsk.c`、`net/xdp/xsk_buff_pool.c`、`net/xdp/xdp_umem.c`、`net/xdp/xsk_queue.h`、`net/xdp/xskmap.c`、`kernel/bpf/devmap.c`、`kernel/bpf/cpumap.c`、`include/net/xsk_buff_pool.h`、`include/net/xdp_sock.h`、`include/net/xdp_sock_drv.h`、`include/uapi/linux/if_xdp.h`、`include/linux/netdevice.h`
> **内核版本**:v7.3.9

## 1. 概述

XDP(eXpress Data Path,快速数据路径)是内核里**最早、也最便宜的可编程收包点**:驱动在把 DMA 缓冲区包装成 `sk_buff` **之前**,先以 `struct xdp_buff` 为上下文运行一个 `BPF_PROG_TYPE_XDP` 程序,程序直接解析、改写裸帧,并用返回值决定帧的命运 —— `XDP_PASS`(继续走正常协议栈)、`XDP_DROP`(丢弃,连 skb 都不分配)、`XDP_TX`(从接收网卡原路发回)、`XDP_REDIRECT`(重定向到另一网卡 / 另一 CPU / 用户态 AF_XDP socket)、`XDP_ABORTED`(程序错误)。因为跳过了 skb 分配、GRO、VLAN 剥离、tc/netfilter 等全部中间层,XDP 的典型用途是 DDoS 清洗、负载均衡前置分发和 AF_XDP 零拷贝收包。

它在协议栈中的位置取决于运行模式:**驱动模式(native,`XDP_MODE_DRV`)** 由驱动的 NAPI poll 直接调用 `bpf_prog_run_xdp()`;**generic 模式(`XDP_MODE_SKB`)** 由 `__netif_receive_skb_core()` 在最前面用一个 skb 模拟 `xdp_buff` 来运行,任何设备都能用但性能差一个数量级;**offload 模式(`XDP_MODE_HW`)** 把程序卸载到网卡,本文只讲契约。AF_XDP 是建立在 `XDP_REDIRECT` 之上的用户态零拷贝通道:帧不进协议栈,而是直接写进用户态 mmap 的 UMEM 内存,并通过四条无锁环与内核交换描述符。

本文按"数据结构 → 程序挂载 → 驱动模式/generic 模式 → 五类动作与 redirect → 与 skb 的互转 → AF_XDP → 程序管理 → BPF 网络钩子总览"展开;socket 过滤器、tc、netfilter 等钩子只在 §3.11 简述并链接到对应文档。

```mermaid
flowchart TD
    subgraph DRV["驱动模式:驱动 NAPI poll 内"]
        A["网卡 DMA 写入 RX 缓冲区<br/>(page_pool / page_frag / UMEM)"] --> B["xdp_init_buff() + xdp_prepare_buff()<br/>构造 xdp_buff"]
        B --> C["bpf_prog_run_xdp()<br/>BPF_PROG_TYPE_XDP"]
        C -- XDP_DROP --> D["xdp_return_buff()<br/>缓冲区回池,不分配 skb"]
        C -- XDP_PASS --> E["xdp_build_skb_from_buff()<br/>或驱动自建 skb"] --> GRO["napi_gro_receive() → 协议栈"]
        C -- XDP_TX --> F["xdp_convert_buff_to_frame()<br/>驱动 TX ring / ndo_xdp_xmit()"]
        C -- XDP_REDIRECT --> H["xdp_do_redirect()<br/>入 dev_map / cpu_map / xsk_map 批量队列"]
        H --> I["xdp_do_flush()<br/>poll 末尾,napi_complete_done() 之前"]
    end
    subgraph GEN["generic 模式:__netif_receive_skb_core() 开头"]
        S["skb(驱动已构造)"] --> T["do_xdp_generic() → bpf_prog_run_generic_xdp()"]
        T -- XDP_PASS --> U["继续:VLAN / tap / tc / netfilter / ptype"]
        T -- XDP_TX --> V["generic_xdp_tx() 绕过 qdisc 直发"]
        T -- XDP_REDIRECT --> W["xdp_do_generic_redirect()"]
    end
    I --> DEV["目标网卡 ndo_xdp_xmit()"]
    I --> CPU["cpumap kthread → skb → GRO → 协议栈"]
    I --> XSK["AF_XDP socket 的 RX ring"]
```

## 2. 关键数据结构

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct xdp_buff` | 驱动模式下 BPF 程序看到的缓冲区:`data`、`data_end`、`data_meta`、`data_hard_start`、`rxq`、`txq`、`frame_sz`、`flags`(**没有**旧版的 `rb`/`state` 字段) | `include/net/xdp.h:86` |
| `struct xdp_md` | BPF 侧上下文:`__u32 data/data_end/data_meta/ingress_ifindex/rx_queue_index/egress_ifindex`;verifier 用 `xdp_convert_ctx_access()` 把它翻译成对 `xdp_buff` 的直接访问 | `include/uapi/linux/bpf.h:6662`、`net/core/filter.c:10740(xdp_convert_ctx_access)` |
| `struct xdp_frame` | 离开 NAPI 上下文后帧的"自包含"描述:`data`、`len`、`headroom`、`metasize`、`mem_type:32`、`dev_rx`、`frame_sz`、`flags`;**没有** `dev`/`rxq`/`mem.id` | `include/net/xdp.h:299` |
| `enum xdp_buff_flags` | `XDP_FLAGS_HAS_FRAGS`(多缓冲)、`XDP_FLAGS_FRAGS_PF_MEMALLOC`、`XDP_FLAGS_FRAGS_UNREADABLE`(frags 含 CPU 不可读的 netmem) | `include/net/xdp.h:74` |
| `struct xdp_rxq_info` | RX 队列信息:`dev`、`queue_index`、`reg_state`、`mem`、`frag_size`;**没有 `napi` 字段**(7.3.9 由 page_pool 自己持有 NAPI,见 01 篇) | `include/net/xdp.h:62` |
| `struct xdp_txq_info` | 只有 `dev`;供 cpumap/devmap 上二次运行的程序读 `egress_ifindex` | `include/net/xdp.h:70` |
| `struct xdp_mem_info` / `enum xdp_mem_type` | 内存模型:`{type, id}`;类型 `MEM_TYPE_PAGE_SHARED`(0)、`MEM_TYPE_PAGE_ORDER0`、`MEM_TYPE_PAGE_POOL`、`MEM_TYPE_XSK_BUFF_POOL` | `include/net/xdp.h:55`、`include/net/xdp.h:43` |
| `struct xdp_mem_allocator` | rhashtable 表项:`mem`、`allocator`/`page_pool` union、`node`、`rcu`;私有于 `net/core/xdp.c` | `include/net/xdp_priv.h:9` |
| `enum bpf_netdev_command` | `ndo_bpf` 命令:`XDP_SETUP_PROG`、`XDP_SETUP_PROG_HW`、`BPF_OFFLOAD_MAP_ALLOC/FREE`、`XDP_SETUP_XSK_POOL` | `include/linux/netdevice.h:990` |
| `struct netdev_bpf` | `ndo_bpf` 参数:`command` + union(`flags`/`prog`/`extack`,或 `xsk.pool`/`xsk.queue_id`,或 `offmap`);7.3.9 已从旧版的 `netdev_bpf.h` 并回 `netdevice.h`(该头文件不再存在) | `include/linux/netdevice.h:1024` |
| `enum bpf_xdp_mode` / `struct bpf_xdp_entity` / `dev->xdp_state[]` | `XDP_MODE_SKB/DRV/HW`;每个模式一个 `{prog, link}` 槽,同一时刻设备上通常只有一个程序 | `include/linux/netdevice.h:1012`、`include/linux/netdevice.h:1019`、`include/linux/netdevice.h:2548` |
| `dev->xdp_prog` | generic 模式的快速指针(RCU),`__netif_receive_skb_core()` 与 `netif_elide_gro()` 直接读它 | `include/linux/netdevice.h:2221`、`include/linux/netdevice.h:2673(netif_elide_gro)` |
| `struct bpf_xdp_link` | `BPF_LINK_TYPE_XDP` 链接:`bpf_link` + `dev`(不持引用)+ `flags` | `net/core/dev.c:10389` |
| `xdp_features_t` / `NETDEV_XDP_ACT_*` | 设备能力位:`BASIC`、`REDIRECT`、`NDO_XMIT`、`XSK_ZEROCOPY`、`HW_OFFLOAD`、`RX_SG`、`NDO_XMIT_SG`;`dev->xdp_features` 经 netlink `netdev` 族导出 | `include/uapi/linux/netdev.h:30`、`include/linux/netdevice.h:2272`、`net/core/netdev-genl.c:64` |
| `struct xdp_metadata_ops` | 驱动实现的 RX 元数据 kfunc:`xmo_rx_timestamp`/`xmo_rx_hash`/`xmo_rx_vlan_tag`,对应 `bpf_xdp_metadata_rx_*()` | `include/net/xdp.h:651`、`net/core/xdp.c:903(bpf_xdp_metadata_rx_timestamp)` |
| `struct bpf_net_context` / `struct bpf_redirect_info` | **每任务**(不是每 CPU)的 BPF 网络上下文:`ri`(redirect 目标)+ `cpu_map/dev_map/xskmap` 三条 flush 链表,经 `current->bpf_net_context` 访问 | `include/linux/filter.h:863`、`include/linux/filter.h:852` |
| `struct xdp_dev_bulk_queue` / `struct bpf_dtab_netdev` / `struct bpf_dtab` | devmap:每设备每 CPU 的批量队列(`DEV_MAP_BULK_SIZE`=16 帧,`dev->xdp_bulkq`)/ map 表项(`dev`、`xdp_prog`、`val`)/ map 本体 | `kernel/bpf/devmap.c:56`、`kernel/bpf/devmap.c:66`、`kernel/bpf/devmap.c:75` |
| `struct xdp_bulk_queue` / `struct bpf_cpu_map_entry` | cpumap:每 CPU 批量队列(`CPU_MAP_BULK_SIZE`=8)/ 目标 CPU 的 kthread + `ptr_ring` + `gro_node` + `prog` | `kernel/bpf/cpumap.c:48`、`kernel/bpf/cpumap.c:61` |
| `struct xdp_sock` | AF_XDP socket:`rx`/`tx` 两条环、`dev`、`umem`、`pool`、`queue_id`、`zc`、`sg`、`state`(`XSK_READY/BOUND/UNBOUND`)、`flush_node`、`tx_list`、`map_list` | `include/net/xdp_sock.h:48` |
| `struct xdp_umem` | 用户态内存区:`addrs`(vmalloc 映射)、`size`、`headroom`、`chunk_size`、`chunks`、`npgs`、`pgs`(pin 住的页)、`users`、`zc`、`flags`、`tx_metadata_len` | `include/net/xdp_sock.h:23` |
| `struct xsk_buff_pool` / `struct xdp_buff_xsk` | UMEM 的内核侧缓冲池:`fq`/`cq`、`heads[]`、`free_list`、`free_heads[]`、`dma_pages`、`chunk_size`、`frame_len`;每个 chunk 一个 `xdp_buff_xsk`(`xdp` + `cb[XSK_PRIV_MAX=24]` + `dma` + `pool`) | `include/net/xsk_buff_pool.h:46`、`include/net/xsk_buff_pool.h:25` |
| `struct xsk_map` | XSKMAP:`xsk_map[]` 存 `struct xdp_sock __rcu *` | `include/net/xdp_sock.h:41` |
| `struct xsk_queue` / `struct xdp_ring` | 与用户态共享的环:`ring_mask`、`cached_prod/cons`、`ring`(`__vmalloc_node_range(VM_USERMAP)` 后 mmap 给用户)、`invalid_descs`/`queue_empty_descs` 统计;`xdp_ring` 把 `producer`/`consumer`/`flags` 各放一个缓存行 | `net/xdp/xsk_queue.h:42`、`net/xdp/xsk_queue.h:13` |
| `struct sockaddr_xdp` / `struct xdp_umem_reg` / `struct xdp_desc` / `struct xdp_mmap_offsets` | uAPI:bind 参数(`sxdp_ifindex`/`sxdp_queue_id`/`sxdp_flags`)/ `XDP_UMEM_REG`(`addr`、`len`、`chunk_size`、`headroom`、`flags`、`tx_metadata_len`)/ RX&TX 描述符(`addr`、`len`、`options`)/ 四条环的 mmap 偏移 | `include/uapi/linux/if_xdp.h:48`、`include/uapi/linux/if_xdp.h:84`、`include/uapi/linux/if_xdp.h:167`、`include/uapi/linux/if_xdp.h:66` |

### 2.1 `xdp_buff` 与 `xdp_frame`:同一段内存的两种视角

`xdp_buff` 只在**当前 NAPI 轮询内**有效:它通过 `rxq` 间接引用 `dev`、内存模型,`data_hard_start` 指向缓冲区起点。一旦帧要离开这个上下文(`XDP_TX` 交给驱动 TX ring、`XDP_REDIRECT` 交给 devmap/cpumap),就必须把 `rxq` 里的信息"拍平"进帧头前面的保留区,这就是 `xdp_frame`:

```text
data_hard_start
  │ 保留 sizeof(struct xdp_frame)   ← xdp_convert_buff_to_frame() 在这里写 xdp_frame
  ├─ data - metasize = data_meta    ← 元数据区,由 bpf_xdp_adjust_meta() 扩展,不得越过上面的保留区
  ├─ data                           ← 包数据起点(含 MAC 头)
  │  ...
  ├─ data_end                       ← bpf_xdp_adjust_tail() 可在 tailroom 内增减
  │  tailroom
  ├─ xdp_data_hard_end(xdp) = data_hard_start + frame_sz - SKB_DATA_ALIGN(sizeof(skb_shared_info))
  └─ skb_shared_info                ← 多缓冲时由 xdp_get_shared_info_from_buff() 借用(与 xdp_buff 的 tailroom 预留一致)
```

- **`xdp_init_buff(xdp, frame_sz, rxq)`**(`include/net/xdp.h:150`)只设 `rxq`,并在小端机器上用一次 64 位写同时初始化 `frame_sz` 与 `flags = 0`(union `frame_sz_flags_init`);**`xdp_prepare_buff(xdp, hard_start, headroom, data_len, meta_valid)`**(`include/net/xdp.h:168`)设四个指针,`meta_valid` 为假时 `data_meta = data + 1`,让 `xdp_data_meta_unsupported()`(`include/net/xdp.h:548`)为真 —— 这是"驱动不支持元数据"的约定(也可用 `xdp_set_data_meta_invalid()`)。
- **`xdp_data_hard_end()`**(`include/net/xdp.h:185`)用 `frame_sz` 推算 tailroom 边界:驱动必须像 `build_skb()` 那样在缓冲区尾部为 `skb_shared_info` 留位置,`XDP_PASS` 时 `napi_build_skb()` 才能原地构造 skb;多缓冲(`XDP_FLAGS_HAS_FRAGS`)时 `xdp_get_shared_info_from_buff()` 把这块区域当作 frags 数组用,`xdp_frags_size`/`xdp_frags_truesize`(`include/linux/skbuff.h:617`)与 `destructor_arg` 共用一个 union(见 01 篇 §2)。
- **`xdp_frame` 的 `headroom`** 是"`xdp_frame` 之后到 `data` 的距离"(= buff headroom − `sizeof(struct xdp_frame)`),`xdp_get_shared_info_from_frame()`(`include/net/xdp.h:336`)用 `data - headroom - sizeof(*frame)` 复原 `data_hard_start`。`mem_type` 取自 `rxq->mem.type`,`dev_rx` 由 cpumap 填写用于在远端 CPU 构造 skb。

### 2.2 `xdp_rxq_info` 与内存模型

`xdp_rxq_info` 的注释(`include/net/xdp.h:17`)写明它"与驱动的 RX ring 一一对应、只在 NAPI 上下文直接访问、register/unregister 是驱动的义务"。7.3.9 的接口分三层:

| 层次 | 函数 | 说明 |
| ---- | ---- | ---- |
| 队列信息 | `xdp_rxq_info_reg()`(`include/net/xdp.h:489`)→ `__xdp_rxq_info_reg()`(`net/core/xdp.c:167`)、`xdp_rxq_info_unreg()`(`net/core/xdp.c:148`)、`xdp_rxq_info_unused()`(`net/core/xdp.c:197`)、`xdp_rxq_info_is_reg()`(`net/core/xdp.c:203`) | 登记 `dev`/`queue_index`/`frag_size` 与 `reg_state`(`NEW/REGISTERED/UNREGISTERED/UNUSED`)。`xdp_rxq_info_reg()` 仍接受 `napi_id` 参数,但 `__xdp_rxq_info_reg()` **不再保存它** —— 旧版的 `xdp_rxq_info.napi` 字段已删除,直接回收所需的信息由 page_pool 的 `p.napi` 提供 |
| 队列 + 内存模型 | `xdp_rxq_info_reg_mem_model(xdp_rxq, type, allocator)`(`net/core/xdp.c:347`)、`xdp_rxq_info_unreg_mem_model()`(`net/core/xdp.c:137`) | 驱动最常用:`MEM_TYPE_PAGE_SHARED`/`PAGE_ORDER0` 传 `allocator = NULL`(不需要 id);`MEM_TYPE_PAGE_POOL` 传 pool;`MEM_TYPE_XSK_BUFF_POOL` 传 `NULL` 并随后 `xsk_pool_set_rxq_info()` |
| 仅内存模型 | `xdp_reg_mem_model()`(`net/core/xdp.c:335`)、`xdp_unreg_mem_model()`(`net/core/xdp.c:117`)、`xdp_reg_page_pool()`(`net/core/xdp.c:381`)/`xdp_unreg_page_pool()`(`net/core/xdp.c:396`)、`xdp_rxq_info_attach_page_pool()`(`net/core/xdp.c:415`)/`xdp_rxq_info_attach_mem_model()`(`include/net/xdp.h:519`) | 页池驱动新建队列 API 的"先注册池、再挂到 rxq"两步式;`attach_mem_model()` 只是 `xdp_rxq->mem = *mem` 的拷贝 |

`__xdp_reg_mem_model()`(`net/core/xdp.c:271`)负责分配 id:类型检查(`PAGE_POOL` 需要 `CONFIG_PAGE_POOL`)→ 懒初始化全局 rhashtable `mem_id_ht`(键是 `u32 mem.id`,`mem_id_rht_params` 用"直接把 id 当哈希值"的 `xdp_mem_id_hashfn`)→ `__mem_id_cyclic_get()`(`net/core/xdp.c:238`)从 IDA `mem_id_pool` 循环取 `1..0xFFFD` → 插入表项;对 `PAGE_POOL` 还调用 `page_pool_use_xdp_mem()`(`net/core/page_pool.c:1244`)给池加一份 `user_cnt` 并登记 `disconnect` 回调。于是**池先死**时 `mem_allocator_disconnect()`(`net/core/xdp.c:93`)遍历表删项、`call_rcu` 归还 id;**rxq 先死**时 `xdp_unreg_mem_model()` 调 `page_pool_destroy()` 释放 XDP 层那一份引用(驱动自己的引用还在,池不会真的销毁)。旧版用 `xdpf->mem.id` 回查 pool 的逻辑已不存在:7.3.9 的 `__xdp_return()` 直接从页里取 `pp`(`netmem_get_pp()`,`include/net/netmem.h:291`),rhashtable 主要承担生命周期与 `trace_mem_connect/disconnect`。

### 2.3 `netdev_bpf` 与 `xdp_state[]`

- `dev->xdp_state[mode]`(`struct bpf_xdp_entity`)要么存 `prog`(经 `dev_change_xdp_fd()` 挂载)要么存 `link`(经 `bpf_xdp_link_attach()` 挂载),`dev_xdp_prog()`(`net/core/dev.c:10425`)统一取"当前生效的程序",`dev_xdp_prog_count()`(`net/core/dev.c:10435`)数已占用的模式数。
- generic 模式另有 `dev->xdp_prog`(`__rcu`),由 `generic_xdp_install()`(`net/core/dev.c:6495`)维护,供收包路径 `rcu_dereference(skb->dev->xdp_prog)` 零成本读取;驱动模式则由驱动自己保存 `ndo_bpf` 传下来的 `prog`(如 igc 的 `adapter->xdp_prog`)。
- `ndo_bpf` 收到 `struct netdev_bpf`:`command = XDP_SETUP_PROG` 时读 `prog`/`flags`/`extack`(可为 `NULL` 表示卸载);`XDP_SETUP_PROG_HW` 对应硬件 offload 模式(`prog` 同样可为 `NULL` 表示卸载程序);`XDP_SETUP_XSK_POOL` 时读 `xsk.pool`/`xsk.queue_id`(`pool = NULL` 表示解除绑定)。上层驱动(如 hv_netvsc 把 XDP 透传给 VF)用 `dev_xdp_propagate()`(`net/core/dev_api.c:346`)→ `netif_xdp_propagate()`(`net/core/dev.c:10461`)直接调用下层 `ndo_bpf`,并额外拒绝 tcp-data-split/内存提供者设备。

## 3. 核心流程

### 3.1 程序加载与挂载

```text
bpf(BPF_PROG_LOAD, BPF_PROG_TYPE_XDP)        kernel/bpf/syscall.c:2871(XDP 属 net_admin 类型,需 CAP_BPF + CAP_NET_ADMIN)
 └─ bpf_check() 用 xdp_verifier_ops 校验      net/core/filter.c:11643 / kernel/bpf/verifier.c:40
挂载方式 A:rtnetlink(ip link set dev X xdpdrv|xdpgeneric|xdpoffload obj x.o sec xdp / xdp off)
 └─ do_setlink(): IFLA_XDP_FD → dev_change_xdp_fd()   net/core/rtnetlink.c:3509 → net/core/dev.c:10927
      └─ bpf_prog_get_type_dev(fd, BPF_PROG_TYPE_XDP, drv?) → dev_xdp_attach()   net/core/dev.c:10613
挂载方式 B:bpf(BPF_LINK_CREATE, BPF_LINK_TYPE_XDP)        kernel/bpf/syscall.c:5929
 └─ bpf_xdp_link_attach() → dev_xdp_attach_link()   net/core/dev.c:10859 / net/core/dev.c:10712
      └─ dev_xdp_attach(dev, extack, link, NULL, NULL, link->flags)
两者最终都走:dev_xdp_install() → dev->netdev_ops->ndo_bpf(dev, &xdp[XDP_SETUP_PROG])   net/core/dev.c:10504
卸载:dev_xdp_uninstall()(unregister 时)  net/core/dev.c:10582;bpf_xdp_link_release()  net/core/dev.c:10738
```

`dev_xdp_attach()` 的规则(每条都对应一个 `NL_SET_ERR_MSG`):link 与 prog 互斥;只能设一个模式位(`XDP_FLAGS_MODES` = `SKB|DRV|HW`,`include/uapi/linux/if_link.h:1953`),不设则按 `ndo_bpf` 是否存在选 drv/skb;同一设备上 native 与 generic 不能同时生效;`XDP_FLAGS_REPLACE` 必须配合 `IFLA_XDP_EXPECTED_FD`;上层设备(bond/vlan 之上)已有程序则拒绝;挂了 link 的槽不能被 prog 替换;`XDP_FLAGS_UPDATE_IF_NOEXIST` 时已有程序则 `-EBUSY`。`dev_xdp_install()` 还拒绝把 `BPF_XDP_DEVMAP`/`BPF_XDP_CPUMAP` 类型的程序挂到设备、把设备绑定程序挂到 generic 模式、把已 offload 的程序不带 `HW_MODE` 挂载。程序引用计数约定见 §4.3。

两点补充:XDP **不走**通用的 `bpf_prog_attach()`(`kernel/bpf/syscall.c:4639`,那是 cgroup/reuseport/flow dissector 等 `attach_type` 驱动的入口),只有上述两条路;硬件 offload 的程序在加载时用 `prog_ifindex` 绑定设备(再加 `BPF_F_XDP_DEV_BOUND_ONLY` 则只绑定不 offload,用于设备绑定的 `xdp_metadata_ops` kfunc,`include/uapi/linux/bpf.h:1314`),verifier 通过 `bpf_prog_offload_verifier_prep()`/`bpf_prog_offload_verify_insn()`/`bpf_prog_offload_finalize()`(`kernel/bpf/offload.c:310`/`:326`/`:342`)让驱动的 `ndo_bpf(XDP_SETUP_PROG_HW)` 路径参与指令校验与翻译,挂载时 `dev_xdp_install()` 以 `XDP_SETUP_PROG_HW` 下发;被 offload 的程序必须带 `XDP_FLAGS_HW_MODE` 挂载(`bpf_prog_is_offloaded()` 检查);HW 模式与 drv/skb 模式可以并存(`dev_xdp_install()` 的互斥检查只在 drv 与 skb 之间),此时挂载/替换不带模式位会因"ambiguous"被拒。

### 3.2 驱动模式:`ndo_bpf` 契约与 NAPI 轮询约定

以 igc 为例(`drivers/net/ethernet/intel/igc/igc_main.c`):

1. **队列建立时**注册 rxq 信息:`igc_setup_rx_resources()` 调 `xdp_rxq_info_reg(&rx_ring->xdp_rxq, ndev, index, napi_id)`(`drivers/net/ethernet/intel/igc/igc_main.c:551`);每次配置 ring 时 `igc_configure_rx_ring()` 先 `xdp_rxq_info_unreg_mem_model()`,再按是否有 `xsk_pool` 选择 `MEM_TYPE_XSK_BUFF_POOL` + `xsk_pool_set_rxq_info()` 或 `MEM_TYPE_PAGE_SHARED`(`drivers/net/ethernet/intel/igc/igc_main.c:642`)。核心层在 `netif_alloc_rx_queues()` 里也为每个 `netdev_rx_queue.xdp_rxq` 做一次注册(`net/core/dev.c:11370`),这是 generic 模式的 `rxq` 来源。
2. **`ndo_bpf`**:`igc_bpf()`(`drivers/net/ethernet/intel/igc/igc_main.c:6856`)把 `XDP_SETUP_PROG` 派给 `igc_xdp_set_prog()`(`drivers/net/ethernet/intel/igc/igc_xdp.c:10`),`XDP_SETUP_XSK_POOL` 派给 `igc_xdp_setup_pool()`(`drivers/net/ethernet/intel/igc/igc_xdp.c:159`)。`igc_xdp_set_prog()` 在"从无到有/从有到无"时停收发 ring、`napi_disable()`,`xchg(&adapter->xdp_prog, prog)` 后 `bpf_prog_put(old)`,最后 `xdp_features_set_redirect_target(dev, true)`/`xdp_features_clear_redirect_target(dev)`(`net/core/xdp.c:1032`/`net/core/xdp.c:1049`)增删 `NETDEV_XDP_ACT_NDO_XMIT|NDO_XMIT_SG`。关键约束是**切换期间不能有任何 poll 在跑**,因为 poll 用 `READ_ONCE(adapter->xdp_prog)` 取程序并假定它在本轮内有效。
3. **poll 循环**(`igc_clean_rx_irq()`,`drivers/net/ethernet/intel/igc/igc_main.c:2602`):对每个首帧 `xdp_init_buff()` + `xdp_prepare_buff()`(`data_hard_start = pktbuf - XDP_PACKET_HEADROOM`,`igc_rx_offset()` 在 XDP 启用时返回 256),`__igc_xdp_run_prog()`(`drivers/net/ethernet/intel/igc/igc_main.c:2511`)调用 `bpf_prog_run_xdp()` 并把五类动作映射为驱动内部状态;循环结束 `igc_finalize_xdp()`(`drivers/net/ethernet/intel/igc/igc_main.c:2569`)对 `XDP_TX` 敲 doorbell、对 `XDP_REDIRECT` 调 `xdp_do_flush()`。
4. **上下文约定**:`bpf_prog_run_xdp()`(`include/net/xdp.h:694`)的注释点明 —— 驱动 XDP 钩子运行在**单个 NAPI 轮询周期**内、处于 `local_bh_disable()` 之下,这同时提供了 RCU 读侧保护(map 表项的 `rcu_dereference_check(..., rcu_read_lock_bh_held())`)与 per-CPU 访问安全。因此 `xdp_do_flush()` 必须在 `napi_complete_done()` **之前**调用(`net/core/filter.c:4592` 的 DOC 注释);`CONFIG_DEBUG_NET && CONFIG_BPF_SYSCALL` 下 `__napi_poll()` 调用 `xdp_do_check_flushed()`(`net/core/dev.c:7915`、`net/core/filter.c:4642`)兜底并 `WARN_ONCE`。
5. **`ndo_xdp_xmit(dev, n, frames, flags)`**(`include/linux/netdevice.h:1691`):发送 `n` 个 `xdp_frame`,返回实际发送数,**未发送的由调用者**用 `xdp_return_frame_rx_napi()` 释放;`flags` 只允许 `XDP_XMIT_FLUSH`(`include/net/xdp.h:51`)表示"请敲 doorbell"。`dev_map` 入队前用 `dev->xdp_features & NETDEV_XDP_ACT_NDO_XMIT(_SG)` 判断目标是否可收(`__xdp_enqueue()`,`kernel/bpf/devmap.c:495`)。`ndo_xdp_get_xmit_slave()`(`include/linux/netdevice.h:1694`)供 bond 选择出口 slave(§3.6)。

### 3.3 generic 模式:在 skb 上模拟 `xdp_buff`

挂载时 `generic_xdp_install()`(`net/core/dev.c:6495`)`rcu_assign_pointer(dev->xdp_prog, new)`,第一个程序挂上时 `static_branch_inc(&generic_xdp_needed_key)`、`netif_disable_lro()`、`dev_disable_gro_hw()`(`net/core/dev.c:1878`)—— 因为 generic XDP 看到的必须是完整 L2 帧,LRO/GRO_HW 合并出来的大包会破坏这个前提。`netif_elide_gro()`(`include/linux/netdevice.h:2673`)同时让 `dev_gro_receive()` 对挂了 generic XDP 的设备**直接跳过 GRO**(`dev->xdp_prog` 非空)。

收包路径:`__netif_receive_skb_core()` 在 `skb_iif`/`processed` 之后、剥 VLAN 之前检查 `generic_xdp_needed_key`(`net/core/dev.c:6145`),`migrate_disable()` 后调用 `do_xdp_generic(rcu_dereference(skb->dev->xdp_prog), &skb)`(`net/core/dev.c:5789`):

1. `bpf_net_ctx_set(&__bpf_net_ctx)` 建立 per-task 上下文(redirect 需要)。
2. `netif_receive_generic_xdp()`(`net/core/dev.c:5709`):被 `act_mirred` 重注入的包(`skb_is_redirected()`)直接 `XDP_PASS`;`__skb_push(mac_len)` 让 `data` 指向 MAC 头;若 skb 被 clone、非线性或 headroom 不足 `XDP_PACKET_HEADROOM`(256,`include/uapi/linux/bpf.h:6644`),`netif_skb_check_for_xdp()`(`net/core/dev.c:5684`)先用 `skb_cow_data_for_xdp()`(`net/core/skbuff.c:1019`,仅当程序 `xdp_has_frags`)处理,再 `pskb_expand_head()` + `skb_linearize()`;失败按 `XDP_DROP`。
3. `bpf_prog_run_generic_xdp()`(`net/core/dev.c:5577`,§4.4):`frame_sz = skb->head 到 skb->end + shinfo`,rxq 取自 `netif_get_rxqueue(skb)->xdp_rxq`,`xdp_prepare_buff(..., skb_headroom - mac_len, skb_headlen + mac_len, true)`,非线性时借用 `skb_shinfo` 并置 `HAS_FRAGS`;运行后把 `data`/`data_end`/`data_meta` 的变化同步回 skb。
4. 非 `XDP_PASS` 的结果:`XDP_REDIRECT` → `xdp_do_generic_redirect()`(`net/core/filter.c:4874`);`XDP_TX` → `generic_xdp_tx()`(`net/core/dev.c:5764`,`netdev_core_pick_tx()` + `HARD_TX_LOCK` + `netdev_start_xmit()`,绕过 qdisc 与 tap);其余 `kfree_skb()` 并对 `XDP_ABORTED`/非法值 `trace_xdp_exception()`。`__netif_receive_skb_core()` 收到 `XDP_DROP` 后 `goto out` 记 `NET_RX_DROP`。

### 3.4 五类动作

| 返回值 | 驱动模式 | generic 模式 | 帧最终归属 |
| ------ | -------- | ----------- | --------- |
| `XDP_ABORTED`(0) | `trace_xdp_exception()` 后按 DROP 处理;非法返回值先 `bpf_warn_invalid_xdp_action()`(`net/core/filter.c:9693`) | 同左 | 释放 |
| `XDP_DROP`(1) | `xdp_return_buff()`(`net/core/xdp.c:549`)立即把缓冲区还给 page_pool/页片段/UMEM,**不分配 skb** | `kfree_skb()` | 释放 |
| `XDP_PASS`(2) | 驱动原地构造 skb:`xdp_build_skb_from_buff()`(`net/core/xdp.c:633`)或 igc 的 `igc_build_skb()`;然后 `napi_gro_receive()` | 同步指针差值与 `skb_metadata_set()`,回到 `__netif_receive_skb_core()` | 协议栈 |
| `XDP_TX`(3) | `xdp_convert_buff_to_frame()` 后写驱动 TX ring(igc)或 `ndo_xdp_xmit()` | `generic_xdp_tx()` | 驱动发送 |
| `XDP_REDIRECT`(4) | `xdp_do_redirect()` 入批量队列,poll 末尾 `xdp_do_flush()` | `xdp_do_generic_redirect()` | dev_map / cpu_map / xsk_map |

7.3.9 的 verifier **不**检查 XDP 程序的返回值范围(`kernel/bpf/verifier.c:17692(return_retval_range)` 没有为 `BPF_PROG_TYPE_XDP` 设定区间,旧版的 `tnum_range(0, XDP_REDIRECT)` 已删除),非法值全靠运行时 `bpf_warn_invalid_xdp_action()` 报警并按 DROP 处理。

### 3.5 head / tail / meta 调整与数据访问

| helper | 实现 | 约束 |
| ------ | ---- | ---- |
| `bpf_xdp_adjust_head(xdp, offset)` | `net/core/filter.c:4260` | 新 `data` 不得低于 `data_hard_start + sizeof(xdp_frame) + metalen`(给 `xdp_frame` 留位置),不得高于 `data_end - ETH_HLEN`;有元数据时 `memmove` 元数据区 |
| `bpf_xdp_adjust_tail(xdp, offset)` | `net/core/filter.c:4528` | 线性区:新 `data_end` ≤ `xdp_data_hard_end()`(给 shinfo 留位置)且 ≥ `data + ETH_HLEN`,增长时 `memset` 清零;多缓冲:负值走 `bpf_xdp_frags_shrink_tail()`(`:4499`)从最后一个 frag 往回缩,正值走 `bpf_xdp_frags_increase_tail()`(`:4432`),要求 `rxq->frag_size` 已登记 |
| `bpf_xdp_adjust_meta(xdp, offset)` | `net/core/filter.c:4564` | 驱动不支持(`xdp_data_meta_unsupported()`)返回 `-ENOTSUPP`;`data_meta` 不得越过 `xdp_frame` 保留区、不得超过 `data`;长度须 4 字节对齐且 ≤ `skb_shared_info.meta_len` 的类型上限(`xdp_metalen_invalid()`,`include/net/xdp.h:553`) |
| `bpf_xdp_load_bytes()` / `bpf_xdp_store_bytes()` | `net/core/filter.c:4367` / `:4399` | 经 `bpf_xdp_pointer()`(`:4335`)定位:落在线性区直接 `memmove`,跨 frag 走 `bpf_xdp_copy_buf()`(`:4288`)逐段拷贝 |
| `bpf_xdp_get_buff_len()` | `net/core/filter.c:4233` | `xdp_get_buff_len()` 线性长度 + `xdp_frags_size` |
| `bpf_xdp_fib_lookup()` / `bpf_xdp_check_mtu()` | `net/core/filter.c:6771` / `:6923` | 转发前查 FIB 邻居(配合 `bpf_fib_lookup` 返回的 nexthop 改写以太头)与检查 MTU |

可用 helper 的全集由 `xdp_func_proto()`(`net/core/filter.c:8893`)决定:除上表外还有 `perf_event_output`、`redirect`/`redirect_map`、`get_smp_processor_id`、`csum_diff`、`sk_lookup_tcp/udp`、`skc_lookup_tcp`、`sk_release`、`tcp_check_syncookie`/`tcp_gen_syncookie` 及 syncookie 原语。上下文字段的访问规则在 `xdp_is_valid_access()`(`net/core/filter.c:9648`):`data`/`data_meta`/`data_end` 分别标记为 `PTR_TO_PACKET`/`PTR_TO_PACKET_META`/`PTR_TO_PACKET_END`,由 verifier 做边界检查;`egress_ifindex` 只对 `BPF_XDP_DEVMAP` 程序开放;只有被卸载的程序才允许写 `rx_queue_index`。

**RX 元数据 kfunc**:`bpf_xdp_metadata_rx_timestamp()`/`_rx_hash()`/`_rx_vlan_tag()`(`net/core/xdp.c:903`/`:925`/`:958`)默认返回 `-EOPNOTSUPP`,真正的实现由驱动通过 `bpf_verifier_ops` 的设备绑定 kfunc 机制覆盖 —— 驱动实现 `net_device.xdp_metadata_ops` 并在加载时用 `register_btf_kfunc_id_set(BPF_PROG_TYPE_XDP, ...)`(`net/core/xdp.c:993(xdp_metadata_init)`)登记;能力位 `NETDEV_XDP_RX_METADATA_*` 经 netlink 导出,详见 `Documentation/networking/xdp-rx-metadata.rst`。

### 3.6 XDP_REDIRECT:三步曲与批量刷新

`net/core/filter.c:4592` 的 DOC 把 REDIRECT 拆成三步:

**第 1 步 —— 程序内记目标**:`bpf_xdp_redirect(ifindex, flags)`(`net/core/filter.c:4912`)要求 `bpf_net_ctx_get()` 非空且 `flags == 0`,把 `tgt_index = ifindex`、`map_id = INT_MAX`(永远不会是真实 map id 的哨兵)、`map_type = UNSPEC` 写进 `bpf_redirect_info`;`bpf_xdp_redirect_map(map, key, flags)`(`:4938`)转调 `map->ops->map_redirect`,devmap/cpumap/xskmap 都汇入 `__bpf_xdp_redirect_map()`(`include/linux/filter.h:1871`):`lookup_elem()` 失败时按 `flags & action_mask` 返回(默认 `XDP_PASS`),成功时记 `tgt_value`/`tgt_index`/`map_id`/`map_type`,`BPF_F_BROADCAST` 时额外记 `ri->map` 与 `ri->flags`。**多次调用以最后一次为准**;helper 的返回值就是 `XDP_REDIRECT`,程序通常把它原样 `return` 给驱动。

**第 2 步 —— 驱动调用 `xdp_do_redirect(dev, xdp, prog)`**(`net/core/filter.c:4788`):`XSKMAP` 走 `__xdp_do_redirect_xsk()`(`:4693`)直接 `__xsk_map_redirect()`(帧留在 UMEM,不能转成 `xdp_frame`);其他类型先 `xdp_convert_buff_to_frame()`,再进 `__xdp_do_redirect_frame()`(`:4718`):`DEVMAP/DEVMAP_HASH` → `dev_map_enqueue()`/`dev_map_enqueue_multi()`(`kernel/bpf/devmap.c:553`/`:627`);`CPUMAP` → `cpu_map_enqueue()`(`kernel/bpf/cpumap.c:810`);`UNSPEC + map_id == INT_MAX` → `dev_get_by_index_rcu()` 后 `dev_xdp_enqueue()`(`kernel/bpf/devmap.c:547`)。已经自己转好 frame 的驱动可用 `xdp_do_redirect_frame()`(`:4802`)。所有分支都 `trace_xdp_redirect_map()` 或 `_err`。

**第 3 步 —— `xdp_do_flush()`**(`net/core/filter.c:4627`):从当前 `bpf_net_context` 取出用过的 flush 链表(`bpf_net_ctx_get_all_used_flush_lists()`),依次 `__dev_flush()`(devmap)、`__cpu_map_flush()`(cpumap)、`__xsk_map_flush()`(xskmap)。

```text
bpf_net_context(每任务,net_rx_action()/busy_poll/do_xdp_generic/cpu_map/test_run 入口设置)
 ├─ ri: tgt_value / tgt_index / map / map_id / map_type / flags / nh / kern_flags(BPF_RI_F_*_INIT 位)
 ├─ dev_map_flush_list ──> 每个用过的 xdp_dev_bulk_queue(dev->xdp_bulkq[cpu])──> __dev_flush():bq_xmit_all(XDP_XMIT_FLUSH)──> ndo_xdp_xmit()
 ├─ cpu_map_flush_list ──> 每个用过的 xdp_bulk_queue(rcpu->bulkq[cpu])──> __cpu_map_flush():bq_flush_to_queue()──> rcpu->queue(ptr_ring)──> 唤醒 kthread
 └─ xskmap_map_flush_list ──> 每个收到帧的 xdp_sock ──> __xsk_map_flush():xsk_flush():发布 rx producer、释放 fq、唤醒读者
```

- **devmap**:`bq_enqueue()`(`kernel/bpf/devmap.c:464`)在 `local_lock_nested_bh(&dev->xdp_bulkq->bq_lock)` 下把 frame 追加到本 CPU 的 `xdp_dev_bulk_queue`,满了先 `bq_xmit_all(bq, 0)`;队列为空时记录 `dev_rx`/`xdp_prog` 并挂到 flush 链表 —— 因为同一 CPU 同一 NAPI 实例的 `dev_rx` 相同,批量才有意义。`bq_xmit_all()`(`:379`)先对每帧 `prefetch`,若表项带 `BPF_XDP_DEVMAP` 程序则 `dev_map_bpf_prog_run()`(`:336`)用 `xdp_convert_frame_to_buff()` 还原成 `xdp_buff`(`rxq` 用栈上的临时 `xdp_rxq_info`,`dev` 为 `dev_rx`)再跑一次(只允许 `XDP_PASS`,其余动作丢弃),最后 `ndo_xdp_xmit(dev, to_send, q, flags)`。`xdp_bulkq` 在设备注册时(`NETDEV_REGISTER`)由 `dev_map_notification()`(`kernel/bpf/devmap.c:1144`)为每个实现了 `ndo_xdp_xmit` 的设备分配,`free_netdev()` 释放。`BPF_F_BROADCAST` 多播时除最后一个目标外都 `xdpf_clone()`(`include/net/xdp.h:390`)复制到新页,带 frags 的帧不支持克隆。
- **cpumap**:`bq_enqueue()`(`kernel/bpf/cpumap.c:780`)把 frame 放进目标 CPU 的每 CPU 批量队列(注释强调**必须先入队**:驱动可能基于页引用计数做回收,frame 在 poll 结束前不能被远端 CPU 碰);`__cpu_map_flush()`(`:843`)→ `bq_flush_to_queue()`(`:738`)在 `producer_lock` 下 `__ptr_ring_produce()` 并 `dev_hold(xdpf->dev_rx)`,然后 `wake_up_process(rcpu->kthread)`。kthread `cpu_map_kthread_run()`(`:303`)每批最多 `CPUMAP_BATCH`=8 个,`napi_skb_cache_get_bulk()` 取 skb 头后 `__xdp_build_skb_from_frame(xdpf, skb, xdpf->dev_rx)` 构造 skb(7.3.9 已无 `cpu_map_build_skb()`,改为直接调用核心函数),可选地运行 `BPF_XDP_CPUMAP` 程序(`cpu_map_bpf_prog_run_xdp()`,`:193`,允许再次 REDIRECT;期间 `xdp_set_return_frame_no_direct()` 禁止 page_pool 直接回收,因为不在页的 home NAPI 上),再 `gro_receive_skb()` 进入协议栈。generic 路径 `cpu_map_generic_redirect()`(`:820`)用指针最低位区分 skb 与 frame,直接 `ptr_ring_produce`。
- **bond 上的 `XDP_TX`**:`bpf_prog_run_xdp()` 发现接收设备是 bond slave 且静态键 `bpf_master_redirect_enabled_key` 打开(bond 挂了 native XDP 时 `static_branch_inc`,`drivers/net/bonding/bond_main.c:5745`)时调用 `xdp_master_redirect()`(`net/core/filter.c:4669`):`ndo_xdp_get_xmit_slave()` 选出的 slave 若不是接收设备,则改写成"按 ifindex 重定向"(`ri->map_id = INT_MAX`)并返回 `XDP_REDIRECT`,否则保持 `XDP_TX`。

### 3.7 `xdp_buff` / `xdp_frame` / skb 的互转

| 方向 | 函数 | 要点 |
| ---- | ---- | ---- |
| `xdp_buff` → skb(`XDP_PASS`) | `xdp_build_skb_from_buff()`(`net/core/xdp.c:633`) | `napi_build_skb(data_hard_start, frame_sz)`、`skb_reserve()`、`__skb_put()`、`skb_metadata_set(metalen)`、`MEM_TYPE_PAGE_POOL` 时 `skb_mark_for_recycle()`、`skb_record_rx_queue(rxq->queue_index)`、多缓冲 `xdp_update_skb_frags_info()`、`eth_type_trans(skb, rxq->dev)` |
| XSK `xdp_buff` → skb | `xdp_build_skb_from_zc()`(`net/core/xdp.c:739`) | UMEM 内存属于用户态,必须**拷贝**:头拷到 `system_page_pool` 分配的页,每个 frag 各拷一页(`xdp_copy_frags_from_zc()`,`:687`),成功后 `xsk_buff_free(xdp)` 归还 chunk |
| `xdp_buff` → `xdp_frame` | `xdp_convert_buff_to_frame()`(`include/net/xdp.h:435`)→ `xdp_update_frame_from_buff()`(`include/net/xdp.h:405`)| 非 XSK 在 headroom 写 `xdp_frame`;XSK 走 `xdp_convert_zc_to_xdp_frame()`(`net/core/xdp.c:576`)拷到 `dev_alloc_page()` 新页(`MEM_TYPE_PAGE_ORDER0`),超过 `SKB_WITH_OVERHEAD(PAGE_SIZE)` 返回 `NULL` |
| `xdp_frame` → skb | `xdp_build_skb_from_frame()`(`net/core/xdp.c:849`)→ `__xdp_build_skb_from_frame()`(`net/core/xdp.c:794`) | `kmem_cache_alloc(net_hotdata.skbuff_cache)` 取头、`build_skb_around()`、`skb_metadata_set(metasize)`、frags、`eth_type_trans(skb, dev)`、`xdp_scrub_frame()`(`include/net/xdp.h:351`)清掉内核指针让 skb 复用这块 headroom;cpumap kthread 自己有 skb 缓存,直接调 `__` 版本 |
| `xdp_frame` → `xdp_buff` | `xdp_convert_frame_to_buff()`(`include/net/xdp.h:393`) | devmap/cpumap/test_run 二次运行程序前还原指针与 `flags` |
| skb → `xdp_buff` | `bpf_prog_run_generic_xdp()`(`net/core/dev.c:5577`) | generic 模式与 devmap/cpumap 的 skb 路径共用;frame_sz 由 skb head 推算 |
| 释放 | `xdp_return_buff()`(`net/core/xdp.c:549`)、`xdp_return_frame()`(`:464`)、`xdp_return_frame_rx_napi()`(`:481`)、`xdp_return_frame_bulk()`(`:510`)/`xdp_flush_frame_bulk()`(`include/net/xdp.h:461`)、`xdp_return_frag()`(`:543`) | 都汇入 `__xdp_return()`(`net/core/xdp.c:433`):`PAGE_POOL` → `page_pool_put_full_netmem(..., napi_direct)`(`rx_napi` 版 `napi_direct = true`,可直接回 NAPI 缓存);`PAGE_SHARED` → `page_frag_free()`;`PAGE_ORDER0` → `put_page()`;`XSK_BUFF_POOL` → `xsk_buff_free(xdp)`(只能从 `xdp_buff` 释放,所以 `xdp_frame` 永远不是 XSK 类型)。批量版只对 `PAGE_POOL` 帧累积 16 个后 `page_pool_put_netmem_bulk()` |

旧接口 `xdp_update_skb_shared_info()` 与 `xdp_buff_to_frame()` 在 7.3.9 已不存在:前者被拆成 `xdp_update_skb_frags_info()`(`include/net/xdp.h:358`,只填 `nr_frags`/`len`/`data_len`/`truesize`/`pfmemalloc`/`unreadable`,并清 `destructor_arg`)+ 上述 build 函数;后者改名为 `xdp_convert_buff_to_frame()`。

### 3.8 AF_XDP:socket、UMEM 与四条环

**生命周期**(`net/xdp/xsk.c`):`socket(AF_XDP, SOCK_RAW, 0)` → `xsk_create()`(`:2188`,要求 `CAP_NET_RAW`,`state = XSK_READY`,`SOCK_RCU_FREE`)→ `setsockopt(SOL_XDP)`(`xsk_setsockopt()`,`:1805`):`XDP_RX_RING`/`XDP_TX_RING` 建 `rx`/`tx` 环(`xsk_init_queue()` → `xskq_create()`,`net/xdp/xsk_queue.c:34`),`XDP_UMEM_REG` 用 `xdp_umem_create()`(`net/xdp/xdp_umem.c:243`)注册 UMEM,`XDP_UMEM_FILL_RING`/`XDP_UMEM_COMPLETION_RING` 暂存在 `fq_tmp`/`cq_tmp`,`XDP_MAX_TX_SKB_BUDGET` 调 `max_tx_budget` → `bind()`(`xsk_bind()`,`:1607`)→ `mmap()`(`xsk_mmap()`,`:2076`)用 `remap_vmalloc_range()` 把四条环映射到用户态。

| 环 | 生产者 | 消费者 | 内容 | 内核侧 |
| -- | ------ | ------ | ---- | ------ |
| RX(`XDP_PGOFF_RX_RING`) | 内核(XDP 程序 `bpf_redirect_map(&xsks_map, ...)` 或 copy 模式) | 用户 | `struct xdp_desc{addr, len, options}` | `xs->rx`,`xskq_prod_reserve_desc()`(`net/xdp/xsk_queue.h:490`)→ `xskq_prod_submit()`(`:506`) |
| TX(`XDP_PGOFF_TX_RING`) | 用户 | 内核(驱动 ZC 或 `__xsk_generic_xmit()`) | `xdp_desc` | `xs->tx`,`xskq_cons_peek_desc()`(`:375`)→ `xskq_cons_release()`(`:388`) |
| Fill(`XDP_UMEM_PGOFF_FILL_RING`) | 用户 | 内核 | `u64` UMEM 地址(用户交出的空缓冲) | `pool->fq`,`xskq_cons_peek_addr_unchecked()`(`:368`) |
| Completion(`XDP_UMEM_PGOFF_COMPLETION_RING`) | 内核 | 用户 | `u64` 地址(TX 完成或被内核丢弃的缓冲) | `pool->cq`,`xskq_prod_reserve_addr()`(`:445`) |

**UMEM**:`xdp_umem_reg()`(`net/xdp/xdp_umem.c:150`)校验 `chunk_size`(2K–4K,非 unaligned 须 2 的幂)、地址页对齐、`headroom` 上限等,`xdp_umem_account_pages()`(`:121`)按 `RLIMIT_MEMLOCK` 记账,`xdp_umem_pin_pages()`(`:94`)用 `pin_user_pages(FOLL_WRITE|FOLL_LONGTERM)` 钉住,`xdp_umem_addr_map()` 用 vmalloc 建立内核映射 `umem->addrs`。`struct xsk_buff_pool` 由 `xp_create_and_assign_umem()`(`net/xdp/xsk_buff_pool.c:58`)创建:每个 chunk 一个 `xdp_buff_xsk`,`xdp.frame_sz = chunk_size - headroom`,`data_hard_start = addrs + addr + headroom`;接管 `fq_tmp`/`cq_tmp` 为 `pool->fq`/`pool->cq`。

**绑定**:`xsk_bind()` 在 `rtnl_lock` + `netdev_lock_ops` 下,非共享 UMEM 时 `xp_assign_dev()`(`net/xdp/xsk_buff_pool.c:164`):`xsk_reg_pool_at_qid()`(`net/xdp/xsk.c:165`)把 pool 同时挂到 `dev->_rx[qid].pool` 与 `_tx[qid].pool`(设备 RX/TX 队列数可能不同);`XDP_COPY` 到此为止;否则要求 `xdp_features` 含全部 `NETDEV_XDP_ACT_XSK`(`BASIC|REDIRECT|XSK_ZEROCOPY`),MTU 能装进 `frame_size * segs`(`xdp_zc_max_segs`),然后 `ndo_bpf(dev, {XDP_SETUP_XSK_POOL, pool, qid})` 让驱动 DMA 映射(`xsk_pool_dma_map()` → `xp_dma_map()`,`:501`,多个 pool 共享 `xsk_dma_map`)并切换到零拷贝 ring;驱动返回失败且未强制 ZC 时回退到 copy 模式。共享 UMEM(`XDP_SHARED_UMEM`)时同设备同队列直接 `xp_get_pool(umem_xs->pool)`,否则 `xp_assign_dev_shared()`(`:281`)。成功后 `smp_wmb(); state = XSK_BOUND`,并用 `rxq->napi->napi_id` 做 `__sk_mark_napi_id_once()` 供忙轮询。

**收包(内核 → 用户)**:XDP 程序用 `XSKMAP` 把帧送给 socket:`xsk_map_update_elem()`(`net/xdp/xskmap.c:161`)的 value 是 AF_XDP socket 的 fd。REDIRECT 路径 `__xsk_map_redirect()`(`net/xdp/xsk.c:497`)→ `xsk_rcv()`(`:477`):`xsk_rcv_check()`(`:439`)校验已绑定、`xdp->rxq` 的 dev/queue 与 socket 匹配(兼容队列租借)、超长帧要求 `xs->sg`;`rxq->mem.type == MEM_TYPE_XSK_BUFF_POOL` 时 `xsk_rcv_zc()`(`:219`)—— 帧本身就在 UMEM 里,**零拷贝**只是 `xp_get_handle()` 算出 UMEM 地址写进 RX 环(`__xsk_rcv_zc()`,`:191`),多缓冲时每个 frag 一个描述符并置 `XDP_PKT_CONTD`,然后 `xp_release()` 把 `xdp_buff_xsk` 放回 `free_list`;否则 `__xsk_rcv()`(`:296`)从 fill 环取 chunk 并 `memcpy`(copy 模式)。`xdp_do_flush()` → `__xsk_map_flush()`(`:514`)对每个 socket `xsk_flush()`(`:454`):`xskq_prod_submit()` 发布 producer、`__xskq_cons_release()` 释放已消费的 fill 项、`sock_def_readable()` 唤醒读者。用户 `recvmsg()`(`xsk_recvmsg()`,`:1425`)只是读环,不搬数据;`XDP_STATISTICS` 的 `rx_dropped`/`rx_ring_full` 等由 `xsk_getsockopt()`(`:1948`)返回。

**发包(用户 → 内核)**:用户填 TX 环后 `sendto()` → `xsk_sendmsg()`(`:1388`):若 `pool->cached_need_wakeup & XDP_WAKEUP_TX`,ZC 模式调 `ndo_xsk_wakeup(dev, qid, XDP_WAKEUP_TX)`(`xsk_wakeup()`,`:776`)让驱动调度 NAPI,驱动 poll 用 `xsk_tx_peek_release_desc_batch()`(`:732`)或 `xsk_tx_peek_desc()`(`:558`,每 socket 每轮最多 `MAX_PER_SOCKET_BUDGET`=32 个描述符,防饿死)取描述符、`xsk_buff_raw_get_ctx()` 取 DMA 地址与元数据、取描述符时就用 `xskq_prod_reserve_addr()` 在 completion 环**预留**该地址(环满即停,这是 ZC TX 的背压),发送完成后 `xsk_tx_completed()`(`:524`)发布 producer、`xsk_tx_release()`(`:547`)释放 TX 环并唤醒写者;copy 模式由 `__xsk_generic_xmit()`(`:1202`)在 `sendmsg()`/`poll()` 上下文自己构造 skb:`xsk_build_skb()`(`:1096`)用 `sock_alloc_send_skb()` 分配 skb 并从 UMEM 拷入描述符数据(设备带 `IFF_TX_SKB_NO_LINEAR` 时改走 `xsk_build_skb_zerocopy()`,把 UMEM 页作为 frag 挂上去),先在 completion 环**预留**位置(这是 TX 方向的背压),`__dev_direct_xmit()` 直发,完成由 `xsk_destruct_skb()`(`:915`)回调写 completion。`xsk_poll()`(`:1436`)在 `cached_need_wakeup` 时触发 `ndo_xsk_wakeup()` 或 `xsk_generic_xmit()`。

**环的内存序**(`net/xdp/xsk_queue.h:71` 注释):生产者 `LOAD consumer (A) → STORE data → STORE.release producer (B)`,消费者 `LOAD.acquire producer (C) → LOAD data → STORE.release consumer (D)`,(A)(D)、(B)(C)配对;`cached_prod/cached_cons` 是各自的本地缓存,只在 `xskq_cons_get_entries()`/`xskq_prod_submit()` 时与共享环同步,减少 cache line 争用。

### 3.9 `bpf_prog_test_run_xdp()`

`BPF_PROG_TEST_RUN` 对 XDP 程序的处理在 `net/bpf/test_run.c:1339`:拒绝 `BPF_XDP_DEVMAP`/`CPUMAP` 类型与设备绑定程序;`BPF_F_TEST_XDP_LIVE_FRAMES` 时走 `bpf_test_run_xdp_live()`(`:360`)—— 用 page_pool 分配帧、`xdp_test_run_batch()`(`:273`)在 `local_bh_disable()` + `bpf_net_ctx_set()` 下批量运行,把 `XDP_TX` 改写成"重定向回同一 ifindex",真的调用 `xdp_do_redirect_frame()`/`xdp_do_flush()` 让帧经 `ndo_xdp_xmit()` 发出或 `xdp_recv_frames()` 收回;否则 `bpf_test_run()`(`:388`)直接对 `bpf_ctx_init()` 分配的 `xdp_md` 上下文运行(`xdp_convert_md_to_buff()`/`xdp_convert_buff_to_md()` 在 `xdp_md` 与 `xdp_buff` 之间换算,`rxq` 借用 loopback 设备第 0 个队列的 `xdp_rxq`),数据超过一页时追加 frags。`repeat > 1` 时 `bpf_prog_change_xdp()`(`net/core/filter.c:12314`)把程序挂到 XDP 专用 BPF dispatcher 上,让 JIT 代码直接跳转。

### 3.10 socket 过滤器:`sk_filter_trim_cap()`

`SO_ATTACH_FILTER`/`SO_ATTACH_BPF` 附加的 `BPF_PROG_TYPE_SOCKET_FILTER` 程序在 `__sk_receive_skb()`/`__sock_queue_rcv_skb()` 之前由 `sk_filter_trim_cap()`(`net/core/filter.c:137`)运行:先过 cgroup ingress 钩子(`BPF_CGROUP_RUN_PROG_INET_INGRESS`)与 `security_sock_rcv_skb()`,再 `bpf_prog_run_save_cb(filter->prog, skb)`:verifier 允许 socket 过滤器写 `__sk_buff.cb[]`(`sk_filter_is_valid_access()` 只放行 `cb[0..4]`),但程序对 `cb` 的写入不应泄漏给调用者 —— `__bpf_prog_run_save_cb()`(`include/linux/filter.h:1053`)在 `prog->cb_access` 置位时先保存、清零,运行完再恢复,程序拿到的只是一块用完即弃的临时空间;tc/lwt 等"`cb` 归 BPF 所有"的类型则直接用 `bpf_prog_run_clear_cb()`(`include/linux/filter.h:1085`)清零不恢复。返回值是要保留的字节数,`pskb_trim(skb, max(cap, pkt_len))`,返回 0 则丢包(`SKB_DROP_REASON_SOCKET_FILTER`)。verifier 入口 `sk_filter_verifier_ops`(`net/core/filter.c:11619`),helper 集合 `sk_filter_func_proto()`(`:8682`)。更多细节见 [04-net-socket.md](./04-net-socket.md) §3。

### 3.11 BPF 网络钩子总览

| 程序类型 | 上下文(用户/内核) | 触发点(本文核实) | 能力 | 详见 |
| -------- | ----------------- | ----------------- | ---- | ---- |
| `BPF_PROG_TYPE_XDP` | `xdp_md` / `xdp_buff` | 驱动 poll(§3.2)或 `do_xdp_generic()`(§3.3);cpumap/devmap 二次运行;`ndo_xdp_xmit` 前的 DEVMAP 程序 | 读写裸帧、五类动作、redirect、AF_XDP | 本文 |
| `BPF_PROG_TYPE_SOCKET_FILTER` | `__sk_buff` / `sk_buff` | `sk_filter_trim_cap()`(§3.10)、reuseport 选择(`sk_reuseport`) | 只读包、裁剪、丢弃 | [04](./04-net-socket.md) |
| `BPF_PROG_TYPE_SCHED_CLS` / `SCHED_ACT` | `__sk_buff` / `sk_buff` | `cls_bpf_classify()`(`net/sched/cls_bpf.c:81`)、`tcf_bpf_act()`(`net/sched/act_bpf.c:35`);tcx 链 `sch_handle_ingress/egress()` | 读写包、改 mark/priority、redirect、encap | [12](./12-net-sched.md) |
| `BPF_PROG_TYPE_CGROUP_SKB` | `__sk_buff` / `sk_buff` | `BPF_CGROUP_RUN_PROG_INET_INGRESS()`(`net/core/filter.c:152`,在 socket 过滤器之前)/ `INET_EGRESS()`(`net/ipv4/ip_output.c:321`) | 读包、改 `mark`/`priority`,返回 0 丢弃 / 1 放行 | [ebpf/08](../ebpf/08-ebpf-cgroup-lsm.md) |
| `BPF_PROG_TYPE_SOCK_OPS` | `bpf_sock_ops` / `bpf_sock_ops_kern` | TCP 事件回调 `BPF_CGROUP_RUN_PROG_SOCK_OPS_SK()`(如 `net/ipv4/tcp_output.c:521`) | 观察/调节 TCP 参数、sockmap 管理 | [09](./09-net-tcp.md) |
| `BPF_PROG_TYPE_SK_LOOKUP` | `bpf_sk_lookup` / `bpf_sk_lookup_kern` | `bpf_sk_lookup_run_v4/v6()`(`include/linux/filter.h:1795`),由 `__inet_lookup_listener()`/UDP 查找调用 | 选择监听 socket | [09](./09-net-tcp.md)、[11](./11-net-udp.md) |
| `BPF_PROG_TYPE_SK_SKB` / `SK_MSG` | `__sk_buff` / `sk_msg` | sockmap/skmsg:`sock_map_redirect()`、`sk_psock` 收发路径(`net/core/sock_map.c`、`net/core/skmsg.c`) | 四层转发、加速 | `Documentation/bpf/map_sockmap.rst` |
| `BPF_PROG_TYPE_FLOW_DISSECTOR` | `__sk_buff` / `bpf_flow_dissector` | `bpf_flow_dissect()`(`net/core/filter.c:1004`)← `__skb_flow_dissect()`(`net/core/flow_dissector.c:1164`) | 自定义流解析(RPS/GRO/hash) | `Documentation/bpf/prog_flow_dissector.rst` |
| `BPF_PROG_TYPE_LWT_IN/OUT/XMIT/SEG6LOCAL` | `__sk_buff` / `sk_buff` | `bpf_input()`/`bpf_output()`/`bpf_xmit()`(`net/core/lwt_bpf.c:150`/`:188`/`:319`),由 lwtunnel 在 IP 输入/输出调用 | 封装/解封装、重路由 | 源码 `net/core/lwt_bpf.c`(本文不展开) |
| `BPF_PROG_TYPE_NETFILTER` | `bpf_nf_ctx` / `nf_hook_state` | `nf_hook_run_bpf()`(`net/netfilter/nf_bpf_link.c:11`),`bpf_nf_link_attach()`(`:210`) | 在 netfilter 钩子点上丢包/改包 | [13](./13-net-netfilter.md) |
| `bpf_sk_storage` | — | `bpf_sk_storage_get()` 等(`net/core/bpf_sk_storage.c`),随 socket 生命周期 | 每 socket 键值存储 | `Documentation/bpf/map_sk_storage.rst` |

通用执行原语:`__bpf_prog_run()`(`include/linux/filter.h:756`,经 `BPF_DISPATCHER_FUNC(type)` 可直接尾跳到同类型程序,绕过 retpoline)、`bpf_prog_run()`(`:784`)、`bpf_prog_run_pin_on_cpu()`(`:797`,可抢占上下文用 `migrate_disable()` 钉住 CPU)、`bpf_prog_run_array()`(`include/linux/bpf.h:2653`,cgroup/tracing 多程序链)。7.3.9 **没有** `BPF_PROG_RUN` 宏,旧文档里的 `BPF_PROG_RUN(prog, ctx)` 对应今天的 `bpf_prog_run(prog, ctx)`。 eBPF 侧的整体架构、verifier、map、运行时与各钩子的接入机制见 [ebpf/00-ebpf-overview.md](../ebpf/00-ebpf-overview.md)(网络钩子的 verifier/ctx 转换细节见 [ebpf/07-ebpf-network.md](../ebpf/07-ebpf-network.md))。

## 4. 关键代码走读

### 4.1 `xdp_update_frame_from_buff()`:把 `rxq` 信息拍平进帧头

`include/net/xdp.h:405(xdp_update_frame_from_buff)`

```c
int xdp_update_frame_from_buff(const struct xdp_buff *xdp,
			       struct xdp_frame *xdp_frame)
{
	int metasize, headroom;

	/* Assure headroom is available for storing info */
	headroom = xdp->data - xdp->data_hard_start;
	metasize = xdp->data - xdp->data_meta;
	metasize = metasize > 0 ? metasize : 0;
	if (unlikely((headroom - metasize) < sizeof(*xdp_frame)))
		return -ENOSPC;

	/* Catch if driver didn't reserve tailroom for skb_shared_info */
	if (unlikely(xdp->data_end > xdp_data_hard_end(xdp)))
		return -ENOSPC;

	xdp_frame->data = xdp->data;
	xdp_frame->len  = xdp->data_end - xdp->data;
	xdp_frame->headroom = headroom - sizeof(*xdp_frame);
	xdp_frame->metasize = metasize;
	xdp_frame->frame_sz = xdp->frame_sz;
	xdp_frame->flags = xdp->flags;

	return 0;
}
```

- 两个"防御性检查"对应两类驱动 bug:程序调用了 `bpf_xdp_adjust_head()` 把 `data` 推到保留区(§3.5 的下界就是为此设的);驱动没有为 `skb_shared_info` 预留 tailroom。两者都让帧无法安全转换,返回 `-ENOSPC` 后 `xdp_convert_buff_to_frame()` 返回 `NULL`,驱动按丢弃处理。
- `headroom - sizeof(*xdp_frame)`:`xdp_frame` 本身放在 `data_hard_start` 处,所以 skb 构造时要跳过它。`mem_type` 不在这里填,由调用者 `xdp_convert_buff_to_frame()` 从 `xdp->rxq->mem.type` 抄过来 —— 这是 `rxq` 信息"生命周期只到 NAPI 结束"的唯一遗留。

### 4.2 `__xdp_reg_mem_model()`:id 的分配与生命周期挂钩

`net/core/xdp.c:271(__xdp_reg_mem_model)`

```c
	if (!__is_supported_mem_type(type))
		return ERR_PTR(-EOPNOTSUPP);

	mem->type = type;

	if (!allocator) {
		if (type == MEM_TYPE_PAGE_POOL)
			return ERR_PTR(-EINVAL); /* Setup time check page_pool req */
		return NULL;
	}

	/* Delay init of rhashtable to save memory if feature isn't used */
	if (!mem_id_init) {
		mutex_lock(&mem_id_lock);
		ret = __mem_id_init_hash_table();
		mutex_unlock(&mem_id_lock);
		if (ret < 0)
			return ERR_PTR(ret);
	}

	xdp_alloc = kzalloc_obj(*xdp_alloc, gfp);
	if (!xdp_alloc)
		return ERR_PTR(-ENOMEM);

	mutex_lock(&mem_id_lock);
	id = __mem_id_cyclic_get(gfp);
	/* ... */
	mem->id = id;
	xdp_alloc->mem = *mem;
	xdp_alloc->allocator = allocator;

	/* Insert allocator into ID lookup table */
	ptr = rhashtable_insert_slow(mem_id_ht, &id, &xdp_alloc->node);
	/* ... */
	if (type == MEM_TYPE_PAGE_POOL)
		page_pool_use_xdp_mem(allocator, mem_allocator_disconnect, mem);

	mutex_unlock(&mem_id_lock);

	return xdp_alloc;
```

- `allocator == NULL` 是合法的:`PAGE_SHARED`(页片段分配器)与 `PAGE_ORDER0`(整页)没有需要登记的对象,`mem->id` 保持 0,`xdp_unreg_mem_model()` 看到 `id == 0` 直接返回。只有 page_pool(以及手工注册的 XSK pool)才占用 IDA 名额。
- rhashtable 懒初始化 + `mem_id_lock`:注册只在控制路径发生,不必为从未用过 page_pool 的系统分配表。`__mem_id_cyclic_get()` 从上次的位置继续分配,短期重复使用同一 id 也能被 RCU 宽限期隔开。
- `page_pool_use_xdp_mem()` 把"XDP 层"作为池的一个用户登记进来,池真正销毁时 `__page_pool_destroy()`(`net/core/page_pool.c:1135`)先调 `pool->disconnect`,由 `mem_allocator_disconnect()` 清理表项 —— 这就是 `mem_type == PAGE_POOL` 的帧在远端 CPU 释放时不需要任何查找的原因:页自己带着 `pp` 指针。

### 4.3 `dev_xdp_install()`:引用计数与驱动契约

`net/core/dev.c:10504(dev_xdp_install)`(节选)

```c
	memset(&xdp, 0, sizeof(xdp));
	xdp.command = mode == XDP_MODE_HW ? XDP_SETUP_PROG_HW : XDP_SETUP_PROG;
	xdp.extack = extack;
	xdp.flags = flags;
	xdp.prog = prog;

	/* Drivers assume refcnt is already incremented (i.e, prog pointer is
	 * "moved" into driver), so they don't increment it on their own, but
	 * they do decrement refcnt when program is detached or replaced.
	 * Given net_device also owns link/prog, we need to bump refcnt here
	 * to prevent drivers from underflowing it.
	 */
	if (prog)
		bpf_prog_inc(prog);
	err = bpf_op(dev, &xdp);
	if (err) {
		if (prog)
			bpf_prog_put(prog);
		return err;
	}

	if (mode != XDP_MODE_HW)
		bpf_prog_change_xdp(dev_xdp_prog(dev, mode), prog);
```

- 驱动契约写在注释里:`ndo_bpf` 把 `prog` 当作"所有权已转移",替换/卸载时自己 `bpf_prog_put(old)`(igc 的 `igc_xdp_set_prog()` 正是这样)。核心层为了同时保留 `xdp_state[]` 里的那份引用,先 `bpf_prog_inc()` 再下发;失败则放回。
- `bpf_prog_change_xdp(old, new)` 维护 XDP 专用的 BPF dispatcher(`DEFINE_BPF_DISPATCHER(xdp)`,`net/core/filter.c:12312`),让 cpumap/devmap 上 tail-call 风格的 `bpf_prog_run_xdp()` 可以直接跳到新程序。
- 函数前半段(§3.1 列出的各种 `NL_SET_ERR_MSG`)在调用驱动之前就把不合法的组合挡住,驱动只需处理"停 ring、换程序、重启"。

### 4.4 `bpf_prog_run_generic_xdp()`:在 skb 上构造 `xdp_buff` 并回写

`net/core/dev.c:5577(bpf_prog_run_generic_xdp)`(节选)

```c
	mac_len = skb->data - skb_mac_header(skb);
	hard_start = skb->data - skb_headroom(skb);

	/* SKB "head" area always have tailroom for skb_shared_info */
	frame_sz = (void *)skb_end_pointer(skb) - hard_start;
	frame_sz += SKB_DATA_ALIGN(sizeof(struct skb_shared_info));

	rxqueue = netif_get_rxqueue(skb);
	xdp_init_buff(xdp, frame_sz, &rxqueue->xdp_rxq);
	xdp_prepare_buff(xdp, hard_start, skb_headroom(skb) - mac_len,
			 skb_headlen(skb) + mac_len, true);
	if (skb_is_nonlinear(skb)) {
		skb_shinfo(skb)->xdp_frags_size = skb->data_len;
		xdp_buff_set_frags_flag(xdp);
	} else {
		xdp_buff_clear_frags_flag(xdp);
	}

	orig_data_end = xdp->data_end;
	orig_data = xdp->data;
	/* ... 记录原 eth 头的 h_proto / 目的 MAC 类型 ... */
	act = bpf_prog_run_xdp(xdp_prog, xdp);

	/* check if bpf_xdp_adjust_head was used */
	off = xdp->data - orig_data;
	if (off) {
		if (off > 0)
			__skb_pull(skb, off);
		else if (off < 0)
			__skb_push(skb, -off);
		skb->mac_header += off;
		skb_reset_network_header(skb);
	}

	/* check if bpf_xdp_adjust_tail was used */
	off = xdp->data_end - orig_data_end;
	if (off != 0) {
		skb_set_tail_pointer(skb, xdp->data_end - xdp->data);
		skb->len += off; /* positive on grow, negative on shrink */
	}
```

- `frame_sz` 包含 `skb_shared_info`,这样 `xdp_data_hard_end()` 恰好落在 `skb->end`,与驱动模式语义一致;`data_len = skb_headlen + mac_len` 只覆盖线性区,非线性部分借用 `skb_shinfo` 的 `frags[]`(把 `data_len` 记到 `xdp_frags_size`)。
- 回写时用**差值**而不是绝对指针:`__skb_pull`/`__skb_push` 会同步 `skb->len`;`mac_header += off` 让 `eth_type_trans()` 以新 MAC 头为准(随后若 `h_proto` 或目的 MAC 类型变了,会 `__skb_push(ETH_HLEN)` 重新跑一遍 `eth_type_trans()`)。
- 返回 `XDP_REDIRECT`/`XDP_TX` 时 `__skb_push(skb, mac_len)` 把 MAC 头放回去,因为 `xdp_do_generic_redirect()`/`generic_xdp_tx()` 需要完整 L2 帧。此函数也被 devmap 的 skb 路径(`dev_map_bpf_prog_run_skb()`)和 cpumap 的 `cpu_map_bpf_prog_run_skb()` 复用。

### 4.5 `bpf_xdp_adjust_head()` / `bpf_xdp_adjust_tail()`:边界的三方约束

`net/core/filter.c:4260`(`BPF_CALL_2` 形式定义的 `bpf_xdp_adjust_head`)

```c
BPF_CALL_2(bpf_xdp_adjust_head, struct xdp_buff *, xdp, int, offset)
{
	void *xdp_frame_end = xdp->data_hard_start + sizeof(struct xdp_frame);
	unsigned long metalen = xdp_get_metalen(xdp);
	void *data_start = xdp_frame_end + metalen;
	void *data = xdp->data + offset;

	if (unlikely(data < data_start ||
		     data > xdp->data_end - ETH_HLEN))
		return -EINVAL;

	if (metalen)
		memmove(xdp->data_meta + offset,
			xdp->data_meta, metalen);
	xdp->data_meta += offset;
	xdp->data = data;

	return 0;
}
```

- 下界 `data_hard_start + sizeof(xdp_frame) + metalen`:向前扩 headroom(封装)时不能吃掉 `xdp_frame` 保留区,也不能吃掉元数据区;上界至少留一个以太头,保证后续 `XDP_PASS` 时 `eth_type_trans()` 有东西可读。
- 元数据随 `data` 一起平移(`memmove`),所以 `bpf_xdp_adjust_meta()` 扩出来的区域始终紧贴 `data` 之前,`skb_metadata_set()` 时语义不变。

`net/core/filter.c:4528`(`BPF_CALL_2` 形式定义的 `bpf_xdp_adjust_tail`,线性区分支)

```c
BPF_CALL_2(bpf_xdp_adjust_tail, struct xdp_buff *, xdp, int, offset)
{
	void *data_hard_end = xdp_data_hard_end(xdp); /* use xdp->frame_sz */
	void *data_end = xdp->data_end + offset;

	if (unlikely(xdp_buff_has_frags(xdp))) { /* non-linear xdp buff */
		if (offset < 0)
			return bpf_xdp_frags_shrink_tail(xdp, -offset);

		return bpf_xdp_frags_increase_tail(xdp, offset);
	}

	/* Notice that xdp_data_hard_end have reserved some tailroom */
	if (unlikely(data_end > data_hard_end))
		return -EINVAL;

	if (unlikely(data_end < xdp->data + ETH_HLEN))
		return -EINVAL;

	/* Clear memory area on grow, can contain uninit kernel memory */
	if (offset > 0)
		memset(xdp->data_end, 0, offset);

	xdp->data_end = data_end;

	return 0;
}
```

- 增长的上界是 `xdp_data_hard_end()`,即"驱动声明的 `frame_sz` 减去 shinfo 对齐空间",而不是真正的缓冲区末尾 —— 程序增长后的帧在 `XDP_PASS` 时仍能原地 `build_skb()`。
- 增长时 `memset` 清零:新暴露的区域可能是未初始化的内核内存,不清零会把内核数据泄漏给用户态抓包或对端。
- 多缓冲时,增长只能加在最后一个 frag 的 tailroom 里(需要驱动登记 `rxq->frag_size`),收缩从最后一个 frag 开始逐个释放(整块 frag 被缩完就 `__xdp_return()`),缩到 `nr_frags == 0` 时清 `HAS_FRAGS` 标志。

### 4.6 `__xdp_do_redirect_frame()`:按 map 类型分发

`net/core/filter.c:4718(__xdp_do_redirect_frame)`(节选)

```c
	enum bpf_map_type map_type = ri->map_type;
	void *fwd = ri->tgt_value;
	u32 map_id = ri->map_id;
	u32 flags = ri->flags;

	ri->map_id = 0; /* Valid map id idr range: [1,INT_MAX[ */
	ri->flags = 0;
	ri->map_type = BPF_MAP_TYPE_UNSPEC;

	if (unlikely(!xdpf)) {
		err = -EOVERFLOW;
		goto err;
	}

	switch (map_type) {
	case BPF_MAP_TYPE_DEVMAP:
	case BPF_MAP_TYPE_DEVMAP_HASH:
		if (unlikely(flags & BPF_F_BROADCAST)) {
			map = READ_ONCE(ri->map);
			/* ... map 为空则 err = -ENOENT,否则 WRITE_ONCE(ri->map, NULL) ... */
			err = dev_map_enqueue_multi(xdpf, dev, map,
						    flags & BPF_F_EXCLUDE_INGRESS);
		} else {
			err = dev_map_enqueue(fwd, xdpf, dev);
		}
		break;
	case BPF_MAP_TYPE_CPUMAP:
		err = cpu_map_enqueue(fwd, xdpf, dev);
		break;
	case BPF_MAP_TYPE_UNSPEC:
		if (map_id == INT_MAX) {
			fwd = dev_get_by_index_rcu(dev_net(dev), ri->tgt_index);
			/* ... */
			err = dev_xdp_enqueue(fwd, xdpf, dev);
			break;
		}
		fallthrough;
	default:
		err = -EBADRQC;
	}
```

- 一进入就把 `ri` 复位:同一 NAPI 实例里每个包只应消费一次 redirect 信息,程序若调了 helper 却返回 `XDP_PASS`,下一个包不会误用旧目标。
- `ri->map` 只在 `BPF_F_BROADCAST` 时持有 map 指针,取出后立即 `WRITE_ONCE(ri->map, NULL)`:代码注释说明该指针在 map 被 `dev_map_free()` 拆除时会被清掉,取出即清是为了不让 `bpf_net_context` 长期持有 map 指针。
- `map_id == INT_MAX` 是 `bpf_xdp_redirect()` 用 ifindex 重定向的哨兵(真实 map id 在 `[1, INT_MAX)`),此时 `fwd` 才是 `tgt_index` 而非 map 表项。

### 4.7 `bq_enqueue()`(devmap):每设备每 CPU 批量队列

`kernel/bpf/devmap.c:464(bq_enqueue)`

```c
	struct xdp_dev_bulk_queue *bq;

	local_lock_nested_bh(&dev->xdp_bulkq->bq_lock);
	bq = this_cpu_ptr(dev->xdp_bulkq);

	if (unlikely(bq->count == DEV_MAP_BULK_SIZE))
		bq_xmit_all(bq, 0);

	/* Ingress dev_rx will be the same for all xdp_frame's in
	 * bulk_queue, because bq stored per-CPU and must be flushed
	 * from net_device drivers NAPI func end.
	 *
	 * Do the same with xdp_prog and flush_list since these fields
	 * are only ever modified together.
	 */
	if (!bq->dev_rx) {
		struct list_head *flush_list = bpf_net_ctx_get_dev_flush_list();

		bq->dev_rx = dev_rx;
		bq->xdp_prog = xdp_prog;
		list_add(&bq->flush_node, flush_list);
	}

	bq->q[bq->count++] = xdpf;

	local_unlock_nested_bh(&dev->xdp_bulkq->bq_lock);
```

- 批量的两个收益:每 16 帧一次 `ndo_xdp_xmit`(减少锁与 doorbell),并且 `__dev_flush()` 时所有帧的 `dev_rx`、`xdp_prog` 一样,`dev_map_bpf_prog_run()` 只需构造一次 `xdp_txq_info`/`xdp_rxq_info`。
- `local_lock_nested_bh`:RT 内核下 per-CPU 访问需要 `local_lock`;非 RT 下为空操作。外层已有 `local_bh_disable()`(NAPI),所以用 `_nested_bh` 变体。
- 第一个入队的 bq 才挂 flush 链表,`xdp_do_flush()` 只遍历用过的队列;`bq->dev_rx` 同时充当"已挂链表"的标记。

### 4.8 `xdp_build_skb_from_buff()`:`XDP_PASS` 的零拷贝构造

`net/core/xdp.c:633(xdp_build_skb_from_buff)`(节选)

```c
	if (unlikely(xdp_buff_has_frags(xdp))) {
		sinfo = xdp_get_shared_info_from_buff(xdp);
		nr_frags = sinfo->nr_frags;
	}

	skb = napi_build_skb(xdp->data_hard_start, xdp->frame_sz);
	if (unlikely(!skb))
		return NULL;

	skb_reserve(skb, xdp->data - xdp->data_hard_start);
	__skb_put(skb, xdp->data_end - xdp->data);

	metalen = xdp->data - xdp->data_meta;
	if (metalen > 0)
		skb_metadata_set(skb, metalen);

	if (rxq->mem.type == MEM_TYPE_PAGE_POOL)
		skb_mark_for_recycle(skb);

	skb_record_rx_queue(skb, rxq->queue_index);

	if (unlikely(nr_frags)) {
		u32 tsize;

		tsize = sinfo->xdp_frags_truesize ? : nr_frags * xdp->frame_sz;
		xdp_update_skb_frags_info(skb, nr_frags, sinfo->xdp_frags_size,
					  tsize, xdp_buff_get_skb_flags(xdp));
	}

	skb->protocol = eth_type_trans(skb, rxq->dev);
```

- 这正是驱动模式比 generic 模式快的原因之一:skb 头来自 NAPI 缓存,数据区原地不动,`skb_reserve()` 把 `data` 对齐到 XDP 程序留下的位置(程序用 `adjust_head` 剥掉外层头后,协议栈直接看到内层)。
- `skb_mark_for_recycle()` 只对 `MEM_TYPE_PAGE_POOL` 做,让 skb 释放时走 `napi_pp_put_page()` 回池(01 篇);`skb_record_rx_queue()` 把 XDP 的 `queue_index` 记成 skb 的接收队列,RFS/aRFS 才能继续工作。
- `xdp_frags_truesize` 为 0 时(驱动没有逐 frag 记账)按整帧估算,这是 GRO/TSQ 记账的兜底。

### 4.9 `xsk_rcv()` / `__xsk_rcv_zc()`:零拷贝收包的核心

`net/xdp/xsk.c:477(xsk_rcv)` 与 `net/xdp/xsk.c:191(__xsk_rcv_zc)`

```c
static int xsk_rcv(struct xdp_sock *xs, struct xdp_buff *xdp)
{
	u32 len = xdp_get_buff_len(xdp);
	int err;

	err = xsk_rcv_check(xs, xdp, len);
	if (err)
		return err;

	if (xdp->rxq->mem.type == MEM_TYPE_XSK_BUFF_POOL) {
		len = xdp->data_end - xdp->data;
		return xsk_rcv_zc(xs, xdp, len);
	}

	err = __xsk_rcv(xs, xdp, len);
	if (!err)
		xdp_return_buff(xdp);
	return err;
}

static int __xsk_rcv_zc(struct xdp_sock *xs, struct xdp_buff_xsk *xskb, u32 len,
			u32 flags)
{
	u64 addr;
	int err;

	addr = xp_get_handle(xskb, xskb->pool);
	err = xskq_prod_reserve_desc(xs->rx, addr, len, flags);
	if (err) {
		xs->rx_queue_full++;
		return err;
	}

	xp_release(xskb);
	return 0;
}
```

- `rxq->mem.type` 是零拷贝与 copy 模式的分水岭:驱动在 `xdp_rxq_info_reg_mem_model()` 时登记了 `MEM_TYPE_XSK_BUFF_POOL`,并且只有在该队列绑定了 ZC pool 时才这样登记(§3.2 第 1 点)。
- 零拷贝的"零"体现在 `__xsk_rcv_zc()`:**没有任何数据拷贝**,只是算出 UMEM 偏移(`xp_get_handle()` 对 unaligned 模式把 chunk 内偏移编码进地址高位)写进 RX 环;`xp_release()` 把 `xdp_buff_xsk` 放回 `free_list` 只是让内核下次 `xsk_buff_alloc()` 时能复用这个描述符,**UMEM chunk 本身从此归用户所有**,直到用户把它重新放进 fill 环。
- RX 环满时 `rx_queue_full++` 并返回错误,驱动随后 `xdp_return_buff()` → `xsk_buff_free()` 回收;非 ZC 路径成功后也要 `xdp_return_buff()` 归还来源缓冲区(page_pool 页或 copy 自的帧)。

### 4.10 `xp_assign_dev()`:把 pool 交给驱动

`net/xdp/xsk_buff_pool.c:164(xp_assign_dev)`(节选)

```c
	force_zc = flags & XDP_ZEROCOPY;
	force_copy = flags & XDP_COPY;

	if (force_zc && force_copy)
		return -EINVAL;
	/* ... */
	if (xsk_get_pool_from_qid(netdev, queue_id))
		return -EBUSY;

	pool->netdev = netdev;
	pool->queue_id = queue_id;
	err = xsk_reg_pool_at_qid(netdev, pool, queue_id);
	if (err)
		return err;
	/* ... */
	if (force_copy)
		/* For copy-mode, we are done. */
		return 0;

	if ((netdev->xdp_features & NETDEV_XDP_ACT_XSK) != NETDEV_XDP_ACT_XSK) {
		err = -EOPNOTSUPP;
		goto err_unreg_pool;
	}
	/* ... MTU / segs / mp 检查 ... */
	bpf.command = XDP_SETUP_XSK_POOL;
	bpf.xsk.pool = pool;
	bpf.xsk.queue_id = queue_id;

	err = netdev->netdev_ops->ndo_bpf(netdev, &bpf);
	if (err)
		goto err_unreg_pool;

	if (!pool->dma_pages) {
		WARN(1, "Driver did not DMA map zero-copy buffers");
		err = -EINVAL;
		goto err_unreg_xsk;
	}
	pool->umem->zc = true;
	pool->xdp_zc_max_segs = netdev->xdp_zc_max_segs;
	return 0;
```

- 队列独占:同一 `queue_id` 只能绑一个 pool(共享 UMEM 的多个 socket 共用同一个 pool)。pool 同时记在 `_rx`/`_tx` 队列上,驱动用 `xsk_get_pool_from_qid()`(`net/xdp/xsk.c:111`)从任一侧取回。
- 未指定 `XDP_ZEROCOPY` 时,任何一步失败都 `err = 0` 回退到 copy 模式(`err_unreg_pool` 处的 `if (!force_zc)`),只有显式要求 ZC 才向用户报错。
- 驱动契约:成功返回时必须完成 DMA 映射(调用 `xsk_pool_dma_map()`),核心层用 `pool->dma_pages` 是否建立来检查;igc 在 `igc_xdp_enable_pool()` 中映射后停/启 ring 并 `igc_xsk_wakeup()` 让驱动开始从 fill 环取缓冲。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_NET` | 网络栈;XDP 核心随之编译 | `include/net/xdp.h` 中 `bpf_xdp_metadata_kfunc_id()` 等的 `#ifdef CONFIG_NET` 桩 |
| `CONFIG_BPF` / `CONFIG_BPF_SYSCALL` | BPF 基础 / `bpf(2)` 系统调用;`BPF_SYSCALL` 是 `XDP_SOCKETS` 的依赖 | `kernel/bpf/Kconfig:4`、`:27`;`xdp_do_flush()` 在无 `BPF_SYSCALL` 时没有 map 可刷 |
| `CONFIG_BPF_JIT` / `CONFIG_BPF_JIT_DEFAULT_ON` / `CONFIG_BPF_JIT_ALWAYS_ON` | JIT 编译 XDP 程序;默认开 / 强制开 | `kernel/bpf/Kconfig:42`/`:69`/`:58`;`bpf_jit_enable` 初值 |
| `CONFIG_BPF_UNPRIV_DEFAULT_OFF` | 非特权用户默认不能加载 BPF(`kernel.unprivileged_bpf_disabled=2`) | `kernel/bpf/Kconfig:73`;加载 XDP 程序总是需要 `CAP_BPF`(或 `CAP_SYS_ADMIN`)加 `CAP_NET_ADMIN`(`kernel/bpf/syscall.c:3006`–`:3011`) |
| `CONFIG_XDP_SOCKETS` | AF_XDP(`net/xdp/{xsk,xdp_umem,xsk_queue,xskmap,xsk_buff_pool}.o`),默认 n | `net/xdp/Kconfig:2`;关闭时 `xsk_*`/`__xsk_map_*` 变为内联桩,`xdp_do_flush()` 不再刷 xskmap 链表 |
| `CONFIG_XDP_SOCKETS_DIAG` | `ss --xdp` 用的 sock_diag(`AF_XDP`) | `net/xdp/Kconfig:10`、`net/xdp/xsk_diag.c:198` |
| `CONFIG_PAGE_POOL` | `MEM_TYPE_PAGE_POOL` 可用;`xdp_build_skb_from_zc()` 依赖 `system_page_pool` | `net/Kconfig:490`;`__is_supported_mem_type()` |
| `CONFIG_DEBUG_NET` | 与 `BPF_SYSCALL` 一起使能 `xdp_do_check_flushed()` | `net/Kconfig.debug:21`、`net/core/filter.c:4641` |
| `CONFIG_NET_CLS_BPF` / `CONFIG_NET_ACT_BPF` | `SCHED_CLS`/`SCHED_ACT` 程序类型 | `net/sched/Kconfig:562`/`:841`,见 [12](./12-net-sched.md) |
| `CONFIG_CGROUP_BPF` | `CGROUP_SKB`/`SOCK_OPS` 等 cgroup 钩子 | `init/Kconfig:1369` |
| `CONFIG_LWTUNNEL_BPF` / `CONFIG_NET_SOCK_MSG` / `CONFIG_BPF_STREAM_PARSER` | `LWT_*` / `SK_SKB`+`SK_MSG` / `BPF_STREAM_PARSER` 程序类型 | `net/Kconfig:452`/`:478`/`:360` |
| `CONFIG_NETFILTER_BPF_LINK` | `BPF_PROG_TYPE_NETFILTER` | `net/netfilter/Kconfig:33`,见 [13](./13-net-netfilter.md) |

| sysctl / 用户态接口 | 默认值 | 影响点 |
| ------------------- | ------ | ------ |
| `net.core.bpf_jit_enable` | `CONFIG_BPF_JIT_DEFAULT_ON` | 0 解释执行、1 JIT、2 JIT 并打印指令(仅调试) | 
| `net.core.bpf_jit_harden` / `bpf_jit_kallsyms` | 0 / 0 | JIT 常量盲化 / JIT 地址对 `/proc/kallsyms` 与 perf 可见,`net/core/sysctl_net_core.c:491-516` |
| `kernel.unprivileged_bpf_disabled` | 由 `CONFIG_BPF_UNPRIV_DEFAULT_OFF` 决定 | 非特权 BPF 总开关(简述) |
| `ip link set dev eth0 xdpdrv obj x.o sec xdp` | — | native 模式;`xdpgeneric` 为 generic,`xdpoffload` 为 HW;`ip link set dev eth0 xdp off` 卸载;对应 `IFLA_XDP_FD`/`IFLA_XDP_FLAGS`(`XDP_FLAGS_DRV_MODE` 等)→ `dev_change_xdp_fd()` |
| `bpftool prog load x.o /sys/fs/bpf/x type xdp` + `bpftool net attach xdp name x dev eth0 mode drv` | — | 用 `BPF_LINK_CREATE` 挂载(`BPF_LINK_TYPE_XDP`),`bpftool net dev` 列出各设备三种模式的程序;`bpftool prog run` 触发 `bpf_prog_test_run_xdp()` |
| `ip link show` / `yt -j d` 的 `xdp` 属性 | — | `rtnl_xdp_fill()`(`net/core/rtnetlink.c:1822`)报告 `IFLA_XDP_ATTACHED` 模式与 `IFLA_XDP_{SKB,DRV,HW}_PROG_ID`;generic netlink `netdev` 族报告 `xdp-features`/`xdp-zc-max-segs`/`xdp-rx-metadata-features`(`net/core/netdev-genl.c:64`,`Documentation/netlink/specs/netdev.yaml`) |
| tracepoint(`include/trace/events/xdp.h`) | — | `xdp_exception`(`:29`,`XDP_ABORTED`/非法动作)、`xdp_redirect`/`xdp_redirect_err`/`xdp_redirect_map`/`_err`、`xdp_bulk_tx`、`xdp_devmap_xmit`(发送/丢弃数)、`xdp_cpumap_enqueue`/`xdp_cpumap_kthread`、`mem_connect`/`mem_disconnect`、`bpf_xdp_link_attach_failed`;用 `bpftool prog tracelog` 或 perfetto 观察 |

7.3.9 **没有** `/proc/net/xdp_*` 节点(`net/core/net-procfs.c` 只导出 `dev`/`softnet_stat`/`ptype`),也没有 XDP 相关 sysfs 文件;设备能力与挂载状态的唯一查询途径是 netlink(rtnetlink `IFLA_XDP` 与 generic netlink `netdev` 族)。

## 6. 与其他模块的交互

- **sk_buff / page_pool / netmem**:`xdp_buff` 的 `frame_sz`/tailroom 约定与 `build_skb()` 一致;`MEM_TYPE_PAGE_POOL` 的回收走 `page_pool_put_full_netmem()`/`page_pool_put_netmem_bulk()`;frags 用 `netmem_ref`,`XDP_FLAGS_FRAGS_UNREADABLE` 对应 `net_iov`;`xdp_build_skb_from_zc()` 用 `system_page_pool`。见 [01-net-skbuff.md](./01-net-skbuff.md)。
- **net_device / NAPI / 收发路径**:`netdev_rx_queue.xdp_rxq` 的注册、`ndo_bpf`/`ndo_xdp_xmit`/`ndo_xsk_wakeup` 的注册关系见 [02-net-device.md](./02-net-device.md);generic XDP 在 `__netif_receive_skb_core()` 中的位置、`net_rx_action()` 设置 `bpf_net_context`、`__dev_direct_xmit()` 被 `generic_xdp_tx()`/AF_XDP copy 模式复用见 [03-net-tx-rx.md](./03-net-tx-rx.md)。
- **socket 层**:`sk_filter_trim_cap()`、`SO_ATTACH_FILTER`/`SO_ATTACH_BPF`、`sk_reuseport`、`sk_bpf_storage` 见 [04-net-socket.md](./04-net-socket.md);AF_XDP 的 `xsk_proto_ops` 复用 `sock_init_data()`/`sock_def_readable()`/`sk_busy_loop` 等通用设施。
- **netlink**:`IFLA_XDP` 的 `do_setlink()` 处理与 `rtnl_xdp_fill()` 见 [05-net-netlink.md](./05-net-netlink.md)。
- **IP / 路由 / 邻居**:`bpf_xdp_fib_lookup()` 复用 `bpf_fib_lookup()` 的 FIB/邻居查找(改写以太头后用 `XDP_TX`/`bpf_xdp_redirect()` 转发),见 [06-net-ip.md](./06-net-ip.md)、[07-net-route.md](./07-net-route.md)、[08-net-neighbour.md](./08-net-neighbour.md)。
- **TCP / UDP**:`SOCK_OPS`、`SK_LOOKUP`、`tcp_check_syncookie` 系列 helper(XDP synproxy)与 TCP/UDP 的查找路径见 [09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md)。
- **tc / netfilter**:`SCHED_CLS`/`SCHED_ACT`、tcx 链、`NETFILTER` 程序类型见 [12-net-sched.md](./12-net-sched.md)、[13-net-netfilter.md](./13-net-netfilter.md);它们都排在 generic XDP 之后。
- **bonding**:`xdp_master_redirect()` 与 `ndo_xdp_get_xmit_slave()`(`drivers/net/bonding/bond_main.c`)。
- **BPF 核心**:verifier(`xdp_verifier_ops`、`xdp_is_valid_access()`、`xdp_convert_ctx_access()`)、`bpf(2)` 的 `BPF_PROG_LOAD`/`BPF_LINK_CREATE`/`BPF_PROG_TEST_RUN`、JIT 与 dispatcher、map 对象管理(`kernel/bpf/`)只在本文提及;系统调用入口见 [10-syscall.md](../syscall/10-syscall.md)。
- **同步原语**:`bpf_net_context` 的 per-task 设计替代了旧版的 per-CPU `bpf_redirect_info` 与 flush 链表:运行者在栈上分配 `struct bpf_net_context` 并挂到 `current->bpf_net_context`(`bpf_net_ctx_set()` 发现已被设置时返回 `NULL`),每个运行实例一份;**推测**其动机是同一 CPU 上交错运行的另一段 BPF(cpumap kthread、`BPF_PROG_TEST_RUN`、tc/lwt 与 XDP 同处一个软中断)会覆盖 per-CPU 状态。per-CPU 数据与 `local_lock` 的通用机制见 [55-percpu-sync.md](../sync/55-percpu-sync.md);map 表项与程序的 RCU 保护(`rcu_read_lock_bh_held()`、`call_rcu` 释放 `xdp_mem_allocator`)见 [20-rcu.md](../sync/20-rcu.md);AF_XDP 环的 release/acquire 配对见 [54-atomic-barrier.md](../sync/54-atomic-barrier.md)。
- **内存管理**:AF_XDP 的 `pin_user_pages(FOLL_LONGTERM)` 与 `RLIMIT_MEMLOCK` 记账见 [48-mm-gup.md](../memory/48-mm-gup.md);`xdp_convert_zc_to_xdp_frame()`/`xdpf_clone()` 用 `dev_alloc_page()`,页片段模型 `page_frag_free()` 对应页片段分配器,见 [12-mm-buddy.md](../memory/12-mm-buddy.md)。

## 7. 参考资料

- `Documentation/networking/af_xdp.rst` —— AF_XDP 的概念、四条环、bind 标志与 setsockopt
- `Documentation/networking/xdp-rx-metadata.rst`、`Documentation/networking/xsk-tx-metadata.rst` —— XDP RX 元数据 kfunc 与 AF_XDP TX 元数据卸载
- `Documentation/networking/page_pool.rst` —— page_pool 与 XDP 内存模型的关系
- `Documentation/networking/filter.rst` —— socket 过滤器与 tc BPF
- `Documentation/networking/devmem.rst`、`Documentation/networking/multi-pf-netdev.rst` —— devmem(netmem)与多 PF 设备对 XDP 的影响
- `Documentation/bpf/map_devmap.rst`、`Documentation/bpf/map_cpumap.rst`、`Documentation/bpf/map_xskmap.rst`、`Documentation/bpf/redirect.rst` —— 三种 redirect map 与三步曲
- `Documentation/bpf/prog_sk_lookup.rst`、`Documentation/bpf/prog_flow_dissector.rst`、`Documentation/bpf/map_sockmap.rst`、`Documentation/bpf/map_sk_storage.rst` —— 其他网络程序类型与 map
- `Documentation/bpf/verifier.rst`、`Documentation/bpf/maps.rst` —— verifier 与 map 对象管理(本文只提及)
- `Documentation/netlink/specs/netdev.yaml` —— `netdev` generic netlink 族的 `xdp-features` 等属性
- `Documentation/core-api/circular-buffers.rst` —— AF_XDP 环的内存序模型
- `include/trace/events/xdp.h` —— 全部 XDP tracepoint 定义
- 相关文档(本系列):[00-net-overview.md](./00-net-overview.md)、[01-net-skbuff.md](./01-net-skbuff.md)、[02-net-device.md](./02-net-device.md)、[03-net-tx-rx.md](./03-net-tx-rx.md)、[04-net-socket.md](./04-net-socket.md)、[05-net-netlink.md](./05-net-netlink.md)、[06-net-ip.md](./06-net-ip.md)、[07-net-route.md](./07-net-route.md)、[08-net-neighbour.md](./08-net-neighbour.md)、[09-net-tcp.md](./09-net-tcp.md)、[11-net-udp.md](./11-net-udp.md)、[12-net-sched.md](./12-net-sched.md)、[13-net-netfilter.md](./13-net-netfilter.md)
- 跨目录:[10-syscall.md](../syscall/10-syscall.md)(`bpf(2)`)、[20-rcu.md](../sync/20-rcu.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md)、[55-percpu-sync.md](../sync/55-percpu-sync.md)、[48-mm-gup.md](../memory/48-mm-gup.md)、[12-mm-buddy.md](../memory/12-mm-buddy.md)
