# 04 System V 共享内存:shmget/shmat/shmdt/shmctl

> **对应源码**:`ipc/shm.c`、`include/linux/shm.h`、`include/uapi/linux/shm.h`、`ipc/util.c`、`mm/shmem.c`、`mm/hugetlb.c`、`fs/hugetlbfs/inode.c`、`mm/mmap.c`、`mm/vma.c`
> **内核版本**:v7.3.9

## 1. 概述

System V 共享内存(System V shared memory segment,共享内存段,下文简称 SysV 共享内存)是 SysV IPC 三件套里**唯一以传数据为目的、也是最快的一种**:`shmget(2)` 创建一个段之后,多个进程用 `shmat(2)` 把同一段物理页映射进各自的地址空间,此后读写不再经过内核 —— 没有 `msgsnd`/`msgrcv` 那样的两次拷贝,也不需要像信号量那样每次操作都进内核拿锁;内核只在创建、映射(attach,挂接)、解除(detach,解除挂接)和控制四个时刻介入。

它在内核中的位置可以概括为"**一层很薄的 IPC 对象管理套在内存管理之上**":`ipc/shm.c` 只有 1866 行,一个段在内核里是一个 `struct shmid_kernel`(`ipc/shm.c:53`),它真正持有的内存来自一个**文件** —— 普通段是 `shmem_kernel_file_setup()` 在内部 tmpfs 挂载上创建的未链接文件(`mm/shmem.c:5948`),带 `SHM_HUGETLB` 的段是 `hugetlb_file_setup()` 创建的 hugetlbfs 文件(7.3.9 位于 `fs/hugetlbfs/inode.c:1514`);`shmat(2)` 本质上是一次 `mmap(MAP_SHARED)`(`ipc/shm.c:1647` 直接调 `do_mmap()`),`shmdt(2)` 本质上是一次 `munmap`(`ipc/shm.c:1772` 调 `do_vmi_align_munmap()`),缺页由 VMA(虚拟内存区域)的 `vm_ops->fault` 直接转发给 shmem/hugetlb 的缺页处理(`ipc/shm.c:540(shm_fault)`)。IPC 层自己要管的只有三件事:id 与权限、attach 计数与"标记销毁后何时真正销毁"、以及 `SHM_LOCK` 的 mlock 记账。

四个系统调用入口是 `ipc/shm.c:847(shmget)`、`ipc/shm.c:1679(shmat)`、`ipc/shm.c:1820(shmdt)`、`ipc/shm.c:1281(shmctl)`,分别收敛到 `ksys_shmget`/`do_shmat`/`ksys_shmdt`/`ksys_shmctl` 供 `ipc(2)` 多路复用器与 compat(32 位兼容层)复用;按 key 查找、id 分配、权限位检查复用 [01-ipc-common.md](./01-ipc-common.md) 的通用层,命名空间与 sysctl 的注册归 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

本文结构:§2 讲 `shmid_kernel`、两层文件与 `shm_file_data`、uAPI 结构与标志、命名空间限制;§3 用两张图给出"段—文件—VMA—页"的对象关系和"attach 计数 × RMID"的生命周期状态机,再按创建、映射、解除、shmctl、锁规则展开,并单列与旧版本的差异;§4 走读 17 个关键函数;§5 列出 Kconfig/sysctl/proc;§6 讲与 mmap、shmem/hugetlbfs、进程生命周期的接口并给出本系列索引。

## 2. 关键数据结构

### 2.1 内核对象:`struct shmid_kernel`(`ipc/shm.c:53`)

| 字段 | 含义 |
| --- | --- |
| `shm_perm` | `struct kern_ipc_perm`:key、id/序列号、uid/gid/cuid/cgid、`mode`(低 9 位是权限,高位是私有标志 `SHM_DEST`/`SHM_LOCKED`)、自旋锁 `lock`、`refcount`、`deleted`;01 篇详述 |
| `shm_file` | 段的"本体":shmem 或 hugetlbfs 文件。`shm_destroy()` 先把它置 NULL 再 `fput()`(`ipc/shm.c:334`–`340`),`__shm_open()` 用指针比较识别"id 已被复用" |
| `shm_nattch` | 当前 attach 计数。**每个持有该段克隆文件的 VMA 计 1**(fork、split 都会 +1),不是"进程数";销毁时机由它决定 |
| `shm_segsz` | 用户请求的字节数(不按页对齐);`newseg()` 用 `(size + PAGE_SIZE - 1) >> PAGE_SHIFT` 折算页数 |
| `shm_atim`/`shm_dtim`/`shm_ctim` | 最近 attach / detach / 创建或 `IPC_SET` 的时间(`ktime_get_real_seconds()`) |
| `shm_cprid`/`shm_lprid` | 创建者与最近操作者的 `struct pid`;`shmctl_stat()` 用 `pid_vnr()` 换算到调用者所在的 pid 命名空间 |
| `mlock_ucounts` | `SHM_LOCK` 时记账用的 `struct ucounts`(持引用),`SHM_UNLOCK`/销毁时用它解除 `RLIMIT_MEMLOCK` 记账 |
| `shm_creator`/`shm_clist` | 创建者 task 与它挂在该 task `sysvshm.shm_clist` 上的链表节点;`shm_clist` 为空 ⇔ 创建者已退出或段已被 `ipc_rmid()`。读写都需 `task_lock(shm_creator)` |
| `ns` | 所属 `ipc_namespace`;`shp` 的生命周期总是短于 `ns`(`ipc/shm.c:462`–`467` 的注释),所以 `exit_shm()` 可以直接读它 |

`__randomize_layout`(`ipc/shm.c:78`)让字段顺序在编译期随机化。两个私有标志是 `SHM_DEST 01000`("最后一个 detach 时销毁")与 `SHM_LOCKED 02000`("不会被换出")(`ipc/shm.c:81`–`82`),它们复用 `shm_perm.mode` 的高字节,而 `/proc/sysvipc/shm` 的 `perms` 列以八进制原样打印 `mode`(`%4o`,`ipc/shm.c:1844`),所以已标记销毁的段会多出 `1000` 位。

### 2.2 两层文件:克隆的 `struct file` 与 `struct shm_file_data`(`ipc/shm.c:84`)

每次 `shmat()` 都从 `shp->shm_file`(下称 base 文件)**克隆**出一个新的 `struct file`(`alloc_file_clone()`,`ipc/shm.c:1612`),挂在 `vma->vm_file` 上;克隆文件的 `private_data` 指向一个 `struct shm_file_data`:

| `shm_file_data` 字段 | 含义 |
| --- | --- |
| `id` | 段 id(含序列号);增减 attach 计数时用它 `shm_lock(ns, id)` 找回 `shp` |
| `ns` | `get_ipc_ns()` 取过引用的命名空间,`shm_release()` 时 `put_ipc_ns()`;这是"段可以比创建者的命名空间活得久"的关键 |
| `file` | base 文件(`get_file()` 取过引用);`__shm_open()` 比较 `shp->shm_file != sfd->file` 识别"id 已被另一个段复用" |
| `vm_ops` | `shm_mmap()` 从底层文件"抄"来的真正 vm_ops:`shmem_anon_vm_ops`(`mm/shmem.c:5361`)或 `hugetlb_vm_ops`(`mm/hugetlb.c:4874`);`shm_vm_ops` 的每个回调都转发给它 |

克隆文件与 base 文件共享同一个 `f_path`(dentry 名为 `SYSV%08x` 格式的 key,`ipc/shm.c:740`)和同一个 `f_mapping`(即同一个 page cache(页缓存)),但 `f_op` 被换成 `shm_file_operations`(`ipc/shm.c:660`)或带 `FOP_HUGE_PAGES` 的 `shm_file_operations_huge`(`ipc/shm.c:673`,`include/linux/fs.h:1976`),`is_file_hugepages()`(`include/linux/hugetlb.h:521`)正是靠这个标志位识别大页段;打开模式由 `SHM_RDONLY` 决定为 `O_RDONLY`/`O_RDWR`(`ipc/shm.c:1547`–`1555`),`do_mmap()` 用 `FMODE_WRITE` 拒绝对只读文件的可写映射。访问器是宏 `shm_file_data(file)`(`ipc/shm.c:91`),它把 `private_data` 强制转成 `struct shm_file_data *`。

### 2.3 `shm_file_operations` 与 `shm_vm_ops`

| 回调 | 位置 | 作用 |
| --- | --- | --- |
| `.mmap = shm_mmap` | `ipc/shm.c:593` | 唯一的"必经之路":attach 计数 +1、调用底层 `->mmap`、把 `vma->vm_ops` 换成 `shm_vm_ops` |
| `.release = shm_release` | `ipc/shm.c:620` | 克隆文件最后一个引用消失:释放 `ns` 引用、`fput` base 文件、`kfree(sfd)` |
| `.get_unmapped_area = shm_get_unmapped_area` | `ipc/shm.c:650` | 转发给 base 文件的 `->get_unmapped_area`:shmem 为透明大页对齐做额外尝试(`mm/shmem.c:2799`),hugetlbfs 按大页尺寸对齐(`fs/hugetlbfs/inode.c:173`) |
| `.fsync`/`.fallocate`/`.llseek` | `ipc/shm.c:631`、`ipc/shm.c:640` | 转发到底层文件,让克隆文件对内核内部调用者表现得像底层文件;克隆文件的 fd 正常不暴露给用户态 |
| `shm_vm_ops.open/close` | `ipc/shm.c:683` | fork/split 时 `shm_open()` → nattch+1;VMA 销毁时 `shm_close()` → nattch−1 并判定是否销毁 |
| `shm_vm_ops.fault` | `ipc/shm.c:540` | `sfd->vm_ops->fault(vmf)`,最终落到 `shmem_fault`(`mm/shmem.c:2769`)或 `hugetlb_vm_op_fault`(`mm/hugetlb.c:4849`) |
| `.may_split`/`.pagesize` | `ipc/shm.c:548`、`ipc/shm.c:559` | 转发(`hugetlb_vm_op_split`/`hugetlb_vm_op_pagesize`);shmem 没有这两个回调,`pagesize` 回退为 `PAGE_SIZE` |
| `.set_policy`/`.get_policy` | `ipc/shm.c:571`、`ipc/shm.c:581`(`CONFIG_NUMA`) | 转发给 shmem 的共享 mempolicy(内存策略),细节见 [44-mm-numa.md](../memory/44-mm-numa.md) |

### 2.4 uAPI 结构、标志与命令字

| 结构/宏 | 字段 / 值 | 定义位置 | 说明 |
| --- | --- | --- | --- |
| `struct shmid_ds`(`IPC_OLD` 布局) | `ipc_perm`、`int shm_segsz`、`__kernel_old_time_t` 三个时间、`unsigned short shm_nattch` | `include/uapi/linux/shm.h:25` | `copy_shmid_to_user()` 的 `IPC_OLD` 分支逐字段转换 |
| `struct shmid64_ds`(`IPC_64` 布局) | `ipc64_perm`、`__kernel_size_t shm_segsz`、32 位平台另有 `shm_*time_high` | `include/uapi/asm-generic/shmbuf.h:27` | 内核内部的工作格式也是它(`struct shmid64_ds`) |
| `struct shminfo`/`shminfo64` | `shmmax`、`shmmin`、`shmmni`、`shmseg`、`shmall` | `include/uapi/linux/shm.h:90`、`include/uapi/asm-generic/shmbuf.h:49` | `IPC_INFO` 的输出 |
| `struct shm_info` | `used_ids`、`shm_tot`、`shm_rss`、`shm_swp`、`swap_attempts`、`swap_successes` | `include/uapi/linux/shm.h:98` | `SHM_INFO` 的输出 |
| `SHMMIN`/`SHMMNI`/`SHMMAX`/`SHMALL` | `1` / `4096` / `ULONG_MAX - (1UL << 24)` / 同左(页) | `include/uapi/linux/shm.h:18`–`21` | 命名空间初值,后三者可被 sysctl 覆盖 |
| `SHM_R`/`SHM_W` | `0400` / `0200` | `include/uapi/linux/shm.h:46` | 低 9 位即权限位;`IPC_CREAT`/`IPC_EXCL`(`include/uapi/linux/ipc.h:25`)占第 9、10 位 |
| `SHM_HUGETLB` | `04000` | `include/uapi/linux/shm.h:49` | 用 hugetlbfs 而非 shmem |
| `SHM_NORESERVE` | `010000` | `include/uapi/linux/shm.h:50` | 跳过 shmem 的 overcommit 预记账 / hugetlb 的大页预留(§4.1) |
| `SHM_HUGE_SHIFT`/`SHM_HUGE_MASK`/`SHM_HUGE_*` | 大页尺寸编码 | `include/uapi/linux/shm.h:56`–`70` | 与 `SHM_HUGETLB` 组合指定 64KB…16GB |
| `SHM_RDONLY`/`SHM_RND`/`SHM_REMAP`/`SHM_EXEC` | `010000`/`020000`/`040000`/`0100000` | `include/uapi/linux/shm.h:74`–`77` | `shmat()` 标志 |
| `SHM_LOCK`/`SHM_UNLOCK` | `11` / `12` | `include/uapi/linux/shm.h:81` | 需 `CAP_IPC_LOCK`,或是段的属主/创建者且(仅 `SHM_LOCK`)有 `RLIMIT_MEMLOCK` 额度 |
| `SHM_STAT`/`SHM_INFO`/`SHM_STAT_ANY` | `13` / `14` / `15` | `include/uapi/linux/shm.h:85` | Linux 扩展命令,返回值是完整 id 而非 0 |

### 2.5 命名空间限制与进程侧链表

| 字段 | 定义位置 | 说明 |
| --- | --- | --- |
| `ns->shm_ctlmax` | `include/linux/ipc_namespace.h:43` | 单段最大字节数(sysctl `kernel.shmmax`);`newseg()` 以 `size > ns->shm_ctlmax` 拒绝 |
| `ns->shm_ctlall` | `include/linux/ipc_namespace.h:44` | 全命名空间总页数上限(`kernel.shmall`);不随 fork 继承 |
| `ns->shm_tot` | `include/linux/ipc_namespace.h:45` | 当前总页数;`newseg()` 加、`shm_destroy()` 减 |
| `ns->shm_ctlmni` | `include/linux/ipc_namespace.h:46` | 段数上限(`kernel.shmmni`),作为 `ipc_addid()` 的 limit |
| `ns->shm_rmid_forced` | `include/linux/ipc_namespace.h:51` | 置 1 后"nattch 为 0 即销毁";写入时顺带触发 `shm_destroy_orphaned()` |
| `ns->ids[IPC_SHM_IDS]` | `include/linux/ipc_namespace.h:32` | idr + key 哈希表 + `rwsem`,宏 `shm_ids(ns)`(`ipc/shm.c:96`) |
| `task_struct->sysvshm.shm_clist` | `include/linux/sched.h:1198`、`include/linux/shm.h:13(struct sysv_shm)` | 该 task 创建的段的 `shm_clist` 串联表;`shm_init_task()`(`include/linux/shm.h:20`)在 `copy_process()` 里初始化(`kernel/fork.c:2300`) |

## 3. 核心流程

### 3.1 对象关系:段、文件、VMA 与页

```mermaid
flowchart LR
    subgraph IPC["ipc/shm.c:IPC 对象层"]
        SHP["struct shmid_kernel<br/>shm_perm.id = N<br/>shm_nattch / shm_segsz<br/>shm_creator / shm_clist"]
    end
    subgraph FS["文件层:每次 shmat 一个克隆"]
        BASE["base file = shp 的 shm_file<br/>shmem_kernel_file_setup()<br/>或 hugetlb_file_setup()<br/>dentry = SYSV%08x,i_ino = N"]
        CLONE["clone file = vma 的 vm_file<br/>alloc_file_clone()<br/>f_op = shm_file_operations<br/>private_data = sfd"]
        SFD["struct shm_file_data<br/>id / ns / file = base / vm_ops"]
    end
    subgraph MM["进程地址空间"]
        VMA["vm_area_struct<br/>vm_ops = shm_vm_ops<br/>vm_file = clone"]
        PTE["PTE → page cache 页<br/>shmem_fault / hugetlb_vm_op_fault"]
    end
    SHP -- "shm_file" --> BASE
    BASE -- "alloc_file_clone + get_file" --> CLONE
    CLONE -- "private_data" --> SFD
    SFD -- "file" --> BASE
    CLONE -- "do_mmap 后成为 vma 的 vm_file" --> VMA
    VMA -- "fault 回调转发" --> PTE
    PTE -. "页属于 base 的 address_space" .-> BASE
```

三个要点:(1)**控制路径**是 `id → shmid_kernel → base 文件`,**数据路径**是 `CPU → 页表 → 页`,映射建立后 `ipc/` 代码不再出现在读写路径上;(2)`shm_nattch` 数的是 VMA,一个进程多次 `shmat` 同一段、或 fork/split 出多个 VMA 都会各计一次;(3)base 文件是段的生命周期主体(`shp->shm_file` 持一份引用,每个 `sfd` 再持一份),克隆文件只是"这次 attach"的 VFS 外壳。

### 3.2 创建:`shmget()` → `ipcget()` → `newseg()`

```text
shmget(key, size, shmflg)                                        ipc/shm.c:847
 └─ ksys_shmget():组装 ipc_ops{getnew=newseg, associate=security_shm_associate,
 │                        more_checks=shm_more_checks} 与 ipc_params       :828
     └─ ipcget(ns, &shm_ids(ns), &shm_ops, &params)              ipc/util.c:670
         ├─ key == IPC_PRIVATE → ipcget_new() → down_write(rwsem) → newseg()   ipc/util.c:339
         └─ 否则 ipcget_public():按 key 查哈希表                 ipc/util.c:397
             ├─ 已存在:ipcperms + associate + shm_more_checks(已有段够不够大)  ipc/shm.c:817
             └─ 不存在且 IPC_CREAT → ipcget_new() → newseg();无 IPC_CREAT 则 -ENOENT
```

`newseg()`(`ipc/shm.c:702`,持 `shm_ids.rwsem` 写锁)按顺序做七件事:

1. **参数与配额**:`SHMMIN ≤ size ≤ ns->shm_ctlmax`(否则 `-EINVAL`)、`numpages << PAGE_SHIFT` 不溢出、`shm_tot + numpages ≤ shm_ctlall`(否则 `-ENOSPC`),见 `ipc/shm.c:715`–`723`。段数上限不在这里查,而是作为 `ipc_addid()` 的 limit(`ipc/shm.c:782`)。
2. **分配对象**:`kmalloc_obj(*shp, GFP_KERNEL_ACCOUNT)`(`ipc/shm.c:725`),低 9 位 `shmflg & S_IRWXUGO` 进 `shm_perm.mode`,然后 LSM 钩子 `security_shm_alloc()`(`security/security.c:3541`)。
3. **造文件**:`sprintf(name, "SYSV%08x", key)`(`ipc/shm.c:740`)。`SHM_HUGETLB` 时用 `hstate_sizelog()` 选 hstate,尺寸按大页向上取整,调 `hugetlb_file_setup(name, hugesize, acctflag, HUGETLB_SHMFS_INODE, ...)`(`ipc/shm.c:755`),它要求 `can_do_hugetlb_shm()`(有 `CAP_IPC_LOCK` 或在 `hugetlb_shm_group` 组内,`fs/hugetlbfs/inode.c:1494`),并立即 `hugetlb_reserve_pages()` 预留大页;否则调 `shmem_kernel_file_setup(name, size, acctflag)`(`ipc/shm.c:764`),其内部 `shmem_acct_size()`(`mm/shmem.c:177`)对整个文件大小做 overcommit 预记账,`SHM_NORESERVE` 只在 `sysctl_overcommit_memory != OVERCOMMIT_NEVER` 时通过 `VMA_NORESERVE_BIT` 跳过记账(`ipc/shm.c:762`–`764`、`mm/shmem.c:5903`–`5904`)。
4. **填元数据**:创建者 pid、时间戳、`shm_segsz`、`shm_nattch = 0`、`shm_file`、`shm_creator = current`(`ipc/shm.c:774`–`777`)。
5. **分配 id**:`ipc_addid(&shm_ids(ns), &shp->shm_perm, ns->shm_ctlmni)`(`ipc/shm.c:782`)插入 idr 与 key 哈希表,**成功时返回已加锁的对象**(它内部 `rcu_read_lock()` + `spin_lock`),所以函数末尾是 `ipc_unlock_object()` + `rcu_read_unlock()`(`ipc/shm.c:799`–`800`)。
6. **挂到创建者链表**:`shp->ns = ns`;`task_lock(current)` 下 `list_add(&shp->shm_clist, &current->sysvshm.shm_clist)`(`ipc/shm.c:786`–`789`)。
7. **收尾**:`file_inode(file)->i_ino = shp->shm_perm.id`(`ipc/shm.c:794`,让 `/proc/pid/maps` 的 inode 列就是 shmid,proc-ps 工具依赖这一点)、`ns->shm_tot += numpages`(`ipc/shm.c:796`),返回 id。

失败回滚分两档:`no_id`(已拿到文件但 id 分配失败:`fput(file)` + `ipc_rcu_putref`)与 `no_file`(文件创建失败:`call_rcu(shm_rcu_free)`)(`ipc/shm.c:803`–`811`)。按 key 命中已存在的段时,`ipcget_public()` 走的是 `ipc_check_perms()` → `associate` → `more_checks`,`shm_more_checks()`(`ipc/shm.c:817`)只做一件事:已有段的 `shm_segsz` 小于本次请求就返回 `-EINVAL`,因此"先创建大段、再按同一 key 请求更小的 size"是允许的。

### 3.3 映射:`shmat()` → `do_shmat()` → `do_mmap()` → `shm_mmap()`

`SYSCALL_DEFINE3(shmat)`(`ipc/shm.c:1679`)只负责把 `do_shmat()` 写入 `raddr` 的地址用 `force_successful_syscall_return()` 原样返回(避免被当成错误码);compat 版本传 `COMPAT_SHMLBA`(`ipc/shm.c:1697`)。`do_shmat()`(`ipc/shm.c:1504`)的主线:

| 步骤 | 行号 | 内容 |
| --- | --- | --- |
| ① 地址处理 | `ipc/shm.c:1524`–`1545` | 给了 `shmaddr` 且未按 `shmlba` 对齐:`SHM_RND` 则向下取整(`addr &= ~(shmlba - 1)`),取整到 0 且带 `SHM_REMAP` 则 `-EINVAL`;无 `SHM_RND` 时,除定义了 `__ARCH_FORCE_SHMLBA` 的架构(arm/mips 等)外要求页对齐。给了地址就置 `MAP_FIXED`;`shmaddr == NULL` 却带 `SHM_REMAP` 则 `-EINVAL` |
| ② 访问模式 | `ipc/shm.c:1547`–`1559` | `SHM_RDONLY` → `prot = PROT_READ`、`acc_mode = S_IRUGO`、`f_flags = O_RDONLY`;否则读写;`SHM_EXEC` 再加 `PROT_EXEC`/`S_IXUGO` |
| ③ 找对象并"临时占用" | `ipc/shm.c:1565`–`1603` | `shm_obtain_object_check()`(校验序列号)→ `ipcperms()` → `security_shm_shmat()` → `ipc_lock_object()` → `ipc_valid_object()`(防与 `shm_destroy()` 竞争)→ `base = get_file(shp->shm_file); shp->shm_nattch++; size = i_size_read(file_inode(base))` 后放锁。这个 +1 是**shmat 自己的临时计数**,保证在 `do_mmap()` 完成前没人能销毁段;真正的 attach 计数由 `shm_mmap()` 里的 `__shm_open()` 再 +1 |
| ④ 造克隆文件 | `ipc/shm.c:1606`–`1627` | `kzalloc_obj(*sfd)`;`alloc_file_clone(base, f_flags, huge ? &shm_file_operations_huge : &shm_file_operations)`;填 `sfd->id/ns/file`,`file->private_data = sfd` |
| ⑤ LSM 与锁 | `ipc/shm.c:1629`–`1636` | `security_mmap_file()`;`mmap_write_lock_killable(current->mm)`,被信号打断返回 `-EINTR` |
| ⑥ 冲突检查 | `ipc/shm.c:1638`–`1645` | 指定了地址且**没有** `SHM_REMAP`:`addr + size` 不得回绕、`[addr, addr+size)` 不得与任何 VMA 相交,否则 `-EINVAL`。有 `SHM_REMAP` 时跳过,交给 `MAP_FIXED` 替换原有映射 |
| ⑦ 建立映射 | `ipc/shm.c:1647` | `do_mmap(file, addr, size, prot, flags, EMPTY_VMA_FLAGS, 0, &populate, NULL)`,`pgoff` 恒为 0(整段映射) |
| ⑧ 收尾 | `ipc/shm.c:1653`–`1671` | 解 `mmap_lock`;`populate` 非零(仅在 `mlockall(MCL_FUTURE)` 等让 `mm->def_vma_flags` 带 `VMA_LOCKED_BIT` 的情况下,`mm/mmap.c:574`–`577`)则 `mm_populate()`;`fput(file)`(VMA 自己持一份引用);`out_nattch` 标签下 `down_write(rwsem)`、`shm_lock(ns, shmid)`、`shp->shm_nattch--`,然后 `shm_may_destroy()` 决定销毁还是解锁 |

第 ⑧ 步里 `shm_lock()` 的返回值**没有**做 `IS_ERR()` 检查,这不是疏忽:只要 `shm_nattch > 0`,段就一定还在 idr 里(见 §3.4 的不变量),而 `do_shmat()` 自己的那份计数直到此刻才归还。

步骤 ⑦ 之下的调用链(本篇只讲接口,`mmap_region()` 内部归 [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)):

```text
do_mmap()                       mm/mmap.c:338   校验 prot/flags、FMODE_WRITE、选地址(__get_unmapped_area → f_op->get_unmapped_area)
 └─ mmap_region()               mm/vma.c:3029
     └─ __mmap_new_file_vma()   mm/vma.c:2671  vma->vm_file = file; get_file()
         └─ mmap_file()         mm/internal.h:237
             └─ vfs_mmap()      include/linux/fs.h:2063  → file->f_op->mmap = shm_mmap()   ipc/shm.c:593
                 ├─ __shm_open(sfd)        shm_nattch++(VMA 的那份计数)、shm_atim/shm_lprid
                 ├─ vfs_mmap(sfd->file, vma)
                 │    ├─ shmem:compat_vma_mmap() → shmem_mmap_prepare() 设 vma->vm_ops = shmem_anon_vm_ops   mm/util.c:1279 / mm/shmem.c:2989
                 │    └─ hugetlb:hugetlbfs_file_mmap() 设 vma->vm_ops = &hugetlb_vm_ops                  fs/hugetlbfs/inode.c:99
                 ├─ sfd->vm_ops = vma->vm_ops   /* 抄下真正的 vm_ops */
                 └─ vma->vm_ops = &shm_vm_ops   /* 换成转发层 */
```

注意 `do_shmat()` 没有走 `vm_mmap_pgoff()`(`mm/util.c:565`,那是 `mmap(2)` 的路径),而是自己复刻了"`security_mmap_file()` + `mmap_write_lock_killable()` + `do_mmap()` + `mm_populate()`"这一串,区别是没有 `fsnotify_mmap_perm()` 与 userfaultfd 的 unmap-event 列表。

### 3.4 生命周期:`shm_nattch` × `SHM_DEST` 决定何时销毁

```mermaid
stateDiagram-v2
    state "存活·未挂接(nattch = 0)" as FREE
    state "存活·已挂接(nattch > 0)" as ATT
    state "已标记待销毁(SHM_DEST)" as MARK
    state "已销毁" as GONE
    [*] --> FREE : shmget() / newseg()
    FREE --> ATT : shmat() 成功
    ATT --> ATT : fork / split 触发 vm_ops 的 open,nattch 加一、碎片 close 使 nattch 减一
    ATT --> FREE : 最后一个 VMA 消失 → shm_close(),nattch = 0
    FREE --> GONE : IPC_RMID → do_shm_rmid() → shm_destroy()
    ATT --> MARK : IPC_RMID(nattch > 0)→ SHM_DEST,key 置 IPC_PRIVATE
    MARK --> MARK : 仍可按 id shmat(),fork / split / close 改变 nattch
    MARK --> GONE : nattch 降为 0 → shm_may_destroy() → shm_destroy()
    FREE --> GONE : shm_rmid_forced = 1 且创建者退出 → exit_shm()
    ATT --> GONE : shm_rmid_forced = 1 时 nattch 降为 0(无需 RMID)
    FREE --> GONE : shm_rmid_forced 写入 → shm_destroy_orphaned()(孤儿段)
    [*] --> GONE : 命名空间销毁 → shm_exit_ns() → free_ipcs()
```

整个生命周期只有一条判定规则,`shm_may_destroy()`(`ipc/shm.c:356`):

```c
static bool shm_may_destroy(struct shmid_kernel *shp)
{
	return (shp->shm_nattch == 0) &&
	       (shp->ns->shm_rmid_forced ||
		(shp->shm_perm.mode & SHM_DEST));
}
```

- **`IPC_RMID` 不是立即删除**。`shmctl_down()` → `do_shm_rmid()`(`ipc/shm.c:123`):若 `shm_nattch > 0`,只在 `mode` 里打上 `SHM_DEST`,并用 `ipc_set_key_private()` 把 key 改成 `IPC_PRIVATE`(`ipc/util.c:522`,同时从 key 哈希表摘除,此后再 `shmget(key)` 会创建新段);若 `shm_nattch == 0`,直接 `shm_destroy()`。已被标记的段仍可按 **id** `shmat()`,`do_shmat()` 用的是 `shm_obtain_object_check()` 而不检查 `SHM_DEST`。
- **销毁点只有一个**:`shm_destroy()`(`ipc/shm.c:329`),五个调用点都以 `shm_nattch == 0` 为前提(四个直接调 `shm_may_destroy()`,`do_shm_rmid()` 用等价的 `if (shp->shm_nattch)` 判断):`__shm_close()`(最后一个 detach)、`do_shmat()` 的 `out_nattch`(mmap 失败回滚)、`exit_shm()`(创建者退出且 `shm_rmid_forced`)、`shm_try_destroy_orphaned()`(sysctl 写入时的清理)、`do_shm_rmid()`(nattch 为 0 时的 RMID,以及命名空间销毁)。
- **不变量**:`shm_nattch > 0 ⇒ shp 仍在 idr 中且未释放`。因为所有通向 `ipc_rmid()` 的路径(`shm_destroy()` → `shm_rmid()`,`ipc/shm.c:336`)都以 `shm_nattch == 0` 为前提;`shm_exit_ns()` 里 `free_ipcs()` 对仍有 attach 的段也只会打标记(`ipc/namespace.c:127`)。
- **`shm_rmid_forced`** 把规则从"RMID 后等最后一个 detach"改成"nattch 一到 0 就销毁",它同时影响创建者退出时的处理(§3.5)。

### 3.5 解除:shmdt、fork/exit 与 shm_rmid_forced

- **`shmdt(shmaddr)`**:`ksys_shmdt()`(`ipc/shm.c:1714`)要求地址页对齐并拿 `mmap_lock` 写锁;MMU 下先用 `for_each_vma` 从 `addr` 起找一个满足 `vma->vm_ops == &shm_vm_ops && (vma->vm_start - addr)/PAGE_SIZE == vma->vm_pgoff` 的 VMA(这个等式说明该 VMA 是"从 `addr` 开始的那次映射"被 `mprotect`/`munmap` 切出来的碎片,或就是它本身),记下 `vm_file` 与段大小并解除它(`ipc/shm.c:1770`–`1773`);第二个循环在 `addr + PAGE_ALIGN(size)` 范围内继续解除**同一文件**的其余碎片(`ipc/shm.c:1791`–`1799`),`vm_file` 比较是为了排除 `mremap()` 搬进来的其他段。NOMMU 只解除 `vm_start == addr` 的那一个(`ipc/shm.c:1805`–`1810`)。真正的工作由 `remove_vma()` → `vma_close()`(`mm/vma.c:510`、`mm/internal.h:259`)→ `shm_close()` 完成。
- **fork**:`dup_mmap()`(`mm/mmap.c:1708`)复制 VMA 并 `get_file(vm_file)` 后调用 `tmp->vm_ops->open(tmp)`(`mm/mmap.c:1794`)→ `shm_open()` → `__shm_open()` → nattch+1;子进程因此是独立的 attach,**不会**继承创建者身份(`shm_clist` 不复制)。`mprotect`/`munmap` 切分 VMA 时 `__split_vma()` 同样调 `vm_ops->open`(`mm/vma.c:553`,第 595 行),所以一个段被切得越碎,nattch 越大 —— 这正是 `ksys_shmdt()` 要一次解除全部碎片的原因。
- **exit**:`do_exit()` 先 `exit_mm()`(`kernel/exit.c:974`)解除全部 VMA(每个 `shm_close()`),再 `exit_shm()`(`kernel/exit.c:980`)处理"我创建的段":遍历 `task->sysvshm.shm_clist`,若 `!ns->shm_rmid_forced` 只把段从链表上摘掉(段留下来,等以后 sysctl 置 1 时由 `shm_destroy_orphaned()` 清理);否则取 `ns` 与 `shp` 的引用后加锁,`shm_may_destroy()` 为真就销毁(`ipc/shm.c:475`–`530`)。
- **unshare(CLONE_NEWIPC)**:`ksys_unshare()`(`kernel/fork.c:3276`)先 `exit_shm(current)` 再 `shm_init_task(current)`(`kernel/fork.c:3351`–`3352`),即旧命名空间里的段按上面的规则结算,新链表从空开始。
- **sysctl 写入 `kernel.shm_rmid_forced`**:`proc_ipc_dointvec_minmax_orphans()`(`ipc/ipc_sysctl.c:20`)在写入成功且值为 1 时调 `shm_destroy_orphaned()`(`ipc/ipc_sysctl.c:32`),它持写锁遍历 idr,对 `shm_clist` 为空(创建者已退出)的段调用 `shm_try_destroy_orphaned()`(`ipc/shm.c:409`);因为 nattch 可以在只持对象锁时变化(fork 路径),这里先 `shm_lock_by_ptr()` 再判 `shm_may_destroy()`。

### 3.6 shmctl 命令分发

`ksys_shmctl()`(`ipc/shm.c:1227`)按 `cmd` 分发,`version` 参数区分 `IPC_64`/`IPC_OLD` 布局(`SYSCALL_DEFINE3(shmctl)` 固定传 `IPC_64`,`ksys_old_shmctl()` 用 `ipc_parse_version()` 从 `cmd` 高位解析):

| cmd | 处理函数 | 锁 | 说明 |
| --- | --- | --- | --- |
| `IPC_INFO` | `shmctl_ipc_info()`(`ipc/shm.c:1028`) | 读锁(仅 `ipc_get_maxidx`) | 返回 `shmmni = shmseg = shm_ctlmni`、`shmmax`、`shmall`、`shmmin`,函数值是最大索引;`copy_shminfo_to_user()` 兼容旧布局且把 `shmmax` 截到 `INT_MAX` |
| `SHM_INFO` | `shmctl_shm_info()`(`ipc/shm.c:1047`) | 读锁 | `used_ids`、`shm_tot`、`shm_get_stat()` 累加的 `shm_rss`/`shm_swp`;`swap_attempts/successes` 恒为 0 |
| `IPC_STAT`/`SHM_STAT`/`SHM_STAT_ANY` | `shmctl_stat()`(`ipc/shm.c:1067`) | RCU + 对象锁 | 前者用 `shm_obtain_object_check()` 并做 `S_IRUGO` 权限检查、返回 0;后两者用 `shm_obtain_object()`(可查已标记删除的 id),`SHM_STAT_ANY` 不做权限检查只审计,返回完整 id |
| `IPC_SET` | `shmctl_down()`(`ipc/shm.c:978`) | 写锁 + 对象锁 | `ipcctl_obtain_check()` 属主/创建者检查 → `ipc_update_perm()` → 刷新 `shm_ctim` |
| `IPC_RMID` | `shmctl_down()` → `do_shm_rmid()` | 写锁 + 对象锁 | §3.4 |
| `SHM_LOCK`/`SHM_UNLOCK` | `shmctl_do_lock()`(`ipc/shm.c:1151`) | RCU + 对象锁 | §4.13;hugetlbfs 段直接成功(本来就 pin 住) |
| 其他 | — | — | `-EINVAL` |

compat 路径 `compat_ksys_shmctl()`(`ipc/shm.c:1422`)复用同一组 `shmctl_*()`,只是用 `compat_shmid64_ds`/`compat_shminfo64`/`compat_shm_info` 读写用户缓冲(`ipc/shm.c:1302`–`1332`)。

### 3.7 锁与引用计数规则

| 锁/引用 | 保护对象 | 谁持有 |
| --- | --- | --- |
| `shm_ids(ns).rwsem`(写) | idr 的增删、`shm_tot`、段的销毁 | `ipcget_new()` → `newseg()`、`shmctl_down()`、`__shm_close()`、`do_shmat()` 的 `out_nattch`、`exit_shm()`、`shm_destroy_orphaned()` |
| `shm_ids(ns).rwsem`(读) | 遍历 idr 做统计 | `shm_get_stat()`、`shmctl_ipc_info()`/`shmctl_shm_info()` |
| `shm_perm.lock`(`ipc_lock_object`/`shm_lock`/`shm_lock_by_ptr`) | `shm_nattch`、`mode`、时间戳、`shm_file`、`shm_segsz` | 所有修改字段的路径;`shm_nattch` **可以在不持 rwsem 时变化**(fork 的 `__shm_open()`),所以 `shm_try_destroy_orphaned()` 要先拿对象锁再判断 |
| `task_lock(shm_creator)` | `shm_clist` 的增删 | `newseg()`、`shm_clist_rm()`、`exit_shm()` |
| `current->mm->mmap_lock`(写) | VMA | `do_shmat()`(⑤ 取、⑧ 放)、`ksys_shmdt()`、`exit_mm()` |
| `shp->shm_perm.refcount`(RCU) | `shmid_kernel` 本体 | `ipc_rcu_putref(..., shm_rcu_free)`,最后一次在 `shm_destroy()`(`ipc/shm.c:343`) |
| base 文件引用 | 文件与页缓存 | `shp->shm_file` 一份;每个 `sfd->file` 一份;`shm_destroy()` 与 `shm_release()` 各放一份 |
| 克隆文件引用 | `sfd` 的寿命 | 每个 VMA 一份(`do_mmap`/fork/split 的 `get_file`);最后一个消失时 `shm_release()` |
| `ns` 引用 | 命名空间 | 每个 `sfd->ns` 一份(`get_ipc_ns`) |

观察到的加锁顺序是 `mmap_lock` → `ipc_ids.rwsem` → `shm_perm.lock`(`__shm_close()` 从 `exit_mmap()`/`do_munmap()` 之下进入);`do_shmat()` 则在拿 `mmap_lock` 之前就已释放对象锁与 RCU。`shm_lock()`(`ipc/shm.c:191`)在 `ipc_lock_object()` 自旋之后还要 `ipc_valid_object()` 复查一次,因为 `ipc_rmid()` 可能在它自旋期间已经把 id 删掉,此时返回 `-EIDRM`。

### 3.8 与旧版本的差异

以下每条先给 7.3.9 的核实结果,旧版行为按常见 5.15/6.x 资料描述并标注推测:

1. **`hugetlb_file_setup()` 的位置**:7.3.9 在 `fs/hugetlbfs/inode.c:1514`,`mm/hugetlb.c` 中已无此函数(`rg hugetlb_file_setup mm/hugetlb.c` 无匹配);旧版(推测)在 `mm/hugetlb.c`,文件头注释里的"Move the mm functionality over to mm/shmem.c"说的正是这段历史。
2. **VMA 标志类型**:7.3.9 用不透明的 `vma_flags_t`(`include/linux/mm_types.h:871`,一个位图)与 `EMPTY_VMA_FLAGS`(`include/linux/mm_types.h:873`),`SHM_NORESERVE` 转成 `VMA_NORESERVE_BIT`(由 `DECLARE_VMA_BIT(NORESERVE, 21)` 生成,`include/linux/mm.h:323`)并经 `vma_flags_set()`(`include/linux/mm.h:1218`)写入,作为 `do_mmap()` 的第 6 个参数;旧版(推测)是 `unsigned long vm_flags` 与 `VM_NORESERVE`,`do_mmap()` 没有 `vma_flags` 参数。
3. **`do_mmap()` 直接调用**:7.3.9 的 `do_shmat()` 自己做 `security_mmap_file()`/`mmap_write_lock_killable()`/`mm_populate()`,不经 `vm_mmap_pgoff()`(`mm/util.c:565`);`do_mmap()` 签名有 9 个参数(`mm/mmap.c:338`)。旧版(推测)`do_shmat()` 同样直接调 `do_mmap()`,但参数为 `(file, addr, size, prot, flags, 0, &populate, NULL)`,没有 `vma_flags` 参数。
4. **`mmap_prepare` 钩子与 `shmem_anon_vm_ops`**:7.3.9 新增 `f_op->mmap_prepare(struct vm_area_desc *)`,`shmem_file_operations` 只提供它(`mm/shmem.c:5242`),老的 `f_op->mmap` 由 `vfs_mmap()`(`include/linux/fs.h:2063`)经 `compat_vma_mmap()`(`mm/util.c:1279`)桥接;而 `shm_file_operations` 仍是老式 `.mmap`(即代码注释里的"stacked driver")。`shmem_mmap_prepare()` 对未链接 inode 选用 `shmem_anon_vm_ops`(`mm/shmem.c:2989`),SysV 段的文件正是 `clear_nlink()` 过的(`mm/shmem.c:5928`),所以 `sfd->vm_ops` 实际是它而不是 `shmem_vm_ops` —— 两张表的回调完全相同(`mm/shmem.c:5349`、`mm/shmem.c:5361`),差别只在 `vma_is_anon_shmem()` 的身份判断。旧版(推测)只有 `shmem_vm_ops` 与 `.mmap` 钩子。
5. **分配宏**:7.3.9 用 `kmalloc_obj()`/`kzalloc_obj()`(`include/linux/slab.h:1124`、`include/linux/slab.h:1155`);旧版(推测)为 `kzalloc(sizeof(*shp), GFP_KERNEL_ACCOUNT)`。
6. **mlock 记账单位**:7.3.9 的 `shmem_lock(file, lock, ucounts)`(`mm/shmem.c:2951`)按 `struct ucounts` 记账(`user_shm_lock()`,`mm/mlock.c:804`),所以 `shmid_kernel` 保存的是 `mlock_ucounts`;旧版(推测,5.14 之前)按 `user_struct` 记账。
7. **`shmdt` 的解除原语**:7.3.9 用 `do_vmi_align_munmap()` 配合 VMA 迭代器(`ipc/shm.c:1772`、`ipc/shm.c:1797`);旧版(推测)用 `do_munmap(mm, start, len, NULL)`。
8. **`remap_file_pages()`**:7.3.9 中该系统调用已由 `mmap()` 仿真(`mm/mmap.c:1101`):它用 `MAP_FIXED|MAP_SHARED` 对同一个 `vm_file` 重新 `do_mmap()`(`mm/mmap.c:1208`),原映射在 `mmap_region()` 内部被解除,所以 `->mmap()` 只凭 `get_file()` 取得的文件引用被调用 —— 这是 `shm_mmap()`/`__shm_open()` 必须比较文件指针以防 id 复用的直接原因(`ipc/shm.c:598`–`602`);旧版(推测,5.12 之前)它有独立的 `vm_ops->remap_pages` 路径。

## 4. 关键代码走读

### 4.1 `ipc/shm.c:702(newseg)` —— 创建段:配额、文件、id 与创建者链表

```c
	size_t numpages = (size + PAGE_SIZE - 1) >> PAGE_SHIFT;
	const bool has_no_reserve = shmflg & SHM_NORESERVE;
	vma_flags_t acctflag = EMPTY_VMA_FLAGS;
	/* ... */
	if (size < SHMMIN || size > ns->shm_ctlmax)
		return -EINVAL;

	if (numpages << PAGE_SHIFT < size)
		return -ENOSPC;

	if (ns->shm_tot + numpages < ns->shm_tot ||
			ns->shm_tot + numpages > ns->shm_ctlall)
		return -ENOSPC;

	shp = kmalloc_obj(*shp, GFP_KERNEL_ACCOUNT);
	/* ... security_shm_alloc() ... */
	sprintf(name, "SYSV%08x", key);
	if (shmflg & SHM_HUGETLB) {
		/* ... hstate_sizelog(); hugesize = ALIGN(size, huge_page_size(hs)); ... */
		file = hugetlb_file_setup(name, hugesize, acctflag,
				HUGETLB_SHMFS_INODE, (shmflg >> SHM_HUGE_SHIFT) & SHM_HUGE_MASK);
	} else {
		if  (has_no_reserve && sysctl_overcommit_memory != OVERCOMMIT_NEVER)
			vma_flags_set(&acctflag, VMA_NORESERVE_BIT);
		file = shmem_kernel_file_setup(name, size, acctflag);
	}
```

三道配额检查各有不同错误码:尺寸越界 `-EINVAL`,页数回绕或总量超限 `-ENOSPC`;两个回绕检查都是为了防止用户态用 `size` 的加法溢出绕过 `shm_ctlall`。文件名取自 key,所以 `IPC_PRIVATE` 的段在 `/proc/pid/maps` 里都叫 `SYSV00000000`。`SHM_NORESERVE` 对 shmem 只在非严格 overcommit 模式下生效(`OVERCOMMIT_NEVER` 下必须记账);对 hugetlb 则不看 overcommit 模式 —— 带 `VMA_NORESERVE_BIT` 时 `hugetlb_reserve_pages()` 直接返回 0、不预留任何大页(`mm/hugetlb.c:6813`–`6814`),缺页时再尝试从空闲大页中分配,这就是 `newseg()` 注释里 "hugetlb_file_setup applies strict accounting" 的含义:大页没有 overcommit 可言,不预留就意味着缺页可能因无页可用而失败。

### 4.2 `ipc/shm.c:702(newseg)`(续)—— id、创建者链表与 inode 号

```c
	shp->shm_cprid = get_pid(task_tgid(current));
	shp->shm_lprid = NULL;
	shp->shm_atim = shp->shm_dtim = 0;
	shp->shm_ctim = ktime_get_real_seconds();
	shp->shm_segsz = size;
	shp->shm_nattch = 0;
	shp->shm_file = file;
	shp->shm_creator = current;

	/* ipc_addid() locks shp upon success. */
	error = ipc_addid(&shm_ids(ns), &shp->shm_perm, ns->shm_ctlmni);
	if (error < 0)
		goto no_id;

	shp->ns = ns;

	task_lock(current);
	list_add(&shp->shm_clist, &current->sysvshm.shm_clist);
	task_unlock(current);

	/* shmid gets reported as "inode#" in /proc/pid/maps. ... */
	file_inode(file)->i_ino = shp->shm_perm.id;

	ns->shm_tot += numpages;
	error = shp->shm_perm.id;

	ipc_unlock_object(&shp->shm_perm);
	rcu_read_unlock();
	return error;
```

`ipc_addid()`(`ipc/util.c:278`)成功时对象处于加锁状态,所以 `shp->ns`、`shm_clist`、`i_ino`、`shm_tot` 这些写入都在锁内完成,与并发的 `shm_lock()` 读者互斥。`shp->ns` 在 `ipc_addid()` 之后才赋值也无妨:此时 `rwsem` 写锁与对象锁都在手,而会读它的两条路径要么只针对创建者自己(`exit_shm()` 只遍历 `current` 的链表),要么同样需要 `rwsem` 写锁(`shm_destroy_orphaned()`,`ipc/shm.c:433`–`441`)。

### 4.3 `ipc/shm.c:828(ksys_shmget)` —— 收敛到通用层 `ipcget()`

```c
long ksys_shmget(key_t key, size_t size, int shmflg)
{
	struct ipc_namespace *ns;
	static const struct ipc_ops shm_ops = {
		.getnew = newseg,
		.associate = security_shm_associate,
		.more_checks = shm_more_checks,
	};
	struct ipc_params shm_params;

	ns = current->nsproxy->ipc_ns;

	shm_params.key = key;
	shm_params.flg = shmflg;
	shm_params.u.size = size;

	return ipcget(ns, &shm_ids(ns), &shm_ops, &shm_params);
}
```

共享内存把"创建"完全委托给 `ipcget()`(`ipc/util.c:670`):`IPC_PRIVATE` 走 `ipcget_new()`,否则走 `ipcget_public()`;后者对已存在的段调用 `shm_more_checks()`(`ipc/shm.c:817`,只比较 `shm_segsz` 与请求大小)。命名空间取自 `current->nsproxy->ipc_ns`,这也是 `unshare(CLONE_NEWIPC)` 之后 id 空间改变的原因。权限位、序列号、`ipcperms()` 的细节见 01 篇。

### 4.4 `ipc/shm.c:1504(do_shmat)` —— 地址对齐、`SHM_REMAP` 与访问模式

```c
	if (addr) {
		if (addr & (shmlba - 1)) {
			if (shmflg & SHM_RND) {
				addr &= ~(shmlba - 1);  /* round down */
				if (!addr && (shmflg & SHM_REMAP))
					goto out;
			} else
#ifndef __ARCH_FORCE_SHMLBA
				if (addr & ~PAGE_MASK)
#endif
					goto out;
		}

		flags |= MAP_FIXED;
	} else if ((shmflg & SHM_REMAP))
		goto out;

	if (shmflg & SHM_RDONLY) {
		prot = PROT_READ;
		acc_mode = S_IRUGO;
		f_flags = O_RDONLY;
	} else {
		prot = PROT_READ | PROT_WRITE;
		acc_mode = S_IRUGO | S_IWUGO;
		f_flags = O_RDWR;
	}
	if (shmflg & SHM_EXEC) {
		prot |= PROT_EXEC;
		acc_mode |= S_IXUGO;
	}
```

`shmlba`(x86 为 `PAGE_SIZE`,`arch/x86/include/asm/shmparam.h:5`)是架构规定的最小对齐。未对齐时:有 `SHM_RND` 向下取整;没有 `SHM_RND` 时,大多数架构只要求页对齐(`__ARCH_FORCE_SHMLBA` 未定义,`if` 直接跳过),而 arm/mips 等(`arch/arm/include/asm/shmparam.h:15`)严格要求 `SHMLBA` 对齐。给了地址就 `MAP_FIXED`,此时 `SHM_REMAP` 才允许覆盖已有映射;`shmaddr == NULL` 配 `SHM_REMAP` 无意义,直接 `-EINVAL`。权限三元组 `(prot, acc_mode, f_flags)` 同时约束 mmap 的页保护、`ipcperms()` 的 mode 检查与克隆文件的 `FMODE_*`(后者让 `do_mmap()` 在 `prot & PROT_WRITE` 时检查 `FMODE_WRITE`)。

### 4.5 `ipc/shm.c:1504(do_shmat)`(续)—— 临时计数、克隆文件与 `do_mmap()`

```c
	base = get_file(shp->shm_file);
	shp->shm_nattch++;
	size = i_size_read(file_inode(base));
	ipc_unlock_object(&shp->shm_perm);
	rcu_read_unlock();

	err = -ENOMEM;
	sfd = kzalloc_obj(*sfd);
	/* ... 失败则 fput(base); goto out_nattch; ... */
	file = alloc_file_clone(base, f_flags,
			  is_file_hugepages(base) ?
				&shm_file_operations_huge :
				&shm_file_operations);
	/* ... 失败则 kfree(sfd); fput(base); goto out_nattch; ... */
	sfd->id = shp->shm_perm.id;
	sfd->ns = get_ipc_ns(ns);
	sfd->file = base;
	sfd->vm_ops = NULL;
	file->private_data = sfd;

	err = security_mmap_file(file, prot, flags);
	/* ... mmap_write_lock_killable(); 地址冲突检查 ... */
	addr = do_mmap(file, addr, size, prot, flags, EMPTY_VMA_FLAGS, 0,
		       &populate, NULL);
```

`shp->shm_nattch++` 是在对象锁内做的"占位":从这一刻到 `out_nattch` 之间,即使别的进程 `IPC_RMID`,`do_shm_rmid()` 也只会打 `SHM_DEST` 标记,不会释放 `shp`。`size` 取自文件的 `i_size` 而不是 `shm_segsz`,因为 hugetlbfs 文件的 `i_size` 已按大页对齐。`alloc_file_clone()`(`fs/file_table.c:471`)让克隆文件共享 base 的 `f_path` 与 `f_mapping`,只换 `f_op`;`sfd->ns` 取引用,使 `__shm_close()` 在创建者与命名空间都消失后仍能找到 `rwsem`。

### 4.6 `ipc/shm.c:593(shm_mmap)` —— 在两层 vm_ops 之间搭桥

```c
static int shm_mmap(struct file *file, struct vm_area_struct *vma)
{
	struct shm_file_data *sfd = shm_file_data(file);
	int ret;

	/* remap_file_pages() emulation may reach here with a reused ID */
	ret = __shm_open(sfd);
	if (ret)
		return ret;

	ret = vfs_mmap(sfd->file, vma);
	if (ret) {
		__shm_close(sfd);
		return ret;
	}
	sfd->vm_ops = vma->vm_ops;
#ifdef CONFIG_MMU
	WARN_ON(!sfd->vm_ops->fault);
#endif
	vma->vm_ops = &shm_vm_ops;
	return 0;
}
```

这是 `do_mmap()` 走到 `file->f_op->mmap` 时的落点(`mm/internal.h:237(mmap_file)` → `include/linux/fs.h:2063(vfs_mmap)`)。它先 `__shm_open()` 完成 VMA 自己那份计数(失败则整个 mmap 失败,例如 id 已被复用),再让 base 文件的 `->mmap`(`shmem_mmap_prepare()` 或 `hugetlbfs_file_mmap()`)把 `vma->vm_ops` 设成真正的实现,然后把实现**抄进 `sfd->vm_ops`**,最后用 `shm_vm_ops` 顶替 —— 此后 VMA 的 `open/close/fault/may_split/pagesize/set_policy/get_policy` 都先到 `ipc/shm.c`,再转发。一个副作用:`shm_vm_ops` 没有 `.map_pages`,而 `should_fault_around()` 在该回调缺失时直接返回 false(`mm/memory.c:6037`–`6041`),所以 shmem 自带的 fault-around(周围缺页预映射)对 SysV 段不生效,每次缺页只经 `shm_fault()` 映射一页。

### 4.7 `ipc/shm.c:279(__shm_open)` —— attach 计数与 ID 复用检测

```c
static int __shm_open(struct shm_file_data *sfd)
{
	struct shmid_kernel *shp;

	shp = shm_lock(sfd->ns, sfd->id);

	if (IS_ERR(shp))
		return PTR_ERR(shp);

	if (shp->shm_file != sfd->file) {
		/* ID was reused */
		shm_unlock(shp);
		return -EINVAL;
	}

	shp->shm_atim = ktime_get_real_seconds();
	ipc_update_pid(&shp->shm_lprid, task_tgid(current));
	shp->shm_nattch++;
	shm_unlock(shp);
	return 0;
}
```

它被两条路径调用:`shm_mmap()`(每次新映射)与 `shm_open()`(`ipc/shm.c:302`,fork/split 对已有 VMA 的 `vm_ops->open`)。后者只是 `WARN_ON_ONCE(err)`,因为对已有映射来说 id 不可能失效;前者把错误返回给 `mmap`。文件指针比较的意义在 §3.8 第 8 条:`remap_file_pages()` 仿真路径下,克隆文件可能比段活得久,id 会被另一个新段复用,而新段的 `shm_file` 一定是另一个 `file` 对象。`shm_atim`/`shm_lprid` 在这里更新,`shm_cprid` 则只在创建时设置。

### 4.8 `ipc/shm.c:369(__shm_close)` —— detach 与销毁判定

```c
static void __shm_close(struct shm_file_data *sfd)
{
	struct shmid_kernel *shp;
	struct ipc_namespace *ns = sfd->ns;

	down_write(&shm_ids(ns).rwsem);
	/* remove from the list of attaches of the shm segment */
	shp = shm_lock(ns, sfd->id);

	if (WARN_ON_ONCE(IS_ERR(shp)))
		goto done; /* no-op */

	ipc_update_pid(&shp->shm_lprid, task_tgid(current));
	shp->shm_dtim = ktime_get_real_seconds();
	shp->shm_nattch--;
	if (shm_may_destroy(shp))
		shm_destroy(ns, shp);
	else
		shm_unlock(shp);
done:
	up_write(&shm_ids(ns).rwsem);
}
```

与 `__shm_open()` 的不对称是刻意的:这里要拿 `rwsem` 写锁,因为 `shm_may_destroy()` 为真时 `shm_destroy()` 会改 idr 和 `shm_tot`。`IS_ERR(shp)` 理论上不该发生(VMA 存在 ⇒ 计数 > 0 ⇒ 对象仍在),所以只 `WARN_ON_ONCE`。注意 `shm_destroy()` 返回时已放掉对象锁与 RCU,但不放 `rwsem`,由 `done` 标签统一 `up_write`。调用方 `shm_close()`(`ipc/shm.c:396`)在此之前已先调用底层 `sfd->vm_ops->close`(hugetlb 在 `hugetlb_vm_op_open/close()` 中复制/释放每 VMA 的 `hugetlb_vma_lock` 与私有映射的 resv_map,`mm/hugetlb.c:4727`、`mm/hugetlb.c:4767`;SysV 段是共享映射,close 时只释放 VMA 锁)。

### 4.9 `ipc/shm.c:123(do_shm_rmid)` —— `IPC_RMID` 的两种结局

```c
static void do_shm_rmid(struct ipc_namespace *ns, struct kern_ipc_perm *ipcp)
{
	struct shmid_kernel *shp;

	shp = container_of(ipcp, struct shmid_kernel, shm_perm);
	WARN_ON(ns != shp->ns);

	if (shp->shm_nattch) {
		shp->shm_perm.mode |= SHM_DEST;
		/* Do not find it any more */
		ipc_set_key_private(&shm_ids(ns), &shp->shm_perm);
		shm_unlock(shp);
	} else
		shm_destroy(ns, shp);
}
```

有 attach 时只打标记并把 key 私有化(`ipc/util.c:522`):段从 key 哈希表消失,但 idr 里仍在,`ipcs -m` 仍能看到它,已映射的进程照常使用;没有 attach 时立即销毁。这个函数的调用点有两个:`shmctl_down()`(用户态 RMID)与 `free_ipcs()`(`ipc/namespace.c:127`,由 `shm_exit_ns()`(`ipc/shm.c:140`)在命名空间销毁时对每个段调用)。注释明确了锁契约:进入时持 `rwsem` 写锁与对象锁,退出时只剩 `rwsem`(`shm_destroy()` 内部会放对象锁)。

### 4.10 `ipc/shm.c:329(shm_destroy)` —— 资源回收的顺序

```c
static void shm_destroy(struct ipc_namespace *ns, struct shmid_kernel *shp)
{
	struct file *shm_file;

	shm_file = shp->shm_file;
	shp->shm_file = NULL;
	ns->shm_tot -= (shp->shm_segsz + PAGE_SIZE - 1) >> PAGE_SHIFT;
	shm_rmid(shp);
	shm_unlock(shp);
	if (!is_file_hugepages(shm_file))
		shmem_lock(shm_file, 0, shp->mlock_ucounts);
	fput(shm_file);
	ipc_update_pid(&shp->shm_cprid, NULL);
	ipc_update_pid(&shp->shm_lprid, NULL);
	ipc_rcu_putref(&shp->shm_perm, shm_rcu_free);
}
```

顺序有意义:先把 `shm_file` 置 NULL(此后任何 `__shm_open()` 的指针比较都会失败,相当于"关门"),回退 `shm_tot`(用 `shm_segsz` 重新折算页数,与 `newseg()` 对称),`shm_rmid()`(`ipc/shm.c:272`,= `shm_clist_rm()` + `ipc_rmid()`,把段从创建者链表与 idr 上摘除并置 `deleted`)后放对象锁;接着在锁外解除可能存在的 mlock 记账(`shmem_lock(..., 0, mlock_ucounts)`,`mm/shmem.c:2951`,大页文件没有这项记账)、`fput` base 文件(页缓存在最后一个引用消失时由 shmem 回收)、放 pid 引用,最后 `ipc_rcu_putref()` 让 `shmid_kernel` 经 `shm_rcu_free()`(`ipc/shm.c:229`,LSM `security_shm_free()` + `kfree`)在 RCU 宽限期后释放。

### 4.11 `ipc/shm.c:1714(ksys_shmdt)` —— 解除被切碎的映射

```c
	for_each_vma(vmi, vma) {
		if ((vma->vm_ops == &shm_vm_ops) &&
			(vma->vm_start - addr)/PAGE_SIZE == vma->vm_pgoff) {
			file = vma->vm_file;
			size = i_size_read(file_inode(vma->vm_file));
			do_vmi_align_munmap(&vmi, vma, mm, vma->vm_start,
					    vma->vm_end, NULL, false);
			retval = 0;
			vma = vma_next(&vmi);
			break;
		}
	}
	/* ... */
	size = PAGE_ALIGN(size);
	while (vma && (loff_t)(vma->vm_end - addr) <= size) {
		if ((vma->vm_ops == &shm_vm_ops) &&
		    ((vma->vm_start - addr)/PAGE_SIZE == vma->vm_pgoff) &&
		    (vma->vm_file == file)) {
			do_vmi_align_munmap(&vmi, vma, mm, vma->vm_start,
					    vma->vm_end, NULL, false);
		}
		vma = vma_next(&vmi);
	}
```

关键等式 `(vm_start - addr)/PAGE_SIZE == vm_pgoff`:一次 `shmat` 把文件从页偏移 0 整段映射到 `addr`;若之后 `mprotect()`/`munmap()` 把它切碎,每个碎片的 `vm_pgoff` 恰好等于它相对 `addr` 的页距离。第一个循环找到"以 `addr` 为起点"的第一个碎片并解除它(若调用者给的 `addr` 不是原始起点,没有任何 VMA 满足等式,返回 `-EINVAL`);第二个循环在 `[addr, addr + PAGE_ALIGN(size))` 内解除同一克隆文件的其余碎片。`do_vmi_align_munmap()` 对每个 VMA 触发 `remove_vma()` → `shm_close()`,所以 nattch 逐碎片递减,最后一个碎片触发销毁判定。`do_vmi_align_munmap()` 的返回值被忽略,因为参数直接来自 VMA 本身(注释:"famous last words?")。

### 4.12 `ipc/shm.c:445(exit_shm)` —— 创建者退出时处理 `shm_clist`

```c
	for (;;) {
		struct shmid_kernel *shp;
		struct ipc_namespace *ns;

		task_lock(task);
		if (list_empty(&task->sysvshm.shm_clist)) {
			task_unlock(task);
			break;
		}
		shp = list_first_entry(&task->sysvshm.shm_clist, struct shmid_kernel,
				shm_clist);
		ns = shp->ns;

		/* 2) If kernel.shm_rmid_forced is not set then only keep track of which
		 *    shmids are orphaned, so that a later set of the sysctl can clean them up. */
		if (!ns->shm_rmid_forced)
			goto unlink_continue;

		/* 3) get a reference to the namespace. */
		ns = get_ipc_ns_not_zero(ns);
		if (!ns) {
unlink_continue:
			list_del_init(&shp->shm_clist);
			task_unlock(task);
			continue;
		}
		/* 4) get a reference to shp; 5) unlink; 6) lock & if needed destroy. */
		/* ... */
```

函数用 `for (;;)` 而不是 `list_for_each_entry_safe`,因为每轮都要先放 `task_lock` 再去拿 `rwsem`(代码在 `down_write(rwsem)` 之前先 `task_unlock(task)`,不嵌套持有)。"只记录孤儿"的含义就是 `list_del_init()`:段留在 idr 里,`shm_clist` 为空标记"创建者已死",`shm_try_destroy_orphaned()` 正是用 `list_empty(&shp->shm_clist)` 判断孤儿。`shm_rmid_forced` 置 1 时则取 `ns`(`get_ipc_ns_not_zero`,可能已被并发销毁)与 `shp`(`ipc_rcu_getref`,注释说明由于 `shm_clist_rm()` 总在 `ipc_rmid()` 之前,这里不会失败)的引用,摘链后 `down_write(rwsem)`、`shm_lock_by_ptr()`、`ipc_rcu_putref()` 放回临时引用,再 `ipc_valid_object()` + `shm_may_destroy()` 决定销毁。它由 `do_exit()` 在 `exit_sem()` 之后调用(`kernel/exit.c:980`),也在 `unshare(CLONE_NEWIPC)` 中复用(`kernel/fork.c:3351`)。

### 4.13 `ipc/shm.c:1151(shmctl_do_lock)` —— `SHM_LOCK`/`SHM_UNLOCK` 与 mlock 记账

```c
	if (!ns_capable(ns->user_ns, CAP_IPC_LOCK)) {
		kuid_t euid = current_euid();
		if (!uid_eq(euid, shp->shm_perm.uid) &&
		    !uid_eq(euid, shp->shm_perm.cuid)) {
			err = -EPERM;
			goto out_unlock0;
		}
	}
	shm_file = shp->shm_file;
	if (is_file_hugepages(shm_file))
		goto out_unlock0;
	if (cmd == SHM_LOCK) {
		struct ucounts *ucounts = current_ucounts();
		err = shmem_lock(shm_file, 1, ucounts);
		if (!err && !(shp->shm_perm.mode & SHM_LOCKED)) {
			shp->shm_perm.mode |= SHM_LOCKED;
			shp->mlock_ucounts = ucounts;
		}
		goto out_unlock0;
	}
	/* SHM_UNLOCK:未加锁则无事可做 */
	if (!(shp->shm_perm.mode & SHM_LOCKED))
		goto out_unlock0;
	shmem_lock(shm_file, 0, shp->mlock_ucounts);
	shp->shm_perm.mode &= ~SHM_LOCKED;
	shp->mlock_ucounts = NULL;
	get_file(shm_file);
	ipc_unlock_object(&shp->shm_perm);
	rcu_read_unlock();
	shmem_unlock_mapping(shm_file->f_mapping);
```

权限模型:有 `CAP_IPC_LOCK` 直接放行(`ipc/shm.c:1177`);否则必须是段的 uid 或 cuid 之一,且 `SHM_LOCK` 还要求 `RLIMIT_MEMLOCK` 额度非零(`ipc/shm.c:1185`–`1188`,片段中省略;这是 man 页所说"非特权用户只能锁自己的段"的来源)。hugetlbfs 段直接成功(大页本来就不可换出)。`shmem_lock()`(`mm/shmem.c:2951`)首次加锁时 `user_shm_lock()` 记账并把 mapping 标为 unevictable(不可回收),置 `SHMEM_F_LOCKED`;这里再在 mode 里记 `SHM_LOCKED` 并保存 `ucounts` 以便解锁/销毁时对称解除。解锁路径为了在锁外调用可能睡眠的 `shmem_unlock_mapping()`(`mm/shmem.c:1080`,把页移回可回收 LRU),先 `get_file()` 防止文件被并发销毁,再提前放锁。

### 4.14 `ipc/shm.c:978(shmctl_down)` —— `IPC_RMID`/`IPC_SET` 的写锁路径

```c
	down_write(&shm_ids(ns).rwsem);
	rcu_read_lock();

	ipcp = ipcctl_obtain_check(ns, &shm_ids(ns), shmid, cmd,
				      &shmid64->shm_perm, 0);
	if (IS_ERR(ipcp)) {
		err = PTR_ERR(ipcp);
		goto out_unlock1;
	}

	shp = container_of(ipcp, struct shmid_kernel, shm_perm);

	err = security_shm_shmctl(&shp->shm_perm, cmd);
	if (err)
		goto out_unlock1;

	switch (cmd) {
	case IPC_RMID:
		ipc_lock_object(&shp->shm_perm);
		/* do_shm_rmid unlocks the ipc object and rcu */
		do_shm_rmid(ns, ipcp);
		goto out_up;
	case IPC_SET:
		ipc_lock_object(&shp->shm_perm);
		err = ipc_update_perm(&shmid64->shm_perm, ipcp);
		if (err)
			goto out_unlock0;
		shp->shm_ctim = ktime_get_real_seconds();
		break;
```

`ipcctl_obtain_check()`(`ipc/util.c:719`)按 `cmd` 做属主/创建者检查(`IPC_RMID`/`IPC_SET` 要求 euid 等于 uid 或 cuid,或有 `CAP_IPC_OWNER`),返回未加锁的对象;LSM 钩子 `security_shm_shmctl()`(`security/security.c:3593`)之后才 `ipc_lock_object()`。`IPC_SET` 只能改 uid/gid/mode 的低 9 位(`ipc_update_perm()`,`ipc/util.c:684`),`SHM_DEST`/`SHM_LOCKED` 不会被用户态覆盖。函数入口注释强调调用者不得持任何锁,因为 `rwsem` 在内部拿。

### 4.15 `ipc/shm.c:1067(shmctl_stat)` —— 三种统计命令的差异

```c
	if (cmd == SHM_STAT || cmd == SHM_STAT_ANY) {
		shp = shm_obtain_object(ns, shmid);
		/* ... */
	} else { /* IPC_STAT */
		shp = shm_obtain_object_check(ns, shmid);
		/* ... */
	}
	/* SHM_STAT_ANY: only audit, no S_IRUGO check; others: ipcperms(S_IRUGO) */
	/* ... security_shm_shmctl(); ipc_lock_object(); ipc_valid_object() ... */
	kernel_to_ipc64_perm(&shp->shm_perm, &tbuf->shm_perm);
	tbuf->shm_segsz	= shp->shm_segsz;
	tbuf->shm_atime	= shp->shm_atim;
	tbuf->shm_dtime	= shp->shm_dtim;
	tbuf->shm_ctime	= shp->shm_ctim;
#ifndef CONFIG_64BIT
	tbuf->shm_atime_high = shp->shm_atim >> 32;
	/* ... */
#endif
	tbuf->shm_cpid	= pid_vnr(shp->shm_cprid);
	tbuf->shm_lpid	= pid_vnr(shp->shm_lprid);
	tbuf->shm_nattch = shp->shm_nattch;
	/* IPC_STAT 返回 0;SHM_STAT/SHM_STAT_ANY 返回 shp->shm_perm.id */
```

`shm_obtain_object()` 不校验 `deleted`,所以 `ipcs` 这类工具(经 `/proc/sysvipc/shm` 或 `SHM_STAT_ANY`)能看到已 `IPC_RMID` 但仍被挂接的段;`IPC_STAT` 用 `shm_obtain_object_check()`(`ipc/util.c:647`)校验序列号。`pid_vnr()` 把 pid 换到调用者的 pid 命名空间,这是容器里 `ipcs` 显示正确 pid 的原因。`ipc_lock_object()` 后再 `ipc_valid_object()` 复查,是为了与并发的 `shm_destroy()` 竞争时返回 `-EIDRM`。

### 4.16 `ipc/shm.c:540(shm_fault)` —— 最热的回调:纯转发

```c
static vm_fault_t shm_fault(struct vm_fault *vmf)
{
	struct file *file = vmf->vma->vm_file;
	struct shm_file_data *sfd = shm_file_data(file);

	return sfd->vm_ops->fault(vmf);
}
```

整个文件里唯一在**每次缺页**时执行的函数只有三行:从 `vma->vm_file->private_data` 取 `sfd`,把 `vmf` 原样交给 `shmem_fault()`(`mm/shmem.c:2769`)或 `hugetlb_vm_op_fault()`(`mm/hugetlb.c:4849`)。`shm_may_split()`/`shm_pagesize()`/`shm_set_policy()`/`shm_get_policy()`(`ipc/shm.c:548`–`591`)结构相同,只是多了"底层回调可能不存在"的判空。缺页之后页表项的建立、页的分配与 swap(交换)归 [11-mm-page-table.md](../memory/11-mm-page-table.md) 与 [35-mm-page-cache.md](../memory/35-mm-page-cache.md)。

### 4.17 `mm/shmem.c:5948(shmem_kernel_file_setup)` 与 `fs/hugetlbfs/inode.c:1514(hugetlb_file_setup)` —— 两种 backing 文件

```c
struct file *shmem_kernel_file_setup(const char *name, loff_t size,
				     vma_flags_t flags)
{
	return __shmem_file_setup(shm_mnt, name, size, flags, S_PRIVATE);
}
/* __shmem_file_setup():shmem_acct_size() → shmem_get_inode() → i_size = size
 * → clear_nlink() → alloc_file_pseudo(&shmem_file_operations)   mm/shmem.c:5899 */

/* hugetlb_file_setup():选 hstate 与 hugetlbfs_vfsmount[] → can_do_hugetlb_shm()
 * → hugetlbfs_get_inode() → i_size = size → clear_nlink()
 * → hugetlb_reserve_pages() → alloc_file_pseudo(&hugetlbfs_file_operations) */
```

`shmem_kernel_file_setup()` 与用户可见的 `shmem_file_setup()` 只差 `S_PRIVATE`(跳过 inode 级 LSM 检查,因为 shm 层自己做了 `security_shm_*`)。两者都创建 **unlinked**(nlink = 0)的 inode,这就是 `/proc/pid/maps` 里路径显示为 `/SYSV00000000 (deleted)` 的原因(`get_vma_name()` → `seq_path()` → `d_path()` 追加 " (deleted)",`fs/proc/task_mmu.c:414`、`fs/proc/task_mmu.c:496`、`fs/d_path.c:289`),而 inode 列就是 `i_ino = shmid`。hugetlbfs 版本在创建时就按 `hugetlb_reserve_pages()` 预留大页、失败返回 `-ENOMEM`,并且要求 `can_do_hugetlb_shm()`;文件带 `FOP_HUGE_PAGES`(`fs/hugetlbfs/inode.c:1231`),克隆时据此选择 `shm_file_operations_huge`。

## 5. 配置与开关

| 项 | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_SYSVIPC` | `init/Kconfig:475` | 编译 `ipc/shm.o`(`ipc/Makefile:7`);`task_struct.sysvshm`(`include/linux/sched.h:1198`);关闭时 `do_shmat()`/`exit_shm()`/`shm_init_task()` 变为空桩或 `-ENOSYS`(`include/linux/shm.h:26`–`37`) |
| `CONFIG_SYSVIPC_SYSCTL` | `init/Kconfig:490` | 编译 `ipc/ipc_sysctl.o`,提供 `kernel.shmmax`/`shmall`/`shmmni`/`shm_rmid_forced`;默认 `y` |
| `CONFIG_SYSVIPC_COMPAT` | `init/Kconfig:496` | `ipc/compat.o`;`COMPAT && SYSVIPC` 时默认开 |
| `CONFIG_COMPAT` | `ipc/shm.c:1300`、`ipc/shm.c:1691` | `compat_ksys_shmctl()`(`ipc/shm.c:1422`)与 `COMPAT_SYSCALL_DEFINE3(shmat)`(`ipc/shm.c:1697`) |
| `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` | `arch/Kconfig:624`、`ipc/shm.c:1286` | `ksys_old_shmctl()`/`old_shmctl`(`ipc/shm.c:1287`),供 `ipc(2)` 多路复用器用 `cmd` 高位传版本 |
| `CONFIG_IPC_NS` | `init/Kconfig:1443`、`ipc/shm.c:139` | `shm_exit_ns()`;每个命名空间独立的 `shm_ctl*`/`shm_tot`/`shm_rmid_forced` |
| `CONFIG_PROC_FS` | `ipc/shm.c:105`、`ipc/shm.c:1825` | `/proc/sysvipc/shm` |
| `CONFIG_CHECKPOINT_RESTORE` | `ipc/ipc_sysctl.c:172` | `kernel.shm_next_id`(指定下一个 id,供 CRIU) |
| `CONFIG_HUGETLBFS` | `include/linux/hugetlb.h:517`、`include/linux/hugetlb.h:533` | 关闭时 `hugetlb_file_setup()` 返回 `-ENOSYS`,`SHM_HUGETLB` 段创建失败 |
| `CONFIG_NUMA` | `ipc/shm.c:570` | `shm_set_policy()`/`shm_get_policy()` 转发;`mbind()`/`set_mempolicy()` 对段的共享策略生效 |
| `CONFIG_MMU` | `ipc/shm.c:1720`–`1814`、`ipc/shm.c:613` | NOMMU 下 `ksys_shmdt()` 只解除精确地址的一个 VMA,且不要求 `vm_ops->fault` 存在 |
| `CONFIG_SECURITY` | `security/security.c:3541`、`security/security.c:3578`、`security/security.c:3593`、`security/security.c:3610`、`security/security.c:3559` | LSM 钩子 `security_shm_{alloc,free,associate,shmctl,shmat}` |

**sysctl(`ipc/ipc_sysctl.c:76` 起的 `ipc_sysctls[]`)**:

| `kernel.*` | 字段 | 初值 | 使用处 |
| --- | --- | --- | --- |
| `shmmax`(`ipc/ipc_sysctl.c:78`) | `ns->shm_ctlmax` | `SHMMAX` | `newseg()` 的单段上限 |
| `shmall`(`ipc/ipc_sysctl.c:85`) | `ns->shm_ctlall` | `SHMALL` | `newseg()` 的总页数上限;`shm_init()` 不做 `shmmax/PAGE_SIZE ≤ shmall` 的一致性检查,文档建议 `shmall ≥ ceil(shmmax/PAGE_SIZE)`(`Documentation/admin-guide/sysctl/kernel.rst:1350`) |
| `shmmni`(`ipc/ipc_sysctl.c:92`) | `ns->shm_ctlmni` | `SHMMNI`,范围 `[0, ipc_mni]` | `ipc_addid()` 的 limit |
| `shm_rmid_forced`(`ipc/ipc_sysctl.c:101`) | `ns->shm_rmid_forced` | `0`,范围 `[0,1]` | `shm_may_destroy()`、`exit_shm()`;写入 1 时触发 `shm_destroy_orphaned()`(`ipc/ipc_sysctl.c:32`) |
| `shm_next_id`(`ipc/ipc_sysctl.c:172`) | `ids[IPC_SHM_IDS].next_id` | `0`,只写 | 下一次 `ipc_addid()` 分配的序列号索引,`CONFIG_CHECKPOINT_RESTORE` |

调小 `shmmax`/`shmall`/`shmmni` 不影响已存在的段,只影响后续 `shmget()`;非初始命名空间注册 sysctl 时表项的 `.data` 被重定向到该命名空间自己的字段(`ipc/ipc_sysctl.c:256`–`266`),细节见 06 篇。

**`/proc/sysvipc/shm`**:`shm_init()`(`ipc/shm.c:156`)用 `ipc_init_proc_interface()`(`ipc/util.c:138`)注册,表头为 `key shmid perms size cpid lpid nattch uid gid cuid cgid atime dtime ctime rss swap`(`ipc/shm.c:159`–`163`,64 位下 `size`/`rss`/`swap` 列宽 21),每行由 `sysvipc_shm_proc_show()`(`ipc/shm.c:1826`)输出;`ipcs -m` 读的就是它。`rss`/`swap` 由 `shm_add_rss_swap()`(`ipc/shm.c:934`)给出:`inode->i_mapping->nrpages` 与 `SHMEM_I(inode)->swapped`,大页段只有 rss。

## 6. 与其他模块的交互

### 6.1 通用 IPC 层(`ipc/util.c`)

`ipcget()`(`ipc/util.c:670`)负责"按 key 找或建",`ipc_addid()`(`ipc/util.c:278`)负责 idr/序列号/引用计数初始化并在成功时加锁,`ipc_obtain_object_check()`(`ipc/util.c:647`)负责 RCU 下的查找与序列号校验,`ipc_rmid()`(`ipc/util.c:497`)负责摘除并置 `deleted`,`ipc_set_key_private()`(`ipc/util.c:522`)负责 RMID 时的 key 私有化,`ipcperms()`(`ipc/util.c:553`)与 `ipcctl_obtain_check()`(`ipc/util.c:719`)负责 mode 位与属主检查,`ipc_valid_object()`(`ipc/util.h:237`)/`ipc_lock_object()`(`ipc/util.h:208`)是 shm 在不持 `rwsem` 的路径上判断"是否已被 RMID"的工具,`free_ipcs()`(`ipc/namespace.c:127`)在命名空间销毁时回调 `do_shm_rmid()`。这些机制的细节见 [01-ipc-common.md](./01-ipc-common.md);`ipc(2)` 多路复用器(`ipc/syscall.c:20(ksys_ipc)`)把 `SHMAT`/`SHMDT`/`SHMGET`/`SHMCTL`(`ipc/syscall.c:81`–`104`)转发到 `do_shmat()`/`ksys_shmdt()`/`ksys_shmget()`/`ksys_old_shmctl()`,见 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

### 6.2 内存管理:mmap、VMA、缺页与 mempolicy

- **mmap**:`do_shmat()` 是 `do_mmap()`(`mm/mmap.c:338`)的直接调用者,传入的 flags 只有 `MAP_SHARED [| MAP_FIXED]`,`pgoff = 0`;`do_mmap()` 负责选地址(`__get_unmapped_area()` → `f_op->get_unmapped_area` = `shm_get_unmapped_area()`)、检查 `FMODE_WRITE`/ seals、设置 `vm_flags`,再经 `mmap_region()`(`mm/vma.c:3029`)→ `__mmap_new_file_vma()`(`mm/vma.c:2671`)调用 `file->f_op->mmap` = `shm_mmap()`。VMA 合并、`MAP_FIXED` 的替换语义、`mmap_lock` 的细节见 [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)。
- **VMA 回调**:`dup_mmap()`(`mm/mmap.c:1708`)、`__split_vma()`(`mm/vma.c:553`)调 `vm_ops->open`,`remove_vma()`(`mm/vma.c:510`)经 `vma_close()`(`mm/internal.h:259`)调 `vm_ops->close`,`vm_operations_struct` 的契约见 `include/linux/mm.h:806`。shm 的 `open/close` 每次都改 attach 计数,这是 SysV shm 与普通文件映射在 VMA 层面的本质差别。
- **缺页与页缓存**:数据页属于 base 文件的 `address_space`,由 `shmem_fault()`(`mm/shmem.c:2769`)在首次访问时按需分配、可被换出到 swap;SHM_LOCK 依赖 `mapping_set_unevictable()`(`mm/shmem.c:2951`)。页缓存的通用机制见 [35-mm-page-cache.md](../memory/35-mm-page-cache.md),页表建立见 [11-mm-page-table.md](../memory/11-mm-page-table.md),页的回收见 [12-mm-buddy.md](../memory/12-mm-buddy.md)。
- **NUMA**:`shm_set_policy()`/`shm_get_policy()`(`ipc/shm.c:571`、`ipc/shm.c:581`)把 VMA 级的 `set_policy`/`get_policy` 转发给 shmem 的**共享**策略,所以 `mbind()`/`set_mempolicy()` 对段的策略保存在 inode 上、对所有进程可见(`Documentation/admin-guide/mm/numa_memory_policy.rst:134`);见 [44-mm-numa.md](../memory/44-mm-numa.md)。

### 6.3 文件系统层:shmem(tmpfs)、hugetlbfs 与 VFS

- **shmem**:`shmem_kernel_file_setup()`(`mm/shmem.c:5948`)→ `__shmem_file_setup()`(`mm/shmem.c:5899`)在内部挂载 `shm_mnt` 上创建 `S_PRIVATE`、nlink 为 0 的 regular 文件,`shmem_acct_size()` 做 overcommit 预记账;页的分配/回收/swap 由 shmem 负责,SysV 段只是它的一种"匿名共享"用户(`Documentation/filesystems/tmpfs.rst:46`)。tmpfs 内部见 [14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)。
- **hugetlbfs**:`hugetlb_file_setup()`(`fs/hugetlbfs/inode.c:1514`)选 hstate 与对应的内部挂载、检查 `can_do_hugetlb_shm()`、预留大页;`hugetlbfs_file_mmap()`(`fs/hugetlbfs/inode.c:99`)设 `hugetlb_vm_ops`(`mm/hugetlb.c:4874`),其 `open/close/split` 维护每 VMA 的 `hugetlb_vma_lock` 与私有映射的 resv_map,所以 `shm_open()`/`shm_close()` 必须先调用底层同名回调。大页的预留与缺页见 `Documentation/admin-guide/mm/hugetlbpage.rst:20`。
- **VFS**:`alloc_file_clone()`(`fs/file_table.c:471`)创建克隆文件;`vfs_mmap()`(`include/linux/fs.h:2063`)在 `.mmap_prepare` 与 `.mmap` 两种钩子间桥接;`fput()` 触发 `shm_release()`。`/proc/pid/maps` 的名字来自 `get_vma_name()`(`fs/proc/task_mmu.c:414`)。

### 6.4 进程生命周期

- **fork**:`copy_process()` 调 `shm_init_task()`(`kernel/fork.c:2300`)初始化子任务的 `shm_clist`;`dup_mmap()` 为每个复制的 VMA 调 `shm_open()`,子进程因此成为独立的 attach。
- **exit**:`do_exit()` 先 `exit_mm()`(`kernel/exit.c:974`)解除所有映射,再 `exit_sem()`、`exit_shm()`(`kernel/exit.c:980`);见 [04-process.md](../process/04-process.md)。
- **unshare**:`CLONE_NEWIPC` 时 `exit_shm(current)` + `shm_init_task(current)`(`kernel/fork.c:3351`–`3352`),与 `CLONE_SYSVSEM` 互斥的原因见 06 篇。
- **系统调用层**:`shmat` 的返回值处理(`force_successful_syscall_return()`)与 compat 入口见 [10-syscall.md](../syscall/10-syscall.md)。

### 6.5 LSM 与 audit

共享内存有五个专用钩子:`security_shm_alloc()`/`security_shm_free()`(`security/security.c:3541`、`security/security.c:3559`,随对象生命周期)、`security_shm_associate()`(`security/security.c:3578`,按 key 命中已有段时)、`security_shm_shmctl()`(`security/security.c:3593`,各 shmctl 命令)、`security_shm_shmat()`(`security/security.c:3610`,shmat);此外 mmap 本身还有 `security_mmap_file()`。`shmctl_stat()` 对 `SHM_STAT_ANY` 调 `audit_ipc_obj()`,`shmctl_do_lock()` 也审计。

### 6.6 与 POSIX 共享内存、memfd 的对比

SysV 段是**内核对象**:有 key、权限与 id,创建者退出后仍然存在(直到 RMID 或 `shm_rmid_forced`),适合无亲缘关系进程按 key 会合;POSIX 共享内存(`shm_open(3)` 返回 fd)与 `memfd_create(2)` 则是**文件对象**:没有 key 与 mode,生命周期随 fd/VMA,但可以 `ftruncate`、`fallocate`、`flock`、传 fd 给子进程。两者在内核里殊途同归 —— 最终都是一个 shmem 文件被 `mmap(MAP_SHARED)`,`shm_mmap()` 这一层只是多了 attach 计数与 id 校验。`SHM_LOCK` 大致对应 POSIX 侧的 `mlock()`,但记账方式不同:`user_shm_lock()` 一次性按整个段的大小记账,而不是按 VMA 逐页。

### 6.7 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | IPC 整体架构 |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | 通用层:ipcget、ipcperms、idr 与 RCU |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | SysV 消息队列 |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | SysV 信号量 |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | 本篇:SysV 共享内存 |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | POSIX 消息队列 |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、sysctl、ipc(2) 多路复用与 compat |

## 7. 参考资料

- `Documentation/admin-guide/sysctl/kernel.rst:1350`(`shmall`)、`:1368`(`shmmax`)、`:1377`(`shmmni`)、`:1384`(`shm_rmid_forced`)。
- `Documentation/filesystems/proc.rst:792`:`/proc/sysvipc` 条目(msg、sem、shm)。
- `Documentation/admin-guide/mm/hugetlbpage.rst:20`、`Documentation/admin-guide/mm/numa_memory_policy.rst:134`、`Documentation/admin-guide/mm/nommu-mmap.rst:166`、`Documentation/mm/remap_file_pages.rst`:hugetlb 与 `shmget()`、段的共享 mempolicy、NOMMU 下的 SysV 段、`remap_file_pages()` 的 mmap 仿真。
- `arch/x86/entry/syscalls/syscall_64.tbl:41`–`43`、`arch/x86/entry/syscalls/syscall_64.tbl:79`:`shmget`/`shmat`/`shmctl`(29/30/31)与 `shmdt`(67)。
- `ipc/shm.c:1`–`27` 的文件头注释:作者与"把 mm 功能移到 mm/shmem.c"的历史。
- `man 2 shmget`、`man 2 shmat`、`man 2 shmctl`、`man 5 proc`、`man 1 ipcs`;SUS/XSI shared memory 对象定义(`shm_nattch`、`SHM_RDONLY`/`SHM_RND` 语义、`IPC_RMID` 的延迟销毁)。
- 本仓库相关文档:[01-ipc-common.md](./01-ipc-common.md)、[06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)、[14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)、[35-mm-page-cache.md](../memory/35-mm-page-cache.md)、[14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)、[04-process.md](../process/04-process.md)。
