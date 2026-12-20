# 04 进程管理与生命周期

> **对应源码**:`include/linux/sched.h`、`kernel/fork.c`、`kernel/exit.c`、`kernel/pid.c`、`init/init_task.c`、`fs/exec.c`、`kernel/sched/core.c`
> **内核版本**:v7.3.9

## 1. 概述

内核用 `struct task_struct` 描述一个"执行流"。所有调度、信号、内存、文件系统的记账都挂在这个结构上,它是内核里最大、也最核心的结构体之一。

一个 task 的完整生命周期是:

```
创建(fork/clone) → 就绪(在 runqueue 上) → 运行
                                   ↑                ↓
                                   └── 等待(睡眠) ←─┘
运行 → 退出(do_exit) → 僵尸(EXIT_ZOMBIE) → 被回收(release_task)
```

三个容易混淆的点:

- **`task_struct` 既表示进程也表示线程**。内核里没有独立的"线程"概念,线程就是共享了 `CLONE_VM|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD` 的 task;
- **状态分两套位**:`__state` 描述"能不能跑",`exit_state` 描述"退到哪一步了"(`include/linux/sched.h:100-104` 的注释专门解释了为什么分开);
- **退出分三步**:`do_exit()` 清理资源、`exit_notify()` 通知父进程、`release_task()` 真正销毁。中间那一步产生的就是僵尸进程。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct task_struct` | 进程/线程的完整描述 | `include/linux/sched.h:835` |
| `task_struct::__state` | 可运行性状态,`volatile` | `include/linux/sched.h:843` |
| `task_struct::exit_state` | 退出阶段状态 | `include/linux/sched.h` |
| `task_struct::se` / `rt` / `dl` / `scx` | 各调度类的实体 | `include/linux/sched.h:891` 起 |
| `task_struct::sched_class` | 当前所属的调度类 | `include/linux/sched.h:898` |
| `task_struct::mm` | 用户空间映射,内核线程为 NULL | `include/linux/sched.h:982` |
| `task_struct::real_parent` / `parent` | 生物学父进程 / ptrace 意义上的父进程 | `include/linux/sched.h:1096`、`:1099` |
| `struct kernel_clone_args` | `clone()` 的参数封装,`fork`/`vfork`/`pthread_create` 都归一到它 | `include/linux/sched/task.h` |
| `struct pid` | PID 的内核表示,带引用计数与类型 | `include/linux/pid.h` |
| `CLONE_VM` / `CLONE_FILES` / `CLONE_SIGHAND` / `CLONE_THREAD` | 决定哪些资源共享 | `include/uapi/linux/sched.h:11-20` |
| `init_task` | 0 号进程,所有进程的祖先 | `init/init_task.c:105` |

### 2.1 两套状态位

`include/linux/sched.h:106-122`:

```c
/* Used in tsk->__state: */
#define TASK_RUNNING			0x00000000
#define TASK_INTERRUPTIBLE		0x00000001
#define TASK_UNINTERRUPTIBLE		0x00000002
#define __TASK_STOPPED			0x00000004
#define __TASK_TRACED			0x00000008
/* Used in tsk->exit_state: */
#define EXIT_DEAD			0x00000010
#define EXIT_ZOMBIE			0x00000020
#define EXIT_TRACE			(EXIT_ZOMBIE | EXIT_DEAD)
/* Used in tsk->__state again: */
#define TASK_PARKED			0x00000040
#define TASK_DEAD			0x00000080
#define TASK_WAKEKILL			0x00000100
#define TASK_WAKING			0x00000200
#define TASK_NOLOAD			0x00000400
#define TASK_NEW			0x00000800
#define TASK_RTLOCK_WAIT		0x00001000
#define TASK_FREEZABLE			0x00002000
#define TASK_FROZEN			0x00008000
```

分开的理由写在 `include/linux/sched.h:100-104` 的注释里:**两套位互不影响,改一个不会误改另一个**。

`TASK_NEW` 是个特殊状态:`sched_fork()` 把新任务标成它(`kernel/sched/core.c:4848`),保证在 `wake_up_new_task()` 之前谁也不能把它放进 runqueue。

### 2.2 `CLONE_*` 决定共享什么

| 标志 | 共享的资源 | 对应的 `copy_*` 函数 |
| ---- | ---------- | -------------------- |
| `CLONE_VM` | 地址空间 | `copy_mm()`(`kernel/fork.c:1561`) |
| `CLONE_FS` | 根目录、cwd、umask | `copy_fs()`(`kernel/fork.c:1620`) |
| `CLONE_FILES` | 文件描述符表 | `copy_files()`(`kernel/fork.c:1662`) |
| `CLONE_SIGHAND` | 信号处理函数表 | `copy_signal()`(`kernel/fork.c:1742`) |
| `CLONE_THREAD` | 线程组(隐含 `CLONE_SIGHAND`+`CLONE_VM`) | `copy_signal()` |
| `CLONE_NEWNS` 等 | 新 namespace | `copy_namespaces()` |

`copy_process()` 开头就校验这些约束(`kernel/fork.c:2028-2050`):

- `CLONE_THREAD` 必须带 `CLONE_SIGHAND`;
- `CLONE_SIGHAND` 必须带 `CLONE_VM`;
- `CLONE_NEWNS` 与 `CLONE_FS` 互斥。

## 3. 核心流程

### 3.1 状态机

```mermaid
stateDiagram-v2
    [*] --> TASK_NEW: sched_fork
    TASK_NEW --> TASK_RUNNING: wake_up_new_task
    TASK_RUNNING --> TASK_RUNNING: 被 pick_next_task 选中
    TASK_RUNNING --> TASK_INTERRUPTIBLE: 等 signal 可打断的事件
    TASK_RUNNING --> TASK_UNINTERRUPTIBLE: 等不可打断的事件
    TASK_INTERRUPTIBLE --> TASK_RUNNING: try_to_wake_up
    TASK_UNINTERRUPTIBLE --> TASK_RUNNING: try_to_wake_up
    TASK_RUNNING --> __TASK_STOPPED: SIGSTOP
    __TASK_STOPPED --> TASK_RUNNING: SIGCONT
    TASK_RUNNING --> TASK_RUNNING: do_exit 设 PF_EXITING
    TASK_RUNNING --> EXIT_ZOMBIE: exit_notify
    EXIT_ZOMBIE --> EXIT_DEAD: 父进程 wait
    EXIT_DEAD --> [*]: release_task
```

### 3.2 创建:四条入口归一

| 系统调用 | 特点 | 入口 |
| -------- | ---- | ---- |
| `fork()` | 全部资源复制 | `kernel/fork.c` 的 `SYSCALL_DEFINE0(fork)`,只设 `exit_signal = SIGCHLD` |
| `vfork()` | 共享 VM,父进程等子进程 exec/exit | 同上,加 `CLONE_VM` \| `CLONE_VFORK` |
| `clone()` / `clone3()` | 用户指定 `CLONE_*` 组合 | `kernel_clone()` |
| `kernel_thread()` | 内核线程,`fn` 是个函数指针 | `kernel/fork.c:2855` |

四条最终都调用 `kernel_clone()`(`kernel/fork.c:2752`),再由它调 `copy_process()`。

### 3.3 退出:三段式

```
do_exit()                 kernel/exit.c:906
  ├─ 设 PF_EXITING,清理 mm/files/fs/sem/shm/ns
  ├─ exit_notify()        kernel/exit.c:748   → 状态变 EXIT_ZOMBIE,给父进程发 SIGCHLD
  └─ do_task_dead()       kernel/sched/core.c:7331 → __schedule() 永不返回

父进程 wait() → wait_task_zombie() → release_task()   kernel/exit.c:248
                                              → 真正释放 task_struct
```

**僵尸进程就是"已经 `do_exit()` 完成但还没被 `release_task()` 的 task"**。它已经不占 CPU、不占内存,只占一个 PID 和一个 `task_struct`。

### 3.4 回收:`do_wait()` 的循环

`kernel/exit.c:1722`:

```c
static long do_wait(struct wait_opts *wo)
{
	int retval;

	trace_sched_process_wait(wo->wo_pid);

	init_waitqueue_func_entry(&wo->child_wait, child_wait_callback);
	wo->child_wait.private = current;
	add_wait_queue(&current->signal->wait_chldexit, &wo->child_wait);

	do {
		set_current_state(TASK_INTERRUPTIBLE | TASK_FREEZABLE);
		retval = __do_wait(wo);
		if (retval != -ERESTARTSYS)
			break;
		if (signal_pending(current))
			break;
		schedule();
	} while (1);

	__set_current_state(TASK_RUNNING);
	remove_wait_queue(&current->signal->wait_chldexit, &wo->child_wait);
	return retval;
}
```

父进程把自己挂在 `signal->wait_chldexit` 上睡眠,子进程退出时 `exit_notify()` 会 `__wake_up_parent()`(`kernel/exit.c:1629`)把它叫醒。

## 4. 关键代码走读

### 4.1 `dup_task_struct()`:task_struct 从哪来

`kernel/fork.c:900`

- 从 per-CPU 的 `task_struct_cachep` 分配(`fork_init()` 用 `kmem_cache_create_usercopy()` 创建,`kernel/fork.c:839`);
- `alloc_thread_stack_node()` 分配内核栈(可能是 vmap 的);
- `arch_dup_task_struct()` 做架构相关的复制;
- `account_kernel_stack()` 记账。

### 4.2 `copy_process()`:资源复制的顺序

`kernel/fork.c:2015` 的主体是一个长长的 `goto bad_fork_cleanup_*` 错误链,顺序很关键:

```c
__latent_entropy struct task_struct *copy_process(...)
{
	/* ... 校验 CLONE_* 组合 ... */

	p = dup_task_struct(current, node);
	/* ... 初始化各种字段 ... */

	retval = -EAGAIN;
	/* ... 检查 RLIMIT_NPROC ... */

	/* Perform scheduler related setup. Assign this task to a CPU. */
	retval = sched_fork(clone_flags, p);
	if (retval)
		goto bad_fork_cleanup_policy;

	/* ... perf / audit ... */

	/* copy all the process information */
	shm_init_task(p);
	retval = copy_semundo(clone_flags, p);
	retval = copy_files(clone_flags, p);
	retval = copy_fs(clone_flags, p);
	retval = copy_mm(clone_flags, p);
	retval = copy_namespaces(clone_flags, p);
	retval = copy_io(clone_flags, p);
	retval = copy_thread(p, args);
	/* ... */
}
```

几个观察:

- **`sched_fork()` 在资源复制之前**。它把状态设为 `TASK_NEW`、选好 `sched_class`、初始化 `sched_entity`,但此时任务还不在任何 runqueue 上;
- **`copy_thread()` 在最后**。它是架构相关的,负责设置子进程的内核栈和返回地址(`ret_from_fork`),必须在其他字段都就绪之后;
- 任何一个 `copy_*` 失败,就沿着 `bad_fork_cleanup_*` 链逐级回退,已经共享的资源要减引用计数。

### 4.3 `copy_mm()`:COW 的起点

`kernel/fork.c:1561`

```c
static int copy_mm(u64 clone_flags, struct task_struct *tsk)
{
	struct mm_struct *mm, *oldmm;
	int retval;

	tsk->min_flt = tsk->maj_flt = 0;
	tsk->nvcsw = tsk->nivcsw = 0;
	/* ... */

	if (!clone_flags & CLONE_VM) {
		mm = dup_mm(current, tsk);   /* 复制页表,COW */
		/* ... */
	} else {
		mmget(current->mm);          /* 只加引用计数 */
		mm = current->mm;
	}
	tsk->mm = mm;
	tsk->active_mm = mm;
	return 0;
}
```

- `fork()`(无 `CLONE_VM`)→ `dup_mm()`:逐页复制页表项,全部标为只读,写时缺页触发 COW;
- `pthread_create`(有 `CLONE_VM`)→ 只 `mmget()`,父子共享同一个 `mm_struct`。

这就是"fork 之后写时复制"和"线程共享地址空间"在代码层面的分界点。

### 4.4 `sched_fork()`:新任务如何进入调度器

`kernel/sched/core.c:4840`

```c
int sched_fork(u64 clone_flags, struct task_struct *p)
{
	__sched_fork(clone_flags, p);
	/*
	 * We mark the process as NEW here. This guarantees that
	 * nobody will actually run it, and a signal or other external
	 * event cannot wake it up and insert it on the runqueue either.
	 */
	p->__state = TASK_NEW;

	p->prio = current->normal_prio;

	/* ... sched_reset_on_fork 处理 ... */

	if (dl_prio(p->prio))
		return -EAGAIN;

	if (rt_prio(p->prio)) {
		p->sched_class = &rt_sched_class;
	} else if (task_should_scx(p->policy)) {
		p->sched_class = &ext_sched_class;
	} else {
		p->sched_class = &fair_sched_class;
	}

	init_entity_runnable_average(&p->se);
	/* ... */
}
```

**调度类在 fork 时就定了**。`dl_prio()` 直接拒绝 —— `SCHED_DEADLINE` 不能通过 fork 继承,因为 DL 的参数(运行时间/周期/截止时间)无法简单地复制。

### 4.5 `kernel_clone()`:从 `copy_process` 到 `wake_up_new_task`

`kernel/fork.c:2752` 的后半段:

```c
	p = copy_process(NULL, trace, NUMA_NO_NODE, args);
	if (IS_ERR(p))
		return PTR_ERR(p);

	trace_sched_process_fork(current, p);

	pid = get_task_pid(p, PIDTYPE_PID);
	nr = pid_vnr(pid);

	if (clone_flags & CLONE_VFORK) {
		p->vfork_done = &vfork;
		init_completion(&vfork);
		get_task_struct(p);
	}

	wake_up_new_task(p);

	if (unlikely(trace))
		ptrace_event_pid(trace, pid);

	if (clone_flags & CLONE_VFORK) {
		if (!wait_for_vfork_done(p, &vfork))
			ptrace_event_pid(PTRACE_EVENT_VFORK_DONE, pid);
	}
```

`wake_up_new_task()`(`kernel/sched/core.c:4978`)是子进程第一次"上线":

```c
	raw_spin_lock_irqsave(&p->pi_lock, rf.flags);
	WRITE_ONCE(p->__state, TASK_RUNNING);
	/* ... */
	__set_task_cpu(p, select_task_rq(p, task_cpu(p), &wake_flags));
	rq = __task_rq_lock(p, &rf);
	update_rq_clock(rq);
	post_init_entity_util_avg(p);

	activate_task(rq, p, ENQUEUE_NOCLOCK | ENQUEUE_INITIAL);
	trace_sched_wakeup_new(p);
	wakeup_preempt(rq, p, wake_flags);
	/* ... */
	task_rq_unlock(rq, p, &rf);
```

注意 `select_task_rq()` —— **fork 时会为子进程挑一个 CPU**,这就是 `sched_balance_*` 的 fork 平衡。

### 4.6 `do_exit()`:清理顺序与不可逆点

`kernel/exit.c:906`。顺序不是随意的,注释里也标了原因:

| 步骤 | 函数 | 说明 |
| ---- | ---- | ---- |
| 1 | `exit_signals(tsk)` | 设 `PF_EXITING`,此后信号不再投递 |
| 2 | `exit_mm()` | 最后一个用户态引用,之后 `current->mm == NULL` |
| 3 | `exit_sem()` / `exit_shm()` | System V IPC |
| 4 | `exit_files()` / `exit_fs()` | 文件描述符、根目录 |
| 5 | `exit_nsproxy_namespaces()` | 退出 namespace |
| 6 | `exit_task_work()` / `exit_thread()` | 回调与架构相关清理 |
| 7 | `exit_notify(tsk, group_dead)` | 设 `EXIT_ZOMBIE`,通知父进程 |
| 8 | `do_task_dead()` | 设 `TASK_DEAD`,`__schedule()` 永不返回 |

**不可逆点在第 7 步**:一旦 `exit_notify()` 跑过,进程的状态就对外可见了(父进程能 `wait` 到它),再没有回头路。

`do_exit()` 开头还有一条硬检查(`kernel/exit.c:939-941`):

```c
	group_dead = atomic_dec_and_test(&tsk->signal->live);
	if (group_dead) {
		if (unlikely(is_global_init(tsk)))
			panic("Attempted to kill init! exitcode=0x%08x\n",
				tsk->signal->group_exit_code ?: (int)code);
```

**杀掉 init 会 panic** —— 因为 init 是所有孤儿进程的收养者,它死了就没人回收僵尸了。

### 4.7 `release_task()`:真正的销毁

`kernel/exit.c:248`

```c
	write_lock_irq(&tasklist_lock);
	ptrace_release_task(p);
	__exit_signal(&post, p);

	zap_leader = 0;
	leader = p->group_leader;
	if (leader != p && thread_group_empty(leader)
			&& leader->exit_state == EXIT_ZOMBIE) {
		/* ... */
		zap_leader = do_notify_parent(leader, leader->exit_signal);
		if (zap_leader)
			leader->exit_state = EXIT_DEAD;
	}

	write_unlock_irq(&tasklist_lock);
	proc_flush_pid(thread_pid);
```

这里处理了一个边角情况:**线程组里最后一个非 leader 线程退出时,如果 leader 已经是僵尸,要替它通知父进程**。否则 leader 会永远停在 `EXIT_ZOMBIE`。

### 4.8 `do_wait()` 与 `wait_task_zombie()`

`kernel/exit.c:1722` 与 `kernel/exit.c:1185`。

`wait_task_zombie()` 做三件事:

1. 检查 `p->exit_state == EXIT_ZOMBIE`(否则返回 0 让调用者继续等);
2. 收集退出状态、rusage;
3. 把状态改成 `EXIT_DEAD`,并 `release_task()`。

`WNOHANG` 的语义就是在这里实现的:没有僵尸可收时立即返回 0,而不是睡在 `wait_chldexit` 上。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_VMAPPED_STACK` | 内核栈用 vmap 而非直接映射 | `alloc_thread_stack_node()` |
| `CONFIG_THREAD_INFO_IN_TASK` | `thread_info` 内嵌进 `task_struct` | `include/linux/sched.h:836-842` |
| `CONFIG_MEMCG` | task 记账到 cgroup | `copy_process()` 里的 `cgroup_fork()` |
| `CONFIG_POSIX_TIMERS` | 进程级定时器 | `do_exit()` 里的 `exit_itimers()` |
| `CONFIG_FUTEX` | futex PI 状态缓存 | `do_exit()` 末尾的清理 |
| `CONFIG_PROC_FS` | `/proc/<pid>` 的生命周期 | `release_task()` 里的 `proc_flush_pid()` |
| `CONFIG_PID_NS` | PID namespace | `kernel/pid.c` 的 `alloc_pid()` |
| `CONFIG_CHECKPOINT_RESTORE` | 支持 ptrace 的 `PTRACE_GETSIGINFO` 等 | `copy_signal()` 里的额外字段 |
| `rlimit(RLIMIT_NPROC)` | 每用户进程数上限 | `copy_process()` 开头 |
| `prctl(PR_SET_CHILD_SUBREAPER)` | 子进程收养者 | `exit_notify()` 里的 `find_new_reaper()` |

## 6. 与其他模块的交互

- **调度器**:`sched_fork()` 选调度类、`wake_up_new_task()` 入队、`do_task_dead()` 出队 —— 详见 [05-sched.md](./05-sched.md)。
- **内存管理**:`copy_mm()` → `dup_mm()` 建立 COW;`exit_mm()` 释放最后一个引用。
- **文件系统**:`copy_fs()`/`copy_files()` 决定是否共享;`execve()` 时会 `unshare_files()`(见 `fs/exec.c` 的 `begin_new_exec()`)。
- **信号**:`copy_signal()` 共享 `sighand`;`exit_notify()` 给父进程发 `SIGCHLD`;`do_wait()` 在 `wait_chldexit` 上睡眠。详见 [58-signal.md](./58-signal.md)。
- **namespace**:`copy_namespaces()` 处理 `CLONE_NEW*`;`exit_nsproxy_namespaces()` 退出。详见 [59-namespace.md](./59-namespace.md)。
- **cgroup**:`cgroup_fork()` 把新任务挂进 cgroup;`cgroup_task_exit()` 退出。
- **ptrace**:`copy_process()` 里的 `ptrace_init_task()`(`kernel/fork.c:2533`);`exit_notify()` 里的 `ptrace_release_task()`。详见 [60-ptrace.md](./60-ptrace.md)。
- **凭据**:`copy_creds()` 在 `copy_process()` 里先于 `copy_namespaces()` 执行,`__put_task_struct()` 里 `exit_creds()` 释放。详见 [61-cred.md](./61-cred.md)。
- **启动流程**:[03-init.md](../boot/03-init.md) 讲了 `rest_init()` 如何创建 1/2 号进程,那就是本文件里 `kernel_clone()` 的第一次应用。

## 7. 参考资料

- `Documentation/admin-guide/init.rst` —— init 进程的特殊性(被杀会 panic)
- `include/linux/sched.h` —— `task_struct` 与状态位的定义
- `include/uapi/linux/sched.h` —— `CLONE_*` 标志
- `Documentation/userspace-api/unshare.rst` —— `unshare()`/`CLONE_NEW*` 的语义
- `Documentation/scheduler/sched-eevdf.rst` —— 任务被挑选的算法(见 [05-sched.md](./05-sched.md))
- 相关文档:
  - [05-sched.md](./05-sched.md) —— 调度器:`sched_fork()`/`wake_up_new_task()`/`do_task_dead()` 的另一面
  - [03-init.md](../boot/03-init.md) —— 0/1/2 号进程的由来
  - [58-signal.md](./58-signal.md) —— 信号:`exit_signals()`、`do_wait()` 的唤醒来源
  - [59-namespace.md](./59-namespace.md) —— `copy_namespaces()` 的决策树
  - [60-ptrace.md](./60-ptrace.md) —— `ptrace_init_task()`/`ptrace_release_task()` 的另一面
  - [61-cred.md](./61-cred.md) —— `copy_creds()`/`exit_creds()`
  - [62-kthread.md](./62-kthread.md) —— `kernel_thread()` 创建的内核线程如何运行
