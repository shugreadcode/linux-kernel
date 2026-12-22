# 02 SQ/CQ 环与提交/完成主干

> **对应源码**:`io_uring/io_uring.c`、`io_uring/io_uring.h`、`io_uring/wait.c`、`io_uring/wait.h`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 用一对与用户态共享内存的环形队列交换 I/O:应用把 submission queue entry(提交项,简称 SQE)写进 SQ(submission queue,提交队列),内核把 completion queue entry(完成项,简称 CQE)写进 CQ(completion queue,完成队列)。两条环的 head/tail 各由一方**独占写入**——内核写 `sq.head`/`cq.tail`,应用写 `sq.tail`/`cq.head`——因此提交与收割本身都不需要系统调用,`io_uring_enter(2)` 只负责"推动"内核消费 SQ、以及在没有足够 CQE 时睡眠等待。本篇讲这套机制的地基:`struct io_rings` 的字段与所有权(谁写哪个索引、配什么内存序)、SQE/CQE 的 64/16/32 字节布局与内核内的 `struct io_cqe` 中间表示,以及 `io_uring_enter(2)` 的三条主干——提交(`io_submit_sqes()`)、完成(`io_fill_cqe_req()` → `io_commit_cqring()` → 唤醒)与等待(`io_cqring_wait()`),再加上 CQ 溢出处理、IOPOLL 完成入口与 `IORING_ENTER_*` 扩展参数的解析。

入口是 `io_uring/io_uring.c:2694(io_uring_enter)`。环内存的来源、布局计算与 mmap 归 [01-io-uring-setup.md](./01-io-uring-setup.md);SQE 如何变成 `io_kiocb` 并发起、链接如何组装归 [03-io-uring-request.md](./03-io-uring-request.md);task_work(任务工作,延迟到任务上下文执行的回调)归 [15-io-uring-task-work.md](./15-io-uring-task-work.md);SQPOLL 与 NAPI 忙轮询归 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md);IOPOLL 的设备轮询细节归 [09-io-uring-rw.md](./09-io-uring-rw.md)。本篇结构:§2 数据结构 → §3 提交/完成/等待/溢出/IOPOLL 流程与内存序小结 → §4 逐函数走读 → §5 Kconfig 与 tracepoint(跟踪点)→ §6 模块交互与系列索引。

## 2. 关键数据结构

### 2.1 `struct io_rings`:两条环共享的头部(`include/linux/io_uring_types.h:193`)

`struct io_rings` 位于应用 mmap 的 ring 区域起点(`IORING_OFF_SQ_RING` 与 `IORING_OFF_CQ_RING` 指向同一块内存,即 `IORING_FEAT_SINGLE_MMAP`),头部之后是 `cqes[]` 柔性数组,再之后是 `sq_array`(SQ 索引数组);偏移由 `io_uring/io_uring.c:2174(rings_size)` 计算,`io_uring/io_uring.c:2825(io_allocate_scq_urings)` 把 `ctx->sq_array` 指向它(`:2851(sq_array)`)。

| 字段 | 写者 | 含义与源码依据 |
|---|---|---|
| `sq.head` / `sq.tail`(`include/linux/io_uring_types.h:181(struct io_uring)`) | 内核写 head,应用写 tail | 32 位自由计数,**不取模**,下标 = 值 `& sq_ring_mask`。内核每批提交结束在 `io_uring/io_uring.c:2052(io_commit_sqring)` 用 `smp_store_release` 发布 head;应用发布 tail 后内核用 `smp_load_acquire` 读取(`io_uring/io_uring.h:533(__io_sqring_entries)`) |
| `sq_ring_mask` / `cq_ring_mask` / `sq_ring_entries` / `cq_ring_entries` | 内核,创建时一次 | 掩码(`entries - 1`)与容量(2 的幂);CQ 默认是 SQ 的两倍(`io_uring/io_uring.c:2959(io_uring_fill_params)`) |
| `sq_dropped` | 内核 | 因 `sq_array` 索引非法而被丢弃的 SQE 计数:`io_uring/io_uring.c:2076(io_get_sqe)` 中 `WRITE_ONCE(rings->sq_dropped, ...)`(`:2085(sq_dropped)`) |
| `sq_flags`(`atomic_t`) | 内核 | `IORING_SQ_NEED_WAKEUP`(SQPOLL)、`IORING_SQ_CQ_OVERFLOW`(CQ 溢出,§3.4)、`IORING_SQ_TASKRUN`(有 task_work 待跑,15 篇);定义 `include/uapi/linux/io_uring.h:576(IORING_SQ_NEED_WAKEUP)` |
| `cq_flags` | **应用** | 仅 `IORING_CQ_EVENTFD_DISABLED`(`include/uapi/linux/io_uring.h:597(IORING_CQ_EVENTFD_DISABLED)`),由 `io_uring/eventfd.c:76(io_eventfd_signal)` 读取 |
| `cq_overflow` | 内核 | 因 CQ 满且无法分配溢出项而**丢失**的 CQE 计数,`io_uring/io_uring.c:688(io_cqring_add_overflow)` 的 `ocqe == NULL` 分支 |
| `cqes[]`(`____cacheline_aligned_in_smp`) | 内核写,应用可改写已消费的槽 | 每项 `sizeof(struct io_uring_cqe)` = 16 字节;`IORING_SETUP_CQE32` 时按 32 字节使用 |

"谁写哪个索引"决定了 §3.7 的内存序配对:

```mermaid
flowchart LR
    subgraph APP["应用(用户态)"]
        A1["填 sqes[idx]"]
        A2["sq_array[i] = idx<br/>(无 NO_SQARRAY 时)"]
        A3["发布 sq.tail<br/>smp_store_release / smp_wmb"]
        A4["读 cqes[]<br/>先 smp_load_acquire(cq.tail)"]
        A5["推进 cq.head"]
        A6["cq_flags"]
    end
    subgraph KERN["内核(io_uring)"]
        K1["smp_load_acquire(sq.tail)<br/>__io_sqring_entries()"]
        K2["READ_ONCE(sq_array[i]) / READ_ONCE(SQE 字段)<br/>io_get_sqe() / io_init_req()"]
        K3["smp_store_release(sq.head)<br/>io_commit_sqring()"]
        K4["memcpy / WRITE_ONCE 写 cqes[]<br/>io_fill_cqe_req()"]
        K5["smp_store_release(cq.tail)<br/>io_commit_cqring()"]
        K6["READ_ONCE(cq.head)<br/>io_cqring_queued()"]
        K7["sq_dropped / sq_flags / cq_overflow"]
    end
    A1 --> K2
    A2 --> K2
    A3 --> K1 --> K2
    K3 --> A2
    K6 --> K4 --> A4
    K5 --> A4 --> A5 --> K6
    A6 -.-> KERN
    K7 --> APP
```

### 2.2 SQE 与 CQE:64 字节布局与大条目模式

`struct io_uring_sqe`(`include/uapi/linux/io_uring.h:32(struct io_uring_sqe)`)固定 64 字节,`io_uring/io_uring.c:3258(io_uring_init)` 用 `BUILD_BUG_ON(sizeof(struct io_uring_sqe) != 64)` 与一组 `BUILD_BUG_SQE_ELEM(off, type, name)`(`:3276(BUILD_BUG_SQE_ELEM)`)在编译期锁定每个字段的偏移,这是 uAPI 契约的一部分:

| 偏移 | 字段 | 说明 |
|---|---|---|
| 0 / 1 / 2 | `opcode` / `flags`(`IOSQE_*`)/ `ioprio` | `IOSQE_FIXED_FILE`/`IO_DRAIN`/`IO_LINK`/`IO_HARDLINK`/`ASYNC`/`BUFFER_SELECT`/`CQE_SKIP_SUCCESS` |
| 4 | `fd` | 内核先把它暂存在 `req->cqe.fd`(`io_uring/io_uring.c:1805(io_init_req)`) |
| 8 / 16 / 24 | `off`(或 `addr2`、`cmd_op`)/ `addr`(或 `splice_off_in`)/ `len` | 偏移、缓冲区/iovec 指针、长度或 iovec 个数 |
| 28 | `op_flags` union | 各 opcode 自己的标志(`rw_flags`、`timeout_flags`、`msg_ring_flags`……) |
| 32 | `user_data` | 原样回传到 `cqe->user_data`,应用据此匹配请求 |
| 40 / 42 / 44 | `buf_index`(或 `buf_group`)/ `personality` / `splice_fd_in` 或 `file_index` 等 | 固定缓冲区索引、凭证 personality、直接描述符槽位 |
| 48 / 56 | `addr3`(或 `attr_ptr`、`optval`、`cmd[0]`)/ `attr_type_mask` | 第三地址;`cmd[0]` 起是 `URING_CMD` 的命令数据(到 64 字节处共 16 字节) |

`struct io_uring_cqe`(`include/uapi/linux/io_uring.h:500(struct io_uring_cqe)`)是 16 字节:`user_data`(0)、`res`(8,`__s32`)、`flags`(12)、`big_cqe[]`(16,柔性数组,只在 32 字节模式下存在)。`flags` 的位(`include/uapi/linux/io_uring.h:538(IORING_CQE_F_BUFFER)`):

| 标志 | 含义 |
|---|---|
| `IORING_CQE_F_BUFFER` | 高 16 位是选中的 provided buffer ID(`IORING_CQE_BUFFER_SHIFT` = 16),见 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) |
| `IORING_CQE_F_MORE` | multishot(多次完成)请求还会产生更多 CQE;不带此位的 CQE 表示请求已终结 |
| `IORING_CQE_F_SOCK_NONEMPTY` / `IORING_CQE_F_NOTIF` | socket 仍有数据可读 / 零拷贝发送的通知 CQE([11-io-uring-net.md](./11-io-uring-net.md)) |
| `IORING_CQE_F_BUF_MORE` | provided buffer 被部分消费、内核会继续使用(`IOU_PBUF_RING_INC`) |
| `IORING_CQE_F_SKIP` | 填充用的哑 CQE,应用必须忽略(§3.3) |
| `IORING_CQE_F_32`(bit 15)/ `IORING_CQE_F_TSTAMP_HW`(bit 16) | 仅 `CQE_MIXED` 环:本条是 32 字节 CQE / 发送时间戳为硬件时间戳 |

"大条目"模式由四个 setup 标志控制,它们改变内核取 SQE 与填 CQE 的步长:

| 标志 | 影响 | 内核处理 |
|---|---|---|
| `IORING_SETUP_SQE128`(`include/uapi/linux/io_uring.h:197(IORING_SETUP_SQE128)`) | SQE 128 字节,后 64 字节是 `URING_CMD128` 的命令数据(从偏移 48 起共 80 字节) | `io_get_sqe()` 中 `head <<= 1`;`rings_size()` 把 `sq_size` 翻倍 |
| `IORING_SETUP_SQE_MIXED`(`include/uapi/linux/io_uring.h:241(IORING_SETUP_SQE_MIXED)`) | 64 字节环里允许 128 字节操作码 | `io_init_req()` 的 `def->is_128` 分支(`io_uring/io_uring.c:1830(is_128)`):要求该 SQE 不是最后一个槽位,并多消费一个索引(`cached_sq_head++`) |
| `IORING_SETUP_CQE32`(`include/uapi/linux/io_uring.h:198(IORING_SETUP_CQE32)`) | 所有 CQE 32 字节,`big_cqe[0..1]` 携带 `extra1/extra2` | `io_get_cqe_overflow()` 每次前进 2 个槽、`cached_cq_tail += 2`;`rings_size()` 把 cqes 区翻倍 |
| `IORING_SETUP_CQE_MIXED`(`include/uapi/linux/io_uring.h:235(IORING_SETUP_CQE_MIXED)`) | 16 字节环里允许带 `IORING_CQE_F_32` 的 32 字节 CQE | `ctx_cqe32_flags()` 让 `io_req_set_res32()` 自动加 `IORING_CQE_F_32`;`io_cqe_cache_refill()` 在环尾只剩一个槽时先填哑 CQE |

`CQE32` 与 `CQE_MIXED`(以及 `SQE128` 与 `SQE_MIXED`)互斥,`io_uring/io_uring.c:2897(io_uring_sanitise_params)` 返回 `-EINVAL`;`rings_size()` 还要求 MIXED 环至少 2 个条目。

### 2.3 `sq_array`、`IORING_SETUP_NO_SQARRAY` 与 `SQ_REWIND`

传统模式下 SQ 环里流动的不是 SQE 本身,而是 `u32 sq_array[]`:应用在 `sq_array[sq_tail & mask]` 写入想使用的 SQE 下标,再把 `sq.tail` 加一,这样可以把长期存在的 SQE 固定在某个槽位反复提交。内核侧 `io_get_sqe()` 取 `ctx->sq_array[head & mask]`,校验 `< ctx->sq_entries`,非法则计入 `sq_dropped` 并放弃该 SQE。数组路径由静态键 `io_key_has_sqarray` 控制,只有创建时**没有** `IORING_SETUP_NO_SQARRAY`(`include/uapi/linux/io_uring.h:226(IORING_SETUP_NO_SQARRAY)`)的环才会启用(`io_uring/io_uring.c:3093(static_branch_deferred_inc)`);`NO_SQARRAY` 去掉这一层间接,SQ 下标就是 `sq.head & mask`,`rings_size()` 不再为数组留空间。`IORING_SETUP_SQ_REWIND`(`include/uapi/linux/io_uring.h:253(IORING_SETUP_SQ_REWIND)`)更进一步:内核忽略 `sq.head/tail`,每次从下标 0 开始取 `sq_entries` 个 SQE,也不发布 head(`io_commit_sqring()` 把 `cached_sq_head` 清零);它要求 `NO_SQARRAY` 且与 `SQPOLL` 互斥(`io_uring_sanitise_params()`),应用必须把 head/tail 保持在 0。

### 2.4 `struct io_cqe`:内核内的"待投递 CQE"(`include/linux/io_uring_types.h:731`)

```c
struct io_cqe {
	__u64	user_data;
	__s32	res;
	/* fd initially, then cflags for completion */
	union {
		__u32	flags;
		int	fd;
	};
};
```

它按值嵌入在每个 `struct io_kiocb` 中(`include/linux/io_uring_types.h:789(struct io_cqe)`),并伴随 `struct io_big_cqe { extra1; extra2; }`(`:841(struct io_big_cqe)`,即 `req->big_cqe`)。`union { flags; fd }` 的复用是刻意的:`io_init_req()` 先用 `req->cqe.fd` 暂存 `sqe->fd`,文件解析完成后这个字段才变成完成标志。各 opcode 的私有数据覆盖在 `struct io_cmd_data` 上,经 `io_kiocb_to_cmd(req, type)`(`include/linux/io_uring_types.h:755(io_kiocb_to_cmd)`)访问,编译期用 `io_kiocb_cmd_sz_check()` 保证不超过 56 字节。

| 函数 | 位置 | 作用 |
|---|---|---|
| `io_init_cqe()` | `io_uring/io_uring.c:866(io_init_cqe)` | 用 `user_data/res/cflags` 构造临时 `struct io_cqe`,供没有 `io_kiocb` 的 aux CQE 溢出时使用 |
| `io_req_set_res()` | `io_uring/io_uring.h:353(io_req_set_res)` | 设置 `req->cqe.res` 与 `req->cqe.flags` |
| `io_req_set_res32()` | `io_uring/io_uring.h:366(io_req_set_res32)` | 同上并写 `big_cqe.extra1/extra2`;`flags` 或上 `ctx_cqe32_flags()`(`io_uring/io_uring.h:359(ctx_cqe32_flags)`)——仅 `CQE_MIXED` 环返回 `IORING_CQE_F_32`,`CQE32` 环本来就全是 32 字节所以返回 0 |
| `req_set_fail()` | `io_uring/io_uring.h:344(req_set_fail)` | 置 `REQ_F_FAIL`;若带 `REQ_F_CQE_SKIP`,则换成 `REQ_F_SKIP_LINK_CQES`,让链接里的后续请求也不投 CQE |

### 2.5 `struct io_ring_ctx` 中与环相关的字段(`include/linux/io_uring_types.h:334`)

| 字段 | 含义与锁 |
|---|---|
| `rings` / `rings_rcu` | 共享 ring 的内核映射;`io_get_rings()`(`io_uring/io_uring.h:147(io_get_rings)`)在持 `uring_lock`/`completion_lock` 时直接读 `ctx->rings`,否则经 RCU 读 `rings_rcu` |
| `sq_array` / `sq_sqes` / `cached_sq_head` / `sq_entries` | 提交侧四件套;`cached_sq_head` 是内核私有游标,内核**不**读 `rings->sq.head` |
| `cqe_cached` / `cqe_sentinel` / `cached_cq_tail` / `cq_entries` | CQE 缓存段:`cqe_cached` 指向下一个可写槽,`cqe_sentinel` 是连续空闲区末尾,耗尽后 `io_cqe_cache_refill()` 重算;`cached_cq_tail` 是内核私有 tail,批量发布到 `rings->cq.tail` |
| `check_cq`(`unsigned long`) | 两个位:`IO_CHECK_CQ_OVERFLOW_BIT`(有溢出 CQE 待回填)与 `IO_CHECK_CQ_DROPPED_BIT`(有 CQE 已丢失,需以 `-EBADR` 告知应用),定义 `io_uring/io_uring.h:641(IO_CHECK_CQ_OVERFLOW_BIT)` |
| `cq_wait` / `cq_wait_nr` / `cq_timeouts` / `work_list` | 等待侧:`cq_wait` 是 `io_cqring_wait()` 的等待队列;`cq_wait_nr` 是 DEFER_TASKRUN 环的"懒唤醒计数"(§3.5);`cq_timeouts` 被 timeout 请求递增,让等待者醒来处理超时 |
| `completion_lock` / `cq_overflow_list` | 保护 CQ 投递的自旋锁与溢出链表;`IO_RING_F_LOCKLESS_CQ` 环在 `__io_cq_lock()` 里跳过锁 |
| `submit_state` | `struct io_submit_state`,提交批状态(§2.6) |
| `cq_wait_arg` / `cq_wait_size` / `param_region` | 注册等待区:`IORING_REGISTER_MEM_REGION` 带 `IORING_MEM_REGION_REG_WAIT_ARG` 时发布(`io_uring/register.c:752(io_register_mem_region)`),供 `IORING_ENTER_EXT_ARG_REG` 使用 |
| `int_flags` | 内部状态位 `IO_RING_F_*`(`include/linux/io_uring_types.h:321(IO_RING_F_TASK_COMPLETE)`):`TASK_COMPLETE`(CQE 只能由提交者任务投递)、`LOCKLESS_CQ`(投递无需 `completion_lock`)、`SYSCALL_IOPOLL`(IOPOLL 且非 SQPOLL,§3.6)、`POLL_ACTIVATED`、`HAS_EVFD`、`OFF_TIMEOUT_USED` 等;`io_uring/io_uring.c:3074(io_uring_create)` 在创建时按 setup 标志置位 |

### 2.6 `struct io_submit_state`(`include/linux/io_uring_types.h:291`)与 `struct io_overflow_cqe`(`:847`)

```c
struct io_submit_state {
	/* inline/task_work completion list, under ->uring_lock */
	struct io_wq_work_node	free_list;	/* 缓存的空闲 io_kiocb 栈 */
	struct io_wq_work_list	compl_reqs;	/* 待投递 CQE 的请求批 */
	struct io_submit_link	link;		/* 正在组装的链接 */
	bool			plug_started;
	bool			need_plug;
	bool			cq_flush;	/* 有人直接投了 CQE,需发布 tail */
	unsigned short		submit_nr;
	struct blk_plug		plug;
};
```

`free_list` 是 LIFO 栈(`io_uring/io_uring.h:598(io_alloc_req)` 弹出、`io_uring/io_uring.c:180(io_req_add_to_cache)` 压回);`compl_reqs` 是单链表(`io_uring/slist.h`),内联完成的请求按完成顺序挂在上面,等 `__io_submit_flush_completions()` 一次性投递。`struct io_overflow_cqe { struct list_head list; struct io_uring_cqe cqe; }` 是变长的:`io_alloc_ocqe()` 对 32 字节 CQE 多分配 16 字节存 `extra1/extra2`。

### 2.7 等待侧结构:`struct io_wait_queue`、`struct ext_arg` 与 uAPI 参数

`struct io_wait_queue`(`io_uring/io_uring.h:129(struct io_wait_queue)`)在栈上构造:`wq`(挂在 `ctx->cq_wait` 上的等待项,回调 `io_wake_function`)、`cq_tail`(**目标** tail = 等待开始时的 `cq.head + min_events`)、`cq_min_tail`(等待开始时的 `cq.tail`)、`nr_timeouts`(进入时的 `cq_timeouts` 快照)、`hit_timeout`、`min_timeout`/`timeout`(`ktime_t`)、栈上 hrtimer `t`;`CONFIG_NET_RX_BUSY_POLL` 时另有 NAPI 字段。`struct ext_arg`(`io_uring/wait.h:32`)是 `io_get_ext_arg()` 的解析结果:`argsz`、`ts`/`ts_set`、`sig`、`min_time`、`iowait`。

| uAPI | 位置 | 用途 |
|---|---|---|
| `struct io_uring_getevents_arg` | `include/uapi/linux/io_uring.h:997(struct io_uring_getevents_arg)` | `IORING_ENTER_EXT_ARG`:`sigmask`、`sigmask_sz`、`min_wait_usec`、`ts`(指向 `__kernel_timespec`,0 表示无超时) |
| `struct io_uring_reg_wait` | `include/uapi/linux/io_uring.h:984(struct io_uring_reg_wait)` | `IORING_ENTER_EXT_ARG_REG`:同样的字段但内嵌 `ts`,放在注册的 `param_region` 中,`argp` 是区内偏移;`IORING_REG_WAIT_TS` 表示 `ts` 有效 |

| `IORING_ENTER_*`(`include/uapi/linux/io_uring.h:602(IORING_ENTER_GETEVENTS)`) | 作用 |
|---|---|
| `IORING_ENTER_GETEVENTS` | 提交后等待至少 `min_complete` 个 CQE |
| `IORING_ENTER_SQ_WAKEUP` / `IORING_ENTER_SQ_WAIT` | 仅 SQPOLL:唤醒 / 等待 sq 线程(06 篇) |
| `IORING_ENTER_EXT_ARG` / `IORING_ENTER_EXT_ARG_REG` | `argp` 指向 `io_uring_getevents_arg` / 是注册等待区内的偏移 |
| `IORING_ENTER_ABS_TIMER` | `ts` 为绝对时间(经 `timens_ktime_to_host()` 转换) |
| `IORING_ENTER_REGISTERED_RING` | `fd` 是 `IORING_REGISTER_RING_FDS` 注册的索引而非真实 fd |
| `IORING_ENTER_NO_IOWAIT`(`include/uapi/linux/io_uring.h:609(IORING_ENTER_NO_IOWAIT)`) | 等待时不要把当前任务标成 `in_iowait`(cpufreq 的 IO 等待判定),对应特性位 `IORING_FEAT_NO_IOWAIT` |

## 3. 核心流程

### 3.1 `io_uring_enter(2)` 总览

```mermaid
flowchart TD
    E["io_uring_enter(fd, to_submit, min_complete, flags, argp, argsz)"] --> V["flags / file / R_DISABLED 检查<br/>-EINVAL / -EBADFD"]
    V -->|io_has_loop_ops| L["io_run_loop()<br/>(BPF loop,16 篇)"]
    V -->|SQPOLL| S["唤醒或等待 sq 线程<br/>ret = to_submit"]
    V -->|to_submit > 0| T["io_uring_add_tctx_node()<br/>mutex_lock(uring_lock)"]
    T --> SS["io_submit_sqes()"]
    SS -->|ret != to_submit| U["unlock,返回 ret"]
    SS -->|GETEVENTS| G{"IO_RING_F_SYSCALL_IOPOLL?"}
    G -->|是| IP["持锁 io_iopoll_check()"]
    G -->|否| DT["DEFER_TASKRUN: io_run_local_work_locked()<br/>unlock"]
    DT --> W["io_get_ext_arg()<br/>io_cqring_wait()"]
    S -->|GETEVENTS| W
    U --> R["返回 ret;若等待结果为 -EBADR 则清 DROPPED 位"]
    IP --> R
    W --> R
```

返回值语义:有提交时返回实际提交数(`ret != to_submit` 时直接以提交结果返回,不再等待);无提交时返回等待结果;两者都有时提交数优先,等待结果只在提交数为 0 时返回(`if (!ret) ret = ret2`)。

### 3.2 提交侧:`io_submit_sqes()` 的骨架

```text
io_uring_enter()
  └─ io_submit_sqes(ctx, nr)                      io_uring.c:2108   [uring_lock]
       ├─ entries = SQ_REWIND ? sq_entries : __io_sqring_entries()  io_uring.h:533
       │    entries = min(nr, entries);为 0 直接返回 0
       ├─ io_get_task_refs(left)                  io_uring.h:573  批量预取 task 引用
       ├─ io_submit_state_start()                 io_uring.c:2042 need_plug = left > 2
       ├─ do { io_alloc_req(); io_get_sqe(); io_submit_sqe() } while (--left)
       │       io_get_sqe 失败(sq_dropped)→ 请求还回缓存并 break
       │       io_init_req 失败且无 SUBMIT_ALL → left--, break
       │       io_init_req 中若 need_plug && def->plug → blk_start_plug_nr_ios()
       ├─ io_submit_state_end()                   io_uring.c:2027
       │       链接残留 → io_queue_sqe_fallback()
       │       io_submit_flush_completions()      io_uring.h:272 → __io_submit_flush_completions()
       │       blk_finish_plug()
       └─ io_commit_sqring()                      io_uring.c:2052 smp_store_release(sq.head)
```

要点:① `__io_sqring_entries()` 用 `smp_load_acquire(sq.tail) - cached_sq_head` 再钳到 `sq_entries`,内核从不读应用写的 SQ head;② 每批只取一次 `cached_refs`(`io_uring/io_uring.h:573(io_get_task_refs)` 递减缓存,变负时 `io_uring/io_uring.c:667(io_task_refs_refill)` 一次补 `IO_TCTX_REFS_CACHE_NR` = 1024 个 `task_struct` 引用并累加 `tctx->inflight`),提前退出时把剩余的还回去;③ plug(块层插塞,把多个 bio 攒成一批下发)只在"剩余超过 2 个且该 opcode 可能访问块设备"时惰性启动,并在所有 CQE 投递之后才 `blk_finish_plug()`,这样 plug 刷出时同步产生的完成也能进入同一批;④ 返回值:全部成功返回 `entries`,部分成功返回成功数,一个都没成功且请求缓存为空返回 `-EAGAIN`。SQPOLL 线程也调用同一个 `io_submit_sqes()`(`io_uring/sqpoll.c:252(io_submit_sqes)`),区别只在谁持锁、谁来 wake。

### 3.3 完成侧:从 `req->cqe` 到 `cqes[]`

一条 CQE 的投递按上下文分三种形态,最终都经过 `io_get_cqe()` 取槽、`io_commit_cqring()` 发布 tail:

```mermaid
flowchart LR
    subgraph A["形态 1:延迟完成(内联 / task_work,IO_URING_F_COMPLETE_DEFER)"]
        A1["io_req_set_res(req, res, cflags)"] --> A2["io_req_complete_defer()<br/>挂到 submit_state.compl_reqs"]
        A2 --> A3["__io_submit_flush_completions()<br/>__io_cq_lock → io_fill_cqe_req() 逐个<br/>→ __io_cq_unlock_post → io_free_batch_list()"]
    end
    subgraph B["形态 2:直接投递"]
        B1["io-wq 工作线程<br/>io_req_complete_post()"] --> B3["io_cq_lock → io_fill_cqe_req()<br/>→ io_cq_unlock_post"]
        B2["multishot task_work<br/>io_req_post_cqe() / io_req_post_cqe32()"] --> B4["io_fill_cqe_aux()[/32]<br/>cq_flush = true"]
        B5["任意上下文<br/>io_post_aux_cqe()"] --> B3
        B6["内联 task_work<br/>io_add_aux_cqe()"] --> B4
    end
    subgraph C["形态 3:IOPOLL"]
        C1["io_do_iopoll()<br/>完成的请求挂到 compl_reqs"] --> A3
    end
    A3 --> T["io_commit_cqring()<br/>smp_store_release(cq.tail)"]
    B3 --> T
    B4 --> T
    T --> WK["io_cqring_wake() + io_commit_cqring_flush()<br/>(poll_wq / timeouts / eventfd)"]
```

**锁上下文**由 `io_uring/io_uring.c:541(__io_cq_lock)`、`io_uring/io_uring.c:547(io_cq_lock)` 与两个 unlock 变体决定:

- `__io_cq_lock()`:没有 `IO_RING_F_LOCKLESS_CQ` 时才拿 `completion_lock`;调用者必须已持 `uring_lock`(内联提交、task_work、`io_run_local_work`)。
- `__io_cq_unlock_post()`:先 `io_commit_cqring()`;若不是 `TASK_COMPLETE` 环则释放锁(`LOCKLESS_CQ` 时无需释放)、除 `SYSCALL_IOPOLL` 环外 `io_cqring_wake()`;最后 `io_commit_cqring_flush()`。
- `io_cq_lock()`/`io_cq_unlock_post()`:无条件拿/放自旋锁并唤醒,给 `io_post_aux_cqe()`(任意上下文)和溢出回填用。
- `io_lockdep_assert_cq_locked()`(`io_uring/io_uring.h:242(io_lockdep_assert_cq_locked)`)把约定变成 lockdep 断言:DEFER_TASKRUN 或 IOPOLL 环要求持 `uring_lock`;非 `TASK_COMPLETE` 环要求持 `completion_lock`;否则要求 `current == submitter_task`。

`io_commit_cqring_flush()`(`io_uring/io_uring.h:567(io_commit_cqring_flush)`)只在 `int_flags` 命中 `SHOULD_FLUSH_MASK`(`io_uring/io_uring.h:564(SHOULD_FLUSH_MASK)`,`OFF_TIMEOUT_USED | HAS_EVFD | POLL_ACTIVATED`)时才进入 `__io_commit_cqring_flush()`。唤醒用 `__io_wq_wake()`(`io_uring/io_uring.h:484(__io_wq_wake)`):先 `wq_has_sleeper()` 再 `__wake_up(wq, TASK_NORMAL, 0, poll_to_key(EPOLLIN | EPOLL_URING_WAKE))`,key 里的 `EPOLL_URING_WAKE` 让递归进来的 multishot poll 识别自身唤醒从而终止;`io_poll_wq_wake()`(`io_uring/io_uring.h:497(io_poll_wq_wake)`)唤醒的是 `poll_wq`——应用在 ring fd 上 `poll/epoll` 时挂的队列(`io_uring/io_uring.c:2344(io_uring_poll)`)。

**32 字节与哑 CQE**:混合环里投递 32 字节 CQE 需要两个相邻的 16 字节槽;若环尾只剩一个槽,`io_cqe_cache_refill()` 调 `io_fill_nop_cqe()`(`io_uring/io_uring.c:761(io_fill_nop_cqe)`)在最后一个槽写 `user_data = 0, res = 0, flags = IORING_CQE_F_SKIP` 并推进 `cached_cq_tail`,然后从下标 0 重新开始。`io_fill_cqe_req()` 用 `memcpy` 复制 `req->cqe`,32 字节模式下再复制 `req->big_cqe` 并把它清零,防止请求回收后带上旧数据。

**multishot 的 MORE 语义**:`io_req_post_cqe(req, res, cflags | IORING_CQE_F_MORE)` 返回 `true` 表示本次 CQE 已写入、请求继续;返回 `false`(环满且无法溢出,或请求正在被取消)时调用者必须改为终结路径——用 `io_req_set_res` 写一个不带 MORE 的最终 CQE(例如 `io_uring/poll.c:320(io_req_post_cqe)` 调用点之后的 `IOU_POLL_REMOVE_POLL_USE_RES`)。`io_req_post_cqe()` 在投递前若发现 `compl_reqs` 非空就先 `__io_submit_flush_completions()`,保证 multishot 不会抢在延迟完成之前造成 CQE 乱序。

### 3.4 溢出(overflow):`cq_overflow_list` 与 `-EBADR`

```text
io_get_cqe() 失败(环满,或已有溢出待回填)
  └─ io_cqe_overflow[_locked](ctx, &req->cqe, &req->big_cqe)        io_uring.c:871 / :882
       ├─ io_alloc_ocqe():kzalloc(sizeof(io_overflow_cqe) [+16B 若 cqe32])   :714
       │     已持 completion_lock 时用 GFP_NOWAIT,否则 GFP_KERNEL
       └─ io_cqring_add_overflow(ctx, ocqe)                         :688   [completion_lock]
             ├─ ocqe == NULL:rings->cq_overflow++ ; set_bit(DROPPED) ; return false
             └─ 链表由空变非空:set_bit(OVERFLOW) ; sq_flags |= IORING_SQ_CQ_OVERFLOW

回填:__io_cqring_overflow_flush(ctx, dying)                         :575   [uring_lock]
  ├─ !dying 且 CQ 已满 → 返回(等应用先消费)
  ├─ io_cq_lock();按顺序取 io_get_cqe_overflow(..., overflow=true) 并 memcpy;
  │     need_resched 时放锁、cond_resched、重新拿锁
  └─ 链表空 → clear_bit(OVERFLOW) ; sq_flags &= ~IORING_SQ_CQ_OVERFLOW ; io_cq_unlock_post()
  调用者:io_cqring_do_overflow_flush()(自己拿 uring_lock,:638,io_cqring_wait 用)、
        io_cqring_overflow_flush_locked()(:645,loop.c)、io_iopoll_check()、
        io_cqring_overflow_kill()(:632,dying=true,销毁路径释放剩余项)
```

关键约束是**顺序**:`io_cqe_cache_refill()` 在 `!overflow && test_bit(OVERFLOW)` 时直接返回 `false`(`io_uring/io_uring.c:791(IO_CHECK_CQ_OVERFLOW_BIT)`),只要还有溢出项没回填,任何新 CQE 都不允许直接写环(否则会排到溢出项前面,破坏链接、`F_MORE` 用户依赖的顺序),而是追加到链表尾;回填时用 `overflow = true` 绕过这个检查。应用看到 `IORING_SQ_CQ_OVERFLOW` 或 `cq_overflow` 变化时应先消费 CQ 再调用 `io_uring_enter(2)`;`io_cqring_wait()` 进入循环前和每次被唤醒后都会尝试回填,若回填后 CQ 仍满则返回 0 让应用去收割。真正丢 CQE(`cq_overflow++`)只发生在 `kzalloc` 失败时,此时置 `IO_CHECK_CQ_DROPPED_BIT`,`io_cqring_wait()`/`io_iopoll_check()` 返回 `-EBADR`,`io_uring_enter()` 在把 `-EBADR` 返回给应用后清掉该位。`IORING_FEAT_NODROP` 只是向应用声明"内核会溢出而不是丢弃"(`io_uring/io_uring.h:37(IORING_FEAT_NODROP)` 仅出现在特性表中),上述行为对所有环无条件生效。

### 3.5 等待侧:`io_cqring_wait()` 的循环

```text
io_cqring_wait(ctx, min_events, flags, ext_arg)                      wait.c:207
  ├─ min_events 钳到 cq_entries;io_allowed_run_tw() 否则 -EEXIST
  ├─ 运行 local task_work / task_work;若 OVERFLOW 位则 io_cqring_do_overflow_flush()
  ├─ [rcu] __io_cqring_events_user() >= min_events → 直接返回 0(看环上的真实值)
  ├─ 初始化 iowq:cq_tail = cq.head + min_events,cq_min_tail = cq.tail,nr_wait = cq_tail - cq.tail
  ├─ 超时:ts_set → timeout(ABS_TIMER 走 timens_ktime_to_host,否则相对 start_time);min_time
  ├─ sigmask:set_user_sigmask()/compat → 失败直接返回;io_napi_busy_loop()(06 篇)
  └─ do {
       DEFER_TASKRUN: io_cq_wait_arm(ctx, nr_wait)  否则 prepare_to_wait_exclusive(&cq_wait)
       ret = io_cqring_wait_schedule()   → 1 重试 / 0 已满足 / -EINTR / -ETIME
       __set_current_state(RUNNING);cq_wait_nr = IO_CQ_WAKE_INIT
       运行 local task_work / task_work(在判断 io_should_wake 之前!)
       ret < 0 → break
       check_cq:OVERFLOW → 回填,仍满则 ret=0 break;DROPPED → -EBADR break
       io_should_wake(&iowq) → ret=0 break;cond_resched()
       nr_wait = hit_timeout ? 1 : cq_tail - rings->cq.tail
     } while (1)
  finish_wait()(非 DEFER_TASKRUN);restore_saved_sigmask_unless(ret == -EINTR)
  return cq.head == cq.tail ? ret : 0     ← 只要环里有 CQE 就吞掉超时/中断错误
```

- `io_cqring_wait_schedule()`(`io_uring/wait.c:184(io_cqring_wait_schedule)`)是"睡前最后一瞥":`check_cq` 非零、有 local task_work、有普通 task_work 都返回 1 让外层重来;有待处理信号返回 `-EINTR`;`io_should_wake()` 为真返回 0;否则进入 `__io_cqring_wait_schedule()`(`io_uring/wait.c:161(__io_cqring_wait_schedule)`)——在 `ext_arg->iowait && current_pending_io()`(`io_uring/wait.c:48(current_pending_io)`)时把 `current->in_iowait` 置 1,让调度器/cpufreq 把这次睡眠视为等 IO,然后带或不带 hrtimer 调用 `schedule()`。
- `io_should_wake()`(`io_uring/io_uring.h:154(io_should_wake)`)在 RCU 下读环上真实的 `rings->cq.tail`,唤醒条件是 `cq.tail - iowq->cq_tail >= 0`(`cq_tail` 是目标值,所以含义是"足够多")或 `cq_timeouts` 变化(超时请求触发时总是返回用户态)。它不用 `cached_cq_tail`,因为非 DEFER_TASKRUN 环的 CQE 可能由其他任务/io-wq 投递。
- 唤醒回调 `io_wake_function()`(`io_uring/wait.c:19(io_wake_function)`):`io_should_wake(iowq) || io_has_work(ctx)`(`io_uring/io_uring.h:645(io_has_work)`:有溢出或 local task_work)才 `autoremove_wake_function()`,否则返回 0 继续遍历——`cq_wait` 是独占等待队列,排在后面的等待者可能只需要更少的 CQE。
- 最小等待(`min_wait_usec`,`IORING_FEAT_MIN_TIMEOUT`):`io_cqring_schedule_timeout()`(`io_uring/wait.c:132(io_cqring_schedule_timeout)`)有 `min_timeout` 时先挂 `io_cqring_min_timer_wakeup()`(`io_uring/wait.c:72(io_cqring_min_timer_wakeup)`)。到期后:没有普通超时或 `min_timeout >= timeout` → 按超时唤醒;有待运行的工作 → 以 `cq_tail = cq_min_tail + 1` 唤醒;`cq.tail` 自等待以来有变化或环里已有 CQE → 唤醒;否则 `hrtimer_update_function()` 切换成普通超时函数继续睡,并把 `cq_tail` 改成 `cq_min_tail + 1`,让此后的任何新 CQE 都能唤醒。`io_cqring_timer_wakeup()`(`io_uring/wait.c:57(io_cqring_timer_wakeup)`)置 `hit_timeout = 1`、清 `min_timeout`、`wake_up_process()`,`io_cqring_schedule_timeout()` 据此返回 `-ETIME`。定时器模式由 `io_cqring_timer_mode()`(`io_uring/wait.c:125(io_cqring_timer_mode)`)决定:`PREEMPT_RT` 下 rt/dl 任务用 `HRTIMER_MODE_ABS_HARD`。
- DEFER_TASKRUN 的懒唤醒:`io_cq_wait_arm()`(`io_uring/wait.h:24(io_cq_wait_arm)`)先 `__set_current_state(TASK_INTERRUPTIBLE)`,`atomic_set_release(&ctx->cq_wait_nr, nr_wait)`,再 `smp_mb()`;生产侧 `io_req_local_work_add()`(`io_uring/tw.c:182(io_req_local_work_add)`)入队后读 `cq_wait_nr`,带 `IOU_F_TWQ_LAZY_WAKE` 的入队 `atomic_dec_and_test()` 减到 0 才 `wake_up_state(submitter_task)`,非懒入队则 `atomic_xchg(..., IO_CQ_WAKE_INIT)` 抢唤醒权。`IO_CQ_WAKE_INIT`(-1,`io_uring/wait.h:15(IO_CQ_WAKE_INIT)`)表示"没人在等"。`mpscq_push()`(`io_uring/tw.c:203(mpscq_push)`)的 xchg 与 `io_cq_wait_arm()` 的 `smp_mb()` 配对,保证要么生产者看到新的 `cq_wait_nr`,要么睡眠者看到已入队的工作。细节见 15 篇。
- 信号:带 `sigmask` 等待时 `set_user_sigmask()` 临时替换掩码,结束时 `restore_saved_sigmask_unless(ret == -EINTR)`——被信号打断时不恢复,让信号投递后再恢复(与 `pselect` 约定一致,见 [../process/58-signal.md](../process/58-signal.md))。

### 3.6 IOPOLL 完成入口:`io_iopoll_check()`

`IORING_SETUP_IOPOLL && !SQPOLL` 的环带 `IO_RING_F_SYSCALL_IOPOLL`(`io_uring/io_uring.c:3117(IO_RING_F_SYSCALL_IOPOLL)`),完成不靠中断,而是应用在 `io_uring_enter(2)` 里主动轮询设备。此时 `IORING_ENTER_GETEVENTS` 的处理与普通环不同:提交后**不释放** `uring_lock` 直接跳到 `iopoll_locked`,`io_validate_ext_arg()` 只接受无参数(`EXT_ARG` 直接 `-EINVAL`),然后 `io_iopoll_check()`(`io_uring/io_uring.c:1298(io_iopoll_check)`):先处理 `check_cq`(回填溢出、`DROPPED` → `-EBADR`),环里已有 CQE 直接返回 0;否则循环调用 `io_do_iopoll(ctx, !min_events)`(`io_uring/rw.c:1313(io_do_iopoll)`,第二个参数决定是否自旋)直到 `io_cqring_events() >= min_events`。循环里若 `iopoll_list` 为空或有 task_work 待跑,会**释放** `uring_lock` 去跑 task_work 再重新拿锁,避免与被 punt 到工作队列的提交互相死锁;有待处理信号返回 `-EINTR`,`need_resched()` 则跳出循环返回 0。

### 3.7 内存序小结

`io_uring/io_uring.c:7` 文件头的注释是权威约定,对应到本篇的代码:

| 数据 | 生产者 | 消费者 | 配对 |
|---|---|---|---|
| SQE 内容 + `sq.tail` | 应用:`smp_wmb()`/`smp_store_release(sq.tail)` | 内核:`smp_load_acquire(&rings->sq.tail)`(`io_uring/io_uring.h:540(smp_load_acquire)`) | release/acquire 保证内核看到 tail 时 SQE 字段已就绪 |
| `sq_array[]` 与 SQE 槽位的复用 | 内核:`smp_store_release(&rings->sq.head, cached_sq_head)`(`io_uring/io_uring.c:2063(smp_store_release)`) | 应用:`smp_load_acquire(sq.head)` 后才能改写该槽位 | release 保证内核对 SQE 的所有读取(用 `READ_ONCE`,见 `io_get_sqe()` 注释)先于 head 发布 |
| CQE 内容 + `cq.tail` | 内核:`memcpy`/`WRITE_ONCE` 写 `cqes[]`,再 `smp_store_release(&rings->cq.tail, cached_cq_tail)`(`io_uring/io_uring.h:481(smp_store_release)`) | 应用:`smp_load_acquire(cq.tail)` 后读 CQE | 内核读侧:`io_cqring_events()`(`io_uring/wait.h:64(io_cqring_events)`)先 `smp_rmb()` 再读 `cached_cq_tail - cq.head` |
| `cq.head` 与 CQE 槽位的复用 | 应用:读完 CQE 后写 `cq.head`(建议 release 语义) | 内核:`io_cqring_queued()` 用 `READ_ONCE(rings->cq.head)` 算空闲槽,再写 `cqes[]` | 内核侧依赖"先读 head 再写 CQE"的控制依赖 + `WRITE_ONCE`(`io_cqe_cache_refill()` 注释) |
| `sq_flags`(`NEED_WAKEUP`) | 内核 `atomic_or/andnot` | 应用更新 `sq.tail` 后需要**完整** `smp_mb()` 再检查 `NEED_WAKEUP` | 仅 SQPOLL,06 篇 |
| `cq_wait_nr` 与 `work_list` | 等待者 `atomic_set_release` + `smp_mb()` | 生产者 `mpscq_push()` 的 xchg(隐含 full barrier) | 见 §3.5 |
| `req->iopoll_completed` | 完成路径 `smp_store_release`(`io_uring/rw.c:612(smp_store_release)`) | 轮询路径 `smp_load_acquire`(`io_uring/rw.c:1365(smp_load_acquire)`) | 保证 `->cqe.res` 等更新先于 completed 标志可见 |

内核对所有与应用共享的字段都用 `READ_ONCE/WRITE_ONCE`,目的有二:防止编译器把"校验过的值"重新加载成另一个值(应用可能随时改内存),以及避免撕裂读。

### 3.8 与旧版本的差异

以下只列本树源码核实的事实,读者若带着 5.15/6.x 的资料对照,请以本树为准:

- `struct io_cqe` 作为中间表示按值嵌在 `io_kiocb` 中,`flags/fd` 共用一个 union;`io_fill_cqe_req()` 是 `memcpy` 而不是逐字段 `WRITE_ONCE`。
- `ctx->check_cq` 是 `unsigned long` 位图,只有 `IO_CHECK_CQ_OVERFLOW_BIT` 与 `IO_CHECK_CQ_DROPPED_BIT` 两个位,访问一律用 `test_bit/set_bit/clear_bit` 与 `READ_ONCE(ctx->check_cq)`;`DROPPED` 位专门对应"已丢 CQE、需返回 `-EBADR`",`io_uring_enter()` 返回后清除。
- multishot 的额外 CQE 统一经 `io_req_post_cqe()`/`io_req_post_cqe32()` 投递,返回 `bool`,返回 `false` 时由调用者终结请求。
- CQ 槽位由 `cqe_cached/cqe_sentinel` 缓存段 + `io_cqe_cache_refill()` 提供,而非每次都重新计算下标。
- `IO_RING_F_LOCKLESS_CQ`/`IO_RING_F_TASK_COMPLETE`/`IO_RING_F_SYSCALL_IOPOLL` 是创建时置位的独立 `int_flags` 位,而不是在每个投递点检查 setup 标志。
- `IORING_SETUP_SQ_REWIND`、`IORING_SETUP_SQE_MIXED`/`CQE_MIXED`、`IORING_CQE_F_SKIP` 哑 CQE、`IORING_ENTER_EXT_ARG_REG`(`io_uring_reg_wait` + `IORING_REGISTER_MEM_REGION` 注册的 `param_region`)、`IORING_ENTER_NO_IOWAIT` 都是本树存在的扩展。
- `struct io_overflow_cqe` 直接携带 `struct io_uring_cqe`(32 字节时多分配一个槽),`io_alloc_ocqe()` 分配时带 `__GFP_ACCOUNT`。
- `io_uring_enter()` 在 SQPOLL 线程已不存在时返回 `-EOWNERDEAD`。

## 4. 关键代码走读

### 4.1 `io_uring/io_uring.c:2694(io_uring_enter)` —— 提交、等待与 IOPOLL 三分支的汇合点

```c
	if (unlikely(smp_load_acquire(&ctx->flags) & IORING_SETUP_R_DISABLED))
		goto out;				/* -EBADFD */
	ret = 0;
	if (ctx->flags & IORING_SETUP_SQPOLL) {
		if (unlikely(ctx->sq_data->thread == NULL)) {
			ret = -EOWNERDEAD;
			goto out;
		}
		/* ... SQ_WAKEUP / SQ_WAIT,见 06 篇 ... */
		ret = to_submit;
	} else if (to_submit) {
		ret = io_uring_add_tctx_node(ctx);
		if (unlikely(ret))
			goto out;

		mutex_lock(&ctx->uring_lock);
		ret = io_submit_sqes(ctx, to_submit);
		if (ret != to_submit) {
			mutex_unlock(&ctx->uring_lock);
			goto out;
		}
		if (flags & IORING_ENTER_GETEVENTS) {
			if (ctx->int_flags & IO_RING_F_SYSCALL_IOPOLL)
				goto iopoll_locked;
			/* ... DEFER_TASKRUN: io_run_local_work_locked(ctx, min_complete) ... */
		}
		mutex_unlock(&ctx->uring_lock);
	}
	/* ... GETEVENTS:持锁 io_iopoll_check(),或 io_get_ext_arg() + io_cqring_wait();
	 *     if (!ret) ret = ret2;-EBADR 时 clear_bit(IO_CHECK_CQ_DROPPED_BIT) ... */
```

要点:① `smp_load_acquire(&ctx->flags)` 与 `R_DISABLED` 检查放在最前面,是因为启用环(`IORING_REGISTER_ENABLE_RINGS`)时会设置 `submitter_task`,后面读它之前必须有 acquire 语义(注释 `io_uring/io_uring.c:2711(__io_uring_add_tctx_node_from_submit)`);② `io_uring_ctx_get_file()`(`io_uring/io_uring.c:2665(io_uring_ctx_get_file)`)在 `REGISTERED_RING` 时从 `tctx->registered_rings[fd]`(`IO_RINGFD_REG_MAX` = 16)取 file,否则 `fget()`,并要求 `io_is_uring_fops()`,否则 `-EOPNOTSUPP`/`-EBADF`;③ 提交数不等于 `to_submit` 时直接返回不再等待,应用据此决定是否重试;④ 等待结果只在提交数为 0 时返回;⑤ 退出时只有非注册 ring 才 `fput(file)`。

### 4.2 `io_uring/io_uring.c:2108(io_submit_sqes)` —— 取 SQE 与提交循环的骨架

```c
	ret = left = entries;
	io_get_task_refs(left);
	io_submit_state_start(&ctx->submit_state, left);
	do {
		const struct io_uring_sqe *sqe;
		struct io_kiocb *req;

		if (unlikely(!io_alloc_req(ctx, &req)))
			break;
		if (unlikely(!io_get_sqe(ctx, &sqe))) {
			io_req_add_to_cache(req, ctx);
			break;
		}
		if (unlikely(io_submit_sqe(ctx, req, sqe, &left)) &&
		    !(ctx->flags & IORING_SETUP_SUBMIT_ALL)) {
			left--;
			break;
		}
	} while (--left);
	if (unlikely(left)) {
		ret -= left;
		/* try again if it submitted nothing and can't allocate a req */
		if (!ret && io_req_cache_empty(ctx))
			ret = -EAGAIN;
		current->io_uring->cached_refs += left;
	}
	io_submit_state_end(ctx);
	io_commit_sqring(ctx);		/* smp_store_release(sq.head) */
	return ret;
```

函数开头先算 `entries`:`SQ_REWIND` 环取满 `sq_entries`,否则 `__io_sqring_entries()`(`io_uring/io_uring.h:533(__io_sqring_entries)`,只信任 `smp_load_acquire(sq.tail)` 与自己的 `cached_sq_head`,并钳到 `sq_entries`);再 `min(nr, entries)`,为 0 直接返回 0。输入:`nr` 是应用请求的提交数;锁:`uring_lock` 必须持有(`__must_hold`)。与之对称的 `__io_sqring_full()`(`io_uring/io_uring.h:513(__io_sqring_full)`)则刻意读**真实的** `READ_ONCE(r->sq.head)` 而非缓存——它服务于 SQPOLL 的"SQ 满则等待"与 `io_uring_poll()` 的 `EPOLLOUT`,如果 sq 线程已取走条目但尚未提交 head,用缓存会误判为满;两者的 `_` 版本要求调用者处于 RCU 读侧或持锁,`io_sqring_entries()`/`io_sqring_full()`(`io_uring/io_uring.h:543(io_sqring_entries)`)是自带 `guard(rcu)()` 的包装。每轮先 `io_alloc_req()`(缓存空时 `__io_alloc_req_refill()` 一次补 8 个),再 `io_get_sqe()`;取 SQE 失败(索引非法,已计入 `sq_dropped`)时把刚拿的请求还回缓存并停止——`left` 仍包含这个被丢弃的 SQE,所以返回值不把它算作已提交,但 `cached_sq_head` 已越过它。`io_submit_sqe()`(`io_uring/io_uring.c:1968(io_submit_sqe)`)内部完成 `io_init_req()`、BPF filter、链接组装与 `io_queue_sqe()`(归 03 篇);初始化失败时它返回非零,`IORING_SETUP_SUBMIT_ALL` 决定继续还是停止(停止时 `left--`,失败的 SQE 算作"已处理",因为它已经投了失败 CQE)。返回值语义见 §3.2。

### 4.3 `io_uring/io_uring.c:2076(io_get_sqe)` 与 `io_uring/io_uring.c:2052(io_commit_sqring)` —— 消费 SQ 环的一进一出

```c
	unsigned mask = ctx->sq_entries - 1;
	unsigned head = ctx->cached_sq_head++ & mask;

	if (static_branch_unlikely(&io_key_has_sqarray.key) &&
	    (!(ctx->flags & IORING_SETUP_NO_SQARRAY))) {
		head = READ_ONCE(ctx->sq_array[head]);
		if (unlikely(head >= ctx->sq_entries)) {
			WRITE_ONCE(ctx->rings->sq_dropped,
				   READ_ONCE(ctx->rings->sq_dropped) + 1);
			return false;
		}
		head = array_index_nospec(head, ctx->sq_entries);
	}
	/* ... */
	/* double index for 128-byte SQEs, twice as long */
	if (ctx->flags & IORING_SETUP_SQE128)
		head <<= 1;
	*sqe = &ctx->sq_sqes[head];
	return true;
```

`io_get_sqe()` 返回的是**用户态内存**中的指针,函数注释要求所有后续读取用 `READ_ONCE()`(校验过的值不能被重新加载),`array_index_nospec()` 防止越界投机。`cached_sq_head` 的两个用途(注释):批量更新 head 的开销只付一次;让内核自己跟踪进度而不必读应用写的 head。`io_commit_sqring()` 则只有两种动作:`SQ_REWIND` 环把 `cached_sq_head` 清零,否则 `smp_store_release(&rings->sq.head, ctx->cached_sq_head)`(`io_uring/io_uring.c:2063(smp_store_release)`),release 保证应用看到新 head 时内核对该槽位的读取已完成。

### 4.4 `io_uring/io_uring.c:1221(__io_submit_flush_completions)` —— 批量投递与批量释放

```c
	__io_cq_lock(ctx);
	__wq_list_for_each(node, &state->compl_reqs) {
		struct io_kiocb *req = container_of(node, struct io_kiocb,
					    comp_list);

		/*
		 * Requests marked with REQUEUE should not post a CQE, they
		 * will go through the io-wq retry machinery and post one later.
		 */
		if (!(req->flags & (REQ_F_CQE_SKIP | REQ_F_REISSUE)) &&
		    unlikely(!io_fill_cqe_req(ctx, req))) {
			if (ctx->int_flags & IO_RING_F_LOCKLESS_CQ)
				io_cqe_overflow(ctx, &req->cqe, &req->big_cqe);
			else
				io_cqe_overflow_locked(ctx, &req->cqe, &req->big_cqe);
		}
	}
	__io_cq_unlock_post(ctx);
	/* ... drain 判定 io_drain_req_completed() ... */
	if (!wq_list_empty(&state->compl_reqs)) {
		io_free_batch_list(ctx, state->compl_reqs.first);
		INIT_WQ_LIST(&state->compl_reqs);
	}
	/* ... io_queue_deferred():drain 结束后放行被延迟的请求 ... */
	ctx->submit_state.cq_flush = false;
```

锁:`uring_lock`;CQ 锁由 `__io_cq_lock/__io_cq_unlock_post` 按需处理。遍历 `compl_reqs` 的顺序就是完成顺序,所以 CQE 顺序正确;`REQ_F_CQE_SKIP`(`IOSQE_CQE_SKIP_SUCCESS`)与 `REQ_F_REISSUE`(将重发、稍后再投)的请求跳过。环满时按是否 `LOCKLESS_CQ` 选择 `io_cqe_overflow()`(`io_uring/io_uring.c:871(io_cqe_overflow)`,内部自己拿 `completion_lock`,`GFP_KERNEL`)或 `io_cqe_overflow_locked()`(`io_uring/io_uring.c:882(io_cqe_overflow_locked)`,`GFP_NOWAIT`)。**先发布 CQE 再释放请求**(`io_free_batch_list()`),保证应用看到 CQE 时内核侧数据结构仍一致;`cq_flush` 在末尾清零。`io_free_batch_list()`(`io_uring/io_uring.c:1158(io_free_batch_list)`)的快路径只做三件事:`io_put_file()`、`io_req_put_rsrc_nodes()`、`io_put_task()`(`io_uring/io_uring.c:651(io_put_task)`:同任务则 `cached_refs++`,否则 `percpu_counter_sub(&tctx->inflight)` + `put_task_struct`),然后把请求压回 `free_list`;命中 `IO_REQ_CLEAN_SLOW_FLAGS` 时才处理 `REQ_F_REISSUE`(重新交给 io-wq)、`REQ_F_REFCOUNT`(引用未归零不释放)、链接推进(`io_queue_next()`)与 `io_clean_op()`。`io_drain_req_completed()`(`io_uring/io_uring.c:1204(io_drain_req_completed)`)用来发现"独占运行的 drain 请求已完成",从而结束 `IO_RING_F_DRAIN_ACTIVE`。

### 4.5 `io_uring/io_uring.h:282(io_get_cqe_overflow)` 与 `io_uring/io_uring.c:780(io_cqe_cache_refill)` —— 取一个可写的 CQE 槽

```c
	io_lockdep_assert_cq_locked(ctx);

	if (unlikely(ctx->cqe_sentinel - ctx->cqe_cached < (cqe32 + 1))) {
		if (unlikely(!io_cqe_cache_refill(ctx, overflow, cqe32)))
			return false;
	}
	*ret = ctx->cqe_cached;
	ctx->cached_cq_tail++;
	ctx->cqe_cached++;
	if (ctx->flags & IORING_SETUP_CQE32) {
		ctx->cqe_cached++;
	} else if (cqe32 && ctx->flags & IORING_SETUP_CQE_MIXED) {
		ctx->cqe_cached++;
		ctx->cached_cq_tail++;
	}
	WARN_ON_ONCE(ctx->cqe_cached > ctx->cqe_sentinel);
	return true;
```

```c
	/* Posting into the CQ when there are pending overflowed CQEs may break
	 * ordering guarantees, which will affect links, F_MORE users and more.
	 * Force overflow the completion. */
	if (!overflow && (ctx->check_cq & BIT(IO_CHECK_CQ_OVERFLOW_BIT)))
		return false;
	ctx->cqe_cached = NULL;
	ctx->cqe_sentinel = NULL;
	/* ... 混合环:cqe32 且环尾只剩一个槽 → io_fill_nop_cqe() 填哑 CQE,off = 0 ... */
	free = ctx->cq_entries - io_cqring_queued(ctx);
	/* we need a contiguous range, limit based on the current array offset */
	len = min(free, ctx->cq_entries - off);
	if (ctx->flags & IORING_SETUP_CQE32) {
		if (!len)
			return false;
		off <<= 1;
		len <<= 1;
	} else if (len < (cqe32 + 1)) {
		return false;
	}
	ctx->cqe_cached = &rings->cqes[off];
	ctx->cqe_sentinel = ctx->cqe_cached + len;
	return true;
```

`io_get_cqe()`(`io_uring/io_uring.h:305(io_get_cqe)`)是 `overflow = false` 的包装。缓存段耗尽时 `io_cqe_cache_refill()` 重算:有溢出待回填则拒绝(保序);`io_cqring_queued()`(`io_uring/io_uring.c:746(io_cqring_queued)`)用 `cached_cq_tail - READ_ONCE(cq.head)`(钳到 `cq_entries`,负数归零)算出已占用数,`free` 即剩余;段长还受"到环尾的连续空间"限制,避免一段跨越回绕点。`CQE32` 环把 off/len 都按 16 字节槽加倍;混合环要求至少 `cqe32 + 1` 个槽。成功后 `cqe_cached` 指向段首、`cqe_sentinel` 指向段尾,之后每次 `io_get_cqe_overflow()` 只是指针加法。`io_defer_get_uncommited_cqe()`(`io_uring/io_uring.h:311(io_defer_get_uncommited_cqe)`)供调用者"先占槽、稍后自己填",并置 `cq_flush = true`。

### 4.6 `io_uring/io_uring.h:320(io_fill_cqe_req)` 与 `io_uring/io_uring.h:353(io_req_set_res)` —— 把 `req->cqe` 搬进环

```c
	bool is_cqe32 = req->cqe.flags & IORING_CQE_F_32;
	struct io_uring_cqe *cqe;

	if (unlikely(!io_get_cqe(ctx, &cqe, is_cqe32)))
		return false;

	memcpy(cqe, &req->cqe, sizeof(*cqe));
	if (ctx->flags & IORING_SETUP_CQE32 || is_cqe32) {
		memcpy(cqe->big_cqe, &req->big_cqe, sizeof(*cqe));
		memset(&req->big_cqe, 0, sizeof(req->big_cqe));
	}
	if (trace_io_uring_complete_enabled())
		trace_call__io_uring_complete(req->ctx, req, cqe);
	return true;
```

`io_fill_cqe_req()` 在调用者已持 CQ 锁的前提下取槽并整块复制 16 字节;混合环里 `IORING_CQE_F_32` 的请求需要两个槽,`io_get_cqe()` 按 `cqe32 = true` 处理;`big_cqe` 复制后清零,防止请求复用时泄漏上一次的 `extra1/extra2`。返回 `false` 表示环满(且不允许溢出),由调用者走溢出路径。`io_req_set_res()`(`req->cqe.res = res; req->cqe.flags = cflags;`)是各 opcode 完成时最常调用的两行:只写内存,不碰环;`io_req_set_res32()` 再多写 `extra1/extra2` 并或上 `IORING_CQE_F_32`(仅混合环)。

### 4.7 `io_uring/io_uring.c:553(__io_cq_unlock_post)` 与 `io_uring/io_uring.c:566(io_cq_unlock_post)` —— 发布 tail 并通知

```c
static inline void __io_cq_unlock_post(struct io_ring_ctx *ctx)
{
	io_commit_cqring(ctx);
	if (!(ctx->int_flags & IO_RING_F_TASK_COMPLETE)) {
		if (!(ctx->int_flags & IO_RING_F_LOCKLESS_CQ))
			spin_unlock(&ctx->completion_lock);
		/* IOPOLL rings only need to wake up if it's also SQPOLL */
		if (!(ctx->int_flags & IO_RING_F_SYSCALL_IOPOLL))
			io_cqring_wake(ctx);
	}
	io_commit_cqring_flush(ctx);
}

static void io_cq_unlock_post(struct io_ring_ctx *ctx)
{
	io_commit_cqring(ctx);
	spin_unlock(&ctx->completion_lock);
	io_cqring_wake(ctx);
	io_commit_cqring_flush(ctx);
}
```

`io_commit_cqring()`(`io_uring/io_uring.h:478(io_commit_cqring)`)只有一行 `smp_store_release(&ctx->rings->cq.tail, ctx->cached_cq_tail)`,是把整段 CQE 一次性发布给应用的唯一动作。`TASK_COMPLETE` 环(DEFER_TASKRUN 非 IOPOLL)不唤醒 `cq_wait`——只有提交者任务自己能投 CQE,它不会在别人投递时睡眠;`SYSCALL_IOPOLL` 环也不唤醒:完成者就是正在 `io_iopoll_check()` 里自旋的那个任务。`io_commit_cqring_flush()` 用 `data_race` 读 `int_flags` 快速判断,命中 `SHOULD_FLUSH_MASK` 才进入 `__io_commit_cqring_flush()`(`io_uring/io_uring.c:531(__io_commit_cqring_flush)`):唤醒 `poll_wq`、`io_flush_timeouts()`(`io_uring/timeout.c:166(io_flush_timeouts)`,让超时请求有机会补投 CQE)、`io_eventfd_signal(ctx, true, false)`(`cqe_event = true` 表示只有 tail 真的变了才计数)。

### 4.8 `io_uring/io_uring.c:928(io_req_post_cqe)` —— multishot 的追加投递

```c
	/* If multishot has already posted deferred completions, ensure that
	 * those are flushed first before posting this one. If not, CQEs
	 * could get reordered. */
	if (!wq_list_empty(&ctx->submit_state.compl_reqs))
		__io_submit_flush_completions(ctx);

	lockdep_assert(!io_wq_current_is_worker());
	lockdep_assert_held(&ctx->uring_lock);

	if (!(ctx->int_flags & IO_RING_F_LOCKLESS_CQ)) {
		spin_lock(&ctx->completion_lock);
		posted = io_fill_cqe_aux(ctx, req->cqe.user_data, res, cflags);
		spin_unlock(&ctx->completion_lock);
	} else {
		posted = io_fill_cqe_aux(ctx, req->cqe.user_data, res, cflags);
	}

	ctx->submit_state.cq_flush = true;
	return posted;
```

前置条件(注释与断言):只能从 task_work 中调用、持 `uring_lock`、不是 io-wq worker,且请求带 `REQ_F_MULTISHOT`。先冲刷 `compl_reqs` 是为了保序。写槽用 `io_fill_cqe_aux()`(`io_uring/io_uring.c:844(io_fill_cqe_aux)`):`WRITE_ONCE` 三个字段,32 字节模式把 `big_cqe` 清零。注意这里**不**调用 `io_commit_cqring()`,而是置 `cq_flush`,由外层 task_work 循环末尾的 `io_submit_flush_completions()`(`io_uring/tw.c:26(io_submit_flush_completions)`)统一发布 tail。返回 `false` 时槽未写入,调用者必须终结请求。`io_req_post_cqe32()`(`io_uring/io_uring.c:960(io_req_post_cqe32)`)要求 `CQE32|CQE_MIXED` 环,用 `io_fill_cqe_aux32()`(`io_uring/io_uring.c:829(io_fill_cqe_aux32)`)整块复制两个 16 字节槽,`user_data` 由函数自己填 `req->cqe.user_data`。

### 4.9 `io_uring/io_uring.c:892(io_post_aux_cqe)` 与 `io_uring/io_uring.c:911(io_add_aux_cqe)` —— 没有 `io_kiocb` 的 CQE

```c
	io_cq_lock(ctx);
	filled = io_fill_cqe_aux(ctx, user_data, res, cflags);
	if (unlikely(!filled)) {
		struct io_cqe cqe = io_init_cqe(user_data, res, cflags);

		filled = io_cqe_overflow_locked(ctx, &cqe, NULL);
	}
	io_cq_unlock_post(ctx);
	return filled;
```

aux CQE(auxiliary,辅助完成项)用于 `IORING_OP_MSG_RING` 送达等没有对应 `io_kiocb` 的场合。`io_post_aux_cqe()` 可在任意上下文调用:自己拿 `completion_lock`,立即 `io_cq_unlock_post()` 发布并唤醒;环满则用 `io_init_cqe()` 构造临时结构走溢出(`GFP_NOWAIT`)。`io_add_aux_cqe()` 是 DEFER_TASKRUN 环的内联 task_work 版本:断言已持 `uring_lock` 且 `LOCKLESS_CQ`,直接 `io_fill_cqe_aux()`,不发布 tail、只置 `cq_flush`;溢出时 `io_cqe_overflow()` 内部临时拿 `completion_lock`。两者返回 `true` 表示已进环或已进溢出链表。

### 4.10 `io_uring/io_uring.c:688(io_cqring_add_overflow)` 与 `io_uring/io_uring.c:575(__io_cqring_overflow_flush)` —— 溢出的登记与按序回填

```c
	lockdep_assert_held(&ctx->completion_lock);

	if (!ocqe) {
		struct io_rings *r = ctx->rings;

		/*
		 * If we're in ring overflow flush mode, or in task cancel mode,
		 * or cannot allocate an overflow entry, then we need to drop it
		 * on the floor.
		 */
		WRITE_ONCE(r->cq_overflow, READ_ONCE(r->cq_overflow) + 1);
		set_bit(IO_CHECK_CQ_DROPPED_BIT, &ctx->check_cq);
		return false;
	}
	if (list_empty(&ctx->cq_overflow_list)) {
		set_bit(IO_CHECK_CQ_OVERFLOW_BIT, &ctx->check_cq);
		atomic_or(IORING_SQ_CQ_OVERFLOW, &ctx->rings->sq_flags);
	}
	list_add_tail(&ocqe->list, &ctx->cq_overflow_list);
	return true;
```

`io_alloc_ocqe()`(`io_uring/io_uring.c:714(io_alloc_ocqe)`)按 `cqe->flags & IORING_CQE_F_32 || CQE32` 决定是否多分配 16 字节,`kzalloc(ocq_size, gfp | __GFP_ACCOUNT)` 并记录 `io_uring_cqe_overflow` tracepoint(`io_uring/io_uring.c:728(trace_io_uring_cqe_overflow)`)。`io_cqring_add_overflow()` 必须在 `completion_lock` 下:链表由空变非空时才置 `OVERFLOW` 位并向应用公布 `IORING_SQ_CQ_OVERFLOW`;`ocqe == NULL` 表示分配失败或正处于取消/退出阶段,此时**丢弃** CQE:`cq_overflow++` 并置 `DROPPED` 位。`__io_cqring_overflow_flush()` 由四个入口调用(`io_cqring_do_overflow_flush()` 自己拿 `uring_lock`,`io_cqring_overflow_flush_locked()`/`io_iopoll_check()`/`io_cqring_overflow_kill()` 要求调用者持锁),CQ 全满且非销毁时直接返回,`dying = true` 时只释放链表项不写环;回填用 `io_get_cqe_overflow(ctx, &cqe, true, is_cqe32)` 绕过保序检查并 `memcpy`,每次释放后若 `need_resched()` 则临时放掉两把锁;链表清空后清 `OVERFLOW` 位与 `IORING_SQ_CQ_OVERFLOW`,最后 `io_cq_unlock_post()`。

### 4.11 `io_uring/wait.c:207(io_cqring_wait)` —— 等待循环的主体

```c
	if (unlikely(test_bit(IO_CHECK_CQ_OVERFLOW_BIT, &ctx->check_cq)))
		io_cqring_do_overflow_flush(ctx);

	rcu_read_lock();
	rings = io_get_rings(ctx);
	if (__io_cqring_events_user(ctx) >= min_events) {
		rcu_read_unlock();
		return 0;
	}

	init_waitqueue_func_entry(&iowq.wq, io_wake_function);
	iowq.wq.private = current;
	INIT_LIST_HEAD(&iowq.wq.entry);
	iowq.ctx = ctx;
	iowq.cq_tail = READ_ONCE(rings->cq.head) + min_events;
	iowq.cq_min_tail = READ_ONCE(rings->cq.tail);
	nr_wait = (int) iowq.cq_tail - READ_ONCE(rings->cq.tail);
	rcu_read_unlock();
	rings = NULL;
	iowq.nr_timeouts = atomic_read(&ctx->cq_timeouts);
	iowq.hit_timeout = 0;
	iowq.min_timeout = ext_arg->min_time;
	iowq.timeout = KTIME_MAX;
	start_time = io_get_time(ctx);
	/* ... ts_set:计算 timeout;sig:set_user_sigmask();io_napi_busy_loop() ... */
```

进入条件:非 IOPOLL 环的 `IORING_ENTER_GETEVENTS`,**不**持 `uring_lock`。`io_allowed_run_tw()`(`io_uring/tw.h:111(io_allowed_run_tw)`)拒绝非提交者任务在 DEFER_TASKRUN 环上等待(`-EEXIST`)。快速路径用 `__io_cqring_events_user()`(`io_uring/wait.h:53(__io_cqring_events_user)`)直接读环上的 `cq.tail/cq.head`,因为这里没有锁、不能用 `cached_cq_tail`。`iowq.cq_tail` 是目标值而非当前值,所以 `io_should_wake()` 里的 `dist >= 0` 意味着"至少 `min_events` 个新 CQE 或已被消费"。循环体(§3.5)退出后,只要环里还有未消费 CQE(`cq.head != cq.tail`),就把 `-ETIME`/`-EINTR` 吞掉返回 0——让应用优先收割。

### 4.12 `io_uring/wait.c:72(io_cqring_min_timer_wakeup)` 与 `io_uring/wait.c:132(io_cqring_schedule_timeout)` —— 最小等待的两段定时器

```c
	/* no general timeout, or shorter (or equal), we are done */
	if (iowq->timeout == KTIME_MAX ||
	    ktime_compare(iowq->min_timeout, iowq->timeout) >= 0)
		goto out_wake;
	/* Work we need to run. ... Carry on with the normal one if it doesn't. */
	if (io_has_work(ctx)) {
		iowq->min_timeout = 0;
		iowq->cq_tail = iowq->cq_min_tail + 1;
		wake_up_process(iowq->wq.private);
		return HRTIMER_NORESTART;
	}
	/* 自等待以来 cq.tail 有变化,或环里已有 CQE → 唤醒 */
	scoped_guard(rcu) {
		struct io_rings *rings = io_get_rings(ctx);

		if (iowq->cq_min_tail != READ_ONCE(rings->cq.tail))
			goto out_wake;
		/* if we have any events and min timeout expired, we're done */
		if (io_cqring_events(ctx))
			goto out_wake;
	}
	/* ... DEFER_TASKRUN:atomic_set(&ctx->cq_wait_nr, 1) ... */

	iowq->cq_tail = iowq->cq_min_tail + 1;	/* 此后任何新 CQE 都唤醒 */
	hrtimer_update_function(&iowq->t, io_cqring_timer_wakeup);
	hrtimer_set_expires(timer, iowq->timeout);
	return HRTIMER_RESTART;
```

`io_cqring_schedule_timeout()` 的对应部分:有 `min_timeout` 时用 `ktime_add_ns(iowq->min_timeout, start_time)` 启动上面这个函数,否则启动 `io_cqring_timer_wakeup()`;`hrtimer_start_expires()` 后若 `!READ_ONCE(iowq->hit_timeout)` 才 `schedule()`(可能在 `prepare_to_wait` 与启动之间就已到期);醒来后 `hrtimer_cancel()`、`destroy_hrtimer_on_stack()`、恢复 `TASK_RUNNING`,返回 `hit_timeout ? -ETIME : 0`。设计意图:`min_wait_usec` 给出"至少睡这么久"的窗口,期间到达的 CQE **不**唤醒(除非有工作要跑或已有事件),用于让高频小请求攒成一批再返回用户态;窗口到期后若还没有 CQE 且有普通超时,就把定时器改写成普通超时函数、把目标降到"任意 1 个新 CQE",此后任何完成都能唤醒。

### 4.13 `io_uring/io_uring.c:2586(io_get_ext_arg)` —— 解析 `IORING_ENTER_*` 参数

```c
	ext_arg->iowait = !(flags & IORING_ENTER_NO_IOWAIT);

	/* If EXT_ARG isn't set, then we have no timespec and the argp pointer
	 * is just a pointer to the sigset_t. */
	if (!(flags & IORING_ENTER_EXT_ARG)) {
		ext_arg->sig = (const sigset_t __user *) argp;
		return 0;
	}

	if (flags & IORING_ENTER_EXT_ARG_REG) {
		struct io_uring_reg_wait *w;

		if (ext_arg->argsz != sizeof(struct io_uring_reg_wait))
			return -EINVAL;
		w = io_get_ext_arg_reg(ctx, argp);
		if (IS_ERR(w))
			return PTR_ERR(w);

		if (w->flags & ~IORING_REG_WAIT_TS)
			return -EINVAL;
		ext_arg->min_time = READ_ONCE(w->min_wait_usec) * NSEC_PER_USEC;
		ext_arg->sig = u64_to_user_ptr(READ_ONCE(w->sigmask));
		ext_arg->argsz = READ_ONCE(w->sigmask_sz);
		/* ... IORING_REG_WAIT_TS:READ_ONCE(w->ts.*) 填 ts,ts_set = true ... */
		return 0;
	}
	/* ... EXT_ARG:校验 argsz,拷入 sigmask、sigmask_sz、min_wait_usec、ts ... */
```

三种形态:无 `EXT_ARG` 时 `argp` 只是 `sigset_t *`(兼容旧接口);`EXT_ARG` 时 `argsz` 必须等于 `sizeof(struct io_uring_getevents_arg)`,`ts` 为 0 表示无超时,否则 `get_timespec64()`,`CONFIG_64BIT` 下用 `user_access_begin/unsafe_get_user` 少一次范围检查;`EXT_ARG_REG` 时 `argp` 是注册等待区内的字节偏移,`io_get_ext_arg_reg()`(`io_uring/io_uring.c:2551(io_get_ext_arg_reg)`)校验对齐(`% sizeof(long)`)、`check_add_overflow` 与 `end <= ctx->cq_wait_size`(同时排除了未注册时 `cq_wait_size == 0` 的情况),再 `array_index_nospec` 收窄。注册区内存是用户态可写的,所以全部 `READ_ONCE`。`io_validate_ext_arg()`(`io_uring/io_uring.c:2570(io_validate_ext_arg)`)是 IOPOLL 环用的简化版:`EXT_ARG`/`EXT_ARG_REG` 一律 `-EINVAL`(IOPOLL 自旋等待不支持超时)。

### 4.14 `io_uring/io_uring.c:1298(io_iopoll_check)` —— IOPOLL 环的"等待"

```c
	check_cq = READ_ONCE(ctx->check_cq);
	if (unlikely(check_cq)) {
		if (check_cq & BIT(IO_CHECK_CQ_OVERFLOW_BIT))
			__io_cqring_overflow_flush(ctx, false);
		/*
		 * Similarly do not spin if we have not informed the user of any
		 * dropped CQE.
		 */
		if (check_cq & BIT(IO_CHECK_CQ_DROPPED_BIT))
			return -EBADR;
	}
	if (io_cqring_events(ctx))
		return 0;

	do {
		int ret = 0;

		/* ... iopoll_list 为空或有 task_work:io_run_local_work_locked();
		 *     仍为空则放 uring_lock、io_run_task_work()、重新拿锁 ... */
		ret = io_do_iopoll(ctx, !min_events);
		if (unlikely(ret < 0))
			return ret;

		if (task_sigpending(current))
			return -EINTR;
		if (need_resched())
			break;
	} while (io_cqring_events(ctx) < min_events);

	return 0;
```

持 `uring_lock` 调用(由 `io_uring_enter()` 的 `iopoll_locked` 标签处保证)。与 `io_cqring_wait()` 的差别:不睡眠等待 CQE,而是反复驱动设备;`io_do_iopoll(ctx, force_nonspin = !min_events)`——`min_events == 0` 时只收割不自旋。`io_cqring_events()` 用 `cached_cq_tail`,因为 IOPOLL 环的 CQE 只在 `uring_lock` 下由本任务投递。循环中临时放锁跑 task_work 的原因见函数注释(被 punt 到工作队列的提交也在等这把锁)。`need_resched()` 时跳出返回 0(可能尚无 `min_events` 个 CQE,应用会再次进入)。

### 4.15 `io_uring/io_uring.c:981(io_req_complete_post)` —— io-wq 线程的直接完成

```c
	/* All execution paths but io-wq use the deferred completions by
	 * passing IO_URING_F_COMPLETE_DEFER and thus should not end up here. */
	if (WARN_ON_ONCE(!(issue_flags & IO_URING_F_IOWQ)))
		return;

	/* Handle special CQ sync cases via task_work. ... */
	if ((ctx->int_flags & IO_RING_F_LOCKLESS_CQ) ||
	    (req->flags & (REQ_F_REISSUE | REQ_F_IO_DRAIN))) {
defer_complete:
		req->io_task_work.func = io_req_task_complete;
		io_req_task_work_add(req);
		return;
	}

	io_cq_lock(ctx);
	if (!(req->flags & REQ_F_CQE_SKIP))
		completed = io_fill_cqe_req(ctx, req);
	io_cq_unlock_post(ctx);

	if (!completed)
		goto defer_complete;
	/* ... req_ref_put(req):io-wq 仍持有一个引用,这里不释放 ... */
```

只应从 io-wq(`IO_URING_F_IOWQ`,即 `io_wq_submit_work()` 以 `IO_URING_F_UNLOCKED | IO_URING_F_IOWQ` 调用 `io_issue_sqe()`)到达;其它路径都带 `IO_URING_F_COMPLETE_DEFER` 走 `io_req_complete_defer()`(`io_uring/io_uring.h:554(io_req_complete_defer)`,把请求挂到 `compl_reqs`)。三种情况改为投递 task_work:`LOCKLESS_CQ` 环(CQE 必须由提交者任务投递)、`REQ_F_REISSUE`(重试应由原任务上下文完成)、`REQ_F_IO_DRAIN`(drain 的结束需在 `uring_lock` 下处理)。直接投递时拿 `completion_lock`、跳过 `CQE_SKIP` 请求、`io_cq_unlock_post()` 发布;环满也退回 task_work(由后续 `__io_submit_flush_completions()` 溢出)。

## 5. 配置与开关

| 项 | 位置 | 作用 |
|---|---|---|
| `CONFIG_IO_URING` | `init/Kconfig:1965`(`default y`,`select IO_WQ`) | 整个 io_uring 子系统 |
| `CONFIG_IO_URING_ZCRX` / `CONFIG_IO_URING_BPF` / `CONFIG_IO_URING_BPF_OPS` | `io_uring/Kconfig:6`、`io_uring/Kconfig:12`、`io_uring/Kconfig:17`(均 `def_bool y`) | 零拷贝接收、BPF 过滤器、BPF struct_ops;后两者影响 `io_uring_enter()` 的 `io_has_loop_ops()` 分支与 `io_submit_sqe()` 的 `ctx->bpf_filters` 检查(16 篇) |
| `CONFIG_IO_URING_MOCK_FILE` / `CONFIG_GCOV_PROFILE_URING` | `init/Kconfig:1987`、`init/Kconfig:1974` | 测试用 mock 文件(实验性)、GCOV 覆盖率 |
| `kernel.io_uring_disabled` / `kernel.io_uring_group` | `io_uring/io_uring.c:134(kernel_io_uring_disabled_table)`,`io_uring/io_uring.c:3224(io_uring_allowed)`,`Documentation/admin-guide/sysctl/kernel.rst:496(io_uring_disabled)` | 0 允许;1 仅 `CAP_SYS_ADMIN` 或指定组;2 全禁(`-EPERM`);只影响 `io_uring_setup(2)` |
| `CONFIG_PROVE_LOCKING` / `CONFIG_KASAN` | — | 前者启用 `io_lockdep_assert_cq_locked()` 断言;后者让 `io_req_add_to_cache()` 对回收请求做 poisoning |
| `CONFIG_NET_RX_BUSY_POLL` / `CONFIG_PREEMPT_RT` / `CONFIG_COMPAT` / `CONFIG_64BIT` / `CONFIG_SMP` | — | NAPI 字段与 `io_napi_busy_loop()`(06 篇)/ rt 任务用 `HRTIMER_MODE_ABS_HARD` / compat sigmask 与 `IO_RING_F_COMPAT` / `io_get_ext_arg()` 的 `unsafe_get_user` 快路径 / `rings_size()` 把 `cqes[]` 对齐到 `SMP_CACHE_BYTES` |

运行期开关(setup 标志,见 §2.2–2.3 与 01 篇):`IORING_SETUP_CQSIZE`、`IORING_SETUP_CLAMP`、`IORING_SETUP_SQE128`/`CQE32`/`SQE_MIXED`/`CQE_MIXED`、`IORING_SETUP_NO_SQARRAY`/`SQ_REWIND`、`IORING_SETUP_SUBMIT_ALL`、`IORING_SETUP_IOPOLL`、`IORING_SETUP_DEFER_TASKRUN`/`SINGLE_ISSUER`/`COOP_TASKRUN`/`TASKRUN_FLAG`(决定 `int_flags` 与 `cq_wait` 唤醒策略)、`IORING_SETUP_R_DISABLED`。应用可见特性位在 `io_uring/io_uring.h:36(IORING_FEAT_FLAGS)` 中一次列出。

tracepoint(定义在 `include/trace/events/io_uring.h`,需 `CONFIG_TRACEPOINTS`;经 `/sys/kernel/tracing/events/io_uring/` 或 `perf trace` 观察):

| tracepoint | 触发点 | 参数 |
|---|---|---|
| `io_uring_submit_req` | `include/trace/events/io_uring.h:364(TRACE_EVENT)`,调用点 `io_uring/io_uring.c:1985(trace_io_uring_submit_req)` | `ctx, req, user_data, opcode, flags, sq_thread` |
| `io_uring_complete` | `include/trace/events/io_uring.h:321(TRACE_EVENT)`,调用点 `io_uring/io_uring.h:339(trace_call__io_uring_complete)`、`io_fill_cqe_aux()`/`io_fill_cqe_aux32()` | `ctx, req(可为 NULL), user_data, res, cflags, extra1, extra2` |
| `io_uring_cqring_wait` | `include/trace/events/io_uring.h:255(TRACE_EVENT)`,调用点 `io_uring/wait.c:273(trace_io_uring_cqring_wait)` | `ctx, min_events` |
| `io_uring_cqe_overflow` | `include/trace/events/io_uring.h:565(TRACE_EVENT)`,调用点 `io_uring/io_uring.c:728(trace_io_uring_cqe_overflow)` | `ctx, user_data, res, cflags, ocqe` |
| `io_uring_req_failed` | `include/trace/events/io_uring.h:490(TRACE_EVENT)`,调用点 `io_uring/io_uring.c:1938(trace_io_uring_req_failed)` | 请求初始化失败:`sqe, req, ret` 等 |
| `io_uring_local_work_run` / `io_uring_task_work_run` | `io_uring/tw.c:374(trace_io_uring_local_work_run)`、`io_uring/tw.c:124(trace_io_uring_task_work_run)` | 本地/普通 task_work 运行次数(15 篇) |

## 6. 与其他模块的交互

- **上游入口**:`io_uring_enter(2)` ← 应用;SQPOLL 线程 `io_uring/sqpoll.c:223(__io_sq_thread)` 与 BPF loop(`io_uring/loop.c:75(io_run_loop)`)也调用 `io_submit_sqes()`/`io_cqring_overflow_flush_locked()`,见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md)、[16-io-uring-bpf.md](./16-io-uring-bpf.md)。ring fd 的 `poll()` 与 mmap 见 [01-io-uring-setup.md](./01-io-uring-setup.md)、[13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)。
- **提交下游**:`io_submit_sqes()` → `io_submit_sqe()` → `io_init_req()`/`io_queue_sqe()` → 各 opcode 的 `->issue()`(`io_uring/opdef.c`,见 [03-io-uring-request.md](./03-io-uring-request.md)、[04-io-uring-opdef.md](./04-io-uring-opdef.md));需要阻塞的请求交给 io-wq([05-io-uring-io-wq.md](./05-io-uring-io-wq.md));plug 机制见 [../block/03-block-blk-mq.md](../block/03-block-blk-mq.md)。
- **完成上游**:所有 opcode 的完成路径通过 `io_req_set_res()` + `io_req_complete_defer()`(内联/task_work)或 `io_req_complete_post()`(io-wq)汇入本篇;multishot 类型(poll/recv/accept/timeout/URING_CMD)用 `io_req_post_cqe()`,见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[11-io-uring-net.md](./11-io-uring-net.md)、[10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md);IOPOLL 的设备轮询 `io_do_iopoll()` 见 [09-io-uring-rw.md](./09-io-uring-rw.md);超时请求通过 `cq_timeouts` 与 `io_flush_timeouts()`、eventfd 通过 `io_eventfd_signal()` 参与完成通知,见 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md);`MSG_RING` 跨环投递 aux CQE 见 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)。
- **task_work**:延迟完成的实际执行者是 task_work(`io_run_task_work()`、`io_run_local_work()`),`cq_wait_nr` 懒唤醒协议的两端分别在 `io_uring/tw.c:182(io_req_local_work_add)` 与 `io_uring/wait.h:24(io_cq_wait_arm)`,见 [15-io-uring-task-work.md](./15-io-uring-task-work.md)。
- **溢出与取消/退出**:`io_cqring_overflow_kill()` 在 `io_uring/io_uring.c:2259(io_cqring_overflow_kill)`(`io_ring_ctx_free()`)与 `io_uring/io_uring.c:2431(io_cqring_overflow_kill)`(`io_ring_exit_work()`)中调用,见 [01-io-uring-setup.md](./01-io-uring-setup.md)、[14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)。
- **注册资源**:`IORING_ENTER_REGISTERED_RING` 依赖 `IORING_REGISTER_RING_FDS`([07-io-uring-rsrc.md](./07-io-uring-rsrc.md));`IORING_ENTER_EXT_ARG_REG` 依赖 `IORING_REGISTER_MEM_REGION` 注册的 `param_region`([17-io-uring-misc.md](./17-io-uring-misc.md))。
- **内核基础设施**:等待队列/独占唤醒(`prepare_to_wait_exclusive`、`autoremove_wake_function`、`wq_has_sleeper`)见 [../sync/49-wait-queue.md](../sync/49-wait-queue.md);`smp_store_release/smp_load_acquire`、`atomic_t`、`set_release` 见 [../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md);信号掩码与 `-EINTR`/`ERESTART*` 处理(`io_fixup_restart_res()` 把 `ERESTARTSYS` 改成 `-EINTR`)见 [../process/58-signal.md](../process/58-signal.md);系统调用入口与用户态/内核态边界见 [../syscall/10-syscall.md](../syscall/10-syscall.md)、[../syscall/09-user-kernel.md](../syscall/09-user-kernel.md);共享内存在页表中的映射见 [../memory/11-mm-page-table.md](../memory/11-mm-page-table.md);与 [../fs/04-fs-aio.md](../fs/04-fs-aio.md) 的 `io_getevents(2)` 相比,io_uring 的收割不需要系统调用,这是两者最本质的差别。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
|---|---|---|
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交/完成主干(本篇) |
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

- 本树的 `Documentation/` 下没有专门的 io_uring 核心文档;相关的只有 `Documentation/admin-guide/sysctl/kernel.rst`(`io_uring_disabled`/`io_uring_group`)与 `Documentation/filesystems/fuse/fuse-io-uring.rst`(FUSE 的 `URING_CMD` 通道,属于 10 篇)。
- `io_uring/io_uring.c:7` 文件头关于应用/内核内存序配对的注释,以及它指向的 liburing 仓库示例(`git://git.kernel.org/pub/scm/linux/kernel/git/axboe/liburing.git`)。
- `include/uapi/linux/io_uring.h` 中各结构体与标志的注释,是本篇 uAPI 语义的第一手依据。
- 外部手册页:`io_uring_setup(2)`、`io_uring_enter(2)`、`io_uring_register(2)`(man-pages 项目),与本文对照时以本树源码为准。
- 对比阅读:[../fs/04-fs-aio.md](../fs/04-fs-aio.md)(传统 AIO 的完成环与 `io_getevents(2)`)、[../fs/03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)(ring fd 上的 epoll 与 `EPOLL_URING_WAKE`)、[../sync/49-wait-queue.md](../sync/49-wait-queue.md)、[../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md)。
