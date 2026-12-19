# 01 内核构建系统(Kbuild)

> **对应源码**:`Makefile`、`Kbuild`、`scripts/Kbuild.include`、`scripts/Makefile.build`、`scripts/Makefile.lib`、`scripts/Makefile.vmlinux_a`、`scripts/Makefile.vmlinux_o`、`scripts/Makefile.vmlinux`、`scripts/Makefile.modpost`、`scripts/Makefile.modfinal`、`scripts/kconfig/`、`init/Kconfig`
> **内核版本**:v7.3.9

## 1. 概述

Kbuild 是内核自己的构建系统,由两个相对独立的子系统组成:

- **Kconfig** —— 配置语言与配置工具,负责回答"哪些代码要编进去";
- **Kbuild(Makefile 体系)** —— 递归 make 框架,负责"把这些代码编出来并链接成 `vmlinux`"。

两者的交汇点是 `.config`:Kconfig 读它、写它,Kbuild 把它翻译成 `include/generated/autoconf.h`(给 C 代码用)和 `include/config/auto.conf`(给 Makefile 用)。

对源码阅读而言,Kbuild 提供了两条非常实用的线索:

- **想知道某个 `.c` 有没有被编进内核**,看它所在目录的 `Makefile`/`Kbuild` 里的 `obj-y`/`obj-$(CONFIG_...)`;
- **想知道某个 `CONFIG_FOO` 是否可能生效**,沿着 `init/Kconfig` → `arch/$(ARCH)/Kconfig` 的 `source` 链找到它的定义。

## 2. 关键数据结构

Kbuild 的"数据结构"是 Make 变量,全部在 `scripts/Makefile.build:12-31` 初始化为空,防止从环境继承:

| 变量 | 含义 | 作用域 |
| ---- | ---- | ------ |
| `obj-y` | 编进 `vmlinux` 的目标文件/子目录 | 本目录 |
| `obj-m` | 编成可加载模块(`.ko`)的目标 | 本目录 |
| `lib-y` | 归档进 `lib.a` 的目标 | 本目录 |
| `always-y` / `always-m` | 无论配置如何都要构建的目标 | 本目录 |
| `targets` | 需要参与 `.cmd` 依赖跟踪的目标 | 本目录 |
| `subdir-y` / `subdir-m` | 需要递归进入的子目录 | 本目录 |
| `ccflags-y` / `asflags-y` / `ldflags-y` | 本目录的编译/汇编/链接附加参数 | 本目录及子目录 |
| `subdir-ccflags-y` 等 | 只对子目录生效的参数 | 子目录 |
| `hostprogs` / `userprogs` | 主机端/用户态辅助程序 | 本目录 |

配套的基础设施符号:

| 符号 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `$(build)` | `$(MAKE) -f scripts/Makefile.build obj=<dir>` 的缩写 | `scripts/Kbuild.include:113` |
| `kbuild-file` | 目录的构建脚本:`Kbuild` 优先,其次 `Makefile` | `scripts/Kbuild.include:65` |
| `if_changed` | "依赖或命令行变了才重编" | `scripts/Kbuild.include:197` |
| `if_changed_dep` | `if_changed` + `fixdep` 处理头文件依赖 | `scripts/Kbuild.include:204` |
| `if_changed_rule` | 按规则名执行 | `scripts/Kbuild.include:214` |
| `.cmd` 文件 | 保存上次编译的命令行与依赖,实现可靠的增量编译 | `scripts/Kbuild.include:201` |
| `include/config/auto.conf` | `CONFIG_FOO=y` 形式的 Make 友好配置 | `scripts/kconfig/confdata.c:292` |
| `include/generated/autoconf.h` | `#define CONFIG_FOO 1` 形式的 C 友好配置 | `scripts/kconfig/confdata.c:299` |
| `modules.order` | 模块链接顺序 | `scripts/Makefile.build:156` |
| `Module.symvers` | 导出符号与 CRC | `scripts/Makefile.modpost` |

## 3. 核心流程

### 3.1 两条主线

```mermaid
flowchart LR
    A["Kconfig 源文件<br/>init/Kconfig + arch/*/Kconfig"] -->|"make defconfig/menuconfig"| B["conf 工具<br/>scripts/kconfig/conf"]
    B --> C[".config"]
    C --> D["include/config/auto.conf<br/>include/generated/autoconf.h<br/>include/generated/rustc_cfg"]
    D --> E["Kbuild 递归 make"]
    E --> F["vmlinux + *.ko"]
```

### 3.2 配置阶段

`make menuconfig`(或其他 `*config` 目标)的执行路径:

1. 顶层 `Makefile` 在 `config-build` 分支里把目标转交给 `scripts/kconfig/Makefile`(`Makefile:767`):
   ```make
   %config: outputmakefile scripts_basic FORCE
   	$(Q)$(MAKE) $(build)=scripts/kconfig $@
   ```
2. `scripts/kconfig/Makefile` 先按 `config-prog`/`menuconfig-prog`/... 选定前端(`conf`/`mconf`/`nconf`/`gconf`/`qconf`),用 `hostprogs` 把它们编译出来。
3. 前端读取 `Kconfig`(默认是根目录 `Kconfig`,由 `KBUILD_KCONFIG` 覆盖),沿 `source` 指令把所有 `Kconfig` 文件汇成一棵树。
4. 写回 `.config`,并在 `syncconfig` 阶段生成三个派生产物。

`include/config/auto.conf` 的生成规则在 `Makefile:906`:

```make
%/config/auto.conf %/config/auto.conf.cmd %/generated/autoconf.h %/generated/rustc_cfg: $(KCONFIG_CONFIG)
	$(Q)$(kecho) "  SYNC    $@"
	$(Q)$(MAKE) -f $(srctree)/Makefile syncconfig
```

多目标模式规则保证 `syncconfig` 只跑一次。

### 3.3 构建阶段:递归下降

```mermaid
flowchart TD
    T["顶层 Makefile<br/>all: vmlinux"] --> P["prepare<br/>生成 asm-offsets.h / bounds.h"]
    P --> R["$(build)=.<br/>Makefile.build obj=."]
    R --> K["include ./Kbuild<br/>(根目录的 obj-y 列表)"]
    K --> D1["init/"]
    K --> D2["kernel/"]
    K --> D3["mm/"]
    K --> D4["arch/x86/"]
    K --> DN["drivers/ ..."]
    D1 --> B1["init/built-in.a"]
    D2 --> B2["kernel/built-in.a"]
    D3 --> B3["mm/built-in.a"]
    D4 --> B4["arch/x86/built-in.a"]
    DN --> BN["drivers/built-in.a"]
    B1 --> VA["vmlinux.a<br/>(thin archive)"]
    B2 --> VA
    B3 --> VA
    B4 --> VA
    BN --> VA
    VA --> VO["vmlinux.o"]
    VO --> V["vmlinux"]
```

递归的起点是根目录的 `Kbuild` 文件(`kbuild-file` 对 `obj=.` 解析成 `./Kbuild`),它只做一件事:列出要进入的子目录。

`Kbuild:93-117`(节选):

```make
# Ordinary directory descending
# ---------------------------------------------------------------------------

obj-y			+= init/
obj-y			+= usr/
obj-y			+= arch/$(SRCARCH)/
obj-y			+= $(ARCH_CORE)
obj-y			+= kernel/
obj-y			+= certs/
obj-y			+= mm/
obj-y			+= fs/
obj-y			+= ipc/
obj-y			+= security/
obj-y			+= crypto/
obj-$(CONFIG_BLOCK)	+= block/
obj-$(CONFIG_IO_URING)	+= io_uring/
obj-$(CONFIG_RUST)	+= rust/
obj-y			+= $(ARCH_LIB)
obj-y			+= drivers/
obj-y			+= sound/
obj-$(CONFIG_SAMPLES)	+= samples/
obj-$(CONFIG_NET)	+= net/
obj-y			+= virt/
```

每一行 `obj-y += dir/` 都会被 `scripts/Makefile.build` 翻译成"递归进入 `dir/`,并依赖 `dir/built-in.a`":

```make
# scripts/Makefile.build:76
obj-y		:= $(patsubst %/, %/built-in.a, $(obj-y))
```

### 3.4 从 `.o` 到 `vmlinux`

四步走(`Makefile:1361-1387`):

```make
vmlinux_a: $(KBUILD_VMLINUX_OBJS) scripts/head-object-list.txt FORCE
	$(Q)$(MAKE) -f $(srctree)/scripts/Makefile.vmlinux_a

vmlinux.a: vmlinux_a
	@:

vmlinux_o: vmlinux.a $(KBUILD_VMLINUX_LIBS)
	$(Q)$(MAKE) -f $(srctree)/scripts/Makefile.vmlinux_o

vmlinux.o: vmlinux_o
	@:

vmlinux: vmlinux.o $(KBUILD_LDS) modpost
	$(Q)$(MAKE) -f $(srctree)/scripts/Makefile.vmlinux
```

1. **`vmlinux.a`**:把所有子目录的 `built-in.a` 合成一个 thin archive(`$(AR) cDPrS --thin`,`scripts/Makefile.vmlinux_a:49`),避免大量重复的归档操作;
2. **`vmlinux.o`**:把 `vmlinux.a` 与 `$(KBUILD_VMLINUX_LIBS)` 合并为一个可重定位目标;
3. **`vmlinux`**:按 `KBUILD_LDS`(通常是 `arch/$(SRCARCH)/kernel/vmlinux.lds.S` 编译出的链接脚本)做最终链接;
4. **`modpost`**:与链接并行,检查符号导出与模块一致性。

### 3.5 模块的两阶段构建

模块需要知道"内置部分导出了哪些符号",所以天然分成两阶段(`scripts/Makefile.modpost` 开头的注释把这一点讲得很清楚):

| 阶段 | 产物 | 说明 |
| ---- | ---- | ---- |
| Stage 1 | `foo.o`、`foo.mod`、`modules.order` | 普通编译,`.mod` 记录该模块由哪些 `.o` 组成 |
| Stage 2 | `foo.mod.c`、`Module.symvers` | `modpost` 检查未定义符号、生成版本信息 |
| Stage 3 | `foo.ko` | `scripts/Makefile.modfinal` 把 `foo.o` 与 `foo.mod.c` 链接成最终模块 |

`.mod.c` 里塞的是 `vermagic`(内核版本、SMP、抢占模式、编译器版本)、`MODULE_LICENSE`、别名等,`modpost` 负责校验它们与当前内核一致。

## 4. 关键代码走读

### 4.1 顶层 `Makefile` 的分段

`Makefile` 有 2400 多行,但结构清晰,可以按注释块切成几段:

| 区块 | 行号 | 内容 |
| ---- | ---- | ---- |
| 版本号 | `Makefile:1-6` | `VERSION`/`PATCHLEVEL`/`SUBLEVEL`/`EXTRAVERSION`/`NAME` |
| sub-make 处理 | `Makefile:224-251` | 处理 `O=` 输出目录与 `--no-print-directory` |
| 目标分类 | `Makefile:283-378` | 区分 `no-dot-config-targets`、`single-targets`、`mixed-build` |
| 配置目标 | `Makefile:755-768` | `config`/`%config` 转交 `scripts/kconfig` |
| 构建目标 | `Makefile:771-1400` | `all`、`vmlinux`、`modules`、`prepare` |
| 模块/安装 | `Makefile:1400-1850` | `modules_install`、`headers_install`、`kselftest` |
| 帮助 | `Makefile:1851` | `make help` |

一个容易忽略但很实用的设计是**目标分类**(`Makefile:283-378`):

```make
clean-targets := %clean mrproper cleandocs
no-dot-config-targets := $(clean-targets) \
			 cscope gtags TAGS tags help% %docs check% coccicheck \
			 ...
single-targets := %.a %.i %.ko %.lds %.ll %.lst %.mod %.o %.rsi %.s %/
```

- `no-dot-config-targets`:不需要 `.config` 的目标(如 `make clean`、`make help`),这样在一个还没配置的树里也能跑;
- `single-targets`:单文件构建(`make mm/page_alloc.o`),会设置 `single-build=1`,让递归 make 只走必要路径;
- `mixed-build`:当用户同时给出 `*config` 和构建目标(如 `make oldconfig all`)时,顶层 Makefile 不直接处理,而是逐个重新调用自己(`Makefile:372-376`),避免 `.config` 在半路被读入。

### 4.2 `$(build)` 与 `scripts/Makefile.build`

`scripts/Kbuild.include:113`:

```make
# Shorthand for $(Q)$(MAKE) -f scripts/Makefile.build obj=
# Usage:
# $(Q)$(MAKE) $(build)=dir
build := -f $(srctree)/scripts/Makefile.build obj
```

`scripts/Makefile.build` 是每个目录的"入口脚本",它做四件事(`scripts/Makefile.build:1-40`):

1. 初始化所有 Kbuild 变量为空(防止环境变量污染);
2. `include $(objtree)/include/config/auto.conf` —— 让 Kbuild 文件里能写 `obj-$(CONFIG_FOO)`;
3. `include $(kbuild-file)` —— 读入本目录的 `Kbuild` 或 `Makefile`;
4. `include $(srctree)/scripts/Makefile.lib` —— 把 `obj-y` 等变量加工成 `real-obj-y`、`targets` 等。

其中 `kbuild-file` 的定义是(`scripts/Kbuild.include:65`):

```make
kbuild-file = $(or $(wildcard $(src)/Kbuild),$(src)/Makefile)
```

**`Kbuild` 优先于 `Makefile`**。这解释了一个容易困惑的现象:根目录同时有 `Makefile` 和 `Kbuild`,两者分工是 `Makefile` 提供基础设施、`Kbuild` 提供目录下降列表。整个树里 `Makefile` 有 3000 多个、`Kbuild` 只有 137 个 —— 新代码倾向于用 `Kbuild`,老目录保留 `Makefile`。

### 4.3 `obj-y` 如何变成 `built-in.a`

以 `init/Makefile` 为例:

```make
ccflags-y := -fno-function-sections -fno-data-sections

obj-y                          := main.o version.o mounts.o
ifneq ($(CONFIG_BLK_DEV_INITRD),y)
obj-y                          += noinitramfs.o
else
obj-$(CONFIG_BLK_DEV_INITRD)   += initramfs.o
endif
obj-$(CONFIG_GENERIC_CALIBRATE_DELAY) += calibrate.o
obj-$(CONFIG_INITRAMFS_TEST)   += initramfs_test.o

obj-y                          += init_task.o

mounts-y			:= do_mounts.o
mounts-$(CONFIG_BLK_DEV_RAM)	+= do_mounts_rd.o
mounts-$(CONFIG_BLK_DEV_INITRD)	+= do_mounts_initrd.o
```

这里展示了三个惯用法:

1. **`obj-$(CONFIG_FOO) += bar.o`** —— 最常见的条件编译。`CONFIG_FOO` 为 `y` 时展开成 `obj-y += bar.o`,为 `n` 或未定义时展开成 `obj-n += bar.o`(被忽略);
2. **`xxx-y` 组合变量** —— `mounts-y := do_mounts.o` 加上 `mounts-$(CONFIG_...)`,再由 `obj-y += $(mounts-y)` 一次性加入,避免写一长串 `obj-$(...)`;
3. **`ccflags-y`** —— 只对本目录生效的编译选项,`-fno-function-sections` 是因为 `init/` 里的代码要参与链接脚本的特殊段落。

`scripts/Makefile.build` 收到这些之后:

```make
# scripts/Makefile.build:51
obj-m := $(filter-out $(obj-y),$(obj-m))

# scripts/Makefile.build:89-96
multi-obj-y := $(call multi-search, $(obj-y), .o, -objs -y)
real-obj-y := $(call real-search, $(obj-y), .o, -objs -y)
```

- `multi-search` 识别"复合对象":如果存在 `$(foo-objs)` 或 `$(foo-y)`,说明 `foo.o` 由多个源文件拼成;
- `real-search` 把复合对象替换成它的组成部分,得到真正要编译的 `.o` 列表。

最后(`scripts/Makefile.build:149`):

```make
targets-for-builtin += $(obj)/built-in.a
```

本目录所有 `real-obj-y` 被 `ar` 成 `built-in.a`,供上层当作一个整体依赖。

### 4.4 `if_changed`:增量编译的正确性

内核的增量编译比普通项目复杂,因为**命令行本身也是依赖**。Kbuild 用 `.cmd` 文件解决:

```make
# scripts/Kbuild.include:197
if_changed = $(if $(if-changed-cond),$(cmd_and_savecmd),@:)

cmd_and_savecmd =                                                            \
	$(cmd);                                                              \
	printf '%s\n' 'savedcmd_$@ := $(make-cmd)' > $(dot-target).cmd
```

`if-changed-cond` 由三部分组成(`scripts/Kbuild.include:194`):

```make
if-changed-cond = $(newer-prereqs)$(cmd-check)$(check-FORCE)
```

- `newer-prereqs` —— 有没有比目标新的依赖(`$?` 去掉 PHONY);
- `cmd-check` —— 本次命令行与 `.cmd` 里保存的 `savedcmd_$@` 是否一致;
- `check-FORCE` —— 检查是否漏写 `FORCE` 依赖(漏了会导致增量构建失效,这是个常见错误,所以显式告警)。

`if_changed_dep` 在此基础上多调一次 `fixdep`:

```make
# scripts/Kbuild.include:204
if_changed_dep = $(if $(if-changed-cond),$(cmd_and_fixdep),@:)

cmd_and_fixdep =                                                             \
	$(cmd);                                                              \
	$(objtree)/scripts/basic/fixdep $(depfile) $@ '$(make-cmd)' > $(dot-target).cmd;\
	rm -f $(depfile)
```

`fixdep` 的作用是把编译器生成的 `.d` 文件里的头文件依赖**翻译成对 `auto.conf` 的依赖**。这样一旦 `CONFIG_FOO` 改变,所有 `#ifdef CONFIG_FOO` 的文件都会被正确重编 —— 否则仅靠 `.d` 文件是发现不了"配置变了"的。

### 4.5 Kconfig 语言基础

一个最小的配置项:

```
config MODVERSIONS
	bool "Set version information on all module symbols"
	depends on MODULES
	help
	  Usually, modules have to be recompiled whenever you switch to a new
	  kernel.
```

关键字含义:

| 关键字 | 作用 |
| ------ | ---- |
| `config <NAME>` | 定义一个配置项 |
| `menuconfig <NAME>` | 同 `config`,但可以带子菜单 |
| `bool` / `tristate` / `string` / `hex` / `int` | 类型;`tristate` 多一个 `m`(编成模块) |
| `"prompt"` | 类型后面的字符串即菜单里显示的提示 |
| `depends on X` | 依赖:只有 `X` 为真时本项才可见/可选 |
| `select X` | 反向依赖:本项选中时强制 `X=y`,忽略 `X` 自身的依赖 |
| `default y` | 默认值 |
| `help` | 帮助文本,缩进即内容 |
| `choice` / `endchoice` | 互斥选项组(如抢占模式) |
| `menu` / `endmenu` | 菜单分组 |
| `source "path"` | 引入另一个 Kconfig 文件 |

**`depends on` 与 `select` 的区别**是最容易踩坑的地方:`depends on` 是"我依赖你",`select` 是"我拉你一把"。`select` 会绕过被选者的依赖检查,所以只能用于没有额外依赖的底层符号 —— 否则会出现"选了 A 却没选 A 依赖的 B"的非法配置。

配置树的入口是根目录的 `Kconfig`(34 行:一个 `mainmenu` 加十几条 `source`),它引入 `init/Kconfig`、`drivers/Kconfig`、`mm/Kconfig` 等;`init/Kconfig` 再 `source "arch/Kconfig"`(`init/Kconfig:2311`),后者的第一句就是 `source "arch/$(SRCARCH)/Kconfig"`(`arch/Kconfig:10`)—— **架构相关的配置总是最先被解析**,这样才能覆盖后面通用文件的默认值(`arch/Kconfig:7-9` 的注释明确说明了这一点)。

### 4.6 `conf` 生成的三个产物

`scripts/kconfig/confdata.c:1177(conf_write_autoconf)`:

```c
int conf_write_autoconf(int overwrite)
{
	struct symbol *sym;
	const char *autoconf_name = conf_get_autoconfig_name();
	int ret;

	if (!overwrite && is_present(autoconf_name))
		return 0;

	ret = conf_write_autoconf_cmd(autoconf_name);
	if (ret)
		return -1;

	for_all_symbols(sym)
		sym_calc_value(sym);

	if (conf_touch_deps())
		return 1;

	ret = __conf_write_autoconf(conf_get_autoheader_name(),
				    print_symbol_for_c,
				    &comment_style_c);
	if (ret)
		return ret;

	ret = __conf_write_autoconf(conf_get_rustccfg_name(),
				    print_symbol_for_rustccfg,
				    NULL);
	if (ret)
		return ret;

	/*
	 * Create include/config/auto.conf. This must be the last step because
	 * Kbuild has a dependency on auto.conf and this marks the successful
	 * completion of the previous steps.
	 */
	ret = __conf_write_autoconf(conf_get_autoconfig_name(),
				    print_symbol_for_autoconf,
				    &comment_style_pound);
	if (ret)
		return ret;

	return 0;
}
```

三个产物的分工:

| 产物 | 内容 | 使用者 |
| ---- | ---- | ------ |
| `include/generated/autoconf.h` | `#define CONFIG_FOO 1` | C/Rust 源码 |
| `include/generated/rustc_cfg` | `--cfg CONFIG_FOO="y"` 形式 | Rust 编译器 |
| `include/config/auto.conf` | `CONFIG_FOO=y` 形式 | Kbuild Makefile |

注意最后一段注释:**`auto.conf` 必须最后写**。Kbuild 用它作为"配置已就绪"的标志,如果先写它、后写 `autoconf.h`,并行构建可能在头文件还没生成时就开始编译。

### 4.7 递归的尽头:`$(build)=.`

`Makefile:1426`:

```make
$(Q)$(MAKE) $(build)=. prepare
```

`prepare` 目标在构建任何东西之前先完成准备工作(`Makefile:1419-1429`):

```make
archprepare: outputmakefile archheaders archscripts scripts include/config/kernel.release \
	asm-generic $(version_h)
	$(Q)$(MAKE) $(build)=scripts

prepare0: archprepare
	$(Q)$(MAKE) $(build)=.

prepare: prepare0
```

其中 `scripts/` 下会编译出 `fixdep`、`modpost`、`objtool` 等主机工具;根目录的 `Kbuild` 则生成 `asm-offsets.h`、`bounds.h`、`timeconst.h` 等 —— 这些头文件必须先于任何 C 文件存在,所以放在 `prepare` 里。

## 5. 配置与开关

### 5.1 构建相关的环境变量与命令行

| 变量 | 作用 | 示例 |
| ---- | ---- | ---- |
| `ARCH` | 目标架构(默认为主机架构) | `make ARCH=arm64` |
| `CROSS_COMPILE` | 交叉工具链前缀 | `make CROSS_COMPILE=aarch64-linux-gnu-` |
| `LLVM=1` | 整套使用 LLVM 工具链 | `make LLVM=1` |
| `O=` | 输出目录(源码树外构建) | `make O=../build` |
| `V=` | 输出详细程度(`1` 打印完整命令,`2` 额外说明为何重建) | `make V=1` |
| `M=` / `KBUILD_EXTMOD` | 构建外部模块 | `make M=drivers/foo` |
| `C=` | 代码检查(`1` 只检查改动的文件,`2` 全部) | `make C=2` |
| `INSTALL_MOD_PATH` | 模块安装前缀 | `make INSTALL_MOD_PATH=/mnt/root modules_install` |

`V=2` 会打印"为什么重建"(`scripts/Kbuild.include` 里的 `why` 机制),排查增量编译问题时非常有用。

### 5.2 Kconfig 里的构建相关选项

| Kconfig | 作用 |
| ------- | ---- |
| `CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE` / `_SIZE` | `-O2` 还是 `-Os`(`Makefile:934-940`) |
| `CONFIG_LTO_CLANG_THIN` / `_FULL` | 链接时优化,改变 `vmlinux.a`/`vmlinux.o` 的生成方式 |
| `CONFIG_MODVERSIONS` | 为导出符号生成 CRC,`Module.symvers` 因此而生 |
| `CONFIG_MODULE_SIG` | 模块签名,影响 `modfinal` 阶段 |
| `CONFIG_DEBUG_INFO_BTF` | 生成 BTF,`resolve_btfids` 在 `prepare` 阶段运行 |
| `CONFIG_FUNCTION_TRACER` | 给 `KBUILD_CFLAGS` 加 `-pg` |
| `CONFIG_WERROR` | 把编译警告当错误 |
| `CONFIG_RUST` | 启用 Rust 支持,额外生成 `rustc_cfg` |

## 6. 与其他模块的交互

- **链接脚本**:`arch/$(SRCARCH)/kernel/vmlinux.lds.S` 决定各 `.text`/`.data`/`.init.*` 段的布局;`vmlinux.lds` 由 `*.lds.S` 经预处理 + 编译生成,`scripts/Makefile.build` 里有对应的 `%.lds` 规则。
- **objtool**:在编译期做栈帧与控制流校验(`CONFIG_STACK_VALIDATION`、`CONFIG_OBJTOOL`),由 `prepare: tools/objtool` 拉起。
- **modpost**:检查模块符号的导出/未定义,生成 `Module.symvers`。
- **fixdep**:把配置依赖注入 `.cmd` 文件,是"改了 `.config` 就能正确重编"的关键。
- **KASAN/KCSAN/KMSAN**:通过 `scripts/Makefile.kasan` 等往每条编译命令里注入参数,而不是修改各目录的 Makefile。
- **BPF**:vmlinux 链接后用 `pahole` 从 DWARF 生成 BTF,`CONFIG_DEBUG_INFO_BTF_MODULES` 还会为模块单独生成。
- **与源码阅读的关系**:看到 `obj-$(CONFIG_FOO) += bar.o`,就意味着 `bar.c` 只在 `CONFIG_FOO` 打开时才存在;反过来,想知道某个函数为什么"找不到",先查它所在目录的 Kbuild 文件和对应的 `CONFIG_`。

## 7. 参考资料

- `Documentation/kbuild/kbuild.rst` —— Kbuild 总览与环境变量
- `Documentation/kbuild/makefiles.rst` —— Kbuild 文件里能写什么(最常查的一篇)
- `Documentation/kbuild/kconfig-language.rst` —— Kconfig 语言完整语法
- `Documentation/kbuild/kconfig-macro-language.rst` —— Kconfig 中的宏
- `Documentation/kbuild/modules.rst` —— 模块构建与安装
- `Documentation/kbuild/reproducible-builds.rst` —— 可复现构建
- `Documentation/kbuild/llvm.rst` —— 使用 LLVM 构建
- 相关文档:
  - [00-boot.md](../boot/00-boot.md) —— 启动协议(镜像头里的 `init_size`、`kernel_alignment` 等字段都由构建系统生成)
  - [arch/x86/00-boot.md](../arch/x86/00-boot.md) —— bzImage 由 `arch/x86/boot/Makefile` 用 `dd` + `cat` 拼接
