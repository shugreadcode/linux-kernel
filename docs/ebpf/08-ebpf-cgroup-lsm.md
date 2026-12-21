# 08 eBPF cgroup 钩子与 BPF LSM

> **对应源码**:`kernel/bpf/cgroup.c`、`include/linux/bpf-cgroup-defs.h`、`include/linux/bpf-cgroup.h`、`kernel/bpf/bpf_lsm.c`、`kernel/bpf/bpf_lsm_proto.c`、`security/bpf/hooks.c`、`include/linux/bpf_lsm.h`、`include/linux/lsm_hook_defs.h`、`kernel/bpf/bpf_cgrp_storage.c`、`kernel/bpf/local_storage.c`、`net/core/filter.c`(`cg_skb`/`cg_sock`/`cg_sock_addr`/`sock_ops` 的 verifier ops)
> **内核版本**:v7.3.9

## 1. 概述

两类"策略执行点"共用同一套 eBPF 机制:

- **cgroup 钩子**(`CONFIG_CGROUP_BPF`):把 `CGROUP_SKB`/`CGROUP_SOCK`/`CGROUP_SOCK_ADDR`/`SOCK_OPS`/`CGROUP_DEVICE`/`CGROUP_SYSCTL`/`CGROUP_SOCKOPT` 程序挂在 cgroup 上,对**该 cgroup 及其子孙**中的 socket/数据包/设备访问/sysctl 操作统一施加策略。`net->bpf`/`cgrp->bpf.effective[]` 保存每类钩子的有效程序数组,协议栈在各接入点用 `BPF_CGROUP_RUN_*` 宏调用。
- **BPF LSM**(`CONFIG_BPF_LSM`):把 `BPF_PROG_TYPE_LSM` 程序挂到 **LSM 钩子**上,实现 MAC/审计策略。机制上它是 fentry/freplace 类 trampoline 的特例:每个 LSM 钩子有一个弱的 `bpf_lsm_<hook>()` 空函数,trampoline 挂在它上面,程序可以观察参数、(对返回 int 的钩子)决定放行或拒绝。7.3.x 还支持把 LSM 程序**按 cgroup 生效**(`BPF_LSM_CGROUP`)。

反过来,eBPF 自身也受 LSM 管辖:`security_bpf()`、`security_bpf_map()`、`security_bpf_prog()`、`security_bpf_prog_load()`、`security_bpf_token_*()` 这些钩子让 SELinux 等可以拒绝 BPF 操作。

## 2. 关键数据结构

### 2.1 cgroup 侧

| 结构 | 位置 | 作用 |
| ---- | ---- | ---- |
| `struct cgroup_bpf` | `include/linux/bpf-cgroup-defs.h:57`(嵌入 `struct cgroup`) | `effective[MAX_CGROUP_BPF_ATTACH_TYPE]`(`bpf_prog_array __rcu *`,当前生效的程序数组)、`progs[]`(本 cgroup 直接 attach 的程序 `hlist_head`)、`links[]`(link 列表)、`storages`(legacy `CGROUP_STORAGE` 列表)、`inactive`(替换中的旧数组)、`refcnt`(percpu_ref,与 cgroup 生命周期解耦)、`release_work` |
| `enum cgroup_bpf_attach_type` | `:20` | 内核内部编号:`CGROUP_INET_INGRESS`(0)、`INET_EGRESS`、`INET_SOCK_CREATE`、`SOCK_OPS`、`DEVICE`、`INET4/6_BIND`、`INET4/6_CONNECT`、`UNIX_CONNECT`、`INET4/6_POST_BIND`、`UDP4/6_SENDMSG`、`UNIX_SENDMSG`、`SYSCTL`、`UDP4/6_RECVMSG`、`UNIX_RECVMSG`、`GETSOCKOPT`/`SETSOCKOPT`、`INET4/6_GETPEERNAME`、`UNIX_GETPEERNAME`、`INET4/6_GETSOCKNAME`、`UNIX_GETSOCKNAME`、`INET_SOCK_RELEASE`、`CGROUP_LSM_START..END`(按 cgroup 生效的 LSM,最多 `CGROUP_LSM_NUM 10` 个) |
| `struct bpf_prog_list` | `include/linux/bpf-cgroup.h` | 本 cgroup 的一条 attach 记录:prog + link + legacy storage + flags |
| `struct bpf_cgroup_link` | `:100` | `struct bpf_link` + `cgroup`,`BPF_LINK_TYPE_CGROUP` |
| `struct bpf_cg_run_ctx` | `include/linux/bpf.h:2609` | `bpf_run_ctx` + `prog_item` + `retval`:程序通过 `bpf_get_retval()`/`bpf_set_retval()` 读写策略结果 |
| `struct bpf_cgroup_storage` | `include/linux/bpf-cgroup.h` | legacy `BPF_MAP_TYPE_CGROUP_STORAGE(deprecated)`:按 `(cgroup inode, attach type)` 键的 per-cgroup 存储;新机制是 `BPF_MAP_TYPE_CGRP_STORAGE` |
| `struct bpf_cgrp_storage_map` | `kernel/bpf/bpf_cgrp_storage.c` | 基于 `bpf_local_storage` 的 cgroup 本地存储,`owner` 为 `struct cgroup` |
| `cgroup_bpf_enabled_key[]` | `include/linux/bpf-cgroup.h:77-78` | 每类钩子一个静态分支,`cgroup_bpf_enabled(atype)` 让未使用的钩子零开销 |

### 2.2 BPF LSM 侧

| 结构 / 符号 | 位置 | 作用 |
| ----------- | ---- | ---- |
| `bpf_lsm_<hook>()` | `kernel/bpf/bpf_lsm.c:19-28` | 对 `lsm_hook_defs.h` 中每个钩子生成的 `__weak noinline RET bpf_lsm_##NAME(...) { return DEFAULT; }`:一个可被 trampoline 挂接的"空函数" |
| `bpf_lsm_hooks` | `:33` | BTF id 集合:所有可挂 BPF 程序的 `bpf_lsm_*` |
| `bpf_lsm_disabled_hooks`、`untrusted_lsm_hooks`、`sleepable_lsm_hooks`、`bool_lsm_hooks`、`void_lsm_hooks` | `:39`、`:291`、`:418-441` | 分别记录:禁止挂接的钩子;参数不可信(指针需 `BPF_PROBE_MEM` 式访问)的钩子;允许 `BPF_F_SLEEPABLE` 的钩子;返回 bool / void 的钩子(决定 `check_return_code()` 的要求) |
| `lsm_verifier_ops` / `lsm_prog_ops` | `:413-420` | `.get_func_proto = bpf_lsm_func_proto`(`:227`),`.is_valid_access = bpf_tracing_btf_ctx_access`(ctx 按 BTF 参数访问) |
| `struct bpf_tramp_link` | `include/linux/bpf.h:2040` | LSM link 就是 trampoline link(`BPF_LINK_TYPE_TRACING`,`attach_type = BPF_LSM_MAC`) |
| `bpf_lsm_hooks[]` / `bpf_lsm_init` / `DEFINE_LSM(bpf)` | `security/bpf/hooks.c:7-33` | 用 `LSM_HOOK_INIT(NAME, bpf_lsm_##NAME)` 把每个空函数注册为 LSM 钩子的实现;`lsm_id = LSM_ID_BPF`;blob 大小为 `struct bpf_storage_blob`(`BPF_MAP_TYPE_INODE_STORAGE` 用) |
| `cgroup_lsm_atype[CGROUP_LSM_NUM]` | `kernel/bpf/cgroup.c` | 动态分配的"LSM 钩子 → `CGROUP_LSM_START + i`"映射,含 `returns_errno`、`refcnt` |

## 3. 核心流程

### 3.1 cgroup 钩子:attach、继承与运行

```text
BPF_PROG_ATTACH(旧)/ BPF_LINK_CREATE(新)
  └─ cgroup_bpf_prog_attach()  kernel/bpf/cgroup.c:1412 / cgroup_bpf_link_attach()  :1564
       ├─ cgroup_get_from_fd() 取 cgroup,校验 prog type ↔ attach_type 对应
       ├─ 校验 flags(BPF_F_ALLOW_MULTI / BPF_F_REPLACE / BPF_F_PREORDER)、重复 attach;BPF_F_SLEEPABLE 程序:为每个 hook 生成 shim 程序并挂 trampoline(bpf_trampoline_link_cgroup_shim()  kernel/bpf/trampoline.c:1183)
       └─ cgroup_bpf_replace():把新 prog/link 插入 cgrp->bpf.progs[atype],然后
             update_effective_progs(cgrp, atype)  :591
               └─ 对 cgrp 及所有子孙 cgroup:compute_effective_progs(c, atype)  :453
                     合并"祖先链上所有 progs[atype]"(按祖先→子孙顺序)为新的 bpf_prog_array,
                     先发布到 inactive[],再逐个 rcu_assign_pointer 到 effective[atype]
```

新建子 cgroup 时 `cgroup_bpf_inherit()`(`:527`)对每类钩子调用 `compute_effective_progs()`(`:453`)按祖先链**重新计算**有效数组(祖先的程序按顺序合并进来)并初始化 `bpf.refcnt`;cgroup 释放时 `cgroup_bpf_offline()`(`:242`)+ `cgroup_bpf_release()`(`:325`)清理。`BPF_PROG_QUERY` 的 `__cgroup_bpf_query()`(`:1296`)按 `attach_flags`(按程序查是哪一层 attach 的:直接/继承/有效)枚举。

运行时统一模板 `bpf_prog_run_array_cg()`(`kernel/bpf/cgroup.c:84`):

```c
rcu_read_lock_dont_migrate();
array = rcu_dereference(cgrp->effective[atype]);
old_run_ctx = bpf_set_run_ctx(&run_ctx.run_ctx);
while ((prog = READ_ONCE(item->prog))) {
	run_ctx.prog_item = item;             /* bpf_get_attach_cookie() 可读 */
	func_ret = run_prog(prog, ctx);       /* 子系统提供:直接跑 / 先判 active / 可睡眠版本 */
	if (ret_flags) func_ret &= 1;
	if (!func_ret && cgroup_bpf_hook_returns_errno(atype) && !IS_ERR_VALUE(run_ctx.retval))
		run_ctx.retval = -EPERM;       /* 程序返回 0 且未用 bpf_set_retval() 设置错误码 */
	item++;
}
bpf_reset_run_ctx(old_run_ctx);
rcu_read_unlock_migrate();
return run_ctx.retval;
```

**返回值约定**因钩子而异(`cgroup_bpf_hook_returns_errno()`,`:67`):

| 钩子 | ctx | 运行点(宏 → 函数) | 返回值语义 |
| ---- | --- | --------------------- | ---------- |
| `INET_INGRESS` / `INET_EGRESS` | `__sk_buff` | `BPF_CGROUP_RUN_PROG_INET_INGRESS/EGRESS()`(`include/linux/bpf-cgroup.h:191/203`)→ `__cgroup_bpf_run_filter_skb()`(`kernel/bpf/cgroup.c:1648`) | `0` 丢弃(`NET_XMIT_DROP`/`-EPERM`),`1` 放行;egress 可返回 `NET_XMIT_CN`;程序可改 `mark`/`priority`,返回 0 走 `drop_reason` |
| `INET_SOCK_CREATE` / `INET_SOCK_RELEASE` | `bpf_sock` | `BPF_CGROUP_RUN_PROG_INET_SOCK()`(`:225`)→ `__cgroup_bpf_run_filter_sk()`(`:1737`) | `0` 拒绝创建(`-EPERM`) |
| `INET4/6_POST_BIND`、`INET4/6_BIND`、`*_CONNECT`、`*_SENDMSG`、`*_RECVMSG`、`*_GETPEERNAME`、`*_GETSOCKNAME` | `bpf_sock_addr` | `BPF_CGROUP_RUN_SA_PROG()`/`BPF_CGROUP_RUN_PROG_INET4_CONNECT()` 等(`:237-310`)→ `__cgroup_bpf_run_filter_sock_addr()`(`:1765`) | `1` 放行;程序**可以改写目标地址/端口**(如透明代理),verifier 要求改写后重新校验地址族;`0` 拒绝 |
| `SOCK_OPS` | `bpf_sock_ops` | `BPF_CGROUP_RUN_PROG_SOCK_OPS_SK()`(`:334`)→ `__cgroup_bpf_run_filter_sock_ops()`(`:1823`) | 通知型:TCP 事件回调(`TCP_ESTABLISHED`、`RTT`、`TIMEOUT`…),程序可调节 `snd_cwnd`、`rcv_nxt` 等,或把 sock 加入 sockmap;返回值忽略 |
| `CGROUP_DEVICE` | `bpf_cgroup_dev_ctx` | `BPF_CGROUP_RUN_PROG_DEVICE_CGROUP()`(`:357`,宏内直接 `bpf_prog_run_array_cg(&cgrp->bpf, CGROUP_DEVICE, ...)`),由 `security/device_cgroup.c` 调用 | `1` 允许 `mknod`/访问设备节点,`0` 拒绝 |
| `CGROUP_SYSCTL` | `bpf_sysctl` | `BPF_CGROUP_RUN_PROG_SYSCTL()`(`:369`),由 `fs/proc/proc_sysctl.c:596` 调用 → `__cgroup_bpf_run_filter_sysctl()`(`:1991`) | `1` 放行,程序可改写 `buf`/`new_val` 实现透明改写 sysctl |
| `CGROUP_GETSOCKOPT` / `SETSOCKOPT` | `bpf_sockopt` | `BPF_CGROUP_RUN_PROG_GETSOCKOPT()`/`SETSOCKOPT()`(`:379-408`),由 `net/socket.c:2379/2510` 调用 → `__cgroup_bpf_run_filter_getsockopt()`(`:2188`,含 `_kern` 变体 `:2273`)/`__cgroup_bpf_run_filter_setsockopt()`(`:2097`) | `1` 放行;getsockopt 程序可改 `retval`/`optval`;setsockopt 程序可改 `optval`/`optlen` |
| `BPF_LSM_CGROUP`(`CGROUP_LSM_START..END`) | LSM 钩子参数 | 见 §3.3 | 由 LSM 钩子是否返回 errno 决定 |

### 3.2 cgroup 本地存储

`BPF_MAP_TYPE_CGRP_STORAGE`(`cgrp_storage_map_ops`,`kernel/bpf/bpf_cgrp_storage.c:160`)把 `struct bpf_local_storage` 挂到 `struct cgroup` 上:`bpf_cgrp_storage_get(map, cgroup, value, flags)`(`:125`)、`bpf_cgrp_storage_delete()`(`:151`),cgroup 释放时 `bpf_cgrp_storage_free()`(`:21`);值在首次 `bpf_cgrp_storage_get(..., BPF_LOCAL_STORAGE_GET_F_CREATE)` 时按需分配。它与 `BPF_MAP_TYPE_CGROUP_STORAGE`(deprecated,`local_storage.c` 的 `cgroup_storage_map_ops`,按 `(cgroup inode, attach_type)` 键,通过 `bpf_get_local_storage()`(`kernel/bpf/cgroup.c:1854`)零参数访问)的区别:旧机制的存储在 **attach 时由 `bpf_cgroup_storages_alloc()`**(`kernel/bpf/cgroup.c:256`)为该 cgroup 及所有子孙一次性分配(`update_effective_progs()` 路径),不支持 BTF/kptr,且与特定 attach type 绑定;新机制支持 `BPF_F_NO_PREALLOC`、BTF、kptr,且所有 cgroup 钩子类型共享。

### 3.3 BPF LSM:加载、挂载、运行

**加载期**(`bpf_check()`):

- `bpf_check_attach_target()`(`kernel/bpf/verifier.c:20363`)的 `BPF_LSM_MAC` 分支(`:20617`):要求 `attach_btf_id` 属于 `bpf_lsm_hooks` 且不在 `bpf_lsm_disabled_hooks`;随后 `check_attach_btf_id()`(`:20804`,`:20869`)调用 `bpf_lsm_verify_prog()`(`kernel/bpf/bpf_lsm.c:119`)要求 GPL 兼容;`BPF_F_SLEEPABLE` 程序的目标必须通过 `btf_id_allow_sleepable()`(`:20256`)——LSM 只允许 `sleepable_lsm_hooks` 中的钩子;
- ctx 访问按 BTF 参数(`bpf_tracing_btf_ctx_access()`),参数是指针的成员可读,不可信钩子(`untrusted_lsm_hooks`)的指针参数只能通过 `BPF_PROBE_MEM` 式访问(失败返回 0 而非 oops);
- R0 返回值:`check_return_code()` 按钩子类型要求 —— `void_lsm_hooks` 不看返回值,`bool_lsm_hooks` 为 0/1,其余为 0(允许)或负 errno(拒绝);fexit 风格的 `bpf_get_retval()`/`bpf_set_retval()` 可以读取/覆盖原钩子的返回值(`bpf_lsm_get_retval_range()` 限制范围);
- helper 集合 `bpf_lsm_func_proto()`(`:227`):`cgroup_common_func_proto()`(LSM 程序可能按 cgroup 生效,故也放行 `bpf_get_local_storage` 等)+ tracing 基础集合 + 存储类(`bpf_inode_storage_get/delete`、`bpf_sk_storage_get/delete`)+ `bpf_spin_lock/unlock` + LSM 专属(`bpf_ima_file_hash()`、`bpf_ima_inode_hash()`、`bpf_get_attach_cookie()`、`bpf_bprm_opts_set()`,`kernel/bpf/bpf_lsm_proto.c`)。

**挂载期**:`BPF_LINK_CREATE` + `attach_type = BPF_LSM_MAC` → `link_create()` → `bpf_tracing_prog_attach()`(`kernel/bpf/syscall.c:3660`)的 `BPF_PROG_TYPE_LSM` 分支 → trampoline 挂到 `bpf_lsm_<hook>`(`BPF_TRAMP_F_CALL_ORIG`,见 [06](./06-ebpf-tracing.md) §3.2)。link 关闭时 `bpf_tracing_link_release()` 解绑。

**运行期**:LSM 框架 `security_<hook>()`(`security/security.c`,静态调用 `call_int_hook`)遍历所有 LSM 的 `security_hook_list`;BPF 这一项的 `.hook = bpf_lsm_<hook>` 已被 trampoline 改写,于是执行 fentry 程序 → 原 `bpf_lsm_<hook>`(返回 `DEFAULT`,即"没意见")→ fexit 程序可把返回值改成 `-EPERM`。LSM 框架按 `LSM_RET_DEFAULT` 合并各 LSM 的结果。

**按 cgroup 生效的 LSM(`BPF_LSM_CGROUP`)**:程序仍是 `BPF_PROG_TYPE_LSM`,`expected_attach_type = BPF_LSM_CGROUP`,经 `cgroup_bpf_link_attach()` 挂到 cgroup。`bpf_cgroup_atype_find()`(`cgroup.c:~180`)在 `cgroup_lsm_atype[]` 中为该钩子分配一个 `CGROUP_LSM_START + i`;然后 `bpf_trampoline_link_cgroup_shim()`(`kernel/bpf/trampoline.c:1183`)在该钩子的 trampoline 上挂一个 **shim 程序**(内核生成的 BPF 程序,函数体是 `__cgroup_bpf_run_lsm_sock()`/`_socket()`/`_current()`,`kernel/bpf/cgroup.c:118-180`):运行时它从钩子参数里取出 `struct sock *`/`struct socket *`(`sock_cgroup_ptr()`)或 `task_dfl_cgroup(current)`,再用 `bpf_prog_run_array_cg()` 跑该 cgroup 的 `effective[atype]`。这样一个 LSM 钩子最多被 10 种不同的 cgroup 程序共享(`CGROUP_LSM_NUM`)。

### 3.4 反向:BPF 操作受 LSM 管辖

| 钩子(`include/linux/lsm_hook_defs.h:441-454`) | 调用点 | 含义 |
| --------------------------------- | ------ | ---- |
| `security_bpf(cmd, attr, size, is_kernel)` | `__sys_bpf()`(`kernel/bpf/syscall.c:6408`) | 任何 `bpf()` 命令执行前 |
| `security_bpf_map_create(map, attr, token, is_kernel)` | `map_create()`(`:1669`) | map 创建后、暴露前 |
| `security_bpf_map(map, fmode)` | `bpf_map_new_fd()`(`:1202`) | 每次 map fd 被获取(含 `bpf_map_get()`)时按 `FMODE_READ/WRITE` 授权 |
| `security_bpf_map_free(map)` | `bpf_map_free_deferred()`(`:927`) | 释放 LSM blob |
| `security_bpf_prog(prog)` | `bpf_prog_new_fd()`(`:2628`) | 程序 fd 创建/获取 |
| `security_bpf_prog_load(prog, attr, token, is_kernel)` | `bpf_check()`(`kernel/bpf/verifier.c:21548`) | verifier 开始前 |
| `security_bpf_prog_free(prog)` | `__bpf_prog_put_noref()`(`:2457`) | 释放 blob |
| `security_bpf_token_create/cmd/capable(token, ...)` | `kernel/bpf/token.c:25/190/244` | token 的创建与每次授权 |

SELinux 实现了这些钩子(`security/selinux/hooks.c` 的 `selinux_bpf_*`),可用 `bpf{ map, prog, sys_admin }` 权限精细控制。

## 4. 关键代码走读

### 4.1 `__cgroup_bpf_run_filter_skb()`:最常用的两个钩子

`kernel/bpf/cgroup.c:1648`。先 `cgroup_bpf_enabled(CGROUP_INET_INGRESS/EGRESS)` 静态分支(宏层已判),然后 `save_sk = skb->sk; skb->sk = sk;`——程序读 `__sk_buff` 的 socket 相关字段(`bpf_get_socket_cookie()`、`bpf_skb_under_cgroup()`)需要它;`atype` 由 `BPF_CGROUP_INET_INGRESS`/`EGRESS` 决定;egress 的返回值转换:`NET_XMIT_SUCCESS`/`NET_XMIT_CN`(返回 3)/`NET_XMIT_DROP`;最后 `skb->sk = save_sk`。`sk_filter_trim_cap()` 在 socket filter **之前**调用它(见 [07](./07-ebpf-network.md) §4.1),`ip_output()` 在发送 **之后**(ip_finish_output)调用 egress。

### 4.2 `bpf_lsm_verify_prog()`:LSM 程序的门槛

`kernel/bpf/bpf_lsm.c:119`

```c
/* kernel/bpf/bpf_lsm.c:119 */
int bpf_lsm_verify_prog(struct bpf_verifier_log *vlog, const struct bpf_prog *prog)
{
	u32 btf_id = prog->aux->attach_btf_id;
	if (!prog->gpl_compatible) {
		bpf_log(vlog, "LSM programs must have a GPL compatible license\n");
		return -EINVAL;
	}
	if (btf_id_set_contains(&bpf_lsm_disabled_hooks, btf_id)) { /* 禁止挂接的钩子 */ return -EINVAL; }
	if (!btf_id_set_contains(&bpf_lsm_hooks, btf_id)) {           /* 不是 bpf_lsm_* 函数 */ return -EINVAL; }
	return 0;
}
```

它与 `lsm_verifier_ops` 的组合,使得 LSM 程序的校验几乎完全由 **BTF 原型**驱动:参数类型来自 `bpf_lsm_<hook>` 的 BTF,返回值约束来自 `bool/void_lsm_hooks`,可睡眠性由 `sleepable_lsm_hooks` + `BPF_F_SLEEPABLE` 共同决定(`check_attach_btf_id()`)。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_CGROUP_BPF`(`init/Kconfig:1369`) | 启用全部 cgroup 钩子类型;`select SOCK_CGROUP_DATA`;`CGROUP_SKB/SOCK/SOCK_ADDR` 程序类型也随之启用(`include/linux/bpf_types.h:13-20`) |
| `CONFIG_BPF_LSM`(`kernel/bpf/Kconfig:92`) | `BPF_PROG_TYPE_LSM`、`bpf_lsm_*` 钩子、`BPF_LSM_CGROUP`;依赖 `BPF_EVENTS`、`BPF_SYSCALL`、`SECURITY`、`BPF_JIT`;需 `lsm=bpf` 启动参数激活(`DEFINE_LSM(bpf)` 未默认启用) |
| `CONFIG_SECURITY` / `CONFIG_LSM` | LSM 框架本身 |
| `CONFIG_SOCK_CGROUP_DATA` | `sk_cgrp_data`(由 `CGROUP_BPF` 选中) |
| `CONFIG_SECURITY_NETWORK_XFRM` / `CONFIG_AUDIT` / `CONFIG_SECURITY_PATH` 等 | 决定 `bpf_lsm_hooks` 中包含哪些钩子(`bpf_lsm.c` 中按配置条件 `BTF_ID`) |
| `CONFIG_CGROUPS` | 前提 |
| `CONFIG_NET` | 网络类 cgroup 钩子;`CGROUP_DEVICE`/`SYSCTL` 不依赖 `NET` |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):`cg_*_is_valid_access`、`cg_*_convert_ctx_access`、`sock_addr` 可改写地址的校验、`check_return_code()`。
- **tracing**([06](./06-ebpf-tracing.md)):LSM 与 `BPF_LSM_CGROUP` 的 shim 都建立在 trampoline 上。
- **网络**([07](./07-ebpf-network.md)、[net/06](../net/06-net-ip.md)、[net/09](../net/09-net-tcp.md)、[net/04](../net/04-net-socket.md)):ingress/egress 在 `ip_output()`/`__sk_receive_skb()` 的接入点;`SOCK_OPS` 由 TCP 事件触发。
- **map**([04](./04-ebpf-maps.md)):`CGRP_STORAGE`、`CGROUP_STORAGE`、`CGROUP_ARRAY`。
- **cgroup 子系统**:cgroup 创建/删除时的继承与释放;`cgroup_mutex` 保护 attach。
- **安全**:LSM 框架、SELinux 对 `security_bpf_*` 的实现。

## 7. 参考资料

- `Documentation/bpf/prog_cgroup_sockopt.rst`、`prog_cgroup_sysctl.rst`、`prog_lsm.rst`、`map_cgrp_storage.rst`、`map_cgroup_storage.rst`。
- `Documentation/security/lsm.rst`、`Documentation/security/lsm-development.rst`:LSM 框架与静态调用。
- `security/selinux/hooks.c` 中 `selinux_bpf_*`:如何用 LSM 管 BPF 的范例。
