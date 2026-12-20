# 05 进程调度器

> **对应源码**:`kernel/sched/core.c`、`kernel/sched/fair.c`、`kernel/sched/sched.h`、`kernel/sched/features.h`、`kernel/sched/rt.c`、`kernel/sched/deadline.c`、`kernel/sched/idle.c`、`kernel/sched/stop_task.c`、`kernel/sched/ext/`、`include/linux/sched.h`、`include/asm-generic/vmlinux.lds.h`
> **内核版本**:v7.3.9

## 1. 概述

调度器只回答两个问题:

1. **下一个该跑谁?** —— `pick_next_task()`
2. **怎么换过去?** —— `context_switch()`

其余所有代码(EEVDF 的虚拟时间、负载追踪、负载均衡、CPU 亲和性)都是在为这两个问题提供输入。

内核用**调度类(sched class)**分层解决:每个类实现一组回调,类与类之间按固定优先级排列。选择时从高往低问,谁有人就选谁;类内部再用自己的算法挑。

| 调度类 | 策略 | 适用 | 实现 |
| ------ | ---- | ---- | ---- |
| `stop_sched_class` | 停机任务,CPU hotplug 用 | 最高 | `kernel/sched/stop_task.c` |
| `dl_sched_class` | `SCHED_DEADLINE`,EDF | 有实时截止时间约束的任务 | `kernel/sched/deadline.c` |
| `rt_sched_class` | `SCHED_FIFO` / `SCHED_RR` | 实时任务 | `kernel/sched/rt.c` |
| `fair_sched_class` | `SCHED_NORMAL` / `SCHED_BATCH` / `SCHED_IDLE` | 普通任务,EEVDF | `kernel/sched/fair.c` |
| `ext_sched_class` | `SCHED_EXT`,BPF 可编程 | 可选,需 `CONFIG_SCHED_CLASS_EXT` | `kernel/sched/ext/` |
| `idle_sched_class` | 每个CPU的 idle 线程 | 最低,永远有人 | `kernel/sched/idle.c` |

**优先级由链接顺序决定**,不是某个显式的数字 —— 见 §3.1。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct rq` | 每 CPU 一个的运行队列,含 `curr`、`nr_running`、`cfs`/`rt`/`dl` 三个子队列 | `kernel/sched/sched.h:1162` |
| `struct sched_class` | 调度类的回调表 | `kernel/sched/sched.h:2652` |
| `struct sched_entity` | fair 类的可调度实体(可以是 task 也可以是 group) | `include/linux/sched.h:572` |
| `struct cfs_rq` | fair 类的子队列,含红黑树 `tasks_timeline` | `kernel/sched/sched.h:681` |
| `struct rt_rq` | RT 类的子队列,按优先级数组组织 | `kernel/sched/sched.h:867` |
| `struct dl_rq` | DL 类的子队列,按 deadline 组织的红黑树 | `kernel/sched/sched.h:902` |
| `DEFINE_SCHED_CLASS(name)` | 把调度类放进 `__<name>_sched_class` 段 | `kernel/sched/sched.h:2852` |
| `for_each_class(class)` | 从高到低遍历所有类 | `kernel/sched/sched.h:2886` |
| `sched_feat(x)` | 运行时可开关的调度特性 | `kernel/sched/features.h` |

### 2.1 `struct sched_entity`:EEVDF 的三个量

`include/linux/sched.h:572`:

```c
struct sched_entity {
	/* For load-balancing: */
	struct load_weight		load;
	struct load_weight		h_load;
	struct rb_node			run_node;
	u64				deadline;
	u64				min_vruntime;
	u64				min_slice;
	u64				max_slice;

	struct list_head		group_node;
	unsigned char			on_rq;
	unsigned char			sched_delayed;
	unsigned char			rel_deadline;
	unsigned char			custom_slice;

	u64				exec_start;
	u64				sum_exec_runtime;
	u64				prev_sum_exec_runtime;
	u64				vruntime;
	/* Approximated virtual lag: */
	s64				vlag;
	/* 'Protected' deadline, to give out minimum quantums: */
	u64				vprot;
	u64				slice;
	/* ... */
};
```

| 字段 | 含义 |
| ---- | ---- |
| `vruntime` | 虚拟运行时间。权重越低的任务(越"不重要")虚拟时间走得越快,从而被更早地换下 |
| `deadline` | 虚拟截止时间,`vd = ve + slice / w`(见 `update_deadline()`) |
| `vlag` | 虚拟滞后,`V - v_i`。正数表示"欠跑",负数表示"跑多了" |
| `slice` | 请求的时间片,默认取 `sysctl_sched_base_slice`(700000 ns) |
| `run_node` | 挂在 `cfs_rq->tasks_timeline` 红黑树上的节点,**按 deadline 排序** |

### 2.2 `struct rq`:每 CPU 的运行队列

`kernel/sched/sched.h:1162`。开头的注释值得注意:

```c
struct rq {
	/*
	 * The following members are loaded together, without holding the
	 * rq->lock, in an extremely hot loop in update_sg_lb_stats()
	 * (called from pick_next_task()). To reduce cache pollution from
	 * this operation, they are placed together on this dedicated cache
	 * line. Even though some of them are frequently modified, they are
	 * loaded much more frequently than they are stored.
	 */
	unsigned int		nr_running;
	/* ... */
	struct task_struct __rcu	*donor;  /* Scheduling context */
	struct task_struct __rcu	*curr;   /* Execution context */
	struct task_struct	*idle;
```

**`donor` 与 `curr` 是两个概念**:`donor` 是"被选中要跑的任务"(调度上下文),`curr` 是"实际在 CPU 上跑的任务"(执行上下文)。开启 `CONFIG_SCHED_PROXY_EXEC` 时二者可以不同 —— 一个任务可以"代理"另一个被阻塞的任务去执行。

## 3. 核心流程

### 3.1 调度类的优先级由链接顺序决定

`include/asm-generic/vmlinux.lds.h:153`:

```c
#define SCHED_DATA				\
	STRUCT_ALIGN();				\
	__sched_class_highest = .;		\
	*(__stop_sched_class)			\
	*(__dl_sched_class)			\
	*(__rt_sched_class)			\
	*(__fair_sched_class)			\
	*(__ext_sched_class)			\
	*(__idle_sched_class)			\
	__sched_class_lowest = .;
```

`DEFINE_SCHED_CLASS(name)` 宏(`kernel/sched/sched.h:2852`)把每个类的实例放进 `__<name>_sched_class` 段,链接脚本按上表顺序排列,于是:

```c
#define sched_class_above(_a, _b)	((_a) < (_b))
#define for_each_class(class) \
	for_class_range(class, __sched_class_highest, __sched_class_lowest)
```

**地址越小优先级越高**。这就是为什么调度类的优先级不需要任何运行时注册 —— 链接器已经排好了。

### 3.2 `__schedule()` 的骨架

```mermaid
flowchart TD
    A["schedule()"] --> B["preempt_disable()"]
    B --> C["__schedule()"]
    C --> D["rq_lock() + smp_mb__after_spinlock()"]
    D --> E{"prev 状态非 0?"}
    E -->|"是"| F["try_to_block_task()<br/>dequeue prev"]
    E -->|"否"| G["prev 仍在队列上"]
    F --> H["pick_next_task()"]
    G --> H
    H --> I{"prev == next?"}
    I -->|"是"| J["解锁返回"]
    I -->|"否"| K["rq->curr = next"]
    K --> L["context_switch()"]
    L --> M["finish_task_switch()"]
    M --> N["prev 的 task_struct 若 TASK_DEAD<br/>put_task_struct()"]
```

`kernel/sched/core.c:7146`。

### 3.3 唤醒路径

```
try_to_wake_up()          kernel/sched/core.c:4293
  ├─ 持 p->pi_lock,匹配 state
  ├─ 若 p->on_rq && ttwu_runnable() → 直接返回
  ├─ p->__state = TASK_WAKING
  ├─ select_task_rq() 挑 CPU
  └─ ttwu_queue()
       ├─ ttwu_queue_wakelist() → 发 IPI 给目标 CPU
       └─ 或直接 ttwu_do_activate() → activate_task() 入队
```

`try_to_wake_up()` 里那一大堆 `smp_rmb()`/`smp_acquire__after_ctrl_dep()` 不是装饰 —— 它们与 `__schedule()` 里的 `smp_mb__after_spinlock()` 配对,解决"唤醒方与睡眠方同时操作 `p->state`"的经典竞态。注释里画了完整的 CPU0/CPU1/CPU2 时序图。

### 3.4 EEVDF 的三个量

EEVDF(Earliest Eligible Virtual Deadline First)在 6.6 取代了 CFS 的 `vruntime` 直接比较,引入了"资格"概念:

```
lag_i = V - v_i                    (V 是加权平均虚拟时间)
eligible_i := v_i <= V             (欠跑或刚好,才有资格)
vd_i = ve_i + r_i / w_i            (虚拟截止时间)
```

**选择规则**:在所有 eligible 的实体里,挑 `vd` 最小的那个。都不 eligible 时,挑 `v` 最小的。

`pick_eevdf()`(`kernel/sched/fair.c:1189`)就是这条规则的实现。

### 3.5 抢占的两个来源

| 来源 | 触发点 | 效果 |
| ---- | ------ | ---- |
| **时间片用完** | `sched_tick()` → `task_tick_fair()` → `entity_tick()` → `update_curr()` → `update_deadline()` | `resched_curr_lazy(rq)` |
| **唤醒更高优先级** | `try_to_wake_up()` → `ttwu_do_activate()` → `wakeup_preempt()` | `resched_curr(rq)` |

两者都只是**设置 `TIF_NEED_RESCHED` 标志**,真正的切换发生在下一次 `__schedule()` —— 也就是中断返回用户态时,或内核态显式调用 `schedule()` 时。

## 4. 关键代码走读

### 4.1 `__schedule()`:关中断之后的步骤

`kernel/sched/core.c:7146`

```c
static void __sched notrace __schedule(int sched_mode)
{
	struct task_struct *prev, *next;
	bool preempt = sched_mode > SM_NONE;
	bool is_switch = false;
	unsigned long *switch_count;
	unsigned long prev_state;
	struct rq_flags rf;
	struct rq *rq;
	int cpu;

	cpu = smp_processor_id();
	rq = cpu_rq(cpu);
	prev = rq->curr;

	schedule_debug(prev, preempt);
	/* ... */
	local_irq_disable();
	rcu_note_context_switch(preempt);

	rq_lock(rq, &rf);
	smp_mb__after_spinlock();
	/* ... */
	prev_state = READ_ONCE(prev->__state);
	if (sched_mode == SM_IDLE) {
		/* ... */
	} else if (!preempt && prev_state) {
		try_to_block_task(rq, prev, &prev_state, ...);
		switch_count = &prev->nvcsw;
	}

pick_again:
	next = pick_next_task(rq, &rf);
	rq->next_class = next->sched_class;
	/* ... */
	is_switch = prev != next;
	if (likely(is_switch)) {
		rq->nr_switches++;
		RCU_INIT_POINTER(rq->curr, next);
		++*switch_count;
		/* ... */
		rq = context_switch(rq, prev, next, &rf);
	} else {
		rq_unpin_lock(rq, &rf);
		__balance_callbacks(rq, NULL);
		hrtick_schedule_exit(rq);
		raw_spin_rq_unlock_irq(rq);
	}
}
```

几个关键点:

- **`prev_state = READ_ONCE(prev->__state)` 只读一次**,形成对后面 `deactivate_task()` 的控制依赖;
- **`switch_count` 的选择**:`nvcsw` 是自愿切换(主动睡眠),`nivcsw` 是非自愿(被抢占)—— 这两个计数就是 `/proc/<pid>/status` 里 `voluntary_ctxt_switches`/`nonvoluntary_ctxt_switches` 的来源;
- **`prev == next` 时不做 `context_switch()`**,直接解锁返回 —— 这是"pick 完发现还是自己"的快速路径。

### 4.2 `__pick_next_task()`:fastpath 与 class 遍历

`kernel/sched/core.c:6167`

```c
__pick_next_task(struct rq *rq, struct rq_flags *rf)
{
	const struct sched_class *class;
	struct task_struct *p;

	if (scx_enabled())
		goto restart;

	/*
	 * Optimization: we know that if all tasks are in the fair class we can
	 * call that function directly, but only if the @prev task wasn't of a
	 * higher scheduling class, because otherwise those lose the
	 * opportunity to pull in more work from other CPUs.
	 */
	if (likely(!sched_class_above(rq->donor->sched_class, &fair_sched_class) &&
		   rq->nr_running == rq->cfs.h_nr_queued)) {

		p = pick_task_fair(rq, rf);
		if (unlikely(p == RETRY_TASK))
			goto restart;

		if (!p)
			p = pick_task_idle(rq, rf);

		put_prev_set_next_task(rq, rq->donor, p);
		return p;
	}

restart:
	prev_balance(rq, rf);

	for_each_active_class(class) {
		p = class->pick_task(rq, rf);
		if (unlikely(p == RETRY_TASK))
			goto restart;
		if (p) {
			put_prev_set_next_task(rq, rq->donor, p);
			return p;
		}
	}

	BUG(); /* The idle class should always have a runnable task. */
}
```

**fastpath 的条件**:当前任务的调度类不高于 fair,且 `nr_running == cfs.h_nr_queued`(说明队列里全是 fair 任务)。此时直接调 `pick_task_fair()`,省掉整个 `for_each_active_class` 循环 —— 这是绝大多数系统的常态。

最后那句 `BUG()` 的注释很关键:**idle 类永远有人**,所以循环不可能跑空。

### 4.3 `context_switch()`:mm 切换的四种组合

`kernel/sched/core.c:5488`

```c
	/*
	 * kernel -> kernel   lazy + transfer active
	 *   user -> kernel   lazy + mmgrab_lazy_tlb() active
	 *
	 * kernel ->   user   switch + mmdrop_lazy_tlb() active
	 *   user ->   user   switch
	 */
	if (!next->mm) {				// to kernel
		enter_lazy_tlb(prev->active_mm, next);

		next->active_mm = prev->active_mm;
		if (prev->mm)				// from user
			mmgrab_lazy_tlb(prev->active_mm);
		else
			prev->active_mm = NULL;
	} else {					// to user
		membarrier_switch_mm(rq, prev->active_mm, next->mm);
		switch_mm_irqs_off(prev->active_mm, next->mm, next);
		lru_gen_use_mm(next->mm);

		if (!prev->mm) {			// from kernel
			rq->prev_mm = prev->active_mm;
			prev->active_mm = NULL;
		}
	}
	/* ... */
	switch_to(prev, next, prev);
	barrier();

	return finish_task_switch(prev);
```

这张表是理解内核线程开销的关键:**内核线程之间切换不换页表**(`lazy tlb`),只有涉及用户态时才调 `switch_mm_irqs_off()`。

`switch_to()` 是架构相关的宏,做完之后**栈已经换了**,所以后面的代码用的是 `next` 的栈 —— 这也是为什么 `barrier()` 必不可少。

### 4.4 `pick_eevdf()`:如何选下一个

`kernel/sched/fair.c:1189`

```c
static struct sched_entity *pick_eevdf(struct cfs_rq *cfs_rq, bool protect)
{
	struct rb_node *node = cfs_rq->tasks_timeline.rb_root.rb_node;
	struct sched_entity *se = __pick_first_entity(cfs_rq);
	struct sched_entity *curr = cfs_rq->curr;
	struct sched_entity *best = NULL;

	/* 只有一个实体时直接返回 */
	if (cfs_rq->h_nr_queued == 1)
		return curr && curr->on_rq ? curr : se;

	/* 保护 slice:当前任务刚跑起来,先别抢 */
	if (curr && protect && protect_slice(curr))
		return curr;

	/* 最左节点若 eligible,它就是答案 */
	if (se && entity_eligible(cfs_rq, se)) {
		best = se;
		goto found;
	}

	/* 堆搜索:左子树的 eligible 节点总是更优(deadline 更早) */
	while (node) {
		struct rb_node *left = node->rb_left;

		if (left && vruntime_eligible(cfs_rq,
					__node_2_se(left)->min_vruntime)) {
			node = left;
			continue;
		}

		se = __node_2_se(node);

		if (entity_eligible(cfs_rq, se)) {
			best = se;
			break;
		}

		node = node->rb_right;
	}
found:
	if (!best || (curr && entity_before(curr, best)))
		best = curr;

	return best;
}
```

红黑树**按 deadline 排序**,所以最左节点有最早的 deadline。但"deadline 最早"不等于"有资格" —— 如果它跑多了(负 lag),就该让别人先跑。于是需要一个树上的搜索:左子树里若有 eligible 的,一定比当前节点更优。

### 4.5 `place_entity()`:新任务的初始位置

`kernel/sched/fair.c:6388`。EEVDF 有两种放置策略:

```c
	if (sched_feat(PLACE_LAG) && nr_queued && se->vlag) {
		/* 策略 #1:保留 lag */
		/* ... 用加权平均的补偿公式放大 vlag ... */
	}
	/* ... */
	if (sched_feat(PLACE_DEADLINE_INITIAL) && nr_queued == 0) {
		/* 队列原本为空:把 deadline 放到 vruntime + slice */
		se->deadline = se->vruntime + vslice;
	}
```

那段注释用公式推导了"为什么加一个有 lag 的实体后,加权平均 V 会移动",并给出补偿系数 `(W + w_i) / W`。这是 EEVDF 里最数学的一部分。

### 4.6 `try_to_wake_up()`:为什么要那么多内存屏障

`kernel/sched/core.c:4293`。核心注释:

```
 * __schedule() (switch to task 'p')
 *   LOCK rq->lock			  smp_rmb();
 *   smp_mb__after_spinlock();
 *   STORE p->on_rq = 0			  LOAD p->on_cpu
 *
 * Pairs with the LOCK+smp_mb__after_spinlock() on rq->lock in
 * __schedule().  See the comment for smp_mb__after_spinlock().
```

三个字段的读取顺序是强约束的:

1. 先读 `p->__state`(决定要不要唤醒);
2. 再读 `p->on_rq`(决定要不要入队);
3. 再读 `p->on_cpu`(决定要不要等它下 CPU)。

顺序颠倒就会观察到"任务还在队列上但已经在别的 CPU 上跑"这种不可能的状态。代码里用 `smp_rmb()` + `smp_acquire__after_ctrl_dep()` 保证这个顺序。

### 4.7 `sched_tick()`:时间片的驱动

`kernel/sched/core.c:5796`

```c
void sched_tick(void)
{
	int cpu = smp_processor_id();
	struct rq *rq = cpu_rq(cpu);
	struct task_struct *curr, *donor;
	struct rq_flags rf;
	unsigned long hw_pressure;
	u64 resched_latency;

	/* ... */
	rq_lock(rq, &rf);
	curr = rq->curr;
	donor = rq->donor;

	psi_account_irqtime(rq, curr, NULL);

	update_rq_clock(rq);
	hw_pressure = arch_scale_hw_pressure(cpu_of(rq));
	update_hw_load_avg(rq_clock_task(rq), rq, hw_pressure);

	if (dynamic_preempt_lazy() && tif_test_bit(TIF_NEED_RESCHED_LAZY))
		resched_curr(rq);

	donor->sched_class->task_tick(rq, donor, 0);
	/* ... */
	calc_global_load_tick(rq);
	sched_core_tick(rq);
	scx_tick(rq);

	rq_unlock(rq, &rf);
	/* ... */
	if (!scx_switched_all()) {
		rq->idle_balance = idle_cpu(cpu);
		sched_balance_trigger(rq);
	}
}
```

`task_tick` 回调最终落到 `entity_tick()`(`kernel/sched/fair.c:6782`),它调 `update_curr()` 累加 `vruntime`,再由 `update_deadline()`(`kernel/sched/fair.c:1291`)判断是否该切:

```c
static bool update_deadline(struct cfs_rq *cfs_rq, struct sched_entity *se)
{
	if (vruntime_cmp(se->vruntime, "<", se->deadline))
		return false;

	if (!se->custom_slice)
		se->slice = sysctl_sched_base_slice;

	/*
	 * EEVDF: vd_i = ve_i + r_i / w_i
	 */
	se->deadline = se->vruntime + calc_delta_fair(se->slice, se);
	avg_vruntime(cfs_rq);

	return true;
}
```

`vruntime` 超过 `deadline` 就返回 true,调用方 `resched_curr_lazy()`。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_SCHED_CLASS_EXT` | 启用 `SCHED_EXT`,允许 BPF 实现调度器 | `ext_sched_class` 插入到 fair 之后 |
| `CONFIG_SCHED_CORE` | SMT 核心调度(cookie 机制) | `pick_next_task()` 走 core-wide 路径 |
| `CONFIG_SCHED_PROXY_EXEC` | 允许被阻塞的任务"代理"执行 | `rq->donor` 与 `rq->curr` 分离 |
| `CONFIG_FAIR_GROUP_SCHED` | CPU cgroup | `cfs_rq` 形成层级 |
| `CONFIG_PREEMPT` / `CONFIG_PREEMPT_VOLUNTARY` / `CONFIG_PREEMPT_LAZY` | 抢占模式 | `resched_curr()` vs `resched_curr_lazy()` |
| `CONFIG_SCHED_HRTICK` | 高精度 tick,精确到 slice | `entity_tick()` 的 `queued` 分支 |
| `CONFIG_UCLAMP_TASK` | 每任务的 utilization clamp | `sched_class::uclamp_enabled` |
| `sysctl_sched_base_slice` | 基础时间片,默认 700000 ns | `kernel/sched/fair.c:85` |
| `sched_feat` | 运行时开关(`/sys/kernel/debug/sched_features`) | `kernel/sched/features.h` |

### 5.1 `sched_feat` 清单(节选)

`kernel/sched/features.h`:

| 特性 | 默认 | 作用 |
| ---- | ---- | ---- |
| `PLACE_LAG` | on | 入队时保留 lag |
| `PLACE_DEADLINE_INITIAL` | on | 空队列入队时重置 deadline |
| `PLACE_REL_DEADLINE` | on | 相对 deadline 放置 |
| `RUN_TO_PARITY` | on | 跑到 lag 归零 |
| `PREEMPT_SHORT` | on | 短任务可以抢占长任务 |
| `PICK_BUDDY` | on | 优先选 `cfs_rq->next`(cache 热度) |
| `DELAY_DEQUEUE` | on | 延迟出队,减少负 lag |
| `DELAY_ZERO` | on | 延迟期间 lag 不超过 0 |
| `WAKEUP_PREEMPTION` | on | 唤醒时允许抢占 |
| `HRTICK` | on(有 hrtick 时) | 用 hrtimer 精确控制 slice |
| `TTWU_QUEUE` | on(SMP) | 通过 IPI 把任务送到目标 CPU 的队列 |
| `SIS_UTIL` | on | 选 idle CPU 时考虑 utilization |

## 6. 与其他模块的交互

- **进程管理**:[04-process.md](./04-process.md) 的 `sched_fork()`/`wake_up_new_task()`/`do_task_dead()` 是调度器与进程生命周期的三个接口。
- **时间子系统**:`sched_tick()` 由 tick 层调用;`sched_clock()` 提供单调时钟;`hrtick` 用 hrtimer 做精确抢占。
- **CPU hotplug**:`stop_sched_class` 的停机任务由 hotplug 框架使用;`rq_online`/`rq_offline` 回调处理 CPU 上下线。
- **负载均衡**:`kernel/sched/fair.c` 的 `sched_balance_*` 系列函数在 `sched_tick()` 末尾触发,或由 idle CPU 主动拉取。
- **cgroup**:`CONFIG_FAIR_GROUP_SCHED` 让 `cfs_rq` 形成层级,`cpu.shares`/`cpu.weight` 通过 `reweight_entity()` 生效。
- **cpufreq**:`kernel/sched/cpufreq_schedutil.c` 根据 PELT 的 utilization 申请频率。
- **启动流程**:`rest_init()` 里 `schedule_preempt_disabled()` 是第一次调度,详见 [03-init.md](../boot/03-init.md)。
- **构建系统**:调度类的优先级由链接脚本 `SCHED_DATA` 排定,详见 [01-build.md](../build/01-build.md)。

## 7. 参考资料

- `Documentation/scheduler/sched-design-CFS.rst` —— CFS/EEVDF 的设计说明
- `Documentation/scheduler/sched-eevdf.rst` —— EEVDF 的原理
- `Documentation/scheduler/sched-bwc.rst` —— CFS 带宽控制
- `Documentation/scheduler/sched-rt-group.rst` —— RT 组调度
- `Documentation/scheduler/sched-ext.rst` —— SCHED_EXT
- 相关文档:
  - [04-process.md](./04-process.md) —— 进程管理:`task_struct` 的生命周期
  - [03-init.md](../boot/03-init.md) —— 第一次调度发生在哪里
  - [62-kthread.md](./62-kthread.md) —— `TASK_PARKED` 与 per-CPU 内核线程、idle 任务如何复用调度器
