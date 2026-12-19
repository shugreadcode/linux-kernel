# 36 反向映射:从 folio 找回所有 PTE

> **对应源码**:`mm/rmap.c`、`include/linux/rmap.h`、`mm/memory.c`、`mm/vma.c`、`mm/huge_memory.c`、`mm/migrate.c`、`include/linux/mm_types.h`
> **内核版本**:v7.3.9

## 1. 概述

正向映射(forward mapping)是「虚拟地址 → 页表项 → 物理页」,由 `mm/memory.c` 的缺页路径建立;
**反向映射(reverse mapping,简称 rmap)**解决的是反过来的问题:**给定一个 `struct folio`,找出所有映射它的 PTE/PMD**。
没有 rmap,内核就无法在回收页面之前把它从所有进程的页表里摘掉,也无法在页面迁移、KSM 合并、写保护清理时定位到具体的页表项。

Linux 采用「基于对象(object-based)」的 rmap:**页不直接记住 VMA,而是记住一个"锚点"**:

- 匿名页(anon folio)把 `folio->mapping` 指向 `struct anon_vma`(低位置上 `FOLIO_MAPPING_ANON` 位以区别于 `struct address_space`),`anon_vma` 用区间树(interval tree)挂一组相关 VMA;
- 文件页(file folio)把 `folio->mapping` 指向 `struct address_space`,其 `i_mmap` 区间树挂着所有映射该文件的 VMA。

两条路径最终都收敛到同一个动作:对每个候选 VMA 算出**该 folio 在其中的虚拟地址**,用 `page_vma_mapped_walk()` 走页表确认 PTE 指向该 folio 的 PFN,再对"命中"的 PTE 执行回调(`rmap_one`)。

与其他子系统的分工:

| 层 | 职责 | 主要文件 |
| -- | ---- | -------- |
| **rmap 数据结构** | `anon_vma`/`anon_vma_chain` 的分配、链接、区间树维护 | `mm/rmap.c`、`mm/interval_tree.c`、`include/linux/rmap.h` |
| **rmap 建立** | 缺页/换入/fork 时调用 `folio_add_*_rmap()` 递增 mapcount | `mm/memory.c`、`mm/huge_memory.c`、`mm/swapfile.c` |
| **rmap 反查** | `rmap_walk()` 分派到 anon/file/ksm 三条遍历路径 | `mm/rmap.c`、`mm/page_vma_mapped.c`、`mm/ksm.c` |
| **rmap 使用者** | 回收、迁移、khugepaged、mlock、idle 页跟踪 | `mm/vmscan.c`、`mm/migrate.c`、`mm/khugepaged.c`、`mm/page_idle.c` |
| **页表操作** | 真正改 PTE、刷 TLB、维护 `mm->rss_stat` | `mm/memory.c`、`arch/*/mm/tlb.c` |

一句话:**rmap 是"物理页 ← 页表"这条反向边的唯一实现**,所有"必须改动全部映射 PTE"的操作都要走它。

## 2. 关键数据结构

### 2.1 `struct anon_vma`:匿名页的锚点

定义在 `include/linux/rmap.h:32`:

```c
/* include/linux/rmap.h:32 */
struct anon_vma {
	struct anon_vma *root;		/* Root of this anon_vma tree */
	struct rw_semaphore rwsem;	/* W: modification, R: walking the list */
	atomic_t refcount;
	unsigned long num_children;
	unsigned long num_active_vmas;
	struct anon_vma *parent;	/* Parent of this anon_vma */
	/* Interval tree of private "related" vmas */
	struct rb_root_cached rb_root;
};
```

| 字段 | 含义 | 谁维护 |
| ---- | ---- | ------ |
| `root` | 该 anon_vma 所在"家族树"的根;**所有锁操作实际加在 `root->rwsem` 上** | `anon_vma_alloc()` 初始化为自身,`anon_vma_fork()` 改指父的 root |
| `rwsem` | 保护 `rb_root` 区间树(写者改树、读者遍历) | `anon_vma_lock_read/write()`(`mm/internal.h:294`、`mm/internal.h:309`) |
| `refcount` | 引用计数;`anon_vma` 可能比进程活得更久 | `get_anon_vma()`/`put_anon_vma()`(`mm/internal.h:281`、`mm/internal.h:288`) |
| `num_children` | 以本节点为 `parent` 的 anon_vma 个数(含自身) | `anon_vma_fork()` 中 `anon_vma->parent->num_children++` |
| `num_active_vmas` | 多少 VMA 的 `vma->anon_vma` 直接指向本节点 | `__anon_vma_prepare()`/`unlink_anon_vmas()` |
| `parent` | 父 anon_vma,fork 时建立 | `anon_vma_fork()` |
| `rb_root` | 区间树根,节点是 `anon_vma_chain` | `anon_rmap_tree_insert()`/`_remove()`(`mm/interval_tree.c:98`) |

注意 v7.3.9 相对老内核的两个变化:**`num_children`/`num_active_vmas` 取代了过去的 `degree`**,且 `anon_vma_chain` 上的 `same_anon_vma` 链表已被**区间树完全取代**——遍历不再扫全表,而是按页偏移做区间查询。

### 2.2 `struct anon_vma_chain`:VMA ↔ anon_vma 的多对多边

定义在 `include/linux/rmap.h:83`:

```c
/* include/linux/rmap.h:83 */
struct anon_vma_chain {
	struct vm_area_struct *vma;
	struct anon_vma *anon_vma;
	struct list_head same_vma;   /* locked by mmap_lock & page_table_lock */
	struct rb_node rb;			/* locked by anon_vma->rwsem */
	unsigned long rb_subtree_last;
#ifdef CONFIG_DEBUG_VM_RB
	unsigned long cached_vma_start, cached_vma_last;
#endif
};
```

一个 `anon_vma_chain`(下称 AVC)同时挂在两条索引上:

- `same_vma`:把「同一个 VMA 关联的所有 anon_vma」串起来,头是 `vma->anon_vma_chain`,由 `mmap_lock` + `page_table_lock` 保护;
- `rb`:把「同一个 anon_vma 关联的所有 VMA」按**匿名页偏移区间**组织成区间树,挂在 `anon_vma->rb_root` 上,由 `anon_vma->rwsem` 保护。

区间的键不再是老的 `vma->vm_pgoff`,而是专门的**匿名页偏移**(anon pgoff):

| 辅助函数 | 位置 | 作用 |
| -------- | ---- | ---- |
| `vma_start_pgoff()` | `include/linux/mm.h:4485` | 文件页偏移起点 |
| `vma_start_anon_pgoff()` | `include/linux/mm.h:4537` | 匿名页偏移起点(取自 `vma->__vm_anon_pgoff_lo/hi`) |
| `vma_last_anon_pgoff()` | `include/linux/mm.h:4577`(包装 `avc_last_pgoff()`,`mm/interval_tree.c:89`) | 区间右端点 |
| `INTERVAL_TREE_DEFINE(..., __anon_rmap_tree)` | `mm/interval_tree.c:94` | 生成 insert/remove/iter_* |

把"匿名页偏移"与"文件页偏移"解耦,使 `MAP_PRIVATE` 文件映射在 COW 之后仍能被正确反查:
文件页用 `i_mmap` + `vma_start_pgoff`,COW 出的匿名页用 `anon_vma` + `vma_start_anon_pgoff`。

### 2.3 `struct address_space` 的 `i_mmap`:文件页的反查入口

`include/linux/fs.h:471`;遍历宏 `mapping_rmap_tree_foreach()`(`include/linux/mm.h:4259`),底层实现在 `mm/interval_tree.c`:

| 字段 | 含义 |
| ---- | ---- |
| `struct rb_root_cached i_mmap` | 挂所有映射该文件的 VMA,按 `vma_start_pgoff()` 做区间索引 |
| `struct rw_semaphore i_mmap_rwsem` | 保护 `i_mmap` 树;读者用 `i_mmap_lock_read()` |
| `atomic_t i_mmap_writable` | 可写共享映射计数 |

### 2.4 `folio` 中与 rmap 相关的字段

`include/linux/mm_types.h:404` 的 `struct folio`:

| 字段 | 含义 | 备注 |
| ---- | ---- | ---- |
| `mapping` | 匿名页指向 `anon_vma`(低位带 `FOLIO_MAPPING_ANON`),文件页指向 `address_space` | `folio_raw_mapping()`(`mm/internal.h:220`)去标志位 |
| `index` | 页偏移:文件页为文件内偏移,匿名页为 `linear_anon_page_index()` 算出的 anon pgoff | `include/linux/pagemap.h:1061(folio_pgoff)` |
| `_mapcount` | 小页被 PTE 映射的次数(-1 表示未映射) | `atomic_inc_and_test()` 判断"从 0 变 1" |
| `_large_mapcount` | 大页被映射的**页数** | 由 `folio_add_large_mapcount()` 维护 |
| `_entire_mapcount` | 整个 folio 被 PMD/PUD 一次性映射的次数 | THP 场景 |
| `_nr_pages_mapped` | 至少被映射了一次的子页数,`ENTIRELY_MAPPED` 表示整块映射 | `__folio_add_rmap()` 用它判断统计量 |
| `_mm_id_mapcount[2]` / `_mm_id[2]` | `CONFIG_MM_ID` 下按 mm 记录的 per-mm mapcount,用于判断"是否独占映射" | `include/linux/rmap.h:122` 起 |

`FOLIO_MAPPING_ANON`(0x1)、`FOLIO_MAPPING_ANON_KSM`(0x2)、`FOLIO_MAPPING_KSM`(两者之和)定义在
`include/linux/page-flags.h:711`。

> **注意**:v7.3.9 中已**没有 `PAGE_MAPPING_ANON` 宏**,统一改名为 `FOLIO_MAPPING_ANON`;
> `page_mapping()`/`page_index()`/`page_remove_rmap()` 也已被 `folio_mapping()`/`folio_pgoff()`/`folio_remove_rmap_*()` 取代。

### 2.5 `struct page_vma_mapped_walk`:受控的页表遍历器

定义在 `include/linux/rmap.h:864`:

| 字段 | 含义 |
| ---- | ---- |
| `pfn` / `nr_pages` | 目标 folio 的起始 PFN 与页数(用于批量处理大页) |
| `pgoff` / `pgoff_is_anon` | 目标 folio 的页偏移;`pgoff_is_anon` 为真时是 anon pgoff |
| `vma` / `address` | 当前 VMA 与起始虚拟地址,遍历中不断前进 |
| `pmd` / `pte` / `ptl` | 当前页表项与页表锁 |
| `flags` | `PVMW_SYNC`(1<<0,加锁严格查找)、`PVMW_MIGRATION`(1<<1,找 migration entry)、`PVMW_PGTABLE_CROSSED`(1<<16,跨越了页表边界) |

初始化用宏 `DEFINE_FOLIO_VMA_WALK(name, folio, vma, address, _flags)`(`include/linux/rmap.h:877`),
结束必须调用 `page_vma_mapped_walk_done()`(`include/linux/rmap.h:888`)释放 `ptl` 与 `pte` 映射。

### 2.6 `struct rmap_walk_control`:遍历的回调集合

`include/linux/rmap.h:953`:

| 字段 | 作用 |
| ---- | ---- |
| `arg` | 透传给 `rmap_one()`/`invalid_vma()` 的私有参数 |
| `try_lock` / `contended` | 输入:拿不到 rmap 锁就直接放弃而不睡眠;输出:是否因锁竞争提前退出 |
| `rmap_one` | 对每个"确实映射了该 folio 的 VMA"调用;返回 `false` 停止遍历 |
| `done` | 每处理完一个 VMA 判断是否可以提前结束(如 `folio_not_mapped()`) |
| `anon_lock` | 自定义获取 anon_vma 读锁的方式(默认 `folio_lock_anon_vma_read()`) |
| `invalid_vma` | 过滤不感兴趣的 VMA(如非 `VM_SHARED` 的 VMA 在 `folio_mkclean()` 中被跳过) |

### 2.7 标志位汇总

`enum ttu_flags`(`include/linux/rmap.h:94`),"try to unmap" 的行为开关:

| 标志 | 值 | 含义 |
| ---- | -- | ---- |
| `TTU_USE_SHARED_ZEROPAGE` | 0x2 | 大页未用页映射到共享零页 |
| `TTU_SPLIT_HUGE_PMD` | 0x4 | 遇到 PMD 映射先拆分成 PTE |
| `TTU_IGNORE_MLOCK` | 0x8 | 忽略 mlock,照常解除映射 |
| `TTU_SYNC` | 0x10 | 用 `PVMW_SYNC` 避免与并发 PTE 写入竞争 |
| `TTU_HWPOISON` | 0x20 | 把 PTE 转成 hwpoison entry |
| `TTU_BATCH_FLUSH` | 0x40 | 批量延迟 TLB 刷新,由调用者保证最终刷 |
| `TTU_RMAP_LOCKED` | 0x80 | 调用者已持有 rmap 锁,不要再加 |

`rmap_t`(`include/linux/rmap.h:326`)只有两个值:`RMAP_NONE`(0)与 `RMAP_EXCLUSIVE`(`BIT(0)`)。

`RMAP_EXCLUSIVE` 表示"该匿名页只属于当前进程",建立映射时顺带 `SetPageAnonExclusive()`;
`PG_anon_exclusive`(`include/linux/page-flags.h:146`,复用 `PG_owner_2`)是 COW 与 GUP 判断"能否直接复用该页"的关键。

## 3. 核心流程

### 3.0 总览

```mermaid
flowchart TB
    subgraph BUILD["建立 rmap(正向)"]
        A1["缺页 do_anonymous_page"] --> A2["folio_add_new_anon_rmap"]
        A3["COW / do_swap_page"] --> A4["folio_add_anon_rmap_pte(s)"]
        A5["文件页 finish_fault"] --> A6["folio_add_file_rmap_ptes"]
        A7["fork: dup_mmap"] --> A8["anon_vma_fork"]
    end

    subgraph WALK["反查 rmap(反向)"]
        B0["rmap_walk"] --> B1{"folio 类型?"}
        B1 -->|anon| B2["rmap_walk_anon"]
        B1 -->|file| B3["rmap_walk_file"]
        B1 -->|KSM| B4["rmap_walk_ksm"]
        B2 --> B7["vma_anon_address()"]
        B3 --> B8["vma_filebacked_address()"]
        B7 --> B9["page_vma_mapped_walk()"]
        B8 --> B9
        B9 --> B10["rmap_one(folio, vma, addr, arg)"]
    end

    subgraph USERS["使用者"]
        C1["folio_referenced (vmscan)"]
        C2["try_to_unmap (reclaim/khugepaged)"]
        C3["try_to_migrate (migration)"]
        C4["folio_mkclean (page_mkwrite/KSM)"]
    end

    USERS --> WALK
```

### 3.1 建立:从 `anon_vma_prepare` 到 `folio_add_*_rmap`

**(1) 先给 VMA 挂一个 anon_vma。** 缺页路径在真正分配页之前调用 `anon_vma_prepare()`
(`mm/internal.h:340`),它只是 `vma->anon_vma` 非空就直接返回 0,否则进入
`mm/rmap.c:185(__anon_vma_prepare)`:

- 先 `find_mergeable_anon_vma(vma)` 尝试复用**相邻 VMA** 的 anon_vma(典型场景:`mprotect` 切割出的 VMA);
- 失败则 `anon_vma_alloc()` 新建一个,`num_children++`(自环);
- 在 `anon_vma_lock_write()` + `mm->page_table_lock` 下用 `smp_store_release()` 发布 `vma->anon_vma`,
  同时 `anon_vma_chain_assign()` 挂上 AVC、`anon_rmap_tree_insert()` 插入区间树、`num_active_vmas++`。

缺页路径有个专门的变体 `mm/memory.c:3979(__vmf_anon_prepare)`:在仍持有 per-VMA 锁的基础上
`mmap_read_trylock()` 额外拿 mmap_lock,失败返回 `VM_FAULT_RETRY`;成功后才调用 `__anon_vma_prepare()`,因为它要查看相邻 VMA。

**(2) 建立映射时登记 rmap。** 三个层次的接口:

| 接口 | 位置 | 场景 |
| ---- | ---- | ---- |
| `folio_add_new_anon_rmap()` | `mm/rmap.c:1667` | **全新**的匿名页,mapcount 从 -1 直接置 0,不需要 inc-and-test |
| `folio_add_anon_rmap_pte()` / `_ptes()` | `mm/rmap.c:1620` | 已存在的匿名页再映射一次(共享、swapin、fork 后 COW) |
| `folio_add_anon_rmap_pmd()` | `mm/rmap.c:1641` | PMD 级别的 THP 映射 |
| `folio_add_file_rmap_pte()` / `_ptes()` | `mm/rmap.c:1754` | 文件页的 PTE 映射 |
| `folio_add_file_rmap_pmd()` / `_pud()` | `mm/rmap.c:1770` / `mm/rmap.c:1790` | 文件页的 PMD/PUD 映射 |

`folio_add_new_anon_rmap()` 内部调用 `__folio_set_anon()`(`mm/rmap.c:1488`):

```c
	if (!exclusive)
		anon_vma = anon_vma->root;
	anon_vma = (void *) anon_vma + FOLIO_MAPPING_ANON;
	WRITE_ONCE(folio->mapping, (struct address_space *) anon_vma);
	folio->index = linear_anon_page_index(vma, address);
```

**独占页**指向 `vma->anon_vma`(最"年轻"的锚点,反查范围最小);**可能共享的页**指向 `anon_vma->root`
(最"老"的锚点,保证能覆盖 fork 出的所有后代)。`WRITE_ONCE()` 保证指针值与 `FOLIO_MAPPING_ANON` 位
**同时**可见——否则并发的 `folio_test_anon()` 可能把 anon_vma 误当成 `address_space`。

> `mm/rmap.c:1465(folio_move_anon_rmap)` 则是反向优化:COW 之后页变成独占,就把 `folio->mapping` 从 root 改回 `vma->anon_vma`。

### 3.2 fork:`anon_vma_fork` 与 anon_vma 家族树

```mermaid
flowchart LR
    P["父 VMA<br/>anon_vma = A(root)"] -->|vm_area_dup| C["子 VMA"]
    C -->|"anon_vma_fork()"| C1["anon_vma_clone(VMA_OP_FORK)<br/>复制 AVC,挂到 A 的树上"]
    C1 --> C2{"maybe_reuse_anon_vma()?<br/>num_active_vmas==0 且<br/>num_children&lt;=1"}
    C2 -->|可复用| C3["vma->anon_vma = 现有节点"]
    C2 -->|不可复用| C4["新建 B: parent=A, root=A"]
```

`mm/rmap.c:382(anon_vma_fork)` 的调用点是 `mm/mmap.c:1775`,位于 `dup_mmap()` 循环内:

- 父 VMA 没有 `anon_vma`(从未缺页过)→ 直接返回 0,子 VMA 延迟到缺页再建;
- `VMA_WIPEONFORK_BIT` 的 VMA 特殊处理为 `tmp->anon_vma = NULL`;
- 否则先 `anon_vma_alloc()` + `anon_vma_chain_alloc()` 备好资源,再调
  `mm/rmap.c:324(anon_vma_clone)(vma, pvma, VMA_OP_FORK)` 复制所有 AVC;
- 复用成功(`vma->anon_vma` 已被赋值)则释放刚分配的资源;否则把新 anon_vma 的 `root` 指向
  `pvma->anon_vma->root`、`parent` 指向 `pvma->anon_vma`,`get_anon_vma(root)` 钉住根,
  再 `anon_rmap_tree_insert()` 让 rmap 可见。

`anon_vma_clone()` 还被 `mm/vma.c:588`(split)、`mm/vma.c:685`(merge unfaulted)、
`mm/vma.c:2085`(remap)复用,区别只在 `enum vma_operation`。

**COW 之后 rmap 的变化**:`copy_present_page()`(`mm/memory.c:1122`)在复制页时调用
`folio_add_new_anon_rmap(new_folio, dst_vma, addr, RMAP_EXCLUSIVE)`,新页挂在**子进程自己的** anon_vma 上,
父进程的旧页 mapcount 减一,此后 `try_to_unmap()` 对旧页的反查只会命中父进程的 VMA。

### 3.3 反查:`rmap_walk` 的三条路径

`mm/rmap.c:3161(rmap_walk)` 只做分派(代码见 4.6):按 `folio_test_ksm()` → `folio_test_anon()` → 文件页的顺序选择三条路径之一。

**(a) 匿名页 —— `mm/rmap.c:3025(rmap_walk_anon)`**

1. `locked == false` 时经 `mm/rmap.c:2983(rmap_walk_anon_lock)` 获取锁:优先 `rwc->anon_lock`
   (通常是 `folio_lock_anon_vma_read()`),否则 `folio_anon_vma()` + trylock;`try_lock` 为真且拿不到锁则置 `contended = true` 返回;
2. 以 `folio_pgoff(folio)` 到 `+ folio_nr_pages() - 1` 为区间,用 `anon_rmap_tree_foreach(avc, anon_vma, ...)` 扫区间树;
3. 对每个 `avc->vma` 调 `vma_anon_address()` 算出虚拟地址,再 `invalid_vma()` 过滤 → `rmap_one()` → `done()`;
4. 未持锁时 `anon_vma_unlock_read()`。

**(b) 文件页 —— `mm/rmap.c:3143(rmap_walk_file)` → `mm/rmap.c:3091(__rmap_walk_file)`**

同样的骨架,但锁是 `i_mmap_lock_read()`、树是 `mapping->i_mmap`、地址用 `vma_filebacked_address()`。

**(c) KSM 页 —— `mm/ksm.c:3225(rmap_walk_ksm)`**

KSM 合并页的 `folio->mapping` 指向 `struct ksm_stable_node`(`mm/ksm.c:160`)而非 anon_vma。
遍历沿 `stable_node->hlist` 走每个 `struct ksm_rmap_item`(记录了 `anon_vma`、`mm`、`address`、`linear_page_index`),
再在该 `anon_vma` 的区间树里按 `linear_page_index` 找 VMA,并分两轮:先本轮 `mm`,再其它 fork 出来的 mm(`search_new_forks`)。

**(d) `page_vma_mapped_walk()` 的职责**

`mm/page_vma_mapped.c:186(page_vma_mapped_walk)` 把"VMA + 地址"落到具体 PTE:hugetlb VMA 直接
`hugetlb_walk()` + `huge_pte_lock()`;普通 VMA 逐级 `pgd → p4d → pud → pmd`,缺失层级用 `step_forward()`
按整块跳过;命中 `pmd_trans_huge()` 时 `pmd_lock()` 后重读 `*pmd`(防 THP 被拆);
PTE 层级由 `map_pte()` 负责映射与加锁,`check_pte()` 判断 PFN 区间是否重叠。
详细逐行走读见 4.3。

**(e) `folio_referenced()`:回收前的活跃度检测**

`mm/rmap.c:1087(folio_referenced)` 构造 `rwc`:`rmap_one = folio_referenced_one()`(`mm/rmap.c:922`)、
`anon_lock = folio_lock_anon_vma_read`、`try_lock = true`、`invalid_vma = invalid_folio_referenced_vma()`
(`mm/rmap.c:1051`,跳过无 recency 的 VMA 与非目标 memcg)。`folio_referenced_one()` 用 `page_vma_mapped_walk()`
逐 PTE 清 young 位(`clear_flush_young_ptes()` / `pmdp_clear_flush_young_notify()`),MGLRU 下改用 `lru_gen_look_around()`;
`pra.mapcount` 归零或遇到 `VM_LOCKED` 即停止。返回"被访问过的映射数",锁竞争时返回 -1。

### 3.4 解除映射:`try_to_unmap` → `try_to_unmap_one`

```mermaid
sequenceDiagram
    participant V as vmscan/khugepaged
    participant T as try_to_unmap
    participant R as rmap_walk_anon/file
    participant O as try_to_unmap_one
    V->>T: try_to_unmap(folio, flags)
    T->>R: rmap_walk(folio, rwc)
    loop 每个 VMA(命中即处理)
        R->>O: rmap_one(folio, vma, address, flags)
        O->>O: page_vma_mapped_walk() 找 PTE
        O->>O: mlock 检查 → 批量清 PTE → 刷 TLB
        O->>O: 换 swap entry → folio_remove_rmap_ptes()
        O-->>R: 返回 false 表示放弃
        R->>R: done() == folio_not_mapped()?
    end
    T-->>V: 返回
```

`mm/rmap.c:2451(try_to_unmap)` 只是构造 `rmap_walk_control`:

- `rmap_one` 在 hugetlb 且 hwpoison 时是 `try_to_unmap_poisoned_hugetlb_one()`(`mm/rmap.c:2003`),否则为 `try_to_unmap_one`;
- `done = folio_not_mapped()`(`mm/rmap.c:2435`),`!folio_mapped()` 即提前结束;`TTU_RMAP_LOCKED` 决定走 `rmap_walk_locked()` 还是 `rmap_walk()`。

`try_to_unmap_one()`(`mm/rmap.c:2220`)逐点说明见 4.4。

`mm/rmap.c:2800(try_to_migrate)` 是迁移版本:`rmap_one = try_to_migrate_one`(`mm/rmap.c:2473`),
把 PTE 换成 **migration entry** 而非 swap entry,**总是忽略 mlock**,且 `flags` 只允许
`TTU_RMAP_LOCKED | TTU_SPLIT_HUGE_PMD | TTU_SYNC | TTU_BATCH_FLUSH`。迁移结束后
`mm/migrate.c:478(remove_migration_ptes)` 再反向走一次 rmap,把 migration entry 换回指向新 folio 的 PTE。

**mlock 与 `TTU_IGNORE_MLOCK`**:默认情况下 `try_to_unmap_one()` 遇到 `VM_LOCKED` 的 VMA 会 `ret = false`、
调 `mlock_vma_folio()` 恢复 mlock 并结束该 VMA;只有带 `TTU_IGNORE_MLOCK`(khugepaged、迁移、`unmap_folio()`)才强行解除。

### 3.5 清理写保护:`folio_mkclean`

`mm/rmap.c:1222(folio_mkclean)` 用于**共享文件页被写回前清理脏 PTE**:
`page_mkwrite()` 路径、KSM、`memory-failure` 都会调用。

- `invalid_vma = invalid_mkclean_vma()`(`mm/rmap.c:1214`):**只处理 `VM_SHARED` 的 VMA**;
- `rmap_one = page_mkclean_one()`(`mm/rmap.c:1203`)→ `page_vma_mkclean_one()`(`mm/rmap.c:1126`),对每个命中 PTE
  执行 `flush_cache_page()` → `ptep_clear_flush()` → `pte_wrprotect()` + `pte_mkclean()` → `set_pte_at()`;
  PMD 映射走 `pmdp_invalidate()` + `pmd_wrprotect()` + `pmd_mkclean()`;
- 整个过程包在 `mmu_notifier_invalidate_range_start/end()` 之间,范围按最坏情况(整页表)估算。

相似的还有 `mm/rmap.c:1297(mapping_wrprotect_range())` 与 `mm/rmap.c:1334(pfn_mkclean_range())`,
它们是"不依赖具体 folio"的变体。

### 3.6 生命周期:从 `unlink_anon_vmas` 到 `anon_vma_free`

```mermaid
flowchart LR
    U["unlink_anon_vmas(vma)"] --> L1["anon_vma_lock_write(active)"]
    L1 --> L2["逐 avc: anon_rmap_tree_remove()"]
    L2 --> L3{"RB_EMPTY_ROOT?"}
    L3 -->|是| L4["num_children--, 留待第二轮释放"]
    L3 -->|否| L5["list_del + anon_vma_chain_free()"]
    L4 --> L6["num_active_vmas--, vma->anon_vma = NULL"]
    L5 --> L6
    L6 --> L7["anon_vma_unlock_write()"]
    L7 --> L8["第二轮: put_anon_vma() → anon_vma_free()"]
```

- `mm/rmap.c:483(unlink_anon_vmas)` 在 `mm/memory.c:401`(`unmap_vmas()`)及 `mm/vma.c`、`mm/mremap.c` 中被调用;
- **为什么分两轮**:`__put_anon_vma()` → `anon_vma_free()` 可能要 `anon_vma_lock_write(root)`,
  而持 root 写锁时不能再拿同一把锁,必须先放开;
- `mm/rmap.c:110(anon_vma_free)` 有个精妙同步:若 `rwsem_is_locked(&anon_vma->root->rwsem)`,
  就先 `anon_vma_lock_write()` + `anon_vma_unlock_write()` 一次,保证并发的 `folio_lock_anon_vma_read()`
  不会拿到正在被释放的 anon_vma;
- `anon_vma` 的 slab 用 `SLAB_TYPESAFE_BY_RCU` 创建(`mm/rmap.c:556(anon_vma_init)`),
  所以 `folio_get_anon_vma()` 可以在 RCU 读侧安全地 `atomic_inc_not_zero()`;
  `CONFIG_DEBUG_VM_RB` 则在 `anon_rmap_tree_insert()` 中记录 `cached_vma_start/last` 供 `anon_rmap_tree_verify()` 校验。

### 3.7 特殊场景

| 场景 | 处理方式 | 关键代码 |
| ---- | -------- | -------- |
| **KSM 合并页** | `folio->mapping` 带 `FOLIO_MAPPING_KSM`,指向 `ksm_stable_node`;遍历走 `rmap_walk_ksm()` | `mm/ksm.c:3225` |
| **hugetlb** | 不走 anon_vma 区间树,只用 `_entire_mapcount`/`_large_mapcount` | `mm/rmap.c:3188(hugetlb_add_anon_rmap)`、`mm/rmap.c:3202(hugetlb_add_new_anon_rmap)` |
| **大 folio(large folio)** | `_large_mapcount` 记页数、`_entire_mapcount` 记整块映射;`__folio_remove_rmap()` 检测到 `partially_mapped` 时 `deferred_split_folio()` | `mm/rmap.c:1801(__folio_remove_rmap)` |
| **`PageAnonExclusive`** | 建立时按 `RMAP_EXCLUSIVE` 设置;fork/GUP 共享前必须 `ClearPageAnonExclusive()`,失败返回 `-EBUSY` | `include/linux/rmap.h:708(__folio_try_share_anon_rmap)` |
| **PFN swap PTE** | device-private/exclusive 条目在 `check_pte()`/`map_pte()` 中当作有效映射 | `mm/page_vma_mapped.c:107` |

## 4. 关键代码走读

### 4.1 `mm/rmap.c:1541(__folio_add_anon_rmap)`

```c
static __always_inline void __folio_add_anon_rmap(struct folio *folio,
		struct page *page, int nr_pages, struct vm_area_struct *vma,
		unsigned long address, rmap_t flags, enum pgtable_level level)
{
	int i;

	VM_WARN_ON_FOLIO(!folio_test_anon(folio), folio);

	__folio_add_rmap(folio, page, nr_pages, vma, level);

	if (likely(!folio_test_ksm(folio)))
		__page_check_anon_rmap(folio, page, vma, address);

	if (flags & RMAP_EXCLUSIVE) {
		switch (level) {
		case PGTABLE_LEVEL_PTE:
			for (i = 0; i < nr_pages; i++)
				SetPageAnonExclusive(page + i);
			break;
		case PGTABLE_LEVEL_PMD:
			SetPageAnonExclusive(page);
			break;
		/* ... */
		}
	}
	/* ... 一组 VM_WARN_ON_FOLIO 一致性检查 ... */
	if (folio_nr_pages(folio) == nr_pages)
		mlock_vma_folio(folio, vma);
}
```

- `__folio_add_rmap()`(`mm/rmap.c:1377`)是所有 add 路径的公共部分:按 `level` 分 PTE/PMD/PUD 三档维护
  `_mapcount`/`_large_mapcount`/`_entire_mapcount`/`_nr_pages_mapped`,并调 `__folio_mod_stat()` 更新 `NR_ANON_MAPPED`/`NR_ANON_THPS` 等统计。
- `__page_check_anon_rmap()`(`mm/rmap.c:1520`)是调试断言:校验 `folio_anon_vma(folio)->root == vma->anon_vma->root`
  且 `page_pgoff()` 与 `linear_anon_page_index()` 一致,保证页挂在正确的 anon_vma 家族里。
- `RMAP_EXCLUSIVE` 只在"确认独占"时才置 `PG_anon_exclusive`;一旦置上,后续 fork/GUP 想共享就必须先清除,
  `folio_try_share_anon_rmap_*()` 会在页可能被 pin 时返回 `-EBUSY` 让调用者退回复制。
- 末句:只有**整个 folio 都被这次调用映射**时才 mlock,部分映射的大页可被拆分后回收。

### 4.2 `mm/rmap.c:382(anon_vma_fork)`

```c
int anon_vma_fork(struct vm_area_struct *vma, struct vm_area_struct *pvma)
{
	struct anon_vma_chain *avc;
	struct anon_vma *anon_vma;
	int rc;

	if (!pvma->anon_vma)		/* 父 VMA 从未缺页过 */
		return 0;

	/* Drop inherited anon_vma, we'll reuse existing or allocate new. */
	vma->anon_vma = NULL;

	anon_vma = anon_vma_alloc();
	if (!anon_vma)
		return -ENOMEM;
	avc = anon_vma_chain_alloc(GFP_KERNEL);
	if (!avc) {
		put_anon_vma(anon_vma);
		return -ENOMEM;
	}

	rc = anon_vma_clone(vma, pvma, VMA_OP_FORK);
	if (rc || vma->anon_vma) {
		put_anon_vma(anon_vma);
		anon_vma_chain_free(avc);
		return rc;
	}
	/* ... 设置 root/parent、插入区间树 ... */
}
```

- 第一步 `vma->anon_vma = NULL` 很关键:`vm_area_dup()` 是浅拷贝,子 VMA 会继承父指针,
  必须先丢掉,否则 `maybe_reuse_anon_vma()` 的判断和引用计数都会错。
- `anon_vma_clone()`(`mm/rmap.c:324`)做两件事:先无锁地为 `src->anon_vma_chain` 中每个 AVC 分配副本并挂到 `dst`,
  再在 `anon_vma_lock_write(active_anon_vma)` 下统一 `anon_rmap_tree_insert()`;
- 复用判定在 `maybe_reuse_anon_vma()`(`mm/rmap.c:274`):仅当 `num_active_vmas == 0 && num_children <= 1` 才复用,
  避免反复 fork 产生大量无人使用的 anon_vma;
- 未复用时新节点的 `root` 指向父的 root(锁住同一把 `rwsem`),`get_anon_vma(root)` 钉住根防止它先被释放;
- 失败路径由 `cleanup_partial_anon_vmas()`(`mm/rmap.c:456`)回收已分配的 AVC 并把 `vma->anon_vma` 重置为 NULL。

### 4.3 `mm/page_vma_mapped.c:186(page_vma_mapped_walk)`

```c
bool page_vma_mapped_walk(struct page_vma_mapped_walk *pvmw)
{
	unsigned long end;
	/* ... hugetlb 分支:hugetlb_walk() + huge_pte_lock() ... */
	if (pvmw->pmd && !pvmw->pte)
		return not_found(pvmw);
	end = vma_address_end(pvmw);
	if (pvmw->pte)
		goto next_pte;
restart:
	do {
		pgd = pgd_offset(pvmw->vma->vm_mm, pvmw->address);
		if (!pgd_present(*pgd)) {
			step_forward(pvmw, PGDIR_SIZE);
			continue;
		}
		pvmw->pmd = pmd_offset(pud, pvmw->address);
		pmde = pmdp_get_lockless(pvmw->pmd);
		if (IS_ENABLED(CONFIG_TRANSPARENT_HUGEPAGE) && pmd_trans_huge(pmde)) {
			pvmw->ptl = pmd_lock(pvmw->vma->vm_mm, pvmw->pmd);
			pmde = *pvmw->pmd;	/* 加锁后必须重读 */
		}
		if (!map_pte(pvmw, &pmde, &ptl)) { /* ... */ }
		if (check_pte(pvmw, 1))
			return true;
next_pte:
		/* ... 前进 PAGE_SIZE,跨页表边界则置 PVMW_PGTABLE_CROSSED 并 restart ... */
	} while (pvmw->address < end);
	return false;
}
```

- 每层缺失都 `step_forward()` 按**整块**(PGDIR/P4D/PUD/PMD)跳过,这是大 folio 跨多页表时的性能关键;
- `pmdp_get_lockless()` 先无锁读 PMD,只在发现可能是 THP/migration/device-private 时才 `pmd_lock()`,
  加锁后必须**重新读** `*pmd`——中间 THP 可能已经被拆;
- `pvmw->pmd && !pvmw->pte` 表示"上一次迭代已处理完唯一的 PMD 映射",直接 `not_found()`;
  `pvmw->pte` 非空说明正在 PTE 循环中,直接跳到 `next_pte`;
- 跨页表边界(`(address & (PMD_SIZE - PAGE_SIZE)) == 0`)时释放旧 `ptl`、`pte_unmap()`、置 `PVMW_PGTABLE_CROSSED`
  并 `goto restart`,因为一把 `ptl` 只能保护一张页表;
- `check_pte()` 对 hugetlb 用 `huge_ptep_get()`,对 `PVMW_MIGRATION` 用 `softleaf_is_migration()` + `softleaf_to_pfn()`,
  对非 present 且非 migration 的 PTE 只接受 device-private/exclusive 条目。

### 4.4 `mm/rmap.c:2220(try_to_unmap_one)`

```c
	while (page_vma_mapped_walk(&pvmw)) {
		nr_pages = 1;
		if (!(flags & TTU_IGNORE_MLOCK) && (vma->vm_flags & VM_LOCKED)) {
			ptes++;
			ret = false;
			if (pvmw.pte && ptes != pvmw.nr_pages)
				continue;
			if (!(pvmw.flags & PVMW_PGTABLE_CROSSED))
				mlock_vma_folio(folio, vma);
			goto walk_done;
		}
		pteval = ptep_get(pvmw.pte);
		page = folio_page(folio, pfn - folio_pfn(folio));
		if (likely(pte_present(pteval))) {
			nr_pages = folio_unmap_pte_batch(folio, &pvmw, flags, pteval);
			end_addr = pvmw.address + nr_pages * PAGE_SIZE;
			pteval = get_and_clear_ptes(mm, pvmw.address, pvmw.pte, nr_pages);
			if (should_defer_flush(mm, flags))
				set_tlb_ubc_flush_pending(mm, pteval, pvmw.address, end_addr);
			else
				flush_tlb_range(vma, pvmw.address, end_addr);
		}
		/* ... 脏位转移、uffd-wp、hwpoison、pte_unused、匿名页换 swap entry ... */
finish_unmap:
		folio_remove_rmap_ptes(folio, page, nr_pages, vma);
walk_done:
		page_vma_mapped_walk_done(&pvmw);
		break;
	}
```

> 注:以上为节选,对 `page_vma_mapped_walk()` 循环内的 `PVMW_PGTABLE_CROSSED`、hugetlb/PFN-swap 分支做了改写或省略;完整实现见 `mm/rmap.c:2220`。

- **mlock 处理**:`ret = false` 但不立即退出,因为可能还有后续 PTE 需要遍历才能判断"整页都被 mlock";
  只有当 `ptes == pvmw.nr_pages` 且未跨页表时才 `mlock_vma_folio()` 并结束。
- **批量与 TLB**:`folio_unmap_pte_batch()`(`mm/rmap.c:1969`)只在"同一 VMA + 同一页表 + 非 anon-swapbacked(或 lazyfree/file)"时返回 >1;
  `should_defer_flush()`(`mm/rmap.c:791`)仅在 `TTU_BATCH_FLUSH` 且架构允许时改为 `set_tlb_ubc_flush_pending()`(`mm/rmap.c:746`)
  记录到 `current->tlb_ubc`,否则立即 `flush_tlb_range()`。清 PTE 后若原 PTE 带 dirty 位还要 `folio_mark_dirty()`,
  且**脏 PTE 必须在 IO 前刷干净**,否则远端 CPU 可能还在写。
- **匿名页换出**:`ttu_anon_folio()`(`mm/rmap.c:2197`)分两支:非 swapbacked(lazyfree)走 `ttu_anon_lazyfree_folio()`(`mm/rmap.c:2093`),只减 `MM_ANONPAGES`;
  swapbacked 走 `ttu_anon_swapbacked_folio()`(`mm/rmap.c:2161`),`folio_dup_swap()` → `arch_unmap_one()` → `folio_try_share_anon_rmap_pte()`
  → `dec_mm_counter(MM_ANONPAGES)` + `inc_mm_counter(MM_SWAPENTS)` → 写 swap PTE。
- **收尾**:`folio_remove_rmap_ptes()` 递减 mapcount,`folio_put_refs()` 释放页表持有的引用;
  若 `nr_pages == folio_nr_pages(folio)` 说明整块 folio 都处理完,直接 `goto walk_done` 提前结束。
- 整个循环包在 `mmu_notifier_invalidate_range_start/end()` 之间,保证设备侧(如 GPU)不会在解除映射期间继续用旧页表。

### 4.5 `mm/rmap.c:1222(folio_mkclean)`

```c
int folio_mkclean(struct folio *folio)
{
	int cleaned = 0;
	struct address_space *mapping;
	struct rmap_walk_control rwc = {
		.arg = (void *)&cleaned,
		.rmap_one = page_mkclean_one,
		.invalid_vma = invalid_mkclean_vma,
	};

	BUG_ON(!folio_test_locked(folio));

	if (!folio_mapped(folio))
		return 0;

	mapping = folio_mapping(folio);
	if (!mapping)
		return 0;

	rmap_walk(folio, &rwc);

	return cleaned;
}
```

- 调用者必须持有 folio 锁(`BUG_ON`),因为遍历假设 `folio->mapping` 不变;`folio_mapped()` 为假直接返回 0。
- `folio_mapping()` 对匿名页/KSM 页返回 NULL,所以 `folio_mkclean()` 天然只对**文件页**生效;
  `invalid_mkclean_vma()` 再滤掉非 `VM_SHARED` 的 VMA(私有映射的脏 PTE 不影响文件系统一致性)。
- `page_mkclean_one()` 用 `PVMW_SYNC` 初始化 `pvmw`,确保 `pte_offset_map_lock()` 拿到的是稳定 PTL。
- 返回值是被清理(且原本可写或脏)的 PTE 个数,`page_mkwrite()` 用它判断是否需要 `set_page_dirty()`。

### 4.6 `mm/rmap.c:3161(rmap_walk)`

```c
void rmap_walk(struct folio *folio, struct rmap_walk_control *rwc)
{
	if (unlikely(folio_test_ksm(folio)))
		rmap_walk_ksm(folio, rwc);
	else if (folio_test_anon(folio))
		rmap_walk_anon(folio, rwc, false);
	else
		rmap_walk_file(folio, rwc, false);
}
```

- 三个分支对应三种 `folio->mapping` 语义:`FOLIO_MAPPING_KSM`、`FOLIO_MAPPING_ANON`、裸 `address_space`。
- `locked` 参数为 `false`,表示由被调用者自己获取 rmap 锁;`rmap_walk_locked()`(`mm/rmap.c:3172`)
  则要求调用者已持锁,且**不支持 KSM**(`VM_BUG_ON_FOLIO`)。选哪条路径只依赖 `folio->mapping` 的低位标志,
  这也是 `__folio_set_anon()` 必须用 `WRITE_ONCE()` 保证指针与标志同时可见的原因。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 对 rmap 的影响 |
| ---- | ---- | ------------- |
| `CONFIG_MMU` | 各架构 `arch/*/Kconfig`(如 `arch/arm64/Kconfig:283`) | 关闭后 `include/linux/rmap.h` 提供空的 `folio_referenced()`/`try_to_unmap()`/`folio_mkclean()`,`anon_vma_prepare()` 恒为 0 |
| `CONFIG_TRANSPARENT_HUGEPAGE` | `mm/Kconfig:835` | 打开后 `folio_add_anon_rmap_pmd()`/`folio_add_file_rmap_pmd()` 才有实际实现,`page_vma_mapped_walk()` 才会识别 `pmd_trans_huge()`;同时选中 `MM_ID` |
| `CONFIG_HUGETLB_PAGE` | `fs/Kconfig:273` | 打开后 `mm/rmap.c:3188` 起的 `hugetlb_add_anon_rmap()`/`hugetlb_add_new_anon_rmap()` 才参与编译 |
| `CONFIG_KSM` | `mm/Kconfig:728` | 打开后才有 `folio_test_ksm()` 与 `rmap_walk_ksm()`,匿名页的 `mapping` 才可能出现 `FOLIO_MAPPING_ANON_KSM` |
| `CONFIG_DEBUG_VM` / `CONFIG_DEBUG_VM_RB` | `lib/Kconfig.debug:857` / `lib/Kconfig.debug:885` | 前者打开大量 `VM_BUG_ON_*`/`VM_WARN_ON_*`(含 `__folio_rmap_sanity_checks()`);后者在 `anon_vma_chain` 中记录 `cached_vma_start/last`,供 `anon_rmap_tree_verify()` 校验区间树 |
| `CONFIG_NO_PAGE_MAPCOUNT` | `mm/Kconfig:981` | 大页不再维护 per-page `_mapcount`,改用 `_large_mapcount` + per-mm mapcount,`__folio_add_rmap()` 走不同分支;`CONFIG_PAGE_MAPCOUNT`(`mm/Kconfig:997`)为 `def_bool !NO_PAGE_MAPCOUNT` |
| `CONFIG_MM_ID` | `mm/Kconfig:832` | 打开 per-mm mapcount(`_mm_id[2]`/`_mm_id_mapcount[2]`),用于判断大页是否被单进程独占映射 |
| `CONFIG_ARCH_WANT_BATCHED_UNMAP_TLB_FLUSH` | `init/Kconfig:977` | 打开后 `set_tlb_ubc_flush_pending()`/`should_defer_flush()`/`flush_tlb_batched_pending()` 才有实现,`TTU_BATCH_FLUSH` 才生效 |

### 5.2 运行期开关与观测点

| 接口 | 内容 | 与 rmap 的关系 |
| ---- | ---- | -------------- |
| `/proc/vmstat` 的 `nr_anon_pages` / `nr_mapped` | `NR_ANON_MAPPED`(`include/linux/mmzone.h:258`)/ `NR_FILE_MAPPED`(`include/linux/mmzone.h:259`) | 匿名页/文件页被映射的总页数,由 `__folio_mod_stat()` 维护 |
| `/proc/vmstat` 的 `nr_anon_transparent_hugepages` / `nr_*_pmdmapped` | `NR_ANON_THPS`(`include/linux/mmzone.h:269`)等 | PMD 映射的 THP / shmem / 文件页数 |
| `/proc/vmstat` 的 `nr_tlb_remote_flush*` | `CONFIG_DEBUG_TLBFLUSH` | 观察 `TTU_BATCH_FLUSH` 延迟刷新效果 |
| `/proc/<pid>/status` 的 `RssAnon`/`RssFile` | `mm->rss_stat[]` | `dec_mm_counter()`(`include/linux/mm.h:3544`)在解除映射时更新 |
| `/proc/<pid>/clear_refs` | `fs/proc/task_mmu.c:1678` 起的 `clear_refs_types` | 写 1/2/3/4 清 young 位,与 `folio_referenced()` 语义相关 |
| `/sys/kernel/mm/page_idle/bitmap` | `mm/page_idle.c:118` | 读取时走 `rmap_walk()` 清 PTE young 位 |
| `/sys/kernel/mm/ksm/run` | `Documentation/mm/ksm.rst` | 只有置 1 后 ksmd 才会合并页面、产生 KSM 页 |

> 说明:rmap 本身**没有模块参数或 sysctl 开关**,行为完全由调用者的 `ttu_flags` 与 `rmap_walk_control` 决定;
> 上表均为影响 rmap 输入/输出的观测点。

## 6. 与其他模块的交互

```mermaid
flowchart TB
    subgraph CORE["rmap 核心"]
        RMAP["mm/rmap.c"]
        PVMW["mm/page_vma_mapped.c"]
        IT["mm/interval_tree.c"]
    end

    subgraph UP["上游:建立映射"]
        FAULT["mm/memory.c<br/>do_anonymous_page / do_swap_page"]
        THP["mm/huge_memory.c<br/>do_huge_pmd_anonymous_page"]
        VFORK["mm/mmap.c:1775<br/>dup_mmap → anon_vma_fork"]
    end

    subgraph DOWN["下游:使用反查结果"]
        VMSCAN["mm/vmscan.c"]
        MIG["mm/migrate.c"]
        KHP["mm/khugepaged.c"]
        IDLE["mm/page_idle.c / mm/ksm.c"]
    end

    UP -->|"folio_add_*_rmap()"| RMAP
    RMAP --> PVMW
    RMAP --> IT
    VMSCAN -->|"folio_referenced() / try_to_unmap()"| RMAP
    MIG -->|"try_to_migrate()"| RMAP
    KHP -->|"try_to_unmap(TTU_IGNORE_MLOCK)"| RMAP
    IDLE -->|"rmap_walk() / rmap_walk_ksm()"| RMAP
    RMAP -->|"folio_remove_rmap_*()"| FAULT
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| `mm/memory.c` | 缺页/COW/换入时**建立** rmap;`zap_pte_range()` 中**撤销** rmap | `folio_add_new_anon_rmap()`(`mm/memory.c:4111`)、`folio_remove_rmap_pte()`(`mm/memory.c:1906`) |
| `mm/vma.c` | VMA split/merge/remap 时同步 anon_vma 区间树 | `anon_vma_clone()`(`mm/vma.c:588`/`685`/`2085`)、`anon_rmap_tree_pre/post_update_vma()`(`mm/vma.c:316`/`325`) |
| `mm/huge_memory.c` | THP 的建立与拆分必须同步 PMD/PTE 两套 mapcount | `folio_add_anon_rmap_pmd()`(`mm/huge_memory.c:5337`)、`__split_huge_pmd_locked()` 中的 `folio_add_anon_rmap_ptes()`(`mm/huge_memory.c:3345`) |
| `mm/vmscan.c` | 回收前用 `folio_referenced()` 判活跃度,再用 `try_to_unmap()` 解除映射 | `folio_check_references()`(`mm/vmscan.c:868`)、`shrink_folio_list()`(`mm/vmscan.c:1058`,调用点 `:1349`) |
| `mm/migrate.c` | 迁移时换成 migration entry,完成后换回 | `try_to_migrate()`(`mm/rmap.c:2800`)、`remove_migration_ptes()`(`mm/migrate.c:478`) |
| `mm/khugepaged.c` | collapse 前必须清空页表并 `folio_remove_rmap_ptes()` | `mm/khugepaged.c:2443`、`mm/khugepaged.c:2032` |
| `mm/ksm.c` | 合并页用 `ksm_stable_node` + `ksm_rmap_item` 做反查 | `rmap_walk_ksm()`(`mm/ksm.c:3225`) |
| `mm/page_idle.c` | 通过 rmap 清 PTE young 位实现 idle 页跟踪 | `page_idle_clear_pte_refs()`(`mm/page_idle.c:97`) |
| `mm/mmu_notifier.c` | 解除映射/写保护期间通知设备侧;锁序 `i_mmap_rwsem` → `anon_vma->rwsem` → `ptl` | `mmu_notifier_invalidate_range_start()`,详见 `Documentation/mm/process_addrs.rst` |

与现有文档的关系:

- 页表层级、PTE 位域与 `set_pte_at()` 语义见 [11-mm-page-table.md](./11-mm-page-table.md);
- `struct folio` 的 `flags`/`lru`/`memcg_data` 布局见 [12-mm-buddy.md](./12-mm-buddy.md);
- slab 页复用 `struct page` 字段、`folio_test_slab()` 必须先于 `folio_test_anon()` 的原因见 [13-mm-slub.md](./13-mm-slub.md);
- VMA 创建/合并/分裂、`mmap_lock` 与 per-VMA 锁见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md);
- 缺页路径调用 `folio_add_new_anon_rmap()` 见 [34-mm-page-fault.md](./34-mm-page-fault.md);
- 文件页的 `address_space`、`i_mmap` 与 page cache 见 [35-mm-page-cache.md](./35-mm-page-cache.md);
- `shrink_folio_list()` 中 `try_to_unmap()` 的位置见 [37-mm-reclaim.md](./37-mm-reclaim.md);
- `try_to_unmap_one()` 写入的 swap entry 如何换入见 [38-mm-swap.md](./38-mm-swap.md);
- THP 的 PMD/PTE 双轨 mapcount 与 `__split_huge_pmd_locked()` 见 [41-mm-thp.md](./41-mm-thp.md);
- `try_to_migrate()` 与 migration entry 的生命周期见 [45-mm-migration.md](./45-mm-migration.md);
- `PageAnonExclusive` 与 GUP 的 `gup_must_unshare()` 之间的屏障见 [48-mm-gup.md](./48-mm-gup.md);
- fork 时 VMA 复制的上层流程见 [../process/04-process.md](../process/04-process.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/process_addrs.rst` —— rmap 锁序的权威说明(`i_mmap_rwsem → anon_vma->rwsem → ptl`)
- `Documentation/mm/transhuge.rst` —— THP 的 PMD/PTE 映射与拆分时的 rmap 处理
- `Documentation/mm/ksm.rst` —— KSM 合并页的 stable tree 与 rmap_item 机制
- `Documentation/mm/page_migration.rst` —— `try_to_migrate()`/`remove_migration_ptes()` 的上下文
- `Documentation/mm/page_reclaim.rst` —— 回收路径中 `folio_referenced()`/`try_to_unmap()` 的位置
- `Documentation/mm/page_cache.rst` —— `address_space->i_mmap` 与文件页 rmap
- `Documentation/mm/mmu_notifier.rst` —— 解除映射/写保护期间的设备侧通知
- `Documentation/mm/unevictable-lru.rst` —— mlock 与 `TTU_IGNORE_MLOCK` 的背景
- `Documentation/mm/multigen_lru.rst` —— MGLRU 下 `folio_referenced()` 的 look-around 优化
- `Documentation/mm/hwpoison.rst` —— `TTU_HWPOISON` 与 hwpoison entry
- `Documentation/admin-guide/mm/ksm.rst` —— `/sys/kernel/mm/ksm/` 的运行期开关
- `Documentation/admin-guide/mm/idle_page_tracking.rst` —— 基于 rmap 的 idle 页跟踪接口
- `Documentation/admin-guide/mm/transhuge.rst` —— `/sys/kernel/mm/transparent_hugepage/` 开关

### 相关文档

- 同目录:[11-mm-page-table.md](./11-mm-page-table.md)(页表)、[12-mm-buddy.md](./12-mm-buddy.md)(物理页)、[13-mm-slub.md](./13-mm-slub.md)(slab 页)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)(VMA)、[34-mm-page-fault.md](./34-mm-page-fault.md)(缺页)、[35-mm-page-cache.md](./35-mm-page-cache.md)(页缓存)、[37-mm-reclaim.md](./37-mm-reclaim.md)(回收)、[38-mm-swap.md](./38-mm-swap.md)(交换)、[41-mm-thp.md](./41-mm-thp.md)(THP)、[45-mm-migration.md](./45-mm-migration.md)(迁移)、[48-mm-gup.md](./48-mm-gup.md)(GUP)
- 跨目录:[../process/04-process.md](../process/04-process.md)(进程创建/退出时的 anon_vma 生命周期)
