# 47 早期内存管理:memblock 与 sparsemem

> **对应源码**:`mm/memblock.c`、`mm/sparse.c`、`mm/sparse-vmemmap.c`、`mm/mm_init.c`、`mm/numa_memblks.c`、`include/linux/memblock.h`、`include/linux/mmzone.h`
> **内核版本**:v7.3.9

## 1. 概述

内核进入 `start_kernel()` → `setup_arch()` 时伙伴系统和 slab 都还不存在,但此刻已经必须知道**哪些物理地址是可用的 RAM、哪些已被固件或内核镜像占用**,并**在伙伴系统就绪之前为页表、pgdat、memmap 等大块内存提供分配来源**。memblock(逻辑内存块,logical memory blocks)就是这段窗口期的"物理内存登记簿 + 分配器":用两张有序区间表 `memory`(可用)/`reserved`(已占用)描述物理内存布局,并提供 `memblock_add()`/`memblock_reserve()`/`memblock_alloc()`/`memblock_free()` 接口。

sparsemem(稀疏内存模型)解决的是另一个正交问题——"PFN → `struct page`"的映射。它把物理地址空间切成等大的 section(区段,x86_64 为 128 MiB),只为实际存在的 section 分配 memmap,既适配有空洞的物理布局,也是内存热插拔的粒度基础;`CONFIG_SPARSEMEM_VMEMMAP` 进一步用页表把全部 memmap 映射到 `VMEMMAP_START` 起的连续虚拟区,使 `pfn_to_page()` 退化为一次加法。

两者的交点在 `mm/mm_init.c`:v7.3.9 把过去的 `mm_init()` 拆成了 `mm_core_init_early()`(`init/main.c:1023`,紧随 `setup_arch()`——建 zone/pgdat、`sparse_init()` 分配 memmap、`memmap_init()` 逐页初始化)和 `mm_core_init()`(`init/main.c:1062`——`build_all_zonelists()` 之后由 `memblock_free_all()` 把 `memory − reserved` 的页按最大对齐块交给伙伴系统,再由架构的 `mem_init()` 收尾)。内存图来源:x86 走 e820(`e820__memory_setup()`),DT 平台走 `early_init_dt_scan_memory()`。

| 层次 | 组件 | 职责 |
| ---- | ---- | ---- |
| 内存图入口 | `arch/x86/kernel/e820.c`、`drivers/of/fdt.c` | e820 表 / DT `/memory` 节点 → `memblock_add()`/`memblock_reserve()`;处理 `mem=`/`memmap=` |
| memblock 核心 | `mm/memblock.c`、`include/linux/memblock.h` | 登记/合并/切分物理内存区间;启动期分配器;把空闲页交给伙伴系统 |
| sparsemem / vmemmap | `mm/sparse.c`、`mm/sparse.h`、`mm/sparse-vmemmap.c`、`include/linux/mmzone.h` | `mem_section` 两级数组、`section_mem_map` 编码、按 section 分配 memmap/usemap;PMD 大页映射 memmap 到 `VMEMMAP_START` |
| 节点、zone 与架构 glue | `mm/mm_init.c`、`mm/numa.c`、`mm/numa_memblks.c`、`arch/x86/mm/numa.c`、`arch/x86/kernel/setup.c`、`arch/x86/mm/init_64.c` | pgdat/zone 建立、`struct page` 初始化、延迟初始化 kthread、`memblock_set_node()` → `NODE_DATA`;直接映射、zone 上界、`vmemmap_populate()`、`mem_init()` |

## 2. 关键数据结构

### 2.1 `struct memblock_region` / `struct memblock_type` / `struct memblock`

定义于 `include/linux/memblock.h:75`、`:92`、`:107`。

```c
/* include/linux/memblock.h:75 */
struct memblock_region {
	phys_addr_t base;
	phys_addr_t size;
	enum memblock_flags flags;
#ifdef CONFIG_NUMA
	int nid;
#endif
};
/* include/linux/memblock.h:92 */
struct memblock_type {
	unsigned long cnt;
	unsigned long max;
	phys_addr_t total_size;
	struct memblock_region *regions;
	char *name;
};
/* include/linux/memblock.h:107 */
struct memblock {
	bool bottom_up;
	phys_addr_t current_limit;
	struct memblock_type memory;
	struct memblock_type reserved;
};
```

全局实例 `memblock`(`mm/memblock.c:129`)编译期静态初始化:`memory.regions`/`reserved.regions` 分别指向 128 项的 `memblock_memory_init_regions[]`/`memblock_reserved_init_regions[]`(`:123-124`;`INIT_MEMBLOCK_REGIONS`,`:32`),`bottom_up = false`,`current_limit = MEMBLOCK_ALLOC_ANYWHERE`。

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `region->base` / `size` / `flags` / `nid` | `include/linux/memblock.h:76-80` | 区间 `[base, base + size)`;表内按 `base` 升序、互不重叠,相邻且 `flags`/`nid` 相同的 region 由 `memblock_merge_regions()`(`mm/memblock.c:535`)合并;`nid` 仅 `CONFIG_NUMA`,`memblock_add()` 写 `MAX_NUMNODES` 表示"未分配"(`:758`),`numa_valid_node()`(`include/linux/numa.h:10`)判无效 |
| `type->cnt` / `max` / `total_size` / `regions` / `name` | `:93-97` | 已用项数 / 容量(`memblock_double_array()` 可翻倍,`:429`)/ 全部 region `size` 之和(`memblock_phys_mem_size()`,`:1893`)/ 数组指针 / `"memory"`、`"reserved"`、`"physmem"` |
| `memblock.bottom_up` / `current_limit` | `:109` / `:110` | 分配方向(默认 `false` 自顶向下;`movable_node` 时 `e820__memblock_setup()` 置 `true`,`arch/x86/kernel/e820.c:1314`)/ 分配上限(先压到 `ISA_END_ADDRESS`,`arch/x86/kernel/e820.c:1321`;`init_mem_mapping()` 后放开到 `get_max_mapped()`,`arch/x86/kernel/setup.c:1158`) |
| `memblock.memory` / `reserved` | `:111-112` | 可用表 / 已占用表;"空闲"= 二者之差(`for_each_free_mem_range`,`include/linux/memblock.h:341`) |

> 与老版本的差异:`struct memblock_type` **没有** `bottom_up` 字段,`struct memblock` **没有** `top_down`/`physmem` 字段;`physmem`(不受 `mem=` 裁剪)是独立的 `struct memblock_type physmem`(`mm/memblock.c:143`),仅 `CONFIG_HAVE_MEMBLOCK_PHYS_MAP`(`mm/Kconfig:479`)。

### 2.2 `enum memblock_flags`:region 的属性位

定义于 `include/linux/memblock.h:56`;也决定迭代/分配时是否跳过 region(`should_skip_region()`,`mm/memblock.c:1207`)。

| 标志 | 值 | 含义 | 置位者 |
| ---- | -- | ---- | ------ |
| `MEMBLOCK_HOTPLUG` | `0x1` | 固件声明可热插拔的 RAM;`movable_node` 时普通分配跳过(`:1221`) | `memblock_mark_hotplug()`(`:1071`);DT `hotpluggable`、ACPI SRAT |
| `MEMBLOCK_MIRROR` | `0x2` | 镜像内存;`choose_memblock_flags()`(`:180`)优先从镜像区分配 | `memblock_mark_mirror()`(`:1095`,需 `mirrored_kernelcore`);x86 `efi_find_mirror()`(`drivers/firmware/efi/efi.c:508`) |
| `MEMBLOCK_NOMAP` | `0x4` | 不进直接映射但 memmap 仍覆盖,页标 `PageReserved`;迭代默认跳过(`:1231-1232`) | `memblock_mark_nomap()`(`:1120`);ACPI 表、`memmap=`、DT `no-map` |
| `MEMBLOCK_DRIVER_MANAGED` | `0x8` | 始终由驱动(virtio-mem 等)添加、固件内存图中没有的 RAM | `memblock_add_node(..., MEMBLOCK_DRIVER_MANAGED)` |
| `MEMBLOCK_RSRV_NOINIT` | `0x10` | reserved 区不完整初始化 `struct page`(`memmap_init_reserved_pages()` 跳过,`:2433`) | `memblock_reserved_mark_noinit()`(`:1156`) |
| `MEMBLOCK_RSRV_KERN` | `0x20` | 内核自用;所有 `memblock_alloc*()` 的结果都带它(`:1587`) | `memblock_reserve_kern()`(`include/linux/memblock.h:140`) |
| `MEMBLOCK_KHO_SCRATCH` | `0x40` | kexec handover 早期唯一可分配的 scratch 内存;x86 把低 1 MiB 标为它(`arch/x86/kernel/e820.c:1366`) | `memblock_mark_kho_scratch()`(`:1187`) |
| `MEMBLOCK_RSRV_HUGETLB` | `0x80` | 预留给 hugetlb | `memblock_alloc_hugetlb()`(`:1777`) |

### 2.3 `struct mem_section` / `struct mem_section_usage`:sparsemem 的核心

`struct mem_section`(`include/linux/mmzone.h:2011`)只有 `section_mem_map` 与 `usage` 两个基本字段(`CONFIG_PAGE_EXTENSION` 多 `page_ext`);`struct mem_section_usage`(`:2000`)= `rcu_head` + `subsection_map`(仅 vmemmap)+ `pageblock_flags[0]`。

| 字段 / 宏 | 定义位置 | 含义 |
| --------- | -------- | ---- |
| `section_mem_map` | `include/linux/mmzone.h:2024` | **不是**普通指针:低位是 `SECTION_MARKED_PRESENT`/`SECTION_HAS_MEM_MAP`/`SECTION_IS_ONLINE`/`SECTION_IS_EARLY`(`:2102-2105`),高位在 memmap 建好后存放 `mem_map - section_nr_to_pfn(pnum)`(`sparse_init_one_section()`,`mm/sparse.h:20`),经典 sparsemem 的 `__pfn_to_page()` 用 `__section_mem_map_addr(ms) + pfn`(`:2115`、`include/asm-generic/memory_model.h:60`);memmap 未建时 `memory_present()` 用 `sparse_encode_early_nid()`(`mm/sparse.c:119`)先编码 nid |
| `usage` | `:2026` | 大小由 `mem_section_usage_size()`(`mm/sparse.h:51`)算,`sparse_init_nid()` 为本节点一次 memblock 分配(`sparse_usage_init()`,`mm/sparse.c:258`);`subsection_map`(`:2002-2004`)是 2 MiB 子 section present 位图,`pageblock_flags[]`(`:2006`)是 pageblock migratetype 位图 |
| `SECTION_SIZE_BITS` / `SECTIONS_SHIFT` | `arch/x86/include/asm/sparsemem.h:28` / `include/linux/page-flags-layout.h:31` | x86_64 = 27 → section 128 MiB,`PAGES_PER_SECTION = 32768`(`include/linux/mmzone.h:1962`);`SECTIONS_SHIFT = MAX_PHYSMEM_BITS − SECTION_SIZE_BITS`(4 级页表 19) |
| `mem_section` root | `include/linux/mmzone.h:2052` | `CONFIG_SPARSEMEM_EXTREME`(`mm/Kconfig:449`,x86_64 默认)下为 `struct mem_section **`:root 数组在 `memblocks_present()` 一次分配(`mm/sparse.c:209`),每个 root 含 `SECTIONS_PER_ROOT = PAGE_SIZE / sizeof(struct mem_section)`(`:2042`)项,由 `sparse_index_init()`(`mm/sparse.c:83`)→ `sparse_index_alloc()`(`:64`)按需分配;`SECTION_NR_TO_ROOT()`/`SECTION_ROOT_MASK`(`:2047`/`:2049`)给出两级索引,`__nr_to_section()`(`:2062`)据此查表。状态位:`present_section()`(`memory_present()` 置位)、`valid_section()`(`sparse_init_one_section()` 置位)、`early_section()`、`online_section()`(`:2122-2147`) |

### 2.4 vmemmap、`struct page` 与 pgdat/zone

| 对象 | 定义位置 | 说明 |
| ---- | -------- | ---- |
| `vmemmap` / `VMEMMAP_START`;`__pfn_to_page()` / `__page_to_pfn()` | `arch/x86/include/asm/pgtable_64.h:254` / `arch/x86/include/asm/pgtable_64_types.h:118`;`include/asm-generic/memory_model.h:46-47` | `vmemmap = (struct page *)VMEMMAP_START`;`VMEMMAP_START = vmemmap_base`,默认 `__VMEMMAP_BASE_L4 = 0xffffea0000000000`(`:113`),5 级页表 `0xffd4000000000000`;`CONFIG_RANDOMIZE_MEMORY` 时 `kernel_randomize_memory()`(`arch/x86/kernel/setup.c:1059`)重排;vmemmap 下 `__pfn_to_page(pfn) = vmemmap + pfn`(FLATMEM 为 `mem_map + pfn`,`:18`;经典 SPARSEMEM 查 `mem_section`,`:60`) |
| `struct zone` 数组 `pgdat->node_zones[]`(`:1486`)、`node_start_pfn`(`:1517`)、`first_deferred_pfn`(`:1569`);`zone->zone_start_pfn`(`:1025`)、`managed_pages`(`:1069`)、`initialized`(`:1095`) | `include/linux/mmzone.h` | 由 `free_area_init_node()`(`mm/mm_init.c:1656`)/`free_area_init_core()`(`:1535`)从 `memblock.memory` 算出并初始化;`managed_pages` 在 `__free_pages_core()` 累加(`mm/page_alloc.c:1648`);`node_data[nid]` 由 `alloc_node_data()`(`mm/numa.c:12`)用 memblock 分配 |
| `struct page` / `__init_single_page()` | `include/linux/mm_types.h:80` / `mm/mm_init.c:595` | `flags`(含 zone/nid/section 编码)、`lru`/`buddy_list`(`:97-100`)、`_mapcount`(`:181`)、`_refcount`(`:185`);64 字节/页,一个 section 的 memmap 恰 2 MiB(`section_map_size()`,`mm/sparse.c:217`)。初始化:`mm_zero_struct_page()` → `set_page_links()`(`include/linux/mm.h:2935`)→ refcount 置 1 → `_mapcount = -1` → `INIT_LIST_HEAD(&page->lru)` |

## 3. 核心流程

### 3.1 总览:三个阶段与两次交接

```text
start_kernel()                                   init/main.c:1000
  ├─ setup_arch()                                :1022  arch/x86/kernel/setup.c:884
  │    e820__memory_setup() → e820__memblock_setup();init_mem_mapping() 放开 memblock.current_limit
  │    initmem_init() → x86_numa_init() → numa_memblks_init()   给 region 打 nid,分配 NODE_DATA
  ├─ mm_core_init_early()                        mm/mm_init.c:2625
  │    free_area_init() :1761 → sparse_init() mm/sparse.c:320 → memmap_init() mm/mm_init.c:940
  ├─ ...parse_args / setup_per_cpu_areas ...
  └─ mm_core_init()                              mm/mm_init.c:2641
       build_all_zonelists() → memblock_free_all() mm/memblock.c:2494 → __free_pages_core() mm/page_alloc.c:1617;mem_init();kmem_cache_init()
       (kernel_init_freeable() 内,init/main.c:1686)
       └─ page_alloc_init_late()                 deferred kthread、mem_init_print_info、memblock_discard
```

按分配器与映射范围分四段:`setup_arch()` 入口到 `e820__memblock_setup()` 之前只能用静态 `.bss`/`brk` 与 `early_ioremap()`(fixmap,`arch/x86/mm/ioremap.c:848`),直接映射仅保证低 1 MiB;之后到 `init_mem_mapping()` 之间 `current_limit` 压在 `ISA_END_ADDRESS`;`init_mem_mapping()` 之后 `current_limit = get_max_mapped()`,`setup_log_buf()`、`reserve_initrd()`、crashkernel/CMA 预留都在此段;`memblock_free_all()` 之后才轮到伙伴系统 + slab。

### 3.2 内存图建立:x86 e820 与设备树

**x86 路径**(`arch/x86/kernel/setup.c:884(setup_arch)`):`early_ioremap_init()`(`:952`)→ `early_reserve_memory()`(`:972`,内核镜像/initrd 先 `memblock_reserve_kern()`)→ `e820__memory_setup()`(`:975`,→ `e820__memory_setup_default()`,`arch/x86/kernel/e820.c:1234`:`append_e820_table()` 复制 bootloader 的表,`e820__update_table()`(`:344`)排序/合并)→ `parse_early_param()`(`:989`,`mem=` → `parse_memopt()` `arch/x86/kernel/e820.c:909`,`memmap=` → `parse_memmap_one()` `:943`)→ `max_pfn = e820__end_of_ram_pfn()`(`:1046`)→ `e820__memblock_setup()`(`:1089`)→ `init_mem_mapping()`(`:1138`)→ `memblock_set_current_limit(get_max_mapped())`(`:1158`)→ `initmem_init()`(`:1203`,见 3.6)→ `paging_init()`(`:1215`)。

`e820__memblock_setup()`(`arch/x86/kernel/e820.c:1288`)先按 `movable_node` 决定 `memblock_set_bottom_up(true)`(`:1313-1314`),`memblock_set_current_limit(ISA_END_ADDRESS)`(`:1321`,此刻只保证低 1 MiB 已映射),`memblock_allow_resize()`(`:1332`);然后遍历 e820 表:只有 `E820_TYPE_RAM` 进 `memory`(`memblock_add()`),`E820_TYPE_SOFT_RESERVED` 进 `reserved`,其他类型忽略(`:1334-1348`);最后 `memblock_trim_memory(PAGE_SIZE)`(`:1377`)、`memblock_dump_all()`(`:1379`)。

**DT 路径**:`early_init_dt_scan()`(`drivers/of/fdt.c:1247`)→`early_init_dt_scan_memory()`(`:1037`)只处理 `device_type = "memory"` 且 status 允许的节点,每个 `reg`/`linux,usable-memory` 条目交给 `__weak` 的 `early_init_dt_add_memory_arch()`(`:1159`,页对齐、按 `MIN/MAX_MEMBLOCK_ADDR` 裁剪后 `memblock_add()`);带 `hotpluggable` 属性时再 `memblock_mark_hotplug()`(`:1083`)。之后架构代码调用 `early_init_fdt_scan_reserved_mem()`(`:495`):`/memreserve/` 逐条 `memblock_reserve()`,`/reserved-memory` 的 `no-map` 区间走 `memblock_mark_nomap()`。arm64 在 `arm64_memblock_init()`(`arch/arm64/mm/init.c:196`)先 `memblock_remove()` 放不进线性映射的内存,再在 `bootmem_init()`(`:303`)调用上述函数,见 [../arch/arm64/00-boot.md](../arch/arm64/00-boot.md)。

### 3.3 memblock 分配与释放

`memblock_alloc(size, align)`(`include/linux/memblock.h:427`)→ `memblock_alloc_try_nid(..., MEMBLOCK_LOW_LIMIT, MEMBLOCK_ALLOC_ACCESSIBLE, NUMA_NO_NODE)`(`mm/memblock.c:1851`)→ `memblock_alloc_internal()`(`:1675`,把 `max_addr` 夹到 `memblock.current_limit`,失败且 `min_addr != 0` 时放弃下限重试)→ `memblock_alloc_range_nid()`(`:1559`,见 4.2),成功后 `memset(ptr, 0, size)`。查找链:`choose_memblock_flags()`(`:180`,KHO → 镜像 → NONE)→ `memblock_find_in_range_node()`(`:308`)→ `for_each_free_mem_range()`(`include/linux/memblock.h:341`)经 `__next_mem_range()`(`mm/memblock.c:1274`)在 `memory − reserved` 的每个空洞里找 `align` 对齐的 `size`,`should_skip_region()`(`:1207`)按 nid/`movable_node`/镜像/NOMAP/DRIVER_MANAGED 过滤;找到后 `__memblock_reserve()` 立刻占用,`memblock_prep_allocation()`(`:1508`)做 kmemleak 登记与 `accept_memory()`(TDX/SEV-SNP)。变体:`memblock_alloc_node()`/`_low()`/`_from()`(`include/linux/memblock.h:462`/`:455`/`:447`),`memblock_alloc_try_nid_raw()`/`_exact_nid_raw()`(`mm/memblock.c:1750`/`:1718`,不清零/不回退),`memblock_phys_alloc_try_nid()`(`:1649`,物理地址),`memblock_alloc_hugetlb()`(`:1777`),`memblock_alloc_or_panic()`(`include/linux/memblock.h:436`);`memmap_alloc()`(`mm/mm_init.c:1561`,`MEMBLOCK_ALLOC_NOLEAKTRACE` + `page_init_poison()`)。

释放:`memblock_free(ptr, size)`(`mm/memblock.c:973`)→ `memblock_phys_free()`(`:988`):slab 可用前只是 `memblock_remove_range(&memblock.reserved, ...)` 把区间从 `reserved` 摘掉(内存随后被 `memblock_free_all()` 一起交给伙伴系统),slab 可用后还要 `__free_reserved_area()`(`:897`)直接还页——所以 `memblock_discard()`(`:385`)能用 `memblock_free()` 归还扩容过的 regions 数组。

### 3.4 sparsemem 初始化:`sparse_init()`

流程:`sparse_init()`(`mm/sparse.c:320`)先 `memblocks_present()`(`:199`,一次 memblock 分配 `SPARSEMEM_EXTREME` 的 root 数组 `mem_section`,`:209`)并对 `memblock.memory` 的每个 range 调用 `memory_present()`(`:172`:`sparse_index_init()` `:83` 按需分配 root、`set_section_nid()` `:53`、`section_mem_map = sparse_encode_early_nid(nid) | SECTION_IS_ONLINE`、`__section_mark_present()` `mm/sparse.h:42`);再按 nid 把连续 present section 分组交给 `sparse_init_nid()`(`:282`,见 4.4):`sparse_usage_init()`(`:258`)一次分配本节点 usemap,对每个未预建的 section 调用 `__populate_section_memmap(pfn, PAGES_PER_SECTION, nid, NULL, NULL)`(`mm/sparse-vmemmap.c:549`)——它把 `[pfn_to_page(pfn), +2 MiB)` 这段 vmemmap 虚拟区交给 `vmemmap_populate()`(`arch/x86/mm/init_64.c:1525`):≥ 1 个 section 且有 PSE 时 `vmemmap_populate_hugepages()`(`mm/sparse-vmemmap.c:404`)每个空 PMD 用 `vmemmap_alloc_block_buf(PMD_SIZE)` → `memmap_alloc()` 拿一个 2 MiB 页表页覆盖 1 GiB 内存的 `struct page`,否则 `vmemmap_populate_basepages()`(`:296`)逐页 PTE;最后 `sparse_init_early_section()`(`mm/sparse.c:249`)→ `sparse_init_one_section()`(`mm/sparse.h:20`)写入编码后的 `section_mem_map` 与 `usage`。

- **present 与 valid 的时序**:`memory_present()` 在 `sparse_init()` 开头把全部 memblock 内存标为 present(并记下 nid),`sparse_init_one_section()` 才把它变成 valid;热插拔路径 `sparse_add_section()`(`mm/sparse-vmemmap.c:885`;v7.3.9 中旧名 `sparse_add_one_section`/`sparse_early_mem_maps_alloc_node`/`sparse_mem_map_populate` 均已不存在,对应 `__populate_section_memmap()`)复用同一套函数,但 flags 不含 `SECTION_IS_EARLY`。
- **内存开销与回退**:每个 section 的 memmap 2 MiB 必须由 memblock 从该节点分配,外加每 1 GiB 内存一个 4 KiB 的 PMD 页表页(`memmap_boot_pages_add()` 计入,`mm/sparse.c:308`);非 vmemmap 时 `__populate_section_memmap()`(`mm/sparse.c:228`)只 `memmap_alloc()` 一段数组,`free_unused_memmap()`(`mm/memblock.c:2280`)在 `memblock_free_all()` 时释放空洞处 memmap。

### 3.5 交接:zone/pgdat 建立、memmap 初始化、`memblock_free_all()`

**第一步 `free_area_init()` 建立 zone 骨架**(`mm/mm_init.c:1761`):`arch_zone_limits_init(max_zone_pfn)`(`arch/x86/mm/init.c:999`)给出各 zone 上界(`ZONE_DMA`/`DMA32` = `min(MAX_DMA*_PFN, max_low_pfn)`,`ZONE_NORMAL` = `max_low_pfn`),`find_zone_movable_pfns_for_nodes()`(`:371`)按 `kernelcore=`/`movablecore=` 定 `ZONE_MOVABLE` 起点;然后 `for_each_node(nid)` → `free_area_init_node(nid)`(`:1656`):`get_pfn_range_for_nid()`(`:1638`)遍历 `memblock.memory` 取节点范围 → `calculate_node_totalpages()`(`:1277`)算 zone 页数 → `alloc_node_mem_map()`(`:1586`,仅 FLATMEM)→ `free_area_init_core()`(`:1535`):对每个非空 zone 做 `zone_init_internals()`(`:1345`)、`setup_usemap()`(`:1416`)、`init_currently_empty_zone()`(`:1373`,建 order × MIGRATE_TYPES 空链表并置 `zone->initialized = 1`)。v7.3.9 已无 `zone_sizes_init()`,其工作由 `arch_zone_limits_init()`(`include/linux/mm.h:4206` 声明)承担。

**第二步 `sparse_init()`(见 3.4),第三步 `memmap_init()`**(`mm/mm_init.c:940`):按 `for_each_mem_pfn_range`(`memblock.memory` 的每个 region)× 每个有内存的 zone 调用 `memmap_init_zone_range()`(`:915`),把范围夹到 zone 内后调用 `memmap_init_range(..., MEMINIT_EARLY, NULL, MIGRATE_MOVABLE, false)`(`:847`,见 4.5);zone 之间的空洞与 section 尾部交给 `init_unavailable_range()`(`:820`)标 `PageReserved`。它遍历的是 `memblock.memory`,reserved 页此时同样被初始化(计数 1),稍后由 `memmap_init_reserved_pages()` 补 `PageReserved`;空洞页也必须初始化,防止伙伴系统合并 buddy 时读到未初始化的 `struct page`。

**第四步 `mm_core_init()` 把页交给伙伴系统**(`mm/mm_init.c:2641`):先 `build_all_zonelists(NULL)`(`mm/page_alloc.c:6177`)、`page_alloc_init_cpuhp()`(`:6601`)、`kho_memory_init()`(`:2666`),再 `memblock_free_all()`(`mm/memblock.c:2494`,见 4.3):`free_unused_memmap()`(`:2280`)→ `reset_all_zones_managed_pages()`(`:2478`)→ `free_low_memory_core_early()`(`:2446`,先 `memblock_clear_hotplug(0, -1)`,`memmap_init_reserved_pages()` `:2397` 给 reserved/NOMAP 页置 `PageReserved` 并给 `memblock.reserved` 设 nid,再对 `for_each_free_mem_range()` 的每个空洞调用 `__free_memory_core()` `:2355` → `__free_pages_memory()` `:2329`)→ `totalram_pages_add()`;随后 `mem_init()`(`arch/x86/mm/init_64.c:1343`,`after_bootmem = 1`)、`kmem_cache_init()`。`page_alloc_init_late()`(`init/main.c:1686` → `mm/mm_init.c:2239`)在 `CONFIG_DEFERRED_STRUCT_PAGE_INIT` 下为每节点拉起 `pgdatinit%d` kthread(`deferred_init_memmap()` `:2036` → `deferred_init_pages()` `:1956` + `deferred_free_pages()` `:1915`),打印 `mem_init_print_info()`(`:2550`)后 `memblock_discard()`(`mm/memblock.c:385`);水位线由 `postcore_initcall` 的 `init_per_zone_wmark_min()`(`mm/page_alloc.c:6839`)→ `setup_per_zone_wmarks()`(`:6782`)计算。

几个旧名在 v7.3.9 的对应:`reserve_bootmem_region()` 已不存在,职责由 `memmap_init_reserved_pages()`(`mm/memblock.c:2397`)承担;`mark_free_pages()` 只在休眠路径(`kernel/power/snapshot.c:1244`);`page_alloc_init()` 现为 `page_alloc_init_cpuhp()`。

### 3.6 NUMA:从固件拓扑到 `memblock_set_node()`

流程:`initmem_init()`(`arch/x86/mm/init_64.c:828`)→ `x86_numa_init()`(`arch/x86/mm/numa.c:232`)依次用 `x86_acpi_numa_init`/`amd_numa_init`/`of_numa_init` 调 `numa_init()`,兜底 `dummy_numa_init()`(`:212`);`numa_init()`(`:174`)→ `numa_memblks_init(init_func, memblock_force_top_down=true)`(`mm/numa_memblks.c:442`):清空 `numa_meminfo` 与 node mask,`memblock_set_node(0, ULLONG_MAX, memory|reserved, NUMA_NO_NODE)` 把所有 region 先标"无节点",`init_func()` 解析 SRAT/Northbridge/DT 填 `numa_add_memblk()`(`:193`),恢复 top-down,`numa_cleanup_meminfo()`(`:236`)按 `memblock_start/end_of_DRAM()` 裁剪、去重、合并并与 `memblock.reserved` 对齐,`numa_emulation()`(`mm/numa_emulation.c:374`,`numa=fake=` 时切分假节点),最后 `numa_register_meminfo()`(`:396`):`node_possible_map = numa_nodes_parsed`,对每个 memblk `memblock_set_node(..., &memblock.memory, mb->nid)`,`numa_clear_kernel_node_hotplug()`(`:333`)给 `memblock.reserved` 设 nid 并对含内核内存的节点 `memblock_clear_hotplug()`;`NODE_NOT_IN_PAGE_FLAGS` 时还要求 `node_map_pfn_alignment() ≥ PAGES_PER_SECTION`。回到 x86 的 `numa_register_nodes()`(`arch/x86/mm/numa.c:126`):`memblock_validate_numa_coverage(SZ_1M)`(`mm/memblock.c:772`)后对每个可能节点 `get_pfn_range_for_nid()` → `alloc_node_data(nid)`(`mm/numa.c:12`,`memblock_phys_alloc_try_nid()` 分配 `pg_data_t` 到节点本地),最后 `memblock_dump_all()`。

`numa_fill_memblks(start, end)`(`mm/numa_memblks.c:506`)供 ACPI CFMWS(CXL 固定内存窗口)在 SRAT 只描述了窗口一部分时把 memblk 扩展到整个窗口(`drivers/acpi/numa/srat.c:454`)。非 NUMA 的 x86 内核里 `x86_numa_init()` 是 `arch/x86/mm/init_64.c:822` 的桩,只做 `memblock_set_node(0, PHYS_ADDR_MAX, &memblock.memory, 0)`,`NODE_DATA(nid)` 退化为 `&contig_page_data`(`mm/memblock.c:107`)。详细 NUMA 策略见 [44-mm-numa.md](./44-mm-numa.md)。

### 3.7 调试与观测

| 位置 | 内容 |
| ---- | ---- |
| `memblock=debug` | `early_memblock()`(`mm/memblock.c:2243`)置 `memblock_debug = 1`;`memblock_dbg()`(`:163`)在每次 add/reserve/alloc/free 打印区间、nid、flags 与调用者 `%pS`;`memblock_dump_all()`(`:2232`)经 `memblock_dump()`(`:2192`)输出两张表 |
| `/sys/kernel/debug/memblock/{memory,reserved,physmem}` | `memblock_debug_show()`(`:2897`)按 `序号: 起..止 nid 标志` 打印(`flagname[]`,`:2886`)。**仅 `CONFIG_ARCH_KEEP_MEMBLOCK` 下创建**(`:2937`):x86 只有 `INTEL_TDX_HOST` 选中(`arch/x86/Kconfig:1874`),arm64/arm/riscv/powerpc/mips/loongarch 默认保留;其余内核只有 `reserve_mem_param`(`:2975`) |
| `/proc/iomem` / dmesg | `iomem_resource` 树(`kernel/resource.c:164`),`e820__reserve_resources()`(`arch/x86/kernel/setup.c:1256`)把 e820 条目登记为 "System RAM"/"reserved";日志有 "BIOS-provided physical RAM map"、"Zone ranges:"、"Initmem setup node N"(`mm/mm_init.c:1671`)、"Memory: ... available" |
| `mminit_loglevel=N` | `CONFIG_DEBUG_MEMORY_INIT` 下 `set_mminit_loglevel()`(`mm/mm_init.c:182`)控制 `mminit_dprintk()`;`mminit_verify_pageflags_layout()`(`:112`)校验 page->flags 位域不重叠,`mminit_verify_zonelist()`(`:75`)打印 zonelist |


## 4. 关键代码走读

### 4.1 `mm/memblock.c:610(memblock_add_range)`:`memblock_add()`/`memblock_reserve()` 的共同内核

```c
/* mm/memblock.c:610,节选 */
repeat:
	base = obase;
	nr_new = 0;
	for_each_memblock_type(idx, type, rgn) {
		phys_addr_t rbase = rgn->base;
		phys_addr_t rend = rbase + rgn->size;
		/* ... 跳过不相交的 region ... */
		if (rbase > base) {	/* 新区间的下段被现有 region 隔开 */
			nr_new++;
			if (insert)
				memblock_insert_region(type, idx++, base,
						       rbase - base, nid, flags);
		}
		base = min(rend, end);	/* 已处理到 rend */
	}
	/* ... 若 base < end,同样把剩余尾段插入并 nr_new++;无新增则 return 0 ... */
	if (!insert) {	/* 第一遍只计数:按需 memblock_double_array() 后重跑 */
		insert = true;
		goto repeat;
	}
	memblock_merge_regions(type, start_rgn, end_rgn);	/* 与邻居合并 */
	return 0;
```

- **允许重叠**:新区间可与现有 region 重叠,只把"未被覆盖"的缝隙(`rbase > base` 的下段、尾段)插入,所以 `memblock_add()`/`memblock_reserve()` 可重复或乱序调用。
- **两遍扫描**:第一遍 `insert = false` 只数 `nr_new`;若 `type->cnt + nr_new > type->max` 就 `memblock_double_array()`(`:429`);第二遍才 `memmove` 腾位并插入(`memblock_insert_region()` 维护 `cnt`/`total_size`,`:576`);容量充裕(`cnt * 2 + 1 <= max`)时直接跳过第一遍。插入后 `memblock_merge_regions()` 合并相邻且 `flags`/`nid` 兼容的 region;`memblock_add()`(`:751`)与 `__memblock_reserve()`(`:1007`)只是分别对 `&memblock.memory`/`&memblock.reserved` 调用它。

### 4.2 `mm/memblock.c:1559(memblock_alloc_range_nid)`:三级回退的分配核心

```c
/* mm/memblock.c:1559,节选 */
	enum memblock_flags flags = choose_memblock_flags();
	phys_addr_t found;
	/* ... slab_is_available() 时 WARN_ON_ONCE 并改走 kzalloc_node() ... */
again:
	found = memblock_find_in_range_node(size, align, start, end, nid, flags);
	if (found && !__memblock_reserve(found, size, nid, MEMBLOCK_RSRV_KERN))
		goto done;
	if (numa_valid_node(nid) && !exact_nid) {	/* 指定节点失败:任意节点重试 */
		found = memblock_find_in_range_node(size, align, start, end,
						    NUMA_NO_NODE, flags);
		if (found && !memblock_reserve_kern(found, size))
			goto done;
	}
	if (flags & MEMBLOCK_MIRROR) {	/* 镜像内存不够:放弃镜像要求重试 */
		flags &= ~MEMBLOCK_MIRROR;
		goto again;
	}
	return 0;
	done:
	memblock_prep_allocation(found, size, end != MEMBLOCK_ALLOC_NOLEAKTRACE);
	return found;
```

- **三级回退**:指定节点(`nid`)→ 任意节点(`exact_nid == false`)→ 放弃镜像;`memblock_alloc_exact_nid_raw()` 设 `exact_nid = true` 跳过第二级。
- **分配即预留**:找到后立即 `__memblock_reserve(..., MEMBLOCK_RSRV_KERN)`,分配 = 在 `reserved` 表里加一条,这也是 `memblock_free()` 只需从 `reserved` 删的原因;`memblock_prep_allocation()`(`:1508`)做 kmemleak 登记(`MEMBLOCK_ALLOC_NOLEAKTRACE` 时跳过)与 TDX/SEV-SNP 的 `accept_memory()`。
- **slab 就绪后**:再调用会 `WARN_ON_ONCE` 并改走 `kzalloc_node()`——`memblock_free_all()` 之后 memblock 内部数据可能已被 `memblock_discard()` 释放。

### 4.3 `mm/memblock.c:2494(memblock_free_all)` → `mm/page_alloc.c:1617(__free_pages_core)`:交给伙伴系统

```c
/* mm/memblock.c:2494 */
void __init memblock_free_all(void)
{
	unsigned long pages;
	free_unused_memmap();
	reset_all_zones_managed_pages();
	memblock_clear_kho_scratch_only();
	pages = free_low_memory_core_early();
	totalram_pages_add(pages);
}
/* mm/memblock.c:2329,节选 */
static void __init __free_pages_memory(unsigned long start, unsigned long end)
{
	int order;
	while (start < end) {
		if (start)
			order = min_t(int, MAX_PAGE_ORDER, __ffs(start));
		else
			order = MAX_PAGE_ORDER;	/* start == 0 视为 MAX_PAGE_ORDER 对齐 */
		while (start + (1UL << order) > end)
			order--;
		memblock_free_pages(start, order);
		start += (1UL << order);
	}
}
```

- `free_low_memory_core_early()`(`:2446`)先 `memblock_clear_hotplug(0, -1)`、`memmap_init_reserved_pages()`(reserved/NOMAP 页 `PageReserved`),再对 `for_each_free_mem_range()` 的每个空洞调用 `__free_memory_core()`(`:2355`)→ `__free_pages_memory()`:用 `__ffs(start)` 取"start 能对齐的最大 2 的幂"并夹到 `MAX_PAGE_ORDER`,交出尽量大的块。`memblock_free_pages()`(`mm/mm_init.c:2409`)在 `CONFIG_DEFERRED_STRUCT_PAGE_INIT` 下跳过未初始化的页交给 `deferred_free_pages()`,否则调用 `__free_pages_core()`。
- `__free_pages_core(page, order, MEMINIT_EARLY)`(`mm/page_alloc.c:1617`)对每页 `__ClearPageReserved(p); set_page_count(p, 0)`——`__init_single_page()` 置的 1 表示"已分配",清零后页才成为伙伴系统眼中的空闲页;`atomic_long_add(nr_pages, &zone->managed_pages)`(`:1648`,注释写明 `totalram_pages` 由 memblock 自己 `totalram_pages_add()`);最后 `__free_pages_ok(page, order, FPI_TO_TAIL)` 绕过 PCP 直接挂到伙伴空闲链表尾,主要为内存 online 服务。

### 4.4 `mm/sparse.c:320(sparse_init)` / `:282(sparse_init_nid)`

```c
/* mm/sparse.c:320,节选 */
void __init sparse_init(void)
{
	unsigned long pnum_end, pnum_begin, map_count = 1;
	int nid_begin;
	BUILD_BUG_ON(!is_power_of_2(sizeof(struct mem_section)));
	memblocks_present();
	pnum_begin = first_present_section_nr();
	nid_begin = sparse_early_nid(__nr_to_section(pnum_begin));
	for_each_present_section_nr(pnum_begin + 1, pnum_end) {
		int nid = sparse_early_nid(__nr_to_section(pnum_end));
		if (nid == nid_begin) {
			map_count++;
			continue;
		}
		sparse_init_nid(nid_begin, pnum_begin, pnum_end, map_count);
		nid_begin = nid;
		pnum_begin = pnum_end;
		map_count = 1;
	}
	/* cover the last node */
	sparse_init_nid(nid_begin, pnum_begin, pnum_end, map_count);
	sparse_init_subsection_map();
	vmemmap_populate_print_last();
}
```

- **按 nid 分组**:`sparse_early_nid()` 读的是 `memory_present()` 编码在 `section_mem_map` 里的 nid;连续同节点的 section 作为一组,`sparse_usage_init()` 按 `map_count` 一次性分配 usemap。`mem_section` 必须是 2 的幂大小(`__nr_to_section()` 用 `SECTION_ROOT_MASK` 位与索引,`BUILD_BUG_ON` 保证)。
- `sparse_init_nid()`(`mm/sparse.c:282`)对组内每个未预建(`preinited_vmemmap_section()`,`include/linux/mmzone.h:2166`)的 present section 调用 `__populate_section_memmap(pfn, PAGES_PER_SECTION, nid, NULL, NULL)`(`mm/sparse-vmemmap.c:549`)——返回 `pfn_to_page(pfn)` 即 vmemmap 虚拟地址,物理页来自 `vmemmap_alloc_block()`(`:61`)→ `memmap_alloc()`,失败直接 `panic()`;随后 `sparse_init_early_section()`(`:249`)→ `sparse_init_one_section()`(`mm/sparse.h:20`)执行 `ms->section_mem_map = (mem_map - section_nr_to_pfn(pnum)) | flags | SECTION_HAS_MEM_MAP; ms->usage = usage`:`SECTION_HAS_MEM_MAP` 置位后 `valid_section()` 为真,`SECTION_IS_EARLY` 只在启动路径出现。

### 4.5 `mm/mm_init.c:847(memmap_init_range)`:逐页建立"页的身份"

```c
/* mm/mm_init.c:847,节选 */
	for (pfn = start_pfn; pfn < end_pfn; ) {
		if (context == MEMINIT_EARLY) {
			if (defer_init(nid, pfn, zone_end_pfn)) {
				deferred_struct_pages = true;
				break;
			}
		}
		page = pfn_to_page(pfn);
		__init_single_page(page, pfn, zone, nid);
		/* ... MEMINIT_HOTPLUG 时 __SetPageOffline() ... */
		if (pageblock_aligned(pfn)) {
			enum migratetype mt = kho_scratch_migratetype(pfn, migratetype);
			init_pageblock_migratetype(page, mt, isolate_pageblock);
			cond_resched();
		}
		pfn++;
	}
```

- **延迟初始化**:`defer_init()`(`:716`)在 `CONFIG_DEFERRED_STRUCT_PAGE_INIT` 下让每个节点只初始化到第一个 section 边界就 `break`,剩余页由 `page_alloc_init_late()` 拉起的 `pgdatinit%d` kthread 用 `deferred_init_pages()`(`:1956`)并行初始化、`deferred_free_pages()`(`:1915`)释放。
- **`__init_single_page()`**(`:595`):`set_page_links()` 把 zone/nid/section 写进 `page->flags` 高位,`page_zone()`/`page_to_nid()` 由此 O(1);refcount 置 1、mapcount 置 -1。`pageblock_aligned(pfn)` 时把整个 pageblock 标为 `MIGRATE_MOVABLE`(`init_pageblock_migratetype()`,`mm/page_alloc.c:548`)。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_SPARSEMEM` / `CONFIG_FLATMEM` | `mm/Kconfig:422` / `:426` | 均 `def_bool y`:x86 由 `ARCH_SPARSEMEM_DEFAULT`(`arch/x86/Kconfig:1566`)默认选中 sparsemem,关闭后 `sparse_init()` 为空桩(`mm/sparse.h:57`);FLATMEM 要求 `!NUMA`,`alloc_node_mem_map()`(`mm/mm_init.c:1586`)为整个节点分配连续 `mem_map[]` |
| `CONFIG_SPARSEMEM_VMEMMAP` / `CONFIG_SPARSEMEM_EXTREME` / `CONFIG_SPARSEMEM_VMEMMAP_PREINIT` | `mm/Kconfig:456` / `:449` / `:464` | x86 `select SPARSEMEM_VMEMMAP_ENABLE if X86_64`(`arch/x86/Kconfig:1564`):`pfn_to_page` 退化为 `vmemmap + pfn`,`section_map_size()` 对齐到 PMD;EXTREME 为两级 `mem_section **`(x86_64 默认);PREINIT 启用 `sparse_vmemmap_init_nid_early()`(`mm/sparse-vmemmap.c:582`) |
| `CONFIG_NUMA` / `CONFIG_NUMA_MEMBLKS` / `CONFIG_NUMA_EMU` / `CONFIG_NUMA_KEEP_MEMINFO` | `arch/x86/Kconfig:1509`;`mm/Kconfig:1455` / `:1458` / `:497` | x86_64 专属:`region->nid`、`memblock_set_node()` 实际生效、`node_data[]`(`mm/numa.c:8`),关闭后 `NODE_DATA()` 返回 `&contig_page_data`(`include/linux/mmzone.h:1773`);NUMA_EMU 启用 `numa=fake=`(`numa_emulation()`,`mm/numa_emulation.c:374`);KEEP_MEMINFO 保留 `numa_meminfo` |
| `CONFIG_DEFERRED_STRUCT_PAGE_INIT` | `mm/Kconfig:1158` | `depends on SPARSEMEM && 64BIT && !NEED_PER_CPU_KM && !KMSAN`;启用 `defer_init()`、`pgdat->first_deferred_pfn`、`pgdatinit%d` kthread |
| `CONFIG_DEBUG_MEMORY_INIT` | `lib/Kconfig.debug:936` | `default !EXPERT`;启用 `mminit_dprintk()`/`mminit_verify_pageflags_layout()`/`mminit_verify_zonelist()`(`mm/mm_init.c:72-187`)与 `mminit_loglevel=` |
| `CONFIG_ARCH_KEEP_MEMBLOCK` / `CONFIG_HAVE_MEMBLOCK_PHYS_MAP` | `mm/Kconfig:493` / `:479` | 不 `memblock_discard()`,debugfs 的 region 表可用(arm64/arm/riscv/powerpc/mips/loongarch 选中,x86 仅 `INTEL_TDX_HOST`,`arch/x86/Kconfig:1874`)/ 启用 `physmem`(s390) |
| `CONFIG_ARCH_MEMORY_PROBE` / `CONFIG_RANDOMIZE_MEMORY` | `arch/x86/Kconfig:1573` / `:2122` | `/sys/devices/system/memory/probe`(依赖 `MEMORY_HOTPLUG`,见 46)/ KASLR 重排 `vmemmap_base` 等(`kernel_randomize_memory()`,`arch/x86/kernel/setup.c:1059`) |

### 5.2 运行期开关

| 开关 | 位置 | 效果 |
| ---- | ---- | ---- |
| `memblock=debug`;`mminit_loglevel=N`;`page_owner=on` | `early_memblock()`,`mm/memblock.c:2243`;`mm/mm_init.c:182`;`mm/page_owner.c:102` | `memblock_debug = 1`:每次 memblock 操作 `pr_info` 并 dump 两张表;`mminit_loglevel` 控制 `mminit_dprintk()`(需 `CONFIG_DEBUG_MEMORY_INIT`);`page_owner` 记录每页分配栈到 `/sys/kernel/debug/page_owner`;`/sys/kernel/debug/memblock/{memory,reserved,physmem}`(`memblock_init_debugfs()`,`mm/memblock.c:2975`,需 `ARCH_KEEP_MEMBLOCK`)、`reserve_mem_param`(`reserve_mem_init()`,`:2701`)、`/proc/iomem`(`kernel/resource.c:164`)、`/proc/zoneinfo` 只读 |
| `mem=nn[KMG]`;`memmap=exactmap` / `nn@ss` / `nn#ss` / `nn$ss` / `nn!ss` / `<size>%<offset>-<old>+<new>` | `parse_memopt()` `arch/x86/kernel/e820.c:909`;`parse_memmap_one()` `:943` | 前者从 e820 表删除 `[mem_size, ∞)` 的 RAM;后者丢弃固件表 / 增加 RAM / ACPI / reserved / PRAM / 按类型改写,`e820__finish_early_params()`(`:1019`)统一整理 |
| `numa=off` / `numa=fake=N\|M\|G\|NU` / `numa=noacpi` / `numa=nohmat` | `numa_setup()`,`arch/x86/mm/numa.c:28`;`numa_emulation()`,`mm/numa_emulation.c:374` | 单节点 / 假节点 / 跳过 SRAT / 跳过 HMAT |
| `movable_node` / `mirrored_kernelcore=nn`;`kernelcore=` / `movablecore=` | `arch/x86/kernel/e820.c:1313`;`memblock_mark_mirror()` `mm/memblock.c:1095`;`mm/mm_init.c:300`/`:317` | `movable_node`:自底向上分配,`MEMBLOCK_HOTPLUG` 区不参与普通分配(`:1221`),留给 `ZONE_MOVABLE`;`mirrored_kernelcore`:标记并优先镜像区;后两者决定 `ZONE_MOVABLE` 起点(`find_zone_movable_pfns_for_nodes()`,`:371`) |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    FW["e820 / ACPI SRAT / EFI 内存图 / DT memory 节点"] -->|e820__memblock_setup / early_init_dt_scan_memory / acpi_numa_init| MB["mm/memblock.c<br/>memory / reserved / physmem"]
    MB -->|memblock_alloc*| USERS["启动期使用者:页表、pgdat、mem_section/memmap、percpu、initrd/log_buf、crashkernel、CMA/hugetlb"]
    MB -->|mem_section root / vmemmap 数据页 / usemap| SP["mm/sparse.c + mm/sparse-vmemmap.c"]
    SP -->|pfn_to_page / __init_single_page| PA["mm/page_alloc.c<br/>buddy"]
    MB -->|memblock_free_all → __free_pages_core| PA
    PA -->|slab 可用后| SL["mm/slub.c"]
    HP["mm/memory_hotplug.c"] -->|sparse_add_section / memblock_add_node(DRIVER_MANAGED)| SP
```

| 对端模块 | 关系(含关键接口) | 相关文档 |
| -------- | ---- | -------- |
| 伙伴系统 `mm/page_alloc.c` | `memblock_free_all()` 把页交给 buddy;zone/pgdat 骨架由 `free_area_init()` 建立;`page_zone()`/`page_to_nid()` 依赖 `__init_single_page()` 的 flags;接口:`__free_pages_core()`/`build_all_zonelists()`/`setup_per_zone_wmarks()` | [12-mm-buddy.md](./12-mm-buddy.md) |
| 页表 / 虚拟内存 | `init_mem_mapping()` 建直接映射并放开 `current_limit`;vmemmap 是独立虚拟区,`vmemmap_populate()` 用 PMD 大页填页表;`pfn_to_page()` 是一切 VMA→page 路径的基础;接口:`init_mem_mapping()`/`vmemmap_populate()`/`pfn_to_page()` | [11-mm-page-table.md](./11-mm-page-table.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md) |
| NUMA | SRAT/DT 拓扑 → `numa_memblks_init()` → `memblock_set_node()`;`NODE_DATA` 用 memblock 分配在节点本地;接口:`numa_memblks_init()`/`numa_register_meminfo()`/`alloc_node_data()` | [44-mm-numa.md](./44-mm-numa.md) |
| 内存热插拔 `mm/memory_hotplug.c` | 运行期新增内存复用 memblock(`memblock_add_node(..., MEMBLOCK_DRIVER_MANAGED)`)与 sparsemem(`sparse_add_section()`);online 同样经 `__free_pages_core()`;接口:`sparse_add_section()`/`__free_pages_core()`/`memblock_add_node()` | [46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md) |
| CMA / crashkernel / hugetlb / kexec handover | `dma_contiguous_reserve()`/`arch_reserve_crashkernel()`(`arch/x86/kernel/setup.c:1204`/`:1210`)与 `hugetlb_bootmem_alloc()`(`mm/hugetlb.c:4539`)都在 memblock 阶段预留;KHO 用 `MEMBLOCK_KHO_SCRATCH`;接口:`memblock_reserve()`/`memblock_alloc_hugetlb()` | [../boot/03-init.md](../boot/03-init.md)、[41-mm-thp.md](./41-mm-thp.md) |
| 启动流程 / 架构 setup | `start_kernel()` 决定 `setup_arch()` → `mm_core_init_early()` → `mm_core_init()` 的次序;x86 在 `setup_arch()` 内完成 e820、直接映射、NUMA;接口:`start_kernel()`/`setup_arch()` | [../boot/03-init.md](../boot/03-init.md)、[../arch/x86/00-boot.md](../arch/x86/00-boot.md) |

## 7. 参考资料

- `Documentation/mm/memory-model.rst`、`Documentation/mm/physical_memory.rst` — 三种内存模型与 `mem_section`;NUMA 节点、`pglist_data`、zone 页数语义
- `Documentation/mm/vmemmap_dedup.rst`、`Documentation/mm/numa.rst`、`Documentation/arch/x86/x86_64/mm.rst`、`Documentation/arch/x86/x86_64/fake-numa-for-cpusets.rst` — vmemmap 去重;NUMA;x86_64 虚拟内存布局(`VMEMMAP_START`);`numa=fake=`
- `Documentation/admin-guide/kernel-parameters.txt`、`Documentation/admin-guide/mm/kho.rst` — `memblock=debug`、`mem=`、`memmap=`、`numa=`、`movable_node`、`mminit_loglevel=`;`kho_scratch=`
- `Documentation/admin-guide/mm/memory-hotplug.rst`、`Documentation/core-api/memory-hotplug.rst`、`Documentation/mm/page_owner.rst` — 运行期内存添加与 page_owner

- 相关文档:[12-mm-buddy.md](./12-mm-buddy.md)、[11-mm-page-table.md](./11-mm-page-table.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[44-mm-numa.md](./44-mm-numa.md)、[46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md)、[42-mm-vmalloc.md](./42-mm-vmalloc.md)、[43-mm-percpu.md](./43-mm-percpu.md)、[../boot/03-init.md](../boot/03-init.md)、[../arch/x86/00-boot.md](../arch/x86/00-boot.md)、[../arch/arm64/00-boot.md](../arch/arm64/00-boot.md)
