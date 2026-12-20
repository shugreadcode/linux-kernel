# 55 per-CPU 数据的同步:local_lock 与 percpu-refcount

> **对应源码**:`include/linux/local_lock.h`、`include/linux/local_lock_internal.h`、`include/linux/preempt.h`、`include/linux/percpu-refcount.h`、`lib/percpu-refcount.c`、`include/linux/sched.h`、`kernel/softirq.c`
> **内核版本**:v7.3.9

## 1. 概述

per-CPU 变量的核心收益是**免锁快路径**:每个 CPU 只操作自己的副本,缓存行不再在核间"乒乓",`this_cpu_add()` 一条指令就能完成一次计数。但"每 CPU 一份"不等于"没有并发":同一个 CPU 上,访问 per-CPU 数据的代码可能被更高优先级的上下文重入——任务被抢占后迁移到别的 CPU、被硬中断/软中断打断、甚至在 NMI 里再次执行。因此 per-CPU 数据需要的不是一把跨 CPU 的自旋锁,而是**"把本 CPU 上的其它上下文挡在门外"**:关抢占、关迁移或关中断。

`local_lock_t` 就是这类动作的**具名包装**。它与 `spinlock_t` 的区别在语义而非实现:spinlock 保证"任意时刻全系统只有一个持有者",local_lock 保证"**当前 CPU 上**只有一个持有者",并且永远不存在跨 CPU 争用,所以非 RT 内核里它根本不需要存储任何运行时状态。PREEMPT_RT 下它退化为 per-CPU 的 `spinlock_t`(底层是 `rt_mutex`),持锁期间可以睡眠但不能被迁移。

`percpu_ref` 解决的是另一维度的问题:一个被海量路径高频 get/put 的对象引用计数(如 `request_queue`、`kioctx`、`blkcg`),若用单个 `atomic_t`,每次 get/put 都要争抢同一缓存行。它把计数拆成 per-CPU 快路径,但为了仍能判断"计数归零"以完成优雅关闭,引入了 **percpu → atomic → dead** 的状态切换:per-CPU 模式下 `put` 不检查 0,只有 `kill` 触发切换、经过 RCU 宽限期把所有 per-CPU 计数汇总到 atomic 计数器之后,`put` 才可能触发 `release`。两者合起来就是 per-CPU 数据同步的两个基本工具:**local_lock 保护"访问",percpu_ref 保护"生命周期"**。

本文先看两者的数据结构,再走读 `local_lock()` 在 RT/非 RT 下的展开与 `percpu_ref` 的状态机,最后给出配置项与真实使用者。锁的通用部分(qspinlock、lockdep、PREEMPT_RT 的 spinlock 语义)见 [19-lock.md](./19-lock.md),per-CPU 内存本身的分配见 [../memory/43-mm-percpu.md](../memory/43-mm-percpu.md)。

## 2. 关键数据结构

### 2.1 `local_lock_t` / `local_trylock_t`(非 RT)

`include/linux/local_lock_internal.h:14`(`context_lock_struct(local_lock)`):

```c
context_lock_struct(local_lock) {
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
	struct task_struct	*owner;
#endif
};
typedef struct local_lock local_lock_t;

context_lock_struct(local_trylock) {
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	struct lockdep_map	dep_map;
	struct task_struct	*owner;
#endif
	u8		acquired;
};
typedef struct local_trylock local_trylock_t;
```

- `context_lock_struct(name)` 在未开启 Clang 上下文分析时就是 `struct name`(`include/linux/compiler-context-analysis.h:188`),所以 `local_lock_t` 是普通结构体。
- **非 RT 下 `local_lock_t` 没有任何运行时状态**:关闭 `CONFIG_DEBUG_LOCK_ALLOC` 时它是空结构体,"锁是否被持有"由 `preempt_count` 隐式表达。这是它比 `spinlock_t` 便宜的根本原因——没有锁字、没有原子操作、没有缓存行。
- 打开 `CONFIG_DEBUG_LOCK_ALLOC` 后额外带 `dep_map` 和 `owner`:lockdep 用 `dep_map` 把 `local_lock()` 记成一次 `LD_LOCK_PERCPU` 类型的加锁(`include/linux/lockdep_types.h:35`),`owner` 用来发现"同一把锁未解锁就再次加锁"。
- `local_trylock_t` 多了一个 `u8 acquired`(`:28`),这是 trylock 唯一需要的状态:非 RT 的 `local_trylock()` 先 `preempt_disable()`,再读这个字节判断本 CPU 的外层上下文是否已持有。两种锁类型不通用——`__local_lock_acquire()` 用 `_Generic` 区分,只有 `local_trylock_t *` 才会写 `acquired`(`:108`)。

### 2.2 `local_lock_t`(PREEMPT_RT)

`include/linux/local_lock_internal.h:241`:

```c
/*
 * On PREEMPT_RT local_lock maps to a per CPU spinlock, which protects the
 * critical section while staying preemptible.
 */
typedef spinlock_t local_lock_t;
typedef spinlock_t local_trylock_t;

#define INIT_LOCAL_LOCK(lockname) __LOCAL_SPIN_LOCK_UNLOCKED((lockname))
```

RT 下 `spinlock_t` 是 `rt_mutex_base` 的封装(见 [19-lock.md](./19-lock.md) §2.1),`local_lock_t` 也就成了真正的锁:有 owner、有等待队列、可睡眠。`__LOCAL_SPIN_LOCK_UNLOCKED()`(`include/linux/spinlock_types.h:65`)用 `LOCAL_SPIN_DEP_MAP_INIT` 把 lockdep 类型标成 per-CPU 锁。RT 下 `local_trylock_t` 与 `local_lock_t` 是同一类型,`acquired` 字段不复存在,改由 `rt_mutex_owner(&this_cpu_ptr(__lock)->lock) == current` 判断是否持有(`:313`)。

### 2.3 `preempt_count` 位域

`include/linux/preempt.h:18-22` 的注释给出布局,`:57-67` 给出常量:

```text
 31      28 27      24 23      16 15       8 7        0
 +----------+----------+----------+----------+----------+
 | NMI 位   | HARDIRQ  | HARDIRQ  | SOFTIRQ  | PREEMPT  |
 | (1 或 4) |  count   | disable  |  count   |  count   |
 +----------+----------+----------+----------+----------+
   NMI_BITS     HARDIRQ_BITS  HARDIRQ_DISABLE_BITS  SOFTIRQ_BITS  PREEMPT_BITS
   = 1 (+3)     = 4           = 8                   = 8           = 8
```

| 位段 | 宏 | 含义 |
| ---- | -- | ---- |
| 0–7 | `PREEMPT_MASK` | `preempt_disable()` 嵌套深度,最大 256 |
| 8–15 | `SOFTIRQ_MASK` | `local_bh_disable()` 嵌套深度 |
| 16–23 | `HARDIRQ_DISABLE_MASK` | `local_irq_disable()` 嵌套深度(`HARDIRQ_DISABLE_BITS = 8`,`:59`) |
| 24–27 | `HARDIRQ_MASK` | 硬中断嵌套层数(`HARDIRQ_BITS = 4`) |
| 28 | `NMI_MASK` | NMI 标志;`CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS=y` 时扩展为 4 位,`PREEMPT_NEED_RESCHED` 移到独立字 |

x86 上 `preempt_count()` 就是读 per-CPU 的 `__preempt_count` 并屏蔽最高位(`arch/x86/include/asm/preempt.h:35`);最高位被反向编码为 `PREEMPT_NEED_RESCHED`,使 `preempt_enable()` 可以用"减 1 后是否为 0"一次判断同时表达"可以抢占"和"需要抢占"(`:29`、`:130`)。

### 2.4 `struct percpu_ref` 与 `struct percpu_ref_data`

`include/linux/percpu-refcount.h:105`:

```c
struct percpu_ref {
	/*
	 * The low bit of the pointer indicates whether the ref is in percpu
	 * mode; if set, then get/put will manipulate the atomic_t.
	 */
	unsigned long		percpu_count_ptr;

	struct percpu_ref_data  *data;
};
```

`include/linux/percpu-refcount.h:95`:

```c
struct percpu_ref_data {
	atomic_long_t		count;
	percpu_ref_func_t	*release;
	percpu_ref_func_t	*confirm_switch;
	bool			force_atomic:1;
	bool			allow_reinit:1;
	struct rcu_head		rcu;
	struct percpu_ref	*ref;
};
```

设计要点:**快路径只碰 `percpu_count_ptr`**。`percpu_ref` 常被内嵌进热结构体(如 `struct request_queue`),把 `count`、`release`、`rcu` 等冷字段挪到单独分配的 `data` 里,可以缩小嵌入方体积、减少缓存行占用。`data->force_atomic` 由 `PERCPU_REF_INIT_ATOMIC` 或 `percpu_ref_switch_to_atomic()` 置位,使 ref 在 kill/reinit 循环中"粘"在 atomic 模式;`allow_reinit` 决定 `percpu_ref_reinit()` 是否被允许。

### 2.5 标志位与 `PERCPU_COUNT_BIAS`

`include/linux/percpu-refcount.h:64-68`:

```c
enum {
	__PERCPU_REF_ATOMIC	= 1LU << 0,	/* operating in atomic mode */
	__PERCPU_REF_DEAD	= 1LU << 1,	/* (being) killed */
	__PERCPU_REF_ATOMIC_DEAD = __PERCPU_REF_ATOMIC | __PERCPU_REF_DEAD,

	__PERCPU_REF_FLAG_BITS	= 2,
};
```

```text
percpu_count_ptr
 63                           2  1  0
 +-----------------------------+--+--+
 | per-CPU 计数器地址(或计数值)   | D| A|
 +-----------------------------+--+--+
                                 |  |
          __PERCPU_REF_DEAD -----+  +----- __PERCPU_REF_ATOMIC
```

低 2 位之所以可用,是因为 `percpu_ref_init()` 以 `1 << __PERCPU_REF_FLAG_BITS`(4 字节)为最小对齐申请 per-CPU 计数器(`lib/percpu-refcount.c:66-72`),指针低两位恒为 0。`percpu_ref_exit()` 在释放 `data` 前会把最终计数值左移 2 位塞回 `percpu_count_ptr`(`:141-142`),让 `percpu_ref_is_zero()` 在 ref 已退出后仍可回答(`:410-427`)。

`PERCPU_COUNT_BIAS`(`lib/percpu-refcount.c:37`)定义为 `1UL << (BITS_PER_LONG - 1)`,即最高位:

```c
#define PERCPU_COUNT_BIAS	(1LU << (BITS_PER_LONG - 1))
```

它的作用是**给 atomic 计数器垫底**。per-CPU 模式下某个 CPU 的局部计数可以为负(本 CPU 上 put 多于 get),汇总时正负抵消。切换到 atomic 模式时,若先把 per-CPU 的和逐个加进去、再减 bias,中途可能"恰好经过 0"而误触发 `release`;正确做法是初始化时就把 bias 加进去(`start_count += PERCPU_COUNT_BIAS`,`:90`),汇总后一次性 `count - PERCPU_COUNT_BIAS`(`:195`)。

## 3. 核心流程

### 3.1 `local_lock` 在 RT/非 RT 下的展开

```mermaid
flowchart TD
    subgraph N["非 RT(CONFIG_PREEMPT_RT=n)"]
        N1["local_lock(&l)"] --> N2["preempt_disable() + lockdep 记录"]
        N3["local_lock_irq(&l)"] --> N4["local_irq_disable() + lockdep 记录"]
        N5["local_lock_irqsave(&l, flags)"] --> N6["local_irq_save(flags) + lockdep 记录"]
        N7["local_trylock(&tl)"] --> N8["preempt_disable(); 读 acquired 决定成败"]
    end
    subgraph R["RT(CONFIG_PREEMPT_RT=y)"]
        R1["local_lock(&l)"] --> R2["migrate_disable() + spin_lock(&l)"]
        R3["local_lock_irq / irqsave(&l)"] --> R2
        R4["local_trylock(&tl)"] --> R5{"in_nmi() 或 in_hardirq()?"}
        R5 -- 是 --> R6["直接失败(不可睡眠)"]
        R5 -- 否 --> R7["migrate_disable() + spin_trylock()"]
    end
```

对照表(非 RT 部分见 `Documentation/locking/locktypes.rst:167-174`):

| API | 非 RT | RT |
| --- | ----- | -- |
| `local_lock()` / `local_unlock()` | `preempt_disable()` / `preempt_enable()` | `migrate_disable()` + `spin_lock()` / `spin_unlock()` + `migrate_enable()` |
| `local_lock_irq()` / `local_unlock_irq()` | `local_irq_disable()` / `local_irq_enable()` | 同上,**不关中断** |
| `local_lock_irqsave()` / `local_unlock_irqrestore()` | `local_irq_save()` / `local_irq_restore()` | 同上,`flags = 0` 仅占位 |
| `local_trylock()` / `local_trylock_irqsave()` | `preempt_disable()` / `local_irq_save()` + 读 `acquired` | NMI/hardirq 下恒失败;否则 `spin_trylock()` |
| `local_lock_nested_bh()` / `local_unlock_nested_bh()` | 仅 lockdep 断言,不关抢占 | `spin_lock()` / `spin_unlock()` |

`local_lock_nested_bh()` 用于"只会在软中断上下文访问"的 per-CPU 数据:非 RT 下软中断上下文本身不可抢占,不需要任何实际动作,只靠 `lockdep_assert_in_softirq()` 把约束写进代码;RT 下软中断可抢占,它才变成真正的 `spin_lock()`(`include/linux/local_lock_internal.h:219`、`:279`)。

### 3.2 为什么 `local_trylock()` 能用于 NMI/hardirq(以及 RT 的限制)

非 RT 的 `local_trylock()` 本质是一个**纯 per-CPU 字节测试**(`include/linux/local_lock_internal.h:145-160`):

1. `preempt_disable()`——在 NMI/hardirq 里计数早已非零,这一步不会阻塞;
2. `READ_ONCE(__tl->acquired)`:若为 1,说明本 CPU 的外层上下文(被打断的那个)正持有此锁,当前 NMI/hardirq 处理程序**主动放弃**,`preempt_enable()` 后返回 `false`;
3. 否则 `WRITE_ONCE(__tl->acquired, 1)` 并记录 lockdep。

这正是 NMI 安全的关键:**它不等待、不自旋,只检测"外层是否已持有"并退让**。普通 `spin_lock()` 在 NMI 里若遇到外层持有的同一把锁会死等;`local_trylock()` 给 NMI 监控/采样类代码提供了一个"尽力而为"的安全入口。

RT 下 `spinlock_t` 是会睡眠的 `rt_mutex`,NMI/hardirq 不能睡,所以 `__local_trylock()` 显式检查 `in_nmi() | in_hardirq()` 并直接返回 0(`:290-303`)。`include/linux/local_lock.h:65-67` 的注释明确说明:由于锁约束,`local_trylock()` 在 PREEMPT_RT 的 NMI/HARDIRQ 上下文**总是**失败。调用方必须按"失败是常态"处理,不能依赖它一定拿到锁。

### 3.3 `preempt_disable()` / `preempt_enable()` 与上下文判定

`include/linux/preempt.h:239-261`:

```c
#define preempt_disable() \
do { \
	preempt_count_inc(); \
	barrier(); \
} while (0)

#ifdef CONFIG_PREEMPTION
#define preempt_enable() \
do { \
	barrier(); \
	if (unlikely(preempt_count_dec_and_test())) \
		__preempt_schedule(); \
} while (0)
```

- `barrier()` 阻止编译器把临界区内的访问挪到计数修改之外。
- `preempt_enable()` 只有在计数**减到 0** 且需要调度时才调用 `__preempt_schedule()`。这就是 local_lock 临界区"关抢占但不关中断"的全部代价——没有原子操作,只有一次 per-CPU 加减。
- `!CONFIG_PREEMPT_COUNT` 内核中二者退化为 `barrier()`(`:312`);`!CONFIG_PREEMPTION` 时 `preempt_enable()` 只减计数不调度(`:277`)。
- `PREEMPT_LOCK_OFFSET`(`:184-187`)在非 RT 下等于 `PREEMPT_DISABLE_OFFSET`,RT 下为 0——"Locks on RT do not disable preemption"。这是 `spin_lock_bh()` 等复合操作在 RT 上行为不同的根源。

上下文判定(`include/linux/preempt.h:154-169`、`:212`):

| 宏 | 定义 | 含义 |
| -- | ---- | ---- |
| `in_nmi()` | `nmi_count()` | 处于 NMI |
| `in_hardirq()` | `hardirq_count()` | 处于硬中断处理程序 |
| `in_serving_softirq()` | `softirq_count() & SOFTIRQ_OFFSET` | 正在执行软中断 |
| `in_task()` | `!(preempt_count() & (NMI_MASK \| HARDIRQ_MASK \| SOFTIRQ_OFFSET))` | 普通任务上下文 |
| `in_interrupt()` | `irq_count()` | NMI/硬中断/软中断**或 BH 被禁** |
| `in_atomic()` | `preempt_count() != 0` | 关抢占或关中断中(**不等价**于"不能睡眠"的完整判断) |

RT 下软中断计数存放在 `current->softirq_disable_cnt` 而非 `preempt_count`(`:139`),`in_task()`/`irq_count()` 相应调整,因为 RT 的软中断是可抢占的。

### 3.4 `percpu_ref` 状态机

```mermaid
stateDiagram-v2
    [*] --> Percpu: percpu_ref_init(flags=0)
    [*] --> Atomic: percpu_ref_init(PERCPU_REF_INIT_ATOMIC)
    [*] --> Dead: percpu_ref_init(PERCPU_REF_INIT_DEAD)
    Percpu --> Atomic: switch_to_atomic() 置 ATOMIC 并排队 RCU 汇总
    Atomic --> Atomic: 已在 atomic 模式, 直接回调 confirm_switch
    Percpu --> Dead: kill[_and_confirm]() 先置 DEAD 再切 atomic
    Atomic --> Dead: kill[_and_confirm]()
    Dead --> Percpu: reinit() → resurrect(), force_atomic=0
    Dead --> Atomic: resurrect(), force_atomic=1
    Atomic --> Percpu: switch_to_percpu()
    Dead --> [*]: percpu_ref_exit()
```

状态实际上是 `(ATOMIC, DEAD)` 两个位的组合,上图把它画成四个具名状态:

- **Percpu**:`get/put` 只做 `this_cpu_add/sub`,不检查 0。
- **Atomic**:`get/put` 走 `atomic_long_*`,`put` 归零时调用 `release`。
- **Dead**:ATOMIC|DEAD,`percpu_ref_tryget_live()` 恒失败;初始引用已在 kill 中丢弃,`release` 在计数归零时触发。
- **exited**:`percpu_count_ptr = ATOMIC_DEAD | (count << 2)`,`data == NULL`。

关键路径:

1. **init**(`lib/percpu-refcount.c:63`):申请 per-CPU 计数器与 `data`;默认模式把 `PERCPU_COUNT_BIAS + 1` 写入 `data->count`,`+1` 就是"初始引用";`INIT_ATOMIC` 只置 ATOMIC 位不加 bias,`INIT_DEAD` 再置 DEAD 位且计数为 0。
2. **kill**(`percpu_ref_kill_and_confirm`,`:383`):置 DEAD → `__percpu_ref_switch_mode()` → 若尚未 atomic 则 `__percpu_ref_switch_to_atomic()` → 丢弃初始引用。
3. **switch to atomic**(`:213`):置 ATOMIC,记录 `confirm_switch`,`percpu_ref_get()` 预留一个引用,`call_rcu_hurry()` 排队回调。
4. **汇总**(`percpu_ref_switch_to_atomic_rcu`,`:167`):宽限期后遍历所有 possible CPU 求和,`atomic_long_add(count - PERCPU_COUNT_BIAS)`,然后调用 `confirm_switch`,唤醒等待者,并 `percpu_ref_put()` 归还预留引用。
5. **reinit/resurrect**(`:441`、`:463`):清 DEAD,重新 `percpu_ref_get()` 恢复初始引用,再按 `force_atomic` 决定切回 percpu 还是留在 atomic。

### 3.5 快路径的内存序

`__ref_is_percpu()`(`include/linux/percpu-refcount.h:158-186`)是快路径上唯一的"模式判断":

```c
percpu_ptr = READ_ONCE(ref->percpu_count_ptr);
if (unlikely(percpu_ptr & __PERCPU_REF_ATOMIC_DEAD))
	return false;
*percpu_countp = (unsigned long __percpu *)percpu_ptr;
```

- **`READ_ONCE` 的必要性**:`percpu_count_ptr` 既被当指针用、又要测标志位。若编译器生成两次读取,标志位可能在两次之间被异步置上,导致"用被污染的值当指针"。`READ_ONCE` 强制单次读取。
- **与 `smp_store_release()` 配对**:`__percpu_ref_switch_to_percpu()` 先把所有 per-CPU 计数清零,再用 `smp_store_release()` 清掉 ATOMIC 位(`lib/percpu-refcount.c:258-262`)。读者侧 `READ_ONCE` 的依赖序保证:看到 ATOMIC 位被清零,就一定看到清零后的 per-CPU 计数。
- **同时测 ATOMIC|DEAD**:注释(`include/linux/percpu-refcount.h:176-181`)指出,如果只测 ATOMIC,与 `kill` 竞争时可能看到 DEAD 却没看到 ATOMIC;DEAD 蕴含 ATOMIC,所以一起测。
- **`rcu_read_lock()` 包裹**:`percpu_ref_get_many()`/`percpu_ref_put_many()` 都在 RCU 读侧临界区内(`:202`、`:331`)。原因有二:默认配置(`allow_reinit=false`)下 per-CPU 内存由 `percpu_ref_call_confirm_rcu()` 在 RCU 回调中经 `__percpu_ref_exit()` 释放(`:150-164`),读侧保证正在使用 per-CPU 指针的 get/put 不会与释放并发;同时 `rcu_read_lock()` 在非 RT 下就是 `preempt_disable()`,保证 `this_cpu_add()` 期间任务不被迁移到别的 CPU、操作错副本。

## 4. 关键代码走读

### 4.1 `include/linux/local_lock_internal.h:124(__local_lock)`:非 RT 版本

```c
#define __local_lock_acquire(lock)					\
	do {								\
		local_trylock_t *__tl;					\
		local_lock_t *__l;					\
									\
		__l = (local_lock_t *)(lock);				\
		__tl = (local_trylock_t *)__l;				\
		_Generic((lock),					\
			local_trylock_t *: ({				\
				lockdep_assert(__tl->acquired == 0);	\
				WRITE_ONCE(__tl->acquired, 1);		\
			}),						\
			local_lock_t *: (void)0);			\
		local_lock_acquire(__l);				\
	} while (0)

#define __local_lock(lock)					\
	do {							\
		preempt_disable();				\
		__local_lock_acquire(lock);			\
		__acquire(lock);				\
	} while (0)
```

- `local_lock(lock)` 在 `include/linux/local_lock.h:17` 先经 `__this_cpu_local_lock(lock)` 取到本 CPU 实例,再展开成上面这段。锁变量必须声明为 `DEFINE_PER_CPU(local_lock_t, name)`,用户拿到的 `lock` 是 `__percpu` 指针。
- **真正的"加锁"只是 `preempt_disable()`**。`__local_lock_acquire()` 只做 lockdep 记录与 trylock 状态维护;`__acquire(lock)` 是 sparse 标注。
- `_Generic` 在编译期区分两种锁:对 `local_lock_t *` 它展开为 `(void)0`,因此普通 `local_lock()` 连 `acquired` 的写都不会发生,零额外开销。
- 解锁对称:`__local_unlock()`(`:198`)先 `__local_lock_release()`(lockdep 释放、清 `acquired`),再 `preempt_enable()`。
- `__local_lock_irq()`(`:131`)/`__local_lock_irqsave()`(`:138`)与上式唯一区别是把 `preempt_disable()` 换成 `local_irq_disable()`/`local_irq_save(flags)`——关中断本身已经关了抢占,不必再单独 `preempt_disable()`。

### 4.2 `include/linux/local_lock_internal.h:254(__local_lock)`:RT 版本

```c
#define __local_lock(__lock)					\
	do {							\
		migrate_disable();				\
		spin_lock((__lock));				\
	} while (0)

#define __local_lock_irq(lock)			__local_lock(lock)

#define __local_lock_irqsave(lock, flags)			\
	do {							\
		typecheck(unsigned long, flags);		\
		flags = 0;					\
		__local_lock(lock);				\
	} while (0)

#define __local_unlock(__lock)					\
	do {							\
		spin_unlock((__lock));				\
		migrate_enable();				\
	} while (0)
```

- **持锁可睡眠、不可迁移**:`spin_lock()` 在 RT 是 `rt_mutex`,争用时睡眠;`migrate_disable()` 把任务钉在当前 CPU,保证 `this_cpu_ptr()` 取到的仍是同一份 per-CPU 数据。`migrate_disable()` 的实现(`include/linux/sched.h:2499` 的 `__migrate_disable`)只是递增 `current->migration_disabled` 并给 `rq->nr_pinned` 加一,**不关抢占**。
- **`_irq`/`_irqsave` 不关中断**:RT 把硬中断线程化了,临界区里不需要也没有理由关中断;`flags = 0` 仅为保持 API 签名一致,`__local_unlock_irqrestore()` 直接忽略它。
- 这带来一个与直觉相反的结论:`local_lock_irq()` + `raw_spin_lock()` 在 RT 上**不等价于** `raw_spin_lock_irq()`,因为前者没有真正关中断(`Documentation/locking/locktypes.rst:345-356`)。

### 4.3 `include/linux/percpu-refcount.h:198(percpu_ref_get_many)`:快路径

```c
static inline void percpu_ref_get_many(struct percpu_ref *ref, unsigned long nr)
{
	unsigned long __percpu *percpu_count;

	rcu_read_lock();

	if (__ref_is_percpu(ref, &percpu_count))
		this_cpu_add(*percpu_count, nr);
	else
		atomic_long_add(nr, &ref->data->count);

	rcu_read_unlock();
}
```

- 整个快路径只有:**一次 RCU 读侧加锁(非 RT 下一条 `preempt_count` 加法)+ 一次 `READ_ONCE` + 一次 `this_cpu_add`**。没有 `cmpxchg`、没有锁字、没有跨核流量。
- **不检查 0**:per-CPU 模式下 `put` 永远不触发 `release`,因为"归零"需要全局视角。这正是 `kill` 必须由对象所有者显式调用的原因——库无法替你判断何时该关闭。
- `percpu_ref_put_many()`(`:327`)结构相同,只是 atomic 分支多一句 `atomic_long_sub_and_test(nr, &ref->data->count)`,归零时调用 `ref->data->release(ref)`。
- `percpu_ref_tryget_many()`(`:235`)与 `percpu_ref_tryget_live_rcu()`(`:276`)用于"对象可能已死"的场景:atomic 分支改用 `atomic_long_add_unless(..., 0)` / `atomic_long_inc_not_zero()`,避免把计数从 0 拉回正数。`percpu_ref_tryget_live_rcu()` 额外检查 `__PERCPU_REF_DEAD`,并要求调用者已持 RCU 读锁(`WARN_ON_ONCE(!rcu_read_lock_held())`)。

### 4.4 `lib/percpu-refcount.c:213(__percpu_ref_switch_to_atomic)` 与 `:167(percpu_ref_switch_to_atomic_rcu)`

发起切换:

```c
static void __percpu_ref_switch_to_atomic(struct percpu_ref *ref,
					  percpu_ref_func_t *confirm_switch)
{
	if (ref->percpu_count_ptr & __PERCPU_REF_ATOMIC) {
		if (confirm_switch)
			confirm_switch(ref);
		return;
	}

	/* switching from percpu to atomic */
	ref->percpu_count_ptr |= __PERCPU_REF_ATOMIC;

	ref->data->confirm_switch = confirm_switch ?:
		percpu_ref_noop_confirm_switch;

	percpu_ref_get(ref);	/* put after confirmation */
	call_rcu_hurry(&ref->data->rcu,
		       percpu_ref_switch_to_atomic_rcu);
}
```

宽限期后汇总:

```c
static void percpu_ref_switch_to_atomic_rcu(struct rcu_head *rcu)
{
	struct percpu_ref_data *data = container_of(rcu,
			struct percpu_ref_data, rcu);
	struct percpu_ref *ref = data->ref;
	unsigned long __percpu *percpu_count = percpu_count_ptr(ref);
	static atomic_t underflows;
	unsigned long count = 0;
	int cpu;

	for_each_possible_cpu(cpu)
		count += *per_cpu_ptr(percpu_count, cpu);

	/* ... (12-line comment on ordering elided) ... */
	atomic_long_add((long)count - PERCPU_COUNT_BIAS, &data->count);

	if (WARN_ONCE(atomic_long_read(&data->count) <= 0, /* ... */))
		/* ... underflow diagnostics ... */;

	/* @ref is viewed as dead on all CPUs, send out switch confirmation */
	percpu_ref_call_confirm_rcu(rcu);
}
```

- **置 ATOMIC 位是发布点**:此后新来的 get/put 看到 ATOMIC 就走 atomic 分支,与仍在 per-CPU 分支中的旧读者互不干扰——加法可交换,谁先谁后不影响总和。
- **`call_rcu_hurry()`**(`kernel/rcu/tree.c:3233`)而非 `call_rcu()`:它会把 lazy 回调立即冲刷进主回调链,避免在轻载系统上被延迟数秒。切换是有同步语义的操作,延迟太久会让 `percpu_ref_switch_to_atomic_sync()` 的等待者卡住。
- **宽限期的意义**:所有在 ATOMIC 位置位之前进入 RCU 读侧临界区的 get/put 都已退出,此后再读 per-CPU 计数器不会漏掉任何修改。
- **`percpu_ref_get()` 预留引用**:回调里 `percpu_ref_call_confirm_rcu()` 结尾会 `percpu_ref_put(ref)`(`:164`),防止在 `confirm_switch` 回调执行前计数归零、`release` 抢跑。
- 求和使用 `for_each_possible_cpu` 而非 `for_each_online_cpu`:offline CPU 的 per-CPU 计数器仍然存在且可能非零,必须一并计入。

### 4.5 `lib/percpu-refcount.c:383(percpu_ref_kill_and_confirm)`

```c
void percpu_ref_kill_and_confirm(struct percpu_ref *ref,
				 percpu_ref_func_t *confirm_kill)
{
	unsigned long flags;

	spin_lock_irqsave(&percpu_ref_switch_lock, flags);

	WARN_ONCE(percpu_ref_is_dying(ref),
		  "%s called more than once on %ps!", __func__,
		  ref->data->release);

	ref->percpu_count_ptr |= __PERCPU_REF_DEAD;
	__percpu_ref_switch_mode(ref, confirm_kill);
	percpu_ref_put(ref);

	spin_unlock_irqrestore(&percpu_ref_switch_lock, flags);
}
```

逐步解读:

1. **全局 `percpu_ref_switch_lock`** 串行化所有模式切换(`:39`),`percpu_ref_switch_waitq` 让 `percpu_ref_switch_to_atomic_sync()` 等待完成。
2. **先置 DEAD**:`percpu_ref_tryget_live()` 从此失败,新的"活引用"不再发出。此时 ATOMIC 可能尚未置位,但 `__ref_is_percpu()` 把两位一起测,所以 get/put 已经走 atomic 分支。
3. **`__percpu_ref_switch_mode()`**(`:265`):先 `wait_event_lock_irq()` 等上一次切换完成(`confirm_switch == NULL`),再按 `force_atomic || percpu_ref_is_dying()` 决定方向——dying 时必然切 atomic。
4. **丢弃初始引用**:`percpu_ref_put()` 把 init 时的那一个引用还回去。如果此刻已没有其它使用者,`release` 会在这里被调用——因此 `release` 必须能从中断上下文(持自旋锁)调用,不能睡眠。
5. `percpu_ref_kill()` 是 `confirm_kill = NULL` 的快捷方式(`include/linux/percpu-refcount.h:147`)。

时序图:

```mermaid
sequenceDiagram
    participant U as 使用者(kill_ioctx 等)
    participant S as percpu_ref_switch_lock
    participant R as RCU(call_rcu_hurry)
    participant C as percpu_ref_call_confirm_rcu
    U->>S: spin_lock_irqsave
    U->>U: percpu_count_ptr |= __PERCPU_REF_DEAD
    U->>U: __percpu_ref_switch_mode → 置 ATOMIC
    U->>U: percpu_ref_get(ref)(预留)
    U->>R: call_rcu_hurry(switch_to_atomic_rcu)
    U->>U: percpu_ref_put(ref)(丢弃初始引用)
    U->>S: spin_unlock_irqrestore
    Note over R: 宽限期后
    R->>R: 汇总所有 CPU 的 per-CPU 计数,count - BIAS
    R->>C: confirm_switch(ref)
    C->>C: wake_up_all(&percpu_ref_switch_waitq)
    C->>C: percpu_ref_put(ref) → 可能触发 release()
```

### 4.6 `lib/percpu-refcount.c:463(percpu_ref_resurrect)`

```c
void percpu_ref_resurrect(struct percpu_ref *ref)
{
	unsigned long __percpu *percpu_count;
	unsigned long flags;

	spin_lock_irqsave(&percpu_ref_switch_lock, flags);

	WARN_ON_ONCE(!percpu_ref_is_dying(ref));
	WARN_ON_ONCE(__ref_is_percpu(ref, &percpu_count));

	ref->percpu_count_ptr &= ~__PERCPU_REF_DEAD;
	percpu_ref_get(ref);
	__percpu_ref_switch_mode(ref, NULL);

	spin_unlock_irqrestore(&percpu_ref_switch_lock, flags);
}
```

- 复活是 kill 的逆操作:清 DEAD、重新放回初始引用、按 `force_atomic` 决定是否切回 per-CPU 模式。
- `percpu_ref_reinit()`(`:441`)只是加了一句 `WARN_ON_ONCE(!percpu_ref_is_zero(ref))` 再调 `percpu_ref_resurrect()`——要求调用者确认计数已归零。
- 前置条件 `WARN_ON_ONCE(__ref_is_percpu(...))`:死亡状态的 ref 一定处于 atomic 模式,否则说明状态被破坏。
- 典型用法是块层的 freeze/unfreeze 循环:`__blk_freeze_queue_start()` 调 `percpu_ref_kill()`,`__blk_mq_unfreeze_queue()` 调 `percpu_ref_resurrect()`,队列对象本身在 freeze 期间始终存活。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_PREEMPT_RT` | 完全可抢占内核 | `local_lock_t` 变为 `spinlock_t`(`include/linux/local_lock_internal.h:241`);`PREEMPT_LOCK_OFFSET = 0`(`include/linux/preempt.h:187`);软中断计数移入 `current->softirq_disable_cnt`(`:139`) |
| `CONFIG_PREEMPT_RT_NEEDS_BH_LOCK` | RT 上强制软中断同步 | `__local_bh_disable_ip()` 改用 `local_lock(&softirq_ctrl.lock)` 而非 `migrate_disable()`(`kernel/softirq.c:191-194`);定义于 `kernel/Kconfig.preempt:109` |
| `CONFIG_DEBUG_LOCK_ALLOC` | 为每把锁分配 lockdep map | `local_lock_t` 增加 `dep_map`/`owner`(`include/linux/local_lock_internal.h:15-18`);`local_lock_acquire()` 做实际检查(`:44`) |
| `CONFIG_PREEMPT_COUNT` | 启用 `preempt_count` | `preempt_disable()` 真正计数(`include/linux/preempt.h:237`);否则退化为 `barrier()`(`:312`) |
| `CONFIG_PREEMPTION` | 允许内核抢占 | `preempt_enable()` 减到 0 时调 `__preempt_schedule()`(`:255-261`);否则只减计数(`:277`) |
| `CONFIG_PREEMPT_DYNAMIC` | 启动参数选择抢占模型 | `preempt_model_*()` 改为运行期函数(`:499-505`);`preempt_model_rt()` 不受影响(`:528`) |
| `CONFIG_DEBUG_PREEMPT` | 抢占计数下溢/`smp_processor_id()` 误用检查 | `preempt_count_add/sub()` 变成带检查的外部函数(`:220-224`) |
| `CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` | 64 位上把 NEED_RESCHED 移出 `preempt_count` | `NMI_BITS` 变为 4(`:61`);`PREEMPT_NEED_RESCHED` 改用独立字(`arch/x86/include/asm/preempt.h:15`) |
| `CONFIG_SMP` | 多核支持 | `migrate_disable()` 有实际意义;UP 下 `__migrate_disable()` 为空(`include/linux/sched.h:2519`),RT 的 local_lock 只剩 spinlock |
| `CONFIG_RCU_LAZY` | 延迟 RCU 回调 | `call_rcu_hurry()` 有真实实现(`include/linux/rcupdate.h:130`);否则它是 `call_rcu()` 的别名(`:132`) |

> 说明:内核中没有 `CONFIG_PERCPU_REF` 选项,`percpu-refcount.o` 固定编入(`lib/Makefile:59`);也没有 `CONFIG_LOCAL_LOCK`,local_lock 随 `CONFIG_PREEMPT_RT` 自动切换形态。

## 6. 与其他模块的交互

- **per-CPU 分配器**(`mm/percpu.c`):`percpu_ref_init()` 通过 `__alloc_percpu_gfp()`(`include/linux/percpu.h:140`)申请 4 字节对齐的 per-CPU 计数器,最终进入 `pcpu_alloc_noprof()`(`mm/percpu.c:1736`);`__percpu_ref_exit()` 用 `free_percpu()`(`:2241`)归还。per-CPU 指针的 `per_cpu_ptr()`/`this_cpu_ptr()` 展开见 [../memory/43-mm-percpu.md](../memory/43-mm-percpu.md)。
- **调度器**:`migrate_disable()`/`migrate_enable()`(`kernel/sched/core.c:2502`、`:2508`)修改 `current->migration_disabled` 与 `rq->nr_pinned`,调度器在 `migrate_disable_switch()`(`:2473`)中据此拒绝迁移;`preempt_disable()` 则直接抬升 `preempt_count`,让 `preempt_schedule()` 不生效。两者一个挡迁移、一个挡抢占,RT 的 local_lock 两个都要。
- **RCU**:`percpu_ref` 的模式切换完全建立在 RCU 宽限期之上——`call_rcu_hurry()` 保证所有旧的 RCU 读侧临界区结束后才汇总;`get/put` 的 `rcu_read_lock()` 在非 RT 下退化为 `preempt_disable()`,与 [20-rcu.md](./20-rcu.md) 讨论的"RCU 读侧即关抢占"一脉相承。
- **软中断**:`kernel/softirq.c:143-150` 的 `struct softirq_ctrl` 内嵌 `local_lock_t lock`,在 `CONFIG_PREEMPT_RT_NEEDS_BH_LOCK` 下由 `__local_bh_disable_ip()`(`:179`)加锁、`__local_bh_enable()`(`:239`)解锁,用显式的 per-CPU 锁取代 RT 上"软中断隐式串行"的假设。
- **块层**:`blk_alloc_queue()`(`block/blk-core.c:436`)以 `PERCPU_REF_INIT_ATOMIC` 初始化 `q->q_usage_counter`(`:490`),`blk_register_queue()`(`block/blk-sysfs.c:950`)再 `percpu_ref_switch_to_percpu()`(`:1013`)——未注册的队列保持 atomic,关闭更快。`blk_try_enter_queue()`(`block/blk.h:66`)用 `percpu_ref_tryget_live_rcu()` 进入队列,`blk_queue_exit()`(`block/blk-core.c:412`)配对 `percpu_ref_put()`;freeze 走 `__blk_freeze_queue_start()` → `percpu_ref_kill()`(`block/blk-mq.c:171`),unfreeze 走 `percpu_ref_resurrect()`(`:221`)。
- **AIO**:`ioctx_alloc()`(`fs/aio.c:797`)为 `kioctx` 建两个 percpu_ref:`users`(`:846`)和 `reqs`(`:849`);`lookup_ioctx()`(`:1139`)在 RCU 保护下 `percpu_ref_tryget_live(&ctx->users)`(`:1159`);`kill_ioctx()`(`:912`)调 `percpu_ref_kill(&ctx->users)`(`:944`);`users` 归零后 `free_ioctx_users()` 再 kill `reqs`(`:727`),形成两级优雅关闭。这正是 `include/linux/percpu-refcount.h:26-46` 注释里推荐的用法。
- **SLUB**:`struct slub_percpu_sheaves` 内嵌 `local_trylock_t lock`(`mm/slub.c:449`),`sheaf_try_flush_main()`(`:2961`)用 `local_trylock()` 在拿不到锁时直接放弃,把回收机会让给其它上下文——这是 `local_trylock_t` 的典型用法。

## 7. 参考资料

### 官方文档

- `Documentation/locking/locktypes.rst` —— 锁分类;`local_lock` 一节(含 "local_lock and PREEMPT_RT"、"local_lock on RT")
- `Documentation/locking/preempt-locking.rst` —— 可抢占内核下的 per-CPU 数据与 `preempt_disable()` 规则
- `Documentation/core-api/local_ops.rst` —— `local_t`/`this_cpu_*` 操作的语义与内存序注意事项
- `Documentation/locking/percpu-rw-semaphore.rst` —— 另一种 per-CPU 同步原语:`percpu_rw_semaphore`
- `Documentation/locking/rt-mutex-design.rst` —— RT 下 `spinlock_t` 的实现基础

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:spinlock/mutex/lockdep 与 PREEMPT_RT 差异
- [20-rcu.md](./20-rcu.md) —— RCU:读侧临界区与宽限期(`percpu_ref` 切换的依赖)
- [../memory/43-mm-percpu.md](../memory/43-mm-percpu.md) —— per-CPU 分配器:chunk/unit 与 `per_cpu_ptr()`
