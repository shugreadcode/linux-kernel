# 16 BPF 扩展:SQE 过滤器、struct_ops 与 loop

> **对应源码**:`io_uring/bpf_filter.c`、`io_uring/bpf_filter.h`、`io_uring/bpf-ops.c`、`io_uring/bpf-ops.h`、`io_uring/loop.c`、`io_uring/loop.h`、`io_uring/register.c`、`io_uring/io_uring.c`、`io_uring/opdef.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

本篇讲 v7.3.9 io_uring 的三组 BPF 相关源码,它们解决两个不同的问题:

1. **SQE 过滤器**(`io_uring/bpf_filter.c`):一段 cBPF(classic BPF,经典 BPF)程序,在 SQE 已被 `io_init_req()` 初始化成 `struct io_kiocb`、但尚未进入链接组装与下发之前运行,程序看到的是从 SQE 提炼出来的 `struct io_uring_bpf_ctx`;返回 0 表示拒绝(请求以 `-EACCES` 失败),非零放行。它挂在限制(restrictions)框架上:可以按 ring 注册(`IORING_REGISTER_BPF_FILTER`),也可以按任务注册(blind 注册,`fd = -1`),再随 `io_uring_setup()` 继承给该任务新建的每一个 ring,权限模型照搬 seccomp。
2. **struct_ops 驱动的提交/完成循环**(`io_uring/bpf-ops.c` + `io_uring/loop.c`):一个 `BPF_PROG_TYPE_STRUCT_OPS` 程序实现 `struct io_uring_bpf_ops` 的 `loop_step` 成员,通过 `BPF_LINK_CREATE` 安装到某个 `IORING_SETUP_DEFER_TASKRUN` 的 ring 上;此后该 ring 的 `io_uring_enter()` 不再走"提交 + 等待"的常规路径,而是调用 `io_run_loop()` 反复执行 `loop_step`,由 BPF 程序自己决定何时用 kfunc(kernel function,BPF 可调用的内核函数)`bpf_io_uring_submit_sqes()` 提交、等到哪个 CQE、以及何时退出。

入口:过滤器在 `io_submit_sqe()`(`io_uring/io_uring.c:1968(io_submit_sqe)`)中被调用,注册在 `io_uring_register(2)` 的 `IORING_REGISTER_BPF_FILTER` 分支;循环在 `io_uring_enter()` 的 `io_has_loop_ops()` 分支(`io_uring/io_uring.c:2717`)进入,安装在 struct_ops 框架回调 `bpf_io_reg()` 中完成。两者都只是 BPF 核心的"用户":cBPF 的校验与迁移、verifier、struct_ops 框架本身归 ebpf 系列文档,本篇只在读懂 io_uring 侧所需的范围内展开。本篇结构:§2 数据结构(过滤器集合的归属与 COW、`io_uring_bpf_ctx` 的布局、`iou_ctx`/`iou_loop_params`);§3 三条流程(注册与继承、提交路径中的过滤、struct_ops 安装与 `io_run_loop` 状态机),并单独列出与旧版本的差异;§4 逐函数走读;§5 Kconfig;§6 与 register/限制框架、提交主干、task_work、verifier 的交互及本系列索引;§7 参考资料。opdef 表本身归 [04-io-uring-opdef.md](./04-io-uring-opdef.md),`io_init_req` 归 [03-io-uring-request.md](./03-io-uring-request.md),restrictions 框架归 [01-io-uring-setup.md](./01-io-uring-setup.md)。

## 2. 关键数据结构

### 2.1 用户可见部分(uAPI)

| 结构 / 符号 | 字段与含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_uring_bpf_ctx` | 过滤器看到的"SQE 摘要",按 uAPI 定义推算共 40 字节:`user_data`(`__u64`,偏移 0)、`opcode`(偏移 8)、`sqe_flags`(偏移 9,`req->flags & SQE_VALID_FLAGS`)、`pdu_size`(偏移 10,附加数据的内核侧大小)、`pad[5]`;偏移 16 起是三选一的 union:`socket{family, type, protocol}`、`open{flags, mode, resolve}`、`connect{family, port(网络序), v4_addr / v6_addr[16](网络序)}` | `include/uapi/linux/io_uring/bpf_filter.h:13` |
| `IO_URING_BPF_FILTER_DENY_REST` | 注册后把其它尚无过滤器的 opcode 全部挂上 `dummy_filter`,即"白名单模式" | `include/uapi/linux/io_uring/bpf_filter.h:53` |
| `IO_URING_BPF_FILTER_SZ_STRICT` | 用户给的 `pdu_size` 与内核 `def->filter_pdu_size` 不一致时返回 `-EMSGSIZE` | `include/uapi/linux/io_uring/bpf_filter.h:58` |
| `struct io_uring_bpf_filter` | 注册参数:`opcode`、`flags`、`filter_len`(指令数,1..`BPF_MAXINSNS`)、`pdu_size`(期望值;注册后内核把实际值回写给用户)、`filter_ptr`(用户态 `struct sock_filter[]`)、`resv[3]`/`resv2[5]`(必须为 0) | `include/uapi/linux/io_uring/bpf_filter.h:61` |
| `struct io_uring_bpf` / `IO_URING_BPF_CMD_FILTER` | 注册命令的顶层封装:`cmd_type`(目前只有 `IO_URING_BPF_CMD_FILTER = 1`)、`cmd_flags`、`resv` 必须为 0,union 里是 `filter` | `include/uapi/linux/io_uring/bpf_filter.h:75`、`:72(IO_URING_BPF_CMD_FILTER)` |
| `IORING_REGISTER_BPF_FILTER` | 注册 opcode 37;带 ring fd 时写入 `ctx->restrictions`,`fd = -1` 时走 blind 路径写入 `current->io_uring_restrict` | `include/uapi/linux/io_uring.h:724` |

### 2.2 内核侧:过滤器与过滤器集合

| 结构 / 字段 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_bpf_filter` | 一个已加载的过滤器:`refs`(refcount)、`prog`(`bpf_prog_create_from_user()` 的产物)、`next`(同一 opcode 上的下一个过滤器;新过滤器总是插在链表头) | `io_uring/bpf_filter.c:17` |
| `dummy_filter` | 一个 `static const` 的空 `io_bpf_filter`,只用作哨兵:出现在链表任何位置都表示"拒绝";没有 `prog`,永远不会被运行,也不持有引用 | `io_uring/bpf_filter.c:24` |
| `struct io_bpf_filters` | 一个过滤器集合:`refs`(集合引用计数)、`lock`(`spinlock_t`,串行化对 `filters[]` 的修改)、`filters`(`IORING_OP_LAST` 个 `struct io_bpf_filter __rcu *` 链表头)、`rcu_head`(延迟释放) | `include/linux/io_uring_types.h:265` |
| `io_restriction.bpf_filters` / `bpf_filters_cow` | 集合指针;`bpf_filters_cow` 为真表示该集合正被多方共享、修改前必须复制(COW,copy-on-write,写时复制) | `include/linux/io_uring_types.h:275`、`:277(bpf_filters_cow)` |
| `ctx->restrictions` / `task_struct->io_uring_restrict` | 同一个 `struct io_restriction` 分别内嵌在 ring 里和挂在任务上;前者被刻意放在 `io_ring_ctx` 的非热路径尾部 | `include/linux/io_uring_types.h:492`、`include/linux/sched.h:1213` |
| `ctx->bpf_filters` | 热路径缓存:`restrictions.bpf_filters->filters`,提交路径每次只读这一个指针(`WRITE_ONCE` 更新) | `include/linux/io_uring_types.h:345` |
| `io_issue_def.filter_pdu_size` / `filter_populate` | 每 opcode 的附加数据(PDU,protocol data unit,这里指 SQE 之外的 op 私有信息)大小与填充回调;目前只有 CONNECT、OPENAT、OPENAT2、SOCKET 提供,详见 04 篇 §3.7 | `io_uring/opdef.h:37`、`:41(filter_populate)` |

### 2.3 struct_ops 与 loop

| 结构 / 符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct io_uring_bpf_ops` | 由 BPF 实现的 ops 表:`loop_step(struct iou_ctx *, struct iou_loop_params *)`(函数指针,由 BPF 程序填充)、`ring_fd`(要绑定的 ring fd,数据成员)、`priv`(内核私有:安装后指向 `io_ring_ctx`) | `io_uring/bpf-ops.h:13` |
| `struct iou_ctx {}` | 空结构体,只作为 `loop_step` 第一个参数的类型 | `include/linux/io_uring_types.h:332` |
| `struct iou_loop_params` | `loop_step` 的第二个参数,目前只有 `cq_wait_idx`:"希望等到 CQ tail 到达哪个下标",源码注释明确它只是提示,仍可能被提前唤醒 | `io_uring/loop.h:7` |
| `IOU_LOOP_CONTINUE` / `IOU_LOOP_STOP` | `loop_step` 的两个合法返回值 0 / 1;其它值使 `io_run_loop()` 返回 `-EINVAL` | `io_uring/loop.h:15` |
| `ctx->loop_step` / `ctx->bpf_ops` | 安装后的 trampoline(跳板)指针(热路径直接间接调用)与回指 ops 表的指针 | `include/linux/io_uring_types.h:418`、`:550(bpf_ops)` |
| `struct bpf_struct_ops bpf_ring_ops` | 向 struct_ops 框架登记的回调表(verifier 回调、`reg`/`unreg`、`init`/`validate`/`init_member`、`cfi_stubs`) | `io_uring/bpf-ops.c:272` |
| `IOU_REGION_MEM` / `IOU_REGION_CQ` / `IOU_REGION_SQ` | `bpf_io_uring_get_region()` 的区域 id:参数区 `ctx->param_region` / SQ+CQ 环 `ctx->ring_region` / SQ 数组与 SQEs `ctx->sq_region` | `io_uring/bpf-ops.h:7`、`include/linux/io_uring_types.h:559` |

BPF 程序对参数指向的结构体的访问受 verifier(verifier,BPF 校验器)约束:`bpf_io_is_valid_access()` 只允许把参数本身读进寄存器(得到 `PTR_TO_BTF_ID`),之后对它的解引用,读走 verifier 的通用 BTF 检查 `check_ptr_to_btf_access()`(`kernel/bpf/verifier.c:6062(check_ptr_to_btf_access)`),写才交给程序的 `btf_struct_access` 回调(`kernel/bpf/verifier.c:6131`)。`struct iou_ctx` 没有任何成员,因此程序**无法从第一个参数读出任何东西**——`io_ring_ctx` 的全部内部状态对 BPF 不可见,程序只能通过两个 kfunc 与 ring 交互,真正可写的只有第二个参数 `lp->cq_wait_idx`。`io_loop_mangle_ctx()`/`io_loop_demangle_ctx()`(`io_uring/loop.h:27(io_loop_mangle_ctx)`、`:32(io_loop_demangle_ctx)`)只是 `io_ring_ctx *` 与 `iou_ctx *` 之间的强制类型转换:内核传入的就是 `ctx` 本身,程序不能解引用它,但可以原样传回给 kfunc,kfunc 再转回 `io_ring_ctx *`。附带效果:解引用内核 BTF 中的结构体要求程序 GPL 兼容(`check_ptr_to_btf_access()` 开头的检查)。

## 3. 核心流程

### 3.1 注册:从用户态 cBPF 指令到 `struct io_bpf_filter`

```text
io_uring_register(fd, IORING_REGISTER_BPF_FILTER, &struct io_uring_bpf, nr_args=1)   include/uapi/linux/io_uring.h:724
 ├─ fd 有效:__io_uring_register() case IORING_REGISTER_BPF_FILTER  io_uring/register.c:1019
 |    └─ io_register_bpf_filter(&ctx->restrictions, arg);成功后 WRITE_ONCE(ctx->bpf_filters, ...->filters)
 └─ fd == -1(blind):io_uring_register_blind()  io_uring/register.c:1079
      └─ io_register_bpf_filter_task():task_no_new_privs 或 CAP_SYS_ADMIN;res = current->io_uring_restrict(必要时新建)
           └─ io_register_bpf_filter(res, arg)  io_uring/bpf_filter.c:360
                ├─ io_bpf_filter_import():拷入并校验 struct io_uring_bpf,回写 pdu_size
                ├─ bpf_prog_create_from_user(&prog, &fprog, io_uring_check_cbpf_filter, false)  net/core/filter.c:1431
                │    └─ bpf_prepare_filter()  net/core/filter.c:1337
                │         ├─ bpf_check_classic():经典校验(跳转范围、除零、mem 槽、必须以 RET 结尾)
                │         ├─ trans = io_uring_check_cbpf_filter():白名单 + 指令改写
                │         ├─ bpf_jit_compile():弱符号空实现(kernel/bpf/core.c:3283)
                │         └─ bpf_migrate_filter() → bpf_convert_filter() ×2 → bpf_prog_select_runtime() → bpf_prog_lock_ro()
                ├─ 集合:无 → io_new_bpf_filters();被共享(bpf_filters_cow)→ io_bpf_filter_cow();否则原地修改
                └─ rcu_read_lock + spin_lock_bh(&filters->lock):新 filter 插到 filters[opcode] 链表头;
                   DENY_REST → 其它空 opcode 挂 dummy_filter
```

要点:

- **校验分两层**。`bpf_check_classic()`(`net/core/filter.c:1080(bpf_check_classic)`)只保证"程序不会把内核跑崩":指令码在 `chk_code_allowed()`(`net/core/filter.c:989(chk_code_allowed)`)的白名单内、跳转目标在范围内、`DIV|K` 的 k 非零、`LSH/RSH|K` 的 k < 32、`LD/ST|MEM` 的槽位 < `BPF_MEMWORDS`、最后一条必须是 `RET`,并用 `check_load_and_stores()` 保证 `M[k]` 先写后读。它检查的是**原始指令**。随后 `io_uring_check_cbpf_filter()` 才施加 io_uring 自己的策略(§4.3)。两层之间没有第三层:转换后的指令不再被 `bpf_check_classic()` 复查,而是由 `bpf_convert_filter()` 翻译。
- **`LD|W|ABS` 不是读包**。经改写后的 `BPF_LDX|BPF_W|BPF_ABS` 在 `bpf_convert_filter()`(`net/core/filter.c:585(bpf_convert_filter)`)里命中"Access seccomp_data fields"分支(`net/core/filter.c:887`),直接翻译成 `BPF_LDX_MEM(BPF_W, BPF_REG_A, BPF_REG_CTX, k)`,即从上下文偏移 k 处读 32 位——与 seccomp 的 `seccomp_check_filter()`(`kernel/seccomp.c:278(seccomp_check_filter)`)是同一套手法,io_uring 版几乎是逐行照搬。`LD|W|LEN`/`LDX|W|LEN` 被改成 `LD/LDX|IMM`,k = `sizeof(struct io_uring_bpf_ctx)`,于是"包长"变成上下文长度,程序可以用它做边界比较。
- **x86 没有 cBPF 专用 JIT**:`bpf_jit_compile()` 在本树是 `__weak` 空函数(`kernel/bpf/core.c:3283`),只有 sparc 仍实现它(`arch/sparc/net/bpf_jit_comp_32.c:326(bpf_jit_compile)`)。因此 `fp->jited` 仍为 0,程序总是经 `bpf_migrate_filter()`(`net/core/filter.c:1267(bpf_migrate_filter)`)转成 eBPF,再由 `bpf_prog_select_runtime()`(`kernel/bpf/core.c:2764(bpf_prog_select_runtime)`)选择 eBPF JIT 或解释器,最后 `bpf_prog_lock_ro()` 把镜像设为只读。运行时 `bpf_prog_run_pin_on_cpu()` 调用的就是这条路径的产物。`bpf_prog_create_from_user()` 的另外两个使用者是 AF_PACKET(不带回调,`net/packet/af_packet.c:1632`)与 seccomp(`kernel/seccomp.c:701`)。

### 3.2 集合的共享、继承与 COW

- 三种持有者:任务(`current->io_uring_restrict`)、ring(`ctx->restrictions`)、以及它们共享的 `struct io_bpf_filters`。`io_bpf_filter_clone()`(`io_uring/bpf_filter.c:246(io_bpf_filter_clone)`)不复制过滤器,只在 `refcount_inc_not_zero(&src->bpf_filters->refs)` 成功后让 `dst->bpf_filters` 指向同一集合并把**双方**的 `bpf_filters_cow` 置真;若源集合正在释放(引用已为 0),静默忽略。两个继承点:创建 ring 时 `io_ctx_restriction_clone()`(`io_uring/io_uring.c:3059(io_ctx_restriction_clone)`)调用 `io_restriction_clone()`(`io_uring/io_uring.c:3047(io_restriction_clone)`)复制位图与过滤器指针,然后用 `WRITE_ONCE(ctx->bpf_filters, dst->bpf_filters->filters)` 填好热路径缓存(`io_uring/io_uring.c:3066`);fork 时 `__io_uring_fork()`(`io_uring/tctx.c:416(__io_uring_fork)`)给子任务做同样的克隆。
- 修改时的 COW:`io_register_bpf_filter()` 看到 `res->bpf_filters_cow` 为真就调用 `io_bpf_filter_cow()`(`io_uring/bpf_filter.c:267(io_bpf_filter_cow)`)——新集合的每个链表头指向旧集合的**第一个节点**并只给第一个节点加引用(§4.6)。
- 释放:`io_put_bpf_filters()`(`io_uring/bpf_filter.c:145(io_put_bpf_filters)`)→ `__io_put_bpf_filters()`(`io_uring/bpf_filter.c:139(__io_put_bpf_filters)`)引用归零后 `call_rcu(io_free_bpf_filters)`,后者(`io_uring/bpf_filter.c:97(io_free_bpf_filters)`)对每个 opcode 的链表从头节点开始 `refcount_dec_and_test`,归零的 `bpf_prog_destroy()`(`net/core/filter.c:1474(bpf_prog_destroy)`)+ `kfree()`,遇到第一个没归零的节点就停(`dummy_filter` 不持有引用、只会装进空槽因而在链表末尾,遇到即停)。ring 侧在 `io_ring_ctx_free()`(`io_uring/io_uring.c:2250(io_ring_ctx_free)`)里调用并 `WARN_ON_ONCE(ctx->bpf_filters != restrictions.bpf_filters->filters)`(`io_uring/io_uring.c:2285`);任务侧在 `__io_uring_free()`(`io_uring/tctx.c:72(__io_uring_free)`)里调用。
- 之所以要缓存 `ctx->bpf_filters`:提交路径每条 SQE 都要检查,直接读 `ctx->restrictions.bpf_filters->filters` 要多跨一条缓存行并多做一次解引用。缓存的一致性由两处 `WRITE_ONCE`(注册成功 `io_uring/register.c:1026`、创建时 `io_uring/io_uring.c:3066`)维护,销毁时用 `WARN_ON_ONCE` 兜底。

### 3.3 提交路径:过滤器在哪里运行

```mermaid
flowchart TD
    A["io_uring_enter(2) / SQPOLL 线程 / kfunc bpf_io_uring_submit_sqes()"] --> B["io_submit_sqes():持 ctx->uring_lock"]
    B --> C["io_submit_sqe()  io_uring/io_uring.c:1968"]
    C --> D["io_init_req():opcode 范围检查、SQE flags、文件、def->prep()<br/>(CONNECT 的 async_data 已拷好地址)"]
    D -- 失败 --> F["io_submit_fail_init(sqe, req, ret)"]
    D --> E{"unlikely(ctx->bpf_filters)"}
    E -- NULL --> H["trace_io_uring_submit_req()"]
    E -- 非空 --> G["io_uring_run_bpf_filters() → __io_uring_run_bpf_filters()"]
    G -- "dummy_filter 或某个程序返回 0" --> F
    G -- 全部返回非零 --> H
    H --> I["链接组装 → io_queue_sqe_fallback() → 下发"]
    F --> F2["req_fail_link_node();非链接成员:io_queue_sqe_fallback()<br/>→ io_req_defer_failed(),CQE res = -EACCES"]
```

- 过滤器运行在 **prep 之后**:因此 `io_uring_populate_bpf_ctx()`(`io_uring/bpf_filter.c:26(io_uring_populate_bpf_ctx)`)能读到 prep 阶段准备好的 op 私有数据(例如 CONNECT 用 `move_addr_to_kernel()` 拷进 `req->async_data` 的 `sockaddr_storage`,`io_uring/net.c:1854(io_connect_prep)`);同时 `io_init_req()` 已保证 `req->opcode < IORING_OP_LAST` 并做了 `array_index_nospec`,`__io_uring_run_bpf_filters()` 用它做数组下标是安全的(函数注释也点明了这一点)。运行环境:进程上下文(提交者本人或 SQPOLL 线程),持有 `ctx->uring_lock`(`io_submit_sqe()` 标有 `__must_hold`),RCU 读侧由 `guard(rcu)()` 提供,`bpf_prog_run_pin_on_cpu()`(`include/linux/filter.h:797(bpf_prog_run_pin_on_cpu)`)再加 `migrate_disable()`。上下文 `struct io_uring_bpf_ctx bpf_ctx` 在栈上。
- 多个过滤器:**全部放行才放行**;任一返回 0 立即停止并拒绝。函数注释写的是"返回 1 放行",代码实际以 `!ret` 判断,任何非零值都算放行。被拒绝的请求与其它初始化失败走同一条路:`io_submit_fail_init()`(`io_uring/io_uring.c:1931(io_submit_fail_init)`)→ `io_queue_sqe_fallback()` 看到 `REQ_F_FAIL` → `io_req_defer_failed()`,投递 `res = -EACCES` 的 CQE;若它是链接成员,则给链头打上 `REQ_F_FAIL` 并继续组装,由链接刷新代码统一失败。`io_submit_sqe()` 的返回值如何影响 `io_submit_sqes()` 的循环与 `IORING_SETUP_SUBMIT_ALL` 见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)。
- 另一个调用点是 blind 的 `IORING_REGISTER_SEND_MSG_RING`:`io_uring_register_send_msg_ring()`(`io_uring/register.c:1037(io_uring_register_send_msg_ring)`)在栈上构造一个只填了 `opcode/flags/user_data` 的 `req`,先用 `io_check_restriction()` 审查内嵌 SQE,再直接调 `io_uring_run_bpf_filters(restrictions->bpf_filters->filters, &req)`(`io_uring/register.c:1066`),用**任务的**过滤器集合审查这条"无 ring"的 MSG_RING(MSG_RING 没有 PDU,不会去碰栈上 `req` 的其它字段)。

### 3.4 安装:从 struct_ops map 到 `ctx->loop_step`

下面用户态步骤由内核侧回调与 struct_ops 框架的约定推断,框架本身(`BPF_MAP_TYPE_STRUCT_OPS`、trampoline、`init_member`/`validate`/`reg` 的调用时机)见 [../ebpf/10-ebpf-struct-ops.md](../ebpf/10-ebpf-struct-ops.md)。

```text
0. 启动期:__initcall(io_uring_bpf_init)  io_uring/bpf-ops.c:285
     └─ register_bpf_struct_ops(&bpf_ring_ops, io_uring_bpf_ops)  include/linux/bpf.h:2279
          └─ 生成值类型 struct bpf_struct_ops_io_uring_bpf_ops 并编入 BTF;
             __register_bpf_struct_ops() → bpf_struct_ops_desc_init()  kernel/bpf/bpf_struct_ops.c:358
                  └─ 对每个函数成员提炼 func_models/arg_info;st_ops->init(btf) = bpf_io_init():查找 iou_loop_params 的 BTF、登记 kfunc 集合
1. BPF_MAP_CREATE{BPF_MAP_TYPE_STRUCT_OPS, btf_vmlinux_value_type_id = 上述值类型, key_size=4, max_entries=1, map_flags=BPF_F_LINK}
2. BPF_PROG_LOAD{BPF_PROG_TYPE_STRUCT_OPS, prog_flags |= BPF_F_SLEEPABLE, attach_btf_id = io_uring_bpf_ops.loop_step 的函数原型}
     └─ verifier 用 bpf_io_verifier_ops(§4.10)
3. BPF_MAP_UPDATE_ELEM{key=0, value={ .loop_step = prog_fd, .ring_fd = ring_fd }}
     └─ bpf_struct_ops_map_update_elem()  kernel/bpf/bpf_struct_ops.c:731
          ├─ init_member(bpf_io_init_member):ring_fd 返回 1(框架不再处理);loop_step 返回 0 → 框架校验程序、
          │   生成 trampoline(cfi_stubs = io_bpf_ops_stubs);非函数且非零的成员(priv)被拒绝
          └─ validate(bpf_io_validate):loop_step 必须非空;BPF_F_LINK → 状态置 READY,等 link 来注册
4. BPF_LINK_CREATE{link_create.map_fd = map_fd, attach_type = BPF_LINK_TYPE_STRUCT_OPS}
     └─ bpf_struct_ops_link_create()  kernel/bpf/bpf_struct_ops.c:1444 → st_ops->reg(kdata, link) = bpf_io_reg()
           └─ io_uring_ctx_get_file(ring_fd, false) → io_bpf_ctrl_mutex + ctx->uring_lock → io_install_bpf()
                ops->priv = ctx; ctx->bpf_ops = ops; ctx->loop_step = ops->loop_step(trampoline)
卸载(两条路都汇于 io_eject_bpf):close(link fd) → bpf_struct_ops_map_link_detach() → unreg() = bpf_io_unreg();或 ring 先死 → io_ring_ctx_free() 开头 io_unregister_bpf_ops(ctx)。
```

### 3.5 运行:`io_uring_enter()` 进入 BPF 驱动的循环

```mermaid
flowchart TD
    E["io_uring_enter(fd, to_submit, min_complete, flags, argp, argsz)<br/>io_uring/io_uring.c:2694"] --> C{"flags 合法?fd 是 ring?R_DISABLED?"}
    C -- 失败 --> X["-EINVAL / -EBADF / -EBADFD"]
    C -- 通过 --> H{"io_has_loop_ops(ctx)<br/>data_race(ctx->loop_step) 非 NULL?"}
    H -- 否 --> N["常规路径:SQPOLL / io_submit_sqes / io_cqring_wait<br/>(to_submit、min_complete 在这里才生效,02 篇)"]
    H -- 是 --> R["io_run_loop()  io_uring/loop.c:75"]
    R --> T["io_uring_add_tctx_node() + io_allowed_run_tw():<br/>SINGLE_ISSUER / DEFER_TASKRUN 下必须是 submitter_task,否则 -EEXIST"]
    T --> L["mutex_lock(&ctx->uring_lock) → __io_run_loop()  io_uring/loop.c:37"]
    L --> P["ctx->loop_step((struct iou_ctx *)ctx, &lp)<br/>← BPF 程序"]
    P -- "bpf_io_uring_submit_sqes(ctx, nr)" --> SQ["io_submit_sqes(ctx, nr)<br/>(uring_lock 已持有)"]
    P -- "bpf_io_uring_get_region(ctx, id, sz)" --> RG["param_region / ring_region / sq_region 的内核指针"]
    P -- IOU_LOOP_STOP --> R0["unlock,返回 0"]
    P -- 其它值 --> RE["unlock,返回 -EINVAL"]
    P -- IOU_LOOP_CONTINUE --> NW["nr_wait = lp->cq_wait_idx - cq.tail"]
    NW -- "> 0" --> WT["io_loop_wait():arm cq_wait_nr,放锁 schedule()"]
    NW -- "<= 0" --> TW["nr_wait = 0"]
    WT --> TW
    TW --> RK["task_work_pending(current)? 放锁 io_run_task_work() 再加锁"]
    RK -- "task_sigpending(current)" --> RI["unlock,返回 -EINTR"]
    RK --> LW["io_run_local_work_locked(ctx, nr_wait):跑 ctx->work_list 上的完成回调"]
    LW -- "check_cq & IO_CHECK_CQ_OVERFLOW_BIT" --> OF["io_cqring_overflow_flush_locked()"]
    LW --> P
    OF --> P
```

读这张图要抓住四点:

- **`io_uring_enter()` 的参数被整体忽略**。`io_has_loop_ops()` 的检查紧跟在 `IORING_SETUP_R_DISABLED` 之后、SQPOLL/提交分支之前,一旦 ring 装了 loop 程序,`to_submit`、`min_complete`、`argp/argsz` 全部不起作用(`flags` 仍先按 `IORING_ENTER_FLAGS` 校验,`IORING_ENTER_REGISTERED_RING` 仍决定 fd 的取法),返回值就是 `io_run_loop()` 的返回值。
- **一步(step)的契约**。`loop_step` 每被调用一次,可以:(a) 调 `bpf_io_uring_submit_sqes(ctx, nr)` 提交 SQ 里的 `nr` 条;(b) 调 `bpf_io_uring_get_region()` 拿到 CQ 环的内核地址,直接读 `cq.tail`/CQE 判断上一步的提交完成了多少;(c) 把 `lp->cq_wait_idx` 设成"我想到达的 CQ tail",返回 `IOU_LOOP_CONTINUE`;或者返回 `IOU_LOOP_STOP` 结束。内核在每一步之后负责"等待 + 跑完成回调",程序**永远不睡眠在 BPF 里**:睡眠由 `io_loop_wait()` 代劳。
- **等待的语义**。`io_loop_nr_cqes()`(`io_uring/loop.c:7(io_loop_nr_cqes)`)把"目标下标"换算成"还差几个 CQE",`io_loop_wait()`(`io_uring/loop.c:19(io_loop_wait)`)先 `io_cq_wait_arm(ctx, nr_wait)`(`io_uring/wait.h:24(io_cq_wait_arm)`):把当前任务置为 `TASK_INTERRUPTIBLE`、`atomic_set_release(&ctx->cq_wait_nr, nr_wait)`。完成侧的 task_work(task_work,推迟到任务返回内核态/显式运行时执行的回调)入队时,带 `IOU_F_TWQ_LAZY_WAKE` 的"懒"添加只把 `cq_wait_nr` 减一、减到零才 `wake_up_state(ctx->submitter_task)`,非懒添加则立即唤醒(`io_uring/tw.c:220`)——所以 `cq_wait_idx` 是"攒够这么多个再叫我"的提示,链接完成、信号等都会提前唤醒。如果已有本地工作、目标已达成或 `ctx->check_cq` 置位(有 overflow/dropped),`io_loop_wait()` 不睡直接返回;否则放掉 `uring_lock` → `schedule()` → `io_loop_wait_finish()`(`io_uring/loop.c:13(io_loop_wait_finish)`)恢复 `TASK_RUNNING`、把 `cq_wait_nr` 重置为 `IO_CQ_WAKE_INIT`(`io_uring/wait.h:15`)→ 重新加锁。
- **每步的收尾**。醒来后若有普通 task_work 则放锁运行;有真实信号挂起(`task_sigpending`)返回 `-EINTR`(注意 `io_run_task_work()` 会顺手清掉 task_work 的 `TIF_NOTIFY_SIGNAL`,所以这里只剩真正的信号);然后 `io_run_local_work_locked(ctx, nr_wait)`(`io_uring/tw.c:378(io_run_local_work_locked)`)在持有 `uring_lock` 的情况下把 `ctx->work_list` 上的延迟完成回调跑到"至少 `nr_wait` 个 CQE 已投递或队列空";最后若 `check_cq` 的 overflow 位被置,`io_cqring_overflow_flush_locked()`(`io_uring/io_uring.c:645(io_cqring_overflow_flush_locked)`)把溢出链表上的 CQE 搬回环里。下一轮 `loop_step` 看到的就是一个干净的 CQ。

### 3.6 与旧版本的差异

只列本树源码可核实的点,供读者对照网上常见的 5.15/6.x 资料:

- **`io_uring_enter()` 多了 `io_has_loop_ops()` 分支**(`io_uring/io_uring.c:2717`),`io_run_loop()`/`loop.h`/`bpf-ops.c` 三个文件在本树才存在;旧版资料里 `io_uring_enter()` 的"SQPOLL / 提交 / 等待"三段描述只对应图中 `H -- 否 --> N` 一条边。
- **`loop.o` 不受 `CONFIG_IO_URING_BPF_OPS` 保护**,始终随 `CONFIG_IO_URING` 编译(`io_uring/Makefile:17`);`ctx->loop_step` 字段也无条件存在(`include/linux/io_uring_types.h:418`),关闭 `BPF_OPS` 时它永远为 `NULL`,`io_has_loop_ops()` 恒假。
- **cBPF 一律被迁移成 eBPF**:`bpf_jit_compile()` 是 `__weak` 空桩(`kernel/bpf/core.c:3283`),x86 没有 cBPF 专用 JIT(推测:旧版 x86 有独立的 cBPF JIT,网上"cBPF 由 `bpf_jit_compile()` 直接编译"的说法对应旧版)。
- **struct_ops 的 `btf_struct_access` 回调没有 `type` 参数**(`include/linux/bpf.h:1175`),verifier 只在**写**时调用它(`kernel/bpf/verifier.c:6130` 的 `atype == BPF_WRITE`),读由通用 BTF 检查处理;推测旧版该回调带 `type` 参数并同时处理读写。
- **`bpf_prog_create_from_user()` 的三个使用者**:AF_PACKET(`net/packet/af_packet.c:1632`,无 `trans`)、seccomp(`kernel/seccomp.c:701`)、io_uring(`io_uring/bpf_filter.c:377`);io_uring 的 `io_uring_check_cbpf_filter()` 与 `seccomp_check_filter()`(`kernel/seccomp.c:278`)的前几条改写规则逐字相同。

## 4. 关键代码走读

### 4.1 `io_uring/bpf_filter.c:26(io_uring_populate_bpf_ctx)` —— 把 `io_kiocb` 压扁成 40 字节的过滤器上下文

```c
	bctx->opcode = req->opcode;
	bctx->sqe_flags = (__force int) req->flags & SQE_VALID_FLAGS;
	bctx->user_data = req->cqe.user_data;
	/* clear residual, anything from pdu_size and below */
	memset((void *) bctx + offsetof(struct io_uring_bpf_ctx, pdu_size), 0,
		sizeof(*bctx) - offsetof(struct io_uring_bpf_ctx, pdu_size));

	/* Opcodes can provide a handler for populating more data into bctx ... */
	if (def->filter_pdu_size) {
		bctx->pdu_size = def->filter_pdu_size;
		def->filter_populate(bctx, req);
	}
```

输入是调用者在栈上分配、**未初始化**的 `bctx` 和已完成 prep 的 `req`(`def = &io_issue_defs[req->opcode]`,函数开头取)。三个通用字段直接从 `req` 取:`opcode`、`sqe_flags`(`SQE_VALID_FLAGS`(`io_uring/io_uring.h:87(SQE_VALID_FLAGS)`)掩码后的 `__u8`)、`user_data`;然后从 `pdu_size` 起把整个 PDU 区清零——这一步很关键,`bctx` 是栈变量,没有它程序会读到内核栈上的残留数据;`io_connect_bpf_populate()` 的注释也依赖它("unpopulated fields are zero from the caller-side memset")。最后若该 opcode 定义了 `filter_pdu_size`,写入 `bctx->pdu_size` 并调 `filter_populate`。三个填充函数都很薄:`io_socket_bpf_populate()`(`io_uring/net.c:1750(io_socket_bpf_populate)`)拷 `domain/type & SOCK_TYPE_MASK/protocol`;`io_connect_bpf_populate()`(`io_uring/net.c:1759(io_connect_bpf_populate)`)按 `addr_len` 覆盖的范围填 `family`、`port`、`v4_addr` 或 `v6_addr`;`io_openat_bpf_populate()`(`io_uring/openclose.c:88(io_openat_bpf_populate)`)拷 `open->how` 的 `flags/mode/resolve`。`opdef.c` 里 `IORING_OP_OPENAT/OPENAT2` 都用 `sizeof_field(struct io_uring_bpf_ctx, open)`(`io_uring/opdef.c:222`、`io_uring/opdef.c:310`),CONNECT/SOCKET 的定义在 `CONFIG_NET` 之内(`io_uring/opdef.c:206`、`io_uring/opdef.c:409`),这就是 `CONFIG_IO_URING_BPF` 依赖 `NET` 的原因。

### 4.2 `io_uring/bpf_filter.c:57(__io_uring_run_bpf_filters)` —— 顺序执行链表,零即拒绝

```c
int __io_uring_run_bpf_filters(struct io_bpf_filter __rcu **filters,
			       struct io_kiocb *req)
{
	struct io_bpf_filter *filter;
	struct io_uring_bpf_ctx bpf_ctx;
	int ret;

	/* Fast check for existence of filters outside of RCU */
	if (!rcu_access_pointer(filters[req->opcode]))
		return 0;

	guard(rcu)();
	filter = rcu_dereference(filters[req->opcode]);
	if (!filter)
		return 0;
	else if (filter == &dummy_filter)
		return -EACCES;

	io_uring_populate_bpf_ctx(&bpf_ctx, req);

	do {
		if (filter == &dummy_filter)
			return -EACCES;
		ret = bpf_prog_run_pin_on_cpu(filter->prog, &bpf_ctx);
		if (!ret)
			return -EACCES;
		filter = filter->next;
	} while (filter);
	return 0;
}
```

`filters` 是 `ctx->bpf_filters`(ring 路径)或 `restrictions->bpf_filters->filters`(任务路径),即 `io_bpf_filters->filters` 数组本身,不是 `io_bpf_filters`。先在 RCU 之外用 `rcu_access_pointer` 做一次廉价探测——绝大多数 opcode 没有过滤器,这一步让它们几乎零成本;进入 `guard(rcu)()` 后再解引用一次,`NULL`(与注册并发)返回 0 放行,`&dummy_filter` 直接 `-EACCES`。注意**所有过滤器共享同一份 `bctx`**:前一个程序看不到后一个的返回值,也没有任何可变状态(cBPF 的 `M[]` 被翻译成 eBPF 栈上的槽,`check_load_and_stores()` 保证程序先写后读,程序之间不会通过它传递状态),所以链表顺序只影响"谁先拒绝",不影响判定结果。返回值语义:0 放行、`-EACCES` 拒绝,没有其它值。外层 inline 包装 `io_uring_run_bpf_filters()`(`io_uring/bpf_filter.h:18(io_uring_run_bpf_filters)`)只多一个 `filters == NULL` 判断。

### 4.3 `io_uring/bpf_filter.c:174(io_uring_check_cbpf_filter)` —— cBPF 白名单与指令改写

```c
	for (pc = 0; pc < flen; pc++) {
		struct sock_filter *ftest = &filter[pc];
		u16 code = ftest->code;
		u32 k = ftest->k;

		switch (code) {
		case BPF_LD | BPF_W | BPF_ABS:
			ftest->code = BPF_LDX | BPF_W | BPF_ABS;
			/* 32-bit aligned and not out of bounds. */
			if (k >= sizeof(struct io_uring_bpf_ctx) || k & 3)
				return -EINVAL;
			continue;
		case BPF_LD | BPF_W | BPF_LEN:
			ftest->code = BPF_LD | BPF_IMM;
			ftest->k = sizeof(struct io_uring_bpf_ctx);
			continue;
		/* ... BPF_LDX | BPF_W | BPF_LEN 同样改写;随后是白名单:RET|K、RET|A、
		       ALU(ADD/SUB/MUL/DIV/AND/OR/XOR/LSH/RSH 的 K/X 形式、NEG)、LD/LDX|IMM、
		       TAX/TXA、LD/LDX|MEM、ST/STX、JMP|JA、JEQ/JGE/JGT/JSET 的 K/X 形式 ... */
		default:
			return -EINVAL;
		}
	}
	return 0;
```

这个函数是 `bpf_prog_create_from_user()` 的 `trans` 回调(`bpf_aux_classic_check_t`,`include/linux/filter.h:1221`),在 `bpf_check_classic()` 之后、JIT/迁移之前被调用,**原地修改**指令。三类处理:(1)`LD|W|ABS` 改成 `LDX|W|ABS`,并要求偏移 4 字节对齐且 `< sizeof(struct io_uring_bpf_ctx)`——这是唯一的"读上下文"方式,改写后由 `bpf_convert_filter()` 翻成直接加载;(2)`LD|W|LEN`/`LDX|W|LEN` 改成立即数加载 `sizeof(ctx)`,让程序能比较偏移;(3)其余只放行"纯计算"指令。被拒绝的包括 `MOD`、`LD|H/B|ABS`、所有 `IND` 变体、`LDX|B|MSH`(读 IP 头长度)——后三类在通用 cBPF 里是读 skb 的,这里一律不放行。`bpf_check_classic()` 已经保证了跳转范围与 RET 结尾,所以这里不必重复。

### 4.4 `io_uring/bpf_filter.c:314(io_bpf_filter_import)` —— 校验 `struct io_uring_bpf` 并回写 `pdu_size`

```c
	if (copy_from_user(reg, arg, sizeof(*reg)))
		return -EFAULT;
	if (reg->cmd_type != IO_URING_BPF_CMD_FILTER)
		return -EINVAL;
	/* ... cmd_flags/resv 必须为 0;opcode < IORING_OP_LAST;flags 只能含
	       IO_URING_BPF_FILTER_FLAGS;resv/resv2 全零;1 <= filter_len <= BPF_MAXINSNS ... */
	def = &io_issue_defs[array_index_nospec(reg->filter.opcode, IORING_OP_LAST)];

	ret = 0;
	if (reg->filter.pdu_size == def->filter_pdu_size)
		;						/* same size, always ok */
	else if (reg->filter.flags & IO_URING_BPF_FILTER_SZ_STRICT)
		ret = -EMSGSIZE;				/* size differs, fail in strict mode */
	else if (reg->filter.pdu_size > def->filter_pdu_size)
		ret = -EMSGSIZE;				/* userspace filter is bigger */

	reg->filter.pdu_size = def->filter_pdu_size;	/* copy back kernel filter size */
	if (copy_to_user(&arg->filter, &reg->filter, sizeof(reg->filter)))
		return -EFAULT;

	return ret;
```

输入是内核栈上的 `reg` 与用户指针。前置检查全部返回 `-EINVAL`(拷贝失败 `-EFAULT`),其中 `IO_URING_BPF_FILTER_FLAGS`(`io_uring/bpf_filter.c:311`)是 `DENY_REST | SZ_STRICT` 两位。核心是 `pdu_size` 协商:用户按自己编译时的 uAPI 头填"我以为的 PDU 大小",内核用 `def->filter_pdu_size` 比对——相等放行;不等时严格模式一律 `-EMSGSIZE`,非严格模式下只有"用户以为的更大"才失败(程序可能去读内核根本不会填的字节),用户以为的更小则允许(程序只是少看几个字段)。协商无论成败都把**内核的实际值**写回用户,用户可以据此判断兼容性;但注意返回 `-EMSGSIZE` 时同样回写了,而 `copy_to_user` 失败会把错误码改成 `-EFAULT`。用 `array_index_nospec` 是因为 `opcode` 刚从用户空间来。

### 4.5 `io_uring/bpf_filter.c:360(io_register_bpf_filter)` —— COW、插入与 `DENY_REST`

```c
	filters = res->bpf_filters;
	if (!filters) {					/* No existing filters, allocate set. */
		filters = io_new_bpf_filters();
		/* ... IS_ERR → err_prog ... */
	} else if (res->bpf_filters_cow) {
		filters = io_bpf_filter_cow(res);
		/* ... IS_ERR → err_prog ... */
		old_filters = res->bpf_filters;		/* stash; res->bpf_filters left untouched */
	}

	filter = kzalloc_obj(*filter, GFP_KERNEL_ACCOUNT);
	/* ... 失败 → err;refcount_set(&filter->refs, 1);filter->prog = prog;
	   若 old_filters 非空(COW 成功):__io_put_bpf_filters(old_filters),清 bpf_filters_cow ... */
	res->bpf_filters = filters;

	rcu_read_lock();
	spin_lock_bh(&filters->lock);
	old_filter = rcu_dereference(filters->filters[reg.filter.opcode]);
	if (old_filter)
		filter->next = old_filter;
	rcu_assign_pointer(filters->filters[reg.filter.opcode], filter);

	if (reg.filter.flags & IO_URING_BPF_FILTER_DENY_REST) {
		/* for (i = 0; i < IORING_OP_LAST; i++):跳过 reg.filter.opcode 与已有过滤器的槽,
		   rcu_assign_pointer(filters->filters[i], &dummy_filter) */
	}
	spin_unlock_bh(&filters->lock);
	rcu_read_unlock();
	return 0;
```

函数前半段(未贴)先 `io_bpf_filter_import()`,再 `bpf_prog_create_from_user(&prog, &fprog, io_uring_check_cbpf_filter, false)`(`io_uring/bpf_filter.c:377`),`fprog.filter` 来自 `filter_ptr`。锁上下文:ring 路径由 `__io_uring_register()`(`io_uring/register.c:800(__io_uring_register)`)在持有 `ctx->uring_lock` 时调用,且 `submitter_task` 非当前任务时直接 `-EEXIST`;任务路径没有显式锁,依赖"只有本任务会修改 `current->io_uring_restrict`"(创建 ring 与 fork 时的克隆也发生在本任务上下文);集合本身的修改由 `rcu_read_lock()` + `spin_lock_bh(&filters->lock)` 保护——这是 `filters->lock` 唯一的写者侧使用点,读者(`__io_uring_run_bpf_filters`、`io_bpf_filter_cow`)只用 RCU。三种集合情形:没有就 `io_new_bpf_filters()`(`io_uring/bpf_filter.c:151(io_new_bpf_filters)`,`refs = 1`);被共享就 COW 出一份私有的,旧的先存到 `old_filters` 等成功后再 put;独占就原地改。`rcu_assign_pointer` 要求写侧在 RCU 读侧内,所以外面套了 `rcu_read_lock()`。`DENY_REST` 只填**空槽**,已有过滤器的 opcode 保持原样;而新过滤器本身只挂到 `reg.filter.opcode` 一个槽。错误路径:`err:` 只 put 新分配的集合(`filters != res->bpf_filters`),`err_prog:` 销毁程序,`res->bpf_filters` 全程不动。

### 4.6 `io_uring/bpf_filter.c:267(io_bpf_filter_cow)` —— 只给首节点加引用的写时复制

```c
	rcu_read_lock();
	for (i = 0; i < IORING_OP_LAST; i++) {
		srcf = rcu_dereference(src->bpf_filters->filters[i]);
		if (!srcf) {
			continue;
		} else if (srcf == &dummy_filter) {
			rcu_assign_pointer(filters->filters[i], &dummy_filter);
			continue;
		}

		/*
		 * Getting a ref on the first node is enough, putting the
		 * filter and iterating nodes to free will stop on the first
		 * one that doesn't hit zero when dropping.
		 */
		if (!refcount_inc_not_zero(&srcf->refs))
			goto err;
		rcu_assign_pointer(filters->filters[i], srcf);
	}
	rcu_read_unlock();
	return filters;
err:
	rcu_read_unlock();
	__io_put_bpf_filters(filters);
	return ERR_PTR(-EBUSY);
```

开头(未贴)先 `io_new_bpf_filters()`。它**不复制**任何 `io_bpf_filter`,而是让新集合的每个链表头指向旧集合的链表头节点,并只给该节点 `refcount_inc_not_zero`;`dummy_filter` 直接复用静态对象。安全性来自注释里的不变量:过滤器只会插到链表头(§4.5),所以两个集合共享的尾部节点永远不会被修改,唯一会被碰到的字段是 `refs`。释放时(§3.2)从头节点开始 `refcount_dec_and_test`,第一个不归零的节点说明还有别的集合在用它,其后的节点必然也被共享,直接停。若首节点正在被释放(`inc_not_zero` 失败,说明源集合已死),整个 COW 以 `-EBUSY` 失败并回滚已取得的引用。`refcount_inc_not_zero` 要求在 RCU 读侧内调用,这就是 `rcu_read_lock()` 的用途。

### 4.7 `io_uring/register.c:242(io_register_bpf_filter_task)` —— 任务级注册,seccomp 式的权限模型

```c
	/* Similar to seccomp, disallow setting a filter if task_no_new_privs
	 * is false and we're not CAP_SYS_ADMIN. */
	if (!task_no_new_privs(current) &&
	    !ns_capable_noaudit(current_user_ns(), CAP_SYS_ADMIN))
		return -EACCES;
	if (nr_args != 1)
		return -EINVAL;

	res = current->io_uring_restrict;
	if (!res) {
		res = kzalloc_obj(*res, GFP_KERNEL_ACCOUNT);
		if (!res)
			return -ENOMEM;
	}

	ret = io_register_bpf_filter(res, arg);
	if (ret) {
		if (res != current->io_uring_restrict)
			kfree(res);
		return ret;
	}
	if (!current->io_uring_restrict)
		current->io_uring_restrict = res;
	return 0;
```

这是 `io_uring_register_blind()`(`io_uring/register.c:1079(io_uring_register_blind)`)在 `IORING_REGISTER_BPF_FILTER` 上的分派目标。与 `io_register_restrictions_task()`(`io_uring/register.c:201(io_register_restrictions_task)`)不同,它**允许**多次调用:没有 `io_restriction` 就新建一个,有就在现有的上面追加过滤器;只有新建且注册失败时才释放。权限上照抄 seccomp——要么调用者已放弃提权(`task_no_new_privs`),要么在其用户 ns 内有 `CAP_SYS_ADMIN`;ring 路径(§4.5 的直接调用)没有这个检查,只额外受 `__io_uring_register()` 开头的 `register_op` 位图审查(若 ring 或其任务设置了限制,01 篇)。注册后的集合通过 `io_ctx_restriction_clone()` 影响该任务之后创建的所有 ring,通过 `__io_uring_fork()` 影响子进程。

### 4.8 `io_uring/bpf-ops.c:183(io_install_bpf)` —— 把 ops 装到 ring 上的前置条件

```c
	if (ctx->flags & (IORING_SETUP_SQPOLL | IORING_SETUP_IOPOLL))
		return -EOPNOTSUPP;
	if (!(ctx->flags & IORING_SETUP_DEFER_TASKRUN))
		return -EOPNOTSUPP;

	if (ctx->bpf_ops)
		return -EBUSY;
	if (ops->priv)
		return -EBUSY;
	if (WARN_ON_ONCE(!ops->loop_step))
		return -EINVAL;

	ops->priv = ctx;
	ctx->bpf_ops = ops;
	ctx->loop_step = ops->loop_step;
	return 0;
```

调用者已持有 `io_bpf_ctrl_mutex` 与 `ctx->uring_lock`。四个条件都有明确理由:(1)SQPOLL 的提交者是内核线程、IOPOLL 的完成要靠提交者主动轮询收割,两者都与"由调用 `io_uring_enter()` 的任务在循环里驱动一切、靠 task_work 送回完成"的模型冲突;(2)必须 `DEFER_TASKRUN`(`include/uapi/linux/io_uring.h:209`),因为 `__io_run_loop()` 依赖 `ctx->work_list` 上的本地完成回调与 `cq_wait_nr` 的懒唤醒,而 `DEFER_TASKRUN` 在创建时已被要求隐含 `SINGLE_ISSUER`(`io_uring/io_uring.c:2937`),这才有唯一的 `submitter_task` 可供唤醒;(3)一个 ring 只能装一份 ops,一份 ops 也只能装到一个 ring(`priv` 非空说明已装在别处);(4)`loop_step` 必须存在——`bpf_io_validate()` 已在 `map_update` 时检查过,这里是 `WARN_ON_ONCE` 级别的防御。安装就是三个赋值:`ops->priv = ctx`、`ctx->bpf_ops = ops`、`ctx->loop_step = ops->loop_step`(指向 trampoline 而非 BPF 程序本体)。注意 `priv` 存的是裸 `ctx` 指针,不持 ring 文件的引用,所以 ring 销毁时必须主动 `io_unregister_bpf_ops()`。

### 4.9 `io_uring/bpf-ops.c:17(bpf_io_uring_submit_sqes)` —— 在 BPF 里提交 SQ,并隐藏 run ctx

```c
__bpf_kfunc int bpf_io_uring_submit_sqes(struct iou_ctx *loop_ctx, u32 nr)
{
	struct io_ring_ctx *ctx = io_loop_demangle_ctx(loop_ctx);
	struct bpf_run_ctx *old_run_ctx;
	int ret;

	/*
	 * The requests come from the SQ, which user space can write, so they
	 * are issued for the task and not for the BPF program. Hide the run
	 * context of the program from them. ...
	 */
	old_run_ctx = bpf_set_run_ctx(NULL);
	ret = io_submit_sqes(ctx, nr);
	bpf_reset_run_ctx(old_run_ctx);

	return ret;
}
```

`__bpf_kfunc` 把它登记为 kfunc,第一个参数类型 `struct iou_ctx *` 正是 `loop_step` 的第一个参数,verifier 因此允许程序把 `ctx` 原样传入(`btf_is_prog_ctx_type` 匹配 prog ctx 类型)。`io_loop_demangle_ctx()` 把它转回 `io_ring_ctx *`,然后直接调 `io_submit_sqes()`(`io_uring/io_uring.c:2108(io_submit_sqes)`)——这要求 `uring_lock` 已被持有,`__io_run_loop()` 在调用 `loop_step` 期间确实持有;第一个参数的类型 `struct iou_ctx *` 只有 `loop_step` 的 ctx 能匹配,所以它实际上只能从 `loop_step` 里调用。标记 `KF_SLEEPABLE`(`io_uring/bpf-ops.c:69`):`io_submit_sqes()` 可能睡眠(分配请求、打开文件等),verifier 因此要求程序以 `BPF_F_SLEEPABLE` 加载(libbpf 的 `SEC("struct_ops.s")`),否则报"program must be sleepable to call sleepable kfunc"(`kernel/bpf/verifier.c:14118`)。`bpf_set_run_ctx(NULL)`(`include/linux/bpf.h:2627(bpf_set_run_ctx)`)是这段代码的精髓:SQE 是用户写的,产生的请求应视为"任务自己发起"而非"BPF helper 发起",否则 `has_current_bpf_ctx()` 的使用者(如 `sockopt_lock_sock()`、`sockopt_capable()`)会把它当作已持锁、免能力的 BPF 调用。返回值是 `io_submit_sqes()` 实际提交的条数。同一文件里的 `bpf_io_uring_get_region()`(`io_uring/bpf-ops.c:39(bpf_io_uring_get_region)`)则相反地要求 `lockdep_assert_held(&ctx->uring_lock)`,按 `region_id` 选 `param_region/ring_region/sq_region`,`rdwr_buf_size` 超过 `io_region_size(r)`(`io_uring/memmap.h:47(io_region_size)`)返回 `NULL`,否则返回 `io_region_get_ptr(r)`(`io_uring/memmap.h:25`)。

### 4.10 `io_uring/bpf-ops.c:88(bpf_io_is_valid_access)` 与 `io_uring/bpf-ops.c:103(bpf_io_btf_struct_access)` —— verifier 回调:只许读参数、只许写一个字段

```c
static bool bpf_io_is_valid_access(int off, int size,
				    enum bpf_access_type type,
				    const struct bpf_prog *prog,
				    struct bpf_insn_access_aux *info)
{
	if (type != BPF_READ)
		return false;
	if (off < 0 || off >= sizeof(__u64) * MAX_BPF_FUNC_ARGS)
		return false;
	if (off % size != 0)
		return false;

	return btf_ctx_access(off, size, type, prog, info);
}

static int bpf_io_btf_struct_access(struct bpf_verifier_log *log,
				    const struct bpf_reg_state *reg, int off,
				    int size)
{
	const struct btf_type *t = btf_type_by_id(reg->btf, reg->btf_id);

	if (t == loop_params_type) {
		if (off + size <= offsetofend(struct iou_loop_params, cq_wait_idx))
			return SCALAR_VALUE;
	}

	return -EACCES;
}
```

`is_valid_access` 处理的是程序读"上下文"(`ctx` 在 verifier 里就是 `R1`,按字节偏移区分参数:偏移 0 是第一个参数、偏移 8 是第二个……):只允许读、偏移必须落在 `MAX_BPF_FUNC_ARGS`(`include/linux/bpf.h:983`,本树为 12)个参数范围内且对齐,然后交给通用的 `btf_ctx_access()`(`kernel/bpf/btf.c:6948(btf_ctx_access)`)按函数原型把 `R1+off` 翻译成对应参数类型的 `PTR_TO_BTF_ID`。于是 `ctx` 是 `struct iou_ctx *`、`lp` 是 `struct iou_loop_params *`,都是内核 BTF 指针。`btf_struct_access` 在程序**写** `PTR_TO_BTF_ID` 时被调用(verifier 在 `kernel/bpf/verifier.c:6131` 只对 `BPF_WRITE` 调用它):只有当目标是 `iou_loop_params` 且写区间不越过 `cq_wait_idx` 的末尾时返回 `SCALAR_VALUE`(允许直接写),其它一律 `-EACCES`;`struct iou_ctx` 因为没有成员,连进到这里的机会都没有。这两个回调加上 `get_func_proto = bpf_base_func_proto`,构成 `bpf_io_verifier_ops`(`io_uring/bpf-ops.c:117`)。顺带一提,struct_ops 程序的返回值校验:`check_return_code()` 对返回类型不是指针的 struct_ops 成员直接放行(`kernel/bpf/verifier.c:17886`),所以 `loop_step` 返回 0 或 1 都不会被 verifier 拦下,合法性由内核 `__io_run_loop()` 判断。

### 4.11 `io_uring/bpf-ops.c:134(bpf_io_init)` 等 struct_ops 回调 —— 从登记到卸载

```c
static int bpf_io_init(struct btf *btf)
{
	int ret;

	loop_params_type = io_lookup_struct_type(btf, "iou_loop_params");
	if (!loop_params_type) {
		pr_err("io_uring: Failed to locate iou_loop_params\n");
		return -EINVAL;
	}

	ret = register_btf_kfunc_id_set(BPF_PROG_TYPE_STRUCT_OPS,
					&bpf_io_uring_kfunc_set);
	/* ... 失败:pr_err 并返回 ret ... */
	return 0;
}

static int bpf_io_init_member(const struct btf_type *t,
			       const struct btf_member *member,
			       void *kdata, const void *udata)
{
	u32 moff = __btf_member_bit_offset(t, member) / 8;
	const struct io_uring_bpf_ops *uops = udata;
	struct io_uring_bpf_ops *ops = kdata;
	switch (moff) {
	case offsetof(struct io_uring_bpf_ops, ring_fd):
		ops->ring_fd = uops->ring_fd;
		return 1;
	}
	return 0;
}
```

按 struct_ops 框架的调用时机排列:

| 回调 | 何时调用 | 做什么 |
| ---- | -------- | ----- |
| `init` | 启动期 `register_bpf_struct_ops()` → `bpf_struct_ops_desc_init()`(`kernel/bpf/bpf_struct_ops.c:496`) | 在 vmlinux BTF 中按名字找 `iou_loop_params`(`io_lookup_struct_type` 用 `btf_find_by_name_kind(…, BTF_KIND_STRUCT)`,`io_uring/bpf-ops.c:124(io_lookup_struct_type)`),缓存为 `loop_params_type`;把 `bpf_io_uring_submit_sqes`/`bpf_io_uring_get_region` 两个 kfunc 登记给 `BPF_PROG_TYPE_STRUCT_OPS`。找不到类型说明没开 `DEBUG_INFO_BTF`,这是 `CONFIG_IO_URING_BPF_OPS` 依赖它的原因 |
| `init_member` | `map_update_elem` 对每个成员(`kernel/bpf/bpf_struct_ops.c:808`) | 只处理 `ring_fd`:从用户值拷到内核值,返回 1 表示"框架别管";返回 0 的 `loop_step` 交给框架按函数指针处理(校验程序类型/原型、生成 trampoline),`priv` 必须为 0 否则被框架拒绝;`bpf_io_check_member()`(`io_uring/bpf-ops.c:153(bpf_io_check_member)`)恒返回 0:没有"允许不实现"的数据成员 |
| `validate` | 所有成员处理完后(`kernel/bpf/bpf_struct_ops.c:910`) | `bpf_io_validate()`(`io_uring/bpf-ops.c:160(bpf_io_validate)`)只有一行 `return ops->loop_step ? 0 : -EINVAL;` |
| `reg` | `BPF_LINK_CREATE` → `bpf_struct_ops_link_create()`(`kernel/bpf/bpf_struct_ops.c:1481`);非 link 模式在 `map_update_elem` 末尾以 `link = NULL` 调用(`kernel/bpf/bpf_struct_ops.c:931`) | `bpf_io_reg()`(`io_uring/bpf-ops.c:203(bpf_io_reg)`):`io_uring_ctx_get_file(ring_fd, false)` 取 ring 文件(`io_uring/io_uring.c:2665(io_uring_ctx_get_file)`),在 `io_bpf_ctrl_mutex` + `uring_lock` 下 `io_install_bpf()`,`fput` 后返回;`link` 参数被忽略 |
| `unreg` | link 释放(`bpf_struct_ops_map_link_detach`,`kernel/bpf/bpf_struct_ops.c:1410`)或非 link 模式删除 | `bpf_io_unreg()`(`io_uring/bpf-ops.c:238(bpf_io_unreg)`):`io_bpf_ctrl_mutex` 下读 `ops->priv`,若非空再拿 `uring_lock` 调 `io_eject_bpf()`(`io_uring/bpf-ops.c:224(io_eject_bpf)`);ring 先死时 `priv` 已被清空,直接跳过 |
| (无对应回调) | ring 销毁 | `io_unregister_bpf_ops()`(`io_uring/bpf-ops.c:254(io_unregister_bpf_ops)`)在 `io_ring_ctx_free()` 开头被调:先在 `uring_lock` 下快速判断 `bpf_ops` 是否为空以避免无谓拿全局锁,再按 `io_bpf_ctrl_mutex` → `uring_lock` 的顺序 `io_eject_bpf()`。`io_eject_bpf()` 用 `WARN_ON_ONCE(ops->priv != ctx)` 确认是本 ring,然后清掉 `priv`、`bpf_ops`、`loop_step` 三处 |

锁序固定为 `io_bpf_ctrl_mutex` → `ctx->uring_lock`;`ctx->bpf_ops` 的写需要两把锁,读只要其中一把,`ctx->loop_step` 的无锁读只发生在 `io_has_loop_ops()` 的 `data_race` 上,`__io_run_loop()` 在持锁后重新检查。最后 `io_uring_bpf_init()`(`io_uring/bpf-ops.c:285(io_uring_bpf_init)`)用 `__initcall`(`include/linux/init.h:311`,即 `device_initcall` 级别)调用 `register_bpf_struct_ops(&bpf_ring_ops, io_uring_bpf_ops)`(`io_uring/bpf-ops.c:289`),`cfi_stubs` 指向 `io_bpf_ops_stubs`——它的 `loop_step` 桩 `io_bpf_ops__loop_step()`(`io_uring/bpf-ops.c:78(io_bpf_ops__loop_step)`)恒返回 `IOU_LOOP_STOP`,供 CFI(Control Flow Integrity,控制流完整性)签名与"未实现成员"兜底。

### 4.12 `io_uring/loop.c:37(__io_run_loop)` —— 一步、一等的循环

```c
static int __io_run_loop(struct io_ring_ctx *ctx)
{
	struct iou_loop_params lp = {};
	while (true) {
		int nr_wait, step_res;
		if (unlikely(!ctx->loop_step))
			return -EFAULT;
		step_res = ctx->loop_step(io_loop_mangle_ctx(ctx), &lp);
		if (step_res == IOU_LOOP_STOP)
			break;
		if (step_res != IOU_LOOP_CONTINUE)
			return -EINVAL;

		nr_wait = io_loop_nr_cqes(ctx, &lp);
		if (nr_wait > 0)
			io_loop_wait(ctx, &lp, nr_wait);
		else
			nr_wait = 0;

		/* task_work_pending(current):放锁 io_run_task_work() 再加锁 */
		if (unlikely(task_sigpending(current)))
			return -EINTR;
		io_run_local_work_locked(ctx, nr_wait);

		if (READ_ONCE(ctx->check_cq) & BIT(IO_CHECK_CQ_OVERFLOW_BIT))
			io_cqring_overflow_flush_locked(ctx);
	}

	return 0;
}
```

持有 `ctx->uring_lock` 进入,中途只在睡眠和跑 task_work 时放锁。`lp` 在整个循环期间是**同一个栈变量**:第一次传给程序时全零(`cq_wait_idx = 0`),程序若想在第一步之后就等待,必须在第一次调用里就写它;之后每轮都带着上一轮程序写的值,目标一旦达成(`cq.tail >= cq_wait_idx`)就不再等待,程序想继续等就必须写入新的目标。`!ctx->loop_step` 的复查对应"进入 `io_uring_enter()` 后、拿到锁前 link 被释放"的窗口,此时 `io_eject_bpf()` 已把函数指针清空,返回 `-EFAULT` 而不是调用空指针。`nr_wait` 的计算是 `__u32` 减法再转 `int`,程序给的目标下标小于当前 `cq.tail` 时得到负数,按 0 处理。`io_run_local_work_locked()` 的 `min_events = nr_wait` 让它多转几圈直到目标数量的 CQE 已投递;`check_cq` 的 overflow 位表示 CQ 环曾溢出、有 CQE 排在 `cq_overflow_list` 上,趁持锁刷新。返回值:0(程序 STOP)、`-EINVAL`(非法返回值)、`-EFAULT`(ops 被卸载)、`-EINTR`(信号挂起)。

### 4.13 `io_uring/loop.c:19(io_loop_wait)` —— 用 `cq_wait_nr` 武装的睡眠

```c
static inline int io_loop_nr_cqes(const struct io_ring_ctx *ctx,
				  const struct iou_loop_params *lp)
{
	return lp->cq_wait_idx - READ_ONCE(ctx->rings->cq.tail);
}

static inline void io_loop_wait_finish(struct io_ring_ctx *ctx)
{
	__set_current_state(TASK_RUNNING);
	atomic_set(&ctx->cq_wait_nr, IO_CQ_WAKE_INIT);
}

static void io_loop_wait(struct io_ring_ctx *ctx, struct iou_loop_params *lp,
			 unsigned nr_wait)
{
	io_cq_wait_arm(ctx, nr_wait);

	if (unlikely(io_local_work_pending(ctx) ||
		     io_loop_nr_cqes(ctx, lp) <= 0) ||
		     READ_ONCE(ctx->check_cq)) {
		io_loop_wait_finish(ctx);
		return;
	}

	mutex_unlock(&ctx->uring_lock);
	schedule();
	io_loop_wait_finish(ctx);
	mutex_lock(&ctx->uring_lock);
}
```

这是一个"先 arm 再检查再睡"的经典顺序:`io_cq_wait_arm()` 先把状态设成 `TASK_INTERRUPTIBLE` 并发布 `cq_wait_nr = nr_wait`(`atomic_set_release` + `smp_mb`),生产者在入队时看到的要么是新计数、要么能看见我们已睡下,两者配对保证不丢唤醒。随后三个"不必睡"的条件:已有本地工作待处理、目标 CQE 数已达成、`check_cq` 非零(溢出或丢弃需要处理)。否则放锁、`schedule()`、醒来恢复 `TASK_RUNNING` 并把 `cq_wait_nr` 重置为 `IO_CQ_WAKE_INIT`(-1,表示"没人在等")、重新加锁。`io_cq_wait_arm()` 的 `smp_mb()` 与 `io_uring/tw.c:199` 处注释描述的 `mpscq_push()` 的 barrier 配对。为什么用 `lp->cq_wait_idx` 而不是直接传个数?因为程序看到的是 CQ 环里的下标(`bpf_io_uring_get_region(IOU_REGION_CQ)` 读到的 `cq.tail`),让它直接写目标下标最自然,由内核换算差值。

### 4.14 `io_uring/loop.c:75(io_run_loop)` 与 `io_uring/io_uring.c:2694(io_uring_enter)` —— 入口的资格检查与分支

```c
int io_run_loop(struct io_ring_ctx *ctx)
{
	int ret;

	ret = io_uring_add_tctx_node(ctx);
	if (unlikely(ret))
		return ret;

	if (!io_allowed_run_tw(ctx))
		return -EEXIST;

	mutex_lock(&ctx->uring_lock);
	ret = __io_run_loop(ctx);
	mutex_unlock(&ctx->uring_lock);
	return ret;
}
```

`io_run_loop()` 三步:(1)`io_uring_add_tctx_node()`(`io_uring/tctx.h:26(io_uring_add_tctx_node)`)把当前任务登记为该 ring 的用户——它走 `__io_uring_add_tctx_node_from_submit()`(`io_uring/tctx.c:199(__io_uring_add_tctx_node_from_submit)`),在 `IORING_SETUP_SINGLE_ISSUER` 下非 `submitter_task` 直接 `-EEXIST`;(2)`io_allowed_run_tw()`(`io_uring/tw.h:111(io_allowed_run_tw)`)再确认 DEFER_TASKRUN 环上只有提交者可以跑 task_work;(3)持 `uring_lock` 跑循环。循环内部放锁的窗口(睡眠、task_work)期间,其它任务无法进入 `io_run_loop()`(会被第 1 步拒绝),但可以进入不要求提交者身份的路径,这正是 `io_eject_bpf()` 需要拿 `uring_lock` 的原因。调用方 `io_uring_enter()`:

```c
	if (unlikely(smp_load_acquire(&ctx->flags) & IORING_SETUP_R_DISABLED))
		goto out;

	if (io_has_loop_ops(ctx)) {
		ret = io_run_loop(ctx);
		goto out;
	}

	/* ... 常规路径:SQPOLL 分支 / io_submit_sqes / io_cqring_wait(),见 02 篇 ... */
out:
	if (!(flags & IORING_ENTER_REGISTERED_RING))
		fput(file);
	return ret;
```

`io_has_loop_ops()`(`io_uring/loop.h:20(io_has_loop_ops)`)就是 `data_race(ctx->loop_step)`:无锁、无原子读,因为 `loop_step` 只在持锁时被写,而读到旧值(尚未安装)只会让这一次调用走常规路径,读到新值后的安全性由 `__io_run_loop()` 的复查保证。顺序上 R_DISABLED 检查必须在 `io_uring_add_tctx_node()` 之前(注释说明是为了避免读到未就绪的 `submitter_task`),loop 分支放在 R_DISABLED 之后、一切常规分支之前,所以装了 loop 程序的 ring 上 `io_uring_enter()` 完全退化成"驱动 BPF 循环"的入口。

## 5. 配置与开关

| Kconfig / 开关 | 定义与依赖 | 影响 |
| -------------- | ---------- | ---- |
| `CONFIG_IO_URING_BPF` | `io_uring/Kconfig:13`,`def_bool y`,`depends on BPF`、`depends on NET` | 编译 `bpf_filter.o`(`io_uring/Makefile:27`)。关闭时:`io_register_bpf_filter()` 返回 `-EINVAL`,`io_uring_run_bpf_filters()` 恒 0,`io_put_bpf_filters()`/`io_bpf_filter_clone()` 为空(`io_uring/bpf_filter.h:27` 起的 `#else` 分支)。依赖 `NET` 是因为 `io_socket_bpf_populate()`/`io_connect_bpf_populate()` 在 `net.c`,且 opdef.c 里 CONNECT/SOCKET 的 PDU 定义包在 `#if defined(CONFIG_NET)` 内;无 `NET` 时这两个 op 的 `filter_pdu_size` 为 0,用户注册时会被 `pdu_size` 协商拒绝 |
| `CONFIG_IO_URING_BPF_OPS` | `io_uring/Kconfig:18`,`def_bool y`,`depends on IO_URING`、`BPF_SYSCALL && BPF_JIT && DEBUG_INFO_BTF` | 编译 `bpf-ops.o`(`io_uring/Makefile:28`)。关闭时 `io_unregister_bpf_ops()` 是空 inline(`io_uring/bpf-ops.h:23`),没有任何代码写 `ctx->loop_step`,`io_uring_enter()` 永远走常规路径 |
| (无)`loop.o` | `io_uring/Makefile:17`,随 `CONFIG_IO_URING` | 循环本体总是存在,只是没有生产者 |
| `CONFIG_BPF_SYSCALL` + `CONFIG_BPF_JIT` | — | `register_bpf_struct_ops()` 宏在这两者不同时成立时退化为 `({ (void *)(st_ops); 0; })`(`include/linux/bpf.h:2347`);struct_ops 的 trampoline 需要 JIT |
| `CONFIG_DEBUG_INFO_BTF` | — | `bpf_io_init()` 按名字在 BTF 中找 `iou_loop_params`,没有 BTF 时 `-EINVAL` 导致 `register_bpf_struct_ops()` 失败并 `pr_err`;值类型 `bpf_struct_ops_io_uring_bpf_ops` 与函数模型也来自 vmlinux BTF |
| cBPF 程序的执行方式 | `net.core.bpf_jit_enable`(`net/core/sysctl_net_core.c:491`) | 只影响 `bpf_prog_select_runtime()` 选 eBPF JIT 还是解释器,不影响过滤器的语义与可访问范围 |
| 加载 `loop_step` 程序 | `BPF_F_SLEEPABLE`(`kernel/bpf/syscall.c:2957`) | 非必须,但不用它就无法调用 `KF_SLEEPABLE` 的 `bpf_io_uring_submit_sqes()`,等于提交不了任何请求 |
| 目标 ring 的 setup flags | `IORING_SETUP_DEFER_TASKRUN`(隐含 `SINGLE_ISSUER`) | `io_install_bpf()` 的硬性要求;同时要求**不带** `IORING_SETUP_SQPOLL`/`IORING_SETUP_IOPOLL` |

## 6. 与其他模块的交互

### 6.1 上游:`io_uring_register(2)` 与限制框架

- `io_uring_register(2)` 的 `IORING_REGISTER_BPF_FILTER`:ring 路径(`io_uring/register.c:1019`)写 `ctx->restrictions` 并刷新 `ctx->bpf_filters`;blind 路径(`io_uring/register.c:1096`)经 `io_uring_register_blind()` 先按任务的 `register_op` 位图审查该注册 opcode 本身(01 篇),再调 `io_register_bpf_filter_task()` 写 `current->io_uring_restrict`,随 fork/创建 ring 继承。`bpf(2)`:`BPF_LINK_CREATE` → `bpf_struct_ops_link_create()` → `bpf_io_reg()`;link 释放 / map 删除 → `bpf_io_unreg()`。
- `IORING_REGISTER_BPF_FILTER` 没有时机限制:ring 随时可以注册过滤器,注册后 `WRITE_ONCE(ctx->bpf_filters, ...)` 立即对后续提交生效(正在 `io_submit_sqes()` 里的 SQE 可能已经过了检查点)。`IORING_REGISTER_RESTRICTIONS` 失败时的回滚特意保留 `bpf_filters` 与 `bpf_filters_cow`(`io_uring/register.c:186`),说明过滤器集合被视为独立于位图限制之外的实体。register 的总览与 blind 路径归 [17-io-uring-misc.md](./17-io-uring-misc.md)。

### 6.2 下游:BPF 核心、verifier 与 struct_ops 框架

- **cBPF 生命周期**:`bpf_prog_create_from_user()`(`net/core/filter.c:1431(bpf_prog_create_from_user)`)→ `bpf_prepare_filter()` → `bpf_migrate_filter()` → `bpf_prog_select_runtime()`;销毁 `bpf_prog_destroy()` → `__bpf_prog_release()`。运行 `bpf_prog_run_pin_on_cpu()` → `bpf_prog_run()`(`include/linux/filter.h:784(bpf_prog_run)`)→ `__bpf_prog_run()`(`include/linux/filter.h:756(__bpf_prog_run)`)。cBPF/eBPF 指令与迁移见 [../ebpf/01-ebpf-instruction-set.md](../ebpf/01-ebpf-instruction-set.md)。
- **verifier**:`BPF_PROG_TYPE_STRUCT_OPS` 程序的加载经过 `bpf_io_verifier_ops`;参数类型的解析(`btf_ctx_access`)、`PTR_TO_BTF_ID` 的读写规则(`check_ptr_to_btf_access`)、kfunc 参数命名约定(`rdwr_buf_size` → `KF_ARG_CONST_ALLOC_SIZE_OR_ZERO`,`kernel/bpf/verifier.c:12216`,要求编译期常量并把返回值标成 `PTR_TO_MEM` 且 `mem_size` 等于该常量,`kernel/bpf/verifier.c:14341`)、sleepable kfunc 的检查(`kernel/bpf/verifier.c:14118`)见 [../ebpf/02-ebpf-verifier.md](../ebpf/02-ebpf-verifier.md)。
- **struct_ops 框架**:`struct bpf_struct_ops`(`include/linux/bpf.h:2172`)、`register_bpf_struct_ops()`、`init_member`/`validate`/`reg`/`unreg` 的调用时机、trampoline 与 `cfi_stubs`,见 [../ebpf/10-ebpf-struct-ops.md](../ebpf/10-ebpf-struct-ops.md);BPF 总览见 [../ebpf/00-ebpf-overview.md](../ebpf/00-ebpf-overview.md)。

### 6.3 提交/完成主干与 task_work

- 过滤器位于 `io_init_req()` 之后、`trace_io_uring_submit_req()` 与链接组装之前,`io_submit_sqe()` 的其余部分归 [03-io-uring-request.md](./03-io-uring-request.md);`io_submit_sqes()` 的循环、`SQE_VALID_FLAGS`、`io_uring_enter()` 的常规分支归 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)。系统调用号、`io_uring_register(2)` 的 blind 约定(`fd = -1`)见 [../syscall/10-syscall.md](../syscall/10-syscall.md);cBPF 作为 socket 过滤器的"本行"用法与 XDP 等 BPF 网络钩子见 [../net/14-net-xdp.md](../net/14-net-xdp.md)。
- `__io_run_loop()` 依赖 DEFER_TASKRUN 的本地 task_work 机制:`ctx->work_list`、`cq_wait_nr` 懒唤醒、`io_run_local_work_locked()`,见 [15-io-uring-task-work.md](./15-io-uring-task-work.md);`io_cq_wait_arm()` 与 `io_cqring_wait()` 共用同一套 `cq_wait_nr` 约定,[13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)。
- 三个 `filter_populate` 回调分别在 [11-io-uring-net.md](./11-io-uring-net.md)(`io_socket_bpf_populate`/`io_connect_bpf_populate`)与 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md)(`io_openat_bpf_populate`)的 op 内部数据结构基础上实现;`io_issue_def` 表见 [04-io-uring-opdef.md](./04-io-uring-opdef.md)。`bpf_io_uring_get_region()` 暴露的三个区域由 mmap/区域注册机制建立(`io_create_region`/`io_region_publish`),`IORING_REGISTER_MEM_REGION` 与 `param_region` 见 [01-io-uring-setup.md](./01-io-uring-setup.md)、[17-io-uring-misc.md](./17-io-uring-misc.md)。

### 6.4 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers/files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写/splice/fsync/advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close/文件系统元数据操作/uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll/epoll/timeout/eventfd/clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel/waitid/futex/msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop(本篇) |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- `include/uapi/linux/io_uring/bpf_filter.h`:过滤器 uAPI 的注释,尤其 `connect` 字段的字节序与"未填充字段为零"的约定;`include/uapi/linux/io_uring.h:724` 对 `IORING_REGISTER_BPF_FILTER` 的一句话说明;`Documentation/bpf/classic_vs_extended.rst`:cBPF 与 eBPF 的差异,理解 `bpf_convert_filter()` 为何要迁移;`Documentation/bpf/kfuncs.rst`:kfunc 的定义宏(`__bpf_kfunc`、`BTF_KFUNCS_START`)、`KF_SLEEPABLE`/`KF_RET_NULL` 标志与参数后缀约定;`Documentation/bpf/libbpf/program_types.rst`:`struct_ops[.s]` 的 section 约定与 `BPF_F_SLEEPABLE` 的关系;`Documentation/bpf/bpf_licensing.rst`:struct_ops 程序与 kfunc 的 GPL 兼容要求。
- `kernel/bpf/bpf_struct_ops.c` 与 `include/linux/bpf.h` 中 `struct bpf_struct_ops` 的注释:各回调的调用时机;`net/core/filter.c` 中 `bpf_check_classic()`/`bpf_prepare_filter()` 的注释:cBPF 校验与迁移的设计;`kernel/seccomp.c:278(seccomp_check_filter)`:本篇过滤器的原型。内核文档站 io_uring 用户态 API `<https://docs.kernel.org/userspace-api/io_uring/index.html>`(本树未包含该目录);liburing `<git://git.kernel.org/pub/scm/linux/kernel/git/axboe/liburing.git>` 与 libbpf 的 `SEC("struct_ops.s")` 支持(由源码推断的用户态约定)。
- 相关文档:[../ebpf/00-ebpf-overview.md](../ebpf/00-ebpf-overview.md)、[../ebpf/10-ebpf-struct-ops.md](../ebpf/10-ebpf-struct-ops.md)、[../ebpf/01-ebpf-instruction-set.md](../ebpf/01-ebpf-instruction-set.md)、[../ebpf/02-ebpf-verifier.md](../ebpf/02-ebpf-verifier.md)、[../net/14-net-xdp.md](../net/14-net-xdp.md)、[../syscall/10-syscall.md](../syscall/10-syscall.md);本系列 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)、[03-io-uring-request.md](./03-io-uring-request.md)、[04-io-uring-opdef.md](./04-io-uring-opdef.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md)。
