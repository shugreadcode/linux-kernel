# 04 传统 AIO:io_submit 族

> **对应源码**:`fs/aio.c`、`include/linux/fs.h`(struct kiocb)、`include/uapi/linux/aio_abi.h`
> **内核版本**:v7.3.9

## 1. 概述

传统 AIO(Asynchronous I/O)是 `io_setup(2)`/`io_submit(2)`/`io_getevents(2)` 这组系统调用,允许应用提交一批 I/O 请求后在稍后收割完成事件。它主要用于 O_DIRECT 场景(数据库、某些存储引擎),因为缓冲 I/O 在内核中几乎是同步完成的。内核为每个 `aio_context_t` 维护一个 `struct kioctx`,其中包含环形事件环(`ring`)、需要清理的请求链表和 `rq` 工作队列。现代异步 I/O 推荐 io_uring(位于 `io_uring/` 目录,不在本文范围);传统 AIO 仍被保留并用于兼容旧应用。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct kioctx` | `fs/aio.c:95` | AIO 上下文:`ring`(用户/内核共享完成环)、`active_reqs`、`rq`(延迟提交的工作)、`cq_wait`、`max_reqs` |
| `struct aio_kiocb` | `fs/aio.c:197` | 内核侧请求:嵌入 `struct kiocb rw`、`struct file *ki_filp`、完成回调 `ki_complete`、取消链表 |
| `struct kiocb` | `include/linux/fs.h:379` | 通用 I/O 控制块:`ki_filp`、`ki_pos`、`ki_complete`、`ki_flags`(`IOCB_DIRECT`/`IOCB_SYNC` 等) |
| `struct iocb` | `include/uapi/linux/aio_abi.h` | 用户态提交的请求描述(`aio_buf`、`aio_nbytes`、`aio_offset`、`aio_lio_opcode`) |
| `struct io_event` | `include/uapi/linux/aio_abi.h` | 完成事件(`res`、`res2`、`obj`) |

## 3. 核心流程

### 3.1 上下文与提交

```text
io_setup(2)          fs/aio.c:1446
  └─ ioctx_alloc()   fs/aio.c:797
       ├─ 分配 struct kioctx、事件环、slab
       └─ 把 ctx id 写回用户态
io_submit(2)         fs/aio.c:2151
  └─ 循环 io_submit_one()   fs/aio.c:2092
       ├─ get_user iocb,按 lio_opcode 分发
       ├─ IOCB_CMD_PREAD  → aio_read()   fs/aio.c:1645
       ├─ IOCB_CMD_PWRITE → aio_write()  fs/aio.c:1672
       └─ IOCB_CMD_POLL   → aio_poll()   fs/aio.c:1963
            ├─ aio_prep_rw()  fs/aio.c:1574  设置 kiocb 字段
            └─ 调用 file->f_op->read_iter/write_iter(IOCB_DIRECT)
```

对不支持异步的文件(或缓冲写),`aio_read/write` 会同步执行并在完成后走 `aio_complete()`;真正的异步由块层/驱动在 bio 完成时回调 `kiocb->ki_complete`。

### 3.2 完成与收割

- `aio_complete()`(`fs/aio.c:1185`):把 `io_event` 写入 `kioctx->ring`,唤醒等待 `cq_wait` 的 `io_get_events`;若是同步 kiocb(`is_sync_kiocb()`)则直接 complete。
- `read_events()`(`fs/aio.c:1376`):先从 ring 取事件;不足 `min_nr` 时在 `cq_wait` 上带超时等待。
- `io_getevents(2)`(`fs/aio.c:2320`)/`io_pgetevents(2)`(`fs/aio.c:2345`)→ `read_events()`。
- `io_cancel(2)`(`fs/aio.c:2245`)、`io_destroy(2)`(`fs/aio.c:1515`,等待/取消全部请求后释放 ctx)。

### 3.3 aio_poll

`aio_poll()`(`fs/aio.c:1963`)把 poll 请求挂到目标文件的等待队列,事件到达时通过 `aio_poll_complete()` 完成,弥补了传统 AIO 只能做读写 I/O 的不足。

## 4. 关键代码走读

### 4.1 `fs/aio.c:2092(io_submit_one)` 逻辑要点

```text
io_submit_one()
  ├─ get_user(user_iocb) / copy iocb
  ├─ 检查 opcode 与文件权限
  ├─ 分配 aio_kiocb,设置 kiocb.ki_complete = aio_complete_rw
  ├─ 提交:
  │    ├─ rw:  call_read_iter/call_write_iter  (可能同步返回)
  │    └─ poll: vfs_poll + 挂等待队列
  └─ 若已同步完成,直接把事件写入 ring
```

要点:内核不维护"队列深度"意义上的调度,异步性完全取决于底层 `->read_iter/->write_iter` 是否立即返回 `-EIOCBQUEUED`;块层 O_DIRECT 请求提交后返回 `-EIOCBQUEUED`,完成时由 `ki_complete` 回调。

### 4.2 `fs/aio.c:1185(aio_complete)` 逻辑要点

```text
aio_complete(iocb)
  ├─ 计算 res/res2
  ├─ 若是同步 kiocb:complete(&iocb->ki_event),返回
  ├─ 取 ctx = iocb->ki_ctx
  ├─ spin_lock_irq(&ctx->ctx_lock)
  ├─ 把 io_event 写入 ctx->ring(ctx->tail++)
  ├─ 若有等待者 wake_up(&ctx->cq_wait)
  └─ percpu_ref_put(&ctx->refs),释放 aio_kiocb
```

要点:完成环是用户态可见的(`io_setup` 映射),`io_get_events` 可以无系统调用读取;`ctx->ctx_lock` 保护 ring 的生产者/消费者游标。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_AIO` | 编译 `fs/aio.c`(`__initcall aio_setup`,初始化 slab 与 sysctl) |

`/proc/sys/fs/aio-max-nr` 限制系统级最大请求数,`aio-nr` 显示当前值。

## 6. 与其他模块的交互

- **块层**:O_DIRECT 请求经 `submit_bio()` 异步完成,见 `block/`。
- **eventpoll**:aio_poll 使用等待队列,见 [03-fs-eventpoll.md](./03-fs-eventpoll.md)。
- **VFS 读写**:`kiocb`/`iov_iter` 与 `read_iter/write_iter` 的关系,见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **io_uring**:更现代的异步框架,源码在 `io_uring/`。

## 7. 参考资料

- `Documentation/userspace-api/aio.rst`
- `fs/aio.c` 头部对 ring 布局与 `kioctx` 的注释
