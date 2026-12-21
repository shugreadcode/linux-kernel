# 00 内核模块:整体架构、编译、加载与运行

> **对应源码**:`kernel/module/`(`main.c`、`kmod.c`、`signing.c`、`version.c`、`strict_rwx.c`、`decompress.c`、`tree_lookup.c`、`sysfs.c`、`procfs.c`、`kallsyms.c`、`stats.c`、`tracking.c`、`dups.c`、`livepatch.c`)、`include/linux/module.h`、`include/linux/moduleparam.h`、`include/linux/moduleloader.h`、`include/uapi/linux/module.h`、`include/linux/init.h`、`include/linux/vermagic.h`、`include/linux/export.h`、`kernel/params.c`、`mm/execmem.c`、`scripts/Makefile.build`、`scripts/Makefile.lib`、`scripts/Makefile.modpost`、`scripts/Makefile.modfinal`、`scripts/Makefile.modinst`、`scripts/mod/modpost.c`、`scripts/module-common.c`、`scripts/module.lds.S`、`Makefile`、`arch/x86/kernel/module.c`
> **内核版本**:v7.3.9

## 1. 概述

内核模块(kernel module,`.ko` 文件)是一段**在内核运行期间**才被载入、链接并执行的可重定位目标代码。它让内核不必把所有文件系统、设备驱动、网络协议和加密算法都编进 `vmlinux`:这些功能可以按需加载,不用的可以卸载,驱动也能在不重启的情况下升级。模块机制横跨三个阶段,由三组代码协作完成:

- **构建期(Kbuild)**:把源文件编译成带一批特殊节(`.modinfo`、`__versions`、`__ksymtab`、`.gnu.linkonce.this_module` …)的可重定位 ELF 文件 `.ko`,见 §3.1;
- **加载期(`kernel/module/`)**:用户态 `insmod`/`modprobe` 调用 `init_module(2)` 或 `finit_module(2)`,内核在 `load_module()` 中完成校验、节布局、内存分配、符号解析、重定位与权限收紧,再由 `do_init_module()` 调用模块的 `init`,见 §3.2–§3.3;
- **运行期**:模块通过 `module_param()` 暴露参数、通过 `EXPORT_SYMBOL()` 导出符号、通过 `try_module_get()`/`module_put()` 参与引用计数;`rmmod` 触发 `delete_module(2)`,执行 `exit` 后释放全部内存,见 §3.4。内核自身也能通过 `request_module()` 让用户态 `modprobe` 按需加载模块,见 §3.5。

```mermaid
flowchart LR
    subgraph B["构建期(Kbuild)"]
        S["hello.c<br/>module_init / module_exit"] -->|"obj-m := hello.o<br/>make -C <kernel> M=$PWD"| KO["hello.ko<br/>可重定位 ELF"]
    end
    subgraph U["用户态(kmod 工具集)"]
        I["insmod / modprobe"]
        R["rmmod"]
    end
    subgraph K["内核 kernel/module/"]
        SY1["init_module(2) / finit_module(2)"]
        LM["load_module()<br/>校验 · 布局 · 重定位 · 权限"]
        DI["do_init_module()<br/>mod->init()"]
        LIVE["MODULE_STATE_LIVE"]
        SY2["delete_module(2)"]
        FM["mod->exit() → free_module()"]
    end
    KO --> I --> SY1 --> LM --> DI --> LIVE
    LIVE --> R --> SY2 --> FM
    K -. "request_module()<br/>call_usermodehelper" .-> I
```

### 1.1 目录地图

| 文件 | 职责 |
| ---- | ---- |
| `kernel/module/main.c` | 加载器核心:ELF 校验、节布局、内存分配、符号解析、重定位、`do_init_module()`、`delete_module(2)`、`/sys/module/<name>/` 的 modinfo 属性。`kernel/module/Makefile:10` 以 `obj-y += main.o` 编入 |
| `kernel/module/kmod.c` | `request_module()` 家族:经 usermodehelper 调起 `/sbin/modprobe`,实现内核按需自动加载(`kernel/module/Makefile:12`) |
| `kernel/module/version.c` | `vermagic` 比较与符号 CRC 检查(`CONFIG_MODVERSIONS`) |
| `kernel/module/signing.c` | 模块签名校验(`CONFIG_MODULE_SIG`)、`sig_enforce` 参数 |
| `kernel/module/decompress.c` | `finit_module(MODULE_INIT_COMPRESSED_FILE)` 的 gzip/xz/zstd 解压 |
| `kernel/module/strict_rwx.c` | `CONFIG_STRICT_MODULE_RWX`:W^X 节标志检查;加载完成后把 text 设为 ROX、rodata 设为 RO、data 设为 NX |
| `kernel/module/tree_lookup.c` | 地址 → 模块的 latch 树查找,支撑 `__module_address()` |
| `kernel/module/kallsyms.c` | 模块符号表布局与 kallsyms 接入 |
| `kernel/module/sysfs.c` | `/sys/module/<name>/` 及其 `holders/`、`sections/`、`notes/` |
| `kernel/module/procfs.c` | `/proc/modules` |
| `kernel/module/stats.c` | `CONFIG_MODULE_STATS`:debugfs 统计与重复加载失败记录 |
| `kernel/module/tracking.c` | `CONFIG_MODULE_UNLOAD_TAINT_TRACKING`:记录已卸载的带 taint 模块 |
| `kernel/module/dups.c` | `CONFIG_MODULE_DEBUG_AUTOLOAD_DUPS`:合并并跟踪重复的 `request_module()` |
| `kernel/module/livepatch.c` | livepatch 模块保留 ELF 副本 |
| `kernel/params.c` | 模块参数/启动参数解析(`parse_args()`)与 `/sys/module/<name>/parameters/` |
| `mm/execmem.c` | 模块内存的实际来源 `execmem_alloc()`/`execmem_alloc_rw()` |
| `arch/x86/kernel/module.c` | 架构钩子:`apply_relocate_add()`、`module_finalize()`(alternatives、ORC、retpoline、CFI) |
| `include/linux/module.h` | `struct module`、`module_init()`/`module_exit()`、`MODULE_LICENSE()` 等 |
| `include/linux/moduleparam.h` | `module_param()` 家族、`struct kernel_param`、`MODULE_INFO()` |
| `scripts/mod/modpost.c` | 生成 `<m>.mod.c` 与 `Module.symvers`,检查节不匹配 |
| `scripts/Makefile.{build,modpost,modfinal,modinst}` | 模块四段流水线:编译 → modpost → 最终链接 → 安装 |

### 1.2 一个最小模块

后面各节都围绕这个例子展开:

```c
/* hello.c */
#include <linux/init.h>
#include <linux/module.h>

static int howmany = 1;
module_param(howmany, int, 0444);          /* /sys/module/hello/parameters/howmany */
MODULE_PARM_DESC(howmany, "打印次数");

static int __init hello_init(void)
{
	pr_info("hello: loaded, howmany=%d\n", howmany);
	return 0;                          /* 负值表示 init 失败,模块会被卸载;正值只告警 */
}

static void __exit hello_exit(void)
{
	pr_info("hello: unloaded\n");
}

module_init(hello_init);                 /* 展开为 init_module 的别名 */
module_exit(hello_exit);                 /* 展开为 cleanup_module 的别名 */
MODULE_LICENSE("GPL");                   /* 决定 taint 与可用符号范围 */
MODULE_DESCRIPTION("example");
```

对应的 `Makefile` 只有一行实质内容:`obj-m := hello.o`。编译、加载、运行与卸载的完整命令见 §7。

## 2. 关键数据结构

### 2.1 `struct module` — `include/linux/module.h:397`

每个已加载(或正在加载)的模块对应一个 `struct module`,它本身**位于 `.ko` 的 `.gnu.linkonce.this_module` 节里**,由 modpost 生成初值,加载器把它连同其他节一起搬到模块的 `MOD_DATA` 内存中,然后通过 `mod->list` 挂入全局链表 `modules`(`kernel/module/main.c:77`)。

| 字段 | 含义 |
| ---- | ---- |
| `state` | `enum module_state`,见 §2.2 |
| `list` | 挂入 `modules` 链表;读者在 RCU 读侧或 `module_mutex` 下遍历 |
| `name[MODULE_NAME_LEN]` | 模块名,`MODULE_NAME_LEN = 64 - sizeof(unsigned long)`(`include/linux/module.h:36`) |
| `mkobj`、`modinfo_attrs`、`version`、`srcversion`、`imported_namespaces`、`holders_dir` | sysfs 展示(`/sys/module/<name>/`) |
| `syms`、`crcs`、`flagstab`、`num_syms` | 本模块导出的符号(`__ksymtab*` 节) |
| `kp`、`num_kp` | `__param` 节中的 `struct kernel_param` 数组 |
| `using_gplonly_symbols` | 解析时用到了 GPL-only 导出符号,非 GPL 模块因此会被拒绝 |
| `sig_ok` | `CONFIG_MODULE_SIG`:签名校验通过 |
| `init` | 初始化函数,来自 `.mod.c` 中的 `.init = init_module` |
| `mem[MOD_MEM_NUM_TYPES]` | 七类内存区,见 §2.3 |
| `taints` | 本模块引入的 taint 位,与内核 `taint_flags` 同一编码 |
| `kallsyms`、`core_kallsyms` | init 阶段用 `kallsyms`,init 结束后切换到 `core_kallsyms` |
| `percpu`、`percpu_size` | `.data..percpu` 的 per-CPU 副本 |
| `tracepoints_ptrs`、`jump_entries`、`trace_events`、`ftrace_callsites`、`static_call_sites`、`kprobes_text_start` … | 各子系统在 init 前后需要处理的特殊节,由 `find_module_sections()` 收集 |
| `source_list` / `target_list` | 谁依赖我 / 我依赖谁(`CONFIG_MODULE_UNLOAD`) |
| `exit` | 卸载函数,来自 `.exit = cleanup_module` |
| `refcnt` | 引用计数,`module_refcount()` 返回 `refcnt - MODULE_REF_BASE` |
| `ctors`、`num_ctors` | `.init_array` / `.ctors` 构造函数 |

### 2.2 模块状态 — `include/linux/module.h:306`

```c
enum module_state {
	MODULE_STATE_LIVE,	/* Normal state. */
	MODULE_STATE_COMING,	/* Full formed, running module_init. */
	MODULE_STATE_GOING,	/* Going away. */
	MODULE_STATE_UNFORMED,	/* Still setting it up. */
};
```

状态转换与触发点见 §3.6。加载器的大多数检查都围绕 `state` 展开:`try_module_get()` 只对 `LIVE`/`COMING` 成功(`module_is_live()`),`delete_module()` 要求 `LIVE`,`__module_address()` 忽略 `UNFORMED` 的模块。

### 2.3 模块内存:`enum mod_mem_type` 与 `struct module_memory` — `include/linux/module.h:318`、`:356`

加载器不像用户态动态链接器那样按 ELF 节逐个映射,而是把所有 `SHF_ALLOC` 节按属性归并为七类,每类一块连续内存:

| 类型 | 内容 | 归属 | 权限(加载完成后) |
| ---- | ---- | ---- | ---- |
| `MOD_TEXT` | `.text*` 等可执行节 | core | ROX |
| `MOD_RODATA` | 只读数据 | core | RO+NX |
| `MOD_RO_AFTER_INIT` | `.data..ro_after_init`、`__jump_table`、`.static_call_sites` | core | init 期间 RW+NX,init 后 RO+NX |
| `MOD_DATA` | 可写数据(**含 `struct module` 本身**) | core | RW+NX |
| `MOD_INIT_TEXT` / `MOD_INIT_DATA` / `MOD_INIT_RODATA` | `__init`/`__initdata` 节 | init | init 成功后整块释放 |

`mod_mem_type_is_init()`/`mod_mem_type_is_text()` 等宏(`:331–:346`)把七类再分成 init/core、text/data 两组;`struct module_memory` 只记录 `base`、`size` 和 `is_rox`(是否由 execmem 直接以 ROX 分配)。

### 2.4 `struct load_info` — `kernel/module/internal.h:62`

加载过程中的"工作台",只在 `load_module()` 及其子函数间传递:

| 字段 | 含义 |
| ---- | ---- |
| `name`、`hdr`、`len` | 模块名与 ELF 文件在内核中的**临时副本**(`vmalloc` 或解压后的 `vmap`) |
| `mod` | 指向临时副本中的 `struct module`,节搬运后指向最终位置 |
| `sechdrs`、`secstrings`、`strtab` | 节头表、节名表、符号字符串表(`rewrite_section_headers()` 后 `sh_addr` 指向临时副本内地址) |
| `sig_ok` | 签名验证结果 |
| `pages`、`used_pages`、`max_pages` | `CONFIG_MODULE_DECOMPRESS`:解压输出的页集合 |
| `index.{sym,str,mod,vers,info,pcpu,vers_ext_crc,vers_ext_name}` | 关键节的索引,由 `elf_validity_cache_index()`(`kernel/module/main.c:2333`)填充 |

### 2.5 参数:`struct kernel_param` 与 `__param` 节 — `include/linux/moduleparam.h:82`、`:299`

`module_param(howmany, int, 0444)` 展开为:

```c
static const char __param_str_howmany[] = "howmany";
static struct kernel_param __param_howmany
__used __section("__param") __aligned(__alignof__(struct kernel_param))
= { __param_str_howmany, THIS_MODULE, &param_ops_int, 0444, -1, 0, { &howmany } };
```

`struct kernel_param_ops` 提供 `set()`/`get()`,`param_ops_int` 等由 `kernel/params.c` 的 `STANDARD_PARAM_DEF` 批量生成。`.modinfo` 中同时写入 `parmtype=howmany:int`(`__MODULE_PARM_TYPE`)与 `parm=howmany:打印次数`(`MODULE_PARM_DESC`),供 `modinfo` 展示。

### 2.6 `.ko` 中加载器关心的 ELF 节

下表只列出加载器直接消费的节;`.ko` 的完整格式(ELF 头校验项、各节的二进制布局与标志位、`vermagic` 组成、签名尾部)见 [01-ko-elf-format.md](./01-ko-elf-format.md)。

| 节 | 由谁产生 | 加载器中的用途 |
| ---- | -------- | -------------- |
| `.gnu.linkonce.this_module` | modpost `add_header()`(`scripts/mod/modpost.c:1864`)生成 `struct module __this_module` | `info->mod`;`find_any_unique_sec()` 于 `kernel/module/main.c:2139` |
| `.modinfo` | `MODULE_INFO(tag, info)` 宏(`include/linux/moduleparam.h:33`)写入 `tag=value\0` 字符串 | `vermagic`、`license`、`depends`、`intree`、`srcversion`、`import_ns`、`alias`、`softdep`、`parmtype`/`parm`;`get_modinfo()`(`kernel/module/main.c:1164`) |
| `__versions` | modpost `add_versions()`(`scripts/mod/modpost.c:1976`)记录未解析符号的 CRC | `check_version()`(`kernel/module/version.c:13`) |
| `__param` | `module_param()` | `mod->kp`;`find_module_sections()`(`kernel/module/main.c:2670`) |
| `__ksymtab` / `__kcrctab` / `__kflagstab` | modpost 生成 `KSYMTAB_FUNC/DATA`、`SYMBOL_CRC`、`SYMBOL_FLAGS`(`include/linux/export-internal.h:62`、`:65`、`:73`),由 `scripts/module.lds.S:17–19` 按名排序 | `mod->syms/crcs/flagstab`,供其他模块解析与 `verify_exported_symbols()` 查重 |
| `.data..percpu` | `DEFINE_PER_CPU()` | `percpu_modalloc()`(`kernel/module/main.c:455`)为每个 CPU 单独分配,`percpu_modcopy()` 复制 |
| `.symtab` / `.strtab` | 链接器 | `simplify_symbols()`(`kernel/module/main.c:1529`) |
| `.rela.*` | 链接器 | `apply_relocations()`(`kernel/module/main.c:1607`) |
| `__jump_table`、`__tracepoints_ptrs`、`_ftrace_events`、`__bug_table`、`__ex_table`、`.altinstructions`、`__dyndbg` … | 各子系统宏 | `find_module_sections()` 收集到 `struct module`,由 jump_label、tracepoint、ftrace、bug、extable、alternatives 等在 init 前处理 |

## 3. 核心流程

### 3.1 编译:从源码到 `.ko`

#### 3.1.1 声明模块:`obj-m` 与 `-DMODULE`

Kbuild 文件里 `obj-m := hello.o`(或 `obj-$(CONFIG_HELLO) += hello.o`,`tristate` 为 `m` 时才会编成模块)。`scripts/Makefile.build` 读入该文件后:

- `scripts/Makefile.build:51` 把同时出现在 `obj-y` 与 `obj-m` 中的目标从 `obj-m` 剔除(只编内建版本);
- `scripts/Makefile.lib:153` 的 `part-of-module` 判定某个 `.o` 是否属于模块;属于模块时 `modkern_cflags`(`scripts/Makefile.lib:156`)追加 `KBUILD_CFLAGS_MODULE := -DMODULE`(`Makefile:628`),`modname_flags`(`scripts/Makefile.lib:22`)追加 `-DKBUILD_MODNAME=hello -D__KBUILD_MODNAME=hello -DKBUILD_MODFILE=<路径>`。

`MODULE` 宏决定了 `include/linux/module.h` 中的关键分支:`module_init()`/`module_exit()` 取 `:131`/`:139` 的模块版本而非 `:89`/`:101` 的内建版本;`MODULE_PARAM_PREFIX` 为空(`include/linux/moduleparam.h:24`),所以参数名不带 `hello.` 前缀;`THIS_MODULE` 变成 `&__this_module`(`include/linux/init.h:174`)而非 `NULL`;`__exit` 不再被标记 `__used`(`include/linux/init.h:73–79`),没有 `module_exit()` 的模块不会保留 exit 节。

#### 3.1.2 三阶段流水线

```text
hello.c ──CC(-DMODULE -DKBUILD_MODNAME=hello)──▶ hello.o
                                                  │
           hello.mod ◀── 写出成员 .o 列表 ──────────┘   scripts/Makefile.build:295(cmd_mod)
                                                  │
        ┌──────────── 单目标模块 ───────────────────┤
        │  .o 即最终目标(LTO_CLANG 时额外 ld -r 转 ELF) │   scripts/Makefile.lib:255(cmd_ld_single)
        └──────────── 多目标模块 ───────────────────┤
           ld -r a.o b.o -o hello.o                 │   scripts/Makefile.build:499(LD [M])
                                                  ▼
   modpost:读 modules.order + 内核 Module.symvers       scripts/Makefile.modpost:135
      ├─▶ hello.mod.c(struct __this_module、__versions、depends、alias、srcversion)
      └─▶ Module.symvers(本模块导出符号的 CRC)
                                                  ▼
   ld -r -T scripts/module.lds hello.o hello.mod.o .module-common.o -o hello.ko
                                                      scripts/Makefile.modfinal:35(LD [M])
      可选:BTF 合并(CONFIG_DEBUG_INFO_BTF_MODULES)、tracepoint 校验、objtool
```

**第一阶段:编译与 `ld -r`**(`scripts/Makefile.build`)。每个 `.c` 先按普通内核对象的方式编译(`cc_o_c`),同时 `cmd_mod`(`scripts/Makefile.build:295`)把组成该模块的 `.o` 列表写入 `hello.mod`。多目标模块由 `$(multi-obj-m): %.o: %.mod FORCE`(`:509`)触发 `ld -r` 合并为一个 `hello.o`(`LD [M]`);单目标模块的 `.o` 本身就是最终目标,无需再链接,只有 `CONFIG_LTO_CLANG` 时才在编译后额外做一次 `ld -r` 把 LLVM IR 转为 ELF(`cmd_ld_single`,`scripts/Makefile.lib:255`,否则 objtool 与 modpost 无法处理 IR)。各目录的 `modules.order`(`:489`)逐级汇总成顶层的 `modules.order`,它决定 modpost 与最终链接的顺序,并被 `scripts/modules-check.sh` 检查重名。

**第二阶段:modpost**(`scripts/Makefile.modpost`、`scripts/mod/modpost.c`)。`modpost` 以 `-T modules.order`(`scripts/Makefile.modpost:66`)读入模块清单,结合内核的 `Module.symvers`(`-i`,`:127`;外部模块可再用 `KBUILD_EXTRA_SYMBOLS` 追加,`:131`),为每个模块生成 `<m>.mod.c`(`write_mod_c_file()`,`scripts/mod/modpost.c:2133`):

- `add_header()`(`:1864`):`MODULE_INFO(name, KBUILD_MODNAME)`、树内模块的 `intree=Y`、`staging`/`test` 标记,以及核心的 `struct module __this_module = { .name = KBUILD_MODNAME, .init = init_module, .exit = cleanup_module, .arch = MODULE_ARCH_INIT }`——是否生成 `.init`/`.exit` 取决于源码中是否定义了 `init_module`/`cleanup_module`,即是否写了 `module_init()`/`module_exit()`;
- `add_exported_symbols()`(`:1894`):把 `EXPORT_SYMBOL*()` 放在 `.export_symbol` 节中的条目转换成 `KSYMTAB_FUNC/DATA`、`SYMBOL_FLAGS`、`SYMBOL_CRC`;
- `add_versions()`(`:1976`)、`add_extended_versions()`:`__versions`/`__version_ext_*` 节;`sym_add_unresolved("module_layout")`(`:1670`)保证 `module_layout` 的 CRC 一定被记录;
- `add_depends()`(`:2010`):`depends=<模块名,逗号分隔>`,这是用户态 `modprobe`/`depmod` 计算依赖的依据;`add_srcversion()`(`:2039`);以及 `MODULE_DEVICE_TABLE` 产生的 `MODULE_ALIAS`。

同时 modpost 还做**节不匹配检查**(`check_section_mismatch()`,`:1158`):普通代码引用 `__init`/`__exit` 节是潜在 bug,因为前者会被释放、后者可能被丢弃;外部模块默认把这类问题当错误,可用 `KBUILD_MODPOST_WARN=1` 降级为警告。

**第三阶段:最终链接**(`scripts/Makefile.modfinal`)。`%.ko: %.o %.mod.o .module-common.o scripts/module.lds …`(`:50`),命令是 `ld -r -T scripts/module.lds`(`cmd_ld_ko_o`,`:35`)。`.module-common.o` 来自 `scripts/module-common.c`,提供 `MODULE_INFO(vermagic, VERMAGIC_STRING)`(`:21`)与 retpoline 标记;`scripts/module.lds.S` 负责把 `___ksymtab+*`、`___kcrctab+*`、`___kflagstab+*` 排序合并,并 `/DISCARD/` 掉 `.export_symbol` 等中间节。开启 `CONFIG_DEBUG_INFO_BTF_MODULES` 时再由 `scripts/gen-btf.sh` 合并 BTF(`:41`)。

`VERMAGIC_STRING`(`include/linux/vermagic.h:41`)由内核版本、`SMP`、`preempt`/`preempt_rt`、`mod_unload`、`modversions`、RANDSTRUCT 种子与编译器版本拼成,是加载时 `check_modinfo()` 比较的对象。

#### 3.1.3 树内模块与外部模块

| 场景 | 命令 | 说明 |
| ---- | ---- | ---- |
| 树内模块 | `make modules` 或 `make`(默认目标同时构建 `vmlinux` 与 `modules`) | `Makefile:789–809` 根据 `MAKECMDGOALS` 设置 `KBUILD_MODULES`/`KBUILD_BUILTIN`;`modules: modpost`(`:2159`)后执行 `Makefile.modfinal`(`:2161`) |
| 只编一个树内模块 | `make drivers/foo/foo.ko` | 单目标构建,含 modpost 与最终链接 |
| 准备内核树供外部模块使用 | `make modules_prepare` | `Makefile:1757`:`prepare` + 构建 `scripts/` 下的工具与 `scripts/module.lds`;不编 `Module.symvers`,树内模块仍需完整 `make modules` |
| 外部模块 | `make -C /lib/modules/$(uname -r)/build M=$PWD`(`M=` 即 `KBUILD_EXTMOD`,`Makefile:134`) | 默认目标为 `modules`(`:781`),强制 `KBUILD_MODULES := y`、`KBUILD_BUILTIN :=`(`:2083–2084`);`prepare` 阶段比对编译器与 pahole 版本(`:2095`),不一致只告警 |
| 外部模块输出到别处 | `MO=/path/out`(`KBUILD_EXTMOD_OUTPUT`,`Makefile:138`) | 若在内核目录内执行,默认输出到 `M=` 目录,否则输出到当前目录(`:195`) |
| 安装 | `make modules_install [INSTALL_MOD_PATH=…] [INSTALL_MOD_DIR=…]` | 见 §3.1.4 |

外部模块编译时 `scripts/Makefile.modpost` 会读入模块自己的 `Makefile`/`Kbuild`(获取 `KBUILD_EXTRA_SYMBOLS`,`:120`),并以内核构建目录下的 `Module.symvers` 为输入;缺失时只告警,后果是符号版本与依赖信息不全(`:135–143`)。

#### 3.1.4 安装:`modules_install`

`Makefile:2135` 调用 `scripts/Makefile.modinst`:

- 目标目录 `MODLIB = $(INSTALL_MOD_PATH)/lib/modules/$(KERNELRELEASE)`(`Makefile:1331`);树内模块放 `$(MODLIB)/kernel/`,外部模块默认放 `$(MODLIB)/updates/`(`INSTALL_MOD_DIR` 可改,`scripts/Makefile.modinst:46–49`;kmod 的 `depmod` 按 `updates/`、`kernel/`、`extra/` 的顺序搜索,因此 `updates/` 里的模块会覆盖树内同名模块——这是用户态 kmod 的约定,不在本源码树内);
- 每个 `%.ko` 依次执行 `INSTALL` → `STRIP`(`INSTALL_MOD_STRIP`,`:80–94`)→ `SIGN`(`:108`,仅 `CONFIG_MODULE_SIG_ALL=y` 或 `modules_sign` 目标;外部模块签名失败不中断,`:109`);
- `CONFIG_MODULE_COMPRESS_ALL` 时再压缩为 `.ko.gz/.xz/.zst`(`:56–59`、`:148–162`);
- 最后运行 `depmod`(`:127–136`,即 `scripts/depmod.sh`)生成 `modules.dep`、`modules.alias`、`modules.symbols` 等,供 `modprobe` 查依赖与别名。

### 3.2 加载:从系统调用到 `load_module()`

#### 3.2.1 两个系统调用

| | `init_module(2)` — `kernel/module/main.c:3651` | `finit_module(2)` — `kernel/module/main.c:3816` |
| --- | --- | --- |
| 参数 | `umod`、`len`、`uargs`(参数字符串) | `fd`、`uargs`、`flags` |
| 取得镜像 | `copy_module_from_user()`(`:2502`):`vmalloc` 后分块 `copy_from_user`,前后分别调 `security_kernel_load_data()`/`security_kernel_post_load_data()` | `kernel_read_file()` 直接读文件(`init_module_from_file()`,`:3758`),LSM/IMA 可对文件做评估 |
| flags | 固定 0 | `MODULE_INIT_IGNORE_MODVERSIONS`(1)、`MODULE_INIT_IGNORE_VERMAGIC`(2)、`MODULE_INIT_COMPRESSED_FILE`(4)(`include/uapi/linux/module.h:6–8`) |
| 并发 | 无去重 | `idempotent_init_module()`(`:3797`)以 inode 为 key,同一文件的并发加载只执行一次,其余等待并共享返回值 |
| 压缩 | 不支持 | 置 `MODULE_INIT_COMPRESSED_FILE` 时先 `module_decompress()`(`kernel/module/decompress.c:294`) |

两者都先经 `may_init_module()`(`:3223`):要求 `CAP_SYS_MODULE` 且 `modules_disabled == 0`,否则 `-EPERM`。用户态 kmod 工具集的 `insmod`/`modprobe` 在内核支持时优先走 `finit_module(2)`(压缩模块传入 `MODULE_INIT_COMPRESSED_FILE`),老内核则回退到自行读文件后调用 `init_module(2)`;`modprobe` 与 `insmod` 的区别仅在于前者先根据 `modules.dep`、`modules.alias` 与配置决定加载哪些模块、以什么参数加载(用户态行为,不属于本源码树)。

#### 3.2.2 `load_module()` 的步骤 — `kernel/module/main.c:3433`

| # | 调用 | 做什么 | 失败跳转 |
| --- | --- | --- | --- |
| 1 | `module_sig_check()` | 若文件尾有 `~Module signature appended~\n` 标记则截掉签名并验证;强制模式拒绝未签名模块(`kernel/module/signing.c:70`) | `free_copy` |
| 2 | `elf_validity_cache_copy()`(`:2431`) | 校验 ELF 头、节头、节名表、`.modinfo`/`this_module`/`.symtab`/`.strtab`/`__versions` 索引与 `.modinfo` 可读性;设置 `info->mod`、`info->name` | `free_copy` |
| 3 | `early_mod_check()`(`:3397`) | 黑名单(`module_blacklist=` 启动参数,`:2935`)、`rewrite_section_headers()`(`:2542`)、`check_modstruct_version()`、`check_modinfo()`(vermagic,`:2644`)、`module_patient_check_exists()`(`:3253`,同名模块正在加载则等待,已 `LIVE` 则 `-EEXIST`) | `free_copy` |
| 4 | `layout_and_allocate()`(`:2954`) | `module_frob_arch_sections()` → `module_enforce_rwx_sections()`(W\|X 节,`strict_rwx.c:90`)→ `module_mark_ro_after_init()` → `layout_sections()`(`:1751`,按 §2.3 归类并算偏移)→ `layout_symtab()`(`kallsyms.c:113`)→ `move_module()`(`:2799`,`module_memory_alloc()` 用 `execmem_alloc_rw()` 分配后逐节 `memcpy`) | `free_copy` |
| 5 | `add_unformed_module()`(`:3297`) | 状态置 `UNFORMED`,`mod_update_bounds()`,`list_add_rcu()` 入 `modules`,`mod_tree_insert()`;尽早占名,防止重复分配 | `free_module` |
| 6 | `module_augment_kernel_taints()`(`:2581`) | 根据 `.modinfo` 设置 taint,见 §3.2.5 | — |
| 7 | `percpu_modalloc()`、`module_unload_init()` | per-CPU 区分配;引用计数置 `MODULE_REF_BASE` 并为 init 期间持有一个引用 | `unlink_mod` |
| 8 | `find_module_sections()`(`:2670`)、`check_export_symbol_sections()` | 收集 `__param`、`__ksymtab`、`__jump_table` 等特殊节;校验导出符号节成对出现 | `free_unload` |
| 9 | `setup_modinfo()`(`:1811`) | 解析 `.modinfo` 中的 `version`、`srcversion`、`import_ns` 到 `struct module` | `free_modinfo` |
| 10 | `simplify_symbols()`(`:1529`) | 把每个符号的 `st_value` 变成最终地址:未定义符号经 `resolve_symbol_wait()` 查内核与其他模块的导出表,见 §3.2.3 | `free_modinfo` |
| 11 | `apply_relocations()`(`:1607`) → `post_relocation()`(`:3018`) → `flush_module_icache()`(`:2903`) | 架构相关的 `apply_relocate_add()`;排序 extable、复制 percpu、`add_kallsyms()`、`module_finalize()`(x86 在此应用 alternatives、retpoline、CFI、ORC,`arch/x86/kernel/module.c:226`);刷指令缓存 | `free_modinfo` |
| 12 | `strndup_user(uargs)`、`init_build_id()`、`ftrace_module_init()` | 复制参数字符串;ftrace 必须在 `UNFORMED` 状态初始化 | `free_arch_cleanup` |
| 13 | `complete_formation()`(`:3318`) | `verify_exported_symbols()` 查重;`module_bug_finalize`/`module_cfi_finalize`;收紧权限 `module_enable_rodata_ro()`/`module_enable_data_nx()`/`module_enable_text_rox()`(`strict_rwx.c:51`/`:76`/`:33`);状态置 `COMING` | `ddebug_cleanup` |
| 14 | `prepare_coming_module()`(`:3359`) | `ftrace_module_enable()`、`klp_module_coming()`、广播 `MODULE_STATE_COMING` 通知链 | `bug_cleanup` |
| 15 | `parse_args()`(`kernel/params.c:161`) | 解析 `insmod` 传入的参数;未知参数交给 `unknown_module_param_cb()`(`:3377`,识别 `async_probe` 与 `dyndbg`) | `coming_cleanup` |
| 16 | `mod_sysfs_setup()`(`kernel/module/sysfs.c:364`)、`copy_module_elf()`(livepatch)、`codetag_load_module()`、`free_copy()`、`trace_module_load()` | 建 `/sys/module/<name>/`;释放临时副本 | `sysfs_cleanup` 等 |
| 17 | `do_init_module()` | 执行 `mod->init()`,见 §3.3 | — |

各失败标签层层回滚,顺序与上表相反:`unlink_mod` 用 `list_del_rcu()` + `mod_tree_remove()` + `synchronize_rcu()` 摘除链表项;`free_module` 标签先 `mod_stat_bump_invalid()` 再 `module_deallocate()`(`:3002`)释放所有内存。失败会被记录:`CONFIG_MODULE_STATS` 的 `try_add_failed_module()`(`stats.c:240`)和 `/sys/kernel/debug/modules/stats`。

#### 3.2.3 符号解析与版本校验

未定义符号(`SHN_UNDEF`)在 `simplify_symbols()` 中逐个交给 `resolve_symbol_wait()`(`kernel/module/main.c:1316`,最多等 30 秒,处理依赖模块正在 `COMING` 的情况)→ `resolve_symbol()`(`:1260`,持 `module_mutex`):

1. `find_symbol()`(`:391`)按名字在内核与所有 `LIVE`/`COMING` 模块的导出表中查找(导出表来自 `__ksymtab`/`__ksymtab_gpl` 的合并,`__ksymtab_gpl` 已废弃并告警,`:2679`);命中的是 GPL-only 符号时置 `mod->using_gplonly_symbols = true`;
2. `inherit_taint()`(`:1240`):使用带 `TAINT_PROPRIETARY_MODULE` 等标记的模块导出的符号会把 taint 传染给本模块;
3. `check_version()`(`kernel/module/version.c:13`):`CONFIG_MODVERSIONS` 下比较 `__versions` 中的 CRC 与导出方的 `__kcrctab`,不一致则 `-EINVAL`,没有版本表则走 `try_to_force_load()`(`:1107`,需要 `CONFIG_MODULE_FORCE_LOAD` 并置 `TAINT_FORCED_MODULE`);
4. `verify_namespace_is_imported()`(`:1209`):导出符号若带 `EXPORT_SYMBOL_NS`,要求 `.modinfo` 中有 `import_ns=<ns>`,否则 `-EINVAL`(`CONFIG_MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS` 放行);
5. `ref_module()`(`:705`):符号属于另一个模块时,`strong_try_module_get()`(`:183`,要求对方不是 `GOING`)并 `add_module_usage()` 记入 `source_list`/`target_list`——这就是 `/proc/modules` 的依赖列和 `/sys/module/<name>/holders/` 的数据来源。

在此之前的版本检查有两道:`check_modinfo()`(`:2644`)比较 `vermagic`(`same_magic()`,`version.c:97`;启用 `CONFIG_MODVERSIONS` 时忽略第一段内核版本号,只比较其余特性位),`check_modstruct_version()`(`version.c:75`)则专门核对 `module_layout` 符号的 CRC,确保 `.ko` 是针对相同 `struct module` 布局编译的。

#### 3.2.4 内存与 W^X

`module_memory_alloc()`(`kernel/module/main.c:1341`)把文本类交给 `execmem_alloc_rw(EXECMEM_MODULE_TEXT)`,数据类交给 `EXECMEM_MODULE_DATA`(`include/linux/execmem.h:171`;实现见 `mm/execmem.c:485`),此时页面通常是可写可执行的,以便后续重定位;部分架构直接以 ROX 分配(`is_rox`),此时 `module_memory_restore_rox()` 负责在出错路径恢复。重定位完成后,`complete_formation()` 调用 `strict_rwx.c` 中的三个函数把权限收紧到 §2.3 表中的最终状态;`module_enforce_rwx_sections()` 还会拒绝任何同时带 `SHF_WRITE|SHF_EXECINSTR` 的节。

#### 3.2.5 签名与 taint

`module_sig_check()`(`kernel/module/signing.c:70`)只对未"篡改"(`MODULE_INIT_IGNORE_*` 会被视为篡改)的文件检查尾部标记 `MODULE_SIGNATURE_MARKER`(`include/uapi/linux/module_signature.h:15`)。验证失败分三类处理:无签名 `-ENODATA`、不支持的算法 `-ENOPKG`、没有对应密钥 `-ENOKEY`——这三类在 `module.sig_enforce=1`(`:23`,`/sys/module/module/parameters/sig_enforce`,只允许 0→1)时拒绝加载(`-EKEYREJECTED`),否则交给 `security_locked_down(LOCKDOWN_MODULE_SIGNATURE)` 并以 `TAINT_UNSIGNED_MODULE` 放行;其他错误(签名损坏、内存不足)一律失败。

`module_augment_kernel_taints()`(`kernel/module/main.c:2581`)根据 `.modinfo` 与签名结果设置 taint:

| 条件 | taint 位 |
| ---- | ------- |
| `.modinfo` 无 `intree=Y`(外部模块) | `TAINT_OOT_MODULE` |
| `license=` 不是 GPL 兼容字符串(`module_license_taint_check()`,`:1765`) | `TAINT_PROPRIETARY_MODULE`,且之后只能使用非 GPL-only 导出符号 |
| `staging=Y` | `TAINT_CRAP` |
| `livepatch=Y` | `TAINT_LIVEPATCH` |
| `test=Y` | `TAINT_TEST` |
| `CONFIG_MODULE_SIG` 下 `sig_ok == false` | `TAINT_UNSIGNED_MODULE` |
| 模块名为 `ndiswrapper`、`driverloader`、`lve` 等 | `TAINT_PROPRIETARY_MODULE` |

`module_flags()`(`:3836`)把这些位拼成 `/proc/modules` 最后一列和 oops 输出中 `Modules linked in:` 后的标志串。

### 3.3 运行:`do_init_module()` 与模块的日常

#### 3.3.1 执行 `init`

`do_init_module()`(`kernel/module/main.c:3088`)是模块真正"跑起来"的地方:

1. `do_mod_ctors()`(`:3035`)先执行 `.init_array`/`.ctors` 中的构造函数;
2. `do_one_initcall(mod->init)`(`init/main.c:1365`)在**调用者(insmod/modprobe 进程)的进程上下文**中运行 `init`,可以睡眠、分配 `GFP_KERNEL` 内存;`do_one_initcall` 会记录调用前后的 `preempt_count()` 与中断状态,不一致时打警告;`initcall_debug` 启动参数可打印每个模块 init 的耗时;
3. 返回 0 表示成功;负值表示失败(`-EEXIST` 被改写为 `-EBUSY`,因为 `-EEXIST` 留给"同名模块已存在");正值被视为违反 0/-E 约定,只警告;
4. 成功后状态置 `MODULE_STATE_LIVE`,广播 `MODULE_STATE_LIVE`,发送 `KOBJ_ADD` uevent,执行 `async_synchronize_full()`(除非指定了 `async_probe`,让模块自己用异步探测),`module_put()` 丢掉 init 期间的引用。

失败路径把状态置 `GOING`、广播 `MODULE_STATE_GOING`、`klp_module_going()`,然后 `free_module()` 回收全部内存。

#### 3.3.2 释放 init 节

init 成功后:`module_enable_rodata_ro_after_init()`(`strict_rwx.c:68`)把 `MOD_RO_AFTER_INIT` 设为只读;`mod_tree_remove_init()` 把 init 区从地址树摘除;`do_free_init()`(`:3053`)被排入工作队列 `init_free_wq`(`:81`),在工作线程中 `synchronize_rcu()` 后 `execmem_free()` 三个 init 区——`__init` 函数与 `__initdata` 在此之后不可再访问,这也是 modpost 要检查节不匹配的原因。`/sys/module/<name>/initsize` 在 init 完成后变为 0。

#### 3.3.3 参数:三条来源,一个落点

| 来源 | 路径 |
| ---- | ---- |
| `insmod hello.ko howmany=3` / `modprobe hello howmany=3` | `uargs` → `load_module()` 的 `parse_args()`(级别范围 `-32768..32767`)→ `parse_one()`(`kernel/params.c:117`)→ `kernel_param_lock(mod)` → `param_check_unsafe()` → `ops->set(val, kp)` |
| 内建模块的启动参数 `hello.howmany=3` | `start_kernel()` → `parse_args("Booting kernel", …)` 扫描 `__param` 节,前缀 `KBUILD_MODNAME.` 由 `MODULE_PARAM_PREFIX` 保证;模块本身的 `__param` 不在 vmlinux 中,所以模块参数不能通过命令行传给可加载模块 |
| 运行期 `echo 3 > /sys/module/hello/parameters/howmany` | `module_attr_store()`(`kernel/params.c:892`)→ 同样的 `ops->set()`,受 `module_param()` 的 `perm` 控制(0444 只读,0644 可写);`perm == 0` 时不创建 sysfs 文件(`module_param_sysfs_setup()`,`:702`) |

注意参数的 `set()` 在 `init` **之前**执行,模块若在 `set()` 中就访问硬件,此时模块尚未 `LIVE`。`-`/`--` 之后的字符串被忽略并告警。

#### 3.3.4 内建时 `module_init()` 去哪了

同一份源码编进 vmlinux 时(`MODULE` 未定义),`module_init(fn)` 变成 `__initcall(fn)`(`include/linux/module.h:89`),即 `device_initcall(fn)`(`include/linux/init.h:311`),函数指针被放进 `.initcall6.init` 节,由 `do_initcalls()`(`init/main.c:1440`)在 `start_kernel()` → `do_basic_setup()` 阶段逐级调用(详见 [03-init.md](../boot/03-init.md));`module_exit()` 变成 `__exitcall()`,内建模块不可卸载,exit 节在链接时被丢弃。模块中使用的 `early_initcall()`/`core_initcall()` 等级别宏全部退化为 `module_init()`(`include/linux/module.h:112–128`),因为可加载模块的 init 时机由加载时刻决定,没有级别可言。

#### 3.3.5 运行期可见的接口

| 接口 | 内容 | 实现 |
| ---- | ---- | ---- |
| `/proc/modules`(`lsmod` 读此文件) | `模块名 大小 引用计数 依赖列表 Live 地址 taint 标志`;`UNFORMED` 的模块不显示;地址受 `kallsyms_show_value()` 控制 | `m_show()`(`kernel/module/procfs.c:74`) |
| `/sys/module/<name>/` | `version`、`srcversion`、`import_ns`、`initstate`(`live`/`coming`/`going`)、`coresize`、`initsize`、`taint`、`refcnt`、`uevent` | `modinfo_attrs[]`(`kernel/module/main.c:1085`)、`mod_sysfs_setup()` |
| `/sys/module/<name>/parameters/` | 每个参数一个文件,权限来自 `module_param()` 的 `perm` | `kernel/params.c:702` |
| `/sys/module/<name>/holders/` | 依赖本模块的其他模块的符号链接 | `add_usage_links()`(`kernel/module/sysfs.c:249`) |
| `/sys/module/<name>/sections/`、`notes/` | 各节的地址、ELF notes | `add_sect_attrs()`(`:65`)、`add_notes_attrs()`(`:151`) |
| `/sys/module/module/parameters/` | `sig_enforce`、`enable_dups_trace` 等加载器自身的开关 | `signing.c:23`、`dups.c:32` |
| `/sys/kernel/debug/modules/` | `CONFIG_MODULE_STATS`:`stats` 及各计数器;`CONFIG_MODULE_UNLOAD_TAINT_TRACKING`:`unloaded_tainted` | `stats.c:426`、`tracking.c:122` |
| tracepoint | `module_load`、`module_free`、`module_get`、`module_put`、`module_request` | `include/trace/events/module.h`,`trace_module_load()` 等 |
| 内核 API | `find_module()`(`:443`)、`module_refcount()`(`:795`)、`try_module_get()`(`:935`)、`module_put()`(`:951`)、`__module_address()`(`:3904`,latch 树 `mod_find()`,`tree_lookup.c:103`)、`symbol_request()`(`include/linux/module.h:887`) | — |

### 3.4 卸载:`delete_module(2)` — `kernel/module/main.c:804`

`rmmod` 调用 `delete_module(name, flags)`,内核依次检查:

1. `CAP_SYS_MODULE` 且 `modules_disabled == 0`,否则 `-EPERM`;
2. `find_module()` 找不到 → `-ENOENT`;
3. `source_list` 非空(还有模块依赖我)→ `-EWOULDBLOCK`,必须先卸载它们;
4. `state != LIVE`(正在 init 或正在卸载)→ `-EBUSY`;
5. 有 `init` 却没有 `exit`(未写 `module_exit()`)→ `-EBUSY`,除非 `CONFIG_MODULE_FORCE_UNLOAD` 且 flags 带 `O_TRUNC`(`rmmod -f`);
6. `try_stop_module()`(`:772`):`try_release_module_ref()`(`:758`)尝试收回加载时持有的 `MODULE_REF_BASE`,若还有其他使用者(引用计数非 0,如已打开的字符设备、绑定的驱动)→ `-EWOULDBLOCK`(`rmmod` 显示 `Device or resource busy`);强制卸载时置 `TAINT_FORCED_RMMOD`;
7. 状态置 `MODULE_STATE_GOING`,释放 `module_mutex` 后在 rmmod 进程上下文执行 `mod->exit()`,依次广播 `MODULE_STATE_GOING`、`klp_module_going()`、`ftrace_release_mod()`、`async_synchronize_full()`;
8. 记录 `last_unloaded_module`(`print_modules()` 在 oops 时附带显示),`free_module()`(`:1417`):状态置 `UNFORMED`、`mod_sysfs_teardown()`、`module_unload_free()` 释放对其他模块的引用、`module_destroy_params()`、`list_del_rcu()` + `mod_tree_remove()` + `synchronize_rcu()`、`percpu_modfree()`、`free_mod_mem()` 释放七类内存(`MOD_DATA` 最后释放,因为 `struct module` 在其中)。

引用计数的两个基本操作:`try_module_get()` 只在 `module_is_live()` 时 `atomic_inc_not_zero()`,否则失败——这是防止在模块正在卸载时被新用户引用的关键;`module_put()` 用 `atomic_dec_if_positive()` 并在下溢时 `WARN`。`module_refcount()` 返回 `refcnt - 1`,所以刚加载完的模块计数为 0。

### 3.5 自动加载:`request_module()`

内核在需要某个能力但对应模块未加载时调用 `request_module("netdev-%s", name)`、`try_then_request_module(symbol_get(x), "symbol:" #x)`(`include/linux/kmod.h:22–25`),实现位于 `kernel/module/kmod.c`(本版本已从 `kernel/kmod.c` 移入 `kernel/module/`):

```text
request_module(fmt, …)
  └─ __request_module(wait=true, fmt, …)           kernel/module/kmod.c:132
       ├─ modprobe_path 为空 → -ENOENT(相当于禁用自动加载)
       ├─ security_kernel_module_request()
       ├─ down_timeout(&kmod_concurrent_max, 5*HZ)   最多 50 个并发 modprobe(:46)
       ├─ kmod_dup_request_exists_wait()             CONFIG_MODULE_DEBUG_AUTOLOAD_DUPS 合并重复请求
       └─ call_modprobe(name, wait)                  :72
            argv = { modprobe_path, "-q", "--", name, NULL }
            envp = { "HOME=/", "TERM=linux", "PATH=/sbin:/usr/sbin:/bin:/usr/bin", NULL }
            call_usermodehelper_exec(info, UMH_WAIT_PROC | UMH_KILLABLE)
```

`modprobe_path` 默认为 `CONFIG_MODPROBE_PATH`(`kernel/module/Kconfig:419`),可通过 `/proc/sys/kernel/modprobe`(`kernel/module/main.c:133`)改写,写空即关闭自动加载;`request_module_nowait()` 用 `UMH_WAIT_EXEC` 不等待结果。同步 `request_module()` 不允许在 async 工作线程中调用(`WARN_ON_ONCE(wait && current_is_async())`,`:144`),否则会与 `do_init_module()` 中的 `async_synchronize_full()` 死锁。设备模型通过 `MODULE_ALIAS` 与 uevent 的 `MODALIAS` 触发自动加载的细节见 [25-sysfs.md](../driver/25-sysfs.md)。

### 3.6 状态机

```mermaid
stateDiagram-v2
    [*] --> UNFORMED: add_unformed_module()
    note right of UNFORMED
        已入 modules 链表并占名
        kallsyms/__module_address 不可见
        strong_try_module_get 失败
    end note
    UNFORMED --> COMING: complete_formation()
    note right of COMING
        重定位与权限收紧完成
        可被其他模块解析符号
        try_module_get 可成功
    end note
    COMING --> LIVE: do_init_module() 成功
    COMING --> GOING: init 失败 / 通知链拒绝
    LIVE --> GOING: delete_module()
    GOING --> UNFORMED: free_module()
    UNFORMED --> [*]: 释放全部内存并唤醒 module_wq
```

## 4. 关键代码走读

### 4.1 `module_init()` / `module_exit()` 的两种展开 — `include/linux/module.h:131`、`:139`

```c
/* 可加载模块(MODULE 已定义) */
#define module_init(initfn)					\
	static inline initcall_t __maybe_unused __inittest(void)		\
	{ return initfn; }					\
	int init_module(void) __copy(initfn)			\
		__attribute__((alias(#initfn)));		\
	___ADDRESSABLE(init_module, __initdata);

#define module_exit(exitfn)					\
	static inline exitcall_t __maybe_unused __exittest(void)		\
	{ return exitfn; }					\
	void cleanup_module(void) __copy(exitfn)		\
		__attribute__((alias(#exitfn)));		\
	___ADDRESSABLE(cleanup_module, __exitdata);
```

`init_module`/`cleanup_module` 是全局符号,modpost 据此判断 `has_init`/`has_cleanup` 并在 `.mod.c` 中生成 `.init = init_module`、`.exit = cleanup_module`。`__inittest`/`__exittest` 只是让编译器检查函数签名必须是 `int (*)(void)` / `void (*)(void)`。

### 4.2 `load_module()` 骨架 — `kernel/module/main.c:3433`

```c
static int load_module(struct load_info *info, const char __user *uargs, int flags)
{
	err = module_sig_check(info, flags);           /* 1. 签名 */
	err = elf_validity_cache_copy(info, flags);    /* 2. ELF 校验 */
	err = early_mod_check(info, flags);            /* 3. vermagic/黑名单/重名 */
	mod = layout_and_allocate(info, flags);        /* 4. 布局 + 分配 + 搬运 */
	err = add_unformed_module(mod);                /* 5. UNFORMED 入链表 */
	module_augment_kernel_taints(mod, info);       /* 6. taint */
	err = percpu_modalloc(mod, info);              /* 7. percpu */
	err = module_unload_init(mod);
	err = find_module_sections(mod, info);         /* 8. 特殊节 */
	err = setup_modinfo(mod, info);                /* 9. .modinfo */
	err = simplify_symbols(mod, info);             /* 10. 符号解析 */
	err = apply_relocations(mod, info);            /* 11. 重定位 */
	err = post_relocation(mod, info);
	flush_module_icache(mod);
	args = strndup_user(uargs, ~0UL >> 1);         /* 12. 参数字符串 */
	ftrace_module_init(mod);
	err = complete_formation(mod, info);           /* 13. W^X,COMING */
	err = prepare_coming_module(mod);              /* 14. 通知链 */
	after_dashes = parse_args(mod->name, args, mod->kp, mod->num_kp,
				  -32768, 32767, mod, unknown_module_param_cb);
	err = mod_sysfs_setup(mod, info, mod->kp, mod->num_kp);   /* 16. sysfs */
	free_copy(info, flags);
	trace_module_load(mod);
	return do_init_module(mod);                    /* 17. 运行 init */
	/* ...若干 goto 标签负责逆序回滚,见 §3.2.2 ... */
}
```

### 4.3 `do_init_module()` 核心片段 — `kernel/module/main.c:3088`

```c
	do_mod_ctors(mod);
	/* Start the module */
	if (mod->init != NULL)
		ret = do_one_initcall(mod->init);
	if (ret < 0) {
		if (ret == -EEXIST)
			ret = -EBUSY;
		goto fail_free_freeinit;
	}

	/* Now it's a first class citizen! */
	mod->state = MODULE_STATE_LIVE;
	blocking_notifier_call_chain(&module_notify_list, MODULE_STATE_LIVE, mod);
	/* Delay uevent until module has finished its init routine */
	kobject_uevent(&mod->mkobj.kobj, KOBJ_ADD);
	if (!mod->async_probe_requested)
		async_synchronize_full();

	ftrace_free_mem(mod, mod->mem[MOD_INIT_TEXT].base,
			mod->mem[MOD_INIT_TEXT].base + mod->mem[MOD_INIT_TEXT].size);
	mutex_lock(&module_mutex);
	/* Drop initial reference. */
	module_put(mod);
	trim_init_extable(mod);
	rcu_assign_pointer(mod->kallsyms, &mod->core_kallsyms);
	ret = module_enable_rodata_ro_after_init(mod);
	mod_tree_remove_init(mod);
	/* ... 把三个 init 区交给工作队列 do_free_init() 异步释放 ... */
	mutex_unlock(&module_mutex);
	wake_up_all(&module_wq);          /* 唤醒 module_patient_check_exists() 中的等待者 */
```

### 4.4 `delete_module()` 的前置检查 — `kernel/module/main.c:804`

```c
	mod = find_module(name);
	if (!mod) { ret = -ENOENT; goto out; }

	if (!list_empty(&mod->source_list)) {
		/* Other modules depend on us: get rid of them first. */
		ret = -EWOULDBLOCK;
		goto out;
	}
	/* Doing init or already dying? */
	if (mod->state != MODULE_STATE_LIVE) {
		ret = -EBUSY;
		goto out;
	}
	/* If it has an init func, it must have an exit func to unload */
	if (mod->init && !mod->exit) {
		forced = try_force_unload(flags);
		if (!forced) { ret = -EBUSY; goto out; }
	}
	ret = try_stop_module(mod, flags, &forced);   /* 引用计数归零 → GOING */
	if (ret != 0)
		goto out;
	mutex_unlock(&module_mutex);
	/* Final destruction now no one is using it. */
	if (mod->exit != NULL)
		mod->exit();
```

### 4.5 `call_modprobe()` — `kernel/module/kmod.c:72`

```c
	char *module_name;
	int ret;
	char **argv = kmalloc(sizeof(char *[5]), GFP_KERNEL);
	module_name = kstrdup(orig_module_name, GFP_KERNEL);

	argv[0] = modprobe_path;
	argv[1] = "-q";
	argv[2] = "--";
	argv[3] = module_name;	/* check free_modprobe_argv() */
	argv[4] = NULL;

	info = call_usermodehelper_setup(modprobe_path, argv, envp, GFP_KERNEL,
					 NULL, free_modprobe_argv, NULL);
	ret = call_usermodehelper_exec(info, wait | UMH_KILLABLE);
	kmod_dup_request_announce(orig_module_name, ret);
	return ret;
```

### 4.6 `%.ko` 的最终链接规则 — `scripts/Makefile.modfinal:35`、`:50`

```make
quiet_cmd_ld_ko_o = LD [M]  $@
      cmd_ld_ko_o =							\
	$(LD) -r $(KBUILD_LDFLAGS)					\
		$(KBUILD_LDFLAGS_MODULE) $(LDFLAGS_MODULE)		\
		-T $(objtree)/scripts/module.lds -o $@ $(filter %.o, $^)

%.ko: %.o %.mod.o .module-common.o $(objtree)/scripts/module.lds \
	$(and $(CONFIG_DEBUG_INFO_BTF_MODULES),$(KBUILD_BUILTIN),$(objtree)/vmlinux) FORCE
	+$(call if_changed,ld_ko_o)
```

`ld -r` 产生可重定位目标而非可执行文件,这正是加载器能在内核里为它分配任意地址并重定位的前提;`-T scripts/module.lds` 把分散的 `___ksymtab+*` 等输入节归并成加载器认识的输出节。

## 5. 配置与开关

| 选项 / 开关 | 位置 | 影响 |
| ----------- | ---- | ---- |
| `CONFIG_MODULES` | `kernel/module/Kconfig:2`(`menuconfig`,`modules` 属性) | 是否启用模块支持;关闭后 `obj-m` 全部不编,`make M=` 报错(`Makefile:2118–2124`),`request_module()` 返回 `-ENOSYS` |
| `CONFIG_MODULE_FORCE_LOAD` | `:124` | 允许 `MODULE_INIT_IGNORE_VERMAGIC`/`IGNORE_MODVERSIONS` 与无 CRC 的强制加载,置 `TAINT_FORCED_MODULE` |
| `CONFIG_MODULE_UNLOAD` | `:132` | 允许 `delete_module()`;关闭后 `struct module` 无 `exit`/`refcnt`,`try_module_get()` 恒为真 |
| `CONFIG_MODULE_FORCE_UNLOAD` | `:140` | `rmmod -f`(`O_TRUNC`)无视引用计数 |
| `CONFIG_MODULE_UNLOAD_TAINT_TRACKING` | `:150` | 记录已卸载的 taint 模块 |
| `CONFIG_MODVERSIONS`(+`BASIC_`/`EXTENDED_MODVERSIONS`) | `:161`/`:225`/`:216` | 启用符号 CRC 校验与 `modversions` vermagic |
| `CONFIG_MODULE_SIG` / `_SIG_FORCE` / `_SIG_ALL` | `:252`/`:274`/`:283` | 签名校验 / 强制 / `modules_install` 时自动签名 |
| `CONFIG_MODULE_COMPRESS{,_GZIP,_XZ,_ZSTD,_ALL}` | `:340–382` | 安装时压缩模块 |
| `CONFIG_MODULE_DECOMPRESS` | `:392` | 内核能加载 `MODULE_INIT_COMPRESSED_FILE` |
| `CONFIG_MODULE_ALLOW_MISSING_NAMESPACE_IMPORTS` | `:406` | 缺少 `import_ns` 只告警 |
| `CONFIG_MODPROBE_PATH` | `:419` | `modprobe_path` 默认值(`/sbin/modprobe`) |
| `CONFIG_MODULES_TREE_LOOKUP` | `:459` | latch 树加速 `__module_address()` |
| `CONFIG_STRICT_MODULE_RWX` | `arch/Kconfig:1614` | W^X 节检查与权限收紧 |
| `CONFIG_KALLSYMS`、`CONFIG_DEBUG_INFO_BTF_MODULES`、`CONFIG_LIVEPATCH`、`CONFIG_JUMP_LABEL`、`CONFIG_FUNCTION_TRACER` 等 | 各自 Kconfig | 决定 `find_module_sections()` 收集哪些节、`.ko` 是否带 BTF |

运行期开关:

| 开关 | 位置 | 作用 |
| ---- | ---- | ---- |
| `kernel.nomodule` 启动参数 | `core_param(nomodule, …)`,`kernel/module/main.c:131` | 置 1 后禁止加载与卸载 |
| `/proc/sys/kernel/modules_disabled` | `:133` | 同上,只允许 0→1 |
| `/proc/sys/kernel/modprobe` | `:133` | 改写 `modprobe_path`,写空关闭自动加载 |
| `module_blacklist=<a,b>` 启动参数 | `core_param(module_blacklist, …)`,`:2952` | 拒绝加载黑名单模块 |
| `/sys/module/module/parameters/sig_enforce` | `kernel/module/signing.c:23` | 0→1 后未签名/无密钥的模块一律拒绝 |
| `/sys/module/module/parameters/enable_dups_trace` | `kernel/module/dups.c:32` | 打印重复的 `request_module()` 调用栈 |
| `initcall_debug` 启动参数 | `init/main.c`(`do_one_initcall`) | 打印每个模块 `init` 的耗时与返回值 |

## 6. 与其他模块的交互

- **Kbuild**:模块的四段流水线由 `scripts/Makefile.{build,modpost,modfinal,modinst}` 实现,整体构建模型见 [01-build.md](../build/01-build.md),目标清单见 [02-make-targets.md](../build/02-make-targets.md)。
- **execmem / vmalloc**:模块内存来自 `mm/execmem.c` 的模块专用地址范围(与 BPF JIT、trampoline 共用 execmem 框架),释放走 `execmem_free()`;细节见 [42-mm-vmalloc.md](../memory/42-mm-vmalloc.md)。
- **initcall**:内建模块的 `module_init()` 退化为 `device_initcall`,由 `do_initcalls()` 调用,见 [03-init.md](../boot/03-init.md)。
- **kallsyms / ftrace / jump_label / tracepoint / livepatch / CFI / alternatives**:各自通过 `find_module_sections()` 取得节位置,在 `MODULE_STATE_COMING`/`LIVE`/`GOING` 通知链或 `module_finalize()`/`post_relocation()` 阶段注册与撤销。
- **设备模型**:绝大多数驱动以模块形式存在,`MODULE_DEVICE_TABLE` 生成的别名驱动 udev/modprobe 自动加载,见 [22-driver-overview.md](../driver/22-driver-overview.md) 与 [25-sysfs.md](../driver/25-sysfs.md)。
- **usermodehelper**:`request_module()` 依赖 `call_usermodehelper_exec()` 在内核线程上下文启动 `modprobe`。
- **安全**:LSM 钩子 `security_kernel_load_data()`、`security_kernel_read_file()`、`security_kernel_module_request()`、`security_locked_down()`、IMA/IMA appraisal 都能在加载路径上否决模块。
- **sysfs / kobject**:`/sys/module/<name>/` 的生命周期由 `mod_sysfs_setup()`/`mod_sysfs_teardown()` 管理,`KOBJ_ADD` uevent 延迟到 init 成功之后。

## 7. 实践:编译、加载、运行、卸载与排错

以下命令均以 §1.2 的 `hello.c` 为例,内核构建目录为 `/lib/modules/$(uname -r)/build`。

### 7.1 编译

```bash
# 内核树需先 make modules_prepare(或完整构建过),且 Module.symvers 存在
cd ~/hello
make -C /lib/modules/$(uname -r)/build M=$PWD modules          # 生成 hello.ko、hello.mod.c、Module.symvers 等
make -C /lib/modules/$(uname -r)/build M=$PWD modules_install   # 安装到 /lib/modules/$(uname -r)/updates/
modinfo hello.ko                                                # 查看 vermagic、depends、parm、license(读 .modinfo)
modinfo -n hello                                                # modprobe 将使用的路径
```

### 7.2 加载与运行

```bash
sudo insmod ./hello.ko howmany=3        # 或 sudo modprobe hello howmany=3(需先安装并 depmod)
dmesg | tail                             # hello: loaded, howmany=3
cat /proc/modules | grep hello           # hello 16384 0 - Live 0x???????? (按 kptr_restrict 显示)
lsmod | grep hello
ls /sys/module/hello/                    # coresize initstate initsize parameters/ refcnt srcversion taint uevent version
cat /sys/module/hello/initstate          # live
cat /sys/module/hello/refcnt             # 0
cat /sys/module/hello/parameters/howmany # 3
sudo rmmod hello
dmesg | tail                             # hello: unloaded
```

### 7.3 常见错误对照

| 现象 | 内核侧原因(返回值) | 排查方向 |
| ---- | ------------------ | -------- |
| `Invalid module format` / `Exec format error` | `-ENOEXEC`:vermagic 不匹配(`version magic '…' should be '…'`)、ELF 校验失败、W\|X 节、`module_layout` CRC 不符 | `modinfo vermagic` 对比 `uname -r` 与内核 `.config`;检查是否用错内核头文件目录、`CONFIG_MODVERSIONS` |
| `Unknown symbol 'xxx' (err -2)` | `-ENOENT`:符号未被任何模块/内核导出 | 是否缺少 `EXPORT_SYMBOL`;是否为 GPL-only 而模块 license 不兼容;`Module.symvers` 是否缺失 |
| `disagrees about version of symbol` | `-EINVAL`:CRC 不一致 | 重新编译模块;确认用的是同一内核的 `Module.symvers` |
| `Key was rejected by service` | `-EKEYREJECTED`:`sig_enforce` 或 lockdown 下未签名/无密钥 | `scripts/sign-file` 签名,或检查 `certs/` 中的密钥 |
| `Operation not permitted` | `-EPERM`:无 `CAP_SYS_MODULE`、`modules_disabled=1`、黑名单 | `cat /proc/sys/kernel/modules_disabled`、启动参数 `nomodule`、`module_blacklist` |
| `File exists` / `Device or resource busy` | `-EEXIST`/`-EBUSY`:同名模块已加载或正在加载、正在卸载 | `lsmod`;等待其他加载完成 |
| `rmmod: Device or resource busy` | `-EWOULDBLOCK`:引用计数非 0 或被其他模块依赖 | `cat /sys/module/<name>/refcnt`、`ls /sys/module/<name>/holders/` |
| `No such file or directory`(modprobe) | 用户态找不到模块或别名 | `depmod -a`、`modinfo -n`、`modules.alias` |
| 加载后 dmesg 出现 `loading out-of-tree module taints kernel` | `TAINT_OOT_MODULE`,正常提示 | 树外模块的预期行为;`CONFIG_MODULE_SIG_FORCE` 下的签名问题需另行处理 |
| init 返回错误后模块消失 | `do_init_module()` 失败路径自动卸载 | 看 dmesg 中 init 自身的错误日志;返回值必须是 0 或负 errno |

## 8. 参考资料

- `Documentation/kbuild/modules.rst` —— 外部模块的编写、构建与安装
- `Documentation/kbuild/makefiles.rst` —— `obj-m`、`obj-y` 与 Kbuild 变量
- `Documentation/admin-guide/module-signing.rst` —— 模块签名与 `scripts/sign-file`
- `Documentation/admin-guide/tainted-kernels.rst` —— 各 taint 位的含义
- `Documentation/kbuild/kconfig-language.rst` —— `tristate` 与 `modules` 属性
- 手册页:`insmod(8)`、`modprobe(8)`、`rmmod(8)`、`lsmod(8)`、`modinfo(8)`、`depmod(8)`、`init_module(2)`、`delete_module(2)`
- 相关文档:[01-ko-elf-format.md](./01-ko-elf-format.md)(`.ko` 文件格式:ELF 节布局、特殊节、签名尾部)、[01-build.md](../build/01-build.md)(Kbuild 整体)、[02-make-targets.md](../build/02-make-targets.md)(`modules*` 目标)、[03-init.md](../boot/03-init.md)(initcall)、[42-mm-vmalloc.md](../memory/42-mm-vmalloc.md)(vmalloc/execmem)、[22-driver-overview.md](../driver/22-driver-overview.md)、[25-sysfs.md](../driver/25-sysfs.md)(uevent 与模块自动加载)
