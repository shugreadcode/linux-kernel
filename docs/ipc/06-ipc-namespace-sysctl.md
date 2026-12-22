# 06 IPC 命名空间、每命名空间 sysctl、ipc(2) 多路复用与 compat

> **对应源码**:`ipc/namespace.c`、`ipc/ipc_sysctl.c`、`ipc/mq_sysctl.c`、`ipc/syscall.c`、`ipc/compat.c`、`include/linux/ipc_namespace.h`、`kernel/nsproxy.c`、`kernel/exit.c`
> **内核版本**:v7.3.9

## 1. 概述

IPC namespace(IPC 命名空间,`struct ipc_namespace`)解决的是"同一组 SysV IPC 标识符与 POSIX 消息队列名在不同容器里互不可见、限额互不影响"的问题:每个命名空间自带三张 `ipc_ids` 表、一组 `kernel.*` 限额、一组 `fs.mqueue.*` 限额和一个专属的 mqueuefs(POSIX 消息队列文件系统)内部挂载点,任务通过 `current->nsproxy->ipc_ns` 选择当前看到的那一份。它在 IPC 子系统中的位置是"容器"而不是"对象":`ipc/util.c` 的通用层与三类对象的 `*_init_ns`/`*_exit_ns` 都以一个 `ipc_namespace` 为参数工作(见 [01-ipc-common.md](./01-ipc-common.md)),而本篇讲的 `ipc/namespace.c` 只负责这个容器的创建(`copy_ipcs()`,由 `CLONE_NEWIPC` 触发)、释放(`put_ipc_ns()` → 工作队列)、nsfs 句柄(`ipcns_operations`)以及在 v7.3.9 新增的"命名空间树"上的登记。

另外两个入口与命名空间同属"系统调用层周边":`ipc/ipc_sysctl.c` 与 `ipc/mq_sysctl.c` 用 `struct ctl_table_set` 为每个命名空间各注册一张 sysctl 表,`/proc/sys/kernel/shmmax` 这类文件只是指向 `set_root` 的符号链接,真正的目标由**当前任务**的 `ipc_ns` 在路径查找时决定;`ipc/syscall.c` 与 `ipc/compat.c` 则实现老的 `ipc(2)` 多路复用系统调用(`ksys_ipc()`)及其 32 位 compat 版本,供 x86-32、arm、mips、powerpc、s390、sh、sparc、m68k 等架构沿用。

本篇结构:§2 讲 `struct ipc_namespace`、嵌入的 `struct ns_common` 与命名空间树、sysctl 的 `ctl_table_set` 机制以及 `ipc(2)`/compat 结构;§3 按创建、释放、`CLONE_SYSVSEM` 约束、nsfs 接口、sysctl 查找、`ipc(2)` 分发六条流程展开,并给出与旧版本的差异;§4 逐段走读 18 个小节、20 个函数;§5 列 Kconfig、`kernel.*`/`fs.mqueue.*` 与 `ipcmni_extend`;§6 讲交互并给出系列索引。

## 2. 关键数据结构

### 2.1 `struct ipc_namespace`:一个容器的全部状态

定义在 `include/linux/ipc_namespace.h:31(ipc_namespace)`,整体带 `__randomize_layout`(`include/linux/ipc_namespace.h:81`),静态初值 `init_ipc_ns` 在 `ipc/msgutil.c:29(init_ipc_ns)`:

| 字段 | 含义 | 位置 |
| ---- | ---- | ---- |
| `ids[3]` | 三张 `struct ipc_ids`,下标 `IPC_SEM_IDS`/`IPC_MSG_IDS`/`IPC_SHM_IDS`(`ipc/util.h:123`–`:125`);内部结构见 01 篇 | `include/linux/ipc_namespace.h:32` |
| `sem_ctls[4]`、`used_sems` | `kernel.sem` 的 semmsl/semmns/semopm/semmni(别名宏 `sc_*`,`ipc/sem.c:244`–`:247`)/ 本命名空间已用信号量个数 | `include/linux/ipc_namespace.h:34`–`:35` |
| `msg_ctlmax`、`msg_ctlmnb`、`msg_ctlmni` | `kernel.msgmax`/`msgmnb`/`msgmni` | `include/linux/ipc_namespace.h:37`–`:39` |
| `percpu_msg_bytes`、`percpu_msg_hdrs` | 每 CPU 计数器:本命名空间内消息总字节/总头数,供 `msgsnd` 配额判断(02 篇) | `include/linux/ipc_namespace.h:40`–`:41` |
| `shm_ctlmax`、`shm_ctlall`、`shm_tot`、`shm_ctlmni` | `kernel.shmmax`/`shmall`、已用页数、`kernel.shmmni` | `include/linux/ipc_namespace.h:43`–`:46` |
| `shm_rmid_forced` | 非零时共享内存段 attach 数归零即销毁(04 篇) | `include/linux/ipc_namespace.h:51` |
| `ipcns_nb` | 遗留的 `notifier_block`:整棵树只有这一处声明(`rg ipcns_nb`),旧版用它挂在内存热插拔链上重算 msgmni | `include/linux/ipc_namespace.h:53` |
| `mq_mnt` | 本命名空间专属 mqueuefs 的内部长期挂载(`fc_mount_longterm`),持一份 mount 引用;超级块的 `s_fs_info` 指回本命名空间但**不**持引用 | `include/linux/ipc_namespace.h:56` |
| `mq_queues_count` | 本命名空间的队列数,由 `mq_lock` 保护 | `include/linux/ipc_namespace.h:59` |
| `mq_queues_max` … `mq_msgsize_default` | `fs.mqueue.*` 五个限额,默认值 `DFLT_*`(`include/linux/ipc_namespace.h:118`–`:126`) | `include/linux/ipc_namespace.h:62`–`:66` |
| `mq_set`/`mq_sysctls`、`ipc_set`/`ipc_sysctls` | 两套 sysctl:各自的 `ctl_table_set` 与注册返回的 `ctl_table_header` | `include/linux/ipc_namespace.h:68`–`:72` |
| `user_ns`、`ucounts` | 拥有者 user namespace(权限检查、命名空间树的 owner)/ `UCOUNT_IPC_NAMESPACES` 的层级计数句柄 | `include/linux/ipc_namespace.h:75`–`:76` |
| `mnt_llist` | 挂入 `free_ipc_list`(lock-free list,无锁单链表)的节点 | `include/linux/ipc_namespace.h:78` |
| `ns` | 嵌入的 `struct ns_common`,所有命名空间的公共头 | `include/linux/ipc_namespace.h:80` |

与 `CONFIG_IPC_NS` 相关的存取函数都在同一头文件:`to_ipc_ns()`(`include/linux/ipc_namespace.h:132`)、`copy_ipcs()` 声明(`:137`)、`get_ipc_ns()`(`:140`)、`get_ipc_ns_not_zero()`(`:147`)、`put_ipc_ns()` 声明(`:157`);关闭 `CONFIG_IPC_NS` 时 `copy_ipcs()` 对 `CLONE_NEWIPC` 返回 `-EINVAL`,`get/put` 变为空操作(`include/linux/ipc_namespace.h:159`–`:180`)。

### 2.2 `struct ns_common` 与 v7.3.9 的命名空间树

`struct ns_common`(`include/linux/ns/ns_common_types.h:111`)是八种命名空间共用的头部:独立缓存行对齐的 `__ns_ref`(refcount_t,管内存生命周期)、`ns_type`(即 `CLONE_NEW*` 值)、`stashed`(nsfs 缓存的 dentry)、`ops`(`struct proc_ns_operations`)、`inum`(nsfs 的 inode 号)和一个匿名的 `struct ns_tree`(`include/linux/ns/nstree_types.h:46`):`ns_id`(64 位命名空间 id)、`__ns_ref_active`(active 引用计数)、三棵树各自的节点 `ns_unified_node`/`ns_tree_node`/`ns_owner_node` 以及 `ns_owner_root`。注释(`include/linux/ns/ns_common_types.h:44`–`:108`)定义了**两级引用计数**:`__ns_ref` 归零即销毁;`__ns_ref_active` 只管"对用户态是否可见" —— 每个使用该命名空间的 nsproxy、每个打开的 nsfs 文件、每个 bind mount 各持一份 active 引用,全部释放后命名空间变为 inactive,不能再被 `listns()`/nsfs 打开,但结构仍可能被 pin 住。通用框架见 [../process/59-namespace.md](../process/59-namespace.md),本篇只关心 IPC 用到的部分。

与 IPC 直接相关的宏都基于 `_Generic`,按指针类型分派:`to_ns_common()`(`include/linux/ns/ns_common_types.h:123`)、`ns_init_ns()`(`:153`,映射到 `init_ipc_ns`)、`ns_init_id()`(`:164`,`IPC_NS_INIT_ID`)、`ns_init_inum()`(`:142`,`IPC_NS_INIT_INO`)、`to_ns_operations()`(`:175`,`ipcns_operations`)、`ns_common_type()`(`:218`,`CLONE_NEWIPC`);`FOR_EACH_NS_TYPE`(`:196`)是单一事实来源。`init_ipc_ns` 的 `.ns = NS_COMMON_INIT(init_ipc_ns)`(`ipc/msgutil.c:30`)用 `include/linux/ns_common.h:29(NS_COMMON_INIT)` 静态填好类型、固定 id/inum、`__ns_ref = 1`、`__ns_ref_active = 1`(初始命名空间永远 active)。

"命名空间树"(`kernel/nstree.c`)是 v7.3.9 的新基础设施:每种类型一棵 `struct ns_tree_root`(`include/linux/ns/nstree_types.h:18`,红黑树 + 同序链表),IPC 的是 `ipc_ns_tree`(`kernel/nstree.c:47`);另有一棵跨类型的 `ns_unified_root`(`kernel/nstree.c:21`),因为所有类型**共享一个 64 位 id 空间**:`__ns_tree_gen_id()`(`kernel/nstree.c:392`)对非初始命名空间从 `namespace_cookie`(`:394`,初值 `NS_LAST_INIT_ID + 1` = 9)递增取号,初始命名空间取固定值 `IPC_NS_INIT_ID` = 1(`include/uapi/linux/nsfs.h:71`)。第三个挂载点是 owner 树:每个命名空间挂到其 owner user namespace 的 `ns_owner_root` 上,供 `listns()` 按 `user_ns_id` 过滤。整棵树由 seqlock `ns_tree_lock`(`kernel/nstree.c:11`)保护写侧,读侧在 RCU 下 `ns_tree_lookup_rcu()`(`:345`)。包装宏在 `include/linux/nstree.h`:`ns_tree_gen_id`(`:44`)、`ns_tree_add_raw`(`:69`,只挂树不分配 id)、`ns_tree_add`(`:78`,分配 id 并挂树)、`ns_tree_remove`(`:89`)、`ns_tree_active`(`:94`);引用计数包装在 `include/linux/ns_common.h`:`ns_ref_inc`(`:119`)、`ns_ref_get`(`:121`)、`ns_ref_put_and_lock`(`:125`,对初始命名空间直接返回 false,否则 `refcount_dec_and_lock`)。

### 2.3 sysctl 侧:`ctl_table_root`、`ctl_table_set`、`ctl_table_header`

| 结构 / 字段 | 含义 | 定义位置 |
| ----------- | ---- | -------- |
| `struct ctl_table_set` | 一棵独立的 sysctl 目录树:`is_seen` 回调 + 根目录 `dir`;每个 `ipc_namespace` 有 `ipc_set` 与 `mq_set` 两个 | `include/linux/sysctl.h:283` |
| `struct ctl_table_root` | 一个 sysctl "根":`default_set`(普通 `register_sysctl()` 用的默认集合)、`lookup`(按当前任务选集合)、`set_ownership`(inode 属主)、`permissions`(权限位) | `include/linux/sysctl.h:288` |
| `struct ctl_table_header` | 一次注册的头部:`ctl_table`/`ctl_table_size`、`ctl_table_arg`(kmemdup 出来的表,注销时 `kfree`)、`root`、`set`、`parent`、`node[]`、`inodes` | `include/linux/sysctl.h:253` |
| `set_root`(ipc) | `lookup = set_lookup`、`permissions = ipc_permissions`、`set_ownership = ipc_set_ownership` | `ipc/ipc_sysctl.c:239` |
| `set_root`(mq) | 同构的 mqueue 版本 | `ipc/mq_sysctl.c:111` |
| `ipc_sysctls[]` / `mq_sysctls[]` | 模板表,`.data` 指向 `init_ipc_ns` 的字段;每个命名空间 kmemdup 一份后逐项改写 `.data` | `ipc/ipc_sysctl.c:76`、`ipc/mq_sysctl.c:23` |

### 2.4 `ipc(2)` 与 compat 相关结构

| 结构 / 符号 | 含义 | 定义位置 |
| ----------- | ---- | -------- |
| `struct ipc_kludge` | `ipc(2)` 的 `MSGRCV` 子调用在 `version == 0` 时 `ptr` 指向的"指针 + 消息类型"打包结构 | `include/uapi/linux/ipc.h:58` |
| `struct compat_ipc_kludge` | 32 位版:`compat_uptr_t msgp` + `compat_long_t msgtyp` | `ipc/syscall.c:124` |
| `SEMOP`…`SHMCTL`、`IPCCALL(version, op)` | 子调用编号 1–4/11–14/21–24 与"版本 << 16 \| 操作"的编码宏 | `include/uapi/linux/ipc.h:63`–`:79` |
| `IPC_OLD`、`IPC_64` | `*ctl` 的版本位,折在 `cmd` 里,由 `ipc_parse_version()` 剥出(01 篇 §4.14) | `include/uapi/linux/ipc.h:48`–`:51` |
| `struct ipc_perm` / `struct compat_ipc_perm` | 旧式 16 位 uid/gid 的权限结构 / 32 位 compat 版 | `include/uapi/linux/ipc.h:10`、`ipc/util.h:259` |
| `struct compat_ipc64_perm` | `ipc64_perm` 的 compat 版,`uid/gid` 为 32 位,带填充 | `include/asm-generic/compat.h:109` |

## 3. 核心流程

### 3.1 创建:`CLONE_NEWIPC` 从 `clone(2)`/`unshare(2)` 到 `create_ipc_ns()`

三条路径殊途同归:fork 时 `copy_namespaces()`(`kernel/nsproxy.c:169`)只要看到 `CLONE_NS_ALL & ~CLONE_NEWUSER` 中任一位就要求 `CAP_SYS_ADMIN`(`kernel/nsproxy.c:181`),并拒绝 `CLONE_NEWIPC | CLONE_SYSVSEM` 同时出现(`kernel/nsproxy.c:191`,原因见 §3.3),然后调 `create_new_namespaces()`(`kernel/nsproxy.c:88`);`unshare(2)` 经 `unshare_nsproxy_namespaces()`(`kernel/nsproxy.c:211`)走同一个函数;`setns(2)` 则不创建,只经 `ipcns_install()` 换指针(§3.4)。`create_new_namespaces()` 的顺序固定为 mount → uts → **ipc**(`kernel/nsproxy.c:112(copy_ipcs)`)→ pid → cgroup → net → time,任一步失败沿 `out_*` 链回退,IPC 的回退点是 `out_pid: put_ipc_ns(new_nsp->ipc_ns)`(`kernel/nsproxy.c:155`)。成功后 `nsproxy_ns_active_get(new_ns)`(`kernel/nsproxy.c:202`)对全部命名空间各取一份 active 引用,再赋给 `tsk->nsproxy`。

```mermaid
sequenceDiagram
    autonumber
    participant T as copy_namespaces / unshare
    participant N as create_new_namespaces
    participant C as create_ipc_ns
    participant U as ucounts
    participant M as mq_init_ns / mqueuefs
    participant S as setup_mq_sysctls / setup_ipc_sysctls
    participant R as ipc_ns_tree / ns_unified_root / owner 树
    T->>N: flags 含 CLONE_NEWIPC
    N->>C: copy_ipcs(flags, user_ns, old)
    C->>U: inc_ucount(user_ns, euid, UCOUNT_IPC_NAMESPACES)
    alt 已达 max_ipc_namespaces
        U-->>C: NULL
        C->>C: flush_work(free_ipc_work) 为真则重试一次,否则 -ENOSPC
    end
    C->>C: kzalloc_obj + ns_common_init(ref=1, active=0) + ns_tree_gen_id
    C->>M: mq_init_ns → mq_create_mount → fc_mount_longterm
    C->>S: fs/mqueue 表,然后 kernel 表
    C->>C: msg_init_ns / sem_init_ns / shm_init_ns
    C->>R: ns_tree_add_raw(三棵树同时挂上,此时仍 inactive)
    C-->>N: 新 ipc_ns
    N-->>T: nsproxy_ns_active_get → ns_ref_active_get(ipc_ns),变为 active
```

`create_ipc_ns()`(`ipc/namespace.c:39`)本身只做十件事,顺序即依赖顺序:配额 → 分配 → `ns_common_init` → `ns_tree_gen_id` → `get_user_ns` → `mq_init_ns` → `setup_mq_sysctls` → `setup_ipc_sysctls` → `msg_init_ns`/`sem_init_ns`/`shm_init_ns` → `ns_tree_add_raw`。注意第二个参数 `old_ns` 没有被使用:IPC 命名空间**没有父子关系**,新命名空间不从旧的继承任何限额,`ipcns_operations` 也没有 `get_parent`(§3.4)。

### 3.2 释放:`put_ipc_ns()` → llist → `free_ipc_work`

任务退出时 `do_exit()` 先调 `exit_sem(tsk)`/`exit_shm(tsk)`(`kernel/exit.c:979`、`kernel/exit.c:980`),再 `exit_nsproxy_namespaces()`(`kernel/exit.c:986`)→ `switch_task_namespaces(p, NULL)`(`kernel/nsproxy.c:263`)→ `put_nsproxy` → `deactivate_nsproxy()`(`kernel/nsproxy.c:77`):先 `nsproxy_ns_active_put()` 放掉 active 引用,再 `nsproxy_free()`(`kernel/nsproxy.c:64`),其中 `put_ipc_ns(ns->ipc_ns)`(`kernel/nsproxy.c:68`)。`ipc_namespace` 的 `__ns_ref` 计的是"谁拿着指针":每个 nsproxy、每个打开的 nsfs 文件、每个 `/proc/sysvipc` 读取者、以及 mqueuefs 路径上临时 `get_ipc_ns()` 的 VFS 用户。

```mermaid
sequenceDiagram
    participant E as nsproxy_free / ipcns_put
    participant P as put_ipc_ns
    participant L as free_ipc_list (llist)
    participant W as free_ipc_work (system_wq)
    E->>P: put_ipc_ns(ns)
    P->>P: ns_ref_put_and_lock(ns, &mq_lock)
    alt 初始命名空间,或引用未归零
        P-->>E: 返回(初始命名空间永不释放)
    else 引用归零且持有 mq_lock
        P->>P: mq_clear_sbinfo: mq_mnt->mnt_sb->s_fs_info = NULL
        P->>P: 解锁 mq_lock,ns_tree_remove(ns)
        P->>L: llist_add(&ns->mnt_llist, &free_ipc_list)
        P->>W: 仅第一个入队者 schedule_work
        W->>W: 对链表里每个 ns: mnt_make_shorterm(mq_mnt)
        W->>W: synchronize_rcu(整批共享一次宽限期)
        W->>W: free_ipc_ns: mntput,*_exit_ns,retire_*_sysctls,dec_ucount,put_user_ns,kfree
    end
```

为什么要绕一圈工作队列,而不是在 `put_ipc_ns()` 里直接释放?`ipc/namespace.c:23`–`:25` 的注释给了答案:为了避免 `kern_unmount()` 内嵌的 `synchronize_rcu()`(`fs/namespace.c:6563`–`:6569`)阻塞退出的任务。`free_ipc()`(`ipc/namespace.c:171`)把一批待释放的命名空间先全部 `mnt_make_shorterm()`(`fs/namespace.c:1513`:把 `real_mount(mnt)->mnt_ns` 置 NULL,注释 `fs/namespace.c:1508`–`:1512` 要求调用者在销毁前等一个 RCU 宽限期),然后**只等一次** `synchronize_rcu()`,再逐个 `free_ipc_ns()` 用 `mntput()` 代替 `kern_unmount()`。`free_ipc_ns()` 内部再经 `sem_exit_ns`/`msg_exit_ns`/`shm_exit_ns` 调 `free_ipcs()` 把三类对象全部销毁,最后注销两张 sysctl 表、归还 `UCOUNT_IPC_NAMESPACES` 计数、`put_user_ns`、`ns_common_free()`(归还 nsfs inode 号)并 `kfree`。

`put_ipc_ns()` 里 `mq_lock` 的作用来自 `ipc/namespace.c:186`–`:201` 的注释:最后一个任务退出把引用降到 0 的瞬间,可能和另一个 mount namespace 里通过 bind mount 访问这片 mqueuefs 的任务竞争 —— 后者经 `get_ns_from_inode()`(`ipc/mqueue.c:179`)在 `mq_lock` 下 `get_ipc_ns(sb->s_fs_info)`,没有互斥的话就会在引用刚归零时再次 `ns_ref_inc()`,对 `refcount_t` 来说是非法的从 0 复活。于是 `ns_ref_put_and_lock(ns, &mq_lock)` 在归零时**持锁返回**,`put_ipc_ns()` 立刻在锁内 `mq_clear_sbinfo()`(`ipc/mqueue.c:1644`)把 `s_fs_info` 清空,之后的 VFS 用户拿到 NULL 就不再加引用。

### 3.3 `CLONE_SYSVSEM`、`exit_sem()` 与 `exit_shm()`

信号量的 SEM_UNDO 状态是按"进程/线程组"而不是按命名空间维护的:`copy_semundo()`(`ipc/sem.c:2306`)在 `CLONE_SYSVSEM` 时让子任务与父任务共享同一个 `struct sem_undo_list`(`ipc/sem.c:162`),否则置 NULL。但 undo 结构里存的是 `semid`,一旦切到新 IPC 命名空间,旧的 semid 指向的对象就不可达了。clone 路径因此把 `CLONE_NEWIPC | CLONE_SYSVSEM` 判为 `-EINVAL`(`kernel/nsproxy.c:184`–`:193`:`copy_semundo()` 先于 `copy_namespaces()` 执行,`kernel/fork.c:2304`、`:2327`,子任务的 undo 列表已与父任务共享,无法再拆开);`unshare(2)` 则反过来处理 —— `ksys_unshare()` 只要带了 `CLONE_NEWIPC` 或 `CLONE_SYSVSEM` 就置 `do_sysvsem`(`kernel/fork.c:3316`–`:3322`),随后 `exit_sem(current)` 把当前任务的 undo 列表结算掉,注释称这等价于 `sys_exit()`(`kernel/fork.c:3343`–`:3348`)。

切换命名空间前必须先把旧 undo 列表"用掉":`exit_sem()`(`ipc/sem.c:2335`)用 `tsk->nsproxy->ipc_ns` 回查信号量数组(`ipc/sem.c:2380`),所以三处调用点都在**换 ns 之前**:`unshare` 在 `ksys_unshare()` 里先 `exit_sem(current)`、`exit_shm(current)`、`shm_init_task(current)`(`kernel/fork.c:3347`–`:3352`);`setns(2)` 在 `commit_nsset()` 里先 `exit_sem(me)`(`kernel/nsproxy.c:555`–`:556`)再 `switch_task_namespaces()`(`kernel/nsproxy.c:565`);`do_exit()` 先 `exit_sem`/`exit_shm`(`kernel/exit.c:979`–`:980`)再 `exit_nsproxy_namespaces()`(`kernel/exit.c:986`)。`exit_shm()`(`ipc/shm.c:445`)从任务的 `sysvshm.shm_clist` 取段,段的 `shp->ns` 保证有效(`ipc/shm.c:468`),但命名空间引用可能已是 0,所以用 `get_ipc_ns_not_zero()`(`ipc/shm.c:483`)试探性地取引用,失败则只解链(此时对象将由 `free_ipc_work` 统一销毁)。fork 失败路径 `bad_fork_cleanup_semundo` 也会调 `exit_sem(p)`(`kernel/fork.c:2645`)。

### 3.4 nsfs 接口:`/proc/<pid>/ns/ipc`、`setns(2)` 与 `listns(2)`

`ipcns_operations`(`ipc/namespace.c:251`)被 `fs/proc/namespaces.c:15(ns_entries)` 列入 `/proc/<pid>/ns/` 目录(`:23`),每个条目是符号链接:`proc_ns_get_link()`(`fs/proc/namespaces.c:42`)→ `ns_get_path()`(`fs/nsfs.c:91`)→ `ipcns_get(task)`(`ipc/namespace.c:214`,在 `task_lock` 下从 `task->nsproxy` 取并 `get_ipc_ns`)→ `path_from_stashed(&ns->stashed, …)`(`fs/nsfs.c:76`)得到 `ipc:[<inum>]` 形式的 nsfs 路径(`ns_dname`,`fs/nsfs.c:43`;`readlink` 走 `ns_get_name()`,`fs/nsfs.c:370`)。nsfs inode 初始化时 `nsfs_init_inode()`(`fs/nsfs.c:421`)调 `__ns_ref_active_get()`(`:438`)取 active 引用,inode 驱逐时 `nsfs_evict()`(`fs/nsfs.c:58`)放 active 引用并调 `ops->put` = `ipcns_put()`(`ipc/namespace.c:228`)。

`ipcns_get`/`ipcns_put`/`ipcns_install`(`ipc/namespace.c:233`)/`ipcns_owner`(`ipc/namespace.c:246`)四个回调的用途:

| 回调 | 调用方 | IPC 实现 |
| ---- | ------ | ------- |
| `.get` | `ns_get_path()`、`ns_get_name()` | `ipcns_get()`:`task_lock` + `get_ipc_ns` |
| `.put` | `nsfs_evict()`、`ns_put()`(`kernel/nstree.c:521`)、`ns_get_name()` | `ipcns_put()` → `put_ipc_ns()` |
| `.install` | `setns(2)` → `validate_ns()`(`kernel/nsproxy.c:386`):句柄是 nsfs 文件时直接传入该 ns(`:596`–`:597`),是 pidfd 时经 `validate_nsset()` 的 `CLONE_NEWIPC` 分支(`:477`–`:481`) | `ipcns_install()`:要求同时拥有目标 user_ns 与调用者 user_ns 的 `CAP_SYS_ADMIN`,然后 `put_ipc_ns` 旧、`get_ipc_ns` 新 |
| `.owner` | `__ns_tree_add_raw()`(挂 owner 树)、`ns_owner()`(`kernel/nscommon.c:97`)、`NS_GET_USERNS` 的 `ns_get_owner()`(`kernel/user_namespace.c:1389`) | `ipcns_owner()` 返回 `ns->user_ns` |

nsfs ioctl 对 IPC 句柄有意义的有:`NS_GET_NSTYPE` 返回 `ns->ns_type`(即 `CLONE_NEWIPC`,`fs/nsfs.c:239`)、`NS_GET_USERNS` 打开 owner user namespace(`fs/nsfs.c:233`)、`NS_GET_ID` 返回 64 位 `ns_id`(`fs/nsfs.c:297`);`NS_GET_PARENT` 因 `ipcns_operations` 没有 `get_parent` 而返回 `-EINVAL`(`fs/nsfs.c:235`–`:238`),这正体现了 IPC 命名空间无父子层次。`listns(2)`(`kernel/nstree.c:751`)按 `ns_id` 升序枚举 `ipc_ns_tree` 或 `ns_unified_root` 里的 id,用 `ns_get_unless_inactive()`(`include/linux/ns_common.h:136`)跳过 inactive 的命名空间,再按 `may_list_ns()` 过滤(当前任务的、或拥有全局可见性的)。初始化命名空间由 `ipc_ns_tree_init()`(`ipc/namespace.c:259`,`pure_initcall`)以 `ns_tree_add(&init_ipc_ns)` 挂上树,固定 id 1;新建命名空间则在 `create_ipc_ns()` 里 `ns_tree_gen_id` + `ns_tree_add_raw`,但直到被装进 nsproxy 取得 active 引用前,对 `listns()` 不可见。

### 3.5 每命名空间 sysctl:`ctl_table_set` 查找机制

每张表注册两步:`setup_sysctl_set(&ns->ipc_set, &set_root, set_is_seen)`(`fs/proc/proc_sysctl.c:1549`)把集合的根目录头挂到 `set_root` 上;`__register_sysctl_table(&ns->ipc_set, "kernel", tbl, n)`(`fs/proc/proc_sysctl.c:1372`)在该集合里 `mkdir -p kernel`(`:1397`),`insert_header()`(`:1401`)→ `insert_links()`(`:248`、`:1259`)再在**默认集合**(即普通 `/proc/sys/kernel/`)里为每个条目创建一个 `S_IFLNK | S_IRWXUGO` 的符号链接,`data = head->root`(`new_links()`,`fs/proc/proc_sysctl.c:1182`、`:1214`–`:1215`)。于是路径如下:

```text
注册(每个 ipc_ns 一次;init ns 由 ipc_sysctl_init() 完成,device_initcall)
   set_root{.lookup = set_lookup, .permissions = ipc_permissions, .set_ownership = ipc_set_ownership}
        │ __register_sysctl_table(&ns->ipc_set, "kernel", tbl)
        ▼
  ┌ default_set:/proc/sys/kernel ─────┐      ┌ ns->ipc_set:kernel ───────────────────┐
  │ shmmax → S_IFLNK, data = set_root │ ◄─── │ shmmax → .data = &ns->shm_ctlmax        │
  │ shmall → S_IFLNK, data = set_root │ 链接 │ shmall → .data = &ns->shm_ctlall        │
  │ ...(insert_links 逐项创建)        │      │ ...(kmemdup 后逐项改写 .data)           │
  └───────────────────────────────────┘      └────────────────────────────────────────┘
查找 /proc/sys/kernel/shmmax(任务 A 的 ipc_ns = nsA)
  proc_sys_lookup ─ lookup_entry 命中符号链接
   └ sysctl_follow_link: root = link->data = set_root
        set = lookup_header_set(root) = root->lookup(root) = set_lookup()(ipc/ipc_sysctl.c:183)
            = &current->nsproxy->ipc_ns->ipc_set = &nsA->ipc_set     ← 由当前任务决定
        dir  = xlate_dir(set, parent) → nsA->ipc_set 的 kernel 目录;entry = find_entry(dir, "shmmax")  ← 真正的 ctl_table
  proc_sys_make_inode → root->set_ownership = ipc_set_ownership(inode 的 uid/gid = nsA 根用户)
  proc_sys_permission → sysctl_perm → root->permissions = ipc_permissions()
  proc_sys_compare(d_revalidate) → sysctl_is_seen → set_is_seen(): 任务 B(另一个 ipc_ns)不能复用 A 缓存的 dentry
```

三个回调(`ipc/ipc_sysctl.c:183`–`:191`、`:193`)合起来的语义是"**同一个路径,因任务而异**":`set_lookup()` 返回当前任务命名空间的集合;`set_is_seen()` 在 dentry 比较时(`fs/proc/proc_sysctl.c:916`)判断某个 header 是否属于当前任务的集合,不属于就让 dentry 失效重查;`ipc_set_ownership()` 让 `ls -l` 显示命名空间根用户的 uid/gid(`make_kuid(ns->user_ns, 0)`,无效则退回 `GLOBAL_ROOT_UID`)。权限由 `ipc_permissions()`(`ipc/ipc_sysctl.c:206`)决定:以命名空间根 uid/ gid 为 owner 位基准做 `mode >>= 6/3`,再把剩下的三位复制成 owner/group/other 三组,交给 `test_perm()`(`fs/proc/proc_sysctl.c:425`)用全局根身份再选一组;`CONFIG_CHECKPOINT_RESTORE` 下 `*_next_id` 对持有 `CAP_CHECKPOINT_RESTORE` 的任务放开为 0666。`mq_sysctl.c` 是同一模式的复制:`set_lookup()`(`ipc/mq_sysctl.c:69`)返回 `&current->nsproxy->ipc_ns->mq_set`,`setup_mq_sysctls()`(`ipc/mq_sysctl.c:117`)注册到 `fs/mqueue` 目录,初始命名空间由 `init_mqueue_fs()`(`ipc/mqueue.c:1649`)在注册文件系统之前调好(`ipc/mqueue.c:1659`)。

### 3.6 `ipc(2)` 多路复用的分发树

```text
libc:syscall(SYS_ipc, IPCCALL(version, op), first, second, third, ptr, fifth)   include/uapi/linux/ipc.h:79
   │
   ▼
ksys_ipc(call, first, second, third, ptr, fifth)                               ipc/syscall.c:20
   version = call >> 16;call &= 0xffff
   ├─  1 SEMOP      ─► ksys_semtimedop(first, ptr, second, NULL)
   ├─  4 SEMTIMEDOP ─► 64BIT:ksys_semtimedop(fifth = __kernel_timespec *);否则 COMPAT_32BIT_TIME 走 compat_ksys_semtimedop,再否则 -ENOSYS
   ├─  2 SEMGET     ─► ksys_semget(first, second, third)
   ├─  3 SEMCTL     ─► get_user(arg, ptr) → ksys_old_semctl(first, second, third, arg)
   ├─ 11 MSGSND     ─► ksys_msgsnd(first, ptr, second, third)
   ├─ 12 MSGRCV     ─► version 0:copy_from_user ipc_kludge{msgp, msgtyp} → ksys_msgrcv(first, msgp, second, msgtyp, third)
   │                    否则     :ksys_msgrcv(first, ptr, second, fifth, third)
   ├─ 13 MSGGET     ─► ksys_msgget(first, second)
   ├─ 14 MSGCTL     ─► ksys_old_msgctl(first, second, ptr)
   ├─ 21 SHMAT      ─► do_shmat(first, ptr, second, &raddr, SHMLBA) + put_user(raddr, third);version 1 → -EINVAL
   ├─ 22 SHMDT      ─► ksys_shmdt(ptr)
   ├─ 23 SHMGET     ─► ksys_shmget(first, second, third)
   ├─ 24 SHMCTL     ─► ksys_old_shmctl(first, second, ptr)
   └─ 其他 ─► -ENOSYS
```

`ipc(2)` 只有六个寄存器可用的参数,而 `msgrcv`/`semctl`/`shmat` 都需要更多,于是有了三种补丁:`SEMCTL` 让 `ptr` 指向用户态的一个 `unsigned long`;`MSGRCV` 在 `version == 0` 时让 `ptr` 指向 `struct ipc_kludge`,把"消息缓冲区指针 + 消息类型"两个值打包;`SHMAT` 把返回的附加地址写回 `third` 指向的 `unsigned long`。`version` 字段对所有 `*CTL` 子调用都不是"IPC_64 版本位"—— 版本位在 `third`/`second` 参数的 `cmd` 里,由 `ksys_old_semctl()`(`ipc/sem.c:1711`)、`ksys_old_msgctl()`(`ipc/msg.c:646`)、`ksys_old_shmctl()`(`ipc/shm.c:1287`)经 `ipc_parse_version()` 剥出;`call >> 16` 只影响 `MSGRCV`/`SHMAT`。

哪些架构提供它:`ipc/syscall.c:14` 用 `__ARCH_WANT_SYS_IPC` 包住整个实现,该宏由 x86(仅 `CONFIG_X86_32`,`arch/x86/include/asm/unistd.h:12`)、arm、mips、m68k、powerpc、s390、sh、sparc 定义;x86-64 的 `syscall_64.tbl` 没有 `ipc`,只有 `arch/x86/entry/syscalls/syscall_32.tbl:132(ipc)` 这一条,处理函数是 `compat_sys_ipc`。其他架构靠 `COND_SYSCALL(ipc)`(`kernel/sys_ni.c:371`)得到 `-ENOSYS`。为什么新架构不再提供:文件头注释直言它"really horribly ugly"(真的非常丑陋),新架构应直接接入各个独立系统调用(`ipc/syscall.c:3`–`:6`);此外每个架构的参数约定还不一样 —— s390 的 `s390_ipc()`(`arch/s390/kernel/syscall.c:57`)只有五个参数,拒绝任何带版本位的调用(`:60`–`:61`),并把 `third` 同时当作 `third` 与 `fifth` 转给 `ksys_ipc()`(`:70`),sparc 干脆自己写了 `sparc_ipc()`(`arch/sparc/kernel/sys_sparc_64.c:351`)而不复用 `ksys_ipc()`。

### 3.7 与旧版本的差异

以下每条先给 7.3.9 的核实结果,旧版行为按常见 5.15/6.x 资料描述并标注推测:

1. **命名空间初始化 API**:7.3.9 用 `ns_common_init(ns)`(`include/linux/ns_common.h:44` → `__ns_common_init()`,`kernel/nscommon.c:56`)统一设置引用计数、`ops`、`ns_type`、三棵树的节点并分配 inode 号;旧版(5.15,推测)在 `create_ipc_ns()` 里手工 `ns->ns.ops = &ipcns_operations; err = ns_alloc_inum(&ns->ns);`。
2. **命名空间树与 64 位 id**:7.3.9 新增 `ns_tree_gen_id()`/`ns_tree_add_raw()`/`ns_tree_remove()`(`include/linux/nstree.h:44`、`:69`、`:89`)与 `ipc_ns_tree`(`kernel/nstree.c:47`),`put_ipc_ns()` 多了一步 `ns_tree_remove(ns)`(`ipc/namespace.c:208`),`pure_initcall` 的 `ipc_ns_tree_init()`(`ipc/namespace.c:259`)把初始命名空间挂上树。旧版(推测)没有这些,id 仅限于 nsfs 的 `inum`。
3. **两级引用计数**:7.3.9 的 `put_ipc_ns()` 调 `ns_ref_put_and_lock(ns, &mq_lock)`(`include/linux/ns_common.h:125` → `__ns_ref_dec_and_lock()`,`:107`),对初始命名空间直接返回 false,不再比较计数;旧版(推测)是 `refcount_dec_and_lock(&ns->ns.count, &mq_lock)`。active 引用由 nsproxy 的安装/释放维护(`fs/nsfs.c:691`、`:703`),旧版(推测)没有"inactive 但仍存活"的状态;`get_ipc_ns()` 也从直接 `refcount_inc(&ns->ns.count)`(推测)改为 `ns_ref_inc(ns)` 宏(`include/linux/ipc_namespace.h:140`–`:145`)。
4. **释放路径批量化**:7.3.9 用全局 `free_ipc_work` + 锁自由链表 `free_ipc_list`(`ipc/namespace.c:27`、`:170`),`free_ipc()` 先对整批 `mnt_make_shorterm()`、等一次 `synchronize_rcu()`、再 `free_ipc_ns()` 用 `mntput()` 释放挂载(`ipc/namespace.c:171`–`:184`);旧版(5.15,推测)每个命名空间内嵌一个 `struct work_struct free_work`,`free_ipc_ns()` 直接调 `kern_unmount(ns->mq_mnt)`,每次都付一个宽限期。`struct ipc_namespace` 因此多了 `mnt_llist`(`include/linux/ipc_namespace.h:78`)。
5. **`init_ipc_ns` 的静态初始化**:7.3.9 用 `NS_COMMON_INIT(init_ipc_ns)`(`ipc/msgutil.c:30`)一次填好 `.ns`;旧版(推测)是显式的 `.ns.count = REFCOUNT_INIT(1)`、`.ns.inum = PROC_IPC_INIT_INO`。
6. **`ipcns_install()` 的参数**:7.3.9 收 `struct nsset *` 并检查 `nsset->cred->user_ns` 的 `CAP_SYS_ADMIN`(`ipc/namespace.c:237`–`:238`);5.15 已是同样写法(推测无差异),更早的 4.x 版本收 `struct nsproxy *`(推测)。
7. **sysctl 的 `msg_default`/`msgsize_default`**:7.3.9 的 `mq_sysctls[]` 有五项(`ipc/mq_sysctl.c:23`–`:67`);5.15(推测)只有前三项。
8. **`ipcns_nb` 与 `auto_msgmni`**:7.3.9 的 `proc_ipc_auto_msgmni()` 已是空操作(`ipc/ipc_sysctl.c:36`–`:49`),`ipcns_nb` 字段无人使用;5.15 同样是空操作(文档注明自 3.17 起无效,`Documentation/admin-guide/sysctl/kernel.rst:79`),但 `ipc/util.c:86`–`:88` 的注释仍停留在"注册内存热插拔回调重算 msgmni"的年代,属于陈旧注释。

## 4. 关键代码走读

### 4.1 `ipc/namespace.c:29(inc_ipc_namespaces)` —— 用 ucounts 给每个用户限数

```c
static struct ucounts *inc_ipc_namespaces(struct user_namespace *ns)
{
	return inc_ucount(ns, current_euid(), UCOUNT_IPC_NAMESPACES);
}

static void dec_ipc_namespaces(struct ucounts *ucounts)
{
	dec_ucount(ucounts, UCOUNT_IPC_NAMESPACES);
}
```

`inc_ucount()`(`kernel/ucount.c:218`)沿 user namespace 链逐级比较 `ucount_max[UCOUNT_IPC_NAMESPACES]`(`include/linux/user_namespace.h:48`、`:114`)并在每一级加一,任一级超限就回滚并返回 NULL:所以限制是**层级式**的,子 user namespace 只能在父的配额内再分配。默认值:初始 user namespace 为 `max_threads/2`(`kernel/fork.c:867`),新建 user namespace 为 `INT_MAX`(`kernel/user_namespace.c:143`),运行期由 `/proc/sys/user/max_ipc_namespaces`(`kernel/ucount.c:80`)调整。返回的 `ucounts` 句柄存进 `ns->ucounts`,释放时 `dec_ucount()`(`kernel/ucount.c:242`)对称地逐级减一并放掉句柄引用。

### 4.2 `ipc/namespace.c:39(create_ipc_ns)` —— 十步建一个命名空间

```c
	err = -ENOSPC;
 again:
	ucounts = inc_ipc_namespaces(user_ns);
	if (!ucounts) {
		/* 若 free_ipc_work 有待处理的释放,flush_work() 等它跑完后重试一次 */
		if (flush_work(&free_ipc_work))
			goto again;
		goto fail;
	}
	err = -ENOMEM;
	ns = kzalloc_obj(struct ipc_namespace, GFP_KERNEL_ACCOUNT);
	if (ns == NULL)
		goto fail_dec;
	err = ns_common_init(ns);
	if (err)
		goto fail_free;
	ns_tree_gen_id(ns);
	ns->user_ns = get_user_ns(user_ns);
	ns->ucounts = ucounts;
	err = mq_init_ns(ns);
	if (err)
		goto fail_put;
	err = -ENOMEM;
	if (!setup_mq_sysctls(ns))
		goto fail_mq_mount;
	if (!setup_ipc_sysctls(ns))
		goto fail_mq_sysctls;
	err = msg_init_ns(ns);
	/* ... 失败 goto fail_ipc;成功后 sem_init_ns()/shm_init_ns()/ns_tree_add_raw(ns),return ns ... */
```

配额失败时先 `flush_work(&free_ipc_work)`(`kernel/workqueue.c:4476`):若工作项正在排队或执行,等它跑完后 `goto again` 重试,因为命名空间是**异步**释放的,刚退出的容器可能还没把配额还回来;工作项本就空闲则直接 `-ENOSPC`。`ns_common_init()` 把 `__ns_ref` 置 1、分配 nsfs inode 号、把 `__ns_ref_active` 置 0(`kernel/nscommon.c:80`–`:88`),`ns_tree_gen_id()` 取 64 位 id,两者分离。`mq_init_ns()`(`ipc/mqueue.c:1626`)设五个默认值并经 `mq_create_mount()`(`ipc/mqueue.c:468`)→ `fc_mount_longterm()`(`ipc/mqueue.c:485`)建内部挂载,超级块 `s_fs_info` 借用 `ns` 指针而不加引用(`ipc/mqueue.c:433`–`:437`、`fs/super.c:852`)。回滚链 `fail_ipc`→`retire_ipc_sysctls`、`fail_mq_sysctls`→`retire_mq_sysctls`、`fail_mq_mount`→`kern_unmount(ns->mq_mnt)`、`fail_put`→`put_user_ns` + `ns_common_free`、`fail_free`→`kfree`、`fail_dec`→`dec_ipc_namespaces`(`ipc/namespace.c:94`–`:107`)严格逆序;`sem_init_ns()`/`shm_init_ns()` 不会失败所以没有对应标签。

### 4.3 `ipc/namespace.c:111(copy_ipcs)` —— 是否新建只看一个标志位

```c
struct ipc_namespace *copy_ipcs(u64 flags,
	struct user_namespace *user_ns, struct ipc_namespace *ns)
{
	if (!(flags & CLONE_NEWIPC))
		return get_ipc_ns(ns);
	return create_ipc_ns(user_ns, ns);
}
```

调用点在 `create_new_namespaces()`:`new_nsp->ipc_ns = copy_ipcs(flags, user_ns, tsk->nsproxy->ipc_ns)`(`kernel/nsproxy.c:112`)。没有 `CLONE_NEWIPC` 时仅 `get_ipc_ns()` 加一份引用,新旧 nsproxy 共享同一命名空间;有则新建。这也是 `unshare(CLONE_NEWIPC)` 的入口 —— `unshare_nsproxy_namespaces()` 同样调 `create_new_namespaces()`(`kernel/nsproxy.c:234`),差别只在随后 `ksys_unshare()` 多做 `exit_sem`/`exit_shm`。

### 4.4 `ipc/namespace.c:127(free_ipcs)` —— 按类型清空一张表

```c
void free_ipcs(struct ipc_namespace *ns, struct ipc_ids *ids,
	       void (*free)(struct ipc_namespace *, struct kern_ipc_perm *))
{
	struct kern_ipc_perm *perm;
	int next_id;
	int total, in_use;
	down_write(&ids->rwsem);
	in_use = ids->in_use;

	for (total = 0, next_id = 0; total < in_use; next_id++) {
		perm = idr_find(&ids->ipcs_idr, next_id);
		if (perm == NULL)
			continue;
		rcu_read_lock();
		ipc_lock_object(perm);
		free(ns, perm);
		total++;
	}
	up_write(&ids->rwsem);
}
```

循环里 `rcu_read_lock()` + `ipc_lock_object()` 之后**没有**对应的解锁:契约是 `free()` 回调负责 `sem_unlock()`/`ipc_unlock_object()` 并 `rcu_read_unlock()`(`freeary`,`ipc/sem.c:1187`–`:1188`;`freeque`,`ipc/msg.c:284`–`:286`,标了 `__releases(&msq->q_perm)`;shm 传入的是 `do_shm_rmid`,`ipc/shm.c:142`),这样每次迭代都成对进出 RCU 读侧,循环结束才能睡眠着 `up_write()`。`idr_find()` 的键就是 idx:循环变量 `next_id` 从 0 向上扫,直到找齐 `in_use` 个对象(前 `in_use` 个非空 idx 中最大者不超过 `in_use - 1`,循环必然终止);配合外层 `rwsem` 写锁,表里不会再有新增;三个调用者随后 `idr_destroy()` + `rhashtable_destroy()`(`ipc/sem.c:263`–`:264`、`ipc/msg.c:1333`–`:1336`、`ipc/shm.c:143`–`:144`)。

### 4.5 `ipc/namespace.c:171(free_ipc)` —— 整批共享一次 RCU 宽限期

```c
static LLIST_HEAD(free_ipc_list);
static void free_ipc(struct work_struct *unused)
{
	struct llist_node *node = llist_del_all(&free_ipc_list);
	struct ipc_namespace *n, *t;
	llist_for_each_entry_safe(n, t, node, mnt_llist)
		mnt_make_shorterm(n->mq_mnt);
	/* Wait for any last users to have gone away. */
	synchronize_rcu();
	llist_for_each_entry_safe(n, t, node, mnt_llist)
		free_ipc_ns(n);
}
```

`llist_del_all()`(`include/linux/llist.h:281`)一次 `xchg` 摘下整条链(新到者下次再处理),`llist_for_each_entry_safe`(`:202`)按 `mnt_llist` 成员反推 `ipc_namespace`。第一遍只做 `mnt_make_shorterm()`(`fs/namespace.c:1513`:`WRITE_ONCE(real_mount(mnt)->mnt_ns, NULL)`),它的注释要求"销毁挂载点前必须等一个 RCU 宽限期",因为无锁路径(如 `mntput_no_expire()`,`fs/namespace.c:1467`)依赖"`mnt_ns` 非空则引用一定不会被放到 0"这一不变量;第二遍在 `synchronize_rcu()` 之后才 `free_ipc_ns()`。

### 4.6 `ipc/namespace.c:150(free_ipc_ns)` —— 真正的资源释放

```c
static void free_ipc_ns(struct ipc_namespace *ns)
{
	/* 调用者已等过 RCU 宽限期(mnt_make_shorterm 之后) */
	mntput(ns->mq_mnt);
	sem_exit_ns(ns);
	msg_exit_ns(ns);
	shm_exit_ns(ns);

	retire_mq_sysctls(ns);
	retire_ipc_sysctls(ns);

	dec_ipc_namespaces(ns->ucounts);
	put_user_ns(ns->user_ns);
	ns_common_free(ns);
	kfree(ns);
}
```

`mntput()` 代替了 `kern_unmount()`(`fs/namespace.c:6563`):后者是 `mnt_make_shorterm` + `synchronize_rcu` + `mntput` 三件事,前两件已在 `free_ipc()` 里整批做完。对象销毁顺序 sem → msg → shm,随后才注销两张 sysctl 表 —— 这些表项的 `.data` 指向 `ns` 自身的字段,必须在 `kfree(ns)` 之前注销,否则 `/proc/sys/kernel/shmmax` 的读写会触及已释放内存;最后归还 ucounts(让等待配额的 `create_ipc_ns()` 重试成功)、user_ns、nsfs inode 号(`__ns_common_free()`,`kernel/nscommon.c:92`)。

### 4.7 `ipc/namespace.c:202(put_ipc_ns)` —— 归零时持 `mq_lock` 摘树并入链

```c
void put_ipc_ns(struct ipc_namespace *ns)
{
	if (ns_ref_put_and_lock(ns, &mq_lock)) {
		mq_clear_sbinfo(ns);
		spin_unlock(&mq_lock);

		ns_tree_remove(ns);
		if (llist_add(&ns->mnt_llist, &free_ipc_list))
			schedule_work(&free_ipc_work);
	}
}
```

`ns_ref_put_and_lock()` 对非初始命名空间调 `refcount_dec_and_lock()`(`lib/refcount.c:144`):只有在 `mq_lock` 下把计数减到 0 才返回 true 并保持持锁,于是 `mq_clear_sbinfo()` 与 `get_ns_from_inode()` 的 `get_ipc_ns()` 互斥(§3.2)。随后摘掉三棵树的节点(`__ns_tree_remove()`,`kernel/nstree.c:233`),`llist_add()`(`include/linux/llist.h:263`)在链表原本为空时返回 true,只有这时才 `schedule_work()`(`include/linux/workqueue.h:759`)—— 多个命名空间同时死亡只排队一次工作,这正是 §4.5 批处理的来源。初始命名空间的 `__ns_ref_put` 直接返回 false(`include/linux/ns_common.h:70`–`:76`),`init_ipc_ns` 永远不会被释放。

### 4.8 `ipc/namespace.c:233(ipcns_install)` —— `setns()` 换入的权限与交接

```c
static int ipcns_install(struct nsset *nsset, struct ns_common *new)
{
	struct nsproxy *nsproxy = nsset->nsproxy;
	struct ipc_namespace *ns = to_ipc_ns(new);
	if (!ns_capable(ns->user_ns, CAP_SYS_ADMIN) ||
	    !ns_capable(nsset->cred->user_ns, CAP_SYS_ADMIN))
		return -EPERM;

	put_ipc_ns(nsproxy->ipc_ns);
	nsproxy->ipc_ns = get_ipc_ns(ns);
	return 0;
}
```

两道 `ns_capable()`(`kernel/capability.c:360`):目标命名空间的 owner user namespace 内要有 `CAP_SYS_ADMIN`(防止进入特权更高的容器),调用者当前的 user namespace 内也要有(防止无特权用户逃离)。`nsset->nsproxy` 是 `prepare_nsset()` 预先 `create_new_namespaces(0, …)` 复制出来的临时 nsproxy(`kernel/nsproxy.c:359`),`ipcns_install()` 只替换其中的 `ipc_ns` 指针,真正的切换发生在 `commit_nsset()` → `switch_task_namespaces()`(`kernel/nsproxy.c:565`)。`ipcns_get()`(`ipc/namespace.c:214`)则按 `include/linux/nsproxy.h:79`–`:91` 的访问规则,在 `task_lock(task)` 下读 `task->nsproxy` 并 `get_ipc_ns`;`ipcns_owner()`(`ipc/namespace.c:246`)返回 `user_ns`,被 `__ns_tree_add_raw()` 用来决定 owner 树、被 `NS_GET_USERNS` 用来打开 owner。

### 4.9 `kernel/nstree.c:197(__ns_tree_add_raw)` —— 一个命名空间挂三棵树

```c
void __ns_tree_add_raw(struct ns_common *ns, struct ns_tree_root *ns_tree)
{
	struct rb_node *node;
	const struct proc_ns_operations *ops = ns->ops;
	VFS_WARN_ON_ONCE(!ns->ns_id);
	guard(ns_tree_writer)();	/* 写侧持 ns_tree_lock(seqlock) */
	/* Add to per-type tree and list */
	node = ns_tree_node_add(&ns->ns_tree_node, ns_tree, ns_cmp);
	/* Add to unified tree and list */
	ns_tree_node_add(&ns->ns_unified_node, &ns_unified_root, ns_cmp_unified);
	/* Add to owner's tree if applicable */
	if (ops) {
		struct user_namespace *user_ns;
		VFS_WARN_ON_ONCE(!ops->owner);
		user_ns = ops->owner(ns);
		if (user_ns) {
			struct ns_common *owner = &user_ns->ns;
			VFS_WARN_ON_ONCE(owner->ns_type != CLONE_NEWUSER);
			/* Insert into owner's tree and list */
			ns_tree_node_add(&ns->ns_owner_node, &owner->ns_owner_root, ns_cmp_owner);
		} /* else:只有 init_user_ns 没有 owner */
	}
	VFS_WARN_ON_ONCE(node);
}
```

`ns_tree_node_add()`(`kernel/nstree.c:114`)同时插入红黑树和按 `ns_id` 排序的链表,后者供 `listns()` 顺序遍历(`__ns_tree_adjoined_rcu`,`kernel/nstree.c:365`)。对 IPC 而言 `ns_tree` 由 `to_ns_tree()`(`include/linux/nstree.h:33`)解析为 `&ipc_ns_tree`,`ops->owner` 就是 `ipcns_owner()`。`VFS_WARN_ON_ONCE(node)` 断言没有重复 id。id 的来源:

```c
u64 __ns_tree_gen_id(struct ns_common *ns, u64 id)
{
	static atomic64_t namespace_cookie = ATOMIC64_INIT(NS_LAST_INIT_ID + 1);

	if (id)
		ns->ns_id = id;
	else
		ns->ns_id = atomic64_inc_return(&namespace_cookie);
	return ns->ns_id;
}
```

`ns_tree_gen_id(__ns)` 宏(`include/linux/nstree.h:44`)对初始命名空间传 `ns_init_id`,其余传 0 走计数器;所以 `init_ipc_ns.ns_id == 1`,第一个新建命名空间是 9,所有类型不重复。

### 4.10 `ipc/ipc_sysctl.c:245(setup_ipc_sysctls)` —— 复制模板表并私有化 `.data`

```c
bool setup_ipc_sysctls(struct ipc_namespace *ns)
{
	struct ctl_table *tbl;
	setup_sysctl_set(&ns->ipc_set, &set_root, set_is_seen);
	tbl = kmemdup(ipc_sysctls, sizeof(ipc_sysctls), GFP_KERNEL);
	if (tbl) {
		int i;
		for (i = 0; i < ARRAY_SIZE(ipc_sysctls); i++) {
			if (tbl[i].data == &init_ipc_ns.shm_ctlmax)
				tbl[i].data = &ns->shm_ctlmax;
			else if (tbl[i].data == &init_ipc_ns.shm_ctlall)
				tbl[i].data = &ns->shm_ctlall;
			/* ... shmmni/shm_rmid_forced/msgmax/msgmni/msgmnb/sem_ctls/next_id 同理 ... */
			else
				tbl[i].data = NULL;	/* 只有 auto_msgmni 的 data 本就为 NULL */
		}
		ns->ipc_sysctls = __register_sysctl_table(&ns->ipc_set, "kernel", tbl,
							  ARRAY_SIZE(ipc_sysctls));
	}
	/* ... 注册失败:kfree(tbl) + retire_sysctl_set(&ns->ipc_set),返回 false ... */
	return true;
}
```

模板 `ipc_sysctls[]`(`ipc/ipc_sysctl.c:76`)是 `const`,`.data` 全部指向 `init_ipc_ns`;每个命名空间(包括 `init_ipc_ns`,见 `ipc_sysctl_init()`,`ipc/ipc_sysctl.c:315`)都 kmemdup 一份,把指针逐项改成自己的字段 —— 这就是"每命名空间一份 sysctl"的全部实现。`extra2 = &ipc_mni`(`:98`、`:125`)是**共享**的指针,`ipcmni_extend` 改一次对所有命名空间生效。注销 `retire_ipc_sysctls()`(`ipc/ipc_sysctl.c:305`)先 `unregister_sysctl_table()`(`fs/proc/proc_sysctl.c:1536`),再从 `ctl_table_arg`(`include/linux/sysctl.h:265`,保存注册时传入的表指针)取回这份 kmemdup 拷贝并 `kfree`,与注册严格对称。

### 4.11 `ipc/ipc_sysctl.c:183(set_lookup)` —— 三个回调决定"看到哪张表"

```c
static struct ctl_table_set *set_lookup(struct ctl_table_root *root)
{
	return &current->nsproxy->ipc_ns->ipc_set;
}

static int set_is_seen(struct ctl_table_set *set)
{
	return &current->nsproxy->ipc_ns->ipc_set == set;
}
```

`set_lookup()` 由 `lookup_header_set()`(`fs/proc/proc_sysctl.c:344`)在 `sysctl_follow_link()`(`:1060`)里调用,是符号链接的落点;`set_is_seen()` 由 `sysctl_is_seen()`(`:901`)调用,`proc_sys_compare()`(`:916`)在 RCU-walk 下比较 dentry 时用它拒绝别的命名空间缓存的 inode。第三个回调 `ipc_set_ownership()`(`ipc/ipc_sysctl.c:193`)由 `proc_sys_make_inode()`(`:449`)调用:用 `container_of(head->set, struct ipc_namespace, ipc_set)` 找回命名空间,以 `make_kuid(ns->user_ns, 0)`/`make_kgid(ns->user_ns, 0)` 作为 inode 的属主,user namespace 没有映射 uid 0 时退回 `GLOBAL_ROOT_UID/GID`。权限判定:

```c
static int ipc_permissions(struct ctl_table_header *head, const struct ctl_table *table)
{
	int mode = table->mode;
#ifdef CONFIG_CHECKPOINT_RESTORE
	struct ipc_namespace *ns =
		container_of(head->set, struct ipc_namespace, ipc_set);
	if (((table->data == &ns->ids[IPC_SEM_IDS].next_id) ||
	     (table->data == &ns->ids[IPC_MSG_IDS].next_id) ||
	     (table->data == &ns->ids[IPC_SHM_IDS].next_id)) &&
	    checkpoint_restore_ns_capable_noaudit(ns->user_ns))
		mode = 0666;
	else
#endif
	{
		kuid_t ns_root_uid;
		kgid_t ns_root_gid;
		ipc_set_ownership(head, &ns_root_uid, &ns_root_gid);
		if (uid_eq(current_euid(), ns_root_uid))
			mode >>= 6;
		else if (in_egroup_p(ns_root_gid))
			mode >>= 3;
	}
	mode &= 7;
	return (mode << 6) | (mode << 3) | mode;
}
```

先按"调用者是不是命名空间的根用户/根组"把 owner 或 group 位选中,再把这三位复制成三组交给 `test_perm()`(`fs/proc/proc_sysctl.c:425`)—— 后者对全局根用户取 owner 组,所以 `init` user namespace 里的 root 看到的就是 owner 位。`*_next_id` 表项 mode 是 0444,只有 `CAP_CHECKPOINT_RESTORE` 持有者(`include/linux/capability.h:211`)得到 0666,这是 CRIU(检查点/恢复工具)恢复固定 id 的通道。

### 4.12 `ipc/ipc_sysctl.c:36(proc_ipc_auto_msgmni)` —— 一个只为兼容存在的空操作

```c
static int proc_ipc_auto_msgmni(const struct ctl_table *table, int write,
		void *buffer, size_t *lenp, loff_t *ppos)
{
	struct ctl_table ipc_table;
	int dummy = 0;

	memcpy(&ipc_table, table, sizeof(ipc_table));
	ipc_table.data = &dummy;

	if (write)
		pr_info_once("writing to auto_msgmni has no effect");

	return proc_dointvec_minmax(&ipc_table, write, buffer, lenp, ppos);
}
```

读永远得到 0,写只打印一次提示(`Documentation/admin-guide/sysctl/kernel.rst:74`–`:83`:"This variable has no effect")。真正做校验的是 `proc_ipc_sem_dointvec()`(`ipc/ipc_sysctl.c:51`):先记下 `sem_ctls[3]`,`proc_dointvec()` 写入四个值后调 `sem_check_semmni()`(`ipc/util.h:248`)检查 semmni ∈ [0, `ipc_mni`],失败则把 semmni 恢复原值并返回错误;`proc_ipc_dointvec_minmax_orphans()`(`ipc/ipc_sysctl.c:20`)在写入后若 `shm_rmid_forced` 为 1 就立刻调 `shm_destroy_orphaned()`(`ipc/shm.c:433`)清理已有的孤儿段。

### 4.13 `ipc/ipc_sysctl.c:326(ipc_mni_extend)` —— 启动期改位布局

```c
static int __init ipc_mni_extend(char *str)
{
	ipc_mni = IPCMNI_EXTEND;
	ipc_mni_shift = IPCMNI_EXTEND_SHIFT;
	ipc_min_cycle = IPCMNI_EXTEND_MIN_CYCLE;
	pr_info("IPCMNI extended to %d.\n", ipc_mni);
	return 0;
}
early_param("ipcmni_extend", ipc_mni_extend);
```

三个变量从 `IPCMNI` = 1<<15、`IPCMNI_SHIFT` = 15、`RADIX_TREE_MAP_SIZE` 变为 1<<24、24、`RADIX_TREE_MAP_SIZE²`(`ipc/util.h:29`–`:33`、`ipc/ipc_sysctl.c:72`–`:74`);标识符 idx/seq 的位划分随之改变(01 篇 §2.3),`shmmni`/`msgmni` 的上界 `&ipc_mni` 自动跟随。因为 `ipc_sysctl.o` 只在 `CONFIG_SYSVIPC_SYSCTL` 下编译(`ipc/Makefile:8`),没有该选项时参数无效。

### 4.14 `ipc/mq_sysctl.c:117(setup_mq_sysctls)` —— 同一模式搬到 `fs/mqueue`

```c
bool setup_mq_sysctls(struct ipc_namespace *ns)
{
	struct ctl_table *tbl;
	setup_sysctl_set(&ns->mq_set, &set_root, set_is_seen);
	tbl = kmemdup(mq_sysctls, sizeof(mq_sysctls), GFP_KERNEL);
	if (tbl) {
		int i;
		for (i = 0; i < ARRAY_SIZE(mq_sysctls); i++) {
			/* 指向 init_ipc_ns.mq_queues_max 等的 .data 逐项改成 ns->mq_*,否则置 NULL */
			...
		}
		ns->mq_sysctls = __register_sysctl_table(&ns->mq_set,
							 "fs/mqueue", tbl,
							 ARRAY_SIZE(mq_sysctls));
	}
	/* ... 失败时 kfree(tbl) + retire_sysctl_set(&ns->mq_set) 并返回 false ... */
	return true;
}
```

与 §4.10 唯一的区别是路径 `fs/mqueue` 与 `mq_set`;`mq_permissions()`(`ipc/mq_sysctl.c:92`)少了 `CHECKPOINT_RESTORE` 分支。五个条目的取值范围由 `MIN_*`/`HARD_*`(`ipc/mq_sysctl.c:17`–`:21`)限定,细节归 [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md)。`CONFIG_POSIX_MQUEUE_SYSCTL` 关闭时 `setup_mq_sysctls()` 是返回 true 的空桩(`include/linux/ipc_namespace.h:194`)。

### 4.15 `ipc/syscall.c:20(ksys_ipc)` —— 拆出 `version` 后按 `call` 分发

```c
int ksys_ipc(unsigned int call, int first, unsigned long second,
	unsigned long third, void __user * ptr, long fifth)
{
	int version, ret;
	version = call >> 16; /* hack for backward compatibility */
	call &= 0xffff;
	switch (call) {
	case SEMOP:
		return ksys_semtimedop(first, (struct sembuf __user *)ptr,
				       second, NULL);
	case SEMTIMEDOP:
		if (IS_ENABLED(CONFIG_64BIT))
			return ksys_semtimedop(first, ptr, second,
			        (const struct __kernel_timespec __user *)fifth);
		else if (IS_ENABLED(CONFIG_COMPAT_32BIT_TIME))
			return compat_ksys_semtimedop(first, ptr, second,
			        (const struct old_timespec32 __user *)fifth);
		else
			return -ENOSYS;
	case SEMGET:
		return ksys_semget(first, second, third);
	case SEMCTL: {
		unsigned long arg;
		if (!ptr)
			return -EINVAL;
		if (get_user(arg, (unsigned long __user *) ptr))
			return -EFAULT;
		return ksys_old_semctl(first, second, third, arg);
	}
```

`SEMTIMEDOP` 的分支说明老系统调用也要面对 2038 问题:64 位内核把 `fifth` 当 `__kernel_timespec *`;32 位内核只在其 `old_timespec32 *` 版本被编译进来时才可用,否则 `-ENOSYS`。`SEMCTL` 的 `ptr` 不是结构体而是指向 `unsigned long` 的指针,`get_user()` 后交 `ksys_old_semctl()`,版本位在 `third` 的 `cmd` 里。`SYSCALL_DEFINE6(ipc)`(`ipc/syscall.c:110`)只是薄封装;s390 的五参数封装见 §3.6。

### 4.16 `ipc/syscall.c:59(ipc_kludge)` —— `ksys_ipc()` 续:`MSGRCV` 的打包参数与 `SHMAT` 的版本分支

```c
	case MSGRCV:
		switch (version) {
		case 0: {
			struct ipc_kludge tmp;	/* ptr == NULL 时 -EINVAL */
			if (copy_from_user(&tmp,
					   (struct ipc_kludge __user *) ptr,
					   sizeof(tmp)))
				return -EFAULT;
			return ksys_msgrcv(first, tmp.msgp, second,
					   tmp.msgtyp, third);
		}
		default:
			return ksys_msgrcv(first,
					   (struct msgbuf __user *) ptr,
					   second, fifth, third);
		}
	case SHMAT:	/* ... MSGGET / MSGCTL 略 ... */
		switch (version) {
		default: {
			unsigned long raddr;
			ret = do_shmat(first, (char __user *)ptr,
				       second, &raddr, SHMLBA);
			if (ret)
				return ret;
			return put_user(raddr, (unsigned long __user *) third);
		}
		case 1:
			return -EINVAL;	/* 2.2 时代 iBCS2 的内核内部入口 */
		}
```

`MSGRCV`:`ptr` 为 NULL 时返回 `-EINVAL`;`msgrcv(2)` 需要 5 个参数(`msqid, msgp, msgsz, msgtyp, msgflg`),`ipc(2)` 只剩 4 个可用槽位,于是 `version == 0` 时用 `struct ipc_kludge{msgp, msgtyp}`(`include/uapi/linux/ipc.h:58`)把两个"多出来"的值打包,`first/second/third` 分别是 msqid/msgsz/msgflg;非零版本则把 `ptr` 当缓冲区、`fifth` 当 msgtyp。`SHMAT`:`shmat(2)` 既返回错误码又要返回附加地址,所以地址经 `third` 指针写回;`do_shmat()`(`ipc/shm.c:1504`)的 `SHMLBA` 参数在此硬编码为 `SHMLBA`,compat 版改用 `COMPAT_SHMLBA`(`ipc/syscall.c:120`,arm64 定义为 `4*PAGE_SIZE`,`arch/arm64/include/asm/shmparam.h:13`)。

### 4.17 `ipc/syscall.c:130(compat_ksys_ipc)` —— 32 位用户态的同一棵分发树

```c
int compat_ksys_ipc(u32 call, int first, int second,
	u32 third, compat_uptr_t ptr, u32 fifth)
{
	int version;
	u32 pad;
	version = call >> 16; /* hack for backward compatibility */
	call &= 0xffff;
	switch (call) {
	/* ... SEMOP / SEMTIMEDOP / SEMGET / MSGSND 略 ... */
	case SEMCTL:
		if (!ptr)	/* SEMCTL/MSGRCV 的指针为 NULL 时 -EINVAL */
			return -EINVAL;
		if (get_user(pad, (u32 __user *) compat_ptr(ptr)))
			return -EFAULT;
		return compat_ksys_old_semctl(first, second, third, pad);
	case MSGRCV: {
		void __user *uptr = compat_ptr(ptr);
		if (first < 0 || second < 0)
			return -EINVAL;
		if (!version) {
			struct compat_ipc_kludge ipck;
			if (copy_from_user(&ipck, uptr, sizeof(ipck)))
				return -EFAULT;
			return compat_ksys_msgrcv(first, ipck.msgp, second,
						 ipck.msgtyp, third);
		}
		return compat_ksys_msgrcv(first, ptr, second, fifth, third);
	}
```

与原生版的差异全在"宽度":`call`/`third`/`fifth` 变 `u32`,`SEMCTL` 读的是 32 位 `pad`,`MSGRCV` 多了 `first < 0 || second < 0` 的检查(msqid/msgsz 在原生版由 `int`/`unsigned long` 自然约束,这里参数都是 32 位无符号,负数会绕过),`ipc_kludge` 换成 `compat_ipc_kludge`(`ipc/syscall.c:124`)。后续 `SHMAT` 用 `compat_ulong_t` 写回地址(`:192`)。整段只在 `CONFIG_ARCH_WANT_OLD_COMPAT_IPC`(`arch/Kconfig:630`,mips/powerpc/sparc/x86 选择)下编译,入口 `COMPAT_SYSCALL_DEFINE6(ipc)`(`ipc/syscall.c:205`)就是 x86-32 表里 `arch/x86/entry/syscalls/syscall_32.tbl:132` 的 `compat_sys_ipc`。

### 4.18 `ipc/compat.c:38(get_compat_ipc64_perm)` —— 两种用户态权限结构的来回转换

```c
int get_compat_ipc64_perm(struct ipc64_perm *to,
			  struct compat_ipc64_perm __user *from)
{
	struct compat_ipc64_perm v;
	if (copy_from_user(&v, from, sizeof(v)))
		return -EFAULT;
	to->uid = v.uid;
	to->gid = v.gid;
	to->mode = v.mode;
	return 0;
}

void to_compat_ipc_perm(struct compat_ipc_perm *to, struct ipc64_perm *from)
{
	to->key = from->key;
	SET_UID(to->uid, from->uid);
	SET_GID(to->gid, from->gid);
	SET_UID(to->cuid, from->cuid);
	SET_GID(to->cgid, from->cgid);
	to->mode = from->mode;
	to->seq = from->seq;
}
```

`get_*` 服务 `IPC_SET`:只取 uid/gid/mode 三个可写字段(`ipc/compat.c:38` 是 `IPC_64` 版,`:50` 是 `IPC_OLD` 版,结构分别为 `compat_ipc64_perm`(`include/asm-generic/compat.h:109`)与 `compat_ipc_perm`(`ipc/util.h:259`));`to_*` 服务 `IPC_STAT`,把内核 `ipc64_perm` 展开(调用者已用 `kernel_to_ipc64_perm()` 换算到当前 user namespace,01 篇 §4.14)。`SET_UID()`(`include/linux/highuid.h:70`)在目标字段是 16 位且放不下时写 overflowuid(默认 65534,`include/linux/highuid.h:41`,转换宏 `:47`);`compat_ipc64_perm` 的 32 位 uid 字段无需转换,所以 `to_compat_ipc64_perm()`(`ipc/compat.c:62`)直接赋值。选择哪一种由 `compat_ipc_parse_version()`(`ipc/util.h:275`)剥出的版本位决定,调用点见 `compat_ksys_old_semctl()`(`ipc/sem.c:1825`)、`compat_ksys_old_msgctl()`(`ipc/msg.c:780`)、`compat_ksys_old_shmctl()`(`ipc/shm.c:1483`)。本文件只在 `CONFIG_SYSVIPC_COMPAT`(`init/Kconfig:496`)下编译(`ipc/Makefile:6`)。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_IPC_NS` | `init/Kconfig:1443` | 编译 `namespace.o`(`ipc/Makefile:10`);关闭时 `copy_ipcs()` 对 `CLONE_NEWIPC` 返回 `-EINVAL`,`get/put_ipc_ns()` 为空(`include/linux/ipc_namespace.h:159`–`:180`),`ipcns_operations` 为 NULL(`include/linux/ns/ns_common_types.h:178`) |
| `CONFIG_SYSVIPC_SYSCTL` | `init/Kconfig:490` | 编译 `ipc_sysctl.o`(`ipc/Makefile:8`),`ipc_mni*` 变为可调变量,`ipcmni_extend` 生效;关闭时 `setup_ipc_sysctls()` 返回 true(`include/linux/ipc_namespace.h:212`) |
| `CONFIG_POSIX_MQUEUE_SYSCTL` | `init/Kconfig:516` | 编译 `mq_sysctl.o`(`ipc/Makefile:11`);关闭时 `setup_mq_sysctls()` 为空桩(`include/linux/ipc_namespace.h:194`) |
| `CONFIG_SYSVIPC_COMPAT` | `init/Kconfig:496` | `COMPAT && SYSVIPC` 时默认开,编译 `compat.o`(`ipc/Makefile:6`) |
| `CONFIG_ARCH_WANT_OLD_COMPAT_IPC` | `arch/Kconfig:630` | 编译 `compat_ksys_ipc()`;同时 `select ARCH_WANT_COMPAT_IPC_PARSE_VERSION`(`arch/Kconfig:627`);mips/powerpc/sparc/x86 选择 |
| `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` | `arch/Kconfig:624` | 编译 `ipc_parse_version()`,x86(`arch/x86/Kconfig:14`)等十一个架构选择;`ipc(2)` 的 `*CTL` 子调用依赖它 |
| `CONFIG_CHECKPOINT_RESTORE` | `init/Kconfig:1483` | 多出 `*_next_id` 三个 sysctl 与 `ipc_permissions()` 的 0666 分支 |
| `CONFIG_PROC_FS` | `include/linux/proc_ns.h:57` | 关闭时 `proc_alloc_inum()` 固定返回 1(`__ns_common_init()` 仍可用) |

### 5.2 sysctl `kernel.*`(`ipc/ipc_sysctl.c:76`–`:181`)

| 文件 | 字段 | 默认值(来源) | 取值范围 / 处理函数 |
| ---- | ---- | ------------- | ------------------- |
| `shmmax` | `shm_ctlmax` | `SHMMAX` = `ULONG_MAX - (1<<24)`(`include/uapi/linux/shm.h:20`,`ipc/shm.c:111`) | `proc_doulongvec_minmax` |
| `shmall` | `shm_ctlall` | `SHMALL`(同上,`:21`) | `proc_doulongvec_minmax`;按命名空间单独计页(`Documentation/admin-guide/sysctl/kernel.rst:1350`) |
| `shmmni` | `shm_ctlmni` | `SHMMNI` = 4096(`:19`) | `[0, ipc_mni]`,`proc_dointvec_minmax` |
| `shm_rmid_forced` | `shm_rmid_forced` | 0(`ipc/shm.c:114`) | `[0, 1]`,`proc_ipc_dointvec_minmax_orphans`;语义见 `Documentation/admin-guide/sysctl/kernel.rst:1384` |
| `msgmax` | `msg_ctlmax` | `MSGMAX` = 8192(`include/uapi/linux/msg.h:78`,`ipc/msg.c:1310`) | `[0, INT_MAX]` |
| `msgmni` | `msg_ctlmni` | `MSGMNI` = 32000(`:77`) | `[0, ipc_mni]` |
| `msgmnb` | `msg_ctlmnb` | `MSGMNB` = 16384(`:79`) | `[0, INT_MAX]`;三者说明见 `Documentation/admin-guide/sysctl/kernel.rst:648` |
| `auto_msgmni` | (无,`dummy`) | 读为 0 | 空操作,§4.12 |
| `sem` | `sem_ctls[4]` | `SEMMSL`/`SEMMNS`/`SEMOPM`/`SEMMNI` = 32000/32000²/500/32000(`include/uapi/linux/sem.h:80`–`:83`,`ipc/sem.c:251`–`:254`) | `proc_ipc_sem_dointvec`,semmni ∈ `[0, ipc_mni]` |
| `sem_next_id`/`msg_next_id`/`shm_next_id` | `ids[*].next_id` | -1 | 0444,`CAP_CHECKPOINT_RESTORE` 下 0666(`Documentation/admin-guide/sysctl/kernel.rst:664`) |

所有值都是"创建对象时检查"的限额,修改不会追溯已存在的对象;`ipc_mni` 的默认 32768 与扩展值 16777216 见 §5.4。

### 5.3 sysctl `fs.mqueue.*`(`ipc/mq_sysctl.c:23`–`:67`)

| 文件 | 字段 | 默认值 | 取值范围 |
| ---- | ---- | ------ | -------- |
| `queues_max` | `mq_queues_max` | `DFLT_QUEUESMAX` = 256 | `proc_dointvec`,无钳位 |
| `msg_max` | `mq_msg_max` | `DFLT_MSGMAX` = 10 | `[MIN_MSGMAX=1, HARD_MSGMAX=65536]` |
| `msgsize_max` | `mq_msgsize_max` | `DFLT_MSGSIZEMAX` = 8192 | `[MIN_MSGSIZEMAX=128, HARD_MSGSIZEMAX=16MiB]` |
| `msg_default` | `mq_msg_default` | `DFLT_MSG` = 10 | 同 `msg_max` |
| `msgsize_default` | `mq_msgsize_default` | `DFLT_MSGSIZE` = 8192 | 同 `msgsize_max` |

常量在 `include/linux/ipc_namespace.h:118`–`:126`,初始化在 `mq_init_ns()`(`ipc/mqueue.c:1630`–`:1635`),文档 `Documentation/admin-guide/sysctl/fs.rst:288`;它们如何影响 `mq_open()` 归 05 篇。

### 5.4 启动参数 `ipcmni_extend`

`Documentation/admin-guide/kernel-parameters.txt:2721`:`[KNL,EARLY]`,把 SysV IPC 标识符上限从 32,768 扩到 16,777,216。实现见 §4.13;代价是 seq 字段从 16 位缩到 7 位(01 篇 §2.3)。此外 `/proc/sys/user/max_ipc_namespaces`(`kernel/ucount.c:80`)限制每个 user namespace 层级可创建的 IPC 命名空间数(§4.1)。

## 6. 与其他模块的交互

### 6.1 上下游

| 模块 | 接口 | 说明 |
| ---- | ---- | ---- |
| 进程创建/退出 | `copy_namespaces()`、`create_new_namespaces()`(`kernel/nsproxy.c:88`)、`unshare_nsproxy_namespaces()`(`:211`)、`commit_nsset()`(`:535`)、`exit_nsproxy_namespaces()`(`:263`)、`kernel/exit.c:979`–`:986` | 见 [../process/59-namespace.md](../process/59-namespace.md)、[../process/04-process.md](../process/04-process.md) |
| 命名空间框架 | `ns_common_init()`、`ns_ref_*()`(`include/linux/ns_common.h`)、`ns_tree_*()`(`include/linux/nstree.h`)、`nsproxy_ns_active_get/put()`(`fs/nsfs.c:691`)、`ns_get_path()` | 两级引用计数与 ns 树 |
| ucounts / user namespace | `inc_ucount()`、`dec_ucount()`(`kernel/ucount.c:218`)、`get_user_ns()`、`ns_capable()` | 层级配额与权限,见 [../process/61-cred.md](../process/61-cred.md) |
| mqueuefs / VFS | `mq_init_ns()`、`mq_clear_sbinfo()`(`ipc/mqueue.c`)、`fc_mount_longterm()`、`mnt_make_shorterm()`、`mntput()`(`fs/namespace.c`) | 内部挂载的生命周期,见 [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) |
| sysctl / proc | `setup_sysctl_set()`、`__register_sysctl_table()`(`fs/proc/proc_sysctl.c`)、`/proc/<pid>/ns/ipc`(`fs/proc/namespaces.c`)、nsfs(`fs/nsfs.c`) | 见 [../fs/14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md) |
| RCU / workqueue / llist / refcount | `synchronize_rcu()`、`schedule_work()`/`flush_work()`、`llist_add()`/`llist_del_all()`、`refcount_dec_and_lock()` | 见 [../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)、[../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md) |
| 系统调用层 | `SYSCALL_DEFINE6(ipc)`、`COMPAT_SYSCALL_DEFINE6(ipc)`(`ipc/syscall.c:110`、`:205`)、`COND_SYSCALL(ipc)`(`kernel/sys_ni.c:371`) | 见 [../syscall/10-syscall.md](../syscall/10-syscall.md) |

### 6.2 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | IPC 整体架构 |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | 通用层:ipc_ids、标识符、权限与 RCU 生命周期 |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | SysV 消息队列 |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | SysV 信号量 |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | SysV 共享内存 |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | POSIX 消息队列 |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、每命名空间 sysctl、`ipc(2)` 多路复用与 compat(本篇) |

## 7. 参考资料

- `ipc/namespace.c:23`、`:119`、`:186` 注释:工作队列的动机、`free_ipcs` 契约、`mq_lock` 与 mqueuefs 的竞争。
- `include/linux/ns/ns_common_types.h:44`–`:108`:两级引用计数模型的完整说明;`include/linux/ns/nstree_types.h:9`–`:53`:命名空间树节点;`include/linux/nstree.h:62`–`:89`:`ns_tree_add_raw`/`add`/`remove` 的注释。
- `fs/namespace.c:1508`–`:1517`:`mnt_make_shorterm()` 的契约;`fs/namespace.c:6563`–`:6572`:`kern_unmount()`。
- `fs/proc/proc_sysctl.c:1329`–`:1371`:`__register_sysctl_table()` 的注释;`include/linux/sysctl.h:253`–`:294`:三张 sysctl 结构。
- `ipc/syscall.c:2`–`:7`:对 `ipc(2)` 的评价;`include/uapi/linux/ipc.h:53`–`:79`:`ipc_kludge` 与子调用编号。
- `Documentation/admin-guide/sysctl/kernel.rst:74`(`auto_msgmni`)、`:648`(`msgmax` 等)、`:664`(`*_next_id`)、`:1350`–`:1392`(`shmall`/`shmmax`/`shmmni`/`shm_rmid_forced`);`Documentation/admin-guide/sysctl/fs.rst:288`(`/proc/sys/fs/mqueue`)。
- `Documentation/admin-guide/kernel-parameters.txt:2721`:`ipcmni_extend`。
- `include/uapi/linux/nsfs.h:43`–`:93`:nsfs ioctl、初始 inode 号/id 与 `enum ns_type`;`kernel/nstree.c:751`:`listns(2)`。
- man-pages:`ipc(2)`、`clone(2)`、`unshare(2)`、`setns(2)`、`svipc(7)`、`sysctl(8)`;相邻文档:[../process/59-namespace.md](../process/59-namespace.md)、[../fs/14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)、[../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)、[../syscall/10-syscall.md](../syscall/10-syscall.md)。
