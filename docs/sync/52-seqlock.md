# 52 序列锁:seqcount 与 seqlock

> **对应源码**:`include/linux/seqlock.h`、`include/linux/seqlock_types.h`
> **内核版本**:v7.3.9

## 1. 概述

序列锁(seqlock)是一种**读侧几乎无锁、写侧串行化**的一致性机制:

- **读者**不阻塞、不写任何共享状态,只读取一个单调递增的序列号;如果读期间序列号变化(说明有写者),读者就重试;
- **写者**在修改数据前把序列号加 1(变成奇数),修改完再加 1(变回偶数);写者之间必须用外部锁或内嵌自旋锁串行化;
- 读者看到奇数序列号时,知道写者正在进行,不能使用当前数据;看到偶数序列号且前后一致时,读到的数据是一致的快照。

它适合**读多写少、数据可以被完整复制、读者不能容忍睡眠**的场景,例如:

- `dentry` 的 `rename_lock`:读者遍历 dcache 树,写者 `rename`/`move`;
- `mount_lock`:读者查找挂载树,写者 mount/umount;
- timekeeping 的 `vdso` 数据:读者在用户态读取时间,写者周期性更新;
- `zone->span_seqlock`:读者读取 zone 的范围,写者在内存热插拔时更新。

seqlock 的两个重要限制(`include/linux/seqlock_types.h:10-32` 的注释):

1. **受保护的数据不能包含指针**:写者可能让读者正在跟随的指针失效;
2. **写者必须串行化且不可抢占**:否则两个写者同时修改,读者会看到撕裂的数据;如果读者可能在中断/软中断中调用,写者还必须关中断/关下半部。

Linux 提供三层封装:

| 类型 | 写者保护 | 适用场景 |
| ---- | -------- | -------- |
| `seqcount_t` | 无,由调用者保证 | 写者已经持有其它锁(如 `rename_lock` 的写侧由 `d_lock` 保护) |
| `seqcount_LOCKNAME_t` | 关联的 `raw_spinlock`/`spinlock`/`rwlock`/`mutex` | 让 lockdep 验证写侧确实持锁;RT 下用关联锁避免写者被抢占 |
| `seqlock_t` | 内嵌 `spinlock_t` | 最常用;`write_seqlock()` 自动加锁、关抢占 |

此外还有 `seqcount_latch_t`:用序列号的奇偶性在**两份数据副本**之间切换,允许读者在写者修改期间安全读取另一份副本。

## 2. 关键数据结构

### 2.1 `seqcount_t`

`include/linux/seqlock_types.h:33`:

```c
typedef struct seqcount {
	unsigned sequence;
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map dep_map;
#endif
} seqcount_t;
```

- `sequence`:序列号。写者进入时 `++`(奇数),退出时再 `++`(偶数);读者只在偶数时读取数据;
- `dep_map`:仅 lockdep 下存在,用于记录读侧访问、验证写侧持锁。

初始化:`SEQCNT_ZERO(name)`(`include/linux/seqlock.h:88`)或 `seqcount_init(s)`(`:61`)。

### 2.2 `seqcount_LOCKNAME_t`:带关联锁的序列计数

`include/linux/seqlock_types.h:62-71` 用宏生成了四种变体:

```c
#define SEQCOUNT_LOCKNAME(lockname, locktype, preemptible, lockbase)	\
typedef struct seqcount_##lockname {					\
	seqcount_t		seqcount;				\
	__SEQ_LOCK(locktype	*lock);					\
} seqcount_##lockname##_t;

SEQCOUNT_LOCKNAME(raw_spinlock, raw_spinlock_t,  false,    raw_spin)
SEQCOUNT_LOCKNAME(spinlock,     spinlock_t,      __SEQ_RT, spin)
SEQCOUNT_LOCKNAME(rwlock,       rwlock_t,        __SEQ_RT, read)
SEQCOUNT_LOCKNAME(mutex,        struct mutex,    true,     mutex)
```

- `seqcount_spinlock_t`:写侧用 `spinlock_t` 串行化,最常见;
- `seqcount_mutex_t`:写侧用 `mutex`,允许写者睡眠;读者仍不能睡眠;
- `seqcount_raw_spinlock_t`:写侧用 `raw_spinlock_t`,可用于 RT 或硬中断;
- `seqcount_rwlock_t`:写侧用 `rwlock_t` 的写锁。

`__SEQ_LOCK()` 宏(`:56-60`)在 `CONFIG_LOCKDEP` 或 `CONFIG_PREEMPT_RT` 下才保留 `lock` 字段,否则编译掉以节省空间。

### 2.3 `seqlock_t`

`include/linux/seqlock_types.h:84`:

```c
context_lock_struct(seqlock) {
	/*
	 * Make sure that readers don't starve writers on PREEMPT_RT: use
	 * seqcount_spinlock_t instead of seqcount_t. Check __SEQ_LOCK().
	 */
	seqcount_spinlock_t seqcount;
	spinlock_t lock;
};
typedef struct seqlock seqlock_t;
```

`seqlock_t` 是"自带写者锁"的序列计数:

- `write_seqlock()` 先拿 `lock`,再 `write_seqcount_begin()`;
- `write_sequnlock()` 先 `write_seqcount_end()`,再放 `lock`;
- 读侧 `read_seqbegin()`/`read_seqretry()` 完全不碰 `lock`,所以读者不会阻塞写者,写者也不会阻塞读者。

### 2.4 `seqcount_latch_t`

`include/linux/seqlock.h:610`:

```c
typedef struct {
	seqcount_t seqcount;
} seqcount_latch_t;
```

它复用 `seqcount_t` 的序列号,但语义不同:**最低位不是"写者正在进行",而是"当前应该读哪一份副本"**。写者修改 `data[0]` 时让读者去读 `data[1]`,修改 `data[1]` 时让读者去读 `data[0]`;代价是数据要存两份。

## 3. 核心流程

### 3.1 读侧协议:`read_seqbegin()` / `read_seqretry()`

```mermaid
flowchart TD
    A[read_seqbegin] --> B[seqprop_sequence]
    B --> C{smp_load_acquire sequence}
    C --> D{seq & 1?}
    D -- 是 --> E[cpu_relax 重试]
    E --> C
    D -- 否 --> F[读取受保护数据]
    F --> G[read_seqretry seq]
    G --> H{smp_rmb; sequence == seq?}
    H -- 是 --> I[读取有效]
    H -- 否 --> J[重试整个读侧]
```

`__read_seqcount_begin()`(`include/linux/seqlock.h:272`):

```c
#define __read_seqcount_begin(s)					\
({									\
	unsigned __seq;							\
									\
	while (unlikely((__seq = seqprop_sequence(s)) & 1))		\
		cpu_relax();						\
									\
	kcsan_atomic_next(KCSAN_SEQLOCK_REGION_MAX);			\
	__seq;								\
})
```

- `seqprop_sequence()` 对 `seqcount_t` 就是 `smp_load_acquire(&s->sequence)`(`:210`);
- 奇数表示写者正在修改,读者忙等;`cpu_relax()` 降低总线争用并给超线程让路;
- 返回的偶数序列号是读侧的"快照版本"。

`read_seqcount_retry()`(`:406`):

```c
static inline int do_read_seqcount_retry(const seqcount_t *s, unsigned start)
{
	smp_rmb();
	return do___read_seqcount_retry(s, start);
}
```

- `smp_rmb()` 保证读侧的数据读取不会重排到序列号检查之后;
- 如果 `sequence != start`,说明读期间有写者完成,必须重试。

`seqlock_t` 的读侧只是薄包装:`read_seqbegin()`(`:835`)调用 `read_seqcount_begin(&sl->seqcount)`,`read_seqretry()`(`:852`)调用 `read_seqcount_retry()`。

### 3.2 写侧协议:`write_seqlock()` 与 `write_seqcount_begin()/end()`

`write_seqcount_begin()`(`include/linux/seqlock.h:492`)展开为:

```c
	do_write_seqcount_begin(seqprop_ptr(s));
```

而 `do_write_seqcount_begin_nested()`(`:476`)最终调用 `do_raw_write_seqcount_begin()`(`:429`):

```c
static inline void do_raw_write_seqcount_begin(seqcount_t *s)
{
	kcsan_nestable_atomic_begin();
	s->sequence++;
	smp_wmb();
}
```

- `sequence++` 把序列号变成奇数,告诉读者"正在修改";
- `smp_wmb()` 保证"序列号变成奇数"先于后续的数据写入可见。

写侧结束 `do_raw_write_seqcount_end()`(`:450`):

```c
static inline void do_raw_write_seqcount_end(seqcount_t *s)
{
	smp_wmb();
	s->sequence++;
	kcsan_nestable_atomic_end();
}
```

- `smp_wmb()` 保证数据写入先于"序列号变回偶数"可见;
- 再 `sequence++`,序列号回到偶数。

`seqlock_t` 的写侧把锁和序列号绑定在一起:

```c
static inline void write_seqlock(seqlock_t *sl)
{
	spin_lock(&sl->lock);
	do_write_seqcount_begin(&sl->seqcount.seqcount);
}

static inline void write_sequnlock(seqlock_t *sl)
{
	do_write_seqcount_end(&sl->seqcount.seqcount);
	spin_unlock(&sl->lock);
}
```

- `spin_lock()` 自动 `preempt_disable()`,满足"写者不可抢占"的要求;
- 如果读侧可能在中断/软中断中运行,必须使用 `write_seqlock_irqsave()`/`write_seqlock_bh()` 变体(`:975`/`:905`),否则写者可能被中断打断,读者在中断里看到奇数序列号后忙等,造成死锁。

### 3.3 带关联锁的变体:lockdep 与 RT

`seqprop_sequence()` 对 `seqcount_LOCKNAME_t` 的实现(`include/linux/seqlock.h:159-180`)是理解 RT 行为的关键:

```c
static __always_inline unsigned
__seqprop_##lockname##_sequence(const seqcount_##lockname##_t *s)
{
	unsigned seq = smp_load_acquire(&s->seqcount.sequence);

	if (!IS_ENABLED(CONFIG_PREEMPT_RT))
		return seq;

	if (preemptible && unlikely(seq & 1)) {
		__SEQ_LOCK(lockbase##_lock(s->lock));
		__SEQ_LOCK(lockbase##_unlock(s->lock));

		/*
		 * Re-read the sequence counter since the (possibly
		 * preempted) writer made progress.
		 */
		seq = smp_load_acquire(&s->seqcount.sequence);
	}

	return seq;
}
```

- 非 RT:直接返回序列号,读者不碰锁;
- RT + 可抢占的关联锁(如 `spinlock_t`):读者看到奇数序列号时,**先拿一次关联锁再放掉**,强制让被抢占的写者继续执行到写侧结束;然后重新读序列号。
- 这解决了 RT 下的"读者忙等导致写者饥饿"问题:写者不再依赖 `preempt_disable()` 来保证前进,而是靠读者主动让路。

`seqprop_assert()`(`:220`)在 lockdep 下会 `lockdep_assert_held(s->lock)`,确保写侧确实持有关联锁。

### 3.4 `seqcount_latch_t`:双副本切换

`raw_read_seqcount_latch()`(`include/linux/seqlock.h:639`)只读序列号,用最低位选择副本:

```c
	return READ_ONCE(s->seqcount.sequence);
```

写者 `raw_write_seqcount_latch()`(`:697`):

```c
	smp_wmb();	/* prior stores before incrementing "sequence" */
	s->seqcount.sequence++;
	smp_wmb();      /* increment "sequence" before following stores */
```

典型用法(`:732-760` 的注释):

```c
	struct latch_struct {
		seqcount_latch_t	seq;
		struct data_struct	data[2];
	};

	void latch_modify(struct latch_struct *latch, ...)
	{
		write_seqcount_latch_begin(&latch->seq);
		modify(latch->data[0], ...);
		write_seqcount_latch(&latch->seq);
		modify(latch->data[1], ...);
		write_seqcount_latch_end(&latch->seq);
	}

	struct entry *latch_query(struct latch_struct *latch, ...)
	{
		struct entry *entry;
		unsigned seq, idx;

		do {
			seq = read_seqcount_latch(&latch->seq);
			idx = seq & 0x01;
			entry = data_query(latch->data[idx], ...);
		} while (read_seqcount_latch_retry(&latch->seq, seq));

		return entry;
	}
```

- 写者先让读者去读 `data[1]`,修改 `data[0]`;再让读者去读 `data[0]`,修改 `data[1]`;
- 读者始终读"正在被修改的那一份"的对立面,因此不需要原子修改数据;
- 代价是数据双份存储,写者要做两次修改。

### 3.5 `write_seqcount_invalidate()`:让正在进行的读侧全部失败

`do_write_seqcount_invalidate()`(`include/linux/seqlock.h:592`):

```c
	smp_wmb();
	kcsan_nestable_atomic_begin();
	s->sequence+=2;
	kcsan_nestable_atomic_end();
```

它把序列号加 2(保持奇偶性不变),使所有正在进行的读侧在 `read_seqcount_retry()` 时发现序列号变化而重试。用于"数据被整体替换、旧快照不能再使用"的场景。

### 3.6 `read_seqbegin_or_lock()`:读侧可选加锁

`read_seqbegin_or_lock()`(`:1146`)根据传入的 `seq` 决定走无锁读还是加锁读:

- `seq` 为偶数(通常初始化为 0):调用 `read_seqbegin()` 并把新的序列号写回 `seq`;
- `seq` 为奇数:调用 `read_seqlock_excl()` 直接持锁读,`seq` 保持奇数。

`need_seqretry()`(`:1162`)在 `seq` 为偶数且序列号已变化时返回 `true`;`done_seqretry()`(`:1176`)在 `seq` 为奇数时调用 `read_sequnlock_excl()` 释放锁。典型用法:

```c
	unsigned seq = 0;

	do {
		read_seqbegin_or_lock(&lock, &seq);

		/* ... 读侧临界区 ... */

	} while (need_seqretry(&lock, seq));

	done_seqretry(&lock, seq);
```

第一次循环 `seq == 0`,走无锁读;如果写者正在修改,`need_seqretry()` 返回 `true`,第二次循环 `seq` 为奇数,于是改为持锁读,避免无限重试。这套 API 适合"读侧偶尔需要强一致"的场景。

## 4. 关键代码走读

### 4.1 `include/linux/seqlock.h:429(do_raw_write_seqcount_begin)`:写侧进入

```c
	kcsan_nestable_atomic_begin();
	s->sequence++;
	smp_wmb();
```

- `sequence++` 是普通自增,不是原子操作:因为写侧已经被外部锁串行化,不需要 `atomic_t`;
- `smp_wmb()` 是必须的:读者先读序列号再读数据,写者必须保证"序列号变奇"先于"数据修改"可见,否则读者可能看到旧序列号 + 新数据。

### 4.2 `include/linux/seqlock.h:450(do_raw_write_seqcount_end)`:写侧退出

```c
	smp_wmb();
	s->sequence++;
	kcsan_nestable_atomic_end();
```

- 顺序与进入相反:先保证数据写入可见,再让序列号变回偶数;
- 如果写者忘记调用 `write_seqcount_end()`,读者会永远看到奇数序列号并忙等,因此写侧必须成对使用。

### 4.3 `include/linux/seqlock.h:159(__seqprop_lockname_sequence)`:RT 下的读者让路

```c
	if (preemptible && unlikely(seq & 1)) {
		__SEQ_LOCK(lockbase##_lock(s->lock));
		__SEQ_LOCK(lockbase##_unlock(s->lock));
		seq = smp_load_acquire(&s->seqcount.sequence);
	}
```

- 读者发现写者正在进行时,主动获取并立即释放写者的关联锁;
- 如果写者被抢占,它会在读者释放锁后继续执行到写侧结束;
- 读者重新读取序列号,通常此时已经是偶数,可以继续读数据;
- 非 RT 下这段代码被 `IS_ENABLED(CONFIG_PREEMPT_RT)` 编译掉。

### 4.4 `include/linux/seqlock.h:697(raw_write_seqcount_latch)`:双副本切换

```c
	smp_wmb();	/* prior stores before incrementing "sequence" */
	s->seqcount.sequence++;
	smp_wmb();      /* increment "sequence" before following stores */
```

- 第一个 `smp_wmb()` 保证"上一份副本的修改"先于"切换到另一份"可见;
- 第二个 `smp_wmb()` 保证"切换"先于"开始修改新副本"可见;
- 读者用 `seq & 1` 选副本,再用 `raw_read_seqcount_latch_retry()` 检查序列号是否变化。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_DEBUG_LOCK_ALLOC` | lockdep map/断言 | `seqcount_t.dep_map`、`seqprop_assert()`、`seqcount_lockdep_reader_access()` |
| `CONFIG_PREEMPT_RT` | 关联锁参与读者让路 | `__SEQ_LOCK()` 保留 `lock` 字段;读者看到奇数序列号时 lock/unlock 关联锁 |
| `CONFIG_KCSAN` | 把 seqlock 读侧标记为原子区域 | `kcsan_atomic_next(KCSAN_SEQLOCK_REGION_MAX)`、`kcsan_nestable_atomic_begin/end()` |
| `CONFIG_SMP` | 内存屏障的实际开销 | UP 下 `smp_wmb()`/`smp_rmb()` 退化为 `barrier()` |
| `CONFIG_DEBUG_SPINLOCK` | 检查内嵌 `spinlock_t` 的魔法数 | `seqlock_t.lock` 的调试检查 |

## 6. 与其他模块的交互

- **dentry**:`rename_lock` 是 `seqlock_t`(`fs/dcache.c`),读者在 RCU 查找时用 `read_seqbegin()`/`read_seqretry()` 重试,写者在 `d_move()`/`d_exchange()` 时用 `write_seqlock()`。见 [16-vfs-dentry.md](../vfs/16-vfs-dentry.md)。
- **挂载树**:`mount_lock` 是 `seqlock_t`,读者 `read_seqbegin()` + RCU 查找,写者 `lock_mount_hash()`;`legitimize_mnt()` 用序列号复查挂载是否仍然有效。见 [33-vfs-mount.md](../vfs/33-vfs-mount.md)。
- **内存热插拔**:`zone->span_seqlock` 保护 `zone_start_pfn`/`spanned_pages`,读者 `zone_span_seqbegin()`,写者 `zone_set_span()`。见 [46-mm-memory-hotplug.md](../memory/46-mm-memory-hotplug.md)。
- **timekeeping/vDSO**:时钟数据的读取使用 seqlock,用户态通过 vDSO 读取时不会阻塞内核更新。见 `kernel/time/timekeeping.c` 与 `arch/x86/entry/vdso/vma.c`。
- **锁与 RCU**:seqlock 的读者不阻塞写者,但会忙等;如果读侧可能很长,优先考虑 RCU。见 [19-lock.md](./19-lock.md)、[20-rcu.md](./20-rcu.md)。

## 7. 参考资料

### 官方文档

- `Documentation/locking/seqlock.rst` —— seqlock/seqcount 的 API、内存序与使用规则
- `Documentation/locking/locktypes.rst` —— PREEMPT_RT 下 seqlock 的锁语义
- `Documentation/memory-barriers.txt` —— `smp_rmb()`/`smp_wmb()`/`smp_load_acquire()` 的定义

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:自旋锁与内存屏障
- [20-rcu.md](./20-rcu.md) —— RCU:另一种读侧无锁机制
- [16-vfs-dentry.md](../vfs/16-vfs-dentry.md) —— dentry:`rename_lock` 的使用
- [33-vfs-mount.md](../vfs/33-vfs-mount.md) —— 挂载树:`mount_lock` 的使用
- [46-mm-memory-hotplug.md](../memory/46-mm-memory-hotplug.md) —— 内存热插拔:`span_seqlock`
