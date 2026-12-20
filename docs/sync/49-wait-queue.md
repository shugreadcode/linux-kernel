# 49 等待队列与唤醒机制

> **对应源码**:`include/linux/wait.h`、`include/linux/swait.h`、`include/linux/wait_bit.h`、`include/linux/sched/wake_q.h`、`kernel/sched/wait.c`、`kernel/sched/swait.c`、`kernel/sched/wait_bit.c`
> **内核版本**:v7.3.9

## 1. 概述

内核里大量代码需要"等到某个条件成立再继续":等 I/O 完成、等锁释放、等页面回写、等设备探测完成。**等待队列(wait queue)**就是这套"睡眠—唤醒"机制的通用底座:等待者把自己挂到一个队列上并让出 CPU,唤醒者在条件成立时遍历队列、把匹配的任务置回 `TASK_RUNNING`。

Linux 实际上有**三套**等待队列,语义和适用场景不同:

| 变体 | 头文件 | 锁 | 特点 |
| ---- | ------ | -- | ---- |
| `wait_queue_head_t` | `include/linux/wait.h` | `spinlock_t` | 通用;支持独占/非独占/优先级等待者、自定义唤醒回调 |
| `swait_queue_head_t` | `include/linux/swait.h` | `raw_spinlock_t` | 简单等待队列;全部独占、只唤醒一个、锁与中断关闭时间有界,RT 友好 |
| `wait_bit_queue_entry` + `bit_wait_table[]` | `include/linux/wait_bit.h` | 每个桶一把 `spinlock_t` | 按"地址 + 位号"哈希到 256 个共享桶,等待某个 bit 被清零 |

此外还有 `wake_q_head`(`include/linux/sched/wake_q.h`):它不是等待队列,而是**延迟唤醒队列**,让锁的释放路径先把要唤醒的任务收集起来,退出锁后再统一 `wake_up_process()`,避免在持锁时做唤醒。

理解等待队列的关键不是 API 数量,而是两条不变式:

1. **条件必须在入队之后、睡眠之前检查**,否则会丢失唤醒;
2. **`set_current_state()` 必须在入队之后调用**,它自带的 `smp_mb()` 与唤醒侧的屏障配对,保证"唤醒者看到我已入队"或"我看到条件已成立"至少成立一个。

## 2. 关键数据结构

### 2.1 `wait_queue_entry` 与 `wait_queue_head`

`include/linux/wait.h:28`:

```c
struct wait_queue_entry {
	unsigned int		flags;
	void			*private;
	wait_queue_func_t	func;
	struct list_head	entry;
};
```

- `flags`:等待者属性,取值见 `include/linux/wait.h:19-23`:

```c
#define WQ_FLAG_EXCLUSIVE	0x01
#define WQ_FLAG_WOKEN		0x02
#define WQ_FLAG_CUSTOM		0x04
#define WQ_FLAG_DONE		0x08
#define WQ_FLAG_PRIORITY	0x10
```

- `private`:通常是 `current`,也可以是自定义对象(例如 `percpu_rwsem` 用它存 `sem`);
- `func`:唤醒回调,签名为 `int (*)(struct wait_queue_entry *, unsigned mode, int flags, void *key)`,返回 0 表示"没唤醒,继续下一个",负数表示"终止遍历",正数表示"已唤醒";
- `entry`:挂到 `wait_queue_head.head` 上的链表节点。

`include/linux/wait.h:35`:

```c
struct wait_queue_head {
	spinlock_t		lock;
	struct list_head	head;
};
typedef struct wait_queue_head wait_queue_head_t;
```

初始化分两种:静态 `DECLARE_WAIT_QUEUE_HEAD(name)`(`include/linux/wait.h:59`)和动态 `init_waitqueue_head()`(`include/linux/wait.h:64`),后者在 `CONFIG_LOCKDEP` 下还会给锁分配独立的 lockdep class(`kernel/sched/wait.c:10(__init_waitqueue_head)`)。

### 2.2 入队位置与 flags 的语义

同一个链表里,等待者的**位置**决定被唤醒的先后:

| API | 位置 | flags | 说明 |
| --- | ---- | ----- | ---- |
| `add_wait_queue()` | 头部 | 清 `EXCLUSIVE` | 非独占,最早被唤醒 |
| `add_wait_queue_exclusive()` | 尾部 | 置 `EXCLUSIVE` | 独占,通常最后被唤醒 |
| `add_wait_queue_priority()` | 头部(跳过已有 priority) | 置 `PRIORITY` | 优先级等待者,可排在普通等待者之前 |
| `prepare_to_wait()` | 头部 | 清 `EXCLUSIVE` | 非独占,常用于 `wait_event` |
| `prepare_to_wait_exclusive()` | 尾部 | 置 `EXCLUSIVE` | 独占,返回入队前队列是否为空 |

`__add_wait_queue()`(`include/linux/wait.h:171`)会跳过链表头部的 `WQ_FLAG_PRIORITY` 节点,把新的普通等待者插到第一个非优先级节点之前;`__add_wait_queue_entry_tail()`(`include/linux/wait.h:194`)则直接 `list_add_tail()`。`add_wait_queue_priority_exclusive()`(`kernel/sched/wait.c:52`)更进一步:如果队首已经有优先级等待者,直接返回 `-EBUSY`,保证"同一时刻只有一个优先级独占者"。

### 2.3 `swait_queue_head` 与 `swait_queue`

`include/linux/swait.h:43`:

```c
struct swait_queue_head {
	raw_spinlock_t		lock;
	struct list_head	task_list;
};

struct swait_queue {
	struct task_struct	*task;
	struct list_head	task_list;
};
```

`include/linux/swait.h:11-40` 的注释列出了它与通用等待队列的刻意差异:

- **不允许混合 `TASK_INTERRUPTIBLE` 与 `TASK_UNINTERRUPTIBLE`**:所有唤醒都是 `TASK_NORMAL`,避免 O(n) 找"状态匹配的睡眠者";
- **没有非独占模式**:一切都是独占的,`swake_up_one()` 只唤醒一个;
- **不支持自定义唤醒回调**:因此可以在 RT 内核里用 `raw_spinlock_t`,并保证锁/中断关闭时间有界;
- **`swake_up_all()` 不允许在关中断区域调用**:它需要周期性放开中断,让高优先级任务有机会运行(`kernel/sched/swait.c:62`)。

### 2.4 `wait_bit_key` 与 `wait_bit_queue_entry`

`include/linux/wait_bit.h:10`:

```c
struct wait_bit_key {
	unsigned long		*flags;
	int			bit_nr;
	unsigned long		timeout;
};

struct wait_bit_queue_entry {
	struct wait_bit_key	key;
	struct wait_queue_entry	wq_entry;
};
```

等待某个 bit 时,并不需要为每个 bit 单独建队列。`bit_waitqueue()`(`kernel/sched/wait_bit.c:15`)把 `(word, bit)` 组合成 `unsigned long`,再用 `hash_long()` 映射到 256 个桶之一:

```c
#define WAIT_TABLE_BITS 8
#define WAIT_TABLE_SIZE (1 << WAIT_TABLE_BITS)

static wait_queue_head_t bit_wait_table[WAIT_TABLE_SIZE] __cacheline_aligned;
```

同一个桶里可能挂着等待不同 bit 的任务,所以唤醒回调 `wake_bit_function()`(`kernel/sched/wait_bit.c:24`)必须逐项比较 `key->flags`、`key->bit_nr`,并且**只有目标 bit 已经清零时才唤醒**:

```c
if (wait_bit->key.flags != key->flags ||
    wait_bit->key.bit_nr != key->bit_nr ||
    test_bit(key->bit_nr, key->flags))
	return 0;

return autoremove_wake_function(wq_entry, mode, sync, key);
```

### 2.5 `wake_q_head`:延迟唤醒队列

`include/linux/sched/wake_q.h:38`:

```c
struct wake_q_head {
	struct wake_q_node *first;
	struct wake_q_node **lastp;
};
```

`DEFINE_WAKE_Q(name)`(`:48`)在栈上初始化它。`wake_q_add()`(`kernel/sched/core.c:1146`)先调用 `__wake_q_add()`(`:1110`),用 `cmpxchg_relaxed(&node->next, NULL, WAKE_Q_TAIL)` 把任务"占用"到队列里——同一个任务不能同时挂在两个 wake_q 上,第二次添加会失败,因为第一次的唤醒迟早会发生。只有成功入队才 `get_task_struct()`;`wake_up_q()`(`kernel/sched/core.c:1175`)在锁外逐个 `wake_up_process()` 并 `put_task_struct()`。

## 3. 核心流程

### 3.1 标准等待/唤醒模式

```mermaid
sequenceDiagram
    participant W as 等待者
    participant Q as wait_queue_head
    participant K as 唤醒者
    W->>Q: add_wait_queue / prepare_to_wait
    W->>W: set_current_state(TASK_INTERRUPTIBLE)
    W->>W: 检查 condition
    Note over W: 为假,继续
    W->>W: schedule()
    K->>K: 修改条件
    K->>Q: wake_up(&wq)
    Q->>W: curr->func(...) = try_to_wake_up
    W->>W: 被调度回来,重新检查 condition
    W->>Q: finish_wait() 摘除自己
```

等待侧的标准写法:

```c
DEFINE_WAIT(wait);
add_wait_queue(&wq_head, &wait);
for (;;) {
	if (condition)
		break;
	set_current_state(TASK_INTERRUPTIBLE);
	schedule();
}
__set_current_state(TASK_RUNNING);
remove_wait_queue(&wq_head, &wait);
```

这里 `set_current_state()` 必须在 `add_wait_queue()` 之后:它内部使用 `smp_store_mb()`,保证"入队"先于"睡眠状态"对唤醒者可见。唤醒侧则相反:先修改条件,再 `wake_up()`;`wake_up()` 内部的 `try_to_wake_up()` 会执行完整内存屏障,保证等待者能看到条件修改。

### 3.2 唤醒核心:`__wake_up_common`

`kernel/sched/wait.c:93(__wake_up_common)` 是所有 `wake_up*()` 的共同核心:

```c
static int __wake_up_common(struct wait_queue_head *wq_head, unsigned int mode,
			int nr_exclusive, int wake_flags, void *key)
{
	wait_queue_entry_t *curr, *next;

	lockdep_assert_held(&wq_head->lock);

	curr = list_first_entry(&wq_head->head, wait_queue_entry_t, entry);

	if (&curr->entry == &wq_head->head)
		return nr_exclusive;

	list_for_each_entry_safe_from(curr, next, &wq_head->head, entry) {
		unsigned flags = curr->flags;
		int ret;

		ret = curr->func(curr, mode, wake_flags, key);
		if (ret < 0)
			break;
		if (ret && (flags & WQ_FLAG_EXCLUSIVE) && !--nr_exclusive)
			break;
	}

	return nr_exclusive;
}
```

三个要点:

- **`nr_exclusive` 只约束独占等待者**:非独占等待者只要 `func` 返回正数就一定会被唤醒,不受计数限制;
- **`nr_exclusive == 0` 表示"全部唤醒"**:此时 `!--nr_exclusive` 恒为假,循环不会因计数而提前退出;
- **`ret < 0` 终止遍历**:`wake_up_pollfree()`(`include/linux/wait.h:263`)用这个机制告诉所有等待者"队列即将销毁",避免 epoll 在 `->poll()` 返回后访问已释放的 `wait_queue_head`。

常见宏的展开(`include/linux/wait.h:221-230`):

```c
#define wake_up(x)			__wake_up(x, TASK_NORMAL, 1, NULL)
#define wake_up_nr(x, nr)		__wake_up(x, TASK_NORMAL, nr, NULL)
#define wake_up_all(x)			__wake_up(x, TASK_NORMAL, 0, NULL)
#define wake_up_interruptible(x)	__wake_up(x, TASK_INTERRUPTIBLE, 1, NULL)
#define wake_up_interruptible_all(x)	__wake_up(x, TASK_INTERRUPTIBLE, 0, NULL)
```

`TASK_NORMAL` 是 `TASK_INTERRUPTIBLE | TASK_UNINTERRUPTIBLE`,所以 `wake_up()` 能唤醒两种睡眠状态的任务;`wake_up_interruptible()` 只唤醒可中断睡眠者。

### 3.3 `wait_event` 宏族:条件循环 + 睡眠

`wait_event()` 不是"事件对象",而是一个**带条件检查的睡眠循环**。核心是 `___wait_event()`(`include/linux/wait.h:302`):

```c
#define ___wait_event(wq_head, condition, state, exclusive, ret, cmd)		\
({										\
	__label__ __out;							\
	struct wait_queue_entry __wq_entry;					\
	long __ret = ret;	/* explicit shadow */				\
										\
	init_wait_entry(&__wq_entry, exclusive ? WQ_FLAG_EXCLUSIVE : 0);	\
	for (;;) {								\
		long __int = prepare_to_wait_event(&wq_head, &__wq_entry, state);\
										\
		if (condition)							\
			break;							\
										\
		if (___wait_is_interruptible(state) && __int) {			\
			__ret = __int;						\
			goto __out;						\
		}								\
										\
		cmd;								\
										\
		if (condition)							\
			break;							\
	}									\
	finish_wait(&wq_head, &__wq_entry);					\
__out:	__ret;									\
})
```

展开后的执行顺序:

1. `init_wait_entry()`(`kernel/sched/wait.c:281`)把 `private` 设为 `current`、`func` 设为 `autoremove_wake_function`,并初始化 `entry`;
2. `prepare_to_wait_event()`(`kernel/sched/wait.c:290`)在持锁状态下入队、检查信号、设置任务状态;
3. 先检查条件,再决定是否执行 `cmd`(通常是 `schedule()`);
4. 被唤醒后**再次检查条件**,不成立就继续循环;
5. 条件成立或被信号打断后 `finish_wait()` 摘除等待项并恢复 `TASK_RUNNING`。

`wait_event()` 外面还包了一层快速检查(`include/linux/wait.h:345`):条件已经成立时直接返回,完全不碰队列。

超时版本用 `___wait_cond_timeout()`(`include/linux/wait.h:276`)包装条件:

```c
#define ___wait_cond_timeout(condition)						\
({										\
	bool __cond = (condition);						\
	if (__cond && !__ret)							\
		__ret = 1;							\
	__cond || !__ret;							\
})
```

它把返回值编码成三种情况:0 表示超时且条件未成立;1 表示超时后条件成立;正数表示条件提前成立,值是剩余 jiffies。`wait_event_timeout()`(`:417`)、`wait_event_interruptible_timeout()`(`:535`)、`wait_event_killable_timeout()`(`:1022`)都复用这一套。

其它常用变体:

| 宏 | 状态 | 用途 |
| --- | ---- | ---- |
| `wait_event_interruptible()`(`:501`) | `TASK_INTERRUPTIBLE` | 可被信号打断,返回 `-ERESTARTSYS` |
| `wait_event_killable()`(`:931`) | `TASK_KILLABLE` | 只被致命信号打断 |
| `wait_event_idle()`(`:675`) | `TASK_IDLE` | 不计入系统负载 |
| `wait_event_freezable()` | `TASK_INTERRUPTIBLE \| TASK_FREEZABLE` | 可冻结 |
| `wait_event_hrtimeout()`(`:586`) | `TASK_UNINTERRUPTIBLE` | 用 `hrtimer_sleeper` 做高精度超时 |
| `wait_event_lock_irq()`(`:1090`) | `TASK_UNINTERRUPTIBLE` | 睡眠前释放自旋锁、醒来后重新获取 |

### 3.4 `wait_woken()` / `woken_wake_function()`:无锁唤醒握手

有些子系统(如 `io_uring`、`userfaultfd`)需要更精细的唤醒控制,使用 `WQ_FLAG_WOKEN` 做握手:

```c
/* 等待侧 */
set_current_state(mode);                              /* A */
if (!(wq_entry->flags & WQ_FLAG_WOKEN))
	schedule_timeout(timeout);
__set_current_state(TASK_RUNNING);
smp_store_mb(wq_entry->flags, wq_entry->flags & ~WQ_FLAG_WOKEN); /* B */

/* 唤醒侧 */
smp_mb();                                             /* C */
wq_entry->flags |= WQ_FLAG_WOKEN;
return default_wake_function(wq_entry, mode, sync, key);
```

`kernel/sched/wait.c:433(wait_woken)` 与 `:458(woken_wake_function)` 的注释完整画出了 A/B/C 三个屏障的配对:

- A 与 `try_to_wake_up()` 中的完整屏障配对:要么等待者看到 `WOKEN`,要么唤醒者看到等待者已睡眠;
- B 与 C 配对:要么等待者看到条件为真,要么唤醒者看到 `WOKEN` 已被清除,从而不会丢失下一次唤醒。

### 3.5 `swait`:简单等待队列

`swait` 的唤醒路径极短:

- `swake_up_locked()`(`kernel/sched/swait.c:22`):取队首,`try_to_wake_up()`,然后把它从链表摘除;
- `swake_up_one()`(`:48`):`raw_spin_lock_irqsave()` + `swake_up_locked()`;
- `swake_up_all()`(`:62`):把整个链表 `list_splice_init()` 到本地临时链表,然后逐个唤醒;**每唤醒一个就放开一次锁**,这就是它不能在关中断区域调用的原因;
- `swake_up_all_locked()`(`:42`):给完成量(complete_all)在硬中断/关中断区域使用的变体,不会放开中断。

等待侧 `prepare_to_swait_exclusive()`(`:92`)只做独占入队;`___swait_event()`(`include/linux/swait.h:158`)的循环结构与 `___wait_event()` 相同,但 `cmd` 只能是 `schedule()`/`schedule_timeout()`。

### 3.6 `wait_bit`:等待某个 bit 被清零

`wait_on_bit()`(`include/linux/wait_bit.h:72`)的快速路径用 `test_bit_acquire()` 检查,已经清零就直接返回;否则进入 `out_of_line_wait_on_bit()`(`kernel/sched/wait_bit.c:61`),最终调用 `__wait_on_bit()`(`:43`):

```c
int __sched
__wait_on_bit(struct wait_queue_head *wq_head, struct wait_bit_queue_entry *wbq_entry,
	      wait_bit_action_f *action, unsigned mode)
{
	int ret = 0;

	do {
		prepare_to_wait(wq_head, &wbq_entry->wq_entry, mode);
		if (test_bit(wbq_entry->key.bit_nr, wbq_entry->key.flags))
			ret = (*action)(&wbq_entry->key, mode);
	} while (test_bit_acquire(wbq_entry->key.bit_nr, wbq_entry->key.flags) && !ret);

	finish_wait(wq_head, &wbq_entry->wq_entry);

	return ret;
}
```

`action` 通常是 `bit_wait()`(`:246`,调用 `schedule()`)、`bit_wait_io()`(`:256`,调用 `io_schedule()`)或 `bit_wait_timeout()`(`:266`,带超时)。

`wait_on_bit_lock()`(`include/linux/wait_bit.h:190`)是"用 bit 当锁"的变体,进入 `__wait_on_bit_lock()`(`kernel/sched/wait_bit.c:84`):使用**独占**等待,醒来后用 `test_and_set_bit()` 抢锁;抢不到就继续睡,抢到才返回。它常用于页缓存页锁(`PG_locked`)和 inode 状态位。

唤醒侧:

- `wake_up_bit(word, bit)`(`:158`)→ `__wake_up_bit()`(`:124`),只有 `waitqueue_active()` 时才真正唤醒;
- `wake_up_var(var)`(`:240`)用于 `wait_var_event()`:把任意内核地址哈希到同一个桶,`bit_nr = -1` 表示"按地址匹配,不看位";
- `wake_bit_function()`(`:24`)负责在共享桶里筛出目标等待者。

### 3.7 `wake_q`:锁外批量唤醒

典型用法(以 `up()` 为例,`kernel/locking/semaphore.c:220`):

```c
DEFINE_WAKE_Q(wake_q);
raw_spin_lock_irqsave(&sem->lock, flags);
/* ... 把等待者移到 wake_q ... */
raw_spin_unlock_irqrestore(&sem->lock, flags);
if (!wake_q_empty(&wake_q))
	wake_up_q(&wake_q);
```

好处:

- **缩短临界区**:真正昂贵的 `try_to_wake_up()` 在锁外执行;
- **批量**:一次解锁唤醒多个等待者,减少缓存行弹跳;
- **安全**:每个任务在入队时 `get_task_struct()`,即使任务已经退出,`wake_up_q()` 仍能安全访问。

约束:`wake_q_add()` 之后必须保证 `wake_up_q()` 会被调用,不能把任务"遗弃"在队列里;同一个任务不能同时加入两个 wake_q(`__wake_q_add()` 用 `cmpxchg_relaxed()` 保证这一点)。

## 4. 关键代码走读

### 4.1 `kernel/sched/wait.c:93(__wake_up_common)`:遍历与独占计数

```c
	list_for_each_entry_safe_from(curr, next, &wq_head->head, entry) {
		unsigned flags = curr->flags;
		int ret;

		ret = curr->func(curr, mode, wake_flags, key);
		if (ret < 0)
			break;
		if (ret && (flags & WQ_FLAG_EXCLUSIVE) && !--nr_exclusive)
			break;
	}
```

- `list_for_each_entry_safe_from()` 允许回调函数在遍历过程中删除当前节点(`autoremove_wake_function()` 就会这么做);
- `flags` 在调用回调**之前**保存,因为回调可能修改 `curr->flags`;
- 独占计数只在 `ret > 0` 且当前节点是独占等待者时递减,所以"唤醒一个独占者"不会影响后续非独占者;
- 优先级等待者(`WQ_FLAG_PRIORITY`)排在队首,如果它同时是独占的,就可以"吞掉"这次事件而不唤醒其他人。

### 4.2 `include/linux/wait.h:302(___wait_event)`:宏如何展开成循环

```c
	for (;;) {								\
		long __int = prepare_to_wait_event(&wq_head, &__wq_entry, state);\
										\
		if (condition)							\
			break;							\
										\
		if (___wait_is_interruptible(state) && __int) {			\
			__ret = __int;						\
			goto __out;						\
		}								\
										\
		cmd;								\
										\
		if (condition)							\
			break;							\
	}									\
	finish_wait(&wq_head, &__wq_entry);					\
```

- `prepare_to_wait_event()` 返回 `long`:0 表示正常,`-ERESTARTSYS` 表示有信号;
- 条件在**入队之后、睡眠之前**检查一次,在 `cmd` 之后再检查一次,覆盖"入队后、睡眠前条件成立"和"唤醒后条件成立"两种情况;
- `goto __out` 跳过 `finish_wait()` 吗?不,`__out` 标签在 `finish_wait()` 之后,所以信号路径仍会执行 `finish_wait()`;只有正常 `break` 才会跳过它——但此时 `finish_wait()` 已经在循环之后执行。换句话说,所有路径都会清理等待项。

### 4.3 `kernel/sched/wait.c:290(prepare_to_wait_event)`:信号与独占的处理

```c
long prepare_to_wait_event(struct wait_queue_head *wq_head,
			   struct wait_queue_entry *wq_entry, int state)
{
	unsigned long flags;
	long ret = 0;

	spin_lock_irqsave(&wq_head->lock, flags);
	if (signal_pending_state(state, current)) {
		list_del_init(&wq_entry->entry);
		ret = -ERESTARTSYS;
	} else {
		if (list_empty(&wq_entry->entry)) {
			if (wq_entry->flags & WQ_FLAG_EXCLUSIVE)
				__add_wait_queue_entry_tail(wq_head, wq_entry);
			else
				__add_wait_queue(wq_head, wq_entry);
		}
		set_current_state(state);
	}
	spin_unlock_irqrestore(&wq_head->lock, flags);

	return ret;
}
```

- 信号挂起时**不设置睡眠状态**,而是直接把自己从队列摘除并返回 `-ERESTARTSYS`;否则会出现"任务已标记为可中断睡眠,但没人唤醒"的窗口;
- 独占等待者入尾,非独占入头,与 §2.2 的规则一致;
- `list_empty()` 检查保证重复调用(例如 `wait_event` 循环的下一轮)不会重复入队。

### 4.4 `kernel/sched/wait_bit.c:84(__wait_on_bit_lock)`:用 bit 做锁

```c
	for (;;) {
		prepare_to_wait_exclusive(wq_head, &wbq_entry->wq_entry, mode);
		if (test_bit(wbq_entry->key.bit_nr, wbq_entry->key.flags)) {
			ret = action(&wbq_entry->key, mode);
			if (ret)
				finish_wait(wq_head, &wbq_entry->wq_entry);
		}
		if (!test_and_set_bit(wbq_entry->key.bit_nr, wbq_entry->key.flags)) {
			if (!ret)
				finish_wait(wq_head, &wbq_entry->wq_entry);
			return 0;
		} else if (ret) {
			return ret;
		}
	}
```

- `prepare_to_wait_exclusive()` 把自己作为独占等待者入队,这样 `wake_up_bit()` 只会唤醒一个竞争者,避免惊群;
- 先 `test_bit()` 再 `test_and_set_bit()`:前者决定要不要执行 `action`(通常是 `schedule()`),后者是真正的抢锁;
- `action` 返回非零(超时/信号)时,如果 `test_and_set_bit()` 仍失败,就直接返回错误,不再睡眠;
- 两条成功路径都必须调用 `finish_wait()` 摘除等待项。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_LOCKDEP` | 等待队列锁的 lockdep class | `__init_waitqueue_head()` 中的 `lockdep_set_class_and_name()`;`init_waitqueue_head()` 的静态 key |
| `CONFIG_DEBUG_LOCK_ALLOC` | lockdep map/owner 检查 | `local_lock` 的 `owner` 字段等调试信息(见 [55-percpu-sync.md](./55-percpu-sync.md)) |
| `CONFIG_PREEMPT_RT` | `spinlock_t` 变为 `rt_mutex` | 通用 `wait_queue_head.lock` 可睡眠;`swait` 坚持用 `raw_spinlock_t` 以保证有界延迟 |
| `CONFIG_SMP` | 内存屏障的实际开销 | UP 下 `smp_mb()` 等退化为 `barrier()`(`include/asm-generic/barrier.h:113-121`) |
| `CONFIG_DETECT_HUNG_TASK_BLOCKER` | 记录阻塞者信息 | `semaphore` 的 `last_holder`(见 [50-completion-semaphore.md](./50-completion-semaphore.md)) |

运行期调试:

- `/proc/lockdep*` 查看锁依赖图;
- `hung_task` 机制可以打印"等待超过 120 秒"的任务栈;
- `wake_up_pollfree()` 的 `WARN_ON_ONCE(waitqueue_active())` 可以捕获"poll 队列销毁后仍有等待者"的错误。

## 6. 与其他模块的交互

- **完成量与信号量**:`struct completion` 内嵌 `swait_queue_head`(`include/linux/completion.h:26`),`semaphore` 的等待链表则自己管理;两者都依赖本文的 `swake_up_*()`/`wake_q`。见 [50-completion-semaphore.md](./50-completion-semaphore.md)。
- **futex**:`futex_wait()` 把 `struct futex_q` 挂到 hash bucket 上,而不是通用等待队列;唤醒用 `wake_q_add_safe()` + `wake_up_q()`。见 [53-futex.md](./53-futex.md)。
- **工作队列**:`flush_work()` 等待 `work` 完成时使用 `wait_queue_head` + `wait_event()`;`wq->lock` 保护 worker 的睡眠/唤醒。见 [21-workqueue.md](./21-workqueue.md)。
- **调度器**:`try_to_wake_up()` 是所有唤醒的最终入口;`wake_up_process()`、`wake_up_state()` 都是对它的包装。见 [05-sched.md](../process/05-sched.md)。
- **页缓存与回写**:`folio_wait_bit()`/`folio_wake_bit()` 基于 `wait_bit`;页锁 `PG_locked` 的等待者挂在按 page 地址哈希的共享桶上。见 [35-mm-page-cache.md](../memory/35-mm-page-cache.md)。
- **驱动电源管理**:`pm_wq`、`dpm_wait` 等使用 `wait_event()` 等待异步 suspend/resume 完成。见 [29-driver-pm.md](../driver/29-driver-pm.md)。

## 7. 参考资料

### 官方文档

- `Documentation/locking/locktypes.rst` —— 锁与等待机制的分类,包含 `local_lock`、`swait` 的适用场景
- `Documentation/scheduler/completion.rst` —— 完成量(基于 swait)的 API 说明
- `Documentation/locking/rt-mutex-design.rst` —— RT 下 `spinlock_t` 与等待队列的关系

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:持锁睡眠的限制与 `_irqsave` 变体
- [20-rcu.md](./20-rcu.md) —— RCU:`rcuwait`、`wake_q` 与延迟唤醒
- [21-workqueue.md](./21-workqueue.md) —— 工作队列:`flush_work()` 的等待路径
- [50-completion-semaphore.md](./50-completion-semaphore.md) —— 完成量与信号量:swait 的两个主要使用者
- [51-rwlock-rwsem.md](./51-rwlock-rwsem.md) —— 读写信号量:`rwsem_waiter` 与 `wake_q`
- [53-futex.md](./53-futex.md) —— futex:hash bucket 上的等待队列
- [05-sched.md](../process/05-sched.md) —— 调度器:`try_to_wake_up()` 与唤醒路径
