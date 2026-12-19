# 48 GUP:固定用户页的慢路径与快路径

> **对应源码**:`mm/gup.c`、`include/linux/mm.h`、`include/linux/page_ref.h`、`include/linux/page-flags.h`、`mm/page_vma_mapped.c`
> **内核版本**:v7.3.9

## 1. 概述

GUP(get_user_pages,获取用户页)是内核把**用户地址空间中的页"固定"到内核**的机制:给定一段用户地址,它沿页表找到 `struct page`,按调用者选定的方式抬高引用计数,再把页指针交给调用者,保证这些页在用完之前不会被释放、回收或迁移走。它是直接 I/O、`process_vm_readv(2)`、vhost、io_uring、futex、RDMA/DRM、core dump、mlock/`MAP_POPULATE` 等场景的共同底座。

GUP 有两条路径:**慢路径** `get_user_pages()`/`__get_user_pages()` 持 `mmap_lock` 读锁逐 VMA 检查权限、用 `follow_page_mask()` 走页表,页不存在时调 `handle_mm_fault()` 填页;**快路径** `get_user_pages_fast()`/`pin_user_pages_fast()` 在关中断下无锁遍历页表,只处理已 present 的叶子项,遇到需要睡眠或存在竞争就退回慢路径。

按"引用计数怎么加、怎么放"又分为 **get**(`FOLL_GET`,`get_user_pages*()` 取、`put_page()` 放)与 **pin**(`FOLL_PIN`,`pin_user_pages*()` 取、`unpin_user_page*()` 放):pin 用 `GUP_PIN_COUNTING_BIAS` 或 `folio->_pincount` 额外计数,让 fork、回收、文件系统能通过 `folio_maybe_dma_pinned()` 识别"设备正在 DMA 这页"。

全部入口都在 `mm/gup.c`,行为由 `FOLL_*` 标志控制:对外位在 `include/linux/mm_types.h:1887`(bit 0–12),内部位在 `mm/internal.h:1348`(bit 16–22,合称 `INTERNAL_GUP_FLAGS`)。本树中不少旧名已被重命名或移除(`gup_pgd_range`/`gup_pte_range`/`internal_get_user_pages_fast`/`follow_page`/`CONFIG_HAVE_FAST_GUP`/`is_valid_gup_flags` 等),本文以 v7.3.9 实际符号为准,3.9 节给出对照。

| 路径 / 接口 | 入口与主体(`mm/gup.c`) | 锁 | 取 / 放 |
| ---------- | ---------------------- | -- | ------- |
| 快路径 `get_user_pages_fast()` | `:3304` → `gup_fast_fallback()`(`:3200`)→ `gup_fast()`(`:3154`)→ `gup_fast_pgd_range()`(`:3117`)…`gup_fast_pte_range()`(`:2854`) | 关中断,不持 `mmap_lock` | `FOLL_GET` / `put_page()` |
| 快路径 `pin_user_pages_fast()` | `:3338`,同上 | 同上 | `FOLL_PIN` / `unpin_user_page()` |
| 禁止回退 `get_user_pages_fast_only()` | `:3270`,强制 `FOLL_GET \| FOLL_FAST_ONLY` | 同上 | `FOLL_GET` / `put_page()` |
| 慢路径 `get_user_pages()` / `_unlocked()` / `_remote()` | `:2664` / `:2692` / `:2623` → `__get_user_pages_locked()`(`:1663`)→ `__get_user_pages()`(`:1368`) | `mmap_lock` 读锁,`VM_FAULT_RETRY` 时可释放 | `FOLL_GET` / `put_page()` |
| 慢路径 `pin_user_pages()` / `_remote()` / `_unlocked()` | `:3404` / `:3370` / `:3424` → `__gup_longterm_locked()`(`:2485`) | 同上 | `FOLL_PIN` / `unpin_user_page()` |
| 不走页表的 pin `memfd_pin_folios()` | `:3464`,从 page cache 取 folio | 无 `mmap_lock` | `FOLL_PIN` / `unpin_folio()` |
| 只填页不取页 | `faultin_page_range()`(`:1901`)、`populate_vma_page_range()`(`:1827`)、`__mm_populate()`(`:1939`) | `mmap_lock` | 无 `FOLL_GET/PIN`,`pages == NULL` |

典型调用者:futex(`kernel/futex/core.c:514`)、`iov_iter`(`lib/iov_iter.c:1067`)、exec(`fs/exec.c:145`)用 get 系;vhost(`drivers/vhost/vhost.c:2519`)、io_uring(`io_uring/memmap.c:55`)、`process_vm_readv(2)`(`mm/process_vm_access.c:73`)用 pin 系;"只填页"一族服务 `MADV_POPULATE_*`、`mlock(2)`/`MAP_POPULATE`。

## 2. 关键数据结构

### 2.1 `struct page` / `struct folio` 的引用计数 — `include/linux/mm_types.h:80`、`:404`

| 字段 / 宏 | 定义位置 | 含义与 GUP 用法 |
| --------- | -------- | --------------- |
| `page->_refcount` | `include/linux/mm_types.h:185` | 普通引用计数。`FOLL_GET` 每页 +1;`FOLL_PIN` 在无 pincount 的小 folio 上每次 +`GUP_PIN_COUNTING_BIAS * refs`,高位计 pin、低位计普通引用 |
| `folio->_pincount` | `include/linux/mm_types.h:462`(`CONFIG_64BIT` 在 `__page_1`)、`:491`(32 位在 `__page_2`) | 大 folio 的精确 pin 计数;`try_grab_folio()`(`mm/gup.c:144`)与 `try_grab_folio_fast()`(`:527`)对有 pincount 的 folio 同时加 `_refcount` 与 `_pincount` |
| `folio_has_pincount()` | `include/linux/mm.h:2803` | 64 位下 `folio_test_large()`,否则 `folio_order() > 1`;决定计数方案 |
| `GUP_PIN_COUNTING_BIAS` | `include/linux/mm.h:2331` | `(1U << 10)`。`folio_maybe_dma_pinned()`(`include/linux/mm.h:2835`)对小 folio 看 `_refcount >= 1024`,大 folio 看 `_pincount` |
| `PG_anon_exclusive` | `include/linux/page-flags.h:146`(别名 `PG_owner_2`);`PageAnonExclusive()` `:1128` | 匿名页是否被独占映射。GUP 只 pin 独占匿名页:`gup_must_unshare()`(`mm/internal.h:1389`)要求先 unshare,`sanity_check_pinned_pages()`(`mm/gup.c:31`)在 `CONFIG_DEBUG_VM` 下断言 |
| `FOLIO_REF_COUNT_LIMIT` | `include/linux/mm.h:2112`;`__folio_ref_count_over_limit()` `:2139` | `INT_MAX - (1U << 26)`,加引用前拒绝接近上限的 folio,防止计数溢出 |

GUP 不直接碰 `_refcount`,全部经 `include/linux/page_ref.h` 的访问器:`page_ref_count()`(`:65`)、`page_ref_add()`(`:136`)/`folio_ref_add()`(`:143`)、`page_ref_sub_and_test()`(`:193`)、`folio_ref_try_add()`(`:279`,即 `folio_ref_add_unless_zero()` `:258`,`atomic_add_unless(..., nr, 0)`)。快路径靠后者实现"非零才加"的无锁安全引用。

| folio 类型 | `FOLL_GET` 取 | `FOLL_PIN` 取 | `FOLL_PIN` 放(`gup_put_folio()`) |
| ---------- | ------------ | ------------- | ------------------------------ |
| 小 folio(无 pincount) | `_refcount += refs` | `_refcount += refs * 1024` | `_refcount -= refs * 1024` |
| 大 folio(有 pincount) | `_refcount += refs` | `_refcount += refs` 且 `_pincount += refs` | `_pincount -= refs`,`_refcount -= refs` |
| zero page | `_refcount += refs` | 不加任何计数,直接返回 | 直接返回,不减 |

(依据 `try_grab_folio()` `mm/gup.c:157`–`:181`、`try_grab_folio_fast()` `:541`–`:591`、`gup_put_folio()` `:106`–`:120`。)

### 2.2 `FOLL_*` 标志 — `include/linux/mm_types.h:1887`、`mm/internal.h:1348`

| 标志 | 位 | 含义 |
| ---- | -- | ---- |
| `FOLL_WRITE` | 0 | 要求 PTE 可写,否则触发写缺页(COW) |
| `FOLL_GET` | 1 | 取普通引用,`put_page()` 释放 |
| `FOLL_DUMP` | 2 | core dump:空洞、zero page、特殊 PTE 返回 `-EFAULT` 留洞 |
| `FOLL_FORCE` | 3 | 忽略读/写权限(仅限 COW 私有映射),ptrace 用 |
| `FOLL_NOWAIT` | 4 | 不等待 I/O,启动后即返回 `-EBUSY` |
| `FOLL_NOFAULT` | 5 | 不触发缺页,直接 `-EFAULT` |
| `FOLL_HWPOISON` | 6 | hwpoison 页返回 `-EHWPOISON` 而非 `-EFAULT` |
| `FOLL_ANON` | 7 | 只接受匿名 VMA |
| `FOLL_LONGTERM` | 8 | 长期 pin,需迁移不可长期固定的页;只能与 `FOLL_PIN` 搭配 |
| `FOLL_SPLIT_PMD` | 9 | 返回前拆分 PMD 大页 |
| `FOLL_PCI_P2PDMA` | 10 | 允许返回 PCI P2PDMA 页;否则 `-EREMOTEIO`;不能与 `FOLL_LONGTERM` 搭配 |
| `FOLL_INTERRUPTIBLE` | 11 | 可被普通信号打断 |
| `FOLL_HONOR_NUMA_FAULT` | 12 | 总是尊重 NUMA hinting(`PROT_NONE`)缺页 |
| `FOLL_TOUCH` | 16(内部) | 标记 accessed/dirty |
| `FOLL_TRIED` | 17 | `VM_FAULT_RETRY` 后的第二次尝试 |
| `FOLL_REMOTE` | 18 | 操作非当前进程的 mm |
| `FOLL_PIN` | 19 | 取 pin,`unpin_user_page*()` 释放;与 `FOLL_GET` 互斥 |
| `FOLL_FAST_ONLY` | 20 | 只走快路径,不回退 |
| `FOLL_UNLOCKABLE` | 21 | 允许释放 `mmap_lock`,用 `*locked` 回报 |
| `FOLL_MADV_POPULATE` | 22 | `MADV_POPULATE_*` 的 VMA 查找与错误码约定 |

消费点(`mm/gup.c`):`FOLL_WRITE/FORCE/ANON/LONGTERM/SPLIT_PMD` 见 `check_vma_flags()`(`:1214`),`FOLL_GET/PIN/PCI_P2PDMA` 见 `try_grab_folio()`(`:144`)与 `try_grab_folio_fast()`(`:527`),`FOLL_NOFAULT/NOWAIT/TRIED/REMOTE/UNLOCKABLE/INTERRUPTIBLE` 见 `faultin_page()`(`:1101`),`FOLL_HWPOISON` 见 `vm_fault_to_errno()`(`include/linux/mm.h:4920`),`FOLL_HONOR_NUMA_FAULT` 见 `gup_can_follow_protnone()`(`include/linux/mm.h:4935`),`FOLL_TOUCH` 见 `follow_page_pte()`(`:884`),`FOLL_FAST_ONLY` 见 `gup_fast_fallback()`(`:3231`),`FOLL_MADV_POPULATE` 见 `__get_user_pages()`(`:1398`)。

### 2.3 `struct mm_struct` 中与 GUP 相关的字段 — `include/linux/mm_types.h:1288`–`:1304`、`:1986`

| 字段 | 位置 | 与 GUP 的关系 |
| ---- | ---- | ------------- |
| `locked_vm` | `include/linux/mm_types.h:1288` | mlock 页数。**GUP 不修改它**;只有 mlock 和显式调用 `account_locked_vm()`(`mm/util.c:549`)的驱动(VFIO、iommufd 等)才记账,`RLIMIT_MEMLOCK` 只在那条路上检查 |
| `pinned_vm` | `include/linux/mm_types.h:1289` | 仅 perf ring buffer(`kernel/events/core.c:7296`)使用,GUP 不碰 |
| `write_protect_seq` | `include/linux/mm_types.h:1304` | fork 时 `copy_page_range()`(`mm/memory.c:1604`,`:1642` 处 `raw_write_seqcount_begin`)写保护页表期间持有;快路径 pin 用它探测并发 fork |
| `MMF_HAS_PINNED` | `include/linux/mm_types.h:1986`(bit 27) | 首次 `FOLL_PIN` 后由 `mm_set_has_pinned_flag()`(`mm/gup.c:489`)置位且永不清除;`folio_needs_cow_for_dma()`(`include/linux/mm.h:2854`)、soft-dirty 的 `pte_is_pinned()`(`fs/proc/task_mmu.c:1691`)用它快速跳过 |

### 2.4 页表遍历的中间状态 — 本树没有 `struct follow_page_context`

v7.3.9 中 `follow_page()` 与 `struct follow_page_context` 都不存在,慢路径的遍历状态就是 `follow_page_mask()`(`mm/gup.c:1021`)→ `follow_p4d_mask()`(`:984`)→ `follow_pud_mask()`(`:951`)→ `follow_pmd_mask()`(`:905`)→ `follow_page_pte()`(`:809`)各层的局部变量,跨层只传输出参数 `*page_mask`(`follow_huge_pmd()` 设 `HPAGE_PMD_NR - 1`,`:748`;`follow_huge_pud()` 设 `HPAGE_PUD_NR - 1`,`:685`),表示"这个地址起可一次连续返回多少页",`__get_user_pages()` 据此算出 `page_increm`(`:1473`)。最外层 `vma_pgtable_walk_begin/end()`(`include/linux/mm.h:5473`)只在 hugetlb VMA 上加 `hugetlb_vma_lock_read`。快路径 `gup_fast_pgd_range()`(`:3117`)→ `gup_fast_p4d_range()`(`:3094`)→ `gup_fast_pud_range()`(`:3068`)→ `gup_fast_pmd_range()`(`:3036`)→ `gup_fast_pte_range()`(`:2854`)同样把 `addr/end/gup_flags/pages/*nr` 平铺传参,任一子区间失败则整个区间返回 0 交给慢路径。

`mm/page_vma_mapped.c` 的 `page_vma_mapped_walk()`(`mm/page_vma_mapped.c:186`)是 rmap 方向的对偶:从 folio 出发用 `pvmw->max_nr`/`pte_nr` 批量找 VMA 内的 PTE,同样要区分"PMD 叶子项"与"PTE 映射的大 folio 的一部分";`mm/gup.c` 不直接调用它,FOLL_LONGTERM 触发的迁移(`mm/migrate.c`)与 `mm/rmap.c` 的 `rmap_walk` 经由它找 PTE。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    C["调用者<br/>get_user_pages_fast :3304 / pin_user_pages_fast :3338"]
    F["gup_fast_fallback :3200<br/>参数检查、FOLL_PIN 置 MMF_HAS_PINNED"]
    G["gup_fast :3154<br/>write_protect_seq seqcount + local_irq_save"]
    W["gup_fast_pgd_range :3117 → p4d :3094 → pud :3068 → pmd :3036"]
    LEAF["gup_fast_pmd_leaf :2949 / gup_fast_pud_leaf :2992<br/>THP / hugetlb 叶子项"]
    PTE["gup_fast_pte_range :2854<br/>→ try_grab_folio_fast :527 → 复查 pmd/pte"]
    SLOW["__gup_longterm_locked :2485 → __get_user_pages_locked :1663<br/>mmap_read_lock_killable"]
    GUP["__get_user_pages :1368<br/>gup_vma_lookup → check_vma_flags"]
    FP["follow_page_mask :1021 → follow_page_pte :809<br/>→ try_grab_folio :144"]
    FI["faultin_page :1101 → handle_mm_fault"]
    RET["pages[] + nr → put_page / unpin_user_page"]
    C --> F --> G --> W --> LEAF --> PTE
    PTE -- "失败或 nr 不足" --> F
    F -. "剩余页 + FOLL_TOUCH|FOLL_UNLOCKABLE" .-> SLOW
    SLOW --> GUP --> FP
    FP -- "NULL / -EMLINK" --> FI --> GUP
    PTE -- "拿到 page / 全部成功" --> RET
```

### 3.2 快路径:`gup_fast_fallback()` → `gup_fast()` → `gup_fast_pgd_range()` → … → `gup_fast_pte_range()`

1. **入口与同步**(`mm/gup.c:3200`–`:3228`、`:3154`–`:3197`):`gup_fast_fallback()` 只允许 `FOLL_WRITE/LONGTERM/FORCE/PIN/GET/FAST_ONLY/NOFAULT/PCI_P2PDMA/HONOR_NUMA_FAULT`(`:3208`),做地址对齐与溢出检查;`FOLL_PIN` 时置 `MMF_HAS_PINNED`(`:3217`)。`gup_fast()` 对 `FOLL_PIN` 先 `raw_seqcount_try_begin(&current->mm->write_protect_seq, seq)`(`:3166`)与 fork 互斥;随后 `local_irq_save()`(`:3181`)→ `gup_fast_pgd_range()` → `local_irq_restore()`(`:3183`)。关中断是为了阻止 TLB flush 的 IPI 和 `tlb_remove_table()` 的 RCU 释放回调,保证页表页不会在遍历中被释放(`:2706`–`:2738` 注释);本版本**不**在 `gup_fast()` 里调 `rcu_read_lock()`,PTE 页的 RCU 保护由 `__pte_offset_map()`(`mm/pgtable-generic.c:285`)提供。
2. **逐层下行**(`:3036`–`:3135`):`gup_fast_pgd_range()`(`:3117`)→ `gup_fast_p4d_range()`(`:3094`)→ `gup_fast_pud_range()`(`:3068`)→ `gup_fast_pmd_range()`(`:3036`),用 `p4d/pud/pmd_offset_lockless`(`include/linux/pgtable.h:2379`–`:2385`)与 `pmdp_get_lockless()` 读表项,`!present` 即返回 0。
3. **叶子项**:`gup_fast_pmd_leaf()`(`:2949`)/`gup_fast_pud_leaf()`(`:2992`):`pmd_access_permitted()`、拒绝 `pmd_special()`,`refs = (end - addr) >> PAGE_SHIFT`,`try_grab_folio_fast(page, refs, flags)` 一次拿 `refs` 个引用,复查 PMD 未变、`gup_fast_folio_allowed()`、`gup_must_unshare()`,再把 `refs` 个页指针顺序填入 `pages[]`。
4. **PTE 级**(`:2854`–`:2939`,见 4.2):只接受 present、非 `PROT_NONE`、`pte_access_permitted`、非 `pte_special` 的 PTE;`try_grab_folio_fast()` 成功后**同时复查 PMD 与 PTE 未变**(`:2893`–`:2894`)。

### 3.3 慢路径:`__get_user_pages_locked()` → `__get_user_pages()` → `follow_page_mask()` / `faultin_page()`

1. **加锁与标志补齐**(`mm/gup.c:1663`–`:1702`):`__get_user_pages_locked()` 在 `*locked == 0` 时 `mmap_read_lock_killable()`(`:1681`);`FOLL_PIN` 时置 `MMF_HAS_PINNED`(`:1689`);传了 `pages` 但没置 `FOLL_PIN` 则自动补 `FOLL_GET`(`:1702`)。
2. **逐页循环**(`:1368`–`:1456`,见 4.4):`__get_user_pages()` 对每页(或每段连续大页):`gup_vma_lookup()`(`:1410`,基于 `find_vma()`,**不再扩展栈**,`:1279`–`:1313`)→ gate VMA(`get_gate_page()` `:1044`)→ `check_vma_flags()`(`:1425`)→ `fatal_signal_pending()` 则 `-EINTR`(`:1434`)→ `follow_page_mask()`(`:1440`)。
3. **需要缺页时**:`follow_page_mask()` 返回 `NULL` 或 `-EMLINK`(需要 unshare)则调用 `faultin_page()`(`:1442`)。返回码:`0` → 重走 `follow_page_mask()`;`-EBUSY`/`-EAGAIN`(`VM_FAULT_RETRY`/`COMPLETED`,锁已释放)→ 以 0 返回已完成页数,外层重新加锁后用 `FOLL_TRIED` 只重试一页(`:1766`);`-EFAULT`/`-ENOMEM`/`-EHWPOISON` → 终止。
4. **取页并填数组**:`follow_page_pte()`(`:809`)在 `pte_offset_map_lock()` 下调用 `try_grab_folio(folio, 1, flags)`(`:865`),`FOLL_PIN` 时 `arch_make_folio_accessible()`(`:877`),`FOLL_TOUCH` 时置 dirty/accessed(`:884`–`:893`);再按 `page_mask` 对同一 folio 的后续页补引用(`:1498`)。

### 3.4 pin 与 get:取与放

| 操作 | get 侧 | pin 侧 |
| ---- | ------ | ------ |
| 取(慢路径) | `try_grab_folio()` `mm/gup.c:144` → `folio_ref_add()` | 同函数 → `GUP_PIN_COUNTING_BIAS` 或 `_pincount` |
| 取(快路径) | `try_grab_folio_fast()` `:527` → `try_get_folio()` `:74` | 先 +1 再 +(BIAS-1),`smp_mb__after_atomic()` 与 `__folio_try_share_anon_rmap()`(`include/linux/rmap.h:708`)配对 |
| 放 | `put_page()`(`include/linux/mm.h:2291`) | `unpin_user_page()` `:195`、`unpin_user_pages()` `:411`、`unpin_user_pages_dirty_lock()` `:294`、`unpin_user_folio()` `:444`、`unpin_folios()` `:459`,最终都走 `gup_put_folio()` `:106` |

### 3.5 `FOLL_LONGTERM`:迁移不可长期固定的页

`__gup_longterm_locked()`(`mm/gup.c:2485`)先 `memalloc_pin_save()`(`:2499`,置 `PF_MEMALLOC_PIN`,让本次上下文的分配避开 `ZONE_MOVABLE`),然后循环:`__get_user_pages_locked()` → `check_and_migrate_movable_pages()`(`:2456`)→ `collect_longterm_unpinnable_folios()`(`:2290`,用 `folio_is_longterm_pinnable()` `include/linux/mm.h:2889` 挑出 CMA/`ZONE_MOVABLE`/fsdax 页)→ `migrate_longterm_unpinnable_folios()`(`:2341`,放掉 pin 再 `migrate_pages(..., MR_LONGTERM_PIN)`),全部成功返回 `-EAGAIN` 让外层重新 pin(`:2511`)。`check_vma_flags()` 对 fsdax VMA 直接 `-EOPNOTSUPP`(`:1227`)。

### 3.6 大页:THP、hugetlb 与 PUD

- 慢路径:`follow_pmd_mask()`(`:905`)用 `pmdp_get_lockless()` 读 PMD,`pmd_leaf()` 时 `pmd_lock()` 后复查;`FOLL_SPLIT_PMD` 且 `pmd_trans_huge()` 则 `split_huge_pmd()`(`:941`)后转 `follow_page_pte()`;否则 `follow_huge_pmd()`(`:708`):`can_follow_write_pmd()`(`:691`,考虑 soft-dirty 与 uffd-wp)、`gup_must_unshare()`、`try_grab_folio(page_folio(page), 1, flags)`——**整个大页只加 1 个引用**,由 `page_mask = HPAGE_PMD_NR - 1` 让上层按页数补齐。PUD 叶子项走 `follow_huge_pud()`(`:659`)。
- 快路径:`gup_fast_pmd_leaf()`/`gup_fast_pud_leaf()` 一次拿 `refs` 个引用;`pmd_protnone()` 一律回退慢路径(`:3052`)。
- 以上均在 `CONFIG_PGTABLE_HAS_HUGE_LEAVES` 下编译(`mm/Kconfig:1003`),否则 `follow_huge_pmd/pud` 为空桩(`:754`–`:767`)。

### 3.7 特殊映射与特殊页

| 情况 | 处理 | 依据(`mm/gup.c`) |
| ---- | ---- | ---- |
| `VM_IO`/`VM_PFNMAP` VMA | 慢路径 `-EFAULT`;快路径对应 PTE 多为 `pte_special()`,直接回退 | `check_vma_flags()` `:1221`、`gup_fast_pte_range()` `:2882` |
| 有 PTE 但无 `struct page`(`vm_normal_page()==NULL` 且非 zero pfn) | `follow_pfn_pte()` 只做 `FOLL_TOUCH` 的 dirty/young 更新,返回 `-EEXIST`;调用者要 `pages[]` 时终止 | `:770`、`:846`–`:852`、`:1457` |
| secretmem | `check_vma_flags()` `-EFAULT`;快路径 `gup_fast_folio_allowed()` 拒绝 | `:1233`、`:2758` |
| PCI P2PDMA 页 | 无 `FOLL_PCI_P2PDMA` 时慢路径 `-EREMOTEIO`、快路径回退 | `:156`、`:538`、`include/linux/memremap.h:179` |
| 长期只读 pin 到 COW 映射的共享匿名页 | 返回 `-EMLINK`,上层用 `FAULT_FLAG_UNSHARE` 触发 unshare 后重试 | `:856`、`:1442` |

旧接口 `follow_pfn()`/`follow_phys()` 在本树已不存在;需要 PFN 的驱动应改用 `pin_user_pages()` + `page_to_pfn()`,或走 `FOLL_PCI_P2PDMA`。

### 3.8 调试与统计

- `/proc/vmstat` 的 `nr_foll_pin_acquired`/`nr_foll_pin_released`:`NR_FOLL_PIN_ACQUIRED/RELEASED`(`include/linux/mmzone.h:276`–`:277`),由 `node_stat_mod_folio()`(`include/linux/vmstat.h:476`)在 `try_grab_folio()`(`:180`)、`try_grab_folio_fast()`(`:588`)、`gup_put_folio()`(`:111`)累加;两者之差即当前 pin 的页数。
- `CONFIG_DEBUG_VM`:`sanity_check_pinned_pages()`(`:31`)检查匿名页仍 `PageAnonExclusive()`;`VM_WARN_ON_ONCE_PAGE` 断言 `FOLL_PIN` 只 pin 独占匿名页(`:735`、`:861`)。
- `CONFIG_GUP_TEST`:`/sys/kernel/debug/gup_test`(`mm/gup_test.c:421(gup_test_init)`),ioctl 号在 `mm/gup_test.h`;用户态工具在 `tools/testing/selftests/mm/`。

### 3.9 与旧名称的对照(阅读其他资料时用)

| 旧名(6.x 早期资料) | v7.3.9 对应 |
| ------------------ | ----------- |
| `gup_pgd_range`/`gup_p4d_range`/`gup_pud_range`/`gup_pmd_range`/`gup_pte_range` | `gup_fast_pgd_range`(`:3117`)/`gup_fast_p4d_range`(`:3094`)/`gup_fast_pud_range`(`:3068`)/`gup_fast_pmd_range`(`:3036`)/`gup_fast_pte_range`(`:2854`) |
| `internal_get_user_pages_fast` | `gup_fast_fallback()`(`:3200`)+ `gup_fast()`(`:3154`) |
| `is_valid_gup_flags` | `is_valid_gup_args()`(`:2520`) |

## 4. 关键代码走读

### 4.1 `mm/gup.c:3200(gup_fast_fallback)`、`mm/gup.c:3154(gup_fast)` — 快路径骨架

```c
	/* gup_fast() 主体 */
	if (gup_flags & FOLL_PIN) {
		if (!raw_seqcount_try_begin(&current->mm->write_protect_seq, seq))
			return 0;
	}
	local_irq_save(flags);
	gup_fast_pgd_range(start, end, gup_flags, pages, &nr_pinned);
	local_irq_restore(flags);

	if (gup_flags & FOLL_PIN) {
		if (read_seqcount_retry(&current->mm->write_protect_seq, seq)) {
			gup_fast_unpin_user_pages(pages, nr_pinned);
			return 0;
		} else {
			sanity_check_pinned_pages(pages, nr_pinned);
		}
	}
	return nr_pinned;
```

- `write_protect_seq` 是快路径 pin 与 fork 的唯一同步点:`copy_page_range()`(`mm/memory.c:1604`)写保护页表期间 `raw_write_seqcount_begin()`(`:1642`);快路径 pin 期间若 fork 正在进行,`read_seqcount_retry()` 失败就全部撤销交给慢路径(慢路径在 `mmap_lock` 下与 fork 串行)。get 快路径不做此检查:get 不改变页的 DMA 语义。
- `gup_fast_fallback()`(`:3230`–`:3239`)在 `nr_pinned < nr_pages` 且没有 `FOLL_FAST_ONLY` 时,从 `start + nr_pinned << PAGE_SHIFT` 起调 `__gup_longterm_locked(..., gup_flags | FOLL_TOUCH | FOLL_UNLOCKABLE)`;慢路径出错但快路径已有成果时返回已 pin 数量而非错误码(`:3243`–`:3246`)。`gup_fast_permitted()`(`:3148`)是架构钩子(x86 见 `arch/x86/include/asm/pgtable_64.h:260`)。

### 4.2 `mm/gup.c:2854(gup_fast_pte_range)` — PTE 级无锁取页

```c
	ptem = ptep = pte_offset_map(&pmd, addr);
	if (!ptep)
		return 0;
	do {
		pte_t pte = ptep_get_lockless(ptep);
		/* ... protnone / access_permitted / pte_special 检查,失败即 goto pte_unmap ... */
		page = pte_page(pte);

		folio = try_grab_folio_fast(page, 1, flags);
		if (!folio)
			goto pte_unmap;

		if (unlikely(pmd_val(pmd) != pmd_val(pmdp_get_lockless(pmdp))) ||
		    unlikely(pte_val(pte) != pte_val(ptep_get_lockless(ptep)))) {
			gup_put_folio(folio, 1, flags);
			goto pte_unmap;
		}
		if (!gup_fast_folio_allowed(folio, flags)) { /* 放引用,回退 */ goto pte_unmap; }
		if (!pte_write(pte) && gup_must_unshare(NULL, flags, page)) { /* 同上 */ goto pte_unmap; }
		if ((flags & FOLL_PIN) && arch_make_folio_accessible(folio)) { /* 同上 */ goto pte_unmap; }
		folio_set_referenced(folio);
		pages[*nr] = page;
		(*nr)++;
	} while (ptep++, addr += PAGE_SIZE, addr != end);
	ret = 1;
pte_unmap:
	pte_unmap(ptem);
	return ret;
```

- `pte_offset_map()`(`include/linux/mm.h:4009` → `__pte_offset_map()` `mm/pgtable-generic.c:285`,内部 `rcu_read_lock()`)在 PMD 为空/非 present/THP 时返回 `NULL`,这里直接返回 0 交给慢路径。
- **先取引用再复查表项**是快路径的核心顺序:`try_grab_folio_fast()` 用 `folio_ref_try_add()` 保证页不会被释放;随后复查 PMD(防 THP 塌缩释放页表页)和 PTE(防并发 unmap/split/migration),与 `include/linux/pgtable.h:733`–`:742` 注释里"present→not present 先清 `pte_low`"的写侧约定配对。任一 PTE 失败都会让整个 `[addr, end)` 失败,交给慢路径。
- `gup_fast_pte_range()` 依赖 `CONFIG_ARCH_HAS_PTE_SPECIAL`(`mm/Kconfig:1329`),否则为 `mm/gup.c:2941` 返回 0 的空桩;`folio_set_referenced()` 则是 `include/linux/page-flags.h` 里的普通页标志访问器,对应慢路径的 `FOLL_TOUCH` + `folio_mark_accessed()`。

### 4.3 `mm/gup.c:527(try_grab_folio_fast)`、`mm/gup.c:144(try_grab_folio)`、`mm/gup.c:106(gup_put_folio)` — 引用计数的三种加法

```c
	VM_WARN_ON_ONCE(!irqs_disabled());
	/* ... WARN: 必须有 FOLL_GET 或 FOLL_PIN;无 FOLL_PCI_P2PDMA 时拒绝 P2PDMA 页 ... */
	if (flags & FOLL_GET)
		return try_get_folio(page, refs);

	/* FOLL_PIN is set */
	if (is_zero_page(page))
		return page_folio(page);
	folio = try_get_folio(page, refs);
	if (!folio)
		return NULL;
	if (unlikely((flags & FOLL_LONGTERM) && !folio_is_longterm_pinnable(folio))) {
		folio_put_refs(folio, refs);
		return NULL;
	}
	if (folio_has_pincount(folio))
		atomic_add(refs, &folio->_pincount);
	else
		folio_ref_add(folio, refs * (GUP_PIN_COUNTING_BIAS - 1));
	smp_mb__after_atomic();
	node_stat_mod_folio(folio, NR_FOLL_PIN_ACQUIRED, refs);
	return folio;
```

- `try_get_folio()`(`:74`)先检查 refcount 上限,再 `folio_ref_try_add()`,拿到稳定引用后复查 `page_folio(page) == folio`,防止期间 folio 被拆分(`:98`–`:101`)。
- 快路径 pin 的"先 +1、再 +(BIAS-1)"与慢路径"一次 +BIAS"等价;`smp_mb__after_atomic()` 与 `__folio_try_share_anon_rmap()`(`include/linux/rmap.h:708`,`:762`–`:767`)配对,使"清 `PageAnonExclusive`"与"pin"不会同时成功。`FOLL_LONGTERM` 在快路径只判断"可否长期固定"。
- 慢路径 `try_grab_folio()`(`:157`–`:181`)在 PT/PMD lock 下直接按 2.1 的表加计数;无 `FOLL_PCI_P2PDMA` 遇到 `folio_is_pci_p2pdma()` 返回 `-EREMOTEIO`(`:156`),`__folio_ref_count_over_limit()` 时返回 `-ENOMEM`。`gup_put_folio()`(`:106`–`:120`)严格对称:记 `NR_FOLL_PIN_RELEASED`,有 pincount 则减 `_pincount` 后 `folio_put_refs(folio, refs)`,否则 `folio_put_refs(folio, refs * GUP_PIN_COUNTING_BIAS)`。

### 4.4 `mm/gup.c:1368(__get_user_pages)`、`mm/gup.c:1101(faultin_page)` — 慢路径主体

```c
		page = follow_page_mask(vma, start, gup_flags, &page_mask);
		if (!page || PTR_ERR(page) == -EMLINK) {
			ret = faultin_page(vma, start, gup_flags,
					   PTR_ERR(page) == -EMLINK, locked);
			switch (ret) {
			case 0:
				goto retry;
			case -EBUSY:
			case -EAGAIN:
				ret = 0;
				fallthrough;
			case -EFAULT:
			case -ENOMEM:
			case -EHWPOISON:
				goto out;
			}
			BUG();
		} else if (PTR_ERR(page) == -EEXIST) {
			if (pages) { ret = PTR_ERR(page); goto out; }
		} else if (IS_ERR(page)) {
			ret = PTR_ERR(page);
			goto out;
		}
next_page:
		page_increm = 1 + (~(start >> PAGE_SHIFT) & page_mask);
```

- 之前的工作:`gup_vma_lookup()`(`:1410`,`find_vma()`,不再扩展栈,`:1279`–`:1313`)→ gate VMA 用 `get_gate_page()`(`:1044`)→ `check_vma_flags()`(`:1425`)→ `fatal_signal_pending()` 则 `-EINTR`(`:1434`)。VMA 只在第一页或跨 VMA 边界时重新查找。
- `follow_page_mask()` 的返回值决定下一步:`NULL` 需要缺页;`-EMLINK` 需要 `FAULT_FLAG_UNSHARE`;`-EEXIST` 是"有 PTE 无 struct page",只有调用者不要 `pages[]` 时才能忽略;其他 `IS_ERR` 直接退出。
- `-EBUSY`/`-EAGAIN` 都把 `ret` 归零并退出本次 `__get_user_pages()`,因为 `mmap_lock` 已被 `handle_mm_fault()` 释放,必须由 `__get_user_pages_locked()` 重新加锁后继续(`:1708`–`:1785`)。`page_increm` 把大页剩余部分一次算进来(`page_mask` 对 PMD 叶子项为 511)。

`faultin_page()`(`:1101`)把 `FOLL_*` 翻译成 `FAULT_FLAG_*`:`FOLL_NOFAULT` 直接 `-EFAULT`(`:1108`);`FOLL_UNLOCKABLE` 才给 `FAULT_FLAG_ALLOW_RETRY | FAULT_FLAG_KILLABLE`(`:1114`);`FOLL_NOWAIT`/`FOLL_TRIED`/`unshare` 分别给 `FAULT_FLAG_RETRY_NOWAIT`/`TRIED`/`UNSHARE`;然后 `handle_mm_fault(vma, address, fault_flags, NULL)`(`:1140`,`mm/memory.c:6909`;`regs == NULL` 使 perf 缺页统计不计入 GUP)。`VM_FAULT_COMPLETED` → `*locked = 0`,`-EAGAIN`;`VM_FAULT_ERROR` → `vm_fault_to_errno()`;`VM_FAULT_RETRY` → `*locked = 0`,`-EBUSY`。`fixup_user_fault()`(`:1578`)是 futex 用的"只触发缺页不取页"小入口。

### 4.5 `mm/gup.c:1214(check_vma_flags)`、`mm/gup.c:2520(is_valid_gup_args)` — 两道门卫

```c
	if (vm_flags & (VM_IO | VM_PFNMAP))
		return -EFAULT;
	if ((gup_flags & FOLL_ANON) && !vma_anon)
		return -EFAULT;
	if ((gup_flags & FOLL_LONGTERM) && vma_is_fsdax(vma))
		return -EOPNOTSUPP;
	if ((gup_flags & FOLL_SPLIT_PMD) && is_vm_hugetlb_page(vma))
		return -EOPNOTSUPP;
	if (vma_is_secretmem(vma))
		return -EFAULT;

	if (write) {
		if (!vma_anon && !writable_file_mapping_allowed(vma, gup_flags))
			return -EFAULT;
		if (!(vm_flags & VM_WRITE) || (vm_flags & VM_SHADOW_STACK)) {
			if (!(gup_flags & FOLL_FORCE))
				return -EFAULT;
			if (!vma_is_cow_mapping(vma))
				return -EFAULT;
		}
	} else if (!(vm_flags & VM_READ)) {
		if (!(gup_flags & FOLL_FORCE))
			return -EFAULT;
		if (!(vm_flags & VM_MAYREAD))
			return -EFAULT;
	}
	if (!arch_vma_access_permitted(vma, write, false, foreign))
		return -EFAULT;
	return 0;
```

- 慢路径对 VMA 的**静态**权限检查,与快路径只能看 PTE 位的 `pte_access_permitted()` 不同;`FOLL_FORCE` 只对可 COW 的私有映射放行写(`vma_is_cow_mapping()` `include/linux/mm.h:2396`),`VM_SHADOW_STACK` 影子栈也被排除。`writable_file_mapping_allowed()`(`:1196`)只禁止 `FOLL_PIN | FOLL_LONGTERM` 写入需要脏跟踪的文件映射(`mm/vma.c:2265`),注释见 `:1177`–`:1195`。
- `is_valid_gup_args()`(`:2520`):`WARN_ON_ONCE(gup_flags & INTERNAL_GUP_FLAGS)`(`:2532`)拒绝外部传内部位;`gup_flags |= to_set`(`:2535`),`to_set` 由各导出接口固定——get 系 `FOLL_TOUCH`(`:2669`、`:2697`、`:2630`),fast 系 `FOLL_GET`(`:3313`、`:3280`),pin 系 `FOLL_PIN`(`:3341`、`:3409`、`:3377`、`:3429`),`_unlocked` 再加 `FOLL_UNLOCKABLE`,`_remote` 再加 `FOLL_REMOTE`,`_only` 再加 `FOLL_FAST_ONLY`。
- `locked != NULL` 时要求调用者已持锁(`*locked == 1`)并补 `FOLL_UNLOCKABLE`(`:2541`);`locked == NULL` 时要么调用者保证不释放,要么接口自己传 `FOLL_UNLOCKABLE` 且内部 `locked = 0`(`get_user_pages_unlocked()`,`:2692`)。并断言 `FOLL_PIN`/`FOLL_GET` 互斥、`FOLL_LONGTERM` 须伴随 `FOLL_PIN`、与 `FOLL_PCI_P2PDMA` 互斥(`:2558`)。

### 4.6 `mm/gup.c:294(unpin_user_pages_dirty_lock)`、`mm/gup.c:2485(__gup_longterm_locked)` — 释放与长期 pin

```c
	if (!make_dirty) {
		unpin_user_pages(pages, npages);
		return;
	}
	sanity_check_pinned_pages(pages, npages);
	for (i = 0; i < npages; i += nr) {
		folio = gup_folio_next(pages, npages, i, &nr);
		/* ... 注释:与 clear_page_dirty_for_io() 竞争的两种情形 ... */
		if (!folio_test_dirty(folio)) {
			folio_lock(folio);
			folio_mark_dirty(folio);
			folio_unlock(folio);
		}
		gup_put_folio(folio, nr, FOLL_PIN);
	}
```

- `gup_folio_next()`(`:257`)把相邻同 folio 的页合并成一次 `gup_put_folio(folio, nr, FOLL_PIN)`,THP 场景避免 512 次原子操作。置脏走 `folio_lock()` + `folio_mark_dirty()`(`include/linux/mm.h:3463`),相当于老的 `set_page_dirty_lock()`;不置脏的 `unpin_user_pages()`(`:411`,入口 `WARN_ON(IS_ERR_VALUE(npages))` `:422`)不做标记。
- `__gup_longterm_locked()`(`:2485`)没有 `FOLL_LONGTERM` 时只是 `__get_user_pages_locked()` 的薄包装;否则 `memalloc_pin_save()`(`:2499`,`include/linux/sched/mm.h:455`,置 `PF_MEMALLOC_PIN` 让分配避开 `ZONE_MOVABLE`)后循环 `__get_user_pages_locked()` → `check_and_migrate_movable_pages()`,返回 `-EAGAIN` 表示"不可固定的页已全部迁走、所有 pin 已释放",重新 pin;其他负数表示迁移失败,内部已 `pofs_unpin()`(`mm/gup.c:2399`),直接上报(`:2512`)。

## 5. 配置与开关

### 5.1 Kconfig

| 名称 | 默认 / 依赖 | 影响 | 位置 |
| ---- | ---------- | ---- | ---- |
| `MMU` | 架构决定 | 无 MMU 时 `__get_user_pages_locked()` 退化为 `find_vma()` + `virt_to_page()`,快路径与 `follow_page_mask()` 不编译 | `mm/gup.c:498`、`:1993` |
| `HAVE_GUP_FAST` | 架构 `select`,依赖 `MMU`;x86、arm64、riscv、powerpc、s390、mips、loongarch 等 | 编译 `gup_fast*()`、`try_grab_folio_fast()`;否则快路径名存实亡 | `mm/Kconfig:482`;`arch/x86/Kconfig:244` |
| `ARCH_HAS_PTE_SPECIAL` | 架构 select(x86 选中) | 启用 `gup_fast_pte_range()` 真实实现;否则 PTE 级快路径返回 0 | `mm/Kconfig:1329`;`arch/x86/Kconfig:101` |
| `PGTABLE_HAS_HUGE_LEAVES` | `def_bool TRANSPARENT_HUGEPAGE \|\| HUGETLB_PAGE` | 编译 `follow_huge_pmd/pud()`、`can_follow_write_pmd/pud()` | `mm/Kconfig:1003` |
| `MIGRATION` | 多数架构 `y` | `FOLL_LONGTERM` 的收集/迁移代码;否则 `check_and_migrate_movable_pages()` 返回 0、`folio_is_longterm_pinnable()` 恒真 | `mm/Kconfig:684` |
| `CMA` | 可选 | `folio_is_longterm_pinnable()` 拒绝 `MIGRATE_CMA`/`MIGRATE_ISOLATE` 页 | `mm/Kconfig:1056` |
| `SECRETMEM` | `default y` | secretmem 检查(`vma_is_secretmem()` `include/linux/secretmem.h:19`) | `mm/Kconfig:1344` |
| `PCI_P2PDMA` + `ZONE_DEVICE` | 可选 | `FOLL_PCI_P2PDMA` 是否有实际效果 | `drivers/pci/Kconfig:206` |
| `64BIT` | 架构决定 | `folio_has_pincount()` 判定与 `_pincount` 位置 | `arch/x86/Kconfig:3`;`include/linux/mm_types.h:462`、`:491` |
| `GUP_TEST` | 需 `DEBUG_FS` | `/sys/kernel/debug/gup_test` | `mm/Kconfig:1294`;`mm/gup_test.c:421` |
| `DEBUG_VM` | 需 `DEBUG_KERNEL` | `sanity_check_pinned_pages()`、各类 `VM_WARN_ON` | `lib/Kconfig.debug:857`;`mm/gup.c:34` |

### 5.2 运行期开关、限制与观测点

| 接口 | 位置 | 含义 |
| ---- | ---- | ---- |
| `/proc/vmstat` 的 `nr_foll_pin_acquired`、`nr_foll_pin_released` | `mm/vmstat.c:1268`–`:1269`;累加点 `mm/gup.c:180`、`:588`、`:111` | 累计 pin/释放的页数;两者之差是当前被 pin 的页数(含 THP 子页) |
| `RLIMIT_MEMLOCK` | `mm/util.c:506(__account_locked_vm)` | **对 GUP 不生效**:GUP 不调 `account_locked_vm()`,也不改 `mm->locked_vm/pinned_vm`;只有 mlock、VFIO 等自行记账 |
| `mm->write_protect_seq` | `include/linux/mm_types.h:1304` | 运行期"开关":fork 期间快路径 pin 自动失效回退 |
| `/sys/kernel/debug/gup_test` | `mm/gup_test.c:423` | ioctl:`GUP_FAST_BENCHMARK`、`PIN_FAST_BENCHMARK`、`PIN_LONGTERM_BENCHMARK`、`PIN_LONGTERM_TEST_*`、`DUMP_PAGES`(`mm/gup_test.h`) |
| `/sys/kernel/mm/transparent_hugepage/enabled` | 见 [41-mm-thp.md](./41-mm-thp.md) | 影响快路径是否遇到 PMD 叶子项 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    CALL["调用者<br/>iov_iter, futex, io_uring, vhost,<br/>process_vm_access, VFIO/iommufd"]
    GUP["GUP<br/>mm/gup.c"]
    PT["页表<br/>pgtable-generic.c, pgtable.h"]
    VMA["VMA / mmap_lock<br/>mm/vma.c"]
    PF["缺页处理<br/>handle_mm_fault"]
    REF["folio refcount / pincount"]
    RMAP["rmap / fork<br/>copy_page_range"]
    THP["THP / hugetlb"]
    MIG["迁移<br/>migrate.c, page_vma_mapped.c"]
    RECL["回收 / swap / compaction"]
    CALL -->|get/pin| GUP
    GUP -->|put/unpin| CALL
    GUP --> VMA
    GUP --> PT
    GUP --> PF
    GUP --> THP
    GUP --> REF
    GUP --> MIG
    RMAP -. "PageAnonExclusive, write_protect_seq" .-> GUP
    RECL -. "folio_maybe_dma_pinned()" .-> REF
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| 页表([11-mm-page-table.md](./11-mm-page-table.md)) | 下游 | 慢路径 `pte_offset_map_lock()`(`mm/pgtable-generic.c:393`,加 PT lock 并复查 `pmd_same`)、`pmd_lock()`/`pud_lock()`;快路径 `__pte_offset_map()`(`:285`,RCU)、`ptep_get_lockless()`(`include/linux/pgtable.h:743`)、`pmdp_get_lockless()`(`:787`);关中断依赖 TLB flush 的 IPI |
| VMA 与锁([14-mm-virtual-memory.md](./14-mm-virtual-memory.md)) | 上游 | `find_vma()`(经 `gup_vma_lookup()`)、`check_vma_flags()` 读 `vm_flags`、`mmap_read_lock_killable()`(`include/linux/mmap_lock.h:638`);GUP **不**使用 per-VMA 锁与 `lock_mm_and_find_vma()`(`mm/mmap_lock.c:605`,那是 CPU 缺页路径的入口) |
| 伙伴系统([12-mm-buddy.md](./12-mm-buddy.md)) / SLUB([13-mm-slub.md](./13-mm-slub.md)) | 页来源 / 无直接交集 | 缺页分配的页来自伙伴系统;`folio_is_longterm_pinnable()` 看 `folio_migratetype()`/`folio_is_zone_movable()`;`memalloc_pin_save()` 让分配避开 `ZONE_MOVABLE`。GUP 不处理 slab 页:`gup_fast_folio_allowed()` 用 `folio_test_slab()` 兜底(`mm/gup.c:2782`),`get_page()`/`put_page()` 对 slab 页直接返回(`include/linux/mm.h:2174`、`:2291`) |
| 缺页处理([34-mm-page-fault.md](./34-mm-page-fault.md)) / OOM([39-mm-oom.md](./39-mm-oom.md)) / memcg([40-mm-memcg.md](./40-mm-memcg.md)) | 下游 | `faultin_page()` → `handle_mm_fault()`,传入 `FAULT_FLAG_WRITE/REMOTE/UNSHARE/RETRY_NOWAIT/TRIED/KILLABLE/INTERRUPTIBLE/ALLOW_RETRY`;`VM_FAULT_OOM` → `-ENOMEM`,hwpoison → `-EHWPOISON`/`-EFAULT`;memcg 计费在缺页内部 |
| 页缓存与回写([35-mm-page-cache.md](./35-mm-page-cache.md)) | 脏跟踪 | `unpin_user_pages_dirty_lock()` 的 `folio_mark_dirty()`;`writable_file_mapping_allowed()` 与 `gup_fast_folio_allowed()` 用 `shmem_mapping()` 判断"可长期写 pin"的文件页(`mm/gup.c:2831`) |
| rmap([36-mm-rmap.md](./36-mm-rmap.md)) | 双向 | GUP 只 pin `PageAnonExclusive()` 页,`-EMLINK` 触发 `FAULT_FLAG_UNSHARE`;fork 的 `__folio_try_dup_anon_rmap()`(`include/linux/rmap.h:567`)用 `folio_needs_cow_for_dma()` 决定立即 COW;`__folio_try_share_anon_rmap()`(`:708`)与 `try_grab_folio_fast()` 的 `smp_mb()` 配对 |
| 回收([37-mm-reclaim.md](./37-mm-reclaim.md)) / swap([38-mm-swap.md](./38-mm-swap.md)) | 被 pin 页跳过 | `shrink_folio_list()`(`mm/vmscan.c:1058`)在 `:1264`、`:1372` 对 `folio_maybe_dma_pinned()` 的页 `keep_locked/activate_locked`;被 pin 的页不能换出、不能被 UFFDIO_MOVE 搬迁(`mm/huge_memory.c:3003`、`mm/userfaultfd.c:1316`) |
| THP([41-mm-thp.md](./41-mm-thp.md)) | 大页分支 | `gup_fast_pmd_leaf()`、`follow_huge_pmd()`、`FOLL_SPLIT_PMD` → `split_huge_pmd()`(`include/linux/huge_mm.h:460`);快路径复查 PMD 防 khugepaged 塌缩 |
| NUMA([44-mm-numa.md](./44-mm-numa.md)) | hinting | `gup_can_follow_protnone()`(`include/linux/mm.h:4935`):uffd-wp(RWP)且 VMA 可访问时总是缺页;NUMA hinting 只在带 `FOLL_HONOR_NUMA_FAULT` 且 VMA 可访问时才缺页(VMA 不可访问时直接跟随 protnone) |
| 迁移([45-mm-migration.md](./45-mm-migration.md)) / 热插拔([46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md)) | 长期 pin 的配合 | `check_and_migrate_movable_pages()` → `migrate_pages(..., MR_LONGTERM_PIN)`;迁移/compaction 用 `folio_maybe_dma_pinned()` 避开被 pin 页 |
| 进程([../process/04-process.md](../process/04-process.md)) | fork | `copy_page_range()` 的 `write_protect_seq`;`MMF_HAS_PINNED` 置位后永不清除;`kernel/fork.c:1088` 初始化 `pinned_vm` |
| `mm/page_vma_mapped.c` | 对偶 | `page_vma_mapped_walk()`(`mm/page_vma_mapped.c:186`)从 folio 反向找 PTE,`rmap_walk`(迁移、KSM、`page_idle`)用它;与 `follow_page_mask()` 共享"PMD 叶子项 vs PTE 映射"的判定逻辑 |

用户与驱动侧:`lib/iov_iter.c`(`:1067` get、`:1754` pin)、futex(`kernel/futex/core.c:514`)、io_uring(`io_uring/memmap.c:55`)、vhost(`drivers/vhost/vhost.c:2519`)、`process_vm_rw_single_vec()`(`mm/process_vm_access.c:73`,失败时 `__access_remote_vm()` `mm/memory.c:7302` 退回 `vm_ops->access`)、exec(`fs/exec.c:145`);`mlock(2)`/`MAP_POPULATE`/`MADV_POPULATE_*` 只填页不取页;userfaultfd 用 `userfaultfd_pte_wp()`(`include/linux/userfaultfd_k.h:226`)让 uffd-wp 页触发缺页,`UFFDIO_MOVE` 的 `move_present_ptes()`(`mm/userfaultfd.c:1290`)拒绝搬迁被 pin 的页。

与现有文档的关系:页表与 TLB 刷新见 [11-mm-page-table.md](./11-mm-page-table.md);VMA 与 `mmap_lock` 见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md);`handle_mm_fault()` 见 [34-mm-page-fault.md](./34-mm-page-fault.md);`PageAnonExclusive` 与 fork 见 [36-mm-rmap.md](./36-mm-rmap.md)和 [../process/04-process.md](../process/04-process.md);THP 见 [41-mm-thp.md](./41-mm-thp.md);迁移见 [45-mm-migration.md](./45-mm-migration.md)。

## 7. 参考资料

### 官方文档(已用 `ls` 核实存在)

- `Documentation/core-api/pin_user_pages.rst` —— FOLL_PIN/FOLL_GET/FOLL_LONGTERM 语义、各 wrapper 置哪些标志、`folio_maybe_dma_pinned()`
- `Documentation/mm/page_tables.rst`、`Documentation/mm/split_page_table_lock.rst`、`Documentation/mm/process_addrs.rst` —— 页表、PT lock 与进程地址空间
- `Documentation/mm/transhuge.rst`、`Documentation/mm/page_migration.rst`、`Documentation/mm/hwpoison.rst` —— THP、迁移、hwpoison
- `Documentation/admin-guide/mm/userfaultfd.rst`、`Documentation/admin-guide/mm/pagemap.rst`、`Documentation/admin-guide/mm/soft-dirty.rst` —— uffd-wp、pagemap、soft-dirty
- `Documentation/driver-api/pci/p2pdma.rst`、`Documentation/mm/hmm.rst`、`Documentation/mm/mmu_notifier.rst` —— P2PDMA 与驱动模型

### 源码与测试

- `mm/gup.c`、`mm/gup_test.c`、`mm/gup_test.h`、`tools/testing/selftests/mm/gup_test.c` 等

### 相关文档

- [11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md) —— 页表、物理页、slab、VMA 与锁
- [34-mm-page-fault.md](./34-mm-page-fault.md)、[35-mm-page-cache.md](./35-mm-page-cache.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[38-mm-swap.md](./38-mm-swap.md)、[39-mm-oom.md](./39-mm-oom.md)、[40-mm-memcg.md](./40-mm-memcg.md) —— 缺页下游
- [41-mm-thp.md](./41-mm-thp.md)、[43-mm-percpu.md](./43-mm-percpu.md)、[44-mm-numa.md](./44-mm-numa.md)、[45-mm-migration.md](./45-mm-migration.md)、[46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md) —— 大页、统计、NUMA、迁移与热插拔
- [../process/04-process.md](../process/04-process.md) —— fork 与 `copy_page_range()`
