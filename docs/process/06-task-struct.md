# 06 task_struct 结构体

> **对应源码**:`include/linux/sched.h`、`kernel/fork.c`、`kernel/exit.c`、`kernel/sched/core.c`、`fs/exec.c`、`arch/x86/include/asm/processor.h`、`arch/x86/include/asm/current.h`、`include/linux/compiler_types.h`
> **内核版本**:v7.3.9

## 1. 概述

`struct task_struct` 是内核里最核心、也最大的结构体之一:定义从 `include/linux/sched.h:835` 一直到 `:1693`,约 860 行、300 多个字段(其中相当一部分在 `#ifdef` 里)。它描述一个**执行流** —— 进程和线程在内核眼里没有区别,都是 `task_struct`。

这个结构体几乎被所有子系统写入,所以理解它不能靠"背字段",而要抓住三条线索:

1. **布局是精心安排的** —— 开头几个字段的位置不能动,中间一大段可以被随机化,结尾必须是 `thread`;
2. **每个字段都有归属的锁** —— 注释里到处是 "Protected by X"、"Must be updated with Y held";
3. **字段的生命周期不同** —— 有的在 `fork` 时写一次,有的每次调度都改,有的只在 `exit` 时写。

本文按**功能分区**梳理,而不是按声明顺序逐条罗列。

## 2. 关键数据结构

### 2.1 整体布局

```text
偏移 0  ┌─────────────────────────────────────────────┐
        │ struct thread_info  (仅 CONFIG_THREAD_INFO_IN_TASK)│  ← 必须是第一个成员
        ├─────────────────────────────────────────────┤
        │ __state / saved_state                       │  ← 调度关键区
        ├─────────────────────────────────────────────┤
        │ randomized_struct_fields_start              │  ← ─── 可随机化区开始 ───
        │ stack / usage / flags / ptrace              │
        │ on_cpu / on_rq / is_blocked                 │
        │ prio / static_prio / normal_prio / rt_priority│
        │ se / rt / dl / scx / sched_class            │
        │ cpus_ptr / cpus_mask                        │
        │ mm / active_mm                              │
        │ pid / tgid / real_parent / parent / children│
        │ real_cred / cred / comm[16]                 │
        │ signal / sighand / files / fs / nsproxy     │
        │ ... 300 多个字段 ...                          │
        ├─────────────────────────────────────────────┤
        │ struct thread_struct thread                 │  ← 必须是最后一个
        │ randomized_struct_fields_end                │  ← ─── 可随机化区结束 ───
        └─────────────────────────────────────────────┘
        } __attribute__((aligned(64)));
```

三条硬性布局规则:

| 规则 | 出处 | 原因 |
| ---- | ---- | ---- |
| `thread_info` 必须是第一个成员 | `include/linux/sched.h:836-842` | `current_thread_info()` 靠掩码算偏移,不是靠字段访问 |
| 新字段必须加在 `randomized_struct_fields_end` **之前** | `include/linux/sched.h:1688-1691` | 否则不参与随机化,削弱 `RANDSTRUCT` 的防护效果 |
| 整个结构体 `aligned(64)` | `include/linux/sched.h:1693` | 与缓存行对齐,减少 false sharing |

### 2.2 `randomized_struct_fields_*` 的作用

`include/linux/compiler_types.h:470-478`:

```c
#ifdef RANDSTRUCT
# define randomized_struct_fields_start	struct {
# define randomized_struct_fields_end	} __randomize_layout;
#else
# define randomized_struct_fields_start
# define randomized_struct_fields_end
#endif
```

开启 `CONFIG_RANDSTRUCT_FULL` 或 `CONFIG_RANDSTRUCT_PERFORMANCE` 时,`randstruct` 插件会把 `start` 和 `end` 之间的字段**重新排列**,让攻击者无法通过固定偏移猜测敏感字段的位置(经典的内核利用手法之一)。

而 `__state`、`saved_state` 和 `thread_info` 在 `start` **之前**,布局固定 —— 因为它们太热了,随机化会伤性能。

### 2.3 与 `task_struct` 配套的几个结构

| 结构 | 关系 | 定义位置 |
| ---- | ---- | -------- |
| `struct thread_info` | 内嵌(配置相关),存 `flags`、`syscall_work`、`status` | `include/linux/thread_info.h` |
| `struct thread_struct` | **最后一个成员**,存 CPU 寄存器状态 | `arch/x86/include/asm/processor.h:466` |
| `struct sched_entity` | `se`,fair 类的调度实体 | `include/linux/sched.h:572` |
| `struct sched_rt_entity` / `sched_dl_entity` | `rt` / `dl`,RT 与 DL 类的实体 | `include/linux/sched.h` |
| `struct signal_struct` | `signal`,线程组共享 | `include/linux/sched/signal.h` |
| `struct sighand_struct` | `sighand`,信号处理函数表 | `include/linux/sched/signal.h` |
| `struct mm_struct` | `mm` / `active_mm` | `include/linux/mm_types.h` |
| `struct fs_struct` / `files_struct` | `fs` / `files` | `include/linux/fs_struct.h`、`include/linux/fdtable.h` |
| `struct nsproxy` | `nsproxy`,namespace 集合 | `include/linux/nsproxy.h` |
| `struct cred` | `real_cred` / `cred`,凭据 | `include/linux/cred.h` |
| `struct pid` | `thread_pid`,PID 的内核表示 | `include/linux/pid.h` |

## 3. 核心流程

### 3.1 字段的生命周期

```mermaid
flowchart LR
    A["alloc_task_struct_node()"] --> B["dup_task_struct()"]
    B --> C["copy_process()"]
    C --> D["wake_up_new_task()"]
    D --> E["运行 / 睡眠 / 唤醒<br/>__state 反复变化"]
    E --> F["do_exit()"]
    F --> G["release_task()"]
    G --> H["free_task_struct()"]
```

| 阶段 | 谁写 | 写了哪些字段 |
| ---- | ---- | ------------ |
| 分配 | `alloc_task_struct_node()`(`kernel/fork.c:186`) | 从 `task_struct_cachep` slab 拿内存 |
| 复制 | `dup_task_struct()`(`kernel/fork.c:900`) | `*dst = *src`,再 `memset` 掉 `thread` 之外的动态部分 |
| 初始化 | `copy_process()`(`kernel/fork.c:2015`) | 几乎所有字段:pid、parent、cred、mm、files…… |
| 调度注册 | `sched_fork()`(`kernel/sched/core.c:4840`) | `__state = TASK_NEW`、`sched_class`、`se` 初始化 |
| 上线 | `wake_up_new_task()`(`kernel/sched/core.c:4978`) | `__state = TASK_RUNNING`、`on_rq = 1` |
| 运行 | `__schedule()` | `on_cpu`、`nvcsw`/`nivcsw`、`se.vruntime` |
| 退出 | `do_exit()`(`kernel/exit.c:906`) | `exit_state = EXIT_ZOMBIE`、`exit_code`、`mm = NULL` |
| 销毁 | `release_task()` → `free_task_struct()` | 归还 slab |

### 3.2 `current` 是怎么拿到的

`include/asm-generic/current.h:8`:

```c
#define get_current() (current_thread_info()->task)
#define current get_current()
```

但 x86 不走这条路,而是用 per-CPU 变量(`arch/x86/include/asm/current.h:15-26`):

```c
DECLARE_PER_CPU_CACHE_HOT(struct task_struct *, current_task);

static __always_inline struct task_struct *get_current(void)
{
	if (IS_ENABLED(CONFIG_USE_X86_SEG_SUPPORT))
		return this_cpu_read_const(const_current_task);

	return this_cpu_read_stable(current_task);
}
```

- **`DECLARE_PER_CPU_CACHE_HOT`** 表示这个变量经常被访问,把它和其他热变量放在一起,提高缓存命中;
- **`this_cpu_read_stable()`** 保证读到的是本 CPU 的那份,且不会被编译器重排;
- **`CONFIG_USE_X86_SEG_SUPPORT`** 下用 `%gs` 段直接寻址,连 per-CPU 基址都不用算。

### 3.3 `task_struct` 从哪来、到哪去

`kernel/fork.c:851`:

```c
	task_struct_cachep = kmem_cache_create_usercopy("task_struct",
			arch_task_struct_size, align,
			SLAB_PANIC|SLAB_ACCOUNT,
			useroffset, usersize, NULL);
```

三个细节:

- **`SLAB_ACCOUNT`** —— 每个任务的 `task_struct` 都计入 memcg,超限会被拒绝;
- **`arch_task_struct_size`** —— 架构可以比 `sizeof(struct task_struct)` 更大(比如 UMA 要塞下 FPU 状态),默认等于 `sizeof`;
- **`useroffset`/`usersize`** —— **usercopy 白名单只覆盖 `thread_struct`**(`task_struct_whitelist()`,`kernel/fork.c:824`)。也就是说,除 `thread` 之外,任何 `copy_to_user(&tsk->xxx, ...)` 都会被 hardening 拦下来。

`align` 的取值是(`kernel/fork.c:839-846`):

```c
	int align = max3(L1_CACHE_BYTES, ARCH_MIN_TASKALIGN,
			 __alignof__(struct task_struct));
```

`ARCH_MIN_TASKALIGN` 在各架构不同:mips 是 16、powerpc 是 16、s390 是 8、loongarch 是 32。

## 4. 关键代码走读

下面按功能分区走读,只挑对理解内核最有价值的字段。

### 4.1 调度关键区:`__state` 与三个 `prio`

`include/linux/sched.h:843-845`、`:886-889`:

```c
	unsigned int			__state;

	/* saved state for "spinlock sleepers" */
	unsigned int			saved_state;
	/* ... */
	int				prio;
	int				static_prio;
	int				normal_prio;
	unsigned int			rt_priority;
```

| 字段 | 谁改 | 含义 |
| ---- | ---- | ---- |
| `__state` | `set_current_state()` / `try_to_wake_up()` | `TASK_RUNNING`、`TASK_INTERRUPTIBLE` 等,`volatile` 语义 |
| `saved_state` | `current_save_and_set_rtlock_wait_state()`(`include/linux/sched.h:296`) | 仅 `PREEMPT_RT`:在 RT 的 spinlock 上睡眠时保存的"真实状态",由 `pi_lock` 与 `try_to_wake_up()` 串行化 |
| `static_prio` | `nice` 值,`NICE_TO_PRIO()` 算出 | 静态优先级,用户可以设 |
| `normal_prio` | `normal_prio()` | 基于 `static_prio` 和策略算出,不含 PI 提升 |
| `prio` | 调度器/PI | **实际生效的优先级**,可能被优先级继承临时抬高 |
| `rt_priority` | `sched_setscheduler()` | 1–99,RT 任务专用 |

**`prio` 可能高于 `normal_prio`** —— 这就是优先级继承(PI)。持有关键 rtmutex 的任务会继承等待者的优先级,避免优先级反转。

### 4.2 `on_cpu` / `on_rq` / `is_blocked`:三个布尔位

```c
	u8				on_cpu;
	u8				on_rq;
	u8				is_blocked;
```

这三个字段是调度器与唤醒路径之间所有内存屏障的根源:

- **`on_rq`** —— 是否在 runqueue 上(或正在被 enqueue/dequeue);
- **`on_cpu`** —— 是否正在某个 CPU 上执行;
- **`is_blocked`** —— 是否在等某个锁(用于 proxy execution)。

`try_to_wake_up()` 里的读取顺序是硬约束:`__state` → `on_rq` → `on_cpu`,顺序颠倒就会观察到"不在队列上却正在运行"的不可能状态。详见 [05-sched.md](./05-sched.md) §4.6。

### 4.3 `se` / `rt` / `dl` / `scx` / `sched_class`

```c
	struct sched_entity		se;
	struct sched_rt_entity		rt;
	struct sched_dl_entity		dl;
	struct sched_dl_entity		*dl_server;
#ifdef CONFIG_SCHED_CLASS_EXT
	struct sched_ext_entity		scx;
#endif
	const struct sched_class	*sched_class;
```

**四个实体同时存在**,不是"选一个"。因为任务可以在运行时通过 `sched_setscheduler()` 换策略,换的时候要迁移队列。`sched_class` 是当前生效的那个,由 `sched_fork()` 和 `__sched_setscheduler()` 维护。

`dl_server` 是给 `SCHED_DEADLINE` 的 "server" 用的(fair 任务可以借 DL server 的带宽运行),不是任务本身的实体。

### 4.4 进程树:`pid` / `tgid` / `real_parent` / `parent`

```c
	pid_t				pid;
	pid_t				tgid;
	/* ... */
	struct task_struct __rcu	*real_parent;
	struct task_struct __rcu	*parent;
	struct list_head		children;
	struct list_head		sibling;
	struct task_struct		*group_leader;
```

四个容易混的概念:

| 字段 | 含义 | 什么时候不同 |
| ---- | ---- | ------------ |
| `pid` | 内核视角的线程 ID | 线程的 `pid` 各不相同 |
| `tgid` | 线程组 ID,即用户看到的"进程 PID" | 同组所有线程相同 |
| `real_parent` | **生物学父进程** | 子进程被 `PTRACE_ATTACH` 后仍指向生父 |
| `parent` | **收 SIGCHLD 的那个** | 被 ptrace 后指向 tracer |

`getppid()` 返回的是 `real_parent->tgid`,而 `wait()` 认的是 `parent`。`CONFIG_PID_NS` 开启时 `pid`/`tgid` 存的是全局 ID,用户看到的是 `pid_vnr()` 转换后的命名空间内 ID。

### 4.5 `comm[16]`:为什么是 16 字节

```c
	char				comm[TASK_COMM_LEN];
```

`TASK_COMM_LEN = 16`(`include/linux/sched.h:325`)。这 16 字节的读写有专门的宏(`include/linux/sched.h:2036-2060`):

```c
extern void __set_task_comm(struct task_struct *tsk, const char *from, bool exec);
#define set_task_comm(tsk, from) ({			\
	BUILD_BUG_ON(sizeof(from) != TASK_COMM_LEN);	\
	__set_task_comm(tsk, from, false);		\
})

#define get_task_comm(buf, tsk) ({			\
	BUILD_BUG_ON(sizeof(buf) < TASK_COMM_LEN);	\
	strscpy_pad(buf, (tsk)->comm);			\
	buf;						\
})
```

注释解释了为什么不用 `task_lock()`:

> User space can randomly change their names anyway, so locking for readers doesn't make sense. For writers, locking is probably necessary, as a race condition could lead to long-term mixed results.
> The strscpy_pad() in __set_task_comm() can ensure that the task comm is always NUL-terminated and zero-padded. Therefore the race condition between reader and writer is not an issue.

也就是说:**靠 `strscpy_pad()` 保证"要么读到旧值、要么读到新值,不会读到半截"**,读者无锁。

`comm` 由 `begin_new_exec()` 在 execve 时设置(`fs/exec.c:1296`),所以 `ps` 看到的名字就是可执行文件名(可用 `prctl(PR_SET_NAME)` 改)。

### 4.6 `cred` / `real_cred`:两套凭据

```c
	/* Tracer's credentials at attach: */
	const struct cred __rcu		*ptracer_cred;

	/* Objective and real subjective task credentials (COW): */
	const struct cred __rcu		*real_cred;

	/* Effective (overridable) subjective task credentials (COW): */
	const struct cred __rcu		*cred;
```

- **`real_cred`** —— 客观凭据("我真的是谁"),用于审计、`getuid()` 之类;
- **`cred`** —— 生效凭据("我现在被当作谁"),用于权限检查。

两者通常相同,`setresuid()` 之类会先改 `cred`,`commit_creds()` 时再同步。**COW** 意味着 fork 时只加引用计数,`copy_creds()` 里有优化:如果 `CLONE_THREAD`,直接共享同一份。

`ptracer_cred` 是 ptrace 挂上时 tracer 的凭据快照,防止 tracer 后续提权后还能控制 tracee。

### 4.7 `mm` / `active_mm`:两个 mm 指针

```c
	struct mm_struct		*mm;
	struct mm_struct		*active_mm;
```

| 字段 | 含义 | 何时不同 |
| ---- | ---- | -------- |
| `mm` | 任务自己的地址空间 | **内核线程永远是 NULL** |
| `active_mm` | 当前 CPU 上"激活"的 mm | 内核线程借用上一个用户进程的 mm |

内核线程没有 `mm`,但 CPU 的页表不能是空的(懒 TLB 模式),所以 `active_mm` 借用。这就是 `context_switch()` 里那段 `kernel -> kernel / user -> kernel / kernel -> user / user -> user` 四种组合的由来,详见 [05-sched.md](./05-sched.md) §4.3。

### 4.8 `nvcsw` / `nivcsw`:上下文切换计数

```c
	/* Context switch counts: */
	unsigned long			nvcsw;
	unsigned long			nivcsw;
```

- `nvcsw` —— **自愿**切换,`schedule()` 主动睡眠;
- `nivcsw` —— **非自愿**,被抢占。

它们就是 `/proc/<pid>/status` 里这两行的来源(`fs/proc/array.c:400-401`):

```c
	seq_put_decimal_ull(m, "voluntary_ctxt_switches:\t", p->nvcsw);
	seq_put_decimal_ull(m, "\nnonvoluntary_ctxt_switches:\t", p->nivcsw);
```

`__schedule()` 里根据 `prev` 是否主动睡眠来选择递增哪一个(`kernel/sched/core.c:7203` 与 `:7228`):

```c
	switch_count = &prev->nivcsw;
	/* ... */
	} else if (!preempt && prev_state) {
		try_to_block_task(rq, prev, &prev_state, ...);
		switch_count = &prev->nvcsw;
	}
```

### 4.9 `thread`:CPU 相关状态的落脚点

```c
	/* CPU-specific state of this task: */
	struct thread_struct		thread;
```

`arch/x86/include/asm/processor.h:466`:

```c
struct thread_struct {
	/* Cached TLS descriptors: */
	struct desc_struct	tls_array[GDT_ENTRY_TLS_ENTRIES];
	unsigned long		sp;
	unsigned short		es;
	unsigned short		ds;
	unsigned short		fsindex;
	unsigned short		gsindex;
	unsigned long		fsbase;
	unsigned long		gsbase;
	/* Save middle states of ptrace breakpoints */
	struct perf_event	*ptrace_bps[HBP_NUM];
	unsigned long           virtual_dr6;
	unsigned long           ptrace_dr7;
	/* Fault info: */
	unsigned long		cr2;
	unsigned long		trap_nr;
	unsigned long		error_code;
	/* ... */
};
```

`thread` 存的是**切换时必须保存/恢复的寄存器**:栈指针、段寄存器、`fsbase`/`gsbase`、调试寄存器、FPUR 状态等。它在 `task_struct` 的最后,而且是 usercopy 白名单唯一覆盖的部分 —— 因为 ptrace 需要读写这些寄存器。

`arch_dup_task_struct()`(`arch/x86/kernel/process.c:105`)复制时只拷 `arch_task_struct_size` 字节并补零:

```c
int arch_dup_task_struct(struct task_struct *dst, struct task_struct *src)
{
	/* fpu_clone() will initialize the "dst_fpu" memory */
	memcpy_and_pad(dst, arch_task_struct_size, src, sizeof(*dst), 0);
	return 0;
}
```

### 4.10 锁的归属表

`task_struct` 的注释里散落着大量 "Protected by"。整理出来:

| 字段 | 保护锁 |
| ---- | ------ |
| `__state` | 无锁,靠 `set_current_state()` 的 `smp_store_mb()`;唤醒路径靠 `pi_lock` |
| `prio` / `sched_class` / `se` | `rq->lock`(或 `pi_lock` + `rq->lock`) |
| `cpus_ptr` / `cpus_mask` / `nr_cpus_allowed` | `pi_lock`,改动走 `set_cpus_allowed_ptr()` |
| `mm` / `active_mm` | `task->alloc_lock`(部分)、`mmap_lock` |
| `files` / `fs` | `task->alloc_lock`(fork/exit 时)、各自的 `files_lock`/`lock` |
| `real_parent` / `parent` / `children` / `sibling` | `tasklist_lock`(写)、RCU(读) |
| `cred` / `real_cred` | RCU(`rcu_dereference`) |
| `signal` / `sighand` | `sighand->siglock` |
| `blocked` / `pending` | `sighand->siglock` |
| `pi_waiters` / `pi_blocked_on` | `pi_lock` |
| `comm` | 无锁,靠 `strscpy_pad()` |
| `nvcsw` / `nivcsw` | `rq->lock` |
| `thread` | 任务自己(不运行时);ptrace 访问前需 `wait_task_inactive()` 保证目标不在运行 |

## 5. 配置与开关

| Kconfig | 作用 | 影响的字段 |
| ------- | ---- | --------- |
| `CONFIG_THREAD_INFO_IN_TASK` | `thread_info` 内嵌进 `task_struct` | 第一个成员是否存在 |
| `CONFIG_RANDSTRUCT_FULL` / `_PERFORMANCE` | 随机化字段布局 | `randomized_struct_fields_*` 之间的所有字段 |
| `CONFIG_SCHED_CLASS_EXT` | 启用 `SCHED_EXT` | `scx` 成员 |
| `CONFIG_SCHED_CORE` | SMT 核心调度 | `core_node`、`core_cookie`、`core_occupation` |
| `CONFIG_CGROUP_SCHED` | CPU cgroup | `sched_task_group`、`sched_throttle_work`、`throttled` |
| `CONFIG_UCLAMP_TASK` | utilization clamp | `uclamp_req[]`、`uclamp[]` |
| `CONFIG_PREEMPT_RCU` | 可抢占 RCU | `rcu_read_lock_nesting`、`rcu_read_unlock_special` 等 |
| `CONFIG_STACKPROTECTOR` | 栈保护 | `stack_canary` |
| `CONFIG_NUMA` / `CONFIG_NUMA_BALANCING` | NUMA 策略与自动均衡 | `mempolicy`、`numa_scan_period`、`numa_faults` 等 |
| `CONFIG_LOCKDEP` | 锁依赖检查 | `held_locks[48]`、`lockdep_depth`、`curr_chain_key` |
| `CONFIG_KASAN` / `KCSAN` / `KMSAN` | 各类 sanitizer | `kasan_depth`、`kcsan_ctx`、`kmsan_ctx` |
| `CONFIG_KCOV` | 覆盖率收集 | `kcov_mode`、`kcov_area`、`kcov_size` 等 |
| `CONFIG_FUNCTION_GRAPH_TRACER` | 函数返回追踪 | `ret_stack`、`curr_ret_stack`、`ftrace_timestamp` |
| `CONFIG_VMAP_STACK` | vmap 的内核栈 | `stack_vm_area` |
| `CONFIG_X86_MCE` | 机器检查异常 | `mce_vaddr`、`mce_addr`、`mce_kill_me` 等 |
| `CONFIG_LIVEPATCH` | 热补丁 | `patch_state` |

`PF_*` 标志(`flags` 字段)的定义在 `include/linux/sched.h:1798-1831`,常用的有:

| 标志 | 含义 |
| ---- | ---- |
| `PF_EXITING` | 正在退出,`do_exit()` 设置 |
| `PF_KTHREAD` | 内核线程 |
| `PF_IDLE` | idle 线程 |
| `PF_FORKNOEXEC` | fork 了但还没 exec |
| `PF_SUPERPRIV` | 用过超级用户权限 |
| `PF_MEMALLOC` | 正在分配内存以回收内存(递归保护) |
| `PF_NOFREEZE` | 不参与冻结 |
| `PF_NO_SETAFFINITY` | 用户态不能改 CPU 亲和性 |
| `PF_WQ_WORKER` / `PF_IO_WORKER` | workqueue / io_uring 的工作线程 |

## 6. 与其他模块的交互

- **调度器**:`sched_class`、四个 `sched_entity`、`prio` 系列、`on_rq`/`on_cpu` —— 见 [05-sched.md](./05-sched.md)。
- **进程生命周期**:fork 时如何初始化、exit 时如何清理 —— 见 [04-process.md](./04-process.md)。
- **内存管理**:`mm`/`active_mm` 指向 `mm_struct`,`memcg_nr_pages_over_high`、`memcg_in_oom` 等与 memcg 联动。
- **信号**:`signal`/`sighand`/`blocked`/`pending` 四个字段构成信号子系统的任务侧视图,见 [58-signal.md](./58-signal.md)。
- **VFS**:`fs`/`files` 两个指针,加上 `nameidata`、`comm`。
- **namespace**:`nsproxy` 指向 `nsproxy` 结构,包含 mnt/uts/ipc/pid/net/time/cgroup 八种 namespace;user ns 挂在 `cred->user_ns`,见 [59-namespace.md](./59-namespace.md)。
- **凭据与权限**:`real_cred`/`cred`/`ptracer_cred` 三个指针与 COW 规则,见 [61-cred.md](./61-cred.md)。
- **ptrace**:`ptrace`/`ptraced`/`ptrace_entry`/`exit_code`/`last_siginfo`,见 [60-ptrace.md](./60-ptrace.md)。
- **内核线程**:`PF_KTHREAD` 与 `worker_private`(指向 `struct kthread`),idle 任务也复用它,见 [62-kthread.md](./62-kthread.md)。
- **cgroup**:`cgroups`(`css_set`)与 `cg_list`,迁移时需要 `alloc_lock`。
- **NUMA**:`mempolicy` + `numa_*` 一大组字段支撑自动负载均衡。
- **调试设施**:lockdep、KASAN、KCSAN、KCOV、fgraph 都在这里挂了自己的状态。
- **架构层**:`thread` 是唯一允许直接 `copy_to_user` 的部分,ptrace 依赖它。

## 7. 参考资料

- `include/linux/sched.h` —— `task_struct` 定义(835-1693)、`PF_*`(1799-1830)、状态位(106-122)
- `Documentation/scheduler/sched-design-CFS.rst` —— 调度字段的语义
- `include/linux/compiler_types.h` —— `randomized_struct_fields_*` 的实现
- `security/Kconfig.hardening` —— `RANDSTRUCT` 三个选项
- 相关文档:
  - [04-process.md](./04-process.md) —— `task_struct` 的生命周期
  - [05-sched.md](./05-sched.md) —— 调度相关字段的使用
  - [58-signal.md](./58-signal.md)、[59-namespace.md](./59-namespace.md)、[60-ptrace.md](./60-ptrace.md)、[61-cred.md](./61-cred.md)、[62-kthread.md](./62-kthread.md) —— 各字段所属子系统
