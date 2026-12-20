# 57 membarrier:跨线程内存屏障

> **对应源码**:`include/uapi/linux/membarrier.h`、`include/linux/sched/mm.h`、`kernel/sched/membarrier.c`、`kernel/sched/sched.h`
> **内核版本**:v7.3.9

## 1. 概述

用户态程序有时需要"让所有线程都执行一次内存屏障":垃圾回收器在扫描根之前、RCU-like 的用户态算法在宽限期开始/结束时、运行时在修改共享代码指针之前。普通做法是给每个线程发信号或暂停所有线程(stop-the-world),代价很高。`membarrier(2)` 提供了一种**不需要暂停线程**的方案:

- 调用者执行一次系统调用,内核向目标 CPU 发送 IPI,让正在运行的线程在内核里执行 `smp_mb()`(或体系结构相关的 core-serializing 指令);
- 系统调用返回时,保证所有目标线程都已经"穿过"了一个内存屏障;
- 通过**注册**机制,进程可以声明自己需要哪一类屏障,内核只对注册过的进程/CPU 发 IPI,减少开销。

`membarrier` 的命令分为三类:

| 类别 | 命令 | 目标 |
| ---- | ---- | ---- |
| 查询 | `MEMBARRIER_CMD_QUERY` | 返回支持的命令位掩码 |
| 全局 | `MEMBARRIER_CMD_GLOBAL`、`GLOBAL_EXPEDITED`、`REGISTER_GLOBAL_EXPEDITED` | 系统中所有进程/线程 |
| 私有 | `PRIVATE_EXPEDITED`、`PRIVATE_EXPEDITED_SYNC_CORE`、`PRIVATE_EXPEDITED_RSEQ` 及其 `REGISTER_*` | 同一个 `mm` 的线程 |

## 2. 关键数据结构

### 2.1 `mm->membarrier_state`

`include/linux/sched/mm.h:513-521`:

```c
enum {
	MEMBARRIER_STATE_PRIVATE_EXPEDITED_READY		= (1U << 0),
	MEMBARRIER_STATE_PRIVATE_EXPEDITED			= (1U << 1),
	MEMBARRIER_STATE_GLOBAL_EXPEDITED_READY			= (1U << 2),
	MEMBARRIER_STATE_GLOBAL_EXPEDITED			= (1U << 3),
	MEMBARRIER_STATE_PRIVATE_EXPEDITED_SYNC_CORE_READY	= (1U << 4),
	MEMBARRIER_STATE_PRIVATE_EXPEDITED_SYNC_CORE		= (1U << 5),
	MEMBARRIER_STATE_PRIVATE_EXPEDITED_RSEQ_READY		= (1U << 6),
	MEMBARRIER_STATE_PRIVATE_EXPEDITED_RSEQ			= (1U << 7),
};
```

每个命令对应两个位:

- `*_READY`:进程已经注册,可以使用对应的 expedited 命令;
- 不带 `_READY` 的位:注册过程正在进行(或已经完成),用于同步 runqueue 状态。

`mm->membarrier_state` 是 `atomic_t`(`include/linux/mm_types.h:1215`),注册和查询都通过 `atomic_or()`/`atomic_read()` 访问。

### 2.2 `rq->membarrier_state`

每个 CPU 的 runqueue 也有一个 `membarrier_state`(`kernel/sched/sched.h`),它是 `mm->membarrier_state` 的**缓存**:

- 上下文切换时,`membarrier_switch_mm()`(`kernel/sched/sched.h:3871`)把下一个 `mm` 的状态复制到 `rq->membarrier_state`;
- `membarrier_global_expedited()` 只对 `rq->membarrier_state & MEMBARRIER_STATE_GLOBAL_EXPEDITED` 的 CPU 发 IPI,避免遍历所有 CPU 时还要去读 `mm`;
- 注册时 `sync_runqueues_membarrier_state()`(`kernel/sched/membarrier.c:445`)通过 IPI 把新的 `mm` 状态同步到所有正在运行该 `mm` 的 runqueue。

### 2.3 IPI 序列化锁

`kernel/sched/membarrier.c:172-173`:

```c
static DEFINE_MUTEX(membarrier_ipi_mutex);
static DEFINE_PER_CPU(struct mutex, membarrier_cpu_mutexes);
```

- `membarrier_ipi_mutex`:全局串行化"广播 IPI"的操作,避免多个 `membarrier()` 同时向所有 CPU 发 IPI;
- `membarrier_cpu_mutexes`:按 CPU 串行化"单 CPU IPI"(`MEMBARRIER_CMD_FLAG_CPU`),避免同一 CPU 被多个调用者同时干扰。

## 3. 核心流程

### 3.1 系统调用分发

`SYSCALL_DEFINE3(membarrier, int, cmd, unsigned int, flags, int, cpu_id)`(`kernel/sched/membarrier.c:634`):

1. 除 `PRIVATE_EXPEDITED_RSEQ` 外,`flags` 必须为 0;`RSEQ` 允许 `MEMBARRIER_CMD_FLAG_CPU`;
2. 没有 `MEMBARRIER_CMD_FLAG_CPU` 时,把 `cpu_id` 置为 `-1`;
3. 按 `cmd` 分发到具体函数。

### 3.2 `MEMBARRIER_CMD_GLOBAL`:用 RCU 做全系统屏障

```c
	case MEMBARRIER_CMD_GLOBAL:
		/* MEMBARRIER_CMD_GLOBAL is not compatible with nohz_full. */
		if (tick_nohz_full_enabled())
			return -EINVAL;
		if (num_online_cpus() > 1)
			synchronize_rcu();
		return 0;
```

- 全局屏障不发送 IPI,而是调用 `synchronize_rcu()`:等一个 RCU 宽限期,所有 CPU 都经过静止状态,等价于一次全系统屏障;
- 与 `nohz_full` 不兼容,因为 nohz_full CPU 可能长时间不在 tick/调度路径上,RCU 宽限期无法保证它们及时经过静止状态;
- 单核系统直接返回,不需要任何屏障。

### 3.3 `MEMBARRIER_CMD_GLOBAL_EXPEDITED`:向注册进程的 CPU 发 IPI

`membarrier_global_expedited()`(`kernel/sched/membarrier.c:277`):

1. 单核直接返回;
2. `guard(mb)()`:进入/退出各执行一次 `smp_mb()`;
3. `SERIALIZE_IPI()` + `cpus_read_lock()`;
4. 遍历在线 CPU:
   - 跳过当前 CPU;
   - 只处理 `rq->membarrier_state & MEMBARRIER_STATE_GLOBAL_EXPEDITED` 的 CPU;
   - 跳过 `p->mm == NULL` 的内核线程;
   - 把目标 CPU 加入 `tmpmask`;
5. `smp_call_function_many(tmpmask, ipi_mb, NULL, 1)`:向目标 CPU 发 IPI,等待执行完成。

`ipi_mb()`(`:188`)只是 `smp_mb()`,在目标 CPU 的中断上下文中执行。

### 3.4 `MEMBARRIER_CMD_PRIVATE_EXPEDITED`:只对同 mm 的 CPU 发 IPI

`membarrier_private_expedited()`(`:330`)与全局版本类似,但:

- 目标是 `p->mm == current->mm` 的 CPU;
- 必须先注册(`MEMBARRIER_STATE_PRIVATE_EXPEDITED_READY`),否则返回 `-EPERM`;
- 如果 `mm_users == 1` 或单核,直接返回(没有其他线程需要同步);
- `flags == MEMBARRIER_FLAG_SYNC_CORE` 时,IPI 函数换成 `ipi_sync_core()`(`:193`),执行 core-serializing 指令;
- `flags == MEMBARRIER_FLAG_RSEQ` 时,IPI 函数换成 `ipi_rseq()`(`:210`),让 rseq 临界区重启;
- `flags == MEMBARRIER_CMD_FLAG_CPU` 时,只对指定 CPU 调用 `smp_call_function_single()`。

### 3.5 注册:先同步 runqueue,再置 READY

以 `membarrier_register_global_expedited()`(`:503`)为例:

```c
	if (atomic_read(&mm->membarrier_state) &
	    MEMBARRIER_STATE_GLOBAL_EXPEDITED_READY)
		return 0;
	atomic_or(MEMBARRIER_STATE_GLOBAL_EXPEDITED, &mm->membarrier_state);
	ret = sync_runqueues_membarrier_state(mm);
	if (ret)
		return ret;
	atomic_or(MEMBARRIER_STATE_GLOBAL_EXPEDITED_READY,
		  &mm->membarrier_state);
```

顺序很重要:

1. 先置 `GLOBAL_EXPEDITED` 位,表示"注册进行中";
2. `sync_runqueues_membarrier_state()` 把 `mm->membarrier_state` 同步到所有正在运行该 `mm` 的 runqueue;
3. 同步完成后才置 `READY` 位,此后 `membarrier_global_expedited()` 才能安全地根据 `rq->membarrier_state` 发 IPI。

如果先置 `READY` 再同步 runqueue,另一个线程可能看到 `READY` 却发现 runqueue 状态未更新,导致漏发 IPI。

### 3.6 `sync_runqueues_membarrier_state()`:处理多 mm 用户

`kernel/sched/membarrier.c:445`:

- `mm_users == 1` 或单核:直接 `this_cpu_write(runqueues.membarrier_state, ...)`,然后 `smp_mb()`;
- 多用户:先 `synchronize_rcu()`,确保所有未来的调度都看到新的 `mm->membarrier_state`;然后对运行该 `mm` 的 CPU 发 `ipi_sync_rq_state()`(`:232`),把 `mm->membarrier_state` 复制到 `rq->membarrier_state`。

### 3.7 内存序场景

`kernel/sched/membarrier.c:10-140` 的注释给出了五个场景,核心是两个屏障的配对:

```text
CPU0                                CPU1
x = 1
membarrier():
  a: smp_mb()
  b: send IPI                        IPI-induced mb
  c: smp_mb()
r2 = y
                                    y = 1
                                    barrier()
                                    r1 = x
          BUG_ON(r1 == 0 && r2 == 0)
```

- (a) 必须在 IPI 之前执行,保证 CPU0 在 `membarrier()` 之前的写对 CPU1 的 IPI 处理程序可见;
- (c) 必须在 IPI 完成之后执行,保证 CPU1 在 IPI 之前的写对 CPU0 在 `membarrier()` 之后的读可见;
- 如果省略 (a),`x = 1` 可能被重排到 IPI 之后,CPU1 看到 `r1 == 0`;如果省略 (c),`r1 = x` 可能被重排到 IPI 之前,CPU0 看到 `r1 == 0`。

## 4. 关键代码走读

### 4.1 `kernel/sched/membarrier.c:277(membarrier_global_expedited)`:只对注册 CPU 发 IPI

```c
	rcu_read_lock();
	for_each_online_cpu(cpu) {
		struct task_struct *p;

		if (cpu == raw_smp_processor_id())
			continue;

		if (!(READ_ONCE(cpu_rq(cpu)->membarrier_state) &
		    MEMBARRIER_STATE_GLOBAL_EXPEDITED))
			continue;

		p = rcu_dereference(cpu_rq(cpu)->curr);
		if (!p->mm)
			continue;

		__cpumask_set_cpu(cpu, tmpmask);
	}
	rcu_read_unlock();

	preempt_disable();
	smp_call_function_many(tmpmask, ipi_mb, NULL, 1);
	preempt_enable();
```

- 跳过当前 CPU:调用者本身即将执行 `smp_mb()`,不需要给自己发 IPI;
- 只对 `rq->membarrier_state` 含 `GLOBAL_EXPEDITED` 的 CPU 发 IPI,这是注册机制的核心收益;
- 跳过 `p->mm == NULL` 的内核线程:它们不访问用户内存,不需要屏障;
- `smp_call_function_many(..., 1)` 的最后一个参数表示等待 IPI 完成,保证系统调用返回时所有目标 CPU 都已执行屏障。

### 4.2 `kernel/sched/membarrier.c:330(membarrier_private_expedited)`:按 mm 过滤

```c
	rcu_read_lock();
	for_each_online_cpu(cpu) {
		struct task_struct *p;

		p = rcu_dereference(cpu_rq(cpu)->curr);
		if (p && p->mm == mm)
			__cpumask_set_cpu(cpu, tmpmask);
	}
	rcu_read_unlock();
```

- 只对当前运行 `current->mm` 的 CPU 发 IPI;
- 与全局版本不同,私有版本不能只看 `rq->membarrier_state`,因为 runqueue 状态是 per-mm 的,切换 mm 时会更新;
- `SYNC_CORE` 使用 `on_each_cpu_mask()` 而不是 `smp_call_function_many()`,因为当前 CPU 也需要执行 core-serializing 指令。

### 4.3 `kernel/sched/membarrier.c:634(SYSCALL_DEFINE3(membarrier))`:命令分发

```c
	switch (cmd) {
	case MEMBARRIER_CMD_QUERY:
	{
		int cmd_mask = MEMBARRIER_CMD_BITMASK;

		if (tick_nohz_full_enabled())
			cmd_mask &= ~MEMBARRIER_CMD_GLOBAL;
		return cmd_mask;
	}
	case MEMBARRIER_CMD_GLOBAL:
		if (tick_nohz_full_enabled())
			return -EINVAL;
		if (num_online_cpus() > 1)
			synchronize_rcu();
		return 0;
	case MEMBARRIER_CMD_GLOBAL_EXPEDITED:
		return membarrier_global_expedited();
	/* ... */
	}
```

- `QUERY` 返回当前内核支持的命令位掩码;`nohz_full` 会屏蔽 `GLOBAL`;
- `GLOBAL` 用 `synchronize_rcu()` 实现,不需要注册,但开销最大;
- 其它命令转到对应的 `membarrier_*()` 函数。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_MEMBARRIER` | 启用 `membarrier(2)` | `init/Kconfig:2008`;关闭后系统调用返回 `-ENOSYS` |
| `CONFIG_ARCH_HAS_MEMBARRIER_SYNC_CORE` | 支持 `PRIVATE_EXPEDITED_SYNC_CORE` | `init/Kconfig:2145`;关闭后该命令返回 `-EINVAL` |
| `CONFIG_RSEQ` | 支持 `PRIVATE_EXPEDITED_RSEQ` | `MEMBARRIER_PRIVATE_EXPEDITED_RSEQ_BITMASK` 变为 0 |
| `CONFIG_NO_HZ_FULL` | 影响 `MEMBARRIER_CMD_GLOBAL` | nohz_full 下 `GLOBAL` 返回 `-EINVAL`,`QUERY` 也会屏蔽该位 |
| `CONFIG_SMP` | 多核 IPI | 单核下所有 expedited 命令直接返回 |

## 6. 与其他模块的交互

- **调度器**:`membarrier_switch_mm()`(`kernel/sched/sched.h:3871`)在 `context_switch()` 中更新 `rq->membarrier_state`;`rq->curr->mm` 是判断"该 CPU 是否运行目标进程"的依据。见 [05-sched.md](../process/05-sched.md)。
- **mm**:`membarrier_exec_mmap()`(`kernel/sched/membarrier.c:249`)在 exec 时重置状态;`membarrier_update_current_mm()`(`:265`)在 kthread `use_mm`/`unuse_mm` 时更新 `rq->membarrier_state`。
- **IPI**:`smp_call_function_many()`/`smp_call_function_single()` 把 `ipi_mb()`/`ipi_sync_core()`/`ipi_rseq()` 送到目标 CPU;IPI 处理程序在中断上下文执行,不能睡眠。
- **rseq**:`MEMBARRIER_CMD_PRIVATE_EXPEDITED_RSEQ` 与 `rseq` 系统调用配合,让所有线程退出并重启 rseq 临界区。见 `include/linux/rseq.h`、`kernel/rseq.c`。
- **RCU**:`MEMBARRIER_CMD_GLOBAL` 用 `synchronize_rcu()` 实现全系统屏障;`sync_runqueues_membarrier_state()` 也用 `synchronize_rcu()` 保证调度器看到新的 `mm` 状态。见 [20-rcu.md](./20-rcu.md)。
- **内存屏障**:`membarrier` 的正确性完全依赖 `smp_mb()` 与调度器 `context_switch()` 中屏障的配对。见 [54-atomic-barrier.md](./54-atomic-barrier.md)。

## 7. 参考资料

### 官方文档

- `Documentation/scheduler/membarrier.rst` —— `membarrier(2)` 的设计、命令语义与内存序场景
- `Documentation/memory-barriers.txt` —— ACQUIRE/RELEASE 与屏障配对规则

### 相关文档

- [05-sched.md](../process/05-sched.md) —— 调度器:`context_switch()` 与 `rq->membarrier_state`
- [20-rcu.md](./20-rcu.md) —— RCU:`synchronize_rcu()` 在 `GLOBAL` 命令中的使用
- [54-atomic-barrier.md](./54-atomic-barrier.md) —— 原子操作与内存屏障:`smp_mb()` 的配对
