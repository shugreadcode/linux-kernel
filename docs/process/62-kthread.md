# 62 内核线程:kthread、kthreadd 与 per-CPU 线程

> **对应源码**:`kernel/kthread.c`、`include/linux/kthread.h`、`kernel/smpboot.c`、`include/linux/smpboot.h`、`kernel/fork.c`、`kernel/exit.c`、`init/main.c`、`kernel/workqueue.c`
> **内核版本**:v7.3.9

## 1. 概述

内核线程(kernel thread)是 `PF_KTHREAD` 置位的 `task_struct`:它没有用户地址空间(`mm == NULL`),只执行一个内核函数 `threadfn(data)`,在 `ps` 里以 `[name]` 的形式出现。内核里几乎所有"后台干活"的东西都是它:`ksoftirqd`、`kworker`、`rcuc`、`migration`、`cpuhp`、文件系统的日志线程、驱动的轮询线程。

与用户进程相比,内核线程有三个特点,都源于 `kernel/kthread.c` 的设计:

1. **创建是异步的**:`kthread_create()` 并不自己 fork,而是把请求挂到 `kthread_create_list` 上,叫醒 2 号进程 `kthreadd` 代为 `kernel_thread()`,自己只等一个 completion;
2. **创建完是停着的**:新线程在 `kthread()` 里先 `schedule()` 一次,等调用者 `wake_up_process()` 或 `kthread_park()`/`kthread_stop()` 之后才真正跑 `threadfn`;
3. **有一套专门的停止/停放协议**:`kthread_should_stop()`/`kthread_stop()`、`kthread_should_park()`/`kthread_park()`/`kthread_unpark()`,而不是靠信号。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct kthread` | 内核线程的私有状态:标志位、`threadfn/data`、`parked`/`exited` 两个 completion、亲和性 | `kernel/kthread.c:56` |
| `task_struct::worker_private` | 指向 `struct kthread`,`to_kthread()` 从这里取 | `include/linux/sched.h` |
| `struct kthread_create_info` | 创建请求:`threadfn`、`data`、`node`、`done`、`full_name`、`result`、`list` | `kernel/kthread.c:41` |
| `KTHREAD_IS_PER_CPU` / `KTHREAD_SHOULD_STOP` / `KTHREAD_SHOULD_PARK` | `kthread->flags` 的三个位 | `kernel/kthread.c:76-80` |
| `kthread_create_list` / `kthread_create_lock` / `kthreadd_task` | 创建队列、它的锁、2 号进程 | `kernel/kthread.c:34-36` |
| `struct smp_hotplug_thread` | per-CPU 线程描述:存储指针、`thread_fn`、`setup/park/unpark/create` 回调 | `include/linux/smpboot.h:31` |
| `struct smpboot_thread_data` | 每 CPU 的实例:`cpu`、`ht`、`status`(`HP_THREAD_NONE/ACTIVE/PARKED`) | `kernel/smpboot.c:80` |
| `struct kthread_worker` / `struct kthread_work` | 单线程的工作队列(kthread 版 workqueue) | `include/linux/kthread.h:144-153` |
| `PF_KTHREAD` | 我是内核线程 | `include/linux/sched.h:1820` |
| `TASK_PARKED` | 线程已停放,只能被 `kthread_unpark()` 叫醒 | `include/linux/sched.h` |

### 2.1 `struct kthread` 从哪来

`copy_process()` 在 `args->kthread` 置位时调用 `set_kthread_struct(p)`(`kernel/fork.c:2251`;实现 `kernel/kthread.c:100`):分配并初始化 `struct kthread`,挂到 `p->worker_private`,顺手把 `p->vfork_done` 指向 `kthread->exited`——**内核线程复用了 `CLONE_VFORK` 的完成量**来通知"我退出了"。

每个 CPU 的 idle 任务也走这条路:`init_idle()`(`kernel/sched/core.c:9186`)调用 `set_kthread_struct(current)`,注释说得很直白——idle 线程不需要 kthread 结构就能工作,但为了避免在处理 per-CPU 线程的代码里特判,把它"装扮成"一个 per-CPU kthread。

### 2.2 三个标志位

```text
KTHREAD_SHOULD_PARK ──置位──▶ __kthread_parkme() 在 TASK_PARKED 睡眠
                   ──清位──▶ kthread_unpark() wake_up_state(TASK_PARKED)

KTHREAD_SHOULD_STOP ──置位──▶ kthread() 不再调用 threadfn,直接 kthread_exit(-EINTR)
                              threadfn 里 kthread_should_stop() 为真则返回

KTHREAD_IS_PER_CPU ──置位──▶ kthread_set_per_cpu():unpark 时若 CPU 曾下线要重新 __kthread_bind()
```

## 3. 核心流程

### 3.1 创建:三方握手

```mermaid
sequenceDiagram
    participant C as 调用者(kthread_create)
    participant K as kthreadd(2 号进程)
    participant N as 新线程 kthread()
    C->>C: 分配 kthread_create_info,挂 kthread_create_list
    C->>K: wake_up_process(kthreadd_task)
    C->>C: wait_for_completion_killable(&done)
    K->>K: 从链表取请求,create_kthread()
    K->>N: kernel_thread(kthread, create, name, CLONE_FS|CLONE_FILES|SIGCHLD)
    N->>N: 复制参数到自己的栈;xchg(&create->done, NULL)
    N->>N: TASK_UNINTERRUPTIBLE; create->result = current; complete(&done)
    N->>N: schedule_preempt_disabled()   ← 停在这里等第一次唤醒
    C->>C: 返回 create->result(task_struct *)
    C->>N: wake_up_process() / kthread_run()
    N->>N: started = 1;kthread_affine_node();__kthread_parkme()
    N->>N: ret = threadfn(data);kthread_exit(ret)
```

- **`xchg(&create->done, NULL)`**:调用者在等待期间被致命信号杀死时会 `xchg` 掉 `done`,新线程看到 NULL 就知道没人等了,直接 `kthread_exit(-EINTR)`,不会去 `complete()` 一个栈上已消失的 completion;
- **`preempt_disable()` + `schedule_preempt_disabled()`**:防止新线程在 `complete()` 与 `schedule()` 之间被抢占,否则调用者的 `wait_task_inactive()` 会多等一个 tick;
- **`kthread_affine_node()`**:若调用者没有显式 `kthread_bind*()`/`kthread_affine_preferred()`,按 NUMA 节点设默认亲和(`CONFIG_NUMA`)。

### 3.2 停止:`kthread_stop()` 与 `exited`

`kernel/kthread.c:747`

```text
kthread_stop(k)
  ├─ get_task_struct(k)
  ├─ set_bit(KTHREAD_SHOULD_STOP)
  ├─ kthread_unpark(k)               如果它停在 park 里,先放出来
  ├─ set_tsk_thread_flag(k, TIF_NOTIFY_SIGNAL); wake_up_process(k)
  ├─ wait_for_completion(&kthread->exited)   ← 由 mm_release() → complete_vfork_done() 触发
  ├─ ret = kthread->result
  └─ put_task_struct(k)
```

`threadfn(data)` 返回后,`kthread()` 调 `kthread_exit(ret)`(`include/linux/kthread.h:119`,就是 `do_exit(ret)`);`do_exit()` 开头 `kthread_do_exit()`(`kernel/exit.c:917` → `kernel/kthread.c:294`)记录 `result`、把它从 `affinity_node` 链表摘下;随后 `exit_mm()` 路径的 `mm_release()` 发现 `vfork_done` 非空,`complete_vfork_done()` 唤醒 `kthread_stop()`。所以 **`kthread_stop()` 的返回值就是 `threadfn` 的返回值**;如果线程从未被 `wake_up_process()` 过,返回 `-EINTR`。

`kthread_stop_put()`(`:777`)多做一个 `put_task_struct()`,给持有额外引用的调用者用(例如 `kthread_create_on_cpu()` 返回的 per-CPU 线程)。

### 3.3 停放:`kthread_park()` / `kthread_unpark()`

`kernel/kthread.c:703`、`:670`、`:259`

```text
kthread_park(k)
  ├─ set_bit(KTHREAD_SHOULD_PARK)
  ├─ wake_up_process(k)
  ├─ wait_for_completion(&kthread->parked)   等 __kthread_parkme() 完成
  └─ wait_task_inactive(k, TASK_PARKED)      等它真正让出 CPU

__kthread_parkme(self)
  for (;;) {
      set_special_state(TASK_PARKED);
      if (!test_bit(KTHREAD_SHOULD_PARK)) break;
      preempt_disable(); complete(&self->parked); schedule_preempt_disabled(); preempt_enable();
  }
  __set_current_state(TASK_RUNNING);
```

`TASK_PARKED` 是一个"特殊状态":普通的 `wake_up_process()` 对它无效,只有 `kthread_unpark()` 里的 `wake_up_state(k, TASK_PARKED)` 能叫醒。per-CPU 线程在 CPU 下线时被 `smpboot_park_thread()` 停放,CPU 上线时 `smpboot_unpark_thread()` 放出;带 `KTHREAD_IS_PER_CPU` 的线程在每次 unpark 时都会重新 `__kthread_bind()`(`kernel/kthread.c:680-681`),因为 CPU 下线期间绑定可能丢失。

### 3.4 绑定与亲和

| API | 作用 | 约束 |
| --- | ---- | ---- |
| `kthread_bind(p, cpu)` / `kthread_bind_mask(p, mask)` | 把线程钉在 CPU/掩码上,置 `PF_NO_SETAFFINITY` | 必须在**线程尚未运行**时调用:`wait_task_inactive(p, TASK_UNINTERRUPTIBLE)` 失败会 `WARN_ON`,`kthread->started` 非零也会 `WARN_ON_ONCE`(`kernel/kthread.c:566-607`) |
| `kthread_create_on_cpu(fn, data, cpu, name)` | 创建 + `kthread_bind()`,并记录 `kthread->cpu` 供 unpark 时重绑(`:619`);**不**置 per-CPU 标志也不 park,这两步由 smpboot 的 `__smpboot_create_thread()` 完成 | `:619` |
| `kthread_set_per_cpu(k, cpu)` | 手动设置/清除 per-CPU 标志 | `:636` |
| `kthread_affine_preferred(p, mask)` | "偏好"亲和:可被 CPU 隔离/hotplug 收窄,不是硬绑定 | 必须在第一次唤醒前调用,`:839` |

### 3.5 借用用户地址空间:`kthread_use_mm()`

内核线程 `mm == NULL`,但 io_uring worker、vhost、NFS 的 `kernel_read()` 等需要访问用户地址。`kthread_use_mm(mm)`(`kernel/kthread.c:1615`):`mmgrab(mm)` → `task_lock` + 关中断 → `tsk->active_mm = tsk->mm = mm`、`membarrier_update_current_mm(mm)`、`switch_mm_irqs_off()` → `mmdrop_lazy_tlb(old active_mm)`。`kthread_unuse_mm()` 反向:`tsk->mm = NULL`、`enter_lazy_tlb()`。注意 `switch_mm_irqs_off()` 真的会换 CR3,所以这是有代价的操作;详见 [../memory/14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)。

### 3.6 per-CPU 线程:`smpboot` 框架

```text
smpboot_register_percpu_thread(&ht)            kernel/smpboot.c:284
  ├─ for_each_online_cpu(cpu): __smpboot_create_thread(ht, cpu)   :166
  │     ├─ kthread_create_on_cpu(smpboot_thread_fn, td, cpu, ht->thread_comm)
  │     ├─ kthread_set_per_cpu(tsk, cpu)
  │     └─ kthread_park(tsk)           先停住,等 unpark
  ├─ smpboot_unpark_thread(ht, cpu)    :224
  └─ list_add(&ht->list, &hotplug_threads)
```

CPU 热插拔回调 `smpboot_park_thread()`/`smpboot_unpark_thread()`(`:243`/`:224`)负责下线时停放、上线时放出。`smpboot_thread_fn()`(`:102`)的状态机:

```mermaid
stateDiagram-v2
    [*] --> HP_THREAD_NONE
    HP_THREAD_NONE --> HP_THREAD_ACTIVE: ht->setup(cpu)
    HP_THREAD_ACTIVE --> HP_THREAD_PARKED: kthread_should_park → ht->park(cpu) → kthread_parkme()
    HP_THREAD_PARKED --> HP_THREAD_ACTIVE: kthread_unpark → ht->unpark(cpu)
    HP_THREAD_ACTIVE --> [*]: kthread_should_stop → ht->cleanup(cpu)
```

活跃状态下循环 `thread_should_run(cpu) ? thread_fn(cpu) : schedule()`。使用者:`kernel/softirq.c:1192`(ksoftirqd)、`:1195`(timer 线程)、`kernel/stop_machine.c:578`(migration/stop)、`kernel/cpu.c:1224`(cpuhp)、`kernel/irq_work.c:331`、`kernel/rcu/tree.c:3043`(rcuc)。

### 3.7 `kthread_worker`:单线程 workqueue

`kthread_worker_fn()`(`kernel/kthread.c:985`)是一个极简的工作循环:从 `worker->work_list` 取 `kthread_work`,调用 `work->func(work)`,`kthread_queue_work()`/`kthread_flush_work()`/`kthread_cancel_work_sync()` 与 workqueue 的接口同名但只有一个线程、没有并发管理。适用于"必须串行、且不想为它起一整个 workqueue"的场景;需要多线程/并发时用 [../sync/21-workqueue.md](../sync/21-workqueue.md) 的 workqueue。

## 4. 关键代码走读

### 4.1 `__kthread_create_on_node()`:把请求交给 kthreadd

`kernel/kthread.c:476`(节选)

```c
	DECLARE_COMPLETION_ONSTACK(done);
	struct task_struct *task;
	struct kthread_create_info *create = kmalloc_obj(*create);

	if (!create)
		return ERR_PTR(-ENOMEM);
	create->threadfn = threadfn;
	create->data = data;
	create->node = node;
	create->done = &done;
	create->full_name = kvasprintf(GFP_KERNEL, namefmt, args);
	/* ... */
	spin_lock(&kthread_create_lock);
	list_add_tail(&create->list, &kthread_create_list);
	spin_unlock(&kthread_create_lock);

	wake_up_process(kthreadd_task);
	/* OOM killer 可能选中我,所以用 killable 等待 */
	if (unlikely(wait_for_completion_killable(&done))) {
		if (xchg(&create->done, NULL))
			return ERR_PTR(-EINTR);
		wait_for_completion(&done);
	}
	task = create->result;
free_create:
	kfree(create);
	return task;
```

两个 `xchg()` 配对(调用者与新线程各一个),保证 `create->done` 只被一方使用,另一方看到 NULL。`full_name` 保存完整名字,因为 `task_struct::comm` 只有 16 字节会被截断。

### 4.2 `kthread()`:新线程自己

`kernel/kthread.c:380`

```c
	self = to_kthread(current);

	/* Release the structure when caller killed by a fatal signal. */
	done = xchg(&create->done, NULL);
	if (!done) {
		kfree(create->full_name);
		kfree(create);
		kthread_exit(-EINTR);
	}

	self->full_name = create->full_name;
	self->threadfn = threadfn;
	self->data = data;

	/* 新线程继承了 kthreadd 的优先级与 CPU 掩码,重置回默认 */
	sched_setscheduler_nocheck(current, SCHED_NORMAL, &param);

	/* OK, tell user we're spawned, wait for stop or wakeup */
	__set_current_state(TASK_UNINTERRUPTIBLE);
	create->result = current;
	preempt_disable();
	complete(done);
	schedule_preempt_disabled();
	preempt_enable();

	self->started = 1;

	if (!(current->flags & PF_NO_SETAFFINITY) && !self->preferred_affinity)
		kthread_affine_node();

	ret = -EINTR;
	if (!test_bit(KTHREAD_SHOULD_STOP, &self->flags)) {
		cgroup_kthread_ready();
		__kthread_parkme(self);
		ret = threadfn(data);
	}
	kthread_exit(ret);
```

- 参数在 `create` 里,而 `create` 可能随调用者返回被释放,所以先把 `threadfn`/`data` 拷到寄存器/栈上;
- `sched_setscheduler_nocheck(SCHED_NORMAL)`:`kthreadd` 若被改过优先级,不能传染给所有内核线程;
- `__kthread_parkme()` 在 `threadfn` 之前:允许 `kthread_create()` 后直接 `kthread_park()`,线程不跑 `threadfn` 就停住(per-CPU 线程就是这么用的)。

### 4.3 `kthreadd()`:2 号进程的主循环

`kernel/kthread.c:787`

```c
	set_task_comm(tsk, comm);		/* "kthreadd" */
	ignore_signals(tsk);
	set_mems_allowed(node_states[N_MEMORY]);
	current->flags |= PF_NOFREEZE;
	cgroup_init_kthreadd();
	kthread_affine_node();

	for (;;) {
		set_current_state(TASK_INTERRUPTIBLE);
		if (list_empty(&kthread_create_list))
			schedule();
		__set_current_state(TASK_RUNNING);

		spin_lock(&kthread_create_lock);
		while (!list_empty(&kthread_create_list)) {
			struct kthread_create_info *create;

			create = list_entry(kthread_create_list.next,
					    struct kthread_create_info, list);
			list_del_init(&create->list);
			spin_unlock(&kthread_create_lock);

			create_kthread(create);

			spin_lock(&kthread_create_lock);
		}
		spin_unlock(&kthread_create_lock);
	}
```

`create_kthread()`(`:451`)只做一件事:`kernel_thread(kthread, create, create->full_name, CLONE_FS | CLONE_FILES | SIGCHLD)`——共享 kthreadd 的 `fs`/`files`,所以所有内核线程的 `fs`/`files` 都是 `init_fs`/`init_files`;失败时把 `ERR_PTR` 写进 `create->result` 并 `complete()`。`kthreadd` 本身由 `rest_init()` 创建(`init/main.c:723`)并用 `find_task_by_pid_ns()` 记下 PID 2,见 [../boot/03-init.md](../boot/03-init.md)。

### 4.4 `kthread_stop()`:为什么能等到 `exited`

`kernel/kthread.c:747`

```c
	get_task_struct(k);
	kthread = to_kthread(k);
	set_bit(KTHREAD_SHOULD_STOP, &kthread->flags);
	kthread_unpark(k);
	set_tsk_thread_flag(k, TIF_NOTIFY_SIGNAL);
	wake_up_process(k);
	wait_for_completion(&kthread->exited);
	ret = kthread->result;
	put_task_struct(k);
```

`kthread->exited` 的完成量挂在 `task->vfork_done` 上(§2.1),由 `mm_release()`(`kernel/fork.c:1492`)→ `complete_vfork_done()`(`:1417`)在 `do_exit()` 的早期触发——这与 `vfork()` 父进程等子进程 exec/exit 走的是同一条路。`TIF_NOTIFY_SIGNAL` 让 `signal_pending()` 对该线程返回真(`include/linux/sched/signal.h:408`),于是它即便正睡在 `schedule()` 里也会退出等待循环、去检查 `KTHREAD_SHOULD_STOP`。

### 4.5 `kthread_use_mm()`:内核线程换页表

`kernel/kthread.c:1615`

```c
	mmgrab(mm);

	task_lock(tsk);
	/* Hold off tlb flush IPIs while switching mm's */
	local_irq_disable();
	active_mm = tsk->active_mm;
	tsk->active_mm = mm;
	tsk->mm = mm;
	membarrier_update_current_mm(mm);
	switch_mm_irqs_off(active_mm, mm, tsk);
	local_irq_enable();
	task_unlock(tsk);

	mmdrop_lazy_tlb(active_mm);
```

注释解释了为什么 `active_mm == mm` 时仍要 `mmgrab`/`mmdrop_lazy_tlb`:两种引用不是一回事。`membarrier_update_current_mm()` 让 [../sync/57-membarrier.md](../sync/57-membarrier.md) 的 expedited IPI 能找到这个线程;`mmdrop_lazy_tlb()` 里的全内存屏障满足 membarrier 的排序要求。

### 4.6 `smpboot_thread_fn()`:per-CPU 线程的骨架

`kernel/smpboot.c:102`(节选)

```c
	while (1) {
		set_current_state(TASK_INTERRUPTIBLE);
		preempt_disable();
		if (kthread_should_stop()) {
			__set_current_state(TASK_RUNNING);
			preempt_enable();
			if (ht->cleanup && td->status != HP_THREAD_NONE)
				ht->cleanup(td->cpu, cpu_online(td->cpu));
			kfree(td);
			return 0;
		}

		if (kthread_should_park()) {
			__set_current_state(TASK_RUNNING);
			preempt_enable();
			if (ht->park && td->status == HP_THREAD_ACTIVE) {
				BUG_ON(td->cpu != smp_processor_id());
				ht->park(td->cpu);
				td->status = HP_THREAD_PARKED;
			}
			kthread_parkme();
			continue;
		}

		BUG_ON(td->cpu != smp_processor_id());

		switch (td->status) {
		case HP_THREAD_NONE:
			/* ht->setup(td->cpu); status = ACTIVE; continue; */
		case HP_THREAD_PARKED:
			/* ht->unpark(td->cpu); status = ACTIVE; continue; */
		}

		if (!ht->thread_should_run(td->cpu)) {
			preempt_enable_no_resched();
			schedule();
		} else {
			__set_current_state(TASK_RUNNING);
			preempt_enable();
			ht->thread_fn(td->cpu);
		}
	}
```

`preempt_disable()` 包住状态检查 + `schedule()`,防止在"决定睡眠"和"真正睡眠"之间被迁移到别的 CPU——per-CPU 线程的 `BUG_ON(td->cpu != smp_processor_id())` 依赖这一点。`thread_should_run()` 返回 false 时睡在 `TASK_INTERRUPTIBLE`,由子系统自己的唤醒路径(`kthread_unpark`/`wake_up_process`)叫醒。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_SMP` | per-CPU 线程、`smpboot` 框架 | `kernel/smpboot.c`、`kthread_create_on_cpu()` |
| `CONFIG_NUMA` | 按 NUMA 节点分配 task/stack、默认节点亲和 | `tsk_fork_get_node()`、`kthread_affine_node()`、`kthread_affine_preferred()` |
| `CONFIG_HOTPLUG_CPU` | CPU 上下线时停放/放出 per-CPU 线程 | `smpboot_park_thread()`/`smpboot_unpark_thread()` |
| `CONFIG_CGROUPS` | `cgroup_kthread_ready()`、kthreadd 的 cgroup | `kthreadd()`、`kthread()` |
| `CONFIG_BLK_CGROUP` | `kthread_associate_blkcg()` 记住原始 cgroup | `struct kthread::blkcg_css` |
| `CONFIG_PREEMPT_RT` | `kthread_stop()` 等待期间的可中断性差异 | `wait_for_completion()` 的 RT 变体 |
| `PF_KTHREAD` | `ps` 里 `[name]`、`/proc/<pid>/stat` flags 的来源;`to_kthread()` 的 `WARN_ON` | `include/linux/sched.h:1820` |

## 6. 与其他模块的交互

- **启动流程**:`rest_init()` 用 `kernel_thread()` 创建 `kthreadd`(PID 2),之后所有内核线程都是它的子进程,见 [../boot/03-init.md](../boot/03-init.md)。
- **进程生命周期**:`kernel_thread()` → `kernel_clone()` → `copy_process()`(带 `args->kthread`),退出走普通 `do_exit()`,见 [04-process.md](./04-process.md)。
- **调度器**:`kthread()` 重置为 `SCHED_NORMAL`;`TASK_PARKED` 的唤醒匹配、`wake_up_process()` → `try_to_wake_up()`;idle 任务"装扮"为 per-CPU kthread,见 [05-sched.md](./05-sched.md)。
- **凭据**:内核线程继承 `kthreadd` 的 `init_cred`,没有 user ns,见 [61-cred.md](./61-cred.md)。
- **内存管理**:`kthread_use_mm()` 切换页表,`mm == NULL` 的 lazy TLB 模式,见 [../memory/14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)。
- **软中断**:ksoftirqd 是 per-CPU kthread,见 [../interrupt/08-softirq.md](../interrupt/08-softirq.md)。
- **工作队列**:kworker 由 `kthread_create_on_node()` 创建(`kernel/workqueue.c:2920`、`:5815`),与 kthread_worker 是两套机制,见 [../sync/21-workqueue.md](../sync/21-workqueue.md)。
- **完成量**:`parked`/`exited` 两个 completion,见 [../sync/50-completion-semaphore.md](../sync/50-completion-semaphore.md)。

## 7. 参考资料

- `Documentation/admin-guide/kernel-per-CPU-kthreads.rst` —— 什么时候该用 per-CPU kthread、如何设计 `thread_fn`
- `include/linux/kthread.h` —— 全部 `kthread_*` API 与 `struct kthread_worker` 的注释
- `include/linux/smpboot.h` —— `struct smp_hotplug_thread` 各回调的契约
- `Documentation/core-api/workqueue.rst` —— 与 kthread_worker 对应的多线程工作队列
- 相关文档:
  - [05-sched.md](./05-sched.md) —— `TASK_PARKED`、`wake_up_process()` 与 idle 任务
  - [../boot/03-init.md](../boot/03-init.md) —— `kthreadd` 的诞生
  - [../sync/21-workqueue.md](../sync/21-workqueue.md) —— kworker 与 kthread_worker 的对比
