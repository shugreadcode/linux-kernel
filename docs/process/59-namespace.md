# 59 命名空间:nsproxy、八种 namespace 与 unshare/setns

> **对应源码**:`include/linux/nsproxy.h`、`include/linux/ns/ns_common_types.h`、`include/linux/proc_ns.h`、`kernel/nsproxy.c`、`kernel/fork.c`、`kernel/pid_namespace.c`、`kernel/user_namespace.c`、`kernel/ucount.c`、`kernel/capability.c`、`fs/proc/namespaces.c`、`fs/nsfs.c`
> **内核版本**:v7.3.9

## 1. 概述

命名空间(namespace)把"全局资源"按任务分组:同一个 PID 号在两个 pid namespace 里可以指不同的进程,同一个 `eth0` 在两个 net namespace 里是两块网卡。内核里每个任务持有一个 `struct nsproxy`,里面是指向各种 namespace 的指针;**唯一的例外是 user namespace**,它挂在 `cred->user_ns` 上——因为"你是谁、能做什么"是凭据的一部分,不是资源视图。

进入 namespace 的三条路:

| 入口 | 系统调用/标志 | 生效时机 |
| ---- | ------------ | -------- |
| 创建时新建 | `clone/clone3(CLONE_NEW*)`、`unshare(CLONE_NEW*)` | 子进程 / 调用者立即(`CLONE_NEWPID` 只影响子进程) |
| 加入已有的 | `setns(2)`(ns 文件或 pidfd) | 调用者立即,`commit_nsset()` 一次性切换 |
| 通过 `/proc/<pid>/ns/` 获取句柄 | `open()` + `nsfs` ioctl | 不切换,只拿引用 |

`CLONE_NEW*` 标志集中定义在 `include/uapi/linux/sched.h`,`CLONE_NS_ALL` 由 `FOR_EACH_NS_TYPE` 宏推导(`include/linux/ns/ns_common_types.h:196-208`),新增一种 namespace 只需在 `X(struct, flag)` 列表里加一行。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct nsproxy` | 任务持有的 namespace 集合:uts/ipc/mnt/pid_for_children/net/time/time_for_children/cgroup | `include/linux/nsproxy.h:32` |
| `struct nsset` | `setns()` 用的临时集合:`flags` + 新 `nsproxy` + 临时 `fs` + 可修改的 `cred` | `include/linux/nsproxy.h:54` |
| `struct ns_common` | 所有 namespace 的公共头部:类型、ops、inode 号、`stashed` dentry、两级引用计数、ns 树节点 | `include/linux/ns/ns_common_types.h:111` |
| `struct proc_ns_operations` | `get`/`put`/`install`/`owner`/`get_parent` 回调表 | `include/linux/proc_ns.h:17` |
| `struct pid_namespace` | pid namespace:idr、`child_reaper`、`level`、`pid_max`、`reboot` | `include/linux/pid_namespace.h:29` |
| `struct user_namespace` | uid/gid 映射表、`parent`、`level`、`owner`、`flags`、`ucount_max` | `include/linux/user_namespace.h:79` |
| `struct ucounts` | 按 (user_ns, uid) 的资源计数,含 namespace 数量与 rlimit | `include/linux/user_namespace.h:122` |
| `struct mnt_namespace` | 挂载命名空间 | `fs/mount.h:13` |
| `struct ipc_namespace` | System V IPC / POSIX MQ 命名空间 | `include/linux/ipc_namespace.h:31` |
| `struct time_namespace` | `CLOCK_MONOTONIC`/`BOOTTIME` 偏移 | `include/linux/time_namespace.h:24` |
| `struct net` | 网络命名空间 | `include/net/net_namespace.h:62` |
| `init_nsproxy` / `init_pid_ns` / `init_user_ns` … | 0 号任务所在的初始 namespace | `kernel/nsproxy.c:34`、`kernel/pid_namespace.c`、`kernel/user.c` |

### 2.1 八种 namespace 一览

| 类型 | `CLONE_NEW*` | 隔离的资源 | 创建函数 |
| ---- | ------------ | ---------- | -------- |
| mount | `CLONE_NEWNS` | 挂载表、根目录视图 | `copy_mnt_ns()`(`fs/namespace.c`) |
| UTS | `CLONE_NEWUTS` | 主机名、域名 | `copy_utsname()`(`kernel/utsname.c`) |
| IPC | `CLONE_NEWIPC` | SysV 消息队列/信号量/共享内存、POSIX MQ | `copy_ipcs()`(`ipc/namespace.c`) |
| PID | `CLONE_NEWPID` | PID 编号空间 | `copy_pid_ns()`(`kernel/pid_namespace.c:175`) |
| network | `CLONE_NEWNET` | 设备、路由表、端口、netfilter | `copy_net_ns()`(`net/core/net_namespace.c`) |
| time | `CLONE_NEWTIME` | `CLOCK_MONOTONIC`/`CLOCK_BOOTTIME` 偏移 | `copy_time_ns()`(`kernel/time/namespace.c`) |
| cgroup | `CLONE_NEWCGROUP` | cgroup 根目录视图 | `copy_cgroup_ns()`(`kernel/cgroup/namespace.c`) |
| user | `CLONE_NEWUSER` | UID/GID 映射与 capability 范围 | `create_user_ns()`(`kernel/user_namespace.c:86`) |

mount namespace 的挂载树本身在 [../vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md) 讲,本文只关心 `nsproxy` 如何持有它。

### 2.2 两级引用计数

`ns_common` 的注释(`include/linux/ns/ns_common_types.h:44-108`)定义了一套两级模型:

| 计数 | 含义 | 何时归零 |
| ---- | ---- | -------- |
| `__ns_ref` | 内存生命周期 | 没有任何引用时销毁 namespace |
| `__ns_ref_active` | "是否对用户态可见" | 最后一个任务退出、最后一个 ns 文件/bind mount 关闭 |

初始 namespace 的两个计数永远是 1,永远不会被释放(`is_ns_init_id()` 特判)。`nsproxy` 自己另有一个 `refcount_t count`:`get_nsproxy()`/`put_nsproxy()` 只增减这个计数,归零时 `nsproxy_free()`(`kernel/nsproxy.c:64`)逐个 `put_mnt_ns()`/`put_uts_ns()`/…。

```text
task_struct ──nsproxy──▶ struct nsproxy ──▶ mnt_ns ──┐
      │                    (count = N)   ──▶ uts_ns   │ 每个 ns_common
      └──cred──▶ struct cred ──user_ns──▶ ...         │ 有自己的 __ns_ref
                                                     └─ 与 __ns_ref_active
```

## 3. 核心流程

### 3.1 fork:`copy_namespaces()` 的决策树

`kernel/nsproxy.c:169`,由 `copy_process()` 在 `kernel/fork.c:2327` 调用。注意 `copy_creds()` 在它之前(`kernel/fork.c:2181`)——user namespace 必须先建好,后面所有 `copy_*_ns()` 才能以它为依据做权限检查。

```mermaid
flowchart TD
    A["copy_namespaces(flags, tsk)"] --> B{"有 CLONE_NEW*<br/>(除 NEWUSER)?"}
    B -->|否| C{"CLONE_VM 或<br/>time_ns_for_children == time_ns?"}
    C -->|是| D["get_nsproxy(old) 直接共享"]
    C -->|否| E["走 create_new_namespaces()<br/>仅为 time_ns 复制"]
    B -->|是| F{"ns_capable(user_ns,<br/>CAP_SYS_ADMIN)?"}
    F -->|否| X["-EPERM"]
    F -->|是| G{"CLONE_NEWIPC 与<br/>CLONE_SYSVSEM 同时出现?"}
    G -->|是| Y["-EINVAL"]
    G -->|否| H["create_new_namespaces()"]
    E --> H
    H --> I{"失败?"}
    I -->|是| Z["返回错误,逐级 put_*"]
    I -->|否| J["非 CLONE_VM 时 timens_on_fork()"]
    J --> K["tsk->nsproxy = new_ns"]
```

- **没有 `CLONE_NEW*` 时只共享**:`get_nsproxy(old_ns)` 把引用计数加一。唯一的例外是 `time_ns_for_children != time_ns`(父进程 `unshare(CLONE_NEWTIME)` 过),此时子进程要拿到新的 time ns;
- **`CLONE_NEWIPC` 与 `CLONE_SYSVSEM` 互斥**:信号量的 undo 列表是进程级资源,切换 ipc ns 后旧列表不可达,所以不能同时"共享 undo 列表"。

### 3.2 `create_new_namespaces()`:固定顺序与错误回退

`kernel/nsproxy.c:88`。创建顺序是 mount → UTS → IPC → PID → cgroup → net → time(子),每一步失败都沿 `out_*` 链反向释放:

```text
new_nsp->mnt_ns             = copy_mnt_ns(...)
new_nsp->uts_ns             = copy_utsname(...)
new_nsp->ipc_ns             = copy_ipcs(...)
new_nsp->pid_ns_for_children= copy_pid_ns(...)
new_nsp->cgroup_ns          = copy_cgroup_ns(...)
new_nsp->net_ns             = copy_net_ns(...)
new_nsp->time_ns_for_children = copy_time_ns(...)
new_nsp->time_ns            = get_time_ns(parent->time_ns)
```

**`time_ns` 与 `time_ns_for_children` 是两个指针**:任务自己看到的 `time_ns` 永远等于父进程的,`CLONE_NEWTIME` 只写 `time_ns_for_children`;等到 `fork()` 出子进程时,子进程的 `time_ns` 才取自己的 `pid_ns_for_children` 那套(见 `timens_on_fork()`,`kernel/time/namespace.c:213`)。

### 3.3 `unshare(2)`:隐含约束与安装顺序

`ksys_unshare()`(`kernel/fork.c:3276`)先把用户给的标志补全:

| 用户要求 | 内核自动追加 | 原因 |
| -------- | ------------ | ---- |
| `CLONE_NEWUSER` | `CLONE_THREAD` \| `CLONE_FS` | user ns 不能只给线程组里的一部分线程;fs 的 root/pwd 要重新解释 |
| `CLONE_VM` | `CLONE_SIGHAND` | 共享地址空间必须共享信号处理表 |
| `CLONE_SIGHAND` | `CLONE_THREAD` | 共享 handler 必须同组 |
| `UNSHARE_EMPTY_MNTNS` | `CLONE_NEWNS` | 空 mount ns 本身就是一个新 mount ns |
| `CLONE_NEWNS` | `CLONE_FS` | 换挂载视图必须换 `fs_struct` |

然后按"先准备、后安装"的两段式执行:

```text
unshare_fs() → unshare_fd() → unshare_userns() → unshare_nsproxy_namespaces()
   → set_cred_ucounts(new_cred)
--- 以上全部成功后才做不可逆的安装 ---
exit_sem()/exit_shm()(NEWIPC) → switch_fs_struct() → switch_task_namespaces()
   → swap(current->files, new_fd) → commit_creds(new_cred)
```

任何一步失败都走 `bad_unshare_cleanup_*` 链回退;`switch_task_namespaces()`(`kernel/nsproxy.c:245`)在 `task_lock` 下替换 `p->nsproxy` 并对旧的 `put_nsproxy()`。

### 3.4 `setns(2)`:nsset 三段式

`kernel/nsproxy.c:569`。`setns()` 不允许"改了一半":

1. **`prepare_nsset()`**(`:354`):以当前 nsproxy 为模板 `create_new_namespaces(0, …)` 复制一份;需要 `CLONE_NEWUSER` 时 `prepare_creds()` 得到可修改的 cred;需要同时换 mount ns 和别的 ns 时复制 `fs_struct`。
2. **校验**:ns 文件走 `validate_ns()` → `ns->ops->install()`;pidfd 走 `validate_nsset()`(`:398`),它用 `ptrace_may_access(tsk, PTRACE_MODE_READ_REALCREDS)` 检查后,把目标任务的每个 namespace 逐个 `install()` 进 nsset。`install` 回调里必须做 `ns_capable(ns->user_ns, CAP_SYS_ADMIN)` 之类的检查。
3. **`commit_nsset()`**(`:535`):`CLONE_NEWUSER` 先 `commit_creds()`;再把临时 `fs_struct` 的 root/pwd 写回;`CLONE_NEWIPC` 时 `exit_sem()`;`CLONE_NEWTIME` 时 `timens_commit()`;最后 `switch_task_namespaces()` 交接所有权。

```text
     prepare_nsset ──▶ validate ──▶ commit_nsset
   (可失败,已回滚)   (可失败,已回滚)   (不可逆,无失败路径)
```

### 3.5 PID namespace:`pid_ns_for_children` 的延迟生效

`nsproxy` 里存的是 `pid_ns_for_children`,不是任务自己的 pid namespace——任务自己的 pid ns 由 `task_active_pid_ns()` 从 `task->nsproxy->pid_ns_for_children` 在 fork 时决定,之后不再变化。由此产生几条特殊规则:

- `copy_pid_ns()`(`kernel/pid_namespace.c:175`)要求 `task_active_pid_ns(current) == old_ns`,否则 `-EINVAL`:不能在已经是"子 ns 待生效"的状态上再叠一层;
- `create_pid_namespace()`(`:76`)限制 `level <= MAX_PID_NS_LEVEL`(32,`include/linux/pid_namespace.h:17`),因为 `struct pid` 里的 `numbers[]` 数组按层级分配;
- `alloc_pid()`(`kernel/pid.c:159`)按 `set_tid[]` 逐层分配编号,`clone3` 的 `set_tid`/`set_tid_size` 允许用户指定每层 PID;
- 新 ns 的 `child_reaper` 由 `copy_process()` 在创建该 ns 的 1 号进程时设置(`kernel/fork.c:2541`,`is_child_reaper()`),同时给它打上 `SIGNAL_UNKILLABLE`;ns 内 init 退出时 `find_child_reaper()`(`kernel/exit.c:608`)调用 `zap_pid_ns_processes()`(`kernel/pid_namespace.c:192`)给剩余进程发 `SIGKILL`、`kernel_wait4()` 回收,再等 `pid_allocated` 降到只剩 init 自己(`init_pids`);
- ns 销毁是异步的:`put_pid_ns()` → `schedule_work(&ns->work)`,`destroy_pid_namespace_work()` 沿 `parent` 链向上逐层销毁。

### 3.6 user namespace:映射表与 capability 范围

`create_user_ns()`(`kernel/user_namespace.c:86`)在 `prepare_creds()` 返回的新 cred 上工作:

- 检查父 ns 层级 `<= 32`、`inc_user_namespaces()` 配额、当前进程**没有被 chroot**(`current_chrooted()`)、创建者的 euid/egid 在父 ns 里有映射;
- `ns->owner = new->euid`、`ns->group = new->egid`、`level = parent->level + 1`;
- 继承父 ns 的 `flags`(`USERNS_SETGROUPS_ALLOWED`)与 rlimit 上限;
- `set_cred_user_ns(new, ns)`:新 cred 指向新 user ns,于是创建者在该 ns 内拥有**全部 capability**(在 `cap_capable()` 看来,它的 cred 位于目标 ns 自己)。

`uid_map`/`gid_map`/`projid_map`(`/proc/<pid>/uid_map` 等,`fs/proc/base.c:3375`)由 `map_write()`(`kernel/user_namespace.c:935`)写入,**每个映射表只能写一次**,写权限由 `new_idmap_permitted()` 判定:要么在父 ns 有 `CAP_SETUID`/`CAP_SETGID`,要么只能把创建者自己映射进去(单条 `0 <uid> 1` 这种无特权形式)。

`setns()` 进入 user ns 的限制比其它 ns 多(`userns_install()`,`kernel/user_namespace.c:1346`):

- 不能重入当前所在的 user ns(`-EINVAL`,防止靠反复 `setns` 刷 capability);
- 必须是单线程(`thread_group_empty()`);
- `current->fs->users == 1`;
- 被 chroot 时还需要 `CAP_SYS_CHROOT`;
- 目标 ns 内需要 `CAP_SYS_ADMIN`。

### 3.7 退出:`exit_nsproxy_namespaces()`

`kernel/nsproxy.c:263` 只是 `switch_task_namespaces(p, NULL)`:`task_lock` 下把 `nsproxy` 置空,`put_nsproxy()` 归零后 `nsproxy_free()` 逐个释放。user ns 的引用在 `exit_creds()` 里随 cred 一起放;`exit_cred_namespaces()`(`kernel/nsproxy.c:279`)则释放 active 引用,使 namespace 从 ns 树上变得不可见。

## 4. 关键代码走读

### 4.1 `copy_namespaces()`:共享还是新建

`kernel/nsproxy.c:169`

```c
int copy_namespaces(u64 flags, struct task_struct *tsk)
{
	struct nsproxy *old_ns = tsk->nsproxy;
	struct user_namespace *user_ns = task_cred_xxx(tsk, user_ns);
	struct nsproxy *new_ns;

	if (likely(!(flags & (CLONE_NS_ALL & ~CLONE_NEWUSER)))) {
		if ((flags & CLONE_VM) ||
		    likely(old_ns->time_ns_for_children == old_ns->time_ns)) {
			get_nsproxy(old_ns);
			return 0;
		}
	} else if (!ns_capable(user_ns, CAP_SYS_ADMIN))
		return -EPERM;

	if ((flags & (CLONE_NEWIPC | CLONE_SYSVSEM)) ==
		(CLONE_NEWIPC | CLONE_SYSVSEM))
		return -EINVAL;

	new_ns = create_new_namespaces(flags, tsk, user_ns, tsk->fs);
	if (IS_ERR(new_ns))
		return  PTR_ERR(new_ns);

	if ((flags & CLONE_VM) == 0)
		timens_on_fork(new_ns, tsk);

	nsproxy_ns_active_get(new_ns);
	tsk->nsproxy = new_ns;
	return 0;
}
```

- `CLONE_NS_ALL & ~CLONE_NEWUSER`:只带 `CLONE_NEWUSER` 时走上面的共享分支——user ns 由 `copy_creds()` 负责,nsproxy 不需要动;
- 权限检查用的是**新 cred 的 user ns**(`task_cred_xxx(tsk, user_ns)`,`copy_creds()` 已经跑过),所以 `unshare(CLONE_NEWUSER)` 之后再 `CLONE_NEWPID` 是在新 user ns 里有 `CAP_SYS_ADMIN`。

### 4.2 `create_new_namespaces()`:错误回退链

`kernel/nsproxy.c:88`(节选)

```c
	new_nsp = create_nsproxy();
	if (!new_nsp)
		return ERR_PTR(-ENOMEM);

	new_nsp->mnt_ns = copy_mnt_ns(flags, tsk->nsproxy->mnt_ns,
				      user_ns, new_fs);
	if (IS_ERR(new_nsp->mnt_ns)) {
		err = PTR_ERR(new_nsp->mnt_ns);
		goto out_ns;
	}
	new_nsp->uts_ns = copy_utsname(flags, user_ns, tsk->nsproxy->uts_ns);
	if (IS_ERR(new_nsp->uts_ns)) {
		err = PTR_ERR(new_nsp->uts_ns);
		goto out_uts;
	}
	/* ipc → pid_ns_for_children → cgroup → net → time 同理 */
```

每个 `copy_*_ns()` 在**没有对应 `CLONE_NEW*` 标志**时只是 `get_*_ns(old)` 加引用;有标志时才真正创建。`out_*` 链严格反向,所以不会漏掉引用。

### 4.3 `ksys_unshare()`:安装段

`kernel/fork.c:3276`(节选)

```c
	if (new_fs || new_fd || do_sysvsem || new_cred || new_nsproxy) {
		if (do_sysvsem)
			exit_sem(current);	/* CLONE_SYSVSEM 等价于 exit */
		if (unshare_flags & CLONE_NEWIPC) {
			exit_shm(current);	/* 旧 ns 里的共享内存不可达 */
			shm_init_task(current);
		}
		if (new_fs) {
			new_fs = switch_fs_struct(new_fs);
			if (new_fs)
				free_fs_struct(no_free_ptr(new_fs));
		}
		if (new_nsproxy) {
			switch_task_namespaces(current, new_nsproxy);
			new_nsproxy = NULL;
		}
		if (new_fd) {
			guard(task_lock)(current);
			swap(current->files, new_fd);
		}
		if (new_cred) {
			/* Install the new user namespace */
			commit_creds(new_cred);
			new_cred = NULL;
		}
	}
	perf_event_namespaces(current);
```

`commit_creds()` 排在最后:它会让 `task->cred` 和 `task->real_cred` 同时切换,且 `switch_cred_namespaces()` 顺手调整 user ns 的 active 引用(`kernel/nsproxy.c:268`)。`perf_event_namespaces()` 通知 perf 重新计算 ns 相关的过滤条件。

### 4.4 `setns(2)`:两种句柄、一次提交

`kernel/nsproxy.c:569`

```c
	if (proc_ns_file(fd_file(f))) {
		ns = get_proc_ns(file_inode(fd_file(f)));
		if (flags && (ns->ns_type != flags))
			err = -EINVAL;
		flags = ns->ns_type;
	} else if (!IS_ERR(pidfd_pid(fd_file(f)))) {
		err = check_setns_flags(flags);
	} else {
		err = -EINVAL;
	}
	if (err)
		goto out;

	err = prepare_nsset(flags, &nsset);
	if (err)
		goto out;

	if (proc_ns_file(fd_file(f)))
		err = validate_ns(&nsset, ns);
	else
		err = validate_nsset(&nsset, pidfd_pid(fd_file(f)));
	if (!err) {
		commit_nsset(&nsset);
		perf_event_namespaces(current);
	}
	put_nsset(&nsset);
```

- 传入 `/proc/<pid>/ns/<type>` 文件时,`flags` 参数必须为 0 或等于该 ns 的类型;只切一种 ns;
- 传入 pidfd 时,`flags` 必须非零,表示"复制目标任务的哪些 ns",由 `validate_nsset()` 逐个安装;
- `put_nsset()` 负责释放没被 `commit_nsset()` 接管的临时对象。

### 4.5 `create_user_ns()`:创建者的 capability 从哪来

`kernel/user_namespace.c:86`(节选)

```c
	ret = -EPERM;
	if (current_chrooted())
		goto fail_dec;
	if (!kuid_has_mapping(parent_ns, owner) ||
	    !kgid_has_mapping(parent_ns, group))
		goto fail_dec;
	ret = security_create_user_ns(new);
	if (ret < 0)
		goto fail_dec;
	/* ... 分配、ns_common_init ... */
	ns->parent_could_setfcap = cap_raised(new->cap_effective, CAP_SETFCAP);
	/* Leave the new->user_ns reference with the new user namespace. */
	ns->parent = parent_ns;
	ns->level = parent_ns->level + 1;
	ns->owner = owner;
	ns->group = group;
	/* ... ucount_max、rlimit、flags ... */
	set_cred_user_ns(new, ns);
	ns_tree_add(ns);
	return 0;
```

`set_cred_user_ns()` 之后,`new->user_ns` 指向新 ns。`cap_capable()`(`security/commoncap.c:124`)判断"在目标 ns 有没有 cap"时,是从 cred 所在 ns 出发向祖先方向找:cred 在新 ns、目标也是新 ns,第一步就命中,所以创建者立刻拥有全部 capability——但只在新 ns 内有效,回到父 ns 什么都没有。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_UTS_NS` / `CONFIG_IPC_NS` / `CONFIG_PID_NS` / `CONFIG_NET_NS` / `CONFIG_TIME_NS` | 各 namespace 的编译开关 | `check_setns_flags()` 对未启用的类型返回 `-EINVAL`;`init_nsproxy` 的条件初始化 |
| `CONFIG_USER_NS` | user namespace 与 `ns_capable()` 的层级语义 | `create_user_ns()`、`userns_install()`、`copy_creds()` 的 `CLONE_NEWUSER` 分支 |
| `CONFIG_CGROUPS` | cgroup namespace | `copy_cgroup_ns()` |
| `user.max_user_namespaces` 等 sysctl | 每个 (user_ns, uid) 可创建的各类 namespace 数量上限 | `kernel/ucount.c:76-96` 的 `user_table[]`,在 `setup_userns_sysctls()` 里按 ns 注册 |
| `/proc/<pid>/ns/` | 每种 ns 一个 nsfs 文件,`readlink` 显示 `type:[inode]` | `fs/proc/namespaces.c:112(proc_ns_instantiate)`,`ns_entries[]`;`fs/nsfs.c:43(ns_dname)` |
| `/proc/<pid>/uid_map`、`gid_map`、`projid_map`、`setgroups` | user ns 的 ID 映射 | `fs/proc/base.c:3375-3378`,`map_write()` |
| `nsfs` ioctl `NS_GET_USERNS`/`NS_GET_PARENT`/`NS_GET_NSTYPE`/`NS_GET_OWNER_UID` | 从 ns 文件反查所属 user ns、父 ns 等 | `fs/nsfs.c:176-241` |

## 6. 与其他模块的交互

- **进程生命周期**:`copy_creds()` → `copy_namespaces()` 的顺序、`exit_nsproxy_namespaces()` 的调用点,见 [04-process.md](./04-process.md);`task_struct::nsproxy` 字段见 [06-task-struct.md](./06-task-struct.md)。
- **凭据与权限**:user namespace 住在 `struct cred` 里,`ns_capable()`/`ns_capable_setid()` 都以 `cred->user_ns` 为基准;`commit_creds()` 会同步调整 ns 的 active 引用,见 [61-cred.md](./61-cred.md)。
- **挂载命名空间**:`copy_mnt_ns()` 复制挂载树,`CLONE_NEWNS` 与 `fs_struct` 的关系,见 [../vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md)。
- **ptrace**:`setns()` 的 pidfd 路径用 `ptrace_may_access()` 做访问检查;ptrace 下 `task->parent` 变化不影响 `real_parent` 所在的 ns,见 [60-ptrace.md](./60-ptrace.md)。
- **信号**:pid namespace 的 init 是 `SIGNAL_UNKILLABLE`,`send_signal_locked()` 用 `force` 判定来自祖先 ns 的 `SIGKILL`,见 [58-signal.md](./58-signal.md)。
- **PID 管理**:`alloc_pid()`/`free_pid()` 按 ns 的 idr 分配编号,`pid_vnr()` 换算到调用者所在 ns,见 [04-process.md](./04-process.md) §2。
- **系统调用接口**:`clone3` 的 `set_tid`、`unshare`、`setns` 的参数检查在 `kernel/fork.c` 与 `kernel/nsproxy.c`,入口路径见 [../syscall/10-syscall.md](../syscall/10-syscall.md)。

## 7. 参考资料

- `Documentation/userspace-api/unshare.rst` —— `unshare()`/`CLONE_NEW*` 的用户态语义
- `Documentation/admin-guide/namespaces/resource-control.rst` —— namespace 与资源控制
- `Documentation/admin-guide/namespaces/compatibility-list.rst` —— 各 namespace 的兼容性清单
- `include/linux/ns/ns_common_types.h` —— `FOR_EACH_NS_TYPE`、`CLONE_NS_ALL` 与两级引用计数的说明
- `include/linux/proc_ns.h` —— `proc_ns_operations` 的回调契约
- 相关文档:
  - [61-cred.md](./61-cred.md) —— user namespace 与凭据、capability 的关系
  - [04-process.md](./04-process.md) —— `copy_process()` 中 namespace 的复制时机
  - [../vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md) —— mount namespace 的挂载树
