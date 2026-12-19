# 39 OOM killer:选择、杀死与 reaper

> **对应源码**:`mm/oom_kill.c`、`include/linux/oom.h`、`mm/page_alloc.c`、`mm/memcontrol.c`、`mm/vmscan.c`、`include/linux/sched.h`
> **内核版本**:v7.3.9

> **注**:本文还引用 `mm/memcontrol-v1.c`、`mm/memory.c`、`mm/mmap.c`、`kernel/exit.c`、`fs/proc/base.c`、`drivers/tty/sysrq.c`。以 v7.3.9 为准,有三点与旧资料不同:(1)`panic_on_oom` 注册在 `vm` 下(`mm/oom_kill.c:730`),路径是 `/proc/sys/vm/panic_on_oom`;(2)`mm_types.h` 已无 `MMF_OOM_VICTIM` 位,"是否为 victim"由 `signal_struct->oom_mm` 是否非空表达(`tsk_is_oom_victim()`);(3)reaper 调用 `zap_vma_for_reaping()`(`mm/memory.c:2275`),`mm/` 下已无 `unmap_page_range()`。

## 1. 概述

OOM killer(Out-Of-Memory killer,内存耗尽杀手)是页分配器的最后一道防线:当 `__alloc_pages_slowpath()` 中的 direct reclaim(直接回收)与 compaction(内存压缩)重试多次仍无法满足分配时,内核按启发式选出一个"占用内存最多、最不值得保留"的用户进程发送 `SIGKILL`,释放它的匿名页、页表和 swap 占用,让触发分配的任务能继续前进。它的目的不是节省内存,而是避免整机在分配循环中活锁(死锁):找不到任何可杀进程时,`out_of_memory()` 直接 `panic("System is deadlocked on memory")`。按作用域分两类:**全局 OOM** 由 `__alloc_pages_may_oom()` 触发,`oc->memcg == NULL`,候选是全部用户进程;**memcg OOM** 由 `try_charge_memcg()` 超过 `memory.max` 触发,候选只在该 memcg 及其子级内。victim 未必能及时退出(可能卡在 `mmap_lock` 或不可中断睡眠上),所以内核线程 `oom_reaper` 会在 2 秒后异步拆掉 victim 的匿名页映射,让系统不必等进程真正退出。

| 文件 | 职责 |
| ---- | ---- |
| `mm/oom_kill.c` | OOM killer 主体:`out_of_memory()`、`oom_badness()`、`oom_kill_process()`、`oom_reaper` 线程、三个 sysctl、`process_mrelease(2)` |
| `include/linux/oom.h`、`include/linux/sched.h`、`include/linux/sched/signal.h` | `struct oom_control`、`enum oom_constraint`、`oom_task_origin()`/`tsk_is_oom_victim()`、`check_stable_address_space()`;`task_struct->oom_reaper_list/oom_reaper_timer`、`signal_struct->oom_score_adj/oom_mm` |
| `mm/page_alloc.c` | 入口 `__alloc_pages_may_oom()`;victim 的内存预留(`ALLOC_OOM`)判定 `oom_reserves_allowed()` |
| `mm/memcontrol.c` / `mm/memcontrol-v1.c` | memcg OOM:`mem_cgroup_oom()`、`memory.oom.group`、`memory.events`,v1 的 `oom_kill_disable` |
| `mm/vmscan.c` | OOM 之前的回收:`try_to_free_pages()`/`try_to_free_mem_cgroup_pages()` |

## 2. 关键数据结构

### 2.1 `struct oom_control`(`include/linux/oom.h:28`)

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `zonelist` | `:30` | 触发分配的 zonelist,用于判定 cpuset 约束;memcg 与 sysrq 路径为 `NULL` |
| `nodemask` | `:33` | 分配的 nodemask;非空且不覆盖全部内存节点时判为 `CONSTRAINT_MEMORY_POLICY`(`mm/oom_kill.c:283`) |
| `memcg` | `:36` | 发生 OOM 的 memcg;`NULL` 即全局 OOM(`is_memcg_oom()`,`mm/oom_kill.c:72`) |
| `gfp_mask` | `:39` | GFP 掩码;缺 `__GFP_FS` 的全局分配不走 OOM killer(`mm/oom_kill.c:1133`) |
| `order` | `:45` | 分配阶数;`-1` 表示 sysrq 触发(`is_sysrq_oom()`,`:154`),仅用于显示 |
| `totalpages` | `:48` | badness 归一化基准,由 `constrained_alloc()` 填充(`:258`/`:263`/`:285`/`:298`) |
| `chosen` | `:49` | 选中的 victim(持 task 引用);`(void *)-1UL` 表示中止 |
| `chosen_points` | `:50` | 目前最高 badness,初值 `LONG_MIN`(`select_bad_process()`,`:364`) |
| `constraint` | `:53` | `enum oom_constraint`,决定 `panic_on_oom=1` 是否生效,也出现在 dmesg 的 `oom-kill:constraint=` 行 |

### 2.2 `enum oom_constraint`(`include/linux/oom.h:17`)

由 `constrained_alloc()`(`mm/oom_kill.c:249`)计算:

| 值 | 判定条件 | `oc->totalpages` 取值 |
| -- | -------- | --------------------- |
| `CONSTRAINT_NONE` | 无限制的普通分配(`__GFP_THISNODE` 也归此类,`:275`) | `totalram_pages() + total_swap_pages`(`:263`) |
| `CONSTRAINT_CPUSET` | zonelist 中存在 cpuset 不允许的 zone(`:294`) | cpuset 允许节点的 present pages + swap(`:298`) |
| `CONSTRAINT_MEMORY_POLICY` | `oc->nodemask` 非空且不覆盖全部内存节点(`:283`) | nodemask 内节点 present pages + swap(`:285`) |
| `CONSTRAINT_MEMCG` | `oc->memcg != NULL`(`:257`) | `mem_cgroup_get_max()`(`:258`),即 `memory.max` |

### 2.3 任务侧字段

| 字段 | 定义位置 | 含义 |
| ---- | -------- | ---- |
| `signal_struct->oom_flag_origin` | `include/linux/sched/signal.h:239` | "该线程组是 OOM 源头";`oom_task_origin()`(`include/linux/oom.h:69`)为真时直接以 `LONG_MAX` 当选(`mm/oom_kill.c:334`) |
| `signal_struct->oom_score_adj` / `oom_score_adj_min` | `:240` / `:241` | 用户可调的 -1000~1000 偏移(`include/uapi/linux/oom.h:9-10`),-1000 即免疫;`_min` 是写入下限,仅 `CAP_SYS_RESOURCE` 可改 |
| `signal_struct->oom_mm` | `:243` | 被选中时记录的 mm(持 `mm_count`);非空即 victim(`tsk_is_oom_victim()`,`include/linux/oom.h:74`),reaper 据此取 mm(`:606`) |
| `task_struct->oom_reaper_list` | `include/linux/sched.h:1608`(`CONFIG_MMU`) | victim 单链表,供 `oom_reaper` 消费 |
| `task_struct->oom_reaper_timer` | `:1609` | victim 专属定时器,到期触发 `wake_oom_reaper()` |
| `task_struct->memcg_in_oom` | `:1572`(`CONFIG_MEMCG_V1`) | v1 `oom_kill_disable=1` 时记下待处理的 memcg,缺页返回处收尾 |
| `TIF_MEMDIE` | `include/asm-generic/thread_info_tif.h:18` | 线程级"正被 OOM 杀死"标志,`mark_oom_victim()` 置位、`exit_oom_victim()` 清除;`!CONFIG_MMU` 时取预留的唯一依据(`mm/page_alloc.c:4620`) |

### 2.4 `mm_struct->flags` 中的 OOM 位(`include/linux/mm_types.h`)

| 位 | 值 | 定义位置 | 谁设置 | 含义 |
| -- | -- | -------- | ------ | ---- |
| `MMF_OOM_SKIP` | 21 | `:1971` | `exit_mmap()`(`mm/mmap.c:1322`)、`dup_mmap()` 失败路径(`:1850`)、`oom_reap_task()` 收尾(`mm/oom_kill.c:628`)、mm 被 init 钉住(`:971`) | 该 mm 对 killer/reaper 不再有意义:badness 返回 `LONG_MIN`(`:218`),reaper 跳过(`:577`) |
| `MMF_UNSTABLE` | 22 | `:1972` | `__oom_reap_task_mm()` 开头(`:525`) | reaper 开始拆映射,`copy_from_user()` 可能读到零页;缺页路径经 `check_stable_address_space()`(`include/linux/oom.h:92`)返回 `VM_FAULT_SIGBUS` |
| `MMF_OOM_REAP_QUEUED` | 25 | `:1977` | `queue_oom_reaper()`(`:689`,`test_and_set`) | 该 mm 已排入 reaper,防止重复排队 |

> v7.3.9 中**不存在** `MMF_OOM_VICTIM`,其角色由 `signal_struct->oom_mm` + `TIF_MEMDIE` 承担;mm 标志位经 `mm_flags_test()`/`mm_flags_set()`/`mm_flags_test_and_set()`(`include/linux/mm.h:959-974`)访问。

### 2.5 OOM killer 自身的状态(`mm/oom_kill.c`)

| 变量 | 行 | 说明 |
| ---- | -- | ---- |
| `oom_lock` | `:68` | 串行化所有 `out_of_memory()` 调用,`oom_killer_disable()` 也靠它稳定 `oom_killer_disabled` |
| `oom_victims` / `oom_victims_wait` | `:480-481` | 在途 victim 计数与等待队列 |
| `oom_killer_disabled` | `:483` | 为真时 `out_of_memory()` 直接返回 false(`:1107`) |
| `oom_reaper_th` / `oom_reaper_wait` / `oom_reaper_list` / `oom_reaper_lock` | `:508-511`(`CONFIG_MMU`) | reaper 线程、等待队列、victim 单链表及其锁 |
| `MAX_OOM_REAP_RETRIES` = 10 / `OOM_REAPER_DELAY` = `2*HZ` | `:602` / `:685` | `oom_reap_task()` 最多重试 10 次、每次间隔 `HZ/10`;SIGKILL 后给 victim 2 秒自然退出 |

### 2.6 memcg 侧(`include/linux/memcontrol.h`)

| 字段/枚举 | 定义位置 | 说明 |
| --------- | -------- | ---- |
| `mem_cgroup->memory`(`page_counter`,`.max` 即 `memory.max`) | `:209` | `try_charge_memcg()` 的 charge 上限 |
| `mem_cgroup->oom_group` | `:240` | `memory.oom.group`;memcg OOM 时整组杀死 |
| `mem_cgroup->oom_kill_disable` | `:303` | 仅 v1;为 1 时不在此处调 OOM killer |
| `mem_cgroup->memory_events[]` / `memory_events_local[]` | `:253-254` | `memory.events`/`.local` 的计数器,下标为 `enum memcg_memory_event`(`:46`):`MEMCG_MAX`、`MEMCG_OOM`、`MEMCG_OOM_KILL`、`MEMCG_OOM_GROUP_KILL` 等 |

## 3. 核心流程

### 3.1 总览

```mermaid
flowchart TD
    A["__alloc_pages_slowpath<br/>回收/压缩重试耗尽"] --> B["__alloc_pages_may_oom<br/>trylock oom_lock"]
    B --> C["out_of_memory(oc)"]
    T["try_charge_memcg<br/>memory.max 超限"] --> M["mem_cgroup_oom"] --> C2["mem_cgroup_out_of_memory<br/>lock oom_lock"] --> C
    S["sysrq f → moom_callback"] --> C
    C --> P{"task_will_free_mem(current)?"}
    P -- 是 --> V["mark_oom_victim + queue_oom_reaper(current)"]
    P -- 否 --> Q{"panic_on_oom=1/2?"}
    Q -- 是 --> X["panic()"]
    Q -- 否 --> R{"oom_kill_allocating_task<br/>且为全局 OOM?"}
    R -- 是 --> K["oom_kill_process(chosen=current)"]
    R -- 否 --> SL["select_bad_process<br/>oom_evaluate_task → oom_badness"]
    SL -- "chosen == NULL" --> X2["panic(deadlocked)"]
    SL -- chosen --> K
    K --> KP["__oom_kill_process<br/>SIGKILL → mark_oom_victim"]
    KP --> QR["queue_oom_reaper<br/>2s 定时器"]
    V --> QR
    QR --> W["wake_oom_reaper<br/>挂入 oom_reaper_list"]
    W --> RP["oom_reaper 线程<br/>oom_reap_task → __oom_reap_task_mm"]
    RP --> Z["zap_vma_for_reaping<br/>MMF_UNSTABLE → MMF_OOM_SKIP"]
```

### 3.2 全局 OOM 入口:分配慢路径

```text
__alloc_pages_noprof()                                   mm/page_alloc.c:5556
  └─ __alloc_pages_slowpath()                            mm/page_alloc.c:4811
       ├─ __alloc_pages_direct_reclaim() → try_to_free_pages()          mm/vmscan.c
       ├─ should_reclaim_retry()                         mm/page_alloc.c:4664
       │     no_progress_loops > MAX_RECLAIM_RETRIES(16, mm/internal.h:723)
       └─ __alloc_pages_may_oom()                         mm/page_alloc.c:4082
             ├─ mutex_trylock(&oom_lock) 失败 → did_some_progress=1 返回     :4100
             ├─ 高水位再试一次分配,捕捉并行 OOM kill 释放的页               :4113
             ├─ 跳过:PF_DUMPCORE / order>3 / __GFP_RETRY_MAYFAIL|__GFP_THISNODE /
             │   最高 zone<ZONE_NORMAL / pm_suspended_storage()                       :4120-4139
             └─ out_of_memory(&oc)                        mm/oom_kill.c:1103
```

`__alloc_pages_may_oom()` 返回后(`mm/page_alloc.c:5094-5107`):拿到页即成功;`did_some_progress > 0` 则 `goto retry`;若 `current` 本身是 victim 且已持有 `ALLOC_OOM` 预留(`oom_reserves_allowed()`,`:4611`;`__gfp_pfmemalloc_flags()`,`:4642`)仍失败,则 `goto nopage`,避免 victim 用预留页无限循环。

### 3.3 选择:`select_bad_process()` → `oom_evaluate_task()` → `oom_badness()`

`select_bad_process()`(`mm/oom_kill.c:362`)把 `chosen_points` 置为 `LONG_MIN`(`:364`),然后:memcg OOM 用 `mem_cgroup_scan_tasks(oc->memcg, oom_evaluate_task, oc)`(`:367`,`mm/memcontrol.c:1414`)遍历该 memcg 子树任务;全局 OOM 在 `rcu_read_lock()` 下 `for_each_process` 只看线程组组长(`:372`)。每个候选经 `oom_evaluate_task()` 过滤:

1. `oom_unkillable_task()`(`:160`):全局 init 或 `PF_KTHREAD`(`include/linux/sched.h:1820`)→ 跳过。
2. 非 memcg OOM 时 `oom_cpuset_eligible()`(`:90`,`CONFIG_NUMA`):mempolicy 节点或 cpuset mems 与触发者不相交 → 跳过。
3. 已有 victim(`tsk_is_oom_victim()`):其 mm 已 `MMF_OOM_SKIP` 则跳过,否则 `goto abort`,把 `oc->chosen` 置为 `(void *)-1UL` 结束扫描,让正在退出的 victim 先完成(`:324-327`)。
4. `oom_task_origin()` → `points = LONG_MAX`,直接当选(`:334`);`set_current_oom_origin()` 的调用者见 `mm/swapfile.c:3218`(`swapoff` → `try_to_unuse`)、`mm/ksm.c:3618`(`KSM_RUN_UNMERGE`)、`kernel/trace/ring_buffer.c:2493`。
5. 否则 `points = oom_badness(task, oc->totalpages)`;低于 `chosen_points` → 跳过;相等则替换 `oc->chosen`,后遍历到的任务胜出(`:339-348`)。

`oom_badness()`(`:199`)的公式:`points = RSS + MM_SWAPENTS + pgtables_bytes/PAGE_SIZE + oom_score_adj × (totalpages/1000)`。返回 `LONG_MIN`(不可杀)的条件:全局 init、内核线程、`oom_score_adj == OOM_SCORE_ADJ_MIN`(-1000)、mm 已 `MMF_OOM_SKIP`、`in_vfork()`(vfork 子进程与父共享 mm,`include/linux/sched/mm.h:215`)。v7.3.9 的 `oom_badness()` **不检查** `CAP_SYS_ADMIN`;特权只体现在写 `oom_score_adj` 时的 `CAP_SYS_RESOURCE`。

### 3.4 杀死:`oom_kill_process()` → `__oom_kill_process()` → `mark_oom_victim()`

```mermaid
sequenceDiagram
    participant O as out_of_memory
    participant KP as oom_kill_process
    participant KP2 as __oom_kill_process
    participant E as victim 退出路径
    O->>KP: oc->chosen
    KP->>KP: task_will_free_mem? → 是则仅标记并入队(:1021-1027)
    KP->>KP2: __ratelimit → dump_header/dump_oom_victim,取 oom_group 后调用(:1040-1042)
    KP2->>E: do_send_sig_info(SIGKILL)(:943) → mark_oom_victim(:944)
    KP2->>E: 杀共享 mm 的其他线程组(:963-985),queue_oom_reaper(:988)
    KP->>KP: oom_group 存在 → 杀整组 + MEMCG_OOM_GROUP_KILL(:1047-1053)
    E->>E: exit_mmap() 置 MMF_OOM_SKIP(mm/mmap.c:1322)
    E->>E: exit_oom_victim(): 清 TIF_MEMDIE, oom_victims--(kernel/exit.c:593)
```

- `task_will_free_mem()`(`:865`)为真(victim 已在退出、共享 mm 者都在退出且未被 reaper 处理过):只 `mark_oom_victim()` + `queue_oom_reaper()`(`:1021-1027`),不 dump、不杀其他进程。
- dmesg 受 `DEFINE_RATELIMIT_STATE(oom_rs)` 限速(`:1012`):`dump_header()`(`:456`)打印触发者、`gfp_mask`、`order`、栈与内存概览,`dump_oom_victim()`(`:444`)打印 `oom-kill:constraint=...,task=...,pid=...`,`sysctl_oom_dump_tasks` 为 1 时 `dump_tasks()`(`:422`)列出候选任务的 RSS/swap/pgtables/`oom_score_adj`。
- `signal_struct->oom_mm` 在 `free_signal_struct()` 中 `mmdrop_async()`(`kernel/fork.c:755`),随线程组释放。

### 3.5 reaper:`oom_reaper` 线程

```text
t=0    queue_oom_reaper(tsk)        mm/oom_kill.c:686
         MMF_OOM_REAP_QUEUED 置位 → get_task_struct → arm tsk->oom_reaper_timer
t=2s   wake_oom_reaper(timer)       mm/oom_kill.c:656
         mm 已 MMF_OOM_SKIP → put_task_struct;否则头插 oom_reaper_list 并 wake_up
       oom_reaper()                 mm/oom_kill.c:634  set_freezable,wait_event_freezable 取链表头
       oom_reap_task(tsk)           mm/oom_kill.c:603  mm = tsk->signal->oom_mm
         最多 MAX_OOM_REAP_RETRIES(10) 次 oom_reap_task_mm(),每次间隔 HZ/10
       oom_reap_task_mm()           mm/oom_kill.c:562  mmap_read_trylock + MMF_OOM_SKIP 检查
       __oom_reap_task_mm(mm)       mm/oom_kill.c:513
         置 MMF_UNSTABLE → 反向遍历 VMA → 匿名或非共享 VMA → zap_vma_for_reaping()
       收尾                         :622-631  oom_reaper_list=NULL,置 MMF_OOM_SKIP,put_task_struct
```

设计约束:reaper **只处理已收到 SIGKILL 的 victim**——`queue_oom_reaper()` 的三个调用点 `:1023`、`:988`、`:1124` 都紧跟 `mark_oom_victim()`;只拆匿名/私有映射(文件页能回收的早已回收),跳过 `VM_HUGETLB|VM_PFNMAP`(`:534`),从地址高端往低端扫(`:527-531`)。`zap_vma_for_reaping()`(`mm/memory.c:2275`)以 `details.reaping = true` 跳过可能睡眠的 `uprobe_munmap()`(`:2234`),`mmu_notifier_invalidate_range_start_nonblock()` 返回非零则 `-EBUSY`,留待重试。

用户态也可主动触发:`process_mrelease(2)`(`mm/oom_kill.c:1195`)对 `task_will_free_mem()` 为真的进程持 `mmap_read_lock` 调 `__oom_reap_task_mm()`。

### 3.6 memcg OOM

`try_charge_memcg()`(`mm/memcontrol.c:2660`)在 `memory.max` 超限后:记 `MEMCG_MAX` 事件 → `try_to_free_mem_cgroup_pages()` → `drain_all_stock()` → 重试 `nr_retries` 次;若 `current` 是已被 reaper 处理的 victim 则直接 `goto nomem`(`:2726-2727`)。全部失败后:

```text
mem_cgroup_oom()                 mm/memcontrol.c:1970
  ├─ order > PAGE_ALLOC_COSTLY_ORDER → false                              :1974
  ├─ memcg_memory_event(MEMCG_OOM)  memory.events oom                     :1977
  ├─ memcg1_oom_prepare()          v1 oom_kill_disable=1 → false           (mm/memcontrol-v1.c:1432)
  ├─ mem_cgroup_out_of_memory()    lock oom_lock → 查 margin → out_of_memory(&oc)   :1937-1959
  └─ memcg1_oom_finish()                                                     (mm/memcontrol-v1.c:1472)
try_charge_memcg():true → passed_oom=true, nr_retries=MAX_RECLAIM_RETRIES, retry    :2776-2780
                   false → nomem:非 __GFP_NOFAIL|__GFP_HIGH 则 -ENOMEM               :2782-2791
```

memcg OOM 与全局 OOM 共用 `out_of_memory()`,差别全在 `oc->memcg` 非空:约束为 `CONSTRAINT_MEMCG`、候选限定在 memcg 子树、`panic_on_oom=1` 与 `oom_kill_allocating_task` 均不生效、找不到 victim 不 panic、`__GFP_FS` 不是跳过条件。`memory.oom.group=1` 时 `mem_cgroup_get_oom_group()`(`:1999`)从 victim 所在 memcg 向上(至 `oom_domain`,即触发 OOM 的 memcg,为止)找到设了 `oom_group` 的祖先,`oom_kill_process()` 用 `oom_kill_memcg_member()`(`mm/oom_kill.c:998`)杀整组并记 `MEMCG_OOM_GROUP_KILL`。`memory.high` 超限走 `__mem_cgroup_handle_over_high()`(`:2570`),只回收加节流,**不涉及** OOM killer。

`memory.max` 写入更小值也会在 `memory_max_write()` 中直接调 `mem_cgroup_out_of_memory()`(`:4968-4969`)。

缺页路径收尾:`handle_mm_fault()`(`mm/memory.c:6909`)对用户态缺页,若 `task_in_memcg_oom(current)` 但没有 `VM_FAULT_OOM`,则 `mem_cgroup_oom_synchronize(false)` 清理(`:6970-6971`);若返回 `VM_FAULT_OOM`,x86 的 `do_user_addr_fault()`(`arch/x86/mm/fault.c:1216`)在 `:1447` 调 `pagefault_out_of_memory()`(`mm/oom_kill.c:1180`):`mem_cgroup_oom_synchronize(true)` 等待 memcg OOM 化解;全局 OOM 已在分配上下文处理,缺页处只打印限速警告并重试。

### 3.7 人工触发与 panic

- **sysrq f**:`sysrq_handle_moom()`(`drivers/tty/sysrq.c:404`)调度 `moom_callback()`(`:385`),构造 `order = -1` 的 `oc` 后持 `oom_lock` 调 `out_of_memory()`。`is_sysrq_oom()` 为真时跳过 notifier 捷径(`:1112`)、"已有 victim 则中止"(`:324`)与 `panic_on_oom`(`:1073`),找不到候选也不 panic(`:1165`)。
- **panic_on_oom**:`check_panic_on_oom()`(`:1059`)——`sysctl==1` 仅 `CONSTRAINT_NONE` 时 panic,`sysctl==2` 一律 panic;与 `panic_on_oops`(`kernel/panic.c:58`)是两个独立开关。
- **`oom_killer_disable()`**(`:813`):无 sysctl,仅 `freeze_processes()`(`kernel/power/process.c:149`)调用,挂起期间让分配直接失败。

## 4. 关键代码走读

### 4.1 `mm/page_alloc.c:4082(__alloc_pages_may_oom)`

```c
	struct oom_control oc = {                   /* :4085 */
		.zonelist = ac->zonelist, .nodemask = ac->nodemask,
		.memcg = NULL,                          /* 全局 OOM */
		.gfp_mask = gfp_mask, .order = order, };
	/* ... */
	if (!mutex_trylock(&oom_lock)) {            /* :4100 */
		*did_some_progress = 1;                 /* 别人正在杀,自己回去重试 */
		schedule_timeout_uninterruptible(1);
		return NULL;
	}
	page = get_page_from_freelist(..., ALLOC_WMARK_HIGH|ALLOC_CPUSET, ac);  /* :4113 */
	if (current->flags & PF_DUMPCORE)                           /* :4120 */
		goto out;
	if (order > PAGE_ALLOC_COSTLY_ORDER)                        /* :4123 */
		goto out;
	if (gfp_mask & (__GFP_RETRY_MAYFAIL | __GFP_THISNODE))      /* :4133 */
		goto out;
	if (ac->highest_zoneidx < ZONE_NORMAL)                      /* :4136 */
		goto out;
	if (pm_suspended_storage())                                 /* :4138 */
		goto out;
	if (out_of_memory(&oc) ||                                   /* :4151 */
	    WARN_ON_ONCE_GFP(gfp_mask & __GFP_NOFAIL, gfp_mask)) {
		*did_some_progress = 1;
	}
out:
	mutex_unlock(&oom_lock);                                     /* :4164 */
	return page;
```

- `mutex_trylock` 失败说明别的上下文正在 OOM:视为"有进展"让慢路径重试而不排队,避免多个上下文各杀一个进程;第二次 `get_page_from_freelist()` 只为确认并行 kill 释放的页是否已够用。
- 跳过条件的共性是"杀了也帮不上忙":coredump 吃光预留;`order > 3`(`include/linux/mmzone.h:63`)凑不出连续块;`__GFP_RETRY_MAYFAIL`/`__GFP_THISNODE` 有自己的回退且可能释放错节点;DMA32/highmem 不是全局不足;存储挂起时无法换出。
- `out_of_memory()` 返回 true 即视为有进展;`__GFP_NOFAIL` 再经 `__alloc_pages_cpuset_fallback()` 以 `ALLOC_NO_WATERMARKS` 取预留页。

### 4.2 `mm/oom_kill.c:1103(out_of_memory)`

```c
	/* bool out_of_memory(struct oom_control *oc) */
	if (oom_killer_disabled)                             /* :1107 */
		return false;
	if (!is_memcg_oom(oc)) {
		blocking_notifier_call_chain(&oom_notify_list, 0, &freed);   /* :1111 */
		if (freed > 0 && !is_sysrq_oom(oc))
			return true;
	}
	if (task_will_free_mem(current)) {                   /* :1122 */
		mark_oom_victim(current);
		queue_oom_reaper(current);
		return true;
	}
	if (!(oc->gfp_mask & __GFP_FS) && !is_memcg_oom(oc))  /* :1133 */
		return true;
	oc->constraint = constrained_alloc(oc);             /* :1140 同时算出 totalpages */
	check_panic_on_oom(oc);                              /* :1143 */
	/* ... oom_kill_allocating_task 分支(:1145-1152):全局 OOM 时直接选 current ... */
	select_bad_process(oc);                              /* :1155 */
	if (!oc->chosen) {                                   /* :1157 */
		dump_header(oc);
		pr_warn("Out of memory and no killable processes...\n");
		if (!is_sysrq_oom(oc) && !is_memcg_oom(oc))
			panic("System is deadlocked on memory\n");   /* :1166 */
	}
	if (oc->chosen && oc->chosen != (void *)-1UL)        /* -1UL:已有 victim 在退出 */
		oom_kill_process(oc, !is_memcg_oom(oc) ? "Out of memory" :
				 "Memory cgroup out of memory");
	return !!oc->chosen;
```

- `oom_notify_list`:全局 OOM 时先让 `register_oom_notifier()` 用户(如 `drivers/virtio/virtio_balloon.c:1011`)释放内存,`freed > 0` 则让分配器重试。触发者自己已在退出时直接标记为 victim,不另杀他人。
- 缺 `__GFP_FS` 的分配不能做 IO,OOM killer 帮不上;memcg 路径例外,因为 `try_charge_memcg()` 已做完 memcg 回收,必须在此解决。
- `chosen == (void *)-1UL` 表示被"已有 victim"中止,返回 true 让调用方重试;全局 OOM 找不到任何候选时直接 `panic()`。

### 4.3 `mm/oom_kill.c:199(oom_badness)` 与 `:306(oom_evaluate_task)`

```c
long oom_badness(struct task_struct *p, unsigned long totalpages)
{
	long points, adj;

	if (oom_unkillable_task(p))                 /* :204 init 或 PF_KTHREAD */
		return LONG_MIN;
	p = find_lock_task_mm(p);                   /* :207 取仍有 ->mm 的线程并 task_lock */
	if (!p)
		return LONG_MIN;
	adj = (long)p->signal->oom_score_adj;       /* :216 */
	if (adj == OOM_SCORE_ADJ_MIN ||             /* -1000:显式 oom disable */
			mm_flags_test(MMF_OOM_SKIP, p->mm) || /* 已被 reaper 处理/正在释放 */
			in_vfork(p)) {                         /* vfork 子进程与父共享 mm */
		task_unlock(p);
		return LONG_MIN;
	}
	points = get_mm_rss_sum(p->mm) + get_mm_counter_sum(p->mm, MM_SWAPENTS) +
		mm_pgtables_bytes(p->mm) / PAGE_SIZE;   /* :228 RSS + swap + 页表,单位为页 */
	task_unlock(p);
	adj *= totalpages / 1000;                   /* :233 [-1000,1000] → [-totalpages,totalpages] */
	points += adj;                              /* :234 */
	return points;
}
```

```c
static int oom_evaluate_task(struct task_struct *task, void *arg)
{
	struct oom_control *oc = arg; long points;

	if (oom_unkillable_task(task))                                  /* :311 */
		goto next;
	if (!is_memcg_oom(oc) && !oom_cpuset_eligible(task, oc))       /* :315 */
		goto next;
	if (!is_sysrq_oom(oc) && tsk_is_oom_victim(task)) {            /* :324 */
		if (mm_flags_test(MMF_OOM_SKIP, task->signal->oom_mm))
			goto next;
		goto abort;
	}
	if (oom_task_origin(task)) {                                    /* :334 */
		points = LONG_MAX;
		goto select;
	}
	points = oom_badness(task, oc->totalpages);                     /* :339 */
	if (points == LONG_MIN || points < oc->chosen_points)
		goto next;
select:
	get_task_struct(task);               /* 原文先 put_task_struct(oc->chosen) */
	oc->chosen = task;                                              /* :347 */
	oc->chosen_points = points;                                     /* :348 */
next:
	return 0;
abort: /* 先 put_task_struct(oc->chosen) */
	oc->chosen = (void *)-1UL;                                      /* :354 */
	return 1;
}
```

- `find_lock_task_mm()`(`:134`):组长可能已放下 `->mm`,取一个仍持有 mm 的线程并 `task_lock`,顺带稳定 `oom_score_adj` 的读取。
- 缩放:`totalpages/1000` 把 ±1000 映射为 ±totalpages,即"占满全部内存"的当量;免疫由 `OOM_SCORE_ADJ_MIN` 单独判断。
- 平手时后遍历到的任务替换前者;`abort` 返回 1 让循环 `break`(`:374`),已有 victim 时不再选第二个。

### 4.4 `mm/oom_kill.c:1008(oom_kill_process)`、`:912(__oom_kill_process)`、`:751(mark_oom_victim)`

```c
static void __oom_kill_process(struct task_struct *victim, const char *message)
{
	p = find_lock_task_mm(victim);                       /* :918 */
	if (!p) {                    /* 所有线程都已放下 mm:打印 "already exiting" 后返回 */
		put_task_struct(victim);
		return;
	} else if (victim != p) { /* ... 换成持有 mm 的那个线程;mm = victim->mm ... */ }
	mmgrab(mm);                                          /* :932 */
	count_vm_event(OOM_KILL);                            /* :935 /proc/vmstat oom_kill */
	memcg_memory_event_mm(mm, MEMCG_OOM_KILL);           /* :936 memory.events oom_kill */
	do_send_sig_info(SIGKILL, SEND_SIG_PRIV, victim, PIDTYPE_TGID);   /* :943 */
	mark_oom_victim(victim);                             /* :944 */
	pr_err("%s: Killed process %d (%s) total-vm:%lukB, anon-rss:%lukB, ... oom_score_adj:%d\n", ...);
	task_unlock(victim);                                 /* :952 */
	for_each_process(p) {        /* rcu_read_lock() 下:杀掉共享同一 mm 的其他线程组(:963-985) */
		if (!process_shares_mm(p, mm) || same_thread_group(p, victim))
			continue;
		if (is_global_init(p)) {                         /* :969 init 钉住了 mm,不能 reaper */
			can_oom_reap = false;
			mm_flags_set(MMF_OOM_SKIP, mm);
		} else if (!(p->flags & PF_KTHREAD))             /* :981 kthread_use_mm 用户无须杀 */
			do_send_sig_info(SIGKILL, SEND_SIG_PRIV, p, PIDTYPE_TGID);
	}
	if (can_oom_reap)
		queue_oom_reaper(victim);                        /* :988 */
	/* ... mmdrop(mm); put_task_struct(victim); ... */
}
```

- `oom_kill_process()`(`:1008`):`task_will_free_mem(victim)`(`:1021`,见 3.4)为真则只标记入队返回;否则 `__ratelimit(&oom_rs)`(`:1030`)后 `dump_header()` + `dump_oom_victim()`;**先** `mem_cgroup_get_oom_group()`(`:1040`,校验 victim 仍是 `oom_domain` 后代,`mm/memcontrol.c:2022`)再 `__oom_kill_process()`(`:1042`);`oom_group` 非空时记 `MEMCG_OOM_GROUP_KILL` 并用 `oom_kill_memcg_member()`(`:998`)杀整组(`:1047-1053`)。
- 共享 mm 的其他线程组也收 SIGKILL 但不 `mark_oom_victim()`,拿不到 `ALLOC_OOM` 预留——避免某线程卡在 `mmap_lock` 上无法退出导致活锁:持锁线程自己分配时若有 pending fatal signal 就能用预留页(`:954-961` 注释)。
- `mark_oom_victim()`(`:751`):`WARN_ON(oom_killer_disabled)`(`:756`);`test_and_set_tsk_thread_flag(TIF_MEMDIE)` 保证幂等(`:758`);`cmpxchg(&tsk->signal->oom_mm, NULL, mm)` 成功则 `mmgrab()`(`:762-763`);`thaw_process(tsk)`(`:771`)——冻结的 victim 不解冻就退不出,会让 killer 活锁(`:765-770`);`atomic_inc(&oom_victims)`(`:772`)。`exit_oom_victim()`(`:781`)由 `exit_mm()`(`kernel/exit.c:558`)在 `mmput()` 后调用(`:593-594`),清 `TIF_MEMDIE`、递减 `oom_victims`。

### 4.5 `mm/oom_kill.c:686(queue_oom_reaper)`、`:656(wake_oom_reaper)`、`:513(__oom_reap_task_mm)`

```c
#define OOM_REAPER_DELAY (2*HZ)                                   /* :685 */
static void queue_oom_reaper(struct task_struct *tsk)
{
	if (mm_flags_test_and_set(MMF_OOM_REAP_QUEUED, tsk->signal->oom_mm))  /* :689 */
		return;
	get_task_struct(tsk);                                         /* :692 */
	timer_setup(&tsk->oom_reaper_timer, wake_oom_reaper, 0);      /* :693 */
	tsk->oom_reaper_timer.expires = jiffies + OOM_REAPER_DELAY;
	add_timer(&tsk->oom_reaper_timer);
}
```

```c
static bool __oom_reap_task_mm(struct mm_struct *mm)
{
	struct vm_area_struct *vma;
	bool ret = true;
	MA_STATE(mas, &mm->mm_mt, ULONG_MAX, ULONG_MAX);       /* :517 maple tree 游标置于末尾 */

	mm_flags_set(MMF_UNSTABLE, mm);                        /* :525 之后缺页不得再建 PTE */
	/* 从地址高端往低端扫,减少与正在退出的 victim 争抢页表锁 */
	mas_for_each_rev(&mas, vma, 0) {                       /* :533 */
		if (vma->vm_flags & (VM_HUGETLB|VM_PFNMAP))        /* :534 */
			continue;
		/* 匿名或非共享 VMA 的页可以无额外步骤直接丢弃 */
		if (vma_is_anonymous(vma) || !(vma->vm_flags & VM_SHARED)) {   /* :547 */
			if (zap_vma_for_reaping(vma))
				ret = false;                       /* -EBUSY:下次再试 */
		}
	}
	return ret;
}
```

- 2 秒延迟是折中:太长拖慢最坏情况,太短会抢在退出路径前释放 robust futex 列表等资源(`:677-683` 注释);`MMF_OOM_REAP_QUEUED` 保证同一 mm 只排一次队。
- `wake_oom_reaper()`(`:656`)是定时器回调:mm 已 `MMF_OOM_SKIP` 则 `put_task_struct` 返回(`:664-667`);否则在 `oom_reaper_lock` 下头插到 `oom_reaper_list`(`:669-672`)并 `wake_up(&oom_reaper_wait)`(`:674`)。`oom_reaper()`(`:634`)以 `wait_event_freezable` 取链表头(`:641-646`)后调 `oom_reap_task()`。
- `oom_reap_task()`(`:603`)从 `tsk->signal->oom_mm`(`:606`)取 mm,最多重试 `MAX_OOM_REAP_RETRIES` 次、每次 `schedule_timeout_idle(HZ/10)`(`:609-610`);仍失败则打印 `oom_reaper: unable to reap pid:%d` 并 `sched_show_task()` + `debug_show_all_locks()`(`:616-618`);收尾无条件置 `MMF_OOM_SKIP`(`:628`)并放掉排队引用(`:631`)。
- `oom_reap_task_mm()`(`:562`)用 `mmap_read_trylock()`,reaper 不能卡在 `mmap_lock` 上;`MMF_OOM_SKIP` 在读锁内检查(`:577`),与 `exit_mmap()` 的 `mmap_read_unlock(); mmap_write_lock()` 间隙(`mm/mmap.c:1316-1323`)串行化。

### 4.6 `mm/memcontrol.c:1970(mem_cgroup_oom)` 与 `:1937(mem_cgroup_out_of_memory)`

```c
static bool mem_cgroup_oom(struct mem_cgroup *memcg, gfp_t mask, int order)
{
	bool locked, ret;

	if (order > PAGE_ALLOC_COSTLY_ORDER)              /* :1974 高阶分配不触发 memcg OOM */
		return false;
	memcg_memory_event(memcg, MEMCG_OOM);             /* :1977 memory.events oom +1 */
	if (!memcg1_oom_prepare(memcg, &locked))          /* :1979 v1 oom_kill_disable=1 */
		return false;
	ret = mem_cgroup_out_of_memory(memcg, mask, order);   /* :1982 */
	memcg1_oom_finish(memcg, locked);                 /* :1984 */
	return ret;
}
```

- `mem_cgroup_out_of_memory()`(`:1937`):构造 `oc.memcg = memcg` 的 `oom_control`,`mutex_lock_killable(&oom_lock)`(`:1949`,charge 路径可以等,但被杀时必须能退出),拿到锁后再查 `mem_cgroup_margin()`(`:1952`,并发超限时第一个杀完,其余直接成功),然后 `out_of_memory(&oc)`(`:1959`)。
- `oom_kill_disable=1`(仅 v1):`memcg1_oom_prepare()`(`mm/memcontrol-v1.c:1432`)记下 `current->memcg_in_oom` 并返回 false,charge 得 -ENOMEM;缺页返回时 `mem_cgroup_oom_synchronize(true)`(`:1392`)在 `memcg_oom_waitq` 上等待。
- 回到 `try_charge_memcg()`:返回 true → `passed_oom = true; nr_retries = MAX_RECLAIM_RETRIES; goto retry`(`:2776-2780`);false → `nomem:`(`:2782`),非 `__GFP_NOFAIL|__GFP_HIGH` 则 `-ENOMEM`(`:2789`),否则 `force:` 强制超限 charge(`:2795-2798` 注释:失败比短暂超限更糟)。

## 5. 配置与开关

### 5.1 Kconfig

| Kconfig | 定义位置 | 对 OOM killer 的影响 |
| ------- | -------- | -------------------- |
| `CONFIG_MMU` | 各架构自定义,如 `arch/x86/Kconfig:359` | reaper(`mm/oom_kill.c:503-739`)与 `process_mrelease(2)`(`:1195`)在 `#ifdef CONFIG_MMU` 内;无 MMU 时 `queue_oom_reaper()` 为空(`:736`) |
| `CONFIG_SWAP` | `mm/Kconfig:12` | 决定 `MM_SWAPENTS`/`total_swap_pages` 是否有意义;无 swap 时 badness 只剩 RSS + 页表 |
| `CONFIG_MEMCG` | `init/Kconfig:1090` | 决定 `mem_cgroup_oom()` 是否存在;关闭后只有全局 OOM |
| `CONFIG_MEMCG_V1` | `init/Kconfig:1113`(默认 n) | v1 `oom_kill_disable`、`memcg1_oom_prepare()`、`task_struct->memcg_in_oom`(`include/linux/sched.h:1572`) |
| `CONFIG_PANIC_ON_OOPS` | `lib/Kconfig.debug:1053` | 仅决定 `panic_on_oops` 默认值(`kernel/panic.c:58`);与 `panic_on_oom` 是两个独立开关 |
| `CONFIG_SYSCTL` | `fs/proc/Kconfig:83` | 决定 `/proc/sys/vm/{panic_on_oom,oom_kill_allocating_task,oom_dump_tasks}` 是否注册(`mm/oom_kill.c:698-731`) |
| `CONFIG_NUMA` | 各架构,如 `arch/x86/Kconfig:1509` | 启用 `oom_cpuset_eligible()`(`mm/oom_kill.c:90`)与 cpuset/mempolicy 约束判定(`:263-301`);关闭时恒为 `CONSTRAINT_NONE` |
| `CONFIG_COMPACTION` | `mm/Kconfig:642` | 关闭时 `dump_header()` 额外打印 "COMPACTION is disabled!!!"(`:461`) |

### 5.2 运行期开关

| 开关 | 接口 | 代码位置 | 默认 | 说明 |
| ---- | ---- | -------- | ---- | ---- |
| `panic_on_oom` | `/proc/sys/vm/panic_on_oom` | `mm/oom_kill.c:700-708`;`check_panic_on_oom()` `:1059` | 0 | 0 杀进程;1 仅 `CONSTRAINT_NONE` 时 panic;2 任何约束(含 memcg)都 panic;sysrq 不 panic |
| `oom_kill_allocating_task` | `/proc/sys/vm/oom_kill_allocating_task` | `:709-715`;判定 `:1145-1152` | 0 | 1 时直接杀触发分配的任务(须有 `current->mm`、非 unkillable、cpuset 允许);memcg OOM 不生效 |
| `oom_dump_tasks` | `/proc/sys/vm/oom_dump_tasks` | `:716-722`;`dump_header()` `:473` | 1 | 杀进程前是否 `dump_tasks()` 列出全部候选任务的内存状态 |
| `oom_score_adj` / `oom_adj` / `oom_score`(只读) | `/proc/<pid>/oom_score_adj`、`oom_adj`(已废弃)、`oom_score` | `fs/proc/base.c:1258`、`:1199` → `:1106(__set_oom_adj)`;`:583(proc_oom_score)` | 0 | -1000 免疫、+1000 最优先;写入低于 `oom_score_adj_min` 需 `CAP_SYS_RESOURCE`(`fs/proc/base.c:1131-1132`);特权写把 `_min` 抬高(`:1156-1157`);`oom_score` 为 badness 缩放到 0-2000 的近似值 |
| `oom_kill` | `/proc/vmstat` | `mm/vmstat.c:1369`;`mm/oom_kill.c:935` | — | 全局与 memcg OOM 杀进程总次数 |
| `memory.max` | cgroup v2 | `mm/memcontrol.c:4920(memory_max_write)` | max | 调小可能立即触发 memcg OOM |
| `memory.oom.group` | cgroup v2 | `:5074(memory_oom_group_write)`;`mem_cgroup_get_oom_group()` `:1999` | 0 | 1 时 memcg OOM 杀整组 |
| `memory.events` | cgroup v2(只读) | `:4982(__memory_events_show)` | — | `oom`、`oom_kill`、`oom_group_kill` 计数 |
| `memory.oom_control` | cgroup v1 | `mm/memcontrol-v1.c:2346` | `oom_kill_disable=0` | `oom_kill_disable=1` 不杀进程,缺页返回处等待 |
| SysRq `f` | `echo f > /proc/sysrq-trigger` | `drivers/tty/sysrq.c:404` → `:385` | — | 手动触发全局 OOM,`order=-1`;需 `SYSRQ_ENABLE_SIGNAL` |
| `oom_killer_disable()` | 无 sysctl,内核内部 | `mm/oom_kill.c:813`;`kernel/power/process.c:149` | — | 挂起/休眠期间禁用 OOM killer;`thaw_processes()` `:190` 恢复 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    PA["mm/page_alloc.c<br/>__alloc_pages_slowpath"] -->|"__alloc_pages_may_oom"| OOM["mm/oom_kill.c<br/>out_of_memory"]
    MC["mm/memcontrol.c<br/>try_charge_memcg"] -->|"mem_cgroup_oom"| OOM
    VS["mm/vmscan.c<br/>try_to_free_pages /<br/>try_to_free_mem_cgroup_pages"] -.->|"回收失败"| PA
    PF["mm/memory.c<br/>handle_mm_fault"] -->|"VM_FAULT_OOM"| PFO["pagefault_out_of_memory"]
    OOM -->|"mark_oom_victim"| TS["TIF_MEMDIE / signal->oom_mm"]
    TS -->|"oom_reserves_allowed → ALLOC_OOM"| PA
    OOM -->|"queue_oom_reaper"| RP["oom_reaper kthread"]
    RP -->|"zap_vma_for_reaping"| MEM["mm/memory.c unmap/页表拆除"]
    RP -->|"MMF_UNSTABLE"| MMF["check_stable_address_space<br/>→ VM_FAULT_SIGBUS"]
    OOM -->|"mem_cgroup_get_oom_group"| MC
    OOM -->|"panic_on_oom"| PANIC["kernel/panic.c panic()"]
    EXIT["kernel/exit.c exit_mm"] -->|"exit_oom_victim"| OOM
    MM["mm/mmap.c exit_mmap"] -->|"MMF_OOM_SKIP"| OOM
    NB["virtio_balloon 等<br/>register_oom_notifier"] -->|"先释放页"| OOM
```

| 模块 / 文档 | 交互点 | 说明 |
| ----------- | ------ | ---- |
| 伙伴系统慢路径 [12-mm-buddy.md](./12-mm-buddy.md) | `__alloc_pages_slowpath()` → `__alloc_pages_may_oom()`;`ALLOC_OOM` 预留 | 重试耗尽后调 OOM;victim 经 `oom_reserves_allowed()` 以 `ALLOC_OOM` 水位分配(`mm/page_alloc.c:4611`、`:4642`) |
| 页面回收 [37-mm-reclaim.md](./37-mm-reclaim.md) | `try_to_free_pages()`/`try_to_free_mem_cgroup_pages()`、`should_reclaim_retry()` | 回收失败的下一步才是 OOM;memcg OOM 前已做 memcg 回收 |
| memcg [40-mm-memcg.md](./40-mm-memcg.md) | `memory.max`、`memory.oom.group`、`memory.events`、`memory.high` | `memory.max` 触发 OOM,`memory.high` 只节流;`oom_group` 整组杀死 |
| swap [38-mm-swap.md](./38-mm-swap.md) | `MM_SWAPENTS`、`total_swap_pages` | swap 占用计入 badness;无 swap 时匿名页无处换出,OOM 更易发生 |
| 缺页处理 [34-mm-page-fault.md](./34-mm-page-fault.md) | `handle_mm_fault()` → `pagefault_out_of_memory()`;`check_stable_address_space()`(`mm/memory.c:5514`、`:5850`) | `MMF_UNSTABLE` 后缺页返回 `VM_FAULT_SIGBUS`;memcg OOM 状态在缺页收尾处清理 |
| 虚拟内存 [14-mm-virtual-memory.md](./14-mm-virtual-memory.md) | `exit_mmap()` 置 `MMF_OOM_SKIP`;`process_mrelease(2)` | reaper 与 `exit_mmap()` 经 `MMF_OOM_SKIP` 和 `mmap_lock` 协调 |
| 页表 / rmap [11-mm-page-table.md](./11-mm-page-table.md)、[36-mm-rmap.md](./36-mm-rmap.md) | `zap_vma_for_reaping()` → `__zap_vma_range()`(`mm/memory.c:2226`) | 拆 PTE、刷 TLB;匿名页 mapcount 归零后释放(推测);`pgtables_bytes` 计入 badness |
| 进程管理 / 信号 [04-process.md](../process/04-process.md)、[06-task-struct.md](../process/06-task-struct.md) | `do_exit()` → `exit_mm()` → `exit_oom_victim()`;`do_send_sig_info(SIGKILL, SEND_SIG_PRIV, …)`;`free_signal_struct()` 放 `oom_mm` | victim 退出路径与 killer 状态回收;fatal signal 让持 `mmap_lock` 的线程能用预留页 |
| 跟踪 | `include/trace/events/oom.h`:`mark_victim`(`:76`)、`wake_reaper`(`:118`)、`start/finish/skip_task_reaping`(`:134/:150/:166`) | tracepoints 观察选择与 reaper 进度 |
| 电源管理 / 驱动 | `freeze_processes()` → `oom_killer_disable()`;`register_oom_notifier()`(`drivers/virtio/virtio_balloon.c:1011`) | 冻结期间关闭 OOM killer;balloon 等先归还内存,`freed > 0` 则不杀进程 |

## 7. 参考资料

- `Documentation/mm/oom.rst`(v7.3.9 中仅有标题)、`Documentation/mm/page_allocation.rst`、`Documentation/mm/page_reclaim.rst`。
- `Documentation/admin-guide/sysctl/vm.rst` — `oom_dump_tasks`(`:780`)、`oom_kill_allocating_task`(`:802`)、`panic_on_oom`(`:897`,含 1/2 的区别)。
- `Documentation/filesystems/proc.rst` — 3.1 `oom_adj`/`oom_score_adj`(`:1756`)、3.2 `oom_score`(`:1805`)。
- `Documentation/admin-guide/cgroup-v2.rst` — `memory.max`(`:1403`)、`memory.oom.group`(`:1477`)、`memory.events`(`:1495`)、`memory.events.local`。
- `Documentation/admin-guide/cgroup-v1/memory.rst` — `memory.oom_control` 的 `oom_kill_disable`(`:786`)与 `oom_kill` 计数(`:790`)。
- `Documentation/admin-guide/sysrq.rst` — `f` 键(`:109`)。
- 本目录:[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md)、[11-mm-page-table.md](./11-mm-page-table.md)、[34-mm-page-fault.md](./34-mm-page-fault.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[38-mm-swap.md](./38-mm-swap.md)、[40-mm-memcg.md](./40-mm-memcg.md)、[48-mm-gup.md](./48-mm-gup.md)(`MMF_UNSTABLE` 对 GUP 的影响)
- 进程目录:[04-process.md](../process/04-process.md)、[06-task-struct.md](../process/06-task-struct.md)
