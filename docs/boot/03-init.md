# 03 内核初始化:start_kernel 到用户空间

> **对应源码**:`init/main.c`、`init/do_mounts.c`、`init/initramfs.c`、`init/init_task.c`、`kernel/fork.c`、`kernel/kthread.c`、`kernel/smp.c`、`kernel/sched/idle.c`、`fs/exec.c`、`fs/binfmt_elf.c`、`fs/fs_struct.c`、`arch/x86/kernel/process.c`、`arch/x86/kernel/process_64.c`、`arch/x86/entry/entry_64.S`
> **内核版本**:v7.3.9

## 1. 概述

`start_kernel()` 是与体系结构无关的内核入口 —— 各架构的汇编/C 引导代码做完页表、MMU、IDT 的初始化后,都会调用它。从这一刻起,到屏幕上出现 login 提示符,中间要经过三个阶段:

1. **`start_kernel()`**(`init/main.c:1000`)—— 在**单 CPU、中断关闭**的环境里把内存管理、调度器、中断、时钟、VFS、cgroup 等子系统逐个拉起来;
2. **`rest_init()`**(`init/main.c:694`)—— 创建 1 号进程 `init` 和 2 号进程 `kthreadd`,把 CPU 交给调度器;
3. **`kernel_init()`**(`init/main.c:1567`)—— 在 1 号进程的上下文里跑完全部 initcall、挂上根文件系统,最后用 `kernel_execve()` 把自己变成用户态的 `/sbin/init`。

理解这条链路的关键,是分清"哪个阶段在哪个进程上下文里跑":

| 进程 | PID | 由谁创建 | 跑什么 |
| ---- | --- | -------- | ------ |
| `swapper`/idle | 0 | 静态定义(`init/init_task.c:105`) | `start_kernel()`、`rest_init()`,最后进入 `cpu_startup_entry()` 永久空闲 |
| `init` | 1 | `rest_init()` 用 `kernel_clone()` 创建 | `kernel_init()` → `kernel_init_freeable()` → `execve("/sbin/init")` |
| `kthreadd` | 2 | `rest_init()` 用 `kernel_thread()` 创建 | `kernel/kthread.c:787(kthreadd)`,之后所有内核线程的父进程 |

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `init_task` | 0 号进程的 `task_struct`,静态初始化,是所有进程的祖先 | `init/init_task.c:105` |
| `system_state` | 系统所处阶段:`SYSTEM_BOOTING` → `SYSTEM_SCHEDULING` → `SYSTEM_FREEING_INITMEM` → `SYSTEM_RUNNING` | `include/linux/kernel.h:182-184` |
| `struct kernel_clone_args` | 创建进程的参数封装(`flags`/`fn`/`fn_arg`/`stack`/`tls`) | `include/linux/sched/task.h` |
| `initcall_levels[]` | 8 个 initcall 等级的起止地址表 | `init/main.c:1395` |
| `initcall_level_names[]` | 与上面一一对应的名字,用于 `initcall_debug` 输出 | `init/main.c:1408` |
| `kthreadd_done` | `init` 等待 `kthreadd` 就绪的 completion | `init/main.c:692` |
| `argv_init` / `envp_init` | 传给 init 的 argv/envp,默认 `{"init", NULL}` / `{"HOME=/", "TERM=linux", NULL}` | `init/main.c:198-199` |
| `execute_command` | `init=` 指定的程序 | `init/main.c:167` |
| `ramdisk_execute_command` | `rdinit=` 指定的程序,默认 `/init` | `init/main.c:168` |
| `struct linux_binprm` | execve 的上下文,携带文件、cred、argv/envp、栈布局 | `include/linux/binfmts.h` |
| `pt_regs` | 用户态寄存器现场,`start_thread()` 就是往里填 | `arch/x86/include/asm/ptrace.h` |

## 3. 核心流程

### 3.1 三个阶段与两次"换进程"

```mermaid
flowchart TD
    A["start_kernel()<br/>init/main.c:1000<br/>上下文: 0 号进程, 中断关闭"] --> B["setup_arch() 等子系统初始化"]
    B --> C["local_irq_enable()<br/>init/main.c:1131"]
    C --> D["rest_init()<br/>init/main.c:694"]
    D --> E["kernel_clone() 创建 init<br/>PID 1"]
    D --> F["kernel_thread(kthreadd)<br/>PID 2"]
    E --> G["complete(kthreadd_done)"]
    F --> G
    G --> H["schedule_preempt_disabled()<br/>0 号进程让出 CPU"]
    H --> I["cpu_startup_entry(CPUHP_ONLINE)<br/>0 号进程永久空闲"]
    E --> J["kernel_init()<br/>init/main.c:1567"]
    J --> K["kernel_init_freeable()<br/>init/main.c:1659"]
    K --> L["do_initcalls() 8 个等级"]
    L --> M["wait_for_initramfs()<br/>populate rootfs"]
    M --> N["prepare_namespace()<br/>挂载真正的根"]
    N --> O["free_initmem() + mark_readonly()"]
    O --> P["run_init_process()<br/>init/main.c:1485"]
    P --> Q["kernel_execve() → 用户态 init"]
```

**第一次换进程**:0 号进程创建出 1、2 号后,自己调用 `schedule_preempt_disabled()` 永久让出 CPU,进入 idle 循环。

**第二次换进程**:1 号进程本来是**内核线程**,通过 `kernel_execve()` 变成用户态进程 —— 这是内核态到用户态唯一的一次"变身"。

### 3.2 `system_state` 的推进

```c
enum system_state {
	SYSTEM_BOOTING,          /* start_kernel() 期间 */
	SYSTEM_SCHEDULING,       /* rest_init() 里 complete 之前 */
	SYSTEM_FREEING_INITMEM,  /* kernel_init() 里 free_initmem 之前 */
	SYSTEM_RUNNING,          /* 释放完 initmem 之后 */
};
```

三个赋值点分别在 `init/main.c:735`、`init/main.c:1582`、`init/main.c:1596`。这个状态会影响很多东西,比如 `kmalloc` 的 `GFP_KERNEL` 是否允许睡眠、RCU 是否可用。

### 3.3 initcall 的八个等级

`init/main.c:1395-1417`(两张表分别在 1395-1405 与 1408-1417) 定义了两张表:

```c
static initcall_entry_t *initcall_levels[] __initdata = {
	__initcall0_start, __initcall1_start, __initcall2_start,
	__initcall3_start, __initcall4_start, __initcall5_start,
	__initcall6_start, __initcall7_start, __initcall_end,
};

static const char *initcall_level_names[] __initdata = {
	"pure", "core", "postcore", "arch", "subsys", "fs", "device", "late",
};
```

对应 `include/linux/init.h:293-311` 里的八个宏:`pure_initcall`、`core_initcall`、`postcore_initcall`、`arch_initcall`、`subsys_initcall`、`fs_initcall`、`device_initcall`(`__initcall` 的别名)、`late_initcall`。每个等级还有一个 `_sync` 变体,保证同等级内的顺序。

另有三个特殊等级不在这张表里:

- **`rootfs_initcall`**(`include/linux/init.h:305`)—— 在 `fs` 与 `device` 之间,`populate_rootfs()` 就用它注册(`init/initramfs.c:808`);
- **`early`** —— `__initcall_start`~`__initcall0_start` 这一段,由 `do_pre_smp_initcalls()` 单独跑(`init/main.c:1476`);
- **`__initcall_start`** —— 链接脚本里的起点符号,本身不是等级。

**`do_initcalls()` 每个等级开始前都会重新 `parse_args()` 一次命令行**(`init/main.c:1450-1455`),这是为了支持 `initcall_debug` 之类的按阶段生效的参数。

### 3.4 从 initramfs 到根文件系统

两条路径,由 `rdinit=` 是否存在决定(`init/main.c:1699-1706`):

- **有 `/init`(initramfs 内)**:直接 `execve("/init")`,由它自己挂载真正的根并 `switch_root`;
- **没有 `/init`**:调用 `prepare_namespace()`(`init/do_mounts.c:457`)挂载 `root=` 指定的设备,然后 `init_pivot_root()` 切换过去。

## 4. 关键代码走读

### 4.1 `start_kernel()`:单 CPU 世界的最后准备

`init/main.c:1000`

```c
asmlinkage __visible __init __no_sanitize_address __noreturn __no_stack_protector
void start_kernel(void)
{
	char *command_line;
	char *after_dashes;

	set_task_stack_end_magic(&init_task);
	smp_setup_processor_id();
	debug_objects_early_init();
	init_vmlinux_build_id();

	cgroup_init_early();

	local_irq_disable();
	early_boot_irqs_disabled = true;

	boot_cpu_init();
	page_address_init();
	pr_notice("%s", linux_banner);
	setup_arch(&command_line);
	mm_core_init_early();
	/* ... */
```

几个关键节点:

- **`local_irq_disable()`**(`init/main.c:1012`)之后到 `local_irq_enable()`(`init/main.c:1131`)之间,中断一直是关的。这段时间里所有"可能睡眠"的操作都不能做;
- **`setup_arch()`**(`init/main.c:1022`)是唯一的架构相关入口,把命令行、内存图、initrd 位置都准备好;
- **`sched_init()`**(`init/main.c:1075`)必须在第一个中断之前完成,否则定时器中断进来会找不到调度器;
- **`local_irq_enable()`**(`init/main.c:1131`)之后才允许 `console_init()`、`lockdep_init()` 这些需要中断的初始化;
- 最后 `rest_init()`,**不返回**。

### 4.2 `rest_init()`:从 0 号进程到 1/2 号进程

`init/main.c:694`

```c
static noinline void __ref __noreturn rest_init(void)
{
	struct kernel_clone_args init_args = {
		.flags		= (CLONE_VM | CLONE_UNTRACED),
		.fn		= kernel_init,
		.fn_arg		= NULL,
	};
	struct task_struct *tsk;
	int pid;

	rcu_scheduler_starting();
	/*
	 * We need to spawn init first so that it obtains pid 1, however
	 * the init task will end up wanting to create kthreads, which, if
	 * we schedule it before we create kthreadd, will OOPS.
	 */
	pid = kernel_clone(&init_args);
	/* ... 把 init 绑在 boot CPU 上 ... */

	numa_default_policy();
	pid = kernel_thread(kthreadd, NULL, NULL, CLONE_FS | CLONE_FILES);
	rcu_read_lock();
	kthreadd_task = find_task_by_pid_ns(pid, &init_pid_ns);
	rcu_read_unlock();

	system_state = SYSTEM_SCHEDULING;

	complete(&kthreadd_done);

	schedule_preempt_disabled();
	cpu_startup_entry(CPUHP_ONLINE);
}
```

要点:

1. **先创建 init 再创建 kthreadd**,但 init 一启动就会去等 `kthreadd_done`(`init/main.c:1576`)。注释说得很直白:如果让 init 先跑,它创建内核线程时会 OOPS;
2. **`CLONE_VM` 但不是 `CLONE_THREAD`**:init 与 0 号进程共享地址空间但属于不同线程组,这是内核线程的标准创建方式;
3. **`PF_NO_SETAFFINITY`** 把 init 钉在 boot CPU 上,因为此时 `sched_init_smp()` 还没跑,任务迁移不安全;
4. **`schedule_preempt_disabled()`** 是 0 号进程第一次也是最后一次主动调度 —— 它让出 CPU 后再也不会回来,之后 `cpu_startup_entry(CPUHP_ONLINE)` 进入 idle 循环。

### 4.3 `kernel_init_freeable()`:SMP 与 initcall

`init/main.c:1659`

```c
static noinline void __init kernel_init_freeable(void)
{
	/* Now the scheduler is fully set up and can do blocking allocations */
	gfp_allowed_mask = __GFP_BITS_MASK;

	set_mems_allowed(node_states[N_MEMORY]);

	rcu_assign_pointer(cad_pid, get_pid(task_pid(current)));

	smp_prepare_cpus(setup_max_cpus);

	workqueue_init();

	init_mm_internals();

	do_pre_smp_initcalls();
	lockup_detector_init();

	smp_init();
	sched_init_smp();

	workqueue_init_topology();
	async_init();
	padata_init();
	page_alloc_init_late();

	do_basic_setup();

	kunit_run_all_tests();

	wait_for_initramfs();
	console_on_rootfs();

	/* ... 判断 rdinit / prepare_namespace ... */

	integrity_load_keys();
}
```

执行顺序很重要:

- **`do_pre_smp_initcalls()`**(`init/main.c:1476`)只跑 `__initcall_start`~`__initcall0_start` 这一段,即最早的 `early` 部分;
- **`smp_init()`**(`kernel/smp.c:1116`)把所有可能的 CPU 拉起来,之后 `sched_init_smp()` 建立调度域;
- **`do_basic_setup()`**(`init/main.c:1466`)才是真正跑设备驱动 initcall 的地方;
- **`wait_for_initramfs()`**(`init/initramfs.c:783`)等 `populate_rootfs()`(`init/initramfs.c:799`,以 `rootfs_initcall` 注册)异步解压完 initramfs;
- **`console_on_rootfs()`**(`init/main.c:1645`)打开 `/dev/console` 并 `dup` 三次,给 init 准备 stdin/stdout/stderr。

### 4.4 `do_initcalls()`:八个等级

`init/main.c:1440`

```c
static void __init do_initcalls(void)
{
	int level;
	size_t len = saved_command_line_len + 1;
	char *command_line;

	command_line = kzalloc(len, GFP_KERNEL);
	if (!command_line)
		panic("%s: Failed to allocate %zu bytes\n", __func__, len);

	for (level = 0; level < ARRAY_SIZE(initcall_levels) - 1; level++) {
		/* Parser modifies command_line, restore it each time */
		strcpy(command_line, saved_command_line);
		do_initcall_level(level, command_line);
	}

	kfree(command_line);
}
```

`do_one_initcall()`(`init/main.c:1365`)对每个函数做三件事:

1. 调用前记录 `preempt_count()`;
2. 调用;
3. **检查是否破坏了抢占计数或中断状态**,如果破坏了就 `WARN()` 并修复(`init/main.c:1382-1388`)。

这是内核里少见的"运行时自检" —— 它能抓住"initcall 里关了中断却忘了开"这类经典 bug。

`do_basic_setup()`(`init/main.c:1466`)的完整顺序:

```c
static void __init do_basic_setup(void)
{
	cpuset_init_smp();
	ksysfs_init();
	driver_init();
	init_irq_proc();
	do_ctors();
	do_initcalls();
}
```

### 4.5 从 initramfs 到真正的根

`kernel_init_freeable()` 末尾(`init/main.c:1699-1706`):

```c
	int ramdisk_command_access;
	ramdisk_command_access = init_eaccess(ramdisk_execute_command);
	if (ramdisk_command_access != 0) {
		if (ramdisk_execute_command_set)
			pr_warn("check access for rdinit=%s failed: %i, ignoring\n",
				ramdisk_execute_command, ramdisk_command_access);
		ramdisk_execute_command = NULL;
		prepare_namespace();
	}
```

- `ramdisk_execute_command` 默认是 `/init`(`init/main.c:168`);
- 如果 `init_eaccess("/init")` 成功,说明 initramfs 里有 `/init`,保留它,后面直接 exec;
- 否则清空,并调用 `prepare_namespace()` 走传统路径:等设备探测、`initrd_load()`、`mount_root()`、`init_pivot_root()`(`init/do_mounts.c:457-495`)。

### 4.6 `run_init_process()`:内核态的 execve

`init/main.c:1485`

```c
static int run_init_process(const char *init_filename)
{
	const char *const *p;

	argv_init[0] = init_filename;
	pr_info("Run %s as init process\n", init_filename);
	/* ... 打印 argv/envp ... */
	return kernel_execve(init_filename, argv_init, envp_init);
}
```

`kernel_execve()`(`fs/exec.c:1971`)与用户态的 `execve()` 系统调用走的是同一套 `bprm` 机制,区别只在参数来自内核空间:

```c
int kernel_execve(const char *kernel_filename,
		  const char *const *argv, const char *const *envp)
{
	int retval;

	/* It is non-sense for kernel threads to call execve */
	if (WARN_ON_ONCE(current->flags & PF_KTHREAD))
		return -EINVAL;
	/* ... 用 CLASS(bprm) 构造 linux_binprm,把 argv/envp 拷到用户栈 ... */
	return bprm_execve(bprm);
}
```

注意那条 `WARN_ON_ONCE(current->flags & PF_KTHREAD)` —— 内核线程是不允许直接 execve 的。init 之所以可以,是因为 `kernel_init()` 里已经通过 `init_userspace_fs()`(`fs/fs_struct.c:219`)把自己从"内核线程"改造成了"有用户态上下文的进程"。

`kernel_init()` 末尾的搜索顺序(`init/main.c:1603-1641`):

| 优先级 | 来源 | 失败后 |
| ------ | ---- | ------ |
| 1 | `rdinit=` / 默认 `/init`(仅 initramfs) | 继续 |
| 2 | `init=` 指定的程序 | **panic** |
| 3 | `CONFIG_DEFAULT_INIT` | 继续 |
| 4 | `/sbin/init` | 继续 |
| 5 | `/etc/init` | 继续 |
| 6 | `/bin/init` | 继续 |
| 7 | `/bin/sh` | **panic** |

`try_to_run_init_process()`(`init/main.c:1500`)对 `-ENOENT` 静默,其他错误码才打印 —— 所以 `init=` 指错路径会 panic,而 `/sbin/init` 不存在只是继续往下找。

### 4.7 从 execve 到用户态

这是整条链路里最容易混淆的一段。`kernel_execve()` 不会"跳到"用户态,它只是**准备好用户态的寄存器现场然后返回**:

```
kernel_execve()
  └─ bprm_execve()                     fs/exec.c:1846
       └─ exec_binprm()                fs/exec.c:1797
            └─ search_binary_handler() fs/exec.c:1763
                 └─ load_elf_binary()  fs/binfmt_elf.c:829
                      ├─ begin_new_exec()   fs/exec.c:1136
                      ├─ setup_new_exec()   fs/exec.c:1384
                      └─ START_THREAD()     fs/binfmt_elf.c:1376
                           └─ start_thread() arch/x86/kernel/process_64.c:582
                                └─ regs->ip = entry; regs->sp = sp; regs->cs = __USER_CS
```

`start_thread_common()`(`arch/x86/kernel/process_64.c:530`)的关键几行:

```c
	regs->ip	= new_ip;
	regs->sp	= new_sp;
	regs->csx	= _cs;
	regs->ssx	= _ss;
	/* ... */
	regs->flags	= X86_EFLAGS_IF | X86_EFLAGS_FIXED;
```

**真正回到用户态是在 `kernel_init()` 返回之后**:

```
kernel_init() 返回 0
  └─ ret_from_fork()          arch/x86/kernel/process.c:151
       ├─ schedule_tail(prev)
       ├─ regs->ax = 0        /* execve 的返回值 */
       └─ syscall_exit_to_user_mode(regs)   include/linux/entry-common.h:338
            └─ asm: swapgs_restore_regs_and_return_to_usermode
                 └─ IRETQ → 跳到 regs->ip,也就是 ELF 的 e_entry
```

`ret_from_fork()`(`arch/x86/kernel/process.c:151`)里有段注释把这条路径讲得很清楚:

```c
	/* Is this a kernel thread? */
	if (unlikely(fn)) {
		fn(fn_arg);
		/*
		 * A kernel thread is allowed to return here after successfully
		 * calling kernel_execve().  Exit to userspace to complete the
		 * execve() syscall.
		 */
		regs->ax = 0;
	}
```

而 `ret_addr` 是在 `copy_thread()` 里设成 `ret_from_fork_asm` 的(`arch/x86/kernel/process.c:186`):

```c
	frame->ret_addr = (unsigned long) ret_from_fork_asm;
```

所以链路是:`copy_thread()` 预设返回地址 → 新进程第一次被调度 → 从 `ret_from_fork_asm` 开始执行 → `ret_from_fork()` → `syscall_exit_to_user_mode()` → `IRETQ` 到用户态。

### 4.8 失败路径:panic

```c
	panic("No working init found.  Try passing init= option to kernel. "
	      "See Linux Documentation/admin-guide/init.rst for guidance.");
```

`init/main.c:1640`。这是内核启动失败最常见的 panic 之一,通常意味着:

- 根文件系统没挂上(`root=` 写错);
- initramfs 里没有 `/init` 且没有 `/sbin/init`;
- init 存在但缺少动态链接器(`ld-linux.so`)或权限位。

`panic()` 之前会打印所有尝试过的路径,`try_to_run_init_process()` 只对非 `-ENOENT` 的错误报错,所以日志里通常能看出是哪一步出的问题。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_BLK_DEV_INITRD` | 支持 initrd | `init/main.c:1154` 的 initrd 覆盖检查、`init/do_mounts.c` 的 `initrd_load()` |
| `CONFIG_DEFAULT_INIT` | `init=` 未指定时的默认路径 | `init/main.c:1625` |
| `CONFIG_INITRAMFS_SOURCE` | 编译进内核的 initramfs 内容 | `usr/gen_init_cpio.py` 生成的 `usr/initramfs_inc_data` |
| `CONFIG_RD_GZIP` 等 | initramfs 的解压算法 | `init/initramfs.c` |
| `init=<path>` | 指定 init 程序 | `init/main.c:601`(`__setup("init=", init_setup)`) |
| `rdinit=<path>` | 指定 initramfs 内的 init,默认 `/init` | `init/main.c:614`(`__setup("rdinit=", rdinit_setup)`) |
| `root=<dev>` | 根设备 | `init/do_mounts.c` 的 `saved_root_name` |
| `rootwait` / `rootdelay=` | 等待根设备就绪 | `init/do_mounts.c:459-465` |
| `initcall_debug` | 打印每个 initcall 的耗时 | `init/main.c:807`(`core_param`) |
| `CONFIG_INITRAMFS_ASYNC` | 异步解压 initramfs | `init/initramfs.c:799` |
| `CONFIG_KUNIT` | 在 `kernel_init_freeable()` 末尾跑单元测试 | `init/main.c:1690` |

## 6. 与其他模块的交互

- **调度器**:`sched_init()` 在 `start_kernel()` 里初始化,`sched_init_smp()` 在 `smp_init()` 之后建立调度域;`rest_init()` 的 `schedule_preempt_disabled()` 是第一次调度。
- **进程管理**:`kernel_clone()`(`kernel/fork.c:2752`)创建 init,`kernel_thread()`(`kernel/fork.c:2855`)创建 kthreadd;`copy_thread()` 为新进程预设 `ret_from_fork_asm` 作为返回地址。
- **SMP**:`smp_init()`(`kernel/smp.c:1116`)拉起其他 CPU,每个 AP 最终也进入 `cpu_startup_entry()`。
- **VFS**:`vfs_caches_init()`、`proc_root_init()` 在 `start_kernel()` 里;根文件系统的挂载在 `prepare_namespace()`;`console_on_rootfs()` 是 init 能看到控制台的前提。
- **ELF 加载**:`fs/binfmt_elf.c` 的 `load_elf_binary()` 负责映射段、设置栈、填 `pt_regs`。
- **execve 通用路径**:`fs/exec.c` 的 `bprm_execve()`、`begin_new_exec()`、`setup_new_exec()` 被 `kernel_execve()` 和用户态 `execve()` 共用。
- **架构层**:`start_thread()`、`ret_from_fork()`、`copy_thread()` 是每个架构各自实现的,但接口一致。

## 7. 参考资料

- `Documentation/admin-guide/init.rst` —— 解释 "No working init found." 启动挂起的原因(按执行顺序列出)
- `Documentation/admin-guide/initrd.rst` —— initrd 的使用与 `root=` 参数
- `include/linux/init.h` —— `__init`、`__initcall`、`module_init` 等宏的定义(八个等级的宏就在这个头文件里)
- 相关文档:
  - [00-boot.md](./00-boot.md) —— 启动协议:bootloader 如何把控制权交给内核
  - [01-build.md](../build/01-build.md) —— 构建系统:initcall 等级如何由链接脚本排布
  - [02-make-targets.md](../build/02-make-targets.md) —— `make` 目标:如何构建 vmlinux 与 initramfs
