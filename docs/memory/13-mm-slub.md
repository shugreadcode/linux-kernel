# 13 SLUB:对象分配器

> **对应源码**:`mm/slub.c`、`mm/slab.h`、`mm/slab_common.c`、`include/linux/slab.h`
> **内核版本**:v7.3.9

## 1. 概述

SLUB 是 Linux 的**对象分配器**(object allocator),在伙伴系统提供的整页之上,按**固定大小的对象**切分内存,服务 `kmalloc()` / `kmem_cache_alloc()` 这类接口。

它要解决的问题与伙伴系统不同:

| 维度 | 伙伴系统 | SLUB |
| ---- | -------- | ---- |
| 分配粒度 | 页(4 KiB)的 2 的幂 | 任意固定大小(8 B ~ 数 KiB) |
| 主要开销 | 外部碎片 | 内部碎片 + 元数据开销 |
| 空闲结构 | `free_area[order].free_list[migratetype]` | 每条 `kmem_cache` 一套 |
| 锁 | `zone->lock` | per-CPU `local_trylock` + `barn->lock` + `n->list_lock` |
| 典型调用者 | 页表、DMA、THP | `kmalloc()`、`inode`、`dentry`、`task_struct` |

v7.3.9 的 SLUB 与经典描述有一处**重大差异**:传统的"每 CPU 一个 `kmem_cache_cpu`(含 `freelist`/`page`/`partial`)"已经被 **sheaf/barn(束/仓)** 两级结构取代。本文以当前源码为准。

四个基本概念:

| 概念 | 含义 |
| ---- | ---- |
| **cache(`struct kmem_cache`)** | 一种对象类型的全部元信息:大小、对齐、构造函数、每 slab 能放几个对象 |
| **slab(`struct slab`)** | 从伙伴系统申请来的**一整页或多页**,被切成若干对象;复用 `struct page` 的存储 |
| **sheaf(`struct slab_sheaf`)** | 一个**对象指针数组**,是 per-CPU 的"批量缓存单位" |
| **barn(`struct node_barn`)** | 每个 NUMA 节点上的"sheaf 仓库",存放满的 / 空的 sheaf |

整个分配器是一个**四级漏斗**:

```text
    kmalloc(64)
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│ 1. per-CPU sheaves:  pcs->main / pcs->spare              │  ← 无锁(local_trylock)
└──────────────────────────────────────────────────────────┘
        │ main 空了
        ▼
┌──────────────────────────────────────────────────────────┐
│ 2. node barn:  sheaves_full / sheaves_empty              │  ← barn->lock
└──────────────────────────────────────────────────────────┘
        │ barn 也没有
        ▼
┌──────────────────────────────────────────────────────────┐
│ 3. partial slab 链表:  n->partial                        │  ← n->list_lock
│    (半满的 slab,还有空闲对象)                            │
└──────────────────────────────────────────────────────────┘
        │ 没有半满的 slab
        ▼
┌──────────────────────────────────────────────────────────┐
│ 4. 伙伴系统:  alloc_slab_page() → 新建一个 slab          │  ← zone->lock
└──────────────────────────────────────────────────────────┘
```

每一级都比上一级慢一个数量级,所以**绝大多数分配都停在第 1 级**。

## 2. 关键数据结构

### 2.1 `struct kmem_cache`:一种对象类型的全部元信息

```c
/* mm/slab.h:240 */
struct kmem_cache {
	struct slub_percpu_sheaves __percpu *cpu_sheaves;
	/* Used for retrieving partial slabs, etc. */
	slab_flags_t flags;
	unsigned long min_partial;
	unsigned int size;		/* Object size including metadata */
	unsigned int object_size;	/* Object size without metadata */
	struct reciprocal_value reciprocal_size;
	unsigned int offset;		/* Free pointer offset */
	unsigned int sheaf_capacity;
	struct kmem_cache_order_objects oo;

	/* Allocation and freeing of slabs */
	struct kmem_cache_order_objects min;
	gfp_t allocflags;		/* gfp flags to use on each alloc */
	int refcount;			/* Refcount for slab cache destroy */
	void (*ctor)(void *object);	/* Object constructor */
	unsigned int inuse;		/* Offset to metadata */
	unsigned int align;		/* Alignment */
	unsigned int red_left_pad;	/* Left redzone padding size */
	const char *name;		/* Name (only for display!) */
	struct list_head list;		/* List of slab caches */
	/* ... */
	struct kmem_cache_per_node_ptrs per_node[MAX_NUMNODES];
};
```

| 字段 | 含义 |
| ---- | ---- |
| `object_size` | 用户请求的对象大小(如 `sizeof(struct inode)`) |
| `size` | **实际步长** = `object_size` + 对齐填充 + 元数据(freeptr、redzone、track) |
| `inuse` | 对象"有效部分"的末尾偏移,之后是元数据 |
| `offset` | **空闲指针**在对象内的偏移 |
| `align` | 对齐要求 |
| `oo` | order 与"每 slab 对象数"打包成一个 32 位值(`struct kmem_cache_order_objects`,`mm/slab.h:228`) |
| `min` | 最小可接受的 order(通常是 `get_order(size)`) |
| `allocflags` | 申请 slab 页时用的 GFP 标志(至少含 `__GFP_COMP`) |
| `ctor` | 对象构造函数(仅 `SLAB_TYPESAFE_BY_RCU` 等场景使用) |
| `flags` | `SLAB_HWCACHE_ALIGN`、`SLAB_RECLAIM_ACCOUNT`、`SLAB_TYPESAFE_BY_RCU`、`SLAB_POISON` 等 |
| `min_partial` | 每个 node 至少保留多少个 partial slab(避免频繁分配/释放 slab 页) |
| `sheaf_capacity` | 一个 sheaf 能装多少个对象指针 |
| `cpu_sheaves` | **per-CPU 的 sheaves**(见 2.3) |
| `per_node[]` | 每个 NUMA 节点的 `kmem_cache_node` + `node_barn` |

`oo` 的打包方式:

```c
/* mm/slab.h:228 */
struct kmem_cache_order_objects {
	unsigned int x;
};
```

高 16 位是 order,低 16 位是对象数(`oo_make()` / `oo_order()` / `oo_objects()`,`mm/slub.c:612-627`)。

### 2.2 `struct slab`:复用 `struct page` 的 slab 描述符

```c
/* mm/slab.h:116 */
struct slab {
	memdesc_flags_t flags;

	struct kmem_cache *slab_cache;
	union {
		struct {
			struct list_head slab_list;
			/* Double-word boundary */
			struct freelist_counters;
		};
		struct rcu_head rcu_head;
	};

	unsigned int __page_type;
	atomic_t __page_refcount;
#ifdef CONFIG_SLAB_OBJ_EXT
	unsigned long obj_exts;
#endif
};
```

`struct slab` 与 `struct page` **共用同一块内存**(`SLAB_MATCH()` 静态断言保证字段偏移一致):

| `struct page` 字段 | `struct slab` 字段 | 用途 |
| ------------------ | ------------------ | ---- |
| `flags` | `flags` | 页标志 |
| `compound_info` | `slab_cache` | 指回所属 cache |
| `_refcount` | `__page_refcount` | 引用计数 |
| `memcg_data` | `obj_exts` | 每对象的扩展信息(objcg / codetag) |

`slab_list` 把 slab 挂到 `kmem_cache_node->partial`(或调试用的 `full`)链表上。

### 2.3 `struct freelist_counters`:一个 128 位原子量解决 ABA

```c
/* mm/slab.h:82 */
struct freelist_counters {
	union {
		struct {
			void *freelist;
			union {
				unsigned long counters;
				struct {
					unsigned inuse:16;
					unsigned objects:15;
					unsigned frozen:1;
#ifdef CONFIG_64BIT
					unsigned obj_exts_in_object:1;
					unsigned obj_exts_needs_objcg:1;
#endif
				};
			};
		};
#ifdef system_has_freelist_aba
		freelist_full_t freelist_counters;
#endif
	};
};
```

这是 SLUB 最精巧的设计之一:

- `freelist` 是**空闲对象链表头**(单链表,指针存在对象的 `offset` 处);
- `inuse` 是**已分配对象数**,`objects` 是总数,`frozen` 表示该 slab 是否被某个 CPU"冻结"(正在被 per-CPU 使用);
- 三者**打包成一个 128 位值**,用 `cmpxchg16b`(`try_cmpxchg128`)**一次原子更新**。

为什么要这样做?如果只 `cmpxchg` 指针,会有 **ABA 问题**:A 读到 `freelist=P`,释放了 P;B 把 P 分配出去又释放回来,`freelist` 又变回 `P`;A 的 `cmpxchg` 会**误以为没变过**,但此时 `inuse` 已经不同了。把计数器和指针绑在一起做 128 位比较,就彻底消除了 ABA。

`system_has_freelist_aba()` 依架构而定:`CONFIG_64BIT` 且支持 `cmpxchg128` 时才启用(`mm/slab.h:60-80`)。

### 2.4 `struct slab_sheaf`:per-CPU 缓存的"束"

```c
/* mm/slub.c:430 */
struct slab_sheaf {
	union {
		struct rcu_head rcu_head;
		struct list_head barn_list;
		/* only used to defer call_rcu() in unknown context */
		struct llist_node llnode;
		/* only used for prefilled sheafs */
		struct {
			unsigned int capacity;
			bool pfmemalloc;
		};
	};
	struct kmem_cache *cache;
	unsigned int size;
	int node; /* only used for rcu_sheaf */
	void *objects[];
};
```

- `objects[]` 是**柔性数组**,长度由 `cache->sheaf_capacity` 决定;
- `size` 是当前装了多少个对象指针;
- `barn_list` / `rcu_head` / `llnode` **复用同一段内存**(union),分别用于:挂在 barn 链表上、RCU 释放、无锁上下文下的延迟释放;
- `capacity` / `pfmemalloc` 只在 `kmem_cache_prefill_sheaf()` 预填充的 sheaf 上使用。

sheaf 本身是用 `kmalloc()` 分配的(`__alloc_empty_sheaf()`,`mm/slub.c:2808`),它的大小被向上取整到 kmalloc 的尺寸桶(`calculate_sheaf_capacity()`,`mm/slub.c:7969`):

```c
	if (s->size >= PAGE_SIZE)
		capacity = 4;
	else if (s->size >= 1024)
		capacity = 12;
	else if (s->size >= 256)
		capacity = 26;
	else
		capacity = 60;

	/* Increment capacity to make sheaf exactly a kmalloc size bucket */
	size = struct_size_t(struct slab_sheaf, objects, capacity);
	size = kmalloc_size_roundup(size);
	capacity = (size - struct_size_t(struct slab_sheaf, objects, 0)) / sizeof(void *);
```

对象越小,sheaf 装得越多(最多 60 个),这样一次 barn 往返就能覆盖更多次分配。

### 2.5 `struct slub_percpu_sheaves`:每 CPU 的三个 sheaf

```c
/* mm/slub.c:448 */
struct slub_percpu_sheaves {
	local_trylock_t lock;
	struct slab_sheaf *main; /* never NULL when unlocked */
	struct slab_sheaf *spare; /* empty or full, may be NULL */
	struct slab_sheaf *rcu_free; /* for batching kfree_rcu() */
};
```

| 成员 | 角色 |
| ---- | ---- |
| `main` | **工作 sheaf**。分配从它尾部弹,释放往它尾部压 |
| `spare` | **备用 sheaf**,必须是"空"或"满"两种状态之一。`main` 空了就换 `spare`;`main` 满了就换 `spare` |
| `rcu_free` | 给 `kfree_rcu()` 批量释放用的专用 sheaf(避免每个对象一次 `call_rcu()`) |
| `lock` | `local_trylock_t`,**只能 trylock,不能自旋**(中断/NMI 上下文也要能走) |

### 2.6 `struct node_barn` 与 `struct kmem_cache_node`:节点级仓库

```c
/* mm/slub.c:421 */
struct node_barn {
	spinlock_t lock;
	struct list_head sheaves_full;
	struct list_head sheaves_empty;
	struct slab_sheaf *sheaf_partial;
	unsigned int nr_full;
	unsigned int nr_empty;
};

/* mm/slub.c:458 */
struct kmem_cache_node {
	spinlock_t list_lock;
	unsigned long nr_partial;
	struct list_head partial;
#ifdef CONFIG_SLUB_DEBUG
	atomic_long_t nr_slabs;
	atomic_long_t total_objects;
	struct list_head full;
#endif
};
```

| 结构 | 管什么 | 锁 |
| ---- | ------ | -- |
| `node_barn` | **sheaf** 的仓库:满的、空的、以及一个"部分满"的 | `barn->lock` |
| `kmem_cache_node` | **slab** 的 partial 链表 | `n->list_lock` |

容量上限(`mm/slub.c:418-419`):

```c
#define MAX_FULL_SHEAVES	10
#define MAX_EMPTY_SHEAVES	10
```

超过上限的 sheaf 不会被存进 barn,而是被 `sheaf_flush_unused()` 清空后 `free_empty_sheaf()` 释放。`sheaf_partial` 只服务于"预填充"接口(`kmem_cache_prefill_sheaf()`),主分配路径不走它。

### 2.7 `struct slab_alloc_context`:一次分配的上下文

```c
/* mm/slub.c:223 */
struct slab_alloc_context {
	unsigned long caller_addr;
	size_t orig_size;
	unsigned int alloc_flags;
	struct list_lru *lru;
};
```

| 字段 | 用途 |
| ---- | ---- |
| `caller_addr` | 调用者地址,用于 `SLAB_STORE_USER` 追踪 |
| `orig_size` | `kmalloc()` 的原始请求大小(可能小于 `object_size`) |
| `alloc_flags` | `SLAB_ALLOC_NOLOCK` 等内部标志(`mm/slab.h:21-25`) |
| `lru` | `kmem_cache_alloc_lru()` 用的 list_lru(memcg 回收用) |

### 2.8 kmalloc 缓存族

```c
/* mm/slab_common.c:757 */
kmem_buckets kmalloc_caches[NR_KMALLOC_TYPES] __ro_after_init = { ... };
```

`kmalloc()` 不直接用 `kmem_cache_alloc()`,而是先按大小选一个**通用缓存**:

```c
/* mm/slab.h:432 */
static inline struct kmem_cache *
kmalloc_slab(size_t size, kmem_buckets *b, gfp_t flags, kmalloc_token_t token,
	     unsigned int alloc_flags)
{
	unsigned int index;
	enum kmalloc_cache_type type = kmalloc_type(flags, token);

	if (alloc_flags & SLAB_ALLOC_NO_OBJ_EXT)
		type = KMALLOC_NO_OBJ_EXT;

	if (!b)
		b = &kmalloc_caches[type];
	if (size <= 192)
		index = kmalloc_size_index[size_index_elem(size)];
	else
		index = fls(size - 1);

	return (*b)[index];
}
```

- 小于 192 B 用查表(`kmalloc_size_index[]`),因为 96/192 这类非 2 的幂桶也存在;
- 否则 `fls(size - 1)` 直接算出 2 的幂索引;
- `NR_KMALLOC_TYPES` 区分 `KMALLOC_NORMAL`、`KMALLOC_DMA`、`KMALLOC_CGROUP`、`KMALLOC_RECLAIM`、`KMALLOC_NO_OBJ_EXT` 等。

超过 `KMALLOC_MAX_CACHE_SIZE` 的请求**绕过 SLUB**,直接走伙伴系统(`__kmalloc_large_node_noprof()`,`mm/slub.c:5422`)。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    A["kmem_cache_alloc(s, gfp)"] --> B["slab_pre_alloc_hook()
    should_failslab / might_alloc"]
    B --> C{"kfence_alloc() 命中?"}
    C -->|是| Z["返回 kfence 对象"]
    C -->|否| D["alloc_from_pcs()  快路径"]
    D --> E{"pcs->main 非空?"}
    E -->|是| F["弹出 main->objects[--size]"]
    E -->|否| G["__pcs_replace_empty_main()"]
    G --> H{"spare 有对象?"}
    H -->|是| I["swap(main, spare)"]
    H -->|否| J["barn_replace_empty_sheaf()"]
    J -->|拿到| K["main = 满 sheaf"]
    J -->|没有| L["refill_sheaf() 分配空 sheaf 并填充"]
    L --> M["refill_objects()"]
    M --> N["__refill_objects_node()
    get_partial_node_bulk() 批量摘 slab"]
    N -->|有| O["get_freelist_nofreeze()
    整条 freelist 批量取出"]
    N -->|没有| M2["__refill_objects_any()
    跨节点重试"]
    M2 -->|也没有| P["refill 失败 → 返回 NULL"]
    P --> P2["___slab_alloc()
    get_from_partial() / new_slab() → 伙伴系统"]
    F --> Q["slab_post_alloc_hook()
    KASAN / memcg / 清零 / codetag"]
    K --> Q
    O --> Q
    P2 --> Q
    Q --> R["返回对象"]
```

### 3.2 分配快速路径:`alloc_from_pcs()`

```c
/* mm/slub.c:4833 */
static __fastpath_inline
void *alloc_from_pcs(struct kmem_cache *s, gfp_t gfp, unsigned int alloc_flags, int node)
{
	struct slub_percpu_sheaves *pcs;
	bool node_requested;
	void *object;

	node_requested = IS_ENABLED(CONFIG_NUMA) && node != NUMA_NO_NODE;

	/*
	 * We assume the percpu sheaves contain only local objects although it's
	 * not completely guaranteed, so we verify later.
	 */
	if (unlikely(node_requested && node != numa_mem_id())) {
		stat(s, ALLOC_NODE_MISMATCH);
		return NULL;
	}

	if (!local_trylock(&s->cpu_sheaves->lock))
		return NULL;

	pcs = this_cpu_ptr(s->cpu_sheaves);

	if (unlikely(pcs->main->size == 0)) {
		pcs = __pcs_replace_empty_main(s, pcs, gfp, alloc_flags);
		if (unlikely(!pcs))
			return NULL;
	}

	object = pcs->main->objects[pcs->main->size - 1];

	if (unlikely(node_requested)) {
		/*
		 * Verify that the object was from the node we want. This could
		 * be false because of cpu migration during an unlocked part of
		 * the current allocation or previous freeing process.
		 */
		if (page_to_nid(virt_to_page(object)) != node) {
			local_unlock(&s->cpu_sheaves->lock);
			stat(s, ALLOC_NODE_MISMATCH);
			return NULL;
		}
	}

	pcs->main->size--;

	local_unlock(&s->cpu_sheaves->lock);

	stat(s, ALLOC_FASTPATH);

	return object;
}
```

关键点:

1. **`local_trylock` 而不是 `spin_lock`**。拿不到锁(比如被中断抢占、或者持有锁时被 NMI 打断)就直接返回 NULL,让上层走慢路径。这是 SLUB 能在 NMI 上下文使用的前提。
2. **从数组尾部弹出**(`objects[size-1]`),`size--`。数组当作栈用,不memset,不清零。
3. **NUMA 校验是"事后"的**:先假设 sheaf 里都是本地对象,取出来后再用 `page_to_nid()` 复核。因为释放路径可能被迁移到别的 CPU。

### 3.3 换 sheaf:`__pcs_replace_empty_main()`

```c
/* mm/slub.c:4720 */
static struct slub_percpu_sheaves *
__pcs_replace_empty_main(struct kmem_cache *s, struct slub_percpu_sheaves *pcs,
			 gfp_t gfp, unsigned int alloc_flags)
{
	struct slab_sheaf *empty = NULL;
	struct slab_sheaf *full;
	struct node_barn *barn;
	bool allow_spin;

	slab_lockdep_assert_held(this_cpu_ptr(&s->cpu_sheaves->lock));

	/* Bootstrap or debug cache, back off */
	if (unlikely(!cache_has_sheaves(s))) {
		local_unlock(&s->cpu_sheaves->lock);
		return NULL;
	}

	if (pcs->spare && pcs->spare->size > 0) {
		swap(pcs->main, pcs->spare);
		return pcs;
	}

	barn = get_barn(s);
	if (!barn) {
		local_unlock(&s->cpu_sheaves->lock);
		return NULL;
	}

	allow_spin = alloc_flags_allow_spinning(alloc_flags);

	full = barn_replace_empty_sheaf(barn, pcs->main, allow_spin);

	if (full) {
		stat(s, BARN_GET);
		pcs->main = full;
		return pcs;
	}
	/* ... 兜底:refill_sheaf() 从 slab 重新填充 ... */
```

三级尝试:

| 顺序 | 动作 | 说明 |
| ---- | ---- | ---- |
| 1 | `spare` 有对象 → `swap(main, spare)` | 完全无锁,最快 |
| 2 | `barn_replace_empty_sheaf()` | 用空的 `main` 换一个满的 sheaf,一次 `barn->lock` |
| 3 | `refill_sheaf()` | 拿不到就自己分配一个空 sheaf,从 slab 的 freelist 里填满 |

`barn_replace_empty_sheaf()`(`mm/slub.c:3230`)是**一次交换**:

```c
	if (likely(barn->nr_full)) {
		full = list_first_entry(&barn->sheaves_full, struct slab_sheaf,
					barn_list);
		list_del(&full->barn_list);
		list_add(&empty->barn_list, &barn->sheaves_empty);
		barn->nr_full--;
		barn->nr_empty++;
	}
```

满的拿走,空的放回去。这样 barn 里"满/空"的总数保持稳定,不会无限增长。

### 3.4 填充 sheaf:`refill_sheaf()` → `refill_objects()`

```c
/* mm/slub.c:2877 */
static int refill_sheaf(struct kmem_cache *s, struct slab_sheaf *sheaf,
			 gfp_t gfp)
{
	int to_fill = s->sheaf_capacity - sheaf->size;
	int filled;

	if (!to_fill)
		return 0;

	filled = refill_objects(s, &sheaf->objects[sheaf->size], gfp, to_fill,
				to_fill);

	sheaf->size += filled;

	stat_add(s, SHEAF_REFILL, filled);

	if (filled < to_fill)
		return -ENOMEM;

	return 0;
}
```

`refill_objects()`(`mm/slub.c:7493`)先在**本节点**找,再跨节点找:

```c
	refilled = __refill_objects_node(s, p, gfp, min, max,
					 get_node(s, numa_mem_id()));
	if (refilled >= min)
		return refilled;

	refilled += __refill_objects_any(s, p + refilled, gfp, min - refilled,
					 max - refilled);
	return refilled;
```

`__refill_objects_node()`(`mm/slub.c:7360`)做的是**批量**从 partial slab 里摘对象:

1. `get_partial_node_bulk()`(`mm/slub.c:3820`)一次性从 `n->partial` 上摘一批 slab,挂到 `pc->slabs`;
2. 逐个 slab 调 `get_freelist_nofreeze()` 把整条 freelist 摘下来,再把对象指针逐个填进 `p[]`;
3. 如果某个 slab 的对象比需要的多,多出来的用 `__slab_free()` 还回去;
4. 没用完的 slab 重新挂回 `n->partial`。

`get_partial_node_bulk()` 的批量上限由 `pc->max_objects` 控制:

```c
		/*
		 * slab_free is a lower bound due to possible subsequent
		 * free operations
		 */
		slab_free = flc.objects - flc.inuse;
		/* ... */
		if (total_free + slab_free > pc->max_objects)
			break;
```

> `barn->sheaf_partial` **不在这条路径上**:它只在 `refill_sheaf_from_barn()`(`mm/slub.c:5091`)中使用,服务于 `kmem_cache_prefill_sheaf()` 这个"预填充"接口。

### 3.5 分配慢路径:`___slab_alloc()`

当 sheaf 和 barn 都拿不到时:

```c
/* mm/slub.c:4539 */
static void *___slab_alloc(struct kmem_cache *s, gfp_t gfpflags, int node,
			   const struct slab_alloc_context *ac)
{
	bool allow_spin = alloc_flags_allow_spinning(ac->alloc_flags);
	gfp_t trynode_flags;
	void *object;
	struct slab *slab;
	bool try_thisnode = true;

	stat(s, ALLOC_SLOWPATH);

new_objects:

	trynode_flags = gfpflags;
	/*
	 * When a preferred node is indicated but no __GFP_THISNODE
	 *
	 * 1) try to get a partial slab from target node only by having
	 *    __GFP_THISNODE in trynode_flags for get_from_partial()
	 * 2) if 1) failed, try to allocate a new slab from target node with
	 *    (at most) GFP_NOWAIT | __GFP_THISNODE opportunistically
	 * 3) if 2) failed, retry with original gfpflags which will allow
	 *    get_from_partial() try partial lists of other nodes before
	 *    potentially allocating new page from other nodes
	 */
	if (unlikely(node != NUMA_NO_NODE && !(gfpflags & __GFP_THISNODE)
		     && try_thisnode)) {
		trynode_flags &= GFP_NOWAIT | __GFP_NOMEMALLOC | __GFP_ACCOUNT;
		trynode_flags |= __GFP_NOWARN | __GFP_THISNODE;
	}

	object = get_from_partial(s, node, trynode_flags, ac);
	if (object)
		goto success;

	slab = new_slab(s, trynode_flags, ac->alloc_flags, node);

	if (unlikely(!slab)) {
		if (node != NUMA_NO_NODE && !(gfpflags & __GFP_THISNODE)
		    && try_thisnode) {
			try_thisnode = false;
			goto new_objects;
		}
		slab_out_of_memory(s, gfpflags, node);
		return NULL;
	}
	/* ... */
```

这是一个**三段式 NUMA 策略**:

1. **先只在本节点的 partial 里找**(加 `__GFP_THISNODE`);
2. **再用"不睡眠"的方式在本节点申请新 slab**(`GFP_NOWAIT | __GFP_THISNODE`);
3. **最后才放开限制**,允许跨节点。

这样做的理由是:跨节点分配会带来远程内存访问的延迟,而"本节点没有空闲对象"往往只是暂时的(可能马上有人释放),值得先试一次轻量的本地操作。

### 3.6 释放快速路径:`free_to_pcs()`

```c
/* mm/slub.c:6096 */
bool free_to_pcs(struct kmem_cache *s, void *object, bool allow_spin)
{
	struct slub_percpu_sheaves *pcs;

	if (!local_trylock(&s->cpu_sheaves->lock))
		return false;

	pcs = this_cpu_ptr(s->cpu_sheaves);

	if (unlikely(pcs->main->size == s->sheaf_capacity)) {
		pcs = __pcs_replace_full_main(s, pcs, allow_spin);
		if (unlikely(!pcs))
			return false;
	}

	pcs->main->objects[pcs->main->size++] = object;

	local_unlock(&s->cpu_sheaves->lock);

	stat(s, FREE_FASTPATH);

	return true;
}
```

与分配完全对称:压栈、满了换 sheaf。

但释放多了一个**前置检查** `can_free_to_pcs()`(`mm/slub.c:6319`):

```c
static __always_inline bool can_free_to_pcs(struct slab *slab)
{
	int slab_node;
	int numa_node;

	if (!IS_ENABLED(CONFIG_NUMA))
		goto check_pfmemalloc;

	slab_node = slab_nid(slab);
	/* ... */
	numa_node = numa_node_id();

	/* freed object is from this cpu's node, proceed */
	if (likely(slab_node == numa_node))
		goto check_pfmemalloc;
	/* ... */
	return false;

check_pfmemalloc:
	return likely(!slab_test_pfmemalloc(slab));
}
```

两个条件:

1. **对象必须属于本 CPU 的节点**。否则放到本地 sheaf 里,后续分配会拿到远程内存;
2. **slab 不能是 `pfmemalloc`**。`pfmemalloc` 页是 `PF_MEMALLOC` 递归回收时分配的"救急页",必须尽快还给伙伴系统,不能在缓存里停留。

### 3.7 释放慢路径:`__slab_free()`

```c
/* mm/slub.c:5801 */
static void __slab_free(struct kmem_cache *s, struct slab *slab,
			void *head, void *tail, int cnt,
			unsigned long addr)
{
	bool was_full;
	struct freelist_counters old, new;
	struct kmem_cache_node *n = NULL;
	unsigned long flags;
	bool on_node_partial;

	if (IS_ENABLED(CONFIG_SLUB_TINY) || kmem_cache_debug(s)) {
		free_to_partial_list(s, slab, head, tail, cnt, addr);
		return;
	}

	do {
		if (unlikely(n)) {
			spin_unlock_irqrestore(&n->list_lock, flags);
			n = NULL;
		}

		old.freelist = slab->freelist;
		old.counters = slab->counters;

		was_full = (old.freelist == NULL);

		set_freepointer(s, tail, old.freelist);

		new.freelist = head;
		new.counters = old.counters;
		new.inuse -= cnt;

		/*
		 * Might need to be taken off (due to becoming empty) or added
		 * to (due to not being full anymore) the partial list.
		 * Unless it's frozen.
		 */
		if (!new.inuse || was_full) {
			n = get_node(s, slab_nid(slab));
			spin_lock_irqsave(&n->list_lock, flags);
			on_node_partial = slab_test_node_partial(slab);
		}
	} while (!slab_update_freelist(s, slab, &old, &new, "__slab_free"));
```

核心是 `slab_update_freelist()`(`mm/slub.c:729`)做 **128 位 `cmpxchg`**:只有当 `slab->freelist` 和 `counters` 都没被别人改过时才成功,否则重试。

释放后 slab 的状态变化:

| 之前 | 之后 | 动作 |
| ---- | ---- | ---- |
| 满(`freelist == NULL`) | 不满 | `add_partial(n, slab, ADD_TO_TAIL)`,挂到 partial 链表 |
| partial | 变空 | 若 `n->nr_partial >= s->min_partial` 则 `remove_partial()` + `discard_slab()`;否则留在链表上 |
| frozen(per-CPU 持有) | — | **不动 partial 链表**,只更新 freelist |

`discard_slab()`(`mm/slub.c:3571`)最终调 `free_frozen_pages()` 把 slab 页还给伙伴系统。

### 3.8 slab 的诞生:`new_slab()` → `allocate_slab()` → `build_slab_freelist()`

```c
/* mm/slub.c:3447 */
static struct slab *allocate_slab(struct kmem_cache *s, gfp_t flags,
				  unsigned int alloc_flags, int node)
{
	/* ... */
	struct kmem_cache_order_objects oo = s->oo;

	flags |= s->allocflags;

	/*
	 * Let the initial higher-order allocation fail under memory pressure
	 * so we fall-back to the minimum order allocation.
	 */
	alloc_gfp = (flags | __GFP_NOWARN | __GFP_NORETRY) & ~__GFP_NOFAIL;
	if ((alloc_gfp & __GFP_DIRECT_RECLAIM) && oo_order(oo) > oo_order(s->min))
		alloc_gfp = (alloc_gfp | __GFP_NOMEMALLOC) & ~__GFP_RECLAIM;

	slab = alloc_slab_page(alloc_gfp, node, oo, allow_spin);
	if (unlikely(!slab)) {
		oo = s->min;
		alloc_gfp = flags;
		/*
		 * Allocation may have failed due to fragmentation.
		 * Try a lower order alloc if possible
		 */
		slab = alloc_slab_page(alloc_gfp, node, oo, allow_spin);
		if (unlikely(!slab))
			return NULL;
		stat(s, ORDER_FALLBACK);
	}

	/* Initializes frozen, inuse, and any extra 64bit-only flags */
	slab->counters = 0;
	slab->objects = oo_objects(oo);
	slab->slab_cache = s;

	kasan_poison_slab(slab);

	start = slab_address(slab);

	setup_slab_debug(s, slab, start);
	init_slab_obj_exts(slab);
	alloc_slab_obj_exts_early(s, slab);
	account_slab(slab, oo_order(oo), s, flags, alloc_flags);

	return slab;
}
```

**order 回退**是这里的关键技巧:第一次用 `__GFP_NORETRY | __GFP_NOWARN` 尝试"理想 order",失败了就用 `s->min`(最小 order)再试一次。这样内存紧张时不会因为高阶分配失败而直接 OOM,而是退化为更碎但能满足的分配。

然后 `build_slab_freelist()`(`mm/slub.c:3699`)把对象串成单链表:

```c
static inline void build_slab_freelist(struct kmem_cache *s, struct slab *slab,
				       struct slab_obj_iter *iter)
{
	unsigned int nr = slab->objects - slab->inuse;
	unsigned int i;
	void *cur, *next;

	if (!nr) {
		slab->freelist = NULL;
		return;
	}

	cur = next_slab_obj(s, iter);
	slab->freelist = cur;

	for (i = 1; i < nr; i++) {
		next = next_slab_obj(s, iter);
		set_freepointer(s, cur, next);
		cur = next;
	}

	set_freepointer(s, cur, NULL);
}
```

`next_slab_obj()` 决定**对象在链表上的顺序**:

- 默认:按地址递增(`iter->start + pos * s->size`);
- `CONFIG_SLAB_FREELIST_RANDOM`:用 `s->random_seq[]` 随机打乱(`init_slab_obj_iter()`,`mm/slub.c:3724`),提高利用率和抗堆喷能力。

### 3.9 空闲指针的存放位置

```c
/* mm/slub.c:558 */
static inline void *get_freepointer(struct kmem_cache *s, void *object)
{
	if (sk_memcheck(s))
		return NULL;
	return freelist_ptr_decode(s, object + s->offset);
}
```

`s->offset` 由 `calculate_sizes()` 决定(`mm/slub.c:8020`):

| 条件 | `offset` | 原因 |
| ---- | -------- | ---- |
| 有构造函数 / `SLAB_POISON` / `SLAB_TYPESAFE_BY_RCU` | `size`(对象之后) | 不能覆盖对象的第一个字 |
| 其它 | `ALIGN_DOWN(object_size / 2, sizeof(void *))` | **放在对象中间** |

```c
	} else {
		/*
		 * Store freelist pointer near middle of object to keep
		 * it away from the edges of the object to avoid small
		 * sized over/underflows from neighboring allocations.
		 */
		s->offset = ALIGN_DOWN(s->object_size / 2, sizeof(void *));
	}
```

把指针放中间而不是开头,是为了让**相邻对象的越界写**不容易破坏空闲链表——这是 `CONFIG_SLAB_FREELIST_HARDENED` 之外的一道额外防线。

### 3.10 缓存创建:`kmem_cache_create()` → `calculate_sizes()` → `calculate_order()`

```text
kmem_cache_create()                 include/linux/slab.h
  └─ __kmem_cache_create_args()     mm/slab_common.c:318
       ├─ kmem_cache_sanity_check()
       ├─ __kmem_cache_alias()      ← 尝试合并到已有缓存
       ├─ calculate_alignment()
       └─ create_cache()            mm/slab_common.c:232
            └─ do_kmem_cache_create()   mm/slub.c:8815
                 ├─ calculate_sizes()     mm/slub.c:8020
                 │    ├─ 决定 s->offset / s->size / s->inuse
                 │    ├─ calculate_sheaf_capacity()  mm/slub.c:7969
                 │    └─ calculate_order()  mm/slub.c:7712
                 │         └─ oo_make(order, size)
                 ├─ s->min_partial = clamp(MIN_PARTIAL, MAX_PARTIAL)
                 ├─ alloc_percpu(cpu_sheaves)
                 ├─ init_kmem_cache_nodes()
                 ├─ init_percpu_sheaves()
                 └─ sysfs_slab_add()
```

`calculate_order()` 的核心是一个**从"零浪费"逐步放宽**的循环:

```c
	/*
	 * Attempt to find best configuration for a slab. This works by first
	 * attempting to generate a layout with the best possible configuration
	 * and backing off gradually.
	 *
	 * We start with accepting at most 1/16 waste and try to find the
	 * smallest order from min_objects-derived/slab_min_order up to
	 * slab_max_order that will satisfy the constraint. Note that increasing
	 * the order can only result in same or less fractional waste, not more.
	 *
	 * If that fails, we increase the acceptable fraction of waste and try
	 * again. The last iteration with fraction of 1/2 would effectively
	 * accept any waste and give us the order determined by min_objects, as
	 * long as at least single object fits within slab_max_order.
	 */
	for (unsigned int fraction = 16; fraction > 1; fraction /= 2) {
		order = calc_slab_order(size, min_order, slub_max_order,
					fraction);
		if (order <= slub_max_order)
			return order;
	}
```

先要求浪费 ≤ 1/16,不行就 1/8、1/4、1/2,直到找到最小的可行 order。

`min_objects` 默认是 `4 * (fls(nr_cpus) + 1)`:

```c
		unsigned int nr_cpus = num_present_cpus();
		if (nr_cpus <= 1)
			nr_cpus = nr_cpu_ids;
		min_objects = 4 * (fls(nr_cpus) + 1);
```

**CPU 越多,每个 slab 装的对象越多**——因为多核下 per-CPU 缓存的份数更多,slab 太小会导致频繁地新建/销毁。

### 3.11 缓存销毁与收缩

```c
/* mm/slab_common.c:534 */
void kmem_cache_destroy(struct kmem_cache *s)
{
	bool sysfs_ready;
	int err;

	if (unlikely(!s) || !kasan_check_byte(s))
		return;

	/* in-flight kfree_rcu()'s may include objects from our cache */
	kvfree_rcu_barrier_on_cache(s);

	if (IS_ENABLED(CONFIG_SLUB_RCU_DEBUG) &&
	    (s->flags & SLAB_TYPESAFE_BY_RCU)) {
		/* ... */
		rcu_barrier();
	}
	/* ... */
}
```

`kmem_cache_destroy()` 的两个前置动作:

- `kvfree_rcu_barrier_on_cache()`:等所有在飞的 `kfree_rcu()` 完成,否则缓存没了之后 RCU 回调会访问野指针;
- `SLAB_TYPESAFE_BY_RCU` 时额外 `rcu_barrier()`:这类 slab 的对象释放是延迟到 RCU 宽限期之后的。

`kmem_cache_shrink()`(`mm/slab_common.c:618` → `__kmem_cache_do_shrink()`,`mm/slub.c:8460`)的流程:

```c
	for_each_node(node) {
		struct node_barn *barn = get_barn_node(s, node);
		if (barn)
			barn_shrink(s, barn);
	}

	for_each_kmem_cache_node(s, node, n) {
		/* ... */
		list_for_each_entry_safe(slab, t, &n->partial, slab_list) {
			int free = slab->objects - slab->inuse;
			barrier();

			/* We do not keep full slabs on the list */
			BUG_ON(free <= 0);

			if (free == slab->objects) {
				list_move(&slab->slab_list, &discard);
				clear_node_partial_state(n, slab);
				dec_slabs_node(s, node, slab->objects);
			} else if (free <= SHRINK_PROMOTE_MAX) {
				/* 按空闲对象数分档,便于后续优先复用 */
				/* ... */
			}
		}
		/* ... */
	}
```

先清空 barn,再扫描 partial 链表:**全空的 slab 直接丢弃,半满的按空闲数排序**(空位越少越靠前,下次越可能被填满)。

### 3.12 `kfree()` 与 `kfree_nolock()`

```c
/* mm/slub.c:6869 */
void kfree(const void *object)
{
	struct page *page;
	struct slab *slab;
	struct kmem_cache *s;
	void *x = (void *)object;

	trace_kfree(_RET_IP_, object);

	if (unlikely(ZERO_OR_NULL_PTR(object)))
		return;

	page = virt_to_page(object);
	slab = page_slab(page);
	if (!slab) {
		/* kmalloc_nolock() doesn't support large kmalloc */
		free_large_kmalloc(page, (void *)object);
		return;
	}

	s = slab->slab_cache;
	slab_free(s, slab, x, _RET_IP_);
}
```

`kfree()` 不需要指定 cache——**`struct slab` 里存着 `slab_cache`**,所以能自己找到归属。这也是为什么 `kfree()` 不能释放栈上或 vmalloc 的内存:那些地址的 `struct page` 不是 slab。

`kfree_nolock()`(`mm/slub.c:6903`)是一个特殊版本:

- 可以在**持 `raw_spinlock_t`** 或 **NMI** 上下文调用;
- 跳过了 kmemleak、`debug_check_no_locks_freed()`、kfence 等会拿锁的检查;
- `__slab_free()` 可能需要 `spin_lock`,所以失败时用 `defer_free()` 把对象挂到 per-CPU 的 llist 上,由 `irq_work` 稍后处理(`deferred_percpu_work_fn()`)。

### 3.13 批量接口:`kmem_cache_alloc_bulk()`

```c
/* mm/slub.c:7580 */
bool kmem_cache_alloc_bulk_noprof(struct kmem_cache *s, gfp_t flags,
		size_t size, void **p)
{
	/* ... */
	i = alloc_from_pcs_bulk(s, size, p);
	if (i < size) {
		/*
		 * If we ran out of memory, don't bother with freeing back to
		 * the percpu sheaves, we have bigger problems.
		 */
		if (unlikely(!__kmem_cache_alloc_bulk(s, flags, size - i,
				p + i))) {
			/* ... 回滚 ... */
			return false;
		}
	}
	/* ... */
}
```

`alloc_from_pcs_bulk()`(`mm/slub.c:4886`)是一次 `memcpy` 搬运:

```c
	main = pcs->main;
	batch = min(size, main->size);

	main->size -= batch;
	memcpy(p, main->objects + main->size, batch * sizeof(void *));
```

比逐个 `kmem_cache_alloc()` 快得多——一次 trylock 搬一批。这也是 `alloc_pages_bulk()` 思路在对象层的对应版本。

### 3.14 初始化:`kmem_cache_init()`

```c
/* mm/slub.c:8741 */
void __init kmem_cache_init(void)
{
	static __initdata struct kmem_cache boot_kmem_cache,
		boot_kmem_cache_node;
	int node;

	slab_obj_ext_has_codetag_init();

	if (debug_guardpage_minorder())
		slub_max_order = 0;

	/* Inform pointer hashing choice about slub debugging state. */
	hash_pointers_finalize(__slub_debug_enabled());

	kmem_cache_node = &boot_kmem_cache_node;
	kmem_cache = &boot_kmem_cache;

	for_each_node_state(node, N_MEMORY)
		node_set(node, slab_nodes);

	for_each_online_node(node)
		node_set(node, slab_barn_nodes);

	create_boot_cache(kmem_cache_node, "kmem_cache_node",
			sizeof(struct kmem_cache_node),
			SLAB_HWCACHE_ALIGN | SLAB_NO_SHEAVES | SLAB_NO_OBJ_EXT,
			0, 0);

	hotplug_node_notifier(slab_memory_callback, SLAB_CALLBACK_PRI);

	/* Able to allocate the per node structures */
	slab_state = PARTIAL;

	create_boot_cache(kmem_cache, "kmem_cache",
			offsetof(struct kmem_cache, per_node) +
				nr_node_ids * sizeof(struct kmem_cache_per_node_ptrs),
			SLAB_HWCACHE_ALIGN | SLAB_NO_SHEAVES | SLAB_NO_OBJ_EXT,
			0, 0);

	kmem_cache = bootstrap(&boot_kmem_cache);
	kmem_cache_node = bootstrap(&boot_kmem_cache_node);

	/* Now we can use the kmem_cache to allocate kmalloc slabs */
	setup_kmalloc_cache_index_table();
	create_kmalloc_caches();

	bootstrap_kmalloc_sheaves();

	/* Setup random freelists for each cache */
	init_freelist_randomization();

	cpuhp_setup_state_nocalls(CPUHP_SLUB_DEAD, "slub:dead", slub_cpu_setup,
				  slub_cpu_dead);

	pr_info("SLUB: HWalign=%d, Order=%u-%u, MinObjects=%u, CPUs=%u, Nodes=%u\n",
		cache_line_size(),
		slub_min_order, slub_max_order, slub_min_objects,
		nr_cpu_ids, nr_node_ids);
}
```

这是一个**自举(bootstrap)**过程:

1. 先用**静态变量** `boot_kmem_cache_node` / `boot_kmem_cache` 作为"最小可用"的 cache;
2. 用它们分配出真正的 `kmem_cache_node` / `kmem_cache`;
3. `bootstrap()` 把静态变量"换"成动态分配的;
4. 有了 `kmem_cache` 之后才能建 kmalloc 缓存族;
5. **kmalloc 缓存族建好之后**才 `bootstrap_kmalloc_sheaves()` 给它们开启 sheaf(否则会递归:sheaf 本身要 `kmalloc`)。

`slab_state` 在这个过程中从 `DOWN` → `PARTIAL` → `UP` → `FULL` 逐步推进(`mm/slab.h:389`)。

### 3.15 CPU 热插拔

```c
/* mm/slub.c:4206 */
static int slub_cpu_setup(unsigned int cpu)
{
	/* 给每个 cache 分配/初始化 cpu_sheaves */
}

/* mm/slub.c:4255 */
static int slub_cpu_dead(unsigned int cpu)
{
	/* 把该 CPU 的 sheaves 冲回 barn 或 slab */
}
```

CPU 下线时必须清空它的 per-CPU sheaves,否则这些对象会"失踪"——既不在 slab 的 freelist 上,也没人能再分配到。`flush_cpu_sheaves()`(`mm/slub.c:4064`)负责这件事。

## 4. 关键代码走读

### 4.1 `mm/slub.c:703(__slab_update_freelist)`:128 位 cmpxchg

```c
static inline bool __slab_update_freelist(struct kmem_cache *s, struct slab *slab,
					  struct freelist_counters *old,
					  struct freelist_counters *new,
					  const char *caller)
{
	/* ... */
	return try_cmpxchg_freelist(&slab->freelist_counters, &old->freelist_counters,
				   new->freelist_counters);
}
```

这是整个 SLUB 并发控制的核心。注意:

- 比较的是**整个 `freelist_counters`**(128 位),而不是单独的指针;
- `slab_update_freelist()` 在失败时会重新读 `slab->freelist`/`counters` 并重试;
- **不持锁**。只有在需要修改 partial 链表时才去拿 `n->list_lock`。

对比经典 SLUB:老版本用 `cmpxchg_double` 分别比较 `freelist` 和 `counters` 两个 64 位值(在 32 位系统上会退化成两次 `cmpxchg`,存在窗口)。现在统一成一个 128 位量,更简洁也更可靠。

### 4.2 `mm/slub.c:5972(__pcs_replace_full_main)`:释放时换 sheaf

释放路径比分配路径复杂,因为要处理"barn 满了"的情况:

```c
	if (!pcs->spare) {
		empty = barn_get_empty_sheaf(barn, allow_spin);
		if (empty) {
			pcs->spare = pcs->main;
			pcs->main = empty;
			return pcs;
		}
		goto alloc_empty;
	}

	if (pcs->spare->size < s->sheaf_capacity) {
		swap(pcs->main, pcs->spare);
		return pcs;
	}

	empty = barn_replace_full_sheaf(barn, pcs->main, allow_spin);

	if (!IS_ERR(empty)) {
		stat(s, BARN_PUT);
		pcs->main = empty;
		return pcs;
	}

	/* sheaf_flush_unused() doesn't support !allow_spin */
	if (PTR_ERR(empty) == -E2BIG && allow_spin) {
		/* Since we got here, spare exists and is full */
		struct slab_sheaf *to_flush = pcs->spare;

		stat(s, BARN_PUT_FAIL);

		pcs->spare = NULL;
		local_unlock(&s->cpu_sheaves->lock);

		sheaf_flush_unused(s, to_flush);
		empty = to_flush;
		goto got_empty;
	}
```

四级尝试:

| 顺序 | 条件 | 动作 |
| ---- | ---- | ---- |
| 1 | `spare` 不满 | `swap(main, spare)` |
| 2 | barn 有空 sheaf | `barn_replace_full_sheaf()`,把满的放进 barn |
| 3 | barn 满了(`-E2BIG`) | 把 `spare` **清空**(对象退回 slab),用它当新的 `main` |
| 4 | 都不行 | 自己 `alloc_empty_sheaf()`,或者 `sheaf_try_flush_main()` |

第 3 步是**内存压力下的兜底**:宁可把一批对象退回 slab,也不让释放路径失败。

### 4.3 `mm/slub.c:6319(can_free_to_pcs)`:NUMA 与 pfmemalloc 两道闸

见 3.6 的代码。这里解释为什么 `pfmemalloc` 必须排除:

`pfmemalloc` 页是在 `PF_MEMALLOC` 上下文中分配的——通常是回收路径自己需要内存时"违规"申请的。这类页必须**尽快**回到伙伴系统,否则会形成"回收需要内存 → 分配 pfmemalloc 页 → 页被缓存在 sheaf 里 → 伙伴系统更缺"的恶性循环。

### 4.4 `mm/slub.c:8020(calculate_sizes)`:对象布局的推导

```c
	/*
	 * Round up object size to the next word boundary. We can only
	 * place the free pointer at word boundaries and this determines
	 * the possible location of the free pointer.
	 */
	size = ALIGN(size, sizeof(void *));

	/* ... redzone / poison 调整 ... */

	/*
	 * With that we have determined the number of bytes in actual use
	 * by the object and redzoning.
	 */
	s->inuse = size;

	if (((flags & SLAB_TYPESAFE_BY_RCU) && !args->use_freeptr_offset) ||
	    (flags & SLAB_POISON) ||
	    (s->ctor && !args->use_freeptr_offset) ||
	    ((flags & SLAB_RED_ZONE) && ...)) {
		s->offset = size;
		size += sizeof(void *);
	} else if (((flags & SLAB_TYPESAFE_BY_RCU) || s->ctor) &&
			args->use_freeptr_offset) {
		s->offset = args->freeptr_offset;
	} else {
		s->offset = ALIGN_DOWN(s->object_size / 2, sizeof(void *));
	}

#ifdef CONFIG_SLUB_DEBUG
	if (flags & SLAB_STORE_USER) {
		size += 2 * sizeof(struct track);
		if (flags & SLAB_KMALLOC)
			size += sizeof(unsigned long);
	}
#endif

	/* ... */
	aligned_size = ALIGN(size, s->align);
	size = aligned_size;

	s->size = size;
	s->reciprocal_size = reciprocal_value(size);
	order = calculate_order(size);
```

对象的内存布局:

```text
+------------------------------+ ← slab_address + i * s->size
|  red_left_pad (可选)         |
+------------------------------+ ← 用户指针
|  object_size 个字节的用户数据 |
|    ...                       |
|    [s->offset] freeptr(8 B)  | ← 可能在这里
|    ...                       |
+------------------------------+ ← s->inuse
|  struct track × 2 (可选)      |
|  orig_size (可选)             |
|  右 redzone (可选)            |
+------------------------------+
|  对齐填充                     |
+------------------------------+ ← 下一个对象
```

`reciprocal_size` 用于把"对象在 slab 内的索引"的除法换成乘法(`obj_to_index()`),避免每次都做除法。

### 4.5 `mm/slub.c:5801(__slab_free)`:frozen slab 的特殊处理

```c
		/*
		 * Might need to be taken off (due to becoming empty) or added
		 * to (due to not being full anymore) the partial list.
		 * Unless it's frozen.
		 */
		if (!new.inuse || was_full) {
			n = get_node(s, slab_nid(slab));
			spin_lock_irqsave(&n->list_lock, flags);
			on_node_partial = slab_test_node_partial(slab);
		}
```

`frozen` 位表示这个 slab 正被某个 CPU 独占使用(比如它的对象正在被搬进 sheaf)。**frozen 的 slab 不在 partial 链表上**,所以释放时不需要动链表——只更新 freelist 就够了。

## 5. 配置与开关

| Kconfig | 默认 | 影响 | 位置 |
| ------- | ---- | ---- | ---- |
| `CONFIG_SLUB` | y | 启用 SLUB(替代 SLAB/SLOB) | `mm/Kconfig:164` |
| `CONFIG_SLUB_TINY` | n | 为 tiny 系统裁剪:sheaves/barn 全部关闭,`slub_debug` 退化 | `mm/Kconfig:173` |
| `CONFIG_SLUB_DEBUG` | n | 启用 `slub_debug` 启动参数、sysfs 校验、redzone/poison/store_user | `mm/Kconfig.debug:48` |
| `CONFIG_SLUB_DEBUG_ON` | n | 默认开启全部调试(由 `SLUB_DEBUG` 派生) | `mm/Kconfig.debug:59` |
| `CONFIG_SLUB_STATS` | n | 启用 `stat()` 统计(`/sys/kernel/slab/*/alloc_fastpath` 等) | `mm/Kconfig:234` |
| `CONFIG_SLUB_RCU_DEBUG` | n | `SLAB_TYPESAFE_BY_RCU` 的对象延迟到 RCU 宽限期后释放,便于 UAF 检测 | `mm/Kconfig.debug:73` |
| `CONFIG_SLAB_FREELIST_RANDOM` | n | slab 内对象顺序随机化 | `mm/Kconfig:200` |
| `CONFIG_SLAB_FREELIST_HARDENED` | y | freeptr 加密(`s->random`)、释放时校验对象归属 | `mm/Kconfig:208` |
| `CONFIG_SLAB_MERGE_DEFAULT` | y | 允许合并大小/标志兼容的 cache(减少 cache 数量) | `mm/Kconfig:186` |
| `CONFIG_SLAB_OBJ_EXT` | 依配置 | 启用 per-object 扩展信息(`slab->obj_exts`) | `init/Kconfig:1058` |
| `CONFIG_RANDOM_KMALLOC_CACHES` | n | 为同一大小建多个 cache,随机选择(抗堆喷) | `mm/Kconfig:311` |
| `CONFIG_KMALLOC_PARTITION_RANDOM` | n | 启动时随机化 kmalloc 分区种子 | `mm/Kconfig:271` |
| `CONFIG_HARDENED_USERCOPY` | 依配置 | 检查用户态拷贝是否越界(`s->useroffset`/`usersize`) | `security/Kconfig.hardening:221` |
| `CONFIG_KASAN_GENERIC` | n | slab 级红区与毒化,`kasan_cache_create()` 会扩大 `size` | `lib/Kconfig.kasan:89` |
| `CONFIG_KFENCE` | 依配置 | 随机把部分对象"放到"KFENCE 监视页,捕获越界 | `arch/Kconfig` |
| `CONFIG_INIT_ON_ALLOC_DEFAULT_ON` | n | 默认分配时清零 | `security/Kconfig.hardening:159` |
| `CONFIG_INIT_ON_FREE_DEFAULT_ON` | n | 默认释放时清零 | `security/Kconfig.hardening:172` |

启动参数:

| 参数 | 作用 |
| ---- | ---- |
| `slub_debug[=FZBU]` | 打开调试:Redzone / Poison / `SLAB_STORE_USER` / 一致性检查;`slub_debug=FZ,<name>` 只对指定 cache 生效 |
| `slub_min_order=` / `slub_max_order=` | 限制 slab 的 order 范围(`mm/slub.c:7662-7663`) |
| `slub_min_objects=` | 每个 slab 至少几个对象(`mm/slub.c:7665`) |
| `slub_debug=O` | 关闭 `slub_max_order` 的高阶调试 |

运行期接口:

| 接口 | 内容 |
| ---- | ---- |
| `/proc/slabinfo` | 每个 cache 的 `active_objs / num_objs / objsize / objperslab / pagesperslab`(`mm/slab_common.c:1125`) |
| `/sys/kernel/slab/<name>/` | 每个 cache 一组属性文件(`mm/slub.c:9668`):`slab_size`、`order`、`objs_per_slab`、`sheaf_capacity`、`min_partial`、`cpu_partial`、`objects`、`slabs`、`partial`、`validate`、`shrink`、`red_zone`、`poison`、`store_user` |
| `/sys/kernel/slab/<name>/shrink` | 写入触发 `kmem_cache_shrink()` |
| `/sys/kernel/slab/<name>/validate` | 写入触发 `validate_slab()`(需 `CONFIG_SLUB_DEBUG`) |
| tracepoint `kmem_cache_alloc` / `kmem_cache_free` / `kmem_cache_alloc_node` | 每次分配/释放的 trace(`include/trace/events/kmem.h`) |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph SLUB["SLUB"]
        CACHE["kmem_cache"]
        SHEAF["per-CPU sheaves"]
        BARN["node_barn"]
        PARTIAL["kmem_cache_node->partial"]
    end
    BUDDY["伙伴系统 mm/page_alloc.c"] -->|alloc_slab_page| CACHE
    CACHE --> SHEAF
    SHEAF --> BARN
    BARN --> PARTIAL
    PARTIAL --> BUDDY
    KMALLOC["kmalloc / kzalloc"] --> CACHE
    CGROUP["memcg"] -->|objcg 记账| CACHE
    KASAN["KASAN"] -->|poison / quarantine| CACHE
    KFENCE["KFENCE"] -->|随机取样| CACHE
    OWNER["page_owner"] -->|记录分配者| CACHE
    RCU["RCU"] -->|SLAB_TYPESAFE_BY_RCU| CACHE
    HOTPLUG["CPU 热插播"] -->|flush_cpu_sheaves| SHEAF
    VMSCAN["vmscan"] -->|kmem_cache_shrink| PARTIAL
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| 伙伴系统 | 上游 | `alloc_slab_page()` 用 `alloc_frozen_pages()` 拿页;`discard_slab()` 还回去 |
| memcg | 记账 | `memcg_slab_post_alloc_hook()` 用 `slab->obj_exts` 存 objcg 指针;`__GFP_ACCOUNT` 触发 |
| KASAN | 调试 | `kasan_poison_slab()` 给整个 slab 打标签;`kasan_slab_alloc()` 给对象打标签;`kasan_cache_create()` 会扩大 `s->size` |
| KFENCE | 调试 | `kfence_alloc()` 以极低概率返回一个"被监视页包裹"的对象 |
| page_owner | 调试 | `set_page_owner()` 记录页的分配者 |
| RCU | 语义 | `SLAB_TYPESAFE_BY_RCU` 的 slab 永远不被回收,对象释放延迟到宽限期后 |
| CPU 热插拔 | 生命周期 | `slub_cpu_setup()` / `slub_cpu_dead()` 管理 per-CPU sheaves |
| `kfree_rcu()` | 批量优化 | `rcu_free` sheaf 批量收集,一次 `call_rcu()` 处理多个对象 |
| tracepoint | 观测 | `kmem_cache_alloc` / `kmem_cache_free` 可用 ftrace/bpf 追踪 |

与现有文档的关系:

- SLUB 从伙伴系统拿页的路径见 [12-mm-buddy.md](./12-mm-buddy.md);
- 页表页也走 `kmalloc()`/`alloc_pages()`,见 [11-mm-page-table.md](./11-mm-page-table.md);
- 进程退出时 slab 对象的释放见 [04-process.md](../process/04-process.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/slab.rst` —— SLUB 的 kernel-doc 接口索引(引用 `mm/slab.h` 与 `mm/slub.c` 的注释)
- `Documentation/admin-guide/mm/slab.rst` —— 管理员视角的 slab 调试与调优指南
- `Documentation/mm/memory-model.rst` —— `struct page` 与 slab 的关系
- `Documentation/mm/page_allocation.rst` —— 上游伙伴系统
- `Documentation/dev-tools/kasan.rst` —— KASAN 与 slab 的交互
- `Documentation/dev-tools/kfence.rst` —— KFENCE
- `Documentation/admin-guide/sysctl/vm.rst` —— 相关 sysctl
- `Documentation/trace/events.rst` —— kmem tracepoints
- `Documentation/mm/page_owner.rst` —— page_owner

### 相关文档

- [12-mm-buddy.md](./12-mm-buddy.md) —— 伙伴系统:SLUB 的页来源
- [11-mm-page-table.md](./11-mm-page-table.md) —— 页表页的分配
- [04-process.md](../process/04-process.md) —— 进程生命周期中的内存释放
