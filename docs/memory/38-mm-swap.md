# 38 交换与 swap cache:换出、换入与 zswap

> **对应源码**:`mm/swapfile.c`、`mm/swap_state.c`、`mm/page_io.c`、`mm/zswap.c`、`mm/swap.h`、`mm/swap_table.h`、`include/linux/swap.h`、`include/linux/swapops.h`、`include/linux/swap_ops.h`
> **内核版本**:v7.3.9

> **注**:v7.3.9 的 swap 子系统相对早期 6.x 已重构:swap cache 不再是 `swapper_spaces[]` 的 xarray,而是**每个 cluster 一张 swap table**(`mm/swap_table.h`),`swap_map[]`/`swap_slot_cache`/`lowest_bit` 已删除;函数改为 folio(页簇)语义,旧名对照:`get_swap_page()`/`add_to_swap()` → `folio_alloc_swap()`,`swap_writepage()` → `swap_writeout()`,`swap_readpage()` → `swap_read_folio()`,`lookup_swap_cache()` → `swap_cache_get_folio()`,`swap_duplicate()`/`swap_free()` → `folio_dup_swap()`/`folio_put_swap()`。

## 1. 概述

swap(交换)解决匿名页(anon page,无文件后备的页)不能像页缓存那样直接丢弃的问题:回收压力到来时,`mm/vmscan.c` 把匿名页与 shmem/tmpfs 页写到 swap 设备(分区或文件),PTE 换成 swap entry(交换条目),腾出物理页;缺页时 `do_swap_page()` 按 swap entry 读回。swap cache 是"以 swap entry 为键、内存中的 folio 为值"的临时缓存:换出后数据可能同时在内存和盘上,换入前先查缓存以免重复 I/O,并保证同一 swap slot(槽位)不会被两个 folio 占用。v7.3.9 把 swap cache 实现为 per-cluster(按簇)的 swap table,表项同时编码"swap 计数 + 是 folio 还是 shadow(影子条目)",兼作旧 `swap_map[]`。zswap 是 swap 的内存压缩缓存:换出先压缩进 zsmalloc 池,池满或压缩失败才写盘,换入先解压。

| 文件 | 职责 |
| ---- | ---- |
| `mm/swapfile.c` | 设备管理(`swapon`/`swapoff`、文件头、extent)、slot 分配/释放(`folio_alloc_swap`、`folio_dup_swap`、`folio_put_swap`)、cluster 链表、`/proc/swaps`、`try_to_unuse` |
| `mm/swap_state.c` | swap cache 查/增/删、换入 folio 分配(`swap_cache_alloc_folio`)、预读 |
| `mm/page_io.c` | swap I/O:`swap_writeout`、`__swap_writepage`、`swap_read_folio`、bio 合并、`swap_bdev_ops` |
| `mm/zswap.c` | zswap:store/load/writeback(回写)/shrinker(收缩器)、debugfs |
| `mm/swap.h`、`mm/swap_table.h`、`include/linux/swap.h`、`swapops.h`、`swap_ops.h` | `struct swap_cluster_info`、cluster 锁、swap table 表项编码(`SWP_TB_*`);`struct swap_info_struct`、`SWP_*`、`union swap_header`、`struct swap_extent`;`swp_entry_t` 编解码;`swap_iocb`/`swap_io_ctx`/`swap_ops` |

## 2. 关键数据结构

### 2.1 `swp_entry_t` 与 `SWP_*` 编码

`swp_entry_t`(`include/linux/mm_types.h:288`)是 `unsigned long val`,分 type(哪个设备)与 offset(设备内页号)。与 arch 无关的格式见 `include/linux/swapops.h:28`–`:29`:type 在最高 5 位(`MAX_SWAPFILES_SHIFT`,`include/linux/swap.h:42`),offset 占低 58 位,`swp_entry()`/`swp_type()`/`swp_offset()`(`include/linux/swapops.h:85`/`:97`/`:106`)编解码,`swp_entry_to_pte()`(`:115`)经 arch 的 `__swp_entry()`(`arch/x86/include/asm/pgtable_64.h:231`)变成 PTE。`MAX_SWAPFILES`(`include/linux/swap.h:108`)在 x86_64 为 27,其余 type 编号留给 migration、hwpoison、PTE marker 等伪 entry(`include/linux/swap.h:55`–`:96`)。PTE 的 soft-dirty/uffd-wp/exclusive 三个 arch 位(`arch/x86/include/asm/pgtable_64.h:197`–`:203`)中,exclusive(`pte_swp_exclusive()`,`arch/x86/include/asm/pgtable.h:1518`)由 `swp_pte_prepare()`(`mm/rmap.c:2137`)按 `PageAnonExclusive` 设置,换入时决定能否直接映射为可写。

### 2.2 `struct swap_info_struct`(`include/linux/swap.h:242`):每个 swap 设备一个

| 字段 | 含义 |
| ---- | ---- |
| `users` | percpu ref,`get_swap_device()`/`put_swap_device()` 用它阻止并发 swapoff |
| `flags` | `SWP_*` 位图,见下;swapon/swapoff 之外只在 `si->lock` 下改 |
| `prio`、`list`、`avail_list` | 优先级(默认 `DEF_SWAP_PRIO` = -1,`mm/swapfile.c:77`);`list` 挂 `swap_active_head`(`:90`),`avail_list` 挂"未满设备"链 `swap_avail_head`(`:104`) |
| `type`、`max`、`pages`、`inuse_pages` | `swap_info[]`(`:107`)下标;slot 总数(含 header 页)、可用页数(`max - 1`)、已用数(次高位 `SWAP_USAGE_OFFLIST_BIT`,`:159`,表示不在 `swap_avail_head` 上) |
| `cluster_info`、`free_clusters`/`full_clusters`/`nonfull_clusters[SWAP_NR_ORDERS]`/`frag_clusters[SWAP_NR_ORDERS]`/`discard_clusters` | `struct swap_cluster_info[]`;cluster 的五类链表,`nonfull`/`frag` 按 order 分链 |
| `global_cluster`、`global_cluster_lock` | 机械盘(`!SWP_SOLIDSTATE`)全局共用一个 `struct swap_sequential_cluster`(`include/linux/swap.h:235`)保证顺序写 |
| `swap_extent_root`、`bdev`、`swap_file`、`ops` | `struct swap_extent`(`include/linux/swap.h:183`)红黑树:页号 → 磁盘块号(`swap_folio_sector()`,`mm/swapfile.c:331`);块设备或文件(`claim_swapfile()`,`:3489`),块设备为 `swap_bdev_ops` |
| `lock`、`comp`、`discard_work`、`reclaim_work` | 锁序 `swap_lock` → `si->lock` → `ci->lock`;swapoff 等待 `users` 归零;`swap_discard_work()`(`:750`)、`swap_reclaim_work()`(`:1149`) |

`SWP_*` 标志(`include/linux/swap.h:197`–`:209`):`SWP_USED`/`SWP_WRITEOK`(槽位被占用/允许分配)、`SWP_DISCARDABLE`/`SWP_AREA_DISCARD`/`SWP_PAGE_DISCARD`/`SWP_DISCARDING`(discard)、`SWP_SOLIDSTATE`(非旋转设备)、`SWP_SYNCHRONOUS_IO`(zram 等:同步 I/O、不预读、总释放 swap cache)、`SWP_STABLE_WRITES`(写回期间不可改页)、`SWP_BLKDEV`/`SWP_ACTIVATED`/`SWP_HIBERNATION`(被 `pin_hibernation_swap_type()`(`:2325`)钉住)。

### 2.3 `struct swap_cluster_info`(`mm/swap.h:50`)与 cluster 链表

cluster 是 `SWAPFILE_CLUSTER` 个连续 slot(`mm/swap.h:32`:`CONFIG_THP_SWAP` 下为 `HPAGE_PMD_NR`,x86 为 512;否则 256),是分配、加锁和 swap table 的单位;`lock` 保护本 cluster 的 `count`/`order`/`table`/`memcg_table`,所有 `__swap_table_*()` 要求持锁(`swap_cluster_lock()`,`mm/swap.h:167`)。

| 字段 | 含义 |
| ---- | ---- |
| `count` / `flags` | 已用 slot 数(u16,0 为空)/ `enum swap_cluster_flags`(`mm/swap.h:71`):`NONE`(0,离链)/`FREE`/`NONFULL`/`FRAG`/`FULL`/`DISCARD`,≤ `CLUSTER_FLAG_USABLE`(= `FRAG`)的可分配 |
| `order` | 本 cluster"专属"的分配阶,首次分配时设定;大 folio 要求整个 cluster 空且 order 一致(`cluster_is_usable()`,`mm/swapfile.c:390`) |
| `table` / `extend_table` | RCU 指针 → `struct swap_table`,惰性分配(`swap_cluster_alloc_table()`,`:458`),回 free 链时释放(`__free_cluster()`,`:653`)/ 计数超过 `SWP_TB_COUNT_MAX` 时的扩展数组(`swap_extend_table_alloc()`,`:1527`) |
| `memcg_table` / `zero_bitmap` / `list` | 每个 slot 的 memcg 私有 id(`__mem_cgroup_try_charge_swap()`,`mm/memcontrol.c:5802`)/ 表项塞不下 zero 位时的位图 / 挂在哪条 `si->*_clusters` 链上 |

链表迁移走 `move_cluster()`(`mm/swapfile.c:626`)/`relocate_cluster()`(`:811`),取 cluster 用 `isolate_lock_cluster()`(`:670`)。SSD 上每个 CPU 用 `struct percpu_swap_cluster`(`mm/swapfile.c:120`)记住本 order 上次的 cluster 与下一个偏移供 `swap_alloc_fast()`(`:1431`)续分配;机械盘则在 `global_cluster_lock` 下串行分配以保证顺序写。`SWAP_NR_ORDERS`(`include/linux/swap.h:226`)= `PMD_ORDER + 1` 或 1。

### 2.4 swap table:`struct swap_table`(`mm/swap_table.h:10`)—— 既是 swap cache 也是 swap 计数

`struct swap_table { atomic_long_t entries[SWAPFILE_CLUSTER]; }` 与 cluster 内 slot 一一对应;`struct swap_memcg_table`(`:15`)存每个 slot 的 memcg id。表项按 `mm/swap_table.h:26`–`:32` 有四种形态:

| 形态 | 编码 | 含义 |
| ---- | ---- | ---- |
| NULL | 全 0(`SWP_TB_NULL`,`:60`) | slot 空闲 |
| Shadow | `0b1` 标记(`SWP_TB_SHADOW_MARK`,`:63`)+ `COUNT \| Z \| shadow 值` | 已换出且不在 swap cache;shadow 是 workingset(工作集)的 XA_VALUE,供 `workingset_refault()` 使用 |
| PFN | `0b10` 标记(`SWP_TB_PFN_MARK`,`:67`)+ `COUNT \| Z \| PFN` | slot 在 swap cache 里,值是 folio 的 PFN(`folio_to_swp_tb()`,`:129`) |
| Bad | `SWP_TB_BAD`(`:82`),`(~0UL) << 3`:低 3 位为 0、其余位全 1 | header 页、坏页、末尾越界部分(`swap_cluster_setup_bad_slot()`,`mm/swapfile.c:846`) |

位宽(`mm/swap_table.h:71`–`:77`):x86_64 上 PFN 占 40 位(`SWAP_CACHE_PFN_BITS`,`mm/swap.h:16`)+ 2 位标记,`SWP_TB_FLAGS_BITS` = 5,含 1 位 zero 标记(`SWAP_TABLE_HAS_ZEROFLAG`,`mm/swap.h:28`),剩 `SWP_TB_COUNT_BITS` = 4,即 `SWP_TB_COUNT_MAX` = 15,超过则转 `extend_table`;zero 标记由 `swap_zeromap_folio_set()`(`mm/page_io.c:158`)打上,换入时 `swap_read_folio_zeromap()`(`:419`)直接清零不读盘;访问靠持锁的 `__swap_table_set/get()`(`:219`/`:240`)与 RCU 下无锁的 `swap_table_get()`(`:251`)。

### 2.5 swap 文件头与 extent(区段)

`union swap_header`(`include/linux/swap.h:125`):末页最后 10 字节是 `"SWAPSPACE2"` 签名,`info` 分支含 `version`、`last_page`、`nr_badpages`、`badpages[]`(最多 `MAX_SWAP_BADPAGES`,`:193`),`read_swap_header()`(`mm/swapfile.c:3546`)校验并算出 `maxpages`。`struct swap_extent`(`include/linux/swap.h:183`):`start_page`/`nr_pages`/`start_block`,页号 → 磁盘块号;块设备只有一个 extent(`setup_swap_extents()`,`mm/swapfile.c:3031`),普通文件由 `generic_swapfile_activate()`(`mm/page_io.c:32`)扫出。

### 2.6 I/O 抽象:`struct swap_iocb`(`include/linux/swap_ops.h:7`)、`struct swap_io_ctx`(`:17`)、`struct swap_ops`(`:30`)

| 结构 | 字段与含义 |
| ---- | ---- |
| `swap_iocb` / `swap_io_ctx` | 一次 I/O 的载体:`union { kiocb; bio }` + `bvecs[SWAP_CLUSTER_MAX]`(最多 32 个 folio)+ `nr_bvecs` + `len`,来自 `sio_pool`(`mm/page_io.c:304`);`swap_io_ctx` 是栈上的批处理上下文(`sio` + `sis`),多次 `swap_add_folio()` 后 `swap_write_submit()`/`swap_read_submit()` 一次提交 |
| `swap_ops` | `can_merge()`、`submit_write()`、`submit_read()`、`flags`(`SWAP_OPS_F_REQUIRE_NOFS`);块设备实现 `swap_bdev_ops`(`mm/page_io.c:647`)用带 `REQ_SWAP` 的 bio,合并条件为扇区连续且写方向同一 blkg(`swap_bdev_can_merge()`,`:636`) |

### 2.7 zswap:`struct zswap_entry`(`mm/zswap.c:190`)、`struct zswap_pool`(`:153`)

| 结构 | 字段与含义 |
| ---- | ---- |
| `zswap_entry` | `swpentry`(键)、`length`(压缩后字节数,`PAGE_SIZE` 表示按原文存储)、`referenced`(二次机会位)、`pool`、`handle`(zsmalloc 句柄)、`objcg`、`lru` |
| `zswap_pool` | `zs_pool`、`acomp_ctx`(per-CPU 的 `struct crypto_acomp_ctx`(`:139`))、`ref`、`list`(挂 `zswap_pools`,`:204`)、`release_work`、`tfm_name` |
| `zswap_trees[MAX_SWAPFILES]`(`:200`)、`zswap_list_lru`(`:164`) | 每个 swap type 一组 xarray,每 `2^14` 个 slot(`ZSWAP_ADDRESS_SPACE_SHIFT`,`:229`)一棵,`swap_zswap_tree()`(`:231`)按 offset 选树,`zswap_swapon()`(`:1663`)分配;后者是 writeback 用的 memcg/NUMA 感知 `list_lru`,与 `zswap_shrinker`(`:170`)配套 |

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TB
    subgraph OUT["换出(mm/vmscan.c 发起)"]
        S1["shrink_folio_list()"] --> S2["folio_alloc_swap()<br/>分配 slot,进 swap cache"]
        S2 --> S3["try_to_unmap() → folio_dup_swap()<br/>写 swap PTE"]
        S3 --> S4["pageout() → swap_writeout()"]
        S4 --> S5{"zswap_store()"}
        S5 -->|成功| Z1["zsmalloc 池"]
        S5 -->|失败/关闭| S6["__swap_writepage() → bio"]
    end
    subgraph IN["换入(mm/memory.c 发起)"]
        F1["do_swap_page()"] --> F2{"swap_cache_get_folio()"}
        F2 -->|命中| F4["folio_lock_or_retry()"]
        F2 -->|未命中| F3["swapin_readahead() / swapin_sync()"]
        F3 --> F5["swap_read_folio()"]
        F5 --> F6{"zswap_load()"}
        Z1 -->|命中: 解压| F6
        F6 -->|-ENOENT| F7["swap_add_folio(READ) → bio"]
        F7 --> F4
        F4 --> F8["PT 锁:exclusive、rmap、set_ptes()、folio_put_swap()<br/>should_try_to_free_swap() → folio_free_swap()"]
    end
    S6 -. swap 设备 .-> F7
    Z1 -. 池满 shrink_memcg_cb() .-> S6
```

### 3.2 swap 设备初始化:`swapon()`(`mm/swapfile.c:3689`)

1. `alloc_swap_info()`(`:3430`):`swap_lock` 下找 `!SWP_USED` 的 `swap_info[]` 槽位,`percpu_ref_init(..., PERCPU_REF_INIT_DEAD)`——`users` 此时是"死"的,设备对外不可见;`claim_swapfile()`(`:3489`):块设备设 `SWP_BLKDEV` 并拒绝 zoned 设备。
2. `read_mapping_folio(mapping, 0)` → `read_swap_header()`(`:3546`)校验签名/版本/`last_page`,`maxpages` 不超过 `swapfile_maximum_size`(`generic_max_swapfile_size()`,`:3525`);`setup_swap_extents()`(`:3031`)建 extent 树。
3. `setup_swap_clusters_info()`(`:3609`,相当于旧 `init_swap_map()`):分配 `cluster_info[]`,`swap_cluster_setup_bad_slot()` 把 header 页、坏页、末尾越界 slot 标为 `SWP_TB_BAD`,按 `count` 把 cluster 分到 `nonfull_clusters[0]` 或 `free_clusters`。
4. 设备属性 → `SWP_STABLE_WRITES`/`SWP_SYNCHRONOUS_IO`/`SWP_SOLIDSTATE`(否则 `nr_rotate_swap++`);`SWAP_FLAG_DISCARD*` → `SWP_*DISCARD*`,必要时 `discard_swap()`(`:278`);`zswap_swapon()`(`mm/zswap.c:1663`)分配该 type 的 xarray。
5. `enable_swap_info()`(`:3078`):先 `percpu_ref_resurrect()` 让 `users` 复活,再 `_enable_swap_info()`(`:3061`,相当于旧 `swap_list_add()`)累加全局计数、挂 `swap_active_head`、`add_to_avail_list(si, true)` 设 `SWP_WRITEOK`,设备才对分配器可见。

### 3.3 slot 分配与释放

分配入口 `folio_alloc_swap()`(`mm/swapfile.c:1804`,见 4.1),必须持 folio 锁:

- 快路径 `swap_alloc_fast()`(`:1431`):取本 CPU `percpu_swap_cluster` 记住的设备与偏移,`get_swap_device_info()`(`:1411`)确认设备活着,`swap_cluster_lock()` 后若 `cluster_is_usable()` 则 `alloc_swap_scan_cluster()`。
- 慢路径 `swap_alloc_slow()`(`:1461`):遍历 `swap_avail_head`(`plist_requeue` 轮转同优先级设备),对每个设备 `cluster_alloc_swap_entry()`(`:1162`):机械盘先用 `global_cluster->next`;然后依次扫 `nonfull_clusters[order]`、`free_clusters`、`frag_clusters[order]`,`vm_swap_full()` 时 `swap_reclaim_full_clusters()`(`:1101`)回收只剩 swap cache 的 slot。
- `alloc_swap_scan_list()`(`:1079`)用 `isolate_lock_cluster()` 取 cluster,`alloc_swap_scan_cluster()`(`:1028`)按 `1 << order` 对齐扫描:`cluster_scan_range()`(`:948`)要求整段 slot 都是 NULL(或只有 count 为 0 的 swap cache folio,此时 `cluster_reclaim_range()`(`:901`)调 `__try_to_reclaim_swap()` 踢出);命中后 `__swap_cluster_alloc_entries()`(`:975`)挂表并更新计数;hibernation 走 `swap_alloc_hibernation_slot()`(`:2221`)。

释放:`folio_put_swap()`(`:1894`)/`swap_put_entries_direct()`(`:2186`)→ `swap_put_entries_cluster()`(`:1652`)逐 slot 减计数,"count 减到 0 且非 cache"的 slot 批量交给 `__swap_cluster_free_entries()`(`:1979`),后者把表项写回 NULL、`swap_range_free()`(`:1380`,内含 `zswap_invalidate()`)、按 memcg id 批量 `mem_cgroup_uncharge_swap()`;`folio_free_swap()`(`:2161`)在 folio 没有任何 swap 计数时 `swap_cache_del_folio()` 摘出 swap cache,`__swap_cache_do_del_folio()` 发现所有 slot 都无计数,直接释放 slot 并把页标脏;摘除后仍有计数的 slot 则变成 shadow,保留给 PTE。计数:`folio_dup_swap()`(`:1868`)加计数(首次 0 → 1 只能由它做),`swap_dup_entry_direct()`(`:3956`)供已持 PTL 的调用方(fork 复制 PTE)直接加 1,`__swap_count()`(`:2030`)/`swp_swapcount()`(`:2060`)读计数;计数到 `SWP_TB_COUNT_MAX - 1` 时分配 `extend_table`(`swap_retry_table_alloc()`,`:1563`)。

### 3.4 换出

`shrink_folio_list()`(`mm/vmscan.c:1058`)对匿名页/shmem 页:

1. `folio_alloc_swap(folio)`(`:1280`):失败则大 folio 先 `split_folio_to_list()` 再试,仍失败 `activate_locked`,计 `THP_SWPOUT_FALLBACK`。shmem 在 `shmem_writeout()`(`mm/shmem.c:1637`)里自己调 `folio_alloc_swap()`(`:1726`)。
2. `folio_mark_dirty()`;`try_to_unmap()`(`mm/vmscan.c:1349` → `mm/rmap.c:2451`)→ `try_to_unmap_one()`(`mm/rmap.c:2220`)→ `ttu_anon_swapbacked_folio()`(`:2161`):`folio_dup_swap()` 把计数 +1,`swp_pte_prepare()`(`:2137`)生成带 exclusive/soft-dirty/uffd 位的 swap PTE,`MM_ANONPAGES`/`MM_SWAPENTS` 对调;shmem 则 `folio_dup_swap(folio, NULL)` 后把 `i_pages` 里的值换成 swap entry(`mm/shmem.c:1752`)。
3. `pageout()`(`mm/vmscan.c:621`):shmem 走 `shmem_writeout()`,匿名页走 `swap_writeout()`(`mm/page_io.c:204`,见 4.2):`folio_free_swap()` 成功、全零页、`zswap_store()` 成功三种情况不写盘;否则 `__swap_writepage()`(`:370`)计 `PSWPOUT`、`folio_start_writeback()`、解锁,`swap_add_folio(WRITE)` 合并后 `swap_bdev_submit_write()`(`:590`)提交 bio;`end_swap_bio_write()`(`:532`)→ `swap_write_end()`(`:495`)对每页 `end_page_writeback()`。同步写已完成则可当场释放 folio。

### 3.5 swap cache:查、增、删、替换

- 查:`swap_cache_get_folio()`(`mm/swap_state.c:93`)无锁读表项,若是 PFN 则 `folio_try_get()` 后再读一次确认 folio 仍在该 slot(防 ABA);返回未加锁的 folio,调用者加锁后用 `folio_matches_swap_entry()`(`mm/swap.h:287`)复核。
- 增(换出):`__swap_cache_add_folio()`(`:257`)→ `__swap_cache_do_add_folio()`(`:219`):对每个 slot 写 `pfn_to_swp_tb()`,`folio_ref_add(nr_pages)`、`folio_set_swapcache()`、`folio->swap = entry`,更新 `NR_SWAPCACHE`。
- 增(换入):`swap_cache_alloc_folio()`(`:531`)→ `__swap_cache_alloc()`(`:426`):`__swap_cache_add_check()`(`:172`)确认目标 slot count ≥ 1 且不是 folio,分配 folio,加锁复查(取出 shadow 与 memcg id)并挂表;memcg 计费失败则撤销;`workingset_refault()`、`folio_add_lru()`;大 folio 遇 `-EBUSY`/`-ENOMEM` 按 `next_order()` 降阶重试。
- 删:`__swap_cache_del_folio()`(`:329`)→ `__swap_cache_do_del_folio()`(`:267`):每 slot 写回 `shadow_to_swp_tb(shadow, flags)`,无计数的 slot 直接 `__swap_cluster_free_entries()` 释放;清 `PG_swapcache`;引用由 `swap_cache_del_folio()`(`:353`)减。替换:`__swap_cache_replace_folio()`(`:379`)供 folio split/迁移覆盖表项。
- 收缩:`free_swap_cache()`(`:569`)在最后一个引用释放时顺手 `folio_free_swap()`;`__try_to_reclaim_swap()`(`mm/swapfile.c:198`)在 slot 稀缺时主动踢 swap cache。

### 3.6 换入

`do_swap_page()`(`mm/memory.c:4941`,见 4.3):

1. `pte_unmap_same()`、`softleaf_is_swap()` 分流;`get_swap_device()`(`mm/swapfile.c:1948`)阻止 swapoff。
2. `swap_cache_get_folio()` 命中 → `swap_update_readahead()` 记命中;未命中:`SWP_SYNCHRONOUS_IO` 走 `swapin_sync()`(`mm/swap_state.c:700`,不预读,可整 folio),否则 `swapin_readahead()`(`:1004`):`swap_use_vma_readahead()`(`:615`,`vma_ra_enabled`,`:1067`)为真且无机械盘 swap 时走 `swap_vma_readahead()`(`:932`)沿 VMA 扫描 PTE 预读,否则 `swap_cluster_readahead()`(`:837`)按 `vm.page-cluster`(`page_cluster`,`:32`,默认 3)读对齐窗口。两者都经 `swap_cache_alloc_folio()` 挂入 swap cache,再 `swap_read_folio()`(`mm/page_io.c:452`):zero slot 直接清零;`zswap_load()` 命中则解压;否则 `swap_add_folio(READ)` 提交 bio,`swap_read_end()`(`:545`)标 uptodate 并解锁。真正读盘才计 `VM_FAULT_MAJOR`。
3. `folio_lock_or_retry()`、`folio_matches_swap_entry()` 复核、hwpoison、KSM 复制;持 PTL 后 `pte_same` 复查,大 folio 要求整段 swap PTE 连续(`swap_pte_batch()`),`exclusive = pte_swp_exclusive()`,`arch_swap_restore()`,恢复 soft-dirty/uffd 位(见 4.3)。
4. `folio_add_anon_rmap_ptes()`(或 `folio_add_new_anon_rmap()`)、`folio_put_swap()` 把 PTE 那份计数还回去、`set_ptes()`;`should_try_to_free_swap()`(`mm/memory.c:4685`):`SWP_SYNCHRONOUS_IO` 总是,否则 exclusive 或 `mem_cgroup_swap_full()` 时 `folio_free_swap()`。写缺页且仍只读 → `do_wp_page()`。

### 3.7 zswap

- store:`swap_writeout()` → `zswap_store()`(`mm/zswap.c:1490`,见 4.4)→ 每页 `zswap_store_page()`(`:1410`)→ `zswap_compress()`(`:842`):本 CPU `acomp_ctx` 压缩;压不小且允许 writeback 则按原文存,否则拒绝;`zs_malloc()`、`xa_store()` 到 `swap_zswap_tree()`、计费、`zswap_lru_add()`。
- load:`zswap_load()`(`:1596`,见 4.5):`xa_load()` 命中 → `zswap_decompress()`(`:926`)→ `folio_mark_uptodate()`、`folio_mark_dirty()`(entry 已删除,盘上副本可能过期)、`xa_erase()` + `zswap_entry_free()`(`:767`);`-ENOENT` 表示不在 zswap。
- writeback:`shrink_memcg_cb()`(`:1092`)从 `zswap_list_lru` 取 entry,`referenced` 则清位轮转(二次机会),否则 `zswap_writeback_entry()`(`:989`)解压回 swap cache 并写盘(见 4.5)。
- 触发:① 池满时 store 失败后 `shrink_worker()`(`:1319`)按 memcg 轮转回写;② memcg 超 `memory.zswap.max` 时 `shrink_memcg()`(`:1290`);③ `zswap_shrinker`(`:1173`/`:1194`)由 vmscan 调用。
- 失效:`swap_range_free()` 对每 slot 调 `zswap_invalidate()`(`:1649`);`zswap_swapoff()`(`:1683`)释放 xarray。

### 3.8 swapoff:`swapoff()`(`mm/swapfile.c:3158`)

1. `swap_lock` 下按 `f_mapping` 找 `SWP_WRITEOK` 的设备;`SWP_HIBERNATION` → `-EBUSY`;`security_vm_enough_memory_mm()` 确认换回所有页有配额;`p->lock` 下 `del_from_avail_list(p, true)`(清 `SWP_WRITEOK`)、摘链、扣减全局计数;`wait_for_allocation()`(`:3101`)逐 cluster 取放锁让分配中的 CPU 看到 flags 变化。
2. `set_current_oom_origin()`;`try_to_unuse(p->type)`(`:2812`):先 `shmem_unuse()`(`mm/shmem.c:1586`);再遍历 `mmlist` 上每个 mm:`unuse_mm()`(`:2757`)→ `unuse_pte_range()`(`:2606`)找匹配的 swap PTE,读回 folio 后 `unuse_pte()`(`:2483`)在 PTL 下复核并生成 present PTE、`folio_put_swap()`;最后 `find_next_to_unuse()`(`:2785`)扫 swap table 找仍占用的 slot,对其 swap cache folio `folio_free_swap()`。仍有占用则 `goto retry`,收到信号返回 `-ERESTARTSYS`。
3. `percpu_ref_kill()` + `synchronize_rcu()` + `wait_for_completion(&p->comp)` 等所有 `get_swap_device()` 持有者退出,`flush_percpu_swap_cluster()`(`:3140`);然后 `zswap_swapoff()`、`free_swap_cluster_info()`(`:3115`)、清 `S_SWAPFILE`、`p->flags = 0`。

## 4. 关键代码走读

### 4.1 `mm/swapfile.c:1804(folio_alloc_swap)`:分配 slot 并把 folio 放进 swap cache

```c
int folio_alloc_swap(struct folio *folio)
{
	unsigned int order = folio_order(folio);
	VM_BUG_ON_FOLIO(!folio_test_locked(folio), folio);
	VM_BUG_ON_FOLIO(!folio_test_uptodate(folio), folio);
	if (order) {
		/* THP_SWAP 未开则 -EAGAIN 让调用方拆分;超过 cluster 大小 -EINVAL */
		if (!IS_ENABLED(CONFIG_THP_SWAP))
			return -EAGAIN;
		/* ... */
	}
again:
	local_lock(&percpu_swap_cluster.lock);
	if (!swap_alloc_fast(folio))
		swap_alloc_slow(folio);
	local_unlock(&percpu_swap_cluster.lock);
	if (!order && unlikely(!folio_test_swapcache(folio))) {
		if (swap_sync_discard())
			goto again;
	}
	/* Need to call this even if allocation failed, for MEMCG_SWAP_FAIL. */
	if (unlikely(mem_cgroup_try_charge_swap(folio)))
		swap_cache_del_folio(folio);
	if (unlikely(!folio_test_swapcache(folio)))
		return -ENOMEM;
	return 0;
}
```

- 前置条件:folio 已锁且 uptodate;大 folio 需 `CONFIG_THP_SWAP`。快慢路径都在 `local_lock(&percpu_swap_cluster.lock)` 下进行;order 0 仍失败且 `swap_sync_discard()`(`:1501`)返回真,说明有 cluster 正等待 discard,同步 discard 后重试。
- 成功与否的判据是 `PG_swapcache`:slot 分配与"加入 swap cache"在 `__swap_cluster_alloc_entries()`(`:975`)里一步完成——持 `ci->lock` 先查 `SWP_WRITEOK`,再 `__swap_cache_add_folio()`(`mm/swap_state.c:257`,把 PFN 写进 `nr_pages` 个表项并设 `folio->swap`),然后 `ci->count += nr_pages`、`swap_range_alloc()`(`:1370`)。这正是旧 `add_to_swap()` + `add_to_swap_cache()` 的全部工作,只是不再经过 xarray。slot 的 count 此时为 0,`folio_dup_swap()` 才把它变成 1;swap cache 的引用不计入 count,所以 `__swap_cache_do_del_folio()` 用"count 是否为 0"判断能否直接释放 slot。memcg 计费失败也要调一次,为的是上报 `MEMCG_SWAP_FAIL`。

### 4.2 `mm/page_io.c:204(swap_writeout)`:换出的分流点

```c
int swap_writeout(struct swap_io_ctx *ctx, struct folio *folio)
{
	int ret = 0;
	if (folio_free_swap(folio))	/* 已无人引用:直接释放 slot 与 cache,不写盘 */
		goto out_unlock;
	/* ... arch_prepare_to_swap():保留 MTE 等额外数据,失败则标脏返回 */
	if (is_folio_zero_filled(folio)) {
		swap_zeromap_folio_set(folio);	/* 全零页只打 zero 标记,不做 I/O */
		goto out_unlock;
	}
	swap_zeromap_folio_clear(folio);	/* 清掉复用 slot 上残留的 zero 标记 */
	if (zswap_store(folio)) {	/* 压缩进 zswap 成功:不写盘 */
		count_mthp_stat(folio_order(folio), MTHP_STAT_ZSWPOUT);
		goto out_unlock;
	}
	rcu_read_lock();
	if (!mem_cgroup_zswap_writeback_enabled(folio_memcg(folio))) {
		rcu_read_unlock();
		folio_mark_dirty(folio);
		return AOP_WRITEPAGE_ACTIVATE;	/* 禁止 writeback 的 cgroup:放回 active */
	}
	rcu_read_unlock();
	__swap_writepage(ctx, folio);
	return 0;
out_unlock:
	folio_unlock(folio);
	return ret;
}
```

- 只有最后一种出口真正写盘;其余都在 `out_unlock` 解锁 folio,由 `pageout()` 按 `PAGE_SUCCESS`/`PAGE_ACTIVATE` 处理。zero 标记存在 swap table 表项里,换入时免 I/O;非零页必须清标记以免 slot 复用时错误读到全零。zswap 拒绝且 cgroup 关闭了 `memory.zswap.writeback`,返回 `AOP_WRITEPAGE_ACTIVATE` 让 folio 回到 active LRU 并保持脏。
- `__swap_writepage()`(`:370`)先计 `PSWPOUT`,`folio_start_writeback()` 后解锁 folio,再交给 `swap_add_folio()`(`:332`)合并:不能合并(`swap_can_merge()`,`:319`)就先提交旧的;装满 32 个 bvec 或写方向且 `SWP_SYNCHRONOUS_IO` 时立即 `swap_write_submit()`(`:684`)→ `swap_bdev_submit_write()`(`:590`),对同步设备用 `submit_bio_wait()` 后直接调 `end_swap_bio_write()`(`:532`)。

### 4.3 `mm/memory.c:4941(do_swap_page)`:换入时 exclusive 与计数的处理

swap cache 查找与预读骨架见 [34-mm-page-fault.md](./34-mm-page-fault.md) 4.6 节,这里看 PT 锁内的核心(`mm/memory.c:5170`–`:5289` 节选):

```c
	if (!folio_test_ksm(folio)) {
		exclusive = pte_swp_exclusive(vmf->orig_pte);
		if (exclusive)
			check_swap_exclusive(folio, entry, nr_pages);
		if (folio != swapcache) {
			/* KSM 刚复制出的新页未暴露给 swap cache:一定独占 */
			exclusive = true;
		} else if (exclusive && folio_test_writeback(folio) &&
			  data_race(si->flags & SWP_STABLE_WRITES)) {
			/* ... 并发 writeback 期间不可写 */
			exclusive = false;
		}
	}
	/* ... arch_swap_restore(); 计数 MM_ANONPAGES/MM_SWAPENTS; 恢复 soft-dirty/uffd 位 */
	if (exclusive) {
		if (!rwp_restore && (vma->vm_flags & VM_WRITE) &&
		    !userfaultfd_pte_wp(vma, pte) && !pte_needs_soft_dirty_wp(vma, pte)) {
			pte = pte_mkwrite(pte, vma);
			if (vmf->flags & FAULT_FLAG_WRITE)
				pte = pte_mkdirty(pte);
		}
		rmap_flags |= RMAP_EXCLUSIVE;
	}
	/* ... folio_add_anon_rmap_ptes() 或 folio_add_new_anon_rmap() */
```

- `pte_swp_exclusive()` 读的是 swap PTE 的 bit 3(由 `swp_pte_prepare()` 在换出时按 `PageAnonExclusive` 写入);`check_swap_exclusive()`(`mm/memory.c:4901`)断言这些 slot 的 count 都是 1,防止 fork 后仍标独占。exclusive 决定 PTE 是否可写、rmap 是否带 `RMAP_EXCLUSIVE`(写缺页可跳过 COW),所以 `SWP_STABLE_WRITES` 后端在 writeback 期间宁可不给写权限。
- 随后 `folio_put_swap()`(`mm/swapfile.c:1894`)把"PTE 那一份"计数还回去,再 `set_ptes()`;`should_try_to_free_swap()`(`mm/memory.c:4685`)为真时 `folio_free_swap()`——它只在所有 slot count 为 0 时才真正释放 slot,非独占页会留在 swap cache 里等最后一个进程换入。
- 读盘结束由 `swap_read_end()`(`mm/page_io.c:545`)计 `PSWPIN`、标 uptodate、解锁;`zswap_folio_swapin()`(`mm/zswap.c:710`)递增 `lruvec->zswap_lruvec_state.nr_disk_swapins`,`zswap_shrinker_count()` 用它抵减可回收数,避免刚从盘读回的页又被 writeback 踢出。

### 4.4 `mm/zswap.c:1490(zswap_store)`:压缩存储与准入控制

```c
bool zswap_store(struct folio *folio)
{
	struct zswap_pool *pool;
	bool ret = false;
	long index;

	if (!zswap_enabled)
		goto check_old;
	/* ... objcg 超 memory.zswap.max 时先 shrink_memcg(),失败则拒绝 */
	if (zswap_check_limits())			/* 全局池超过 max_pool_percent */
		goto put_objcg;
	/* ... zswap_pool_current_get();memcg_list_lru_alloc() */
	for (index = 0; index < folio_nr_pages(folio); ++index) {
		if (!zswap_store_page(folio_page(folio, index), objcg, pool))
			goto put_pool;
	}
	/* ... count_vm_events(ZSWPOUT, nr_pages);ret = true */
put_pool:
	zswap_pool_put(pool);
put_objcg:
	obj_cgroup_put(objcg);
	if (!ret && zswap_pool_reached_full)
		queue_work(shrink_wq, &zswap_shrink_work);	/* 池满:唤醒 shrink_worker */
check_old:
	/* 失败或未启用:xa_erase 并释放这些 offset 上残留的旧 entry,否则 writeback 会用旧数据覆盖新数据 */
	/* ... */
	return ret;
}
```

- 准入三层:开关 → cgroup 配额 → 全局池上限;`zswap_check_limits()`(`:511`)带 hysteresis(迟滞),超限后一直拒绝直到总量降到 `accept_threshold_percent`。任何一页失败整个 folio 都视为失败,随后 `check_old` 清掉这些 offset 上的旧 entry,否则后续 writeback 会用旧数据覆盖刚写盘的新数据。
- `zswap_store_page()`(`:1410`)对单页:`zswap_compress()`(`:842`)压不小时,允许 writeback 就按原文存(`length = PAGE_SIZE`),否则拒绝;`xa_store()` 到 xarray 并释放旧 entry;之后才取引用、计费、`zswap_lru_add()`——入 xarray 在前、挂 LRU 在后,writeback 只看 LRU。

### 4.5 `mm/zswap.c:1596(zswap_load)`:解压;`:989(zswap_writeback_entry)`:回写

```c
int zswap_load(struct folio *folio)
{
	/* ... */
	if (zswap_never_enabled())
		return -ENOENT;
	if (WARN_ON_ONCE(folio_test_large(folio))) {	/* zswap 不支持大 folio */
		folio_unlock(folio);
		return -EINVAL;
	}
	entry = xa_load(tree, offset);
	if (!entry)
		return -ENOENT;			/* 不在 zswap:folio 仍锁着,交给 bio 路径 */
	if (!zswap_decompress(entry, folio)) {
		folio_unlock(folio);
		return -EIO;
	}
	folio_mark_uptodate(folio);
	count_vm_event(ZSWPIN);
	/* ... count_objcg_events(ZSWPIN) */
	folio_mark_dirty(folio);	/* 盘上副本不可信:再次回收时必须重新换出 */
	xa_erase(tree, offset);
	zswap_entry_free(entry);
	folio_unlock(folio);
	return 0;
}
```

- 返回值约定决定调用方行为:`-ENOENT` 保留 folio 锁走磁盘;`0`/`-EIO`/`-EINVAL` 已解锁,后两者不标 uptodate,`do_swap_page()` 据此返回 `VM_FAULT_SIGBUS`。读入 swap cache 即删除 entry。
- writeback `zswap_writeback_entry()`(`:989`):`swap_cache_alloc_folio()` 在原 slot 上建 swap cache folio(已缓存则 `-EEXIST`),持 folio 锁后用 `entry != xa_load(tree, offset)` 确认 entry 仍是当前项,`zswap_decompress()` 到 folio 并 `xa_erase()` + `zswap_entry_free()`,最后 `__swap_writepage()` 复用普通换出路径写盘并计 `ZSWPWB`;`shrink_memcg_cb()`(`:1092`)对 `-EEXIST` 视为"收缩到了热区"而 `SHRINK_STOP`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `SWAP` | `mm/Kconfig:12` | 编译 `mm/swapfile.c`/`swap_state.c`/`page_io.c`(`mm/Makefile:78`);关闭后 `folio_alloc_swap()` 等退化为内联空实现(`mm/swap.h:340` 起) |
| `ZSWAP`(`select ZSMALLOC`)、`ZSWAP_DEFAULT_ON`、`ZSWAP_SHRINKER_DEFAULT_ON`、`ZSWAP_COMPRESSOR_DEFAULT_*` | `mm/Kconfig:22`、`:35`、`:45`、`:59`–`:121` | 编译 `mm/zswap.c`(`mm/Makefile:79`);`zswap_ever_enabled` 静态键(`mm/zswap.c:89`)、`zswap_enabled` 普通 bool(`:90`);`zswap_shrinker_enabled` 初值(默认 n);默认压缩算法 lzo(`:100`) |
| `ZRAM` | `drivers/block/zram/Kconfig:2` | 压缩内存块设备,常作 swap 设备;`bdev_synchronous()` 为真 → `SWP_SYNCHRONOUS_IO`,`bdev_rot()` 为假 → `SWP_SOLIDSTATE` |
| `THP_SWAP` | `mm/Kconfig:971` | `def_bool y`(x86_64 经 `arch/x86/Kconfig:154` select);`SWAPFILE_CLUSTER = HPAGE_PMD_NR`,允许整 PMD folio 换出 |
| `HIBERNATION` / `MIGRATION` / `MEMORY_FAILURE` / `DEVICE_PRIVATE` | `kernel/power/Kconfig:38`;`mm/Kconfig:684` / `:765` / `:1255` | 休眠用 `swap_alloc_hibernation_slot()` 与 `SWP_HIBERNATION`;后三者占用 swap type 编号空间,影响 `MAX_SWAPFILES` |
| `MEMCG` / `MEMCG_V1` / `BLK_CGROUP` | `init/Kconfig:1090` / `:1113` / `:1130` | `mem_cgroup_try_charge_swap()`、`memcg_table`;v1 的 memsw 计费;`folio_throttle_swaprate()` 需要 `BLK_CGROUP` |

### 5.2 运行期开关

| 开关 | 位置 | 取值 / 默认 | 作用 |
| ---- | ---- | ---- | ---- |
| `vm.swappiness` | `mm/vmscan.c:7743`(`vm_swappiness`,`:201`) | 0–200,默认 60 | anon/file 扫描比;memcg v1 可用 `memory.swappiness`(`mem_cgroup_swappiness()`,`mm/swap.h:85`) |
| `vm.page-cluster`、`/sys/kernel/mm/swap/vma_ra_enabled` | `mm/swap_state.c:1020`(`page_cluster`,`:32`)、`:1067` | 0–31,默认 3;Y/N,默认 Y | 预读窗口 `2^n` 页,0 关闭;VMA 粒度预读,存在机械盘 swap 时自动失效 |
| `/sys/module/zswap/parameters/enabled` / `compressor` / `shrinker_enabled` | `mm/zswap.c:97`(`:619`)/ `:108`(`:530`)/ `:123` | 由 Kconfig 决定 / 默认 lzo / 由 Kconfig 决定 | 运行期开关 zswap(需 `zswap_init_state` 为 `ZSWAP_INIT_SUCCEED`);切换压缩算法,旧 pool 在其 entry 释放完后销毁;开启 shrinker。启动参数 `zswap.enabled=`/`zswap.compressor=` 同义 |
| `/sys/module/zswap/parameters/max_pool_percent` / `accept_threshold_percent` | `mm/zswap.c:113` / `:117` | 默认 20 / 90 | 池上限 `%totalram` / 池满后重新接收页的阈值(`zswap_accept_thr_pages()`,`:493`) |
| cgroup v2 `memory.swap.max` / `memory.zswap.max` / `memory.zswap.writeback` | `mm/memcontrol.c:6022` / `:6228` / `:6234` | max 默认 `PAGE_COUNTER_MAX`;writeback 默认 1 | per-cgroup swap/zswap 配额(超限先 `shrink_memcg()`,拒绝时上报 `MEMCG_SWAP_MAX`);禁止 writeback 则不可压缩页被拒绝入池 |

### 5.3 统计与调试接口

内核内部 `show_swap_cache_info()`(`mm/swap_state.c:74`)在 `show_mem()` 时打印 swap cache 页数与空闲/总 swap;用户态接口如下。

| 接口 | 实现 | 字段 |
| ---- | ---- | ---- |
| `/proc/swaps` | `swap_show()`(`mm/swapfile.c:3356`),`procswaps_init()`(`:3413`) | 文件名、partition/file、Size、Used(`swap_usage_in_pages()`)、Priority;swapon/swapoff 时 poll 唤醒 |
| `/proc/meminfo` | `fs/proc/meminfo.c:65`/`:89`/`:90` | `SwapCached`(`NR_SWAPCACHE`)、`SwapTotal`/`SwapFree`(`si_swapinfo()`(`mm/swapfile.c:3925`)) |
| `/proc/vmstat` | `mm/vmstat.c:1332`、`:1454`–`:1457`、`:1466`–`:1468`、`:1507`–`:1508` | `pswpin/pswpout`、`nrswpin/nrswpout`(bio 次数)、`swap_ra/swap_ra_hit`、`swpin_zero/swpout_zero`、`zswpin/zswpout/zswpwb`、`nr_swapcached` |
| `/sys/kernel/debug/zswap/`(`DEBUG_FS`,`lib/Kconfig.debug:693`) | `zswap_debugfs_init()`(`mm/zswap.c:1730`) | `pool_total_size`、`stored_pages`、`stored_incompressible_pages`、`pool_limit_hit`、`written_back_pages`、`reject_*`、`decompress_fail` |
| `/sys/kernel/debug/zsmalloc/`(`ZSMALLOC_STAT`,`mm/Kconfig:133`) / tracepoint | `mm/zsmalloc.c:586`;`include/trace/events/vmscan.h:409` | 各 pool 的 size class 分布;`mm_vmscan_write_folio` 记录每次 `pageout()` |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    VMSCAN["mm/vmscan.c<br/>shrink_folio_list / pageout"] -->|"folio_alloc_swap / swap_writeout"| SWAP["mm/swapfile.c<br/>swap_state.c / page_io.c"]
    RMAP["mm/rmap.c<br/>try_to_unmap_one"] -->|"folio_dup_swap / swap_put_entries_direct"| SWAP
    FAULT["mm/memory.c<br/>do_swap_page"] -->|"swap_cache_get_folio / swapin_readahead"| SWAP
    SWAP -->|"zswap_store / zswap_load"| ZSWAP["mm/zswap.c"]
    ZSWAP -->|"zs_malloc / zs_free"| ZS["mm/zsmalloc.c"]
    ZSWAP -->|"__swap_writepage(回写)"| SWAP
    SWAP -->|"vma_alloc_folio"| BUDDY["伙伴系统"]
    SWAP -->|"try_charge_swap / uncharge_swap"| MEMCG["mm/memcontrol.c"]
    SWAP -->|"submit_bio"| BLOCK["块层 / 文件系统"]
    SHMEM["mm/shmem.c"] -->|"folio_alloc_swap"| SWAP
    WS["mm/workingset.c"] <-->|"shadow"| SWAP
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| 回收 `mm/vmscan.c`([37](./37-mm-reclaim.md)) | 换出的发起者 | `shrink_folio_list()` → `folio_alloc_swap()`(`:1280`)、`try_to_unmap()`(`:1349`)、`pageout()` → `swap_writeout()`;`vm.swappiness` 决定扫 anon 比例 |
| 缺页 `mm/memory.c`([34](./34-mm-page-fault.md)) | 换入的发起者 | `do_swap_page()`(`:4941`)→ `swap_cache_get_folio()`/`swapin_readahead()`/`swapin_sync()`;fork 复制 PTE 用 `swap_dup_entry_direct()`(`:1019`) |
| rmap `mm/rmap.c`([36](./36-mm-rmap.md)) | swap entry 的写入者 | `try_to_unmap_one()` → `ttu_anon_swapbacked_folio()`(`:2161`):`folio_dup_swap()` + `swp_pte_prepare()`,把 `PageAnonExclusive` 变成 `pte_swp_exclusive` |
| 页缓存 / shmem([35](./35-mm-page-cache.md)) | 同一套 LRU 与 `address_space` 骨架 | swap cache 的 folio 挂在虚构的 `swap_space`(`mm/swap_state.c:46`)上;`shmem_writeout()` 是 shmem 换出入口,`shmem_unuse()` 为 swapoff 服务 |
| 伙伴系统([12](./12-mm-buddy.md)) / SLUB([13](./13-mm-slub.md)) | folio 与元数据的来源 | `vma_alloc_folio()`;`swap_table_cachep`(`SLAB_TYPESAFE_BY_RCU`,`mm/swapfile.c:4023`)与 `zswap_entry_cache` 来自 slab |
| memcg `mm/memcontrol.c`([40](./40-mm-memcg.md)) | swap/zswap 配额 | `__mem_cgroup_try_charge_swap()`(`:5802`)写 `memcg_table`,`__swap_cluster_free_entries()` 批量 uncharge;`mem_cgroup_swap_full()`(`:5884`)控制回收力度 |
| 块层 / zsmalloc / 工作集 `mm/workingset.c` | I/O、存储 / shadow 的生产与消费 | `swap_bdev_ops` 用 bio + `REQ_SWAP`,swapfile 走 `a_ops->swap_activate`;`zs_malloc()`/`zs_free()`;换出 `__swap_cache_del_folio(..., shadow, true)` 把 shadow 写入 swap table,换入 `__swap_cache_alloc()` 取出交给 `workingset_refault()` |
| 休眠 / 迁移 / THP / OOM([45](./45-mm-migration.md)、[41](./41-mm-thp.md)、[39](./39-mm-oom.md)) | 共享 swap 的其他路径 | `swap_alloc_hibernation_slot()`、`swapdev_block()`(`:2435`),`pm_suspended_storage()` 阻止 `folio_free_swap()`;`SWP_MIGRATION_*` 不占 slot;`CONFIG_THP_SWAP` 下整 PMD 换出;换入失败 `VM_FAULT_OOM` |

与现有文档的关系:换出的触发与 `vm.swappiness` 见 [37-mm-reclaim.md](./37-mm-reclaim.md),换入在缺页中的位置见 [34-mm-page-fault.md](./34-mm-page-fault.md),swap PTE 的写入见 [36-mm-rmap.md](./36-mm-rmap.md),shmem 页的换出见 [35-mm-page-cache.md](./35-mm-page-cache.md);换入 folio 的分配见 [12-mm-buddy.md](./12-mm-buddy.md),`swap_iocb`/`zswap_entry` 等 slab 对象见 [13-mm-slub.md](./13-mm-slub.md),swap PTE 在页表中的位置与 TLB 刷新见 [11-mm-page-table.md](./11-mm-page-table.md),`vma->swap_readahead_info` 与 `mmap_lock` 见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md);swap 配额见 [40-mm-memcg.md](./40-mm-memcg.md),被 GUP 固定的页为何不能换出见 [48-mm-gup.md](./48-mm-gup.md)。

## 7. 参考资料

### 官方文档

- `Documentation/mm/swap-table.rst` —— swap table 的设计动机、表项三态与锁规则;`Documentation/mm/swap.rst` 仅有标题
- `Documentation/admin-guide/mm/zswap.rst`、`Documentation/mm/zsmalloc.rst`、`Documentation/admin-guide/blockdev/zram.rst` —— zswap、zsmalloc 与 zram
- `Documentation/admin-guide/sysctl/vm.rst` —— `swappiness`(`:1062`)、`page-cluster`(`:867`);`Documentation/admin-guide/cgroup-v2.rst` —— `memory.swap.max`(`:1873`)、`memory.zswap.max`(`:1912`)、`memory.zswap.writeback`(`:1920`)
- `Documentation/mm/page_reclaim.rst`、`Documentation/mm/page_cache.rst`、`Documentation/mm/unevictable-lru.rst`

### 相关文档

- 本目录:[11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[34-mm-page-fault.md](./34-mm-page-fault.md)、[35-mm-page-cache.md](./35-mm-page-cache.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[39-mm-oom.md](./39-mm-oom.md)、[40-mm-memcg.md](./40-mm-memcg.md)、[41-mm-thp.md](./41-mm-thp.md)、[45-mm-migration.md](./45-mm-migration.md)、[48-mm-gup.md](./48-mm-gup.md)
