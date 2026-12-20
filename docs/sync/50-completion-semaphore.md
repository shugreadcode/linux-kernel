# 50 完成量与信号量

> **对应源码**:`include/linux/completion.h`、`kernel/sched/completion.c`、`include/linux/semaphore.h`、`kernel/locking/semaphore.c`
> **内核版本**:v7.3.9

## 1. 概述

完成量(completion)和信号量(semaphore)是内核里两种**可睡眠的计数型同步原语**,都建立在等待队列之上,但默认语义相反:

- **完成量**:`wait_for_completion()` 默认**阻塞**,直到有人 `complete()`;适合"一个线程等另一个线程把事情做完"的同步点。
- **信号量**:`down()` 默认在计数大于 0 时**不阻塞**;适合限制同时访问某资源的任务数(计数信号量),或做简单的互斥(二元信号量)。

`kernel/sched/completion.c:3-14` 的文件头注释点出了设计动机:

> Semaphores would typically be used for exclusion which gives rise to priority inversion. Waiting for completion is a typically sync point, but not an exclusion point.

也就是说,**完成量表达的是"事件/状态",信号量表达的是"配额/占用"**。完成量不支持优先级继承(它不是锁),信号量也不应该用来保护长临界区——需要互斥时优先用 `mutex`。

本文先讲完成量(§2、§3.1–3.3),再讲信号量(§3.4–3.6),最后对比选型。

## 2. 关键数据结构

### 2.1 `struct completion`

`include/linux/completion.h:26`:

```c
struct completion {
	unsigned int done;
	struct swait_queue_head wait;
};
```

- `done`:已完成次数。`0` 表示还没有完成;正数表示可以立即满足相应次数的等待;`UINT_MAX` 是 `complete_all()` 设置的"永久完成"标志。
- `wait`:一个**简单等待队列**(`swait_queue_head`),因为完成量的等待者全是独占的、唤醒回调固定,不需要通用等待队列的灵活性。

初始化:

- 静态:`DECLARE_COMPLETION(work)`(`:52`),展开为 `{ 0, __SWAIT_QUEUE_HEAD_INITIALIZER((work).wait) }`;
- 动态:`init_completion(x)`(`:84`),把 `done` 置 0 并初始化 swait;
- 栈上:`DECLARE_COMPLETION_ONSTACK(work)`,在 `CONFIG_LOCKDEP` 下会走非 const 初始化以便 lockdep 正确工作。

`reinit_completion(x)`(`:97`)只把 `done` 清零,**不重建队列**。它只应在"所有等待者都已唤醒并离开"之后使用;`complete_all()` 之后复用必须调用它。

### 2.2 `struct semaphore`

`include/linux/semaphore.h:15`:

```c
struct semaphore {
	raw_spinlock_t		lock;
	unsigned int		count;
	struct semaphore_waiter *first_waiter;

#ifdef CONFIG_DETECT_HUNG_TASK_BLOCKER
	unsigned long		last_holder;
#endif
};
```

- `count`:还能允许多少个任务获取信号量;为 0 时可能有等待者,也可能没有。
- `first_waiter`:等待者链表的头。信号量没有使用通用 `list_head` 头,而是用一个 `first_waiter` 指针 + 侵入式 `list_head` 串成 FIFO,减少一次解引用。
- `last_holder`:仅在 `CONFIG_DETECT_HUNG_TASK_BLOCKER` 下存在,记录最后持有者,供 hung task 报告使用。

等待者定义在 `kernel/locking/semaphore.c:245`:

```c
struct semaphore_waiter {
	struct list_head list;
	struct task_struct *task;
	bool up;
};
```

`up` 是"已被唤醒"的标志。`__up()` 把 `waiter->up = true` 并把任务放进 `wake_q`;等待者醒来后先检查 `up`,再决定是返回成功还是继续睡。

初始化:

- `DEFINE_SEMAPHORE(name, n)`(`:46`):静态定义,计数为 `n`;
- `sema_init(sem, val)`(`:49`):动态初始化,并给锁分配 lockdep class。

## 3. 核心流程

### 3.1 完成量:`complete()` 与 `complete_all()`

```mermaid
flowchart TD
    A[complete x] --> B[raw_spin_lock_irqsave wait.lock]
    B --> C{done == UINT_MAX?}
    C -- 是 --> D[不再递增]
    C -- 否 --> E[done++]
    D --> F[swake_up_locked 唤醒一个]
    E --> F
    F --> G[unlock]
    H[complete_all x] --> I[lock]
    I --> J[done = UINT_MAX]
    J --> K[swake_up_all_locked 唤醒全部]
    K --> L[unlock]
```

`complete_with_flags()`(`kernel/sched/completion.c:21`)是 `complete()` 的核心:

```c
static void complete_with_flags(struct completion *x, int wake_flags)
{
	unsigned long flags;

	raw_spin_lock_irqsave(&x->wait.lock, flags);

	if (x->done != UINT_MAX)
		x->done++;
	swake_up_locked(&x->wait, wake_flags);
	raw_spin_unlock_irqrestore(&x->wait.lock, flags);
}
```

- `done++` 在锁内,保证与等待者的"读取 + 递减"互斥;
- `swake_up_locked()` 只唤醒**一个**等待者(`kernel/sched/swait.c:22`),所以 `complete()` 的语义是"发出一次完成事件";
- `done == UINT_MAX` 时不再递增,防止 `complete_all()` 之后溢出回 0。

`complete_all()`(`kernel/sched/completion.c:72`)则把 `done` 设为 `UINT_MAX` 并唤醒所有等待者:

```c
	raw_spin_lock_irqsave(&x->wait.lock, flags);
	x->done = UINT_MAX;
	swake_up_all_locked(&x->wait);
	raw_spin_unlock_irqrestore(&x->wait.lock, flags);
```

`UINT_MAX` 是"永久完成"的哨兵:之后所有 `wait_for_completion()` 都会立即返回,直到 `reinit_completion()`。

### 3.2 完成量:等待路径

`do_wait_for_common()`(`kernel/sched/completion.c:86`)是所有等待变体的核心:

```c
static inline long __sched
do_wait_for_common(struct completion *x,
		   long (*action)(long), long timeout, int state)
{
	if (!x->done) {
		DECLARE_SWAITQUEUE(wait);

		do {
			if (signal_pending_state(state, current)) {
				timeout = -ERESTARTSYS;
				break;
			}
			__prepare_to_swait(&x->wait, &wait);
			__set_current_state(state);
			raw_spin_unlock_irq(&x->wait.lock);
			timeout = action(timeout);
			raw_spin_lock_irq(&x->wait.lock);
		} while (!x->done && timeout);
		__finish_swait(&x->wait, &wait);
		if (!x->done)
			return timeout;
	}
	if (x->done != UINT_MAX)
		x->done--;
	return timeout ?: 1;
}
```

关键点:

- **整个循环在持 `x->wait.lock` 的情况下进行**,只有调用 `action()`(睡眠)时才临时释放;这样"检查 `done`"与"入队"不会与 `complete()` 竞争;
- `__prepare_to_swait()` + `__set_current_state()` 的顺序保证:唤醒者要么看到我已入队,要么我看到 `done` 已变成非零;
- 循环条件 `!x->done && timeout`:条件成立或超时都会退出;
- 如果 `done` 仍为 0,返回 `timeout`(可能是 0 或 `-ERESTARTSYS`);否则递减 `done` 并返回 `timeout ?: 1`——**成功时至少返回 1**,以便调用者区分"条件成立"和"超时"。

`__wait_for_common()`(`:113`)在外层加上 `might_sleep()`、lockdep 的 `complete_acquire()`/`complete_release()`,并负责加锁/解锁。`wait_for_common()`(`:130`)使用 `schedule_timeout`,`wait_for_common_io()`(`:136`)使用 `io_schedule_timeout`,后者在等待期间把任务计入 I/O 等待(`in_iowait`),影响调度器的负载计算。

常见变体:

| API | 状态 | 返回值 |
| --- | ---- | ------ |
| `wait_for_completion()`(`:151`) | `TASK_UNINTERRUPTIBLE` | void |
| `wait_for_completion_timeout()`(`:170`) | `TASK_UNINTERRUPTIBLE` | 0 超时;正数完成(剩余 jiffies) |
| `wait_for_completion_interruptible()`(`:219`) | `TASK_INTERRUPTIBLE` | `-ERESTARTSYS` 或 0 |
| `wait_for_completion_interruptible_timeout()`(`:241`) | `TASK_INTERRUPTIBLE` | `-ERESTARTSYS`/0/正数 |
| `wait_for_completion_killable()`(`:257`) | `TASK_KILLABLE` | `-ERESTARTSYS` 或 0 |
| `wait_for_completion_killable_timeout()`(`:290`) | `TASK_KILLABLE` | `-ERESTARTSYS`/0/正数 |
| `wait_for_completion_io()`(`:184`) | `TASK_UNINTERRUPTIBLE` | void,计入 I/O 等待 |

`wait_for_completion_state()`(`:267`)允许调用者直接指定状态,供 `TASK_IDLE`/`TASK_FREEZABLE` 等组合使用。

### 3.3 完成量:非阻塞查询与生命周期

- `try_wait_for_completion()`(`:309`):先无锁读 `done`,为 0 直接返回 `false`;否则加锁,若 `done != UINT_MAX` 则递减并返回 `true`。适合"能拿就拿,拿不到就算"的轮询。
- `completion_done()`(`:342`):`done == 0` 返回 `false`;否则加锁再解锁一次,确保与并发的 `complete()` 同步后返回 `true`。它的典型用途是:"释放 completion 之前,确认没有 `complete()` 还在引用它"。
- `complete_on_current_cpu()`(`:33`):用 `WF_CURRENT_CPU` 唤醒,让等待者优先在当前 CPU 上运行,减少跨 CPU 迁移。

### 3.4 信号量:`down()` 家族

信号量的快路径都在 `raw_spin_lock_irqsave()` 下检查 `count`:

```c
void __sched down(struct semaphore *sem)
{
	unsigned long flags;

	might_sleep();
	raw_spin_lock_irqsave(&sem->lock, flags);
	if (likely(sem->count > 0))
		__sem_acquire(sem);
	else
		__down(sem);
	raw_spin_unlock_irqrestore(&sem->lock, flags);
}
```

`__sem_acquire()`(`:74`)做 `count--` 并记录 `last_holder`。慢路径进入 `__down()`(`:326`),最终调用 `___down_common()`(`:271`):

```c
static inline int __sched ___down_common(struct semaphore *sem, long state,
								long timeout)
{
	struct semaphore_waiter waiter, *first;

	first = sem->first_waiter;
	if (first) {
		list_add_tail(&waiter.list, &first->list);
	} else {
		INIT_LIST_HEAD(&waiter.list);
		sem->first_waiter = &waiter;
	}
	waiter.task = current;
	waiter.up = false;

	for (;;) {
		if (signal_pending_state(state, current))
			goto interrupted;
		if (unlikely(timeout <= 0))
			goto timed_out;
		__set_current_state(state);
		raw_spin_unlock_irq(&sem->lock);
		timeout = schedule_timeout(timeout);
		raw_spin_lock_irq(&sem->lock);
		if (waiter.up) {
			hung_task_sem_set_holder(sem);
			return 0;
		}
	}
	/* ... */
}
```

- 入队方式:第一个等待者把 `first_waiter` 指向自己并初始化链表;后来者 `list_add_tail()` 到 `first->list`,形成 FIFO;
- `waiter.up` 是"交接标志":`up()` 侧设置它,等待者醒来后看到 `up == true` 才算成功;否则说明是虚假唤醒或信号,继续循环;
- 超时/信号路径调用 `sem_del_waiter()`(`:252`)把自己摘除,并修正 `first_waiter`。

`down()` 家族:

| API | 行为 | 返回值 |
| --- | ---- | ------ |
| `down()`(`:91`) | 不可中断,直到获取 | void |
| `down_interruptible()`(`:114`) | 可被信号打断 | 0 或 `-EINTR` |
| `down_killable()`(`:141`) | 只被致命信号打断 | 0 或 `-EINTR` |
| `down_trylock()`(`:171`) | 不睡眠 | **0 成功,1 失败**(与 `spin_trylock` 相反) |
| `down_timeout()`(`:196`) | 带超时 | 0 或 `-ETIME` |

`down_trylock()` 的返回值是历史遗留的反直觉设计:`0` 表示获取成功,`1` 表示失败。源码注释(`:158-170`)明确警告:

> NOTE: This return value is inverted from both spin_trylock and mutex_trylock!

### 3.5 信号量:`up()` 与 FIFO 交接

`up()`(`kernel/locking/semaphore.c:220`)可以在**任何上下文**调用,包括中断:

```c
void __sched up(struct semaphore *sem)
{
	unsigned long flags;
	DEFINE_WAKE_Q(wake_q);

	raw_spin_lock_irqsave(&sem->lock, flags);

	hung_task_sem_clear_if_holder(sem);

	if (likely(!sem->first_waiter))
		sem->count++;
	else
		__up(sem, &wake_q);

	/* ... */
	raw_spin_unlock_irqrestore(&sem->lock, flags);
	if (!wake_q_empty(&wake_q))
		wake_up_q(&wake_q);
}
```

- 没有等待者时只做 `count++`;
- 有等待者时调用 `__up()`(`:346`):取出 `first_waiter`,从链表摘除,设置 `waiter->up = true`,把任务加入 `wake_q`;**注意此时不增加 `count`**,配额直接"交接"给被唤醒的等待者;
- 真正的 `wake_up_q()` 在锁外执行,缩短临界区。

这就是信号量的 **FIFO 交接(handoff)** 语义:等待者按入队顺序被唤醒,新来的 `down()` 不能插队——因为 `count` 仍为 0,它会进入慢路径排到队尾。

### 3.6 信号量的上下文规则

`kernel/locking/semaphore.c:17-27` 的注释说明了为什么所有 `down*()` 都用 `irqsave`:

> The spinlock controls access to the other members of the semaphore. down_trylock() and up() can be called from interrupt context, so we have to disable interrupts when taking the lock. It turns out various parts of the kernel expect to be able to use down() on a semaphore in interrupt context when they know it will succeed, so we have to use irqsave variants for down(), down_interruptible() and down_killable() too.

因此:

- `up()` 和 `down_trylock()` 可在中断上下文使用;
- `down()`/`down_interruptible()`/`down_killable()` 只能在**确定不会睡眠**的情况下从中断上下文调用(即 `count > 0` 保证成功);
- `down_timeout()` 与其它会睡眠的变体只能在进程上下文使用。

## 4. 关键代码走读

### 4.1 `kernel/sched/completion.c:21(complete_with_flags)`:一次完成事件

```c
	raw_spin_lock_irqsave(&x->wait.lock, flags);

	if (x->done != UINT_MAX)
		x->done++;
	swake_up_locked(&x->wait, wake_flags);
	raw_spin_unlock_irqrestore(&x->wait.lock, flags);
```

- 先递增 `done`,再唤醒:保证等待者醒来后看到 `done > 0`;
- `swake_up_locked()` 只唤醒一个,所以 `complete()` 与 `complete_all()` 的区别不仅在 `done` 的值,还在唤醒数量;
- `wake_flags` 可以是 `WF_CURRENT_CPU`(`complete_on_current_cpu()`)或 `0`。

### 4.2 `kernel/sched/completion.c:86(do_wait_for_common)`:持锁睡眠

```c
		do {
			if (signal_pending_state(state, current)) {
				timeout = -ERESTARTSYS;
				break;
			}
			__prepare_to_swait(&x->wait, &wait);
			__set_current_state(state);
			raw_spin_unlock_irq(&x->wait.lock);
			timeout = action(timeout);
			raw_spin_lock_irq(&x->wait.lock);
		} while (!x->done && timeout);
```

- 这是"持锁—入队—设状态—放锁—睡眠—重新持锁"的标准模板;
- `action()` 返回剩余 jiffies 或 `-ERESTARTSYS`;循环条件同时检查 `done` 与 `timeout`;
- 醒来后重新持锁,再次检查 `done`,避免丢失唤醒。

### 4.3 `kernel/locking/semaphore.c:271(___down_common)`:FIFO 等待与 `up` 标志

```c
	first = sem->first_waiter;
	if (first) {
		list_add_tail(&waiter.list, &first->list);
	} else {
		INIT_LIST_HEAD(&waiter.list);
		sem->first_waiter = &waiter;
	}
	waiter.task = current;
	waiter.up = false;
```

- `first_waiter` 为空时,当前等待者成为新的队首,并用 `INIT_LIST_HEAD()` 把链表头初始化为"空链表"(自身指向自身);
- 后来者挂到 `first->list` 的尾部,所以整个队列是 FIFO;
- `waiter` 在栈上,生命周期覆盖整个睡眠过程;`up()` 通过 `wake_q` 持有任务引用,保证任务结构在唤醒前有效。

### 4.4 `kernel/locking/semaphore.c:346(__up)`:配额交接

```c
static noinline void __sched __up(struct semaphore *sem,
				  struct wake_q_head *wake_q)
{
	struct semaphore_waiter *waiter = sem->first_waiter;

	sem_del_waiter(sem, waiter);
	waiter->up = true;
	wake_q_add(wake_q, waiter->task);
}
```

- 不增加 `count`:配额直接交给队首等待者;
- `sem_del_waiter()` 负责修正 `first_waiter`(如果被摘除的是队首,就把下一个设为队首);
- `wake_q_add()` 只是入队,真正的唤醒在 `up()` 返回前的 `wake_up_q()` 中完成。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_DETECT_HUNG_TASK_BLOCKER` | 记录信号量最后持有者 | `struct semaphore.last_holder`、`sem_last_holder()`(`kernel/locking/semaphore.c:57`) |
| `CONFIG_PREEMPT_RT` | `raw_spinlock_t` 保持真正的自旋锁 | 完成量的 `wait.lock` 是 `raw_spinlock_t`,在 RT 下仍可安全使用 |
| `CONFIG_DEBUG_LOCK_ALLOC` | lockdep map | `sema_init()` 中的 `lockdep_init_map()`;完成量的 `complete_acquire()`/`complete_release()` 目前为空(见 `include/linux/completion.h:32-33`) |
| `CONFIG_DEBUG_ATOMIC_SLEEP` | 检测原子上下文睡眠 | `might_sleep()` 在非法上下文触发警告 |

## 6. 与其他模块的交互

- **kthread**:`struct kthread` 的 `exited`、`parked` 是 completion(`kernel/kthread.c:111-112`);`kthread_stop()` 用 `DECLARE_COMPLETION_ONSTACK(done)` 等待线程退出(`kernel/kthread.c:481`、`:519`)。
- **devtmpfs**:`devtmpfs_submit_req()` 用 `init_completion(&req->done)` + `wait_for_completion()` 保证 `device_add()` 返回时 `/dev` 节点已存在(`drivers/base/devtmpfs.c:164`、`:172`)。
- **模块加载**:`struct idempotent` 的 `complete` 用于等待并发加载完成(`kernel/module/main.c:3694`、`:3747`)。
- **console**:`console_sem` 是二元信号量,串行化对 console 链表的访问(`kernel/printk/printk.c:96`)。
- **kmod**:`kmod_concurrent_max` 是计数信号量,限制同时执行的 `modprobe` 数量(`kernel/module/kmod.c:47`)。
- **等待队列**:完成量基于 `swait`,信号量的慢路径基于 `wake_q`;见 [49-wait-queue.md](./49-wait-queue.md)。
- **锁**:需要互斥时优先 `mutex`(有 owner、可 PI、lockdep 可检查);信号量没有 owner,不能做优先级继承。见 [19-lock.md](./19-lock.md)。

## 7. 参考资料

### 官方文档

- `Documentation/scheduler/completion.rst` —— 完成量的 API 与语义
- `Documentation/locking/mutex-design.rst` —— 为什么互斥优先用 mutex 而不是 semaphore
- `Documentation/locking/locktypes.rst` —— 锁类型与上下文规则

### 相关文档

- [49-wait-queue.md](./49-wait-queue.md) —— 等待队列:完成量与信号量的底座
- [19-lock.md](./19-lock.md) —— 锁机制:mutex 与信号量的对比
- [21-workqueue.md](./21-workqueue.md) —— 工作队列:flush 与完成量的使用
- [29-driver-pm.md](../driver/29-driver-pm.md) —— 设备电源管理:异步 suspend/resume 的 completion
- [30-chardev.md](../driver/30-chardev.md) —— 字符设备:devtmpfs 的 completion
