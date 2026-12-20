# 61 凭证与权限:cred、capability 与 setuid 族

> **对应源码**:`include/linux/cred.h`、`kernel/cred.c`、`kernel/sys.c`、`kernel/capability.c`、`security/commoncap.c`、`kernel/user.c`、`kernel/ucount.c`、`fs/exec.c`、`fs/proc/array.c`、`include/linux/sched/coredump.h`
> **内核版本**:v7.3.9

## 1. 概述

每个任务带两个指向 `struct cred` 的指针:`real_cred`(客观凭据,"我真的是谁",用于审计、`getuid()`)和 `cred`(主观凭据,"我现在被当作谁",用于权限检查)。两者几乎总是相同;`override_creds()`/`revert_creds()` 允许内核线程临时只换 `cred`,以别的身份干活。

凭据是**不可变对象 + 写时复制**:要改任何字段,必须 `prepare_creds()` 复制一份、在副本上修改、再 `commit_creds()` 用 RCU 一次性替换两个指针。这样无锁的读者(`current_cred()`、`__task_cred()`)永远看到一份完整的凭据。

一份凭据里有三类东西:

| 类别 | 字段 | 用途 |
| ---- | ---- | ---- |
| ID 集 | `uid/gid`、`euid/egid`、`suid/sgid`、`fsuid/fsgid` | 八个 `kuid_t`/`kgid_t`,分别是 real / effective / saved / filesystem |
| capability 集 | `cap_permitted`、`cap_effective`、`cap_inheritable`、`cap_bset`、`cap_ambient` | 五个 `kernel_cap_t` 位图 |
| 附属对象 | `user`、`user_ns`、`ucounts`、`group_info`、keyring、LSM `security` | 资源记账、ID 映射、补充组、密钥、安全模块私有数据 |

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct cred` | 一份完整的凭据 | `include/linux/cred.h:115` |
| `kernel_cap_t` | capability 位图,本树里就是一个 `u64`(`typedef struct { u64 val; }`) | `include/linux/capability.h:24` |
| `CAP_*` | capability 编号(`CAP_CHOWN` … `CAP_CHECKPOINT_RESTORE`) | `include/uapi/linux/capability.h` |
| `struct user_struct` | 按 uid 聚合的内核对象(epoll/in-flight/pin 记账、ratelimit) | `include/linux/sched/user.h` |
| `struct ucounts` | 按 (user_ns, uid) 的 namespace 数量与 rlimit 计数 | `include/linux/user_namespace.h:122` |
| `struct group_info` | 补充组列表 | `include/linux/cred.h` |
| `init_cred` | 0 号任务的凭据,所有内核线程的"默认身份" | `init/init_task.c:80` |
| `TASK_DUMPABLE_OFF` / `OWNER` / `ROOT` | dumpable 的三档 | `include/linux/sched/coredump.h:11-13` |
| `LSM_SETID_ID` / `_RE` / `_RES` / `_FS` | 通知 LSM "这是哪一种 setid 调用" | `include/linux/security.h:242-251` |

### 2.1 八个 ID

| 字段 | 用户态名字 | 谁看 |
| ---- | ---------- | ---- |
| `uid`/`gid` | real UID/GID | `getuid()`、`getgid()`;信号 `si_uid` |
| `euid`/`egid` | effective UID/GID | 大部分权限检查的默认身份;`kill()` 权限 |
| `suid`/`sgid` | saved UID/GID | setuid 程序"还能回到谁" |
| `fsuid`/`fsgid` | filesystem UID/GID | VFS 的属主判断;`ls -l` 的新文件属主 |

内核内部用 `kuid_t`/`kgid_t`(**全局** ID,与 user namespace 无关)保存;用户态看到的数字要经过 `from_kuid_munged(cred->user_ns, kuid)` 换算,写入时用 `make_kuid(ns, uid)`,`uid_valid()` 检查映射是否存在。

### 2.2 五个 capability 集合

| 集合 | 字段 | 含义 |
| ---- | ---- | ---- |
| permitted | `cap_permitted` | 本进程**能**使用的能力上限 |
| effective | `cap_effective` | 当前**正在**生效的能力,`capable()` 只查它 |
| inheritable | `cap_inheritable` | exec 时可传给新程序的能力 |
| bounding | `cap_bset` | exec 时文件能力不能超出这个集合;只能减不能加 |
| ambient | `cap_ambient` | 非特权程序 exec 后仍保留的能力,来自 `prctl(PR_CAP_AMBIENT_RAISE)` |

exec 时的计算公式(`security/commoncap.c:919` 的 `cap_bprm_creds_from_file()`):

```text
pP' = (X & fP) | (pI & fI) | pA'
pE' = fE ? pP' : pA'
```

`X` 是 `cap_bset`,fP/fI/fE 来自文件 xattr `security.capability`;若 euid 变了或文件有能力,`pA'` 清零。

### 2.3 dumpable:`ptrace` 与 `/proc` 的总开关

| 值 | 含义 | 效果 |
| -- | ---- | ---- |
| `TASK_DUMPABLE_OFF`(0) | 不可 dump | `ptrace` 需要 `CAP_SYS_PTRACE`;`/proc/<pid>/*` 属主变 root |
| `TASK_DUMPABLE_OWNER`(1) | 默认 | 同 uid 可 `ptrace`;可 core dump |
| `TASK_DUMPABLE_ROOT`(2) | `fs.suid_dumpable = 2` | 以 root 身份 dump;`ptrace` 仍需 `CAP_SYS_PTRACE` |

`commit_creds()` 在 euid/egid/fsuid/fsgid 变化或 capability 收缩时把 dumpable 设成 `fs.suid_dumpable`(`kernel/cred.c:381-399`),这就是"setuid 程序不能被同用户 gdb"的来源。

## 3. 核心流程

### 3.1 fork:`copy_creds()`

`kernel/cred.c:263`。两条路:

- **`CLONE_THREAD` 且没有 `thread_keyring`**:直接 `get_cred_many(p->cred, 2)` 共享同一份凭据(两个指针各一个引用),不走复制;
- **其它情况**:`prepare_creds()` 复制一份;带 `CLONE_NEWUSER` 时 `create_user_ns()` + `set_cred_ucounts()`;处理 keyring(线程 keyring 只在同组线程间继承,process keyring 只在非线程间继承);最后 `p->cred = p->real_cred = get_cred(new)` 并给 `UCOUNT_RLIMIT_NPROC` 加一。

### 3.2 exec:凭据在这里被重算

```text
bprm_creds_from_file()               fs/exec.c:1701
  ├─ prepare_bprm_creds() → prepare_exec_creds()   fs/exec.c:1425 / :1430(execve 一开始)
  ├─ cap_bprm_creds_from_file()       security/commoncap.c:919
  │    ├─ get_file_caps()             读 security.capability xattr
  │    ├─ handle_privileged_root()    euid==0 时文件能力叠加
  │    ├─ LSM_UNSAFE_*/no_new_privs   降权
  │    ├─ pP'/pE' 公式,清 ambient
  │    └─ suid/fsuid/euid 对齐
  └─ security_bprm_creds_for_exec()   其它 LSM
begin_new_exec()
  └─ commit_creds(bprm->cred)         fs/exec.c:1317
```

exec 是唯一一处"凭据可以从文件获得能力"的地方,所以 `cred_guard_mutex` 把整个计算与 `ptrace_attach()` 互斥(`LSM_UNSAFE_PTRACE` 表示被跟踪的 setuid 程序不能拿到新能力,除非 tracer 有 `CAP_SYS_PTRACE`)。

### 3.3 setuid 族:规则与实现模式

所有 `__sys_set*id()`(`kernel/sys.c:413-948`)遵循同一个模式:

```text
make_kuid(current_user_ns(), id) → uid_valid()
  → no-op 检查(直接返回 0)
  → 判断是否"新"值 → 需要 ns_capable_setid(CAP_SETUID/SETGID)
  → prepare_creds() → 改字段 → set_user()(uid 变化时)
  → security_task_fix_set*id() → set_cred_ucounts() → flag_nproc_exceeded()
  → commit_creds();失败则 abort_creds()
```

规则(以 uid 为例,gid 完全对称):

| 调用 | 无 `CAP_SETUID` 时允许的值 | `suid` 的变化 | 备注 |
| ---- | -------------------------- | ------------- | ---- |
| `setuid(u)` | `u` 必须等于当前 `uid` 或 `suid` | 若有 cap:`suid = uid = u`;否则不变 | SysV SAVED_IDS 语义,root 一旦 setuid 就回不去 |
| `setreuid(r, e)` | `r` ∈ {uid, euid},`e` ∈ {uid, euid, suid} | 设了 `r`,或 `e != uid` 时 `suid = euid` | BSD 语义,setuid 程序可临时降权再升回 |
| `setresuid(r, e, s)` | 每个非 `-1` 的值都必须等于旧 `{uid, euid, suid}` 之一 | 直接写 `s` | 最灵活;`-1` 表示不改 |
| `setfsuid(u)` | `u` ∈ {uid, euid, suid, fsuid} | 不变 | 只影响 `fsuid`;返回旧 `fsuid`(失败也返回旧值而不是 `-EPERM`) |

`ns_capable_setid()`(`kernel/capability.c:397`)与 `ns_capable()` 的唯一区别是带 `CAP_OPT_INSETID`,告诉 LSM 这是 setid 系统调用内部的检查(SELinux/AppArmor 据此给出不同审计结果)。`set_user()`(`kernel/sys.c:523`)换 `user_struct`;`flag_nproc_exceeded()`(`:536`)不在这里拒绝 `RLIMIT_NPROC` 超限,而是打 `PF_NPROC_EXCEEDED` 标志,推迟到 exec 时才失败——因为太多程序不检查 `setuid()` 的返回值。

### 3.4 `capable()`:从 cred 到 namespace 遍历

```text
capable(cap)                       kernel/capability.c:413  = ns_capable(&init_user_ns, cap)
ns_capable(ns, cap)                :360
  └─ ns_capable_common()           :330 → security_capable(current_cred(), ns, cap, opts)
        └─ cap_capable()           security/commoncap.c:124
              └─ cap_capable_helper()  :68
                    ├─ ns == cred_ns → 查 cap_effective
                    ├─ ns->level <= cred_ns->level → -EPERM
                    ├─ ns->parent == cred_ns && ns->owner == cred->euid → 0
                    └─ ns = ns->parent,继续向上
```

关键语义:**在父 user ns 拥有能力,等于在所有子孙 ns 都拥有;在子 ns 拥有不等于在父 ns 拥有**。`capable()` 检查的是初始 ns,所以容器内的 "root" 对 `capable(CAP_SYS_ADMIN)` 返回 false。

### 3.5 `commit_creds()`:一次替换、多处副作用

`kernel/cred.c:368`。顺序:

1. `get_cred(new)`(主观指针也要一个引用);
2. 判断 dumpable 是否要改:euid/egid/fsuid/fsgid 变化或 capability 不是超集 → `task_exec_state_set_dumpable(suid_dumpable)`,清 `pdeath_signal`,`smp_wmb()`;
3. `key_fsuid_changed()`/`key_fsgid_changed()`;
4. `ucounts` 的 `RLIMIT_NPROC` 计数迁移;
5. `rcu_assign_pointer(task->real_cred, new)` 与 `rcu_assign_pointer(task->cred, new)`——**两个指针各一次**;
6. `switch_cred_namespaces()` 调整 user ns 的 active 引用;
7. `proc_id_connector()` 通知 cn_proc;`put_cred_many(old, 2)` 释放旧的两份引用。

`BUG_ON(task->cred != old)`:`commit_creds()` 不允许在 `override_creds()` 生效期间调用。

### 3.6 销毁:`__put_task_struct()` 里的 `exit_creds()`

`kernel/cred.c:90`,由 `__put_task_struct()`(`kernel/fork.c:766`)在 `task_struct` 引用归零时调用:清空两个指针,`real_cred == cred` 时 `put_cred_many(cred, 2)`,否则各放一次。引用归零后 `__put_cred()`(`:71`)走 `call_rcu()` 延迟释放(`non_rcu` 位置位时直接释放),因为读者可能在 RCU 读侧临界区里拿着这个指针。

## 4. 关键代码走读

### 4.1 `prepare_creds()`:复制并逐项加引用

`kernel/cred.c:179`

```c
	new = kmem_cache_alloc(cred_jar, GFP_KERNEL);
	if (!new)
		return NULL;

	old = task->cred;
	memcpy(new, old, sizeof(struct cred));

	new->non_rcu = 0;
	atomic_long_set(&new->usage, 1);
	get_group_info(new->group_info);
	get_uid(new->user);
	get_user_ns(new->user_ns);
#ifdef CONFIG_KEYS
	key_get(new->session_keyring);
	key_get(new->process_keyring);
	key_get(new->thread_keyring);
	key_get(new->request_key_auth);
#endif
#ifdef CONFIG_SECURITY
	new->security = NULL;
#endif
	new->ucounts = get_ucounts(new->ucounts);
	if (!new->ucounts)
		goto error;
	if (security_prepare_creds(new, old, GFP_KERNEL_ACCOUNT) < 0)
		goto error;
	return new;
```

`memcpy` 之后 `usage` 重置为 1,**所有被指向的对象都要重新 `get`**,否则旧 cred 释放时会把它们一起带走。LSM 的 `security` 指针先清空,由 `security_prepare_creds()` 重新分配一份私有副本。

### 4.2 `commit_creds()`:dumpable 与内存屏障

`kernel/cred.c:368`(节选)

```c
	BUG_ON(task->cred != old);
	get_cred(new); /* we will require a ref for the subj creds too */

	if (!uid_eq(old->euid, new->euid) || !gid_eq(old->egid, new->egid) ||
	    !uid_eq(old->fsuid, new->fsuid) || !gid_eq(old->fsgid, new->fsgid) ||
	    !cred_cap_issubset(old, new)) {
		if (task->mm)
			task_exec_state_set_dumpable(suid_dumpable);
		task->pdeath_signal = 0;
		/* 与 __ptrace_may_access() 里的 smp_rmb() 配对 */
		smp_wmb();
	}

	if (!uid_eq(new->fsuid, old->fsuid))
		key_fsuid_changed(new);
	if (!gid_eq(new->fsgid, old->fsgid))
		key_fsgid_changed(new);

	if (new->user != old->user || new->user_ns != old->user_ns)
		inc_rlimit_ucounts(new->ucounts, UCOUNT_RLIMIT_NPROC, 1);

	rcu_assign_pointer(task->real_cred, new);
	rcu_assign_pointer(task->cred, new);
	if (new->user != old->user || new->user_ns != old->user_ns)
		dec_rlimit_ucounts(old->ucounts, UCOUNT_RLIMIT_NPROC, 1);
	if (new->user_ns != old->user_ns)
		switch_cred_namespaces(old, new);
	/* ... proc_id_connector ... */
	put_cred_many(old, 2);
	return 0;
```

`cred_cap_issubset(old, new)`(`kernel/cred.c:329`)在跨 user ns 时用"new 所在 ns 的 owner 是否等于 old 的 euid"来判定,与 `cap_capable_helper()` 的规则一致。

### 4.3 `copy_creds()`:线程共享的捷径

`kernel/cred.c:263`(节选)

```c
	if (!p->cred->thread_keyring && clone_flags & CLONE_THREAD) {
		p->real_cred = get_cred_many(p->cred, 2);
		inc_rlimit_ucounts(task_ucounts(p), UCOUNT_RLIMIT_NPROC, 1);
		get_cred_namespaces(p);
		return 0;
	}

	new = prepare_creds();
	if (!new)
		return -ENOMEM;

	if (clone_flags & CLONE_NEWUSER) {
		ret = create_user_ns(new);
		if (ret < 0)
			goto error_put;
		ret = set_cred_ucounts(new);
		if (ret < 0)
			goto error_put;
	}
	/* ... keyring 继承规则 ... */
	p->cred = p->real_cred = get_cred(new);
```

`pthread_create` 的 `CLONE_THREAD` 路径不分配任何内存,只是引用计数加二——这是线程创建快于进程创建的原因之一。

### 4.4 `__sys_setuid()`:SysV 语义的精确实现

`kernel/sys.c:651`

```c
	kuid = make_kuid(ns, uid);
	if (!uid_valid(kuid))
		return -EINVAL;

	new = prepare_creds();
	if (!new)
		return -ENOMEM;
	old = current_cred();

	retval = -EPERM;
	if (ns_capable_setid(old->user_ns, CAP_SETUID)) {
		new->suid = new->uid = kuid;
		if (!uid_eq(kuid, old->uid)) {
			retval = set_user(new);
			if (retval < 0)
				goto error;
		}
	} else if (!uid_eq(kuid, old->uid) && !uid_eq(kuid, new->suid)) {
		goto error;
	}

	new->fsuid = new->euid = kuid;

	retval = security_task_fix_setuid(new, old, LSM_SETID_ID);
	if (retval < 0)
		goto error;
	retval = set_cred_ucounts(new);
	if (retval < 0)
		goto error;
	flag_nproc_exceeded(new);
	return commit_creds(new);
error:
	abort_creds(new);
	return retval;
```

注释里那段对 POSIX 的抱怨值得读:`setuid()` 对 root 来说连 saved uid 一起改,所以 sendmail 这类 setuid-root 程序一旦 `setuid(nobody)` 就再也回不去;要"临时降权再升回"必须用 BSD 风格的 `setreuid()`。

### 4.5 `cap_capable_helper()`:namespace 向上走

`security/commoncap.c:68`

```c
	struct user_namespace *ns = target_ns;

	for (;;) {
		if (likely(ns == cred_ns))
			return cap_raised(cred->cap_effective, cap) ? 0 : -EPERM;

		if (ns->level <= cred_ns->level)
			return -EPERM;

		if ((ns->parent == cred_ns) && uid_eq(ns->owner, cred->euid))
			return 0;

		/* If you have a capability in a parent user ns, then you have
		 * it over all children user namespaces as well. */
		ns = ns->parent;
	}
```

三条规则:同 ns 看 `cap_effective`;目标 ns 比 cred 的 ns 更"低"则拒绝;**ns 的 owner 在其父 ns 里拥有该 ns 的全部能力**——这就是 `unshare -r` 之后 "root" 的来源。

### 4.6 `cap_bprm_creds_from_file()`:exec 的凭据公式

`security/commoncap.c:919`(节选)

```c
	ret = get_file_caps(bprm, file, &effective, &has_fcap);
	root_uid = make_kuid(new->user_ns, 0);
	handle_privileged_root(bprm, has_fcap, &effective, root_uid);

	if (__cap_gained(permitted, new, old))
		bprm->per_clear |= PER_CLEAR_ON_SETID;

	id_changed = !uid_eq(new->euid, old->euid) || !in_group_p(new->egid);
	if ((id_changed || __cap_gained(permitted, new, old)) &&
	    ((bprm->unsafe & ~LSM_UNSAFE_PTRACE) ||
	     !ptracer_capable(current, new->user_ns))) {
		if (!ns_capable(new->user_ns, CAP_SETUID) ||
		    (bprm->unsafe & LSM_UNSAFE_NO_NEW_PRIVS)) {
			new->euid = new->uid;
			new->egid = new->gid;
		}
		new->cap_permitted = cap_intersect(new->cap_permitted,
						   old->cap_permitted);
	}

	new->suid = new->fsuid = new->euid;
	new->sgid = new->fsgid = new->egid;

	if (has_fcap || id_changed)
		cap_clear(new->cap_ambient);

	new->cap_permitted = cap_combine(new->cap_permitted, new->cap_ambient);
	if (effective)
		new->cap_effective = new->cap_permitted;
	else
		new->cap_effective = new->cap_ambient;
```

- `LSM_UNSAFE_SHARE`/`NOROOT`/`NO_NEW_PRIVS`/`PTRACE`:共享 `fs`/`files`、被跟踪、`no_new_privs` 都会让 setuid/文件能力失效或降级;
- `PR_SET_NO_NEW_PRIVS` 之后 exec 永远拿不到新能力,这是 seccomp 过滤器能安全工作的前提;
- `suid = fsuid = euid`:exec 之后 saved id 跟随新的 effective id。

### 4.7 `override_creds()` 与 `kernel_cred()`

`include/linux/cred.h:181-189`

```c
static inline const struct cred *override_creds(const struct cred *override_cred)
{
	return rcu_replace_pointer(current->cred, override_cred, 1);
}

static inline const struct cred *revert_creds(const struct cred *revert_cred)
{
	return rcu_replace_pointer(current->cred, revert_cred, 1);
}
```

只换主观凭据、不动 `real_cred`。内核线程和 `kthreadd` 继承 `init_cred`(`kernel_cred()` 就是 `init_task.cred`),`scoped_with_kernel_creds()` 用 RAII 把一段代码包进 root 身份;overlayfs 用 `ovl_override_creds()`(`fs/overlayfs/util.c:65`)以挂载者身份访问底层目录,nfsd/cachefiles 用 `prepare_kernel_cred(&init_task)` 构造一份干净的内核凭据。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_MULTIUSER` | 编译整组 `set*id`/`get*id` 系统调用;关闭后 uid/gid 永远是 0 | `kernel/sys.c:412-988` |
| `CONFIG_USER_NS` | user namespace 与按 ns 的 capability 判定 | `create_user_ns()`、`cap_capable_helper()` |
| `CONFIG_SECURITY` | `cred->security` LSM blob、`security_*` 钩子 | `prepare_creds()`、`commit_creds()` |
| `CONFIG_KEYS` | 四类 keyring 随 cred 复制/释放 | `prepare_creds()`、`copy_creds()` |
| `fs.suid_dumpable` | setuid 程序能否 core dump、dump 文件属主 | `fs/exec.c:88`、`commit_creds()` |
| `RLIMIT_NPROC` | 每用户进程数(经 `ucounts` 分层) | `copy_process()` 检查、`flag_nproc_exceeded()` |
| `/proc/<pid>/status` 的 `Uid`/`Gid`/`CapInh`/`CapPrm`/`CapEff`/`CapBnd`/`CapAmb`/`NoNewPrivs` | 观察凭据 | `fs/proc/array.c:188-192`、`:325-334` |

## 6. 与其他模块的交互

- **进程生命周期**:`copy_creds()` 在 `copy_process()` 里先于 `copy_namespaces()` 执行;`exit_creds()` 在 `__put_task_struct()` 里释放最后的引用,见 [04-process.md](./04-process.md)。
- **命名空间**:`cred->user_ns` 决定 ID 映射与 capability 范围;`create_user_ns()` 在新 cred 上工作,见 [59-namespace.md](./59-namespace.md) §3.6。
- **ptrace**:`__ptrace_may_access()` 比对六个 ID、查 `CAP_SYS_PTRACE`、看 dumpable,并与 `commit_creds()` 的 `smp_wmb()` 配对,见 [60-ptrace.md](./60-ptrace.md) §4.1。
- **内核线程**:`kthreadd` 以 `init_cred` 运行,子线程继承;`kernel_cred()` 是 `init_task.cred`,见 [62-kthread.md](./62-kthread.md)。
- **信号**:`si_uid` 来自 `current_uid()`,跨 user ns 发送时按目标 `cred->user_ns` 换算,见 [58-signal.md](./58-signal.md) §3.1。
- **VFS**:`fsuid`/`fsgid` 与 `group_info` 决定 `inode_permission()` 的结果;`capable_wrt_inode_uidgid()` 处理 idmapped mount,见 [../vfs/32-vfs-namei.md](../vfs/32-vfs-namei.md)。
- **task_struct**:`real_cred`/`cred`/`ptracer_cred` 三个指针,见 [06-task-struct.md](./06-task-struct.md) §4.6。

## 7. 参考资料

- `Documentation/security/credentials.rst` —— 凭据子系统的官方说明(引用计数、`override_creds` 的用法)
- `include/uapi/linux/capability.h` —— `CAP_*` 编号与 `cap_user_header_t`/`cap_user_data_t`
- `include/linux/cred.h` —— `struct cred` 与 `get_cred`/`put_cred`/`override_creds` 的注释
- `Documentation/security/keys/core.rst` —— keyring 的生命周期
- 相关文档:
  - [59-namespace.md](./59-namespace.md) —— `cred->user_ns` 与 capability 的层级语义
  - [60-ptrace.md](./60-ptrace.md) —— 基于 cred 的访问检查
  - [04-process.md](./04-process.md) —— `copy_creds()`/`exit_creds()` 的调用点
