# 00 内核启动协议

> **对应源码**:`arch/x86/boot/header.S`、`arch/x86/include/uapi/asm/bootparam.h`、`arch/x86/include/uapi/asm/setup_data.h`、`arch/x86/boot/compressed/kernel_info.S`、`arch/arm64/include/asm/image.h`、`arch/arm64/kernel/head.S`、`arch/arm/boot/compressed/head.S`、`arch/riscv/include/asm/image.h`、`arch/riscv/kernel/head.S`、`drivers/firmware/efi/libstub/`
> **内核版本**:v7.3.9

## 1. 概述

**启动协议(boot protocol)** 是 bootloader/固件与内核之间的接口契约。它回答四个问题:内核镜像长什么样、bootloader 该把 CPU 置于什么状态、启动参数怎么传、镜像该放在内存的什么位置。

这份契约之所以必要,是因为内核和 bootloader 是**独立演进**的两部分:

- 内核不能假定某个特定 bootloader 的行为;
- bootloader 也不能假定某个特定内核版本的行为;
- 两者只能依赖一份公开的、向后兼容的约定。

不同架构给出的答案风格不同,大体可以分成三类:

| 风格 | 代表 | 特点 |
| ---- | ---- | ---- |
| **寄存器约定式** | x86 实模式入口、arm32 `r0`/`r1`/`r2` | 参数走寄存器,约定简单,扩展性差 |
| **数据结构式** | x86 `boot_params`、arm32 ATAG、DTB | 参数打包成结构体/blob,可扩展 |
| **固件标准式** | UEFI(EFI stub)、ACPI、PSCI、SBI | 由标准定义,内核自己实现一个"客户端" |

现实中的内核往往同时支持多种:例如 x86 既支持传统 BIOS 实模式引导,也支持 UEFI;arm64 既有 `Image` 直接引导,也有 EFI stub。

## 2. 关键数据结构

| 结构/符号 | 作用 | 定义位置 |
| --------- | ---- | -------- |
| `struct setup_header` | x86 镜像头,编译期由 `header.S` 填充,运行期被拷进 `boot_params.hdr` | `arch/x86/include/uapi/asm/bootparam.h:38` |
| `struct boot_params` | x86 的"零页",4096 字节,含 `setup_header`、`e820_table`、`screen_info`、`apm_bios_info` 等 | `arch/x86/include/uapi/asm/bootparam.h:116` |
| `struct setup_data` | 可扩展的单向链表节点,挂在 `boot_params.hdr.setup_data` 上 | `arch/x86/include/uapi/asm/setup_data.h:27` |
| `struct kernel_info` | 2.15+ 新增的只读信息块,魔数 `"LToP"` | `arch/x86/boot/compressed/kernel_info.S:9` |
| `struct arm64_image_header` | arm64 镜像头,64 字节 | `arch/arm64/include/asm/image.h:44` |
| `struct riscv_image_header` | riscv 镜像头,64 字节,布局刻意与 arm64 对齐 | `arch/riscv/include/asm/image.h:53` |
| `struct proc_info_list` | arm32 内核入口按 `MIDR` 查表用的 CPU 描述 | `arch/arm/include/asm/procinfo.h:26` |
| `struct tag` / `ATAG_CORE` | arm32 旧式参数链表 | `arch/arm/include/uapi/asm/setup.h:147`、`:31` |
| FDT(device tree blob) | arm64/arm32/riscv 的标准参数载体,魔数 `0xd00dfeed` | `arch/arm64/kernel/pi/map_kernel.c`、`arch/arm/kernel/devtree.c`、`arch/riscv/kernel/setup.c` |

### 2.1 x86 的 `boot_params` 与 `setup_data`

`boot_params` 固定 4096 字节,其中 `hdr` 字段位于偏移 `0x1f1`(`bootparam.h:156`),正好对应镜像文件里 `setup_header` 的位置。内核在实模式阶段用 `copy_boot_params()`(`arch/x86/boot/main.c:30`)把镜像里的 `hdr` 整块拷进去,这样 bootloader 在镜像上填的字段就"传"给了内核。

`setup_data` 是一条单向链表,用于挂载不适合塞进 `setup_header` 的变长数据:

```c
/* extensible setup data list node */
struct setup_data {
	__u64 next;
	__u32 type;
	__u32 len;
	__u8 data[];
};
```

`type` 的取值定义在 `arch/x86/include/uapi/asm/setup_data.h:6-18`,包括 `SETUP_E820_EXT`(扩展内存图)、`SETUP_DTB`(设备树)、`SETUP_EFI`(EFI 内存图)、`SETUP_JAILHOUSE`、`SETUP_CC_BLOB`(机密计算)、`SETUP_RNG_SEED`(KASLR 种子)等。`SETUP_INDIRECT` 位表示数据本身由 `struct setup_indirect` 间接描述。

### 2.2 `kernel_info`:只读的内核自描述

`setup_header` 的容量被硬性限制在 144 字节(由 2 字节跳转字段兼作长度字段决定),2.15 版协议用 `kernel_info` 提供一个可扩展的只读信息块:

```asm
kernel_info:
	/* Header, Linux top (structure). */
	.ascii	"LToP"
	/* Size. */
	.long	kernel_info_var_len_data - kernel_info
	/* Size total. */
	.long	kernel_info_end - kernel_info

	/* Maximal allowed type for setup_data and setup_indirect structs. */
	.long	SETUP_TYPE_MAX

kernel_info_var_len_data:
	/* Empty for time being... */
kernel_info_end:
```

镜像头的 `kernel_info_offset` 字段(`arch/x86/boot/header.S:542`)指向它。`boot.rst` 里有个类比很贴切:`setup_header = .data`、`boot_params/setup_data = .bss`、`kernel_info = .rodata`。

## 3. 核心流程

### 3.1 协议的四个要素

任何架构的启动协议都可以拆成四件事:

1. **镜像格式** —— 内核如何向 loader 描述自己(魔数、大小、对齐、入口偏移);
2. **入口约定** —— 跳转瞬间 CPU 的模式、MMU/cache 状态、寄存器值;
3. **启动参数** —— 命令行、内存图、initrd、设备树放在哪里、什么格式;
4. **内存布局** —— 镜像必须放在哪、哪些区域必须保留。

### 3.2 两种引导路径

```mermaid
flowchart TD
    FW["固件: BIOS / UEFI / SBI"] --> BL["bootloader: GRUB / U-Boot / systemd-boot"]
    BL -->|"按协议准备寄存器与参数"| K1["内核入口"]
    FW -->|"加载 PE/COFF 镜像"| STUB["EFI stub (efi_pe_entry)"]
    STUB -->|"自己构造 boot_params / 安装页表"| K2["内核入口"]
    K1 --> INIT["start_kernel()"]
    K2 --> INIT
```

- **直接引导**:bootloader 读镜像头、按协议把寄存器和参数摆好、跳到入口。这是 x86 传统 BIOS 路径、arm64/riscv 的 `Image` 路径。
- **EFI stub 引导**:内核把自己伪装成 PE/COFF 可执行文件,UEFI 固件直接加载它。stub 在固件环境里完成 bootloader 的工作(分配内存、构造参数、装页表),再跳到内核入口。此时"内核自己就是 bootloader"。

### 3.3 各架构协议对照

| 维度 | x86 | arm64 | arm32 | riscv |
| ---- | --- | ----- | ----- | ----- |
| 镜像 | `bzImage`(setup.bin + vmlinux.bin) | `Image` | `zImage`(自带解压) | `Image` |
| 镜像头 | `setup_header`,魔数 `HdrS`,偏移 `0x1f1` | 64 字节 `arm64_image_header`,魔数 `"ARM\x64"` | 32 字节 NOP + 6 个魔数字 | 64 字节 `riscv_image_header`,魔数 `"RISCV"` / `"RSC\x05"` |
| 协议版本 | 2.15(`0x020f`) | 无独立版本字段,靠 `flags` | `.table` 版本号 6 | `0.2`(`RISCV_HEADER_VERSION`) |
| 入口 | 实模式 `setup+0x200`,或 64 位 `startup_64` | `stext`,第一条是 `b primary_entry` | `start`(zImage) | `_start`,第一条 `j _start_kernel` |
| CPU 状态 | 实模式、中断关闭、MMU 关 | EL1 或 EL2、MMU 关、D-cache 关 | SVC 模式、MMU 关 | S 模式(或 M 模式)、`satp=0` |
| 参数寄存器 | 无(靠 `boot_params`) | `x0` = DTB 物理地址 | `r0=0`、`r1`=机器号、`r2`=ATAG/DTB | `a0`=hartid、`a1`=DTB |
| 参数载体 | `boot_params`(4096 字节)+ `setup_data` 链 | DTB | DTB(兼容 ATAG) | DTB,或 ACPI(经 EFI 配置表) |
| 命令行 | `cmd_line_ptr` / `ext_cmd_line_ptr` | DTB `/chosen/bootargs` | ATAG `ATAG_CMDLINE` 或 DTB | DTB `/chosen/bootargs` |
| 内存图 | `e820_table` + `SETUP_E820_EXT` | DTB `/memory` | ATAG `ATAG_MEM` 或 DTB | DTB `/memory` 或 ACPI |
| 固件接口 | BIOS / UEFI | PSCI / UEFI | PSCI / UEFI | SBI(HSM、TIME、IPI…)/ UEFI |
| 加载对齐 | `kernel_alignment`(默认 2 MiB) | 2 MiB + `text_offset` | 4 KiB(段映射要求 1 MiB 对齐) | PMD 对齐(rv64 2 MiB) |

### 3.4 参数从哪里来:三种"谁填"的模式

- **bootloader 填**:x86 的 `boot_params` 由 bootloader(或 EFI stub)构造,内核只读;arm64 的 DTB 由 bootloader 加载后在 `x0` 传入。
- **固件填**:UEFI 的内存图、ACPI 表由固件提供,EFI stub 负责把它们翻译成内核认识的形式(`SETUP_EFI`、`efi_memmap`)。
- **内核自己填**:x86 的 BIOS 实模式路径下,内核的 setup 代码自己调 BIOS 中断(`int 0x15` 的 E820/E801/88)探测内存,再填进 `boot_params` —— 这正是 `arch/x86/boot/main.c` 里 `detect_memory()` 做的事。

## 4. 关键代码走读

### 4.1 x86:`setup_header` 的关键段

`arch/x86/boot/header.S:233-272`

```asm
	.globl	hdr
hdr:
	.byte setup_sects - 1
root_flags:	.word ROOT_RDONLY
syssize:	.long ZO__edata / 16
ram_size:	.word 0			/* Obsolete */
vid_mode:	.word SVGA_MODE
root_dev:	.word 0			/* Default to major/minor 0/0 */
boot_flag:	.word 0xAA55

	# offset 512, entry point
	.globl	_start
_start:
	.byte	0xeb		# short (2-byte) jump
	.byte	start_of_setup-1f
1:
	.ascii	"HdrS"		# header signature
	.word	0x020f		# header version number (>= 0x0105)
	/* ... */
type_of_loader:	.byte	0		# 0 means ancient bootloader
	/* ... */
cmd_line_ptr:	.long	0		# (Header version 0x0202 or later)
	/* ... */
setup_data:		.quad 0			# 64-bit physical pointer
					# to single linked list of
					# struct setup_data
	/* ... */
kernel_info_offset:	.long ZO_kernel_info
```

要点:

- **`boot_flag = 0xAA55`** 是可引导扇区的标志,offset 510;它同时也是 `_start` 之前最后一个字段 —— 内核镜像本身可以被当作一个"boot sector"。
- **`HdrS` + 版本号** 是 loader 识别"这是支持新式协议的内核"的依据。2.15 对应 `0x020f`。
- **`setup_sects`** 在链接脚本里按 4 KiB 向上取整后除以 512 得到,loader 用它算出保护模式内核在文件中的偏移。
- **`cmd_line_ptr`** 与 `ext_cmd_line_ptr`(`bootparam.h:130`)拼成 64 位命令行指针,让命令行可以放在 4 GiB 以上。

### 4.2 arm64:`Image` 头

`arch/arm64/kernel/head.S:57-72`

```asm
	__HEAD
	/*
	 * DO NOT MODIFY. Image header expected by Linux boot-loaders.
	 */
	efi_signature_nop			// special NOP to identity as PE/COFF executable
	b	primary_entry			// branch to kernel start, magic
	.quad	0				// Image load offset from start of RAM, little-endian
	le64sym	_kernel_size_le			// Effective size of kernel image, little-endian
	le64sym	_kernel_flags_le		// Informative flags, little-endian
	.quad	0				// reserved
	.quad	0				// reserved
	.quad	0				// reserved
	.ascii	ARM64_IMAGE_MAGIC		// Magic number
	.long	.Lpe_header_offset		// Offset to the PE header.

	__EFI_PE_HEADER
```

- **`efi_signature_nop`** 的指令编码(`ccmp x18, #0, #0xd, pl`)恰好构成 UEFI 要求的 `"MZ"` 魔数;非 EFI 构建下它就是一条普通 NOP。
- **`text_offset` 恒为 0**:现代内核不再要求镜像相对 2 MiB 基址有偏移,直接把镜像放在 2 MiB 对齐的基址上;该字段保留给旧 loader。
- **`flags`** 里编码了字节序(bit0)、页大小(bit1-2)、物理放置(bit3)。
- **`res5`** 在 EFI 构建下是 PE 头偏移,其余情况为 0。

入口寄存器只有一条硬约定:`x0` = DTB 物理地址,`x1`~`x3` = 0。CPU 必须在 EL1 或 EL2、MMU 关、D-cache 关、`PSTATE.DAIF` 全屏蔽。

### 4.3 arm32:`zImage` 头

`arch/arm/boot/compressed/head.S:188-222`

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
		.word	0x45454545	@ another magic number to indicate
		.word	_magic_table	@ additional data table

		__EFI_HEADER
1:
```

- **前 32 字节全是 NOP**,兼容那些"跳过 32 字节 a.out 头"的老 bootloader。
- 魔数表由链接脚本 `arch/arm/boot/compressed/vmlinux.lds.S:122-125` 生成:`_magic_sig = 0x016f2818`、`_magic_start`/`_magic_end` 是 zImage 的绝对地址、`_magic_table` 指向 `.table`。
- `.table` 里(`vmlinux.lds.S:47-55`)存着版本号(6)、`TEXT_OFFSET`、`MALLOC_SIZE`、piggy 大小、BSS 大小 —— 这是 loader 判断"解压需要多大空间"的依据。

入口寄存器:`r0 = 0`、`r1` = 机器号(DT-only 平台传 `~0`)、`r2` = ATAG 或 DTB 物理地址。

### 4.4 riscv:`Image` 头

`arch/riscv/kernel/head.S:20-69`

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
#ifdef CONFIG_RISCV_M_MODE
	/* Image load offset (0MB) from start of RAM for M-mode */
	.dword 0
#else
#if __riscv_xlen == 64
	/* Image load offset(2MB) from start of RAM */
	.dword 0x200000
#else
	/* Image load offset(4MB) from start of RAM */
	.dword 0x400000
#endif
#endif
	/* Effective size of kernel image */
	.dword _end - _start
	.dword __HEAD_FLAGS
	.word RISCV_HEADER_VERSION
	.word 0
	.dword 0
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

- **`c.li s4,-13`** 的机器码恰好是 `"MZ"` —— 与 arm64 的 `efi_signature_nop` 是同一个思路,但编码不同。
- **`text_offset`**:S 模式 64 位是 2 MiB,M 模式是 0,32 位是 4 MiB,与"内核必须放在 PMD 边界"一致。
- **`RISCV_IMAGE_MAGIC`(`"RISCV\0\0\0"`)在 0.2 版已废弃**,由 `RISCV_IMAGE_MAGIC2`(`"RSC\x05"`)取代 —— 后者的位置与 arm64 的 `magic` 字段对齐,`boot-image-header.rst` 明确说这是为了让两种架构的头将来能合并成一份。

入口寄存器:`a0` = hartid、`a1` = DTB 物理地址、`satp = 0`。

### 4.5 EFI stub:内核自己当 bootloader

`drivers/firmware/efi/libstub/efi-stub-entry.c:35(efi_pe_entry)`

```c
efi_status_t __efiapi efi_pe_entry(efi_handle_t handle,
				   efi_system_table_t *systab)
{
	/* ... 取 loaded_image 协议、解析命令行、装载 initrd ... */

	/* ... 分配内核、按需重定位、安装 stub 页表 ... */

	/* ... 关掉 boot services,跳到内核 ... */
}
```

- 这是 ARM、arm64、RISC-V、LoongArch 共用的通用 stub 入口,x86 另有 `efi_stub_entry()`(`drivers/firmware/efi/libstub/x86-stub.c:912`)和 handover 协议入口 `efi_handover_entry()`(`x86-stub.c:1054`)。
- stub 做完工作后跳到各架构的"正常入口":
  - x86:`efi_stub_entry()` 构造好 `boot_params` 并解压内核后,`enter_kernel()`(`drivers/firmware/efi/libstub/x86-stub.c:898`)用 `jmp *%0` 跳到解压后的 `startup_32`/`startup_64`,同时把 `boot_params` 放在 `RSI`/`ESI`;
  - arm64:跳 `code0`(即 `b primary_entry` 那条指令);
  - riscv:`efi_enter_kernel()`(`drivers/firmware/efi/libstub/riscv.c:83`)把 `satp` 清零,以 `a0=hartid`、`a1=fdt` 跳 `_start_kernel`;
  - arm32:`efi_enter_kernel()`(`arch/arm/boot/compressed/head.S:1452`)设 `r4`=镜像基址、`r7=0xFFFFFFFF`、`r8`=DTB,直接跳到解压代码的 `wont_overwrite`。

### 4.6 版本协商:x86 的 `type_of_loader` 与 `kernel_info`

x86 协议里有两处"我支持到哪一版"的表达:

- **镜像 → loader**:`setup_header` 里的版本号(2.15)。loader 由此决定是否可以使用 `setup_data`、`kernel_info` 等新特性。
- **loader → 内核**:`type_of_loader`(`header.S:268`)由 loader 填,高字节是 loader 类型、低字节是版本;内核用它做兼容性判断(例如某些老 loader 的 bug workaround)。

`kernel_info` 则把"内核自描述"从 144 字节的 `setup_header` 里解放出来 —— 它是只读的、自包含的 blob,变量长数据各自带 4 字符魔数和长度,不与已有魔数冲突即可无限扩展。

## 5. 配置与开关

| Kconfig | 作用 | 影响 |
| ------- | ---- | ---- |
| `CONFIG_EFI_STUB` | 启用 EFI stub | 镜像带 PE/COFF 头,可被 UEFI 固件直接加载 |
| `CONFIG_EFI_HANDOVER_PROTOCOL` | x86 EFI handover 协议 | `xloadflags` 的 `XLF_EFI_HANDOVER_32/64`、`handover_offset` |
| `CONFIG_CMDLINE` / `_FORCE` / `_EXTEND` / `_FROM_BOOTLOADER` | 内置命令行与 bootloader 命令行的合并策略 | 影响 `boot_command_line` 的来源 |
| `CONFIG_ARM_APPENDED_DTB` | arm32 DTB 追加在 zImage 之后 | 解压阶段 `dtb_check_done` 分支 |
| `CONFIG_ARM_ATAG_DTB_COMPAT` | 把 ATAG 折叠进 DTB | 解压阶段 `atags_to_fdt()` |
| `CONFIG_AUTO_ZRELADDR` | arm32 解压时自动推算加载地址 | `pc & 0xf8000000` |
| `CONFIG_BUILTIN_DTB` | riscv DTB 编进内核 | `a0 = __dtb_start` 而非 `a1` |
| `CONFIG_PHYSICAL_ALIGN` / `CONFIG_PHYSICAL_START` | x86 加载对齐与默认地址 | `kernel_alignment`、`pref_address` |
| `CONFIG_RELOCATABLE` | 可重定位内核 | x86/arm32/riscv 的重定位逻辑 |
| `CONFIG_RANDOMIZE_BASE` | KASLR | x86 `choose_random_location()`、arm64 `kaslr_early_init()`、riscv `__pi_get_kaslr_seed()` |

## 6. 与其他模块的交互

- **设备树**:`/chosen` 节点是跨架构的参数汇聚点 —— `bootargs`(命令行)、`linux,initrd-*`、`stdout-path`;arm64/riscv 直接解析,arm32 在 `setup_machine_fdt()` 里解析,x86 则把 DTB 挂在 `SETUP_DTB` 上(`arch/x86/boot/compressed/` 的 DT 支持用于 kexec 等场景)。
- **ACPI**:与 DT 并列的另一种硬件描述;arm64/riscv 通过 ACPI 表启动时仍会由 EFI stub 生成一个最小 DTB。
- **EFI 内存图**:EFI stub 把固件内存图转成 `boot_params` 的 e820 表或 DTB 的 `/memory`,内核无需直接理解 EFI 内存描述符。
- **PSCI**:arm32/arm64 的 CPU 启动、关机、复位接口;`psci_dt_init()`/`psci_acpi_init()` 在 `setup_arch()` 中注册。
- **SBI**:riscv 的固件接口,提供 HSM(启动 AP)、TIME、IPI、RFENCE、SRST 等扩展;`sbi_init()` 逐个探测。
- **kexec/kdump**:跳过 bootloader,直接由内核加载并跳转到新内核;此时"协议"由 `kexec` 代码在旧内核里实现,仍要遵守同样的寄存器/参数约定。
- **模块**:协议本身不影响模块,但 `kernel_info` 里的 `SETUP_TYPE_MAX` 会限制 `setup_data` 能接受的类型。

## 7. 参考资料

- `Documentation/arch/x86/boot.rst` —— Linux/x86 Boot Protocol(最完整的协议文档,含协议版本演进表)
- `Documentation/arch/arm64/booting.rst` —— AArch64 启动要求
- `Documentation/arch/arm/booting.rst` —— ARM32 启动要求(ATAG 与 DTB)
- `Documentation/arch/riscv/boot.rst`、`Documentation/arch/riscv/boot-image-header.rst` —— RISC-V 启动要求与镜像头
- `Documentation/admin-guide/efi-stub.rst` —— EFI Boot Stub
- 相关文档:
  - [arch/x86/00-boot.md](../arch/x86/00-boot.md)
  - [arch/arm64/00-boot.md](../arch/arm64/00-boot.md)
  - [arch/arm/00-boot.md](../arch/arm/00-boot.md)
  - [arch/riscv/00-boot.md](../arch/riscv/00-boot.md)
