# 01 io_uring 实例的创建、mmap 与销毁

> **对应源码**:`io_uring/io_uring.c`、`io_uring/memmap.c`、`io_uring/register.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 的"实例"是一个 `struct io_ring_ctx`:它把一块**内核与应用共享的内存**(SQ ring(提交队列环)、CQ ring(完成队列环)与 SQE(submission queue entry,提交项)数组)、一组锁与引用计数、以及与提交者任务的关系打包在一起,再以一个匿名 inode 文件(`[io_uring]`)的形式暴露给用户态 —— `io_uring_setup(2)` 返回的 fd 既可以 `mmap(2)` 出共享环,也是 `io_uring_enter(2)`/`io_uring_register(2)` 的句柄。本篇讲的就是这个对象的完整生命周期:`io_uring/io_uring.c:3246(SYSCALL_DEFINE2)` 如何从用户给出的 `struct io_uring_params` 推导出环的尺寸与内部标志、分配 `io_ring_ctx` 与页、建立文件对象;`io_uring_mmap()`(`io_uring/memmap.c`)如何把同一块 `io_mapped_region` 按不同偏移映射进用户地址空间(或在 `IORING_SETUP_NO_MMAP` 下反过来 pin 住用户自备的页);最后一个文件引用消失后 `io_uring_release()` → `io_ring_exit_work()` → `io_ring_ctx_free()` 如何取消请求、等引用归零并释放。

本文结构:§2 讲 `io_ring_ctx`、`io_rings`、`io_uring_params`、`io_mapped_region` 等结构;§3 按创建链、int_flags 推导、ring 内存来源、mmap、销毁、`io_uring_register` 框架六条线展开;§4 逐段走读关键函数;§5 列出 Kconfig/sysctl/tracepoint;§6 讲与其他模块的交互并给出本系列索引。SQ/CQ 环内各字段的语义与提交/完成交互归 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md),本篇只回答"这块内存从哪来、怎么映射、何时释放"。

```text
io_uring_setup(entries, params)                                   io_uring/io_uring.c:3246
 └─ io_uring_allowed()        sysctl io_uring_disabled/group + LSM uring_allowed   :3224
 └─ io_uring_setup()          copy_from_user(params)、resv 必须为 0                 :3207
     └─ io_uring_create(&config)                                                    :3074
         ├─ io_prepare_config()   sanitise → fill_params → rings_size → 偏移填充      :3003
         ├─ io_ring_ctx_alloc()   kzalloc、cancel_table、percpu_ref、alloc cache      :226
         ├─ int_flags 推导 / notify_method / restriction 继承 / mmgrab                :3094-3141
         ├─ io_allocate_scq_urings()  io_create_region() ×2(memmap.c)                 :2825
         ├─ io_sq_offload_create()   SQPOLL 时建 io_sq_thread(见 06 篇)             sqpoll.c:485
         ├─ copy_to_user(params)  → io_uring_get_file()  anon_inode 文件              :2890
         ├─ __io_uring_add_tctx_node()  绑定 current->io_uring(见 15 篇)             tctx.c:145
         └─ io_uring_install_fd() / io_ring_add_registered_file()                      :2874
close(fd) → io_uring_release() → io_ring_ctx_wait_and_kill() → queue_work(iou_wq)  :2542 / :2521
 └─ io_ring_exit_work():取消请求 → 等 refs 归零 → 清 tctx 节点 → io_ring_ctx_free()  :2409 / :2250
```

## 2. 关键数据结构

### 2.1 `struct io_ring_ctx`(`include/linux/io_uring_types.h:334(io_ring_ctx)`)

`io_ring_ctx` 用若干 `____cacheline_aligned_in_smp` 的匿名结构体分组,把"只读热数据"、"提交侧"、"完成侧"、"task_work 通知"分到不同缓存行。本篇只讲与创建/映射/销毁相关的字段,其余字段在表末按归属列出。

| 分组 | 字段 | 含义(本篇视角) |
| ---- | ---- | ---- |
| 只读热数据 | `flags` | 用户传入的 `IORING_SETUP_*`(`ctx->flags = p->flags`,`io_uring/io_uring.c:249`);此后唯一改动是 `io_register_enable_rings()` 用 `smp_store_release()` 清掉 `IORING_SETUP_R_DISABLED` |
| | `int_flags` | 内部状态位 `IO_RING_F_*`(`include/linux/io_uring_types.h:313`),创建时推导,见 §3.2 |
| | `submitter_task` | `IORING_SETUP_SINGLE_ISSUER` 的唯一提交者(持 `task_struct` 引用);创建时或 `IORING_REGISTER_ENABLE_RINGS` 时设置,`io_ring_ctx_free()` 时 `put_task_struct()` |
| | `rings` | 共享环 `struct io_rings` 的**内核虚拟地址**(`ring_region` 的 `ptr`);resize 期间短暂为 NULL |
| | `refs` | `percpu_ref`,ctx 的生命线:`percpu_ref_kill()` 之后归零触发 `io_ring_ctx_ref_free()` |
| | `notify_method` / `clockid` / `clock_offset` | `TWA_SIGNAL` 或 `TWA_SIGNAL_NO_IPI`(15 篇);默认 `CLOCK_MONOTONIC`,`IORING_REGISTER_CLOCK` 可改为 `BOOTTIME`(13 篇) |
| 提交侧 | `uring_lock` | ctx 的"大锁":提交路径、整个 `__io_uring_register()`、resize 都持有它;`io_ring_ctx_free()` 的注销也在它下面 |
| | `sq_sqes` / `sq_array` | SQE 数组的内核地址(`sq_region`);`sq_array` 指向 `rings + layout.sq_array_offset`,`IORING_SETUP_NO_SQARRAY` 时保持 NULL |
| | `sq_entries` / `cq_entries` | 2 的幂的环深度;`io_allocate_scq_urings()` 写入,resize 时更新 |
| task_work 通知 | `rings_rcu` | `rings` 的 RCU 副本:读者要么持 `uring_lock`/`completion_lock`(`io_get_rings()`,`io_uring/io_uring.h:147`),要么在 `rcu_read_lock()` 下(`io_ctx_mark_taskrun()`,`io_uring/tw.c:140`);resize 用 `rcu_assign_pointer()` 换新、`synchronize_rcu_expedited()` 等旧读者退出 |
| 退出 | `exit_work` / `rcu` / `ref_comp` | `exit_work` 挂到 `iou_wq` 上执行 `io_ring_exit_work()`;`ref_comp` 由 `io_ring_ctx_ref_free()` 完成;`rcu` 供 `kfree_rcu(ctx, rcu)` |
| | `tctx_list` / `tctx_lock` | 使用过本 ctx 的任务节点(`struct io_tctx_node`),退出时逐个投递 task_work 清理(15 篇);`tctx_lock` 嵌套在 `uring_lock` 之内 |
| 资源计数 | `user` / `mm_account` | `user` 仅在无 `CAP_IPC_LOCK` 时取 `current_user()`,用于注册缓冲区的 `RLIMIT_MEMLOCK` 记账(07 篇);`mm_account` 是 `mmgrab(current->mm)` 的结果,**只用于进程退出后仍能 unaccount**(注释明言"It's not used for anything else") |
| | `pers_next` / `personalities` | 注册的 `cred`(personality(凭证身份)),xarray 下标从 1 起(`XA_FLAGS_ALLOC1`) |
| | `restrictions` / `bpf_filters` | 操作码/注册命令限制与 BPF 过滤器缓存(§4.13、16 篇) |
| 映射 | `mmap_lock` | 保护 resize 与 mmap 的竞争;`io_uring_mmap()`、`io_region_publish()`、`io_register_resize_rings()` 的交换段都持它 |
| | `ring_region` / `sq_region` / `param_region` | 三个 `struct io_mapped_region`:`struct io_rings` + sq_array、SQE 数组、注册的参数/等待区(`IORING_REGISTER_MEM_REGION`) |
| | `poll_wq` / `poll_wq_task_work` | `poll()`/epoll 用的等待队列;`IO_RING_F_TASK_COMPLETE` 环延迟到首次 poll 才激活(`io_activate_pollwq()`) |
| | `sq_data` / `sq_creds` / `sqd_list`、`cancel_table`、`hash_map` | SQPOLL 线程与凭证(06 篇,`io_ring_ctx_free()` 先调 `io_sq_thread_finish()` 脱离);取消哈希表(桶数 = 2^clamp(ilog2(cq_entries) − 5, 1, 8),14 篇);io-wq 哈希写串行化(05 篇) |

其余字段一笔带过:`cached_sq_head`、`submit_state`、`iopoll_list`、`work_head`/`work_list`、`cqe_cached`/`cqe_sentinel`/`cached_cq_tail`、`check_cq`、`cq_wait`、`cq_overflow_list`、`completion_lock`、`cq_wait_arg`/`cq_wait_size` → 02 篇;`file_table`/`buf_table`/`node_cache`/`imu_cache`/`hpage_acct` → 07 篇;`io_bl_xa` → 08 篇;`timeout_lock`/`timeout_list`/`ltimeout_list`/`waitid_list`/`futex_list`/`futex_cache` → 13/14 篇;`apoll_cache`/`netmsg_cache`/`rw_cache`/`cmd_cache`/`nr_req_allocated` → 03 篇;`defer_list`/`drain_req`/`nr_drained` → 02 篇;`zcrx_ctxs` → 12 篇;`napi_*` → 06 篇;`bpf_ops`、`loop_step` → 16 篇;`iowq_limits`、`file_alloc_start/end` → 05/07 篇;`io_ev_fd` → 13 篇。

### 2.2 共享环 `struct io_rings` 与布局 `struct io_rings_layout`

`struct io_rings`(`include/linux/io_uring_types.h:193(io_rings)`)是内核与用户态**共同看到的内存**,字段偏移通过 `struct io_uring_params` 的 `sq_off`/`cq_off` 发布。7.3.9 把"尺寸计算"从分配代码里抽成了 `rings_size()` 与 `struct io_rings_layout`(`io_uring/io_uring.h:22(io_rings_layout)`),这样 `io_uring_setup()` 与 `IORING_REGISTER_RESIZE_RINGS` 可以复用同一套算法:

```text
ring_region(一个 io_mapped_region;mmap 偏移 IORING_OFF_SQ_RING=0 与 IORING_OFF_CQ_RING=0x8000000 指向它)
 ├─ 0                     struct io_rings { sq, cq, sq_ring_mask, cq_ring_mask, sq_ring_entries,
 │                                  cq_ring_entries, sq_dropped, sq_flags, cq_flags, cq_overflow }
 ├─ cqes[cq_entries]      ____cacheline_aligned_in_smp;IORING_SETUP_CQE32 时整体 ×2
 │   ... SMP_CACHE_BYTES 对齐(CONFIG_SMP)
 ├─ layout.sq_array_offset   u32 sq_array[sq_entries](未设 IORING_SETUP_NO_SQARRAY 时才有);区域大小 = PAGE_ALIGN(layout.rings_size)
sq_region(另一个 io_mapped_region;mmap 偏移 IORING_OFF_SQES=0x10000000)
 └─ io_uring_sqe[sq_entries]   每个 64B,IORING_SETUP_SQE128 时 128B;layout.sq_size
```

| 字段(`struct io_rings_layout`) | 含义 |
| ---- | ---- |
| `rings_size` | 头部 + `cqes`(+ 对齐)+ `sq_array` 的字节数 |
| `sq_size` | SQE 数组字节数 = `array_size(sqe_size, sq_entries)` |
| `sq_array_offset` | `sq_array` 在 `io_rings` 末尾的偏移;`NO_SQARRAY` 时为 `SIZE_MAX`(不会被解引用) |

`struct io_sqring_offsets`(`include/uapi/linux/io_uring.h:561(io_sqring_offsets)`)与 `struct io_cqring_offsets`(`include/uapi/linux/io_uring.h:580(io_cqring_offsets)`)分别给出 `head/tail/ring_mask/ring_entries/flags/dropped|array` 与 `head/tail/ring_mask/ring_entries/overflow/cqes/flags` 的 `offsetof()`,末尾各有一个 `__u64 user_addr`:输入时是 `IORING_SETUP_NO_MMAP` 下用户内存的地址,输出时内核清零(§4.2)。

### 2.3 `struct io_uring_params`(`include/uapi/linux/io_uring.h:614(io_uring_params)`)

| 字段 | 方向 | 说明 |
| ---- | ---- | ---- |
| `sq_entries` | 入/出 | 入:期望 SQ 深度(0 非法,> 32768 需 `IORING_SETUP_CLAMP`);出:向上取 2 的幂 |
| `cq_entries` | 入/出 | 仅 `IORING_SETUP_CQSIZE` 时由用户指定(须 ≥ sq_entries,≤ 65536);否则 = 2 × sq_entries |
| `flags` | 入/出 | `IORING_SETUP_*`;内核不改动用户位 |
| `sq_thread_cpu` / `sq_thread_idle` / `wq_fd` | 入 | SQPOLL 绑定的 CPU(`IORING_SETUP_SQ_AFF`)/ 空闲超时毫秒 / `IORING_SETUP_ATTACH_WQ` 要共享的 io-wq |
| `features` | 出 | `IORING_FEAT_FLAGS`(`io_uring/io_uring.h:36`),其中 `IORING_FEAT_SINGLE_MMAP` 表示 SQ/CQ 共用一块区域 |
| `resv[3]` | 入 | 必须全 0,否则 `-EINVAL` |
| `sq_off` / `cq_off` | 入/出 | §2.2 |

与创建直接相关的 `IORING_SETUP_*`(`include/uapi/linux/io_uring.h:174(IORING_SETUP_IOPOLL)` 起,全部合法集合是 `io_uring/io_uring.h:55(IORING_SETUP_FLAGS)`):`IOPOLL`、`SQPOLL`、`SQ_AFF`、`CQSIZE`、`CLAMP`、`ATTACH_WQ`、`R_DISABLED`、`SUBMIT_ALL`、`COOP_TASKRUN`、`TASKRUN_FLAG`、`SQE128`、`CQE32`、`SINGLE_ISSUER`、`DEFER_TASKRUN`、`NO_MMAP`、`REGISTERED_FD_ONLY`、`NO_SQARRAY`、`HYBRID_IOPOLL`、`CQE_MIXED`、`SQE_MIXED`、`SQ_REWIND`(`include/uapi/linux/io_uring.h:253(IORING_SETUP_SQ_REWIND)`)。它们之间的约束在 `io_uring_sanitise_params()` 中逐条检查(§4.2)。

### 2.4 `struct io_mapped_region` 与 `struct io_uring_region_desc`

| 结构 | 字段 | 含义 |
| ---- | ---- | ---- |
| `struct io_mapped_region`(`include/linux/io_uring_types.h:111(io_mapped_region)`,内核内部) | `pages` / `ptr` / `nr_pages` | `struct page *` 数组(mmap 时按页插入 VMA)/ 内核侧虚拟地址(单 folio(页簇)时是 `page_address()`,否则 `vmap()`)/ 区域页数;`io_region_is_set()` 以它非零判定"已建立" |
| | `flags` | 私有枚举(`io_uring/memmap.c:98`):`IO_REGION_F_VMAP`(需 `vunmap`)、`IO_REGION_F_USER_PROVIDED`(用户内存,`unpin_user_pages` 释放,mmap 拒绝)、`IO_REGION_F_SINGLE_REF`(复合页,数组里只引用了 head 页) |
| `struct io_uring_region_desc`(`include/uapi/linux/io_uring.h:751(io_uring_region_desc)`,uAPI) | `user_addr` / `size` / `flags` | 用户内存地址(仅 `IORING_MEM_REGION_TYPE_USER` 时有效)/ 页对齐字节数 / 目前只有 `IORING_MEM_REGION_TYPE_USER`(= 1) |
| | `id` / `mmap_offset` / `__resv[4]` | 预留须为 0 / 输入必须 0、输出为可 `mmap()` 的偏移(`io_create_region()` 回填)/ 必须全 0 |

辅助访问器都在 `io_uring/memmap.h`:`io_region_get_ptr()`(`io_uring/memmap.h:25`)、`io_region_is_set()`(`io_uring/memmap.h:30`)、`io_region_publish()`(`io_uring/memmap.h:35`,持 `mmap_lock` 整体拷贝)、`io_region_size()`(`io_uring/memmap.h:47`)。

### 2.5 `struct io_ctx_config`、`struct io_restriction` 与 `IO_RING_F_*`

- `struct io_ctx_config`(`io_uring/io_uring.h:30(io_ctx_config)`):`p`(`io_uring_params` 内核副本)+ `layout`(`io_rings_layout`)+ `uptr`(用户指针,resize 时为 NULL)。`io_uring_setup()` 与 `io_register_resize_rings()` 都先填它再调 `io_prepare_config()`。
- `struct io_restriction`(`include/linux/io_uring_types.h:272(io_restriction)`):`register_op`/`sqe_op` 两张位图(`IORING_REGISTER_LAST`/`IORING_OP_LAST` 位)、`bpf_filters`(COW 的 BPF 过滤器集合,16 篇)、`sqe_flags_allowed`/`sqe_flags_required`、`op_registered`/`reg_registered`(两类限制是否存在)。它同时存在于 `ctx->restrictions`(每 ring)与 `task_struct->io_uring_restrict`(`include/linux/sched.h:1213(io_uring_restrict)`,每任务)。
- `IO_RING_F_*`(`include/linux/io_uring_types.h:313`):本篇涉及 `IO_RING_F_TASK_COMPLETE`(`include/linux/io_uring_types.h:321`)、`IO_RING_F_LOCKLESS_CQ`(`include/linux/io_uring_types.h:322`)、`IO_RING_F_SYSCALL_IOPOLL`(`include/linux/io_uring_types.h:323`)、`IO_RING_F_POLL_ACTIVATED`(`include/linux/io_uring_types.h:324`)、`IO_RING_F_COMPAT`(`include/linux/io_uring_types.h:326`)、`IO_RING_F_OP_RESTRICTED`/`REG_RESTRICTED`(`include/linux/io_uring_types.h:315`)、`IO_RING_F_RESTRICT_INHERITED`(`include/linux/io_uring_types.h:329`),推导规则见 §3.2。

### 2.6 mmap 偏移与文件操作表

| 偏移(`vma->vm_pgoff << PAGE_SHIFT`) | 值 | 映射到的 region | 定义位置 |
| ---- | ---- | ---- | ---- |
| `IORING_OFF_SQ_RING` | `0` | `ctx->ring_region`(SQ 头部) | `include/uapi/linux/io_uring.h:551(IORING_OFF_SQ_RING)` |
| `IORING_OFF_CQ_RING` | `0x8000000` | `ctx->ring_region`(同一块,`IORING_FEAT_SINGLE_MMAP`) | `include/uapi/linux/io_uring.h:552` |
| `IORING_OFF_SQES` | `0x10000000` | `ctx->sq_region` | `include/uapi/linux/io_uring.h:553` |
| `IORING_MAP_OFF_PARAM_REGION` | `0x20000000` | `ctx->param_region` | `io_uring/memmap.h:5` |
| `IORING_MAP_OFF_ZCRX_REGION` | `0x30000000` | `io_zcrx_get_region(ctx, id)`(12 篇) | `io_uring/memmap.h:6` |
| `IORING_OFF_PBUF_RING` | `0x80000000` | `io_pbuf_get_region(ctx, id)`(08 篇) | `include/uapi/linux/io_uring.h:554` |
| `IORING_OFF_MMAP_MASK` | `0xf8000000` | 取高 5 位区分类型,低位携带 id | `include/uapi/linux/io_uring.h:556` |

`io_uring_fops`(`io_uring/io_uring.c:2807(io_uring_fops)`):`.release = io_uring_release`、`.mmap = io_uring_mmap`、`.get_unmapped_area = io_uring_get_unmapped_area`、`.poll = io_uring_poll`(`io_uring/io_uring.c:2344`,细节归 17 篇)、`.show_fdinfo = io_uring_show_fdinfo`(`io_uring/fdinfo.c:265`,17 篇);无 MMU 时还有 `.mmap_capabilities = io_uring_nommu_mmap_capabilities`。`io_is_uring_fops()`(`io_uring/io_uring.c:2820(io_is_uring_fops)`)用 `file->f_op == &io_uring_fops` 判断"这是不是一个 ring"。

## 3. 核心流程

### 3.1 创建路径

```mermaid
flowchart TD
    A["io_uring_setup(2)<br/>io_uring_allowed(): sysctl + LSM"] --> B["io_uring_setup()<br/>copy_from_user(p), resv 必须为 0"]
    B --> C["io_prepare_config()<br/>sanitise_params → fill_params → rings_size → sq_off/cq_off"]
    C --> D["io_ring_ctx_alloc()<br/>kzalloc、cancel_table、percpu_ref、alloc cache、mmap_lock"]
    D --> E["int_flags / notify_method<br/>restriction 继承、mmgrab(current->mm)"]
    E --> F["io_allocate_scq_urings()<br/>io_create_region(ring_region) + io_create_region(sq_region)"]
    F --> G["io_sq_offload_create()<br/>SQPOLL: io_sq_data / create_io_thread"]
    G --> H["copy_to_user(p) → p->features = IORING_FEAT_FLAGS"]
    H --> I["io_uring_get_file()<br/>anon_inode_create_getfile()"]
    I --> J["__io_uring_add_tctx_node()<br/>current->io_uring 绑定"]
    J --> K["io_uring_install_fd()<br/>或 REGISTERED_FD_ONLY: registered_rings[0..15]"]
    K --> L["trace_io_uring_create()"]
    F -. 任一步失败 .-> E1["io_ring_ctx_wait_and_kill()<br/>走完整退出流程"]
```

创建分三段:**校验与推导**(不分配资源,失败直接返回错误码)、**分配**(ctx、页、SQPOLL 线程、文件,任一步失败走 `err: io_ring_ctx_wait_and_kill(ctx)` 交给退出流程异步释放)、**发布**(`copy_to_user`、tctx 绑定、fd 安装,最后一步才把 fd 暴露给用户,注释明言"so we don't risk someone having closed it before we finish setup")。

几个容易忽略的点:

1. `io_ring_ctx_alloc()` 之后 ctx 的 `refs` 活着(初始计数 1),所以 `err` 路径不能直接 `kfree`,必须 `percpu_ref_kill()` 后由 `io_ring_exit_work()` 释放 —— 创建失败与正常关闭走同一条销毁链。`copy_to_user(config->uptr, p, ...)` 在文件创建之前;`p->sq_thread_cpu`/`wq_fd` 等输入字段原样回传,只有 `sq_off.user_addr`/`cq_off.user_addr` 在非 `NO_MMAP` 时被清零。
2. `ctx->submitter_task` 只在 `SINGLE_ISSUER && !R_DISABLED` 时于创建期设置;`R_DISABLED` 环延后到 `io_register_enable_rings()`,以保证"启用前没有人能提交"。

### 3.2 `int_flags` 推导与锁模型

`io_uring_create()`(`io_uring/io_uring.c:3094` 起)根据 setup flags 推导出决定完成路径锁行为的内部位:

| 条件 | 置位 | 效果(源码依据) |
| ---- | ---- | ---- |
| `DEFER_TASKRUN && !IOPOLL` | `IO_RING_F_TASK_COMPLETE` | 所有 CQE 只由提交者任务投递;`__io_cq_lock()` 不拿 `completion_lock`(`io_uring/io_uring.c:541`);`io_lockdep_assert_cq_locked()` 改为断言 `current == submitter_task` |
| `TASK_COMPLETE || IOPOLL` | `IO_RING_F_LOCKLESS_CQ` | 投递 CQE 不需要 `completion_lock`(完成路径已串行化于 `uring_lock` 或单一任务) |
| `!TASK_COMPLETE` | `IO_RING_F_POLL_ACTIVATED` | 非 `TASK_COMPLETE` 环的 `poll_wq` 立即视为已激活;`TASK_COMPLETE` 环则延迟到第一次 `poll()` 时通过给提交者注入 task_work 激活(`io_activate_pollwq()`,`io_uring/io_uring.c:2322`)——因为它依赖"只有提交者完成任务"来做同步 |
| `IOPOLL && !SQPOLL` | `IO_RING_F_SYSCALL_IOPOLL` | `io_uring_enter(2)` 在 syscall 上下文 reap 完成事件(`io_iopoll_check()`),用户不必再 poll(02/09 篇) |
| `in_compat_syscall()` | `IO_RING_F_COMPAT` | compat(32 位用户态)调用,影响 `io_uring_sqe` 中字段的解释(`io_is_compat()`) |

与之配套的两项选择:`notify_method` 为 `SQPOLL|COOP_TASKRUN` 时取 `TWA_SIGNAL_NO_IPI`(不发 IPI(核间中断)),否则 `TWA_SIGNAL`;`ctx->user` 仅在无 `CAP_IPC_LOCK` 时取 `current_user()`(有该能力的进程注册资源不受 `RLIMIT_MEMLOCK` 限制,无需记账)。

### 3.3 ring 内存的来源与布局

`rings_size()`(`io_uring/io_uring.c:2174(rings_size)`)先算出布局:`cqes` 用 `struct_size(rings, cqes, cq_entries)`(`CQE32` 时 ×2),`CONFIG_SMP` 下对齐到 `SMP_CACHE_BYTES`,再追加 `u32 sq_array[sq_entries]`(`NO_SQARRAY` 时跳过),所有乘加用 `size_mul()`/`size_add()`/`array_size()` 防溢出,失败返回 `-EOVERFLOW`;`CQE_MIXED`/`SQE_MIXED` 要求深度 ≥ 2(混合模式下 32B CQE/128B SQE 占两格,不能环绕)。`io_allocate_scq_urings()` 用 `PAGE_ALIGN()` 后的大小建两个 region,**传入的 `user` 为 NULL**:注释写明"ring memory is not charged to RLIMIT_MEMLOCK, hence no user" —— 环内存只用 `GFP_KERNEL_ACCOUNT` 记到 memcg,不占用户锁页配额。

`io_create_region()`(`io_uring/memmap.c:215(io_create_region)`)先做参数校验(§4.7),然后:

- `user != NULL` 时 `__io_account_mem(user, nr_pages)` 计入 `user->locked_vm`(受 `RLIMIT_MEMLOCK` 限制);ring 本体与 resize 传 NULL,`IORING_REGISTER_MEM_REGION` 传 `ctx->user`。`IORING_MEM_REGION_TYPE_USER`(`IORING_SETUP_NO_MMAP` 或用户自备区域)走 `io_region_pin_pages()` → `pin_user_pages_fast(FOLL_WRITE | FOLL_LONGTERM)` 并置 `IO_REGION_F_USER_PROVIDED`:用户把地址填在 `sq_off.user_addr`/`cq_off.user_addr`,之后**不能**再对该 fd 做 `mmap`(`io_region_validate_mmap()` 对该 flag 返回 `-EINVAL`)。
- 否则 `io_region_allocate_pages()`:先试一次分配整块复合页,失败再 `alloc_pages_bulk_node()` + `alloc_page()` 兜底(§4.7)。最后 `io_region_init_ptr()` 得到内核地址;任何一步失败 `io_free_region(user, mr)` 回滚(解除 pin/释放页、`vunmap`、unaccount、`memset`)。

### 3.4 mmap 路径

```text
mmap(fd, len, prot, MAP_SHARED, offset=IORING_OFF_*)
 └─ io_uring_mmap()                             io_uring/memmap.c:326
     ├─ guard(mutex)(&ctx->mmap_lock)           排斥 resize
     ├─ io_uring_validate_mmap_request()        :302  offset & IORING_OFF_MMAP_MASK → region;必须已建立且非用户提供
     ├─ SQ_RING/CQ_RING: page_limit = ceil(len / PAGE_SIZE)   允许只映射头部几页
     └─ io_region_mmap()                        :315  vm_flags_set(VM_DONTEXPAND) + vm_insert_pages(vma, start, mr->pages, &nr)
get_unmapped_area(fd, 0, len, pgoff, flags)
 └─ io_uring_get_unmapped_area()                :352  addr 必须为 0;SHM_COLOUR 架构用内核地址做"页着色"
```

要点:`vm_insert_pages()` 要求 VMA 覆盖全部 `nr_pages`(`mm/memory.c:2653(vm_insert_pages)` 的 `range_in_vma()`),因此 SQE 数组(`page_limit = UINT_MAX`)必须整块映射,而 SQ/CQ 环可以只映射前若干页 —— 这正是 liburing 只映射 `sq_off.array + 4*sq_entries` 字节的原因。`io_uring_get_unmapped_area()` 拒绝用户指定 `addr`(避免猜出内核地址做别名映射),把 `filp` 置空、`MAP_SHARED` 后交给 `mm_get_unmapped_area()`(`mm/mmap.c:882(mm_get_unmapped_area)`,见 [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md));`SHM_COLOUR` 架构(如 parisc,`arch/parisc/include/asm/shmparam.h:21`)用内核虚拟地址做页着色。无 MMU(`!CONFIG_MMU`)时改为 `io_uring_mmap()`(`io_uring/memmap.c:419(io_uring_mmap)`):校验共享映射与长度后对每页 `get_page()`,`vm_ops->close` 时 `put_page()`;`io_uring_get_unmapped_area()`(`io_uring/memmap.c:454`)直接返回内核地址;能力由 `io_uring_nommu_mmap_capabilities()`(`io_uring/memmap.c:449`)报告 `NOMMU_MAP_DIRECT | NOMMU_MAP_READ | NOMMU_MAP_WRITE`。

### 3.5 销毁路径

```mermaid
stateDiagram-v2
    [*] --> Allocated: io_ring_ctx_alloc(): percpu_ref 活跃(计数 1)
    Allocated --> Live: fd 安装完成
    Live --> Live: IORING_REGISTER_ENABLE_RINGS(R_DISABLED → 启用)
    Live --> Dying: 最后一个 fput → io_uring_release(): percpu_ref_kill(&ctx->refs), queue_work(iou_wq, exit_work)
    Dying --> Dying: io_ring_exit_work() 循环: 杀 overflow、取消请求、取消 io-wq、释放请求缓存
    Dying --> Draining: wait_for_completion(ref_comp) 返回 0: 所有 refs 归零
    Draining --> Freeing: 逐个 tctx 节点投递 task_work(io_tctx_exit_cb)直到 tctx_list 为空;synchronize_rcu()(DEFER_TASKRUN/SQPOLL)
    Freeing --> [*]: io_ring_ctx_free(): 注销资源、释放 region、kfree_rcu(ctx)
```

- **触发**:`io_uring_release()`(`io_uring/io_uring.c:2542`)在 `fput()` 的 `->release` 中被调,先 `file->private_data = NULL`(让并发的 `io_uring_enter` 拿到 `-EBADFD`),再 `io_ring_ctx_wait_and_kill()`:持 `uring_lock` 做 `percpu_ref_kill()` 并注销全部 personality,然后**不等待**地把 `exit_work` 排到 `iou_wq`,立即返回 —— 退出是异步的。
- **等待**:`io_ring_exit_work()`(`io_uring/io_uring.c:2409`)是一个 `do { 取消; io_req_caches_free(); } while (!wait_for_completion_interruptible_timeout(&ctx->ref_comp, interval));` 循环:因为 poll I/O 的请求可能在别的 CPU 上完成并需要收割,它主动做 `io_cqring_overflow_kill()`、`io_uring_try_cancel_requests()`、SQPOLL 的 `io_wq_cancel_cb(io_cancel_ctx_cb)`、`io_req_caches_free()`(每释放一个缓存请求 `percpu_ref_put_many()` 一次)。`interval = HZ/20`,超过 `IO_URING_EXIT_WAIT_MAX`(5 分钟,`io_uring/io_uring.h:101`)后把间隔拉到 60 秒并 `WARN_ON_ONCE`。
- **tctx 清理**:refs 归零后,对 `ctx->tctx_list` 的每个节点 `task_work_add(node->task, &exit.task_work, TWA_SIGNAL)`,由目标任务的 `io_tctx_exit_cb()`(`io_uring/io_uring.c:2391`)在自己的上下文里 `io_uring_del_tctx_node()`;正在被取消的任务(`in_cancel`)由取消路径负责删除,退出线程 `schedule_timeout_idle(HZ/20)` 后重试。
- **释放**:`io_ring_ctx_free()`(§4.10)在 `uring_lock` 下注销缓冲区/文件/zcrx/eventfd、释放 alloc cache 与 `param_region`,`mmdrop(mm_account)`,`io_rings_free()` 释放两个 region,`percpu_ref_exit()`,最后 `kfree_rcu(ctx, rcu)`。

### 3.6 `io_uring_register(2)` 中与 ring 本体相关的命令

`SYSCALL_DEFINE4(io_uring_register)`(`io_uring/register.c:1102(io_uring_register)`)先剥离 `IORING_REGISTER_USE_REGISTERED_RING` 位:带该位时用 `tctx->registered_rings[]` 取文件(§4.5);`fd == -1` 走"blind"路径 `io_uring_register_blind()`(`io_uring/register.c:1079`),不需要 ring,用于任务级限制与 `IORING_REGISTER_SEND_MSG_RING`/`QUERY`;否则 `io_uring_ctx_get_file()` → `mutex_lock(&ctx->uring_lock)` → `__io_uring_register()`(`io_uring/register.c:800(__io_uring_register)`)→ `trace_io_uring_register()`。`__io_uring_register()` 开头三道闸:`percpu_ref_is_dying()` → `-ENXIO`;`submitter_task != current` → `-EEXIST`;`IO_RING_F_REG_RESTRICTED` 时 opcode 必须在 `restrictions.register_op` 位图中(`R_DISABLED` 的 ring 豁免自身注册的限制,但**不**豁免从任务继承的 `IO_RING_F_RESTRICT_INHERITED`)。完整命令表归 17 篇,本篇关心:

| 命令 | 处理函数 | 与 ring 本体的关系 |
| ---- | ---- | ---- |
| `IORING_REGISTER_ENABLE_RINGS`(12) | `io_register_enable_rings()`(`io_uring/register.c:277`) | 清 `R_DISABLED`,设置/发布 `submitter_task` |
| `IORING_REGISTER_RESTRICTIONS`(11) | `io_register_restrictions()`(`io_uring/register.c:167`) | 仅 `R_DISABLED` 的 ring 可设,写入 `ctx->restrictions` |
| `IORING_REGISTER_RESTRICTIONS_TASK`(blind) | `io_register_restrictions_task()`(`io_uring/register.c:201`) | 写入 `current->io_uring_restrict`,之后创建的 ring 自动继承 |
| `IORING_REGISTER_RESIZE_RINGS`(33) | `io_register_resize_rings()`(`io_uring/register.c:510`) | 新建两块 region、`mmap_lock + completion_lock` 下交换、释放旧的 |
| `IORING_REGISTER_MEM_REGION`(34) | `io_register_mem_region()`(`io_uring/register.c:752`) | 建立 `param_region`(可 mmap 的参数/等待区) |
| `IORING_REGISTER_PROBE`(8) | `io_probe()`(`io_uring/register.c:41`) | 查询操作码支持情况(04 篇) |
| `IORING_REGISTER_PERSONALITY`(9)/`UNREGISTER`(10) | `io_register_personality()`(`io_uring/register.c:90`)/`io_unregister_personality()`(`io_uring/register.c:76`) | `ctx->personalities` xarray 中存取 `cred` |
| `IORING_REGISTER_RING_FDS`(20)/`UNREGISTER`(21) | `io_ringfd_register()`(`io_uring/tctx.c:324`) | 把 ring fd 存入 `tctx->registered_rings[]`(15 篇) |

### 3.7 与旧版本的差异

以下"旧版"描述来自公开的 5.15/6.x 资料,**未在本树核实**;7.3.9 的现状均已对照源码:

- 创建入口重组为 `io_uring_allowed()` → `io_uring_setup()` → `io_uring_create(struct io_ctx_config *)`,旧版 `io_uring_create()` 直接接收 `entries/params/resv` 并自己算尺寸;现在尺寸计算抽成 `rings_size()` + `struct io_rings_layout`,与 `IORING_REGISTER_RESIZE_RINGS` 共用 `io_prepare_config()`。
- 内存映射抽象为 `struct io_mapped_region`(`pages`/`ptr`/`nr_pages`/`flags`)与 `io_create_region()`/`io_free_region()`,SQ/CQ、SQE、pbuf ring、zcrx、param region 全部走它;`io_uring_mmap()` 用 `vm_insert_pages()` 逐页插入并允许 SQ/CQ 环部分映射,旧资料常见的是 `remap_pfn_range()`。
- `ctx->rings` 另有 RCU 副本 `rings_rcu`(`io_get_rings()`),为 resize 服务;旧版没有 resize,也没有 `mmap_lock`。
- 新增 `IORING_SETUP_SQ_REWIND`、`CQE_MIXED`/`SQE_MIXED`、`IORING_SETUP_REGISTERED_FD_ONLY`、任务级 restriction(`current->io_uring_restrict`,fork 时由 `__io_uring_fork()` 深拷贝,`io_uring/tctx.c:416(__io_uring_fork)`)与 blind 注册(`fd == -1`)。
- `io_ring_exit_work()` 在专门的 `iou_wq`(`alloc_workqueue("iou_exit", WQ_UNBOUND, 64)`)上运行;`io_ring_ctx_wait_and_kill()` 的注释仍写着 `system_dfl_wq`,与代码不符,以代码为准。

## 4. 关键代码走读

### 4.1 `io_uring/io_uring.c:3224(io_uring_allowed)` —— sysctl 与 LSM 两道门

```c
static inline int io_uring_allowed(void)
{
	int disabled = READ_ONCE(sysctl_io_uring_disabled);
	kgid_t io_uring_group;

	if (disabled == 2)
		return -EPERM;

	if (disabled == 0 || capable(CAP_SYS_ADMIN))
		goto allowed_lsm;

	io_uring_group = make_kgid(&init_user_ns, sysctl_io_uring_group);
	if (!gid_valid(io_uring_group))
		return -EPERM;

	if (!in_group_p(io_uring_group))
		return -EPERM;

allowed_lsm:
	return security_uring_allowed();
}
```

`sysctl_io_uring_disabled`(0/1/2,`proc_dointvec_minmax`)为 2 时一律 `-EPERM`;为 1 时 `CAP_SYS_ADMIN` 直接放行,否则必须属于 `io_uring_group`(默认 −1,`gid_valid()` 为假 → 仅 root 可建)。无论哪种情况最后都过 LSM 钩子 `security_uring_allowed()`(`security/security.c:5710(security_uring_allowed)`,`include/linux/lsm_hook_defs.h:470` 的 `uring_allowed`)。`SYSCALL_DEFINE2(io_uring_setup)`(`io_uring/io_uring.c:3246`)只做 `io_uring_allowed()` → `io_uring_setup()`(`io_uring/io_uring.c:3207(io_uring_setup)`);后者 `copy_from_user()` 整个 `io_uring_params`,要求 `resv[]` 全零,把 `sq_entries = entries`、`uptr = params` 填进 `struct io_ctx_config` 后进入 `io_uring_create()`。

### 4.2 `io_uring/io_uring.c:3003(io_prepare_config)` —— 校验、尺寸与偏移填充

```c
	ret = io_uring_sanitise_params(p);
	if (ret)
		return ret;

	ret = io_uring_fill_params(p);
	if (ret)
		return ret;

	ret = rings_size(p->flags, p->sq_entries, p->cq_entries,
			 &config->layout);
	if (ret)
		return ret;

	p->sq_off.head = offsetof(struct io_rings, sq.head);
	/* ... sq_off/cq_off 其余成员同理,均为 offsetof(struct io_rings, ...) ... */
	if (!(p->flags & IORING_SETUP_NO_MMAP))
		p->sq_off.user_addr = 0;
	if (!(p->flags & IORING_SETUP_NO_SQARRAY))
		p->sq_off.array = config->layout.sq_array_offset;

	return 0;
```

三步各有明确的失败语义:`io_uring_sanitise_params()`(`io_uring/io_uring.c:2897(io_uring_sanitise_params)`)拒绝 `~IORING_SETUP_FLAGS` 的未知位以及互相矛盾的组合:`SQ_REWIND` 需 `NO_SQARRAY` 且不能 `SQPOLL`;`REGISTERED_FD_ONLY` 必须配 `NO_MMAP`(没有真 fd 就无法 mmap);`SQPOLL` 与 `COOP_TASKRUN|TASKRUN_FLAG|DEFER_TASKRUN` 互斥;`TASKRUN_FLAG` 需 `COOP_TASKRUN` 或 `DEFER_TASKRUN`;`HYBRID_IOPOLL` 需 `IOPOLL`;`DEFER_TASKRUN` 需 `SINGLE_ISSUER`;`CQE32+CQE_MIXED`、`SQE128+SQE_MIXED` 互斥。`io_uring_fill_params()`(`io_uring/io_uring.c:2959(io_uring_fill_params)`)处理深度:`sq_entries == 0` → `-EINVAL`;超过 `IORING_MAX_ENTRIES`(32768,`io_uring/io_uring.h:172`)无 `CLAMP` 则 `-EINVAL`,否则截到上限;`roundup_pow_of_two()`;`CQSIZE` 时 `cq_entries` 同样取幂并须 ≥ `sq_entries`、≤ `IORING_MAX_CQ_ENTRIES`(65536),否则 `cq_entries = 2 * sq_entries`。注意 `NO_MMAP` 时 `user_addr` 原样保留给后面 `io_allocate_scq_urings()` 使用,非 `NO_MMAP` 时输出前清零。

### 4.3 `io_uring/io_uring.c:226(io_ring_ctx_alloc)` —— ctx 骨架

```c
	ctx = kzalloc_obj(*ctx);
	if (!ctx)
		return NULL;

	hash_bits = ilog2(p->cq_entries) - 5;
	hash_bits = clamp(hash_bits, 1, 8);
	if (io_alloc_hash_table(&ctx->cancel_table, hash_bits))
		goto err;
	if (percpu_ref_init(&ctx->refs, io_ring_ctx_ref_free,
			    0, GFP_KERNEL))
		goto err;

	ctx->flags = p->flags;
	/* ... alloc cache、init_completion(&ctx->ref_comp)、personalities、uring_lock、completion_lock、
	 *     mmap_lock、kcov_handle 等初始化;返回 ctx ... */
err:
	io_free_alloc_caches(ctx);
	kvfree(ctx->cancel_table.hbs);
	/* ... xa_destroy() × 2、percpu_ref_exit()(若已 init)、kfree(ctx);return NULL ... */
```

输入是已校验的 `p`(只用 `cq_entries` 定哈希桶数、用 `flags` 初始化 `ctx->flags`),在进程上下文、无锁条件下调用。`percpu_ref_init()` 注册的释放回调 `io_ring_ctx_ref_free()`(`io_uring/io_uring.c:187(io_ring_ctx_ref_free)`)只做 `complete(&ctx->ref_comp)` —— 这是退出线程判断"所有引用已归零"的唯一信号。返回 NULL 时调用方给出 `-ENOMEM`。

### 4.4 `io_uring/io_uring.c:3074(io_uring_create)` —— 组装

```c
	ctx = io_ring_ctx_alloc(p);
	if (!ctx)
		return -ENOMEM;

	ctx->clockid = CLOCK_MONOTONIC;
	if (!(ctx->flags & IORING_SETUP_NO_SQARRAY))
		static_branch_deferred_inc(&io_key_has_sqarray);

	if ((ctx->flags & IORING_SETUP_DEFER_TASKRUN) &&
	    !(ctx->flags & IORING_SETUP_IOPOLL))
		ctx->int_flags |= IO_RING_F_TASK_COMPLETE;

	if ((ctx->int_flags & IO_RING_F_TASK_COMPLETE) ||
	    (ctx->flags & IORING_SETUP_IOPOLL))
		ctx->int_flags |= IO_RING_F_LOCKLESS_CQ;
	/* ... POLL_ACTIVATED、SYSCALL_IOPOLL、COMPAT、user、notify_method ... */
	if (current->io_uring_restrict)
		io_ctx_restriction_clone(ctx, current->io_uring_restrict);

	mmgrab(current->mm);
	ctx->mm_account = current->mm;

	/* io_allocate_scq_urings() → io_sq_offload_create() → copy_to_user(p),失败 goto err */
```

`io_key_has_sqarray` 是一个静态分支(static key),提交路径据此跳过 `sq_array` 的间接查表(`io_ring_ctx_free()` 对应 `static_branch_slow_dec_deferred()`)。`io_ctx_restriction_clone()`(`io_uring/io_uring.c:3059(io_ctx_restriction_clone)`)→ `io_restriction_clone()`(`io_uring/io_uring.c:3047`)把任务级位图、flags 与 BPF 过滤器(引用计数共享)复制进 `ctx->restrictions`,并置 `OP_RESTRICTED`/`REG_RESTRICTED`/`RESTRICT_INHERITED`。`io_sq_offload_create()`(`io_uring/sqpoll.c:485(io_sq_offload_create)`)对非 SQPOLL 环只做 `ATTACH_WQ` 的兼容性检查(`wq_fd` 无效 → `-ENXIO`,不是 io_uring 文件 → `-EINVAL`),否则 `security_uring_sqpoll()`、`io_get_sq_data()`(可 attach 到已有线程)、`create_io_thread(io_sq_thread, ...)`;细节见 06 篇。函数后半段:

```c
	/* SINGLE_ISSUER && !R_DISABLED 时:ctx->submitter_task = get_task_struct(current) */
	file = io_uring_get_file(ctx);	/* IS_ERR(file) → ret = PTR_ERR(file); goto err */

	ret = __io_uring_add_tctx_node(ctx);
	if (ret)
		goto err_fput;
	tctx = current->io_uring;

	/* Install ring fd as the very last thing, so we don't risk someone
	 * having closed it before we finish setup */
	if (p->flags & IORING_SETUP_REGISTERED_FD_ONLY)
		ret = io_ring_add_registered_file(tctx, file, 0, IO_RINGFD_REG_MAX);
	else
		ret = io_uring_install_fd(file);
	if (ret < 0)
		goto err_fput;

	trace_io_uring_create(ret, ctx, p->sq_entries, p->cq_entries, p->flags);
	return ret;
err:
	io_ring_ctx_wait_and_kill(ctx);
	return ret;
err_fput:
	fput(file);
	return ret;
```

`__io_uring_add_tctx_node()`(`io_uring/tctx.c:145(__io_uring_add_tctx_node)`)在 `current->io_uring` 为空时分配 `io_uring_task`(含 io-wq),并把 `io_tctx_node` 挂进 `ctx->tctx_list`(15 篇)。两条错误路径:`err` 没有 file,直接 `io_ring_ctx_wait_and_kill()`;`err_fput` 已有 file,`fput()` 触发 `io_uring_release()` 走同一流程。返回值就是 fd 或 `registered_rings[]` 下标(`0..15`,对应 `IO_RINGFD_REG_MAX = 16`,`include/linux/io_uring_types.h:140(IO_RINGFD_REG_MAX)`)。

### 4.5 `io_uring/io_uring.c:2825(io_allocate_scq_urings)` —— 两个 region

```c
	ctx->sq_entries = p->sq_entries;
	ctx->cq_entries = p->cq_entries;

	memset(&rd, 0, sizeof(rd));
	rd.size = PAGE_ALIGN(rl->rings_size);
	if (ctx->flags & IORING_SETUP_NO_MMAP) {
		rd.user_addr = p->cq_off.user_addr;
		rd.flags |= IORING_MEM_REGION_TYPE_USER;
	}
	/* ring memory is not charged to RLIMIT_MEMLOCK, hence no user */
	ret = io_create_region(NULL, &ctx->ring_region, &rd, IORING_OFF_CQ_RING);
	if (ret)
		return ret;
	ctx->rings = rings = io_region_get_ptr(&ctx->ring_region);
	rcu_assign_pointer(ctx->rings_rcu, rings);
	if (!(ctx->flags & IORING_SETUP_NO_SQARRAY))
		ctx->sq_array = (u32 *)((char *)rings + rl->sq_array_offset);
	/* ... 同样方式建 sq_region(NO_MMAP 时 user_addr = p->sq_off.user_addr;
	 *     失败则 io_rings_free(ctx))并设 ctx->sq_sqes;然后 memset(rings, 0, sizeof(*rings)) ... */
	WRITE_ONCE(rings->sq_ring_mask, ctx->sq_entries - 1);
	WRITE_ONCE(rings->cq_ring_mask, ctx->cq_entries - 1);
	WRITE_ONCE(rings->sq_ring_entries, ctx->sq_entries);
	WRITE_ONCE(rings->cq_ring_entries, ctx->cq_entries);
	return 0;
```
头部用 `memset` 清零后再以 `WRITE_ONCE()` 发布 mask/entries,head/tail 天然为 0。`rings_size()`(`io_uring/io_uring.c:2174(rings_size)`)的核心是 `off = struct_size(rings, cqes, cq_entries)`(`CQE32` 时 `size_mul(off, 2)`),`CONFIG_SMP` 下 `ALIGN(off, SMP_CACHE_BYTES)` 让 `sq_array` 不与 `cqes` 共享缓存行,`SQE128` 时 `sqe_size *= 2`。

### 4.6 `io_uring/io_uring.c:2890(io_uring_get_file)` / `io_uring/io_uring.c:2874(io_uring_install_fd)` / `io_uring/io_uring.c:2665(io_uring_ctx_get_file)` —— 文件对象

```c
static struct file *io_uring_get_file(struct io_ring_ctx *ctx)
{
	/* Create a new inode so that the LSM can block the creation.  */
	return anon_inode_create_getfile("[io_uring]", &io_uring_fops, ctx,
					 O_RDWR | O_CLOEXEC, NULL);
}
```

`anon_inode_create_getfile()`(`fs/anon_inodes.c:265(anon_inode_create_getfile)`)与普通 `anon_inode_getfile()` 的区别是 `make_inode = true`:为每个 ring 新建一个 `!S_PRIVATE` 的 inode 并调用 `inode_init_security_anon()` LSM 钩子,而不是复用全局单例 inode(见 [17-vfs-file.md](../vfs/17-vfs-file.md))。`ctx` 存在 `file->private_data`,`io_uring_release()` 时置 NULL。`io_uring_install_fd()`(`io_uring/io_uring.c:2874(io_uring_install_fd)`)则是 `get_unused_fd_flags(O_RDWR | O_CLOEXEC)` + `fd_install()`,从当前进程 fd 表取一个槽位。取回文件的 `io_uring_ctx_get_file(fd, registered)`:`registered` 为真时查 `tctx->registered_rings[fd]`(`fd >= IO_RINGFD_REG_MAX` → `-EINVAL`),否则 `fget(fd)`;`NULL` → `-EBADF`;不是 io_uring 文件 → `-EOPNOTSUPP`。调用者契约(注释):非注册方式取得的 file 用完要 `fput()`,注册方式不用(任务持有引用)。`io_uring_enter`、`io_uring_register`、`IORING_OP_MSG_RING` 都经它拿 ctx。`io_ring_add_registered_file()`(`io_uring/tctx.c:282(io_ring_add_registered_file)`)在 `[start, end)` 里找第一个空槽存入 file,返回下标,满则 `-EBUSY`。

### 4.7 `io_uring/memmap.c:215(io_create_region)` / `io_uring/memmap.c:136(io_region_init_ptr)` —— 建立 region

```c
	/* ... 先检查 mr 必须为空、reg->__resv 全 0 ... */
	if (reg->flags & ~IORING_MEM_REGION_TYPE_USER)
		return -EINVAL;
	/* user_addr should be set IFF it's a user memory backed region */
	if ((reg->flags & IORING_MEM_REGION_TYPE_USER) != !!reg->user_addr)
		return -EFAULT;
	if (!reg->size || reg->mmap_offset || reg->id)
		return -EINVAL;
	if ((reg->size >> PAGE_SHIFT) > INT_MAX)
		return -E2BIG;
	if ((reg->user_addr | reg->size) & ~PAGE_MASK)
		return -EINVAL;
	if (check_add_overflow(reg->user_addr, reg->size, &end))
		return -EOVERFLOW;

	nr_pages = reg->size >> PAGE_SHIFT;
	if (user) {
		ret = __io_account_mem(user, nr_pages);
		if (ret)
			return ret;
	}
	mr->nr_pages = nr_pages;
	/* io_region_pin_pages() 或 io_region_allocate_pages(),再 io_region_init_ptr();
	 * 失败则 io_free_region(user, mr) */
```

锁上下文:调用者持 `uring_lock`(`io_uring_create` 单线程、`__io_uring_register`、resize 均如此),函数自身不拿锁;`mmap_offset` 只是回填给用户、并不校验与 region 类型一致。`__io_account_mem()`(`io_uring/rsrc.c:84(__io_account_mem)`)把页数累加到 `user->locked_vm`,超过 `RLIMIT_MEMLOCK >> PAGE_SHIFT` 返回 `-ENOMEM`。页分配 `io_region_allocate_pages()`(`io_uring/memmap.c:174(io_region_allocate_pages)`)用 `gfp = GFP_KERNEL_ACCOUNT | __GFP_ZERO | __GFP_NOWARN`:先 `kvmalloc_objs()` 页指针数组,再试 `io_mem_alloc_compound()`(`io_uring/memmap.c:18(io_mem_alloc_compound)`:`get_order(size)` 一次分配整块复合页(`__GFP_COMP`,`order > MAX_PAGE_ORDER` 放弃);由于 order 向上取整,实际分配可能比 `nr_pages` 多,多出的部分在 `user` 非空时也要记账,失败则整个放弃复合页方案),成功置 `IO_REGION_F_SINGLE_REF`;否则 `alloc_pages_bulk_node()` 批量分配,不足时 `alloc_page()` 逐页兜底,仍不足则 `release_pages()` 已得页并返回 `-ENOMEM`。地址映射:

```c
	if (io_check_coalesce_buffer(mr->pages, mr->nr_pages, &ifd)) {
		if (ifd.nr_folios == 1 && !PageHighMem(mr->pages[0])) {
			mr->ptr = page_address(mr->pages[0]);
			return 0;
		}
	}
	ptr = vmap(mr->pages, mr->nr_pages, VM_MAP, PAGE_KERNEL);
	if (!ptr)
		return -ENOMEM;

	mr->ptr = ptr;
	mr->flags |= IO_REGION_F_VMAP;
	return 0;
```

单 folio 且非高端内存直接用 `page_address()`(零开销);否则 `vmap()`(见 [42-mm-vmalloc.md](../memory/42-mm-vmalloc.md))。`io_free_region()`(`io_uring/memmap.c:106(io_free_region)`)按 flags 对称释放:`USER_PROVIDED` → `unpin_user_pages()`,否则 `release_pages()`(`SINGLE_REF` 只放 1 个);`VMAP` → `vunmap()`;记账时 `SINGLE_REF` 按 `1UL << get_order(size)` 归还;最后 `memset(mr, 0)` 让 region 可复用。用户内存路径 `io_region_pin_pages()`(`io_uring/memmap.c:156(io_region_pin_pages)`)→ `io_pin_pages()`(`io_uring/memmap.c:55(io_pin_pages)`)→ `pin_user_pages_fast(FOLL_WRITE | FOLL_LONGTERM)`([48-mm-gup.md](../memory/48-mm-gup.md)),部分 pin 成功时回滚。

### 4.8 `io_uring/memmap.c:326(io_uring_mmap)` / `io_uring/memmap.c:352(io_uring_get_unmapped_area)` —— 映射到用户态

```c
	size_t sz = vma->vm_end - vma->vm_start;
	long offset = vma->vm_pgoff << PAGE_SHIFT;
	unsigned int page_limit = UINT_MAX;
	struct io_mapped_region *region;
	void *ptr;

	guard(mutex)(&ctx->mmap_lock);

	ptr = io_uring_validate_mmap_request(file, vma->vm_pgoff);
	if (IS_ERR(ptr))
		return PTR_ERR(ptr);

	/* SQ_RING/CQ_RING:page_limit = (sz + PAGE_SIZE - 1) >> PAGE_SHIFT,允许只映射头部几页 */
	region = io_mmap_get_region(ctx, vma->vm_pgoff);
	return io_region_mmap(ctx, region, vma, page_limit);
```

在 `mmap(2)` 持 `mmap_lock` 的进程上下文中运行,与 `io_register_resize_rings()` 的交换段互斥。`io_uring_validate_mmap_request()`(`io_uring/memmap.c:302(io_uring_validate_mmap_request)`)→ `io_mmap_get_region()`(`io_uring/memmap.c:264(io_mmap_get_region)`,按 §2.6 的表选 region)→ `io_region_validate_mmap()`:未建立或用户提供一律 `-EINVAL`。`io_region_mmap()`(`io_uring/memmap.c:315(io_region_mmap)`)只有两行:`vm_flags_set(vma, VM_DONTEXPAND)` 与 `vm_insert_pages(vma, vma->vm_start, mr->pages, &nr_pages)`,`nr_pages = min(mr->nr_pages, max_pages)`。返回值:0 成功,`-EINVAL` 偏移/region 不合法,`-EFAULT` VMA 放不下(`vm_insert_pages()` 的 `range_in_vma()`),或页插入错误码。

`io_uring_get_unmapped_area()` 是 `file_operations->get_unmapped_area` 回调,供 `mmap()` 在选择地址前调用:拒绝用户指定 `addr`(避免猜出内核地址做别名映射),同样在 `mmap_lock` 下校验,然后把 `filp` 置空、`flags |= MAP_SHARED`、`pgoff = 0` 后交给 `mm_get_unmapped_area()`(`mm/mmap.c:882(mm_get_unmapped_area)`,见 [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md));在 `SHM_COLOUR` 架构上改用内核虚拟地址做页着色,使用户/内核映射同一缓存颜色。

### 4.9 `io_uring/io_uring.c:2542(io_uring_release)` / `io_uring/io_uring.c:2521(io_ring_ctx_wait_and_kill)` —— 启动退出

```c
static int io_uring_release(struct inode *inode, struct file *file)
{
	struct io_ring_ctx *ctx = file->private_data;

	file->private_data = NULL;
	io_ring_ctx_wait_and_kill(ctx);
	return 0;
}

static __cold void io_ring_ctx_wait_and_kill(struct io_ring_ctx *ctx)
{
	unsigned long index;
	struct cred *creds;

	mutex_lock(&ctx->uring_lock);
	percpu_ref_kill(&ctx->refs);
	xa_for_each(&ctx->personalities, index, creds)
		io_unregister_personality(ctx, index);
	mutex_unlock(&ctx->uring_lock);

	INIT_WORK(&ctx->exit_work, io_ring_exit_work);
	queue_work(iou_wq, &ctx->exit_work);
}
```

`percpu_ref_kill()`(`include/linux/percpu-refcount.h:147(percpu_ref_kill)`)把 ref 切到死亡模式:此后 `percpu_ref_get()` 失败、`percpu_ref_tryget()` 返回假、每个 `put` 都可能触发释放回调(见 [55-percpu-sync.md](../sync/55-percpu-sync.md))。在这里持 `uring_lock` 是为了让 `__io_uring_register()`/提交路径在看到 dying 之前不会新拿引用。注销 personality 放在这里而不是 `io_ring_ctx_free()`,是为了尽早归还 `cred`。函数名里的 "wait" 已名不副实:等待发生在工作项里。

### 4.10 `io_uring/io_uring.c:2409(io_ring_exit_work)` / `io_uring/io_uring.c:2250(io_ring_ctx_free)` —— 取消、等待与释放

```c
	do {
		if (test_bit(IO_CHECK_CQ_OVERFLOW_BIT, &ctx->check_cq)) {
			mutex_lock(&ctx->uring_lock);
			io_cqring_overflow_kill(ctx);
			mutex_unlock(&ctx->uring_lock);
		}

		do {
			if (ctx->flags & IORING_SETUP_DEFER_TASKRUN)
				io_cancel_local_task_work(ctx);
			cond_resched();
		} while (io_uring_try_cancel_requests(ctx, NULL, true, false));

		/* ctx->sq_data:io_sq_thread_park(sqd) 后 io_wq_cancel_cb(tsk->io_uring->io_wq, io_cancel_ctx_cb, ctx, true) */
		io_req_caches_free(ctx);
		/* ... 超过 timeout 则 interval = HZ * 60 ... */
	} while (!wait_for_completion_interruptible_timeout(&ctx->ref_comp, interval));
```

运行在 `iou_wq` 的 kworker 上([21-workqueue.md](../sync/21-workqueue.md)、[62-kthread.md](../process/62-kthread.md)),不常驻 `uring_lock`,只在需要时拿。循环退出条件是 `wait_for_completion_interruptible_timeout()` 返回非零(完成或超时后下一轮再查);"interruptible" 的理由在注释里:kworker 不处理信号,但标记为可中断可避免 `SIGSTOP` 之类人为场景被判定为卡死任务。随后是 tctx 节点清理:持 `uring_lock + tctx_lock` 取 `tctx_list` 首节点,`list_rotate_left()` 后 `task_work_add(node->task, &exit.task_work, TWA_SIGNAL)`,放开锁等待 `exit.completion`;节点必须由目标任务在 `io_tctx_exit_cb()`(`io_uring/io_uring.c:2391`)里 `io_uring_del_tctx_node()`(`io_uring/tctx.c:218(io_uring_del_tctx_node)`),因为 `tctx->xa` 与 `tctx->last` 只能在该任务上下文安全修改;`in_cancel` 时 `schedule_timeout_idle(HZ/20)` 后重试。之后空转一对 `completion_lock`(源码无注释,**推测**是等待此刻正在该锁下投递 CQE 的路径退出),`DEFER_TASKRUN|SQPOLL` 时 `synchronize_rcu()` 与 task_work 添加路径及 `io_ctx_mark_taskrun()` 的 RCU 读侧配对,最后 `io_ring_ctx_free()`:

```c
static __cold void io_ring_ctx_free(struct io_ring_ctx *ctx)
{
	io_unregister_bpf_ops(ctx);
	io_sq_thread_finish(ctx);

	mutex_lock(&ctx->uring_lock);
	/* ... io_sqe_buffers/files_unregister、io_unregister_zcrx、io_cqring_overflow_kill、
	 *     io_eventfd_unregister、io_free_alloc_caches、io_destroy_buffers ... */
	io_free_region(ctx->user, &ctx->param_region);
	mutex_unlock(&ctx->uring_lock);
	/* ... put_cred(sq_creds);put_task_struct(submitter_task);mmdrop(mm_account);
	 *     io_rings_free(ctx);static_branch_slow_dec_deferred();percpu_ref_exit;free_uid;
	 *     io_req_caches_free;BPF 过滤器/hash_map/cancel_table/xarray 释放;kfree_rcu(ctx, rcu) ... */
}
```

顺序有讲究:先 `io_sq_thread_finish()`(`io_uring/sqpoll.c:121(io_sq_thread_finish)`)脱离 `io_sq_data`,再在 `uring_lock` 下注销所有资源 —— `param_region` 用 `ctx->user` 记账所以带 user 释放;`submitter_task`/`sq_creds`/`mm_account` 都是创建期抓的引用,这里对称归还。`io_rings_free()`(`io_uring/io_uring.c:2164(io_rings_free)`)对 `sq_region`、`ring_region` 调 `io_free_region(NULL, ...)`(与创建时一致不记账),再把 `rings`/`rings_rcu`/`sq_sqes` 置 NULL。

### 4.11 `io_uring/register.c:510(io_register_resize_rings)` —— 在线换环

前置条件:仅 `IORING_SETUP_DEFER_TASKRUN`(提交与完成都在一个任务里,才能安全交换);用户只能指定 `RESIZE_FLAGS`(`CQSIZE | CLAMP`),`COPY_FLAGS`(`NO_SQARRAY | SQE128 | CQE32 | NO_MMAP | CQE_MIXED | SQE_MIXED`)从旧环继承。流程:`io_prepare_config()` → 建新 `ring_region`、写 mask/entries、`copy_to_user()` 新 params → 建新 `sq_region` → SQPOLL 时 `io_sq_thread_park()` → 持 `mmap_lock + completion_lock` 交换:

```c
	mutex_lock(&ctx->mmap_lock);
	spin_lock(&ctx->completion_lock);
	o.rings = ctx->rings;
	ctx->rings = NULL;
	/* 同样保存 o.sq_sqes/o_sq_array 并把 ctx->sq_sqes 置 NULL */
	if (!(ctx->flags & IORING_SETUP_NO_SQARRAY))
		n_sq_array = (u32 *)((char *)n.rings + rl->sq_array_offset);

	tail = READ_ONCE(o.rings->sq.tail);
	old_head = READ_ONCE(o.rings->sq.head);
	if (tail - old_head > p->sq_entries)
		goto overflow;
	for (i = old_head; i != tail; i++) {
		/* 按新旧 mask 重映射下标,重写 sq_array,SQE_MIXED 的 128B SQE 不得环绕 */
		/* ... memcpy(&n.sq_sqes[dst], &o.sq_sqes[src], sq_size); ... */
	}
	WRITE_ONCE(n.rings->sq.head, old_head);
	WRITE_ONCE(n.rings->sq.tail, tail);
```

随后同样拷贝 CQ(`CQE32`/`CQE_MIXED` 的双格处理,放不下 `goto overflow`:恢复旧指针、`to_free = &n`、`-EOVERFLOW`),把 `cqe_cached/cqe_sentinel` 置空使缓存重填,复制 `sq_dropped/sq_flags/cq_flags/cq_overflow`,更新 `sq_entries/cq_entries`、`atomic_or(IORING_SQ_TASKRUN | IORING_SQ_NEED_WAKEUP)`(宁可让用户多进一次内核),`rcu_assign_pointer(ctx->rings_rcu, n.rings)`,用 `swap_old()` 宏把两个 region 对调、`to_free = &o`。释放旧的之后 `synchronize_rcu_expedited()`(等待 `io_ctx_mark_taskrun()` 这类 RCU 读者)、`io_register_free_rings()`(`io_uring/register.c:480(io_register_free_rings)`,同样传 NULL user)、`io_sq_thread_unpark()`。用户拿到新的 `sq_off/cq_off` 后需重新 `mmap`。

### 4.12 `io_uring/register.c:752(io_register_mem_region)` / `io_uring/register.c:277(io_register_enable_rings)` —— param region 与启用

```c
	if (io_region_is_set(&ctx->param_region))
		return -EBUSY;
	/* ... copy_from_user(reg, rd)、resv/flags 校验 ... */
	if ((reg.flags & IORING_MEM_REGION_REG_WAIT_ARG) &&
	    !(ctx->flags & IORING_SETUP_R_DISABLED))
		return -EINVAL;

	ret = io_create_region(ctx->user, &region, &rd,
			       IORING_MAP_OFF_PARAM_REGION);
	if (ret)
		return ret;
	/* copy_to_user(rd_uptr, &rd, sizeof(rd)) 失败:io_free_region(ctx->user, &region),-EFAULT */

	if (reg.flags & IORING_MEM_REGION_REG_WAIT_ARG) {
		ctx->cq_wait_arg = io_region_get_ptr(&region);
		ctx->cq_wait_size = rd.size;
	}

	io_region_publish(ctx, &region, &ctx->param_region);
	return 0;
```

与 ring 本体不同,`param_region` 用 `ctx->user` 记账(它是用户额外申请的内存)。`IORING_MEM_REGION_REG_WAIT_ARG` 把这块区域解释为 `struct io_uring_reg_wait` 数组(13 篇的注册等待参数),要求 ring 仍处于 `R_DISABLED`:注释说明是为了保证没有等待者在用它。`io_region_publish()` 在 `mmap_lock` 下整体拷贝,之后 `mmap(IORING_MAP_OFF_PARAM_REGION)` 可见。`io_register_enable_rings()` 只能启用一次(`-EBADFD`):`SINGLE_ISSUER` 时 `get_task_struct(current)` 设为 `submitter_task`,若 `poll_wq` 已有睡眠者则立刻 `io_activate_pollwq()`;然后 `smp_store_release(&ctx->flags, ctx->flags & ~IORING_SETUP_R_DISABLED)` —— 与 `io_uring_enter()` 入口处的 `smp_load_acquire(&ctx->flags) & IORING_SETUP_R_DISABLED` 配对,保证提交者看到"已启用"时一定看到 `submitter_task`;最后唤醒 SQPOLL 的等待者。注册 restrictions 的典型序列因此是:`R_DISABLED` 创建 → `IORING_REGISTER_RESTRICTIONS` → `ENABLE_RINGS`。

### 4.13 `io_uring/register.c:111(io_parse_restrictions)` / `io_uring/register.c:167(io_register_restrictions)` / `io_uring/register.c:201(io_register_restrictions_task)` —— 两级限制

```c
	for (i = 0; i < nr_args; i++) {
		switch (res[i].opcode) {
		case IORING_RESTRICTION_REGISTER_OP:
			if (res[i].register_op >= IORING_REGISTER_LAST)
				goto err;
			__set_bit(res[i].register_op, restrictions->register_op);
			restrictions->reg_registered = true;
			break;
		case IORING_RESTRICTION_SQE_OP:
			/* 同理:检查 < IORING_OP_LAST 后置 sqe_op 位,op_registered = true */
		/* SQE_FLAGS_ALLOWED / SQE_FLAGS_REQUIRED:写入 sqe_flags_allowed/required;
		 * 其他 opcode:goto err */
		}
	}
	ret = nr_args;
	if (!nr_args) {	/* nr_args == 0:全部禁止 */
		restrictions->op_registered = true;
		restrictions->reg_registered = true;
	}
```

`io_parse_restrictions()` 把用户数组解析进一个 `io_restriction`(最多 `IORING_MAX_RESTRICTIONS` 项,`memdup_user()` 一次拷入;任何一项非法整体失败)。`nr_args == 0` 是"全部禁止"的快捷方式。两个调用者决定它的落点:`io_register_restrictions()` 要求 ring 处于 `R_DISABLED`(`-EBADFD`)且未注册过(`-EBUSY`),直接写入 `ctx->restrictions`,失败时清空但保留 BPF 过滤器的 COW 状态;`io_register_restrictions_task()` 走 blind 路径,要求当前任务无限制(`-EPERM`)、`task_no_new_privs` 或所在用户 ns 的 `CAP_SYS_ADMIN`(`-EACCES`,与 seccomp 同样的规则),写入 `current->io_uring_restrict`;该指针在 fork 时由 `__io_uring_fork()` 深拷贝给子进程,在 `__put_task_struct()` → `io_uring_free()`(`kernel/fork.c:773(io_uring_free)`)→ `__io_uring_free()`(`io_uring/tctx.c:72(__io_uring_free)`)释放。检查点 `io_check_restriction()`(`io_uring/io_uring.h:221(io_check_restriction)`):`op_registered` 为假直接放行;否则 opcode 必须在 `sqe_op` 位图中、`sqe_flags` 必须包含全部 `sqe_flags_required`、且不得超出 `allowed | required`。提交路径在 `io_init_req` 里当 `IO_RING_F_OP_RESTRICTED` 置位时调用(`io_uring/io_uring.c:1877`),失败 `-EACCES`;注册命令的检查在 `__io_uring_register()` 开头;blind 的 `IORING_REGISTER_SEND_MSG_RING` 也用它审查内嵌的 SQE(`io_uring/register.c:1056`)。

`io_probe()`(`io_uring/register.c:41(io_probe)`,`IORING_REGISTER_PROBE`):`memdup_user()` 拷入 `struct io_uring_probe`(含 `nr_args` 个 `io_uring_probe_op`,上限 256),要求全零,逐个填 `ops[i].op = i`、支持的置 `IO_URING_OP_SUPPORTED`(`io_uring_op_supported()` 查 opdef 表,04 篇),`last_op = IORING_OP_LAST - 1`,再拷回。personality:`io_register_personality()`(`io_uring/register.c:90`)用 `get_current_cred()` 取当前凭证,`xa_alloc_cyclic()` 在 `0..USHRT_MAX` 内循环分配 id(`XA_FLAGS_ALLOC1` 保证从 1 开始,0 留给"默认凭证")存入 `ctx->personalities`,返回 id;`io_unregister_personality()`(`io_uring/register.c:76`)用 `xa_erase()` 取出并 `put_cred()`,不存在返回 `-EINVAL`;`io_ring_ctx_wait_and_kill()` 退出时遍历注销全部。

### 4.14 `io_uring/io_uring.c:3258(io_uring_init)` —— 子系统初始化

```c
static int __init io_uring_init(void)
{
	struct kmem_cache_args kmem_args = {
		.useroffset = offsetof(struct io_kiocb, cmd.data),
		.usersize = sizeof_field(struct io_kiocb, cmd.data),
		.freeptr_offset = offsetof(struct io_kiocb, work),
		.use_freeptr_offset = true,
	};
	/* ... 大量 BUILD_BUG_SQE_ELEM():固定 io_uring_sqe 各字段偏移 ... */

	io_uring_optable_init();

	req_cachep = kmem_cache_create("io_kiocb", sizeof(struct io_kiocb), &kmem_args,
				SLAB_HWCACHE_ALIGN | SLAB_PANIC | SLAB_ACCOUNT |
				SLAB_TYPESAFE_BY_RCU);

	iou_wq = alloc_workqueue("iou_exit", WQ_UNBOUND, 64);
	BUG_ON(!iou_wq);

#ifdef CONFIG_SYSCTL
	register_sysctl_init("kernel", kernel_io_uring_disabled_table);
#endif
	/* return 0;由 __initcall(io_uring_init) 在默认 initcall 级别注册 */
```

`req_cachep` 是所有请求对象的 slab:`SLAB_TYPESAFE_BY_RCU` 让请求可以 RCU 安全地被复用(03 篇);`useroffset/usersize` 把 `io_kiocb.cmd.data` 标记为可拷贝区域,满足 `HARDENED_USERCOPY` 对 `openat2` 直接拷入请求的检查;`freeptr_offset = offsetof(io_kiocb, work)` 把 slab 的空闲指针藏进 `work` 字段,避免对象因额外指针变大(要求该位置不与防复用检查所需字段重叠,`include/linux/slab.h:297` 的说明)。`BUILD_BUG_SQE_ELEM()` 在编译期锁死 `io_uring_sqe` 的 64 字节布局与 `uAPI` 一致。`iou_wq` 是退出工作队列(`WQ_UNBOUND`,最大活跃 64),`register_sysctl_init("kernel", ...)` 注册 `kernel.io_uring_disabled` 与 `kernel.io_uring_group`。

## 5. 配置与开关

| 项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_IO_URING` | `init/Kconfig:1965(config IO_URING)` | `bool`,`default y`,`select IO_WQ`;关闭后 `include/linux/io_uring.h` 的 `io_uring_free()/io_uring_fork()` 变为空实现,系统调用号不再注册 |
| `CONFIG_IO_WQ` | `init/Kconfig`(被 `IO_URING` 选中) | io-wq(io_uring 的工作线程池)实现,`io_uring/io-wq.c`(05 篇) |
| `CONFIG_GCOV_PROFILE_URING` | `init/Kconfig:1975(config GCOV_PROFILE_URING)`、`io_uring/Makefile:5(CONFIG_GCOV_PROFILE_URING)` | 依赖 `GCOV_KERNEL`,为 `io_uring/` 下全部对象打开 `GCOV_PROFILE`,仅用于覆盖率测试,影响性能 |
| `CONFIG_IO_URING_ZCRX` / `BPF` / `BPF_OPS` / `MOCK_FILE` | `io_uring/Kconfig` | 分别启用 `zcrx.o`(12 篇)、`bpf_filter.o`/`bpf-ops.o`(16 篇)、`mock_file.o`;不影响本篇主流程 |
| `CONFIG_MMU` | `io_uring/io_uring.c:2811` 附近的 `#ifndef CONFIG_MMU` | 决定 `io_uring_fops` 是否有 `.mmap_capabilities`,以及 `io_uring/memmap.c` 编译哪一套 `io_uring_mmap()`(§3.4) |
| `CONFIG_SMP` | `io_uring/io_uring.c:2202` 附近 | 决定 `rings_size()` 是否把 `sq_array` 对齐到 `SMP_CACHE_BYTES` |
| `CONFIG_SYSCTL` | `io_uring/io_uring.c:3365` | 决定是否注册 sysctl 表 |
| `kernel.io_uring_disabled` | `Documentation/admin-guide/sysctl/kernel.rst:496(io_uring_disabled)` | 0 允许;1 仅 `CAP_SYS_ADMIN` 或 `io_uring_group` 成员;2 全部 `-EPERM`。只影响新建,已存在的实例可继续使用 |
| `kernel.io_uring_group` | `Documentation/admin-guide/sysctl/kernel.rst:515(io_uring_group)` | `io_uring_disabled = 1` 时放行的 gid,默认 −1(仅 `CAP_SYS_ADMIN`) |
| LSM `uring_allowed` / `uring_sqpoll` | `include/linux/lsm_hook_defs.h:470`、`security/security.c:5710(security_uring_allowed)` | 创建 ring 与创建 SQPOLL 线程各一个钩子,返回非零即拒绝 |
| tracepoint `io_uring_create` | `include/trace/events/io_uring.h:27(io_uring_create)` | 字段 `fd/ctx/sq_entries/cq_entries/flags`,在 `io_uring_create()` 成功末尾触发 |
| tracepoint `io_uring_register` | `include/trace/events/io_uring.h:69` | 每次 `io_uring_register(2)` 完成后触发,含 opcode 与返回值 |

## 6. 与其他模块的交互

### 6.1 上下游关系

```text
上游(谁调用)
 ├─ 系统调用层:io_uring_setup / io_uring_register(io_uring/register.c)/ mmap(2) → io_uring_fops
 ├─ 进程退出:exit_files() → fput(ring file) → io_uring_release();__put_task_struct() → io_uring_free();fork:io_uring_fork()
本模块依赖
 ├─ mm:alloc_pages/alloc_pages_bulk_node、vmap/vunmap、pin_user_pages_fast/unpin_user_pages、vm_insert_pages、mmgrab/mmdrop
 ├─ VFS:anon_inode_create_getfile、get_unused_fd_flags/fd_install、fget/fput、poll_wait
 ├─ 同步:percpu_ref(kill/exit)、mutex(uring_lock/mmap_lock/tctx_lock)、completion、RCU(kfree_rcu/synchronize_rcu)
 ├─ 工作队列与 task_work:iou_wq(exit_work)、task_work_add(io_tctx_exit_cb、io_activate_pollwq_cb);安全/凭证:LSM 钩子、cred
下游(谁被本模块初始化)
 └─ io-wq(io_init_wq_offload → io_wq_create)、SQPOLL(io_sq_offload_create)、NAPI(io_napi_init);io_uring_poll/io_uring_show_fdinfo(17 篇)
```

### 6.2 与 epoll/poll、fdinfo 的关系

`io_uring_poll()`(`io_uring/io_uring.c:2344(io_uring_poll)`)把 `ctx->poll_wq` 挂到轮询者,并在 `IO_RING_F_TASK_COMPLETE` 环上首次被 poll 时通过 task_work 延迟激活 `poll_wq`;`IORING_FEAT_SINGLE_MMAP`、`sq_off/cq_off` 等由 `io_uring_show_fdinfo()`(`io_uring/fdinfo.c:265(io_uring_show_fdinfo)`)导出到 `/proc/<pid>/fdinfo/<fd>`。两者细节见 [17-io-uring-misc.md](./17-io-uring-misc.md) 与 [03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)。与传统 AIO(`io_setup(2)` 返回 `aio_context_t` 而非 fd、环只在内核侧)的对照见 [04-fs-aio.md](../fs/04-fs-aio.md)。

### 6.3 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁(本篇) |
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
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- `include/uapi/linux/io_uring.h`:`io_uring_params`、`io_uring_region_desc`、各 `IORING_SETUP_*`/`IORING_REGISTER_*` 的注释是 API 语义的第一手说明。
- `Documentation/admin-guide/sysctl/kernel.rst`:`io_uring_disabled`(:496 起)、`io_uring_group`(:515 起)。
- `Documentation/networking/iou-zcrx.rst`:zcrx 区域用 `io_uring_region_desc` 注册并由 `IORING_MAP_OFF_ZCRX_REGION` 映射的示例(12 篇)。
- `Documentation/filesystems/fuse/fuse-io-uring.rst`:FUSE 作为 io_uring 的另一个用户(10 篇)。
- liburing:`io_uring/io_uring.c` 文件头注释给出的用户态库 `<git://git.kernel.org/pub/scm/linux/kernel/git/axboe/liburing.git>`,其中 `io_uring_setup()` 封装展示了 `sq_off.array` 的部分映射用法。
- 内核文档站 io_uring 用户态 API `<https://docs.kernel.org/userspace-api/io_uring/index.html>`(本树未包含该目录)。
- 相关文档:[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md)、[17-io-uring-misc.md](./17-io-uring-misc.md);[04-fs-aio.md](../fs/04-fs-aio.md)、[03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)、[17-vfs-file.md](../vfs/17-vfs-file.md)、[14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)、[42-mm-vmalloc.md](../memory/42-mm-vmalloc.md)、[48-mm-gup.md](../memory/48-mm-gup.md)、[55-percpu-sync.md](../sync/55-percpu-sync.md)、[21-workqueue.md](../sync/21-workqueue.md)、[04-process.md](../process/04-process.md)、[10-syscall.md](../syscall/10-syscall.md)。
