# 41 透明大页:分配、塌缩、拆分与 khugepaged

> **对应源码**:`mm/huge_memory.c`、`mm/khugepaged.c`、`include/linux/huge_mm.h`、`mm/page_alloc.c`、`mm/memory.c`、`mm/rmap.c`、`mm/gup.c`
> **内核版本**:v7.3.9

## 1. 概述

透明大页(Transparent Huge Page,THP)让内核在**不预留** hugetlb 池、**不改应用**的前提下,自动用一个大页映射一段连续内存:x86-64 上用一个页中间目录项(page middle directory entry,PMD entry,2 MiB,`HPAGE_PMD_SIZE`)代替 512 个 PTE,减少页表项与 TLB miss。三个"生成"入口:缺页直接分配(`do_huge_pmd_anonymous_page()`)、khugepaged 后台塌缩(collapse)、`madvise(MADV_COLLAPSE)` 同步塌缩;两个"消亡"出口:`__split_huge_pmd()`(只改页表)与 `__folio_split()`(动 rmap 与 LRU)。本篇按"分配 → 映射/访问 → 拆分 → 塌缩"展开;mTHP(multi-size THP,小于 PMD 的大 folio)详见 [34-mm-page-fault.md](./34-mm-page-fault.md)。

| 层 | 职责 | 主要文件 |
| -- | ---- | -------- |
| **策略与开关** | `transparent_hugepage_flags`、`huge_anon_orders_*`、`__thp_vma_allowable_orders()` 准入、`vma_thp_gfp_mask()` 选 GFP | `include/linux/huge_mm.h`、`mm/huge_memory.c` |
| **PMD 级缺页** | 匿名:分配 order-9 folio 并 `set_pmd_at()`;只读:映射 huge zero folio;文件:`vm_ops->huge_fault` → `do_set_pmd()` | `mm/huge_memory.c`、`mm/memory.c` |
| **物理页供给** | 伙伴系统 order-9 分配、`__GFP_COMP` 组合页元数据、直接回收/压缩 | `mm/page_alloc.c`、`mm/compaction.c` |
| **映射维护** | zap / mprotect / mremap / fork / GUP 对 huge PMD 的特化 | `mm/huge_memory.c`、`mm/gup.c` |
| **拆分** | PMD 级(只改页表)与 folio 级(改物理页 + rmap + LRU) | `mm/huge_memory.c`、`mm/rmap.c` |
| **塌缩** | khugepaged 线程、`mm_slot` 链表、扫描游标、隔离 + 拷贝 + swap 换入 | `mm/khugepaged.c`、`mm/mm_slot.h` |

> **名称对照(以 v7.3.9 为准)**:任务书与老文档中的若干名字已改名或删除。
>
> | 旧名 | v7.3.9 中的名字 |
> | ---- | -------------- |
> | `alloc_huge_pmd()`/`prep_transhuge_page()` | `vma_alloc_anon_folio_pmd()`(`mm/huge_memory.c:1349`)/ 已删除,改由 `prep_new_page()` 的 `__GFP_COMP` → `prep_compound_page()` 完成(`mm/page_alloc.c:1901`) |
> | `hugepage_vma_check()` | `__thp_vma_allowable_orders()`(`mm/huge_memory.c:182`),返回允许的 order 位掩码 |
> | `split_huge_page_to_list()`/`can_split_folio()` | `__split_huge_page_to_list_to_order()`(`mm/huge_memory.c:4563`)/ `folio_check_splittable()`(`:4045`) |
> | `khugepaged_scan_mm_slot()`/`hpage_collapse_scan_pmd()`/`khugepaged_alloc()` | `collapse_scan_mm_slot()`(`mm/khugepaged.c:2889`)/`collapse_scan_pmd()`(`:1600`)/`alloc_charge_folio()`(`:1250`) |
> | `follow_trans_huge_pmd()`/`unmap_page()`/`pmd_trans_unstable()` | `follow_huge_pmd()`(`mm/gup.c:708`)/`unmap_folio()`(`mm/huge_memory.c:3633`)/ 已删除(仅剩 `pud_trans_unstable()`,`include/linux/pgtable.h:2121`) |

## 2. 关键数据结构

### 2.1 PMD/PUD 大页常量

```c
/* include/linux/huge_mm.h:109 */
#ifdef CONFIG_PGTABLE_HAS_HUGE_LEAVES
#define HPAGE_PMD_SHIFT PMD_SHIFT
#define HPAGE_PUD_SHIFT PUD_SHIFT
#else
#define HPAGE_PMD_SHIFT ({ BUILD_BUG(); 0; })
#endif
#define HPAGE_PMD_ORDER (HPAGE_PMD_SHIFT-PAGE_SHIFT)   /* :116 */
#define HPAGE_PMD_NR (1<<HPAGE_PMD_ORDER)              /* :117 */
#define HPAGE_PMD_SIZE	((1UL) << HPAGE_PMD_SHIFT)  /* :119 */
#define HPAGE_PUD_ORDER (HPAGE_PUD_SHIFT-PAGE_SHIFT)   /* :121 */
#define HPAGE_PUD_NR (1<<HPAGE_PUD_ORDER)              /* :122 */
```

- `HPAGE_PMD_SHIFT` 复用架构的 `PMD_SHIFT`:x86-64 为 21(`arch/x86/include/asm/pgtable_64_types.h:74`),故 `HPAGE_PMD_SIZE` = 2 MiB、`HPAGE_PMD_ORDER` = 9、`HPAGE_PMD_NR` = 512;大页必须按 2 MiB 对齐。
- `HPAGE_PUD_*`(1 GiB)只在 `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD` 架构可用;x86 的 `__split_huge_pud()`(`mm/huge_memory.c:3161`)有实现,其它架构为空函数(`:3181`)。无 `CONFIG_PGTABLE_HAS_HUGE_LEAVES` 时这些宏 `BUILD_BUG()`。

### 2.2 `struct folio` 与组合页寻址

`struct folio` 定义在 `include/linux/mm_types.h:404`,首部与 `struct page` 是 union:

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `flags` / `compound_info` | `include/linux/mm_types.h:409` / `:130` | `PG_head`(`include/linux/page-flags.h:100`)表示头页;尾页 `compound_info` 低位置 1,其余位存头页指针或地址掩码 |
| `_large_mapcount` / `_entire_mapcount` / `_nr_pages_mapped` | `include/linux/mm_types.h:458` 起 | PMD 与 PTE 两套 mapcount |
| `_deferred_list` / `_nr_pages` | `include/linux/mm_types.h:488` / `:477` | 挂入 `deferred_split_lru` 的节点 / 大 folio 页数 |

组合页寻址:`_compound_head()`(`include/linux/page-flags.h:224`)/ `compound_head()`(`:255`)把尾页映射到头页,`set_compound_head()`(`:257`)在 `prep_compound_tail()` 中写入 `compound_info`;`compound_order()`(`include/linux/mm.h:1788`)先测 `PG_head` 再读 `folio_large_order()`(`:1764`),没有 `PG_head` 就返回 0,因此**不持引用也能调用**。

### 2.3 THP 相关标志位

| 标志 | 定义位置 | 含义与维护者 |
| ---- | -------- | ----------- |
| `PG_head` | `include/linux/page-flags.h:100` | 头页标记;`prep_compound_page()`(`mm/page_alloc.c:721`)置位、`__split_folio_to_order()`(`mm/huge_memory.c:3784`)清除;`PageCompound()`(`:320`)结合 `compound_info` 位 0 判断 |
| `PG_anon_exclusive`(= `PG_owner_2`) | `include/linux/page-flags.h:146` | 匿名页是否独占映射;`folio_add_anon_rmap_*()` 带 `RMAP_EXCLUSIVE` 时置位,`folio_try_share_anon_rmap_pmd()` 清除;PMD 映射只在头页,PTE 映射每页都有 |
| `PG_partially_mapped` / `PG_large_rmappable` / `PG_has_hwpoisoned` | `include/linux/page-flags.h:194` / `:193` / `:192` | "部分页已解除映射"(`deferred_split_folio(folio, true)` 置位,延迟拆分主因)/ 可 rmap 反查 / 含 hwpoison 页 |
| `VM_HUGEPAGE` / `VM_NOHUGEPAGE` / `VM_NO_KHUGEPAGED` / `MMF_VM_HUGEPAGE` | `include/linux/mm.h:439` / `:440` / `:614` / `include/linux/mm_types.h:1965` | VMA 级偏好与禁止(`madvise()` → `hugepage_madvise()`,`mm/khugepaged.c:450`;`vma_thp_disabled()` 读取);`MMF_VM_HUGEPAGE` 表示 mm 已注册给 khugepaged |

### 2.4 `struct collapse_control`、`struct khugepaged_scan`、`struct mm_slot`

```c
/* mm/khugepaged.c:106 */
struct collapse_control {
	bool is_khugepaged;                 /* 区分后台塌缩与 MADV_COLLAPSE */
	u32 node_load[MAX_NUMNODES];        /* 每节点命中的页数 */
	unsigned int progress;              /* 本轮已扫描页数 */
	nodemask_t alloc_nmask;             /* 分配回退用的 nodemask */
	DECLARE_BITMAP(mthp_present_ptes, MAX_PTRS_PER_PTE); /* 非空 PTE 位图 */
};

/* mm/khugepaged.c:130 */
struct khugepaged_scan {                /* 唯一实例 khugepaged_scan(:136) */
	struct list_head mm_head;           /* 所有已注册 mm 的 mm_slot 链表 */
	struct mm_slot *mm_slot;            /* 当前正在扫描的 mm */
	unsigned long address;              /* 该 mm 内下一个要扫描的地址 */
};
```

- `is_khugepaged` 为假(`MADV_COLLAPSE`)时 `collapse_max_ptes_none()`/`_shared()`/`_swap()`(`mm/khugepaged.c:367`/`:406`/`:434`)一律返回 `HPAGE_PMD_NR`,不受 `max_ptes_*` 限制。
- `node_load[]`/`alloc_nmask` 供 `collapse_find_target_node()`(`:1033`)选目标节点;`mthp_present_ptes` 是 512 位位图,`collapse_scan_pmd()` 为每个非空 PTE 置位,`mthp_collapse()` 按子区间占用率决定尝试哪个 order;`khugepaged_scan` 是游标,`mm_slot == NULL` 表示刚走完一轮。
- `struct mm_slot`(`mm/mm_slot.h:15`)只有 `hash`、`mm_node`(串入 `mm_head`)、`mm`;`__khugepaged_enter()` 分配它并 `mmgrab(mm)`,`__khugepaged_exit()`(`:596`)在进程退出时摘除并 `mmdrop()`。

### 2.5 `enum scan_result` 与 `transparent_hugepage_flags`

`enum scan_result`(`mm/khugepaged.c:33`)是塌缩路径的统一返回值,常见的有 `SCAN_SUCCEED`、`SCAN_EXCEED_NONE_PTE`(空 PTE 太多)、`SCAN_EXCEED_SWAP_PTE`、`SCAN_EXCEED_SHARED_PTE`、`SCAN_PTE_UFFD`、`SCAN_PAGE_COUNT`(被 GUP pin)、`SCAN_PAGE_LOCK`、`SCAN_PAGE_LRU`、`SCAN_LACK_REFERENCED_PAGE`(khugepaged 要求至少一页被访问过)、`SCAN_ALLOC_HUGE_PAGE_FAIL`、`SCAN_CGROUP_CHARGE_FAIL`;`MADV_COLLAPSE` 用 `madvise_collapse_errno()`(`:3198`)映射成 `-ENOMEM`/`-EBUSY`/`-EAGAIN`/`-EINVAL`。

`transparent_hugepage_flags`(`mm/huge_memory.c:61`)每一位对应 `enum transparent_hugepage_flag`(`include/linux/huge_mm.h:48`):`TRANSPARENT_HUGEPAGE_FLAG`(always)、`_REQ_MADV_FLAG`(madvise)、`_DEFRAG_*`、`_USE_ZERO_PAGE_FLAG`、`_UNSUPPORTED`;初值由 Kconfig 决定(`mm/huge_memory.c:62`–`:70`)。`thp_disabled_by_hw()`(`include/linux/huge_mm.h:385`)只测 `_UNSUPPORTED`,`hugepage_init()`(`mm/huge_memory.c:1093`)在硬件不支持时置上。

## 3. 核心流程

### 3.0 总览

```text
缺页  __handle_mm_fault → create_huge_pmd → do_huge_pmd_anonymous_page
       → vma_alloc_anon_folio_pmd → 伙伴系统(order-9,GFP_TRANSHUGE|__GFP_COMP)
       → map_anon_folio_pmd_nopf → set_pmd_at
映射  zap_huge_pmd / change_huge_pmd / move_huge_pmd / copy_huge_pmd / follow_huge_pmd(GUP)
拆分  PMD 级:split_huge_pmd → __split_huge_pmd → __split_huge_pmd_locked → 512 PTE
       folio 级:split_huge_page/split_folio → __split_huge_page_to_list_to_order
                 → __folio_split → unmap_folio → __folio_freeze_and_split_unmapped → remap_page
       延迟拆分:deferred_split_folio → deferred_split_lru → deferred_split_scan(shrinker)
塌缩  khugepaged → khugepaged_do_scan → collapse_scan_mm_slot → collapse_single_pmd
       → collapse_scan_pmd → mthp_collapse → collapse_huge_page
       → alloc_charge_folio / __collapse_huge_page_isolate / __collapse_huge_page_copy
       → map_anon_folio_pmd_nopf
```

### 3.1 分配:缺页路径

1. `__handle_mm_fault()`(`mm/memory.c:6672`):`pud_alloc()` 后若 `pud_none && thp_vma_allowable_order(PUD_ORDER)` 则 `create_huge_pud()`;`pmd_alloc()` 后用 `pud_trans_unstable()` 排除竞争,再判 `pmd_none(*vmf.pmd) && thp_vma_allowable_order(vma, vm_flags, TVA_PAGEFAULT, PMD_ORDER)`(`:6732`),成立才 `create_huge_pmd()`(`:6444`:匿名 → `do_huge_pmd_anonymous_page()`,文件 → `vma->vm_ops->huge_fault()`,否则 `VM_FAULT_FALLBACK`),不成立则走 `handle_pte_fault()`。
2. `do_huge_pmd_anonymous_page()`(`mm/huge_memory.c:1562`):`thp_vma_suitable_order()`(`include/linux/huge_mm.h:224`)检查 2 MiB 是否完整落在 VMA 内 → `vmf_anon_prepare()` → `khugepaged_enter_vma()` → 读缺页且 `transparent_hugepage_use_zero_page()` 打开时走 `set_huge_zero_folio()`(`:1550`)的零页快路径,否则进 `__do_huge_pmd_anonymous_page()`(`:1424`)。
3. `__do_huge_pmd_anonymous_page()`:`vma_alloc_anon_folio_pmd()` 分配 folio → `pte_alloc_one()` 预分配 PTE 页表 → `pmd_lock()` → 复查 `pmd_none()` → `check_stable_address_space()` → uffd 检查 → `pgtable_trans_huge_deposit()` → `map_anon_folio_pmd_pf()` → `mm_inc_nr_ptes()`。
4. `vma_alloc_anon_folio_pmd()`(`:1349`):`gfp = vma_thp_gfp_mask(vma)`、`order = HPAGE_PMD_ORDER`,经 `vma_alloc_folio()`(`include/linux/gfp.h:305` → `mm/mempolicy.c:2537`)→ `folio_alloc_mpol_noprof()`(`:2510`,加 `__GFP_COMP`)→ `__alloc_frozen_pages_noprof()`(`mm/page_alloc.c:5466`)→ `rmqueue()` → `prep_new_page()`(`:1896`)。**关键**:`prep_new_page()` 在 `order && (gfp_flags & __GFP_COMP)` 时调 `prep_compound_page()`(`:1901` → `:721`),即老内核 `prep_transhuge_page()` 的替代品;之后还有 `mem_cgroup_charge()`、`folio_memcg_alloc_deferred()`。
5. `map_anon_folio_pmd_nopf()`(`:1400`):`folio_mk_pmd()` → `maybe_pmd_mkwrite(pmd_mkdirty())` → `folio_add_new_anon_rmap(..., RMAP_EXCLUSIVE)` → `folio_add_lru_vma()` → `set_pmd_at()` → `update_mmu_cache_pmd()` → `deferred_split_folio(folio, false)`。

`vma_thp_gfp_mask()`(`mm/huge_memory.c:1523`)把 `defrag` 翻译成 GFP:`always` → `GFP_TRANSHUGE`(非 madvise 加 `__GFP_NORETRY`),`defer` → `GFP_TRANSHUGE_LIGHT | __GFP_KSWAPD_RECLAIM`,`defer+madvise`/`madvise` → 仅 madvise 的 VMA 加 `__GFP_DIRECT_RECLAIM`,`never` → `GFP_TRANSHUGE_LIGHT`。`GFP_TRANSHUGE_LIGHT`(`include/linux/gfp_types.h:381`)含 `__GFP_COMP` 但不含 `__GFP_DIRECT_RECLAIM`,故只有 `always`/madvise 的 VMA 才做直接回收与压缩。

### 3.2 映射与访问:各路径对 huge PMD 的特化

- **判定**:`pmd_trans_huge()`(`arch/x86/include/asm/pgtable.h:297`,x86 用 `_PAGE_PSE`,`arch/x86/include/asm/pgtable_types.h:58`)/ `pmd_leaf()`(`:291`)/ `pmd_is_huge()`(`include/linux/huge_mm.h:445`,把 migration/device 私有项也算"大叶子")。
- **加锁**:`__pmd_trans_huge_lock()`(`mm/huge_memory.c:3063`)拿 `pmd_lock()` 后复查 `pmd_is_huge()`,失败立即放锁返回 NULL。
- **解除映射**:`zap_huge_pmd()`(`:2597`)用 `pmdp_huge_get_and_clear_full()` 清 PMD 并刷 TLB,递减 mapcount/引用,`zap_deposited_table()` 取回页表。
- **改权限/搬家**:`change_huge_pmd()`(`:2781`)在 `pmdp_invalidate_ad()` 后 `pmd_modify()` + `set_pmd_at()`,返回 `HPAGE_PMD_NR` 表示需刷 TLB;`move_huge_pmd()`(`:2678`)用 `double_pt_lock()` 同锁新旧 PMD,跨页表时 `withdraw()` + `deposit()`。
- **fork/GUP**:`copy_huge_pmd()`(`:1960`)复制 PMD 并做写位 COW;`follow_pmd_mask()`(`mm/gup.c:905`)在 `FOLL_SPLIT_PMD` 时先 `split_huge_pmd()`(`:939`–`:941`),再调 `follow_huge_pmd()`(`:708`),`FOLL_WRITE` 走 `can_follow_write_pmd()`,`!pmd_write && gup_must_unshare()` 返回 `-EMLINK`,`*page_mask = HPAGE_PMD_NR - 1`。
- **写保护/访问位/NUMA**:`do_huge_pmd_wp_page()`(`:2196`,huge zero PMD 走 `do_huge_zero_wp_pmd()`,`:2164`)/ `huge_pmd_set_accessed()`(`:2154`)/ `do_huge_pmd_numa_page()`(`:2349`)。

### 3.3 拆分 PMD:`__split_huge_pmd()` 把 1 个 PMD 换成 512 个 PTE

调用链:`split_huge_pmd()` 宏(`include/linux/huge_mm.h:460`,先 `pmd_is_huge()` 再调)或 `split_huge_pmd_address()`(`mm/huge_memory.c:3544`)→ `__split_huge_pmd()`(`:3528`,mmu_notifier + `pmd_lock`)→ `split_huge_pmd_locked()`(`:3520`)→ `__split_huge_pmd_locked()`(`:3233`),按四种情况分支:非匿名 VMA 清 PMD 后直接 zap 或转成 512 个 PTE 级 migration entry(不动 folio);huge zero PMD 由 `__split_huge_zero_page_pmd()`(`:3187`)填 512 个 `pte_mkspecial()` 零页 PTE;migration/device private entry 按 `write`/`anon_exclusive`/`young`/`dirty` 重建 512 个 swap 形式的 PTE;**普通匿名 present PMD**(主线,见 4.2)则是 `pmdp_invalidate()` 原子失效并刷掉 huge TLB → `pgtable_trans_huge_withdraw()` 取回页表 → `folio_ref_add(folio, HPAGE_PMD_NR - 1)` + `folio_add_anon_rmap_ptes()` 换 mapcount → `set_ptes(..., HPAGE_PMD_NR)` → `pmd_populate()`。

`freeze` 参数来自迁移路径(`try_to_unmap_one()` 带 `TTU_SPLIT_HUGE_PMD`,`mm/rmap.c:2293`):置位时直接写 migration entry 而非 PTE,使 `remove_migration_ptes()` 能一次处理 512 项。

### 3.4 拆分 folio:`split_huge_page()` 与延迟拆分队列

调用链:`split_huge_page()`(`include/linux/huge_mm.h:422`)→ `split_huge_page_to_list_to_order()`(`:412`)→ `__split_huge_page_to_list_to_order()`(`mm/huge_memory.c:4563`);`split_folio()`/`split_folio_to_list()`(`include/linux/huge_mm.h:106`、`mm/huge_memory.c:4634`)是 folio 版本,都汇入 `__folio_split()`(`mm/huge_memory.c:4268`):

1. **检查与加锁**:`folio_check_splittable()`(`mm/huge_memory.c:4045`)拒绝已截断、回写中、huge zero folio、swapcache 不合规等情况(匿名 folio 不能拆到 order-1);匿名页 `folio_get_anon_vma()` + `anon_vma_lock_write()`,文件页 `filemap_release_folio()` + `xas_split_alloc()` + `i_mmap_lock_read()`。
2. **解除映射**:`unmap_folio()`(`:3633`)对匿名页走 `try_to_migrate(TTU_RMAP_LOCKED | TTU_SYNC | TTU_BATCH_FLUSH | TTU_SPLIT_HUGE_PMD)`,对文件页走 `try_to_unmap()`。
3. **切分与重建**:`__folio_freeze_and_split_unmapped()`(`:4092`)在关中断 + `xas_lock()` 下冻结引用、`__split_folio_to_order()`(`:3784`)复制元数据、处理 LRU;`remap_page()`(`:3731`)对匿名页调 `remove_migration_ptes()` 换回 512 个 PTE,再逐个 `folio_unlock()`。

**延迟拆分队列**:`deferred_split_folio()`(`mm/huge_memory.c:4681`)把 `folio_order > 1` 的大页挂到 per-memcg 的 `deferred_split_lru`;主要触发点是 `folio_remove_rmap_pmd()` 发现"部分映射"时(`mm/rmap.c:1896`,置 `PG_partially_mapped`)。`deferred_split_scan()`(`mm/huge_memory.c:4781`)作为 `thp-deferred_split` shrinker 在压力下对 `PG_partially_mapped` 或 `thp_underused()`(零页过多)的 folio 执行 `split_folio()`;回收路径也会直接拆:`shrink_folio_list()` 在 swap 分配失败时 `split_folio_to_list()`(`mm/vmscan.c:1286`),部分映射的匿名大页先拆再说(`mm/vmscan.c:1277`)。

### 3.5 塌缩:khugepaged 与 `MADV_COLLAPSE`

`khugepaged()` 主循环是 `khugepaged_do_scan()` + `khugepaged_wait_work()`(`:3067`):有 mm 要扫就按 `scan_sleep_millisecs` 睡,否则 `wait_event_freezable()`;分配失败一次后 `khugepaged_alloc_sleep()`(`:984`)按 `alloc_sleep_millisecs` 退避。`collapse_scan_pmd()` 对 512 个 PTE 体检(空/零页 ≤ `max_ptes_none`、swap ≤ `max_ptes_swap`、共享 ≤ `max_ptes_shared`、无 uffd、匿名 LRU 页、引用干净,khugepaged 还要求至少一页被访问过),通过后放锁进入 `mthp_collapse()` → `collapse_huge_page()`:

1. **分配并计费**:`alloc_charge_folio()`(`mm/khugepaged.c:1250`)用 `alloc_hugepage_khugepaged_gfpmask()`(`:1027`,`khugepaged/defrag` 决定 `GFP_TRANSHUGE`/`GFP_TRANSHUGE_LIGHT`)在 `collapse_find_target_node()` 选的节点上 `__folio_alloc()` 并 `mem_cgroup_charge()`。**故意在无 mmap_lock 时做**,避免分配引发的回收/压缩与 mmap_lock 互等。
2. **重新校验**:读锁下 `hugepage_vma_revalidate()`(`:1064`)→ `find_pmd_or_thp_or_none()`;有 swap 项时 `__collapse_huge_page_swapin()`(`:1159`)先换回。
3. **写锁 + 清页表 + 隔离**:`mmap_write_lock()` → 再校验 → `vma_start_write()` → `anon_vma_lock_write()` → `pmdp_collapse_flush()`(`mm/pgtable-generic.c:221`)清 PMD 并刷 2 MiB TLB;随后 `pte_offset_map_lock()` + `__collapse_huge_page_isolate()`(`:687`)逐页 `folio_trylock()`、查引用、`folio_isolate_lru()`,失败则 `pmd_populate()` 恢复。
4. **拷贝与建立映射**:`__collapse_huge_page_copy()`(`:945`)用 `copy_mc_user_highpage()` 逐页拷贝,成功后清 PTE、`folio_remove_rmap_ptes()`、`folio_put()` 旧页;`__folio_mark_uptodate()` → `pgtable_trans_huge_deposit()` → `map_anon_folio_pmd_nopf()`(`mm/huge_memory.c:1400`)内部 `set_pmd_at()`,与缺页路径共用。

`madvise(MADV_COLLAPSE)` 走 `madvise_collapse()`(`mm/khugepaged.c:3230`):`cc->is_khugepaged = false`,忽略 `max_ptes_*` 与 referenced 检查,但仍要通过 `thp_vma_allowable_orders(..., TVA_FORCED_COLLAPSE, ...)`。

### 3.6 `split_huge_pmd()` 与 `split_huge_page()` 的区别

| 维度 | `split_huge_pmd()`(`mm/huge_memory.c:3528`) | `split_huge_page()`(`include/linux/huge_mm.h:422` 内联) |
| ---- | ------------------------------------------- | ------------------------------------------ |
| 对象/物理页 | 一个 PMD 页表项,folio 仍是 order-9 大页 | 一个物理 folio,切成 512 个 order-0 folio |
| 锁/触发者 | 只要 `pmd_lock`;mprotect、mremap、GUP `FOLL_SPLIT_PMD`、`TTU_SPLIT_HUGE_PMD` | `folio_trylock()` + `anon_vma_lock_write()`;回收、迁移、`MADV_PAGEOUT`、uffd |
| 失败/统计 | 回退到 PTE 即可;`THP_SPLIT_PMD`(`:3253`) | `-EAGAIN`/`-EBUSY`;`THP_SPLIT_PAGE`/`_FAILED`(`:4468`) |

## 4. 关键代码走读

### 4.1 `mm/huge_memory.c:1562(do_huge_pmd_anonymous_page)`

外层 `do_huge_pmd_anonymous_page()` 先做 `thp_vma_suitable_order()` 对齐/范围检查、`vmf_anon_prepare()`、`khugepaged_enter_vma()`,然后对"读缺页 + `use_zero_page`"走 `set_huge_zero_folio()`(`mm/huge_memory.c:1550`)的零页快路径,其余交给 `__do_huge_pmd_anonymous_page()`(`mm/huge_memory.c:1424`):

```c
static vm_fault_t __do_huge_pmd_anonymous_page(struct vm_fault *vmf)
{
	unsigned long haddr = vmf->address & HPAGE_PMD_MASK; /* ... */

folio = vma_alloc_anon_folio_pmd(vma, vmf->address);
if (unlikely(!folio))
	return VM_FAULT_FALLBACK;

pgtable = pte_alloc_one(vma->vm_mm);      /* 拆分时要 deposit 回 PMD */
/* ... 失败则 ret = VM_FAULT_OOM; goto release; ... */

vmf->ptl = pmd_lock(vma->vm_mm, vmf->pmd);
if (unlikely(!pmd_none(*vmf->pmd))) {
	goto unlock_release;
} else {
	ret = check_stable_address_space(vma->vm_mm);
	if (ret)
		goto unlock_release;
	if (userfaultfd_missing(vma)) {
		/* ... 放锁、folio_put、pte_free、handle_userfault ... */
		return ret;
	}
	pgtable_trans_huge_deposit(vma->vm_mm, vmf->pmd, pgtable);
	map_anon_folio_pmd_pf(folio, vmf->pmd, vma, haddr);
	mm_inc_nr_ptes(vma->vm_mm);
	spin_unlock(vmf->ptl);
}
return 0;
```

- **先分配 folio,再分配页表**:大页分配可能睡眠(直接回收/压缩),不能在 `pmd_lock()` 里做;页表必须在加锁前准备好,因为 `pgtable_trans_huge_deposit()` 不允许失败。
- 分配失败返回 `VM_FAULT_FALLBACK`,让 `__handle_mm_fault()` 回退到 `handle_pte_fault()` 用小页重试——THP "graceful fallback"(优雅回退)的体现。
- `pmd_lock()` 后第一件事是 `pmd_none()` 复查:加锁前可能有别的线程填了 PMD;`check_stable_address_space()` 与 `userfaultfd_missing()` 分别处理 OOM 稳定性与 uffd 接管。`pgtable_trans_huge_deposit()`(`mm/pgtable-generic.c:168`)把页表挂到 PMD 上,拆分时 `pgtable_trans_huge_withdraw()` 取回;`map_anon_folio_pmd_pf()`(`mm/huge_memory.c:1414`)在锁内 `set_pmd_at()` 并 `update_mmu_cache_pmd()`。

### 4.2 `mm/huge_memory.c:3233(__split_huge_pmd_locked)`

```c
/* 匿名 present PMD 分支,mm/huge_memory.c:3372 起 */
old_pmd = pmdp_invalidate(vma, haddr, pmd);   /* 原子置 not-present + 刷 huge TLB */
page = pmd_page(old_pmd);
folio = page_folio(page);
if (pmd_dirty(old_pmd)) {
	dirty = true;
	folio_set_dirty(folio);
}
write = pmd_write(old_pmd);
young = pmd_young(old_pmd);
soft_dirty = pmd_soft_dirty(old_pmd);
uffd_wp = pmd_uffd(old_pmd);

anon_exclusive = PageAnonExclusive(page);
if (freeze && anon_exclusive &&
    folio_try_share_anon_rmap_pmd(folio, page))
	freeze = false;
if (!freeze) {
	rmap_t rmap_flags = RMAP_NONE;

	folio_ref_add(folio, HPAGE_PMD_NR - 1);
	if (anon_exclusive)
		rmap_flags |= RMAP_EXCLUSIVE;
	folio_add_anon_rmap_ptes(folio, page, HPAGE_PMD_NR,
				 vma, haddr, rmap_flags);
}
```

- `pmdp_invalidate()`(`mm/pgtable-generic.c:201`)**原子**地把 PMD 换成 not-present 并刷掉 huge TLB 项。不能"先 `pmd_populate()` 再刷 TLB":同一虚拟地址同时存在 small 与 huge TLB 项会触发 AMD Family 10h Erratum 383(源码注释 `:3349`–`:3371`)。
- 先把 `dirty`/`write`/`young`/`soft_dirty`/`uffd_wp` 读进局部变量——PMD 失效后这些信息就没了,要原样传播到 512 个 PTE;`pmd_dirty()` 为真时顺手 `folio_set_dirty()`。
- `freeze`(迁移)必须先 `folio_try_share_anon_rmap_pmd()` 清除 `PG_anon_exclusive`,清不掉就只拆 PMD;`folio_ref_add(folio, HPAGE_PMD_NR - 1)` 把"1 个 PMD 引用"换成"512 个 PTE 引用",`folio_add_anon_rmap_ptes()` 同步把 mapcount 从 PMD 级改到 PTE 级。

后半段:`pgtable_trans_huge_withdraw()`(`:3421`)取回缺页时 deposit 的页表,`pmd_populate(mm, &_pmd, pgtable)` 只在**栈上的临时 PMD** 里建页表指针,让 `pte_offset_map()` 能定位 PTE(真正的 `*pmd` 仍是 not-present);构造好 entry 后 `set_ptes(mm, haddr, pte, entry, HPAGE_PMD_NR)`(`:3507`)一次写 512 个 PTE,`folio_remove_rmap_pmd()` 撤销 PMD 级 mapcount,最后 `smp_wmb()` + `pmd_populate(mm, pmd, pgtable)`(`:3517`)暴露真实 PMD——"先让 PTE 可见,再暴露 PMD"。

### 4.3 `mm/huge_memory.c:4268(__folio_split)`

```c
static int __folio_split(struct folio *folio, unsigned int new_order,
		struct page *split_at, struct page *lock_at,
		struct list_head *list, enum split_type split_type)
{
	bool is_anon = folio_test_anon(folio);
	int old_order = folio_order(folio);
	int ret;
	nofs_flags = memalloc_nofs_save();   /* 调用者已 folio_lock() */
	if (new_order >= old_order)
		{ ret = -EINVAL; goto out_no_memcg; }
	ret = folio_check_splittable(folio, new_order, split_type);
	if (ret)
		goto out_no_memcg;
	/* ... memcg 切换;匿名:folio_get_anon_vma + anon_vma_lock_write;
	 *     文件:filemap_release_folio + xas_split_alloc + i_mmap_lock_read ... */
	if (folio_expected_ref_count(folio) != folio_ref_count(folio) - 1) {
		ret = -EAGAIN;
		goto out_unlock;
	}
	unmap_folio(folio);
	/* ... local_irq_disable + xas_lock;校验 xas_load(&xas) == folio ... */
	ret = __folio_freeze_and_split_unmapped(folio, new_order, split_at, &xas,
			mapping, true, list, split_type, end, &nr_shmem_dropped);
	remap_page(folio, 1 << old_order, ttu_flags); /* ... 解锁 xas、逐个 folio_unlock ... */
out_no_memcg:
	if (is_pmd_order(old_order))
		count_vm_event(!ret ? THP_SPLIT_PAGE : THP_SPLIT_PAGE_FAILED);
	memalloc_nofs_restore(nofs_flags);
	return ret;
}
```

> 注:以上为节选,省略了 `folio != page_folio(split_at) || ...` 的 `-EINVAL` 检查、`out_unlock` 等错误标签;完整实现见 `mm/huge_memory.c:4268`。

- 入口断言调用者已 `folio_lock()` 且 folio 是大页;`memalloc_nofs_save()` 防止持锁期间递归分配把文件系统重新拉进来。
- `folio_check_splittable()`(`mm/huge_memory.c:4045`)拒绝:已截断(无 mapping 且非匿名)、匿名拆到 order-1、swapcache 拆到非 0 阶、huge zero folio、正在回写。
- `folio_expected_ref_count(folio) != folio_ref_count(folio) - 1` 是"除我手里的锁引用外没有多余引用"的快速判断(被 GUP pin 就不行),失败返回 `-EAGAIN`;`unmap_folio()`(`:3633`)对匿名页走 `try_to_migrate(... | TTU_SPLIT_HUGE_PMD)`:PMD 先拆成 PTE,再换成 migration entry,`remap_page()` 才能用 `remove_migration_ptes()` 一次换回 512 项。
- `__folio_freeze_and_split_unmapped()`(`:4092`)在关中断 + `xas_lock()` 下冻结引用、`__split_folio_to_order()`(`:3784`)复制 flags/mapping/index 到每个新 folio、放回 LRU(或调用者的 `list`)。

### 4.4 `mm/khugepaged.c:1287(collapse_huge_page)`

```c
result = alloc_charge_folio(&folio, mm, cc, order);   /* 锁外分配 + memcg 计费 */
if (result != SCAN_SUCCEED)
	goto out_nolock;

mmap_read_lock(mm);
result = hugepage_vma_revalidate(mm, pmd_addr, /*expect_anon=*/ true, &vma, cc, order);
/* ... find_pmd_or_thp_or_none;必要时 __collapse_huge_page_swapin ... */
mmap_read_unlock(mm);
```

读锁阶段只做校验,真正改页表在写锁阶段:

```c
mmap_write_lock(mm);
result = hugepage_vma_revalidate(mm, pmd_addr, /*expect_anon=*/ true, &vma, cc, order);
if (result != SCAN_SUCCEED)
	goto out_up_write;
vma_start_write(vma);
result = check_pmd_still_valid(mm, pmd_addr, pmd);
if (result != SCAN_SUCCEED)
	goto out_up_write;

anon_vma_lock_write(vma->anon_vma);
mmu_notifier_invalidate_range_start(&range);   /* MMU_NOTIFY_CLEAR */

pmd_ptl = pmd_lock(mm, pmd);
_pmd = pmdp_collapse_flush(vma, pmd_addr, pmd);   /* 清 PMD + 刷 2 MiB TLB */
spin_unlock(pmd_ptl);
mmu_notifier_invalidate_range_end(&range);
tlb_remove_table_sync_one();

pte = pte_offset_map_lock(mm, &_pmd, start_addr, &pte_ptl);
if (pte) {
	result = __collapse_huge_page_isolate(vma, start_addr, pte, cc,
					      order, &compound_pagelist);
	spin_unlock(pte_ptl);
} else {
	result = SCAN_NO_PTE_TABLE;
}
/* ... 失败则 pmd_populate(mm, pmd, pmd_pgtable(_pmd)) 恢复 ... */
```

- `alloc_charge_folio()`(`mm/khugepaged.c:1250`)**在锁外**分配并 `mem_cgroup_charge()`:分配可能触发直接回收/压缩,持 mmap_lock 会与缺页路径互相等待。
- 读锁阶段只做再校验与必要的 swap 换入:`hugepage_vma_revalidate()`(`:1064`)重新 `find_vma()` 并检查 `thp_vma_suitable_order()`/`thp_vma_allowable_orders()`;`__collapse_huge_page_swapin()`(`:1159`)逐个 `do_swap_page()`。
- 写锁阶段 `vma_start_write()` 拿 per-VMA 写锁,`check_pmd_still_valid()` 确认 PMD 指针没变;`anon_vma_lock_write()` 串行化并行的 split/collapse;`pmdp_collapse_flush()`(`mm/pgtable-generic.c:221`)清 PMD 并刷 2 MiB TLB,并断言 `!pmd_trans_huge(*pmdp)`。
- `__collapse_huge_page_isolate()`(`:687`)逐页加 folio 锁、查引用、`folio_isolate_lru()`,大 folio 另挂 `compound_pagelist`;失败则 `pmd_populate()` 恢复原页表。

### 4.5 `mm/khugepaged.c:2889(collapse_scan_mm_slot)` 与 `mm/khugepaged.c:1600(collapse_scan_pmd)`

```c
if (khugepaged_scan.mm_slot) {
	slot = khugepaged_scan.mm_slot;      /* 游标:接着上次扫 */
} else {
	slot = list_first_entry(&khugepaged_scan.mm_head,
			     struct mm_slot, mm_node);
	khugepaged_scan.address = 0;
	khugepaged_scan.mm_slot = slot;
}
spin_unlock(&khugepaged_mm_lock);

mm = slot->mm;
/* ... mmap_read_trylock(mm) 失败就换下一个 mm ... */
cc->progress++;
if (unlikely(collapse_test_exit_or_disable(mm)))
	goto breakouterloop;
```

游标确认后按 VMA 逐 PMD 推进:

```c
vma_iter_init(&vmi, mm, khugepaged_scan.address);
for_each_vma(vmi, vma) {
	if (!collapse_possible(vma, vma->vm_flags, TVA_KHUGEPAGED)) {
		cc->progress++;
		continue;
	}
	hstart = ALIGN(vma->vm_start, HPAGE_PMD_SIZE);
	hend = ALIGN_DOWN(vma->vm_end, HPAGE_PMD_SIZE);
	if (khugepaged_scan.address < hstart)
		khugepaged_scan.address = hstart;

	while (khugepaged_scan.address < hend) {
		bool lock_dropped = false;

		*result = collapse_single_pmd(khugepaged_scan.address,
					      vma, &lock_dropped, cc);
		khugepaged_scan.address += HPAGE_PMD_SIZE;
		if (lock_dropped)
			goto breakouterloop_mmap_lock;
		if (cc->progress >= progress_max)
			goto breakouterloop;
	}
}
/* ... breakouterloop: mmap_read_unlock;重新拿 khugepaged_mm_lock ... */
```

- `khugepaged_scan.mm_slot` 是游标:非空表示上轮停在某个 mm,为空就取链表头并把 `address` 清零;`spin_unlock(&khugepaged_mm_lock)` 之后才 `mmap_read_trylock()`,避免在自旋锁里睡眠。
- `collapse_test_exit_or_disable()`(`mm/khugepaged.c:496`)在 `mm_users == 0` 或 `MMF_DISABLE_THP_COMPLETELY` 时中止;`collapse_possible()`(`:582`)用 `thp_vma_allowable_orders(..., TVA_KHUGEPAGED, ...)` 过滤 VMA。
- `hstart`/`hend` 把扫描范围裁剪到能放下完整 2 MiB 的区间,`address` 每轮前进 `HPAGE_PMD_SIZE`;`lock_dropped` 为真说明下层已放掉 mmap_lock(塌缩要分配大页),必须立刻跳出;`progress >= progress_max` 则本轮配额用完。

`collapse_scan_pmd()`(`mm/khugepaged.c:1600`)是每个 PMD 的体检函数:`find_pmd_or_thp_or_none()`(`:1125`)区分 `SCAN_NO_PTE_TABLE`/`SCAN_PMD_MAPPED`/`SCAN_SUCCEED`;`enabled_orders != BIT(HPAGE_PMD_ORDER)` 时把 `max_ptes_none` 放宽到 511(mTHP 需要完整 512 位位图);`pte_none_or_zero()`(`:351`)把 `pte_none` 与共享零页同等看待,空 PTE 超限立即 `SCAN_EXCEED_NONE_PTE`,非 present 超 `max_ptes_swap` 放弃,带 uffd 标志的 swap 项一律拒绝,khugepaged 还要求 `referenced > 0`。通过后**先放 mmap_lock 再调 `mthp_collapse()`**(`:1498`),后者逐 order 调 `collapse_huge_page()`(`:1532`)并置 `*lock_dropped = true`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_TRANSPARENT_HUGEPAGE` | `mm/Kconfig:835` | 总开关;`depends on HAVE_ARCH_TRANSPARENT_HUGEPAGE && !PREEMPT_RT`,`select COMPACTION`/`XARRAY_MULTI`/`MM_ID`;关闭后 `pmd_trans_huge()` 恒为 0(`include/linux/pgtable.h:2092`) |
| `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS` / `_MADVISE` / `_NEVER` | `mm/Kconfig:859` / `:866` / `:875` | 编译期默认 `enabled=always`/`madvise`/`never`,置 `TRANSPARENT_HUGEPAGE_FLAG`/`_REQ_MADV_FLAG` 或全不置 |
| `CONFIG_HAVE_ARCH_TRANSPARENT_HUGEPAGE_PUD` | 架构 Kconfig | 打开后 `create_huge_pud()`、`__split_huge_pud()`、`change_huge_pud()` 才有实现 |
| `CONFIG_PGTABLE_HAS_HUGE_LEAVES` | `mm/Kconfig` | `HPAGE_PMD_*` 宏与 `pmd_leaf()` 的基础;关闭时 `BUILD_BUG()` |
| `CONFIG_SYSFS` / `CONFIG_DEBUG_FS` | — / `lib/Kconfig.debug` | 提供 `/sys/kernel/mm/transparent_hugepage/`(`mm/huge_memory.c:975`)与 `/sys/kernel/debug/split_huge_pages`(`:5189`) |

### 5.2 运行期开关与观测点

| 接口 | 位置 | 说明 |
| ---- | ---- | ---- |
| `.../enabled` | `mm/huge_memory.c:513` | `always`/`madvise`/`never`;写入触发 `start_stop_khugepaged()`(`mm/khugepaged.c:3159`) |
| `.../defrag` | `mm/huge_memory.c:616` | `always`/`defer`/`defer+madvise`/`madvise`/`never`,决定 `vma_thp_gfp_mask()` |
| `.../{use_zero_page,hpage_pmd_size,shrink_underused}` | `:630` / `:638` / `:658` | 零页映射 / `HPAGE_PMD_SIZE` / 欠用页拆分 |
| `.../hugepages-<size>kB/{enabled,stats/*}` | `mm/huge_memory.c:930` / `:811` 起 | 按 order 控制 `always`/`madvise`/`inherit`/`never`;2048kB 即 PMD 级 |
| `.../khugepaged/{defrag,pages_to_scan}` | `mm/khugepaged.c:245` / `:211` | 直接回收压缩 / 每轮扫描页数(4096) |
| `.../khugepaged/{scan,alloc}_sleep_millisecs` | `mm/khugepaged.c:171` / `:187` | 两轮间休眠(10000 ms)/ 分配失败退避(60000 ms) |
| `.../khugepaged/max_ptes_{none,swap,shared}` | `mm/khugepaged.c:277` / `:303` / `:329` | 空 PTE(511)/ swap(64)/ 共享(256) |
| `.../khugepaged/{pages_collapsed,full_scans}` | `mm/khugepaged.c:220` / `:229` | 只读:塌缩页数、扫描轮数 |
| `prctl(PR_SET_THP_DISABLE)` | `kernel/sys.c:2508(prctl_set_thp_disable)` | 置 `MMF_DISABLE_THP_COMPLETELY`;带 `PR_THP_DISABLE_EXCEPT_ADVISED` 则只放行 `VM_HUGEPAGE` |
| `madvise(MADV_HUGEPAGE/NOHUGEPAGE/COLLAPSE)` | `mm/khugepaged.c:450` / `:3230` | 置/清 `VM_HUGEPAGE`、`VM_NOHUGEPAGE`;`MADV_COLLAPSE` 同步塌缩,忽略 `max_ptes_*` |
| `/proc/vmstat` 的 `thp_*` / `THPeligible:` / tracepoint | `include/linux/vm_event_item.h:87`–`:110` / `include/linux/huge_mm.h:96` / `include/trace/events/huge_memory.h:56`–`:251` | `thp_fault_alloc`、`thp_collapse_alloc`、`thp_split_page`、`thp_split_pmd`、`thp_deferred_split_page`;`mm_khugepaged_scan_pmd`、`mm_collapse_huge_page*` |

> `hugepage_init()`(`mm/huge_memory.c:1093`)在物理内存少于 512 MB 时把 `transparent_hugepage_flags` 清零(小内存默认关闭 THP)。

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph MM["内存管理核心"]
        THP["mm/huge_memory.c<br/>分配 / 拆分 / zap / change / move"]
        KHP["mm/khugepaged.c<br/>塌缩"]
    end
    subgraph UP["上游:调用者"]
        FAULT["mm/memory.c<br/>__handle_mm_fault"]
        GUPC["mm/gup.c<br/>follow_huge_pmd"]
        VMSCAN["mm/vmscan.c<br/>shrink_folio_list"]
        MADV["mm/madvise.c<br/>MADV_COLLAPSE"]
    end
    subgraph DOWN["下游:依赖"]
        PA["mm/page_alloc.c<br/>order-9 + __GFP_COMP"]
        RMAP["mm/rmap.c<br/>mapcount / try_to_unmap"]
        MEMCG["mm/memcontrol.c<br/>deferred_split_lru"]
    end
    FAULT --> THP
    GUPC --> THP
    VMSCAN -->|"split_folio_to_list"| THP
    MADV --> KHP
    KHP -->|"__folio_alloc + copy"| PA
    THP -->|"alloc_pages(order=9)"| PA
    THP --> RMAP
    KHP --> RMAP
    THP --> MEMCG

```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| `mm/memory.c` | 缺页路径的 PMD 级入口;`do_set_pmd()` 把页缓存大 folio 直接映射成 PMD | `create_huge_pmd()`(`:6444`)、`do_set_pmd()`(`:5662`)、`alloc_anon_folio()`(`:5356`) |
| `mm/page_alloc.c` / `mm/compaction.c` | 提供 order-9 物理页并完成组合页元数据初始化;失败时触发直接压缩 | `__alloc_frozen_pages_noprof()`(`mm/page_alloc.c:5466`)→ `prep_new_page()`(`:1896`)→ `prep_compound_page()`(`:721`);`__GFP_COMP` 来自 `GFP_TRANSHUGE_LIGHT`(`include/linux/gfp_types.h:381`) |
| `mm/rmap.c` / `mm/vmscan.c` | PMD/PTE 两套 mapcount;`TTU_SPLIT_HUGE_PMD` 让 unmap 先拆 PMD;部分映射时入延迟拆分队列,`deferred_split_scan` 作为 shrinker 被调用 | `try_to_unmap_one()`(`mm/rmap.c:2293`)、`deferred_split_folio()`(`:1896`)、`shrink_folio_list()`(`mm/vmscan.c:1277`/`:1286`) |
| `mm/migrate.c` / `mm/userfaultfd.c` | 迁移前用 `split_huge_pmd(..., freeze=true)` 换成 migration entry;uffd 写保护的 PTE 让塌缩失败(`SCAN_PTE_UFFD`) | `__split_huge_pmd_locked()` 的 `freeze` 分支、`remap_page()`;`mm/userfaultfd.c:1647` |
| `mm/gup.c` / `mm/madvise.c` | GUP 跟随 huge PMD(`FOLL_SPLIT_PMD` 先拆,`PageAnonExclusive` 与 `gup_must_unshare()` 配合);`MADV_HUGEPAGE/NOHUGEPAGE` 改 VMA 标志,`MADV_COLLAPSE` 同步塌缩 | `follow_pmd_mask()`(`mm/gup.c:905`)、`follow_huge_pmd()`(`:708`)、`hugepage_madvise()`(`mm/khugepaged.c:450`)、`madvise_collapse()`(`:3230`) |
| `mm/memcontrol.c` | `deferred_split_lru` 是 per-memcg 的 `list_lru`;`folio_memcg_alloc_deferred()` 预分配节点 | `__folio_unqueue_deferred_split()`(`mm/huge_memory.c:4652`)、`mm/internal.h:779` |
| `kernel/sys.c` / `include/linux/khugepaged.h` | `prctl(PR_SET_THP_DISABLE)`;fork/exit 时注册状态的继承与摘除 | `prctl_set_thp_disable()`(`kernel/sys.c:2508`)、`khugepaged_fork()`(`:23`)、`khugepaged_exit()`(`:30`),调用点 `mm/mmap.c:1827`、`kernel/fork.c:1177` |

与现有文档的关系:

- 页表层级、`_PAGE_PSE` 与 `set_pmd_at()` 语义见 [11-mm-page-table.md](./11-mm-page-table.md);order-9 空闲块与 compaction 见 [12-mm-buddy.md](./12-mm-buddy.md);`struct folio` 布局与 `compound_info` 见 [13-mm-slub.md](./13-mm-slub.md);VMA 标志与 `mmap_lock` 锁序见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md)。
- 缺页总入口与 mTHP 的 `alloc_anon_folio()` 见 [34-mm-page-fault.md](./34-mm-page-fault.md);页缓存大 folio 与 `do_set_pmd()` 见 [35-mm-page-cache.md](./35-mm-page-cache.md);`folio_add_anon_rmap_pmd()`/`_ptes()` 见 [36-mm-rmap.md](./36-mm-rmap.md);`shrink_folio_list()` 中的 `split_folio_to_list()` 见 [37-mm-reclaim.md](./37-mm-reclaim.md)。
- `THP_SWAP` 与 `split_folio()` 回退见 [38-mm-swap.md](./38-mm-swap.md);塌缩/拆分的 memcg 计费见 [40-mm-memcg.md](./40-mm-memcg.md);`split_huge_pmd(freeze=true)` 的 migration entry 见 [45-mm-migration.md](./45-mm-migration.md);`follow_huge_pmd()`/`FOLL_SPLIT_PMD`/`gup_must_unshare()` 见 [48-mm-gup.md](./48-mm-gup.md);`collapse_find_target_node()` 的 NUMA 背景见 [44-mm-numa.md](./44-mm-numa.md)。

## 7. 参考资料

### 官方文档

- `Documentation/admin-guide/mm/transhuge.rst` —— THP 用户态接口权威说明:`enabled`/`defrag`/`use_zero_page`/`hpage_pmd_size`/`shrink_underused`、`khugepaged/*` 参数、`hugepages-<size>kB` 控制、`max_ptes_*` 语义、`/proc/vmstat` 与 tracepoint。
- `Documentation/mm/transhuge.rst` —— THP 设计原则("graceful fallback"、khugepaged 自动回收大页、不需要预留)与 GUP 交互。
- `Documentation/mm/mmu_notifier.rst`、`Documentation/mm/page_migration.rst`、`Documentation/mm/page_reclaim.rst` —— invalidate range 语义、migration entry 生命周期、回收路径中的拆分与 `deferred_split_scan`。
- `Documentation/mm/page_tables.rst`、`Documentation/mm/split_page_table_lock.rst`、`Documentation/mm/process_addrs.rst` —— PMD/PUD 页表项、`pmd_lock()`/`pte_offset_map_lock()` 锁语义、mmap_lock 与 anon_vma 锁序。
- `Documentation/mm/memory-model.rst`、`Documentation/admin-guide/mm/ksm.rst`、`include/trace/events/huge_memory.h` —— `struct folio` 与 vmemmap、可对照的 KSM 合并机制、`mm_collapse_huge_page*`/`mm_khugepaged_scan*` tracepoint。

### 相关文档

- 同目录:[11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[34-mm-page-fault.md](./34-mm-page-fault.md)、[35-mm-page-cache.md](./35-mm-page-cache.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[38-mm-swap.md](./38-mm-swap.md)、[40-mm-memcg.md](./40-mm-memcg.md)、[44-mm-numa.md](./44-mm-numa.md)、[45-mm-migration.md](./45-mm-migration.md)、[48-mm-gup.md](./48-mm-gup.md)
- 跨目录:[../process/04-process.md](../process/04-process.md)(fork/exit 时 `khugepaged_fork()`/`khugepaged_exit()` 的调用时机)、[../process/06-task-struct.md](../process/06-task-struct.md)(`task_struct->mm` 与 `MMF_*` 标志)
