# 20 RCU:读侧无锁与宽限期

> **对应源码**:`kernel/rcu/tree.c`、`kernel/rcu/tree_plugin.h`、`kernel/rcu/rcu_segcblist.c`、`kernel/rcu/srcutree.c`、`include/linux/rcupdate.h`、`include/linux/rcu_segcblist.h`、`include/linux/rcu_node_tree.h`
> **内核版本**:v7.3.9

## 1. 概述

RCU(Read-Copy Update,读-复制-更新)是一种**读侧几乎零开销**的同步机制:读者不写任何共享状态、不阻塞、不排队,写者通过"复制-修改-发布"替换指针,再等所有旧读者离开后回收旧对象。它适合**读多写少**且**数据通过指针访问**的场景,例如路由表、dentry 缓存、模块卸载、`list_add_rcu()` 维护的链表。

RCU 的正确性依赖两个概念:**宽限期**(grace period,GP)——系统保证所有在 GP 开始前已进入的读侧临界区都已结束;**静止状态**(quiescent state,QS)——CPU 不再持有旧引用的时刻,例如上下文切换、用户态执行、idle 循环。内核有 TREE_RCU、TINY_RCU、PREEMPT_RCU、TASKS_RCU、SRCU 等多种实现,分别对应不同规模与不同"可睡眠"需求。

本文以 `CONFIG_TREE_RCU` + `CONFIG_PREEMPT_RCU` 为主线,兼顾 Tiny 与 SRCU。

## 2. 关键数据结构

### 2.1 `struct rcu_head`:回调的挂载点

`include/linux/types.h:254`:

```c
struct callback_head {
	struct callback_head *next;
	void (*func)(struct callback_head *head);
} __attribute__((aligned(sizeof(void *))));
#define rcu_head callback_head
```

`call_rcu(head, func)` 把 `head` 挂到 per-CPU 的回调链表上,宽限期结束后调用 `func(head)`。因为 `rcu_head` 经常嵌入在被释放的对象里,它必须与 `void *` 对齐。

### 2.2 `struct rcu_segcblist`:四段回调链表

`include/linux/rcu_segcblist.h:192`:

```c
struct rcu_segcblist {
	struct rcu_head *head;
	struct rcu_head **tails[RCU_CBLIST_NSEGS];
	struct rcu_gp_seq gp_seq[RCU_CBLIST_NSEGS];
#ifdef CONFIG_RCU_NOCB_CPU
	atomic_long_t len;
#else
	long len;
#endif
	long seglen[RCU_CBLIST_NSEGS];
	u8 flags;
};
```

四段(`include/linux/rcu_segcblist.h:62-66`):

```c
#define RCU_DONE_TAIL		0	/* Also RCU_WAIT head. */
#define RCU_WAIT_TAIL		1	/* Also RCU_NEXT_READY head. */
#define RCU_NEXT_READY_TAIL	2	/* Also RCU_NEXT head. */
#define RCU_NEXT_TAIL		3
#define RCU_CBLIST_NSEGS	4
```

| 段 | 含义 |
| -- | ---- |
| `[head, tails[RCU_DONE_TAIL])` | 宽限期已过,**可以立即调用** |
| `[tails[RCU_DONE_TAIL], tails[RCU_WAIT_TAIL])` | 等待当前 GP |
| `[tails[RCU_WAIT_TAIL], tails[RCU_NEXT_READY_TAIL])` | 在下一个 GP 开始前到达,可由下一个 GP 处理 |
| `[tails[RCU_NEXT_READY_TAIL], tails[RCU_NEXT_TAIL])` | 可能在下一个 GP 开始后才到达,需要再往后一个 GP |

分段的意义:新回调总是先落到 `RCU_NEXT_TAIL`,随着 GP 推进被"推进"(advance)到 `RCU_DONE_TAIL`,避免每次 `call_rcu()` 都去争全局状态。

### 2.3 `struct rcu_node`:宽限期检测的组合树

`kernel/rcu/tree.h:41`(节选):

```c
struct rcu_node {
	raw_spinlock_t __private lock;
	unsigned long gp_seq;		/* Track rsp->gp_seq. */
	unsigned long gp_seq_needed;	/* Track furthest future GP request. */
	unsigned long completedqs;	/* All QSes done for this node. */
	unsigned long qsmask;	/* CPUs or groups that need to switch in */
	unsigned long qsmaskinit;	/* Per-GP initial value for qsmask. */
	unsigned long qsmaskinitnext;
	unsigned long expmask;	/* CPUs or groups that need to check in */
	unsigned long expmaskinit;
	unsigned long expmaskinitnext;
	struct kthread_worker *exp_kworker;
	unsigned long cbovldmask;
	unsigned long ffmask;	/* Fully functional CPUs. */
	unsigned long grpmask;	/* Mask to apply to parent qsmask. */
	int	grplo;		/* lowest-numbered CPU here. */
	int	grphi;		/* highest-numbered CPU here. */
	u8	grpnum;		/* group number for next level up. */
	u8	level;		/* root is at level 0. */
	bool	wait_blkd_tasks;
	struct rcu_node *parent;
	struct list_head blkd_tasks;
	struct list_head *gp_tasks;
	struct list_head *exp_tasks;
	struct list_head *boost_tasks;
	/* ... 优先级提升、expedited 等字段 ... */
};
```

`qsmask` 是核心:每个 bit 代表一个 CPU(叶节点)或一个子节点(非叶节点)还需要报告 QS。当某一层的 `qsmask` 归零,就向父节点清一位;根节点归零即宽限期结束。

### 2.4 `struct rcu_data`:per-CPU 状态

`kernel/rcu/tree.h:189`(节选):

```c
struct rcu_data {
	unsigned long	gp_seq;		/* Track rsp->gp_seq counter. */
	unsigned long	gp_seq_needed;
	union rcu_noqs	cpu_no_qs;	/* No QSes yet for this CPU. */
	bool		core_needs_qs;	/* Core waits for quiescent state. */
	bool		beenonline;
	bool		gpwrap;
	struct rcu_node *mynode;	/* This CPU's leaf of hierarchy */
	unsigned long grpmask;
	struct irq_work defer_qs_iw;	/* Obtain later scheduler attention. */
	int defer_qs_pending;
	struct work_struct strict_work;

	struct rcu_segcblist cblist;	/* Segmented callback list */
	long		qlen_last_fqs_check;
	long		blimit;		/* Upper limit on a processed batch */

	/* ... dynticks、barrier、NOCB、boost、诊断字段 ... */
	int cpu;
};
```

### 2.5 `struct rcu_state`:全局状态

`kernel/rcu/tree.h:356`(节选):

```c
struct rcu_state {
	struct rcu_node node[NUM_RCU_NODES];	/* Hierarchy. */
	struct rcu_node *level[RCU_NUM_LVLS + 1];
	int ncpus;
	int n_online_cpus;

	unsigned long gp_seq ____cacheline_internodealigned_in_smp;
	unsigned long gp_max;
	struct task_struct *gp_kthread;
	struct swait_queue_head gp_wq;
	short gp_flags;
	short gp_state;
	unsigned long gp_wake_time;
	unsigned long gp_wake_seq;
	unsigned long gp_seq_polled;

	struct mutex barrier_mutex;
	atomic_t barrier_cpu_count;
	struct completion barrier_completion;
	unsigned long barrier_sequence;

	struct mutex exp_mutex;
	struct mutex exp_wake_mutex;
	unsigned long expedited_sequence;
	/* ... FQS、stall 诊断字段 ... */
};
```

### 2.6 `struct rcu_gp_seq`:同时跟踪普通/加速 GP

`include/linux/rcupdate.h:61`:

```c
struct rcu_gp_seq {
	unsigned long norm;
	unsigned long exp;
};
```

`gp_seq` 的低 2 位是状态位,高位是 GP 计数(`include/linux/rcupdate.h:47-48`):

```c
#define RCU_SEQ_CTR_SHIFT    2
#define RCU_SEQ_STATE_MASK   ((1 << RCU_SEQ_CTR_SHIFT) - 1)
```

`rcu_seq_start()`、`rcu_seq_end()`、`rcu_seq_snap()`、`rcu_seq_done()` 定义在 `kernel/rcu/rcu.h:103-163`。

### 2.7 组合树的形状

`include/linux/rcu_node_tree.h:34-46`:

```c
#ifdef CONFIG_RCU_FANOUT
#define RCU_FANOUT CONFIG_RCU_FANOUT
#else
# ifdef CONFIG_64BIT
# define RCU_FANOUT 64
# else
# define RCU_FANOUT 32
# endif
#endif

#ifdef CONFIG_RCU_FANOUT_LEAF
#define RCU_FANOUT_LEAF CONFIG_RCU_FANOUT_LEAF
#else
# define RCU_FANOUT_LEAF 16
#endif
```

`RCU_NUM_LVLS` 按 `NR_CPUS` 与 fanout 计算(`include/linux/rcu_node_tree.h:55-79`):CPU 数不超过 16 时只有 1 层(单个 `rcu_node`),更多 CPU 则逐层 fanout。这种"锦标赛式"结构保证只有少数竞争者需要走到根节点,从而可扩展。

## 3. 核心流程

### 3.1 读侧:`rcu_read_lock()` 到底做了什么

`include/linux/rcupdate.h:844`:

```c
static __always_inline void rcu_read_lock(void)
	__acquires_shared(RCU)
{
	__rcu_read_lock();
	__acquire_shared(RCU);
	rcu_lock_acquire(&rcu_lock_map);
	RCU_LOCKDEP_WARN(!rcu_is_watching(),
			 "rcu_read_lock() used illegally while idle");
}
```

`__rcu_read_lock()` 有两种实现:

- **非抢占内核**(`include/linux/rcupdate.h:110`):就是 `preempt_disable()`。
- **抢占内核 / PREEMPT_RCU**(`kernel/rcu/tree_plugin.h:412`):只递增 `current->rcu_read_lock_nesting`,允许读者被抢占;被抢占的读者会挂到 `rcu_node->blkd_tasks`,由 PI 或延后 QS 处理。

```c
void __rcu_read_lock(void)
{
	rcu_preempt_read_enter();
	if (IS_ENABLED(CONFIG_PROVE_LOCKING))
		WARN_ON_ONCE(rcu_preempt_depth() > RCU_NEST_PMAX);
	if (IS_ENABLED(CONFIG_RCU_STRICT_GRACE_PERIOD) && rcu_state.gp_kthread)
		WRITE_ONCE(current->rcu_read_unlock_special.b.need_qs, true);
	barrier();  /* critical section after entry code. */
}
```

三种读侧变体:

| API | 额外动作 | 用途 |
| --- | -------- | ---- |
| `rcu_read_lock()` | `preempt_disable()` 或 nesting++ | 最常用 |
| `rcu_read_lock_bh()` | `local_bh_disable()` | 软中断也会访问的数据 |
| `rcu_read_lock_sched()` | `preempt_disable()` | 与调度器交互的代码 |

自 v5.0 起,任何关中断、关抢占、关软中断的区间都自动构成 RCU 读侧临界区;硬中断、软中断、NMI 处理函数本身就是读者。

### 3.2 写侧:发布、订阅与回收

RCU 的写侧由三步组成:

1. **复制**:分配新对象,复制旧数据,修改字段;
2. **发布**:`rcu_assign_pointer(p, new)`,用 `smp_store_release()` 保证新对象初始化对读者可见;
3. **回收**:`call_rcu(&old->rcu, free_fn)` 或 `synchronize_rcu()` 后直接 `kfree()`。

`include/linux/rcupdate.h:567`:

```c
#define rcu_assign_pointer(p, v)					      \
context_unsafe(							      \
	uintptr_t _r_a_p__v = (uintptr_t)(v);				      \
	rcu_check_sparse(p, __rcu);					      \
									      \
	if (__builtin_constant_p(v) && (_r_a_p__v) == (uintptr_t)NULL)	      \
		WRITE_ONCE((p), (typeof(p))(_r_a_p__v));		      \
	else								      \
		smp_store_release(&p, RCU_INITIALIZER((typeof(p))_r_a_p__v)); \
)
```

- 赋 `NULL` 时用 `WRITE_ONCE()`,因为不涉及新对象初始化的可见性;
- 其他情况用 `smp_store_release()`,与读者的 `rcu_dereference()` 中的 `READ_ONCE()` + 编译屏障配对。

读者侧的 `rcu_dereference()`(`include/linux/rcupdate.h:751`)本质是 `rcu_dereference_check(p, 0)`,再展开成 `__rcu_dereference_check()`:

```c
#define __rcu_dereference_check(p, local, c, space)			\
({									\
	typeof(*p) *________p1 = (typeof(*p) *__force)READ_ONCE(p);	\
	RCU_LOCKDEP_WARN(!(c), "suspicious rcu_dereference_check() usage"); \
	((typeof(*(p)) __force __kernel *)(________p1));		\
})
```

`RCU_LOCKDEP_WARN`(`include/linux/rcupdate.h:374`)在 `CONFIG_PROVE_RCU` 下检查调用点是否真的处于读侧临界区或更新侧锁保护之下。

更新侧若已持有锁或已确认无并发读者,应使用 `rcu_dereference_protected(p, cond)`(`include/linux/rcupdate.h:741`):它不做 `READ_ONCE()`,避免不必要的重复加载,但**必须**由调用者保证条件成立。

### 3.3 宽限期的生命周期

```mermaid
stateDiagram-v2
    [*] --> IDLE: rcu_gp_cleanup
    IDLE --> WAIT_GPS: 有 GP 请求
    WAIT_GPS --> INIT: rcu_gp_init 成功
    INIT --> FQS: 需要强制 QS
    FQS --> CLEANUP: 所有 CPU 报告 QS
    CLEANUP --> IDLE: 回调推进、唤醒等待者
    CLEANUP --> WAIT_GPS: 期间又有新请求
```

驱动整个状态机的是 `kernel/rcu/tree.c:2304` 的 `rcu_gp_kthread()`:

```c
static int __noreturn rcu_gp_kthread(void *unused)
{
	rcu_bind_gp_kthread();
	for (;;) {
		/* Handle grace-period start. */
		for (;;) {
			WRITE_ONCE(rcu_state.gp_state, RCU_GP_WAIT_GPS);
			swait_event_idle_exclusive(rcu_state.gp_wq,
					 READ_ONCE(rcu_state.gp_flags) &
					 RCU_GP_FLAG_INIT);
			WRITE_ONCE(rcu_state.gp_state, RCU_GP_DONE_GPS);
			if (rcu_gp_init())
				break;
			cond_resched_tasks_rcu_qs();
			WRITE_ONCE(rcu_state.gp_activity, jiffies);
		}

		/* Handle quiescent-state forcing. */
		rcu_gp_fqs_loop();

		/* Handle grace-period end. */
		WRITE_ONCE(rcu_state.gp_state, RCU_GP_CLEANUP);
		rcu_gp_cleanup();
		WRITE_ONCE(rcu_state.gp_state, RCU_GP_CLEANED);
	}
}
```

四个阶段:

1. **等待请求**(`RCU_GP_WAIT_GPS`):`swait_event_idle_exclusive()` 等 `gp_flags & RCU_GP_FLAG_INIT`。请求来自 `rcu_start_this_gp()`(`kernel/rcu/tree.c:1014`),它用 funnel locking 把"需要 GP"的标记逐级向根节点传播。
2. **初始化**(`rcu_gp_init()`,`kernel/rcu/tree.c:1831`):
   - `rcu_seq_start(&rcu_state.gp_seq)` 推进序号;
   - 处理 CPU hotplug 带来的 online/offline 变化;
   - 从根到叶按广度优先把 `rnp->qsmask = rnp->qsmaskinit`,并更新 `rnp->gp_seq`;
   - 立刻为 GP kthread 自己的 CPU 报告 QS,避免多等一轮。
3. **强制 QS**(`rcu_gp_fqs_loop()`,`kernel/rcu/tree.c:2091`):若 GP 迟迟不结束,周期性调用 `force_qs_rnp()` 检查 dynticks 状态、对不合作的 CPU 发 IPI / `resched_cpu()`。
4. **清理**(`rcu_gp_cleanup()`,`kernel/rcu/tree.c:2177`):把新的 `gp_seq` 广播到所有 `rcu_node`,推进回调,唤醒 `synchronize_rcu()` 的等待者,并检查是否需要立刻开始下一个 GP。

### 3.4 QS 如何被报告

```mermaid
flowchart TD
    A[CPU 进入 QS:上下文切换/idle/用户态] --> B[rcu_note_context_switch / rcu_sched_clock_irq]
    B --> C[rcu_qs / rcu_report_qs_rdp]
    C --> D{rdp->gp_seq == rnp->gp_seq?}
    D -- 否 --> E[先 note_gp_changes 同步新 GP]
    E --> C
    D -- 是 --> F[清 rnp->qsmask 中本 CPU 的位]
    F --> G{rnp->qsmask == 0?}
    G -- 否 --> H[返回]
    G -- 是 --> I[向父节点清位]
    I --> J{到根节点?}
    J -- 否 --> G
    J -- 是 --> K[rcu_report_qs_rsp:置 FQS 标志并唤醒 GP kthread]
```

关键函数:

- `rcu_sched_clock_irq()`(`kernel/rcu/tree.c:2729`):每个调度时钟中断调用,检查 `rcu_pending()`,必要时 `invoke_rcu_core()`。
- `rcu_report_qs_rnp()`(`kernel/rcu/tree.c:2372`):逐级清 `qsmask`,到根后调用 `rcu_report_qs_rsp()`。
- `rcu_report_qs_rsp()`(`kernel/rcu/tree.c:2348`):置 `RCU_GP_FLAG_FQS` 并唤醒 GP kthread。
- `rcu_softirq_qs()`(`kernel/rcu/tree.c:262`):软中断里的 `rcu_read_unlock()` 会调用它,把 QS 延后到软中断结束。

### 3.5 回调如何被调用

```mermaid
flowchart LR
    A[call_rcu] --> B[__call_rcu_common]
    B --> C[rcu_segcblist_enqueue:挂到 NEXT_TAIL]
    C --> D{有新回调?}
    D -- 是 --> E[invoke_rcu_core:raise RCU_SOFTIRQ]
    E --> F[rcu_core]
    F --> G[rcu_check_quiescent_state]
    F --> H[rcu_advance_cbs / rcu_accelerate_cbs]
    H --> I[rcu_do_batch]
    I --> J[逐个调用 rhp->func]
```

- `call_rcu()`(`kernel/rcu/tree.c:3299`)→ `__call_rcu_common()`(`:3152`):把回调挂到 `rcu_data->cblist` 的 `RCU_NEXT_TAIL`。
- `invoke_rcu_core()`(`:2965`):默认 `raise_softirq(RCU_SOFTIRQ)`,`CONFIG_RCU_NOCB_CPU` 下也可能唤醒 `rcuc`/`rcuop` kthread。
- `rcu_core()`(`:2868`):软中断入口,依次做 QS 检查、回调推进/加速、`rcu_do_batch()`。
- `rcu_do_batch()`(`:2573`):从 `RCU_DONE_TAIL` 摘下一段回调,逐个调用;受 `blimit` 和时间限制约束,避免长期占用软中断。
- `rcu_advance_cbs()`(`:1215`)/ `rcu_accelerate_cbs()`(`:1139`):前者把已过 GP 的段推进到 `DONE`,后者用更精确的 GP 信息把回调"加速"到更早的段。

### 3.6 `synchronize_rcu()`、`call_rcu()` 与 `rcu_barrier()` 的选型

| API | 阻塞? | 语义 | 典型用途 |
| --- | ----- | ---- | -------- |
| `synchronize_rcu()` | 是(可睡眠) | 等当前及之前的读侧临界区全部结束 | 模块卸载、修改全局指针后 |
| `call_rcu()` | 否 | 宽限期后调用回调 | 高频释放、不能睡眠的上下文 |
| `rcu_barrier()` | 是 | 等所有已排队的 `call_rcu()` 回调执行完 | 卸载前确保回调不再引用模块 |
| `synchronize_rcu_expedited()` | 是 | 用 IPI 强制快速完成 GP | 低延迟场景 |
| `get_state_synchronize_rcu()` + `poll_state_synchronize_rcu()` | 否 | 轮询 GP 是否完成 | 不能阻塞的路径 |

`synchronize_rcu()`(`kernel/rcu/tree.c:3400`)首先检查是否在 RCU 读侧临界区内:

```c
void synchronize_rcu(void)
{
	unsigned long flags;
	struct rcu_node *rnp;

	RCU_LOCKDEP_WARN(lock_is_held(&rcu_bh_lock_map) ||
			 lock_is_held(&rcu_lock_map) ||
			 lock_is_held(&rcu_sched_lock_map),
			 "Illegal synchronize_rcu() in RCU read-side critical section");
	if (!rcu_blocking_is_gp()) {
		if (rcu_gp_is_expedited())
			synchronize_rcu_expedited();
		else
			synchronize_rcu_normal();
		return;
	}

	/* ... 单 CPU / 早期启动的"空宽限期"路径 ... */
}
```

- 在读侧临界区里调用 `synchronize_rcu()` 会死锁,lockdep 会直接警告。
- `rcu_gp_is_expedited()` 为真时走加速路径,代价是向所有在线 CPU 发 IPI。

### 3.7 加速宽限期

`synchronize_rcu_expedited()`(`kernel/rcu/tree_exp.h:929`)的流程:

1. 取号 `s = rcu_exp_gp_seq_snap()`;
2. `sync_rcu_exp_select_cpus()` 向所有在线 CPU 发 IPI;
3. 每个 CPU 的 `rcu_exp_handler()`(`kernel/rcu/tree_exp.h:754`)检查自己是否在 RCU 读侧临界区:
   - 不在,且不在软中断/开抢占状态 → 立即报告 QS;
   - 在临界区 → 设置 `cpu_no_qs.b.exp`,等 `rcu_read_unlock()` 时补报;
4. 等所有 CPU 报告完成,`rcu_exp_gp_seq_end()`,唤醒等待者。

加速 GP 的代价是 IPI 风暴,因此只适合低延迟路径;`rcu_normal` 启动参数可以强制全部走普通 GP(`kernel/rcu/update.c:59`)。

## 4. 关键代码走读

### 4.1 `kernel/rcu/tree.c:2372(rcu_report_qs_rnp)`:逐级清位

```c
static void rcu_report_qs_rnp(unsigned long mask, struct rcu_node *rnp,
			      unsigned long gps, unsigned long flags)
	__releases(rnp->lock)
{
	unsigned long oldmask = 0;
	struct rcu_node *rnp_c;

	raw_lockdep_assert_held_rcu_node(rnp);

	/* Walk up the rcu_node hierarchy. */
	for (;;) {
		if ((!(rnp->qsmask & mask) && mask) || rnp->gp_seq != gps) {
			raw_spin_unlock_irqrestore_rcu_node(rnp, flags);
			return;
		}
		WARN_ON_ONCE(oldmask);
		WARN_ON_ONCE(!rcu_is_leaf_node(rnp) &&
			     rcu_preempt_blocked_readers_cgp(rnp));
		WRITE_ONCE(rnp->qsmask, rnp->qsmask & ~mask);
		trace_rcu_quiescent_state_report(rcu_state.name, rnp->gp_seq,
						 mask, rnp->qsmask, rnp->level,
						 rnp->grplo, rnp->grphi,
						 !!rnp->gp_tasks);
		if (rnp->qsmask != 0 || rcu_preempt_blocked_readers_cgp(rnp)) {
			raw_spin_unlock_irqrestore_rcu_node(rnp, flags);
			return;
		}
		rnp->completedqs = rnp->gp_seq;
		mask = rnp->grpmask;
		if (rnp->parent == NULL)
			break;

		raw_spin_unlock_irqrestore_rcu_node(rnp, flags);
		rnp_c = rnp;
		rnp = rnp->parent;
		raw_spin_lock_irqsave_rcu_node(rnp, flags);
		oldmask = READ_ONCE(rnp_c->qsmask);
	}

	rcu_report_qs_rsp(flags); /* releases rnp->lock. */
}
```

- `rnp->gp_seq != gps` 说明这个 QS 属于已经结束的旧 GP,直接放弃;
- 每清一位都检查 `qsmask` 是否归零;归零则向父节点清对应位;
- `rcu_preempt_blocked_readers_cgp()` 为真时不能上报,因为还有被抢占的读者挂在 `blkd_tasks` 上。

### 4.2 `kernel/rcu/tree.c:2573(rcu_do_batch)`:批量调用回调

```c
static void rcu_do_batch(struct rcu_data *rdp)
{
	long bl;
	long count = 0;
	struct rcu_cblist rcl = RCU_CBLIST_INITIALIZER(rcl);
	struct rcu_head *rhp;
	long tlimit = 0;

	if (!rcu_segcblist_ready_cbs(&rdp->cblist))
		return;

	rcu_nocb_lock_irqsave(rdp, flags);
	pending = rcu_segcblist_get_seglen(&rdp->cblist, RCU_DONE_TAIL);
	bl = max(rdp->blimit, pending >> div);
	/* ... 计算时间上限 tlimit ... */
	rcu_segcblist_extract_done_cbs(&rdp->cblist, &rcl);
	rcu_nocb_unlock_irqrestore(rdp, flags);

	tick_dep_set_task(current, TICK_DEP_BIT_RCU);
	rhp = rcu_cblist_dequeue(&rcl);

	for (; rhp; rhp = rcu_cblist_dequeue(&rcl)) {
		rcu_callback_t f;

		count++;
		debug_rcu_head_unqueue(rhp);

		rcu_lock_acquire(&rcu_callback_map);
		f = rhp->func;
		debug_rcu_head_callback(rhp);
		WRITE_ONCE(rhp->func, (rcu_callback_t)0L);
		f(rhp);

		rcu_lock_release(&rcu_callback_map);

		if (in_serving_softirq()) {
			if (count >= bl && (need_resched() || !is_idle_task(current)))
				break;
			if (rcu_do_batch_check_time(count, tlimit, jlimit_check, jlimit))
				break;
		}
	}

	rcu_nocb_lock_irqsave(rdp, flags);
	rdp->n_cbs_invoked += count;
	rcu_segcblist_insert_done_cbs(&rdp->cblist, &rcl);
	rcu_segcblist_add_len(&rdp->cblist, -count);
	/* ... 恢复 blimit、重置 qlen_last_fqs_check ... */
	rcu_nocb_unlock_irqrestore(rdp, flags);
}
```

- 先把 `RCU_DONE_TAIL` 整段摘到本地 `rcl`,再逐个调用,避免在调用过程中反复操作共享链表;
- `bl` 是批处理上限,由 `pending >> div` 动态调整,回调越多单批越大;
- 在软中断里执行时,达到 `bl` 或时间上限就退出,把剩余回调放回链表,防止饿死其他软中断;
- `WRITE_ONCE(rhp->func, 0)` 用于检测"同一个 `rcu_head` 被重复 `call_rcu()`"的 bug。

### 4.3 `kernel/rcu/rcu_segcblist.c:501(rcu_segcblist_advance)`:段间推进

```c
void rcu_segcblist_advance(struct rcu_segcblist *rsclp)
{
	int i;

	WARN_ON_ONCE(!rcu_segcblist_is_enabled(rsclp));
	if (rcu_segcblist_restempty(rsclp, RCU_DONE_TAIL))
		return;

	for (i = RCU_WAIT_TAIL; i < RCU_NEXT_TAIL; i++) {
		if (!poll_state_synchronize_rcu_full(&rsclp->gp_seq[i]))
			break;
		WRITE_ONCE(rsclp->tails[RCU_DONE_TAIL], rsclp->tails[i]);
		rcu_segcblist_move_seglen(rsclp, i, RCU_DONE_TAIL);
	}

	if (i == RCU_WAIT_TAIL)
		return;

	rcu_segcblist_advance_compact(rsclp, i);
}
```

- 从 `RCU_WAIT_TAIL` 开始,逐段检查该段的 GP 序号是否已完成;
- 完成一段就把 `tails[RCU_DONE_TAIL]` 移到该段末尾,相当于把这一段并入"已完成";
- `rcu_segcblist_advance_compact()` 把剩余段向前压实,保持 `tails[]` 的语义。

### 4.4 `kernel/rcu/srcutree.c:1560(synchronize_srcu)`:可睡眠的 RCU

SRCU(Sleepable RCU)允许读者在临界区里睡眠,代价是读侧不再是零开销:

```c
void synchronize_srcu(struct srcu_struct *ssp)
{
	/* ... 取快照、检查是否已完成 ... */
	if (!srcu_gp_is_expedited(ssp))
		srcu_gp_start_if_needed(ssp, NULL, true);
	else
		synchronize_srcu_expedited(ssp);
	/* ... 等待 GP 完成 ... */
}
```

`srcu_read_lock()`(`include/linux/srcu.h:343`)返回一个索引,读者被分配到两个计数器之一:

```c
static inline int srcu_read_lock(struct srcu_struct *ssp)
{
	int retval;

	srcu_check_read_flavor(ssp, SRCU_READ_FLAVOR_NORMAL);
	retval = __srcu_read_lock(ssp);
	srcu_lock_acquire(&ssp->dep_map);
	return retval;
}
```

写者的 `synchronize_srcu()` 等两个计数器都翻转(`srcu_flip()`,`kernel/rcu/srcutree.c:1153`)并确认旧索引上没有读者,因此可以睡眠。SRCU 适合"读者可能睡眠"的场景,例如需要持有锁或等待 I/O 的遍历。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_TREE_RCU` | 树形 RCU,适合 SMP | `kernel/rcu/tree.c`(`kernel/rcu/Kconfig:8`) |
| `CONFIG_PREEMPT_RCU` | 可抢占读者 | `kernel/rcu/tree_plugin.h`、`rcu_read_lock_nesting`(`kernel/rcu/Kconfig:19`) |
| `CONFIG_TINY_RCU` | UP 精简实现 | `kernel/rcu/tiny.c`(`kernel/rcu/Kconfig:32`) |
| `CONFIG_TREE_SRCU` | 树形 SRCU | `kernel/rcu/srcutree.c`(`kernel/rcu/Kconfig:62`) |
| `CONFIG_TINY_SRCU` | UP 精简 SRCU | `kernel/rcu/srcutiny.c`(`kernel/rcu/Kconfig:56`) |
| `CONFIG_TASKS_RCU` | 只认自愿上下文切换的 RCU | `call_rcu_tasks()`(`kernel/rcu/Kconfig:105`) |
| `CONFIG_TASKS_TRACE_RCU` | 用于 tracing 的 RCU | `rcu_read_lock_trace()`(`kernel/rcu/Kconfig:140`) |
| `CONFIG_RCU_NOCB_CPU` | 回调卸载到 kthread | `rcuop`/`rcuog` kthread(`kernel/rcu/Kconfig:273`) |
| `CONFIG_RCU_LAZY` | 惰性回调,省电 | `call_rcu()` 延迟合并(`kernel/rcu/Kconfig:338`) |
| `CONFIG_RCU_BOOST` | 优先级提升被抢占的读者 | `rcu_node->boost_*`(`kernel/rcu/Kconfig:233`) |
| `CONFIG_PROVE_RCU` | RCU 用法检查 | `RCU_LOCKDEP_WARN`(`kernel/rcu/Kconfig.debug:8`) |
| `CONFIG_RCU_STRICT_GRACE_PERIOD` | 严格短 GP,调试用 | `rcu_read_unlock_strict()`(`kernel/rcu/Kconfig.debug:201`) |
| `CONFIG_RCU_CPU_STALL_CPUTIME` | stall 报告含 CPU 时间 | `rcu_node->snap_record`(`kernel/rcu/Kconfig.debug:140`) |
| `CONFIG_RCU_TORTURE_TEST` | rcutorture 压力测试 | `kernel/rcu/rcutorture.c`(`kernel/rcu/Kconfig.debug:41`) |

运行期参数:

- `rcupdate.rcu_expedited=1`:所有 `synchronize_rcu()` 走加速路径(`kernel/rcu/update.c:58`);
- `rcupdate.rcu_normal=1`:强制普通 GP;
- `rcupdate.rcu_normal_after_boot=1`:启动后强制普通 GP(RT 默认开启);
- `rcutree.rcu_nocbs=`:指定卸载回调到 kthread 的 CPU;
- `rcutree.jiffies_till_first_fqs` / `jiffies_till_next_fqs`:强制 QS 的时机。

诊断:

- `/sys/fs/rcu/` 或 debugfs 下的 `rcudata`、`rcugp`、`rcuhier`;
- `rcu_cpu_stall_timeout` 控制 stall 警告阈值,超时会打印 `rcu: INFO: rcu_preempt detected stalls on CPUs/tasks`;
- `rcutorture` 模块可长时间压力测试 GP 与回调。

## 6. 与其他模块的交互

- **软中断**:`RCU_SOFTIRQ` 是 `rcu_core()` 的默认入口,排在所有软中断之后,因为回调可能释放内存,需要等网络/块层先跑完。见 [08-softirq.md](../interrupt/08-softirq.md)。
- **调度器**:`rcu_note_context_switch()` 在 `__schedule()` 里报告 QS;`rcu_read_lock()` 的 `preempt_disable()` 与调度器的 `rq->lock` 共同构成"RCU 读侧 + 关抢占"语义。见 [05-sched.md](../process/05-sched.md)。
- **锁**:非抢占内核里 `rcu_read_lock()` 就是关抢占,因此"持自旋锁"自动成为 RCU 读者;RCU 回调常用于释放被锁保护的对象。见 [19-lock.md](./19-lock.md)。
- **工作队列**:`queue_rcu_work()` 先 `call_rcu()`,回调里再 `queue_work()`;`flush_work()` 的 barrier 也依赖 RCU 保护 `pwq`。见 [21-workqueue.md](./21-workqueue.md)。
- **VFS**:dentry 查找在 `rcu_read_lock()` 下做无锁遍历,`d_alloc_parallel()` 处理并行创建;`dput()` 用 `call_rcu()` 延迟释放。见 [16-vfs-dentry.md](../vfs/16-vfs-dentry.md)。
- **内存管理**:页表页的释放走 RCU(`CONFIG_MMU_GATHER_RCU_TABLE_FREE`),`SLAB_TYPESAFE_BY_RCU` 依赖 RCU 保证类型安全。见 [11-mm-page-table.md](../memory/11-mm-page-table.md)、[13-mm-slub.md](../memory/13-mm-slub.md)。

## 7. 参考资料

### 官方文档

- `Documentation/RCU/whatisRCU.rst` —— RCU 的三种视角(读者-写者、发布-订阅、内存序)
- `Documentation/RCU/rcu.rst` —— RCU API 与使用场景
- `Documentation/RCU/checklist.rst` —— RCU 使用检查清单
- `Documentation/RCU/rcu_dereference.rst` —— `rcu_dereference()` 家族的严格语义
- `Documentation/RCU/rcubarrier.rst` —— `rcu_barrier()` 的必要性与用法
- `Documentation/RCU/listRCU.rst` —— RCU 保护链表
- `Documentation/RCU/stallwarn.rst` —— RCU CPU stall 警告的排查
- `Documentation/RCU/lockdep.rst` —— RCU 的 lockdep 检查
- `Documentation/RCU/NMI-RCU.rst` —— NMI 里的 RCU
- `Documentation/RCU/Design/Memory-Ordering/Tree-RCU-Memory-Ordering.rst` —— 宽限期的内存序
- `Documentation/RCU/Design/Expedited-Grace-Periods/Expedited-Grace-Periods.rst` —— 加速 GP 的设计
- `Documentation/RCU/Design/Data-Structures/Data-Structures.rst` —— `rcu_node`/`rcu_data` 关系
- `Documentation/RCU/Design/Requirements/Requirements.rst` —— RCU 的正确性需求

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:spinlock、mutex 与 lockdep
- [21-workqueue.md](./21-workqueue.md) —— 工作队列:cmwq 与延迟执行
- [08-softirq.md](../interrupt/08-softirq.md) —— 软中断:`RCU_SOFTIRQ` 的位置
- [05-sched.md](../process/05-sched.md) —— 调度器:上下文切换与 QS
- [16-vfs-dentry.md](../vfs/16-vfs-dentry.md) —— VFS dentry:RCU 无锁查找
- [49-wait-queue.md](./49-wait-queue.md) —— 等待队列:`wake_q` 与延迟唤醒
- [54-atomic-barrier.md](./54-atomic-barrier.md) —— 原子操作与内存屏障:RCU 发布/订阅的底层
- [55-percpu-sync.md](./55-percpu-sync.md) —— percpu-refcount:基于 RCU 的模式切换
