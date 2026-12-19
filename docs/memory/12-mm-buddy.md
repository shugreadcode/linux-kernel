# 12 伙伴系统:页面分配器

> **对应源码**:`mm/page_alloc.c`、`mm/page_alloc.h`、`include/linux/mmzone.h`、`include/linux/pageblock-flags.h`、`include/linux/gfp_types.h`、`mm/mm_init.c`、`mm/memblock.c`、`mm/page_isolation.c`、`mm/page_reporting.c`
> **内核版本**:v7.3.9

## 1. 概述

伙伴系统(buddy allocator)是内核最底层的**物理页分配器**。它只以"页"为单位工作:向上给 slab/slub、页缓存、页表、驱动 DMA 提供 `struct page`,向下接管 `memblock` 释放出来的全部可用物理内存。

它要解决的核心问题是**外部碎片(external fragmentation)**:

- 如果只按"页"分配,连续空闲页会被打散,后续想要 2 MiB 连续物理内存(THP、DMA、hugetlb)就很难拿到;
- 如果只按"大块"分配,小块请求会浪费大量内存。

伙伴系统的做法是把空闲页按 **2 的幂(order)** 组织成 11 条链表:一条 order-0 链表放 4 KiB 的块,一条 order-1 链表放 8 KiB 的块,依此类推到 order-10(4 MiB)。分配时**从刚好够用的 order 拿,不够就向上一级拆分**;释放时**检查"伙伴"(buddy)是否也空闲,是就逐级合并**。

三个基本概念:

| 概念 | 含义 |
| ---- | ---- |
| **order(阶)** | `2^order` 个连续页。order-0 = 4 KiB,order-10 = 4 MiB |
| **buddy(伙伴)** | 同一 order 下与当前块**大小相同、起始 PFN 互为按位取反**的那一块 |
| **pageblock(页块)** | `pageblock_nr_pages` 个页(通常 2 MiB),是**迁移类型**的粒度单位 |

与其它子系统的分工:

| 层 | 职责 |
| -- | ---- |
| `memblock` | 启动早期管理物理内存,内核起来后把空闲页**一次性交给**伙伴系统(`memblock_free_all()`) |
| **伙伴系统** | 按 order 分配/释放物理页,处理合并、迁移类型、PCP、水位线 |
| slab/slub | 在伙伴系统之上按对象大小切分,服务 `kmalloc()` |
| 页缓存/匿名页 | 通过 `alloc_pages()` 一类接口向伙伴系统要页 |

## 2. 关键数据结构

### 2.1 `struct zone`:每个内存域一套伙伴系统

伙伴系统**不是全局一个**,而是**每个 `struct zone` 一套**:

```c
/* include/linux/mmzone.h:981 */
struct zone {
	/* Read-mostly fields */

	/* zone watermarks, access with *_wmark_pages(zone) macros */
	unsigned long _watermark[NR_WMARK];
	unsigned long watermark_boost;

	unsigned long nr_reserved_highatomic;
	unsigned long nr_free_highatomic;

	/* ... */
	long lowmem_reserve[MAX_NR_ZONES];
	/* ... */
	struct per_cpu_pages	__percpu *per_cpu_pageset;
	struct per_cpu_zonestat	__percpu *per_cpu_zonestats;

	/* ... */
	atomic_long_t		managed_pages;
	unsigned long		spanned_pages;
	unsigned long		present_pages;

	/* Write-intensive fields used from the page allocator */
	CACHELINE_PADDING(_pad1_);

	/* free areas of different sizes */
	struct free_area	free_area[NR_PAGE_ORDERS];

	/* ... */
	unsigned long		flags;

	/* Primarily protects free_area */
	spinlock_t		lock;
	/* ... */
};
```

与伙伴系统直接相关的字段:

| 字段 | 含义 |
| ---- | ---- |
| `free_area[NR_PAGE_ORDERS]` | **核心**:每个 order 一条记录 |
| `lock` | 保护 `free_area` 的自旋锁,`__rmqueue()`/`__free_one_page()` 都要持有 |
| `_watermark[WMARK_MIN/LOW/HIGH/PROMO]` | 四条水位线 |
| `watermark_boost` | 由 fragmentation boosting 临时抬高的量,`wmark_pages()` 会加上它 |
| `lowmem_reserve[]` | 低 zone 为高 zone 保留的页数(防止高层 zone 把低层内存耗尽) |
| `managed_pages` | 真正交给伙伴系统管理的页数(= present − reserved) |
| `nr_free_highatomic` | `MIGRATE_HIGHATOMIC` 上的空闲页数 |
| `per_cpu_pageset` | 每 CPU 页缓存(见 2.4) |
| `flags` | `ZONE_BOOSTED_WATERMARK`、`ZONE_BELOW_HIGH` 等状态位 |

### 2.2 `struct free_area`:order × 迁移类型 的二维链表

```c
/* include/linux/mmzone.h:195 */
struct free_area {
	struct list_head	free_list[MIGRATE_TYPES];
	unsigned long		nr_free;
};
```

即:**每个 order 有 `MIGRATE_TYPES` 条链表**,每条链表上的块大小相同(order 相同)、迁移类型相同。`nr_free` 是**该 order 下所有迁移类型的块数**(单位是"块",不是"页")。

```text
zone->free_area[0]  order-0  (4 KiB)   nr_free
    free_list[MIGRATE_UNMOVABLE]    → page → page → ...
    free_list[MIGRATE_MOVABLE]      → page → ...
    free_list[MIGRATE_RECLAIMABLE]  → (空)
    free_list[MIGRATE_HIGHATOMIC]   → (空)
    free_list[MIGRATE_CMA]          → (空)
    free_list[MIGRATE_ISOLATE]      → (空)
zone->free_area[1]  order-1  (8 KiB)
    ...
zone->free_area[10] order-10 (4 MiB)  ← MAX_PAGE_ORDER
```

几个常量(`include/linux/mmzone.h:31-63`):

| 宏 | 值 | 含义 |
| -- | -- | ---- |
| `MAX_PAGE_ORDER` | 10(x86 默认) | 最大分配阶,即 4 MiB |
| `NR_PAGE_ORDERS` | `MAX_PAGE_ORDER + 1` = 11 | `free_area[]` 数组长度 |
| `PAGE_BLOCK_MAX_ORDER` | 10 | pageblock 的上界 |
| `PAGE_ALLOC_COSTLY_ORDER` | 3 | "昂贵"分配的门槛(32 KiB),影响回收/压缩策略 |
| `pageblock_order` | `MIN(HPAGE_PMD_ORDER, PAGE_BLOCK_MAX_ORDER)` = 9 | 一个 pageblock 2 MiB |

> **注意 `pageblock_order` 与 `MAX_PAGE_ORDER` 不一定相等**:x86_64 开了 THP 时 `pageblock_order = 9`(2 MiB),而 `MAX_PAGE_ORDER = 10`(4 MiB)。所以一个 order-10 的空闲块**横跨 2 个 pageblock**。`change_pageblock_range()`(`mm/page_alloc.c:918`)就是为此而设的,它按 `1 << (start_order - pageblock_order)` 个 pageblock 逐个改迁移类型。

### 2.3 迁移类型(migratetype)

```c
/* include/linux/mmzone.h:118 */
enum migratetype {
	MIGRATE_UNMOVABLE,
	MIGRATE_MOVABLE,
	MIGRATE_RECLAIMABLE,
	MIGRATE_PCPTYPES,	/* the number of types on the pcp lists */
	MIGRATE_HIGHATOMIC = MIGRATE_PCPTYPES,
#ifdef CONFIG_CMA
	MIGRATE_CMA,
	__MIGRATE_TYPE_END = MIGRATE_CMA,
#else
	__MIGRATE_TYPE_END = MIGRATE_HIGHATOMIC,
#endif
#ifdef CONFIG_MEMORY_ISOLATION
	MIGRATE_ISOLATE,	/* can't allocate from here */
#endif
	MIGRATE_TYPES
};
```

| 类型 | 用途 | 能否被 fallback |
| ---- | ---- | --------------- |
| `MIGRATE_UNMOVABLE` | 内核对象、页表、驱动缓冲:分配后**不能迁移** | 是 |
| `MIGRATE_MOVABLE` | 用户匿名页、页缓存:可以迁移/回收 | 是 |
| `MIGRATE_RECLAIMABLE` | 可回收的 slab(如 dentry/inode cache) | 是 |
| `MIGRATE_HIGHATOMIC` | 高阶原子分配的**预留储备**,平时不动 | 仅 `ALLOC_HIGHATOMIC`/OOM 可用 |
| `MIGRATE_CMA` | 只允许 movable 分配,给 `cma_alloc()` 用 | 仅 `ALLOC_CMA` 可用 |
| `MIGRATE_ISOLATE` | 正在被隔离(热插拔/offline),**禁止分配** | 否 |

`MIGRATE_PCPTYPES = 3` 是前三个"常规"类型,也就是 **PCP 链表和 fallback 表**的下标范围。

**迁移类型按 pageblock 记录**,存在 `pageblock_flags`(SPARSEMEM 下在 `struct mem_section` 中):

```c
/* include/linux/pageblock-flags.h:17 */
enum pageblock_bits {
	PB_migrate_0,
	PB_migrate_1,
	PB_migrate_2,
	PB_compact_skip,	/* If set the block is skipped by compaction */
#ifdef CONFIG_MEMORY_ISOLATION
	PB_migrate_isolate,	/* If set the block is isolated */
#endif
	__NR_PAGEBLOCK_BITS
};
```

读/写用 `get_pfnblock_migratetype()` / `set_pfnblock_migratetype()`(`mm/page_alloc.c:442` 附近)。

### 2.4 空闲页的表示:`PG_buddy` + `page->private`

一个块在链表上时:

- `page->flags` 带 `PG_buddy`(即 `PageBuddy()` 为真);
- `page->private` 存该块的 **order**;
- `page->buddy_list` 把同级同类型的块串起来。

```c
/* mm/page_alloc.c:727 */
static inline void set_buddy_order(struct page *page, unsigned int order)
{
	set_page_private(page, order);
	__SetPageBuddy(page);
}
```

查询 order 时用 `buddy_order()`(`mm/page_alloc.h:111`),**必须持有 `zone->lock`**,否则可能读到正在被合并/拆分的中间值。

找"伙伴"就是一次按位异或:

```c
/* mm/page_alloc.h:201 */
static inline struct page *find_buddy_page_pfn(struct page *page,
		unsigned long pfn, unsigned int order, unsigned long *buddy_pfn)
{
	unsigned long __buddy_pfn = __find_buddy_pfn(pfn, order);
	struct page *buddy;

	buddy = page + (__buddy_pfn - pfn);
	if (buddy_pfn)
		*buddy_pfn = __buddy_pfn;

	if (page_is_buddy(page, buddy, order))
		return buddy;
	return NULL;
}
```

`__find_buddy_pfn(pfn, order)` 就是 `pfn ^ (1 << order)`。合并后新块的起始 PFN 是 `buddy_pfn & pfn`(两者按位与,即把最低的那个差异位清零)。

**伙伴必须同时满足以下条件才会被合并**:

- `page_is_buddy()`(`mm/page_alloc.h:143`):`PageBuddy(buddy)` 为真**或** `page_is_guard(buddy)`(`CONFIG_DEBUG_PAGEALLOC` 下的 guard page)、`buddy_order(buddy) == order`、两个块在同一个 zone、`page_count(buddy) == 0`;
- `__free_one_page()` 里额外检查:当 `order >= pageblock_order` 时,两个块的迁移类型都必须 `migratetype_is_mergeable()`(即 `< MIGRATE_PCPTYPES`,否则 CMA/HIGHATOMIC/ISOLATE 的记账会被破坏)。

### 2.5 `struct per_cpu_pages`:每 CPU 页缓存(PCP)

```c
/* include/linux/mmzone.h:846 */
struct per_cpu_pages {
	spinlock_t lock;	/* Protects lists field */
	int count;		/* number of pages in the list */
	int high;		/* high watermark, emptying needed */
	int high_min;		/* min high watermark */
	int high_max;		/* max high watermark */
	int batch;		/* chunk size for buddy add/remove */
	u8 flags;		/* protected by pcp->lock */
	u8 alloc_factor;	/* batch scaling factor during allocate */
#ifdef CONFIG_NUMA
	u8 expire;		/* When 0, remote pagesets are drained */
#endif
	short free_count;	/* consecutive free count */

	/* Lists of pages, one per migrate type stored on the pcp-lists */
	struct list_head lists[NR_PCP_LISTS];
} ____cacheline_aligned_in_smp;
```

PCP 存在的理由:**每次 order-0 分配/释放都要拿 `zone->lock` 的话,多核下锁竞争会成为瓶颈**。所以每个 CPU 维护一个小缓存,批量从 buddy 拿、批量还回去。

| 字段 | 含义 |
| ---- | ---- |
| `count` | 当前缓存的**页数**(不是块数) |
| `high` | 上限,超过就批量还回 buddy |
| `batch` | 每次批量拿/还的页数 |
| `alloc_factor` | 连续分配时按 2 的幂放大 batch 的因子(上限 `CONFIG_PCP_BATCH_SCALE_MAX`) |
| `lists[NR_PCP_LISTS]` | 按 (migratetype, order) 分桶 |

`NR_PCP_LISTS`(`include/linux/mmzone.h:829`)= `MIGRATE_PCPTYPES * (PAGE_ALLOC_COSTLY_ORDER + 1) + NR_PCP_THP` = `3 * 4 + 2` = **14**。也就是说 PCP 缓存 order 0–3 的常规类型,外加两个 THP 专用桶(movable 一个、unmovable/reclaimable 共用一个)。

哪些 order 走 PCP 由 `pcp_allowed_order()`(`mm/page_alloc.c:679`)决定:

```c
static inline bool pcp_allowed_order(unsigned int order)
{
	if (order <= PAGE_ALLOC_COSTLY_ORDER)
		return true;
#ifdef CONFIG_TRANSPARENT_HUGEPAGE
	if (is_pmd_order(order))
		return true;
#endif
	return false;
}
```

### 2.6 `struct alloc_context` 与 `ALLOC_*` 标志

```c
/* mm/page_alloc.h:79 */
struct alloc_context {
	struct zonelist *zonelist;
	const nodemask_t *nodemask;
	struct zoneref *preferred_zoneref;
	int migratetype;

	enum zone_type highest_zoneidx;
	bool spread_dirty_pages;
	/* Only flags that are global to the whole allocation go here. */
	unsigned int alloc_flags;
	/* Set by __alloc_pages_slowpath() before reclaim and compaction */
	unsigned int reclaim_compact_order;
};
```

`alloc_flags` 是**分配器内部**的标志,与用户可见的 GFP 标志不同(`mm/page_alloc.h:15-64`):

| 标志 | 值 | 含义 |
| ---- | -- | ---- |
| `ALLOC_WMARK_MIN/LOW/HIGH` | 0/1/2 | 用哪条水位线检查 |
| `ALLOC_NO_WATERMARKS` | 0x04 | 完全不检查水位线 |
| `ALLOC_OOM` | 0x08 | OOM killer 正在运行,可以动用最后储备(!MMU 下退化为 `ALLOC_NO_WATERMARKS`) |
| `ALLOC_NON_BLOCK` | 0x10 | 调用者不能睡眠(如 `GFP_ATOMIC`) |
| `ALLOC_MIN_RESERVE` | 0x20 | `__GFP_HIGH`:可动用 min 水位线以下的 50% |
| `ALLOC_CPUSET` | 0x40 | 需要检查 cpuset 的 mems_allowed |
| `ALLOC_CMA` | 0x80 | 允许从 CMA 区分配 |
| `ALLOC_NOFRAGMENT` | 0x100 | 尽量不做跨迁移类型 fallback(减少碎片) |
| `ALLOC_HIGHATOMIC` | 0x200 | 允许动用 `MIGRATE_HIGHATOMIC` |
| `ALLOC_NOLOCK` | 0x400 | 只用 `spin_trylock`,不阻塞 |
| `ALLOC_KSWAPD` | 0x800 | 允许唤醒 kswapd |
| `ALLOC_RESERVES` | — | `ALLOC_MIN_RESERVE \| ALLOC_HIGHATOMIC \| ALLOC_OOM` |
| `ALLOC_MASK_ATOMIC` | — | `ALLOC_NON_BLOCK \| ALLOC_MIN_RESERVE` |

### 2.7 GFP 标志与迁移类型的映射

GFP 标志里只有两位决定迁移类型(`include/linux/gfp_types.h:62-96`):

```c
#define ___GFP_MOVABLE		BIT(___GFP_MOVABLE_BIT)
#define ___GFP_RECLAIMABLE	BIT(___GFP_RECLAIMABLE_BIT)
```

映射关系(`mm/page_alloc.h:310`):

```c
static inline int gfp_migratetype(const gfp_t gfp_flags)
{
	VM_WARN_ON((gfp_flags & GFP_MOVABLE_MASK) == GFP_MOVABLE_MASK);
	BUILD_BUG_ON((1UL << GFP_MOVABLE_SHIFT) != ___GFP_MOVABLE);
	BUILD_BUG_ON((___GFP_MOVABLE >> GFP_MOVABLE_SHIFT) != MIGRATE_MOVABLE);
	BUILD_BUG_ON((___GFP_RECLAIMABLE >> GFP_MOVABLE_SHIFT) != MIGRATE_RECLAIMABLE);
	BUILD_BUG_ON(((___GFP_MOVABLE | ___GFP_RECLAIMABLE) >>
		      GFP_MOVABLE_SHIFT) != MIGRATE_HIGHATOMIC);

	if (unlikely(page_group_by_mobility_disabled))
		return MIGRATE_UNMOVABLE;

	/* Group based on mobility */
	return (__force unsigned long)(gfp_flags & GFP_MOVABLE_MASK) >> GFP_MOVABLE_SHIFT;
}
```

| GFP 标志 | 迁移类型 | 典型调用者 |
| -------- | -------- | ---------- |
| 无 | `MIGRATE_UNMOVABLE` | `GFP_KERNEL`(大多数内核分配) |
| `__GFP_MOVABLE` | `MIGRATE_MOVABLE` | 用户匿名页、`GFP_HIGHUSER_MOVABLE` |
| `__GFP_RECLAIMABLE` | `MIGRATE_RECLAIMABLE` | 可回收 slab |
| 两者都设 | `MIGRATE_HIGHATOMIC` | 仅内部使用,**外部设置会触发 `VM_WARN_ON`** |

其它常用 GFP 标志(`include/linux/gfp_types.h`):

| 标志 | 含义 |
| ---- | ---- |
| `__GFP_DMA` / `__GFP_DMA32` / `__GFP_HIGHMEM` | 限制可用的 zone 类型 |
| `__GFP_HIGH` | 高优先级,可动用 50% 的 min 储备 |
| `__GFP_ATOMIC` ≈ `__GFP_HIGH \| __GFP_KSWAPD_RECLAIM` | 不能睡眠、不能直接回收 |
| `__GFP_DIRECT_RECLAIM` | 允许调用者自己执行直接回收 |
| `__GFP_KSWAPD_RECLAIM` | 允许唤醒 kswapd |
| `__GFP_IO` / `__GFP_FS` | 回收时允许启动 I/O / 文件系统操作 |
| `__GFP_ZERO` | 返回清零页 |
| `__GFP_COMP` | 组合成 compound page(folio) |
| `__GFP_NOWARN` | 失败时不打印警告 |
| `__GFP_NORETRY` | 失败就放弃,不重试 |
| `__GFP_RETRY_MAYFAIL` | 可以重试,但最终允许失败 |
| `__GFP_NOFAIL` | 不允许失败(会一直重试) |
| `__GFP_THISNODE` | 只在指定节点分配,不做 fallback |
| `__GFP_ACCOUNT` | 计入 memcg 配额 |
| `__GFP_NOLOCK` | 内部:分配路径只用 `spin_trylock` |

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    A["alloc_pages(gfp, order)"] --> B["prepare_alloc_pages()
    确定 zonelist / migratetype / highest_zoneidx"]
    B --> C["get_page_from_freelist() 快路径"]
    C --> D{"zone_watermark_fast()?"}
    D -->|否| E["下一个 zone"]
    E --> C
    D -->|是| F{"order 允许走 PCP?"}
    F -->|是| G["rmqueue_pcplist()"]
    F -->|否| H["rmqueue_buddy()"]
    G --> I{"PCP 链表为空?"}
    I -->|是| J["rmqueue_bulk() 批量补充
    持 zone->lock"]
    I -->|否| K["从 PCP 取一页"]
    J --> H2["__rmqueue()"]
    H --> H2
    H2 --> L{"free_list 有块?"}
    L -->|是| M["__rmqueue_smallest()
    expand() 拆分"]
    L -->|否| N["__rmqueue_claim()
    / __rmqueue_steal() 回退"]
    N --> M
    M --> O["prep_new_page()"]
    K --> O
    O --> P["返回 page"]
    C -->|全部失败| Q["__alloc_pages_slowpath()
    回收 / 压缩 / OOM"]
```

### 3.2 快速路径:`get_page_from_freelist()`

`__alloc_pages_noprof()`(`mm/page_alloc.c:5556`)的骨架:

```c
	page = __alloc_frozen_pages_noprof(gfp, order, preferred_nid, nodemask,
					   alloc_flags);
```

`__alloc_frozen_pages_noprof()` 先做 `prepare_alloc_pages()`,再走 `get_page_from_freelist()`(`mm/page_alloc.c:3829`):

```c
	for_next_zone_zonelist_nodemask(zone, z, ac->highest_zoneidx,
					ac->nodemask) {
		/* ... cpuset / dirty balancing 检查 ... */

		cond_accept_memory(zone, order, alloc_flags);

		if (test_bit(ZONE_BELOW_HIGH, &zone->flags))
			goto check_alloc_wmark;

		mark = high_wmark_pages(zone);
		if (zone_watermark_fast(zone, order, mark,
					ac->highest_zoneidx, alloc_flags,
					gfp_mask))
			goto try_this_zone;
		else
			set_bit(ZONE_BELOW_HIGH, &zone->flags);

check_alloc_wmark:
		mark = wmark_pages(zone, alloc_flags & ALLOC_WMARK_MASK);
		if (!zone_watermark_fast(zone, order, mark,
				       ac->highest_zoneidx, alloc_flags,
				       gfp_mask)) {
			/* ... deferred pages / ALLOC_NO_WATERMARKS / node reclaim ... */
			continue;
		}

try_this_zone:
		page = rmqueue(preferred_zone, zone, order,
				gfp_mask, alloc_flags, ac->migratetype);
		if (page) {
			prep_new_page(page, order, gfp_mask, alloc_flags);
			return page;
		}
		/* ... */
	}
```

三个要点:

1. **两段式水位检查**:先看 `high` 水位线,不过就设置 `ZONE_BELOW_HIGH` 并退回检查本次分配真正要求的水位线(`ALLOC_WMARK_MASK`)。这样能尽早发现"这个 zone 开始紧张了",让 PCP 提前排空。
2. **zonelist 顺序**:从 `preferred_zoneref` 开始按 NUMA 距离依次扫描。`ALLOC_NOFRAGMENT` 会阻止跨到远端节点(除非本地完全没内存),避免把远端 zone 打碎。
3. **拿到 page 之后才做 `prep_new_page()`**,包括 `post_alloc_hook()`、`__GFP_COMP` 组合、`__GFP_ZERO` 清零。

### 3.3 PCP 快路径

`rmqueue()`(`mm/page_alloc.c:3442`)是分配的统一入口:

```c
static inline
struct page *rmqueue(struct zone *preferred_zone,
			struct zone *zone, unsigned int order,
			gfp_t gfp_flags, unsigned int alloc_flags,
			int migratetype)
{
	struct page *page;

	if (likely(pcp_allowed_order(order))) {
		page = rmqueue_pcplist(preferred_zone, zone, order,
				       migratetype, alloc_flags);
		if (likely(page))
			goto out;
	}

	page = rmqueue_buddy(preferred_zone, zone, order, alloc_flags,
							migratetype);
out:
	/* Separate test+clear to avoid unnecessary atomics */
	if ((alloc_flags & ALLOC_KSWAPD) &&
	    unlikely(test_bit(ZONE_BOOSTED_WATERMARK, &zone->flags))) {
		clear_bit(ZONE_BOOSTED_WATERMARK, &zone->flags);
		wakeup_kswapd(zone, 0, 0, zone_idx(zone));
	}
	return page;
}
```

`rmqueue_pcplist()`(`mm/page_alloc.c:3400`)用 **`pcp_spin_trylock`** 而不是自旋等待:拿不到锁就直接返回 NULL,让调用者退回 `rmqueue_buddy()`(那里会正常拿 `zone->lock`)。这是为了避免中断上下文里的自旋死锁。

PCP 为空时调用 `__rmqueue_pcplist()`(`mm/page_alloc.c:3355`),它用 `rmqueue_bulk()`(`mm/page_alloc.c:2562`)**一次性拿一批**:

```c
	for (i = 0; i < count; ++i) {
		struct page *page = __rmqueue(zone, order, migratetype,
					      alloc_flags, &rmqm);
		if (unlikely(page == NULL))
			break;
		list_add_tail(&page->pcp_list, list);
	}
```

一次批量能拿多少由 `nr_pcp_alloc()`(`mm/page_alloc.c:3303`)算出,核心逻辑:

```c
	if (order)
		batch = base_batch;
	else
		batch = (base_batch << pcp->alloc_factor);
	/* ... */
	if (batch > 1)
		batch = max(batch >> order, 2);
```

`alloc_factor` 在连续分配时逐次 +1(上限 `CONFIG_PCP_BATCH_SCALE_MAX`,默认 5),**连续分配时批量指数级放大**;释放时 `free_frozen_page_commit()` 又把它右移一位降回来。

### 3.4 伙伴分配核心:`__rmqueue()` → `__rmqueue_smallest()` → `expand()`

`rmqueue_buddy()`(`mm/page_alloc.c:3248`)持 `zone->lock` 后调用 `__rmqueue()`(`mm/page_alloc.c:2493`):

```c
static __always_inline struct page *
__rmqueue(struct zone *zone, unsigned int order, int migratetype,
	  unsigned int alloc_flags, enum rmqueue_mode *mode)
{
	struct page *page;

	/* CMA 平衡:如果一半以上空闲页在 CMA,优先从 CMA 拿 */
	if (IS_ENABLED(CONFIG_CMA)) {
		if (alloc_flags & ALLOC_CMA &&
		    zone_page_state(zone, NR_FREE_CMA_PAGES) >
		    zone_page_state(zone, NR_FREE_PAGES) / 2) {
			page = __rmqueue_cma_fallback(zone, order);
			if (page)
				return page;
		}
	}

	switch (*mode) {
	case RMQUEUE_NORMAL:
		page = __rmqueue_smallest(zone, order, migratetype);
		if (page)
			return page;
		fallthrough;
	case RMQUEUE_CMA:
		if (alloc_flags & ALLOC_CMA) { /* ... */ }
		fallthrough;
	case RMQUEUE_CLAIM:
		page = __rmqueue_claim(zone, order, migratetype, alloc_flags);
		if (page) { *mode = RMQUEUE_NORMAL; return page; }
		fallthrough;
	case RMQUEUE_STEAL:
		if (!(alloc_flags & ALLOC_NOFRAGMENT)) {
			page = __rmqueue_steal(zone, order, migratetype);
			if (page) { *mode = RMQUEUE_STEAL; return page; }
		}
	}
	return NULL;
}
```

`*mode` 是一个**记忆位**:批量分配时(`rmqueue_bulk()` 在持锁状态下循环调用),上次在哪个模式找到页,下次就直接从那里开始,省掉重复搜索。

`__rmqueue_smallest()`(`mm/page_alloc.c:1921`)从目标 order 向上找第一个非空链表:

```c
	for (current_order = order; current_order < NR_PAGE_ORDERS; ++current_order) {
		area = &(zone->free_area[current_order]);
		page = get_page_from_free_area(area, migratetype);
		if (!page)
			continue;

		page_del_and_expand(zone, page, order, current_order,
				    migratetype);
		return page;
	}
	return NULL;
```

`page_del_and_expand()`(`mm/page_alloc.c:1762`)把它从链表上摘下来,再调用 `expand()`(`mm/page_alloc.c:1734`)拆到目标 order:

```c
static inline unsigned int expand(struct zone *zone, struct page *page, int low,
				  int high, int migratetype)
{
	unsigned int size = 1 << high;
	unsigned int nr_added = 0;

	while (high > low) {
		high--;
		size >>= 1;
		VM_BUG_ON_PAGE(bad_range(zone, &page[size]), &page[size]);

		if (set_page_guard(zone, &page[size], high))
			continue;

		__add_to_free_list(&page[size], zone, high, migratetype, false);
		set_buddy_order(&page[size], high);
		nr_added += size;
	}
	return nr_added;
}
```

拆分过程(以 order-0 请求、order-10 空闲块为例):

```text
order-10  [0 .. 1023]                     ← 从链表摘下
order-9   [512 .. 1023]                   ← 放回 free_area[9]
order-8   [256 .. 511]                    ← 放回 free_area[8]
order-7   [128 .. 255]                    ← 放回 free_area[7]
order-6   [64 .. 127]
order-5   [32 .. 63]
order-4   [16 .. 31]
order-3   [8 .. 15]
order-2   [4 .. 7]
order-1   [2 .. 3]                        ← 放回 free_area[1]
order-0   [1]                             ← 放回 free_area[0]
          [0]                             ← 返回给调用者
```

注意**放回的是"后半段",返回的是"前半段"**。这是刻意为之:后半段地址更高,`expand()` 的循环里 `page[size]` 始终指向高地址那一半,所以最终返回的 page 就是原始块的首地址。

### 3.5 迁移类型回退:`__rmqueue_claim()` 与 `__rmqueue_steal()`

目标类型没有空闲块时,按**碎片风险从低到高**依次尝试:

```c
/* mm/page_alloc.c:1953 */
static int fallbacks[MIGRATE_PCPTYPES][MIGRATE_PCPTYPES - 1] = {
	[MIGRATE_UNMOVABLE]   = { MIGRATE_RECLAIMABLE, MIGRATE_MOVABLE   },
	[MIGRATE_MOVABLE]     = { MIGRATE_RECLAIMABLE, MIGRATE_UNMOVABLE },
	[MIGRATE_RECLAIMABLE] = { MIGRATE_UNMOVABLE,   MIGRATE_MOVABLE   },
};
```

| 模式 | 函数 | 行为 | 碎片影响 |
| ---- | ---- | ---- | -------- |
| `RMQUEUE_CLAIM` | `__rmqueue_claim()`(`mm/page_alloc.c:2400`) | 从其它类型找一块**尽量大**的(从 `MAX_PAGE_ORDER` 往下找),然后**把整个 pageblock 改成本次请求的类型**,再分配 | 低:整块一起改,不产生混合 |
| `RMQUEUE_STEAL` | `__rmqueue_steal()`(`mm/page_alloc.c:2455`) | 从其它类型的链表上**只偷一块**,周围保持原类型 | 高:会在 pageblock 内形成混合 |

`ALLOC_NOFRAGMENT` 会**跳过 STEAL**(`__rmqueue()` 里 `if (!(alloc_flags & ALLOC_NOFRAGMENT))`)。这就是"先尽量不制造碎片,实在不行再牺牲"的策略。

`__rmqueue_claim()` 还有一个细节:`order < pageblock_order` 且设置了 `ALLOC_NOFRAGMENT` 时,把 `min_order` 提到 `pageblock_order`——**只从整块 pageblock 边界开始的地方 claim**,避免在 pageblock 中间插入不同类型。

### 3.6 释放与合并

```text
__free_pages(page, order)                mm/page_alloc.c:5655
  └─ ___free_pages()                     mm/page_alloc.c:5610
       └─ __free_frozen_pages()          mm/page_alloc.c:2976
            ├─ pcp_allowed_order(order)?
            │    ├─ 是 → free_frozen_page_commit()   mm/page_alloc.c:2871
            │    │        ├─ 放入 pcp->lists[pindex]
            │    │        └─ 超过 pcp->high → free_pcppages_bulk()  :1486
            │    │                            └─ __free_one_page()   :953
            │    └─ 否 → __free_pages_ok()           mm/page_alloc.c:1607
            │             └─ free_one_page()          mm/page_alloc.c:1569
            │                  └─ __free_one_page()   mm/page_alloc.c:953
            └─ __free_pages_prepare()     mm/page_alloc.c:1331(检查 page 状态)
```

`__free_one_page()`(`mm/page_alloc.c:953`)是合并的核心:

```c
	while (order < MAX_PAGE_ORDER) {
		int buddy_mt = migratetype;

		if (compaction_capture(capc, page, order, migratetype)) {
			account_freepages(zone, -(1 << order), migratetype);
			return;
		}

		buddy = find_buddy_page_pfn(page, pfn, order, &buddy_pfn);
		if (!buddy)
			goto done_merging;

		if (unlikely(order >= pageblock_order)) {
			buddy_mt = get_pfnblock_migratetype(buddy, buddy_pfn);

			if (migratetype != buddy_mt &&
			    (!migratetype_is_mergeable(migratetype) ||
			     !migratetype_is_mergeable(buddy_mt)))
				goto done_merging;
		}

		if (page_is_guard(buddy)) {
			clear_page_guard(zone, buddy, order);
			account_freepages(zone, 1 << order, migratetype);
		} else {
			__del_page_from_free_list(buddy, zone, order, buddy_mt);
		}

		if (unlikely(buddy_mt != migratetype))
			change_pageblock_range(buddy, order, migratetype);

		combined_pfn = buddy_pfn & pfn;
		page = page + (combined_pfn - pfn);
		pfn = combined_pfn;
		order++;
	}

done_merging:
	set_buddy_order(page, order);
	/* ... 决定插头部还是尾部 ... */
	__add_to_free_list(page, zone, order, migratetype, to_tail);
```

要点:

1. **合并循环最多到 `MAX_PAGE_ORDER`**(10),所以最大块就是 4 MiB。
2. **跨 pageblock 合并要检查迁移类型可合并**:如果当前块是 `MIGRATE_CMA`/`HIGHATOMIC`/`ISOLATE`,与普通块合并会破坏类型记账。
3. **`compaction_capture()`**:如果当前进程是正在做 compaction 的线程,并且恰好需要一个这样的块,就直接"截胡",不再合并。
4. **插入位置**:`FPI_TO_TAIL` 强制尾部;否则若 `is_shuffle_order(order)` 则随机(`shuffle_pick_tail()`,`mm/shuffle.c:162`);否则看 `buddy_merge_likely()`——如果"更高阶的伙伴"可能马上空闲,就放尾部,让它更容易被合并。

释放顺序的**随机化**(`CONFIG_SHUFFLE_PAGE_ALLOCATOR`,`mm/shuffle.c:154`)会在启动时把每个 zone 的空闲链表打乱,降低物理地址的可预测性(对抗某些侧信道)。

### 3.7 水位线

```text
free pages
   │
   │  ┌───────────── WMARK_PROMO  ← kswapd 可以把 zone 提升到这个水位
   │  │
   │  ├───────────── WMARK_HIGH   ← kswapd 的目标;空闲高于此不再回收
   │  │
   │  ├───────────── WMARK_LOW    ← 低于此唤醒 kswapd
   │  │
   │  ├───────────── WMARK_MIN    ← 低于此触发直接回收(direct reclaim)
   │  │
   └──┴───────────── 0
```

`wmark_pages()`(`include/linux/mmzone.h:1182`)= `z->_watermark[w] + z->watermark_boost`。`watermark_boost` 在**分配发生跨类型 fallback 时**被抬高:`try_to_claim_block()` 会调 `boost_watermark()`(`mm/page_alloc.c:2195`),每回退一次就抬高一个 `pageblock_nr_pages`,**逼着** kswapd 提前工作,减少未来回退的概率。

检查分两层(`mm/page_alloc.c:3712`):

```c
static inline bool zone_watermark_fast(struct zone *z, unsigned int order,
				unsigned long mark, int highest_zoneidx,
				unsigned int alloc_flags, gfp_t gfp_mask)
{
	long free_pages;

	free_pages = zone_page_state(z, NR_FREE_PAGES);

	/* order-0 的快速检查:只扣掉"不可用"的部分 */
	if (!order) {
		long usable_free;
		long reserved;

		usable_free = free_pages;
		reserved = __zone_watermark_unusable_free(z, 0, alloc_flags);

		/* reserved may over estimate high-atomic reserves. */
		usable_free -= min(usable_free, reserved);
		if (usable_free > mark + z->lowmem_reserve[highest_zoneidx])
			return true;
	}

	if (__zone_watermark_ok(z, order, mark, highest_zoneidx, alloc_flags,
					free_pages))
		return true;
	/* ... watermark boost 处理 ... */
	return false;
}
```

"不可用"的空闲页包括(`__zone_watermark_unusable_free()`,`mm/page_alloc.c:3600`):

- 请求本身需要的 `(1 << order) - 1` 页;
- 如果无权动用储备,加上 `z->nr_free_highatomic`;
- 如果不允许从 CMA 分配,加上 `NR_FREE_CMA_PAGES`。

`__zone_watermark_ok()`(`mm/page_alloc.c:3627`)对高阶请求还有一道额外检查:

```c
	/* For a high-order request, check at least one suitable page is free */
	for (o = order; o < NR_PAGE_ORDERS; o++) {
		struct free_area *area = &z->free_area[o];
		int mt;

		if (!area->nr_free)
			continue;

		for (mt = 0; mt < MIGRATE_PCPTYPES; mt++) {
			if (!free_area_empty(area, mt))
				return true;
		}
		/* ... CMA / HIGHATOMIC 特例 ... */
	}
	return false;
```

也就是说:**总空闲页数够,但没有任何一个 ≥ order 的块,同样判定为不满足水位**。这避免了"分配进去之后才发现要拆不出块"。

水位线的计算在 `__setup_per_zone_wmarks()`(`mm/page_alloc.c:6711`):

- `pages_min = min_free_kbytes >> (PAGE_SHIFT - 10)` 是全系统最低保留页数,按 zone 的 `managed_pages` **比例分配**;
- highmem / ZONE_MOVABLE 的 min 被限制在 `[SWAP_CLUSTER_MAX, 128]` 之间(因为它们很少被原子分配用到);
- `WMARK_LOW = MIN + tmp`,`WMARK_HIGH = LOW + tmp`,`WMARK_PROMO = HIGH + tmp`,其中 `tmp` 由 `watermark_scale_factor` 决定。

### 3.8 慢路径:`__alloc_pages_slowpath()`

快速路径失败后进入 `__alloc_pages_slowpath()`(`mm/page_alloc.c:4811`):

```mermaid
flowchart TD
    A["__alloc_pages_slowpath()"] --> B{"costly_order &&
    __GFP_NORETRY?"}
    B -->|是| C["去掉 __GFP_DIRECT_RECLAIM
    不再挣扎"]
    C --> D
    B -->|否| D["alloc_flags_slowpath()
    放宽水位线到 min"]
    D --> E{"can_compact &&
    (costly_order || 非movable高阶)?"}
    E -->|是| F["先直接压缩
    __alloc_pages_direct_compact()"]
    E -->|否| G["先直接回收
    __alloc_pages_direct_reclaim()"]
    F --> H{"成功?"}
    G --> H
    H -->|是| I["返回 page"]
    H -->|否| J["唤醒所有 kswapd
    wake_all_kswapds()"]
    J --> K{"__GFP_NORETRY?"}
    K -->|是| L["失败"]
    K -->|否| M{"costly_order &&
    没有 __GFP_RETRY_MAYFAIL?"}
    M -->|是| L
    M -->|否| N["should_reclaim_retry()
    / should_compact_retry()"]
    N -->|可重试| D
    N -->|不可| O["__alloc_pages_may_oom()
    或失败"]
```

几个关键判定:

| 条件 | 行为 |
| ---- | ---- |
| `costly_order && __GFP_NORETRY && !__GFP_THISNODE` | 直接去掉 `__GFP_DIRECT_RECLAIM`,不进回收 |
| `current->flags & PF_MEMALLOC` | **禁止直接回收**(防止递归:回收本身也要分配) |
| `__GFP_NORETRY` | 只试一轮 |
| `costly_order` 且没有 `__GFP_RETRY_MAYFAIL` | 不重试(代价太高) |
| `__GFP_NOFAIL` | 一直重试,并且 `WARN_ON_ONCE(!can_direct_reclaim)`(不能睡眠的 nofail 会死锁) |

重试的收敛条件由 `should_reclaim_retry()`(`mm/page_alloc.c:4664`)控制:它检查"如果回到 min 水位线以下是否能成功",并记录 `no_progress_loops`——**连续多轮没有任何进展就放弃**。

最后兜底是 OOM:

```c
	/* ... */
	page = __alloc_pages_may_oom(gfp_mask, order, ac, &did_some_progress);
	if (page)
		goto got_pg;
```

### 3.9 初始化:从 memblock 到伙伴系统

```text
start_kernel()                              init/main.c:1000
  ├─ setup_arch()                         init/main.c:1022
  ├─ mm_core_init_early()                 mm/mm_init.c:2625
  │    └─ free_area_init()                mm/mm_init.c:1761
  │         ├─ arch_zone_limits_init()    arch/x86/mm/init.c:999
  │         │    确定 ZONE_DMA/DMA32/NORMAL 的上界
  │         ├─ find_zone_movable_pfns_for_nodes()
  │         └─ free_area_init_node(nid)   mm/mm_init.c:1656
  │              ├─ calculate_node_totalpages()
  │              ├─ alloc_node_mem_map()
  │              └─ free_area_init_core()   mm/mm_init.c:1535
  │                   └─ init_currently_empty_zone()  mm/mm_init.c:1373
  │                        └─ zone_init_free_lists()  mm/mm_init.c:1357
  │                             初始化 11 个 order × MIGRATE_TYPES 条空链表
  ├─ mm_core_init()                       mm/mm_init.c:2641
  │    ├─ build_all_zonelists(NULL)       mm/page_alloc.c:6177
  │    │    └─ 确定 page_group_by_mobility_disabled
  │    ├─ memblock_free_all()             mm/memblock.c:2494
  │    │    └─ __free_pages_core()        mm/page_alloc.c:1617
  │    │         └─ __free_pages_ok()     mm/page_alloc.c:1607
  │    │              └─ __free_one_page()  mm/page_alloc.c:953
  │    └─ mem_init()                      (弱符号,架构可覆盖)
  └─ page_alloc_init_late()               init/main.c:1686

水位线则由 init_per_zone_wmark_min()(mm/page_alloc.c:6839,postcore_initcall)
调用 setup_per_zone_wmarks()(mm/page_alloc.c:6782)计算;min_free_kbytes 的
自动推导在 calculate_min_free_kbytes()(mm/page_alloc.c:6824)
```

`__free_pages_core()`(`mm/page_alloc.c:1617`)值得注意:

```c
	/* pages were never allocated */
	clear_page_tag_ref(page);

	if (page_contains_unaccepted(page, order)) {
		if (order == MAX_PAGE_ORDER && __free_unaccepted(page))
			return;
		accept_memory(page_to_phys(page), PAGE_SIZE << order);
	}

	/*
	 * Bypass PCP and place fresh pages right to the tail, primarily
	 * relevant for memory onlining.
	 */
	__free_pages_ok(page, order, FPI_TO_TAIL);
```

- **绕过 PCP**,直接进 buddy(`FPI_TO_TAIL`),因为启动时一次性释放的页太多了;
- 处理 **unaccepted memory**(TDX/SEV-SNP 的 guest 需要先"accept"才能用)。

`build_all_zonelists()`(`mm/page_alloc.c:6177`)末尾有一个重要开关:

```c
	vm_total_pages = nr_free_zone_pages(gfp_zone(GFP_HIGHUSER_MOVABLE));
	if (vm_total_pages < (pageblock_nr_pages * MIGRATE_TYPES))
		page_group_by_mobility_disabled = 1;
	else
		page_group_by_mobility_disabled = 0;
```

**内存太小的机器会直接关闭"按迁移类型分组"**,所有分配都退化到 `MIGRATE_UNMOVABLE`——因为此时分组的开销大于收益,而小内存系统本来也不太需要抗碎片。

### 3.10 特殊路径

#### 大块连续分配:`alloc_contig_range()`

```c
/* mm/page_alloc.c:7542 */
int alloc_contig_range_noprof(unsigned long start, unsigned long end,
			      acr_flags_t alloc_flags, gfp_t gfp_mask)
{
	int ret;

	if (WARN_ON(gfp_mask & __GFP_COMP))
		return -EINVAL;

	ret = alloc_contig_frozen_range_noprof(start, end, alloc_flags, gfp_mask);
	if (!ret)
		set_pages_refcounted(pfn_to_page(start), end - start);

	return ret;
}
```

与普通分配不同,它要求**指定 PFN 范围全部可用**,步骤是:隔离(`start_isolate_page_range()`,`mm/page_isolation.c:514`)→ 迁移/回收范围内的页 → 把 pageblock 改成 `MIGRATE_ISOLATE` → 从 buddy 中摘走 → 解除隔离。CMA 分配(`cma_alloc()`,`mm/cma.c:953`)和 `MEMORY_HOTPLUG` 的 offline 都靠它。

#### 页面隔离

```c
/* mm/page_isolation.c:514 */
int start_isolate_page_range(unsigned long start_pfn, unsigned long end_pfn,
			     enum pb_isolate_mode mode)
```

它按 **pageblock 粒度**把范围内的块改成 `MIGRATE_ISOLATE`。改完之后这些块**不会出现在任何 `free_list[MIGRATE_*]` 上**,`__rmqueue()` 自然拿不到。但 PCP 里可能还残留,所以有 `zone_pcp_disable()` 之类的辅助接口。

#### 空闲页上报:`page_reporting`

```c
/* mm/page_reporting.c:360 */
int page_reporting_register(struct page_reporting_dev_info *prdev)
```

虚拟化场景下,hypervisor 希望知道"哪些页 guest 不用"。`page_reporting_register()` 注册一个回调,之后每次 `__free_one_page()` 释放了 order ≥ `page_reporting_order` 的块,就调 `page_reporting_notify_free()` 触发一次扫描,把空闲页批量报给 hypervisor(balloon driver 用)。

## 4. 关键代码走读

### 4.1 `mm/page_alloc.c:953(__free_one_page)`:合并的完整逻辑

见 3.6 的代码。这里补充三个"为什么要这么写"的点:

**(1) 为什么 `combined_pfn = buddy_pfn & pfn`?**

伙伴的定义是 `pfn ^ (1 << order)`,两者只有第 `order` 位不同。按位与的结果就是**较小的那个 PFN**,也就是合并后新块的首地址。例如 `pfn=0x100`(order-3 块)与 `buddy_pfn=0x108`:

```text
0x100 = 0b1_0000_0000
0x108 = 0b1_0000_1000
  &   = 0b1_0000_0000 = 0x100   ← 合并后从 0x100 开始,order 变成 4
```

**(2) 为什么 `page = page + (combined_pfn - pfn)`?**

因为合并后的新首地址可能比当前 page 更靠前(当 buddy 在前面时)。指针运算用 PFN 差值而不是直接相加,是为了兼容 `struct page` 数组不连续的情况(SPARSEMEM)。

**(3) 为什么 `order >= pageblock_order` 才检查 `buddy_mt`?**

因为迁移类型是按 pageblock 记录的。一个 order < pageblock_order 的块一定整个落在同一个 pageblock 内,它的伙伴类型必然与它相同。而 order ≥ pageblock_order 的块可能跨 pageblock,伙伴可能在另一个类型不同的 pageblock 里。

### 4.2 `mm/page_alloc.c:1734(expand)`:拆分与 `set_page_guard`

```c
static inline unsigned int expand(struct zone *zone, struct page *page, int low,
				  int high, int migratetype)
{
	unsigned int size = 1 << high;
	unsigned int nr_added = 0;

	while (high > low) {
		high--;
		size >>= 1;
		VM_BUG_ON_PAGE(bad_range(zone, &page[size]), &page[size]);

		if (set_page_guard(zone, &page[size], high))
			continue;

		__add_to_free_list(&page[size], zone, high, migratetype, false);
		set_buddy_order(&page[size], high);
		nr_added += size;
	}
	return nr_added;
}
```

`set_page_guard()` 在 `CONFIG_DEBUG_PAGEALLOC` 下把拆出来的后半段标记为 **guard page**——它不进空闲链表(所以不会被分配),但仍然占着位置,这样一旦它被释放就能和前半段合并回去。函数返回值 `nr_added` 是**实际放回链表的页数**,`page_del_and_expand()` 用它来修正 `account_freepages()` 的记账。

### 4.3 `mm/page_alloc.c:2493(__rmqueue)`:fallback 的顺序与记忆

见 3.4 的代码。这里说明 `*mode` 的作用:

`rmqueue_bulk()` 在持 `zone->lock` 的情况下循环调用 `__rmqueue()`。如果每次都从 `RMQUEUE_NORMAL` 开始搜,那么在"UNMOVABLE 已经耗尽、只能靠 CLAIM"的场景下,每一页都要先做一次无用的 `__rmqueue_smallest()` 搜索。记录上次成功的模式后,后续调用直接跳到 `RMQUEUE_CLAIM`。

但 CLAIM 成功后会把 `*mode` 重置为 `RMQUEUE_NORMAL`——因为 claim 会把整个 pageblock 改成本次请求的类型,**等于补充了目标类型的空闲链表**,下次应该先回去看看。

### 4.4 `mm/page_alloc.c:3627(__zone_watermark_ok)`:水位线的三层含义

```c
	/* free_pages may go negative - that's OK */
	free_pages -= __zone_watermark_unusable_free(z, order, alloc_flags);

	if (unlikely(alloc_flags & ALLOC_RESERVES)) {
		if (alloc_flags & ALLOC_MIN_RESERVE) {
			min -= min / 2;
			if (alloc_flags & ALLOC_NON_BLOCK)
				min -= min / 4;
		}
		if (alloc_flags & ALLOC_OOM)
			min -= min / 2;
	}

	if (free_pages <= min + z->lowmem_reserve[highest_zoneidx])
		return false;
```

`min` 不是固定值,而是按**调用者的"特权"逐级放宽**:

| 调用者 | `min` 的实际值 |
| ------ | -------------- |
| 普通分配 | `mark`(low/high/按 `ALLOC_WMARK_MASK`) |
| `__GFP_HIGH` | `mark - 50%` |
| `GFP_ATOMIC`(HIGH + NON_BLOCK) | `mark - 50% - 25%` |
| OOM killer | `mark - 50% - 50%`(可低到 0) |

再加上 `lowmem_reserve[highest_zoneidx]`:如果本次分配的最高可用 zone 是 `ZONE_NORMAL`,那么 `ZONE_DMA` 会额外给自己留一份,防止 16 MiB 以下的 DMA 内存被普通分配吃光。

### 4.5 `mm/page_alloc.c:4811(__alloc_pages_slowpath)`:回收与压缩的先后

慢路径里最容易混淆的是"先回收还是先压缩":

```c
	if (can_compact && (costly_order || (order > 0 &&
					ac->migratetype != MIGRATE_MOVABLE))) {
		compact_first = true;
		compact_priority = INIT_COMPACT_PRIORITY;
	}
```

- **costly order(order > 3)**:先压缩。因为高阶分配失败通常不是内存不够,而是**碎片**;此时回收反而可能把事情搞得更碎。
- **非 movable 的高阶分配**:也先压缩。因为压缩会优先迁移**同类型**的 pageblock,有助于把 UNMOVABLE 的块"腾干净"。
- **其它情况**:先回收。

还有一个细节:

```c
	if ((alloc_flags & ALLOC_NOFRAGMENT) && ac->migratetype != MIGRATE_MOVABLE)
		ac->reclaim_compact_order = max(order, pageblock_order);
```

在"禁止碎片化"的模式下,非 movable 的请求把 `reclaim_compact_order` 提到 **pageblock 级别**——因为单靠回收只能腾出 movable 块的空间,要得到干净的 UNMOVABLE 块必须整块 pageblock 一起处理。

## 5. 配置与开关

| Kconfig | 默认 | 影响 | 位置 |
| ------- | ---- | ---- | ---- |
| `CONFIG_SPARSEMEM` / `CONFIG_FLATMEM` | 依架构 | 决定 `struct page` 与 pageblock_flags 的存放方式 | `arch/Kconfig` |
| `CONFIG_SPARSEMEM_VMEMMAP` | 依架构 | 用虚拟地址直接映射 vmemmap,`pfn_to_page()` 变成一次加法 | `arch/Kconfig` |
| `CONFIG_ARCH_FORCE_MAX_ORDER` | 依架构 | 强制 `MAX_PAGE_ORDER`;x86 未定义,故为 10 | `arch/*/Kconfig` |
| `CONFIG_PAGE_BLOCK_MAX_ORDER` | 10 | `pageblock_order` 的上界 | `mm/Kconfig:1108` |
| `CONFIG_TRANSPARENT_HUGEPAGE` | 可选 | 决定 `pageblock_order` 与 PCP 的 THP 桶 | `mm/Kconfig:835` |
| `CONFIG_HUGETLB_PAGE` / `CONFIG_HUGETLB_PAGE_SIZE_VARIABLE` | 可选 | 大页大小可变时 `pageblock_order` 变成运行期变量 | `fs/Kconfig:273`、`mm/Kconfig:697` |
| `CONFIG_CMA` | 可选 | 引入 `MIGRATE_CMA`、`__rmqueue_cma_fallback()`、`ALLOC_CMA` | `mm/Kconfig:1056` |
| `CONFIG_MEMORY_ISOLATION` | 可选 | 引入 `MIGRATE_ISOLATE` 与 `PB_migrate_isolate` | `mm/Kconfig:500` |
| `CONFIG_NUMA` | 可选 | `per_cpu_pages.expire`、NUMA 统计、zonelist 排序 | `mm/Kconfig` |
| `CONFIG_COMPACTION` | 可选 | `compaction_capture()`,压缩线程可以"截胡"正在合并的块 | `mm/Kconfig` |
| `CONFIG_SHUFFLE_PAGE_ALLOCATOR` | `SLAB_FREELIST_RANDOM && ACPI_NUMA` | 启动时打乱空闲链表,降低物理地址可预测性 | `mm/Kconfig:319` |
| `CONFIG_PAGE_REPORTING` | 可选 | 空闲页上报给 hypervisor | `mm/Kconfig:665` |
| `CONFIG_PCP_BATCH_SCALE_MAX` | 5(范围 0–6) | PCP batch 的最大放大倍数 | `mm/Kconfig:710` |
| `CONFIG_UNACCEPTED_MEMORY` | 依架构 | 支持 TDX/SEV-SNP 未接受内存,`__free_pages_core()` 会先 accept | `drivers/firmware/efi/Kconfig:275` |
| `CONFIG_DEFERRED_STRUCT_PAGE_INIT` | 可选 | 大内存系统延迟初始化 `struct page`,有 `_deferred_grow_zone()` 慢路径 | `mm/Kconfig:1158` |
| `CONFIG_ZONE_DMA` / `CONFIG_ZONE_DMA32` | 依架构 | 增加 `ZONE_DMA`/`ZONE_DMA32` | `mm/Kconfig:1220` |
| `CONFIG_INIT_ON_ALLOC_DEFAULT_ON` / `CONFIG_INIT_ON_FREE_DEFAULT_ON` | 可选 | 默认在分配/释放时清零页面 | `security/Kconfig.hardening:159/172` |
| `CONFIG_DEBUG_PAGEALLOC` | 调试 | 启用 guard page,捕获越界访问 | `lib/Kconfig.debug` |

运行期开关:

| 开关 | 位置 | 作用 |
| ---- | ---- | ---- |
| `/proc/sys/vm/min_free_kbytes` | `mm/page_alloc.c:276` | 全系统最低保留页数,改后调 `setup_per_zone_wmarks()` |
| `/proc/sys/vm/watermark_scale_factor` | `mm/page_alloc.c` | 水位线间距(‰),影响 kswapd 的唤醒时机 |
| `/proc/sys/vm/watermark_boost_factor` | `mm/page_alloc.c` | 碎片化时水位线的最大抬高比例 |
| `/proc/sys/vm/percpu_pagelist_high_fraction` | `mm/page_alloc.c:6257` | PCP `high` 按 managed_pages 的比例计算 |
| `/proc/sys/vm/lowmem_reserve_ratio` | `mm/page_alloc.c` | 各 zone 的保留比例 |
| `/proc/sys/vm/compact_memory` | `mm/compaction.c` | 手动触发压缩 |
| `/proc/buddyinfo` | `mm/vmstat.c:2312` | 每个 zone 每个 order 的空闲块数 |
| `/proc/pagetypeinfo` | `mm/vmstat.c:1726` | 每个 zone 每个 order 每个迁移类型的块数 |
| `/proc/zoneinfo` | `mm/vmstat.c` | 每个 zone 的水位线、`nr_free_pages`、PCP 统计 |

`/proc/buddyinfo` 是最直观的碎片观测手段:

```text
Node 0, zone   Normal    1234   567   123    45    12     3     1     0     0     0     0
                         ↑order0 ↑order1 ...                              ↑order10
```

高阶全为 0、低阶很多,就是典型的外部碎片。

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph ALLOC["伙伴系统"]
        PA["mm/page_alloc.c"]
        PCP["per_cpu_pages"]
        WL["水位线 / 水位提升"]
    end
    SLAB["mm/slub.c"] -->|alloc_pages order-0/1| PA
    FS["页缓存 / 匿名页"] -->|alloc_pages / folio_alloc| PA
    PT["页表页"] -->|pte_alloc_one| PA
    VMSCAN["mm/vmscan.c"] -->|kswapd / direct reclaim| WL
    COMPACT["mm/compaction.c"] -->|迁移 pageblock| PA
    CMA["mm/cma.c"] -->|cma_alloc → alloc_contig_range| PA
    ISOL["mm/page_isolation.c"] -->|MIGRATE_ISOLATE| PA
    HOTPLUG["mm/memory_hotplug.c"] -->|offline / online| PA
    REPORT["mm/page_reporting.c"] -->|空闲页上报| PA
    SHUFFLE["mm/shuffle.c"] -->|启动时打乱| PA
    OOM["mm/oom_kill.c"] -->|ALLOC_OOM| PA
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| slab/slub | 伙伴系统的最大用户 | 每次升级 slab 都要 `alloc_pages(order)`;`kmem_cache` 的 order 通常为 0 或 1 |
| 页缓存 / 匿名页 | `page_cache_ra_order()`、`alloc_anon_folio()` | THP 会请求 order-9,触发 compaction |
| 页表 | `pte_alloc_one()` / `pmd_alloc_one()` | order-0,走 PCP |
| `mm/vmscan.c` | 水位线的消费者 | `kswapd` 以 `WMARK_HIGH` 为目标,直接回收以 `WMARK_MIN` 为底线 |
| `mm/compaction.c` | 碎片的修复者 | `compaction_capture()` 可以"截胡"正在合并的块;`__rmqueue_claim()` 也与它配合 |
| `mm/cma.c` | 连续大块 | `cma_alloc()` → `alloc_contig_range()`,依赖 `MIGRATE_CMA` |
| `mm/page_isolation.c` | 热插拔/offline 的前置 | `MIGRATE_ISOLATE` 让块从所有链表上"消失" |
| `mm/memory_hotplug.c` | 内存上下线 | 上线走 `__free_pages_core()`,下线走 `start_isolate_page_range()` + `offline_pages()` |
| `mm/page_reporting.c` | 虚拟化 | `page_reporting_notify_free()` 挂在 `__free_one_page()` 尾部 |
| `mm/shuffle.c` | 安全加固 | 启动时 `__shuffle_free_memory()` 打乱每个 zone 的链表 |
| `mm/oom_kill.c` | 最后手段 | OOM killer 以 `ALLOC_OOM` 分配,可以动用全部储备 |

与现有文档的关系:

- 页表页如何从伙伴系统分配见 [11-mm-page-table.md](./11-mm-page-table.md);
- 进程退出时页表与匿名页如何回到伙伴系统见 [04-process.md](../process/04-process.md);
- 启动阶段 `memblock` 如何过渡到伙伴系统见 [03-init.md](../boot/03-init.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/page_allocation.rst` —— 页面分配器的整体说明(水位线、PCP、fallback)
- `Documentation/mm/physical_memory.rst` —— 物理内存管理模型(FLATMEM/SPARSEMEM)
- `Documentation/mm/memory-model.rst` —— 三种内存模型的对比
- `Documentation/mm/free_page_reporting.rst` —— 空闲页上报给 hypervisor
- `Documentation/mm/balance.rst` —— 内存回收/压缩/水位线的平衡策略
- `Documentation/mm/oom.rst` —— OOM killer 与 `__alloc_pages_may_oom()`
- `Documentation/mm/transhuge.rst` —— THP 与伙伴系统的交互
- `Documentation/mm/page_reclaim.rst` —— 页面回收
- `Documentation/mm/page_cache.rst` —— 页缓存如何向伙伴系统要页
- `Documentation/admin-guide/mm/concepts.rst` —— 内存管理概念总览(含 zone、水位线、PCP)
- `Documentation/admin-guide/sysctl/vm.rst` —— `min_free_kbytes`、`watermark_scale_factor` 等 sysctl 说明
- `Documentation/arch/x86/x86_64/mm.rst` —— x86_64 的 zone 布局

### 相关文档

- [11-mm-page-table.md](./11-mm-page-table.md) —— 页表页的分配与释放
- [04-process.md](../process/04-process.md) —— 进程生命周期中的内存回收
- [03-init.md](../boot/03-init.md) —— 启动阶段的内存初始化
