# 58 信号:产生、排队与投递

> **对应源码**:`kernel/signal.c`、`include/linux/sched/signal.h`、`include/linux/signal_types.h`、`include/linux/sched/jobctl.h`、`kernel/exit.c`、`kernel/entry/common.c`、`arch/x86/kernel/signal.c`、`fs/proc/array.c`
> **内核版本**:v7.3.9

## 1. 概述

信号(signal)是内核向任务投递异步事件的统一机制:键盘中断、定时器到期、缺页异常、`kill(2)`、子进程退出,最后都归一为"往目标任务的 pending 集合里加一位"。它真正要解决的问题不是"怎么通知",而是"**什么时候处理**"——内核不会在任意位置打断用户代码去跑 handler,而是等任务**返回用户态之前**统一检查一次。

理解信号子系统需要分清三层状态:

| 层 | 归属 | 存放内容 |
| -- | ---- | -------- |
| 线程组 | `struct signal_struct` | 共享 pending 队列、组退出标志、job control 状态 |
| 处理函数表 | `struct sighand_struct` | `action[_NSIG]`,被 `CLONE_SIGHAND` 的线程共享 |
| 线程 | `task_struct` | `blocked` 掩码、线程私有 pending 队列、备用信号栈 |

发送方在目标 `sighand->siglock` 保护下完成排队并挑一个线程唤醒;被唤醒的线程在 `get_signal()` 里决定"忽略、跑 handler、停止还是死亡",最后由架构层把 handler 入口写进用户栈。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct signal_struct` | 线程组共享的信号状态:`shared_pending`、`flags`、`group_exit_code`、`curr_target`、`wait_chldexit` | `include/linux/sched/signal.h:95` |
| `struct sighand_struct` | `siglock` + `action[_NSIG]` | `include/linux/sched/signal.h:22` |
| `struct k_sigaction` | `sa_handler`/`sa_flags`/`sa_mask`/`sa_restorer` | `include/linux/signal_types.h` |
| `struct sigpending` | `signal` 位图 + `list` 链表(`sigqueue`) | `include/linux/signal_types.h:32` |
| `struct sigqueue` | 一条 `kernel_siginfo` 及其 `ucounts` 记账 | `include/linux/signal_types.h:22` |
| `sigset_t` | x86 上就是 `unsigned long`,`_NSIG = 64` | `arch/x86/include/uapi/asm/signal.h`、`include/uapi/asm-generic/signal.h:7` |
| `task_struct::blocked` / `real_blocked` / `saved_sigmask` | 当前屏蔽集 / sigsuspend 时的屏蔽集 / 待恢复的屏蔽集 | `include/linux/sched.h` |
| `task_struct::pending` | 线程私有的 `struct sigpending` | `include/linux/sched.h` |
| `JOBCTL_*` | job control 与 ptrace 的状态位 | `include/linux/sched/jobctl.h` |
| `SIGNAL_GROUP_EXIT` / `SIGNAL_STOP_STOPPED` / `SIGNAL_UNKILLABLE` | `signal_struct::flags` 的取值 | `include/linux/sched/signal.h:262-272` |
| `TIF_SIGPENDING` | "有待处理信号"的线程标志 | `arch/x86/include/asm/thread_info.h` |

### 2.1 两套 pending 队列

信号排队时先看目标类型(`enum pid_type`):

| 发送目标 | 排队位置 | 典型调用 |
| -------- | -------- | -------- |
| `PIDTYPE_PID`(某一线程) | `t->pending` | `tgkill()`、`tkill()`、同步异常 |
| `PIDTYPE_TGID` / `PIDTYPE_MAX`(整个线程组) | `t->signal->shared_pending` | `kill()`、`group_send_sig_info()` |

`__send_signal_locked()` 里只有一行(`kernel/signal.c:1063`):

```c
	pending = (type != PIDTYPE_PID) ? &t->signal->shared_pending : &t->pending;
```

线程私有的信号只有该线程自己能取;共享队列则由任意一个"愿意接收"的线程取走,见 §3.2。

### 2.2 位图与链表分工

`struct sigpending` 同时保存位图和链表:

```c
struct sigpending {
	struct list_head list;	/* sigqueue 链表,保存 siginfo */
	sigset_t signal;	/* 位图:哪些信号待处理 */
};
```

- **位图回答"有没有"**,取信号时用 `next_signal()` 找到编号最小的未屏蔽位(`kernel/signal.c:185`);
- **链表回答"是谁发的、为什么发"**,每条 `sigqueue` 带一份 `kernel_siginfo`;
- **非实时信号只保留一条**:`legacy_queue()` 判断 `sig < SIGRTMIN && sigismember(&pending->signal, sig)`,已 pending 就不再分配 `sigqueue`(`kernel/signal.c:1043`);
- **实时信号(`SIGRTMIN`–`SIGRTMAX`)逐条排队**,受 `RLIMIT_SIGPENDING` 限制,超限时 `sigqueue_alloc()` 返回 NULL,`kill()` 仍保证投递一位但丢失 siginfo,`sigqueue()` 则返回 `-EAGAIN`。

### 2.3 不可捕获、不可忽略的信号

`include/linux/signal.h:445-448` 用掩码把信号分成几类:

| 宏 | 含义 | 成员 |
| -- | ---- | ---- |
| `sig_kernel_only()` | 不能被捕获、阻塞或忽略 | `SIGKILL`、`SIGSTOP` |
| `sig_kernel_coredump()` | 默认动作是终止并 core dump | `SIGQUIT`、`SIGILL`、`SIGABRT`、`SIGSEGV` 等 |
| `sig_kernel_ignore()` | 默认动作是忽略 | `SIGCHLD`、`SIGURG`、`SIGWINCH` 等 |
| `sig_kernel_stop()` | 默认动作是 job control 停止 | `SIGSTOP`、`SIGTSTP`、`SIGTTIN`、`SIGTTOU` |

`sigset_t` 的 `SIGKILL`/`SIGSTOP` 位永远被强制清零:`rt_sigprocmask()`(`kernel/signal.c:3394`)在把用户掩码拷进来之后立刻 `sigdelsetmask(&new_set, sigmask(SIGKILL)|sigmask(SIGSTOP))`。

## 3. 核心流程

### 3.1 发送:`kill(2)` 到队列

```text
kill(2) / tgkill(2) / tkill(2)        kernel/signal.c:4034 / :4248 / :4264
  └─ kill_something_info() / kill_pid_info()      :1617 / :1516
       └─ group_send_sig_info()                   :1454
            └─ send_signal_locked()               :1208   决定 force、改写 si_uid/si_pid
                 └─ __send_signal_locked()        :1063   持 sighand->siglock
                      ├─ prepare_signal()         :878    组退出/停止/继续的预处理
                      ├─ legacy_queue()                   非实时信号去重
                      ├─ sigqueue_alloc()         :428    实时信号排队 + RLIMIT 记账
                      ├─ sigaddset(&pending->signal, sig)
                      ├─ signalfd_notify()               唤醒 signalfd 读者
                      └─ complete_signal()        :970    挑线程唤醒;致命信号拉全组
```

`send_signal_locked()` 还做两件与命名空间有关的事:

- **`force` 的判定**:`SEND_SIG_PRIV`(内核产生)或发送者位于目标 pid namespace 的**祖先**时 `force = true`,使得即使目标是 namespace init(`SIGNAL_UNKILLABLE`)也必须收到 `SIGKILL`/`SIGSTOP`;
- **`si_uid`/`si_pid` 的换算**:跨 user namespace 发送时用 `from_kuid_munged()` 把 uid 换到目标 ns;从祖先 pid ns 发来时把 `si_pid` 置 0(对方看不到发送者的 pid)。

### 3.2 `complete_signal()`:挑谁来收

```mermaid
flowchart TD
    A["complete_signal(sig, p, type)"] --> B{"wants_signal(sig, p)?"}
    B -->|是| T["t = p(建议线程)"]
    B -->|否| C{"type == PIDTYPE_PID<br/>或线程组只有 1 个线程?"}
    C -->|是| R["不唤醒:它下次运行时<br/>自己会取到"]
    C -->|否| D["从 signal->curr_target<br/>环形遍历 thread_head"]
    D --> E{"找到 wants_signal 的线程?"}
    E -->|否| R
    E -->|是| F["signal->curr_target = t"]
    T --> G{"sig_fatal 且<br/>(sig==SIGKILL 或 !p->ptrace)?"}
    F --> G
    G -->|是| H["flags |= SIGNAL_GROUP_EXIT<br/>给每个线程塞 SIGKILL 并唤醒"]
    G -->|否| I["signal_wake_up(t, sig==SIGKILL)"]
```

`wants_signal()`(`kernel/signal.c:953`)的条件很直观:没屏蔽、没在退出、`SIGKILL` 总是愿意、没处于 stopped/traced、且(正在运行或没有其它待处理信号)。

**致命信号不走"唤醒某一个线程"的慢路径**:一旦判定致命且不是 core dump,直接设置 `SIGNAL_GROUP_EXIT`,给组内每个线程塞 `SIGKILL` 并 `signal_wake_up(t, 1)`,让所有线程尽快退出,避免某个线程在别的线程已决定死亡后还继续跑。

### 3.3 投递:返回用户态前的那一次检查

```text
中断/异常/系统调用返回用户态
  └─ exit_to_user_mode_loop()                 kernel/entry/common.c:64
       └─ ti_work & (TIF_SIGPENDING | TIF_NOTIFY_SIGNAL)
            └─ arch_do_signal_or_restart()    arch/x86/kernel/signal.c:333
                 ├─ get_signal(&ksig)         kernel/signal.c:2878
                 │    ├─ 组已标记退出 → signr = SIGKILL,跳到 fatal
                 │    ├─ JOBCTL_STOP_PENDING → do_signal_stop()     :2629
                 │    ├─ JOBCTL_TRAP_MASK     → do_jobctl_trap()    :2747
                 │    ├─ dequeue_signal()     先私有队列,再共享队列  :624
                 │    ├─ current->ptrace      → ptrace_signal()      :2810
                 │    └─ SIG_IGN / SIG_DFL / 停止 / 致命
                 └─ handle_signal(&ksig, regs)                      arch/x86/kernel/signal.c:255
                      ├─ 处理系统调用重启(-ERESTART*)
                      ├─ setup_rt_frame()   写用户栈上的 sigframe/rt_sigframe
                      └─ signal_setup_done() → signal_delivered():更新 blocked
```

注意 `get_signal()` 返回 **true 表示有 handler 要跑**,返回 **false 表示没有 handler**(信号被忽略、或只是引起了系统调用重启)。两条路都叫"投递完成"。

### 3.4 job control:组停止是如何收敛的

`SIGSTOP`/`SIGTSTP` 的语义是"整个线程组一起停",但信号只投递给一个线程。`do_signal_stop()`(`kernel/signal.c:2629`)用计数器把它扩展到全组:

1. 第一个收到停止信号的线程发现 `JOBCTL_STOP_PENDING` 未设置,设置 `signal->group_stop_count = 0`,给自己和其它未停止的线程置 `JOBCTL_STOP_PENDING|JOBCTL_STOP_CONSUME`,并逐个 `signal_wake_up()`(ptrace 下的线程改为 `ptrace_trap_notify()`);
2. 每个被唤醒的线程进入 `do_signal_stop()`,调用 `task_participate_group_stop()`(`kernel/signal.c:343`)给 `group_stop_count` 减一;减到 0 的那个线程负责 `CLD_STOPPED` 通知父进程;
3. 线程 `set_special_state(TASK_STOPPED)` 后 `schedule()`,直到 `SIGCONT` 或 `SIGKILL`。

`SIGCONT` 的处理在发送侧 `prepare_signal()`(`kernel/signal.c:878`):清掉所有队列中的停止信号、清 `JOBCTL_STOP_PENDING`、唤醒 `__TASK_STOPPED` 的线程,并把 `SIGNAL_CLD_CONTINUED` 记到 `flags` 里,由下一个进入 `get_signal()` 的线程通知父进程。**被 ptrace 的任务不做真正的组停止**,而是设置 `JOBCTL_TRAP_STOP`,交给 `do_jobctl_trap()` 走 `PTRACE_EVENT_STOP`。

### 3.5 信号相关状态机

```mermaid
stateDiagram-v2
    [*] --> TASK_RUNNING
    TASK_RUNNING --> TASK_INTERRUPTIBLE: 等待可中断事件
    TASK_INTERRUPTIBLE --> TASK_RUNNING: signal_wake_up_state(TASK_INTERRUPTIBLE)
    TASK_RUNNING --> __TASK_STOPPED: do_signal_stop
    __TASK_STOPPED --> TASK_RUNNING: prepare_signal(SIGCONT)
    TASK_RUNNING --> __TASK_TRACED: ptrace_stop
    __TASK_TRACED --> TASK_RUNNING: PTRACE_CONT / DETACH
    TASK_RUNNING --> EXIT_ZOMBIE: get_signal fatal → do_group_exit
    __TASK_STOPPED --> EXIT_ZOMBIE: SIGKILL(TASK_WAKEKILL)
    __TASK_TRACED --> EXIT_ZOMBIE: SIGKILL(TASK_WAKEKILL | __TASK_TRACED)
```

`signal_wake_up(t, fatal)`(`include/linux/sched/signal.h:467`)的关键:致命信号额外带上 `TASK_WAKEKILL | __TASK_TRACED`,所以**正在停止/被跟踪的任务也能被 `SIGKILL` 叫醒**;非致命信号只带 `TASK_INTERRUPTIBLE`,不会打断 `TASK_UNINTERRUPTIBLE`。

## 4. 关键代码走读

### 4.1 `__send_signal_locked()`:排队的全部细节

`kernel/signal.c:1063`

```c
	result = TRACE_SIGNAL_IGNORED;
	if (!task_can_queue_signal(t, type))	/* PF_EXITING 时不收 PIDTYPE_PID 信号 */
		goto ret;
	if (!prepare_signal(sig, t, force))
		goto ret;

	pending = (type != PIDTYPE_PID) ? &t->signal->shared_pending : &t->pending;
	/* 非实时信号已有 pending:不再分配 sigqueue */
	result = TRACE_SIGNAL_ALREADY_PENDING;
	if (legacy_queue(pending, sig))
		goto ret;

	result = TRACE_SIGNAL_DELIVERED;
	/* SIGKILL 与内核线程不需要 siginfo */
	if ((sig == SIGKILL) || (t->flags & PF_KTHREAD))
		goto out_set;

	/* 非实时信号只有在 si_code >= 0(来自用户)时才允许超限排队 */
	if (sig < SIGRTMIN)
		override_rlimit = (is_si_special(info) || info->si_code >= 0);
	else
		override_rlimit = 0;

	q = sigqueue_alloc(sig, t, GFP_ATOMIC, override_rlimit);
	if (q) {
		list_add_tail(&q->list, &pending->list);
		/* SEND_SIG_NOINFO / SEND_SIG_PRIV / 用户 siginfo 三种填充方式 */
		/* ... */
	} else if (!is_si_special(info) &&
		   sig >= SIGRTMIN && info->si_code != SI_USER) {
		result = TRACE_SIGNAL_OVERFLOW_FAIL;
		ret = -EAGAIN;
		goto ret;
	} else {
		result = TRACE_SIGNAL_LOSE_INFO;
	}
out_set:
	signalfd_notify(t, sig);
	sigaddset(&pending->signal, sig);
	/* ... fork 期间的 multiprocess_signals 延迟 ... */
	complete_signal(sig, t, type);
```

三个要点:

- **先 `prepare_signal()` 再排队**:目标组正在退出时丢弃信号;`SIGCONT`/停止信号在这里互相清场;
- **位图是最后才置位的**(`sigaddset`),保证链表内容对读者可见;
- **`PF_EXITING` 的任务不接收 `PIDTYPE_PID` 信号**,否则 `sigqueue` 会泄漏——它的 `exit_signals()` 已经清空过私有队列。

### 4.2 `dequeue_signal()`:先私有、再共享

`kernel/signal.c:624`

```c
	int signr;

again:
	*type = PIDTYPE_PID;
	timer_sigq = NULL;
	signr = __dequeue_signal(&tsk->pending, mask, info, &timer_sigq);
	if (!signr) {
		*type = PIDTYPE_TGID;
		signr = __dequeue_signal(&tsk->signal->shared_pending,
					 mask, info, &timer_sigq);
		if (unlikely(signr == SIGALRM))
			posixtimer_rearm_itimer(tsk);
	}

	recalc_sigpending();
	if (!signr)
		return 0;

	if (unlikely(sig_kernel_stop(signr)))
		current->jobctl |= JOBCTL_STOP_DEQUEUED;
	/* ... */
```

- `__dequeue_signal()` = `next_signal()`(位图里找最小编号的未屏蔽信号)+ `collect_signal()`(`kernel/signal.c:559`,从链表摘下对应的 `sigqueue`;没有就填一份 `SI_USER` 的假 siginfo);
- 每次出队后 `recalc_sigpending()`:若私有+共享队列里再无未屏蔽信号,清 `TIF_SIGPENDING`,避免返回用户态时做无用功;
- `JOBCTL_STOP_DEQUEUED` 是给 `do_signal_stop()` 看的:停止信号已从位图摘掉,但必须仍能被 `SIGCONT` 取消。

### 4.3 `get_signal()`:一次处理一个信号

`kernel/signal.c:2878`。主循环骨架(略去冻结、uprobe 等分支):

```c
	for (;;) {
		struct k_sigaction *ka;
		enum pid_type type;

		/* Has this task already been marked for death? */
		if ((signal->flags & SIGNAL_GROUP_EXIT) || signal->group_exec_task) {
			signr = SIGKILL;
			sigdelset(&current->pending.signal, SIGKILL);
			recalc_sigpending();
			goto fatal;
		}

		if (unlikely(current->jobctl & JOBCTL_STOP_PENDING) && do_signal_stop(0))
			goto relock;

		if (unlikely(current->jobctl & (JOBCTL_TRAP_MASK | JOBCTL_TRAP_FREEZE))) {
			/* do_jobctl_trap() / do_freezer_trap() */
			goto relock;
		}

		type = PIDTYPE_PID;
		signr = dequeue_synchronous_signal(&ksig->info);
		if (!signr)
			signr = dequeue_signal(&current->blocked, &ksig->info, &type);
		if (!signr)
			break; /* will return 0 */

		if (unlikely(current->ptrace) && (signr != SIGKILL) &&
		    !(sighand->action[signr - 1].sa.sa_flags & SA_IMMUTABLE)) {
			signr = ptrace_signal(signr, &ksig->info, type);
			if (!signr)
				continue;
		}

		ka = &sighand->action[signr-1];
		trace_signal_deliver(signr, &ksig->info, ka);

		if (ka->sa.sa_handler == SIG_IGN) /* Do nothing.  */
			continue;
		if (ka->sa.sa_handler != SIG_DFL) {
			/* Run the handler.  */
			ksig->ka = *ka;
			if (ka->sa.sa_flags & SA_ONESHOT)
				ka->sa.sa_handler = SIG_DFL;
			break; /* will return non-zero "signr" value */
		}
		/* 默认动作:忽略 / 组停止 / 致命 */
		/* ... */
	fatal:
		spin_unlock_irq(&sighand->siglock);
		/* ... coredump ... */
		do_group_exit(signr);
		/* NOTREACHED */
	}
	spin_unlock_irq(&sighand->siglock);
	ksig->sig = signr;
```

几个容易忽略的细节:

- **`dequeue_synchronous_signal()` 先于普通队列**(`kernel/signal.c:674`):`SIGSEGV`/`SIGFPE`/`SIGILL`/`SIGBUS`/`SIGTRAP` 这些由指令产生的信号必须排在其它信号之前,否则 handler 看到的 `si_addr` 对不上真正的出错指令;
- **`SIGNAL_UNKILLABLE` 只挡"可以不理"的信号**:init(以及 user namespace 的 init)对 `sig_kernel_only()` 以外的致命信号直接 `continue`,但来自祖先 namespace 或内核的 `SIGKILL` 因为 `force = true` 仍会致命;
- **`PF_USER_WORKER`(io_uring 工作线程)拿到致命信号后直接返回**,由它自己 `do_exit()`,见 `get_signal()` 末尾的 `goto out`。

### 4.4 `arch_do_signal_or_restart()`:handler 与系统调用重启

`arch/x86/kernel/signal.c:333`。`get_signal()` 返回 false 时,如果是从系统调用返回且返回值是 `-ERESTART*`,就改写 `regs->ax` 和 `regs->ip`,让下一次进入内核重新执行:

| 返回值 | 无 handler 时 | 有 handler 时 |
| ------ | ------------- | ------------- |
| `-ERESTARTSYS` | 重新执行系统调用 | `SA_RESTART` 置位才重执行,否则返回 `-EINTR` |
| `-ERESTARTNOINTR` | 重新执行 | 重新执行 |
| `-ERESTARTNOHAND` | 重新执行 | 返回 `-EINTR` |
| `-ERESTART_RESTARTBLOCK` | 改调 `restart_syscall`(可变超时) | 返回 `-EINTR` |

`handle_signal()`(`arch/x86/kernel/signal.c:255`)随后:

1. `setup_rt_frame()`:按 `is_ia32_frame()`/`is_x32_frame()`/64 位三种 ABI 在用户栈上写 `rt_sigframe`(含 `ucontext`、`siginfo`),把返回地址指向 `sa_restorer`;
2. 清 `DF`/`RF`/`TF` 标志,`fpu__clear_user_states()`;
3. `signal_setup_done()` → `signal_delivered()`(`kernel/signal.c:3137`):把 `sa_mask` 和信号本身(除非 `SA_NODEFER`)并入 `blocked`,`SS_AUTODISARM` 时 `sas_ss_reset()`。**屏蔽集的更新放在这里而不是 `get_signal()` 里**,因为 handler 可能还没建立成功(栈溢出 → `force_sigsegv()`)。

### 4.5 `set_current_blocked()`:改掩码为什么要拿锁

`kernel/signal.c:3281`

```c
void set_current_blocked(sigset_t *newset)
{
	sigdelsetmask(newset, sigmask(SIGKILL) | sigmask(SIGSTOP));
	__set_current_blocked(newset);
}

void __set_current_blocked(const sigset_t *newset)
{
	struct task_struct *tsk = current;

	if (sigequalsets(&tsk->blocked, newset))
		return;

	spin_lock_irq(&tsk->sighand->siglock);
	__set_task_blocked(tsk, newset);
	spin_unlock_irq(&tsk->sighand->siglock);
```

`__set_task_blocked()`(`kernel/signal.c:3262`)在**新增屏蔽**时会调用 `retarget_shared_pending()`:把共享队列里现在被挡住的信号转给其它没屏蔽的线程。不加锁地直接改 `tsk->blocked`,就可能让一个共享信号"永远没人取"。

### 4.6 `do_sigaction()`:注册 handler 的副作用

`kernel/signal.c:4377`。除了拷贝 `struct k_sigaction`,它实现了 POSIX 3.3.1.3:

```c
		if (sig_handler_ignored(sig_handler(p, sig), sig)) {
			sigemptyset(&mask);
			sigaddset(&mask, sig);
			flush_sigqueue_mask(p, &mask, &p->signal->shared_pending);
			for_each_thread(p, t)
				flush_sigqueue_mask(p, &mask, &t->pending);
		} else if (was_ignored) {
			posixtimer_sig_unignore(p, sig);
		}
```

- 把 handler 设为 `SIG_IGN`(或设为 `SIG_DFL` 且默认忽略)时,**丢弃所有已 pending 的该信号**,包括共享队列和每个线程的私有队列;
- 反过来,从 `SIG_IGN` 改回有效 handler 时,要 `posixtimer_sig_unignore()`,否则被忽略的 POSIX 定时器信号永远不会再投递;
- `SA_IMMUTABLE` 是内核内部标志(容器 runtime 用来锁定 handler),用户态不可设置,`do_sigaction()` 对带此标志的动作返回 `-EINVAL`。

### 4.7 强制信号:`force_sig_info()` 与 `do_group_exit()`

`force_sig_info_to_task()`(`kernel/signal.c:1330`)用于内核自己产生的同步信号(缺页 → `SIGSEGV`、非法指令 → `SIGILL`):

- 把 handler 改为 `SIG_DFL`、从 `blocked` 和 `real_blocked` 里清掉该信号——内核不允许用户把 `SIGSEGV` 屏蔽掉后继续跑;
- 若 handler 是 `SIG_IGN` 且没有 ptrace,同时清 `SIGNAL_UNKILLABLE`;
- 调用 `send_signal_locked(..., PIDTYPE_PID)`,再确保 `signal_wake_up(t, 0)`。

真正让整个线程组消失的是 `do_group_exit()`(`kernel/exit.c:1105`):

```c
	if (sig->flags & SIGNAL_GROUP_EXIT)
		exit_code = sig->group_exit_code;
	/* ... */
	else {
		spin_lock_irq(&sighand->siglock);
		if (sig->flags & SIGNAL_GROUP_EXIT)
			exit_code = sig->group_exit_code;
		else {
			sig->group_exit_code = exit_code;
			sig->flags = SIGNAL_GROUP_EXIT;
			zap_other_threads(current);
		}
		spin_unlock_irq(&sighand->siglock);
	}
	do_exit(exit_code);
```

`SIGNAL_GROUP_EXIT` 只会被设置一次:先到的线程决定退出码,后到的线程读同一个值。`zap_other_threads()`(`kernel/signal.c:1373`)给其它线程塞 `SIGKILL` 并唤醒,然后各自走 `do_exit()`。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_POSIX_TIMERS` | POSIX.1b 定时器与 `ITIMER_*` | `signal_struct` 里的 `posix_timers`、`it[2]`;`dequeue_signal()` 里的 `posixtimer_rearm_itimer()` |
| `CONFIG_COMPAT` | 32 位兼容的 `rt_sigprocmask`/`rt_sigaction`/`sigaltstack` | `COMPAT_SYSCALL_DEFINE*` 变体,`sigaction_compat_abi()` |
| `CONFIG_USER_NS` / `CONFIG_PID_NS` | 跨 namespace 发送信号时的 `si_uid`/`si_pid` 换算与 `force` 判定 | `send_signal_locked()` |
| `CONFIG_SIGNALFD` | `signalfd()` 读取信号 | `signalfd_notify()` |
| `CONFIG_CHECKPOINT_RESTORE` | `siginfo` 的 `si_pid` 等字段供 checkpoint 使用 | `has_si_pid_and_uid()` |
| `RLIMIT_SIGPENDING` | 每用户实时信号排队上限 | `sig_get_ucounts()`、`sigqueue_alloc()` |
| `print-fatal-signals` 启动参数 | 打印未被捕获的致命信号 | `print_fatal_signals`(`kernel/signal.c:70`)、`setup_print_fatal_signals()`(`kernel/signal.c:1289`) |
| `/proc/<pid>/status` 的 `SigQ`/`SigBlk`/`SigIgn`/`SigCgt` | 观察信号状态 | `fs/proc/array.c:291-299` |

`/proc/<pid>/status` 的四行是排查信号问题最直接的入口:`SigQ` 是当前排队数/上限,`SigBlk` 是 `blocked`,`SigIgn`/`SigCgt` 是 handler 为 `SIG_IGN`/非 `SIG_DFL` 的信号集合。

## 6. 与其他模块的交互

- **进程生命周期**:`exit_signals()` 设 `PF_EXITING` 并把私有队列转给其它线程;`do_exit()` 的第一步就是检查致命信号。见 [04-process.md](./04-process.md)。
- **调度器**:`signal_wake_up_state()` 调 `wake_up_state(t, state | TASK_INTERRUPTIBLE)`,不成功的再 `kick_process()` 发 IPI;`TASK_WAKEKILL` 的匹配规则见 [05-sched.md](./05-sched.md) §3.3。
- **ptrace**:`get_signal()` 里 `current->ptrace` 非零时先走 `ptrace_signal()` → `ptrace_stop()`,让 tracer 有机会改信号或 siginfo;组停止在被跟踪时变成 `PTRACE_EVENT_STOP`。见 [60-ptrace.md](./60-ptrace.md)。
- **命名空间**:pid namespace 的 init 是 `SIGNAL_UNKILLABLE`,只有来自祖先 ns 或内核的 `SIGKILL`/`SIGSTOP` 能生效;user namespace 决定 `si_uid` 的呈现。见 [59-namespace.md](./59-namespace.md)。
- **等待队列**:子进程退出通知父进程靠 `signal->wait_chldexit`(`do_wait()` 在上面睡眠),属于 [../sync/49-wait-queue.md](../sync/49-wait-queue.md) 讲的 `wait_queue_head`。
- **内存管理**:缺页异常返回 `VM_FAULT_SIGBUS`/`SIGSEGV` 时,`mm/memory.c` 调 `force_sig_fault()` 产生同步信号,见 [../memory/34-mm-page-fault.md](../memory/34-mm-page-fault.md)。
- **系统调用入口**:`exit_to_user_mode_loop()` 是信号检查点,见 [../syscall/09-user-kernel.md](../syscall/09-user-kernel.md)。

## 7. 参考资料

- `include/linux/sched/signal.h` —— `signal_struct`/`sighand_struct`/`SIGNAL_*` 标志与 `signal_wake_up()` 的注释
- `include/linux/signal_types.h` —— `sigqueue`/`sigpending`/`k_sigaction`
- `include/linux/sched/jobctl.h` —— `JOBCTL_*` 位的定义与含义
- `include/uapi/asm-generic/signal.h` —— `_NSIG`、`_NSIG_BPW`、`_NSIG_WORDS` 的定义
- `include/uapi/asm-generic/signal-defs.h` —— `SA_*` 标志(含内核内部的 `SA_IMMUTABLE`)
- 相关文档:
  - [04-process.md](./04-process.md) —— `exit_signals()`/`do_wait()` 所在的生命周期
  - [60-ptrace.md](./60-ptrace.md) —— `ptrace_stop()` 与信号投递的交叉点
  - [59-namespace.md](./59-namespace.md) —— `SIGNAL_UNKILLABLE` 与 namespace init
