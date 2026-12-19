# 44 NUMA 与内存策略:nodemask、mempolicy 与 balancing

> **对应源码**:`mm/mempolicy.c`、`mm/numa.c`、`mm/numa_emulation.c`、`mm/numa_memblks.c`、`mm/memory-tiers.c`、`include/linux/mempolicy.h`、`include/linux/nodemask.h`
> **内核版本**:v7.3.9

## 1. 概述

NUMA(Non-Uniform Memory Access,非一致性内存访问)把内存按**节点(node)**划分:每个节点有自己的 CPU 和本地内存,访问本地内存快、访问远端节点慢。内核为此提供三套彼此独立的机制。一是**节点抽象**:`nodemask_t` 位图 + `node_states[]` 全局状态,把"哪些节点在线/有内存/有 CPU"变成可位运算的对象。二是**内存策略(mempolicy)**:用户态通过 `set_mempolicy()` / `mbind()` 声明"这段地址或这个进程偏好哪些节点",分配路径把策略翻译成 `nid` + `nodemask` 交给伙伴系统。三是**自动均衡**:NUMA balancing 定期把页表项改成 `PROT_NONE`(NUMA hinting fault,提示性缺页),借缺页统计出"哪个节点在真正访问哪个页"再把页迁移过去;memory tiers(内存分层)则把慢速内存(CXL、PMEM)纳入统一抽象,回收时把冷页 **demote(降级)** 到低层节点而不是直接丢弃。

| 子系统 | 回答的问题 | 主要代码 | 入口 |
| ------ | ---------- | -------- | ---- |
| 节点抽象 | 系统有哪些节点?谁在线?谁有内存? | `include/linux/nodemask.h`、`mm/numa_memblks.c`、`mm/numa.c` | `numa_memblks_init()` 解析 ACPI SRAT |
| 内存策略 | 这次分配应该落在哪个节点? | `mm/mempolicy.c` | `get_vma_policy()` → `policy_nodemask()` |
| NUMA balancing | 页放对地方了吗?进程该跑在哪个节点? | `kernel/sched/fair.c`、`mm/memory.c`、`mm/migrate.c` | `task_numa_work()` 扫描 / `do_numa_page()` 缺页 |
| memory tiers | 内存用完了往哪退? | `mm/memory-tiers.c`、`mm/vmscan.c` | `demote_folio_list()` → `next_demotion_node()` |

> **版本提示(v7.3.9)**:以下旧接口已被移除或合并 —— `policy_node()` / `bind_node()` / `preferred_node()` 并入 `mm/mempolicy.c:2271(policy_nodemask)`(节点号改为出参 `*nid`);`alloc_pages_vma()` 改名为 `mm/mempolicy.c:2537(vma_alloc_folio_noprof)`;`migrate_misplaced_page()` 改名为 `mm/migrate.c:2835(migrate_misplaced_folio)`;`struct mempolicy` 的 `node_order` / `vma` 字段已不存在,代之以 `home_node`;`CONFIG_MEMORY_TIERING` 已不存在,分层由 `CONFIG_NUMA` 编译 `memory-tiers.o`、由 `CONFIG_NUMA_MIGRATION` 打开 demotion。

## 2. 关键数据结构

### 2.1 `nodemask_t` 与 `node_states[]`

`nodemask_t` 是一个 `MAX_NUMNODES` 位的位图,定义在 `include/linux/nodemask_types.h:17`:

```c
#define MAX_NUMNODES    (1 << NODES_SHIFT)
#define	NUMA_NO_NODE	(-1)
typedef struct { DECLARE_BITMAP(bits, MAX_NUMNODES); } nodemask_t;
```

`NODES_SHIFT` 来自 `CONFIG_NODES_SHIFT`;`arch/x86/Kconfig:1546` 的默认值在 `X86_64` 下是 6(64 个节点),开 `MAXSMP` 时才是 10。所有节点集合操作(`node_set` / `node_isset` / `nodes_and` / `nodes_subset` / `first_node` / `next_node_in`)都是 `include/linux/nodemask.h` 里的 `__always_inline` 位运算封装。全局状态位图定义在 `include/linux/nodemask.h:392(enum node_states)`,实例在 `mm/page_alloc.c:196`:

| 状态位 | 含义 | 典型使用者 |
| ------ | ---- | ---------- |
| `N_POSSIBLE` | 将来可能上线的节点 | `node_possible_map`,热插拔上限 |
| `N_ONLINE` | 已上线 | `node_online()`、`for_each_online_node()` |
| `N_NORMAL_MEMORY` | 有 regular 内存 | 无 HIGHMEM 时即 `N_HIGH_MEMORY` |
| `N_MEMORY` | 有内存(含 movable) | 策略校验、`mpol_set_nodemask()` |
| `N_CPU` | 有一个或多个 CPU | `task_numa_placement()` 用它排除无 CPU 节点 |
| `N_GENERIC_INITIATOR` | 有通用发起端 | HMAT/ACPI 场景 |

`nr_node_ids`(`include/linux/nodemask.h:99`)是运行期节点数,`MAX_NUMNODES` 是编译期上限,遍历用 `for_each_node_mask()` 而非裸循环。

每个节点一个 `pg_data_t`:`include/linux/mmzone.h:1611` 挂着 `struct memory_tier __rcu *memtier`(见 2.6);`node_data[]` 在 `mm/numa.c:8`,`NODE_DATA(nid)` 在 `include/linux/numa.h:26`,`mm/numa.c:12(alloc_node_data)` 用 `memblock_phys_alloc_try_nid()` 尽量把 `pg_data_t` 放在本节点内存上。CPU→节点映射在 x86 上是 `arch/x86/include/asm/topology.h:64` 的 `node_to_cpumask_map[MAX_NUMNODES]`。

### 2.2 `struct mempolicy`:策略对象

定义在 `include/linux/mempolicy.h:47`:

```c
struct mempolicy {
	atomic_t refcnt;
	unsigned short mode; 	/* See MPOL_* above */
	unsigned short flags;	/* See set_mempolicy() MPOL_F_* above */
	nodemask_t nodes;	/* interleave/bind/preferred/etc */
	int home_node;		/* Home node to use for MPOL_BIND and MPOL_PREFERRED_MANY */

	union {
		nodemask_t cpuset_mems_allowed;	/* relative to these nodes */
		nodemask_t user_nodemask;	/* nodemask passed by user */
	} w;
	struct rcu_head rcu;
};
```

| 字段 | 含义 |
| ---- | ---- |
| `refcnt` | 引用计数,减到 0 时 `__mpol_put()` 用 `kfree_rcu()` 释放(注释说明这是为了让 `mmap_lock_speculative*()` 的无锁读不被 UAF) |
| `mode` | `enum mempolicy_mode`,见 2.3 |
| `flags` | 低段内部标志:`MPOL_F_SHARED`=`1<<0`、`MPOL_F_MOF`=`1<<3`、`MPOL_F_MORON`=`1<<4`;高段用户标志:`MPOL_F_STATIC_NODES`=`1<<15`、`MPOL_F_RELATIVE_NODES`=`1<<14`、`MPOL_F_NUMA_BALANCING`=`1<<13` |
| `nodes` | **生效的**节点掩码,已被 cpuset 允许集合交集过 |
| `home_node` | `MPOL_BIND` / `MPOL_PREFERRED_MANY` 的主节点,`set_mempolicy_home_node()` 设置;非 `NUMA_NO_NODE` 时覆盖 `policy_nodemask()` 的 `*nid` |
| `w` | 二选一:相对节点标志下存 `cpuset_mems_allowed`(rebind 基准),否则存 `user_nodemask`(`get_mempolicy()` 原样回显) |
| `rcu` | RCU 释放用 |

`w` 这个 union 是理解两个用户标志的关键:`MPOL_F_STATIC_NODES` 下掩码**永远按字面解释**,cpuset 变化时 `mpol_rebind_nodemask()` 只重新求交不重排;`MPOL_F_RELATIVE_NODES` 下用户给的是**相对于当前 cpuset 允许集合的位置编号**,`mm/mempolicy.c:378(mpol_relative_nodemask)` 用 `nodes_fold()` + `nodes_onto()` 折叠/展开到新集合,于是"第 0 个可用节点"在 cpuset 变化后仍是第 0 个。

### 2.3 `enum mempolicy_mode` 与模式标志

定义在 `include/uapi/linux/mempolicy.h:19`:

| 模式 | 语义 | 分配行为(`policy_nodemask()`) |
| ---- | ---- | ------------------------------ |
| `MPOL_DEFAULT` | 回退到 task 策略或系统默认 | `mpol_new()` 直接返回 `NULL`,表示"没有策略" |
| `MPOL_PREFERRED` | 优先单节点 | `*nid = first_node(pol->nodes)`;空掩码被自动改写为 `MPOL_LOCAL` |
| `MPOL_BIND` | 严格绑定 | 返回 `&pol->nodes`;`home_node` 有效时覆盖 `*nid` |
| `MPOL_INTERLEAVE` | 轮转交错 | `interleave_nodes()`(动态,基于 `il_prev`)或 `interleave_nid(pol, ilx)`(静态,基于页偏移) |
| `MPOL_LOCAL` | 就地分配 | `mpol_new()` 拒绝任何非空掩码 |
| `MPOL_PREFERRED_MANY` | 优先多节点、可回退 | 返回 nodemask,并走 `alloc_pages_preferred_many()` 两段式分配 |
| `MPOL_WEIGHTED_INTERLEAVE` | 加权交错 | 按 sysfs 权重表 `iw_table[]` 分配 |

`MPOL_MF_STRICT` / `MPOL_MF_MOVE` / `MPOL_MF_MOVE_ALL` / `MPOL_MF_LAZY` 是 `mbind()` 的行为标志(后者注释标注 UNSUPPORTED)。`MPOL_F_MOF`(migrate on fault)与 `MPOL_F_MORON`(Migrate On protnone Reference On Node)是**内部**标志:`mm/mempolicy.c:1730(sanitize_mpol_flags)` 中,若用户传 `MPOL_F_NUMA_BALANCING` 且模式为 `MPOL_BIND`/`MPOL_PREFERRED_MANY` 就同时置上这两位,`mm/mempolicy.c:3365` 构造每节点默认策略时也置上。`task_numa_work()` 只扫 `vma_policy_mof()` 为真的 VMA。

### 2.4 策略的挂载点:VMA 与 task

- `include/linux/mm_types.h:1005`:`vm_area_struct` 的 `vm_policy`;`include/linux/mm_types.h:1163` 提供宏 `vma_policy(vma)`。
- `include/linux/sched.h:1381`:`task_struct` 的 `mempolicy`,受 `alloc_lock` 保护;同处还有 `il_prev`(short,交错游标)、`il_weight`(u8,加权交错剩余额度)、`pref_node_fork`。
- `mm/mempolicy.c:144` 的 `preferred_node_policy[MAX_NUMNODES]` 是**每节点一份的静态策略**,`mm/mempolicy.c:348(get_task_policy)` 在 `p->mempolicy` 非空时直接返回它;为空时返回 `preferred_node_policy[numa_node_id()]`(启动早期尚未初始化则返回 `&default_policy`)。它的 `refcnt` 初始化为 1 且永不释放,所以 `mpol_to_str()` 要专门用指针区间比较识别它(`mm/mempolicy.c:3579`)。
- `mm/mempolicy.c:585(mpol_ops)`:按 mode 索引的 `create` / `rebind` 函数表。

### 2.5 共享策略:`struct shared_policy` / `struct sp_node`

定义在 `include/linux/mempolicy.h:113` 与 `:117`:

`struct shared_policy` 只有一个 `rb_root root` 加一把 `rwlock_t lock`;`struct sp_node` 则记录 `pgoff_t start, end` 区间和指向 `struct mempolicy` 的 `policy` 指针。

shmem 和 hugetlb 的策略挂在 **inode** 而不是 VMA 上(`SHMEM_I(inode)->policy`),以 pgoff 区间组织成红黑树。VMA 侧通过 `vm_ops->get_policy` 钩子进入:`mm/shmem.c:2914(shmem_get_policy)` 调 `mpol_shared_policy_lookup()`(`mm/mempolicy.c:2959`)。`sp_alloc()`(`mm/mempolicy.c:3126`)插入时给策略打上 `MPOL_F_SHARED` 并 `mpol_dup()`,因此 `get_vma_policy()` 的注释强调"共享策略多一个引用,由调用者 `mpol_cond_put()` 释放"。

### 2.6 memory tiers:`struct memory_tier` / `memory_dev_type` / `demotion_nodes`

```c
/* mm/memory-tiers.c:13 */
struct memory_tier {
	struct list_head list;          /* 全局 tier 链表 memory_tiers */
	struct list_head memory_types;  /* 该 tier 下的 memory_dev_type */
	int adistance_start;            /* 抽象距离区间起点 */
	struct device dev;              /* /sys/devices/virtual/memory_tiering/memory_tierN */
	nodemask_t lower_tier_mask;     /* 所有更低 tier 的节点集合 */
};
/* mm/memory-tiers.c:29 */
struct demotion_nodes {
	nodemask_t preferred;
};
```

- **abstract distance(抽象距离)**:`struct memory_dev_type` 的 `adistance`(`include/linux/memory-tiers.h:24`)是无量纲整数,越小越快,DRAM 基准是 `MEMTIER_ADISTANCE_DRAM`。`find_create_memory_tier()`(`mm/memory-tiers.c:197`)按 `MEMTIER_CHUNK_SIZE` 向下取整得到 tier 的 `adistance_start`,所以**一个 tier 覆盖一段距离区间**。
- `node_demotion[]`(`mm/memory-tiers.c:131`)每节点一份,**只有 `preferred` 一个掩码** —— v7.3.9 没有独立的 `struct node_demotion` 类型,也没有 `allowed` 字段,"允许的目标"改由调用方传入的 `allowed_mask` 表达。
- `top_tier_adistance`(`mm/memory-tiers.c:73`)记录最快 tier 的上界,`node_is_toptier()` 用 `adistance_start <= top_tier_adistance` 判定。
- `pg_data_t` 上的 `nbp_threshold` / `nbp_th_nr_cand` / `nbp_th_start`(`include/linux/mmzone.h:1577-1585`)是**晋升阈值**的自适应状态。

### 2.7 NUMA balancing 的统计结构

`struct numa_group` 定义在 `kernel/sched/fair.c:2466`:

```c
struct numa_group {
	refcount_t refcount;
	spinlock_t lock; /* nr_tasks, tasks */
	int nr_tasks;
	pid_t gid;
	int active_nodes;
	struct rcu_head rcu;
	unsigned long total_faults;
	unsigned long max_faults_cpu;
	unsigned long faults[];
};
```

`faults[]` 是柔性数组,`faults_mem[]` 在前、`faults_cpu[]` 在后,两段合计 `NR_NUMA_HINT_FAULT_STATS * nr_node_ids`,每段 `NR_NUMA_HINT_FAULT_TYPES * nr_node_ids`;后者按运行时间加权,用于判断"该把内存搬向 CPU 还是把任务搬向内存"。

`task_struct` 侧(`include/linux/sched.h:1387-1434`)的关键字段:

| 字段 | 作用 |
| ---- | ---- |
| `numa_scan_seq` | 与 `mm->numa_scan_seq` 比较,保证同一轮只处理一次 |
| `numa_scan_period` / `_max` | 扫描周期,由 `update_task_scan_period()` 按本地/远端比例自适应 |
| `numa_preferred_nid` | `task_numa_placement()` 选出的首选节点,`sched_setnuma()` 生效 |
| `numa_migrate_retry` / `node_stamp` / `numa_work` | 迁移时间戳与 `task_numa_work()` 的回调头 |
| `numa_group` | RCU 指针,只能由 current 在系统调用/缺页上下文改写 |
| `numa_faults` | 四段数组:`faults_memory` / `faults_cpu` / `faults_memory_buffer` / `faults_cpu_buffer` |
| `numa_faults_locality[3]` | `[0]` 远端、`[1]` 本地、`[2]` 迁移失败 |
| `numa_pages_migrated` | 累计迁移页数 |

`struct vma_numab_state`(`include/linux/mm_types.h:772`)记录单个 VMA 的扫描状态:`next_scan`、`pids_active[2]`(近似记录触发过缺页的 PID)、`start_scan_seq` / `prev_scan_seq`(防止同轮重复扫描)。

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    SC["set_mempolicy / mbind"]
    subgraph P["mm/mempolicy.c"]
        GETP["get_vma_policy()"]
        PNM["policy_nodemask()"]
    end
    subgraph A["分配路径"]
        VAF["vma_alloc_folio_noprof()"]
        APM["alloc_pages_mpol()"]
        BP["伙伴系统"]
    end
    subgraph N["NUMA balancing"]
        SCAN["task_numa_work() → change_prot_numa()"]
        FAULT["do_numa_page()"]
        MIG["migrate_misplaced_folio()"]
        SCHED["task_numa_fault() → task_numa_placement()"]
    end
    subgraph T["memory tiers"]
        DEMO["demote_folio_list()"]
        NDN["next_demotion_node()"]
    end
    RC["kswapd / direct reclaim"]

    SC --> GETP
    VAF --> GETP --> PNM --> APM --> BP
    SCAN -. "PTE 改成 PROT_NONE" .-> FAULT
    FAULT --> MIG
    FAULT --> SCHED
    RC --> DEMO --> NDN
    NDN -. "迁移目标" .-> MIG
```

一句话:**策略决定"新页放哪",balancing 决定"旧页搬哪",memory tiers 决定"内存不够时退到哪"**。

### 3.2 策略的建立与查询

```text
set_mempolicy(mode, nmask, maxnode)
  └─ kernel_set_mempolicy()      mm/mempolicy.c:1844
       ├─ sanitize_mpol_flags()  mm/mempolicy.c:1730
       ├─ get_nodes()            → nodemask_t nodes
       └─ do_set_mempolicy()     mm/mempolicy.c:1076
            └─ mpol_new()        mm/mempolicy.c:449 → mpol_set_nodemask() → 换装 current->mempolicy

mbind(start, len, mode, nmask, maxnode, flags)
  └─ kernel_mbind() → do_mbind() mm/mempolicy.c:1495
       ├─ queue_pages_range()    收集违反新策略的页
       ├─ mbind_range()          逐 VMA 替换策略
       └─ migrate_pages(..., MIGRATE_SYNC, MR_MEMPOLICY_MBIND)

get_mempolicy(policy, nmask, maxnode, addr, flags)
  └─ do_get_mempolicy()          mm/mempolicy.c:1156
       ├─ MPOL_F_MEMS_ALLOWED → cpuset_current_mems_allowed
       ├─ MPOL_F_ADDR          → __get_vma_policy(vma, addr, &ilx)
       └─ MPOL_F_NODE          → 下一个交错节点 / lookup_node()
```

`mpol_set_nodemask()`(`mm/mempolicy.c:412`)做三件事:与 `cpuset_current_mems_allowed ∩ node_states[N_MEMORY]` 求交、处理 `MPOL_F_RELATIVE_NODES` 的相对重映射、按 `mpol_store_user_nodemask()` 决定 `w` 里存哪一份。**策略一旦建立就不再直接看 cpuset**,后续 cpuset 变化通过 `mpol_rebind_task()` / `mpol_rebind_mm()`(`mm/mempolicy.c:562` / `:572`)走 `mpol_ops[mode].rebind()` 回调修正。

### 3.3 分配路径:从策略到 nid

```text
vma_alloc_folio_noprof(gfp, order, vma, addr)     mm/mempolicy.c:2537
  ├─ get_vma_policy(vma, addr, order, &ilx)       mm/mempolicy.c:2050
  │    ├─ __get_vma_policy()  → vm_ops->get_policy 或 vma->vm_policy
  │    ├─ 为空则 get_task_policy(current)
  │    └─ 若是 INTERLEAVE:ilx += (vma 起始 pgoff + 线性页偏移) >> order
  ├─ folio_alloc_mpol_noprof() → alloc_pages_mpol()  mm/mempolicy.c:2449
  │    ├─ policy_nodemask(gfp, pol, ilx, &nid)      mm/mempolicy.c:2271
  │    ├─ MPOL_PREFERRED_MANY → alloc_pages_preferred_many()  两段式
  │    ├─ THP + 非 INTERLEAVE → 先 __GFP_THISNODE|__GFP_NORETRY 本地试
  │    └─ __alloc_frozen_pages_noprof(gfp, order, nid, nodemask, ...)
  └─ mpol_cond_put(pol)                            共享策略才释放
```

`policy_nodemask()` 是策略层唯一的"翻译官",同时输出 `nodemask`(过滤条件)和 `nid`(首选节点)。注意 `MPOL_BIND` 分支对 `__GFP_THISNODE` 的 `WARN_ON_ONCE` —— 绑定策略和"只许本节点"矛盾。

交错模式有两种游标:`interleave_nodes()`(`mm/mempolicy.c:2123`)用 `current->il_prev` 做**进程级轮转**,适合 `alloc_pages()` 这类无确定地址的分配;`interleave_nid(pol, ilx)`(`mm/mempolicy.c:2250`)用 `ilx % nnodes` 做**地址确定**的静态选择,保证同一地址永远算出同一节点,`mpol_misplaced()` 才能做出一致判断。两者都先 `read_once_policy_nodemask()` 在栈上拷贝掩码(`barrier()` + `memcpy`),避免遍历期间被 rebind 改写。

### 3.4 NUMA balancing 闭环

```text
      (1) 扫描                        (2) 提示性缺页
task_numa_work()  kernel/sched/fair.c:4331   CPU 访问被改成 PROT_NONE 的页
  │ change_prot_numa()           → do_numa_page()      mm/memory.c:6353
  │ mm/mempolicy.c:899               numa_migrate_check() mm/memory.c:6218
  ▼                                    └─ mpol_misplaced() mm/mempolicy.c:2998
PTE present=0, protnone=1          ├─ NUMA_NO_NODE → 只重建映射
                                   └─ migrate_misplaced_folio_prepare()
      (4) 任务侧决策                       → migrate_misplaced_folio() mm/migrate.c:2835
task_numa_fault()  kernel/sched/fair.c:4193
  │ 累加 numa_faults[] / numa_faults_locality[]
  │ task_numa_group()    kernel/sched/fair.c:4045    ← (3) 统计入库
  │ task_numa_placement() kernel/sched/fair.c:3888 → sched_setnuma() → numa_migrate_preferred()
  └─ update_task_scan_period()          自适应下次扫描周期
```

四个环节缺一不可:

1. **打标记**。`task_numa_work()` 由 tick 触发,持 `mmap_read_trylock()` 遍历 VMA 并调 `change_prot_numa()`,把 PTE 改成 `PROT_NONE` 但保留 present 位;它跳过 `!vma_policy_mof(vma)`、只读文件映射、hugetlb、不可访问 VMA,并用 `vma->numab_state->pids_active[]` 跳过近期无缺页的 VMA。
2. **触发缺页**。应用再访问该页时进入 `do_numa_page()`(`mm/memory.c:6638` 分流),先在 PT 锁下用 `pte_same()` 确认 PTE 未变,再由 `numa_migrate_check()` 判断是否放错了地方。
3. **统计与分组**。`task_numa_fault()` 累加 `p->numa_faults[]`;非私有且没带 `TNF_NO_GROUP` 时调 `task_numa_group()` 并入/创建 `numa_group`。
4. **决策与迁移**。`task_numa_placement()` 按衰减窗口选最大故障节点并 `sched_setnuma()`;页侧由 `migrate_misplaced_folio()` 搬到 `target_nid`。

`update_task_scan_period()`(`kernel/sched/fair.c:3694`)是负反馈:本地比例高就拉长周期(目标约 70% 本地),有迁移失败也拉长周期。`NUMA_PERIOD_SLOTS` = 10、`NUMA_PERIOD_THRESHOLD` = 7 就是这个 70% 的来源。

### 3.5 memory tiers 与 demotion

```text
kswapd / direct reclaim (mm/vmscan.c)
  └─ shrink_folio_list() 中 do_demote_pass = can_demote(pgdat->node_id, sc, memcg)
       └─ demote_folio_list(&demote_folios, pgdat, memcg)   mm/vmscan.c:997
            ├─ node_get_allowed_targets(pgdat, &allowed_mask)  mm/memory-tiers.c:302
            │     → memtier->lower_tier_mask
            ├─ mem_cgroup_node_filter_allowed(memcg, &allowed_mask)
            ├─ next_demotion_node(pgdat->node_id, &allowed_mask)  mm/memory-tiers.c:330
            └─ migrate_pages(..., MIGRATE_ASYNC, MR_DEMOTION)
```

`demote_folio_list()` 的 `gfp_mask` 是 `GFP_HIGHUSER_MOVABLE & ~__GFP_RECLAIM | __GFP_NOMEMALLOC | GFP_NOWAIT`,即**不允许在降级路径上再触发回收**;`alloc_demote_folio()`(`mm/vmscan.c:966`)先带 `__GFP_THISNODE` 只在目标节点试一次,失败才放宽 —— 注释解释这是为了先迫使目标节点上的冷页也被降级,避免"热页落到慢层"。

冷热判定在 `should_numa_migrate_memory()`(`kernel/sched/fair.c:2922`):慢层页的 `_last_cpupid` 被复用为访问时间戳(`folio_use_access_time()` 为真时),`numa_hint_fault_latency()` 算出两次访问间隔,`latency >= nbp_threshold` 就认为太冷、拒绝晋升;`numa_promotion_adjust_threshold()`(`kernel/sched/fair.c:2895`)再根据 `PGPROMOTE_CANDIDATE` 增速动态调整阈值。

### 3.6 节点状态的建立:从 ACPI SRAT 到 `node_states`

```text
start_kernel() → setup_arch() → x86_numa_init() → numa_memblks_init(init_func, ...)
                                              mm/numa_memblks.c:442
  ├─ 清空 numa_nodes_parsed / node_possible_map / node_online_map; numa_reset_distance()
  ├─ init_func() = acpi_numa_init() / amd_numa_init() / dummy_numa_init()
  │     └─ 解析 SRAT → numa_add_memblk() → numa_set_distance()
  ├─ numa_cleanup_meminfo(&numa_meminfo)          合并/排序/去重
  ├─ numa_emulation(&numa_meminfo, numa_distance_cnt)
  │                    mm/numa_emulation.c:374   (numa=fake=N 时切分)
  └─ numa_register_meminfo(&numa_meminfo)
        ├─ node_possible_map = numa_nodes_parsed
        ├─ memblock_set_node(..., mb->nid)        给每个 region 打节点标签
        └─ numa_clear_kernel_node_hotplug()
之后 zone 初始化:node_set_state(nid, N_ONLINE / N_MEMORY / N_CPU)
```

`numa_off`(`arch/x86/mm/numa.c:26`)由 `numa=off` 置位,退回 `dummy_numa_init()` 的单节点拓扑。`numa_emu_cmdline()`(`mm/numa_emulation.c:19`)由 `arch/x86/mm/numa.c:35` 在解析到 `numa=fake=` 时调用;真正切分发生在 `numa_emulation()`,支持 `numa=fake=N`、`numa=fake=<size>M/G`、`numa=fake=N U` 三种形式。

### 3.7 调试与观测

| 位置 | 内容 |
| ---- | ---- |
| `/sys/devices/system/node/nodeN/` | `meminfo`、`numastat`、`vmstat`、`distance`、`cpumap`、`cpulist`(`drivers/base/node.c:651`) |
| `/sys/devices/system/node/{online,possible,has_memory,has_cpu}` | 直接对应 `node_states[]` 各位 |
| `/sys/devices/virtual/memory_tiering/memory_tierN/nodelist` | 每个 tier 的节点列表 |
| `/sys/kernel/mm/numa/demotion_enabled` | demotion 总开关 `numa_demotion_enabled`(`mm/memory-tiers.c:936`) |
| `/proc/sys/kernel/numa_balancing` | 0 关闭 / 1 普通 / 2 内存分层 / 3 两者 |
| `/sys/kernel/debug/sched/numa_balancing/` | `scan_delay_ms`、`scan_period_min_ms`、`scan_period_max_ms`、`scan_size_mb`、`hot_threshold_ms`(`kernel/sched/debug.c:738`) |
| `/proc/vmstat` | `numa_pte_updates`、`numa_huge_pte_updates`、`numa_hint_faults`、`numa_hint_faults_local`、`numa_pages_migrated`(`mm/vmstat.c:1372`) |

注意 v7.3.9 中 `kernel.numa_balancing_scan_size` 等**不再是 sysctl**,而是搬到了 debugfs(`kernel/sched/debug.c:738-744`);只有 `kernel.numa_balancing` 与 `kernel.numa_balancing_promote_rate_limit_MBps`(`kernel/sched/fair.c:153`)还在 `/proc/sys/kernel/`。

## 4. 关键代码走读

### 4.1 `mm/mempolicy.c:2050(get_vma_policy)`:策略查询的唯一入口

```c
struct mempolicy *get_vma_policy(struct vm_area_struct *vma,
				 unsigned long addr, int order, pgoff_t *ilx)
{
	struct mempolicy *pol;

	pol = __get_vma_policy(vma, addr, ilx);
	if (!pol)
		pol = get_task_policy(current);
	if (pol->mode == MPOL_INTERLEAVE ||
	    pol->mode == MPOL_WEIGHTED_INTERLEAVE) {
		*ilx += vma_start_pgoff(vma) >> order;
		*ilx += linear_page_delta(vma, addr) >> order;
	}
	return pol;
}
```

1. `__get_vma_policy()`(`mm/mempolicy.c:2027`)只有三行:`*ilx = 0`,然后看 `vma->vm_ops->get_policy` 是否存在 —— 存在(shmem/hugetlb)就走共享策略查找,否则返回 `vma->vm_policy`。
2. **VMA 策略优先于 task 策略**,但 `pol == NULL` 才回退。`do_get_mempolicy()` 特意用 `__get_vma_policy()` 而非本函数,注释写明"不要回退到 task 策略,要能返回 `MPOL_DEFAULT`"。
3. 交错模式的 `ilx` = VMA 起始 pgoff + 线性页偏移,再右移 `order`,使**同一文件页在任何 VMA 里都映射到同一节点**,这是 `mpol_misplaced()` 稳定判断的前提。
4. 返回的 `pol` 可能带 `MPOL_F_SHARED` 的额外引用,所以调用方必须配对 `mpol_cond_put()`;`vma_alloc_folio_noprof()` 末尾正是这么做的。

### 4.2 `mm/mempolicy.c:2271(policy_nodemask)`:模式到 nid 的翻译官

```c
static nodemask_t *policy_nodemask(gfp_t gfp, struct mempolicy *pol,
				   pgoff_t ilx, int *nid)
{
	nodemask_t *nodemask = NULL;

	switch (pol->mode) {
	case MPOL_PREFERRED:
		*nid = first_node(pol->nodes);
		break;
	case MPOL_PREFERRED_MANY:
		nodemask = &pol->nodes;
		if (pol->home_node != NUMA_NO_NODE)
			*nid = pol->home_node;
		break;
	case MPOL_BIND:
		nodemask = &pol->nodes;
		if (pol->home_node != NUMA_NO_NODE)
			*nid = pol->home_node;
		if (apply_policy_zone(pol, gfp_zone(current_gfp_context(gfp))) &&
		    cpuset_nodemask_valid_mems_allowed(&pol->nodes))
			nodemask = &pol->nodes;
		WARN_ON_ONCE(gfp & __GFP_THISNODE);
		break;
	/* ... MPOL_INTERLEAVE / MPOL_WEIGHTED_INTERLEAVE 见 3.3 ... */
	}
	return nodemask;
}
```

1. 出参 `*nid` 是"首选节点",`nodemask` 是"硬约束",两者独立:`MPOL_PREFERRED` 只改 `nid`,`MPOL_BIND` 设掩码且 `home_node != NUMA_NO_NODE` 时同时覆盖 `*nid`。老内核的 `policy_node()` + `policy_nodemask()` 两步在这里合并成一步。
2. `apply_policy_zone()`(`mm/mempolicy.c:2080`)是 movable 内存特例:若策略掩码只含 movable 节点,则只有 `ZONE_MOVABLE` 的分配才施加策略。`cpuset_nodemask_valid_mems_allowed()` 再确保策略没被 cpuset 挖空。
3. `WARN_ON_ONCE(gfp & __GFP_THISNODE)` 记录一个自相矛盾的请求:`__GFP_THISNODE` 表示"只许本节点",与 `MPOL_BIND` 的"按掩码 anywhere"冲突。
4. `NO_INTERLEAVE_INDEX` 是 `-1UL`(`include/linux/mempolicy.h:21`),用来区分"来自 `alloc_pages()`、无确定地址"和"来自 VMA、有 `ilx`"。

### 4.3 `mm/mempolicy.c:1495(do_mbind)`:唯一"边设策略边搬页"的接口

```c
	new = mpol_new(mode, mode_flags, nmask);
	if (IS_ERR(new))
		return PTR_ERR(new);

	/* 默认策略:允许跨空洞操作 */
	if (!new)
		flags |= MPOL_MF_DISCONTIG_OK;

	if (flags & (MPOL_MF_MOVE | MPOL_MF_MOVE_ALL))
		lru_cache_disable();
	/* ... mmap_write_lock(mm) 后 mpol_set_nodemask(new, nmask, scratch) ... */
	nr_failed = queue_pages_range(mm, start, end, nmask,
			flags | MPOL_MF_INVERT | MPOL_MF_WRLOCK, &pagelist);
	/* ... mbind_range() 逐 VMA 替换策略 ... */
	if (!err && !list_empty(&pagelist)) {
		nr_failed |= migrate_pages(&pagelist,
				alloc_migration_target_by_mpol, NULL,
				(unsigned long)&mmpol, MIGRATE_SYNC,
				MR_MEMPOLICY_MBIND, NULL);
	}
```

1. `mpol_new()` 对 `MPOL_DEFAULT` 返回 `NULL`,`do_mbind()` 因此用 `if (!new)` 表达"默认策略",并额外置 `MPOL_MF_DISCONTIG_OK` 允许跨空洞。
2. `lru_cache_disable()` / `lru_cache_enable()` 成对出现:只要带 `MPOL_MF_MOVE` 就先关掉 LRU 缓存,防止迁移过程中页被并发放回 LRU 导致隔离失败。
3. `queue_pages_range()` 以 `MPOL_MF_INVERT | MPOL_MF_WRLOCK` 走页表,把"节点不在 `nmask` 里"的页挑出来 —— `MPOL_MF_INVERT` 表示取反,即只挑**违反**新策略的页。
4. `mbind_range()` 与 `queue_pages_range()` 在 `mmap_write_lock()` 内完成;页迁移在 `mmap_write_unlock()` **之后**进行(`mm/mempolicy.c:1621-1626`),目标页由 `alloc_migration_target_by_mpol` 提供。注释"先锁 VMA 再扫描页"说的是锁 VMA 后再扫页,不是持锁迁移。
5. 交错模式下要先用第一个待迁移 folio 反推 `mmpol.ilx` 基准(`mpol_cond_put(get_vma_policy(vma, addr, order, &mmpol.ilx))`),否则迁移后的页会全挤到节点 0。

### 4.4 `mm/memory.c:6353(do_numa_page)`:提示性缺页的主循环

```c
	spin_lock(vmf->ptl);
	old_pte = ptep_get(vmf->pte);

	if (unlikely(!pte_same(old_pte, vmf->orig_pte))) {
		pte_unmap_unlock(vmf->pte, vmf->ptl);
		return 0;
	}
	pte = pte_modify(old_pte, vma->vm_page_prot);
	folio = vm_normal_folio(vma, vmf->address, pte);
	if (!folio || folio_is_zone_device(folio))
		goto out_map;

	target_nid = numa_migrate_check(folio, vmf, vmf->address, &flags,
					writable, &last_cpupid);
	if (target_nid == NUMA_NO_NODE)
		goto out_map;
	if (migrate_misplaced_folio_prepare(folio, vma, target_nid)) {
		flags |= TNF_MIGRATE_FAIL;
		goto out_map;
	}
	pte_unmap_unlock(vmf->pte, vmf->ptl);
	/* ... migrate_misplaced_folio() 后 task_numa_fault() ... */
out_map:
	/* ... 大页走 numa_rebuild_large_mapping(),此处为普通页分支 ... */
	numa_rebuild_single_mapping(vmf, vma, vmf->address, vmf->pte, writable);
```

1. `pte_same()` 是**乐观锁**:拿到 PT 锁后必须确认 PTE 与进入缺页时看到的一致,否则别人已经修好了,直接返回。
2. `pte_modify(old_pte, vma->vm_page_prot)` 把 `PROT_NONE` 换回 VMA 的正常保护;`writable` 只在持锁期间有效,所以提前算好。
3. `numa_migrate_check()`(`mm/memory.c:6218`)顺便记录 `NUMA_HINT_FAULTS` / `NUMA_HINT_FAULTS_LOCAL`,并返回 `mpol_misplaced()` 的结论。
4. 迁移前必须 `pte_unmap_unlock()`:迁移要睡眠,不能持 PT 锁;同时置 `writable = false`、`ignore_writable = true`,因为解锁期间 PTE 可能被改写。
5. `out_map:` 是所有非迁移路径的汇合点 —— 即使不迁移也必须把 `PROT_NONE` 恢复成可访问,否则应用会再次缺页死循环。大页走 `numa_rebuild_large_mapping()`,普通页走 `numa_rebuild_single_mapping()`(`mm/memory.c:6265`)。

配套的 `change_prot_numa()`(`mm/mempolicy.c:899`)只有十几行:`tlb_gather_mmu()` → `change_protection(..., MM_CP_PROT_NUMA)` → 统计 `NUMA_PTE_UPDATES` → `tlb_finish_mmu()`。真正改 PTE 的动作在 `mm/mprotect.c:331(change_pte_range)`,`prot_numa` 分支跳过已是 `pte_protnone()` 的项,并用 `folio_can_map_prot_numa()` 过滤不该打标记的 folio。

### 4.5 `kernel/sched/fair.c:4193(task_numa_fault)`:统计入库与任务迁移

```c
void task_numa_fault(int last_cpupid, int mem_node, int pages, int flags)
{
	struct task_struct *p = current;
	bool migrated = flags & TNF_MIGRATED;
	int cpu_node = task_node(current);
	int local = !!(flags & TNF_FAULT_LOCAL);
	int priv;

	if (!static_branch_likely(&sched_numa_balancing) || !p->mm)
		return;

	/* 慢层节点的缺页统计对普通 balancing 没有意义 */
	if (!node_is_toptier(mem_node) &&
	    (sysctl_numa_balancing_mode & NUMA_BALANCING_MEMORY_TIERING ||
	     !cpupid_valid(last_cpupid)))
		return;
	/* ... 分配 p->numa_faults[] ... */
	if (unlikely(last_cpupid == (-1 & LAST_CPUPID_MASK))) {
		priv = 1;
	} else {
		priv = cpupid_match_pid(p, last_cpupid);
		if (!priv && !(flags & TNF_NO_GROUP))
			task_numa_group(p, last_cpupid, flags, &priv);
	}
	if (time_after(jiffies, p->numa_migrate_retry))
		task_numa_placement(p);      /* → sched_setnuma() */
	/* ... numa_migrate_preferred(); 累加 numa_faults[] ... */
}
```

1. `static_branch_likely(&sched_numa_balancing)` 是**静态键**,`/proc/sys/kernel/numa_balancing` 写 0 时直接把整条路径折叠成 nop,运行期开销接近零。
2. `!p->mm` 覆盖 ksmd 这类"替别人缺页"的内核线程。
3. 第三段是 memory tiers 的特例:**慢层节点的缺页统计对普通 balancing 没有意义**,只有分层模式下才继续(那时冷页判定要靠它);`cpupid_valid(last_cpupid)` 为假表示首次访问,也放行。
4. `priv` 判定决定这页算"私有"还是"共享":首次访问(`last_cpupid` 是掩码全 1)一律算私有,否则看访问者 PID 是否与上次相同。非私有且没被 `TNF_NO_GROUP` 禁止时才尝试加入 `numa_group`;而 `numa_migrate_check()` 对只读页强制加了 `TNF_NO_GROUP`(注释解释:只读页多半在共享缓存里,分组没意义)。
5. `time_after(jiffies, p->numa_migrate_retry)` 把"页迁移"和"任务迁移"解耦成不同频率:`numa_migrate_preferred()` 内部会把 `numa_migrate_retry` 推后 `min(HZ, numa_scan_period/16)`,避免抖动。
6. 最后累加 `task_faults_idx(NUMA_MEMBUF, ...)`、`task_faults_idx(NUMA_CPUBUF, ...)` 与 `numa_faults_locality[local]`;`task_numa_placement()` 再把 buffer 搬进衰减窗口。

`task_numa_placement()`(`kernel/sched/fair.c:3888`)用 `for_each_online_node(nid)` 取最大 `faults` 的节点,再 `numa_nearest_node(max_nid, N_CPU)` 保证不会把任务迁到没有 CPU 的纯内存节点(这正是 `node_states[N_CPU]` 存在的理由之一),最后 `sched_setnuma(p, max_nid)` 与 `update_task_scan_period()`;组模式下还会用 `preferred_group_nid()` 在组的活跃节点集合里二次筛选。

### 4.6 `mm/memory-tiers.c:330(next_demotion_node)`:降级目标选择

```c
int next_demotion_node(int node, const nodemask_t *allowed_mask)
{
	struct demotion_nodes *nd;
	nodemask_t mask;

	if (!node_demotion)
		return NUMA_NO_NODE;
	nd = &node_demotion[node];

	rcu_read_lock();
	/* Filter out nodes that are not in allowed_mask. */
	nodes_and(mask, nd->preferred, *allowed_mask);
	rcu_read_unlock();

	if (!nodes_empty(mask))
		return node_random(&mask);

	/* 首选目标全被过滤掉:取反 allowed_mask 当作"已用节点集合" */
	nodes_complement(mask, *allowed_mask);
	return find_next_best_node(node, &mask);
}
```

1. `node_demotion` 在 `memory_tier_init()`(`mm/memory-tiers.c:903`)里 `kzalloc_objs(struct demotion_nodes, nr_node_ids)` 分配;未开启 `CONFIG_NUMA_MIGRATION` 时为 `NULL`,直接返回 `NUMA_NO_NODE`。
2. RCU 只包住 `nodes_and()` 这一小段 —— 注释明确"`node_demotion[]` 的更新不与本函数互斥,需要一致读的整块代码必须自己套 RCU"。`disable_all_demotion_targets()`(`mm/memory-tiers.c:376`)更新完会 `synchronize_rcu()`,保证读者要么看到"改之前+disable",要么看到"disable+改之后"。
3. 首选目标与 `allowed_mask`(来自 `lower_tier_mask` ∩ cpuset ∩ memcg)求交后非空,就 `node_random()` 随机挑一个。注释解释了为什么不用轮询:轮询需记录"上次选中的节点",会造成缓存行乒乓;per-CPU 又太复杂。**随机是刻意的权衡**。
4. 若首选目标全被过滤掉,`nodes_complement()` 把 `allowed_mask` 取反当作"已用节点集合",交给 `find_next_best_node()` 在剩余节点里找距离最近的,保证 cpuset 收缩后 demotion 仍能前进。

配套的 `node_is_toptier()`(`mm/memory-tiers.c:277`)只有十几行:`pgdat->memtier == NULL` 时返回 `true`(尚未注册 tier 的节点按最快处理),否则比较 `adistance_start <= top_tier_adistance`。`node_get_allowed_targets()`(`mm/memory-tiers.c:302`)直接返回 `memtier->lower_tier_mask`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 默认 | 作用 |
| ---- | ---- | ---- | ---- |
| `CONFIG_NUMA` | `arch/x86/Kconfig:1509` | 需显式开启 | 打开 NUMA 支持;`mm/Makefile:99` / `:122` 据此编译 `memory-tiers.o`、`numa.o` |
| `CONFIG_NUMA_MEMBLKS` | `mm/Kconfig:1455` | 由架构 select | 启用 `mm/numa_memblks.c`(SRAT 解析、距离表) |
| `CONFIG_NUMA_EMU` | `mm/Kconfig:1458` | n | 启用 `mm/numa_emulation.c`;依赖 `NUMA_MEMBLKS` 且 `X86 \|\| GENERIC_ARCH_NUMA` |
| `CONFIG_NUMA_MIGRATION` | `mm/Kconfig:673` | y(`depends on NUMA && MMU`) | 打开 `mbind()`/`migrate_pages()`/`move_pages()` 以及 **memory tiering 的 demotion 路径**;`select MIGRATION` |
| `CONFIG_MIGRATION` | `mm/Kconfig:684` | 由 `NUMA_MIGRATION` select | 底层页迁移 `mm/migrate.o`(`mm/Makefile:98`) |
| `CONFIG_NUMA_BALANCING` | `init/Kconfig:1026` | 需架构支持 | balancing 主开关;依赖 `ARCH_SUPPORTS_NUMA_BALANCING`、`ARCH_HAS_PTE_PROTNONE`、`NUMA_MIGRATION`、`!PREEMPT_RT` |
| `CONFIG_NUMA_BALANCING_DEFAULT_ENABLED` | `init/Kconfig:1050` | y | 启动时在多节点机器上自动打开(`check_numabalancing_enable()` 读取) |
| `CONFIG_NODES_SHIFT` | `arch/x86/Kconfig:1546` | 6(X86_64) | 决定 `MAX_NUMNODES = 1 << NODES_SHIFT` |

> 注意:v7.3.9 **没有** `CONFIG_MEMORY_TIERING`。`mm/Makefile:99` 是 `obj-$(CONFIG_NUMA) += memory-tiers.o`,tier 数据结构总是编译;demotion 代码在 `mm/memory-tiers.c` 中以 `#ifdef CONFIG_NUMA_MIGRATION` 包裹。

### 5.2 运行期开关

| 开关 | 位置 | 取值 | 说明 |
| ---- | ---- | ---- | ---- |
| `kernel.numa_balancing` | `/proc/sys/kernel/` | 0–3 | `0`=DISABLED、`1`=NORMAL、`2`=MEMORY_TIERING、`3`=两者(`include/linux/sched/sysctl.h:22-24`);表项 `kernel/sched/core.c:4819`,处理函数 `sysctl_numa_balancing()`(`:4690`)需 `CAP_SYS_ADMIN`,切到分层模式时会调 `reset_memory_tiering()` |
| `kernel.numa_balancing_promote_rate_limit_MBps` | `/proc/sys/kernel/` | 65536 | 每目标节点的晋升带宽上限(MB/s),`kernel/sched/fair.c:136` |
| `numa_balancing=enable\|disable` | 内核命令行 | — | `setup_numabalancing()`(`mm/mempolicy.c:3324`)解析为 `numabalancing_override`,优先级高于 Kconfig 默认值 |
| `numa=off` | 内核命令行 | — | 置 `numa_off`(`arch/x86/mm/numa.c:26`),退回单节点 |
| `/sys/kernel/debug/sched/numa_balancing/*` | debugfs | — | `scan_delay_ms`(1000)、`scan_period_min_ms`(1000)、`scan_period_max_ms`(60000)、`scan_size_mb`(256)、`hot_threshold_ms`(1000) |
| `/sys/kernel/mm/numa/demotion_enabled` | sysfs | 0/1 | demotion 总开关 `numa_demotion_enabled`(`include/linux/memory-tiers.h:39`) |
| `/sys/devices/virtual/memory_tiering/memory_tierN/nodelist` | sysfs | 只读 | tier 的节点列表 |
| `/sys/devices/system/node/nodeN/{meminfo,numastat,vmstat,distance}` | sysfs | 只读 | 节点级观测 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    MP["mm/mempolicy.c"]
    NB["kernel/sched/fair.c"]
    MT["mm/memory-tiers.c"]
    NS["nodemask / node_states"]
    PA["mm/page_alloc.c"]
    MG["mm/migrate.c"]
    VS["mm/vmscan.c"]
    MC["mm/memory.c"]
    MM["mm/mprotect.c"]
    CS["cpuset"]
    SH["mm/shmem.c / hugetlb"]
    SK["调度器 sched_setnuma"]

    NS --> MP
    MP -->|"nid + nodemask"| PA
    MP -->|"mpol_misplaced()"| MC
    NB -->|"change_prot_numa()"| MM
    MC -->|"migrate_misplaced_folio()"| MG
    MG -->|"alloc_misplaced_dst_folio()"| PA
    NB -->|"task_numa_fault()"| SK
    VS -->|"demote_folio_list()"| MT
    MT -->|"next_demotion_node()"| MG
    CS -->|"mpol_rebind_task()"| MP
    SH -->|"vm_ops->get_policy"| MP
```

| 模块 | 关系 | 关键接口 |
| ---- | ---- | -------- |
| 伙伴系统 | mempolicy 的最终执行者 | `policy_nodemask()` 输出的 `nid`/`nodemask` 直接进 `__alloc_frozen_pages_noprof()` |
| 缺页处理 | balancing 的触发点 | `do_numa_page()`、`change_prot_numa()` |
| 页迁移 | 搬运工 | `migrate_misplaced_folio_prepare()` / `migrate_misplaced_folio()`(`mm/migrate.c:2770` / `:2835`)、`migrate_pages()`、`MR_NUMA_MISPLACED` / `MR_DEMOTION` / `MR_MEMPOLICY_MBIND` |
| 回收 | demotion 的调用者 | `can_demote()` → `demote_folio_list()` |
| cpuset | 策略的约束来源 | `cpuset_current_mems_allowed` 参与 `mpol_set_nodemask()`;`mpol_rebind_task()` / `mpol_rebind_mm()` 响应 cpuset 变化 |
| 调度器 | 任务侧的 NUMA 决策 | `sched_setnuma()`、`numa_migrate_preferred()`;`task_numa_work()` 由 tick 驱动 |
| shmem / hugetlb | 共享策略宿主 | `vm_ops->get_policy` → `shmem_get_policy()` → `mpol_shared_policy_lookup()` |
| 内存热插拔 | 节点集合的变更源 | `node_set_state()` / `node_clear_state()` 修改 `node_states[]`;`memtier_hotplug_callback()` 重建 tier |

与现有文档的关系:

- 缺页如何分流到 `do_numa_page()`、`PROT_NONE` 与 uffd-wp 的区分见 [34-mm-page-fault.md](./34-mm-page-fault.md);
- `demote_folio_list()` 在回收流程中的位置、`kswapd` 与直接回收的分工见 [37-mm-reclaim.md](./37-mm-reclaim.md);
- `migrate_pages()` 的隔离/拷贝/映射替换细节见 [45-mm-migration.md](./45-mm-migration.md);
- `nid` + `nodemask` 如何被伙伴系统消费、zonelist fallback 如何工作见 [12-mm-buddy.md](./12-mm-buddy.md);
- THP 在 `alloc_pages_mpol()` 中"先本地 `__GFP_THISNODE` 试、失败再放宽"的特例见 [41-mm-thp.md](./41-mm-thp.md);
- slab 的 `mempolicy_slab_node()` 如何复用策略见 [13-mm-slub.md](./13-mm-slub.md);
- `vm_policy` 如何随 `mmap()`/`fork()` 复制与释放见 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md);
- 页表项的 `PROT_NONE` / present 语义见 [11-mm-page-table.md](./11-mm-page-table.md)。

## 7. 参考资料

- `Documentation/mm/numa.rst` —— 内核视角的 NUMA 概念、节点映射、sysfs 接口。
- `Documentation/admin-guide/mm/numa_memory_policy.rst` —— `set_mempolicy()` / `mbind()` / `get_mempolicy()` 的用户态语义。
- `Documentation/admin-guide/mm/numaperf.rst` —— 发起端/目标端、访问分类、HMAT 与内存分层性能模型。
- `Documentation/admin-guide/numastat.rst` —— `numastat` 工具与 per-node 计数器。
- `Documentation/mm/page_migration.rst` —— 页迁移机制、`migrate_pages()` / `move_pages()`、`MR_*` 来源。
- `Documentation/ABI/testing/sysfs-kernel-mm-memory-tiers` —— `/sys/devices/virtual/memory_tiering/` 布局。
- `Documentation/ABI/testing/sysfs-kernel-mm-numa` —— `/sys/kernel/mm/numa/demotion_enabled`。
- `Documentation/ABI/testing/sysfs-kernel-mm-mempolicy-weighted-interleave` —— 加权交错权重表。
- `Documentation/arch/x86/x86_64/fake-numa-for-cpusets.rst` —— `numa=fake` 与 cpuset 配合。
- `Documentation/admin-guide/kernel-parameters.txt` —— `numa=`、`numa_balancing=` 参数说明。

相关文档:

- [12-mm-buddy.md](./12-mm-buddy.md)、[34-mm-page-fault.md](./34-mm-page-fault.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[41-mm-thp.md](./41-mm-thp.md)、[45-mm-migration.md](./45-mm-migration.md)
