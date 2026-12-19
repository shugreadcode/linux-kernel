# 架构相关文档索引

架构文档放在 `docs/arch/<arch>/` 下,子目录名与源码树 `arch/` 下的目录名保持一致(`x86`、`arm64`、`arm`、`riscv` …)。

架构文档与通用主题同名时,文件名尽量对应(如通用 `docs/boot/00-boot.md` ↔ `docs/arch/x86/00-boot.md`),便于交叉引用。

## x86

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [x86/00-boot.md](./x86/00-boot.md) | x86 启动流程 | `arch/x86/boot/header.S`、`arch/x86/boot/compressed/head_64.S`、`arch/x86/kernel/head_64.S`、`arch/x86/kernel/setup.c` |

## arm64

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [arm64/00-boot.md](./arm64/00-boot.md) | arm64 启动流程 | `arch/arm64/kernel/head.S`、`arch/arm64/kernel/pi/map_kernel.c`、`arch/arm64/kernel/setup.c`、`arch/arm64/mm/mmu.c` |

## arm

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [arm/00-boot.md](./arm/00-boot.md) | 32 位 ARM 启动流程 | `arch/arm/boot/compressed/head.S`、`arch/arm/kernel/head.S`、`arch/arm/kernel/head-common.S`、`arch/arm/mm/mmu.c` |

## riscv

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [riscv/00-boot.md](./riscv/00-boot.md) | riscv 启动流程 | `arch/riscv/kernel/head.S`、`arch/riscv/mm/init.c`、`arch/riscv/kernel/setup.c`、`arch/riscv/kernel/smpboot.c` |
