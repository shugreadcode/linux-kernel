# 00 arm64 启动流程

> **对应源码**:`arch/arm64/kernel/head.S`、`arch/arm64/kernel/pi/`、`arch/arm64/kernel/setup.c`、`arch/arm64/mm/mmu.c`、`arch/arm64/mm/init.c`、`arch/arm64/mm/proc.S`、`init/main.c`
> **内核版本**:v7.3.9

## 1. 概述

arm64 的启动路径比 x86 短得多:内核镜像 `Image` 本身就是可执行映像,没有自解压代码。bootloader 负责把 `Image` 放到 2 MiB 对齐的基址上、关闭 MMU 与 D-cache、把设备树 blob(dtb)的物理地址放进 `x0`,然后跳到镜像的第一条指令。内核自己完成"建立恒等映射 → 开 MMU → 重定位/KASLR → 建立内核映射 → 进入 `start_kernel()`"。

与 x86 相比的几个关键差异:

- **只有一次模式切换**:MMU 关 → MMU 开,不存在实模式/保护模式/长模式的多级跨越;
- **没有解压阶段**:压缩(`Image.gz`)由 bootloader 完成,未压缩的 `Image` 直接可用;
- **双异常等级入口**:CPU 可能以 EL1 或 EL2 进入,`init_kernel_el()` 统一处理,并决定后续是否走 VHE;
- **两套页表**:TTBR0 承担恒等映射(idmap),TTBR1 承担内核映射,由 `TCR_EL1` 的 T0SZ/T1SZ 切分地址空间;
- **早期 C 代码是 PI(position independent)的**:`arch/arm64/kernel/pi/` 下的代码以 `-fPIC` 编译,运行在恒等映射上,通过 `prel64`(`pi.h:9-20`)和 `va_offset` 参数把链接期地址换算成运行期地址;

本文以 AArch64(`arch/arm64`)为主线。32 位 ARM 在 `arch/arm/` 下,流程完全不同,不在本文范围内。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct arm64_image_header` | 镜像头,64 字节:`code0`/`code1`(可执行代码,EFI 下 `code0` 被替换为 `"MZ"`)、`text_offset`、`image_size`、`flags`、`magic`(`"ARM\x64"`)、PE 头偏移 | `arch/arm64/include/asm/image.h:44` |
| `boot_args[4]` | 进入内核时的 `x0`~`x3` 原始值 | `arch/arm64/kernel/setup.c:88` |
| `__fdt_pointer` | dtb 的物理地址,由 `preserve_boot_args()` 从 `x0` 保存 | `arch/arm64/kernel/setup.c:61` |
| `kimage_voffset` | 内核虚拟地址与物理地址之差 | `arch/arm64/kernel/head.S:235` |
| `__boot_cpu_mode` | 记录 BSP 是从 EL1 还是 EL2 进入 | `arch/arm64/kernel/head.S:419` |
| `init_idmap_pg_dir` | 最早的恒等映射页表(TTBR0),只覆盖 `_stext`~`_end`;链接符号为 `__pi_init_idmap_pg_dir`(PI 构建给符号加 `__pi_` 前缀) | `arch/arm64/kernel/vmlinux.lds.S:274` |
| `init_pg_dir` | 内核映射的工作副本,建好后整页拷到 `swapper_pg_dir`;链接符号为 `__pi_init_pg_dir` | `arch/arm64/kernel/vmlinux.lds.S:362` |
| `reserved_pg_dir` | 空页表,开 MMU 的瞬间作为 TTBR1,避免推测取指 | `arch/arm64/kernel/vmlinux.lds.S:243` |
| `swapper_pg_dir` | 内核正式页表(TTBR1) | `arch/arm64/kernel/vmlinux.lds.S:246` |
| `idmap_pg_dir` | 恒等映射页表(TTBR0),AP 启动、kexec、休眠恢复都复用它 | `arch/arm64/kernel/vmlinux.lds.S:235` |
| `struct cpu_operations` | AP 启动方法(PSCI、ACPI parking protocol、spin-table) | `arch/arm64/include/asm/cpu_ops.h:35` |

从进入内核到 `start_kernel()` 之间,三个被调用者保存的寄存器有固定用途(`arch/arm64/kernel/head.S:76-84`):

- **`x19`**:进入时 MMU 是否已经打开(只有 EFI stub 路径可能为真);
- **`x20`**:CPU 启动模式,`BOOT_CPU_MODE_EL1` 或 `BOOT_CPU_MODE_EL2`;
- **`x21`**:dtb 的物理地址。

## 3. 核心流程

### 3.1 镜像与入口

`arch/arm64/kernel/vmlinux.lds.S` 把 `.head.text` 放在镜像最前面(`_text` 即镜像起点),`.head.text` 里只有镜像头和一条跳转:

```asm
	__HEAD
	efi_signature_nop			// special NOP to identity as PE/COFF executable
	b	primary_entry			// branch to kernel start, magic
	.quad	0				// Image load offset from start of RAM, little-endian
	le64sym	_kernel_size_le			// Effective size of kernel image, little-endian
	le64sym	_kernel_flags_le		// Informative flags, little-endian
	/* ... 三个保留字段 ... */
	.ascii	ARM64_IMAGE_MAGIC		// Magic number
	.long	.Lpe_header_offset		// Offset to the PE header.

	__EFI_PE_HEADER
```

`primary_entry` 本身在 `.idmap.text` 中(`vmlinux.lds.S:109-113`),该节被链接到镜像内的只读区并 4 KiB 对齐,且被断言限制在 4 KiB 以内 —— 它必须能在 MMU 关闭、VA == PA 的环境下执行。

`Documentation/arch/arm64/booting.rst` 约定的入口条件:

- `x0` = dtb 的物理地址,`x1`~`x3` = 0;
- `PSTATE.DAIF` 全部屏蔽,CPU 处于非安全态的 EL1 或 EL2;
- MMU 关闭,D-cache 关闭,I-cache 可开可关;
- 镜像所在地址范围已 clean 到 PoC;
- `CNTFRQ`/`CNTVOFF` 已正确设置。

### 3.2 总体调用链

```mermaid
flowchart TD
    A["bootloader: MMU off, x0 = dtb PA"] --> B["arch/arm64/kernel/head.S:85 primary_entry"]
    B --> C["arch/arm64/kernel/head.S:134 record_mmu_state"]
    C --> D["arch/arm64/kernel/head.S:170 preserve_boot_args"]
    D --> E["arch/arm64/kernel/pi/map_range.c:91 create_init_idmap"]
    E --> F["arch/arm64/kernel/head.S:270 init_kernel_el"]
    F --> G["arch/arm64/mm/proc.S:518 __cpu_setup"]
    G --> H["arch/arm64/kernel/head.S:508 __primary_switch"]
    H --> I["arch/arm64/kernel/head.S:459 __enable_mmu"]
    I --> J["arch/arm64/kernel/pi/map_kernel.c:241 early_map_kernel"]
    J --> K["arch/arm64/kernel/head.S:220 __primary_switched"]
    K --> L["init/main.c:1000 start_kernel"]
    L --> M["arch/arm64/kernel/setup.c:281 setup_arch"]
```

### 3.3 阶段状态一览

| 阶段 | 入口 | MMU | TTBR0 / TTBR1 | 地址空间 |
| ---- | ---- | --- | ------------- | -------- |
| 汇编入口 | `head.S:85(primary_entry)` | 关 | 无效 | VA == PA |
| 初始恒等映射建好 | `map_range.c:91(create_init_idmap)` 之后 | 关 | 无效 | VA == PA |
| CPU 初始化 | `proc.S:518(__cpu_setup)` | 关 | 无效 | VA == PA |
| **MMU 打开** | `head.S:459(__enable_mmu)` | **开** | `init_idmap_pg_dir` / `reserved_pg_dir` | 仅恒等映射 |
| 内核映射建好 | `map_kernel.c:241(early_map_kernel)` | 开 | `init_idmap_pg_dir` / `init_pg_dir` | 恒等 + 内核映射 |
| 进入 C 世界 | `head.S:220(__primary_switched)` | 开 | 同上 | 已切到内核虚拟地址 |
| 建立 Linux 页表 | `mm/mmu.c:1474(paging_init)` | 开 | `idmap_pg_dir` / `swapper_pg_dir` | 完整内核映射 |

## 4. 关键代码走读

### 4.1 入口:`primary_entry()`

`arch/arm64/kernel/head.S:85(primary_entry)`

```asm
SYM_CODE_START(primary_entry)
	bl	record_mmu_state
	bl	preserve_boot_args

	adrp	x1, early_init_stack
	mov	sp, x1
	mov	x29, xzr
	adrp	x0, __pi_init_idmap_pg_dir
	mov	x1, xzr
	bl	__pi_create_init_idmap

	/*
	 * If the page tables have been populated with non-cacheable
	 * accesses (MMU disabled), invalidate those tables again to
	 * remove any speculatively loaded cache lines.
	 */
	cbnz	x19, 0f
	dmb     sy
	mov	x1, x0				// end of used region
	adrp    x0, __pi_init_idmap_pg_dir
	adr_l	x2, dcache_inval_poc
	blr	x2
	b	1f
0:	/* MMU 已开:把 idmap 代码 clean 到 PoC,以便关 MMU 后仍能执行 */
	...
1:	mov	x0, x19
	bl	init_kernel_el			// w0=cpu_boot_mode
	mov	x20, x0

	bl	__cpu_setup			// initialise processor
	b	__primary_switch
SYM_CODE_END(primary_entry)
```

要点:

1. **先建栈再建页表**。`early_init_stack` 是链接期预留的栈,此时还没有 C 环境,但 `create_init_idmap()` 已经是 C 函数。
2. **`create_init_idmap()` 只映射内核镜像本身**(`_stext`~`_end`),使用 `PAGE_KERNEL_ROX`/`PAGE_KERNEL` 权限,根层级由 `IDMAP_ROOT_LEVEL` 决定。
3. **缓存一致性**:若进入时 MMU 关闭,页表是不可缓存写入的,需要 `dc ivac` 清掉推测装入的缓存行;若 MMU 已开(EFI stub 路径),则要把 `.idmap.text` clean 到 PoC,因为关掉 MMU 后它仍要执行。
4. **`init_kernel_el()`** 统一 EL:返回 `BOOT_CPU_MODE_EL1`/`BOOT_CPU_MODE_EL2` 及上下文标志(如 `BOOT_CPU_FLAG_E2H`),存入 `x20`。
5. **`__cpu_setup()`**(`arch/arm64/mm/proc.S:518`)清 TLB、复位 `CPACR_EL1`/`MDSCR_EL1`、设置 `MAIR`/`TCR`/`TCR2`,使 CPU "准备好被打开 MMU"。

### 4.2 `record_mmu_state()` 与 `preserve_boot_args()`

`arch/arm64/kernel/head.S:134(record_mmu_state)`

```asm
SYM_CODE_START_LOCAL(record_mmu_state)
	mrs	x19, CurrentEL
	cmp	x19, #CurrentEL_EL2
	mrs	x19, sctlr_el1
	b.ne	0f
	mrs	x19, sctlr_el2
0:
CPU_LE( tbnz	x19, #SCTLR_ELx_EE_SHIFT, 1f	)
CPU_BE( tbz	x19, #SCTLR_ELx_EE_SHIFT, 1f	)
	tst	x19, #SCTLR_ELx_C		// Z := (C == 0)
	and	x19, x19, #SCTLR_ELx_M		// isolate M bit
	csel	x19, xzr, x19, eq		// clear x19 if Z
	ret

1:	/* 大小端不一致:翻转 EE 位并关掉 MMU */
	eor	x19, x19, #SCTLR_ELx_EE
	bic	x19, x19, #SCTLR_ELx_M
	b.ne	2f
	pre_disable_mmu_workaround
	msr	sctlr_el2, x19
	b	3f
2:	pre_disable_mmu_workaround
	msr	sctlr_el1, x19
3:	isb
	mov	x19, xzr
	ret
SYM_CODE_END(record_mmu_state)
```

- `x19` 最终只保留 `SCTLR_ELx_M`(MMU 是否开启),且仅当数据缓存也开着时才保留 —— 因为只有"MMU + D-cache 都开"才需要走 clean 而不是 invalidate。
- 若 bootloader 用相反的大小端进入,这里会翻转 `EE` 并关掉 MMU,保证后续访存字节序正确。

`arch/arm64/kernel/head.S:170(preserve_boot_args)`

```asm
SYM_CODE_START_LOCAL(preserve_boot_args)
	mov	x21, x0				// x21=FDT

	adr_l	x0, boot_args			// record the contents of
	stp	x21, x1, [x0]			// x0 .. x3 at kernel entry
	stp	x2, x3, [x0, #16]

	cbnz	x19, 0f				// skip cache invalidation if MMU is on
	dmb	sy				// needed before dc ivac with MMU off
	add	x1, x0, #0x20			// 4 x 8 bytes
	b	dcache_inval_poc		// tail call
0:	str_l   x19, mmu_enabled_at_boot, x0
	ret
SYM_CODE_END(preserve_boot_args)
```

- `x0`~`x3` 被原样存进 `boot_args[]`,供 `setup_arch()` 末尾检查 bootloader 是否遵守了协议(`x1`~`x3` 必须为 0)。
- dtb 指针存进 `x21`;MMU 关闭时,`boot_args` 所在缓存行需要 invalidate,否则可能读到旧数据。

### 4.3 建立初始恒等映射:`create_init_idmap()`

`arch/arm64/kernel/pi/map_range.c:91(create_init_idmap)`

```c
asmlinkage phys_addr_t __init create_init_idmap(pgd_t *pg_dir, ptval_t clrmask)
{
	phys_addr_t ptep = (phys_addr_t)pg_dir + PAGE_SIZE; /* MMU is off */
	pgprot_t text_prot = PAGE_KERNEL_ROX;
	pgprot_t data_prot = PAGE_KERNEL;

	pgprot_val(text_prot) &= ~clrmask;
	pgprot_val(data_prot) &= ~clrmask;

	/* MMU is off; pointer casts to phys_addr_t are safe */
	map_range(&ptep, (u64)_stext, (u64)__initdata_begin,
		  (phys_addr_t)_stext, text_prot, IDMAP_ROOT_LEVEL,
		  (pte_t *)pg_dir, false, 0);
	map_range(&ptep, (u64)__initdata_begin, (u64)_end,
		  (phys_addr_t)__initdata_begin, data_prot, IDMAP_ROOT_LEVEL,
		  (pte_t *)pg_dir, false, 0);

	return ptep;
}
```

- 页表页从 `pg_dir` 后面紧邻的内存里顺序分配(`ptep` 是"下一个空闲页表页"的游标),这就是 `__pi_init_idmap_pg_dir` 之后紧跟 `__pi_init_pg_end` 的原因。
- `map_range()`(`arch/arm64/kernel/pi/map_range.c:29`)按 `level` 递归,能合并成 block 描述符就用 block,否则建下一级表;`may_use_cont` 控制是否使用 contiguous 位。
- 只映射 `_stext`~`_end`,不映射 FDT —— FDT 的映射在 `early_map_kernel()` 里由 `map_fdt()` 完成。
- `clrmask` 用于 LPA2 场景清掉 `PTE_SHARED`(`remap_idmap_for_lpa2()`)。

### 4.4 异常等级统一:`init_kernel_el()`

`arch/arm64/kernel/head.S:270(init_kernel_el)`

```asm
SYM_FUNC_START(init_kernel_el)
	mrs	x1, CurrentEL
	cmp	x1, #CurrentEL_EL2
	b.eq	init_el2

SYM_INNER_LABEL(init_el1, SYM_L_LOCAL)
	mov_q	x0, INIT_SCTLR_EL1_MMU_OFF
	pre_disable_mmu_workaround
	msr	sctlr_el1, x0
	isb
	mov_q	x0, INIT_PSTATE_EL1
	msr	spsr_el1, x0
	msr	elr_el1, lr
	mov	w0, #BOOT_CPU_MODE_EL1
	eret

SYM_INNER_LABEL(init_el2, SYM_L_LOCAL)
	msr	elr_el2, lr
	/* ... 若以 EL2 + MMU 开进入,先把 HYP 代码 clean 到 PoC ... */
	init_el2_hcr	HCR_HOST_NVHE_FLAGS | HCR_ATA
	init_el2_state
	/* Hypervisor stub */
	adr_l	x0, __hyp_stub_vectors
	msr	vbar_el2, x0
	isb
	/* ... 设置 SCTLR_EL1(或 SCTLR_EL12)、spsr_el2 ... */
	mov	w0, #BOOT_CPU_MODE_EL2
	orr	x0, x0, x2
	eret
SYM_FUNC_END(init_kernel_el)
```

- 两条路径最终都通过 `eret` 回到调用者,区别只在返回值:`BOOT_CPU_MODE_EL1` 或 `BOOT_CPU_MODE_EL2`(后者可能附带 `BOOT_CPU_FLAG_E2H`)。
- 以 EL2 进入时会顺手装上 `__hyp_stub_vectors` 并配置 `HCR_EL2`,为后续 `finalise_el2()` 决定是否启用 VHE 做准备。
- 注意 `INIT_SCTLR_EL1_MMU_OFF` / `INIT_SCTLR_EL2_MMU_OFF`:无论原来 MMU 是否开着,这里都会把它关掉。

### 4.5 打开 MMU:`__primary_switch()` 与 `__enable_mmu()`

`arch/arm64/kernel/head.S:508(__primary_switch)`

```asm
SYM_FUNC_START_LOCAL(__primary_switch)
	adrp	x1, reserved_pg_dir
	adrp	x2, __pi_init_idmap_pg_dir
	bl	__enable_mmu

	adrp	x1, early_init_stack
	mov	sp, x1
	mov	x29, xzr
	mov	x0, x20				// pass the full boot status
	mov	x1, x21				// pass the FDT
	bl	__pi_early_map_kernel		// Map and relocate the kernel

	ldr	x8, =__primary_switched
	adrp	x0, KERNEL_START		// __pa(KERNEL_START)
	br	x8
SYM_FUNC_END(__primary_switch)
```

`arch/arm64/kernel/head.S:459(__enable_mmu)`

```asm
SYM_FUNC_START(__enable_mmu)
	mrs	x3, ID_AA64MMFR0_EL1
	ubfx	x3, x3, #ID_AA64MMFR0_EL1_TGRAN_SHIFT, 4
	cmp     x3, #ID_AA64MMFR0_EL1_TGRAN_SUPPORTED_MIN
	b.lt    __no_granule_support
	cmp     x3, #ID_AA64MMFR0_EL1_TGRAN_SUPPORTED_MAX
	b.gt    __no_granule_support
	phys_to_ttbr x2, x2
	msr	ttbr0_el1, x2			// load TTBR0
	load_ttbr1 x1, x1, x3

	set_sctlr_el1	x0

	ret
SYM_FUNC_END(__enable_mmu)
```

- `x0` 是 `__cpu_setup()` 返回的 `INIT_SCTLR_EL1_MMU_ON`(含 `M` 位),`x1` 是 TTBR1,`x2` 是 TTBR0。
- **先检查 granule 支持**(`ID_AA64MMFR0_EL1.TGRAN`),不支持就直接 `__no_granule_support` 停机,避免开 MMU 后无法取指。
- `reserved_pg_dir` 是全空的 TTBR1:此时内核映射还没建立,但 `TCR_EL1.T1SZ` 已经生效,CPU 可能会推测性走 TTBR1,给它一个全零表最安全。
- 开 MMU 的瞬间 `PC` 仍在 `.idmap.text` 里,而该段在 TTBR0 中是恒等映射的,所以执行流不会断。
- 开完 MMU 后立刻换到 `early_init_stack` 并调用 `early_map_kernel()`,之后 `br x8` 跳到 `__primary_switched` —— **这是第一次以内核虚拟地址执行**。

### 4.6 KASLR 与内核映射:`early_map_kernel()`

`arch/arm64/kernel/pi/map_kernel.c:241(early_map_kernel)`

```c
asmlinkage void __init early_map_kernel(u64 boot_status, phys_addr_t fdt)
{
	static char const chosen_str[] __initconst = "/chosen";
	u64 va_base, pa_base = (u64)&_text;
	u64 kaslr_offset = pa_base % MIN_KIMG_ALIGN;
	int root_level = 4 - CONFIG_PGTABLE_LEVELS;
	int va_bits = VA_BITS;
	int chosen;
	void *fdt_mapped = map_fdt(fdt);

	/* Clear BSS and the initial page tables */
	memset(__bss_start, 0, (char *)init_pg_end - (char *)__bss_start);

	/* Parse the command line for CPU feature overrides */
	chosen = fdt_path_offset(fdt_mapped, chosen_str);
	init_feature_override(boot_status, fdt_mapped, chosen);

	if (IS_ENABLED(CONFIG_ARM64_64K_PAGES) && !cpu_has_lva()) {
		va_bits = VA_BITS_MIN;
	} else if (IS_ENABLED(CONFIG_ARM64_LPA2) && !cpu_has_lpa2()) {
		va_bits = VA_BITS_MIN;
		root_level++;
	}

	if (va_bits > VA_BITS_MIN)
		sysreg_clear_set(tcr_el1, TCR_EL1_T1SZ_MASK, TCR_T1SZ(va_bits));

	if (IS_ENABLED(CONFIG_RANDOMIZE_BASE)) {
		u64 kaslr_seed = kaslr_early_init(fdt_mapped, chosen);

		if (kaslr_seed && kaslr_requires_kpti())
			arm64_use_ng_mappings = ng_mappings_allowed();

		kaslr_offset |= kaslr_seed & ~(MIN_KIMG_ALIGN - 1);
	}

	if (IS_ENABLED(CONFIG_ARM64_LPA2) && va_bits > VA_BITS_MIN)
		remap_idmap_for_lpa2();

	va_base = KIMAGE_VADDR + kaslr_offset;
	map_kernel(kaslr_offset, va_base - pa_base, root_level);
}
```

关键点:

1. **`map_fdt()`**(`map_kernel.c:200`)把 dtb 最多 2 MiB 映射进恒等映射,返回其虚拟地址(此时 VA == PA)。
2. **清 BSS**:此时 BSS 已经可写(数据段在 `create_init_idmap()` 里映射为 `PAGE_KERNEL`)。
3. **`init_feature_override()`**(`arch/arm64/kernel/pi/idreg-override.c:409`)解析 `/chosen` 里的 `arm64_sw.feature_override` 与命令行,用于在 CPU 特性检测之前打补丁。
4. **调整 `VA_BITS`**:64K 页且 CPU 不支持 LVA、或 LPA2 不可用时,退回 `VA_BITS_MIN` 并相应调整页表根层级。
5. **KASLR**:`kaslr_early_init()`(`arch/arm64/kernel/pi/kaslr_early.c:40`)从 dtb 的 `kaslr-seed` 或 `RNDR` 指令取种子,在 VMALLOC 区中间一半里挑一个偏移;物理地址的低 2 MiB 位来自实际加载地址,保证早期映射能用 2 MiB block。
6. **`map_kernel()`**(`map_kernel.c:39`)是核心:
   - 按段(`_text`~`_stext`、`_stext`~`_etext`、rodata、inittext、initdata、`_data`~`_end`)建立 `init_pg_dir`;
   - `idmap_cpu_replace_ttbr1()` 切到新 TTBR1;
   - 需要时先以可写映射执行 `relocate_kernel()`(`arch/arm64/kernel/pi/relocate.c:15`)应用 `R_AARCH64_RELATIVE` 与 RELR 重定位,再把代码段重映射为 ROX;
   - 最后把根表整页 `memcpy` 到 `swapper_pg_dir`,再切一次 TTBR1。

### 4.7 进入 C 世界:`__primary_switched()`

`arch/arm64/kernel/head.S:220(__primary_switched)`

```asm
SYM_FUNC_START_LOCAL(__primary_switched)
	adr_l	x4, init_task
	init_cpu_task x4, x5, x6

	adr_l	x8, vectors			// load VBAR_EL1 with virtual
	msr	vbar_el1, x8			// vector table address
	isb

	stp	x29, x30, [sp, #-16]!
	mov	x29, sp

	str_l	x21, __fdt_pointer, x5		// Save FDT pointer

	adrp	x4, _text			// Save the offset between
	sub	x4, x4, x0			// the kernel virtual and
	str_l	x4, kimage_voffset, x5		// physical mappings

	mov	x0, x20
	bl	set_cpu_boot_mode_flag

#if defined(CONFIG_KASAN_GENERIC) || defined(CONFIG_KASAN_SW_TAGS)
	bl	kasan_early_init
#endif
	mov	x0, x20
	bl	finalise_el2			// Prefer VHE if possible
	ldp	x29, x30, [sp], #16
	bl	start_kernel
	ASM_BUG()
SYM_FUNC_END(__primary_switched)
```

- `init_cpu_task` 宏(`head.S:195`)把 `sp_el0` 设为 `init_task`,在内核栈顶留出 `pt_regs` 空间并写入终结栈帧,加载 shadow call stack,设置 per-CPU 偏移。
- `vbar_el1` 指向正式的异常向量表 `vectors`,从这一刻起异常才可能被正常处理。
- `kimage_voffset = _text(虚拟) - __pa(KERNEL_START)`,是后续 `__pa()`/`__va()` 的基准。
- `set_cpu_boot_mode_flag()`(`head.S:418`)把 `x20` 写进 `__boot_cpu_mode`。
- `finalise_el2()` 决定是否留在 EL2 并启用 VHE;之后 `start_kernel()` 接管。

### 4.8 `setup_arch()`

`arch/arm64/kernel/setup.c:281(setup_arch)`

```c
void __init __no_sanitize_address setup_arch(char **cmdline_p)
{
	setup_initial_init_mm(_text, _etext, _edata, _end);

	*cmdline_p = boot_command_line;

	kaslr_init();

	early_fixmap_init();
	early_ioremap_init();

	setup_machine_fdt(__fdt_pointer);

	jump_label_init();
	parse_early_param();

	dynamic_scs_init();

	/* ... 打开 Debug/SError,关闭 IRQ/FIQ ... */
	local_daif_restore(DAIF_PROCCTX_NOIRQ);

	/* TTBR0 此时只用于恒等映射,指向零页避免推测取指 */
	cpu_uninstall_idmap();

	xen_early_init();
	efi_init();

	/* ... 非 EFI 启动时检查镜像对齐与 "Booted with MMU enabled" ... */

	arm64_memblock_init();

	paging_init();

	acpi_table_upgrade();
	acpi_boot_table_init();

	if (acpi_disabled)
		unflatten_device_tree();

	bootmem_init();

	kasan_init();

	request_standard_resources();

	if (acpi_disabled)
		psci_dt_init();
	else
		psci_acpi_init();

	arm64_rsi_init();

	init_bootcpu_ops();
	smp_init_cpus();
	smp_build_mpidr_hash();

	/* ... CONFIG_ARM64_SW_TTBR0_PAN 相关 ... */
}
```

| 步骤 | 函数 | 作用 |
| ---- | ---- | ---- |
| 设备树 | `setup_machine_fdt()`(`setup.c:170`) | 通过 fixmap 重映射 dtb,`early_init_dt_scan()` 解析 `/chosen`、`memory`、`reserved-memory` |
| 卸下恒等映射 | `cpu_uninstall_idmap()` | 让 TTBR0 指向 `reserved_pg_dir`,恒等映射不再使用 |
| memblock 初始化 | `arm64_memblock_init()`(`arch/arm64/mm/init.c:196`) | 计算线性映射区大小、`memstart_addr`、内存上限、initrd 保留 |
| 建立正式页表 | `paging_init()`(`arch/arm64/mm/mmu.c:1474`) | `map_mem()` + `create_idmap()` + `declare_kernel_vmas()` |
| 建立线性映射 | `map_mem()`(`arch/arm64/mm/mmu.c:1180`) | 遍历 memblock,把所有内存映射到 `PAGE_OFFSET` 起始的线性区 |
| 恢复 idmap | `create_idmap()`(`arch/arm64/mm/mmu.c:1447`) | 用 `idmap_pg_dir` 重建恒等映射,供 AP 启动 / kexec / 休眠使用 |
| 注册内核 VMA | `declare_kernel_vmas()`(`arch/arm64/mm/mmu.c:1429`) | 把内核各段登记进 VM 列表,供 `/proc/vmallocinfo` 等使用 |
| SMP 拓扑 | `smp_init_cpus()`(`arch/arm64/kernel/smp.c:740`) | 从 dtb/ACPI 收集 CPU 节点,建立 `cpu_logical_map` |

### 4.9 AP 启动

BSP 走完 `setup_arch()` → `rest_init()` → `smp_init()` 后,由 `cpu_up()` 逐个拉起 AP:

1. `smp_init_cpus()` 已把每个 CPU 的 `hwid`(MPIDR)记入 `cpu_logical_map`,并绑定了 `cpu_operations`。
2. `ops->cpu_boot()` 发起 PSCI `CPU_ON` 或写 spin-table / ACPI parking protocol,让 AP 从 `secondary_entry()` 或 `secondary_holding_pen()` 进入内核。
3. `arch/arm64/kernel/head.S:355(secondary_entry)`:

```asm
SYM_FUNC_START(secondary_entry)
	mov	x0, xzr
	bl	init_kernel_el			// w0=cpu_boot_mode
	b	secondary_startup
SYM_FUNC_END(secondary_entry)
```

4. `secondary_startup()`(`head.S:361`)做与 BSP 类似的事,但页表已经就绪:

```asm
SYM_FUNC_START_LOCAL(secondary_startup)
	mov	x20, x0				// preserve boot mode
	/* ... VA52 检查 ... */
	bl	__cpu_setup			// initialise processor
	adrp	x1, swapper_pg_dir
	adrp	x2, idmap_pg_dir
	bl	__enable_mmu
	ldr	x8, =__secondary_switched
	br	x8
SYM_FUNC_END(secondary_startup)
```

5. `__secondary_switched()`(`head.S:382`)取回自己的 `task_struct` 与内核栈,调用 `secondary_start_kernel()`(`arch/arm64/kernel/smp.c:197`),后者完成 `cpu_uninstall_idmap()`、能力检查、`cpuinfo` 记录、设置 online,最后 `cpu_startup_entry(CPUHP_AP_ONLINE_IDLE)`。

与 BSP 的区别:AP 直接用 `swapper_pg_dir`/`idmap_pg_dir`,不需要 `create_init_idmap()`,也不需要 KASLR。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 主要影响点 |
| ------------- | ---- | ---------- |
| `CONFIG_ARM64_4K_PAGES` / `_16K_PAGES` / `_64K_PAGES` | 页大小与段粒度 | `PAGE_SHIFT`、`TCR_EL1.TG0/TG1`、`IDMAP_ROOT_LEVEL` |
| `CONFIG_ARM64_VA_BITS_52` | 52 位虚拟地址 | `early_map_kernel()` 中的 `va_bits` 调整 |
| `CONFIG_ARM64_LPA2` | LPA2(52 位 PA) | `remap_idmap_for_lpa2()`、`TCR_EL1.DS` |
| `CONFIG_RELOCATABLE` | 可重定位内核 | `map_kernel()` 中的 `relocate_kernel()` 两遍映射 |
| `CONFIG_RANDOMIZE_BASE` | KASLR | `kaslr_early_init()`;可用 `nokaslr` 关闭 |
| `CONFIG_EFI` / `CONFIG_EFI_STUB` | EFI 启动 | 镜像头 PE 段、`efi_stub_entry`;此路径进入时 MMU 可能已开(`x19 != 0`) |
| `CONFIG_SMP` | 多核启动 | `secondary_entry`、`smp_init_cpus()`、`cpu_operations` |
| `CONFIG_ARM64_PTR_AUTH_KERNEL` / `CONFIG_ARM64_BTI_KERNEL` | 指针认证 / 分支目标识别 | `map_kernel()` 决定代码段是否可先写后改、是否置 `PTE_GP` |
| `CONFIG_UNWIND_PATCH_PAC_INTO_SCS` | 把 PAC 指令改写成 SCS | `scs_patch()`,需要先以可写方式映射代码 |
| `CONFIG_KASAN_GENERIC` / `CONFIG_KASAN_SW_TAGS` | KASAN | `kasan_early_init()` / `kasan_init()` |
| `CONFIG_CMDLINE_FORCE` / `CONFIG_CMDLINE_EXTEND` / `CONFIG_CMDLINE_FROM_BOOTLOADER` | 命令行来源 | `init_feature_override()` 之前的 `/chosen/bootargs` 处理 |
| `nokaslr` | 关闭 KASLR | `kaslr_early_init()` |

说明:本版本已没有 `CONFIG_ARM64_VHE`,是否使用 VHE 由运行时 `finalise_el2()` 检测决定。

## 6. 与其他模块的交互

- **设备树**:`setup_machine_fdt()` → `early_init_dt_scan()` 解析出的 `memory` 节点进入 memblock,`reserved-memory` 节点进入保留区;`unflatten_device_tree()` 在 `paging_init()` 之后展开整棵树。
- **内存管理**:`arm64_memblock_init()` → `paging_init()` → `map_mem()` 建立线性映射,`bootmem_init()` 交给伙伴系统。
- **异常处理**:`__primary_switched()` 装载 `vbar_el1` 之后,`entry.S` 中的向量表才开始工作;在此之前任何异常都会导致挂死。
- **固件接口**:`psci_dt_init()` / `psci_acpi_init()` 注册 PSCI,`arm64_rsi_init()` 处理 Realm Services Interface;二者都影响 AP 启动方式。
- **虚拟化**:`init_kernel_el()` 配置 `HCR_EL2`、`finalise_el2()` 决定是否留在 EL2;KVM 的 nVHE 代码在 `.hyp.text` 中,与主内核分开映射。
- **EFI**:`efi_init()` 解析 EFI 内存图与配置表;EFI stub 启动时 `handle_kernel_image()` 会按需重定位内核并安装 stub 页表,然后跳到 `code0` 继续正常流程。
- **调度**:`start_kernel()` → `sched_init()` → `rest_init()`。

## 7. 参考资料

- `Documentation/arch/arm64/booting.rst` —— AArch64 启动协议(镜像头、寄存器与系统寄存器要求)
- `Documentation/arch/arm64/memory.rst` —— arm64 虚拟地址空间布局
- `Documentation/arch/arm64/arm-acpi.rst` —— ARM64 上的 ACPI 启动
- `Documentation/arch/arm64/cpu-hotplug.rst` —— CPU 热插拔与 AP 启动
- 相关文档:[../README.md](../README.md)(架构文档索引)
