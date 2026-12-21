# 02 管道与 splice 零拷贝

> **对应源码**:`fs/pipe.c`、`fs/splice.c`、`include/linux/pipe_fs_i.h`
> **内核版本**:v7.3.9

## 1. 概述

管道(`pipe(2)`)与命名管道(FIFO)是内核提供的字节流 IPC:内核为每个管道维护一个环形 `pipe_buffer` 数组,每个 buffer 指向一个页帧,读端按需拷贝,写端尽量合并到最后一页。`splice(2)`/`vmsplice(2)`/`tee(2)` 则把管道当作"页帧容器",在文件、管道、socket 之间搬运 `pipe_buffer` 引用而不是数据,从而实现零拷贝。`fs/pipe.c` 同时承担匿名管道、FIFO、watch_queue(内核通知管道)三种角色。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct pipe_inode_info` | `include/linux/pipe_fs_i.h:102` | 管道核心:`head`/`tail` 环形游标、`bufs[]`、`max_usage`、`readers`/`writers`、`rd_wait`/`wr_wait`、`mutex`、watch_queue 状态 |
| `struct pipe_buffer` | `include/linux/pipe_fs_i.h:29` | 单个缓冲:`page`、`offset`、`len`、`ops`、`flags`(`PIPE_BUF_FLAG_CAN_MERGE`/`WHOLE`/`GIFT`…) |
| `struct pipe_buf_operations` | `include/linux/pipe_fs_i.h:140` | buffer 生命周期回调:`confirm`、`release`、`try_steal`、`get` |

## 3. 核心流程

### 3.1 创建

```text
pipe(2)/pipe2(2)          fs/pipe.c:1137 / :1142
  └─ create_pipe_files()  fs/pipe.c:1009
       ├─ alloc_pipe_info()   fs/pipe.c:877   分配 bufs 数组(默认 16 页)
       └─ 创建 read/write 两个 file,绑定 pipefifo_fops
FIFO open                  fs/pipe.c:1204(fifo_open)
  └─ 按 O_RDONLY/O_WRONLY 计数 readers/writers,必要时阻塞等待对端
```

`account_pipe_buffers()`(`fs/pipe.c:852`)与 `too_many_pipe_buffers_soft()`(`fs/pipe.c:858`)对单用户总缓冲页做软限制,防止 fork 炸弹耗尽内存。

### 3.2 读写

- `anon_pipe_read()`(`fs/pipe.c:344`):持 `pipe->mutex`,从 `tail` 取 buffer;`pipe_buf_confirm()` 允许 lazy 分配;`copy_page_to_iter()` 拷贝到用户缓冲;部分读更新 `offset/len`;`PIPE_BUF_FLAG_WHOLE` 要求整段读。
- `anon_pipe_write()`(`fs/pipe.c:507`):先尝试合并到最后一页(`PIPE_BUF_FLAG_CAN_MERGE` 且页内还有空间),否则分配新页;管道满时在 `wr_wait` 上睡眠,读端用 `wake_next_writer` 唤醒。
- FIFO 的读写在上述函数外再包一层 `fifo_pipe_read()`/`fifo_pipe_write()`(`fs/pipe.c:483`/`:679`),处理 open/close 计数。
- 无读者时写入返回 `-EPIPE` 并投递 `SIGPIPE`(除非 `IOCB_NOSIGNAL`)。

### 3.3 splice 体系

```text
splice(2)                fs/splice.c:1619
  └─ do_splice()         fs/splice.c:1303
       ├─ 管道 → 管道:  splice_pipe_to_pipe()
       ├─ 管道 → 文件:  do_splice_from()     fs/splice.c:934
       │    └─ splice_from_pipe()  fs/splice.c:628 → out->f_op->splice_write
       ├─ 文件 → 管道:  splice_file_to_pipe() fs/splice.c:1283
       │    └─ splice_to_pipe()     fs/splice.c:197 / add_to_pipe() :245
       └─ 文件 → 文件:  splice_direct_to_actor() fs/splice.c:1028
vmsplice(2)              fs/splice.c:1581 → vmsplice_to_pipe() :1537
tee(2)                   fs/splice.c:1999 → do_tee() :1969
```

`splice_direct_to_actor()` 是 `sendfile(2)` 的核心:在输入文件与输出文件之间用内部管道做中转,循环 `splice_file_to_pipe()` → `splice_from_pipe()`,避免用户态缓冲。

### 3.4 watch_queue

`pipe_ioctl()`(`fs/pipe.c:694`)处理 `F_SETPIPE_SZ`、`F_GETPIPE_SZ` 等;`O_NOTIFICATION_PIPE` 打开的管道由 `CONFIG_WATCH_QUEUE` 启用,内核通知(如 key、mount 事件)写入管道。`anon_pipe_read()` 中有 `pipe->note_loss` 处理:丢失通知时插入 `WATCH_META_LOSS_NOTIFICATION` 记录。

## 4. 关键代码走读

### 4.1 `fs/pipe.c:507(anon_pipe_write)` 合并小写

```c
	head = pipe->head;
	was_empty = pipe_empty(head, pipe->tail);
	chars = total_len & (PAGE_SIZE-1);
	if (chars && !was_empty) {
		struct pipe_buffer *buf = pipe_buf(pipe, head - 1);
		int offset = buf->offset + buf->len;

		if ((buf->flags & PIPE_BUF_FLAG_CAN_MERGE) &&
		    offset + chars <= PAGE_SIZE) {
			ret = pipe_buf_confirm(pipe, buf);
			if (ret)
				goto out;

			ret = copy_page_from_iter(buf->page, offset, chars, from);
			if (unlikely(ret < chars)) {
				ret = -EFAULT;
				goto out;
			}

			buf->len += ret;
			if (!iov_iter_count(from))
				goto out;
		}
	}
```

要点:仅当最后一个 buffer 仍可合并且目标范围落在同一页时才追加;否则进入主循环分配新页。该优化让大量小写不会立即消耗新页,同时保持大写的页对齐。

### 4.2 `fs/splice.c:1303(do_splice)`

```c
	ipipe = get_pipe_info(in, true);
	opipe = get_pipe_info(out, true);

	if (ipipe && opipe) {
		/* ... */
		ret = splice_pipe_to_pipe(ipipe, opipe, len, flags);
	} else if (ipipe) {
		/* 管道 → 文件 */
		if (off_out) {
			if (!(out->f_mode & FMODE_PWRITE))
				return -EINVAL;
			offset = *off_out;
		} else {
			offset = out->f_pos;
		}
		/* ... */
		file_start_write(out);
		ret = do_splice_from(ipipe, out, &offset, len, flags);
		file_end_write(out);
	}
```

要点:`do_splice()` 按输入/输出是否为管道分四路;写文件前必须 `file_start_write()` 冻结保护;`off_in/off_out` 仅在支持 pread/pwrite 的文件上允许。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_WATCH_QUEUE` | 管道可作为内核通知队列(`O_NOTIFICATION_PIPE`) |
| `CONFIG_EPOLL` | 管道 poll 支持(见 [03-fs-eventpoll.md](./03-fs-eventpoll.md)) |

`/proc/sys/fs/pipe-max-size`(默认 1MB)与 `pipe-user-pages-soft` 限制单管道大小与单用户总页数。

## 6. 与其他模块的交互

- **内存管理**:buffer 页来自 `alloc_page()`,零拷贝依赖页引用计数,见 [../memory/11-mm-page-table.md](../memory/11-mm-page-table.md)。
- **eventpoll**:管道的 poll 回调挂在 `rd_wait`/`wr_wait`,epoll 据此感知可读可写。
- **VFS 读写**:`splice_from_pipe()` 最终调用文件的 `splice_write`(通常是 `iter_file_splice_write`),见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **FUSE**:`fuse_dev_splice_read/write()` 也走管道接口,见 [11-fs-fuse.md](./11-fs-fuse.md)。

## 7. 参考资料

- `Documentation/filesystems/`、`Documentation/userspace-api/` 中 pipe/splice 相关章节
- `include/linux/pipe_fs_i.h` 中对 `PIPE_BUF_FLAG_*` 的注释
