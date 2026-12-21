# 05 eBPF 运行时:解释器、JIT 框架与 tail call

> **对应源码**:`kernel/bpf/core.c`、`include/linux/filter.h`(`bpf_prog_run()` 族)、`include/linux/bpf.h`(`bpf_prog_array`、dispatcher、JIT 相关声明)、`kernel/bpf/dispatcher.c`、`kernel/bpf/offload.c`、`arch/x86/net/bpf_jit_comp.c`(仅引用,x86 细节见 [arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md))
> **内核版本**:v7.3.9

## 1. 概述

verifier 放行之后,程序进入运行时:`__bpf_prog_select_runtime()`(`kernel/bpf/core.c:2694`)决定 `prog->bpf_func` 指向**解释器**(`__bpf_prog_run{32..512}` 之一)还是 **JIT 产物**;之后所有执行都归结为 `bpf_prog_run(prog, ctx)` → `dfunc(ctx, prog->insnsi, prog->bpf_func)`。本篇讲三件事:解释器如何用 256 项跳转表在 C 里实现一台虚拟机;JIT 的通用框架(execmem 大页打包、RO/RX 双页、常量盲化、kallsyms、内存计费)如何与架构无关的 verifier/解释器衔接;tail call 的间接/直接两种实现;最后是 dispatcher、网卡 offload 与程序释放。架构相关的指令翻译放在 `docs/arch/<arch>/`。

## 2. 关键数据结构

| 结构 / 符号 | 位置 | 作用 |
| ----------- | ---- | ---- |
| `prog->bpf_func` | `include/linux/bpf.h`(`struct bpf_prog`) | 真正的执行入口,签名 `(ctx, insnsi) -> u32`;解释器入口与 JIT 入口同签名 |
| `prog->jited` / `prog->jit_requested` / `prog->jit_required` | 同上 | 是否已 JIT;是否请求 JIT(sysctl);是否**必须** JIT(percpu map 内联、子程序 tail call 等场景由 verifier 置位) |
| `interpreters[]` | `kernel/bpf/core.c:2467` | 16 个按栈大小(32..512 字节,步长 32)特化的解释器入口 `__bpf_prog_run##stack_size` |
| `interpreters_args[]` | `:2480` 附近 | 同上,但接受 5 个寄存器参数(`__bpf_prog_run_args##stack_size`),供 `BPF_CALL_ARGS` 栈传参调用使用 |
| `struct bpf_prog_array` / `bpf_prog_array_item` | `include/linux/bpf.h` | 只增不减的多程序链:RCU 保护,`items[]` 每项含 `prog` + `bpf_cookie`;cgroup、trampoline、kprobe-multi 等用它遍历 |
| `struct bpf_binary_header` / `bpf_jit_binary_pack` | `kernel/bpf/core.c` | JIT 镜像页头;pack 形式分 `ro_header`(可写)与 `header`(RX)两块 |
| `struct bpf_prog_pack` | `:900` 附近 | 2 MiB × NUMA 节点的大页池,`bpf_prog_pack_alloc()` 以 `BPF_PROG_CHUNK_SIZE` 为单位切分给多个程序 |
| `struct bpf_dispatcher` | `include/linux/bpf.h:1601`(`BPF_DISPATCHER_INIT`) | 一段可打补丁的跳转代码,`BPF_DISPATCHER_FUNC(xdp)` 替代 `bpf_dispatcher_nop_func` |
| `struct bpf_prog_offload` | `kernel/bpf/offload.c` | 绑定到网卡并由驱动验证/编译的程序 |
| `prog->stats` / `prog->active` | `struct bpf_prog` | per-CPU 统计(`BPF_ENABLE_STATS`:cnt/nsecs)与 `BPF_NR_CONTEXTS`(4:normal/softirq/hardirq/NMI,`include/linux/bpf.h:1923`)字节的递归上下文计数器 |

## 3. 核心流程

### 3.1 运行时选择:`__bpf_prog_select_runtime()`

见 [00](./00-ebpf-overview.md) §4.1 的代码走读。要点:

1. `fp->bpf_func` 已设置说明是 JIT 子程序(`jit_subprogs()` 产物),直接 `finalize`;
2. `bpf_prog_select_interpreter()`(`:2637`):`CONFIG_BPF_JIT_ALWAYS_ON` 时直接返回 false;否则按 `round_up(stack_depth, 32) / 32 - 1` 选 `interpreters[idx]`——栈深超过 512(may_goto 扩展导致)时用 `__bpf_prog_ret0_warn`;
3. 非解释器或 `jit_required` → `bpf_prog_jit_compile()`(`:2660`):先看 `bpf_prog_need_blind()`,`bpf_jit_blind_constants()`(`:1570`)把 `imm` 常量改写为"随机数 XOR"指令序列(防 JIT 常量暴露),再调架构的 `bpf_int_jit_compile()`;盲化失败回退原程序;
4. offload 程序走 `bpf_prog_offload_compile()`(`kernel/bpf/offload.c:437`);
5. `bpf_prog_lock_ro()`(`include/linux/filter.h:1163`)把镜像设为只读(RX 页已是只执行);`bpf_check_tail_call()`(`:2614`)拒绝"JIT 程序 tail call 到非 JIT 程序"等不兼容组合。

### 3.2 解释器:`___bpf_prog_run()`

`kernel/bpf/core.c:1872`。核心是一张 **256 项的 `jumptable[]`**,以 `code` 字节为下标,值是 GCC 扩展的标签地址(`&&ALU64_ADD_X` 等);所有未定义 opcode 指向 `default_label`(非法指令)。宏 `BPF_INSN_MAP(BPF_INSN_2_LBL, BPF_INSN_3_LBL)` 由 `include/linux/filter.h` 的指令表生成,再加内部指令(`JMP_CALL_ARGS`、`JMP_TAIL_CALL`、`ST_NOSPEC`、`LDX_PROBE_MEM*`)。

```c
/* :2419-2430,按栈大小特化 */
#define DEFINE_BPF_PROG_RUN(stack_size)				\
static unsigned int PROG_NAME(stack_size)(const void *ctx, const struct bpf_insn *insn) \
{									\
	u64 stack[stack_size / sizeof(u64)];	/* BPF 栈就在 C 栈上 */	\
	u64 regs[MAX_BPF_EXT_REG] = {};		/* R0..R10 + AX */		\
	FP = (u64)(unsigned long)&stack[ARRAY_SIZE(stack)];		\
	ARG1 = (u64)(unsigned long)ctx;					\
	return ___bpf_prog_run(regs, insn);				\
}
```

主循环:

```c
u32 tail_call_cnt = 0;
select_insn:
	goto *jumptable[insn->code];
	/* 例:ALU64_ADD_X 标签处:BPF_DST = BPF_DST + BPF_SRC; 然后 CONT */
ALU64_ADD_X:
	BPF_DST = BPF_DST + BPF_SRC;
	CONT;                                   /* insn++; goto select_insn; */
JMP_CALL:                                /* helper / kfunc / 内联函数调用 */
	BPF_R0 = (__bpf_call_base + insn->imm)(BPF_R1, ..., BPF_R5);
	CONT;
JMP_TAIL_CALL: {                         /* :2183 附近 */
	struct bpf_map *map = (struct bpf_map *)(unsigned long)BPF_R2;
	struct bpf_array *array = container_of(map, struct bpf_array, map);
	u32 index = BPF_R3;
	if (unlikely(index >= array->map.max_entries)) goto out;
	if (unlikely(tail_call_cnt >= MAX_TAIL_CALL_CNT)) goto out;
	prog = READ_ONCE(array->ptrs[index]);
	if (!prog) goto out;
	tail_call_cnt++;
	insn = prog->insnsi;                 /* 直接切换到目标程序 */
	goto select_insn;
}
```

寄存器是局部数组 `regs[]`(`BPF_R0`…是宏 `regs[BPF_REG_0]`),栈是定长数组,FP 指向栈顶,`ctx` 放 R1;因此解释器入口本身是一个普通的 C 函数,可以像其他函数一样被调用、被 trampoline 引用。

### 3.3 JIT 通用框架(`CONFIG_BPF_JIT`)

| 环节 | 函数 | 说明 |
| ---- | ---- | ---- |
| 代码生成 | `bpf_int_jit_compile(env, prog)`(架构实现,如 `arch/x86/net/bpf_jit_comp.c:3994`) | 契约:成功置 `prog->jited = 1`、`jited_len`、`bpf_func` 指向镜像;失败保持未 JIT 状态 |
| 镜像分配 | `bpf_jit_binary_pack_alloc(proglen, &image, alignment, &rw_header, &rw_image, ...)`(`:1197`) | 从 `bpf_prog_pack` 大页池按块分配 `BPF_PROG_CHUNK_SIZE` 的倍数;先在**可写镜像**(`rw_image`)生成代码,`bpf_jit_binary_pack_finalize()`(`:1243`)再把正式镜像设为 RX、rw 页设为 RO(不支持 ROX 的架构用双页映射),避免 W^X 违规 |
| 空洞填充 | `bpf_jit_fill_hole_with_zero()`(`:889`) | 未用块填非法指令,JIT 在代码末尾用 `emit_jump` 跳过填充 |
| 内存计费 | `bpf_jit_charge_modmem()`(`:1114`)/`bpf_jit_uncharge_modmem()` | `bpf_jit_current` 超过 `net.core.bpf_jit_limit`(启动时取 execmem 上限的一半)即拒绝加载 |
| 只读保护 | `bpf_prog_lock_ro()` → `set_memory_rox()` / `set_vm_flush_reset_perms()` | |
| 符号导出 | `bpf_prog_kallsyms_add()`(`:675`) | 条件:`jited` 且非 cBPF、`bpf_token_capable(CAP_BPF)`;把 JIT 镜像注册为 `bpf_ksym`(latch tree + 链表);`/proc/kallsyms` 中是否显示由 `net.core.bpf_jit_kallsyms` 控制(`bpf_get_kallsym()`,`:807` 调 `bpf_jit_kallsyms_enabled()`);`bpf_address_lookup()`(`:726`)供栈回溯 |
| 调试行信息 | `bpf_prog_alloc_jited_linfo()`(`:182`)/`bpf_prog_fill_jited_linfo()`(`:234`) | 把 `line_info` 的 insnsi 偏移映射到 JIT 地址,供 `bpf_prog_test_run` 与 `bpf_get_stack` 输出 |
| 常量盲化 | `bpf_jit_blind_constants()`(`:1570`)、`bpf_jit_blinding_enabled()`(`include/linux/filter.h:1471`) | `net.core.bpf_jit_harden`:0 关闭;1 只对非 CAP_BPF 程序盲化;2 对所有程序盲化;具体改写见 `bpf_jit_blind_insn()`(`:1362`) |

### 3.4 tail call:间接与直接

```text
bpf_tail_call(ctx, prog_array, index)
   │ verifier: 改写为 BPF_JMP | BPF_TAIL_CALL,imm = map 指针(内核指针),off = poke 槽位号
   ├─ 间接(解释器 / 未优化 JIT):
   │    JMP_TAIL_CALL → array->ptrs[index] → 切换到 prog->insnsi,复用当前栈,tail_call_cnt++(≤ 33)
   └─ 直接(JIT,poke 机制):
        bpf_jit_add_poke_descriptor() 记录 (map, key) → prog->aux->poke_tab[]
        加载时 prog_array_map_poke_track() 登记到 map;
        prog_array_map_poke_run()(kernel/bpf/arraymap.c:1168)在数组元素变化时
          → bpf_arch_text_poke()(x86: smp_text_poke_single(),int3 + IPI 同步,5 字节 nop ↔ 近跳转)
          → JIT 代码里 emit_bpf_tail_call_direct() 预留的 5 字节补丁点被改成
             "jmp <目标程序入口>";目标被删除时改回 nop 走间接路径
bpf_tail_call_static(ctx, prog_array, index):index 为常量时用,直接跳转且不占 tail_call_cnt
```

`tail_call_reachable`(`prog->aux`)由 verifier 计算,决定 JIT 序言是否要为 tail call 预留 `X86_TAIL_CALL_OFFSET`(x86)并保存被调用者寄存器;`bpf_check_tail_call()`(`kernel/bpf/core.c:2614`)在运行时选择后确认"JIT 程序只能 tail call 到 JIT 程序"等约束。

### 3.5 dispatcher:绕过 C 代码的直接跳转

`include/linux/bpf.h:1601-1673`、`kernel/bpf/dispatcher.c`。`DEFINE_BPF_DISPATCHER(xdp)`(`net/core/filter.c:12312`)声明一段 `BPF_DISPATCHER_MAX 48`(`include/linux/bpf.h:1467`)字节的跳转代码;`__bpf_prog_run(prog, xdp, BPF_DISPATCHER_FUNC(xdp))` 调用 `bpf_dispatcher_xdp_func(ctx, insnsi, bpf_func)`,JIT 后的它根据 `insnsi`(程序身份)直接 `jmp` 到目标程序,省去 `bpf_dispatcher_nop_func` 的间接调用。`bpf_dispatcher_change_prog()`(`:137`)在程序加入/离开 dispatcher 时重新生成代码——主要用户是 `bpf_prog_test_run_xdp()` 的 live frames 模式(`BPF_F_TEST_XDP_LIVE_FRAMES`,把 `XDP_TX` 改成"重定向回同一 ifindex"后连续运行)。

### 3.6 网卡 offload

`kernel/bpf/offload.c`。`prog_ifindex` 指定网卡时 `bpf_prog_dev_bound_init()`(`:235`)建立 `struct bpf_prog_offload`;两种模式:**dev-bound**(`BPF_F_XDP_DEV_BOUND_ONLY`,只在 verifier 侧借用驱动的 `ndo_bpf` 信息,仍在 CPU 上跑)与 **offloaded**(由网卡编译执行)。verifier 通过 `bpf_prog_offload_verifier_prep()`(`:310`)、`bpf_prog_offload_verify_insn()`(`:326`)、`bpf_prog_offload_finalize()`(`:342`)把每条指令交给驱动的 verifier 回调;`bpf_prog_offload_compile()`(`:437`)触发驱动编译;`bpf_prog_offload_info_fill()`(`:474`)填充 `bpf_prog_info.offload`。map 同理有 `bpf_map_offload_*`(`:579-685`)与 `bpf_map_offload_ops`(`kernel/bpf/syscall.c:114`)。

### 3.7 程序释放

```text
bpf_prog_put(prog)                          kernel/bpf/syscall.c:2523
  → __bpf_prog_put():2529 → refcnt 归零 → __bpf_prog_put_noref():2476
      → INIT_WORK(bpf_prog_put_deferred):2496 → schedule_work()
          → bpf_prog_free_images():3099     释放 JIT 镜像(经 bpf_prog_pack_free)
          → __bpf_prog_free():295           vfree(prog->aux->...)、vfree(prog)
```

延迟到工作队列的原因:释放时可能仍有 CPU 正在执行这段程序,需要等 RCU 宽限期;若程序含子程序(`aux->func[]`),`__bpf_prog_put_noref()` 对每个子程序递减引用(`real_func_cnt` 次)。JIT 镜像已注册 kallsyms 的,先 `bpf_prog_kallsyms_del_all()`(`:548`)并在 `synchronize_rcu_tasks()` 后才回收页。

## 4. 关键代码走读

### 4.1 `bpf_prog_run_array()`:多程序链的执行模板

`include/linux/bpf.h:2653`

```c
bpf_prog_run_array(const struct bpf_prog_array *array, const void *ctx, bpf_prog_run_fn run_prog)
{
	RCU_LOCKDEP_WARN(!rcu_read_lock_held(), "no rcu lock held");
	migrate_disable();
	old_run_ctx = bpf_set_run_ctx(&run_ctx.run_ctx);     /* 供 bpf_get_attach_cookie() 等读取 */
	item = &array->items[0];
	while ((prog = READ_ONCE(item->prog))) {
		run_ctx.bpf_cookie = item->bpf_cookie;
		ret &= run_prog(prog, ctx);                       /* 调用方提供:直接 run / 先判 active */
		item++;
	}
	bpf_reset_run_ctx(old_run_ctx);
	migrate_enable();
	return ret;
}
```

`run_prog` 回调让各子系统决定重入策略:cgroup 用 `bpf_prog_run_array_cg()`(`kernel/bpf/cgroup.c:84`)配合 `cgroup_bpf_enabled_key` 静态分支;tracing 的 `__bpf_trace_run()`(`kernel/trace/bpf_trace.c:2118`)用 `rcu_read_lock_tasks_trace()` 支持可睡眠程序;uprobe 用 `bpf_prog_run_array_uprobe()`(`:2693`)。`struct bpf_prog_array` 本身是"复制后 RCU 替换"的不可变结构(`bpf_prog_array_copy()`、`bpf_prog_array_update_at()`,`kernel/bpf/core.c:2943-2963`),读者永远看到一致的快照。

### 4.2 递归保护:`bpf_prog_get_recursion_context()`

`prog->active` 是 per-CPU 的 `u8[BPF_NR_CONTEXTS]`(`include/linux/bpf.h:1923`,四种上下文:normal/softirq/hardirq/NMI)。`bpf_prog_get_recursion_context(prog)`(`:2228`)判断当前处于哪种上下文并对该字节 `++`,若已非零说明同一程序在同上下文重入(例如程序触发的 helper 又间接调回了它自己),返回 false;调用方(如 `bpf_prog_run_array_sleepable()`、trampoline 的 `__bpf_tramp_enter`)**跳过执行**并 `bpf_prog_inc_misses_counter()`(`:3292`),该计数以 `recursion_misses` 出现在 fdinfo 中。执行结束用 `bpf_prog_put_recursion_context()` 对应 `--`。不同上下文之间允许嵌套(硬中断打断软中断里的程序是正常的)。

## 5. 配置与开关

| 配置 / sysctl | 影响 |
| ------------ | ---- |
| `CONFIG_BPF_JIT` | 是否编译 JIT 框架;trampoline、struct_ops、tail call 直接跳转依赖它 |
| `CONFIG_BPF_JIT_ALWAYS_ON` | 无解释器,`bpf_prog_select_interpreter()` 恒 false,`bpf_jit_enable = 1` 固定 |
| `CONFIG_BPF_JIT_DEFAULT_ON` | `bpf_jit_enable` 默认 1(`IS_BUILTIN(CONFIG_BPF_JIT_DEFAULT_ON)`,`kernel/bpf/core.c:556`) |
| `CONFIG_EXECMEM` / `HAVE_EBPF_JIT` / `ARCH_WANT_DEFAULT_BPF_JIT` | execmem 分配器与架构 JIT 可用性 |
| `net.core.bpf_jit_enable`(0/1/2) | 2 额外把 JIT 镜像 dump 到 kernel log |
| `net.core.bpf_jit_harden`(0/1/2) | 常量盲化范围 |
| `net.core.bpf_jit_kallsyms`(0/1) | JIT 符号是否进 kallsyms(需 CAP_BPF) |
| `net.core.bpf_jit_limit` | JIT 内存上限(`bpf_jit_limit_max` 的一半起) |
| `CONFIG_X86_KERNEL_IBT`、`CONFIG_CFI_CLANG`、`CONFIG_RETPOLINE` | x86 JIT 代码的 ENDBR/CFI/间接跳转形态,见 [arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md) |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):改写后的指令是运行时的输入;`jit_subprogs()`、`may_goto` 展开、`map_gen_lookup` 内联都在 verifier 末尾完成。
- **指令集**([01](./01-ebpf-instruction-set.md)):解释器跳转表与 JIT 翻译的依据。
- **map**([04](./04-ebpf-maps.md)):`PROG_ARRAY` 的 poke 机制。
- **tracing**([06](./06-ebpf-tracing.md)):trampoline 由 `arch_prepare_bpf_trampoline()` 生成,与 JIT 共用镜像分配与 kallsyms 基础设施。
- **网络**([07](./07-ebpf-network.md)、[net/14](../net/14-net-xdp.md)):`BPF_DISPATCHER_FUNC(xdp)`、offload。
- **内存**:`bpf_prog_pack_alloc` 依赖 execmem —— [memory/42-mm-vmalloc.md](../memory/42-mm-vmalloc.md)。

## 7. 参考资料

- `Documentation/bpf/bpf_prog_run.rst`:执行包装与返回值约定。
- `Documentation/admin-guide/sysctl/net.rst`:`bpf_jit_enable`/`bpf_jit_harden`/`bpf_jit_kallsyms`/`bpf_jit_limit` 说明。
- `tools/testing/selftests/bpf/test_progs.c` 中的 `test_jit_*`、`test_tail_call_*`、`test_verif_scale` 等。
