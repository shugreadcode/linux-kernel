# 09 文件读写:READ/WRITE 家族、IOPOLL、splice 与 sync/advise

> **对应源码**:`io_uring/rw.c`、`io_uring/rw.h`、`io_uring/splice.c`、`io_uring/sync.c`、`io_uring/advise.c`、`io_uring/io_uring.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

本篇讲 io_uring 中"文件型 I/O"(file I/O)的操作码族:`IORING_OP_READ`/`READV`/`READ_FIXED`/`READV_FIXED` 与对应的四个 WRITE,以及只读的 `IORING_OP_READ_MULTISHOT`(多次触发读),再加上三组"伴生"操作:`SPLICE`/`TEE`(内核内数据搬运)、`FSYNC`/`FALLOCATE`/`SYNC_FILE_RANGE`(落盘与预分配)、`MADVISE`/`FADVISE`(建议)。它们在 io_uring 中的位置是 [04-io-uring-opdef.md](./04-io-uring-opdef.md) 操作码表的"最大一簇":`->prep()` 在提交上下文把 SQE 翻译成内嵌 `struct kiocb` 的 `struct io_rw` 并导入缓冲区,`->issue()` 则把请求交给 VFS 的 `->read_iter()`/`->write_iter()`——与传统 `read(2)` 共用 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md) 讲的同一套 `kiocb + iov_iter` 接口。入口是 `io_uring/rw.c`:九个读写 opcode 的 `->prep()`/`->issue()` 全部汇聚到 `__io_prep_rw()`、`__io_read()`、`io_write()` 三个函数。

本篇真正的难点不是"怎么发一个读",而是同一个 `->issue()` 会在三种上下文里运行——提交者内联(`IO_URING_F_NONBLOCK`)、io-wq worker(阻塞)、IOPOLL 环(必须由 `io_do_iopoll()` 收割)——代码如何用 `issue_flags`、`REQ_F_*` 标志与返回值(`IOU_COMPLETE`/`IOU_ISSUE_SKIP_COMPLETE`/`-EAGAIN`)把"同步完成、交给 task_work、交给 armed poll、交给 io-wq、挂到 `iopoll_list`"五条去向分开;以及短读/短写、`-EAGAIN`、写侧的 freeze 保护(freeze protection,冻结文件系统期间的写保护)、页等待队列(page waitqueue)重试这些边角如何处理。

全文结构:§2 数据结构(`io_rw`/`io_async_rw`/`kiocb`/标志位/`io_uring_attr_pi`)→ §3 流程(READ 全路径图、`-EAGAIN` 去向、短读短写、WRITE 差异、IOPOLL 收割循环、HYBRID_IOPOLL、multishot、FORCE_ASYNC 家族、与旧版本差异)→ §4 逐函数走读(16 个函数)→ §5 Kconfig 与 tracepoint → §6 模块交互与系列索引。请求通用生命周期(link、drain、引用计数)归 [03-io-uring-request.md](./03-io-uring-request.md);fixed/provided buffer 的内部结构归 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md)、[08-io-uring-kbuf.md](./08-io-uring-kbuf.md);task_work 归 [15-io-uring-task-work.md](./15-io-uring-task-work.md);`io_uring_enter(2)` 侧的 IOPOLL 等待循环归 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md)。

## 2. 关键数据结构

### 2.1 `struct io_rw`:opcode 私有数据,内嵌 `kiocb`(`io_uring/rw.c:29`)

```c
struct io_rw {
	/* NOTE: kiocb has the file as the first member, so don't do it here */
	struct kiocb			kiocb;
	u64				addr;
	u32				len;
	rwf_t				flags;
};
```

它通过 `io_kiocb_to_cmd(req, struct io_rw)` overlay 到 `req->cmd`(`include/linux/io_uring_types.h:745(struct io_cmd_data)`,56 字节)。注释说明了布局要点:`struct kiocb` 的第一个成员就是 `struct file *ki_filp`(`include/linux/fs.h:380`),所以 `struct io_rw` 以 `kiocb` 打头即可满足"每个 opcode 私有结构的第一个成员必须是 file 指针"的约定(03 篇 §2.2),`req->file`、`rw->kiocb.ki_filp`、`&(req->cmd)->file` 三者是同一个存储单元。完成回调 `io_complete_rw()` 正是用 `container_of(kiocb, struct io_rw, kiocb)` 从 VFS 交回的 `kiocb` 反查 `io_rw`,再 `cmd_to_io_kiocb()` 得到 `req`(`io_uring/rw.c:582`)。

| 字段 | 类型 | 含义 |
| ---- | ---- | ---- |
| `kiocb` | `struct kiocb` | 提交给 VFS 的 I/O 控制块;`ki_pos`/`ki_ioprio`/`ki_flags`/`ki_write_stream` 在 prep 期从 SQE 填入(§2.3),`ki_complete` 在 prep 期按 ring 是否 IOPOLL 选定 |
| `addr` | `u64` | 用户地址:非向量 op 指向缓冲区;`READV`/`WRITEV` 指向 `struct iovec` 数组;`READV_FIXED`/`WRITEV_FIXED` 指向描述"注册缓冲区内片段"的 iovec 数组;`READ_MULTISHOT` 必须为 0 |
| `len` | `u32` | 与 `sqe->len` 同宽。非向量 op 是字节数;向量 op 是 iovec 个数。使用 provided buffer 时被改写为选中 buffer 的长度(`io_uring/rw.c:109`) |
| `flags` | `rwf_t` | `sqe->rw_flags`(`RWF_*`),issue 时经 `kiocb_set_rw_flags()` 转成 `IOCB_*` |

### 2.2 `struct io_async_rw`:跨异步执行阶段的状态(`io_uring/rw.h:12`)

```c
struct io_async_rw {
	struct iou_vec			vec;
	size_t				bytes_done;

	struct_group(clear,
		struct iov_iter			iter;
		struct iov_iter_state		iter_state;
		struct iovec			fast_iov;
		unsigned			buf_group;

		/* wpq is for buffered io, while meta fields are used with direct io */
		union {
			struct wait_page_queue		wpq;
			struct {
				struct uio_meta			meta;
				struct io_meta_state		meta_state;
			};
		};
	);
};
```

它是 `io_issue_defs[]` 中读写 op 的 `.async_size`,由 `io_rw_alloc_async()`(`io_uring/rw.c:190`)从 per-ring 缓存 `ctx->rw_cache` 分配并挂到 `req->async_data`。`struct_group(clear, ...)` 的用处写在 `io_uring/io_uring.c:263`:缓存初始化时传 `offsetof(struct io_async_rw, clear)`,于是从缓存里复用一个旧对象时只清零 `clear` 之后的字段,`vec`/`bytes_done` 由 `io_rw_alloc_async()` 显式处理(`bytes_done = 0`,`vec.iovec` 非空则置 `REQ_F_NEED_CLEANUP`)。

| 字段 | 含义 |
| ---- | ---- |
| `vec` | `struct iou_vec`(`include/linux/io_uring_types.h:173`):`{ iovec/bvec 指针, nr }`。`__import_iovec()` 或 `io_prep_reg_iovec()` 发现栈上 `fast_iov` 不够用时把 iov 数组挂到这里,`nr` 是容量;回收时若 `nr > IO_VEC_CACHE_SOFT_CAP`(256,`io_uring/rsrc.h:10`)就 `io_vec_free()` 不再缓存 |
| `bytes_done` | 分段执行时已完成(已读/已写)的字节数。短读重试、短写转 io-wq、`REQ_F_REISSUE` 重发都会累加它;完成时 `io_fixup_rw_res()` 把它加回最终结果 |
| `iter` | 本次 issue 用的 `iov_iter`,指向用户缓冲区 / 注册缓冲区 / provided buffer |
| `iter_state` | `iov_iter_save_state()` 的快照。issue 前若上次调用改动了 `iter`(文件系统会推进它),`iov_iter_restore()` 复位后由 io_uring 自己 `iov_iter_advance()` |
| `fast_iov` | 单段 iovec 的内嵌存储,避免为最常见的"一段缓冲区"分配堆内存 |
| `buf_group` | `REQ_F_BUFFER_SELECT` 时的 buffer group(来自 `sqe->buf_index`),`io_buffer_select()` 用它查表 |
| `wpq` / `meta`+`meta_state` | union:缓冲读的页等待队列条目(§3.2 路径 D)与 O_DIRECT 的 PI 元数据(`struct uio_meta`)互斥——前者要求非 `IOCB_DIRECT`,后者要求 `O_DIRECT`(`io_uring/rw.c:888`) |

### 2.3 `struct kiocb` 中与本篇相关的字段(`include/linux/fs.h:379`)

| 字段 | 谁写 | 说明 |
| ---- | ---- | ---- |
| `ki_filp` | `req->file`(overlay 共享) | 目标文件 |
| `ki_pos` | `__io_prep_rw()`:`READ_ONCE(sqe->off)`;`-1` 时由 `io_kiocb_update_pos()` 改为 `file->f_pos` 或 0 | 文件偏移;`REQ_F_CUR_POS` 时完成后回写 `f_pos` |
| `ki_complete` | prep:`IORING_SETUP_IOPOLL` → `io_complete_rw_iopoll`,否则 `io_complete_rw`(`io_uring/rw.c:277`、`:279`);`io_read_mshot()` 置 `NULL` | 非空表示异步 iocb:文件系统可返回 `-EIOCBQUEUED` 并稍后回调;`NULL` 则必须同步返回 |
| `private` | IOPOLL 置 `NULL`(`:864`);metadata 置 `&io->meta`(`:891`) | `iocb_bio_iopoll()` 从这里取 bio;`IOCB_HAS_METADATA` 时文件系统从这里取 PI 参数 |
| `ki_flags` | `__io_prep_rw()` 先清 0;`io_rw_init_file()` 赋 `file->f_iocb_flags` 再叠加 `kiocb_set_rw_flags()` 的结果;issue 途中按需加 `IOCB_NOWAIT`/`IOCB_HIPRI`/`IOCB_WAITQ`/`IOCB_WRITE`/`IOCB_HAS_METADATA` | 见下表 |
| `ki_ioprio` | `sqe->ioprio`(需 `ioprio_check_cap()` 通过)或 `get_current_ioprio()` | 仅 `.ioprio = 1` 的 op 允许 SQE 指定 |
| `ki_write_stream` | `sqe->write_stream` | 写流(write stream)标识,直接透传给文件系统 |
| `ki_waitq` | `io_rw_should_retry()` | `IOCB_WAITQ` 有效时指向 `io->wpq` |

`ki_flags` 的取值分两族(`include/linux/fs.h:339`–`:359`):低 16 位与 `RWF_*` 同值(`IOCB_HIPRI`、`IOCB_DSYNC`、`IOCB_SYNC`、`IOCB_NOWAIT`、`IOCB_APPEND`、`IOCB_ATOMIC`、`IOCB_DONTCACHE`、`IOCB_NOSIGNAL`),由 `kiocb_set_rw_flags()`(`include/linux/fs.h:3452`)从 `sqe->rw_flags` 换算——它顺带做能力校验:`RWF_NOWAIT` 要求 `FMODE_NOWAIT`,否则 `-EOPNOTSUPP`;`RWF_ATOMIC` 只允许 WRITE 且要求 `FMODE_CAN_ATOMIC_WRITE`;`RWF_DONTCACHE` 要求 `FOP_DONTCACHE`;`RWF_NOAPPEND` 遇 `O_APPEND` 且 inode 本身是 append 模式返回 `-EPERM`。高位的 `IOCB_*` 是内核内部标志,本篇用到:

| 标志 | 谁置位 | 含义 |
| ---- | ------ | ---- |
| `IOCB_WRITE`(1<<18) | `io_write()` 在调 `write_iter` 之前 | 方向位:决定完成后是 `kiocb_end_write()` + `fsnotify_modify()` 还是 `fsnotify_access()` |
| `IOCB_DIRECT`(1<<17) | `file->f_iocb_flags`(`O_DIRECT` 打开) | 直通 I/O;IOPOLL 的前提;缓冲读重试(`IOCB_WAITQ`)的前提是它**不**置位 |
| `IOCB_NOWAIT`(= `RWF_NOWAIT`,bit 3) | `io_rw_init_file()`(SQE 带 `RWF_NOWAIT`)或 `__io_read()`/`io_write()` 的 `force_nonblock` 分支 | 告诉文件系统"不能阻塞,会阻塞就返回 `-EAGAIN`";io-wq 里重新 issue 时清掉(`io_uring/rw.c:928`、`:1148`) |
| `IOCB_HIPRI`(= `RWF_HIPRI`) | IOPOLL 环的 `io_rw_init_file()` | 高优先级/轮询完成;非 IOPOLL 环里 SQE 自带 `RWF_HIPRI` 会被拒绝(`io_uring/rw.c:874`) |
| `IOCB_WAITQ`(1<<19) | `io_rw_should_retry()` | 文件系统遇到锁住的 folio 时不要阻塞,用 `ki_waitq` 挂等待队列并返回 `-EIOCBQUEUED` |
| `IOCB_HAS_METADATA`(1<<23) | `io_rw_init_file()`(`REQ_F_HAS_METADATA` 且 `O_DIRECT`) | 携带 PI 元数据 |

### 2.4 `REQ_F_*` 标志(`include/linux/io_uring_types.h:652`–`:717`)

全表见 03 篇 §2.4,这里只列读写路径直接读写的位,并注明在本篇中的角色:

| 标志 | 置位点 | 消费点 | 角色 |
| ---- | ------ | ------ | ---- |
| `REQ_F_SUPPORT_NOWAIT` | `io_file_get_flags()`(`io_uring/io_uring.c:1418`):`O_NONBLOCK` 或 `FMODE_NOWAIT`;fixed file 由 `io_slot_flags()` 从 slot 预存位恢复 | `io_file_supports_nowait()`(`io_uring/rw.c:37`);`io_rw_init_file()` 判定 `REQ_F_NOWAIT` | "文件支持非阻塞尝试"的缓存 |
| `REQ_F_ISREG` | `io_file_get_flags()`:`S_ISREG` | `need_complete_io()`;`io_kiocb_start_write()`/`io_req_end_write()`;`io_prep_async_work()` 的 inode 哈希串行化 | 常规文件:需要 freeze 保护,短读短写要续做 |
| `REQ_F_CAN_POLL` | `io_file_can_poll()`(`io_uring/io_uring.h:615`)首次调用时缓存 | `__io_read()`/`io_read_mshot()`/`io_rw_should_retry()`/`io_file_supports_nowait()` | 避免每个请求反复调 `->poll` |
| `REQ_F_NOWAIT` | `io_rw_init_file()`:`IOCB_NOWAIT` 已置,或 `O_NONBLOCK` 且不 `SUPPORT_NOWAIT`(`io_uring/rw.c:858`) | `io_queue_async()`:`-EAGAIN` 直接失败;`io_rw_should_retry()`/`io_rw_should_reissue()` 返回假 | 禁止任何阻塞或重试 |
| `REQ_F_CUR_POS` | `io_kiocb_update_pos()`(`io_uring/rw.c:473`) | `kiocb_done()` 把 `ki_pos` 写回 `file->f_pos` | 使用并更新当前文件位置 |
| `REQ_F_REISSUE` | `__io_complete_rw_common()`/`io_complete_rw_iopoll()`:异步完成返回 `-EAGAIN`/`-EOPNOTSUPP` 且 `io_rw_should_reissue()` 为真 | `io_free_batch_list()` 清位并 `io_queue_iowq()`(`io_uring/io_uring.c:1167`);`io_req_rw_cleanup()` 因此不走快速回收 | 块层要求重新发起 |
| `REQ_F_BL_NO_RECYCLE` | 与 `REISSUE` 同时置 | `io_kbuf_recycle()` 返回假(08 篇) | 重发时保留 provided buffer |
| `REQ_F_BUFFERS_COMMIT` | kbuf:消耗了 pbuf ring 的 buffer | `io_read()`:`-EAGAIN` 时 `io_kbuf_recycle()` | 释放时递增 ring tail(08 篇) |
| `REQ_F_BUF_MORE` | kbuf:增量消费后 buffer 还有余量 | `__io_put_kbufs()`(`io_uring/kbuf.c:417`);`rw.c` 本身不读它 | 本篇只需知道它影响 CQE 的 buffer id |
| `REQ_F_IMPORT_BUFFER` | `io_prep_reg_iovec()`(`io_uring/rsrc.c:1755`) | `__io_read()`/`io_write()` 开头(`io_uring/rw.c:907`、`:1123`)→ `io_rw_import_reg_vec()`,完成后清位 | READV_FIXED/WRITEV_FIXED:prep 只拷 iovec,issue 时才解析成 bvec |
| `REQ_F_HAS_METADATA` | `io_prep_rw_pi()`(`io_uring/rw.c:240`) | `io_rw_init_file()`:要求 `FMODE_HAS_METADATA` + `O_DIRECT`;`io_rw_should_retry()`/`io_rw_should_reissue()` 不重试;`io_meta_restore()` | 携带 PI 元数据 |
| `REQ_F_IOPOLL` | `io_rw_init_file()`(`:863`);`uring_cmd` 的 issue | `kiocb_done()` 分流;`io_issue_sqe()` → `io_iopoll_req_issued()`;`io_wq_submit_work()` 的 `-EAGAIN` 重试;`io_poll_issue()` 拒绝 | 必须由 `io_do_iopoll()` 收割 |
| `REQ_F_IOPOLL_STATE` | `io_rw_init_file()` 先**清**位(`:870`),`io_hybrid_iopoll_delay()` 置位 | `io_hybrid_iopoll_delay()`:已置位则不再睡眠 | HYBRID_IOPOLL:每个请求只睡一次 |
| `REQ_F_APOLL_MULTISHOT` | `io_read_mshot_prep()`(`io_uring/rw.c:452`) | `io_arm_apoll()` 不加 `EPOLLONESHOT`;`io_read_mshot()` 分流 | armed poll 多次触发 |

### 2.5 `io_ring_ctx` 与 `io_kiocb` 中的 IOPOLL 字段

| 字段 | 位置 | 说明 |
| ---- | ---- | ---- |
| `iopoll_list` | `include/linux/io_uring_types.h:388` | 已发起、等待收割的请求链表。非 SQPOLL 环由 `ctx->uring_lock` 保护,SQPOLL 环只有 `io_sq_thread()` 一个写者(注释 `include/linux/io_uring_types.h:382`) |
| `poll_multi_queue` | `include/linux/io_uring_types.h:387` | `iopoll_list` 中出现不同 `file` 时置真;`io_do_iopoll()` 据此加 `BLK_POLL_ONESHOT`——多设备时不自旋等待 |
| `hybrid_poll_time` | `include/linux/io_uring_types.h:430` | HYBRID_IOPOLL 的估计运行时间(ns);创建时置 `LLONG_MAX`(`io_uring/io_uring.c:253`),之后只减不增(§3.6) |
| `rw_cache` | `include/linux/io_uring_types.h:422` | `struct io_async_rw` 的 per-ring 缓存,`IO_ALLOC_CACHE_MAX`(128)条,销毁时 `io_rw_cache_free()` 释放残留的 `vec` |
| `req->iopoll_completed` | `include/linux/io_uring_types.h:779` | 完成侧 `smp_store_release()`(`io_uring/rw.c:612`),收割侧 `smp_load_acquire()`(`:1365`),配对保证 `cqe.res` 更新先于标志可见 |
| `req->iopoll_start` | `include/linux/io_uring_types.h:816`,与 `io_task_work` union | HYBRID_IOPOLL 的起始时间戳;与 task_work 互斥——IOPOLL 请求不排 task_work |
| `req->iopoll_node` | `include/linux/io_uring_types.h:826`,与 `hash_node`/`rcu_head` union | 挂 `iopoll_list` 的链表节点 |

`issue_flags` 方面(`include/linux/io_uring_types.h:35`–`include/linux/io_uring_types.h:49`),读写路径用 `IO_URING_F_NONBLOCK`(`INT_MIN`,用符号位快速判断)区分"提交者内联尝试"与"可以阻塞的上下文",用 `IO_URING_F_UNLOCKED` 区分是否持有 `uring_lock`(`io_rw_recycle()`、`io_iopoll_req_issued()` 据此决定是否自取锁)。`IO_URING_F_IOPOLL`(1<<10)是 ctx 状态提示,**只**在 `io_uring/uring_cmd.c:266` 被加进 `issue_flags` 传给驱动,`rw.c` 不读它——读写路径判断 IOPOLL 一律看 `REQ_F_IOPOLL` 或 `ctx->flags & IORING_SETUP_IOPOLL`。

### 2.6 `struct io_uring_attr_pi`:PI 元数据(`include/uapi/linux/io_uring.h:125`)

| 字段 | 含义(映射到 `struct uio_meta`/`io_meta_state`) |
| ---- | ---- |
| `flags` / `app_tag` / `seed` | `io->meta.flags`/`app_tag`/`seed`;`seed` 另存 `io->meta_state.seed` 供重试复位 |
| `addr` / `len` | 元数据缓冲区的用户地址与长度,`import_ubuf()` 导入为 `io->meta.iter` |
| `rsvd` | 必须为 0,否则 `-EINVAL` |

SQE 的 `attr_type_mask` 非零时,`__io_prep_rw()` 要求它恰好等于 `IORING_RW_ATTR_FLAG_PI`(目前唯一属性),并以 `sqe->attr_ptr` 为用户地址拷入该结构(`io_uring/rw.c:285`)。`io_prep_rw_pi()`(`io_uring/rw.c:218`)把 `flags`/`app_tag`/`seed` 存进 `io->meta`(`struct uio_meta`),`addr`/`len` 用 `import_ubuf()` 导入为 `io->meta.iter`,置 `REQ_F_HAS_METADATA`。它与 [../block/08-block-integrity.md](../block/08-block-integrity.md) 的 T10 PI(Protection Information)对应:每段数据附带元数据缓冲区,由文件系统/块层写入设备的 integrity 字段。

### 2.7 伴生 opcode 的私有结构

| 结构 | 位置 | 字段 → 来源 |
| ---- | ---- | ---------- |
| `struct io_splice` | `io_uring/splice.c:18` | `file_out`(目标,即 SQE 的 fd)、`off_out`(`sqe->off`)、`off_in`(`sqe->splice_off_in`)、`len`、`splice_fd_in`(`sqe->splice_fd_in`,源 fd 或 fixed file 索引)、`flags`(`sqe->splice_flags`)、`rsrc_node`(fixed file 的引用节点,清理时 `io_put_rsrc_node()`) |
| `struct io_sync` | `io_uring/sync.c:17` | FSYNC:`off`/`len`/`flags`(`sqe->fsync_flags`);SYNC_FILE_RANGE:`off`/`len`/`flags`(`sqe->sync_range_flags`);FALLOCATE:`mode`(`sqe->len`)、`off`、`len`(`sqe->addr`)——注意 FALLOCATE 借用 `addr` 存长度、`len` 存 mode |
| `struct io_fadvise` | `io_uring/advise.c:17` | `offset`(`sqe->off`)、`len`(`sqe->addr`,为 0 时取 `sqe->len`)、`advice`(`sqe->fadvise_advice`) |
| `struct io_madvise` | `io_uring/advise.c:24` | `addr`、`len`(`sqe->off`,为 0 时取 `sqe->len`)、`advice`;不需要文件(`.needs_file` 未置) |

### 2.8 本篇 opcode 在 `io_issue_defs[]` 中的属性(`io_uring/opdef.c`)

| opcode | 行号(`io_uring/opdef.c`) | `pollin`/`pollout` | `buffer_select` | `vectored` | `iopoll` | `plug` | `ioprio` | `prep` / `issue` |
| ------ | ---- | ------------------ | --------------- | ---------- | -------- | ------ | ------- | ----------------- |
| `READ` / `READV` | `:242` / `:61` | in | 是 | 否 / 是 | 是 | 是 | 是 | `io_prep_read`/`io_prep_readv` → `io_read` |
| `READ_FIXED` / `READV_FIXED` | `:95` / `:546` | in | 否 | 否 / 是 | 是 | 是 | 是 | `io_prep_read_fixed`/`io_prep_readv_fixed` → `io_read_fixed`/`io_read` |
| `READ_MULTISHOT` | `:453` | in | 是(必需) | 否 | **否** | 否 | 否 | `io_read_mshot_prep` → `io_read_mshot` |
| `WRITE` / `WRITEV` | `:255` / `:75` | out | 否 | 否 / 是 | 是 | 是 | 是 | `io_prep_write`/`io_prep_writev` → `io_write` |
| `WRITE_FIXED` / `WRITEV_FIXED` | `:107` / `:559` | out | 否 | 否 / 是 | 是 | 是 | 是 | `io_prep_write_fixed`/`io_prep_writev_fixed` → `io_write_fixed`/`io_write` |
| `SPLICE` / `TEE` | `:325` / `:345` | — | 否 | 否 | 否 | 否 | 否 | `io_splice_prep`/`io_tee_prep` → `io_splice`/`io_tee` |
| `FSYNC` / `SYNC_FILE_RANGE` / `FALLOCATE` | `:89` / `:132` / `:215` | — | — | — | 否 | 否 | 否 | 见 §3.8 |
| `FADVISE` / `MADVISE` | `:268` / `:274` | — | — | — | 否 | 否 | 否 | 见 §3.8 |

`buffer_select` 决定 `io_init_req()` 是否接受 `IOSQE_BUFFER_SELECT`;`vectored` 决定 `__io_import_rw_buffer()` 走 `io_import_vec()` 还是 `import_ubuf()`;`plug` 让提交循环在发起前 `blk_start_plug()` 批量收集 bio(02 篇 §3.2);`READ_MULTISHOT` 没有 `iopoll` 位,所以 IOPOLL 环提交它会直接 `-EINVAL`(`io_uring/io_uring.c:1893`)。所有读写 op 的 `.async_size = sizeof(struct io_async_rw)`,`io_cold_defs[]` 里它们都挂 `io_readv_writev_cleanup` 与 `io_rw_fail`(`READ_MULTISHOT` 只有前者)。

## 3. 核心流程

### 3.1 READ 的完整路径

```mermaid
flowchart TD
    SQE["SQE: IORING_OP_READ"] --> P["io_prep_read() → io_prep_rw()"]
    P --> P1["__io_prep_rw(): ki_pos/addr/len/flags/ioprio,<br/>按 ring 选 ki_complete"]
    P --> P2["io_rw_do_import() → io_import_rw_buffer()<br/>普通 iov / fixed buffer / provided buffer → io->iter"]
    P2 --> Q["io_queue_sqe() → io_issue_sqe() → io_read()"]
    Q --> I["__io_read(): io_rw_init_file()<br/>校验 FMODE_READ, 设 IOCB_NOWAIT"]
    I --> V["io_iter_do_read() → file->read_iter(&rw->kiocb, &io->iter)<br/>(无 read_iter 时 loop_rw_iter)"]
    V --> R{返回值}
    R -->|"ret == 请求长度 / ret <= 0 /<br/>不需要续读"| K["kiocb_done(): IOU_COMPLETE<br/>io_req_complete_defer() → CQE"]
    R -->|"-EIOCBQUEUED"| S["IOU_ISSUE_SKIP_COMPLETE:<br/>fs 稍后回调 ki_complete = io_complete_rw()"]
    S --> TW["io_complete_rw(): 设 res, 挂 task_work<br/>io_req_rw_complete() → fsnotify, io_put_kbuf(), CQE"]
    R -->|"-EAGAIN 且 file 可 poll"| A1["返回 -EAGAIN → io_queue_async()<br/>io_arm_poll_handler() 武装 poll"]
    A1 -->|就绪| TW2["task_work io_req_task_submit()<br/>→ io_queue_sqe() 重新 issue"]
    A1 -->|"ABORTED"| W1["io_queue_iowq()"]
    R -->|"短读且 ISREG/块设备,<br/>非 NOWAIT,非 pollable"| L["循环: io_rw_should_retry() 设 IOCB_WAITQ<br/>再调 read_iter → __folio_lock_async() → -EIOCBQUEUED"]
    L -->|folio 解锁| CB["io_async_buf_func()<br/>→ io_req_task_queue() → 重新 issue"]
    R -->|"-EAGAIN 且 NOWAIT<br/>或 io-wq 内非 IOPOLL"| F["io_fixup_restart_res() 后返回<br/>→ -EAGAIN 失败"]
    R -->|IOPOLL 环| IP["io_complete_rw_iopoll(): iopoll_completed = 1<br/>→ io_iopoll_req_issued() → ctx->iopoll_list"]
    IP --> RP["io_do_iopoll(): 逐个 ->iopoll(),<br/>完成者移入 compl_reqs → __io_submit_flush_completions()"]
    W1 --> V
    TW2 --> V
    CB --> V
```

三个阶段的责任划分:**prep**(`__io_prep_rw()` + 缓冲区导入)只做不失败即不可逆的解析——它运行在 `io_submit_sqes()` 的循环里,没有 `req->file`(fixed file 在 `io_assign_file()` 才解析),所以任何依赖文件能力的检查都推迟到 issue;**issue**(`__io_read()`)在拿到文件后先 `io_rw_init_file()` 把文件能力翻译成标志,再 `rw_verify_area()` + `->read_iter()`;**complete** 分内联(`kiocb_done()`,仅 `ret >= 0` 且非 IOPOLL)与回调(`io_complete_rw()`,文件系统异步完成或出错)两条,最终都汇入 `io_req_complete_defer()`/`io_req_complete_post()` 投 CQE。

### 3.2 `-EAGAIN` 的三条去向与 `REQ_F_REISSUE`

`__io_read()`(`io_uring/rw.c:947`)对 `-EAGAIN` 的分流是本篇最值得记住的一段:

| 条件(按源码顺序) | 去向 | 后续 |
| ----------------- | ---- | ---- |
| A. `io_file_can_poll(req)` | 直接返回 `-EAGAIN`,由 `io_queue_async()`(`io_uring/io_uring.c:1717`)调 `io_arm_poll_handler()`(`io_uring/poll.c:739`)武装 poll | `IO_APOLL_READY` → task_work 重新 issue;`IO_APOLL_OK` → 等待就绪(13 篇);`IO_APOLL_ABORTED` → 走 C |
| B. 非内联(已在 io-wq)且非 IOPOLL | 返回 `-EAGAIN`,`io_wq_submit_work()` 不再重试 → `-EAGAIN` 失败 | worker 里阻塞读还会 `-EAGAIN` 说明文件系统真的不支持 |
| C. `REQ_F_NOWAIT` | 返回 `-EAGAIN`,`io_queue_async()` 直接 `io_req_defer_failed()` | 用户要求不等待 |
| D. 其余(内联、不可 poll、非 NOWAIT) | `ret = 0`,进入短读续读循环(§3.3),用 `IOCB_WAITQ` 挂页等待队列 | 若 `io_rw_should_retry()` 也返回假(无 `FOP_BUFFER_RASYNC`)→ 清 `IOCB_WAITQ` 返回 `-EAGAIN` → `io_queue_async()` → 不可 poll 则 `io_queue_iowq()` |

写侧 `io_write()` 的分流更简单:`-EAGAIN` 且 `REQ_F_NOWAIT` 直接完成;否则 `!force_nonblock` 时若 `REQ_F_IOPOLL` 返回 `-EAGAIN` 让 `io_wq_submit_work()` `cond_resched()` 后重试(块层请求槽可能暂时耗尽),其它情况直接 `kiocb_done()`;`force_nonblock` 时统一跳 `ret_eagain` 恢复 `iter`/metadata、结束写计数后返回 `-EAGAIN`(`io_uring/rw.c:1201`)。

第四条去向是 **`REQ_F_REISSUE`**:请求已经异步完成(文件系统回调了 `ki_complete`),但结果是 `-EAGAIN`/`-EOPNOTSUPP` 且 `io_rw_should_reissue()`(`io_uring/rw.c:482`)为真——仅 `CONFIG_BLOCK`、块设备或常规文件、非 NOWAIT、非 io-wq worker(或 IOPOLL)、ring 未在退出。此时 `__io_complete_rw_common()` 不设 `REQ_F_FAIL`,而是置 `REQ_F_REISSUE | REQ_F_BL_NO_RECYCLE`,`io_free_batch_list()` 看到该位就清掉并 `io_queue_iowq()` 重新入队(`io_uring/io_uring.c:1167`);`io_meta_restore()`/`iov_iter_restore()` 在 `io_rw_should_reissue()` 里已经把 `iter` 复位。

### 3.3 短读与短写

**短读**(inline 路径):`__io_read()` 中,若 `0 < ret < req->cqe.res`、`force_nonblock`、非 `NOWAIT`、`need_complete_io(req)`(常规文件或块设备,`io_uring/rw.c:826`)且非 multishot,进入续读循环(`io_uring/rw.c:976`–`io_uring/rw.c:1009`):先 `iov_iter_restore()` 复位到 issue 前快照(不信任文件系统对 `iter` 的改动),然后每轮 `iov_iter_advance(&io->iter, ret)`、`bytes_done += ret`、保存新快照、`io_rw_should_retry()` 挂 `IOCB_WAITQ` 后再调 `read_iter`。三种出口:`iter` 耗尽(`break`,返回累计值——注意返回的 `ret` 是**最后一段**的长度,`kiocb_done()` 再经 `io_fixup_rw_res()` 把 `bytes_done` 加回去);`-EIOCBQUEUED`(挂在 folio 等待队列上,`IOU_ISSUE_SKIP_COMPLETE`);`io_rw_should_retry()` 为假(清 `IOCB_WAITQ`,返回 `-EAGAIN` 走 §3.2 的 C/D)。`io_async_buf_func()`(`io_uring/rw.c:747`)是等待队列回调:folio 解锁唤醒时 `wake_page_match()` 匹配到本请求,清 `IOCB_WAITQ`、摘链、`io_req_task_queue()`——回到任务上下文重新 issue,此时 `iter` 已推进、`ki_pos` 已前进、`bytes_done` 已累计,由 `io_fixup_rw_res()` 汇总。

**短写**:`io_write()` 没有循环。`ret2 >= 0 && ret2 != req->cqe.res && need_complete_io(req)` 时记 `trace_io_uring_short_write`,保存 `iter` 状态、`bytes_done += ret2`、若已加写计数则 `io_req_end_write()` 解掉 freeze 保护,返回 `-EAGAIN`(`io_uring/rw.c:1182`)——由 io-wq 做阻塞续写。这个分支只在 `!force_nonblock || ret2 != -EAGAIN` 时到达,即内联短写一定转 io-wq;worker 内再次短写则返回 `-EAGAIN` 结束(`io_wq_submit_work()` 对非 IOPOLL、非 pollable 的请求 `break` 后 `io_req_task_queue_fail()`)。

**`io_fixup_rw_res()`**(`io_uring/rw.c:553`)是汇总点:`bytes_done > 0` 时,负结果被替换为 `bytes_done`(已成功的部分不算失败),正结果加上它。

### 3.4 WRITE 与 READ 的差异

| 环节 | READ | WRITE |
| ---- | ---- | ----- |
| 权限 | `FMODE_READ` | `FMODE_WRITE`(`io_uring/rw.c:840`) |
| 非阻塞可行性 | `io_file_supports_nowait(req, EPOLLIN)` | `io_file_supports_nowait(req, EPOLLOUT)`;此外缓冲写常规文件要求 `FOP_BUFFER_WASYNC`(`io_uring/rw.c:1141`,xfs 有、ext4 无),否则直接 `-EAGAIN` 转 io-wq |
| 缓冲区导入 | prep 期(`io_prep_rw()`) | 同左;但 `WRITEV_FIXED` 与 `READV_FIXED` 一样延迟到 issue |
| 冻结保护 | 无 | `io_kiocb_start_write()`(`:1095`):常规文件必须先拿 `SB_FREEZE_WRITE` 写权限——可阻塞时 `kiocb_start_write()`,`IOCB_NOWAIT` 时 `sb_start_write_trylock()` 失败即 `-EAGAIN` |
| 完成通知 | `fsnotify_access()` | `kiocb_end_write()` + `fsnotify_modify()`;`IOCB_WRITE` 位决定走哪边 |
| 短传输 | 续读循环 / waitqueue | 转 io-wq 阻塞续写 |
| 多次触发 | `READ_MULTISHOT` | 无 |

`kiocb_start_write()`(`include/linux/fs.h:2788`)拿锁后立刻 `__sb_writers_release()` 骗过 lockdep(因为锁会跨系统调用返回用户态持有),真正的 `sb_end_write()` 在 `kiocb_end_write()`(`include/linux/fs.h:2806`),先 `__sb_writers_acquired()` 再解。`io_complete_rw()` 开头那句"ring owner may block in freeze_super() before task_work runs"说的就是:如果 `ki_complete` 回调时发现是写请求,必须**立刻**结束写权限,不能等 task_work——否则 `freeze_super()` 会一直等这个写者。

### 3.5 IOPOLL:发起与收割

```text
提交侧(io_submit_sqes → io_issue_sqe → io_read)
  io_rw_init_file(): IORING_SETUP_IOPOLL 且 IOCB_DIRECT 且 f_op->iopoll
                     → REQ_F_IOPOLL, IOCB_HIPRI, ki_complete = io_complete_rw_iopoll
  __io_read() → read_iter(kiocb{HIPRI}) → -EIOCBQUEUED
  io_issue_sqe(): IOU_ISSUE_SKIP_COMPLETE 且 REQ_F_IOPOLL
                 → io_iopoll_req_issued() 入 ctx->iopoll_list 尾部
                                        │
设备完成(中断被轮询替代,blk_mq_poll 驱动)  ▼
  bio_endio → iocb_bio_iopoll 的完成回调 → ki_complete = io_complete_rw_iopoll()
                 → smp_store_release(&req->iopoll_completed, 1)
                                        │
收割侧(持 uring_lock)                   ▼
  io_iopoll_check() [io_uring_enter GETEVENTS, 02 篇]  /  io_sq_thread() [SQPOLL]
                             ▼
  io_do_iopoll(ctx, force_nonspin):
    poll_flags = (poll_multi_queue || force_nonspin) ? BLK_POLL_ONESHOT : 0
    iob.poll_ctx = ctx
    ┌─ list_for_each_entry(req, &ctx->iopoll_list) ────────────────────┐
    │ if (req->iopoll_completed) break   ← 队首已完成,先去收割        │
    │ ret = classic_poll(req) | hybrid_poll(req)   → f_op->iopoll()   │
    │     → iocb_bio_iopoll() → bio_poll() → blk_mq_poll(q, cookie,iob)│
    │ if (ret) poll_flags |= BLK_POLL_ONESHOT                          │
    │ if (iob.req_list 非空 || req->iopoll_completed) break            │
    └──────────────────────────────────────────────────────────────────┘
    iob.complete(&iob)        ← 批量完成 blk_mq_poll 顺带收割的其它 bio
    list_for_each_entry_safe(req, tmp, &ctx->iopoll_list):
        smp_load_acquire(&req->iopoll_completed)? 否 → continue
        list_del; wq_list_add_tail(&req->comp_list, &ctx->submit_state.compl_reqs)
        req->cqe.flags |= io_put_kbuf(...); io_req_rw_cleanup(req, 0)
    __io_submit_flush_completions(ctx)   ← 批量填 CQE、跑 link
```

谁置 `REQ_F_IOPOLL`:`io_rw_init_file()`(`io_uring/rw.c:860`)在 `ctx->flags & IORING_SETUP_IOPOLL` 时要求 `IOCB_DIRECT` **且** `file->f_op->iopoll` 非空,否则 `-EOPNOTSUPP`。这就是"IOPOLL 只允许特定文件"的源码依据:必须是 `O_DIRECT` 打开,且文件提供 `->iopoll`——本树中设置 `.iopoll = iocb_bio_iopoll` 的只有裸块设备 `def_blk_fops`(`block/fops.c:1015`)与 ext4(`fs/ext4/file.c:1037`)、xfs(`fs/xfs/xfs_file.c:2168`)、f2fs(`fs/f2fs/file.c:5912`)、gfs2(`fs/gfs2/file.c:1594`)、zonefs(`fs/zonefs/file.c:878`),btrfs 等没有;此外设备队列还要满足 `blk_mq_can_poll()`(`block/blk-mq.h:461`:`BLK_FEAT_POLL` 且有 `HCTX_TYPE_POLL` 队列),否则 `blk_mq_poll()` 直接返回 0(`block/blk-mq.c:5302`,见 [../block/03-block-blk-mq.md](../block/03-block-blk-mq.md))。`io_init_req()` 在提交时就用 `def->iopoll` 拒绝了不支持轮询的 opcode(`io_uring/io_uring.c:1893`)。

`io_iopoll_req_issued()`(`io_uring/io_uring.c:1377`)**在 issue 之后**才把请求挂到 `iopoll_list`(注释解释:防止收割线程在发起者还在访问 kiocb 时就看到它);io-wq 上下文(`IO_URING_F_UNLOCKED`)要自取 `uring_lock`;它还维护 `poll_multi_queue`,并在 SQPOLL 环下唤醒等待的 sq 线程。`IO_URING_F_IOPOLL` 与读写路径无关(§2.5)。

`io_do_iopoll()`(`io_uring/rw.c:1313`)的返回值是本次收割的请求数;`< 0` 表示轮询出错直接上抛。`force_nonspin` 来自 `io_iopoll_check(ctx, !min_events)`——应用只要 0 个事件时只收割不自旋。SQPOLL 线程在每次循环开始也调 `io_do_iopoll(ctx, true)`(`io_uring/sqpoll.c:244`),ring 退出时 `io_iopoll_try_reap_events()`(`io_uring/io_uring.c:1271`)循环收割直到 `iopoll_list` 空。

### 3.6 HYBRID_IOPOLL:`IORING_SETUP_HYBRID_IOPOLL`

纯 IOPOLL 由应用线程忙等,对延迟极高的设备(如 NVMe)CPU 占用可观。HYBRID 模式让 `io_do_iopoll()` 在第一次轮询某个请求**之前**先睡一小会儿,期望醒来时设备已完成(`io_uring/rw.c:1344` 分流到 `io_uring_hybrid_poll()`)。

- `io_rw_init_file()` 为每个请求清 `REQ_F_IOPOLL_STATE`、记 `iopoll_start`(`io_uring/rw.c:868`–`io_uring/rw.c:872`);`io_uring_enter()` 侧 `HYBRID_IOPOLL` 必须与 `IOPOLL` 同设(`io_uring/io_uring.c:2930`)。
- `io_hybrid_iopoll_delay()`(`io_uring/rw.c:1257`):已睡过(`REQ_F_IOPOLL_STATE`)或 `hybrid_poll_time == LLONG_MAX`(还没采样)则返回 0;否则睡 `hybrid_poll_time / 2`——用 `hrtimer_sleeper` + `set_current_state(TASK_INTERRUPTIBLE)` + `io_schedule()` 的标准定时睡眠,然后置 `REQ_F_IOPOLL_STATE`,返回实际请求的睡眠时长。
- `io_uring_hybrid_poll()`(`io_uring/rw.c:1291`):`runtime = now - iopoll_start - sleep_time`,若小于 `ctx->hybrid_poll_time` 则**写回最小值**(不是平均值)。注释解释取最小的原因:多个设备共用一个 ring 时,按最慢设备睡会错过快设备的完成。

### 3.7 `IORING_OP_READ_MULTISHOT`

`io_read_mshot_prep()`(`io_uring/rw.c:436`)要求 `IOSQE_BUFFER_SELECT`(必须用 provided buffer)、`addr`/`len` 都为 0(缓冲区完全由 buffer group 决定),置 `REQ_F_APOLL_MULTISHOT`。`io_read_mshot()`(`:1026`)要求文件可 poll(`-EBADFD`),把 `ki_complete` 置 `NULL` 强制同步语义,然后复用 `__io_read()`:

| `__io_read()` 结果 | 处理 |
| ------------------ | ---- |
| `-EAGAIN` | 回收 buffer(`rw->len = 0` 以免限制后续读取长度),返回 `IOU_RETRY` 让 poll 处理接管(`io_queue_async()` 武装 poll;13 篇) |
| `<= 0` | 回收 buffer;`< 0` 则 `req_set_fail()`;走到末尾 `io_req_set_res()` + `IOU_COMPLETE`,请求结束 |
| `> 0` 且 `REQ_F_APOLL_MULTISHOT` | `io_put_kbuf()` 归还 buffer 得 cflags,`io_req_post_cqe(req, ret, cflags | IORING_CQE_F_MORE)` 投 CQE;成功则返回 `IOU_RETRY`(若本次 issue 带 `IO_URING_F_MULTISHOT`,还要 `io_poll_multishot_retry()` 让 poll 立即再试一次,否则要等下一次事件);失败(CQ 溢出)则走结束路径 |

### 3.8 SPLICE/TEE、FSYNC/FALLOCATE/SYNC_FILE_RANGE、MADVISE/FADVISE:统一的 FORCE_ASYNC 模式

这七个 opcode 中有六个的 `->prep()` 无条件置 `REQ_F_FORCE_ASYNC`(`io_uring/splice.c:40`、`io_uring/sync.c:35`、`io_uring/sync.c:68`、`io_uring/sync.c:97`、`io_uring/advise.c:44`),`->issue()` 开头 `WARN_ON_ONCE(issue_flags & IO_URING_F_NONBLOCK)`,然后调用 VFS 同步接口、`io_req_set_res()`、返回 `IOU_COMPLETE`。也就是说它们只在 io-wq worker 里执行,没有内联/轮询分支。`FADVISE` 是唯一例外:`io_fadvise_force_async()`(`io_uring/advise.c:67`)只对 `POSIX_FADV_NORMAL`/`RANDOM`/`SEQUENTIAL` 三个不涉及 I/O 的建议允许内联执行(`:79` 不置 `FORCE_ASYNC`),其余(`DONTNEED`、`WILLNEED` 等)仍强制 io-wq。

| opcode | VFS 调用 | 要点 |
| ------ | -------- | ---- |
| `SPLICE` | `do_splice(in, poff_in, out, poff_out, len, flags)`(`fs/splice.c:1303`) | `off_in`/`off_out` 为 `-1` 时传 `NULL`(用当前偏移);输入 fd 由 `io_splice_get_file()` 解析(`io_uring/splice.c:59`)——普通 fd 走 `io_file_get_normal()` 后 `fput()`,`SPLICE_F_FD_IN_FIXED` 走 fixed file 表并 `node->refs++`,清理时 `io_put_rsrc_node()`;`flags` 只允许 `SPLICE_F_FD_IN_FIXED | SPLICE_F_ALL`;`ret != sp->len` 即 `req_set_fail()` |
| `TEE` | `do_tee(in, out, len, flags)`(`fs/splice.c:1969`) | prep 要求 `splice_off_in`/`off` 都为 0(`io_uring/splice.c:45`);其余同上。pipe/splice 内部见 [../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md) |
| `FSYNC` | `vfs_fsync_range(file, off, end, datasync)`(`fs/sync.c:178`) | `fsync_flags` 只允许 `IORING_FSYNC_DATASYNC`;`off < 0` 非法;`end = off + len`,`end <= 0` 时用 `LLONG_MAX`(整个文件) |
| `FALLOCATE` | `vfs_fallocate(file, mode, off, len)`(`fs/open.c:250`) | 成功后 `fsnotify_modify()`;`sqe->rw_flags`/`buf_index`/`splice_fd_in` 必须为 0 |
| `SYNC_FILE_RANGE` | `sync_file_range(file, off, len, flags)`(`fs/sync.c:224`) | `sqe->addr` 必须为 0 |
| `MADVISE` | `do_madvise(current->mm, addr, len, advice)`(`mm/madvise.c:2007`) | `CONFIG_ADVISE_SYSCALLS && CONFIG_MMU` 否则 `-EOPNOTSUPP`;作用对象是**提交任务**的地址空间 |
| `FADVISE` | `vfs_fadvise(file, offset, len, advice)`(`mm/fadvise.c:179`) | `ret < 0` 时 `req_set_fail()` |

### 3.9 与旧版本的差异

以下只列本树源码核实的事实,与 5.15/6.x 资料对照时以本树为准:

- `struct io_rw.len` 是 `u32`(与 `sqe->len` 同宽);新增 `ki_write_stream` 透传;prep 期就按 `IORING_SETUP_IOPOLL` 选定 `ki_complete`,文件能力检查(`io_rw_init_file()`)全部在 issue 期,`ki_flags` 从 `file->f_iocb_flags` 起算。
- `READV_FIXED`/`WRITEV_FIXED` 存在:prep 只 `iovec_from_user()` 拷 iovec 并置 `REQ_F_IMPORT_BUFFER`,issue 期才 `io_import_reg_vec()` 解析成 bvec;PI 元数据(`sqe->attr_type_mask`/`attr_ptr`、`REQ_F_HAS_METADATA`、`IOCB_HAS_METADATA`)存在,且要求 `O_DIRECT`。
- `IORING_SETUP_HYBRID_IOPOLL` 存在;`hybrid_poll_time` 取运行时**最小值**而非平均。
- `io_async_rw` 从 `ctx->rw_cache` 分配(alloc cache),`struct_group(clear, ...)` 控制复用时的清零范围;`vec.nr > 256` 不回收。
- `io_do_iopoll()` 用 `struct io_comp_batch`(`iob.poll_ctx = ctx`)与 `iob.complete()` 批量完成,同时服务 `uring_cmd`(`io_uring_classic_poll()` 分流);完成的请求进 `submit_state.compl_reqs` 由 `__io_submit_flush_completions()` 批量投递。
- `loop_rw_iter()` 对 `IO_REGBUF_F_KBUF`(内核提供的 provided buffer)返回 `-EFAULT`;`io_file_supports_nowait()` 在无 `FMODE_NOWAIT` 但文件可 poll 时,用 `vfs_poll()` 探测当前是否就绪,而不是直接 punt。

## 4. 关键代码走读

### 4.1 `io_uring/rw.c:245(__io_prep_rw)` —— 九个读写 op 的公共 prep

```c
static int __io_prep_rw(struct io_kiocb *req, const struct io_uring_sqe *sqe,
			int ddir)
{
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	struct io_async_rw *io;
	u64 attr_type_mask;
	if (io_rw_alloc_async(req))
		return -ENOMEM;
	io = req->async_data;
	rw->kiocb.ki_pos = READ_ONCE(sqe->off);
	req->buf_index = READ_ONCE(sqe->buf_index);	/* fixed buffer 也读 */
	io->buf_group = req->buf_index;
	/* ... ioprio: 非零需 ioprio_check_cap(),否则 get_current_ioprio() */
	rw->kiocb.ki_flags = 0;
	rw->kiocb.ki_write_stream = READ_ONCE(sqe->write_stream);
	if (req->ctx->flags & IORING_SETUP_IOPOLL)
		rw->kiocb.ki_complete = io_complete_rw_iopoll;
	else
		rw->kiocb.ki_complete = io_complete_rw;
	rw->addr = READ_ONCE(sqe->addr);
	rw->len = READ_ONCE(sqe->len);
	rw->flags = (__force rwf_t) READ_ONCE(sqe->rw_flags);
	attr_type_mask = READ_ONCE(sqe->attr_type_mask);
	if (attr_type_mask) {	/* 目前只支持 PI 属性 */
		if (attr_type_mask != IORING_RW_ATTR_FLAG_PI)
			return -EINVAL;
		return io_prep_rw_pi(req, rw, ddir, READ_ONCE(sqe->attr_ptr));
	}
	return 0;
}
```

输入:已初始化的 `req`(`ctx`/`user_data`/`flags` 已就绪)与 SQE;上下文:`io_submit_sqes()`,持 `uring_lock`。所有 SQE 字段用 `READ_ONCE` 读(应用可能并发改内存)。`buf_index` 无论是否 fixed buffer 都读入,因为它同时是 provided buffer 的 group id。`ki_complete` 的选择决定文件系统异步完成时走哪条回调——这是后面 `io_rw_done()`/`kiocb_done()` 分流的基础。`attr_type_mask` 非零时**不返回 0**,而是返回 `io_prep_rw_pi()` 的结果(`0` 或负错),后续 `io_prep_rw()` 看到 `unlikely(ret)` 非零会直接返回而跳过缓冲区导入,这是有意的:metadata 请求的 `iter` 由 `io_prep_rw_pi()` 自己导入。返回值:`0` 或 `-ENOMEM`/`-EINVAL`/`-EFAULT`/`ioprio_check_cap()` 的错误。

### 4.2 `io_uring/rw.c:96(__io_import_rw_buffer)` —— 普通 iov / fixed buffer / provided buffer 三路

```c
static int __io_import_rw_buffer(int ddir, struct io_kiocb *req,
				 struct io_async_rw *io, struct io_br_sel *sel,
				 unsigned int issue_flags)
{
	const struct io_issue_def *def = &io_issue_defs[req->opcode];
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	size_t sqe_len = rw->len;

	sel->addr = u64_to_user_ptr(rw->addr);
	if (def->vectored && !(req->flags & REQ_F_BUFFER_SELECT))
		return io_import_vec(ddir, req, io, sel->addr, sqe_len);

	if (io_do_buffer_select(req)) {
		*sel = io_buffer_select(req, &sqe_len, io->buf_group, issue_flags);
		if (!sel->addr)
			return -ENOBUFS;
		rw->addr = (unsigned long) sel->addr;
		rw->len = sqe_len;
	}
	return import_ubuf(ddir, sel->addr, sqe_len, &io->iter);
}
```

三路:**(1)** 向量 op 且非 buffer select → `io_import_vec()`(`io_uring/rw.c:69`):`__import_iovec()` 把用户 iovec 数组拷进 `fast_iov`(单段)或 `io->vec.iovec`(多段,置 `REQ_F_NEED_CLEANUP`),compat 模式由 `io_is_compat()` 决定布局;**(2)** provided buffer → `io_buffer_select()`(`io_uring/kbuf.c:231`)返回 `io_br_sel`(地址 + 所属 `buf_list`),`rw->addr`/`rw->len` 被**改写**为实际 buffer,后续 `io_put_kbuf()` 用 `sel->buf_list` 归还;**(3)** 其余 → `import_ubuf()` 建单段 `iov_iter`。fixed buffer 不在这里:`io_prep_read_fixed()`/`io_prep_write_fixed()` 只调 `__io_prep_rw()` 不做导入,推迟到 issue 期由 `io_init_rw_fixed()` 处理(§4.3)——`io_find_buf_node()` 带 `issue_flags` 参数,推迟后可在 io-wq 等不持 `uring_lock` 的上下文里按需取锁(推迟的设计动机属推测:避免 prep 与 issue 之间长期持有 rsrc node 引用)。外层 `io_import_rw_buffer()`(`:118`)在成功后 `iov_iter_save_state()` 存快照。`READV` + buffer select 是非法组合吗?不是:`io_prep_rwv()`(`:331`)在 prep 时调 `io_iov_buffer_select_prep()`(`io_uring/rw.c:52`)要求 `rw->len == 1` 并把 `rw->len` 改成那一个 iovec 的长度,于是 issue 时走第 (2) 路。返回值:`0` 或负错;`-ENOBUFS` 表示 buffer group 为空。

### 4.3 `io_uring/rw.c:359(io_init_rw_fixed)` 与 `io_uring/rw.c:385(io_rw_import_reg_vec)` —— fixed buffer 的延迟导入

```c
static int io_init_rw_fixed(struct io_kiocb *req, unsigned int issue_flags,
			    int ddir)
{
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	struct io_async_rw *io = req->async_data;
	int ret;

	if (io->bytes_done)
		return 0;

	ret = io_import_reg_buf(req, &io->iter, rw->addr, rw->len, ddir,
				issue_flags);
	iov_iter_save_state(&io->iter, &io->iter_state);
	return ret;
}
```

`io_read_fixed()`(`io_uring/rw.c:1210`)/`io_write_fixed()`(`io_uring/rw.c:1221`)在调 `io_read()`/`io_write()` 之前先调它。`bytes_done != 0` 表示这是重发(短读/REISSUE 后),`iter` 已经推进过,不能重新导入。`io_import_reg_buf()`(`io_uring/rsrc.c:1281`)→ `io_find_buf_node()` 按 `req->buf_index` 取注册节点 → `io_import_fixed()` 验证 `[addr, addr+len)` 落在注册区间内并建 bvec 型 `iov_iter`(07 篇)。`READV_FIXED` 走的是另一条:`io_rw_prep_reg_vec()`(`io_uring/rw.c:402`)在 prep 期只拷 iovec 数组并置 `REQ_F_IMPORT_BUFFER`;`__io_read()`/`io_write()` 开头看到该位才调 `io_rw_import_reg_vec()` → `io_import_reg_vec()`(`io_uring/rsrc.c:1687`)把每个 iovec 解析到注册缓冲区的 bvec,成功后清位。`READV_FIXED`/`WRITEV_FIXED` 没有自己的 `->issue()`,复用 `io_read`/`io_write`(`io_uring/opdef.c:557(io_read)`、`io_uring/opdef.c:571(io_write)`)。

### 4.4 `io_uring/rw.c:436(io_read_mshot_prep)` —— multishot 的约束

```c
int io_read_mshot_prep(struct io_kiocb *req, const struct io_uring_sqe *sqe)
{
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	int ret;

	/* must be used with provided buffers */
	if (!(req->flags & REQ_F_BUFFER_SELECT))
		return -EINVAL;

	ret = __io_prep_rw(req, sqe, ITER_DEST);
	if (unlikely(ret))
		return ret;

	if (rw->addr || rw->len)
		return -EINVAL;

	req->flags |= REQ_F_APOLL_MULTISHOT;
	return 0;
}
```

四条约束:必须带 `IOSQE_BUFFER_SELECT`(由 `io_init_req()` 根据 `def->buffer_select` 合法化并从 `sqE->buf_group` 填 `buf_index`);`addr` 必须为 0(每次读的缓冲区由 buffer group 提供);`len` 必须为 0(长度由选中 buffer 决定,`io_read_mshot()` 每次成功后也把 `rw->len` 复 0 防止钳制后续大小);不调 `io_rw_do_import()`,缓冲区在 issue 期选。`REQ_F_APOLL_MULTISHOT` 让 `io_arm_apoll()`(`io_uring/poll.c:713`)不加 `EPOLLONESHOT`,poll 一次武装多次触发。它与 `REQ_F_MULTISHOT`(poll/recv/accept 等用)不同,`io_wq_submit_work()` 对两者都拒绝 io-wq 执行(`io_uring/io_uring.c:1609`)。

### 4.5 `io_uring/rw.c:832(io_rw_init_file)` —— 把文件能力翻译成标志

```c
static int io_rw_init_file(struct io_kiocb *req, fmode_t mode, int rw_type)
{
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	struct kiocb *kiocb = &rw->kiocb;
	struct io_ring_ctx *ctx = req->ctx;
	struct file *file = req->file;
	int ret;
	if (unlikely(!(file->f_mode & mode)))
		return -EBADF;
	if (!(req->flags & REQ_F_FIXED_FILE))	/* fixed file 的位由 io_slot_flags() 预存 */
		req->flags |= io_file_get_flags(file);
	kiocb->ki_flags = file->f_iocb_flags;
	ret = kiocb_set_rw_flags(kiocb, rw->flags, rw_type);
	if (unlikely(ret))
		return ret;
	if (kiocb->ki_flags & IOCB_NOWAIT ||	/* RWF_NOWAIT,或 O_NONBLOCK 且无 FMODE_NOWAIT */
	    ((file->f_flags & O_NONBLOCK && !(req->flags & REQ_F_SUPPORT_NOWAIT))))
		req->flags |= REQ_F_NOWAIT;
	if (ctx->flags & IORING_SETUP_IOPOLL) {
		if (!(kiocb->ki_flags & IOCB_DIRECT) || !file->f_op->iopoll)
			return -EOPNOTSUPP;
		req->flags |= REQ_F_IOPOLL;
		kiocb->private = NULL;
		kiocb->ki_flags |= IOCB_HIPRI;
		req->iopoll_completed = 0;
		req->cqe.flags = 0;
	} else if (kiocb->ki_flags & IOCB_HIPRI)	/* 非 IOPOLL 环拒绝 RWF_HIPRI */
		return -EINVAL;
	return 0;	/* REQ_F_HAS_METADATA 分支:要求 FMODE_HAS_METADATA 且 O_DIRECT(省略) */
}
```

输入:已分配 `req->file` 的请求、要求的 `fmode_t`、`READ`/`WRITE`。`io_file_get_flags()`(`io_uring/io_uring.c:1418`)给 `REQ_F_ISREG`/`REQ_F_SUPPORT_NOWAIT`(fixed file 由 `io_file_get_fixed()` 从 slot 预存位恢复,跳过)。`f_iocb_flags` 是打开文件时从 `f_flags` 预算好的 `IOCB_*`(如 `O_DIRECT` → `IOCB_DIRECT`、`O_APPEND` → `IOCB_APPEND`),省去每次 issue 重新换算。`REQ_F_NOWAIT` 的两个来源:SQE 带 `RWF_NOWAIT`,或文件 `O_NONBLOCK` 但没有 `FMODE_NOWAIT`(注释:"still allow retry for it if it supports async"——有 `FMODE_NOWAIT` 的 `O_NONBLOCK` 文件可以重试)。IOPOLL 分支里还有两行省略的 HYBRID 处理:清 `REQ_F_IOPOLL_STATE`、记 `iopoll_start`(§3.6)。非 IOPOLL 环里 `IOCB_HIPRI` 只能来自 SQE 的 `RWF_HIPRI`,`-EINVAL`。返回值:`0` 或 `-EBADF`/`-EOPNOTSUPP`/`-EINVAL`/`kiocb_set_rw_flags()` 的错误。

### 4.6 `io_uring/rw.c:465(io_kiocb_update_pos)` —— `-1` 偏移与 `REQ_F_CUR_POS`

```c
static inline loff_t *io_kiocb_update_pos(struct io_kiocb *req)
{
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);

	if (rw->kiocb.ki_pos != -1)
		return &rw->kiocb.ki_pos;

	if (!(req->file->f_mode & FMODE_STREAM)) {
		req->flags |= REQ_F_CUR_POS;
		rw->kiocb.ki_pos = req->file->f_pos;
		return &rw->kiocb.ki_pos;
	}

	rw->kiocb.ki_pos = 0;
	return NULL;
}
```

返回值是传给 `rw_verify_area()`/`->read_iter()` 的 `ppos`:显式偏移时指向 `ki_pos`;`sqe->off == -1` 且非流式文件时复制 `f_pos`、置 `REQ_F_CUR_POS`(`kiocb_done()` 成功后回写);流式文件(pipe/socket)偏移无意义,返回 `NULL`、`ki_pos` 清 0——这也是 `IORING_FEAT_RW_CUR_POS`(`include/uapi/linux/io_uring.h:633`)向应用声明的能力:带 `-1` 偏移的读写会像 `read(2)` 一样推进文件位置,且在完成时才生效。`loop_rw_iter()` 用的是另一个 `io_kiocb_ppos()`(`io_uring/rw.c:662`),只看 `FMODE_STREAM`。

### 4.7 `io_uring/rw.c:897(__io_read)` —— 读主体

```c
static int __io_read(struct io_kiocb *req, struct io_br_sel *sel,
		     unsigned int issue_flags)
{
	bool force_nonblock = issue_flags & IO_URING_F_NONBLOCK;
	/* ... 变量声明省略;开头按 REQ_F_IMPORT_BUFFER / io_do_buffer_select()
	   调 io_rw_import_reg_vec() 或 io_import_rw_buffer() 导入缓冲区(省略) */
	ret = io_rw_init_file(req, FMODE_READ, READ);
	if (unlikely(ret))
		return ret;
	req->cqe.res = iov_iter_count(&io->iter);
	if (force_nonblock) {
		/* If the file doesn't support async, just async punt */
		if (unlikely(!io_file_supports_nowait(req, EPOLLIN)))
			return -EAGAIN;
		kiocb->ki_flags |= IOCB_NOWAIT;
	} else		/* 可阻塞上下文:清掉上次尝试留下的 IOCB_NOWAIT */
		kiocb->ki_flags &= ~IOCB_NOWAIT;
	ppos = io_kiocb_update_pos(req);
	ret = rw_verify_area(READ, req->file, ppos, req->cqe.res);
	if (unlikely(ret))
		return ret;
	ret = io_iter_do_read(rw, &io->iter);
	/* ... -EOPNOTSUPP→-EAGAIN、-EAGAIN 分流、-EIOCBQUEUED、短读循环(§3.2–3.3) */
	return ret;
}
```

`force_nonblock` 是内联路径的标志。`req->cqe.res` 先存请求长度——后面 `ret == req->cqe.res` 用来判断"读满",`need_complete_io()` 的短读判定也用它;真正的 CQE 结果在 `kiocb_done()` 里覆盖。`io_file_supports_nowait()`(`:37`):有 `REQ_F_SUPPORT_NOWAIT` 直接真;否则文件可 poll 时用 `vfs_poll(req->file, &pt)` 探测 `EPOLLIN` 是否就绪(`pt._key = mask` 让 `->poll` 只登记关心的事件);都不行返回假 → `-EAGAIN`,由上层武装 poll 或转 io-wq。`io_iter_do_read()`(`:814`)优先 `->read_iter()`,没有则 `loop_rw_iter()`(`:671`)逐段调 `->read()`(它拒绝 `IOCB_HIPRI`,`IOCB_NOWAIT` 且非 `O_NONBLOCK` 返回 `-EAGAIN`,bvec 指向内核 provided buffer 返回 `-EFAULT`)。`-EOPNOTSUPP` 在 `force_nonblock` 下视为 `-EAGAIN`(注释:有些文件系统对 `IOCB_NOWAIT` 返回了错误的错误码)。锁上下文:内联时持 `uring_lock`(但 `->read_iter` 自身不依赖它);io-wq 时不持任何 io_uring 锁。返回值:字节数、`IOU_ISSUE_SKIP_COMPLETE`、负错。

### 4.8 `io_uring/rw.c:778(io_rw_should_retry)` 与 `io_uring/rw.c:747(io_async_buf_func)` —— 页等待队列重试

```c
static bool io_rw_should_retry(struct io_kiocb *req)
{
	struct io_async_rw *io = req->async_data;
	struct wait_page_queue *wait = &io->wpq;
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	struct kiocb *kiocb = &rw->kiocb;

	/* Never retry for NOWAIT or a request with metadata */
	if (req->flags & (REQ_F_NOWAIT | REQ_F_HAS_METADATA))
		return false;
	/* Only for buffered IO */
	if (kiocb->ki_flags & (IOCB_DIRECT | IOCB_HIPRI))
		return false;
	/* just use poll if we can, and don't attempt if the fs doesn't
	 * support callback based unlocks */
	if (io_file_can_poll(req) ||
	    !(req->file->f_op->fop_flags & FOP_BUFFER_RASYNC))
		return false;

	wait->wait.func = io_async_buf_func;
	wait->wait.private = req;
	wait->wait.flags = 0;
	INIT_LIST_HEAD(&wait->wait.entry);
	kiocb->ki_flags |= IOCB_WAITQ;
	kiocb->ki_flags &= ~IOCB_NOWAIT;
	kiocb->ki_waitq = wait;
	return true;
}
```

```c
static int io_async_buf_func(struct wait_queue_entry *wait, unsigned mode,
			     int sync, void *arg)
{
	struct io_kiocb *req = wait->private;
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	struct wait_page_queue *wpq;
	struct wait_page_key *key = arg;

	wpq = container_of(wait, struct wait_page_queue, wait);
	if (!wake_page_match(wpq, key))
		return 0;
	rw->kiocb.ki_flags &= ~IOCB_WAITQ;
	list_del_init(&wait->entry);
	io_req_task_queue(req);
	return 1;
}
```

`io_rw_should_retry()` 决定短读后是否"留在 io_uring 里等"而不是交 io-wq:四个否定条件——NOWAIT/metadata 不等;只做缓冲 I/O;可 poll 的文件交给 poll(更精确);文件系统必须声明 `FOP_BUFFER_RASYNC`(本树 ext4/xfs 有,`fs/ext4/file.c:1050`、`fs/xfs/xfs_file.c:2181`),即承诺遵守 `IOCB_WAITQ` 协议。准备好的 `wait_page_queue`(`include/linux/pagemap.h:1144`:folio + `PG_locked` 位号 + 等待条目)挂到 `kiocb->ki_waitq`,`IOCB_NOWAIT` 清掉(否则 `filemap_get_pages()` 走 `-EAGAIN` 分支,`mm/filemap.c:2591`)。文件系统侧:`filemap_get_pages()` 发现 folio 锁住且 `IOCB_WAITQ` 置位时调 `__folio_lock_async()`(`mm/filemap.c:1733`)把条目挂到 folio 等待队列并返回 `-EIOCBQUEUED`;folio 解锁时 `wake_page_function()`(`mm/filemap.c:1138`)遍历队列调我们的 `io_async_buf_func()`。回调里只做匹配、摘链、`io_req_task_queue()`——把重试交回任务上下文(可能在任意 CPU/进程上下文,不能直接读文件)。返回 1 告知 `__wake_up_common` 已处理。重试若再失败(页仍未 uptodate),`io_rw_should_retry()` 仍为真会再挂一次;若 `filemap_read` 因为 `already_read` 把 `IOCB_NOWAIT` 加回去(`mm/filemap.c:2829`)而返回短读,循环 `ret > 0` 继续。

### 4.9 `io_uring/rw.c:1114(io_write)` —— 写主体

```c
int io_write(struct io_kiocb *req, unsigned int issue_flags)
{
	bool force_nonblock = issue_flags & IO_URING_F_NONBLOCK;
	/* ... 变量声明、REQ_F_IMPORT_BUFFER → io_rw_import_reg_vec()(省略) */
	ret = io_rw_init_file(req, FMODE_WRITE, WRITE);
	if (unlikely(ret))
		return ret;
	req->cqe.res = iov_iter_count(&io->iter);
	if (force_nonblock) {
		if (unlikely(!io_file_supports_nowait(req, EPOLLOUT)))
			goto ret_eagain;
		/* Check if we can support NOWAIT. */
		if (!(kiocb->ki_flags & IOCB_DIRECT) &&
		    !(req->file->f_op->fop_flags & FOP_BUFFER_WASYNC) &&
		    (req->flags & REQ_F_ISREG))
			goto ret_eagain;
		kiocb->ki_flags |= IOCB_NOWAIT;
	} else {
		kiocb->ki_flags &= ~IOCB_NOWAIT;
	}
	/* ... 后半段见下 ... */
```

```c
	/* io_write() 后半段 */
	ppos = io_kiocb_update_pos(req);
	ret = rw_verify_area(WRITE, req->file, ppos, req->cqe.res);
	if (unlikely(ret))
		return ret;
	if (unlikely(!io_kiocb_start_write(req, kiocb)))
		return -EAGAIN;
	kiocb->ki_flags |= IOCB_WRITE;
	if (likely(req->file->f_op->write_iter))
		ret2 = req->file->f_op->write_iter(kiocb, &io->iter);
	else if (req->file->f_op->write) /* 无 write_iter:loop_rw_iter();都无:-EINVAL */
		ret2 = loop_rw_iter(WRITE, rw, &io->iter);
	/* ... -EOPNOTSUPP→-EAGAIN;NOWAIT 直接 done;短写 → -EAGAIN;
	   否则 kiocb_done();force_nonblock 的 -EAGAIN → ret_eagain */
}
```

与读相比多了三道闸:缓冲写常规文件必须 `FOP_BUFFER_WASYNC`(xfs 有、ext4 没有,所以 ext4 缓冲写一律 io-wq);`io_kiocb_start_write()` 拿 freeze 写权限;`IOCB_WRITE` 位在调 `write_iter` 前置位,完成回调据此做 `kiocb_end_write()`。`rw_verify_area()`(`fs/read_write.c:455`)校验 `count`/`pos` 非负、`pos + count` 不溢出(除非 `FOP_UNSIGNED_OFFSET`)并做 LSM 的 `security_file_permission()`;`RLIMIT_FSIZE` 与 `O_APPEND` 的处理在文件系统 `write_iter` 调用的 `generic_write_checks()` 一族(`fs/read_write.c:1718`)里,io_uring 不重复做。`ret_eagain` 标签(`io_uring/rw.c:1201`)统一做 `iov_iter_restore()` + `io_meta_restore()` + 结束写计数后返回 `-EAGAIN`,让上层把整个请求转到能阻塞的上下文重新来过。返回值同 `__io_read()`。

### 4.10 `io_uring/rw.c:1095(io_kiocb_start_write)` —— 非阻塞下的 freeze 保护

```c
static bool io_kiocb_start_write(struct io_kiocb *req, struct kiocb *kiocb)
{
	struct inode *inode;
	bool ret;

	if (!(req->flags & REQ_F_ISREG))
		return true;
	if (!(kiocb->ki_flags & IOCB_NOWAIT)) {
		kiocb_start_write(kiocb);
		return true;
	}

	inode = file_inode(kiocb->ki_filp);
	ret = sb_start_write_trylock(inode->i_sb);
	if (ret)
		__sb_writers_release(inode->i_sb, SB_FREEZE_WRITE);
	return ret;
}
```

非常规文件(设备、pipe)不需要;可阻塞时直接 `kiocb_start_write()`(`sb_start_write()` + lockdep 骗局);`IOCB_NOWAIT` 时用 `sb_start_write_trylock()`(`include/linux/fs/super.h:133`)——文件系统正在冻结(`freeze_super()` 已拿走写权限)时立即失败,`io_write()` 返回 `-EAGAIN` 转 io-wq,worker 里阻塞等冻结结束。成功时同样 `__sb_writers_release()` 让 lockdep 不报"带锁返回用户态"。配对的释放:`io_req_end_write()`(`io_uring/rw.c:511`)只在 `REQ_F_ISREG` 时 `kiocb_end_write()`,被 `io_req_io_end()`(内联完成)、`io_complete_rw()`(异步完成)、`io_complete_rw_iopoll()`、短写转 io-wq 前和 `ret_eagain` 五处调用——每条路径恰好一次。

### 4.11 `io_uring/rw.c:633(kiocb_done)` —— 内联完成的收口

```c
static int kiocb_done(struct io_kiocb *req, ssize_t ret,
		      struct io_br_sel *sel, unsigned int issue_flags)
{
	struct io_rw *rw = io_kiocb_to_cmd(req, struct io_rw);
	unsigned final_ret = io_fixup_rw_res(req, ret);

	if (ret >= 0 && req->flags & REQ_F_CUR_POS)
		req->file->f_pos = rw->kiocb.ki_pos;
	if (ret >= 0 && !(req->flags & REQ_F_IOPOLL)) {
		u32 cflags = 0;

		__io_complete_rw_common(req, ret);
		/* Safe to call io_end from here as we're inline from the submission path. */
		io_req_io_end(req);
		if (sel)
			cflags = io_put_kbuf(req, ret, sel->buf_list);
		io_req_set_res(req, final_ret, cflags);
		io_req_rw_cleanup(req, issue_flags);
		return IOU_COMPLETE;
	} else {
		io_rw_done(req, ret);
	}
	return IOU_ISSUE_SKIP_COMPLETE;
}
```

`io_fixup_rw_res()` 先把 `bytes_done` 合进 `final_ret`。`ret >= 0` 且非 IOPOLL 是"现在就能完成"的情形:`__io_complete_rw_common()`(`io_uring/rw.c:541`)对 `res != cqe.res` 的结果要么标 `REISSUE`(异步 `-EAGAIN`/`-EOPNOTSUPP`)要么 `req_set_fail()` + 写 `cqe.res`(短读也算 fail,让 link 后继失败,但 CQE 仍是正的字节数);`io_req_io_end()` 结束写计数 + fsnotify;归还 provided buffer;`io_req_rw_cleanup()` 回收 `io_async_rw`(§4.13);返回 `IOU_COMPLETE` 交给 `io_issue_sqe()` 走 `io_req_complete_defer()`。其它情形(出错、或 IOPOLL 成功)交给 `io_rw_done()`(`io_uring/rw.c:615`):`-EIOCBQUEUED` 直接返回;负值过 `io_fixup_restart_res()`(`-ERESTARTSYS` 族 → `-EINTR`,`io_uring/io_uring.h:375`,已提交的 SQE 不能重启系统调用);再按 `REQ_F_IOPOLL` 调 `io_complete_rw_iopoll()` 或 `io_complete_rw()`,返回 `IOU_ISSUE_SKIP_COMPLETE`——对 IOPOLL 请求,`io_issue_sqe()` 看到这个返回值且 `REQ_F_IOPOLL` 就 `io_iopoll_req_issued()`。

### 4.12 `io_uring/rw.c:580(io_complete_rw)` 与 `io_uring/rw.c:567(io_req_rw_complete)` —— 异步完成经 task_work

```c
static void io_complete_rw(struct kiocb *kiocb, long res)
{
	struct io_rw *rw = container_of(kiocb, struct io_rw, kiocb);
	struct io_kiocb *req = cmd_to_io_kiocb(rw);

	/* ring owner may block in freeze_super() before task_work runs */
	if (kiocb->ki_flags & IOCB_WRITE)
		io_req_end_write(req);

	__io_complete_rw_common(req, res);
	req->cqe.res = io_fixup_rw_res(req, res);
	req->io_task_work.func = io_req_rw_complete;
	__io_req_task_work_add(req, IOU_F_TWQ_LAZY_WAKE);
}

void io_req_rw_complete(struct io_tw_req tw_req, io_tw_token_t tw)
{
	struct io_kiocb *req = tw_req.req;

	io_req_io_notify(req);
	if (req->flags & (REQ_F_BUFFER_SELECTED|REQ_F_BUFFER_RING))
		req->cqe.flags |= io_put_kbuf(req, max(req->cqe.res, 0), NULL);

	io_req_rw_cleanup(req, 0);
	io_req_task_complete(tw_req, tw);
}
```

`ki_complete` 回调运行在文件系统选定的完成上下文(中断、io-wq worker 或其它内核上下文),不能假设持有任何 io_uring 锁,所以只做三件事:立即解 freeze 写权限(注释里的原因)、登记结果、挂 task_work。`IOU_F_TWQ_LAZY_WAKE`(`include/linux/io_uring_types.h:23`)让 `cq_wait` 走懒唤醒协议(15 篇)。结果登记分两步:`__io_complete_rw_common()` 先拿 `res` 与 `req->cqe.res`(本次 issue 的请求长度)比较——相等即满额成功什么都不改,不等则要么标 `REISSUE` 要么 `req_set_fail()` 并写入 `res`;随后 `io_fixup_rw_res()` 再把 `bytes_done` 累加进 `cqe.res`,得到整个请求(可能分了几段)的最终字节数。task_work 回调 `io_req_rw_complete()` 回到提交者任务:`io_req_io_notify()` 做 fsnotify(`io_uring/rw.c:521`,读写各自的事件)、归还 buffer、清理、`io_req_task_complete()` → `io_req_complete_defer()`。`REQ_F_REISSUE` 的请求同样经过这里(不带 `REQ_F_FAIL`),由 `io_free_batch_list()` 决定重发。

### 4.13 `io_uring/rw.c:151(io_req_rw_cleanup)` 与 `io_uring/rw.c:133(io_rw_recycle)` —— `io_async_rw` 的回收

```c
static bool io_rw_recycle(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_async_rw *rw = req->async_data;

	if (unlikely(issue_flags & IO_URING_F_UNLOCKED))
		return false;

	io_alloc_cache_vec_kasan(&rw->vec);
	if (rw->vec.nr > IO_VEC_CACHE_SOFT_CAP)
		io_vec_free(&rw->vec);

	if (io_alloc_cache_put(&req->ctx->rw_cache, rw)) {
		io_req_async_data_clear(req, 0);
		return true;
	}
	return false;
}

static void io_req_rw_cleanup(struct io_kiocb *req, unsigned int issue_flags)
{
	/* 注释:io-wq 路径下 cleanup 可能与 ->write_iter 返回后的 iov_iter 访问并发(UAF),留到末尾 */
	if (!(req->flags & (REQ_F_REISSUE | REQ_F_REFCOUNT))) {
		req->flags &= ~REQ_F_NEED_CLEANUP;
		if (!io_rw_recycle(req, issue_flags)) {
			struct io_async_rw *rw = req->async_data;

			io_vec_free(&rw->vec);
		}
	}
}
```

快速回收只在不持 `REQ_F_REFCOUNT`(没有第二方引用)、不 `REISSUE`、非 `UNLOCKED`(`rw_cache` 受 `uring_lock` 保护)时进行;成功则清 `REQ_F_ASYNC_DATA`/`NEED_CLEANUP`,`io_clean_op()` 就不再 `kfree`。KASAN 下直接释放 `vec`(避免缓存里的 poisoning 误报);`vec` 容量超过 256 的不缓存(防止大对象长期占内存)。失败路径只 `io_vec_free()`,把对象留给 `io_readv_writev_cleanup()`(`:456`,冷表 `cleanup`,持 `uring_lock`)→ `io_rw_recycle()` 再试一次或由 `io_clean_op()` `kfree`。ring 销毁时 `io_rw_cache_free()`(`:1379`)释放缓存里残留的 `vec` 与对象。

### 4.14 `io_uring/rw.c:1313(io_do_iopoll)` —— 收割循环

```c
int io_do_iopoll(struct io_ring_ctx *ctx, bool force_nonspin)
{
	unsigned int poll_flags = 0;
	DEFINE_IO_COMP_BATCH(iob);
	struct io_kiocb *req, *tmp;
	int nr_events = 0;
	iob.poll_ctx = ctx;	/* 让驱动识别"完成者就是正在轮询的 ring" */
	/* Only spin for completions if we don't have multiple devices
	 * hanging off our complete list. */
	if (ctx->poll_multi_queue || force_nonspin)
		poll_flags |= BLK_POLL_ONESHOT;
	list_for_each_entry(req, &ctx->iopoll_list, iopoll_node) {
		int ret;
		if (READ_ONCE(req->iopoll_completed))
			break;
		if (ctx->flags & IORING_SETUP_HYBRID_IOPOLL)
			ret = io_uring_hybrid_poll(req, &iob, poll_flags);
		else
			ret = io_uring_classic_poll(req, &iob, poll_flags);
		if (unlikely(ret < 0))
			return ret;
		else if (ret)
			poll_flags |= BLK_POLL_ONESHOT;
		if (!rq_list_empty(&iob.req_list) ||	/* iopoll 可能已完成当前 req */
		    READ_ONCE(req->iopoll_completed))
			break;
	}
	if (!rq_list_empty(&iob.req_list))
		iob.complete(&iob);
	/* ... 第二段见下 ... */
```

```c
	list_for_each_entry_safe(req, tmp, &ctx->iopoll_list, iopoll_node) {
		/* order with io_complete_rw_iopoll(), e.g. ->result updates */
		if (!smp_load_acquire(&req->iopoll_completed))
			continue;
		list_del(&req->iopoll_node);
		wq_list_add_tail(&req->comp_list, &ctx->submit_state.compl_reqs);
		nr_events++;
		req->cqe.flags |= io_put_kbuf(req, max(req->cqe.res, 0), NULL);
		if (!io_is_uring_cmd(req))
			io_req_rw_cleanup(req, 0);
	}
	if (nr_events)
		__io_submit_flush_completions(ctx);
	return nr_events;
}
```

上下文:持 `ctx->uring_lock`(`io_iopoll_check()`/sq 线程/`io_iopoll_try_reap_events()`)。第一段按提交顺序轮询:队首已完成就先去收割(保证完成顺序与提交顺序一致,link 依赖这一点);`io_uring_classic_poll()`(`:1240`)对 `uring_cmd` 调 `->uring_cmd_iopoll()`,否则 `file->f_op->iopoll(&rw->kiocb, iob, poll_flags)` → `iocb_bio_iopoll()` 从 `kiocb->private` 取 bio → `bio_poll()` → `blk_mq_poll()`。`->iopoll()` 返回本次找到的完成数;一旦 >0 就加 `BLK_POLL_ONESHOT`,后续请求只查一次不再自旋(既然已有完成,先收割要紧)。`iob.req_list` 非空说明 `blk_mq_poll` 顺带收割了其它 bio(同队列的请求),用 `iob.complete()` 批量 `bio_endio`,这可能让链表上后续请求的 `iopoll_completed` 置位。第二段用 `list_for_each_entry_safe` 摘下所有已完成的请求——包括那些**不在第一段轮询范围内**的(第一段因队首已完成或 `iob` 批量完成而提前 `break`,其后的请求只被 `iob.complete()` 顺带完成)——挂到 `compl_reqs` 尾部,`__io_submit_flush_completions()` 批量填 CQE 并处理 link。`io_put_kbuf()` 的 `len` 取 `max(res, 0)` 避免负结果传给 buffer 归还。返回:收割数或负错。

### 4.15 `io_uring/rw.c:1257(io_hybrid_iopoll_delay)` —— 先睡再轮询

```c
static u64 io_hybrid_iopoll_delay(struct io_ring_ctx *ctx, struct io_kiocb *req)
{
	struct hrtimer_sleeper timer;
	enum hrtimer_mode mode;
	ktime_t kt;
	u64 sleep_time;

	if (req->flags & REQ_F_IOPOLL_STATE)	/* 本请求已睡过一次 */
		return 0;
	if (ctx->hybrid_poll_time == LLONG_MAX)	/* 尚未采样 */
		return 0;
	/* Using half the running time to do schedule */
	sleep_time = ctx->hybrid_poll_time / 2;
	kt = ktime_set(0, sleep_time);
	req->flags |= REQ_F_IOPOLL_STATE;

	mode = HRTIMER_MODE_REL;
	hrtimer_setup_sleeper_on_stack(&timer, CLOCK_MONOTONIC, mode);
	hrtimer_set_expires(&timer.timer, kt);
	set_current_state(TASK_INTERRUPTIBLE);
	hrtimer_sleeper_start_expires(&timer, mode);

	if (timer.task)	/* 定时器未到期(到期回调会清空 task)才睡 */
		io_schedule();
	hrtimer_cancel(&timer.timer);
	__set_current_state(TASK_RUNNING);
	destroy_hrtimer_on_stack(&timer.timer);
	return sleep_time;
}
```

`hrtimer_sleeper` 是"到期自动唤醒当前任务"的定时器:到期回调把 `timer.task` 清空并 wake;若 `io_schedule()` 前 `timer.task` 已空说明定时器已到期,不必再睡(睡下去后被信号打断也无妨,`hrtimer_cancel()` 随后清掉定时器)。调用者 `io_iopoll_check()` 本就以持 `uring_lock` 自旋为设计(02 篇 §3.6),HYBRID 只是把其中的一段自旋换成定时睡眠。返回请求的睡眠时长供 `io_uring_hybrid_poll()`(`io_uring/rw.c:1291`)从 `runtime` 中扣除;`io_uring_hybrid_poll()` 随后调 `io_uring_classic_poll()`,若 `runtime < ctx->hybrid_poll_time` 则更新。ring 创建时 `hybrid_poll_time == LLONG_MAX`(`io_uring/io_uring.c:253`),所以第一批请求纯轮询,有了样本之后才开始睡眠。

### 4.16 `io_uring/splice.c:59(io_splice_get_file)` —— 源文件的两种解析

```c
static struct file *io_splice_get_file(struct io_kiocb *req,
				       unsigned int issue_flags)
{
	struct io_splice *sp = io_kiocb_to_cmd(req, struct io_splice);
	struct io_ring_ctx *ctx = req->ctx;
	struct io_rsrc_node *node;
	struct file *file = NULL;

	if (!(sp->flags & SPLICE_F_FD_IN_FIXED))
		return io_file_get_normal(req, sp->splice_fd_in);

	io_ring_submit_lock(ctx, issue_flags);
	node = io_rsrc_node_lookup(&ctx->file_table.data, sp->splice_fd_in);
	if (node) {
		node->refs++;
		sp->rsrc_node = node;
		file = io_slot_file(node);
		req->flags |= REQ_F_NEED_CLEANUP;
	}
	io_ring_submit_unlock(ctx, issue_flags);
	return file;
}
```

SPLICE/TEE 有两个文件:目标 `file_out` 就是 `req->file`(SQE 的 `fd`,由 `io_assign_file()` 解析,支持 `IOSQE_FIXED_FILE`),源文件 `splice_fd_in` 由本函数解析。普通 fd 走 `io_file_get_normal()`(会处理 fd 指向 io_uring ring 本身的情况,07 篇),用完 `fput()`;`SPLICE_F_FD_IN_FIXED` 走 fixed file 表,`io_ring_submit_lock()` 按 `issue_flags` 决定是否取 `uring_lock`,`node->refs++` 后交给 `io_splice_cleanup()`(`:51`)→ `io_put_rsrc_node()` 释放。返回 `NULL` 时 `io_splice()`/`io_tee()` 以 `-EBADF` 完成。

## 5. 配置与开关

| 项 | 位置 | 作用 |
| --- | --- | --- |
| `CONFIG_IO_URING` | `init/Kconfig:1965`(`default y`,`select IO_WQ`) | 整个 io_uring;`io_uring/Makefile` 把 `rw.o`、`splice.o`、`sync.o`、`advise.o` 都挂在它下面 |
| `CONFIG_BLOCK` | `io_uring/rw.c:482`(`io_rw_should_reissue` 整体 `#ifdef CONFIG_BLOCK`) | 无块层时 `-EAGAIN`/`-EOPNOTSUPP` 的异步完成不会被 REISSUE,直接失败;`blk-mq.h`、`io_comp_batch`、`bio_poll()` 也依赖它 |
| `CONFIG_ADVISE_SYSCALLS` | `init/Kconfig:1998`;`io_uring/advise.c:33`、`:53` | `IORING_OP_MADVISE` 的 prep/issue 用 `#if defined(CONFIG_ADVISE_SYSCALLS) && defined(CONFIG_MMU)` 包裹,否则 `-EOPNOTSUPP`;`FADVISE` 不受影响(`mm/fadvise.c` 始终编译) |
| `CONFIG_MMU` | 同上 | 无 MMU 没有 madvise |
| `CONFIG_KASAN` | `io_uring/rsrc.h:150(io_alloc_cache_vec_kasan)` | 让 `io_rw_recycle()` 不缓存 `vec`,直接释放 |
| `CONFIG_COMPAT` | `io_import_vec()`/`io_prep_reg_iovec()` 的 `io_is_compat()` | compat 进程的 iovec 布局不同(`iovec_from_user()` 处理) |

运行期开关(setup 标志,01 篇):`IORING_SETUP_IOPOLL`(读写必须 `O_DIRECT` + `->iopoll`,完成靠 `io_iopoll_check()`;`READ_MULTISHOT` 等无 `iopoll` 位的 opcode 被拒)、`IORING_SETUP_HYBRID_IOPOLL`(必须伴随 `IOPOLL`,启用 `io_uring_hybrid_poll()`)、`IORING_SETUP_SQPOLL`(sq 线程自己驱动 `io_do_iopoll()`)。SQE 级:`IOSQE_BUFFER_SELECT`(读 op)、`IOSQE_FIXED_FILE`、`IOSQE_ASYNC`、`sqe->ioprio`(`IOPRIO_CLASS_*`,需 `ioprio_check_cap()`)、`sqe->rw_flags`(`RWF_NOWAIT`/`HIPRI`/`DSYNC`/`SYNC`/`APPEND`/`NOAPPEND`/`ATOMIC`/`DONTCACHE`/`NOSIGNAL`)、`sqe->attr_type_mask`/`attr_ptr`、`sqe->write_stream`、`sqe->splice_flags`/`splice_fd_in`/`splice_off_in`、`sqe->fsync_flags`、`sqe->sync_range_flags`、`sqe->fadvise_advice`。文件级:`O_DIRECT`、`O_NONBLOCK`、`FMODE_NOWAIT`、`FMODE_HAS_METADATA`、`FOP_BUFFER_RASYNC`/`FOP_BUFFER_WASYNC`、`f_op->iopoll`。

tracepoint(`include/trace/events/io_uring.h`,需 `CONFIG_TRACEPOINTS`):

| tracepoint | 定义 / 调用点 | 参数与用途 |
| --- | --- | --- |
| `io_uring_short_write` | `include/trace/events/io_uring.h:620(io_uring_short_write)`;调用点 `io_uring/rw.c:1183` | `ctx, fpos(短写位置), wanted, got`——唯一一个 rw.c 自己埋的点,抓"常规文件/块设备内联短写转 io-wq" |
| `io_uring_poll_arm` | `include/trace/events/io_uring.h:408(io_uring_poll_arm)`;调用点 `io_uring/poll.c:735` | `ctx, req, user_data, opcode, mask, events`——`-EAGAIN` 走 armed poll 时触发 |
| `io_uring_queue_async_work` | `include/trace/events/io_uring.h:140(io_uring_queue_async_work)`;`io_queue_iowq()` | 请求被交给 io-wq(含 `-EAGAIN` 转 io-wq、`FORCE_ASYNC` 的 splice/sync/advise) |
| `io_uring_submit_req` | `include/trace/events/io_uring.h:364(io_uring_submit_req)`;调用点 `io_uring/io_uring.c:1985` | 每个 SQE 提交时的 opcode/flags |
| `io_uring_complete` | `include/trace/events/io_uring.h:321(io_uring_complete)`;调用点 `io_uring/io_uring.h:339` | 每个 CQE 的 `user_data/res/cflags` |
| `io_uring_req_failed` | `include/trace/events/io_uring.h:490(io_uring_req_failed)`;调用点 `io_uring/io_uring.c:1938` | prep 阶段失败(如 `IOPOLL` 环提交了不支持轮询的 opcode) |

## 6. 与其他模块的交互

- **上游**:SQE 由 `io_submit_sqes()` → `io_init_req()` 读入,`io_queue_sqe()`(`io_uring/io_uring.c:1742`)以 `IO_URING_F_NONBLOCK | IO_URING_F_COMPLETE_DEFER` 调 `->issue()`;返回 `-EAGAIN` 时 `io_queue_async()` 在 armed poll([13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md))与 io-wq([05-io-uring-io-wq.md](./05-io-uring-io-wq.md))之间分流;带 `REQ_F_FORCE_ASYNC` 的 splice/sync/advise 请求直接 `io_queue_iowq()`,worker 里 `io_wq_submit_work()`(`io_uring/io_uring.c:1575`)阻塞执行后 `io_req_complete_post()`。操作码表与属性位见 [04-io-uring-opdef.md](./04-io-uring-opdef.md);请求生命周期、link/drain 见 [03-io-uring-request.md](./03-io-uring-request.md)。
- **下游 VFS**:`->read_iter()`/`->write_iter()` 与 `read(2)`/`write(2)`、`aio_read()` 共用一套实现——`filemap_read()`/`generic_perform_write()` 的缓冲 I/O、`iomap`/`direct_IO` 的直通路径、`rw_verify_area()`、`fsnotify`,见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md);`kiocb`/`f_mode`/`f_pos` 见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md);inode 类型判定见 [../vfs/15-vfs-inode.md](../vfs/15-vfs-inode.md)。页等待队列(`__folio_lock_async()`、`IOCB_WAITQ`)与页缓存/回写见 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md);fixed buffer 的 `io_import_fixed()` 建 bvec 需要的 pinned pages 见 [../memory/48-mm-gup.md](../memory/48-mm-gup.md)、地址空间见 [../memory/14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)。
- **块层**:IOPOLL 链路 `->iopoll` → `iocb_bio_iopoll()` → `bio_poll()`(`block/blk-core.c:982`)→ `blk_mq_poll()`,见 [../block/02-block-bio.md](../block/02-block-bio.md)、[../block/03-block-blk-mq.md](../block/03-block-blk-mq.md);`BLK_POLL_ONESHOT` 与 `io_comp_batch` 批量完成也在这两层;`CONFIG_BLOCK` 决定 `REQ_F_REISSUE` 是否存在。PI 元数据见 [../block/08-block-integrity.md](../block/08-block-integrity.md)。
- **splice/pipe**:`do_splice()`/`do_tee()` 的内部见 [../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md);io_uring 侧的 pipe 创建等操作归 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md)。
- **与传统 AIO 对比**:[../fs/04-fs-aio.md](../fs/04-fs-aio.md) 的 `io_submit()` 同样构造 `kiocb` 交给 `->read_iter()`,但主要用于 `O_DIRECT`(缓冲 I/O 在其中几乎同步完成),完成只能靠 `io_getevents()` 收割完成环,且没有"内联非阻塞尝试 + poll/io-wq 回退"的分层;io_uring 的 `ki_complete` 复用了同一回调约定(`-EIOCBQUEUED` + 异步回调),所以文件系统无需区分两者。
- **缓冲区管理**:fixed buffer 注册与 `io_import_fixed()` 见 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md);provided buffer 选中/归还/回收(`io_buffer_select()`、`io_put_kbuf()`、`io_kbuf_recycle()`)见 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md)。
- **完成与 task_work**:`io_req_complete_defer()`/`__io_submit_flush_completions()` 与 `IOU_F_TWQ_LAZY_WAKE` 懒唤醒见 [15-io-uring-task-work.md](./15-io-uring-task-work.md);CQE 填充、溢出、`io_iopoll_check()` 等待循环见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md);SQPOLL 线程收割 IOPOLL 见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md)。`uring_cmd` 的 IOPOLL 分支与本篇共用 `io_do_iopoll()`/`REQ_F_IOPOLL`,见 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md)。
- **advise/sync 内核接口**:`do_madvise()`/`vfs_fadvise()`/`vfs_fsync_range()`/`sync_file_range()`/`vfs_fallocate()` 即各自系统调用的内核实现,`REQ_F_FORCE_ASYNC` 只是换了执行上下文。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers/files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写/splice/fsync/advise(本篇) |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close/文件系统元数据操作/uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll/epoll/timeout/eventfd/clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel/waitid/futex/msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- 本树 `Documentation/` 下没有 io_uring 核心的专门文档;与本篇相关的只有 `Documentation/filesystems/splice.rst`(splice/pipe API,`kernel-doc` 汇编)、`Documentation/filesystems/locking.rst`(`fop_flags`/`kiocb` 相关锁约定)、`Documentation/core-api/pin_user_pages.rst`(fixed buffer 的页固定)、`Documentation/block/ublk.rst`(基于 `io_uring` 的块设备驱动,用户态 I/O 的一个消费者)与 `Documentation/networking/iou-zcrx.rst`(12 篇)。
- `include/uapi/linux/io_uring.h`:`struct io_uring_sqe` 各字段的 union 语义、`IORING_SETUP_IOPOLL`/`HYBRID_IOPOLL`、`IORING_RW_ATTR_FLAG_PI`、`IORING_FEAT_RW_CUR_POS` 的注释。
- `include/linux/fs.h` 中 `struct kiocb`、`IOCB_*`、`kiocb_set_rw_flags()`、`kiocb_start_write()`/`kiocb_end_write()`、`FOP_BUFFER_RASYNC`/`FOP_BUFFER_WASYNC` 的注释。
- `block/blk-core.c` 中 `bio_poll()`/`iocb_bio_iopoll()` 的注释(bio 缓存与 RCU 的交互)。
- 外部手册页:`io_uring_enter(2)`、`io_uring_setup(2)`(liburing 项目),与本文对照时以本树源码为准。
- 对比阅读:[../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)(`kiocb`/`iov_iter`/`generic_file_read_iter`/O_DIRECT)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)(传统 AIO)、[../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md)(splice/tee)、[../block/03-block-blk-mq.md](../block/03-block-blk-mq.md)(轮询完成)、[../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md)(页等待队列)。
