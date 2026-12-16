# 00 arm 启动流程

> **对应源码**:`arch/arm/boot/compressed/head.S`、`arch/arm/boot/compressed/misc.c`、`arch/arm/kernel/head.S`、`arch/arm/kernel/head-common.S`、`arch/arm/kernel/setup.c`、`arch/arm/mm/mmu.c`、`arch/arm/mm/init.c`、`init/main.c`
> **内核版本**:v7.3.9

## 1. 概述

32 位 ARM 的启动流程更接近 x86 而不是 arm64:内核通常以 `zImage` 形式发布,**自带解压代码**,bootloader 只负责把它载入内存并跳到镜像第一条指令。整条链路分三段:

1. **bootloader → zImage**:把 `zImage` 放进 RAM(推荐放在前 128 MiB 内),`r0 = 0`、`r1 = 机器号`、`r2 = ATAG 或 dtb 的物理地址`,跳到镜像开头;
2. **解压阶段**(`arch/arm/boot/compressed/`):确定解压目标地址、按需打开 cache、必要时把自己搬到不会覆盖解压结果的位置、解压、跳到内核的 `stext`;
3. **内核阶段**(`arch/arm/kernel/`):`stext` 查 CPU 类型 → 建 1 MiB 段页表 → 开 MMU → `__mmap_switched` 清 BSS、保存启动参数 → `start_kernel()` → `setup_arch()`。

与 arm64 相比的几个关键差异:

- **有解压阶段**:arm64 的 `Image` 是未压缩的,压缩由 bootloader 完成;
- **1 MiB 段映射为主**:非 LPAE 内核用 short descriptor,`__create_page_tables()` 直接以 1 MiB 为单位填表;
- **双启动协议**:既接受 ATAG(旧的 tag list),也接受 DTB;`r1` 是机器号,`r2` 是 ATAG/DTB 指针;
- **CPU 相关初始化靠查表**:入口先按 `MIDR` 在 `__proc_info_begin`~`__proc_info_end` 中找到 `struct proc_info_list`,再调用其中的初始化函数;
- **`swapper_pg_dir` 位置固定**:`KERNEL_RAM_VADDR - PG_DIR_SIZE`,由链接期决定。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct proc_info_list` | 每种 CPU 一份:匹配值/掩码、MMU 标志、IO MMU 标志、初始化函数指针、cache/tlb/user 操作表 | `arch/arm/include/asm/procinfo.h:26` |
| `struct machine_desc` | 每个 SoC/板级一份:机器号、名字、`map_io`/`init_irq`/`init_machine`/`smp` 等回调 | `arch/arm/include/asm/mach/arch.h:24` |
| `struct tag` / `ATAG_CORE` | 旧式启动参数链表,`ATAG_CORE` 值为 `0x54410001` | `arch/arm/include/uapi/asm/setup.h:147`、`:31` |
| `struct map_desc` | 一段"虚拟地址 + 物理地址 + 长度 + 内存类型"的映射描述 | `arch/arm/include/asm/mach/map.h:14` |
| `struct secondary_data` | 传给 AP 的 `pgdir`、`swapper_pg_dir`、`stack`、`task` | `arch/arm/include/asm/smp.h:52` |
| `swapper_pg_dir` | 内核页表,固定放在 `KERNEL_RAM_VADDR - PG_DIR_SIZE` | `arch/arm/kernel/head.S:47` |
| `kernel_sec_start` / `kernel_sec_end` | 内核镜像的物理起止地址,供 `paging_init()` 切分 lowmem 用 | `arch/arm/kernel/head.S:57` |
| `processor_id` / `__machine_arch_type` / `__atags_pointer` | 由 `__mmap_switched` 保存下来的 `r9`/`r1`/`r2` | `arch/arm/kernel/setup.c:79`、`:81`、`:86` |
| `cr_alignment` | CP15 控制寄存器的对齐设置,由 `entry-armv.S` 定义 | `arch/arm/kernel/entry-armv.S:1132` |

解压阶段与内核阶段之间的寄存器约定:

- **`r0`**:解压结束时被强制置 0;
- **`r1`**:机器号(`MACH_TYPE_xxx`),DT-only 平台传 `~0`;
- **`r2`**:ATAG 或 DTB 的物理地址;
- **`r4`**:解压后内核的执行地址(`zreladdr` + `TEXT_OFFSET`);
- **`r7`/`r8`**:解压过程中保存 `r1`/`r2`,最后由 `__enter_kernel` 还原。

## 3. 核心流程

### 3.1 zImage 的组成

`arch/arm/boot/compressed/Makefile` 把解压代码、`piggy.S`(压缩数据)和 `.table` 链接成 `arch/arm/boot/compressed/vmlinux`,再 `objcopy -O binary` 得到 `zImage`。镜像开头的 32 字节刻意填成 NOP:

```asm
start:
		__initial_nops
		.rept	5
		__nop
		.endr
#ifndef CONFIG_THUMB2_KERNEL
		__nop
#else
 AR_CLASS(	sub	pc, pc, #3	)	@ A/R: switch to Thumb2 mode
  M_CLASS(	nop.w			)	@ M: already in Thumb2 mode
		.thumb
#endif
		W(b)	1f

		.word	_magic_sig	@ Magic numbers to help the loader
		.word	_magic_start	@ absolute load/run zImage address
		.word	_magic_end	@ zImage end address
		.word	0x04030201	@ endianness flag
		.word	0x45454545	@ another magic number
		.word	_magic_table	@ additional data table
```

- 8 个 NOP(非 Thumb2 内核)是为了兼容那些"跳过 32 字节 a.out 头"的老 bootloader;
- `_magic_start`/`_magic_end` 记录 zImage 的绝对加载/结束地址,供 bootloader 校验;
- Thumb2 内核在这里用 `sub pc, pc, #3` 切到 Thumb 状态。

### 3.2 总体调用链

```mermaid
flowchart TD
    A["bootloader: r0=0, r1=机器号, r2=ATAG/DTB"] --> B["arch/arm/boot/compressed/head.S:188 start"]
    B --> C["arch/arm/boot/compressed/head.S:331 restart"]
    C --> D["arch/arm/boot/compressed/head.S:541 wont_overwrite"]
    D --> E["arch/arm/boot/compressed/misc.c:132 decompress_kernel"]
    E --> F["arch/arm/boot/compressed/head.S:1434 __enter_kernel"]
    F --> G["arch/arm/kernel/head.S:93 stext"]
    G --> H["arch/arm/kernel/head-common.S:178 __lookup_processor_type"]
    H --> I["arch/arm/kernel/head.S:187 __create_page_tables"]
    I --> J["arch/arm/kernel/head.S:468 __enable_mmu"]
    J --> K["arch/arm/kernel/head.S:509 __turn_mmu_on"]
    K --> L["arch/arm/kernel/head-common.S:77 __mmap_switched"]
    L --> M["init/main.c:1000 start_kernel"]
    M --> N["arch/arm/kernel/setup.c:1096 setup_arch"]
```

### 3.3 阶段状态一览

| 阶段 | 入口 | MMU | Cache | 页表 | 地址空间 |
| ---- | ---- | --- | ----- | ---- | -------- |
| zImage 入口 | `compressed/head.S:188(start)` | 关 | 关 | 无 | 仅物理地址 |
| 解压 | `compressed/misc.c:132(decompress_kernel)` | 关 | 开 | 临时恒等映射 | 仅物理地址 |
| 内核入口 | `kernel/head.S:93(stext)` | 关 | 关 | 无 | 仅物理地址 |
| 页表建好 | `kernel/head.S:187(__create_page_tables)` | 关 | 关 | `swapper_pg_dir` | 仅物理地址 |
| **MMU 打开** | `kernel/head.S:509(__turn_mmu_on)` | **开** | 开 | `swapper_pg_dir` | 恒等 + 内核映射 |
| 进入 C 世界 | `kernel/head-common.S:77(__mmap_switched)` | 开 | 开 | 同上 | 已切到内核虚拟地址 |
| 建立 Linux 页表 | `mm/mmu.c:1674(paging_init)` | 开 | 开 | `swapper_pg_dir` 重建 | 完整 lowmem 映射 |

## 4. 关键代码走读

### 4.1 解压入口:`start`

`arch/arm/boot/compressed/head.S:188(start)`

```asm
1:
 ARM_BE8(	setend	be		)	@ go BE8 if compiled for BE8
	 AR_CLASS(	mrs	r9, cpsr	)
#ifdef CONFIG_ARM_VIRT_EXT
		bl	__hyp_stub_install	@ get into SVC mode, reversibly
#endif
		mov	r7, r1			@ save architecture ID
		mov	r8, r2			@ save atags pointer

#ifndef CONFIG_CPU_V7M
		mrs	r2, cpsr		@ get current mode
		tst	r2, #3			@ not user?
		bne	not_angel
		mov	r0, #0x17		@ angel_SWIreason_EnterSVC
 ARM(		swi	0x123456	)	@ angel_SWI_ARM
 THUMB(		svc	0xab		)	@ angel_SWI_THUMB
not_angel:
		safe_svcmode_maskall r0
		msr	spsr_cxsf, r9		@ Save the CPU boot mode in SPSR
#endif
```

- `r7`/`r8` 保存 `r1`/`r2`,因为后面会大量使用 `r1`/`r2`;
- `safe_svcmode_maskall` 切到 SVC 模式并屏蔽 IRQ/FIQ;
- `spsr_cxsf` 记录进入时的模式,若原来在 HYP 模式,解压结束后要用 HVC 回去;
- `CONFIG_ARM_VIRT_EXT` 下先调 `__hyp_stub_install()`(`arch/arm/kernel/hyp-stub.S:74`)安装 HYP 向量,保证后面还能 HVC。

随后确定解压目标地址:

```asm
#ifdef CONFIG_AUTO_ZRELADDR
		mov	r0, pc
		and	r0, r0, #0xf8000000
		/* ... 用 DTB 校验 r0 ... */
		add	r4, r0, #TEXT_OFFSET
#else
		ldr	r4, =zreladdr
#endif
```

- `CONFIG_AUTO_ZRELADDR` 时用 `pc & 0xf8000000` 猜"物理内存起点",再加 `TEXT_OFFSET`;
- 否则用链接期符号 `zreladdr`(由 `arch/arm/boot/compressed/Makefile:110` 的 `--defsym` 提供)。

接着:

```asm
		mov	r0, pc
		cmp	r0, r4
		ldrcc	r0, .Lheadroom
		addcc	r0, r0, pc
		cmpcc	r4, r0
		orrcc	r4, r4, #1		@ remember we skipped cache_on
		blcs	cache_on

restart:	adr	r0, LC1
		ldr	sp, [r0]
		ldr	r6, [r0, #4]
		add	sp, sp, r0
		add	r6, r6, r0

		get_inflated_image_size	r9, r10, lr
```

- **`cache_on` 是否调用取决于是否会覆盖自己**:如果目标地址 `r4` 离当前代码太近(页目录会盖住自己),就先不开 cache,并在 `r4` 的最低位做标记;
- `restart` 是一个"可重入"的标号:搬迁之后会重新跳回这里;
- `get_inflated_image_size` 从压缩数据尾部读出解压后的大小,存入 `r9`。

### 4.2 自搬迁:`restart` → `wont_overwrite`

解压目标可能落在 zImage 自己身上,所以先判断:

```asm
		add	r10, r10, #16384
		cmp	r4, r10
		bhs	wont_overwrite
		add	r10, r4, r9
		adr	r9, wont_overwrite
		cmp	r10, r9
		bls	wont_overwrite
```

两个条件满足其一就不用搬:

- `r4 >= 本镜像末尾 + 16 KiB`(目标在自己上方);
- `r4 + 解压后长度 <= wont_overwrite`(解压结果不会盖到自己)。

否则从后往前把自己搬到解压结果之后:

```asm
		add	r10, r10, #((reloc_code_end - restart + 256) & ~255)
		bic	r10, r10, #255

		adr	r5, restart
		bic	r5, r5, #31
		/* ... HYP 模式下先调整 hyp 向量 ... */
		sub	r9, r6, r5		@ size to copy
		add	r9, r9, #31
		bic	r9, r9, #31
		add	r6, r9, r5
		add	r9, r9, r10

1:		ldmdb	r6!, {r0 - r3, r10 - r12, lr}
		cmp	r6, r5
		stmdb	r9!, {r0 - r3, r10 - r12, lr}
		bhi	1b

		sub	r6, r9, r6

		mov	r0, r9			@ start of relocated zImage
		add	r1, sp, r6		@ end of relocated zImage
		bl	cache_clean_flush

		badr	r0, restart
		add	r0, r0, r6
		mov	pc, r0
```

- 从高地址向低地址拷贝(`ldmdb`/`stmdb`),源和目的重叠时也安全;
- 拷完 `cache_clean_flush` 后跳到搬迁后的 `restart` 重新执行一遍前半段逻辑。

`wont_overwrite`(`arch/arm/boot/compressed/head.S:541`)接着做 GOT 重定位与清 BSS:

```asm
wont_overwrite:
		adr	r0, LC0
		ldmia	r0, {r1, r2, r3, r11, r12}
		sub	r0, r0, r1		@ calculate the delta offset
		/* ... 重定位 GOT、修正 BSS 指针 ... */
not_relocated:	mov	r0, #0
1:		str	r0, [r2], #4		@ clear bss
		/* ... */
		tst	r4, #1
		bic	r4, r4, #1
		blne	cache_on
```

### 4.3 解压与跳转:`decompress_kernel()` → `__enter_kernel`

`arch/arm/boot/compressed/misc.c:132(decompress_kernel)`

```c
decompress_kernel(unsigned long output_start, unsigned long free_mem_ptr_p,
		unsigned long free_mem_ptr_end_p,
		int arch_id)
{
	int ret;

	output_data		= (unsigned char *)output_start;
	free_mem_ptr		= free_mem_ptr_p;
	free_mem_end_ptr	= free_mem_ptr_end_p;
	__machine_arch_type	= arch_id;

	arch_decomp_setup();

	putstr("Uncompressing Linux...");
	ret = do_decompress(input_data, input_data_end - input_data,
			    output_data, error);
	if (ret)
		error("decompressor returned an error");
	else
		putstr(" done, booting the kernel.\n");
}
```

- 与 x86 不同,这里没有 ELF 解析和重定位步骤:arm32 的 `vmlinux` 在编译时就已经按 `zreladdr` 链接好,解压出来直接就能跑;
- `__machine_arch_type` 先存到解压代码的 BSS 里,后面 `__enter_kernel` 再通过 `r1` 传给内核。

解压完成后(`compressed/head.S:1434`):

```asm
		mov	r0, r4			@ start of inflated image
		add	r1, r1, r0		@ end of inflated image
		bl	cache_clean_flush
		bl	cache_off

#ifdef CONFIG_ARM_VIRT_EXT
		mrs	r0, spsr		@ Get saved CPU boot mode
		and	r0, r0, #MODE_MASK
		cmp	r0, #HYP_MODE		@ if not booted in HYP mode...
		bne	__enter_kernel		@ boot kernel directly

		adr_l	r0, __hyp_reentry_vectors
		bl	__hyp_set_vectors
		__HVC(0)			@ otherwise bounce to hyp mode
#else
		b	__enter_kernel
#endif

__enter_kernel:
		mov	r0, #0			@ must be 0
		mov	r1, r7			@ restore architecture number
		mov	r2, r8			@ restore atags pointer
 ARM(		mov	pc, r4		)	@ call kernel
 THUMB(		bx	r4		)	@ entry point is always ARM for A/R classes
```

- **`cache_clean_flush` + `cache_off`**:解压完必须把 D-cache 里的数据刷回内存,再关掉 cache,因为内核入口要求 `D-cache = off`;
- 若是从 HYP 模式进来的,要先把 HYP 向量恢复,再用 `HVC` 回到 HYP 模式跳内核(`__enter_kernel_from_hyp` 会关掉 HSCTLR 的 MMU/cache 位);
- 最终 `r0 = 0`、`r1 = 机器号`、`r2 = ATAG/DTB`,跳到 `r4`。

### 4.4 内核入口:`stext`

`arch/arm/kernel/head.S:93(stext)`

```asm
ENTRY(stext)
 ARM_BE8(setend	be )			@ ensure we are in BE8 mode

 THUMB(	badr	r9, 1f		)	@ Kernel is always entered in ARM.
 THUMB(	bx	r9		)	@ If this is a Thumb-2 kernel,
 THUMB(	.thumb			)	@ switch to Thumb now.
 THUMB(1:			)

#ifdef CONFIG_ARM_VIRT_EXT
	bl	__hyp_stub_install
#endif
	@ ensure svc mode and all interrupts masked
	safe_svcmode_maskall r9

	mrc	p15, 0, r9, c0, c0		@ get processor id
	bl	__lookup_processor_type		@ r5=procinfo r9=cpuid
	movs	r10, r5				@ invalid processor (r5=0)?
 THUMB( it	eq )		@ force fixup-able long branch encoding
	beq	__error_p			@ yes, error 'p'
```

- **先切到 ARM 状态**:内核统一用 ARM 指令集进入,Thumb-2 内核再自行切换;
- **`__lookup_processor_type()`**(`arch/arm/kernel/head-common.S:178`)用 `MIDR`(在 `r9` 里)去匹配 `__proc_info_begin`~`__proc_info_end` 之间的每一项:

```asm
__lookup_processor_type:
	adr_l	r5, __proc_info_begin
	adr_l	r6, __proc_info_end
1:	ldmia	r5, {r3, r4}			@ value, mask
	and	r4, r4, r9			@ mask wanted bits
	teq	r3, r4
	beq	2f
	add	r5, r5, #PROC_INFO_SZ		@ sizeof(proc_info_list)
	cmp	r5, r6
	blo	1b
	mov	r5, #0				@ unknown processor
2:	ret	lr
```

匹配不到就跳 `__error_p`(`head-common.S:208`),在 `CONFIG_DEBUG_LL` 下打印 `MIDR` 后死循环。

接着:

```asm
#ifdef CONFIG_ARM_LPAE
	mrc	p15, 0, r3, c0, c1, 4		@ read ID_MMFR0
	and	r3, r3, #0xf			@ extract VMSA support
	cmp	r3, #5				@ long-descriptor translation table format?
 THUMB( it	lo )
	blo	__error_lpae			@ only classic page table format
#endif

#ifndef CONFIG_XIP_KERNEL
	adr_l	r8, _text			@ __pa(_text)
	sub	r8, r8, #TEXT_OFFSET		@ PHYS_OFFSET
#else
	ldr	r8, =PLAT_PHYS_OFFSET		@ always constant in this case
#endif

	bl	__vet_atags
#ifdef CONFIG_SMP_ON_UP
	bl	__fixup_smp
#endif
#ifdef CONFIG_ARM_PATCH_PHYS_VIRT
	bl	__fixup_pv_table
#endif
	bl	__create_page_tables
```

- **LPAE 检查**:编译了 `CONFIG_ARM_LPAE` 但 CPU 不支持 long-descriptor 就直接报错;
- **`r8 = PHYS_OFFSET`**:由 `_text - TEXT_OFFSET` 算出,是后面建页表的基准;
- **`__vet_atags()`**(`head-common.S:43`)校验 `r2`:要求 4 字节对齐,且首字是 `ATAG_CORE` 或 DTB 魔数 `0xd00dfeed`,否则把 `r2` 置 0。

### 4.5 建页表:`__create_page_tables()`

`arch/arm/kernel/head.S:187(__create_page_tables)`

```asm
__create_page_tables:
	pgtbl	r4, r8				@ page table address

	/* Clear the swapper page table */
	mov	r0, r4
	mov	r3, #0
	add	r6, r0, #PG_DIR_SIZE
1:	str	r3, [r0], #4
	str	r3, [r0], #4
	str	r3, [r0], #4
	str	r3, [r0], #4
	teq	r0, r6
	bne	1b
```

- `pgtbl` 宏(`head.S:67-70`)展开为 `r4 = phys_offset + TEXT_OFFSET - PG_DIR_SIZE`,即 `swapper_pg_dir` 的物理地址;
- `PG_DIR_SIZE` 在非 LPAE 下是 `0x4000`(4 个 4 KiB 页),LPAE 下多一页放 PGD,为 `0x5000`。

然后建恒等映射:

```asm
	ldr	r7, [r10, #PROCINFO_MM_MMUFLAGS] @ mm_mmuflags

	/*
	 * Create identity mapping to cater for __enable_mmu.
	 * This identity mapping will be removed by paging_init().
	 */
	adr_l	r5, __turn_mmu_on		@ _pa(__turn_mmu_on)
	adr_l	r6, __turn_mmu_on_end		@ _pa(__turn_mmu_on_end)
	mov	r5, r5, lsr #SECTION_SHIFT
	mov	r6, r6, lsr #SECTION_SHIFT

1:	orr	r3, r7, r5, lsl #SECTION_SHIFT	@ flags + kernel base
	str	r3, [r4, r5, lsl #PMD_ENTRY_ORDER]	@ identity mapping
	cmp	r5, r6
	addlo	r5, r5, #1			@ next section
	blo	1b
```

- 只给 `__turn_mmu_on` 所在的 1 MiB 段建恒等映射 —— 因为开 MMU 的瞬间 PC 还在物理地址上;
- 这段映射会在 `paging_init()` 里被 `prepare_page_table()` 清掉。

接着映射内核本身:

```asm
	add	r0, r4, #KERNEL_OFFSET >> (SECTION_SHIFT - PMD_ENTRY_ORDER)
	ldr	r6, =(_end - 1)

	/* ... 保存 kernel_sec_start ... */
	orr	r3, r8, r7			@ Add the MMU flags
	add	r6, r4, r6, lsr #(SECTION_SHIFT - PMD_ENTRY_ORDER)
1:	str	r3, [r0], #1 << PMD_ENTRY_ORDER
	add	r3, r3, #1 << SECTION_SHIFT
	cmp	r0, r6
	bls	1b
	/* ... 保存 kernel_sec_end ... */
```

- 用 **1 MiB 段映射**(short descriptor 的 `SECTION` 项)把整个内核 `_text`~`_end` 映射到虚拟地址;
- `kernel_sec_start`/`kernel_sec_end` 记录内核的物理范围,`paging_init()` 里的 `map_lowmem()` 用它把内核从 lowmem 里"抠"出来单独映射。

最后映射启动参数:

```asm
	mov	r0, r2, lsr #SECTION_SHIFT
	cmp	r2, #0
	ldrne	r3, =FDT_FIXED_BASE >> (SECTION_SHIFT - PMD_ENTRY_ORDER)
	addne	r3, r3, r4
	orrne	r6, r7, r0, lsl #SECTION_SHIFT
	strne	r6, [r3], #1 << PMD_ENTRY_ORDER
	addne	r6, r6, #1 << SECTION_SHIFT
	strne	r6, [r3]
```

- 把 ATAG/DTB 所在地址映射到 `FDT_FIXED_BASE`,**映射两个连续段**,因为 blob 可能跨 1 MiB 边界。

### 4.6 开 MMU:`__enable_mmu` 与 `__turn_mmu_on`

`arch/arm/kernel/head.S:468(__enable_mmu)`

```asm
__enable_mmu:
#if defined(CONFIG_ALIGNMENT_TRAP) && __LINUX_ARM_ARCH__ < 6
	orr	r0, r0, #CR_A
#else
	bic	r0, r0, #CR_A
#endif
	/* ... 按配置清 CR_C / CR_Z / CR_I ... */
#ifdef CONFIG_ARM_LPAE
	mcrr	p15, 0, r4, r5, c2		@ load TTBR0
#else
	mov	r5, #DACR_INIT
	mcr	p15, 0, r5, c3, c0, 0		@ load domain access register
	mcr	p15, 0, r4, c2, c0, 0		@ load page table pointer
#endif
	b	__turn_mmu_on
ENDPROC(__enable_mmu)
```

- 非 LPAE 用 `c2,c0,0`(TTBR0)和 `c3,c0,0`(DACR);LPAE 用 `MCRR p15,0`(TTBR0 是 64 位);
- `DACR_INIT` 把所有 domain 设为 "client",由页表项里的 domain 字段决定权限。

`arch/arm/kernel/head.S:509(__turn_mmu_on)`

```asm
	.pushsection	.idmap.text, "ax"
ENTRY(__turn_mmu_on)
	mov	r0, r0
	instr_sync
	mcr	p15, 0, r0, c1, c0, 0		@ write control reg
	mrc	p15, 0, r3, c0, c0, 0		@ read id reg
	instr_sync
	mov	r3, r3
	mov	r3, r13
	ret	r3
__turn_mmu_on_end:
ENDPROC(__turn_mmu_on)
	.popsection
```

- 这段代码被放进 `.idmap.text`,并且在 `__create_page_tables()` 里被**恒等映射** —— 这是它能跨越"MMU 关 → 开"边界的唯一原因;
- `mcr p15,0,r0,c1,c0,0` 写 `SCTLR`,置位 `M` 的瞬间 MMU 生效,下一条指令的取指就必须走页表;
- `mrc` 读 ID 寄存器是为了强制串行化(确保写 `SCTLR` 完成);之后的 `mov r3,r3`、`instr_sync` 都是同一目的;
- `r13` 是在 `stext` 里预先算好的 `__mmap_switched` **虚拟地址**,`ret r3` 直接跳过去。

### 4.7 进入 C 世界:`__mmap_switched`

`arch/arm/kernel/head-common.S:77(__mmap_switched)`

```asm
__mmap_switched:
	mov	r7, r1			@ machine ID
	mov	r8, r2			@ atags/dtb pointer
	mov	r10, r0			@ cp15 control register

	adr	r4, __mmap_switched_data
	mov	fp, #0

	/* ... XIP 内核在这里把 .data 从 ROM 拷到 RAM ... */

   ARM(	ldmia	r4!, {r0, r1, sp} )
   THUMB(	ldmia	r4!, {r0, r1, r3} )
   THUMB(	mov	sp, r3 )
	sub	r2, r1, r0
	mov	r1, #0
	bl	__memset			@ clear .bss

	adr_l	r0, init_task			@ get swapper task_struct
	set_current r0, r1

	ldmia	r4, {r0, r1, r2, r3}
	str	r9, [r0]			@ Save processor ID
	str	r7, [r1]			@ Save machine type
	str	r8, [r2]			@ Save atags pointer
	cmp	r3, #0
	strne	r10, [r3]			@ Save control register values
#ifdef CONFIG_KASAN
	bl	kasan_early_init
#endif
	mov	lr, #0
	b	start_kernel
ENDPROC(__mmap_switched)
```

- `__mmap_switched_data`(`head-common.S:126`)是一张指针表:`__bss_start`/`__bss_stop`/`init_thread_union + THREAD_START_SP`,以及 `processor_id`/`__machine_arch_type`/`__atags_pointer`/`cr_alignment` 的地址;
- **清 BSS 之后才有可用的 C 环境**;
- `set_current r0, r1` 把 `init_task` 设为当前任务;
- `mov lr, #0` 是为了让 `start_kernel()` 不返回时回溯能识别为栈底;
- 这里已经是**内核虚拟地址**执行,因为 `__turn_mmu_on` 的 `ret r13` 跳的就是虚拟地址。

### 4.8 `setup_arch()`

`arch/arm/kernel/setup.c:1096(setup_arch)`

```c
void __init setup_arch(char **cmdline_p)
{
	const struct machine_desc *mdesc = NULL;
	void *atags_vaddr = NULL;

	if (__atags_pointer)
		atags_vaddr = FDT_VIRT_BASE(__atags_pointer);

	setup_processor();
	if (atags_vaddr) {
		mdesc = setup_machine_fdt(atags_vaddr);
		if (mdesc)
			memblock_reserve(__atags_pointer,
					 fdt_totalsize(atags_vaddr));
	}
	if (!mdesc)
		mdesc = setup_machine_tags(atags_vaddr, __machine_arch_type);
	if (!mdesc) {
		early_print("\nError: invalid dtb and unrecognized/unsupported machine ID\n");
		/* ... dump_machine_table() 不返回 ... */
	}

	machine_desc = mdesc;
	machine_name = mdesc->name;

	setup_initial_init_mm(_text, _etext, _edata, _end);

	strscpy(cmd_line, boot_command_line, COMMAND_LINE_SIZE);
	*cmdline_p = cmd_line;

	early_fixmap_init();
	early_ioremap_init();

	parse_early_param();

#ifdef CONFIG_MMU
	early_mm_init(mdesc);
#endif
	setup_dma_zone(mdesc);
	xen_early_init();
	arm_efi_init();

	adjust_lowmem_bounds();
	arm_memblock_init(mdesc);
	adjust_lowmem_bounds();

	early_ioremap_reset();

	paging_init(mdesc);
	kasan_init();
	request_standard_resources(mdesc);
	/* ... restart / unflatten_device_tree / SMP ... */
}
```

| 步骤 | 函数 | 作用 |
| ---- | ---- | ---- |
| CPU 信息 | `setup_processor()`(`setup.c:700`) | 再次按 `MIDR` 查表,填 `cpu_name`、`elf_hwcap`,调用 `cpu_init()` |
| 设备树 | `setup_machine_fdt()`(`arch/arm/kernel/devtree.c:192`) | 校验 DTB、按 `compatible` 匹配 `machine_desc`、`early_init_dt_scan_nodes()` |
| ATAG 回退 | `setup_machine_tags()`(`arch/arm/kernel/atags_parse.c:177`) | 无 DTB 时按 `r1` 机器号匹配,解析 ATAG,填 `boot_command_line` |
| 内存边界 | `adjust_lowmem_bounds()`(`arch/arm/mm/mmu.c:1104`) | 计算哪些内存能进 lowmem 线性映射 |
| memblock | `arm_memblock_init()`(`arch/arm/mm/init.c:180`) | 保留内核、initrd、平台预留区,`early_init_fdt_scan_reserved_mem()` |
| 页表 | `paging_init()`(`arch/arm/mm/mmu.c:1674`) | `prepare_page_table()` + `map_lowmem()` + `devicemaps_init()` |
| 设备树展开 | `unflatten_device_tree()`(`setup.c:1166`) | 把 DTB 展开成 `device_node` 树 |
| SMP | `smp_init_cpus()`(`setup.c:1178`) | 从 DTB 解析 CPU 节点,设置 `smp_ops` |

### 4.9 `paging_init()`:从 1 MiB 段到完整映射

`arch/arm/mm/mmu.c:1674(paging_init)`

```c
void __init paging_init(const struct machine_desc *mdesc)
{
#ifdef CONFIG_XIP_KERNEL
	kernel_sec_start = CONFIG_PHYS_OFFSET & SECTION_MASK;
	kernel_sec_end = round_up(__pa(_end), SECTION_SIZE);
#endif

	prepare_page_table();
	map_lowmem();
	memblock_set_current_limit(arm_lowmem_limit);
	/*
	 * After this point early_alloc(), i.e. the memblock allocator, can
	 * be used
	 */
	map_kernel();
	dma_contiguous_remap();
	early_fixmap_shutdown();
	devicemaps_init(mdesc);
	kmap_init();
	tcm_init();

	top_pmd = pmd_off_k(0xffff0000);

	bootmem_init();
}
```

- **`prepare_page_table()`**:把 `__create_page_tables()` 建的粗粒度映射全部清零,从头开始建;
- **`map_lowmem()`**(`mmu.c:1396`):遍历 memblock,把 lowmem 线性映射到 `PAGE_OFFSET` 起始的虚拟区;注释里画了 6 种"内核与内存区间相对位置"的情况,把内核所在区域单独切出来;
- **`map_kernel()`**:把内核镜像本身映射为细粒度(可写/可执行分离),配合 `CONFIG_STRICT_KERNEL_RWX`;
- **`devicemaps_init()`**(`mmu.c:1285`):建立 IO 映射、`vectors` 映射,调用 `mdesc->map_io()`;
- **`kmap_init()`**:建立 highmem 的 `kmap` 区;
- **`tcm_init()`**:建立 TCM(紧耦合内存)映射;
- **`bootmem_init()`**(`arch/arm/mm/init.c:202`):交给伙伴系统。

### 4.10 AP 启动

1. `smp_init_cpus()`(`arch/arm/kernel/smp.c:184`)调用 `smp_ops.smp_init_cpus()`,从 DTB 解析出的 CPU 节点建立 `cpu_logical_map`;
2. `__cpu_up()`(`arch/arm/kernel/smp.c:131`)填好 `secondary_data`:

```c
	secondary_data.stack = task_stack_page(idle) + THREAD_START_SP;
#ifdef CONFIG_MMU
	secondary_data.pgdir = virt_to_phys(idmap_pgd);
	secondary_data.swapper_pg_dir = get_arch_pgd(swapper_pg_dir);
#endif
	secondary_data.task = idle;
	sync_cache_w(&secondary_data);
```

3. `smp_ops.smp_boot_secondary()` 发起 PSCI `CPU_ON` 或平台特定的启动方式,让 AP 跳到 `secondary_startup`;
4. `arch/arm/kernel/head.S:388(secondary_startup)`:

```asm
ENTRY(secondary_startup)
	/* ... 切 SVC 模式、按 MIDR 查 proc_info ... */
	adr_l	r3, secondary_data
	mov_l	r12, __secondary_switched
	ldrd	r4, r5, [r3, #0]		@ get secondary_data.pgdir
	ldr	r8, [r3, #8]			@ get secondary_data.swapper_pg_dir
	badr	lr, __enable_mmu		@ return address
	mov	r13, r12			@ __secondary_switched address
	ldr	r12, [r10, #PROCINFO_INITFUNC]
	add	r12, r12, r10			@ initialise processor
	ret	r12
ENDPROC(secondary_startup)
```

- 与 BSP 的区别:页表来自 `secondary_data`,不需要 `__create_page_tables()`;
- `r13` 直接是 `__secondary_switched` 的虚拟地址,`__enable_mmu` 返回后就跳过去。

5. `__secondary_switched`(`head.S:434`)取回自己的栈和 task,调用 `secondary_start_kernel()`(`arch/arm/kernel/smp.c:401`),后者 `cpu_switch_mm()` 切到 `init_mm`、`cpu_init()`、`notify_cpu_starting()`,最后进入调度器。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 主要影响点 |
| ------------- | ---- | ---------- |
| `CONFIG_AUTO_ZRELADDR` | 解压时自动推算物理内存起点 | `compressed/head.S` 中 `pc & 0xf8000000`;关闭时用 `zreladdr` |
| `CONFIG_ZBOOT_ROM` | zImage 可在 ROM 中直接运行 | 搬迁逻辑、GOT 重定位方式 |
| `CONFIG_ARM_APPENDED_DTB` | DTB 追加在 zImage 之后 | `compressed/head.S` 的 `dtb_check_done` 分支 |
| `CONFIG_ARM_ATAG_DTB_COMPAT` | 把 ATAG 折叠进 DTB | 解压阶段的 `atags_to_fdt()` |
| `CONFIG_ARM_LPAE` | long-descriptor 页表(40 位 PA) | `PG_DIR_SIZE`、`__enable_mmu` 的 `MCRR`、`early_paging_init()` |
| `CONFIG_XIP_KERNEL` | 内核在 ROM 中执行 | `.data` 拷贝、`kernel_sec_start/end` 的赋值方式 |
| `CONFIG_ARM_PATCH_PHYS_VIRT` | 运行时修补 `__pa`/`__va` | `__fixup_pv_table()` |
| `CONFIG_SMP_ON_UP` | 单核系统也能跑 SMP 内核 | `__fixup_smp()` |
| `CONFIG_ARM_VIRT_EXT` | 支持虚拟化扩展(HYP 模式) | `__hyp_stub_install`、解压结束时的 `HVC` |
| `CONFIG_STRICT_KERNEL_RWX` | 内核段 W^X | `map_kernel()` 的细粒度映射 |
| `CONFIG_HIGHMEM` | highmem 支持 | `map_lowmem()` 的上界、`kmap_init()` |
| `CONFIG_VMSPLIT_3G` / `_2G` / `_1G` | 用户/内核地址空间划分 | `PAGE_OFFSET`、`VMALLOC_END` |

说明:arm32 的 `PAGE_OFFSET` 由 `CONFIG_PAGE_OFFSET` 决定(`arch/arm/Kconfig:1048`),`VMSPLIT_*` 只是它的预设;与 arm64/x86 不同,arm32 的 `swapper_pg_dir` 位置在链接期就固定为 `KERNEL_RAM_VADDR - PG_DIR_SIZE`(`arch/arm/kernel/head.S:47`)。

## 6. 与其他模块的交互

- **设备树**:`setup_machine_fdt()` → `early_init_dt_scan_nodes()` 取出 `/chosen`、`memory`;`unflatten_device_tree()` 在 `paging_init()` 之后展开;`arm_dt_init_cpu_maps()` 从 `cpus` 节点建 `cpu_logical_map`。
- **ATAG**:`setup_machine_tags()` → `parse_tags()`(`arch/arm/kernel/atags_parse.c`)通过 `__tagtable` 宏注册的解析函数处理 `ATAG_MEM`(调用 `arm_add_memory()`)、`ATAG_CMDLINE`、`ATAG_INITRD2` 等。
- **内存管理**:`arm_memblock_init()` → `paging_init()` → `bootmem_init()`;`adjust_lowmem_bounds()` 决定多少物理内存能进线性映射。
- **中断与异常**:`__mmap_switched` 之后 `start_kernel()` 里的 `early_trap_init()` 才把向量表(`vectors`)装到 `VBAR`;在此之前任何异常都会跳到未初始化的向量。
- **PSCI**:`psci_dt_init()` 注册 PSCI 操作,`smp_set_ops(&psci_smp_ops)` 让 AP 启动走固件接口。
- **虚拟化**:`CONFIG_ARM_VIRT_EXT` 下 `__hyp_stub_install()` 建立 HYP 向量,解压结束时用 `HVC` 回到 HYP 模式;KVM 的 HYP 代码在 `.hyp.text`。
- **EFI**:`efi_enter_kernel()`(`arch/arm/boot/compressed/head.S:1452`)是 EFI stub 的入口。它把 `r4` 设为镜像基址(MMU 关闭时置最低位作为标记)、`r7 = 0xFFFFFFFF`、`r8` = DTB 指针,然后直接跳到解压代码的 `wont_overwrite`,后续与普通 zImage 完全相同。若固件以 HYP 模式 + MMU 开进入,`__enter_kernel_from_hyp` 会先关掉 HSCTLR 的 MMU/cache 位再跳内核。
- **调度**:`start_kernel()` → `sched_init()` → `rest_init()`。

## 7. 参考资料

- `Documentation/arch/arm/booting.rst` —— ARM Linux 启动协议(ATAG、机器号、寄存器要求)
- `Documentation/arch/arm/memory.rst` —— arm32 虚拟内存布局与 `PAGE_OFFSET`
- `Documentation/arch/arm/porting.rst` —— 移植到新平台(如何写 `machine_desc`)
- `Documentation/arch/arm/setup.rst` —— `machine_desc` 与启动参数
- `Documentation/arch/arm/firmware.rst` —— 固件接口(PSCI、SCPI 等)
- 相关文档:[../README.md](../README.md)(架构文档索引)
