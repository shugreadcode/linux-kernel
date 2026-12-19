# 43 percpu 分配器:chunk、分配与释放

> **对应源码**:`mm/percpu.c`、`mm/percpu-internal.h`、`mm/percpu-km.c`、`mm/percpu-vm.c`、`include/linux/percpu.h`、`include/linux/percpu-defs.h`
> **内核版本**:v7.3.9

> **注**:本文还引用 `include/asm-generic/percpu.h`、`arch/x86/include/asm/percpu.h`、`arch/x86/kernel/setup_percpu.c`、`mm/vmalloc.c`。以 v7.3.9 为准,有几处与旧资料不同,请勿按旧名在源码里找:(1)分配函数是 `pcpu_alloc_noprof()`(`mm/percpu.c:1736`,注释仍称 `pcpu_alloc`),不存在 `pcpu_alloc_size()`/`pcpu_atomic_alloc()`/`pcpu_mem_alloc()`,见 2.6 节;(2)`pcpu_unit_offset` 实为 `pcpu_unit_offsets`(`:150`),chunk 槽位数组实为 `pcpu_chunk_lists`(`:174`),`struct pcpu_chunk` 没有 `alloc_size` 字段,`struct pcpu_group_info` 用 `base_offset`/`cpu_map` 而非 `cpu_offset`/`base_addr`;(3)`CONFIG_DEBUG_PER_CPU_MAPS` 与本分配器无关(`mm/percpu.c` 不引用它),它是 NUMA 的 cpu→node 映射调试选项,见第 5 节。

## 1. 概述

percpu 分配器(per-CPU allocator,每 CPU 分配器)为每个可能的 CPU 各分配一份大小相同、相对偏移一致的内存块,同一个"变量"在每个 CPU 上各有一份副本,CPU 只访问自己那份,因此**不需要锁**,也不会在 cacheline(缓存行)上争抢。它管理两类区域:**静态区**(`.data..percpu` 段中 `DEFINE_PER_CPU()` 定义的变量,启动时整段复制到每个 CPU 的 unit 即单元)与**动态区**(运行期 `alloc_percpu(type)`/`free_percpu()`)。分配器把内存组织成 chunk(块),chunk 内按 CPU 切成 unit,所有 chunk 的对应 unit 保持相同偏移,于是"percpu 指针 + 每个 CPU 的 `__per_cpu_offset[]`"就能定位任意 CPU 的副本。入口上,`setup_per_cpu_areas()`(`init/main.c:1031`)在启动时建立 first chunk(首块),`pcpu_alloc_noprof()`/`free_percpu()` 负责动态分配与释放,`pcpu_balance_workfn()` 异步补充或回收物理页。

| 文件 | 职责 |
| ---- | ---- |
| `mm/percpu.c` | 主体:chunk 槽位与位图分配(`pcpu_find_block_fit`/`pcpu_alloc_area`/`pcpu_free_area`)、元数据提示、first chunk 建立(`pcpu_setup_first_chunk`/`pcpu_embed_first_chunk`/`pcpu_page_first_chunk`)、`pcpu_alloc_noprof()`/`free_percpu()`、异步均衡 `pcpu_balance_workfn()`、memcg/alloc_tag 钩子 |
| `mm/percpu-internal.h` | `struct pcpu_chunk`、`struct pcpu_block_md`、`struct pcpuobj_ext`、`struct percpu_stats` 及字节/bit/块换算函数 |
| `mm/percpu-vm.c` | 默认后端:chunk 驻留在 vmalloc 区,按页 `alloc_pages_node()` + `vmap_pages_range_noflush()` 映射 |
| `mm/percpu-km.c` | 无 MMU 或 UP 的后端(`CONFIG_NEED_PER_CPU_KM`):chunk 用 `alloc_pages()` 整块分配,不支持 [de]populate(填充/撤销页映射) |
| `include/linux/percpu.h` | 公共 API:`alloc_percpu()` 族、`free_percpu()`、`pcpu_setup_first_chunk()`、`struct pcpu_alloc_info`、`PCPU_MIN_UNIT_SIZE` 等常量 |
| `include/linux/percpu-defs.h` | `DEFINE_PER_CPU()` 族与访问宏 `per_cpu_ptr()`/`raw_cpu_ptr()`/`this_cpu_ptr()`、`this_cpu_*()` 原子操作 |

## 2. 关键数据结构

### 2.1 `struct pcpu_chunk`(`mm/percpu-internal.h:48`)

一个 chunk 被切成 `pcpu_nr_units` 个 unit,每个 unit 服务一个 CPU(空闲 unit 的 `cpu_map` 槽为 `NR_CPUS`);位图下标对**所有 unit 同时生效**:unit 0 的第 `off` 字节被分配,就在所有 unit 的第 `off` 字节分配。

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `list` | `:54` | 挂入 `pcpu_chunk_lists[slot]`;注释里的旧名是 "pcpu_slot lists" |
| `free_bytes` | `:55` | 空闲字节数;等于 `pcpu_unit_size` 即整块空闲 |
| `chunk_md` | `:56` | chunk 级的 `struct pcpu_block_md`,汇总整张位图的扫描提示 |
| `bound_map` | `:57` | 边界位图:每个分配的起止 bit 置 1,释放时据此反推长度 |
| `base_addr` | `:65` | 基准地址;`base_addr + pcpu_unit_offsets[cpu] + off` 即 CPU 视角地址;`____cacheline_aligned_in_smp` 使它与 `free_bytes`/`chunk_md` 不同缓存行 |
| `alloc_map` | `:67` | 分配位图:1 bit 代表 `PCPU_MIN_ALLOC_SIZE`(4 字节)已分配 |
| `md_blocks` | `:68` | 每 `PCPU_BITMAP_BLOCK_SIZE`(= `PAGE_SIZE`)一个 `pcpu_block_md`,把全图扫描降为块级 |
| `data` | `:70` | 后端私有:vm 后端存 `struct vm_struct **`,`km` 后端存首页 `struct page *` |
| `immutable` / `isolated` | `:71` / `:72` | 禁止 [de]populate(first/reserved chunk 为 `true`,`mm/percpu.c:1395`)/ 已被 `pcpu_isolate_chunk()`(`:567`)移出普通槽位 |
| `start_offset` / `end_offset` | `:74` / `:77` | 服务区两端到页边界的填充,对应位图在建立时标成已占用 |
| `nr_pages` / `nr_populated` / `nr_empty_pop_pages` | `:80-82` | 每个 unit 服务的页数(动态 chunk 为 `pcpu_unit_pages`,`:1441`)/ 已映射页槽数("页槽"= 所有 unit 的同一页号)/ 已映射但整页空闲的页槽数,是均衡与回收的决策依据 |
| `obj_exts` | `:84`(`NEED_PCPUOBJ_EXT`) | 每 4 字节一个 `struct pcpuobj_ext`(`:35`),记录 `obj_cgroup` 与 alloc tag |
| `populated[]` | `:87` | 柔性数组位图:每 bit 代表"所有 unit 的第 i 页"是否已映射 |

### 2.2 `struct pcpu_block_md`(`mm/percpu-internal.h:20`)

chunk 级(`chunk_md`)与页级(`md_blocks[]`)共用此结构,数值单位都是 bit:

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `scan_hint` / `scan_hint_start` | `:21-22` | 位于 `contig_hint` 之前的最大已知连续空闲区;first-fit(首次适配)扫描若已知它放不下就直接跳过(`pcpu_next_hint`,`mm/percpu.c:337`) |
| `contig_hint` / `contig_hint_start` | `:24-25` | 最大连续空闲区的长度与起点;chunk 的这个值决定其槽位(`pcpu_chunk_slot`,`mm/percpu.c:242`) |
| `left_free` / `right_free` | `:27-29` | 块左/右两侧的连续空闲长度,用于合并跨块空闲区(`pcpu_next_md_free_region`,`mm/percpu.c:365`) |
| `first_free` | `:31` | 第一个空闲 bit,即扫描起点 |
| `nr_bits` | `:32` | 本块负责的 bit 数(chunk 级为 `pcpu_chunk_map_bits()`,块级为 `PCPU_BITMAP_BLOCK_BITS`) |

### 2.3 `struct pcpu_alloc_info`(`include/linux/percpu.h:86`)与 `struct pcpu_group_info`(`:79`)

`pcpu_alloc_info` 描述 first chunk 的形状,由 `pcpu_build_alloc_info()`(`mm/percpu.c:2814`)按 NUMA 距离分组后生成,交给 `pcpu_setup_first_chunk()` 解析;由 `pcpu_alloc_alloc_info()`(`mm/percpu.c:2422`)用 memblock 分配。

| 字段 | 含义 |
| ---- | ---- |
| `static_size` | `.data..percpu` 段大小(`__per_cpu_end - __per_cpu_start`) |
| `reserved_size` | 预留给模块静态 percpu 变量的区域;x86_64 取 `PERCPU_MODULE_RESERVE`(8 KiB,`include/linux/percpu.h:19`;`arch/x86/kernel/setup_percpu.c:43`),只由 `__alloc_reserved_percpu()`(`include/linux/percpu.h:144`)服务 |
| `dyn_size` | first chunk 动态区最小尺寸;不得小于 `PERCPU_DYNAMIC_EARLY_SIZE`(`mm/percpu.c:2609`),通用路径传 `PERCPU_DYNAMIC_RESERVE`(`include/linux/percpu.h:71`,`PERCPU_DYNAMIC_SIZE_SHIFT` 为 10,`CONFIG_KMALLOC_PARTITION_CACHES` 下为 12/13,`:41-47`) |
| `unit_size` | 每个 unit 的字节数,页对齐且 ≥ `PCPU_MIN_UNIT_SIZE`(32 KiB,`include/linux/percpu.h:25`) |
| `atom_size` | 分配原子尺寸;x86_64 取 `PMD_SIZE`,让 embed 的首块可按 2 MiB 大页映射(`arch/x86/kernel/setup_percpu.c:144`) |
| `alloc_size` | 每次物理分配的尺寸,是 `atom_size` 的整数倍;`alloc_size / unit_size` 即每次分配容纳的 unit 数(upa) |
| `nr_groups` / `groups[]` | 组数与每组一个 `struct pcpu_group_info`(`:79`);注释写 "0 if grouping unnecessary",但 `pcpu_setup_first_chunk()` 要求 `> 0`(`mm/percpu.c:2598`)。`pcpu_group_info` 含 `nr_units`(`:80`,取整到 upa 倍数)、`base_offset`(`:81`,本组首 unit 相对 `base_addr` 的偏移,embed 路径按实际地址回填,`mm/percpu.c:3113`)、`cpu_map`(`:82`,unit → cpu,空槽为 `NR_CPUS`) |

### 2.4 全局变量(`mm/percpu.c`)

| 变量 | 行 | 说明 |
| ---- | -- | ---- |
| `pcpu_unit_pages` / `pcpu_unit_size` / `pcpu_nr_units` / `pcpu_atom_size` | `:132-135` | 每个 unit 的页数 / 字节数、unit 总数(含空 unit)、来自 `ai->atom_size` 的分配原子尺寸;全部 `__ro_after_init` |
| `pcpu_nr_slots` / `pcpu_free_slot` / `pcpu_sidelined_slot` / `pcpu_to_depopulate_slot` | `:136-139` | 槽位总数与三个特殊槽位 |
| `pcpu_low_unit_cpu` / `pcpu_high_unit_cpu` | `:143-144` | unit 偏移最小/最大的 CPU,cache/TLB 刷新只刷这两端之间 |
| `pcpu_base_addr` | `:147` | first chunk 起始(含静态区);`__per_cpu_offset` 与 `__addr_to_pcpu_ptr()` 的基准 |
| `pcpu_unit_map` / `pcpu_unit_offsets` | `:149-150` | cpu → unit 号 / cpu → unit 相对 `pcpu_base_addr` 的偏移 |
| `pcpu_nr_groups` / `pcpu_group_offsets` / `pcpu_group_sizes` | `:153-155` | 组偏移与尺寸,vm 后端建 chunk 时按组申请 vmalloc 区 |
| `pcpu_first_chunk` / `pcpu_reserved_chunk` | `:162` / `:169` | 首块(服务动态区)与可选的 reserved chunk |
| `pcpu_lock` / `pcpu_alloc_mutex` | `:171` / `:172` | 自旋锁保护全部内部数据;互斥锁串行化 chunk 创建/销毁与 [de]populate(可睡眠) |
| `pcpu_chunk_lists` | `:174` | 槽位数组,每项一条 chunk 链表 |
| `pcpu_nr_empty_pop_pages` / `pcpu_nr_populated` | `:180` / `:188` | 全局"已映射且整页空闲"的页槽数(reserved 与 isolated chunk 不计入)/ 已映射页槽数,`pcpu_nr_pages()`(`:3382`)乘 `pcpu_nr_units` 后成为 `/proc/meminfo` 的 `Percpu` |
| `pcpu_balance_work` / `pcpu_async_enabled` / `pcpu_atomic_alloc_failed` | `:197-199` | 均衡工作项、异步是否已启用(`percpu_enable_async()`,`:3392`)、上次原子分配是否失败 |
| `__per_cpu_offset[NR_CPUS]` | `include/asm-generic/percpu.h:34`;x86 定义在 `arch/x86/kernel/setup_percpu.c:32` | 每 CPU 地址偏移:`per_cpu_ptr(p, cpu) = p + __per_cpu_offset[cpu]` |

### 2.5 `struct pcpuobj_ext`(`mm/percpu-internal.h:35`)与 `struct percpu_stats`(`:169`)

`pcpuobj_ext` 仅在 `CONFIG_MEMCG` 或 `CONFIG_MEM_ALLOC_PROFILING` 下存在(`NEED_PCPUOBJ_EXT`,`:45`),放 `struct obj_cgroup *cgroup` 与 `union codetag_ref tag`;是否分配 `obj_exts[]` 由 `need_pcpuobj_ext()`(`:90`)决定。`percpu_stats`(`CONFIG_PERCPU_STATS`)记录分配/释放次数、当前与峰值分配数、chunk 数、最小/最大分配尺寸(`:170-177`),由 `pcpu_stats_area_alloc()`(`:202`)等在 `pcpu_lock` 下更新。

### 2.6 v7.3.9 中已不存在的旧名字

| 旧名 | 现状 |
| ---- | ---- |
| `pcpu_alloc_size()` | 无;尺寸换算内联在 `pcpu_alloc_noprof()`:`size = ALIGN(size, PCPU_MIN_ALLOC_SIZE); bits = size >> PCPU_MIN_ALLOC_SHIFT`(`mm/percpu.c:1775-1776`),计费尺寸见 `pcpu_obj_full_size()` |
| `pcpu_atomic_alloc()` / `pcpu_mem_alloc()` | 无;分别由 `is_atomic = !gfpflags_allow_blocking(gfp)`(`:1763`)与 `pcpu_mem_zalloc()`/`pcpu_mem_free()`(`:504`/`:521`,仅元数据)承担 |
| `pcpu_chunk_type`、memcg 与 root 两套 chunk | 不存在;文件头注释(`mm/percpu.c:39-41`)仍提到 "memcg-awareness",但计费已改到 `obj_exts[]`,槽位不再按 memcg 分套(推测注释过时) |
| `struct pcpu_alloc_info::use_cpu/use_group/units`、`pcpu_page_to_addr()`、`pcpu_slot[]` | 均不存在;对应 `nr_groups`/`groups[]`、`pcpu_chunk_addr()`(`mm/percpu.c:275`)、`pcpu_chunk_lists[]`(`mm/percpu.c:174`) |

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    K["start_kernel() → setup_per_cpu_areas()<br/>init/main.c:1031"] --> E["pcpu_embed_first_chunk()<br/>mm/percpu.c:3025"]
    K --> P["pcpu_page_first_chunk()<br/>mm/percpu.c:3203(pcpu_page_first_chunk)  [回退]"]
    E --> BI["pcpu_build_alloc_info()<br/>按 NUMA 距离分组"]
    P --> BI
    BI --> S["pcpu_setup_first_chunk()<br/>mm/percpu.c:2573"]
    S --> FC["pcpu_alloc_first_chunk()<br/>first / reserved chunk, immutable"]
    A["alloc_percpu(type)"] --> PA["pcpu_alloc_noprof()<br/>mm/percpu.c:1736"]
    PA --> F["pcpu_find_block_fit() → pcpu_alloc_area()<br/>按槽位扫 chunk"]
    F -->|"页未映射"| POP["pcpu_populate_chunk()<br/>mm/percpu-vm.c:297 → buddy"]
    F -->|"无空间"| NC["pcpu_create_chunk()<br/>mm/percpu-vm.c:354 → pcpu_get_vm_areas()"]
    FR["free_percpu()"] --> FA["pcpu_free_area()<br/>mm/percpu.c:1276"]
    FA -->|"整块空闲 / 应回收"| BW["pcpu_balance_workfn()<br/>mm/percpu.c:2205"]
    BW --> DEP["pcpu_depopulate_chunk() / pcpu_destroy_chunk()<br/>或 pcpu_balance_populated() 补页"]
```

### 3.2 chunk → unit → bit 三级布局

```text
chunk->base_addr
│  pcpu_unit_offsets[cpu0]      pcpu_unit_offsets[cpu1]        (每个 unit pcpu_unit_size 字节)
▼                              ▼
┌──────────────┬──────────────┬──────────────┬─────┐
│ unit 0 (cpu0)│ unit 1 (cpu1)│ unit 2 (cpu2)│ ... │ 共 pcpu_nr_units 个 unit(可能含空 unit)
└──────────────┴──────────────┴──────────────┴─────┘
  alloc_map[]   1 bit = 4 字节(PCPU_MIN_ALLOC_SIZE),下标 = unit 内偏移 / 4,所有 unit 共用
  bound_map[]   分配起止 bit 置 1,free 时 find_next_bit 反推长度
  populated[]   1 bit = 一页,含义是"所有 unit 的第 i 页",页槽而非物理页
  md_blocks[]   每页一个 pcpu_block_md(contig_hint / scan_hint / left_free / right_free)
  chunk_md      整张图的汇总提示,contig_hint 决定 chunk 所在槽位

first chunk = <static | [reserved] | dynamic>
  static   不由任何 chunk 管理,是 .data..percpu 的副本;reserved → pcpu_reserved_chunk(只服务模块的 __alloc_reserved_percpu())
  dynamic  → pcpu_first_chunk,两者都 immutable,后者与普通 chunk 一样进槽位参与动态分配
```

槽位规则:`pcpu_chunk_slot()`(`mm/percpu.c:242`)对满块(`free_bytes < 4` 或 `contig_hint == 0`)返回 0,整块空闲返回 `pcpu_free_slot`,否则按 `__pcpu_size_to_slot(contig_hint * 4)`(`:229`)取 `fls()` 量级。特殊槽位 `sidelined`、`free`、`to_depopulate` 排在普通槽位之后(`:2691-2694`),分配扫描只走到 `pcpu_free_slot`。

### 3.3 初始化:建立 first chunk

```text
start_kernel() → setup_per_cpu_areas()                    init/main.c:1031
  ├─ x86: arch/x86/kernel/setup_percpu.c:111
  │    ├─ pcpu_chosen_fc 默认 PCPU_FC_AUTO;32 位 NUMA 强制 PCPU_FC_PAGE           :126-129
  │    ├─ pcpu_embed_first_chunk(PERCPU_FIRST_CHUNK_RESERVE, dyn_size, PMD_SIZE/PAGE_SIZE, ...)
  │    │     mm/percpu.c:3025
  │    │     ├─ pcpu_build_alloc_info()  LOCAL_DISTANCE 的 CPU 归为一组,选 upa 使浪费 ≤ 1/3  :2814
  │    │     ├─ pcpu_fc_alloc()          每组一块 memblock(按节点)                      :2956
  │    │     ├─ memcpy 每个 unit 的 static 区;释放 unit 尾部与空 unit                  :3100-3107
  │    │     └─ pcpu_setup_first_chunk(ai, base)                                         :3120
  │    ├─ 失败则 pcpu_page_first_chunk():逐页 memblock + vm_area_register_early() + __pcpu_map_pages()
  │    │     mm/percpu.c:3203 → pcpu_setup_first_chunk(ai, vm.addr)  :3283
  │    └─ __per_cpu_offset[cpu] = (pcpu_base_addr - __per_cpu_start) + pcpu_unit_offsets[cpu]
  │       同时写入 per_cpu(this_cpu_off, cpu)(供 arch_raw_cpu_ptr 读取)             :163-166
  └─ 通用(!HAVE_SETUP_PER_CPU_AREA): mm/percpu.c:3313 embed 后算 __per_cpu_offset;UP: mm/percpu.c:3343 单 unit
     所有路径最后都调 pcpu_setup_first_chunk(ai, base_addr)(mm/percpu.c:2573):校验 ai、展开 groups[] →
     pcpu_unit_map[]/pcpu_unit_offsets[]、算槽位、pcpu_alloc_first_chunk() 建 first/reserved chunk、写 pcpu_base_addr(详见 4.5 节)
```

要点:(1)first chunk **不走** `pcpu_populate_chunk()`,`pcpu_alloc_first_chunk()` 建立时直接把 `populated[]` 填满并标记 `immutable`;(2)`pcpu_setup_first_chunk()` 只做"解析与记账",物理内存来自 embed(memblock)或 page(逐页);(3)`percpu_enable_async()` 是 `subsys_initcall`(`mm/percpu.c:3397`),此前 `pcpu_schedule_balance_work()` 为空操作。

### 3.4 分配:`pcpu_alloc_noprof()`

```text
alloc_percpu(type) / __alloc_percpu_gfp() → alloc_hooks(pcpu_alloc_noprof(size, align, reserved, gfp))
  mm/percpu.c:1736
  ├─ 参数归一化:align ≥ 4,size 向上取整到 4 的倍数,bits = size/4          :1772-1776
  │   size > PCPU_MIN_UNIT_SIZE(32K)、align > PAGE_SIZE 或非 2 的幂 → WARN 并返回 NULL  :1779
  ├─ pcpu_gfp = gfp & (GFP_NOIO|__GFP_NORETRY|__GFP_NOWARN);is_atomic = !gfpflags_allow_blocking  :1762-1763
  ├─ pcpu_memcg_pre_alloc_hook():仅 __GFP_ACCOUNT 且非 root memcg 时 obj_cgroup_charge()   :1616
  ├─ 非原子:mutex_lock_killable(&pcpu_alloc_mutex)(__GFP_NOFAIL 用 mutex_lock)             :1795-1801
  ├─ spin_lock_irqsave(&pcpu_lock);reserved 分配只在 pcpu_reserved_chunk 里找             :1806-1821
  ├─ restart: for slot = pcpu_size_to_slot(size) .. pcpu_free_slot                           :1825
  │     pcpu_find_block_fit() 失败且 slot < PCPU_SLOT_FAIL_THRESHOLD(3) → chunk 降到 slot 0 :1831-1832
  │     成功 → pcpu_alloc_area() → pcpu_reintegrate_chunk() → area_found                  :1836-1839
  ├─ 全部失败:原子路径直接报错;否则 pcpu_create_chunk()(若 free_slot 为空)后 goto restart    :1846-1865
  ├─ area_found:pcpu_nr_empty_pop_pages < LOW(2) → pcpu_schedule_balance_work()              :1870
  ├─ 非原子:for_each_clear_bitrange_from(populated) → pcpu_populate_chunk() + pcpu_chunk_populated()
  │   失败则 pcpu_free_area() 回滚                                                           :1882-1895
  └─ 对每个 possible cpu memset 清零;ptr = __addr_to_pcpu_ptr(chunk->base_addr + off);
     memcg/alloc_tag 钩子                                                                     :1901-1913
```

`pcpu_find_block_fit()`(`mm/percpu.c:1110`)先用 `pcpu_check_block_hint()` 检查 chunk 级 `contig_hint`,放不下就跳过该 chunk;原子分配额外要求 `pcpu_is_populated()`(`:1073`)为真。

### 3.5 释放与回收

```text
free_percpu(ptr)                                        mm/percpu.c:2241
  ├─ addr = __pcpu_ptr_to_addr(ptr);chunk = pcpu_chunk_addr_search(addr)   :2254-2255
  │     先查 first/reserved chunk,否则加当前 cpu 的 unit 偏移后 vmalloc_to_page() 取 page->private  :1594-1612
  ├─ spin_lock_irqsave(&pcpu_lock);size = pcpu_free_area(chunk, off)       :2259
  │     alloc_map/bound_map 校验 → find_next_bit(bound_map) 得长度 → bitmap_clear
  │     → pcpu_block_update_hint_free() → pcpu_chunk_relocate()            :1276-1313
  ├─ memcg / alloc_tag 解计费钩子                                          :2268-2270
  ├─ chunk 整块空闲且 free_slot 里已有别的空块 → need_balance               :2277-2284
  ├─ 否则 pcpu_should_reclaim_chunk() → pcpu_isolate_chunk() → need_balance :2285-2288
  └─ pcpu_schedule_balance_work()(pcpu_async_enabled 时 schedule_work)     :201-204

pcpu_balance_workfn()   memalloc_noio_save() → pcpu_alloc_mutex → pcpu_lock   mm/percpu.c:2205
  ├─ pcpu_balance_free(false)   保留 1 个完全空闲 chunk,其余 depopulate + destroy   :1960
  ├─ pcpu_reclaim_populated()   扫 to_depopulate 链表,从尾部 depopulate 空页;       :2107
  │                             空页低于 HIGH(4) 或整块空闲 → pcpu_reintegrate_chunk(),否则挪到 sidelined :2189-2193
  ├─ pcpu_balance_populated()   从最满的 chunk 开始补页到 nr_to_pop 归零,不够就 pcpu_create_chunk() 再试  :2014
  └─ pcpu_balance_free(true)    再清一遍没有空页的空 chunk
```

回收判定 `pcpu_should_reclaim_chunk()`(`mm/percpu-vm.c:415`):排除 first/reserved chunk;已 isolated 且还有空页则继续,否则要求"本 chunk 空页 ≥ 1/4 页数"且"全局空页数 > HIGH + 本 chunk 空页数"。sidelined 槽位在 `pcpu_free_slot` 之后,分配扫描碰不到它,其中的 chunk 仅由 `pcpu_reclaim_populated()` 在 `pcpu_nr_empty_pop_pages < HIGH` 时重新引入。`km` 后端的同名函数恒返回 `false`(`mm/percpu-km.c:134`)。

### 3.6 per-CPU 指针的地址翻译

percpu 指针(`void __percpu *`)是**不带 CPU 信息的伪地址**:`__addr_to_pcpu_ptr(addr) = addr - pcpu_base_addr + __per_cpu_start`(`mm/percpu.c:115`),反过来 `__pcpu_ptr_to_addr(ptr) = ptr + pcpu_base_addr - __per_cpu_start`(`:121`)。真正的地址由 `per_cpu_ptr()` 加偏移得到:

```text
per_cpu_ptr(p, cpu) = RELOC_HIDE(p, __per_cpu_offset[cpu])
__per_cpu_offset[cpu] = (pcpu_base_addr - __per_cpu_start) + pcpu_unit_offsets[cpu]

静态变量 var(位于 .data..percpu 偏移 o):
  per_cpu(var, cpu) 落在 pcpu_base_addr + unit_offset[cpu] + o  ← 即 cpu 所在 unit 的第 o 字节

动态分配 ptr = __addr_to_pcpu_ptr(chunk->base_addr + off):
  per_cpu_ptr(ptr, cpu) 落在 chunk->base_addr + unit_offset[cpu] + off  ← pcpu_chunk_addr(chunk, cpu, 0) + off
```

`raw_cpu_ptr()` 在 x86 上由 `arch_raw_cpu_ptr()` 读 `%gs` 相对变量 `this_cpu_off`(`__per_cpu_offset[cpu]` 的副本)再相加(`arch/x86/include/asm/percpu.h:62`),通用版本是 `SHIFT_PERCPU_PTR(ptr, __my_cpu_offset)`(`include/asm-generic/percpu.h:46,59`)。

## 4. 关键代码走读

### 4.1 `mm/percpu.c:1736(pcpu_alloc_noprof)`:槽位扫描与新建 chunk

```c
restart:
	/* search through normal chunks */
	for (slot = pcpu_size_to_slot(size); slot <= pcpu_free_slot; slot++) {
		list_for_each_entry_safe(chunk, next, &pcpu_chunk_lists[slot],
					 list) {
			off = pcpu_find_block_fit(chunk, bits, bit_align,
						  is_atomic);
			if (off < 0) {
				if (slot < PCPU_SLOT_FAIL_THRESHOLD)
					pcpu_chunk_move(chunk, 0);
				continue;
			}

			off = pcpu_alloc_area(chunk, bits, bit_align, off);
			if (off >= 0) {
				pcpu_reintegrate_chunk(chunk);
				goto area_found;
			}
		}
	}
	/* ... 放锁;原子路径报错;否则: */
	if (list_empty(&pcpu_chunk_lists[pcpu_free_slot])) {
		chunk = pcpu_create_chunk(pcpu_gfp);
		/* ... 失败 goto fail;成功后重新持锁 */
		pcpu_chunk_relocate(chunk, -1);
	} else {
		/* ... 重新持锁 */
	}

	goto restart;
```

- **槽位起点**:`pcpu_size_to_slot(size)` 把请求尺寸映射到槽位,连续空闲区小于该量级的 chunk 直接跳过;`pcpu_free_slot` 里的整块空闲 chunk 最后才检查,优先复用部分使用的 chunk。
- **放不下的 chunk 降级**:`pcpu_find_block_fit()` 只找"起始偏移",返回 -1 说明 `contig_hint` 不够;若当前槽位低于 `PCPU_SLOT_FAIL_THRESHOLD`(3),用 `pcpu_chunk_move(chunk, 0)` 踢到 slot 0 避免反复扫描。真正置位在 `pcpu_alloc_area()`;用 `list_for_each_entry_safe` 是因为 `pcpu_chunk_move()` 会把 chunk 挪出当前链表。
- **新建 chunk 必须放锁**:`pcpu_create_chunk()` 会睡眠,所以先 `spin_unlock`,建好后再持锁 `pcpu_chunk_relocate(chunk, -1)` 入槽并 `goto restart`,让并发分配走同一条竞争路径;`area_found` 后的 populate(`:1867-1898`)与对所有 CPU 的 `memset`(`:1901-1902`)见 3.4 节。

### 4.2 `mm/percpu.c:1216(pcpu_alloc_area)`:位图置位与提示更新

```c
	oslot = pcpu_chunk_slot(chunk);

	/* Search to find a fit. */
	end = min_t(int, start + alloc_bits + PCPU_BITMAP_BLOCK_BITS,
		    pcpu_chunk_map_bits(chunk));
	bit_off = pcpu_find_zero_area(chunk->alloc_map, end, start, alloc_bits,
				      align_mask, &area_off, &area_bits);
	if (bit_off >= end)
		return -1;

	if (area_bits)
		pcpu_block_update_scan(chunk, area_off, area_bits);

	/* update alloc map */
	bitmap_set(chunk->alloc_map, bit_off, alloc_bits);

	/* update boundary map */
	set_bit(bit_off, chunk->bound_map);
	bitmap_clear(chunk->bound_map, bit_off + 1, alloc_bits - 1);
	set_bit(bit_off + alloc_bits, chunk->bound_map);

	chunk->free_bytes -= alloc_bits * PCPU_MIN_ALLOC_SIZE;
	/* ... 更新 chunk_md->first_free */
	pcpu_block_update_hint_alloc(chunk, bit_off, alloc_bits);

	pcpu_chunk_relocate(chunk, oslot);

	return bit_off * PCPU_MIN_ALLOC_SIZE;
```

- **搜索窗口**:`pcpu_find_zero_area()`(`:1161`)是 `bitmap_find_next_zero_area_off()` 的改版,只在一个块加请求长度的窗口里找,并记住因对齐被跳过的最大空洞,随后 `pcpu_block_update_scan()` 回扫修正 `scan_hint`。
- **两张位图分工**:`alloc_map` 每 4 字节一个 bit 表示占用;`bound_map` 只在分配的**起点和终点**置 1、中间清 0,`pcpu_free_area()` 用 `find_next_bit(bound_map, bit_off + 1)` 就能反推长度,不必记录 size。
- **提示维护**:`pcpu_block_update_hint_alloc()`(`:808`)只在分配区间与块的 `contig_hint`/`scan_hint` 重叠时才重扫该块;`pcpu_chunk_relocate()`(`:555`)按新槽位挪动 chunk。返回值是**字节偏移**。

### 4.3 `mm/percpu.c:2241(free_percpu)`:反查 chunk 与触发回收

```c
	addr = __pcpu_ptr_to_addr(ptr);
	chunk = pcpu_chunk_addr_search(addr);
	off = addr - chunk->base_addr;

	spin_lock_irqsave(&pcpu_lock, flags);
	size = pcpu_free_area(chunk, off);
	if (size == 0) {
		spin_unlock_irqrestore(&pcpu_lock, flags);

		/* invalid percpu free */
		WARN_ON_ONCE(1);
		return;
	}

	pcpu_alloc_tag_free_hook(chunk, off, size);
	pcpu_memcg_free_hook(chunk, off, size);

	if (!chunk->isolated && chunk->free_bytes == pcpu_unit_size) {
		struct pcpu_chunk *pos;

		list_for_each_entry(pos, &pcpu_chunk_lists[pcpu_free_slot], list)
			if (pos != chunk) {
				need_balance = true;
				break;
			}
	} else if (pcpu_should_reclaim_chunk(chunk)) {
		pcpu_isolate_chunk(chunk);
		need_balance = true;
	}
	/* ... 放锁;if (need_balance) pcpu_schedule_balance_work(); */
```

- **chunk 反查**(`pcpu_chunk_addr_search`,`mm/percpu.c:1594`):先用 `pcpu_addr_in_chunk()` 看 first/reserved chunk;否则把地址加上**当前 CPU** 的 unit 偏移(保证落在已映射的 unit 里),再用后端的 `pcpu_addr_to_page()`(`vmalloc_to_page`,`mm/percpu-vm.c:392`)取页,从 `page->private` 读回 chunk(`pcpu_set_page_chunk()` 在映射时写入,`mm/percpu-vm.c:249`)。
- **释放不需要 size 参数**:`pcpu_free_area()`(`mm/percpu.c:1276`)先校验 `alloc_map` 和 `bound_map` 的起点位都为 1,再 `find_next_bit(bound_map)` 找终点并清 `alloc_map`,`pcpu_block_update_hint_free()`(`mm/percpu.c:963`)恢复空闲区;`size == 0` 表示非法指针,只 `WARN_ON_ONCE`。
- **触发回收**:chunk 整块空闲且 free_slot 里已有一个空块(保留 1 个,多的销毁),或 `pcpu_should_reclaim_chunk()` 认为空页太多,则 `pcpu_isolate_chunk()` 把它移到 `pcpu_to_depopulate_slot` 并从 `pcpu_nr_empty_pop_pages` 扣除;随后 `pcpu_schedule_balance_work()` 仅在 `pcpu_async_enabled` 为真时排队(`mm/percpu.c:201`)。`free_percpu()` 只拿自旋锁、不睡眠,可在原子上下文调用。

### 4.4 `mm/percpu-vm.c:297(pcpu_populate_chunk)`:为所有 unit 补页并映射

```c
static int pcpu_populate_chunk(struct pcpu_chunk *chunk,
			       int page_start, int page_end, gfp_t gfp)
{
	struct page **pages;

	pages = pcpu_get_pages(gfp);
	if (!pages)
		return -ENOMEM;

	if (pcpu_alloc_pages(chunk, pages, page_start, page_end, gfp))
		return -ENOMEM;

	if (pcpu_map_pages(chunk, pages, page_start, page_end, gfp)) {
		pcpu_free_pages(chunk, pages, page_start, page_end);
		return -ENOMEM;
	}
	pcpu_post_map_flush(chunk, page_start, page_end);

	return 0;
}
```

- **上下文**:在 `pcpu_alloc_mutex` 下、允许睡眠;调用方先释放 `pcpu_lock`,完成后重新持锁调 `pcpu_chunk_populated()`(`mm/percpu.c:1513`)记账。`pcpu_get_pages()`(`mm/percpu-vm.c:35`)是 `pcpu_nr_units * pcpu_unit_pages` 大小的静态页数组缓存,下标 `pcpu_page_idx(cpu, i)`(`mm/percpu.c:265`)。
- **按 CPU 分配与映射**:`pcpu_alloc_pages()`(`mm/percpu-vm.c:90`)对每个 possible cpu 用 `alloc_pages_node(cpu_to_node(cpu), gfp | __GFP_HIGHMEM, 0)` 取一页——unit 与 NUMA 节点对应,是 percpu 的 NUMA 局部性来源;`pcpu_map_pages()`(`:235`)对每个 cpu 调 `__pcpu_map_pages()` → `vmap_pages_range_noflush()` 并把 `chunk` 写进 `page->private`。反向的 `pcpu_depopulate_chunk()`(`:333`)依次 `pcpu_pre_unmap_flush()` → `pcpu_unmap_pages()` → `pcpu_free_pages()`,TLB 刷新由调用方批量执行 `pcpu_post_unmap_tlb_flush()`(`:193`)。

### 4.5 `mm/percpu.c:2573(pcpu_setup_first_chunk)`:解析 ai 并建立首块

```c
	for (group = 0, unit = 0; group < ai->nr_groups; group++, unit += i) {
		const struct pcpu_group_info *gi = &ai->groups[group];

		group_offsets[group] = gi->base_offset;
		group_sizes[group] = gi->nr_units * ai->unit_size;

		for (i = 0; i < gi->nr_units; i++) {
			cpu = gi->cpu_map[i];
			if (cpu == NR_CPUS)
				continue;
			/* ... PCPU_SETUP_BUG_ON(cpu >= nr_cpu_ids) 等 */
			unit_map[cpu] = unit + i;
			unit_off[cpu] = gi->base_offset + i * ai->unit_size;
		}
	}
	pcpu_nr_units = unit;
	/* ... */
	pcpu_sidelined_slot = __pcpu_size_to_slot(pcpu_unit_size) + 1;
	pcpu_free_slot = pcpu_sidelined_slot + 1;
	pcpu_to_depopulate_slot = pcpu_free_slot + 1;
	pcpu_nr_slots = pcpu_to_depopulate_slot + 1;
	/* ... */
	tmp_addr = (unsigned long)base_addr + static_size;
	if (ai->reserved_size)
		pcpu_reserved_chunk = pcpu_alloc_first_chunk(tmp_addr,
						ai->reserved_size);
	tmp_addr = (unsigned long)base_addr + static_size + ai->reserved_size;
	pcpu_first_chunk = pcpu_alloc_first_chunk(tmp_addr, dyn_size);
	/* ... */
	pcpu_base_addr = base_addr;
```

- **cpu → unit 的双向表**:`unit_map[cpu]` 是全局 unit 号(vm 后端用它算页数组下标),`unit_off[cpu]` 是该 cpu 的 unit 起点相对 `base_addr` 的偏移;空 unit 跳过但 `unit` 计数仍前进,所以 `pcpu_nr_units` 含空 unit。`pcpu_low/high_unit_cpu` 由 `unit_off` 的最小/最大值决定;embed 路径下各组地址不连续,刷新范围可能很大,这是 embed 在 NUMA 上"稀疏"的代价。分配循环的终点 `pcpu_free_slot` 包含整块空闲 chunk,但不含 sidelined 与 to_depopulate。
- **两个 chunk 共享一块地址空间**:`pcpu_alloc_first_chunk()`(`mm/percpu.c:1351`)先按页向下对齐得到 `base_addr`,`start_offset`/`end_offset` 记录两端填充并在位图里标成占用;它把 `populated[]` 全部填 1、`immutable = true`(`:1395-1396`),first chunk 永远不会被 depopulate。结尾 `pcpu_base_addr = base_addr`(`:2741`)之后,arch 代码据此填写 `__per_cpu_offset[]`。

### 4.6 `include/linux/percpu-defs.h:229(SHIFT_PERCPU_PTR)`、`:232(per_cpu_ptr)`、`:238(raw_cpu_ptr)`、`:245(this_cpu_ptr)`

```c
#define SHIFT_PERCPU_PTR(__p, __offset)					\
	RELOC_HIDE(PERCPU_PTR(__p), (__offset))

#define per_cpu_ptr(ptr, cpu)						\
({									\
	__verify_pcpu_ptr(ptr);						\
	SHIFT_PERCPU_PTR((ptr), per_cpu_offset((cpu)));			\
})

#define raw_cpu_ptr(ptr)						\
({									\
	__verify_pcpu_ptr(ptr);						\
	arch_raw_cpu_ptr(ptr);						\
})

#ifdef CONFIG_DEBUG_PREEMPT
#define this_cpu_ptr(ptr)						\
({									\
	__verify_pcpu_ptr(ptr);						\
	SHIFT_PERCPU_PTR(ptr, my_cpu_offset);				\
})
#else
#define this_cpu_ptr(ptr) raw_cpu_ptr(ptr)
#endif
```

- **`__verify_pcpu_ptr()`**(`:214`)用 sparse 地址空间标注在编译期检查实参是 `__percpu` 指针;`RELOC_HIDE()` 阻止编译器对"指针加偏移"的结果做地址假设。
- **`per_cpu_ptr()` 必须给 cpu**,访问其他 CPU 的副本(如 `/proc` 汇总)时用;远端读要配 `READ_ONCE()`,不能做 RMW(读改写)`Documentation/core-api/this_cpu_ops.rst`)。
- **`raw_cpu_ptr()`** 不检查抢占;x86 的 `arch_raw_cpu_ptr()` 直接读 `%gs` 相对变量 `this_cpu_off`,省一条指令(`arch/x86/include/asm/percpu.h:62`)。**`this_cpu_ptr()`** 默认等价于 `raw_cpu_ptr()`,开 `CONFIG_DEBUG_PREEMPT` 后改用带检查的 `my_cpu_offset`。`!CONFIG_SMP` 时 `per_cpu_ptr(p, cpu)` 退化为普通指针(`:256-264`),UP 内核因此能复用同一套 `DEFINE_PER_CPU()` 代码。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 定义位置 | 影响 |
| ---- | -------- | ---- |
| `CONFIG_SMP` | `arch/x86/Kconfig:440`(各架构) | 关闭时 `setup_per_cpu_areas()`(`mm/percpu.c:3343`)只建一个 32 KiB 的 unit,`per_cpu_ptr()` 退化为恒等映射,`.data..percpu` 段变成普通 `.data`(`include/asm-generic/percpu.h:70-72`) |
| `CONFIG_NEED_PER_CPU_EMBED_FIRST_CHUNK` | `mm/Kconfig:1044` | 编入 `pcpu_embed_first_chunk()`(`BUILD_EMBED_FIRST_CHUNK`,`mm/percpu.c:2783`);x86、arm64、riscv 等默认选中 |
| `CONFIG_NEED_PER_CPU_PAGE_FIRST_CHUNK` | `mm/Kconfig:1047` | 编入 `pcpu_page_first_chunk()` 与通用弱符号 `pcpu_populate_pte()`(`mm/percpu.c:3154`),作为 embed 失败时的回退;与 `NEED_PER_CPU_KM` 互斥(`mm/percpu-km.c:29`) |
| `CONFIG_NEED_PER_CPU_KM` | `mm/Kconfig:1039` | `!SMP \|\| !MMU` 时默认选中,后端换成 `mm/percpu-km.c`(`mm/percpu.c:1579-1582`),整块分配、不可 depopulate |
| `CONFIG_HAVE_SETUP_PER_CPU_AREA` | `mm/Kconfig:1053` | arch 自带 `setup_per_cpu_areas()`(如 `arch/x86/kernel/setup_percpu.c:111`);否则使用 `mm/percpu.c:3313` 的通用 embed 版本 |
| `CONFIG_PERCPU_STATS` | `mm/Kconfig:1287` | 编入 `mm/percpu-stats.c`,提供 `/sys/kernel/debug/percpu_stats`;`struct pcpu_chunk` 多出 `nr_alloc`/`max_alloc_size` |
| `CONFIG_DEBUG_PREEMPT` | `lib/Kconfig.debug:1368` | `this_cpu_ptr()` 改用带检查的 `my_cpu_offset`;`__this_cpu_*()` 的 `__this_cpu_preempt_check()` 生效 |
| `CONFIG_MEMCG` / `CONFIG_MEM_ALLOC_PROFILING` | `init/Kconfig:1090` / `mm/Kconfig.debug:324` | 定义 `NEED_PCPUOBJ_EXT`(`mm/percpu-internal.h:45`),chunk 多出 `obj_exts[]`;前者按 `pcpu_obj_full_size()` 计费到 `MEMCG_PERCPU_B`(`include/linux/memcontrol.h:38`) |
| `CONFIG_MODULES` | `kernel/module/Kconfig:2` | `PERCPU_MODULE_RESERVE` 取 8 KiB(`include/linux/percpu.h:19`),x86_64 把它作为 first chunk 的 reserved 区 |
| `CONFIG_DEBUG_PER_CPU_MAPS` | `lib/Kconfig.debug:971` | **不是本分配器的开关**:`mm/percpu.c` 等均不引用它;它用于 `arch/x86/mm/numa.c:86`、`mm/arch_numa.c:39` 等 NUMA 代码,校验 cpu→node 映射并把 cpumask 移出栈 |

### 5.2 运行期开关与观测点

| 接口 | 位置 | 说明 |
| ---- | ---- | ---- |
| `percpu_alloc=embed\|page` | `mm/percpu.c:2754(percpu_alloc_setup)`,`mm/percpu.c:2774` 注册为 early_param | 选择 first chunk 分配器(`enum pcpu_fc`,`include/linux/percpu.h:98`);仅在对应 Kconfig 打开时生效。x86 的 `PCPU_FC_AUTO` 在 32 位 NUMA 下自动选 page(`arch/x86/kernel/setup_percpu.c:126-129`) |
| `debug` / `loglevel=8` | `pcpu_dump_alloc_info(KERN_DEBUG, ai)`(`mm/percpu.c:2668`) | dmesg 出现 `pcpu-alloc: s.. r.. d.. u.. alloc=..*..` 分组图;`PCPU_SETUP_BUG_ON` 失败时以 `KERN_EMERG` 再打印(`:2587-2594`) |
| `/proc/meminfo` 的 `Percpu` | `fs/proc/meminfo.c:132` → `pcpu_nr_pages()`(`mm/percpu.c:3382`) | 已映射页槽 × `pcpu_nr_units`,不含元数据;`vm.percpu_pagelist_high_fraction` 是伙伴系统 PCP 的旋钮,与本分配器无关 |
| `/sys/kernel/debug/percpu_stats` | `mm/percpu-stats.c:228`(`CONFIG_PERCPU_STATS`) | 全局统计与每个 chunk 的 `nr_alloc`/`free_bytes`/`contig_bytes`/碎片 |
| tracepoint `percpu:percpu_alloc_percpu`/`_fail`、`percpu_free_percpu`、`percpu_create_chunk`、`percpu_destroy_chunk` | `include/trace/events/percpu.h:11,76,54,101,118` | 每次分配的 `size`/`align`/`atomic`/`chunk_base`/`off`,以及 chunk 生命周期 |
| `pcpu_async_enabled` / `pcpu_atomic_alloc_failed` | `mm/percpu.c:198-199` | 内部标志:前者由 `percpu_enable_async()`(`subsys_initcall`,`:3392-3397`)置真,此前不排队均衡工作;后者在原子分配失败时置真(`:1937`),下次 `pcpu_balance_populated()` 补到 `PCPU_EMPTY_POP_PAGES_HIGH`(`:2034-2037`) |

分配器本身**没有 sysctl**;`PCPU_EMPTY_POP_PAGES_LOW/HIGH`(2/4 页,`mm/percpu.c:109-110`)是编译期常量。

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph users["使用者"]
      PG["page_alloc: per_cpu_pageset"]
      SL["slub: cpu_sheaves"]
      MOD["module: __alloc_reserved_percpu"]
      GEN["DEFINE_PER_CPU() 静态变量"]
    end
    subgraph pcpu["percpu 分配器"]
      PA["pcpu_alloc_noprof()"]
      FR["free_percpu() → pcpu_balance_workfn()"]
      VM["mm/percpu-vm.c / percpu-km.c"]
    end
    subgraph lower["下层"]
      MB["memblock(启动期)"]
      BU["伙伴系统 alloc_pages_node()"]
      VMA["vmalloc: pcpu_get_vm_areas / vmap_pages_range_noflush"]
      MC["memcg / alloc_tag 钩子"]
    end
    GEN -->|"setup_per_cpu_areas()"| MB
    PG --> PA
    SL --> PA
    MOD --> PA
    PA --> VM
    FR --> VM
    VM --> VMA
    VM --> BU
    PA --> MC
    FR --> MC
```

| 方向 | 交互点 | 说明 |
| ---- | ------ | ---- |
| → memblock | `pcpu_fc_alloc()`(`mm/percpu.c:2956`)、`pcpu_alloc_alloc_info()`、`pcpu_alloc_first_chunk()` 的 `memblock_alloc_or_panic()` | first chunk 及元数据在 buddy 未就绪时分配,按节点 `memblock_alloc_try_nid()` 取局部内存 |
| → 伙伴系统 | `pcpu_alloc_pages()`(`mm/percpu-vm.c:90`)的 `alloc_pages_node(cpu_to_node(cpu), gfp \| __GFP_HIGHMEM, 0)` | 每个页槽为每个 CPU 各分配一页,释放走 `__free_page()`;`pcpu_balance_populated()` 用 `GFP_KERNEL \| __GFP_NORETRY \| __GFP_NOWARN`(`mm/percpu.c:2017`)避免触发 OOM |
| → vmalloc | `pcpu_create_chunk()`(`mm/percpu-vm.c:354`)→ `pcpu_get_vm_areas()`(`mm/vmalloc.c:4987`);`__pcpu_map_pages()` → `vmap_pages_range_noflush()`;`pcpu_addr_to_page()` → `vmalloc_to_page()` | 需要"全等"(congruent)的 vmalloc 区以保持组间偏移,从 vmalloc 顶部向下分配;销毁走 `pcpu_free_vm_areas()`(`:5231`);page 首块路径用 `vm_area_register_early()`(`:3188`) |
| ← 伙伴系统 | `zone_setup_stats()`(`mm/page_alloc.c:6412-6414`)为每个 zone `alloc_percpu()` 出 `per_cpu_pageset`/`per_cpu_zonestats` | PCP 与 vmstat 的每 CPU 副本由本分配器提供 |
| ← SLUB | `alloc_percpu(struct slub_percpu_sheaves)`(`mm/slub.c:8864`)、`alloc_percpu(struct kmem_cache_stats)`(`:7795`) | 每个 kmem_cache 的 per-CPU sheaf 容器是动态 percpu 区;SLUB 反过来提供 percpu 元数据(`pcpu_mem_zalloc()`) |
| ← 模块 | `percpu_modalloc()`(`kernel/module/main.c:469`)→ `__alloc_reserved_percpu()` | 模块静态 percpu 段必须落在 first chunk 的 reserved 区,走 `reserved = true` 分支(`mm/percpu.c:1806`) |
| → memcg / alloc_tag | `pcpu_memcg_pre_alloc_hook()`(`mm/percpu.c:1616`)、`pcpu_alloc_tag_alloc_hook()`(`:1696`) | `__GFP_ACCOUNT` 分配按 `pcpu_obj_full_size()` 计费;`CONFIG_MEM_ALLOC_PROFILING` 下记录调用点标签 |

与现有文档的关系:

- [11-mm-page-table.md](./11-mm-page-table.md):`pcpu_page_first_chunk()` 早期手工填页表(`pcpu_populate_pte()`)。
- [12-mm-buddy.md](./12-mm-buddy.md):下游。动态 chunk 的每个页槽向伙伴系统要 `num_possible_cpus()` 页;伙伴系统的 PCP(`per_cpu_pageset`)又是本分配器的用户。
- [13-mm-slub.md](./13-mm-slub.md):SLUB 的 per-CPU sheaf 容器 `s->cpu_sheaves` 用 `alloc_percpu()` 分配;percpu 元数据经 `pcpu_mem_zalloc()` 走 slab/vmalloc。
- [14-mm-virtual-memory.md](./14-mm-virtual-memory.md):vmalloc 区的占用与 `vmalloc_to_page()`;本文的 chunk 地址都落在 vmalloc 地址空间。
- [34-mm-page-fault.md](./34-mm-page-fault.md):percpu 区在内核地址空间,不走缺页路径,映射由 populate 显式完成。
- [40-mm-memcg.md](./40-mm-memcg.md):`obj_cgroup` 计费与 `MEMCG_PERCPU_B` 事件,`pcpu_memcg_*_hook()` 是 memcg 内核对象计费的一环。
- [42-mm-vmalloc.md](./42-mm-vmalloc.md):`pcpu_get_vm_areas()` 的全等区分配算法与 `vmap_pages_range_noflush()`。
- [44-mm-numa.md](./44-mm-numa.md):`pcpu_build_alloc_info()` 按 `cpu_distance_fn` 分组、`pcpu_fc_alloc()` 的按节点 memblock 分配。
- [47-mm-early-memory.md](./47-mm-early-memory.md):memblock 在 `setup_per_cpu_areas()` 阶段的角色。
- [../boot/03-init.md](../boot/03-init.md):`start_kernel()` 中 `setup_per_cpu_areas()` 的位置(`setup_arch()` 之后、`smp_prepare_boot_cpu()` 之前)。
- [../arch/x86/00-boot.md](../arch/x86/00-boot.md):x86 的 `setup_per_cpu_areas()` 如何在 embed 与 page 之间选择、如何写 `__per_cpu_offset` 与 `this_cpu_off`。

## 7. 参考资料

- `Documentation/core-api/this_cpu_ops.rst` —— `this_cpu_*()` 操作的语义、与 `per_cpu_ptr()` 的区别、远端访问注意
- `Documentation/core-api/mm-api.rst` —— 以 kernel-doc 形式收录 `mm/percpu.c` 的接口注释
- `Documentation/admin-guide/kernel-parameters.txt` —— `percpu_alloc=` 启动参数(第 5347 行)
- `Documentation/filesystems/proc.rst` —— `/proc/meminfo` 的 `Percpu` 字段(第 1259 行)
- `Documentation/mm/vmalloc.rst` —— vmalloc 地址空间(`pcpu_get_vm_areas()` 所在)
- `Documentation/mm/physical_memory.rst` —— 伙伴系统与 PCP(per-CPU pagesets)
- `Documentation/mm/allocation-profiling.rst` —— `CONFIG_MEM_ALLOC_PROFILING` 与 alloc tag

