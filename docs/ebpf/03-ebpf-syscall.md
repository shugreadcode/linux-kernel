# 03 `bpf()` 系统调用与对象生命周期

> **对应源码**:`kernel/bpf/syscall.c`、`kernel/bpf/token.c`、`kernel/bpf/core.c`(`bpf_prog_*` 引用计数)、`include/uapi/linux/bpf.h`(`union bpf_attr`、`enum bpf_cmd`)、`include/linux/bpf.h`(`struct bpf_link`、`struct bpf_link_ops`)、`include/linux/capability.h`
> **内核版本**:v7.3.9

## 1. 概述

用户态管理 eBPF 的唯一入口是 `bpf()` 系统调用。它是一个"多路复用"调用:第一个参数 `cmd` 选择命令,第二个参数是一个巨大的 `union bpf_attr`,不同命令复用同一段内存的不同成员。每创建一个对象(map / prog / BTF / link / token)就得到一个**匿名 inode 的 fd**,之后的操作通过 fd 或 id 进行;关 fd 即释放对象(引用计数归零时)。

v7.3.9 的两个新变化值得先知道:系统调用变成了 **`SYSCALL_DEFINE5`**(`kernel/bpf/syscall.c:6553`),多了 `uattr_common`/`size_common` 两个参数,配合 `cmd |= BPF_COMMON_ATTRS`(`include/uapi/linux/bpf.h:997`)携带 `struct bpf_common_attr { log_buf, log_size, log_level, log_true_size }`(`:1513`)——把 verifier/BTF 日志缓冲区从 `bpf_attr` 里抽出来,`BPF_PROG_LOAD`、`BPF_BTF_LOAD`、`BPF_MAP_CREATE` 都能用同一套日志接口;以及新增 `BPF_PROG_STREAM_READ_BY_FD`、`BPF_PROG_ASSOC_STRUCT_OPS` 两条命令。

## 2. 关键数据结构

### 2.1 `union bpf_attr`(节选,`include/uapi/linux/bpf.h:1596+`)

| 成员 | 服务的命令 | 关键字段 |
| ---- | ---------- | -------- |
| `map_create` | `BPF_MAP_CREATE` | `map_type`、`key_size`、`value_size`、`max_entries`、`map_flags`、`map_name[]`、`numa_node`、`btf_fd`/`btf_key_type_id`/`btf_value_type_id`、`map_ifindex`(offload)、`map_token_fd`、`map_extra`、`excl_prog_hash` |
| `map_*` | `MAP_LOOKUP_ELEM`/`UPDATE_ELEM`/`DELETE_ELEM`/`GET_NEXT_KEY`/`LOOKUP_AND_DELETE`/`FREEZE` | `map_fd`、`key`、`value`/`__aligned_u64 value`、`flags` |
| `prog_load` | `BPF_PROG_LOAD` | `prog_type`、`insn_cnt`、`insns`、`license`、`prog_flags`、`prog_name[]`、`expected_attach_type`、`prog_btf_fd`、`func_info`/`line_info`、`attach_btf_id`、`attach_prog_fd`/`attach_btf_obj_fd`、`fd_array`(`BPF_PSEUDO_MAP_IDX`)、`core_relo*`、`prog_ifindex`、`prog_token_fd`、`signature`/`signature_size`/`keyring_id` |
| `obj` / `info` | `BPF_OBJ_PIN`/`OBJ_GET`/`OBJ_GET_INFO_BY_FD` | `pathname`、`bpf_fd`、`info`、`info_len` |
| `link_create` / `link_update` / `link_detach` | `BPF_LINK_*` | `prog_fd`、`target_fd`/`target_ifindex`、`attach_type`、`flags`、`iter_info`、`kprobe_multi{addrs,syms,cookies,cnt}`、`uprobe_multi{path,offsets,ref_ctr_offsets,cookies,cnt}`、`tracing.cookie`、`netfilter{pf,hooknum,priority,flags}`、`tcx{relative_fd,flags}` |
| `token_create` | `BPF_TOKEN_CREATE` | `bpffs_fd`、`flags` |
| `query` | `BPF_PROG_QUERY` | `target_fd`/`target_ifindex`、`attach_type`、`query{prog_cnt,prog_ids,attach_flags,...}` |

每个命令都用 `CHECK_ATTR(XXX)` 宏(`kernel/bpf/syscall.c`)检查"该命令不用的尾部字节必须为 0",这是 uapi 可扩展的基础:新字段追加在联合体末尾,老内核靠尾部零检查兼容新用户态。

### 2.2 link 对象

```c
/* include/linux/bpf.h:1980 附近 */
struct bpf_link {
	atomic64_t refcnt;
	u32 id;
	enum bpf_link_type type;         /* BPF_LINK_TYPE_* (uapi `include/uapi/linux/bpf.h:1171`) */
	const struct bpf_link_ops *ops;
	struct bpf_prog *prog;
	enum bpf_attach_type attach_type;
	/* ... */
	union { struct rcu_head rcu; struct work_struct work; };
	bool sleepable;
};
/* :2005 */
struct bpf_link_ops {
	void (*release)(struct bpf_link *link);      /* 解绑并放掉 prog 引用 */
	void (*dealloc)(struct bpf_link *link);      /* 释放 link 自身内存 */
	int (*detach)(struct bpf_link *link);        /* BPF_LINK_DETACH:解绑但保留 fd */
	int (*update_prog)(struct bpf_link *link, struct bpf_prog *new_prog, struct bpf_prog *old_prog);
	int (*update_map)(struct bpf_link *link, struct bpf_map *new_map, struct bpf_map *old_map);
	void (*show_fdinfo)(const struct bpf_link *link, struct seq_file *seq);
	int (*fill_link_info)(const struct bpf_link *link, struct bpf_link_info *info);
};
```

`BPF_LINK_TYPE_*` 共 16 种(含 7.x 新增的 `TRACING_MULTI`):每种 link 的实现都是"嵌入 `struct bpf_link` + 一份 `bpf_link_ops`",例如 `struct bpf_tramp_link`(`:2040`,tracing/LSM/struct_ops)、`struct bpf_raw_tp_link`(`:2079`)、`struct bpf_cgroup_link`(`include/linux/bpf-cgroup-defs.h`)、`struct bpf_xdp_link`(`net/core/dev.c:10389`)、`struct bpf_netns_link`(`kernel/bpf/net_namespace.c:12`)、`struct bpf_perf_link`(`kernel/bpf/syscall.c:3989`)、`struct bpf_iter_link`(`kernel/bpf/bpf_iter.c:16`)、`struct bpf_struct_ops_link`(`kernel/bpf/bpf_struct_ops.c:58`)。

## 3. 核心流程

### 3.1 `__sys_bpf()`:参数处理与命令分发

`kernel/bpf/syscall.c:6373`

1. `bpf_check_uarg_tail_zero()`(`:91`):用户态结构体比内核认识的长时,多余部分必须全零(前向兼容);
2. `copy_from_bpfptr()` 拷入 `attr`(`bpfptr_t` 同时支持用户指针与内核指针,后者供 `bpf_sys_bpf`/`kern_sys_bpf` 使用);
3. 若 `cmd & BPF_COMMON_ATTRS`,再拷入 `struct bpf_common_attr`;
4. `security_bpf()`(`security/security.c`,LSM 钩子 `include/linux/lsm_hook_defs.h:441`);
5. `switch (cmd)` 分发到各处理函数,未知命令 `-EINVAL`。

命令分组(`enum bpf_cmd`,`include/uapi/linux/bpf.h:956`):

| 组 | 命令 → 处理函数 |
| -- | --------------- |
| map 读写 | `MAP_CREATE` → `map_create()`(`:1637`)、`MAP_LOOKUP/UPDATE/DELETE/GET_NEXT_KEY/LOOKUP_AND_DELETE/FREEZE` → `map_*()`(`:1793-2315`)、`MAP_{LOOKUP,LOOKUP_AND_DELETE,UPDATE,DELETE}_BATCH` → `bpf_map_do_batch()`(`:5814`) |
| 程序 | `PROG_LOAD` → `bpf_prog_load()`(`:2940`)、`PROG_TEST_RUN` → `bpf_prog_test_run()`(`:4842`,转 `prog->ops->test_run`)、`PROG_BIND_MAP` → `bpf_prog_bind_map()`(`:6230`)、`PROG_STREAM_READ_BY_FD` → `prog_stream_read()`(`:6310`)、`PROG_ASSOC_STRUCT_OPS` → `prog_assoc_struct_ops()`(`:6332`) |
| 挂载 | `PROG_ATTACH`/`DETACH` → `bpf_prog_attach()`(`:4639`)/`bpf_prog_detach()`(`:4708`)(旧接口)、`LINK_CREATE` → `link_create()`(`:5860`)、`LINK_UPDATE`(`:5997`)、`LINK_DETACH`(`:6055`)、`RAW_TRACEPOINT_OPEN` → `bpf_raw_tracepoint_open()`(`:4435`)、`ITER_CREATE` → `bpf_iter_create()`、`PROG_QUERY` → `bpf_prog_query()`(`:4778`) |
| 对象命名 | `OBJ_PIN`/`OBJ_GET` → `bpf_obj_pin()`/`bpf_obj_get()`(`:3214`/`:3230`)、`PROG/MAP/BTF/LINK_GET_NEXT_ID` → `bpf_obj_get_next_id()`(`:4872`)、`PROG/MAP/BTF/LINK_GET_FD_BY_ID` → `bpf_*_get_fd_by_id()` |
| 内省 | `OBJ_GET_INFO_BY_FD` → `bpf_obj_get_info_by_fd()`(`:5600`,按 fd 的 `f_op` 分派到 `bpf_prog/map/btf/link/token_get_info_by_fd`)、`TASK_FD_QUERY` → `bpf_task_fd_query()`(`:5729`)、`ENABLE_STATS` → `bpf_enable_stats()`(`:6187`) |
| BTF / token | `BTF_LOAD` → `bpf_btf_load()`(`:5629` → `btf_new_fd()`)、`TOKEN_CREATE` → `token_create()`(`:6296` → `bpf_token_create()`) |

内核态也有两个调用者:`bpf_sys_bpf`(`:6570`,`BPF_PROG_TYPE_SYSCALL` 程序可用的 helper,只放行 8 条命令)和 `kern_sys_bpf()`(`:6596`,light skeleton 在模块加载/启动时加载程序)。

### 3.2 `bpf_prog_load()` 全链路

见 [00](./00-ebpf-overview.md) §3.1 与 [02](./02-ebpf-verifier.md);这里只列系统调用层的职责:

- **权限**:先看 `BPF_F_TOKEN_FD`(`bpf_token_get_from_fd` → `bpf_token_allow_cmd(BPF_PROG_LOAD)` + `bpf_token_allow_prog_type()`),得 `bpf_cap = bpf_token_capable(token, CAP_BPF)`;`sysctl_unprivileged_bpf_disabled && !bpf_cap` 直接 `-EPERM`;`insn_cnt` 上限特权 1M、非特权 `BPF_MAXINSNS`;只有 `SOCKET_FILTER`/`CGROUP_SKB` 允许非特权加载;`is_net_admin_prog_type()`(`:2866`)→ `CAP_NET_ADMIN`,`is_perfmon_prog_type()`(`:2897`)→ `CAP_PERFMON`。
- **挂载目标解析**:`attach_prog_fd`(可能是 prog 或 BTF)、`attach_btf_id`/`attach_btf_obj_fd` → `attach_btf`,`bpf_prog_load_check_attach()`(`:2751`)。
- **拷贝与元数据**:`bpf_prog_alloc(bpf_prog_size(insn_cnt))`,`copy_from_bpfptr(prog->insns)`,license 决定 `gpl_compatible`(非 GPL 程序不能用 `GPL_ONLY` helper),`prog->aux->user = get_current_user()`(memcg/用户计费用),`bpf_prog_dev_bound_init()` 处理 `prog_ifindex` 绑定网卡。
- **签名**(7.3.x):`attr->signature` 非空时 verifier 先 `bpf_prog_calc_tag()`(`kernel/bpf/core.c:309`,对指令做 SHA-256)再 `bpf_prog_verify_signature()`(`kernel/bpf/verifier.c:21362`):签名覆盖指令与"元数据 map"(必须是冻结、独占的 array),通过系统或用户 keyring 验证,结果写入 `prog->aux->sig.verdict`(`BPF_SIG_VERIFIED`,`include/linux/bpf.h:1785`)。
- **暴露**:`bpf_check()` 成功后 `bpf_prog_kallsyms_add()`、`bpf_prog_alloc_id()`(`:2410`)——此后程序可被 `BPF_PROG_GET_FD_BY_ID` 找到——再 `perf_event_bpf_event(PERF_BPF_EVENT_PROG_LOAD)`、`bpf_audit_prog(BPF_AUDIT_LOAD)`、`bpf_prog_new_fd()`(`:2624`)。失败路径按是否已分配 id 分别用 `bpf_prog_put()` / `__bpf_prog_put_noref()`。

### 3.3 引用计数与释放

| 对象 | 增引用 | 减引用 | 释放路径 |
| ---- | ------ | ------ | -------- |
| prog | `bpf_prog_add()`/`bpf_prog_inc()`(`kernel/bpf/syscall.c:2636/2653`)、`bpf_prog_get()`/`bpf_prog_get_type_dev()`(按 fd)、`bpf_prog_inc_not_zero()`(无锁快路径) | `bpf_prog_put()`(`:2523`)→ `__bpf_prog_put()`(`:2509`)→ `__bpf_prog_put_noref()`(`:2476`)→ workqueue `bpf_prog_put_deferred()`(`:2496`)→ `bpf_prog_free_images()`(`kernel/bpf/core.c:3099`)/`bpf_prog_free_deferred()`(`:3121`) | 子程序按 `aux->real_func_cnt` 逐一释放;JIT 镜像在 `synchronize_rcu_tasks()` 之后释放 |
| map | `bpf_map_inc()`(`:1703`)/`bpf_map_inc_with_uref()`(`:1709`)、`bpf_map_get()`(按 fd,带 uref) | `bpf_map_put()`(`:958`)/`bpf_map_put_with_uref()`(`:976`) | `refcnt` 归零 → `bpf_map_free_deferred()`(`:923`)→ `ops->map_free`;`usercnt` 归零才释放 `bpf_map` 本身;`frozen`/`free_after_rcu_gp` 延迟释放 |
| link | `bpf_link_get_from_fd()`(`:3578`)、`bpf_link_prime()` 期间 primer 持有 | `bpf_link_release()`(`:3413`,`fd` 关闭)→ `ops->release` + `ops->dealloc`;`BPF_LINK_UPDATE` 用 `ops->update_prog` 原地换程序 | 释放经 RCU/工作队列(`link->rcu`/`work`) |

### 3.4 link 的两阶段提交:`bpf_link_init` → `bpf_link_prime` → `bpf_link_settle`

link 的创建有个经典难题:要把 `struct bpf_link` 嵌进匿名 inode,就得先有 fd;但 fd 一旦对用户态可见,就可能被并发 `close()`,而此时子系统可能还没完成挂载。解法是三步走(`kernel/bpf/syscall.c:3269-3578`):

```text
bpf_link_init(link, type, ops, prog, attach_type)   /* 填基本字段,取 prog 引用 */
bpf_link_prime(link, &primer)                       /* 建 anon inode + fd,但 fd 尚未 install 到 fd 表
                                                       (primer 记录 file 与 fd,引用计数 +1) */
... 子系统完成挂载(失败则 bpf_link_dealloc()/put primer)...
bpf_link_settle(&primer)                            /* fd_install(),fd 对用户态可见;返回 fd 号 */
```

各 `*_link_attach()` 都遵循这个模式,如 `bpf_perf_link_attach()`(`:4305`)、`bpf_raw_tp_link_attach()`(`:4357`)、`bpf_tracing_prog_attach()`(`:3660`)。`/proc/<pid>/fdinfo/<fd>` 由 `bpf_link_show_fdinfo()`(`:3433`)输出 `link_type`、`link_id`、`prog_id` 及 `ops->show_fdinfo` 的附加字段;`BPF_OBJ_GET_INFO_BY_FD` 由 `bpf_link_get_info_by_fd()`(`:5541`)转 `ops->fill_link_info`。

### 3.5 `link_create()` 分发表

见 [00](./00-ebpf-overview.md) §4.2。旧接口 `BPF_PROG_ATTACH` 仍在:它直接以 `target_fd` + `attach_type` 调各子系统(`cgroup_bpf_prog_attach()`、`netns_bpf_prog_attach()`、`lirc_prog_attach()`、`tcx_prog_attach()`/`netkit_prog_attach()`、sockmap),没有 link 对象,只能用 `BPF_PROG_DETACH` 按 prog id/token 解绑。

## 4. 关键代码走读

### 4.1 `map_lookup_elem()`:从系统调用到 map 实现

`kernel/bpf/syscall.c:1793`。取 `map = bpf_map_get(attr->map_fd)`,`bpf_map_copy_value()`(`:308`)按 `map_type` 分三类:普通 map → `ops->map_lookup_elem` + `copy_to_user(value)`;percpu map → 逐 CPU 拷 `value_size * num_possible_cpus`(或 `BPF_F_CPU` 指定的单个 CPU);`BPF_MAP_TYPE_STACK/QUEUE` → `ops->map_peek_elem`;fd 数组(`PROG_ARRAY`/`PERF_EVENT_ARRAY`/`CGROUP_ARRAY` 等)→ `bpf_fd_array_map_lookup_elem()`(`kernel/bpf/arraymap.c:939`)把内核指针换成 fd 号。

`map_update_elem()`(`:1854`)多几层保护:先 `bpf_map_write_active_inc(map)`——这样并发的 `BPF_MAP_FREEZE` 能通过 `bpf_map_write_active()` 发现仍有写者;`bpf_map_check_op_flags()`(`include/linux/bpf.h:4277`)校验 `flags` 中的 `BPF_F_LOCK`(要求 map 的 BTF 里确有 `spin_lock` 字段)和 `BPF_F_CPU`/`BPF_F_ALL_CPUS`(percpu map 定向 CPU)组合合法;然后 `bpf_map_update_value()`(`:250`),成功后 `maybe_wait_bpf_programs(map)` 等 RCU 宽限期让 BPF 程序看到新值。更多见 [04](./04-ebpf-maps.md)。

### 4.2 `bpf_enable_stats()` 与 `/proc` 观测点

`kernel/bpf/syscall.c:6187`。打开后返回一个 fd,持有期间 `bpf_stats_enabled_key` 静态分支为真,`__bpf_prog_run()` 为每次运行记录 `nsecs`/`cnt` 到 `prog->stats`;`bpf_prog_show_fdinfo()`(`:2585`)输出 `prog_type`、`prog_jited`、`prog_tag`、`memlock`、`prog_id`、`run_time_ns`、`run_cnt`、`recursion_misses`、`verified_insns`;`bpf_map_show_fdinfo()`(`:1012`)输出 `map_type`、`map_id`、`map_flags`、`memlock`、`frozen` 等。

### 4.3 BPF token:`bpf_token_create()` 与 `bpf_token_capable()`

`kernel/bpf/token.c:112`。容器内的非特权进程想要加载 BPF,传统上需要 `CAP_BPF` 在 **init user namespace** 中有效;token 把"bpffs 超级块上配置的委托权限"变成一个 fd:`bpf_token_create(bpffs_fd)` 要求调用者在该 bpffs 的 user ns 中有 `CAP_BPF`、且不在 init ns、且挂载时设置了 `delegate_cmds/maps/progs/attachs` 之一;生成的 token 记下 `allowed_cmds/maps/progs/attachs` 掩码与 `userns`。之后 `bpf_token_capable(token, cap)`(`:17`)改为 `ns_capable(token->userns, cap)` 并经 `security_bpf_token_capable()`,`bpf_token_allow_cmd/map_type/prog_type()`(`:238-255`)按掩码放行。token 的创建细节与 bpffs 挂载选项见 [09](./09-ebpf-bpffs-iter.md)。

## 5. 配置与开关

| 配置 / sysctl | 影响 |
| ------------ | ---- |
| `CONFIG_BPF_SYSCALL` | 是否编译 `bpf()` 系统调用 |
| `CONFIG_BPF_UNPRIV_DEFAULT_OFF` | `kernel.unprivileged_bpf_disabled` 默认 2 |
| `CONFIG_USER_NS` | BPF token 依赖(bpffs `FS_USERNS_MOUNT`) |
| `CONFIG_SECURITY` / 各 LSM | `security_bpf*` 钩子由 SELinux 等实现 |
| `CONFIG_AUDIT` | `bpf_audit_prog()` 审计记录(`BPF_AUDIT_LOAD/UNLOAD`) |
| `CONFIG_PERF_EVENTS` | `perf_event_bpf_event()` 通知 |
| `CONFIG_NUMA` | map 的 `numa_node` 字段 |
| `kernel.unprivileged_bpf_disabled`(0/1/2) | 非特权加载策略,见 `bpf_prog_load()`/`map_create_alloc()` |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):`BPF_PROG_LOAD` 准备一切并接收日志。
- **map**([04](./04-ebpf-maps.md)):`map_create()`/`map_*()` 是 map 子系统的用户态入口。
- **运行时**([05](./05-ebpf-runtime.md)):`bpf_prog_test_run()`、`bpf_enable_stats()`、程序释放路径。
- **tracing / 网络 / cgroup / LSM / struct_ops**:`link_create()` 的分发目标 —— [06](./06-ebpf-tracing.md)、[07](./07-ebpf-network.md)、[08](./08-ebpf-cgroup-lsm.md)、[10](./10-ebpf-struct-ops.md)。
- **bpffs / token**([09](./09-ebpf-bpffs-iter.md)):`BPF_OBJ_PIN/GET`、`BPF_TOKEN_CREATE`。
- **VFS**:anon inode、`fdget()`、`fd_install()` —— [vfs/17-vfs-file.md](../vfs/17-vfs-file.md)。

## 7. 参考资料

- `Documentation/bpf/syscall_api.rst`:`bpf()` 命令概览。
- `include/uapi/linux/bpf.h`:每个 `bpf_cmd` 与 `bpf_attr` 成员上方的大段注释是最权威的 uapi 说明。
- `Documentation/userspace-api/netlink/` 与 bpftool 源码(`tools/bpf/bpftool/`):用户态用法的参考实现。
