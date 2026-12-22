# 12 零拷贝接收:io_uring zcrx

> **对应源码**:`io_uring/zcrx.c`、`io_uring/zcrx.h`、`io_uring/net.c`、`io_uring/register.c`、`io_uring/query.c`、`include/net/netmem.h`、`include/net/page_pool/types.h`、`net/core/page_pool.c`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9
> **辅助源码**:`include/net/page_pool/memory_provider.h`、`include/net/page_pool/helpers.h`、`include/uapi/linux/io_uring/zcrx.h`、`include/uapi/linux/io_uring/query.h`、`io_uring/memmap.c`、`io_uring/opdef.c`、`net/core/netdev_rx_queue.c`、`net/core/page_pool_user.c`、`net/ipv4/tcp.c`

## 1. 概述

io_uring zcrx(zero-copy RX,零拷贝接收)要解决的问题是:让网卡把 TCP **payload 直接 DMA 写进用户态提供的内存区**,内核协议栈只处理头部,数据不再经 `tcp_recvmsg()` 的 `copy_to_iter()` 搬到用户缓冲区。它与 AF_XDP 的"绕过协议栈"不同 —— zcrx 仍走完整的内核 TCP 栈,只是把"数据在哪儿"描述给用户:每个 zcrx CQE 携带 `{area_id, offset, len}`,用户从自己 mmap 好的 area 里直接读;用完后把描述符写回一条与内核共享的 refill queue(补充队列,下称 rq),内核再把这些缓冲区交还给驱动。

在 io_uring 中的位置:`IORING_OP_RECV_ZC` 是 `io_issue_defs[]` 中带 `pollin` 属性的 **multishot-only**(只允许一次提交、多次完成)网络操作码,`->prep()`/`->issue()`(`io_recvzc_prep()`/`io_recvzc()`)在 `io_uring/net.c`,与 [11-io-uring-net.md](./11-io-uring-net.md) 共用 socket 层;主体 `io_zcrx_recv()` 与整个子系统都在 `io_uring/zcrx.c`(1974 行)。ring 侧入口是 `IORING_REGISTER_ZCRX_IFQ`(创建 ifq 并绑定网卡 RX 队列)与 `IORING_REGISTER_ZCRX_CTRL`(导出 fd / 冲刷 rq / 事件 / 追加 area),由 `io_uring/register.c` 分发到 `io_register_zcrx()` 与 `io_zcrx_ctrl()`。

实现手段是**充当 page_pool 的 memory provider(内存提供者)**:`io_uring_pp_zc_ops` 把用户 area 切成固定大小的 `net_iov`(没有 `struct page` 的网络内存描述符)交给驱动的 page_pool,驱动像用普通页一样 DMA 收包,skb 的 frag 里是带标记的 `netmem_ref`;收包路径 `io_zcrx_recv_skb()` 作为 `read_descriptor_t` 的 actor 被 `tcp_read_sock()` 逐 skb 调用,对 payload frag 不拷贝、只投 CQE 并加引用。本篇按"数据结构 → 整体闭环 → 注册 → page_pool 钩子 → RECV_ZC 状态机 → 引用计数 → 导出/事件/注销 → 逐函数走读 → 配置 → 模块交互"展开。

## 2. 关键数据结构

### 2.1 `struct io_zcrx_ifq`:一个网卡 RX 队列对应的 zcrx 实例(`io_uring/zcrx.h:60`)

ifq(interface queue,接口队列)是整个子系统的中心对象:它既持有用户内存区,又是 page_pool 的 `mp_priv`,还被 `ctx->zcrx_ctxs` 以 `zcrx_id` 索引。

| 字段 | 含义 | 保护 / 说明 |
| --- | --- | --- |
| `areas[]` / `nr_areas` | `struct io_zcrx_area *` 数组及个数(上限 `ZCRX_MAX_AREAS`=1024,`io_uring/zcrx.c:39`) | "由 `->pp_lock`、`->alloc_lock`、`->rq.lock` 中任一个读保护";替换数组在 `io_zcrx_append_area()`(`io_uring/zcrx.c:472(io_zcrx_append_area)`)里同时持 `rq.lock` + `alloc_lock` |
| `niov_shift` | 单个 `net_iov` 大小的 log2:默认 `PAGE_SHIFT`,注册时 `rx_buf_len` 可要求更大(2 的幂且 ≥ PAGE_SIZE) | 第一个 area 决定后不再改变,后续 area 必须一致;`io_pp_zc_init()` 要求 `pp->p.order + PAGE_SHIFT == niov_shift` |
| `user` / `mm_account` | 记账用的 `user_struct` 与 `mm_struct`,从 `ctx->user`/`ctx->mm_account` 继承并加引用 | pin 页后 `io_account_mem()`(见 07 篇) |
| `kern_readable` | area 是否 CPU 可读:`!(area.flags & IORING_ZCRX_AREA_DMABUF)` | 为假时不允许拷贝回退,并关闭 page_pool 的 `dma_sync`/`dma_sync_for_cpu` |
| `rq` | refill queue(`struct zcrx_rq`,见 §2.4),独占缓存行 | |
| `alloc_lock` | 保护各 area 的 `freelist` 与 `areas` 指针替换,`spin_lock_bh` | 分配侧在驱动 softirq 中调用 |
| `if_rxq` | 绑定的网卡 RX 队列号,未绑定时为 -1 | `ZCRX_REG_NODEV` 时始终为 -1 |
| `dev` / `netdev` / `netdev_tracker` | DMA 设备(`netdev_queue_get_dma_dev()`,需 `get_device()`)、网卡设备(经 `netdev_hold()`) | `io_zcrx_ifq_free()` 断言释放时 `netdev == NULL` |
| `refs` | 内核内部引用:ring 本身 1 份 + 每个绑定它的 page_pool 1 份(`io_pp_zc_init()`)+ 导出 fd / 导入 ring 各 1 份 | 归零 → `io_zcrx_ifq_free()` |
| `user_refs` | "面向用户态的使用者":初始 1,`zcrx_export()`/`import_zcrx()` 各 +1 | 归零 → `io_close_queue()` + `io_zcrx_scrub()`(`zcrx_unregister_user()`) |
| `pp_lock` | "Page pool and net configuration lock, can be taken deeper in the net stack",mutex | 保护 area 创建/映射、netdev 绑定与解绑 |
| `rq_region` | rq 所在的 `struct io_mapped_region`,可按 `IORING_MAP_OFF_ZCRX_REGION` mmap | `io_uring/memmap.h:6` |
| `ctx_lock` / `master_ctx` | 事件通知的目标 ring;`zcrx_set_ring_ctx()` 只允许设置一次 | `percpu_ref_get(&ctx->refs)` |
| `allowed_notif_mask` / `fired_notifs` / `notif_data` / `notif_stats` | 用户请求的事件类型位图、已触发位图、通知 CQE 的 `user_data`、`struct zcrx_stats` 在 rq 区域内的地址 | §3.7 |

### 2.2 `struct io_zcrx_area` 与 `struct io_zcrx_mem`:用户内存区(`io_uring/zcrx.h:31`、`:17`)

| 字段 | 含义 |
| --- | --- |
| `nia` | 内嵌的 `struct net_iov_area`(`include/net/netmem.h:101`):`niovs[]` 数组、`num_niovs`、`base_virtual`;page_pool/驱动通过 `net_iov_owner()` 从 niov 反查到它 |
| `ifq` | 所属 ifq |
| `user_refs[]` | **每个 niov 一个 `atomic_t`**,记录"投给用户态且尚未归还"的次数;`io_get_user_counter()`(`io_uring/zcrx.c:382(io_get_user_counter)`)按 `net_iov_idx()` 取 |
| `is_mapped` | 是否已完成 DMA 映射(有 `ifq->dev` 时置真) |
| `area_id` | 区域编号,被编码进 CQE/rqe 偏移的高 16 位(`zcrx_area_id_to_token()`) |
| `free_count` / `freelist[]` | 空闲 niov 索引栈,由 `ifq->alloc_lock` 保护 |
| `mem` | `struct io_zcrx_mem`:`size`、`is_dmabuf`、`pages[]`(pin 住的页数组)、`nr_folios`、`page_sg_table`、`account_pages`(按 folio 去重后的记账页数)、`sgt`(当前使用的散列表)、`attach`/`dmabuf`(dma-buf 路径) |

`io_zcrx_area` 用 `container_of(nia)` 的方式把内核通用对象 `net_iov_area` 扩展成 io_uring 私有对象:`io_zcrx_iov_to_area()`(`io_uring/zcrx.c:58(io_zcrx_iov_to_area)`)。

### 2.3 `struct net_iov` / `netmem_ref`:没有 `struct page` 的网络内存(`include/net/netmem.h:95`、`:140`)

```text
netmem_ref(unsigned long)── 最低位 NET_IOV=0x01 置位 ──► struct net_iov
                                                            ├─ desc: struct netmem_desc {_flags, pp_magic, pp, _pp_mapping_pad, dma_addr, pp_ref_count}
                                                            │        (与 struct page 同偏移,static_assert 校验,page_pool 可无差别访问)
                                                            ├─ type: NET_IOV_IOURING
                                                            └─ owner → struct net_iov_area(即 io_zcrx_area.nia)
```

| 符号 | 作用 | 位置 |
| --- | --- | --- |
| `struct netmem_desc` | 镜像 `struct page` 中 page_pool 用到的字段(`pp_magic`、`pp`、`dma_addr`、`pp_ref_count`),`NETMEM_DESC_ASSERT_OFFSET()` 逐字段校验偏移 | `include/net/netmem.h:32` |
| `enum net_iov_type` | `NET_IOV_DMABUF`、`NET_IOV_IOURING`;本篇只产生后者 | `include/net/netmem.h:68` |
| `net_iov_init(niov, owner, type)` | 只打上 `owner` 与 `type`,`__zcrx_create_area()` 对每个 niov 调用 | `include/net/netmem.h:122` |
| `net_iov_idx()` / `net_iov_owner()` | niov 在 `owner->niovs[]` 中的下标 / 反查 area | `include/net/netmem.h:115`、`:110` |
| `net_iov_to_netmem()` / `netmem_to_net_iov()` / `netmem_is_net_iov()` | 指针 ↔ 带标记引用,LSB 判别 | `include/net/netmem.h:181`、`:171`、`:142` |
| `netmem_ref_count()` | 对 net_iov 恒返回 1:net_iov **只支持 pp 引用计数**,不用 `page->_refcount` | `include/net/netmem.h:201` |
| `page_pool_{ref,unref,fragment}_netmem()` | 对 `desc.pp_ref_count` 的原子加减;`unref` 归零时把它重置为 1 | `include/net/page_pool/helpers.h:315`、`:265`、`:237` |

### 2.4 refill queue:`struct zcrx_rq`(`io_uring/zcrx.h:51`)与 uapi `struct io_uring_zcrx_rqe`(`include/uapi/linux/io_uring/zcrx.h:15`)

| 对象 | 字段 / 说明 |
| --- | --- |
| `struct zcrx_rq_hdr`(`io_uring/zcrx.h:46`) | 与用户共享的环头:`head`(内核消费,`smp_store_release` 发布)、`tail`(用户生产,`smp_load_acquire` 读取),各自 `____cacheline_aligned_in_smp` |
| `struct zcrx_rq` | `lock`(`spin_lock_bh`,序列化 alloc 侧与 flush 侧)、`ring`(内核 vmap 后的环头地址)、`rqes`(`io_uring_zcrx_rqe *`,位于 `ALIGN(sizeof(hdr), L1_CACHE_BYTES)` 之后)、`cached_head`/`cached_tail`(内核侧缓存,减少对共享内存的访问)、`nr_entries`(2 的幂,≤ `IO_RQ_MAX_ENTRIES`=32768,`io_uring/zcrx.c:369`) |
| `struct io_uring_zcrx_rqe` | `__u64 off`(bit 48 起是 area_id,其余是 `niov_idx << niov_shift`,低位容忍任意偏移)、`__u32 len`(内核忽略)、`__u32 __pad`(必须为 0) |
| `struct zcrx_rq_iter`(`io_uring/zcrx.c:1166`) | `rqes_left`(本轮最多消费 `ZCRX_REFILL_CAP` 条 rqe)、`flushed`(是否已重读一次用户 `tail`):先用缓存的 `cached_tail` 走一遍,耗尽后**只重读一次** `ring->tail`(`zcrx_rq_iter_next()`,`io_uring/zcrx.c:1198(zcrx_rq_iter_next)`),避免与用户态持续竞写 |

### 2.5 page_pool 侧:memory provider 钩子(`include/net/page_pool/memory_provider.h:12`)

```c
struct memory_provider_ops {
	netmem_ref (*alloc_netmems)(struct page_pool *pool, gfp_t gfp);
	bool (*release_netmem)(struct page_pool *pool, netmem_ref netmem);
	int (*init)(struct page_pool *pool);
	void (*destroy)(struct page_pool *pool);
	int (*nl_fill)(void *mp_priv, struct sk_buff *rsp,
		       struct netdev_rx_queue *rxq);
	void (*uninstall)(void *mp_priv, struct netdev_rx_queue *rxq);
};
```

| 回调 | io_uring 实现(`io_uring_pp_zc_ops`,`io_uring/zcrx.c:1477`) | 调用点(page_pool 视角) |
| --- | --- | --- |
| `init` | `io_pp_zc_init()`(`io_uring/zcrx.c:1413(io_pp_zc_init)`) | `page_pool_init()`:`net/core/page_pool.c:294`,要求 `pool->dma_map && pool->dma_sync`,成功后 `static_branch_inc(&page_pool_mem_providers)` |
| `alloc_netmems` | `io_pp_zc_alloc_netmems()`(`io_uring/zcrx.c:1373(io_pp_zc_alloc_netmems)`) | `page_pool_alloc_netmems()`:`net/core/page_pool.c:686`,仅当 `alloc.cache` 为空时 |
| `release_netmem` | `io_pp_zc_release_netmem()`(`io_uring/zcrx.c:1400(io_pp_zc_release_netmem)`) | `page_pool_return_netmem()`:`net/core/page_pool.c:773`,返回 `false` 表示"不要 `put_page()`" |
| `destroy` | `io_pp_zc_destroy()`(`io_uring/zcrx.c:1436(io_pp_zc_destroy)`) | `page_pool_uninit()`:`net/core/page_pool.c:330` |
| `nl_fill` | `io_pp_nl_fill()`(`io_uring/zcrx.c:1441(io_pp_nl_fill)`) | `page_pool_nl_fill()`(`net/core/page_pool_user.c:290`,rxq=NULL)与 `__netdev_nl_queue_fill_mp()`(`net/core/netdev-genl.c:446`,rxq 非空) |
| `uninstall` | `io_pp_uninstall()`(`io_uring/zcrx.c:1464(io_pp_uninstall)`) | `__netif_mp_uninstall_rxq()`(`net/core/netdev_rx_queue.c:323`),设备注销时 `dev_memory_provider_uninstall()`(`net/core/dev.c:12542`)逐队列调用 |

`struct pp_memory_provider_params`(`include/net/page_pool/types.h:170`)只有三个字段:`mp_priv`(这里指向 ifq)、`mp_ops`、`rx_page_size`(非零时覆盖队列配置,`net/core/netdev_config.c:42`),它被整体拷进 `netdev_rx_queue.mp_params`(`include/net/netdev_rx_queue.h:33`)。`struct page_pool` 中与本篇相关的字段:`mp_priv`/`mp_ops`、`alloc.cache[]`(驱动的本地缓存,`io_pp_zc_alloc_netmems()` 直接往里写)、`ring`(回收 `ptr_ring`)、`dma_sync`/`dma_sync_for_cpu`(`include/net/page_pool/types.h:184`)。

### 2.6 uAPI(`include/uapi/linux/io_uring/zcrx.h`、`include/uapi/linux/io_uring.h`)

| 结构 / 枚举 | 关键字段 | 说明 |
| --- | --- | --- |
| `struct io_uring_zcrx_offsets`(`:30`) | `head`、`tail`、`rqes` | 内核回填的 rq 布局:`io_fill_zcrx_offsets()`(`io_uring/zcrx.c:408(io_fill_zcrx_offsets)`) |
| `struct io_uring_zcrx_area_reg`(`:42`) | `addr`、`len`、`rq_area_token`(内核回填 area 编号)、`flags`(`IORING_ZCRX_AREA_DMABUF`)、`dmabuf_fd` | 页对齐;dmabuf 时 `addr` 必须为 0 |
| `struct io_uring_zcrx_ifq_reg`(`:99`) | `if_idx`、`if_rxq`、`rq_entries`、`flags`(`ZCRX_REG_IMPORT`/`ZCRX_REG_NODEV`)、`area_ptr`、`region_ptr`、`offsets`、`zcrx_id`(内核回填)、`rx_buf_len`(入参/出参)、`event_desc` | `IORING_REGISTER_ZCRX_IFQ` 的参数 |
| `struct io_uring_zcrx_cqe`(`:21`) | `off`、`__pad` | 放在 big CQE 的后半部分(`(struct io_uring_cqe *)(cqe + 1)`) |
| `IORING_ZCRX_AREA_SHIFT`=48 / `IORING_ZCRX_AREA_MASK`(`:27`) | | `off` 的 bit 48 起是 area_id |
| `struct zcrx_event_desc`(`:88`) | `user_data`、`type_mask`(`ZCRX_EVENT_ALLOC_FAIL`/`ZCRX_EVENT_COPY`)、`flags`(`ZCRX_EVENT_DESC_FLAG_STATS`)、`stats_offset` | 事件通知配置 |
| `struct zcrx_stats`(`:83`) | `copy_count`、`copy_bytes` | 放在 rq 区域内 `stats_offset` 处,内核直接写、用户直接读 |
| `struct zcrx_ctrl`(`:143`) | `zcrx_id`、`op`(`ZCRX_CTRL_FLUSH_RQ`/`EXPORT`/`ARM_EVENT`/`ADD_AREA`)+ 四选一的 union | `IORING_REGISTER_ZCRX_CTRL` 的参数 |
| `enum zcrx_features`(`:62`) | `ZCRX_FEATURE_RX_PAGE_SIZE`、`ZCRX_FEATURE_EVENT` | `ZCRX_FEATURES`(`io_uring/zcrx.h:12`)经 `io_query_zcrx()` 导出 |
| `sqe->zcrx_ifq_idx`(`include/uapi/linux/io_uring.h:93`) | | `IORING_OP_RECV_ZC` 选用的 ifq 编号,与 `splice_fd_in`/`file_index` 共用 union |
| `IORING_REGISTER_ZCRX_IFQ`=32、`IORING_REGISTER_ZCRX_CTRL`=36 | | `include/uapi/linux/io_uring.h:710`、`:721` |
| `IORING_MAP_OFF_ZCRX_REGION`=0x30000000 + `id << IORING_OFF_ZCRX_SHIFT`(16) | | 导入方 mmap rq 区域的偏移(`io_uring/memmap.h:6`、`:8`) |

### 2.7 其他小结构

- `struct io_recvzc`(`io_uring/net.c:113`):RECV_ZC 请求的私有数据,只有 `file`、`flags`、`len`、`ifq` 四个字段;`len` 是用户给出的总字节预算,被 `io_zcrx_recv()` 递减。
- `struct io_zcrx_args`(`io_uring/zcrx.c:373`)、`struct io_copy_cache`(`io_uring/zcrx.c:1680`):前者是 `read_descriptor_t.arg` 指向的 actor 上下文(`req`、`ifq`、`nr_skbs`、`stopped_early`),后者是拷贝回退时"目标页 + 当前偏移 + 剩余空间"的游标。
- `ctx->zcrx_ctxs`(`include/linux/io_uring_types.h:495`):`XA_FLAGS_ALLOC` 的 xarray,值为 `struct io_zcrx_ifq *`,`xa_limit_31b`;`XA_MARK_1` 用来标记"已经过 `io_terminate_zcrx()` 处理"的条目。

## 3. 核心流程

### 3.1 整体数据闭环

```text
用户态                                        内核态
──────────────────────────────                ───────────────────────────────────────────────────────────────
area(mmap 匿名页,或 dmabuf)                  io_register_zcrx()
  │ io_uring_zcrx_area_reg                      ├─ io_zcrx_ifq_alloc():ifq->refs = user_refs = 1
  └────────────────────────────────────────────►│─ io_allocate_rbuf_ring():io_create_region() pin 住 rq 页并 vmap
                                                │─ zcrx_register_netdev()
                                                │    ├─ io_zcrx_create_area() → __zcrx_create_area()
                                                │    │    io_import_umem():io_pin_pages() + dma_map_sgtable + io_account_mem
                                                │    │    每个 niov:net_iov_init(NET_IOV_IOURING),freelist=[0..n-1],user_refs=0
                                                │    │    io_populate_area_dma():按 niov 大小把 sg 的 DMA 地址填进 desc.dma_addr
                                                │    └─ netif_mp_open_rxq():rxq->mp_params={io_uring_pp_zc_ops, ifq, rx_page_size}
                                                │         netdev_rx_queue_reconfig():驱动停队列 → 新建 page_pool
                                                │           page_pool_init() → mp_ops->init() = io_pp_zc_init():校验 order/dma_dir,ifq->refs++
                                                │
refill queue(与内核共享)                       驱动 NAPI poll(softirq)
  zcrx_rq_hdr{head,tail} + rqes[]               page_pool_alloc_netmems() → __page_pool_get_cached():alloc.cache
  rqe.off = area_token | idx<<niov_shift   ┌───►  └ cache 空 → mp_ops->alloc_netmems() = io_pp_zc_alloc_netmems()
  rqe.len = cqe->res                       │           ├ io_zcrx_ring_refill():持 rq.lock,从 rq 取 rqe → io_parse_rqe() → niov
        │                                 │           │   zcrx_put_refill_niov():user_refs -= n,pp_ref_count -= n,归零才可用
        │ 投递 rqe(归还)                  │           └ 全失败 → io_zcrx_refill_slow():持 alloc_lock 从 area->freelist 取
        ▼                                 │             net_mp_niov_set_page_pool(pp, niov):pp_ref_count = 1
  ┌────────────────────────────┐          │         netmems[] 写进 alloc.cache,返回 1 个给驱动 → 网卡 DMA 写 payload
  │ big CQE:res=len,F_MORE     │          │         (HDS:头部进内核普通页;payload 进 niov)
  │ + io_uring_zcrx_cqe{off}   │◄─────────┘         skb frag = netmem_ref(net_iov),skb->pp_recycle
  └────────────────────────────┘              tcp_v4_rcv() → tcp_data_queue() → sk_data_ready()
        │ 用户读 area + (off & ~IORING_ZCRX_AREA_MASK)   → task_work → io_poll_issue() → io_recvzc() → io_zcrx_recv()
        │                                            → tcp_read_sock(sk, &rd_desc, io_zcrx_recv_skb)
        └── 用完 → 写 rqe ─────────────────────────►   ├ io_zcrx_recv_frag():校验 pp/mp_ops/ifq → io_zcrx_queue_cqe()
                                                       │   page_pool_ref_netmem() + io_zcrx_get_niov_uref()
                                                       └ 线性区 / 非 net_iov frag → io_zcrx_copy_chunk():拷贝到 freelist 里的 niov
```

### 3.2 注册:`IORING_REGISTER_ZCRX_IFQ` → `io_register_zcrx()`

```text
io_uring_register(IORING_REGISTER_ZCRX_IFQ, &reg)        io_uring/register.c:995 → :999
 └─ io_register_zcrx()                                   io_uring/zcrx.c:962
     ├─ capable(CAP_NET_ADMIN);ctx 必须 DEFER_TASKRUN 且 CQE32|CQE_MIXED
     ├─ flags & ZCRX_REG_IMPORT → import_zcrx()          :832   导入其他进程导出的 [zcrx] fd
     ├─ copy_from_user(reg / rd / area / notif);rq_entries 取 2 的幂(超限时需 IORING_SETUP_CLAMP)
     ├─ io_zcrx_ifq_alloc()                              :600   ifq->if_rxq = -1,四个锁初始化
     ├─ xa_alloc(&ctx->zcrx_ctxs, &id, NULL, xa_limit_31b)  预占 id
     ├─ io_allocate_rbuf_ring()                          :415   io_create_region() → rq.ring / rq.rqes
     ├─ zcrx_validate_notif_stats()                      :935   stats_offset 必须在 rqes 之后、区域之内
     ├─ 有网卡:zcrx_register_netdev()                    :894
     │    ├─ netdev_get_by_index_lock() + netdev_hold()
     │    ├─ dev = netdev_queue_get_dma_dev();get_device()
     │    ├─ io_zcrx_create_area() → __zcrx_create_area() :592 → :504
     │    └─ netif_mp_open_rxq(netdev, if_rxq, &mp_param) → 驱动重建 page_pool → io_pp_zc_init()
     └─ 无网卡(ZCRX_REG_NODEV):io_zcrx_create_area()     :592   只做拷贝回退
 └─ 回填 reg.zcrx_id / reg.rx_buf_len / offsets / rd / area.rq_area_token;xa_store() 发布 ifq
    notif.type_mask 非零 → zcrx_set_ring_ctx()           :65    ifq->master_ctx = ctx
```

要点:
- **`CAP_NET_ADMIN`**:源码注释给出两条理由 —— "Interface queue allocation" 与 "It can observe data destined for sockets of other tasks"(`io_uring/zcrx.c:974`)。
- **`IORING_SETUP_DEFER_TASKRUN` + `CQE32|CQE_MIXED`** 是硬性要求:zcrx CQE 必须是 big CQE(16 字节 + 8 字节 `io_uring_zcrx_cqe`);要求 DEFER_TASKRUN 的原因源码未注释 —— 推测是因为 `io_zcrx_queue_cqe()`/`zcrx_send_notif()` 都假定在 ring 的提交者任务上下文里运行(`io_lockdep_assert_cq_locked()` 在 DEFER_TASKRUN 下断言持 `uring_lock`,`io_uring/io_uring.h:242(io_lockdep_assert_cq_locked)`)。
- **`rx_buf_len`**:`__zcrx_create_area()` 要求 2 的幂、≥ PAGE_SIZE,并且 `buf_size_shift <= io_area_max_shift()`(`io_uring/zcrx.c:87(io_area_max_shift)`,取 sg 表中所有 DMA 段长度的最小 `__ffs`,即用户内存必须按 `rx_buf_len` 物理连续)。`netif_mp_open_rxq()` 同时要求驱动 `supported_params & QCFG_RX_PAGE_SIZE`(`net/core/netdev_rx_queue.c:211`)。
- **网卡前置条件**(`__netif_mp_open_rxq()`,`net/core/netdev_rx_queue.c:186`):驱动实现了 `queue_mgmt_ops`;`hds_config == ETHTOOL_TCP_DATA_SPLIT_ENABLED` 且 `hds_thresh == 0`(header/data split,头部/数据分离);设备上**不能挂 XDP 程序**;目标队列未被其他 memory provider 占用、未被 AF_XDP 使用。
- **失败回滚**:任何一步失败都 `xa_erase` + `zcrx_unregister()`(`io_uring/zcrx.c:764(zcrx_unregister)`),后者按 §3.8 的顺序把 `refs`/`user_refs` 对称地减回去。

### 3.3 page_pool 视角:钩子何时被调用

| 事件 | page_pool 路径 | zcrx 行为 |
| --- | --- | --- |
| 队列重建、驱动 `page_pool_create()` 且带 `PP_FLAG_ALLOW_UNREADABLE_NETMEM` | `page_pool_init()`(`net/core/page_pool.c:191`)从 `rxq->mp_params` 取 `mp_ops`/`mp_priv`(`:275`–`:301`) | `io_pp_zc_init()`:校验 `dev`、`dma_map`、`order`、`dma_dir == DMA_FROM_DEVICE`;非可读 area 时关 `dma_sync`;`ifq->refs++` |
| 驱动 NAPI 中 `page_pool_alloc_netmems()` | `__page_pool_get_cached()`(`net/core/page_pool.c:434`)命中 `alloc.cache` 则不进钩子;否则 `:686` | `io_pp_zc_alloc_netmems()`:先 `io_zcrx_ring_refill()`(用户归还的),再 `io_zcrx_refill_slow()`(freelist);都为空 → `ZCRX_EVENT_ALLOC_FAIL` 并返回 0 |
| skb 释放 `__skb_frag_unref()` → `napi_pp_put_page()` → `page_pool_put_full_netmem()` | `page_pool_put_netmem()`(`include/net/page_pool/helpers.h:331`)先 `page_pool_unref_and_test()`,归零才 `page_pool_put_unrefed_netmem()`(`net/core/page_pool.c:912`)→ `__page_pool_put_page()`:net_iov 恒可回收 → 进 `alloc.cache`(NAPI 本地)或 `ring`;`ring` 满才 `page_pool_return_netmem()` | 用户还持有(`pp_ref_count > 0`)时 skb 释放**不会**回收;ring 满时 `io_pp_zc_release_netmem()` 清 `pp`/`pp_magic` 并把 niov 放回 freelist |
| 页池销毁 | `page_pool_uninit()`(`net/core/page_pool.c:319`)→ `mp_ops->destroy` | `io_pp_zc_destroy()` → `io_put_zcrx_ifq()` |
| 设备注销 / 队列重配 | `__netif_mp_uninstall_rxq()` | `io_pp_uninstall()`:解绑 DMA、`netdev_put`、清 `mp_params` |

### 3.4 `IORING_OP_RECV_ZC` 请求的状态机

```mermaid
stateDiagram-v2
    [*] --> Prep: io_recvzc_prep()
    Prep --> Fail: addr/addr2/addr3/msg_flags 非零<br/>或无 IORING_RECV_MULTISHOT<br/>或 zcrx_ifq_idx 无效,返回 -EINVAL
    Fail --> [*]
    Prep --> Issue: io_queue_sqe() 首次 issue()
    Issue --> Armed: 返回 IOU_RETRY,即 -EAGAIN<br/>io_queue_async() 调 io_arm_apoll()<br/>REQ_F_APOLL_MULTISHOT,非 ONESHOT
    Armed --> Issue: tcp_data_ready() 唤醒 sk_data_ready()<br/>task_work 运行 io_poll_task_func()<br/>io_poll_check_events() 调 io_poll_issue()
    Issue --> Issue: io_zcrx_recv() 投出 N 个 zcrx CQE(F_MORE)<br/>返回 IOU_RETRY,poll 继续挂着
    Issue --> Requeue: IOU_REQUEUE(nr_skbs 大于 20 / stopped_early / SOCK_DONE)<br/>__io_poll_execute() 把 task_work 排到队尾
    Requeue --> Issue
    Issue --> Done: len 预算用完,res=0,IOU_COMPLETE<br/>或 ret 小于 0 且非 -EAGAIN,req_set_fail()
    Done --> [*]
```

- **multishot-only**:`io_recvzc_prep()` 没有 `IORING_RECV_MULTISHOT` 直接 `-EINVAL`,并置 `REQ_F_APOLL_MULTISHOT`("All data completions are posted as aux CQEs",`io_uring/net.c:1353`)。
- **每个 payload frag 一个 CQE**:`io_zcrx_queue_cqe()` 直接向 CQ 填一个 big CQE(`IORING_CQE_F_MORE`;CQE_MIXED 模式再加 `IORING_CQE_F_32`),后半部分放 `io_uring_zcrx_cqe.off`。它通过 `io_defer_get_uncommited_cqe()`(`io_uring/io_uring.h:311(io_defer_get_uncommited_cqe)`)取槽位:不提交、不走溢出队列,只置 `submit_state.cq_flush`,由稍后的 `io_submit_flush_completions()` 统一 `io_cqring_commit()`。CQ 没有空位时返回 false → `-ENOSPC`,请求**以错误终止**。
- **`IOU_REQUEUE`**:`io_zcrx_tcp_recvmsg()` 在"一次调用处理了超过 `IO_SKBS_PER_CALL_LIMIT`(20)个 skb"、"因错误/无空闲 niov 提前停止"、"对端已 `SOCK_DONE`"三种情况下返回它,让 `io_poll_task_func()`(`io_uring/poll.c:360(io_poll_task_func)`)经 `__io_poll_execute()` 把自己重新排到 task_work 队尾,给同 ring 的其他请求公平的机会(armed poll 内部见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md))。
- **完成**:`io_recvzc()` 比较 `zc->len` 调用前后:预算用完(`len && zc->len == 0`)→ `io_req_set_res(req, 0, 0)` + `IOU_COMPLETE`,这是该请求唯一一个不带 `F_MORE` 的 CQE。

### 3.5 niov 的两套引用计数

每个 niov 同时被两个计数约束,**只有两者都归零它才回到可用状态**:

| 计数 | 谁加 | 谁减 | 含义 |
| --- | --- | --- | --- |
| `desc.pp_ref_count`(page_pool) | `net_mp_niov_set_page_pool()` 置 1(交给驱动);`io_zcrx_recv_frag()` 投 CQE 前 `page_pool_ref_netmem()`;拷贝回退时 `page_pool_fragment_netmem(…, 1)` | skb 释放时 `page_pool_unref_and_test()`;用户归还 rqe 时 `zcrx_put_refill_niov()` 一次减 `refs`;`io_zcrx_scrub_area()` 减 `nr` | "page_pool 眼中的持有者数":在途 skb + 用户态 |
| `area->user_refs[idx]` | `io_zcrx_get_niov_uref()`(每个 zcrx CQE 一次) | 用户归还 rqe 时 `io_zcrx_put_niov_uref(niov, refs)`;scrub 时 `atomic_xchg(…, 0)` | "用户态尚未归还的 CQE 数",用于拆除时追回 |

典型时序:驱动拿到 niov(pp=1)→ skb frag → `io_zcrx_recv_frag()`(pp=2,user=1,投 CQE)→ `tcp_eat_recv_skb()`(`net/ipv4/tcp.c:1627`)释放 skb(可能经 `skb_attempt_defer_free()` 延迟到别的 CPU;pp=1,不回收)→ 用户写 rqe → 下次 `io_zcrx_ring_refill()`:`io_zcrx_put_niov_uref()` 把 user 减到 0,`page_pool_unref_netmem()` 把 pp 减到 0(并重置为 1)→ niov 进入 `alloc.cache`,驱动再次 DMA 写入。若用户归还时 skb 尚未释放(pp 减后仍 > 0),`zcrx_put_refill_niov()` 返回 false,niov 不进入本轮分配,等 skb 释放时走普通的 `page_pool_put_unrefed_netmem()` 回到池的 `ring`。

### 3.6 导出与导入:让多个进程共享一个 ifq

```text
进程 A(ring A)                                       进程 B(ring B)
io_uring_register(ZCRX_IFQ, region.flags=0)           io_uring_register(ZCRX_IFQ, reg.flags=ZCRX_REG_IMPORT,
  → 内核分配 rq 区域页                                     reg.if_idx = fd)
io_uring_register(ZCRX_CTRL, {op=EXPORT})               └─ import_zcrx():校验 f_op == zcrx_box_fops
  └─ zcrx_export():refs++, user_refs++,                      refs++, user_refs++
     anon_inode_create_getfile("[zcrx]") → fd               xa_alloc(ring B 的 zcrx_ctxs) → 新 zcrx_id
     ce->zcrx_fd = fd                                      回填 offsets(布局与 A 相同)
(经 Unix socket 传 fd)─────────────────────────────────►  mmap(IORING_MAP_OFF_ZCRX_REGION | id<<16)
                                                           → io_zcrx_get_region() → 同一个 rq_region
```

导入 ring 不设置 `master_ctx`(注释 "the import path never set the ->master_ctx ref",`io_uring/zcrx.c:889`),事件通知只会投给注册它的 ring;导入 ring 的 `IORING_OP_RECV_ZC` 用 `sqe->zcrx_ifq_idx = 新 zcrx_id` 同样能收包。注意 `io_region_validate_mmap()`(`io_uring/memmap.c:289`)对用户提供页的区域(`IO_REGION_F_USER_PROVIDED`)返回 `-EINVAL`,因此要跨进程 mmap rq,导出方注册时的 `region_ptr` 不能带 `IORING_MEM_REGION_TYPE_USER`。

### 3.7 事件通知:`ZCRX_EVENT_ALLOC_FAIL` 与 `ZCRX_EVENT_COPY`

注册时 `reg.event_desc` 指向 `struct zcrx_event_desc`:`type_mask` 选择关心的事件,`user_data` 是通知 CQE 的 `user_data`。`zcrx_send_notif()`(`io_uring/zcrx.c:1342(zcrx_send_notif)`)从 `req_cachep` 以 `GFP_ATOMIC` 分配一个 `IORING_OP_NOP` 伪请求,`cqe.res = 事件类型`,挂到 `master_ctx` 的 task_work;`zcrx_notif_tw()`(`io_uring/zcrx.c:1326(zcrx_notif_tw)`)在 ring 上下文 `io_post_aux_cqe()` 后释放伪请求。`fired_notifs` 保证每种事件只触发一次,直到用户用 `ZCRX_CTRL_ARM_EVENT`(`zcrx_arm_notif()`,`io_uring/zcrx.c:1553(zcrx_arm_notif)`)清位重新武装。`ZCRX_EVENT_DESC_FLAG_STATS` 时 `notif_stats` 指向 rq 区域内(`zcrx_validate_notif_stats()` 校验偏移对齐与范围),`io_zcrx_copy_frag()` 累加 `copy_count`/`copy_bytes`(`zcrx_stat_add()` 用 `WRITE_ONCE/READ_ONCE`,不与用户加锁)。

### 3.8 注销与清理

两条路径,先后发生:

1. **`io_terminate_zcrx()`**(`io_uring/zcrx.c:1113(io_terminate_zcrx)`,由 `io_ring_exit_work()` 开头调用,`io_uring/io_uring.c:2419`):遍历 `zcrx_ctxs` 中每个 ifq,打 `XA_MARK_1`,调 `zcrx_unregister_user(ifq, ctx)` —— 清 `master_ctx`,`user_refs--`;归零则 `io_close_queue()`(解绑网卡队列 → page_pool 销毁 → `io_pp_zc_destroy()` 放掉池持有的 `refs`)并 `io_zcrx_scrub()` 追回用户手中的 niov。
2. **`io_unregister_zcrx()`**(`io_uring/zcrx.c:1133(io_unregister_zcrx)`,由 `io_ring_ctx_free()` 调用,`io_uring/io_uring.c:2258`):对每个已标记条目 `xa_erase`,若 `user_refs` 已为 0 再 scrub 一次(注释:"io_uring can run requests and return buffers to the user after termination"),然后 `io_put_zcrx_ifq()`;最后 `xa_destroy()`。

`io_zcrx_ifq_free()`(`io_uring/zcrx.c:656(io_zcrx_ifq_free)`)断言 `if_rxq == -1`、`netdev == NULL`、`master_ctx == NULL` 三条都满足才释放,否则 `WARN_ON_ONCE` 并泄漏而不是崩溃 —— 这是拆除顺序错误的兜底。

### 3.9 与旧版本的差异

以下只列本树源码中核实到、早期 io_uring 资料里通常没有或不一致的内容:

- **uAPI 独立头文件**:`struct io_uring_zcrx_ifq_reg` 等全部在 `include/uapi/linux/io_uring/zcrx.h`,由 `include/uapi/linux/io_uring.h:13` 包含;`include/uapi/linux/netdev.h` 在本树不含任何 zcrx 定义(6.12–6.16 时代的资料常指向后者)。
- **多 ifq 与 `zcrx_id`**:ring 用 xarray `ctx->zcrx_ctxs` 管理多个 ifq,SQE 用 `zcrx_ifq_idx` 选择;早期资料里"每个 ring 一个 `ctx->ifq`"的写法在本树已不存在(`include/linux/io_uring_types.h` 中只有 `zcrx_ctxs`)。
- **`IORING_SETUP_CQE_MIXED`**(`include/uapi/linux/io_uring.h:235`):允许 16/32 字节 CQE 混用,32 字节的带 `IORING_CQE_F_32`(`:544`);`io_register_zcrx()` 接受 `CQE32` 或 `CQE_MIXED` 任一。
- **`ZCRX_REG_IMPORT` / `ZCRX_REG_NODEV`**、`IORING_REGISTER_ZCRX_CTRL`(=36)下的 `ZCRX_CTRL_FLUSH_RQ`/`EXPORT`/`ARM_EVENT`/`ADD_AREA`、事件通知 `struct zcrx_event_desc` + `struct zcrx_stats`、dmabuf area(`IORING_ZCRX_AREA_DMABUF` → `io_import_dmabuf()`)、`rx_buf_len` → `pp_memory_provider_params.rx_page_size` → 驱动 `QCFG_RX_PAGE_SIZE`、`memory_provider_ops` 的 `nl_fill`/`uninstall` 回调、`IORING_REGISTER_QUERY` 中的 `IO_URING_QUERY_ZCRX`/`IO_URING_QUERY_ZCRX_EVENT`(`io_uring/query.c:34(io_query_zcrx)`、`io_uring/query.c:48(io_query_zcrx_notif)`)—— 这些机制都在本树源码中,`ZCRX_FEATURES` 只声明 `ZCRX_FEATURE_RX_PAGE_SIZE | ZCRX_FEATURE_EVENT`(`io_uring/zcrx.h:12`)。
- `io_uring/zcrx.h:96` 起提供了 `CONFIG_IO_URING_ZCRX` 关闭时的 `static inline` 桩(`-EOPNOTSUPP`),`io_recvzc()`/`io_recvzc_prep()` 本身不受该开关保护。

## 4. 关键代码走读

### 4.1 `io_uring/zcrx.c:962(io_register_zcrx)` —— 前置检查与分流

```c
int io_register_zcrx(struct io_ring_ctx *ctx,
		     struct io_uring_zcrx_ifq_reg __user *arg)
{
	if (!capable(CAP_NET_ADMIN))
		return -EPERM;
	/* mandatory io_uring features for zc rx */
	if (!(ctx->flags & IORING_SETUP_DEFER_TASKRUN))
		return -EINVAL;
	if (!(ctx->flags & (IORING_SETUP_CQE32|IORING_SETUP_CQE_MIXED)))
		return -EINVAL;
	if (copy_from_user(&reg, arg, sizeof(reg)))
		return -EFAULT;
	if (!mem_is_zero(&reg.__resv, sizeof(reg.__resv)) || reg.zcrx_id)
		return -EINVAL;
	if (reg.flags & ~ZCRX_SUPPORTED_REG_FLAGS)
		return -EINVAL;
	if (reg.flags & ZCRX_REG_IMPORT)
		return import_zcrx(ctx, arg, &reg);
	/* ... */
	if (reg.if_rxq == -1 || !reg.rq_entries)
		return -EINVAL;
	if ((reg.if_rxq || reg.if_idx) && (reg.flags & ZCRX_REG_NODEV))
		return -EINVAL;
	if (reg.rq_entries > IO_RQ_MAX_ENTRIES) {
		if (!(ctx->flags & IORING_SETUP_CLAMP))
			return -EINVAL;
		reg.rq_entries = IO_RQ_MAX_ENTRIES;
	}
	reg.rq_entries = roundup_pow_of_two(reg.rq_entries);
```

输入是用户态 `struct io_uring_zcrx_ifq_reg`,在 `uring_lock` 保护下运行(`io_uring_register()` 的通用约定,见 [17-io-uring-misc.md](./17-io-uring-misc.md))。关键分支:`ZCRX_REG_IMPORT` 直接转 `import_zcrx()`,导入路径不允许指定队列/rq/area(`io_uring/zcrx.c:845`);`ZCRX_REG_NODEV` 与 `if_idx`/`if_rxq` 互斥;`rq_entries` 超过 32768 时只有在 `IORING_SETUP_CLAMP` 下才被夹到上限。随后函数拷入 `io_uring_region_desc`(`region_ptr`)、`io_uring_zcrx_area_reg`(`area_ptr`)、`zcrx_event_desc`(`event_desc`,可空),`io_zcrx_ifq_alloc()`(`io_uring/zcrx.c:600(io_zcrx_ifq_alloc)`)后预占 `zcrx_id`,再按有无网卡分别走 `zcrx_register_netdev()` 或 `io_zcrx_create_area()`,最后 `xa_store()` 发布并回填三个用户结构。

### 4.2 `io_uring/zcrx.c:504(__zcrx_create_area)` —— 把用户内存切成 niov

```c
static int __zcrx_create_area(struct io_zcrx_ifq *ifq,
			       struct io_uring_zcrx_area_reg *area_reg,
			       u32 rx_buf_len)
{
	lockdep_assert_held(&ifq->pp_lock);
	if (rx_buf_len) {
		if (!is_power_of_2(rx_buf_len) || rx_buf_len < PAGE_SIZE)
			return -EINVAL;
		buf_size_shift = ilog2(rx_buf_len);
	}
	if (ifq->niov_shift && ifq->niov_shift != buf_size_shift)
		return -EINVAL;
	if (!ifq->dev && buf_size_shift != PAGE_SHIFT)
		return -EOPNOTSUPP;
	/* ... area = kzalloc_obj(*area); area->ifq = ifq; ... */
	ret = io_import_area(ifq, &area->mem, area_reg);
	if (ret)
		goto err;
	if (ifq->dev)
		area->is_mapped = true;
	if (ifq->dev && buf_size_shift > io_area_max_shift(&area->mem)) {
		ret = -ERANGE;
		goto err;
	}
	ifq->niov_shift = buf_size_shift;
	nr_iovs = area->mem.size >> ifq->niov_shift;
	area->nia.num_niovs = nr_iovs;
	/* ... kvmalloc_objs(niovs / freelist / user_refs, nr_iovs, ... ) ... */
```

```c
	for (i = 0; i < nr_iovs; i++) {
		struct net_iov *niov = &area->nia.niovs[i];

		net_iov_init(niov, &area->nia, NET_IOV_IOURING);
		area->freelist[i] = i;
		atomic_set(&area->user_refs[i], 0);
	}
	if (ifq->dev) {
		ret = io_populate_area_dma(ifq, area);
		if (ret)
			goto err;
	}
	area->free_count = nr_iovs;
	/* we're only supporting one area per ifq for now */
	area->area_id = zcrx_next_area_id(ifq);
	area_reg->rq_area_token = zcrx_area_id_to_token(area->area_id);
	ret = io_zcrx_append_area(ifq, area);
```

锁上下文:调用者 `io_zcrx_create_area()`(`io_uring/zcrx.c:592(io_zcrx_create_area)`)用 `guard(mutex)(&ifq->pp_lock)` 包住。`io_import_area()`(`io_uring/zcrx.c:291(io_import_area)`)先拒绝未知 flag、非零 `rq_area_token`/保留字段、非页对齐区间(`io_validate_user_buf_range()`),再按 `IORING_ZCRX_AREA_DMABUF` 分流到 §4.3 的两个导入函数。注释 "we're only supporting one area per ifq for now" 与 `ZCRX_CTRL_ADD_AREA` 并存:`io_zcrx_append_area()` 允许追加,但要求 `kern_readable` 一致且 `niov_shift` 一致。`rq_area_token` 在追加成功**之前**就回写给用户(`zcrx_ctrl_add_area()` 注释:"we can't safely roll back area append, copy it out first")。

### 4.3 `io_uring/zcrx.c:225(io_import_umem)` / `io_uring/zcrx.c:152(io_import_dmabuf)` / `io_uring/zcrx.c:99(io_populate_area_dma)` —— 两种内存来源与 DMA 地址填充

```c
	pages = io_pin_pages((unsigned long)area_reg->addr, area_reg->len,
				   &nr_pages);
	/* ... sg_alloc_table_from_pages(&mem->page_sg_table, pages, nr_pages, ...) ... */
	if (ifq->dev) {
		ret = dma_map_sgtable(ifq->dev, &mem->page_sg_table,
				      DMA_FROM_DEVICE, IO_DMA_ATTR);
		if (ret < 0)
			goto out_err;
		mapped = true;
	}
	mem->account_pages = io_count_account_pages(pages, nr_pages);
	ret = io_account_mem(ifq->user, ifq->mm_account, mem->account_pages);
```

`io_pin_pages()`(`io_uring/memmap.c:55(io_pin_pages)`)做 GUP pin(见 [../memory/48-mm-gup.md](../memory/48-mm-gup.md)),`dma_map_sgtable()` 用 `DMA_ATTR_SKIP_CPU_SYNC | DMA_ATTR_WEAK_ORDERING`(`IO_DMA_ATTR`,`io_uring/zcrx.c:41`)—— 这些页只由设备写、内核不通过映射读写。`io_count_account_pages()`(`io_uring/zcrx.c:208(io_count_account_pages)`)按 folio 去重统计计账页数(大页一个 folio 只算一次)。失败路径 `io_release_area_mem()`(`io_uring/zcrx.c:278(io_release_area_mem)`)对称地 `unpin_user_pages()`/`sg_free_table()`/`kvfree()`,并把指针写成 `IO_URING_PTR_POISON`。dmabuf 路径 `io_import_dmabuf()` 则要求已绑定网卡(attachment 需要 `ifq->dev`)、`addr` 为 0、`CONFIG_DMA_SHARED_BUFFER`,依次 `dma_buf_get()` → `dma_buf_attach(dmabuf, ifq->dev)` → `dma_buf_map_attachment_unlocked(attach, DMA_FROM_DEVICE)`,并要求各段 `sg_dma_len` 之和与 `len` 完全相等;`mem->pages` 保持 NULL,因此 `io_zcrx_iov_page()`(`io_uring/zcrx.c:76(io_zcrx_iov_page)`)的 `lockdep_assert(!area->mem.is_dmabuf)` 成立 —— 内核不能读 dmabuf,也就不能拷贝回退。

```c
static int io_populate_area_dma(struct io_zcrx_ifq *ifq,
				struct io_zcrx_area *area)
{
	unsigned niov_size = 1U << ifq->niov_shift;
	struct sg_table *sgt = area->mem.sgt;
	struct scatterlist *sg;
	unsigned i, niov_idx = 0;

	for_each_sgtable_dma_sg(sgt, sg, i) {
		dma_addr_t dma = sg_dma_address(sg);
		unsigned long sg_len = sg_dma_len(sg);

		if (WARN_ON_ONCE(sg_len % niov_size))
			return -EINVAL;

		while (sg_len && niov_idx < area->nia.num_niovs) {
			struct net_iov *niov = &area->nia.niovs[niov_idx];

			if (net_mp_niov_set_dma_addr(niov, dma))
				return -EFAULT;
			sg_len -= niov_size;
			dma += niov_size;
			niov_idx++;
		}
	}
	/* ... */
```

这是"用户内存 ↔ niov"的绑定时刻:按 sg 表的 DMA 段顺序,每 `niov_size` 字节切一个 niov,`net_mp_niov_set_dma_addr()`(`net/core/page_pool.c:1338`)**一次性写好 `desc.dma_addr`**,之后驱动/page_pool 再也不为这些缓冲区做 `dma_map`,只是直接使用(`page_pool_get_dma_addr_netmem()`)。每个 sg 段长度必须是 `niov_size` 的整数倍,收尾处 `WARN_ON_ONCE(niov_idx != num_niovs)` 保证 niov 恰好覆盖整张表。`__io_zcrx_unmap_area()`(`io_uring/zcrx.c:315(__io_zcrx_unmap_area)`)做反向操作:把所有 `dma_addr` 清 0,再 `dma_unmap_sgtable()` 或 `io_unmap_dmabuf()`。

### 4.4 `io_uring/zcrx.c:894(zcrx_register_netdev)` / `io_uring/zcrx.c:1413(io_pp_zc_init)` —— 把 ifq 装进网卡的 RX 队列

```c
	if (reg->rx_buf_len)
		mp_param.rx_page_size = 1U << ifq->niov_shift;
	mp_param.mp_ops = &io_uring_pp_zc_ops;
	mp_param.mp_priv = ifq;
	ret = netif_mp_open_rxq(ifq->netdev, if_rxq, &mp_param, NULL);
	if (ret)
		goto netdev_put_unlock;

	ifq->if_rxq = if_rxq;
	ret = 0;
netdev_put_unlock:
	netdev_unlock(ifq->netdev);
	return ret;
```

前半段(`io_uring/zcrx.c:902`–`:914`):`netdev_get_by_index_lock()` 取网卡(持其锁),`netdev_hold()` 登记 tracker,`netdev_queue_get_dma_dev()` 取 DMA 设备(`net/core/netdev_queues.c:36`,沿队列租借关系到物理设备)并 `get_device()`。顺序很关键:**先 `io_zcrx_create_area()` 完成 DMA 映射**,再把 `mp_param` 交给 `netif_mp_open_rxq()`(`net/core/netdev_rx_queue.c:245(netif_mp_open_rxq)`,要求 `netdev_need_ops_lock()`),后者写 `rxq->mp_params` 并调 `netdev_rx_queue_reconfig()`(`net/core/netdev_rx_queue.c:98`)—— 驱动的 `ndo_queue_stop` → `ndo_queue_mem_alloc`(新建 page_pool,此时 `io_pp_zc_init()` 被调用)→ `page_pool_check_memory_provider()`(`net/core/page_pool_user.c:397`,确认该队列确实出现了以 `ifq` 为 `mp_priv` 的页池)→ `ndo_queue_start`。失败路径只 `netdev_unlock()`,引用由 `zcrx_unregister()` → `io_close_queue()` → `io_zcrx_drop_netdev()`(`io_uring/zcrx.c:618(io_zcrx_drop_netdev)`)统一释放。

```c
static int io_pp_zc_init(struct page_pool *pp)
{
	struct io_zcrx_ifq *ifq = io_pp_to_ifq(pp);

	if (WARN_ON_ONCE(!ifq))
		return -EINVAL;
	if (WARN_ON_ONCE(ifq->dev != pp->p.dev))
		return -EINVAL;
	if (WARN_ON_ONCE(!pp->dma_map))
		return -EOPNOTSUPP;
	if (pp->p.order + PAGE_SHIFT != ifq->niov_shift)
		return -EINVAL;
	if (pp->p.dma_dir != DMA_FROM_DEVICE)
		return -EOPNOTSUPP;
	if (!ifq->kern_readable) {
		pp->dma_sync_for_cpu = false;
		pp->dma_sync = false;
	}
	refcount_inc(&ifq->refs);
	return 0;
}
```

`init` 在驱动的 `page_pool_create()` 中被调用(此时 `netdev_lock` 已持有),它把注册时的约定固化到页池上:同一个 DMA 设备、驱动做 DMA 映射(`dma_map`,即 `PP_FLAG_DMA_MAP`)、池的缓冲区大小等于 niov 大小(`rx_buf_len`=8192 时要求 `pp->p.order == 1`)、RX 方向。`io_pp_to_ifq()`(`io_uring/zcrx.c:53(io_pp_to_ifq)`)就是 `pp->mp_priv`。dmabuf area 时 CPU 不读缓冲区,所以关闭两个 dma_sync 开关。`io_pp_zc_destroy()` 与之对称,放掉 `init` 取的那份 `refs`。

### 4.5 `io_uring/zcrx.c:1373(io_pp_zc_alloc_netmems)` / `io_uring/zcrx.c:1260(io_zcrx_ring_refill)` —— 驱动要缓冲区

```c
static netmem_ref io_pp_zc_alloc_netmems(struct page_pool *pp, gfp_t gfp)
{
	struct io_zcrx_ifq *ifq = io_pp_to_ifq(pp);
	netmem_ref *netmems = pp->alloc.cache;
	unsigned to_alloc = PP_ALLOC_CACHE_REFILL;
	unsigned allocated;

	/* pp should already be ensuring that */
	if (WARN_ON_ONCE(pp->alloc.count))
		return 0;
	allocated = io_zcrx_ring_refill(pp, ifq, netmems, to_alloc);
	if (likely(allocated))
		goto out_return;
	allocated = io_zcrx_refill_slow(pp, ifq, netmems, to_alloc);
	if (!allocated) {
		zcrx_send_notif(ifq, ZCRX_EVENT_ALLOC_FAIL);
		return 0;
	}
out_return:
	zcrx_sync_for_device(pp, ifq, netmems, allocated);
	allocated--;
	pp->alloc.count += allocated;
	return netmems[allocated];
}
```

上下文:驱动 NAPI(softirq),不能睡眠。`alloc_netmems` 的契约(`net_mp_netmem_place_in_cache()` 的注释,`include/net/page_pool/memory_provider.h:32`)是"把一批 netmem 放进 `alloc.cache`,返回其中一个"—— 这里直接往 `pp->alloc.cache[]` 写 `to_alloc`(`PP_ALLOC_CACHE_REFILL`,4K 页时为 64)个,返回最后一个。`zcrx_sync_for_device()`(`io_uring/zcrx.c:349(zcrx_sync_for_device)`)只在 `CONFIG_DMA_NEED_SYNC`、area 可读且设备需要同步时,把刚交给设备的缓冲区做 `__dma_sync_single_for_device()`(推测目的:拷贝回退或用户态写入留下的脏缓存行,在设备重新 DMA 写入前需要同步)。返回 0 时 `zcrx_send_notif(ZCRX_EVENT_ALLOC_FAIL)` 通知用户"没有可用缓冲区了,请归还"。

```c
	guard(spinlock_bh)(&rq->lock);
	zcrx_rq_iter_init(&it, rq);

	while (allocated < to_alloc - 1 && zcrx_rq_iter_next(&it, rq, &rqe)) {
		struct net_iov *next_niov;

		if (!io_parse_rqe(rqe, ifq, &next_niov))
			continue;
		if (niov == next_niov) {
			niov_refs++;
			continue;
		}
		if (niov && zcrx_put_refill_niov(niov, pp, niov_refs)) {
			netmems[allocated] = net_iov_to_netmem(niov);
			allocated++;
		}
		niov = next_niov;
		niov_refs = 1;
	}
	if (niov && zcrx_put_refill_niov(niov, pp, niov_refs)) {
		netmems[allocated] = net_iov_to_netmem(niov);
		allocated++;
	}
	smp_store_release(&rq->ring->head, rq->cached_head);
	return allocated;
```

持 `rq.lock`(`spin_lock_bh`),用 `zcrx_rq_iter` 遍历用户已投递的 rqe。`io_parse_rqe()`(`io_uring/zcrx.c:1218(io_parse_rqe)`)对用户内存里的 `off` 做 `READ_ONCE` + 两次 `array_index_nospec()`(area 下标、niov 下标),`__pad` 必须为 0,否则该 rqe 被静默跳过。连续指向同一 niov 的 rqe 被合并成一次 `zcrx_put_refill_niov(niov, pp, n)`(`io_uring/zcrx.c:1244(zcrx_put_refill_niov)`):先 `io_zcrx_put_niov_uref()` 减用户引用,再 `page_pool_unref_netmem()` 减 pp 引用,**只有减到 0**(没有在途 skb)且 `niov->desc.pp == pp`(仍是这个池的成员)才把 niov 交给驱动;pp 已换则交给 `io_zcrx_return_niov()` 还给旧池,否则直接跳过。循环条件 `allocated < to_alloc - 1` 给最后一个 niov 留位置。最后用 `smp_store_release` 发布新 `head`,用户态以 acquire 读到它后才复用 rqe 槽位。`io_zcrx_refill_slow()`(`io_uring/zcrx.c:1301(io_zcrx_refill_slow)`)是另一来源:持 `alloc_lock`,逐 area 用 `zcrx_get_free_niov()`(`io_uring/zcrx.c:698(zcrx_get_free_niov)`)从 freelist 弹出 niov,`net_mp_niov_set_page_pool(pp, niov)` 把它和当前页池绑定(`pp_ref_count = 1`,`pages_state_hold_cnt++`)。

### 4.6 `io_uring/zcrx.c:1400(io_pp_zc_release_netmem)` / `io_uring/zcrx.c:711(io_zcrx_return_niov)` / `io_uring/zcrx.c:687(io_zcrx_return_niov_freelist)` —— 缓冲区回到 freelist

```c
static bool io_pp_zc_release_netmem(struct page_pool *pp, netmem_ref netmem)
{
	struct net_iov *niov;

	if (WARN_ON_ONCE(!netmem_is_net_iov(netmem)))
		return false;
	niov = netmem_to_net_iov(netmem);
	net_mp_niov_clear_page_pool(niov);
	io_zcrx_return_niov_freelist(niov);
	return false;
}

static void io_zcrx_return_niov(struct net_iov *niov)
{
	netmem_ref netmem = net_iov_to_netmem(niov);

	if (!niov->desc.pp) {
		/* copy fallback allocated niovs */
		io_zcrx_return_niov_freelist(niov);
		return;
	}
	page_pool_put_unrefed_netmem(niov->desc.pp, netmem, -1, false);
}
```

三个函数构成"归还"的层次:`io_pp_zc_release_netmem()` 是 page_pool 在 `page_pool_return_netmem()` 中调用的钩子 —— 当页池的 `ring` 满、或页池正在销毁时,niov 不再回到池里,而是 `net_mp_niov_clear_page_pool()` 清掉 `pp`/`pp_magic` 后压回 area 的 freelist;**返回 false** 告诉 page_pool 不要 `put_page()`(net_iov 没有 `struct page`,`netmem_ref_count()` 恒为 1)。`io_zcrx_return_niov()` 是"已知 pp 引用已归零"时的归还入口:没有 `pp` 的(拷贝回退从 freelist 直接拿的)回 freelist;否则 `page_pool_put_unrefed_netmem(…, -1, false)` 走页池的正常回收 —— `dma_sync_size` 传 `-1`(无符号取 `min(…, p.max_len)` 即整块),`allow_direct=false` 交给 `page_pool_napi_local()` 判断能否进 NAPI 本地缓存;进 `ring` 等驱动再次取用,ring 满才触发上面的钩子。`io_zcrx_return_niov_freelist()` 持 `alloc_lock` 把 `net_iov_idx(niov)` 压栈,并在 `free_count >= num_niovs` 时 `WARN_ON_ONCE` 拒绝双重归还。

### 4.7 `io_uring/zcrx.c:389(io_zcrx_put_niov_uref)` / `io_uring/zcrx.c:723(io_zcrx_scrub_area)` —— 用户引用与追回

```c
static bool io_zcrx_put_niov_uref(struct net_iov *niov, unsigned refs)
{
	atomic_t *uref = io_get_user_counter(niov);
	int old;

	old = atomic_read(uref);
	do {
		if (unlikely(old < refs))
			return false;
	} while (!atomic_try_cmpxchg(uref, &old, old - refs));
	return true;
}

/* io_zcrx_scrub_area() 主体 */
	for (i = 0; i < area->nia.num_niovs; i++) {
		struct net_iov *niov = &area->nia.niovs[i];
		int nr;

		if (!atomic_read(io_get_user_counter(niov)))
			continue;
		nr = atomic_xchg(io_get_user_counter(niov), 0);
		if (nr && !page_pool_unref_netmem(net_iov_to_netmem(niov), nr))
			io_zcrx_return_niov(niov);
	}
```

`io_zcrx_put_niov_uref()` 是"减法不小于零"的原子操作:用户态可能投递恶意/重复的 rqe,`old < refs` 时直接返回 false 而不是把计数减成负数,调用者(`zcrx_put_refill_niov()`/`zcrx_return_buffers()`)据此跳过该 niov。`io_zcrx_get_niov_uref()`(`io_uring/zcrx.c:403(io_zcrx_get_niov_uref)`)只是 `atomic_inc()`。`io_zcrx_scrub_area()` 在拆除时调用(外层 `io_zcrx_scrub()` 持 `pp_lock`),对每个仍有用户引用的 niov 一次性清零并把同等数量的 pp 引用还回去,归零则按 §4.6 归还 —— 这是防止"ring 已销毁、用户仍握着缓冲区"导致引用泄漏的兜底(`io_close_queue()` 已先解绑队列,之后不会再有 DMA 写入)。

### 4.8 `io_uring/net.c:1331(io_recvzc_prep)` / `io_uring/net.c:1359(io_recvzc)` —— SQE 入口与收尾

```c
	if (unlikely(sqe->addr2 || sqe->addr || sqe->addr3))
		return -EINVAL;
	ifq_idx = READ_ONCE(sqe->zcrx_ifq_idx);
	zc->ifq = xa_load(&req->ctx->zcrx_ctxs, ifq_idx);
	if (!zc->ifq)
		return -EINVAL;
	zc->len = READ_ONCE(sqe->len);
	zc->flags = READ_ONCE(sqe->ioprio);
	if (READ_ONCE(sqe->msg_flags))
		return -EINVAL;
	if (zc->flags & ~(IORING_RECVSEND_POLL_FIRST | IORING_RECV_MULTISHOT))
		return -EINVAL;
	/* multishot required */
	if (!(zc->flags & IORING_RECV_MULTISHOT))
		return -EINVAL;
	/* All data completions are posted as aux CQEs. */
	req->flags |= REQ_F_APOLL_MULTISHOT;
```

prep 阶段把 `sqe->len` 作为总预算存进 `zc->len`,只允许 `IORING_RECVSEND_POLL_FIRST`(首次也先 poll)与 `IORING_RECV_MULTISHOT` 两个 `ioprio` 位,没有任何缓冲区指针 —— 数据去向由 ifq 决定。`xa_load()` 只取指针不加引用:ifq 的生命周期由 `ctx->zcrx_ctxs` 与 ring 同步(`io_terminate_zcrx()` 在 ring 退出时先于请求清理运行)。

```c
	if (!(req->flags & REQ_F_POLLED) &&
	    (zc->flags & IORING_RECVSEND_POLL_FIRST))
		return -EAGAIN;
	len = zc->len;
	ret = io_zcrx_recv(req, zc->ifq, sock, 0, issue_flags, &zc->len);
	if (len && zc->len == 0) {
		io_req_set_res(req, 0, 0);
		return IOU_COMPLETE;
	}
	if (unlikely(ret <= 0) && ret != -EAGAIN) {
		if (ret == -ERESTARTSYS)
			ret = -EINTR;
		if (ret == IOU_REQUEUE)
			return IOU_REQUEUE;
		req_set_fail(req);
		io_req_set_res(req, ret, 0);
		return IOU_COMPLETE;
	}
	return IOU_RETRY;
```

`issue()` 可能在提交上下文、armed poll 的 task_work(`IO_URING_F_MULTISHOT`)或 io-wq 中运行(见 11 篇 §3.1)。返回值语义:预算用完 → `IOU_COMPLETE` + `res=0`;`-EAGAIN`/`IOU_RETRY`(同值)→ 留在 poll 上;`IOU_REQUEUE` → 排到队尾;其他负值 → `req_set_fail()` 后以该错误完成 multishot。开头的 `sock_from_file()` 失败返回 `-ENOTSOCK`。

### 4.9 `io_uring/zcrx.c:1962(io_zcrx_recv)` / `io_uring/zcrx.c:1916(io_zcrx_tcp_recvmsg)` —— 只支持 TCP

`io_zcrx_recv()` 用 `READ_ONCE(sk->sk_prot)->recvmsg != tcp_recvmsg` 判断协议(TCP 与 IPv6 的 `tcpv6_prot` 都指向它),否则 `-EPROTONOSUPPORT`;`sock_rps_record_flow(sk)` 与 `tcp_recvmsg()` 的做法一致,让 RPS 把后续包送到当前 CPU;然后进入 `io_zcrx_tcp_recvmsg()`:

```c
	unsigned int len = *outlen;
	struct io_zcrx_args args = {
		.req = req,
		.ifq = ifq,
	};
	read_descriptor_t rd_desc = {
		.count = len ? len : UINT_MAX,
		.arg.data = &args,
	};
	lock_sock(sk);
	ret = tcp_read_sock(sk, &rd_desc, io_zcrx_recv_skb);
	if (len && ret > 0)
		*outlen = len - ret;
	if (ret <= 0) {
		if (ret < 0 || sock_flag(sk, SOCK_DONE))
			goto out;
		if (sk->sk_err)
			ret = sock_error(sk);
		else if (sk->sk_shutdown & RCV_SHUTDOWN)
			goto out;
		else if (sk->sk_state == TCP_CLOSE)
			ret = -ENOTCONN;
		else
			ret = -EAGAIN;
	} else if ((issue_flags & IO_URING_F_MULTISHOT) &&
		   (unlikely(args.nr_skbs > IO_SKBS_PER_CALL_LIMIT) ||
		    args.stopped_early)) {
		ret = IOU_REQUEUE;
	}
```

持 `lock_sock(sk)` 调 `tcp_read_sock()`(`net/ipv4/tcp.c:1753(tcp_read_sock)`),actor 返回值 ≤ 0 时 `__tcp_read_sock()`(`net/ipv4/tcp.c:1675(__tcp_read_sock)`)停止并把它作为返回值 —— 所以 `io_zcrx_recv_skb()` 返回 `-EAGAIN` 能把"一次处理 20 个 skb"的限制传出来。`rd_desc.count` 是剩余预算(用户没给 `len` 时为 `UINT_MAX`),`*outlen` 回写剩余量。`ret <= 0` 分支把 socket 状态翻译成 io_uring 语义:负值/`SOCK_DONE` 原样返回,`sk_err` → `sock_error()`,`RCV_SHUTDOWN`/`TCP_CLOSE` → 0/-ENOTCONN,否则 `-EAGAIN`。函数末尾还有一个 `SOCK_DONE` 分支(注释 "Make it to retry until it finally gets 0."):multishot 返回 `IOU_REQUEUE`,非 multishot 返回 `-EAGAIN`,即对端关闭后要一直重试到 `tcp_read_sock()` 真正返回 0,才由 `io_recvzc()` 投最终的 `res=0` CQE。

### 4.10 `io_uring/zcrx.c:1811(io_zcrx_recv_skb)` —— 逐 skb 的 actor

```c
	struct io_zcrx_args *args = desc->arg.data;
	struct io_zcrx_ifq *ifq = args->ifq;
	struct io_kiocb *req = args->req;
	/* ... */
	len = min_t(size_t, len, desc->count);
	/* __tcp_read_sock() always calls io_zcrx_recv_skb one last time, even
	 * if desc->count is already 0. ... Return early in this case. */
	if (!len)
		return 0;
	if (unlikely(args->nr_skbs++ > IO_SKBS_PER_CALL_LIMIT))
		return -EAGAIN;
	if (unlikely(offset < skb_headlen(skb))) {
		/* ... 线性区只能拷贝:io_zcrx_copy_chunk(req, ifq, virt_to_page(skb->data), ...) ... */
	}
	start = skb_headlen(skb);
	shi = skb_shinfo(skb);
```

输入:`offset` 是 skb 内未消费起点,`len` 是本 skb 可读量;`len` 先被 `desc->count`(剩余预算)夹住。`nr_skbs` 是**整个 `tcp_read_sock()` 调用**的 skb 计数,超过 20 返回 `-EAGAIN` 让上层 `IOU_REQUEUE`。线性区拷完若还有余量必须恰好到达 `skb_headlen` 才继续。主体是 `shi->frags[]` 循环:

```c
	for (i = 0; i < shi->nr_frags; i++) {
		const skb_frag_t *frag = &shi->frags[i];
		unsigned frag_end = start + skb_frag_size(frag);

		if (offset < frag_end) {
			unsigned copy = min(frag_end - offset, len);
			unsigned frag_off = offset - start;

			ret = io_zcrx_recv_frag(req, ifq, frag, frag_off, copy);
			if (ret < 0)
				goto out;
			offset += ret;
			len -= ret;
			if (len == 0 || ret != copy)
				goto out;
		}
		start = frag_end;
	}
	/* ... skb_walk_frags(skb, frag_iter) { ... 递归 io_zcrx_recv_skb(desc, frag_iter, ...) ... } ... */
out:
	/* Bytes left in len mean an error stopped the walk early. */
	if (len)
		args->stopped_early = true;
	if (offset == start_off)
		return ret;
	desc->count -= (offset - start_off);
	return offset - start_off;
```

每个 frag 要么整体交给 `io_zcrx_recv_frag()`(零拷贝 CQE 的 `len` = frag 大小,所以一个 CQE 对应一个完整 frag),要么出错停止;`ret != copy` 表示拷贝回退只拷了一部分(目标 niov 页满),同样停止。返回值是本 skb 实际消费的字节数(一个都没消费则返回 `ret`),`desc->count` 扣减;`stopped_early` 让上层知道"还有数据但没读完"。

### 4.11 `io_uring/zcrx.c:1783(io_zcrx_recv_frag)` / `io_uring/zcrx.c:1633(io_zcrx_queue_cqe)` —— 零拷贝的核心:不搬数据,只发描述符

```c
	if (unlikely(!skb_frag_is_net_iov(frag)))
		return io_zcrx_copy_frag(req, ifq, frag, off, len);
	niov = netmem_to_net_iov(frag->netmem);
	pp = niov->desc.pp;
	if (!pp || pp->mp_ops != &io_uring_pp_zc_ops || io_pp_to_ifq(pp) != ifq)
		return -EFAULT;
	if (!io_zcrx_queue_cqe(req, niov, ifq, off + skb_frag_off(frag), len))
		return -ENOSPC;
	/*
	 * Prevent it from being recycled while user is accessing it.
	 * It has to be done before grabbing a user reference.
	 */
	page_pool_ref_netmem(net_iov_to_netmem(niov));
	io_zcrx_get_niov_uref(niov);
	return len;
```

三道校验:frag 必须是 net_iov(普通页 → 拷贝回退);`niov->desc.pp` 非空、`mp_ops` 是 io_uring 的、`mp_priv` 正是**本请求的 ifq**(否则 `-EFAULT` —— 例如流被 steering 到了别的队列,或缓冲区已被换到其他池)。然后 `io_zcrx_queue_cqe()` 投 CQE;成功后**先**加 pp 引用(防止 skb 释放时回收)**再**加用户引用(注释明确了顺序),返回 `len`。

```c
	if (!io_defer_get_uncommited_cqe(ctx, &cqe))
		return false;
	cqe->user_data = req->cqe.user_data;
	cqe->res = len;
	cqe->flags = IORING_CQE_F_MORE;
	if (ctx->flags & IORING_SETUP_CQE_MIXED)
		cqe->flags |= IORING_CQE_F_32;
	area = io_zcrx_iov_to_area(niov);
	offset = off + ((u64)net_iov_idx(niov) << ifq->niov_shift);
	rcqe = (struct io_uring_zcrx_cqe *)(cqe + 1);
	rcqe->off = offset + zcrx_area_id_to_token(area->area_id);
	rcqe->__pad = 0;
	return true;
```

返回 false 的唯一原因是 CQ 没有空位(`io_defer_get_uncommited_cqe()` 不走溢出队列)。`off` 是 frag 在 niov 内的偏移(含 `skb_frag_off()`),加上 `niov_idx << niov_shift` 得到 area 内偏移,再加上 `area_id << 48`。用户态:`data = area_base + (rcqe->off & ~IORING_ZCRX_AREA_MASK)`;归还时 `rqe->off` 的高位沿用 `rcqe->off & IORING_ZCRX_AREA_MASK`,`niov_idx` 部分按 `io_parse_rqe()` 的编码填写。

### 4.12 `io_uring/zcrx.c:1726(io_zcrx_copy_chunk)` / `io_uring/zcrx.c:1659(io_alloc_fallback_niov)` —— 拷贝回退

```c
	while (len) {
		struct io_copy_cache cc;
		struct net_iov *niov;
		size_t n;

		niov = io_alloc_fallback_niov(ifq);
		if (!niov) {
			ret = -ENOMEM;
			break;
		}
		cc.page = io_zcrx_iov_page(niov);
		cc.offset = 0;
		cc.size = PAGE_SIZE;
		n = io_copy_page(&cc, src_page, src_offset, len);
		if (!io_zcrx_queue_cqe(req, niov, ifq, 0, n)) {
			io_zcrx_return_niov(niov);
			ret = -ENOSPC;
			break;
		}
		io_zcrx_get_niov_uref(niov);
		src_offset += n;
		len -= n;
		copied += n;
	}
	return copied ? copied : ret;
```

拷贝回退(`ZCRX_REG_NODEV`、dmabuf 以外的普通页 frag、线性区)按 **PAGE_SIZE 为单位**分配目标:每页一个 niov(`io_alloc_fallback_niov()` 持 `alloc_lock` 从 freelist 取,`page_pool_fragment_netmem(…, 1)` 让 pp 引用为 1 —— 之后 skb 不持有它,所以用户归还时 `zcrx_put_refill_niov()` 发现 `desc.pp != pp`,经 `io_zcrx_return_niov()` 回 freelist),`io_copy_page()`(`io_uring/zcrx.c:1686(io_copy_page)`)用 `kmap_local_page()` 逐页 `memcpy`,并对 `folio_test_partial_kmap()` 的页做页边界切分;每个 niov 投一个 CQE(`len = n`,最多 PAGE_SIZE)。`io_zcrx_copy_frag()`(`io_uring/zcrx.c:1765(io_zcrx_copy_frag)`)在外层累加 `copy_count`/`copy_bytes` 并触发 `ZCRX_EVENT_COPY`。`kern_readable` 为假(dmabuf)时 `io_alloc_fallback_niov()` 直接返回 NULL,整个请求以 `-ENOMEM` 失败。

### 4.13 `io_uring/zcrx.c:749(zcrx_unregister_user)` / `io_uring/zcrx.c:628(io_close_queue)` —— 拆除

```c
static void zcrx_unregister_user(struct io_zcrx_ifq *ifq, struct io_ring_ctx *ctx)
{
	scoped_guard(spinlock_bh, &ifq->ctx_lock) {
		if (ctx && ifq->master_ctx == ctx) {
			ifq->master_ctx = NULL;
			percpu_ref_put(&ctx->refs);
		}
	}
	if (refcount_dec_and_test(&ifq->user_refs)) {
		io_close_queue(ifq);
		io_zcrx_scrub(ifq);
	}
}
```

```c
	scoped_guard(mutex, &ifq->pp_lock) {
		netdev = ifq->netdev;
		netdev_tracker = ifq->netdev_tracker;
		ifq->netdev = NULL;
	}
	if (netdev) {
		netdev_lock(netdev);
		if (ifq->if_rxq != -1)
			netif_mp_close_rxq(netdev, ifq->if_rxq, &p);
		scoped_guard(mutex, &ifq->pp_lock)
			io_zcrx_unmap_areas(ifq);
		netdev_unlock(netdev);
		netdev_put(netdev, &netdev_tracker);
	}
	ifq->if_rxq = -1;
```

`zcrx_unregister_user()` 是所有"某个 ring 不再用这个 ifq"的汇合点(注册失败、ring 退出、导出 fd 关闭、导入失败),`ctx` 为 NULL 时不动 `master_ctx`。`user_refs` 归零 → `io_close_queue()`:先在 `pp_lock` 下把 `netdev` 剥离到局部变量(之后 `ifq->netdev` 为 NULL,`io_zcrx_ifq_free()` 的断言才可能满足),再 `netdev_lock()` 下 `netif_mp_close_rxq()`(`net/core/netdev_rx_queue.c:306`,要求 `mp_ops`/`mp_priv` 与传入的 `p` 一致)让驱动重配队列 —— 旧页池销毁时 `io_pp_zc_destroy()` 放掉 `refs`;然后在同一 `netdev_lock` 下 `io_zcrx_unmap_areas()`(`io_uring/zcrx.c:339(io_zcrx_unmap_areas)`)清空 DMA 映射;最后 `netdev_put()`。紧接着 `io_zcrx_scrub()` 追回用户手中的缓冲区。`io_terminate_zcrx()`/`io_unregister_zcrx()` 的分工见 §3.8,前者用 `XA_MARK_1` 标记、后者只删标记过的条目,中间允许请求继续运行并再次 scrub。

### 4.14 `io_uring/zcrx.c:1600(io_zcrx_ctrl)` / `io_uring/zcrx.c:795(zcrx_export)` —— 控制面

```c
	if (nr_args)
		return -EINVAL;
	if (copy_from_user(&ctrl, arg, sizeof(ctrl)))
		return -EFAULT;
	if (!mem_is_zero(&ctrl.__resv, sizeof(ctrl.__resv)))
		return -EFAULT;
	zcrx = xa_load(&ctx->zcrx_ctxs, ctrl.zcrx_id);
	if (!zcrx)
		return -ENXIO;
	switch (ctrl.op) {
	case ZCRX_CTRL_FLUSH_RQ:
		return zcrx_flush_rq(ctx, zcrx, &ctrl);
	case ZCRX_CTRL_EXPORT:
		return zcrx_export(ctx, zcrx, &ctrl, arg);
	case ZCRX_CTRL_ARM_EVENT:
		return zcrx_arm_notif(ctx, zcrx, &ctrl);
	case ZCRX_CTRL_ADD_AREA:
		return zcrx_ctrl_add_area(ctx, zcrx, &ctrl);
	}
	return -EOPNOTSUPP;
```

`io_uring_register(IORING_REGISTER_ZCRX_CTRL)` 的 `nr_args` 必须为 0(`io_uring/register.c:1016`),参数是 `struct zcrx_ctrl`;四个 union 成员大小必须相等(`BUILD_BUG_ON`),这样 `copy_to_user(arg, ctrl, sizeof(*ctrl))` 回写时不会越界。`EXPORT` 把 ifq 包成 `[zcrx]` 匿名 inode 文件:

```c
	if (!mem_is_zero(ce, sizeof(*ce)))
		return -EINVAL;
	refcount_inc(&ifq->refs);
	refcount_inc(&ifq->user_refs);
	file = anon_inode_create_getfile("[zcrx]", &zcrx_box_fops,
					 ifq, O_CLOEXEC, NULL);
	if (IS_ERR(file)) {
		zcrx_unregister(ifq, NULL);
		return PTR_ERR(file);
	}
	/* ... get_unused_fd_flags(O_CLOEXEC) → copy_to_user(arg, ctrl) → fd_install() ... */
```

`zcrx_box_fops` 只有 `.release = zcrx_box_release()`(`io_uring/zcrx.c:780(zcrx_box_release)`),关闭 fd 即 `zcrx_unregister(ifq, NULL)`。`import_zcrx()`(`io_uring/zcrx.c:832(import_zcrx)`)用 `CLASS(fd, f)` 取 fd,校验 `f_op == &zcrx_box_fops`,`xa_alloc` + `xa_store` 到导入 ring 的 `zcrx_ctxs`,同样两份引用各 +1;导入 ring 可以用 `IORING_MAP_OFF_ZCRX_REGION` mmap 同一块 rq 区域(`io_zcrx_get_region()` 持 `ctx->mmap_lock`,`io_uring/memmap.c:284`)。`ZCRX_CTRL_FLUSH_RQ`(`zcrx_flush_rq()`,`io_uring/zcrx.c:1524(zcrx_flush_rq)`)服务于 `ZCRX_REG_NODEV`(没有驱动来消费 rqe)或队列已关闭的场景:`zcrx_parse_rq()`(`io_uring/zcrx.c:1486(zcrx_parse_rq)`)与 `io_zcrx_ring_refill()` 共用 `io_parse_rqe()`,每批 32 条,经 `zcrx_return_buffers()`(`io_uring/zcrx.c:1508(zcrx_return_buffers)`)对每个 niov 减 1 个用户引用、`page_pool_unref_and_test()` 归零则 `io_zcrx_return_niov()`,批间 `cond_resched()`、可被致命信号打断。`ZCRX_CTRL_ADD_AREA`(`zcrx_ctrl_add_area()`,`io_uring/zcrx.c:1572(zcrx_ctrl_add_area)`)则是在 `pp_lock` 下再调一次 `__zcrx_create_area()`。

### 4.15 `io_uring/zcrx.c:1441(io_pp_nl_fill)` / `io_uring/zcrx.c:1464(io_pp_uninstall)` / `io_uring/query.c:34(io_query_zcrx)` —— 可观测性与能力查询

```c
	type = rxq ? NETDEV_A_QUEUE_IO_URING : NETDEV_A_PAGE_POOL_IO_URING;
	nest = nla_nest_start(rsp, type);
	if (!nest)
		return -EMSGSIZE;
	if (nla_put_uint(rsp, NETDEV_A_IO_URING_PROVIDER_INFO_RX_BUF_LEN,
			 1ULL << ifq->niov_shift)) {
		nla_nest_cancel(rsp, nest);
		return -EMSGSIZE;
	}
	nla_nest_end(rsp, nest);
	return 0;
```

`nl_fill` 根据调用方是队列 dump(`rxq` 非空,`NETDEV_A_QUEUE_IO_URING`)还是页池 dump(`rxq == NULL`,`NETDEV_A_PAGE_POOL_IO_URING`,由 `page_pool_nl_fill()` 传入)选择嵌套属性,内容只有一个 `rx-buf-len`(`Documentation/netlink/specs/netdev.yaml:137` 的 `io-uring-provider-info`)。`uninstall` 在设备注销时被调用(`dev_memory_provider_uninstall()` 逐队列):持 `pp_lock` 做 `io_zcrx_unmap_areas()` + `io_zcrx_drop_netdev()`,并**清空 `rxq->mp_params`** —— 之后页池销毁触发的 `io_pp_zc_destroy()` 与 `io_close_queue()` 里 `netif_mp_close_rxq()` 的 `mp_ops != old_p->mp_ops` 检查都能安全通过(注释 "Callers holding a netdev ref may get here after we already went thru shutdown")。`io_query_zcrx()` 则返回 `ZCRX_SUPPORTED_REG_FLAGS`、`IORING_ZCRX_AREA_DMABUF`、`__ZCRX_CTRL_LAST`、`sizeof(struct zcrx_rq_hdr)`/`L1_CACHE_BYTES` 与 `ZCRX_FEATURES`,让用户在注册前就能按内核实际支持的 flag/布局构造请求(`io_uring/query.c:48(io_query_zcrx_notif)` 对称地给出事件 mask 与 `zcrx_stats` 的大小/对齐)。

## 5. 配置与开关

| 项 | 位置 | 作用 |
| --- | --- | --- |
| `CONFIG_IO_URING_ZCRX` | `io_uring/Kconfig:6`:`def_bool y`,`depends on IO_URING / PAGE_POOL / INET / NET_RX_BUSY_POLL` | `io_uring/Makefile:19`:`obj-$(CONFIG_IO_URING_ZCRX) += zcrx.o`;关闭时 `io_uring/zcrx.h:96` 起的 `static inline` 桩返回 `-EOPNOTSUPP` |
| `CONFIG_NET_RX_BUSY_POLL` | 同上依赖项 | 与 06 篇的 NAPI 忙轮询共用依赖(推测:`sock_rps_record_flow()`/`io_napi_add()` 路径需要) |
| `CONFIG_DMA_SHARED_BUFFER` | `io_import_dmabuf()`/`io_unmap_dmabuf()`/`io_release_dmabuf()` 用 `IS_ENABLED()` 判断 | 不编译 dma-buf 框架时 dmabuf area 注册返回 `-EINVAL`,umem 路径不受影响 |
| `CONFIG_HAS_DMA` + `CONFIG_DMA_NEED_SYNC` | `zcrx_sync_for_device()` 整体包在 `#if` 内 | 平台 DMA 一致性由硬件保证时为空函数 |
| `CONFIG_PAGE_POOL_STATS` | `net/core/page_pool.c` 的 `alloc_stats`/`recycle_stats` | netlink `page-pool-stats` 中可看到 zcrx 页池的 `ring_full`(即 `io_pp_zc_release_netmem()` 被触发的次数) |
| ring 标志 | `IORING_SETUP_DEFER_TASKRUN`(必需)、`IORING_SETUP_CQE32` 或 `IORING_SETUP_CQE_MIXED`(必需)、`IORING_SETUP_CLAMP`(`rq_entries` 超限夹紧)、`IORING_SETUP_SINGLE_ISSUER`(官方文档建议) | `io_register_zcrx()`/`import_zcrx()` 开头检查 |
| SQE 字段 | `sqe->zcrx_ifq_idx`、`sqe->len`(总预算)、`sqe->ioprio`(`IORING_RECV_MULTISHOT` 必需、`IORING_RECVSEND_POLL_FIRST` 可选) | `io_recvzc_prep()` |
| ethtool(带外) | `ethtool -L <dev> combined N`、`ethtool -G <dev> tcp-data-split on`、`hds-thresh 0`、`ethtool -X` RSS 把其他流引开、`ethtool -N` 把目标流引到 zcrx 队列 | `__netif_mp_open_rxq()` 检查 `hds_config`/`hds_thresh`;设备上不能挂 XDP 程序 |
| netlink `netdev` 族 | `page-pool-get`(`NETDEV_A_PAGE_POOL_IO_URING` → `rx-buf-len`)、队列 dump(`NETDEV_A_QUEUE_IO_URING`) | `Documentation/netlink/specs/netdev.yaml:137`、`:204`、`:348`;见 [../net/05-net-netlink.md](../net/05-net-netlink.md) |
| sysctl | 无 zcrx 专用 sysctl | `io_register_zcrx()` 不读任何 `net.*` sysctl |

tracepoint:`io_uring/zcrx.c` 自身没有埋点(只包含了 `trace/events/page_pool.h`),相关事件来自 page_pool 与 io_uring 通用路径:

| tracepoint | 定义 / 调用点 | 用途 |
| --- | --- | --- |
| `page_pool_state_hold` | `include/trace/events/page_pool.h:68`;`net_mp_niov_set_page_pool()`(`net/core/page_pool.c:1346`) | 每次 niov 从 freelist 交给页池(`io_zcrx_refill_slow()`) |
| `page_pool_state_release` | `include/trace/events/page_pool.h:42`;`page_pool_return_netmem()`(`net/core/page_pool.c:781`) | niov 经 `io_pp_zc_release_netmem()` 回 freelist |
| `page_pool_release` / `page_pool_update_nid` | `include/trace/events/page_pool.h:14`、`:94` | 页池销毁 / NUMA 节点切换(`page_pool_update_nid()` 会把 `alloc.cache` 里的 niov 全部 `page_pool_return_netmem()`) |
| `io_uring_complete` | `include/trace/events/io_uring.h`;`io_fill_cqe_aux()`(`io_uring/io_uring.c:844`) | 事件通知 CQE(`opcode = NOP`,`res = 事件类型`);zcrx 数据 CQE 由 `io_zcrx_queue_cqe()` 直接写,不经过此埋点 |
| `io_uring_task_add` | `io_uring/poll.c:230` | `IOU_REQUEUE` 与 poll 唤醒时的 task_work 排队 |

## 6. 与其他模块的交互

- **上游(io_uring 核心)**:`IORING_REGISTER_ZCRX_IFQ`/`ZCRX_CTRL` 由 `io_uring/register.c:995`–`:1017` 在 `uring_lock` 下分发(register 总览见 [17-io-uring-misc.md](./17-io-uring-misc.md));`ctx->zcrx_ctxs` 在 `io_ring_ctx_alloc()` 中 `xa_init_flags(…, XA_FLAGS_ALLOC)`(`io_uring/io_uring.c:289`),ring 退出/释放时分别调 `io_terminate_zcrx()`/`io_unregister_zcrx()`(§3.8;生命周期见 [01-io-uring-setup.md](./01-io-uring-setup.md))。`IORING_OP_RECV_ZC` 在 `io_issue_defs[]` 中的属性(`audit_skip`、`needs_file`、`unbound_nonreg_file`、`pollin`、`ioprio`)见 `io_uring/opdef.c:522` 与 [04-io-uring-opdef.md](./04-io-uring-opdef.md);multishot + `REQ_F_APOLL_MULTISHOT` 的 armed poll/task_work 机制见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md);big CQE(`CQE32`/`CQE_MIXED`、`IORING_CQE_F_32`)的内存布局见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md);`io_recvzc_prep()`/`io_recvzc()` 与其他 send/recv op 的关系见 [11-io-uring-net.md](./11-io-uring-net.md)。
- **内存**:`io_pin_pages()`、`io_create_region()`/`io_free_region()`(`io_uring/memmap.c:55`、`:215`、`:106`)、`io_account_mem()`(`io_uring/rsrc.c:114`)与 07 篇的 registered buffers 共用一套 pin/记账基础设施,见 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md)、[../memory/48-mm-gup.md](../memory/48-mm-gup.md);rq 区域的 mmap 偏移分发(`IORING_MAP_OFF_ZCRX_REGION`)在 `io_mmap_get_region()`(`io_uring/memmap.c:264(io_mmap_get_region)`),与 01 篇的 `IORING_OFF_*` 区域同一机制。
- **page_pool / netmem**:`netmem_ref`、`struct net_iov`、`struct page_pool`、`__page_pool_get_cached()`、`page_pool_put_unrefed_netmem()`、`page_pool_refill_alloc_cache()` 见 [../net/01-net-skbuff.md](../net/01-net-skbuff.md);memory provider 与 AF_XDP 的 `NET_IOV_DMABUF` 对比见 [../net/14-net-xdp.md](../net/14-net-xdp.md)。zcrx 是继 devmem TCP RX 之后第二个 `memory_provider_ops` 实现,二者都依赖 `PP_FLAG_ALLOW_UNREADABLE_NETMEM`(`include/net/page_pool/types.h:32`)—— 只有声明"能处理 CPU 不可读 netmem"的驱动才会从 `rxq->mp_params` 取 `mp_ops`(`net/core/page_pool.c:275`),本树中 mlx5/bnxt/bnge/fbnic/gve 等设置了该标志。
- **网卡队列与 netdev**:`netif_mp_open_rxq()`/`netif_mp_close_rxq()`、`netdev_rx_queue_reconfig()`、`struct netdev_rx_queue.mp_params`、队列租借(lease)见 [../net/02-net-device.md](../net/02-net-device.md);驱动 NAPI poll 中调用 `page_pool_alloc_netmems()` 的位置见 [../net/03-net-tx-rx.md](../net/03-net-tx-rx.md);netlink `netdev` 族的 fill 回调结构见 [../net/05-net-netlink.md](../net/05-net-netlink.md)。
- **TCP 协议栈**:`tcp_read_sock()`/`__tcp_read_sock()`(`net/ipv4/tcp.c:1753`、`:1675`)、`tcp_data_ready()`/`sk_data_ready`(`net/ipv4/tcp_input.c:5634`)、`tcp_cleanup_rbuf()` 的 ACK 行为见 [../net/09-net-tcp.md](../net/09-net-tcp.md);zcrx 不改变 TCP 的接收队列管理,只是换了一个 `recv_actor`。
- **dma-buf**:`io_import_dmabuf()` 调 `dma_buf_get()`/`dma_buf_attach()`/`dma_buf_map_attachment_unlocked()`,与 devmem 的 `net_devmem_bind_dmabuf()` 同一套接口。
- **不重叠的范围**:send/recvmsg/`SEND_ZC` 归 11 篇;ring 内存区域的 mmap 布局归 01 篇;netlink/netdev 注册细节归 net 篇;NAPI 忙轮询归 06 篇。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers/files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写/splice/fsync/advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close/文件系统元数据操作/uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收(本篇) |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll/epoll/timeout/eventfd/clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel/waitid/futex/msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- `Documentation/networking/iou-zcrx.rst`:官方文档 —— 网卡前置条件(header/data split、flow steering、RSS)、ethtool 配置步骤、用户态注册/rq 映射/收包/归还的完整示例、`rx_buf_len` 的 area chunking 说明;自测程序 `tools/testing/selftests/drivers/net/hw/iou-zcrx.c`。
- `Documentation/networking/page_pool.rst`、`Documentation/networking/netmem.rst`:page_pool 的 API 约定、`netmem_ref` 抽象与 net_iov 的设计动机。
- `Documentation/netlink/specs/netdev.yaml`:`io-uring-provider-info`(`rx-buf-len`)、`page-pool` 的 `io-uring` 嵌套属性、`queue` 的 `io-uring` 属性、`page-pool-get` 操作。
- `include/uapi/linux/io_uring/zcrx.h`:各结构的注释(如 `ZCRX_REG_NODEV` 说明 rqe "might not be automatically consumed and need to be flushed"、`ZCRX_FEATURE_RX_PAGE_SIZE` 的说明);`include/uapi/linux/io_uring/query.h`:`io_uring_query_zcrx` 字段注释。
- `io_uring/zcrx.c` 源码注释:`io_zcrx_recv_skb()` 关于 `__tcp_read_sock()` 多调一次的说明、`io_zcrx_recv_frag()` 关于引用顺序的说明、`io_uring/zcrx.h:60` 起的锁约定。
- `net/core/netdev_rx_queue.c`:`__netif_mp_open_rxq()` 的 `NL_SET_ERR_MSG` 文本即是对驱动/配置要求的权威描述;`net/core/page_pool.c`:`page_pool_init()` 对 memory provider 的约束。
- 外部:liburing 的 `io_uring_register_ifq()`/`io_uring_prep_recv_zc()` 与 `liburing/zcrx.h` 的用户态 refill ring 实现;对照时以本树源码为准。
- 对比阅读:[../net/01-net-skbuff.md](../net/01-net-skbuff.md)(netmem/page_pool 基础)、[../net/14-net-xdp.md](../net/14-net-xdp.md)(AF_XDP 的 UMEM/fill queue 与 zcrx 的 area/rq 对照)、[../net/09-net-tcp.md](../net/09-net-tcp.md)(`tcp_read_sock` 与 `tcp_recvmsg` 的 copy 路径对比)、[11-io-uring-net.md](./11-io-uring-net.md)(zerocopy 发送,另一个方向的"零拷贝")。
