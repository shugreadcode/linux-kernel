# 54 原子操作、引用计数与内存屏障

> **对应源码**:`include/linux/types.h`、`include/linux/atomic.h`、`include/linux/atomic/atomic-arch-fallback.h`、`include/linux/atomic/atomic-instrumented.h`、`include/linux/atomic/atomic-long.h`、`arch/x86/include/asm/atomic.h`、`arch/x86/include/asm/cmpxchg.h`、`include/asm-generic/barrier.h`、`arch/x86/include/asm/barrier.h`、`include/linux/refcount.h`、`lib/refcount.c`、`include/linux/percpu-refcount.h`、`lib/percpu-refcount.c`
> **内核版本**:v7.3.9

## 1. 概述

原子操作要解决的是**「读-改-写」(Read-Modify-Write,RMW)不可分割**的问题:`i++` 在 C 层面是一条语句,编译后却是 load、add、store 三条指令,两个 CPU 同时执行就会丢失一次更新;即使编译器把它编成一条 `add`,CPU 也可能把 load/store 乱序或缓存起来,让另一个 CPU 看不到。内核因此提供三类工具:**原子变量**(`atomic_t` 族)保证单个变量的 RMW 不可分割;**内存屏障**(`smp_mb()` 等)约束多个变量之间的可见顺序;**引用计数**(`refcount_t`/`percpu_ref`)把两者组合起来,专门管理对象生命周期。

内核统一提供**四种 ordering 变体**(`include/linux/atomic.h:13`):**完全有序**(无后缀)、**ACQUIRE**(`_acquire`)、**RELEASE**(`_release`)、**RELAXED**(`_relaxed`)。对同时含读和写的复合操作,ACQUIRE 只约束"读"部分、RELEASE 只约束"写"部分;失败的 `cmpxchg_acquire()` **不**提供任何顺序保证。这条规则是理解整套 API 的钥匙。

`refcount_t` 与 `atomic_t` 的差别不在"原子性",而在**饱和语义**(saturation):`atomic_dec_and_test()` 减到 0 以下会回绕成 `INT_MAX`,于是第 2^32 次 put 会"再次"释放对象,形成 use-after-free;`refcount_t` 一旦下溢/上溢就钉死在 `REFCOUNT_SATURATED`,后续操作全部拒绝并 `WARN`,把内存泄漏(可接受)换成 UAF(不可接受)。

## 2. 关键数据结构与生成机制

### 2.1 `atomic_t` / `atomic64_t` / `atomic_long_t`

`include/linux/types.h:188`:

```c
typedef struct {
	int __aligned(sizeof(int)) counter;
} atomic_t;

#define ATOMIC_INIT(i) { (i) }

#ifdef CONFIG_64BIT
typedef struct {
	s64 counter;
} atomic64_t;
#endif
```

- `__aligned(sizeof(int))` 阻止编译器把对 `counter` 的访问拆成更窄的字节/字操作,保证 RMW 的边界与 `int` 一致。
- `atomic64_t` 只在 `CONFIG_64BIT` 下存在;32 位平台若选中 `CONFIG_GENERIC_ATOMIC64`,则由 `include/asm-generic/atomic64.h` 声明、`lib/atomic64.c` 用 16 个 `arch_spinlock_t` 的哈希数组模拟出 64 位原子量(见 §5)。
- `atomic_long_t`(`include/linux/atomic/atomic-long.h:13`、`:18`)是"随 `long` 宽度变化"的别名:64 位下就是 `atomic64_t`,32 位下退化为 `atomic_t`。`struct mutex::owner`、`percpu_ref_data::count` 都用它,以便在 32 位平台上省一半空间。

同一文件中还有一个更"新"的引用计数类型 `rcuref_t`(`include/linux/types.h:200`),只有一个 `atomic_t refcnt` 字段,但 `RCUREF_INIT(i)` 把初值设成 `i - 1`——**整体偏移 1**,让 0 表示"已死",把"对象还活着吗"编码进同一个原子字。它供 `include/linux/rcuref.h` 的 `rcuref_get()`/`rcuref_put()` 使用,饱和值是 `RCUREF_SATURATED`(`include/linux/rcuref.h:14`,即 `0xA0000000U`)。

### 2.2 `__atomic_op_*`:用 relaxed 变体拼出有序变体

架构只需提供 `arch_*_relaxed()` 与/或完全有序版本,通用层负责"补屏障"。`include/linux/atomic.h:58`:

```c
#define __atomic_op_acquire(op, args...)				\
({									\
	typeof(op##_relaxed(args)) __ret  = op##_relaxed(args);		\
	__atomic_acquire_fence();					\
	__ret;								\
})

#define __atomic_op_release(op, args...)				\
({									\
	__atomic_release_fence();					\
	op##_relaxed(args);						\
})
```

`__atomic_op_fence()` 结构相同,只是前后各放一个 fence(`__atomic_pre_full_fence()` + `__atomic_post_full_fence()`)。四个 fence 宏默认取值(`include/linux/atomic.h:43`–`:55`):

| 宏 | 默认值 | 含义 |
| -- | ------ | ---- |
| `__atomic_acquire_fence` | `smp_mb__after_atomic()` | 在 RMW 之后补 ACQUIRE |
| `__atomic_release_fence` | `smp_mb__before_atomic()` | 在 RMW 之前补 RELEASE |
| `__atomic_pre_full_fence` | `smp_mb__before_atomic()` | 全序的前半 |
| `__atomic_post_full_fence` | `smp_mb__after_atomic()` | 全序的后半 |

架构可以覆盖它们(例如 RISC-V 与 powerpc 在各自的 `arch/*/include/asm/atomic.h` 里把 `__atomic_acquire_fence()`/`__atomic_release_fence()` 换成专用 barrier 指令),这就是"同一套 API、不同架构代价不同"的来源。

### 2.3 `atomic-arch-fallback.h` 与 `atomic-instrumented.h`(均在 `include/linux/atomic/` 下)

两个头文件都是**生成物**,不要手改:

- `include/linux/atomic/atomic-arch-fallback.h` 由 `scripts/atomic/gen-atomic-fallback.sh` 生成,模板在 `scripts/atomic/fallbacks/`(`acquire`、`release`、`fence`、`try_cmpxchg` …)。操作清单来自 `scripts/atomic/atomics.tbl`,例如 `add  vRF  i  v` 表示返回 `void`/`return`/`fetch` 三种形态、参数是 `int i, atomic_t *v`;生成器据此展开出 `raw_atomic_add()`、`raw_atomic_add_return()`、`raw_atomic_fetch_add()` 及各自的四个 ordering 变体。
- `include/linux/atomic/atomic-instrumented.h` 由 `scripts/atomic/gen-atomic-instrumented.sh` 生成,把 `raw_atomic_*` 包一层 KASAN/KCSAN 插桩,得到**对外**的 `atomic_*()`。同时它在文件末尾定义了指针版的 `xchg()`/`cmpxchg()`/`try_cmpxchg()` 宏(`include/linux/atomic/atomic-instrumented.h:4783`),这些宏在 `noinstr` 代码里必须换成 `raw_cmpxchg()`。

命名层次:`arch_atomic_*`(架构实现)→ `raw_atomic_*`(通用 fallback,可在 `noinstr` 中使用)→ `atomic_*`(带插桩,普通代码使用)。

### 2.4 x86 `arch_atomic_*` 与 `lock` 前缀

`arch/x86/include/asm/atomic.h` 里的实现分三类:

```c
/* 1. 纯读/写:非 RMW,靠 __READ_ONCE 阻止编译器拆分 */
static __always_inline int arch_atomic_read(const atomic_t *v)
{
	return __READ_ONCE((v)->counter);
}

/* 2. RMW 且不需要返回值:单条 lock 指令 */
static __always_inline void arch_atomic_add(int i, atomic_t *v)
{
	asm_inline volatile(LOCK_PREFIX "addl %1, %0"
		     : "+m" (v->counter)
		     : "ir" (i) : "memory");
}

/* 3. RMW 且需要返回值:用 xadd 拿旧值 */
static __always_inline int arch_atomic_add_return(int i, atomic_t *v)
{
	return i + xadd(&v->counter, i);
}
```

`LOCK_PREFIX` 定义在 `arch/x86/include/asm/alternative.h:24`:`CONFIG_SMP` 下是 `"lock "`,否则是空串——**单核内核根本不需要锁总线**,这也是"同一份代码在 UP 上更省"的机制来源。`"memory"` clobber 同时充当编译器屏障。

### 2.5 atomic 操作的 ordering 谱

```mermaid
flowchart LR
    R["RELAXED 无序<br/>atomic_add / atomic_inc<br/>atomic_fetch_add_relaxed"]
    H1["RELEASE 半序<br/>atomic_fetch_add_release<br/>= before_fence + relaxed"]
    H2["ACQUIRE 半序<br/>atomic_fetch_add_acquire<br/>= relaxed + after_fence"]
    F["FULLY ORDERED 全序<br/>atomic_fetch_add / atomic_add_return<br/>= before + relaxed + after"]
    R -->|"__atomic_release_fence"| H1
    R -->|"__atomic_acquire_fence"| H2
    H1 -->|"再加 after_fence"| F
    H2 -->|"再加 before_fence"| F
```

这张谱对 `atomic_t`/`atomic64_t`/`atomic_long_t` 都成立。x86 因为 TSO 内存模型 + `lock` 前缀,RMW 天然落在最右端,所以 `__atomic_*_fence` 在 x86 上全是空操作(见 §3.5)。

## 3. 核心流程

### 3.1 `atomic_add_return` / `atomic_fetch_add` / `cmpxchg` / `try_cmpxchg`

四个最常用的 RMW 在 x86 上的落点(`arch/x86/include/asm/atomic.h`):

| API | x86 实现 | 返回 | 指令 |
| --- | -------- | ---- | ---- |
| `arch_atomic_add_return(i, v)`:83 | `i + xadd(&v->counter, i)` | 新值 | `lock xadd` |
| `arch_atomic_fetch_add(i, v)`:91 | `xadd(&v->counter, i)` | 旧值 | `lock xadd` |
| `arch_atomic_cmpxchg(v, old, new)`:99 | `arch_cmpxchg(&v->counter, old, new)` | 旧值 | `lock cmpxchg` |
| `arch_atomic_try_cmpxchg(v, &old, new)`:105 | `arch_try_cmpxchg(&v->counter, old, new)` | `bool` 成功与否 | `lock cmpxchg` + 条件码 |

`atomic_dec_and_test()` 这类"减完判断"的操作不用 `xadd`,而是走 `GEN_UNARY_RMWcc`(`arch/x86/include/asm/rmwcc.h`):直接把 `lock decl` 的 ZF 条件输出成 `bool`(条件码约束 `"=@cc"`),省掉一次比较和寄存器往返。

`try_cmpxchg` 与 `cmpxchg` 的差别不只是返回值:`try_cmpxchg` **成功时把 `*old` 原地改写**,失败时 `*old` 被更新为当前值,循环重试时不必重新读内存。`__refcount_add_not_zero()`(`include/linux/refcount.h:174`)就是靠这个特性写的 `do { ... } while (!atomic_try_cmpxchg_relaxed(&r->refs, &old, old + i));` 循环。

### 3.2 `xchg` / `cmpxchg` 宏

`arch/x86/include/asm/cmpxchg.h` 提供两套底层设施:

```c
/* 按 sizeof(*ptr) 分派到 b/w/l/q 四种宽度;lock 参数决定是否加前缀 */
#define __xchg_op(ptr, arg, op, lock) { \
	__typeof__ (*(ptr)) __ret = (arg); \
	switch (sizeof(*(ptr))) { \
	case __X86_CASE_L: \
		asm_inline volatile (lock #op "l %0, %1" \
			      : "+r" (__ret), "+m" (*(ptr)) \
			      : : "memory", "cc"); \
		break; \
	/* __X86_CASE_B / W / Q 同理 */ \
	default: __ ## op ## _wrong_size(); \
	} __ret; }

/* xchg 不需要 lock 前缀:x86 的 xchg 本身隐含 lock */
#define arch_xchg(ptr, v)	__xchg_op((ptr), (v), xchg, "")
```

`arch_xchg` 之上还有一层注释说明原因(`arch/x86/include/asm/cmpxchg.h:72`):"`xchg` 在 SMP 上也不需要 `lock` 前缀,因为 `xchg` 本身总是隐含 lock"。而 `cmpxchg` 必须显式加:

```c
#define __cmpxchg(ptr, old, new, size)					\
	__raw_cmpxchg((ptr), (old), (new), (size), LOCK_PREFIX)

#define arch_cmpxchg(ptr, old, new)					\
	__cmpxchg(ptr, old, new, sizeof(*(ptr)))

#define xadd(ptr, inc)		__xadd((ptr), (inc), LOCK_PREFIX)
```

注意 `__cmpxchg_local()` / `__xchg_op(..., "")` 这类 `_local` 变体**不带** `lock`,只用于"该变量只被本 CPU 访问"的场景(如 per-CPU 计数),误用在共享数据上会静默丢失更新。

### 3.3 `READ_ONCE` / `WRITE_ONCE` 与编译器屏障

`include/asm-generic/rwonce.h:44`、`:53`:

```c
#define __READ_ONCE(x)	(*(const volatile __unqual_scalar_typeof(x) *)&(x))
#define READ_ONCE(x)							\
({									\
	__READ_ONCE(x);							\
})
#define __WRITE_ONCE(x, val)						\
do {									\
	*(volatile typeof(x) *)&(x) = (val);				\
} while (0)
```

两者是**弱化的 `barrier()`**:只阻止编译器对"这一个变量"做合并、重排、重复加载,不产生任何 CPU 指令。它们解决的是这类 bug:

```c
while (!flag)            /* 错误:编译器可能把 flag 缓存进寄存器 */
	cpu_relax();
while (!READ_ONCE(flag)) /* 正确:每次迭代都真的从内存读 */
	cpu_relax();
```

显式的编译器屏障是 `barrier()`(`include/linux/compiler.h:85`):

```c
#define barrier() __asm__ __volatile__("": : :"memory")
```

空汇编 + `"memory"` clobber 表示"我可能读写了我看得到的所有内存",编译器因此不能跨越它重排任何访存。注意 `Documentation/memory-barriers.txt` 指出:除地址依赖屏障外,**所有内存屏障都隐含编译器屏障**。

### 3.4 `smp_mb()` / `smp_rmb()` / `smp_wmb()` 与 acquire/release 原语

通用层(`include/asm-generic/barrier.h:99`–`:107`)只是给架构版本包一层 KCSAN 标注,未开启 KCSAN 时 `kcsan_*()` 为空,开销完全由 `__smp_*` 决定。x86 的定义在 `arch/x86/include/asm/barrier.h:53`–`:56`:

```c
/* include/asm-generic/barrier.h */
#define smp_mb()	do { kcsan_mb(); __smp_mb(); } while (0)

/* arch/x86/include/asm/barrier.h */
#define __smp_mb()	asm volatile("lock addl $0,-4(%%" _ASM_SP ")" ::: "memory", "cc")
#define __smp_rmb()	dma_rmb()	/* = barrier() */
#define __smp_wmb()	barrier()
```

- x86 是 TSO(Total Store Order)架构:store→store 与 load→load 不会被 CPU 重排,所以 `smp_rmb()`/`smp_wmb()` 退化成编译器屏障。
- `smp_mb()` 需要 `lock` 前缀的指令来清空 store buffer,`lock addl $0, -4(%rsp)` 是对栈顶做一次加 0 的假写——既触发 lock 语义,又不破坏任何寄存器/标志位。
- **`smp_mb()` 在 UP 内核里就是 `barrier()`**(`include/asm-generic/barrier.h:113`),因为单个 CPU 对自己总是自洽的;但设备 DMA 与虚拟化场景例外,分别要用 mandatory 屏障和 `virt_mb()`。

acquire/release 的一对原语(`include/asm-generic/barrier.h:172`、`:176`,x86 版本在 `arch/x86/include/asm/barrier.h:59`、`:66`):

```c
#define __smp_store_release(p, v)					\
do {									\
	compiletime_assert_atomic_type(*p);				\
	barrier();							\
	WRITE_ONCE(*p, v);						\
} while (0)

#define __smp_load_acquire(p)						\
({									\
	typeof(*p) ___p1 = READ_ONCE(*p);				\
	compiletime_assert_atomic_type(*p);				\
	barrier();							\
	___p1;								\
})
```

`compiletime_assert_atomic_type()` 在编译期拒绝非标量类型(结构体、数组),因为这类"半个屏障"的语义只对天然原子的对象成立。x86 上 `smp_store_release()`/`smp_load_acquire()` 就是 `barrier()` + 一次普通访问,而 ARM64 上会生成 `stlr`/`ldar` 指令。

### 3.5 `smp_mb__before_atomic()` / `smp_mb__after_atomic()` 与控制依赖

通用回退是完整屏障(`include/asm-generic/barrier.h`),x86 因为 RMW 本身已串行化而把两者都定义成空(`arch/x86/include/asm/barrier.h:75`):

```c
/* include/asm-generic/barrier.h */
#ifndef __smp_mb__before_atomic
#define __smp_mb__before_atomic()	__smp_mb()
#endif
#ifndef __smp_mb__after_atomic
#define __smp_mb__after_atomic()	__smp_mb()
#endif

/* arch/x86/include/asm/barrier.h —— Atomic operations are already serializing */
#define __smp_mb__before_atomic()	do { } while (0)
#define __smp_mb__after_atomic()	do { } while (0)
```

这正是 §2.2 里"架构可以覆盖 fence 宏"的实例:在 x86 上 `atomic_fetch_add_acquire()` 与 `atomic_fetch_add_relaxed()` 生成的指令完全一样。

**控制依赖**(control dependency)是比 `smp_rmb()` 更便宜的工具:`if (READ_ONCE(x)) WRITE_ONCE(y, 1);` 中,CPU 必须先知道 `x` 的值才能决定是否执行 store,这天然给出 load→store 顺序。但它**只覆盖 load→store**,不覆盖 load→load。补上这一半的是:

```c
#define smp_acquire__after_ctrl_dep()		smp_rmb()
```

(`include/asm-generic/barrier.h:232`)。`smp_cond_load_acquire()`(`:268`)就是"relaxed 自旋 + 这个屏障"的组合,`qspinlock` 的 `smp_cond_load_acquire(&lock->locked, !VAL)` 用它避免每次自旋都付全屏障代价。

### 3.6 内存模型:ACQUIRE/RELEASE 与屏障分类

`Documentation/memory-barriers.txt` 把屏障分成两个维度(mandatory vs SMP-conditional),合计**七种**基本屏障(`Documentation/memory-barriers.txt:1835`):

```text
TYPE                    MANDATORY       SMP CONDITIONAL
======================= =============== ===============
GENERAL                 mb()            smp_mb()
WRITE                   wmb()           smp_wmb()
READ                    rmb()           smp_rmb()
ADDRESS DEPENDENCY                      READ_ONCE()
```

mandatory 版本(`mb()`/`rmb()`/`wmb()`)**总是**生成指令,用于控制 MMIO/设备可见性,UP 内核也需要;SMP 版本在 UP 编译时退化为编译器屏障。规则是:**不要用 mandatory 屏障去管 SMP 语义**(白白增加开销),也不要用 SMP 屏障去管 MMIO(UP 上会被优化掉)。

ACQUIRE / RELEASE 的定义(`Documentation/memory-barriers.txt:474`、`:489`):

- **ACQUIRE**:之后的访存不会出现在它之前;之前的访存**可以**出现在它之后。ACQUIRE 之间不保证顺序。
- **RELEASE**:之前的访存不会出现在它之后;之后的访存**可以**出现在它之前。
- 一对 RELEASE → ACQUIRE(同一变量)构成"传递可见性":RELEASE 之前的所有写,对 ACQUIRE 之后的读者可见。它只约束一个方向,比 `smp_mb()` 便宜,这也是 qspinlock/mutex 只用 `try_cmpxchg_acquire()` 的原因。

屏障配对规则(`Documentation/memory-barriers.txt:939`):写屏障与读屏障/地址依赖/控制依赖配对;acquire 与 release 配对;general 与一切配对。**缺少配对几乎一定是 bug**。

```mermaid
sequenceDiagram
    participant C1 as CPU 1(生产者)
    participant M as 共享内存
    participant C2 as CPU 2(消费者)
    C1->>M: data = 1
    C1->>C1: smp_wmb()
    C1->>M: WRITE_ONCE(flag, 1)
    C2->>M: r1 = READ_ONCE(flag)
    C2->>C2: smp_rmb()
    C2->>M: r2 = data
    Note over C2: r1==1 ⇒ r2==1
```

### 3.7 单核与 SMP 的差异

| 项目 | `CONFIG_SMP=n` | `CONFIG_SMP=y` |
| --- | -------------- | -------------- |
| `LOCK_PREFIX` | `""` | `"lock "` |
| `smp_mb()` | `barrier()` | `lock addl $0,-4(%rsp)` |
| `smp_rmb()`/`smp_wmb()` | `barrier()` | `barrier()`(x86 TSO) |
| `smp_store_release()` | `barrier(); WRITE_ONCE()` | 同左(x86) |
| `smp_mb__before/after_atomic()` | `barrier()` | 空(x86) |

关键结论:**UP 内核里 SMP 屏障全部退化为编译器屏障**,因为单个 CPU 对自己的内存操作总是程序序可见。这不是"UP 不需要同步",而是"UP 上编译器是唯一的敌人"。反向的坑是虚拟化:guest 编译成 UP,但 host 是 SMP,此时要用 `virt_mb()` 而非 `smp_mb()`(`Documentation/memory-barriers.txt:2923`)。

### 3.8 `refcount_t`:饱和语义

`include/linux/refcount.h:115`:

```c
#define REFCOUNT_SATURATED	(INT_MIN / 2)	/* 0xc000_0000 */
```

区间示意:

```text
        0          1              INT_MAX       REFCOUNT_SATURATED      UINT_MAX
  ------ + ---------+----------------+----------------+----------------+
         ^           ^                ^                ^
         |           |                |                |
     下溢边界     正常计数        上溢边界         饱和锚点(不再移动)
                    \__________ 合法区间 __________/
                                      \_____ "坏值"区间(负数)_____/
```

`REFCOUNT_SATURATED` 取 `INT_MIN/2` 而不是 `INT_MIN`,是为了**与 0 和 INT_MAX 等距**,让"从饱和值走回 0"需要极多的并发误操作。头文件注释给出了定量估算:每个任务最多嵌套 `PID_MAX_LIMIT` 次引用,`0x40000000 / 0x400000 = 256`,攻击者要连续命中这个竞态 256 轮才能让饱和计数回到 0,实践中不可行。

三类操作的 ordering 契约(见 `include/linux/refcount.h` 文件头注释):

- **增量**:`refcount_inc()` 用 `atomic_fetch_add_relaxed()`,**不提供任何 ordering**。理由是:拿到对象引用的那条路径(锁的 acquire、RCU 的依赖加载)已经提供了必要的顺序。
- **减量**:`refcount_dec()`/`dec_and_test()` 用 `atomic_fetch_sub_release()`,保证"对象上的所有写都在释放之前完成";`dec_and_test()` 成功时再补 `smp_acquire__after_ctrl_dep()`,保证 `kfree()` 不会被提前。
- **`_acquire()` 变体**:`refcount_inc_not_zero_acquire()` 供 `SLAB_TYPESAFE_BY_RCU` 这类"内存可能已被复用"的场景使用。

### 3.9 `kref`:`refcount_t` 的薄封装

`struct kref` 只有一个 `refcount_t refcount` 字段(`include/linux/kref.h:19`),`KREF_INIT(n)` 展开为 `REFCOUNT_INIT(n)`。`kref_get()` → `refcount_inc()`,`kref_put()` → `refcount_dec_and_test()` + `release()` 回调:

```c
static inline int kref_put(struct kref *kref, void (*release)(struct kref *))
{
	if (refcount_dec_and_test(&kref->refcount)) {
		release(kref);
		return 1;
	}
	return 0;
}
```

`kref` 的价值在于**把"释放回调"和"计数"绑在一起**,并提供 `kref_put_mutex()`/`kref_put_lock()` 两个变体——它们内部用 `refcount_dec_and_mutex_lock()`/`refcount_dec_and_lock()`(见 §4.5),保证 `release()` 在持锁状态下执行,从而让"从查找表摘除"和"释放"互斥。

### 3.10 `percpu_ref`:per-CPU 模式与 atomic 模式

`percpu_ref` 解决的是"高频 get/put 在单一 `atomic_t` 上弹跳缓存行"的问题:

```c
struct percpu_ref {
	unsigned long		percpu_count_ptr;	/* 低 2 位是标志 */
	struct percpu_ref_data  *data;			/* 慢路径字段,不占快路径缓存行 */
};

struct percpu_ref_data {
	atomic_long_t		count;			/* atomic 模式下的全局计数 */
	percpu_ref_func_t	*release;		/* 归零时调用 */
	percpu_ref_func_t	*confirm_switch;	/* 模式切换完成时调用 */
	bool			force_atomic:1;
	bool			allow_reinit:1;
	struct rcu_head		rcu;
	struct percpu_ref	*ref;
};
```

低两位是 `__PERCPU_REF_ATOMIC`(bit 0,正在用 atomic 模式)与 `__PERCPU_REF_DEAD`(bit 1,已被 kill),定义在 `include/linux/percpu-refcount.h:63`。

两种模式的快路径(`include/linux/percpu-refcount.h:198`、`:327`):

```c
static inline void percpu_ref_get_many(struct percpu_ref *ref, unsigned long nr)
{
	unsigned long __percpu *percpu_count;

	rcu_read_lock();
	if (__ref_is_percpu(ref, &percpu_count))
		this_cpu_add(*percpu_count, nr);	/* 无原子指令 */
	else
		atomic_long_add(nr, &ref->data->count);
	rcu_read_unlock();
}

static inline void percpu_ref_put_many(struct percpu_ref *ref, unsigned long nr)
{
	/* percpu 模式只减不判 0 —— 判 0 的代价被推到模式切换时 */
	if (__ref_is_percpu(ref, &percpu_count))
		this_cpu_sub(*percpu_count, nr);
	else if (unlikely(atomic_long_sub_and_test(nr, &ref->data->count)))
		ref->data->release(ref);
}
```

`PERCPU_COUNT_BIAS`(`lib/percpu-refcount.c:37`)是理解 per-CPU 模式的关键:

```c
#define PERCPU_COUNT_BIAS	(1LU << (BITS_PER_LONG - 1))
```

`percpu_ref_init()` 在 per-CPU 模式下把全局计数初始化为 `PERCPU_COUNT_BIAS + 1`(`lib/percpu-refcount.c:90`、`:96`)。因为 per-CPU 模式的 `put()` **不检查是否到 0**,bias 保证全局计数在整个 per-CPU 阶段永远远离 0;真正判断"归零"要等切回 atomic 模式、把各 CPU 的计数加总并减掉 bias 之后。

```mermaid
stateDiagram-v2
    [*] --> percpu: percpu_ref_init<br/>count = BIAS + 1
    percpu --> switching: percpu_ref_kill()<br/>percpu_ref_switch_to_atomic()
    switching --> atomic: call_rcu 回调<br/>sum(percpu) - BIAS
    atomic --> percpu: percpu_ref_reinit()<br/>percpu_ref_resurrect()
    atomic --> dead: count 归零<br/>release()
    dead --> [*]
```

`percpu_ref_tryget_live()`(`include/linux/percpu-refcount.h:307`)是唯一带"存活检查"的取引用接口:

```c
static inline bool percpu_ref_tryget_live_rcu(struct percpu_ref *ref)
{
	unsigned long __percpu *percpu_count;
	bool ret = false;

	if (likely(__ref_is_percpu(ref, &percpu_count))) {
		this_cpu_inc(*percpu_count);      /* percpu 模式下无法判死,直接加 */
		ret = true;
	} else if (!(ref->percpu_count_ptr & __PERCPU_REF_DEAD)) {
		ret = atomic_long_inc_not_zero(&ref->data->count);
	}
	return ret;
}
```

注意 `__ref_is_percpu()`(`include/linux/percpu-refcount.h:158`)必须用 `READ_ONCE()` 读 `percpu_count_ptr`:这个字段会被 `__percpu_ref_switch_to_percpu()` 用 `smp_store_release()` 异步修改,编译器若拆成两次取值,就可能把已被改动的指针当成 per-CPU 指针使用。`READ_ONCE()` 的依赖序与那个 `smp_store_release()` 配对。

## 4. 关键代码走读

### 4.1 `arch/x86/include/asm/atomic.h:83(arch_atomic_add_return)`

```c
static __always_inline int arch_atomic_add_return(int i, atomic_t *v)
{
	return i + xadd(&v->counter, i);
}
#define arch_atomic_add_return arch_atomic_add_return

#define arch_atomic_sub_return(i, v) arch_atomic_add_return(-(i), v)

static __always_inline int arch_atomic_fetch_add(int i, atomic_t *v)
{
	return xadd(&v->counter, i);
}
```

- `xadd(&v->counter, i)` 展开为 `lock xadd %1, %0`,**原子地**把 `i` 加到 `counter` 并把旧值放进返回寄存器。
- `add_return` = `i + 旧值` = 新值;`fetch_add` 直接返回旧值。两者共用同一条指令,只是多一次寄存器加法。
- `sub_return` / `fetch_sub` 不生成新指令,而是取负后复用 `add`,这要求 `i` 不能是 `INT_MIN`(调用者负责)。
- 因为 `arch_atomic_add_return` 有定义,`raw_atomic_add_return()`(`include/linux/atomic/atomic-arch-fallback.h:561`)走第一个分支直接转发,`_acquire`/`_release` 变体也退化到同一个函数——x86 的 RMW 本身就是全序的。

### 4.2 `include/linux/atomic.h:58(__atomic_op_acquire)` 的展开

假设某架构只提供 `arch_atomic_fetch_add_relaxed()`,没有 `_acquire` 版本,那么 `atomic_fetch_add_acquire()` 会先在 `include/linux/atomic/atomic-instrumented.h` 里加一层 KASAN/KCSAN 插桩,再转到 `raw_atomic_fetch_add_acquire()`——后者由生成器按 `scripts/atomic/fallbacks/acquire` 模板展开:

```c
static __always_inline int
raw_atomic_fetch_add_acquire(int i, atomic_t *v)
{
#if defined(arch_atomic_fetch_add_acquire)
	return arch_atomic_fetch_add_acquire(i, v);
#elif defined(arch_atomic_fetch_add_relaxed)
	int ret = arch_atomic_fetch_add_relaxed(i, v);
	__atomic_acquire_fence();
	return ret;
#elif defined(arch_atomic_fetch_add)
	return arch_atomic_fetch_add(i, v);
#else
#error "Unable to define raw_atomic_fetch_add_acquire"
#endif
}
```

四个分支的优先级很有讲究:

1. 架构有原生 `_acquire` → 直接用(如 ARM64 的 `ldaddal`);
2. 架构只有 `_relaxed` → 补 `__atomic_acquire_fence()`(默认 `smp_mb__after_atomic()`);
3. 架构只有全序版本 → 直接用全序版本,**宁可更强也不能更弱**;
4. 都没有 → `#error`,这是编译期就拦住"架构漏实现"的手段。

### 4.3 `include/linux/refcount.h:387(__refcount_sub_and_test)`

```c
static inline __must_check
bool __refcount_sub_and_test(int i, refcount_t *r, int *oldp)
{
	int old = atomic_fetch_sub_release(i, &r->refs);

	if (oldp)
		*oldp = old;

	if (old > 0 && old == i) {
		smp_acquire__after_ctrl_dep();
		return true;
	}

	if (unlikely(old <= 0 || old - i < 0))
		refcount_warn_saturate(r, REFCOUNT_SUB_UAF);

	return false;
}
```

逐行读:

- `atomic_fetch_sub_release()`:`_release` 保证"释放之前的所有读写"先于这次减法可见——这是 `kfree()` 之前必要的顺序。
- `old > 0 && old == i`:只有"从 `i` 减到 0"才是合法的归零。`old <= 0` 意味着计数本来就是负数或 0(已经 free 过),不能当成归零。
- `smp_acquire__after_ctrl_dep()`:`if` 判断建立在 `old` 的加载之上,构成控制依赖;`smp_rmb()` 补上 load→load 那一半,使得后续的 `kfree()` 不会看到释放前的旧数据。
- `refcount_warn_saturate()`(`lib/refcount.c:13`)把计数钉在 `REFCOUNT_SATURATED` 并 `WARN_ONCE`。注意它用 `WARN_ONCE` 而非 `BUG_ON`:饱和后**故意泄漏**对象,让系统继续跑而不是崩溃。

`refcount_dec_and_test()` 就是 `__refcount_sub_and_test(1, r, NULL)`,而 `refcount_dec()`(`include/linux/refcount.h:474`)不判断归零、只做 `fetch_sub_release(1)` 并在 `old <= 1` 时警告"减到 0 导致泄漏"。

### 4.4 `lib/percpu-refcount.c:167(percpu_ref_switch_to_atomic_rcu)`

```c
static void percpu_ref_switch_to_atomic_rcu(struct rcu_head *rcu)
{
	struct percpu_ref_data *data = container_of(rcu,
			struct percpu_ref_data, rcu);
	struct percpu_ref *ref = data->ref;
	unsigned long __percpu *percpu_count = percpu_count_ptr(ref);
	unsigned long count = 0;
	int cpu;

	for_each_possible_cpu(cpu)
		count += *per_cpu_ptr(percpu_count, cpu);

	atomic_long_add((long)count - PERCPU_COUNT_BIAS, &data->count);

	if (WARN_ONCE(atomic_long_read(&data->count) <= 0,
		      "percpu ref (%ps) <= 0 (%ld) after switching to atomic",
		      data->release, atomic_long_read(&data->count)) && /* ... */)
		/* ... 记录 underflow ... */;

	/* @ref is viewed as dead on all CPUs, send out switch confirmation */
	percpu_ref_call_confirm_rcu(rcu);
}
```

为什么必须放在 RCU 回调里?因为 `percpu_ref_get/put` 都在 `rcu_read_lock()` 保护下访问 per-CPU 计数:

1. `__percpu_ref_switch_to_atomic()` 先置 `__PERCPU_REF_ATOMIC` 位(`lib/percpu-refcount.c:213`);
2. 但**已经进入** `rcu_read_lock()` 临界区的 CPU 仍可能走 per-CPU 分支;
3. `call_rcu_hurry()` 保证回调在**所有**既有 RCU 读侧临界区结束后才执行,此时不再有并发的 `this_cpu_add/sub`;
4. 于是求和是安全的,且减去 `PERCPU_COUNT_BIAS` 后得到真实引用数。

注释里强调"必须**先**求和**再**加到全局计数":如果边加边读,某个 CPU 上的 `put` 可能先把全局计数推到 0 并触发 `release()`,而其他 CPU 的计数还没算进来。bias 的作用正是让"全局计数"在加总完成前不可能到 0。

### 4.5 `lib/refcount.c:144(refcount_dec_and_lock)`

```c
bool refcount_dec_and_lock(refcount_t *r, spinlock_t *lock)
{
	if (refcount_dec_not_one(r))     /* 计数 > 1:无锁快路径 */
		return false;

	spin_lock(lock);                 /* 计数 == 1:先拿锁再判 0 */
	if (!refcount_dec_and_test(r)) {
		spin_unlock(lock);
		return false;
	}
	return true;
}
```

`refcount_dec_not_one()`(`lib/refcount.c:74`)是 `atomic_try_cmpxchg_release()` 循环:值不是 1 也不是 `REFCOUNT_SATURATED` 才减一并返回 true;否则**不动计数**。语义是"如果计数不是 1 就减一并返回 true;如果是 1 就**不减**,让调用者去拿锁"。这样:

- 计数 > 1:无锁快路径,直接减;
- 计数 == 1:拿到 `lock` 后再 `refcount_dec_and_test()`,此时不可能有并发 get(因为查找表已被锁保护),归零后调用者可以安全地"从表中摘除 + 释放";
- 计数已饱和:返回 false,调用者不会误以为"减掉了"。

这解决了经典竞态:`put()` 判断归零后、`kfree()` 之前,另一个 CPU 通过查找表拿到引用。`kref_put_lock()` 就是它的封装。

## 5. 配置与开关

| Kconfig | 位置 | 作用与影响 |
| ------- | ---- | ---------- |
| `CONFIG_SMP` | `arch/x86/Kconfig:440` | 决定 `LOCK_PREFIX` 是 `"lock "` 还是 `""`;`smp_mb()` 是真指令还是 `barrier()` |
| `CONFIG_64BIT` | `arch/x86/Kconfig:3` | 决定 `atomic64_t` 是否存在、`atomic_long_t` 映射到 `atomic64_t` 还是 `atomic_t` |
| `CONFIG_GENERIC_ATOMIC64` | `lib/Kconfig:439` | **存在**。无原生 64 位原子操作的平台(32 位 ARM/xtensa/sh/sparc/parisc/riscv32)选中它,`atomic64_t` 由 `include/asm-generic/atomic64.h` 声明、`lib/atomic64.c` 用哈希 spinlock 数组模拟 |
| `CONFIG_REFCOUNT_FULL` | — | **已移除**。全树 `rg` 无任何匹配;`refcount_t` 的饱和检查现在是**无条件**的(早期内核用它切换"廉价但危险"与"昂贵但安全"两套实现) |
| `CONFIG_DEBUG_ATOMIC_SLEEP` | `lib/Kconfig.debug:1615` | 在原子上下文(持自旋锁、RCU 读侧、关抢占、中断)调用可能睡眠的函数时告警;`depends on DEBUG_KERNEL`、`select PREEMPT_COUNT` |
| `CONFIG_PREEMPT_RT` | `kernel/Kconfig.preempt:92` | `spinlock_t`/`mutex` 换成 `rt_mutex` 底座;`local_lock` 也变成可睡眠锁。原子操作本身不变,但"持锁期间不能睡眠"的假设改变,`refcount_dec_and_lock()` 的使用场景需要重新评估 |
| `CONFIG_KCSAN` | — | 为 `smp_mb()` 等加 `kcsan_mb()` 标注,让 KCSAN 知道这里是同步点 |
| `CONFIG_KASAN` | — | `instrument_atomic_read/write()` 生效,`atomic_*()` 会检查越界;`noinstr` 代码必须用 `raw_atomic_*()` |

运行期:

- `refcount_warn_saturate()` 的 `WARN_ONCE` 是唯一的运行期自检手段,触发后可在 `dmesg` 里看到 `refcount_t: underflow; use-after-free`。
- `percpu_ref_switch_to_atomic_rcu()` 里的 `WARN_ONCE(... "<= 0 after switching to atomic")` 用来捕获"bias 被提前消耗"的错误用法。

## 6. 与其他模块的交互

- **锁**:`queued_spin_lock()` 用 `atomic_try_cmpxchg_acquire()` 发布 `locked` 位;`mutex` 用 `atomic_long_try_cmpxchg_acquire()` 抢占 `owner`;`refcount_dec_and_lock()` 把"归零判断"与"拿锁"组合成原语。见 [19-lock.md](./19-lock.md)。
- **RCU**:`percpu_ref` 的模式切换完全依赖 `call_rcu_hurry()` 等待读侧临界区排空;`rcuref_t` 把"存活"编码进引用字;`refcount_inc_not_zero_acquire()` 专为 `SLAB_TYPESAFE_BY_RCU` 的"内存复用"场景设计。见 [20-rcu.md](./20-rcu.md)。
- **页标志与位操作**:`include/linux/bitops.h` 的 `bitop()` 宏(`:42`)在 `nr` 与被指向的字长值都是编译期常量时退化为纯 C 的 `const_*` 版本,否则调用 `arch___set_bit()` 等;x86 的 `arch_set_bit()`(`arch/x86/include/asm/bitops.h:52`)对常量位用 `lock orb`,对变量位用 `lock bts`。位锁用一对 `_lock`/`_unlock` 变体:`test_and_set_bit_lock()` 只保证 acquire 语义,`clear_bit_unlock()` 提供 release 语义(`include/asm-generic/bitops/lock.h`)。
- **SLUB**:`SLAB_TYPESAFE_BY_RCU`(`include/linux/slab.h:168`)的 slab 释放走 `call_rcu(&slab->rcu_head, rcu_free_slab)`(`mm/slub.c:3565`)而不是直接回收,因此对象内存在宽限期内可能被复用——这正是需要 `refcount_inc_not_zero_acquire()` 的原因。见 [13-mm-slub.md](../memory/13-mm-slub.md)。
- **GUP / 页引用**:`folio_get()`(`include/linux/mm.h:2168`)→ `folio_ref_inc()` → `page_ref_inc()`(`include/linux/page_ref.h:169`),底层就是 `atomic_inc(&page->_refcount)`;注意页引用计数用的是 `atomic_t` 而非 `refcount_t`,由 `VM_WARN_ON_FOLIO(folio_ref_count(folio) <= 0)` 做断言。见 [48-mm-gup.md](../memory/48-mm-gup.md)。
- **per-CPU 分配器**:`this_cpu_add()` 依赖 per-CPU 区的基地址(x86 上是 `gs` 基址),`__ref_is_percpu()` 每次都重新读 `percpu_count_ptr`,因此模式切换后快路径会自动走对分支。见 [43-mm-percpu.md](../memory/43-mm-percpu.md)。

## 7. 参考资料

### 官方文档

- `Documentation/memory-barriers.txt` —— 内存屏障的权威文档:ACQUIRE/RELEASE 定义、七种屏障、配对规则、CPU 缓存效应
- `Documentation/atomic_t.txt` —— atomic API 的语义契约:non-RMW 无序、RMW 有返回值则全序、`smp_mb__{before,after}_atomic()` 的用法
- `Documentation/locking/locktypes.rst` —— 锁分类与 PREEMPT_RT 下的语义变化
- `Documentation/locking/percpu-rw-semaphore.rst` —— 用 RCU 优化读路径的另一个例子,与 `percpu_ref` 的思路对照

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:qspinlock 如何用 `try_cmpxchg_acquire()` 发布锁
- [20-rcu.md](./20-rcu.md) —— RCU:`call_rcu()` 为什么能保证 `percpu_ref` 切换时没有并发读者
- [21-workqueue.md](./21-workqueue.md) —— 工作队列:`work_struct->data` 的位域操作与 `set_bit()` 族
- [13-mm-slub.md](../memory/13-mm-slub.md) —— SLUB:`SLAB_TYPESAFE_BY_RCU` 与引用计数的配合
- [48-mm-gup.md](../memory/48-mm-gup.md) —— GUP:`folio_get()` 与页引用计数
- [43-mm-percpu.md](../memory/43-mm-percpu.md) —— percpu 分配器:`this_cpu_add()` 的寻址基础
- [57-membarrier.md](./57-membarrier.md) —— membarrier:用 IPI 把屏障广播到其它线程
