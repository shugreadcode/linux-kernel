# 01 sk_buff 与 page_pool

> **对应源码**:`net/core/skbuff.c`、`include/linux/skbuff.h`、`include/linux/skbuff_ref.h`、`include/net/netmem.h`、`net/core/netmem_priv.h`、`net/core/page_pool.c`、`net/core/page_pool_user.c`、`include/net/page_pool/types.h`、`include/net/page_pool/helpers.h`
> **内核版本**:v7.3.9

## 1. 概述

`struct sk_buff`(socket buffer,套接字缓冲区,简称 skb)是内核网络栈中**唯一的数据载体**:一个报文从网卡 DMA 写入内存、经过驱动、GRO、IP/TCP、socket 层直到被用户态 `recv()` 读走,始终被包在同一个(或一串)sk_buff 里传递;发送方向反过来也一样。它把"报文数据"与"协议栈各层需要的元数据"(长度、校验和状态、协议头偏移、路由/邻居缓存引用、GSO 信息、所属 socket 等)绑在一起,并提供一套围绕**线性数据区 + 页片段 + 子链表**三种存储形式的操作原语(分配、释放、克隆、写时复制、push/pull/put/trim、线性化、分段、排队)。

sk_buff 本身**不存数据**,数据放在单独分配的缓冲区里;缓冲区的来源有多种:SLUB 的 `kmalloc`、per-CPU 页片段(page_frag)分配器、驱动提供的 page_pool(页池)页,甚至用户态的 zerocopy 页。为了让"释放 skb"这件事在这些来源之间统一,内核在 sk_buff 之上叠了两层抽象:

- **`netmem_ref`**(`include/net/netmem.h`)—— 对"一段网络内存"的类型擦除引用,既可以指向普通 `struct page`,也可以指向 `struct net_iov`(设备内存 dmabuf、io_uring 注册内存等没有 `struct page` 的内存),靠指针最低位打 tag 区分;
- **`page_pool`**(`net/core/page_pool.c`)—— 驱动侧的页缓存池:为每个 RX 队列预分配/DMA 映射一池页,报文处理完后再把页**回收**进池子而不是还给伙伴系统,省掉 `alloc_pages()`/`dma_map()` 的开销。skb 通过 `pp_recycle` 标志参与这条回收链路。

本篇是整个网络系列的第 1 篇:先把 sk_buff 的布局与生命周期讲清楚,后面的 [02-net-device.md](./02-net-device.md)(设备层)、[03-net-tx-rx.md](./03-net-tx-rx.md)(收发主路径)、[09-net-tcp.md](./09-net-tcp.md)(TCP)都建立在这些原语之上。

```mermaid
flowchart TD
    subgraph RX["接收方向"]
        NIC["网卡 DMA 写入"] --> BUF["数据缓冲区<br/>kmalloc / page_frag / page_pool 页"]
        BUF -->|"build_skb() / napi_build_skb()"| SKB["struct sk_buff<br/>net/core/skbuff.c"]
    end
    subgraph STACK["协议栈"]
        SKB --> GRO["GRO 合并<br/>net/core/gro.c"]
        GRO --> IP["IP / TCP / UDP"]
        IP --> SOCK["socket 接收队列"]
    end
    subgraph FREE["释放与回收"]
        SOCK -->|"kfree_skb() / consume_skb()"| REL["skb_release_data()<br/>skb_release_head_state()"]
        REL -->|"head_frag + pp_recycle"| PP["page_pool 回收<br/>net/core/page_pool.c"]
        REL -->|"普通页"| PA["put_page() → 伙伴系统"]
        REL -->|"kmalloc"| SLUB["kfree() → SLUB"]
    end
    NM["netmem_ref 抽象<br/>include/net/netmem.h"] -.统一 page / net_iov 引用.-> SKB
    NM -.-> PP
    STACK --> FREE
```

| 层 | 职责 | 代表文件 |
| -- | ---- | -------- |
| sk_buff 对象 | 元数据壳子,来自 `skbuff_cache`/`skbuff_fclone_cache`/NAPI per-CPU 缓存 | `net/core/skbuff.c`、`include/linux/skbuff.h` |
| 数据缓冲区 | 线性区 + `skb_shared_info` + frags + frag_list | 同上;页片段引用在 `include/linux/skbuff_ref.h` |
| netmem | 对 `struct page *` 与 `struct net_iov *` 的统一引用,供 frags 与 page_pool 使用 | `include/net/netmem.h`、`net/core/netmem_priv.h` |
| page_pool | 驱动 RX 页池:快/慢路径分配、DMA 映射、回收、统计 | `net/core/page_pool.c`、`include/net/page_pool/*` |

> **命名说明(以 v7.3.9 源码为准)**:不少老资料里的名字在这个版本已经变了。写作前用 `rg` 逐一核实过,本文一律使用当前源码名:
>
> | 旧名 / 常见写法 | v7.3.9 实际名字 | 位置 |
> | -------------- | -------------- | ---- |
> | `skbuff_head_cache` | `net_hotdata.skbuff_cache`(小头另有 `skb_small_head_cache`) | `include/net/hotdata.h:35`、`net/core/skbuff.c:5263(skb_init)` |
> | `skb_may_pull` / `__skb_may_pull` | `pskb_may_pull` / `pskb_may_pull_reason` | `include/linux/skbuff.h:2843`、`:2864` |
> | `skb_trim_rcsum` | `pskb_trim_rcsum` / `__skb_trim_rcsum` | `include/linux/skbuff.h:4144`、`:4152` |
> | `skb_make_writable` / `skb_ensure_headroom` | `skb_ensure_writable` / `skb_ensure_writable_head_tail` | `net/core/skbuff.c:6465`、`:6477` |
> | `__page_pool_alloc_pages` / `__page_pool_alloc_pages_slow` | `__page_pool_get_cached` / `__page_pool_alloc_netmems_slow` | `net/core/page_pool.c:434`、`:611` |
> | `page_pool_put_page()` 内部实现 `__page_pool_put_page` / `page_pool_return_page` | `__page_pool_put_page` / `page_pool_return_netmem` | `net/core/page_pool.c:840`、`:766` |
> | `page_pool_return_skb_page` | `napi_pp_put_page`(经 `skb_pp_recycle`/`skb_page_unref`) | `net/core/skbuff.c:1030`、`include/linux/skbuff_ref.h:60` |
> | `skb_defer_free_flush` | `__skb_defer_free_flush` / `skb_defer_node_flush`(在 `dev.c`) | `net/core/dev.c:6999`、`:7020` |

## 2. 关键数据结构

### 2.1 `struct sk_buff`:元数据壳子

定义在 `include/linux/skbuff.h:887`。字段很多,按用途分成几组(只讲核心,完整注释见源码前的 kernel-doc):

| 分组 | 字段 | 含义 |
| ---- | ---- | ---- |
| 链接 | `next`/`prev`(必须放在最前面,与 `sk_buff_head` 共用布局);`rbnode`(netem、IP 分片、TCP 乱序队列用红黑树);`list`;`ll_node`(延迟释放的 llist) | `include/linux/skbuff.h:891-905` |
| 归属 | `dev`(或 `dev_scratch`,当 `dev` 为 NULL 时被 UDP 等借用)、`sk`、`_skb_refdst`(带 noref 位的 `dst_entry` 指针)、`destructor`、`_nfct` | `:895`、`:900`、`:908`、`:924-925` |
| 控制块 | `cb[48]`:每层私有区,跨层保留需先 `skb_clone()` | `:920` |
| 几何 | `len`(总长)、`data_len`(非线性部分长度)、`mac_len`、`hdr_len`、`tail`/`end`(相对 `head` 的偏移,64 位上 `sk_buff_data_t` 是 `unsigned int`)、`head`/`data`、`truesize`、`users` | `:936-937`、`:1093-1098` |
| 状态位 | `cloned`、`nohdr`、`fclone`、`peeked`、`head_frag`、`pfmemalloc`、`pp_recycle`、`slow_gro`、`pkt_type`、`ip_summed`、`encapsulation`、`unreadable` … | `:957-963`、`:1030` |
| 协议头偏移 | `transport_header`/`network_header`/`mac_header` 及三个 `inner_*`(隧道封装内层),都是相对 `head` 的 `u16` 偏移,`~0U` 表示未设置 | `:1082-1084` |
| 杂项 | `tstamp`/`skb_mstamp_ns`、`priority`、`hash`、`vlan_tci`、`queue_mapping`、`napi_id`/`sender_cpu`、`mark`/`reserved_tailroom`、`alloc_cpu`、`csum`/`csum_start`+`csum_offset` | `:1047-1049` 等 |

几个容易混淆的点:

- **`cloned` vs `users`**:`users` 是 sk_buff **壳子**的引用计数(`refcount_t`,`skb_get()` 加一),`users != 1` 称为 shared(`skb_shared()`,`include/linux/skbuff.h:2095`);`cloned` 表示**数据区**被多个 skb 共享(`skb_clone()` 的产物),真正的计数在 `skb_shared_info.dataref` 里(`skb_cloned()`,`:2014`)。两者独立:一个 `users == 1` 的 skb 完全可能是 clone。
- **`head_frag`**:`head` 指向的线性区不是 `kmalloc` 来的,而是页/页片段(`build_skb()`、`napi_alloc_skb()`),释放时走 `skb_free_frag()` 而不是 `kfree()`。
- **`pp_recycle`**:页片段(以及 `head_frag` 的头)来自 page_pool,释放时优先回池。注意代码里的约定:**只有 head(原始 skb)带 `pp_recycle`**,克隆会复制该位,但 `skb_release_data()` 末尾强制清零(`net/core/skbuff.c:1134`),保证"最后一个释放者"负责触发回收,避免与 `__skb_frag_unref()` 竞争。
- **`pfmemalloc`**:数据区来自 `__GFP_MEMALLOC` 预留储备,这种 skb 不能被随意丢弃(否则内存回收可能死锁),`__alloc_skb()` 用 `SKB_ALLOC_RX` 标志 + `sk_memalloc_socks()` 决定是否允许。
- **`truesize`**:这个 skb 占用的**全部**内存(壳子 + 线性区 + `skb_shared_info` + 各页片段的 truesize),socket 层的 `sk_wmem_alloc`/`sk_rmem_alloc` 按它计费;它不是 `len`,也不等于 `ksize(head)`。
- **`hdr_len` + `nohdr`**:传输层(TCP)为了重传保留一份"只有载荷"的引用,用 `__skb_header_release()`(`:2081`)把 skb 标成 `nohdr`,这样克隆出去的副本可以随意修改 headroom 里的协议头,而本体只关心载荷。`skb_header_cloned()`(`:2053`)据此判断能否直接改协议头。

### 2.2 线性数据区与 `skb_shared_info`

`include/linux/skbuff.h:740` 的 kernel-doc 给出了经典布局:

```text
                                 ---------------
                                | sk_buff       |
                                 ---------------
    ,---------------------------  + head
   /          ,-----------------  + data
  /          /      ,-----------  + tail
 |          |      |            , + end
 |          |      |           |
 v          v      v           v
  -----------------------------------------------
 | headroom | data |  tailroom | skb_shared_info |
  -----------------------------------------------
                                + [page frag]
                                + [page frag]
                                + frag_list    --> | sk_buff |
```

| 量 | 定义 | 位置 |
| -- | ---- | ---- |
| `skb_headroom(skb)` | `data - head`,当前报文起点前还能 push 多少 | `include/linux/skbuff.h:2886` |
| `skb_tailroom(skb)` | 非线性时为 0,否则 `end - tail` | `:2897` |
| `skb_headlen(skb)` | `len - data_len`,线性区里的有效字节数 | `:2516` |
| `__skb_pagelen(skb)` | 所有 frags 长度之和(不含 frag_list) | `:2521` |
| `skb_pagelen(skb)` | `headlen + __skb_pagelen`,即 head + frags 的总长 | `:2530` |
| `skb_is_nonlinear(skb)` | `data_len != 0` | `:2511` |
| `skb_shinfo(skb)` | `(struct skb_shared_info *)skb_end_pointer(skb)`,紧跟在 `end` 之后 | `:1785` |

`struct skb_shared_info`(`include/linux/skbuff.h:594`)是"随数据区走、克隆时共享"的那部分元数据:

| 字段 | 含义 |
| ---- | ---- |
| `flags` | `SKBFL_ZEROCOPY_ENABLE`/`SHARED_FRAG`/`PURE_ZEROCOPY`/`DONT_ORPHAN`/`MANAGED_FRAG_REFS`(zerocopy 相关,`:504-529`) |
| `nr_frags` | `frags[]` 中有效项数,上限 `MAX_SKB_FRAGS`(`CONFIG_MAX_SKB_FRAGS`,默认 17) |
| `tx_flags` | `SKBTX_HW_TSTAMP`/`SKBTX_SW_TSTAMP`/`SKBTX_IN_PROGRESS` 等时间戳请求位(`:471-500`) |
| `gso_size`/`gso_segs`/`gso_type` | GSO(Generic Segmentation Offload,通用分段卸载)信息:`gso_size` 是每段载荷长度(MSS),`gso_type` 是 `SKB_GSO_TCPV4`/`TCPV6`/`UDP_L4`/`FRAGLIST`/`DODGY`…(`:669-716`);`skb_is_gso()` 就是看 `gso_size != 0`(`:5284`) |
| `frag_list` | 子 skb 链表,每个子 skb 是报文的一段(GRO 合并或 UDP 大包常用) |
| `hwtstamps`/`xsk_meta` union、`tskey` | 硬件时间戳或 AF_XDP 的 tx completion 元数据;`tskey` 是 TCP 发送路径的时间戳 key |
| `dataref` | **数据区引用计数**,高 1 位(`SKB_DATAREF_SHIFT = 30`)表示"存在 payload-only 引用"(nohdr),低 30 位是总数 |
| `destructor_arg` / `xdp_frags_size`+`xdp_frags_truesize` | zerocopy 的 `struct ubuf_info *`(`skb_uarg()`),或 XDP 多缓冲的累计量 |
| `frags[MAX_SKB_FRAGS]` | **必须是最后一个字段**,`pskb_expand_head()` 按前缀拷贝 |

> `__alloc_skb()` 只清零 `dataref` 之前的字段并置 `dataref = 1`(`__finalize_skb_around()`,`net/core/skbuff.c:390`),注释里的 "all fields before dataref are cleared" 正是这个意思。

### 2.3 `skb_frag_t` 与 `netmem_ref`

```c
/* include/linux/skbuff.h:362 */
typedef struct skb_frag {
	netmem_ref netmem;
	unsigned int len;
	unsigned int offset;
} skb_frag_t;
```

v7.3.9 中 frags **不再存 `struct page *`**,而是直接存 `netmem_ref`(可以是 page,也可以是 `net_iov`)。三个字段与 `struct bio_vec` 的 `bv_page/bv_len/bv_offset` 偏移完全一致(`net/core/skbuff.c:125-137` 的 `static_assert`),因此 `kcm` 等可以直接把 frags 当 bvec 喂给 `iov_iter_bvec()`。

`netmem_ref` 定义在 `include/net/netmem.h:140`:`typedef unsigned long __bitwise netmem_ref;`,最低位 `NET_IOV = 0x01UL`(`:66`)为 1 表示指向 `struct net_iov`:

| 辅助函数 | 作用 |
| -------- | ---- |
| `netmem_is_net_iov()`(`:142`) | 看 LSB |
| `__netmem_to_page()`(`:158`)/`netmem_to_page()`(`:163`) | 取 `struct page *`,前者是不检查的快路径;`netmem_to_page()` 遇到 net_iov 会 WARN 并返回 NULL |
| `netmem_to_net_iov()`(`:171`)/`net_iov_to_netmem()`(`:181`) | net_iov 方向的转换 |
| `page_to_netmem()`(`:186`)/`virt_to_netmem()`(`:196`) | page → netmem |
| `netmem_to_nmdesc()`(`:265`) | **统一取 `struct netmem_desc *`**:无论底层是 page 还是 net_iov,都能访问 `pp_magic`/`pp`/`dma_addr`/`pp_ref_count` |
| `netmem_address()`(`:338`) | 数据虚拟地址;net_iov 返回 NULL(CPU 不可读) |

引用计数统一走 `get_netmem()`/`put_netmem()`(`:381`/`:389`):page 走 `get_page`/`put_page`,net_iov 走 `__get_netmem`/`__put_netmem`(devmem 的 `net_devmem_get_net_iov()`);`netmem_compound_head()`(`:313`)取复合页头(net_iov 永远不复合)。

`struct netmem_desc`(`:32`)刻意**镜像了 `struct page` 中被 page_pool 借用的几个字段**(`pp_magic`、`pp`、`_pp_mapping_pad`、`dma_addr`、`pp_ref_count`),并用 `NETMEM_DESC_ASSERT_OFFSET` 静态断言偏移一致(`:41-49`);`struct net_iov`(`:95`)则把 `netmem_desc` 嵌在第一个成员,再附加 `type`(`NET_IOV_DMABUF`/`NET_IOV_IOURING`)和 `owner`。这样 page_pool 代码只通过 `netmem_to_nmdesc()` 访问这些字段,就不用关心底层是哪种内存。

### 2.4 `struct sk_buff_head`:队列头

`include/linux/skbuff.h:338`:`next`/`prev`(与 `sk_buff` 前两个成员对齐,队列头本身可以当假 skb 用)、`qlen`、`lock`(`spinlock_t`)。锁语义见 §3.8。

### 2.5 `struct page_pool` 与 `page_pool_params`

`struct page_pool_params`(`include/net/page_pool/types.h:89`)分成 `fast` 与 `slow` 两组(`struct_group_tagged`),分别被整体 `memcpy` 到 `pool->p` 与 `pool->slow`:

| 组 | 字段 | 说明 |
| -- | ---- | ---- |
| `fast` | `order` | 每次从伙伴系统要 `2^order` 页;非 0 时不能走批量分配(`MAX_PAGE_ORDER` 上限) |
| | `pool_size` | 决定 `ptr_ring` 容量:`min(pool_size, 16384)`,为 0 时默认 1024(`net/core/page_pool.c:212`) |
| | `nid` | 优先分配的 NUMA 节点,`NUMA_NO_NODE` 表示跟随当前 CPU |
| | `dev` / `dma_dir` / `max_len` / `offset` | `PP_FLAG_DMA_MAP` 时用于 `dma_map_page_attrs()`;`PP_FLAG_DMA_SYNC_DEV` 时 `min(dma_sync_size, max_len) + offset` 是回池前 sync-for-device 的范围 |
| | `napi` | 唯一消费者 NAPI;设置后允许**直接回收**到 `alloc.cache`(`page_pool_napi_local()`) |
| `slow` | `netdev` / `queue_idx` | 挂到 netdev 的 `page_pools` 链表供 netlink 查询;`queue_idx` 用于绑定内存提供者(memory provider) |
| | `flags` | `PP_FLAG_DMA_MAP`/`PP_FLAG_DMA_SYNC_DEV`/`PP_FLAG_SYSTEM_POOL`/`PP_FLAG_ALLOW_UNREADABLE_NETMEM`(`types.h:10-34`) |
| | `init_callback`/`init_arg` | 测试用,每页分配后回调 |

`struct page_pool`(`types.h:217`)的关键成员:

| 成员 | 作用 |
| ---- | ---- |
| `p` | fast 参数副本 |
| `cpuid` / `pages_state_hold_cnt` | 分配侧所在 CPU(用于判断能否直接回收)/ 正在使用的页数(inflight 的被减数) |
| `dma_map` / `dma_sync` / `dma_sync_for_cpu` | 由 flags 派生 |
| `frag_users` / `frag_page` / `frag_offset` | 页片段分配状态,**独占一个缓存行组**(`PAGE_POOL_FRAG_GROUP_ALIGN`) |
| `alloc` | `struct pp_alloc_cache`:`count` + `PP_ALLOC_CACHE_SIZE`(= 2×`PP_ALLOC_CACHE_REFILL`,4K 页为 128)个 `netmem_ref`,分配侧无锁栈,**只允许在 NAPI 上下文访问** |
| `ring` | `struct ptr_ring`,回收侧(可能在别的 CPU)与分配侧之间的 SPSC 队列,`producer_lock` 保护生产者 |
| `dma_mapped` | xarray,记录已 DMA 映射的页(供 `page_pool_scrub()` 统一 unmap) |
| `pages_state_release_cnt` | 已释放页数,与 `pages_state_hold_cnt` 的差即 inflight(`page_pool_inflight()`,`net/core/page_pool.c:705`) |
| `user_cnt` | 驱动 `page_pool_create` 置 1,`page_pool_use_xdp_mem()` 再加一,`page_pool_put()` 归零才允许销毁 |
| `user` | netlink 可见的 `id`/`list`/`detach_time` |

## 3. 核心流程

### 3.1 分配:`__alloc_skb()` 的两段式

所有 `alloc_skb*` 最终都汇到 `net/core/skbuff.c:674(__alloc_skb)`,它做两件事:**拿一个 sk_buff 壳子**,再**拿一块数据区**。壳子的来源有三种,按快到慢:

1. `SKB_ALLOC_NAPI` 标志:从 per-CPU 的 `napi_alloc_cache.skb_cache[]` 取(`napi_skb_cache_get(true)`,`:284`),空了就 `kmem_cache_alloc_bulk()` 一次补 32 个(`NAPI_SKB_CACHE_BULK`),**不关中断不关抢占** —— 因为调用者已经在 NAPI 软中断里,同一 CPU 不会重入;
2. 既不在硬中断也不在关中断区:`local_bh_disable()` 后同上(`alloc=false`,不批量补货),适用于进程上下文;
3. 兜底:`kmem_cache_alloc_node(cache, gfp_mask & ~GFP_DMA, node)`,`cache` 是 `net_hotdata.skbuff_cache` 或(带 `SKB_ALLOC_FCLONE` 时)`skbuff_fclone_cache`。

壳子用 `skbuff_clear()` 清零到 `tail` 字段之前(`:316`,故意拆成两次 `memset` 让编译器内联),**`tail`/`end`/`head`/`data`/`truesize`/`users` 不清**,因为随后一定会被赋值。

数据区由 `kmalloc_reserve()`(`:606`)提供:

- 请求长度先 `SKB_HEAD_ALIGN(size)`(对齐到缓存行 + 预留 `skb_shared_info` 的空间);
- 如果不超过 `SKB_SMALL_HEAD_CACHE_SIZE`,优先从**专用的小头 slab** `net_hotdata.skb_small_head_cache` 分配(`skb_init()` 里创建,`SLAB_HWCACHE_ALIGN`,并用 `kmem_cache_create_usercopy` 限制 usercopy 只能碰前 `SKB_SMALL_HEAD_HEADROOM` 字节 —— 防止把 `skb_shared_info` 拷给用户态);
- 否则 `kmalloc_size_roundup()` 向上取整到 kmalloc 桶大小,`kmalloc_node_track_caller(..., flags | __GFP_NOMEMALLOC | __GFP_NOWARN, node)`;
- 两条路都失败且 `gfp_pfmemalloc_allowed(flags)` 时,再试一次 `__GFP_MEMALLOC`(`kmalloc_pfmemalloc()`),成功则 `skb->pfmemalloc = true`。

拿到数据区后 `__finalize_skb_around()`(`:390`)把它"挂"到 skb 上:`size -= SKB_DATA_ALIGN(sizeof(struct skb_shared_info))` 得到可用线性区长度,`head = data = 区首`,`tail = 0`,`end = size`,`truesize = SKB_TRUESIZE(size)`,`users = 1`,三个协议头偏移置 `~0U`,`alloc_cpu = raw_smp_processor_id()`,然后把 `skb_shinfo` 清零到 `dataref` 之前并 `atomic_set(&shinfo->dataref, 1)`。

**为什么要 `kmalloc_size_roundup()`**:kmalloc 可能给出比请求更大的块(比如请求 1500 给 2048),把 `end` 设成实际大小就能多用这段尾巴,减少后续 `pskb_expand_head()` 的概率;老版本用 `ksize()` 事后查,现在提前算好。

#### 各分配接口的差异

| 接口 | 数据区来源 | GFP | 适用上下文 | 备注 |
| ---- | --------- | --- | ---------- | ---- |
| `alloc_skb(size, gfp)`(`include/linux/skbuff.h:1382`) | `__alloc_skb(size, gfp, 0, NUMA_NO_NODE)` → 小头 slab / kmalloc | 调用者给 | 进程上下文用 `GFP_KERNEL`,中断用 `GFP_ATOMIC` | 无 headroom,`tailroom >= size` |
| `alloc_skb_fclone()`(`:1432`) | 同上,但壳子来自 `skbuff_fclone_cache` 并预留克隆体 | 同上 | 同上 | TCP `tcp_stream_alloc_skb()`(`net/ipv4/tcp.c:931`)用它 |
| `netdev_alloc_skb(dev, len)`(`:3511`)→ `__netdev_alloc_skb()`(`net/core/skbuff.c:761`) | `len + NET_SKB_PAD` 后:小请求或大请求走 `__alloc_skb(..., SKB_ALLOC_RX)`,中间尺寸走 per-CPU `page_frag_alloc()` | 固定 `GFP_ATOMIC` | 任意(硬中断用 `netdev_alloc_cache`,否则在 `local_bh_disable` 下用 `napi_alloc_cache.page`) | `head_frag = 1`,`skb_reserve(NET_SKB_PAD)`,`skb->dev = dev` |
| `napi_alloc_skb(napi, len)`(`:838`) | 同上,但 `SKB_ALLOC_RX \| SKB_ALLOC_NAPI`,壳子也走 NAPI 缓存 | `GFP_ATOMIC \| __GFP_NOWARN` | **只在 NAPI 软中断**(`DEBUG_NET_WARN_ON_ONCE(!in_softirq())`) | 多预留 `NET_IP_ALIGN`,`skb->dev = napi->dev` |
| `__napi_alloc_frag_align()`(`:243`)/ `__netdev_alloc_frag_align()`(`:259`) | 只给数据区(`page_frag_alloc`),不给壳子 | `GFP_ATOMIC` | NAPI / 任意 | 驱动自管 RX ring 时用:先拿缓冲区给 DMA,收包后再 `build_skb()` |
| `build_skb(data, frag_size)`(`:508`)→ `__build_skb()`(`:490`) | 调用者提供数据区(页或页片段,`frag_size` 是整块大小);壳子来自 `skbuff_cache` | `GFP_ATOMIC` | 任意 | 置 `head_frag = 1`,并 `skb_propagate_pfmemalloc()` |
| `napi_build_skb(data, frag_size)`(`:576`)→ `__napi_build_skb()`(`:552`) | 同上,壳子来自 NAPI per-CPU 缓存 | 同上 | NAPI 软中断 | **page_pool 驱动的标准组合**:`page_pool_dev_alloc_va()` + `napi_build_skb()` + `skb_mark_for_recycle()` |
| `build_skb_around(skb, data, frag_size)`(`:526`) | 调用者连壳子都给了(比如 `napi_skb_cache_get_bulk()` 批量拿到的) | — | NAPI | 配合 `napi_skb_cache_get_bulk()`(`:344`)做批量构建 |
| `slab_build_skb(data)`(`:437`) | kmalloc 来的数据区,`ksize()` 查实际大小并 `krealloc` 修正 | `GFP_ATOMIC` | 任意 | 注释明确说 slab 缓冲区不能被 GRO 高效合并,应少用 |

### 3.2 fclone:为"克隆一次"的 skb 省一次 slab 分配

TCP 发送路径的每个 skb 几乎都会被克隆一次(重传队列保留一份),于是有了 `struct sk_buff_fclones`(`include/linux/skbuff.h:1396`):一块 slab 里放两个 `sk_buff` 壳子 + 一个 `refcount_t fclone_ref`。`__alloc_skb()` 带 `SKB_ALLOC_FCLONE` 时,从 `skbuff_fclone_cache` 分配,把第一个壳子给调用者并标 `fclone = SKB_FCLONE_ORIG`,`fclone_ref = 1`(`net/core/skbuff.c:724-738`)。

`skb->fclone` 三态:`SKB_FCLONE_UNAVAILABLE`(普通壳子,没有伴生体)、`SKB_FCLONE_ORIG`(fclone 对的原始体)、`SKB_FCLONE_CLONE`(伴生体)。`skb_clone()` 只在 `fclone == SKB_FCLONE_ORIG && fclone_ref == 1`(伴生体还没人用)时走快路径直接拿 `skb2`;否则退化成普通 slab 分配。释放时 `kfree_skbmem()`(`:1140`)按三态处理:ORIG 若 `fclone_ref == 1` 可直接 free 整块(fastpath),否则减 `fclone_ref`;CLONE 同样减 `fclone_ref`,归零才 free。

### 3.3 释放:`kfree_skb()` 一族

```mermaid
flowchart TD
    A["kfree_skb(skb)"] --> B["kfree_skb_reason(skb, NOT_SPECIFIED)<br/>include/linux/skbuff.h:1332"]
    C["consume_skb(skb)<br/>net/core/skbuff.c:1443"] --> D
    B --> D["sk_skb_reason_drop()<br/>:1247"]
    D --> E["__sk_skb_reason_drop()<br/>skb_unref(): users 减到 0?"]
    E -->|"是"| F["__kfree_skb()<br/>:1210"]
    E -->|"否"| Z["返回"]
    F --> G["skb_release_all()<br/>:1194"]
    G --> H["skb_release_head_state()<br/>dst / destructor / nfct / ext"]
    G --> I["skb_release_data()<br/>dataref 减到 0?"]
    I -->|"是"| J["zcopy 清理 / frags unref / frag_list / skb_free_head()"]
    I -->|"否"| K["exit: pp_recycle = 0"]
    F --> L["kfree_skbmem()<br/>按 fclone 归还壳子"]
```

- **`skb_unref()`**(`include/linux/skbuff.h:1287`):`users == 1` 时只做 `smp_rmb()` 就返回 true(省一次原子操作),否则 `refcount_dec_and_test()`。`CONFIG_DEBUG_NET` 下关闭这个快路径以便抓竞态。
- **`skb_release_head_state()`**(`net/core/skbuff.c:1170`):`skb_dst_drop()`;若有 `destructor` 则通过 `INDIRECT_CALL_4`(间接调用去虚化)调用 `tcp_wfree`/`__sock_wfree`/`sock_wfree`/`xsk_destruct_skb`,这就是 socket 内存记账(`sk_wmem_alloc` 减一)发生的地方,见 [09-net-tcp.md](./09-net-tcp.md);然后清 `sk`、`nf_reset_ct()`、`skb_ext_reset()`。
- **`skb_release_data()`**(`:1100`):先用 `skb_data_unref()`(`include/linux/skbuff.h:1298`)处理 `dataref`(非 clone 直接 true;nohdr 的 clone 要减 `1 + (1<<30)`),不是最后一个就跳到 `exit`;是最后一个则依次:zerocopy 通知(`skb_zcopy_clear`)、对每个 frag 调 `__skb_frag_unref(&frags[i], skb->pp_recycle)`、递归 `kfree_skb_list_reason(frag_list)`、`skb_free_head()`。无论哪条路,末尾都 `skb->pp_recycle = 0`。
- **`skb_free_head()`**(`:1087`):`head_frag` 为真则先试 `skb_pp_recycle()`(page_pool 回收),不行就 `skb_free_frag()`(页片段分配器的页,把引用还给 `page_frag_cache`);否则 `kfree(head)`。
- **`consume_skb()` vs `kfree_skb()`**:功能相同,区别只在 tracepoint 语义 —— `consume_skb` 表示报文被正常消费,`kfree_skb` 表示被丢弃(drop monitor 会统计 `kfree_skb` 的 reason)。`kfree_skb_reason()`/`sk_skb_reason_drop()` 带 `enum skb_drop_reason`,配合 `drop_reasons_by_subsys[]`(`net/core/skbuff.c:152`)给出可读的丢包原因。
- **`kfree_skb_list_reason()`**(`:1283`):遍历链表,`__sk_skb_reason_drop()` 后用 `kfree_skb_add_bulk()` 攒 16 个壳子一起 `kmem_cache_free_bulk()`(fclone 的不走批量),减少 slab 操作次数。
- **`napi_consume_skb(skb, budget)`**(`:1527`):NAPI 里释放的热路径。若 `alloc_cpu` 不是当前 CPU 且 skb 未共享,只做 `skb_release_head_state()` 然后 `skb_attempt_defer_free()`;否则 `skb_release_all()` 后 `napi_skb_cache_put()` 把壳子塞回本 CPU 的 `napi_alloc_cache.skb_cache`(上限 128,满了批量 free 32 个)。
- **延迟释放 `skb_attempt_defer_free()`**(`:7542`):把 skb 挂到 **分配 CPU** 的 `net_hotdata.skb_defer_nodes[cpu][node].defer_list`(lock-free llist),让数据区的 `kfree`/页回池发生在分配时的那个 CPU 和 NUMA 节点上,减少跨节点 cache line 争用。达到 `skb_defer_max`(默认 128)一半或满时通过 `kick_defer_list_purge()`(`net/core/dev.c:5435`)给那个 CPU 发 IPI 或调度 backlog;正常情况下由那个 CPU 在 `NET_RX_SOFTIRQ` 里 `skb_defer_free_flush()`(`:7025`)→ `__skb_defer_free_flush()`(`:6999`)→ `napi_consume_skb(skb, budget=1)` 清空。`net.core.skb_defer_max = 0` 可通过静态键 `skb_defer_disable_key` 全局关闭。
- **硬中断里释放**:`dev_kfree_skb_irq()`(`include/linux/netdevice.h:4327`)→ `dev_kfree_skb_irq_reason()`(`net/core/dev.c:3504`)把 skb 挂到 per-CPU `completion_queue`,由 `NET_RX_SOFTIRQ` 统一释放;`dev_kfree_skb_any()`(`:4337`)按上下文自动选择。

### 3.4 克隆与写时复制(COW,copy-on-write)

内核需要在"多个消费者共享同一份报文"时避免复制数据,典型场景:TCP 重传队列保留一份、netfilter/tc 的 copy、packet socket 抓包、组播。机制是两级引用:`skb_get()` 共享**壳子**(同一份元数据),`skb_clone()` 新建壳子但共享**数据区**。

```text
   skb_get():  A.users = 2   ──┐                  skb_clone():  S1.users = 1 ─┐ ┌─ S2.users = 1
                              ├─ 同一个 sk_buff                   (original)   │ │  (new shell, cb/destructor/hdr 独立)
                              ┘                                               ▼ ▼
                                                        head/data/frags/shinfo  ◄── dataref = 2, cloned = 1
```

- **`skb_clone(skb, gfp)`**(`net/core/skbuff.c:2112`):先 `skb_orphan_frags()`(zerocopy 页需要 `skb_copy_ubufs()` 复制出来,见 §3.4 末),然后按 §3.2 取壳子,交 `__skb_clone()`(`:1614`)填充:`__copy_skb_header()`(拷贝 `cb`、`dev`、dst、ext、nfct、`headers` 组;**不拷贝 `sk`**)、拷贝 `len/data_len/mac_len/tail/end/head/head_frag/data/truesize/alloc_cpu/pfmemalloc/pp_recycle`,`hdr_len = nohdr ? headroom : hdr_len`,`cloned = 1`,`nohdr = 0`,`destructor = NULL`,`users = 1`;最后 `atomic_inc(&shinfo->dataref)` 并把原 skb 也标 `cloned = 1`。
- **`skb_unclone(skb, pri)`**(`include/linux/skbuff.h:2020`):`skb_cloned()` 为真就 `pskb_expand_head(skb, 0, 0, pri)` 得到私有数据区。
- **`pskb_expand_head(skb, nhead, ntail, gfp)`**(`net/core/skbuff.c:2315`):所有 COW 的最终落点。分配 `osize + nhead + ntail` 的新数据区,把 `[head, tail)` 拷到 `data + nhead`,把 shinfo 拷到新 `end`(只拷到 `frags[nr_frags]`);若原 skb 是 clone,先对 frags 取引用(`skb_frags_try_ref`)、zerocopy 加引用(`net_zcopy_get`)、`frag_list` 加引用(`skb_clone_fraglist`),再 `skb_release_data()` 释放自己那份共享引用;否则直接 `skb_free_head()`。最后修正 `head/head_frag=0/data/end/tail`、`skb_headers_offset_update(skb, nhead)` 同步协议头偏移、`cloned = hdr_len = nohdr = 0`、`dataref = 1`,并在 skb 未归属 socket(或 destructor 是 `sock_edemux`)时 `truesize += size - osize`(有归属时不能改 truesize,否则记账会乱)。
- **`pskb_copy(skb, gfp)`**(`include/linux/skbuff.h:3850`)→ `__pskb_copy_fclone()`(`net/core/skbuff.c:2240`):只复制线性区(`headlen + headroom`),frags 与 frag_list 继续**共享**(各加一个引用),`skb_copy_header()` 顺带拷贝 gso 字段。适合"只改协议头、不动载荷"的场合,比如隧道封装。`pskb_copy_for_clone()` 多传一个 `fclone=true`,给后续必然被 clone 的副本预留伴生体。
- **`skb_copy(skb, gfp)`**(`net/core/skbuff.c:2192`):完整复制(`size = end_offset + data_len`),副产品是**线性化**;`skb_copy_expand()`(`:2520`)还可以同时指定新的 headroom/tailroom。
- **`skb_copy_ubufs()`**(`:2012`):zerocopy 的 frags 指向用户态 pin 住的页,`skb_orphan_frags()` 要求 skb 离开 socket 前必须把这些页换成内核页;`skb_zerocopy_clone()`(`:1977`)处理 `ubuf_info` 的引用与 `SKBFL_SHARED_FRAG` 传播。只提及,细节属于 zerocopy sendpage 路径。
- **COW 三个接口的选型**:

| 接口 | 检查条件 | 动作 | 用在哪 |
| ---- | -------- | ---- | ------ |
| `skb_cow_head(skb, headroom)`(`include/linux/skbuff.h:3926`) | `skb_header_cloned()` 或 headroom 不够 | `pskb_expand_head(skb, ALIGN(delta, NET_SKB_PAD), 0, GFP_ATOMIC)` | 只需 push 协议头(IP/TCP 输入、隧道 push) |
| `skb_cow(skb, headroom)`(`:3909`) | `skb_cloned()` 或 headroom 不够 | 同上 | 需要改**载荷**(NAT、BPF rewrite) |
| `skb_cow_data(skb, tailbits, trailer)`(`net/core/skbuff.c:5436`) | frags 存在或 frag_list 成员共享/克隆 | `__pskb_pull_tail(skb, __skb_pagelen(skb))` 把 frags 全拉进线性区;`frag_list` 成员逐个 `skb_copy`/`skb_copy_expand`;保证末尾有 `tailbits` 空间给 trailer | 隧道封装(ipip/gre)要在后面追加选项 |

### 3.5 数据移动与线性化

所有这些函数只改 `data`/`tail`/`len`,**不搬数据**,因此极快;`__skb_*` 版本连越界检查都省给调用者。

| 操作 | 实现 | 说明 |
| ---- | ---- | ---- |
| `__skb_put(skb, len)`(`include/linux/skbuff.h:2753`) | `tmp = tail_pointer; tail += len; len += len` | 在尾部追加数据,返回起点;`skb_put()`(`net/core/skbuff.c:2649`)多做 `tail > end` 的 `skb_over_panic()`;`__skb_put_zero()` 顺手 memset |
| `__skb_push(skb, len)`(`:2809`) | `data -= len; len += len` | 在头部 prepend 协议头;`skb_push()`(`:2670`)检查 `data < head` 则 `skb_under_panic()` |
| `__skb_pull(skb, len)`(`:2830`) | `len -= len; BUG_ON(len < data_len); data += len` | 剥掉外层头;`skb_pull_inline()` 先判 `len > skb->len` |
| `skb_reserve(skb, len)`(`:2925`) / `__skb_trim(skb, len)`(`:3345`) | 前者 `data += len; tail += len`(只对空 skb 做);后者 `len = len; set_tail_pointer(len)`(**仅线性**) | 分配后预留 headroom;`skb_trim()`(`:2729`)先判 `skb->len > len` |
| `__pskb_trim(skb, len)`(`:3352`)/`___pskb_trim()`(`net/core/skbuff.c:2739`) | 线性部分同上;非线性部分:先 `pskb_expand_head` 去克隆,再从后往前把超出的 frags `skb_frag_unref()`、截断跨界的 frag、对 `frag_list` 成员递归 `pskb_trim()`(共享成员先 clone) | `pskb_trim()`(`:3360`)是最常用的"截断到 len";`pskb_trim_unique()`(`:3375`)断言不会失败(调用者保证非 clone) |
| `pskb_trim_rcsum(skb, len)`(`:4144`)→`pskb_trim_rcsum_slow()`(`net/core/skbuff.c:2849`) | 在 trim 前把被截掉部分的校验和从 `skb->csum` 里减掉(`CHECKSUM_COMPLETE`),或检查 `CHECKSUM_PARTIAL` 的字段还在头里 | 接收路径用,否则 trim 后校验和失效 |
| `skb_pull_rcsum()`(`:4714`)/`skb_push_rcsum()`(`include/linux/skbuff.h:4126`) | pull/push 后用 `skb_postpull_rcsum`/`skb_postpush_rcsum` 增量修正 `CHECKSUM_COMPLETE` 的 csum | 接收路径剥/push 头时用 |
| `pskb_may_pull(skb, len)`(`:2864`)→`pskb_may_pull_reason()`(`:2843`) | `len <= headlen` 直接通过;`len > skb->len` 返回 `PKT_TOO_SMALL`;否则 `__pskb_pull_tail(skb, len - headlen)` | **"保证前 len 字节在线性区"**;`pskb_pull()`(`:2869`)再顺手 pull;`pskb_network_may_pull()`(`:3277`)按 network header 偏移换算 |
| `__pskb_pull_tail(skb, delta)`(`net/core/skbuff.c:2893`) | 把 frags 的前 delta 字节**复制**进线性区尾部(空间不够或 clone 时先 `pskb_expand_head(skb, 0, eat + 128)`),然后:整块被吃掉的 frag `skb_frag_unref`,被吃掉一部分的 frag `skb_frag_off_add` + `skb_frag_size_sub`;若 frag_list 也被波及,逐个 `pskb_pull()`,共享的成员先 clone;最后 `tail += delta; data_len -= delta` | 唯一会真正搬数据的 pull;`skb_may_pull` 时代的所有警告(会改指针、会失败)都适用于它 |
| `__skb_linearize(skb)`(`include/linux/skbuff.h:4013`)/`skb_linearize()`(`:4025`)/`skb_linearize_cow()`(`:4050`) | `__pskb_pull_tail(skb, skb->data_len)` / 非线性才做 / 非线性或 cloned 都做 | 驱动不支持 SG、需要连续地址、`skb_cow_data` 的第一步 |
| `skb_copy_bits()`(`net/core/skbuff.c:3037`)/`skb_store_bits()`(`:3474`) | 顺序遍历线性区 → frags(`skb_frag_foreach_page` 逐页 `kmap_atomic`,兼容高端存与复合页)→ frag_list(递归) | 对 skb 做"按偏移读/写"的通用原语;`offset` 可以是负数(读 headroom,`skb_copy()` 用);frags 含不可读 net_iov 时返回 `-EFAULT`(`skb_frags_readable()`,`include/linux/skbuff.h:1875`) |
| `skb_ensure_writable(skb, write_len)`(`net/core/skbuff.c:6465`) | `pskb_may_pull` + 若 cloned 且 `!skb_clone_writable()` 则 `pskb_expand_head` | 替代老的 `skb_make_writable` |

协议头指针族:`skb_reset_transport_header()`/`skb_set_transport_header(off)`/`skb_transport_header()`(`include/linux/skbuff.h:3080`/`:3111`/`:3074`)及 network/mac 与三个 `inner_*` 版本,内部都是"记录 `data - head` 的偏移"或"`head + 偏移` 取指针",偏移类型是 `u16`,所以 `_careful` 变体会检查截断。`pskb_expand_head()` 之后所有指向头部的指针都会变,这就是 `skb_headers_offset_update()`(`net/core/skbuff.c:2142`)存在的原因。

### 3.6 分段(GSO 软件分段)与合并

**`skb_segment(head_skb, features)`**(`net/core/skbuff.c:4843`)把一个大 skb(通常来自 GRO 或 TSO 请求但网卡不支持)按 `gso_size` 切成若干可以独立发送的段。流程:

1. 取 `mss = gso_size`(`GSO_BY_FRAGS` 表示"按 frag 边界切")、`doffset = data - mac_header`、`tnl_hlen`(隧道头长度);`SKB_GSO_DODGY`(来自用户态/虚拟机的不可信 gso_size)且 frag_list 成员带线性区时,关闭 `NETIF_F_SG` 退化为复制模式。
2. `sg = features & NETIF_F_SG`,`csum = can_checksum_protocol(features, proto)`;`NETIF_F_GSO_PARTIAL` 时只切掉超出 MSS 整数倍的部分(`partial_segs`),其余交给硬件继续分段。
3. `skb_orphan_frags()`,然后进入 `do { ... } while ((offset += len) < head_skb->len)`:
   - 每段长度 `len = min(剩余, mss)`;线性部分 `hsize = min(headlen - offset, len)`(SG 下)或整段(非 SG);
   - **frag_list 直通快路径**:当 head 的线性部分已被吃完、且 frag_list 的当前成员恰好对齐到段边界(`skb_headlen(list_skb) == len || sg`),直接 `skb_clone(list_skb)` 整段作为输出段,再 `pskb_trim()` 到 `len`、`skb_cow_head()` 腾出头部空间、`__skb_push(doffset)` 把 mac 头留出来;
   - 否则 `__alloc_skb(hsize + doffset + headroom)` 新建段,`skb_reserve` + `__skb_put(doffset)`,拷贝隧道/mac 头(`skb_copy_from_linear_data_offset(head_skb, -tnl_hlen, ...)`);
   - 非 SG:用 `skb_copy_bits()`/`skb_copy_and_csum_bits()` 把整段**复制**进线性区;SG:复制 `hsize` 字节,其余 frags 用 `*nskb_frag = *frag; __skb_frag_ref(nskb_frag)` **只加引用不复制**,跨界 frag 调整 `offset/size`;frags 用完就跳到下一个 frag_list 成员(`skb_orphan_frags` + `skb_zerocopy_clone` + 把成员的 `head_frag` 包装成 frag:`skb_head_frag_to_page_desc()`,`:4725`);
   - `__copy_skb_header(nskb, head_skb)` + `skb_headers_offset_update()`、`skb_reset_mac_len()`;无 csum 卸载时软件计算 `SKB_GSO_CB(nskb)->csum` 供协议层回填伪头。
4. `segs->prev = tail`(让 `validate_xmit_skb_list()` 不用遍历就知道尾);`partial_segs` 时回填每段的 `gso_size/gso_segs/gso_type`;最后若 `head_skb->destructor == sock_wfree`,把 `truesize/destructor/sk` **交换到最后一段** —— 内存记账总额不变,但只有最后一段释放时才扣 `sk_wmem_alloc`,避免中途出现负值。

**`skb_segment_list(skb, features, offset)`**(`:4737`)处理 `SKB_GSO_FRAGLIST` 这种由 `skb_gro_receive_list()` 生成的 skb:head 只含头部、frag_list 每个成员是一整段。它把 frag_list 成员逐个取出(共享的先 clone + unclone),`skb_push(-network_offset + offset)` 把网络头露出来,拷贝 head 里的隧道/mac 头到每个成员前面,`__copy_skb_header` 后把成员串成段链表;head 自身缩短为仅剩头部并 `skb_get()`。

**`skb_split(skb, skb1, len)`**(`:4289`):在 `len` 处把 skb 一分为二,前半留在 `skb`,后半放 `skb1`。`len < headlen` 走 `skb_split_inside_header()`(`:4218`,线性区尾部拷到 skb1,frags 整体移过去);否则 `skb_split_no_header()`(`:4240`),跨界那个 frag 用 `skb_frag_ref()` 多取一个引用后两边各改 `offset/size`。`skb_shift()`(`:4332`)是 TCP 用来把 `skb` 的尾部 frags "挪"到 `tgt` 末尾的原语(同页同偏移可合并则直接扩展 `size`)。

**`skb_try_coalesce(to, from, ...)`**(`:6242`):GRO 把 `from` 并入 `to` 的高速路径。能塞进 `to` 的 tailroom 就 `skb_copy_bits` 后返回(`delta_truesize = 0`);否则若 `from` 的线性区头部未被锁(`skb_head_is_locked()`),把 `from->head` 整块作为 `to` 的一个 frag(`skb_fill_page_desc(to, ..., virt_to_head_page(from->head), ...)`,`fragstolen = true`),再把 `from` 的 frags `memcpy` 过去;`from->pp_recycle` 时对每个 frag 调 `page_pool_ref_netmem()`(`skb_pp_frag_ref()`,`:1061`)。它明确拒绝混合 page_pool 与非 page_pool 的 skb(`to->pp_recycle != from->pp_recycle` 直接 false)。GRO 在设备层的整体流程见 [03-net-tx-rx.md](./03-net-tx-rx.md)。

**顺序读取接口** `skb_prepare_seq_read()`/`skb_seq_read()`(`:4461`/`:4498`):零拷贝地逐块遍历 skb(线性区 → 每个 frag 的 `kmap_atomic` 页 → frag_list 成员),每次返回一段连续内存的指针与长度,调用者用 `consumed` 告知进度;不需要时必须 `skb_abort_seq_read()`(`:4592`)释放 kmap。`skb_copy_seq_read()`(`:4613`)是它的"拷贝到缓冲区"包装。zerocopy sendpage 的 `skb_zerocopy_iter_*` 在本篇只提及。

### 3.7 队列与链表:`sk_buff_head`

| 接口 | 锁 | 说明 |
| ---- | -- | ---- |
| `__skb_queue_head_init(list)`(`include/linux/skbuff.h:2273`) | 无 | 只初始化 `next/prev/qlen`,**不碰 `lock`** —— 用于栈上临时队列或 `skb_queue_purge_reason()` 里的"中转队列" |
| `skb_queue_head_init(list)`(`:2287`) | 无 | `spin_lock_init` + 上面;常规初始化 |
| `skb_queue_head/tail()`(`net/core/skbuff.c:4147`/`:4168`) | `spin_lock_irqsave(&list->lock)` | 带锁入队;`__skb_queue_head/tail()`(`include/linux/skbuff.h:2435`/`:2452`)无锁版本 |
| `skb_dequeue()`/`skb_dequeue_tail()`(`:4029`/`:4049`) | 带锁 | `__skb_dequeue()`(`include/linux/skbuff.h:2484`)无锁 |
| `skb_unlink()`(`:4188`)/`__skb_unlink()`(`include/linux/skbuff.h:2464`) | 带锁 / 无锁 | 必须知道 skb 在哪个队列上 |
| `skb_append(old, newsk, list)`(`:4208`)→`__skb_queue_after()`(`include/linux/skbuff.h:2408`) | 带锁 | 插到 `old` 之后 |
| `skb_queue_purge_reason()`(`:4070`) | 持锁 `skb_queue_splice_init()` 到临时队列,**释放时不持锁** | 清空队列;`__skb_queue_purge_reason()`(`include/linux/skbuff.h:3449`)是调用者持锁的版本 |
| `skb_queue_splice()`/`_init()`/`_tail()`(`:2339`/`:2355`/`:2370`) | 无锁,调用者持两个队列的锁 | 把整个队列拼接到另一队列头/尾 |
| `skb_queue_empty()`(`:1909`)/`skb_queue_empty_lockless()`(`:1921`) | — | 后者用 `READ_ONCE`,与 `__skb_insert()` 里的 `WRITE_ONCE(next/prev/qlen)`(`:2306`)配对,允许在 `/proc` 等无锁场景探测 |
| `skb_queue_walk`/`_walk_safe`/`_reverse_walk`(`:4173`/`:4178`/`:4204`) | — | for 宏;`_safe` 版本先把 `next` 存进 `tmp`,允许循环体里 `kfree_skb(skb)` |

另有 `skb_queue_len()`(`:2246`)读 `qlen`,`skb_walk_frags(skb, iter)`(`:4229`)遍历 `frag_list`。`qlen` 和 `lock` 是 `sk_buff_head` 的全部"状态":`__skb_insert`/`__skb_unlink` 用 `WRITE_ONCE` 维护 `qlen`,因此队列本身的并发完全由 `list->lock` 保证;`__skb_*` 系列只是"调用者保证串行"的约定,没有任何隐式保护。

### 3.8 frags 页片段:填充与引用

| 接口 | 作用 |
| ---- | ---- |
| `skb_frag_fill_netmem_desc(frag, netmem, off, size)`(`include/linux/skbuff.h:2535`)/`skb_frag_fill_page_desc()`(`:2544`) | 只填 `skb_frag_t` 三个字段,不碰 skb |
| `__skb_fill_netmem_desc()`(`:2593`)/`skb_fill_netmem_desc()`(`:2625`)/`skb_fill_page_desc()`(`:2647`) | 填第 `i` 个 frag;后者额外 `nr_frags = i + 1`。**不取引用**;net_iov 会把 `skb->unreadable` 置 1,`page_is_pfmemalloc` 会传播到 `skb->pfmemalloc` |
| `skb_fill_page_desc_noacc()`(`:2664`) | 不处理 pfmemalloc 的变体(页不属于自己时) |
| `skb_add_rx_frag()`(`:2686`)→`skb_add_rx_frag_netmem()`(`:2674`) | 填 frag 并累加 `len/data_len/truesize`,RX 驱动把 page_pool 页片段挂到 skb 上就用它 |
| `skb_coalesce_rx_frag()`(`net/core/skbuff.c:897`) | 同一 frag 再追加 `size`(GRO 合并相邻 frag) |
| `skb_frag_size()`/`_set()`/`_add()`/`_sub()`(`include/linux/skbuff.h:372`-`:402`) | 读写 `len` |
| `skb_frag_off()`/`_add()`/`_set()`/`_copy()`(`:3656`-`:3686`) | 读写 `offset` |
| `skb_frag_netmem()`(`:3734`)/`skb_frag_page()`(`:3720`) | 取引用;`skb_frag_page()` 对 net_iov 返回 NULL |
| `skb_frag_address()`(`:3751`)/`skb_frag_address_safe()`(`:3766`) | `page_address(page) + offset`;后者还检查 `page_address` 非空(高端存) |
| `skb_frag_ref()`(`include/linux/skbuff_ref.h:30`)→`__skb_frag_ref()`(`:18`) | `get_netmem()` |
| `skb_frag_unref()`(`:89`)→`__skb_frag_unref()`(`:77`)→`skb_page_unref()`(`:60`) | `recycle && napi_pp_put_page()` 成功则回池,否则 `put_netmem()`;`skb_frag_unref()` 对 managed zerocopy(`SKBFL_MANAGED_FRAG_REFS`)直接跳过 |
| `skb_frag_try_ref()`(`:46`)/`skb_frags_try_ref()`(`:108`) | 用 `try_get_page()` 取引用,页引用数饱和时失败;`pskb_expand_head()`/`__pskb_copy_fclone()` 用它避免把 0 引用的页"复活" |
| `skb_can_coalesce()`(`include/linux/skbuff.h:4007`) | 新 frag 与第 `i-1` 个 frag 是否同页且地址连续,可合并 |
| `__skb_frag_dma_map()`(`:3816`) | frag 的 DMA 映射;net_iov 直接用预存的 `dma_addr` |

### 3.9 netmem 抽象:为什么要引入

在 6.x 之前,`skb_frag_t` 直接存 `struct page *`,page_pool 也只认 page。这带来两个问题:(1)支持 **devmem TCP**(把 dmabuf 导入作为 RX 缓冲区,`Documentation/networking/devmem.rst`)和 io_uring 注册内存时,这些内存没有 `struct page`,无法放进 frags;(2)page_pool 把 `pp_magic`/`pp`/`dma_addr`/`pp_ref_count` 覆盖在 `struct page` 的 `lru`/`mapping`/`index`/`private` 槽位上(`include/linux/mm_types.h:119-128`),这是专门为 page_pool 开的"后门",每加一种内存就得再借一次字段。

netmem 的解法是:**用 `unsigned long` + LSB tag 表示"page 或 net_iov"**,并抽出公共的 `struct netmem_desc`,让 page_pool、`skb_frag_ref/unref`、DMA 映射等代码只面对 `netmem_ref`:

```text
   netmem_ref (unsigned long)                struct netmem_desc            struct page(pp 页)
   ┌───────────────────────────┐             ┌──────────────────────┐      ┌──────────────────────┐
   │ LSB=0: struct page *      │ ──────────► │ _flags/pp_magic/pp/  │ ◄──► │ page->flags          │
   │ LSB=1: struct net_iov *   │             │ dma_addr/pp_ref_count│      │ page->pp_magic ...   │(偏移一致,static_assert)
   └───────────────────────────┘             └──────────────────────┘      └──────────────────────┘
          │ netmem_is_net_iov()                     ▲
          └─────────────────────────────────────────┘ struct net_iov { netmem_desc desc; type; owner; }
```

- **`net/core/netmem_priv.h`** 是 page_pool 与 skbuff 内部使用的私有层:`netmem_is_pp()`(`:24`)用 `pp_magic & PP_MAGIC_MASK == PP_SIGNATURE` 判断"是不是池里的页";`netmem_set_pp()`(`:29`)、`netmem_set_dma_addr()`(`:34`);`pp_magic` 的低位还编码了 DMA 映射在 `pool->dma_mapped` xarray 中的索引(`netmem_get_dma_index()`/`netmem_set_dma_index()`,`:40`/`:55`),这样不需要再占用 `struct page` 的其他字段。
- **可读性**:`netmem_address()` 对 net_iov 返回 NULL —— 这类内存 CPU 不可读,只能 DMA。因此 `__skb_fill_netmem_desc()` 遇到 net_iov 置 `skb->unreadable`,而 `skb_frags_readable()`(`include/linux/skbuff.h:1875`)为假时,`skb_copy_bits()`/`skb_seq_read()`/`pskb_trim_rcsum_complete()` 等会直接失败,而不是崩在 `page_address()` 上。`PP_FLAG_ALLOW_UNREADABLE_NETMEM` 要求驱动显式声明能处理这类内存。
- `CONFIG_NET_DEVMEM`(`net/Kconfig:69`)只影响 `net_is_devmem_iov()`(`include/net/netmem.h:367`)是否真正比较 `niov->type`,以及 `__get_netmem()`/`__put_netmem()`(`net/core/skbuff.c:7735`/`:7744`)对 devmem 引用计数的处理;netmem 本身不依赖它。

### 3.10 page_pool:创建、分配、回收、销毁

```mermaid
flowchart LR
    subgraph alloc["分配侧(单 CPU / NAPI,无锁)"]
        AC["alloc.cache"] -->|"count--"| FAST["__page_pool_get_cached()"]
        RR["ring(ptr_ring)"] -->|"refill ≤64,NUMA 不符放回"| AC
        BU["__page_pool_alloc_netmems_slow()<br/>alloc_pages_bulk_node_memptr / alloc_pages_node"] -->|"DMA map + set_pp_info"| AC
    end
    subgraph free["回收侧(任意 CPU)"]
        PUT["page_pool_put_page()"] -->|"pp_ref_count 减到 0"| PG["__page_pool_put_page()"]
        PG -->|"page_ref == 1 && !pfmemalloc"| SYNC["dma_sync_for_device"]
        SYNC -->|"page_pool_napi_local()"| AC
        SYNC -->|"否则 producer_lock"| RR
        PG -->|"ref > 1 或 ring 满"| RET["page_pool_return_netmem()"]
    end
```

**创建**:`page_pool_create(params)`(`net/core/page_pool.c:373`)→ `page_pool_create_percpu(params, -1)`(`:341`)→ `kzalloc_node` + `page_pool_init()`(`:191`)。`page_pool_init` 的要点:校验 flags(`~PP_FLAG_ALL` 直接 `-EINVAL`)、`PP_FLAG_DMA_SYNC_DEV` 必须同时有 `DMA_MAP` 且 `max_len != 0`;`ring_qsize = pool_size ? min(pool_size, 16384) : 1024`;`ptr_ring_init`;`pages_state_release_cnt = 0`;`user_cnt = 1`;`xa_init_flags(&dma_mapped, XA_FLAGS_ALLOC1)`(索引 0 留作"未映射");`PP_FLAG_ALLOW_UNREADABLE_NETMEM` 时从 rxq 取 `mp_ops` 并调用其 `->init()`(内存提供者,`include/net/page_pool/memory_provider.h`);没有 mp 时 `order > MAX_PAGE_ORDER` 报错。随后 `page_pool_list()`(`net/core/page_pool_user.c:353`)把它登记到全局 xarray `page_pools` 并挂到 `netdev->page_pools`,发 `NETDEV_CMD_PAGE_POOL_ADD_NTF`。

**分配** `page_pool_alloc_netmems(pool, gfp)`(`net/core/page_pool.c:675`):
1. `__page_pool_get_cached()`(`:434`):`alloc.count` 非零就弹一个(`alloc_stat_inc(fast)`);
2. `page_pool_refill_alloc_cache()`(`:381`):ring 空则记 `empty` 返回 0;否则 `__ptr_ring_consume()` 最多 `PP_ALLOC_CACHE_REFILL`(4K 页 64)个,**每检查 `netmem_is_pref_nid()`**(NUMA 不匹配的页 `page_pool_return_netmem()` 放回伙伴系统并停止补货,记 `waive`),最后弹出最后一个(记 `refill`);
3. `__page_pool_alloc_netmems_slow()`(`:611`):`GFP_ATOMIC` 时强制 `__GFP_NOWARN`(收包 OOM 告警没意义);`order > 0` 走 `__page_pool_alloc_page_order()`(`:585`,带 `__GFP_COMP`);否则把 `alloc.cache` 清零后 `alloc_pages_bulk_node_memptr()` 一次要 64 个 order-0 页,逐个 `page_pool_dma_map()`(`:546`:`dma_map_page_attrs` + `page_pool_set_dma_addr_netmem()` + `page_pool_register_dma_index()` + sync for device)、`page_pool_set_pp_info()`(`:724`:写 `pp` 指针、`pp_magic |= PP_SIGNATURE`、`page_pool_fragment_netmem(netmem, 1)`)、`pages_state_hold_cnt++`,填回 cache 后弹出最后一个(记 `slow`)。有内存提供者时改走 `pool->mp_ops->alloc_netmems()`。

**页片段分配** `page_pool_alloc_frag_netmem(pool, &offset, size, gfp)`(`:1066`):一个池页被切成多份(适合 MTU 以下的包,省内存)。`size` 按 `dma_get_cache_alignment()` 与 `skb_shared_info` 对齐;当前 `frag_page` 剩余不够就 `page_pool_drain_frag()`(`:1035`)把旧页的 `BIAS_MAX` 偏差一次性减掉再回池/回收,然后 `page_pool_alloc_netmems()` 拿新页,`page_pool_fragment_netmem(netmem, BIAS_MAX)` 把 `pp_ref_count` 设成一个巨大基准值 —— 之后每个片段 `page_pool_unref_netmem(netmem, 1)` 只是减 1,而 drain 时减 `BIAS_MAX - frag_users`,这样一次原子操作就能"结清"整页。`helpers.h` 的 `page_pool_alloc_netmem()`(`include/net/page_pool/helpers.h:118`)按 `size << 1 > max_size` 自动在"整页"与"片段"之间选择。

**回收** `page_pool_put_page(pool, page, dma_sync_size, allow_direct)`(`include/net/page_pool/helpers.h:360`)→ `page_pool_put_netmem()`(`:331`)→ `page_pool_unref_and_test()`(`:325`,`pp_ref_count` 减 1 归零才继续)→ `page_pool_put_unrefed_netmem()`(`net/core/page_pool.c:912`)→ `__page_pool_put_page()`(`:840`):
- `__page_pool_page_can_be_recycled()`(`:826`):`page_ref_count == 1 && !page_is_pfmemalloc`(net_iov 恒真)。**pfmemalloc 页不回池** —— 那是紧急储备,必须尽快还给伙伴系统。
- 可回收:`page_pool_dma_sync_for_device()`(范围 `min(dma_sync_size, max_len)`,`dma_sync_size == -1` 表示整页);若 `allow_direct || page_pool_napi_local(pool)`(`:885`:在软中断里且 `pool->cpuid == smp_processor_id()` 或 `napi->list_owner` 是本 CPU)就 `page_pool_recycle_in_cache()`(`:812`,`alloc.cache` 满了记 `cache_full` 返回 false);否则把 netmem 返回给调用者;
- 调用者 `page_pool_put_unrefed_netmem()` 再试 `page_pool_recycle_in_ring()`(`:793`,`page_pool_producer_lock()` 后 `__ptr_ring_produce`,满了记 `ring_full`),仍失败则 `page_pool_return_netmem()`(`:766`:`__page_pool_release_netmem_dma()` unmap、`page_pool_clear_pp_info()`、`put_page()`、`pages_state_release_cnt++`;有 mp 时交给 `->release_netmem()`)。
- 不可回收(ref > 1,驱动还在用同一页的其他片段):记 `released_refcnt`,直接 `page_pool_return_netmem()`。
- 批量版 `page_pool_put_netmem_bulk()`(`:983`):XDP_REDIRECT 的发送完成路径用,按所属 pool 分组后 `page_pool_recycle_ring_bulk()`(`:936`)在 producer 锁内批量入 ring。
- `page_pool_inflight(pool, strict)`(`:705`):`pages_state_hold_cnt - pages_state_release_cnt`(u32 序列号算法),`strict` 时为负则 WARN。

**销毁** `page_pool_destroy(pool)`(`:1299`):`page_pool_put()` 把 `user_cnt` 减到 0 才继续;`page_pool_disable_direct_recycling()`(`:1281`:`cpuid = -1`、`napi = NULL`)、`page_pool_free_frag()`(`:1053`);`page_pool_release()`(`:1196`)→ `page_pool_scrub()`(`:1163`:清空 `alloc.cache`,关掉 `dma_sync` 并 `synchronize_net()`,遍历 `dma_mapped` xarray unmap 所有仍在池里的页,最后 `page_pool_empty_ring()`)+ 取 producer 锁保证生产者退出 + `page_pool_inflight(strict)`;inflight 为 0 才 `__page_pool_destroy()`(`:1135`),否则 `schedule_delayed_work(&pool->release_dw, DEFER_TIME = 1s)`,由 `page_pool_release_retry()`(`:1212`)反复重试,每 60s 打一次 "stalled pool shutdown" 警告。

**统计**:`CONFIG_PAGE_POOL_STATS` 下 `alloc_stats`(在池里,软中断内加)与 `recycle_stats`(percpu),`page_pool_get_stats()`(`:88`)汇总;导出途径是 netdev generic netlink 族(`netdev_nl_page_pool_stats_get_doit`,`net/core/page_pool_user.c:186`;池列表 `netdev_nl_page_pool_get_doit`,`:332`;规格见 `Documentation/netlink/specs/netdev.yaml`),`page_pool_ethtool_stats_get*()` 是标注为 deprecated 的驱动接口。**没有 `/proc/net/page_pool`**(已核实 `net/core/net-procfs.c` 只导出 `dev`/`softnet_stat`/`ptype`)。`page_pool_update_nid()`(`:1323`)在驱动发现 NUMA 节点变化时更新 `p.nid` 并把 `alloc.cache` 全部放回,下一次 refill 才会按新节点补货。

### 3.11 skb 与 page_pool 的结合

驱动侧(virtio-net 为例,`drivers/net/virtio_net.c:3147-3179`):

```c
struct page_pool_params pp_params = { 0 };
pp_params.order = 0;
pp_params.pool_size = virtqueue_get_vring_size(rq->vq);
pp_params.nid = dev_to_node(vi->vdev->dev.parent);
pp_params.netdev = vi->dev;
pp_params.napi = &rq->napi;
pp_params.flags = PP_FLAG_DMA_MAP | PP_FLAG_DMA_SYNC_DEV;
pp_params.dma_dir = DMA_FROM_DEVICE;
pp_params.max_len = PAGE_SIZE;
rq->page_pool = page_pool_create(&pp_params);
```

收包时 `page_pool_dev_alloc_va()` 拿缓冲区交给 DMA,NAPI 里 `build_skb()`/`napi_build_skb()` 包成 skb,然后 **`skb_mark_for_recycle(skb)`**(`include/linux/skbuff.h:5469`)置 `pp_recycle = 1`(`drivers/net/virtio_net.c:2000`)。多缓冲(XDP multi-buffer)则用 `skb_add_rx_frag()` 把各段挂到 frags 上。

释放时回到 §3.3 的 `skb_release_data()`:

- 头部:`skb_free_head()` → `skb_pp_recycle(skb, head)`(`net/core/skbuff.c:1044`)→ `napi_pp_put_page(page_to_netmem(virt_to_page(head)))`;
- frags:`__skb_frag_unref(&frags[i], skb->pp_recycle)` → `skb_page_unref(netmem, recycle)` → `napi_pp_put_page(netmem)`(`:1030`):`netmem_compound_head()` 后用 `netmem_is_pp()` 判断,是池页就 `page_pool_put_full_netmem(pool, netmem, false)`(`allow_direct = false` 只是不强制直接回收;`page_pool_put_unrefed_netmem()` 会再用 `page_pool_napi_local()` 判断当前是否在消费者 NAPI 上下文,是才进 `alloc.cache`,否则进 ring),返回 true 表示已回池;否则 `put_netmem()`。

反向路径 `skb_pp_cow_data(pool, &skb, headroom)`(`net/core/skbuff.c:942`)/`skb_cow_data_for_xdp()`(`:1019`):当 skb 的缓冲区不是 page_pool 页(比如 XDP 需要对半页做 headroom 调整),用 `page_pool_dev_alloc_va()` + `napi_build_skb()` 新建一个可回收 skb,`skb_copy_bits()` 把数据(含 frags/frag_list)复制过去,`skb_mark_for_recycle()` 后替换 `*pskb`,供 XDP 多缓冲路径使用。驱动如何注册 page_pool 作为 XDP 内存模型(`xdp_rxq_info_reg_mem_model()`、`xdp_init_buff()`)见 [14-net-xdp.md](./14-net-xdp.md) 与 [02-net-device.md](./02-net-device.md)。

### 3.12 其他:`skb_orphan`、`skb_set_owner_*`、`skb_ext`

- `skb_orphan(skb)`(`include/linux/skbuff.h:3403`):若有 `destructor` 就调用并清 `destructor`/`sk`,把 skb 从 socket 的记账里摘出来;`skb_orphan_frags()`(`:3423`)/`skb_orphan_frags_rx()`(`:3433`)只对 zerocopy skb 做事(调 `skb_copy_ubufs()`),`SKBFL_DONT_ORPHAN` 可让发送方向的克隆跳过。
- `skb_set_owner_w(skb, sk)`(`net/core/sock.c:2752`):`skb_orphan` 后设 `sk`、`destructor = sock_wfree`、`sk_wmem_alloc += truesize`;`skb_set_owner_r()`(`include/net/sock.h:2489`)同理但用 `sock_rfree` 与 `sk_rmem_alloc`。释放时 `skb_release_head_state()` 调 destructor 完成减账。发送队列管理(`skb_entail`、`sk_wmem_alloc`)见 [04-net-socket.md](./04-net-socket.md)/[09-net-tcp.md](./09-net-tcp.md)。
- `skb_ext`(`CONFIG_SKB_EXTENSIONS`,`include/linux/skbuff.h:5066`):按 `enum skb_ext_id`(`:5031`:`SKB_EXT_BRIDGE_NF`、`SKB_EXT_SEC_PATH`、`TC_SKB_EXT`、`SKB_EXT_MPTCP`、`SKB_EXT_MCTP`、`SKB_EXT_PSP`、`SKB_EXT_CAN`)分配的"可选附加块",`skb->active_extensions` 位图记录哪些 id 有效,`skb_ext_add()`(`net/core/skbuff.c:7445`)按需追加(需要 CoW),`__copy_skb_header()` 用 `__skb_ext_copy()` 跨克隆共享。

## 4. 关键代码走读

### 4.1 `net/core/skbuff.c:674(__alloc_skb)`

```c
struct sk_buff *__alloc_skb(unsigned int size, gfp_t gfp_mask, int flags, int node)
{
	struct sk_buff *skb = NULL;
	u8 *data;

	if (sk_memalloc_socks() && (flags & SKB_ALLOC_RX))
		gfp_mask |= __GFP_MEMALLOC;
	/* ... SKB_ALLOC_FCLONE: 从 skbuff_fclone_cache 取壳子,见 §3.2 */
	if (flags & SKB_ALLOC_NAPI) {
		skb = napi_skb_cache_get(true);		/* 失败直接返回 NULL */
	} else if (!in_hardirq() && !irqs_disabled()) {
		local_bh_disable();
		skb = napi_skb_cache_get(false);
		local_bh_enable();
	}
	if (!skb) {
		/* 指定了非本节点的 node 时也直接走这里 */
		skb = kmem_cache_alloc_node(net_hotdata.skbuff_cache,
					    gfp_mask & ~GFP_DMA, node);
		if (unlikely(!skb))
			return NULL;
	}
	skbuff_clear(skb);
	data = kmalloc_reserve(&size, gfp_mask, node, skb);
	if (unlikely(!data)) {
		kmem_cache_free(net_hotdata.skbuff_cache, skb);
		return NULL;
	}
	__finalize_skb_around(skb, data, size);
	return skb;	/* fclone 分支另置 skb->fclone |= SKB_FCLONE_ORIG, fclone_ref = 1 */
}
```

- `SKB_ALLOC_RX` + `sk_memalloc_socks()`:只有存在 `SOCK_MEMALLOC` socket(swapon 场景)时才允许动用 `__GFP_MEMALLOC` 储备,否则 `kmalloc_reserve` 的第二次尝试会被 `gfp_pfmemalloc_allowed()` 拒绝。
- 源码在取 per-CPU 缓存之前还有一步 `node != NUMA_NO_NODE && node != numa_mem_id()` 即 `goto fallback`(直接走 slab):per-CPU 缓存里的壳子来自本节点,跨节点请求不能用。
- `!in_hardirq() && !irqs_disabled()`:NAPI 缓存用 `local_lock_nested_bh()`(非 RT 就是 `preempt_disable`)保护,只能在 BH 关闭下访问;硬中断里不能 `local_bh_disable()`,所以退回 slab。
- `gfp_mask & ~GFP_DMA`:壳子不需要在 DMA 区。

### 4.2 `net/core/skbuff.c:1100(skb_release_data)`

```c
static void skb_release_data(struct sk_buff *skb, enum skb_drop_reason reason)
{
	struct skb_shared_info *shinfo = skb_shinfo(skb);
	int i;

	if (!skb_data_unref(skb, shinfo))
		goto exit;

	if (skb_zcopy(skb)) {
		bool skip_unref = shinfo->flags & SKBFL_MANAGED_FRAG_REFS;

		skb_zcopy_clear(skb, true);
		if (skip_unref)
			goto free_head;
	}

	for (i = 0; i < shinfo->nr_frags; i++)
		__skb_frag_unref(&shinfo->frags[i], skb->pp_recycle);

free_head:
	if (shinfo->frag_list)
		kfree_skb_list_reason(shinfo->frag_list, reason);

	skb_free_head(skb);
exit:
	skb->pp_recycle = 0;
}
```

- `skb_data_unref()` 返回 false 表示还有别的 clone 共享这份数据,什么都不做就退出 —— frags 的引用由最后一个 clone 负责。
- zerocopy 的 `SKBFL_MANAGED_FRAG_REFS`:页引用由 `ubuf_info` 管理,`skb_zcopy_clear()` 触发 `complete()` 回调后**不能**再逐个 unref,所以跳过 frags 循环直接 `free_head`。
- `kfree_skb_list_reason(frag_list)` 用同一个 `reason`,drop monitor 能把整条子链表归因到同一原因。
- 末尾无条件 `pp_recycle = 0`:`__skb_clone()` 会复制该位,但回收职责只能由一个 skb 承担。不是最后一个 clone 的 skb 走 `exit` 退出并被清零,之后它若单独释放某个 frag(如 `pskb_trim()` → `skb_frag_unref()`)就不会把别人还在引用的页回池;最后一个 clone 在清零**之前**已经带着 `pp_recycle = 1` 跑完了 frags 循环,回收由它完成。

### 4.3 `net/core/skbuff.c:1614(__skb_clone)` 与 `:2112(skb_clone)`

```c
static struct sk_buff *__skb_clone(struct sk_buff *n, struct sk_buff *skb)
{
#define C(x) n->x = skb->x

	n->next = n->prev = NULL;
	n->sk = NULL;
	__copy_skb_header(n, skb);

	C(len);
	C(data_len);
	C(mac_len);
	n->hdr_len = skb->nohdr ? skb_headroom(skb) : skb->hdr_len;
	n->cloned = 1;
	n->nohdr = 0;
	n->peeked = 0;
	C(pfmemalloc);
	C(pp_recycle);
	n->destructor = NULL;
	C(alloc_cpu);
	C(tail); C(end); C(head); C(head_frag); C(data); C(truesize);
	refcount_set(&n->users, 1);

	atomic_inc(&(skb_shinfo(skb)->dataref));
	skb->cloned = 1;

	return n;
#undef C
}
```

- `n->sk = NULL; n->destructor = NULL`:克隆体**不继承** socket 归属和析构回调 —— 记账仍在原始 skb 上,否则 `sock_wfree` 会被调用两次。
- `hdr_len = nohdr ? headroom : hdr_len`:原始 skb 若已 `__skb_header_release()`(TCP 载荷引用),克隆体拿到整个 headroom 作为可写头部长度。
- `atomic_inc(&dataref)` 与 `skb->cloned = 1`:两边都标 `cloned`,这样原始 skb 后续再改头也会触发 `pskb_expand_head()`。
- `skb_clone()` 的 fclone 快路径(`:2121-2127`)只在 `fclone_ref == 1` 时成立:如果伴生体已经被用掉又释放,`fclone_ref` 会在 `kfree_skbmem()` 里减回 1,此时又能复用 —— 所以判断的是引用计数而不是"用过没有"。

### 4.4 `net/core/skbuff.c:2315(pskb_expand_head)`

```c
int pskb_expand_head(struct sk_buff *skb, int nhead, int ntail, gfp_t gfp_mask)
{
	unsigned int osize = skb_end_offset(skb);
	unsigned int size = osize + nhead + ntail;
	u8 *data;

	data = kmalloc_reserve(&size, gfp_mask, NUMA_NO_NODE, NULL);
	if (!data)
		goto nodata;
	size = SKB_WITH_OVERHEAD(size);

	/* 只拷 [head, tail) 与 shinfo 的前缀(到 frags[nr_frags]) */
	memcpy(data + nhead, skb->head, skb_tail_pointer(skb) - skb->head);
	memcpy((struct skb_shared_info *)(data + size), skb_shinfo(skb),
	       offsetof(struct skb_shared_info, frags[skb_shinfo(skb)->nr_frags]));

	if (skb_cloned(skb)) {
		/* 先给 frags 取引用(zerocopy/frag_list 同理),再释放旧的共享引用 */
		if (skb_orphan_frags(skb, gfp_mask) || !skb_frags_try_ref(skb))
			goto nofrags;
		skb_release_data(skb, SKB_CONSUMED);
	} else {
		skb_free_head(skb);
	}
	/* ... 修正 head/data/end/tail 与协议头偏移;cloned/hdr_len/nohdr 清零 */
	atomic_set(&skb_shinfo(skb)->dataref, 1);
	if (!skb->sk || skb->destructor == sock_edemux)
		skb->truesize += size - osize;
	return 0;	/* nofrags: skb_kfree_head(data); nodata: return -ENOMEM */
}
```

- `BUG_ON(skb_shared(skb))`:壳子被 `skb_get()` 共享时不允许换数据区(另一个持有者的 `head` 指针会悬空),调用者应先 `skb_clone()`。
- 拷贝 shinfo 时用 `offsetof(..., frags[nr_frags])`,只拷实际用到的 frags,而 `frags[]` 必须是最后一个字段正是为了让这个前缀拷贝成立。
- 克隆的情况下先给 frags/zerocopy/frag_list **各加一个引用**,再 `skb_release_data()` 减掉对旧数据区的共享引用 —— 新 shinfo 是旧 shinfo 的拷贝,但引用是独立重新获取的,所以旧数据区归零释放时不会把新 skb 的 frags 放掉。`skb_frags_try_ref()` 用 `try_get_page()` 防止引用数已经归零的页被重新激活。
- 被注释省略的指针修正段里,64 位平台的 `off` 在设置完 `data` 后被改写为 `nhead`:`tail` 是相对 `head` 的偏移,新 head 前移了 `nhead`,偏移只需加 `nhead`;32 位平台 `tail` 是绝对指针,所以用真正的地址差。`truesize` 只在 skb 不属于 socket(或 destructor 是 `sock_edemux`)时更新,否则 `sk_wmem_alloc` 的账就对不上。

### 4.5 `net/core/skbuff.c:2893(__pskb_pull_tail)`:唯一真正搬数据的 pull

`pskb_may_pull_reason()`(`include/linux/skbuff.h:2843`)只是三段判断:`len <= skb_headlen()` 直接通过;`len > skb->len` 返回 `SKB_DROP_REASON_PKT_TOO_SMALL`;否则 `__pskb_pull_tail(skb, len - skb_headlen(skb))`,失败返回 `NOMEM`。入口处的 `skb_might_realloc()` 是 `CONFIG_FAIL_SKB_REALLOC` 的故障注入点(见 §5)。真正的工作在后者:

```c
void *__pskb_pull_tail(struct sk_buff *skb, int delta)
{
	int i, k, eat = (skb->tail + delta) - skb->end;	/* 入口先检查 skb_frags_readable() */
	if (eat > 0 || skb_cloned(skb)) {	/* 空间不够或是 clone:先扩容 */
		if (pskb_expand_head(skb, 0, eat > 0 ? eat + 128 : 0, GFP_ATOMIC))
			return NULL;
	}
	BUG_ON(skb_copy_bits(skb, skb_headlen(skb), skb_tail_pointer(skb), delta));
	eat = delta;
	k = 0;
	for (i = 0; i < skb_shinfo(skb)->nr_frags; i++) {
		int size = skb_frag_size(&skb_shinfo(skb)->frags[i]);
		if (size <= eat) {			/* 整块吃掉:直接放引用 */
			skb_frag_unref(skb, i);
			eat -= size;
		} else {				/* 只吃掉前 eat 字节 */
			skb_frag_t *frag = &skb_shinfo(skb)->frags[k];
			*frag = skb_shinfo(skb)->frags[i];
			if (eat) {
				skb_frag_off_add(frag, eat);
				skb_frag_size_sub(frag, eat);
				eat = 0;
			}
			k++;
		}
	}
	skb_shinfo(skb)->nr_frags = k;
	skb->tail += delta; skb->data_len -= delta;
	return skb_tail_pointer(skb);	/* data_len 归零时还会 skb_zcopy_clear() */
}
```

- 先按需扩容 `eat + 128`(多留 128 字节减少下一次扩容),然后用 `skb_copy_bits()` 从 frags 拷 `delta` 字节到线性区尾部 —— 这就是"pull 会搬数据"的地方。
- frags 原地压缩(`k <= i`):整块吃掉的 frag 直接 `skb_frag_unref()`;只吃掉一部分的,`offset += eat`、`size -= eat`。源码里还有 `if (!i) goto end` 的提前退出:第一个 frag 就没被吃完时后面的都不用动。
- 最后 `tail += delta; data_len -= delta`,`skb_copy_bits()` 的"线性区"自然变长;若 `data_len` 归零顺手清掉 zerocopy 状态(已无线性外数据)。

### 4.6 `net/core/skbuff.c:4843(skb_segment)` 主循环骨架

```c
	do {
		len = gso_by_frags ? list_skb->len : min(head_skb->len - offset, mss);
		hsize = skb_headlen(head_skb) - offset;	/* 本段落在 head 线性区的部分 */

		if (hsize <= 0 && i >= nfrags && skb_headlen(list_skb) &&
		    (skb_headlen(list_skb) == len || sg)) {
			/* frag_list 直通:skb_clone(list_skb) → pskb_trim(len)
			 * → skb_cow_head(doffset + headroom) → __skb_push(doffset) */
			/* ... */
		} else {
			if (hsize < 0)
				hsize = 0;
			if (hsize > len || !sg)		/* 非 SG:整段放进线性区 */
				hsize = len;
			nskb = __alloc_skb(hsize + doffset + headroom, GFP_ATOMIC,
					   skb_alloc_rx_flag(head_skb), NUMA_NO_NODE);
			skb_reserve(nskb, headroom);
			__skb_put(nskb, doffset);		/* 先留出隧道 + mac 头的位置 */
		}
		/* 串段:segs 为链表头,tail 为尾 */
		__copy_skb_header(nskb, head_skb);
		skb_headers_offset_update(nskb, skb_headroom(nskb) - headroom);
		skb_reset_mac_len(nskb);
		skb_copy_from_linear_data_offset(head_skb, -tnl_hlen,
						 nskb->data - tnl_hlen,
						 doffset + tnl_hlen);
		/* SG:复制 hsize 字节,其余 frags 用 __skb_frag_ref() 只加引用;非 SG:skb_copy_bits() 整段 */
	} while ((offset += len) < head_skb->len);
	segs->prev = tail;	/* 借用 prev 存尾指针 */
	/* ... partial_segs 回填 gso_*;sock_wfree 归属交换到最后一段 */
```

- `offset` 是相对 `mac_header` 的段起点,`doffset` 是 `data` 到 mac 头的距离;每段都把 `[data - tnl_hlen, data + doffset)` 这段隧道 + mac 头拷过去(所以 `skb_reserve(headroom)` + `__skb_put(doffset)` 先把这段空间留出来)。
- 段与段之间用 `next` 串成单向链表(`prev` 不维护),`segs->prev = tail` 借用 `prev` 存尾指针,是内核里常见的"不额外分配"技巧;`validate_xmit_skb_list()` 直接取尾做批量处理。
- `hsize = headlen - offset` 可能为负(head 的线性区已切完),此时 SG 下段完全由 frags 组成;非 SG 时 `hsize = len` 整段复制。frag 直通分支要求 `skb_headlen(list_skb) == len || sg`:非 SG 时 frag_list 成员必须恰好等于一段,否则无法整段复用。

### 4.7 `net/core/page_pool.c:840(__page_pool_put_page)` 与 `:912(page_pool_put_unrefed_netmem)`

```c
static __always_inline netmem_ref
__page_pool_put_page(struct page_pool *pool, netmem_ref netmem,
		     unsigned int dma_sync_size, bool allow_direct)
{
	lockdep_assert_no_hardirq();

	if (likely(__page_pool_page_can_be_recycled(netmem))) {
		page_pool_dma_sync_for_device(pool, netmem, dma_sync_size);
		if (allow_direct && page_pool_recycle_in_cache(netmem, pool))
			return 0;
		return netmem;
	}
	recycle_stat_inc(pool, released_refcnt);
	page_pool_return_netmem(pool, netmem);
	return 0;
}

void page_pool_put_unrefed_netmem(struct page_pool *pool, netmem_ref netmem,
				  unsigned int dma_sync_size, bool allow_direct)
{
	if (!allow_direct)
		allow_direct = page_pool_napi_local(pool);

	netmem = __page_pool_put_page(pool, netmem, dma_sync_size, allow_direct);
	if (netmem && !page_pool_recycle_in_ring(pool, netmem)) {
		recycle_stat_inc(pool, ring_full);
		page_pool_return_netmem(pool, netmem);
	}
}
```

- 返回 `netmem_ref` 表示"这页可以进 ring",返回 0 表示"已处理(进了 cache 或已释放)";这种用返回值表达去向的写法避免了在锁内做判断。
- `lockdep_assert_no_hardirq()`:`page_pool_recycle_in_cache()` 改 `alloc.cache` 没有锁,靠的是"硬中断不可能,且 `page_pool_napi_local()` 确认在消费者 CPU 上"这个前提;RT 内核软中断可被抢占,所以 `page_pool_napi_local()` 在 `PREEMPT_RT` 下直接返回 false。
- `dma_sync_for_device` 在**回池时**做而不是取出时做:因为页从 DMA 回来后 CPU 读写会污染 cache,下次交给设备前必须 sync;而 `dma_sync_for_cpu` 是驱动在读完数据后的责任(`page_pool_dma_sync_for_cpu()`,`include/net/page_pool/helpers.h:471`)。
- `page_pool_return_netmem()` 之后不能再碰 `pool`:它可能释放了最后一页,从而让 `page_pool_release()` 完成 `__page_pool_destroy()`。

### 4.8 `net/core/page_pool.c:381(page_pool_refill_alloc_cache)`:补货时做 NUMA 过滤

```c
	do {
		netmem = (__force netmem_ref)__ptr_ring_consume(r);
		if (unlikely(!netmem))
			break;

		if (likely(netmem_is_pref_nid(netmem, pref_nid))) {
			pool->alloc.cache[pool->alloc.count++] = netmem;
		} else {
			/* NUMA mismatch: (1) release 1 page to page-allocator and
			 * (2) break out to fallthrough to alloc_pages_node.
			 */
			page_pool_return_netmem(pool, netmem);
			alloc_stat_inc(pool, waive);
			netmem = 0;
			break;
		}
	} while (pool->alloc.count < PP_ALLOC_CACHE_REFILL);

	if (likely(pool->alloc.count > 0)) {
		netmem = pool->alloc.cache[--pool->alloc.count];
		alloc_stat_inc(pool, refill);
	}
```

- NUMA 检查在**补货时**而不是分配时:一旦遇到不属于首选节点的页就放回伙伴系统并停止补货(`waive`),这样 `alloc.cache` 里永远是本节点页,慢路径的 `alloc_pages_bulk_node_memptr(pool->p.nid, ...)` 才有机会补上本节点页。net_iov 没有节点概念,`netmem_is_pref_nid()` 对它恒真。
- 入口处 `__ptr_ring_empty()` 无锁快速判空(ring 空直接去慢路径);一次最多搬 `PP_ALLOC_CACHE_REFILL` 个(4K 页 64,等于 NAPI budget),弹出最后一个返回,剩下的留给后续包。

### 4.9 `net/core/netmem_priv.h:24(netmem_is_pp)` 与 `include/net/netmem.h:265(netmem_to_nmdesc)`

```c
/* net/core/netmem_priv.h */
static inline unsigned long netmem_get_pp_magic(netmem_ref netmem)
{
	return netmem_to_nmdesc(netmem)->pp_magic & ~PP_DMA_INDEX_MASK;
}

static inline bool netmem_is_pp(netmem_ref netmem)
{
	return (netmem_get_pp_magic(netmem) & PP_MAGIC_MASK) == PP_SIGNATURE;
}

/* include/net/netmem.h */
static inline struct netmem_desc *netmem_to_nmdesc(netmem_ref netmem)
{
	void *p = (void *)((__force unsigned long)netmem & ~NET_IOV);

	if (netmem_is_net_iov(netmem))
		return &((struct net_iov *)p)->desc;

	return __pp_page_to_nmdesc((struct page *)p);
}
```

- 这两段合起来是 netmem 的核心:**先抹掉 LSB tag 得到裸指针,再按类型换算到公共的 `netmem_desc`**。对 page 来说 `__pp_page_to_nmdesc` 就是直接把 `struct page *` 转成 `struct netmem_desc *`,靠的是 §2.3 的偏移 `static_assert`;对 net_iov 来说取其第一个成员 `desc`。
- `pp_magic` 同时承载签名(高位)与 DMA 索引(低位 `PP_DMA_INDEX_MASK`),`netmem_get_pp_magic()` 取签名时要先把索引位清掉;`netmem_clear_pp_magic()` 会 WARN 如果索引位非零(说明 DMA 映射还没解除就清池信息)。
- `napi_pp_put_page()` 就是用 `netmem_is_pp()` 决定"回池"还是 `put_page()`;普通 `kmalloc`/`alloc_pages` 来的页 `pp_magic` 为 0,签名不匹配,自然走后者。

## 5. 配置与开关

| 配置 / 接口 | 作用 | 影响点 |
| ----------- | ---- | ------ |
| `CONFIG_SKB_EXTENSIONS`(`net/Kconfig:66`) | 启用 `skb->active_extensions`/`extensions` 字段与 `skbuff_ext_cache` | `skb_ext_add()`/`skb_ext_find()` 可用;`__copy_skb_header()` 复制扩展引用 |
| `CONFIG_PAGE_POOL`(`net/Kconfig:490`) | 编译 `page_pool.o`/`page_pool_user.o`(`net/core/Makefile:25`) | 关闭时 `skb_mark_for_recycle()` 为空、`page_pool_destroy()` 等为内联空函数、`napi_pp_put_page()` 不存在(`skb_page_unref()` 用 `#ifdef` 屏蔽) |
| `CONFIG_PAGE_POOL_STATS`(`net/Kconfig:493`,默认 n) | 分配/回收统计 | 热路径多几次自增;netlink 的 `PAGE_POOL_STATS_GET` 才有数据(否则 `-EOPNOTSUPP`) |
| `CONFIG_NET_DEVMEM`(`net/Kconfig:69`,`def_bool y`,依赖 `DMA_SHARED_BUFFER`+`PAGE_POOL`) | 设备内存(dmabuf)作为 RX 缓冲区 | `net_is_devmem_iov()` 真实判断类型;`__get_netmem()`/`__put_netmem()` 维护 devmem 引用 |
| `CONFIG_DEBUG_NET`(`net/Kconfig.debug:21`) | 通用网络健全性检查 | `DEBUG_NET_WARN_ON_ONCE`(硬中断里调 destructor、非软中断调 `napi_alloc_skb()` 等);`skb_unref()` 失去 `users == 1` 快路径;`skb_assert_len()` |
| `CONFIG_FAIL_SKB_REALLOC`(`lib/Kconfig.debug:2133`,依赖 `FAULT_INJECTION_DEBUG_FS`) | 强制 skb 重分配的故障注入 | `skb_might_realloc()` 在 `pskb_may_pull_reason()`/`pskb_trim()`/`pskb_trim_rcsum()` 入口被调用,命中则 `pskb_expand_head(skb, 0, 0, GFP_ATOMIC)` 把数据区搬走,暴露"调用者缓存了指向 skb 头部的指针"这类 bug(`net/core/skb_fault_injection.c:33`) |
| `fail_skb_realloc=` 启动参数 | 设置注入概率/间隔(`fail_skb_realloc_setup()`,`net/core/skb_fault_injection.c:42`) | 同上 |
| `/sys/kernel/debug/fail_skb_realloc/{probability,interval,times,space,verbose,task-filter,devname}` | 运行时调整;`devname` 可限定只对某个网卡生效(`:101`) | 同上 |
| `CONFIG_MAX_SKB_FRAGS`(`net/Kconfig:292`,17–45,默认 17) | `MAX_SKB_FRAGS`,即 `skb_shared_info.frags[]` 长度 | 大值提升 GRO/BIG TCP 效率,但每个 skb 的 `skb_shared_info` 变大,`build_skb()` 驱动内存开销上升 |
| `net.core.max_skb_frags`(sysctl,`net/core/sysctl_net_core.c:617`) | 运行时可调的 frags 上限,`[1, MAX_SKB_FRAGS]` | `net_hotdata.sysctl_max_skb_frags`,被 `skb_splice_from_iter()`(`net/core/skbuff.c:7634`)等按需读取 |
| `net.core.skb_defer_max`(sysctl,`:676`,默认 128,`net/core/hotdata.c:24`) | 延迟释放队列每 CPU 每节点的容量上限 | `skb_attempt_defer_free()`;写 0 通过 `proc_do_skb_defer_max()`(`:357`)打开静态键 `skb_defer_disable_key` 全局禁用延迟释放 |
| netdev generic netlink(`NETDEV_CMD_PAGE_POOL_GET`/`PAGE_POOL_STATS_GET`,`Documentation/netlink/specs/netdev.yaml`) | 查询池列表、inflight 与统计;`PAGE_POOL_ADD/CHANGE/DEL_NTF` 通知 | `net/core/page_pool_user.c`;用户态可用 `tools/net/ynl` 的 `yt --family netdev --dump page-pool-get` / `--do page-pool-stats-get`。**没有 `/proc/net/page_pool*`** |

## 6. 与其他模块的交互

- **[00-net-overview.md](./00-net-overview.md)**:sk_buff 在整个协议栈中的位置;本篇是所有后续篇章的词汇表。
- **[02-net-device.md](./02-net-device.md)**:`net_device` 的 `needed_headroom`/`needed_tailroom` 决定驱动对 skb 几何的要求;`netdev_alloc_skb()`/`napi_alloc_skb()` 的调用者;NAPI 与 `napi_consume_skb()` 的 budget 语义;page_pool 按 RX 队列一池一 NAPI 的约定。
- **[03-net-tx-rx.md](./03-net-tx-rx.md)**:`validate_xmit_skb()` 调 `skb_cow_head()`/`skb_segment()`;`dev_gro_receive()`/`napi_gro_receive()` 使用 `skb_try_coalesce()`;`dev_kfree_skb_irq()`/`dev_consume_skb_any()` 在驱动完成路径中的使用;`NET_RX_SOFTIRQ` 中的 `skb_defer_free_flush()` 与 `completion_queue` 释放。
- **[04-net-socket.md](./04-net-socket.md)** / **[09-net-tcp.md](./09-net-tcp.md)**:`skb_set_owner_w/r()`、`sock_wfree`/`sock_rfree` 与 `sk_wmem_alloc`/`sk_rmem_alloc` 记账;TCP 的 `alloc_skb_fclone()`、`__skb_header_release()` + `skb_clone()` 重传模型、`tcp_wfree`、`skb_shift()`、`pskb_trim()` 在接收窗口更新中的使用;UDP 的 `dev_scratch`。
- **[06-net-ip.md](./06-net-ip.md)**:`skb_pull_rcsum()`/`skb_push_rcsum()` 剥/push IP 头,`pskb_may_pull()` 在解析选项前的使用,IP 分片用 `rbnode`/`frag_list`。
- **[12-net-sched.md](./12-net-sched.md)**:`cb[]` 被 qdisc/classifier 使用,`skb_clone()` 用于 tc mirror/redirect,`skb->priority`/`tc_index`;netem 用 `rbnode`。
- **[13-net-netfilter.md](./13-net-netfilter.md)**:`_nfct`/`nf_reset_ct()`、`nf_trace`、`skb_ext` 的 `SKB_EXT_BRIDGE_NF`;`skb_clone()` 用于 NFQUEUE。
- **[14-net-xdp.md](./14-net-xdp.md)**:page_pool 作为 `MEM_TYPE_PAGE_POOL` 内存模型;`xdp_init_buff()`/`xdp_rxq_info_reg_mem_model()`;`skb_pp_cow_data()`、`page_pool_put_netmem_bulk()` 在 XDP_REDIRECT 中的角色;`skb->pp_recycle` 与 `xsk_destruct_skb`。
- **[05-net-netlink.md](./05-net-netlink.md)**:netdev generic netlink 族导出 page_pool 信息。
- 内存管理:[12-mm-buddy.md](../memory/12-mm-buddy.md) —— `alloc_pages_bulk_node_memptr()`、`__GFP_MEMALLOC`/`page_is_pfmemalloc()`、复合页与 `__GFP_COMP`、NUMA 节点;[13-mm-slub.md](../memory/13-mm-slub.md) —— `skbuff_cache`/`skbuff_fclone_cache`/`skbuff_small_head` 三个 `kmem_cache`、`kmem_cache_alloc_bulk()`/`kmem_cache_free_bulk()`、`SLAB_NO_MERGE`(`FLAG_SKB_NO_MERGE`)、`ksize()` 与 `kmalloc_size_roundup()`。
- 同步:[54-atomic-barrier.md](../sync/54-atomic-barrier.md) —— `refcount_t`(`users`、`fclone_ref`、`user_cnt`)、`atomic_t dataref` 与 `skb_unref()` 里 `smp_rmb()` 的配对、`atomic_long_t pp_ref_count` 与 `BIAS_MAX` 技巧、`ptr_ring` 的 producer 锁;[19-lock.md](../sync/19-lock.md) —— `sk_buff_head.lock` 的 `spin_lock_irqsave` 语义、`local_lock_nested_bh`;[20-rcu.md](../sync/20-rcu.md) —— `page_pool_dma_sync_for_device()` 在 `rcu_read_lock()` 下重读 `dma_sync` 与 `page_pool_scrub()` 的 `synchronize_net()` 配对。
- 中断:[08-softirq.md](../interrupt/08-softirq.md) —— NAPI 软中断上下文对 `napi_alloc_skb()`/`page_pool` 无锁缓存的前提;`NET_RX_SOFTIRQ` 中执行的延迟释放。
- 驱动:[22-driver-overview.md](../driver/22-driver-overview.md) —— 驱动模型视角下的 netdev 与 RX 队列。

## 7. 参考资料

- `Documentation/networking/skbuff.rst` —— `struct sk_buff` 几何、克隆与共享语义的官方说明(含 `dataref`/nohdr 设计)
- `Documentation/networking/netmem.rst` —— 驱动支持 netmem 的要求(不可读内存、`skb_mark_for_recycle` 约定)
- `Documentation/networking/page_pool.rst` —— page_pool API、快/慢路径与 ring 结构、监控接口
- `Documentation/networking/devmem.rst` —— devmem TCP(dmabuf 作为 RX 缓冲)的 netlink 接口与设计
- `Documentation/networking/checksum-offloads.rst` —— `CHECKSUM_PARTIAL`/`CHECKSUM_COMPLETE` 与 `skb_pull_rcsum()` 等的关系
- `Documentation/fault-injection/fault-injection.rst` —— `CONFIG_FAIL_SKB_REALLOC` 使用的通用故障注入框架
- `Documentation/netlink/specs/netdev.yaml` —— netdev generic netlink 规范(page-pool 命令与属性)
- 源码:`include/linux/skbuff.h`(kernel-doc 注释质量很高)、`net/core/skbuff.c`、`include/linux/skbuff_ref.h`、`include/net/netmem.h`、`net/core/netmem_priv.h`、`net/core/page_pool.c`、`include/net/page_pool/types.h`、`include/net/page_pool/helpers.h`、`net/core/page_pool_user.c`、`net/core/skb_fault_injection.c`
- 相关文档:[02-net-device.md](./02-net-device.md) —— 设备层与 NAPI;[03-net-tx-rx.md](./03-net-tx-rx.md) —— 收发主路径;[09-net-tcp.md](./09-net-tcp.md) —— TCP 对 sk_buff 的使用;[13-mm-slub.md](../memory/13-mm-slub.md) —— skbuff slab 缓存;[54-atomic-barrier.md](../sync/54-atomic-barrier.md) —— 引用计数与内存屏障
