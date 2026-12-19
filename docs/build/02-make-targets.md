# 02 make 目标与定义位置

> **对应源码**:`Makefile`、`scripts/kconfig/Makefile`、`scripts/Makefile.clean`、`scripts/Makefile.package`、`scripts/Makefile.modinst`、`scripts/Makefile.modfinal`、`scripts/Makefile.headersinst`、`scripts/Makefile.dtbinst`、`arch/*/Makefile`、`arch/*/boot/Makefile`
> **内核版本**:v7.3.9

## 1. 概述

内核的 make 目标分散在五类文件里,没有统一的注册表:

| 定义位置 | 负责的目标 |
| -------- | ---------- |
| **`Makefile`(顶层)** | 默认目标、`vmlinux`、`modules`、`prepare`、清理、标签、静态检查、Rust、kselftest |
| **`scripts/kconfig/Makefile`** | 所有 `*config` 目标 |
| **`scripts/Makefile.<子系统>`** | 清理、打包、模块安装、头文件安装、设备树安装、模块最终链接 |
| **`arch/$(SRCARCH)/Makefile`** | 架构镜像(`bzImage`/`Image`/`zImage`)、架构 `install`、架构专属 defconfig |
| **`arch/$(SRCARCH)/boot/Makefile`** | 镜像的具体生成规则、软盘/光盘镜像 |

查目标定义位置有三条路:

1. **`make help`** —— 最权威的清单,它自己也会调用子 Makefile 的 `help` 目标(`Makefile:1858`、`Makefile:1943`、`Makefile:1946`、`Makefile:1949`);
2. **直接搜** —— `grep -n '^目标名:' Makefile scripts/*/Makefile arch/*/Makefile`;
3. **看目标分类** —— 顶层 `Makefile:293-305` 把目标按"是否需要 `.config`"分成几类,先定位类别再找具体文件。

## 2. 关键数据结构

make 目标不是"数据结构",但支撑目标系统的几个变量决定了每个目标的行为:

| 变量 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `clean-targets` | 清理类目标,不需要 `.config` | `Makefile:293` |
| `no-dot-config-targets` | 不需要 `.config` 的目标全集 | `Makefile:294` |
| `no-sync-config-targets` | 不触发 `syncconfig` 的目标 | `Makefile:303` |
| `single-targets` | 单文件构建目标(`%.o`、`%.ko`、`%/` 等) | `Makefile:305` |
| `need-config` | 是否要 `include auto.conf` | `Makefile:309` |
| `may-sync-config` | 是否允许自动同步配置 | `Makefile:310` |
| `single-build` | 单文件构建模式 | `Makefile:311` |
| `config-build` | 纯配置构建(不编译) | `Makefile:333` |
| `mixed-build` | 混合目标(配置 + 构建) | `Makefile:335` |
| `KBUILD_IMAGE` | 架构默认镜像名 | `arch/x86/Makefile:304`、`arch/arm64/Makefile:172`、`arch/riscv/Makefile:147`、`arch/arm/Makefile:257` |
| `archhelp` | 架构专属帮助文本 | `arch/x86/Makefile:351`、`arch/arm64/Makefile:227`、`arch/riscv/Makefile:203`、`arch/arm/Makefile:318` |

## 3. 核心流程

### 3.1 `make` 如何分派目标

```mermaid
flowchart TD
    M["make TARGET ..."] --> C{"目标分类<br/>Makefile:293-305"}
    C -->|"含 *config"| CB["config-build=1<br/>Makefile:333"]
    C -->|"含 clean/mrproper"| NC["need-config 关闭<br/>Makefile:309"]
    C -->|"含 %.o / %.ko / %/"| SB["single-build=1<br/>Makefile:342"]
    C -->|"两类以上"| MX["mixed-build=1<br/>Makefile:344"]
    MX --> LOOP["__build_one_by_one<br/>逐个重新调用 make"]
    CB --> K["Makefile:764-768<br/>$(MAKE) $(build)=scripts/kconfig $@"]
    NC --> CL["scripts/Makefile.clean"]
    SB --> BLD["$(build)=<dir><br/>Makefile.build"]
    C -->|"普通构建"| B["include auto.conf<br/>Makefile:812"]
    B --> V["all: vmlinux<br/>Makefile:838"]
    B --> MOD["modules<br/>Makefile:2170"]
    B --> PKG["scripts/Makefile.package"]
    B --> ARCH["arch/*/Makefile 追加目标"]
```

关键分支:

- **配置构建**(`config-build=1`):顶层 Makefile 只跑 `outputmakefile` + `scripts_basic`,然后把目标转交给 `scripts/kconfig/Makefile`(`Makefile:764-768`);
- **混合目标**(`mixed-build=1`):不直接处理,而是循环重新调用自己(`Makefile:372-376`),保证 `.config` 不会在半路被读入;
- **单文件构建**(`single-build=1`):只走必要的递归路径,`$(build)=<dir>` 直接定位到目标所在目录;
- **普通构建**:`include auto.conf` 之后,`all: vmlinux`(`Makefile:838`)成为默认目标,各架构 Makefile 再用 `all:` 追加自己的镜像。

### 3.2 一个目标的完整生命周期

以 `make bzImage`(x86)为例:

```
make bzImage
  └─ 顶层 Makefile:293-305  目标分类 → 不属于任何特殊类
  └─ Makefile:344           include auto.conf
  └─ Makefile:838           all: vmlinux(默认目标,未被选中)
  └─ arch/x86/Makefile:306  bzImage: vmlinux
       └─ Makefile:1387     vmlinux: vmlinux.o $(KBUILD_LDS) modpost
            └─ Makefile:1361 vmlinux_a
            └─ Makefile:1368 vmlinux_o
            └─ Makefile:1371 vmlinux.o
       └─ arch/x86/boot/Makefile:64  $(obj)/bzImage: setup.bin vmlinux.bin
            └─ arch/x86/boot/Makefile:19  targets := vmlinux.bin setup.bin setup.elf bzImage
```

## 4. 关键代码走读:目标清单与定义位置

> 约定:`路径:行号` 指向**规则定义行**(即 `target: prerequisites` 那一行),不是 help 文本。

### 4.1 默认与顶层构建目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make` / `make all` | 默认目标,构建 `vmlinux` + `modules` + 架构镜像 | `Makefile:838`(`all: vmlinux`)、`Makefile:1735`(`all: modules`)、`Makefile:1696`(`all: dtbs`)、架构 `all:` 见 §4.7 |
| `make vmlinux` | 裸内核,不带引导扇区 | `Makefile:1387` |
| `make vmlinux.a` | 所有 `built-in.a` 合成的 thin archive | `Makefile:1364` |
| `make vmlinux.o` | 可重定位的中间产物 | `Makefile:1371` |
| `make prepare` | 生成 `asm-offsets.h`、`bounds.h`、`utsrelease.h` 等,供外部模块使用 | `Makefile:1429` |
| `make scripts` | 构建主机工具(`fixdep`、`modpost`、`objtool` …) | `Makefile:1408` |
| `make modules_prepare` | 构建外部模块前的最小准备 | `Makefile:1757` |
| `make dir/` | 递归构建某目录下全部文件 | `single-targets` 中的 `%/`,`Makefile:305` |
| `make dir/file.o` / `.s` / `.i` / `.lst` / `.ll` / `.rsi` | 单文件目标 | `single-targets`,`Makefile:305` |
| `make dir/file.ko` | 单模块,含最终链接 | `Makefile:2201`(`$(single-ko)`)、`scripts/Makefile.modfinal:50`(`%.ko`) |

### 4.2 配置目标(全部定义在 `scripts/kconfig/Makefile`)

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make config` | 行式问答 | `scripts/kconfig/Makefile:47-56`(`config_rule` 宏展开) |
| `make menuconfig` | ncurses 菜单 | 同上,前端为 `mconf` |
| `make nconfig` | 另一套 ncurses 前端 | 同上,前端为 `nconf` |
| `make gconfig` | GTK+ 前端 | 同上,前端为 `gconf` |
| `make xconfig` | Qt 前端 | 同上,前端为 `qconf` |
| `make oldconfig` | 以现有 `.config` 为基础,只问新选项 | `scripts/kconfig/Makefile:84`(`simple-targets`) |
| `make olddefconfig` | 同上,新选项直接取默认值,不提问 | 同上 |
| `make allnoconfig` / `allyesconfig` / `allmodconfig` / `alldefconfig` / `randconfig` | 全否 / 全是 / 全模块 / 全默认 / 随机 | 同上 |
| `make listnewconfig` / `helpnewconfig` | 列出新选项 / 带帮助文本 | 同上 |
| `make yes2modconfig` / `mod2yesconfig` / `mod2noconfig` | 批量转换 y/m/n | 同上 |
| `make syncconfig` | 内部目标,同步配置产物 | 同上(官方注释说明已废弃外部使用) |
| `make defconfig` | 从 `arch/$(SRCARCH)/configs/$(KBUILD_DEFCONFIG)` 生成 | `scripts/kconfig/Makefile:92` |
| `make %_defconfig` | 从 `arch/*/configs/<name>_defconfig` 生成 | `scripts/kconfig/Makefile:101` |
| `make savedefconfig` | 导出最小化配置到 `defconfig` | `scripts/kconfig/Makefile:89` |
| `make localmodconfig` / `localyesconfig` | 按当前已加载模块裁剪配置 | `scripts/kconfig/Makefile:59` |
| `make tinyconfig` | 尽可能小的配置 | `scripts/kconfig/Makefile:116` |
| `make %.config` | 合并 `kernel/configs/` 或 `arch/*/configs/` 下的配置片段 | `scripts/kconfig/Makefile:110` |
| `make testconfig` | 跑 Kconfig 单元测试 | `scripts/kconfig/Makefile:122` |

架构专属的配置目标(定义在各架构 Makefile):

| 目标 | 架构 | 定义位置 |
| ---- | ---- | -------- |
| `make rv32_defconfig` / `rv32_nommu_virt_defconfig` | riscv | `arch/riscv/Makefile:196`、`:200` |
| `make rv32_randconfig` / `rv64_randconfig` | riscv | `arch/riscv/Makefile:186`、`:191` |
| `make multi_v7_lpae_defconfig` | arm | `arch/arm/Makefile:315` |
| `make virtconfig` | arm64 | `arch/arm64/Makefile:224` |

### 4.3 清理目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make clean` | 删除大部分生成物,保留 `.config` 与外部模块所需的支持文件 | `Makefile:2237`、具体删除逻辑在 `scripts/Makefile.clean` |
| `make mrproper` | `clean` + 删除 `.config` 与备份文件 | `Makefile:1813` |
| `make distclean` | `mrproper` + 删除编辑器备份与 patch 文件 | `Makefile:1823` |
| `make %clean` | 目录级清理(如 `make arch/x86/boot/clean`) | `Makefile:2234`(`$(clean-dirs)`) |
| `make vmlinuxclean` | 只删 `vmlinux` 相关中间产物 | `Makefile:1798` |
| `make objtool_clean` / `objtool_mrproper` | 清理 `objtool` | `Makefile:1613` |
| `make resolve_btfids_clean` / `bootconfig_clean` | 清理对应工具 | `Makefile:1604`、`:1622` |
| `make kselftest-clean` | 清理 kselftest | `Makefile:1642`(`kselftest-%`) |

### 4.4 模块目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make modules` | 构建所有 `obj-m` | `Makefile:2170`(规则体)、`Makefile:1751`/`:1754`/`:2159`(附加前置条件) |
| `make modules_install` | 安装到 `$(INSTALL_MOD_PATH)/lib/modules/$(KERNELRELEASE)` | `Makefile:2135` |
| `make modules_sign` | 对已安装模块签名 | `Makefile:2142`、`:2145` |
| `make modules_check` | 校验模块 | `Makefile:2165` |
| `make modules.order` | 生成模块顺序文件 | `Makefile:2154` |
| `make modpost` | 只跑符号后处理 | `Makefile:2178` |
| `make nsdeps` | 生成缺失的符号命名空间依赖 | `Makefile:2285` |

模块的最终链接规则在 `scripts/Makefile.modfinal:50`:

```make
%.ko: %.o %.mod.o .module-common.o $(objtree)/scripts/module.lds \
      $(and $(CONFIG_DEBUG_INFO_BTF_MODULES),$(KBUILD_BUILTIN),$(objtree)/vmlinux) FORCE
```

### 4.5 安装目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make headers` | 在 `usr/include` 下生成可安装的 UAPI 头 | `Makefile:1520` |
| `make headers_install` | 安装到 `$(INSTALL_HDR_PATH)` | `Makefile:1512` |
| `make vdso_install` | 安装未 strip 的 vDSO | `Makefile:1560` |
| `make dtbs_install` | 安装 DTB 到 `$(INSTALL_DTBS_PATH)` | `Makefile:1692`、`scripts/Makefile.dtbinst:40` |
| `make install` | 架构相关,见 §4.7 | 架构 Makefile |

### 4.6 设备树目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make dtbs` | 构建所有启用的 DTB | `Makefile:1674` |
| `make %.dtb` / `%.dtbo` / `%.yaml` | 单个 DTB / 覆盖层 / 绑定文档 | `Makefile:1667`、`:1670`、`:1661` |
| `make dt_binding_check` | 校验绑定文档与示例 | `Makefile:1714` |
| `make dt_binding_schemas` | 生成处理后的绑定 schema | `Makefile:1717` |
| `make dt_compatible_check` | 校验 `compatible` 字符串 | `Makefile:1721` |
| `make dt_style_selftest` | 跑 dt-check-style 的夹具测试 | `Makefile:1725` |
| `make dtbs_check` | 校验 DTS 源文件 | `Makefile:1690` |

### 4.7 架构镜像目标

每个架构用 `all: $(notdir $(KBUILD_IMAGE))` 把默认镜像挂进 `make all`:

| 架构 | `all` 规则 | `KBUILD_IMAGE` | 其他镜像目标 |
| ---- | ---------- | -------------- | ------------ |
| x86 | `arch/x86/Makefile:301`(`all: bzImage`) | `arch/x86/Makefile:304` → `arch/x86/boot/bzImage` | `install`(`arch/x86/Makefile:318`)、`bzdisk`/`fdimage`/`fdimage144`/`fdimage288`/`hdimage`/`isoimage`(`arch/x86/boot/Makefile:122-137`) |
| arm64 | `arch/arm64/Makefile:177` | `arch/arm64/Makefile:172` → `arch/arm64/boot/Image.gz` | `Image.gz`(`arch/arm64/boot/Makefile:28`)、`image.fit`/`vmlinuz.efi`(`arch/arm64/Makefile:181`)、`Image.%`(`:185`)、`install`/`zinstall`(`:195`) |
| riscv | `arch/riscv/Makefile:171` | `arch/riscv/Makefile:147` → `arch/riscv/boot/$(boot-image-y)` | `Image.gz`/`.bz2`/`.lz4`/`.lzma`/`.lzo`/`.zst`/`.xz`/`loader`/`vmlinuz.efi`(`arch/riscv/Makefile:174`)、`loader.bin`(`:173`)、`install`/`zinstall`(`:182`) |
| arm | `arch/arm/Makefile:280` | `arch/arm/Makefile:257` → `arch/arm/boot/zImage` | `bzImage`(`:290`)、`bootpImage`/`uImage`(`:297`)、`zImage`(`:298`)、`bp`(`:311`)、`install`/`zinstall`/`uinstall` |

x86 的 `bzImage` 具体规则在 `arch/x86/boot/Makefile:64`:

```make
$(obj)/bzImage: $(obj)/setup.bin $(obj)/vmlinux.bin FORCE
	$(call if_changed,image)
```

`image` 命令就是 `arch/x86/boot/Makefile:62` 的 `dd if=setup.bin ... ; cat vmlinux.bin` —— 这也是 x86 启动文档里讲的"bzImage 由两段拼接"的出处。

### 4.8 静态分析与检查目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make coccicheck` | Coccinelle 语义补丁检查 | `Makefile:2353` |
| `make clang-analyzer` / `clang-tidy` | clang 静态分析 / clang-tidy | `Makefile:2330` |
| `make compile_commands.json` | 生成 clang 工具链所需的编译数据库 | `Makefile:2317` |
| `make checkstack` | 找出栈占用过大的函数 | `Makefile:2371` |
| `make versioncheck` | 检查 `version.h` 使用 | `Makefile:2348` |
| `make includecheck` | 检查重复包含的头文件 | `Makefile:2343` |
| `make headerdep` | 检测头文件包含环 | `Makefile:1495` |
| `make kconfig-sym-check` | 检查悬空的 Kconfig 符号引用 | `Makefile:2356` |
| `make misc-check` | 杂项检查 | `Makefile:2057` |
| `make C=1` / `C=2` | `sparse` 检查(不是目标,是变量) | `scripts/Makefile.build` 中 `cmd_checksrc` |

### 4.9 标签、文档、Rust、自测目标

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make tags` / `TAGS` / `cscope` / `gtags` | 生成编辑器/交叉索引 | `Makefile:2264` |
| `make kernelrelease` | 输出版本字符串(配合 `make -s`) | `Makefile:2375` |
| `make kernelversion` | 输出 `Makefile` 里的版本号 | `Makefile:2378` |
| `make image_name` | 输出镜像名 | `Makefile:2381` |
| `make rustavailable` | 检查 Rust 工具链是否可用 | `Makefile:2018` |
| `make rustdoc` / `rusttest` | 生成 Rust 文档 / 跑 Rust 测试 | `Makefile:2025`、`:2030` |
| `make rustfmt` / `rustfmtcheck` | 格式化 / 检查格式 | `Makefile:2038`、`:2050` |
| `make rust-analyzer` | 生成 `rust-project.json` | `Makefile:2271` |
| `make kselftest` | 构建并运行内核自测 | `Makefile:1639` |
| `make kselftest-all` / `-install` / `-merge` | 自测的构建/安装/合并 | `Makefile:1642`(`kselftest-%`)、`Makefile:1646` |
| `make scripts_gdb` | 构建 gdb 辅助脚本 | `Makefile:2063` |
| `make sbom` | 生成软件物料清单 | `Makefile:2308` |
| `make help` | 打印帮助 | `Makefile:1851` |

### 4.10 打包目标(`scripts/Makefile.package`)

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make rpm-pkg` | 源码 + 二进制 RPM 包 | `scripts/Makefile.package:74` |
| `make srcrpm-pkg` / `binrpm-pkg` | 只打源码 / 只打二进制 RPM | 同上 |
| `make deb-pkg` | 源码 + 二进制 deb 包 | `scripts/Makefile.package:125` |
| `make srcdeb-pkg` / `bindeb-pkg` | 只打源码 / 只打二进制 deb | 同上 |
| `make snap-pkg` / `pacman-pkg` | snap / pacman 包 | `scripts/Makefile.package:138`、`:153` |
| `make dir-pkg` | 普通目录结构 | `scripts/Makefile.package:182` |
| `make tar-pkg` / `targz-pkg` / `tarbz2-pkg` / `tarxz-pkg` / `tarzst-pkg` | 各种压缩的 tarball | `scripts/Makefile.package:186`(`tar%-pkg` 覆盖压缩变体) |
| `make modules-cpio-pkg` | 模块的 cpio 归档 | `scripts/Makefile.package:207` |
| `make perf-tar-src-pkg` 等 | perf 源码 tarball | `scripts/Makefile.package:241` |
| `make %src-pkg` / `%pkg` | 顶层转发规则 | `Makefile:1837`、`:1839` |

### 4.11 外部模块目标

用 `make M=path` 或 `make -C path` 时走 `Makefile:2108-2142` 的分支:

| 目标 | 作用 | 定义位置 |
| ---- | ---- | -------- |
| `make M=dir` | 构建外部模块(默认目标为 `modules`) | `Makefile:781`(`__all: modules`)、`Makefile:2119`(未开 `CONFIG_MODULES` 时报错) |
| `make M=dir modules_install` | 安装外部模块 | `Makefile:2135` |
| `make modules_prepare` | 为外部模块准备内核树 | `Makefile:1757` |

## 5. 配置与开关

### 5.1 影响 make 行为的变量

| 变量 | 作用 | 处理位置 |
| ---- | ---- | -------- |
| `ARCH` | 目标架构 | `Makefile:407`(`ARCH ?= $(SUBARCH)`) |
| `CROSS_COMPILE` | 交叉工具链前缀 | 顶层 Makefile 不赋值,只文档化(`Makefile:399-404`);部分架构在 `arch/*/Makefile` 里用 `cc-cross-prefix` 推断(如 `arch/arc/Makefile:9`、`arch/mips/Makefile:54`) |
| `LLVM=1` | 使用 LLVM 工具链 | `Makefile:451-453` |
| `O=dir` | 源码树外构建 | `Makefile:212`(`abs_output`) |
| `V=0/1/2` | 输出详细程度 | `Makefile:98`(`KBUILD_VERBOSE`) |
| `M=dir` / `KBUILD_EXTMOD` | 外部模块目录 | `Makefile:149` |
| `C=1/2` | sparse 检查 | `scripts/Makefile.build`(`KBUILD_CHECKSRC`) |
| `INSTALL_MOD_PATH` | 模块安装前缀 | `Makefile` 的 `MODLIB` 定义 |
| `INSTALL_HDR_PATH` | 头文件安装前缀 | `Makefile` 的 `headers_install` |
| `INSTALL_PATH` | 内核镜像安装位置 | `Makefile` 的 `install` 相关 |
| `INSTALLKERNEL` | 自定义安装脚本 | `Makefile:560` |
| `KBUILD_EXTMOD_OUTPUT` | 外部模块的输出目录 | `Documentation/kbuild/kbuild.rst` |
| `KBUILD_OUTPUT` | 等价于 `O=` | `Documentation/kbuild/kbuild.rst` |
| `KBUILD_EXTRA_WARN` | 额外警告 | `Makefile` 的 `cmd_checkdoc` 等 |
| `LOCALVERSION` | 附加版本字符串 | `scripts/setlocalversion` |

### 5.2 目标生效的开关

某些目标只在配置打开时才存在:

| 目标 | 前置配置 | 定义位置 |
| ---- | -------- | -------- |
| `dtbs` | 架构启用了 `CONFIG_OF`(`dtstree` 非空) | `Makefile:1928`(help 中按 `dtstree` 判断) |
| `modules` | `CONFIG_MODULES` | `Makefile:2170` |
| `rustfmt`/`rustdoc`/`rusttest` | `CONFIG_RUST` | `Makefile:2038` 等 |
| `kselftest` | 无硬性配置要求,但需要 `tools/` | `Makefile:1639` |
| `sbom` | 需要 `KBUILD_IMAGE` | `Makefile:2308` |

## 6. 与其他模块的交互

- **与 `01-build.md` 的关系**:本文是"目标 → 定义位置"的索引,构建系统内部如何把 `obj-y` 变成 `vmlinux` 见 [01-build.md](./01-build.md)。
- **与 `00-boot.md` 的关系**:架构镜像目标(`bzImage`/`Image`/`zImage`)的产物就是启动协议里描述的镜像,其头部字段(`init_size`、`kernel_alignment`、`text_offset`)由构建系统生成。
- **与 arch Makefile 的关系**:架构 Makefile 通过 `all:`、`archprepare:`、`archclean:`、`archhelp` 四个钩子挂进通用流程,这些钩子的调用点分别在 `Makefile:838`(all)、`Makefile:1419`(archprepare)、`Makefile:1802`(archclean)、`Makefile:1949`(archhelp)。
- **与 scripts/Makefile.\* 的关系**:顶层 Makefile 只做分派,实际动作由 `scripts/Makefile.<name>` 完成,典型例子是 `$(MAKE) -f $(srctree)/scripts/Makefile.package $@`(`Makefile:1839`)。

## 7. 参考资料

- `make help` —— 最权威的目标清单(内部依次调用 `scripts/kconfig/Makefile help`、`scripts/Makefile.package help`、`Documentation/Makefile dochelp`、`$(archhelp)`)
- `Documentation/kbuild/kbuild.rst` —— 环境变量与 `KBUILD_*` 开关
- `Documentation/kbuild/makefiles.rst` —— Kbuild 文件语法
- `Documentation/kbuild/modules.rst` —— 外部模块与模块安装
- `Documentation/kbuild/headers_install.rst` —— 头文件安装
- 相关文档:
  - [01-build.md](./01-build.md) —— 构建系统内部机制
  - [00-boot.md](../boot/00-boot.md) —— 启动协议与镜像头
