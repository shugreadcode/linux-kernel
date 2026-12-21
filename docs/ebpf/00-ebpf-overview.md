# 00 eBPF 整体架构

> **对应源码**:`kernel/bpf/`(`core.c`、`syscall.c`、`verifier.c`、`trampoline.c`、`token.c`)、`include/linux/bpf.h`、`include/linux/filter.h`、`include/linux/bpf_types.h`、`include/uapi/linux/bpf.h`、`kernel/bpf/Kconfig`
> **内核版本**:v7.3.9

## 1. 概述

eBPF(extended Berkeley Packet Filter)是内核内的一台**沙箱虚拟机**:用户态把字节码交给内核,内核用 verifier 静态证明"这段程序不会破坏内核",再交给解释器或 JIT 去执行。程序只能通过 helper / kfunc 调用内核功能,通过 map 交换数据,通过 link 挂到内核的各种钩子点上。

它在源码树中的位置有点特殊:**核心基础设施集中在 `kernel/bpf/`**,但钩子遍布 tracing(`kernel/trace/bpf_trace.c`)、网络(`net/core/filter.c`)、cgroup(`kernel/bpf/cgroup.c`)、LSM(`kernel/bpf/bpf_lsm.c`、`security/bpf/hooks.c`)等子系统。所有用户态入口汇聚到一个系统调用:

```text
kernel/bpf/syscall.c:6553(SYSCALL_DEFINE5(bpf))
  └─ kernel/bpf/syscall.c:6373(__sys_bpf)
       ├─ BPF_PROG_LOAD   → bpf_prog_load()  → verifier → interpreter/JIT → fd
       ├─ BPF_MAP_CREATE  → map_create()     → struct bpf_map → fd
       ├─ BPF_LINK_CREATE → link_create()    → 挂到具体钩子
       ├─ BPF_BTF_LOAD    → bpf_btf_load()   → 类型信息 → fd
       ├─ BPF_TOKEN_CREATE→ bpf_token_create() → 委托凭证 → fd
       └─ ... (其余命令见 03-ebpf-syscall.md)
```

本篇是 eBPF 子系统的总览:给出组件地图、五类核心对象、程序类型的分布、加载到运行的主链路,以及本目录各子模块文档的索引。细节全部留给后续各篇。

## 2. 关键数据结构

eBPF 的用户可见对象都是**匿名 inode 的文件描述符**(`anon_inode_getfd()`),每个对象在内核里对应一个核心结构体:

| 对象 | 核心结构体 | 定义位置 | 用户态入口 | 生命周期要点 | 详见 |
| ---- | ---------- | -------- | ---------- | ------------ | ---- |
| 程序 | `struct bpf_prog` + `struct bpf_prog_aux` | `include/linux/bpf.h`(`bpf_prog` 约 1942 行,`bpf_prog_aux` 约 1795 行) | `BPF_PROG_LOAD` | `aux->refcnt` 引用计数;verifier 通过后 `bpf_prog_select_runtime()` 选定执行引擎;释放经 `bpf_prog_put()` | [01](./01-ebpf-instruction-set.md)、[05](./05-ebpf-runtime.md) |
| map | `struct bpf_map` | `include/linux/bpf.h:303` | `BPF_MAP_CREATE` | `refcnt`/`usercnt`/`writecnt` 三个计数;`ops` 表(`struct bpf_map_ops`,`:85`)决定行为 | [04](./04-ebpf-maps.md) |
| link | `struct bpf_link` | `include/linux/bpf.h:1980` 附近 | `BPF_LINK_CREATE` | 把"程序 ↔ 钩子"的绑定做成对象,关 fd 即自动解绑;`struct bpf_link_ops`(`:2005`)定义 `release`/`dealloc`/`detach`/`update_prog` 等回调 | [03](./03-ebpf-syscall.md) |
| BTF | `struct btf` | `include/linux/btf.h` | `BPF_BTF_LOAD` | 类型信息;vmlinux 自带的 BTF 在 `btf_vmlinux`(`kernel/bpf/btf.c`),经 `/sys/kernel/btf/vmlinux` 导出 | [02](./02-ebpf-verifier.md) |
| token | `struct bpf_token` | `include/linux/bpf.h` | `BPF_TOKEN_CREATE` | 容器场景下把 bpffs 的委托权限变成可传递的凭证 | [09](./09-ebpf-bpffs-iter.md) |

`struct bpf_prog` 中最需要记住的字段(完整列表见 01 篇):

- `type` / `expected_attach_type`:决定 verifier 用哪套规则、程序能挂到哪里;
- `insnsi` / `len`:verifier 改写后的指令数组;
- `bpf_func`:**真正的执行入口**,指向解释器 `__bpf_prog_run##stack_size` 或 JIT 产物;
- `jited`、`gpl_compatible`、`sleepable`、`aux`:分别对应执行方式、许可证、是否可睡眠、以及一大坨辅助信息(`used_maps`、`stack_depth`、`func[]` 子程序数组、`poke_tab`、`stats` 等)。

## 3. 核心流程

### 3.1 从用户态到运行:完整链路

```mermaid
flowchart LR
    U["用户态<br/>clang -target bpf<br/>libbpf / bpftool"] -- "bpf(BPF_PROG_LOAD)" --> SL["bpf_prog_load()<br/>kernel/bpf/syscall.c"]
    SL -- "copy_from_user(insns)" --> V["bpf_check()<br/>kernel/bpf/verifier.c:21486"]
    V -- "重写指令 / 校验安全" --> R["__bpf_prog_select_runtime()<br/>kernel/bpf/core.c:2694"]
    R -- "interpreters[] 或 bpf_int_jit_compile()" --> FD["anon inode fd<br/>bpf_prog_new_fd()"]
    FD -- "bpf(BPF_LINK_CREATE)" --> L["link_create()<br/>按 prog type 分发"]
    L --> H["钩子点<br/>(kprobe / tc / cgroup / LSM ...)"]
    H -- "bpf_prog_run(prog, ctx)" --> RUN["__bpf_prog_run()<br/>include/linux/filter.h:756"]
    RUN -- "dfunc(ctx, insnsi, bpf_func)" --> P["程序体"]
    P -- "helper / kfunc" --> K["内核函数"]
    P -- "map lookup/update" --> M["struct bpf_map"]
```

`bpf_prog_load()`(`kernel/bpf/syscall.c:2940`)的骨架:

1. 校验 `prog_flags`,处理 `BPF_F_TOKEN_FD`;
2. 权限:`bpf_capable()`(CAP_BPF)、`sysctl_unprivileged_bpf_disabled`、按类型要求的 `CAP_NET_ADMIN`(`is_net_admin_prog_type()`,`:2866`)/`CAP_PERFMON`(`is_perfmon_prog_type()`,`:2897`);
3. 解析挂载目标 `attach_btf_id` / `attach_prog_fd`,`bpf_prog_load_check_attach()`(`:2751`);
4. `bpf_prog_alloc()` 分配并拷入指令,记录 license;
5. `find_prog_type()`(`:2361`)绑定 `bpf_verifier_ops` / `bpf_prog_ops`;
6. **`bpf_check()`**——verifier,失败即返回;
7. `bpf_prog_kallsyms_add()`、`bpf_prog_alloc_id()`(`:2410`)、`perf_event_bpf_event()` 通知、`bpf_audit_prog()`;
8. `bpf_prog_new_fd()`(`:2624`)返回 fd。

verifier 内部最后一步调用 `__bpf_prog_select_runtime()`:优先选解释器,需要时编译 JIT,然后 `bpf_prog_lock_ro()` 把指令页设为只读、`bpf_check_tail_call()` 检查 tail call 兼容性。

### 3.2 程序类型如何接入内核

eBPF 有三十余种程序类型,`include/linux/bpf_types.h` 用 `BPF_PROG_TYPE(id, name, prog_ctx_type, kern_ctx_type)` 宏一行登记一种,verifier.c 顶部的 `bpf_verifier_ops[]` 表(`kernel/bpf/verifier.c:40`)就是用它展开的:每种类型对应一对 `<name>_verifier_ops`(加载期规则:ctx 可访问性、helper 白名单、ctx 字段转换)和 `<name>_prog_ops`(运行期回调,如 test run、`bpf_prog_run` 的准备)。

| 类型组 | 程序类型 | verifier/prog ops 定义位置 | 上下文 | 详见 |
| ------ | -------- | -------------------------- | ------ | ---- |
| 网络 | `SOCKET_FILTER`、`SCHED_CLS`/`SCHED_ACT`、`XDP`、`SK_SKB`、`SK_MSG`、`SK_REUSEPORT`、`SK_LOOKUP`、`FLOW_DISSECTOR`、`LWT_*` | `net/core/filter.c:11619-12304` | `__sk_buff` / `xdp_md` / `sk_msg` / `bpf_sk_lookup` | [07](./07-ebpf-network.md)、[net/14](../net/14-net-xdp.md) |
| cgroup | `CGROUP_SKB`、`CGROUP_SOCK`、`CGROUP_SOCK_ADDR`、`SOCK_OPS` | `net/core/filter.c:11655-11729`(`cg_skb`、`cg_sock`、`cg_sock_addr`、`sock_ops`) | `__sk_buff` / `bpf_sock` / `bpf_sock_addr` / `bpf_sock_ops` | [08](./08-ebpf-cgroup-lsm.md) |
| cgroup | `CGROUP_DEVICE`、`CGROUP_SYSCTL`、`CGROUP_SOCKOPT` | `kernel/bpf/cgroup.c:1962-2811` | `bpf_cgroup_dev_ctx` / `bpf_sysctl` / `bpf_sockopt` | [08](./08-ebpf-cgroup-lsm.md) |
| tracing | `KPROBE`、`TRACEPOINT`、`PERF_EVENT`、`RAW_TRACEPOINT(_WRITABLE)`、`TRACING` | `kernel/trace/bpf_trace.c:1409-1958` | `pt_regs`(`bpf_user_pt_regs_t`)/ `u64` / `bpf_perf_event_data` / `bpf_raw_tracepoint_args` / 被 traced 函数的参数(`void *`) | [06](./06-ebpf-tracing.md) |
| tracing | `EXT`(freplace) | `kernel/bpf/trampoline.c:18`(`bpf_extension_verifier_ops`) | 被替换函数的参数(`void *`) | [06](./06-ebpf-tracing.md) |
| 安全 | `LSM` | `kernel/bpf/bpf_lsm.c:416` | LSM 钩子参数(`void *`,按 BTF 解释) | [08](./08-ebpf-cgroup-lsm.md) |
| 可扩展结构 | `STRUCT_OPS` | `kernel/bpf/bpf_struct_ops.c:69`(`bpf_struct_ops_verifier_ops`) | 成员函数的参数 | [10](./10-ebpf-struct-ops.md) |
| 其他 | `NETFILTER`、`SYSCALL`、`LIRC_MODE2` | `net/netfilter/nf_bpf_link.c:329`、`kernel/bpf/syscall.c:6719`(`bpf_syscall_verifier_ops`)、`drivers/media/rc/bpf-lirc.c:130` | `bpf_nf_ctx` / `void *`(程序自定义)/ `u32` | [07](./07-ebpf-network.md)、[03](./03-ebpf-syscall.md) |

### 3.3 运行时:一个统一的调用约定

不管程序挂在哪里,执行入口都是同一组内联函数(`include/linux/filter.h`):

```c
/* include/linux/filter.h:756 */
static __always_inline u32 __bpf_prog_run(const struct bpf_prog *prog,
					  const void *ctx, bpf_dispatcher_fn dfunc)
{
	cant_migrate();                     /* 调用方必须已禁用迁移 */
	if (static_branch_unlikely(&bpf_stats_enabled_key)) {
		/* BPF_ENABLE_STATS 打开时统计 cnt / nsecs 到 per-CPU prog->stats */
		ret = dfunc(ctx, prog->insnsi, prog->bpf_func);
	} else {
		ret = dfunc(ctx, prog->insnsi, prog->bpf_func);
	}
	return ret;
}
/* :784 */
static __always_inline u32 bpf_prog_run(const struct bpf_prog *prog, const void *ctx)
{
	return __bpf_prog_run(prog, ctx, bpf_dispatcher_nop_func);
}
```

`dfunc` 默认是 `bpf_dispatcher_nop_func`,直接以 `(ctx, insnsi)` 调用 `prog->bpf_func`;XDP 等场景用 `BPF_DISPATCHER_FUNC(xdp)` 换成 dispatcher,让 JIT 代码可以**直接跳到下一个 JIT 程序**而不经过 C 代码。调用方负责 RCU 与迁移保护:`bpf_prog_run_pin_on_cpu()`(`:797`)做 `migrate_disable()`,`bpf_prog_run_save_cb()`(`:1074`)额外保存/清零 `skb->cb[]`。多程序链(cgroup、kprobe-multi 等)用 `bpf_prog_run_array()`(`include/linux/bpf.h:2653`)遍历 `struct bpf_prog_array`。

### 3.4 目录地图:`kernel/bpf/` 文件职责

| 分组 | 文件 | 职责 | 详见 |
| ---- | ---- | ---- | ---- |
| 核心与系统调用 | `core.c`、`syscall.c`、`token.c`、`offload.c`、`dispatcher.c`、`stream.c` | 解释器、JIT 框架、`bpf()` 命令、对象 fd、token、网卡 offload、dispatcher、`bpf_stream_*` 输出流 | 03 / 05 / 09 |
| verifier | `verifier.c`、`cfg.c`、`states.c`、`backtrack.c`、`const_fold.c`、`liveness.c`、`fixups.c`、`log.c`、`diagnostics.c`、`check_btf.c`、`range_tree.c`、`cnum.c`、`tnum.c` | 模拟执行主循环;CFG/SCC;状态等价与修剪;精度回溯;常量折叠;栈活跃性;指令修复;日志与诊断;BTF 校验;区间树;循环数 | 02 |
| BTF | `btf.c`、`btf_iter.c`、`btf_relocate.c`、`sysfs_btf.c` | BTF 解析/校验/查询、CO-RE 重定位、`/sys/kernel/btf/vmlinux` | 02 |
| map | `hashtab.c`、`arraymap.c`、`ringbuf.c`、`lpm_trie.c`、`bloom_filter.c`、`queue_stack_maps.c`、`stackmap.c`、`percpu_freelist.c`、`bpf_lru_list.c`、`map_in_map.c`、`arena.c`、`bpf_insn_array.c`、`memalloc.c` | 各类 map 实现;map 套 map;arena;指令数组;`bpf_mem_alloc` 分配器 | 04 |
| 本地存储 | `bpf_local_storage.c`、`local_storage.c`、`bpf_task_storage.c`、`bpf_cgrp_storage.c`、`bpf_inode_storage.c` | 挂在 task/cgroup/inode 上的键值存储(`sk_storage` 在 `net/core/bpf_sk_storage.c`) | 04 |
| trampoline / 挂钩 | `trampoline.c`、`bpf_lsm.c`、`bpf_lsm_proto.c`、`cgroup.c`、`tcx.c`、`mprog.c`、`net_namespace.c` | fentry/fexit/LSM 跳板;LSM;多程序链(`bpf_mprog`);netns 钩子 | 06 / 08 / 07 |
| 迭代器 | `bpf_iter.c`、`task_iter.c`、`cgroup_iter.c`、`map_iter.c`、`prog_iter.c`、`link_iter.c`、`btf_iter.c`、`kmem_cache_iter.c`、`dmabuf_iter.c` | `bpf_iter_<target>` 框架与各 target | 09 |
| struct_ops | `bpf_struct_ops.c` | 用 BPF 实现内核结构体的函数表 | 10 |
| 其他 | `helpers.c`、`crypto.c`、`cpumask.c`、`rqspinlock.c`、`bpf_inode_storage.c`、`preload/` | 通用 helper / kfunc;BPF 自旋锁的稳健实现;预加载 light skeleton | 02 / 04 |

## 4. 关键代码走读

### 4.1 `__bpf_prog_select_runtime()`:解释器还是 JIT

`kernel/bpf/core.c:2694`

```c
bool jit_needed = fp->jit_required;          /* verifier 已决定必须 JIT(如 tail call 直接跳转) */
if (fp->bpf_func)                             /* 已由 JIT 子程序处理过 */
	goto finalize;
if (!bpf_prog_select_interpreter(fp))         /* 解释器可用则先选它 :2637 */
	jit_needed = true;                        /* CONFIG_BPF_JIT_ALWAYS_ON 时必须 JIT */
if (!bpf_prog_is_offloaded(fp->aux)) {
	jit_prog = bpf_prog_jit_compile(env, fp); /* :2660 → bpf_int_jit_compile(),可选常量盲化 */
	fp = jit_prog;
	if (!fp->jited && jit_needed) { *err = -ENOTSUPP; return fp; }
} else {
	*err = bpf_prog_offload_compile(fp);      /* 交给网卡驱动 :437 */
}
finalize:
*err = bpf_prog_lock_ro(fp);                  /* 指令页只读 */
*err = bpf_check_tail_call(fp);               /* tail call 混用检查 */
```

`bpf_prog_select_interpreter()`(`:2637`)按 verifier 算出的 `stack_depth`(向上取整到 32 字节,最大 512)从 `interpreters[]`(`:2467`,16 个按栈大小特化的 `__bpf_prog_run{32..512}`)挑一个,这样解释器的 BPF 栈就是 C 栈上的一个定长数组,不依赖 alloca。

### 4.2 `link_create()`:按程序类型分发挂载

`kernel/bpf/syscall.c:5860`。这是"挂载"的统一入口,内部按 `prog->type` 分发到各子系统的 `*_link_attach()`:

| `prog->type` | 分发目标 | 详见 |
| ------------ | -------- | ---- |
| `CGROUP_*` | `cgroup_bpf_link_attach()`(`kernel/bpf/cgroup.c:1564`) | 08 |
| `TRACING` / `EXT` / `LSM` | `bpf_tracing_prog_attach()`(`:3660`,fentry/fexit/freplace/LSM)或 `bpf_iter_link_attach()`(迭代器)或 `bpf_raw_tp_link_attach()`(`:4357`) | 06 / 09 |
| `KPROBE` / `PERF_EVENT` / `TRACEPOINT` | `bpf_perf_link_attach()`(`:4305`)、`bpf_kprobe_multi_link_attach()`(`kernel/trace/bpf_trace.c:2810`)、`bpf_uprobe_multi_link_attach()`(`:3281`) | 06 |
| `XDP` | `bpf_xdp_link_attach()`(`net/core/dev.c:10859`) | [net/14](../net/14-net-xdp.md) |
| `SCHED_CLS` | `tcx_link_attach()`(`kernel/bpf/tcx.c:310`)或 `netkit_link_attach()`(`drivers/net/netkit.c:1000`) | 07 |
| `SK_MSG` / `SK_SKB` | sockmap link(`BPF_LINK_TYPE_SOCKMAP`,`net/core/sock_map.c`) | 07 |
| `FLOW_DISSECTOR` / `SK_LOOKUP` | `netns_bpf_link_create()`(`kernel/bpf/net_namespace.c:471`) | 07 |
| `NETFILTER` | `bpf_nf_link_attach()`(`net/netfilter/nf_bpf_link.c:210`) | 07 |
| `STRUCT_OPS` | `bpf_struct_ops_link_create()`(`kernel/bpf/bpf_struct_ops.c:1444`) | 10 |

## 5. 配置与开关

| Kconfig / sysctl | 位置 | 影响 |
| ---------------- | ---- | ---- |
| `CONFIG_BPF` | `kernel/bpf/Kconfig:4` | 基础(BTF 解释等),被 `BPF_SYSCALL` 选中 |
| `CONFIG_BPF_SYSCALL` | `kernel/bpf/Kconfig:27` | 启用 `bpf()` 系统调用;绝大多数 map/程序类型依赖它 |
| `CONFIG_BPF_JIT` | `kernel/bpf/Kconfig:42` | 启用 JIT(`HAVE_EBPF_JIT` 架构);trampoline(fentry/fexit/LSM/struct_ops)依赖它 |
| `CONFIG_BPF_JIT_ALWAYS_ON` | `kernel/bpf/Kconfig:58` | 永久启用 JIT 并**删除解释器**(`bpf_jit_enable` 固定为 1) |
| `CONFIG_BPF_JIT_DEFAULT_ON` | `kernel/bpf/Kconfig:69` | 默认开启 JIT(`net.core.bpf_jit_enable=1`),仍可回退解释器 |
| `CONFIG_BPF_UNPRIV_DEFAULT_OFF` | `kernel/bpf/Kconfig:73` | `kernel.unprivileged_bpf_disabled` 默认 2(可由管理员改回 0) |
| `CONFIG_BPF_LSM` | `kernel/bpf/Kconfig:92` | 启用 `BPF_PROG_TYPE_LSM` 与 `bpf_lsm_*` 钩子;需 `CONFIG_SECURITY` |
| `CONFIG_DEBUG_INFO_BTF` | `lib/Kconfig.debug:398` | 生成 vmlinux BTF;kfunc / `PTR_TO_BTF_ID` / fentry 均需 |
| `CONFIG_BPF_EVENTS` | `kernel/trace/Kconfig:865` | kprobe/tracepoint/perf 程序类型 |
| `CONFIG_CGROUP_BPF` | `init/Kconfig:1369` | cgroup 钩子 |
| `CONFIG_NET_CLS_BPF` / `NET_ACT_BPF` / `NETKIT` / `BPF_STREAM_PARSER` / `NETFILTER_BPF_LINK` | `net/sched/Kconfig`、`drivers/net/Kconfig:463`、`net/Kconfig:360`、`net/netfilter/Kconfig` | 各网络钩子 |
| `kernel.unprivileged_bpf_disabled` | `sysctl` | 0 允许非特权;1 禁止且不可逆;2 禁止但可回到 0 |
| `net.core.bpf_jit_enable` / `bpf_jit_harden` / `bpf_jit_kallsyms` / `bpf_jit_limit` | `sysctl`(`kernel/bpf/core.c:556-558` 定义变量) | JIT 开关(0/1/2)、常量盲化、kallsyms 可见性、JIT 内存上限 |

## 6. 与其他模块的交互

- **系统调用与对象模型**:每个对象都是 fd,复用 VFS 的 anon inode(`anon_inode_getfd()`)、`fdget()`、`fops->release`;bpffs 的 pin/get 走标准路径名查找 —— [03](./03-ebpf-syscall.md)、[09](./09-ebpf-bpffs-iter.md)。
- **tracing**:kprobe/uprobe/fprobe、tracepoint、perf_event 都把 BPF 当作"可编程的消费者" —— [06](./06-ebpf-tracing.md)。
- **网络**:tc、XDP、sockmap、netfilter、flow dissector 用 BPF 做可编程数据面 —— [07](./07-ebpf-network.md)、[net/12](../net/12-net-sched.md)、[net/13](../net/13-net-netfilter.md)、[net/14](../net/14-net-xdp.md)。
- **cgroup / LSM**:策略执行点 —— [08](./08-ebpf-cgroup-lsm.md)。
- **内存管理**:map 与 JIT 页的分配分别走 `bpf_map_area_alloc()`(kmalloc/vmalloc + memcg 计费)与 `bpf_prog_pack_alloc()`(execmem 大页打包)—— [memory/42-mm-vmalloc.md](../memory/42-mm-vmalloc.md)。
- **并发**:程序释放走 RCU + workqueue 延迟;`bpf_spin_lock` 基于 `kernel/bpf/rqspinlock.c` 的稳健 qspinlock —— [sync/19-lock.md](../sync/19-lock.md)。

## 7. 参考资料

- `Documentation/bpf/index.rst`:官方文档入口;`programs.rst`、`maps.rst`、`verifier.rst`、`btf.rst`、`kfuncs.rst`、`helpers.rst`、`bpf_design_QA.rst`。
- `Documentation/userspace-api/netlink/`之外的 eBPF uapi 说明在 `include/uapi/linux/bpf.h` 的注释中(每个 `bpf_cmd`、`bpf_func_id`、`bpf_map_type` 都有大段说明)。
- 本目录子模块文档:
  - [01-ebpf-instruction-set.md](./01-ebpf-instruction-set.md) 指令集与程序表示
  - [02-ebpf-verifier.md](./02-ebpf-verifier.md) 验证器
  - [03-ebpf-syscall.md](./03-ebpf-syscall.md) `bpf()` 系统调用与对象生命周期
  - [04-ebpf-maps.md](./04-ebpf-maps.md) map 子系统
  - [05-ebpf-runtime.md](./05-ebpf-runtime.md) 解释器、JIT 框架与 tail call
  - [06-ebpf-tracing.md](./06-ebpf-tracing.md) tracing 与 trampoline
  - [07-ebpf-network.md](./07-ebpf-network.md) 网络钩子(非 XDP)
  - [08-ebpf-cgroup-lsm.md](./08-ebpf-cgroup-lsm.md) cgroup 钩子与 BPF LSM
  - [09-ebpf-bpffs-iter.md](./09-ebpf-bpffs-iter.md) bpffs、token 与迭代器
  - [10-ebpf-struct-ops.md](./10-ebpf-struct-ops.md) struct_ops
  - [arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md) x86-64 JIT
- XDP 与 BPF 网络钩子总览:[net/14-net-xdp.md](../net/14-net-xdp.md)。
