# 11 FUSE:用户态文件系统

> **对应源码**:`fs/fuse/dev.c`、`fs/fuse/req.c`、`fs/fuse/inode.c`、`fs/fuse/file.c`、`fs/fuse/dir.c`、`fs/fuse/fuse_i.h`、`fs/fuse/fuse_dev_i.h`、`fs/fuse/virtio_fs.c`
> **内核版本**:v7.3.9

## 1. 概述

FUSE(Filesystem in Userspace)让普通用户态进程实现文件系统:内核侧 `fs/fuse/` 把 VFS 请求(lookup/read/write/rename…)序列化为 FUSE 协议消息,写入 `/dev/fuse` 的队列;用户态守护进程读取请求、处理后把应答写回,内核再唤醒原始调用者。所有请求-应答都围绕 `struct fuse_conn`(连接)、`struct fuse_iqueue`(输入队列)、`struct fuse_pqueue`(每个 /dev/fuse 的私有队列)展开。FUSE 还支持写回缓存(writeback cache)、直接 I/O、splice 零拷贝、中断请求、forget 批量、服务端通知(notify)以及 virtiofs(基于 virtio 的 FUSE 传输)。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct fuse_conn` | `fs/fuse/fuse_i.h:417` | 连接:协议版本、特性位、`iq`(输入队列)、`bdi`、`dax`、`max_pages`、`writeback_cache` |
| `struct fuse_mount` | `fs/fuse/fuse_i.h:774` | 挂载点与连接的绑定(包含 `fc`、`sb`) |
| `struct fuse_req` | `fs/fuse/fuse_dev_i.h:68` | 一个在途请求:`args`、`in.h`/`out.h`、`flags`(`FR_PENDING`/`FR_SENT`/`FR_FINISHED`…)、`list` |
| `struct fuse_iqueue` | `fs/fuse/fuse_dev_i.h:157` | 输入队列:`pending`、`interrupts`、`forget` 链表与 `waitq`、`connected` |
| `struct fuse_args` | `fs/fuse/fuse_i.h:328` | 请求参数(操作码、in/out 缓冲、页面列表) |
| `struct fuse_file` | `fs/fuse/fuse_i.h:269` | file 私有:`fm`、`fh`(用户态 handle)、`num_handlers` 等 |

## 3. 核心流程

### 3.1 挂载与初始化

```text
mount(2) → fuse_get_tree()            fs/fuse/inode.c:1853
  └─ get_tree_nodev(fc, ...) → fuse_fill_super_common()  fs/fuse/inode.c:1724
       ├─ 建立 fuse_conn/fuse_mount
       └─ fuse_send_init()            fs/fuse/inode.c:1506
            └─ FUSE_INIT 请求协商协议版本、页大小、写回缓存等
```

子卷/子挂载走 `fuse_get_tree_submount()`(`fs/fuse/inode.c:1676`)。

### 3.2 请求-应答主链路

```text
VFS 操作 → fuse_simple_request(fm, &args)   (inline, fs/fuse/fuse_i.h:1010)
  └─ __fuse_simple_request()         fs/fuse/req.c:51
       └─ fuse_fill_creds() + fuse_chan_send()
            └─ 请求入 fiq->pending,唤醒 /dev/fuse 读进程
用户态 read(/dev/fuse)
  └─ fuse_dev_do_read()              fs/fuse/dev.c:1553
       ├─ 从 fiq->pending 取 fuse_req
       ├─ 构造 fuse_in_header + 参数
       └─ copy_to_iter() 到用户缓冲(或 splice 管道页)
用户态 write(/dev/fuse)
  └─ fuse_dev_do_write()             fs/fuse/dev.c:1897
       └─ 解析 fuse_out_header → fuse_request_end()  fs/fuse/dev.c:644
            └─ 填充 req->out.h.error / 数据,唤醒等待的调用者
```

- `fuse_get_req()`(`fs/fuse/dev.c:118`)/`fuse_put_request()`(`fs/fuse/dev.c:160`)管理请求对象缓存。
- `fuse_dev_alloc()`(`fs/fuse/dev.c:454`)为每个打开的 `/dev/fuse` 建立 `fuse_pqueue`,支持多队列。
- 中断:`fuse_dev_queue_interrupt()`(`fs/fuse/dev.c:254`);forget:`fuse_dev_queue_forget()`(`fs/fuse/dev.c:240`)。

### 3.3 文件读写

- 缓冲读:`fuse_file_read_iter()`(`fs/fuse/file.c:1854`)→ 页缓存未命中时发 FUSE_READ。
- 缓冲写:`fuse_file_write_iter()`(`fs/fuse/file.c:1875`)→ `fuse_perform_write()`(`fs/fuse/file.c:1364`)在写回缓存模式下写页缓存,回写时 `fuse_writepages()`(`fs/fuse/file.c:2323`)发 FUSE_WRITE。
- 直接 I/O:`fuse_direct_IO()`(`fs/fuse/file.c:1799`)。
- 同步:`fuse_flush()`(`fs/fuse/file.c:467`)、`fuse_fsync()`(`fs/fuse/file.c:540`)。
- 预读:`fuse_readahead()`(`fs/fuse/file.c:1113`)。

### 3.4 splice 与 virtiofs

`/dev/fuse` 支持 `fuse_dev_splice_read()`(`fs/fuse/dev.c:1734`)/`fuse_dev_splice_write()`(`fs/fuse/dev.c:2022`),让请求/应答通过管道页传输,避免大缓冲拷贝。virtiofs(`fs/fuse/virtio_fs.c`)用 virtio 队列替代 `/dev/fuse`,协议层仍是 FUSE。

## 4. 关键代码走读

### 4.1 `fs/fuse/req.c:51(__fuse_simple_request)`

```c
ssize_t __fuse_simple_request(struct mnt_idmap *idmap, struct fuse_mount *fm,
			      struct fuse_args *args)
{
	struct fuse_conn *fc = fm->fc;
	int err = fuse_fill_creds(fm, args, idmap);

	if (err)
		return err;

	return fuse_chan_send(fc->chan, args);
}
```

要点:`fuse_fill_creds()` 把当前任务的 uid/gid/pid 填入请求头(用户态据此做权限判断);`fuse_chan_send()` 负责分配 `fuse_req`、入队、等待应答。前台请求会睡眠等待,后台请求用 `fuse_simple_background()`。

### 4.2 `fs/fuse/dev.c:1553(fuse_dev_do_read)` 取请求

```c
 restart:
	for (;;) {
		spin_lock(&fiq->lock);
		if (!fiq->connected || request_pending(fiq))
			break;
		spin_unlock(&fiq->lock);

		if (file->f_flags & O_NONBLOCK)
			return -EAGAIN;
		err = wait_event_interruptible_exclusive(fiq->waitq,
				!fiq->connected || request_pending(fiq));
		if (err)
			return err;
	}

	if (!fiq->connected) {
		err = fch->abort_with_err ? -ECONNABORTED : -ENODEV;
		goto err_unlock;
	}

	if (!list_empty(&fiq->interrupts))
		return fuse_read_interrupt(fiq, cs);

	if (forget_pending(fiq)) {
		if (list_empty(&fiq->pending) || fiq->forget_batch-- > 0)
			return fuse_read_forget(fch, fiq, cs, nbytes);
		/* ... */
	}
```

要点:中断请求优先于普通请求,forget 批量处理;连接断开返回 `-ENODEV`/`-ECONNABORTED`;`O_NONBLOCK` 时无请求返回 `-EAGAIN`。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_FUSE_FS` | 编译 FUSE |
| `CONFIG_CUSE` | 字符设备用户态实现 |
| `CONFIG_VIRTIO_FS` | virtiofs 传输 |
| `CONFIG_FUSE_DAX` | FUSE 的 DAX 支持 |

挂载选项通过 `fuse.args` 传入,如 `fd=`、`rootmode=`、`user_id=`、`group_id=`、`allow_other`、`writeback_cache`、`splice_*` 等。

## 6. 与其他模块的交互

- **anon_inodes**:`/dev/fuse` 的打开与事件通知。
- **splice/pipe**:请求与应答可通过管道页零拷贝传输,见 [02-fs-pipe-splice.md](./02-fs-pipe-splice.md)。
- **eventpoll**:FUSE 请求等待可被 epoll 监视。
- **VFS**:`fuse_file_operations`、`fuse_dir_operations` 实现标准 VFS 接口,见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md)。

## 7. 参考资料

- `Documentation/filesystems/fuse/`
- `include/uapi/linux/fuse.h`(协议结构体)
- `fs/fuse/virtio_fs.c` 头部注释
