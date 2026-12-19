# 40 内存 cgroup:计费、限制、回收与 OOM

> **对应源码**:`mm/memcontrol.c`、`mm/memcontrol-v1.c`、`mm/page_counter.c`、`mm/vmscan.c`、`mm/oom_kill.c`、`include/linux/memcontrol.h`、`include/linux/page_counter.h`
> **内核版本**:v7.3.9

> **阅读提示**:v7.3.9 已把 cgroup v1 专有逻辑拆到独立文件 `mm/memcontrol-v1.c`(`mm/Makefile:104`,由 `CONFIG_MEMCG_V1` 控制);`mm/memcontrol-v1.h` 里的 `memcg1_*` 回调在未启用 v1 时全部是空的内联桩(`mm/memcontrol-v1.h:95-129`)。另外,旧文档常见的 `mem_cgroup_reclaim()`、`mem_cgroup_try_charge_delay()` 在本版本已不存在,职责分别由 `try_to_free_mem_cgroup_pages()` 与 `mem_cgroup_swapin_charge_folio()` 承担。

## 1. 概述

内存 cgroup(memcg,memory control group)在 cgroup 层级上**统计并限制**一个控制组及其子树的内存占用,对象既包括用户态页(匿名页、页缓存、shmem),也包括内核对象(slab 对象、`kmalloc`、内核栈、页表、percpu 等)。v2 提供四档旋钮:`memory.min`/`memory.low` 是回收时的**保护线**,`memory.high` 是带节流的软限,`memory.max` 是硬限——超限先回收、回收不动就触发该 cgroup 范围内的 OOM killer;swap 另有 `memory.swap.max`/`high`。回收严格按 cgroup 进行:计费失败后 `try_charge_memcg()` 调用 `try_to_free_mem_cgroup_pages()`,沿 `mem_cgroup_iter()` 遍历子树并跳过受保护的组。内核对象计费挂在 `struct obj_cgroup`(objcg,对象 cgroup)而非 `struct mem_cgroup` 上,这样 cgroup 删除时可以整块 reparent(重挂到父组)。

| 文件 | 职责 |
| ---- | ---- |
| `mm/memcontrol.c` | memcg 主逻辑:`struct mem_cgroup` 生命周期、计费/解计费(`charge_memcg`/`try_charge_memcg`)、per-CPU stock、objcg 与内核对象计费、`memory.*` 接口、按 cgroup 回收的调度、memcg OOM |
| `mm/memcontrol-v1.c` | cgroup v1 兼容层:`memsw`(内存+swap)、`soft_limit_in_bytes`、`use_hierarchy`、`oom_control`、阈值通知、`memcg1_*` 实现 |
| `mm/page_counter.c` | 无锁的层级页计数与限额:`usage`/`min`/`low`/`high`/`max` 沿父链传播,`effective_protection()` 计算 emin/elow |
| `mm/vmscan.c` | 回收执行:`try_to_free_mem_cgroup_pages()`、`shrink_node_memcgs()`、`mem_cgroup_shrink_node()`、`shrink_lruvec()` |
| `mm/oom_kill.c` | OOM killer:`out_of_memory()`、`select_bad_process()`、`oom_kill_process()`;memcg OOM 用 `mem_cgroup_scan_tasks()` 限定候选 |
| `include/linux/memcontrol.h` | `struct mem_cgroup`、`struct obj_cgroup`、`struct mem_cgroup_per_node`、`mem_cgroup_lruvec()`、`folio_memcg()` 等访问器 |
| `include/linux/page_counter.h` | `struct page_counter` 与内联 setter |

## 2. 关键数据结构

### 2.1 `struct mem_cgroup`(`include/linux/memcontrol.h:202`)

每个创建了 memory 控制器的 cgroup 对应一个 `mem_cgroup`;它以 `struct cgroup_subsys_state css` 开头,因此可以用 `container_of` 在 css 与 memcg 之间来回转换(`mem_cgroup_from_css()`,`include/linux/memcontrol.h:769`)。

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `css` | `include/linux/memcontrol.h:203` | cgroup 子系统状态;引用计数、层级关系、`cgroup` 反向指针都在这里 |
| `id` | `:206` | `struct mem_cgroup_private_id`,私有 memcg ID,给"比 cgroup 活得久"的对象(swap entry 等)使用 |
| `memory` | `:209` | `struct page_counter`,v1/v2 共用的主内存计数器(用户页 + 内核页) |
| `swap` / `memsw` | `:211-214` | 二者 union:v2 用 `swap` 记 swap 用量,v1 用 `memsw` 记"内存+swap"合计 |
| `memory_peaks`、`swap_peaks`、`peaks_lock` | `:217-219` | `memory.peak` 的 per-fd 观察者链表(见 `peak_write()`,`mm/memcontrol.c:4770`) |
| `high_work` | `:222` | `memory.high` 的延迟回收工作,中断上下文不能睡眠时用它(`high_work_func()`,`mm/memcontrol.c:2417`) |
| `vmpressure` | `:235` | 压力通知(v1 eventfd / v2 socket),见 [37-mm-reclaim.md](./37-mm-reclaim.md) |
| `oom_group` | `:240` | `memory.oom.group`,OOM 时杀掉整个 cgroup 的任务 |
| `events_file`、`events_local_file`、`swap_events_file` | `:243-247` | `memory.events` / `memory.events.local` / `memory.swap.events` 的 cgroup_file 句柄,用于 poll 通知 |
| `vmstats` | `:250` | `struct memcg_vmstats`(`mm/memcontrol.c:687`),`memory.stat` 的聚合值、local 值与 pending 值 |
| `memory_events[]`、`memory_events_local[]` | `:253-254` | 事件计数,下标是 `enum memcg_memory_event`(`include/linux/memcontrol.h:46`) |
| `socket_pressure` | `:265` | 给 socket 分配器的压力提示(仅 v2 生效) |
| `kmemcg_id` | `:269` | kmem 的索引:创建时置 -1(`mm/memcontrol.c:4223`),`memcg_online_kmem()` 上线时改成 `memcg->id.id`(`:3780`),供 memcg 感知的 `list_lru` 选下标(`mm/list_lru.c:539`) |
| `vmstats_percpu` | `:276` | per-CPU 统计缓存,`____cacheline_aligned_in_smp` 与热点字段隔离 |
| `kmem`、`tcpmem` | `:291-292` | 仅 `CONFIG_MEMCG_V1`:v1 的 `kmem.usage_in_bytes` 与 `kmem.tcp.*` 计数器 |
| `soft_limit` | `:296` | 仅 v1:`memory.soft_limit_in_bytes` |
| `oom_lock`、`under_oom`、`oom_kill_disable` | `:299-303` | 仅 v1:memcg OOM 串行化、"正在 OOM"标记、`memory.oom_control` 的禁止开关 |
| `thresholds`、`memsw_thresholds`、`oom_notify` | `:309-315` | 仅 v1:`cgroup.event_control` 的 usage 阈值数组与 OOM 通知 eventfd 链表 |
| `swappiness` | `:325` | 仅 v1:per-cgroup swappiness;v2 下 `mem_cgroup_swappiness()` 恒返回全局 `vm_swappiness`(`mm/swap.h:85`) |
| `nodeinfo[]` | `:328` | 柔性数组,每个 NUMA 节点一个 `struct mem_cgroup_per_node` |

### 2.2 `struct page_counter`(`include/linux/page_counter.h:10`)

所有"多少页"的限制都由它表达:`memory`、`swap`/`memsw`、`kmem`、`tcpmem` 各是一个计数器,经 `parent` 串成与 cgroup 树同构的森林。

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `usage` | `:15` | 当前页数;`atomic_long_t`,独占一个 cache line |
| `failcnt` | `:16` | v1 专用,命中上限的次数(`memory.failcnt`) |
| `emin`、`min_usage`、`children_min_usage` | `:20-22` | `memory.min` 的**有效值**与两个辅助量:本组实际受保护的量、子树受保护量的合计 |
| `elow`、`low_usage`、`children_low_usage` | `:25-27` | `memory.low` 的对应三项 |
| `watermark`、`local_watermark` | `:30-31` | 历史峰值:写 `memory.peak` 只重置本 fd 的 `local_watermark`,全局 `watermark` 在 v2 下不可重置;v1 写 `max_usage_in_bytes` 会同时清零两者(`page_counter_reset_watermark()`,`mm/memcontrol-v1.c:2073`) |
| `protection_support` | `:37` | 只有 `memory` 计数器为 true,即只有它参与 min/low 保护计算(`page_counter_init()` 传入) |
| `track_failcnt` | `:38` | 仅 v1 的 `memory`/`memsw`/`tcpmem` 置位 |
| `min`、`low`、`high`、`max` | `:39-42` | 四档限额,单位为页;`PAGE_COUNTER_MAX`(`:49`)表示"无限" |
| `parent` | `:43` | 父计数器,构成层级 |

`page_counter_init()`(`:55`)把 `max` 初始化为 `PAGE_COUNTER_MAX`,所以新 cgroup 默认不受限。

### 2.3 `struct obj_cgroup`(`include/linux/memcontrol.h:185`)

内核对象的"计费桶"。它比 memcg 稳定:memcg 被删除时,只需把 `objcg->memcg` 原子地换成父 memcg,所有仍在使用的对象一次性完成 reparent。

```c
struct obj_cgroup {
	struct percpu_ref refcnt;
	struct mem_cgroup *memcg;
	atomic_t nr_charged_bytes;
	union {
		struct list_head list; /* protected by objcg_lock */
		struct rcu_head rcu;
	};
	bool is_root;
};
```

- `memcg` 可被原子替换(`obj_cgroup_memcg()`,`include/linux/memcontrol.h:380`),读它须持 RCU 读锁或 `cgroup_mutex`;`nr_charged_bytes` 是"不足一页"的碎片累计,凑满一页才真正 charge/uncharge(见 4.4)。
- 页与 objcg 的绑定存放在 `folio->memcg_data`(`include/linux/memcontrol.h:340-347`):低两位是标志位,`MEMCG_DATA_OBJEXTS` 表示这是 slab 的对象扩展向量,`MEMCG_DATA_KMEM` 表示这是一张按 kmem 计费的非 slab 内核页;`folio_objcg()`/`folio_memcg()` 用掩码把指针取回来(`:394`/`:432`)。

### 2.4 `struct mem_cgroup_per_node`(`include/linux/memcontrol.h:89`)与 `struct lruvec`(`include/linux/mmzone.h:768`)

每个 (memcg, node) 组合一份:

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `memcg` | `:91` | 反向指针,不能靠 `container_of` 得到(结构体里内嵌了 `lruvec`) |
| `lruvec_stats_percpu`、`lruvec_stats` | `:94-95` | per-CPU 与聚合的 per-node 统计 |
| `shrinker_info` | `:96` | 该 memcg 在该 node 上的 shrinker 位图与 `nr_deferred` |
| `tree_node`、`usage_in_excess`、`on_tree` | `:105-108` | 仅 v1:soft limit 的红黑树节点与超限量 |
| `lruvec` | `:114` | 该 (memcg, node) 的 LRU 向量,包含 5 条链表、`lru_lock`、`cost[]`、`lrugen` |
| `lru_zone_size[][]` | `:116` | 按 zone × LRU 的页数,`mem_cgroup_get_zone_lru_size()` 读取(`include/linux/memcontrol.h:903`) |
| `iter` | `:117` | `struct mem_cgroup_reclaim_iter`,回收遍历的游标与 generation |
| `objcg`、`orig_objcg`、`objcg_list` | `:124-127` | 该 node 上的 objcg、原始 objcg 与继承链表 |

`struct lruvec` 在 v7.3.9 **没有** `memcg` 成员:反查走 `lruvec_memcg()`(`include/linux/memcontrol.h:845`),用 `container_of` 取回 `mem_cgroup_per_node` 再读 `mz->memcg`;正向是 `mem_cgroup_lruvec()`(`:706`),memcg 禁用时退化为 `&pgdat->__lruvec`。

### 2.5 per-CPU 计费缓存:`struct memcg_stock_pcp`(`mm/memcontrol.c:2059`)与 `struct obj_stock_pcp`(`:2084`)

每次 charge 都对一串 `atomic_long_t` 做加法代价很高,所以有两条缓存:

| 结构 | 槽数 | 缓存内容 | 锁 |
| ---- | ---- | -------- | -- |
| `memcg_stock_pcp` | `NR_MEMCG_STOCK`=7(`:2057`) | `cached[i]` + `nr_pages[i]`,即"预先从 memcg 扣下来的页" | `local_trylock_t lock` |
| `obj_stock_pcp` | `NR_OBJ_STOCK`=5(`:2083`) | `cached[i]` + `nr_bytes[i]`,即"预先 charge 的字节数" | 同上 |

`obj_stock_pcp` 的布局被刻意压到一条 64 字节 cache line 内(注释在 `:2073-2082` 给了逐项字节预算)。

### 2.6 cgroup 子系统对象:`memory_cgrp_subsys`(`mm/memcontrol.c:5183`)

```c
struct cgroup_subsys memory_cgrp_subsys = {
	.css_alloc = mem_cgroup_css_alloc,
	.css_online = mem_cgroup_css_online,
	.css_offline = mem_cgroup_css_offline,
	/* ... */
	.dfl_cftypes = memory_files,
#ifdef CONFIG_MEMCG_V1
	.legacy_cftypes = mem_cgroup_legacy_files,
#endif
	.early_init = 0,
};
```

`dfl_cftypes` 是 v2 的 `memory_files[]`(`:5109`),`legacy_cftypes` 是 v1 的 `mem_cgroup_legacy_files[]`(`mm/memcontrol-v1.c:2377`)。cgroup 核心根据挂载时选的是 v1 还是 v2 层级来决定挂哪一组文件。

### 2.7 关于 `memcg_params`

旧内核里 `struct kmem_cache` 有 `memcg_params`,用来维护"每个 memcg 一份 slab 缓存"。v7.3.9 已没有这个字段(全树 `rg memcg_params` 只命中 `tools/cgroup/memcg_slabinfo.py`)。现在 slab 对象用 `struct slabobj_ext`(`mm/slab.h:604`)按**对象**记录 objcg,`slab->obj_exts` 与 `page->memcg_data` 复用同一存储(置 `MEMCG_DATA_OBJEXTS` 位),没有 per-memcg 的 cache 副本。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    A["页分配 / 内核对象分配"] --> B{"mem_cgroup_disabled()?"}
    B -- 是 --> Z[不计费]
    B -- 否 --> C["mem_cgroup_charge()"]
    C --> D["__mem_cgroup_charge()"]
    D --> E["charge_memcg()"]
    E --> F["try_charge_memcg()"]
    F --> G{"consume_stock() 命中?"}
    G -- 是 --> H["commit_charge()"]
    G -- 否 --> I["page_counter_try_charge()<br/>memory + memsw/swap"]
    I -- 成功 --> I2["refill_stock() 补足批量"]
    I2 --> H
    I -- 失败 --> J["try_to_free_mem_cgroup_pages()"]
    J --> K{"margin 足够?"}
    K -- 是 --> F
    K -- 否 --> L{"mem_cgroup_oom()"}
    L -- 杀到进程 --> F
    L -- 否 --> M["-ENOMEM 或 force charge"]
    H --> N["commit_charge() 写 folio->memcg_data"]
```

计费入口按"谁在分配"分成几类:

| 入口 | 位置 | 用途 |
| ---- | ---- | ---- |
| `mem_cgroup_charge()` | `include/linux/memcontrol.h:657`(内联)→ `__mem_cgroup_charge()`(`mm/memcontrol.c:5289`) | 普通页:匿名页、页缓存、shmem、migration 目标页 |
| `mem_cgroup_swapin_charge_folio()` | `mm/memcontrol.c:5349` | swapin 页;优先用 swap entry 里记录的 memcg ID,取不到再退回 `mm` |
| `mem_cgroup_charge_hugetlb()` | `mm/memcontrol.c:5314` | hugetlb folio,仅在 `memcg_accounts_hugetlb()` 为真时计费 |
| `__memcg_kmem_charge_page()` | `mm/memcontrol.c:3217` | 非 slab 的内核页(`__GFP_ACCOUNT`),把 objcg 指针写进 `page->memcg_data` |
| `__memcg_slab_post_alloc_hook()` | `mm/memcontrol.c:3619` | slab 对象,逐对象 charge 并填 `slabobj_ext` |

"当前任务属于哪个 memcg"由 `get_mem_cgroup_from_mm()`(`mm/memcontrol.c:1164`)决定:`mm == NULL` 时先看 `active_memcg()`(中断里是 `int_active_memcg`),再退到 `current->mm`,最后退到根 memcg;`get_mem_cgroup_from_current()`(`:1206`)是它的 `current` 版本。

### 3.2 层级限制与保护

`page_counter_try_charge()` 沿 `parent` 链**从本组一路加到根**,任一层超过 `max` 就整体回滚(见 4.3)。因此 `memory.max` 天然是层级约束:父组配额被某个子组吃光,其他子组也充不进去。

四个旋钮的行为完全不同:

| 旋钮 | 写入函数 | 生效方式 |
| ---- | -------- | -------- |
| `memory.min` | `memory_min_write()`(`mm/memcontrol.c:4815`)→ `page_counter_set_min()`(`mm/page_counter.c:237`) | 回收时的**硬保护**:用量低于 emin 的 cgroup 在 `shrink_node_memcgs()` 里被直接 `continue` 跳过 |
| `memory.low` | `memory_low_write()`(`:4838`)→ `page_counter_set_low()`(`:254`) | **软保护**:首轮跳过,若因此没回收到目标(`sc->memcg_low_skipped`),`do_try_to_free_pages()` 会置 `sc->memcg_low_reclaim = 1` 重来一遍(`mm/vmscan.c:6653`) |
| `memory.high` | `memory_high_write()`(`:4861`)→ `page_counter_set_high()`(`include/linux/page_counter.h:80`) | **节流**:超出后回收 + 让分配者睡眠,不触发 OOM |
| `memory.max` | `memory_max_write()`(`:4920`)→ `xchg(&memcg->memory.max, max)` | **硬限**:超出后回收,回收不动就 memcg OOM |

`memory.min`/`memory.low` 写入的是"声明值",回收时用的是"有效值" `emin`/`elow`,由 `mem_cgroup_calculate_protection()`(`mm/memcontrol.c:5209`)自顶向下调用 `page_counter_calculate_protection()`(`mm/page_counter.c:433`)算出。规则(`mm/page_counter.c:300-336` 注释):第一层等于声明值;更深层被父组有效值封顶;子组声明总量超过父组能给的,按**实际用量**比例分配;父组还有剩余时,剩余按各组**未受保护的用量**比例分配,做到"子树整体受保护、子树内部自由竞争"。

`memory.high` 的惩罚由 `calculate_high_delay()`(`mm/memcontrol.c:2533`)算出:正比于 overage 的平方,再乘上本次 charge 的页数,最后被 `MEMCG_MAX_HIGH_DELAY_JIFFIES`(2 秒,`:2433`)封顶。`__mem_cgroup_handle_over_high()`(`:2570`)先同步回收,回收有进展就重试,否则 `schedule_timeout_killable()` 睡掉这段惩罚。

swap 侧:`memory.swap.max` 超限时 `__mem_cgroup_try_charge_swap()`(`mm/memcontrol.c:5802`)返回 `-ENOMEM` 并上报 `MEMCG_SWAP_MAX`/`MEMCG_SWAP_FAIL`;`memory.swap.high` 超限则由 `swap_find_max_overage()`(`:2513`)上报 `MEMCG_SWAP_HIGH` 并计入 high 的惩罚时长。

v1 的 `memsw.limit_in_bytes` 是"内存+swap"的合计上限:`do_memsw_account()`(`mm/memcontrol-v1.h:35`)为真时,`try_charge_memcg()` 会先试 charge `memsw` 再 charge `memory`(`mm/memcontrol.c:2684-2696`),并且禁掉 `MEMCG_RECLAIM_MAY_SWAP`——因为换出并不能降低 memsw 用量。

### 3.3 回收

入口是 `try_to_free_mem_cgroup_pages()`(`mm/vmscan.c:6872`):构造 `scan_control`(`nr_to_reclaim = max(nr_pages, SWAP_CLUSTER_MAX)`、`priority = DEF_PRIORITY`、`target_mem_cgroup = memcg`、`may_swap` 取决于 `MEMCG_RECLAIM_MAY_SWAP`),再走通用的 `do_try_to_free_pages()`。`cgroup_reclaim(sc)` 为真时 `shrink_node()` 会改调 `shrink_node_memcgs()`。

`shrink_node_memcgs()`(`mm/vmscan.c:6177`)的要点:

1. `partial` 游标:direct reclaim 用 `mem_cgroup_reclaim_cookie` 做**部分遍历**(游标在 `memcg->nodeinfo[nid]->iter`),多个回收者共享游标以保证公平;kswapd 或 `sc->memcg_full_walk` 时全量遍历。
2. `mem_cgroup_calculate_protection()` 每轮重算 emin/elow。
3. `mem_cgroup_below_min()` → 跳过(硬保护);`mem_cgroup_below_low()` → 首轮跳过并记 `memcg_low_skipped`(软保护)。
4. `shrink_lruvec(lruvec, sc)`(`mm/vmscan.c:5986`)回收该 (memcg, node) 的 LRU;MGLRU 启用时转入 `lru_gen_shrink_lruvec()`(`:5225`)。
5. `shrink_slab()` 回收该 memcg 的 slab。
6. `vmpressure()` 上报本组扫描/回收效率。

`mem_cgroup_iter()`(`mm/memcontrol.c:1265`)负责按 `css_next_descendant_pre()` 顺序遍历子树,并做 `css_tryget` 与 generation 校验——别的回收者走完一轮后 generation 变化,当前遍历者会退出重启。

v1 的 soft limit 是一条遗留路径:`memcg1_soft_limit_reclaim()`(`mm/memcontrol-v1.c:322`)从 per-node 红黑树里挑超限最多的 memcg,调用 `mem_cgroup_shrink_node()`(`mm/vmscan.c:6832`)只回收它的 lruvec;全局回收的 `shrink_zones()` 在每个 pgdat 前顺带做一次(`mm/vmscan.c:6505`)。但 v7.3.9 中 `memory.soft_limit_in_bytes` 的写入已无任何效果(`mem_cgroup_soft_limit_write()` 只打印 "Writing any value to this file has no effect",`mm/memcontrol-v1.c:1896-1912`),读恒返回 `PAGE_COUNTER_MAX`,因此这条路径实际不会触发。

### 3.4 OOM

`try_charge_memcg()` 在重试 `MAX_RECLAIM_RETRIES`(16,`mm/internal.h:723`)次仍不成功后调用 `mem_cgroup_oom()`(`mm/memcontrol.c:1970`):

- `order > PAGE_ALLOC_COSTLY_ORDER`(3,`include/linux/mmzone.h:63`)直接放弃,不走 OOM。
- 上报 `MEMCG_OOM` 事件。
- v1 下 `memcg1_oom_prepare()`(`mm/memcontrol-v1.c:1432`)处理 `oom_kill_disable`:若用户态要求自己处理,只把 memcg 记到 `current->memcg_in_oom` 并返回 false,等缺页返回路径再 `mem_cgroup_oom_synchronize()` 睡眠。
- v2 下进入 `mem_cgroup_out_of_memory()`(`:1937`):持 `oom_lock`,再确认 `mem_cgroup_margin()`(`:1570`)不足,调用 `out_of_memory()`(`mm/oom_kill.c:1103`)。

`out_of_memory()` 里的 memcg 分支:`select_bad_process()`(`mm/oom_kill.c:362`)在 memcg OOM 时用 `mem_cgroup_scan_tasks(oc->memcg, oom_evaluate_task, oc)` 限定候选任务;找不到可杀任务时**不会 panic**(与全局 OOM 不同,`mm/oom_kill.c:1166`),只返回 false,让 charge 失败。杀掉进程后若 `memory.oom_group` 为真,`oom_kill_process()`(`mm/oom_kill.c:1008`)还会 `mem_cgroup_scan_tasks(oom_group, oom_kill_memcg_member, ...)` 把同组任务一并杀掉。

`mem_cgroup_get_max()`(`mm/memcontrol.c:1887`)给 memcg OOM 提供 `oc->totalpages` 基准:`memory.max` 加 `min(swap.max, total_swap_pages)`(v2)或 memsw 富余(v1)。

### 3.5 统计

| 接口 | 实现函数 | 说明 |
| ---- | -------- | ---- |
| `memory.current` | `memory_current_read()`(`:4716`) | `page_counter_read(&memcg->memory) * PAGE_SIZE` |
| `memory.peak` | `memory_peak_show()`(`:4741`) | 未写过读全局 `watermark`;写过读 `max(本 fd 峰值, local_watermark)`(`:4726`) |
| `memory.stat` | `memory_stat_show()`(`:5012`)→ `memory_stat_format()`(`:1803`) | 遍历 `memory_stats[]`(`:1598`),包含 anon/file/kernel/pagetables/slab 等 |
| `memory.numa_stat` | `memory_numa_stat_show()`(`:5035`) | 按 node 展开 |
| `memory.events` / `.local` | `memory_events_show()`(`:4996`) | low/high/max/oom/oom_kill/oom_group_kill/sock_throttled 七项 |
| `memory.swap.current` / `swap.peak` | `swap_current_read()`(`:5925`) / `swap_peak_show()`(`:5933`) | swap 计数器的 usage 与峰值 |
| `memory.reclaim` | `memory_reclaim()`(`:5096`) | 主动回收,写入字节数后循环 `try_to_free_mem_cgroup_pages()` |

统计更新是 per-CPU 的(`memcg_vmstats_percpu`),读取前由 `mem_cgroup_flush_stats()`(`mm/memcontrol.c:788`)经 rstat 聚合增量,后台每 2 秒(`FLUSH_TIME`,`:723`)强制刷一次。v1 的 `memory.usage_in_bytes` 走 `mem_cgroup_usage()`(`mm/memcontrol-v1.c:430`),根组用全局 node 状态近似。

### 3.6 v1 兼容层

`mm/memcontrol-v1.h` 定义了一组回调,v2 主路径在固定位置调用它们:

| 回调 | 调用点 | v1 实现 |
| ---- | ------ | ------- |
| `do_memsw_account()` | `try_charge_memcg()`、`mem_cgroup_margin()` 等 | 非 v2 层级即返回 true |
| `memcg1_commit_charge()` | `charge_memcg()`(`mm/memcontrol.c:5284`) | `mm/memcontrol-v1.c:596`,更新 `pgpgout`/cache 统计并检查阈值 |
| `memcg1_uncharge_batch()` | `uncharge_batch()`(`:5398`) | `mm/memcontrol-v1.c:728` |
| `memcg1_oom_prepare()` / `memcg1_oom_finish()` / `memcg1_oom_recover()` | `mem_cgroup_oom()`、`uncharge_batch()`、`mem_cgroup_oom_control_write()` | `mm/memcontrol-v1.c:1432` / `:1472` / `:1361`,后者唤醒 `memcg_oom_waitq` |
| `memcg1_soft_limit_reset()` / `memcg1_css_offline()` | `mem_cgroup_css_alloc()` / `mem_cgroup_css_offline()` | 重置 `soft_limit` / 从 soft limit 树摘除 |

v1 现已强制层级化:`struct mem_cgroup` 已无 `use_hierarchy` 字段,`memory.use_hierarchy` 读恒为 1,写非 1 返回 `-EINVAL` 并警告 "Non-hierarchical mode is deprecated"(`mm/memcontrol-v1.c:1871-1888`)。v2 的层级由 `cgroup.subtree_control` 里是否启用 `memory` 决定(`kernel/cgroup/cgroup.c:3633` 的 `cgroup_subtree_control_write()`)。

## 4. 关键代码走读

### 4.1 `mm/memcontrol.c:5269(charge_memcg)`:从 objcg 到页计数器

```c
static int charge_memcg(struct folio *folio, struct mem_cgroup *memcg,
			gfp_t gfp)
{
	int ret = 0;
	struct obj_cgroup *objcg;

	objcg = get_obj_cgroup_from_memcg(memcg, folio_nid(folio));
	/* Do not account at the root objcg level. */
	if (!obj_cgroup_is_root(objcg))
		ret = try_charge_memcg(memcg, gfp, folio_nr_pages(folio));
	if (ret) {
		obj_cgroup_put(objcg);
		return ret;
	}
	commit_charge(folio, objcg);
	memcg1_commit_charge(folio, memcg);

	return ret;
}
```

- 先取 objcg 再决定是否 charge:`get_obj_cgroup_from_memcg()`(`mm/memcontrol.c:3006`)会沿 memcg 向上找到**仍有 objcg** 的那一层(被 offlining 的组其 objcg 可能已清空)。
- `obj_cgroup_is_root()` 为真时**完全跳过**计数:根 memcg 的用量在 `page_counter` 里恒为 0,`uncharge_folio()` 里对应地也只在非 root 时才减(见 `:5440-5441`)。
- `try_charge_memcg()` 成功后,`commit_charge()`(`:2882`)只做一件事:`folio->memcg_data = (unsigned long)objcg`。页与 objcg 的绑定从此生效。
- `memcg1_commit_charge()` 在 v2 下是空函数。

### 4.2 `mm/memcontrol.c:2660(try_charge_memcg)`:批量 charge 与限额仲裁

先看批量与限额部分:

```c
retry:
	if (consume_stock(memcg, nr_pages))
		return ret;

	if (!allow_spinning)
		/* Avoid the refill and flush of the older stock */
		batch = nr_pages;

	reclaim_options = MEMCG_RECLAIM_MAY_SWAP;
	if (!do_memsw_account() ||
	    page_counter_try_charge(&memcg->memsw, batch, &counter)) {
		if (page_counter_try_charge(&memcg->memory, batch, &counter))
			goto done_restock;
		if (do_memsw_account())
			page_counter_uncharge(&memcg->memsw, batch);
		mem_over_limit = mem_cgroup_from_counter(counter, memory);
	} else {
		mem_over_limit = mem_cgroup_from_counter(counter, memsw);
		reclaim_options &= ~MEMCG_RECLAIM_MAY_SWAP;
	}
```

- `batch = max(MEMCG_CHARGE_BATCH, nr_pages)`,默认 64 页(`include/linux/memcontrol.h:336`):一次 charge 一批,多余部分留给本 CPU 的 stock,后续分配直接 `consume_stock()` 命中,避免每次都走原子操作链。
- `allow_spinning` 来自 `gfpflags_allow_spinning()`:不允许睡眠的上下文不做批量,避免之后还要 flush stock。
- v1 下先试 `memsw`:失败就说明是 memsw 超限,此时 `reclaim_options` 去掉 `MEMCG_RECLAIM_MAY_SWAP`,因为换出对 memsw 无益。
- `mem_cgroup_from_counter(counter, memory)`(`include/linux/memcontrol.h:814`)用 `container_of` 把超限的计数器还原成 memcg——注意这里得到的是**链上第一个超限的组**,可能是祖先。

再看失败后的回收与 OOM 决策:

```c
	__memcg_memory_event(mem_over_limit, MEMCG_MAX, allow_spinning);
	raised_max_event = true;

	psi_memstall_enter(&pflags);
	nr_reclaimed = try_to_free_mem_cgroup_pages(mem_over_limit, nr_pages,
						    gfp_mask, reclaim_options, NULL);
	psi_memstall_leave(&pflags);

	if (mem_cgroup_margin(mem_over_limit) >= nr_pages)
		goto retry;

	if (!drained) {
		drain_all_stock(mem_over_limit);
		drained = true;
		goto retry;
	}
	/* ... __GFP_NORETRY / 重试 / __GFP_RETRY_MAYFAIL 判断 ... */
	if (mem_cgroup_oom(mem_over_limit, gfp_mask,
			   get_order(nr_pages * PAGE_SIZE))) {
		passed_oom = true;
		nr_retries = MAX_RECLAIM_RETRIES;
		goto retry;
	}
```

- `__memcg_memory_event()`(`mm/memcontrol.c:1906`)会把事件同时记进 `memory_events` 与 `memory_events_local`,并沿父链向上传播(v2 且未设置 `CGRP_ROOT_MEMORY_LOCAL_EVENTS` 时)。
- 回收目标是 `mem_over_limit` 而不是当前 memcg:如果超限的是祖先,就得在祖先的子树里找页。
- 回收后用 `mem_cgroup_margin()` 复查余量;不够就先 `drain_all_stock()`(`:2336`)把所有 CPU 上属于该子树的 stock 全部冲刷回计数器——因为 stock 里缓存的页还没体现到 `usage` 上。
- `mem_cgroup_oom()` 返回 true 表示"杀掉了进程、可能有进展",于是重置重试计数继续;否则进入 `nomem` 标签,对带 `__GFP_NOFAIL`/`__GFP_HIGH` 的请求走 `force` 强制 charge(允许临时超限),其余返回 `-ENOMEM`。
- 成功路径 `done_restock` 里还有一段:`memory.high`/`swap.high` 被突破时把 `batch` 累加到 `current->memcg_nr_pages_over_high` 并 `set_notify_resume()`,让缺页返回用户态前执行 `mem_cgroup_handle_over_high()`;若累加值已超过 `MEMCG_CHARGE_BATCH` 且允许阻塞,则立即同步调用 `__mem_cgroup_handle_over_high()`。

### 4.3 `mm/page_counter.c:119(page_counter_try_charge)`:无锁的层级投机 charge

```c
bool page_counter_try_charge(struct page_counter *counter,
			     unsigned long nr_pages,
			     struct page_counter **fail)
{
	struct page_counter *c;
	bool protection = track_protection(counter);
	bool track_failcnt = counter->track_failcnt;

	for (c = counter; c; c = c->parent) {
		long new;
		new = atomic_long_add_return(nr_pages, &c->usage);
		if (new > c->max) {
			atomic_long_sub(nr_pages, &c->usage);
			if (track_failcnt)
				data_race(c->failcnt++);
			*fail = c;
			goto failed;
		}
		if (protection)
			propagate_protected_usage(c, new);
		/* ... watermark 更新 ... */
	}
	return true;
failed:
	for (c = counter; c != *fail; c = c->parent)
		page_counter_cancel(c, nr_pages);

	return false;
}
```

- 这是"投机 charge":先无锁加,再判 `max`。`atomic_long_add_return()` 自带 full barrier,保证与 `page_counter_set_max()` 的 `xchg` 之间至少有一方看到对方的新值。
- 失败时用 `*fail` 记录第一个撞线的计数器,回滚循环 `c != *fail` 只回滚到它**之前**的那些层——撞线那层已经自己减回去了。
- `protection` 只对 `memory` 计数器为真;`propagate_protected_usage()`(`mm/page_counter.c:22`)把 `min(usage, min)` 写进 `min_usage`,差值累加到父组的 `children_min_usage`,`low` 同理。这两个 `children_*_usage` 是 3.2 里"按实际用量比例分配保护"的输入。
- 顺手更新 `watermark`/`local_watermark`,`memory.peak` 就从这里来。

### 4.4 `mm/memcontrol.c:3567(obj_cgroup_charge)`:内核对象的按字节计费

```c
static int __obj_cgroup_charge(struct obj_cgroup *objcg, gfp_t gfp,
			       size_t size, size_t *remainder)
{
	size_t charge_size;
	int ret;

	charge_size = PAGE_ALIGN(size);
	ret = obj_cgroup_charge_pages(objcg, gfp, charge_size >> PAGE_SHIFT);
	if (!ret)
		*remainder = charge_size - size;

	return ret;
}

int obj_cgroup_charge(struct obj_cgroup *objcg, gfp_t gfp, size_t size)
{
	size_t remainder;
	int ret;

	if (likely(consume_obj_stock(objcg, size)))
		return 0;
	/* ... 注释说明为何不读 objcg->nr_charged_bytes ... */
	ret = __obj_cgroup_charge(objcg, gfp, size, &remainder);
	if (!ret && remainder)
		refill_obj_stock(objcg, remainder, false);

	return ret;
}
```

- `size` 是**字节**而不是页,因为内核对象大小任意;`obj_cgroup_charge_pages()`(`:3172`)内部仍然按页调用 `try_charge()`,所以最终走的还是 4.2 那条路径。
- 快路径 `consume_obj_stock()`(`:3358`)按 objcg 查 per-CPU 槽,命中且 `nr_bytes` 够就直接扣字节。
- `remainder` 是"向上取整到页"多出来的字节,塞回 stock(`allow_uncharge=false` 表示暂时允许它超过一页,避免刚 charge 又 uncharge 的抖动)。`__refill_obj_stock()`(`:3474`)在换 objcg 时把旧槽的 `nr_bytes` 冲到 `objcg->nr_charged_bytes`。
- slab 的调用点是 `__memcg_slab_post_alloc_hook()`(`:3619`):对每个对象先试 stock,不够再 `__obj_cgroup_charge()`,最后 `slab_obj_ext_set_objcg()` 把 objcg 指针写进该对象的 `slabobj_ext`。

### 4.5 `mm/vmscan.c:6177(shrink_node_memcgs)`:按 cgroup 遍历与保护判定

```c
static void shrink_node_memcgs(pg_data_t *pgdat, struct scan_control *sc)
{
	struct mem_cgroup *target = sc->target_mem_cgroup;
	struct mem_cgroup_reclaim_cookie reclaim = { .pgdat = pgdat, };
	struct mem_cgroup_reclaim_cookie *partial = &reclaim;
	struct mem_cgroup *memcg;

	if (current_is_kswapd() || sc->memcg_full_walk)
		partial = NULL;
	memcg = mem_cgroup_iter(target, NULL, partial);
	do {
		cond_resched();
		mem_cgroup_calculate_protection(target, memcg);
		if (mem_cgroup_below_min(target, memcg))
			continue;                  /* 硬保护 */
		if (mem_cgroup_below_low(target, memcg)) {
			if (!sc->memcg_low_reclaim) {
				sc->memcg_low_skipped = 1;
				continue;          /* 软保护 */
			}
			memcg_memory_event(memcg, MEMCG_LOW);
		}
		shrink_lruvec(mem_cgroup_lruvec(memcg, pgdat), sc);
		shrink_slab(sc->gfp_mask, pgdat->node_id, memcg, sc->priority);
		if (partial && sc->nr_reclaimed >= sc->nr_to_reclaim) {
			mem_cgroup_iter_break(target, memcg);
			break;
		}
	} while ((memcg = mem_cgroup_iter(target, memcg, partial)));
}
```

> 注:以上为节选,省略了 `lruvec`/`reclaimed`/`scanned` 局部变量与 `vmpressure()` 调用;完整实现见 `mm/vmscan.c:6177`。

- `mem_cgroup_lruvec()` 拿到该 (memcg, node) 的 lruvec,注意它只是 `memcg->nodeinfo[nid]` 里内嵌的那一个,不需要额外分配。
- `mem_cgroup_below_min()`/`below_low()`(`include/linux/memcontrol.h:631`/`:621`)比较的是 `memory.emin`/`elow` 与 `page_counter_read(&memory)`;目标组自身(`target == memcg`)和根组恒返回 false,即"定向回收不受自己设的保护限制"。
- 硬保护直接 `continue`,连 `MEMCG_LOW` 事件都不记;软保护首轮跳过,并留下 `memcg_low_skipped`,由上层 `do_try_to_free_pages()` 决定是否强制重来。
- `partial` 非空时达到 `nr_to_reclaim` 即 `mem_cgroup_iter_break()` 退出,兼顾延迟与公平。
- 每个组回收完顺手 `shrink_slab()`,所以 slab 的 memcg 感知回收也是按组进行的。

### 4.6 `mm/memcontrol.c:1970(mem_cgroup_oom)`:memcg OOM 的入口与 v1 分支

```c
static bool mem_cgroup_oom(struct mem_cgroup *memcg, gfp_t mask, int order)
{
	bool locked, ret;

	if (order > PAGE_ALLOC_COSTLY_ORDER)
		return false;

	memcg_memory_event(memcg, MEMCG_OOM);

	if (!memcg1_oom_prepare(memcg, &locked))
		return false;

	ret = mem_cgroup_out_of_memory(memcg, mask, order);

	memcg1_oom_finish(memcg, locked);

	return ret;
}
```

- 高阶分配(order > 3)不触发 memcg OOM:高阶失败本就会降级重试,杀进程代价太大。
- `memcg1_oom_prepare()` 在 v2 下是 `*locked = false; return true;`,在 v1 下若 `oom_kill_disable` 为真则返回 false,把 OOM 推迟到缺页返回路径。
- `mem_cgroup_out_of_memory()`(`:1937`)持 `oom_lock` 后**再检查一次 margin**——等锁期间别的线程可能已经释放了内存。
- 返回 true 的含义是"OOM killer 认为自己取得了进展",`try_charge_memcg()` 据此重置 `nr_retries` 继续重试;返回 false 才会走到 `-ENOMEM` 或 force charge。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 默认 | 影响 |
| ---- | ---- | ---- | ---- |
| `CONFIG_CGROUPS` | `init/Kconfig:1061` | n | cgroup 基础设施;memcg 依赖它 |
| `CONFIG_MEMCG` | `init/Kconfig:1090` | n | 编译 `mm/memcontrol.c` 与 `mm/vmpressure.o`(`mm/Makefile:105`);`select PAGE_COUNTER`、`EVENTFD`、`SLAB_OBJ_EXT`、`VM_EVENT_COUNTERS` |
| `CONFIG_MEMCG_V1` | `init/Kconfig:1113` | n | 编译 `mm/memcontrol-v1.c`(`mm/Makefile:104`),启用 `memcg1_*` 与 v1 接口;官方已标记为 deprecated |
| `CONFIG_MEMCG_NMI_SAFETY_REQUIRES_ATOMIC` | `init/Kconfig:1106` | 依 arch | NMI 上下文也能安全更新 `kmem_stat`/slab 统计(原子变量替代 percpu) |
| `CONFIG_SLAB_OBJ_EXT` | `init/Kconfig:1058` | 隐藏选项,由 `MEMCG` select | 为每个 slab 对象分配 `slabobj_ext`,objcg 指针放在这里 |
| `CONFIG_CGROUP_WRITEBACK` | `init/Kconfig:1152` | 依 `MEMCG && BLK_CGROUP` | memcg 感知的 writeback(`cgwb_list`、`cgwb_domain`) |
| `CONFIG_LRU_GEN` | `mm/Kconfig:1404` | n | MGLRU,`shrink_lruvec()` 转入 `lru_gen_shrink_lruvec()` |
| `CONFIG_SWAP` | `mm/Kconfig:12` | y | `memory.swap.*` 与 swap 计费;关闭后匿名页无法回收,anon 压力只能靠 OOM 解除 |
| `CONFIG_NUMA` | `arch/arm64/Kconfig:1703` 等 | 依 arch | 是否提供 `memory.numa_stat` |
| `CONFIG_ZSWAP` | — | n | `memory.zswap.*` |

> 注:旧文档常提到的 `CONFIG_MEMCG_SWAP`、`CONFIG_MEMCG_KMEM` 在 v7.3.9 中**已不存在**(全树无 `config MEMCG_SWAP` 定义),swap 计费现在只受 `CONFIG_SWAP` 控制。

### 5.2 运行期接口:cgroup v2

"实现位置"指向 `struct cftype memory_files[]`(`mm/memcontrol.c:5109`)、`swap_files[]`(`:6009`)、`zswap_files[]`(`:6221`)中对应条目的 `.name` 行。

| 文件 | 类型 | 说明 | 实现位置 |
| ---- | ---- | ---- | -------- |
| `memory.current` | 只读 | 当前内存用量(字节) | `mm/memcontrol.c:5111` |
| `memory.peak` | 读写 | 历史峰值;写入任意内容把本 fd 的局部水位重置为当前值 | `:5116` |
| `memory.min` | 读写 | 硬保护,默认 0 | `:5124` |
| `memory.low` | 读写 | 软保护,默认 0 | `:5130` |
| `memory.high` | 读写 | 节流阈值,默认 `max` | `:5136` |
| `memory.max` | 读写 | 硬限,默认 `max` | `:5142` |
| `memory.events` | 只读 | 层级事件计数,可 poll | `:5148` |
| `memory.events.local` | 只读 | 仅本组事件 | `:5154` |
| `memory.stat` | 只读 | 明细统计 | `:5160` |
| `memory.numa_stat` | 只读 | 按 node 展开 | `:5165` |
| `memory.oom.group` | 读写 | OOM 时杀整组 | `:5170` |
| `memory.reclaim` | 只写 | 主动回收指定字节数 | `:5176` |
| `memory.swap.current` | 只读 | swap 用量 | `:6011` |
| `memory.swap.high` | 读写 | swap 节流阈值 | `:6016` |
| `memory.swap.max` | 读写 | swap 硬限,默认 `max` | `:6022` |
| `memory.swap.peak` | 读写 | swap 峰值 | `:6028` |
| `memory.swap.events` | 只读 | high/max/fail 事件 | `:6036` |
| `memory.zswap.current` / `max` / `writeback` | 读写 | zswap 配额与回写开关 | `:6223`/`:6228`/`:6234`(`CONFIG_ZSWAP`) |

### 5.3 运行期接口:cgroup v1(`CONFIG_MEMCG_V1`)

| 文件 | 说明 |
| ---- | ---- |
| `memory.usage_in_bytes` / `max_usage_in_bytes` / `limit_in_bytes` | 用量 / 峰值 / 限额(`enum res_type` 的 `_MEM`) |
| `memory.soft_limit_in_bytes` | 软限,写入已无效果(仅打 "has no effect" 警告,`mm/memcontrol-v1.c:1906`),读恒为 `PAGE_COUNTER_MAX` |
| `memory.failcnt` | 命中限额次数,可写重置 |
| `memory.stat` / `memory.numa_stat` | 与 v2 共用 `memory_stat_show()` / per-node 展开 |
| `memory.force_empty` | 写入触发 `mem_cgroup_force_empty_write()` |
| `memory.use_hierarchy` | v1 已强制层级化:读恒为 1,写 0 返回 `-EINVAL`(`mm/memcontrol-v1.c:1871-1888`) |
| `memory.swappiness` / `memory.move_charge_at_immigrate` | per-cgroup swappiness / 进程迁移时是否搬运 charge |
| `memory.oom_control` | `oom_kill_disable`/`under_oom`/`oom_kill`,已标记 deprecated(`:2346`) |
| `memory.pressure_level` | v1 vmpressure eventfd 接口 |
| `memory.kmem.*`、`memory.kmem.tcp.*`、`memory.memsw.*` | 内核内存 / TCP 内存 / 内存+swap 合计计数 |

### 5.4 启动参数与挂载选项

| 参数 | 作用 |
| ---- | ---- |
| `cgroup_disable=memory` | 完全关闭 memory 控制器,`mem_cgroup_disabled()` 返回 true(`include/linux/memcontrol.h:549`) |
| `cgroup.memory=nosocket,nokmem,nobpf` | 关闭 socket 计费 / 内核内存计费 / BPF 计费(`cgroup_memory()`,`mm/memcontrol.c:5731`) |
| v2 挂载选项 `memory_recursiveprot` | 让 `memory.min`/`low` 的保护沿子树递归生效,对应 `page_counter_calculate_protection()` 的 `recursive_protection` 参数(`kernel/cgroup/cgroup.c:2035`);未设置时保护只在第一层生效 |
| v2 挂载选项 `memory_localevents` | `memory.events` 不再向父组传播,只保留在本组(`kernel/cgroup/cgroup.c:2032`,`CGRP_ROOT_MEMORY_LOCAL_EVENTS`) |
| v2 挂载选项 `memory_hugetlb_accounting` | 让 hugetlb 页也纳入 memcg 计费,`memcg_accounts_hugetlb()`(`mm/memcontrol.c:1734`)据此返回真(`kernel/cgroup/cgroup.c:2010`) |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph alloc["分配侧"]
      FA["mm/memory.c<br/>do_anonymous_page"]
      FM["mm/filemap.c<br/>页缓存"]
      SB["mm/slub.c<br/>slab 对象"]
      KM["kmalloc(GFP_KERNEL_ACCOUNT)"]
    end
    subgraph memcg["memcg"]
      MC["mm/memcontrol.c<br/>计费 / 限制 / OOM"]
      PC["mm/page_counter.c<br/>层级计数"]
    end
    subgraph reclaim["回收侧"]
      VS["mm/vmscan.c<br/>shrink_node_memcgs"]
      WS["mm/workingset.c"]
      SH["mm/shrinker.c"]
    end
    subgraph oom["OOM"]
      OK["mm/oom_kill.c"]
    end
    FA --> MC
    FM --> MC
    SB --> MC
    KM --> MC
    MC --> PC
    MC -->|"try_to_free_mem_cgroup_pages()"| VS
    VS -->|"mem_cgroup_iter()"| MC
    VS --> WS
    VS --> SH
    MC -->|"mem_cgroup_oom()"| OK
    OK -->|"mem_cgroup_scan_tasks()"| MC
```

| 方向 | 交互点 | 说明 |
| ---- | ------ | ---- |
| → 伙伴系统 | `try_charge_memcg()` → `try_to_free_mem_cgroup_pages()` → `shrink_node()` | memcg 回收复用全局回收的隔离与释放路径,本身不直接碰 buddy |
| → 页缓存 | `filemap_add_folio()`(`mm/filemap.c:954`)在插入前调用 `mem_cgroup_charge(folio, NULL, gfp)`(`:964`) | kernel file 用 `set_active_memcg()` 改挂根 memcg;替换走 `mem_cgroup_replace_folio()`(`:5526`) |
| → rmap | `shrink_folio_list()` 需要 `try_to_unmap` | memcg 决定"回收谁",rmap 决定"怎么解除映射" |
| → swap | `__mem_cgroup_try_charge_swap()`(`:5802`)、`mem_cgroup_swapin_charge_folio()`(`:5349`) | 换出前 charge swap 计数器,换入时按 swap entry 记录的 memcg ID 重新计费 |
| → SLUB | `__memcg_slab_post_alloc_hook()`(`:3619`)、`__memcg_slab_free_hook()`(`:3713`) | 每个对象一次 `obj_cgroup_charge()`,失败则整个批量分配回滚 |
| → OOM killer | `mem_cgroup_oom()` → `out_of_memory()` | memcg 提供 `oc->memcg` 与 `oc->totalpages`,并限定候选任务集合 |
| ← 写回 | `memcg_wb_domain`、`cgwb_frn[]` | 脏页写回按 memcg 分域 |
| ← 迁移 | `mem_cgroup_migrate()`(`:5583`)、`mem_cgroup_replace_folio()` | 转移 objcg 绑定,计数器不变 |

与现有文档的关系:

- [12-mm-buddy.md](./12-mm-buddy.md):memcg 回收最终把页交还给伙伴系统;`mem_cgroup_shrink_node()` 与全局 `shrink_node()` 共用 `isolate_lru_folios()`。
- [13-mm-slub.md](./13-mm-slub.md):slab 对象计费的另一半,`slabobj_ext` 的布局与 `SLAB_OBJ_EXT` 的选择都在这里。
- [14-mm-virtual-memory.md](./14-mm-virtual-memory.md):`mm_struct` 的 `owner` 决定 `get_mem_cgroup_from_mm()` 的结果;migration 路径调用 `mem_cgroup_migrate()`。
- [34-mm-page-fault.md](./34-mm-page-fault.md):缺页路径上 `mem_cgroup_charge()` 的调用位置与失败后的 OOM 处理。
- [35-mm-page-cache.md](./35-mm-page-cache.md):页缓存页的计费与 `mem_cgroup_replace_folio()`。
- [36-mm-rmap.md](./36-mm-rmap.md):`shrink_folio_list()` 的 `try_to_unmap` 与 memcg 的 anon/file 比例决策。
- [37-mm-reclaim.md](./37-mm-reclaim.md):`shrink_node_memcgs()` 在回收框架中的位置、MGLRU 分支、`mem_cgroup_iter()` 的公平性。
- [38-mm-swap.md](./38-mm-swap.md):swap 计费与 `memory.swap.max`、`MEMCG_SWAP_*` 事件。
- [39-mm-oom.md](./39-mm-oom.md):`out_of_memory()` 全局路径与 memcg 分支的差异。

## 7. 参考资料

- `Documentation/admin-guide/cgroup-v2.rst` —— v2 memory 控制器权威接口说明,`memory.min`/`low`/`high`/`max`/`events`/`stat`/`swap.*` 逐项定义
- `Documentation/admin-guide/cgroup-v1/memory.rst` —— v1 memory 控制器:usage/limit/memsw/soft_limit/oom_control
- `Documentation/admin-guide/cgroup-v1/cgroups.rst` —— cgroup v1 概念与层级模型
- `Documentation/admin-guide/cgroup-v1/memcg_test.rst` —— memcg 行为测试用例
- `Documentation/core-api/cgroup.rst` —— cgroup 核心概念
- `Documentation/admin-guide/mm/multigen_lru.rst` —— MGLRU,`shrink_lruvec()` 的另一条分支
- `Documentation/admin-guide/mm/slab.rst` —— slab 与 `slabobj_ext`
- `Documentation/admin-guide/mm/zswap.rst` —— `memory.zswap.*`
- `Documentation/admin-guide/kernel-parameters.txt` —— `cgroup_disable=`、`cgroup.memory=`

相关文档见第 6 节末尾列表。
