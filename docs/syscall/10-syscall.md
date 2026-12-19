# 10 系统调用

> **对应源码**:`include/linux/syscalls.h`、`arch/x86/include/asm/syscall_wrapper.h`、`arch/x86/entry/syscalls/syscall_64.tbl`、`arch/x86/entry/syscall_64.c`、`arch/x86/include/asm/syscall.h`、`kernel/sys_ni.c`、`arch/x86/kernel/signal.c`、`scripts/syscalltbl.sh`、`arch/x86/entry/vdso/common/vclock_gettime.c`
> **内核版本**:v7.3.9

## 1. 概述

系统调用是用户态请求内核服务的**唯一正规入口**。它包含三个部分:

1. **编号契约** —— 用户态用数字(如 `read` 是 0)而不是符号名来请求,这个数字是 ABI 的一部分,**永不改变**;
2. **调用约定** —— 参数怎么传、返回值怎么回、出错怎么表示;
3. **参数编组** —— 用户传来的原始寄存器值如何变成 C 函数的强类型参数。

第三点是最容易被低估的。看一个真实例子 —— `fs/read_write.c:725` 的 `SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf, size_t, count)`,它的展开结果其实是**三个**函数:

```
__x64_sys_read(const struct pt_regs *regs)   ← 分发表里的一项
  └─ __se_sys_read(long, long, long)          ← 把 long 转成强类型
      └─ __do_sys_read(unsigned int, char __user *, size_t)  ← 你写的那个函数体
```

为什么要三层?因为**寄存器里只有 `long`,没有类型信息**。`__se_` 层负责把 `long` 安全地转换成 `int`/`size_t`/指针,`__do_` 层才是真正的实现。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `syscall_64.tbl` | 系统调用号与入口点的权威表格 | `arch/x86/entry/syscalls/syscall_64.tbl` |
| `__NR_syscalls` | 系统调用总数(由 tbl 生成) | `arch/x86/include/asm/unistd.h:35` |
| `NR_syscalls` | 同上,x86 的别名 | `arch/x86/include/asm/unistd.h:35` |
| `sys_call_table[]` | 函数指针表,**现在只给 ftrace 用** | `arch/x86/entry/syscall_64.c:29` |
| `__x64_sys_*` | 64 位原生 stub,参数是 `pt_regs *` | 由 `__X64_SYS_STUBx()` 生成 |
| `__ia32_sys_*` | 32 位兼容 stub | 由 `__IA32_SYS_STUBx()` 生成 |
| `__se_sys_*` | 参数类型转换层 | 由 `__SYSCALL_DEFINEx()` 生成 |
| `__do_sys_*` | 真正的实现 | 同上 |
| `pt_regs::orig_ax` | 系统调用号 | `arch/x86/include/asm/syscall.h:28-31` |
| `__X32_SYSCALL_BIT` | x32 ABI 的标志位(`0x40000000`) | `arch/x86/include/uapi/asm/unistd.h:14` |

### 2.1 `syscall_64.tbl`:编号的唯一来源

`arch/x86/entry/syscalls/syscall_64.tbl`

```
# <number> <abi> <name> <entry point> [<compat entry point> [noreturn]]
#
0	common	read			sys_read
1	common	write			sys_write
2	common	open			sys_open
3	common	close			sys_close
...
435	common	clone3			sys_clone3
436	common	close_range		sys_close_range
...
453	common	map_shadow_stack	sys_map_shadow_stack
```

四列的含义:

| 列 | 含义 | 取值 |
| -- | ---- | ---- |
| `<number>` | 系统调用号 | 十进制,单调递增,**永不复用** |
| `<abi>` | 属于哪个 ABI | `common`(64 位与 x32 共用)、`64`(仅 64 位)、`x32`(仅 x32) |
| `<name>` | 系统调用名 | 与 `SYSCALL_DEFINEn` 的名字对应 |
| `<entry point>` | 入口函数 | `sys_xxx` 或 `__x64_sys_xxx` |
| `[<compat entry point>]` | 可选,32 位兼容入口 | `compat_sys_xxx` |

**编号一旦分配就不能改**。废弃的系统调用保留编号但把入口指向 `sys_ni_syscall`。

### 2.2 三层命名的由来

`arch/x86/include/asm/syscall_wrapper.h:14-27` 的注释把这件事讲得很清楚:

```
 * Instead of the generic __SYSCALL_DEFINEx() definition, the x86 version takes
 * struct pt_regs *regs as the only argument of the syscall stub(s) named as:
 * __x64_sys_*()         - 64-bit native syscall
 * __ia32_sys_*()        - 32-bit native syscall or common compat syscall
 * __ia32_compat_sys_*() - 32-bit compat syscall
 * __x64_compat_sys_*()  - 64-bit X32 compat syscall
 *
 * The registers are decoded according to the ABI:
 * 64-bit: RDI, RSI, RDX, R10, R8, R9
 * 32-bit: EBX, ECX, EDX, ESI, EDI, EBP
```

**为什么 64 位用 `r10` 而不是 `rcx`?** 因为 `syscall` 指令把返回地址存进了 `rcx`,`r11` 存了 `rflags`,所以第四个参数只能用 `r10`。

## 3. 核心流程

### 3.1 从 `SYSCALL_DEFINE2` 到三份代码

```mermaid
flowchart TD
    A["SYSCALL_DEFINE3(read, unsigned int, fd,<br/>char __user *, buf, size_t, count)"] --> B["SYSCALL_DEFINEx(3, _read, ...)"]
    B --> C["__SYSCALL_DEFINEx(2, _read, ...)"]
    C --> D["__X64_SYS_STUBx(2, sys_read, ...)"]
    C --> E["__IA32_SYS_STUBx(2, sys_read, ...)"]
    C --> F["__se_sys_read(long, long, long)"]
    C --> G["__do_sys_read(int, void __user *, size_t)"]
    D --> H["__x64_sys_read(pt_regs *)"]
    E --> I["__ia32_sys_read(pt_regs *)"]
    F --> G
```

### 3.2 `__x64_sys_read` 的实际代码

`arch/x86/include/asm/syscall_wrapper.h:14-27` 的注释给了反汇编示例:

```
 * <__x64_sys_recv>:		<-- syscall with 4 parameters
 *	callq	<__fentry__>
 *
 *	mov	0x70(%rdi),%rdi	<-- decode regs->di
 *	mov	0x68(%rdi),%rsi	<-- decode regs->si
 *	mov	0x60(%rdi),%rdx	<-- decode regs->dx
 *	mov	0x38(%rdi),%rcx	<-- decode regs->r10
 *
 *	xor	%r9d,%r9d	<-- clear %r9
 *	xor	%r8d,%r8d	<-- clear %r8
 *
 *	callq	__sys_recvfrom	<-- do the actual work in __sys_recvfrom()
 *				    which takes 6 arguments
 *
 *	cltq			<-- extend return value to 64-bit
 *	retq			<-- return
```

**注意 `xor %r9d,%r9d` / `xor %r8d,%r8d`** —— 只有 4 个参数,但 `__se_` 层的签名是 6 个 `long`,多出来的位置清零。注释说得很直白:

> This approach avoids leaking random user-provided register content down the call chain.

这是**信息泄露防护** —— 防止用户通过未使用的参数位置把内核栈内容带出去。

### 3.3 分发路径:为什么用 `switch` 而不是函数指针表

`arch/x86/entry/syscall_64.c:34-40`:

```c
#define __SYSCALL(nr, sym) case nr: return __x64_##sym(regs);

/* The unsigned int @nr argument is intentional as it creates denser code */
static noinline long x64_sys_call(const struct pt_regs *regs, unsigned int nr)
{
	switch (nr) {
	#include <asm/syscalls_64.h>
	default: return __x64_sys_ni_syscall(regs);
	}
}
```

`sys_call_table[]` 仍然存在(`arch/x86/entry/syscall_64.c:29`),但注释说明了它的现状:

```c
/*
 * The sys_call_table[] is no longer used for system calls, but
 * kernel/trace/trace_syscalls.c still wants to know the system
 * call address.
 */
const sys_call_ptr_t sys_call_table[] = {
#include <asm/syscalls_64.h>
};
```

**用 `switch` 是为了 CFI(Control Flow Integrity)** —— 间接跳转无法被 CFI 校验,而 `switch` 编译成跳转表或 `if` 链,都能被校验。

### 3.4 系统调用的重启

有些系统调用会被信号打断,返回 `-ERESTARTSYS` 等**特殊的负值**(`include/linux/errno.h:14-18`):

| 返回值 | 含义 | 行为 |
| ------ | ---- | ---- |
| `-ERESTARTSYS`(512) | 可以重启 | 有 `SA_RESTART` 则重启,否则返回 `-EINTR` |
| `-ERESTARTNOINTR`(513) | 必须重启 | 无条件重启 |
| `-ERESTARTNOHAND`(514) | 没有处理器时重启 | 有处理器则返回 `-EINTR` |
| `-ERESTART_RESTARTBLOCK`(516) | 重启但要换系统调用号 | 改调 `sys_restart_syscall` |

这些值**不会返回给用户** —— `arch_do_signal_or_restart()`(`arch/x86/kernel/signal.c:333`)会在返回用户态前转换:

```c
	/* Did we come from a system call? */
	if (syscall_get_nr(current, regs) != -1) {
		/* Restart the system call - no handlers present */
		switch (syscall_get_error(current, regs)) {
		case -ERESTARTNOHAND:
		case -ERESTARTSYS:
		case -ERESTARTNOINTR:
			regs->ax = regs->orig_ax;
			regs->ip -= 2;
			break;

		case -ERESTART_RESTARTBLOCK:
			regs->ax = get_nr_restart_syscall(regs);
			regs->ip -= 2;
			break;
		}
	}
```

`regs->ip -= 2` 是关键 —— **`syscall` 指令长 2 字节**,回退 2 字节就是回到 `syscall` 指令本身,下次返回用户态会重新执行它。

有信号处理器时走另一条路(`arch/x86/kernel/signal.c:255-280`):

```c
	if (syscall_get_nr(current, regs) != -1) {
		switch (syscall_get_error(current, regs)) {
		case -ERESTART_RESTARTBLOCK:
		case -ERESTARTNOHAND:
			regs->ax = -EINTR;
			break;

		case -ERESTARTSYS:
			if (!(ksig->ka.sa.sa_flags & SA_RESTART)) {
				regs->ax = -EINTR;
				break;
			}
			fallthrough;
		case -ERESTARTNOINTR:
			regs->ax = regs->orig_ax;
			regs->ip -= 2;
			break;
		}
	}
```

`-ERESTARTSYS` 是唯一受 `SA_RESTART` 控制的 —— 这就是 `read()` 被信号打断后有时返回 `EINTR`、有时自动重启的原因。

## 4. 关键代码走读

### 4.1 `__SYSCALL_DEFINEx`:三层的生成

`include/linux/syscalls.h:236-260`(通用版):

```c
#ifndef __SYSCALL_DEFINEx
#define __SYSCALL_DEFINEx(x, name, ...)					\
	__diag_push();							\
	__diag_ignore(GCC, 8, "-Wattribute-alias",			\
		      "Type aliasing is used to sanitize syscall arguments");\
	asmlinkage long sys##name(__MAP(x,__SC_DECL,__VA_ARGS__))	\
		__attribute__((alias(__stringify(__se_sys##name))));	\
	ALLOW_ERROR_INJECTION(sys##name, ERRNO);			\
	static inline long __do_sys##name(__MAP(x,__SC_DECL,__VA_ARGS__));\
	asmlinkage long __se_sys##name(__MAP(x,__SC_LONG,__VA_ARGS__));	\
	asmlinkage long __se_sys##name(__MAP(x,__SC_LONG,__VA_ARGS__))	\
	{								\
		long ret = __do_sys##name(__MAP(x,__SC_CAST,__VA_ARGS__));\
		__MAP(x,__SC_TEST,__VA_ARGS__);				\
		__PROTECT(x, ret,__MAP(x,__SC_ARGS,__VA_ARGS__));	\
		return ret;						\
	}								\
	__diag_pop();							\
	static inline long __do_sys##name(__MAP(x,__SC_DECL,__VA_ARGS__))
#endif /* __SYSCALL_DEFINEx */
```

`__MAP` 系列(`include/linux/syscalls.h:117-135`)是核心:

```c
#define __MAP(n,...) __MAP##n(__VA_ARGS__)

#define __SC_DECL(t, a)	t a
#define __SC_LONG(t, a) __typeof(__builtin_choose_expr(__TYPE_IS_LL(t), 0LL, 0L)) a
#define __SC_CAST(t, a)	(__force t) a
#define __SC_ARGS(t, a)	a
#define __SC_TEST(t, a) (void)BUILD_BUG_ON_ZERO(!__TYPE_IS_LL(t) && sizeof(t) > sizeof(long))
```

- **`__SC_LONG`** —— 声明成 `long` 或 `long long`(如果原类型是 64 位);
- **`__SC_CAST`** —— 把 `long` 强制转回原类型,**这是唯一发生类型转换的地方**;
- **`__SC_TEST`** —— 编译期检查:**参数类型不能比 `long` 还大**(否则寄存器装不下),这是 `-Werror` 级别的保障。

### 4.2 x86 版:`pt_regs *` 作为唯一参数

`arch/x86/include/asm/syscall_wrapper.h:222-236`:

```c
#define __SYSCALL_DEFINEx(x, name, ...)					\
	static long __se_sys##name(__MAP(x,__SC_LONG,__VA_ARGS__));	\
	static inline long __do_sys##name(__MAP(x,__SC_DECL,__VA_ARGS__));\
	__X64_SYS_STUBx(x, name, __VA_ARGS__)				\
	__IA32_SYS_STUBx(x, name, __VA_ARGS__)				\
	static long __se_sys##name(__MAP(x,__SC_LONG,__VA_ARGS__))	\
	{								\
		long ret = __do_sys##name(__MAP(x,__SC_CAST,__VA_ARGS__));\
		__MAP(x,__SC_TEST,__VA_ARGS__);				\
		__PROTECT(x, ret,__MAP(x,__SC_ARGS,__VA_ARGS__));	\
		return ret;						\
	}								\
	static inline long __do_sys##name(__MAP(x,__SC_DECL,__VA_ARGS__))
```

`__X64_SYS_STUBx()`(`arch/x86/include/asm/syscall_wrapper.h:91-97`)展开成:

```c
#define __SYS_STUBx(abi, name, ...)					\
	long __##abi##_##name(const struct pt_regs *regs);		\
	ALLOW_ERROR_INJECTION(__##abi##_##name, ERRNO);			\
	long __##abi##_##name(const struct pt_regs *regs)		\
	{								\
		return __se_##name(__VA_ARGS__);			\
	}
```

寄存器到参数的映射在 `SC_X86_64_REGS_TO_ARGS`(`arch/x86/include/asm/syscall_wrapper.h:56-59`):

```c
#define SC_X86_64_REGS_TO_ARGS(x, ...)					\
	__MAP(x,__SC_ARGS						\
		,,regs->di,,regs->si,,regs->dx				\
		,,regs->r10,,regs->r8,,regs->r9)			\
```

`__MAP(2, __SC_ARGS, ...)` 会挑出前两个,得到 `regs->di, regs->si`。

### 4.3 `COND_SYSCALL`:未实现的系统调用

`arch/x86/include/asm/syscall_wrapper.h:105-111`:

```c
#define __COND_SYSCALL(abi, name)					\
	__weak long __##abi##_##name(const struct pt_regs *__unused);	\
	__weak long __##abi##_##name(const struct pt_regs *__unused)	\
	{								\
		return sys_ni_syscall();				\
	}
```

`kernel/sys_ni.c:20` 定义了最终兜底:

```c
asmlinkage long sys_ni_syscall(void)
{
	return -ENOSYS;
}
```

`__weak` 是关键 —— 如果某个配置下有真正的实现(强符号),链接器会自动用它替换这个弱定义。这就是为什么 `CONFIG_*` 可以按需开关某个系统调用。

### 4.4 `syscall_get_nr()`:ptrace/audit/seccomp 的接口

`arch/x86/include/asm/syscall.h:28-31`:

```c
static inline int syscall_get_nr(struct task_struct *task, struct pt_regs *regs)
{
	return regs->orig_ax;
}
```

注释解释了为什么返回 `int` 而不是 `long`:

> This importantly ignores the high bits on 64-bit, so comparisons sign-extend the low 32 bits.

`syscall_get_arguments()`(`arch/x86/include/asm/syscall.h:80-102` for 32-bit, `arch/x86/include/asm/syscall.h:111` 起 for 64-bit)按 ABI 顺序取参数:

| ABI | 参数顺序 |
| --- | -------- |
| x86_64 | `di, si, dx, r10, r8, r9` |
| i386 | `bx, cx, dx, si, di, bp` |

这两个函数是 **ptrace、audit、seccomp 三者共用的接口** —— 它们都通过 `pt_regs` 观察系统调用,而不需要知道具体的 ABI 细节。

### 4.5 系统调用表的生成

`scripts/syscalltbl.sh` 读 `.tbl` 生成头文件:

```sh
# Generate a syscall table header.
#
# Each line of the syscall table should have the following format:
#
# NR ABI NAME [NATIVE] [COMPAT]
```

生成的 `asm/syscalls_64.h` 里每一行形如 `__SYSCALL(0, sys_read)`,再被 `x64_sys_call()` 的 `#include` 展开成 `case 0: return __x64_sys_read(regs);`。

**同一个 `.tbl` 被两个消费者使用**:

- `x64_sys_call()` —— 展开成 `switch`;
- `sys_call_table[]` —— 展开成数组。

这就是为什么 `sys_call_table[]` 的注释说它 "no longer used for system calls" —— 分发已经改走 `switch` 了。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` | 使用 `pt_regs *` 风格的 stub | `arch/x86/Kconfig:111` 选中 |
| `CONFIG_X86_X32_ABI` | x32 ABI(32 位指针 + 64 位寄存器) | `__x64_compat_sys_*` 的生成 |
| `CONFIG_IA32_EMULATION` | 32 位兼容 | `__ia32_sys_*` / `__ia32_compat_sys_*` |
| `CONFIG_FTRACE_SYSCALLS` | 系统调用 tracepoint | `SYSCALL_METADATA`、`sys_call_table[]` 的存在理由 |
| `CONFIG_SECCOMP` | seccomp 过滤 | `SYSCALL_WORK_SECCOMP` |
| `CONFIG_AUDITSYSCALL` | 系统调用审计 | `syscall_enter_audit()` |
| `CONFIG_SYSCALL_USER_DISPATCH` | 用户态可拦截系统调用 | `syscall_user_dispatch()` |
| `CONFIG_HAVE_SYSCALL_TRACEPOINTS` | tracepoint 基础设施 | `SYSCALL_WORK_SYSCALL_TRACEPOINT` |
| `CONFIG_RANDOMIZE_KSTACK_OFFSET` | 入口随机化内核栈偏移 | `add_random_kstack_offset_irqsoff()` |
| `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` 下的 `__X32_SYSCALL_BIT` | x32 调用号标志位 | `0x40000000` |

### 5.1 添加一个系统调用的检查清单

1. 在 `arch/x86/entry/syscalls/syscall_64.tbl` 末尾加一行(编号取当前最大值 +1);
2. 在 `include/uapi/asm-generic/unistd.h` 加 `__NR_xxx`(通用架构);
3. 用 `SYSCALL_DEFINEn()` 实现;
4. 如果参数含用户指针,加 `__user` 标注并用 `copy_from_user()`/`copy_to_user()`;
5. 需要时提供 `COMPAT_SYSCALL_DEFINEn()`(32 位兼容);
6. 更新 `scripts/syscalltbl.sh` 的消费者和 `tools/include/uapi/asm-generic/unistd.h`;
7. 若不实现某些架构,用 `COND_SYSCALL(xxx)` 兜底。

## 6. 与其他模块的交互

- **用户态/内核态**:[09-user-kernel.md](./09-user-kernel.md) 讲了 `entry_SYSCALL_64` 如何构造 `pt_regs` 并调用 `do_syscall_64()` —— 本文是它的下游。
- **中断子系统**:[07-irq.md](../interrupt/07-irq.md) 的 `irqentry_enter()` 与系统调用的入口是对称的。
- **调度器**:`exit_to_user_mode_loop()` 在系统调用返回前可能调用 `schedule()`。
- **信号**:`-ERESTARTSYS` 的重启逻辑由 `arch_do_signal_or_restart()` 处理。
- **ptrace/seccomp/audit**:`syscall_trace_enter()` 在分发前介入,可以改变系统调用号或直接拒绝。
- **vDSO**:有些系统调用(`gettimeofday`/`clock_gettime`/`getcpu`/`time`)**根本不陷入内核**,由 `arch/x86/entry/vdso/common/vclock_gettime.c` 里的 `__vdso_*` 直接在用户态完成,只有数据不可用时才 fallback 到系统调用。
- **启动流程**:[03-init.md](../boot/03-init.md) 里 `kernel_execve()` 是内核线程调用的第一个系统调用。

## 7. 参考资料

- `Documentation/process/adding-syscalls.rst` —— 添加系统调用的官方流程与检查清单
- `arch/x86/entry/syscalls/syscall_64.tbl` —— x86_64 系统调用表
- `scripts/syscalltbl.sh` —— 表格到头文件的生成脚本
- `include/linux/syscalls.h` —— `SYSCALL_DEFINEn` 与 `__MAP` 系列
- `arch/x86/include/asm/syscall_wrapper.h` —— x86 的 `pt_regs` 风格 stub(注释质量极高)
- 相关文档:
  - [09-user-kernel.md](./09-user-kernel.md) —— 系统调用的入口与出口
  - [07-irq.md](../interrupt/07-irq.md) —— 中断入口与系统调用入口的对称性
  - [03-init.md](../boot/03-init.md) —— 第一次 `kernel_execve()`
