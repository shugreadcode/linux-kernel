# 01 eBPF 指令集与程序表示

> **对应源码**:`include/uapi/linux/bpf.h`、`include/uapi/linux/bpf_common.h`、`include/linux/filter.h`、`include/linux/bpf.h`(`struct bpf_prog`、`struct bpf_prog_aux`)、`kernel/bpf/core.c`、`kernel/bpf/verifier.c`
> **内核版本**:v7.3.9

## 1. 概述

指令集是 verifier、解释器、JIT 三者之间的**公共契约**:用户态编译器(llvm)按它生成字节码;verifier 按 `code` 字节逐条模拟;解释器(`___bpf_prog_run()`)和各架构 JIT 按同一张 256 项的 opcode 表翻译。编码定义在 `include/uapi/linux/bpf.h`(用户态可见部分)与 `include/linux/filter.h`(内核内部构造宏、伪寄存器与内部 opcode)。

在内核里,一段程序就是一个 `struct bpf_prog`:固定头部 + 变长的 `struct bpf_insn insnsi[]`。verifier 会原地改写这个数组(插入指令、内联 helper、改写 ctx 访问),所以**用户态提交的字节码与最终执行的字节码并不相同**。本篇讲清楚编码、寄存器、各类指令、伪值与内部指令,以及 `bpf_prog` 的布局与限制;verifier 如何改写见 [02](./02-ebpf-verifier.md),解释器/JIT 如何消费见 [05](./05-ebpf-runtime.md)。

## 2. 指令编码

### 2.1 `struct bpf_insn`:固定的 8 字节

`include/uapi/linux/bpf.h:80`

```c
struct bpf_insn {
	__u8	code;		/* opcode */
	__u8	dst_reg:4;	/* dest register */
	__u8	src_reg:4;	/* source register */
	__s16	off;		/* signed offset */
	__s32	imm;		/* signed immediate constant */
};
```

每条指令等长(8 字节),没有 x86 那种变长编码;跳转偏移以"指令条数"为单位(`off`),因此 16 位有符号 `off` 最多跳过 32K 条指令;特权程序超过 100 万条时 verifier 在修复阶段用 `BPF_JMP32_A()` 宏(`include/linux/filter.h:503`)把溢出的跳转改成 32 位偏移的 `BPF_JMP32 | BPF_JA`,见 `adjust_jmp_off()`(`kernel/bpf/fixups.c:400`)与 `may_goto_expand()`(`:1595`)。

`code` 字节的位域:

| 位 | 含义 | 取值 |
| -- | ---- | ---- |
| bit 0–2 | 指令类(class) | `BPF_LD 0x00`、`BPF_LDX 0x01`、`BPF_ST 0x02`、`BPF_STX 0x03`、`BPF_ALU 0x04`、`BPF_JMP 0x05`、`BPF_JMP32 0x06`、`BPF_ALU64 0x07` |
| bit 3 | 操作数来源 | `BPF_K 0x00`(立即数 `imm`)/ `BPF_X 0x08`(寄存器 `src_reg`) |
| bit 4–5 | LD/LDX/ST/STX:访问宽度 | `BPF_W 0x00`(32 位)、`BPF_H 0x08`、`BPF_B 0x10`、`BPF_DW 0x18`(64 位) |
| bit 4–5 | ALU/JMP:高 2 位操作码 | 与 bit 7 合成 `BPF_OP(code)`(见 2.2) |
| bit 6–7 | LD/LDX/ST/STX:寻址模式 | `BPF_IMM 0x00`、`BPF_ABS 0x20`、`BPF_IND 0x40`、`BPF_MEM 0x60`、`BPF_MEMSX 0x80`、`BPF_ATOMIC 0xc0` |

提取宏 `BPF_CLASS()`、`BPF_OP()`、`BPF_SRC()`、`BPF_SIZE()`、`BPF_MODE()` 定义在 `include/uapi/linux/bpf_common.h`;`include/linux/filter.h` 在此之上提供 `BPF_ALU64_REG()`、`BPF_MOV64_IMM()`、`BPF_LDX_MEM()`、`BPF_JMP_IMM()`、`BPF_JMP32_A()` 等一行一条的构造宏(`:106-555`),内核内生成 BPF 代码(如 `bpf_gen_*`、light skeleton)都用它们。

### 2.2 操作码一览(`include/uapi/linux/bpf.h:17-52`)

| 类 | 操作码 | 说明 |
| -- | ------ | ---- |
| `ALU64` / `ALU` | `ADD SUB MUL DIV OR AND LSH RSH NEG MOD XOR MOV ARSH` | 64 位或 32 位(结果零扩展到 64 位)运算;`MOV | BPF_X` 配合 `off = 8/16/32` 表示对源寄存器低 `off` 位做**符号扩展**(`check_alu_op()` 中的 `coerce_reg_to_size_sx()`) |
| `ALU64` / `ALU` | `END` | `BPF_TO_LE` / `BPF_TO_BE` 配合 `imm = 16/32/64` 做字节序转换(`BPF_BSWAP()` 宏) |
| `JMP` / `JMP32` | `JA` | 无条件跳转:`off` 为 16 位相对偏移;`BPF_JMP32 | BPF_JA | BPF_K` 用 `imm` 作 32 位偏移 |
| `JMP` / `JMP32` | `JEQ JGT JGE JNE JSGT JSGE JLT JLE JSLT JSLE JSET` | 条件跳转,比较 64 位(`JMP`)或低 32 位(`JMP32`) |
| `JMP` / `JMP32` | `JCOND` | 伪条件跳转,目前只有 `may_goto`(`src_reg = BPF_MAY_GOTO`,`include/uapi/linux/bpf.h:58`),verifier 展开为"循环预算计数器"检查 |
| `JMP` | `CALL` | 函数调用:`imm` 是 helper 编号,`src_reg` 为 `BPF_PSEUDO_CALL`(bpf-to-bpf)或 `BPF_PSEUDO_KFUNC_CALL`(kfunc) |
| `JMP` | `EXIT` | 程序或子程序返回,返回值在 R0 |
| `JMP` | `JA | BPF_X` | 间接跳转(v7.3.9 新增):`dst_reg` 是指向 `BPF_MAP_TYPE_INSN_ARRAY` 元素的 `PTR_TO_INSN`,目标集合由 map 内容决定 |
| `LDX` | `IMM MEM MEMSX ATOMIC ABS IND PROBE_MEM*` | 加载到寄存器;`MEMSX` 为符号扩展加载;`ATOMIC` 的 `imm` 编码 `BPF_ADD/SUB/AND/OR/XOR/CMPXCHG` 与 `BPF_FETCH`、`BPF_LOAD_ACQ`、`BPF_STORE_REL`(7.3 新增 acquire/release 语义) |
| `ST` | `MEM IMM` | 把立即数写到内存(`dst_reg + off`) |
| `STX` | `MEM MEMSX ATOMIC` | 把寄存器写到内存 |
| `LD` | `IMM DW` | 唯一的双字指令 `BPF_LD_IMM64`(2.3);`ABS/IND` 是 cBPF 遗留的 skb 直接加载,仅 `SOCKET_FILTER` 允许 |

## 3. 寄存器模型

| 寄存器 | 用途 | 说明 |
| ------ | ---- | ---- |
| R0 | 返回值 | helper 调用后放结果;`exit` 时作为程序返回值 |
| R1–R5 | 参数 | helper/kfunc 的前 5 个参数;调用后 R1–R5 被 verifier 标记为未初始化(`NOT_INIT`) |
| R6–R9 | 被调用者保存 | helper 调用前后保持 |
| R10 | 帧指针(FP) | 只读,指向 512 字节 BPF 栈的顶端;栈访问必须写成 `r10 - 常量` |
| `BPF_REG_AX` | 内部临时寄存器 | `MAX_BPF_REG + 1`(`include/linux/filter.h:63`),verifier 改写时使用,用户态不可见 |
| `BPF_REG_PARAMS` | 栈参数帧指针 | `MAX_BPF_REG`(`:62`),用于超过 5 个参数的 bpf-to-bpf 调用(第 6 个参数起走栈) |
| `AUX_REG` / `X86_REG_R9` | 架构内部 | x86 JIT 额外使用 R11/R9 作临时寄存器,见 [arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md) |

`MAX_BPF_EXT_REG = MAX_BPF_REG + 2`(`:64`)是解释器与 JIT 寄存器数组的大小:11 个 BPF 寄存器 + `BPF_REG_AX`。

## 4. 核心流程

### 4.1 双字加载:`BPF_LD_IMM64` 与伪值

`BPF_LD | BPF_DW | BPF_IMM` 占两条指令:第一条 `imm` 是低 32 位,第二条 `code = 0`、`imm` 是高 32 位:

```c
/* include/linux/filter.h:271 */
#define BPF_LD_IMM64_RAW(DST, SRC, IMM)				\
	((struct bpf_insn) { .code = BPF_LD | BPF_DW | BPF_IMM,	\
	                     .dst_reg = DST, .src_reg = SRC,      \
	                     .off = 0, .imm = (__u32)(IMM) }),	\
	((struct bpf_insn) { .code = 0, .dst_reg = 0, .src_reg = 0, \
	                     .off = 0, .imm = ((__u64)(IMM)) >> 32 })
```

`src_reg` 位置不是寄存器号,而是"伪值"标签,告诉 verifier 这个 64 位常数是什么(`include/uapi/linux/bpf.h:1353-1394`),verifier 据此解析出真正的内核指针,并在校验结束后 `convert_pseudo_ld_imm64()`(`kernel/bpf/verifier.c:19644`)把它们变成普通常数:

| `src_reg` | 含义 | `imm` 内容 | verifier 处理(`check_ld_imm()`,`:17466`) |
| --------- | ---- | --------- | ------------------------------------------ |
| `BPF_PSEUDO_MAP_FD` / `BPF_PSEUDO_MAP_IDX` | 指向 map 对象 | map 的 fd 或 `fd_array` 下标 | 换成 `map->ops->map_direct_value_addr` 或 map 指针,寄存器类型 `CONST_PTR_TO_MAP` |
| `BPF_PSEUDO_MAP_VALUE` / `BPF_PSEUDO_MAP_IDX_VALUE` | 指向 map 的某个值 | `imm[0..31]` = fd/idx,`imm[32..47]` = 偏移 | 寄存器类型 `PTR_TO_MAP_VALUE`,可读写 |
| `BPF_PSEUDO_BTF_ID` | vmlinux/module BTF 中的变量或函数 | 高 32 位是 BTF type id | 变量 → `PTR_TO_BTF_ID`(可直接读写内核全局变量,如 `.data`、percpu);函数 → 仅用于 `BPF_PSEUDO_FUNC`/kfunc 场景 |
| `BPF_PSEUDO_FUNC` | 指向另一个 BPF 程序 | 子程序编号 | 用于全局函数指针(可传给 tail call 类 helper) |
| `BPF_PSEUDO_KFUNC_CALL` | kfunc 调用 | `imm` = BTF func id,`off` = type id | 见 4.3 |

### 4.2 调用指令的三种形态

```text
helper:      BPF_JMP | BPF_CALL, src_reg = 0, imm = BPF_FUNC_xxx
             → verifier: check_helper_call()  → bpf_fixup_call_args()/bpf_do_misc_fixups() 把 imm 改成
               "相对 __bpf_call_base 的偏移",JIT 直接 emit call;解释器查 bpf_func_id → 函数指针
bpf-to-bpf:  BPF_JMP | BPF_CALL, src_reg = BPF_PSEUDO_CALL, off = 目标子程序相对偏移
             → check_func_call():模拟进入子程序新栈帧(MAX_CALL_FRAMES = 16);JIT 后子程序被内联进同一镜像
kfunc:       BPF_JMP | BPF_CALL, src_reg = BPF_PSEUDO_KFUNC_CALL, imm = BTF func id, off = BTF type id
             → check_kfunc_call():按 BTF 原型检查参数;add_kfuncs() 把 imm 改写成相对偏移
tail call:   helper BPF_FUNC_tail_call(prog_array, index)
             → 改写成内部指令 BPF_JMP | BPF_TAIL_CALL(解释器 JMP_TAIL_CALL / JIT emit_bpf_tail_call_*)
             → 有 patch 点,见 05 篇 §5
```

### 4.3 内部指令与用户不可见字段

这些编码不出现在用户态提交的程序里(或出现即被 verifier 拒绝),由 verifier 生成、仅供解释器/JIT 消费:

| 编码 | 定义 | 产生者 | 用途 |
| ---- | ---- | ------ | ---- |
| `BPF_JMP | BPF_TAIL_CALL` | `include/linux/filter.h:68` | `bpf_do_misc_fixups()` 改写 `bpf_tail_call` | tail call 入口,带 `tail_call_cnt` 上限(`MAX_TAIL_CALL_CNT 33`,`include/linux/bpf.h:2464`) |
| `BPF_JMP | BPF_CALL_ARGS` | `:86` | `bpf_fixup_call_args()`(`kernel/bpf/fixups.c:1490`) | 超过 5 个参数的 bpf-to-bpf 调用:参数 6..12 通过栈传递 |
| `BPF_ST | BPF_NOSPEC` | `:91` | `sanitize_ptr_alu()`(`kernel/bpf/verifier.c:14610`) | 推测执行屏障,防止指针算术的瞬态泄漏 |
| `BPF_LDX | BPF_PROBE_MEM` / `PROBE_MEMSX` | `:71`、`:74` | verifier 对未判空的 `PTR_TO_BTF_ID` 访问(`check_mem_access()` → `bpf_patch_insn_data`) | 访问失败时命中异常表项而非 oops,目标寄存器置 0(fentry/LSM/kfunc 场景读取内核指针)
| `BPF_ALU64 | BPF_MOV | BPF_X, off = BPF_ADDR_SPACE_CAST` | 用户态(arena) | `imm = 1` 从 arena 地址空间(1)转到内核(0),`imm = 1 << 16` 反向;`is_addr_space_cast32()`(`kernel/bpf/fixups.c:30`)与 JIT 分别处理 |
| `BPF_JMP | BPF_JA | BPF_X` | 用户态(v7.3.9 新) | 间接跳转:目标集合来自 `BPF_MAP_TYPE_INSN_ARRAY`(`kernel/bpf/bpf_insn_array.c`),CFG 阶段 `visit_gotox_insn()`(`kernel/bpf/cfg.c:378`)展开所有出边,`check_indirect_jump()`(`:18490`)逐目标 `push_stack()` |
| `BPF_JMP | BPF_JCOND, src_reg = BPF_MAY_GOTO` | 用户态 | `may_goto off`:verifier 把它当作"有预算时才跳"的循环出口,`may_goto_expand()` 展开成对栈上计数器的比较,预算耗尽则走顺序路径 |

### 4.4 程序在内核中的表示与分配

```c
/* include/linux/bpf.h:1942-1962,节选 */
struct bpf_prog {
	u64			jit_requested:1, jit_required:1, gpl_compatible:1,
				cb_access:1, dst_needed:1, blinding_requested:1, blinded:1,
				is_func:1, kprobe_override:1, /* ... */ sleepable:1;
	enum bpf_prog_type	type;
	enum bpf_attach_type	expected_attach_type;
	u32			len;		/* 指令条数 */
	u32			jited_len;	/* JIT 后字节数 */
	union { u8 digest[SHA256_DIGEST_SIZE]; u8 tag[BPF_TAG_SIZE]; };
	struct bpf_prog_stats	__percpu *stats;
	u8 __percpu		*active;	/* 递归保护 */
	unsigned int		(*bpf_func)(const void *ctx, const struct bpf_insn *insn);
	struct bpf_prog_aux	*aux;
	struct sock_fprog_kern	*orig_prog;	/* cBPF 原始程序 */
	union {
		DECLARE_FLEX_ARRAY(struct sock_filter, insns);   /* cBPF */
		DECLARE_FLEX_ARRAY(struct bpf_insn, insnsi);     /* eBPF */
	};
};
```

- `bpf_prog_size(len)`(`include/linux/filter.h:1111`)= `offsetof(struct bpf_prog, insns[len])`;`bpf_prog_alloc()`(`kernel/bpf/core.c:154`)用 `__vmalloc` 分配整块并初始化 `aux`(`refcnt`、`used_maps_mutex`、`ksym` 链表节点等),`jit_requested` 由 `ebpf_jit_enabled()` 决定;栈深 `aux->stack_depth` 要等 verifier 模拟完主程序才从 `subprog_info[0].stack_depth` 回填(`do_check_main()`,`kernel/bpf/verifier.c:19985`)。
- verifier 需要插入指令时调用 `bpf_prog_realloc()`(`:264`)扩大数组;`bpf_patch_insn_data()`(`kernel/bpf/fixups.c:323`)负责搬移并修正所有跳转偏移。
- **子程序**:bpf-to-bpf 调用被 verifier 展开成同一 `insnsi` 数组中的不同区段,`aux->subprog_info[]`(`BPF_MAX_SUBPROGS 256`,`include/linux/bpf_verifier.h:773`)记录每段的起点、栈深、参数;`aux->func[]` 在 `jit_subprogs()`(`kernel/bpf/fixups.c:1148`)里为每个子程序生成独立的 `struct bpf_prog`,这样 trampoline / 结构体 ops 才能把单个子程序当函数用。

### 4.5 硬限制一览

| 常量 | 值 | 位置 | 含义 |
| ---- | -- | ---- | ---- |
| `BPF_MAXINSNS` | 4096 | `include/uapi/linux/bpf_common.h:54` | 非特权程序的指令数上限(加载时 `insn_cnt` 检查) |
| `BPF_COMPLEXITY_LIMIT_INSNS` | 1000000 | `include/linux/bpf.h:2463` | 特权程序上限,同时也是 verifier 模拟的"处理指令总数"上限(`do_check()` 每条指令 `insn_processed++`) |
| `MAX_BPF_STACK` | 512 | `include/linux/filter.h:100` | BPF 栈大小,R10 之下 |
| `MAX_CALL_FRAMES` | 16 | `include/linux/bpf_verifier.h:377` | bpf-to-bpf 调用深度 |
| `BPF_MAX_SUBPROGS` | 256 | `include/linux/bpf_verifier.h:773` | 子程序数 |
| `MAX_TAIL_CALL_CNT` | 33 | `include/linux/bpf.h:2464` | tail call 链长度上限 |
| `BPF_MAX_LOOPS` | 8 * 1024 * 1024 | `include/linux/bpf.h:2470` | `bpf_loop()` 等有界循环的最大迭代数 |
| `BPF_OBJ_NAME_LEN` | 16 | `include/uapi/linux/bpf.h:1520` | 对象名长度 |

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_BPF_SYSCALL` | 允许用户态加载程序;未开启时只有内核内生成的程序(light skeleton)使用指令集 |
| `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` | 为假时 verifier 默认 `strict_alignment = true`(`bpf_check()`),非对齐内存访问被拒绝;可用 `BPF_F_ANY_ALIGNMENT` 放宽(需 CAP_BPF) |
| `CONFIG_BPF_JIT_ALWAYS_ON` | 解释器不存在,内部指令(如 `BPF_TAIL_CALL`)只会被 JIT 消费 |
| `CONFIG_BPF_LSM` | 允许 `BPF_PROBE_MEM` 类访问(由 verifier 生成,非用户直接使用) |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):`do_check_insn()`(`kernel/bpf/verifier.c:18548`)按 `BPF_CLASS` 分派到 `check_alu_op()` / `check_cond_jmp_op()` / `check_mem_access()` 等;后处理 pass 改写指令。
- **运行时**([05](./05-ebpf-runtime.md)):`___bpf_prog_run()`(`kernel/bpf/core.c:1872`)的 256 项 `jumptable[]` 覆盖所有合法 `code`;JIT 的 `do_jit()` 同样按类分派。
- **x86-64 JIT**([arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md)):寄存器映射 `reg2hex[]`(`arch/x86/net/bpf_jit_comp.c:183`)。
- **map**([04](./04-ebpf-maps.md)):`BPF_PSEUDO_MAP_VALUE` 让程序能直接以常量地址访问 map 值;JIT 对 `map_gen_lookup` 返回的指令序列做内联。

## 7. 参考资料

- `Documentation/bpf/standardization/instruction-set.rst`:指令集规范(与 `abi.rst` 一起构成 eBPF ABI 标准)。
- `Documentation/bpf/classic_vs_extended.rst`:cBPF 与 eBPF 的差异。
- `Documentation/bpf/clang-notes.rst`:用 clang 生成 eBPF 的注意事项。
