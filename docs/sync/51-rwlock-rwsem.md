# 51 读写锁与读写信号量

> **对应源码**:`include/asm-generic/qrwlock.h`、`include/asm-generic/qrwlock_types.h`、`kernel/locking/qrwlock.c`、`include/linux/rwsem.h`、`kernel/locking/rwsem.c`、`include/linux/percpu-rwsem.h`、`kernel/locking/percpu-rwsem.c`
> **内核版本**:v7.3.9

## 1. 概述

很多内核数据结构符合"**读多写少**"的访问模式:VMA 树、inode 的 `i_rwsem`、superblock 的 `s_umount`、cgroup 的 threadgroup 关系。如果用普通互斥锁,读者之间也会互相串行化;读写锁(read-write lock)允许**多个读者同时进入**,只在写者出现时互斥。

Linux 提供三种读写同步原语,阻塞能力与开销依次递增:

| 原语 | 争用时 | 特点 | 典型用户 |
| ---- | ------ | ---- | -------- |
| `rwlock_t`(qrwlock) | 忙等 | 读写自旋锁,临界区不能睡眠 | 时间keeping、dentry 的 `d_lock` 之外的一些短临界区 |
| `rw_semaphore`(rwsem) | 睡眠 | 可睡眠读写信号量,带乐观自旋、handoff、读者批量唤醒 | `mm->mmap_lock`、`inode->i_rwsem`、`sb->s_umount` |
| `percpu_rw_semaphore` | 睡眠(写者) | 读者走 per-CPU 计数、几乎零开销;写者需要 RCU 宽限期排空读者 | `cpu_hotplug_lock`、`cgroup_threadgroup_rwsem`、`mem_hotplug_lock` |

三者都遵循同一条基本规则:**写者独占,读者共享;写者饥饿问题需要额外机制缓解**。qrwlock 用"写者等待位"阻止新读者插队;rwsem 用 `HANDOFF` 位和 `RWSEM_WAIT_TIMEOUT` 强制交接;percpu-rwsem 用 `rcu_sync` 让新读者在写者出现后自动走慢路径。

## 2. 关键数据结构

### 2.1 `qrwlock`:一个 32 位计数 + 一把等待锁

`include/asm-generic/qrwlock_types.h:13`:

```c
typedef struct qrwlock {
	union {
		atomic_t cnts;
		struct {
#ifdef __LITTLE_ENDIAN
			u8 wlocked;	/* Locked for write? */
			u8 __lstate[3];
#else
			u8 __lstate[3];
			u8 wlocked;	/* Locked for write? */
#endif
		};
	};
	arch_spinlock_t		wait_lock;
} arch_rwlock_t;
```

`cnts` 的位域由 `include/asm-generic/qrwlock.h:27-31` 定义:

```c
#define	_QW_WAITING	0x100		/* A writer is waiting	   */
#define	_QW_LOCKED	0x0ff		/* A writer holds the lock */
#define	_QW_WMASK	0x1ff		/* Writer mask		   */
#define	_QR_SHIFT	9		/* Reader count shift	   */
#define _QR_BIAS	(1U << _QR_SHIFT)
```

也就是说:

- **低 9 位**是写者状态:`0x001`–`0x0ff` 表示写锁被持有(`_QW_LOCKED`),`0x100` 表示有写者在等待(`_QW_WAITING`);
- **第 9 位及以上**是读者计数:每个读者给 `cnts` 加 `_QR_BIAS`(512);
- `cnts & _QW_WMASK != 0` 时,新读者不能进入——这同时覆盖"写者持锁"和"写者等待"两种情况。

`wait_lock` 是一个普通的 `arch_spinlock_t`,用于串行化写者之间以及写者与读者慢路径之间的竞争。

### 2.2 `struct rw_semaphore`:计数、owner 与等待队列

`include/linux/rwsem.h:48`:

```c
context_lock_struct(rw_semaphore) {
	atomic_long_t count;
	atomic_long_t owner;
#ifdef CONFIG_RWSEM_SPIN_ON_OWNER
	struct optimistic_spin_queue osq; /* spinner MCS lock */
#endif
	raw_spinlock_t wait_lock;
	struct rwsem_waiter *first_waiter __guarded_by(&wait_lock);
#ifdef CONFIG_DEBUG_RWSEMS
	void *magic;
#endif
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
#endif
};
```

`count` 的位域(`kernel/locking/rwsem.c:118-128`,64 位架构):

```text
Bit  0    - writer locked bit
Bit  1    - waiters present bit
Bit  2    - lock handoff bit
Bits 3-7  - reserved
Bits 8-62 - 55-bit reader count
Bit  63   - read fail bit
```

- `RWSEM_WRITER_LOCKED`(bit 0):写锁被持有;
- `RWSEM_FLAG_WAITERS`(bit 1):等待队列非空;
- `RWSEM_FLAG_HANDOFF`(bit 2):要求当前持有者释放后把锁直接交给队首等待者,防止写者/读者饥饿;
- `RWSEM_READER_BIAS = 1 << 8`:每个读者给 `count` 加 256;读者计数最多 55 位;
- `RWSEM_FLAG_READFAIL`(bit 63):保留位,用于未来扩展;快路径检查 `RWSEM_READ_FAILED_MASK` 时一并判断。

`owner` 字段(`kernel/locking/rwsem.c:64-66`)在低位编码两个标志:

```c
#define RWSEM_READER_OWNED	(1UL << 0)
#define RWSEM_NONSPINNABLE	(1UL << 1)
#define RWSEM_OWNER_FLAGS_MASK	(RWSEM_READER_OWNED | RWSEM_NONSPINNABLE)
```

写者持锁时 `owner = current`;读者持锁时 `owner = 最后一个获取读锁的 task | RWSEM_READER_OWNED`;`NONSPINNABLE` 表示读者持锁且写者自旋超时,禁止继续乐观自旋。

### 2.3 `struct percpu_rw_semaphore`:per-CPU 计数 + 全局块

`include/linux/percpu-rwsem.h:13`:

```c
struct percpu_rw_semaphore {
	struct rcu_sync		rss;
	unsigned int __percpu	*read_count;
	struct rcuwait		writer;
	wait_queue_head_t	waiters;
	atomic_t		block;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
#endif
};
```

- `read_count`:每个 CPU 一个计数,读者快路径只做 `this_cpu_inc()`,不产生跨 CPU 缓存行争用;
- `block`:写者设置的"禁止新读者"标志;
- `rss`:`rcu_sync`,用来让读者侧知道"现在是否可以走快路径";写者通过 `rcu_sync_enter()` 等待一个 RCU-sched 宽限期,保证所有正在快路径上的读者都已离开;
- `writer`:`rcuwait`,写者等待读者排空时睡眠;
- `waiters`:读者/写者的慢路径等待队列。

## 3. 核心流程

### 3.1 qrwlock:读者快路径与写者排队

```mermaid
flowchart TD
    R[queued_read_lock] --> A[atomic_add_return_acquire _QR_BIAS]
    A --> B{cnts & _QW_WMASK == 0?}
    B -- 是 --> C[读锁获取成功]
    B -- 否 --> D[queued_read_lock_slowpath]
    D --> E{in_interrupt?}
    E -- 是 --> F[自旋等待 _QW_LOCKED 清零]
    E -- 否 --> G[减回 bias, 拿 wait_lock]
    G --> H[加回 bias, 自旋等待写者释放]
    H --> I[释放 wait_lock, 成功]
    W[queued_write_lock] --> J{cmpxchg 0 -> _QW_LOCKED}
    J -- 成功 --> K[写锁获取成功]
    J -- 失败 --> L[queued_write_lock_slowpath]
    L --> M[拿 wait_lock]
    M --> N{cnts == 0?}
    N -- 是 --> O[cmpxchg -> _QW_LOCKED]
    N -- 否 --> P[置 _QW_WAITING]
    P --> Q[自旋等待 cnts == _QW_WAITING]
    Q --> R2[cmpxchg -> _QW_LOCKED]
```

读者快路径(`include/asm-generic/qrwlock.h:78`):

```c
static inline void queued_read_lock(struct qrwlock *lock)
{
	int cnts;

	cnts = atomic_add_return_acquire(_QR_BIAS, &lock->cnts);
	if (likely(!(cnts & _QW_WMASK)))
		return;

	/* The slowpath will decrement the reader count, if necessary. */
	queued_read_lock_slowpath(lock);
}
```

- 先无条件加读者计数,再检查写者位;如果发现写者,慢路径会把加上的计数减回来;
- `acquire` 语义保证读者临界区不会重排到加计数之前。

读者慢路径(`kernel/locking/qrwlock.c:21`)有一个特殊分支:

```c
	if (unlikely(in_interrupt())) {
		/*
		 * Readers in interrupt context will get the lock immediately
		 * if the writer is just waiting (not holding the lock yet),
		 * so spin with ACQUIRE semantics until the lock is available
		 * without waiting in the queue.
		 */
		atomic_cond_read_acquire(&lock->cnts, !(VAL & _QW_LOCKED));
		return;
	}
```

中断上下文不能睡眠,所以如果写者只是"等待"而尚未"持有",读者可以直接自旋等 `_QW_LOCKED` 清零,不必进入 `wait_lock` 队列。

写者快路径(`include/asm-generic/qrwlock.h:94`)是一次 `cmpxchg 0 → _QW_LOCKED`;失败后进入 `queued_write_lock_slowpath()`(`kernel/locking/qrwlock.c:66`):

1. 拿 `wait_lock`,串行化多个写者;
2. 如果 `cnts == 0`,直接 `cmpxchg` 成 `_QW_LOCKED`;
3. 否则置 `_QW_WAITING`,让新读者看到写者存在;
4. 自旋等待 `cnts == _QW_WAITING`(所有读者退出);
5. `cmpxchg _QW_WAITING → _QW_LOCKED`,成为持有者;
6. 释放 `wait_lock`。

解锁:

- 读解锁(`include/asm-generic/qrwlock.h:108`):`atomic_sub_return_release(_QR_BIAS)`;
- 写解锁(`:120`):`smp_store_release(&lock->wlocked, 0)`——只清最低字节,保留读者计数。

### 3.2 rwsem:计数快路径

读者快路径(`kernel/locking/rwsem.c:249`):

```c
static inline bool rwsem_read_trylock(struct rw_semaphore *sem, long *cntp)
{
	*cntp = atomic_long_add_return_acquire(RWSEM_READER_BIAS, &sem->count);

	if (WARN_ON_ONCE(*cntp < 0))
		rwsem_set_nonspinnable(sem);

	if (!(*cntp & RWSEM_READ_FAILED_MASK)) {
		rwsem_set_reader_owned(sem);
		return true;
	}

	return false;
}
```

`RWSEM_READ_FAILED_MASK` 包含写锁位、等待位、handoff 位和 read-fail 位。只要任何一个置位,读者就必须走慢路径(或先回退计数)。

写者快路径(`kernel/locking/rwsem.c:264`):

```c
static inline bool rwsem_write_trylock(struct rw_semaphore *sem)
{
	long tmp = RWSEM_UNLOCKED_VALUE;

	if (atomic_long_try_cmpxchg_acquire(&sem->count, &tmp, RWSEM_WRITER_LOCKED)) {
		rwsem_set_owner(sem);
		return true;
	}

	return false;
}
```

只有 `count` 从 0 变成 `RWSEM_WRITER_LOCKED` 才成功;任何读者或等待位都会导致失败。

### 3.3 rwsem:慢路径、乐观自旋与 handoff

读者慢路径(`kernel/locking/rwsem.c:1017`)的流程:

1. **乐观偷锁**:如果锁被读者持有且没有写锁/handoff,直接把 `owner` 设为自己并返回(读者之间不互斥);
2. 如果自己是第一个读者且队列里有等待者,调用 `rwsem_mark_wake(RWSEM_WAKE_READ_OWNED)` 唤醒其他读者;
3. 否则入队,等待 `waiter.task` 被唤醒路径清空(`smp_load_acquire`);
4. 被信号打断时走 `out_nolock`,从队列摘除并返回 `-EINTR`。

写者慢路径(`kernel/locking/rwsem.c:1139`)的流程:

1. **乐观自旋**:如果 `owner` 指向正在运行的任务,调用 `rwsem_optimistic_spin()`(`:840`)在 OSQ 上排队自旋,尝试偷锁;
2. 自旋失败后入队,设置 `waiter.type = RWSEM_WAITING_FOR_WRITE`;
3. 循环调用 `rwsem_try_write_lock()`(`:625`):只有队首写者才能拿锁;
4. 等待超过 `RWSEM_WAIT_TIMEOUT`(`:357`,约 4ms)后设置 `HANDOFF` 位,要求持有者释放时直接交接;
5. 被 `HANDOFF` 唤醒后,调用 `rwsem_spin_on_owner()` 等待持有者离开。

`rwsem_mark_wake()`(`:429`)负责决定唤醒谁:

- 队首是写者且 `wake_type == RWSEM_WAKE_ANY`:把写者加入 `wake_q`,但**不把锁直接交给他**,其他写者仍可能偷锁;
- 队首是读者:先给读者计数加 `RWSEM_READER_BIAS`,然后批量把最多 `MAX_READERS_WAKEUP`(256,`:365`)个读者移到本地链表,再逐个加入 `wake_q`;
- 两趟扫描:第一趟只收集和计数,第二趟才清 `waiter.task` 并加入 `wake_q`,避免"读者还没睡就被唤醒、提前 `up_read` 导致计数下溢"。

### 3.4 rwsem:解锁与降级

- `__up_read()`(`kernel/locking/rwsem.c:1379`):`atomic_long_add_return_release(-RWSEM_READER_BIAS)`;如果结果是"只剩 WAITERS 位、没有锁持有者",调用 `rwsem_wake()` 唤醒等待者;
- `__up_write()`(`:1403`):`atomic_long_fetch_add_release(-RWSEM_WRITER_LOCKED)`;如果有 WAITERS,调用 `rwsem_wake()`;
- `__downgrade_write()`(`:1428`):原子地把 `count` 从 `WRITER_LOCKED` 改成 `READER_BIAS`(写锁变读锁),然后唤醒队首读者。降级期间写者不会丢失唤醒,因为 `downgrade` 后仍持读锁。

### 3.5 percpu_rw_semaphore:快路径与写者排空

```mermaid
sequenceDiagram
    participant R as 读者
    participant S as percpu_rw_semaphore
    participant W as 写者
    R->>S: percpu_down_read: rcu_sync_is_idle?
    Note over R: 是 -> this_cpu_inc(read_count)
    W->>S: percpu_down_write
    S->>S: rcu_sync_enter() 等待 RCU 宽限期
    S->>S: atomic_xchg(block, 1)
    loop readers_active_check
        S->>S: 汇总所有 CPU 的 read_count
    end
    S->>S: 等待总和为 0
    Note over W: 进入写临界区
    W->>S: percpu_up_write
    S->>S: atomic_set_release(block, 0)
    S->>S: wake_up(waiters)
    S->>S: rcu_sync_exit()
```

读者快路径(`include/linux/percpu-rwsem.h:48`):

```c
	preempt_disable();
	if (likely(rcu_sync_is_idle(&sem->rss)))
		this_cpu_inc(*sem->read_count);
	else
		__percpu_down_read(sem, false, freezable);
	preempt_enable();
```

- `rcu_sync_is_idle()` 为真时,说明没有写者,读者只做一次 per-CPU 自增;
- `preempt_disable()` 保证读侧临界区不会在中间被调度走,否则 per-CPU 计数可能在迁移后错乱;
- 写者出现后,`rcu_sync_enter()` 会等待一个 RCU-sched 宽限期,保证所有正在快路径上的读者都已离开;此后新读者看到 `rcu_sync_is_idle() == false`,走慢路径。

写者路径(`kernel/locking/percpu-rwsem.c:227`):

1. `rcu_sync_enter(&sem->rss)`:通知读者走慢路径;
2. `atomic_xchg(&sem->block, 1)`:设置全局块,阻止新读者;
3. `rcuwait_wait_event(&sem->writer, readers_active_check(sem), ...)`:反复调用 `readers_active_check()`(`:212`)汇总所有 CPU 的 `read_count`,直到总和为 0;
4. 进入写临界区。

`percpu_up_write()`(`:262`)反过来:`atomic_set_release(&sem->block, 0)`,唤醒等待者,再 `rcu_sync_exit()` 恢复读者快路径。

读者慢路径(`__percpu_down_read()` `:169`)与写者慢路径(`percpu_rwsem_wait()` `:141`)共用一个等待队列,通过 `WQ_FLAG_CUSTOM` 区分读者/写者:`percpu_rwsem_wake_function()`(`:119`)先尝试 `__percpu_rwsem_trylock()`,成功才唤醒;读者被唤醒后返回 1(继续唤醒下一个),写者被唤醒后返回 0(停止,因为写者独占)。

### 3.6 RT 变体:rwbase_rt

`CONFIG_PREEMPT_RT` 下,`struct rw_semaphore` 不再是 `count/owner/wait_lock`,而是内嵌 `struct rwbase_rt`(`include/linux/rwsem.h:153`),底层用 `rt_mutex` 实现读写信号量:

- 读者之间仍共享,写者独占;
- 写者等待时支持优先级继承;
- `down_read()`/`down_write()` 的慢路径会睡眠,因此不能在中断上下文使用;
- `kernel/locking/rwbase_rt.c` 通过 `rt_mutex` 的 `wait_lock` 和 `rt_mutex_waiter` 管理读者/写者队列,读者计数用 `atomic_t` 维护。

qrwlock 在 RT 下也变成 `rwlock_t` 基于 `rwbase_rt` 的实现,写者等待时同样可睡眠。

## 4. 关键代码走读

### 4.1 `kernel/locking/qrwlock.c:21(queued_read_lock_slowpath)`:中断上下文的特殊处理

```c
	if (unlikely(in_interrupt())) {
		atomic_cond_read_acquire(&lock->cnts, !(VAL & _QW_LOCKED));
		return;
	}
	atomic_sub(_QR_BIAS, &lock->cnts);

	trace_contention_begin(lock, LCB_F_SPIN | LCB_F_READ);

	arch_spin_lock(&lock->wait_lock);
	atomic_add(_QR_BIAS, &lock->cnts);
	atomic_cond_read_acquire(&lock->cnts, !(VAL & _QW_LOCKED));
	arch_spin_unlock(&lock->wait_lock);
```

- 中断上下文不能睡眠,所以如果写者只是"等待"(`_QW_WAITING`)而未"持有"(`_QW_LOCKED`),读者可以直接自旋等锁;
- 普通上下文先减回快路径加上的读者计数,再拿 `wait_lock` 排队;
- 重新加回读者计数后,用 `atomic_cond_read_acquire()` 等待写者释放;`acquire` 语义保证读者临界区不会重排到等待之前。

### 4.2 `kernel/locking/qrwlock.c:66(queued_write_lock_slowpath)`:写者排队

```c
	arch_spin_lock(&lock->wait_lock);

	if (!(cnts = atomic_read(&lock->cnts)) &&
	    atomic_try_cmpxchg_acquire(&lock->cnts, &cnts, _QW_LOCKED))
		goto unlock;

	atomic_or(_QW_WAITING, &lock->cnts);

	do {
		cnts = atomic_cond_read_relaxed(&lock->cnts, VAL == _QW_WAITING);
	} while (!atomic_try_cmpxchg_acquire(&lock->cnts, &cnts, _QW_LOCKED));
unlock:
	arch_spin_unlock(&lock->wait_lock);
```

- 先在 `wait_lock` 下尝试直接抢锁,处理"到达时读者刚好全部退出"的情况;
- 置 `_QW_WAITING` 后,新读者会在快路径看到写者,从而走慢路径排队,避免读者无限插队;
- 自旋条件是 `cnts == _QW_WAITING`:所有读者都退出,只剩等待位;
- `cmpxchg _QW_WAITING → _QW_LOCKED` 是原子的,确保只有一个写者成功。

### 4.3 `kernel/locking/rwsem.c:1284(__down_read_common)`:读者快路径与慢路径

```c
static __always_inline int __down_read_common(struct rw_semaphore *sem, int state)
{
	int ret = 0;
	long count;

	preempt_disable();
	if (!rwsem_read_trylock(sem, &count)) {
		if (IS_ERR(rwsem_down_read_slowpath(sem, count, state))) {
			ret = -EINTR;
			goto out;
		}
		DEBUG_RWSEMS_WARN_ON(!is_rwsem_reader_owned(sem), sem);
	}
out:
	preempt_enable();
	return ret;
}
```

- `preempt_disable()` 与 `preempt_enable()` 保证快路径的 `this_cpu`/原子操作不会被调度打断;
- `rwsem_read_trylock()` 失败时,把已经加上的读者计数交给慢路径处理(慢路径会决定是偷锁、排队还是回退);
- 慢路径返回 `ERR_PTR(-EINTR)` 时,把错误转换为 `-EINTR` 返回给调用者。

### 4.4 `kernel/locking/rwsem.c:429(rwsem_mark_wake)`:读者批量唤醒

```c
	INIT_LIST_HEAD(&wlist);
	do {
		next = next_waiter(sem, waiter);
		if (waiter->type == RWSEM_WAITING_FOR_WRITE)
			continue;

		woken++;
		list_move_tail(&waiter->list, &wlist);
		if (sem->first_waiter == waiter)
			sem->first_waiter = next;

		if (unlikely(woken >= MAX_READERS_WAKEUP))
			break;
	} while ((waiter = next) != NULL);
```

- 只把读者移到本地链表,写者留在原队列;
- `MAX_READERS_WAKEUP = 0x100`(256)限制单次唤醒的读者数量,避免写者长时间拿不到 `wait_lock`;
- 两趟扫描:第一趟只修改链表和计数,第二趟才清 `waiter->task` 并加入 `wake_q`,保证读者计数在唤醒前已经增加。

### 4.5 `kernel/locking/percpu-rwsem.c:227(percpu_down_write)`:写者排空读者

```c
	rwsem_acquire(&sem->dep_map, 0, 0, _RET_IP_);

	rcu_sync_enter(&sem->rss);

	if (!__percpu_down_write_trylock(sem)) {
		percpu_rwsem_wait(sem, /* .reader = */ false, false);
		contended = true;
	}

	rcuwait_wait_event(&sem->writer, readers_active_check(sem), TASK_UNINTERRUPTIBLE);
```

- `rcu_sync_enter()` 让新读者走慢路径,并等待一个 RCU-sched 宽限期;
- `__percpu_down_write_trylock()` 用 `atomic_xchg(&sem->block, 1)` 设置全局块,同时实现写者之间的互斥;
- `readers_active_check()` 汇总所有 CPU 的 `read_count`,只有总和为 0 才返回真;`rcuwait_wait_event()` 在条件不成立时睡眠,读者退出时通过 `rcuwait_wake_up()` 唤醒写者。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_RWSEM_SPIN_ON_OWNER` | 允许写者在 owner 运行时乐观自旋 | `struct rw_semaphore.osq`、`rwsem_optimistic_spin()`(`kernel/Kconfig.locks:231`) |
| `CONFIG_DEBUG_RWSEMS` | 记录 magic、检查非法解锁 | `struct rw_semaphore.magic`、`DEBUG_RWSEMS_WARN_ON()`(`lib/Kconfig.debug:1526`) |
| `CONFIG_DEBUG_LOCK_ALLOC` | lockdep map | `dep_map`、`down_read_nested()` 等嵌套 API |
| `CONFIG_PREEMPT_RT` | rwsem/rwlock 改为 rtmutex 实现 | `struct rwbase_rt`、`kernel/locking/rwbase_rt.c`;写者等待可睡眠、支持 PI |
| `CONFIG_SMP` | percpu-rwsem 的 per-CPU 计数 | 单核下 per-CPU 快路径退化为普通计数 |
| `CONFIG_PROVE_LOCKING` | 检查读写锁的上下文与嵌套 | `lock_acquire()` 的读/写属性 |

## 6. 与其他模块的交互

- **内存管理**:`mm->mmap_lock` 是 `rw_semaphore`(`include/linux/mm_types.h:1254`),读路径(缺页、`mmap` 读)共享,写路径(`mmap`/`munmap`/`mprotect`)独占;`mem_hotplug_lock` 是 percpu-rwsem(`mm/memory_hotplug.c:215`、`:265`)。
- **VFS**:`inode->i_rwsem` 是 `rw_semaphore`(`include/linux/fs.h:816`),目录修改写锁、查找读锁;`sb->s_umount` 也是 rwsem,冻结/解冻使用 `percpu_rw_semaphore`。
- **cgroup**:`cgroup_threadgroup_rwsem` 是 percpu-rwsem(`kernel/cgroup/cgroup.c:105`),fork/exit 读锁,线程组迁移写锁。
- **CPU 热插拔**:`cpu_hotplug_lock` 是 percpu-rwsem(`kernel/cpu.c:490`、`:508`),`for_each_online_cpu()` 读者,`bringup_cpu()`/`take_cpu_down()` 写者。
- **锁与 RCU**:qrwlock/rwsem 都依赖 `smp_cond_load_acquire()` 做有界自旋;percpu-rwsem 依赖 `rcu_sync` 的宽限期语义。见 [19-lock.md](./19-lock.md)、[20-rcu.md](./20-rcu.md)。
- **等待队列**:rwsem 的慢路径用 `wake_q` 批量唤醒;percpu-rwsem 用 `wait_queue_head` 管理慢路径等待者。见 [49-wait-queue.md](./49-wait-queue.md)。

## 7. 参考资料

### 官方文档

- `Documentation/locking/locktypes.rst` —— 锁分类、读写锁的上下文规则
- `Documentation/locking/percpu-rw-semaphore.rst` —— percpu 读写信号量的设计与使用
- `Documentation/locking/rt-mutex-design.rst` —— RT 下读写信号量的 PI 语义

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:自旋锁与互斥锁的基础
- [20-rcu.md](./20-rcu.md) —— RCU:`rcu_sync` 与 `rcuwait`
- [49-wait-queue.md](./49-wait-queue.md) —— 等待队列:rwsem 慢路径的唤醒
- [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md) —— 虚拟内存:`mmap_lock` 的使用
- [15-vfs-inode.md](../vfs/15-vfs-inode.md) —— VFS inode:`i_rwsem` 的使用
- [33-vfs-mount.md](../vfs/33-vfs-mount.md) —— 挂载树:`s_umount` 与 `namespace_sem`
