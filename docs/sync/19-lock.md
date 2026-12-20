# 19 锁机制:spinlock、mutex 与 lockdep

> **对应源码**:`kernel/locking/qspinlock.c`、`kernel/locking/mutex.c`、`kernel/locking/rtmutex.c`、`kernel/locking/lockdep.c`、`include/linux/spinlock_types.h`、`include/linux/mutex_types.h`、`include/linux/lockdep_types.h`
> **内核版本**:v7.3.9

## 1. 概述

内核里有大量跨 CPU、跨上下文共享的数据,锁要解决的是**互斥**(mutual exclusion)与**可见性/顺序性**(memory ordering)两个问题。Linux 把锁分成三大类:**自旋锁**(`spinlock_t`,忙等,不能在持锁时睡眠)、**睡眠锁**(`mutex`/`rt_mutex`,争用时阻塞)和 **CPU 本地锁**(`local_lock_t`,仅用于 per-CPU 数据)。同一把锁在不同上下文里语义不同:中断上下文只能用自旋锁的 `_irqsave`/`_bh` 变体,进程上下文才能用 `mutex`。

所有锁的对外入口都是 `include/linux/` 下的内联包装(`spin_lock()`、`mutex_lock()`),真正的快路径由 arch 的 `arch_spin_lock()` 或 `queued_spin_lock()` 完成,慢路径集中在 `kernel/locking/`。此外 `CONFIG_LOCKDEP`/`CONFIG_PROVE_LOCKING` 会把每次加锁/解锁记录成一张锁依赖图,用于在开发阶段发现死锁与上下文违规。

## 2. 关键数据结构

### 2.1 `raw_spinlock_t` 与 `spinlock_t`

- `raw_spinlock_t` — `include/linux/spinlock_types_raw.h:14`

```c
context_lock_struct(raw_spinlock) {
	arch_spinlock_t raw_lock;
#ifdef CONFIG_DEBUG_SPINLOCK
	unsigned int magic, owner_cpu;
	void *owner;
#endif
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map dep_map;
#endif
};
```

`arch_spinlock_t` 在 x86/arm64 等架构上就是 `struct qspinlock`(见 §2.2)。`CONFIG_DEBUG_SPINLOCK` 打开时额外记录魔数、持有者 CPU 和持有者指针,用于捕获"未初始化就加锁""在错误的 CPU 上解锁"等错误。

- `spinlock_t`(非 RT)— `include/linux/spinlock_types.h:17`

```c
context_lock_struct(spinlock) {
	union {
		struct raw_spinlock rlock;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
		struct {
			u8 __padding[LOCK_PADSIZE];
			struct lockdep_map dep_map;
		};
#endif
	};
};
```

- `spinlock_t`(PREEMPT_RT)— `include/linux/spinlock_types.h:51`

```c
context_lock_struct(spinlock) {
	struct rt_mutex_base	lock;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
#endif
};
```

**这是理解 RT 内核的起点**:非 RT 内核里 `spinlock_t` 只是 `raw_spinlock_t` 的别名;RT 内核里 `spinlock_t` 变成 `rt_mutex`,**争用时会睡眠**,只有 `raw_spinlock_t` 才是真正不睡眠的自旋锁。

### 2.2 `qspinlock`:32 位字里的三段编码

`include/asm-generic/qspinlock_types.h:14`:

```c
typedef struct qspinlock {
	union {
		atomic_t val;
#ifdef __LITTLE_ENDIAN
		struct {
			u8	locked;
			u8	pending;
		};
		struct {
			u16	locked_pending;
			u16	tail;
		};
#else
		/* big-endian 布局对称 */
#endif
	};
} arch_spinlock_t;
```

位域划分(`include/asm-generic/qspinlock_types.h:66-92`):

```text
 0- 7: locked   —— 锁是否被持有(整字节,便于原子写字节)
 8-15: pending  —— 已有竞争者在"待接管",用于减少无谓排队
16-17: tail idx —— 嵌套上下文编号(task/softirq/hardirq/nmi)
18-31: tail cpu —— 队尾 CPU 编号 + 1(0 表示无队列)
```

3 字节的 `tail` 能同时表达"哪个 CPU"和"哪一层嵌套",是 qspinlock 把 MCS 队列压进 4 字节的关键(`kernel/locking/qspinlock.c:42-57` 的注释解释了这个取舍)。

### 2.3 MCS 节点与 per-CPU 队列

- `struct mcs_spinlock` — `include/asm-generic/mcs_spinlock.h:4`

```c
struct mcs_spinlock {
	struct mcs_spinlock *next;
	int locked; /* 1 if lock acquired */
	int count;  /* nesting count, see qspinlock.c */
};
```

每个等待者在自己 CPU 的节点上自旋(`node->locked`),而不是所有 CPU 都在锁字上弹跳,这避免了缓存行在竞争者之间来回"乒乓"。

- `struct qnode` — `kernel/locking/qspinlock.h:40`(在 `mcs` 之后留了 PV 扩展空间)
- `qnodes[]` — `kernel/locking/qspinlock.c:80`,`DEFINE_PER_CPU_ALIGNED(struct qnode, qnodes[_Q_MAX_NODES])`;`_Q_MAX_NODES = 4`(`kernel/locking/qspinlock.h:16`),对应 task、softirq、hardirq、nmi 四层嵌套。
- `encode_tail()` — `kernel/locking/qspinlock.h:52`,把 `(cpu, idx)` 编码成 3 字节 tail。

### 2.4 `struct mutex`

`include/linux/mutex_types.h:41`(非 RT):

```c
context_lock_struct(mutex) {
	atomic_long_t		owner;
	raw_spinlock_t		wait_lock;
#ifdef CONFIG_MUTEX_SPIN_ON_OWNER
	struct optimistic_spin_queue osq; /* Spinner MCS lock */
#endif
	struct mutex_waiter	*first_waiter __guarded_by(&wait_lock);
#ifdef CONFIG_DEBUG_MUTEXES
	void			*magic;
#endif
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
#endif
};
```

`owner` 是"持有者 task 指针 | 3 个 flag 位"。flag 定义在 `kernel/locking/mutex.h:33-37`:

```c
#define MUTEX_FLAG_WAITERS	0x01
#define MUTEX_FLAG_HANDOFF	0x02
#define MUTEX_FLAG_PICKUP	0x04
#define MUTEX_FLAGS		0x07
```

- `WAITERS`:有等待者,解锁时需要走慢路径唤醒。
- `HANDOFF`:等待者要求"直接把锁交给我",避免新来的竞争者插队。
- `PICKUP`:解锁方已指定接管者,后者用 `__mutex_trylock_or_handoff()` 接锁。

RT 变体(`include/linux/mutex_types.h:62`)直接内嵌 `struct rt_mutex_base`,由 PI(优先级继承)接管。

### 2.5 `struct rt_mutex_base`

`include/linux/rtmutex.h:23`:

```c
struct rt_mutex_base {
	raw_spinlock_t		wait_lock;
	struct rb_root_cached   waiters __guarded_by(&wait_lock);
	struct task_struct	*owner  __guarded_by(&wait_lock);
};
```

等待者按优先级组织成红黑树,`owner` 指向持有者。它是 `rt_mutex`、`ww_mutex`、PREEMPT_RT 下 `spinlock_t`/`mutex` 的共同底座。

### 2.6 lockdep 的三个核心结构

`include/linux/lockdep_types.h`:

- `struct lock_class`(:98)—— 一个"锁类",含 `locks_after`/`locks_before` 两条依赖边链表;
- `struct lockdep_map`(:186)—— 锁实例到锁类的映射,含 `key`、`class_cache[]`、`name`、`wait_type_outer/inner`;
- `struct held_lock`(:206)—— 任务当前持有的锁栈,含 `prev_chain_key`、`instance`、`acquire_ip`。

## 3. 核心流程

### 3.1 锁的上下文约束

| 锁类型 | 争用时 | 允许上下文 | 典型用途 |
| ------ | ------ | ---------- | -------- |
| `raw_spinlock_t` | 忙等 | 任何上下文(含 NMI) | 极短临界区、调度器/中断核心 |
| `spinlock_t`(非 RT) | 忙等 | 任何上下文 | 一般短临界区 |
| `spinlock_t`(RT) | **睡眠** | 只能进程上下文 | RT 内核的普通自旋锁 |
| `mutex` | 睡眠 | 只能进程上下文 | 可睡眠的长临界区 |
| `rt_mutex` | 睡眠 + PI | 只能进程上下文 | 需要优先级继承的场景 |
| `local_lock_t` | 关抢占/关中断 | 任何上下文 | per-CPU 数据 |

选型口诀:**临界区里不能睡 → spinlock;能睡且可能较久 → mutex;需要 PI → rt_mutex;只保护本 CPU 数据 → local_lock**。

### 3.2 spinlock 快路径与慢路径

```mermaid
flowchart TD
    A[spin_lock] --> B{cmpxchg 0 → locked 成功?}
    B -- 是 --> C[快路径:直接返回]
    B -- 否 --> D[queued_spin_lock_slowpath]
    D --> E{观察到 pending?}
    E -- 是 --> F[有界自旋等 pending→locked]
    E -- 否 --> G[设置 pending 并尝试接管]
    G --> H{成功?}
    H -- 是 --> C
    H -- 否 --> I[取本 CPU 的 MCS 节点]
    I --> J[xchg_tail 发布队尾]
    J --> K{队列为空?}
    K -- 是 --> L[等待 locked/pending 清零]
    K -- 否 --> M[链接到 prev->next 并自旋 node->locked]
    L --> N[置 locked,清 tail]
    M --> N
```

qspinlock 的完整状态机在 `kernel/locking/qspinlock.c:132-150` 的注释里,值得原样抄下来:

```text
              fast     :    slow                                  :    unlock
                       :                                          :
uncontended  (0,0,0) -:--> (0,0,1) ------------------------------:--> (*,*,0)
                       :       | ^--------.------.             /  :
                       :       v           \      \            |  :
pending               :    (0,1,1) +--> (0,1,0)   \           |  :
                       :       | ^--'              |           |  :
                       :       v                   |           |  :
uncontended           :    (n,x,y) +--> (n,0,0) --'           |  :
   queue              :       | ^--'                          |  :
                       :       v                               |  :
contended             :    (*,x,y) +--> (*,0,0) ---> (*,0,1) -'  :
   queue              :         ^--'                             :
```

三元组是 `(tail, pending, locked)`。核心思想是**三级降级**:

1. **无竞争**:一次 `cmpxchg` 拿锁。
2. **轻度竞争**:后来者先置 `pending`,原地等持有者释放,避免立刻排队。
3. **重度竞争**:排队到 MCS 队列,队首等 `locked`,其余等前驱节点的 `locked`。

### 3.3 `_irqsave` / `_bh` / `_irq` 变体

以 `spin_lock_irqsave()` 为例,宏展开在 `include/linux/spinlock.h:386`:

```c
#define spin_lock_irqsave(lock, flags)				\
do {								\
	raw_spin_lock_irqsave(spinlock_check(lock), flags);	\
	__release(spinlock_check(lock)); __acquire(lock);	\
} while (0)
```

`raw_spin_lock_irqsave()`(`include/linux/spinlock.h:243`)再转到 `_raw_spin_lock_irqsave()`(`kernel/locking/spinlock.c:179`),最终由 `BUILD_LOCK_OPS`(`kernel/locking/spinlock.c:67`)生成的 `__raw_spin_lock_irqsave()` 完成:

```c
static unsigned long __lockfunc __raw_spin_lock_irqsave(raw_spinlock_t *lock)
{
	unsigned long flags;

	for (;;) {
		preempt_disable();
		local_irq_save(flags);
		if (likely(do_raw_spin_trylock(lock)))
			break;
		local_irq_restore(flags);
		preempt_enable();

		arch_spin_relax(&lock->raw_lock);
	}

	return flags;
}
```

三个变体的差别:

| 变体 | 额外动作 | 适用场景 |
| ---- | -------- | -------- |
| `spin_lock()` | `preempt_disable()` | 临界区不会被硬/软中断打断 |
| `spin_lock_bh()` | 关中断 + `local_bh_disable()` | 数据会被软中断访问 |
| `spin_lock_irq()` | 关中断(不保存 flags) | 数据会被硬中断访问,且当前中断必开 |
| `spin_lock_irqsave()` | 关中断 + 保存 flags | **最通用**:不确定当前中断状态 |

`spin_lock_irqsave()` 之所以最通用,是因为它把"调用前中断是否开着"记在 `flags` 里,解锁时按原样恢复;`spin_lock_irq()` 则无条件开中断,若调用前中断本就关着会破坏状态。

### 3.4 mutex 快路径与慢路径

```mermaid
flowchart TD
    A[mutex_lock] --> B{owner == 0?}
    B -- 是 --> C[cmpxchg 0 → current 成功]
    B -- 否 --> D[mutex_optimistic_spin]
    D --> E{owner 在运行且未释放?}
    E -- 是 --> F[osq_lock 排队 + 忙等 owner]
    F --> G{拿到锁?}
    G -- 是 --> C
    G -- 否 --> H[wait_lock + FIFO 入队]
    H --> I[schedule 睡眠]
    I --> J{被唤醒/被 handoff?}
    J -- 是 --> K[尝试接管]
    K --> C
    J -- 否 --> I
```

- **快路径**(`kernel/locking/mutex.c:153`):一次 `atomic_long_try_cmpxchg_acquire(&lock->owner, &zero, curr)`,把 `owner` 从 0 改成当前 task 指针。
- **乐观自旋**(`kernel/locking/mutex.c:474`):若持有者正在运行,先在 OSQ(optimistic spin queue,一个 MCS 锁)上排队,再忙等 `owner` 变化。这样既避免"睡眠—唤醒"的开销,又避免所有竞争者同时弹跳锁字。
- **慢路径**(`kernel/locking/mutex.c:609`):拿 `wait_lock`,按 FIFO 入队,`set_current_state()` 后 `schedule()`;被唤醒后重新尝试,或接受 `HANDOFF`。
- **解锁**(`kernel/locking/mutex.c:576`):快路径 `cmpxchg current → 0`;若带 `WAITERS` 则进慢路径(`kernel/locking/mutex.c:981`),唤醒队首,或在 `HANDOFF` 时把 `owner` 直接改成队首 task。

### 3.5 rtmutex 的优先级继承

```mermaid
sequenceDiagram
    participant L as 低优先级任务 L(持锁)
    participant H as 高优先级任务 H(等锁)
    participant M as 中优先级任务 M
    H->>L: rt_mutex_lock 阻塞
    Note over H,L: rt_mutex_adjust_prio_chain 沿 blocked_on 链上溯
    L-->>H: 继承 H 的优先级(提升)
    Note over M: M 无法抢占 L
    L->>H: 解锁,唤醒 H
    Note over L: 恢复原优先级(deboost)
```

`rt_mutex_adjust_prio_chain()`(`kernel/locking/rtmutex.c:686`)沿"`task` 阻塞在哪个锁 → 该锁的 `owner` 是谁 → 它又阻塞在哪个锁"的链条逐级上溯,把高优先级等待者的优先级传给持有者。链条长度上限 `max_lock_depth = 1024`(`kernel/locking/rtmutex_api.c:14`),超过则 `-EDEADLK`。这正是 `ww_mutex`、futex PI 和 PREEMPT_RT 自旋锁能抑制优先级反转的机制。

### 3.6 lockdep:把加锁顺序变成图

```mermaid
flowchart LR
    A[lock_acquire] --> B[__lock_acquire]
    B --> C[lookup_chain_cache_add]
    C --> D{新的依赖链?}
    D -- 否 --> E[直接返回]
    D -- 是 --> F[validate_chain]
    F --> G[check_deadlock]
    F --> H[check_prevs_add]
    H --> I[加入 locks_after / locks_before]
    G --> J{发现环?}
    J -- 是 --> K[打印死锁报告]
```

`lock_acquire()`(`kernel/locking/lockdep.c:5899`)是所有锁的统一入口:`spin_acquire`/`mutex_acquire` 宏(`include/linux/lockdep.h:516`、`:535`)最终都调用它。`validate_chain()`(`kernel/locking/lockdep.c:3905`)做两件事:

1. `check_deadlock()` —— 检查是否重复获取同一锁类、是否违反 IRQ 上下文约束;
2. `check_prevs_add()` —— 把"持有 A 时获取 B"记成依赖边 `A → B`,并用链缓存避免重复的 O(N²) 检查。

一旦图中出现环,lockdep 打印 `possible circular locking deadlock` 并关闭自身(`debug_locks = 0`)。

## 4. 关键代码走读

### 4.1 `include/asm-generic/qspinlock.h:108(queued_spin_lock)`:快路径

```c
static __always_inline void queued_spin_lock(struct qspinlock *lock)
{
	int val = 0;

	if (likely(atomic_try_cmpxchg_acquire(&lock->val, &val, _Q_LOCKED_VAL)))
		return;

	queued_spin_lock_slowpath(lock, val);
}
```

- 期望值 `val = 0` 表示"锁字全 0"(无持有者、无 pending、无队列)。
- 成功时直接写入 `_Q_LOCKED_VAL`(即 `1 << 0`),`acquire` 语义保证临界区不会被重排到加锁之前。
- 失败时把读到的旧值传给慢路径,省去一次重新加载。

### 4.2 `kernel/locking/qspinlock.c:152(queued_spin_lock_slowpath)`:pending 与 MCS

```c
void __lockfunc queued_spin_lock_slowpath(struct qspinlock *lock, u32 val)
{
	struct mcs_spinlock *prev, *next, *node;
	u32 old, tail;
	int idx;

	/* ... PV 与 virt_spin_lock 快捷路径 ... */

	/* 1. 等 pending → locked 的交接完成,有界自旋保证前进 */
	if (val == _Q_PENDING_VAL) {
		int cnt = _Q_PENDING_LOOPS;
		val = atomic_cond_read_relaxed(&lock->val,
					       (VAL != _Q_PENDING_VAL) || !cnt--);
	}

	/* 2. 已有竞争,直接排队 */
	if (val & ~_Q_LOCKED_MASK)
		goto queue;

	/* 3. 置 pending 并尝试接管 */
	val = queued_fetch_set_pending_acquire(lock);
	if (unlikely(val & ~_Q_LOCKED_MASK)) {
		if (!(val & _Q_PENDING_MASK))
			clear_pending(lock);
		goto queue;
	}

	/* 4. 等 owner 释放,然后 0,1,0 → 0,0,1 */
	if (val & _Q_LOCKED_MASK)
		smp_cond_load_acquire(&lock->locked, !VAL);
	clear_pending_set_locked(lock);
	return;

queue:
	node = this_cpu_ptr(&qnodes[0].mcs);
	idx = node->count++;
	tail = encode_tail(smp_processor_id(), idx);

	/* ... 初始化 node,再次 trylock ... */

	old = xchg_tail(lock, tail);
	next = NULL;

	if (old & _Q_TAIL_MASK) {
		prev = decode_tail(old, qnodes);
		WRITE_ONCE(prev->next, node);      /* 链接到前驱 */
		pv_wait_node(node, prev);
		arch_mcs_spin_lock_contended(&node->locked);  /* 自旋本节点 */
		next = READ_ONCE(node->next);
		if (next)
			prefetchw(next);
	}

	/* ... 成为队首,等 locked/pending 清零,置 locked 并唤醒后继 ... */
	__this_cpu_dec(qnodes[0].mcs.count);
}
```

关键点:

- **`pending` 是"快路径的延伸"**:第二个竞争者不立刻排队,而是先占 `pending` 位,等第一个持有者释放后直接接管(`0,1,0 → 0,0,1`),省掉一次 MCS 出队。
- **`xchg_tail()` 是发布点**:它把自己的 `(cpu, idx)` 写进锁字并取回旧队尾。旧队尾非空时,通过 `WRITE_ONCE(prev->next, node)` 把自己挂到前驱后面,然后只自旋 `node->locked`。
- **嵌套安全**:`qnodes[]` 按 `idx` 分四层,NMI 里再拿锁也不会覆盖外层正在使用的节点。
- **解锁**:队首把 `locked` 清零;若有后继,则通过 `arch_mcs_spin_unlock_contended(&next->locked)` 把后继节点的 `locked` 置 1,后继随即接管。

### 4.3 `kernel/locking/spinlock.c:67(BUILD_LOCK_OPS)`:`_irqsave` 的真实展开

```c
#define BUILD_LOCK_OPS(op, locktype, lock_ctx_op)			\
static void __lockfunc __raw_##op##_lock(locktype##_t *lock)		\
	lock_ctx_op(lock)						\
{									\
	for (;;) {							\
		preempt_disable();					\
		if (likely(do_raw_##op##_trylock(lock)))		\
			break;						\
		preempt_enable();					\
									\
		arch_##op##_relax(&lock->raw_lock);			\
	}								\
}									\
									\
static unsigned long __lockfunc __raw_##op##_lock_irqsave(locktype##_t *lock) \
{									\
	unsigned long flags;						\
									\
	for (;;) {							\
		preempt_disable();					\
		local_irq_save(flags);					\
		if (likely(do_raw_##op##_trylock(lock)))		\
			break;					\
		local_irq_restore(flags);				\
		preempt_enable();					\
									\
		arch_##op##_relax(&lock->raw_lock);			\
	}								\
									\
	return flags;							\
}									\
									\
static void __lockfunc __raw_##op##_lock_bh(locktype##_t *lock)		\
{									\
	unsigned long flags;						\
									\
	flags = _raw_##op##_lock_irqsave(lock);				\
	local_bh_disable();						\
	local_irq_restore(flags);					\
}
```

- `preempt_disable()` 让 `spin_lock()` 天然成为 RCU 读侧临界区(见 [20-rcu.md](./20-rcu.md))。
- `_irqsave` 在**关中断之后**才尝试拿锁,保证"保存的 flags"和"实际关中断"之间不会被中断打断。
- `_bh` 的实现是"先 `_irqsave`,再 `local_bh_disable()`,最后恢复中断":这样软中断被关掉,硬中断仍可短暂打开,减少中断延迟。

### 4.4 `kernel/locking/mutex.c:153(__mutex_trylock_fast)` 与 `:609(__mutex_lock_common)`

快路径:

```c
static __always_inline bool __mutex_trylock_fast(struct mutex *lock)
{
	unsigned long curr = (unsigned long)current;
	unsigned long zero = 0UL;

	if (atomic_long_try_cmpxchg_acquire(&lock->owner, &zero, curr))
		return true;

	return false;
}
```

慢路径的核心等待循环(节选):

```c
	raw_spin_lock_irqsave(&lock->wait_lock, flags);
	if (__mutex_trylock(lock))
		goto skip_wait;

	waiter.task = current;
	__mutex_add_waiter(lock, &waiter, NULL);   /* FIFO 入队 */

	raw_spin_lock(&current->blocked_lock);
	__set_task_blocked_on(current, lock);
	set_current_state(state);
	for (;;) {
		bool first;

		if (__mutex_trylock(lock))
			break;

		raw_spin_unlock(&current->blocked_lock);
		if (signal_pending_state(state, current)) {
			ret = -EINTR;
			goto err;
		}

		raw_spin_unlock_irqrestore_wake(&lock->wait_lock, flags, &wake_q);
		schedule_preempt_disabled();

		first = lock->first_waiter == &waiter;
		raw_spin_lock_irqsave(&lock->wait_lock, flags);
		raw_spin_lock(&current->blocked_lock);
		__set_task_blocked_on(current, lock);
		set_current_state(state);

		if (__mutex_trylock_or_handoff(lock, first))
			break;

		if (first) {
			__clear_task_blocked_on(current, lock);
			raw_spin_unlock(&current->blocked_lock);
			raw_spin_unlock_irqrestore(&lock->wait_lock, flags);

			opt_acquired = mutex_optimistic_spin(lock, ww_ctx, &waiter);

			raw_spin_lock_irqsave(&lock->wait_lock, flags);
			raw_spin_lock(&current->blocked_lock);
			__set_task_blocked_on(current, lock);
			set_current_state(state);

			if (opt_acquired)
				break;
		}
	}
```

- `set_current_state()` 必须在检查条件之后、`schedule()` 之前,配合 `trylock` 避免丢失唤醒。
- `first` 表示自己是队首:队首有权做乐观自旋,也有权接受 `HANDOFF`。
- `schedule_preempt_disabled()` 与外层 `preempt_disable()` 配对,保证睡眠前后抢占计数一致。

### 4.5 `kernel/locking/rtmutex.c:686(rt_mutex_adjust_prio_chain)`:PI 链

```c
static int __sched rt_mutex_adjust_prio_chain(struct task_struct *task,
					      enum rtmutex_chainwalk chwalk,
					      struct rt_mutex_base *orig_lock,
					      struct rt_mutex_base *next_lock,
					      struct rt_mutex_waiter *orig_waiter,
					      struct task_struct *top_task)
{
	struct rt_mutex_waiter *waiter, *top_waiter = orig_waiter;
	int ret = 0, depth = 0;
	struct rt_mutex_base *lock;
	bool detect_deadlock;
	bool requeue = true;

	detect_deadlock = rt_mutex_cond_detect_deadlock(orig_waiter, chwalk);

 again:
	if (++depth > max_lock_depth) {
		/* ... 打印警告并返回 -EDEADLK ... */
	}

 retry:
	raw_spin_lock_irq(&task->pi_lock);
	waiter = task->pi_blocked_on;

	if (!waiter)
		goto out_unlock_pi;

	if (orig_waiter && !rt_mutex_owner(orig_lock))
		goto out_unlock_pi;

	if (next_lock != waiter->lock)
		goto out_unlock_pi;

	/* ... 处理 ww_mutex 造成的"伪环",决定是否继续上溯 ... */

	if (top_waiter) {
		if (!task_has_pi_waiters(task))
			goto out_unlock_pi;
		if (top_waiter != task_top_pi_waiter(task)) {
			if (!detect_deadlock)
				goto out_unlock_pi;
			else
				requeue = false;
		}
	}

	/* ... 逐级调整优先级,递归/循环处理下一个 owner ... */
}
```

- 链条以 `task->pi_blocked_on` 为线索:当前任务阻塞在哪个锁、该锁的 owner 是谁。
- `max_lock_depth` 防止异常长的链导致栈/时间爆炸。
- `detect_deadlock` 只在显式要求时开启,因为它会显著增加链遍历成本。

### 4.6 `kernel/locking/lockdep.c:5899(lock_acquire)`:统一入口

```c
void lock_acquire(struct lockdep_map *lock, unsigned int subclass,
		  int trylock, int read, int check,
		  struct lockdep_map *nest_lock, unsigned long ip)
{
	unsigned long flags;

	trace_lock_acquire(lock, subclass, trylock, read, check, nest_lock, ip);

	if (!debug_locks)
		return;

	kasan_check_byte(lock);

	if (unlikely(!lockdep_enabled())) {
		/* ... NMI 下只做 verify_lock_unused ... */
		return;
	}

	raw_local_irq_save(flags);
	check_flags(flags);

	lockdep_recursion_inc();
	__lock_acquire(lock, subclass, trylock, read, check,
		       irqs_disabled_flags(flags), nest_lock, ip, 0, 0, 0,
		       ++current->lockdep_seq);
	lockdep_recursion_finish();
	raw_local_irq_restore(flags);
}
```

- `debug_locks` 是全局开关:一旦报告过死锁,后续检查直接跳过。
- `lockdep_enabled()` 处理 NMI/早期启动等特殊场景。
- `irqs_disabled_flags(flags)` 把当前 IRQ 状态记进 `held_lock`,供 `check_deadlock()` 判断"在关中断时获取睡眠锁"这类违规。

### 4.7 `kernel/locking/spinlock_rt.c:46(__rt_spin_lock)`:RT 变体

```c
static __always_inline void __rt_spin_lock(spinlock_t *lock)
{
	lockdep_assert(!current->pi_blocked_on);

	if (unlikely(!rt_mutex_cmpxchg_acquire(rtm, NULL, current)))
		rtlock_slowlock(rtm);
}

void __sched rt_spin_lock(spinlock_t *lock) __acquires(RCU)
{
	spin_acquire(&lock->dep_map, 0, 0, _RET_IP_);
	__rt_spin_lock(lock);
	rcu_read_lock();
	migrate_disable();
}
```

- RT 的 `spin_lock()` 快路径仍是 `cmpxchg`,但慢路径 `rtlock_slowlock()` 会睡眠,因此持锁期间必须能被调度。
- `rcu_read_lock()` + `migrate_disable()` 用来补齐非 RT 自旋锁"关抢占"带来的两个副作用:阻止 RCU 宽限期结束、阻止任务迁移。
- `rt_spin_unlock()` 里 `rcu_read_unlock()` 必须放在最后,否则会出现注释中描述的 UAF:释放锁后对象被 `kfree_rcu()` 回收,而另一个 CPU 还在 `rt_mutex_cmpxchg_release()` 里访问它。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_SMP` | 启用 queued spinlock | `CONFIG_QUEUED_SPINLOCKS` 的默认值 |
| `CONFIG_QUEUED_SPINLOCKS` | 使用 qspinlock 而非 ticket lock | `arch_spin_lock()` 实现 |
| `CONFIG_PARAVIRT_SPINLOCKS` | PV 环境下的锁扩展 | `qspinlock_paravirt.h`、`pv_wait_node()` |
| `CONFIG_MUTEX_SPIN_ON_OWNER` | mutex 乐观自旋 | `lock->osq`、`mutex_optimistic_spin()`(`kernel/Kconfig.locks:227`) |
| `CONFIG_DEBUG_SPINLOCK` | 自旋锁魔法数/持有者检查 | `magic`、`owner_cpu`、`owner` 字段 |
| `CONFIG_DEBUG_MUTEXES` | mutex 严格语义检查 | `MUTEX_WARN_ON`、`debug_mutex_*()` |
| `CONFIG_DEBUG_RT_MUTEXES` | rtmutex 自检 | `rtmutex_debug.c` |
| `CONFIG_LOCKDEP` | 锁依赖图基础设施 | `struct lockdep_map`、`held_locks[]` |
| `CONFIG_PROVE_LOCKING` | 开启死锁检测 | `validate_chain()`、`check_deadlock()`(`lib/Kconfig.debug:1406`) |
| `CONFIG_DEBUG_LOCK_ALLOC` | 为每把锁分配 lockdep map | `lockdep_map` 字段、`spin_acquire` |
| `CONFIG_DEBUG_ATOMIC_SLEEP` | 检测原子上下文睡眠 | `__might_resched()`(`lib/Kconfig.debug:1615`) |
| `CONFIG_DEBUG_LOCKING_API_SELFTESTS` | 锁 API 自检 | 启动时跑 `locking-selftest` |
| `CONFIG_PREEMPT_RT` | `spinlock_t`/`mutex` 改为 rtmutex | `include/linux/spinlock_types.h:51`、`include/linux/mutex_types.h:62` |
| `CONFIG_RCU_EXPERT` | 解锁 RCU 专家选项 | 不影响锁,但常与 RT 一起评估 |

运行期开关:

- `lockdep` 可用 `debug_locks` 关闭;`/proc/lockdep*` 查看依赖图与统计;
- `rcutorture`/`locktorture` 可用于压力测试(见 `kernel/locking/locktorture.c`);
- `max_lock_depth`(`kernel/locking/rtmutex_api.c:14`)可通过 sysctl 调整。

## 6. 与其他模块的交互

- **中断子系统**:`spin_lock_irqsave()` 是中断上下文与进程上下文共享数据的标准做法;线程化中断的 `thread_fn` 运行在进程上下文,可以用 `mutex`。见 [07-irq.md](../interrupt/07-irq.md)、[08-softirq.md](../interrupt/08-softirq.md)。
- **调度器**:`rq->lock`、`pi_lock` 都是 `raw_spinlock_t`,因为调度器本身不能在拿锁时睡眠;`rtmutex` 的 PI 直接修改 `task->prio`。见 [05-sched.md](../process/05-sched.md)、[06-task-struct.md](../process/06-task-struct.md)。
- **RCU**:`rcu_read_lock()` 在非抢占内核里就是 `preempt_disable()`,因此"RCU 读侧临界区"与"持自旋锁"在内存序上高度相关;RCU 回调还常用来延迟释放被锁保护的对象。见 [20-rcu.md](./20-rcu.md)。
- **工作队列**:`worker_pool->lock` 是 `raw_spinlock_t`,所有 `pwq`/`worklist` 的修改都在它保护下进行。见 [21-workqueue.md](./21-workqueue.md)。
- **内存管理**:页表锁 `ptl`、`mm->page_table_lock` 是自旋锁;`SLAB_TYPESAFE_BY_RCU` 依赖 RCU 而非锁来保证类型安全。见 [11-mm-page-table.md](../memory/11-mm-page-table.md)、[13-mm-slub.md](../memory/13-mm-slub.md)。

## 7. 参考资料

### 官方文档

- `Documentation/locking/spinlocks.rst` —— 自旋锁 API 与上下文规则
- `Documentation/locking/mutex-design.rst` —— mutex 的设计(乐观自旋、OSQ)
- `Documentation/locking/rt-mutex-design.rst` —— rtmutex 与优先级继承
- `Documentation/locking/lockdep-design.rst` —— lockdep 的内部设计
- `Documentation/locking/locktypes.rst` —— 锁分类、嵌套规则与 PREEMPT_RT 差异
- `Documentation/locking/ww-mutex-design.rst` —— wound/wait mutex

### 相关文档

- [20-rcu.md](./20-rcu.md) —— RCU:读侧无锁与宽限期
- [21-workqueue.md](./21-workqueue.md) —— 工作队列:cmwq 与延迟执行
- [49-wait-queue.md](./49-wait-queue.md) —— 等待队列:锁释放后的延迟唤醒
- [50-completion-semaphore.md](./50-completion-semaphore.md) —— 完成量与信号量:可睡眠同步原语
- [51-rwlock-rwsem.md](./51-rwlock-rwsem.md) —— 读写锁:qrwlock/rwsem 的快慢路径
- [52-seqlock.md](./52-seqlock.md) —— 序列锁:读侧无锁重试
- [54-atomic-barrier.md](./54-atomic-barrier.md) —— 原子操作与内存屏障
- [55-percpu-sync.md](./55-percpu-sync.md) —— local_lock 与 percpu-refcount
- [56-ww-mutex.md](./56-ww-mutex.md) —— ww_mutex:事务锁与死锁避免
- [07-irq.md](../interrupt/07-irq.md) —— 硬中断:中断上下文的锁约定
- [08-softirq.md](../interrupt/08-softirq.md) —— 软中断:下半部与锁的关系
- [05-sched.md](../process/05-sched.md) —— 调度器:`rq->lock` 与 `pi_lock`
