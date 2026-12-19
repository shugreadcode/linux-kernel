# 45 页面迁移与压缩:从 migrate_pages 到 compact_zone

> **对应源码**:`mm/migrate.c`、`mm/compaction.c`、`mm/cma.c`、`mm/page_isolation.c`、`include/linux/migrate.h`、`include/linux/compaction.h`
> **内核版本**:v7.3.9

## 1. 概述

页面迁移(page migration)把一个**正在被使用**的物理页(folio)整体搬到另一个物理页:数据被复制到新页,页表项改写指向新页,旧页引用逐步撤掉后归还伙伴系统。迁移只负责安全地搬;决定搬哪些页、从哪里搬、搬到哪里的,是上层调用者。

典型用户有五类:**内存压缩(compaction)**把 movable(可迁移)页从分散的 pageblock 搬走,腾出连续高阶空闲块,缓解**外部碎片(external fragmentation)**;**CMA(Contiguous Memory Allocator,连续内存分配器)**预留连续区域,平时只放 movable 页,需要时靠迁移腾位;**内存热插拔(memory hotplug)**在 offline 前必须把页全部搬走;**NUMA balancing 与 `mbind(2)`/`migrate_pages(2)`** 把页搬到更合适的节点;设备私有内存迁移由 `mm/migrate_device.c` 的三段式 API 完成。

`migrate_pages()` 是所有场景共用的**唯一收口点**;`compact_zone()` 是压缩主循环,它不操作页表,只调用 `migrate_pages()` 搬页。

| 子系统 | 关键入口 | 职责 | 目标页来源 |
| ------ | -------- | ---- | ---------- |
| 迁移核心 | `migrate_pages()`(`mm/migrate.c:2180`) | 复制数据、切换 mapping、替换 PTE、释放旧页 | 调用者的 `new_folio_t` 回调 |
| 压缩 | `compact_zone()`(`mm/compaction.c:2562`) | 隔离 movable 页并驱动迁移,直到出现目标阶空闲块 | `compaction_alloc()`(`mm/compaction.c:1892`) |
| CMA | `cma_alloc()`(`mm/cma.c:953`) | 按位图分配连续页,失败则迁移腾位 | `alloc_contig_frozen_range_noprof()`(`mm/page_alloc.c:7381`) |
| 页隔离 | `start_isolate_page_range()`(`mm/page_isolation.c:514`) | 把 pageblock 标成 `MIGRATE_ISOLATE` | — |
| 热插拔 | `offline_pages()`(`mm/memory_hotplug.c:1978`) | 先隔离、再迁移、校验整段为空 | `alloc_migration_target()`(`mm/migrate.c:2277`) |

## 2. 关键数据结构

### 2.1 迁移侧

`include/linux/migrate.h:10`–`11` 定义了两个回调类型:

```c
typedef struct folio *new_folio_t(struct folio *folio, unsigned long private);
typedef void free_folio_t(struct folio *folio, unsigned long private);
```

| 类型 | 作用 | 典型实现 |
| ---- | ---- | -------- |
| `new_folio_t` | 为源 folio 分配目标 folio,可自选 node/zone/order | `compaction_alloc()`、`alloc_migration_target()`、`alloc_misplaced_dst_folio()` |
| `free_folio_t` | 迁移失败时释放目标 folio;可为 `NULL`(直接 `folio_put()`) | `compaction_free()`(把页放回 `cc->freepages[order]`) |

> 早期叫 `get_new_page`/`put_new_page`;v7.3.9 中形参名为 `get_new_folio`/`put_new_folio`,类型名是 `new_folio_t`/`free_folio_t`,`put_new_folio_t` 已不存在。

`enum migrate_mode`(`include/linux/migrate_mode.h:11`)只有三个值:

| 值 | 语义 | 使用者 |
| -- | ---- | ------ |
| `MIGRATE_ASYNC` | 绝不阻塞:拿不到锁、页在回写、页非 uptodate 就放弃(`-EAGAIN`) | THP 失败后的 opportunistic 压缩、NUMA balancing |
| `MIGRATE_SYNC_LIGHT` | 允许阻塞,但不等 `->writepage` | `kcompactd`(`mm/compaction.c:3096`)、proactive compaction |
| `MIGRATE_SYNC` | 完全同步,等回写完成 | CMA、内存 offline、`mbind(2)`、`compact_memory` |

> `MIGRATE_SYNC_NO_COPY` 与 `MIGRATE_DEVICE` 是历史名字,v7.3.9 中已删除(`rg "MIGRATE_SYNC_NO_COPY|MIGRATE_DEVICE" mm/ include/` 无匹配)。

`enum migrate_reason`(`include/linux/migrate_mode.h:17`)共 12 项(`MR_COMPACTION`、`MR_MEMORY_HOTPLUG`、`MR_SYSCALL`、`MR_NUMA_MISPLACED`、`MR_CONTIG_RANGE`、`MR_LONGTERM_PIN` 等)。它通过 `folio_set_owner_migrate_reason()` 记在目标 folio 上,也决定重试策略——如 `migrate_pages_batch()` 里 `nosplit = (reason == MR_NUMA_MISPLACED)`(`mm/migrate.c:1861`)。

`struct movable_operations`(`include/linux/migrate.h:44`)服务不归 LRU 管的驱动页:`isolate_page`、`migrate_page`、`putback_page`;内核用 `page_has_movable_ops()` 识别后走 `migrate_movable_ops_page()`(`mm/migrate.c:237`)。

`struct migration_target_control`(`mm/internal.h:1272`)是 `alloc_migration_target()` 的参数包:`nid`(首选目标节点,`NUMA_NO_NODE` 表示沿用源页节点)、`nmask`(允许的节点掩码)、`gfp_mask`(分配目标页的掩码)、`reason`(迁移原因)。

`struct migrate_vma`(`include/linux/migrate.h:161`)承载设备迁移的 `vma`/`dst[]`/`src[]`/`start`/`end` 等字段,`src` 中每项是 `MIGRATE_PFN_*` 打包的 PFN;`migrate_vma_setup()`(`mm/migrate_device.c:750`)装填,`migrate_vma_finalize()`(`mm/migrate_device.c:1395`)恢复 CPU 页表。

### 2.2 压缩侧

`struct compact_control`(`mm/internal.h:856`)仅在 `CONFIG_COMPACTION || CONFIG_CMA` 下存在;CMA 的 `alloc_contig_frozen_range_noprof()` 也构造一个 `cc` 复用扫描器。

| 字段 | 含义 |
| ---- | ---- |
| `freepages[NR_PAGE_ORDERS]` / `migratepages` | **迁移目标**(按 order 分桶的被隔离空闲页)/ **迁移源**(已从 LRU 隔离、等待搬走),配 `nr_freepages`/`nr_migratepages` 计数 |
| `free_pfn` / `migrate_pfn` | 空闲扫描器从 zone 尾部前进的位置 / 迁移扫描器从 zone 头部前进的位置(同时是 `isolate_migratepages_block()` 的出参) |
| `fast_start_pfn` / `fast_search_fail` / `search_order` | 快速搜索失败后的线性扫描起点、失败次数、起始阶 |
| `zone` / `gfp_mask` / `alloc_flags` / `highest_zoneidx` | 本次压缩的 zone 与直接压缩者的分配上下文(后三者为 `const`) |
| `total_migrate_scanned` / `total_free_scanned` | 统计,最终计入 `compact_migrate_scanned`/`compact_free_scanned` |
| `order` / `migratetype` / `mode` | 目标阶(`-1` 表示"全局压缩",见 `is_via_compact_memory()`,`mm/compaction.c:52`)/ 迁移类型 / ASYNC·SYNC_LIGHT·SYNC |
| `ignore_skip_hint`、`no_set_skip_hint`、`ignore_block_suitable`、`finish_pageblock` | `PG_migrate_skip` 读写控制、block 合理性检查、要求扫完当前 pageblock |
| `direct_compaction` / `proactive_compaction` / `whole_zone` / `alloc_contig` / `contended` | 分配路径触发 / kcompactd 主动压缩 / 扫描整个 zone / `alloc_contig_range` 场景 / 锁竞争 |

扫描器的不变量写在结构体上方注释里:**迁移扫描器从 zone 头部往后走,空闲扫描器从 zone 尾部往前走,两者相遇(`compact_scanners_met()`)即结束**。

`struct capture_control`(`mm/internal.h:900`)挂在 `current->capture_control` 上,字段为 `zone`、`migratetype`、`order`、`page`;`compaction_capture()`(`mm/page_alloc.c:745`)在 free 路径填充 `capc->page`,`compact_zone()` 见其非空就返回 `COMPACT_SUCCESS`(`mm/compaction.c:2745`)。

`enum compact_priority`(`include/linux/compaction.h:11`)表示"直接压缩愿意付多大代价",数值越小优先级越高:`COMPACT_PRIO_SYNC_FULL`(0)< `COMPACT_PRIO_SYNC_LIGHT` < `COMPACT_PRIO_ASYNC`(初始值),分配路径每重试一轮降一档。`enum compact_result`(`include/linux/compaction.h:23`)分三类:

| 类别 | 值 |
| ---- | -- |
| 未启动 | `COMPACT_NOT_SUITABLE_ZONE`、`COMPACT_SKIPPED`、`COMPACT_DEFERRED` |
| 进行中 | `COMPACT_NO_SUITABLE_PAGE`、`COMPACT_CONTINUE` |
| 终止 | `COMPACT_COMPLETE`、`COMPACT_PARTIAL_SKIPPED`、`COMPACT_CONTENDED`、`COMPACT_SUCCESS`(已有合适页) |

`COMPACT_SUCCESS` 只表示"现在分配应该能成功",真正拿到页还要回到 `__alloc_pages_direct_compact()`(`mm/page_alloc.c:4182`)重试一次。

`struct zone` 的压缩字段在 `include/linux/mmzone.h:1131`–`1153`:

| 字段 | 含义 |
| ---- | ---- |
| `compact_cached_free_pfn` / `compact_cached_migrate_pfn[ASYNC_AND_SYNC]` | 两个扫描器的下次起点,迁移侧 ASYNC 与 SYNC 各一份 |
| `compact_considered` / `compact_defer_shift` | **延迟压缩**:失败一次 `defer_shift++`,之后跳过 `1 << defer_shift` 次(上限 `COMPACT_MAX_DEFER_SHIFT = 6`) |
| `compact_order_failed` / `compact_blockskip_flush` | 最近失败的最小 order / 提示 kswapd 清 `PG_migrate_skip` |

`struct pglist_data` 的压缩字段在 `include/linux/mmzone.h:1541`–`1545`:`kcompactd_max_order`、`kcompactd_highest_zoneidx`、`kcompactd_wait`、`kcompactd`、`proactive_compact_trigger`。

### 2.3 CMA 与页隔离侧

v7.3.9 的 CMA 支持多段不连续区间(multi-range),因此老的 `base_pfn`/`bitmap` 下沉到了 `struct cma_memrange`(`mm/cma.h:27`):

| 字段 | 含义 |
| ---- | ---- |
| `base_pfn` / `count` | 该段起始 PFN / 该段页数 |
| `early_pfn` / `bitmap` | 同一个 union:早期记录预留进度,初始化完成后指向分配位图;`dfs_bitmap` 是 `CONFIG_CMA_DEBUGFS` 下的导出描述 |

`struct cma`(`mm/cma.h:40`):

| 字段 | 含义 |
| ---- | ---- |
| `count` / `available_count` | 整个 area 的总页数 / 当前可用页数(受 `cma->lock` 保护) |
| `order_per_bit` | 位图中 1 bit 代表 `2^order_per_bit` 个页 |
| `lock` / `alloc_mutex` | `lock` 保护位图,`alloc_mutex` 串行化 `alloc_contig_frozen_range()` |
| `name[CMA_MAX_NAME]` | 区域名,出现在 debugfs/sysfs 路径中 |
| `nranges` / `ranges[CMA_MAX_RANGES]` | 子区间数组,`CMA_MAX_RANGES = 8`(`mm/cma.h:38`) |
| `flags` / `nid` | `CMA_RESERVE_PAGES_ON_ERROR`、`CMA_ZONES_VALID`、`CMA_ZONES_INVALID`、`CMA_ACTIVATED`;所属节点(可为 `NUMA_NO_NODE`);另有 `CONFIG_CMA_SYSFS` 下三个原子计数 |

全局数组 `struct cma cma_areas[MAX_CMA_AREAS]` 与 `unsigned int cma_area_count` 定义在 `mm/cma.c:38`–`39`,`MAX_CMA_AREAS` 来自 `CONFIG_CMA_AREAS`(`include/linux/cma.h:10`);早期的 `cma->bitmap_maxno` 字段已变成函数 `cma_bitmap_maxno(cma, cmr)`(`mm/cma.h:78`)。

`enum pb_isolate_mode`(`include/linux/page-isolation.h:50`)区分三种隔离目的:`PB_ISOLATE_MODE_MEM_OFFLINE`(跳过 `PageHWPoison()`/`PageOffline()` 页,**报告** unmovable 页)、`PB_ISOLATE_MODE_CMA_ALLOC`(把 CMA pageblock 视为可隔离,即使它当前是 unmovable 的)、`PB_ISOLATE_MODE_OTHER`(默认行为)。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    subgraph callers["迁移发起者"]
        A1["compaction<br/>compact_zone()"]
        A2["CMA<br/>cma_alloc()"]
        A3["hotplug<br/>offline_pages()"]
        A4["NUMA balancing<br/>migrate_misplaced_folio()"]
        A5["mbind(2) / migrate_pages(2)<br/>migrate_to_node()"]
    end
    A1 & A2 & A3 & A4 & A5 --> B["migrate_pages()<br/>mm/migrate.c:2180"]
    B --> C["migrate_pages_batch()<br/>mm/migrate.c:1842"]
    C --> D["migrate_folio_unmap()<br/>mm/migrate.c:1234"]
    D --> D1["try_to_migrate() → try_to_migrate_one()<br/>mm/rmap.c:2800 / 2473"]
    C --> E["migrate_folio_move()<br/>mm/migrate.c:1375"]
    E --> F["move_to_new_folio()<br/>mm/migrate.c:1126"]
    F --> G["migrate_folio()<br/>mm/migrate.c:928"]
    G --> H["__folio_migrate_mapping()<br/>mm/migrate.c:594"]
    E --> I["remove_migration_ptes()<br/>mm/migrate.c:478"]
```

### 3.2 迁移主链路

1. **分批与选模式**:`migrate_pages()`(`mm/migrate.c:2180`)先把 hugetlb 页交给 `migrate_hugetlbs()`(`mm/migrate.c:1650`),其余按 `NR_MAX_BATCHED_MIGRATION`(`HPAGE_PMD_NR`,无 THP 时 512,`mm/migrate.c:1623`)切块;ASYNC 走 `migrate_pages_batch()`,SYNC 先用 ASYNC 批量试一轮再对失败页逐个同步重试(`migrate_pages_sync()`,`mm/migrate.c:2103`)。
2. **两阶段**:`migrate_pages_batch()` 把一次迁移拆成"准备(分配 + 加锁 + 解映射)"与"搬移(复制 + 换 mapping + 换 PTE)"两步,中间统一 `try_to_unmap_flush()` 刷 TLB(`mm/migrate.c:2074`),从而在不加锁的情况下批量分配目标页。
3. **换 mapping 与回滚**:`move_to_new_folio()` 按页类型分派(无 mapping → `migrate_folio()`;有 `a_ops->migrate_folio` → 文件系统回调;否则 `fallback_migrate_folio()`)。`__folio_migrate_mapping()`(`mm/migrate.c:594`)在 xarray 锁或 swapcluster 锁下 `folio_ref_freeze()` 冻结引用计数,改写 `i_pages`/swapcache;随后 `remove_migration_ptes()` 用 `rmap_walk()` 换回普通 PTE。任何一步失败,`migrate_folio_undo_src()`(`mm/migrate.c:1194`)用 `remove_migration_ptes(src, src, 0)` 还原旧页 PTE。

### 3.3 迁移的 rmap 与页表侧

迁移不是"把 PTE 清掉",而是**把 PTE 换成一个特殊的 swap entry(migration entry)**,让缺页路径能识别并等待:`try_to_migrate()`(`mm/rmap.c:2800`)→ `try_to_migrate_one()`(`mm/rmap.c:2473`)遍历每个映射该 folio 的 VMA,按 PTE 是否可写、匿名页是否独占选择 `make_writable_migration_entry()`/`make_readable_exclusive_migration_entry()`/`make_readable_migration_entry()`(`mm/rmap.c:2740`–`2747`),并用 `make_migration_entry_young()`/`_dirty()`(`include/linux/swapops.h:201`、`:209`)保留 A/D 位。缺页路径调用 `migration_entry_wait()`(`mm/migrate.c:504`)等待;`remove_migration_ptes()`(`mm/migrate.c:478`)最后用 `rmap_walk()` 反查所有映射并重建 rmap。

v7.3.9 还引入了 `softleaf_t` 抽象(`include/linux/leafops.h`),把 swap/migration/hwpoison entry 统一成"软件定义的页表叶子项",`softleaf_is_migration_write()`(`include/linux/leafops.h:220`)等访问器正逐步替代直接操作 `swp_entry_t`。

三个必须处理的细节:**`PG_anon_exclusive`** 由 `try_to_migrate_one()` 用 `folio_try_share_anon_rmap_pte()` 竞争,失败则放弃迁移,成功则编码成 `SWP_MIGRATION_READ_EXCLUSIVE`;**回写**只在 `MIGRATE_SYNC` 下等待,其余模式返回 `-EBUSY`(`mm/migrate.c:1277`);**大 folio 部分映射**先由 `try_split_folio()`(`mm/migrate.c:1603`)拆开,LRU 隔离用 `isolate_folio_to_list()`(`include/linux/migrate.h:65`)。

### 3.4 压缩:`compact_zone()`

```mermaid
flowchart TD
    S1["__alloc_pages_direct_compact()<br/>mm/page_alloc.c:4182"] --> T["try_to_compact_pages()<br/>mm/compaction.c:2834"]
    T --> CZ["compact_zone()<br/>mm/compaction.c:2562"]
    CZ --> F{"compact_finished()"}
    F -->|COMPACT_CONTINUE| IM["isolate_migratepages()<br/>mm/compaction.c:2091"]
    IM --> IMB["isolate_migratepages_block()<br/>mm/compaction.c:855"]
    IMB --> MP["migrate_pages(cc->migratepages,<br/>compaction_alloc, compaction_free)"]
    MP --> CZ
    F -->|其他| OUT["返回 enum compact_result"]
    K["kcompactd()<br/>mm/compaction.c:3194"] --> KD["kcompactd_do_work()<br/>mm/compaction.c:3084"] --> CZ
    P["compact_node(proactive=true)<br/>mm/compaction.c:2922"] --> CZ
```

1. **是否值得压**:`compaction_suitable()`(`mm/compaction.c:2434`)先做水位线检查(order-0 水位线加 `compact_gap(order)`,`include/linux/compaction.h:68`),再对 costly order 检查 `fragmentation_index()`(`mm/vmstat.c:1156`)是否低于 `vm.extfrag_threshold`。
2. **延迟压缩**:`compaction_deferred()`(`mm/compaction.c:142`)按 `zone->compact_defer_shift` 跳过请求;失败时 `defer_compaction()`(`mm/compaction.c:127`)加一,成功时 `compaction_defer_reset()`(`mm/compaction.c:165`)归零。连续失败到 `COMPACT_MAX_DEFER_SHIFT` 后,`compaction_restarting()` 触发 `__reset_isolation_suitable()` 清掉 `PG_migrate_skip`。
3. **迁移与终止**:迁移用与普通迁移相同的 `migrate_pages()`,只是回调换成 `compaction_alloc`/`compaction_free`;`__compact_finished()`(`mm/compaction.c:2280`)依次判断扫描器相遇、proactive 模式的碎片分数、`free_area[order]` 是否有合适页、`cc->contended` 或致命信号。

**主动压缩**:`kcompactd()`(`mm/compaction.c:3194`)每 500ms(`HPAGE_FRAG_CHECK_INTERVAL_MSEC`,`mm/compaction.c:34`)醒来,`should_proactive_compact_node()`(`mm/compaction.c:2269`)把加权碎片分数 `fragmentation_score_node()`(`mm/compaction.c:2243`)与 `fragmentation_score_wmark()`(`mm/compaction.c:2260`,低水位 = `100 - vm.compaction_proactiveness`)比较,超过高水位就 `compact_node(pgdat, true)`(`mm/compaction.c:2922`);分数没降则把下次检查推迟 `COMPACT_MAX_DEFER_SHIFT` 倍。

### 3.5 CMA

1. **声明**:`cma_declare_contiguous_nid()`(`mm/cma.c:743`)/ `cma_declare_contiguous()`(static inline,`include/linux/cma.h:35`)从 memblock 预留一段内存,交给 `cma_init_reserved_mem()`(`mm/cma.c:273`)初始化 `struct cma`;单段放不下时用 `cma_declare_contiguous_multi()`(`mm/cma.c:536`)拆成多段。
2. **分配**:`cma_alloc()`(`mm/cma.c:953`)→ `cma_alloc_frozen()`(`mm/cma.c:928`)→ `__cma_alloc_frozen()`(`mm/cma.c:870`),逐 range 调 `cma_range_alloc()`(`mm/cma.c:790`)。
3. **腾位**:`alloc_contig_frozen_range_noprof()`(`mm/page_alloc.c:7381`)先 `start_isolate_page_range()` 隔离整段,`drain_all_pages()` 冲回 PCP 页,再 `__alloc_contig_migrate_range()`(`mm/page_alloc.c:7234`)循环"隔离 → 回收干净页 → `migrate_pages(MIGRATE_SYNC, MR_CONTIG_RANGE)`",最多 5 轮,然后 `replace_free_hugepage_folios()`,最后从伙伴系统摘走这段页。
4. **释放与遍历**:`cma_release()`(`mm/cma.c:1023`)先 `find_cma_memrange()` 找到所属 range,逐页 `page_ref_freeze(page, 1)` 确认无泄漏引用,再 `free_contig_frozen_range()` + `cma_clear_bitmap()`;`cma_for_each_area()`(`mm/cma.c:1064`)是 debugfs/sysfs 的通用遍历入口。

### 3.6 内存热插拔

```text
zone_pcp_disable() + lru_cache_disable()      /* 冻结 PCP 与 LRU 缓存 */
  └─ start_isolate_page_range(PB_ISOLATE_MODE_MEM_OFFLINE)
       └─ 循环 {
            scan_movable_pages()             /* 找到第一个 movable 页 */
            do_migrate_range(pfn, end_pfn)   /* 隔离 + migrate_pages() */
          } 直到 -ENOENT
            └─ dissolve_free_hugetlb_folios()
            └─ test_pages_isolated()         /* 确认整段都是空闲/隔离页 */
  └─ __offline_isolated_pages()              /* 从伙伴系统摘除 */
```

`do_migrate_range()`(`mm/memory_hotplug.c:1869`)对范围内每个 folio 先 `folio_try_get()`、处理 hwpoison 页、再 `isolate_folio_to_list()`,最后用 `MR_MEMORY_HOTPLUG` + `MIGRATE_SYNC` 调 `migrate_pages()`。

### 3.7 其他迁移入口

| 入口 | 位置 | 迁移模式 | 目标页回调 |
| ---- | ---- | -------- | ---------- |
| `mbind(2)` 带 `MPOL_MF_MOVE`/`MPOL_MF_MOVE_ALL` | `do_mbind()`(`mm/mempolicy.c:1495`)→ `migrate_pages()`(`mm/mempolicy.c:1623`) | `MIGRATE_SYNC` | `alloc_migration_target_by_mpol` |
| `migrate_pages(2)` 系统调用 | `kernel_migrate_pages()`(`mm/mempolicy.c:1869`)→ `migrate_to_node()`(`mm/mempolicy.c:1291`) | `MIGRATE_SYNC` | `alloc_migration_target`,`__GFP_THISNODE` |
| NUMA balancing | `migrate_misplaced_folio()`(`mm/migrate.c:2835`) | `MIGRATE_ASYNC` | `alloc_misplaced_dst_folio()`(`mm/migrate.c:2749`) |
| THP / khugepaged | `collapse_huge_page()`(`mm/khugepaged.c:1287`)原地 collapse,**不调用** `migrate_pages()` | — | — |
| 设备私有内存 | `migrate_vma_setup/pages/finalize()`(`mm/migrate_device.c:750`/`:1308`/`:1395`) | 自定义 | 驱动 |

> 注意:khugepaged 的 `collapse_huge_page()` 是把 512 个已映射的 4 KiB 页**原地**合并成 PMD 大页(`__collapse_huge_page_isolate()`,`mm/khugepaged.c:687`),并不走 `migrate_pages()`;真正用迁移的是 NUMA balancing(`migrate_misplaced_folio_prepare()`,`mm/migrate.c:2770`)。

## 4. 关键代码走读

### 4.1 `mm/migrate.c:2180(migrate_pages)`

```c
	rc_gather = migrate_hugetlbs(from, get_new_folio, put_new_folio,
				     mode, reason, &stats, &ret_folios);
	/* ... 按 NR_MAX_BATCHED_MIGRATION 切出 &folios ... */
	if (mode == MIGRATE_ASYNC)
		rc = migrate_pages_batch(&folios, get_new_folio, put_new_folio,
				private, mode, reason, &ret_folios,
				&split_folios, &stats, NR_MAX_MIGRATE_PAGES_RETRY);
	else
		rc = migrate_pages_sync(&folios, get_new_folio, put_new_folio,
				private, mode, reason, &ret_folios,
				&split_folios, &stats);
	if (rc < 0) { rc_gather = rc; goto out; }
	if (!list_empty(from))
		goto again;
```

1. **hugetlb 先分流**:大页用独立的 `unmap_and_move_hugetlb_folio()`(`mm/migrate.c:1492`),不能按 4 KiB 处理。
2. **模式分派**:ASYNC 只跑一遍批量;SYNC 走 `migrate_pages_sync()`——**先用 ASYNC 快速筛一遍**,把"轻松可迁移"的页搬走,剩下的逐个同步重试。大部分页其实不需要等回写。
3. **`split_folios` 二次机会**:大 folio 因目标分配失败被拆开后,用 `MIGRATE_ASYNC` 再试一次(`nr_pass = 1`),且**不计入失败统计**;没搬走的页通过 `ret_folios` 拼回 `from`,调用者负责 `putback_movable_pages()`。
4. **收尾**:`PGMIGRATE_SUCCESS`/`PGMIGRATE_FAIL`/`THP_MIGRATION_*` 在这里累加,就是 `/proc/vmstat` 里的 `pgmigrate_*`。

### 4.2 `mm/migrate.c:1842(migrate_pages_batch)`

```c
	list_for_each_entry_safe(folio, tmp, from, lru) {
		if (folio_ref_count(folio) == 1) {   /* 已被释放,直接销账 */
			list_del(&folio->lru);
			stats->nr_succeeded += nr_pages;
			continue;
		}
		dst = get_new_folio(folio, private);
		if (!dst) { /* -ENOMEM:能拆的拆,否则记账退出 */ }
		dst->private = folio;               /* 记住源页 */
		list_add_tail(&dst->lru, &new_folios);
		list_move_tail(&folio->lru, &pending_folios);
	}
	/* 阶段一:加锁 + 解映射 */
	list_for_each_entry_safe(dst, tmp, &new_folios, lru) {
		folio = dst->private;
		rc = migrate_folio_unmap(folio, dst, mode, ret_folios);
		switch (rc) {
		case -EAGAIN: retry++; break;
		case 0: list_move_tail(&folio->lru, &unmap_folios); break;
		default: migrate_folio_free_dst(dst, put_new_folio, private);
			 nr_failed++; stats->nr_failed_pages += nr_pages;
		}
	}
move:
	try_to_unmap_flush();                    /* 统一刷 TLB */
```

1. **`folio_ref_count == 1` 快路径**:说明该页在我们拿到隔离引用后被别人释放,直接销账并计入成功——否则会误报失败。
2. **`-EAGAIN` 是"可重试"**:`retry++` 让它留在 `pending_folios` 下一轮再来;其他错误码(`-EBUSY` 等)是永久失败,进 `ret_folios`。这是 `migrate_pages()` 返回值语义的基础。
3. **两阶段的意义**:阶段一只做"加锁 + 解映射",不复制数据;阶段二在 `try_to_unmap_flush()` 之后才搬(`migrate_folios_move()`,`mm/migrate.c:1739`)。所有 migration entry 先一次性建好,TLB 只刷一次(注释原文 "Flush TLBs for all unmapped folios")。

### 4.3 `mm/migrate.c:1234(migrate_folio_unmap)` → `mm/migrate.c:1126(move_to_new_folio)`

```c
	if (!folio_trylock(src)) {
		if (mode == MIGRATE_ASYNC)
			goto out;
		if (current->flags & PF_MEMALLOC)
			goto out;
		if (mode == MIGRATE_SYNC_LIGHT && !folio_test_uptodate(src))
			goto out;
		folio_lock(src);
	}
	locked = true;
	if (folio_test_writeback(src)) {
		switch (mode) {
		case MIGRATE_SYNC:
			break;
		default:
			rc = -EBUSY;
			goto out;
		}
		folio_wait_writeback(src);
	}
	if (folio_test_anon(src) && !folio_test_ksm(src))
		anon_vma = folio_get_anon_vma(src);
	/* ... */
	if (!src->mapping) {
		if (folio_test_private(src)) { try_to_free_buffers(src); goto out; }
	} else if (folio_mapped(src)) {
		try_to_migrate(src, mode == MIGRATE_ASYNC ? TTU_BATCH_FLUSH : 0);
		old_folio_state |= FOLIO_WAS_MAPPED;
	}
	if (!folio_mapped(src)) {
		__migrate_folio_record(dst, old_folio_state, anon_vma);
		return 0;
	}
```

1. **锁策略按模式分级**:ASYNC 拿不到锁就走;`PF_MEMALLOC`(直接回收/压缩上下文)即使同步模式也不能 `folio_lock()` 睡眠——注释详细描述了 readahead 把多个页合并进一个 bio 时可能自死锁的场景;`MIGRATE_SYNC_LIGHT` 只愿等"瞬时锁",所以额外检查 `folio_test_uptodate()`。
2. **回写**:只有 `MIGRATE_SYNC` 会 `folio_wait_writeback()`,其他模式直接 `-EBUSY`。这就是 NUMA balancing 不迁移脏页的原因(`migrate_misplaced_folio_prepare()` 里的 `folio_test_dirty()` 检查)。
3. **`folio_get_anon_vma()`**:解映射后 `src->mapcount` 归零,anon_vma 可能被并发释放;提前取一个引用,保证 `remove_migration_ptes()` 还能找到 anon_vma 链。三种"无需解映射"的特例中,`src->mapping == NULL` 且无 private、`page_has_movable_ops()` 的驱动页直接记录状态返回 0;孤儿页带 private 则先 `try_to_free_buffers()` 释放私有元数据后 `goto out`,以 `-EAGAIN` 可重试返回。
4. **`__migrate_folio_record()`** 把 `anon_vma` 指针与 `FOLIO_WAS_MAPPED`/`FOLIO_WAS_MLOCKED` 打包进 `dst->migrate_info`(`mm/migrate.c:1172`–`1174`),阶段二取出来决定是否 `remove_migration_ptes()` 和 `lru_add_drain()`。

阶段二由 `migrate_folio_move()`(`mm/migrate.c:1375`)调 `move_to_new_folio()`(`mm/migrate.c:1126`):

```c
	struct address_space *mapping = folio_mapping(src);
	int rc = -EAGAIN;

	if (!mapping)
		rc = migrate_folio(mapping, dst, src, mode);
	else if (mapping_inaccessible(mapping))
		rc = -EOPNOTSUPP;
	else if (mapping->a_ops->migrate_folio)
		rc = mapping->a_ops->migrate_folio(mapping, dst, src, mode);
	else
		rc = fallback_migrate_folio(mapping, dst, src, mode);

	if (!rc && !folio_test_anon(src))
		src->mapping = NULL;
	return rc;
```

1. **分派顺序**:`!mapping` → `migrate_folio()`;`mapping_inaccessible()` → `-EOPNOTSUPP`;有 `a_ops->migrate_folio` → 文件系统回调(ext4、shmem、swapcache 都提供);否则 `fallback_migrate_folio()` 用 writeout 兜底。`src->mapping = NULL` 只对非匿名页。
2. **`migrate_folio()` 只有两件事**:断言回写已完成,然后调 `__migrate_folio()`(`mm/migrate.c:890`)做 `folio_mc_copy()`、`__folio_migrate_mapping()` 与 `folio_migrate_flags()`。
3. **`__folio_migrate_mapping()`(`mm/migrate.c:594`)的核心是 `folio_ref_freeze(folio, expected_count)`**:期望引用数必须是"1(调用者)+ mapping 引用 + private 引用",冻结后才能原子改写 xarray/swapcache,再 `folio_ref_add(newfolio, nr)` 加新页 cache 引用、`folio_ref_unfreeze(folio, expected_count - nr)` 撤旧页引用;跨 zone 时还要搬 `NR_FILE_PAGES`、`NR_SHMEM`、`NR_FILE_DIRTY` 等计数。

### 4.4 `mm/compaction.c:2562(compact_zone)`

```c
	while ((ret = compact_finished(cc)) == COMPACT_CONTINUE) {
		cc->finish_pageblock = false;
		if (pageblock_start_pfn(last_migrated_pfn) ==
		    pageblock_start_pfn(iteration_start_pfn))
			cc->finish_pageblock = true;
rescan:
		switch (isolate_migratepages(cc)) {
		case ISOLATE_ABORT:
			ret = COMPACT_CONTENDED;
			putback_movable_pages(&cc->migratepages);
			cc->nr_migratepages = 0;
			goto out;
		case ISOLATE_NONE:  goto check_drain;
		case ISOLATE_SUCCESS: update_cached = false;
		}
		err = migrate_pages(&cc->migratepages, compaction_alloc,
				compaction_free, (unsigned long)cc, cc->mode,
				MR_COMPACTION, &nr_succeeded);
		cc->nr_migratepages = 0;
		if (capc && capc->page) { ret = COMPACT_SUCCESS; break; }
check_drain:
		if (cc->order > 0 && last_migrated_pfn &&
		    last_migrated_pfn < block_start_pfn(cc->migrate_pfn, cc->order)) {
			lru_add_drain_cpu_zone(cc->zone);
			last_migrated_pfn = 0;
		}
	}
```

1. **`cc->order == -1` 是"全局压缩"**:`is_via_compact_memory()`(`mm/compaction.c:52`)识别 `/proc/sys/vm/compact_memory`、`nodeN/compact` 与 `compaction_proactiveness` 三种来源,它们跳过"是否值得"检查。
2. **`finish_pageblock` 解决活锁**:若本轮迁移的页与上一轮在同一 pageblock,说明上次失败是"瞬时"的,这次把整块扫完再走;否则 `fast_find_migrateblock()` 可能反复回到同一块。
3. **`ISOLATE_ABORT` 表示锁竞争或致命信号**,直接 `COMPACT_CONTENDED`,并把已隔离的页 `putback_movable_pages()` 放回 LRU。
4. **`migrate_pages()` 的返回值只用来判断是否继续**:`-ENOMEM` 且扫描器没相遇才 abort,其他错误走 `rescan` 或继续下一块。
5. **`check_drain` 段是性能关键**:迁移掉的页先落到 per-CPU 的 `lru_add` 缓存里,不排空就无法合并成高阶块,`compact_finished()` 就看不到成果;退出前 `release_free_list()` 把没用完的 `cc->freepages[]` 还回伙伴系统,并**只向后(高 PFN)更新** `compact_cached_free_pfn`。

### 4.5 `mm/compaction.c:855(isolate_migratepages_block)`

```c
	cc->migrate_pfn = low_pfn;

	while (unlikely(too_many_isolated(cc))) {
		if (cc->nr_migratepages || cc->mode == MIGRATE_ASYNC)
			return -EAGAIN;
		reclaim_throttle(pgdat, VMSCAN_THROTTLE_ISOLATED);
		if (fatal_signal_pending(current))
			return -EINTR;
	}
	for (; low_pfn < end_pfn; low_pfn++) {
		if (!(low_pfn % COMPACT_CLUSTER_MAX)) {
			if (locked) { lruvec_unlock_irqrestore(locked, flags); locked = NULL; }
			cond_resched();
		}
		page = pfn_to_page(low_pfn);
		if (!valid_page && (pageblock_aligned(low_pfn) ||
				    low_pfn == cc->zone->zone_start_pfn)) {
			if (!isolation_suitable(cc, page)) {
				low_pfn = end_pfn; folio = NULL;
				goto isolate_abort;
			}
			valid_page = page;
		}
		if (PageHuge(page) && !cc->alloc_contig)
			goto isolate_fail;      /* 普通压缩跳过整张大页 */
		/* ... 后续:LRU 隔离、加入 cc->migratepages ... */
	}
```

1. **`cc->migrate_pfn = low_pfn` 既是入参也是出参**:调用者 `isolate_migratepages()` 用它记录"扫到哪了",下次从这里继续。
2. **`too_many_isolated()`**(`mm/compaction.c:780`)把 `NR_ISOLATED_ANON + NR_ISOLATED_FILE` 与活跃/非活跃 LRU 总量比较,超过一半就节流(`reclaim_throttle`)。ASYNC 直接放弃;持 `__GFP_FS` 的调用者会把分母右移 3 位放宽限制,防止 ABBA 死锁。
3. **pageblock 级 skip 与 hugetlb**:只在块首 PFN 检查 `isolation_suitable()`(读 `PG_migrate_skip`),整块跳过时把 `low_pfn` 推到 `end_pfn`;普通压缩跳过整张大页,只有 `cc->alloc_contig` 才调 `isolate_or_dissolve_huge_folio()`。

### 4.6 `mm/cma.c:790(cma_range_alloc)` 与 `mm/cma.c:953(cma_alloc)`

```c
	for (start = 0; ; start = bitmap_no + mask + 1) {
		spin_lock_irq(&cma->lock);
		if (count > cma->available_count) { spin_unlock_irq(&cma->lock); break; }
		bitmap_no = bitmap_find_next_zero_area_off(cmr->bitmap, bitmap_maxno,
				start, bitmap_count, mask, offset);
		if (bitmap_no >= bitmap_maxno) { spin_unlock_irq(&cma->lock); break; }
		pfn = cmr->base_pfn + (bitmap_no << cma->order_per_bit);
		page = pfn_to_page(pfn);
		if (!page_range_contiguous(page, count)) { spin_unlock_irq(&cma->lock); continue; }
		bitmap_set(cmr->bitmap, bitmap_no, bitmap_count);
		cma->available_count -= count;
		spin_unlock_irq(&cma->lock);          /* 先占位,再放锁做迁移 */

		mutex_lock(&cma->alloc_mutex);
		ret = alloc_contig_frozen_range(pfn, pfn + count, ACR_FLAGS_CMA, gfp);
		mutex_unlock(&cma->alloc_mutex);
		if (!ret) break;
		cma_clear_bitmap(cma, cmr, pfn, count);
		if (ret != -EBUSY) break;
	}
```

1. **`cma_alloc()` 只是薄壳**:工作在 `__cma_alloc_frozen()`(`mm/cma.c:870`),它按 range 逐个尝试,`-EBUSY` 且没拿到页就换下一个 range;返回的是**冻结引用计数**的页,`cma_alloc()` 再 `set_pages_refcounted()` 解冻。
2. **位图粒度是 `order_per_bit`**:1 bit 可能代表 2^n 个页,`cma_bitmap_pages_to_bits()` 负责 page→bit 换算,`cma_bitmap_aligned_mask()`/`_offset()` 处理对齐;`order_per_bit` 越大位图越省,但内部碎片越大。
3. **先置位再分配**:`bitmap_set()` 在 `cma->lock` 内完成,之后立刻放锁,让并发 `cma_alloc()` 看到这段已被占用;`alloc_contig_frozen_range()` 可能耗时很久(要迁移),不能持自旋锁调用。`page_range_contiguous()` 检查则排除多 range 下"位图连续但物理不连续"的假象;失败回滚时只有 `-EBUSY` 才继续找下一段。

### 4.7 `mm/memory_hotplug.c:1978(offline_pages)` 与 `mm/memory_hotplug.c:1869(do_migrate_range)`

```c
	zone_pcp_disable(zone);
	lru_cache_disable();
	ret = start_isolate_page_range(start_pfn, end_pfn,
				       PB_ISOLATE_MODE_MEM_OFFLINE);
	if (ret) { reason = "failure to isolate range"; goto failed_removal_pcplists_disabled; }
	do {
		pfn = start_pfn;
		do {
			if (signal_pending(current)) { ret = -EINTR; reason = "signal backoff";
							goto failed_removal_isolated; }
			cond_resched();
			ret = scan_movable_pages(pfn, end_pfn, &pfn);
			if (!ret)
				do_migrate_range(pfn, end_pfn);
		} while (!ret);
		if (ret != -ENOENT) { reason = "unmovable page"; goto failed_removal_isolated; }
		ret = dissolve_free_hugetlb_folios(start_pfn, end_pfn);
		if (ret) { reason = "failure to dissolve huge pages"; goto failed_removal_isolated; }
		ret = test_pages_isolated(start_pfn, end_pfn, PB_ISOLATE_MODE_MEM_OFFLINE);
	} while (ret);
failed_removal_isolated:
	undo_isolate_page_range(start_pfn, end_pfn);
```

`do_migrate_range()` 里构造 `migration_target_control` 并调用迁移,目标节点优先选别的在线节点:

```c
		mtc.nid = folio_nid(list_first_entry(&source, struct folio, lru));
		node_clear(mtc.nid, nmask);          /* 优先别的节点 */
		if (nodes_empty(nmask))
			node_set(mtc.nid, nmask);    /* 只有一个节点时才留在本节点 */
		ret = migrate_pages(&source, alloc_migration_target, NULL,
			(unsigned long)&mtc, MIGRATE_SYNC, MR_MEMORY_HOTPLUG, NULL);
```

1. **先冻结 PCP 与 LRU 缓存再隔离**:`zone_pcp_disable()` + `lru_cache_disable()` 保证隔离之后不会再有页通过 per-CPU 缓存溜进已隔离的 pageblock。
2. **循环直到 `test_pages_isolated()` 通过**:`scan_movable_pages()` 返回 `-ENOENT` 才算"没有 movable 页",其他错误码意味着遇到 unmovable 页、整个 offline 失败;并发分配可能不断往范围内塞页,所以要反复迁移 + 校验(`mm/page_isolation.c:636`)。
3. **目标节点策略与回滚**:`node_clear(mtc.nid, nmask)` 优先把页搬走,只有 `nodes_empty(nmask)`(系统里就这一个节点)才允许留在本节点;失败路径 `undo_isolate_page_range()` 并发 `MEM_CANCEL_OFFLINE` 通知,最后 `lru_cache_enable()` + `zone_pcp_enable()`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 类型/默认值 | 作用 |
| ---- | ---- | ----------- | ---- |
| `CONFIG_MIGRATION` | `mm/Kconfig:684` | bool,`depends on MMU` | 迁移核心;被 `COMPACTION`、`CMA`、`MEMORY_HOTREMOVE` 选中 |
| `CONFIG_COMPACTION` | `mm/Kconfig:642` | bool,`default y`,`select MIGRATION` | 启用压缩;关闭后 `try_to_compact_pages()` 等变空实现 |
| `CONFIG_COMPACT_UNEVICTABLE_DEFAULT` | `mm/Kconfig:657` | int,`default 1`(RT 为 0) | `vm.compact_unevictable_allowed` 初值 |
| `CONFIG_CMA` | `mm/Kconfig:1056` | bool,`select MIGRATION`、`select MEMORY_ISOLATION` | 启用 CMA |
| `CONFIG_CMA_AREAS` | `mm/Kconfig:1084` | int,`default 20 if NUMA`,否则 8 | `MAX_CMA_AREAS`,即 `cma_areas[]` 数组大小 |
| `CONFIG_CMA_DEBUGFS`、`CMA_SYSFS` | `mm/Kconfig:1071`、`:1077` | bool | 提供 `/sys/kernel/debug/cma/`、`/sys/kernel/mm/cma/` |
| `CONFIG_MEMORY_HOTPLUG`、`MEMORY_HOTREMOVE`、`MEMORY_ISOLATION` | `mm/Kconfig:514`、`:582`、`:500` | menuconfig / bool | 热插拔 / 允许 offline 移除 / 提供 `MIGRATE_ISOLATE` |
| `CONFIG_DEVICE_MIGRATION` | `mm/Kconfig:688` | `def_bool MIGRATION && ZONE_DEVICE` | 设备私有页迁移 |

### 5.2 运行期开关与观测点

| 路径 | 权限/默认值 | 说明 | 代码位置 |
| ---- | ----------- | ---- | -------- |
| `/proc/sys/vm/compact_memory` | 0200 | 写 1 触发全节点同步压缩 | `sysctl_compaction_handler()`,`mm/compaction.c:3005` |
| `/proc/sys/vm/compaction_proactiveness` | 0644,默认 20,0–100 | proactive compaction 的激进程度;0 表示关闭 | `mm/compaction.c:2975` |
| `/proc/sys/vm/extfrag_threshold` | 0644,默认 500,0–1000 | `fragmentation_index` ≤ 该值时才对 costly order 压缩 | `mm/compaction.c:2434` |
| `/proc/sys/vm/compact_unevictable_allowed`、`/sys/devices/system/node/nodeN/compact` | 0644 / 0200 | 是否扫描 unevictable LRU / 对单个节点做全 zone 压缩 | `mm/compaction.c:3315`、`compact_store()`(`mm/compaction.c:3024`) |
| `/sys/kernel/debug/extfrag/{unusable_index,extfrag_index}`、`/sys/kernel/debug/cma/<name>/*` | 0444/0200 | 各 order 的不可用比例与碎片指数 / CMA 区域信息与手工分配释放 | `mm/vmstat.c:2436`、`mm/cma_debug.c:162` |
| `/sys/kernel/mm/cma/<name>/*` | 0444 | CMA 成功/失败/释放页数统计 | `Documentation/ABI/testing/sysfs-kernel-mm-cma` |
| `/proc/buddyinfo`、`/proc/pagetypeinfo` | 0444/0400 | 各 order 空闲块数 / 按迁移类型分列 | `mm/vmstat.c:2312`–`2313` |
| `/proc/vmstat` 中 `pgmigrate_*`、`compact_*`、`compact_daemon_*`、`cma_alloc_*` | 0444 | 迁移与压缩累计计数 | `mm/vmstat.c:1379` |

> `pgmigrate_*` 与 `compact_*` 定义在 `include/linux/vm_event_item.h:60`–`68`。

## 6. 与其他模块的交互

```mermaid
flowchart LR
    BUDDY["伙伴系统<br/>mm/page_alloc.c"] -->|"直接压缩"| COMP["压缩<br/>mm/compaction.c"]
    COMP -->|"migrate_pages()"| MIG["迁移核心<br/>mm/migrate.c"]
    COMP -->|"compaction_alloc()"| ISO["页隔离<br/>mm/page_isolation.c"]
    CMA["CMA<br/>mm/cma.c"] -->|"alloc_contig_frozen_range()"| ISO
    CMA -->|"migrate_pages(MR_CONTIG_RANGE)"| MIG
    HP["热插拔<br/>mm/memory_hotplug.c"] -->|"start_isolate_page_range()"| ISO
    HP -->|"do_migrate_range()"| MIG
    NUMA["NUMA balancing"] -->|"migrate_misplaced_folio()"| MIG
    THP["THP/khugepaged"] -->|"NUMA hinting fault"| NUMA
    MIG -->|"try_to_migrate()"| RMAP["rmap<br/>mm/rmap.c"]
    MIG -->|"释放旧页"| BUDDY
```

| 交互方向 | 具体接口 | 说明 |
| -------- | -------- | ---- |
| 伙伴系统 → 压缩 | `__alloc_pages_direct_compact()`(`mm/page_alloc.c:4182`)→ `try_to_compact_pages()` | 高阶分配失败且 `compact_result` 允许时触发;`COMPACT_SUCCESS` 后立即重试分配 |
| 压缩/热插拔 → 页隔离 | `start_isolate_page_range()`、`undo_isolate_page_range()`、`test_pages_isolated()` | 把 pageblock 标成 `MIGRATE_ISOLATE`,阻止伙伴系统继续分配 |
| 迁移 → rmap | `try_to_migrate()`(`mm/rmap.c:2800`)、`remove_migration_ptes()`(`mm/migrate.c:478`) | 前者建 migration entry,后者用 `rmap_walk()` 换回普通 PTE |
| 回收 → 迁移 | `NR_ISOLATED_ANON`/`NR_ISOLATED_FILE`、`reclaim_throttle(VMSCAN_THROTTLE_ISOLATED)` | `too_many_isolated()` 用这两项节流,避免压缩与回收同时隔离过多页 |
| NUMA balancing / GUP → 迁移 | `migrate_misplaced_folio()`、`FOLL_NOFAULT`(`include/linux/mm_types.h:1901`) | 前者在 `change_huge_pmd()`(`mm/huge_memory.c:2389`)与 `do_numa_page()`(`mm/memory.c:6353`)中触发;后者遇到 migration entry 可直接返回 `-EFAULT` |

与现有文档的关系:

- [12-mm-buddy.md](./12-mm-buddy.md):压缩的最终产出就是伙伴系统里的高阶空闲块;`MIGRATE_ISOLATE`/`MIGRATE_CMA` 也是伙伴系统的迁移类型。
- [36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md):`try_to_migrate()`/`remove_migration_ptes()` 建立在 rmap 之上;`too_many_isolated()` 与 `NR_ISOLATED_*` 把压缩和回收耦合在一起。
- [41-mm-thp.md](./41-mm-thp.md)、[44-mm-numa.md](./44-mm-numa.md):THP 分配失败触发直接压缩(collapse 与迁移是两条路径);NUMA balancing 的页迁移是 `migrate_pages()` 的高频用户。
- [46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md)、[48-mm-gup.md](./48-mm-gup.md):`offline_pages()` 的完整上下文(memory block、notifier 链);GUP 与 migration entry 的交互。
- [11-mm-page-table.md](./11-mm-page-table.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md):migration entry 如何被缺页路径识别,迁移中 `mm_struct`/VMA 与页缓存侧的配合。

## 7. 参考资料

- `Documentation/admin-guide/mm/cma_debugfs.rst` — CMA debugfs 接口
- `Documentation/admin-guide/mm/memory-hotplug.rst` 与 `Documentation/core-api/memory-hotplug.rst` — 内存热插拔与 offline 流程
- `Documentation/admin-guide/mm/numa_memory_policy.rst`、`Documentation/admin-guide/mm/numaperf.rst` — `mbind(2)`/`migrate_pages(2)` 与 `MPOL_MF_MOVE`、NUMA balancing 自动迁移
- `Documentation/admin-guide/mm/transhuge.rst`、`Documentation/admin-guide/mm/concepts.rst` — THP 与 `compact_stall` 计数、内存管理概念
- `Documentation/admin-guide/sysctl/vm.rst` — `compact_memory`、`compaction_proactiveness`、`extfrag_threshold`
- `Documentation/ABI/testing/sysfs-kernel-mm-cma` — `/sys/kernel/mm/cma/` 接口
- 相关文档:[12-mm-buddy.md](./12-mm-buddy.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[41-mm-thp.md](./41-mm-thp.md)、[46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md)
