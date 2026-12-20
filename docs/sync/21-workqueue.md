# 21 工作队列:cmwq 与延迟执行

> **对应源码**:`kernel/workqueue.c`、`include/linux/workqueue.h`、`include/linux/workqueue_types.h`、`kernel/workqueue_internal.h`
> **内核版本**:v7.3.9

## 1. 概述

工作队列(workqueue)是内核里最常用的**异步执行**机制:把一个函数挂到队列上,由内核线程(`kworker`)在进程上下文中执行。与软中断/tasklet 不同,workqueue 的回调**可以睡眠**,因此适合绝大多数需要分配内存、拿 mutex、等待 I/O 的延迟工作。

现代 workqueue 是 **Concurrency Managed Workqueue(cmwq)**:用户看到的是"工作队列",底层由共享的 **worker pool** 提供执行上下文,并按需自动增减 worker 数量。它解决了旧实现"每个 workqueue 一个线程、并发度不可控、线程数爆炸"的问题,同时保持 API 兼容。

入口是 `alloc_workqueue()` 创建队列、`queue_work()` 排队、`flush_work()`/`cancel_work_sync()` 等待或取消;核心实现都在 `kernel/workqueue.c`。

## 2. 关键数据结构

### 2.1 `struct work_struct`:一个工作项

`include/linux/workqueue_types.h:16`:

```c
struct work_struct {
	atomic_long_t data;
	struct list_head entry;
	work_func_t func;
#ifdef CONFIG_LOCKDEP
	struct lockdep_map lockdep_map;
#endif
};
```

`func` 是 `void (*)(struct work_struct *)`。**一个 `work_struct` 只能挂在一个队列上**;同一个 `work` 重复 `queue_work()` 会被 `WORK_STRUCT_PENDING_BIT` 挡住。

### 2.2 `work->data`:一个字里塞下状态与归属

`include/linux/workqueue.h:20-75` 定义了 `data` 的位域:

```text
低 4~5 位:WORK_STRUCT_PENDING / INACTIVE / PWQ / LINKED / (STATIC)
中间 4 位:flush 颜色(WORK_STRUCT_COLOR_BITS = 4)
高位:pwq 指针(在队列上时)或 pool ID + disable 深度 + OFFQ 标志(离队时)
```

- `WORK_STRUCT_PENDING`:已排队或正在执行;
- `WORK_STRUCT_PWQ`:`data` 高位指向 `pool_workqueue`;
- `WORK_STRUCT_LINKED`:后面还挂着 barrier 工作(flush 用);
- `WORK_STRUCT_INACTIVE`:因 `max_active` 限制暂时未被激活;
- `WORK_STRUCT_STATIC`:静态初始化(debugobjects 用)。

离队时高位编码 `pool_id`、`disable` 计数和 `WORK_OFFQ_BH`(最后所在的是 BH 队列),这样 `get_work_pool()` 能在没有锁的情况下知道它上次属于哪个 pool。

### 2.3 `struct delayed_work` / `struct rcu_work`:两种扩展

`include/linux/workqueue.h:114`:

```c
struct delayed_work {
	struct work_struct work;
	struct timer_list timer;

	/* target workqueue and CPU ->timer uses to queue ->work */
	struct workqueue_struct *wq;
	int cpu;
};
```

`queue_delayed_work()` 先起定时器,到期后由 `delayed_work_timer_fn()` 调 `__queue_work()`。

`include/linux/workqueue.h:123`:

```c
struct rcu_work {
	struct work_struct work;
	struct rcu_head rcu;

	/* target workqueue ->rcu uses to queue ->work */
	struct workqueue_struct *wq;
};
```

`queue_rcu_work()` 先 `call_rcu_hurry()`,宽限期结束后在 `rcu_work_rcufn()`(`kernel/workqueue.c:2722`)里把 `work` 排到目标队列。

### 2.4 `struct workqueue_struct`:用户可见的队列

`kernel/workqueue.c:351`(节选):

```c
struct workqueue_struct {
	struct list_head	pwqs;		/* WR: all pwqs of this wq */
	struct list_head	list;		/* PR: list of all workqueues */

	struct mutex		mutex;		/* protects this wq */
	int			work_color;	/* WQ: current work color */
	int			flush_color;	/* WQ: current flush color */
	atomic_t		nr_pwqs_to_flush;
	struct wq_flusher	*first_flusher;
	struct list_head	flusher_queue;
	struct list_head	flusher_overflow;

	struct list_head	maydays;	/* MD: pwqs requesting rescue */
	struct worker		*rescuer;	/* MD: rescue worker */

	int			nr_drainers;	/* WQ: drain in progress */

	int			max_active;	/* WO: max active works */
	int			min_active;	/* WO: min active works */
	int			saved_max_active;
	int			saved_min_active;

	struct workqueue_attrs	*attrs;
	struct pool_workqueue __rcu *dfl_pwq;

	unsigned int		flags ____cacheline_aligned; /* WQ: WQ_* flags */
	struct pool_workqueue __rcu * __percpu *cpu_pwq;
	struct wq_node_nr_active *node_nr_active[];
};
```

- `cpu_pwq`:per-CPU 的 `pool_workqueue` 指针,排队时按目标 CPU 取;
- `max_active` / `min_active`:该队列允许的最大/最小并发执行数;
- `flags`:`WQ_*` 标志,见 §2.7;
- `rescuer`:`WQ_MEM_RECLAIM` 队列专属的救援线程。

### 2.5 `struct worker_pool`:共享的执行池

`kernel/workqueue.c:195`(节选):

```c
struct worker_pool {
	raw_spinlock_t		lock;		/* the pool lock */
	int			cpu;		/* I: the associated cpu */
	int			node;		/* I: the associated node ID */
	int			id;		/* I: pool ID */
	unsigned int		flags;		/* L: flags */

	unsigned long		last_progress_ts;
	bool			cpu_stall;

	int			nr_running;

	struct list_head	worklist;	/* L: list of pending works */

	int			nr_workers;	/* L: total number of workers */
	int			nr_idle;	/* L: currently idle workers */

	struct list_head	idle_list;	/* L: list of idle workers */
	struct timer_list	idle_timer;	/* L: worker idle timeout */
	struct work_struct      idle_cull_work;
	struct timer_list	mayday_timer;	/* L: SOS timer for workers */

	DECLARE_HASHTABLE(busy_hash, BUSY_WORKER_HASH_ORDER);
	struct worker		*manager;	/* L: purely informational */
	struct worker		*last_woken_worker;
	struct list_head	workers;	/* A: attached workers */

	struct ida		worker_ida;
	struct workqueue_attrs	*attrs;		/* I: worker attributes */
	struct hlist_node	hash_node;	/* PL: unbound_pool_hash node */
	int			refcnt;		/* PL: refcnt for unbound pools */
	struct rcu_head		rcu;
};
```

每个 CPU 有两个标准 pool(normal 与 highpri),由 `NR_STD_WORKER_POOLS = 2`(`kernel/workqueue.c:107`)定义;unbound 队列按 `attrs` 哈希到动态创建的 pool。

`flags` 取值(`kernel/workqueue.c:82-86`):

- `POOL_BH`:这是 BH(软中断)pool;
- `POOL_MANAGER_ACTIVE`:已有 worker 在充当 manager;
- `POOL_DISASSOCIATED`:CPU 已下线,pool 与 CPU 解除关联;
- `POOL_BH_DRAINING`:CPU 下线后正在排空 BH 工作。

### 2.6 `struct pool_workqueue` 与 `struct worker`

`struct pool_workqueue`(`kernel/workqueue.c:271`)是"队列 × pool"的连接件:

```c
struct pool_workqueue {
	struct worker_pool	*pool;
	struct workqueue_struct *wq;
	int			work_color;	/* L: current color */
	int			flush_color;	/* L: flushing color */
	int			refcnt;		/* L: reference count */
	int			nr_in_flight[WORK_NR_COLORS];
	bool			plugged;	/* L: execution suspended */

	int			nr_active;	/* L: nr of active works */
	struct list_head	inactive_works;	/* L: inactive works */
	struct list_head	pending_node;
	struct list_head	pwqs_node;
	struct list_head	mayday_node;
	struct work_struct	mayday_cursor;
	u64			stats[PWQ_NR_STATS];

	struct kthread_work	release_work;
	struct rcu_head		rcu;
} __aligned(1 << WORK_STRUCT_PWQ_SHIFT);
```

- `nr_active`:当前正在执行的工作数,**不能超过 `wq->max_active`**;
- `inactive_works`:超过 `max_active` 后暂存的工作,等有名额再激活;
- `nr_in_flight[WORK_NR_COLORS]`:按颜色统计在途工作,flush 依赖它;
- `pending_node`:挂在 `wq_node_nr_active->pending_pwqs` 上,用于 unbound 队列的按 NUMA 节点配额;
- `__aligned(...)`:因为 `work->data` 高位要直接存 `pwq` 指针,`pwq` 必须按标志位数对齐。

`struct worker`(`kernel/workqueue_internal.h:24`):

```c
struct worker {
	/* on idle list while idle, on busy hash table while busy */
	union {
		struct list_head	entry;	/* L: while idle */
		struct hlist_node	hentry;	/* L: while busy */
	};

	struct work_struct	*current_work;
	work_func_t		current_func;
	struct pool_workqueue	*current_pwq;
	u64			current_at;
	unsigned long		current_start;
	unsigned int		current_color;

	int			sleeping;	/* S: is worker sleeping? */

	work_func_t		last_func;

	struct list_head	scheduled;	/* L: scheduled works */

	struct task_struct	*task;		/* I: worker task */
	struct worker_pool	*pool;		/* A: the associated pool */
	struct list_head	node;

	unsigned long		last_active;
	unsigned int		flags;		/* L: flags */
	int			id;

	char			desc[WORKER_DESC_LEN];

	struct workqueue_struct	*rescue_wq;	/* I: the workqueue to rescue */
};
```

`flags`(`kernel/workqueue.c:88-99`):

- `WORKER_DIE`:该 worker 应该退出;
- `WORKER_IDLE`:在 `idle_list` 上;
- `WORKER_PREP`:刚被唤醒,还没开始处理;
- `WORKER_CPU_INTENSIVE`:正在执行 CPU 密集型工作,不参与并发管理;
- `WORKER_UNBOUND`:不绑定 CPU;
- `WORKER_REBOUND`:CPU 重新上线后被重新绑定;
- `WORKER_NOT_RUNNING` = `PREP | CPU_INTENSIVE | UNBOUND | REBOUND`,这些状态都不计入 `nr_running`。

### 2.7 `WQ_*` 标志与系统队列

`include/linux/workqueue.h:371-421`:

| 标志 | 含义 |
| ---- | ---- |
| `WQ_BH` | 在软中断上下文执行(`bh_worker_pools`) |
| `WQ_UNBOUND` | 不绑定 CPU,由 unbound pool 服务 |
| `WQ_FREEZABLE` | 系统休眠时冻结 |
| `WQ_MEM_RECLAIM` | 可能在内存回收路径使用,配 rescuer |
| `WQ_HIGHPRI` | 使用高优先级 pool(nice = -20) |
| `WQ_CPU_INTENSIVE` | 不参与并发管理 |
| `WQ_SYSFS` | 在 sysfs 中可见 |
| `WQ_POWER_EFFICIENT` | 默认 per-CPU,`workqueue.power_efficient` 时转 unbound |
| `WQ_PERCPU` | 显式绑定 CPU |
| `__WQ_ORDERED` | 内部:有序队列(`max_active = 1` 的 unbound) |
| `__WQ_DRAINING` / `__WQ_DESTROYING` | 内部:正在排空/销毁 |

`alloc_ordered_workqueue()`(`include/linux/workqueue.h:597`)就是:

```c
#define alloc_ordered_workqueue(fmt, flags, args...)			\
	alloc_workqueue(fmt, WQ_UNBOUND | __WQ_ORDERED | (flags), 1, ##args)
```

系统预定义队列(`include/linux/workqueue.h:465-475`,创建于 `kernel/workqueue.c:8243-8258`):

| 队列 | 标志 | 用途 |
| ---- | ---- | ---- |
| `system_wq` | `WQ_PERCPU`,已弃用 | 兼容旧代码,新代码用 `system_percpu_wq` |
| `system_percpu_wq` | `WQ_PERCPU` | `schedule_work()` 默认队列 |
| `system_highpri_wq` | `WQ_HIGHPRI \| WQ_PERCPU` | 高优先级工作 |
| `system_long_wq` | `WQ_PERCPU` | 长时间运行的工作 |
| `system_unbound_wq` | `WQ_UNBOUND`,已弃用 | 兼容旧代码 |
| `system_dfl_wq` | `WQ_UNBOUND` | 默认 unbound 队列 |
| `system_freezable_wq` | `WQ_FREEZABLE \| WQ_PERCPU` | 休眠时冻结 |
| `system_power_efficient_wq` | `WQ_POWER_EFFICIENT \| WQ_PERCPU` | 省电优先 |
| `system_bh_wq` | `WQ_BH \| WQ_PERCPU` | 软中断上下文执行 |
| `system_bh_highpri_wq` | `WQ_BH \| WQ_HIGHPRI \| WQ_PERCPU` | 高优先级 BH 工作 |

### 2.8 `struct wq_node_nr_active`:unbound 队列的 NUMA 配额

`kernel/workqueue.c:340`:

```c
struct wq_node_nr_active {
	int			max;		/* per-node max_active */
	atomic_t		nr;		/* per-node nr_active */
	raw_spinlock_t		lock;		/* nests inside pool locks */
	struct list_head	pending_pwqs;	/* LN: pwqs with inactive works */
};
```

unbound 队列的 `max_active` 作用于整个系统;为了避免跨 NUMA 的共享计数器成为瓶颈,实际按节点拆分,每个节点有独立的 `max`/`nr`。`pwq_tryinc_nr_active()`(`kernel/workqueue.c:1780`)先无锁尝试 `tryinc_node_nr_active()`,失败再排队到 `pending_pwqs`。

## 3. 核心流程

### 3.1 一次 `queue_work()` 的完整路径

```mermaid
flowchart TD
    A[queue_work] --> B[queue_work_on WORK_CPU_UNBOUND]
    B --> C[local_irq_save]
    C --> D{test_and_set_bit PENDING 成功?}
    D -- 否 --> E[已在队列上,返回 false]
    D -- 是 --> F[__queue_work]
    F --> G[rcu_read_lock]
    G --> H[选 pwq:per-CPU 或 unbound]
    H --> I[get_work_pool 检查上次所在 pool]
    I --> J{work 正在别的 pool 执行?}
    J -- 是 --> K[改排到那个 pool,保证不重入]
    J -- 否 --> L[raw_spin_lock pool->lock]
    K --> L
    L --> M[pwq->nr_in_flight 颜色计数++]
    M --> N{nr_active < max_active?}
    N -- 是 --> O[insert_work 到 pool->worklist]
    N -- 否 --> P[标记 INACTIVE,挂到 inactive_works]
    O --> Q[kick_pool 唤醒空闲 worker]
    P --> R[释放锁,返回]
    Q --> R
```

关键点:

- `PENDING` 位的 `test_and_set_bit()` 在关中断下完成,保证"排队"和"设置 PENDING"是原子的;
- `rcu_read_lock()` 保护 `pwq` 指针的读取,因为 `cpu_pwq` 可能被 `apply_workqueue_attrs()` 替换;
- 若 `work` 上次在别的 pool 执行,这次必须排到同一个 pool,否则同一个 `work` 可能被两个 worker 同时执行(见 `__queue_work()` 中 `find_worker_executing_work()` 的处理);
- `max_active` 满了不丢工作,而是挂到 `inactive_works`,等 `pwq_activate_first_inactive()` 有名额时再激活。

### 3.2 并发管理:worker 的创建与回收

```mermaid
flowchart TD
    A[worker_thread 被唤醒] --> B[need_more_worker?]
    B -- 否 --> C[worker_enter_idle 睡眠]
    B -- 是 --> D{may_start_working?}
    D -- 是 --> E[处理 worklist]
    D -- 否 --> F[manage_workers]
    F --> G[maybe_create_worker]
    G --> H[create_worker: kthread_run]
    H --> I{创建成功?}
    I -- 是 --> E
    I -- 否 --> J[等 CREATE_COOLDOWN 重试]
    J --> G
    E --> K{keep_working?}
    K -- 是 --> E
    K -- 否 --> C
    C --> L[idle_timer 超时]
    L --> M{too_many_workers?}
    M -- 是 --> N[销毁多余 worker]
    M -- 否 --> C
```

三个判断函数(`kernel/workqueue.c:952-979`):

```c
static bool need_more_worker(struct worker_pool *pool)
{
	return !list_empty(&pool->worklist) && !pool->nr_running;
}

static bool may_start_working(struct worker_pool *pool)
{
	return pool->nr_idle;
}

static bool keep_working(struct worker_pool *pool)
{
	return !list_empty(&pool->worklist) && (pool->nr_running <= 1);
}
```

- `need_more_worker`:有活但没人跑 → 需要唤醒/创建;
- `may_start_working`:有空闲 worker → 可以直接开工;
- `keep_working`:当前 worker 是否应该继续处理下一个(避免一个 worker 独占所有工作,同时保证至少有一个在跑)。

`manage_workers()`(`kernel/workqueue.c:3263`)保证每个 pool 同时只有一个 manager:

```c
static bool manage_workers(struct worker *worker)
{
	struct worker_pool *pool = worker->pool;

	if (pool->flags & POOL_MANAGER_ACTIVE)
		return false;

	pool->flags |= POOL_MANAGER_ACTIVE;
	pool->manager = worker;

	maybe_create_worker(pool);

	pool->manager = NULL;
	pool->flags &= ~POOL_MANAGER_ACTIVE;
	rcuwait_wake_up(&manager_wait);
	return true;
}
```

`maybe_create_worker()`(`kernel/workqueue.c:3176`)在创建失败时启动 `mayday_timer`,超时后由 rescuer 接手,避免内存不足时死锁。

### 3.3 `worker_thread()`:主循环

`kernel/workqueue.c:3515`(节选):

```c
static int worker_thread(void *__worker)
{
	struct worker *worker = __worker;
	struct worker_pool *pool = worker->pool;

	set_pf_worker(true);
woke_up:
	raw_spin_lock_irq(&pool->lock);

	if (unlikely(worker->flags & WORKER_DIE)) {
		raw_spin_unlock_irq(&pool->lock);
		set_pf_worker(false);
		worker->pool = NULL;
		ida_free(&pool->worker_ida, worker->id);
		return 0;
	}

	worker_leave_idle(worker);
recheck:
	if (!need_more_worker(pool))
		goto sleep;

	if (unlikely(!may_start_working(pool)) && manage_workers(worker))
		goto recheck;

	WARN_ON_ONCE(!list_empty(&worker->scheduled));

	worker_clr_flags(worker, WORKER_PREP | WORKER_REBOUND);

	do {
		struct work_struct *work =
			list_first_entry(&pool->worklist,
					 struct work_struct, entry);

		if (assign_work(work, worker, NULL))
			process_scheduled_works(worker);
	} while (keep_working(pool));

	worker_set_flags(worker, WORKER_PREP);
sleep:
	worker_enter_idle(worker);
	__set_current_state(TASK_IDLE);
	raw_spin_unlock_irq(&pool->lock);
	schedule();
	goto woke_up;
}
```

- 睡眠前必须**先设置 `TASK_IDLE` 再释放 `pool->lock`**,否则会丢失唤醒;
- `assign_work()`(`kernel/workqueue.c:1203`)把 `work` 从 `pool->worklist` 摘下,挂到 `worker->scheduled`,并处理"同一个 work 已被别的 worker 执行"的冲突;
- `process_scheduled_works()` 逐个调用 `process_one_work()`。

### 3.4 `process_one_work()`:执行单个工作

`kernel/workqueue.c:3295`(节选):

```c
static void process_one_work(struct worker *worker, struct work_struct *work)
	__releases(&pool->lock)
	__acquires(&pool->lock)
{
	struct pool_workqueue *pwq = get_work_pwq(work);
	struct worker_pool *pool = worker->pool;
	struct task_struct *wake_task = NULL;
	unsigned long work_data;
	int lockdep_start_depth, rcu_start_depth;
	bool bh_draining = pool->flags & POOL_BH_DRAINING;

	/* ensure we're on the correct CPU */
	WARN_ON_ONCE(!(pool->flags & POOL_DISASSOCIATED) &&
		     raw_smp_processor_id() != pool->cpu);

	/* claim and dequeue */
	debug_work_deactivate(work);
	hash_add(pool->busy_hash, &worker->hentry, (unsigned long)work);
	worker->current_work = work;
	worker->current_func = work->func;
	worker->current_pwq = pwq;
	work_data = *work_data_bits(work);
	worker->current_color = get_work_color(work_data);

	strscpy(worker->desc, pwq->wq->name, WORKER_DESC_LEN);

	list_del_init(&work->entry);

	if (unlikely(pwq->wq->flags & WQ_CPU_INTENSIVE))
		worker_set_flags(worker, WORKER_CPU_INTENSIVE);

	kick_pool_pick(pool, &wake_task);

	set_work_pool_and_clear_pending(work, pool->id, pool_offq_flags(pool));

	pwq->stats[PWQ_STAT_STARTED]++;

	rcu_read_lock();
	raw_spin_unlock_irq(&pool->lock);
	if (wake_task)
		wake_up_process(wake_task);
	rcu_read_unlock();

	rcu_start_depth = rcu_preempt_depth();
	lockdep_start_depth = lockdep_depth(current);
	if (!bh_draining)
		lock_map_acquire(pwq->wq->lockdep_map);
	lock_map_acquire(&lockdep_map);

	lockdep_invariant_state(true);
	trace_workqueue_execute_start(work);
	worker->current_func(work);
	trace_workqueue_execute_end(work, worker->current_func);

	lock_map_release(&lockdep_map);
	if (!bh_draining)
		lock_map_release(pwq->wq->lockdep_map);

	if (unlikely((worker->task && in_atomic()) ||
		     lockdep_depth(current) != lockdep_start_depth ||
		     rcu_preempt_depth() != rcu_start_depth)) {
		pr_err("BUG: workqueue leaked atomic, lock or RCU: %s[%d]\n"
		       "     preempt=0x%08x lock=%d->%d RCU=%d->%d workfn=%ps\n",
		       current->comm, task_pid_nr(current), preempt_count(),
		       lockdep_start_depth, lockdep_depth(current),
		       rcu_start_depth, rcu_preempt_depth(),
		       worker->current_func);
		debug_show_held_locks(current);
		dump_stack();
	}

	if (worker->task)
		cond_resched();

	raw_spin_lock_irq(&pool->lock);
	pwq->stats[PWQ_STAT_COMPLETED]++;
	worker_clr_flags(worker, WORKER_CPU_INTENSIVE);
	worker->last_func = worker->current_func;

	hash_del(&worker->hentry);
	worker->current_work = NULL;
	worker->current_func = NULL;
	worker->current_pwq = NULL;
	worker->current_color = INT_MAX;

	pwq_dec_nr_in_flight(pwq, work_data);
}
```

要点:

- **执行前必须释放 `pool->lock`**,否则工作函数里再排队会造成死锁;`__releases/__acquires` 注释明确了这一点;
- `set_work_pool_and_clear_pending()` 是**最后一步**更新 `work->data`,保证"清 PENDING"和"记录 pool"在锁内原子完成;
- 执行前后比较 `lockdep_depth` 和 `rcu_preempt_depth`,发现泄漏就打印 `BUG: workqueue leaked atomic, lock or RCU`;
- `pwq_dec_nr_in_flight()` 递减颜色计数,并可能唤醒 flush 等待者或激活 `inactive_works`。

### 3.5 `max_active` 与 `inactive_works`

`__queue_work()`(`kernel/workqueue.c:2331`)中的核心片段:

```c
	pwq->nr_in_flight[pwq->work_color]++;
	work_flags = work_color_to_flags(pwq->work_color);

	/*
	 * Limit the number of concurrently active work items to max_active.
	 * @work must also queue behind existing inactive work items to maintain
	 * ordering when max_active changes.
	 */
	if (list_empty(&pwq->inactive_works) && pwq_tryinc_nr_active(pwq, false)) {
		if (list_empty(&pool->worklist))
			pool->last_progress_ts = jiffies;

		trace_workqueue_activate_work(work);
		insert_work(pwq, work, &pool->worklist, work_flags);
		kick_pool_pick(pool, &wake_task);
	} else {
		work_flags |= WORK_STRUCT_INACTIVE;
		insert_work(pwq, work, &pwq->inactive_works, work_flags);
	}
```

- `list_empty(&pwq->inactive_works)` 这个条件保证**顺序**:一旦有工作在等名额,新来的也必须排在它后面,不能插队;
- `pwq_tryinc_nr_active()` 对 per-CPU pool 只比较 `pwq->nr_active < wq->max_active`;对 unbound pool 则要经过 `wq_node_nr_active` 的按节点配额;
- `wq_adjust_max_active()`(`kernel/workqueue.c:5845`)在 `max_active` 变化(冻结/解冻、`workqueue_set_max_active()`)时,轮询所有 `pwq` 激活 `inactive_works`。

### 3.6 `flush_workqueue()`:颜色机制

```mermaid
flowchart TD
    A[__flush_workqueue] --> B[mutex_lock wq->mutex]
    B --> C{颜色空间未满?}
    C -- 是 --> D[成为 first_flusher,取当前 work_color]
    C -- 否 --> E[挂到 flusher_overflow]
    D --> F[flush_workqueue_prep_pwqs]
    F --> G{有在途工作?}
    G -- 否 --> H[无事可做,直接完成]
    G -- 是 --> I[每个 pwq 设 flush_color,nr_pwqs_to_flush++]
    I --> J[wait_for_completion]
    J --> K[逐级推进 flush_color,唤醒下一个 flusher]
    K --> L{还有 overflow?}
    L -- 是 --> K
    L -- 否 --> M[完成]
```

`__flush_workqueue()`(`kernel/workqueue.c:4151`)的核心:

```c
	next_color = work_next_color(wq->work_color);

	if (next_color != wq->flush_color) {
		WARN_ON_ONCE(!list_empty(&wq->flusher_overflow));
		this_flusher.flush_color = wq->work_color;
		wq->work_color = next_color;

		if (!wq->first_flusher) {
			wq->first_flusher = &this_flusher;

			if (!flush_workqueue_prep_pwqs(wq, wq->flush_color,
						       wq->work_color)) {
				wq->flush_color = next_color;
				wq->first_flusher = NULL;
				goto out_unlock;
			}
		} else {
			list_add_tail(&this_flusher.list, &wq->flusher_queue);
			flush_workqueue_prep_pwqs(wq, -1, wq->work_color);
		}
	} else {
		list_add_tail(&this_flusher.list, &wq->flusher_overflow);
	}
```

颜色机制的作用:

- 每个队列有 `WORK_NR_COLORS = 16` 种颜色(`include/linux/workqueue.h:89`);
- 排队时 `pwq->work_color` 递增,执行时按颜色统计 `nr_in_flight[]`;
- flush 时记录"当前颜色",只有该颜色及更早颜色的工作全部完成,`pwq->flush_color` 才清空;
- 颜色空间用完(16 个并发 flush)时,新 flusher 挂到 `flusher_overflow`,等前面的完成再推进。

`flush_work()`(`kernel/workqueue.c:4476`)只针对单个 `work`:通过 `start_flush_work()`(`:4356`)在目标 `work` 后面插一个 `wq_barrier`,等它执行完成。若目标 `work` 正在执行,barrier 被挂到该 worker 的 `scheduled` 链表,保证在其后执行。

### 3.7 `cancel_work_sync()`:取消并等待

`kernel/workqueue.c:4613`:

```c
bool cancel_work_sync(struct work_struct *work)
{
	return __cancel_work_sync(work, 0);
}
```

`__cancel_work_sync()`(`:4562`):

```c
static bool __cancel_work_sync(struct work_struct *work, u32 cflags)
{
	bool ret;

	ret = __cancel_work(work, cflags | WORK_CANCEL_DISABLE);

	if (*work_data_bits(work) & WORK_OFFQ_BH)
		WARN_ON_ONCE(in_hardirq());
	else
		might_sleep();

	if (wq_online)
		__flush_work(work, true);

	if (!(cflags & WORK_CANCEL_DISABLE))
		enable_work(work);

	return ret;
}
```

流程:

1. `__cancel_work()` → `work_grab_pending()` → `try_to_grab_pending()`:抢 `PENDING` 位,若工作在 `worklist`/`inactive_works` 上就摘下来,若在定时器上就 `timer_delete()`;
2. 临时 `disable` 该 `work`,防止取消过程中被别人重新排队;
3. `__flush_work(work, true)`:若它正在执行,等它跑完;
4. `enable_work()` 恢复可排队状态。

**注意**:`cancel_work_sync()` 只能保证"返回时没有在执行",**不能**阻止之后被重新排队;调用者需要自己保证不再有并发的 `queue_work()`。

### 3.8 rescuer:`WQ_MEM_RECLAIM` 的保底机制

`rescuer_thread()`(`kernel/workqueue.c:3666`)是每个 `WQ_MEM_RECLAIM` 队列专属的内核线程:

- 它不参与并发管理(`WORKER_NOT_RUNNING` 常开);
- 当 pool 的 worker 创建失败(`maybe_create_worker()` 超时)时,`mayday_timer` 触发,把需要救援的 `pwq` 挂到 `wq->maydays`,唤醒 rescuer;
- rescuer 直接处理该 `pwq` 上的工作,保证内存回收路径能前进,避免"分配不到内存 → 创建不了 worker → 无法回收内存"的死锁。

### 3.9 BH 工作队列:在软中断里执行

`WQ_BH` 队列(`kernel/workqueue.c:3815`)由 `workqueue_softirq_action()` 驱动,而它被 `tasklet_action()`/`tasklet_hi_action()`(`kernel/softirq.c:988`、`:994`)调用:

```c
void workqueue_softirq_action(bool highpri)
{
	struct worker_pool *pool =
		&per_cpu(bh_worker_pools, smp_processor_id())[highpri];
	if (need_more_worker(pool))
		bh_worker(list_first_entry(&pool->workers, struct worker, node));
}
```

`bh_worker()`(`kernel/workqueue.c:3766`)与 `worker_thread()` 结构相同,但:

- 每类 BH pool 只有**一个伪 worker**,代表软中断执行上下文;
- 用 `BH_WORKER_RESTARTS` 和 `BH_WORKER_JIFFIES` 限制单次处理量,避免长时间占用软中断;
- 不参与 `max_active` 管理(BH 队列的 `max_active = INT_MAX`,`kernel/workqueue.c:5957`)。

## 4. 关键代码走读

### 4.1 `kernel/workqueue.c:2331(__queue_work)`:排队主逻辑

```c
static void __queue_work(int cpu, struct workqueue_struct *wq,
			 struct work_struct *work)
{
	struct pool_workqueue *pwq;
	struct worker_pool *last_pool, *pool;
	struct task_struct *wake_task = NULL;
	unsigned int work_flags;
	unsigned int req_cpu = cpu;

	if (unlikely(wq->flags & (__WQ_DESTROYING | __WQ_DRAINING) &&
		     WARN_ONCE(!is_chained_work(wq), "workqueue: cannot queue %ps on wq %s\n",
			       work->func, wq->name))) {
		struct work_offq_data offqd;

		work_offqd_unpack(&offqd, *work_data_bits(work));
		set_work_pool_and_clear_pending(work, offqd.pool_id,
						work_offqd_pack_flags(&offqd));
		return;
	}
	rcu_read_lock();
retry:
	if (req_cpu == WORK_CPU_UNBOUND) {
		if (wq->flags & WQ_UNBOUND)
			cpu = wq_select_unbound_cpu(raw_smp_processor_id());
		else
			cpu = raw_smp_processor_id();
	}

	pwq = rcu_dereference(*per_cpu_ptr(wq->cpu_pwq, cpu));
	pool = pwq->pool;

	last_pool = get_work_pool(work);
	if (last_pool && last_pool != pool && !(wq->flags & __WQ_ORDERED)) {
		struct worker *worker;

		raw_spin_lock(&last_pool->lock);

		worker = find_worker_executing_work(last_pool, work);

		if (worker && worker->current_pwq->wq == wq) {
			pwq = worker->current_pwq;
			pool = pwq->pool;
			WARN_ON_ONCE(pool != last_pool);
		} else {
			raw_spin_unlock(&last_pool->lock);
			raw_spin_lock(&pool->lock);
		}
	} else {
		raw_spin_lock(&pool->lock);
	}

	if (unlikely(!pwq->refcnt)) {
		if (wq->flags & WQ_UNBOUND) {
			raw_spin_unlock(&pool->lock);
			cpu_relax();
			goto retry;
		}
		WARN_ONCE(true, "workqueue: per-cpu pwq for %s on cpu%d has 0 refcnt",
			  wq->name, cpu);
	}

	if (WARN_ON(!list_empty(&work->entry)))
		goto out;

	pwq->nr_in_flight[pwq->work_color]++;
	work_flags = work_color_to_flags(pwq->work_color);

	if (list_empty(&pwq->inactive_works) && pwq_tryinc_nr_active(pwq, false)) {
		if (list_empty(&pool->worklist))
			pool->last_progress_ts = jiffies;

		trace_workqueue_activate_work(work);
		insert_work(pwq, work, &pool->worklist, work_flags);
		kick_pool_pick(pool, &wake_task);
	} else {
		work_flags |= WORK_STRUCT_INACTIVE;
		insert_work(pwq, work, &pwq->inactive_works, work_flags);
	}

out:
	raw_spin_unlock(&pool->lock);
	if (wake_task)
		wake_up_process(wake_task);
	rcu_read_unlock();
}
```

- `__WQ_DESTROYING | __WQ_DRAINING`:队列正在销毁/排空时,只允许"同一个 workqueue 上的 work"再排队(`is_chained_work()`),否则警告并丢弃;
- `last_pool` 处理:如果 `work` 上次在别的 pool 上执行,而这次目标 pool 不同,必须改排到旧 pool,保证同一个 `work` 不会并发执行;`__WQ_ORDERED` 队列例外,因为它靠"总是排到最新 pwq"保证顺序;
- `pwq->refcnt == 0`:unbound 队列的 `pwq` 可能正在被释放,重试即可;
- `kick_pool_pick()` 在持锁时选出要唤醒的 worker,但把 `wake_up_process()` 推迟到释放锁之后,减少临界区。

### 4.2 `kernel/workqueue.c:1780(pwq_tryinc_nr_active)`:并发名额

```c
static bool pwq_tryinc_nr_active(struct pool_workqueue *pwq, bool fill)
{
	struct workqueue_struct *wq = pwq->wq;
	struct worker_pool *pool = pwq->pool;
	struct wq_node_nr_active *nna;
	bool obtained = false;

	lockdep_assert_held(&pool->lock);

	/*
	 * A concurrency-managed per-cpu pool accounts nr_active per pwq, so
	 * pwq->nr_active against wq->max_active is sufficient.
	 */
	if (is_percpu_pool(pool)) {
		obtained = pwq->nr_active < READ_ONCE(wq->max_active);
		goto out;
	}

	if (unlikely(pwq->plugged))
		return false;

	nna = wq_node_nr_active(wq, pool->node);

	if (!list_empty(&pwq->pending_node) && likely(!fill))
		goto out;

	obtained = tryinc_node_nr_active(nna);
	if (obtained)
		goto out;

	/*
	 * Lockless acquisition failed. Lock, add ourself to $nna->pending_pwqs
	 * and try again. The smp_mb() is paired with the implied memory barrier
	 * of atomic_dec_return() in pwq_dec_nr_active() to ensure that either
	 * we see the decremented $nna->nr or they see non-empty
	 * $nna->pending_pwqs.
	 */
	raw_spin_lock(&nna->lock);

	if (list_empty(&pwq->pending_node))
		list_add_tail(&pwq->pending_node, &nna->pending_pwqs);
	else if (likely(!fill))
		goto out_unlock;

	smp_mb();

	obtained = tryinc_node_nr_active(nna);

	if (obtained && likely(!fill))
		list_del_init(&pwq->pending_node);

out_unlock:
	raw_spin_unlock(&nna->lock);
out:
	if (obtained)
		pwq->nr_active++;
	return obtained;
}
```

- per-CPU pool 只看 `pwq->nr_active`,因为每个 CPU 的 `pwq` 独立计数;
- unbound pool 先无锁 `tryinc_node_nr_active()`,失败再拿 `nna->lock` 入队重试;
- `smp_mb()` 与 `pwq_dec_nr_active()` 里的 `atomic_dec_return()` 配对,防止"释放名额"和"排队等名额"互相看不见。

### 4.3 `kernel/workqueue.c:2078(pwq_dec_nr_in_flight)`:完成与唤醒

```c
static void pwq_dec_nr_in_flight(struct pool_workqueue *pwq, unsigned long work_data)
{
	int color = get_work_color(work_data);

	if (!(work_data & WORK_STRUCT_INACTIVE))
		pwq_dec_nr_active(pwq);

	pwq->nr_in_flight[color]--;

	/* is flush in progress and are we at the flushing tip? */
	if (likely(pwq->flush_color != color))
		goto out_put;

	/* are there still in-flight works? */
	if (pwq->nr_in_flight[color])
		goto out_put;

	/* this pwq is done, clear flush_color */
	pwq->flush_color = -1;

	/*
	 * If this was the last pwq, wake up the first flusher.  It
	 * will handle the rest.
	 */
	if (atomic_dec_and_test(&pwq->wq->nr_pwqs_to_flush))
		complete(&pwq->wq->first_flusher->done);
out_put:
	put_pwq(pwq);
}
```

- `WORK_STRUCT_INACTIVE` 的工作不计入 `nr_active`,因为它从未获得过名额;
- 颜色匹配 `flush_color` 且该颜色已无在途工作,说明这个 `pwq` 的 flush 完成;
- 最后一个 `pwq` 完成时 `complete()`,唤醒 `__flush_workqueue()` 中的等待者。

### 4.4 `kernel/workqueue.c:3974(insert_wq_barrier)`:flush 单个 work 的技巧

```c
static void insert_wq_barrier(struct pool_workqueue *pwq,
			      struct wq_barrier *barr,
			      struct work_struct *target, struct worker *worker)
{
	static __maybe_unused struct lock_class_key bh_key, thr_key;
	unsigned int work_flags = 0;
	unsigned int work_color;
	struct list_head *head;

	INIT_WORK_ONSTACK_KEY(&barr->work, wq_barrier_func,
			      (pwq->wq->flags & WQ_BH) ? &bh_key : &thr_key);
	__set_bit(WORK_STRUCT_PENDING_BIT, work_data_bits(&barr->work));

	init_completion_map(&barr->done, &target->lockdep_map);

	barr->task = current;

	/* The barrier work item does not participate in nr_active. */
	work_flags |= WORK_STRUCT_INACTIVE;

	/*
	 * If @target is currently being executed, schedule the
	 * barrier to the worker; otherwise, put it after @target.
	 */
	if (worker) {
		head = worker->scheduled.next;
		work_color = worker->current_color;
	} else {
		unsigned long *bits = work_data_bits(target);

		head = target->entry.next;
		/* there can already be other linked works, inherit and set */
		work_flags |= *bits & WORK_STRUCT_LINKED;
		work_color = get_work_color(*bits);
		__set_bit(WORK_STRUCT_LINKED_BIT, bits);
	}

	pwq->nr_in_flight[work_color]++;
	work_flags |= work_color_to_flags(work_color);

	insert_work(pwq, &barr->work, head, work_flags);
}
```

- 目标正在执行 → barrier 挂到该 worker 的 `scheduled` 链表,保证紧接着执行;
- 目标在队列上 → barrier 插到目标之后,并把目标标记为 `LINKED`,让 `assign_work()` 把它一起搬走;
- barrier 自身用 `WORK_STRUCT_INACTIVE`,不占用 `max_active` 名额,避免 flush 因名额不足而饿死。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_SMP` | 启用 per-CPU pool 与并发管理 | `NR_STD_WORKER_POOLS`、`worker_pool->cpu` |
| `CONFIG_PREEMPT_RT` | BH 队列取消时需要 `cb_lock` | `worker_lock_callback()`(`kernel/workqueue.c:3209`) |
| `CONFIG_DEBUG_OBJECTS_WORK` | 跟踪 `work_struct` 生命周期 | `__init_work()`、`debug_work_activate()`(`lib/Kconfig.debug:778`) |
| `CONFIG_WQ_WATCHDOG` | 检测 workqueue stall | `wq_watchdog_timer_fn()`(`kernel/workqueue.c:7955`,`lib/Kconfig.debug:1285`) |
| `CONFIG_WQ_POWER_EFFICIENT_DEFAULT` | 默认启用省电模式 | `wq_power_efficient`(`kernel/workqueue.c:443`) |
| `CONFIG_SYSFS` | `/sys/devices/virtual/workqueue/` | `workqueue_sysfs_register()`(`kernel/workqueue.c:7402`) |
| `CONFIG_LOCKDEP` | work 的锁依赖跟踪 | `lockdep_map`、`touch_work_lockdep_map()` |

运行期参数:

- `workqueue.power_efficient=1`:把 `WQ_POWER_EFFICIENT` 队列转为 unbound(`kernel/workqueue.c:444`);
- `workqueue.watchdog_thresh=`:stall 检测阈值,默认 30 秒;
- `/sys/devices/virtual/workqueue/<name>/`:查看 `max_active`、`cpumask`、`nice` 等(需 `WQ_SYSFS`);
- `workqueue_set_max_active()`:运行期调整并发上限;
- `apply_workqueue_attrs()`:修改 unbound 队列的 CPU 亲和性/nice。

## 6. 与其他模块的交互

- **软中断**:`WQ_BH` 队列由 `tasklet_action()`/`tasklet_hi_action()` 驱动,在软中断上下文执行;这是 tasklet 向 workqueue 迁移的过渡形态。见 [08-softirq.md](../interrupt/08-softirq.md)。
- **中断子系统**:中断处理函数里通常用 `queue_work(system_percpu_wq, work)` 把工作推到进程上下文;线程化中断的 `thread_fn` 与 workqueue 是并列的两种"可睡眠下半部"。见 [07-irq.md](../interrupt/07-irq.md)。
- **RCU**:`queue_rcu_work()` 先等宽限期再排队;`pwq` 的释放通过 RCU 延迟,`get_work_pool()` 依赖 RCU 读取。见 [20-rcu.md](./20-rcu.md)。
- **调度器**:`kworker` 是普通内核线程,`PF_WQ_WORKER` 标记让调度器在 `wq_worker_running()`/`wq_worker_sleeping()` 里增减 `pool->nr_running`;`WQ_HIGHPRI` 使用 `nice = -20`。见 [05-sched.md](../process/05-sched.md)。
- **内存管理**:`WQ_MEM_RECLAIM` 的 rescuer 保证内存回收路径不会因无法创建 worker 而死锁;`alloc_workqueue()` 自身使用 `GFP_KERNEL`。见 [12-mm-buddy.md](../memory/12-mm-buddy.md)。
- **锁**:`pool->lock` 是 `raw_spinlock_t`,因为 `worker_thread()` 需要在拿锁时关中断;`wq->mutex` 保护队列级状态。见 [19-lock.md](./19-lock.md)。

## 7. 参考资料

### 官方文档

- `Documentation/core-api/workqueue.rst` —— cmwq 的设计、API 与选型(最权威)
- `Documentation/core-api/workqueue.rst` 的 "The Design" 与 "API" 两节
- `include/linux/workqueue.h` —— `alloc_workqueue()`、`queue_work()` 等注释
- `kernel/workqueue.c` —— 全部实现,注释质量很高

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:`pool->lock` 与 `wq->mutex`
- [20-rcu.md](./20-rcu.md) —— RCU:`queue_rcu_work()` 与 `pwq` 的 RCU 生命周期
- [08-softirq.md](../interrupt/08-softirq.md) —— 软中断:BH 队列的入口
- [07-irq.md](../interrupt/07-irq.md) —— 硬中断:中断下半部的选型
- [05-sched.md](../process/05-sched.md) —— 调度器:`kworker` 与 `nr_running`
- [49-wait-queue.md](./49-wait-queue.md) —— 等待队列:`flush_work()` 的睡眠与唤醒
