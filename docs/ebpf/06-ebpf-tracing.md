# 06 eBPF tracing:kprobe、tracepoint、fentry/fexit 与 trampoline

> **对应源码**:`kernel/trace/bpf_trace.c`、`kernel/bpf/trampoline.c`、`kernel/bpf/syscall.c`(`bpf_tracing_prog_attach()`、`bpf_perf_link_attach()`、`bpf_raw_tp_link_attach()`)、`include/linux/bpf.h`(`struct bpf_trampoline`、`struct bpf_tramp_image`、`struct bpf_tramp_link`)、`include/linux/tracepoint-defs.h`、`kernel/trace/trace_kprobe.c`、`kernel/trace/trace_uprobe.c`、`kernel/events/core.c`
> **内核版本**:v7.3.9

## 1. 概述

tracing 是 eBPF 最早、也最成熟的应用域:在内核函数(kprobe/uprobe/fentry/fexit)、静态 tracepoint、perf 事件上运行观测程序,把栈、参数、时间戳写进 ringbuf/map,开销远低于传统 tracer。涉及五种程序类型(`KPROBE`、`TRACEPOINT`、`PERF_EVENT`、`RAW_TRACEPOINT(_WRITABLE)`、`TRACING`,以及用于 freplace 的 `EXT`),它们的 verifier/prog ops 都定义在 `kernel/trace/bpf_trace.c:1409-1958`。

两种挂载模型并存:**perf_event 模型**(kprobe/uprobe/tracepoint/perf 事件,程序先挂到 perf 事件上,perf 事件再挂到探针)和 **link 模型**(`BPF_LINK_CREATE`,v5.15+ 推崇)。fentry/fexit/freplace/LSM/struct_ops 则完全建立在 **trampoline**(`kernel/bpf/trampoline.c`)之上:在目标函数入口打一个跳转,跳到一段由 JIT 生成的跳板代码,跳板依次调用 BPF 程序和原函数。本篇讲这两条路径;freplace 的 freplace→trampoline 机制也是 [08](./08-ebpf-cgroup-lsm.md)(LSM)与 [10](./10-ebpf-struct-ops.md)(struct_ops)的基础。

## 2. 关键数据结构

| 结构 | 位置 | 作用 |
| ---- | ---- | ---- |
| `struct bpf_raw_event_map` | `include/linux/tracepoint-defs.h:56` | 每个 `EXPORT_TRACEPOINT_EVENT` 生成的静态表项:`tp`(tracepoint)、`bpf_func`(原始函数,供 fprobe/raw_tp 调用)、`num_args`、`writable_size`;同名表项用 section 名关联,`bpf_get_raw_tracepoint()` 按名查找 |
| `struct bpf_raw_tp_link` | `include/linux/bpf.h:2079` | 嵌入 `bpf_tramp_link`;挂在 raw tracepoint 上的 link |
| `struct bpf_tramp_node` | `:2034` | `link` + `tramp_hlist`(挂在 trampoline 的某类链表上)+ `bpf_cookie` |
| `struct bpf_tramp_link` | `:2040` | `struct bpf_link` + `struct bpf_tramp_node`;tracing/LSM/struct_ops 的 link 都基于它 |
| `struct bpf_tracing_link` | `:2050` | fentry/fexit/freplace/LSM 的 link(`tgt_prog`、`attach_btf_id` 等) |
| `struct bpf_attach_target_info` | `:1460` 附近 | `bpf_check_attach_target()` 的输出:`fmodel`(函数原型)、`tgt_addr`、`tgt_mod`、`tgt_name`、`tgt_type` |
| `struct bpf_trampoline` | `:1424` 附近 | 以 `key`(目标函数身份)索引、`ip` 挂到全局哈希;`progs_hlist[BPF_TRAMP_MAX]` 分 fentry/fexit/replace 三类链表,`fops`(ftrace 直接调用 ops)、`cur_image`、`images` 链表、`extension_prog`、`flags` |
| `struct bpf_tramp_image` | `:1393` | 一代跳板镜像:`image`/`size`、`ksym`、`pcref`(percpu ref,保证运行中的镜像不被释放)、`call_orig`、`nr_skips`/`skips`(freplace 跳过原函数的条件) |
| `struct bpf_kprobe_multi_link` / `bpf_uprobe_multi_link` | `kernel/trace/bpf_trace.c` | 内嵌 `struct fprobe fp`;`addrs[]`、`cookies[]`、`cnt`;按地址排序以便二分查找 cookie |
| `struct bpf_perf_link` | `kernel/bpf/syscall.c:3989` | 持有 perf_event 的 file,关 fd 时 `perf_event_detach_bpf_prog()` |
| `struct bpf_run_ctx` 族 | `include/linux/bpf.h:2605-2625` | 空 `bpf_run_ctx` 作为"当前正在运行哪个程序"的句柄;`bpf_trace_run_ctx`(cookie、is_uprobe)、`bpf_tramp_run_ctx`(cookie、saved_run_ctx);`bpf_set_run_ctx()`/`bpf_reset_run_ctx()`(`:2627`/`:2638`)切换,读取方直接访问 `current->bpf_ctx` |

## 3. 核心流程

### 3.1 加载期:确定挂到哪个函数

`BPF_PROG_TYPE_TRACING`/`EXT`/`LSM` 加载时,verifier 的 `check_attach_btf_id()`(`kernel/bpf/verifier.c:20804`)→ `bpf_check_attach_target()`(`:20363`):

1. `attach_prog_fd` 指向另一个 BPF 程序(freplace / 扩展),或 `attach_btf_id` 指向 vmlinux/module BTF 中的函数(或 `attach_btf_obj_fd` 指定 module BTF);
2. 用 `btf_type_by_id()` 找到 `BTF_KIND_FUNC`,校验它不是 static(除非同模块)、位于 `.text` 可打补丁区段,`btf_func_model` 解析出每个参数的类型与大小(≤ 6 个寄存器参数,支持 `BTF_FMODEL_*=SIGNED/_SCALAR` 等属性);
3. 按 `expected_attach_type` 分类:`BPF_TRACE_FENTRY`/`FEXIT`/`FSESSION` 走 trampoline;`BPF_MODIFY_RETURN` 要求目标函数可能被替换返回值(检查 `check_attach_modify_return()`);`BPF_LSM_MAC` 要求目标是 `bpf_lsm_*` 钩子;`BPF_TRACE_ITER` 要求目标是 `bpf_iter_<target>` 结构体;`BPF_TRACE_FENTRY_MULTI`/`FEXIT_MULTI`(`is_tracing_multi()`)允许一个程序挂到多个函数。
4. 结果写入 `prog->aux->attach_btf`/`attach_btf_id`/`attach_func_name`/`attach_func_proto`/`dst_prog`;verifier 据此把 R1 初始化为 `PTR_TO_CTX` 或按 BTF 准备参数(`btf_prepare_func_args()`),并要求 R0 返回类型与目标一致(fexit/freplace)。

kprobe 类程序的 attach 目标在**挂载时**才确定(`link_create.kprobe_multi.addrs/syms`),加载期只要求 `prog->kprobe_override` 等标志合法。

### 3.2 trampoline:fentry/fexit/freplace/LSM 的执行骨架

```text
bpf_tracing_prog_attach()(kernel/bpf/syscall.c:3660)
 ├─ 多次挂载保护、bpf_trampoline_compute_key(tgt_prog, attach_btf, btf_id)
 ├─ bpf_trampoline_get(key, &tgt_info)            kernel/bpf/trampoline.c:1274 → bpf_trampoline_lookup()(:373,全局哈希)
 ├─ bpf_tramp_link_init(&link->link.node, BPF_LINK_TYPE_TRACING, &bpf_tracing_link_lops, prog, cookie)
 ├─ bpf_link_prime() → bpf_trampoline_link_prog(&link->link.node, tr, tgt_prog)   :1050
 │      → bpf_trampoline_add_prog()(:898):按 prog->type/expected_attach_type 选 fentry/fexit/replace 链表
 │      → bpf_trampoline_update(tr, ...)            :719
 │           ├─ 按 flags 组装 BPF_TRAMP_F_CALL_ORIG / SKIP_FRAME / RESTORE_REGS / IP_ARG / RET_FENTRY_RET / SHARE_IPMODIFY / TAIL_CALL_CTX / INDIRECT
 │           ├─ im = bpf_tramp_image_alloc(key, size, total)
 │           ├─ arch_prepare_bpf_trampoline(im, im->image, im->image + size, links, &orig_fp, fmodel, flags)   (x86: arch/x86/net/bpf_jit_comp.c:3812)
 │           └─ trampoline_ops.modify_fentry(tr, orig_flags, im, ...)   :502 → direct_ops_add/mod/del(:257-281,ftrace 直接调用注册)+ bpf_arch_text_poke()(把目标函数入口的 ftrace 位置点改成"跳到 im->image")
 └─ bpf_link_settle()
```

跳板镜像的职责(具体指令由架构实现,详见 [arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md) §5):

```text
目标函数入口 ──(ftrace 入口 patch,5 字节)──▶ trampoline image
                                              保存 callee-saved 寄存器、建栈
                                              if BPF_TRAMP_F_IP_ARG: 把 ip 作为额外参数
                                              依次调用 fentry 程序(ctx = 原函数参数副本,可读可改)
                                              if call_orig: call 原函数(跳过开头 patch 字节),保存返回值
                                              依次调用 fexit 程序(可读到参数与返回值;可改返回值)
                                              恢复寄存器,ret
```

镜像的换代与释放:`percpu_ref pcref` + `__bpf_tramp_enter()`/`__bpf_tramp_exit()`(`:1496`/`:1501`)保证运行中的旧镜像不被回收;`bpf_trampoline_put()`(`:1294`)在无程序引用时注销 ftrace ops、释放所有镜像。`bpf_jit_supports_*` 系列决定架构能力(fsession、exceptions、private stack 等),`CONFIG_BPF_JIT` 未开启时 trampoline 直接 `-ENOTSUPP`。

### 3.3 kprobe / uprobe:perf 模型与 link 模型

| 挂载方式 | 入口 | 运行时路径 |
| -------- | ---- | ---------- |
| 传统 perf:先 `perf_event_open(PERF_TYPE_TRACEPOINT/PMU kprobe)` 再 ioctl `PERF_SET_BPF_PROG` | `perf_event_set_bpf_prog()`(`kernel/events/core.c:11951`) | kprobe 命中 → `kprobe_dispatcher()`(`kernel/trace/trace_kprobe.c:1834`)→ `kprobe_perf_func()` → `trace_call_bpf(call, regs)`(`kernel/trace/bpf_trace.c:113`)→ `bpf_prog_run_array(call->prog_array, regs, bpf_prog_run)`,ctx 是 `struct pt_regs *` |
| link:`BPF_LINK_CREATE` + `PERF_EVENT` | `bpf_perf_link_attach()`(`kernel/bpf/syscall.c:4305`):`perf_event_get()` + `perf_event_set_bpf_prog(event, prog, cookie)` + 两阶段 link | 同上;`BPF_LINK_TYPE_PERF_EVENT` |
| **kprobe multi**:`link_create.kprobe_multi{addrs 或 syms, cookies, cnt}` | `bpf_kprobe_multi_link_attach()`(`kernel/trace/bpf_trace.c:2810`) | 基于 **fprobe**:`register_fprobe_ips(&link->fp, addrs, cnt)`;命中 → `kprobe_multi_link_handler()`(`:2665`)→ `kprobe_multi_link_prog_run()`:用地址/cookie 二分查找设置 `bpf_run_ctx`,`bpf_prog_run(link->link.prog, regs)`;一次 attach 挂上千个探针,比逐个 kprobe 便宜得多;`BPF_F_KPROBE_MULTI_RETURN` 只挂返回 |
| uprobe multi | `bpf_uprobe_multi_link_attach()`(`:3281`) | 逐个 `uprobe_register()`(同一文件的多个 offset)注册 `uprobe_consumer`,`handler`/`ret_handler` 分别是 `uprobe_multi_link_handler()`/`uprobe_multi_link_ret_handler()`;`uprobe_dispatcher()`(`kernel/trace/trace_uprobe.c:1551`)→ `bpf_prog_run_array_uprobe(array, regs, bpf_prog_run)`(`:1430`) |
| session(`BPF_TRACE_KPROBE_SESSION`) | kprobe multi 的入口/出口配对 | 入口程序返回 0 则跳过本次调用,否则在返回时运行 |

上下文:`KPROBE` 程序的 ctx 是 `struct pt_regs`,`bpf_probe_read_kernel()`(`kernel/trace/bpf_trace.c:267`)读任意内核地址;`bpf_get_func_ip_kprobe()`(`:1090`)返回被探测函数的地址(已减去 fentry 偏移);`bpf_override_return()`(`:188`)需 `BPF_F_KPROBE_OVERRIDE` 且目标在 error-injection 列表;`bpf_get_attach_cookie()`(`:1128-1191`)按 attach 类型分别从 `bpf_run_ctx` 读 cookie。

### 3.4 tracepoint 与 raw tracepoint

- **`TRACEPOINT`** 程序:ctx 是 `u64 args[]`(静态 tracepoint 的参数数组),verifier 用 `traceevent` 的格式描述(`bpf_trace.c` 中的 `tp_prog_func_proto()`、`:1484`)按偏移直接读取;运行时由 `trace_call_bpf()`(`:113`)调用,它先看 `call->prog_array` 静态分支,`bpf_prog_array_valid()` 时 `migrate_disable()` + `rcu_read_lock()` 后 `bpf_prog_run_array()`;syscall tracepoint 走 `trace_call_bpf_faultable()`(`:175`)→ `bpf_prog_run_array_sleepable()`,允许 `bpf_copy_from_user()` 等可睡眠 helper。
- **`RAW_TRACEPOINT`**:`bpf_get_raw_tracepoint(name)`(`:2096`)按名找 `struct bpf_raw_event_map`;旧接口 `BPF_RAW_TRACEPOINT_OPEN`(`kernel/bpf/syscall.c:4435`)和新接口 `bpf_raw_tp_link_attach()`(`:4357`)都调用 `bpf_probe_register()`(`:2200`)把 link 挂到 `btp->progs` 链表;宏 `DECLARE_TRACE` 生成的 `__bpf_trace_<name>()` 经 `bpf_trace_run1..12()`(`include/linux/trace_events.h:926-950`)→ `__bpf_trace_run()`(`:2118`):`rcu_read_lock_tasks_trace()`(可睡眠程序)或 `rcu_read_lock_dont_migrate()`,然后 `bpf_prog_run(prog, args)`,ctx 是 `struct bpf_raw_tracepoint_args{u64 args[0..5]}`。`RAW_TRACEPOINT_WRITABLE` 的 ctx 多一个可写指针,允许程序修改前 `writable_size` 字节的参数缓冲区(仅供内核内部使用者,例如给 `bpf_override_*` 类场景传参)。

### 3.5 perf event 程序

`BPF_PROG_TYPE_PERF_EVENT`:挂在采样事件上,每次 overflow 作为 NMI 回调运行,`bpf_overflow_handler()`(`kernel/events/core.c:10806`)→ `bpf_prog_run(prog, &ctx)`,ctx 是 `struct bpf_perf_event_data`(含 `regs`、`sample_period`、`addr`)。verifier 限制它只能用"安全 helper"(`bpf_perf_event_prog_func_proto`),并要求栈访问格外小心(`check_buffer_access`)。`BPF_MAP_TYPE_STACK_TRACE` + `bpf_get_stackid()`(`kernel/bpf/stackmap.c:627`)是它的经典搭档。

## 4. 关键代码走读

### 4.1 `__bpf_trace_run()`:raw tracepoint 的执行原语

`kernel/trace/bpf_trace.c:2118`

```c
void __bpf_trace_run(struct bpf_raw_tp_link *link, u64 *args)
{
	struct bpf_trace_run_ctx run_ctx;
	struct bpf_run_ctx *old_run_ctx;
	struct bpf_prog *prog = link->link.prog;
	bool sleepable = bpf_prog_runs_sleepable(prog);

	if (sleepable) {
		scp = rcu_read_lock_tasks_trace();
		migrate_disable();
	} else {
		rcu_read_lock_dont_migrate();
	}
	run_ctx.bpf_cookie = link->cookie;
	old_run_ctx = bpf_set_run_ctx(&run_ctx.run_ctx);
	(void)bpf_prog_run(prog, args);          /* 忽略返回值 */
	bpf_reset_run_ctx(old_run_ctx);
	/* 解锁 */
}
```

`bpf_set_run_ctx()` 把"当前运行的程序及其 cookie"存进 per-task 变量,helper `bpf_get_attach_cookie()` 据此返回;可睡眠程序(`prog->sleepable || prog->aux->sleepable_async_cb`)改用 `rcu_read_lock_tasks_trace()` 以便 `bpf_copy_from_user()` 等在 RCU 任务追踪下睡眠。

### 4.2 `bpf_trampoline_update()`:flags 如何决定跳板形态

`kernel/bpf/trampoline.c:719`。先清掉旧 flags 只保留 `SHARE_IPMODIFY | TAIL_CALL_CTX`,再按链表内容设置:有 fexit 程序或 `extension_prog` → `CALL_ORIG | SKIP_FRAME`(先调用原函数,fexit 再读返回值);仅有 fentry 且 freplace 不跳过 → `RESTORE_REGS`;`BPF_TRACE_FSESSION` 的 fsession 程序 → `IP_ARG`(把 ip 传入);`BPF_TRAMP_F_RET_FENTRY_RET` 让 fentry 的返回值成为最终返回值(fsession 的"跳过调用")。`SHARE_IPMODIFY` 处理多个 trampoline(如 kprobe 与 fentry)同时 patch 同一入口的情况,通过 `direct_ops_mod()` 协调。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_BPF_EVENTS` | 编译 `kernel/trace/bpf_trace.c`,启用 kprobe/tracepoint/perf 程序类型 |
| `CONFIG_KPROBES` / `CONFIG_UPROBES` / `CONFIG_FPROBE` | 各类探针后端;kprobe multi 依赖 fprobe |
| `CONFIG_DYNAMIC_FTRACE` / `CONFIG_FUNCTION_TRACER` | trampoline 需 ftrace 直接调用接口(`direct_ops_*`) |
| `CONFIG_BPF_JIT` | trampoline 必需(`arch_prepare_bpf_trampoline`) |
| `CONFIG_PERF_EVENTS` | perf 模型 |
| `CONFIG_BPF_KPROBE_OVERRIDE` | `bpf_override_return()` |
| `CONFIG_FUNCTION_ERROR_INJECTION` | `bpf_override_return()` 的目标必须在 error-injection 列表 |
| `CONFIG_DEBUG_INFO_BTF` | `attach_btf_id` 解析、fentry 参数模型 |
| `CONFIG_CGROUP_BPF` | `bpf_trampoline_link_cgroup_shim()`(可睡眠 cgroup 程序的跳板) |
| `CONFIG_BPF_LSM` | `BPF_LSM_MAC` 程序,见 [08](./08-ebpf-cgroup-lsm.md) |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):`check_attach_btf_id()`、`btf_ctx_access()`、`bpf_tracing_btf_ctx_access()`(`kernel/trace/bpf_trace.c:1827`,fentry/fexit/LSM 的 ctx 按 BTF 参数访问)。
- **运行时**([05](./05-ebpf-runtime.md)):trampoline 镜像与 JIT 镜像共用 `bpf_prog_pack`、kallsyms(`bpf_image_ksym_add()`)、`bpf_arch_text_poke()`。
- **map**([04](./04-ebpf-maps.md)):`bpf_perf_event_output()`(`kernel/trace/bpf_trace.c:1639` 的 raw_tp 变体)依赖 `PERF_EVENT_ARRAY`;`STACK_TRACE` map;`bpf_task_storage_get()`。
- **LSM / struct_ops**([08](./08-ebpf-cgroup-lsm.md)、[10](./10-ebpf-struct-ops.md)):复用 trampoline。
- **迭代器**([09](./09-ebpf-bpffs-iter.md)):`BPF_TRACE_ITER` 走 `bpf_iter_link_attach()`,不是 trampoline。
- **kprobe / ftrace 子系统**:trampoline 直接使用 ftrace 的 direct call 与 `bpf_arch_text_poke()`;fprobe 为 kprobe multi 提供批量注册。
- **perf**:`perf_event_bpf_event()`(`kernel/events/core.c:10500`)在程序加载/卸载时发 `PERF_RECORD_BPF_EVENT`。

## 7. 参考资料

- `Documentation/trace/kprobetrace.rst`、`Documentation/trace/uprobetracer.rst`、`Documentation/trace/fprobetrace.rst`:各探针后端;`Documentation/bpf/helpers.rst`:tracing helper 说明。
- `Documentation/bpf/btf.rst`:BTF 与 fentry 的关系。
- `tools/testing/selftests/bpf/prog_tests/kprobe_multi_test.c`、`fentry_fexit.c`、`trampoline_count.c` 等。
