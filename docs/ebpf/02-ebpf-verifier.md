# 02 eBPF 验证器(verifier)

> **对应源码**:`kernel/bpf/verifier.c`、`kernel/bpf/cfg.c`、`kernel/bpf/states.c`、`kernel/bpf/backtrack.c`、`kernel/bpf/const_fold.c`、`kernel/bpf/liveness.c`、`kernel/bpf/fixups.c`、`kernel/bpf/log.c`、`kernel/bpf/diagnostics.c`、`kernel/bpf/check_btf.c`、`kernel/bpf/cnum.c`、`kernel/bpf/tnum.c`、`kernel/bpf/btf.c`、`include/linux/bpf_verifier.h`、`include/linux/cnum.h`
> **内核版本**:v7.3.9

## 1. 概述

verifier 是 eBPF 安全模型的基石:**在不执行程序的前提下,静态证明任何一条执行路径都不会越界访问内存、不会解引用非法指针、不会泄漏内核指针给用户态、不会持有引用后不释放、不会无限循环**。做法是"符号执行 + 路径枚举":沿控制流逐条指令模拟,每个寄存器/栈槽维护一个抽象状态(类型 + 取值范围),遇到分支就复制状态分别走,遇到已经见过的等价状态就剪枝。

入口 `bpf_check()`(`kernel/bpf/verifier.c:21486`),由 `bpf_prog_load()` 调用;成功时程序指令已被改写成"解释器/JIT 可直接执行"的形态,并完成运行时选择。v7.3.9 的 verifier 虽然主文件仍有两万余行,但已经拆成一组职责单一的小文件(见 §3.1 阶段表),阅读时建议按阶段而不是按文件顺序。

## 2. 关键数据结构

### 2.1 寄存器状态:`struct bpf_reg_state`

`include/linux/bpf_verifier.h:38`。verifier 对每个寄存器掌握的全部知识:

```c
struct bpf_reg_state {
	enum bpf_reg_type type;          /* NOT_INIT / SCALAR_VALUE / PTR_TO_* (见 include/linux/bpf.h:1059) */
	s32 delta;                       /* 与同 id 寄存器的常量差(BPF_ADD_CONST) */
	union {                          /* 按 type 解释的元数据 */
		int range;                   /* PTR_TO_PACKET */
		u8 frameno;                  /* PTR_TO_STACK 属于哪一帧 */
		struct bpf_map *map_ptr;     /* PTR_TO_MAP_VALUE/KEY, CONST_PTR_TO_MAP */
		struct { struct btf *btf; u32 btf_id; };        /* PTR_TO_BTF_ID */
		u32 mem_size;                /* PTR_TO_MEM */
		/* dynptr / iter / irq ... */
		u32 subprogno;               /* PTR_TO_FUNC */
	};
	struct tnum var_off;             /* 已知位/未知位掩码 */
	struct cnum64 r64;               /* 64 位取值范围(循环数,见 §3.3) */
	struct cnum32 r32;               /* 低 32 位取值范围 */
	u32 id;                          /* "同一来源"的对象 id;高两位 BPF_ADD_CONST64/32 */
	u32 parent_id;                   /* 派生自哪个对象(级联失效) */
	u32 map_uid;                     /* inner map 区分 */
	bool precise;                    /* 精度回溯需要完全精确的寄存器 */
};
```

- `type` 取值:`NOT_INIT`、`SCALAR_VALUE`、`PTR_TO_CTX`、`CONST_PTR_TO_MAP`、`PTR_TO_MAP_VALUE(_OR_NULL)`、`PTR_TO_MAP_KEY`、`PTR_TO_STACK`、`PTR_TO_PACKET(_META/_END)`、`PTR_TO_SOCKET/SOCK_COMMON/TCP_SOCK`、`PTR_TO_BTF_ID(_OR_NULL)`、`PTR_TO_MEM`、`PTR_TO_ARENA`、`PTR_TO_BUF`、`PTR_TO_FUNC`、`PTR_TO_INSN`(v7.3.9 新增,间接跳转目标)、`CONST_PTR_TO_DYNPTR`(`include/linux/bpf.h:1059-1100`)。`PTR_MAYBE_NULL`、`PTR_UNTRUSTED`、`MEM_RDONLY` 等是叠加在类型上的标志位。
- **指针的"变量偏移"**:指针类型寄存器的 `var_off`/`r64` 描述相对于对象起点的不确定偏移,`map_value` 的边界检查就用它。

### 2.2 栈帧、调用栈与搜索状态

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct bpf_stack_state` | `include/linux/bpf_verifier.h:267` | 一个 8 字节栈槽:`slot_type[]`(每字节 `STACK_INVALID/SPILL/STACK_MISC/STACK_ZERO`)+ 溢出寄存器 `spilled_ptr` |
| `struct bpf_reference_state` | `:272` | 一个被持有的引用:`id`、`insn_idx`、`parent_id`、`callback_ref` 等;释放(`kfree`/`bpf_obj_drop`)时按 `id` 匹配 |
| `struct bpf_func_state` | `:311` | 一个栈帧:R0–R10 的 `regs[]`、`stack[MAX_BPF_STACK_SLOTS]`、`callsite`、`frameno`、`subprogno`、`in_sleepable`、`in_mmapable_region`、`acquired_refs`、`callback_unroll_depth` 等 |
| `struct bpf_jmp_history_entry` | `:391` | 记录"上一条指令"到"本指令"的跳转,供精度回溯回溯 |
| `struct bpf_verifier_state` | `:416` | 搜索树上的一个节点:`frame[MAX_CALL_FRAMES]` 调用栈、`parent`、`refs[]`、`branches`(尚未探索完的分支数)、`insn_idx`、`curframe`、`speculative`、`jmp_history[]` |
| `struct bpf_verifier_env` | `include/linux/bpf_verifier.h`(`struct bpf_verifier_env`) | 一次校验的全部上下文:`prog`、`ops`、`log`、`cur_state`、`insn_idx`/`prev_insn_idx`、`explored_states[]` 哈希表、`insn_aux_data[]`、`subprog_info[]`、`used_maps[]`、`cfg`、`bt`(backtrack)、权限标志 `allow_ptr_leaks`/`bpf_capable`/`bypass_spec_v1/v4`、统计 `insn_processed`/`jmps_processed` |

### 2.3 cnum:用"圆弧"统一有符号与无符号范围

`include/linux/cnum.h`。v7.3.9 把旧的 `umin/umax/smin/smax` 四元组换成 **cnum(circular number,循环数)**:把 32 位整数看成一个圆(0 在 12 点、`U32_MAX` 在 11 点),一个范围就是从 `base` 顺时针画 `size` 个数的弧。这样有符号区间 `[-1, 0]` 与无符号区间 `[U32_MAX, 0]` 是**同一段弧** `{U32_MAX, 1}`,无需分别维护两套边界,条件跳转时的区间求交也更自然(`cnum32_intersect_with_urange()` / `cnum32_intersect_with_srange()`,`kernel/bpf/cnum.c`)。64 位范围 `struct cnum64 { u64 base; u64 size; }` 同理。`reg_umin()`/`reg_smin()` 等访问器在 `bpf_verifier.h` 中封装。

`struct tnum`(`kernel/bpf/tnum.c`)则记录**逐位**的已知/未知掩码,与 cnum 互补:tnum 回答"哪些位确定",cnum 回答"整体落在哪个区间";两者通过 `__reg_bound_offset()`/`__reg_deduce_bounds()`/`reg_bounds_sync()`(`kernel/bpf/verifier.c:2141-2162`)互相收敛。

## 3. 核心流程

### 3.1 `bpf_check()` 的阶段表

```text
kernel/bpf/verifier.c:21486(bpf_check)
 ├─ 准备:kvzalloc env;从 token 推导 allow_ptr_leaks/bpf_capable(bpf_token_capable);bpf_vlog_init();bpf_diag_init()
 │   程序签名:bpf_prog_calc_tag() + bpf_prog_verify_signature();process_fd_array();security_bpf_prog_load()
 │   非特权程序串行化:bpf_verifier_lock
 ├─ BTF 与子程序:bpf_prepare_btf_info() → bpf_check_core_relo()(CO-RE)→ add_subprogs() → check_subprogs()
 │   → bpf_check_btf_info()(check_btf.c)→ check_and_resolve_insns() → add_kfuncs()
 ├─ 控制流:offload 预处理 → bpf_check_cfg()(cfg.c)→ bpf_compute_postorder() → bpf_stack_liveness_init()(liveness.c)
 │   → check_attach_btf_id() → bpf_compute_const_regs()(const_fold.c)→ bpf_prune_dead_branches()
 │   → sort_subprogs_topo() → bpf_compute_scc() → bpf_compute_live_registers() → mark_fastcall_patterns()
 ├─ 模拟执行:do_check_main() → do_check_subprogs()(各子程序按 BTF 参数独立校验)
 ├─ 后处理:bpf_remove_fastcall_spills_fills() → check_max_stack_depth() → bpf_optimize_bpf_loop()
 │   特权:bpf_opt_hard_wire_dead_code_branches()/bpf_opt_remove_dead_code()/bpf_opt_remove_nops();非特权:sanitize_dead_code()
 │   → bpf_convert_ctx_accesses() → bpf_do_misc_fixups() → bpf_opt_subreg_zext_lo32_rnd_hi32() → bpf_fixup_call_args()
 └─ 收尾:used_maps/used_btfs 拷贝到 aux → convert_pseudo_ld_imm64() → adjust_btf_func()
     → __bpf_prog_select_runtime()(05 篇)→ 释放 maps/btfs 引用
```

| 阶段 | 函数 | 要点 |
| ---- | ---- | ---- |
| 控制流图 | `bpf_check_cfg()`(`kernel/bpf/cfg.c:611`) | 从指令 0 做深度优先,标记每条指令的可达性与前驱/后继(`insn_aux_data[].prune_point`/`jmp_point`/`jump_target`),把 tail call、`ld_abs/ind` 失败、`gotox` 间接跳转的隐含出边都算进去;发现回边即报 "back-edge"(有界循环只能靠 `may_goto`/`bpf_loop`);边数受 `BPF_MAX_GOTOX_EDGES` 限制 |
| 后序与 SCC | `bpf_compute_postorder()`(`:718`)、`bpf_compute_scc()`(`:780`) | 为循环(强连通分量)建立 `bpf_scc_visit` 记录,模拟时 `maybe_enter_scc()`/`maybe_exit_scc()`/`propagate_backedges()`(`states.c`)用它们做状态加宽(widening) |
| 栈活跃性 | `bpf_stack_liveness_init()`(`kernel/bpf/liveness.c:149`)、`bpf_compute_live_registers()`(`:2467`) | 预先算出每条指令处哪些栈槽/寄存器"已死",死槽不参与状态比较,等价性更宽松、剪枝更激进 |
| 挂载目标 | `check_attach_btf_id()`(`kernel/bpf/verifier.c:20804`)→ `bpf_check_attach_target()`(`:20363`) | 解析 `attach_btf_id`/`attach_prog_fd`,确定 fentry/fexit/freplace/LSM/迭代器挂到哪个函数,检查 `expected_attach_type` 合法性(见 [06](./06-ebpf-tracing.md)) |
| 常量折叠 | `bpf_compute_const_regs()`(`kernel/bpf/const_fold.c:233`)、`bpf_prune_dead_branches()`(`:340`) | 前向数据流:对每条指令算出哪些寄存器必为常量,由此判定"条件恒真/恒假"的死分支并提前删除 |
| 模拟执行 | `do_check_main()`/`do_check_subprogs()` → `do_check_common()`(`:19737`) → `do_check()`(`:18658`) | 见 §3.2 |
| 栈深 | `check_max_stack_depth()`(`:5574`) | 沿调用链累加各子程序栈深,总和 ≤ `MAX_BPF_STACK`(512) |
| 死代码 | `bpf_opt_remove_dead_code()`/`bpf_opt_remove_nops()`/`bpf_opt_hard_wire_dead_code_branches()`(`kernel/bpf/fixups.c:630-680`);非特权走 `sanitize_dead_code()`(`kernel/bpf/verifier.c:19678`,把 verifier 未见过(`!seen`)的指令替换为 `BPF_JMP_IMM(BPF_JA, 0, 0, -1)` 陷阱) | |
| ctx 转换 | `bpf_convert_ctx_accesses()`(`kernel/bpf/fixups.c:810`) | 把 `*(u32*)(ctx + off)` 按 `ops->convert_ctx_access` 展开成真实内核字段访问或 helper 调用(见 [07](./07-ebpf-network.md)) |
| 杂项修复 | `bpf_do_misc_fixups()`(`:1617`) | 内联 map 查找(`map_gen_lookup`)、改写 tail call、`may_goto` 展开、内联 `bpf_loop`、隐藏子程序(异常回调)、`bpf_probe_read_kernel` 内联等 |
| 32 位优化 | `bpf_opt_subreg_zext_lo32_rnd_hi32()`(`:708`) | 对只读低 32 位的结果省略零扩展;非特权时把高 32 位随机化 |
| 调用参数 | `bpf_fixup_call_args()`(`:1490`)、`jit_subprogs()`(`:1148`) | 超 5 参调用改写为 `BPF_CALL_ARGS` 栈传参;为每个子程序生成独立 `bpf_prog`(`aux->func[]`) |

### 3.2 模拟执行主循环 `do_check()`

```c
/* kernel/bpf/verifier.c:18658(do_check),节选 */
while (1) {
	if (env->insn_processed > BPF_COMPLEXITY_LIMIT_INSNS) /* 1M,拒绝 */;
	if (env->insn_idx >= env->prog->len)                  /* 跑到末尾,缺 exit */;
	if (bpf_is_prune_point(env, env->insn_idx)) {         /* 跳转目标/CFG 汇合点 */
		err = bpf_is_state_visited(env, env->insn_idx);  /* kernel/bpf/states.c:1260 */
		if (err == 1) goto process_bpf_exit;             /* 等价状态已见过:剪枝 */
	}
	if (bpf_is_jmp_point(env, env->insn_idx))
		bpf_push_jmp_history(env, state, 0, 0, 0, 0);    /* kernel/bpf/backtrack.c:11 */
	if (signal_pending(current)) return -EAGAIN;        /* 可被信号打断 */
	/* BPF_LOG_LEVEL2:打印 "from X to Y:" 与状态 */
	err = do_check_insn(env, &do_print_state);            /* :18548,按 BPF_CLASS 分派 */
	if (error_recoverable_with_nospec(err) && state->speculative)
		goto process_bpf_exit;                            /* 推测路径上的错误可容忍 */
	if (err == INSN_IDX_UPDATED) continue;
	env->insn_idx++;
}
```

每条指令的处理分派(`do_check_insn()`):

| 类 | 处理函数 | 做了什么 |
| -- | -------- | -------- |
| `ALU`/`ALU64` | `check_alu_op()`(`:16179`)→ `adjust_reg_min_max_vals()`(`:15990`)→ `adjust_ptr_min_max_vals()`(`:14823`)/`adjust_scalar_min_max_vals()`(`:15832`) | 更新 `var_off`/`r32`/`r64`;指针算术维护固定偏移与变量偏移,越界立即报错;`sanitize_ptr_alu()`(`:14610`)在 Spectre v1 未缓解时插入掩码/`BPF_NOSPEC` 并进入推测路径 |
| `JMP`/`JMP32` | `check_cond_jmp_op()`(`:17211`);`BPF_CALL` → `check_func_call()`(`:10118`)/`check_helper_call()`(`:11074`)/`check_kfunc_call()`(`:14027`);`EXIT` → `process_bpf_exit_full()`(`:18396`) | 条件跳转:对两个分支分别用比较结果收窄寄存器区间,`push_stack()`(`:1819`)把"另一支"压入待探索栈;`JEQ r, 0` 之类触发 `mark_ptr_or_null_regs()`(`:16975`)把 `_OR_NULL` 类型在非空分支上"落实" |
| `LDX` | `check_load_mem()`(`:6734`)→ `check_mem_access()`(`:6476`) | 按指针类型分派:`PTR_TO_STACK` → `check_stack_read()`(`:4129`,含 spill 回读与对齐检查);`PTR_TO_MAP_VALUE` → `check_map_access()`(`:4811`,有 BTF 时 `btf_struct_access()`);`PTR_TO_CTX` → `check_ctx_access()`(`:4981`,调用 `ops->is_valid_access`);`PTR_TO_PACKET` → `check_packet_access()`(`:4916`);`PTR_TO_BTF_ID` → `btf_struct_access()`(`kernel/bpf/btf.c:7481`),未判空则改写为 `BPF_PROBE_MEM` |
| `STX`/`ST` | `check_store_reg()`(`:6781`)→ `check_stack_write()`(`:4191`)/`check_mem_access()` | 栈写:写寄存器即 spill(`STACK_SPILL`),写立即数按字节记 `STACK_MISC/STACK_ZERO`;map 值写受 `BPF_F_RDONLY`/`MEM_RDONLY` 限制;ctx 写受 `is_valid_access` 限制 |
| `LD` | `check_ld_imm()`(`:17466`)、`check_ld_abs()`(`:17603`) | 解析 `BPF_LD_IMM64` 伪值(01 篇 §4.1);`ld_abs/ind` 仅 socket filter |

到达 `exit` 时 `process_bpf_exit_full()` 依次做:`check_reference_leak()`(`:10816`,所有 `refs[]` 必须已释放,除非在异常回调里)、`check_return_code()`(`:17835`,R0 必须符合程序类型要求:如 `CGROUP_SKB` 为 0/1、tc 为 `TC_ACT_*`、tracing 为 0/1 等)、`bpf_update_branch_counts()`(`kernel/bpf/states.c:273`)把父状态的 `branches--`、`pop_stack()`(`:1777`)回到下一个待探索分支。

**复杂度上限**:`insn_processed` 超过 `BPF_COMPLEXITY_LIMIT_INSNS`(1M,`include/linux/bpf.h:2463`)即拒绝;跳跃序列(`BPF_COMPLEXITY_LIMIT_JMP_SEQ 8192`,`kernel/bpf/verifier.c:200`)、单点状态数(`BPF_COMPLEXITY_LIMIT_STATES 64`,`kernel/bpf/states.c:10`,仅非特权)也有限制。

### 3.3 状态等价与剪枝:`bpf_is_state_visited()`

这是 verifier 能在有限时间内走完"所有路径"的关键。在每个剪枝点(`prune_point`:跳转目标与汇合点),用当前状态 `cur` 与 `explored_states[insn_idx]` 链表里已记录的状态逐个比较(`kernel/bpf/states.c:1260`):

1. `clean_verifier_state()`:先把死寄存器/死栈槽清掉、把不再存活的引用移除;
2. 若 `states_maybe_looping()`(`:1131`)判定像回边且 `states_equal(old, cur, EXACT)` → "infinite loop detected";
3. 若 `states_equal(old, cur, RANGE_WITHIN)`(当前范围被旧状态包含)→ **剪枝**:旧状态已安全探索过,当前路径直接视为安全;若当前状态更"宽",则记录到 `bpf_scc_visit` 供回边传播;
4. 否则把当前状态加入链表,继续探索。

`states_equal()`(`:981`)= `regsafe()`(`:505`,逐寄存器,`id` 经 `check_ids()` 重映射)+ `stacksafe()`(`:701`,逐栈槽)+ `refsafe()`(`:867`,引用集合)。比较只关心与安全相关的信息:非 `precise` 的标量不比较具体范围,只比较"类型/是否可能为指针"。

### 3.4 精度回溯(precision backtracking)

verifier 默认对标量只跟踪"够用"的范围;当某处需要一个**精确**值(例如用标量做 map 偏移、作为 helper 参数长度)却发现它不精确时,调用 `mark_chain_precision(env, regno)`(`kernel/bpf/verifier.c:3428`)→ `bpf_mark_chain_precision()`(`kernel/bpf/backtrack.c:816`):沿着 `jmp_history` 和父状态回溯,`backtrack_insn()`(`:265`)解码历史指令,找出目标寄存器/栈槽"由哪些寄存器算出",把这些来源也标为 `precise`,然后返回 `-EAGAIN` 让模拟**从头再来一遍**;多次迭代直到不再需要新的精度。`propagate_precision()`(`kernel/bpf/states.c:1022`)在剪枝时把精度要求传播到旧状态,避免再次回溯。

### 3.5 函数调用的校验

| 调用形式 | 校验函数 | 要点 |
| -------- | -------- | ---- |
| helper | `check_helper_call()`(`:11074`) | `ops->get_func_proto()` 取 `bpf_func_proto`(参数类型 `arg_type[N]`、返回类型 `ret_type`、`flags`);`check_func_arg()`(`:8862`)逐参检查(`ARG_CONST_*` 要求标量在范围内、`ARG_PTR_TO_MAP_VALUE`/`ARG_PTR_TO_MEM`/`ARG_PTR_TO_STACK`/`ARG_PTR_TO_CTX`/`ARG_PTR_TO_BTF_ID` 等要求相应指针类型且长度足够);`ret_type` 决定 R0(如 `RET_PTR_TO_MAP_VALUE_OR_NULL` 配合 `ref_obj_id` 登记引用);记录 `might_sleep`、`changes_pkt_data`、是否带回调 |
| kfunc | `check_kfunc_call()`(`:14027`) | `find_kfunc_desc()`(`:2553`) 按 BTF 找原型描述,`check_kfunc_args()`(`:12930`) 核对参数;`include/linux/btf.h:18-36` 的标志改变语义:`KF_ACQUIRE`/`KF_RELEASE`/`KF_RET_NULL`/`KF_SLEEPABLE`/`KF_DESTRUCTIVE`/`KF_RCU`/`KF_ITER_NEW/NEXT/DESTROY`/`KF_FASTCALL`/`KF_ARENA_*`/`KF_SPINLOCK_SAFE`/`KF_PERFMON`;`bpf_iter__new/next/destroy` 等 kfunc 另有专门处理(迭代器,见 [09](./09-ebpf-bpffs-iter.md)) |
| bpf-to-bpf | `check_func_call()`(`:10118`) | 用 `btf_prepare_func_args()`(`kernel/bpf/btf.c:8103`)按 BTF 原型准备 R1–R5,压入新帧(`MAX_CALL_FRAMES`),模拟进入子程序;`check_max_stack_depth()` 保证总栈深 ≤ 512 |

### 3.6 日志与诊断

- `log.c`:`bpf_vlog_init()`(`:31`)分配用户 `log_buf`,`bpf_verifier_vlog()`(`:60`)写入,`bpf_vlog_finalize()`(`:226`)回写 `log_true_size`。级别:`BPF_LOG_LEVEL1`(1,出错时打印)、`BPF_LOG_LEVEL2`(2,每条指令前后打印状态)、`BPF_LOG_STATS`(4,结束打印统计)、`BPF_LOG_FIXED`(8,不截断)(`include/linux/bpf_verifier.h:742-748`)。`print_verifier_state()`(`:700`)负责把寄存器/栈打印成 `R0_w=inv1337 R1=ctx(id=0,off=0,imm=0) ... fp-16_w=map_value ...` 这种人类可读格式。
- `diagnostics.c`(7.3.x 新增):`bpf_diag_enabled()`(`:225`,任意日志级别开启)后,verifier 在报错处附带**源码行 + 反汇编 + 原因 + 建议**(如 `bpf_diag_program_structure()`、`bpf_diag_ctx_active()`),依赖 `bpf_diag_fmt_btf_type()` 输出类型名。

### 3.7 BTF 与 CO-RE

`kernel/bpf/btf.c` 负责 BTF 的解析(`btf_parse_hdr()`、`btf_add_type()`)、校验与查询:`btf_type_by_id()`、`btf_resolve_size()`、`btf_type_name_to_buf()`;对 verifier 最重要的是 `btf_struct_access()`(`:7481`,决定 `PTR_TO_BTF_ID` 能否按某个成员访问、偏移与大小)、`btf_ctx_access()`(`:6948`,fentry/LSM 程序的 ctx 访问按 BTF 参数类型判定)、`btf_prepare_func_args()`、kfunc 集合(`btf_kfunc_id_set_contains()`,`:9134`)。`check_btf.c` 的 `bpf_check_core_relo()`(`:341`)处理 CO-RE 重定位记录(`bpf_core_relo`),由 `kernel/bpf/btf_relocate.c`(与 libbpf 共享同一实现)计算重定位结果;`bpf_check_btf_info()`(`:438`)校验 `func_info`/`line_info` 与子程序布局一致。

## 4. 关键代码走读

### 4.1 `do_check_common()`:初始状态如何建立

`kernel/bpf/verifier.c:19737`。每个(子)程序独立校验:新建 `bpf_verifier_state`,`frame[0]` 经 `init_func_state()`(`:2342`,内部把所有寄存器置为 `NOT_INIT`、R10 设为 `PTR_TO_STACK`,`:2328`)初始化。主程序把 R1 设为 `PTR_TO_CTX`(`mark_reg_known_zero()`),并对 `ctx_arg_info` 中标记为 refcounted 的参数 `acquire_reference()`;子程序(全局函数)按 `btf_prepare_func_args()` 逐参数设置类型(`PTR_TO_CTX`/`SCALAR_VALUE`/`PTR_TO_MEM`/`PTR_TO_BTF_ID`/`PTR_TO_DYNPTR`/`PTR_TO_ARENA`),然后 `do_check(env)`。结束后把 `sub->insns_total` 累加,`do_check_main()` 把主程序栈深回填到 `prog->aux->stack_depth`。

### 4.2 `bpf_is_state_visited()` 中的循环与剪枝

`kernel/bpf/states.c:1260`。对 `iter_next`(`is_iter_next_insn()`)与 `may_goto`(`is_may_goto_insn_at()`)位置,用 `RANGE_WITHIN` 比较——迭代器状态(`bpf_iter_state`)深度不同也视为等价(`iter_active_depths_differ()`);其他位置先 `states_maybe_looping()` 再 `states_equal(..., NOT_EXACT)`。当 `states_equal` 为真且不强制新状态(`force_new_state`:`BPF_F_TEST_STATE_FREQ`、checkpoint、jmp_history 过长),`propagate_precision()` 后返回 1 通知 `do_check()` 剪枝。

### 4.3 `bpf_check_cfg()`:可达性与回边

`kernel/bpf/cfg.c:611`。用显式栈做 DFS,`insn_state[]` 取 `DISCOVERED`/`EXPLORED`;`visit_insn()`(`:472`)识别每种指令的后继(条件跳转两条、`JA` 一条、`CALL` 顺序、`EXIT` 无、`ld_abs/ind` 额外的"失败即返回"、`gotox` 经 `visit_gotox_insn()`(`:378`)展开 map 中所有目标),遇到 `EXPLORED` 的后继即回边 → "back-edge from insn X to Y"。

## 5. 配置与开关

| 配置 / 标志 | 影响 |
| ----------- | ---- |
| `CONFIG_DEBUG_INFO_BTF` | kfunc、`PTR_TO_BTF_ID`、fentry/fexit/LSM、struct_ops 都依赖 vmlinux BTF;缺失时 `bpf_check()` 报 "in-kernel BTF is malformed" |
| `CONFIG_BPF_LSM` | `bpf_lsm_verify_prog()` 的附加检查;`BPF_PROBE_MEM` 异常表项 |
| `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` | 决定 `env->strict_alignment` 默认值 |
| `CONFIG_BPF_JIT` | `jit_subprogs()`、tail call 直接跳转等需 JIT;trampoline 相关校验 |
| `CONFIG_NET_CLS_BPF` 等各程序类型开关 | 决定 `bpf_verifier_ops[]` 中哪些类型非空 |
| `BPF_F_STRICT_ALIGNMENT` / `BPF_F_ANY_ALIGNMENT` | 程序级对齐策略(`attr->prog_flags`) |
| `BPF_F_TEST_STATE_FREQ`(需 CAP_BPF)/ `BPF_F_TEST_REG_INVARIANTS` | 测试用:随机强制新状态 / 检查寄存器不变量 |
| `BPF_F_TEST_RND_HI32` | 测试用:模拟非特权下高 32 位随机化 |
| `BPF_F_SLEEPABLE` | 程序可在可睡眠上下文运行(允许 `bpf_copy_from_user` 等),verifier 追踪 `might_sleep` |
| `kernel.unprivileged_bpf_disabled`、`bpf_bypass_spec_v1/v4()` | 非特权程序走更严格的掩码与死代码清理 |
| `bpf_diag_enabled()`(任意 `log_level > 0`) | 开启诊断输出 |

## 6. 与其他模块的交互

- **系统调用**([03](./03-ebpf-syscall.md)):`bpf_prog_load()` 提供 attr、log 缓冲区与 token;verifier 结束后 `__bpf_prog_select_runtime()` 选引擎。
- **运行时**([05](./05-ebpf-runtime.md)):verifier 改写后的指令由解释器/JIT 消费;`jit_subprogs()` 把子程序拆成独立 `bpf_prog`。
- **map**([04](./04-ebpf-maps.md)):`check_map_access()` 依赖 `map->btf_value_type_id` 与 `map_gen_lookup`;`bpf_map_area_alloc` 的 BTF 字段(`spin_lock`/`list_head`/`kptr`)在 `map_check_btf()` 解析后被 `btf_struct_access()` 使用。
- **BTF**:见 §3.7;`/sys/kernel/btf/vmlinux` 由 `kernel/bpf/sysfs_btf.c` 导出。
- **各程序类型**:`ops->is_valid_access` / `convert_ctx_access` / `get_func_proto` 由各子系统提供 —— [06](./06-ebpf-tracing.md)、[07](./07-ebpf-network.md)、[08](./08-ebpf-cgroup-lsm.md)。

## 7. 参考资料

- `Documentation/bpf/verifier.rst`:官方 verifier 概述(剪枝、状态等价、复杂度限制)。
- `Documentation/bpf/btf.rst`、`Documentation/bpf/kfuncs.rst`、`Documentation/bpf/llvm_reloc.rst`(CO-RE 重定位)。
- `tools/testing/selftests/bpf/verifier/`:每个机制的回归用例,是理解边界条件的最佳材料。
