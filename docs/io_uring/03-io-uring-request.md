# 03 请求生命周期与链接

> **对应源码**:`io_uring/io_uring.c`、`io_uring/io_uring.h`、`io_uring/refs.h`、`io_uring/alloc_cache.h`、`io_uring/alloc_cache.c`、`include/linux/io_uring_types.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 里每一个用户提交的 SQE(submission queue entry,提交队列项)在内核中都对应一个 `struct io_kiocb`(下称"请求")。它同时是三种身份:提交期的上下文(缓存 `opcode`、`user_data`、文件指针、凭证与标志位)、执行期的载体(嵌入的 `io_wq_work` 让它能直接排进 io-wq 工作队列,`io_task_work` 让它能挂到 task_work(任务工作队列)上)、完成期的载体(`cqe` 字段预先填好,由 `io_fill_cqe_req()` 一次 `memcpy` 搬进 CQ 环)。本篇讲的就是这个对象从 `req_cachep` slab 里被批量分配、经 `io_init_req()` 校验与 `->prep()` 初始化、由 `io_queue_sqe()` 内联发起或分流到 armed poll / io-wq、最终在 `__io_submit_flush_completions()` 中投递 CQE 并回收的全过程,以及贯穿其间的三条控制流:link/hardlink 链、linked timeout(链接超时)与 drain(排空屏障)。

它在 io_uring 中处于**核心调度层**:上游是 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) 讲的 SQ/CQ 环与 `io_submit_sqes()` 的循环骨架,下游是 [04-io-uring-opdef.md](./04-io-uring-opdef.md) 的 opcode 定义表以及 09–14 各篇的具体 `->prep()`/`->issue()` 实现;横向依赖 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) 的 io-wq 线程池、[15-io-uring-task-work.md](./15-io-uring-task-work.md) 的 task_work 投递/运行和 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) 的 poll 与 timeout。入口有两个:`io_uring_enter(2)`(`io_uring/io_uring.c:2694(io_uring_enter)`)与 SQPOLL 线程(`io_uring/sqpoll.c:303(io_sq_thread)`),二者都在持有 `ctx->uring_lock` 的前提下调用 `io_submit_sqes()`(`io_uring/io_uring.c:2108(io_submit_sqes)`)。

全文按"数据结构(§2)→ 端到端流程与状态机(§3)→ 逐函数走读(§4)→ 配置与 tracepoint(§5)→ 模块交互(§6)"展开。请求引用计数(`refs.h`)与 per-context 对象缓存(`alloc_cache`)代码很少,却是理解"请求何时真正被释放"、"为什么释放请求必须回到任务上下文"的关键,分别在 §4.2、§4.3 讲。

## 2. 关键数据结构

### 2.1 `struct io_kiocb`:一个 SQE 的内核化身

定义于 `include/linux/io_uring_types.h:765(struct io_kiocb)`。字段按用途分组如下:

| 字段 | 类型 | 含义与读写者 |
| ---- | ---- | ----------- |
| `file` / `cmd` | `union { struct file *file; struct io_cmd_data cmd; }`(`:773`) | `cmd.data[56]` 被 opcode 的私有结构体以 overlay 方式复用,见 §2.2。`file` 在 `io_init_req()` 清空,`io_assign_file()` 或 opcode prep 填入,`io_put_file()` 释放 |
| `opcode` | `u8`(`:777`) | `io_init_req()` 用 `READ_ONCE(sqe->opcode)` 读入并经 `array_index_nospec()` 钳位;此后所有 `io_issue_defs[req->opcode]`/`io_cold_defs[...]` 查表都依赖它 |
| `iopoll_completed` | `u8`(`:779`) | 仅 `IORING_SETUP_IOPOLL` 的读写请求使用:发起前置 0,块层完成回调 `smp_store_release()` 置 1(`io_uring/rw.c:612`),`io_do_iopoll()` 据此收割(见 09) |
| `buf_index` | `u16`(`:784`) | 双重身份:fixed buffer 索引(由 opcode prep 从 `sqe->buf_index` 读),或 `IOSQE_BUFFER_SELECT` 时 `io_init_req()` 从 `sqe->buf_group` 读入的 buffer group(见 07、08) |
| `flags` | `io_req_flags_t`(u64 位域,`:787`) | `REQ_F_*`,低 8 位直接复用 `IOSQE_*` 的数值;全表见 §2.4 |
| `cqe` | `struct io_cqe`(`:789`) | 完成结果的"预填槽":`user_data` 由 `io_init_req()` 写入,`res`/`flags` 由 `io_req_set_res()` 写入,`flags` 的空间在提交期先以 `fd` 的身份暂存 `sqe->fd` |
| `ctx` / `tctx` | `struct io_ring_ctx *` / `struct io_uring_task *`(`:791`) | 所属 ring 与所属任务(`current->io_uring`),`io_init_req()` 一开始就写;`tctx` 决定 io-wq 实例、task_work 队列和任务引用计数 |
| `kbuf` / `buf_node` | `union`(`:796`) | `REQ_F_BUFFER_SELECTED` 有效时指向选中的 legacy provided buffer;`REQ_F_BUF_NODE` 有效时指向 fixed buffer 的 `io_rsrc_node`,由 `io_req_put_rsrc_nodes()` 归还 |
| `comp_list` / `apoll_events` | `union`(`:803`) | `comp_list` 是侵入式单链表节点:请求空闲时串在 `submit_state.free_list`,完成后串在 `submit_state.compl_reqs`;armed poll 期间这块内存复用为关心的事件掩码 |
| `file_node` | `struct io_rsrc_node *`(`:808`) | `REQ_F_FIXED_FILE` 时由 `io_file_get_fixed()` 设置,指向被引用的 file slot;`io_req_put_rsrc_nodes()` 减引用 |
| `refs` | `atomic_t`(`:810`) | 请求引用计数,**仅当 `REQ_F_REFCOUNT` 置位时有效**,见 §2.5 与 §4.3 |
| `cancel_seq_set` | `bool`(`:811`) | 是否已记录取消序列号:`io_cancel_match_sequence()`(`io_uring/cancel.h:41`)用它让同一次 `IORING_OP_ASYNC_CANCEL` 不重复匹配同一请求(见 14) |
| `io_task_work` / `iopoll_start` | `union`(`:813`) | 前者是 task_work 节点(`llist_node` + 回调),是"把请求交回任务上下文"的唯一通道;后者记录 hybrid iopoll 的起始时间。二者互斥:iopoll 请求不排 task_work |
| `hash_node` / `iopoll_node` / `rcu_head` | `union`(`:822`) | 分别用于挂在 `cancel_table` 哈希桶(poll 与 armed poll 请求)、挂在 `ctx->iopoll_list`、以及 msg_ring 用 `kfree_rcu()` 释放"伪造请求"(`io_uring/msg_ring.c:79`) |
| `apoll` | `struct async_poll *`(`:831`) | armed poll 的 `poll_table` + 等待队列条目,来自 `ctx->apoll_cache`;仅 `REQ_F_POLLED` 有效时访问 |
| `async_data` | `void *`(`:833`) | opcode 的异步执行状态(`struct io_async_rw`、`io_async_msghdr`、`io_async_cmd`、`io_timeout_data`…),由 `io_uring_alloc_async_data()` 分配,`REQ_F_ASYNC_DATA` 守护 |
| `poll_refs` | `atomic_t`(`:835`) | poll 所有权计数:0 表示无人在等,1 表示 task_work 持有;低位还编码 cancel/retry 标志(见 13) |
| `link` | `struct io_kiocb *`(`:836`) | 单指针链接链,只有链头之后的节点使用;`io_submit_sqe()` 组链、`io_req_find_next()` 摘链 |
| `creds` | `const struct cred *`(`:838`) | `REQ_F_CREDS` 有效时的自定义凭证:来自 `sqe->personality`(`io_init_req()`)或 `io_prep_async_work()` 记录的 `get_current_cred()` |
| `work` | `struct io_wq_work`(`:839`) | 嵌入的 io-wq 工作项(`list`、`flags`、`cancel_seq`),`io_prep_async_work()` 初始化;`offsetof(struct io_kiocb, work)` 同时是 slab freepointer 的位置(§4.1) |
| `big_cqe` | `struct io_big_cqe { extra1, extra2 }`(`:841`) | CQE32 的 `big_cqe[2]` 预填槽,`io_req_set_res32()` 写,`io_fill_cqe_req()` 搬运后清零 |

一个值得注意的约定是:**slab 分配用 `__GFP_ZERO`,`io_init_req()` 只重置一部分字段**(`ctx`/`opcode`/`flags`/`cqe.user_data`/`file`/`tctx`/`cancel_seq_set`/`async_data`,`io_uring/io_uring.c:1821`)。其余字段要么由 `->prep()`/`->issue()` 重新赋值,要么受某个 `REQ_F_*` 位守护,而 `io_clean_op()` 在回收前统一清掉 `IO_REQ_CLEAN_FLAGS` 这组位(`io_uring/io_uring.c:107(IO_REQ_CLEAN_FLAGS)`)。因此"复用一个旧请求"与"拿到一个全新对象"对所有 opcode 是等价的。

### 2.2 `io_cmd_data` 与 `io_kiocb_to_cmd()`

```c
struct io_cmd_data {
	struct file		*file;
	/* each command gets 56 bytes of data */
	__u8			data[56];
};

static inline void io_kiocb_cmd_sz_check(size_t cmd_sz)
{
	BUILD_BUG_ON(cmd_sz > sizeof(struct io_cmd_data));
}
#define io_kiocb_to_cmd(req, cmd_type) ( \
	io_kiocb_cmd_sz_check(sizeof(cmd_type)) , \
	((cmd_type *)&(req)->cmd) \
)
```

`include/linux/io_uring_types.h:745(struct io_cmd_data)`、`:755(io_kiocb_to_cmd)`。每个 opcode 的私有结构体(如 `struct io_timeout`、`struct io_nop`、`struct io_uring_cmd`)都把 `struct file *file` 放在第一个成员,然后 overlay 到 `req->cmd` 上;编译期由 `BUILD_BUG_ON` 保证不超过 64 字节。这样 `req->file` 与 `io_kiocb_to_cmd(req, struct io_xxx)->file` 是同一个存储单元,核心代码不必知道 opcode 类型就能 `fput()`。需要跨异步执行阶段保留的数据(iov、迭代器等)不放在这里,而是放在 `async_data` 指向的、从 `ctx->rw_cache` 等 per-context 缓存分配的对象里(§2.6)。

### 2.3 `struct io_cqe` 与"预填 CQE"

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

`include/linux/io_uring_types.h:731(struct io_cqe)`。它与 uAPI 的 `struct io_uring_cqe` 布局相同,所以 `io_fill_cqe_req()`(`io_uring/io_uring.h:320(io_fill_cqe_req)`)只需 `memcpy(cqe, &req->cqe, sizeof(*cqe))`;`user_data` 在提交时写入、`res`/`flags` 在完成时写入,因此 CQE 的三个字段在请求生命周期内是分两次填好的。`fd`/`flags` 共用一块内存是因为提交期需要暂存 `sqe->fd` 供 `io_assign_file()` 延后查文件(§3.3),而完成期这块内存改存 `IORING_CQE_F_*`。

### 2.4 `REQ_F_*` 标志全表

`include/linux/io_uring_types.h:578` 起的匿名枚举定义了位号,**bit 0–7 直接等于对应的 `IOSQE_*_BIT`**(`include/uapi/linux/io_uring.h:144`),内部标志从 `REQ_F_FAIL_BIT = 8` 开始;`:628` 把它们包装成 `typedef u64 __bitwise io_requring_flags_t` 风格的 `io_req_flags_t`,让 `req->flags` 只能和 `REQ_F_*` 常量按位或。`io_init_req()` 正是利用前 8 位数值相同这一点,把 `sqe->flags` 强制转换后整体赋给 `req->flags`(`io_uring/io_uring.c:1814`)。下表按功能分组,列出"谁置位 / 谁消费"。

**(1) 低 8 位:来自 SQE 的用户标志**

| 标志(bit) | 来源 | 谁消费 | 说明 |
| ---------- | ---- | ------ | ---- |
| `REQ_F_FIXED_FILE`(0) | `IOSQE_FIXED_FILE` | `io_assign_file()` 走 `io_file_get_fixed()`;`io_put_file()` 不 `fput()`;`io_prep_async_work()` 不再计算文件属性 | fd 是 `ctx->file_table` 的索引,见 07 |
| `REQ_F_IO_DRAIN`(1) | `IOSQE_IO_DRAIN`;`io_init_drain()` 给链头、`io_init_req()` 给"链后的下一个请求"补置 | `io_queue_sqe_fallback()` → `io_drain_req()`;`io_req_complete_post()` 把完成推迟到 task_work;`io_queue_deferred()`/`io_drain_req_completed()` | 见 §3.6 |
| `REQ_F_LINK`(2) | `IOSQE_IO_LINK`;`io_submit_fail_init()`/`io_queue_sqe_fallback()` 会把 HARDLINK 降级为它 | `io_submit_sqe()` 组链;`io_free_batch_list()`/`io_wq_put_work()` → `io_queue_next()`;`io_disarm_next()` 失败传播 | 失败时切断后继 |
| `REQ_F_HARDLINK`(3) | `IOSQE_IO_HARDLINK` | 同上;`io_disarm_next()` 在 `REQ_F_FAIL` 时**不**传播 | 失败不切断后继 |
| `REQ_F_FORCE_ASYNC`(4) | `IOSQE_ASYNC`;`io_init_drain()`/`io_init_req()`(drain 期间);不能内联完成的 opcode prep(如 `io_uring/fs.c:78`、`io_uring/advise.c:44`) | `io_submit_sqe()` → `io_queue_sqe_fallback()`;`io_req_task_submit()` → `io_queue_iowq()`;`io_prep_async_work()` 加 `IO_WQ_WORK_CONCURRENT`;`io_wq_submit_work()` 的 `needs_poll` | 强制走 io-wq |
| `REQ_F_BUFFER_SELECT`(5) | `IOSQE_BUFFER_SELECT`(`io_init_req()` 校验 `def->buffer_select` 后读 `buf_group`) | rw/net/uring_cmd/timeout 的 `->issue()` | 见 08 |
| `REQ_F_CQE_SKIP`(6) | `IOSQE_CQE_SKIP_SUCCESS`;`io_free_req()`(释放时不投 CQE);`io_fail_links()` | `__io_submit_flush_completions()`、`io_req_complete_post()` 跳过 CQE;`req_set_fail()` 失败时清除并改置 `REQ_F_SKIP_LINK_CQES` | 一旦使用,ring 永久 `IO_RING_F_DRAIN_DISABLED` |

**(2) 失败、取消与清理(bit 8–13)**

| 标志(bit) | 谁置位 | 谁消费 | 说明 |
| ---------- | ------ | ------ | ---- |
| `REQ_F_FAIL`(8) | `req_set_fail()`(`io_uring/io_uring.h:344(req_set_fail)`):`io_issue_sqe()` 看到 `cqe.res < 0`、`io_req_defer_failed()`、`req_fail_link_node()` 及各 opcode | `io_disarm_next()`(非 HARDLINK → `io_fail_links()`);`io_queue_sqe_fallback()`;`io_submit_sqe()` 决定走 fallback;`io_req_tw_fail_links()` 保留其 `cqe.res` | "此请求已失败"的唯一标记 |
| `REQ_F_INFLIGHT`(9) | `io_req_track_inflight()`:`io_file_get_normal()` 发现 fd 是 io_uring 文件、futex 请求(`io_uring/futex.c:170`) | `io_clean_op()` 递减 `tctx->inflight_tracked`;cancel 路径的 `io_match_linked()` 判定是否必须可靠取消 | 让 `io_uring_cancel` 可靠等待 |
| `REQ_F_CUR_POS`(10) | `io_uring/rw.c:473`:使用 `file->f_pos` 而非显式 offset | rw 完成时回写位置 | 见 09 |
| `REQ_F_NOWAIT`(11) | rw/net 的 prep:`RWF_NOWAIT`、`O_NONBLOCK` 且不 `SUPPORT_NOWAIT`(`io_uring/rw.c:858`) | `io_queue_async()`:`-EAGAIN` 直接失败;`io_wq_submit_work()` 不重试;`io_rw_should_reissue()` 返回假 | 禁止阻塞 |
| `REQ_F_LINK_TIMEOUT`(12) | `__io_prep_linked_timeout()` 给链头置位、timeout prep 给 timeout 请求置位 | `io_disarm_next()` → `__io_disarm_linked_timeout()`;`io_prep_async_link()` 需持 `timeout_lock`;cancel 路径 | "有/曾有 linked timeout" |
| `REQ_F_NEED_CLEANUP`(13) | 分配了需释放资源的 opcode prep(rw/net/fs/openclose/splice/statx/xattr/msg_ring/uring_cmd/rsrc) | `io_clean_op()` → `io_cold_defs[opcode].cleanup` | opcode 专属清理 |

**(3) 异步执行与 poll(bit 14–22)**

| 标志(bit) | 谁置位 | 谁消费 | 说明 |
| ---------- | ------ | ------ | ---- |
| `REQ_F_POLLED`(14) | `io_arm_apoll()`(`io_uring/poll.c:713(io_arm_apoll)`) | `io_free_batch_list()` 释放 `apoll` 回 `apoll_cache`;`io_req_alloc_apoll()` 复用 | 已挂到 poll 等待队列 |
| `REQ_F_IOPOLL_STATE`(15) | rw/uring_cmd 的 issue | hybrid iopoll:每个请求只阻塞一次 | 见 09 |
| `REQ_F_BUFFER_SELECTED`(16) | `io_kbuf_select_*` | `io_clean_op()` → `io_kbuf_drop_legacy()`;`io_put_kbuf()` | 见 08 |
| `REQ_F_BUFFER_RING`(17) | 从 pbuf ring 选中缓冲 | `io_put_kbuf()`/`io_kbuf_recycle_ring()` | 见 08 |
| `REQ_F_REISSUE`(18) | rw 异步完成返回 `-EAGAIN`/`-EOPNOTSUPP` 且 `io_rw_should_reissue()`(`io_uring/rw.c:482(io_rw_should_reissue)`) | `io_free_batch_list()` 清位并 `io_queue_iowq()` 重发;`__io_submit_flush_completions()`/`io_req_complete_post()` 不投 CQE;`io_drain_req_completed()` | 块层要求重新发起 |
| `REQ_F_CREDS`(19) | `io_init_req()`(personality)、`io_prep_async_work()`(记录当前 creds) | `__io_issue_sqe()` `override_creds()`/`revert_creds()`;`io_clean_op()` `put_cred()` | 自定义凭证 |
| `REQ_F_REFCOUNT`(20) | `__io_req_set_refcount()`:`io_wq_submit_work()`(2)、`__io_prep_linked_timeout()`(链头 1、timeout 2) | `req_ref_put_and_test()`/`req_ref_put_and_test_atomic()`;`io_free_batch_list()`、`io_wq_put_work()`、`io_req_complete_post()`;`io_free_req()` 清除 | 引用计数启用开关,见 §2.5 |
| `REQ_F_ARM_LTIMEOUT`(21) | timeout prep:被链接的那个请求 | `__io_issue_sqe()` → `__io_prep_linked_timeout()` → `io_queue_linked_timeout()`;`io_disarm_next()` | linked timeout 尚未武装 |
| `REQ_F_ASYNC_DATA`(22) | `io_uring_alloc_async_data()` 及各 opcode prep | `io_clean_op()` `kfree()`;`req_has_async_data()` | `async_data` 有效 |

**(4) 完成投递与 poll 状态(bit 23–28)**

| 标志(bit) | 谁置位 | 谁消费 | 说明 |
| ---------- | ------ | ------ | ---- |
| `REQ_F_SKIP_LINK_CQES`(23) | `req_set_fail()`(原本带 `CQE_SKIP`) | `io_fail_links()` 给后继置/清 `REQ_F_CQE_SKIP` | 失败链接不投 CQE |
| `REQ_F_SINGLE_POLL`(24)/`REQ_F_DOUBLE_POLL`(25) | `__io_queue_proc()` | `io_poll_remove_entries()` 等;`io_free_batch_list()` 释放 `apoll->double_poll` | 见 13 |
| `REQ_F_MULTISHOT`(26) | opcode prep(`io_uring/net.c:423`) | `io_wq_submit_work()` 禁止 io-wq 执行 multishot;`io_req_post_cqe()` | 多次完成 |
| `REQ_F_APOLL_MULTISHOT`(27) | rw/net/uring_cmd | `io_arm_apoll()` 不加 `EPOLLONESHOT`;`io_poll_check_events()` | armed poll 多发 |
| `REQ_F_CLEAR_POLLIN`(28) | net(`MSG_ERRQUEUE`) | `io_arm_poll_handler()` 去掉 `EPOLLIN` | 见 11 |

**(5) 文件属性(由 `io_file_get_flags()`/`io_slot_flags()` 计算,bit 29–32)**

| 标志(bit) | 谁置位 | 谁消费 | 说明 |
| ---------- | ------ | ------ | ---- |
| `REQ_F_SUPPORT_NOWAIT`(29) | `io_file_get_flags()`:`FMODE_NOWAIT` 或 `O_NONBLOCK`;fixed file 由 `io_slot_flags()` 从 slot 预存位恢复 | `io_prep_async_work()`、rw 的 `REQ_F_NOWAIT` 判定 | 文件支持非阻塞尝试 |
| `REQ_F_ISREG`(30) | `io_file_get_flags()`:`S_ISREG` | `io_prep_async_work()`:常规文件按 inode 哈希串行化 | 与 29 相邻(`BUILD_BUG_ON` 保证) |
| `REQ_F_POLL_NO_LAZY`(31) | poll/net(如 `EPOLLEXCLUSIVE`) | `__io_poll_execute()` 不加 `IOU_F_TWQ_LAZY_WAKE` | 不延迟唤醒 |
| `REQ_F_CAN_POLL`(32) | `io_file_can_poll()` 缓存 `file_can_poll()` 的结果 | `io_arm_poll_handler()`/`io_arm_apoll()` | 避免重复调用 `->poll` |

**(6) provided buffer / metadata / SQE 拷贝(bit 33–41)**

| 标志(bit) | 谁置位 | 谁消费 | 说明 |
| ---------- | ------ | ------ | ---- |
| `REQ_F_BL_EMPTY`(33) | kbuf:buffer list 为空 | kbuf/net 等待 buffer | 见 08 |
| `REQ_F_BL_NO_RECYCLE`(34) | rw(`REISSUE`)、kbuf | 不回收 provided buffer | 见 08 |
| `REQ_F_BUFFERS_COMMIT`(35) | kbuf 消耗 ring buffer | 释放时递增 ring tail | 见 08 |
| `REQ_F_BUF_NODE`(36) | `io_find_buf_node()`(`io_uring/rsrc.c:1266`) | `io_req_put_rsrc_nodes()` 归还 node | 见 07 |
| `REQ_F_BUF_MORE`(37) | kbuf | 增量消费 | 见 08 |
| `REQ_F_HAS_METADATA`(38) | rw attr prep | rw 元数据完整性路径 | 见 09 |
| `REQ_F_IMPORT_BUFFER`(40 之前为 39) | rsrc/rw/net | vectored fixed buffer 解析;`SEND_ZC` 首次 issue | 见 07、11 |
| `REQ_F_SQE_COPIED`(40) | `io_req_sqe_copy()` | uring_cmd:SQE 已拷到 `async_data` | 见 10 |
| `REQ_F_IOPOLL`(41) | rw/uring_cmd 的 issue(`IORING_SETUP_IOPOLL`) | `io_issue_sqe()` → `io_iopoll_req_issued()`;`io_wq_submit_work()` 的 `-EAGAIN` 重试;`io_poll_issue()` 拒绝 | 必须 iopoll 收割 |

`__REQ_F_LAST_BIT` 为 42,`io_uring_init()` 用 `BUILD_BUG_ON(__REQ_F_LAST_BIT > 8 * sizeof_field(struct io_kiocb, flags))` 保证不越界(`io_uring/io_uring.c:3344`)。

### 2.5 引用计数:何时需要 `refs`

```c
static inline void __io_req_set_refcount(struct io_kiocb *req, int nr)
{
	if (!(req->flags & REQ_F_REFCOUNT)) {
		req->flags |= REQ_F_REFCOUNT;
		atomic_set(&req->refs, nr);
	}
}
```

`io_uring/refs.h:51(__io_req_set_refcount)`。默认请求**没有**引用计数:`req_ref_put_and_test()` 在 `REQ_F_REFCOUNT` 未置位时直接返回 `true`(`io_uring/refs.h:28(req_ref_put_and_test)`),所以 `io_free_batch_list()` 对绝大多数请求零原子操作。只有当一个请求会被**两个以上执行上下文同时持有**时才开启计数,7.3.9 中仅有两处:

1. **io-wq 执行**:`io_wq_submit_work()` 开头 `__io_req_set_refcount(req, 2)`(`io_uring/io_uring.c:1585`),一份归 io-wq(`io_wq_put_work()` 释放),一份归请求完成路径;若已有计数则 `req_ref_get()` 再加一份。
2. **linked timeout**:`__io_prep_linked_timeout()` 给链头 `io_req_set_refcount(req)`(1)、给 timeout 请求 `__io_req_set_refcount(req->link, 2)`(`io_uring/io_uring.c:356`),后者分别由 `io_queue_linked_timeout()` 末尾的 `io_put_req()` 与超时触发路径释放。

arm poll 虽然也让请求离开当前上下文,但 poll.c 用的是独立的 `req->poll_refs`,不走 `refs`。`req_ref_get()`/`req_ref_put()` 都带 `WARN_ON_ONCE(req_ref_zero_or_close_to_overflow(req))`(`io_uring/refs.h:12`),这个从页引用计数借来的技巧把"计数为 0 或接近溢出"合并成一次比较。`io_free_req()` 会先清掉 `REQ_F_REFCOUNT` 再排队 task_work(`io_uring/io_uring.c:1070`),保证 `io_req_task_complete()` 之后的 `req_ref_put_and_test()` 返回真、请求必定被回收。

### 2.6 `issue_flags`(`IO_URING_F_*`)与 ring 级状态(`IO_RING_F_*`)

| 标志 | 值 | 含义 | 典型设置者 |
| ---- | -- | ---- | --------- |
| `IO_URING_F_COMPLETE_DEFER` | 1 | 完成走 `io_req_complete_defer()` 挂到 `compl_reqs`,而不是立即填 CQE | `io_queue_sqe()`、`io_poll_issue()` |
| `IO_URING_F_UNLOCKED` | 2 | 当前上下文**不持有** `uring_lock`,需要时由 `io_ring_submit_lock()` 自取 | `io_wq_submit_work()` |
| `IO_URING_F_MULTISHOT` | 4 | 从 poll 路径执行,请求不能被释放 | `io_poll_issue()` |
| `IO_URING_F_IOWQ` | 8 | 由 io-wq worker 执行:`io_req_complete_post()` 只接受这个组合 | `io_wq_submit_work()` |
| `IO_URING_F_INLINE` | 16 | 从提交路径内联执行,允许 `io_req_sqe_copy()` 读用户态 SQE | `io_submit_sqe()` |
| `IO_URING_F_NONBLOCK` | `INT_MIN` | 非阻塞尝试,用符号位判断更快 | `io_queue_sqe()`、`io_poll_issue()`、io-wq 的 `needs_poll` |

定义于 `include/linux/io_uring_types.h:30`(枚举 `io_uring_cmd_flags`),同枚举里 `IO_URING_F_SQE128`/`CQE32`/`IOPOLL`/`CANCEL`/`COMPAT` 是给 uring_cmd 与 compat 路径的上下文提示。与之相对,`IO_RING_F_*`(`include/linux/io_uring_types.h:313`)是 ring 级内部状态,本篇涉及:`IO_RING_F_DRAIN_ACTIVE`(drain 进行中,新请求全部延迟)、`IO_RING_F_DRAIN_NEXT`(drain 出现在链中间,链后的下一个请求要变成 drain)、`IO_RING_F_DRAIN_DISABLED`(用过 `IOSQE_CQE_SKIP_SUCCESS`,永久禁止 drain)、`IO_RING_F_LOCKLESS_CQ`(CQE 只由提交者任务投递,无需 `completion_lock`;`DEFER_TASKRUN` 非 IOPOLL 或 IOPOLL 时置位,`io_uring/io_uring.c:3097`)、`IO_RING_F_TASK_COMPLETE`(CQE 必须由提交者任务投递)与 `IO_RING_F_OP_RESTRICTED`(`io_check_restriction()` 要检查 opcode)。

### 2.7 周边结构

| 结构 | 定义位置 | 要点 |
| ---- | -------- | ---- |
| `struct io_wq_work` | `include/linux/io_uring_types.h:84` | `list`(io-wq 链表节点)+ `atomic_t flags`(`IO_WQ_WORK_CANCEL/HASHED/UNBOUND/CONCURRENT`,`io_uring/io-wq.h:10`)+ `cancel_seq`;注释写明把它放在 `io_kiocb` 的填充区以节省 4 字节 |
| `struct io_task_work` / `struct io_tw_req` / `io_tw_token_t` | `include/linux/io_uring_types.h:726`、`:720`、`:576` | task_work 节点 = `llist_node` + `io_req_tw_func_t func`;回调签名为 `void (*)(struct io_tw_req, io_tw_token_t tw)`,`tw` 是 `struct io_tw_state { bool cancel; }` 的别名,**只有核心 `tw.c` 能实例化**,以此在编译期保证回调运行时持有 `uring_lock`。投递/运行归 15 |
| `struct io_submit_link` / `struct io_submit_state` | `include/linux/io_uring_types.h:286`、`:291` | 每次提交批次的临时状态:`link.head/last` 正在组装的链,`free_list` 空闲请求栈,`compl_reqs` 待批量完成的请求,`plug/need_plug/submit_nr` 块层 plug |
| `struct io_defer_entry` | `io_uring/io_uring.h:124` | `defer_list` 上的节点:`list` + `req` |
| `struct io_alloc_cache` | `include/linux/io_uring_types.h:305` | `entries[]` 指针数组 + `nr_cached/max_cached/elem_size/init_clear`,见 §4.2 |
| `struct io_uring_task` | `include/linux/io_uring_types.h:142` | 任务级:`cached_refs`(任务引用缓存,§4.16)、`io_wq`、`task_list`(task_work mpsc 队列)、`inflight`(percpu 计数,cancel 用)、`inflight_tracked` |

## 3. 核心流程

### 3.1 提交主干:从 `io_submit_sqes()` 到 `def->issue()`

```text
io_uring_enter(2) / io_sq_thread()           io_uring/io_uring.c:2694 / io_uring/sqpoll.c:303   [持 uring_lock]
 └─ io_submit_sqes(ctx, nr)                  io_uring/io_uring.c:2108
     ├─ io_get_task_refs(left)               io_uring/io_uring.h:573    预取 left 个任务引用
     ├─ io_submit_state_start()              io_uring/io_uring.c:2042
     ├─ do { io_alloc_req → io_get_sqe → io_submit_sqe } while (--left)
     │    io_submit_sqe()                    io_uring/io_uring.c:1968
     │     ├─ io_init_req()                  io_uring/io_uring.c:1805   校验 + def->prep(sqe)
     │     ├─ io_submit_fail_init()          io_uring/io_uring.c:1931   失败:标记链头 REQ_F_FAIL
     │     ├─ 组链:link->head / link->last
     │     └─ io_queue_sqe(head, INLINE)     io_uring/io_uring.c:1742
     │          ├─ io_issue_sqe()            io_uring/io_uring.c:1490
     │          │    ├─ io_assign_file()     io_uring/io_uring.c:411    需要时才查文件
     │          │    ├─ __io_issue_sqe()     io_uring/io_uring.c:1457   creds / audit / linked timeout
     │          │    └─ IOU_COMPLETE → io_req_complete_defer()         io_uring/io_uring.h:554
     │          └─ ret != 0 → io_queue_async()                        io_uring/io_uring.c:1717
     │               ├─ 非 -EAGAIN → io_req_defer_failed()            io_uring/io_uring.c:1021
     │               ├─ IO_APOLL_READY → io_req_task_queue()          io_uring/io_uring.c:1132
     │               ├─ IO_APOLL_ABORTED → io_queue_iowq()            io_uring/io_uring.c:437
     │               └─ IO_APOLL_OK:留在 poll 等待队列
     ├─ io_submit_state_end()                io_uring/io_uring.c:2027  未闭合的链走 fallback,再刷完成
     │    └─ __io_submit_flush_completions() io_uring/io_uring.c:1221
     │         ├─ io_fill_cqe_req() 逐个填 CQE                       io_uring/io_uring.h:320
     │         ├─ io_free_batch_list()       io_uring/io_uring.c:1158
     │         │    ├─ io_queue_next() → io_req_task_queue(nxt)       io_uring/io_uring.c:1138
     │         │    └─ io_clean_op / io_put_file / io_put_task / io_req_add_to_cache
     │         └─ io_queue_deferred()        io_uring/io_uring.c:498   drain 释放后续请求
     └─ io_commit_sqring()                   io_uring/io_uring.c:2052  一次性发布 sq.head
```

三个阶段的关键决策点:(a) `io_init_req()` 返回非零意味着 SQE 本身非法(未知 opcode、非法 flags、越界的 personality 等),错误经 `io_submit_fail_init()` 回填成一个 `-EINVAL`/`-EACCES` 的 CQE,除非设置了 `IORING_SETUP_SUBMIT_ALL`,本次 `io_submit_sqes()` 到此为止(`io_uring/io_uring.c:2134`);(b) `def->issue()` 的返回值只有四种语义:`IOU_COMPLETE`(0,结果已在 `req->cqe`)、`IOU_ISSUE_SKIP_COMPLETE`(`-EIOCBQUEUED`,已被下层接管)、`IOU_RETRY`(`-EAGAIN`,需要等就绪后重试)、`IOU_REQUEUE`(`-3072`,重排 task_work,仅 multishot poll 使用),定义在 `io_uring/io_uring.h:102`;(c) "完成"几乎总是**延迟**的:除 io-wq 外的所有路径都带 `IO_URING_F_COMPLETE_DEFER`,把请求挂到 `compl_reqs`,由 `__io_submit_flush_completions()` 在 `uring_lock` 下批量填 CQE、批量释放。

### 3.2 请求状态机

```mermaid
stateDiagram-v2
    state "空闲栈 submit_state.free_list" as Free
    state "已初始化(init/prep 完成)" as Init
    state "链接组装中(link->head/last)" as Linked
    state "发起中(def->issue)" as Issue
    state "armed poll(挂在 poll 等待队列)" as Poll
    state "io-wq 队列 / worker 执行中" as IOWQ
    state "defer_list(等待 drain)" as Defer
    state "compl_reqs(已填 CQE,待批量释放)" as Done
    state "task_work 队列(io_task_work)" as TW
    [*] --> Free : __io_alloc_req_refill() 批量分配 8 个
    Free --> Init : io_alloc_req() → io_submit_sqe() → io_init_req() + def->prep()
    Init --> Done : init 失败 → io_submit_fail_init() → io_req_defer_failed()
    Init --> Linked : 带 IOSQE_IO_LINK/HARDLINK 且链未结束
    Linked --> Issue : 链尾到达 → io_queue_sqe(head, IO_URING_F_INLINE)
    Init --> Issue : 普通请求 → io_queue_sqe(req, IO_URING_F_INLINE)
    Init --> IOWQ : REQ_F_FORCE_ASYNC → io_queue_sqe_fallback() → io_queue_iowq()
    Init --> Defer : IO_RING_F_DRAIN_ACTIVE → io_drain_req()
    Issue --> Done : 返回 IOU_COMPLETE → io_req_complete_defer()
    Issue --> Poll : 返回 -EAGAIN → io_queue_async() → io_arm_poll_handler() == IO_APOLL_OK
    Issue --> IOWQ : IO_APOLL_ABORTED → io_queue_iowq()
    Issue --> Issue : IOPOLL → io_iopoll_req_issued(),由 io_do_iopoll() 收割
    Poll --> Issue : 事件到达 → io_poll_task_func() → io_poll_issue()
    IOWQ --> Done : io_wq_submit_work() → io_issue_sqe() → io_req_complete_post()
    IOWQ --> Poll : FORCE_ASYNC/multishot 且文件可 poll → io_arm_poll_handler()
    IOWQ --> IOWQ : -EAGAIN 且 REQ_F_IOPOLL → cond_resched() 后重试
    Defer --> IOWQ : io_queue_deferred() → io_req_task_queue() → io_req_task_submit()
    Done --> TW : REQ_F_LINK/HARDLINK → io_queue_next() → io_req_task_queue(nxt)
    Done --> Free : io_free_batch_list() → io_req_add_to_cache()
    TW --> Issue : io_req_task_submit() → io_queue_sqe() / io_queue_iowq()
    TW --> Done : io_req_task_complete() → io_req_complete_defer()
    Free --> [*] : io_req_caches_free()
```

图中每条边的守卫条件都在 §4 对应函数里;需要记住的一点是:**进入 `Done` 状态的请求已经不再被任何执行上下文使用,只差把 `cqe` 搬进环**。因此 `__io_submit_flush_completions()` 可以先一次性把所有 CQE 填完并 `io_commit_cqring()`,再逐个释放,这就是"批量完成"的来源。

### 3.3 文件获取的时机

`io_init_req()` 对 `def->needs_file` 的 opcode 只做一件事:把 `sqe->fd` 存进 `req->cqe.fd`(`io_uring/io_uring.c:1910`)。真正的查找推迟到 `io_assign_file()`(`io_uring/io_uring.c:411(io_assign_file)`):内联发起时在 `io_issue_sqe()` 开头;走 io-wq 时在 `io_queue_iowq()` 入队前(除 `IORING_OP_SPLICE`,它要保持 unbound),如果仍为空则在 worker 里的 `io_issue_sqe()` 再查一次。注释给出的理由是链接:fd 可能是链中前一个请求(如 `openat`)刚返回的,提前查会拿到旧值。`REQ_F_FIXED_FILE` 决定走 `io_file_get_fixed()`(`io_uring/io_uring.h` 中声明,实现见 §4.15)还是 `io_file_get_normal()`。

### 3.4 `-EAGAIN` 的三种去向

`def->issue()` 在 `IO_URING_F_NONBLOCK` 下返回 `-EAGAIN` 时,`io_queue_async()` 依次判断:(1)不是 `-EAGAIN`,或带 `REQ_F_NOWAIT`:最终失败,`io_req_defer_failed()`;(2)`io_req_sqe_copy()` 把需要保留的 SQE 字段拷进 `async_data`(目前只有 uring_cmd);(3)`io_arm_poll_handler()` 的三态结果 —— `IO_APOLL_READY`(已经就绪,`io_req_task_queue()` 排 task_work 重发)、`IO_APOLL_ABORTED`(文件不可 poll 或 opcode 不支持,`io_queue_iowq()` 交给 io-wq 阻塞执行)、`IO_APOLL_OK`(已挂到等待队列,就绪后由 `io_poll_task_func()` → `io_poll_issue()` 重发)。`io_wq_submit_work()` 里有一套几乎对称的逻辑(§4.10):`IOSQE_ASYNC` 请求先尝试 poll,失败再阻塞重试。

### 3.5 完成与链接推进

完成路径分两段。**第一段**是 opcode 把结果写进 `req->cqe` 并让请求进入 `compl_reqs`:`IOU_COMPLETE` 走 `io_req_complete_defer()`;异步完成(块层回调、poll 唤醒、超时)走 `io_req_task_complete()` 等 task_work 回调,在任务上下文里再 `io_req_complete_defer()`;io-wq 则走 `io_req_complete_post()`。**第二段**是 `__io_submit_flush_completions()`:填 CQE → `io_free_batch_list()` → 对带链接的请求 `io_queue_next()`。`io_queue_next()` → `io_req_find_next()`:先看 `IO_DISARM_MASK`(`io_uring/io_uring.c:120(IO_DISARM_MASK)`,含 `REQ_F_ARM_LTIMEOUT`/`REQ_F_LINK_TIMEOUT`/`REQ_F_FAIL`),命中则在 `completion_lock` 下 `io_disarm_next()`,再把 `req->link` 摘下返回;返回非空则 `io_req_task_queue(nxt)` 把下一环排进 task_work,**而不是递归发起**,避免长链递归占栈。下一环在 `io_req_task_submit()` 里重新走 `io_queue_sqe()` 或 `io_queue_iowq()`。

### 3.6 link / hardlink 的失败传播

```mermaid
flowchart TD
    A["链头 head 完成并进入 compl_reqs<br/>__io_submit_flush_completions → io_free_batch_list"] --> B{"head->flags 有 REQ_F_FAIL?"}
    B -- "否(成功)" --> N["io_req_find_next() 返回 req->link<br/>io_queue_next() → io_req_task_queue(nxt) 正常发起"]
    B -- "是,且带 REQ_F_HARDLINK" --> N
    B -- "是,只带 REQ_F_LINK" --> F["io_disarm_next() → io_fail_links()<br/>后继逐个打 trace_io_uring_fail_link<br/>req->link = NULL,后继不再发起"]
    F --> T["io_req_tw_fail_links():遍历后继<br/>res = -ECANCELED(自身已 REQ_F_FAIL 则保留 cqe.res)<br/>io_req_task_complete() → compl_reqs"]
    A -. "iosqe_cqe_skip_success 且失败" .-> S["req_set_fail():清 REQ_F_CQE_SKIP<br/>置 REQ_F_SKIP_LINK_CQES"]
    S -.-> F
    B -- "带 ARM_LTIMEOUT / LINK_TIMEOUT" --> L["先摘掉 linked timeout<br/>io_req_queue_tw_complete(link, -ECANCELED)"]
    L --> B
```

`REQ_F_FAIL` 由 `req_set_fail()` 置位;`io_issue_sqe()` 在 `def->issue()` 返回 `IOU_COMPLETE` 但 `cqe.res < 0` 时调用它(`io_uring/io_uring.c:1502`)。链接语义在 `io_disarm_next()`(`io_uring/timeout.c:259(io_disarm_next)`):失败 **且不带 `REQ_F_HARDLINK`** 才 `io_fail_links()`,否则后继照常发起。提交期的失败(`io_submit_fail_init()`)遵循同一套规则:它把出错节点 `req_fail_link_node()`,再把链头也标成 `REQ_F_FAIL`/`-ECANCELED` 并继续组装链,这样无论链在何处断掉,刷新时都由 `io_disarm_next()` 统一处理 —— 注释明确说这是为了不让 SQPOLL 模式下的链接在中间被打断(`io_uring/io_uring.c:1940`)。链头是 HARDLINK 而中间某环失败的情况:那一环自身带 `REQ_F_LINK` 或 `HARDLINK` 取决于用户标志,传播仍按上面的规则逐环判断。

### 3.7 drain:排序屏障

drain 请求(`IOSQE_IO_DRAIN`)的语义是"等 ring 上**已提交**的全部请求完成后再执行,期间新提交的请求也要排在我后面"。7.3.9 的实现分三步:

1. **建立屏障**(`io_init_req()`,`io_uring/io_uring.c:1867`):遇到 `IOSQE_IO_DRAIN` 调 `io_init_drain()`(`io_uring/io_uring.c:1780(io_init_drain)`):置 `IO_RING_F_DRAIN_ACTIVE`;如果 drain 出现在一条链的中间,就把链头标成 `REQ_F_IO_DRAIN | REQ_F_FORCE_ASYNC` 并置 `IO_RING_F_DRAIN_NEXT`,让链后的第一个请求变成真正的 drain。此后每个新请求都被追加 `REQ_F_FORCE_ASYNC`("knock it to the slow queue path")。
2. **延迟入队**(`io_queue_sqe_fallback()` → `io_drain_req()`,`io_uring/io_uring.c:1431(io_drain_req)`):请求被包成 `io_defer_entry` 挂到 `ctx->defer_list`,`nr_drained += io_linked_nr(req)`,然后调 `io_queue_deferred()`。
3. **放行**(`io_queue_deferred()`):先 `__io_req_caches_free()` 把空闲请求还给 slab,此时 `nr_req_allocated` 恰好等于"仍存活的请求数";它与 `nr_drained` 相等当且仅当所有在 drain 之前分配的请求都已完成(它们的内存已回到缓存被释放,不在 `defer_list` 里)。满足条件就从 `defer_list` 摘下队首,`io_req_task_queue()` 让它经 task_work 发起;若这是 drain 本身(`ctx->drain_req` 记录之),后续条目要等它完成(`io_drain_req_completed()`)后才继续放行 —— 这就是"drain 独自运行"。

`IOSQE_CQE_SKIP_SUCCESS` 会让 ring 永久 `IO_RING_F_DRAIN_DISABLED`(`io_uring/io_uring.c:1868`),之后 drain 请求直接 `-EOPNOTSUPP`:成功时不投 CQE 的请求让用户无法通过 CQE 确认它们已经完成,drain 的保证也就无从谈起(推测,源码未注释原因)。

### 3.8 任务引用与 `io_put_task()`

每个请求在 `io_submit_sqes()` 开头通过 `io_get_task_refs()`(`io_uring/io_uring.h:573(io_get_task_refs)`)消耗一个 `tctx->cached_refs`,`io_free_batch_list()` 末尾 `io_put_task()` 归还。`cached_refs` 是 `current->usage` 的批量缓存:`io_task_refs_refill()` 一次 `refcount_add(1024)`,`percpu_counter_add(&tctx->inflight, 1024)`(`IO_TCTX_REFS_CACHE_NR = 1U << 10`,`io_uring/io_uring.c:114`);若释放时 `current != tctx->task`(io-wq worker 或其他任务在替它完成),则走慢路径直接 `percpu_counter_sub` + `put_task_struct()`,并在 `in_cancel` 时唤醒等待退出的任务。这保证请求执行期间 `task_struct` 与 `io_uring_task` 不会被释放。

### 3.9 与旧版本的差异

以下差异均已在本源码树用 `rg` 核实(旧名字在 `io_uring/` 下不存在):

- **旧名消失**:`io_get_req()`、`io_queue_async_work()`、`io_req_complete_submit()`、`io_cqring_fill_event()`、`io_cqring_ev_posted()`、`io_req_drop_files()`、`io_put_req_find_next()`、`io_req_free_batch()`、`io_free_req_work()`、`io_req_complete_state()` 均不存在。对应的新名字:分配 `io_alloc_req()`/`io_extract_req()`;`-EAGAIN` 分流 `io_queue_async()`;延迟完成 `io_req_complete_defer()`;填 CQE `io_fill_cqe_req()`/`io_get_cqe()` + `io_commit_cqring()`;批量释放 `io_free_batch_list()`;链接推进 `io_req_find_next()`/`io_queue_next()`。
- **`io_free_req()` 不再直接释放**(`io_uring/io_uring.c:1067(io_free_req)`):它清掉 `REQ_F_REFCOUNT`、置 `REQ_F_CQE_SKIP`,然后排队 `io_req_task_complete()`,让释放发生在任务上下文的 `__io_submit_flush_completions()` 里。旧版中 `io_free_req_work()` 在 io-wq 上下文直接 `kmem_cache_free()`。
- **`io_req_complete_post()` 只服务于 io-wq**:`WARN_ON_ONCE(!(issue_flags & IO_URING_F_IOWQ))`(`io_uring/io_uring.c:993`);其他路径必须用 `io_req_complete_defer()`。旧版中它是通用的"立即填 CQE"路径。
- **`struct io_kiocb` 用 `cmd` union 承载 opcode 私有数据**(`include/linux/io_uring_types.h:745`),`io_kiocb_to_cmd()` 带编译期大小检查;旧版的 `struct io_kiocb` 直接内嵌 `struct file *file` 并在尾部留出 union,没有 `io_cmd_data`。
- **task_work 回调带 `io_tw_token_t`**(`include/linux/io_uring_types.h:576`),`struct io_task_work` 只有 `llist_node` + `func`;旧版用 `struct list_head` 与 `io_req_task_work_add(req, func, code)` 的形式。
- **128 字节 SQE 可混用在 64 字节 ring 里**:`io_init_req()` 对 `def->is_128`(`IORING_OP_NOP128`/`IORING_OP_URING_CMD128`,`io_uring/opdef.c:577`)在 `IORING_SETUP_SQE_MIXED` 下允许占两个条目(`io_uring/io_uring.c:1831`);旧版只有整 ring 的 `IORING_SETUP_SQE128`。
- **slab 创建带 `kmem_cache_args`**:`useroffset/usersize` 标出 `cmd.data` 为 usercopy 区,`freeptr_offset = offsetof(struct io_kiocb, work)`(`io_uring/io_uring.c:3258(io_uring_init)`)。旧版用 `KMEM_CACHE()` 宏,无这两项。

## 4. 关键代码走读

### 4.1 `io_uring/io_uring.c:1041(__io_alloc_req_refill)` —— 批量分配与请求缓存

`io_uring/io_uring.c:3258(io_uring_init)` 用 `kmem_cache_create("io_kiocb", sizeof(struct io_kiocb), &kmem_args, SLAB_HWCACHE_ALIGN | SLAB_PANIC | SLAB_ACCOUNT | SLAB_TYPESAFE_BY_RCU)` 建立全局 `req_cachep`(第 3358 行)。`SLAB_TYPESAFE_BY_RCU` 的含义见 `include/linux/slab.h:108`:**只延迟 slab 页的回收,不延迟对象复用** —— `kmem_cache_free()` 之后对象立即可被再次分配,只是背后内存保证在一个宽限期有效;因此核心代码并不依赖它保护请求,而是靠自己的 `REQ_F_REFCOUNT` 与 `IO_URING_PTR_POISON`(`include/linux/poison.h:94`)。选择它的动机源码没有注释,**推测**是让 freed 对象所在页不立即回到伙伴系统,配合 `__GFP_ZERO` 批量分配时更容易命中同一 slab(见 [13-mm-slub.md](../memory/13-mm-slub.md))。`freeptr_offset` 的作用是避免 SLUB 把空闲指针放到对象之后(那会让每个对象多 8 字节,`mm/slub.c:8062`),`work` 字段在请求空闲时没有意义,适合放指针。

```c
__cold bool __io_alloc_req_refill(struct io_ring_ctx *ctx)
{
	gfp_t gfp = GFP_KERNEL | __GFP_NOWARN | __GFP_ZERO;
	void *reqs[IO_REQ_ALLOC_BATCH];		/* 8 */
	int nr_reqs = ARRAY_SIZE(reqs);

	/* Bulk alloc is all-or-nothing. If we fail to get a batch, retry a
	 * single allocation to be on the safe side. */
	if (!kmem_cache_alloc_bulk(req_cachep, gfp, nr_reqs, reqs)) {
		reqs[0] = kmem_cache_alloc(req_cachep, gfp);
		if (!reqs[0])
			return false;
		nr_reqs = 1;
	}

	percpu_ref_get_many(&ctx->refs, nr_reqs);
	ctx->nr_req_allocated += nr_reqs;

	while (nr_reqs--)
		io_req_add_to_cache(reqs[nr_reqs], ctx);
	return true;
}
```

- 必须在 `uring_lock` 下调用(`__must_hold`),因为 `free_list` 没有锁;注释特别提醒"请求可能在 opcode 处理函数还没返回时就已回收到缓存"(内联完成路径),所以 `io_alloc_req()` 只能在 `uring_lock` 下、且确信没人还在用这个请求时调用。
- 每个分配出来的请求都让 `ctx->refs` 加一(`percpu_ref_get_many`),`__io_req_caches_free()` 释放时再 `percpu_ref_put_many`(`io_uring/io_uring.c:2239`);`nr_req_allocated` 则被 drain 逻辑用来判断"是否还有老请求存活"(§3.7)。
- `io_req_add_to_cache()`(`io_uring/io_uring.c:180(io_req_add_to_cache)`)在 `CONFIG_KASAN` 下先 `io_poison_cached_req()` 把指针字段写成 `IO_URING_PTR_POISON`,再 `wq_stack_add_head()` 压栈;`io_req_cache_empty()`/`io_extract_req()`(`io_uring/io_uring.h:582(io_req_cache_empty)`、`:589(io_extract_req)`)只是读 `free_list.next` 和弹栈,这就是请求分配的全部成本 —— 一次指针解引用。

### 4.2 `io_uring/alloc_cache.h:33(io_alloc_cache_get)` —— per-context 对象缓存

`io_kiocb` 本身用 slab,而 `async_data`、`apoll`、`io_rsrc_node` 等小对象用 `struct io_alloc_cache`:一个 `max_cached` 条目的指针数组,后进先出,无锁(靠 `uring_lock` 或 `completion_lock` 保护)。

```c
static inline void *io_alloc_cache_get(struct io_alloc_cache *cache)
{
	if (cache->nr_cached) {
		void *entry = cache->entries[--cache->nr_cached];

		/* If KASAN is enabled, always clear the initial bytes that
		 * must be zeroed post alloc, in case any of them overlap
		 * with KASAN storage. */
#if defined(CONFIG_KASAN)
		kasan_mempool_unpoison_object(entry, cache->elem_size);
		if (cache->init_clear)
			memset(entry, 0, cache->init_clear);
#endif
		return entry;
	}
	return NULL;
}

static inline void *io_cache_alloc(struct io_alloc_cache *cache, gfp_t gfp)
{
	void *obj;

	obj = io_alloc_cache_get(cache);
	if (obj)
		return obj;
	return io_cache_alloc_new(cache, gfp);
}
```

- **设计意图**:这些对象在"prep 时分配、完成时释放"之间跨越异步执行,若走 `kmalloc/kfree` 会反复触碰 slab 的 per-CPU 结构;而它们的数量上界就是 ring 的并发深度,缓存到 `IO_ALLOC_CACHE_MAX`(128)或 `IO_POLL_ALLOC_CACHE_MAX`(32,`io_uring/poll.h:5`)即可。`io_alloc_cache_put()`(`io_uring/alloc_cache.h:21(io_alloc_cache_put)`)在满时返回 `false`,`io_cache_free()` 退化为 `kvfree()`。
- **`init_clear` 的含义**:"分配后必须为零的前 N 个字节"。新对象由 `io_cache_alloc_new()`(`io_uring/alloc_cache.c:36(io_cache_alloc_new)`)`kmalloc` + `memset(init_clear)`;复用对象在非 KASAN 内核里**不清零**,因为按约定每个使用者都在 prep 阶段重新初始化这部分;只有在 KASAN 下才必须清,因为 KASAN 的 shadow 可能与前几个字节重叠。`rw_cache` 传的是 `offsetof(struct io_async_rw, clear)`(`io_uring/io_uring.c:263`),`struct_group(clear, ...)`(`io_uring/rw.h:16`)正是标记这段必须为零的字段。
- `io_alloc_cache_init()`(`io_uring/alloc_cache.c:21(io_alloc_cache_init)`)分配 `entries` 数组,注释写明返回 `true` 表示失败;`io_free_alloc_caches()`(`io_uring/io_uring.c:216(io_free_alloc_caches)`)在 ctx 销毁时逐个 `io_alloc_cache_free()`,每个缓存用各自的析构(`kfree`、`io_netmsg_cache_free`、`io_rw_cache_free`、`io_cmd_cache_free`)。

### 4.3 `io_uring/refs.h:21(req_ref_put_and_test_atomic)` —— 两类 put

```c
static inline bool req_ref_put_and_test_atomic(struct io_kiocb *req)
{
	WARN_ON_ONCE(!(data_race(req->flags) & REQ_F_REFCOUNT));
	WARN_ON_ONCE(req_ref_zero_or_close_to_overflow(req));
	return atomic_dec_and_test(&req->refs);
}

static inline bool req_ref_put_and_test(struct io_kiocb *req)
{
	if (likely(!(req->flags & REQ_F_REFCOUNT)))
		return true;

	WARN_ON_ONCE(req_ref_zero_or_close_to_overflow(req));
	return atomic_dec_and_test(&req->refs);
}
```

- `req_ref_put_and_test()` 是**普通上下文**(持 `uring_lock`)用的:未开启计数直接返回 `true`,`io_free_batch_list()` 据此决定是否跳过释放。
- `req_ref_put_and_test_atomic()` 是 **io-wq worker** 用的(`io_wq_put_work()`):没有"未开启计数"的捷径,因为 worker 侧没有锁保护,不能安全地读 `req->flags` 后再决定 —— 用 `data_race()` 读只为断言。这就是为什么 `io_wq_submit_work()` 必须保证计数已开启。
- `req_ref_inc_not_zero()`(`io_uring/refs.h:15`)供 linked timeout 的 `io_timeout_cancel()` 在 `timeout_lock` 下"尝试夺回"一个可能已被释放的 timeout 请求(`io_uring/timeout.c:445`);`req_ref_get()`/`req_ref_put()` 是不判零的增减,用于"我知道还有别人持有"的场合。

### 4.4 `io_uring/io_uring.c:1805(io_init_req)` —— 校验与初始化

`io_init_req()` 是 SQE 从"用户内存"变成"内核请求"的唯一入口,顺序很讲究:先做不需要任何资源的检查,再碰文件与凭证。

```c
	req->ctx = ctx;
	req->opcode = READ_ONCE(sqe->opcode);
	/* same numerical values with corresponding REQ_F_*, safe to copy */
	sqe_flags = READ_ONCE(sqe->flags);
	req->flags = (__force io_req_flags_t) sqe_flags;
	req->cqe.user_data = READ_ONCE(sqe->user_data);
	req->file = NULL;
	req->tctx = current->io_uring;
	req->cancel_seq_set = false;
	req->async_data = NULL;

	if (unlikely(req->opcode >= IORING_OP_LAST)) {
		req->opcode = 0;
		return io_init_fail_req(req, -EINVAL);
	}
	req->opcode = array_index_nospec(req->opcode, IORING_OP_LAST);

	def = &io_issue_defs[req->opcode];
	if (def->is_128 && !(ctx->flags & IORING_SETUP_SQE128)) {
		/* A 128b op on a non-128b SQ requires mixed SQE support as
		 * well as 2 contiguous entries. */
		if (!(ctx->flags & IORING_SETUP_SQE_MIXED) ||
		    (unsigned)(sqe - ctx->sq_sqes) >= ctx->sq_entries - 1)
			return io_init_fail_req(req, -EINVAL);
		/* ...:占用两个 SQ 条目,cached_sq_head++、多取一个任务引用、(*left)-- */
		ctx->cached_sq_head++;
	}
```

- 所有 SQE 字段都通过 `READ_ONCE()` 读,防止用户态并发修改造成"校验一次、使用另一次"(注释见 `io_get_sqe()`,`io_uring/io_uring.c:2076(io_get_sqe)`)。`opcode` 先做范围检查再 `array_index_nospec`,挡住推测执行越界。
- 128 字节 opcode 在混合 SQ 中占两个连续条目:若是最后一个条目则 `-EINVAL`;若本批剩余 `*left >= 2` 就多消耗一个任务引用并 `(*left)--`;否则若不是 SQPOLL 或没有更多条目也失败;SQPOLL 线程例外,因为它一次提交的条目数对应用不可见。

```c
	if (unlikely(sqe_flags & ~SQE_COMMON_FLAGS)) {
		/* enforce forwards compatibility on users */
		if (sqe_flags & ~SQE_VALID_FLAGS)
			return io_init_fail_req(req, -EINVAL);
		if (sqe_flags & IOSQE_BUFFER_SELECT) {
			if (!def->buffer_select)
				return io_init_fail_req(req, -EOPNOTSUPP);
			req->buf_index = READ_ONCE(sqe->buf_group);
		}
		if (sqe_flags & IOSQE_CQE_SKIP_SUCCESS)
			ctx->int_flags |= IO_RING_F_DRAIN_DISABLED;
		if (sqe_flags & IOSQE_IO_DRAIN) {
			if (ctx->int_flags & IO_RING_F_DRAIN_DISABLED)
				return io_init_fail_req(req, -EOPNOTSUPP);
			io_init_drain(ctx);
		}
	}
	if (unlikely(ctx->int_flags & (IO_RING_F_OP_RESTRICTED | IO_RING_F_DRAIN_ACTIVE | IO_RING_F_DRAIN_NEXT))) {
		if (!io_check_restriction(&ctx->restrictions, req->opcode, sqe_flags))
			return io_init_fail_req(req, -EACCES);
		/* knock it to the slow queue path, will be drained there */
		if (ctx->int_flags & IO_RING_F_DRAIN_ACTIVE)
			req->flags |= REQ_F_FORCE_ASYNC;
		/* if there is no link, we're at "next" request and need to drain */
		if (unlikely(ctx->int_flags & IO_RING_F_DRAIN_NEXT) && !ctx->submit_state.link.head) {
			ctx->int_flags &= ~IO_RING_F_DRAIN_NEXT;
			ctx->int_flags |= IO_RING_F_DRAIN_ACTIVE;
			req->flags |= REQ_F_IO_DRAIN | REQ_F_FORCE_ASYNC;
		}
	}
```

- `SQE_COMMON_FLAGS`(`io_uring/io_uring.c:102(SQE_COMMON_FLAGS)`)= `FIXED_FILE|IO_LINK|IO_HARDLINK|ASYNC`,这四个不需要任何额外处理,直接留在 `req->flags` 里;`SQE_VALID_FLAGS`(`io_uring/io_uring.h:87(SQE_VALID_FLAGS)`)多出 `IO_DRAIN`/`BUFFER_SELECT`/`CQE_SKIP_SUCCESS`,需要上面的分支;其余位一律 `-EINVAL`("enforce forwards compatibility")。`io_uring_init()` 用 `BUILD_BUG_ON` 保证这两个集合都能放进一个字节,这也是 `REQ_F_*_BIT` 从 8 起步的原因。
- restriction 检查(`io_check_restriction()`,`io_uring/io_uring.h:221(io_check_restriction)`)只在 `IORING_REGISTER_RESTRICTIONS` 之后才有实际内容,见 17。

```c
	if (!def->ioprio && sqe->ioprio)
		return io_init_fail_req(req, -EINVAL);
	if (!def->iopoll && (ctx->flags & IORING_SETUP_IOPOLL))
		return io_init_fail_req(req, -EINVAL);

	if (def->needs_file) {
		struct io_submit_state *state = &ctx->submit_state;

		req->cqe.fd = READ_ONCE(sqe->fd);
		/* Plug now if we have more than 2 IO left after this, and the
		 * target is potentially a read/write to block based storage. */
		if (state->need_plug && def->plug) {
			state->plug_started = true;
			state->need_plug = false;
			blk_start_plug_nr_ios(&state->plug, state->submit_nr);
		}
	}

	personality = READ_ONCE(sqe->personality);
	if (personality) {
		/* ...:xa_load(&ctx->personalities) → get_cred → security_uring_override_creds */
		req->flags |= REQ_F_CREDS;
	}

	return def->prep(req, sqe);
```

- 文件不在这里查(§3.3),只存 `fd`;`blk_start_plug_nr_ios()` 让同一批里的块 IO 合并,`io_submit_state_end()` 再 `blk_finish_plug()`。
- `personality` 是 `IORING_REGISTER_PERSONALITY` 返回的索引,找到的 `cred` 经 LSM 钩子 `security_uring_override_creds()` 许可后挂到 `req->creds`;真正切换发生在 `__io_issue_sqe()`。
- 任何失败都经 `io_init_fail_req()`(`io_uring/io_uring.c:1798(io_init_fail_req)`):把 `cmd.data` 清零(因为 `->prep()` 可能没跑,后续 `io_clean_op()` 不能看到垃圾),返回错误码。

### 4.5 `io_uring/io_uring.c:1968(io_submit_sqe)` —— 链接组装

```c
	ret = io_init_req(ctx, req, sqe, left);
	if (unlikely(ret))
		return io_submit_fail_init(sqe, req, ret);
	/* ...:bpf filter(io_uring_run_bpf_filters),trace_io_uring_submit_req */
	if (unlikely(link->head)) {				/* 已有链头:本 SQE 是链的后续节点 */
		trace_io_uring_link(req, link->last);
		io_req_sqe_copy(req, IO_URING_F_INLINE);
		link->last->link = req;
		link->last = req;

		if (req->flags & IO_REQ_LINK_FLAGS)
			return 0;
		/* last request of the link, flush it */
		req = link->head;
		link->head = NULL;
		if (req->flags & (REQ_F_FORCE_ASYNC | REQ_F_FAIL))
			goto fallback;
	} else if (unlikely(req->flags & (IO_REQ_LINK_FLAGS |	/* 无链头 */
					  REQ_F_FORCE_ASYNC | REQ_F_FAIL))) {
		if (req->flags & IO_REQ_LINK_FLAGS) {
			link->head = req;			/* 本 SQE 开启一条新链 */
			link->last = req;
		} else {
fallback:
			io_queue_sqe_fallback(req);	/* 不内联:整链/失败请求交给 io-wq */
		}
		return 0;
	}
	io_queue_sqe(req, IO_URING_F_INLINE);		/* 普通请求:内联发起 */
	return 0;
```

- 链由 `ctx->submit_state.link` 的 `head`/`last` 维护,只在一批提交内有效:链必须在同一批 SQE 中闭合,`io_submit_state_end()` 对未闭合的链调 `io_queue_sqe_fallback(state->link.head)`(`io_uring/io_uring.c:2027(io_submit_state_end)`),由 `io_prep_async_link()` 对整链 `io_prep_async_work()` 后交给 io-wq。
- 链中每个节点在挂入时调 `io_req_sqe_copy(req, IO_URING_F_INLINE)`(`io_uring/io_uring.c:1702(io_req_sqe_copy)`):只有 `io_cold_defs[opcode].sqe_copy` 非空(uring_cmd)的 opcode 才真正拷贝,把用户态 SQE 复制进 `async_data`,因为之后 SQE 内存可以被用户复用;它要求 `IO_URING_F_INLINE`(`WARN_ON_ONCE`),这就是 `IO_URING_F_INLINE` 存在的理由。
- 带 `REQ_F_FORCE_ASYNC`/`REQ_F_FAIL` 的链不走内联,整链经 `fallback` 交给 io-wq(`io_prep_async_link()` 保证链上所有节点的 `work` 都被初始化,worker 完成头后能无缝接下一环)。
- `io_submit_fail_init()`(`io_uring/io_uring.c:1931(io_submit_fail_init)`):出错节点若**不是**链节点且前面有链,先把它接到链尾再取链头,然后 `io_queue_sqe_fallback(head)` —— 链头已带 `REQ_F_FAIL`,fallback 会把 HARDLINK 降级为 LINK 并 `io_req_defer_failed(head, -ECANCELED)`,最终由 `io_disarm_next()` → `io_fail_links()` 用 `io_req_tw_fail_links()` 逐个以 `-ECANCELED` 完成;出错节点若是链节点,则只接上并返回 0 继续组装(见 §3.6)。

### 4.6 `io_uring/io_uring.c:1742(io_queue_sqe)` —— 内联发起与 `-EAGAIN` 分流

```c
static inline void io_queue_sqe(struct io_kiocb *req, unsigned int extra_flags)
{
	unsigned int issue_flags = IO_URING_F_NONBLOCK |
				   IO_URING_F_COMPLETE_DEFER | extra_flags;
	int ret;

	ret = io_issue_sqe(req, issue_flags);
	/* We async punt it if the file wasn't marked NOWAIT, or if the file
	 * doesn't support non-blocking read/write attempts */
	if (unlikely(ret))
		io_queue_async(req, issue_flags, ret);
}

static void io_queue_async(struct io_kiocb *req, unsigned int issue_flags, int ret)
{
	if (ret != -EAGAIN || (req->flags & REQ_F_NOWAIT)) {
fail:
		io_req_defer_failed(req, ret);
		return;
	}
	ret = io_req_sqe_copy(req, issue_flags);
	if (unlikely(ret))
		goto fail;
	switch (io_arm_poll_handler(req, 0)) {
	case IO_APOLL_READY:	io_req_task_queue(req);	break;	/* 文件已就绪:排回本任务发起 */
	case IO_APOLL_ABORTED:	io_queue_iowq(req);	break;	/* 不能 poll:交给 io-wq */
	case IO_APOLL_OK:	break;				/* 已挂上 poll,等唤醒 */
	}
}
```

- `issue_flags` 固定为 `NONBLOCK | COMPLETE_DEFER | INLINE`:提交路径持 `uring_lock`,所以一切完成都是延迟的。`extra_flags` 在 `io_req_task_submit()` 里为 0(task_work 重发时不再是 inline)。
- `io_req_defer_failed()`(`io_uring/io_uring.c:1021(io_req_defer_failed)`):`req_set_fail()` + `io_req_set_res(req, res, io_put_kbuf(req, res, NULL))` + `io_cold_defs[opcode].fail()` + `io_req_complete_defer()`;`io_put_kbuf()` 把已选中的 provided buffer 标记为已消耗(见 08),`->fail()` 让 opcode 补做清理。所有"请求失败"最终都汇合到这里。
- `io_arm_poll_handler(req, 0)` 的第二参数为 0,因为它总在 `uring_lock` 下运行;`IO_APOLL_OK` 时请求的所有权已转移给 poll 等待队列,当前路径什么都不做。

### 4.7 `io_uring/io_uring.c:1457(__io_issue_sqe)` —— 凭证、审计与 linked timeout

```c
static inline int __io_issue_sqe(struct io_kiocb *req,
				 unsigned int issue_flags,
				 const struct io_issue_def *def)
{
	const struct cred *creds = NULL;
	struct io_kiocb *link = NULL;
	int ret;

	if (unlikely(req->flags & REQ_ISSUE_SLOW_FLAGS)) {
		if ((req->flags & REQ_F_CREDS) && req->creds != current_cred())
			creds = override_creds(req->creds);	/* 切换到 personality 的 cred */
		if (req->flags & REQ_F_ARM_LTIMEOUT)
			link = __io_prep_linked_timeout(req);
	}
	if (!def->audit_skip)
		audit_uring_entry(req->opcode);
	ret = def->issue(req, issue_flags);		/* 真正的 op 实现在这里被调用 */
	if (!def->audit_skip)
		audit_uring_exit(!ret, ret);
	if (unlikely(creds || link)) {
		if (creds)
			revert_creds(creds);
		if (link)
			io_queue_linked_timeout(link);
	}
	return ret;
}
```

- `REQ_ISSUE_SLOW_FLAGS`(`io_uring/io_uring.c:1455(REQ_ISSUE_SLOW_FLAGS)`)把两条慢路径合并成一次位测试:`REQ_F_CREDS`(personality 或 io-wq 记录的凭证与当前不同才 `override_creds()`);`REQ_F_ARM_LTIMEOUT`(链头带着尚未武装的 linked timeout:`__io_prep_linked_timeout()` 把它从链上"预订"、置 `REQ_F_LINK_TIMEOUT` 并设置两个引用,等 `->issue()` 返回后再 `io_queue_linked_timeout()` 启动 hrtimer —— 顺序保证超时不会在发起之前触发,细节见 13)。
- `audit_uring_entry()`/`audit_uring_exit()` 包住 `->issue()`,`def->audit_skip` 的 opcode(如 `NOP`)跳过。
- 返回值原样交给 `io_issue_sqe()`(`io_uring/io_uring.c:1490(io_issue_sqe)`):`IOU_COMPLETE` 时若 `cqe.res < 0` 先 `io_fixup_restart_res()` 把 `-ERESTARTSYS` 一类改成 `-EINTR`(已提交的 SQE 不能重新执行系统调用)并 `req_set_fail()`,然后 `io_req_complete_defer()`(带 `COMPLETE_DEFER`)或 `io_req_complete_post()`;`IOU_ISSUE_SKIP_COMPLETE` 时若 `REQ_F_IOPOLL` 则 `io_iopoll_req_issued()` 挂到 `iopoll_list`;其余负值也过一遍 `io_fixup_restart_res()` 后返回给调用者分流。

### 4.8 `io_uring/io_uring.c:437(io_queue_iowq)` —— 交给 io-wq

```c
	if (current->flags & PF_KTHREAD)
		goto cancel;

	/* Only the submitter can safely access its io-wq during task exit. */
	if (unlikely(current != tctx->task)) {
		req->io_task_work.func = io_req_queue_iowq_tw;
		io_req_task_work_add(req);
		return;
	}
	if (!tctx->io_wq)
		goto cancel;

	/* The file is looked up as late as possible, as it may be the result
	 * of an earlier request of the link. ... Not for a splice: ... */
	if (req->opcode != IORING_OP_SPLICE)
		io_assign_file(req, &io_issue_defs[req->opcode], 0);

	/* init ->work of the whole link before punting */
	io_prep_async_link(req);

	if (WARN_ON_ONCE(!same_thread_group(tctx->task, current)))
		atomic_or(IO_WQ_WORK_CANCEL, &req->work.flags);

	trace_io_uring_queue_async_work(req, io_wq_is_hashed(&req->work));
	io_wq_enqueue(tctx->io_wq, &req->work);
	return;
cancel:
	io_req_task_queue_fail(req, -ECANCELED);
```

- 前置条件:持 `uring_lock`、`req->tctx` 非空。三个取消分支:kthread 上下文(fallback work)、任务没有 io-wq、线程组不匹配;统一用 `io_req_task_queue_fail(req, -ECANCELED)` 经 task_work 以 `-ECANCELED` 完成。
- 若当前不是 `tctx->task`(例如 SQPOLL 线程替别人提交、或 task_work 在别的任务里跑),先 `io_req_queue_iowq_tw()` 排回提交者任务的 task_work,再在那里 `io_tw_lock()` 后调用本函数 —— 注释说"只有提交者能在任务退出时安全访问它的 io-wq"。
- `io_prep_async_link()`(`io_uring/io_uring.c:393(io_prep_async_link)`)对整条链调 `io_prep_async_work()`(`io_uring/io_uring.c:361(io_prep_async_work)`):记录 `creds`、清 `work.list`/`work.flags`、`FORCE_ASYNC` 加 `IO_WQ_WORK_CONCURRENT`、非 fixed file 补算 `io_file_get_flags()`;常规文件(`REQ_F_ISREG`)且 `def->hash_reg_file`(非 `FOP_DIO_PARALLEL_WRITE` 的 `O_DIRECT`)或 `REQ_F_IOPOLL` 时 `io_wq_hash_work(&req->work, file_inode(file))` 按 inode 哈希串行化;非常规/非块设备且 `def->unbound_nonreg_file` 时加 `IO_WQ_WORK_UNBOUND`。若链头带 `REQ_F_LINK_TIMEOUT`,整段在 `timeout_lock` 下进行,避免与 linked timeout 的触发并发。
- `io_wq_enqueue()`(`io_uring/io-wq.c:1144(io_wq_enqueue)`)若发现 `IO_WQ_WORK_CANCEL` 或 io-wq 正在退出,直接 `io_run_cancel()`(`io_uring/io-wq.c:1105(io_run_cancel)`):置 `CANCEL` 后调用 `io_wq_submit_work()`,让请求走失败路径而不是排队。线程池本身见 05。

### 4.9 `io_uring/io_uring.c:1575(io_wq_submit_work)` —— worker 侧的发起与重试

```c
	unsigned int issue_flags = IO_URING_F_UNLOCKED | IO_URING_F_IOWQ;
	bool needs_poll = false;
	int ret = 0, err = -ECANCELED;

	/* 引用计数置 2,其中一个由 io_wq_put_work() 释放;
	 * 已带 IO_WQ_WORK_CANCEL 则 io_req_task_queue_fail(req, -ECANCELED)(省略) */
	if (!io_assign_file(req, def, issue_flags)) {
		err = -EBADF;
		atomic_or(IO_WQ_WORK_CANCEL, &work->flags);
		goto fail;				/* fail 标签见原函数 */
	}
	/* ... multishot:只能经 armed poll 执行,否则清 REQ_F_MULTISHOT;
	 * FORCE_ASYNC 且 op 可 poll:needs_poll = true,加 IO_URING_F_NONBLOCK(省略) ... */

	do {
		ret = io_issue_sqe(req, issue_flags);
		if (ret != -EAGAIN)
			break;
		/* NOWAIT / 非 IOPOLL:break;IOPOLL:cond_resched() 后 continue(省略) */
		if (!needs_poll)
			break;			/* 内部的 IOPOLL 重试判定见下文 */
		if (io_arm_poll_handler(req, issue_flags) == IO_APOLL_OK)
			return;			/* 交给 poll,完成时经 io_poll_issue 回到本函数 */
		needs_poll = false;		/* aborted/ready:去掉 NONBLOCK 阻塞重试 */
		issue_flags &= ~IO_URING_F_NONBLOCK;
	} while (1);

	/* avoid locking problems by failing it from a clean context */
	if (ret)
		io_req_task_queue_fail(req, ret);
```

- `issue_flags = UNLOCKED | IOWQ`:worker 不持 `uring_lock`,`io_file_get_fixed()`/`io_iopoll_req_issued()` 会按需自取;`io_req_complete_post()` 只接受这个组合。
- 引用计数设为 2(§2.5)。multishot 请求(省略部分)若文件可 poll 且非阻塞则只能 `io_arm_poll_handler()`,否则 `-ECANCELED`/`-EBADFD`;文件是阻塞型时直接清掉 `REQ_F_MULTISHOT|REQ_F_APOLL_MULTISHOT`,退化为单发 —— 注释解释 `DEFER_TASKRUN` 下辅助 CQE 只能由提交者任务投递,io-wq 跑 multishot 会违反这一点。
- `-EAGAIN` 的三种处理:`REQ_F_NOWAIT` → 最终失败;非 IOPOLL → 失败(常规文件在 worker 里阻塞读不会返回 `-EAGAIN`,返回了就说明真的不行);IOPOLL → `cond_resched()` 后重试(块层请求数可能暂时耗尽);`needs_poll` → 先试 poll,`IO_APOLL_OK` 就把请求交给 poll 并返回,否则去掉 `NONBLOCK` 阻塞重试。
- 失败不在这里投 CQE,而是 `io_req_task_queue_fail()` 排回任务上下文,"避免在 worker 的锁上下文里出问题"。

### 4.10 `io_uring/io_uring.c:1549(io_wq_put_work)` —— io-wq 放引用与链接交接

```c
bool io_wq_put_work(struct io_wq_work *work, struct io_wq_work **linked)
{
	struct io_kiocb *req = container_of(work, struct io_kiocb, work);
	struct io_kiocb *nxt = NULL;

	*linked = NULL;
	if (!req_ref_put_and_test_atomic(req))
		return false;

	if (req->flags & IO_REQ_LINK_FLAGS) {
		struct io_ring_ctx *ctx = req->ctx;

		mutex_lock(&ctx->uring_lock);
		nxt = io_req_find_next(req);
		mutex_unlock(&ctx->uring_lock);
	}
	if (nxt)
		*linked = &nxt->work;
	return true;
}
```

- io-wq worker 在 `io_wq_submit_work()` 返回后调用(`io_uring/io-wq.c:678`):只有它是最后一个引用时才返回 `true`,调用者随即 `io_wq_free_work()` → `io_free_req()`。正常流程里 CQE 已由 `io_req_complete_post()` 投递、`req_ref_put()` 把计数从 2 减到 1,这里再减到 0,所以**请求对象的寿命总比它的 CQE 长**。
- 链接交接:持 `uring_lock` 调 `io_req_find_next()`(处理 disarm/失败传播),把下一环的 `work` 交给 worker —— `io_worker_handle_work()`(`io_uring/io-wq.c:612(io_worker_handle_work)`)若发现没有更多哈希工作且下一环未哈希,就直接在同一个 worker 里继续执行,否则重新 `io_wq_enqueue()`;注释强调必须先把下一环设为当前工作或重新入队,再 `io_wq_free_work()`,否则正在退出、寻找请求取消的任务可能漏掉它。
- `io_run_cancel()` 用同样的三件套(`io_wq_submit_work` → `io_wq_put_work` → `io_wq_free_work`)在 `io_wq_enqueue()` 的调用者上下文里同步取消整条链。

### 4.11 `io_uring/io_uring.c:981(io_req_complete_post)` —— io-wq 专用的完成路径

```c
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

	/* We don't free the request here because we know it's called from
	 * io-wq only, which holds a reference, so it cannot be the last put. */
	req_ref_put(req);
```

- 函数开头的 `WARN_ON_ONCE(!(issue_flags & IO_URING_F_IOWQ))` 把它限定为 io-wq 路径。即便如此仍有三类情况必须回到任务上下文:`LOCKLESS_CQ`(`DEFER_TASKRUN`/IOPOLL ring 的 CQE 只能由提交者任务投递)、`REQ_F_REISSUE`(要由 `io_free_batch_list()` 重新入队 io-wq)、`REQ_F_IO_DRAIN`(drain 的完成要在 `uring_lock` 下结束屏障)。
- 直接投递时用 `completion_lock` 保护的 `io_fill_cqe_req()` + `io_cq_unlock_post()`(含 `io_commit_cqring()`、唤醒 `cq_wait`);CQ 满了也回到 task_work 走溢出处理。

### 4.12 `io_uring/io_uring.c:1086(io_req_find_next)` —— 摘链、解除武装与失败传播

```c
static inline struct io_kiocb *io_req_find_next(struct io_kiocb *req)
{
	struct io_kiocb *nxt;

	/* If LINK is set, we have dependent requests in this chain. If we
	 * didn't fail this request, queue the first one up, moving any other
	 * dependencies to the next request. In case of failure, fail the rest
	 * of the chain. */
	if (unlikely(req->flags & IO_DISARM_MASK))
		__io_req_find_next_prep(req);
	nxt = req->link;
	req->link = NULL;
	return nxt;
}
```

- `__io_req_find_next_prep()`(`io_uring/io_uring.c:1077(__io_req_find_next_prep)`)在 `completion_lock` 下调 `io_disarm_next()`(`io_uring/timeout.c:259(io_disarm_next)`),分三种情况:(a)`REQ_F_ARM_LTIMEOUT`:下一环是尚未武装的 linked timeout,`io_remove_next_linked()` 把它摘下并以 `-ECANCELED` 完成;(b)`REQ_F_LINK_TIMEOUT`:已武装,`__io_disarm_linked_timeout()` 在 `timeout_lock` 下 `timeout->head = NULL`(若 timer 已抢先取走则什么都不做),同样 `-ECANCELED`;(c)`REQ_F_FAIL` 且无 `REQ_F_HARDLINK`:`io_fail_links()`。
- 失败传播的实现 `io_fail_links()`(`io_uring/timeout.c:227(io_fail_links)`):先给每个后继按 `REQ_F_SKIP_LINK_CQES` 置/清 `REQ_F_CQE_SKIP` 并打 `trace_io_uring_fail_link`,然后只把**第一个**后继排 `io_req_tw_fail_links`,`req->link = NULL`;`io_req_tw_fail_links()`(`io_uring/timeout.c:209(io_req_tw_fail_links)`)在 `io_tw_lock()` 下遍历:后继自身若已带 `REQ_F_FAIL` 则保留其 `cqe.res`,否则 `-ECANCELED`,逐个 `link->link = NULL` 后 `io_req_task_complete()` 进 `compl_reqs`。
- 返回的 `nxt` 由 `io_queue_next()`(`io_uring/io_uring.c:1138(io_queue_next)`)交给 `io_req_task_queue()`(`io_uring/io_uring.c:1132(io_req_task_queue)`):`io_task_work.func = io_req_task_submit` 后 `io_req_task_work_add()`。`io_req_task_submit()`(`io_uring/io_uring.c:1111(io_req_task_submit)`)在 task_work 里 `io_tw_lock()` 后重新发起:`tw.cancel` → `-EFAULT`,`REQ_F_FORCE_ASYNC` → `io_queue_iowq()`,否则 `io_queue_sqe(req, 0)`。

### 4.13 `io_uring/io_uring.c:1158(io_free_batch_list)` —— 批量释放

```c
	do {
		struct io_kiocb *req = container_of(node, struct io_kiocb, comp_list);

		if (unlikely(req->flags & IO_REQ_CLEAN_SLOW_FLAGS)) {
			if (req->flags & REQ_F_REISSUE) {
				node = req->comp_list.next;
				req->flags &= ~REQ_F_REISSUE;
				io_queue_iowq(req);
				continue;
			}
			if (req->flags & REQ_F_REFCOUNT) {
				node = req->comp_list.next;
				if (!req_ref_put_and_test(req))
					continue;
			}
			if ((req->flags & REQ_F_POLLED) && req->apoll) {
				/* kfree(apoll->double_poll); io_cache_free(&ctx->apoll_cache, apoll); */
				req->flags &= ~REQ_F_POLLED;
			}
			if (req->flags & IO_REQ_LINK_FLAGS)
				io_queue_next(req);
			if (unlikely(req->flags & IO_REQ_CLEAN_FLAGS))
				io_clean_op(req);
		}
		io_put_file(req);
		io_req_put_rsrc_nodes(req);
		io_put_task(req);
		node = req->comp_list.next;	/* 先记下下一个,再归还请求 */
		io_req_add_to_cache(req, ctx);
	} while (node);
```

- `IO_REQ_CLEAN_SLOW_FLAGS`(`io_uring/io_uring.c:110(IO_REQ_CLEAN_SLOW_FLAGS)`)是快速路径的筛子:普通请求只执行最后三行 + 入缓存。`REQ_F_REISSUE` 的请求不释放而是重新入 io-wq(所以 `__io_submit_flush_completions()` 没给它投 CQE);`REQ_F_REFCOUNT` 的请求 put 后若不是最后一个就跳过(此时它不在链表上,但 `comp_list.next` 已提前保存)。
- 顺序固定:先推进链接(`io_queue_next()`),再 `io_clean_op()` —— 下一环经 task_work 发起,实际运行在本次 task_work 批次之后,因此不会有"上一环还没清理就跑下一环"的问题。
- `io_clean_op()`(`io_uring/io_uring.c:312(io_clean_op)`)依次:释放已选的 legacy buffer(`io_kbuf_drop_legacy()`)、`REQ_F_NEED_CLEANUP` 时 `io_cold_defs[opcode].cleanup()`、`REQ_F_INFLIGHT` 递减 `tctx->inflight_tracked`、`REQ_F_CREDS` `put_cred()`、`REQ_F_ASYNC_DATA` `kfree()`,最后清 `IO_REQ_CLEAN_FLAGS`。`io_req_put_rsrc_nodes()`(`io_uring/io_uring.c:1146(io_req_put_rsrc_nodes)`)归还 `file_node` 与 `REQ_F_BUF_NODE` 的 `buf_node`(需 `uring_lock`)。

### 4.14 `io_uring/io_uring.c:498(io_queue_deferred)` —— drain 放行逻辑

```c
	lockdep_assert_held(&ctx->uring_lock);
	__io_req_caches_free(ctx);
	/* nothing outside of ->defer_list is alive */
	if (ctx->nr_req_allocated == ctx->nr_drained)
		ctx->drain_req = NULL;

	while (!list_empty(&ctx->defer_list)) {
		struct io_defer_entry *de = list_first_entry(&ctx->defer_list,
						struct io_defer_entry, list);

		drain_seen |= de->req->flags & REQ_F_IO_DRAIN;
		if ((drain_seen || first) && ctx->nr_req_allocated != ctx->nr_drained)
			return drain_queued;

		list_del_init(&de->list);
		ctx->nr_drained -= io_linked_nr(de->req);
		if (de->req->flags & REQ_F_IO_DRAIN) {
			drain_queued = true;
			/* it runs alone, track its completion unless it's a link */
			if (!de->req->link)
				ctx->drain_req = de->req;
		}
		io_req_task_queue(de->req);
		kfree(de);
		first = false;
	}
	return drain_queued;
```

- `first` 让队首(通常是 drain 本身,或者 drain 之前就在队列里的请求)总是先被检查;`drain_seen` 保证一旦遇到 drain,其后的条目都要等 `nr_req_allocated == nr_drained`。`io_linked_nr()`(`io_uring/io_uring.c:488(io_linked_nr)`)数整条链,因为链是作为一个单位被延迟和放行的。
- 调用点两处:`io_drain_req()` 入队后立即尝试,`__io_submit_flush_completions()` 在每次批量释放后尝试(此时老请求刚回到缓存并经 `__io_req_caches_free()` 归还 slab,`nr_req_allocated` 才可能降到等于 `nr_drained`)。后者还结合 `io_drain_req_completed()`(`io_uring/io_uring.c:1204(io_drain_req_completed)`)判断 `ctx->drain_req` 是否已在 `compl_reqs` 里(排除 `REISSUE`),是则 `drain_req = NULL` 并允许放行后续条目;`defer_list` 为空且 drain 已完成时清 `IO_RING_F_DRAIN_ACTIVE`(`io_uring/io_uring.c:1252`)。
- 取消路径 `io_cancel_defer_files()`(`io_uring/cancel.c:477`)用同样的 `nr_drained -= io_linked_nr()` 把被取消的延迟请求从计数中剔除,否则 drain 永远等不到。

### 4.15 `io_uring/io_uring.c:1671(io_file_get_fixed)` / `:1690(io_file_get_normal)` —— 两种文件查找

```c
inline struct file *io_file_get_fixed(struct io_kiocb *req, int fd,
				      unsigned int issue_flags)
{
	struct io_ring_ctx *ctx = req->ctx;
	struct io_rsrc_node *node;
	struct file *file = NULL;

	io_ring_submit_lock(ctx, issue_flags);
	node = io_rsrc_node_lookup(&ctx->file_table.data, fd);
	if (node) {
		node->refs++;
		req->file_node = node;
		req->flags |= io_slot_flags(node);
		file = io_slot_file(node);
	}
	io_ring_submit_unlock(ctx, issue_flags);
	return file;
}

struct file *io_file_get_normal(struct io_kiocb *req, int fd)
{
	struct file *file = fget(fd);

	trace_io_uring_file_get(req, fd);

	/* we don't allow fixed io_uring files */
	if (file && io_is_uring_fops(file))
		io_req_track_inflight(req);
	return file;
}
```

- fixed file:在 `uring_lock` 下(`io_ring_submit_lock()`/`io_ring_submit_unlock()`(`io_uring/io_uring.h:441(io_ring_submit_lock)`)仅在 `IO_URING_F_UNLOCKED` 时真正加锁)查 `file_table`,`node->refs++` 让 slot 即使被 `IORING unregister` 也能等到请求结束;`io_slot_flags()`(`io_uring/filetable.h:40(io_slot_flags)`)把 slot 预存的 `FFS_NOWAIT`/`FFS_ISREG` 还原成 `REQ_F_SUPPORT_NOWAIT`/`REQ_F_ISREG`,省去对 inode 的再次检查。
- 普通文件:`fget()`;若 fd 指向一个 io_uring 实例(`io_is_uring_fops()`,`io_uring/io_uring.c:2820(io_is_uring_fops)`),`io_req_track_inflight()`(`io_uring/io_uring.c:339(io_req_track_inflight)`)置 `REQ_F_INFLIGHT` 并递增 `tctx->inflight_tracked`,因为这类请求(`MSG_RING`、跨 ring 操作)依赖目标 ring 不被销毁,退出时必须可靠取消。`io_put_file()`(`io_uring/io_uring.h:427(io_put_file)`)对非 fixed file 做 `fput()`。

### 4.16 `io_uring/io_uring.c:651(io_put_task)` / `:667(io_task_refs_refill)` —— 任务引用的批量缓存

```c
static inline void io_put_task(struct io_kiocb *req)
{
	struct io_uring_task *tctx = req->tctx;

	if (likely(tctx->task == current)) {
		tctx->cached_refs++;
	} else {
		guard(rcu)();
		percpu_counter_sub(&tctx->inflight, 1);
		if (unlikely(atomic_read(&tctx->in_cancel)))
			wake_up(&tctx->wait);
		put_task_struct(tctx->task);
	}
}

void io_task_refs_refill(struct io_uring_task *tctx)
{
	unsigned int refill = -tctx->cached_refs + IO_TCTX_REFS_CACHE_NR;

	percpu_counter_add(&tctx->inflight, refill);
	refcount_add(refill, &current->usage);
	tctx->cached_refs += refill;
}
```

- `io_get_task_refs()` 只做 `cached_refs -= nr`,减到负数才 `io_task_refs_refill()` 把差额补回 1024 —— 提交路径上完全没有原子操作(单任务独占 `cached_refs`)。
- 释放时若 `current` 不是提交者(io-wq worker、其他任务的 task_work),不能碰 `cached_refs`,改为对 `tctx->inflight`(percpu 计数)减一并 `put_task_struct()`;`io_uring_cancel_generic()` 用 `tctx_inflight()`(`io_uring/cancel.c:594`)判断是否还有在途请求,所以这里的递减会唤醒等待退出的任务。`tctx->task` 在 `put_task_struct()` 之前用 RCU 读到的 `tctx` 保证有效(`io_uring_task` 本身在任务释放后经 `kfree_rcu` 回收,`io_uring/tctx.c:66`)。
- `io_uring_drop_tctx_refs()`(`io_uring/io_uring.c:676(io_uring_drop_tctx_refs)`)在任务退出时一次性归还剩余缓存,`tctx.c` 用 `WARN_ON_ONCE(tctx->cached_refs)` 断言没有遗漏(`io_uring/tctx.c:64`)。

## 5. 配置与开关

| Kconfig / sysctl | 位置 | 影响 |
| ---------------- | ---- | ---- |
| `CONFIG_IO_URING` | `init/Kconfig:1965` | 默认 `y`,`select IO_WQ`;关闭后整个 `io_uring/` 不编译 |
| `CONFIG_IO_WQ` | `fs/Kconfig:421` | 由 `IO_URING` 选中,io-wq 线程池;`io_wq_worker_sleeping/running()` 对外接口受 `CONFIG_IO_WQ` 保护(`io_uring/io-wq.h:69`) |
| `CONFIG_GCOV_PROFILE_URING` | `init/Kconfig:1974` | 仅测试用,对 io_uring 子系统开启 gcov |
| `CONFIG_IO_URING_MOCK_FILE` | `init/Kconfig:1987` | 实验性的 mock file(用于 `IORING_OP_NOP` 系列测试),不影响核心路径 |
| `CONFIG_IO_URING_ZCRX` / `CONFIG_IO_URING_BPF` / `CONFIG_IO_URING_BPF_OPS` | `io_uring/Kconfig:6`、`:13`、`:18` | 分别开启零拷贝接收(12)、BPF filter(16)、BPF struct_ops(16) |
| `CONFIG_KASAN` | — | `io_alloc_cache_get()` 复用对象时清 `init_clear` 字节;`io_req_add_to_cache()` 调 `io_poison_cached_req()`(`io_uring/io_uring.c:185`) |
| `CONFIG_HARDENED_USERCOPY` | — | 利用 `kmem_args.useroffset/usersize` 放行 openat2 等向 `cmd.data` 拷贝用户内存的操作(注释见 `io_uring/io_uring.c:3350`) |
| `CONFIG_PROVE_LOCKING` | — | `io_lockdep_assert_cq_locked()` 校验投递 CQE 时的锁上下文(`io_uring/io_uring.h:236`) |
| `CONFIG_AUDIT` | — | `audit_uring_entry()`/`audit_uring_exit()` 变为真实钩子,`def->audit_skip` 的 opcode 跳过 |
| `CONFIG_SYSCTL` | — | 注册 `kernel.io_uring_disabled`(0/1/2,默认 0)与 `kernel.io_uring_group`(默认 -1),控制谁能创建 ring(`io_uring/io_uring.c:134`,文档 `Documentation/admin-guide/sysctl/kernel.rst:496`) |
| `IORING_SETUP_*` 影响 | — | `DEFER_TASKRUN`(非 IOPOLL)→ `IO_RING_F_TASK_COMPLETE` + `LOCKLESS_CQ`;`IOPOLL` → `LOCKLESS_CQ`(`io_uring/io_uring.c:3097`);`SQE128`/`SQE_MIXED` 决定 128 字节 opcode 的合法性;`SUBMIT_ALL` 决定 init 失败是否中止本批 |

tracepoint 定义在 `include/trace/events/io_uring.h`,与本篇直接相关的:

| tracepoint | 位置 | 触发点 | 用途 |
| ---------- | ---- | ------ | ---- |
| `io_uring_submit_req` | `:364` | `io_submit_sqe()` 在组链前 | 每个通过 init 的请求:opcode、flags、是否 SQPOLL 提交 |
| `io_uring_req_failed` | `:490` | `io_submit_fail_init()` | init 失败时记录整条 SQE 与错误码 |
| `io_uring_link` | `:223` | `io_submit_sqe()` 挂入链时 | 请求与其前驱的指针,重建链结构 |
| `io_uring_fail_link` | `:283` | `io_fail_links()` | 失败传播到每个后继 |
| `io_uring_queue_async_work` | `:140` | `io_queue_iowq()` | 请求进入 io-wq,是否 hashed |
| `io_uring_defer` | `:184` | `io_drain_req()` | 请求被放入 `defer_list` |
| `io_uring_file_get` | `:108` | `io_file_get_normal()` | 每次普通 fd 查找,用于评估是否值得用 fixed file |
| `io_uring_poll_arm` | `:408` | `io_arm_apoll()` 成功后 | armed poll 的事件掩码 |
| `io_uring_complete` | `:321` | `io_fill_cqe_req()`/`io_fill_cqe_aux()`/`io_fill_cqe_aux32()` | 每个投递的 CQE(含 CQE32 的 `extra1/extra2`) |
| `io_uring_task_work_run` / `io_uring_local_work_run` | `:601` / `:653` | `tctx_task_work_run()` / `__io_run_local_work()` | task_work 批次运行的条数与循环数(见 15) |

## 6. 与其他模块的交互

- **SQ/CQ 环(02)**:`io_submit_sqes()` 只被 `io_uring_enter()` 与 `io_sq_thread()` 调用,`io_get_sqe()`/`io_commit_sqring()`/CQE 缓存(`io_get_cqe()`、`io_cqe_cache_refill()`)与溢出链表在 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) 详述;本篇只消费 `sqe`、生产 `req->cqe`。
- **opcode 定义表(04)与各实现(09–14)**:`io_issue_defs[]`/`io_cold_defs[]`(`io_uring/opdef.h:7`、`:44`)是 `io_init_req()`/`__io_issue_sqe()`/`io_clean_op()` 查表的唯一依据;`->prep()` 在 `uring_lock` 下读 SQE 并分配 `async_data`,`->issue()` 按 `issue_flags` 的 `NONBLOCK`/`UNLOCKED`/`IOWQ`/`MULTISHOT` 决定行为,返回 `IOU_COMPLETE`/`IOU_ISSUE_SKIP_COMPLETE`/`IOU_RETRY`。
- **io-wq(05)**:`io_prep_async_work()`/`io_wq_enqueue()`/`io_wq_hash_work()` 把请求送入线程池,`io_wq_submit_work()`/`io_wq_put_work()`/`io_wq_free_work()` 三个回调由 worker 调用;`IO_WQ_WORK_CANCEL` 既由取消路径设置,也由核心在 `io_assign_file()` 失败时设置。
- **task_work(15)**:`io_req_task_work_add()` → `io_req_normal_work_add()`/`io_req_local_work_add()` 投递,`tctx_task_work_run()`(`io_uring/tw.c:63(tctx_task_work_run)`)在 `mutex_lock(&ctx->uring_lock)` + `percpu_ref_get()` 之后运行回调,并在结束时 `ctx_flush_and_put()` → `io_submit_flush_completions()`;`io_tw_token_t` 携带 `cancel` 标志。本篇所有 `io_req_task_*` 回调都依赖这一契约。
- **poll / timeout(13)**:`io_arm_poll_handler()` 的三态结果驱动 `io_queue_async()`;`io_poll_task_func()` → `io_poll_issue()` 把 armed poll 的请求重新送回 `__io_issue_sqe()`;linked timeout 的武装/解除在 `__io_prep_linked_timeout()`/`io_disarm_next()` 与 `timeout.c` 之间分工。
- **注册资源(07)与 provided buffer(08)**:`io_file_get_fixed()`/`io_req_put_rsrc_nodes()`/`io_find_buf_node()` 操作 `io_rsrc_node` 的引用;`io_put_kbuf()`/`io_kbuf_drop_legacy()` 在失败与释放路径上归还选中但未用完的 buffer。
- **VFS**:`fget()`/`fput()` 与 `file->f_mode`/`f_op->fop_flags` 的使用见 [17-vfs-file.md](../vfs/17-vfs-file.md);`kiocb`/`iov_iter` 与 `struct io_async_rw` 的关系见 [18-vfs-read-write.md](../vfs/18-vfs-read-write.md);传统 AIO 的 `struct kiocb` 与 io_uring 的 `io_kiocb` 对比见 [04-fs-aio.md](../fs/04-fs-aio.md)。
- **进程 / 凭证 / 信号**:`tctx` 的创建与释放、`io_uring_cancel_generic()` 在 `exit` 路径上的位置见 [04-process.md](../process/04-process.md);`override_creds()`/`put_cred()`/`security_uring_override_creds()` 见 [61-cred.md](../process/61-cred.md);`io_fixup_restart_res()` 把 `-ERESTARTSYS` 改为 `-EINTR` 的原因与信号重启语义见 [58-signal.md](../process/58-signal.md)。
- **同步与内存管理**:`ctx->uring_lock`(mutex)、`completion_lock`、`timeout_lock` 的层级,以及 `req->refs` 的 `atomic_dec_and_test()`/`atomic_inc_not_zero()` 与 `smp_store_release(io_commit_cqring)` 见 [49-wait-queue.md](../sync/49-wait-queue.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md);`SLAB_TYPESAFE_BY_RCU` 与自定义 freepointer 见 [13-mm-slub.md](../memory/13-mm-slub.md)、[20-rcu.md](../sync/20-rcu.md);`fallback_work`/`exit_work` 使用的 workqueue 见 [21-workqueue.md](../sync/21-workqueue.md);epoll 与 `->poll()` 见 [03-fs-eventpoll.md](../fs/03-fs-eventpoll.md);`io_uring_enter(2)` 的系统调用层见 [10-syscall.md](../syscall/10-syscall.md);NAPI 忙轮询与 `io_napi_add()` 见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md)。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建 / mmap / 销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接(本篇) |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers / files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写 / splice / fsync / advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close、文件系统元数据操作、uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll / epoll / timeout / eventfd / clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- `Documentation/admin-guide/sysctl/kernel.rst` —— `io_uring_disabled`、`io_uring_group` 两个 sysctl
- `Documentation/networking/napi.rst` —— io_uring 的 NAPI 忙轮询接口(`IORING_SETUP_NAPI`、`io_napi_add()`)
- `Documentation/networking/iou-zcrx.rst` —— 零拷贝接收(依赖本篇的 `io_alloc_notif()` 复用 `io_alloc_req()`)
- `Documentation/filesystems/fuse/fuse-io-uring.rst` —— FUSE over io_uring,`URING_CMD` 的使用者之一
- `Documentation/block/ublk.rst` —— ublk 的 `URING_CMD` 实现,涉及 `io_kiocb_to_cmd()` 的典型用法
- `include/uapi/linux/io_uring.h` —— `struct io_uring_sqe`、`IOSQE_*`、`IORING_SETUP_*`、`IORING_OP_*` 的 uAPI 定义
- `include/trace/events/io_uring.h` —— 全部 io_uring tracepoint
- `tools/io_uring/`(liburing 的内核侧测试用例所在目录,若存在)—— 链接、drain、`CQE_SKIP_SUCCESS` 的行为示例
- 相关文档(本系列):[00-io-uring-overview.md](./00-io-uring-overview.md)、[02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)、[04-io-uring-opdef.md](./04-io-uring-opdef.md)、[05-io-uring-io-wq.md](./05-io-uring-io-wq.md)、[13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)、[15-io-uring-task-work.md](./15-io-uring-task-work.md)、[17-io-uring-misc.md](./17-io-uring-misc.md)
- 跨目录:[04-fs-aio.md](../fs/04-fs-aio.md)、[03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)、[49-wait-queue.md](../sync/49-wait-queue.md)、[54-atomic-barrier.md](../sync/54-atomic-barrier.md)、[20-rcu.md](../sync/20-rcu.md)、[13-mm-slub.md](../memory/13-mm-slub.md)、[17-vfs-file.md](../vfs/17-vfs-file.md)、[18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[61-cred.md](../process/61-cred.md)、[58-signal.md](../process/58-signal.md)
