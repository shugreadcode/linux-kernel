# 42 vmalloc 与内核虚拟地址空间:vmalloc/ioremap/memremap

> **对应源码**:`mm/vmalloc.c`、`mm/ioremap.c`、`mm/memremap.c`、`mm/execmem.c`、`mm/early_ioremap.c`、`arch/x86/mm/ioremap.c`、`include/linux/vmalloc.h`、`include/linux/io.h`、`kernel/iomem.c`
> **内核版本**:v7.3.9

## 1. 概述

`vmalloc()` 家族提供**虚拟地址连续、物理页可以不连续**的大块内核内存:伙伴系统(`[12-mm-buddy.md](./12-mm-buddy.md)`)只保证物理连续,而内核栈、模块、BPF、驱动大缓冲区只要求地址连续。做法是从伙伴系统按页取页,再在内核虚拟地址空间(kernel virtual address space,vmalloc 区)申请连续虚拟区间并逐页填进 `init_mm` 页表。同一套基础设施还承载三件事:`ioremap()` 把设备的 MMIO(memory-mapped I/O,内存映射 I/O)区域映射进内核;`memremap()` 把系统内存或持久内存映射成普通指针(不带 `__iomem`);`execmem_alloc()` 为模块/kprobes/ftrace/BPF 分配可执行的代码区间。

v7.3.9 有三处与旧文档不同:

- **KVA(kernel virtual address)分配器已分节点**:`vmap_area_root`/`vmap_area_list`/`vmap_area_lock` 已不存在,改为每个 `vmap_node` 的 `busy`(在用)与 `lazy`(待回收)增广红黑树,外加全局 `free_vmap_area_lock` 保护空闲树(`mm/vmalloc.c:894`-`:921`);
- **页表填充入口改名**:`map_kernel_range()`/`unmap_kernel_range()`/`vunmap_page_range()` 已删除,`vmalloc` 用 `vmap_pages_range()`(`mm/vmalloc.c:743`),`ioremap` 用 `vmap_page_range()`(`mm/vmalloc.c:355`),都在 `vmap_pte_range()` 里 `set_pte_at(&init_mm, ...)`;
- **`__vunmap()` 已拆开**:`vfree()`(`mm/vmalloc.c:3484`)与 `vunmap()`(`mm/vmalloc.c:3525`)直接调用 `remove_vm_area()`;`memremap()`/`devm_memremap()` 在 `kernel/iomem.c`,`mm/memremap.c` 只剩 ZONE_DEVICE 的 `memremap_pages()`。

分工:

| 层 | 职责 | 主要文件 / 函数 |
| -- | ---- | --------------- |
| **KVA 分配器 / 页映射** | 在 `VMALLOC_START`-`VMALLOC_END` 之间分配/回收虚拟区间(free/busy/lazy 树 + 节点池);把 `struct page *[]` 或物理地址填进内核页表并刷 TLB | `mm/vmalloc.c`:`alloc_vmap_area()`、`free_vmap_area()`、`vmap_pages_range()`、`vmap_page_range()`、`vunmap_range()` |
| **vmalloc API** | `vmalloc/vzalloc/vmalloc_user/vmalloc_32/vfree`、`vmap/vunmap`、`vm_map_ram` | `mm/vmalloc.c`、`include/linux/vmalloc.h` |
| **ioremap** | 校验物理地址与 PAT 内存类型,申请 `VM_IOREMAP` 区间并映射;`iounmap` | `arch/x86/mm/ioremap.c`(x86)、`mm/ioremap.c`(通用回退) |
| **memremap** | 系统内存优先走直接映射(direct map),否则按 WB/WT/WC 做 ioremap;`memremap_pages()` 为 ZONE_DEVICE 建 `struct page` | `kernel/iomem.c`、`mm/memremap.c` |
| **execmem / 早期映射** | 按类型在可执行地址范围分配并做 ROX(read-only execute)缓存;slab 未就绪时用 fixmap `FIX_BTMAP` 槽位临时映射 | `mm/execmem.c`、`include/linux/execmem.h`、`mm/early_ioremap.c` |

## 2. 关键数据结构

### 2.1 x86_64 的 vmalloc 区:`VMALLOC_START`/`VMALLOC_END`

| 宏 / 变量 | 定义位置 | 含义 |
| --------- | -------- | ---- |
| `vmalloc_base` | `arch/x86/kernel/head64.c:65`(初值 `__VMALLOC_BASE_L4`,`arch/x86/include/asm/pgtable_64_types.h:107`;五级页表改为 `__VMALLOC_BASE_L5`,`arch/x86/kernel/head64.c:245`) | vmalloc 区起点,运行期变量;`CONFIG_RANDOMIZE_MEMORY` 下由 `arch/x86/mm/kaslr.c:58` 随机化 |
| `VMALLOC_START` / `VMALLOC_SIZE_TB` | `arch/x86/include/asm/pgtable_64_types.h:116` / `:117` | `VMALLOC_START` 即 `vmalloc_base`;大小按 `pgtable_l5_enabled()` 选 32 TB 或 12800 TB(`:110`-`:111`) |
| `VMEMORY_END` / `VMALLOC_END` | `:130`、`:133`(非 KMSAN)/`:151`(KMSAN) | `VMALLOC_START + (VMALLOC_SIZE_TB << 40) - 1`;KMSAN 构建留 3/4 给 shadow/origin |
| `VMALLOC_TOTAL` / `MODULES_VADDR` / `MODULES_END` | `include/linux/vmalloc.h:289` / `arch/x86/include/asm/pgtable_64_types.h:171` / `:174` | `VMALLOC_END - VMALLOC_START` / 模块区起止(execmem 默认范围) |

> v7.3.9 **没有** `CONFIG_X86_5LEVEL`(全树无定义),五级页表由 `X86_FEATURE_LA57` 决定:`pgtable_l5_enabled()`(`arch/x86/include/asm/pgtable_64_types.h:36`),故 `VMALLOC_SIZE_TB`/`VMALLOC_END` 是运行期求值。

### 2.2 `struct vm_struct` — `include/linux/vmalloc.h:52`

vmalloc/vmap/ioremap 区间的描述符:`__get_vm_area_node()` 用 `kzalloc_node()` 分配,`vfree()`/`vunmap()`/`iounmap()` 用 `kfree()` 释放。

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `next` / `llnode`(union) | `:54`-`:55` | `next`:`vmalloc_init()` 之前的 `vmlist` 早期登记;`llnode`:失败路径延迟释放半初始化的 `vm_struct`(`defer_vm_area_cleanup()`,`mm/vmalloc.c:3820`) |
| `addr` / `size` | `:58` / `:59` | 页对齐的虚拟起始地址 / 区间总长度(**含尾部 guard page**),真实大小用 `get_vm_area_size()`(`:236`)取 |
| `flags` | `:60` | 见 2.4 |
| `pages` / `page_order` / `nr_pages` | `:61` / `:63`(`CONFIG_HAVE_ARCH_HUGE_VMALLOC`)/ `:65` | 页指针数组(`vmalloc` 拥有,`ioremap` 下为 `NULL`)/ 大页阶数 / 以 `PAGE_SIZE` 计的页数(大页被 `split_page()` 拆开) |
| `phys_addr` / `caller` / `requested_size` | `:66`-`:68` | `ioremap` 的页对齐物理地址(`iounmap()` 用它 `memtype_free()`)/ 分配者返回地址(`/proc/vmallocinfo` 显示符号)/ 对齐前请求大小 |

### 2.3 `struct vmap_area` 与 KVA 分配器全局状态 — `include/linux/vmalloc.h:71`、`mm/vmalloc.c`

`vmap_area`(VA)是虚拟区间本身,对象来自 slab 缓存 `vmap_area_cachep`(`KMEM_CACHE(vmap_area, SLAB_PANIC)`,`mm/vmalloc.c:5540`;每 CPU 预载 `ne_fit_preload_node`,`:928`)。同一对象依次"换树":free 树 → 某节点 busy 树 → 该节点 lazy 树 → 合并回 free 树。全局 `vmap_lazy_nr`(`:1094`)统计 lazy 页数,超过 `lazy_max_pages()`(`:2205`,`fls(num_online_cpus()) × 8192` 页)就调度 `drain_vmap_work`;`vmap_initialized`(`:895`)置 `true` 前只有 `vm_area_register_early()` 可用(早期 `vm_struct` 挂在 `vmlist`,`:3125`)。

| 字段 / 变量 | 定义位置 | 含义 |
| ----------- | -------- | ---- |
| `va_start` / `va_end` | `include/linux/vmalloc.h:72`-`:73` | 区间 `[va_start, va_end)` |
| `rb_node` / `list` | `:75` / `:76` | 地址排序的红黑树节点(free 树以 `RB_DECLARE_CALLBACKS_MAX` 维护 `subtree_max_size` 增广,`mm/vmalloc.c:1086`,O(log n) 找"能放下 size 的最小空闲块")/ 地址排序链表,O(1) 取前驱后继做合并 |
| `subtree_max_size` / `vm`(union) | `:84`-`:87` | free 树中:子树最大空闲块;busy 树中:指向 `vm_struct`(`vm_map_ram` 区间为 `NULL`) |
| `flags` | `:88` | 低 2 位 `VMAP_RAM`/`VMAP_BLOCK`(`mm/vmalloc.c:2605`-`:2606`),高位编码节点 id(`encode_vn_id()`,`:1029`) |
| `struct vmap_node { pool[], pool_lock, busy, lazy, purge_list, purge_work }` | `mm/vmalloc.c:959` | 分配节点:按大小分类的 VA 池(`MAX_VA_SIZE_PAGES` = 256,`:947`)、busy/lazy 两个 `struct rb_list`(`:936`,红黑树 + 链表 + 自旋锁) |
| `vmap_nodes` / `nr_vmap_nodes` / `vmap_zone_size` | `:982`-`:984` | 节点数组、个数(`vmap_init_nodes()` 取 `clamp(num_possible_cpus(), 1, 128)`)与分区大小(16 页),`addr_to_node_id()`(`:992`)按地址哈希 |
| `free_vmap_area_root` / `free_vmap_area_list` / `free_vmap_area_lock` | `:921` / `:909` / `:894` | **全局**空闲 VA 树/链表及自旋锁;节点池未命中时回到这里(`:2094`-`:2097`) |

### 2.4 `vm_struct->flags` — `include/linux/vmalloc.h:22`-`:40`

| 标志 | 值 | 谁设置 | 含义 |
| ---- | -- | ------ | ---- |
| `VM_IOREMAP` | `0x1` | `__ioremap_caller()`(`arch/x86/mm/ioremap.c:292`)、`generic_ioremap_prot()`(`mm/ioremap.c:36`) | 设备 MMIO;`ioremap_page_range()` 只接受此标志的区间(`mm/vmalloc.c:375`);对齐上限提到 `IOREMAP_MAX_ORDER`(x86 `PUD_SHIFT`/`PMD_SHIFT`,`arch/x86/include/asm/page_types.h:38`) |
| `VM_ALLOC` | `0x2` | `__vmalloc_node_range_noprof()`(`mm/vmalloc.c:4064`) | 页由 vmalloc 分配,`vfree()` 要释放 `pages[]`;非 `VM_ALLOC` 的区间在 `__get_vm_area_node()` 里就解除 KASAN poison(`:3262`) |
| `VM_MAP` | `0x4` | `vmap()` 调用者传入(如 `kernel/relay.c:126`) | 映射调用者的页,`vunmap()` 只拆映射 |
| `VM_USERMAP` / `VM_DMA_COHERENT` | `0x8` / `0x10` | `vmalloc_user_noprof()`(`:4261`)/ `dma_alloc_coherent()` | 允许 `remap_vmalloc_range_partial()` 映射到用户态(`:4836`) |
| `VM_UNINITIALIZED` | `0x20` | `__vmalloc_node_range_noprof()` 先置位,末尾 `clear_vm_uninitialized_flag()`(`:3208`)以 `smp_wmb()` 清除 | `vmalloc_info_show()`/`vread_iter()` 以 `smp_rmb()` 配对跳过半初始化区间 |
| `VM_NO_GUARD` | `0x40` | 调用者 | 不加 guard page;`vmap()` 强制清掉(`:3575`) |
| `VM_FLUSH_RESET_PERMS` | `0x100` | `execmem_alloc()`(`mm/execmem.c:471`)、`set_vm_flush_reset_perms()`(`include/linux/vmalloc.h:297`) | 释放时先把直接映射权限置无效、刷 TLB 再恢复(`vm_reset_perms()`,`:3374`),故不能原子上下文 `vfree` |
| `VM_KASAN` / `VM_DEFER_KMEMLEAK` / `VM_SPARSE` | `0x80` / `0x800`(或 0)/ `0x1000` | KASAN / execmem / `vm_area_map_pages()` | 已分配 shadow / 延迟 kmemleak / 区间内并非所有页 present |

### 2.5 `struct vmap_block` / `struct vmap_block_queue` — `mm/vmalloc.c:2621`、`:2609`

`vm_map_ram()` 对短期、小于 `VMAP_MAX_ALLOC`(= `BITS_PER_LONG` 页,`:2587`)的映射从 per-CPU 块队列切一段,省去 `vm_struct`/`vmap_area` 分配与 TLB 刷新:

- `vmap_block_queue`(`DEFINE_PER_CPU(struct vmap_block_queue, vmap_block_queue)`,`:2634`):`lock` 保护空闲块链表 `free`;`vmap_blocks` xarray 兼作按地址哈希的全局索引。
- `vmap_block`:`va` 是整块 `vmap_area`(`new_vmap_block()`,`:2719`,一次申请 `VMAP_BBMAP_BITS` 页,≤1024 页,`:2588`-`:2597`);`used_map[]` 由 `vb_alloc()`(`:2867`)置位、`vb_free()`(`:2923`)清位并扩大 `[dirty_min, dirty_max)`;`free`/`dirty` 为剩余与"已释放未刷 TLB"页数。

### 2.6 `MEMREMAP_*` — `include/linux/io.h:149`-`:156`

| 标志 | 值 | 含义(`memremap()` 注释,`kernel/iomem.c:41`-`:68`) |
| ---- | -- | ---- |
| `MEMREMAP_WB` | `1 << 0` | 与系统内存默认映射一致(write-back);目标就是 RAM 时**不建新映射**,直接返回 `__va()` 指针 |
| `MEMREMAP_WT` / `MEMREMAP_WC` | `1 << 1` / `1 << 2` | write-through / write-combine;映射 RAM 失败 |
| `MEMREMAP_ENC` / `MEMREMAP_DEC` | `1 << 3` / `1 << 4` | 加密 / 解密位 |

### 2.7 `struct execmem_range` — `include/linux/execmem.h:97`

`start`/`end` 为该类型可执行内存的地址范围(x86:`MODULES_VADDR + 随机偏移` 到 `MODULES_END`,`arch/x86/mm/init.c:1075`-`:1091`),`fallback_start/end` 为回退范围,`pgprot`/`alignment` 为默认权限与对齐,`flags` 取 `EXECMEM_KASAN_SHADOW`/`EXECMEM_ROX_CACHE`(`:52`-`:55`);`enum execmem_type`(`:37`)定义 `EXECMEM_MODULE_TEXT`/`KPROBES`/`FTRACE`/`BPF`/`MODULE_DATA`。

## 3. 核心流程

### 3.1 总览

```text
vmalloc()/vzalloc()/内核栈/execmem_alloc ─> __vmalloc_node_range_noprof ─> __get_vm_area_node ─┐
vmap()/vm_map_ram() ─> get_vm_area_caller(VM_MAP) ──────────────────────────────────────────────┼─> alloc_vmap_area(节点池 / free_vmap_area_root)
ioremap_*(x86) ─> __ioremap_caller ─> memtype_reserve(PAT) ─> get_vm_area_caller(VM_IOREMAP) ──┘
vmalloc:__vmalloc_area_node ─> alloc_pages_bulk_*(伙伴系统) ─> vmap_pages_range ─┐
ioremap:ioremap_page_range ─> vmap_page_range ──────────────────────────────────┼─> vmap_pte_range ─> set_pte_at(&init_mm)
释放:vfree()/vunmap()/iounmap ─> remove_vm_area ─> vunmap_range_noflush ─> lazy 树 ─> __purge_vmap_area_lazy(刷 TLB、归还 free 树)
memremap() ─> RAM? __va() : ioremap_cache / ioremap_wt / ioremap_wc
```

### 3.2 地址空间与初始化:`vmalloc_init()`

入口 `mm/mm_init.c:2680`,在 `mm_core_init()`(`mm/mm_init.c:2641`)中 `kmem_cache_init()` 之后、`execmem_init()` 之前:

`vmalloc_init()`(`mm/vmalloc.c:5529`)依次:建 `vmap_area_cachep`(`:5540`)并初始化每 CPU 的 `vmap_block_queue`/`vfree_deferred`(`:5542`-`:5553`);`vmap_init_nodes()`(`:5449`)按 `clamp(num_possible_cpus(), 1, 128)` 建节点、`vmap_zone_size` = 16 页;把 `vmlist` 导入 busy 树(`:5561`-`:5572`);`vmap_init_free_space()`(`:5407`)用空隙生成 free `vmap_area`;置 `vmap_initialized = true`(`:5578`);注册 `vmap-node` shrinker(`:5580`-`:5588`)。

- **早期登记**:`vmalloc_init()` 之前要固定地址的区间(`mm/percpu.c:3257`、`arch/x86/xen/p2m.c:412`)用 `vm_area_register_early()`(`mm/vmalloc.c:3188`)从 `VMALLOC_START` 起线性排布。所有 VA 页对齐(`offset_in_page(size) == 0`、`align` 为 2 的幂,`:2060`);`vmalloc()` 默认 `align = 1`,`vmalloc_user()` 用 `SHMLBA`。

### 3.3 虚拟区间分配:`alloc_vmap_area()`

```text
alloc_vmap_area(size, align, vstart, vend, node, gfp, va_flags, vm)   mm/vmalloc.c:2045
  ├─ node_alloc()  :2003:整个 vmalloc 区的请求且 nr_vmap_nodes > 1 时按 CPU 选节点、从 pool[] 取现成 VA  :1962;未命中则 slab 取 vmap_area
  ├─ retry:preload_this_cpu_lock(&free_vmap_area_lock)  :2094 -> __alloc_vmap_area(&free_vmap_area_root, ...)  :1856
  │         find_vmap_lowest_match():增广树里找"最小且能容纳 size+align-1"的空闲块  :1587 -> va_alloc()/va_clip()  :1824 / :1724
  │         按 FL_FIT(摘除)/ LE_FIT、RE_FIT(切一边)/ NE_FIT(两边切)裁剪空闲块
  ├─ 填 va->va_start/va_end/vm/flags 并回填 vm->addr/vm->size  :2124-2133;insert_vmap_area 到 vn->busy  :2137-2139;kasan_populate_vmalloc()  :2145-2149
  └─ overflow:reclaim_and_purge_vmap_areas() 后 retry;再失败调 vmap_notify_list;仍失败 -EBUSY   :2153-2174
```

溢出回滚:先清 lazy(顺带让节点池衰减),再经 `register_vmap_purge_notifier()`(`:2177`)让 percpu 等注册者释放 VA,最后才 `pr_warn("vmalloc_node_range for size ... failed")`。

### 3.4 `vmalloc()`:`__vmalloc_node_range_noprof()`

```text
vmalloc(size)  include/linux/vmalloc.h:151(vmalloc)  [alloc_hooks 包装]-> vmalloc_noprof  :4198 -> __vmalloc_node_noprof  :4162
  └─ __vmalloc_node_range_noprof(size, 1, VMALLOC_START, VMALLOC_END, gfp, PAGE_KERNEL, 0, node, caller)   :4025
       ├─ size 超过 totalram_pages() 直接失败  :4040;VM_ALLOW_HUGE_VMAP && vmap_allow_huge:shift = PMD_SHIFT  :4047-4056
       ├─ again:__get_vm_area_node(size, align, shift, VM_ALLOC|VM_UNINITIALIZED|vm_flags, ...)  :4064(按 shift 对齐、加 guard page  :3228-3241 -> alloc_vmap_area(..., area)  :3248)
       ├─ __vmalloc_area_node(area, gfp, prot, shift, node)   :3865
       │     ├─ pages[]:> PAGE_SIZE 递归 __vmalloc_node_noprof,否则 kmalloc_node_noprof   :3889-3894
       │     ├─ nr_pages = vm_area_alloc_pages(...):高阶先试 alloc_pages_noprof 并 split_page,order-0 走批量分配(每次 ≤100 页);不足 -> fail   :3914 / :3668 / :3922-3938
       │     ├─ memalloc_apply_gfp_scope() 后 __vmap_pages_range -> vmap_pages_pte_range -> set_pte_at(&init_mm, addr, pte, mk_pte(page, prot))   :3944-3950 / :548-578;失败 -> fail   :3953-3958
       ├─ kasan_unpoison_vmalloc();clear_vm_uninitialized_flag(area)  :4121-4129;kmemleak_vmalloc();返回  :4131-4134
       └─ fail:若用了大页,退回 shift = PAGE_SHIFT 重试一次;否则 NULL   :4136-4143
```

变体:`vzalloc_noprof()` 加 `__GFP_ZERO`(`:4241`);`vmalloc_user_noprof()` 用 `SHMLBA` + `VM_USERMAP`(`:4257`);`vmalloc_32_noprof()` 用 `GFP_VMALLOC32`(`:4485`);`vmalloc_huge_node_noprof()` 传 `VM_ALLOW_HUGE_VMAP`(`:4218`)。允许的 GFP 位见 `GFP_VMALLOC_SUPPORTED`(`:3974`-`:3978`),越界由 `vmalloc_fix_flags()` 告警修正。

### 3.5 `vmap()` / `vunmap()`

- `vmap(pages, count, flags, prot)`(`mm/vmalloc.c:3559`):`get_vm_area_caller(size, flags, caller)`(`:3296`)后 `vmap_pages_range(addr, addr+size, pgprot_nx(prot), pages, PAGE_SHIFT)`,失败 `vunmap()` 回滚;`flags` 通常为 `VM_MAP`,`vmap()` 拒绝 `VM_FLUSH_RESET_PERMS`、清掉 `VM_NO_GUARD`。
- `vunmap(addr)`(`:3525`):`remove_vm_area()` 后只 `kfree(vm)`,页属于调用者。
- `vmalloc_to_page()`(`:822`)/`vmalloc_to_pfn()`(`:881`)沿 `init_mm` 页表手工走页;`remap_vmalloc_range_partial()`(`:4816`)逐页 `vmalloc_to_page()` + `vm_insert_page()` 把 `VM_USERMAP` 区间映射进用户 VMA。

### 3.6 释放与 lazy 回收:`vfree()` → `__purge_vmap_area_lazy()`

```text
vfree(addr)                                             mm/vmalloc.c:3484
  ├─ in_interrupt() -> vfree_atomic():llist_add 到 per-CPU vfree_deferred,work 中再 vfree   :3424-3438
  ├─ remove_vm_area(addr)   :3335 -> find_unlink_vmap_area():从 busy 树摘下   :2543 -> free_unmap_vmap_area(va)   :2496
  │         ├─ flush_cache_vunmap();vunmap_range_noflush(va_start, va_end)  :2498-2499(-> __vunmap_range_noflush -> vunmap_p4d/pud/pmd/pte_range:ptep_get_and_clear 后 pmd_free_pte_page 等)
  │         ├─ debug_pagealloc 时立即 flush_tlb_kernel_range   :2500-2501
  │         └─ free_vmap_area_noflush(va)   :2461:vmap_lazy_nr += 页数,按 vn_id 插入该节点 lazy 树  :2472-2484;超过 lazy_max_pages() 则 schedule_work(&drain_vmap_work)   :2489-2490
  └─ VM_FLUSH_RESET_PERMS -> vm_reset_perms()  :3374;vm_area_free_pages();kvfree(pages);kfree(vm)  :3452-3512

__purge_vmap_area_lazy()(drain_vmap_area_work / reclaim_and_purge_vmap_areas 调用,持 vmap_purge_lock)   :2357
  └─ 各节点把 lazy 树摘到 purge_list  :2374-2385 -> 一次 flush_tlb_kernel_range(start, end)   :2398 -> purge_vmap_node() 逐 va 调 free_vmap_area()  :2319 / :1893
```

**为什么 lazy**:每次 `vfree` 都刷全局 TLB 代价太大,VA 先解除映射进 lazy 树,累积到 `lazy_max_pages()` 再一次性刷 TLB 并归还地址;`alloc_vmap_area()` 溢出时也触发。

### 3.7 `ioremap()`(x86):`__ioremap_caller()`

```text
ioremap / ioremap_uc / ioremap_wc / ioremap_wt / ioremap_prot / ioremap_encrypted / ioremap_cache   arch/x86/mm/ioremap.c:343 / :384 / :403 / :420 / :441 / :427 / :434
  └─ __ioremap_caller(phys, size, pcm, caller, encrypted)   :184(各变体只是 enum page_cache_mode 不同)
       ├─ 回绕/零长度检查、phys_addr_valid()  :198-208;__ioremap_check_mem():映射 RAM 直接拒绝  :210-218
       ├─ 页对齐(保留 offset)、去加密位  :224-232;memtype_reserve():PAT 保留并与 MTRR 协调   :234-254
       ├─ prot = PAGE_KERNEL_IO + 加密/解密 + cachemode2protval(pcm)  :261-293;get_vm_area_caller(size, VM_IOREMAP, caller);area->phys_addr = phys  :292-296
       ├─ ioremap_page_range(vaddr, vaddr + size, phys, prot)  mm/vmalloc.c:369(find_vm_area() 校验 VM_IOREMAP 与区间  :374-383;之前 memtype_kernel_map_sync  :298)
       │    └─ vmap_page_range(addr, end, phys, pgprot_nx(prot))  :355 -> vmap_range_noflush :321 -> vmap_p4d/pud/pmd_range(vmap_try_huge_pud/pmd  :207 / :144)
       │         -> vmap_pte_range -> set_pte_at(&init_mm, addr, pte, pfn_pte(pfn, prot)) :135;flush_cache_vmap :362
       └─ 成功返回 vaddr + offset;失败 free_vm_area(area) + memtype_free   :315-319

iounmap(addr)  arch/x86/mm/ioremap.c:456:is_ioremap_addr()/ISA 检查、页对齐、find_vm_area()  :460-486 -> memtype_free(p->phys_addr) -> remove_vm_area();kfree(p)  :499-501
```

与经典描述的差异:`ioremap_page_range()` **不再调用 `remap_pfn_range()`**——后者(`mm/memory.c:3355`)面向用户 VMA(`vma->vm_mm`、`VM_PFNMAP`),内核 ioremap 直接复用 `vmap_page_range()`。其它架构多数走 `mm/ioremap.c:15(generic_ioremap_prot)`/`:52(ioremap_prot)`/`:69(iounmap)`,`IOREMAP_START/END` 缺省即 `VMALLOC_START/END`(`include/linux/ioremap.h:14`-`:17`);`ioremap_np()`(非 posted 写)x86 未实现,落到 `include/asm-generic/io.h:1196` 的桩,恒返回 `NULL`。

### 3.8 `memremap()` / `devm_memremap()` / `memremap_pages()`

- `memremap(offset, size, flags)`(`kernel/iomem.c:69`):`REGION_MIXED` 直接失败(`:71`-`:82`);`MEMREMAP_WB` 且落在 RAM 时 `try_ram_remap()`(`:85`-`:93`)在 `pfn_valid && !PageHighMem && arch_memremap_can_ram_remap` 下直接返回 `__va(offset)`(`:28`-`:39`),否则 `arch_memremap_wb()`(`:95`;x86 `arch/x86/mm/ioremap.c:505` 按加密属性选 `ioremap_cache`/`ioremap_encrypted`);WT/WC 落在 RAM 则 `WARN_ONCE` 失败(`:104`-`:108`),否则依次 `ioremap_wt()`/`ioremap_wc()`(`:110`-`:114`)。
- `memunmap()`(`:120`-`:124`)只对 `is_ioremap_addr()` 的地址 `iounmap()`;`devm_memremap()`(`:137`)用 devres 托管;`memremap_pages()`(`mm/memremap.c:266`)为 ZONE_DEVICE 建 `struct page`,与 vmalloc 无关([46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md))。

### 3.9 `early_ioremap()`:fixmap 槽位

slab/页表分配器未就绪时(x86 在 `arch/x86/kernel/setup.c:952` 调 `early_ioremap_init()`),`early_ioremap()`(`mm/early_ioremap.c:223`)/`early_memremap()`(`:230`)进入 `__early_ioremap()`(`:112`):在 `FIX_BTMAPS_SLOTS` 个 `prev_map[]` 槽位里找空位,把物理地址按页填进 `FIX_BTMAP_BEGIN - NR_FIX_BTMAPS*slot` 起的 fixmap 项(x86 用静态 `bm_pte[]` 页表页与 `__early_set_fixmap()` 直接 `set_pte`,`arch/x86/mm/ioremap.c:848(early_ioremap_init)`/`:887`)。`early_iounmap()`(`:175`)清 PTE 归还槽位,`check_early_ioremap_leak()`(`:93`,`late_initcall`)报告泄漏。

### 3.10 `execmem_alloc()` / `execmem_free()`

`execmem_alloc(type, size)`(`mm/execmem.c:467`):带 `EXECMEM_ROX_CACHE` 时走 `execmem_cache_alloc()`(`:334`),否则 `execmem_vmalloc()`(`:29`)→ `__vmalloc_node_range(..., VM_FLUSH_RESET_PERMS, ...)`,主范围失败再试 `fallback`。`execmem_free()`(`:500`)先问缓存,否则 `vfree()`;`execmem_init()`(`:595`)在 `vmalloc_init()` 之后读取 `execmem_arch_setup()`(`arch/x86/mm/init.c:1066`)。

### 3.11 调试与观测

- `/proc/vmallocinfo`(`CONFIG_PROC_FS`,`proc_create_single("vmallocinfo", 0400, ...)`,`mm/vmalloc.c:5400`):`vmalloc_info_show()`(`:5319`)在各节点 `busy.lock` 下遍历 busy 链表,每行输出 `起止地址 大小 调用者 pages= phys= ioremap/vmalloc/vmap/user/dma-coherent/vpages N0=...`,末尾 `show_purge_info()`(`:5303`)列出 `unpurged vm_area`。
- tracepoints:`alloc_vmap_area`(`include/trace/events/vmalloc.h:23`)、`free_vmap_area_noflush`(`:97`)、`purge_vmap_area_lazy`(`:63`),在 `/sys/kernel/tracing/events/vmalloc/` 下。
- 统计与锁:`/proc/vmstat` 的 `nr_vmalloc`(`include/linux/mmzone.h:278`)只计 `VM_ALLOC` 的页;busy/lazy 锁按节点分散,`free_vmap_area_lock` 仅在节点池未命中时短暂持有,`vmalloc_dump_obj()`(`:5242`)用 `spin_trylock` 以免在 oops 路径卡住。

## 4. 关键代码走读

### 4.1 `mm/vmalloc.c:3219(__get_vm_area_node)`

```c
	BUG_ON(in_nmi() || in_hardirq());
	size = ALIGN(size, 1ul << shift);
	if (flags & VM_IOREMAP)
		align = 1ul << clamp_t(int, get_count_order_long(size),
				       PAGE_SHIFT, IOREMAP_MAX_ORDER);

	area = kzalloc_node(sizeof(*area), gfp_mask & GFP_RECLAIM_MASK, node);
	if (unlikely(!area))
		return NULL;

	if (!(flags & VM_NO_GUARD))
		size += PAGE_SIZE;

	/* area->flags/caller/requested_size 赋值 ... */
	va = alloc_vmap_area(size, align, start, end, node, gfp_mask, 0, area);
	if (IS_ERR(va)) {
		kfree(area);	/* 失败则释放 vm_struct */
		return NULL;
	}
	/* ... */
	if (!(flags & VM_ALLOC))
		area->addr = kasan_unpoison_vmalloc(area->addr, requested_size,
						    KASAN_VMALLOC_PROT_NORMAL);

	return area;
```

- `VM_IOREMAP` 的对齐随大小增长:`get_count_order_long(size)` 夹在 `[PAGE_SHIFT, IOREMAP_MAX_ORDER]`(x86 `PUD_SHIFT`/`PMD_SHIFT`,`arch/x86/include/asm/page_types.h:38`),物理对齐的 BAR 即可用大叶(`vmap_try_huge_pud/pmd`,`:207`/`:144`)。
- **guard page**:默认多要一页,捕获越界访问;`vm->size` 含 guard,`get_vm_area_size()` 扣除。
- `alloc_vmap_area()` 失败则释放 `vm_struct`;非 `VM_ALLOC` 区间此刻就解除 KASAN poison,`VM_ALLOC` 要等页映射好后由 `__vmalloc_node_range_noprof()` 做。

### 4.2 `mm/vmalloc.c:3865(__vmalloc_area_node)`

```c
	/* pages[]:> PAGE_SIZE 递归 __vmalloc_node_noprof(),否则 kmalloc_node_noprof()   :3889-3894 */
	area->nr_pages = vm_area_alloc_pages(
			vmalloc_gfp_adjust(gfp_mask, page_order), node,
			page_order, nr_small_pages, area->pages);
	/* ... */
	if (area->nr_pages != nr_small_pages) {
		/* ... */
		goto fail;
	}

	flags = memalloc_apply_gfp_scope(gfp_mask);
	do {
		ret = __vmap_pages_range(addr, addr + size, prot, area->pages,
				page_shift, nested_gfp);
		if (nofail && (ret < 0))
			schedule_timeout_uninterruptible(1);
	} while (nofail && (ret < 0));
	memalloc_restore_scope(flags);

	if (ret < 0)
		goto fail;	/* 映射失败同样走 fail */

	return area->addr;

fail:
	defer_vm_area_cleanup(area);
	return NULL;
```

- `pages[]` 超过一页时递归 `__vmalloc_node_noprof()`(`/proc/vmallocinfo` 显示 `vpages`);`vm_area_alloc_pages()`(`:3668`)先试高阶 `alloc_pages_noprof()` 并 `split_page()`(故 `nr_pages` 以 `PAGE_SIZE` 计),失败降阶;order-0 走批量分配(每次 ≤100 页),`NUMA_NO_NODE` 时用 mempolicy 版本。
- 映射前 `memalloc_apply_gfp_scope()` 把 `GFP_NOFS/NOIO/ATOMIC` 语义传给页表页分配,`__GFP_NOFAIL` 时循环重试。
- **失败回滚**走 `defer_vm_area_cleanup()`:把 `vm_struct` 挂到 llist,由 `cleanup_vm_area_work` 在进程上下文 `vfree()`(`remove_vm_area()` 可能睡眠),因此 `vmalloc()` 可在 `GFP_ATOMIC` 下调用。

### 4.3 `mm/vmalloc.c:4025(__vmalloc_node_range_noprof)`

```c
	/* size 超过 totalram_pages() 直接 NULL  :4040;vmap_allow_huge && VM_ALLOW_HUGE_VMAP:shift = PMD_SHIFT,align 随之提升  :4047-4056 */
again:
	area = __get_vm_area_node(size, align, shift, VM_ALLOC |
				  VM_UNINITIALIZED | vm_flags, start, end, node,
				  gfp_mask & ~__GFP_SKIP_KASAN, caller);
	/* ... __GFP_NOFAIL 时失败休眠后 goto again,否则 goto fail ... */
	ret = __vmalloc_area_node(area, gfp_mask, prot, shift, node);
	if (!ret)
		goto fail;
	/* ... */
	clear_vm_uninitialized_flag(area);

	if (!(vm_flags & VM_DEFER_KMEMLEAK))
		kmemleak_vmalloc(area, PAGE_ALIGN(size), gfp_mask);

	return area->addr;

fail:
	if (shift > PAGE_SHIFT) {
		shift = PAGE_SHIFT;
		align = original_align;
		goto again;
	}

	return NULL;
```

- `VM_ALLOW_HUGE_VMAP` 且 `vmap_allow_huge`(启动参数 `nohugevmalloc` 可关,`:69`-`:76`)时把 `shift` 提到 `PMD_SHIFT`,对齐随之提升。
- `VM_ALLOC|VM_UNINITIALIZED` 在此设置:前者让 `vfree()` 释放页,后者让 `/proc/vmallocinfo`/`vread_iter()` 跳过未初始化完的区间。
- 大页失败时 `fail:` 退回 `PAGE_SHIFT` 重试一次(`vmalloc_huge()` 的"尽量大页"语义),再失败才返回 `NULL`;成功后 `clear_vm_uninitialized_flag()` 以 `smp_wmb()` 清标志,与 `vmalloc_info_show()` 的 `smp_rmb()` 配对。

### 4.4 `mm/vmalloc.c:548(vmap_pages_pte_range)` 与 `mm/vmalloc.c:96(vmap_pte_range)`

vmalloc/vmap 路径的 `vmap_pages_pte_range()`(`:548`)核心只有一行 `set_pte_at(&init_mm, addr, pte, mk_pte(page, prot))`(`:582`,之前用 `WARN_ON` 检查 PTE 为空、页非空、pfn 合法);ioremap 路径的 `vmap_pte_range()`(`:96`)则如下:

```c
/* vmap_pte_range:映射物理地址;含大叶尝试 */
	do {
		if (unlikely(!pte_none(ptep_get(pte)))) {
			/* ... dump_page() 后 */
			BUG();
		}
#ifdef CONFIG_HUGETLB_PAGE
		size = arch_vmap_pte_range_map_size(addr, end, pfn, max_page_shift);
		if (size != PAGE_SIZE) {
			pte_t entry = pfn_pte(pfn, prot);

			entry = arch_make_huge_pte(entry, ilog2(size), 0);
			set_huge_pte_at(&init_mm, addr, pte, entry, size);
			pfn += PFN_DOWN(size);
			continue;
		}
#endif
		set_pte_at(&init_mm, addr, pte, pfn_pte(pfn, prot));
		pfn++;
	} while (pte += PFN_DOWN(size), addr += size, addr != end);
```

- 两条路径只差"页从哪来":vmalloc 路径用 `mk_pte(page)`,ioremap 路径用 `pfn_pte(pfn)`(允许无 `struct page` 的 MMIO);`lazy_mmu_mode_enable()/disable()`(`include/linux/pgtable.h:262`)是 arm64 等架构批量填页表的钩子。
- `pte_alloc_kernel_track()`(`mm/pgalloc-track.h:49`)分配页表页并记录 `PGTBL_*_MODIFIED`,顶层据此 `arch_sync_kernel_mappings()`(x86 `sync_global_pgds`,`arch/x86/mm/init_64.c:238`;见 [11-mm-page-table.md](./11-mm-page-table.md))。
- 大叶只在 ioremap 路径建立(`ioremap_max_page_shift`,`nohugeiomap` 可关到 `PAGE_SHIFT`,`:55`-`:66`);vmalloc 的大页由 `__vmap_pages_range_noflush()` 按块调 `vmap_range_noflush()`(`:682`-`:706`)。

### 4.5 `arch/x86/mm/ioremap.c:184(__ioremap_caller)`

```c
	/* 回绕/零长度检查、phys_addr_valid() 之后 ... */
	__ioremap_check_mem(phys_addr, size, &io_desc);

	/*
	 * Don't allow anybody to remap normal RAM that we're using..
	 */
	if (io_desc.flags & IORES_MAP_SYSTEM_RAM) {
		WARN_ONCE(1, "ioremap on RAM at %pa - %pa\n",
			  &phys_addr, &last_addr);
		return NULL;
	}

	/* 页对齐(保留 offset)、PHYSICAL_PAGE_MASK 去加密位   :224-232 */
	retval = memtype_reserve(phys_addr, (u64)phys_addr + size,
						pcm, &new_pcm);
	/* ... */
	area = get_vm_area_caller(size, VM_IOREMAP, caller);
	if (!area)
		goto err_free_memtype;
	area->phys_addr = phys_addr;
	vaddr = (unsigned long) area->addr;

	/* memtype_kernel_map_sync() 失败 -> err_free_area   :298 */
	if (ioremap_page_range(vaddr, vaddr + size, phys_addr, prot))
		goto err_free_area;

	ret_addr = (void __iomem *) (vaddr + offset);
```

- 入口先做回绕/零长度检查与 `phys_addr_valid()`(`:198`-`:208`);`__ioremap_check_mem()`(`:155`)用 `walk_mem_res` 判断是否 RAM/加密内存——**ioremap 不允许映射 RAM**,这是 `memremap()` 存在的理由。
- 页对齐保留 `offset` 并返回 `vaddr + offset`(与 BAR 内偏移一致);`PHYSICAL_PAGE_MASK` 去掉 SME/SEV 位;`memtype_reserve()`(`arch/x86/mm/pat.c`)向 PAT 登记并协调 MTRR,可能把 `pcm` 改为 `new_pcm`(`is_new_memtype_allowed()` 不接受则失败)。
- VA 用 `get_vm_area_caller(size, VM_IOREMAP, caller)` 申请,与 vmalloc 共用地址空间;`area->phys_addr` 供 `iounmap()` 释放 memtype;错误路径 `err_free_area` → `free_vm_area()`,`err_free_memtype` → `memtype_free()`(`:315`-`:319`)。

### 4.6 `kernel/iomem.c:69(memremap)`

```c
	int is_ram = region_intersects(offset, size,
				       IORESOURCE_SYSTEM_RAM, IORES_DESC_NONE);
	void *addr = NULL;

	/* is_ram == REGION_MIXED -> WARN_ONCE 后 NULL */
	if (flags & MEMREMAP_WB) {
		if (is_ram == REGION_INTERSECTS)
			addr = try_ram_remap(offset, size, flags);
		if (!addr)
			addr = arch_memremap_wb(offset, size, flags);
	}

	if (!addr && is_ram == REGION_INTERSECTS && flags != MEMREMAP_WB) {
		/* ... WARN_ONCE 后 */
		return NULL;
	}

	if (!addr && (flags & MEMREMAP_WT))
		addr = ioremap_wt(offset, size);

	/* 同样处理 MEMREMAP_WC -> ioremap_wc()   :113-114 */
	return addr;
```

- `MEMREMAP_WB` 是唯一允许落在 RAM 上的类型:先 `try_ram_remap()` 返回直接映射地址(零成本、cache 属性一致),不满足条件(highmem 页、架构不允许)才 `arch_memremap_wb()` 建 ioremap 映射。
- WT/WC 若落在 RAM 会因别名(alias)破坏 cache 一致性,故 `WARN_ONCE` 失败;返回值无 `__iomem`,调用者可直接解引用——这是它与 `ioremap()` 的接口差别,`memunmap()` 只对 `is_ioremap_addr()` 的地址调 `iounmap()`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 定义位置 | 影响 |
| ---- | -------- | ---- |
| `CONFIG_MMU` | `arch/x86/Kconfig:359`(`def_bool y`) | 关闭时 `vmalloc_init()`/`vmap_pages_range_noflush()` 为桩(`mm/vmalloc.h:10`-`:27`),`VMALLOC_TOTAL = 0`,`early_ioremap()` 直接返回物理地址(`mm/early_ioremap.c:288`) |
| `CONFIG_X86_5LEVEL` | **v7.3.9 不存在** | 五级页表由 `X86_FEATURE_LA57` 运行期决定,影响 `VMALLOC_SIZE_TB`(32 TB / 12800 TB)与 `__VMALLOC_BASE_L4/L5` |
| `CONFIG_HAVE_ARCH_HUGE_VMALLOC` / `CONFIG_HAVE_ARCH_HUGE_VMAP` | `arch/x86/Kconfig:196` / `:195` | `vmalloc_huge()`、`vm_struct->page_order`、`vmap_allow_huge` / ioremap 大叶(`mm/vmalloc.c:56`) |
| `CONFIG_KASAN_VMALLOC` | `lib/Kconfig.kasan:186`(x86 `arch/x86/Kconfig:200` 选中 `HAVE_ARCH_KASAN_VMALLOC`) | `alloc_vmap_area()` 中 `kasan_populate_vmalloc()` 为 VA 建 shadow 页 |
| `CONFIG_DEBUG_VM` / `CONFIG_PAGE_TABLE_CHECK`(`_ENFORCED`) | `lib/Kconfig.debug:857` / `mm/Kconfig.debug:122`、`:136` | `VM_WARN_ON*` 等额外校验 / **对 vmalloc/ioremap 无效**:`__page_table_check_*` 遇 `&init_mm == mm` 直接返回(`mm/page_table_check.c:151`),只检查用户页表 |
| `CONFIG_DEBUG_PAGEALLOC` | `mm/Kconfig.debug:11` | `free_unmap_vmap_area()` 中立即刷 TLB(`mm/vmalloc.c:2500`) |
| `CONFIG_VMAP_STACK` | `arch/Kconfig:1539`(x86_64 默认) | 内核栈用 `__vmalloc_node(THREAD_SIZE, THREAD_ALIGN, GFP_VMAP_STACK, ...)`(`kernel/fork.c:359`) |
| `CONFIG_ARCH_HAS_EXECMEM_ROX` / `CONFIG_ARCH_WANTS_EXECMEM_LATE` | `arch/Kconfig:1175`(x86 `STRICT_MODULE_RWX || STRICT_KERNEL_RWX` 时选中,`arch/x86/Kconfig:88`)/ `:1167` | execmem 大页 ROX 缓存 / `execmem_init()` 改为 `core_initcall` |
| `CONFIG_KMSAN` / `CONFIG_TEST_VMALLOC` | `lib/Kconfig.kmsan:8` / `lib/Kconfig.debug:2596` | vmalloc 区缩为 1/4(`arch/x86/include/asm/pgtable_64_types.h:151`)/ `test_vmalloc` 压测模块(`mm/vmalloc.c:4173`) |

### 5.2 运行期开关与观测点

| 开关 / 节点 | 位置 | 作用 |
| ----------- | ---- | ---- |
| `/proc/vmallocinfo`(0400) | `mm/vmalloc.c:5400` | 每个 busy 区间:地址、大小、调用者、页数、物理地址、类型标签、NUMA 分布;末尾列出 `unpurged vm_area` |
| `/proc/vmstat` 的 `nr_vmalloc` | `mm/vmstat.c:1270` | vmalloc 持有的页数(`VM_MAP_PUT_PAGES` 的不算) |
| 启动参数 `nohugevmalloc` / `nohugeiomap` | `mm/vmalloc.c:69`-`:76`(`CONFIG_HAVE_ARCH_HUGE_VMALLOC`)/ `:55`-`:66`(`CONFIG_HAVE_ARCH_HUGE_VMAP`) | `vmap_allow_huge = false` 关闭 vmalloc 大页 / `ioremap_max_page_shift = PAGE_SHIFT` 关闭 ioremap 大叶 |
| 启动参数 `early_ioremap_debug` | `mm/early_ioremap.c:23`-`:31` | 每次 `early_ioremap/iounmap` 打印槽位与地址并 `dump_stack()` |
| tracefs `events/vmalloc/{alloc_vmap_area,free_vmap_area_noflush,purge_vmap_area_lazy}` | `include/trace/events/vmalloc.h:23`/`:97`/`:63` | KVA 分配、lazy 回收与 TLB 刷新 |
| debugfs `shrinker/vmap-node-*` | `mm/vmalloc.c:5580`-`:5588` 注册,`:5517` 回收;见 `Documentation/admin-guide/mm/shrinker_debugfs.rst` | 查看/触发节点 VA 池回收 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    VM["vmalloc / vmap<br/>mm/vmalloc.c"]
    IOR["ioremap(ioremap_*)<br/>arch/x86/mm/ioremap.c"]
    EXE["execmem_alloc<br/>mm/execmem.c"]
    MEMR["memremap<br/>kernel/iomem.c"]
    PT["页表<br/>mm/memory.c, arch/x86/mm/init_64.c"]
    BUDDY["伙伴系统<br/>mm/page_alloc.c"]
    SLUB["SLUB<br/>vmap_area_cachep, vm_struct"]
    PERCPU["percpu<br/>mm/percpu.c"]
    PAT["x86 PAT / MTRR<br/>arch/x86/mm/pat.c"]
    USER["用户 VMA<br/>remap_vmalloc_range, vm_insert_page"]
    HOT["ZONE_DEVICE / 热插拔<br/>mm/memremap.c"]
    VM -->|"alloc_track + set_pte_at(init_mm)"| PT
    VM -->|"alloc_pages_bulk_*"| BUDDY
    VM -->|"vmap_area_cachep, kzalloc(vm_struct)"| SLUB
    PERCPU -->|"pcpu_get/free_vm_areas"| VM
    IOR -->|"memtype_reserve / memtype_free"| PAT
    IOR --> VM
    EXE -->|"VM_FLUSH_RESET_PERMS"| VM
    VM -->|"vmalloc_user + remap_vmalloc_range"| USER
    MEMR -->|"RAM: __va() / ioremap_cache"| IOR
    MEMR -->|"memremap_pages: arch_add_memory"| HOT
```

| 模块 | 关系 | 关键点 |
| ---- | ---- | ------ |
| 页表([11-mm-page-table.md](./11-mm-page-table.md)) | 下游:填/拆内核页表 | 页表页由 `*_alloc_track()` 分配并记录 `PGTBL_*_MODIFIED`,必要时 `arch_sync_kernel_mappings()`;PTE 用 `set_pte_at(&init_mm, ...)`/`ptep_get_and_clear`;TLB 用 `flush_tlb_kernel_range()`(`mm/vmalloc.c:541`) |
| 伙伴系统([12-mm-buddy.md](./12-mm-buddy.md)) | 上游:物理页来源 | `vm_area_alloc_pages()` 高阶 + `split_page()` 再 order-0 批量分配;`GFP_VMALLOC32` 限 zone;`NR_VMALLOC` 计数;`free_pages_bulk()` 释放 |
| SLUB([13-mm-slub.md](./13-mm-slub.md)) | 元数据分配 | `vmap_area_cachep`、`vm_struct` 的 `kzalloc_node`、`pages[]` 的 `kmalloc_node_noprof`(≤1 页) |
| 虚拟内存([14-mm-virtual-memory.md](./14-mm-virtual-memory.md)) | 把 vmalloc 内存交给用户态 | `vmalloc_user()` 置 `VM_USERMAP`,`remap_vmalloc_range_partial()` 用 `vm_insert_page()` 逐页插入用户 VMA |
| percpu([43-mm-percpu.md](./43-mm-percpu.md)) | 共用 vmalloc 区 | `pcpu_get_vm_areas()`(`mm/vmalloc.c:4987`)一次分配多块对齐区间;早期用 `vm_area_register_early()` |
| NUMA([44-mm-numa.md](./44-mm-numa.md)) | 节点亲和 | `vmalloc_node()` 把节点传给页分配器;`NUMA_NO_NODE` 时 `alloc_pages_bulk_mempolicy_noprof()` 尊重任务 mempolicy |
| 早期内存([47-mm-early-memory.md](./47-mm-early-memory.md)) | 初始化次序 | `vmalloc_init()` 在 `mm_core_init()` 中、`kmem_cache_init()` 之后;之前只能 `vm_area_register_early()` 或 fixmap 的 `early_ioremap()` |
| 内存热插拔([46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md)) | `memremap_pages()` | 为 ZONE_DEVICE 页调用 `arch_add_memory()`/`__remove_pages()`,与 `memremap()` 是两套接口 |
| 同步([../sync/19-lock.md](../sync/19-lock.md)、[../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)) | 锁与异步 | `free_vmap_area_lock`/`rb_list.lock` 自旋锁、`vmap_purge_lock` mutex;`vmap_block` RCU 遍历、`vfree_atomic` llist;`drain_vmap_work`/`purge_work`/`delayed_vfree` 均为 workqueue |
| memcg([40-mm-memcg.md](./40-mm-memcg.md)) / 驱动模型([../driver/24-driver-bind.md](../driver/24-driver-bind.md)) | 计费 / devres | `GFP_KERNEL_ACCOUNT` 在 `GFP_VMALLOC_SUPPORTED` 内,内核栈用 `memcg_charge_kernel_stack()` 逐页计费(`kernel/fork.c:340`);`devm_memremap()`/`devm_ioremap*()` 把解除映射挂在设备释放上 |

与现有文档的关系:vmalloc 把 [12-mm-buddy.md](./12-mm-buddy.md) 的页用 [11-mm-page-table.md](./11-mm-page-table.md) 的机制映射进内核地址空间,元数据来自 [13-mm-slub.md](./13-mm-slub.md);`VM_USERMAP` 的用户态一半属于 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md)。

## 7. 参考资料

### 官方文档(已核实存在)

- `Documentation/mm/vmalloc.rst` —— v7.3.9 中仅标题;`Documentation/core-api/memory-allocation.rst` —— `vmalloc()/vzalloc()/kvmalloc()` 选型
- `Documentation/arch/x86/x86_64/mm.rst` —— x86_64 地址空间布局(`vmalloc/ioremap space` 32 TB / 12.5 PB);`Documentation/arch/x86/x86_64/5level-paging.rst` —— 五级页表
- `Documentation/driver-api/device-io.rst` —— `ioremap()`/`ioremap_wc()`/`ioremap_np()` 语义与 `__iomem` 规则;`Documentation/driver-api/io-mapping.rst` —— 短期 io mapping;`Documentation/mm/highmem.rst` —— highmem 对 `memremap()` 的影响
- `Documentation/arch/x86/pat.rst`、`Documentation/arch/x86/mtrr.rst` —— PAT/MTRR 与 `ioremap_*` 内存类型;`Documentation/mm/vmalloced-kernel-stacks.rst` —— `VMAP_STACK`

### 相关文档

- [11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[40-mm-memcg.md](./40-mm-memcg.md) —— 页表、物理页、slab 元数据、用户 VMA、回收框架、计费
- [43-mm-percpu.md](./43-mm-percpu.md)、[44-mm-numa.md](./44-mm-numa.md)、[46-mm-memory-hotplug.md](./46-mm-memory-hotplug.md)、[47-mm-early-memory.md](./47-mm-early-memory.md) —— percpu 区、NUMA、`memremap_pages()`、初始化次序;[../arch/x86/00-boot.md](../arch/x86/00-boot.md) —— x86 启动侧
- [../sync/19-lock.md](../sync/19-lock.md)、[../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md) —— 锁、RCU、work/llist 延迟释放;[../driver/24-driver-bind.md](../driver/24-driver-bind.md) —— devres 托管的 `devm_*`
