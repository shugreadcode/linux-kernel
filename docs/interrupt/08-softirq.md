# 08 软中断

> **对应源码**:`kernel/softirq.c`、`include/linux/interrupt.h`、`arch/x86/include/asm/hardirq.h`、`kernel/sched/core.c`
> **内核版本**:v7.3.9

## 1. 概述

硬中断处理函数有几个硬约束:**必须关中断、不能睡眠、要尽快返回**。但很多工作(网络收包、块层完成、定时器到期)既需要在"安全的时间点"做,又不能拖长关中断区间。

软中断(softirq)就是为此设计的:**把工作从硬中断上下文推迟到"仍然关抢占但可以开中断"的上下文里做**。

与之并列的还有三种"下半部"机制,选型很重要:

| 机制 | 上下文 | 能否睡眠 | 并发性 | 典型用户 |
| ---- | ------ | -------- | ------ | -------- |
| **softirq** | 软中断上下文 | 否 | 同一类型的 softirq 可以在不同 CPU 上**同时**跑 | 网络收发、定时器、RCU、tasklet |
| **tasklet** | 软中断上下文(基于 `TASKLET_SOFTIRQ`) | 否 | 同一个 tasklet **不会**并发 | 老驱动、串口 |
| **workqueue** | 进程上下文(内核线程) | **可以** | 默认并发,可配置 | 绝大多数可以睡眠的工作 |
| **threaded IRQ** | 内核线程 | **可以** | 每个 action 一个线程 | I2C/SPI 等慢速设备 |

一句话选型:**能睡用 workqueue,不能睡但要快用 softirq,简单场景用 tasklet(但新代码不建议)**。

`include/linux/interrupt.h:546-548` 的注释直接劝退了新增 softirq:

> PLEASE, avoid to allocate new softirqs, if you need not _really_ high frequency threaded job scheduling. For almost all the purposes tasklets are more than enough.

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `softirq_vec[]` | 软中断向量表,10 项 | `kernel/softirq.c:61` |
| `softirq_to_name[]` | 向量名,供 `/proc/softirqs` 用 | `kernel/softirq.c:65` |
| `__softirq_pending` | 每 CPU 的 pending 位图 | `arch/x86/include/asm/hardirq.h:90-91` |
| `struct softirq_action` | 一个向量:`void (*action)(void)` | `include/linux/interrupt.h:592-595` |
| `ksoftirqd` | 每 CPU 的软中断内核线程 | `kernel/softirq.c:63` |
| `struct tasklet_struct` | tasklet 的描述 | `include/linux/interrupt.h` |
| `softirq_ctrl` | RT 内核的软中断禁用计数 | `kernel/softirq.c:143` |

### 2.1 十个软中断向量

`include/linux/interrupt.h:552-565`:

```c
enum
{
	HI_SOFTIRQ=0,
	TIMER_SOFTIRQ,
	NET_TX_SOFTIRQ,
	NET_RX_SOFTIRQ,
	BLOCK_SOFTIRQ,
	IRQ_POLL_SOFTIRQ,
	TASKLET_SOFTIRQ,
	SCHED_SOFTIRQ,
	HRTIMER_SOFTIRQ,
	RCU_SOFTIRQ,    /* Preferable RCU should always be the last softirq */

	NR_SOFTIRQS
};
```

`kernel/softirq.c:65-68` 的名字表:

```c
const char * const softirq_to_name[NR_SOFTIRQS] = {
	"HI", "TIMER", "NET_TX", "NET_RX", "BLOCK", "IRQ_POLL",
	"TASKLET", "SCHED", "HRTIMER", "RCU"
};
```

**顺序即优先级** —— 数字越小越先处理。`RCU_SOFTIRQ` 必须在最后,因为 RCU 回调可能释放内存,得等其他软中断跑完。

### 2.2 pending 位图

`include/linux/interrupt.h:530-532`:

```c
#define local_softirq_pending()	(__this_cpu_read(local_softirq_pending_ref))
#define set_softirq_pending(x)	(__this_cpu_write(local_softirq_pending_ref, (x)))
#define or_softirq_pending(x)	(__this_cpu_or(local_softirq_pending_ref, (x)))
```

x86 把 `local_softirq_pending_ref` 定义成一个 per-CPU 的 `u16`(`arch/x86/include/asm/hardirq.h:90-91`):

```c
DECLARE_PER_CPU_CACHE_HOT(u16, __softirq_pending);
#define local_softirq_pending_ref       __softirq_pending
```

`DECLARE_PER_CPU_CACHE_HOT` 表示这是热数据,和 `irq_stat` 放在一起以提高缓存命中。

### 2.3 `softirq_vec` 的初始化

`kernel/softirq.c:61`:

```c
static struct softirq_action softirq_vec[NR_SOFTIRQS] __cacheline_aligned_in_smp;
```

`__cacheline_aligned_in_smp` 让向量表本身独占缓存行,避免和别的数据伪共享。

## 3. 核心流程

### 3.1 三个触发点

```mermaid
flowchart TD
    A["raise_softirq(nr)"] --> B["or_softirq_pending(1<<nr)"]
    B --> C{"当前在什么上下文?"}
    C -->|"硬中断 / 软中断内"| D["什么都不做<br/>返回时会处理"]
    C -->|"进程上下文"| E["wakeup_softirqd()"]
    E --> F["ksoftirqd 被调度"]
    F --> G["run_ksoftirqd()<br/>kernel/softirq.c:1091"]
    G --> H["handle_softirqs(true)"]
    D --> I["irq_exit() 时<br/>__irq_exit_rcu()"]
    I --> J{"!in_interrupt() && pending?"}
    J -->|"是"| K["invoke_softirq()"]
    K --> L["__do_softirq()<br/>kernel/softirq.c:677"]
    L --> H
```

三个入口:

1. **`irq_exit()`**(`kernel/softirq.c:785`)—— 硬中断返回时,`__irq_exit_rcu()` 检查 pending,有就调 `invoke_softirq()`;
2. **`local_bh_enable()`** —— 退出 `local_bh_disable()` 区间时,如果期间有 pending,也会跑;
3. **`ksoftirqd`** —— 进程上下文里 `raise_softirq()` 会唤醒这个内核线程,让它稍后处理。

### 3.2 `invoke_softirq()` 的两个版本

**非 RT 内核**(`kernel/softirq.c:510`):

```c
static inline void invoke_softirq(void)
{
	if (!force_irqthreads() || !__this_cpu_read(ksoftirqd)) {
#ifdef CONFIG_HAVE_IRQ_EXIT_ON_IRQ_STACK
		__do_softirq();
#else
		do_softirq_own_stack();
#endif
	} else {
		wakeup_softirqd();
	}
}
```

- **`CONFIG_HAVE_IRQ_EXIT_ON_IRQ_STACK`** —— 中断栈此时几乎为空,可以直接在当前栈上跑;
- 否则切到独立的 IRQ 栈(`do_softirq_own_stack()`),防止任务栈溢出;
- `force_irqthreads()` 打开时(`threadirqs` 参数),交给 `ksoftirqd` 线程。

**RT 内核**(`kernel/softirq.c:361`):

```c
static inline void invoke_softirq(void)
{
	if (should_wake_ksoftirqd())
		wakeup_softirqd();
}
```

RT 内核**永远**交给 `ksoftirqd` —— 因为软中断的执行时间不可控,会破坏实时性。

### 3.3 `handle_softirqs()`:执行主体

`kernel/softirq.c:602`

```c
static void handle_softirqs(bool ksirqd)
{
	unsigned long end = jiffies + MAX_SOFTIRQ_TIME;
	unsigned long old_flags = current->flags;
	int max_restart = MAX_SOFTIRQ_RESTART;
	struct softirq_action *h;
	bool in_hardirq;
	__u32 pending;
	int softirq_bit;

	current->flags &= ~PF_MEMALLOC;

	pending = local_softirq_pending();

	softirq_handle_begin();
	in_hardirq = lockdep_softirq_start();
	account_softirq_enter(current);

restart:
	/* Reset the pending bitmask before enabling irqs */
	set_softirq_pending(0);

	local_irq_enable();

	h = softirq_vec;

	while ((softirq_bit = ffs(pending))) {
		unsigned int vec_nr;
		int prev_count;

		h += softirq_bit - 1;

		vec_nr = h - softirq_vec;
		prev_count = preempt_count();

		kstat_incr_softirqs_this_cpu(vec_nr);

		trace_softirq_entry(vec_nr);
		h->action();
		trace_softirq_exit(vec_nr);
		if (unlikely(prev_count != preempt_count())) {
			pr_err("huh, entered softirq %u %s %p with preempt_count %08x, exited with %08x?\n",
			       vec_nr, softirq_to_name[vec_nr], h->action,
			       prev_count, preempt_count());
			preempt_count_set(prev_count);
		}
		h++;
		pending >>= softirq_bit;
	}

	/* ... */

	local_irq_disable();

	pending = local_softirq_pending();
	if (pending) {
		if (time_before(jiffies, end) && !need_resched() &&
		    --max_restart)
			goto restart;

		wakeup_softirqd();
	}

	account_softirq_exit(current);
	lockdep_softirq_end(in_hardirq);
	softirq_handle_end();
	current_restore_flags(old_flags, PF_MEMALLOC);
}
```

四个要点:

- **`set_softirq_pending(0)` 在开中断之前** —— 这样处理期间新 raise 的软中断会重新置位,被下一轮循环捕获,而不是丢失;
- **`local_irq_enable()` 后才调用 `action()`** —— 这是软中断与硬中断最本质的区别:软中断里**硬中断是开着的**;
- **`preempt_count` 校验** —— 软中断处理函数如果改了抢占计数(比如偷偷 `preempt_disable()` 后没恢复),内核会报错并修复;
- **`MAX_SOFTIRQ_TIME` / `MAX_SOFTIRQ_RESTART`** —— 最多重试 10 次、最多跑 2 个 jiffies,超过就交给 `ksoftirqd`。这是为了防止软中断独占 CPU 饿死用户态。

### 3.4 `raise_softirq()` 与 `__raise_softirq_irqoff()`

`kernel/softirq.c:813-827`:

```c
void raise_softirq(unsigned int nr)
{
	unsigned long flags;

	local_irq_save(flags);
	raise_softirq_irqoff(nr);
	local_irq_restore(flags);
}

void __raise_softirq_irqoff(unsigned int nr)
{
	lockdep_assert_irqs_disabled();
	trace_softirq_raise(nr);
	or_softirq_pending(1UL << nr);
}
```

`raise_softirq_irqoff()`(`kernel/softirq.c:796`)多一步判断:

```c
inline void raise_softirq_irqoff(unsigned int nr)
{
	__raise_softirq_irqoff(nr);

	if (!in_interrupt() && should_wake_ksoftirqd())
		wakeup_softirqd();
}
```

**在中断上下文里 raise 不需要唤醒 ksoftirqd** —— 因为中断返回时自然会处理。

## 4. 关键代码走读

### 4.1 `local_bh_disable()` / `local_bh_enable()`

这是软中断的"开关"。`kernel/softirq.c:281`:

```c
void __local_bh_enable_ip(unsigned long ip, unsigned int cnt)
{
	bool warn;

	/* ... */
	preempt_count_sub(cnt - SOFTIRQ_DISABLE_OFFSET);
	warn = lockdep_softirqs_on(ip);
	__local_bh_enable_ip(ip, SOFTIRQ_DISABLE_OFFSET);
	/* ... */
}
```

`local_bh_disable()` 给 `preempt_count` 加 `SOFTIRQ_DISABLE_OFFSET`,`local_bh_enable()` 减回去。这中间:

- 软中断**不会**在这个 CPU 上执行;
- 但硬中断照常;
- **不能嵌套超过 `SOFTIRQ_DISABLE_OFFSET` 次**(会 `BUG()`)。

`local_bh_enable()` 的末尾会检查 pending(`kernel/softirq.c:468-474`):

```c
	if (pending && !irqs_disabled() &&
	    !(preempt_count() & (PREEMPT_MASK | SOFTIRQ_MASK)))
		invoke_softirq();
```

**只有在"能跑"的时候才跑** —— 如果还在别的软中断禁用区里,就继续推迟。

### 4.2 `__do_softirq()` 与 `do_softirq()`

`kernel/softirq.c:677` 与 `:533`:

```c
asmlinkage __visible void __softirq_entry __do_softirq(void)
{
	handle_softirqs(false);
}
```

`do_softirq()` 是另一个变体,**用于从进程上下文主动处理 pending 的软中断**(比如 `do_softirq()` 被 `local_bh_enable()` 之外的路径调用)。它会保存当前栈帧、切到 IRQ 栈、跑完再恢复:

```c
asmlinkage __visible void do_softirq(void)
{
	__u32 pending;
	unsigned long flags;

	if (in_interrupt())
		return;

	local_irq_save(flags);
	pending = local_softirq_pending();

	if (pending)
		do_softirq_own_stack();

	local_irq_restore(flags);
}
```

**`in_interrupt()` 时直接返回** —— 已经在中断上下文里了,不需要再切栈。

### 4.3 `tasklet`:软中断之上的串行化层

tasklet 建立在 `TASKLET_SOFTIRQ` 和 `HI_SOFTIRQ` 之上,核心价值是**同一个 tasklet 不会在多个 CPU 上同时执行**。

`kernel/softirq.c:1071` 的初始化:

```c
void __init softirq_init(void)
{
	int cpu;

	for_each_possible_cpu(cpu) {
		per_cpu(tasklet_vec, cpu).tail =
			&per_cpu(tasklet_vec, cpu).head;
		per_cpu(tasklet_hi_vec, cpu).tail =
			&per_cpu(tasklet_hi_vec, cpu).head;
	}

	open_softirq(TASKLET_SOFTIRQ, tasklet_action);
	open_softirq(HI_SOFTIRQ, tasklet_hi_action);
}
```

调度入口 `kernel/softirq.c:861`:

```c
void __tasklet_schedule(struct tasklet_struct *t)
{
	__tasklet_schedule_common(t, &tasklet_vec,
				  TASKLET_SOFTIRQ);
}
```

`__tasklet_schedule_common()`(`kernel/softirq.c:845`)把 tasklet 挂到本 CPU 的链表尾部,然后 `raise_softirq_irqoff()`。

串行化靠 `TASKLET_STATE_RUN` 位(`include/linux/interrupt.h:742` 附近):

```c
static void tasklet_action_common(struct tasklet_head *tl_head,
				  unsigned int softirq_nr)
{
	struct tasklet_struct *t;

	while (tl_head->head) {
		t = tl_head->head;
		/* ... */
		if (tasklet_trylock(t)) {
			/* ... 运行 t->func(t->data) 或 t->callback(t) ... */
			tasklet_unlock(t);
			continue;
		}
		/* 被 CPU 上的其他实例占着,重新排队 */
	}
}
```

`tasklet_trylock()` 就是 `test_and_set_bit(TASKLET_STATE_RUN, &t->state)`。

### 4.4 `ksoftirqd`:兜底线程

`kernel/softirq.c:1091`:

```c
static void run_ksoftirqd(unsigned int cpu)
{
	ksoftirqd_run_begin();
	if (local_softirq_pending()) {
		/*
		 * We can safely run softirq on inline stack, as we are not deep
		 * in the task stack here.
		 */
		handle_softirqs(true);
		ksoftirqd_run_end();
		cond_resched();
		return;
	}
	ksoftirqd_run_end();
}
```

`ksirqd = true` 这个参数影响 `handle_softirqs()` 里的 `rcu_softirq_qs()` 调用 —— 在 `ksoftirqd` 里跑时要给 RCU 报告静止状态。

**为什么需要 `ksoftirqd`?** 两个原因:

1. **防止饿死用户态** —— `handle_softirqs()` 的重试次数有限,超了就交给线程,让调度器有机会切到用户态;
2. **RT 内核的可预测性** —— 软中断的执行时间不可控,放进线程后可以按优先级调度。

### 4.5 `softirq_ctrl`:RT 内核的禁用计数

`kernel/softirq.c:143`(仅 `CONFIG_PREEMPT_RT`):

```c
struct softirq_ctrl {
	local_lock_t	lock;
	unsigned int	cnt;
};
```

RT 内核的 `local_bh_disable()` 不能简单地改 `preempt_count`,因为**任务可以被抢占**(非 RT 内核里软中断禁用区间是不许抢占的)。所以 RT 用一个 per-CPU 计数 + 任务上的计数分开记账,`should_wake_ksoftirqd()` 只在计数为 0 时才唤醒 `ksoftirqd`。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_PREEMPT_RT` | RT 内核,软中断永远走 `ksoftirqd` | `invoke_softirq()` 的两个版本 |
| `CONFIG_HAVE_IRQ_EXIT_ON_IRQ_STACK` | 中断返回时栈几乎为空,可直接跑软中断 | `__do_softirq()` vs `do_softirq_own_stack()` |
| `CONFIG_IRQ_FORCED_THREADING` | 支持 `threadirqs` | `force_irqthreads()` |
| `CONFIG_IRQ_FORCED_THREADING` 下的 `ktimerd` | 定时器软中断独立线程 | `kernel/softirq.c:725-741` |
| `CONFIG_TRACE_IRQFLAGS` | 跟踪硬中断状态 | `hardirqs_enabled`/`hardirq_context` |
| `CONFIG_HOTPLUG_CPU` | CPU 下线时迁移 tasklet | `takeover_tasklets()` |
| `threadirqs` | 强制所有中断线程化 | `force_irqthreads()` |
| `softirq=` | 启动参数,可禁用指定软中断 | `softirq_to_name` 相关处理 |

### 5.1 `/proc/softirqs`

`fs/proc/softirqs.c:11` 的 `show_softirqs()` 输出每 CPU 的十种软中断计数。排查"软中断占比过高"时,先看这张表确定是哪一类:

```
                    CPU0       CPU1       CPU2       CPU3
          HI:          0          0          0          0
       TIMER:     123456      98765      ...        ...
      NET_TX:          5          3          0          0
      NET_RX:    2345678    1234567      ...        ...
       BLOCK:          0          0          0          0
    IRQ_POLL:          0          0          0          0
     TASKLET:         12          8          0          0
       SCHED:     456789     345678      ...        ...
     HRTIMER:          0          0          0          0
         RCU:     123456     112233      ...        ...
```

`NET_RX` 和 `NET_TX` 高说明网络负载重;`RCU` 高说明回调多;`TASKLET` 高说明有驱动在用 tasklet。

## 6. 与其他模块的交互

- **硬中断**:`irq_exit()` 是软中断最常用的触发点 —— 见 [07-irq.md](./07-irq.md) §3.2。
- **调度器**:`SCHED_SOFTIRQ` 用于负载均衡;`need_resched()` 会让 `handle_softirqs()` 提前退出。
- **网络**:`NET_TX_SOFTIRQ`/`NET_RX_SOFTIRQ` 是 NAPI 的入口,`net_rx_action()` 在软中断里轮询 NAPI 队列。
- **块层**:`BLOCK_SOFTIRQ` 处理 `blk_mq` 的完成回调。
- **定时器**:`TIMER_SOFTIRQ`/`HRTIMER_SOFTIRQ` 驱动定时器到期。
- **RCU**:`RCU_SOFTIRQ` 调用 `rcu_do_batch()` 处理回调,是 RCU 宽限期结束后的实际工作;详见 [20-rcu.md](../sync/20-rcu.md) §3.5。
- **CPU hotplug**:`takeover_tasklets()` 把下线 CPU 的 tasklet 链表搬到当前 CPU。
- **workqueue**:软中断和 workqueue 是并列关系,选型见 §1 的表;`WQ_BH` 队列在软中断里执行,见 [21-workqueue.md](../sync/21-workqueue.md) §3.9。
- **锁**:软中断里只能用 `spin_lock_irqsave()` 一类的自旋锁,见 [19-lock.md](../sync/19-lock.md) §3.3。

## 7. 参考资料

- `Documentation/core-api/workqueue.rst` —— workqueue 的语义与选型
- `Documentation/core-api/genericirq.rst` —— 中断子系统概述(含下半部)
- `include/linux/interrupt.h` —— 软中断枚举、`raise_softirq()`、tasklet API
- `kernel/softirq.c` —— 全部实现,注释质量很高
- 相关文档:
  - [07-irq.md](./07-irq.md) —— 硬中断:软中断的上游
  - [05-sched.md](../process/05-sched.md) —— `SCHED_SOFTIRQ` 与调度器的关系
  - [21-workqueue.md](../sync/21-workqueue.md) —— 工作队列:软中断之外的另一种下半部
  - [20-rcu.md](../sync/20-rcu.md) —— RCU:`RCU_SOFTIRQ` 的回调批处理
