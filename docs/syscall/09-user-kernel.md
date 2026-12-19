# 09 用户态与内核态

> **对应源码**:`arch/x86/entry/entry_64.S`、`arch/x86/entry/syscall_64.c`、`arch/x86/entry/calling.h`、`arch/x86/include/asm/ptrace.h`、`arch/x86/include/asm/page_64_types.h`、`arch/x86/include/asm/smap.h`、`kernel/entry/common.c`、`include/linux/entry-common.h`、`include/linux/irq-entry-common.h`、`include/linux/uaccess.h`、`include/asm-generic/access_ok.h`、`include/linux/syscalls.h`
> **内核版本**:v7.3.9

## 1. 概述

用户态和内核态是 CPU 的两种**特权级**。它们不只是"两个运行模式",而是三条边界的叠加:

| 边界 | 内容 | 由谁保证 |
| ---- | ---- | -------- |
| **特权级** | 用户代码不能执行特权指令(关中断、改页表、I/O 端口) | CPU 的 `CPL`/`EL`/`特权级` 检查 |
| **地址空间** | 用户代码只能访问自己的地址空间 | 页表的 `_PAGE_USER` 位 + SMAP/SMEP |
| **数据访问** | 内核不能随意解引用用户指针 | `access_ok()` + `copy_from_user()` + 缺页处理 |

三者缺一不可:只有特权级没有地址隔离,用户可以直接读内核内存;只有地址隔离没有 `access_ok()`,内核会被用户构造的指针骗去写任意地址。

各架构的特权级实现:

| 架构 | 用户态 | 内核态 | 切换指令 | 状态寄存器 |
| ---- | ------ | ------ | -------- | ---------- |
| x86_64 | ring 3(CPL=3) | ring 0(CPL=0) | `syscall`/`sysenter`/`int 0x80` | `CS` 的低两位 |
| arm64 | EL0 | EL1(或 EL2) | `svc #0` | `CurrentEL` |
| riscv | U-mode | S-mode(或 M-mode) | `ecall` | `mstatus.SPP` |
| arm32 | USR | SVC | `svc #0` | `CPSR` 的 mode 位 |

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct pt_regs` | 陷入时保存的寄存器现场,**用户态与内核态的接口** | `arch/x86/include/asm/ptrace.h` |
| `struct pt_regs::cs` | 代码段寄存器,低两位是 CPL | 同上 |
| `struct thread_info::syscall_work` | 系统调用相关的 `SYSCALL_WORK_*` 位图 | `include/linux/thread_info.h` |
| `EXIT_TO_USER_MODE_WORK` | 返回用户态前要处理的 `_TIF_*` 位集合 | `include/linux/irq-entry-common.h:31-35` |
| `TASK_SIZE_MAX` | 用户地址空间上界 | `arch/x86/include/asm/page_64_types.h:53` |
| `__PAGE_OFFSET_BASE_L4` | 线性映射区起点(`0xffff888000000000`) | `arch/x86/include/asm/page_64_types.h:42` |
| `__START_KERNEL_map` | 内核镜像映射起点(`0xffffffff80000000`) | `arch/x86/include/asm/page_64_types.h:46` |
| `__USER_CS` / `__USER_DS` | 用户态段选择子,RPL=3 | `arch/x86/include/asm/segment.h:137-138` |
| `SWITCH_TO_KERNEL_CR3` / `SWITCH_TO_USER_CR3` | PTI 用的 CR3 切换宏 | `arch/x86/entry/calling.h:173-184` |
| `ASM_STAC` / `ASM_CLAC` | SMAP 的开关指令 | `arch/x86/include/asm/smap.h:18-21` |

### 2.1 `struct pt_regs`:两个世界的交汇点

```c
struct pt_regs {
	unsigned long r15;
	unsigned long r14;
	unsigned long r13;
	unsigned long r12;
	unsigned long rbp;
	unsigned long rbx;
/* arguments: non interrupts/non tracing syscalls only save upto here*/
	unsigned long r11;
	unsigned long r10;
	unsigned long r9;
	unsigned long r8;
	unsigned long rax;
	unsigned long rcx;
	unsigned long rdx;
	unsigned long rsi;
	unsigned long rdi;
	unsigned long orig_ax;
/* end of arguments */
	unsigned long ip;
	unsigned long cs;
	unsigned long flags;
	unsigned long sp;
	unsigned long ss;
};
```

三个关键点:

- **`orig_ax`** —— 保存系统调用号。`syscall` 指令把返回地址放进 `rcx`、把 `rflags` 放进 `r11`,所以 `rax` 里的调用号必须另存;
- **`cs` 的低两位** —— 就是 CPL。`user_mode(regs)` 只做一件事:`!!(regs->cs & 3)`;
- **`ip`/`sp`/`flags`** —— 返回用户态时用来恢复现场,`sysretq` 直接从 `rcx`/`r11` 取,`iretq` 从这里取。

### 2.2 x86_64 的地址空间布局

```
0xffff888000000000  ┌────────────────────────┐  __PAGE_OFFSET_BASE_L4
                    │  直接映射(linear map)   │  物理内存的线性映射
                    ├────────────────────────┤
                    │  vmalloc / ioremap      │
                    ├────────────────────────┤
                    │  vmemmap(struct page 数组)│
                    ├────────────────────────┤
0xffffffff80000000  │  内核镜像(__START_KERNEL_map)│
                    ├────────────────────────┤
                    │  fixmap / LDT remap      │
0xffffffffffffffff  └────────────────────────┘
                    
0x00007ffffffff000  ┌────────────────────────┐  TASK_SIZE_MAX
                    │  用户栈(向下增长)      │
                    │                        │
                    │  mmap 区 / 堆 / 代码段  │
                    │                        │
0x0000000000400000  ├────────────────────────┤
                    │  NULL 页(不可映射)     │
0x0000000000000000  └────────────────────────┘
```

**关键分界线**:`TASK_SIZE_MAX` = `task_size_max()`(`arch/x86/include/asm/page_64.h:138`):

```c
static __always_inline unsigned long task_size_max(void)
{
	unsigned long ret;

	alternative_io("movq %[small],%0","movq %[large],%0",
			X86_FEATURE_LA57,
			"=r" (ret),
			[small] "i" ((1ul << 47)-PAGE_SIZE),
			[large] "i" ((1ul << 56)-PAGE_SIZE));

	return ret;
}
```

4 级页表下是 `0x00007ffffffff000`(47 位地址空间的最后一个页),5 级页表下是 `(1<<56)-PAGE_SIZE`。超过它的地址用户态永远访问不到。

`arch/x86/include/asm/page_64_types.h:54` 还有个 `DEFAULT_MAP_WINDOW`:

```c
#define DEFAULT_MAP_WINDOW	((1UL << 47) - PAGE_SIZE)
```

这是默认的 mmap 搜索窗口上界,和 `TASK_SIZE_MAX` 一致(5 级页表时才不同)。

## 3. 核心流程

### 3.1 系统调用的完整生命周期

```mermaid
flowchart TD
    U["用户态:syscall 指令"] --> HW["CPU 切到 ring 0<br/>rip ← IA32_LSTAR"]
    HW --> E["entry_SYSCALL_64<br/>arch/x86/entry/entry_64.S:87"]
    E --> S["swapgs<br/>取内核 GS 基址"]
    S --> CR3K["SWITCH_TO_KERNEL_CR3<br/>PTI:换到内核页表"]
    CR3K --> STK["切到内核栈"]
    STK --> PUSH["构造 pt_regs<br/>pushq __USER_DS/SP/FLAGS/CS/IP"]
    PUSH --> C["call do_syscall_64"]
    C --> ENT["syscall_enter_from_user_mode_randomize_stack()<br/>ptrace/seccomp/audit"]
    ENT --> DISP["x64_sys_call(regs, nr)<br/>switch-case 分发"]
    DISP --> HANDLER["SYSCALL_DEFINEx 展开出的<br/>__x64_sys_xxx(regs)"]
    HANDLER --> RET["syscall_exit_to_user_mode()<br/>处理 TIF 工作"]
    RET --> CHK{"能否用 SYSRET?<?"}
    CHK -->|"RCX==IP && R11==EFLAGS<br/>&& CS/SS 匹配"| FAST["sysretq 快路径"]
    CHK -->|"否则"| SLOW["iretq 慢路径"]
    FAST --> U2["回到用户态"]
    SLOW --> U2
```

### 3.2 三种进入内核的途径

| 途径 | 触发 | 入口 | 能否屏蔽 |
| ---- | ---- | ---- | -------- |
| **系统调用** | 用户主动执行 `syscall`/`svc`/`ecall` | `entry_SYSCALL_64` | 不可屏蔽(指令本身) |
| **中断** | 硬件拉高 INTR/NMI | IDT 向量 | INTR 可屏蔽,NMI 不可 |
| **异常** | 缺页、除零、断点、非法指令 | IDT 向量 | 不可屏蔽 |

三者在入口处都会构造 `pt_regs`,区别在于**谁来构造**:

- 系统调用:**软件**构造(`entry_SYSCALL_64` 里一串 `pushq`);
- 中断/异常:**硬件**构造(CPU 自动压入 `SS/RSP/RFLAGS/CS/RIP`),内核只补 `orig_ax` 和通用寄存器。

这就是为什么 `entry_SYSCALL_64` 里要手动 `pushq $__USER_DS`、`pushq %r11` —— 硬件没帮你压。

### 3.3 `swapgs`:GS 基址的切换

`arch/x86/entry/entry_64.S:91`:

```asm
	swapgs
	/* tss.sp2 is scratch space. */
	movq	%rsp, PER_CPU_VAR(cpu_tss_rw + TSS_sp2)
```

- 用户态的 `GS` 指向用户自己设的基址(通常是 TLS);
- 内核态的 `GS` 必须指向 per-CPU 变量(`current_task`、`irq_stat` 等);
- **`swapgs` 交换 `GS_BASE` 与 `MSR_KERNEL_GS_BASE`**(`arch/x86/include/asm/msr-index.h:17`,Intel SDM 里叫 `KernelGSBase`),一条指令完成切换。

返回用户态时必须**再 `swapgs` 一次**(`entry_SYSRETQ_unsafe_stack`),否则用户会拿到内核的 GS 基址。

### 3.4 PTI:内核页表与用户页表分离

`arch/x86/entry/calling.h:173-184`:

```c
.macro SWITCH_TO_KERNEL_CR3 scratch_reg:req
	ALTERNATIVE "jmp .Lend_\@", "", X86_FEATURE_PTI
	/* ... 清掉 CR3 的 PTI 位 ... */
	andq    $(~PTI_USER_PGTABLE_AND_PCID_MASK), \reg
	movq	\reg, %cr3
.Lend_\@:
.endm

.macro SWITCH_TO_USER_CR3 scratch_reg:req scratch_reg2:req
	ALTERNATIVE "jmp .Lend_\@", "", X86_FEATURE_PTI
	/* ... 置上 CR3 的 PTI 位,换成用户页表 ... */
	orq	$(PTI_USER_PGTABLE_MASK), \scratch_reg
	movq	\scratch_reg, %cr3
.Lend_\@:
.endm
```

**PTI(Page Table Isolation)是 Meltdown 漏洞的缓解措施**:

- 用户页表只映射一小部分内核入口代码(`entry_SYSCALL_64`、`swapgs_restore_regs_and_return_to_usermode` 等);
- 内核页表才是完整的;
- 每次进出内核都要换 CR3,代价是 TLB 失效。

`ALTERNATIVE "jmp .Lend_\@", "", X86_FEATURE_PTI` 的意思是:**CPU 不支持 PTI(或被 `pti=off` 关闭)时,直接跳过**。

### 3.5 SMAP:内核也不能随便读用户内存

`arch/x86/include/asm/smap.h:18-21`:

```c
#define ASM_CLAC \
	ALTERNATIVE "", "clac", X86_FEATURE_SMAP

#define ASM_STAC \
	ALTERNATIVE "", "stac", X86_FEATURE_SMAP
```

**SMAP(Supervisor Mode Access Prevention)**:即使内核处于 ring 0,访问 `_PAGE_USER` 页也会缺页,除非先用 `stac` 显式打开。

所以 `copy_from_user()` 的实现必须是这样的:

```
stac                  ← 打开 SMAP 许可
rep movsb / 拷贝
clac                  ← 关闭
```

这防止了内核因 bug(或被诱骗)直接解引用用户指针。

## 4. 关键代码走读

### 4.1 `entry_SYSCALL_64`:手写的入口

`arch/x86/entry/entry_64.S:87`

```asm
SYM_CODE_START(entry_SYSCALL_64)
	UNWIND_HINT_ENTRY
	ENDBR

	swapgs
	movq	%rsp, PER_CPU_VAR(cpu_tss_rw + TSS_sp2)
	SWITCH_TO_KERNEL_CR3 scratch_reg=%rsp
	movq	PER_CPU_VAR(cpu_current_top_of_stack), %rsp

SYM_INNER_LABEL(entry_SYSCALL_64_safe_stack, SYM_L_GLOBAL)
	ANNOTATE_NOENDBR

	/* Construct struct pt_regs on stack */
	pushq	$__USER_DS				/* pt_regs->ss */
	pushq	PER_CPU_VAR(cpu_tss_rw + TSS_sp2)	/* pt_regs->sp */
	pushq	%r11					/* pt_regs->flags */
	pushq	$__USER_CS				/* pt_regs->cs */
	pushq	%rcx					/* pt_regs->ip */
SYM_INNER_LABEL(entry_SYSCALL_64_after_hwframe, SYM_L_GLOBAL)
	pushq	%rax					/* pt_regs->orig_ax */

	PUSH_AND_CLEAR_REGS rax=$-ENOSYS

	/* IRQs are off. */
	movq	%rsp, %rdi
	movslq	%eax, %rsi

	IBRS_ENTER
	UNTRAIN_RET
	CLEAR_BRANCH_HISTORY

	call	do_syscall_64		/* returns with IRQs disabled */
```

要点:

- **`pushq $__USER_DS` / `$__USER_CS`** —— 硬件没有压这两个(系统调用不是中断),必须手工构造;
- **`pushq %r11`** —— `syscall` 指令把 `RFLAGS` 存进 `r11`,不是压栈;
- **`pushq %rcx`** —— `syscall` 把返回地址存进 `rcx`;
- **`PUSH_AND_CLEAR_REGS rax=$-ENOSYS`** —— 通用寄存器全部压栈,并把 `rax` 预置为 `-ENOSYS`,这样无效的系统调用号会返回 `-ENOSYS`;
- **`movslq %eax, %rsi`** —— 系统调用号按 `int` 符号扩展,所以 `-1` 能正确传给 `do_syscall_64`;
- **`IBRS_ENTER`/`UNTRAIN_RET`/`CLEAR_BRANCH_HISTORY`** —— Spectre v2 的缓解措施。

### 4.2 `do_syscall_64()`:分发的最后一环

`arch/x86/entry/syscall_64.c:83`

```c
__visible noinstr bool do_syscall_64(struct pt_regs *regs, long nr)
{
	if (likely(syscall_enter_from_user_mode_randomize_stack(regs, &nr))) {
		instrumentation_begin();

		if (unlikely(!do_syscall_x64(regs, nr))) {
			/*
			 * The special treatment of syscall number -1 is a
			 * historical bogosity ...
			 */
			if (!do_syscall_x32(regs, nr) && nr != -1L)
				regs->ax = -ENOSYS;
		}

		instrumentation_end();
	}
	syscall_exit_to_user_mode(regs);

	/* ... 一堆 SYSRET 可行性检查 ... */
	return true;
}
```

`do_syscall_x64()`(`arch/x86/entry/syscall_64.c:57`)的分发方式是 **`switch-case`,不是函数指针表**:

```c
static __always_inline bool do_syscall_x64(struct pt_regs *regs, unsigned long nr)
{
	if (likely(nr < NR_syscalls)) {
		nr = array_index_nospec(nr, NR_syscalls);
		regs->ax = x64_sys_call(regs, (unsigned int)nr);
		return true;
	}
	return false;
}
```

`x64_sys_call()` 是一个巨大的 `switch`,由 `#include <asm/syscalls_64.h>` 生成。**用 `switch` 而非函数指针表**是为了 CFI(Control Flow Integrity)—— 间接跳转无法被 CFI 校验。

`array_index_nospec()` 是 Spectre v1 的缓解:防止 CPU 推测执行越界的 case。

### 4.3 `syscall_exit_to_user_mode()`:回用户态前的三步

`include/linux/entry-common.h:338`:

```c
static __always_inline void syscall_exit_to_user_mode(struct pt_regs *regs)
{
	instrumentation_begin();
	syscall_exit_to_user_mode_work(regs);
	local_irq_disable();
	syscall_exit_to_user_mode_prepare(regs);
	instrumentation_end();
	exit_to_user_mode();
}
```

注释里明确写了顺序:

> 1) One-time syscall exit work: rseq syscall exit, audit, syscall tracing, ptrace (single stepping)
> 2) Preparatory work: Disable interrupts, Exit to user mode loop (common TIF handling), architecture specific one time work, address limit and lockdep checks
> 3) Final transition (lockdep, tracing, context tracking, RCU)

`exit_to_user_mode_loop()`(`kernel/entry/common.c:97`)是核心:

```c
	for (;;) {
		ti_work = __exit_to_user_mode_loop(regs, ti_work);

		if (likely(!rseq_exit_to_user_mode_restart(regs, ti_work)))
			return ti_work;
		ti_work = read_thread_flags();
	}
```

`__exit_to_user_mode_loop()`(`kernel/entry/common.c:42`)处理的 `_TIF_*` 位:

| 位 | 含义 | 动作 |
| --- | ---- | ---- |
| `_TIF_NEED_RESCHED` / `_TIF_NEED_RESCHED_LAZY` | 需要调度 | `schedule()` |
| `_TIF_SIGPENDING` / `_TIF_NOTIFY_SIGNAL` | 有信号 | `arch_do_signal_or_restart()` |
| `_TIF_UPROBE` | uprobe 断点 | `uprobe_notify_resume()` |
| `_TIF_PATCH_PENDING` | livepatch | `klp_update_patch_state()` |
| `_TIF_NOTIFY_RESUME` | 各种回调 | `resume_user_mode_work()` |

**这个循环会一直跑到没有待办工作为止** —— 处理信号的过程中可能又触发调度,所以要 `for (;;)`。

### 4.4 `access_ok()`:内核的第一道防线

`include/asm-generic/access_ok.h:31-45`:

```c
static inline int __access_ok(const void __user *ptr, unsigned long size)
{
	unsigned long limit = TASK_SIZE_MAX;
	unsigned long addr = (unsigned long)ptr;

	if (IS_ENABLED(CONFIG_ALTERNATE_USER_ADDRESS_SPACE) ||
	    !IS_ENABLED(CONFIG_MMU))
		return true;

	return (size <= limit) && (addr <= (limit - size));
}

#ifndef access_ok
#define access_ok(addr, size) likely(__access_ok(addr, size))
#endif
```

这个检查**只验证地址范围,不验证页是否存在**。真正的访问还要靠缺页处理。

注意 `(addr <= (limit - size))` 的写法 —— 它同时防住了整数溢出(`addr + size` 回绕)。如果写成 `addr + size <= limit`,`addr = 0xfffffffffffffff0` 加上 `size = 0x20` 就会绕回 0x10,误判为合法。

### 4.5 `copy_from_user()`:为什么它比 `memcpy()` 安全

`include/linux/uaccess.h:165-190`:

```c
static inline __must_check unsigned long
_inline_copy_from_user(void *to, const void __user *from, unsigned long n)
{
	unsigned long res = n;
	might_fault();
	if (should_fail_usercopy())
		goto fail;
	if (can_do_masked_user_access())
		from = mask_user_address(from);
	else {
		if (!access_ok(from, n))
			goto fail;
		/*
		 * Ensure that bad access_ok() speculation will not
		 * lead to nasty side effects *after* the copy is
		 * finished:
		 */
		barrier_nospec();
	}
	instrument_copy_from_user_before(to, from, n);
	res = raw_copy_from_user(to, from, n);
	instrument_copy_from_user_after(to, from, n, res);
	if (likely(!res))
		return 0;
fail:
	memset(to + (n - res), 0, res);
	return res;
}
```

四个保护层:

1. **`might_fault()`** —— 告诉调度器这里可能睡眠,不能在原子上下文调用;
2. **`access_ok()`** —— 检查地址范围;
3. **`barrier_nospec()`** —— 阻止推测执行越过检查;
4. **失败时 `memset` 补零** —— 这是 `copy_from_user()` 与 `__copy_from_user()` 的关键区别,防止内核使用未初始化的数据。

`raw_copy_from_user()` 在 x86 上是 `copy_user_generic()`(`arch/x86/lib/copy_user_64.S`),内部包着 `ASM_STAC`/`ASM_CLAC`。

### 4.6 `SYSRET` 与 `IRETQ`:快慢两条路

`do_syscall_64()` 返回 `true` 表示可以用 `SYSRET`,条件是(`arch/x86/entry/syscall_64.c:109-144`):

```c
	/* SYSRET requires RCX == RIP and R11 == EFLAGS */
	if (unlikely(regs->cx != regs->ip || regs->r11 != regs->flags))
		return false;

	/* CS and SS must match the values set in MSR_STAR */
	if (unlikely(regs->cs != __USER_CS || regs->ss != __USER_DS))
		return false;

	/*
	 * On Intel CPUs, SYSRET with non-canonical RCX/RIP will #GP
	 * in kernel space.  This essentially lets the user take over
	 * the kernel, since userspace controls RSP.
	 */
	if (unlikely(regs->ip >= TASK_SIZE_MAX))
		return false;

	/* SYSRET cannot restore RF. */
	if (unlikely(regs->flags & (X86_EFLAGS_RF | X86_EFLAGS_TF)))
		return false;
```

**最后一条检查是安全关键** —— 注释写得很直白:"This essentially lets the user take over the kernel"。如果用户构造一个非规范的 `rcx`,`sysretq` 会在**内核态**触发 `#GP`,而那时 `RSP` 还是用户控制的值。

所以 `entry_SYSCALL_64` 里有两条返回路径:

```asm
	ALTERNATIVE "testb %al, %al; jz swapgs_restore_regs_and_return_to_usermode", \
		"jmp swapgs_restore_regs_and_return_to_usermode", X86_FEATURE_XENPV
```

- `al != 0` → `syscall_return_via_sysret` 快路径;
- `al == 0` → `swapgs_restore_regs_and_return_to_usermode` 慢路径(`iretq`)。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_PAGE_TABLE_ISOLATION` | PTI(Meltdown 缓解) | `SWITCH_TO_KERNEL_CR3` 是否生效 |
| `CONFIG_X86_UMIP` | 禁止用户态读 `GDTR`/`IDTR` 等特权寄存器 | `arch/x86/kernel/cpu/common.c:392-396` |
| `CONFIG_X86_SMAP` | SMAP 支持 | `ASM_STAC`/`ASM_CLAC` 是否为空 |
| `CONFIG_X86_5LEVEL` | 5 级页表,`TASK_SIZE_MAX` 变大 | `page_64_types.h` |
| `CONFIG_COMPAT` / `CONFIG_X86_X32_ABI` | 32 位兼容调用 | `entry_64_compat.S`、`x32_sys_call()` |
| `CONFIG_AUDITSYSCALL` | 系统调用审计 | `syscall_enter_audit()` |
| `CONFIG_SECCOMP` | seccomp 过滤 | `SYSCALL_WORK_SECCOMP` |
| `CONFIG_HAVE_SYSCALL_TRACEPOINTS` | ftrace 的 syscalls 事件 | `SYSCALL_WORK_SYSCALL_TRACEPOINT` |
| `CONFIG_RSEQ` | restartable sequences | `SYSCALL_WORK_SYSCALL_RSEQ_SLICE` |
| `CONFIG_RANDOMIZE_KSTACK_OFFSET` | 系统调用入口随机化内核栈偏移 | `add_random_kstack_offset_irqsoff()` |
| `pti=off` | 启动参数,关闭 PTI | `pti_check_boottime_disable()` |
| `clearcpuid=smep/smap` | 启动参数,关闭 SMEP/SMAP | CPU 特性清除 |

## 6. 与其他模块的交互

- **中断子系统**:中断/异常也走类似的入口路径,`irqentry_enter()`/`irqentry_exit()`(`kernel/entry/common.c:109-163`)与系统调用的入口/出口是对称的 —— 见 [07-irq.md](../interrupt/07-irq.md)。
- **调度器**:`exit_to_user_mode_loop()` 里的 `schedule()` 是抢占发生的主要位置之一 —— 见 [05-sched.md](../process/05-sched.md)。
- **内存管理**:`access_ok()` 只检查范围,真正的映射靠缺页处理;PTI 影响整个页表布局。
- **信号**:`_TIF_SIGPENDING` 在返回用户态前被处理,`arch_do_signal_or_restart()` 会修改 `pt_regs` 让用户态从信号处理函数开始执行。
- **ptrace/seccomp**:`syscall_trace_enter()` 在系统调用分发前介入,可以改变系统调用号甚至直接拒绝。
- **启动流程**:[03-init.md](../boot/03-init.md) 里 `kernel_execve()` 之后的 `ret_from_fork()` 就是第一次"从内核态进入用户态"。

## 7. 参考资料

- `Documentation/arch/x86/x86_64/mm.rst` —— x86_64 地址空间布局
- `Documentation/userspace-api/seccomp_filter.rst` —— seccomp
- `Documentation/core-api/` —— 通用 entry/exit 代码说明
- `include/linux/entry-common.h` —— 系统调用入口/出口的通用逻辑(注释质量极高)
- `arch/x86/entry/entry_64.S` —— x86_64 的系统调用入口
- 相关文档:
  - [03-init.md](../boot/03-init.md) —— 第一次进入用户态
  - [07-irq.md](../interrupt/07-irq.md) —— 中断入口与 `irqentry_enter()`
  - [08-softirq.md](../interrupt/08-softirq.md) —— 软中断与硬中断的关系
