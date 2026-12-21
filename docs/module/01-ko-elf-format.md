# 01 `.ko` 文件格式:ELF 布局、特殊节与签名

> **对应源码**:`kernel/module/main.c`(`elf_validity_*`、`rewrite_section_headers()`、`__layout_sections()`、`find_module_sections()`)、`kernel/module/internal.h`、`kernel/module/signing.c`、`kernel/module_signature.c`、`kernel/module/version.c`、`kernel/module/decompress.c`、`include/linux/module.h`、`include/linux/moduleparam.h`、`include/linux/export.h`、`include/linux/export-internal.h`、`include/linux/vermagic.h`、`include/uapi/linux/module_signature.h`、`include/linux/elfnote.h`、`scripts/module.lds.S`、`scripts/module-common.c`、`scripts/mod/modpost.c`、`scripts/mod/file2alias.c`、`scripts/sign-file.c`、`scripts/gen-btf.sh`、`arch/x86/kernel/module.c`、`arch/x86/include/asm/elf.h`
> **内核版本**:v7.3.9

## 1. 概述

`.ko` 文件不是可执行文件,也不是共享库,而是一个 **`ET_REL` 类型的可重定位 ELF 目标文件**(`ld -r` 的产物):没有程序头(program header)、没有 `PT_LOAD` 段、没有入口地址,只有一张节头表、一张符号表和若干重定位表。内核加载器把它当作"一袋子节 + 符号 + 重定位":按节名和节标志决定每个节去哪里(代码区 / 数据区 / 只读区 / init 区 / 不加载),按符号表和重定位表把它链接到内核地址空间。因此**节名就是 `.ko` 与加载器之间的协议**。

在这个通用 ELF 骨架之上,内核又叠了两层:

- **内核定义的特殊节**:`.modinfo`(元数据字符串)、`.gnu.linkonce.this_module`(`struct module` 初值)、`__versions`(符号 CRC)、`__param`(模块参数)、`__ksymtab*`(导出符号表)、`.data..percpu`,以及 jump_label / tracepoint / ftrace / BTF 等子系统各自约定的节(§2);
- **ELF 之外的尾部**:开启 `CONFIG_MODULE_SIG` 时,`scripts/sign-file` 在 ELF 文件末尾追加 PKCS#7 签名、12 字节的 `struct module_signature` 和 28 字节的标记字符串;安装时还可能对整个文件做 gzip/xz/zstd 压缩(§2.10、§2.11)。

本篇是 [00-module-overview.md](./00-module-overview.md) 的续篇:上一篇讲 `.ko` 怎么编出来、怎么被加载,本篇打开 `.ko` 本身,逐节说明格式、谁产生、谁消费、加载器如何校验。

```text
偏移 0 ┌──────────────────────────────────────────────────────┐
       │ Elf64_Ehdr  e_type=ET_REL  e_machine=EM_X86_64        │ ← elf_validity_ehdr()
       ├──────────────────────────────────────────────────────┤
       │ SHF_ALLOC 节(加载时 memcpy 进模块内存)                │
       │   .text .init.text .exit.text .kprobes.text .noinstr.text
       │   .data .data..percpu .rodata .data..ro_after_init   │
       │   __ksymtab __kcrctab __kflagstab __ksymtab_strings   │
       │   __param __jump_table __bug_table __ex_table ...      │
       │   .gnu.linkonce.this_module  ← struct module 初值     │
       │   __versions .modinfo     ← 文件里带 A 标志,         │
       │                              加载时被清除,不进内存   │ ← rewrite_section_headers()
       ├──────────────────────────────────────────────────────┤
       │ 非 alloc 节:.note.Linux .comment .BTF .BTF.base .altinstructions …│
       ├──────────────────────────────────────────────────────┤
       │ .symtab .strtab .shstrtab  .rela.*                    │
       └──────────────────────────────────────────────────────┘ ← info->len(签名被截掉后)
       │ PKCS#7 签名(可选)                                   │
       │ struct module_signature(12 字节,可选)               │ ← mod_verify_sig()
       │ "~Module signature appended~\n"(28 字节,可选)       │ ← module_sig_check()
```

### 1.1 用 `readelf` 看一个 `.ko`

下表是在 x86-64 上用 gcc 16 / binutils `ld` 对一个**手工模拟内核宏**的小目标文件执行 `ld -r -T <精简版 module.lds>` 后的 `readelf -S -W` 输出(不是内核树的真实构建产物,真实 `.ko` 节数更多,但每类节的类型与标志位一致):

```text
[Nr] Name                      Type            Size  ES Flg Al   说明
[ 1] __ksymtab                 PROGBITS        0x0c  00 A    8    1 个 struct kernel_symbol(12 字节)
[ 3] __kcrctab                 PROGBITS        0x04  00 A    4    1 个 u32 CRC
[ 4] __kflagstab               PROGBITS        0x01  00 A    1    1 个 u8 标志
[ 5] __jump_table              PROGBITS        0x08  00 WA   8    jump_label 用 "aw"
[ 6] .text                     PROGBITS        ...   00 AX   16
[11] .init.text                PROGBITS        ...   00 AX   16   __init
[12] .exit.text                PROGBITS        ...   00 AX   16   __exit
[13] .data..percpu             PROGBITS        ...   00 WA   4    DEFINE_PER_CPU
[14] __versions                PROGBITS        0x40  00 A    32   1 个 struct modversion_info(64 字节)
[15] __param                   PROGBITS        0x28  00 WA   8    1 个 struct kernel_param(40 字节)
[17] .gnu.linkonce.this_module PROGBITS        ...   00 WA   32   struct module 初值
[19] .modinfo                  PROGBITS        ...   00 A    1    "license=GPL\0depends=\0"
[22] .note.gnu.property        NOTE            ...   00 A    8    编译器自动加入
[25] .symtab                   SYMTAB
[26] .strtab                   STRTAB
```

对应的重定位节:

```text
Relocation section '.rela__ksymtab' contains 3 entries:
0000000000000000  R_X86_64_PC32  probe_export            + 0   ← value_offset
0000000000000004  R_X86_64_PC32  __kstrtab_probe_export  + 0   ← name_offset
0000000000000008  R_X86_64_PC32  __kstrtabns_probe_export + 0  ← namespace_offset

Relocation section '.rela.gnu.linkonce.this_module' contains 1 entry:
0000000000000038  R_X86_64_64    init_module             + 0   ← .init(偏移 56 = name[] 之后)
```

内核树的真实构建通常不会产生表中的 `.note.gnu.property`(x86 用 `-fcf-protection=none`,`arch/x86/Makefile:106`)和 `.eh_frame`(`-fno-asynchronous-unwind-tables`,`arch/x86/Makefile:212`),但会有 `.note.Linux`(`BUILD_SALT`/`BUILD_LTO_INFO`,`scripts/module-common.c:17–18`)、`.init_array`、`.altinstructions`、`.BTF` 等更多节。

### 1.2 节名约定

- **`.init*` / `.exit*` 前缀**:`module_init_section()`(`kernel/module/main.c:1852`)和 `module_exit_section()`(`:1857`)都是简单的 `strstarts()`;所有 `.init.*` 节在 init 成功后被释放,`.exit.*` 节在 `CONFIG_MODULE_UNLOAD` 关闭时被当作 init 节处理(`module_init_layout_section()`,`:1670`),因为永远用不到。
- **`___ksymtab+<sym>` 这种带 `+` 的名字**是 C 文件里的输入节(`include/linux/export-internal.h:47`),`scripts/module.lds.S:17–19` 用 `SORT()` 把它们按符号名归并成输出节 `__ksymtab`/`__kcrctab`/`__kflagstab`,三张表因此**按下标一一对应**。
- **`.gnu.linkonce.this_module`**:名字来自 GNU linkonce 约定(每个 `.o` 可能各有一份,链接器只保留一份),实际只有 modpost 生成的 `<m>.mod.c` 定义它。
- **`SHF_ALLOC` 是分水岭**:只有带 `A` 的节才会被搬进模块内存(`move_module()`,`:2799`);`.modinfo` 和 `__versions` 在文件里带 `A`,但 `rewrite_section_headers()`(`:2542`)会把它们的 `SHF_ALLOC` 清掉,所以只留在临时副本里供解析用,`free_copy()` 时随副本一起释放。

## 2. 关键数据结构:文件里的二进制布局

以下尺寸均以 x86-64 为准(`Elf64_Ehdr`/`Elf64_Shdr` 各 64 字节,`Elf64_Sym`/`Elf64_Rela` 各 24 字节)。

### 2.1 ELF 头 — `elf_validity_ehdr()`(`kernel/module/main.c:1897`)

| 字段 | 要求 | 不满足时 |
| ---- | ---- | -------- |
| `e_ident[EI_MAG0..3]` | `\x7fELF` | `-ENOEXEC` |
| `e_type` | `ET_REL`(1) | `-ENOEXEC`:`Invalid ELF header type`(把 `.so`、可执行文件当模块装会报这个) |
| `e_machine` | `elf_check_arch()`:x86-64 为 `EM_X86_64`(`arch/x86/include/asm/elf.h:145`) | `-ENOEXEC`:`Invalid architecture in ELF header` |
| — | `module_elf_check_arch()`:仅 PPC 用来检查 ABI 版本(`include/linux/moduleloader.h:17`) | `-ENOEXEC` |
| `e_shentsize` | `sizeof(Elf64_Shdr)` = 64(`elf_validity_cache_sechdrs()`,`:1941`) | `-ENOEXEC` |
| `e_shoff`、`e_shnum` | 节头表必须完全落在文件范围内 | `-ENOEXEC`:`Invalid ELF section header overflow` |
| 节 0 | `SHT_NULL`、`sh_size == 0`、`sh_addr == 0` | `-ENOEXEC`:加载器用"节 0 的 size 为 0"表示可选节不存在 |

### 2.2 `.gnu.linkonce.this_module`:`struct module` 初值 — `include/linux/module.h:397`

这是整个 `.ko` 里唯一直接以 C 结构体形式存在的节,由 modpost 的 `add_header()`(`scripts/mod/modpost.c:1864`)生成 `<m>.mod.c` 中的:

```c
__visible struct module __this_module
__section(".gnu.linkonce.this_module") = {
	.name = KBUILD_MODNAME,
	.init = init_module,          /* 有 module_init() 时 */
	.exit = cleanup_module,       /* 有 module_exit() 且 CONFIG_MODULE_UNLOAD 时 */
	.arch = MODULE_ARCH_INIT,
};
```

- 文件里只有 `name`(56 字节数组内联)、`init`/`exit`(通过 `R_X86_64_64` 重定位指向 `.init.text`/`.exit.text` 中的函数)和 `arch` 有初值,其余字段全为零,由加载器在 `load_module()` 中逐项填充;
- 节大小必须**严格等于**运行中内核的 `sizeof(struct module)`:`elf_validity_cache_index_mod()`(`:2134`)和 `move_module()`(`:2799`)都会检查,不等则 `-ENOEXEC`——这就是用错内核头文件编译的模块装不上的常见原因之一;
- 结构体带 `____cacheline_aligned __randomize_layout`,开启 `CONFIG_GCC_PLUGIN_RANDSTRUCT` 后每次构建布局都不同,因此 vermagic 里会带 `RANDSTRUCT_<seed>`(§2.4);
- `CONFIG_MODVERSIONS` 下还有第二道保险:modpost 对每个模块都记录 `module_layout` 符号的 CRC(`scripts/mod/modpost.c:1670`),该函数的原型(`kernel/module/version.c:139`)把 `struct module *`、`struct modversion_info *`、`struct kernel_param *`、`struct kernel_symbol *`、`struct tracepoint * const *` 都列为参数,genksyms/gendwarfksyms 把这些类型的布局哈希进 CRC,任一结构变化都会让 CRC 失配(§2.5)。

### 2.3 `.modinfo`:`tag=value\0` 字符串数组 — `include/linux/moduleparam.h:33`

```c
#define MODULE_INFO(tag, info)					  \
	static_assert(sizeof(info) - 1 == __builtin_strlen(info), ...); \
	static const char __UNIQUE_ID(modinfo)[]			  \
		__used __section(".modinfo") __aligned(1)		  \
		= __MODULE_INFO_PREFIX __stringify(tag) "=" info
```

每条记录是一个 `tag=value` 字符串加结尾 NUL,`__aligned(1)` 让相邻记录紧密排列;加载器用 `get_modinfo()`(`kernel/module/main.c:1164`)线性扫描。可加载模块的 `__MODULE_INFO_PREFIX` 为空,内建模块则加 `KBUILD_MODNAME "."` 前缀(`include/linux/moduleparam.h:24–29`),这就是 `modinfo` 对 `/sys/module` 中内建模块显示 `name` 前缀的原因。

| tag | 产生者 | 内核中的消费者 / 用户态用途 |
| --- | ------ | --------------------------- |
| `name` | modpost `add_header()` | `elf_validity_cache_index_info()`(`:2088`)尽早取出,用于错误日志;`modprobe` 按它匹配 |
| `vermagic` | `scripts/module-common.c:21` | `check_modinfo()`(`:2644`)比较,见 §2.4 |
| `license` | `MODULE_LICENSE()`(`include/linux/module.h:230`) | `module_license_taint_check()`(`:1765`):非 GPL 兼容置 `TAINT_PROPRIETARY_MODULE` |
| `depends` | modpost `add_depends()`(`scripts/mod/modpost.c:2010`) | 用户态 `depmod` 生成 `modules.dep`;内核不读(内核靠符号解析自动建立依赖) |
| `alias` | `MODULE_ALIAS()`、modpost 由 `MODULE_DEVICE_TABLE` 生成 | `depmod` 生成 `modules.alias`,udev/modprobe 据此自动加载 |
| `intree` / `staging` / `test` | modpost:树内模块 `Y`、`drivers/staging`、`tools/testing` | `module_augment_kernel_taints()`(`:2581`):无 `intree` 置 `TAINT_OOT_MODULE`,后两者置 `TAINT_CRAP`/`TAINT_TEST` |
| `retpoline` | `scripts/module-common.c:24` | `check_modinfo_retpoline()`(`:2492`):缺失只告警 |
| `srcversion` | modpost `add_srcversion()`(`:2039`) | `setup_modinfo()`(`:1811`)存入 `mod->srcversion`,`/sys/module/<name>/srcversion` |
| `version` | `MODULE_VERSION()`(`:277`) | `mod->version` |
| `import_ns` | `MODULE_IMPORT_NS()`(`:302`) | `verify_namespace_is_imported()`(`:1209`):使用带命名空间的导出符号必须声明 |
| `parmtype` / `parm` | `module_param()` 的 `__MODULE_PARM_TYPE`、`MODULE_PARM_DESC()` | `modinfo -p` 展示;内核不读 |
| `softdep` / `weakdep` | `MODULE_SOFTDEP()`/`MODULE_WEAKDEP()`(`:168`/`:174`) | 仅用户态 `modprobe.d` 语义 |
| `firmware` | `MODULE_FIRMWARE()`(`:300`) | 用户态据此打包固件 |
| `livepatch` | livepatch 模块自行 `MODULE_INFO(livepatch, "Y")` | `check_modinfo_livepatch()`(`:2478`) |
| `file` | `MODULE_FILE`(仅内建,`:181–184`) | 生成 `modules.builtin` |

modpost 在构建期也读取 `.modinfo`:若发现它是 `SHT_NOBITS` 直接 `fatal()`(`scripts/mod/modpost.c:527`)。

### 2.4 `vermagic` — `include/linux/vermagic.h:41`

```c
#define VERMAGIC_STRING 						\
	UTS_RELEASE " "							\
	MODULE_VERMAGIC_SMP MODULE_VERMAGIC_PREEMPT 			\
	MODULE_VERMAGIC_MODULE_UNLOAD MODULE_VERMAGIC_MODVERSIONS	\
	MODULE_ARCH_VERMAGIC						\
	MODULE_RANDSTRUCT
```

| 片段 | 取值条件 | 典型值 |
| ---- | -------- | ------ |
| `UTS_RELEASE` | 内核版本 | `7.3.9` |
| `MODULE_VERMAGIC_SMP` | `CONFIG_SMP` | `SMP ` |
| `MODULE_VERMAGIC_PREEMPT` | `CONFIG_PREEMPT_RT` / `CONFIG_PREEMPT_BUILD` | `preempt_rt ` / `preempt ` |
| `MODULE_VERMAGIC_MODULE_UNLOAD` | `CONFIG_MODULE_UNLOAD` | `mod_unload `(影响 `struct module` 是否含 `exit`/`refcnt`) |
| `MODULE_VERMAGIC_MODVERSIONS` | `CONFIG_MODVERSIONS` | `modversions ` |
| `MODULE_ARCH_VERMAGIC` | x86-32 为处理器族(`686 ` 等),x86-64 为空(`arch/x86/include/asm/vermagic.h`) | |
| `MODULE_RANDSTRUCT` | `CONFIG_GCC_PLUGIN_RANDSTRUCT` | `RANDSTRUCT_<哈希>` |

加载器 `same_magic()`(`kernel/module/version.c:97`)在启用 `CONFIG_MODVERSIONS` 时会跳过第一段(内核版本号),因为符号 CRC 已经提供了更精确的兼容性判断,允许同一份模块在补丁版本间复用。

### 2.5 `__versions`:`struct modversion_info` 数组 — `include/linux/module.h:38`

```c
struct modversion_info {
	unsigned long crc;          /* 8 字节 */
	char name[MODULE_NAME_LEN]; /* 56 字节,MODULE_NAME_LEN = 64 - sizeof(unsigned long) */
};
```

每项 64 字节,记录**本模块引用的一个未定义符号**的 CRC(不是本模块导出的符号)。modpost 的 `add_versions()`(`scripts/mod/modpost.c:1976`)按 `unresolved_symbols` 顺序生成,`module_layout` 固定在列。CRC 来源:内核符号的 CRC 来自构建内核时的 `Module.symvers`(`read_dump()`),本模块自身导出符号的 CRC 由编译期 genksyms 写在各 `.<file>.o.cmd` 文件里(`modpost.c:1561–1562` 注释)。加载时 `check_version()`(`kernel/module/version.c:13`)逐项比对 `__kcrctab`,不一致即 `disagrees about version of symbol`。

符号名 ≥ 56 字符时无法放进 `name[]`,`CONFIG_EXTENDED_MODVERSIONS` 用两张平行表补足(modpost `add_extended_versions()`,`:1934`):`__version_ext_crcs`(`u32[]`)与 `__version_ext_names`(NUL 分隔的名字串),`elf_validity_cache_index_versions()`(`:2259`)要求二者同时存在且数量匹配,遍历器 `for_each_modversion_info_ext()` 定义在 `kernel/module/internal.h:395–403`。

### 2.6 `__param`:`struct kernel_param` 数组 — `include/linux/moduleparam.h:82`、`:299`

| 偏移 | 字段 | 文件中的形态 |
| ---- | ---- | ------------ |
| 0 | `const char *name` | 重定位到 `.rodata` 中的 `__param_str_<name>`(`"howmany"`) |
| 8 | `struct module *mod` | 重定位到 `__this_module`(`THIS_MODULE`,`include/linux/init.h:174`) |
| 16 | `const struct kernel_param_ops *ops` | 重定位到 `param_ops_int` 等静态 ops 表 |
| 24 | `u16 perm` | 直接常量,如 0444 |
| 26 | `s8 level` | 模块参数固定 `-1` |
| 27 | `u8 flags` | `KERNEL_PARAM_FL_UNSAFE` 等 |
| 32 | `union { void *arg; ... }` | 重定位到 `.data` 中的变量 `howmany` |

x86-64 下每项 40 字节,对齐 8。加载器 `find_module_sections()`(`kernel/module/main.c:2670`)把整节地址存入 `mod->kp`,`parse_args()` 据此设置参数,`module_param_sysfs_setup()` 为 `perm != 0` 的项建 sysfs 文件。

### 2.7 `__ksymtab` / `__kcrctab` / `__kflagstab` / `__ksymtab_strings` — 导出符号表

每个 `EXPORT_SYMBOL()`(`include/linux/export.h:89`)先在**源文件**里生成一条 `.export_symbol` 记录(license 字符串、namespace 字符串、符号地址,`___EXPORT_SYMBOL`,`:33`),这是给 modpost 看的中间格式,`scripts/module.lds.S:10–14` 会 `/DISCARD/` 掉它;modpost 再为每个导出符号生成 `KSYMTAB_FUNC/DATA()`、`SYMBOL_CRC()`、`SYMBOL_FLAGS()`(`include/linux/export-internal.h:62`、`:65`、`:73`),编译进 `<m>.mod.o`:

```text
__ksymtab_strings   "aMS"  : "printk\0" "" \0 ...      (名字与命名空间,可合并)
___ksymtab+printk   "a"    : struct kernel_symbol {
                                  int value_offset;      ← 符号地址 - 本字段地址
                                  int name_offset;       ← __kstrtab_printk - 本字段地址
                                  int namespace_offset;  ← __kstrtabns_printk - 本字段地址(无命名空间时指向空串 "")
                              }                           (CONFIG_HAVE_ARCH_PREL32_RELOCATIONS)
___kcrctab+printk   "a"    : u32 crc
___kflagstab+printk "a"    : u8 flags(KSYM_FLAG_GPL_ONLY = 1 << 0)
```

- `struct kernel_symbol` 定义在 `kernel/module/internal.h:35`:x86 等启用 PREL32 的架构是 3 个 `int`(12 字节,重定位类型 `R_X86_64_PC32`),其他架构是 3 个指针(24 字节,`R_X86_64_64`);运行时用 `offset_to_ptr()` 还原(`kernel_symbol_name()`,`kernel/module/main.c:338`);
- 三张表在链接脚本里按同样的 `SORT()` 顺序归并,`find_module_sections()` 分别存入 `mod->syms`/`mod->crcs`/`mod->flagstab`(`__ksymtab_gpl`/`__kcrctab_gpl` 节已废弃,出现时只告警,`:2679`);
- `verify_exported_symbols()`(`:1495`)拒绝与现有导出重名的符号(`exports duplicate symbol`);其他模块引用本模块符号时,`resolve_symbol()` 读的正是这三张表。

### 2.8 `.data..percpu`

`DEFINE_PER_CPU()` 把变量放进 `.data..percpu`(`WA`)。`layout_and_allocate()` 在布局前先清掉它的 `SHF_ALLOC`(`:2971`),`percpu_modalloc()`(`:455`)改为用 percpu 分配器为每个 CPU 分配一份,`percpu_modcopy()`(`post_relocation()`,`:3018`)把节内容复制过去;符号表中属于该节的符号在 `simplify_symbols()` 里被重定向到 `mod_percpu(mod)` 基址。

### 2.9 `.symtab` / `.strtab` / `.rela.*`

| 约定 | 说明 |
| ---- | ---- |
| 恰好一个 `SHT_SYMTAB` | `elf_validity_cache_index_sym()`(`:2181`):`strip` 掉符号表的模块报 `module has no symbols (stripped?)`,`-ENOEXEC` |
| `.strtab` 必须 `SHT_STRTAB`、首尾为 NUL、每个 `st_name` 在界内 | `elf_validity_cache_index_str()`(`:2216`)、`elf_validity_cache_strtab()`(`:2375`) |
| `.shstrtab` 必须 `SHT_STRTAB`、NUL 结尾、每个 `sh_name` 在界内 | `elf_validity_cache_secstrings()`(`:2022`) |
| 重定位类型 | x86-64 只用 `SHT_RELA`(`CONFIG_MODULES_USE_ELF_RELA`,`arch/Kconfig:1142`);`apply_relocations()`(`:1607`)对 `SHT_REL` 调 `apply_relocate()`,对 `SHT_RELA` 调 `apply_relocate_add()` |
| x86 支持的重定位 | `write_relocate_add()`(`arch/x86/kernel/module.c:177`):`R_X86_64_NONE`、`64`、`32`、`32S`、`PC32`/`PLT32`、`PC64`;溢出或目标位置非零(双重重定位)报 `overflow in relocation type` / `Invalid relocation target` |
| 特殊符号名 | `init_module`/`cleanup_module`(`module_init()`/`module_exit()` 的别名)、`__this_module`、`__ksymtab_<sym>`、`__kstrtab_<sym>`、`__kstrtabns_<sym>`、`__crc_<sym>`、`__flags_<sym>`、`__param_<name>`、`__param_str_<name>`、`____versions`、`____version_ext_crcs/names`、`__tracepoint_<name>`/`__tracepoint_ptr_<name>` |
| 设备表别名 | `MODULE_DEVICE_TABLE()`(`include/linux/module.h:255`)生成 `static typeof(name) __mod_device_table__kmod_<模块名>__<type>__<name>` 别名符号;modpost `handle_moddevtable()`(`scripts/mod/file2alias.c:1537`)解析这个符号名找到表并生成 `MODULE_ALIAS()` |

### 2.10 签名尾部 — `include/uapi/linux/module_signature.h`、`scripts/sign-file.c`

```c
struct module_signature {          /* 12 字节 */
	__u8	algo;        /* 必须为 0 */
	__u8	hash;        /* 必须为 0 */
	__u8	id_type;     /* MODULE_SIGNATURE_TYPE_PKCS7 = 2 */
	__u8	signer_len;  /* 必须为 0 */
	__u8	key_id_len;  /* 必须为 0 */
	__u8	__pad[3];    /* 必须为 0 */
	__be32	sig_len;    /* PKCS#7 消息长度(大端) */
};
#define MODULE_SIGNATURE_MARKER "~Module signature appended~\n"   /* 28 字节 */
```

`scripts/sign-file`(`:320–349`)的追加顺序:**原始 ELF 内容 → PKCS#7 消息(CMS 签名,对整个 ELF 做摘要)→ `struct module_signature` → 标记字符串**。加载时 `module_sig_check()`(`kernel/module/signing.c:70`)比较文件尾 28 字节是否为标记,是则 `mod_verify_sig()`(`:43`):

1. 从尾部读出 `module_signature`,`mod_check_sig()`(`kernel/module_signature.c:21`)检查 `sig_len < 文件长度 - 12`、`id_type == PKCS7`、其余字段全零;
2. `info->len -= sig_len + 12`,签名部分从此不在 ELF 范围内,后续所有偏移校验都以截断后的 `len` 为准;
3. `verify_pkcs7_signature()` 用 secondary 密钥环验证 `mod[0..modlen)`。

因此**签名后的 `.ko` 不能再被 strip 或修改**(任何字节变化都会使签名失效,表现为 `-EKEYREJECTED` 或 `-ENODATA` 之外的错误);`CONFIG_MODULE_SIG_FORCE` 下无签名/无密钥的模块一律拒绝,否则只置 `TAINT_UNSIGNED_MODULE`。

### 2.11 整文件压缩

`CONFIG_MODULE_COMPRESS_ALL` 时 `scripts/Makefile.modinst:148–162` 在签名**之后**把安装副本压缩为 `.ko.gz`/`.ko.xz`/`.ko.zst`,压缩包里是"ELF + 签名"整体。内核侧 `CONFIG_MODULE_DECOMPRESS` 支持在 `finit_module(MODULE_INIT_COMPRESSED_FILE)` 时由 `module_decompress()`(`kernel/module/decompress.c:294`)解压到一 组页再 `vmap()`;支持的算法通过 `/sys/module/module/compression`(`compression_show()`,`:350`)暴露给用户态,kmod 据此决定是否传 `MODULE_INIT_COMPRESSED_FILE`。

## 3. 核心流程:加载器如何看待 `.ko`

### 3.1 ELF 校验链 — `elf_validity_cache_copy()`(`kernel/module/main.c:2431`)

| 顺序 | 函数 | 检查内容 |
| ---- | ---- | -------- |
| 1 | `elf_validity_cache_sechdrs()`(`:1941`) | 调 `elf_validity_ehdr()`;`e_shentsize`;节头表在界内;节 0 为空;每个非 `NOBITS` 节 `sh_offset + sh_size` 不溢出且在界内(`validate_section_offset()`,`:1862`) |
| 2 | `elf_validity_cache_secstrings()`(`:2022`) | `e_shstrndx` 合法、`SHT_STRTAB`、非空、NUL 结尾、所有 `sh_name` 在界内 |
| 3 | `elf_validity_cache_index_info()`(`:2088`) | `.modinfo` 至多一个(`find_any_unique_sec()`,忽略 `SHF_ALLOC`);取 `name=` 用于日志 |
| 4 | `elf_validity_cache_index_mod()`(`:2134`) | `.gnu.linkonce.this_module` 恰好一个、非 `NOBITS`、带 `SHF_ALLOC`、大小 == `sizeof(struct module)` |
| 5 | `elf_validity_cache_index_sym()`(`:2181`) | 恰好一个 `SHT_SYMTAB` |
| 6 | `elf_validity_cache_index_str()`(`:2216`) | `symtab->sh_link` 指向合法的 `SHT_STRTAB` |
| 7 | `elf_validity_cache_index_versions()`(`:2259`) | `MODULE_INIT_IGNORE_MODVERSIONS` 时清零索引;`__version_ext_crcs` 与 `__version_ext_names` 成对出现且数量匹配;`__versions` 索引 |
| 8 | `elf_validity_cache_index()` 末尾 | `.data..percpu` 索引(`find_pcpusec()`,`:486`) |
| 9 | `elf_validity_cache_strtab()`(`:2375`) | `.strtab` 非空、首尾 NUL、每个 `st_name` 在界内 |
| 10 | `elf_validity_cache_copy()` 末尾 | `info->mod = hdr + sechdrs[index.mod].sh_offset`,`info->name` 回退到 `mod->name` |

之后 `rewrite_section_headers()` 把每个节的 `sh_addr` 改写为"临时副本基址 + `sh_offset`",并清掉 `.modinfo`、`__versions`、`__version_ext_*` 的 `SHF_ALLOC`。

### 3.2 节的归类:`__layout_sections()`(`kernel/module/main.c:1679`)

```c
	static const unsigned long masks[][2] = {
		{ SHF_EXECINSTR | SHF_ALLOC, ARCH_SHF_SMALL },   /* text */
		{ SHF_ALLOC, SHF_WRITE | ARCH_SHF_SMALL },       /* rodata */
		{ SHF_RO_AFTER_INIT | SHF_ALLOC, ARCH_SHF_SMALL },/* ro_after_init */
		{ SHF_WRITE | SHF_ALLOC, ARCH_SHF_SMALL },       /* data */
		{ ARCH_SHF_SMALL | SHF_ALLOC, 0 }                /* small data */
	};
	static const int core_m_to_mem_type[] = { MOD_TEXT, MOD_RODATA, MOD_RO_AFTER_INIT, MOD_DATA, MOD_DATA };
	static const int init_m_to_mem_type[] = { MOD_INIT_TEXT, MOD_INIT_RODATA, MOD_INVALID, MOD_INIT_DATA, MOD_INIT_DATA };
```

每个 `SHF_ALLOC` 节按"必须有的标志 / 必须没有的标志"落入第一组匹配的类别,再按节名是否以 `.init`/`.exit` 开头选择 core 或 init 表;算出的 `{类别, 区内偏移}` 打包进 `sh_entsize` 的高 4 位与低位(`module_get_offset_and_type()`,`:1656`;`SH_ENTSIZE_TYPE_BITS = 4`,`kernel/module/internal.h:27`),`move_module()` 据此把节复制到 `mod->mem[type].base + offset`。对照 §1.1:`__ksymtab`(A)→ `MOD_RODATA`;`__jump_table`(WA,被 `module_mark_ro_after_init()` 标记)→ `MOD_RO_AFTER_INIT`;`__param`(WA)→ `MOD_DATA`;`.init.text`(AX)→ `MOD_INIT_TEXT`;`.modinfo`(A 被清除)→ 不分配。`SHF_WRITE|SHF_EXECINSTR` 同时出现的节在更早的 `module_enforce_rwx_sections()`(`kernel/module/strict_rwx.c:90`)就被拒绝。

### 3.3 从节到内存

`layout_and_allocate()`(`:2954`)→ `move_module()`(`:2799`)逐节 `memcpy` → `simplify_symbols()`(`:1529`)把每个符号的 `st_value` 改成最终地址(未定义符号查导出表)→ `apply_relocations()`(`:1607`)按 `.rela.*` 的 `sh_info` 找到目标节,逐条调 `write_relocate_add()` 写入 → `post_relocation()`(`:3018`)复制 percpu、`add_kallsyms()`、`module_finalize()`(x86 在此处理 `.altinstructions`、`.retpoline_sites`、`.return_sites`、`.cfi_sites`、`.orc_unwind*`,`arch/x86/kernel/module.c:226`)→ `complete_formation()`(`:3318`)收紧权限。

### 3.4 modpost 对 `.ko` 的构建期检查

| 检查 | 位置 | 规则 |
| ---- | ---- | ---- |
| 节不匹配 | `check_section_mismatch()`(`scripts/mod/modpost.c:1158`) | 普通代码/数据引用 `.init.*`(`ALL_INIT_SECTIONS`,`:810`)或 `.exit.*`(`ALL_EXIT_SECTIONS`,`:811`)是错误,除非目标在 `.ref.text`/`.ref.data` 或用 `__ref*` 标注;枚举 `enum mismatch`(`:824`)列出 `TEXTDATA_TO_ANY_INIT_EXIT`、`XXXINIT_TO_SOME_INIT`、`ANY_INIT_TO_ANY_EXIT`、`ANY_EXIT_TO_ANY_INIT`、`EXTABLE_TO_NON_TEXT` |
| 意外的非 alloc 节 | `check_section()`(`:781`)、`section_white_list[]`(`:752`) | `SHT_PROGBITS` 却没有 `SHF_ALLOC` 的节若不在白名单(`.comment*`、`.debug*`、`.note*`、`.got*`、`.discard.*` …)则告警:汇编里忘了写 `"ax"`/`"aw"` |
| 导出符号 | `check_exports()`(`:1772`) | 没有 CRC、命名空间不合法等 |
| 设备表 | `handle_moddevtable()` | 解析 `__mod_device_table__kmod_*` 符号,生成 `MODULE_ALIAS` |
| 模块名长度 / 重名 | `check_modname_len()`(`:1851`)、`scripts/modules-check.sh` | 超过 `MODULE_NAME_LEN - 1` 或多个同名 `.ko` 报错 |

### 3.5 签名的生成与校验

```text
构建:make modules_install(CONFIG_MODULE_SIG_ALL)或 make modules_sign
  └─ scripts/Makefile.modinst:108  scripts/sign-file <hash> <key> <x509> <module>
       └─ 对整个 ELF 做 CMS/PKCS#7 签名,追加 signature(12B)+ marker(28B)

加载:module_sig_check()                          kernel/module/signing.c:70
  ├─ 文件尾 28 字节 != marker → err = -ENODATA
  ├─ 等于 marker → mod_verify_sig()            :43
  │     ├─ mod_check_sig()                     kernel/module_signature.c:21
  │     └─ verify_pkcs7_signature(secondary keyring)
  ├─ err ∈ {-ENODATA, -ENOPKG, -ENOKEY}:
  │     sig_enforce → -EKEYREJECTED;否则 security_locked_down(LOCKDOWN_MODULE_SIGNATURE)
  └─ 其他 err(签名损坏、-ENOMEM…)→ 直接失败
```

带 `MODULE_INIT_IGNORE_MODVERSIONS`/`IGNORE_VERMAGIC` 的加载被视为"篡改过",不再尝试验签(`mangled_module`)。

## 4. 关键代码走读

### 4.1 `EXPORT_SYMBOL()` 在 `.ko` 中留下的三样东西

```c
/* include/linux/export.h:33 —— 源文件:中间记录,链接时被 DISCARD */
#define ___EXPORT_SYMBOL(sym, license, ns...)		\
	.section ".export_symbol","a"		ASM_NL	\
	__export_symbol_##sym:			ASM_NL	\
		.asciz license			ASM_NL	\
		.ascii ns "\0"			ASM_NL	\
		__EXPORT_SYMBOL_REF(sym)	ASM_NL	\
	.previous
```

```c
/* include/linux/export-internal.h:40 —— modpost 生成的 <m>.mod.c:最终形态 */
#define __KSYMTAB(name, sym, ns)						\
	asm("	.section \"__ksymtab_strings\",\"aMS\",%progbits,1"	"\n"	\
	    "__kstrtab_" #name ":"					"\n"	\
	    "	.asciz \"" #name "\""					"\n"	\
	    "__kstrtabns_" #name ":"					"\n"	\
	    "	.asciz \"" ns "\""					"\n"	\
	    "	.previous"						"\n"	\
	    "	.section \"___ksymtab+" #name "\", \"a\""		"\n"	\
		__KSYM_ALIGN						"\n"	\
	    "__ksymtab_" #name ":"					"\n"	\
	    __KSYM_REF(sym)						"\n"	\
	    __KSYM_REF(__kstrtab_ ##name)				"\n"	\
	    __KSYM_REF(__kstrtabns_ ##name)				"\n"	\
	    "	.previous"						"\n"	)
```

`__KSYM_REF` 在 PREL32 架构是 `.long sym - .`,否则 `.quad sym`/`.long sym`。

### 4.2 `rewrite_section_headers()` — `kernel/module/main.c:2542`

```c
	info->sechdrs[0].sh_addr = 0;
	for (i = 1; i < info->hdr->e_shnum; i++) {
		Elf_Shdr *shdr = &info->sechdrs[i];
		/* Mark all sections sh_addr with their address in the temporary image. */
		shdr->sh_addr = (size_t)info->hdr + shdr->sh_offset;
	}
	/* Track but don't keep modinfo and version sections. */
	info->sechdrs[info->index.vers].sh_flags &= ~(unsigned long)SHF_ALLOC;
	info->sechdrs[info->index.vers_ext_crc].sh_flags &= ~(unsigned long)SHF_ALLOC;
	info->sechdrs[info->index.vers_ext_name].sh_flags &= ~(unsigned long)SHF_ALLOC;
	info->sechdrs[info->index.info].sh_flags &= ~(unsigned long)SHF_ALLOC;
```

### 4.3 `module_get_offset_and_type()` — `kernel/module/main.c:1656`

```c
	long mask = ((unsigned long)(type) & SH_ENTSIZE_TYPE_MASK) << SH_ENTSIZE_TYPE_SHIFT;
	mod->mem[type].size += arch_mod_section_prepend(mod, section);
	offset = ALIGN(mod->mem[type].size, sechdr->sh_addralign ?: 1);
	mod->mem[type].size = offset + sechdr->sh_size;
	WARN_ON_ONCE(offset & mask);
	return offset | mask;          /* 高 4 位 = mod_mem_type,低位 = 区内偏移 */
```

### 4.4 `elf_validity_cache_index_mod()` — `kernel/module/main.c:2134`

```c
	mod_idx = find_any_unique_sec(info, ".gnu.linkonce.this_module");
	if (mod_idx <= 0) { pr_err("module %s: Exactly one .gnu.linkonce.this_module section must exist.\n", ...); return -ENOEXEC; }
	shdr = &info->sechdrs[mod_idx];
	if (shdr->sh_type == SHT_NOBITS) { ... return -ENOEXEC; }
	if (!(shdr->sh_flags & SHF_ALLOC)) { ... return -ENOEXEC; }
	if (shdr->sh_size != sizeof(struct module)) {
		pr_err("module %s: .gnu.linkonce.this_module section size must match the kernel's built struct module size at run time\n", ...);
		return -ENOEXEC;
	}
	info->index.mod = mod_idx;
```

### 4.5 `mod_verify_sig()` — `kernel/module/signing.c:43`

```c
	struct module_signature ms;
	size_t sig_len, modlen = info->len;
	if (modlen <= sizeof(ms))
		return -EBADMSG;
	memcpy(&ms, mod + (modlen - sizeof(ms)), sizeof(ms));   /* 倒数 12 字节 */
	ret = mod_check_sig(&ms, modlen, "module");
	if (ret) return ret;
	sig_len = be32_to_cpu(ms.sig_len);
	modlen -= sig_len + sizeof(ms);
	info->len = modlen;                                      /* ELF 有效长度 */
	return verify_pkcs7_signature(mod, modlen, mod + modlen, sig_len,
				      VERIFY_USE_SECONDARY_KEYRING, VERIFYING_MODULE_SIGNATURE, NULL, NULL);
```

### 4.6 `scripts/module.lds.S` 关键片段

```ld
SECTIONS {
	/DISCARD/ : { *(.discard) *(.discard.*) *(.export_symbol) *(.no_trim_symbol) }
	__ksymtab	0 : ALIGN(8) { *(SORT(___ksymtab+*)) }
	__kcrctab	0 : ALIGN(4) { *(SORT(___kcrctab+*)) }
	__kflagstab	0 : ALIGN(1) { *(SORT(___kflagstab+*)) }
	.ctors			0 : ALIGN(8) { *(SORT(.ctors.*)) *(.ctors) }
	.init_array		0 : ALIGN(8) { *(SORT(.init_array.*)) *(.init_array) }
	.altinstructions	0 : ALIGN(8) { KEEP(*(.altinstructions)) }
	__bug_table		0 : ALIGN(8) { KEEP(*(__bug_table)) }
	__jump_table		0 : ALIGN(8) { KEEP(*(__jump_table)) }
	__ex_table		0 : ALIGN(4) { KEEP(*(__ex_table)) }
#ifndef CONFIG_ARCH_WANTS_MODULES_TEXT_SECTIONS
	.text			0 : { *(.text .text.[0-9a-zA-Z_]*) }
#endif
	/* .bss / .data / .rodata 同样合并各自的 .foo.* 子节;未提及的节(如 .gnu.linkonce.this_module、.modinfo)作为孤立节原样保留 */
}
```

`CONFIG_ARCH_WANTS_MODULES_TEXT_SECTIONS`(parisc 32 位)不合并 `.text.*`,让每个函数所在节保持独立。

## 5. 配置与开关:影响 `.ko` 格式的选项

| 选项 | 对 `.ko` 的影响 |
| ---- | --------------- |
| `CONFIG_MODVERSIONS`(+`BASIC_MODVERSIONS`/`EXTENDED_MODVERSIONS`) | 生成 `__versions`(及 `__version_ext_*`)节;vermagic 加 `modversions`;modpost 从 `Module.symvers`/`.cmd` 文件取 CRC |
| `CONFIG_MODULE_SIG` / `_SIG_ALL` / `_SIG_FORCE` / `_SIG_HASH` | 允许验签 / 安装时自动签名 / 强制签名 / 摘要算法(决定 `sign-file` 行为与 `struct module_signature` 前的 PKCS#7 内容) |
| `CONFIG_MODULE_COMPRESS{,_GZIP,_XZ,_ZSTD,_ALL}`、`CONFIG_MODULE_DECOMPRESS` | 安装时压缩整个文件;内核能否解压 |
| `CONFIG_MODULE_UNLOAD` | `struct module` 是否含 `exit`/`refcnt`(影响节大小与 vermagic 的 `mod_unload`);`.exit*` 是否按 init 节布局 |
| `CONFIG_SMP`、`CONFIG_PREEMPT*`、`CONFIG_GCC_PLUGIN_RANDSTRUCT` | 只改 vermagic(RANDSTRUCT 还改 `struct module` 布局) |
| `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS` | `struct kernel_symbol` 12 字节 + `R_*_PC32`,否则 24 字节 + 绝对重定位 |
| `CONFIG_64BIT` | `struct modversion_info` 的 `crc` 为 8 字节、`name` 56 字节;32 位为 4 + 60 |
| `CONFIG_DEBUG_INFO_BTF_MODULES` | `scripts/gen-btf.sh` 追加 `.BTF`、`.BTF.base`(非 alloc;init 后 `mod->btf_data` 置空) |
| `CONFIG_STRICT_MODULE_RWX` | 加载时拒绝 W\|X 节,收紧 ROX/RO/NX |
| `CONFIG_ARCH_WANTS_MODULES_TEXT_SECTIONS` | 不合并 `.text.*` |
| `CONFIG_UNWINDER_ORC` | `scripts/module-common.c` 嵌入 `ORC_HEADER`,objtool 生成 `.orc_unwind*`(只读 `A`,`tools/objtool/orc_gen.c:128`) |
| `CONFIG_JUMP_LABEL`、`CONFIG_TRACEPOINTS`、`CONFIG_EVENT_TRACING`、`CONFIG_DYNAMIC_FTRACE`、`CONFIG_HAVE_STATIC_CALL_INLINE`、`CONFIG_KPROBES`、`CONFIG_DYNAMIC_DEBUG_CORE`、`CONFIG_KUNIT` … | 决定 `.ko` 中是否出现 `__jump_table`、`__tracepoints_ptrs`、`_ftrace_events`、`.static_call_sites`、`.kprobes.text`、`__dyndbg`、`.kunit_test_suites` 等节(全部由 `find_module_sections()` 按名收集) |
| `CONFIG_LIVEPATCH` | 允许 `livepatch=Y`;加载器保留 ELF 副本供 `klp_apply_section_relocs()` 使用带 `SHF_RELA_LIVEPATCH` 的重定位节 |

## 6. 与其他模块的交互

- **构建工具链**:genksyms/gendwarfksyms 产生 CRC,modpost 产生 `.mod.c`、`Module.symvers` 并做 §3.4 的检查,file2alias 产生别名,objtool 在 `.ko` 中补 `.static_call_sites`、`.retpoline_sites`、`.return_sites`、`.ibt_endbr_seal`、`.orc_unwind*`(均 `SHF_ALLOC` 只读,`tools/objtool/check.c:698`、`elf.c:1726`),pahole 产生 `.BTF`。
- **加载器与 execmem**:节最终落到 `mm/execmem.c` 分配的模块区,布局与权限见 [00-module-overview.md](./00-module-overview.md) §2.3。
- **kallsyms**:`layout_symtab()`(`kernel/module/kallsyms.c:113`)把 `.symtab`/`.strtab` 的副本放进 `MOD_RODATA`,供 `/proc/kallsyms` 与 `module_kallsyms_lookup_name()` 使用。
- **jump_label / tracepoint / ftrace / BPF**:各自在 `find_module_sections()` 取得节位置后于 `MODULE_STATE_COMING` 阶段注册。
- **安全子系统**:`sign-file` 用 `certs/` 下的 X.509 与私钥;IMA 对 `finit_module()` 读到的文件做 appraisal(`security_kernel_read_file()`);lockdown 通过 `security_locked_down()` 否决未签名模块。
- **用户态 kmod**:`modinfo` 读 `.modinfo`,`depmod` 读 `depends`/`alias` 生成 `modules.dep`/`modules.alias`,`insmod`/`modprobe` 打开文件调 `finit_module()`。

## 7. 实践:检查一个 `.ko`

```bash
# 1. 基本身份:应为 "ELF 64-bit LSB relocatable, x86-64"
file hello.ko
readelf -h hello.ko | rg "Type|Machine|Start of section headers|Number of section headers"

# 2. 节布局:关注 __ksymtab/__kcrctab/__kflagstab 对齐、.gnu.linkonce.this_module 大小、.modinfo 是否存在
readelf -S -W hello.ko

# 3. 元数据(等价于解析 .modinfo)
modinfo hello.ko                      # 或:objdump -sj .modinfo hello.ko | tail -n +4
strings -d hello.ko | rg "^(license|depends|vermagic|srcversion)="

# 4. 符号:导出表、CRC、参数、入口
readelf -s -W hello.ko | rg "__this_module|init_module|cleanup_module|__ksymtab_|__crc_|__flags_|__param_"

# 5. 重定位:x86-64 应全部是 .rela.*,无 .rel.*
readelf -r -W hello.ko | rg "^Relocation section" | sort | uniq -c | head

# 6. 签名:有签名时文件尾 28 字节应为标记;没有则不是签名模块
tail -c 28 hello.ko; echo
# 手工签名(与 modules_install 的 SIGN 步骤相同):
scripts/sign-file sha256 certs/signing_key.pem certs/signing_key.x509 hello.ko

# 7. BTF(开启 CONFIG_DEBUG_INFO_BTF_MODULES 时)
bpftool btf dump file hello.ko format c | head

# 8. 查看 struct module 初值(name 与 init/exit 指针)
readelf -x .gnu.linkonce.this_module hello.ko
```

| 现象 | 格式层面的原因 |
| ---- | -------------- |
| `Invalid ELF header type: 2 != 1` | 拿到了 `ET_EXEC`(`.so` 或可执行文件),不是 `ld -r` 产物 |
| `Invalid architecture in ELF header` | `e_machine` 与运行内核不符(例如 arm64 模块装到 x86) |
| `.gnu.linkonce.this_module section size must match ...` | `sizeof(struct module)` 不一致:内核头文件与运行内核不同,或 RANDSTRUCT 种子不同 |
| `version magic '...' should be '...'` | §2.4 任一片段不一致 |
| `disagrees about version of symbol X` / `no symbol version for X` | `__versions` 中的 CRC 与内核 `__kcrctab` 不符 / 模块缺 CRC |
| `exports duplicate symbol` | `__ksymtab` 与内核或其他模块的导出重名 |
| `module has no symbols (stripped?)` | `.symtab` 被 `strip` 删除;只能用 `strip --strip-debug`(即 `INSTALL_MOD_STRIP=1`) |
| `section ... has invalid WRITE\|EXEC flags` | 某节同时带 `W` 和 `X`,被 `CONFIG_STRICT_MODULE_RWX` 拒绝 |
| `unexpected non-allocatable section`(构建期告警) | 汇编节缺少 `"ax"`/`"aw"` 标志 |

## 8. 参考资料

- `Documentation/kbuild/modules.rst` —— 模块安装、`INSTALL_MOD_STRIP`、符号版本
- `Documentation/admin-guide/module-signing.rst` —— 签名工具、密钥与 `sig_enforce`
- `Documentation/kbuild/gendwarfksyms.rst` —— `CONFIG_GENDWARFKSYMS` 下的 CRC 生成
- `Documentation/kbuild/makefiles.rst` —— `obj-m`、`module-common.c` 的来源
- `elf(5)`、`readelf(1)`、`objdump(1)`、`modinfo(8)`、`sign-file` 脚本注释
- 相关文档:[00-module-overview.md](./00-module-overview.md)(`.ko` 的构建流水线与加载流程)、[01-build.md](../build/01-build.md)(Kbuild 整体)、[02-make-targets.md](../build/02-make-targets.md)(`modules_install`/`modules_sign`)、[42-mm-vmalloc.md](../memory/42-mm-vmalloc.md)(execmem 模块区)、[25-sysfs.md](../driver/25-sysfs.md)(`alias`/MODALIAS 自动加载)
