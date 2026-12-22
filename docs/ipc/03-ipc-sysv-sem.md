# 03 System V 信号量:semget/semop/semtimedop/semctl 与 SEM_UNDO

> **对应源码**:`ipc/sem.c`、`include/linux/sem.h`、`include/uapi/linux/sem.h`、`ipc/util.c`、`kernel/exit.c`
> **内核版本**:v7.3.9

## 1. 概述

System V 信号量(System V semaphore,下文简称 SysV 信号量)是内核提供的**计数信号量集合(semaphore set)**:一次 `semget(2)` 创建的是含 `nsems` 个信号量的数组(`struct sem_array`),一次 `semop(2)`/`semtimedop(2)` 可以**原子地**对集合中多个信号量做增减或"等待为零(wait-for-zero,`sem_op == 0`)"操作,并可用 `SEM_UNDO` 标记让进程退出时由内核自动反向调整。它解决的是多进程间的同步与资源计数问题(只传"状态"不传数据),与 SysV 消息队列、共享内存并称 `sysvipc` 三件套。

在内核中它属于 `ipc/` 子系统:系统调用入口是 `ipc/sem.c:624`(`semget`)、`ipc/sem.c:2296`(`semop`)、`ipc/sem.c:2268`(`semtimedop`)、`ipc/sem.c:1705`(`semctl`),都收敛到 `ksys_semget`/`ksys_semtimedop`/`ksys_semctl` 这几个可被 `ipc(2)` 多路复用器复用的内部函数;对象的查找、权限检查、id 分配复用 01 篇的通用层(`ipcget`/`ipc_addid`/`ipc_obtain_object_check`),命名空间与 sysctl 归 06 篇;进程退出时的 undo(撤销)回滚由 `kernel/exit.c:979` 在 `do_exit` 中调用 `exit_sem()` 完成。

`ipc/sem.c` 只有 2484 行,却是 IPC 中算法最密集的文件:它要同时满足**多信号量操作的原子性**、**等待者的 FIFO 顺序**、**IPC_RMID 与睡眠者竞争下的内存安全**和 **SMP 可扩展性**。为此它设计了"每个信号量一把自旋锁 + 整个集合一把全局锁 + complex mode(复杂模式)滞后切换"的锁模型,以及"两级等待队列 + 由唤醒者完成全部工作 + 锁外批量唤醒"的排队算法 —— 这两部分是本篇的重点(§3.2、§3.4)。

本文结构:§2 讲 `sem_array`/`sem`/`sem_queue`/`sem_undo` 等结构;§3 按创建销毁、锁模型、semop 主流程、排队与唤醒算法、semctl、SEM_UNDO 生命周期、错误码语义展开,并给出与旧版本的差异;§4 逐段走读 15 个关键函数;§5 列出 Kconfig/sysctl/proc;§6 讲与其他模块的交互并给出本系列索引。

## 2. 关键数据结构

### 2.1 内核对象:`struct sem_array` 与 `struct sem`

| 结构 / 字段 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct sem_array` / `sem_ctime` | 一个信号量集合(字段布局经 `__randomize_layout` 随机化)/ 创建与最后一次 `semctl`(IPC_SET、SETVAL、SETALL)时间 | `ipc/sem.c:114(sem_array)`、`ipc/sem.c:116(sem_ctime)` |
| `sem_perm` | 通用权限头 `struct kern_ipc_perm`:`lock`(集合的**全局自旋锁**)、`deleted`、`id`、`key`、`uid/gid/cuid/cgid/mode`、`seq`、`security`、`khtnode`、`rcu`、`refcount` | `ipc/sem.c:115(sem_perm)`、`include/linux/ipc.h:12(kern_ipc_perm)` |
| `pending_alter` | **集合级** alter 队列:多 sop(单个 `struct sembuf` 操作)的 alter 操作;`complex_count > 0` 时后来的单 sop alter 操作也挂在这里 | `ipc/sem.c:117(pending_alter)` |
| `pending_const` | 集合级 const 队列:**只**挂多 sop 的 wait-for-zero 操作 | `ipc/sem.c:119(pending_const)` |
| `list_id` | 挂在本集合上的全部 `struct sem_undo`(每个进程/CLONE_SYSVSEM 线程组一个) | `ipc/sem.c:121(list_id)` |
| `sem_nsems` | 集合内信号量个数 | `ipc/sem.c:122(sem_nsems)` |
| `complex_count` | 已入队(睡眠中)的**多 sop** 操作数,alter 与 const 都算;由全局锁保护 | `ipc/sem.c:123(complex_count)` |
| `use_global_lock` | `> 0`:必须使用全局锁(复杂模式);同时是滞后(hysteresis)计数器 | `ipc/sem.c:124(use_global_lock)` |
| `sems[]` / `struct sem` | 柔性数组(`ipc/sem.c:126(sems)`),每个元素 `struct sem` 按 `____cacheline_aligned_in_smp` 对齐 | `ipc/sem.c:95(sem)` |
| `semval` | 当前值,合法范围 `[0, SEMVMX]` | `ipc/sem.c:96(semval)` |
| `sempid` | 最后修改它的进程的 `struct pid`(semop、SETVAL/SETALL、`exit_sem` 的 undo 调整) | `ipc/sem.c:104(sempid)` |
| `lock` | 细粒度自旋锁,保护本信号量的全部字段 | `ipc/sem.c:105(lock)` |
| `pending_alter` / `pending_const` | **单信号量级**队列,只挂 `nsops == 1` 的操作 | `ipc/sem.c:106(pending_alter)`、`ipc/sem.c:108(pending_const)` |
| `sem_otime` | `sem_otime` 的按信号量副本,避免所有 CPU 都写同一条缓存行 | `ipc/sem.c:110(sem_otime)` |

```text
struct sem_array (sma)                                            ipc/sem.c:114
├─ sem_perm : struct kern_ipc_perm { lock(全局锁), deleted, id, key, uid/gid/mode, seq, refcount, rcu }
├─ sem_ctime
├─ pending_alter ──► [q nsops=2 alter] ──► [q nsops=1 alter] ──► ...   ◄─ complex_count>0 时单 sop alter 也挂这里
├─ pending_const ──► [q nsops=2 const] ──► ...                        ◄─ 只挂多 sop 的 wait-for-zero
├─ list_id ────────► un_A(semadj[nsems]) ──► un_B ──► ...              ◄─ 挂在本集合上的 sem_undo
├─ sem_nsems, complex_count, use_global_lock
└─ sems[0 .. sem_nsems-1] : struct sem(缓存行对齐)                   ipc/sem.c:95
   ├─ semval, sempid, sem_otime, lock(细粒度锁)
   ├─ pending_alter ──► [q nsops=1 sem_op<0] ──► ...                   ◄─ 单 sop 的 alter(只可能是减法)
   └─ pending_const ──► [q nsops=1 sem_op=0] ──► ...                   ◄─ 单 sop 的 wait-for-zero

struct sem_queue(栈上,ipc/sem.c:130)  ◄── list 挂进上面四条链表之一
├─ sleeper = current,status = -EINTR(初值)     ◄── 唤醒者写 status,睡眠者只读
├─ sops / nsops / blocking(阻塞在哪个 sop)/ pid
├─ undo(sem_undo 或 NULL)/ alter / dupsop
```

四条队列的分工是理解本文件的关键:**单 sop 操作**进 `sems[i].pending_*`,只需该信号量的锁;**多 sop 操作**进 `sma->pending_*`,需要整把全局锁;两者靠 `complex_count`/`use_global_lock` 与 `merge_queues`/`unmerge_queues` 协调(§3.2)。

### 2.2 等待节点:`struct sem_queue`(`ipc/sem.c:130(sem_queue)`)

| 字段 | 含义 |
| ---- | ---- |
| `list`(`:131`) | 挂入 `pending_alter`/`pending_const` 之一的链表节点 |
| `sleeper`(`:132`) | 睡眠的 `task_struct`;唤醒者 `get_task_struct` 后交给 `wake_q` |
| `undo`(`:133`) | 本次操作使用的 `sem_undo`,无 `SEM_UNDO` 时为 NULL |
| `pid`(`:134`) | 请求进程的 tgid,成功时写入 `sempid` |
| `status`(`:135`) | 完成结果:0 / `-ERANGE` / `-EIDRM` 由唤醒者用 `smp_store_release` 写入;`-EINTR` 是睡眠前初值 |
| `sops`(`:136`)、`nsops`(`:138`)、`blocking`(`:137`) | 用户传入的操作数组(内核副本)与个数;第一次无法执行的 `sembuf`(`check_qop` 用它统计 semncnt/semzcnt)|
| `alter`(`:139`) | 是否修改 semval(任一 `sem_op != 0`);决定权限用 `S_IWUGO` 还是 `S_IRUGO` |
| `dupsop`(`:140`) | 多个 alter sop 命中同一 `sem_num`(按 `% BITS_PER_LONG` 的位图近似判断),走 `perform_atomic_semop_slow` |

`struct sem_queue queue` 是 `__do_semtimedop` 的栈变量(`ipc/sem.c:1993`),因此睡眠者与唤醒者通过它通信:唤醒者在持锁状态下把它**出队**并写 `status`,睡眠者醒来后可能再也不碰 `sma`(集合可能已被 `freeary` 释放),只读自己的 `status`。

### 2.3 undo(撤销)结构

| 结构 / 字段 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct sem_undo` | "某进程(或 CLONE_SYSVSEM 线程组)在某集合上"的调整量记录 | `ipc/sem.c:146(sem_undo)` |
| `list_proc`(`:147`)、`list_id`(`:152`) | 分别挂入 `sem_undo_list.list_proc`(RCU 保护,写需 `ulp->lock`)与 `sem_array.list_id`(集合全局锁保护)| |
| `rcu`(`:150`)、`ulp`(`:151`)、`semid`(`:154`) | 释放用 RCU 头;回指所属 `sem_undo_list`;所属集合 id,`freeary` 把它置 `-1` 表示"已作废,但对象可能仍被 RCU 读者引用" | |
| `semadj[]`(`:155`) | 每个信号量一个 `short`:进程退出时应加回的值;合法范围 `[-SEMAEM-1, SEMAEM]` | |
| `struct sem_undo_list` | 一个任务(或一组 CLONE_SYSVSEM 任务)的 undo 链表头 | `ipc/sem.c:162(sem_undo_list)` |
| `refcnt`(`:163`)、`lock`(`:164`)、`list_proc`(`:165`) | 共享计数;保护链表写;链表 | |
| `task_struct->sysvsem` | `struct sysv_sem { struct sem_undo_list *undo_list; }`,懒分配 | `include/linux/sched.h:1197(sysvsem)`、`include/linux/sem_types.h:7(sysv_sem)` |

### 2.4 用户态接口:`struct sembuf`、`semid_ds`、`seminfo` 与命令字

| 符号 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct sembuf` | `sem_num`(集合内下标)、`sem_op`(`>0` 加、`<0` 减、`0` 等待为零)、`sem_flg`(`IPC_NOWAIT`/`SEM_UNDO`) | `include/uapi/linux/sem.h:40(sembuf)`、`include/uapi/linux/ipc.h:27(IPC_NOWAIT)` |
| `SEM_UNDO` | 唯一的 semop 标志;进程退出时按 `semadj` 反向调整 | `include/uapi/linux/sem.h:8(SEM_UNDO)` |
| `GETPID`/`GETVAL`/`GETALL`/`GETNCNT`/`GETZCNT`/`SETVAL`/`SETALL` | 11–17:读 pid / 读值 / 读全部 / 数等待增大者 / 数等待为零者 / 设值 / 设全部 | `include/uapi/linux/sem.h:11(GETPID)`、`include/uapi/linux/sem.h:14(GETNCNT)` |
| `SEM_STAT`/`SEM_INFO`/`SEM_STAT_ANY` | 18–20,Linux 扩展:按索引枚举集合、取 `seminfo`、跨权限统计 | `include/uapi/linux/sem.h:20(SEM_STAT_ANY)` |
| `IPC_STAT`/`IPC_SET`/`IPC_RMID`/`IPC_INFO`、`IPC_64`/`IPC_OLD` | 通用命令与结构版本号 | `include/uapi/linux/ipc.h:39`、`include/uapi/linux/ipc.h:50` |
| `union semun` | `semctl` 第四参数的联合:`val`/`buf`/`array`/`__buf` | `include/uapi/linux/sem.h:47(semun)` |
| `struct seminfo` | `IPC_INFO`/`SEM_INFO` 的输出;`SEM_INFO` 时 `semusz` = 集合数、`semaem` = `ns->used_sems`(字段被挪用) | `include/uapi/linux/sem.h:55(seminfo)`、`ipc/sem.c:1308(semctl_info)` |
| `struct semid_ds` | 旧版结构;`sem_base`/`sem_pending`/`sem_pending_last`/`undo` 四个指针字段已**从不填充**(`copy_semid_to_user` 先 `memset` 为 0) | `include/uapi/linux/sem.h:25(semid_ds)`、`ipc/sem.c:1195(copy_semid_to_user)` |
| `struct semid64_ds` | `IPC_64` 使用的结构:64 位时间字段(32 位平台拆成 `_high`) | `include/uapi/asm-generic/sembuf.h:29(semid64_ds)` |
| `SEMMNI 32000`、`SEMMSL 32000`、`SEMMNS = SEMMNI*SEMMSL`、`SEMOPM 500` | 默认上限:集合数 / 每集合信号量数 / 全系统信号量总数 / 每次 semop 的操作数 | `include/uapi/linux/sem.h:80(SEMMNI)`、`include/uapi/linux/sem.h:81(SEMMSL)`、`include/uapi/linux/sem.h:83(SEMOPM)` |
| `SEMVMX 32767`、`SEMAEM = SEMVMX` | semval 上限;`semadj` 绝对值上限(`short` 恰好装得下);`SEMUME`/`SEMMNU`/`SEMMAP`/`SEMUSZ` 为历史遗留,内核不再使用(`include/uapi/linux/sem.h:88`),仅填充 `seminfo` | `include/uapi/linux/sem.h:84(SEMVMX)`、`include/uapi/linux/sem.h:85(SEMAEM)` |

任务清单里提到的 `SEM_PENDING` 在 7.3.9 的 `include/` 与 `ipc/` 下都不存在(`rg` 无匹配),本篇不涉及。

### 2.5 命名空间级限制与内部常量

| 符号 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `ns->sem_ctls[4]` | `kernel.sem` 的四个值;`sc_semmsl`/`sc_semmns`/`sc_semopm`/`sc_semmni` 是下标别名 | `include/linux/ipc_namespace.h:34(sem_ctls)`、`ipc/sem.c:244(sc_semmsl)` |
| `ns->used_sems` | 本命名空间已分配的信号量总数(`newary` 加、`freeary` 减) | `include/linux/ipc_namespace.h:35(used_sems)` |
| `sem_ids(ns)` | `ns->ids[IPC_SEM_IDS]`,通用的 idr + key 哈希表 | `ipc/sem.c:169(sem_ids)` |
| `SEMMSL_FAST 256`、`SEMOPM_FAST 64` | GETALL/SETALL 与 semop 的栈上缓冲阈值,超过则 `kvmalloc` | `ipc/sem.c:177(SEMMSL_FAST)`、`ipc/sem.c:178(SEMOPM_FAST)` |
| `USE_GLOBAL_LOCK_HYSTERESIS 10`、`SEM_GLOBAL_LOCK (-1)` | 复杂模式退出前的滞后次数;`sem_lock` 的返回值之一,表示"持有的是 `sem_perm.lock`",否则返回信号量下标 | `ipc/sem.c:185(USE_GLOBAL_LOCK_HYSTERESIS)`、`ipc/sem.c:381(SEM_GLOBAL_LOCK)` |

## 3. 核心流程

### 3.1 创建与销毁

```text
semget(key, nsems, semflg)                                        ipc/sem.c:624
└─ ksys_semget():ns = current->nsproxy->ipc_ns;0 ≤ nsems ≤ sc_semmsl 否则 -EINVAL     :602 / :614
   └─ ipcget(ns, &sem_ids(ns), &sem_ops{getnew=newary, associate=security_sem_associate,
                                        more_checks=sem_more_checks}, &sem_params)       ipc/util.c:670(ipcget)
      ├─ key == IPC_PRIVATE → ipcget_new():down_write(rwsem) → newary()               ipc/util.c:339
      └─ 否则 ipcget_public():down_write(rwsem) → ipc_findkey()                        ipc/util.c:397
         ├─ 已存在:IPC_CREAT|IPC_EXCL → -EEXIST;否则 sem_more_checks()(nsems ≤ sem_nsems,:591)
         │           → ipc_check_perms()(associate + ipcperms)
         └─ 不存在:IPC_CREAT → newary();否则 -ENOENT
newary():nsems == 0 → -EINVAL;used_sems + nsems > sc_semmns → -ENOSPC;sem_alloc();security_sem_alloc();
          初始化每个 sems[i] 的两条队列与 lock;use_global_lock = 10;
          ipc_addid(.., sc_semmni)(成功时对象已加锁且处于 rcu_read_lock);
          used_sems += nsems;sem_unlock(sma, -1);rcu_read_unlock()                         :531

semctl(semid, _, IPC_RMID)                                        ipc/sem.c:1705
└─ ksys_semctl() → semctl_down():down_write(rwsem) → ipcctl_obtain_check()(属主或 CAP_SYS_ADMIN)
   └─ sem_lock(sma, NULL, -1) → freeary()                                            :1601 → :1143
      ├─ 清 sma->list_id 上每个 sem_undo:semid = -1、list_del_rcu(&list_proc)、kvfree_rcu
      ├─ 集合级两条队列 + 每个 sem 的两条队列:unlink_queue() + wake_up_sem_queue_prepare(q, -EIDRM)
      ├─ sem_rmid() → ipc_rmid():idr_remove、key 哈希删除、deleted = true                 :505 / ipc/util.c:497
      ├─ sem_unlock(sma, -1);rcu_read_unlock();wake_up_q()(锁外唤醒)
      └─ used_sems -= nsems;ipc_rcu_putref(sem_rcu_free)(引用归零 → call_rcu → kvfree)
命名空间销毁:sem_exit_ns() → free_ipcs() 对每个集合调用 freeary()                       :260 / ipc/util.c:127
初始化:sem_init() → sem_init_ns(&init_ipc_ns) + ipc_init_proc_interface("sysvipc/sem")  :268 / :249
```

`sem_alloc`(`ipc/sem.c:510(sem_alloc)`)先检查 `nsems` 的整型溢出(`ipc/sem.c:514`),再用 `kvzalloc_flex`(`ipc/sem.c:517`)分配:`struct sem` 按缓存行对齐,默认上限 32000 个信号量意味着一个集合可接近 2 MB,小集合走 kmalloc、大集合自动落到 vmalloc。释放统一经 `sem_rcu_free`(`ipc/sem.c:323(sem_rcu_free)`):`security_sem_free` 后 `kvfree`,由 `call_rcu` 触发,保证持 `rcu_read_lock` 的查找者不会踩到已释放内存。

### 3.2 锁模型:一个集合内"多对象操作"如何加锁

一次 semop 最多涉及 `SEMOPM` 个信号量,但它们**都在同一个 `sem_array` 里**;内核从不同时持有两个集合的锁,所谓"多对象"指的是"一个集合内的多个 `struct sem`"。锁分四层,只能由外向内嵌套:

| 层 | 锁 | 保护对象 | 典型持有者 |
| -- | -- | -------- | ---------- |
| 1 | `sem_ids(ns).rwsem`(rwsem) | idr、key 哈希表;集合的创建与销毁 | 写:`ipcget_new`/`ipcget_public`、`semctl_down`(IPC_SET/IPC_RMID)、`free_ipcs`;读:`semctl_info`、`/proc/sysvipc/sem` 遍历 |
| 2 | `sma->sem_perm.lock`(spinlock,"全局锁",`ipc_lock_object`) | `complex_count`、`use_global_lock` 的写、`sma->pending_alter/const`、`sma->list_id`;持有时也覆盖所有 `sems[i].*` | 多 sop 操作;全部 semctl 路径;`freeary`;`exit_sem`;`find_alloc_undo` 第 3 步;处于复杂模式的单 sop 操作 |
| 3 | `sma->sems[i].lock`(spinlock) | `sems[i].semval/sempid/sem_otime/pending_alter/pending_const` | 简单模式下的单 sop 操作;`complexmode_enter` 瞬时持有 |
| 4 | `ulp->lock`(spinlock) | `sem_undo_list.list_proc` 的写(读侧用 RCU) | `find_alloc_undo`、`exit_sem`、`freeary`、`lookup_undo` |

层 4 只在层 2 之内或完全不持层 2 时短暂获取(`freeary` 在 `ipc/sem.c:1155`、`exit_sem` 在 `ipc/sem.c:2408`、`find_alloc_undo` 在加锁之后),从不反向嵌套。此外还有 **RCU + 引用计数**:从 `sem_obtain_object_check` 到 `sem_unlock` 全程 `rcu_read_lock`;中途要做可能睡眠的分配时先 `ipc_rcu_getref`(`ipc/util.c:528(ipc_rcu_getref)`)钉住对象、放掉 RCU,回来后 `sem_lock_and_putref`(`ipc/sem.c:499(sem_lock_and_putref)`)先加锁再放引用。`ipc_rmid` 在持锁状态下置 `deleted = true`(`ipc/util.c:504`),因此任何路径在 `sem_lock` 之后用 `ipc_valid_object()`(`ipc/util.h:237(ipc_valid_object)`)即可判断是否已被 RMID。

`sem_lock(sma, sops, nsops)` 的决策(`ipc/sem.c:389(sem_lock)`):

| 条件 | 加锁动作 | 返回的 `locknum` | 副作用 |
| ---- | -------- | --------------- | ------ |
| `nsops != 1`(含 `sem_lock(sma, NULL, -1)` 惯用法) | `sem_perm.lock` | `SEM_GLOBAL_LOCK` | `complexmode_enter()` |
| `nsops == 1`,`READ_ONCE(use_global_lock) == 0` 且拿到 `sem->lock` 后 `smp_load_acquire` 复查仍为 0 | `sems[idx].lock` | `sops->sem_num` | 无(快路径) |
| `nsops == 1`,快检查失败或复查失败,拿到 `sem_perm.lock` 后发现 `use_global_lock == 0`(等锁期间复杂模式已结束) | 先 `sems[idx].lock`,再放 `sem_perm.lock` | `sops->sem_num` | 无 |
| 同上,但 `use_global_lock != 0` | `sem_perm.lock` | `SEM_GLOBAL_LOCK` | 不再 `complexmode_enter`(置位者已做) |

第三行看起来多余,实际上维持了一条不变量:**返回 `SEM_GLOBAL_LOCK` 时 `use_global_lock` 必然 `> 0`**,这样 `sem_unlock` 里的 `complexmode_tryleave` 永远不会在 0 上自减。`ipc_valid_object` 在只持 `sem->lock` 时也是可靠的:`freeary` 必须先 `sem_lock(sma, NULL, -1)` → `complexmode_enter` 对每把 `sem->lock` 做 lock/unlock,它会在我们的快路径结束后才能推进到 `sem_rmid`;反过来若 `freeary` 已完成,我们拿到的 `use_global_lock` 非 0 或 `deleted` 已为真(函数 `ipc/sem.c:2074` 起的注释专门解释了这一点)。

**复杂模式(complex mode)** 是指"集合内有复杂操作正在执行或睡眠,所有操作都改用全局锁"的状态,由 `use_global_lock` 计数表达:

```mermaid
stateDiagram-v2
    direction LR
    Simple : 简单模式 use_global_lock 为 0,单 sop 只拿 sem->lock
    Complex : 复杂模式 use_global_lock 大于 0,所有操作都拿 sem_perm.lock
    Simple --> Complex : sem_lock(nsops 不为 1) 调 complexmode_enter 置 10,并对每把 sem->lock 做 lock/unlock
    Complex --> Complex : 每次 complexmode_enter 重置为 10,complex_count 大于 0 时 tryleave 不递减
    Complex --> Simple : sem_unlock(SEM_GLOBAL_LOCK) 且 complex_count 为 0,10→9→…→1→smp_store_release(0)
```

- `complexmode_enter`(`ipc/sem.c:336(complexmode_enter)`)在已处于复杂模式时只把计数重置为 10;否则置 10 后**对每把 `sem->lock` 做一次 lock/unlock**。这把 `sem->lock` 当作屏障用:快路径上的简单操作要么已通过 `smp_load_acquire` 看到旧值 0(此时它持有 `sem->lock`,enter 会等它放锁),要么在拿锁后复查看到 10 而退回慢路径去抢 `sem_perm.lock`(被 enter 的调用者持有)。于是 enter 返回后,没有任何简单操作持有或将获得 `sem->lock`。
- `complexmode_tryleave`(`ipc/sem.c:363(complexmode_tryleave)`):`complex_count != 0`(还有多 sop 操作在睡眠,它们挂在集合级队列里)时什么都不做;否则每次全局锁释放把计数减 1,减到 1 时用 `smp_store_release` 写 0(SEM_BARRIER_1,与快路径的 `smp_load_acquire` 配对)。也就是说最后一次复杂操作之后,还要再经过最多 10 次全局锁获取/释放才回到细粒度模式 —— 注释称之为"滞后":模式切换本身要扫一遍所有 `sem->lock`,太频繁反而不划算。`newary` 把新集合的计数初始化为 10,所以新集合的前几次操作都在全局锁下进行。
- 读写 `use_global_lock` 全部经 `READ_ONCE`/`WRITE_ONCE`(配对处除外),防止编译器或 CPU 短暂写出 0。

**两级队列的合并与拆分**:

- 第一个需要睡眠的多 sop 操作在 `complex_count == 0` 时调用 `merge_queues`(`ipc/sem.c:313(merge_queues)`),用 `list_splice_init` 把所有 `sems[i].pending_alter` 按下标顺序拼到 `sma->pending_alter` 尾部,然后 `complex_count++`(`ipc/sem.c:2145`–`2153`)。此后集合级队列里既有复杂操作也有简单操作,`update_queue(sma, -1)` 在一条链表上按 FIFO 扫描;const 队列不动,因为单 sop 的 wait-for-zero 本来就按信号量分桶处理。
- `sem_unlock(sma, SEM_GLOBAL_LOCK)` 先调 `unmerge_queues`(`ipc/sem.c:283(unmerge_queues)`):若 `complex_count == 0`,把 `sma->pending_alter` 里剩余的(此时全是单 sop)操作按 `q->sops[0].sem_num` 放回各自信号量的 `pending_alter`,再 `complexmode_tryleave`、放锁。
- `complex_count` 只统计多 sop 操作(`unlink_queue` 仅在 `q->nsops > 1` 时递减,`ipc/sem.c:799(unlink_queue)`),所以"`complex_count > 0` ⇒ `use_global_lock > 0` ⇒ 没有任何简单操作在快路径上 ⇒ 集合级队列为空或正被全局锁持有者操作"成立。这解释了 `do_smart_update` 为什么在只持 `sem->lock` 时可以安全地读 `list_empty(&sma->pending_alter)` 并走"按信号量扫描"分支。

文件头 `ipc/sem.c:188(Locking)` 的注释列出了每类数据由哪把锁保护,并定义了三个内存序例外:SEM_BARRIER_1(`use_global_lock` 的 release/acquire 对)、SEM_BARRIER_2(`queue.status`:唤醒者 `smp_store_release`,睡眠者无锁快路径 `READ_ONCE` + `smp_acquire__after_ctrl_dep()`)、以及 `current->state`(在持锁时设成 `TASK_INTERRUPTIBLE`,唤醒走 `wake_q`,不需要额外屏障)。注释里的 `sem_undo.id_next` 字段名已过时(现为 `sem_undo.semid`)。

### 3.3 semop 主流程:快路径与慢路径

```mermaid
flowchart TD
    A["semop()/semtimedop() → do_semtimedop()<br/>nsops 上限、copy_from_user(≤ SEMOPM_FAST 用栈)"] --> B["__do_semtimedop():校验、timeout 换算为绝对 ktime、<br/>扫描 sops 得 alter / undos / dupsop / max"]
    B --> C{"有 SEM_UNDO?"}
    C -- 是 --> D["find_alloc_undo():查找或懒分配 sem_undo<br/>(成功时已处于 rcu_read_lock)"]
    C -- 否 --> E["rcu_read_lock()"]
    D --> F["sem_obtain_object_check() → EFBIG 检查 →<br/>ipcperms(alter ? S_IWUGO : S_IRUGO) → security_sem_semop()"]
    E --> F
    F --> G["sem_lock(sma, sops, nsops)<br/>ipc_valid_object() / un->semid == -1 检查 → EIDRM"]
    G --> H["perform_atomic_semop()"]
    H -- "返回 0" --> I["快路径:alter → do_smart_update(),否则 set_semotime()<br/>sem_unlock → rcu_read_unlock → wake_up_q()"]
    H -- "返回 < 0" --> J["错误路径:-EAGAIN(IPC_NOWAIT)/ -ERANGE<br/>→ out_unlock"]
    H -- "返回 1" --> K["入队:nsops==1 → sems[idx].pending_*(complex_count>0 的 alter → sma->pending_alter)<br/>nsops>1 → merge_queues() → sma->pending_* → complex_count++"]
    K --> L["循环:status = -EINTR;set_current_state(TASK_INTERRUPTIBLE);<br/>sem_unlock;rcu_read_unlock;schedule_hrtimeout_range()"]
    L --> M{"READ_ONCE(status) != -EINTR?"}
    M -- 是 --> N["无锁返回:smp_acquire__after_ctrl_dep()<br/>status 即 0 / -ERANGE / -EIDRM"]
    M -- 否 --> O["sem_lock;ipc_valid_object;锁下再读 status"]
    O -- "!= -EINTR" --> P["out_unlock:唤醒者已 unlink_queue,直接返回 status"]
    O -- "-EINTR" --> Q{"timed_out?"}
    Q -- 是 --> R["error = -EAGAIN"]
    Q -- 否 --> S{"signal_pending()?"}
    S -- "否(伪唤醒)" --> L
    S -- 是 --> T["error = -EINTR"]
    R --> U["unlink_queue → sem_unlock → rcu_read_unlock"]
    T --> U
```

入口分层:`do_semtimedop`(`ipc/sem.c:2222(do_semtimedop)`)检查 `nsops > sc_semopm → -E2BIG`、`nsops < 1 → -EINVAL`,把用户数组拷到栈上 `fast_sops[SEMOPM_FAST]`(`ipc/sem.c:2237` 起改为 `kvmalloc_objs`),再调 `__do_semtimedop`;`ksys_semtimedop`(`ipc/sem.c:2256(ksys_semtimedop)`)只多一步 `get_timespec64`;`semop(2)` 等价于 `timeout == NULL` 的 `semtimedop`;`semtimedop_time32`(`CONFIG_COMPAT_32BIT_TIME`,`ipc/sem.c:2274`)用 `old_timespec32`。超时在 `__do_semtimedop` 里被换算成**绝对** ktime(`ktime_add_safe(ktime_get(), ...)`,`ipc/sem.c:2006`),最后交给 `schedule_hrtimeout_range(..., HRTIMER_MODE_ABS)`(`kernel/time/sleep_timeout.c:260(schedule_hrtimeout_range)`):返回 0 表示定时器到期,否则(`exp == NULL` 时直接 `schedule()`)返回 `-EINTR`。

`__do_semtimedop`(`ipc/sem.c:1983(__do_semtimedop)`)的校验顺序值得记住:参数 → 扫描 sops → undo 结构 → 查找对象 → `EFBIG` → 权限 → LSM → 加锁 → `EIDRM` 检查。几个细节:

- **权限**:wait-for-zero 只需读权限(`alter ? S_IWUGO : S_IRUGO`,`ipc/sem.c:2061`)。
- **dupsop 检测**(`ipc/sem.c:2013`–`2033`):对 alter 操作用 `sem_num % BITS_PER_LONG` 的位图记录"见过",再遇到同一位即 `dupsop = true`。这是近似("appears"),可能误报但不会漏报;误报的代价只是走慢版执行。
- **`max`**:记录最大的 `sem_num`,一次性做 `EFBIG` 检查,之后所有下标访问都经 `array_index_nospec`(`include/linux/nospec.h:55(array_index_nospec)`)防止推测执行越界。
- **`un->semid == -1`**(`ipc/sem.c:2091`):`find_alloc_undo` 与并发的 RMID + 新 `semget` 复用同一 semid 竞争时,undo 结构已被 `freeary` 作废但对象本身仍被 RCU 保护,靠这个标志识别并返回 `-EIDRM`。

### 3.4 排队与唤醒算法:唤醒者做所有事

文件头(`ipc/sem.c:54`–`66`)写明了设计原则:"the task that performs a successful semop() scans the list of all sleeping tasks and completes any pending operations that can be fulfilled; Semaphores are actively given to waiting tasks (necessary for FIFO)";"All work is done by the waker, the woken up task does not have to do anything - not even acquiring a lock or dropping a refcount"。于是所有改变 semval 的路径都汇聚到 `do_smart_update`(`ipc/sem.c:1029(do_smart_update)`):

```text
改变 semval 的人负责唤醒:
  semop 快路径成功(alter)         → do_smart_update(sma, sops, nsops, otime=1)
  update_queue 替别人完成操作      → do_smart_wakeup_zero(sma, q->sops, q->nsops)(可能造出新的 0)
  semctl SETVAL / SETALL          → do_smart_update(sma, NULL, 0, 0)
  exit_sem 的 undo 调整            → do_smart_update(sma, NULL, 0, 1)
                                        │
                 ┌──────────────────┴──────────────────────┐
                 ▼                                         ▼
  do_smart_wakeup_zero(sops, nsops)               sma->pending_alter 非空?
   ├─ 对每个被改动的 sem(semval == 0)                │是 → update_queue(sma, -1):只扫集合级 alter 队列
   │     → wake_const_ops(sma, sem)                  │否 → sops == NULL ? 对所有 sem : 仅对 sem_op > 0 的 sem
   └─ 若某个 sem 变为 0 → wake_const_ops(sma, -1)          → update_queue(sma, sem)
                                                       └─ otime |= 返回值;最后 set_semotime()
wake_const_ops(sem 或 -1):对该 const 队列里每个 q 执行 perform_atomic_semop;
                          error ≤ 0 → unlink_queue + wake_up_sem_queue_prepare(q, error)
update_queue(sem 或 -1) :对该 alter 队列里每个 q 执行 perform_atomic_semop;
                          error > 0 → continue;否则 unlink;成功时递归 do_smart_wakeup_zero,
                          再按 check_restart() 决定 goto again 从头重扫
```

要点:

1. **只扫描相关队列**:`do_smart_update` 对"被增大的信号量"调 `update_queue`,因为睡眠中的 alter 操作只可能是减法(单 sop 增法从不睡眠,`ipc/sem.c:1048`–`1055` 注释),减法不可能让它们成功;`sops == NULL`(semctl/exit)时不知道改了哪些,只能全扫。`update_queue` 扫单信号量队列时若 `semval == 0` 立即 `break`(`ipc/sem.c:971`):剩下的都是减法,不可能成功。
2. **零值传播**:`wake_const_ops`(`ipc/sem.c:854(wake_const_ops)`)只处理 const 队列;被它完成的 wait-for-zero 不改 semval,但 `update_queue` 完成的减法可能造出 0,所以成功后要递归 `do_smart_wakeup_zero`(`ipc/sem.c:986`)。另外 `set_semotime`(`ipc/sem.c:1005(set_semotime)`)只写 `sops[0].sem_num`(或 `sems[0]`)的副本,`get_semotime`(`ipc/sem.c:1219(get_semotime)`)取所有副本的最大值 —— 用少量冗余换取热路径不在同一条缓存行上写。
3. **FIFO 与 `check_restart`**(`ipc/sem.c:816(check_restart)`):队列从头扫,能完成的就完成;若 `sma->pending_alter` 非空(有复杂 alter 操作在等)或刚完成的 `q` 是复杂操作,就必须 `goto again` 重扫,因为复杂操作可能改变多个信号量。若 `q` 是简单减法,则不必重扫:排在它前面的已经检查过且失败,排在它后面的减法在入队时看到的 semval 不小于现在,也不可能成功。最坏情况 N 次唤醒是 O(N²)(文件头注释)。这里的 FIFO 只保证**已在队列中**的操作按顺序被检查;新来的操作总是先尝试立即执行,可以越过已睡眠的等待者("just FIFO, not starvation protection",`ipc/sem.c:30`)。
4. **锁外唤醒**:`wake_up_sem_queue_prepare`(`ipc/sem.c:786(wake_up_sem_queue_prepare)`)`get_task_struct` → `smp_store_release(&q->status)` → `wake_q_add_safe`;真正的 `wake_up_q()` 在 `sem_unlock` + `rcu_read_unlock` 之后(`ipc/sem.c:2114`–`2116`、`ipc/sem.c:1190`、`ipc/sem.c:2439`–`2441`)。`wake_q` 的语义见 [49-wait-queue.md](../sync/49-wait-queue.md):`wake_q_add_safe` 可能立即唤醒,所以任务必须在入队前就处于"可被唤醒"的状态(`__set_current_state(TASK_INTERRUPTIBLE)` 在持锁时完成)。
5. **睡眠者的两种醒来**:`queue.status != -EINTR` 说明唤醒者已经替它完成(或给出 `-ERANGE`/`-EIDRM`)并出队,它**不加锁**直接返回(`ipc/sem.c:2181`–`2187`);仍为 `-EINTR` 则要重新 `sem_lock`,锁下再读一次以排除"唤醒者已 `wake_q_add` 但还没 `wake_up_q`"的窗口(`ipc/sem.c:2194`–`2204`),然后区分超时(`-EAGAIN`)与信号(`-EINTR`),伪唤醒则继续循环(`ipc/sem.c:2211`),退出循环前自己 `unlink_queue`(`ipc/sem.c:2213`)。

### 3.5 semctl 命令分发

`ksys_semctl`(`ipc/sem.c:1651(ksys_semctl)`)按 `cmd` 分发,`semctl(2)` 传 `IPC_64`,`old_semctl`(`CONFIG_ARCH_WANT_IPC_PARSE_VERSION`,`ipc/sem.c:1711(ksys_old_semctl)`)从 `cmd` 高 16 位解析版本号,compat 路径在 `compat_ksys_semctl`(`ipc/sem.c:1774(compat_ksys_semctl)`)。

| 命令 | 处理函数 | 锁 | 要点 |
| ---- | -------- | -- | ---- |
| `IPC_INFO` / `SEM_INFO` | `semctl_info`(`ipc/sem.c:1308(semctl_info)`) | `rwsem` 读 | 填 `seminfo`;`SEM_INFO` 时 `semusz = ids.in_use`、`semaem = ns->used_sems`;返回最大索引(`ipc_get_maxidx`) |
| `IPC_STAT` / `SEM_STAT` / `SEM_STAT_ANY` | `semctl_stat`(`ipc/sem.c:1234(semctl_stat)`)→ `copy_semid_to_user` | `ipc_lock_object`(不经 `sem_lock`) | `SEM_STAT*` 用 `sem_obtain_object` 按索引找(不校验序列号),`IPC_STAT` 用 `sem_obtain_object_check`;`SEM_STAT*` 返回完整 id,`IPC_STAT` 返回 0;非 64 位平台填 `*_high` |
| `GETVAL` / `GETPID` / `GETNCNT` / `GETZCNT` | `semctl_main`(`ipc/sem.c:1405(semctl_main)`) | `sem_lock(sma, NULL, -1)`(全局锁) | `GETPID` 返回 `pid_vnr(sempid)`;`GETNCNT`/`GETZCNT` 走 `count_semcnt` |
| `GETALL` / `SETALL` | `semctl_main` | `nsems > SEMMSL_FAST` 时:`ipc_rcu_getref` → 放锁放 RCU → `kvmalloc_array` → `rcu_read_lock` + `sem_lock_and_putref` | `SETALL` 逐项校验 `≤ SEMVMX`(`-ERANGE`),写值、更新 `sempid`、**清零该集合上所有 `sem_undo` 的 `semadj`**、`sem_ctime`、`do_smart_update(NULL)`;`GETALL` 在锁外 `copy_to_user` |
| `SETVAL` | `semctl_setval`(`ipc/sem.c:1343(semctl_setval)`) | `sem_lock(sma, NULL, -1)` | `val ∈ [0, SEMVMX]` 否则 `-ERANGE`;清零 `semadj[semnum]`;`do_smart_update(NULL)`;大端 64 位平台 `val = arg >> 32`(`ipc/sem.c:1685`) |
| `IPC_SET` / `IPC_RMID` | `semctl_down`(`ipc/sem.c:1601(semctl_down)`) | `down_write(rwsem)` + `sem_lock(sma, NULL, -1)` | `ipcctl_obtain_check`(`ipc/util.c:719`):属主或 ns 内 `CAP_SYS_ADMIN`,否则 `-EPERM`;`IPC_SET` 只改 uid/gid/mode 并更新 `sem_ctime`;`IPC_RMID` → `freeary`(§3.1) |

`semctl_stat` 直接用 `ipc_lock_object` 而不走 `sem_lock`,也不进入复杂模式:它只读 `sem_perm`、`sem_ctime`、`sem_nsems`,并用 `get_semotime` 读各 `sems[i].sem_otime` —— 后者可能在简单操作并发写入时读到旧值,推测是有意接受的宽松读取(时间戳只是提示信息)。`count_semcnt`(`ipc/sem.c:1106(count_semcnt)`)统计的是"阻塞在该信号量上"的任务:单 sop 队列里的全部计入;复杂操作按 `q->blocking`(第一个无法执行的 sop)判断(`check_qop`,`ipc/sem.c:1072(check_qop)`),`check_qop` 还会 `pr_info_once` 提示"自 3.16 起 GETNCNT/GETZCNT 符合 SUS,不再把任务算到所有信号量上"。

### 3.6 SEM_UNDO 的生命周期

```text
fork/clone                                               kernel/fork.c:2304(copy_semundo)(copy_process 内)
└─ copy_semundo(clone_flags, p)                                      ipc/sem.c:2306
   ├─ CLONE_SYSVSEM:get_undo_list()(父无则懒分配 sem_undo_list)→ refcount_inc → 子任务共享同一 ulp
   └─ 否则:tsk->sysvsem.undo_list = NULL(子进程从空的 semadj 开始,POSIX 语义)
首次带 SEM_UNDO 的 semop                                            ipc/sem.c:1906(find_alloc_undo)
└─ get_undo_list → ulp->lock 下 lookup_undo(命中则移到链表头)→ 未命中:
   sem_obtain_object_check → ipc_rcu_getref → 放 RCU → kvzalloc_flex(semadj[nsems]) →
   rcu_read_lock → sem_lock_and_putref(全局锁后放引用)→ ulp->lock 下二次 lookup_undo →
   挂入 ulp->list_proc(RCU)与 sma->list_id;返回时仍持 rcu_read_lock
semop 执行                                                           ipc/sem.c:719(perform_atomic_semop)
└─ semadj[sem_num] -= sem_op;越出 [-SEMAEM-1, SEMAEM] 则 -ERANGE
SETVAL / SETALL                                                      ipc/sem.c:1343 / ipc/sem.c:1405
└─ 该集合上所有 sem_undo 的 semadj(SETVAL 只清对应下标)置 0 —— POSIX 要求
IPC_RMID                                                            ipc/sem.c:1143(freeary)
└─ un->semid = -1、list_del_rcu(&un->list_proc)、kvfree_rcu:调整值作废(集合已不存在)
进程退出                                                            kernel/exit.c:979 → ipc/sem.c:2335(exit_sem)
└─ refcount_dec_and_test 失败(其他 CLONE_SYSVSEM 线程仍在)→ 直接返回
   否则逐个 un:sem_lock(sma, NULL, -1) → semval += semadj[i](钳位到 [0, SEMVMX])
                 → do_smart_update(NULL, otime=1) → kvfree_rcu(un);最后 kfree(ulp)
unshare(CLONE_SYSVSEM | CLONE_NEWIPC)                               kernel/fork.c:3347
└─ 等价于 exit:exit_sem(current)
```

几个值得注意的规则:

- **`sem_undo` 的生命周期由 RCU 保护**,`list_proc` 的读者(`__lookup_undo`,`ipc/sem.c:1869(__lookup_undo)`)不需要 `ulp->lock`,写者(`lookup_undo` 的 MRU 移动、`find_alloc_undo`、`exit_sem`、`freeary`)必须持锁;`list_id` 则由集合的全局锁保护,所以 `find_alloc_undo` 第 3 步必须先拿到集合锁再拿 `ulp->lock`。
- **RMID 不回滚调整值**:集合都没了,`freeary` 直接丢弃 `sem_undo`(`ipc/sem.c:1153`–`1160`),这与 POSIX 一致 —— undo 只在进程退出时针对仍存在的集合生效。
- **`exit_sem` 对 id 复用的防御**(`ipc/sem.c:2394`–`2402`):拿到集合锁后用 `__lookup_undo(ulp, semid)` 重新查找,可能得到 NULL(RMID + 新 `semget` 恰好复用了同一 semid,而旧 `un` 已被 `freeary` 摘走)或另一个 `un`,无论哪种都不能误用。
- **`exit_sem` 末尾的 `spin_lock(&ulp->lock); spin_unlock(&ulp->lock)`**(`ipc/sem.c:2365`):链表为空时还要等可能正在 `freeary` 中持 `ulp->lock` 的写者放锁,再 `kfree(ulp)`。

### 3.7 错误码与 EINTR/EAGAIN/EIDRM 语义

| 场景 | 返回值 | 源码依据 |
| ---- | ------ | -------- |
| `nsops > SEMOPM` / `nsops < 1` / `semid < 0` | `-E2BIG` / `-EINVAL` | `ipc/sem.c:2000`、`ipc/sem.c:1998`、`ipc/sem.c:2232` |
| 超时参数非法(`tv_nsec` 越界) | `-EINVAL` | `ipc/sem.c:2004` |
| 集合不存在或序列号不符 | `-EINVAL`(不是 `-ENOENT`) | `ipc/util.c:647(ipc_obtain_object_check)` |
| 任一 `sem_num >= sem_nsems` | `-EFBIG` | `ipc/sem.c:2055` |
| 无读写权限 / LSM 拒绝 | `-EACCES` | `ipc/sem.c:2061`、`ipc/sem.c:2066` |
| 加锁后发现已被 RMID,或 undo 结构已作废 | `-EIDRM` | `ipc/sem.c:2082`、`ipc/sem.c:2091` |
| `semval` 越界或 `semadj` 越界 | `-ERANGE` | `ipc/sem.c:755`、`ipc/sem.c:762` |
| 需要睡眠且带 `IPC_NOWAIT` | `-EAGAIN` | `ipc/sem.c:783` |
| 睡眠中超时 | `-EAGAIN`(不是 `-ETIMEDOUT`) | `ipc/sem.c:2210` |
| 睡眠中被信号打断 | `-EINTR`(不是 `-ERESTARTSYS`,**不会自动重启**) | `ipc/sem.c:2158`、`ipc/sem.c:2211` |
| 睡眠中集合被 RMID | `-EIDRM` | `ipc/sem.c:1165` |
| `semget`:`nsems` 越界 / 信号量总数或集合数超限 / 已存在且 `IPC_EXCL` | `-EINVAL` / `-ENOSPC` / `-EEXIST` | `ipc/sem.c:614`、`ipc/sem.c:542`、`ipc/util.c:291`、`ipc/util.c:420` |
| `semctl(SETVAL)` 值越界 / `semctl(IPC_SET/RMID)` 非属主 | `-ERANGE` / `-EPERM` | `ipc/sem.c:1353`、`ipc/util.c:719(ipcctl_obtain_check)` |

返回 `-EINTR` 而非 `-ERESTARTSYS` 意味着即使安装了 `SA_RESTART` 的处理函数,`semop` 也不会被信号代码透明重启(见 [58-signal.md](../process/58-signal.md)、[10-syscall.md](../syscall/10-syscall.md))—— 内核无法在重启时还原"已经原子完成了一半的多 sop 操作"的语义,而超时返回 `-EAGAIN` 则是历史遗留的 SysV 接口约定。

### 3.8 与旧版本的差异

以下每条先给 7.3.9 的核实结果,旧版行为按常见 5.15/6.x 资料描述并标注推测:

1. **多集合加锁与 `spin_lock_nest_lock`**:7.3.9 的 `sem_lock` 只拿**一个**集合的锁(`ipc/sem.c:389(sem_lock)`),`rg spin_lock_nest_lock ipc/` 无匹配。早期 2.6 内核(推测)的复杂操作需要 `sem_lockall()` 按地址顺序锁住全部集合并用 lockdep 的 nest lock 压制告警,后来被"每集合锁 + complex mode"取代。
2. **`SEM_PENDING`**:7.3.9 的 `include/`、`ipc/` 中无此符号;`include/uapi/linux/sem.h:8(SEM_UNDO)` 是唯一的 semop 标志。
3. **semncnt/semzcnt 不再是计数器**:7.3.9 按需扫描队列(`ipc/sem.c:1106(count_semcnt)`),且只统计阻塞在该信号量上的任务(`check_qop`,`ipc/sem.c:1072`);旧版(推测)在 `struct sem` 中维护 `semncnt`/`semzcnt` 字段并把任务算到所有信号量上。
4. **`sem_otime` 按信号量复制**:7.3.9 每个 `struct sem` 有 `sem_otime`(`ipc/sem.c:110`),`get_semotime` 取最大值;旧版(推测)只有 `sem_array.sem_otime` 一个字段,是缓存行争用点。
5. **唤醒基础设施**:7.3.9 用 `wake_q`(`wake_up_sem_queue_prepare`,`ipc/sem.c:786`;`wake_up_q`,`kernel/sched/core.c:1175(wake_up_q)`)并在锁外批量唤醒;旧版(推测)用自定义的 `wake_list` 与 `wake_up_sem_queue()`。
6. **醒来后的无锁快路径**:7.3.9 在 `READ_ONCE(queue.status) != -EINTR` 时直接 `smp_acquire__after_ctrl_dep()` 返回(`ipc/sem.c:2181`–`2187`),不再先加锁;旧版(推测)醒来后一律先 `sem_lock`。
7. **内存分配辅助宏**:7.3.9 使用 `kvzalloc_flex`/`kvmalloc_objs`/`kzalloc_obj` 等柔性数组宏(`ipc/sem.c:517`、`ipc/sem.c:2237`、`ipc/sem.c:1856`),`sem_alloc` 自带溢出检查(`ipc/sem.c:514`);旧版(推测)为 `ipc_rcu_alloc` 加手工计算。

## 4. 关键代码走读

### 4.1 `ipc/sem.c:389(sem_lock)` —— 单信号量快路径与全局锁慢路径的抉择

```c
	if (nsops != 1) {	/* 复杂操作:拿整把锁,并阻止简单操作并行 */
		ipc_lock_object(&sma->sem_perm);
		complexmode_enter(sma);
		return SEM_GLOBAL_LOCK;
	}
	idx = array_index_nospec(sops->sem_num, sma->sem_nsems);
	sem = &sma->sems[idx];
	if (!READ_ONCE(sma->use_global_lock)) {	/* 无锁快检查,仅为优化 */
		spin_lock(&sem->lock);
		if (!smp_load_acquire(&sma->use_global_lock))	/* SEM_BARRIER_1 */
			return sops->sem_num;	/* fast path successful! */
		spin_unlock(&sem->lock);
	}
	ipc_lock_object(&sma->sem_perm);	/* slow path */
	if (sma->use_global_lock == 0) {	/* 等锁期间复杂模式已结束 */
		spin_lock(&sem->lock);
		ipc_unlock_object(&sma->sem_perm);
		return sops->sem_num;
	}
	return SEM_GLOBAL_LOCK;
```

快检查 `READ_ONCE` 没有屏障,只用来跳过慢路径;真正定胜负的是拿到 `sem->lock` 之后的 `smp_load_acquire`:若仍为 0,说明 `complexmode_enter` 要么还没开始、要么正阻塞在我们的 `sem->lock` 上,此时只持细粒度锁即可安全操作 `sems[idx]`。慢路径里"拿到 `sem_perm.lock` 却发现模式已结束"时,必须换成 `sem->lock` 再放全局锁(而不是直接返回 `SEM_GLOBAL_LOCK`),否则 `sem_unlock` 会对 0 做自减;因为此刻我们持有 `sem_perm.lock`,`use_global_lock` 不可能再变,所以换锁后无需复查。

### 4.2 `ipc/sem.c:336(complexmode_enter)` —— 进入复杂模式并把 `sem->lock` 当屏障

```c
static void complexmode_enter(struct sem_array *sma)
{
	int i;
	struct sem *sem;

	if (sma->use_global_lock > 0)  {	/* 已在复杂模式:只重置滞后计数 */
		WRITE_ONCE(sma->use_global_lock, USE_GLOBAL_LOCK_HYSTERESIS);
		return;
	}
	WRITE_ONCE(sma->use_global_lock, USE_GLOBAL_LOCK_HYSTERESIS);

	for (i = 0; i < sma->sem_nsems; i++) {
		sem = &sma->sems[i];
		spin_lock(&sem->lock);
		spin_unlock(&sem->lock);
	}
}

static void complexmode_tryleave(struct sem_array *sma)
{
	if (sma->complex_count)	/* 还有复杂操作在睡眠:留在复杂模式 */
		return;
	if (sma->use_global_lock == 1)
		smp_store_release(&sma->use_global_lock, 0);	/* 与 smp_load_acquire 配对 */
	else
		WRITE_ONCE(sma->use_global_lock, sma->use_global_lock-1);
}
```

`enter` 的调用者已持有 `sem_perm.lock`。先把计数写成 10,再对每把 `sem->lock` 做 lock/unlock:一个简单操作若在写 10 之前就已通过复查,它必然还持有 `sem->lock`,我们会在它放锁前被挡住;若它在写 10 之后才拿 `sem->lock` 复查,就会看到非 0 并退回去抢 `sem_perm.lock`(我们持有)。所以循环结束时不存在"正在细粒度锁下修改 semval"的人,复杂操作随后可以安全地一次碰多个信号量。`tryleave` 只在 `complex_count == 0` 时递减,并在计数为 1 时用 release 写 0,与快路径的 acquire 读配对,保证"看到 0 的简单操作"能看到复杂操作在此之前的全部写入。

### 4.3 `ipc/sem.c:460(sem_unlock)` —— 释放时先把队列拆回按信号量分桶

```c
static inline void sem_unlock(struct sem_array *sma, int locknum)
{
	if (locknum == SEM_GLOBAL_LOCK) {
		unmerge_queues(sma);
		complexmode_tryleave(sma);
		ipc_unlock_object(&sma->sem_perm);
	} else {
		struct sem *sem = &sma->sems[locknum];
		spin_unlock(&sem->lock);
	}
}

static void merge_queues(struct sem_array *sma)
{
	int i;
	for (i = 0; i < sma->sem_nsems; i++) {
		struct sem *sem = &sma->sems[i];

		list_splice_init(&sem->pending_alter, &sma->pending_alter);
	}
}
```

`unmerge_queues`(`ipc/sem.c:283(unmerge_queues)`)在 `complex_count != 0` 时直接返回;否则把 `sma->pending_alter` 中每个 `q` 按 `q->sops[0].sem_num` 用 `list_add_tail` 放回 `sems[i].pending_alter`,最后 `INIT_LIST_HEAD(&sma->pending_alter)`。这一步必须发生在 `complexmode_tryleave` 之前:一旦计数归 0,简单操作就会只拿 `sem->lock`,而它们只认自己的 per-sem 队列。`merge_queues` 则在第一个多 sop 操作入队前(`ipc/sem.c:2145`)把所有 per-sem alter 队列按信号量下标顺序拼到集合级队列尾部,使得 `update_queue(-1)` 能按 FIFO 统一处理;同一信号量上的相对顺序得以保留,不同信号量之间只能是近似 FIFO。

### 4.4 `ipc/sem.c:531(newary)` —— 创建信号量集合

```c
	if (!nsems)
		return -EINVAL;
	if (ns->used_sems + nsems > ns->sc_semmns)
		return -ENOSPC;
	sma = sem_alloc(nsems);
	if (!sma)
		return -ENOMEM;

	sma->sem_perm.mode = (semflg & S_IRWXUGO);
	sma->sem_perm.key = key;
	sma->complex_count = 0;
	sma->use_global_lock = USE_GLOBAL_LOCK_HYSTERESIS;	/* 新集合从复杂模式起步 */
	INIT_LIST_HEAD(&sma->pending_alter);
	INIT_LIST_HEAD(&sma->pending_const);
	INIT_LIST_HEAD(&sma->list_id);
	sma->sem_nsems = nsems;
	sma->sem_ctime = ktime_get_real_seconds();

	/* ipc_addid() locks sma upon success. */
	retval = ipc_addid(&sem_ids(ns), &sma->sem_perm, ns->sc_semmni);
	if (retval < 0) {
		ipc_rcu_putref(&sma->sem_perm, sem_rcu_free);
		return retval;
	}
	ns->used_sems += nsems;
	sem_unlock(sma, -1);
	rcu_read_unlock();

	return sma->sem_perm.id;
```

`newary` 由 `ipcget_new`/`ipcget_public` 在持有 `sem_ids.rwsem` 写锁的前提下调用(`ipc/util.c:397(ipcget_public)`),所以 `used_sems` 的累加不需要额外锁。中间省略的部分:`security_sem_alloc`(`security/security.c:3625(security_sem_alloc)`)失败时 `kvfree(sma)`;对每个 `sems[i]` 初始化两条队列与 `spin_lock_init`。注意 `ipc_addid`(`ipc/util.c:278(ipc_addid)`)成功时已经 `rcu_read_lock()` + `spin_lock(&new->lock)`(它用裸 `spin_lock`,而 `ipc_lock_object` 只是同一把锁的封装),集合数上限 `sc_semmni` 还会被 `ipc_mni` 钳位;因此 `newary` 结尾要用 `sem_unlock(sma, -1)`(经 `complexmode_tryleave` 把 10 减到 9)和 `rcu_read_unlock()` 收尾。`nsems == 0` 只在 `IPC_PRIVATE` 或"key 不存在且带 `IPC_CREAT`"时才会到达这里并报 `-EINVAL`;若 key 已存在,`sem_more_checks`(`ipc/sem.c:591(sem_more_checks)`)允许 `nsems == 0`,这是"引用已有集合"的 POSIX 用法。

### 4.5 `ipc/sem.c:719(perform_atomic_semop)` —— 两遍扫描的原子操作

```c
	if (unlikely(q->dupsop))
		return perform_atomic_semop_slow(sma, q);
	/* 第一遍:只检查,不写 */
	for (sop = sops; sop < sops + nsops; sop++) {
		curr = &sma->sems[array_index_nospec(sop->sem_num, sma->sem_nsems)];
		if (!sop->sem_op && curr->semval)
			goto would_block;	/* wait-for-zero */
		result = curr->semval + sop->sem_op;
		if (result < 0)
			goto would_block;
		if (result > SEMVMX)
			return -ERANGE;
		/* ... SEM_UNDO:undo = semadj - sem_op,越出 [-SEMAEM-1, SEMAEM] 则 return -ERANGE ... */
	}
	/* 第二遍:写入 */
	for (sop = sops; sop < sops + nsops; sop++) {
		curr = &sma->sems[sop->sem_num];
		if (sop->sem_flg & SEM_UNDO)
			un->semadj[sop->sem_num] -= sop->sem_op;
		curr->semval += sop->sem_op;
		ipc_update_pid(&curr->sempid, q->pid);
	}
	return 0;
would_block:
	q->blocking = sop;
	return sop->sem_flg & IPC_NOWAIT ? -EAGAIN : 1;
```

调用者已持有 `sem_lock` 返回的那把锁,所以整个函数在一个临界区内完成,这就是"多信号量操作的原子性"的全部含义。两遍扫描的好处是失败时不留任何痕迹:第一遍只读,确认每个 sop 都能成功(含 undo 范围),第二遍才写 `semadj`、`semval`、`sempid`(`ipc_update_pid` 是 `get_pid`/`put_pid` 的安全交换,`ipc/util.h:185(ipc_update_pid)`)。但第一遍对每个 sop 用的都是**原始** `semval`,没有累计同一数组里前面 sop 的影响 —— 这只在 `dupsop` 为假时成立,所以 `dupsop` 时改走慢版。三种子情形对应文件注释(`ipc/sem.c:630`–`644`):`sem_op > 0` 永不阻塞;`sem_op == 0` 且 `semval != 0` 阻塞;`sem_op < 0` 且结果小于 0 阻塞。返回值 1 表示"需要睡眠",由调用者决定入队;`IPC_NOWAIT` 则直接 `-EAGAIN`。

### 4.6 `ipc/sem.c:646(perform_atomic_semop_slow)` —— 同一集合内重复下标:单遍执行加回滚

```c
	for (sop = sops; sop < sops + nsops; sop++) {
		curr = &sma->sems[array_index_nospec(sop->sem_num, sma->sem_nsems)];
		result = curr->semval;
		if (!sop->sem_op && result)
			goto would_block;
		result += sop->sem_op;
		if (result < 0)
			goto would_block;
		/* ... result > SEMVMX 或 undo 越界 → goto out_of_range(result = -ERANGE; goto undo) ... */
		if (sop->sem_flg & SEM_UNDO)
			un->semadj[sop->sem_num] -= sop->sem_op;	/* 边执行边记录 */
		curr->semval = result;	/* 单遍:立刻生效 */
	}
	/* ... 逆序对已执行的 sop 调用 ipc_update_pid();return 0 ... */
would_block:
	q->blocking = sop;
	result = sop->sem_flg & IPC_NOWAIT ? -EAGAIN : 1;
undo:
	sop--;	/* 回滚已执行的前缀 */
	while (sop >= sops) {
		sem_op = sop->sem_op;
		sma->sems[sop->sem_num].semval -= sem_op;
		if (sop->sem_flg & SEM_UNDO)
			un->semadj[sop->sem_num] += sem_op;
		sop--;
	}

	return result;
```

当两个 alter sop 指向同一信号量(例如先 `-1` 再 `-1`,或先 `+3` 再 `-5`)时,第二遍写入的"原始值检查"不再正确,必须边执行边看新值;失败时把已执行的前缀按相反方向撤销(`semval -= sem_op`、`semadj += sem_op`)。因为整个过程仍在同一个临界区内,其他任务看不到中间状态,回滚是安全的。`out_of_range` 分支与 `would_block` 的区别只在结果码(`-ERANGE`),两者都落入同一个 `undo:` 标签。

### 4.7 `ipc/sem.c:1983(__do_semtimedop)` —— 校验、加锁与快路径

```c
	error = -EIDRM;
	locknum = sem_lock(sma, sops, nsops);
	if (!ipc_valid_object(&sma->sem_perm))	/* 已 RMID */
		goto out_unlock;
	if (un && un->semid == -1)	/* undo 结构被 RMID 作废后 semid 又被复用 */
		goto out_unlock;
	/* ... 填 queue:sops / nsops / undo / pid = task_tgid(current) / alter / dupsop ... */
	error = perform_atomic_semop(sma, &queue);
	if (error == 0) { /* non-blocking successful path */
		DEFINE_WAKE_Q(wake_q);
		if (alter)
			do_smart_update(sma, sops, nsops, 1, &wake_q);
		else
			set_semotime(sma, sops);
		sem_unlock(sma, locknum);
		rcu_read_unlock();
		wake_up_q(&wake_q);	/* 锁外唤醒 */
		goto out;
	}
	if (error < 0) /* non-blocking error path */
		goto out_unlock;
```

`error = -EIDRM` 先于 `sem_lock` 赋值,是为了 `goto out_unlock` 时已有正确结果码。成功的 alter 操作必须在放锁前调用 `do_smart_update`:由**本任务**替队列里能完成的等待者执行操作并把它们记入 `wake_q`,这是 §3.4 "唤醒者做所有事"的起点;纯 wait-for-zero 成功只需更新 `sem_otime`。`wake_up_q` 放在 `sem_unlock` 和 `rcu_read_unlock` 之后:既避免持自旋锁唤醒,也让被唤醒者醒来后无需再回到集合上 —— 它只读自己栈上的 `status`,即使集合在此期间被并发 RMID 也不受影响。

### 4.8 `ipc/sem.c:1983(__do_semtimedop)`(续:入队与睡眠循环)

```c
	do {
		/* memory ordering ensured by the lock in sem_lock() */
		WRITE_ONCE(queue.status, -EINTR);
		queue.sleeper = current;
		__set_current_state(TASK_INTERRUPTIBLE);
		sem_unlock(sma, locknum);
		rcu_read_unlock();
		timed_out = !schedule_hrtimeout_range(exp,
				current->timer_slack_ns, HRTIMER_MODE_ABS);

		rcu_read_lock();
		error = READ_ONCE(queue.status);
		if (error != -EINTR) {
			/* see SEM_BARRIER_2 for purpose/pairing */
			smp_acquire__after_ctrl_dep();
			rcu_read_unlock();
			goto out;
		}

		locknum = sem_lock(sma, sops, nsops);
		if (!ipc_valid_object(&sma->sem_perm))
			goto out_unlock;
		error = READ_ONCE(queue.status);
		if (error != -EINTR)
			goto out_unlock;	/* 别人已 unlink_queue */
		if (timed_out)
			error = -EAGAIN;
	} while (error == -EINTR && !signal_pending(current)); /* spurious */

	unlink_queue(sma, &queue);
```

入队发生在循环之前(`ipc/sem.c:2127`–`2154`):`nsops == 1` 时按 `alter` 与 `complex_count` 选 `sems[idx].pending_*` 或 `sma->pending_alter`;`nsops > 1` 时先 `merge_queues`(若无复杂操作)、挂到 `sma->pending_*`、`complex_count++`。循环体内每轮都重新写 `status = -EINTR` 与 `sleeper = current`,并在持锁时设成 `TASK_INTERRUPTIBLE` 再放锁 —— 这保证了唤醒者写 `status` 并 `wake_q_add` 时,我们已经在睡眠队列里且状态正确。`schedule_hrtimeout_range` 返回 0 表示到期(`timed_out = true`),返回 `-EINTR` 表示被显式唤醒或 `exp == NULL` 时的普通 `schedule()`。醒来后先无锁读 `status`:非 `-EINTR` 说明唤醒者已出队并给出结果,直接返回,集合可能已被释放也不能再碰;否则加锁复查,以封住"唤醒者写了 status 但 `wake_up_q` 尚未执行"的窗口(此时 `status` 已非 `-EINTR`,走 `out_unlock` 且**不** `unlink_queue`)。真正因超时/信号退出时才自己出队。

### 4.9 `ipc/sem.c:949(update_queue)` —— 唤醒者的主循环

```c
	if (semnum == -1)
		pending_list = &sma->pending_alter;
	else
		pending_list = &sma->sems[semnum].pending_alter;

again:
	list_for_each_entry_safe(q, tmp, pending_list, list) {
		if (semnum != -1 && sma->sems[semnum].semval == 0)
			break;	/* 剩下的都是减法,不可能成功 */

		error = perform_atomic_semop(sma, q);
		if (error > 0)	/* 仍需睡眠 */
			continue;

		unlink_queue(sma, q);

		if (error) {
			restart = 0;
		} else {
			semop_completed = 1;
			do_smart_wakeup_zero(sma, q->sops, q->nsops, wake_q);
			restart = check_restart(sma, q);
		}

		wake_up_sem_queue_prepare(q, error, wake_q);
		if (restart)
			goto again;
	}

	return semop_completed;
```

`list_for_each_entry_safe` 允许循环体里删除当前节点。对每个等待者**替它执行** `perform_atomic_semop`:返回 1(仍需睡眠)就跳过;否则出队 —— 返回 0 是完成,返回负值是替它发现错误(例如 `semadj` 越界的 `-ERANGE`),两者都要把结果码交给睡眠者。完成的减法可能让某些信号量变成 0,所以先 `do_smart_wakeup_zero(q->sops, q->nsops)` 处理 const 队列,再由 `check_restart` 决定是否重扫。`semnum != -1` 时的提前 `break` 依赖"单 sop 增法从不睡眠"这一事实:per-sem alter 队列里只有减法,值为 0 时全部不可能成功。返回值只表示"是否有操作成功",用来决定是否更新 `sem_otime`。

### 4.10 `ipc/sem.c:1029(do_smart_update)` —— 按"改了哪些信号量"选择扫描范围

```c
	otime |= do_smart_wakeup_zero(sma, sops, nsops, wake_q);
	if (!list_empty(&sma->pending_alter)) {
		/* 集合级队列非空:合并模式下所有 alter 等待者都在这里 */
		otime |= update_queue(sma, -1, wake_q);
	} else {
		if (!sops) {
			/* 不知改了哪些信号量(semctl / exit_sem):全部扫描 */
			for (i = 0; i < sma->sem_nsems; i++)
				otime |= update_queue(sma, i, wake_q);
		} else {
			/* 只扫描被增大的信号量:减法不可能让睡眠中的减法成功 */
			for (i = 0; i < nsops; i++) {
				if (sops[i].sem_op > 0)
					otime |= update_queue(sma, sops[i].sem_num, wake_q);
			}
		}
	}
	if (otime)
		set_semotime(sma, sops);
```

这个函数是所有"改值"路径的统一出口,但**不**执行唤醒,只把待唤醒任务收进 `wake_q`,由调用者在放锁后 `wake_up_q`。第一行先处理零值:`do_smart_wakeup_zero`(`ipc/sem.c:893(do_smart_wakeup_zero)`)对每个被改动的信号量检查 `semval == 0`,是则 `wake_const_ops(sma, sem)`,只要有一个变为 0 就再扫一遍集合级 const 队列 `wake_const_ops(sma, -1)`。随后按 §3.2 的不变量选分支:只持 `sem->lock` 时 `sma->pending_alter` 必空,走按信号量扫描;持全局锁且集合级 alter 队列非空(有复杂操作或合并模式)时只扫它,因为 per-sem alter 队列已被 `merge_queues` 清空。

### 4.11 `ipc/sem.c:786(wake_up_sem_queue_prepare)` —— 锁外唤醒的准备与出队

```c
static inline void wake_up_sem_queue_prepare(struct sem_queue *q, int error,
					     struct wake_q_head *wake_q)
{
	struct task_struct *sleeper;

	sleeper = get_task_struct(q->sleeper);

	/* see SEM_BARRIER_2 for purpose/pairing */
	smp_store_release(&q->status, error);

	wake_q_add_safe(wake_q, sleeper);
}

static void unlink_queue(struct sem_array *sma, struct sem_queue *q)
{
	list_del(&q->list);
	if (q->nsops > 1)
		sma->complex_count--;
}
```

`get_task_struct` 先拿引用,`wake_q_add_safe`(`kernel/sched/core.c:1169(wake_q_add_safe)`)在入队成功时接管这个引用、失败(任务已在别的 `wake_q` 里)时替你 `put`;这样 `wake_up_q` 可以在任何时刻执行而不依赖 `sem_queue`(它在睡眠者的栈上)。`smp_store_release(&q->status)` 与睡眠者的 `READ_ONCE` + `smp_acquire__after_ctrl_dep()` 配对,保证睡眠者看到结果码时也能看到唤醒者对集合做的全部修改(虽然它通常不再需要)。`unlink_queue` 对多 sop 操作递减 `complex_count` —— 这是复杂模式退出的唯一触发源,也是 `complexmode_tryleave` 判断"能否回简单模式"的依据。

### 4.12 `ipc/sem.c:1143(freeary)` —— IPC_RMID:清 undo、唤醒所有睡眠者、摘除 id

```c
	/* Free the existing undo structures for this semaphore set.  */
	ipc_assert_locked_object(&sma->sem_perm);
	list_for_each_entry_safe(un, tu, &sma->list_id, list_id) {
		list_del(&un->list_id);
		spin_lock(&un->ulp->lock);
		un->semid = -1;
		list_del_rcu(&un->list_proc);
		spin_unlock(&un->ulp->lock);
		kvfree_rcu(un, rcu);
	}
	/* Wake up all pending processes and let them fail with EIDRM. */
	list_for_each_entry_safe(q, tq, &sma->pending_const, list) {
		unlink_queue(sma, q);
		wake_up_sem_queue_prepare(q, -EIDRM, &wake_q);
	}
	/* ... sma->pending_alter 以及每个 sems[i].pending_const / pending_alter 做同样的 unlink + -EIDRM ... */

	/* Remove the semaphore set from the IDR */
	sem_rmid(ns, sma);
	sem_unlock(sma, -1);
	rcu_read_unlock();
	wake_up_q(&wake_q);
	ns->used_sems -= sma->sem_nsems;
	ipc_rcu_putref(&sma->sem_perm, sem_rcu_free);
```

调用上下文:`semctl_down` 持有 `rwsem` 写锁、`rcu_read_lock`,并已 `sem_lock(sma, NULL, -1)`(命名空间销毁时由 `free_ipcs` 提供同样的上下文)。第一步在持有集合全局锁的前提下嵌套 `ulp->lock`,把每个 `sem_undo` 从两条链表摘除并标记 `semid = -1`;`kvfree_rcu` 让正在 RCU 读侧遍历 `list_proc` 的 `exit_sem`/`find_alloc_undo` 安全。第二步把四类队列里的所有等待者出队并以 `-EIDRM` 记入 `wake_q` —— 睡眠者醒来后读 `status` 直接返回,**不再引用** `sma`。随后 `sem_rmid` 置 `deleted`,放锁放 RCU 后才真正 `wake_up_q`,最后放引用:若没有别人 `ipc_rcu_getref`,引用归零触发 `call_rcu(sem_rcu_free)`,集合在一个 RCU 宽限期(grace period)后释放。

### 4.13 `ipc/sem.c:1906(find_alloc_undo)` —— 懒分配 undo 结构时的引用与加锁顺序

```c
	/* step 3: Acquire the lock on semaphore array */
	rcu_read_lock();
	sem_lock_and_putref(sma);
	if (!ipc_valid_object(&sma->sem_perm)) {
		sem_unlock(sma, -1);
		rcu_read_unlock();
		kvfree(new);
		un = ERR_PTR(-EIDRM);
		goto out;
	}
	spin_lock(&ulp->lock);

	/* step 4: check for races: did someone else allocate the undo struct? */
	un = lookup_undo(ulp, semid);
	if (un) {
		spin_unlock(&ulp->lock);
		kvfree(new);
		goto success;
	}
	/* step 5: initialize & link new undo structure */
	new->ulp = ulp;
	new->semid = semid;
	list_add_rcu(&new->list_proc, &ulp->list_proc);
	ipc_assert_locked_object(&sma->sem_perm);
	list_add(&new->list_id, &sma->list_id);
	un = new;
	spin_unlock(&ulp->lock);
success:
	sem_unlock(sma, -1);
```

前两步(省略)是:`ulp->lock` 下 `lookup_undo`(`ipc/sem.c:1881(lookup_undo)`,命中时把节点移到链表头,是 MRU 策略);未命中则 `sem_obtain_object_check` 读出 `nsems`,`ipc_rcu_getref` 钉住集合后放掉 RCU,`kvzalloc_flex` 分配 `semadj[nsems]`。第 3 步重新进入 RCU 后用 `sem_lock_and_putref`:先 `sem_lock(sma, NULL, -1)`(全局锁,顺带进入复杂模式)再放引用,这把"放引用可能触发 RCU 释放"与"重新加锁"排成安全顺序;`ipc_valid_object` 失败说明期间被 RMID。第 4 步的二次查找针对的是同一 CLONE_SYSVSEM 组里并发执行 semop 的另一个线程。第 5 步同时挂两条链表:`list_proc` 用 RCU 原语(读者无锁),`list_id` 由集合锁保护。成功返回时仍处于 `rcu_read_lock` 之中,`__do_semtimedop` 依赖这一点。

### 4.14 `ipc/sem.c:2335(exit_sem)` —— 进程退出时的反向调整

```c
	/* ulp = tsk->sysvsem.undo_list;为空直接返回;refcount_dec_and_test 失败则只放引用 */
	for (;;) {
		/* ... rcu_read_lock();取 ulp->list_proc 首个 un;semid == -1 / 找不到 sma /
		 *     !ipc_valid_object / __lookup_undo 为空 → continue;
		 *     sem_lock(sma, NULL, -1);list_del(&un->list_id);
		 *     ulp->lock 下 list_del_rcu(&un->list_proc) ... */

		/* perform adjustments registered in un */
		for (i = 0; i < sma->sem_nsems; i++) {
			struct sem *semaphore = &sma->sems[i];
			if (un->semadj[i]) {
				semaphore->semval += un->semadj[i];
				/* Linux 把退出时的调整值钳位到 [0, SEMVMX](SUS 未定义) */
				if (semaphore->semval < 0)
					semaphore->semval = 0;
				if (semaphore->semval > SEMVMX)
					semaphore->semval = SEMVMX;
				ipc_update_pid(&semaphore->sempid, task_tgid(current));
			}
		}
		/* maybe some queued-up processes were waiting for this */
		do_smart_update(sma, NULL, 0, 1, &wake_q);
		sem_unlock(sma, -1);
		rcu_read_unlock();
		wake_up_q(&wake_q);

		kvfree_rcu(un, rcu);
	}
	kfree(ulp);
```

`exit_sem` 由 `do_exit`(`kernel/exit.c:906(do_exit)`)在 `exit_mm` 之后、`exit_shm` 之前调用,`ksys_unshare`(`kernel/fork.c:3276(ksys_unshare)`)在 `CLONE_SYSVSEM`/`CLONE_NEWIPC` 时也调用它。只有最后一个持有 `ulp` 的任务才真正回滚;循环每次处理链表首个 `un`,用 `tsk->nsproxy->ipc_ns` 查找集合,拿全局锁后再用 `__lookup_undo` 确认拿到的仍是同一个 `un`(防 id 复用)。调整值直接加到 `semval` 上并钳位到 `[0, SEMVMX]` —— 这是 Linux 的选择(注释列举了 HP-UX 忽略 undo、FreeBSD 只钳位 0 等差异);`ipc_update_pid(..., task_tgid(current))` 让 `GETPID` 能看到退出进程。调整后 `do_smart_update(NULL, otime=1)` 唤醒等待者,`wake_up_q` 在放锁之后,最后用 `kvfree_rcu` 释放 `un`(其他读者可能还在 RCU 读侧)。

### 4.15 `ipc/sem.c:1106(count_semcnt)` —— GETNCNT/GETZCNT 的按需计数

```c
static int count_semcnt(struct sem_array *sma, ushort semnum,
			bool count_zero)
{
	struct list_head *l;
	struct sem_queue *q;
	int semcnt;

	semcnt = 0;
	/* First: check the simple operations. They are easy to evaluate */
	if (count_zero)
		l = &sma->sems[semnum].pending_const;
	else
		l = &sma->sems[semnum].pending_alter;
	list_for_each_entry(q, l, list) {
		/* all task on a per-semaphore list sleep on exactly that semaphore */
		semcnt++;
	}
	/* Then: check the complex operations. */
	list_for_each_entry(q, &sma->pending_alter, list) {
		semcnt += check_qop(sma, semnum, q, count_zero);
	}
	if (count_zero) {
		list_for_each_entry(q, &sma->pending_const, list) {
			semcnt += check_qop(sma, semnum, q, count_zero);
		}
	}
	return semcnt;
}
```

调用者(`semctl_main`)持有全局锁,所以四条队列都可安全遍历。按注释(`ipc/sem.c:1101`–`1104`)的定义:semncnt 是"等待 semval 变为非零"的任务数,semzcnt 是"等待 semval 变为零"的任务数;一个任务只算在它**第一个无法执行的 sop** 所在的信号量上(`q->blocking`)。单 sop 队列上的任务必然睡在该信号量,直接计数;复杂操作则由 `check_qop` 比较 `blocking->sem_num == semnum` 且(`count_zero ? sem_op == 0 : sem_op < 0`)判断。注意复杂模式的 alter 等待者只会在 `sma->pending_alter`(per-sem 队列此时已合并),而单 sop 的 const 等待者永远在 per-sem 队列,所以对 `sma->pending_const` 的遍历只在 `count_zero` 时需要。

## 5. 配置与开关

| 项 | 位置 | 影响 |
| -- | ---- | ---- |
| `CONFIG_SYSVIPC` | `init/Kconfig:475` | 编译 `ipc/sem.o`(`ipc/Makefile:6`);`task_struct.sysvsem`(`include/linux/sched.h:1196`);关闭时 `copy_semundo`/`exit_sem` 变为空桩(`include/linux/sem.h:17(copy_semundo)`) |
| `CONFIG_SYSVIPC_SYSCTL` | `init/Kconfig:490` | 编译 `ipc/ipc_sysctl.o`,提供 `kernel.sem`;默认 `y` |
| `CONFIG_SYSVIPC_COMPAT` | `init/Kconfig:496` | `ipc/compat.o`(compat 封装层,`COMPAT && SYSVIPC` 时默认开) |
| `CONFIG_COMPAT` / `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` / `CONFIG_COMPAT_32BIT_TIME` | `ipc/sem.c:1724`、`ipc/sem.c:1710`、`ipc/sem.c:2274` | 分别启用 `compat_ksys_semctl`(`COMPAT_SYSCALL_DEFINE4(semctl)`,`ipc/sem.c:1819`)/ `old_semctl`(`ipc/sem.c:1718`,供 `ipc(2)` 多路复用器)/ `semtimedop_time32`(`ipc/sem.c:2288`) |
| `CONFIG_IPC_NS` | `ipc/sem.c:259` | `sem_exit_ns`;每个命名空间独立的 `sem_ctls`/`used_sems` |
| `CONFIG_PROC_FS` | `ipc/sem.c:173`、`ipc/sem.c:2448` | `/proc/sysvipc/sem` |
| `CONFIG_CHECKPOINT_RESTORE` | `ipc/ipc_sysctl.c:154` | `kernel.sem_next_id`(指定下一个 id,供 CRIU) |
| `CONFIG_SECURITY` | `security/security.c:3625(security_sem_alloc)`、`security/security.c:3693(security_sem_semop)` | LSM 钩子 `security_sem_{alloc,free,associate,semctl,semop}` |

**sysctl `kernel.sem`**:四个整数 `semmsl semmns semopm semmni`,默认 `32000 1024000000 500 32000`(`SEMMNS = SEMMNI*SEMMSL`,`include/uapi/linux/sem.h:82`),直接写进 `ns->sem_ctls[0..3]`。表项在 `ipc/ipc_sysctl.c:146`(`.procname = "sem"`,`.maxlen = 4*sizeof(int)`),处理函数 `proc_ipc_sem_dointvec`(`ipc/ipc_sysctl.c:51(proc_ipc_sem_dointvec)`)先 `proc_dointvec`,再 `sem_check_semmni`(`ipc/util.h:248(sem_check_semmni)`)检查 `0 ≤ semmni ≤ ipc_mni`,失败则把 `semmni` 恢复原值。四个值分别在使用处读取:`sc_semmsl` 在 `ksys_semget`(`ipc/sem.c:614`)、`sc_semmns` 在 `newary`(`ipc/sem.c:542`)、`sc_semopm` 在 `do_semtimedop`/`__do_semtimedop`(`ipc/sem.c:2231`、`ipc/sem.c:2000`)、`sc_semmni` 作为 `ipc_addid` 的上限(`ipc/sem.c:574`)。调小上限不会影响已存在的集合,只会让新的创建/操作失败。非初始命名空间注册 sysctl 时表项的 `.data` 被指向该命名空间自己的 `sem_ctls`(`ipc/ipc_sysctl.c:277`),细节见 06 篇。

**`/proc/sysvipc/sem`**:`sem_init`(`ipc/sem.c:268(sem_init)`)用 `ipc_init_proc_interface`(`ipc/util.c:138(ipc_init_proc_interface)`)注册,表头为 `key semid perms nsems uid gid cuid cgid otime ctime`(`ipc/sem.c:272`),每行由 `sysvipc_sem_proc_show`(`ipc/sem.c:2449(sysvipc_sem_proc_show)`)输出;`ipcs -s` 读的就是它。proc 层的 `sysvipc_find_ipc`(`ipc/util.c:797`)是直接 `ipc_lock_object` 加锁的,不知道 `sem_lock` 的存在,所以 `show` 回调里必须手工 `complexmode_enter`/`complexmode_tryleave`,否则并发的简单操作会在只持 `sem->lock` 时改值。`otime` 列来自 `get_semotime` 的最大值。

**内部可调常量**(编译期):`SEMMSL_FAST 256`/`SEMOPM_FAST 64` 决定栈上缓冲大小,`USE_GLOBAL_LOCK_HYSTERESIS 10` 决定复杂模式的滞后步数,`SEMMNI/SEMMSL/SEMMNS/SEMOPM/SEMVMX/SEMAEM` 是默认上限(`include/uapi/linux/sem.h:80`–`91`,其中 `SEMVMX`/`SEMAEM` 不可 sysctl 修改)。

## 6. 与其他模块的交互

### 6.1 通用 IPC 层(`ipc/util.c`)

信号量不自己管理 id:`ipcget`(`ipc/util.c:670(ipcget)`)负责"按 key 找或建",`ipc_addid`(`ipc/util.c:278(ipc_addid)`)负责 idr/序列号/引用计数初始化并在成功时加锁,`ipc_obtain_object_check`(`ipc/util.c:647`)负责 RCU 下的查找与序列号校验,`ipc_rmid`(`ipc/util.c:497(ipc_rmid)`)负责摘除并置 `deleted`,`ipcperms`(`ipc/util.c:553(ipcperms)`)负责 `mode` 位检查,`ipcctl_obtain_check`(`ipc/util.c:719`)负责 IPC_SET/RMID 的属主检查。这些机制的细节见 [01-ipc-common.md](./01-ipc-common.md);`ipc(2)` 多路复用器(`ipc/syscall.c:20(ksys_ipc)`)把 `SEMOP/SEMTIMEDOP/SEMGET/SEMCTL` 转发到 `ksys_*`,见 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

### 6.2 进程生命周期

- **fork**:`copy_process`(`kernel/fork.c:2015(copy_process)`)在 `shm_init_task`/`security_task_alloc` 之后调用 `copy_semundo`(`kernel/fork.c:2304`),决定子任务是否共享父任务的 undo 列表(`CLONE_SYSVSEM`)。
- **exit**:`do_exit`(`kernel/exit.c:906`)在 `exit_mm` 之后调用 `exit_sem`(`kernel/exit.c:979`),再 `exit_shm`;见 [04-process.md](../process/04-process.md)。
- **unshare**:`ksys_unshare`(`kernel/fork.c:3276`)遇到 `CLONE_SYSVSEM` 或 `CLONE_NEWIPC` 时先 `exit_sem(current)`(`kernel/fork.c:3347`)断开旧列表;两者互斥的原因见 [59-namespace.md](../process/59-namespace.md)。

### 6.3 调度器、等待/唤醒与信号返回值

睡眠用 `schedule_hrtimeout_range`(`kernel/time/sleep_timeout.c:260`),`exp == NULL` 时退化为 `schedule()`,带超时时用 hrtimer sleeper 并以 `current->timer_slack_ns` 作为 `delta`;唤醒统一走 `wake_q`(`include/linux/sched/wake_q.h:48(DEFINE_WAKE_Q)`、`kernel/sched/core.c:1175(wake_up_q)`),详见 [49-wait-queue.md](../sync/49-wait-queue.md)。`sem_lock` 的嵌套顺序与 `smp_load_acquire`/`smp_store_release` 配对见 [19-lock.md](../sync/19-lock.md)。

睡眠被信号打断时 `__do_semtimedop` 返回 `-EINTR` 而不是 `-ERESTARTSYS`,所以不会被透明重启;这与 futex 的 `-ERESTARTSYS` + restart_block 方案形成对比,见 [58-signal.md](../process/58-signal.md)、[10-syscall.md](../syscall/10-syscall.md)。

### 6.4 命名空间、sysctl 与 proc

每个 `ipc_namespace` 有自己的 `sem_ctls[4]` 与 `used_sems`(`include/linux/ipc_namespace.h:34`);`sem_exit_ns` 在命名空间销毁时调用 `free_ipcs`。`/proc/sysvipc/sem` 与 `kernel.sem` 的注册细节归 06 篇;proc 文件系统的一般机制见 [14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)。

### 6.5 与 futex / POSIX 信号量的对比

SysV 信号量是**内核对象**(有 key、权限、持久性,进程死后仍存在直到 `IPC_RMID`),支持一次操作多个信号量与 `SEM_UNDO`,代价是每次操作都要系统调用并进入上述锁模型;futex 与 POSIX 信号量把计数放在用户态内存,无竞争时不进内核,见 [53-futex.md](../sync/53-futex.md)。

### 6.6 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | IPC 整体架构 |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | 通用层:ipcget、ipcperms、idr 与 RCU |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | SysV 消息队列 |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | 本篇:SysV 信号量 |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | SysV 共享内存 |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | POSIX 消息队列 |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、sysctl、ipc(2) 多路复用与 compat |

## 7. 参考资料

- `Documentation/filesystems/proc.rst:792`:`/proc/sysvipc` 条目(msg、sem、shm)。
- `Documentation/userspace-api/unshare.rst:283`:`unshare(CLONE_SYSVSEM)` 相关说明。
- `Documentation/admin-guide/sysctl/kernel.rst:664`(`sem_next_id`)、`arch/x86/entry/syscalls/syscall_64.tbl:76`–`78`、`arch/x86/entry/syscalls/syscall_64.tbl:232`:`semget`/`semop`/`semctl`/`semtimedop` 的 64 位系统调用号。
- `ipc/sem.c:1`–`66` 的文件头注释:作者、用户可见行为与内部设计要点(可扩展性、唤醒算法、undo 存储)。
- `man 2 semget`、`man 2 semop`、`man 2 semctl`、`man 5 proc`、`man 1 ipcs`;SUS/XSI semaphore 定义(semncnt/semzcnt、SETVAL 清空 semadj、undo 语义)。
- 本仓库相关文档:[01-ipc-common.md](./01-ipc-common.md)、[06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[53-futex.md](../sync/53-futex.md)、[04-process.md](../process/04-process.md)。
