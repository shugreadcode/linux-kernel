# 37 LRU 与页面回收:从水位线到 shrinker

> **对应源码**:`mm/vmscan.c`、`mm/folio.c`、`mm/workingset.c`、`mm/shrinker.c`、`mm/list_lru.c`、`mm/vmpressure.c`、`include/linux/mmzone.h`
> **内核版本**:v7.3.9

> **注**:v7.3.9 源码树中已不存在 `mm/swap.c`(`mm/Makefile:53` 只编译 `folio.o`)。原先位于 `mm/swap.c` 的 LRU 批处理/激活代码(`folio_add_lru`、`folio_mark_accessed`、`lru_add_drain` 等)现位于 `mm/folio.c`,本文按实际路径引用。

## 1. 概述

页面回收(page reclaim)是伙伴系统之上的"内存补给线":当 zone 空闲页低于水位线或 memcg 超限时,`mm/vmscan.c` 把**可回收页**——干净的页缓存(file LRU)与可换出的匿名页(anon LRU,经 swap)——从 LRU 上摘下释放,并经 shrinker 回收 slab。回收有两条主路径:**kswapd** 后台回收(`wakeup_kswapd()` 唤醒,以 high 水位为目标)和 **direct reclaim**(直接回收,由分配慢路径 `__alloc_pages_slowpath()` 同步调用,失败即走向 OOM)。页的冷热由 LRU 维护:v7.3.9 中经典 active/inactive LRU 与 MGLRU(multi-gen LRU,多代 LRU,`CONFIG_LRU_GEN`)并存。

| 文件 | 职责 |
| ---- | ---- |
| `mm/vmscan.c` | 回收主逻辑:`scan_control`、kswapd、direct reclaim、经典 LRU(`shrink_lruvec`)与 MGLRU(`lru_gen_shrink_node`)、`shrink_folio_list`、节流、`node_reclaim` |
| `mm/folio.c`(原 `mm/swap.c`) | 页进入/离开 LRU 的批处理:`folio_add_lru`、`folio_mark_accessed`、`folio_activate`、`lru_add_drain` |
| `mm/workingset.c` | 驱逐时种 shadow entry,refault 时判定是否激活;shadow node 经 `list_lru` + shrinker 回收 |
| `mm/shrinker.c` | shrinker 注册/注销、`shrink_slab()`/`do_shrink_slab()`、memcg 感知 shrinker 的位图与 `nr_deferred` |
| `mm/vmpressure.c` | 以 scanned/reclaimed 比率衡量压力并通知 socket 分配器(v2)/eventfd(v1) |
| `include/linux/mmzone.h` | `enum lru_list`、`struct lruvec`、`struct lru_gen_folio`、`struct pglist_data` 相关字段 |

## 2. 关键数据结构

### 2.1 五条 LRU 链表:`enum lru_list`(`include/linux/mmzone.h:389`)

| 常量 | 值 | 含义 | 典型页 |
| ---- | -- | ---- | ------ |
| `LRU_INACTIVE_ANON` | 0 | 非活跃匿名 | 新缺页的匿名页、shmem/tmpfs 页(`PG_swapbacked`) |
| `LRU_ACTIVE_ANON` | 1 | 活跃匿名 | 被再次访问过的匿名页 |
| `LRU_INACTIVE_FILE` | 2 | 非活跃文件 | 新读入的页缓存 |
| `LRU_ACTIVE_FILE` | 3 | 活跃文件 | 被再次访问过的页缓存 |
| `LRU_UNEVICTABLE` | 4 | 不可回收 | mlocked 页等(`PG_unevictable`),不参与 aging |

- 下标由 `LRU_BASE`=0、`LRU_ACTIVE`=1、`LRU_FILE`=2 拼出(`include/linux/mmzone.h:385-387`),`folio_lru_list()`(`include/linux/mm_inline.h:82`)按 `PG_unevictable`/`PG_swapbacked`/`PG_active` 选链表。
- `for_each_evictable_lru`(`include/linux/mmzone.h:408`)只遍历 0..3;统计项 `NR_INACTIVE_ANON`..`NR_UNEVICTABLE`(`include/linux/mmzone.h:237-242`)与下标一一对应。

### 2.2 `struct lruvec`(`include/linux/mmzone.h:768`):每个 (memcg, node) 一套 LRU

| 字段 | 含义 |
| ---- | ---- |
| `lists[NR_LRU_LISTS]` | 5 条经典 LRU 链表头;MGLRU 启用后 evictable 页改挂 `lrugen.folios[][][]`,这里只剩 `LRU_UNEVICTABLE` |
| `lru_lock` | 保护 `lists` 与 `lrugen` 链表,封装为 `lruvec_lock_irq()`/`lruvec_unlock()`(`include/linux/memcontrol.h:1500`/`1531`) |
| `cost[ANON_AND_FILE]`、`cost_lock` | `struct lru_cost`(`include/linux/mmzone.h:762`):anon/file 回收成本的衰减平均,`prepare_scan_control()` 更新 |
| `refaults[ANON_AND_FILE]` | 上轮的 `WORKINGSET_ACTIVATE_*` 快照(`snapshot_refaults()`,`mm/vmscan.c:6533`),供 `prepare_scan_control()` 比较 |
| `flags` | `LRUVEC_CGROUP_CONGESTED`/`LRUVEC_NODE_CONGESTED`(`enum lruvec_flags`,`include/linux/mmzone.h:424`):脏页拥塞标记 |
| `lrugen` / `mm_state` | `struct lru_gen_folio`(`CONFIG_LRU_GEN`,见 2.3)/ `struct lru_gen_mm_state`(`CONFIG_LRU_GEN_WALKS_MMU`,mm 遍历状态) |

根 memcg 的 lruvec 内嵌于 `pgdat->__lruvec`(`include/linux/mmzone.h:1594`),其他 memcg 经 `mem_cgroup_lruvec()`/`folio_lruvec()`(`include/linux/memcontrol.h:706`/`747`)查找。

### 2.3 `struct lru_gen_folio`(`include/linux/mmzone.h:565`):MGLRU 的世代

MGLRU 把 evictable 页分成若干"代",`max_seq`/`min_seq` 单调递增,形成 `[MIN_NR_GENS, MAX_NR_GENS]`(2..4,`include/linux/mmzone.h:471-472`)的滑动窗口。`folio->flags` 的 `LRU_GEN_MASK` 位段存"代下标 + 1",不在 LRU 上时为 0(`folio_lru_gen()` 返回 -1,`include/linux/mm_inline.h:158`);`LRU_REFS_MASK` 记录经文件描述符访问的次数(`folio_lru_refs()`,`include/linux/mm_inline.h:145`),tier 最多 `MAX_NR_TIERS`=4(`include/linux/mmzone.h:494`)。

| 字段 | 含义 |
| ---- | ---- |
| `max_seq` | 最年轻代序号,aging(`inc_max_seq()`)推进;anon/file 共享 |
| `min_seq[ANON_AND_FILE]` | 最老代序号,eviction(`inc_min_seq()`)推进;anon/file 独立,最多相差 `MAX_NR_GENS-MIN_NR_GENS-1` |
| `folios[MAX_NR_GENS][ANON_AND_FILE][MAX_NR_ZONES]` | 多代 LRU 链表,驱逐时**惰性排序**(`sort_folio()`) |
| `avg_refaulted`/`avg_total`、`protected`/`evicted`/`refaulted` | 按 type×tier(hist)的指数移动平均与原始计数,`get_tier_idx()`/`get_type_to_scan()` 用 `positive_ctrl_err()` 比较后选扫描对象 |
| `enabled` | 是否处于 MGLRU 模式;`lru_gen_change_state()`(`mm/vmscan.c:5375`)在 `lruvec_lock` 下逐个翻转 |
| `gen`、`seg`、`list` | 所属 memcg 在 per-node `memcg_lru`(`include/linux/mmzone.h:681`)中的代、段与链表节点 |

新页落在哪一代由 `lru_gen_folio_seq()`(`include/linux/mm_inline.h:221`)决定:`PG_active` 页进最年轻两代,未进 swapcache 的匿名页与待回收的脏/写回页进 `MIN_NR_GENS`,其余按 `PG_workingset`/`PG_referenced` 决定。

### 2.4 `struct scan_control`(`mm/vmscan.c:76`):一次回收会话的参数

| 字段 | 含义 |
| ---- | ---- |
| `nr_to_reclaim` | 目标页数(direct reclaim 为 `SWAP_CLUSTER_MAX`=32,`include/linux/swap.h:213`;kswapd 按 zone high 水位累加) |
| `gfp_mask`、`order`、`priority`、`reclaim_idx` | `current_gfp_context()` 后的掩码(决定 `may_enter_fs()`,`mm/vmscan.c:1040`);分配阶;扫描深度(每轮 `size >> priority`,`DEF_PRIORITY`=12);最高可扫描 zone |
| `nodemask`、`target_mem_cgroup` | 允许的 node;非 NULL 表示 memcg 回收(`cgroup_reclaim()`,`mm/vmscan.c:213`) |
| `may_writepage`、`may_unmap`、`may_swap` | 允许写回、解映射、换出;来自 `zone_reclaim_mode`、boost、memcg 限制 |
| `may_deactivate`、`force_deactivate`、`skipped_deactivate` | 是否允许 active 页降到 inactive(`DEACTIVATE_ANON`/`DEACTIVATE_FILE`) |
| `cache_trim_mode`、`file_is_tiny`、`no_cache_trim_mode`、`cache_trim_mode_failed` | "先修掉多余 inactive 文件页"模式与"文件页过少"保护 |
| `proactive`、`proactive_swappiness` | 用户态主动回收(`memory.reclaim`),可用 `SWAPPINESS_ANON_ONLY`(`mm/internal.h:82`) |
| `reclaim_state` | 内嵌的 `struct reclaim_state`(`include/linux/swap.h:146`):`reclaimed` 记录 slab 等 LRU 外回收页(`mm_account_reclaimed_pages()`,`include/linux/swap.h:163`),`flush_reclaim_state()`(`mm/vmscan.c:289`)只在全局回收时并入;`CONFIG_LRU_GEN` 下还含 per-thread `mm_walk`(`set_mm_walk()`,`mm/vmscan.c:3870`) |
| `nr_scanned`、`nr_reclaimed`、`nr.{dirty,congested,writeback,immediate,taken}` | 累计扫描/回收页数;脏/拥塞/写回统计,决定拥塞标记与节流 |
| `memcg_low_reclaim`/`memcg_low_skipped`/`memcg_full_walk` | `memory.low` 软保护的两次遍历与 memcg 树完整遍历 |

### 2.5 `struct shrinker`(`include/linux/shrinker.h:82`)与 `struct shrink_control`(`:34`)

| 字段 | 含义 |
| ---- | ---- |
| `count_objects`/`scan_objects` | 回调:返回可释放对象数(无则 `SHRINK_EMPTY`)/扫描释放,返回释放数或 `SHRINK_STOP` |
| `batch` / `seeks` | 单次扫描批量(0 = 默认 `SHRINK_BATCH`=128,`mm/shrinker.c:376`)/ 重建一个对象的寻道数(默认 2;0 表示无需 IO) |
| `flags` | `SHRINKER_NUMA_AWARE`、`SHRINKER_MEMCG_AWARE`、`SHRINKER_NONSLAB`;内部 `SHRINKER_REGISTERED`/`SHRINKER_ALLOCATED` |
| `id`、`nr_deferred` | 在 `shrinker_idr` 中的 id;非 memcg 感知 shrinker 的 per-node 延迟计数 |

`struct shrink_control` 传给回调:`gfp_mask`、`nid`、`nr_to_scan`(调用前重置)、`nr_scanned`(被调方更新)、`memcg`。

### 2.6 `struct list_lru` 家族(`include/linux/list_lru.h`)与 `shadow_nodes`

- `struct list_lru_one`(`:31`,链表 + `nr_items` + `lock`)是最小单元,`list_lru_node`(`:45`)每 node 一个,`list_lru`(`:51`)在 memcg 感知时经 `xarray` 索引 `list_lru_memcg`(`:39`)。
- `mm/workingset.c:622` 的 `struct list_lru shadow_nodes`:只含 shadow entry 的 xarray node;`workingset_init()`(`mm/workingset.c:792`)以 `shrinker_alloc(SHRINKER_NUMA_AWARE | SHRINKER_MEMCG_AWARE, "mm-shadow")` 注册,`seeks = 0`。

### 2.7 `struct vmpressure`(`include/linux/vmpressure.h:13`)

`scanned`/`reclaimed`(v2 in-kernel 累加器)、`CONFIG_MEMCG_V1` 下的 `tree_scanned`/`tree_reclaimed` 与 `events`(`struct vmpressure_event`,`mm/memcontrol-v1.c:1523`)、`work`;等级 `enum vmpressure_levels`(`:36`):`LOW`/`MEDIUM`/`CRITICAL`;每 memcg 一个实例。

## 3. 核心流程

### 3.1 总览

```text
zone 低于 low 水位 → wakeup_kswapd() → kswapd() → balance_pgdat() → kswapd_shrink_node() ─┐
__alloc_pages_slowpath() → __alloc_pages_direct_reclaim() → try_to_free_pages()          ├→ shrink_node() :6256
memcg 超限(try_charge) → try_to_free_mem_cgroup_pages() ──┘→ do_try_to_free_pages()     │        │
                                                    └→ shrink_zones() ──────────────────┘        ▼
   root reclaim + MGLRU:lru_gen_shrink_node() → shrink_one()/shrink_many() → try_to_shrink_lruvec() → evict_folios()
   其余:shrink_node_memcgs() → 每个 lruvec:shrink_lruvec() + shrink_slab()
       shrink_lruvec():经典 → get_scan_count() → shrink_list() → shrink_inactive_list() → isolate_lru_folios()
                        memcg + MGLRU → lru_gen_shrink_lruvec() → evict_folios() → scan_folios() → isolate_folio()
```

### 3.2 页进入 LRU 与冷热调整

```text
filemap_add_folio() / 缺页 / swapin → folio_add_lru()  mm/folio.c:494
  └─ folio_batch_add_and_move(folio, lru_add) :237(入 per-CPU folio_batch,批满时 folio_batch_move_lru() :178)
       └─ lru_add() :138:!folio_evictable() → 置 PG_unevictable;否则 lruvec_add_folio() include/linux/mm_inline.h:347
            ├─ lru_gen_add_folio() :255(MGLRU:按 lru_gen_folio_seq() 选代)或
            └─ 经典:update_lru_size() + list_add(&lruvec->lists[lru])
lru_add_drain() / lru_add_drain_all()       mm/folio.c:739 / 898(回收前先排空批)
mark_page_accessed() → folio_mark_accessed()  mm/folio-compat.c:32 → mm/folio.c:449
  ├─ MGLRU:lru_gen_inc_refs()(只动 flags 位)
  └─ 经典:未 referenced → 置 PG_referenced;referenced 且 inactive → folio_activate() :321 → lru_activate() :295
```

- 新页先落在 inactive(经典)或最老一代(MGLRU),被访问两次才晋升。`lru_deactivate_file()`(`mm/folio.c:558`)、`lru_deactivate()`(`:599`)、`lru_lazyfree()`(`:615`)与 `lru_add` 共用 per-CPU 批,所以各回收函数进入前都先 `lru_add_drain()`。
- unevictable:`lru_add()` 发现 `!folio_evictable()`(被 mlock)时置 `PG_unevictable`,挂到 `LRU_UNEVICTABLE`;`check_move_unevictable_folios()`(`mm/vmscan.c:8092`)在 munlock 后救回;`shrink_folio_list()` 遇到则 `goto activate_locked`。

### 3.3 水位线与唤醒 kswapd

```text
get_page_from_freelist()  mm/page_alloc.c:3829 → zone_watermark_fast()/__zone_watermark_ok()(:3712/:3627)失败
  └─ wakeup_kswapd()  mm/vmscan.c:7590:记录 kswapd_order/kswapd_highest_zoneidx;hopeless 或 pgdat_balanced() 且未 boost
       则不唤醒(可改唤醒 kcompactd);否则 wake_up_interruptible(&pgdat->kswapd_wait)
kswapd()  mm/vmscan.c:7509(kswapd)  [PF_MEMALLOC | PF_KSWAPD]:循环 kswapd_try_to_sleep() :7412 ↔ balance_pgdat() :7174
  ├─ prepare_kswapd_sleep() :7062:唤醒 pfmemalloc_wait 上的进程;hopeless 或 pgdat_balanced() 才可睡
  └─ 被唤醒后:balance_pgdat() :7174
       ├─ 统计 zone->watermark_boost(boosted 回收不写回、不换出)
       ├─ 每轮:pgdat_balanced() → 退出;kswapd_age_node() aging;memcg1_soft_limit_reclaim();
       │        kswapd_shrink_node() :7101(nr_to_reclaim = Σ max(high_wmark, SWAP_CLUSTER_MAX);shrink_node();
       │        回收到 compact_gap 后 sc.order 降为 0);priority 递减到 1,零回收则 kswapd_failures++
       └─ 结束:snapshot_refaults()、回退 watermark_boost、wakeup_kcompactd()
```

- `pgdat_balanced()`(`mm/vmscan.c:6980`)自底向上检查每个 managed zone 是否满足 `high_wmark`(开 `NUMA_BALANCING_MEMORY_TIERING` 时用 `promo_wmark`),任一满足即平衡;它既是 `prepare_kswapd_sleep()` 的睡眠条件,也是 `wakeup_kswapd()` 的"不必唤醒"条件。
- hopeless:`balance_pgdat()` 零回收则 `kswapd_failures++`,达 `MAX_RECLAIM_RETRIES` 后 `kswapd_test_hopeless()` 为真,kswapd 不再被唤醒,由 direct reclaim 兜底;`shrink_node()` 有进展且节点平衡时清零。

### 3.4 direct reclaim

```text
__alloc_pages_slowpath()  mm/page_alloc.c:4811:ALLOC_KSWAPD → wake_all_kswapds() :4526
  └─ __alloc_pages_direct_reclaim() :4492 → __perform_reclaim() :4464(fs_reclaim_acquire + memalloc_noreclaim_save)
       └─ try_to_free_pages()  mm/vmscan.c:6786(try_to_free_pages)  [nr_to_reclaim = SWAP_CLUSTER_MAX, priority = DEF_PRIORITY, may_* = 1]
            ├─ throttle_direct_reclaim() :6706(pfmemalloc 储备不足时在 pfmemalloc_wait 上等 kswapd)
            ├─ set_task_reclaim_state() :273
            └─ do_try_to_free_pages() :6564
                 └─ shrink_zones() :6441(每个 pgdat 一次;compaction_ready() 则跳过)
                      ├─ memcg1_soft_limit_reclaim();shrink_node() :6256
                      └─ consider_reclaim_throttle() :6403(priority==1 且零进展 → NOPROGRESS 节流)
  └─ should_reclaim_retry() :4664(no_progress_loops ≤ MAX_RECLAIM_RETRIES)
```

- `reclaim_throttle()`(`mm/vmscan.c:511`)是统一节流点:`VMSCAN_THROTTLE_WRITEBACK`(HZ/10)、`ISOLATED`(HZ/50)、`CONGESTED`/`NOPROGRESS`(1 tick,`skip_throttle_noprogress()` 允许时);非 kswapd 的 `PF_KTHREAD`/`PF_USER_WORKER` 只 `cond_resched()` 不睡。
- `memalloc_retry_wait()`(`include/linux/sched/mm.h:287`)是其他子系统分配重试循环用的等待助手(`fs/xfs/xfs_buf.c:211` 等),`mm/` 内无调用者;分配慢路径用 `should_reclaim_retry()` + `no_progress_loops` 控制重试,放弃后交给 OOM(见 [39-mm-oom.md](./39-mm-oom.md))。

### 3.5 经典 LRU:从 `shrink_node` 到释放

```text
shrink_node()  mm/vmscan.c:6256
  ├─ MGLRU 且 root reclaim → lru_gen_shrink_node() 并返回
  ├─ prepare_scan_control() :2280:更新 lruvec->cost[];refaults 变化或 inactive_is_low() → may_deactivate;
  │     inactive 文件页充足 → cache_trim_mode;文件页 + 空闲页 ≤ Σhigh_wmark → file_is_tiny
  ├─ shrink_node_memcgs() :6177(遍历 memcg 树,处理 memory.min/low)
  │    └─ 每个 lruvec:shrink_lruvec() :5986(get_scan_count() :2550 → 按 SWAP_CLUSTER_MAX 逐轮 shrink_list() :2212)
  │         │    active → shrink_active_list() :2065;inactive → shrink_inactive_list() :1983:
  │         │      too_many_isolated() 则 throttle(ISOLATED);lruvec_lock_irq → isolate_lru_folios() :1679 → 解锁
  │         │      → shrink_folio_list() :1058 → move_folios_to_lru() :1866
  │         └─ shrink_slab() :6239 → vmpressure()
  ├─ flush_reclaim_state() :289(并入 slab 回收成果)
  ├─ kswapd:全部写回 → PGDAT_WRITEBACK,nr.immediate → throttle(WRITEBACK);脏且拥塞 → LRUVEC_*_CONGESTED
  └─ should_continue_reclaim() :6125(高阶分配为 compaction 预留 compact_gap)
```

### 3.6 MGLRU:`lru_gen_shrink_node` / `lru_gen_shrink_lruvec`

```text
shrink_node() [root reclaim] :6262 → lru_gen_shrink_node() :5246(!may_writepage || !may_unmap 则返回;set_mm_walk())
  └─ shrink_one() :5108(memcg 关闭)或 shrink_many() :5155(按 memcg_lru 的 bin/段轮转) → try_to_shrink_lruvec() :5063
       ├─ get_nr_to_scan() :4997(evictable >> priority,经 memory.min/low 缩放)
       ├─ should_run_aging() :4980(最老代已空或只剩 MIN_NR_GENS)→ try_to_inc_max_seq() :4073
       │    ├─ iterate_mm_list() :3082 → walk_mm() :3835 → walk_pud/pmd_range → walk_pte_range() :3541
       │    │    test_and_clear_young → folio_update_gen() :3272(提升到最年轻代)
       │    └─ inc_max_seq() :4008(min_seq 必要时先推进;max_seq+1)
       └─ evict_folios() :4886:lruvec_lock_irq;try_to_inc_min_seq();isolate_folios() :4852
            (get_type_to_scan() :4831 / get_tier_idx() :4811 → scan_folios() :4736 → sort_folio() :4663 提升或保护,
             否则 isolate_folio() :4712);解锁 → shrink_folio_list() → move_folios_to_lru();evicted/refaulted 记账
memcg 回收(非 root):shrink_lruvec() :5998 → lru_gen_shrink_lruvec() :5225 → try_to_shrink_lruvec()
kswapd aging:kswapd_age_node() :6923 → lru_gen_age_node() :4212(所有代都比 lru_gen_min_ttl 年轻 → out_of_memory())
```

- `sort_folio()` 是"惰性排序":已被页表访问提升到更新代的页直接 `list_move` 到新代链表;tier 高于阈值的页 `folio_inc_gen()` 保护一代;zone 高于 `reclaim_idx` 的页也提升一代;三者都不是才被 `isolate_folio()` 隔离。
- `walk_pte_range()` 清 Accessed 位后把 young 页按 `MIN_LRU_BATCH`(`include/linux/mmzone.h:543`)批量记入 `walk->nr_pages`;无硬件 Accessed 位(`should_walk_mmu()` 为假)时改用 `lru_gen_look_around()`。

### 3.7 shrinker:回收 slab 与其他对象缓存

```text
shrink_node_memcgs() / shrink_one() / drop_slab()
  └─ shrink_slab(gfp, nid, memcg, priority)  mm/shrinker.c:626
       ├─ 非 root memcg:shrink_slab_memcg() :478(遍历 memcg 的 shrinker 位图,idr_find + shrinker_try_get)
       └─ root:RCU 遍历 shrinker_list,shrinker_try_get() 后放开 RCU → do_shrink_slab() :378
            ├─ count_objects() → freeable(0/SHRINK_EMPTY 直接返回);nr = xchg_nr_deferred()(取回欠账并清零)
            ├─ delta = (freeable >> priority) * 4 / seeks(seeks==0 则 freeable/2)
            ├─ total_scan = min((nr >> priority) + delta, 2 * freeable);按 batch 循环 scan_objects(),SHRINK_STOP 退出
            └─ next_deferred = clamp(nr + delta - scanned, 0, 2*freeable),写回 nr_deferred
注册/注销:shrinker_alloc() :690 → shrinker_register() :751;shrinker_free() :782(RCU 释放)
```

- `total_scan` 把"历史欠账"(`nr_deferred`)与"本轮配额"(`delta`)相加并限制在两倍 `freeable` 内,避免一次把缓存扫穿;`seeks` 越大扫描越少。
- `set_shrinker_priority()` 在 v7.3.9 中已不存在(`rg` 无匹配)。也没有独立的 `shadow_node_shrink()`:shadow node 回收是 `count_shadow_nodes()`(`mm/workingset.c:651`)/`scan_shadow_nodes()`(`:778`)这对回调,后者经 `list_lru_shrink_walk_irq()` 驱动 `shadow_lru_isolate()`(`:709`)删除空 node。

### 3.8 workingset:refault 判定与防抖

```text
驱逐:shrink_folio_list() → __remove_mapping()  mm/vmscan.c:683 → workingset_eviction()  mm/workingset.c:392
  ├─ MGLRU:lru_gen_eviction() :235(token = min_seq<<LRU_REFS_WIDTH | refs-1;lrugen->evicted++)
  └─ 经典:eviction = nonresident_age >> bucket_order;pack_shadow(memcgid, pgdat, eviction, workingset)
  → shadow 存入 i_pages / swap cache,替换被驱逐的 folio
重缺页:filemap_add_folio() mm/filemap.c:954 / swapin mm/swap_state.c:504 → workingset_refault() mm/workingset.c:548
  ├─ MGLRU:lru_gen_refault() :292(lru_gen_test_recent():|max_seq - token| < MAX_NR_GENS)
  └─ workingset_test_recent() :430:refault_distance = (refault - eviction) & EVICTION_MASK;
       workingset_size = NR_ACTIVE_FILE(+INACTIVE_FILE 若 anon;有 swap 时再计 anon);return refault_distance <= workingset_size
  ├─ recent → folio_set_active();WORKINGSET_ACTIVATE_*++;原为 workingset 则 folio_set_workingset();否则留在 inactive
回收侧反馈:snapshot_refaults() mm/vmscan.c:6533 把 WORKINGSET_ACTIVATE_* 存入 lruvec->refaults[]
  → prepare_scan_control() :2280 发现 refaults 变化 → 允许 DEACTIVATE_ANON/FILE,把陈旧 active 页挤下去
```

- refault distance:从驱逐到重缺页之间消耗的 LRU 空间;若比活跃工作集还小,说明这页"本该留在内存",直接放回 active。

### 3.9 vmpressure、node_reclaim 与 memcg 回收

- `vmpressure()`(`mm/vmpressure.c:109`)只处理两种组合:cgroup v2 + `tree=false` 累计 `scanned/reclaimed`,超过 `vmpressure_win`(512 页)后按 `vmpressure_calc_level()` 的等级 `mem_cgroup_set_socket_pressure()`;cgroup v1 + `tree=true` 交给 `vmpressure_v1_account_tree()`(`mm/memcontrol-v1.c:1611`)驱动 `memory.pressure_level` 的 eventfd(`struct vmpressure_event`,`:1523`),`vmpressure_prio()`(`:1652`)在低优先级时直接上报 critical。
- `node_reclaim()`(`mm/vmscan.c:7895`,`CONFIG_NUMA`)在 `vm.zone_reclaim_mode != 0` 且本地 node 未映射文件页或 slab 超过 `min_unmapped_pages`/`min_slab_pages` 时,以 `NODE_RECLAIM_PRIORITY`=4 调 `shrink_node()`。
- memcg 超限:`try_charge()`(`mm/memcontrol.c`)调 `try_to_free_mem_cgroup_pages()`(`mm/vmscan.c:6872`),复用 `do_try_to_free_pages()`,只是 `target_mem_cgroup` 非 NULL 并按 `MEMCG_RECLAIM_MAY_SWAP`/`PROACTIVE` 设 `may_swap`/`proactive`。v7.3.9 没有名为 `mem_cgroup_reclaim()` 的函数:soft limit 走 `mem_cgroup_shrink_node()`(`:6832`),`memory.reclaim` 走 `user_proactive_reclaim()`(`:7977`)。详见 [40-mm-memcg.md](./40-mm-memcg.md)。

## 4. 关键代码走读

### 4.1 `mm/vmscan.c:6256(shrink_node)`:节点级回收的骨架

```c
static void shrink_node(pg_data_t *pgdat, struct scan_control *sc)
{
	/* ... */
	if ((lru_gen_enabled() || lru_gen_switching()) && root_reclaim(sc)) {
		/* ... memset(&sc->nr, 0, sizeof(sc->nr)); ... */
		lru_gen_shrink_node(pgdat, sc);
		if (!lru_gen_switching())
			return;
	}
	target_lruvec = mem_cgroup_lruvec(sc->target_mem_cgroup, pgdat);

again:
	memset(&sc->nr, 0, sizeof(sc->nr));
	nr_reclaimed = sc->nr_reclaimed;
	nr_scanned = sc->nr_scanned;

	prepare_scan_control(pgdat, sc);
	shrink_node_memcgs(pgdat, sc);
	flush_reclaim_state(sc);
	nr_node_reclaimed = sc->nr_reclaimed - nr_reclaimed;

	if (!sc->proactive)
		vmpressure(sc->gfp_mask, sc->order, sc->target_mem_cgroup, true,
			   sc->nr_scanned - nr_scanned, nr_node_reclaimed);
	/* ... 拥塞标记与 reclaim_throttle() ... */
	if (should_continue_reclaim(pgdat, nr_node_reclaimed, sc))
		goto again;
	/* ... */
}
```

- 第一个 `if`:MGLRU 开启(或正在切换)且是全局回收时走 `lru_gen_shrink_node()`;切换中两种链表都有页,之后还要再走一遍经典路径。`again` 与 `should_continue_reclaim()`:高阶分配处于 reclaim/compaction 模式时,若上轮有进展、分配仍不能成功且 inactive 链表大于 `compact_gap(order)`,就再扫一轮为 compaction 凑空间。
- `flush_reclaim_state()` 把 shrinker 记在 `reclaim_state->reclaimed` 的 slab 页数并入 `sc->nr_reclaimed`,只在 `root_reclaim()` 时进行(memcg 回收下无法归属 cgroup)。
- `vmpressure(..., tree=true, ...)` 按整个 cgroup 子树上报(v1 事件);尾部有进展则 `kswapd_try_clear_hopeless()`,无进展且 `cache_trim_mode` 则置 `cache_trim_mode_failed`,`balance_pgdat()` 据此重启一轮。

### 4.2 `mm/vmscan.c:2550(get_scan_count)`:anon 与 file 的扫描配额

```c
	if (swappiness == SWAPPINESS_ANON_ONLY) {     /* 主动 anon-only 回收 */
		/* ... */
		scan_balance = SCAN_ANON;
		goto out;
	}
	if (!sc->may_swap || !can_reclaim_anon_pages(memcg, pgdat->node_id, sc)) {
		scan_balance = SCAN_FILE;              /* 无 swap 且不能 demote */
		goto out;
	}
	/* ... cgroup_reclaim(sc) && !swappiness → SCAN_FILE ... */
	if (!sc->priority && swappiness) {
		scan_balance = SCAN_EQUAL;             /* 接近 OOM:等量扫 */
		goto out;
	}
	/* ... sc->file_is_tiny → SCAN_ANON ... */
	if (sc->cache_trim_mode) {
		scan_balance = SCAN_FILE;
		goto out;
	}
	scan_balance = SCAN_FRACT;
	calculate_pressure_balance(sc, swappiness, fraction, &denominator);
out:
	for_each_evictable_lru(lru) {
		lruvec_size = lruvec_lru_size(lruvec, lru, sc->reclaim_idx);
		scan = apply_proportional_protection(memcg, sc, lruvec_size);
		scan >>= sc->priority;
		/* ... switch (scan_balance):SCAN_FRACT 按 fraction[] 比例;SCAN_FILE/SCAN_ANON 把另一侧清零 ... */
		nr[lru] = scan;
	}
```

- 决策顺序即优先级:主动 anon-only 回收 → 无 swap 且不能 demote 只扫 file → memcg 回收且 swappiness=0 只扫 file → `priority==0`(接近 OOM)等量 → 文件页太少强制扫 anon → inactive 文件页充足只扫 file → 否则按比例。
- `calculate_pressure_balance()`(`mm/vmscan.c:2444`)按 swappiness 与两侧成本(`sc->anon_cost`/`file_cost`)算 `fraction[]`:成本越高的一侧扫描越少,但每侧至少三分之一的压力。
- 每条链表的基数是 `lruvec_lru_size()` 按 `reclaim_idx` 截断后的大小右移 `priority`;`apply_proportional_protection()`(`mm/vmscan.c:2481`)按 `memory.min`/`low` 等比例缩小,至少保留 `SWAP_CLUSTER_MAX`。

### 4.3 `mm/vmscan.c:1679(isolate_lru_folios)`:在 `lru_lock` 下批量摘页

```c
	while (scan < nr_to_scan && !list_empty(src)) {
		struct list_head *move_to = src;
		struct folio *folio;
		folio = lru_to_folio(src);
		nr_pages = folio_nr_pages(folio);
		total_scan += nr_pages;
		if (max_nr_skipped < SWAP_CLUSTER_MAX_SKIPPED &&
		    (folio_zonenum(folio) > sc->reclaim_idx)) {
			nr_skipped[folio_zonenum(folio)] += nr_pages;
			move_to = &folios_skipped;
			max_nr_skipped++;
			goto move;
		}
		scan += nr_pages;
		if (!folio_test_lru(folio))
			goto move;
		if (!sc->may_unmap && folio_mapped(folio))
			goto move;
		if (unlikely(!folio_try_get(folio)))
			goto move;
		if (!folio_test_clear_lru(folio)) {
			/* Another thread is already isolating this folio */
			folio_put(folio);
			goto move;
		}
		nr_taken += nr_pages;
		move_to = dst;
move:
		list_move(&folio->lru, move_to);
	}
```

- `lru_to_folio(src)` 取 `src->prev`,从 LRU 最老端开始;zone 高于 `reclaim_idx` 的页挪到临时 `folios_skipped`,循环结束再 `list_splice()` 回链表**头部**以免反复跳过;`SWAP_CLUSTER_MAX_SKIPPED` 限制跳过数量。
- 真正隔离的判定是 `folio_test_clear_lru()`:清 `PG_lru`,是与 migration/compaction 竞争的唯一仲裁点;失败则 `folio_put()` 放回;隔离页带一个引用,稍后在 `move_folios_to_lru()` 里 `folio_put_testzero()`,无人引用则直接释放。
- `update_lru_sizes()`(`mm/vmscan.c:1644`)修正 per-zone 计数;调用方更新 `NR_ISOLATED_*`,`too_many_isolated()`(`mm/vmscan.c:1822`)以 `isolated > inactive` 判定并发隔离过多。

### 4.4 `mm/vmscan.c:1058(shrink_folio_list)`:单页回收的完整判定

```c
		if (folio_test_writeback(folio)) {
			/* Case 1:kswapd 且节点已标 PGDAT_WRITEBACK → 计入 immediate 并激活 */
			if (current_is_kswapd() && folio_test_reclaim(folio) &&
			    test_bit(PGDAT_WRITEBACK, &pgdat->flags)) {
				stat->nr_immediate += nr_pages;
				goto activate_locked;
			} else if (writeback_throttling_sane(sc) || /* Case 2:打 PG_reclaim */
				   !folio_test_reclaim(folio) ||
				   !may_enter_fs(folio, sc->gfp_mask) || (mapping && /* ... */)) {
				folio_set_reclaim(folio);
				stat->nr_writeback += nr_pages;
				goto activate_locked;
			} else {        /* Case 3:legacy memcg 回收原地等待写回 */
				folio_unlock(folio);
				folio_wait_writeback(folio);
				list_add_tail(&folio->lru, folio_list);
				continue;
			}
		}
		if (!ignore_references)
			references = folio_check_references(folio, sc);
		switch (references) {
		case FOLIOREF_ACTIVATE:
			goto activate_locked;
		case FOLIOREF_KEEP:
			stat->nr_ref_keep += nr_pages;
			goto keep_locked;
		case FOLIOREF_RECLAIM:
			; /* try to reclaim the folio below */
		}
```

- 写回中的页:kswapd 遇到已标 `PG_reclaim` 且节点有 `PGDAT_WRITEBACK`,记 `nr_immediate` 并激活,由 `shrink_node()` 末尾统一节流;一般情况打 `PG_reclaim` 激活,写回结束后优先回收;只有 `writeback_throttling_sane()` 为真(legacy memcg 回收)才原地等写回,以免 OOM。
- `folio_check_references()`(`mm/vmscan.c:868`):`folio_referenced()`(`mm/rmap.c:1087`)查 Accessed 位与 `PG_referenced`;两次引用 `FOLIOREF_ACTIVATE`,一次 `FOLIOREF_KEEP`,无引用 `FOLIOREF_RECLAIM`;MGLRU 下改为 `lru_gen_set_refs()`。
- 后续(省略):`can_demote()` 时先 `demote_folio_list()`;匿名页 `folio_alloc_swap()` 占 swap 槽;`try_to_unmap()`(`mm/rmap.c:2451`)失败则激活;pinned 页不能回收。
- 脏页:文件页脏则置 `PG_reclaim` 交给 flusher;匿名/shmem 页在 `may_writepage && may_enter_fs` 下调 `pageout()`(`mm/vmscan.c:621`,只写 shmem/swapcache)。最后 `__remove_mapping()`(`mm/vmscan.c:683`)以 `folio_ref_freeze()` 冻结引用为 `1 + nr_pages`,成功则种下 shadow 并从页缓存/swap cache 删除,调用方 `free_unref_folios()` 释放;`activate_locked` 则 `folio_set_active()`。

### 4.5 `mm/vmscan.c:6564(do_try_to_free_pages)`:direct reclaim 的主循环

```c
retry:
	if (!cgroup_reclaim(sc))
		__count_zid_vm_events(ALLOCSTALL, sc->reclaim_idx, 1);

	do {
		if (!sc->proactive)
			vmpressure_prio(sc->gfp_mask, sc->target_mem_cgroup,
					sc->priority);
		sc->nr_scanned = 0;
		shrink_zones(zonelist, sc);

		if (sc->nr_reclaimed >= sc->nr_to_reclaim)
			break;
		if (sc->compaction_ready)
			break;
	} while (--sc->priority >= 0);
	/* ... 对每个 pgdat:snapshot_refaults();memcg 回收清 LRUVEC_CGROUP_CONGESTED ... */
	if (sc->nr_reclaimed)
		return sc->nr_reclaimed;
	/* Aborted reclaim to try compaction? don't OOM, then */
	if (sc->compaction_ready)
		return 1;
	/* ... */
	if (!sc->memcg_full_walk) {
		sc->priority = initial_priority;
		sc->memcg_full_walk = 1;
		goto retry;
	}
	/* ... force_deactivate 重试、memcg_low_reclaim 重试 ... */
	return 0;
```

- `do ... while (--sc->priority >= 0)`:从 `DEF_PRIORITY`=12 开始每轮扫描量翻倍,直到回收到 `nr_to_reclaim`、可 compaction 或优先级耗尽。返回 0 可能走向 OOM,所以放弃前有三次 `goto retry`:`memcg_full_walk`(并发回收者共享 memcg 迭代器,单线程可能没看够 cgroup)、`force_deactivate`(此前跳过了 active 链表)、`memcg_low_reclaim`(此前因 `memory.low` 跳过了受保护 cgroup)。
- `sc->compaction_ready` 时返回 1 而非 0,让 `__alloc_pages_slowpath()` 继续 compaction 而不是 OOM。`ALLOCSTALL` 与 `vmpressure_prio()` 分别是 `/proc/vmstat` `allocstall_*` 与 v1 critical 事件的来源。

### 4.6 `mm/workingset.c:548(workingset_refault)`:refault 时激活与否

```c
void workingset_refault(struct folio *folio, void *shadow)
{
	/* ... */
	if (lru_gen_enabled()) {
		lru_gen_refault(folio, shadow);
		return;
	}
	/* ... */
	nr = folio_nr_pages(folio);
	memcg = get_mem_cgroup_from_folio(folio);
	lruvec = mem_cgroup_lruvec(memcg, folio_pgdat(folio));
	mod_lruvec_state(lruvec, WORKINGSET_REFAULT_BASE + file, nr);

	if (!workingset_test_recent(shadow, file, &workingset, true))
		goto out;

	folio_set_active(folio);
	workingset_age_nonresident(lruvec, nr);
	mod_lruvec_state(lruvec, WORKINGSET_ACTIVATE_BASE + file, nr);

	/* Folio was active prior to eviction */
	if (workingset) {
		folio_set_workingset(folio);
		mod_lruvec_state(lruvec, WORKINGSET_RESTORE_BASE + file, nr);
	}
out:
	mem_cgroup_put(memcg);
}
```

- 计数落在**现在拥有该页的 memcg**,但"是否最近"由 `workingset_test_recent()` 用 shadow 记录的**驱逐时的 memcg/lruvec** 判定,因为冷热顺序在那里决定。
- `workingset_test_recent()`(`mm/workingset.c:430`)核心:`refault_distance = (refault - eviction) & EVICTION_MASK`,与 `workingset_size`(`NR_ACTIVE_FILE`,anon 页再加 `NR_INACTIVE_FILE`,有 swap 时再加 anon 链表)比较。
- 激活效果:`folio_set_active()` 使 `lru_add()` 把它直接挂到 active 链表;`WORKINGSET_ACTIVATE_*` 的增长被下一轮 `prepare_scan_control()` 看见,打开 `DEACTIVATE_*` 把陈旧 active 页降级——这就是"防抖"闭环。MGLRU 下 `lru_gen_refault()`(`mm/workingset.c:292`)以 `|max_seq - token| < MAX_NR_GENS` 判断并累加 `refaulted[]`,影响 `get_tier_idx()`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_SWAP` | `mm/Kconfig:12` | 匿名页换出;关闭后 anon 只能 demote,`get_scan_count()` 多半走 `SCAN_FILE` |
| `CONFIG_MEMCG` | `init/Kconfig:1090` | per-memcg lruvec、`shrink_node_memcgs()`、memcg 感知 shrinker;`vmpressure.o` 随之编译(`mm/Makefile:105`) |
| `CONFIG_LRU_GEN` | `mm/Kconfig:1404` | 编译 MGLRU;未开启则 `lru_gen_enabled()` 恒为 false |
| `CONFIG_LRU_GEN_ENABLED` | `mm/Kconfig:1413` | 默认启用:`lru_gen_caps[]` 静态键初值 true |
| `CONFIG_LRU_GEN_WALKS_MMU` | `mm/Kconfig:1428` | `def_bool y`,依赖 `ARCH_HAS_HW_PTE_YOUNG`;决定 `should_walk_mmu()` |
| `CONFIG_TRANSPARENT_HUGEPAGE` | `mm/Kconfig:835` | 回收大 folio 时的拆分与 `THP_SWPOUT_FALLBACK` |
| `CONFIG_COMPACTION` | `mm/Kconfig:642` | `compaction_ready()`、`should_continue_reclaim()` 的协同 |
| `CONFIG_NUMA` | `arch/x86/Kconfig:1509` 等 | `vm.zone_reclaim_mode`、`node_reclaim()`、`min_unmapped_ratio`/`min_slab_ratio` |
| `CONFIG_SHRINKER_DEBUG` | `lib/Kconfig.debug:808` | `/sys/kernel/debug/shrinker/` |

v7.3.9 没有 `CONFIG_VMPRESSURE`,`mm/vmpressure.c` 随 `CONFIG_MEMCG` 编译;`CONFIG_MEMCG_V1`(`init/Kconfig:1113`)决定 v1 `memory.pressure_level` 事件是否编译。

### 5.2 sysctl(`vm.*`)

| 开关 | 定义 | 取值 | 作用 |
| ---- | ---- | ---- | ---- |
| `vm.swappiness` | `mm/vmscan.c:7743` | 0–200,默认 60(`vm_swappiness`,`:201`) | anon/file 扫描比;memcg 回收下 0 表示完全不扫 anon |
| `vm.min_free_kbytes` | `mm/page_alloc.c:7036` | ≥0 | 决定 `WMARK_MIN`,low/high 按间距推出;kswapd 与 direct reclaim 的触发点 |
| `vm.watermark_scale_factor` | `mm/page_alloc.c:7052` | 1–3000(千分比) | min 与 max 水位间距 |
| `vm.watermark_boost_factor` | `mm/page_alloc.c:7044` | ≥0 | `zone->watermark_boost` 幅度,驱动 `balance_pgdat()` 的 boosted 回收 |
| `vm.min_unmapped_ratio` / `vm.min_slab_ratio` | `mm/page_alloc.c:7094` / `:7103`(NUMA) | 0–100 | `pgdat->min_unmapped_pages`/`min_slab_pages`,`node_reclaim()` 阈值 |
| `vm.zone_reclaim_mode` | `mm/vmscan.c:7753`(NUMA) | 0/1/2/3 | bit0 `RECLAIM_WRITE`(允许写回)、bit1 `RECLAIM_UNMAP`(允许解映射) |

### 5.3 运行期接口

| 接口 | 实现 | 说明 |
| ---- | ---- | ---- |
| `/sys/kernel/mm/lru_gen/enabled` | `enabled_store()`(`mm/vmscan.c:5473`) | `y`/`n`/`0x..`;bit0 `LRU_GEN_CORE`(经 `lru_gen_change_state()` 迁移全部 lruvec),bit1 `LRU_GEN_MM_WALK`,bit2 `LRU_GEN_NONLEAF_YOUNG` |
| `/sys/kernel/mm/lru_gen/min_ttl_ms` | `min_ttl_ms_store()`(`:5441`) | `lru_gen_min_ttl`(`:4210`),kswapd aging 时所有代都比它年轻则触发 OOM |
| `/proc/vmstat` | `mm/vmstat.c` | `pgscan_*`/`pgsteal_*`(kswapd/direct/khugepaged/proactive × anon/file,`reclaimer_offset()` `mm/vmscan.c:447` 选组)、`pgdemote_*`、`pgrotate_*`、`pgrefill`、`pgactivate`、`pgdeactivate`、`pgscan_direct_throttle`、`allocstall_*`、`kswapd_*`、`workingset_*`、`unevictable_*` |
| `/proc/zoneinfo` | `mm/vmstat.c` | 每 zone 的 `nr_inactive_anon`…`nr_unevictable`、`nr_isolated_*`、水位 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    PA["伙伴系统<br/>mm/page_alloc.c"] -->|"水位不足 → wakeup_kswapd / direct reclaim"| VMSCAN["mm/vmscan.c"]
    VMSCAN -->|"should_reclaim_retry() 重试"| PA
    VMSCAN -->|"compact_gap / compaction_ready"| COMPACT["mm/compaction.c"]
    VMSCAN -->|"folio_referenced / try_to_unmap"| RMAP["mm/rmap.c"]
    VMSCAN -->|"pageout() → shmem_writeout / swap_writeout"| SWAP["mm/swap_state.c / page_io.c"]
    SWAP -->|"swapin → workingset_refault"| WS["mm/workingset.c"]
    VMSCAN -->|"__remove_mapping → workingset_eviction"| WS
    VMSCAN -->|"shrink_slab()"| SHR["mm/shrinker.c → slub 等"]
    VMSCAN -->|"lru_gen_age_node → out_of_memory()"| OOM["mm/oom_kill.c"]
    MEMCG["mm/memcontrol.c"] -->|"try_to_free_mem_cgroup_pages()"| VMSCAN
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| 伙伴系统 `mm/page_alloc.c` | 回收的发起者与受益者 | 水位失败 → `wakeup_kswapd()`;`__alloc_pages_slowpath()` → `__alloc_pages_direct_reclaim()`;回收页经 `free_unref_folios()` 回到伙伴系统 |
| rmap `mm/rmap.c` | 解映射与访问位来源 | `folio_referenced()` 读 Accessed 位并调 `lru_gen_look_around()`;`try_to_unmap()` 清 PTE |
| swap `mm/swap_state.c`、`mm/page_io.c`、`mm/swapfile.c` | 匿名页的去处 | `folio_alloc_swap()` 占槽,`swap_writeout()` 写出,`__swap_cache_del_folio()` 存 shadow |
| 页缓存 `mm/filemap.c` | file LRU 的主体 | `filemap_add_folio()` 调 `workingset_refault()`;`__filemap_remove_folio()` 接收 shadow;`filemap_release_folio()` 释放缓冲区头 |
| OOM killer `mm/oom_kill.c` | 回收失败的最后手段 | `should_reclaim_retry()` 放弃后 `out_of_memory()`;MGLRU 的 `lru_gen_age_node()` 也会调用 |
| memcg `mm/memcontrol.c` | per-memcg lruvec 与限额回收 | `try_charge()` → `try_to_free_mem_cgroup_pages()`;`mem_cgroup_below_min/low()` 决定跳过或缩放 |
| 压缩 `mm/compaction.c` / 迁移 `mm/migrate.c` | 高阶分配的另一半 | `compaction_ready()`/`compact_gap()`;`wakeup_kcompactd()`;`demote_folio_list()` 把页迁到低 tier node |

与现有文档的关系:

- 水位线与 `__zone_watermark_ok()` 见 [12-mm-buddy.md](./12-mm-buddy.md);本文只关心回收如何被触发。
- 解映射与访问位检查(`try_to_unmap`、`folio_referenced`)见 [36-mm-rmap.md](./36-mm-rmap.md)。
- 匿名页换出后的 swap cache、swap slot 分配与读回见 [38-mm-swap.md](./38-mm-swap.md)。
- 页缓存页如何进入 file LRU、脏页如何写回见 [35-mm-page-cache.md](./35-mm-page-cache.md)。
- 回收失败后 `out_of_memory()` 见 [39-mm-oom.md](./39-mm-oom.md)。
- memcg 限额回收与 `memory.reclaim` 见 [40-mm-memcg.md](./40-mm-memcg.md)。
- 回收与 compaction 的配合及页迁移见 [45-mm-migration.md](./45-mm-migration.md)。
- slab 如何被 shrinker 释放见 [13-mm-slub.md](./13-mm-slub.md);页标志位见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md);缺页路径上的 `folio_add_lru()` 见 [34-mm-page-fault.md](./34-mm-page-fault.md) 与 [11-mm-page-table.md](./11-mm-page-table.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/page_reclaim.rst` —— 页面回收的整体说明
- `Documentation/mm/multigen_lru.rst`、`Documentation/admin-guide/mm/multigen_lru.rst` —— MGLRU 设计与 sysfs/debugfs 用法
- `Documentation/mm/unevictable-lru.rst` —— `LRU_UNEVICTABLE` 与 mlock 页;`Documentation/admin-guide/mm/shrinker_debugfs.rst` —— shrinker debugfs
- `Documentation/mm/swap.rst`、`Documentation/mm/oom.rst`、`Documentation/mm/balance.rst`、`Documentation/mm/page_cache.rst`、`Documentation/mm/numa.rst` —— swap、OOM、回收/压缩平衡、页缓存、NUMA
- `Documentation/admin-guide/sysctl/vm.rst`、`Documentation/admin-guide/cgroup-v2.rst` —— sysctl 与 `memory.reclaim`/`memory.low/min` 说明
- `Documentation/accounting/psi.rst`、`Documentation/admin-guide/mm/numaperf.rst` —— PSI memory 压力指标、NUMA 性能

### 相关文档

- 本目录:[11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)
