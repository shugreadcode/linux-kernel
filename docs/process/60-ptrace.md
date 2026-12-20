# 60 ptrace:附加、停止事件与寄存器访问

> **对应源码**:`kernel/ptrace.c`、`include/linux/ptrace.h`、`include/uapi/linux/ptrace.h`、`kernel/signal.c`、`kernel/exit.c`、`kernel/fork.c`、`kernel/seccomp.c`、`arch/x86/kernel/ptrace.c`、`include/linux/sched/jobctl.h`
> **内核版本**:v7.3.9

## 1. 概述

ptrace 让一个任务(tracer)观察并控制另一个任务(tracee):读写寄存器与内存、拦截系统调用、改写或吞掉信号、跟踪 fork/exec/exit 事件、配合 seccomp 过滤系统调用。内核里没有一个"调试服务器",它是三件事的组合:

1. **父子关系的重定向**:`tracee->parent` 指向 tracer,`real_parent` 不变——所有本该发给真实父进程的通知(`SIGCHLD`、`wait()` 可见性)改发给 tracer;
2. **一组 jobctl 状态位**,让 tracee 在特定点进入 `TASK_TRACED` 睡眠,等 tracer 用 `PTRACE_CONT` 一类的请求放行;
3. **一个请求分发器** `ptrace_request()` 加架构层 `arch_ptrace()`:前半段处理通用请求(siginfo、掩码、事件选项),后半段处理寄存器与单步。

`task->ptrace` 的所有权规则写在 `include/linux/ptrace.h:24-30` 的注释里:**任务运行时自己拥有这些标志;任务停止后由 tracer 拥有**。这就是为什么 `PTRACE_SETOPTIONS` 必须在 tracee 停止时才安全。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `task_struct::ptrace` | `PT_PTRACED`/`PT_SEIZED`/`PT_TRACE_*`/`PT_EXITKILL`/`PT_SUSPEND_SECCOMP` | `include/linux/sched.h:858` |
| `task_struct::ptraced` / `ptrace_entry` | tracer 持有的 tracee 链表 / tracee 在该链表上的节点 | `include/linux/sched.h:1114-1115` |
| `task_struct::parent` / `real_parent` | 收通知的父进程 / 生物学父进程 | `include/linux/sched.h:1096`、`:1099` |
| `task_struct::ptracer_cred` | attach 时 tracer 的凭据快照 | `include/linux/sched.h:1172` |
| `task_struct::exit_code` | 停止原因;恢复时又被 tracer 写成"要注入的信号" | `include/linux/sched.h:988` |
| `task_struct::ptrace_message` / `last_siginfo` | `PTRACE_GETEVENTMSG` 的载荷 / 停止期间的 siginfo | `include/linux/sched.h:1329-1330` |
| `JOBCTL_TRACED` / `JOBCTL_TRAPPING` | 已进入 TRACED / 正在切换到 TRACED | `include/linux/sched/jobctl.h` |
| `JOBCTL_TRAP_STOP` / `JOBCTL_TRAP_NOTIFY` / `JOBCTL_LISTENING` / `JOBCTL_PTRACE_FROZEN` | SEIZE 模式下的停止陷阱、事件通知、LISTEN、ptrace 操作期间的冻结 | `include/linux/sched/jobctl.h` |
| `PTRACE_MODE_READ` / `ATTACH` / `FSCREDS` / `REALCREDS` / `NOAUDIT` | `ptrace_may_access()` 的访问模式 | `include/linux/ptrace.h:63-73` |
| `struct user_regset` / `user_regset_view` | `PTRACE_GETREGSET`/`SETREGSET` 的寄存器集合描述 | `include/linux/regset.h` |
| `struct syscall_info` | `PTRACE_GET_SYSCALL_INFO` 返回的系统调用信息 | `include/linux/ptrace.h:15` |

### 2.1 `parent` 与 `real_parent`

| 字段 | 谁读 | 被 ptrace 后 |
| ---- | ---- | ------------ |
| `real_parent` | `getppid()`、孤儿收养 | 不变 |
| `parent` | `wait()`、`do_notify_parent()`、`ptrace_parent()` | 指向 tracer |

`ptrace_reparented(child)`(`include/linux/ptrace.h:91`)就是 `!same_thread_group(real_parent, parent)`。`__ptrace_link()` 同时改 `parent`、挂 `ptraced` 链表、保存 `ptracer_cred`;`__ptrace_unlink()` 全部还原。

### 2.2 `PT_SEIZED`:新式 attach

`PTRACE_SEIZE` 与传统 `PTRACE_ATTACH` 的区别:

| 行为 | `PTRACE_ATTACH` | `PTRACE_SEIZE` |
| ---- | --------------- | -------------- |
| attach 时 | 立刻给 tracee 发 `SIGSTOP` | 不打断 tracee |
| 让 tracee 停下来 | 等 `SIGSTOP` 生效 | `PTRACE_INTERRUPT` → `PTRACE_EVENT_STOP` |
| 组停止 | signal-delivery-stop(老式) | `PTRACE_EVENT_STOP`,可用 `PTRACE_LISTEN` 不必立刻恢复 |
| 附加选项 | 只能之后 `PTRACE_SETOPTIONS` | 可在 `data` 里直接带 `PTRACE_O_*` |

`PT_SEIZED` 的检查散布在信号路径里:`prepare_signal(SIGCONT)`、`do_signal_stop()`、`__ptrace_unlink()` 都对 `PT_SEIZED` 做特判(见 `kernel/signal.c:909`、`:2680`)。

### 2.3 事件使能位

`PTRACE_SETOPTIONS` 把 `PTRACE_O_*` 左移 `PT_OPT_FLAG_SHIFT`(3)后存进 `task->ptrace`,形成 `PT_TRACE_FORK`/`PT_TRACE_VFORK`/`PT_TRACE_CLONE`/`PT_TRACE_EXEC`/`PT_TRACE_VFORK_DONE`/`PT_TRACE_EXIT`/`PT_TRACE_SECCOMP`(`include/linux/ptrace.h:35-44`)。`ptrace_event()`(`include/linux/ptrace.h:149`)只检查对应位:

```c
static inline void ptrace_event(int event, unsigned long message)
{
	if (unlikely(ptrace_event_enabled(current, event))) {
		ptrace_notify((event << 8) | SIGTRAP, message);
	} else if (event == PTRACE_EVENT_EXEC) {
		/* legacy EXEC report via SIGTRAP */
		if ((current->ptrace & (PT_PTRACED|PT_SEIZED)) == PT_PTRACED)
			send_sig(SIGTRAP, current, 0);
	}
}
```

老式(非 SEIZE)tracee 在 `execve()` 时即使没开 `PTRACE_O_TRACEEXEC` 也会收到一个 `SIGTRAP`——这是 gdb 能在 exec 后重新附着的历史原因。

## 3. 核心流程

### 3.1 attach:`ptrace_attach()` 的三层锁

`kernel/ptrace.c:434`

```text
ptrace(PTRACE_ATTACH/SEIZE, pid)
  └─ SYSCALL_DEFINE4(ptrace)              kernel/ptrace.c:1419
       ├─ find_get_task_by_vpid(pid)
       └─ ptrace_attach()
            ├─ cred_guard_mutex(signal)      与 execve 的凭据计算互斥
            │    ├─ task_lock + __ptrace_may_access(ATTACH_REALCREDS)
            │    └─ write_lock_irq(tasklist_lock)
            │         ├─ exit_state / 已被跟踪 → -EPERM
            │         ├─ task->ptrace = flags
            │         ├─ ptrace_link(task, current)     parent = tracer
            │         └─ ptrace_set_stopped(task, seize)
            └─ wait_on_bit(&task->jobctl, JOBCTL_TRAPPING_BIT, TASK_KILLABLE)
```

`cred_guard_mutex` 的作用是防止 attach 与 `execve()` 的 `bprm_creds_from_file()` 交错:一个 setuid 程序在 exec 过程中被 attach,凭据计算结果会不同(见 [61-cred.md](./61-cred.md) §4.6)。`JOBCTL_TRAPPING` 则保证 `ptrace_attach()` 返回时 tracee 已经置好 `JOBCTL_TRACED`(或者过渡被别的事件取消),tracer 紧接着的 `wait()` 不会因为 attach 尚未完成而扑空。

### 3.2 `PTRACE_TRACEME`:反向 attach

`ptrace_traceme()`(`kernel/ptrace.c:512`):在 `tasklist_lock` 写锁下检查 `current->ptrace` 为空、`security_ptrace_traceme(current->parent)` 通过、`real_parent` 没有 `PF_EXITING`,然后 `current->ptrace = PT_PTRACED; ptrace_link(current, current->real_parent);`。它**不会立刻停止**,子进程随后 `execve()` 或收到信号时才产生第一次停止事件,父进程用 `wait()` 接住。

### 3.3 四种停止

| 停止类型 | 触发点 | 进入函数 | tracer 看到 |
| -------- | ------ | -------- | ----------- |
| signal-delivery-stop | 信号出队后、投递前 | `ptrace_signal()`(`kernel/signal.c:2810`) | `WIFSTOPPED`,`WSTOPSIG` = 信号号 |
| group-stop(老式) | 组停止信号出队 | `ptrace_stop(signr, CLD_STOPPED, 0, NULL)` | 同上 |
| `PTRACE_EVENT_STOP`(SEIZE) | `JOBCTL_TRAP_STOP`/组停止 | `do_jobctl_trap()`(`kernel/signal.c:2747`) | `status >> 8 == PTRACE_EVENT_STOP` |
| syscall-stop / 事件停止 | 系统调用入口/出口、fork/exec/exit、seccomp | `ptrace_notify()` → `ptrace_stop()`(`kernel/signal.c:2593`、`:2428`) | `SIGTRAP` + `(event << 8)` |

所有路径最终汇入 `ptrace_stop()`:设 `TASK_TRACED`、记录 `exit_code`/`last_siginfo`/`ptrace_message`、通知 tracer、`schedule()`,醒来后把 tracer 写进 `exit_code` 的值作为返回值交回调用者。

### 3.4 事件通知:`ptrace_event()` 到 tracer 的 `wait()`

```mermaid
sequenceDiagram
    participant T as tracee
    participant K as kernel
    participant R as tracer
    T->>K: ptrace_event(PTRACE_EVENT_EXIT, code)
    K->>K: ptrace_notify((event<<8)|SIGTRAP)
    K->>K: ptrace_stop(): TASK_TRACED, jobctl |= TRACED
    K->>R: do_notify_parent_cldstop(current, true, CLD_TRAPPED)
    R->>R: wait() 返回 WIFSTOPPED, status>>8 == event
    R->>K: PTRACE_GETEVENTMSG → 读 ptrace_message
    R->>K: PTRACE_CONT, data = 0(不注入信号)
    K->>T: exit_code = 0, wake_up_state(__TASK_TRACED)
    T->>T: ptrace_stop() 返回 0,继续执行
```

事件的产生点:`fs/exec.c:1841`(`PTRACE_EVENT_EXEC`)、`kernel/fork.c:2841`/`:2845`(`PTRACE_EVENT_FORK/VFORK/CLONE` 与 `VFORK_DONE`,用 `ptrace_event_pid()` 把 PID 换算到 tracer 的 pid namespace)、`kernel/exit.c:923`(`PTRACE_EVENT_EXIT`)、`kernel/seccomp.c:1309`(`PTRACE_EVENT_SECCOMP`)。

### 3.5 fork:子进程继承跟踪关系

`copy_process()` 在 `kernel/fork.c:2533` 调用 `ptrace_init_task(p, (clone_flags & CLONE_PTRACE) || trace)`(`include/linux/ptrace.h:201`):

```c
	INIT_LIST_HEAD(&child->ptrace_entry);
	INIT_LIST_HEAD(&child->ptraced);
	child->jobctl = 0;
	child->ptrace = 0;
	child->parent = child->real_parent;

	if (unlikely(ptrace) && current->ptrace) {
		child->ptrace = current->ptrace;
		__ptrace_link(child, current->parent, current->ptracer_cred);

		if (child->ptrace & PT_SEIZED)
			task_set_jobctl_pending(child, JOBCTL_TRAP_STOP);
		else
			sigaddset(&child->pending.signal, SIGSTOP);
	}
```

- 子进程**继承全部 `PT_TRACE_*` 选项**并被直接挂到同一个 tracer 上,`ptracer_cred` 也沿用——所以 gdb 才能"follow-fork";
- 老式模式下子进程带着 `SIGSTOP` 出生,在 `wake_up_new_task()` 后立刻停在 `ptrace_stop()`;SEIZE 模式下用 `JOBCTL_TRAP_STOP`;
- `trace` 参数来自 `kernel_clone()`:只有 tracer 开了对应的 fork 事件时才为真,否则即使 tracer 正在跟踪,子进程也不会被自动跟踪(除非显式带 `CLONE_PTRACE`)。

### 3.6 恢复:`ptrace_resume()`

`kernel/ptrace.c:849`

| 请求 | 设置的系统调用工作 | 单步 |
| ---- | ------------------ | ---- |
| `PTRACE_CONT` | 清 `SYSCALL_TRACE`/`SYSCALL_EMU` | 关闭 |
| `PTRACE_SYSCALL` | `SYSCALL_TRACE` | 关闭 |
| `PTRACE_SYSEMU` / `PTRACE_SYSEMU_SINGLESTEP` | `SYSCALL_EMU`(必要时加单步) | 视请求 |
| `PTRACE_SINGLESTEP` / `PTRACE_SINGLEBLOCK` | 清 | `user_enable_single_step()` / `user_enable_block_step()` |

末尾在 `siglock` 下 `child->exit_code = data`(要注入的信号,0 表示吞掉)、清 `JOBCTL_TRACED`、`wake_up_state(child, __TASK_TRACED)`。`exit_code` 与 `state` 必须在同一把锁下改,否则 `wait_task_stopped()` 可能把新写入的 `exit_code` 当成一次新的停止报告。

### 3.7 detach 与 tracer 退出

- `PTRACE_DETACH` → `ptrace_detach()`(`kernel/ptrace.c:589`)→ `__ptrace_detach()`(`:563`)→ `__ptrace_unlink()`(`:135`);
- tracer 自己退出 → `exit_ptrace()`(`:620`)遍历 `tracer->ptraced`,对每个 tracee 调 `__ptrace_detach()`,带 `PT_EXITKILL` 的先 `send_sig_info(SIGKILL, SEND_SIG_PRIV, p)`。

`__ptrace_unlink()` 的还原逻辑很讲究:`parent = real_parent`、清 `ptrace`、清 `JOBCTL_TRAP_MASK`/`TRAPPING`,然后**如果组停止仍在进行,重新置 `JOBCTL_STOP_PENDING`**,让 tracee 回到 `TASK_STOPPED` 而不是若无其事地继续跑。

### 3.8 访问内存与寄存器:先保证它没在跑

所有需要读写 tracee 的请求都经过 `ptrace_check_attach()`(`kernel/ptrace.c:257`):

1. `tasklist_lock` 读锁下确认 `child->ptrace && child->parent == current`;
2. `ptrace_freeze_traced(child)`(`:202`):在 `siglock` 下检查 `task_is_traced()` 且无致命信号,置 `JOBCTL_PTRACE_FROZEN`——**连 `SIGKILL` 都不能把它叫醒**;
3. `wait_task_inactive(child, __TASK_TRACED | TASK_FROZEN)` 等它真正离开 CPU。

之后 `PTRACE_PEEKDATA`/`POKEDATA` 走 `generic_ptrace_peekdata()`/`generic_ptrace_pokedata()`(`:1456`/`:1468`)→ `ptrace_access_vm()`(`:69`)→ `access_remote_vm()`(带 `FOLL_FORCE`),寄存器走 `arch_ptrace()`(`arch/x86/kernel/ptrace.c:730`)或 `ptrace_regset()`(`:914`)。请求完成后 `SYSCALL_DEFINE4(ptrace)` 统一 `ptrace_unfreeze_traced()` 解冻。

## 4. 关键代码走读

### 4.1 `__ptrace_may_access()`:谁能 attach 谁

`kernel/ptrace.c:305`

```c
	/* Don't let security modules deny introspection */
	if (same_thread_group(task, current))
		return 0;
	rcu_read_lock();
	if (mode & PTRACE_MODE_FSCREDS) {
		caller_uid = cred->fsuid;
		caller_gid = cred->fsgid;
	} else {
		caller_uid = cred->uid;
		caller_gid = cred->gid;
	}
	tcred = __task_cred(task);
	if (uid_eq(caller_uid, tcred->euid) &&
	    uid_eq(caller_uid, tcred->suid) &&
	    uid_eq(caller_uid, tcred->uid)  &&
	    gid_eq(caller_gid, tcred->egid) &&
	    gid_eq(caller_gid, tcred->sgid) &&
	    gid_eq(caller_gid, tcred->gid))
		goto ok;
	if (ptrace_has_cap(tcred->user_ns, mode))
		goto ok;
	rcu_read_unlock();
	return -EPERM;
ok:
	rcu_read_unlock();
	smp_rmb();
	if (!task_still_dumpable(task, mode))
		return -EPERM;

	return security_ptrace_access_check(task, mode);
```

三层检查:

- **ID 匹配**:调用者的 uid/gid 必须等于目标的 (euid, suid, uid)/(egid, sgid, gid) 全部六个值——这是传统的"同用户才能调试";`PTRACE_MODE_FSCREDS` 用 `fsuid`(经 `/proc` 的文件系统路径),`REALCREDS` 用真实 `uid`(显式 `ptrace()`/`process_vm_writev()`),注释解释了为什么不用 euid;
- **或 `CAP_SYS_PTRACE`**:在目标 cred 所在的 user namespace 里持有该能力(`ptrace_has_cap()`, `:286`);
- **dumpable**:目标不能是 setuid 后变成非 dumpable 的进程(`task_still_dumpable()`, `:293`);`smp_rmb()` 与 `commit_creds()` 里的 `smp_wmb()` 配对,防止"刚降权但还没变 nondumpable"的窗口被利用。

最后交给 LSM(如 Yama 的 `ptrace_scope`)。

### 4.2 `ptrace_attach()`:把 tracee 按住

`kernel/ptrace.c:434`(节选)

```c
	scoped_cond_guard (mutex_intr, return -ERESTARTNOINTR,
			   &task->signal->cred_guard_mutex) {

		scoped_guard (task_lock, task) {
			retval = __ptrace_may_access(task, PTRACE_MODE_ATTACH_REALCREDS);
			if (retval)
				return retval;
		}

		scoped_guard (write_lock_irq, &tasklist_lock) {
			if (unlikely(task->exit_state))
				return -EPERM;
			if (task->ptrace)
				return -EPERM;

			task->ptrace = flags;
			ptrace_link(task, current);
			ptrace_set_stopped(task, seize);
		}
	}

	wait_on_bit(&task->jobctl, JOBCTL_TRAPPING_BIT, TASK_KILLABLE);
	proc_ptrace_connector(task, PTRACE_ATTACH);
```

- `PF_KTHREAD` 与 `same_thread_group()` 的检查在最前面(`:462-465`):内核线程不能被调试,自己也不能调试自己;
- `ptrace_set_stopped()`(`:403`)对 ATTACH 发 `SIGSTOP`(`SEND_SIG_PRIV`,所以不能被屏蔽),对 SEIZE 什么都不发;如果 tracee 已经处于 `TASK_STOPPED`,两者都会置 `JOBCTL_TRAP_STOP | JOBCTL_TRAPPING` 并把它叫醒,让它"过渡"到 `TASK_TRACED`;
- 注释承认这个 `STOPPED → RUNNING → TRACED` 的过渡对同组其它线程的 `WNOHANG wait()` 可能不可见。

### 4.3 `__ptrace_link()` / `__ptrace_unlink()`:双向改写

`kernel/ptrace.c:87`、`:135`

```c
void __ptrace_link(struct task_struct *child, struct task_struct *new_parent,
		   const struct cred *ptracer_cred)
{
	BUG_ON(!list_empty(&child->ptrace_entry));
	list_add(&child->ptrace_entry, &new_parent->ptraced);
	child->parent = new_parent;
	child->ptracer_cred = get_cred(ptracer_cred);
}

void __ptrace_unlink(struct task_struct *child)
{
	clear_task_syscall_work(child, SYSCALL_TRACE);
	child->parent = child->real_parent;
	list_del_init(&child->ptrace_entry);
	old_cred = child->ptracer_cred;
	child->ptracer_cred = NULL;
	put_cred(old_cred);

	spin_lock(&child->sighand->siglock);
	child->ptrace = 0;
	task_clear_jobctl_pending(child, JOBCTL_TRAP_MASK);
	task_clear_jobctl_trapping(child);
	if (!(child->flags & PF_EXITING) &&
	    (child->signal->flags & SIGNAL_STOP_STOPPED ||
	     child->signal->group_stop_count))
		child->jobctl |= JOBCTL_STOP_PENDING;
	if (child->jobctl & JOBCTL_STOP_PENDING || task_is_traced(child))
		ptrace_signal_wake_up(child, true);
	spin_unlock(&child->sighand->siglock);
}
```

`ptracer_cred` 在 attach 时固定,之后 `ptracer_capable()`(`kernel/capability.c:508`)用的就是这份快照——**tracer 事后提权不会自动获得对 tracee 的更多权限**。

### 4.4 `ptrace_stop()`:睡眠与返回值

`kernel/signal.c:2428`(节选)

```c
	if (!current->ptrace || __fatal_signal_pending(current))
		return exit_code;

	set_special_state(TASK_TRACED);
	current->jobctl |= JOBCTL_TRACED;
	smp_wmb();

	current->ptrace_message = message;
	current->last_siginfo = info;
	current->exit_code = exit_code;

	if (why == CLD_STOPPED && (current->jobctl & JOBCTL_STOP_PENDING))
		gstop_done = task_participate_group_stop(current);

	task_clear_jobctl_pending(current, JOBCTL_TRAP_STOP);
	if (info && info->si_code >> 8 == PTRACE_EVENT_STOP)
		task_clear_jobctl_pending(current, JOBCTL_TRAP_NOTIFY);
	task_clear_jobctl_trapping(current);

	spin_unlock_irq(&current->sighand->siglock);
	read_lock(&tasklist_lock);
	if (current->ptrace)
		do_notify_parent_cldstop(current, true, why);
	if (gstop_done && (!current->ptrace || ptrace_reparented(current)))
		do_notify_parent_cldstop(current, false, why);
	/* ... */
	schedule();
	cgroup_leave_frozen(true);

	spin_lock_irq(&current->sighand->siglock);
	exit_code = current->exit_code;
	current->last_siginfo = NULL;
	current->ptrace_message = 0;
	current->exit_code = 0;
	current->jobctl &= ~(JOBCTL_LISTENING | JOBCTL_PTRACE_FROZEN);
	recalc_sigpending_tsk(current);
	return exit_code;
```

- `smp_wmb()` 保证 tracer 在 `wait_task_stopped()` 里看到 `TRACED` 时,`exit_code`/`last_siginfo` 已经写好;
- 两次 `do_notify_parent_cldstop()`:第一次给 tracer,第二次(若组停止完成)给真实父进程——"两个父亲各管各的";
- 返回值就是 tracer 通过 `PTRACE_CONT` 写入的 `exit_code`,常见用法是原信号号、0(吞掉)或换一个信号。

### 4.5 `ptrace_signal()`:tracer 的改写机会

`kernel/signal.c:2810`

```c
	current->jobctl |= JOBCTL_STOP_DEQUEUED;
	signr = ptrace_stop(signr, CLD_TRAPPED, 0, info);

	/* We're back.  Did the debugger cancel the sig?  */
	if (signr == 0)
		return signr;

	/* 如果 tracer 换了信号,重建一份 SI_USER 的 siginfo */
	if (signr != info->si_signo) {
		clear_siginfo(info);
		info->si_signo = signr;
		info->si_code = SI_USER;
		info->si_pid = task_pid_vnr(current->parent);
		info->si_uid = from_kuid_munged(current_user_ns(),
						task_uid(current->parent));
	}

	/* If the (new) signal is now blocked, requeue it.  */
	if (sigismember(&current->blocked, signr) ||
	    fatal_signal_pending(current)) {
		send_signal_locked(signr, info, current, type);
		signr = 0;
	}
	return signr;
```

`JOBCTL_STOP_DEQUEUED` 无条件置位,因为 tracer 可能把信号改成停止信号,返回后 `do_signal_stop()` 需要知道"停止信号已被出队"。tracer 还可以在停止期间用 `PTRACE_SETSIGINFO` 改 `last_siginfo` 指向的内容。

### 4.6 `ptrace_request()`:请求一览

`kernel/ptrace.c:1162`。按功能分组:

| 组 | 请求 | 实现 |
| -- | ---- | ---- |
| 内存 | `PEEKTEXT`/`PEEKDATA`/`POKETEXT`/`POKEDATA` | `generic_ptrace_peekdata/pokedata` → `ptrace_access_vm` |
| 信号 | `GETSIGINFO`/`SETSIGINFO`/`PEEKSIGINFO`/`GETSIGMASK`/`SETSIGMASK` | `:703`/`:719`/`:735`/`:1206`;`SETSIGMASK` 对 `PF_USER_WORKER` 返回 `-EPERM` |
| 控制 | `CONT`/`SYSCALL`/`SINGLESTEP`/`SINGLEBLOCK`/`SYSEMU*`/`KILL` | `ptrace_resume()`(`:849`);`KILL` 直接 `send_sig_info(SIGKILL, …, child)`,不走 resume |
| SEIZE | `SETOPTIONS`/`GETEVENTMSG`/`INTERRUPT`/`LISTEN` | `ptrace_setoptions()`(`:685`)、`:1186`、`:1263`、`:1290` |
| 寄存器 | `GETREGSET`/`SETREGSET` | `ptrace_regset()`(`:914`)按 `NT_*` 找 `user_regset` |
| 信息 | `GET_SYSCALL_INFO`/`SET_SYSCALL_INFO`、`SECCOMP_GET_FILTER`/`SECCOMP_GET_METADATA`、`GET_RSEQ_CONFIGURATION` | `:1381`/`:1385`、`:1390`/`:1394`、`:1399` |
| 结束 | `DETACH` | `ptrace_detach()`(`:589`) |

架构相关请求(`PTRACE_GETREGS`、`PTRACE_PEEKUSR`、调试寄存器等)不在这里,由 `arch_ptrace()` 处理;x86 的 `arch_ptrace()`(`arch/x86/kernel/ptrace.c:730`)先处理 `PTRACE_PEEKUSR`/`POKEUSR`/调试寄存器,再 `ptrace_request()` 兜底。

### 4.7 seccomp 与 ptrace 的接缝

`kernel/seccomp.c:1295`:`SECCOMP_RET_TRACE` 时,

- 没有 tracer 或没开 `PTRACE_O_TRACESECCOMP` → 直接把系统调用号改成 `-ENOSYS` 跳过;
- 否则 `ptrace_event(PTRACE_EVENT_SECCOMP, data)`,`data` 是 BPF 程序写入的 `SECCOMP_RET_DATA`;tracer 可以改寄存器、改系统调用号,甚至用 `PTRACE_POKEUSER` 把返回值改成 `-EPERM`;
- 回来后若 `fatal_signal_pending()` 或系统调用号被改成负数,`goto skip`。

这就是 `SECCOMP_RET_TRACE` 模式:过滤器只负责"标记",真正的策略由 tracer 决定。详见 `Documentation/userspace-api/seccomp_filter.rst`。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_HAVE_ARCH_TRACEHOOK` | 架构提供 `ptrace_report_syscall` 所需的寄存器访问 | `include/linux/ptrace.h:408`、`ptrace_regset()` 的编译 |
| `CONFIG_COMPAT` | 32 位进程被 64 位 tracer 调试 | `compat_ptrace_request()`(`kernel/ptrace.c:1480`)、`COMPAT_SYSCALL_DEFINE4(ptrace)`(`:1558`) |
| `CONFIG_SECCOMP` | `SECCOMP_RET_TRACE`、`PTRACE_EVENT_SECCOMP`、`PTRACE_SECCOMP_GET_FILTER` | `kernel/seccomp.c` |
| `CONFIG_SECURITY_YAMA` | `/proc/sys/kernel/yama/ptrace_scope` 限制非祖先进程的 attach | `security/yama/yama_lsm.c` 的 `yama_ptrace_access_check` |
| `CONFIG_CHECKPOINT_RESTORE` | `PTRACE_PEEKSIGINFO` 等所需的 `siginfo` 队列 | `ptrace_peek_siginfo()` |
| `kernel.yama.ptrace_scope` | 0 仅同用户;1 需祖先关系;2 仅 `CAP_SYS_PTRACE`;3 禁止 attach | `__ptrace_may_access()` 末尾的 LSM 钩子 |

## 6. 与其他模块的交互

- **信号**:`ptrace_stop()`/`ptrace_signal()`/`do_jobctl_trap()` 都在 `kernel/signal.c` 里;`get_signal()` 在出队后先问 tracer,见 [58-signal.md](./58-signal.md) §3.3、§4.3。
- **进程生命周期**:`exit_notify()`/`forget_original_parent()` 处理 tracer 先死的情况,`release_task()` 调 `ptrace_release_task()`,见 [04-process.md](./04-process.md) §4.7;`PTRACE_EVENT_EXIT` 在 `do_exit()` 里发出(`kernel/exit.c:923`)。
- **凭据与权限**:`__ptrace_may_access()` 读 `task->cred`,attach 时快照 `ptracer_cred`,exec 时的 `LSM_UNSAFE_PTRACE` 降权逻辑在 `cap_bprm_creds_from_file()`,见 [61-cred.md](./61-cred.md)。
- **命名空间**:`ptrace_event_pid()` 把子进程 PID 换算到 tracer 所在的 pid namespace;`setns()` 的 pidfd 路径用 `ptrace_may_access()` 做权限检查,见 [59-namespace.md](./59-namespace.md)。
- **系统调用入口**:`PTRACE_SYSCALL` 靠 `SYSCALL_WORK_SYSCALL_TRACE` 在 `syscall_trace_enter()`/`exit()` 里触发 `ptrace_report_syscall()`,见 [../syscall/10-syscall.md](../syscall/10-syscall.md)。
- **调度器**:`ptrace_check_attach()` 的 `wait_task_inactive()`、`wake_up_state(__TASK_TRACED)`,见 [05-sched.md](./05-sched.md) §3.3。
- **task_struct**:`ptrace`/`ptraced`/`parent`/`ptracer_cred`/`exit_code`/`last_siginfo` 字段,见 [06-task-struct.md](./06-task-struct.md) §4.4、§4.6。

## 7. 参考资料

- `include/uapi/linux/ptrace.h` —— 全部 `PTRACE_*` 请求、`PTRACE_O_*`、`PTRACE_EVENT_*` 的定义
- `include/linux/ptrace.h` —— `PT_*` 标志、`ptrace_event()`/`ptrace_init_task()` 的注释
- `include/linux/sched/jobctl.h` —— `JOBCTL_TRACED`/`TRAPPING`/`TRAP_*`/`LISTENING` 的定义
- `Documentation/userspace-api/seccomp_filter.rst` —— `SECCOMP_RET_TRACE` 与 ptrace 的配合
- `Documentation/arch/powerpc/ptrace.rst` —— 一个架构相关 ptrace 寄存器布局的例子
- 相关文档:
  - [58-signal.md](./58-signal.md) —— `ptrace_stop()` 所在的信号投递路径
  - [61-cred.md](./61-cred.md) —— `__ptrace_may_access()` 的凭据检查与 exec 降权
  - [04-process.md](./04-process.md) —— fork/exit 时的 ptrace 钩子
