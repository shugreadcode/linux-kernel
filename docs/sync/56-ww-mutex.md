# 56 ww_mutex: wound/wait 事务锁

> **对应源码**:`include/linux/ww_mutex.h`、`kernel/locking/ww_mutex.h`、`kernel/locking/mutex.c`、`kernel/locking/ww_rt_mutex.c`、`include/linux/dma-resv.h`
> **内核版本**:v7.3.9

## 1. 概述

`ww_mutex`(wound/wait mutex,创伤/等待互斥锁)是内核为**事务型加锁**准备的锁:一次事务需要按某种顺序获取多把锁,如果多个事务以不同顺序获取,就可能形成 AB-BA 死锁。普通 `mutex` 只能靠 lockdep 在开发阶段发现;`ww_mutex` 在运行时用**时间戳(stamp)**给事务排序,并允许在死锁即将发生时让其中一个事务"后退"(返回 `-EDEADLK`),从而打破环。

它主要服务于 GPU/显示驱动的 `dma_resv`(reservation 对象):一个 buffer 可能被多个驱动、多个 ring 以不同顺序锁定,必须有一种机制在运行时解决锁序冲突。

`ww_mutex` 支持两种死锁处理策略,由 `struct ww_class.is_wait_die` 决定:

| 策略 | 谁后退 | 说明 |
| ---- | ------ | ---- |
| **Wait-Die**(等待-死亡) | **较新**的事务 | 新事务请求被旧事务持有的锁时,新事务返回 `-EDEADLK` |
| **Wound-Wait**(创伤-等待) | **较旧**的事务 | 旧事务请求被新事务持有的锁时,把新事务标记为 `wounded`;新事务在下一次检查时返回 `-EDEADLK` |

两种策略都保证:如果所有事务都按 stamp 从小到大获取锁,就不会死锁;如果违反顺序,冲突的一方会收到 `-EDEADLK`,调用者必须释放已持有的 `ww_mutex`,然后用 `ww_mutex_lock_slow()` 等待目标锁。

## 2. 关键数据结构

### 2.1 `struct ww_class`:锁类与策略

`include/linux/ww_mutex.h:39`:

```c
struct ww_class {
	atomic_long_t stamp;
	struct lock_class_key acquire_key;
	struct lock_class_key mutex_key;
	const char *acquire_name;
	const char *mutex_name;
	unsigned int is_wait_die;
};
```

- `stamp`:全局单调递增的时间戳,`ww_acquire_init()` 每次调用 `atomic_long_inc_return_relaxed()` 取一个新值;stamp 越小,事务越"老"。
- `is_wait_die`:选择 Wait-Die 还是 Wound-Wait;同一个 `ww_class` 下的所有 `ww_mutex` 必须使用同一种策略,不能混用。
- `acquire_key`/`mutex_key`:lockdep 用的两个锁类 key,分别对应 acquire context 和 mutex。

定义一个类的宏:

```c
#define DEFINE_WD_CLASS(classname) \
	struct ww_class classname = __WW_CLASS_INITIALIZER(classname, 1)

#define DEFINE_WW_CLASS(classname) \
	struct ww_class classname = __WW_CLASS_INITIALIZER(classname, 0)
```

`DEFINE_WD_CLASS` 是 Wait-Die,`DEFINE_WW_CLASS` 是 Wound-Wait。`dma_resv` 使用的是 `reservation_ww_class`(`include/linux/dma-resv.h:48`)。

### 2.2 `struct ww_mutex`:mutex + 事务上下文

`include/linux/ww_mutex.h:48`:

```c
context_lock_struct(ww_mutex) {
	struct WW_MUTEX_BASE base;
	struct ww_acquire_ctx *ctx;
#ifdef DEBUG_WW_MUTEXES
	struct ww_class *ww_class;
#endif
};
```

- `base`:非 RT 下是 `struct mutex`,RT 下是 `struct rt_mutex`(`WW_MUTEX_BASE` 宏,`include/linux/ww_mutex.h:30-36`);
- `ctx`:当前持有这把锁的事务上下文;`NULL` 表示未持有或持有者没有 context;
- `ww_class`:仅调试时存在,用于检查"用同一个 context 获取了不同类的锁"。

### 2.3 `struct ww_acquire_ctx`:事务上下文

`include/linux/ww_mutex.h:56`:

```c
context_lock_struct(ww_acquire_ctx) {
	struct task_struct *task;
	unsigned long stamp;
	unsigned int acquired;
	unsigned short wounded;
	unsigned short is_wait_die;
#ifdef DEBUG_WW_MUTEXES
	unsigned int done_acquire;
	struct ww_class *ww_class;
	void *contending_lock;
#endif
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map dep_map;
	struct lockdep_map first_lock_dep_map;
#endif
#ifdef CONFIG_DEBUG_WW_MUTEX_SLOWPATH
	unsigned int deadlock_inject_interval;
	unsigned int deadlock_inject_countdown;
#endif
};
```

- `stamp`:事务的时间戳,由 `ww_acquire_init()` 从 `ww_class->stamp` 取得;
- `acquired`:当前事务已获取的 `ww_mutex` 数量;`0` 表示还没拿任何锁,此时死锁检测可以"无代价"地失败;
- `wounded`:Wound-Wait 下被旧事务"创伤"的标志;
- `is_wait_die`:从 `ww_class` 复制策略,避免每次判断都解引用 class;
- `contending_lock`:调试用,记录导致 `-EDEADLK` 的那把锁,确保 die 之后只对它调用 slowpath;
- `dep_map`/`first_lock_dep_map`:lockdep 用来表达"事务获取了多把锁"的伪锁。

## 3. 核心流程

### 3.1 事务生命周期

```mermaid
sequenceDiagram
    participant T as 事务
    participant C as ww_acquire_ctx
    participant L1 as ww_mutex A
    participant L2 as ww_mutex B
    T->>C: ww_acquire_init(ctx, class) 取 stamp
    T->>L1: ww_mutex_lock(A, ctx)
    alt 成功
        T->>L1: A->ctx = ctx, ctx->acquired++
    else -EDEADLK
        T->>L1: 释放已持有的 B
        T->>L1: ww_mutex_lock_slow(A, ctx)
    end
    T->>L2: ww_mutex_lock(B, ctx)
    T->>C: ww_acquire_done(ctx) 可选
    Note over T: 使用被锁保护的数据
    T->>L2: ww_mutex_unlock(B)
    T->>L1: ww_mutex_unlock(A)
    T->>C: ww_acquire_fini(ctx)
```

`ww_acquire_init()`(`include/linux/ww_mutex.h:143`)做三件事:记录 `current`、取 stamp、把 `acquired`/`wounded`/`is_wait_die` 初始化。`ww_acquire_done()`(`:183`)只是调试标记,表示"获取阶段结束,之后不应该再用这个 ctx 加锁";`ww_acquire_fini()`(`:201`)释放 lockdep 的伪锁,并检查 `acquired == 0`。

### 3.2 stamp 排序:`__ww_ctx_less()`

`kernel/locking/ww_mutex.h:262`:

```c
static inline bool
__ww_ctx_less(struct ww_acquire_ctx *a, struct ww_acquire_ctx *b)
{
#ifdef WW_RT
	/* RT 下先比较实时优先级,再比较 deadline,最后比较 stamp */
	...
#endif
	/* FIFO order tie break -- bigger is younger */
	return (signed long)(a->stamp - b->stamp) > 0;
}
```

- 非 RT 下只比较 stamp:`a->stamp > b->stamp` 表示 `a` 比 `b` **年轻**(创建得更晚),所以 `a` "小于" `b`(优先级更低)。
- 使用 `(signed long)` 做回绕比较,因为 stamp 是 `unsigned long`,可能回绕;只要事务生命周期远小于 2^63 次加锁,这个比较就是正确的。
- RT 下先比较 `task->prio` 和 deadline,因为 rtmutex 的等待队列按优先级组织,stamp 只用于同优先级的 FIFO 决胜。

### 3.3 Wait-Die 与 Wound-Wait 的判定

`__ww_mutex_check_kill()`(`kernel/locking/ww_mutex.h:503`)主要在**等待者被唤醒、重新检查是否获取锁之前**被调用(`kernel/locking/mutex.c:719`);入队时的 Wait-Die 判定由 `__ww_mutex_add_waiter()` 直接调用 `__ww_mutex_kill()` 完成(见 §3.4)。

```c
static inline int
__ww_mutex_check_kill(struct MUTEX *lock, struct MUTEX_WAITER *waiter,
		      struct ww_acquire_ctx *ctx)
{
	struct ww_mutex *ww = container_of(lock, struct ww_mutex, base);
	struct ww_acquire_ctx *hold_ctx = READ_ONCE(ww->ctx);
	struct MUTEX_WAITER *cur;

	if (ctx->acquired == 0)
		return 0;

	if (!ctx->is_wait_die) {
		if (ctx->wounded)
			return __ww_mutex_kill(lock, ctx);

		return 0;
	}

	if (hold_ctx && __ww_ctx_less(ctx, hold_ctx))
		return __ww_mutex_kill(lock, ctx);

	for (cur = __ww_waiter_prev(lock, waiter); cur;
	     cur = __ww_waiter_prev(lock, cur)) {
		if (!cur->ww_ctx)
			continue;
		return __ww_mutex_kill(lock, ctx);
	}

	return 0;
}
```

- `acquired == 0`:当前事务还没拿任何锁,即使发生冲突也可以直接失败,不会留下"半持有"状态;所以不需要检查,直接继续获取。
- **Wound-Wait**:只检查 `ctx->wounded`;如果被旧事务创伤,就调用 `__ww_mutex_kill()` 返回 `-EDEADLK`。
- **Wait-Die**:先看锁的持有者是否比自己老(`__ww_ctx_less(ctx, hold_ctx)`),是则自杀;再沿等待队列向前找,只要前面有一个带 context 的等待者(它必然比自己老,因为队列按 stamp 排序),也自杀。
- `__ww_mutex_kill()`(`:475`)只有在 `ctx->acquired > 0` 时才返回 `-EDEADLK`;如果还没拿锁,返回 0 让调用者继续尝试(因为此时失败也没有代价)。

### 3.4 入队:`__ww_mutex_add_waiter()`

`kernel/locking/ww_mutex.h:552` 是算法的核心:

```c
	for (cur = __ww_waiter_last(lock); cur;
	     cur = __ww_waiter_prev(lock, cur)) {

		if (!cur->ww_ctx)
			continue;

		if (__ww_ctx_less(ww_ctx, cur->ww_ctx)) {
			if (is_wait_die) {
				int ret = __ww_mutex_kill(lock, ww_ctx);
				if (ret)
					return ret;
			}
			break;
		}

		pos = cur;
		__ww_mutex_die(lock, cur, ww_ctx, wake_q);
	}

	__ww_waiter_add(lock, waiter, pos);
```

- 从队尾向前扫描,找到第一个**比自己老**的带 context 等待者,插在它前面;没有 context 的等待者按 FIFO 夹在中间,不会被饿死。
- **Wait-Die**:如果发现前面有更老的等待者,当前事务直接 `-EDEADLK`,不再排队;否则对后面的年轻等待者调用 `__ww_mutex_die()` 唤醒它们去死。
- **Wound-Wait**:入队后检查锁的持有者,如果持有者比自己年轻,调用 `__ww_mutex_wound()` 设置 `hold_ctx->wounded = 1` 并唤醒它(`kernel/locking/ww_mutex.h:341`)。

### 3.5 快路径的竞争:`ww_mutex_set_context_fastpath()`

`ww_mutex_lock()` 的快路径是普通 `mutex_lock()`;成功后调用 `ww_mutex_set_context_fastpath()`(`kernel/locking/ww_mutex.h:432`)设置 `lock->ctx = ctx` 并 `ctx->acquired++`。但快路径没有持 `wait_lock`,可能与正在入队的等待者竞争:

```c
	ww_mutex_lock_acquired(lock, ctx);

	smp_mb(); /* 见下面的配对注释 */

	has_waiters = data_race(__ww_mutex_has_waiters(&lock->base));
	if (likely(!has_waiters))
		return;

	lock_wait_lock(&lock->base, &flags);
	__ww_mutex_check_waiters(&lock->base, ctx, &wake_q);
	preempt_disable();
	unlock_wait_lock(&lock->base, &flags);
	wake_up_q(&wake_q);
	preempt_enable();
```

- `smp_mb()` 与 `__ww_mutex_add_waiter()` 中的 `smp_mb()` 配对,保证"设置 `ww->ctx`"与"检查 `MUTEX_FLAG_WAITERS`"的顺序;
- 如果发现等待者,就持 `wait_lock` 调用 `__ww_mutex_check_waiters()`(`:407`),让年轻等待者去死或创伤自己;
- 唤醒在锁外通过 `wake_q` 完成,避免持自旋锁调用调度器。

### 3.6 RT 变体:`kernel/locking/ww_rt_mutex.c`

`CONFIG_PREEMPT_RT` 下,`WW_MUTEX_BASE` 变成 `struct rt_mutex`,`kernel/locking/ww_mutex.h` 的 `MUTEX`/`MUTEX_WAITER` 宏也随之切换(`WW_RT` 分支,`:120-192`):

- 等待队列是 rtmutex 的红黑树,按 `task->prio`/deadline 排序;
- `ww_mutex_lock()` 的慢路径调用 `__rt_mutex_lock()`,支持优先级继承;
- `__ww_ctx_less()` 先比较 `task->prio`,再比较 deadline,最后比较 stamp(`:262-298`);
- `kernel/locking/ww_rt_mutex.c` 提供 `ww_mutex_trylock()`(`:12`)、`ww_mutex_lock()`(`:78`)、`ww_mutex_lock_interruptible()`(`:85`)、`ww_mutex_unlock()`(`:92`)的包装。

## 4. 关键代码走读

### 4.1 `kernel/locking/ww_mutex.h:552(__ww_mutex_add_waiter)`:按 stamp 插入

```c
	for (cur = __ww_waiter_last(lock); cur;
	     cur = __ww_waiter_prev(lock, cur)) {

		if (!cur->ww_ctx)
			continue;

		if (__ww_ctx_less(ww_ctx, cur->ww_ctx)) {
			if (is_wait_die) {
				int ret = __ww_mutex_kill(lock, ww_ctx);
				if (ret)
					return ret;
			}
			break;
		}

		pos = cur;
		__ww_mutex_die(lock, cur, ww_ctx, wake_q);
	}

	__ww_waiter_add(lock, waiter, pos);
```

- 队列从队尾向队首扫描,`pos` 记录插入点;`__ww_waiter_add(lock, waiter, pos)` 把新等待者插到 `pos` 之前;
- `__ww_ctx_less(ww_ctx, cur->ww_ctx)` 为真表示当前事务比 `cur` 年轻,应排在 `cur` 之后(即 `pos` 保持不变),并停止扫描;
- Wait-Die 下,发现更老的等待者就立刻失败,避免"排队后又必须死"的无谓等待;
- Wound-Wait 下,入队后调用 `__ww_mutex_wound()`,如果锁的持有者比自己年轻,就把它标记为 wounded 并唤醒。

### 4.2 `kernel/locking/ww_mutex.h:503(__ww_mutex_check_kill)`:醒来后的自检

```c
	if (ctx->acquired == 0)
		return 0;

	if (!ctx->is_wait_die) {
		if (ctx->wounded)
			return __ww_mutex_kill(lock, ctx);

		return 0;
	}

	if (hold_ctx && __ww_ctx_less(ctx, hold_ctx))
		return __ww_mutex_kill(lock, ctx);
```

- `acquired == 0` 是"无代价失败"的快捷路径;
- Wound-Wait 只看 `wounded`,因为创伤是由旧事务在入队/持锁时设置的;
- Wait-Die 看"锁的持有者"是否比自己老;如果持有者年轻,再沿队列向前找更老的等待者。

### 4.3 `kernel/locking/ww_mutex.h:341(__ww_mutex_wound)`:创伤持有者

```c
	if (ww_ctx->acquired > 0 && __ww_ctx_less(hold_ctx, ww_ctx)) {
		hold_ctx->wounded = 1;

		if (owner != current) {
			clear_task_blocked_on(owner, NULL);
			wake_q_add(wake_q, owner);
		}
		return true;
	}
```

- 只有当前事务已经持有锁(`acquired > 0`)时才需要创伤别人;否则直接失败即可;
- `__ww_ctx_less(hold_ctx, ww_ctx)` 表示持有者比当前事务年轻;
- `clear_task_blocked_on()` 清除 `owner` 的 `blocked_on` 指针,避免 rtmutex 的阻塞链出现无法解析的环;
- `wake_q_add()` 把持有者加入唤醒队列,真正的 `wake_up_q()` 在锁外执行。

### 4.4 `kernel/locking/mutex.c:597(ww_mutex_unlock)`:释放并递减计数

```c
void __sched ww_mutex_unlock(struct ww_mutex *lock)
{
	__ww_mutex_unlock(lock);
	mutex_unlock(&lock->base);
}
```

`__ww_mutex_unlock()`(`kernel/locking/ww_mutex.h:625`):

```c
static inline void __ww_mutex_unlock(struct ww_mutex *lock)
{
	if (lock->ctx) {
		if (lock->ctx->acquired > 0)
			lock->ctx->acquired--;
		lock->ctx = NULL;
	}
}
```

- 必须用 `ww_mutex_unlock()` 而不是 `mutex_unlock()`:后者不会清理 `lock->ctx`,也不会递减 `ctx->acquired`,会破坏死锁检测;
- `lock->ctx->acquired--` 后,如果事务又去获取新的锁,`acquired == 0` 时可以"无代价失败";
- `lock->ctx = NULL` 必须在 `mutex_unlock()` 之前,否则新的持有者可能看到旧的 ctx。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_DEBUG_MUTEXES` / `CONFIG_DEBUG_RT_MUTEXES` | 严格检查 ww_mutex 的使用规则 | 两者之一(或 RT 下后者)会定义 `DEBUG_WW_MUTEXES`(`include/linux/ww_mutex.h:24-27`),启用 `done_acquire`/`ww_class`/`contending_lock` 与 `DEBUG_LOCKS_WARN_ON` |
| `CONFIG_DEBUG_LOCK_ALLOC` | lockdep 伪锁 | `dep_map`、`first_lock_dep_map` |
| `CONFIG_PREEMPT_RT` | base 变为 rtmutex | `WW_MUTEX_BASE`、`WW_RT` 分支、PI 支持 |
| `CONFIG_MUTEX_SPIN_ON_OWNER` | 乐观自旋 | `mutex_spin_on_owner()` 中的 `ww_mutex_spin_on_owner()` 检查(`kernel/locking/mutex.c:385`) |
| `CONFIG_DEBUG_WW_MUTEX_SLOWPATH` | 周期性强制走慢路径并注入 `-EDEADLK` | `deadlock_inject_interval`/`deadlock_inject_countdown`(`lib/Kconfig.debug:1508`) |
| `CONFIG_WW_MUTEX_SELFTEST` | 启动/模块自检 | `kernel/locking/test-ww_mutex.c`(`kernel/locking/Makefile:39`) |

## 6. 与其他模块的交互

- **dma-resv**:`struct dma_resv` 内嵌 `struct ww_mutex lock`(`include/linux/dma-resv.h:166`),`reservation_ww_class` 是 Wound-Wait 类(`:48`);GPU 驱动用 `ww_mutex_lock()` 按统一顺序获取多个 reservation 对象。
- **mutex**:`ww_mutex` 的非 RT 实现复用 `mutex` 的快路径、乐观自旋和等待队列;`__ww_mutex_lock()`(`kernel/locking/mutex.c:825`)把 `ww_ctx` 传给 `__mutex_lock_common()`。
- **rtmutex**:RT 下 `ww_mutex` 的 base 是 `rt_mutex`,支持优先级继承;`__ww_ctx_less()` 在 RT 下先比较 `task->prio`。
- **lockdep**:`ww_acquire_ctx` 用 `dep_map` + `first_lock_dep_map` 表达"事务持有多个锁"的嵌套关系;`ww_acquire_fini()` 释放伪锁。
- **调度器**:`wake_q` 批量唤醒被 die/wound 的任务;`clear_task_blocked_on()` 防止 rtmutex 阻塞链成环。见 [05-sched.md](../process/05-sched.md)、[49-wait-queue.md](./49-wait-queue.md)。

## 7. 参考资料

### 官方文档

- `Documentation/locking/ww-mutex-design.rst` —— wound/wait mutex 的设计、Wait-Die 与 Wound-Wait 的证明
- `Documentation/locking/locktypes.rst` —— 锁分类与上下文规则
- `Documentation/gpu/drm-mm.rst` —— drm 对 reservation/ww_mutex 的使用(若存在)

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:mutex/rtmutex 与 `ww_mutex` 的底座
- [50-completion-semaphore.md](./50-completion-semaphore.md) —— 完成量与信号量:可睡眠同步原语
- [49-wait-queue.md](./49-wait-queue.md) —— 等待队列:`wake_q` 与延迟唤醒
