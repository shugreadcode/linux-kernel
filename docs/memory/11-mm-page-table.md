# 11 页表:虚拟地址翻译与页表生命周期

> **对应源码**:`include/linux/pgtable.h`、`include/linux/mm_types.h`、`mm/memory.c`、`mm/pgtable-generic.c`、`mm/mmu_gather.c`、`arch/x86/include/asm/pgtable_types.h`、`arch/x86/include/asm/pgtable_64_types.h`、`arch/x86/include/asm/pgtable.h`、`arch/x86/mm/pgtable.c`、`arch/x86/mm/fault.c`
> **内核版本**:v7.3.9

## 1. 概述

页表(page table)是 CPU 把**虚拟地址**翻译成**物理地址**所用的数据结构。它由两方共同维护:

- **硬件**:规定页表项(PTE)的位域格式、级数、每级项数,并在访存时自动遍历页表(page walk);
- **内核**:负责在合适的时候**建立**(进程创建)、**填充**(缺页)、**修改**(mprotect/madvise)、**复制**(fork)和**拆除**(munmap/exit)这些表。

Linux 在软件层面统一使用一套**五级命名**的抽象:`PGD → P4D → PUD → PMD → PTE`,再由各架构把它映射到硬件真正的级数。级数不足时通过"折叠(fold)"把中间层变成空壳,因此通用代码不需要关心底层是 2 级还是 5 级。

页表在内核中的位置与入口:

| 事件 | 入口 | 说明 |
| ---- | ---- | ---- |
| 进程创建 | `kernel/fork.c:581(mm_alloc_pgd)` → `pgd_alloc()` | 每个进程一份顶级页表 |
| 地址翻译(软件视角) | `pgd_offset()` → `p4d_offset()` → `pud_offset()` → `pmd_offset()` → `pte_offset_map_lock()` | 缺页、GUP、rmap 都走这条链 |
| 缺页填充 | `arch/x86/mm/fault.c:1492(exc_page_fault)` → `mm/memory.c:6909(handle_mm_fault)` | 真正写页表项的地方 |
| 拆除 | `mm/mmap.c:1288(exit_mmap)` → `unmap_vmas()` → `free_pgtables()` | 逆序释放 |
| 复制 | `kernel/fork.c:1535(dup_mmap)` → `copy_page_range()` | 父子共享物理页,COW 写保护 |

一句话:**页表是"内存管理"与"CPU 地址翻译"之间的唯一契约**,其它子系统(rmap、THP、GUP、mprotect)最终都要落到"改某个页表项"上。

## 2. 关键数据结构

### 2.1 五级命名类型与折叠

通用代码使用五组"薄包装"类型,每个类型只包含一个 `unsigned long`:

```c
/* arch/x86/include/asm/pgtable_types.h:293-295 */
typedef struct pgprot { pgprotval_t pgprot; } pgprot_t;
typedef struct { pgdval_t pgd; } pgd_t;
```

| 类型 | 含义 | x86 定义位置 | 项数(`PTRS_PER_*`) |
| ---- | ---- | ------------ | ------------------ |
| `pgd_t` | Page Global Directory,顶级目录 | `arch/x86/include/asm/pgtable_types.h:295` | 512 |
| `p4d_t` | 第 4 级,仅在 5 级页表时存在 | `arch/x86/include/asm/pgtable_types.h:342` | 512 |
| `pud_t` | Page Upper Directory | `arch/x86/include/asm/pgtable_types.h:368` | 512 |
| `pmd_t` | Page Middle Directory | `arch/x86/include/asm/pgtable_64_types.h:20` | 512 |
| `pte_t` | Page Table Entry,叶子项 | `arch/x86/include/asm/pgtable_64_types.h:19` | 512 |

x86 用条件编译决定哪几级是"真"的:

```c
/* arch/x86/include/asm/pgtable_types.h:341-366 */
#if CONFIG_PGTABLE_LEVELS > 4
typedef struct { p4dval_t p4d; } p4d_t;
/* ... */
#else
#include <asm-generic/pgtable-nop4d.h>      /* 折叠:p4d 就是 pgd */
#endif
```

折叠头文件(`include/asm-generic/pgtable-nop4d.h`、`-nopud.h`、`-nopmd.h`)会定义 `__PAGETABLE_P4D_FOLDED` 等宏,并把 `PTRS_PER_P4D` 设为 1,让上一层的访问函数直接"穿过"这一层。通用层对此有编译期断言:

```c
/* include/linux/pgtable.h:21-24 */
#if 5 - defined(__PAGETABLE_P4D_FOLDED) - defined(__PAGETABLE_PUD_FOLDED) - \
	defined(__PAGETABLE_PMD_FOLDED) != CONFIG_PGTABLE_LEVELS
#error CONFIG_PGTABLE_LEVELS is not consistent with __PAGETABLE_{P4D,PUD,PMD}_FOLDED
#endif
```

> **注意(x86 特例)**:`CONFIG_PGTABLE_LEVELS` 在 x86_64 上恒为 5(`arch/x86/Kconfig:432`),所以 `__PAGETABLE_P4D_FOLDED` **不会**被定义。P4D 层是否真的存在由运行期 `pgtable_l5_enabled()` 决定,通过下面几处"运行期折叠"实现:
> - `arch/x86/include/asm/pgtable.h:1124(p4d_offset)` —— 未开 LA57 时直接返回 `(p4d_t *)pgd`;
> - `arch/x86/include/asm/pgtable.h:1144(pgd_none)` —— 未开 LA57 时恒返回 0,于是 `p4d_alloc()` 的快速路径永远不成立,**不会**为折叠层白白分配页;
> - `arch/x86/include/asm/pgalloc.h:132(pgd_populate)` —— 未开 LA57 时是空操作。
>
> arm64 则是**编译期**折叠:`arch/arm64/Kconfig:364` 按页大小与 `ARM64_VA_BITS` 算出 `PGTABLE_LEVELS`,`arch/arm64/include/asm/pgtable-types.h:44-50` 据此包含对应的 nop 头文件。

### 2.2 页表项的位域(x86)

页表项 = **物理页帧号(PFN)| 标志位**。x86 的 `PTE_PFN_MASK` 取出 PFN 部分,其余都是标志:

```c
/* arch/x86/include/asm/pgtable_types.h:9-24 */
#define _PAGE_BIT_PRESENT	0	/* is present */
#define _PAGE_BIT_RW		1	/* writeable */
#define _PAGE_BIT_USER		2	/* userspace addressable */
#define _PAGE_BIT_PWT		3	/* page write through */
#define _PAGE_BIT_PCD		4	/* page cache disabled */
#define _PAGE_BIT_ACCESSED	5	/* was accessed (raised by CPU) */
#define _PAGE_BIT_DIRTY		6	/* was written to (raised by CPU) */
#define _PAGE_BIT_PSE		7	/* 4 MB (or 2MB) page */
#define _PAGE_BIT_PAT		7	/* on 4KB pages */
#define _PAGE_BIT_GLOBAL	8	/* Global TLB entry PPro+ */
/* ... */
#define _PAGE_BIT_NX		63	/* No execute: only valid after cpuid check */
```

| 位 | 名称 | 含义 | 由谁置位 |
| -- | ---- | ---- | -------- |
| 0 | `_PAGE_PRESENT` | 该项有效,可参与翻译 | 软件 |
| 1 | `_PAGE_RW` | 可写 | 软件 |
| 2 | `_PAGE_USER` | 用户态可访问(ring 3) | 软件 |
| 3/4 | `_PAGE_PWT`/`_PAGE_PCD` | 缓存类型 | 软件 |
| 5 | `_PAGE_ACCESSED` | 被访问过(age 用) | **硬件自动置位**,软件清除 |
| 6 | `_PAGE_DIRTY` | 被写过(回写用) | **硬件自动置位**,软件清除 |
| 7 | `_PAGE_PSE` | 大页(2 MiB/1 GiB)叶子 | 软件 |
| 8 | `_PAGE_GLOBAL` | 全局 TLB 项 | 软件 |
| 9–11 | `_PAGE_SOFTW1..3` | 软件专用:`_PAGE_SPECIAL`、`_PAGE_UFFD`、`_PAGE_SOFT_DIRTY` | 软件 |
| 12 | `_PAGE_PAT_LARGE` | 大页的 PAT | 软件 |
| 59–62 | `_PAGE_PKEY_BIT0..3` | 保护键(pkey) | 软件 |
| 63 | `_PAGE_NX` | 不可执行 | 软件 |

三个容易踩的坑:

1. **中间层项不是"权限"而是"指向下一级表"**。中间层只允许 `_PAGE_PRESENT`、`_PAGE_PWT`、`_PAGE_PCD` 和少量软件位(`PGD_ALLOWED_BITS`,`arch/x86/include/asm/pgtable_types.h:317`),其余必须为 0。x86 用 `_PAGE_TABLE` 描述中间层项(`arch/x86/include/asm/pgtable_types.h:221`):
   ```c
   #define _PAGE_TABLE		 (__PP|__RW|_USR|___A|   0|___D|   0|   0| _ENC)
   ```
   注意 `_USR` 也被置位了,所以校验中间层项时必须把 `_PAGE_USER` 排除在外 —— `pgd_bad()` 开头就是 `unsigned long ignore_flags = _PAGE_USER;`(`arch/x86/include/asm/pgtable.h:1133`),否则合法的页表项会被误判为 `bad`。

2. **`pte_modify()` 只保留 `_PAGE_CHG_MASK` 内的位**(`arch/x86/include/asm/pgtable_types.h:151-156`):PFN、缓存位、`_PAGE_SPECIAL`、A/D、soft-dirty、uffd。其它位(NX、USER、GLOBAL……)一律按新的 `pgprot` 重来。所以 mprotect 的语义是"只换保护位,不动 PFN"。

3. **PROTNONE 复用 `_PAGE_GLOBAL` 位**(`arch/x86/include/asm/pgtable_types.h:37`)。`pte_present()` 因此不是只看 bit 0,而是:
   ```c
   /* arch/x86/include/asm/pgtable.h:959 */
   static inline int pte_present(pte_t a)
   {
   	return pte_flags(a) & (_PAGE_PRESENT | _PAGE_PROTNONE);
   }
   ```
   `PROT_NONE` 映射的 PTE 是"present 但不可访问",用于 NUMA balancing、userfaultfd-write-protect 等"记录但拒绝访问"的场景。

### 2.3 `struct ptdesc`:页表页的描述符

页表页本身也是一页内存,内核用一个覆盖在 `struct page` 之上的联合体来描述它:

```c
/* include/linux/mm_types.h:576 */
struct ptdesc {
	memdesc_flags_t pt_flags;
	union {
		struct rcu_head pt_rcu_head;
		struct list_head pt_list;
		struct { unsigned long _pt_pad_1; pgtable_t pmd_huge_pte; };
	};
	unsigned long __page_mapping;
	union {
		pgoff_t pt_index;
		struct mm_struct *pt_mm;
		atomic_t pt_frag_refcount;
		/* ... */
	};
	union {
		unsigned long _pt_pad_2;
#if ALLOC_SPLIT_PTLOCKS
		spinlock_t *ptl;
#else
		spinlock_t ptl;
#endif
	};
	/* ... */
};
```

关键点:

- `ptl` 是**页表锁**。`CONFIG_SPLIT_PTE_PTLOCKS` 打开时每个 PTE 页一把锁(多线程缺页不再争 `mm->page_table_lock`);关闭时退化为 `mm->page_table_lock`。
- `pt_mm` 用于 x86 的 PGD(通过 `pgd_list` 同步内核映射变更),`pmd_huge_pte` 用于 THP 的页表缓存。
- 分配/释放统一走 `pagetable_alloc_noprof()`(GFP + `__GFP_COMP`)与 `pagetable_dtor_free()`(先析构再释放),见 `include/linux/mm.h:3857`、`include/linux/mm.h:3992`。

### 2.4 `struct mm_struct` 中的页表字段

| 字段 | 含义 | 位置 |
| ---- | ---- | ---- |
| `pgd_t *pgd` | 顶级页表,`switch_mm` 时被装入 CR3 | `include/linux/mm_types.h:1206` |
| `spinlock_t page_table_lock` | 保护页表结构与部分计数器 | `include/linux/mm_types.h:1239` |
| `atomic_long_t pgtables_bytes` | 本 mm 页表占用的字节数;`mm_inc_nr_ptes()` 直接加上 `PTRS_PER_PTE * sizeof(pte_t)`(4 KiB 页时正好 4 KiB) | `include/linux/mm_types.h`、`include/linux/mm.h:3733` |

`pgtables_bytes` 是 `/proc/<pid>/status` 中 `VmPTE` 一行的来源(`fs/proc/task_mmu.c:82` 打印 `mm_pgtables_bytes(mm) >> 10`),也是 OOM 判断"页表本身吃掉多少内存"的依据。早期内核中的 `mm->nr_ptes/nr_pmds/nr_puds` 计数器在本版本已合并进这个字节数。

### 2.5 `struct vm_fault`:一次缺页的上下文

```c
/* include/linux/mm.h:753 */
struct vm_fault {
	const struct {
		struct vm_area_struct *vma;	/* Target VMA */
		gfp_t gfp_mask;
		pgoff_t pgoff;
		unsigned long address;		/* Faulting virtual address - masked */
		unsigned long real_address;	/* unmasked */
	};
	enum fault_flag flags;
	pmd_t *pmd;
	pud_t *pud;
	union { pte_t orig_pte; pmd_t orig_pmd; };
	struct page *cow_page;
	struct page *page;
	pte_t *pte;			/* 只在持有 ptl 时有效 */
	spinlock_t *ptl;
	pgtable_t prealloc_pte;		/* 预分配的页表页 */
};
```

它是页表遍历的"游标 + 现场快照":`pmd/pud/pte` 记录走到哪一级,`orig_pte` 记录加锁前看到的值,用于后续 `pte_same()` 判断"期间有没有别人改过"。

### 2.6 虚拟地址如何切分(x86_64,4 KiB 页)

| 级别 | 4 级(LA48)索引位 | 5 级(LA57)索引位 | 项数 | 单项覆盖 |
| ---- | ----------------- | ----------------- | ---- | -------- |
| PGD | 39–47 | 48–56 | 512 | 512 GiB / 256 TiB |
| P4D | 折叠 | 39–47 | 512 | — / 512 GiB |
| PUD | 30–38 | 30–38 | 512 | 1 GiB |
| PMD | 21–29 | 21–29 | 512 | 2 MiB |
| PTE | 12–20 | 12–20 | 512 | 4 KiB |
| 页内偏移 | 0–11 | 0–11 | — | — |

对应宏定义在 `arch/x86/include/asm/pgtable_64_types.h:50-80`:`PGDIR_SHIFT` 是**运行期变量** `pgdir_shift`(未开 LA57 时为 39,开 LA57 时为 48),其余 `P4D_SHIFT=39`、`PUD_SHIFT=30`、`PMD_SHIFT=21` 是编译期常量。

地址空间布局(4 级,4 KiB 页):

```text
0xffff888000000000  +---------------------+  __PAGE_OFFSET_BASE_L4(直接映射)
                    |  direct map         |
0xffffc90000000000  +---------------------+  VMALLOC_START
                    |  vmalloc / ioremap  |
0xffffea0000000000  +---------------------+  VMEMMAP_START(struct page 数组)
                    |  vmemmap            |
0xffffffff80000000  +---------------------+  __START_KERNEL_map(内核镜像)
                    |  kernel text/data   |
      0xffffffffffffffff
                    ...
0x00007ffffffff000  +---------------------+  TASK_SIZE_MAX(用户态上界)
                    |  user space         |
0x00000000004000000  +---------------------+  典型 ELF 入口
0x0000000000000000  +---------------------+
```

arm64(4 KiB 页 + 48 位 VA)与 x86 的切分完全一致(都是 9 位/级、4 级),因为 `arch/arm64/include/asm/pgtable-hwdef.h:43` 的 `ARM64_HW_PGTABLE_LEVEL_SHIFT()` 与 x86 的常量算出来相同;差别在于 arm64 的 `PGTABLE_LEVELS` 由 `VA_BITS` 编译期决定,而 x86_64 恒为 5 级 + 运行期折叠。riscv 则有 3/4/5 级三种运行期配置(`arch/riscv/include/asm/pgtable-64.h:26-29`,`PGDIR_SHIFT_L3/L4/L5 = 30/39/48`)。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    A["pgd_alloc / fork"] --> B["PGD 页"]
    B -->|pgd_offset| C{"PGD 项为空?"}
    C -->|是| D["__p4d_alloc / __pud_alloc / __pmd_alloc"]
    C -->|否| E["下一级"]
    D --> E
    E -->|pmd_offset| F{"PMD 项为空?"}
    F -->|是且允许 THP| G["create_huge_pmd"]
    F -->|是| H["__pte_alloc 分配 PTE 页"]
    F -->|否| I["pte_offset_map_lock"]
    H --> I
    G --> Z["set_pmd_at 大页映射"]
    I --> J["handle_pte_fault"]
    J -->|PTE 为空| K["do_anonymous_page / do_fault"]
    J -->|PTE 非空| L["do_swap_page / do_wp_page / do_numa_page"]
    K --> M["set_pte_at"]
    L --> M
    M --> N["update_mmu_cache"]
    N --> O["返回用户态,CPU 重走页表"]
```

### 3.2 软件查表:从 `pgd_offset` 到 `pte_offset_map_lock`

通用层只定义"取索引 + 取下一级表首地址"两件事:

```c
/* include/linux/pgtable.h:49、:126、:134、:141 */
static inline unsigned long pte_index(unsigned long address)
{ return (address >> PAGE_SHIFT) & (PTRS_PER_PTE - 1); }

static inline pmd_t *pmd_offset(pud_t *pud, unsigned long address)
{ return pud_pgtable(*pud) + pmd_index(address); }

static inline pud_t *pud_offset(p4d_t *p4d, unsigned long address)
{ return p4d_pgtable(*p4d) + pud_index(address); }

static inline pgd_t *pgd_offset_pgd(pgd_t *pgd, unsigned long address)
{ return (pgd + pgd_index(address)); }
```

即:**表项地址 = 下一级表的首地址 + 索引 × 8**。每一级只做一次"读内存 + 移位 + 加法",没有任何锁。

真正需要稳定快照时用 `pte_offset_map_lock()`(`mm/pgtable-generic.c:393`):

```c
pte_t *pte_offset_map_lock(struct mm_struct *mm, pmd_t *pmd,
			   unsigned long addr, spinlock_t **ptlp)
{
	spinlock_t *ptl;
	pmd_t pmdval;
	pte_t *pte;
again:
	pte = __pte_offset_map(pmd, addr, &pmdval);   /* rcu_read_lock + lockless 读 pmd */
	if (unlikely(!pte))
		return pte;
	ptl = pte_lockptr(mm, &pmdval);
	spin_lock(ptl);
	if (likely(pmd_same(pmdval, pmdp_get_lockless(pmd)))) {  /* 拿锁后复核 */
		*ptlp = ptl;
		return pte;
	}
	pte_unmap_unlock(pte, ptl);
	goto again;
}
```

三个要点:

1. **RCU 保护页表页本身**。`__pte_offset_map()`(`mm/pgtable-generic.c:285`)先 `rcu_read_lock()`,再 `pmdp_get_lockless()` 读 PMD,所以即使此刻页表页正被 `free_pgtables()` 释放,它也不会被回收——只是内容可能已清空。返回 NULL 的情况包括:`pmd_none()`、非 present、`pmd_trans_huge()`(THP 没有 PTE 页)、`pmd_bad()`。
2. **拿锁后必须复核**(`pmd_same()`)。因为读 PMD 和拿 `ptl` 之间可能发生 THP collapse/split,导致 PMD 指向的页表页被换掉。这也是为什么 `pte_offset_map_lock()` 返回的 `ptl` 一定与 `pte` 配套。
3. **`pte_unmap()` 不是空操作**。它负责 `rcu_read_unlock()`;在 `CONFIG_HIGHPTE` 下还要 `kunmap_local()`。

> 只有"读"需求时可用 `pte_offset_map_ro_nolock()` / `pte_offset_map_rw_nolock()`(`mm/pgtable-generic.c:311`、`:323`),它们把 `ptl` 交给调用者但不加锁,用于 GUP 等需要自己控制加锁顺序的路径。

### 3.3 页表页的分配

四级分配函数是同一个模式:先走无锁快速路径,失败了才进入可能睡眠的慢路径。

```c
/* include/linux/mm.h:3773、:3766、:3759 */
static inline pmd_t *pmd_alloc(struct mm_struct *mm, pud_t *pud, unsigned long address)
{
	return (unlikely(pud_none(*pud)) && __pmd_alloc(mm, pud, address)) ?
		NULL : pmd_offset(pud, address);
}
```

慢路径里必须处理"别人抢先分配了"的竞争:

```c
/* mm/memory.c:7031 */
int __pmd_alloc(struct mm_struct *mm, pud_t *pud, unsigned long address)
{
	spinlock_t *ptl;
	pmd_t *new = pmd_alloc_one(mm, address);
	if (!new)
		return -ENOMEM;

	ptl = pud_lock(mm, pud);
	if (!pud_present(*pud)) {
		mm_inc_nr_pmds(mm);
		smp_wmb(); /* See comment in pmd_install() */
		pud_populate(mm, pud, new);
	} else {	/* Another has populated it */
		pmd_free(mm, new);
	}
	spin_unlock(ptl);
	return 0;
}
```

`smp_wmb()` 的必要性写在 `pmd_install()` 里(`mm/memory.c:425`):页表页**内容**(锁、清零)必须先对其它 CPU 可见,然后才能让指向它的上级表项可见。硬件页表遍历是一串**数据依赖加载**,多数 CPU 天然保证顺序,alpha 是例外(见 `arch/alpha/include/asm/pgtable.h` 中的 `smp_rmb()`)。

PTE 级稍有不同:`pte_alloc()`(`include/linux/mm.h:4028`)只是 `unlikely(pmd_none(*pmd)) && __pte_alloc(mm, pmd)` 的宏,`__pte_alloc()`(`mm/memory.c:451`)分配后交给 `pmd_install()` 完成同样的"加锁 + 复核 + 屏障"。

| 函数 | 分配的表 | 位置 | 锁 |
| ---- | -------- | ---- | -- |
| `__p4d_alloc()` | P4D 页 | `mm/memory.c:6985` | `mm->page_table_lock` |
| `__pud_alloc()` | PUD 页 | `mm/memory.c:7008` | `mm->page_table_lock` |
| `__pmd_alloc()` | PMD 页 | `mm/memory.c:7031` | `pud_lock()`(分裂锁) |
| `__pte_alloc()` | PTE 页 | `mm/memory.c:451` | `pmd_lock()`(分裂锁) |
| `pgd_alloc()` | PGD 页 | `arch/x86/mm/pgtable.c:311` | `pgd_lock` |

### 3.4 缺页填充:写页表项的主路径

以用户态第一次写一个匿名页为例:

```text
exc_page_fault()                      arch/x86/mm/fault.c:1492
  └─ handle_page_fault()              arch/x86/mm/fault.c:1471
       └─ do_user_addr_fault()        arch/x86/mm/fault.c:1216
            ├─ lock_mm_and_find_vma()
            └─ handle_mm_fault()      mm/memory.c:6909
                 └─ __handle_mm_fault()  mm/memory.c:6672
                      ├─ pgd_offset / p4d_alloc / pud_alloc / pmd_alloc
                      └─ handle_pte_fault()  mm/memory.c:6579
                           └─ do_anonymous_page()  mm/memory.c:5481
                                ├─ pte_alloc()
                                ├─ pte_offset_map_lock()
                                └─ set_pte_at() → set_ptes()  include/linux/pgtable.h:445
```

`__handle_mm_fault()` 的骨架:

```c
/* mm/memory.c:6672 */
pgd = pgd_offset(mm, address);
p4d = p4d_alloc(mm, pgd, address);
if (!p4d) return VM_FAULT_OOM;

vmf.pud = pud_alloc(mm, p4d, address);
/* ... PUD 级大页尝试 ... */
vmf.pmd = pmd_alloc(mm, vmf.pud, address);
/* ... PMD 级大页尝试(create_huge_pmd)... */
vmf.orig_pmd = pmdp_get_lockless(vmf.pmd);
if (pmd_none(vmf.orig_pmd)) goto fallback;
if (pmd_trans_huge(vmf.orig_pmd)) { /* 直接处理大页 */ }
/* 否则 */
return handle_pte_fault(&vmf);
```

注意它**先尝试大页、再退回小页**:如果 VMA 允许 THP 且 PMD 为空,先调 `create_huge_pmd()`;失败(返回 `VM_FAULT_FALLBACK`)才 `goto fallback` 走 PTE 路径。这样一次缺页可能填一个 PMD 项(2 MiB)而不是 512 个 PTE。

`handle_pte_fault()` 的分发逻辑(`mm/memory.c:6579`):

| 条件 | 去向 |
| ---- | ---- |
| `pmd_none(*vmf->pmd)` 或 `pte_none(orig_pte)` | `do_pte_missing()` → `do_anonymous_page()` / `do_fault()` |
| `!pte_present(orig_pte)` | `do_swap_page()`(换入)或 `handle_pte_marker()` |
| `pte_protnone()` 且 VMA 可访问 | `do_numa_page()` / `do_uffd_rwp()` |
| 写缺页且 `!pte_write()` | `do_wp_page()`(COW) |
| 其它 | 就地改 A/D 位:`ptep_set_access_flags()` |

`handle_pte_fault()` 里有一段很值得注意的"延迟分配"注释:

```c
/* mm/memory.c:6583-6588 */
if (unlikely(pmd_none(*vmf->pmd))) {
	/*
	 * Leave __pte_alloc() until later: because vm_ops->fault may
	 * want to allocate huge page, and if we expose page table
	 * for an instant, it will be difficult to retract from
	 * concurrent faults and from rmap lookups.
	 */
	vmf->pte = NULL;
```

也就是说:**不要过早把 PTE 页表暴露出去**。一旦 PMD 指向了一个空 PTE 页,khugepaged 和并发缺页都可能看到它,后续想把这一片"收缩"回大页就很麻烦。所以先置 `vmf->pte = NULL`,等确定不会走大页后再分配。

最终写页表项的是 `set_pte_range()`(`mm/memory.c:5758`):

```c
void set_pte_range(struct vm_fault *vmf, struct folio *folio,
		struct page *page, unsigned int nr, unsigned long addr)
{
	/* ... */
	flush_icache_pages(vma, page, nr);
	entry = mk_pte(page, vma->vm_page_prot);
	entry = pte_sw_mkyoung(entry);
	if (write)
		entry = maybe_mkwrite(pte_mkdirty(entry), vma);
	else if (pte_write(entry) && folio_test_dirty(folio))
		entry = pte_mkdirty(entry);
	/* rmap + LRU */
	if (write && !(vma->vm_flags & VM_SHARED))
		folio_add_new_anon_rmap(folio, vma, addr, RMAP_EXCLUSIVE);
	else
		folio_add_file_rmap_ptes(folio, page, nr, vma);

	set_ptes(vma->vm_mm, addr, vmf->pte, entry, nr);   /* 真正写 PTE */
	update_mmu_cache_range(vmf, vma, addr, vmf->pte, nr);
}
```

`set_ptes()`(`include/linux/pgtable.h:445`)就是循环 `set_pte()` 并对 PFN 自增:

```c
static inline void set_ptes(struct mm_struct *mm, unsigned long addr,
		pte_t *ptep, pte_t pte, unsigned int nr)
{
	page_table_check_ptes_set(mm, addr, ptep, pte, nr);
	for (;;) {
		set_pte(ptep, pte);
		if (--nr == 0) break;
		ptep++;
		pte = pte_next_pfn(pte);
	}
}
```

在 x86 上 `set_pte` 最终就是一次 64 位 store(`arch/x86/include/asm/pgtable.h:60` → `arch/x86/include/asm/pgtable_64.h:61(native_set_pte)`,内部是 `WRITE_ONCE(*ptep, pte)`);`update_mmu_cache()` 在 x86 上是空函数(`arch/x86/include/asm/pgtable.h:1497`),而 arm64 等架构用它做 TLB 维护。

### 3.5 拆除:unmap → zap → free_pgtables

```text
exit_mmap()                    mm/mmap.c:1288
  ├─ unmap_vmas()              mm/memory.c:2312
  │    └─ __zap_vma_range()
  │         └─ zap_p4d_range() → zap_pud_range() → zap_pmd_range()
  │              └─ zap_pte_range()      mm/memory.c:2046
  │                   ├─ pte_offset_map_lock()
  │                   ├─ do_zap_pte_range() 清 PTE、减 RSS、解除 rmap
  │                   ├─ tlb_flush_mmu_tlbonly()  include/asm-generic/tlb.h:490
  │                   └─ pte_free_tlb() 回收空 PTE 页
  └─ free_pgtables()           mm/memory.c:373
       └─ free_pgd_range() → free_p4d_range() → free_pud_range() → free_pmd_range()
            (只有整段区间都落在同一上级表项内才释放该表页)
```

`zap_pte_range()` 里有个现代内核才有的优化——**空 PTE 页回收**:

```c
/* mm/memory.c:1988 */
static bool pte_table_reclaim_possible(unsigned long start, unsigned long end,
		struct zap_details *details)
{
	if (!IS_ENABLED(CONFIG_PT_RECLAIM))
		return false;
	/* Only zap if we are allowed to and cover the full page table. */
	return details && details->reclaim_pt && (end - start >= PMD_SIZE);
}
```

只有当 `zap` 覆盖了**整个 PMD 范围**(2 MiB)且调用方允许回收时,才会尝试 `zap_empty_pte_table()` 把整张 PTE 页拆掉。否则只清空表项、保留页表页(避免频繁分配/释放)。

`free_pmd_range()`(`mm/memory.c:185`)的 `floor/ceiling` 判断是页表释放中最容易出错的地方:

```c
	start &= PUD_MASK;
	if (start < floor)
		return;
	if (ceiling) {
		ceiling &= PUD_MASK;
		if (!ceiling)
			return;
	}
	if (end - 1 > ceiling - 1)
		return;

	pmd = pmd_offset(pud, start);
	pud_clear(pud);
	pmd_free_tlb(tlb, pmd, start);
	mm_dec_nr_pmds(tlb->mm);
```

含义:**只有当本次释放的范围完整覆盖了某个上级表项所映射的整块区域时,才能释放该上级表页**。`floor`/`ceiling` 由 VMA 的邻居决定——如果相邻 VMA 还在同一个 PUD 覆盖范围内,PUD 页就不能释放,否则会破坏邻居的映射。

### 3.6 fork:复制页表

```c
/* kernel/fork.c:1535 → mm/memory.c:1604(copy_page_range) */
copy_page_range()
  └─ copy_p4d_range() → copy_pud_range() → copy_pmd_range()
       └─ copy_pte_range()      mm/memory.c:1323
            ├─ dst_pte = pte_alloc_map_lock(dst_mm, dst_pmd, addr, &dst_ptl)
            ├─ src_pte = pte_offset_map_rw_nolock(...)
            ├─ copy_nonpresent_pte()   /* swap/migration/pte_marker */
            └─ copy_present_ptes()     /* mm/memory.c:1214 */
```

`__copy_present_ptes()`(`mm/memory.c:1161`)做了三件与页表直接相关的事:

```c
	/* If it's a COW mapping, write protect it both processes. */
	if (vma_is_cow_mapping(src_vma) && writable) {
		wrprotect_ptes(src_mm, addr, src_pte, nr);   /* 父进程 PTE 去掉 RW */
		pte = pte_wrprotect(pte);                    /* 子进程 PTE 也去掉 RW */
	}

	/* If it's a shared mapping, mark it clean in the child. */
	if (src_vma->vm_flags & VM_SHARED)
		pte = pte_mkclean(pte);
	pte = pte_mkold(pte);

	set_ptes(dst_vma->vm_mm, addr, dst_pte, pte, nr);
```

也就是说 fork 之后**父子进程的 PTE 都是只读的**,任意一方写入时触发缺页 → `do_wp_page()` → 复制物理页 → 重新置 RW。这是 COW 的页表基础。

### 3.7 大页:PMD/PUD 叶子项

| 类型 | 产生方式 | 叶子项 | 关键函数 |
| ---- | -------- | ------ | -------- |
| THP(匿名) | 缺页时直接分配大页 | PMD(`_PAGE_PSE`) | `mm/huge_memory.c:1562(do_huge_pmd_anonymous_page)` |
| THP(文件) | `do_set_pmd()` 把大 folio 映射成 PMD | PMD | `mm/memory.c:5662(do_set_pmd)` |
| khugepaged | 后台把 512 个 PTE 塌缩成 1 个 PMD | PMD | `mm/khugepaged.c` 的 collapse 路径 |
| Hugetlb | `hugetlb_fault()` | PMD/PUD | `mm/hugetlb.c` |
| 拆分 | `split_huge_pmd()` | PTE × 512 | `mm/huge_memory.c:3528(__split_huge_pmd)` |

判断是否为叶子项用的是 `_PAGE_PSE` 位:

```c
/* arch/x86/include/asm/pgtable.h:297 */
static inline int pmd_trans_huge(pmd_t pmd)
{
	return (pmd_val(pmd) & _PAGE_PSE) == _PAGE_PSE;
}
```

注意 `pmd_present()` 要**额外**检查 `_PAGE_PSE`(`arch/x86/include/asm/pgtable.h:977`),因为 `split_huge_page()` 会临时清掉 `_PAGE_PRESENT` 但保留 `_PAGE_PSE`。

### 3.8 TLB 刷新:改完页表还得让 CPU 知道

改页表项本身只是写了内存,CPU 的 TLB 里可能还缓存着旧翻译。所以"清 PTE"和"刷 TLB"必须成对出现:

```c
/* include/asm-generic/tlb.h:490 */
static inline void tlb_flush_mmu_tlbonly(struct mmu_gather *tlb)
{
	if (!(tlb->freed_tables || tlb->cleared_ptes || tlb->cleared_pmds ||
	      tlb->cleared_puds || tlb->cleared_p4ds || tlb->unshared_tables))
		return;
	tlb_flush(tlb);
	__tlb_reset_range(tlb);
}
```

x86 的实现 `flush_tlb_mm_range()`(`arch/x86/mm/tlb.c:1407`)用 **`tlb_gen` 代际计数 + `mm_cpumask`** 来决定"本地刷还是 IPI 广播":

```c
	/* This is also a barrier that synchronizes with switch_mm(). */
	new_tlb_gen = inc_mm_tlb_gen(mm);
	/* ... */
	if (mm_global_asid(mm)) {
		broadcast_tlb_flush(&info);
	} else if (cpumask_any_but(mm_cpumask(mm), cpu) < nr_cpu_ids) {
		remote_flush = true;      /* 有别的 CPU 跑过这个 mm,需要 IPI */
	} else if (mm == this_cpu_read(cpu_tlbstate.loaded_mm)) {
		flush_tlb_func(&info);    /* 只刷本地 */
	}
```

三个层次的接口,粒度从粗到细:

| 接口 | 位置 | 用途 |
| ---- | ---- | ---- |
| `flush_tlb_all()` | `arch/x86/mm/tlb.c:1454` | 全部 TLB 失效(改内核页表、CPU 热插拔) |
| `flush_tlb_mm_range()` | `arch/x86/mm/tlb.c:1407` | 按地址范围刷(unmap/mprotect) |
| `flush_tlb_page()` | `arch/x86/include/asm/tlbflush.h:350` | 单页(粒度最细) |

**mmu_gather 批处理**(`mm/mmu_gather.c:464`、`:423`)把"清 PTE"和"刷 TLB"解耦:先在 `zap_pte_range()` 里累积待释放的页表页和待刷的范围,直到 `tlb_finish_mmu()` 才统一刷,避免每清一个 PTE 就发一次 IPI。

### 3.9 特殊映射:没有 `struct page` 的页表项

不是所有映射都指向正常的 `struct page`:

| 接口 | 位置 | 场景 |
| ---- | ---- | ---- |
| `vm_insert_page()` | `mm/memory.c:2734` | 把已有 page 插进用户 VMA |
| `vmf_insert_pfn()` | `mm/memory.c:2954` | 插入纯 PFN(设备 MMIO) |
| `remap_pfn_range()` | `mm/memory.c:3355` | 整段 PFN 重映射(帧缓冲、PCI BAR) |

这类 PTE 会置 `_PAGE_SPECIAL`(`arch/x86/include/asm/pgtable_types.h:29`),`vm_normal_page()` 看到 `_PAGE_SPECIAL` 就返回 NULL,提醒调用者"这不是可以 `put_page()` 的普通页"。`remap_pfn_range_prepare()`(`mm/memory.c:3305`)还会通过 `pfnmap_track()` 记录内存类型,供 `follow_pfnmap_start()`(`include/linux/mm.h:3333`)这类接口查询。

## 4. 关键代码走读

### 4.1 `mm/pgtable-generic.c:285(__pte_offset_map)`

```c
pte_t *__pte_offset_map(pmd_t *pmd, unsigned long addr, pmd_t *pmdvalp)
{
	unsigned long irqflags;
	pmd_t pmdval;

	rcu_read_lock();
	irqflags = pmdp_get_lockless_start();
	pmdval = pmdp_get_lockless(pmd);
	pmdp_get_lockless_end(irqflags);

	if (pmdvalp)
		*pmdvalp = pmdval;
	if (unlikely(pmd_none(pmdval) || !pmd_present(pmdval)))
		goto nomap;
	if (unlikely(pmd_trans_huge(pmdval)))
		goto nomap;
	if (unlikely(pmd_bad(pmdval))) {
		pmd_clear_bad(pmd);
		goto nomap;
	}
	return __pte_map(&pmdval, addr);
nomap:
	rcu_read_unlock();
	return NULL;
}
```

逐点解释:

- **`rcu_read_lock()` 的作用**:页表页可能正被并发释放。有 RCU 保护,这块内存在本临界区内一定不会被 buddy 收回,最坏情况是内容已被清零。这也是 `pte_unmap()` 必须配对调用的原因。
- **`pmdp_get_lockless()`**:无锁读一个可能被并发修改的 64 位 PMD。在 32 位系统上 PMD 是两个 32 位字,可能读到"高低位不匹配"的撕裂值,所以 `CONFIG_GUP_GET_PXX_LOW_HIGH` 下会临时关中断(`pmdp_get_lockless_start()`)来保证原子性。
- **`pmd_trans_huge()` 直接返回 NULL**:大页没有 PTE 页可映射,调用者必须另行处理。
- **`pmd_clear_bad()`**:发现非法 PMD 时打警告并清零,避免后续崩在更难查的地方。

### 4.2 `mm/memory.c:425(pmd_install)` 与 `:451(__pte_alloc)`

```c
void pmd_install(struct mm_struct *mm, pmd_t *pmd, pgtable_t *pte)
{
	spinlock_t *ptl = pmd_lock(mm, pmd);

	if (likely(pmd_none(*pmd))) {	/* Has another populated it ? */
		mm_inc_nr_ptes(mm);
		/*
		 * Ensure all pte setup (eg. pte page lock and page clearing) are
		 * visible before the pte is made visible to other CPUs by being
		 * put into page tables.
		 */
		smp_wmb(); /* Could be smp_wmb__xxx(before|after)_spin_lock */
		pmd_populate(mm, pmd, *pte);
		*pte = NULL;
	}
	spin_unlock(ptl);
}

int __pte_alloc(struct mm_struct *mm, pmd_t *pmd)
{
	pgtable_t new = pte_alloc_one(mm);
	if (!new)
		return -ENOMEM;

	pmd_install(mm, pmd, &new);
	if (new)
		pte_free(mm, new);
	return 0;
}
```

这是"乐观分配 + 悲观复核"的标准写法:

1. 调用者先在无锁状态下 `pte_alloc_one()` 分配一页(可能睡眠,所以不能拿着 `ptl`);
2. 拿 `ptl` 后检查 `pmd_none()`;
3. 如果别人已经装好了,`new` 不会被置 NULL,于是调用者 `pte_free()` 释放掉。

`smp_wmb()` 保证 `new` 页**内部的初始化**(锁、清零)先于"指向它的 PMD"可见。若没有这个屏障,另一个 CPU 可能通过新 PMD 读到尚未清零的 PTE 页,把垃圾当成映射。

### 4.3 `mm/memory.c:6579(handle_pte_fault)`

```c
static vm_fault_t handle_pte_fault(struct vm_fault *vmf)
{
	pte_t entry;

	if (unlikely(pmd_none(*vmf->pmd))) {
		vmf->pte = NULL;
		vmf->flags &= ~FAULT_FLAG_ORIG_PTE_VALID;
	} else {
		pmd_t dummy_pmdval;
		vmf->pte = pte_offset_map_rw_nolock(vmf->vma->vm_mm, vmf->pmd,
						    vmf->address, &dummy_pmdval,
						    &vmf->ptl);
		if (unlikely(!vmf->pte))
			return 0;
		vmf->orig_pte = ptep_get_lockless(vmf->pte);
		vmf->flags |= FAULT_FLAG_ORIG_PTE_VALID;

		if (pte_none(vmf->orig_pte)) {
			pte_unmap(vmf->pte);
			vmf->pte = NULL;
		}
	}

	if (!vmf->pte)
		return do_pte_missing(vmf);
	if (!pte_present(vmf->orig_pte))
		return do_swap_page(vmf);
	/* ... protnone / NUMA / uffd ... */

	spin_lock(vmf->ptl);
	entry = vmf->orig_pte;
	if (unlikely(!pte_same(ptep_get(vmf->pte), entry))) {
		update_mmu_tlb(vmf->vma, vmf->address, vmf->pte);
		goto unlock;
	}
	if (vmf->flags & (FAULT_FLAG_WRITE|FAULT_FLAG_UNSHARE)) {
		if (!pte_write(entry))
			return do_wp_page(vmf);
		else if (likely(vmf->flags & FAULT_FLAG_WRITE))
			entry = pte_mkdirty(entry);
	}
	entry = pte_mkyoung(entry);
	if (ptep_set_access_flags(vmf->vma, vmf->address, vmf->pte, entry,
				vmf->flags & FAULT_FLAG_WRITE))
		update_mmu_cache_range(vmf, vmf->vma, vmf->address, vmf->pte, 1);
	else
		fix_spurious_fault(vmf, PGTABLE_LEVEL_PTE);
unlock:
	pte_unmap_unlock(vmf->pte, vmf->ptl);
	return 0;
}
```

几个值得记住的细节:

- **先 `pte_unmap()` 再决定**:如果 `pte_none()`,立刻解除映射并把 `vmf->pte` 置 NULL,让 `do_pte_missing()` 重新走一遍完整的分配流程。这样避免了"拿着一个可能很快失效的 pte 指针去做可能睡眠的事"。
- **`pte_same()` 是并发的最后一道防线**。`orig_pte` 是加锁前读的快照;拿锁后再读一次,若不一致说明期间有人(另一个线程的缺页、khugepaged、mprotect)改过,必须放弃本次结果。
- **`fix_spurious_fault()`**:如果 `ptep_set_access_flags()` 返回 0,说明 PTE 本来就是目标状态(没有发生写操作),本次缺页是"虚假缺页"(常见于 A/D 位竞争或 TLB shootdown 竞态),直接返回即可,无需刷 TLB。

### 4.4 `mm/memory.c:2046(zap_pte_range)`

```c
static unsigned long zap_pte_range(struct mmu_gather *tlb,
				struct vm_area_struct *vma, pmd_t *pmd,
				unsigned long addr, unsigned long end,
				struct zap_details *details)
{
	bool can_reclaim_pt = pte_table_reclaim_possible(addr, end, details);
	/* ... */
retry:
	tlb_change_page_size(tlb, PAGE_SIZE);
	start_pte = pte = pte_offset_map_lock(mm, pmd, addr, &ptl);
	if (!pte)
		return addr;

	flush_tlb_batched_pending(mm);
	lazy_mmu_mode_enable();
	do {
		nr = do_zap_pte_range(tlb, vma, pte, addr, end, details, rss,
				      &force_flush, &force_break, &any_skipped);
		if (any_skipped)
			can_reclaim_pt = false;
		if (unlikely(force_break)) {
			addr += nr * PAGE_SIZE;
			direct_reclaim = false;
			break;
		}
	} while (pte += nr, addr += PAGE_SIZE * nr, addr != end);

	add_mm_rss_vec(mm, rss);
	lazy_mmu_mode_disable();

	/* Do the actual TLB flush before dropping ptl */
	if (force_flush) {
		tlb_flush_mmu_tlbonly(tlb);
		tlb_flush_rmaps(tlb, vma);
	}

	if (can_reclaim_pt && direct_reclaim && addr == end)
		direct_reclaim = zap_empty_pte_table(mm, pmd, ptl, &pmdval);
	pte_unmap_unlock(start_pte, ptl);
	/* ... */
	if (can_reclaim_pt) {
		if (direct_reclaim || zap_pte_table_if_empty(mm, pmd, start, &pmdval)) {
			pte_free_tlb(tlb, pmd_pgtable(pmdval), start);
			mm_dec_nr_ptes(mm);
		}
	}
	return addr;
}
```

四个要点:

1. **TLB 刷在释放 `ptl` 之前**。否则另一个 CPU 可能在此期间重新填充该 PTE,而我们马上要释放整个页表页。
2. **`lazy_mmu_mode_enable()/disable()`**:开启了 `CONFIG_ARCH_HAS_LAZY_MMU_MODE` 的架构(x86、arm64、powerpc、sparc)在这段区间内会调用 `arch_enter_lazy_mmu_mode()`,把 MMU 状态更新推迟到区间结束(`include/linux/pgtable.h:262`),避免逐个 PTE 更新。
3. **`force_break`**:处理大 folio 或需要睡眠的操作时提前跳出,放弃本次直接回收,改走 `retry`。
4. **空表回收的两步判定**:`zap_empty_pte_table()` 先试拿 PMD 锁把整张表"摘下来",拿不到就退化为 `zap_pte_table_if_empty()` 在持 `ptl` 的情况下逐项检查。

### 4.5 `arch/x86/mm/fault.c:1216(do_user_addr_fault)`

```c
	/* 快路径:在 RCU 读侧尝试只拿 VMA 读锁 */
	vma = lock_vma_under_rcu(mm, address);
	if (vma) {
		if (unlikely(access_error(error_code, vma))) {
			bad_area_access_error(regs, error_code, address, NULL, vma);
			return;
		}
		fault = handle_mm_fault(vma, address, flags | FAULT_FLAG_VMA_LOCK, regs);
		if (!(fault & (VM_FAULT_RETRY | VM_FAULT_COMPLETED)))
			vma_end_read(vma);
		if (!(fault & VM_FAULT_RETRY))
			goto done;
	}
	/* 慢路径:拿 mmap_lock */
	vma = lock_mm_and_find_vma(mm, address, regs);
	/* ... */
	fault = handle_mm_fault(vma, address, flags, regs);
```

这里体现了 `CONFIG_PER_VMA_LOCK`(`mm/Kconfig:1436`)的价值:多线程缺页时不再争 `mmap_lock`,而是每 VMA 一把读锁。但要注意 `handle_mm_fault()` 可能中途丢弃锁,所以注释明确警告:

```c
	/*
	 * Warning: It is no longer safe to dereference vma-> after this point,
	 * because mmap_lock might have been dropped by __handle_mm_fault(), so
	 * vma might be destroyed from underneath us.
	 */
```

## 5. 配置与开关

| Kconfig | 默认/条件 | 影响 | 位置 |
| ------- | --------- | ---- | ---- |
| `CONFIG_MMU` | 体系结构决定 | 关闭后整套页表代码不存在(`include/linux/pgtable.h` 的大部分被 `#ifdef CONFIG_MMU` 包住) | `arch/Kconfig` |
| `CONFIG_PGTABLE_LEVELS` | x86_64=5,PAE=3,其它=2 | 编译期决定"哪几级是真的" | `arch/x86/Kconfig:432`、`arch/Kconfig:1209` |
| `CONFIG_SPLIT_PTE_PTLOCKS` | `def_bool y`,需 `SMP` 且 `NR_CPUS >= 4` | 每个 PTE 页一把锁,提升多线程缺页扩展性 | `mm/Kconfig:606` |
| `CONFIG_SPLIT_PMD_PTLOCKS` / `ARCH_ENABLE_SPLIT_PMD_PTLOCK` | x86_64/PAE 打开 | PMD 页也用分裂锁(THP 必需) | `mm/Kconfig:619`、`arch/x86/Kconfig:72` |
| `CONFIG_TRANSPARENT_HUGEPAGE` | 可选 | 允许匿名/文件大页,缺页路径会尝试 PMD 级映射 | `mm/Kconfig:835` |
| `CONFIG_HUGETLB_PAGE` | 可选 | 预留大页,走 `hugetlb_fault()` 独立路径 | `fs/Kconfig:273` |
| `CONFIG_MEM_SOFT_DIRTY` | 可选 | 用 `_PAGE_SOFT_DIRTY` 记录"被写过"(checkpoint 用) | `mm/Kconfig:1131` |
| `CONFIG_HAVE_ARCH_USERFAULTFD_WP` | 依架构 | 用 `_PAGE_UFFD` 位实现 write-protect | `mm/Kconfig:1367` |
| `CONFIG_PER_VMA_LOCK` | 可选 | 缺页快路径只拿 VMA 读锁,不争 `mmap_lock` | `mm/Kconfig:1436` |
| `CONFIG_PT_RECLAIM` | `def_bool y`(需 `MMU_GATHER_RCU_TABLE_FREE`) | 允许在非 munmap 路径回收空 PTE 页 | `mm/Kconfig:1483` |
| `CONFIG_MMU_GATHER_RCU_TABLE_FREE` | 依架构 | 页表页释放走 RCU,允许无锁遍历 | `arch/Kconfig:532` |
| `CONFIG_MMU_GATHER_NO_GATHER` | 依架构 | 不批量累积页,直接释放 | `arch/Kconfig:549` |
| `CONFIG_MIGRATION` | 可选 | PTE 可以变成 migration entry(`!pte_present` 但非 none) | `mm/Kconfig:684` |
| `CONFIG_DEVICE_PRIVATE` | 可选 | device private entry,`pmd_is_device_private_entry()` | `mm/Kconfig:1255` |
| `CONFIG_DEBUG_WX` | 需 `ARCH_HAS_PTDUMP` | 启动时检查 W+X 映射并告警(x86 调用 `ptdump_walk_pgd_level_checkwx()`) | `mm/Kconfig.debug:186` |

运行期开关:

| 开关 | 位置 | 作用 |
| ---- | ---- | ---- |
| `/sys/kernel/mm/transparent_hugepage/enabled` | `mm/huge_memory.c` | `always` / `madvise` / `never` |
| `/sys/kernel/mm/transparent_hugepage/defrag` | `mm/huge_memory.c` | 缺页时是否同步压缩内存凑大页 |
| `pgtable_l5_enabled()` | `arch/x86/include/asm/pgtable_64_types.h:36` | x86 运行期判断 LA57 |
| `/sys/kernel/debug/page_tables/{kernel,current_kernel,current_user,efi}` | `arch/x86/mm/debug_pagetables.c` | 导出内核/当前进程/用户页表(需 `CONFIG_DEBUG_FS`) |
| 启动参数 `page_table_check=on/off` | `mm/page_table_check.c:32` | `CONFIG_PAGE_TABLE_CHECK` 下校验页表与 page 映射计数一致 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph PTC["页表核心"]
        PG["include/linux/pgtable.h"]
        MEM["mm/memory.c"]
        PGG["mm/pgtable-generic.c"]
        TG["mm/mmu_gather.c"]
    end
    RMAP["mm/rmap.c"] -->|反向映射需要 PTE| PG
    GUP["mm/gup.c"] -->|pte_offset_map_lock| PGG
    THP["mm/huge_memory.c"] -->|set_pmd_at| MEM
    KHP["mm/khugepaged.c"] -->|collapse/split| THP
    PROT["mm/mprotect.c"] -->|change_pte_range| MEM
    VMALLOC["mm/vmalloc.c"] -->|vmalloc 页表| PG
    ARCH["arch/x86/mm/"] -->|pgd_alloc/tlb/pti| PG
    PTI["arch/x86/mm/pti.c"] -->|用户/内核 PGD 分离| ARCH
    KASLR["arch/x86/mm/kaslr.c"] -->|运行期改页表| ARCH
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| `mm/rmap.c` | 反向映射(page → PTE) | 建立 PTE 时必须同步 `folio_add_*_rmap()`,否则 `try_to_unmap()` 找不到映射 |
| `mm/gup.c` | `get_user_pages()` 快速页表遍历 | 用 `pte_offset_map()` + `ptep_get_lockless()`,不加锁,靠 RCU 和 `pte_same()` 重试 |
| `mm/huge_memory.c` | THP 的建立与拆分 | `do_set_pmd()` 直接写 PMD;`__split_huge_pmd()` 把 1 个 PMD 换成 512 个 PTE |
| `mm/khugepaged.c` | 后台 collapse | 把 512 个 PTE 塌缩成 1 个 PMD,需要先 `__collapse_huge_page_isolate()` 冻结页表 |
| `mm/mprotect.c` | 改权限不改 PFN | `change_pte_range()` 用 `pte_modify()` 批量改 VMA 范围内的 PTE |
| `mm/vmalloc.c` | 内核虚拟地址空间 | `vmalloc()` 用 `vmap_pages_range()` 建立页表,走 `init_mm.pgd` |
| `mm/mmu_gather.c` | 批量 unmap | 累积待刷 TLB 范围与待释放页表页,`tlb_finish_mmu()` 统一处理 |
| `arch/x86/mm/pti.c` | PTI(页表隔离) | 每个进程有"内核 PGD"和"用户 PGD"两套,`pti_init()` 克隆必要部分 |
| `mm/memory.c` ↔ `arch/x86/mm/fault.c` | 缺页 | 架构层只负责取 CR2、判断内核/用户地址,统一交给 `handle_mm_fault()` |
| `mm/page_table_check.c` | 调试 | `CONFIG_PAGE_TABLE_CHECK` 下在 `set_ptes()` 里校验 PTE 与 page 的映射计数一致 |

与现有文档的关系:

- 进程/地址空间的创建与销毁见 [04-process.md](../process/04-process.md);
- 用户态/内核态的特权级边界、PTI 的 CR3 切换见 [09-user-kernel.md](../syscall/09-user-kernel.md);
- 启动阶段内核页表的建立(`early_top_pgt` → `init_top_pgt`)见 [arch/x86/00-boot.md](../arch/x86/00-boot.md) 与 [03-init.md](../boot/03-init.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/page_tables.rst` —— 页表层级与 pfn 概念的入门说明
- `Documentation/mm/split_page_table_lock.rst` —— 分裂页表锁的接口清单与设计动机
- `Documentation/mm/arch_pgtable_helpers.rst` —— 各架构页表辅助函数对照表
- `Documentation/mm/transhuge.rst` —— THP 的设计与 sysfs 接口
- `Documentation/mm/highmem.rst` —— highmem 与 `kmap` 对 PTE 访问的影响
- `Documentation/mm/page_table_check.rst` —— 页表一致性检查
- `Documentation/arch/x86/x86_64/mm.rst` —— x86_64 虚拟内存布局
- `Documentation/arch/x86/x86_64/5level-paging.rst` —— 5 级页表(LA57)
- `Documentation/arch/arm64/memory.rst` —— arm64 页表与地址翻译
- `Documentation/arch/riscv/vm-layout.rst` —— riscv 地址空间布局

### 相关文档

- [04-process.md](../process/04-process.md) —— 进程创建/退出时的页表生命周期
- [09-user-kernel.md](../syscall/09-user-kernel.md) —— 特权级、PTI 与 CR3 切换
- [03-init.md](../boot/03-init.md) —— 启动后期的页表初始化
- [arch/x86/00-boot.md](../arch/x86/00-boot.md) —— 早期页表(`early_top_pgt`)
