# 14 虚拟内存:地址空间与 VMA 管理

> **对应源码**:`mm/mmap.c`、`mm/vma.c`、`mm/vma_init.c`、`mm/mmap_lock.c`、`include/linux/mm_types.h`、`include/linux/mm.h`、`include/linux/mmap_lock.h`、`kernel/fork.c`、`fs/proc/task_mmu.c`
> **内核版本**:v7.3.9

## 1. 概述

虚拟内存(virtual memory)子系统回答三个问题:

1. **一个进程能看到哪些地址?** —— 由 `struct mm_struct` 描述的地址空间(answer:一段连续的虚拟地址区间);
2. **每一段地址是什么?** —— 由 `struct vm_area_struct`(VMA)描述:匿名页、文件映射、共享内存、设备映射……
3. **什么时候把虚拟页变成物理页?** —— 缺页异常(`page fault`),由 `mm/memory.c` 处理(见 [11-mm-page-table.md](./11-mm-page-table.md))。

本篇聚焦**前两个问题**:地址空间的组织方式与 VMA 的生命周期。

与其它子系统的分工:

| 层 | 职责 | 主要文件 |
| -- | ---- | -------- |
| **地址空间/VMA** | 划分虚拟地址区间、维护映射关系、处理 `mmap`/`munmap`/`mprotect`/`mremap`/`madvise` | `mm/mmap.c`、`mm/vma.c` |
| 页表 | 把 VMA 的"意图"翻译成硬件可用的 PTE | `mm/memory.c`、`mm/pgtable-generic.c` |
| 缺页 | 按需填页表、建立 rmap | `mm/memory.c`、`arch/x86/mm/fault.c` |
| 反向映射 | 从 `struct page` 找回所有映射它的 PTE | `mm/rmap.c` |
| 物理页分配 | 提供 `struct page` | `mm/page_alloc.c` |

**v7.3.9 的两个重要变化**(与经典描述不同):

- **VMA 树从红黑树改为 maple tree**(`struct maple_tree mm_mt`),支持区间查询与 RCU 无锁遍历;
- **VMA 标志正在从 `vm_flags_t` 迁移到 `vma_flags_t` 位图**(见 `include/linux/mm_types.h:1082` 的 `vma_flags_to_legacy()` 等转换辅助),目的是突破 32/64 个标志的上限。

## 2. 关键数据结构

### 2.1 `struct mm_struct`:进程的地址空间

```c
/* include/linux/mm_types.h:1179 */
struct mm_struct {
	struct {
		struct {
			atomic_t mm_count;
		} ____cacheline_aligned_in_smp;

		struct maple_tree mm_mt;

		unsigned long mmap_base;	/* base of mmap area */
		unsigned long mmap_legacy_base;	/* base of mmap area in bottom-up allocations */
#ifdef CONFIG_HAVE_ARCH_COMPAT_MMAP_BASES
		unsigned long mmap_compat_base;
		unsigned long mmap_compat_legacy_base;
#endif
		unsigned long task_size;	/* size of task vm space */
		pgd_t * pgd;

		atomic_t mm_users;
		/* ... */
#ifdef CONFIG_MMU
		atomic_long_t pgtables_bytes;	/* size of all page tables */
#endif
		int map_count;			/* number of VMAs */

		spinlock_t page_table_lock;
		struct rw_semaphore mmap_lock;

		struct list_head mmlist;
#ifdef CONFIG_PER_VMA_LOCK
		struct rcuwait vma_writer_wait;
		seqcount_t mm_lock_seq;
#endif
		/* ... */
		unsigned long hiwater_rss; /* High-watermark of RSS usage */
		unsigned long hiwater_vm;  /* High-water virtual memory usage */

		unsigned long total_vm;	   /* Total pages mapped */
		unsigned long locked_vm;   /* Pages that have PG_mlocked set */
		atomic64_t    pinned_vm;   /* Refcount permanently increased */
		unsigned long data_vm;	   /* VM_WRITE & ~VM_SHARED & ~VM_STACK */
		unsigned long exec_vm;	   /* VM_EXEC & ~VM_WRITE & ~VM_STACK */
		unsigned long stack_vm;	   /* VM_STACK */
		/* ... */
		seqcount_t write_protect_seq;

		spinlock_t arg_lock; /* protect the below fields */

		unsigned long start_code, end_code, start_data, end_data;
		unsigned long start_brk, brk, start_stack;
		unsigned long arg_start, arg_end, env_start, env_end;
		/* ... */
		struct percpu_counter rss_stat[NR_MM_COUNTERS];
		/* ... */
		mm_context_t context;

		mm_flags_t flags; /* Must use mm_flags_* hlpers to access */
		/* ... */
	};
	/* ... */
};
```

字段分组:

| 类别 | 字段 | 含义 |
| ---- | ---- | ---- |
| **核心** | `mm_mt` | **VMA 树**(maple tree),区间 `[vm_start, vm_end)` → `vm_area_struct` |
| | `pgd` | 顶级页表,`switch_mm` 时装入 CR3 |
| | `map_count` | VMA 个数,受 `/proc/sys/vm/max_map_count` 限制 |
| **地址空间边界** | `task_size` | 用户态可用上界(`TASK_SIZE`) |
| | `mmap_base` / `mmap_legacy_base` | `mmap()` 的起点(自顶向下 / 自底向上) |
| | `start_code`/`end_code`/`start_data`/`end_data` | ELF 各段的范围 |
| | `start_brk`/`brk` | 堆的起止 |
| | `start_stack` | 栈底 |
| | `arg_start`/`arg_end`/`env_start`/`env_end` | argv / envp 所在页 |
| **统计** | `total_vm` / `locked_vm` / `pinned_vm` | 映射 / 锁定 / 永久 pin 的页数 |
| | `data_vm` / `exec_vm` / `stack_vm` | 按用途分类的页数 |
| | `rss_stat[]` | RSS 分类计数(匿名/文件/shmem…) |
| | `hiwater_rss` / `hiwater_vm` | 历史峰值 |
| **同步** | `mmap_lock` | 保护 VMA 树的读写信号量(**最重要的一把锁**) |
| | `page_table_lock` | 保护页表 |
| | `write_protect_seq` | fork 时批量写保护 PTE 的序列号 |
| | `mm_lock_seq` | per-VMA 锁的序列号(见 2.5) |
| **计数** | `mm_users` | 用户态使用者数(`CLONE_VM` 共享 mm 时增加) |
| | `mm_count` | 结构体本身的引用计数(`mmgrab`/`mmdrop`) |
| **标志** | `flags` | `MMF_*` 位图(`include/linux/mm_types.h:1938-1997`) |

两个引用计数的区别很容易混淆:

```text
mm_users == 0  →  进程退出,调用 exit_mmap() 销毁地址空间
mm_count == 0  →  最后一个 mmgrab() 引用消失,释放 struct mm_struct 本身
```

内核用 mmgrab() 在"只想借用 mm_struct 而不关心用户态映射"的场景(如 `task->mm` 被 io_uring、`kthread_use_mm()`)增加 `mm_count`,这样即使 `mm_users` 归零,结构体也不会被释放。

### 2.2 `struct vm_area_struct`:一段虚拟地址区间

```c
/* include/linux/mm_types.h:923 */
struct vm_area_struct {
	/* The first cache line has the info for VMA tree walking. */
	union {
		struct {
			/* VMA covers [vm_start; vm_end) addresses within mm */
			unsigned long vm_start;
			unsigned long vm_end;
		};
		freeptr_t vm_freeptr; /* Pointer used by SLAB_TYPESAFE_BY_RCU */
	};

	struct mm_struct *vm_mm;
	pgprot_t vm_page_prot;          /* Access permissions of this VMA. */

	union {
		/* Temporary while VMA flags are being converted. */
		const vm_flags_t vm_flags;
		vma_flags_t flags;
	};

#ifdef CONFIG_PER_VMA_LOCK
	unsigned int vm_lock_seq;
#endif
	unsigned int __vm_anon_pgoff_lo;
	struct list_head anon_vma_chain;
	struct anon_vma *anon_vma;

	const struct vm_operations_struct *vm_ops;

	/* Information about our backing store: */
	unsigned long vm_pgoff;		/* Offset (within vm_file) in PAGE_SIZE units */
	struct file * vm_file;		/* File we map to (can be NULL). */
	void * vm_private_data;

#ifdef CONFIG_SWAP
	atomic_long_t swap_readahead_info;
#endif
#ifdef CONFIG_NUMA
	struct mempolicy *vm_policy;
#endif
#ifdef CONFIG_PER_VMA_LOCK
	refcount_t vm_refcnt ____cacheline_aligned_in_smp;
#endif
#ifdef CONFIG_64BIT
	unsigned int __vm_anon_pgoff_hi;
#endif
	/* ... */
	struct {
		struct rb_node rb;
		unsigned long rb_subtree_last;
	} shared;
#ifdef CONFIG_ANON_VMA_NAME
	struct anon_vma_name *anon_name;
#endif
	struct vm_userfaultfd_ctx vm_userfaultfd_ctx;
};
```

| 字段 | 含义 |
| ---- | ---- |
| `vm_start` / `vm_end` | 区间 `[vm_start, vm_end)`,**页对齐** |
| `vm_mm` | 所属地址空间 |
| `vm_page_prot` | 该 VMA 的页保护(`pgprot_t`),由 `vma_set_page_prot()` 从 `flags` 推导 |
| `vm_flags` / `flags` | `VM_READ`/`VM_WRITE`/`VM_EXEC`/`VM_SHARED`/`VM_LOCKED`/… |
| `vm_pgoff` | 在 `vm_file` 中的页偏移 |
| `vm_file` | 被映射的文件(匿名映射为 NULL) |
| `vm_ops` | 操作集(`fault`/`open`/`close`/`mmap`…) |
| `vm_private_data` | 驱动私有数据 |
| `anon_vma` / `anon_vma_chain` | 反向映射链(`mm/rmap.c`) |
| `shared` | 挂到 `address_space->i_mmap` 区间树 |
| `vm_policy` | NUMA 内存策略 |
| `vm_refcnt` / `vm_lock_seq` | **per-VMA 锁**(见 2.5) |

**一个巧妙的设计:`vm_start`/`vm_end` 与 `vm_freeptr` 共用一段内存**。因为 VMA 用 `SLAB_TYPESAFE_BY_RCU` 分配(`mm/vma_init.c:26`),被释放后要经过 RCU 宽限期才能复用,而这段时间内 `vm_start`/`vm_end` 仍然可能被 RCU 读者访问。把 freelist 指针放在同一个 union 里,意味着**"正在被释放的 VMA"的 vm_start 会被 freeptr 覆盖**——所以 RCU 读者必须用 `vma_start_read()` 确认 VMA 仍然 attached 才能信任这些字段。

### 2.3 `vma_flags_t`:正在迁移的标志位图

```c
/* include/linux/mm_types.h:1085 */
/* Clears all bits in the VMA flags bitmap, non-atomically. */
static __always_inline void vma_flags_clear_all(vma_flags_t *flags)
{
	bitmap_zero(flags->__vma_flags, NUM_VMA_FLAG_BITS);
}
```

历史上 VMA 标志是 `unsigned long vm_flags` 的一组位,最多 32/64 个。随着 `VM_SEALED`、`VM_SHADOW_STACK`、`VM_UFFD_*` 等标志增多,已经接近上限。v7.3.9 引入了 `vma_flags_t`(一个 `DECLARE_BITMAP`),并保留了一组过渡期辅助函数(`include/linux/mm_types.h:1085-1154`):

| 辅助函数 | 用途 |
| -------- | ---- |
| `vma_flags_set(&flags, BIT)` | 置位 |
| `vma_flags_clear(&flags, BIT)` | 清位 |
| `vma_flags_test(&flags, BIT)` | 测试 |
| `vma_flags_set_mask(&flags, mask)` | 批量置位 |
| `vma_flags_to_legacy()` / `legacy_to_vma_flags()` | 与旧 `vm_flags_t` 互转 |

常用标志(`include/linux/mm.h:401-537`):

| 标志 | 含义 |
| ---- | ---- |
| `VM_READ` / `VM_WRITE` / `VM_EXEC` | 可读 / 可写 / 可执行 |
| `VM_SHARED` | 共享映射(写入对其它进程可见) |
| `VM_MAYREAD` / `VM_MAYWRITE` / `VM_MAYEXEC` | `mprotect()` **允许**改成什么 |
| `VM_GROWSUP` / `VM_GROWSDOWN` | 栈的增长方向 |
| `VM_ACCOUNT` | 计入 `RLIMIT_AS` |
| `VM_LOCKED` / `VM_LOCKONFAULT` | `mlock()` |
| `VM_HUGETLB` | hugetlb 大页映射 |
| `VM_DONTEXPAND` | 不可 `mremap` 扩大 |
| `VM_DONTCOPY` | fork 时不复制 |
| `VM_WIPEONFORK` | fork 后子进程看到全零 |
| `VM_SEALED` | memfd sealing:不可 `mmap`/`munmap`/`mprotect` 改写 |
| `VM_SHADOW_STACK` | 影子栈(CET) |
| `VM_PFNMAP` / `VM_MIXEDMAP` | 映射纯 PFN(无 `struct page`) |
| `VM_IO` / `VM_PFNMAP` | 设备 I/O 映射 |

`VM_MAY*` 是关键:它记录"这个 VMA **曾经**被允许过什么",`mprotect()` 只能在 `VM_MAY*` 允许的范围内改。这样"先 `mmap(PROT_READ)` 再 `mprotect(PROT_WRITE)`"会失败,而"先 `mmap(PROT_READ|PROT_WRITE)` 再 `mprotect(PROT_READ)` 再改回去"是允许的。

### 2.4 maple tree:VMA 的组织方式

`mm->mm_mt` 是一棵 **maple tree**(`struct maple_tree`),把 `[vm_start, vm_end)` 区间映射到 `vm_area_struct`。

```text
mm->mm_mt (maple tree)
┌─────────────────────────────────────────────────────────┐
│  [0x400000, 0x401000)  → text    VMA (VM_READ|VM_EXEC)   │
│  [0x401000, 0x402000)  → rodata  VMA (VM_READ)           │
│  [0x402000, 0x403000)  → data    VMA (VM_READ|VM_WRITE)  │
│  [0x403000, 0x423000)  → bss/heapVMA (VM_READ|VM_WRITE)  │
│  ...                                                    │
│  [0x7f...000, 0x7f...1000) → libc.so 的某一段            │
│  ...                                                    │
│  [0x7ffd...000, 0x7ffd...000+stack) → [stack]           │
│  [0x7ffd...000, 0x7ffe...000) → [vvar] / [vdso]          │
└─────────────────────────────────────────────────────────┘
```

相比老的红黑树, maple tree 的优势:

- **区间查询**:能直接"找地址 X 所在的 VMA"和"找 ≥ 地址 X 的第一个空洞",而红黑树只能按起点排序;
- **RCU 友好**:支持 `mas_walk()` 在 `rcu_read_lock()` 下无锁查找(`lock_vma_under_rcu()` 依赖这一点);
- **批量复制**:`__mt_dup()` 能一次性把整棵树复制给子进程(`dup_mmap()` 用它)。

迭代器封装:

```c
/* include/linux/mm_types.h:1549 */
struct vma_iterator {
	struct ma_state mas;
};

#define VMA_ITERATOR(name, __mm, __addr)				\
	struct vma_iterator name = {					\
		.mas = {						\
			.tree = &(__mm)->mm_mt,				\
			.index = __addr,				\
			.node = NULL,					\
			.status = ma_start,				\
		},							\
	}
```

常用操作:

| 函数 | 作用 | 位置 |
| ---- | ---- | ---- |
| `find_vma(mm, addr)` | 找包含 `addr` 的 VMA,**或**其后的第一个 VMA | `mm/mmap.c:918` |
| `find_vma_intersection(mm, s, e)` | 找与 `[s,e)` 相交的第一个 VMA | `mm/mmap.c:899` |
| `find_vma_prev(mm, addr, &prev)` | 同时给出前驱 | `mm/mmap.c:941` |
| `vma_find(&vmi, end)` | 迭代器版本 | `mm/vma.c` |
| `vma_next(&vmi)` / `vma_prev(&vmi)` | 前后移动 | `mm/vma.c` |
| `vma_iter_store_new(&vmi, vma)` | 插入新 VMA | `mm/vma.c` |
| `vma_iter_clear_gfp(&vmi, s, e, gfp)` | 删除区间 | `mm/vma.c` |

### 2.5 per-VMA 锁:减少 `mmap_lock` 争用

缺页路径只需要**读** VMA,但 `mmap_lock` 是全进程一把。多线程程序缺页时会在 `mmap_lock` 上排队。为此引入了 per-VMA 锁(`CONFIG_PER_VMA_LOCK`):

```c
/* include/linux/mmap_lock.h:307 */
static inline void vma_start_write(struct vm_area_struct *vma)
{
	__vma_start_write(vma, TASK_UNINTERRUPTIBLE);
}

/* include/linux/mmap_lock.h:511 */
static inline void vma_end_read(struct vm_area_struct *vma) {}
```

锁的状态由 `vm_refcnt` 表达(`include/linux/mm_types.h:1049` 及其上方注释):

| `vm_refcnt` 值 | 含义 |
| -------------- | ---- |
| `0` | Detached(已从树中摘除),**读者不能再增加引用** |
| `1` | Attached 且无人加读锁(可能被写锁,通过 `vm_lock_seq == mm->mm_lock_seq` 判断) |
| `>1, < VM_REFCNT_EXCLUDE_READERS_FLAG` | 有读者持有读锁 |
| `≥ VM_REFCNT_EXCLUDE_READERS_FLAG` | 正在写锁定或正在摘除,读者不能再进入 |

缺页时的查找流程(`mm/mmap_lock.c:325`):

```c
struct vm_area_struct *lock_vma_under_rcu(struct mm_struct *mm,
					  unsigned long address)
{
	MA_STATE(mas, &mm->mm_mt, address, address);
	struct vm_area_struct *vma;

retry:
	rcu_read_lock();
	vma = mas_walk(&mas);
	if (!vma) {
		rcu_read_unlock();
		goto inval;
	}

	vma = vma_start_read(mm, vma);
	if (IS_ERR_OR_NULL(vma)) {
		/* Check if the VMA got isolated after we found it */
		if (PTR_ERR(vma) == -EAGAIN) {
			count_vm_vma_lock_event(VMA_LOCK_MISS);
			/* The area was replaced with another one */
			mas_set(&mas, address);
			goto retry;
		}
		goto inval;
	}
	/*
	 * At this point, we have a stable reference to a VMA: The VMA is
	 * locked and we know it hasn't already been isolated.
	 */
	rcu_read_unlock();

	/* Check if the vma we locked is the right one. */
	if (unlikely(address < vma->vm_start || address >= vma->vm_end)) {
		vma_end_read(vma);
		goto inval;
	}

	return vma;
inval:
	count_vm_vma_lock_event(VMA_LOCK_ABORT);
	return NULL;
}
```

要点:

1. **RCU 保护树遍历**:`mas_walk()` 不需要锁,但可能拿到正在被删除的 VMA;
2. **`vma_start_read()` 失败就重试**(`mm/mmap_lock.c:229`):返回 `-EAGAIN` 表示"这个 VMA 刚被替换",重新走一次;
3. **加锁后必须复核区间**:`mas_walk()` 可能因为并发修改而返回相邻的 VMA,所以要检查 `address` 是否真的落在 `[vm_start, vm_end)` 内。

失败时调用者退回 `mmap_read_lock(mm)` 的传统路径。

### 2.6 地址空间布局

```text
0x0000000000000000  ┌──────────────────────────────┐
                    │  保留(不可映射,mmap_min_addr)│
0x0000000000400000  ├──────────────────────────────┤  ELF 入口(非 PIE 典型值)
                    │  text   (r-x)                │
                    │  rodata (r--)                │
                    │  data   (rw-)                │
                    │  bss    (rw-)                │
                    ├──────────────────────────────┤  brk 起始(堆)
                    │  ↑ brk 向上增长              │
                    │        ...                   │
                    │  mmap 区(默认自顶向下)        │  ← mm->mmap_base
                    │  ↓ 库、匿名映射、共享内存      │
                    ├──────────────────────────────┤
                    │  [stack] (rw-)  ↓ 向下增长     │  ← mm->start_stack
                    │  [vvar] / [vdso]             │
0x00007ffffffff000  └──────────────────────────────┘  TASK_SIZE_MAX
                    ║═══════ 非规范地址空洞 ═════════║
0xffff888000000000  ┌──────────────────────────────┐
                    │  直接映射(direct map)        │
                    │  vmalloc / ioremap           │
                    │  vmemmap                     │
                    │  内核镜像                     │
0xffffffffffffffff  └──────────────────────────────┘
```

`mmap_base` 的确定在 `arch/x86/mm/mmap.c:122`:

```c
void arch_pick_mmap_layout(struct mm_struct *mm, const struct rlimit *rlim_stack)
{
	if (mmap_is_legacy())
		mm_flags_clear(MMF_TOPDOWN, mm);
	else
		mm_flags_set(MMF_TOPDOWN, mm);

	arch_pick_mmap_base(&mm->mmap_base, &mm->mmap_legacy_base,
			arch_rnd(mmap64_rnd_bits), task_size_64bit(0),
			rlim_stack);
	/* ... compat 布局 ... */
}
```

- 默认(`MMF_TOPDOWN` 置位)`mmap_base` 在栈下方的一个**随机化**位置,自顶向下分配;
- `mmap_is_legacy()` 为真时(由 `sysctl_legacy_va_layout` 或 `personality(ADDR_COMPAT_LAYOUT)` 触发)改用自底向上;
- `arch_rnd()` 提供 ASLR 随机偏移。

### 2.7 `struct vm_operations_struct`:VMA 的行为

```c
/* include/linux/mm.h:806 */
struct vm_operations_struct {
	void (*open)(struct vm_area_struct *vma);
	void (*close)(struct vm_area_struct *vma);
	int (*mapped)(unsigned long start, unsigned long end, pgoff_t pgoff,
		      const struct file *file, void **vm_private_data);
	/* Called any time before splitting to check if it's allowed */
	int (*may_split)(struct vm_area_struct *vma, unsigned long addr);
	int (*mremap)(struct vm_area_struct *vma);
	/*
	 * Called by mprotect() to make driver-specific permission
	 * checks before mprotect() is finalised.   The VMA must not
	 * be modified.  Returns 0 if mprotect() can proceed.
	 */
	int (*mprotect)(struct vm_area_struct *vma, unsigned long start,
			unsigned long end, unsigned long newflags);
	vm_fault_t (*fault)(struct vm_fault *vmf);
	vm_fault_t (*huge_fault)(struct vm_fault *vmf, unsigned int order);
	vm_fault_t (*map_pages)(struct vm_fault *vmf,
			pgoff_t start_pgoff, pgoff_t end_pgoff);
	unsigned long (*pagesize)(struct vm_area_struct *vma);
	vm_fault_t (*page_mkwrite)(struct vm_fault *vmf);
	/* same as page_mkwrite when using VM_PFNMAP|VM_MIXEDMAP */
	vm_fault_t (*pfn_mkwrite)(struct vm_fault *vmf);
	int (*access)(struct vm_area_struct *vma, unsigned long addr,
		      void *buf, int len, int write);
	const char *(*name)(struct vm_area_struct *vma);
#ifdef CONFIG_NUMA
	int (*set_policy)(struct vm_area_struct *vma, struct mempolicy *new);
	struct mempolicy *(*get_policy)(struct vm_area_struct *vma,
					unsigned long addr, pgoff_t *ilx);
#endif
	/* ... */
};
```

| 回调 | 何时调用 | 典型实现 |
| ---- | -------- | -------- |
| `fault` | 缺页且页表项为空 | `filemap_fault()`(文件)、`shmem_fault()`、驱动的 `.fault` |
| `map_pages` | 缺页时批量预映射周围页 | `filemap_map_pages()` |
| `page_mkwrite` | 私有文件页第一次被写 | `do_page_mkwrite()` |
| `open` / `close` | VMA 被复制 / 移除 | 驱动引用计数 |
| `may_split` | 切分前询问是否允许 | 驱动拒绝切分 |
| `mremap` | `mremap()` 移动 VMA | 驱动收尾 |
| `mprotect` | `mprotect()` 修改权限前 | 驱动做自己的权限检查 |
| `name` | `/proc/pid/maps` 查询特殊名称 | 特殊 VMA 名称 |
| `access` | `/proc/pid/mem`、`process_vm_readv` | 手动访问 |

> **注意**:`open` 只在 VMA 被 **fork / split / remap** 时调用,**首次映射不调用**;相应地,`close` 只在 VMA 从 mm 中移除时调用。这是驱动引用计数必须与 VMA 数量而非 `mmap()` 调用次数对应的原因。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    A["mmap(addr, len, prot, flags, fd, off)"] --> B["ksys_mmap_pgoff()"]
    B --> C["do_mmap()"]
    C --> D{"长度/标志/权限检查"}
    D -->|失败| E["返回错误"]
    D -->|通过| F["__get_unmapped_area()
    选一个空闲区间"]
    F --> G["mmap_region()"]
    G --> H{"与相邻 VMA 可合并?"}
    H -->|是| I["vma_merge_new_range() → vma_expand()"]
    H -->|否| J["__mmap_new_vma() → vm_area_alloc()"]
    I --> K["__mmap_complete()"]
    J --> K
    K --> L["vm_stat_account() / vma_set_page_prot()"]
    L --> M["返回 addr"]
```

### 3.2 `mmap()`:`do_mmap()` → `mmap_region()`

```c
/* mm/mmap.c:338 */
unsigned long do_mmap(struct file *file, unsigned long addr,
			unsigned long len, unsigned long prot,
			unsigned long flags, vma_flags_t vma_flags,
			unsigned long pgoff, unsigned long *populate,
			struct list_head *uf)
{
	struct mm_struct *mm = current->mm;
	int pkey = 0;

	*populate = 0;

	mmap_assert_write_locked(mm);

	if (!len)
		return -EINVAL;
	/* ... */
	if (!(flags & MAP_FIXED))
		addr = round_hint_to_min(addr);

	/* Careful about overflows.. */
	len = PAGE_ALIGN(len);
	if (!len)
		return -ENOMEM;

	/* offset overflow? */
	if ((pgoff + (len >> PAGE_SHIFT)) < pgoff)
		return -EOVERFLOW;

	/* Too many mappings? */
	if (mm->map_count > get_sysctl_max_map_count())
		return -ENOMEM;
	/* ... */
	vma_flags_set_mask(&vma_flags,
			   legacy_to_vma_flags(calc_vm_prot_bits(prot, pkey)));
	vma_flags_set_mask(&vma_flags,
			   legacy_to_vma_flags(calc_vm_flag_bits(file, flags)));
	vma_flags_set_mask(&vma_flags, mm->def_vma_flags);
	vma_flags_set(&vma_flags, VMA_MAYREAD_BIT, VMA_MAYWRITE_BIT,
		      VMA_MAYEXEC_BIT);

	/* Obtain the address to map to. we verify (or select) it and ensure
	 * that it represents a valid section of the address space.
	 */
	addr = __get_unmapped_area(file, addr, len, pgoff, flags, vma_flags);
	if (IS_ERR_VALUE(addr))
		return addr;

	if (flags & MAP_FIXED_NOREPLACE) {
		if (find_vma_intersection(mm, addr, addr + len))
			return -EEXIST;
	}
	/* ... 文件映射的权限/seal 检查 ... */
	addr = mmap_region(file, addr, len, vma_flags, pgoff, uf);
	/* ... */
}
```

`do_mmap()` 做的事:

1. **长度对齐与溢出检查**;
2. **`map_count` 上限检查**(`vm.max_map_count`);
3. **把 `prot`/`flags` 翻译成 VMA 标志**(`calc_vm_prot_bits()`、`calc_vm_flag_bits()`),并默认置上 `VM_MAYREAD|MAYWRITE|MAYEXEC`;
4. **选地址**(`__get_unmapped_area()`);
5. **`MAP_FIXED_NOREPLACE` 检查冲突**;
6. **交给 `mmap_region()`**。

`mmap_region()`(`mm/vma.c:3029`)再分成两步:

```c
unsigned long mmap_region(struct file *file, unsigned long addr,
			  unsigned long len, vma_flags_t vma_flags,
			  unsigned long pgoff, struct list_head *uf)
{
	unsigned long ret;
	bool writable_file_mapping = false;

	mmap_assert_write_locked(current->mm);

	/* Check to see if MDWE is applicable. */
	if (map_deny_write_exec(&vma_flags, &vma_flags))
		return -EACCES;

	/* Allow architectures to sanity-check the vm_flags. */
	if (!arch_validate_flags(vma_flags_to_legacy(vma_flags)))
		return -EINVAL;

	/* Map writable and ensure this isn't a sealed memfd. */
	if (file && is_shared_maywrite(&vma_flags)) {
		int error = mapping_map_writable(file->f_mapping);
		if (error)
			return error;
		writable_file_mapping = true;
	}

	ret = __mmap_region(file, addr, len, vma_flags, pgoff, uf);

	/* Clear our write mapping regardless of error. */
	if (writable_file_mapping)
		mapping_unmap_writable(file->f_mapping);

	validate_mm(current->mm);
	return ret;
}
```

`__mmap_region()`(`mm/vma.c:2927`)是核心:

```c
	error = __mmap_setup(&map, &desc, uf);   /* 处理重叠映射、记账 */
	if (error)
		goto abort_munmap;

	/* Attempt to merge with adjacent VMAs... */
	if (map.prev || map.next) {
		VMG_MMAP_STATE(vmg, &map, /* vma = */ NULL);
		vma = vma_merge_new_range(&vmg);
	}

	/* ...but if we can't, allocate a new VMA. */
	if (!vma) {
		error = __mmap_new_vma(&map, &vma, &desc.action);
		if (error)
			goto unacct_error;
		allocated_new = true;
	}

	__mmap_complete(&map, vma);
```

**先尝试合并,失败才分配新 VMA** —— 这是 `mmap()` 最重要的优化。连续 `mmap()` 相邻区域时,只需要把已有 VMA 的 `vm_end` 扩大,省掉一次 `kmem_cache_alloc()` 和一次树插入。

`__mmap_setup()`(`mm/vma.c:2599`)负责"腾地方":

```c
	/* Find the first overlapping VMA and initialise unmap state. */
	vms->vma = vma_find(vmi, map->end);
	init_vma_munmap(vms, vmi, vms->vma, map->addr, map->end, uf,
			/* unlock = */ false);

	/* OK, we have overlapping VMAs - prepare to unmap them. */
	if (vms->vma) {
		/* ... */
		error = vms_gather_munmap_vmas(vms, &map->mas_detach);
		/* ... */
	}
	/* ... 检查 RLIMIT_AS、私有可写映射记账 ... */
	vms_clean_up_area(vms, &map->mas_detach);
```

注意 `MAP_FIXED` 的语义:**先解除旧映射,再建立新映射**,而且是分两步(先从树里摘下来,真正清页表放在后面),中间如果失败可以回滚(`reattach_vmas()`)。

### 3.3 选择空闲区间:`unmapped_area()` / `unmapped_area_topdown()`

```c
/* mm/vma.c:3164 */
unsigned long unmapped_area(struct vm_unmapped_area_info *info)
{
	unsigned long length, gap;
	unsigned long low_limit, high_limit;
	struct vm_area_struct *tmp;
	VMA_ITERATOR(vmi, current->mm, 0);

	/* Adjust search length to account for worst case alignment overhead */
	length = info->length + info->align_mask + info->start_gap;
	if (length < info->length)
		return -ENOMEM;

	low_limit = info->low_limit;
	if (low_limit < mmap_min_addr)
		low_limit = mmap_min_addr;
	high_limit = info->high_limit;
retry:
	if (vma_iter_area_lowest(&vmi, low_limit, high_limit, length))
		return -ENOMEM;

	/*
	 * Adjust for the gap first so it doesn't interfere with the later
	 * alignment. The first step is the minimum needed to fulfill the start
	 * gap, the next step is the minimum to align that. It is the minimum
	 * needed to fulfill both.
	 */
	gap = vma_iter_addr(&vmi) + info->start_gap;
	gap += (info->align_offset - gap) & info->align_mask;
	tmp = vma_next(&vmi);
	/* Avoid prev check if possible */
	if (tmp && vma_test_any_mask(tmp, VMA_STARTGAP_FLAGS)) {
		if (vm_start_gap(tmp) < gap + length - 1) {
			low_limit = tmp->vm_end;
			vma_iter_reset(&vmi);
			goto retry;
		}
	} else {
		tmp = vma_prev(&vmi);
		if (tmp && vm_end_gap(tmp) > gap) {
			low_limit = vm_end_gap(tmp);
			vma_iter_reset(&vmi);
			goto retry;
		}
	}

	return gap;
}
```

两个函数合起来就是"从低到高"和"从高到低"两种找洞策略。要点:

- **`mmap_min_addr`**:内核拒绝在极低地址(默认 64 KiB)创建映射,防止 NULL 指针解引用被利用;
- **`start_gap`**:栈需要额外保留 `stack_guard_gap`(默认 256 页 = 1 MiB)的空隙,防止栈溢出到别的映射;
- **`align_mask` / `align_offset`**:大页映射需要对齐到 2 MiB;
- **`retry`**:找到的洞如果和相邻 VMA 的 gap 冲突,就把边界推过去重试。

选择哪一种由 `MMF_TOPDOWN` 决定(`generic_get_unmapped_area_topdown()`,`mm/mmap.c:752`)。

### 3.4 `munmap()`:`do_vmi_munmap()`

```text
munmap(addr, len)                      mm/mmap.c:1091
  └─ __vm_munmap(start, len, true)     mm/vma.c:3472
       └─ do_vmi_munmap(&vmi, mm, start, len, &uf, unlock)   mm/vma.c:1751
            └─ do_vmi_align_munmap()   mm/vma.c:1692
                 ├─ init_vma_munmap()
                 ├─ vms_gather_munmap_vmas()   mm/vma.c:1507
                 │    ├─ 必要时 __split_vma() 切开首尾 VMA
                 │    ├─ vma_start_write(next)
                 │    ├─ mas_store_gfp() 移到临时 maple tree
                 │    └─ vma_mark_detached()
                 ├─ vma_iter_clear_gfp()      从 mm->mm_mt 中删除
                 └─ vms_complete_munmap_vmas()  mm/vma.c:1439
                      ├─ mm->map_count -= vma_count
                      ├─ vms_clear_ptes()     清页表 + 刷 TLB
                      ├─ 扣减 total_vm / data_vm / exec_vm / stack_vm
                      ├─ remove_vma()         调 vm_ops->close、释放
                      └─ __mt_destroy()       销毁临时树
```

`do_vmi_align_munmap()`(`mm/vma.c:1692`)的关键是**两阶段提交**:

```c
	init_vma_munmap(&vms, vmi, vma, start, end, uf_unmaps, unlock);
	error = vms_gather_munmap_vmas(&vms, &mas_detach);
	if (error)
		goto gather_failed;

	error = vma_iter_clear_gfp(vmi, start, end, GFP_KERNEL);
	if (error)
		goto clear_tree_failed;

	/* Point of no return */
	if (uf)
		list_splice_tail(&uf_new_unmaps, uf);
	vms_complete_munmap_vmas(&vms, &mas_detach);
	return 0;

clear_tree_failed:
	reattach_vmas(&mas_detach);
gather_failed:
	userfaultfd_unmap_abort(&uf_new_unmaps);
	validate_mm(mm);
	return error;
```

- **gather 阶段**:把要删的 VMA 挪到一棵**栈上的临时 maple tree**(`mas_detach`),同时把它们从主树中标记为 detached;如果失败,`reattach_vmas()` 挪回去;
- **clear 阶段**:真正从 `mm->mm_mt` 中删除;
- **complete 阶段**:**不归点**。清页表、刷 TLB、减计数、释放 VMA。

`vms_gather_munmap_vmas()`(`mm/vma.c:1507`)里的一个细节值得注意:

```c
		/* Don't bother splitting the VMA if we can't unmap it anyway */
		if (vma_is_sealed(vms->vma)) {
			error = -EPERM;
			goto start_split_failed;
		}

		error = __split_vma(vms->vmi, vms->vma, vms->start, 1);
```

**sealed VMA(memfd sealing)不能被 munmap**,所以在切开之前就检查,避免"切了一半发现不能删"的回滚麻烦。

### 3.5 VMA 的合并与分裂

**合并**(`vma_merge_new_range()`,`mm/vma.c:1165`):
```c
	/* Special VMAs are unmergeable, also if no prev/next. */
	if (vma_flags_test_any_mask(&vmg->vma_flags, VMA_SPECIAL_FLAGS) ||
	    (!prev && !next))
		return NULL;

	can_merge_left = can_vma_merge_left(vmg);
	can_merge_right = !vmg->just_expand && can_vma_merge_right(vmg, can_merge_left);

	/* If we can merge with the next VMA, adjust vmg accordingly. */
	if (can_merge_right) {
		vmg->end = next->vm_end;
		vmg->target = next;
	}

	/* If we can merge with the previous VMA, adjust vmg accordingly. */
	if (can_merge_left) {
		vmg->start = prev->vm_start;
		vmg->target = prev;
		vmg->pgoff = vma_start_pgoff(prev);
		vmg->anon_pgoff = vma_start_anon_pgoff(prev);
		/* ... */
	}
```

能合并的条件(`can_vma_merge_left()` / `can_vma_merge_right()`,`mm/vma.c`):

- 标志完全一致(含 `vm_page_prot`);
- 文件相同且 `vm_pgoff` 连续,或都是匿名且 `anon_pgoff` 连续;
- 都没有 `vm_ops->close`(有 close 钩子的 VMA 不可合并);
- `anon_vma` 兼容。

`vma_expand()`(`mm/vma.c:1285`)执行实际的扩张,必要时 `dup_anon_vma()` 处理 anon_vma 链。

**分裂**(`split_vma()` / `__split_vma()`):

```c
	struct vm_area_struct *new = vm_area_dup(vma);
	/* ... */
	if (new_below)
		vma_set_range(vma, addr, vma->vm_end, ...);
	else
		vma_set_range(vma, vma->vm_start, addr, ...);
```

`mprotect()`、`madvise()`、`munmap()` 只想修改 VMA 的一部分时,都要先把它切成两/三段。`vma_modify()`(`mm/vma.c:1789`)是统一入口:

```c
	/* First, try to merge. */
	merged = vma_merge_existing_range(vmg);
	if (merged)
		return merged;
	/* ... */
	/* Split any preceding portion of the VMA. */
	if (vma->vm_start < start) {
		int err = split_vma(vmg->vmi, vma, start, 1);
		if (err)
			return ERR_PTR(err);
	}

	/* Split any trailing portion of the VMA. */
	if (vma->vm_end > end) {
		int err = split_vma(vmg->vmi, vma, end, 0);
		if (err)
			return ERR_PTR(err);
	}
```

**先试合并,不行才分裂** —— 和 `mmap()` 的顺序一致。

### 3.6 `mprotect()`:`change_protection()`

```text
mprotect(start, len, prot)                mm/mprotect.c:1020
  └─ do_mprotect_pkey(start, len, prot, -1)   mm/mprotect.c:871
       └─ 遍历 [start, end) 内的每个 VMA:
            └─ mprotect_fixup()           mm/mprotect.c:760
                 ├─ vma_is_sealed() 检查
                 ├─ may_expand_vm() 记账检查
                 ├─ vma_modify_flags()    合并或分裂 VMA
                 ├─ vma_start_write()
                 ├─ vma_overwrite_flags()
                 ├─ vma_set_page_prot()
                 └─ change_protection()   mm/mprotect.c:686
                      └─ change_pte_range()  mm/mprotect.c:331
                           └─ pte_modify() 改页表项 + flush_tlb_range()
```

`mprotect_fixup()` 的一个重要判断:

```c
	if (vma_flags_same_pair(&old_vma_flags, &new_vma_flags)) {
		*pprev = vma;
		return 0;
	}
```

**标志没变就直接返回**,不做任何页表操作。这是 `mprotect()` 的常见情况(比如对已经是只读的区域再 `mprotect(PROT_READ)`)。

`vma_set_page_prot()`(`mm/mmap.c:81`)负责把 `flags` 翻译成 `pgprot_t`:

```c
void vma_set_page_prot(struct vm_area_struct *vma)
{
	vma_flags_t vma_flags = vma->flags;
	pgprot_t vm_page_prot;

	vm_page_prot = vma_pgprot_modify(vma->vm_page_prot, vma_flags);
	if (vma_wants_writenotify(vma, vm_page_prot)) {
		vma_flags_clear(&vma_flags, VMA_SHARED_BIT);
		vm_page_prot = vma_pgprot_modify(vm_page_prot, vma_flags);
	}
	/* remove_protection_ptes reads vma->vm_page_prot without mmap_lock */
	WRITE_ONCE(vma->vm_page_prot, vm_page_prot);
}
```

`vma_wants_writenotify()` 是一个微妙但重要的优化:对于**共享文件映射**,如果文件系统需要"页被写时通知"(用于 dirty tracking),内核会**故意把 PTE 设为只读**,让第一次写触发缺页 → `page_mkwrite()` → 文件系统标记页为脏。

### 3.7 `mremap()`:移动与扩容

```c
/* mm/mremap.c:2022 */
static unsigned long do_mremap(struct vma_remap_struct *vrm)
{
	struct mm_struct *mm = current->mm;
	unsigned long res;
	bool failed;

	vrm->old_len = PAGE_ALIGN(vrm->old_len);
	vrm->new_len = PAGE_ALIGN(vrm->new_len);

	res = check_mremap_params(vrm);
	if (res)
		return res;

	if (mmap_write_lock_killable(mm))
		return -EINTR;
	vrm->mmap_locked = true;

	if (!check_map_count_against_split_early(vrm)) {
		mmap_write_unlock(mm);
		return -ENOMEM;
	}

	if (vrm_move_only(vrm)) {
		res = remap_move(vrm);
	} else {
		vrm->vma = vma_lookup(current->mm, vrm->addr);
		res = check_prep_vma(vrm);
		if (res)
			goto out;

		/* Actually execute mremap. */
		res = vrm_implies_new_addr(vrm) ? mremap_to(vrm) : mremap_at(vrm);
	}
	/* ... */
}
```

四种模式:

| 模式 | 条件 | 动作 |
| ---- | ---- | ---- |
| 原地扩容 | `new_len > old_len` 且右侧有空间 | `vma_expand()`,`mremap_at()` |
| 原地缩容 | `new_len < old_len` | 切掉尾部并 `munmap` |
| 移动 | `MREMAP_MAYMOVE` | `mremap_to()`:建新 VMA、`move_page_tables()` 搬页表、删旧 VMA |
| 固定地址 | `MREMAP_FIXED` | 必须提供 `new_addr`,先解除该区间旧映射 |

`move_page_tables()`(`mm/mremap.c:790`)是最精妙的部分:它**搬的是页表项而不是页**——如果新旧地址在同一个 PMD 内,甚至可以直接搬整个 PMD 表(`move_normal_pmd()`,`mm/mremap.c:357`),把 512 个 PTE 的复制变成一次指针赋值。

### 3.8 `madvise()`:给内核提建议

```c
/* mm/madvise.c:2007 */
int do_madvise(struct mm_struct *mm, unsigned long start, size_t len_in, int behavior)
```

`madvise()` 不改变映射本身,只是调整内核的行为。常用行为(`include/uapi/asm-generic/mman-common.h`):

| 行为 | 含义 |
| ---- | ---- |
| `MADV_NORMAL` | 默认 |
| `MADV_RANDOM` | 随机访问,禁用 readahead |
| `MADV_SEQUENTIAL` | 顺序访问,激进 readahead |
| `MADV_WILLNEED` | 马上要访问,预读 |
| `MADV_DONTNEED` | 不再需要,丢弃(匿名页丢弃后读到全零) |
| `MADV_FREE` | 惰性释放:内存紧张时才回收,期间内容可能变 |
| `MADV_DONTFORK` / `MADV_DOFORK` | fork 时不复制 / 恢复制 |
| `MADV_WIPEONFORK` / `MADV_KEEPONFORK` | fork 后子进程看到全零 |
| `MADV_HUGEPAGE` / `MADV_NOHUGEPAGE` | 启用/禁用 THP |
| `MADV_MERGEABLE` / `MADV_UNMERGEABLE` | 启用/禁用 KSM |
| `MADV_COLD` / `MADV_PAGEOUT` | 降冷 / 直接回收 |
| `MADV_POPULATE_READ` / `MADV_POPULATE_WRITE` | **预填页表**(不真正分配页) |
| `MADV_COLLAPSE` | 同步把 PTE 塌缩成 PMD 大页 |
| `MADV_DONTDUMP` / `MADV_DODUMP` | 从 core dump 中排除/包含 |
| `MADV_GUARD_INSTALL` / `MADV_GUARD_REMOVE` | 在区间上装"访问即 SIGSEGV"的守卫 |

`MADV_POPULATE_*` 与 `MAP_POPULATE` 的区别:`MAP_POPULATE` 在 `mmap()` 时同步预填,`MADV_POPULATE_*` 可以事后按需调用,且**返回实际填充的页数**。

### 3.9 `fork()`:`dup_mmap()`

```c
/* mm/mmap.c:1708 */
__latent_entropy int dup_mmap(struct mm_struct *mm, struct mm_struct *oldmm)
{
	struct vm_area_struct *mpnt, *tmp;
	int retval;
	unsigned long charge = 0;
	LIST_HEAD(uf);
	VMA_ITERATOR(vmi, mm, 0);

	mmap_assert_write_locked(oldmm);
	flush_cache_dup_mm(oldmm);
	uprobe_dup_mmap(oldmm, mm);
	/*
	 * Not linked in yet - no deadlock potential:
	 */
	mmap_write_lock_nested(mm, SINGLE_DEPTH_NESTING);

	/* No ordering required: file already has been exposed. */
	dup_mm_exe_file(mm, oldmm);

	/* Use __mt_dup() to efficiently build an identical maple tree. */
	retval = __mt_dup(&oldmm->mm_mt, &mm->mm_mt, GFP_KERNEL);
	if (unlikely(retval))
		goto out;

	mt_clear_in_rcu(vmi.mas.tree);
	for_each_vma(vmi, mpnt) {
		struct file *file;

		retval = vma_start_write_killable(mpnt);
		if (retval < 0)
			goto loop_out;
		if (vma_test(mpnt, VMA_DONTCOPY_BIT)) {
			retval = vma_iter_clear_gfp(&vmi, mpnt->vm_start,
						    mpnt->vm_end, GFP_KERNEL);
			if (retval)
				goto loop_out;

			vm_stat_account(mm, mpnt->vm_flags, -vma_pages(mpnt));
			continue;
		}
		/* ... 记账检查 ... */
		tmp = vm_area_dup(mpnt);
		if (!tmp)
			goto fail_nomem;
		/* ... */
		vma_start_write(tmp);
		vma_clear_flags_mask(tmp, VMA_LOCKED_MASK);
		/* ... */
		vma_iter_bulk_store(&vmi, tmp);

		mm->map_count++;

		if (tmp->vm_ops && tmp->vm_ops->open)
			tmp->vm_ops->open(tmp);
		/* ... 文件映射挂到 i_mmap ... */
		if (!vma_test(tmp, VMA_WIPEONFORK_BIT))
			retval = copy_page_range(tmp, mpnt);
		/* ... */
	}
	/* ... */
}
```

关键步骤:

1. **`__mt_dup()`**:一次性复制整棵 maple tree(结构),比逐个插入快得多;
2. **`mt_clear_in_rcu()`**:复制期间关闭 RCU,因为 `vm_area_dup()` 会分配内存,可能睡眠;
3. **逐个 VMA**:`vm_area_dup()` 复制、处理 `VM_DONTCOPY`、`VM_WIPEONFORK`、NUMA 策略、userfaultfd;
4. **`copy_page_range()`**:复制页表项并写保护(这是 COW 的基础,见 [11-mm-page-table.md](./11-mm-page-table.md) 的 3.6 节);
5. 最后 `mt_set_in_rcu()` 恢复。

### 3.10 `exit_mmap()`:地址空间的终结

```c
/* mm/mmap.c:1288 */
void exit_mmap(struct mm_struct *mm)
{
	struct mmu_gather tlb;
	struct vm_area_struct *vma;
	unsigned long nr_accounted = 0;
	VMA_ITERATOR(vmi, mm, 0);
	struct unmap_desc unmap;

	/* mm's last user has gone, and its about to be pulled down */
	mmu_notifier_release(mm);

	mmap_read_lock(mm);
	arch_exit_mmap(mm);

	vma = vma_next(&vmi);
	if (!vma) {
		/* Can happen if dup_mmap() received an OOM */
		mmap_read_unlock(mm);
		mmap_write_lock(mm);
		goto destroy;
	}

	unmap_all_init(&unmap, &vmi, vma);
	flush_cache_mm(mm);
	tlb_gather_mmu_fullmm(&tlb, mm);
	/* update_hiwater_rss(mm) here? but nobody should be looking */
	/* Use ULONG_MAX here to ensure all VMAs in the mm are unmapped */
	unmap_vmas(&tlb, &unmap);
	mmap_read_unlock(mm);

	/*
	 * Set MMF_OOM_SKIP to hide this task from the oom killer/reaper
	 * because the memory has been already freed.
	 */
	mm_flags_set(MMF_OOM_SKIP, mm);
	mmap_write_lock(mm);
	unmap.mm_wr_locked = true;
	mt_clear_in_rcu(&mm->mm_mt);
	unmap_pgtable_init(&unmap, &vmi);
	free_pgtables(&tlb, &unmap);
	tlb_finish_mmu(&tlb);
	/* ... */
	nr_accounted = tear_down_vmas(mm, &vmi, vma, ULONG_MAX);

destroy:
	__mt_destroy(&mm->mm_mt);
	trace_exit_mmap(mm);
	mmap_write_unlock(mm);
	vm_unacct_memory(nr_accounted);
}
```

注意这里的**锁降级技巧**:

1. 先持**读锁**做 `unmap_vmas()`(清页表 + 刷 TLB),因为这一步可能很慢,不希望阻塞 `mmap_lock` 的其它读者(其实此时 `mm_users == 0`,不会有真正的读者,但保持一致性);
2. 再换成**写锁**做 `free_pgtables()` 和 `tear_down_vmas()`,因为这两步要修改树。

### 3.11 栈的自动增长

```c
/* mm/vma.c:3399 */
int expand_downwards(struct vm_area_struct *vma, unsigned long address)
{
	struct mm_struct *mm = vma->vm_mm;
	struct vm_area_struct *prev;
	int error = 0;

	address &= PAGE_MASK;
	if (address < mmap_min_addr)
		return -EPERM;

	/* Enforce stack_guard_gap */
	prev = vma_find(&vmi, vma->vm_start);
	if (prev) {
		/* ... */
	}
	/* ... */
			error = acct_stack_growth(vma, size, grow);
	/* ... */
}
```

栈 VMA 带 `VM_GROWSDOWN`(x86)标志,访问低于 `vm_start` 的地址时,缺页处理程序会调用 `expand_downwards()`:

1. 检查 `address >= mmap_min_addr`;
2. 检查与下一个 VMA 之间是否有 `stack_guard_gap` 的间隔;
3. `acct_stack_growth()` 检查 `RLIMIT_STACK` 和 `may_expand_vm()`;
4. 通过后 `vma->vm_start = address`,`vm_stat_account()` 更新。

如果栈的增长撞上了别的映射(典型的栈溢出攻击或无限递归),就返回 `-EPERM`/`-ENOMEM`,进程收到 `SIGSEGV`。

## 4. 关键代码走读

### 4.1 `mm/vma.c:1165(vma_merge_new_range)`:合并的完整判定

见 3.5 的代码。这里说明合并判定的实际实现:

```c
/* mm/vma.c:469 */
static bool can_vma_merge_left(struct vma_merge_struct *vmg)
{
	return vmg->prev && vmg->prev->vm_end == vmg->start &&
		can_vma_merge_after(vmg);
}

/* mm/vma.c:483 */
static bool can_vma_merge_right(struct vma_merge_struct *vmg,
				bool can_merge_left)
{
	struct vm_area_struct *next = vmg->next;
	struct vm_area_struct *prev;

	if (!next || vmg->end != next->vm_start || !can_vma_merge_before(vmg))
		return false;

	if (!can_merge_left)
		return true;
	/* ... */
}
```

合并需要同时满足:

| 条件 | 原因 |
| ---- | ---- |
| `vm_flags` 相同 | 不同权限的 VMA 合并会破坏 `mprotect` 语义 |
| `vm_pgoff` / `anon_pgoff` 连续 | 保证线性偏移关系成立 |
| `vm_file` 相同 | 不同文件不能共享一个 VMA |
| 没有 `vm_ops->close` | 有 close 钩子的 VMA 生命周期受驱动控制 |
| `anon_vma` 兼容 | 否则反向映射链会断裂 |

`can_vma_merge_right()` 额外需要一个 `can_merge_left` 参数:如果左右两侧都能合并(即"吞掉中间"),则必须额外检查左右两个 VMA 的 `anon_vma` 是否兼容。

### 4.2 `mm/vma.c:1692(do_vmi_align_munmap)`:两阶段提交

见 3.4 的代码。三个要点:

1. **`mas_detach` 是栈上的临时 maple tree**。这意味着 `munmap()` 期间被摘下的 VMA 仍然可被访问,便于回滚;
2. **`vma_mark_detached()`** 让并发的 `lock_vma_under_rcu()` 能发现"这个 VMA 正在消失",从而重试而不是返回错误;
3. **`vms_complete_munmap_vmas()` 里 `vms_clear_ptes()` 在 `remove_vma()` 之前**——必须先清页表、刷 TLB,再释放 VMA,否则会出现"页表还指向已释放的 VMA"的窗口。

### 4.3 `mm/vma.c:1507(vms_gather_munmap_vmas)`:计数与分类

```c
		vms->nr_pages += nrpages;
		if (vma_test(next, VMA_LOCKED_BIT))
			vms->locked_vm += nrpages;

		if (vma_test(next, VMA_ACCOUNT_BIT))
			vms->nr_accounted += nrpages;

		if (is_exec_mapping(next->vm_flags))
			vms->exec_vm += nrpages;
		else if (is_stack_mapping(next->vm_flags))
			vms->stack_vm += nrpages;
		else if (is_data_mapping_vma_flags(&next->flags))
			vms->data_vm += nrpages;
```

`mm_struct` 的分类计数必须**精确对应**:`total_vm`、`locked_vm`、`exec_vm`、`stack_vm`、`data_vm`。这些数字出现在 `/proc/pid/status` 中(`VmSize`、`VmStk`、`VmExe`、`VmLib`、`VmData`),也是 `RLIMIT_AS` 的判定依据。

### 4.4 `mm/mmap.c:81(vma_set_page_prot)`:从标志到页保护

见 3.6 的代码。这里补充 `vma_wants_writenotify()` 的作用:

```c
static inline bool vma_wants_writenotify(struct vm_area_struct *vma, pgprot_t vm_page_prot)
{
	/* ... */
	/* If it's a private mapping, no need for writenotify */
	if (!vma_test(vma, VMA_SHARED_BIT))
		return false;
	/* ... 文件系统的 needs_... 判断 ... */
}
```

对于**共享文件映射**,如果文件系统需要"写时通知",就把 PTE 设为只读。这样第一次写会触发 `page_mkwrite()` → `folio_mark_dirty()`,保证页缓存与磁盘的一致性。这是 `mmap()` 写文件与 `write()` 系统调用**语义不同**的根源之一。

### 4.5 `mm/mmap.c:1708(dup_mmap)`:树复制与 RCU

```c
	/* Use __mt_dup() to efficiently build an identical maple tree. */
	retval = __mt_dup(&oldmm->mm_mt, &mm->mm_mt, GFP_KERNEL);
	if (unlikely(retval))
		goto out;

	mt_clear_in_rcu(vmi.mas.tree);
	for_each_vma(vmi, mpnt) {
		/* ... */
		tmp = vm_area_dup(mpnt);
		/* ... */
	}
```

- **`__mt_dup()` 复制的是树的结构,不是 VMA 内容**。VMA 对象随后逐个 `vm_area_dup()`;
- **`mt_clear_in_rcu()` 是必须的**:因为 `vm_area_dup()` 会调用 `kmem_cache_alloc()` 可能睡眠,而 maple tree 的 RCU 模式不允许写者在遍历时睡眠;
- **`vma_start_write_killable(mpnt)`** 让父进程的 VMA 在复制期间不会被其它线程修改。

## 5. 配置与开关

| Kconfig | 默认 | 影响 | 位置 |
| ------- | ---- | ---- | ---- |
| `CONFIG_MMU` | 依架构 | 关闭后走 `mm/nommu.c`,VMA 语义完全不同(没有页表) | `arch/Kconfig` |
| `CONFIG_PER_VMA_LOCK` | y | 启用 per-VMA 锁,缺页快路径不争 `mmap_lock` | `mm/Kconfig:1436` |
| `CONFIG_ANON_VMA_NAME` | y | 支持 `prctl(PR_SET_VMA, PR_SET_VMA_ANON_NAME)` 给匿名映射命名 | `mm/Kconfig` |
| `CONFIG_NUMA` | 依配置 | VMA 级 NUMA 策略(`vm_policy`) | `mm/Kconfig` |
| `CONFIG_NUMA_BALANCING` | 可选 | VMA 的 `numab_state`,自动迁移到本地节点 | `mm/Kconfig` |
| `CONFIG_SWAP` | 依配置 | VMA 的 `swap_readahead_info` | `mm/Kconfig` |
| `CONFIG_MEMFD_SEAL` / `CONFIG_64BIT` | 依配置 | `VM_SEALED` 与 memfd sealing | `mm/Kconfig` |
| `CONFIG_HAVE_ARCH_COMPAT_MMAP_BASES` | 依架构 | 32 位兼容布局(`mmap_compat_base`) | `arch/Kconfig` |
| `CONFIG_ARCH_WANT_DEFAULT_TOPDOWN_MMAP_LAYOUT` | 依架构 | 默认自顶向下分配 | `arch/Kconfig` |
| `CONFIG_DEBUG_VM_MAPLE_TREE` | 调试 | `munmap()` 时校验没有 VMA 丢失 | `mm/Kconfig.debug` |
| `CONFIG_MULTIARCH` / `CONFIG_ARCH_HAS_ELF_RANDOMIZE` | 依架构 | `arch_rnd()` 的 ASLR 随机化 | `arch/Kconfig` |
| `CONFIG_STACK_GROWSUP` | 依架构 | 栈向上增长(少数架构如 parisc) | `arch/Kconfig` |
| `CONFIG_MEM_SOFT_DIRTY` | 可选 | `VM_SOFTDIRTY` 与 checkpoint/restore | `mm/Kconfig:1131` |
| `CONFIG_USERFAULTFD` | y | `VM_UFFD_*` 标志与 `userfaultfd()` | `mm/Kconfig` |
| `CONFIG_KSM` | 可选 | `MADV_MERGEABLE`、`MMF_VM_MERGEABLE` | `mm/Kconfig` |
| `CONFIG_TRANSPARENT_HUGEPAGE` | 可选 | `VM_HUGEPAGE`、khugepaged 的 VMA 注册 | `mm/Kconfig:835` |
| `CONFIG_ARCH_HAS_USER_SHADOW_STACK` | 依架构 | `VM_SHADOW_STACK` | `arch/Kconfig` |

运行期开关:

| 开关 | 位置 | 作用 |
| ---- | ---- | ---- |
| `/proc/sys/vm/max_map_count` | `mm/mmap.c` | VMA 个数上限(默认 65530) |
| `/proc/sys/vm/mmap_min_addr` | `mm/mmap.c` | 最低可映射地址(默认 65536) |
| `/proc/sys/vm/legacy_va_layout` | `mm/mmap.c` | 强制自底向上的 mmap 布局 |
| `/proc/sys/kernel/randomize_va_space` | `mm/mmap.c` | ASLR 级别(0/1/2) |
| `/proc/sys/vm/stack_guard_gap` | `mm/mmap.c:955` | 栈与相邻映射的最小间隔(默认 256 页) |
| `/proc/sys/vm/overcommit_memory` / `overcommit_ratio` | `mm/util.c` | `may_expand_vm()` 的记账策略 |
| `/proc/<pid>/maps` | `fs/proc/task_mmu.c:496` | 每个区域的起止、权限、偏移、设备/inode、路径 |
| `/proc/<pid>/smaps` | `fs/proc/task_mmu.c` | 每个区域的 RSS/PSS/匿名页/锁定页等 |
| `/proc/<pid>/map_files/` | `fs/proc/task_mmu.c` | 每个文件映射对应的文件 |
| `/proc/<pid>/status` | `fs/proc/task_mmu.c` | `VmSize`/`VmStk`/`VmExe`/`VmData`/`VmPTE` |

`/proc/pid/maps` 的输出格式(`show_map_vma()`,`fs/proc/task_mmu.c:496`):

```text
地址范围                 权限  偏移      设备   inode  路径
00400000-00401000         r--p  00000000 08:01  12345  /usr/bin/a.out
00401000-00402000         r-xp  00001000 08:01  12345  /usr/bin/a.out
00402000-00403000         r--p  00002000 08:01  12345  /usr/bin/a.out
00403000-00404000         rw-p  00002000 08:01  12345  /usr/bin/a.out
00404000-00405000         rw-p  00000000 00:00      0  [heap]
7f...000-7f...000         r--p  00000000 08:01  67890  /usr/lib/libc.so.6
7ffd...000-7ffd...000    rw-p  00000000 00:00      0  [stack]
7ffd...000-7ffd...000    r--p  00000000 00:00      0  [vvar]
7ffd...000-7ffd...000    r-xp  00000000 00:00      0  [vdso]
```

权限字段的 `p` 表示私有(`MAP_PRIVATE`),`s` 表示共享(`MAP_SHARED`)。

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph VM["虚拟内存"]
        MM["mm_struct"]
        VMA["vm_area_struct"]
        MT["maple tree"]
        LOCK["mmap_lock / per-VMA lock"]
    end
    SYSCALL["mmap / munmap / mprotect<br/>mremap / madvise / brk"] --> MM
    MM --> VMA
    VMA --> MT
    MT --> LOCK
    FAULT["缺页异常<br/>arch/x86/mm/fault.c"] -->|lock_vma_under_rcu| VMA
    FAULT -->|handle_mm_fault| PT["页表 mm/memory.c"]
    PT -->|pte_offset_map_lock| LOCK
    RMAP["rmap mm/rmap.c"] -->|anon_vma / i_mmap| VMA
    FORK["fork / exit<br/>kernel/fork.c"] --> MM
    SWAP["swap / reclaim"] -->|VMA 判定可回收| VMA
    THP["THP mm/huge_memory.c"] -->|VMA 注册 khugepaged| VMA
    UFFD["userfaultfd"] -->|VM_UFFD_*| VMA
    PROC["/proc/pid/maps"] --> MT
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| 页表(`mm/memory.c`) | 下游 | 缺页时用 VMA 的 `vm_page_prot` 和 `vm_ops->fault` 填页表 |
| rmap(`mm/rmap.c`) | 双向 | `anon_vma` / `i_mmap` 让 `struct page` 找到所有映射它的 VMA |
| fork/exit(`kernel/fork.c`) | 生命周期 | `dup_mmap()` 复制树,`exit_mmap()` 销毁 |
| swap/vmscan | 消费者 | 用 `vma->vm_flags` 判断页是否可回收(如 `VM_LOCKED` 不可) |
| THP(`mm/huge_memory.c`) | 优化 | `khugepaged_enter_vma()` 把 VMA 注册给 khugepaged |
| userfaultfd | 扩展 | `VM_UFFD_MISSING`/`VM_UFFD_WP` 让缺页转发给用户态 |
| KSM | 去重 | `MADV_MERGEABLE` 设置 `MMF_VM_MERGEABLE` |
| `/proc/pid/maps` | 观测 | 遍历 maple tree 输出每个 VMA |
| OOM killer | 兜底 | 用 `mm->total_vm`、`rss_stat[]` 评估进程的内存占用 |

与现有文档的关系:

- 页表的建立、缺页填充的细节见 [11-mm-page-table.md](./11-mm-page-table.md);
- 物理页的来源见 [12-mm-buddy.md](./12-mm-buddy.md);
- `mm_struct` 在 `task_struct` 中的位置见 [06-task-struct.md](../process/06-task-struct.md);
- fork 时的整体流程见 [04-process.md](../process/04-process.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/process_addrs.rst` —— 进程地址空间的布局与 VMA
- `Documentation/mm/page_tables.rst` —— 页表(与 VMA 的对应关系)
- `Documentation/mm/page_reclaim.rst` —— 回收与 VMA 的交互
- `Documentation/mm/transhuge.rst` —— THP 与 VMA 标志
- `Documentation/mm/numa.rst` —— NUMA 策略与 `vm_policy`
- `Documentation/mm/mmu_notifier.rst` —— `mmu_notifier` 与 VMA 生命周期
- `Documentation/admin-guide/mm/concepts.rst` —— 内存管理概念总览
- `Documentation/admin-guide/sysctl/vm.rst` —— `max_map_count`、`mmap_min_addr` 等
- `Documentation/arch/x86/x86_64/mm.rst` —— x86_64 的地址空间布局
- `Documentation/arch/x86/x86_64/5level-paging.rst` —— 5 级页表与地址空间大小

### 相关文档

- [11-mm-page-table.md](./11-mm-page-table.md) —— 页表:VMA 的"意图"如何变成 PTE
- [12-mm-buddy.md](./12-mm-buddy.md) —— 伙伴系统:物理页的来源
- [06-task-struct.md](../process/06-task-struct.md) —— `task_struct` 中的 `mm` / `active_mm`
- [04-process.md](../process/04-process.md) —— fork/exit 时的地址空间处理
