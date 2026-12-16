# 00 riscv 启动流程

> **对应源码**:`arch/riscv/kernel/head.S`、`arch/riscv/kernel/setup.c`、`arch/riscv/kernel/smpboot.c`、`arch/riscv/kernel/sbi.c`、`arch/riscv/mm/init.c`、`arch/riscv/kernel/pi/`、`init/main.c`
> **内核版本**:v7.3.9

## 1. 概述

RISC-V 内核镜像 `Image` 是未压缩的可执行映像,bootloader(或 SBI 固件之后的下一级)把它放到 PMD 对齐的地址上、保证 `satp = 0`(MMU 关闭)、`a0` = 当前 hart 的 hartid、`a1` = 设备树 blob 的物理地址,然后跳到镜像第一条指令。内核自己完成"建立早期页表 → 开 MMU → 建立完整线性映射 → 进入 `start_kernel()`"。

几个与 x86/arm64 明显不同的地方:

- **没有压缩、没有自解压**:与 arm64 一样,压缩由 bootloader 完成;
- **`satp` 两次切换**:`early_pg_dir`(仅内核 + FDT)→ `trampoline_pg_dir`(过渡)→ `swapper_pg_dir`(完整);
- **页表级别运行时决定**:sv39 / sv48 / sv57 由 CPU 能力、dtb 的 `mmu-type` 和命令行 `no4lvl`/`no5lvl` 共同决定(`set_satp_mode()`);
- **`pt_ops` 间接层**:早期(MMU 关)和后期(MMU 开)的页表页分配/访问方式不同,通过 `struct pt_alloc_ops` 切换;
- **S 模式与 M 模式双路径**:`CONFIG_RISCV_M_MODE` 下没有 SBI,hartid 从 `mhartid` 读,还要配置 PMP;
- **两种 AP 启动方式**:`CONFIG_RISCV_BOOT_SPINWAIT`(hart 抢彩票)与 SBI HSM 扩展。

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct riscv_image_header` | 镜像头 64 字节:`code0`/`code1`、`text_offset`、`image_size`、`flags`、`version`、`magic`(`"RISCV\0\0\0"`)、`magic2`(`"RSC\x05"`)、PE 头偏移 | `arch/riscv/include/asm/image.h:53` |
| `struct kernel_mapping` | 内核映射的核心描述:`virt_addr`、`phys_addr`、`size`、`va_pa_offset`(线性映射偏移)、`va_kernel_pa_offset` | `arch/riscv/include/asm/page.h:95` |
| `kernel_map` | 全局的 `struct kernel_mapping` 实例 | `arch/riscv/include/asm/page.h:107` |
| `satp_mode` | 当前页表模式:`SATP_MODE_39`/`_48`/`_57`(非 64 位时为 `SATP_MODE_32`) | `arch/riscv/mm/init.c:48` |
| `early_pg_dir` | 最早的内核页表,只映射内核与 FDT | `arch/riscv/mm/init.c:355` |
| `trampoline_pg_dir` | 过渡页表,只映射内核所在的第一个 superpage | `arch/riscv/mm/init.c:352` |
| `swapper_pg_dir` | 内核正式页表 | `arch/riscv/mm/init.c:351` |
| `struct pt_alloc_ops` | 页表页分配与访问的操作集合(early / fixmap / late 三套) | `arch/riscv/include/asm/pgtable.h:147` |
| `boot_cpu_hartid` | 启动 CPU 的 hartid | `arch/riscv/kernel/smpboot.c` |
| `hart_lottery` | `RISCV_BOOT_SPINWAIT` 下决定哪个 hart 走主启动流程的原子计数器 | `arch/riscv/kernel/head.S` |
| `struct sbi_hart_boot_data` | 通过 SBI HSM 传给 AP 的 `task_ptr`/`stack_ptr` | `arch/riscv/include/asm/cpu_ops_sbi.h` |

进入内核到 `start_kernel()` 之间几个关键寄存器/变量的用途:

- **`a0`**:hartid(由固件提供;M 模式下从 `mhartid` 读),最终存入 `boot_cpu_hartid`;
- **`a1`**:dtb 的物理地址,传给 `setup_vm()`;
- **`tp`**:指向 `init_task`,`load_global_pointer` 之后作为 TLS 基址;
- **`sp`**:`init_thread_union + THREAD_SIZE - PT_SIZE_ON_STACK`,即 init 任务内核栈顶留出 `pt_regs` 空间。

## 3. 核心流程

### 3.1 镜像与入口

`arch/riscv/kernel/head.S:20-69` 定义了镜像头和第一条指令:

```asm
__HEAD
SYM_CODE_START(_start)
#ifdef CONFIG_EFI
	/*
	 * This instruction decodes to "MZ" ASCII required by UEFI.
	 */
	c.li s4,-13
	j _start_kernel
#else
	/* jump to start kernel */
	j _start_kernel
	/* reserved */
	.word 0
#endif
	.balign 8
	/* ... text_offset(2MB/4MB)、image_size、flags、version ... */
	.ascii RISCV_IMAGE_MAGIC
	.balign 4
	.ascii RISCV_IMAGE_MAGIC2
#ifdef CONFIG_EFI
	.word pe_head_start - _start
pe_head_start:
	__EFI_PE_HEADER
#else
	.word 0
#endif
```

- `code0` 在 EFI 构建下是 `c.li s4,-13`,其机器码恰好是 `"MZ"`;非 EFI 构建下直接 `j _start_kernel`。
- `text_offset` 在 S 模式 64 位下是 2 MiB,M 模式下是 0,32 位下是 4 MiB —— 与"内核必须放在 PMD 边界"的要求一致。
- `magic2`(`"RSC\x05"`)的位置与 arm64 的 `magic` 字段对齐,便于 bootloader 用同一套逻辑识别两种镜像。

`Documentation/arch/riscv/boot.rst` 约定的入口条件:

- `a0` = hartid,`a1` = dtb 物理地址;
- `satp = 0`,即 MMU 关闭;
- 内核放在 PMD 对齐的物理地址上(rv64 为 2 MiB,rv32 为 4 MiB);
- 固件保留的内存必须在 dtb 中正确标记。

### 3.2 总体调用链

```mermaid
flowchart TD
    A["bootloader: satp=0, a0=hartid, a1=dtb"] --> B["arch/riscv/kernel/head.S:21 _start"]
    B --> C["arch/riscv/kernel/head.S:210 _start_kernel"]
    C --> D["arch/riscv/mm/init.c:1039 setup_vm"]
    D --> E["arch/riscv/mm/init.c:833 set_satp_mode"]
    E --> F["arch/riscv/kernel/head.S:74 relocate_enable_mmu"]
    F --> G["arch/riscv/kernel/head.S:196 .Lsetup_trap_vector"]
    G --> H["init/main.c:1000 start_kernel"]
    H --> I["arch/riscv/kernel/setup.c:309 setup_arch"]
    I --> J["arch/riscv/mm/init.c:1347 paging_init"]
    J --> K["arch/riscv/mm/init.c:1262 setup_vm_final"]
```

### 3.3 阶段状态一览

| 阶段 | 入口 | MMU | `satp` 指向 | 可访问范围 |
| ---- | ---- | --- | ----------- | ---------- |
| 汇编入口 | `head.S:21(_start)` | 关 | 无效 | 仅物理地址 |
| 早期页表建好 | `mm/init.c:1039(setup_vm)` 之后 | 关 | 无效 | 仅物理地址 |
| **MMU 打开** | `head.S:74(relocate_enable_mmu)` | **开** | `early_pg_dir` | 内核 + FDT |
| 正式页表 | `mm/init.c:1262(setup_vm_final)` | 开 | `swapper_pg_dir` | 完整线性映射 |

## 4. 关键代码走读

### 4.1 入口:`_start` → `_start_kernel`

`arch/riscv/kernel/head.S:21(_start)` 只有一条跳转,真正的工作从 `_start_kernel` 开始。

`arch/riscv/kernel/head.S:210(_start_kernel)`

```asm
SYM_CODE_START(_start_kernel)
	/* Mask all interrupts */
	csrw CSR_IE, zero
	csrw CSR_IP, zero

#ifdef CONFIG_RISCV_M_MODE
	/* flush the instruction cache */
	fence.i
	/* Reset all registers except ra, a0, a1 */
	call reset_regs
	/* ... 配置 PMP 允许访问全部内存 ... */
	csrr a0, CSR_MHARTID
#else
	/* Enable time CSR */
	li t0, 0x2
	csrw CSR_SCOUNTEREN, t0
#endif

	/* Load the global pointer */
	load_global_pointer

	/* Disable FPU & VECTOR to detect illegal usage in kernel space */
	li t0, SR_FS_VS
	csrc CSR_STATUS, t0
	/* ... */
```

要点:

- **先关中断**:`ie` 与 `ip` 清零,避免在异常向量表装好之前被打断。
- **M 模式额外工作**:`fence.i`、`reset_regs()`(`head.S:360`)把除 `ra`/`a0`/`a1` 外的寄存器清零,并配置 `pmpaddr0`/`pmpcfg0` 为全空间可读写执行。
- **hartid 来源**:S 模式由固件通过 `a0` 传入;M 模式没有固件,直接 `csrr a0, mhartid`。
- **`load_global_pointer`**:把 `gp` 设为 `__global_pointer$`,之后链接器 relaxation 依赖它。
- **`csrc CSR_STATUS, SR_FS_VS`**:关闭 FPU 与向量单元,内核态非法使用浮点会触发非法指令异常而不是静默执行。

### 4.2 彩票与 BSS:`CONFIG_RISCV_BOOT_SPINWAIT`

`arch/riscv/kernel/head.S:258-282`

```asm
#ifdef CONFIG_RISCV_BOOT_SPINWAIT
	li t0, CONFIG_NR_CPUS
	blt a0, t0, .Lgood_cores
	tail .Lsecondary_park
.Lgood_cores:
	/* The lottery system is only required for spinwait booting method */
	la a3, hart_lottery
	li a2, 1
	amoadd.w a3, a2, (a3)
	bnez a3, .Lsecondary_start
#endif

	/* Clear BSS for flat non-ELF images */
	la a3, __bss_start
	la a4, __bss_stop
	ble a4, a3, .Lclear_bss_done
.Lclear_bss:
	REG_S zero, (a3)
	add a3, a3, RISCV_SZPTR
	blt a3, a4, .Lclear_bss
.Lclear_bss_done:
	la a2, boot_cpu_hartid
	REG_S a0, (a2)
```

- **spinwait 模式**下所有 hart 同时进入内核,用 `hart_lottery` 的原子加决定谁中标:返回 0 的那个继续主流程,其余跳到 `.Lsecondary_start` 等待。
- **非 spinwait 模式**(使用 SBI HSM)不会编入这段,只有被 `HART_START` 拉起的 hart 才会从 `secondary_start_sbi` 进入。
- BSS 必须在任何 C 代码之前清零;`boot_cpu_hartid` 记录主 hart,供 SMP 代码判断当前是不是 boot CPU。

### 4.3 建立早期页表:`setup_vm()`

`arch/riscv/mm/init.c:1039(setup_vm)`

```c
asmlinkage void __init setup_vm(uintptr_t dtb_pa)
{
	pmd_t __maybe_unused fix_bmap_spmd, fix_bmap_epmd;

#ifdef CONFIG_RANDOMIZE_BASE
	if (!__pi_set_nokaslr_from_cmdline(dtb_pa)) {
		u64 kaslr_seed = __pi_get_kaslr_seed_zkr(dtb_pa);
		u32 kernel_size = (uintptr_t)(&_end) - (uintptr_t)(&_start);
		u32 nr_pos;

		if (kaslr_seed == 0)
			kaslr_seed = __pi_get_kaslr_seed(dtb_pa);
		/* 受限于早期页表只有一个 PUD,且必须 PMD 对齐 */
		nr_pos = (PUD_SIZE - kernel_size) / PMD_SIZE;
		kernel_map.virt_offset = (kaslr_seed % nr_pos) * PMD_SIZE;
	}
#endif

	kernel_map.virt_addr = KERNEL_LINK_ADDR + kernel_map.virt_offset;
	kernel_map.phys_addr = (uintptr_t)(&_start);
	kernel_map.size = (uintptr_t)(&_end) - kernel_map.phys_addr;
	kernel_map.va_kernel_pa_offset = kernel_map.virt_addr - kernel_map.phys_addr;

#if defined(CONFIG_64BIT)
	set_satp_mode(dtb_pa);
	set_mmap_rnd_bits_max();
#endif

	/* ... 32 位下先算 va_pa_offset;64 位推迟到 setup_bootmem() ... */

	memory_limit = KERN_VIRT_SIZE;
	BUG_ON((PAGE_OFFSET % PGDIR_SIZE) != 0);
	BUG_ON((kernel_map.phys_addr % PMD_SIZE) != 0);
	/* ... 64 位地址空间上限检查 ... */

#ifdef CONFIG_RELOCATABLE
	if (IS_ENABLED(CONFIG_64BIT))
		BUG_ON(PUD_SIZE - (kernel_map.virt_addr & (PUD_SIZE - 1)) < kernel_map.size);
	relocate_kernel();
#endif

	apply_early_boot_alternatives();
	pt_ops_set_early();
	/* ... fixmap 页表、trampoline 页表 ... */
	create_kernel_page_table(early_pg_dir, true);
	create_fdt_early_page_table(__fix_to_virt(FIX_FDT), dtb_pa);
	/* ... 检查 BTMAP 是否跨 PMD ... */
	pt_ops_set_fixmap();
}
```

关键点:

1. **KASLR**:从 dtb 的 `kaslr-seed` 或 Zkr (`__pi_get_kaslr_seed_zkr`) 取种子;随机偏移限制在一个 PUD 内且按 PMD 对齐,因为早期页表只有一层 PUD。
2. **`set_satp_mode()`**(`mm/init.c:833`):先按命令行(`no4lvl`/`no5lvl`)与 dtb 的 `mmu-type` 取上限,再在 `early_pg_dir` 里建好 1:1 映射并写入 `satp`,读回看硬件是否保留了该模式,从而确定 sv39/sv48/sv57。
3. **`relocate_kernel()`**(`mm/init.c:313`):`CONFIG_RELOCATABLE` 下应用 `R_RISCV_RELATIVE` 重定位,跳过 vdso 符号。
4. **`apply_early_boot_alternatives()`**:根据已知的 ISA 扩展提前打补丁。
5. **`pt_ops_set_early()`**:MMU 关闭时页表页只能按物理地址访问,`pt_ops` 指向"直接把物理地址当虚拟地址用"的实现;`pt_ops_set_fixmap()` 之后改为通过 fixmap 访问。
6. **`create_kernel_page_table(early_pg_dir, true)`**(`mm/init.c:916`)按 2 MiB(PMD)粒度映射整个内核;`create_fdt_early_page_table()`(`mm/init.c:934`)把 dtb 映射到 `FIX_FDT`。

### 4.4 打开 MMU:`relocate_enable_mmu`

`arch/riscv/kernel/head.S:74(relocate_enable_mmu)`

```asm
	.align 2
	.global relocate_enable_mmu
relocate_enable_mmu:
	/* Relocate return address */
	la a1, kernel_map
	REG_L a1, KERNEL_MAP_VIRT_ADDR(a1)
	la a2, _start
	sub a1, a1, a2
	add ra, ra, a1

	/* Point stvec to virtual address of instruction after satp write */
	la a2, 1f
	add a2, a2, a1
	csrw CSR_TVEC, a2

	/* Compute satp for kernel page tables, but don't load it yet */
	srl a2, a0, PAGE_SHIFT
	la a1, satp_mode
	REG_L a1, 0(a1)
	or a2, a2, a1

	/*
	 * Load trampoline page directory, which will cause us to trap to
	 * stvec if VA != PA, or simply fall through if VA == PA.
	 */
	la a0, trampoline_pg_dir
	srl a0, a0, PAGE_SHIFT
	or a0, a0, a1
	sfence.vma
	csrw CSR_SATP, a0
.align 2
1:
	/* Set trap vector to spin forever to help debug */
	la a0, .Lsecondary_park
	csrw CSR_TVEC, a0

	/* Reload the global pointer */
	load_global_pointer

	/*
	 * Switch to kernel page tables.
	 */
	csrw CSR_SATP, a2
	sfence.vma
	ret
```

这是 riscv 启动中最精巧的一段:

1. **先把返回地址换算成虚拟地址**(`ra += kernel_map.virt_addr - _start`),否则 `ret` 会跳回物理地址。
2. **把 `stvec` 指向 `1:` 的虚拟地址**:写 `satp` 之后,如果 VA != PA,当前 PC 的下一次取指就会 fault,trap 到 `stvec`,正好落在 `1:`。
3. **先装 `trampoline_pg_dir`**:它只映射内核所在的第一个 superpage,足以让"写 `satp` 的那条指令之后"继续执行。
4. **再装 `early_pg_dir`**(`a2`):此时 PC 已经是虚拟地址,可以安全切到完整页表。
5. **两次 `sfence.vma`**:分别在两次 `satp` 写入之后,保证 TLB 里没有旧翻译。

如果 VA == PA(例如没有 KASLR 且链接地址等于加载地址),第 3 步不会触发 trap,代码会顺序落到 `1:`,两种情况都收敛到同一条路径。

### 4.5 进入 C 世界:`.Lsetup_trap_vector` 与 `start_kernel`

`arch/riscv/kernel/head.S:303-328`

```asm
	call .Lsetup_trap_vector
	/* Restore C environment */
	la tp, init_task
	la sp, init_thread_union + THREAD_SIZE
	addi sp, sp, -PT_SIZE_ON_STACK
	/* ... RISCV_USER_CFI 相关 ... */
	scs_load_current

#ifdef CONFIG_KASAN
	call kasan_early_init
#endif
	/* Start the kernel */
	call soc_early_init
	tail start_kernel
```

- **`.Lsetup_trap_vector`**(`head.S:196`)把 `stvec` 设为 `handle_exception`,并把 `CSR_SCRATCH` 清零 —— 异常向量据此判断当前在内核态。
- **恢复 C 环境**:`tp = init_task`、`sp` 指向 init 任务栈顶减去 `pt_regs` 大小。
- **`soc_early_init()`**:SoC 级别的早期初始化钩子。
- **`tail start_kernel`**:尾调用进入通用启动流程。

### 4.6 `setup_arch()`

`arch/riscv/kernel/setup.c:309(setup_arch)`

```c
void __init setup_arch(char **cmdline_p)
{
	parse_dtb();
	setup_initial_init_mm(_stext, _etext, _edata, _end);

	*cmdline_p = boot_command_line;

	early_ioremap_setup();
	sbi_init();
	jump_label_init();
	parse_early_param();

	efi_init();
	paging_init();

	acpi_table_upgrade();
	acpi_boot_table_init();

	if (acpi_disabled) {
		unflatten_device_tree();
	}

	misc_mem_init();
	init_resources();

#ifdef CONFIG_KASAN
	kasan_init();
#endif

#ifdef CONFIG_SMP
	setup_smp();
#endif
	/* ... ISA / hwcap / 缓存块大小 / 自旋锁初始化 ... */
	riscv_clear_hypervisor_csr();
}
```

| 步骤 | 函数 | 作用 |
| ---- | ---- | ---- |
| 解析 dtb | `parse_dtb()`(`setup.c:255`) | 用 `early_init_dt_scan()` 扫描 dtb,取出 `/chosen`、`memory` 等节点 |
| SBI 初始化 | `sbi_init()`(`arch/riscv/kernel/sbi.c:649`) | 探测 SBI 版本与 TIME/IPI/RFENCE/SRST/DBCN/FWFT 等扩展 |
| 建立正式页表 | `paging_init()`(`arch/riscv/mm/init.c:1347`) | `setup_bootmem()` + `setup_vm_final()` |
| memblock | `setup_bootmem()`(`arch/riscv/mm/init.c:217`) | 保留内核镜像、计算 `phys_ram_base`、限制线性映射大小、保留 initrd |
| 完整页表 | `setup_vm_final()`(`arch/riscv/mm/init.c:1262`) | 在 `swapper_pg_dir` 中建立线性映射、内核映射、KASAN,并切换 `satp` |
| 其他内存 | `misc_mem_init()`(`arch/riscv/mm/init.c:1356`) | NUMA、CMA、crashkernel 保留 |
| SMP 拓扑 | `setup_smp()`(`arch/riscv/kernel/smpboot.c:160`) | 从 dtb/ACPI 收集 cpu 节点,建立 `cpuid_to_hartid_map` |

`setup_vm_final()` 的关键动作:

```c
static void __init setup_vm_final(void)
{
	/* Setup swapper PGD for fixmap */
	create_pgd_mapping(swapper_pg_dir, FIXADDR_START,
			   __pa_symbol(fixmap_pgd_next),
			   PGDIR_SIZE, PAGE_TABLE);

	/* Map the linear mapping */
	create_linear_mapping_page_table();

	/* Map the kernel */
	if (IS_ENABLED(CONFIG_64BIT))
		create_kernel_page_table(swapper_pg_dir, false);

#ifdef CONFIG_KASAN
	kasan_swapper_init();
#endif

	/* Clear fixmap PTE and PMD mappings */
	clear_fixmap(FIX_PTE);
	clear_fixmap(FIX_PMD);
	clear_fixmap(FIX_PUD);
	clear_fixmap(FIX_P4D);

	/* Move to swapper page table */
	csr_write(CSR_SATP, PFN_DOWN(__pa_symbol(swapper_pg_dir)) | satp_mode);
	local_flush_tlb_all();

	pt_ops_set_late();
}
```

- **线性映射**由 `create_linear_mapping_page_table()`(`mm/init.c`)遍历 `for_each_mem_range()` 建立,`best_map_size()` 尽量用大页。
- **内核映射**重新建一次(64 位),这次用 `pgprot_from_va()` 而不是统一 `PAGE_KERNEL_EXEC`,从而支持 `STRICT_KERNEL_RWX`。
- **切换到 `swapper_pg_dir`** 并 `local_flush_tlb_all()`,之后 `pt_ops_set_late()` 改用正常的页表分配器。

### 4.7 AP 启动

`arch/riscv/kernel/smpboot.c:160(setup_smp)`:

```c
void __init setup_smp(void)
{
	int cpuid;

	cpu_set_ops();

	if (acpi_disabled)
		of_parse_and_init_cpus();
	else
		acpi_parse_and_init_cpus();

	for (cpuid = 1; cpuid < nr_cpu_ids; cpuid++)
		if (cpuid_to_hartid_map(cpuid) != INVALID_HARTID)
			set_cpu_possible(cpuid, true);
}
```

两种启动方式:

**SBI HSM**(默认):`cpu_ops_sbi` 的 `sbi_cpu_start()`(`arch/riscv/kernel/cpu_ops_sbi.c:60`)通过 `SBI_EXT_HSM_HART_START` 让目标 hart 从 `secondary_start_sbi` 开始执行,并通过 `a1` 传入 `struct sbi_hart_boot_data` 的物理地址(里面是 `task_ptr` 和 `stack_ptr`)。

`arch/riscv/kernel/head.S:126(secondary_start_sbi)`:

```asm
secondary_start_sbi:
	/* Mask all interrupts */
	csrw CSR_IE, zero
	csrw CSR_IP, zero
	/* ... 使能 time CSR、加载 gp、关闭 FPU/VECTOR、设置 tvec ... */
	/* a0 contains the hartid & a1 contains boot data */
	li a2, SBI_HART_BOOT_TASK_PTR_OFFSET
	add a2, a2, a1
	REG_L tp, (a2)
	li a3, SBI_HART_BOOT_STACK_PTR_OFFSET
	add a3, a3, a1
	REG_L sp, (a3)

.Lsecondary_start_common:
#ifdef CONFIG_MMU
	la a0, swapper_pg_dir
	call relocate_enable_mmu
#endif
	call .Lsetup_trap_vector
	/* ... */
	scs_load_current
	call smp_callin
```

**spinwait**:`.Lsecondary_start`(`head.S:331`)从 `__cpu_spinwait_stack_pointer`/`__cpu_spinwait_task_pointer` 数组里取自己的栈和 task,然后 `tail .Lsecondary_start_common` 汇入同一路径。

`smp_callin()`(`arch/riscv/kernel/smpboot.c:218`)完成 `set_cpu_online()`、拓扑记录、IPI 使能、TLB/icache 刷新,最后进入调度器。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 主要影响点 |
| ------------- | ---- | ---------- |
| `CONFIG_RISCV_M_MODE` | 运行在 M 模式 | 入口不做 SBI 调用,从 `mhartid` 取 hartid,配置 PMP,`satp` 模式固定 |
| `CONFIG_MMU` | 是否有 MMU | 关闭时 `setup_vm()`/`relocate_enable_mmu` 变为空实现,`satp` 恒为 0 |
| `CONFIG_64BIT` | rv64 | 页表层级、`text_offset`(2 MiB)、`kernel_map` 的计算方式 |
| `CONFIG_RELOCATABLE` | 可重定位内核 | `relocate_kernel()` 应用 `R_RISCV_RELATIVE` |
| `CONFIG_RANDOMIZE_BASE` | KASLR | `__pi_get_kaslr_seed()`/`_zkr()`,偏移限制在一个 PUD 内 |
| `CONFIG_RISCV_BOOT_SPINWAIT` | 所有 hart 同时进入内核 | `hart_lottery` 彩票、`.Lsecondary_start` 轮询 |
| `CONFIG_SBI` / SBI HSM | 由固件逐个拉起 AP | `secondary_start_sbi`、`sbi_hsm_hart_start()` |
| `CONFIG_BUILTIN_DTB` | dtb 编进内核 | `_start_kernel` 中 `a0 = __dtb_start` 而不是 `a1` |
| `CONFIG_KASAN` | KASAN | `kasan_early_init()`、`kasan_swapper_init()`、`kasan_init()` |
| `CONFIG_STRICT_KERNEL_RWX` | 内核段 W^X | `create_linear_mapping_page_table()` 中把 text/rodata 标记 `nomap` 后单独映射 |
| `CONFIG_SPARSEMEM_VMEMMAP` | vmemmap | `setup_bootmem()` 中计算 `vmemmap_start_pfn` |
| `no4lvl` / `no5lvl` | 限制页表层级 | `set_satp_mode()`(`arch/riscv/mm/init.c:833`) |

## 6. 与其他模块的交互

- **设备树**:`parse_dtb()` → `early_init_dt_scan()` 取出 `/chosen`、`memory`;`unflatten_device_tree()` 在 `paging_init()` 之后展开;`setup_smp()` 从 `cpus` 节点读 hartid。
- **SBI 固件**:`sbi_init()` 探测扩展并安装对应的 `__sbi_set_timer`/`__sbi_send_ipi`/`__sbi_rfence`;AP 启动依赖 HSM 扩展。
- **内存管理**:`setup_bootmem()` → `setup_vm_final()` 建立线性映射,`misc_mem_init()` 处理 NUMA/CMA/crashkernel,之后交给伙伴系统。
- **异常处理**:`.Lsetup_trap_vector` 之前 `stvec` 指向 `.Lsecondary_park`(死循环),所以早期任何异常都会静默挂死;装好 `handle_exception` 后才有 printk 级别的报错能力。
- **ACPI**:`acpi_boot_table_init()` 与 `acpi_parse_and_init_cpus()` 走 ACPI 路径时替代 dtb 解析 CPU 拓扑。
- **EFI**:`efi_init()` 解析 EFI 内存图与配置表;EFI stub 会把内核按需重定位并在 `a1` 中传入 dtb,然后跳到 `code0`/`_start_kernel`。
- **调度**:`start_kernel()` → `sched_init()` → `rest_init()`。

## 7. 参考资料

- `Documentation/arch/riscv/boot.rst` —— RISC-V 内核对 bootloader/固件的要求
- `Documentation/arch/riscv/boot-image-header.rst` —— 镜像头格式
- `Documentation/arch/riscv/vm-layout.rst` —— rv64 虚拟地址空间布局
- `Documentation/arch/riscv/acpi.rst` —— RISC-V 上的 ACPI
- 相关文档:[../README.md](../README.md)(架构文档索引)
