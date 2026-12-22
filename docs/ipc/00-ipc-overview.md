# 00 IPC 整体架构

> **对应源码**:`ipc/`(`util.c`、`util.h`、`namespace.c`、`ipc_sysctl.c`、`syscall.c`、`compat.c`、`msg.c`、`msgutil.c`、`sem.c`、`shm.c`、`mqueue.c`、`mq_sysctl.c`)、`include/linux/ipc.h`、`include/linux/ipc_namespace.h`、`include/linux/msg.h`、`include/linux/sem.h`、`include/linux/sem_types.h`、`include/linux/shm.h`、`include/uapi/linux/ipc.h`、`include/uapi/linux/msg.h`、`include/uapi/linux/sem.h`、`include/uapi/linux/shm.h`、`include/uapi/linux/mqueue.h`
> **内核版本**:v7.3.9

## 1. 概述

IPC(inter-process communication,进程间通信)子系统要解决的问题是:**让互不相关的进程之间能够交换数据、同步动作、共享内存,并且这套机制有统一的命名(key/标识符)、统一的权限模型和可隔离的命名空间**。Linux 把历史上形成的两套接口放在 `ipc/` 下:**System V IPC**(消息队列 `msgget`/`msgsnd`/`msgrcv`/`msgctl`,信号量 `semget`/`semop`/`semtimedop`/`semctl`,共享内存 `shmget`/`shmat`/`shmdt`/`shmctl`,以及老式 `ipc(2)` 多路复用器)和 **POSIX 消息队列**(`mq_open`/`mq_unlink`/`mq_timedsend`/`mq_timedreceive`/`mq_notify`/`mq_getsetattr`,实现为一个伪文件系统 mqueuefs)。POSIX 信号量与 POSIX 共享内存不在这里:前者由用户态基于 futex 实现,后者是 tmpfs 上的普通文件加 `mmap(2)`。

`ipc/` 本身约 9600 行 C 代码(11 个 `.c` 文件,最大的是 `sem.c` 2484 行、`shm.c` 1866 行、`mqueue.c` 1686 行),加上 `ipc/util.h` 与 `include/linux/ipc*.h`、`include/uapi/linux/{ipc,msg,sem,shm,mqueue}.h` 等约 780 行头文件。它在内核中的位置是:

- **向上**:38 个 `SYSCALL_DEFINE*`/`COMPAT_SYSCALL_DEFINE*`(含 old/compat/_time64 变体),都收敛到一组 `ksys_*()` 内部函数供 `ipc(2)` 复用;`/proc/sysvipc/{msg,sem,shm}` 的观测接口;`/dev/mqueue` 下的 mqueuefs;每命名空间一组 sysctl(`kernel.*`、`fs.mqueue.*`)。
- **向下**:SysV 共享内存把每个段实现为一个 shmem 或 hugetlbfs 文件,经 `mmap(2)` 映射,缺页交给 shmem/hugetlb;消息队列(两套)的消息体用 `kmalloc` 分段存储;信号量与消息队列的阻塞用等待队列 + hrtimer;POSIX MQ 的 `SIGEV_THREAD` 通知经 netlink 发出。
- **横向**:所有对象共享同一套通用层(`struct kern_ipc_perm` 权限头 + `struct ipc_ids` 标识符表 + `ipcget()`/`ipcctl_obtain_check()` 等),都受 `struct ipc_namespace` 容器化,与进程生命周期(fork 时的 undo 列表、exit 时的 `exit_sem`/`exit_shm`)和 RCU 引用计数紧密耦合。

本篇是 `docs/ipc/` 系列的总览:给出分层结构、三条主干旅程(消息收发、共享内存映射、POSIX 队列收发)、核心对象与所有权关系、`*get`/`*ctl` 的通用决策、三类 SysV 对象的生命周期对比、初始化与控制面、目录地图,以及各子模块的索引;每个子模块的细节在 01–06 篇展开。

### 1.1 分层架构

```mermaid
flowchart TD
    U["用户态进程 / glibc<br/>System V: msgget/msgsnd/msgrcv/msgctl、semget/semop/semtimedop/semctl、shmget/shmat/shmdt/shmctl、ipc(2)<br/>POSIX: mq_open/mq_unlink/mq_timedsend/mq_timedreceive/mq_notify/mq_getsetattr"]
    S["系统调用入口 ipc/syscall.c、各 *ctl 的 old/compat 变体<br/>ksys_ipc 多路复用、ksys_msgctl/ksys_semctl/ksys_shmctl、compat_ksys_*"]
    O["三类 SysV 对象 ipc/msg.c、ipc/sem.c、ipc/shm.c(+ msgutil.c)<br/>msg_queue / sem_array / shmid_kernel<br/>消息分段、原子 semop 与排队唤醒、段文件与 attach 计数"]
    M["POSIX 消息队列 ipc/mqueue.c、ipc/mq_sysctl.c<br/>mqueuefs 伪文件系统、优先级消息树、等待队列、异步通知"]
    C["通用层 ipc/util.c、util.h<br/>kern_ipc_perm、ipc_ids(idr + seq + key 哈希)、ipcget、ipcperms、RCU 引用、ctl 公共检查、/proc/sysvipc"]
    N["命名空间与控制面 ipc/namespace.c、ipc/ipc_sysctl.c<br/>struct ipc_namespace、每 ns sysctl、nsfs 接口、释放工作"]
    X["下游:等待队列/hrtimer、RCU/idr/rhashtable、shmem/hugetlbfs 文件与 mmap、ucounts/RLIMIT、netlink(SIGEV_THREAD)、audit/LSM"]
    U --> S --> O
    S --> M
    O --> C
    M --> C
    C --> N
    O --> X
    M --> X
    C --> X
```

| 层 | 职责 | 代表文件 | 本系列文档 |
| -- | ---- | -------- | ---------- |
| 通用层 | `struct kern_ipc_perm` 权限头、`struct ipc_ids` 标识符表(idr + 序列号 + key 哈希)、`ipcget()` 两条路径、`ipcperms()`、RCU 引用计数、`ipcctl_obtain_check()`、`/proc/sysvipc/*` | `ipc/util.c`、`ipc/util.h`、`include/linux/ipc.h` | [01-ipc-common.md](./01-ipc-common.md) |
| SysV 消息队列 | `struct msg_queue`、`msg_msg`/`msg_msgseg` 分段存储、`msgsnd`/`msgrcv` 的阻塞与 pipelined 投递、`msgctl` | `ipc/msg.c`、`ipc/msgutil.c` | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) |
| SysV 信号量 | `struct sem_array`/`struct sem`、多对象操作的锁模型(complex mode)、`semop` 的排队/唤醒算法、`SEM_UNDO` | `ipc/sem.c` | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) |
| SysV 共享内存 | 段 = shmem/hugetlbfs 文件、`shmat` 映射、attach 计数与延迟销毁、`SHM_LOCK`、`shmctl` | `ipc/shm.c`、`mm/shmem.c`、`fs/hugetlbfs/inode.c` | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) |
| POSIX 消息队列 | mqueuefs、`struct mqueue_inode_info`、优先级消息树、`mq_timedsend/receive`、`mq_notify` | `ipc/mqueue.c`、`ipc/mq_sysctl.c` | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) |
| 命名空间与控制面 | `struct ipc_namespace` 的创建/释放、nsfs 接口、每 ns sysctl、`ipc(2)` 多路复用与 compat | `ipc/namespace.c`、`ipc/ipc_sysctl.c`、`ipc/syscall.c`、`ipc/compat.c` | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) |

**一个贯穿 IPC 的约定**:每类对象的私有结构的第一个成员都是 `struct kern_ipc_perm`(`include/linux/ipc.h:12(kern_ipc_perm)`:锁、`id`、`key`、属主/组、`mode`、`seq`、`security`、RCU 头与引用计数),通用层只认这个头 —— 查找、权限、审计、`IPC_SET`、`IPC_RMID`、`/proc` 遍历都在它上面做;各类对象通过 `container_of` 取回自己的结构,再由 `struct ipc_ops`(getnew/associate/more_checks)把差异注入 `ipcget()`。这是三套 SysV 对象能用一份 `ipcget()`/`ipcctl_obtain_check()` 代码的根本原因。

### 1.2 三条主干旅程

**旅程 A:SysV 消息队列的"创建 → 发送 → 接收"**

```text
msgget(key, IPC_CREAT|0600)                                ipc/msg.c:315(SYSCALL_DEFINE2)
  └─ ksys_msgget()                :298 → ipcget()          ipc/util.c:670
       └─ ipcget_public()         :397   down_write(&ids->rwsem);ipc_findkey() :172(key → rhashtable)
            ├─ key 不存在 + IPC_CREAT → msg_ops.getnew = newque()  ipc/msg.c:144
            │     └─ ipc_addid()  ipc/util.c:278   idr_alloc_cyclic + seq + 插入 key_ht
            └─ key 已存在 → more_checks/associate → ipc_check_perms() :365 → ipcperms() :553
msgsnd(msqid, msgp, msgsz, msgflg)                         ipc/msg.c:971(SYSCALL_DEFINE4)
  └─ ksys_msgsnd() :961 → do_msgsnd()  :848
       ├─ load_msg()             ipc/msgutil.c:93   按 msg_msg + msg_msgseg 分段拷入
       ├─ msg_fits_inqueue()     ipc/msg.c:187      q_cbytes/q_qnum 上限
       ├─ 有接收者在等:pipelined_send() :816 直接交给第一个匹配的 msg_receiver
       └─ 否则挂到 q_messages,更新 q_cbytes/q_qnum/q_lspid
msgrcv(msqid, msgp, msgsz, msgtyp, msgflg)                 ipc/msg.c:1270(SYSCALL_DEFINE5)
  └─ ksys_msgrcv() :1264 → do_msgrcv() :1098
       ├─ convert_mode() / testmsg() / find_msg()   :1002 / :794 / :1074   按类型匹配
       ├─ 找到:do_msg_fill() :1026 → store_msg()  ipc/msgutil.c:159 → free_msg() :178
       └─ 没有:作为 msg_receiver 挂到 q_receivers,等 pipelined_send()/ss_wakeup() :212
```

**旅程 B:SysV 共享内存的"创建 → 映射 → 缺页 → 解除"**

```text
shmget(key, size, IPC_CREAT|0600)                          ipc/shm.c:847(SYSCALL_DEFINE3)
  └─ ksys_shmget() :828 → ipcget() → shm_ops.getnew = newseg()  :702
       ├─ shmem_kernel_file_setup("SYSV%08x", ...) 或 hugetlb_file_setup()   → struct file
       ├─ ipc_addid()            ipc/util.c:278
       └─ file_inode(file)->i_ino = id;挂到 current->sysvshm.shm_clist
shmat(shmid, shmaddr, shmflg)                              ipc/shm.c:1679(SYSCALL_DEFINE3)
  └─ do_shmat()  :1504
       ├─ shm_obtain_object_check() :177 → shm_lock() :191 → shm_mmap() :593
       │     └─ vma->vm_ops = shm_vm_ops(转发 shmem/hugetlb 的 vm_ops);vm_file = 文件克隆
       ├─ do_mmap()/vm_mmap_pgoff()  → VMA;shm_open() :302 → shm_nattch++
       └─ SHM_RND / SHM_REMAP / SHM_RDONLY / SHM_EXEC 的处理
访问时缺页 → shm_fault() :540 → shmem/hugetlb 的 fault
shmdt(shmaddr)                                             ipc/shm.c:1820(SYSCALL_DEFINE1)
  └─ ksys_shmdt() :1714 → shm_close() :396 → shm_nattch--;shm_may_destroy() :356 → shm_destroy() :329
```

**旅程 C:POSIX 消息队列的"打开 → 发送 → 接收"**

```text
mq_open("/name", O_CREAT|O_WRONLY, 0600, &attr)           ipc/mqueue.c:936(SYSCALL_DEFINE4)
  └─ do_mq_open() :917 → prepare_open() :867 → mqueue_create_attr() :573   在 mqueuefs 上建 inode
mq_timedsend(mqd, msg, len, prio, timeout)                 :1239 → do_mq_timedsend() :1043
  ├─ msg_insert() :190     优先级 rb-tree + 同优先级 FIFO 链表
  ├─ pipelined_receive() :1027 / __do_notify() :784       有等待的接收者就直接交付并发通知
  └─ 队列满:wq_sleep() :715  在按 task->prio 排序的等待链上睡到 hrtimer 超时
mq_timedreceive(mqd, msg, len, &prio, timeout)             :1253 → do_mq_timedreceive() :1148
  └─ msg_get() :247;队列为空时同样 wq_sleep(),醒来后重试
```

三条旅程上的每一站都对应本系列的一篇文档;上面括号里的"文件:行号(函数)"都用 `rg -n` 核实过,可直接作为阅读入口。

### 1.3 核心对象一览

| 对象 | 定义位置 | 一句话职责 | 详见 |
| ---- | -------- | ---------- | ---- |
| `struct kern_ipc_perm` | `include/linux/ipc.h:12(kern_ipc_perm)` | 每个对象的权限头:`lock`、`deleted`、`id`、`key`、`uid/gid/cuid/cgid`、`mode`、`seq`、`security`、`khtnode`(key 哈希节点)、`rcu`、`refcount` | 01 |
| `struct ipc_ids` | `include/linux/ipc_namespace.h:18(ipc_ids)` | 一类对象的标识符表:`in_use`、`seq`、`rwsem`、`ipcs_idr`、`max_idx`/`last_idx`、`next_id`(CRIU)、`key_ht` | 01 |
| `struct ipc_params` / `struct ipc_ops` | `ipc/util.h:86(ipc_params)` / `:105(ipc_ops)` | `*get` 的参数(key/flg/size 或 nsems)与三类对象注入的回调(getnew/associate/more_checks) | 01 |
| `struct ipc_namespace` | `include/linux/ipc_namespace.h:31(ipc_namespace)` | 一个 IPC 容器:`ids[3]`、各类限额、mqueuefs 内部挂载 `mq_mnt`、两套 sysctl、`user_ns`/`ucounts`、`ns_common` | 06 |
| `struct msg_queue` | `ipc/msg.c:49(msg_queue)` | SysV 队列:`q_perm`、`q_messages`、`q_receivers`/`q_senders`、`q_cbytes`/`q_qnum`/`q_qbytes`、时间戳与 pid | 02 |
| `struct msg_msg` / `struct msg_msgseg` | `include/linux/msg.h:9(msg_msg)` / `ipc/msgutil.c:34(msg_msgseg)` | 一条消息(头 + 第一段数据)与后续分段链;SysV 与 POSIX MQ 共用 | 02/05 |
| `struct sem_array` / `struct sem` | `ipc/sem.c:114(sem_array)` / `:95(sem)` | 信号量集合与单个信号量(每缓存行一把锁 + 四条等待队列) | 03 |
| `struct sem_queue` | `ipc/sem.c:130(sem_queue)` | semop 等待节点(栈上分配,睡眠期间挂在集合级或单信号量级队列) | 03 |
| `struct sem_undo` / `struct sem_undo_list` | `ipc/sem.c:146(sem_undo)` / `:162(sem_undo_list)` | `SEM_UNDO` 的每进程调整量;`task_struct->sysvsem.undo_list` | 03 |
| `struct shmid_kernel` | `ipc/shm.c:53(shmid_kernel)` | 一个共享内存段:`shm_perm`、`shm_file`、`shm_nattch`、`shm_segsz`、创建者/最后操作者 pid、`shm_creator`/`shm_clist`、`mlock_ucounts` | 04 |
| `struct shm_file_data` | `ipc/shm.c:84(shm_file_data)` | 映射文件私有数据:`id`/`ns`/`file`/`vm_ops`,把 VMA 与段关联 | 04 |
| `struct mqueue_inode_info` | `ipc/mqueue.c:133(mqueue_inode_info)` | POSIX 队列:内嵌 `vfs_inode`,加消息树、`attr`、等待链、通知状态 | 05 |
| `struct ext_wait_queue` | `ipc/mqueue.c:126(ext_wait_queue)` | POSIX MQ 的等待节点(按 `task->prio` 排序,带 hrtimer、cookie、状态) | 05 |
| `struct posix_msg_tree_node` | `ipc/mqueue.c:60(posix_msg_tree_node)` | 一个优先级的 rb-tree 节点 + 该优先级的 FIFO 链表 | 05 |
| `struct mq_attr` | `include/uapi/linux/mqueue.h:28(mq_attr)` | 用户态属性:flags/maxmsg/msgsize/curmsgs | 05 |
| `struct sysv_sem` / `struct sysv_shm` | `include/linux/sem_types.h:7(sysv_sem)` / `include/linux/shm.h:13(sysv_shm)` | `task_struct` 中与 IPC 相关的两个字段:undo 列表、创建的 shm 段链表 | 03/04 |

### 1.4 v7.3.9 与"教科书内核"的命名差异

本仓库的 v7.3.9 相比常见的 5.15/6.x 资料有不少改名和重组。读源码时若按旧名 `rg` 不到,先查下面这张表(本篇只给结论,细节与源码依据见对应篇章;"旧名"一列来自常见资料,未在旧版源码树逐一核对):

| 旧名/旧说法 | v7.3.9 实际情况 | 所在篇 |
| ----------- | --------------- | ------ |
| `struct shmid_kernel` 在 `include/linux/shm.h` | 已移到 `ipc/shm.c:53`,成为私有结构;`include/linux/shm.h` 只剩 `struct sysv_shm` 与 `do_shmat()`/`exit_shm()` 原型 | 04 |
| `struct sem_array`/`struct sem`/`struct sem_queue`/`struct sem_undo` 在 `include/linux/sem.h` | 全部移到 `ipc/sem.c`(`:95`–`:162`);`include/linux/sem_types.h` 只有 `struct sysv_sem` | 03 |
| `struct msg_queue`/`struct msg_sender`/`struct msg_receiver` 在 `include/linux/msg.h` | 全部移到 `ipc/msg.c`(`:49`–`:88`);`include/linux/msg.h` 只剩 `struct msg_msg` | 02 |
| `init_ipc_ns` 在 `ipc/namespace.c` 或 `ipc/util.c` | 定义在 `ipc/msgutil.c:29`(同时被 SYSVIPC 与 POSIX_MQUEUE 编译),用 `NS_COMMON_INIT` 初始化 `ns_common` | 06 |
| `struct ipc_namespace.ids` 是三张独立的表(`msg_ids`/`sem_ids`/`shm_ids`) | 从旧版起就是 `ids[3]` 数组 + `IPC_SEM_IDS/IPC_MSG_IDS/IPC_SHM_IDS` 索引;本树各文件用 `shm_ids(ns)` 等宏(`ipc/shm.c:96`、`ipc/sem.c:169`、`ipc/msg.c:100`)访问 | 01/06 |
| 命名空间只有 `nsproxy` 引用计数 | 新增 v7.3.9 的"命名空间树"(`kernel/nstree.c`):`ns_common_init()`/`ns_tree_gen_id()`/`ns_tree_add_raw()`/`ns_tree_remove()`,nsfs 增加 `NS_GET_ID` 与 `listns(2)`(`kernel/nstree.c:751`);IPC ns 由 `ipc_ns_tree_init()`(`ipc/namespace.c:259`)注册 | 06 |
| `put_ipc_ns()` 直接 `queue_work(free_ipc_work)` | 改为 `ns_ref_put_and_lock(ns, &mq_lock)` + `llist` 批量投递,`free_ipc()` 先对 `mq_mnt` 做 `mnt_make_shorterm()` 再统一 `synchronize_rcu()` | 06 |
| 消息体 `alloc_msg()` 直接 `kmalloc` | 使用 `kmem_buckets *msg_buckets`(`ipc/msgutil.c:43`,`subsys_initcall(init_msg_buckets)` `:52`),按大小选择 hardened 的桶 | 02 |
| `hugetlb_file_setup()` 在 `mm/hugetlb.c` | 在 `fs/hugetlbfs/inode.c`;`newseg()` 直接调用它 | 04 |
| mqueuefs 用 `mount_ns()`/`init_fs_context` 的旧写法 | 用 `get_tree_keyed()` + `start_creating_noperm()`/`vfs_mkobj()`/`d_make_persistent()` 等 v7.3.9 的 VFS API;`sb->s_fs_info` 直接指向 ipc ns | 05 |
| `ipc(2)` 在所有架构可用 | 只有定义了 `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` 的架构编译 `ipc/syscall.c` 的 `SYSCALL_DEFINE6(ipc)`(x86-64 等不提供);`ksys_ipc()` 仍被 compat 层复用 | 06 |
| 没有 `ipc_mni_extend` | 启动参数 `ipcmni_extend` 把 `ipc_mni` 从 32768 扩到 2^24(`ipc/ipc_sysctl.c:326(ipc_mni_extend)`),id 的 seq 位数相应从 15 降到 8 | 01/06 |

## 2. 关键数据结构:IPC 的"全局骨架"

### 2.1 对象所有权关系

| 关系 | 建立 | 拆除 | 备注 |
| ---- | ---- | ---- | ---- |
| `task_struct → ipc_namespace` | `nsproxy->ipc_ns`:`copy_ipcs()`(`ipc/namespace.c:111`)在 `CLONE_NEWIPC` 时新建,否则共享 | `free_nsproxy()`(`kernel/nsproxy.c:68`)→ `put_ipc_ns()`(`ipc/namespace.c:202`) | 每任务通过 `current->nsproxy->ipc_ns` 找到限额与标识符表 |
| `ipc_namespace → ipc_ids[3]` | 静态初始化 `init_ipc_ns`;新 ns 在 `create_ipc_ns()`(`:39`)里经 `msg_init_ns()`/`sem_init_ns()`/`shm_init_ns()` 调 `ipc_init_ids()`(`ipc/util.c:115`) | `msg_exit_ns()`/`sem_exit_ns()`/`shm_exit_ns()` → `free_ipcs()`(`:127`) | `rwsem`/`idr`/`key_ht` 都在 `ipc_init_ids()` 里初始化 |
| `ipc_ids → kern_ipc_perm` | `ipc_addid()`(`ipc/util.c:278`):`refcount_set(1)`、`ipc_idr_alloc()`(`:202`)插入 idr 并分配 `seq`,`key != IPC_PRIVATE` 时再插入 `key_ht` | `ipc_rmid()`(`:497`):从 idr 与 key 哈希删除、`in_use--`、`deleted = true`;内存由 `ipc_rcu_putref()`(`:533`)在最后一个引用放下后 `call_rcu` 释放 | `deleted` 让 RCU 读者在无锁情况下识别"正在销毁"的对象 |
| `kern_ipc_perm → 类型对象` | `container_of(ipcp, struct msg_queue, q_perm)` / `struct sem_array` / `struct shmid_kernel` | 各类的 `*_rcu_free`(`msg_rcu_free()` `ipc/msg.c:128`、`sem_rcu_free()` `ipc/sem.c:323`、`shm_rcu_free()` `ipc/shm.c:229`) | 权限头在结构体首位,偏移固定 |
| `shmid_kernel → file` | `newseg()`(`ipc/shm.c:702`):`shmem_kernel_file_setup()`/`hugetlb_file_setup()` 创建未链接文件,`i_ino = id` | `shm_destroy()`(`:329`)`fput()`;最后一个引用放下后 tmpfs/hugetlbfs 自己回收页 | 段的"内容"就是文件的页缓存;`SHM_LOCK` 走 mlock 记账(`mlock_ucounts`) |
| `VMA → shmid_kernel` | `shm_mmap()`(`:593`):`vma->vm_file` 是文件克隆,`file->private_data` 指向 `shm_file_data{id, ns, file, vm_ops}` | `shm_close()`(`:396`):`shm_nattch--`,`shm_may_destroy()`(`:356`)决定是否 `shm_destroy()` | fork/split 出的每个 VMA 各算一次 attach |
| `msg_queue → msg_msg` | `load_msg()`(`ipc/msgutil.c:93`)分配并分段拷入;`do_msgsnd()`(`ipc/msg.c:848`)挂到 `q_messages` | `free_msg()`(`ipc/msgutil.c:178`)在接收方 `store_msg()` 后或 `expunge_all()`(`ipc/msg.c:249`)时释放 | 消息体不经过文件系统,纯 `kmalloc` |
| `task_struct → sem_undo_list` | `find_alloc_undo()`(`ipc/sem.c:1906`)第一次使用 `SEM_UNDO` 时创建 | `exit_sem()`(`:2335`,由 `do_exit` 调用 `kernel/exit.c:979`)按 `semadj[]` 反向调整后释放 | fork 时 `copy_semundo()`(`:2306`)决定共享(`CLONE_SYSVSEM`)还是新空表 |
| `task_struct → shmid_kernel` | `newseg()` 把段挂到 `current->sysvshm.shm_clist`(`task_lock` 下) | `exit_shm()`(`ipc/shm.c:445`,`kernel/exit.c:980`):创建者退出时处理孤儿段(`shm_rmid_forced`) | `shm_creator` 用于判断"创建者已死,`IPC_RMID` 被屏蔽"的旧语义 |
| `ipc_namespace → mqueuefs` | `mq_init_ns()`(`ipc/mqueue.c:1626`)→ `mq_create_mount()`(`:468`)`kern_mount` 一份 `ns->mq_mnt`;用户态 `mount -t mqueue` 经 `get_tree_keyed()` 共享同一个 superblock | `free_ipc_ns()`(`ipc/namespace.c:150`)`mntput(ns->mq_mnt)`;`put_ipc_ns()` 先 `mq_clear_sbinfo()`(`ipc/mqueue.c:1644`)切断 VFS 对 ns 的访问 | `sb->s_fs_info` 指向 ipc ns,`MQUEUE_I()` 从 inode 直接取回 ns |
| `ipc_namespace → sysctl` | `setup_ipc_sysctls()`(`ipc/ipc_sysctl.c:245`)/`setup_mq_sysctls()`(`ipc/mq_sysctl.c:117`)注册每 ns 的 `ctl_table_set` | `retire_ipc_sysctls()`(`:305`)/`retire_mq_sysctls()`(`:159`) | `/proc/sys` 按 `current->nsproxy->ipc_ns` 选择表(`set_lookup()` `ipc/ipc_sysctl.c:183`) |

### 2.2 标识符、key 与锁层次

```text
id(用户看到的 int)= seq(ipcmni_seq_shift 位)| idx(低 ipcmni_seq_shift 位)
                        └─ 每当 idr_alloc_cyclic 回绕(ids->last_idx)时 +1,防止旧 id 立即复用   ipc/util.c:202(ipc_idr_alloc)
key(IPC_PRIVATE = 0 除外)──rhashtable key_ht──▶ kern_ipc_perm.khtnode                     ipc/util.c:172(ipc_findkey)
IPCMNI = 1<<15(默认)或 1<<24(ipcmni_extend);seq 位 = 32 - 1 - shift(int 符号位不算)        ipc/util.h:9–:20、:82–:85
```

- **三把锁的层次**:`ids->rwsem`(写者:`*get` 创建、`IPC_SET`/`IPC_RMID` 等 `*ctl_down`、命名空间销毁)→ RCU 读侧(无锁查 idr)→ `ipcp->lock`(每个对象的自旋锁,保护对象自身字段)。持有 `ipcp->lock` 时必须在 RCU 读侧内(`ipc_lock_object()`/`ipc_unlock()`,`ipc/util.h:202`–`:235`);`ipc_findkey()` 返回的对象已持锁。
- **引用计数**:RCU 读者通过 `ipc_rcu_getref()`(`ipc/util.c:528`)在持锁或 RCU 保护下把 `refcount` 从 0 以上加一;放下时 `ipc_rcu_putref()` 在归零时 `call_rcu`。`deleted` 为真的对象不能再 getref。
- **权限**:`ipcperms()`(`:553`)按 `cuid/uid`(owner)、`cgid/gid`(group)、other 三档右移 `mode`,请求位来自 `msgflg & 0700` 等低 9 位;`CAP_IPC_OWNER` 在 ns 的 `user_ns` 内可绕过;最后交给 `security_ipc_permission()`。
- **seq 的意义**:对象被删除后 idx 会被 `idr_alloc_cyclic` 复用,但 seq 不同,旧的 id 立刻得到 `-EINVAL`(`ipc_checkid()`),避免"误操作到新对象"。

### 2.3 IPC 命名空间:容器视角

```text
struct ipc_namespace(include/linux/ipc_namespace.h:31)
├─ ids[3]                       IPC_SEM_IDS / IPC_MSG_IDS / IPC_SHM_IDS 各一张 ipc_ids
├─ sem_ctls[4] / used_sems      SEMMNI/SEMMSL/SEMMNS/SEMOPM 限额与已用信号量数
├─ msg_ctlmax/msg_ctlmnb/msg_ctlmni + percpu_msg_bytes/hdrs   消息队列限额与字节/头计数
├─ shm_ctlmax/shm_ctlall/shm_ctlmni/shm_tot/shm_rmid_forced    共享内存限额与已用页数
├─ mq_mnt/mq_queues_count/mq_queues_max/mq_msg_max/mq_msgsize_max/mq_msg_default/mq_msgsize_default
├─ ipc_set/ipc_sysctls, mq_set/mq_sysctls     两套每 ns sysctl
├─ user_ns / ucounts                           属主用户命名空间与层级配额
└─ ns(ns_common)                               引用计数、nsfs 句柄、命名空间树节点
```

创建一个新 ns(`create_ipc_ns()`,`ipc/namespace.c:39`)的顺序是:ucounts 配额(`inc_ipc_namespaces()`,`:29`)→ `ns_common_init()`/`ns_tree_gen_id()` → `mq_init_ns()`(mqueuefs 内部挂载)→ 两套 sysctl → `msg_init_ns()`/`sem_init_ns()`/`shm_init_ns()` → `ns_tree_add_raw()`;任一步失败按相反顺序回滚。释放(`put_ipc_ns()`,`:202`)经 `mq_lock` 与 VFS 侧竞争同步,`free_ipc()`(`:171`)批量 `mnt_make_shorterm()` 后统一 `synchronize_rcu()`,再 `free_ipc_ns()`(`:150`)。`CLONE_NEWIPC` 与 `CLONE_SYSVSEM` 互斥,因为 undo 列表是进程级资源(详见 06 篇 §3.3)。

## 3. 核心流程

### 3.1 初始化顺序

IPC 不在 `start_kernel()` 里直接初始化,而是靠 initcall 分级完成;`init_ipc_ns` 本身是静态定义的(`ipc/msgutil.c:29`),所以 initcall 只负责注册接口与 sysctl:

| initcall 级别 | 函数 | 位置 | 做什么 |
| ------------- | ---- | ---- | ------ |
| `subsys_initcall` | `init_msg_buckets()` | `ipc/msgutil.c:44`,注册于 `:52` | 创建消息体的 `kmem_buckets`(`msg_buckets`),供 `alloc_msg()` 按大小选桶 |
| `device_initcall` | `ipc_init()` | `ipc/util.c:90`,注册于 `:99` | `proc_mkdir("sysvipc")`;`sem_init()`/`msg_init()`/`shm_init()`(`ipc/sem.c:268`、`ipc/msg.c:1369`、`ipc/shm.c:156`)各自调用 `ipc_init_proc_interface()`(`ipc/util.c:138`)建 `/proc/sysvipc/{sem,msg,shm}` |
| `device_initcall` | `ipc_sysctl_init()` | `ipc/ipc_sysctl.c:315`,注册于 `:324` | 为 `init_ipc_ns` 注册 `kernel.*` sysctl(`setup_ipc_sysctls()`,`:245`) |
| `device_initcall` | `init_mqueue_fs()` | `ipc/mqueue.c:1649`,注册于 `:1686` | 创建 `mqueue_inode_cachep`、注册 `fs.mqueue.*` sysctl(`setup_mq_sysctls()`,`ipc/mq_sysctl.c:117`)、`register_filesystem(&mqueue_fs_type)`、`mq_init_ns(&init_ipc_ns)` 建 kern 挂载 |
| `pure_initcall` | `ipc_ns_tree_init()` | `ipc/namespace.c:259`,注册于 `:263` | `ns_tree_add(&init_ipc_ns)`:把初始 IPC ns 挂到 v7.3.9 的命名空间树(06 篇 §3.4) |

同一级别内按链接顺序执行(`ipc/Makefile`:`util.o` → … → `ipc_sysctl.o` → `mqueue.o` → …),`ipc_init()` 先于 `init_mqueue_fs()`,但两者没有真正的依赖:前者只建 proc 目录与 seq_file,后者只建 mqueuefs 与自己的 sysctl。

### 3.2 `*get` 的通用决策:`ipcget()`

```mermaid
flowchart TD
    A["semget/msgget/shmget(key, …, flg)"] --> B["ipcget(ns, ids, ops, params)  ipc/util.c:670"]
    B -->|key == IPC_PRIVATE| C["ipcget_new() :339<br/>down_write(rwsem) → ops->getnew()"]
    B -->|key != IPC_PRIVATE| D["ipcget_public() :397<br/>down_write(rwsem) → ipc_findkey() :172"]
    D -->|未找到| E{"flg & IPC_CREAT?"}
    E -->|否| F["-ENOENT"]
    E -->|是| G["ops->getnew()<br/>newque()/newary()/newseg()"]
    D -->|找到(已持 ipcp->lock)| H{"IPC_CREAT|IPC_EXCL?"}
    H -->|是| I["-EEXIST"]
    H -->|否| J["ops->more_checks() → ipc_check_perms() :365<br/>ipcperms() :553 + ops->associate()"]
    G --> K["ipc_addid() :278<br/>refcount=1 → ipc_idr_alloc() → key_ht 插入"]
    K --> L["返回 id = seq<<shift | idx"]
    J --> M["返回 ipcp->id"]
```

三类对象的差异只在 `struct ipc_ops`(`ipc/msg.c:301`、`ipc/sem.c:605`、`ipc/shm.c:831`):`getnew`(`newque()`/`newary()`/`newseg()`,最终都调 `ipc_addid()`)、`associate`(全部指向 LSM 钩子 `security_msg_queue_associate`/`security_sem_associate`/`security_shm_associate`,在 `ipc_check_perms()` 里调用)、`more_checks`(尺寸不能小于已有对象:`sem_more_checks()` `ipc/sem.c:591`、`shm_more_checks()` `ipc/shm.c:817`;消息队列没有,为 NULL)。

### 3.3 `*ctl` 的通用检查

`msgctl`/`semctl`/`shmctl` 的 `IPC_SET`/`IPC_RMID` 都先经过 `*ctl_down()`(`ipc/msg.c:401`、`ipc/sem.c:1601`、`ipc/shm.c:978`):`down_write(&ids->rwsem)` → `rcu_read_lock()` → `ipcctl_obtain_check()`(`ipc/util.c:719`,按 id 取对象并检查 `euid == cuid || uid || ns_capable(CAP_SYS_ADMIN)`)→ LSM 钩子 → `ipc_update_perm()`(`:684`,`IPC_SET` 时只改 `S_IRWXUGO` 位)或对象自己的 `IPC_RMID` 处理。只读命令(`IPC_STAT`/`*_INFO`)走 `*_obtain_object_check()` + `ipcperms()`,不需要 `rwsem` 写锁。各命令分发表见 02/03/04 篇。

### 3.4 三类 SysV 对象的生命周期对比

| 阶段 | 消息队列(`msg_queue`) | 信号量(`sem_array`) | 共享内存(`shmid_kernel`) |
| ---- | ---------------------- | --------------------- | ------------------------- |
| 创建 | `newque()`(`ipc/msg.c:144`):`kmalloc` + 队列限额 `msg_ctlmnb` | `newary()`(`ipc/sem.c:531`):按 `nsems` 分配 `sem[]`,检查 `used_sems` 不超 `SEMMNS` | `newseg()`(`ipc/shm.c:702`):检查 `shm_ctlmax`/`shm_ctlall`/`shm_tot`,创建 shmem/hugetlbfs 文件 |
| 使用 | `msgsnd`/`msgrcv`:链表 + 发送/接收等待队列 + pipelined 投递 | `semop`:原子增减、等待为零、`SEM_UNDO`;多对象锁 + complex mode | `shmat`→VMA;缺页交给 shmem/hugetlbfs;`SHM_LOCK` 锁页 |
| 阻塞 | 发送者在 `q_senders`(队列满),接收者在 `q_receivers`(队列空) | `sem_queue` 挂到集合级或单信号量级 `pending_alter/const`,hrtimer 超时 | 不阻塞(除非 mlock/shm_lock 的资源问题) |
| 删除 | `IPC_RMID` → `freeque()`(`ipc/msg.c:273`)立即删除:`expunge_all()` 唤醒所有等待者并丢弃消息 | `IPC_RMID` → `freeary()`(`ipc/sem.c:1143`)立即删除,等待者得到 `EIDRM`,`sem_undo` 标记 `un` | `IPC_RMID` → `shm_rmid()`(`ipc/shm.c:272`)只打 `SHM_DEST` 标记,最后一个 detach 时 `shm_destroy()`(`:329`)才释放页 |
| 与进程退出 | 无进程级状态 | `exit_sem()`(`:2335`)回滚 undo 并丢弃 undo 列表 | `exit_shm()`(`:445`)处理创建者退出后的孤儿段(`shm_rmid_forced` 决定是否强制标记) |
| `/proc/sysvipc/…` | `sysvipc_msg_proc_show()`(`ipc/msg.c:1341`) | `sysvipc_sem_proc_show()`(`ipc/sem.c:2449`) | `sysvipc_shm_proc_show()`(`ipc/shm.c:1826`) |

POSIX 消息队列则是另一种模型:队列是 mqueuefs 上的 inode,生命周期由 inode 的链接计数与打开计数决定(`mqueue_evict_inode()`,`ipc/mqueue.c:512`),`mq_unlink` 后仍有打开的描述符时队列继续存在直到最后一个 `close`(05 篇 §3.2)。

### 3.5 控制面:用户态如何配置与观测 IPC

```mermaid
flowchart LR
    U["应用 / ipcs / ipcrm / systemd mount -t mqueue"]
    S1["sysctl kernel.*<br/>shmmax shmall shmmni shm_rmid_forced<br/>msgmax msgmni auto_msgmni msgmnb sem<br/>sem_next_id msg_next_id shm_next_id(CRIU)"]
    S2["sysctl fs.mqueue.*<br/>queues_max msg_max msgsize_max msg_default msgsize_default"]
    P["/proc/sysvipc/{msg,sem,shm}<br/>(seq_file,按当前 ipc ns)"]
    M["/dev/mqueue/*<br/>(mqueuefs:每个队列一个文件,可 ls/stat/cat)"]
    B["启动参数 ipcmni_extend"]
    U --> S1 --> N["ipc_namespace 限额"]
    U --> S2 --> N
    U --> P
    U --> M
    U --> B
```

- **sysctl 是每命名空间一份**:`ipc_sysctls[]`(`ipc/ipc_sysctl.c:76`)与 `mq_sysctls[]`(`ipc/mq_sysctl.c:23`)是模板,`setup_ipc_sysctls()`/`setup_mq_sysctls()` 为每个 ns 复制一份并登记 `ctl_table_set`;`/proc/sys` 的读取按 `current->nsproxy->ipc_ns` 选择表(`set_lookup()`,`ipc/ipc_sysctl.c:183`),权限按 ns 根用户换算(`ipc_permissions()`,`:206`)。文档:`Documentation/admin-guide/sysctl/kernel.rst:648`(msgmax/msgmnb/msgmni)、`:1350`(shmall)、`:1368`(shmmax)、`:1384`(shm_rmid_forced)、`:74`(auto_msgmni)。
- **`auto_msgmni`**:`msgmni` 随低内存大小自动重算(`proc_ipc_auto_msgmni()`,`ipc/ipc_sysctl.c:36`,内存热插拔通知时更新),写 `auto_msgmni=0` 后才能手动设置 `msgmni`。
- **`/proc/sysvipc/*`**:`ipc_init_proc_interface()` 建的 seq_file 按 `ids` 遍历(`sysvipc_find_ipc()`,`ipc/util.c:797`),每行一个对象,显示 key/id/权限/大小/最后操作者等。
- **`/dev/mqueue`**:mqueuefs 没有内核自动挂载,由用户态 `mount -t mqueue mqueue /dev/mqueue`;`mount` 经 `get_tree_keyed()` 复用 ns 的 kern 挂载 superblock,因此不同 mount ns 看到的是同一个 ipc ns 的队列(05 篇 §3.1)。
- **启动参数**:`ipcmni_extend`(`ipc_mni_extend()` `ipc/ipc_sysctl.c:326`)把 `ipc_mni` 从 32768 扩到 2^24,代价是 id 中 seq 位数减少(01 篇 §3.2)。
- **审计与安全**:每个对象都有 `security` 指针(LSM:`security_msg_msg_alloc`/`security_sem_alloc`/`security_shm_alloc` 等),`ipcperms()` 末尾调用 `security_ipc_permission()`;`audit_ipc_obj()`/`audit_ipc_set_perm()` 在 `ipcperms()`/`ipcctl_obtain_check()` 中触发。

### 3.6 目录地图

| 文件 | 行数 | 主题 | 详见 |
| ---- | ---- | ---- | ---- |
| `ipc/util.c` | 928 | 通用层:`ipc_init_ids`/`ipc_addid`/`ipc_rmid`/`ipcget*`/`ipcperms`/`ipcctl_obtain_check`/RCU 引用/`/proc/sysvipc` seq_file | 01 |
| `ipc/util.h` | 292 | `struct ipc_params`/`ipc_ops`、`IPCMNI*` 宏、`ipc_lock_object` 等内联、compat 原型 | 01 |
| `ipc/namespace.c` | 264 | `create_ipc_ns`/`copy_ipcs`/`put_ipc_ns`/`free_ipc*`、nsfs 操作、命名空间树 | 06 |
| `ipc/ipc_sysctl.c` | 334 | `kernel.*` 每 ns sysctl、`auto_msgmni`、`ipcmni_extend` | 06 |
| `ipc/mq_sysctl.c` | 167 | `fs.mqueue.*` 每 ns sysctl | 05/06 |
| `ipc/syscall.c` | 211 | `ipc(2)` 多路复用:`ksys_ipc`/`compat_ksys_ipc` | 06 |
| `ipc/compat.c` | 82 | `compat_ipc_perm`/`compat_ipc64_perm` 的双向转换 | 06 |
| `ipc/msg.c` | 1376 | SysV 消息队列 | 02 |
| `ipc/msgutil.c` | 193 | `msg_msg` 的分配/拷入/拷出/释放、`init_ipc_ns` 定义、`msg_buckets` | 02 |
| `ipc/sem.c` | 2484 | SysV 信号量、`SEM_UNDO` | 03 |
| `ipc/shm.c` | 1866 | SysV 共享内存、`shm_vm_ops` | 04 |
| `ipc/mqueue.c` | 1686 | POSIX 消息队列与 mqueuefs | 05 |
| `include/linux/ipc.h` | 31 | `struct kern_ipc_perm` | 01 |
| `include/linux/ipc_namespace.h` | 218 | `struct ipc_ids`、`struct ipc_namespace`、`init_ipc_ns`、`DFLT_*` 常量 | 01/06 |
| `include/linux/{msg,sem,shm}.h`、`sem_types.h` | 18 + 28 + 40 + … | `struct msg_msg`、`struct sysv_sem`/`sysv_shm`、原型 | 02–04 |
| `include/uapi/linux/{ipc,msg,sem,shm,mqueue}.h` | 82 + 90 + 94 + 108 + 56 | 用户态 ABI:`ipc_perm`/`ipc64_perm`、`IPC_*` 命令、`msqid_ds`/`msginfo`、`semid_ds`/`seminfo`/`sembuf`、`shmid_ds`/`shminfo`/`shm_info`、`mq_attr`/`sigevent` | 全系列 |

(行数为 v7.3.9 的 `wc -l`,仅作参考。)

## 4. 关键代码走读

### 4.1 `ipc/util.c:278(ipc_addid)` —— 所有对象进入标识符表的必经之路

```c
int ipc_addid(struct ipc_ids *ids, struct kern_ipc_perm *new, int limit)
{
	kuid_t euid;
	kgid_t egid;
	int idx, err;
	/* 1) Initialize the refcount so that ipc_rcu_putref works */
	refcount_set(&new->refcount, 1);
	if (limit > ipc_mni)
		limit = ipc_mni;
	if (ids->in_use >= limit)			/* 限额:msg_ctlmni/sem_ctls[0]/shm_ctlmni */
		return -ENOSPC;
	idr_preload(GFP_KERNEL);
	spin_lock_init(&new->lock);
	rcu_read_lock();
	spin_lock(&new->lock);

	current_euid_egid(&euid, &egid);
	new->cuid = new->uid = euid;	/* 创建者即属主 */
	new->gid = new->cgid = egid;
	new->deleted = false;

	idx = ipc_idr_alloc(ids, new);
	idr_preload_end();
	/* ... key != IPC_PRIVATE 时 rhashtable_insert_fast(&ids->key_ht, ...);
	 * 失败则 idr_remove + deleted = true ... */
	ids->in_use++;
	if (idx > ids->max_idx)
		ids->max_idx = idx;
	return idx;
}
```

- 调用者(`newque()`/`newary()`/`newseg()`)持 `ids->rwsem` 写锁,并已填好 `new->key`/`mode`/类型字段;`ipc_addid()` 负责"通用部分":引用计数、属主、锁、idr 槽位与序列号、key 哈希、限额(`limit` 是 `msg_ctlmni`/`sem_ctls[0]`/`shm_ctlmni`)。
- 返回时对象**已持 `ipcp->lock` 且在 RCU 读侧内**;调用者完成类型相关的后续初始化(例如共享内存的 `file`、`shm_clist`)后用 `ipc_unlock_object()` + `rcu_read_unlock()` 释放。
- `ipc_idr_alloc()`(`:202`)的注释说明了为什么"seq 先于 idr 发布、id 后于 idr 发布":对象一进入 idr 就能被无锁读者看到,所以进入前必须完全初始化;失败时必须走完整的拆除序列(`deleted = true` → `ipc_rcu_putref()`)。

### 4.2 `ipc/util.c:397(ipcget_public)` —— `IPC_CREAT`/`IPC_EXCL` 的语义

```c
	down_write(&ids->rwsem);
	ipcp = ipc_findkey(ids, params->key);
	if (ipcp == NULL) {
		/* key not used */
		if (!(flg & IPC_CREAT))
			err = -ENOENT;
		else
			err = ops->getnew(ns, params);
	} else {
		/* ipc object has been locked by ipc_findkey() */

		if (flg & IPC_CREAT && flg & IPC_EXCL)
			err = -EEXIST;
		else {
			err = 0;
			if (ops->more_checks)
				err = ops->more_checks(ipcp, params);
			if (!err)
				err = ipc_check_perms(ns, ipcp, ops, params);
		}
		ipc_unlock(ipcp);
	}
	up_write(&ids->rwsem);
```

- 这里一律取 `rwsem` **写**锁:读锁不可升级,而查找失败后很可能要创建;所有 `*get` 因此是串行的,但对象一旦存在,后续的 `*ctl`/收发只用 RCU + `ipcp->lock`。
- `ipc_findkey()`(`:172`)返回时已持 `ipcp->lock`,所以 `more_checks`/`ipc_check_perms` 看到的是稳定对象;错误路径也必须 `ipc_unlock()`。
- `ipc_check_perms()`(`:365`)成功时返回 `ipcp->id` 而不是 0,于是 `*get` 两种结果(新建/已有)对调用者而言都是"返回 id"。

### 4.3 `ipc/util.c:553(ipcperms)` —— 三档权限位与 capability

```c
int ipcperms(struct ipc_namespace *ns, struct kern_ipc_perm *ipcp, short flag)
{
	kuid_t euid = current_euid();
	int requested_mode, granted_mode;

	audit_ipc_obj(ipcp);
	requested_mode = (flag >> 6) | (flag >> 3) | flag;
	granted_mode = ipcp->mode;
	if (uid_eq(euid, ipcp->cuid) ||
	    uid_eq(euid, ipcp->uid))
		granted_mode >>= 6;
	else if (in_group_p(ipcp->cgid) || in_group_p(ipcp->gid))
		granted_mode >>= 3;
	/* is there some bit set in requested_mode but not in granted_mode? */
	if ((requested_mode & ~granted_mode & 0007) &&
	    !ns_capable(ns->user_ns, CAP_IPC_OWNER))
		return -1;

	return security_ipc_permission(ipcp, flag);
}
```

- `flag` 的低 9 位(`S_IRWXUGO`)被折叠成"请求哪些权限位",与对象的 owner/group/other 三档中合适的一档比较;只要有一位不满足就返回 `-1`,调用者翻译成 `-EACCES`。
- `cuid`(创建者)与 `uid`(当前属主)都算 owner,`cgid` 与 `gid` 都算 group —— 这是 `IPC_SET` 改过属主之后创建者仍能访问的历史语义。
- `CAP_IPC_OWNER` 只在对象所属 ipc ns 的 `user_ns` 里有效;最后交给 LSM 的 `security_ipc_permission()`。

### 4.4 `ipc/util.c:533(ipc_rcu_putref)` —— 延迟释放

```c
void ipc_rcu_putref(struct kern_ipc_perm *ptr,
			void (*func)(struct rcu_head *head))
{
	if (!refcount_dec_and_test(&ptr->refcount))
		return;

	call_rcu(&ptr->rcu, func);
}
```

- IPC 对象的释放永远是"最后一个引用放下 → `call_rcu`":因为无锁读者(`ipc_obtain_object_idr()`,`:626`)可能正拿着指针还没来得及 `ipc_rcu_getref()`;RCU 宽限期保证它们在对象释放前已经退出读侧并看到 `deleted`。
- 三类对象分别传 `msg_rcu_free`/`sem_rcu_free`/`shm_rcu_free`;它们先释放类型资源(消息链表、`sem[]`、文件引用)再 `kfree` 对象。
- 与 `deleted` 的配合:`ipc_rmid()` 先置 `deleted = true`,`ipc_rcu_getref()`(`:528`)只做 `refcount_inc_not_zero`,读者拿到 `deleted` 对象后会因 `ipc_valid_object()` 为假而放弃。

### 4.5 `ipc/syscall.c:20(ksys_ipc)` —— 老式 `ipc(2)` 的分发

```c
	version = call >> 16; /* hack for backward compatibility */
	call &= 0xffff;

	switch (call) {
	case SEMOP:
		return ksys_semtimedop(first, (struct sembuf __user *)ptr,
				       second, NULL);
	/* ... SEMTIMEDOP / SEMGET / SEMCTL ... */
	case MSGRCV:
		switch (version) {
		case 0: {
			struct ipc_kludge tmp;
			/* ... copy_from_user(&tmp, ptr, sizeof(tmp)) ... */
			return ksys_msgrcv(first, tmp.msgp, second,
					   tmp.msgtyp, third);
		}
		default:
			return ksys_msgrcv(first,
					   (struct msgbuf __user *) ptr,
					   second, fifth, third);
		}
	/* ... MSGSND / MSGGET / MSGCTL / SHMAT / SHMDT / SHMGET / SHMCTL ... */
	}
```

- `ipc(2)` 只在定义了 `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` 的架构(32 位 x86、arm、mips 等)上作为系统调用存在,它把 6 个参数塞进一个调用号:高 16 位是版本(`IPC_64` 与否),低 16 位是 `SEMOP`/`MSGRcv` 等子命令;`version == 0` 的 `MSGRcv` 用 `struct ipc_kludge` 传递消息指针与类型(历史包袱)。
- 现代 64 位架构直接提供独立的 `msgget`/`semop`/…,不编译这段代码;但 `ksys_ipc()` 仍是 `compat_ksys_ipc()`(`:130`)的基础,`ksys_*()` 内部函数被所有变体共享。

## 5. 配置与开关

### 5.1 Kconfig 总览

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_SYSVIPC` | `init/Kconfig:475` | 编译 `util.o`/`msgutil.o`/`msg.o`/`sem.o`/`shm.o`/`syscall.o`(`ipc/Makefile`);关闭后 `include/linux/{msg,shm}.h` 只剩 stub,`do_shmat()` 返回 `-ENOSYS` |
| `CONFIG_SYSVIPC_SYSCTL` | `init/Kconfig:490`,默认 y | `ipc_sysctl.o`;`ipc_mni`/`ipc_mni_shift` 变为运行期变量 |
| `CONFIG_SYSVIPC_COMPAT` | `init/Kconfig:496`,`def_bool y` | `compat.o`:`compat_ipc_perm` 的转换 |
| `CONFIG_POSIX_MQUEUE` | `init/Kconfig:500`,依赖 `NET`(SIGEV_THREAD 需要 netlink) | `mqueue.o`(+ `msgutil.o`);`init_ipc_ns` 因此定义在 `msgutil.c` |
| `CONFIG_POSIX_MQUEUE_SYSCTL` | `init/Kconfig:516` | `mq_sysctl.o` |
| `CONFIG_IPC_NS` | `init/Kconfig:1443`,依赖 `SYSVIPC || POSIX_MQUEUE` | `namespace.o`;关闭后 `copy_ipcs()` 对 `CLONE_NEWIPC` 返回 `-EINVAL` |
| `CONFIG_CHECKPOINT_RESTORE` | `init/Kconfig:1483` | `ids->next_id`(`*_next_id` sysctl)、`MSG_COPY`、`copy_msg()`、sem/shm 的 `*_STAT_ANY` 细节 |
| `CONFIG_PROC_FS` | — | `/proc/sysvipc/*`(`ipc_init_proc_interface()` 否则为空宏) |
| `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` / `CONFIG_ARCH_WANT_OLD_COMPAT_IPC` | 架构 Kconfig | 是否编译 `ipc(2)`(`ipc/syscall.c`)及其 compat 变体 |
| `CONFIG_COMPAT` / `CONFIG_COMPAT_32BIT_TIME` | — | `*_time32`、`compat_old_timespec32` 变体(`mq_timedsend_time32` 等,`ipc/mqueue.c:1563`–`:1578`) |

### 5.2 sysctl、启动参数与 proc

- **`kernel.*`**(`ipc/ipc_sysctl.c:76` 的 `ipc_sysctls[]`):`shmmax`、`shmall`、`shmmni`、`shm_rmid_forced`、`msgmax`、`msgmni`、`auto_msgmni`、`msgmnb`、`sem`(四个值:SEMMNI/SEMMSL/SEMMNS/SEMOPM)、`sem_next_id`/`msg_next_id`/`shm_next_id`(CRIU)。
- **`fs.mqueue.*`**(`ipc/mq_sysctl.c:23` 的 `mq_sysctls[]`):`queues_max`、`msg_max`、`msgsize_max`、`msg_default`、`msgsize_default`。
- **启动参数**:`ipcmni_extend`(`ipc/ipc_sysctl.c:326`)。
- **`/proc/sysvipc/{msg,sem,shm}`**:`ipc_init_proc_interface()`(`ipc/util.c:138`)创建的 seq_file。
- **tracepoint**:IPC 没有专属 tracepoint(`include/trace/events/` 下无 ipc/msg/sem/shm 相关文件);审计通过 `audit_ipc_obj()`/`audit_ipc_set_perm()` 完成。

## 6. 与其他模块的交互

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | 整体架构(本篇) |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | IPC 通用层:`kern_ipc_perm`、`ipc_ids`、id/seq/key、`ipcget`、`ipcperms`、RCU 引用、`*ctl` 公共检查、`/proc/sysvipc` |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | System V 消息队列:msgget/msgsnd/msgrcv/msgctl,`msg_msg` 分段,pipelined 投递 |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | System V 信号量:多对象锁模型、排队/唤醒算法、`SEM_UNDO`、semctl |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | System V 共享内存:shmem/hugetlbfs 文件、shmat/shmdt、attach 计数与延迟销毁、SHM_LOCK |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | POSIX 消息队列:mqueuefs、优先级消息树、阻塞收发、mq_notify |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、每 ns sysctl、`ipc(2)` 多路复用与 compat |

### 6.2 与其他子系统的关系

| 子系统 | 接口 | 说明 | 相关文档 |
| ------ | ---- | ---- | -------- |
| 系统调用机制 | `SYSCALL_DEFINE*`、`COMPAT_SYSCALL_DEFINE*`、`ksys_*()` 内部函数 | 约 40 个入口共享内部函数;`ipc(2)` 复用 `ksys_*` | [10-syscall.md](../syscall/10-syscall.md)、[09-user-kernel.md](../syscall/09-user-kernel.md) |
| 进程生命周期 | `copy_semundo()`(fork)、`exit_sem()`/`exit_shm()`(`do_exit`,`kernel/exit.c:979`–`:980`)、`CLONE_SYSVSEM` | undo 列表与 shm 段创建者链表是进程级状态 | [04-process.md](../process/04-process.md)、[06-task-struct.md](../process/06-task-struct.md) |
| 命名空间 | `copy_ipcs()`/`put_ipc_ns()`(`kernel/nsproxy.c:112`/`:68`)、nsfs、`kernel/nstree.c` | IPC ns 的创建/释放与 nsfs 句柄 | [59-namespace.md](../process/59-namespace.md) |
| 凭证与能力 | `ipcperms()`、`CAP_IPC_OWNER`/`CAP_SYS_ADMIN`、`security_ipc_permission()` | 权限三档 + capability + LSM | [61-cred.md](../process/61-cred.md) |
| 等待队列与定时器 | `TASK_INTERRUPTIBLE` 睡眠、hrtimer(`sem_timed`、mqueue 超时)、`wake_q` | 阻塞的 msgsnd/msgrcv/semop/mq_timedsend | [49-wait-queue.md](../sync/49-wait-queue.md) |
| 锁与 RCU | `rwsem`、自旋锁(信号量的多把锁 + complex mode)、`idr`、`rhashtable`、`refcount_t`、`call_rcu` | 标识符表与对象生命周期 | [19-lock.md](../sync/19-lock.md)、[20-rcu.md](../sync/20-rcu.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md) |
| 内存管理 | `kmalloc`/`kmem_buckets`(消息体)、shmem/hugetlbfs 文件与页缓存(shm)、`do_mmap`/VMA/`vm_ops`、mlock 记账、`RLIMIT_MSGQUEUE` 的 ucounts | 共享内存段的内容就是文件页 | [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)、[11-mm-page-table.md](../memory/11-mm-page-table.md)、[35-mm-page-cache.md](../memory/35-mm-page-cache.md) |
| VFS | mqueuefs(`file_system_type`/`kern_mount`/`get_tree_keyed`)、`/proc/sysvipc` 的 seq_file、`fput`/`vm_file` | POSIX MQ 与 proc 接口都建立在 VFS 上 | [31-vfs-superblock.md](../vfs/31-vfs-superblock.md)、[33-vfs-mount.md](../vfs/33-vfs-mount.md)、[14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md) |
| 信号与 netlink | `do_send_sig_info`(SIGEV_SIGNAL)、`netlink_attachskb`/`netlink_sendskb`(SIGEV_THREAD) | `mq_notify` 的异步通知 | [58-signal.md](../process/58-signal.md)、[05-net-netlink.md](../net/05-net-netlink.md) |
| futex / POSIX 信号量 | 对比:POSIX 信号量由用户态基于 futex 实现,不走 `ipc/sem.c` | 理解两套信号量 API 的分工 | [53-futex.md](../sync/53-futex.md) |
| sysctl | `ctl_table_set`/`register_sysctl_table`/`__register_sysctl_table` | 每 ns 的 `kernel.*`/`fs.mqueue.*` | [14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md) |
| 审计 / LSM | `audit_ipc_obj`/`audit_ipc_set_perm`、`security_{msg_msg,sem,shm}_alloc`、`security_ipc_permission` | 对象创建与访问的钩子 | — |

## 7. 参考资料

- `Documentation/admin-guide/sysctl/kernel.rst`:`auto_msgmni`(:74)、`msgmax`/`msgmnb`/`msgmni`(:648)、`shmall`(:1350)、`shmmax`(:1368)、`shmmni`(:1377)、`shm_rmid_forced`(:1384)。
- `Documentation/admin-guide/sysctl/fs.rst`:`fs.mqueue.*`。
- `man-pages`/POSIX 对 System V IPC 与 `mq_*` 的接口描述(本树 `Documentation/` 下没有 IPC 专门的 rst,接口语义以 `include/uapi/linux/{ipc,msg,sem,shm,mqueue}.h` 的注释为准)。
- 相关文档:[01-ipc-common.md](./01-ipc-common.md)(通用层)、[02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md)、[03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md)、[04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md)、[05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md)、[06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)、[../process/59-namespace.md](../process/59-namespace.md)(命名空间)、[../sync/53-futex.md](../sync/53-futex.md)(POSIX 信号量的用户态实现)。
