# 10 eBPF struct_ops:用 BPF 实现内核结构体的函数表

> **对应源码**:`kernel/bpf/bpf_struct_ops.c`、`include/linux/bpf.h`(`struct bpf_struct_ops`、`register_bpf_struct_ops()`)、`include/uapi/linux/bpf.h`(`BPF_MAP_TYPE_STRUCT_OPS`)、`net/ipv4/bpf_tcp_ca.c`(`tcp_congestion_ops` 实例)、`drivers/hid/bpf/hid_bpf_struct_ops.c`(`hid_ops` 实例)、`kernel/bpf/verifier.c`(`check_struct_ops_btf_id()`)
> **内核版本**:v7.3.9

## 1. 概述

前面所有程序类型都是"内核在固定钩子点调用 BPF 程序";**struct_ops** 反过来:让 BPF **实现一个内核数据结构的函数指针表**(如 `struct tcp_congestion_ops`),内核按普通函数指针调用它。这样一个 TCP 拥塞控制算法、一个 HID 设备的 report 处理器,都可以完全用 BPF 写、热替换、按 socket/设备粒度选择。

机制上 struct_ops 把几样已有设施拼起来:`BPF_MAP_TYPE_STRUCT_OPS` 这张 map 的**值**就是一个填好函数指针的内核结构体副本(每个函数指针位置放的是某个 `BPF_PROG_TYPE_STRUCT_OPS` 子程序);每个函数位置由 trampoline 生成一段"把内核调用约定转成 BPF 调用约定"的跳板;`st_ops->reg()` 把副本注册进内核子系统(如 `tcp_register_congestion_control()`)。verifier 侧则用 BTF 保证 BPF 函数签名与结构体成员原型一致。

## 2. 关键数据结构

| 结构 | 位置 | 作用 |
| ---- | ---- | ---- |
| `struct bpf_struct_ops` | `include/linux/bpf.h:2172` | 一种可实现的内核结构体的描述:`verifier_ops`、`init(btf)`、`check_member(t, member, prog)`(该成员是否允许不实现)、`init_member(t, member, kdata, udata)`(数据成员如何填充)、`reg(kdata, link)`/`unreg`、`update(kdata, old_kdata, link)`(热更新)、`validate(kdata)`、`cfi_stubs`(CFI 用的桩函数表)、`owner`、`name`(如 `"tcp_congestion_ops"`)、`func_models[BPF_STRUCT_OPS_MAX_NR_MEMBERS]`(每个成员的函数模型,供 trampoline 用) |
| `struct bpf_struct_ops_desc` | `:2204` | `(st_ops, type, value_type, type_id, value_id, arg_info)`:实现 + BTF 中的内核结构体类型(`tcp_congestion_ops`)与**值类型**(`bpf_struct_ops_tcp_congestion_ops`);`bpf_struct_ops_find()`/`bpf_struct_ops_find_value()`(`kernel/bpf/btf.c:10054`)按 BTF id 查 |
| `struct bpf_struct_ops_common_value` | `:2223` | 值的公共头:`refcount_t refcnt`、`enum bpf_struct_ops_state state`;用户态传入时必须为 0 |
| `register_bpf_struct_ops(st_ops, type)` | `:2279` | 宏:在调用处定义 `struct bpf_struct_ops_<type>{ common; struct type data; }`,`BTF_TYPE_EMIT()` 让它进入 vmlinux BTF,再 `__register_bpf_struct_ops()` 登记 |
| `struct bpf_struct_ops_map`(`st_map`) | `kernel/bpf/bpf_struct_ops.c:24` | map 本体:`st_ops_desc`、`lock`、`links[]`(每个函数成员一个 `struct bpf_tramp_link *`)、`ksyms[]`、`funcs_cnt`、`image_pages[]`(跳板镜像页)、`btf`、`uvalue`(用户态值的副本)、`kvalue`(内核数据副本) |
| `struct bpf_struct_ops_link` | `:50` | `struct bpf_link` + `map`(RCU)+ `wait_hup`;一个 struct_ops map 最多一个 link(`BPF_LINK_TYPE_STRUCT_OPS`) |
| `struct bpf_tramp_nodes` | `include/linux/bpf.h` | 一次 `map_update_elem` 中为多个成员创建的 trampoline 节点集合,统一 `bpf_trampoline_link_prog()` |

## 3. 核心流程

### 3.1 定义一种可实现的 struct_ops

以 `tcp_congestion_ops` 为例(`net/ipv4/bpf_tcp_ca.c:326-342`):

```c
static struct bpf_struct_ops bpf_tcp_congestion_ops = {
	.verifier_ops = &bpf_tcp_ca_verifier_ops,     /* get_func_proto = bpf_tcp_ca_get_func_proto(:150) */
	.reg         = bpf_tcp_ca_reg,                /* :238,tcp_register_congestion_control() */
	.unreg       = bpf_tcp_ca_unreg,              /* :243,tcp_unregister_congestion_control() */
	.update      = bpf_tcp_ca_update,             /* :248,tcp_update_congestion_control() */
	.init_member = bpf_tcp_ca_init_member,        /* :210,flags/name 等数据成员的拷贝与校验 */
	.init        = bpf_tcp_ca_init,               /* :21,登记 kfunc 集合 bpf_tcp_ca_kfunc_set */
	.validate    = bpf_tcp_ca_validate,           /* :253,tcp_validate_congestion_control() */
	.name        = "tcp_congestion_ops",
	.cfi_stubs   = &__bpf_ops_tcp_congestion_ops, /* :309,CFI 签名桩 */
	.owner       = THIS_MODULE,
};

late_initcall(bpf_tcp_ca_kfunc_init);             /* :354:
	register_btf_kfunc_id_set(BPF_PROG_TYPE_STRUCT_OPS, &bpf_tcp_ca_kfunc_set);
	register_bpf_struct_ops(&bpf_tcp_congestion_ops, tcp_congestion_ops); */
```

`register_bpf_struct_ops()` 的第二个参数是**内核结构体类型名**:它在调用处定义 `struct bpf_struct_ops_tcp_congestion_ops { common; struct tcp_congestion_ops data; }` 并让编译器把它编进 BTF,用户态(以及 libbpf 的 `SEC("struct_ops")` 机制)据此得到"值类型";`__register_bpf_struct_ops()`(`kernel/bpf/btf.c:10097`)再从 vmlinux BTF 中提炼 `type`/`value_type` 两个 `btf_type`、每个成员的 `func_models` 与 `arg_info`。另一个 in-tree 实例是 `drivers/hid/bpf/hid_bpf_struct_ops.c:309` 的 `bpf_hid_bpf_ops`(`late_initcall` 于 `:341`)。

### 3.2 用户态创建并填充 struct_ops map

```text
BPF_MAP_CREATE{map_type = BPF_MAP_TYPE_STRUCT_OPS, btf_vmlinux_value_type_id = 值类型的 BTF id,
               value_size = sizeof(struct bpf_struct_ops_tcp_congestion_ops), max_entries = 1 [, map_flags = BPF_F_LINK]}
  └─ bpf_struct_ops_map_alloc_check()  :1069 → bpf_struct_ops_map_alloc()  :1091
       ├─ btf = bpf_get_btf_vmlinux()(btf_vmlinux_value_type_id 非零时)或 attr->value_type_btf_obj_fd 指定的 BTF
       ├─ st_ops_desc = bpf_struct_ops_find_value(btf, value_id)   匹配 "bpf_struct_ops_<name>"
       ├─ 校验 value_size == value_type->size;首次遇到该 st_ops 时调用 st_ops->init(btf)
       └─ 分配 st_map:links[](每函数成员一个指针)、uvalue/kvalue(内核结构体副本,初值全零)、btf_record

BPF_MAP_UPDATE_ELEM{map_fd, key=0, value=用户填好的结构体(函数成员 = prog fd,其余数据成员直接填)}
  └─ bpf_struct_ops_map_update_elem()  :731
       ├─ 检查用户态值:common.refcnt/state 必须为 0;map 已注册且非 BPF_F_LINK 时拒绝重复写
       ├─ 遍历成员:数据成员 → st_ops->init_member(t, member, kdata, udata)  :78,返回 1 表示"已处理"
       │     (未处理的数据成员直接按 BTF 大小从 udata 拷到 kdata)
       ├─ 函数指针成员:udata 中为 0 → 跳过;否则 prog = bpf_prog_get(fd),
       │     要求 prog->type == BPF_PROG_TYPE_STRUCT_OPS 且 attach_btf_id 指向本值类型
       ├─ 为每个函数成员:link = kzalloc_obj(struct bpf_struct_ops_link);bpf_tramp_link_init(link, BPF_LINK_TYPE_STRUCT_OPS, ...)
       │     bpf_struct_ops_prepare_trampoline(tnodes, &link->node, &st_ops->func_models[moff], stub_func, image, &image_off, ...)  :637
       │       → 以 BPF_TRAMP_F_INDIRECT 调 arch_prepare_bpf_trampoline(),跳板把内核参数按 func_model 放入 BPF 寄存器
       │         并通过 bpf_tramp_run_ctx 传入(由 st_map->image_pages 承载,bpf_image_ksym_add() 登记 kallsyms)
       ├─ bpf_trampoline_link_prog() 把 link->node 挂到对应 trampoline
       ├─ st_ops->validate(kdata)  :180    /* 关键成员(cong_control 等)不能为空 */
       └─ 非 BPF_F_LINK:st_ops->reg(kdata, NULL)  :201 —— 立即注册,注销由 map 释放时的 st_ops->unreg() 负责
```

### 3.3 加载 `BPF_PROG_TYPE_STRUCT_OPS` 程序

每个函数成员对应一个 `BPF_PROG_TYPE_STRUCT_OPS` 程序:用户态用 `SEC("struct_ops/cong_avoid")` 声明,libbpf 从 struct_ops map 的 BTF 推出 `attach_btf_id` = 值类型的 BTF id、`expected_attach_type` = 成员索引。verifier 的 `check_struct_ops_btf_id()`(`kernel/bpf/verifier.c:20035`):

1. 要求 GPL 兼容、`attach_btf_id` 非零;
2. `st_ops_desc = bpf_struct_ops_find(btf, btf_id)`:必须是已注册的 struct_ops 值类型(module BTF 亦可);
3. `member_idx = prog->expected_attach_type` 必须落在结构体的函数指针成员上(`"attach to invalid member idx %u of struct %s"`);
4. 程序的 BTF 函数原型必须与该成员的函数原型**完全一致**(`btf_check_type_match()`);R1–R5 按原型准备为 `PTR_TO_BTF_ID`(如 `struct sock *sk`)或标量;`prog_ops_moff()` 记录成员偏移供 helper 选择用;
5. `st_ops->verifier_ops`(`bpf_tcp_ca_verifier_ops`)的 `get_func_proto` 决定可用 helper/kfunc:`bpf_tcp_send_ack()`、`bpf_sk_storage_get/delete()`、`bpf_sk_setsockopt_nodelay()`/`getsockopt`(除 `release` 成员外)、以及 kfunc `tcp_reno_ssthresh()`、`tcp_reno_cong_avoid()`、`tcp_reno_undo_cwnd()`、`tcp_slow_start()`、`tcp_cong_avoid_ai()`(`bpf_tcp_ca_check_kfunc_ids`,`:179`);`check_member()` 决定该成员是否允许不实现;
6. 返回值按成员原型的返回类型校验(`check_return_code()`)。

### 3.4 注册与调用

注册后(`st_ops->reg()`),内核子系统看到的就是一个普通的 `struct tcp_congestion_ops`:例如 `tcp_set_congestion_control()` 可以按名字或 `bpf_sock_ops` 把它装到某个 socket 上;内核每次调用 `icsk->icsk_ca_ops->cong_avoid()` 时,实际执行 trampoline 跳板 → BPF 程序。详见 [net/10-net-tcp-cong.md](../net/10-net-tcp-cong.md)。`BPF_MAP_TYPE_STRUCT_OPS` 的 `map_lookup_elem()`(`:558`)返回 `kvalue`,程序可读数据成员;不支持 mmap;迭代器 `bpf_struct_ops_map_seq_show_elem()`(`:997`)显示哪些成员已实现。

### 3.5 link 模式与热更新

- 创建 map 时带 `BPF_F_LINK`:注册不发生在 `map_update_elem`,而是 `BPF_LINK_CREATE{link_create.map_fd = map_fd, attach_type = BPF_LINK_TYPE_STRUCT_OPS}` → `bpf_struct_ops_link_create()`(`:1444`):`bpf_link_init(BPF_LINK_TYPE_STRUCT_OPS, prog = NULL)` → `bpf_link_prime()` → `st_ops->reg(st_map->kvalue.data, &link->link)` → `link->map = map` → `bpf_link_settle()`。关闭 link 时 `bpf_struct_ops_link_release()`(`:621`)调用 `st_ops->unreg()`。
- **热更新**:对已注册的 map 再次 `BPF_MAP_UPDATE_ELEM` 换掉某个函数成员,`bpf_struct_ops_supported(st_ops, moff)`(`:351`)判断该成员是否支持 `st_ops->update()`;`bpf_tcp_ca_update()` → `tcp_update_congestion_control()` 让正在使用该算法的 socket 无缝切换到新副本。
- **程序与 map 关联**(`BPF_PROG_ASSOC_STRUCT_OPS`,7.3.x 新):`prog_assoc_struct_ops()`(`kernel/bpf/syscall.c:6332`)→ `bpf_prog_assoc_struct_ops(prog, map)`(`:1499`)把一个程序(非 struct_ops 类型)与某个 struct_ops map 关联,记录在 `prog->aux->st_ops_assoc`(一个程序只能关联一个 map;struct_ops 程序除外)。

## 4. 关键代码走读

### 4.1 `bpf_struct_ops_prepare_trampoline()`:内核约定到 BPF 约定的桥

`kernel/bpf/bpf_struct_ops.c:637`。参数 `model` 是 `st_ops->func_models[moff]`(成员的 BTF 函数模型),`stub_func` 是 `cfi_stubs` 中对应的桩(CFI 用)。它以 `BPF_TRAMP_F_INDIRECT` 调 `arch_prepare_bpf_trampoline()`:跳板保存 callee-saved 寄存器,按模型把 `sk`、`ack` 等参数逐个放入 BPF 的 R1–R5(`PTR_TO_BTF_ID`),调用 BPF 程序,把 R0 按模型转回 `u32`/`void`。多个成员的跳板连续放在 `st_map->image_pages[]` 中(每页 `PAGE_SIZE`,`image_off` 游标推进),每个跳板对应一个 `struct bpf_ksym`,名字为 `bpf__<type>_<member>`(`:692`),`bpf_image_ksym_init()`/`bpf_image_ksym_add()` 把它登记到 kallsyms 以便栈回溯。

### 4.2 `bpf_tcp_ca_init_member()`:哪些成员不由 BPF 实现

`net/ipv4/bpf_tcp_ca.c:210`。只处理 `flags`(必须只含 `TCP_CONG_MASK` 内的位)和 `name`(`bpf_obj_name_cpy()`),返回 1;其他数据成员返回 0 交给框架按 BTF 大小拷贝。`__bpf_ops_tcp_congestion_ops`(`:309`)把所有函数成员都填成"返回 0/空操作"的桩:verifier 之外的 `st_ops->validate()` 只要求关键成员由 BPF 实现,其余位置由这些桩兜底,保证 `tcp_register_congestion_control()` 的检查通过。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_BPF_SYSCALL` | 编译 `kernel/bpf/bpf_struct_ops.o`(`kernel/bpf/Makefile:44`)与 `net/ipv4/bpf_tcp_ca.o`(`net/ipv4/Makefile:72`);启用 `BPF_MAP_TYPE_STRUCT_OPS` 与 `BPF_PROG_TYPE_STRUCT_OPS` |
| `CONFIG_BPF_JIT` | trampoline 必需,无 JIT 时 struct_ops 无法工作 |
| `CONFIG_NET` | `bpf_struct_ops_prog_ops.test_run`(`bpf_struct_ops_test_run`)仅在 `CONFIG_NET` 下存在 |
| `CONFIG_HID_SUPPORT` | `drivers/hid/bpf/hid_bpf_struct_ops.o` 随 HID BPF 编译 |
| `CONFIG_DEBUG_INFO_BTF` | 值类型与函数模型都来自 vmlinux BTF |
| `CONFIG_CFI_CLANG` | `cfi_stubs` 用于 CFI 签名 |

## 6. 与其他模块的交互

- **tracing**([06](./06-ebpf-tracing.md)):trampoline 生成跳板;`struct bpf_tramp_node` 的链接方式。
- **map**([04](./04-ebpf-maps.md)):`BPF_MAP_TYPE_STRUCT_OPS` 的 `bpf_map_ops`(`bpf_struct_ops_map_ops`,`include/linux/bpf_types.h:130`)。
- **verifier**([02](./02-ebpf-verifier.md)):`check_struct_ops_btf_id()`、`btf_check_type_match()`。
- **网络**:[net/10-net-tcp-cong.md](../net/10-net-tcp-cong.md)(`bpf_tcp_ca` 与 `struct bpf_struct_ops bpf_tcp_congestion_ops`)。
- **HID**:`drivers/hid/bpf/`(`bpf_hid_bpf_ops`,`hid_bpf_struct_ops.c:309`)。

## 7. 参考资料

- `kernel/bpf/bpf_struct_ops.c` 文件头注释与 `include/linux/bpf.h` 中 `struct bpf_struct_ops` 的注释:struct_ops 的内核侧设计说明(当前树 `Documentation/bpf/` 下没有专门的 struct_ops 文件)。
- `tools/testing/selftests/bpf/prog_tests/struct_ops*.c`(模块、多参数、多页、热更新等)与 `progs/tcp_ca_*.c`、`progs/struct_ops_*.c`:边界条件的最佳用例。
