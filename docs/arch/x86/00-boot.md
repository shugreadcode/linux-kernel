# 00 x86 启动流程

> **对应源码**:`arch/x86/boot/header.S`、`arch/x86/boot/main.c`、`arch/x86/boot/pm.c`、`arch/x86/boot/pmjump.S`、`arch/x86/boot/compressed/head_64.S`、`arch/x86/boot/compressed/misc.c`、`arch/x86/kernel/head_64.S`、`arch/x86/kernel/head64.c`、`arch/x86/kernel/setup.c`、`init/main.c`
> **内核版本**:v7.3.9

## 1. 概述

x86 内核从 bootloader 交出控制权到进入通用初始化 `start_kernel()`,中间要跨越三次执行环境切换:实模式(real mode)→ 32 位保护模式(protected mode)→ 64 位长模式(long mode)。

这段代码分布在三个链接产物里:

1. `arch/x86/boot/` 下的实模式 setup 代码(最终产物 `setup.bin`),由 bootloader 直接执行;
2. `arch/x86/boot/compressed/` 下的自解压代码(压缩载荷的载体),在长模式下把真正的内核解压到目标地址;
3. `arch/x86/kernel/head_64.S` 起的内核本体入口,完成页表/IDT/GDT 的最终切换后进入第一个 C 函数 `x86_64_start_kernel()`,再调用 `start_kernel()`。

本文以 x86_64 + bzImage 为主线;32 位内核与 EFI stub 只在相关处简要说明。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct boot_params` | 启动参数块,即 "zero page",大小固定 4096 字节;实模式阶段由 `arch/x86/boot/main.c:18` 的 `boot_params` 承载,内核阶段由 `arch/x86/kernel/setup.c:81` 的同名变量承载 | `arch/x86/include/uapi/asm/bootparam.h:116` |
| `struct setup_header` | 内核与 bootloader 之间的约定字段(加载地址、命令行指针、initrd 地址、`loadflags` 等),编译期模板在 `arch/x86/boot/header.S:234(hdr)` | `arch/x86/include/uapi/asm/bootparam.h:38` |
| `boot_gdt[]` / `gdt_ptr` | 实模式切换到保护模式时使用的临时 GDT(仅 `__BOOT_CS`/`__BOOT_DS`/`__BOOT_TSS` 三个描述符) | `arch/x86/boot/pm.c:65(setup_gdt)` |
| `bringup_idt_table[]` | 内核入口阶段使用的早期 IDT,只登记 `#VC` 等,直到 `idt_table` 接管 | `arch/x86/boot/startup/gdt_idt.c:24` |
| `boot_idt` / `boot_idt_desc` | 解压阶段的临时 IDT(`load_stage1_idt()`/`load_stage2_idt()`) | `arch/x86/boot/compressed/head_64.S:510` |
| `pgtable` / `top_pgtable` | 解压阶段的页表缓冲区:`pgtable` 供 `startup_32()` 构建 4 GiB 恒等映射,`top_pgtable` 供 `configure_5level_paging()` 切换 4/5 级页表 | `arch/x86/boot/compressed/head_64.S:537`、`:543` |
| `early_top_pgt` | 内核最初加载到 CR3 的顶层页表,仅含内核高端映射与少量恒等映射 | `arch/x86/kernel/head_64.S:603` |
| `early_dynamic_pgts` | 早期按需分配的下级页表页(`EARLY_DYNAMIC_PAGE_TABLES` 个) | `arch/x86/kernel/head_64.S:610` |
| `init_top_pgt` | 最终使用的内核顶层页表,在 `x86_64_start_kernel()` 中接管 | `arch/x86/kernel/head_64.S:619` |
| `initial_code` | 间接跳转目标,固定指向 `x86_64_start_kernel` | `arch/x86/kernel/head_64.S:479` |

几个贯穿全程的寄存器约定值得单独记住:

- **`%esi` / `%rsi`**:实模式阶段指向 `boot_params`;保护模式跳转时由 `protected_mode_jump()` 的第二个参数(`%edx`)转入 `%esi`;解压阶段保存在 `%r15`;进入内核后仍由 `%rsi` 传给 `x86_64_start_kernel(char *real_mode_data)`。
- **`%rbp`**:解压后内核的起始物理地址(对齐到 `BP_kernel_alignment`),也是 `extract_kernel()` 的 `output` 参数。
- **`%ebx`**:压缩内核搬迁后的基址(`%rbp + BP_init_size - rva(_end)`),`.Lrelocated` 及其后的代码都以 `%rbx` 为基准、用 `rva()` 相对寻址。

## 3. 核心流程

### 3.1 bzImage 的组成

bzImage 由两段拼接而成(`arch/x86/boot/Makefile:62-66`):

```text
cmd_image = (dd if=setup.bin bs=4k conv=sync status=none; cat vmlinux.bin) > bzImage
```

- **`setup.bin`**:实模式 setup 代码,由 `arch/x86/boot/setup.ld` 链接,文件头就是 `struct setup_header`。`setup_sects` 在链接脚本里按 4 KiB 向上取整后除以 512 得到。
- **`vmlinux.bin`**:`arch/x86/boot/compressed/vmlinux` 经 `objcopy -O binary` 得到的纯二进制,即"压缩内核 + 解压代码"。

按 `Documentation/arch/x86/boot.rst` 的约定,bootloader 把实模式部分载入低地址内存(传统布局为 `0x90000`,协议 2.02 起可放在 `0x10000` 以上的任意位置),把保护模式内核载入 `0x100000`(`code32_start` 默认值),然后跳到**实模式代码起始 + 0x20 个段落(即 +0x200 字节)**处。

### 3.2 总体调用链

```mermaid
flowchart TD
    A["bootloader 按 boot protocol 装载"] --> B["arch/x86/boot/header.S:547 start_of_setup"]
    B --> C["arch/x86/boot/main.c:133 main"]
    C --> D["arch/x86/boot/pm.c:103 go_to_protected_mode"]
    D --> E["arch/x86/boot/pmjump.S:24 protected_mode_jump"]
    E --> F["arch/x86/boot/compressed/head_64.S:82 startup_32"]
    F --> G["arch/x86/boot/compressed/head_64.S:282 startup_64"]
    G --> H["arch/x86/boot/compressed/head_64.S:449 .Lrelocated"]
    H --> I["arch/x86/boot/compressed/misc.c:407 extract_kernel"]
    I --> J["arch/x86/kernel/head_64.S:38 startup_64"]
    J --> K["arch/x86/kernel/head_64.S:198 common_startup_64"]
    K --> L["arch/x86/kernel/head64.c:222 x86_64_start_kernel"]
    L --> M["init/main.c:1000 start_kernel"]
    M --> N["arch/x86/kernel/setup.c:884 setup_arch"]
```

### 3.3 执行环境切换一览

| 阶段 | 入口 | 模式 | 关键状态 | 使用的页表 |
| ---- | ---- | ---- | -------- | ---------- |
| 实模式 | `arch/x86/boot/header.S:547(start_of_setup)` | 16 位实模式 | 关中断,`CS = DS + 0x20` | 无 |
| 保护模式 | `arch/x86/boot/pmjump.S:24(protected_mode_jump)` | 32 位保护模式 | `CR0.PE = 1`,分页关闭 | 无 |
| 长模式过渡 | `arch/x86/boot/compressed/head_64.S:82(startup_32)` | 32 位兼容模式 | `CR4.PAE = 1`、`EFER.LME = 1`、`CR0.PG = 1` | `pgtable`(4 GiB 恒等映射) |
| 解压 | `arch/x86/boot/compressed/head_64.S:282(startup_64)` | 64 位长模式 | `CS.L = 1` | `pgtable`,必要时 `top_pgtable` |
| 内核入口 | `arch/x86/kernel/head_64.S:38(startup_64)` | 64 位长模式 | 切到 `early_top_pgt` | `early_top_pgt` |
| C 初始化 | `arch/x86/kernel/head64.c:222(x86_64_start_kernel)` | 64 位长模式 | 进入时身份映射仍有效,`reset_early_page_tables()` 随后清除 | `early_top_pgt` → `init_top_pgt` |

## 4. 关键代码走读

### 4.1 实模式入口:`start_of_setup()`

`arch/x86/boot/header.S:547(start_of_setup)`

```c
start_of_setup:
	movw	%ds, %ax
	movw	%ax, %es        /* 强制 es = ds */
	cld
	/* ... 校验/重建 ss:sp ... */
2:
	andw	$~3, %dx
	jnz	3f
	movw	$0xfffc, %dx
3:
	movw	%ax, %ss
	movzwl	%dx, %esp
	sti
	/* 规范化 cs */
	pushw	%ds
	pushw	$6f
	lretw
6:
	cmpl	$0x5a5aaa55, setup_sig   /* header.S:588 */
	jne	setup_bad
	/* 清 bss */
	movw	$__bss_start, %di
	movw	$_end+3, %cx
	xorl	%eax, %eax
	subw	%di, %cx
	shrw	$2, %cx
	rep stosl
	calll	main                    /* header.S:600 */
```

要点:

- bootloader 进入时 `CS = DS + 0x20`,这里把 `CS` 规范化为与 `DS` 同基址,方便后面用 16 位寻址访问 `.header`、`.bstext` 等节。
- 若 `%ss` 与 `%ds` 不一致(老式 LILO 的行为),用 `heap_end_ptr` 或 `_end + STACK_SIZE` 重建栈。
- `setup_sig` 是 `.signature` 节里的魔数 `0x5a5aaa55`(`arch/x86/boot/setup.ld`),不匹配说明 setup 镜像损坏,走 `setup_bad` 打印 `"No setup signature found..."` 后 `die()` 停机。
- 清完 BSS 后调用 C 入口 `main()`,不再返回。

### 4.2 实模式 C 代码:`main()`

`arch/x86/boot/main.c:133(main)`

```c
void main(void)
{
	init_default_io_ops();

	/* First, copy the boot header into the "zeropage" */
	copy_boot_params();

	/* Initialize the early-boot console */
	console_init();
	if (cmdline_find_option_bool("debug"))
		puts("early console in setup code\n");

	/* End of heap check */
	init_heap();

	/* Make sure we have all the proper CPU support */
	if (validate_cpu()) {
		puts("Unable to boot - please use a kernel appropriate for your CPU.\n");
		die();
	}
	/* ... set_bios_mode / detect_memory / keyboard_init
	       query_ist / query_apm_bios / query_edd / set_video ... */
	go_to_protected_mode();
}
```

- `copy_boot_params()`(`arch/x86/boot/main.c:30`)把 `header.S` 里的 `hdr` 整块拷进 `boot_params.hdr`,并把老式命令行协议(`OLD_CL_MAGIC`)转换成 `cmd_line_ptr`。
- `validate_cpu()`(`arch/x86/boot/cpu.c:60`)检查 CPU 等级与必需特性,不满足直接 `die()`。
- `detect_memory()`(`arch/x86/boot/memory.c:116`)通过 BIOS `int 0x15` 的 `E820`/`E801`/`88` 三套接口依次探测内存布局,填入 `boot_params.e820_table`。
- `set_video()`(`arch/x86/boot/video.c:317`)建立早期显示模式。
- 这一段仍然是 16 位代码,所有指针都是 `段:偏移` 形式,`-mregparm=3` 让参数走 `EAX/EDX/ECX`。

### 4.3 进入保护模式:`go_to_protected_mode()`

`arch/x86/boot/pm.c:103(go_to_protected_mode)`

```c
void go_to_protected_mode(void)
{
	/* Hook before leaving real mode, also disables interrupts */
	realmode_switch_hook();

	/* Enable the A20 gate */
	if (enable_a20()) {
		puts("A20 gate not responding, unable to boot...\n");
		die();
	}

	/* Reset coprocessor (IGNNE#) */
	reset_coprocessor();

	/* Mask all interrupts in the PIC */
	mask_all_interrupts();

	/* Actual transition to protected mode... */
	setup_idt();
	setup_gdt();
	protected_mode_jump(boot_params.hdr.code32_start,
			    (u32)&boot_params + (ds() << 4));
}
```

- `setup_gdt()`(`arch/x86/boot/pm.c:65`)装载一个只有代码/数据/TSS 三个描述符的临时 GDT,基址为 0、界限 4 GiB。TSS 只是"为了让 Intel VT 高兴",并不真正使用。
- `setup_idt()`(`arch/x86/boot/pm.c:94`)装载一个空 IDT:此时任何中断/异常都会导致三重故障复位,等于显式声明"这个阶段不允许异常"。
- 真正的切换在汇编里:

`arch/x86/boot/pmjump.S:24(protected_mode_jump)`

```asm
SYM_FUNC_START_NOALIGN(protected_mode_jump)
	movl	%edx, %esi		# Pointer to boot_params table

	xorl	%ebx, %ebx
	movw	%cs, %bx
	shll	$4, %ebx
	addl	%ebx, 2f		/* 把 32 位入口地址补上 cs<<4 */
	jmp	1f			# Short jump to serialize on 386/486
1:
	movw	$__BOOT_DS, %cx
	movw	$__BOOT_TSS, %di

	movl	%cr0, %edx
	orb	$X86_CR0_PE, %dl	# Protected mode
	movl	%edx, %cr0

	/* Transition to 32-bit mode */
	.byte	0x66, 0xea		# ljmpl opcode
2:	.long	.Lin_pm32		# offset
	.word	__BOOT_CS		# segment
SYM_FUNC_END(protected_mode_jump)
```

要点:

- 由于 `-mregparm=3`,`entrypoint` 在 `%eax`、`bootparams` 在 `%edx`;函数把 `%edx` 挪到 `%esi`,正是为了满足 32 位入口的寄存器约定。
- 开启 `CR0.PE` 后必须立刻做一次**远跳转**(`ljmpl`)来加载新的 `CS` 并清空预取队列;跳转目标 `.Lin_pm32` 在 `.text32` 节中。
- `.Lin_pm32`(`arch/x86/boot/pmjump.S:49`)加载扁平数据段选择子、装载 `TR` 与空 `LDTR`,最后 `jmpl *%eax` 跳到 `code32_start`(默认 `0x100000`)。

### 4.4 32 位入口:`startup_32()`

`arch/x86/boot/compressed/head_64.S:82(startup_32)`

这是压缩内核(ZO)的 32 位入口,地址偏移固定为 0。

```asm
SYM_FUNC_START(startup_32)
	cld
	cli
	/* 用 call/pop 算出实际加载地址与链接地址之差 */
	leal	(BP_scratch+4)(%esi), %esp
	call	1f
1:	popl	%ebp
	subl	$ rva(1b), %ebp
	/* 装载带 64 位代码段的 GDT */
	leal	rva(gdt)(%ebp), %eax
	movl	%eax, 2(%eax)
	lgdt	(%eax)
	/* ... 重新加载 ds/es/fs/gs/ss,换栈,lretl 到 __KERNEL32_CS ... */
	/* 校验 CPU 是否支持 long mode */
	call	verify_cpu
	testl	%eax, %eax
	jnz	.Lno_longmode
	/* 计算解压目标地址到 %ebx */
	/* ... */
1:
	/* Enable PAE mode */
	movl	%cr4, %eax
	orl	$X86_CR4_PAE, %eax
	movl	%eax, %cr4
```

关键步骤:

1. **定位自身**。压缩内核是 PIE 链接的,运行地址未知,`call 1f; 1: popl %ebp` 得到实际地址,减去链接期偏移 `rva(1b)` 得到 delta。
2. **装载 GDT**(`arch/x86/boot/compressed/head_64.S:503-508`),其中 `__KERNEL32_CS`/`__KERNEL_CS`/`__KERNEL_DS` 供后续 `lretl`/`lretq` 使用。
3. **`verify_cpu()`**(`arch/x86/kernel/verify_cpu.S`)确认 CPU 支持 long mode,不支持则跳 `.Lno_longmode` 死循环。
4. **计算解压目标**:`%ebx = 对齐后的加载地址 + BP_init_size - rva(_end)`,即"把压缩内核搬到缓冲区末尾,为原地解压腾出空间"。
5. **建 4 GiB 恒等映射页表**:`pgtable` 中依次填 Level4(1 项)、Level3(4 项)、Level2(2048 项 × 2 MiB)。
6. **开 PAE、装载 CR3、置 `EFER.LME`、装载 TR**。
7. **开分页并跳入 64 位**:

```asm
	leal	rva(startup_64)(%ebp), %eax
	pushl	$__KERNEL_CS
	pushl	%eax

	/* Enter paged protected Mode, activating Long Mode */
	movl	$CR0_STATE, %eax
	movl	%eax, %cr0

	/* Jump from 32bit compatibility mode into 64bit mode. */
	lret
```

`CR0_STATE` 同时置位 `PE` 与 `PG`;此时 `EFER.LMA` 随 `PG` 生效而变 1,CPU 进入"长模式下的 32 位兼容模式",`lret` 加载 `CS.L = 1` 的 `__KERNEL_CS` 后才真正进入 64 位模式。

### 4.5 64 位入口与解压前准备:`startup_64()`

`arch/x86/boot/compressed/head_64.S:282(startup_64)`(位于 `.org 0x200`,是 64 位 boot protocol 的固定入口,不可移动)

```asm
	.code64
	.org 0x200
SYM_CODE_START(startup_64)
	cld
	cli
	/* 数据段清零 */
	xorl	%eax, %eax
	movl	%eax, %ds
	/* ... es/ss/fs/gs 同样清零 ... */
	/* 计算解压后内核的起始地址到 %rbp */
	/* 目标地址 = %rbp + BP_init_size - rva(_end) */
	movl	BP_init_size(%rsi), %ebx
	subl	$ rva(_end), %ebx
	addq	%rbp, %rbx
	/* 设置栈 */
	leaq	rva(boot_stack_end)(%rbx), %rsp
	/* 重新加载 GDT 与 CS */
	leaq	gdt64(%rip), %rax
	addq	%rax, 2(%rax)
	lgdt	(%rax)
	pushq	$__KERNEL_CS
	leaq	.Lon_kernel_cs(%rip), %rax
	pushq	%rax
	lretq
.Lon_kernel_cs:
	movq	%rsi, %r15          /* 保存 boot_params */
```

随后(`arch/x86/boot/compressed/head_64.S:380-445`):

- `load_stage1_idt()`(`arch/x86/boot/compressed/idt_64.c:31`)装载一个最小 IDT:仅在 `CONFIG_AMD_MEM_ENCRYPT` 下登记 `#VC`,其余向量均为空;
- `sev_enable()`(仅 `CONFIG_AMD_MEM_ENCRYPT`)处理 AMD SEV;
- 清空 `CR4` 中除 `PAE`/`MCE`/`LA57` 之外的位;
- `configure_5level_paging()`(`arch/x86/boot/compressed/pgtable_64.c:104`)按 CPUID 与 `no5lvl` 参数决定是否切到 5 级页表,必要时借低地址 trampoline 关分页再切换;
- 把压缩内核整体搬到缓冲区末尾(`rep movsq`),使"输入在尾部、输出在头部"的原地解压成为可能;
- 重载 GDT 后跳到搬运后的 `.Lrelocated`。

`.Lrelocated`(`arch/x86/boot/compressed/head_64.S:449`)继续:

```asm
	/* Clear BSS */
	xorl	%eax, %eax
	leaq    _bss(%rip), %rdi
	leaq    _ebss(%rip), %rcx
	subq	%rdi, %rcx
	shrq	$3, %rcx
	rep	stosq

	call	load_stage2_idt

	/* Pass boot_params to initialize_identity_maps() */
	movq	%r15, %rdi
	call	initialize_identity_maps

	movq	%r15, %rdi
	movq	%rbp, %rsi
	call	extract_kernel		/* returns kernel entry point in %rax */

	movq	%r15, %rsi
	jmp	*%rax
```

`initialize_identity_maps()`(`arch/x86/boot/compressed/ident_map_64.c:110`)把内核镜像、`boot_params`、命令行以及 `setup_data` 链表全部纳入恒等映射,保证解压后的内核在切换页表前仍能访问它们。它需要 `#PF` 处理程序来按需"调页"建立映射,这正是 `load_stage2_idt()`(`arch/x86/boot/compressed/idt_64.c:59`)在 `.Lrelocated` 开头登记 `#PF`/`#NMI` 的原因。

### 4.6 解压:`extract_kernel()`

`arch/x86/boot/compressed/misc.c:407(extract_kernel)`

```c
asmlinkage __visible void *extract_kernel(void *rmode, unsigned char *output)
{
	unsigned long virt_addr = LOAD_PHYSICAL_ADDR;
	memptr heap = (memptr)boot_heap;
	unsigned long needed_size;
	size_t entry_offset;

	/* Retain x86 boot parameters pointer passed from startup_32/64. */
	boot_params_ptr = rmode;

	/* Clear flags intended for solely in-kernel use. */
	boot_params_ptr->hdr.loadflags &= ~KASLR_FLAG;

	parse_mem_encrypt(&boot_params_ptr->hdr);

	sanitize_boot_params(boot_params_ptr);
	/* ... 显示参数、console_init()、get_rsdp_addr() ... */

	needed_size = max_t(unsigned long, output_len, kernel_total_size);
#ifdef CONFIG_X86_64
	needed_size = ALIGN(needed_size, MIN_KERNEL_ALIGN);
#endif
	/* ... debug_putaddr() ... */

	choose_random_location((unsigned long)input_data, input_len,
				(unsigned long *)&output,
				needed_size,
				&virt_addr);

	/* 校验 output / virt_addr 的对齐与范围 */
	/* ... */

	if (init_unaccepted_memory())
		accept_memory(__pa(output), needed_size);

	entry_offset = decompress_kernel(output, virt_addr, error);

	cleanup_exception_handling();

	return output + entry_offset;
}
```

流程说明:

1. `sanitize_boot_params()` 清理 bootloader 填错/过期的字段。
2. `choose_random_location()`(`arch/x86/boot/compressed/kaslr.c:864`)在开启 `CONFIG_RANDOMIZE_BASE` 且命令行没有 `nokaslr` 时,分别为物理地址和虚拟地址挑选随机值(物理随机范围可达 `MAXMEM`,虚拟随机范围在 `KERNEL_IMAGE_SIZE` 内);否则原样返回。
3. `decompress_kernel()`(`arch/x86/boot/compressed/misc.c:344`)依次完成:
   - `__decompress()`:按 `CONFIG_KERNEL_GZIP`/`..._ZSTD` 等选定的算法解压;
   - `parse_elf()`(`arch/x86/boot/compressed/misc.c:281`):把 ELF 的 `PT_LOAD` 段搬到 `p_paddr` 对应位置,返回 `e_entry - LOAD_PHYSICAL_ADDR`;
   - `handle_relocations()`(`arch/x86/boot/compressed/misc.c:198`):处理 `.relocs` 中的 32/64 位重定位。
4. 返回值 `output + entry_offset` 就是解压后内核的 `startup_64`,调用方 `jmp *%rax` 跳过去,同时 `%rsi` 仍指向 `boot_params`。

### 4.7 内核入口:`startup_64()` 与 `__startup_64()`

`arch/x86/kernel/head_64.S:38(startup_64)`

```asm
	__INIT
	.code64
SYM_CODE_START_NOALIGN(startup_64)
	/* %RSI 保存 boot_params 物理地址 */
	mov	%rsi, %r15

	/* Set up the stack for verify_cpu() */
	leaq	__top_init_kernel_stack(%rip), %rsp

	/* 清 GSBASE */
	movl	$MSR_GS_BASE, %ecx
	xorl	%eax, %eax
	xorl	%edx, %edx
	wrmsr

	call	__pi_startup_64_setup_gdt_idt

	/* Now switch to __KERNEL_CS so IRET works reliably */
	pushq	$__KERNEL_CS
	leaq	.Lon_kernel_cs(%rip), %rax
	pushq	%rax
	lretq
.Lon_kernel_cs:
	/* sme_enable / verify_cpu */
	/* 计算 p2v_offset */
	leaq	common_startup_64(%rip), %rdi
	subq	.Lcommon_startup_64(%rip), %rdi

	movq	%r15, %rsi
	call	__pi___startup_64

	leaq	early_top_pgt(%rip), %rcx
	addq	%rcx, %rax
	movq	%rax, %cr3

	/* Branch to the common startup code at its kernel virtual address */
	jmp	*.Lcommon_startup_64(%rip)
SYM_CODE_END(startup_64)
```

- `__pi_startup_64_setup_gdt_idt()`(`arch/x86/boot/startup/gdt_idt.c:49`)装载内核自己的 `gdt_page`,并安装 `bringup_idt_table`;带 `__pi_` 前缀是因为这段代码以 PIC 方式编译、可运行在恒等映射上。
- `__startup_64()`(`arch/x86/boot/startup/map_kernel.c:87`)是本阶段的核心:

```c
unsigned long __init __startup_64(unsigned long p2v_offset,
				  struct boot_params *bp)
{
	pmd_t (*early_pgts)[PTRS_PER_PMD] = rip_rel_ptr(early_dynamic_pgts);
	unsigned long physaddr = (unsigned long)rip_rel_ptr(_text);
	/* ... */
	la57 = check_la57_support();

	/* Is the address too large? */
	if (physaddr >> MAX_PHYSMEM_BITS)
		for (;;);

	phys_base = load_delta = __START_KERNEL_map + p2v_offset;
	if (load_delta & ~PMD_MASK)
		for (;;);

	va_text = physaddr - p2v_offset;
	va_end  = (unsigned long)rip_rel_ptr(_end) - p2v_offset;

	/* Include the SME encryption mask in the fixup value */
	load_delta += sme_get_me_mask();

	/* Fixup the physical addresses in the page table */
	pgd = rip_rel_ptr(early_top_pgt);
	pgd[pgd_index(__START_KERNEL_map)] += load_delta;
	/* ... level3/fixmap/level2 同理 ... */

	/* 建立 switchover 用的恒等映射 */
	/* ... */
	return sme_postprocess_startup(bp, pmd, p2v_offset);
}
```

它做了三件事:把静态页表项从链接地址修正到实际加载地址(`load_delta`)、在 `early_dynamic_pgts` 中建立覆盖内核镜像的恒等映射、处理 SME/SEV 加密掩码。返回值作为 CR3 的修饰位,由调用者写入 `CR3`。

随后 `jmp *common_startup_64` 跳到内核虚拟地址执行。

### 4.8 公共 CPU 初始化:`common_startup_64`

`arch/x86/kernel/head_64.S:198(common_startup_64)`

这段代码在 BSP 与每个 AP 上都会执行:

- 规整 `CR4`:只保留 `PAE`/`LA57`(以及 `MCE`),再统一置位 `PSE`、`PGE`;
- `CONFIG_SMP` 下读取 APIC ID(`X2APIC` 时用 MSR,否则读 MMIO),在 `cpuid_to_apicid[]` 中查出 CPU 号;查不到则释放 `trampoline_lock` 后 `hlt`;
- 从 `current_task` 取出该 CPU 的内核栈(`TASK_threadsp`),切换栈并释放 real-mode 保护;
- 装载 per-CPU 的 `gdt_page`,设置 `GSBASE`;
- `early_setup_idt()`(`arch/x86/kernel/head64.c:313`)安装正式的早期异常处理;
- 配置 `EFER`(`SCE`、`NX`)与 `CR0`;
- 最后 `callq *initial_code(%rip)`,`initial_code` 指向 `x86_64_start_kernel`(`arch/x86/kernel/head_64.S:418`、`:479`)。

### 4.9 第一个 C 函数:`x86_64_start_kernel()`

`arch/x86/kernel/head64.c:222(x86_64_start_kernel)`

```c
asmlinkage __visible void __init __noreturn x86_64_start_kernel(char * real_mode_data)
{
	/* 一组 BUILD_BUG_ON 校验内核映像/模块区布局 */
	cr4_init_shadow();

	/* Kill off the identity-map trampoline */
	reset_early_page_tables();

	if (pgtable_l5_enabled()) {
		page_offset_base	= __PAGE_OFFSET_BASE_L5;
		vmalloc_base		= __VMALLOC_BASE_L5;
		vmemmap_base		= __VMEMMAP_BASE_L5;
	}

	clear_bss();

	/* This needs to happen *before* kasan_early_init() ... */
	clear_page(init_top_pgt);

	sme_early_init();

	kasan_early_init();

	__native_tlb_flush_global(this_cpu_read(cpu_tlbstate.cr4));

	idt_setup_early_handler();

	/* Needed before cc_platform_has() can be used for TDX */
	tdx_early_init();

	copy_bootdata(__va(real_mode_data));

	/* Load microcode early on BSP. */
	load_ucode_bsp();

	/* set init_top_pgt kernel high mapping */
	init_top_pgt[511] = early_top_pgt[511];

	x86_64_start_reservations(real_mode_data);
}
```

- `reset_early_page_tables()`(`arch/x86/kernel/head64.c:71`)清掉 `early_top_pgt` 中的恒等映射,只保留最后一项内核高端映射,并重新写 `CR3`。
- `copy_bootdata()`(`arch/x86/kernel/head64.c:194`)把 bootloader 的 `boot_params` 与命令行拷到内核自己的 `boot_params` / `boot_command_line`,并 `sanitize_boot_params()`。
- `init_top_pgt[511] = early_top_pgt[511]` 把内核高端映射项交给最终页表。
- `x86_64_start_reservations()`(`arch/x86/kernel/head64.c:294`)处理 `hardware_subarch` 相关的平台早期初始化,然后调用 `start_kernel()`。

### 4.10 进入通用代码:`start_kernel()` 与 `setup_arch()`

`init/main.c:1000(start_kernel)` 是与体系结构无关的入口,其中第一个架构相关的调用是 `setup_arch(&command_line)`(`init/main.c:1022`)。

`arch/x86/kernel/setup.c:884(setup_arch)` 的主要步骤:

| 步骤 | 函数 | 作用 |
| ---- | ---- | ---- |
| 早期异常/陷阱 | `idt_setup_early_traps()`(`setup.c:948`)、`early_cpu_init()`(`setup.c:949`) | 装载早期 IDT,识别 BSP 的 CPU 型号与特性 |
| 解析启动参数 | `parse_boot_params()`(`setup.c:956`) | 处理 `setup_data` 链表、命令行 |
| 预留内存 | `early_reserve_memory()`(`setup.c:972`) | 在加入 memblock 之前保留 bootloader/固件数据 |
| 内存图 | `e820__memory_setup()`(`setup.c:975`) | 从 `boot_params.e820_table` 建立 `e820_table` |
| 早期参数 | `parse_early_param()`(`setup.c:989`) | 解析 `early_param` |
| 内存上限 | `e820__end_of_ram_pfn()`(`setup.c:1046`) | 计算 `max_pfn` |
| KASLR 内存布局 | `kernel_randomize_memory()`(`setup.c:1059`) | 随机化 `page_offset_base` 等基址 |
| memblock | `e820__memblock_setup()`(`setup.c:1089`) | 把 e820 导入 memblock |
| 建立直接映射 | `init_mem_mapping()`(`setup.c:1138`) | 建立 `max_pfn` 以内的直接映射页表 |
| 替换早期 IDT | `cpu_init_replace_early_idt()`(`setup.c:1145`) | 换成正式缺页处理程序 |
| 保留 initrd | `reserve_initrd()`(`setup.c:1185`) | 把 initrd 登记进 memblock |
| 页表初始化 | `x86_init.paging.pagetable_init()`(`setup.c:1215`) | x86_64 上即 `paging_init()`(`arch/x86/mm/init_64.c:833`) |
| KASAN | `kasan_init()`(`setup.c:1217`) | 建立 KASAN 影子映射 |
| SMP 配置 | `acpi_boot_init()`、`x86_init.mpparse.parse_smp_cfg()`(`setup.c:1241-1242`) | 解析 ACPI MADT / MPS,得到 CPU 与 APIC 信息 |

`setup_arch()` 返回后,`start_kernel()` 继续执行 `mm_core_init_early()`、`setup_per_cpu_areas()`、`sched_init()` 等通用初始化,最后 `rest_init()`(`init/main.c:694`)创建 `init`/`kthreadd` 并打开中断。

### 4.11 AP 启动

BSP 走完上述流程后,由 `smp_init()` 逐个启动 AP:

- `do_boot_cpu()`(`arch/x86/kernel/smpboot.c:1015`)把 `initial_code` 设为 `start_secondary`,并选择唤醒方式:优先 `apic->wakeup_secondary_cpu_64` 直接进 64 位,否则发 INIT-SIPI-SIPI 到 `trampoline_start`。
- 实模式 trampoline(`arch/x86/realmode/rm/trampoline_64.S`)先进入 `startup_64`(`:209`)或 `trampoline_start64`(`:214`),再跳到 `secondary_startup_64`(`arch/x86/kernel/head_64.S:147`)。
- `secondary_startup_64`(`arch/x86/kernel/head_64.S:147`)把 CR3 切到 `init_top_pgt`,从而离开 trampoline 页表的恒等映射,然后汇入 `common_startup_64`。
- 最终进入 `start_secondary()`(`arch/x86/kernel/smpboot.c:229`),调用 `cpu_startup_entry(CPUHP_AP_ONLINE_IDLE)`(`arch/x86/kernel/smpboot.c:312`)进入调度器。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 主要影响点 |
| ------------- | ---- | ---------- |
| `CONFIG_X86_64` | 64 位内核 | `header.S` 的 `XLF_KERNEL_64`;启用 `head_64.S` |
| `CONFIG_RELOCATABLE` | 可重定位内核 | `header.S` 的 `relocatable_kernel`;`head_64.S` 中与 `LOAD_PHYSICAL_ADDR` 的比较 |
| `CONFIG_PHYSICAL_START` | 默认加载物理地址 | `LOAD_PHYSICAL_ADDR`(默认 `0x1000000`) |
| `CONFIG_PHYSICAL_ALIGN` | 物理地址对齐要求 | `header.S` 的 `kernel_alignment`;`MIN_KERNEL_ALIGN` |
| `CONFIG_RANDOMIZE_BASE` | KASLR | `choose_random_location()`;可用 `nokaslr` 关闭 |
| `CONFIG_KERNEL_GZIP` / `_ZSTD` / … | 压缩算法 | `__decompress()` 的后端 |
| `CONFIG_EFI_STUB` | 内核自带 EFI 装载器入口 | `header.S` 的 PE 头与 `efi_pe_entry` |
| `CONFIG_AMD_MEM_ENCRYPT` | SME/SEV 内存加密 | `sme_enable()`、`sev_verify_cbit()`、`__startup_64()` 的加密掩码处理 |
| `CONFIG_SMP` | 多核启动 | `common_startup_64` 的 APIC ID → CPU 号;trampoline |
| `CONFIG_KEXEC_CORE` | kexec | `XLF_EFI_KEXEC` |
| `no5lvl`(内核命令行) | 关闭 5 级页表 | `configure_5level_paging()`(`arch/x86/boot/compressed/pgtable_64.c:104`) |

说明:本版本已经没有 `CONFIG_X86_5LEVEL`,是否启用 5 级页表完全由运行时 CPUID(leaf 7,`ECX` bit 16)和 `no5lvl` 参数决定(`arch/x86/boot/compressed/pgtable_64.c:122-130`),并在 `early_identify_cpu()`(`arch/x86/kernel/cpu/common.c:1821`)中通过 `setup_clear_cpu_cap(X86_FEATURE_LA57)` 固化(`arch/x86/kernel/cpu/common.c:1890`)。

## 6. 与其他模块的交互

- **内存管理**:`setup_arch()` 中的 `e820__memory_setup()` → `e820__memblock_setup()` → `init_mem_mapping()` → `paging_init()` 构成从固件内存图到直接映射的完整链条,后续由 `mm_core_init_early()`/`mem_init()` 接管。
- **中断与异常**:早期 IDT 依次为 `boot_idt`(解压阶段,`load_stage1_idt()`/`load_stage2_idt()`)→ `bringup_idt_table`(内核入口,`startup_64_setup_gdt_idt()`/`early_setup_idt()`)→ 装载 `early_idt_handler_array` 的 `idt_table`(`idt_setup_early_handler()`,缺页时按需建表)→ 正式 IDT(`idt_setup_early_traps()` 及之后)。
- **ACPI**:`setup_arch()` 调用 `acpi_boot_table_init()` 与 `acpi_boot_init()`,把 MADT 中的 CPU/APIC 信息交给 `parse_smp_cfg()`。
- **SMP/APIC**:`init_apic_mappings()`、`setup_local_APIC()` 与 `smp_init()` 共同完成 AP 启动;`trampoline` 代码位于 `arch/x86/realmode/`。
- **EFI**:`CONFIG_EFI_STUB` 时 `efi_pe_entry()`(`drivers/firmware/efi/libstub/x86-stub.c:1047`)在固件中直接构造 `boot_params` 并跳到 `startup_32`/`startup_64`,跳过实模式 setup 阶段。
- **微码**:`load_ucode_bsp()` 在 `x86_64_start_kernel()` 中尽早加载 BSP 微码。
- **KASAN**:`kasan_early_init()` 在 `clear_bss()` 之后、`copy_bootdata()` 之前运行,`kasan_init()` 在 `paging_init()` 之后完成。
- **调度**:`start_kernel()` → `sched_init()` → `rest_init()`,启动 `init` 任务。

## 7. 参考资料

- `Documentation/arch/x86/boot.rst` —— Linux/x86 boot protocol(内存布局、`setup_header` 字段、实模式入口约定)
- `Documentation/arch/x86/booting-dt.rst` —— 通过 `setup_data` 传递设备树的启动方式
- `Documentation/arch/x86/x86_64/5level-paging.rst` —— 5 级页表
- `Documentation/arch/x86/x86_64/uefi.rst` —— UEFI 启动
- 相关文档:[../README.md](../README.md)(架构文档索引)
