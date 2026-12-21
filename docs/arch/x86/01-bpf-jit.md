# 01 x86-64 BPF JIT 与 trampoline 代码生成

> **对应源码**:`arch/x86/net/bpf_jit_comp.c`、`arch/x86/net/bpf_jit_comp32.c`(cBPF,略)、`arch/x86/net/bpf_timed_may_goto.S`、`arch/x86/include/asm/nospec-branch.h`、`arch/x86/kernel/alternative.c`(`smp_text_poke_single()` 等),`kernel/bpf/core.c`(通用框架)、`include/linux/filter.h`
> **内核版本**:v7.3.9

## 1. 概述

x86-64 JIT 把 verifier 改写后的 eBPF 字节码翻译成原生机器码,入口是 `bpf_int_jit_compile()`(`arch/x86/net/bpf_jit_comp.c:3994`),核心是 `do_jit()`(`:1730`)里一个按 `BPF_CLASS` 分派的大 `switch`。同一个文件还实现了 trampoline 的代码生成(`arch_prepare_bpf_trampoline()`,`:3812`)和 `bpf_arch_text_poke()`(`:665`),这两者是 fentry/fexit/LSM/struct_ops/tail call 直接跳转的基础。通用框架(JIT 框架、镜像分配、kallsyms、常量盲化)见 [ebpf/05-ebpf-runtime.md](../../ebpf/05-ebpf-runtime.md);本文只讲 x86-64 架构侧。

阅读顺序建议:先看 `reg2hex[]` 寄存器映射与 `emit_prologue()`(`:536`)建立"BPF 栈帧 → x86 栈帧"的模型,再看 `do_jit()` 的各类指令翻译,最后看 tail call 的两种代码生成与 trampoline。

## 2. 关键数据结构

### 2.1 寄存器映射

```c
/* arch/x86/net/bpf_jit_comp.c:183 */
static const int reg2hex[] = {
	[BPF_REG_0]  = 0,    /* RAX:返回值 */
	[BPF_REG_1]  = 7,    /* RDI */  [BPF_REG_2] = 6, /* RSI */
	[BPF_REG_3]  = 2,    /* RDX */  [BPF_REG_4] = 1, /* RCX */
	[BPF_REG_5]  = 0,    /* R8  */
	[BPF_REG_6]  = 3,    /* RBX callee saved */
	[BPF_REG_7]  = 5,    /* R13 */  [BPF_REG_8] = 6, /* R14 */
	[BPF_REG_9]  = 7,    /* R15 */
	[BPF_REG_FP] = 5,    /* RBP readonly,只读帧指针 */
	[BPF_REG_AX] = 2,    /* R10 temp register(verifier 的内部寄存器) */
	[AUX_REG]    = 3,    /* R11 temp register */
	[X86_REG_R9] = 1,    /* R9 register, 6th function argument */
};
```

低 3 位是 x86 寄存器编码,高位区分 R8–R15(`is_ereg()`)。R0–R5 一一对应 x86 的调用约定寄存器,**因此 helper 调用几乎不需要搬移参数**;R6–R9 用 callee-saved 寄存器,程序在被调用后仍能保持;RBP 作 FP,JIT 序言把 BPF 栈放在 x86 栈上,`r10 - 8` 这类访问直接编码为 `[rbp - 8]`。`reg2pt_regs[]`(`:201`)是 kprobe 程序 `pt_regs` 上下文的偏移表。`AUX_REG`(R11)、`X86_REG_R9` 是 7.x 为多参数/栈参数调用引入的额外寄存器。

### 2.2 JIT 私有数据

```c
struct x64_jit_data {        /* :3980 */
	struct bpf_binary_header *rw_header;   /* 可写镜像头 */
	struct bpf_binary_header *header;     /* RX 镜像头 */
	int *addrs;                           /* 每条 eBPF 指令对应的目标偏移 */
	u8 *image;                            /* RX 镜像 */
	int proglen;
	struct jit_context ctx;              /* 常量盲化等上下文 */
};
```

多趟编译之间保存在 `prog->aux->jit_data`,子程序(`jit_subprogs()` 的 `aux->func[]`)依次编译进**同一镜像**。

### 2.3 相关宏

| 宏 | 位置 | 含义 |
| -- | ---- | ---- |
| `EMIT1..EMIT6`、`EMIT1_off32` 等 | `:40-55` | 向 `prog` 指针逐字节写入机器码 |
| `X86_PATCH_SIZE` | `:329` | 5 字节 near jump 的长度;trampoline 入口与 tail call 直接跳转的补丁点都是这个尺寸 |
| `X86_TAIL_CALL_OFFSET` | `:331` | `12 + ENDBR_INSN_SIZE`:序言中 `xor rax, rax`(tail_call_cnt)/nop3 之后、`push rbp; mov rbp, rsp` 之后的位置,tail call 跳到此处复用目标程序的栈帧 |
| `MAX_PASSES` | `:3991` | 收敛趟数上限 20 |
| `EMIT_ENDBR()` | `:57-62` | `CONFIG_X86_KERNEL_IBT` 时输出 `endbr64` |
| `emit_cfi()` | `:479` | 输出 kCFI/FineIBT 签名(`CONFIG_CFI_CLANG`) |

## 3. 核心流程

### 3.1 `bpf_int_jit_compile()`:多趟收敛

```text
kernel/bpf/core.c:bpf_int_jit_compile(env, prog)  → arch/x86/net/bpf_jit_comp.c:3994
 ├─ jit_data = prog->aux->jit_data(没有则新建;子程序共享同一份)
 ├─ 首趟前粗估 addrs[]:每条 eBPF 指令按经验长度累加(:4063-4070)
 ├─ for (pass = 0; pass < MAX_PASSES || image; pass++):
 │     proglen = do_jit(env, prog, addrs, image, rw_image, oldproglen, ...)
 │       ├─ 首趟 addrs[i] 只是估计,跳转偏移先用占位
 │       ├─ 第 2 趟起知道真实长度,但 1/2 字节 rel8 与 4/5 字节 rel32 之间可能"翻转",
 │         所以继续直到 proglen == oldproglen(通常 3~4 趟;文件头注释给出了收敛问题范例)
 │       └─ image 非空时,最后一趟写入 rw_image
 ├─ 分配镜像:bpf_jit_binary_pack_alloc(roundup(proglen, align) + extable_size, &image, align, &rw_header, &rw_image, ...)
 ├─ bpf_jit_binary_pack_finalize(header, rw_header):RX/RO 设置
 ├─ prog->bpf_func = image + PROLOGUE_SIZE;prog->jited = 1;prog->jited_len = proglen
 └─ 子程序:每个 func 的 bpf_func 指向镜像内对应位置,bpf_call 到子程序的偏移随之确定
```

`extra_pass` 用于 **tail call 直接跳转**:当 `prog_array_map_poke_run()` 需要把某个目标程序的入口从 nop 改成 jump 时,如果该程序已经被其他程序 tail call,它自己也要重新编译一次(目标地址变化)。

### 3.2 序言与尾声:`emit_prologue()`

```c
/* :536,节选 */
emit_cfi(&prog, ip, is_subprog ? cfi_bpf_subprog_hash : cfi_bpf_hash, arity);  /* kCFI 签名 */
emit_nops(&prog, X86_PATCH_SIZE);         /* 预留 5 字节:trampoline/fentry 在此打补丁 */
if (!ebpf_from_cbpf) {
	if (tail_call_reachable && !is_subprog) EMIT3(0x48, 0x31, 0xC0); /* xor rax, rax:tail_call_cnt = 0 */
	else                                      emit_nops(&prog, 3);   /* 保持布局一致 */
}
if (is_exception_cb) { /* mov rsp, rsi; mov rbp, rdx; pop callee regs; mov rsp, rbp —— 异常回调复用主帧 */ }
else                  { EMIT1(0x55); EMIT3(0x48, 0x89, 0xE5); }     /* push rbp; mov rbp, rsp */
/* X86_TAIL_CALL_OFFSET 在这里 */
EMIT_ENDBR();
if (stack_depth) EMIT3_off32(0x48, 0x81, 0xEC, round_up(stack_depth, 8));   /* sub rsp, N */
if (tail_call_reachable) emit_prologue_tail_call(&prog, is_subprog);       /* :500,保存 callee regs 供 tail call 恢复 */
```

尾声(`BPF_EXIT`,`:2973` 附近):`EMIT1(0xC9) /* leave */; EMIT1(0xC3) /* ret */`,R0 即返回值。栈深来自 `prog->aux->stack_depth`(verifier 算出),向上取整到 8;`priv_stack_ptr` 私有栈(7.x)则把 BPF 栈放到 per-task 的单独区域(`bpf_jit_supports_private_stack()`)。

### 3.3 `do_jit()`:指令翻译要点

| eBPF 类 | x86 实现 | 关键 helper |
| -------- | -------- | ---------- |
| `ALU64/ALU` 双寄存器 | 直接把 REX 前缀 + 两寄存器编码成 `add/sub/and/or/xor/imul` 等 | `maybe_emit_mod()`(选 ModRM/SIB)、`emit_shiftx()`(变量移位用 RCX) |
| `MOV imm` | `mov r32, imm32`(`emit_mov_imm32`,符号传播决定是否零扩展)/ `movabs r64, imm64`(`emit_mov_imm64`) | `:939`/`:979` |
| `DIV/MOD` | 用 RAX/RDX 做 `div`/`idiv`,先保存 AX(R10) | |
| `END`(bswap) | `bswap r32/r64` | |
| `LDX/STX MEM` | `emit_ldx()`/`emit_stx()`(`:1115`/`:1226`),带 SIB 的 `*_index` 变体支持变址寻址(arena/may_goto),`emit_movsx_reg()` 处理 `MEMSX` 符号扩展 | |
| `LDX/STX ATOMIC` | `emit_atomic_rmw()`(`:1334`)、`emit_atomic_ld_st()`(`:1427`):`lock xadd`、`lock cmpxchg`、`xchg`,以及 acquire/release(`BPF_LOAD_ACQ/STORE_REL`)变体 | |
| `JMP/JMP32` 条件跳转 | `do_jit` 内联生成:先 `cmp`,再按操作码选 `X86_J*`(`:157-166`,`JE 0x74`/`JNE 0x75`/`JA 0x77`…)输出 `jcc rel8` 或 `0x0f 0x8x rel32`;`insn->off` 换算成目标偏移差;首趟不确定长度时按 rel32 预留,下一趟按 `INSN_SZ_DIFF` 缩短 | `is_imm8_jmp_offset()`(正值上限 123,见文件头注释) |
| `JMP | BPF_CALL` | `emit_call(&prog, func, ip)`(`:604`):`call rel32`,目标由 `bpf_jit_get_func_addr()` 解析(helper → `__bpf_call_base + imm`,kfunc → 符号地址,子程序 → 镜像内偏移);调用前 `push_callee_regs()`/调用后 `pop_callee_regs()`(`:357`/`:380`),只保存实际用到的寄存器 | |
| `BPF_EXIT` | `leave; ret` | |
| `LD_ABS/LD_IND`(cBPF 遗留) | 调 `sk_load_word/narrow/half/byte` 系列 helper(`bpf_jit_comp.c` 顶部声明),失败跳到 `out` | |
| `ST_NOSPEC` | `EMIT_LFENCE()`:推测执行屏障(`:2261`) | |
| `JMP | BPF_TAIL_CALL` | `emit_bpf_tail_call_indirect()`/`emit_bpf_tail_call_direct()`(§3.4) | |
| `LDX PROBE_MEM*` | 在 `populate_extable()`(`:2357`)中登记 `exception_table_entry`(`ex->insn`/`fixup`/`handler`),访问失败时 CPU 跳到 fixup,目标寄存器写 0;`BPF_PROBE_MEMSX` 另算符号扩展 | |
| `BPF_JMP | BPF_JCOND`(may_goto) | `func == arch_bpf_timed_may_goto` 时按 `bpf_jit_supports_timed_may_goto()` 的约定展开:先压入时间戳,再调用汇编实现的 `bpf_timed_may_goto`(`arch/x86/net/bpf_timed_may_goto.S`)比较预算 | |
| `ALU64 | MOV | BPF_X, off = BPF_ADDR_SPACE_CAST` | arena 地址空间转换:`do_jit` 开头读 `arena_vm_start`/`user_vm_start`(`:1781-1782`);`imm == 1` 把 arena 用户地址加上 `arena_vm_start` 转成内核地址,`imm == 1 << 16` 反向减去;与 `BPF_PROBE_MEM32` 的 fixup 配合 | |

### 3.4 tail call:间接与直接

7.3.9 的 tail call 计数器不再用寄存器传递,而是在栈上保存一个 **`tail_call_cnt_ptr`**(指向真正的计数器),这样子程序、trampoline 与主程序之间可以共享同一个计数器:

- 序言 `emit_prologue_tail_call()`(`:500`):若 `rax <= MAX_TAIL_CALL_CNT` 则 `push rax`(计数值)并令 `rax = rsp`(指针),再 `push rax`(指针);子程序入口直接把传入的指针压两次。
- **间接**(`emit_bpf_tail_call_indirect()`,`:756`):`index >= max_entries → out`;`mov rax, [rbp - tcc_ptr_off]; cmp [rax], MAX_TAIL_CALL_CNT; jae out`;`prog = array->ptrs[index]`,为空 `→ out`;`(*tcc_ptr)++`;`pop_callee_regs()`;弹出 `tcc_ptr` 与计数值;`jmp *(prog->bpf_func + X86_TAIL_CALL_OFFSET)`——跳过目标程序的 `push rbp; mov rbp, rsp`,**复用当前栈帧**,参数寄存器原样传递。
- **直接**(`emit_bpf_tail_call_direct()`,`:844`):当目标程序在 `PROG_ARRAY` 中的槽位已知(`bpf_tail_call_static()` 或 verifier 的 `aux->poke_tab`),JIT 在 `X86_PATCH_SIZE` 处放 `jmp rel32`(目标)或 `5 nop`;`prog_array_map_poke_run()`(`kernel/bpf/arraymap.c:1168`)在目标变化时用 `bpf_arch_text_poke()` 翻转它。被 tail call 的程序须 `tail_call_reachable`,否则序言没有预留。

### 3.5 trampoline:`arch_prepare_bpf_trampoline()`

`__arch_prepare_bpf_trampoline()`(`:3486`)按 `BPF_TRAMP_F_*` 生成:

```text
              RBP + 0  [ RBP ]              ← 程序看到的 fp
              RBP - 8  [ return value ]     ← CALL_ORIG / RET_FENTRY_RET 时保存原函数返回值
                 ...    [ reg_argN ]        ← 原函数的寄存器参数副本(fentry 程序的 ctx)
              RBP - regs_off [ reg_arg1 ]
              RBP - func_meta_off [ nr_regs 等元数据 ]
              RBP - ip_off [ traced function ]  ← IP_ARG(fsession)
              RBP - rbx_off [ rbx ]
              RBP - run_ctx_off [ bpf_tramp_run_ctx ]  ← tail_call_ctx/cookie
              RBP - tcc_off [ tail_call_cnt_ptr ]
              RBP - arg_stack_off [ stack args ]   ← CALL_ORIG 时保存栈参数
```

执行顺序:`emit_cfi` + 5 字节 nop 补丁区 → `endbr64` → `push rbp; mov rbp, rsp` → `push_callee_regs()` → `sub rsp, stack_size` → 把寄存器参数 `mov [rbp - regs_off + 8*i]` 存入栈 → 调用每个 fentry 程序(`ctx = rbp - regs_off`,程序可通过 `bpf_set_retval()` 改写 `rbp - 8`)→ 若 `CALL_ORIG`:恢复参数寄存器、`call orig_func + X86_PATCH_SIZE`、保存 RAX → 调用每个 fexit 程序(可读参数副本与返回值,可改返回值)→ `pop_callee_regs()` → `leave; ret`(返回 `[rbp - 8]`)。`BPF_TRAMP_F_INDIRECT` 的变体专供 struct_ops:跳板不是 patch 到某个内核函数入口,而是作为函数指针被调用(`cfi_stubs` 配合 kCFI)。`arch_bpf_trampoline_size()`(`:3841`)先用同一函数算尺寸(以 `image_end` 为 NULL 的干跑模式)。

### 3.6 `bpf_arch_text_poke()`:`__bpf_arch_text_poke()`

`__bpf_arch_text_poke()`(`:621`)把 `old_t`(nop/jmp/call)与 `new_t` 比较后,用 `smp_text_poke_single()`(`arch/x86/kernel/alternative.c:3090`,int3 + 跨 CPU 同步)在任意内核代码处安全地翻转 5 字节;`bpf_arch_text_copy()`(`:4201`)用同机制写入更大块(新 JIT 镜像的最终拷贝);`bpf_arch_text_invalidate()`(`:307`)把退役镜像填为 int3。

## 4. 关键代码走读

### 4.1 `emit_prologue_tail_call()`:为 tail call 保存现场

`:500`。只有 `tail_call_reachable` 程序才需要:被 tail call 时目标程序从 `X86_TAIL_CALL_OFFSET` 处继续执行,**不会**经过自己的序言,所以源程序必须先把 callee-saved 寄存器(R6–R9、RBX 等)压栈——这些由间接 tail call 代码在跳转前 `pop_callee_regs()` 恢复——并把计数器与 `tail_call_cnt_ptr` 放在栈上,目标程序通过 `[rbp - tcc_ptr_off]` 继续累加同一个计数器。这解释了为什么 tail call 链上所有程序的序言布局必须一致,也是 `MAX_TAIL_CALL_CNT 33` 在 JIT 与解释器中语义一致的原因。

### 4.2 收敛问题:为什么需要多趟

文件头注释(`:80-120`)给出了一个真实例子:`je` 的 rel8(2 字节)与 `jmp` 的 rel32(5 字节)在相邻两趟之间来回翻转,导致长度永不收敛;解决方案是把 rel8 的正偏移上限人为限制为 123(`is_imm8_jmp_offset()`),并在每趟用 `addrs[]` 精确记录每条指令的偏移,`MAX_PASSES 20` 后放弃。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_BPF_JIT` / `CONFIG_HAVE_EBPF_JIT` | 编译本文件 |
| `CONFIG_X86_KERNEL_IBT` | `EMIT_ENDBR()`:间接调用目标必须是 `endbr64`;`X86_TAIL_CALL_OFFSET` 随之变化 |
| `CONFIG_CFI_CLANG` | `emit_cfi()`:每个程序/trampoline 入口带 kCFI 签名;struct_ops 用 `cfi_stubs` |
| `CONFIG_RETPOLINE` / `CONFIG_MITIGATION_*` | `do_jit` 对间接跳转/helper 调用的处理(retpoline thunk、`EMIT_LFENCE`);`bpf_jit_supports_*` 报告能力 |
| `CONFIG_BPF_JIT_ALWAYS_ON` | `bpf_jit_enable = 1` 固定,`net.core.bpf_jit_enable = 2` 时 `bpf_jit_dump()` 输出反汇编 |

## 6. 与其他模块的交互

- **通用运行时**([ebpf/05](../../ebpf/05-ebpf-runtime.md)):`bpf_int_jit_compile` 契约、镜像分配、kallsyms、常量盲化。
- **tracing**([ebpf/06](../../ebpf/06-ebpf-tracing.md)):trampoline 的使用方;`bpf_arch_text_poke` 用于 fentry 挂接。
- **struct_ops**([ebpf/10](../../ebpf/10-ebpf-struct-ops.md)):`BPF_TRAMP_F_INDIRECT` 跳板。
- **x86 文本修改**:`arch/x86/kernel/alternative.c` 的 `smp_text_poke_single()`/`text_poke()`。
- **CFI/IBT**:`arch/x86/include/asm/cfi.h`、`asm/nospec-branch.h`。

## 7. 参考资料

- `Documentation/bpf/` 下没有 x86 JIT 专文;以 `arch/x86/net/bpf_jit_comp.c` 的注释为主。
- `tools/testing/selftests/bpf/prog_tests/jit_*`、`tailcall_*`、`fentry_*`:JIT 与 trampoline 的回归用例。
- `net/core/sysctl_net_core.c`:`bpf_jit_enable = 2` 时 `bpf_jit_dump()` 的输出格式。
