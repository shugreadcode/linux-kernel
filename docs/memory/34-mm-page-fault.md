# 34 缺页异常:从 CPU 异常到 PTE 填充

> **对应源码**:`arch/x86/mm/fault.c`、`mm/memory.c`、`mm/huge_memory.c`、`mm/swap_state.c`、`mm/swapfile.c`、`mm/userfaultfd.c`、`include/linux/mm_types.h`、`include/linux/mm.h`
> **内核版本**:v7.3.9

## 1. 概述

缺页异常(page fault,x86 的 `#PF`,向量 14)是 CPU 在地址翻译时发现页表项不存在、或权限不满足时触发的同步异常:CR2 保存故障地址,栈上压入 `error_code`。Linux 把它当作**按需建立映射**的入口:匿名页在这里分配、文件页从页缓存(page cache)或磁盘读入、COW(copy-on-write,写时复制)在这里断开共享、被换出的页从 swap 换入;THP(transparent huge page,透明大页)、NUMA balancing、userfaultfd 也都挂在同一条路径上。

它是"架构层与通用 MM 之间的桥梁":`arch/x86/mm/fault.c` 负责"异常 → VMA → 锁 → 信号/oops",`mm/memory.c` 负责"VMA → PTE",大页在 `mm/huge_memory.c`,swap 换入在 `mm/swap_state.c`,用户态接管在 `mm/userfaultfd.c`。

入口链(x86_64):`arch/x86/mm/fault.c:1492(exc_page_fault)` → `arch/x86/mm/fault.c:1471(handle_page_fault)` → `arch/x86/mm/fault.c:1216(do_user_addr_fault)`(用户地址)或 `arch/x86/mm/fault.c:1143(do_kern_addr_fault)`(内核地址)→ `mm/memory.c:6909(handle_mm_fault)` → `mm/memory.c:6672(__handle_mm_fault)` → `mm/memory.c:6579(handle_pte_fault)`。

与其它子系统的分工:

| 层 | 职责 | 主要文件 |
| ---- | ---- | -------- |
| 架构入口 | 读 CR2、解码 `error_code`、VMA 查找与加锁、信号/oops/exception table 修复 | `arch/x86/mm/fault.c`、`arch/x86/mm/extable.c` |
| 通用缺页 / 大页 | 逐级页表分配、PTE 状态分发、匿名页/文件页/COW/swap/NUMA/uffd;PMD/PUD 级与 mTHP | `mm/memory.c`、`mm/huge_memory.c` |
| 页缓存 / swap | `filemap_fault()`、`->fault`/`->map_pages`;swap cache 查找、预读、swap IO | `mm/filemap.c`、`mm/swap_state.c`、`mm/swapfile.c` |
| userfaultfd / VMA 锁 / rmap、LRU | 缺页转发用户态;maple tree 查找、per-VMA 锁、栈扩展;建立 rmap、加入 LRU | `mm/userfaultfd.c`、`mm/mmap_lock.c`、`mm/rmap.c`、`mm/vmscan.c` |

## 2. 关键数据结构

### 2.1 `struct vm_fault` — `include/linux/mm.h:753`

一次缺页的完整上下文,由 `__handle_mm_fault()` 在栈上构造(`mm/memory.c:6675`),传给各个 `do_*_page()` 与 `vm_ops->fault()`。

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `vma` / `gfp_mask` / `pgoff` / `address` / `real_address` | `include/linux/mm.h:755`-`759`,`const` 子结构 | `address` 已页对齐(`mm/memory.c:6677`);`real_address` 供 userfaultfd 消息使用 |
| `flags` / `pmd` / `pud` | `include/linux/mm.h:761`、`:763`、`:765` | `enum fault_flag`(见 2.3)/ 故障地址对应的 PMD/PUD 指针 |
| `orig_pte` / `orig_pmd` | `include/linux/mm.h:769`、`:770`,union | 加锁前用 `ptep_get_lockless()` 读到的快照;写页表前都要 `pte_same()` 重新校验 |
| `cow_page` / `page` | `include/linux/mm.h:775`、`:776` | `do_cow_fault()` 的副本页 / `->fault()` 返回的页或 `do_wp_page()` 找到的旧页 |
| `pte` / `ptl` / `prealloc_pte` | `include/linux/mm.h:782`、`:786`、`:790` | 仅持页表锁期间有效,`pte == NULL` 表示页表页未分配;`prealloc_pte` 是 `do_fault_around()`/`__do_fault()` 预分配、稍后 `pmd_install()` 装入的页表页 |

### 2.2 `vm_fault_t` 与 `enum vm_fault_reason` — `include/linux/mm_types.h:1668`、`:1695`

所有缺页处理函数的返回类型,按位或组合。

| 返回值 | 定义位置 | 含义 |
| ------ | -------- | ---- |
| `VM_FAULT_OOM` (0x1) | `include/linux/mm_types.h:1696` | 分配失败;用户态 → `pagefault_out_of_memory()`,内核态 → oops |
| `VM_FAULT_SIGBUS` (0x2) | `:1697` | 越界(如超过 `i_size`)、页损坏 → `SIGBUS` |
| `VM_FAULT_MAJOR` (0x4) | `:1698` | 需要读存储;只影响计数(`maj_flt`),不是错误 |
| `VM_FAULT_HWPOISON` / `_LARGE` (0x10/0x20) | `:1699`-`:1700` | 硬件 poison → `SIGBUS` |
| `VM_FAULT_SIGSEGV` (0x40) | `:1701` | `handle_mm_fault()` 自身判定权限错误 |
| `VM_FAULT_NOPAGE` (0x100) / `VM_FAULT_LOCKED` (0x200) | `:1702`-`:1703` | `->fault()` 已装好 PTE / 返回的页已加锁 |
| `VM_FAULT_RETRY` (0x400) | `:1704` | 锁已释放,架构层必须重新查找 VMA 再试 |
| `VM_FAULT_FALLBACK` (0x800) / `VM_FAULT_DONE_COW` (0x1000) / `VM_FAULT_COMPLETED` (0x4000) | `:1705`-`:1708` | 大页失败回退小页 / `->fault()` 已完成 COW / 缺页完成且锁已释放 |
| `VM_FAULT_ERROR` | `include/linux/mm_types.h:1716` | `OOM|SIGBUS|SIGSEGV|HWPOISON|HWPOISON_LARGE|FALLBACK` 的掩码 |

> v7.3.9 中**没有** `VM_FAULT_WRITE`:写权限由 `wp_page_reuse()`/`set_pte_range()` 的 `maybe_mkwrite()` 直接写进 PTE。

### 2.3 `enum fault_flag` — `include/linux/mm_types.h:1812`

| 标志 | 定义位置 | 谁设置 | 含义 |
| ---- | -------- | ------ | ---- |
| `FAULT_FLAG_WRITE` / `FAULT_FLAG_MKWRITE` | `include/linux/mm_types.h:1813`-`:1814` | `X86_PF_WRITE`(或 `X86_PF_SHSTK`)/ `do_page_mkwrite()`(`mm/memory.c:3834`) | 写缺页 / `->page_mkwrite` 期间临时置位 |
| `FAULT_FLAG_ALLOW_RETRY` / `RETRY_NOWAIT` / `KILLABLE` / `INTERRUPTIBLE` | `:1815`-`:1822` | `FAULT_FLAG_DEFAULT`(`include/linux/mm.h:707`) | 可释放锁重试 / 不可等待 / 可被信号打断 |
| `FAULT_FLAG_TRIED` | `:1818` | 重试路径(`arch/x86/mm/fault.c:1418`) | 已试过一次;在 `mm_account_fault()` 中计入 major fault |
| `FAULT_FLAG_USER` | `:1819` | `user_mode(regs)`(`arch/x86/mm/fault.c:1310`) | 缺页来自用户态上下文;决定 memcg OOM 与信号投递 |
| `FAULT_FLAG_REMOTE` / `_INSTRUCTION` / `_UNSHARE` | `:1820`-`:1821`、`:1823` | GUP / `X86_PF_INSTR` / GUP 的 unshare | 非当前 mm / 取指缺页 / 只断 COW 不写(与 `WRITE` 互斥) |
| `FAULT_FLAG_ORIG_PTE_VALID` / `FAULT_FLAG_VMA_LOCK` | `:1824`-`:1825` | `handle_pte_fault()`(`mm/memory.c:6614`)/ `do_user_addr_fault()`(`arch/x86/mm/fault.c:1343`) | `orig_pte` 有效 / 持有 per-VMA 读锁而非 mmap_lock |

### 2.4 x86 `error_code` — `arch/x86/include/asm/trap_pf.h:20`

由硬件压栈、`exc_page_fault` 作为 `error_code` 参数接收。

| 位 | 宏 | 定义位置 | 含义 |
| -- | -- | -------- | ---- |
| 0 / 1 / 2 | `X86_PF_PROT` (P) / `X86_PF_WRITE` (W) / `X86_PF_USER` (U) | `arch/x86/include/asm/trap_pf.h:21`-`:23` | 1:页存在但权限不符、0:页不存在 / 写访问 / 访问发生在 CPL=3(内核代用户访问时为 0) |
| 3 | `X86_PF_RSVD` | `:24` | 页表保留位被置位 → `pgtable_bad()`(`arch/x86/mm/fault.c:596`) |
| 4 / 5 / 6 | `X86_PF_INSTR` (I/D) / `X86_PF_PK` / `X86_PF_SHSTK` | `:25`-`:27` | 取指缺页 / protection key 拒绝(`access_error()` 直接判错)/ shadow stack 访问,按写缺页处理 |

### 2.5 非 present 叶子项:`softleaf_t` 与 PTE marker

`!pte_present()` 的 PTE 还可能是 migration、device private/exclusive、hwpoison entry 或 PTE marker。v7.3.9 用 `softleaf_t`(`include/linux/mm_types.h:313`,`swp_entry_t` 别名)统一描述,`softleaf_type()`(`include/linux/leafops.h:160`,枚举 `include/linux/leafops.h:19`)按 `val >> SWP_TYPE_SHIFT` 分类,特殊类型号在 `include/linux/swap.h:55`-`:105`。PTE marker(`pte_marker`,`include/linux/swapops.h:282`)的 offset 低 3 位是标志:

| 标志 | 定义位置 | 缺页时的处理(`handle_pte_marker()`,`mm/memory.c:4756`) |
| ---- | -------- | ------ |
| `PTE_MARKER_UFFD_WP` | `include/linux/swapops.h:284` | 区域仍注册 uffd-wp → 当作缺页处理(`do_pte_missing()`);否则清除 |
| `PTE_MARKER_POISONED` | `:294` | `VM_FAULT_HWPOISON`,优先级最高 |
| `PTE_MARKER_GUARD` | `:300` | `VM_FAULT_SIGSEGV`,等价于 `PROT_NONE` |

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    CPU["CPU: #PF<br/>CR2 = 地址, 栈 = error_code"] --> EXC["exc_page_fault()<br/>arch/x86/mm/fault.c:1492"]
    EXC --> HPF["handle_page_fault()<br/>:1471"]
    HPF -->|用户地址| DU["do_user_addr_fault()<br/>:1216<br/>lock_vma_under_rcu / lock_mm_and_find_vma"]
    DU -->|无 VMA / access_error| BAD["bad_area_*()<br/>SIGSEGV / oops"]
    DU --> HMF["handle_mm_fault()<br/>mm/memory.c:6909"]
    HMF --> HMMF["__handle_mm_fault()<br/>:6672<br/>p4d/pud/pmd_alloc, PMD/PUD 大页"]
    HMMF --> HPF2["handle_pte_fault()<br/>:6579"]
    HPF2 -->|pte_none| MISS["do_pte_missing()<br/>:4732 → do_anonymous_page / do_fault"]
    HPF2 -->|!pte_present| SWAP["do_swap_page()<br/>:4941"]
    HPF2 -->|protnone| NUMA["do_numa_page()<br/>:6353 / do_uffd_rwp()"]
    HPF2 -->|!pte_write 且写缺页| WP["do_wp_page()<br/>:4417"]
    HPF2 -->|present 且可写| ACC["ptep_set_access_flags<br/>:6655"]
    HMF --> ACC2["mm_account_fault()<br/>:6793 → 返回 VM_FAULT_*"]
```

### 3.2 架构层:`do_user_addr_fault` 的检查与锁策略

`arch/x86/mm/fault.c:1216(do_user_addr_fault)` 按以下顺序处理:

1. **不可恢复的内核错误**:内核态执行用户地址 → `page_fault_oops()`(`:1240`);`X86_PF_RSVD` → `pgtable_bad()`(`:1252`);SMAP 违例(`:1262`)→ oops。
2. **不能睡眠的上下文**:`faulthandler_disabled() || !mm`(`:1277`;宏在 `include/linux/uaccess.h:301`)→ `bad_area_nosemaphore()`,不拿锁。
3. **开中断并计数**:`local_irq_enable()`(`:1288`)后 `perf_sw_event(PERF_COUNT_SW_PAGE_FAULTS)`(`:1290`),`handle_page_fault()` 返回前再关中断(`:1489`)。
4. **错误码 → `flags`**:`X86_PF_WRITE`/`X86_PF_SHSTK` → `FAULT_FLAG_WRITE`,`X86_PF_INSTR` → `FAULT_FLAG_INSTRUCTION`(`:1298`-`:1303`);`FAULT_FLAG_USER` 取决于 `user_mode(regs)`(`arch/x86/include/asm/ptrace.h:209`,调用处 `:1310`)而**不是** `X86_PF_USER` —— 系统调用里内核代用户访问也视为用户缺页。随后对 vsyscall 页做仿真(`:1325`),它没有 VMA。
5. **两段式加锁**(`:1331`-`:1366`):用户态缺页先 `lock_vma_under_rcu()`(`mm/mmap_lock.c:325`),`access_error()`(`arch/x86/mm/fault.c:1058`)通过后带 `FAULT_FLAG_VMA_LOCK` 调 `handle_mm_fault()`;返回 `VM_FAULT_RETRY` 时放锁、检查信号,再用 `lock_mm_and_find_vma()`(`mm/mmap_lock.c:605`)拿 mmap_lock 并扩展栈(`:648`)。内核态缺页直接走后者;结果处理(`:1394`-`:1455`)见 3.10。

`fault_in_kernel_space()`(`arch/x86/mm/fault.c:1124`)按 `address >= TASK_SIZE_MAX` 判定;`do_kern_addr_fault()`(`:1143`)只排除 `spurious_kernel_fault()`(`:989`,惰性 TLB 伪缺页)后 `bad_area_nosemaphore()`(`:1203`)。内核代码访问**用户地址**出错仍走 `do_user_addr_fault`,`get_user()`/`copy_from_user()` 才能靠 exception table 修复。

### 3.3 `handle_mm_fault` → `__handle_mm_fault`

`mm/memory.c:6909(handle_mm_fault)`:

- `__set_current_state(TASK_RUNNING)`(`:6917`);`sanitize_fault_flags()`(`mm/memory.c:6867`):`UNSHARE` 只对 COW 映射有效、`VMA_LOCK|RETRY_NOWAIT` 非法 → `SIGSEGV`;`arch_vma_access_permitted()`(`:6923`)做 pkeys 检查;
- `FAULT_FLAG_USER` 时 `mem_cgroup_enter_user_fault()`(`:6937`)允许 memcg OOM 介入,`VM_DROPPABLE` 的 OOM 不致命(`:6959`);`lru_gen_enter_fault()`(`:6939`)记录 `in_lru_fault`;
- hugetlb 走 `hugetlb_fault()`(`mm/hugetlb.c:6109`),其余走 `__handle_mm_fault()`;最后 `mm_account_fault()`(`mm/memory.c:6793`)计数。

`mm/memory.c:6672(__handle_mm_fault)`(见 4.2)逐级 `p4d_alloc` → `pud_alloc` → `create_huge_pud()`(`mm/memory.c:6486`,仅文件映射)→ `pmd_alloc` → `create_huge_pmd()`(`mm/memory.c:6444`:匿名走 `do_huge_pmd_anonymous_page()`,`mm/huge_memory.c:1562`)→ 已有的 PMD 大页按 `pmd_protnone`、`!pmd_write`(`wp_huge_pmd()`,`mm/memory.c:6455`)或 `huge_pmd_set_accessed()`(`mm/huge_memory.c:2154`)处理 → 回退到 `handle_pte_fault()`;任一级分配失败返回 `VM_FAULT_OOM`。

### 3.4 `handle_pte_fault`:按 PTE 状态分发

| PTE 状态(加锁前快照) | 判定位置 | 去向 |
| ---- | ---- | ---- |
| `pmd_none(*vmf->pmd)` 或 `pte_none(orig_pte)` | `mm/memory.c:6583`、`:6616` | `do_pte_missing()`(`:4732`):匿名 → `do_anonymous_page()`,否则 `do_fault()`。**故意延迟分配页表页**,以免 `vm_ops->fault` 想装大页时暴露了空的 PTE 页 |
| `!pte_present` 且是 swap entry | `:6625`、`mm/memory.c:4962` | `do_swap_page()` |
| `!pte_present` 且是 migration/device/hwpoison/marker | `mm/memory.c:4963`-`:5011` | `migration_entry_wait()`、`VM_FAULT_HWPOISON`、`handle_pte_marker()` 等(见 4.6) |
| `pte_protnone && vma_is_accessible` | `:6628`-`:6638` | 带 `_PAGE_UFFD` → `do_uffd_rwp()`(`mm/memory.c:6324`);否则 `do_numa_page()`(`mm/memory.c:6353`) |
| present:加锁后 `!pte_same` / 写缺页且 `!pte_write` / 权限满足 | `:6644` / `:6648`-`:6650` / `:6652`-`:6660` | `update_mmu_tlb()` 后返回 0 / `do_wp_page()` / `pte_mkdirty`+`pte_mkyoung` 后 `ptep_set_access_flags()`,伪缺页时 `fix_spurious_fault()`(`mm/memory.c:6542`) |

### 3.5 匿名页

```text
do_anonymous_page()                          mm/memory.c:5481
  ├─ pte_alloc()  (页表页不存在则分配, :5498)
  ├─ 读缺页且 !mm_forbids_zeropage → 映射共享 zero page: pte_mkspecial(pfn_pte(zero_pfn()))  (:5502-5504)
  ├─ vmf_anon_prepare()  (:5532)  → 无 anon_vma 且只持 per-VMA 锁时 VM_FAULT_RETRY
  ├─ alloc_anon_folio()  (:5356): 选 mTHP order, 从最高 order 往下试 vma_alloc_folio() + mem_cgroup_charge()
  │    (:5412-5416), 回退 folio_prealloc()  (:5442); 然后 pte_offset_map_lock() + vmf_pte_changed()/pte_range_none()  (:5552-5560)
  ├─ check_stable_address_space()、userfaultfd_missing() → handle_userfault()  (:5563-5571)
  └─ map_anon_folio_pte_pf()  (:5465) → map_anon_folio_pte_nopf()  (:5445): folio_mk_pte → pte_sw_mkyoung
       → maybe_mkwrite(pte_mkdirty) → folio_add_new_anon_rmap(RMAP_EXCLUSIVE) → folio_add_lru_vma → set_ptes
```

zero page 的 PTE 带 `_PAGE_SPECIAL`,`vm_normal_page()` 对它返回 NULL,写缺页时 `wp_page_copy()` 用 `is_zero_pfn()`(`include/linux/pgtable.h:2053`)判断需清零而非拷贝(`mm/memory.c:4035`)。PMD 级 THP 由 `create_huge_pmd()` → `do_huge_pmd_anonymous_page()`(`mm/huge_memory.c:1562`)分配整个 PMD 页(`mm/huge_memory.c:1424`),只读时映射 `huge_zero_folio`(`mm/huge_memory.c:1576`)。

### 3.6 文件页

`do_fault()`(`mm/memory.c:6174`)对没有 `->fault` 的 VMA 加锁复查后返回 `SIGBUS`/`NOPAGE`(`:6183`-`:6200`),其余按 flags 分三路:

| 条件 | 去向 | 要点 |
| ---- | ---- | ---- |
| 读缺页 | `do_read_fault()`(`mm/memory.c:6050`) | 先 `do_fault_around()`(`mm/memory.c:6004`)用 `vm_ops->map_pages` 批量映射已缓存的邻页(默认 16 页,`mm/memory.c:5944`;在 `rcu_read_lock` 下调用,所以先 `prealloc_pte`),再 `__do_fault()` → `finish_fault()` |
| 写缺页、非共享 | `do_cow_fault()`(`mm/memory.c:6082`) | `folio_prealloc()` 分配副本放入 `vmf->cow_page`,`__do_fault()` 读出页缓存页,`copy_mc_user_highpage()` 拷贝(`:6106`),`finish_fault()` 把**副本**装进页表(`mm/memory.c:5781`-`:5790`) |
| 写缺页、共享 | `do_shared_fault()`(`mm/memory.c:6124`) | `__do_fault()` → `->page_mkwrite`(`do_page_mkwrite()`,`mm/memory.c:3834`)→ `finish_fault()` → `fault_dirty_shared_page()`(`mm/memory.c:3867`)置脏并限速 |

`__do_fault()`(`mm/memory.c:5592`)调用 `vm_ops->fault()` 并处理 hwpoison(`:5625`)与加锁(`:5641`);普通文件系统的 `->fault` 是 `filemap_fault()`(`mm/filemap.c:3560`):页缓存命中则预读并锁页,未命中则同步预读后 `__filemap_get_folio(FGP_CREAT|FGP_FOR_MMAP)` 读盘并返回 `VM_FAULT_MAJOR`,超过 `i_size` 返回 `VM_FAULT_SIGBUS`,等锁需睡眠时经 `lock_folio_maybe_drop_mmap()`(`mm/filemap.c:3305`)放锁并返回 `VM_FAULT_RETRY`。

`finish_fault()`(`mm/memory.c:5823`)是装页表的统一出口:检查 `i_size`(`:5859`),PMD 可映射的大 folio 试 `do_set_pmd()`(`mm/memory.c:5662`),否则 `pmd_install()`/`pte_alloc()`(`:5880`-`:5881`);计算可整块映射的 `nr_pages`(`:5887`-`:5905`),加锁复查后 `set_pte_range()`(`mm/memory.c:5758`)建立 rmap 并 `set_ptes()`。

### 3.7 swap 换入

`do_swap_page()`(`mm/memory.c:4941`)骨架见 4.6:`pte_unmap_same()` 确认 PTE 没变 → 按 `softleaf_type()` 分流 → `get_swap_device()` 防 swapoff → `swap_cache_get_folio()`(`mm/swap_state.c:93`)查 swap cache → 未命中时 `SWP_SYNCHRONOUS_IO` 设备走 `swapin_sync()`(`mm/swap_state.c:700`,可整 folio 换入),否则 `swapin_readahead()`(`mm/swap_state.c:1004`)按 `page-cluster` 做 cluster 预读或 `swap_vma_readahead()`(`mm/swap_state.c:932`)沿 VMA 预读 → `folio_lock_or_retry()`(可能返回 `VM_FAULT_RETRY`)→ 加锁复查 `pte_same`(大 folio 要求整段 swap entry 连续)→ `exclusive = pte_swp_exclusive()`(`arch/x86/include/asm/pgtable.h:1518`)→ `arch_swap_restore()`、计数、恢复 soft-dirty/uffd 位 → `folio_add_anon_rmap_ptes(rmap_flags)` 或 `folio_add_new_anon_rmap()` → `set_ptes()` → `should_try_to_free_swap()`(`mm/memory.c:4685`)决定是否 `folio_free_swap()` → 写缺页且仍只读时再进 `do_wp_page()`(`mm/memory.c:5311`)。

### 3.8 COW:`do_wp_page` 的决策

```text
do_wp_page()                               mm/memory.c:4417
  ├─ uffd-wp 位 → handle_userfault(VM_UFFD_WP) 或异步 pte_clear_uffd  (:4426-4440)
  ├─ vmf->page = vm_normal_page()  (:4456); VM_SHARED|VM_MAYSHARE → wp_pfn_shared() / wp_page_shared()  (:4465-4477)
  ├─ 匿名且 (PageAnonExclusive || wp_can_reuse_anon_folio()) → wp_page_reuse()  (:4488-4496)
  └─ 否则 folio_get + 放锁 → wp_page_copy()  (:4502-4509)
        ├─ folio_prealloc(need_zero = is_zero_pfn)  (:4035-4036) → __wp_page_copy_user()  (:4043, :3709)
        ├─ mmu_notifier → pte_offset_map_lock + pte_same 复查  (:4069-4075) → 计数  (:4078-4083)
        └─ ptep_clear_flush → folio_add_new_anon_rmap → folio_add_lru_vma → set_pte_at  (:4110-4114)
           → folio_remove_rmap_pte(old) 在 PTE 切换之后  (:4139) → free_swap_cache(old)  (:4157)
```

`wp_page_reuse()`(`mm/memory.c:3920`)只改权限位并计 `PGREUSE`(`mm/vmstat.c:1351`),是 fork 后 COW 缺页的快路径。`wp_can_reuse_anon_folio()`(`mm/memory.c:4350`):order-0 要求 `folio_ref_count == 1 + in_swapcache`(LRU 批缓存可能持引用时先 `lru_add_drain()`),持 folio 锁后 `folio_free_swap()` 再确认引用为 1,并 `folio_move_anon_rmap()`;大 folio 走 `__wp_can_reuse_large_anon_folio()`(`mm/memory.c:4277`),要求 `folio_large_mapcount == folio_ref_count`。KSM 页永不复用。

### 3.9 NUMA hinting、uffd RWP 与 PTE marker

- **NUMA hinting**:NUMA balancing 把 PTE 改成 `PROTNONE`(`change_prot_numa`,`include/linux/mm.h:4831`),再次访问进入 `do_numa_page()`(`mm/memory.c:6353`):加锁复查 → `numa_migrate_check()`(`mm/memory.c:6218`)用 `mpol_misplaced()` 选目标节点 → 需要迁移时隔离 folio、放锁、`migrate_misplaced_folio()` → 否则 `numa_rebuild_single_mapping()`(`mm/memory.c:6265`,`ptep_modify_prot_start/commit`;大 folio 用 `numa_rebuild_large_mapping()`,`:6280`)→ `task_numa_fault()`。PMD 级别对应 `do_huge_pmd_numa_page()`(`mm/huge_memory.c:2349`)。
- **uffd RWP**(`VM_UFFD_RWP`,读写都通知):PTE 是 `PROTNONE + _PAGE_UFFD`,`do_uffd_rwp()`(`mm/memory.c:6324`)同步模式 `handle_userfault(VM_UFFD_RWP)`,异步模式 `pte_clear_uffd` 后重建。**uffd WP**:写缺页在 `do_wp_page()` 入口拦截(`mm/memory.c:4426`),带 `PTE_MARKER_UFFD_WP` 的 PTE 由 `handle_pte_marker()`(`mm/memory.c:5007`)处理。
- **PTE marker**:`handle_pte_marker()`(`mm/memory.c:4756`)按 `POISONED → HWPOISON`、`GUARD → SIGSEGV`、`UFFD_WP → do_pte_missing()`、未知 → `SIGBUS` 处理。

### 3.10 错误路径:从 `VM_FAULT_*` 到信号

| 场景 | 源码位置 | 结果 |
| ---- | -------- | ---- |
| `VM_FAULT_RETRY` | `arch/x86/mm/fault.c:1356`、`:1396`、`:1417`-`:1419` | 有挂起信号:用户态直接返回,内核态 `kernelmode_fixup_or_oops(SIGBUS)`;无信号:`flags |= FAULT_FLAG_TRIED; goto retry` |
| `VM_FAULT_COMPLETED` | `:1409` | 锁已释放,直接返回 |
| `VM_FAULT_OOM` | `:1433`-`:1447` | 内核态 → `kernelmode_fixup_or_oops(SIGSEGV)`;用户态 → `pagefault_out_of_memory()`(`mm/oom_kill.c:1180`,只同步 memcg OOM) |
| `VM_FAULT_SIGBUS/HWPOISON*` | `:1449`-`:1451` | `do_sigbus()`(`:916`):内核态 `kernelmode_fixup_or_oops(SIGBUS)`;用户态 `force_sig_mceerr(BUS_MCEERR_AR)`(`:949`)或 `force_sig_fault(SIGBUS, BUS_ADRERR)`(`:953`) |
| `VM_FAULT_SIGSEGV` | `:1452` | `bad_area_nosemaphore()` → `SIGSEGV/SEGV_MAPERR` |
| 无 VMA / 不能加锁 / `access_error()` 失败 | `:1277`、`:1367` / `:1338`、`:1376` | `bad_area_nosemaphore()`(`:836`)→ `__bad_area_nosemaphore()`(`:786`) / `bad_area_access_error()`(`:877`)→ `SEGV_ACCERR` 或 `SEGV_PKUERR` |

内核态缺页的最终出口是 `kernelmode_fixup_or_oops()`(`arch/x86/mm/fault.c:728`):`fixup_exception()`(`arch/x86/mm/extable.c:299`)查 exception table 失败后 `page_fault_oops()`(`:645`);v7.3.9 已没有旧的 `no_context()`。`__bad_area_nosemaphore()` 对用户态隐式访问内核内存也直接 oops(`:797`);`show_unhandled_signals`(`:1055`)控制 segfault 日志。

## 4. 关键代码走读

### 4.1 `arch/x86/mm/fault.c:1216(do_user_addr_fault)`

per-VMA 锁优先、失败回退 mmap_lock 的两段式加锁(`arch/x86/mm/fault.c:1331`-`:1366`):

```c
	if (!(flags & FAULT_FLAG_USER))
		goto lock_mmap;            /* 内核态缺页直接拿 mmap_lock */
	vma = lock_vma_under_rcu(mm, address);
	if (!vma)
		goto lock_mmap;
	if (unlikely(access_error(error_code, vma))) {
		bad_area_access_error(regs, error_code, address, NULL, vma);
		return;
	}
	fault = handle_mm_fault(vma, address, flags | FAULT_FLAG_VMA_LOCK, regs);
	if (!(fault & (VM_FAULT_RETRY | VM_FAULT_COMPLETED)))
		vma_end_read(vma);

	/* ... 省略 count_vm_vma_lock_event(VMA_LOCK_SUCCESS) 等 ... */
	if (!(fault & VM_FAULT_RETRY))
		goto done;
	count_vm_vma_lock_event(VMA_LOCK_RETRY);
	if (fault & VM_FAULT_MAJOR)      /* 已等过 IO, 重试按 major 计 */
		flags |= FAULT_FLAG_TRIED;
	/* fault_signal_pending(): 有信号则用户态直接返回, 内核态 kernelmode_fixup_or_oops */
lock_mmap:
retry:
	vma = lock_mm_and_find_vma(mm, address, regs);
```

- 内核态缺页(`!FAULT_FLAG_USER`)不做 RCU 查找:per-VMA 锁路径不能扩展栈。`access_error()` 在拿锁后、进 `handle_mm_fault()` 前做;`mm == NULL` 表示 VMA 锁已持有(`__bad_area` 据此选锁,`arch/x86/mm/fault.c:852`-`:854`)。`handle_mm_fault()` 返回 `RETRY|COMPLETED` 时锁已不在我们手里,不能再 `vma_end_read()`。
- `fault_signal_pending()`(`:1356`、`:1396`):核心 MM 已经放锁,用户态直接返回让信号投递;内核态只能走 extable/oops。`count_vm_vma_lock_event()` 把 per-VMA 锁的 success/retry 记到 `/proc/vmstat`。
- `lock_mm_and_find_vma()`(`mm/mmap_lock.c:605`)用 `get_mmap_lock_carefully()`(`:548`):先 trylock;内核态且 `ip` 不在 exception table 中则放弃,否则 `mmap_read_lock_killable()`。

### 4.2 `mm/memory.c:6672(__handle_mm_fault)`

逐级页表分配与大页尝试(`mm/memory.c:6689`-`:6741`):

```c
	p4d = p4d_alloc(mm, pgd_offset(mm, address), address);
	if (!p4d)                    /* 任何一级分配失败 → VM_FAULT_OOM */
		return VM_FAULT_OOM;
	vmf.pud = pud_alloc(mm, p4d, address);
	if (!vmf.pud)
		return VM_FAULT_OOM;
retry_pud:
	/* pud_none && thp_vma_allowable_order(PUD_ORDER) → create_huge_pud();pud_trans_huge → wp_huge_pud()/huge_pud_set_accessed() */
	vmf.pmd = pmd_alloc(mm, vmf.pud, address);
	if (!vmf.pmd)
		return VM_FAULT_OOM;
	if (pud_trans_unstable(vmf.pud))
		goto retry_pud;

	if (pmd_none(*vmf.pmd) &&
	    thp_vma_allowable_order(vma, vm_flags, TVA_PAGEFAULT, PMD_ORDER)) {
		ret = create_huge_pmd(&vmf);
		if (ret & VM_FAULT_FALLBACK)
			goto fallback;
		else
			return ret;
	}

	vmf.orig_pmd = pmdp_get_lockless(vmf.pmd);
	/* ... pmd_none / !pmd_present / pmd_trans_huge 三类检查 ... */
fallback:
	return handle_pte_fault(&vmf);
```

- `pgd_offset()` 只做计算;`p4d_alloc()`/`pud_alloc()`/`pmd_alloc()` 可能分配页表页并睡眠,所以此前必须持有 mmap_lock 或 per-VMA 锁。
- `thp_vma_allowable_order()`(`include/linux/huge_mm.h:103`,包装 `thp_vma_allowable_orders()`,`:318`)把 sysfs `enabled/defrag`、`VM_HUGEPAGE`、`TVA_PAGEFAULT` 折成位掩码。`create_huge_pud()` 只支持文件映射;`create_huge_pmd()`(`mm/memory.c:6444`)对匿名 VMA 调 `do_huge_pmd_anonymous_page()`,对文件 VMA 调 `vm_ops->huge_fault`,否则 fallback。
- `pud_trans_unstable()` 处理大 PUD 缺页与 `pmd_alloc()` 的竞争;`pmdp_get_lockless()` 无锁读 PMD 快照,之后用 `pmd_same()` 检测并发修改;`pmd_trans_huge` 时按 NUMA、wp、accessed 处理后 `return 0`。

### 4.3 `mm/memory.c:6579(handle_pte_fault)`

分发逻辑(`mm/memory.c:6622`-`:6639`):

```c
	if (!vmf->pte)
		return do_pte_missing(vmf);

	if (!pte_present(vmf->orig_pte))
		return do_swap_page(vmf);

	if (pte_protnone(vmf->orig_pte) && vma_is_accessible(vmf->vma)) {
		/* RWP 的 PTE 是 protnone + uffd 位;VM_UFFD_RWP VMA 上没有 uffd 位的 protnone 仍是 NUMA hinting */
		if (userfaultfd_pte_rwp(vmf->vma, vmf->orig_pte)) {
			if (!(vmf->flags & FAULT_FLAG_UNSHARE))
				return do_uffd_rwp(vmf);
		} else {
			return do_numa_page(vmf);
		}
	}
```

- `vmf->pte == NULL` 覆盖"页表页不存在"与"PTE 为 none",交给 `do_pte_missing()`,由下层自己分配页表页;`!pte_present` 一律交给 `do_swap_page()` 再用 `softleaf_type()` 细分。
- `pte_protnone && vma_is_accessible`:`PROTNONE` 用于 NUMA hinting 与 uffd RWP,靠 `_PAGE_UFFD` 区分(`userfaultfd_pte_rwp()`,`include/linux/userfaultfd_k.h:238`);`FAULT_FLAG_UNSHARE` 不触发 RWP 通知。真正的 `PROT_NONE` 映射不满足 `vma_is_accessible`,最终由 `access_error()` 判为 `SEGV_ACCERR`。
- 加锁(`spin_lock(vmf->ptl)`,`:6642`)后第一步是 `pte_same()`(`:6644`):快照与当前值不同说明另一个 CPU 已经处理,只需 `update_mmu_tlb()` 让本 CPU 的 TLB 同步。`ptep_set_access_flags()` 原子比较并写回,返回 false 即伪缺页(spurious fault),`FAULT_FLAG_TRIED` 时连 TLB 刷都省。`do_wp_page()` 带 `__releases(vmf->ptl)` 注解:它在返回前自己解锁。

### 4.4 `mm/memory.c:5481(do_anonymous_page)`

zero page 分支(`mm/memory.c:5498`-`:5528`,省略两处检查):

```c
	if (pte_alloc(vma->vm_mm, vmf->pmd))
		return VM_FAULT_OOM;

	/* Use the zero-page for reads */
	if (!(vmf->flags & FAULT_FLAG_WRITE) &&
			!mm_forbids_zeropage(vma->vm_mm)) {
		entry = pte_mkspecial(pfn_pte(zero_pfn(vmf->address),
						vma->vm_page_prot));
		vmf->pte = pte_offset_map_lock(vma->vm_mm, vmf->pmd,
				vmf->address, &vmf->ptl);
		/* ... !vmf->pte / vmf_pte_changed() 时 update_mmu_tlb() 后退出;check_stable_address_space() 省略 ... */
		/* Deliver the page fault to userland, check inside PT lock */
		if (userfaultfd_missing(vma)) {
			pte_unmap_unlock(vmf->pte, vmf->ptl);
			return handle_userfault(vmf, VM_UFFD_MISSING);
		}
		if (vmf_orig_pte_uffd_wp(vmf))
			entry = pte_mkuffd(entry);
		set_pte_at(vma->vm_mm, addr, vmf->pte, entry);

		/* No need to invalidate - it was non-present before */
		update_mmu_cache(vma, addr, vmf->pte);
		goto unlock;
	}
```

- `pte_alloc()` 是宏(`include/linux/mm.h:4028`),`pmd_none` 时才调 `__pte_alloc()`(`mm/memory.c:451`),以区分 OOM 与"临时映射失败"(注释 `mm/memory.c:5495`)。zero page 用 `pte_mkspecial` 标记,不可写、不参与 rmap。
- 加锁后的三步检查在所有 `do_*_page()` 中一致:`pte_offset_map_lock()` 可能失败、`vmf_pte_changed()`(`mm/memory.c:5800`)核对快照、`check_stable_address_space()`(`include/linux/oom.h:92`)。
- `userfaultfd_missing()` 必须在 PT 锁内判断,所以先解锁再 `handle_userfault()`;`vmf_orig_pte_uffd_wp()`(`mm/memory.c:105`)判断快照是否为 uffd-wp PTE marker,是则由调用方 `pte_mkuffd()`(`mm/memory.c:5523`)把 `_PAGE_UFFD` 带到新 PTE,避免漏掉 WP 通知。
- 写缺页走 `mm/memory.c:5531` 之后:`vmf_anon_prepare()`(`mm/internal.h:568`)→ `alloc_anon_folio()`(`mm/memory.c:5356`)→ 加锁复查(`:5552`-`:5560`)→ `map_anon_folio_pte_pf()`(`:5465`),新页一律 `pte_mkdirty` + `maybe_mkwrite`(`mm/memory.c:5454`)。

### 4.5 `mm/memory.c:4417(do_wp_page)`

匿名页"复用还是复制"的判定(`mm/memory.c:4487`-`:4509`):

```c
	if (folio && folio_test_anon(folio) &&
	    (PageAnonExclusive(vmf->page) || wp_can_reuse_anon_folio(folio, vma))) {
		if (!PageAnonExclusive(vmf->page))
			SetPageAnonExclusive(vmf->page);
		if (unlikely(unshare)) {
			pte_unmap_unlock(vmf->pte, vmf->ptl);
			return 0;
		}
		wp_page_reuse(vmf, folio);
		return 0;
	}
	/* Ok, we need to copy. Oh, well.. */
	if (folio)
		folio_get(folio);

	pte_unmap_unlock(vmf->pte, vmf->ptl);
	/* KSM 页计 COW_KSM */
	return wp_page_copy(vmf);
```

- `PageAnonExclusive`(`PG_anon_exclusive`)表示匿名页只被本进程独占映射(换出时由 `pte_swp_exclusive` 保留),置位即直接复用;`unshare` 场景页已私有,直接返回。
- `wp_can_reuse_anon_folio()`(`mm/memory.c:4350`)更保守:引用计数为 1(+swap cache)、不是 KSM、`folio_trylock()` 后再确认;成功时顺带 `folio_free_swap()` 并 `folio_move_anon_rmap()`。复用路径 `wp_page_reuse()`(`mm/memory.c:3920`)只改 PTE 权限位并计 `PGREUSE`。
- 复制路径先 `folio_get()` 再放 PT 锁:`wp_page_copy()`(`mm/memory.c:4014`)在无锁状态下分配、拷贝(`__wp_page_copy_user()`,`mm/memory.c:3709`)、发 mmu_notifier,再加锁用 `pte_same()` 确认旧页未变;`folio_remove_rmap_pte()` 必须在 PTE 切换与 TLB 刷新之后(注释 `mm/memory.c:4117`-`:4138`)。
- 共享映射的分叉在 `:4465`:没有 `struct page`(PFN 映射、DAX)走 `wp_pfn_shared()`,否则 `wp_page_shared()`(`mm/memory.c:4236`-`:4273`),二者都会 `fault_dirty_shared_page()` 置脏并限速。

### 4.6 `mm/memory.c:4941(do_swap_page)`

入口用 `pte_unmap_same()`(`:4958`)确认 PTE 未变,再由 `softleaf_type()` 分流(`:4961`-`:5011`):migration → `migration_entry_wait()`(`mm/migrate.c:504`),device private 在 per-VMA 锁下返回 `VM_FAULT_RETRY`,hwpoison → `VM_FAULT_HWPOISON`,marker → `handle_pte_marker()`(`mm/memory.c:5007`),未知 → `SIGBUS`。真正的 swap entry 走:

swap cache 查找与换入(`mm/memory.c:5016`-`:5056`):

```c
	/* Prevent swapoff from happening to us. */
	si = get_swap_device(entry);
	if (unlikely(!si))
		goto out;

	folio = swap_cache_get_folio(entry);
	if (folio)
		swap_update_readahead(folio, vma, vmf->address);
	if (!folio) {
		/* Swapin bypasses readahead for SWP_SYNCHRONOUS_IO devices */
		if (data_race(si->flags & SWP_SYNCHRONOUS_IO))
			folio = swapin_sync(entry, GFP_HIGHUSER_MOVABLE,
					    thp_swapin_suitable_orders(vmf) | BIT(0),
					    vmf, NULL, 0);
		else
			folio = swapin_readahead(entry, GFP_HIGHUSER_MOVABLE, vmf);

		if (IS_ERR_OR_NULL(folio)) {
			/* 加锁复查 pte_same 后返回 VM_FAULT_OOM */
			folio = NULL;
			goto unlock;
		}

		/* Had to read the page from swap area: Major fault */
		ret = VM_FAULT_MAJOR;
		count_vm_event(PGMAJFAULT);
		count_memcg_event_mm(vma->vm_mm, PGMAJFAULT);
	}

	swapcache = folio;
	ret |= folio_lock_or_retry(folio, vmf);
	if (ret & VM_FAULT_RETRY)
		goto out_release;
```

- `get_swap_device()` 阻止并发 `swapoff`。`SWP_SYNCHRONOUS_IO`(zram 等)不做预读,`swapin_sync()` 可按 `thp_swapin_suitable_orders()`(`mm/memory.c:4832`)整 folio 换入;普通设备 `swapin_readahead()` 按 `page-cluster`/`vma_ra_enabled` 选 cluster 或 VMA 预读。真正读盘才计 `VM_FAULT_MAJOR`/`PGMAJFAULT`。
- `folio_lock_or_retry()`(`include/linux/pagemap.h:1269`,内部调 `__folio_lock_or_retry()` `mm/filemap.c:1770`)是第一个可能放弃锁的点:`FAULT_FLAG_ALLOW_RETRY` 且非首次时释放锁并等待,返回 `VM_FAULT_RETRY`。之后在 PT 锁内完成 `pte_same` 复查、`pte_swp_exclusive` 判定、rmap 与计数,`set_ptes()` 一次映射 `nr_pages` 个页(见 3.7)。

## 5. 配置与开关

### 5.1 Kconfig

| 名称 | 默认 | 影响 | 位置 |
| ---- | ---- | ---- | ---- |
| `PER_VMA_LOCK` | `def_bool y`(需 `ARCH_SUPPORTS_PER_VMA_LOCK && MMU && SMP`) | 允许先用 per-VMA 锁;`FAULT_FLAG_VMA_LOCK` | `mm/Kconfig:1436` |
| `TRANSPARENT_HUGEPAGE`(及 `_ALWAYS`/`_MADVISE`/`_NEVER`) | `ALWAYS` | PMD/PUD 大页与 mTHP;sysfs `enabled` 默认值 | `mm/Kconfig:835`、`:859`、`:866` |
| `SWAP` | `default y` | 编译 `do_swap_page()` 的换入分支、`mm/swap_state.c` | `mm/Kconfig:12` |
| `MIGRATION` / `NUMA_MIGRATION` | 随架构 | migration entry 的生成与 `migration_entry_wait()` | `mm/Kconfig:684`、`:673` |
| `NUMA_BALANCING` / `NUMA_BALANCING_DEFAULT_ENABLED` | `DEFAULT_ENABLED` 为 `y` | `PROTNONE` hinting → `do_numa_page()`;`task_numa_fault()` | `init/Kconfig:1026`、`:1050` |
| `USERFAULTFD` / `HAVE_ARCH_USERFAULTFD_WP` / `USERFAULTFD_RWP` / `PTE_MARKER_UFFD_WP` | 显式启用 / 架构提供 / `y` / `y` | `handle_userfault()`、`_PAGE_UFFD` 位、shmem/hugetlbfs 的 PTE marker | `mm/Kconfig:1386`、`:1367`、`:1377`、`:1393` |
| `SPLIT_PTE_PTLOCKS` | `def_bool y`(SMP 且 `NR_CPUS>=4`) | 每个页表页独立的 `vmf->ptl` | `mm/Kconfig:606` |
| `LRU_GEN` / `LRU_GEN_ENABLED` | 可选 | `lru_gen_enter_fault()` 记录 `in_lru_fault` | `mm/Kconfig:1404`、`:1413` |
| `DEBUG_FS` / `SYSCTL_EXCEPTION_TRACE` | 开启 / 随架构 | `fault_around_bytes`、`exception-trace` 两个开关的前提 | `lib/Kconfig.debug:693`、`init/Kconfig:1720` |

### 5.2 运行期开关与统计

| 接口 | 位置 | 含义 |
| ---- | ---- | ---- |
| `/proc/vmstat` 的 `pgfault` / `pgmajfault` / `pgreuse` / `pgrefill` | `mm/vmstat.c:1347`、`:1348`、`:1351`、`:1306`;`mm/memory.c:6808` 累加 | 全局计数;`pgfault` 含失败与重试,`pgmajfault` 只在读盘路径 |
| `/proc/vmstat` 的 `vma_lock_success/retry/miss/abort` | `mm/vmstat.c:1477`-`:1480` | per-VMA 锁命中情况 |
| `/proc/vmstat` 的 `thp_fault_alloc` / `numa_hint_faults` / `swap_ra_hit` | `mm/vmstat.c:1414`、`:1374`、`:1455` | THP、NUMA、swap 预读计数 |
| `/proc/<pid>/stat` 第 10、12 字段 `minflt`、`majflt` | `fs/proc/array.c:599`-`:602`;`task_struct->min_flt/maj_flt`(`include/linux/sched.h:1159`),`mm/memory.c:6828`-`:6830` 累加 | 每进程缺页计数 |
| `/proc/sys/vm/page-cluster` | `mm/swap_state.c:1022` | swap 预读页数 `2^page-cluster`,0 关闭,默认 3 |
| `/sys/kernel/mm/swap/vma_ra_enabled` | `mm/swap_state.c:1067` | VMA 粒度的 swap 预读 |
| `/sys/kernel/mm/transparent_hugepage/{enabled,defrag,use_zero_page,shmem_enabled}` | `mm/huge_memory.c:513`、`:616`、`:630`;`mm/shmem.c:5574` | THP 开关与策略 |
| `/sys/kernel/mm/transparent_hugepage/hugepages-<size>kB/{enabled,defrag}` | `mm/huge_memory.c:929` | mTHP(`alloc_anon_folio()`)按 order 控制 |
| `/proc/sys/kernel/numa_balancing` | `kernel/sched/core.c:4819` | NUMA balancing 开关 |
| `/proc/sys/vm/unprivileged_userfaultfd` | `mm/userfaultfd.c:2446` | 无特权 `userfaultfd()` 是否可处理内核态缺页 |
| `/proc/sys/debug/exception-trace` | `kernel/signal.c:5054` → `arch/x86/mm/fault.c:1055` | 是否打印 segfault 日志 |
| `/sys/kernel/debug/fault_around_bytes` | `mm/memory.c:5977`(默认 64KiB,`:5944`) | `do_fault_around()` 一次最多映射的字节数 |
| perf `PERF_COUNT_SW_PAGE_FAULTS` / `_MAJ` / `_MIN` | `arch/x86/mm/fault.c:1290`;`mm/memory.c:6840`-`:6843` | GUP(`regs == NULL`)时不计 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    PF["缺页异常<br/>arch/x86/mm/fault.c<br/>mm/memory.c"]
    VMA["VMA / maple tree / per-VMA 锁<br/>mm/vma.c, mm/mmap_lock.c"]
    ALLOC["页分配 / rmap / LRU<br/>vma_alloc_folio, folio_add_*_rmap, folio_add_lru_vma"]
    PC["页缓存 / 回写<br/>filemap_fault, page_mkwrite"]
    SW["swap<br/>swap cache, swapin_readahead"]
    THP["THP / 迁移<br/>mm/huge_memory.c, migrate_misplaced_folio"]
    UFFD["userfaultfd<br/>handle_userfault"]
    MEMCG["memcg / OOM<br/>mem_cgroup_charge, pagefault_out_of_memory"]
    GUP["GUP<br/>FAULT_FLAG_REMOTE / UNSHARE"]
    PF --> VMA
    PF --> ALLOC
    PF --> PC
    PF --> SW
    PF --> THP
    PF --> UFFD
    PF --> MEMCG
    GUP --> PF
    SW -. 生成 swap entry .-> PF
    THP -. 生成 PROTNONE .-> PF
    UFFD -. UFFDIO_* 后 wake .-> PF
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| VMA/锁([14-mm-virtual-memory.md](./14-mm-virtual-memory.md)) | 上游 | `lock_vma_under_rcu()`/`lock_mm_and_find_vma()` 选锁;`access_error()` 判权限;`vm_ops->fault/map_pages/page_mkwrite` 由 VMA 提供 |
| 伙伴系统([12-mm-buddy.md](./12-mm-buddy.md)) / SLUB([13-mm-slub.md](./13-mm-slub.md)) | 分配 / 元数据 | `vma_alloc_folio()`(`mm/mempolicy.c:2537`)、`folio_prealloc()`(`mm/memory.c:1300`);`__anon_vma_prepare()`(`mm/rmap.c:185`)从 slab 分配 `anon_vma`,per-VMA 锁下不能做 |
| 页缓存([35-mm-page-cache.md](./35-mm-page-cache.md)) / rmap([36-mm-rmap.md](./36-mm-rmap.md)) | 读文件页 / 建立反向映射 | `filemap_fault()`、`do_fault_around()`、`fault_dirty_shared_page()`;`folio_add_new_anon_rmap(RMAP_EXCLUSIVE)`、`folio_add_anon_rmap_ptes`、`folio_add_file_rmap_ptes`、`folio_remove_rmap_pte`(COW) |
| LRU/回收([37-mm-reclaim.md](./37-mm-reclaim.md)) / swap([38-mm-swap.md](./38-mm-swap.md)) | 加入 LRU / 换入 | `folio_add_lru_vma()`;`in_lru_fault` 决定是否算"有 recency";`swap_cache_get_folio`、`swapin_readahead`、`folio_free_swap` |
| OOM([39-mm-oom.md](./39-mm-oom.md)) / memcg([40-mm-memcg.md](./40-mm-memcg.md)) | 兜底 / 计费 | `pagefault_out_of_memory()`;`mem_cgroup_enter_user_fault()` 让 memcg OOM 在缺页上下文触发;`mem_cgroup_charge()` 失败计 `MTHP_STAT_ANON_FAULT_FALLBACK_CHARGE` |
| THP([41-mm-thp.md](./41-mm-thp.md)) / 迁移([45-mm-migration.md](./45-mm-migration.md)) | 大页 / 等待与发起 | `create_huge_pmd/pud`、`do_set_pmd`;`migration_entry_wait()`、`migrate_misplaced_folio()` |
| GUP([48-mm-gup.md](./48-mm-gup.md)) | 另一入口 | `handle_mm_fault()` 同样服务 GUP:`FAULT_FLAG_REMOTE`、`FAULT_FLAG_UNSHARE`(只断共享不写)、`regs == NULL` |
| userfaultfd | 转发 | `handle_userfault()`(`mm/userfaultfd.c:2847`)放锁、入 `fault_pending_wqh`、`schedule()`,被 `UFFDIO_*` 唤醒后返回 `VM_FAULT_RETRY` |

与现有文档的关系:页表页分配、`pte_offset_map_lock` 族与 TLB 刷新见 [11-mm-page-table.md](./11-mm-page-table.md);VMA 与锁见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md);物理页与 slab 对象见 [12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md);下游各模块见上表链接。

## 7. 参考资料

### 官方文档(已用 `ls` 核实存在)

- `Documentation/mm/page_tables.rst`、`Documentation/mm/process_addrs.rst` —— 页表与进程地址空间
- `Documentation/mm/transhuge.rst`、`Documentation/admin-guide/mm/transhuge.rst` —— THP/mTHP 与 sysfs;`Documentation/mm/swap.rst`、`Documentation/mm/swap-table.rst` —— swap 与 swap entry 类型
- `Documentation/admin-guide/mm/userfaultfd.rst`、`Documentation/admin-guide/mm/pagemap.rst` —— userfaultfd 的 MISSING/WP/MINOR/RWP 与 `PAGEMAP_SCAN`
- `Documentation/mm/hwpoison.rst`、`Documentation/mm/page_migration.rst`、`Documentation/mm/hmm.rst` —— poison、migration 与 device private entry
- `Documentation/arch/x86/exception-tables.rst`、`Documentation/arch/x86/x86_64/mm.rst`、`5level-paging.rst` —— exception table 修复、x86_64 地址空间与五级页表
- `Documentation/admin-guide/sysctl/vm.rst`、`Documentation/admin-guide/sysctl/debug.rst` —— `page-cluster`、`unprivileged_userfaultfd`、`exception-trace`

### 相关文档

- [11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md) —— 页表、物理页来源、slab 元数据、VMA 与锁
- [35-mm-page-cache.md](./35-mm-page-cache.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[38-mm-swap.md](./38-mm-swap.md)、[39-mm-oom.md](./39-mm-oom.md)、[40-mm-memcg.md](./40-mm-memcg.md) —— 缺页的下游
- [41-mm-thp.md](./41-mm-thp.md)、[45-mm-migration.md](./45-mm-migration.md)、[48-mm-gup.md](./48-mm-gup.md)
