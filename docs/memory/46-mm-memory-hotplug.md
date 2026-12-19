# 46 内存热插拔:online、offline 与页隔离

> **对应源码**:`mm/memory_hotplug.c`、`mm/page_isolation.c`、`drivers/base/memory.c`、`include/linux/memory_hotplug.h`、`include/linux/memory.h`
> **内核版本**:v7.3.9

## 1. 概述

内存热插拔(memory hot(un)plug)允许系统在**运行中增加或减少**可用物理内存:虚拟机扩容/缩容、逻辑分区 DLPAR、DIMM 在线更换、把 CXL/持久内存当普通 System RAM 暴露,都是这一套机制。它被拆成两段:第一阶段"**添加(add)**"只建立元数据——memmap(`struct page` 数组)、直接映射页表、`struct memory_block` 设备——此时伙伴系统还看不到这些页;第二阶段"**上线(online)**"才把页交给伙伴系统。拔出同理:先"**下线(offline)**"把页从伙伴系统收回(必要时把可移动页迁走),再"**移除(remove)**"释放元数据。下线的前提是目标范围内的每个 pageblock 都被标记为隔离,并确认里面没有不可移动页,这正是 `mm/page_isolation.c` 的职责。固件侧入口有两类:ACPI 内存设备(`PNP0C80`,`drivers/acpi/acpi_memhotplug.c`)和设备树(device tree)/设备专用驱动(virtio-mem、ppc64 DLPAR、dax/kmem),它们最终都收敛到 `add_memory()` / `add_memory_driver_managed()`。

| 层次 | 组件 | 职责 |
| ---- | ---- | ---- |
| 固件接口 | `drivers/acpi/acpi_memhotplug.c`、`arch/powerpc/platforms/pseries/hotplug-memory.c`、`drivers/virtio/virtio_mem.c`、`drivers/dax/kmem.c` | 把固件/设备事件翻译成 `add_memory()`/`remove_memory()`/`offline_and_remove_memory()` |
| 核心逻辑 | `mm/memory_hotplug.c` | 添加/移除编排、online/offline、zone/pgdat 伸缩、`memory_notify()` 通知链 |
| 设备模型 | `drivers/base/memory.c` | `struct memory_block`、`/sys/devices/system/memory/`、`MEM_ONLINE`↔`MEM_OFFLINE` 状态机 |
| 页块隔离 / memmap | `mm/page_isolation.c`、`mm/sparse-vmemmap.c`、`arch/x86/mm/init_64.c` | 置位/清除 `PB_migrate_isolate`、检查不可移动页、把空闲页搬到 `MIGRATE_ISOLATE` 链表;`sparse_add_section()` 填 vmemmap,`arch_add_memory()` 建直接映射 |

## 2. 关键数据结构

### 2.1 `struct memory_block`:sysfs 可见的最小热插拔单元

定义于 `include/linux/memory.h:79`。一个 memory block 覆盖 `sections_per_block` 个 section(`include/linux/memory.h:211`),块大小由 `memory_block_size_bytes()`(`drivers/base/memory.c:160`,`__weak`;x86 在 `arch/x86/mm/init_64.c:1470` 覆盖)决定。

```c
/* include/linux/memory.h:79 */
struct memory_block {
	unsigned long start_section_nr;
	enum memory_block_state state;	/* serialized by the dev->lock */
	enum mmop online_type;	/* for passing data to online routine */
	int nid;			/* NID for this memory block */
	struct zone *zone;	/* 单一 zone 时指向它,否则 NULL */
	struct device dev;
	struct vmem_altmap *altmap;
	struct memory_group *group;	/* group (if any) for this block */
	struct list_head group_next;	/* next block inside memory group */
	/* ... nr_hwpoison (CONFIG_MEMORY_FAILURE) */
};
```

| 字段 | 含义 |
| ---- | ---- |
| `start_section_nr` | 起始 section 号;块内页数 = `PAGES_PER_SECTION * sections_per_block`(`drivers/base/memory.c:236`),`dev.id = start_section_nr / sections_per_block`(`:696`) |
| `state` / `online_type` | `MEM_ONLINE` / `MEM_GOING_OFFLINE` / `MEM_OFFLINE`(`include/linux/memory.h:69`)/ sysfs 传入的 `enum mmop`,online 后复位为 `MMOP_OFFLINE`(`drivers/base/memory.c:389`) |
| `zone` | online 后记录归属 zone(`drivers/base/memory.c:280`);跨 zone 时为 `NULL`,`valid_zones` 显示 `none`,不可下线 |
| `nid` / `group` / `group_next` | 所属 NUMA 节点(启动期由 `memory_block_add_nid_early()` 补齐)/ 所属 `struct memory_group` 及组内链表 |
| `dev` / `altmap` | 挂在 `memory_subsys` 上的设备(bus 的 `.online`/`.offline` 即 `memory_subsys_online/offline`);memmap_on_memory 时指向本块的 vmemmap 存储,`nr_vmemmap_pages = mem->altmap->free`(`drivers/base/memory.c:304`) |

> v7.3.9 **没有** `end_section_nr`/`nr_vmemmap_pages` 字段:前者由 `sections_per_block` 隐含,后者从 `mem->altmap->free` 现算(`drivers/base/memory.c:304`)。

### 2.2 `enum mmop` 与 `mhp_t` 标志

`enum mmop`(`include/linux/memory_hotplug.h:20`:`MMOP_ONLINE_KERNEL` → ZONE_NORMAL,`MMOP_ONLINE_MOVABLE` → ZONE_MOVABLE,`MMOP_ONLINE` 由内核选 zone)既是 sysfs 写入的 online 类型(`drivers/base/memory.c:32`),也是 `add_memory*()` 的自动上线策略。`mhp_t` 标志(`include/linux/memory_hotplug.h:38-60`):`MHP_MERGE_RESOURCE` 并入相邻 System RAM 资源,`MHP_MEMMAP_ON_MEMORY` memmap 放在新内存自身,`MHP_NID_IS_MGID` 表示 `nid` 实为 memory group id(ACPI 驱动用,`drivers/acpi/acpi_memhotplug.c:169-206`)。

### 2.3 `struct memory_group`、`struct memory_notify`、`struct node_notify`

`struct memory_group`(`include/linux/memory.h:53`,由 `drivers/base/memory.c` 按 mgid 管理,一个内存设备一组块):`nid`/`memory_blocks`(节点与组内块链表)、`present_kernel_pages`/`present_movable_pages`(online 到非 MOVABLE / MOVABLE zone 的页数,`adjust_present_page_count()` 维护,`mm/memory_hotplug.c:1081`)、`is_dynamic`(静态组 `memory_group_register_static()` `drivers/base/memory.c:1113`,动态组 `memory_group_register_dynamic()` `:1143`)、`s.max_pages`/`d.unit_pages`(`auto-movable` 策略据此判断能否 online 到 ZONE_MOVABLE)。

通知链载荷:`struct memory_notify { start_pfn; nr_pages; }`(`include/linux/memory.h:130`)和 `struct node_notify { nid; }`(`include/linux/node.h:135`)。`memory_notify()`(`drivers/base/memory.c:216`)以 `enum memory_block_state` 为 action(`MEM_GOING_ONLINE`/`MEM_ONLINE`/`MEM_CANCEL_ONLINE` 及对应的三个 OFFLINE 事件,`include/linux/memory.h:71-76`)调用阻塞通知链;`node_notify()`(`drivers/base/node.c:130`)是节点级事件(`NODE_ADDING_FIRST_MEMORY`、`NODE_REMOVING_LAST_MEMORY` 等,`include/linux/node.h:139-144`)。

### 2.4 `struct mhp_params` 与 `struct vmem_altmap`

`struct mhp_params`(`include/linux/memory_hotplug.h:68`)只有三个字段:`pgprot`(直接映射页表权限,**必填**,`__add_pages()` 对空值返回 `-EINVAL`,`mm/memory_hotplug.c:393`;热插拔填 `pgprot_mhp(PAGE_KERNEL)`,`:1519`)、`altmap`(可选的 memmap 备用存储,`__add_pages()` 校验 `base_pfn`,`:402`)、`pgmap`(ZONE_DEVICE 的 `dev_pagemap`,普通 System RAM 为 `NULL`)。

v7.3.9 的 `mhp_params` **不含** `nid`,节点号作为独立参数传给 `arch_add_memory(nid, start, size, params)`(`include/linux/memory_hotplug.h:125`)。

`struct vmem_altmap`(`include/linux/memremap.h:21`):`base_pfn..end_pfn` 是新内存块自身范围,`free` 是预留给 memmap 的页数,`alloc`/`align` 由 `altmap_alloc_block_buf()`(`mm/sparse-vmemmap.c:113`)消耗;由 `create_altmaps_and_memory_blocks()` 构造(`mm/memory_hotplug.c:1473-1479`)。

### 2.5 `struct resource`、`struct zone` / `struct pglist_data`:被"拉伸"的目标

`struct resource`(`include/linux/ioport.h:22`):`register_memory_resource()`(`mm/memory_hotplug.c:277`)用 `__request_region(&iomem_resource, ..., IORESOURCE_SYSTEM_RAM | IORESOURCE_BUSY)`(`kernel/resource.c:1375`)占住区间,驱动管理的内存再加 `IORESOURCE_SYSRAM_DRIVER_MANAGED`(`include/linux/ioport.h:64`)。

| 字段 | 定义位置 | 热插拔中的用途 |
| ---- | -------- | -------------- |
| `zone->zone_start_pfn` / `spanned_pages` | `include/linux/mmzone.h:1025`、`:1070` | `zone_set_span()` 在 `span_seqlock`(`:1092`)写侧同时更新(`mm/memory_hotplug.c:483`),读者用 `zone_span_seqbegin()` |
| `zone->present_pages` / `present_early_pages` / `managed_pages` | `include/linux/mmzone.h:1069-1073` | `adjust_present_page_count()` 增减 present(`present_early_pages` 只统计启动期内存,供 `auto-movable`);online/offline 时 `__free_pages_core()`(`mm/page_alloc.c:1617`)/`adjust_managed_page_count()` 增减 managed |
| `zone->nr_isolate_pageblock` / `initialized` | `include/linux/mmzone.h:1087`、`:1095` | 被隔离 pageblock 计数(`zone->lock` 保护,online/offline 手工修正,`mm/memory_hotplug.c:1206`、`:2131`);空 zone 首次 online 时置 `initialized = 1`(`mm/mm_init.c:1373`) |
| `pgdat->node_zones[]`、`nr_zones`、`node_start_pfn`、`node_present_pages`、`node_spanned_pages` | `include/linux/mmzone.h:1486`、`:1495`、`:1517-1519` | 新节点首次 online 前 `hotadd_init_pgdat()` → `free_area_init_core_hotplug()`(`mm/mm_init.c:1477`)初始化为空 zone;`resize_pgdat_range()`/`update_pgdat_span()` 维护范围 |

### 2.6 pageblock 隔离位与隔离模式

v7.3.9 用**独立的 pageblock 位**表示隔离,而不是覆盖 migratetype:`enum pageblock_bits`(`include/linux/pageblock-flags.h:17-28`)在 `CONFIG_MEMORY_ISOLATION` 下多出一位 `PB_migrate_isolate`,`get_pfnblock_migratetype()`(`mm/page_alloc.c:442`)在它置位时返回 `MIGRATE_ISOLATE`(`include/linux/mmzone.h:141`),原始 migratetype 仍保留在 `PB_migrate_*` 位;`set_pageblock_migratetype()`(`mm/page_alloc.c:526`)若被直接要求写 `MIGRATE_ISOLATE` 会 `VM_WARN_ONCE`,要求改用 `set_pageblock_isolate()`,解除隔离时才能把空闲页放回原链表。隔离模式 `enum pb_isolate_mode`(`include/linux/page-isolation.h:50`):`PB_ISOLATE_MODE_MEM_OFFLINE`(下线)、`PB_ISOLATE_MODE_CMA_ALLOC`、`PB_ISOLATE_MODE_OTHER`。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    subgraph ADD["添加 add: 固件/驱动(ACPI / pseries DLPAR / virtio-mem / dax-kmem) → add_memory"]
        A1["register_memory_resource → __try_online_node → arch_add_memory / __add_pages → sparse_add_section<br/>→ create_memory_block_devices (MEM_OFFLINE)"]
    end
    ADD -->|自动上线 或 echo online| ON
    subgraph ON["上线 online"]
        O1["memory_subsys_online → zone_for_pfn_range"] --> O2["online_pages: move_pfn_range_to_zone"]
        O2 --> O3["MEM_GOING_ONLINE → online_pages_range"]
        O3 --> O4["undo_isolate_page_range → MEM_ONLINE"]
    end
    ON -->|echo 0 > online| OFF
    subgraph OFF["下线 offline"]
        F1["memory_subsys_offline"] --> F2["zone_pcp_disable / lru_cache_disable"]
        F2 --> F3["start_isolate_page_range → MEM_GOING_OFFLINE"]
        F3 --> F4["do_migrate_range ↔ test_pages_isolated"]
        F4 -->|全空闲| F5["__offline_isolated_pages → MEM_OFFLINE"]
        F4 -->|有不可移动页| F6["undo_isolate_page_range → MEM_CANCEL_OFFLINE"]
    end
    OFF -->|remove_memory| RM["try_remove_memory"]
```

### 3.2 添加内存:add_memory → __add_memory_resource

```text
add_memory()  mm/memory_hotplug.c:1647 → lock_device_hotplug(); __add_memory()  :1632
  ├─ register_memory_resource(start, size, "System RAM")  :277
  │    mhp_range_allowed()  :1790; __request_region(&iomem_resource, ...)  kernel/resource.c:1375
  └─ add_memory_resource()  :1625 → __add_memory_resource(nid, res, flags, 默认 online_type)  :1516
       ├─ check_hotplug_memory_range(): 按 memory_block_size_bytes() 对齐  :1345;MHP_NID_IS_MGID → group id 转 nid
       ├─ mem_hotplug_begin()  :262; memblock_add_node()  (CONFIG_ARCH_KEEP_MEMBLOCK)
       ├─ __try_online_node(nid, false)  :1308 → hotadd_init_pgdat()  :1272: 所有 zone 初始化为空 + build_all_zonelists()
       ├─ [MHP_MEMMAP_ON_MEMORY 且 mhp_supports_memmap_on_memory()]
       │    → create_altmaps_and_memory_blocks() 逐块建 altmap  :1462;否则走下面两步:
       │    arch_add_memory(nid, start, size, &params)  x86: arch/x86/mm/init_64.c:991:init_memory_mapping(pgprot) 建直接映射
       │      → add_pages() → __add_pages()  :384 → 每 section: sparse_add_section()  mm/sparse-vmemmap.c:885 → section_activate()  :823
       │        → populate_section_memmap()  :682 → __populate_section_memmap()  :549 → vmemmap_populate()  arch/x86/mm/init_64.c:1525
       │    create_memory_block_devices(start, size, nid, NULL, group)  drivers/base/memory.c:860
       ├─ register_memory_blocks_under_node_hotplug() 建 nodeX ↔ memoryN 链接  drivers/base/node.c:863;firmware_map_add_hotplug()  :1594
       ├─ mem_hotplug_done()  :268;MHP_MERGE_RESOURCE → merge_system_ram_resource()  kernel/resource.c:1627
       └─ online_type != MMOP_OFFLINE → walk_memory_blocks(online_memory_block)  :1358 → device_online()
```

旧名字对照(v7.3.9):`grow_zone_span()`/`grow_pgdat_span()` → `resize_zone_range()`(`mm/memory_hotplug.c:715`)/`resize_pgdat_range()`(`:726`);`zone_grow()` → `init_currently_empty_zone()`(`mm/mm_init.c:1373`);`sparse_add_one_section()` → `sparse_add_section()`(`mm/sparse-vmemmap.c:885`;`MEMORY_HOTPLUG` 依赖 `SPARSEMEM_VMEMMAP`,`mm/Kconfig:517`);`node_set_state(nid, N_MEMORY)` 在 `online_pages()` 设置(`:1223`)。块大小 `MIN_MEMORY_BLOCK_SIZE = 1UL << SECTION_SIZE_BITS`(`include/linux/memory.h:25`,x86_64 为 128 MiB;启动内存 ≥ 64 GiB 时 x86 可放大到 2 GiB,`arch/x86/mm/init_64.c:1410-1413`),`memory_dev_init()` 换算 `sections_per_block`(`drivers/base/memory.c:961`)。

### 3.3 上线:sysfs → memory_subsys_online → online_pages

```text
echo online > /sys/devices/system/memory/memoryN/online        drivers/base/core.c:2871(online_store)
echo online_kernel > /sys/devices/system/memory/memoryN/state   drivers/base/memory.c:404(state_store)
  → lock_device_hotplug_sysfs(); device_online(&mem->dev)  drivers/base/core.c:4307
  → memory_subsys_online()  drivers/base/memory.c:373
  → memory_block_change_state(mem, MEM_ONLINE, MEM_OFFLINE)  :355 → memory_block_online()  :233
     ├─ zone_for_pfn_range(online_type, nid, group, start_pfn, nr_pages)  mm/memory_hotplug.c:1061
     │    KERNEL → default_kernel_zone_for_pfn()  :910;MOVABLE → ZONE_MOVABLE;auto-movable → auto_movable_zone_for_pfn()  :976;否则 default_zone_for_pfn()  :1037
     ├─ nr_vmemmap_pages = mem->altmap->free → mhp_init_memmap_on_memory()  :1102
     ├─ mem_hotplug_begin(); online_pages(pfn, nr_pages, zone, group)  mm/memory_hotplug.c:1156
     │  ├─ move_pfn_range_to_zone(zone, pfn, nr_pages, NULL, MIGRATE_MOVABLE, true)  :760
     │  │    init_currently_empty_zone() → resize_zone_range()/resize_pgdat_range()
     │  │    → memmap_init_range(MEMINIT_HOTPLUG): 每页 PageOffline,pageblock 置 MOVABLE + isolate 位
     │  ├─ node_notify(NODE_ADDING_FIRST_MEMORY)  节点首次有内存;memory_notify(MEM_GOING_ONLINE)
     │  ├─ zone->nr_isolate_pageblock += nr_pages / pageblock_nr_pages
     │  ├─ online_pages_range()  :670 → generic_online_page()  :664 → __free_pages_core(MEMINIT_HOTPLUG)  mm/page_alloc.c:1617
     │  │      __ClearPageOffline; set_page_count(0); adjust_managed_page_count(+n);online_mem_sections()
     │  ├─ adjust_present_page_count()  :1081;node_set_state(N_MEMORY / N_NORMAL_MEMORY);build_all_zonelists(NULL)  mm/page_alloc.c:6177
     │  ├─ undo_isolate_page_range(pfn, pfn + nr_pages)  mm/page_isolation.c:564  真正放行
     │  └─ shuffle_zone(); init_per_zone_wmark_min(); kswapd_run(); kcompactd_run();memory_notify(MEM_ONLINE)
     └─ 成功: mem->state = MEM_ONLINE, mem->zone = zone;失败: remove_pfn_range_from_zone()
```

锁的层次:`device_hotplug_lock`(`drivers/base/core.c:2411`)串行化 online/offline 请求;`mem_hotplug_lock`(`DEFINE_STATIC_PERCPU_RWSEM`,`mm/memory_hotplug.c:211`)写侧排斥 `get_online_mems()` 读者;v7.3.9 的 `mm/memory_hotplug.c` 不再直接调用 `pgdat_resize_lock()`(`include/linux/memory_hotplug.h:240`,仅延迟页初始化路径使用,`mm/mm_init.c:2049`)。

### 3.4 下线:offline_pages 与迁移循环

```text
echo 0 > /sys/devices/system/memory/memoryN/online   (或 echo offline > state)
  → device_offline(&mem->dev)  drivers/base/core.c:4269 → memory_subsys_offline()  drivers/base/memory.c:394
  → memory_block_change_state(mem, MEM_OFFLINE, MEM_ONLINE): state = MEM_GOING_OFFLINE → memory_block_offline()  drivers/base/memory.c:289
  → mem_hotplug_begin(); offline_pages(start_pfn + nr_vmemmap_pages, ..., mem->zone, mem->group)  mm/memory_hotplug.c:1978
     ├─ 含洞的块 → -EINVAL;zone_pcp_disable(zone)  mm/page_alloc.c:7789;lru_cache_disable()  mm/folio.c:966
     ├─ start_isolate_page_range(start_pfn, end_pfn, PB_ISOLATE_MODE_MEM_OFFLINE)  mm/page_isolation.c:514
     ├─ node_notify(NODE_REMOVING_LAST_MEMORY);memory_notify(MEM_GOING_OFFLINE)  驱动可放掉 PageOffline 页引用
     ├─ do {
     │    signal_pending → -EINTR
     │    scan_movable_pages(pfn, end_pfn, &pfn)  :1815:找到 LRU/可迁移页 → do_migrate_range()  :1869
     │      → migrate_pages(MIGRATE_SYNC)  mm/migrate.c:2180;遇到 PageSlab / 被引用的 PageOffline → -EBUSY
     │  } while (!ret);   ret == -ENOENT 表示再无可迁移页
     ├─ dissolve_free_hugetlb_folios()  mm/hugetlb.c:2061
     ├─ test_pages_isolated(start_pfn, end_pfn, PB_ISOLATE_MODE_MEM_OFFLINE)  mm/page_isolation.c:636
     } while (ret);   仍有非空闲页则再来一轮迁移
     ├─ __offline_isolated_pages(start_pfn, end_pfn)  mm/page_alloc.c:7831:offline_mem_sections(); 从 MIGRATE_ISOLATE 链表 del_page_from_free_list()
     ├─ zone->nr_isolate_pageblock -= nr_pages / pageblock_nr_pages;lru_cache_enable(); zone_pcp_enable(zone)
     ├─ adjust_managed_page_count(-managed_pages); adjust_present_page_count(-nr_pages); init_per_zone_wmark_min()
     ├─ 必要时 node_clear_state(N_NORMAL_MEMORY / N_MEMORY);zone 变空: zone_pcp_reset(); build_all_zonelists(NULL)
     ├─ memory_notify(MEM_OFFLINE);节点无内存: kcompactd_stop(); kswapd_stop()
     └─ remove_pfn_range_from_zone()  :558 → shrink_zone_span()  :494, update_pgdat_span()
     成功: mem->zone = NULL, mem->state = MEM_OFFLINE
     失败: undo_isolate_page_range(); memory_notify(MEM_CANCEL_OFFLINE); 恢复 pcp/lru cache
```

### 3.5 页块隔离:start_isolate_page_range → set_migratetype_isolate

```text
start_isolate_page_range(start_pfn, end_pfn, mode)  mm/page_isolation.c:514
  ├─ isolate_single_pageblock(首块, mode, false, false)  :328;末尾块: (isolate_end, mode, true, skip)  范围先取整到 pageblock
  │    先隔离边界块,再检查 [MAX_ORDER 对齐起点, boundary) 内是否有跨界空闲大块/复合页:空闲大块拆分,在用复合页 → -EBUSY
  └─ 中间每个 pageblock: __first_valid_page() 后 set_migratetype_isolate(page, mode, start_pfn, end_pfn)  :180
       zone->lock 下已是 isolate → -EBUSY;has_unmovable_pages(交集, mode)  :142 → page_is_unmovable()  :19:
         PageReserved / PageSlab / 非 LRU 且无 movable_ops → 不可移动;ZONE_MOVABLE 中除 reserved 外视为可移动;MEM_OFFLINE 模式下 HWPoison、PageOffline 可跳过
       pageblock_isolate_and_move_free_pages()  mm/page_alloc.c:2183 → __move_freepages_block_isolate()  :2131:拆分跨界 buddy,
         空闲页移到 MIGRATE_ISOLATE 链表,set_pageblock_isolate(),zone->nr_isolate_pageblock++
  任一步失败: undo_isolate_page_range()  :564 → unset_migratetype_isolate()  :230
test_pages_isolated()  :636:每个 pageblock 都是 MIGRATE_ISOLATE 且 zone->lock 下每页 PageBuddy(__test_page_isolated_in_pageblock  :588)
```

### 3.6 vmemmap 与 altmap:memmap_on_memory

默认 `struct page` 数组从**已有内存**分配,热插拔大量内存时可能因 ZONE_NORMAL 不足而失败;`MHP_MEMMAP_ON_MEMORY` 让 memmap 改从**新内存块自身的开头**分配。`mhp_supports_memmap_on_memory()`(`mm/memory_hotplug.c:1378`,开关 `memory_hotplug.memmap_on_memory=[Y|N|force]`,`:79`)要求 vmemmap 页对齐、memmap 页数 pageblock 对齐且 PMD 对齐(`:55`、`:60`、`:1367`);`create_altmaps_and_memory_blocks()`(`:1462`)逐块构造 `struct vmem_altmap { base_pfn, end_pfn, .free = ... }`,经 x86 `vmemmap_populate()`(`arch/x86/mm/init_64.c:1525`)→ `vmemmap_populate_hugepages()`(`mm/sparse-vmemmap.c:404`)→ `altmap_alloc_block_buf()`(`:113`)从新内存取页,altmap 存入 `mem->altmap`;online 时 `mhp_init_memmap_on_memory()`(`:1102`)先把这段 vmemmap 页以 `MIGRATE_UNMOVABLE` 挂到 zone,再对剩余范围 `online_pages()`。

### 3.7 移除:remove_memory 与 offline_and_remove_memory

`remove_memory()`(`mm/memory_hotplug.c:2391`)→ `try_remove_memory()`(`:2314`):`walk_memory_blocks(check_memblock_offlined_cb)` 确认所有块为 `MEM_OFFLINE`;有 altmap 走 `remove_memory_blocks_and_altmaps()`(`:1434`),否则 `remove_memory_block_devices()` + `arch_remove_memory()`(x86:`arch/x86/mm/init_64.c:1275` → `__remove_pages()`(`mm/memory_hotplug.c:605`)→ `sparse_remove_section()` `mm/sparse-vmemmap.c:919`);最后 `release_mem_region_adjustable()`(`kernel/resource.c:1507`),节点已空时 `try_offline_node()`(`mm/memory_hotplug.c:2261`)注销节点。`offline_and_remove_memory()`(`:2456`)→ `offline_and_remove_memory_ranges()`(`:2484`):Phase 1 `walk_memory_blocks(try_offline_memory_block)` 下线全部块,失败则 `try_reonline_memory_block()`(`:2432`)回滚;Phase 2 才 `try_remove_memory()`。

## 4. 关键代码走读

### 4.1 `mm/memory_hotplug.c:1516(__add_memory_resource)`

```c
	struct mhp_params params = { .pgprot = pgprot_mhp(PAGE_KERNEL) };
	mem_hotplug_begin();		/* ... memblock_add_node(); __try_online_node(nid, false) */

	if ((mhp_flags & MHP_MEMMAP_ON_MEMORY) &&
	    mhp_supports_memmap_on_memory()) {
		ret = create_altmaps_and_memory_blocks(nid, group, start, size);
		if (ret)
			goto error;
	} else {
		ret = arch_add_memory(nid, start, size, &params);
		if (ret < 0)
			goto error;

		/* create memory block devices after memory was added */
		ret = create_memory_block_devices(start, size, nid, NULL, group);
		if (ret) {
			arch_remove_memory(start, size, params.altmap, NULL);
			goto error;
		}
	}
	/* ... firmware_map_add_hotplug(); mem_hotplug_done() */
	if (online_type != MMOP_OFFLINE)
		walk_memory_blocks(start, size, &online_type, online_memory_block);
```

逐点解释:

1. `params.pgprot` 一开始就填好 `pgprot_mhp(PAGE_KERNEL)`,这是 `__add_pages()` 的硬性要求(`mm/memory_hotplug.c:393`);`altmap` 仅在 memmap_on_memory 分支逐块设置。`__try_online_node(nid, false)` 返回 1 表示节点原本 offline、刚被 `hotadd_init_pgdat()` 填充了空 zone,随后 `node_set_online()` + `register_node()` 创建 `nodeN` 设备。
2. 两个分支都是"先建 memmap,再建 memory block 设备",设备初始状态 `MEM_OFFLINE`(`drivers/base/memory.c:875`);自动上线放在 `mem_hotplug_done()` **之后**,因为 `device_online()` → `memory_block_online()` 会自己 `mem_hotplug_begin()`;`online_type` 来自 `mhp_get_default_online_type()`(`:226`,由 Kconfig 或 `auto_online_blocks`/`memhp_default_state=` 决定)。

### 4.2 `mm/memory_hotplug.c:1156(online_pages)`

```c
	/* associate pfn range with the zone */
	move_pfn_range_to_zone(zone, pfn, nr_pages, NULL, MIGRATE_MOVABLE,
			       true);
	/* ... node_notify(NODE_ADDING_FIRST_MEMORY); memory_notify(MEM_GOING_ONLINE) */

	spin_lock_irqsave(&zone->lock, flags);
	zone->nr_isolate_pageblock += nr_pages / pageblock_nr_pages;
	spin_unlock_irqrestore(&zone->lock, flags);

	online_pages_range(pfn, nr_pages);	/* ... adjust_present_page_count(); node_set_state(); build_all_zonelists() */

	/* Basic onlining is complete, allow allocation of onlined pages. */
	undo_isolate_page_range(pfn, pfn + nr_pages);
	/* ... shuffle_zone(); init_per_zone_wmark_min(); kswapd_run(); kcompactd_run() */
	memory_notify(MEM_ONLINE, &mem_arg);
	return 0;
```

逐点解释:

1. `move_pfn_range_to_zone()`(`mm/memory_hotplug.c:760`)是"把一段 PFN 挂到 zone 上"的公共步骤:zone 为空时 `init_currently_empty_zone()`,`resize_zone_range()`/`resize_pgdat_range()` 撑大范围(`zone_set_span()` 用 `span_seqlock` 防撕裂,`:483`),最后 `memmap_init_range(..., MEMINIT_HOTPLUG, MIGRATE_MOVABLE, isolate=true)`(`mm/mm_init.c:847`):每页 `__SetPageOffline()`,pageblock 置 `MIGRATE_MOVABLE` + `PB_migrate_isolate`——页先以隔离状态挂到 zone,不会被立刻分配。
2. 两次通知:节点级 `NODE_ADDING_FIRST_MEMORY`(SLUB 据此为节点建立缓存)和块级 `MEM_GOING_ONLINE`(KASAN、page_ext、kcore 等在此准备);任一返回 `notifier_from_errno()` 即 `goto failed_addition`;`nr_isolate_pageblock` 先加后减,与 `undo_isolate_page_range()` 配平。
3. `online_pages_range()`(`:670`)按 `min(MAX_PAGE_ORDER, __ffs(pfn))` 切块,调 `online_page_callback`(默认 `generic_online_page`,`:664`)→ `__free_pages_core(page, order, MEMINIT_HOTPLUG)`(`mm/page_alloc.c:1617`):清 `PageOffline`、引用计数归零、`adjust_managed_page_count(+n)`,页进入 **`MIGRATE_ISOLATE`** 链表;`online_mem_sections()` 之后 `pfn_to_online_page()` 才返回有效页。
4. 真正"放行"是 `undo_isolate_page_range()`:把页从 `MIGRATE_ISOLATE` 链表搬到 `MIGRATE_MOVABLE` 链表尾部,清 `PB_migrate_isolate`;随后重算水位、拉起 kswapd/kcompactd,最后发 `MEM_ONLINE`;失败路径发 `MEM_CANCEL_ONLINE` 并缩回 zone 范围。

### 4.3 `mm/page_isolation.c:180(set_migratetype_isolate)`

```c
	if (PageUnaccepted(page))
		accept_page(page);

	scoped_guard(spinlock_irqsave, &zone->lock) {
		/* ... 已是 isolate 则说明有人抢先,返回 -EBUSY */
		if (is_migrate_isolate_page(page))
			return -EBUSY;

		/* Pass the intersection of [start_pfn, end_pfn) and the page's
		 * pageblock to avoid redundant checks. */
		check_unmovable_start = max(page_to_pfn(page), start_pfn);
		check_unmovable_end = min(pageblock_end_pfn(page_to_pfn(page)),
					  end_pfn);

		unmovable = has_unmovable_pages(check_unmovable_start,
				check_unmovable_end, mode);
		if (!unmovable) {
			if (!pageblock_isolate_and_move_free_pages(zone, page))
				return -EBUSY;
			zone->nr_isolate_pageblock++;
			return 0;
		}
	}
	/* ... MEM_OFFLINE 模式下在锁外 dump_page(unmovable, "unmovable page") */

	return -EBUSY;
```

逐点解释:

1. `PageUnaccepted()`(TDX/SNX 未接受的内存)必须先 `accept_page()`;整个检查与修改都在 `zone->lock` 里,与伙伴系统对 `free_area` 的操作互斥,`is_migrate_isolate_page()` 为真直接 `-EBUSY`(并发隔离重叠范围的互斥);只扫描交集是因为 CMA 可能只隔离半个块。
2. `has_unmovable_pages()`(`:142`)→ `page_is_unmovable()`(`:19`):`PageReserved`、`PageSlab`、不在 LRU 且没有 movable_ops 的页都算不可移动;`ZONE_MOVABLE` 里的非 reserved 页视为可移动;`PB_ISOLATE_MODE_MEM_OFFLINE` 下 `PageHWPoison` 与 `PageOffline` 页被放行,后者让驱动能在 `MEM_GOING_OFFLINE` 放掉引用。
3. 调用者 `start_isolate_page_range()`(`:514`)先对首尾 pageblock 调 `isolate_single_pageblock()`(`:328`),处理横跨边界的空闲大块/复合页,再对中间的块逐个调用本函数,任一失败则 `undo_isolate_page_range()` 回滚。

### 4.4 `mm/memory_hotplug.c:1978(offline_pages)`

```c
	zone_pcp_disable(zone);
	lru_cache_disable();

	/* set above range as isolated */
	ret = start_isolate_page_range(start_pfn, end_pfn,
				       PB_ISOLATE_MODE_MEM_OFFLINE);
	/* 失败 → reason = "failure to isolate range"; goto failed_removal_pcplists_disabled */
	/* ... node_notify(NODE_REMOVING_LAST_MEMORY); memory_notify(MEM_GOING_OFFLINE) */
	do {
		pfn = start_pfn;
		do {
			/* ... signal_pending(current) → -EINTR; cond_resched() */
			ret = scan_movable_pages(pfn, end_pfn, &pfn);
			if (!ret) {
				/* TODO: fatal migration failures should bail out */
				do_migrate_range(pfn, end_pfn);
			}
		} while (!ret);

		/* ret != -ENOENT → reason = "unmovable page"; goto failed_removal_isolated */
		/* ... dissolve_free_hugetlb_folios(); test_pages_isolated(..., PB_ISOLATE_MODE_MEM_OFFLINE) */
	} while (ret);

	/* Mark all sections offline and remove free pages from the buddy. */
	managed_pages = __offline_isolated_pages(start_pfn, end_pfn);
	zone->nr_isolate_pageblock -= nr_pages / pageblock_nr_pages;
	lru_cache_enable(); zone_pcp_enable(zone);
```

逐点解释:

1. 前置检查:范围 pageblock/section 对齐、无洞(`walk_system_ram_range()` 计数等于 `nr_pages`)、首尾页同属一个 zone;`zone_pcp_disable()`/`lru_cache_disable()` 排空并关闭 PCP 与 LRU 缓存,否则刚隔离的页可能仍留在 per-CPU 结构里被分配或被迁移路径漏掉。
2. 外层 `do { } while (ret)` 是"迁移 → 检查"的重试循环:内层用 `scan_movable_pages()` 找 LRU 页、hugetlb、带 movable_ops 的页并 `do_migrate_range()` 迁走(`mm/migrate.c:2180(migrate_pages)`,`MIGRATE_SYNC`),直到返回 `-ENOENT`;遇到 `PageSlab` 或被引用的 `PageOffline` 页则 `-EBUSY`,以 "unmovable page" 失败——offline 不会主动 `shrink_slab()`,slab 页是常见失败原因;信号可中断(`-EINTR`)。
3. hugetlb 空闲大页必须在 `__offline_isolated_pages()` 之前溶解,否则 `test_pages_isolated()` 会一直失败;`__offline_isolated_pages()`(`mm/page_alloc.c:7831`)在 `zone->lock` 下 `offline_mem_sections()` 并把 `MIGRATE_ISOLATE` 链表上的页 `del_page_from_free_list()`,返回实际交给过 buddy 的页数(排除 `PageOffline`)。
4. 之后**不**解除 pageblock 隔离,只修正 `nr_isolate_pageblock`——下次 online 时 `move_pfn_range_to_zone(..., isolate_pageblock=true)` 重新初始化并复原(`mm/memory_hotplug.c:2126-2131`);失败路径 `failed_removal_isolated` 才 `undo_isolate_page_range()` 并发 `MEM_CANCEL_OFFLINE`。

### 4.5 `mm/memory_hotplug.c:2403(try_offline_memory_block)`

```c
	enum mmop online_type = MMOP_ONLINE_KERNEL;
	uint8_t **online_types = arg;

	page = pfn_to_online_page(section_nr_to_pfn(mem->start_section_nr));
	if (page && page_zonenum(page) == ZONE_MOVABLE)
		online_type = MMOP_ONLINE_MOVABLE;

	rc = device_offline(&mem->dev);
	/* Default is MMOP_OFFLINE - change it only if offlining succeeded,
	 * so try_reonline_memory_block() can do the right thing. */
	if (!rc)
		**online_types = online_type;

	(*online_types)++;
	return rc < 0 ? rc : 0;	/* Ignore if already offline. */
```

逐点解释:

1. 它是 `offline_and_remove_memory_ranges()`(`:2484`)Phase 1 经 `walk_memory_blocks()` 调用的回调,`arg` 是指向预分配 `online_types[]` 的游标。下线前先"记住"块原来属于 `ZONE_MOVABLE` 还是内核 zone(块未上线时 `pfn_to_online_page()` 返回 `NULL`,保持默认 `MMOP_ONLINE_KERNEL`);`device_offline()`(`drivers/base/core.c:4269`)对已 offline 的块返回 1,`rc < 0 ? rc : 0` 把它折叠成成功;只有真正下线成功才把原类型写入数组,`try_reonline_memory_block()`(`:2432`)据此只回滚被本次操作改变的块;任一块失败则 Phase 2 不执行。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 作用 |
| ---- | ---- | ---- |
| `CONFIG_MEMORY_HOTPLUG` | `mm/Kconfig:514` | 总开关;`select MEMORY_ISOLATION`,`depends on SPARSEMEM_VMEMMAP`、`ARCH_ENABLE_MEMORY_HOTPLUG`、`64BIT`;关闭后相关接口为空桩(`include/linux/memory.h:151-178`) |
| `CONFIG_ARCH_ENABLE_MEMORY_HOTPLUG` | `mm/Kconfig:510` | 由架构 `select`:x86 `if X86_64`(`arch/x86/Kconfig:71`)、arm64(`arch/arm64/Kconfig:18`)、riscv `if SPARSEMEM_VMEMMAP`(`arch/riscv/Kconfig:23`) |
| `CONFIG_MEMORY_HOTREMOVE` | `mm/Kconfig:582` | 允许下线与移除,`select MIGRATION`;关闭后 `offline_pages()`/`remove_memory()` 返回 `-EINVAL`/`-EBUSY`(`include/linux/memory_hotplug.h:263` 的 `#else` 桩) |
| `CONFIG_MEMORY_ISOLATION` | `mm/Kconfig:500` | 启用 `PB_migrate_isolate` 位与 `mm/page_isolation.c` 的实际逻辑;`MEMORY_HOTPLUG` 自动选中 |
| `CONFIG_SPARSEMEM_VMEMMAP` | `mm/Kconfig:456` | vmemmap 内存模型,`MEMORY_HOTPLUG` 的硬依赖(`sparse_add_section()` 位于 `mm/sparse-vmemmap.c`) |
| `CONFIG_MHP_MEMMAP_ON_MEMORY` | `mm/Kconfig:586` | `def_bool y`,`depends on ARCH_MHP_MEMMAP_ON_MEMORY_ENABLE`(`:592`;x86、arm64 选中) |
| `CONFIG_MHP_DEFAULT_ONLINE_TYPE_{OFFLINE,ONLINE_AUTO,ONLINE_KERNEL,ONLINE_MOVABLE}` | `mm/Kconfig:546-567` | 四选一,决定 `mhp_get_default_online_type()`(`:226`)的默认值,默认 `offline` |
| `CONFIG_ARCH_MEMORY_PROBE` | `arch/x86/Kconfig:1573` | 暴露 `/sys/devices/system/memory/probe`(仅测试) |
| `CONFIG_MEMORY_FAILURE` / `CONFIG_CRASH_HOTPLUG` | `mm/Kconfig:765` / `kernel/Kconfig.kexec:147` | 前者启用 `nr_hwpoison` 与 `soft/hard_offline_page`(有毒页的块拒绝 online,`drivers/base/memory.c:242`);后者暴露 `crash_hotplug` 属性(`:557`) |

v7.3.9 已无 `CONFIG_MEMORY_HOTPLUG_DEFAULT_ONLINE`(由 `MHP_DEFAULT_ONLINE_TYPE_*` 取代)和 `CONFIG_ARCH_ENABLE_MEMORY_HOTREMOVE`。

### 5.2 运行期开关

| 开关 | 位置 | 取值与效果 |
| ---- | ---- | ---------- |
| `auto_online_blocks`、`memhp_default_state=` | `/sys/devices/system/memory/`(rw)、内核命令行 | `offline`(默认)/`online`/`online_kernel`/`online_movable`;新增块自动按此上线(`drivers/base/memory.c:540-549`、`mm/memory_hotplug.c:251(setup_memhp_default_state)`) |
| `movable_node` | 内核命令行 | `movable_node_enabled = true`(`:1959`);`contig-zones` 下范围不属于/跨越 zone 时选 `ZONE_MOVABLE`(`default_zone_for_pfn()`,`:1037`) |
| `memory_hotplug.online_policy` | `/sys/module/memory_hotplug/parameters/` | `contig-zones`(默认,保持 zone 连续)或 `auto-movable`(按比例尽量 online 到 `ZONE_MOVABLE`,`auto_movable_zone_for_pfn()` `:976`);定义于 `:172` |
| `memory_hotplug.auto_movable_ratio`、`auto_movable_numa_aware` | 同上 | `auto-movable` 的 MOVABLE:KERNEL_EARLY 上限百分比(默认 301,`:185`)与是否按节点统计(默认 true,`:195`) |
| `memory_hotplug.memmap_on_memory` | 同上 / `memory_hotplug.memmap_on_memory=` | `Y`/`N`/`force`;`force` 把 vmemmap 页数向上取整到 pageblock,可能浪费内存(`:79-120`) |
| `block_size_bytes` (ro)、`probe` (wo) | `/sys/devices/system/memory/` | 所有块的大小(`drivers/base/memory.c:521`);手工探测一个块,`CONFIG_ARCH_MEMORY_PROBE`(`:572(probe_store)`) |
| `memoryN/online` | `/sys/devices/system/memory/memoryN/` (rw) | `0/1` 简化接口,底层 `device_offline()`/`device_online()`(`drivers/base/core.c:2860-2889`) |
| `memoryN/state` | 同上 (rw) | 写 `online*`/`offline`;读 `online`/`offline`/`going-offline`(`drivers/base/memory.c:404`、`:188`) |
| `memoryN/valid_zones` | 同上 (ro) | online 时显示归属 zone(`none` 表示跨 zone 不可下线);offline 时显示可选 zone(`drivers/base/memory.c:475`) |
| `memoryN/phys_device`、`phys_index`、`removable` | 同上 (ro) | 遗留接口:s390x 存储增量 / 块序号 / 是否支持 offlining(`drivers/base/memory.c:450`) |
| `memoryN/nodeX` ↔ `nodeX/memoryN` | 符号链接 | 块与节点的归属(`drivers/base/node.c:783`);v7.3.9 的 memory block **没有** `numa_node` 属性文件(仅 platform 设备有,`drivers/base/platform.c:1393`) |
| `/proc/iomem`、`/proc/zoneinfo` | proc (ro) | System RAM 资源;zone 的 `spanned/present/managed` 页数(`kernel/resource.c:164`、`mm/vmstat.c:1877`) |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    HP["mm/memory_hotplug.c"] -->|arch_add_memory / vmemmap_populate| SP["mm/sparse-vmemmap.c"]
    HP -->|__add_pages / __free_pages_core| PA["mm/page_alloc.c<br/>buddy: zone/pgdat/free_area/pageblock flags"]
    HP -->|start/undo_isolate_page_range| PI["mm/page_isolation.c"]
    PI -->|pageblock_isolate_and_move_free_pages| PA
    HP -->|scan_movable_pages / do_migrate_range| MG["mm/migrate.c"]
    MG -->|alloc_migration_target| PA
    HP -->|device_online / bus callback; nodeX ↔ memoryN 链接| DV["drivers/base/memory.c, core.c, node.c<br/>memory_block 设备模型 / sysfs"]
    HP -->|memory_notify / node_notify| NB["kasan / page_ext / kcore / slub / virtio-mem / balloon 驱动"]
    FW["ACPI / pseries / virtio-mem / dax-kmem; kernel/cpu.c cpu_up()"] -->|add_memory / remove_memory / try_online_node| HP
```

| 对端模块 | 关系 | 关键接口 | 相关文档 |
| -------- | ---- | -------- | -------- |
| 伙伴系统 `mm/page_alloc.c` | online 把页交给 buddy,offline 收回;隔离期间页挂在 `MIGRATE_ISOLATE` 链表;zone/pgdat 范围与 `present/managed_pages` 被改写 | `__free_pages_core()`、`__offline_isolated_pages()`、`pageblock_isolate_and_move_free_pages()`、`build_all_zonelists()` | [12-mm-buddy.md](./12-mm-buddy.md) |
| 页迁移 `mm/migrate.c`、页隔离 `mm/page_isolation.c` | offline 时把 LRU 页、hugetlb、可移动驱动页迁到其它节点(`alloc_migration_target()` 从 `N_MEMORY` 节点分配);pageblock 隔离与 CMA(`alloc_contig_range`)共用,靠 `enum pb_isolate_mode` 区分语义 | `migrate_pages()`、`alloc_migration_target()`、`isolate_folio_to_list()`、`start_isolate_page_range()`、`undo_isolate_page_range()`、`test_pages_isolated()` | [45-mm-migration.md](./45-mm-migration.md) |
| sparsemem/vmemmap `mm/sparse-vmemmap.c`、页表 `arch/x86/mm/init_64.c` | 添加阶段按 section 建立 `mem_section`、填 vmemmap 页表,`arch_add_memory()` 先建直接映射再 `add_pages()`,altmap 决定 vmemmap 数据页来源;移除阶段 `sparse_remove_section()` | `sparse_add_section()`、`section_activate()`、`arch_add_memory()`、`vmemmap_populate()` | [47-mm-early-memory.md](./47-mm-early-memory.md)、[11-mm-page-table.md](./11-mm-page-table.md) |
| LRU `mm/folio.c`、`mm/vmscan.c`;SLUB `mm/slub.c` | offline 前 `lru_cache_disable()` 冻结 LRU 缓存,迁移用 `folio_isolate_lru()` 摘页,online 后拉起 kswapd/kcompactd;SLUB 在 `node_notify()` 时建立/回收节点缓存,slab 页不可迁移是 offline 失败的常见原因 | `lru_cache_disable()`、`kswapd_run()`、`kcompactd_run()`、`slab_memory_callback()` | [14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[13-mm-slub.md](./13-mm-slub.md) |
| NUMA `drivers/base/node.c`、启动初始化 / CPU 热插拔 | 新节点 `register_node()`,块与节点互建 sysfs 链接,`node_set_state(N_MEMORY/N_NORMAL_MEMORY)`;`driver_init()` → `memory_dev_init()` 为启动期 section 建块;`cpu_up()` 先 `try_online_node()`,让无内存节点也能上线 CPU | `register_node()`、`register_memory_blocks_under_node_hotplug()`、`memory_dev_init()`、`try_online_node()` | [44-mm-numa.md](./44-mm-numa.md)、[../boot/03-init.md](../boot/03-init.md) |
| 固件/驱动 | ACPI 内存设备、ppc64 DLPAR、virtio-mem、dax/kmem、balloon 驱动调用 `add_memory*()`/`remove_memory()`/`offline_and_remove_memory()`;balloon 在 `MEM_GOING_OFFLINE` 释放 `PageOffline` 页引用 | `add_memory()`、`add_memory_driver_managed()`、`register_memory_notifier()` | [../driver/28-acpi-enumeration.md](../driver/28-acpi-enumeration.md)、[../driver/27-devicetree.md](../driver/27-devicetree.md) |

## 7. 参考资料

- `Documentation/admin-guide/mm/memory-hotplug.rst` — 用户视角指南:粒度、阶段、ACPI 通知、sysfs、命令行/模块参数
- `Documentation/core-api/memory-hotplug.rst` — 面向驱动开发者的 `memory_notify()` / `node_notify()` 说明
- `Documentation/ABI/testing/sysfs-devices-memory`、`Documentation/admin-guide/kernel-parameters.txt` — `/sys/devices/system/memory/*` 的 ABI;`memhp_default_state=`、`movable_node`、`memory_hotplug.memmap_on_memory`
- `Documentation/mm/memory-model.rst`、`Documentation/mm/physical_memory.rst`、`Documentation/mm/page_migration.rst`、`Documentation/mm/numa.rst` — SPARSEMEM/VMEMMAP 与子 section 热插拔、zone 页数语义、页迁移、NUMA
- `Documentation/driver-api/cxl/linux/memory-hotplug.rst`、`Documentation/translations/zh_CN/core-api/memory-hotplug.rst` — CXL 内存热插拔流程;核心文档中文翻译
- 相关文档:[12-mm-buddy.md](./12-mm-buddy.md)、[45-mm-migration.md](./45-mm-migration.md)、[47-mm-early-memory.md](./47-mm-early-memory.md)、[11-mm-page-table.md](./11-mm-page-table.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[../boot/03-init.md](../boot/03-init.md)
