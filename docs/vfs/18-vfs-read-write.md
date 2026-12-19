# 18 VFS 文件读写:read/write 系统调用到页缓存与直接 I/O

> **对应源码**:`fs/read_write.c`、`mm/filemap.c`、`mm/readahead.c`、`mm/page-writeback.c`、`include/linux/fs.h`、`include/linux/uio.h`、`lib/iov_iter.c`、`fs/libfs.c`、`fs/ext4/file.c`、`fs/ext4/inode.c`、`fs/ext4/readpage.c`
> **内核版本**:v7.3.9

## 1. 概述

一次 `read(fd, buf, n)` 从用户态到磁盘要穿过五层:

| 层 | 职责 | 主要代码 |
| ---- | ---- | -------- |
| 系统调用层 | `fd → struct file`、`f_pos` 的取出与写回、`RLIMIT`/权限/参数校验、进程 I/O 统计 | `fs/read_write.c` |
| VFS 通用层 | 把请求组装成 `struct kiocb` + `struct iov_iter`,分派到 `f_op->read_iter()`/`write_iter()` | `fs/read_write.c`、`include/linux/fs.h` |
| 页缓存层 | 在 `address_space` 中查找/创建/等待 folio,与用户缓冲区互拷,触发 readahead | `mm/filemap.c`、`mm/readahead.c` |
| 文件系统层 | `write_begin`/`write_end` 把文件偏移映射到磁盘块并准备 folio;`writepages` 回写脏页;`read_folio`/`readahead` 读盘 | `fs/ext4/*`、`fs/iomap/*` |
| 块层 | bio 组装与提交、I/O 完成 | `block/` |

两个接口把层与层隔开:

- **`struct file_operations`**:`->read_iter()`/`->write_iter()` 是 VFS 与文件/驱动之间的契约。常规文件系统通常直接填 `generic_file_read_iter`/`generic_file_write_iter`,驱动(如 tty、socket、pipe)自己实现。
- **`struct address_space_operations`**:`->read_folio()`、`->readahead()`、`->write_begin()`、`->write_end()`、`->writepages()`、`->dirty_folio()`、`->direct_IO()` 是页缓存与文件系统之间的契约。

两条数据通路:

- **缓冲 I/O(buffered)**:读命中页缓存直接拷贝;未命中则 readahead/读盘填充页缓存。写先拷进页缓存 folio 标脏,由回写线程稍后落盘。
- **直接 I/O(O_DIRECT)**:绕过页缓存,`->direct_IO()` 或文件系统自己的 iomap 路径直接在用户缓冲区与块设备之间传输。

## 2. 关键数据结构

### 2.1 `struct kiocb`:一次 I/O 请求

`include/linux/fs.h:379`:

```c
struct kiocb {
	struct file		*ki_filp;       /* 目标文件 */
	loff_t			ki_pos;         /* 起始偏移;完成后由 ->read_iter/write_iter 更新 */
	void (*ki_complete)(struct kiocb *iocb, long ret);  /* 非NULL 表示异步(aio/io_uring) */
	void			*private;       /* 文件系统私有 */
	int			ki_flags;       /* IOCB_* */
	u16			ki_ioprio;      /* I/O 优先级 */
	u8			ki_write_stream;
	struct wait_page_queue	*ki_waitq;      /* 仅 IOCB_WAITQ:异步缓冲读的页等待队列 */
};
```

- 同步路径用 `init_sync_kiocb()`(`include/linux/fs.h:2187`)在栈上构造:`ki_flags = file->f_iocb_flags`(打开时由 `iocb_flags()` 从 `O_APPEND|O_DIRECT|O_DSYNC|__O_SYNC` 预算好),`ki_complete == NULL` 即 `is_sync_kiocb()`。
- 异步路径(`io_uring`、legacy aio)设置 `ki_complete`;文件系统若返回 `-EIOCBQUEUED` 表示"完成时会回调",同步路径对此 `BUG_ON`。

`IOCB_*` 标志(`include/linux/fs.h:339`–`359`):

| 标志 | 来源 | 含义 |
| ---- | ---- | ---- |
| `IOCB_HIPRI` | `RWF_HIPRI` | 高优先级,允许轮询设备完成 |
| `IOCB_DSYNC` / `IOCB_SYNC` | `O_DSYNC` / `__O_SYNC`,`RWF_DSYNC`/`RWF_SYNC` | 写完成后按 `fdatasync`/`fsync` 语义同步(`iocb_is_dsync()`,`include/linux/fs.h:2677`) |
| `IOCB_NOWAIT` | `RWF_NOWAIT` | 任何可能阻塞的操作返回 `-EAGAIN` |
| `IOCB_APPEND` / `IOCB_ATOMIC` | `O_APPEND` / `RWF_APPEND`、`RWF_ATOMIC` | 追加写(位置取 `i_size`)/ 原子写 |
| `IOCB_DONTCACHE` | `RWF_DONTCACHE` | 不缓存(fscache/nvdim),读写后尽快回收 |
| `IOCB_NOSIGNAL` | `RWF_NOSIGNAL` | 不因信号中断而重启 |
| `IOCB_EVENTFD` | 内部 | aio 完成 eventfd |
| `IOCB_DIRECT` | `O_DIRECT` | 走直接 I/O |
| `IOCB_WRITE` | 内部 | 这是写请求 |
| `IOCB_WAITQ` | 内部 | 异步缓冲读:`ki_waitq` 有效,`filemap_get_pages()` 可异步等待页 |
| `IOCB_NOIO` | 内部 | 不发起新 I/O(io_uring 的"只尝试"模式),拿不到数据返回 `-EAGAIN` 或短读 |
| `IOCB_ALLOC_CACHE` / `IOCB_AIO_RW` / `IOCB_HAS_METADATA` | 内部 | io_uring 优化标记 |

`preadv2(2)`/`pwritev2(2)` 的 `RWF_*` 由 `kiocb_set_rw_flags()`(`include/linux/fs.h:3452`)翻译:非法位 → `-EOPNOTSUPP`;`RWF_NOWAIT` 需 `FMODE_NOWAIT`;`RWF_APPEND` 与 `RWF_NOAPPEND` 互斥。

### 2.2 `struct iov_iter`:缓冲区抽象

`include/linux/uio.h:43`。读写接口不再直接传 `char __user *`,而是一个可迭代的"段集合":

| 字段/类型 | 说明 |
| --------- | ---- |
| `iter_type` | `ITER_UBUF`(单个用户缓冲区)、`ITER_IOVEC`(`struct iovec` 数组)、`ITER_KVEC`(内核缓冲区)、`ITER_BVEC`(bio_vec)、`ITER_FOLIOQ`、`ITER_XARRAY`、`ITER_DISCARD` |
| `data_source` | `ITER_SOURCE`(数据从这里读出,用于 write)/`ITER_DEST`(数据写到这里,用于 read) |
| `iov_offset`、`count` | 当前段内偏移、剩余字节数 |

常用操作:`iov_iter_ubuf()`(包装单个用户指针)、`iov_iter_kvec()`、`import_iovec()`(`lib/iov_iter.c:1440`,把用户 `iovec[]` 拷进内核,多于 `UIO_FASTIOV` 段时堆分配)、`iov_iter_truncate()`/`iov_iter_revert()`/`iov_iter_advance()`、`copy_folio_to_iter()`/`copy_folio_from_iter_atomic()`、`fault_in_iov_iter_readable()`。单次系统调用最多传输 `MAX_RW_COUNT`(`include/linux/fs.h:2449`,`INT_MAX & PAGE_MASK`,约 2 GiB)。

### 2.3 `struct address_space_operations`

`include/linux/fs.h:401`,页缓存与文件系统之间的契约:

| 方法 | 职责 |
| ---- | ---- |
| `read_folio(file, folio)` | 同步读入一个 folio;必须自己解锁 folio(通常在 I/O 完成时) |
| `readahead(rac)` | 批量预读;应提交 I/O 后立即返回,不等待 |
| `writepages(mapping, wbc)` | 回写脏页(由 flusher 或 `fsync` 触发) |
| `dirty_folio(mapping, folio)` | folio 被标脏时通知(默认 `__folio_mark_dirty()`;带 buffer 的文件系统先设 buffer dirty) |
| `write_begin(iocb, mapping, pos, len, foliop, fsdata)` | 准备好一个**已加锁**的 folio 供写入(可能分配磁盘块、写 journal) |
| `write_end(iocb, mapping, pos, len, copied, folio, fsdata)` | 写入完成:处理短写、更新 `i_size`、解锁并标脏 folio |
| `direct_IO(iocb, iter)` | 直接 I/O(ext4 等文件系统已改用 iomap 路径,`ext4_aops` 不再提供此回调;`do_dentry_open()` 据此位决定 `FMODE_CAN_ODIRECT`,文件系统也可在 `->open()` 中自行置位) |
| `bmap()`、`invalidate_folio()`、`release_folio()`、`free_folio()`、`migrate_folio()`、`launder_folio()`、`is_partially_uptodate()`、`is_dirty_writeback()`、`error_remove_folio()`、`swap_activate()`/`swap_deactivate()` | 其余页缓存维护回调 |

### 2.4 `struct address_space` 与 `struct file_ra_state`

- `address_space`(`include/linux/fs.h:471`):`host`(所属 inode)、`i_pages`(xarray,页缓存本体)、`nrpages`、`flags`(`AS_*`)、`wb_err`、`gfp_mask`、`invalidate_lock`(页缓存与磁盘块映射一致性的守卫,`filemap_invalidate_lock_shared()` 在读路径使用)、`i_mmap`/`i_mmap_rwsem`(mmap)、`writeback_index`、`a_ops`。详见 [15-vfs-inode.md](./15-vfs-inode.md) 与 [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)。
- `file_ra_state`(`include/linux/fs.h:1210`):`start`/`size`/`async_size` 描述当前 readahead 窗口,`ra_pages` 为最大窗口(bdi `read_ahead_kb`),`prev_pos` 记录上次读结束位置,`mmap_miss` 用于 mmap 缺页的 readahead 判定。它内嵌在 `struct file` 的 `f_ra` 中(见 [17-vfs-file.md](./17-vfs-file.md))。

## 3. 核心流程

### 3.1 `read(2)` 的完整调用链

```text
SYSCALL read(fd, buf, count)                          fs/read_write.c:725
  └─ ksys_read(fd, buf, count)                        fs/read_write.c:707
       ├─ CLASS(fd_pos, f)(fd)                        # fdget_pos:取 file,必要时持 f_pos_lock
       ├─ pos = f->f_pos(FMODE_STREAM 则 ppos = NULL)
       └─ vfs_read(file, buf, count, &pos)            fs/read_write.c:556
            ├─ FMODE_READ? 否 -EBADF;FMODE_CAN_READ? 否 -EINVAL
            ├─ access_ok(buf, count)                  # 仅范围检查,不缺页
            ├─ rw_verify_area(READ, file, pos, count) fs/read_write.c:455
            ├─ count = min(count, MAX_RW_COUNT)
            ├─ f_op->read ? : new_sync_read()         fs/read_write.c:485
            │     └─ init_sync_kiocb;iov_iter_ubuf(ITER_DEST)
            │        f_op->read_iter(&kiocb, &iter)
            │        *ppos = kiocb.ki_pos
            ├─ fsnotify_access(file);add_rchar()
            └─ 返回后 ksys_read 把 pos 写回 f->f_pos
```

`rw_verify_area()`:`count < 0` → `-EINVAL`;`pos < 0`(非 `FOP_UNSIGNED_OFFSET`)→ `-EINVAL`;`pos + count` 溢出 → `-EINVAL`/`-EOVERFLOW`;然后 `security_file_permission()`(LSM)与 `fsnotify_file_area_perm()`(fanotify 权限事件)。

### 3.2 `generic_file_read_iter()`:缓冲读主循环

`mm/filemap.c:2986`。`IOCB_DIRECT` 时先走直接读(见 3.8),未完成的部分落到缓冲读。缓冲读由 `filemap_read()`(`mm/filemap.c:2798`)完成:

```mermaid
flowchart TD
    A[filemap_read iocb, iter] --> B{ki_pos >= i_size?}
    B -- 是 --> Z[返回 already_read 或 0]
    B -- 否 --> C[filemap_get_pages:取一批 folio]
    C -- 出错 --> E[返回错误或已读字节]
    C --> D["再次读 i_size(页已 uptodate 后才可信)"]
    D --> F[对每个 folio:计算页内偏移与字节数<br/>copy_folio_to_iter 拷到用户缓冲区]
    F --> G["ki_pos += copied;last_pos = ki_pos"]
    G -- copied < bytes --> H[error = -EFAULT]
    G -- 还有数据且未到 EOF --> B
    H --> Z
    Z --> Y["file_accessed:更新 atime;ra->prev_pos = last_pos"]
```

- **`i_size` 检查两次**:循环入口先用 `i_size_read()` 截断,取到页后再读一次,因为只有页 uptodate 之后 `i_size` 才能保证与页内容一致(并发的 truncate/extend)。
- **为什么用 `folio_batch`**:一次取多个 folio 减少对 `i_pages` xarray 的竞争(源码注释:"Once you start copying data, we don't want to be touching any cachelines that might be contended")。
- `file_accessed()`(`include/linux/fs.h:2278`)→ `touch_atime()`(见 15 篇 3.9);`ra->prev_pos` 供下次 readahead 判断顺序性。
- 返回值语义:已经拷贝了部分数据就返回字节数(错误留给下一次调用),否则返回错误码。

### 3.3 `filemap_get_pages()`:找到或造出 folio

`mm/filemap.c:2697`:

```text
filemap_get_pages(iocb, count, fbatch, need_uptodate)
  ├─ last_index = round_up(ki_pos + count, min_folio_nrbytes) >> PAGE_SHIFT
  ├─ filemap_get_read_batch(mapping, index, last_index-1, fbatch)     mm/filemap.c:2480
  │     RCU + xarray 遍历:folio_try_get → xas_reload 复查 → batch_add;
  │     遇到非 uptodate / 带 readahead 标志 / value/sibling 条目即停
  ├─ batch 为空:
  │     IOCB_NOIO → -EAGAIN(不发新 I/O)
  │     IOCB_NOWAIT → memalloc_noio_save 后 page_cache_sync_ra(&ractl, req_count)
  │     再取一次 batch;仍为空 → filemap_create_folio()              mm/filemap.c:2630
  │         filemap_invalidate_lock_shared → filemap_alloc_folio(min_order)
  │         → filemap_add_folio(-EEXIST → AOP_TRUNCATED_PAGE 重试)
  │         → filemap_read_folio(a_ops->read_folio) 同步读入
  ├─ 末尾 folio 带 readahead 标志 → filemap_readahead()               mm/filemap.c:2683
  │     page_cache_async_ra(&ractl, folio, last_index):顺序流则扩窗
  └─ 末尾 folio 非 uptodate:
        batch 中多于 1 个 → -EAGAIN(简化处理)
        filemap_update_page()                                          mm/filemap.c:2574
          filemap_invalidate_lock_shared(nowait 则 trylock)
          folio_trylock 失败:IOCB_NOWAIT|IOCB_NOIO → -EAGAIN;
                            无 IOCB_WAITQ → folio_put_wait_locked(TASK_KILLABLE) 后 AOP_TRUNCATED_PAGE 重试;
                            否则 __folio_lock_async(ki_waitq) 异步等待
          !folio->mapping → AOP_TRUNCATED_PAGE(被 truncate)
          is_partially_uptodate 可接受 → 直接用
          IOCB_NOIO|NOWAIT|WAITQ → -EAGAIN
          filemap_read_folio(a_ops->read_folio)                         mm/filemap.c:2521
            filler(file, folio) 提交 I/O;folio_wait_locked_killable 等 folio 解锁
            仍非 uptodate → -EIO,并缩小 ra 窗口
```

要点:

- **folio 锁就是 I/O 完成通知**:`->read_folio()` 返回时 folio 仍锁着,块层完成时 `folio_unlock()`;等待者用 `folio_wait_locked_killable()`。这就是"读一个不在缓存中的页会睡眠"的物理位置。
- **`invalidate_lock`** 保证读路径不会在 truncate/hole punch 删掉页缓存之后又把旧数据读回来(`filemap_create_folio()` 与 `filemap_update_page()` 都在共享锁下做映射与读)。
- `IOCB_NOIO`/`IOCB_NOWAIT`/`IOCB_WAITQ` 三种"非阻塞程度":NOIO 完全不发 I/O;NOWAIT 不睡眠(用 `memalloc_noio_save` 保证 readahead 不递归回收);WAITQ 是 io_uring 的"把页等待队列交给我"模式。

### 3.4 Readahead

`mm/readahead.c`。窗口由 `file_ra_state` 描述:

```text
                ra->start          ra->async_size        ra->start + ra->size
                   │◀───────────────┴─────────────▶│
  ─────────────────┼───────────────────────────────┼──────────────▶ 文件偏移
                   └────── 同步部分(必须读到)──────┴─ 异步部分(可提前放弃)
```

- `page_cache_sync_ra(ractl, req_count)`(`mm/readahead.c:577`):缓存完全未命中时调用。`ra_pages == 0` 或 cgroup 拥塞 → 只读请求的 1 页;`FMODE_RANDOM` → `force_page_cache_ra()` 不维护窗口;文件开头/超大请求/顺序未命中(`index - prev_index <= 1`)→ 初始窗口 `get_init_ra_size()`;否则用 `page_cache_prev_miss()` 统计缓存中已有的连续历史页推断流长度。
- `page_cache_async_ra(ractl, folio, req_count)`(`mm/readahead.c:653`):命中一个带 `PG_readahead` 标记的 folio 时调用——这个标记打在上一轮窗口的 `start + size - async_size` 位置,顺序访问到它说明流水线要提前续上:窗口前进 `ra->start += ra->size`,尺寸按 `get_next_ra_size()` 指数增长到 `max_pages`,对齐阶数也逐次增加(`ra->order += 2`,为大 folio 做准备)。
- 两者最终调用 `page_cache_ra_order()`(`mm/readahead.c:481`)分配 folio 并 `filemap_add_folio()`,再由 `read_pages()`(`mm/readahead.c:160`)调用 `a_ops->readahead()`(无则逐页 `->read_folio()`);文件系统通过 `mpage_read_folio()`/iomap 把 folio 映射成 bio 提交。未提交的 folio 会被删除(避免留下非 uptodate 页)。
- `ra_pages` 上限来自 bdi 的 `read_ahead_kb`(`/sys/class/block/<dev>/queue/read_ahead_kb`);`posix_fadvise(POSIX_FADV_SEQUENTIAL)` 让 `ra_pages` 翻倍,`POSIX_FADV_RANDOM` 置 `FMODE_RANDOM`。

### 3.5 `write(2)` 的完整调用链

```text
SYSCALL write(fd, buf, count)                         fs/read_write.c:749
  └─ ksys_write(fd, buf, count)                       fs/read_write.c:730
       └─ vfs_write(file, buf, count, &pos)           fs/read_write.c:669
            ├─ FMODE_WRITE / FMODE_CAN_WRITE 检查;access_ok;rw_verify_area(WRITE)
            ├─ file_start_write(file)                 # include/linux/fs.h:2754:常规文件 → sb_start_write,防止冻结期间写入
            ├─ f_op->write ? : new_sync_write()       fs/read_write.c:587
            │     └─ f_op->write_iter(&kiocb, &iter)  # 下面以 generic_file_write_iter 为例
            ├─ fsnotify_modify(file);add_wchar()
            └─ file_end_write(file)

generic_file_write_iter(iocb, from)                   mm/filemap.c:4533
  ├─ inode_lock(inode)                                # i_rwsem 独占:串行化写、truncate、O_APPEND 位置
  ├─ generic_write_checks(iocb, from)                 fs/read_write.c:1771
  ├─ __generic_file_write_iter(iocb, from)            mm/filemap.c:4486
  │     ├─ file_remove_privs(file)                    # 清 suid/sgid、security.capability
  │     ├─ file_update_time(file)                     # mtime/ctime(见 15 篇 3.9)
  │     ├─ IOCB_DIRECT → generic_file_direct_write(),剩余部分 direct_write_fallback()
  │     └─ 否则 generic_perform_write(iocb, from)     mm/filemap.c:4361
  ├─ inode_unlock(inode)
  └─ generic_write_sync(iocb, ret)                    include/linux/fs.h:2688:O_SYNC/O_DSYNC → vfs_fsync_range
```

`generic_write_checks()`(`fs/read_write.c:1771`)→ `generic_write_checks_count()`(`1741`):`IS_SWAPFILE` → `-ETXTBSY`;`IOCB_APPEND` 时 `ki_pos = i_size`;`IOCB_NOWAIT` 必须搭配 `IOCB_DIRECT` 或文件具备 `FOP_BUFFER_WASYNC`(否则 `-EINVAL`);`generic_write_check_limits()`(`1714`):超过 `RLIMIT_FSIZE` 发 `SIGXFSZ` 并返回 `-EFBIG`,否则截短;`s_maxbytes`/`MAX_NON_LFS`(无 `O_LARGEFILE`)同样截短;`IOCB_ATOMIC` 不允许被截短。

`file_start_write()` 对非普通文件(设备、管道、socket)直接返回,只有常规文件进入 `sb_start_write()` 冻结保护。

### 3.6 `generic_perform_write()`:缓冲写主循环

```mermaid
flowchart TD
    A[generic_perform_write iocb, i] --> B{还有数据?}
    B -- 否 --> R["返回 written;ki_pos += written"]
    B -- 是 --> C["bytes = min(chunk - offset, 剩余)"]
    C --> D[balance_dirty_pages_ratelimited mapping<br/>:脏页过多时睡眠限流]
    D --> E{fatal_signal_pending?}
    E -- 是 --> R
    E -- 否 --> F[a_ops->write_begin pos, bytes → folio 已加锁, fsdata]
    F -- 失败 --> R
    F --> G[copy_folio_from_iter_atomic folio, offset, bytes, i<br/>:原子拷贝,不在持有文件系统锁时缺页]
    G --> H[a_ops->write_end pos, bytes, copied, folio, fsdata<br/>:更新 i_size、解锁、标脏]
    H -- status != copied --> I[iov_iter_revert 回退未写的部分]
    I -- status < 0 --> R
    I -- status == 0 短拷贝 --> J["chunk /= 2 缩小重试;fault_in 预先缺页;再失败 -EFAULT"]
    J --> B
    H -- 正常 --> K["pos += status;written += status"] --> B
```

- **为什么用 `copy_folio_from_iter_atomic()`**:此时可能持有文件系统的 journal/锁,若用户缓冲区缺页触发 `filemap_fault()` 又要取同一文件系统锁,会死锁;原子拷贝遇到不可缺页的页直接短拷贝,之后在放开锁的状态下 `fault_in_iov_iter_readable()` 预热再重试。
- **`i_size` 由谁更新**:`write_end()`(例如 `generic_write_end()`)在 `pos + copied > i_size` 时 `i_size_write()` 并 `mark_inode_dirty()`;若文件系统先扩展了 `i_size` 但拷贝失败,循环开头的 `fault_in_iov_iter_readable()` 会检查"可读性",避免留下未初始化的洞。
- **`balance_dirty_pages_ratelimited()`**(`mm/page-writeback.c:2102`):按 `vm.dirty_ratio`/`dirty_background_ratio` 全局与 per-bdi 脏页阈值,让写入者在脏页过多时主动回写或睡眠——这是缓冲写"看起来比磁盘快"却不会无限占用内存的原因。

### 3.7 从脏 folio 到磁盘

```text
write_end → folio_mark_dirty(folio)                   mm/page-writeback.c:2774
  └─ a_ops->dirty_folio(mapping, folio)               # ext4_dirty_folio → block_dirty_folio:先标脏 buffer_head
        └─ __folio_mark_dirty(folio, mapping)         mm/page-writeback.c:2665
              ├─ xa_lock_irqsave(&mapping->i_pages);folio_test_set_dirty()
              ├─ xas_set_mark(PAGECACHE_TAG_DIRTY)(MEMCG 下 accounting)
              └─ __mark_inode_dirty(inode, I_DIRTY_PAGES)   fs/fs-writeback.c:2716
                    → inode 进入 wb->b_dirty;唤醒 flusher
flusher → writeback_sb_inodes → writeback_single_inode → __writeback_single_inode
  └─ do_writepages(mapping, wbc) → a_ops->writepages(mapping, wbc)   # ext4_writepages:mpage_map_and_submit_extent
        → bio 提交 → I/O 完成 → folio 锁释放、清除 PG_writeback、test_clear_dirty
```

这条链路的前半段(脏化、`b_dirty` 队列、`__writeback_single_inode()`)已在 [15-vfs-inode.md](./15-vfs-inode.md) 3.8 分析;`fsync()` 则通过 `file_write_and_wait_range()`(`mm/filemap.c:776`):`__filemap_fdatawrite_range(WB_SYNC_ALL)` + `__filemap_fdatawait_range()` 等待 `PAGECACHE_TAG_WRITEBACK` 清空,再用 `f_wb_err`/`errseq` 报告自 open 以来发生的写错误。

### 3.8 直接 I/O

**读**(`generic_file_read_iter()` 的 `IOCB_DIRECT` 分支):

1. `kiocb_write_and_wait(iocb, count)`(`mm/filemap.c:2913`):把该范围内脏页写回并等待,保证 DIO 不会读到旧缓存;`IOCB_NOWAIT` 时若范围内有需要回写的页 → `-EAGAIN`。
2. `file_accessed()`;调用 `a_ops->direct_IO(iocb, iter)`;成功则 `ki_pos += retval`,`iov_iter_revert()` 回退未被消费的部分。
3. 若是短读(如 btrfs 压缩区)且未到 EOF,剩余部分落入缓冲读 `filemap_read()`;DAX 文件不走缓冲回退。

**写**(`generic_file_direct_write()`,`mm/filemap.c:4305`):

1. `kiocb_invalidate_pages(iocb, len)`(`2954`)→ `filemap_invalidate_pages()`(`2929`):先 `filemap_write_and_wait_range()` 再 `invalidate_inode_pages2_range()` 清掉该范围页缓存;若有忙页(`-EBUSY`)返回 0 让调用者退回缓冲写。**写前失效**保证 DIO 之后读不会看到陈旧页。
2. `a_ops->direct_IO(iocb, from)`。
3. `kiocb_invalidate_post_direct_write()`(`4294`):再次失效,清掉 DIO 期间被普通读预读进来的页。
4. 若 `pos > i_size` 则 `i_size_write()` + `mark_inode_dirty()`。
5. 短写时 `__generic_file_write_iter()` 用 `direct_write_fallback()`(`fs/libfs.c:2047`)把剩余部分交给 `generic_perform_write()`。

**ext4 的做法**:`ext4_file_operations` 没有把 DIO 交给 `a_ops->direct_IO`(`ext4_aops` 中也没有该方法),而是 `ext4_file_read_iter()`(`fs/ext4/file.c:134`)在 `IOCB_DIRECT` 时调 `ext4_dio_read_iter()`(`69`):`inode_lock_shared()` 后 `ext4_should_use_dio()` 判断(对齐、范围是否适合),否则清掉 `IOCB_DIRECT` 回到 `generic_file_read_iter()`;真正读用 `iomap_dio_read_simple()`/`iomap_dio_rw()`(`fs/iomap/direct-io.c`)。写侧 `ext4_dio_write_iter()`(`577`)同理,并在需要时 `inode_dio_wait()` 等待进行中的 DIO(`i_dio_count`)。

### 3.9 向量 I/O、定位 I/O 与内核内部 I/O

| 系统调用/接口 | 路径 | 说明 |
| ------------- | ---- | ---- |
| `readv`/`writev` | `do_readv()`/`do_writev()`(`fs/read_write.c:1071`/`1094`)→ `vfs_readv()`/`vfs_writev()`(`993`/`1031`):`import_iovec()` 构造 `iov_iter` → `f_op->read_iter ? do_iter_readv_writev() : do_loop_readv_writev()` | 前者(`815`)一次 `kiocb` 交给 `->read_iter`,可用 `kiocb_set_rw_flags()` 传 `RWF_*`;后者(`838`)对只有旧式 `->read()/->write()` 的驱动逐段循环 |
| `pread64`/`pwrite64` | `ksys_pread64()`/`ksys_pwrite64()`(`755`/`785`):要求 `FMODE_PREAD`/`FMODE_PWRITE`,否则 `-ESPIPE`;不修改 `f_pos` | 定位 I/O |
| `preadv`/`preadv2`/`pwritev`/`pwritev2` | `do_preadv()`/`do_pwritev()`(`1123`/`1144`):`CLASS(fd, f)`(不需要 `f_pos` 锁) | `v2` 版本多一个 `rwf_t flags` |
| `sendfile`/`splice` | `filemap_splice_read()`(`mm/filemap.c:3087`)把 folio 直接装入管道 | 见 `fs/splice.c` |
| `copy_file_range` | `vfs_copy_file_range()`(`fs/read_write.c:1557`):`generic_copy_file_checks()`(`1484`)→ `generic_file_rw_checks()`(`1802`)→ `->copy_file_range`/`->remap_file_range`,否则退回 splice | 跨文件复制 |
| `kernel_read()`/`kernel_write()`(`fs/read_write.c:545`/`653`) | `iov_iter_kvec(ITER_KVEC)` 包装内核缓冲区,`__kernel_read()`/`__kernel_write()` 只接受 `->read_iter`(同时有 `->read` 的视为错误) | 内核自身读文件(模块加载、固件);`kernel_write` 自带 `file_start_write/end_write` |
| `vfs_iter_read()`/`vfs_iter_write()`(`899`/`962`)、`vfs_iocb_iter_read()`/`vfs_iocb_iter_write()`(`871`/`931`) | 给 loopy 设备、loop、dm 等提供"用现成 `iov_iter`/`kiocb` 访问文件"的入口 | 内核内部 |
| aio / io_uring | 构造带 `ki_complete` 的 `kiocb`,`->read_iter` 返回 `-EIOCBQUEUED`;io_uring 另用 `IOCB_NOIO`/`IOCB_WAITQ`/`FMODE_NOWAIT` 实现"只试不做"与异步页等待 | 本篇不展开 |

### 3.10 实例:ext4 的接线

```text
ext4_file_operations                              fs/ext4/file.c:1033
  .open           = ext4_file_open        # 置 FMODE_NOWAIT|FMODE_CAN_ODIRECT、检查 shutdown、加密
  .read_iter      = ext4_file_read_iter   # 134:DAX / ext4_dio_read_iter / generic_file_read_iter
  .write_iter     = ext4_file_write_iter  # 769:DAX / ext4_dio_write_iter / ext4_buffered_write_iter
  .llseek / .mmap_prepare / .fsync / .fallocate / .unlocked_ioctl ...

ext4_buffered_write_iter                         fs/ext4/file.c:335
  ├─ IOCB_NOWAIT → -EOPNOTSUPP(ext4 缓冲写不支持 nowait)
  ├─ inode_lock;inode_dio_wait(inode)    # 等待同文件的 DIO 完成
  ├─ ext4_write_checks(iocb, from)       # 在 generic_write_checks 之外做 IOCB_ATOMIC 校验
  └─ generic_file_write_iter(iocb, from)

ext4_aops                                        fs/ext4/inode.c:3949(另有 journalled/da 两个变体)
  .read_folio          = ext4_read_folio      # fs/ext4/readpage.c:321 → mpage_read_folio → ext4_map_blocks
  .readahead           = ext4_readahead       # 342
  .writepages          = ext4_writepages      # fs/ext4/inode.c:3016:mpage_map_and_submit_extent
  .write_begin         = ext4_write_begin     # 1278:开 journal handle、保留/延迟分配块、锁定并读入 folio
  .write_end           = ext4_write_end       # 1433:提交 journal、更新 i_size、解锁、标脏
  .dirty_folio         = ext4_dirty_folio     # 3935 → block_dirty_folio(先标脏 buffer_head)
  .bmap / .invalidate_folio / .release_folio / .migrate_folio / .is_partially_uptodate / .swap_activate
```

`data=journal` 模式换用 `ext4_journalled_aops`(数据也进 journal,无 `write_begin`),`delalloc`(默认)换用 `ext4_da_aops`(`write_begin` 不分配块,回写时才分配)——同一套 VFS 接口适配三种完全不同的落盘策略,这正是 `address_space_operations` 抽象的价值。

## 4. 关键代码走读

### 4.1 `fs/read_write.c:556(vfs_read)`

```c
ssize_t vfs_read(struct file *file, char __user *buf, size_t count, loff_t *pos)
{
	ssize_t ret;

	if (!(file->f_mode & FMODE_READ))
		return -EBADF;
	if (!(file->f_mode & FMODE_CAN_READ))
		return -EINVAL;
	if (unlikely(!access_ok(buf, count)))
		return -EFAULT;

	ret = rw_verify_area(READ, file, pos, count);
	if (ret)
		return ret;
	if (count > MAX_RW_COUNT)
		count =  MAX_RW_COUNT;

	if (file->f_op->read)
		ret = file->f_op->read(file, buf, count, pos);
	else if (file->f_op->read_iter)
		ret = new_sync_read(file, buf, count, pos);
	else
		ret = -EINVAL;
	if (ret > 0) {
		fsnotify_access(file);
		add_rchar(current, ret);
	}
	inc_syscr(current);
	return ret;
}
```

- `-EBADF`(模式不对)与 `-EINVAL`(没有读方法)区分开来;`FMODE_CAN_READ` 在 open 时就算好,这里不用再解引用 `f_op`。
- `access_ok()` 只检查地址范围落在用户空间,不触碰页;真正的缺页(以及 `-EFAULT`)发生在 `copy_from/to_user`。
- 旧式 `->read()` 优先于 `->read_iter()`,让 tty 等驱动继续用缓冲区接口。

### 4.2 `mm/filemap.c:2798(filemap_read)` 主循环

```c
	do {
		cond_resched();
		if ((iocb->ki_flags & IOCB_WAITQ) && already_read)
			iocb->ki_flags |= IOCB_NOWAIT;

		if (unlikely(iocb->ki_pos >= i_size_read(inode)))
			break;

		error = filemap_get_pages(iocb, iter->count, &fbatch, false);
		if (error < 0)
			break;

		/* i_size must be checked after we know the pages are Uptodate. */
		isize = i_size_read(inode);
		if (unlikely(iocb->ki_pos >= isize))
			goto put_folios;
		end_offset = min_t(loff_t, isize, iocb->ki_pos + iter->count);

		writably_mapped = mapping_writably_mapped(mapping);

		for (i = 0; i < folio_batch_count(&fbatch); i++) {
			struct folio *folio = fbatch.folios[i];
			size_t fsize = folio_size(folio);
			size_t offset = iocb->ki_pos & (fsize - 1);
			size_t bytes = min_t(loff_t, end_offset - iocb->ki_pos,
					     fsize - offset);
			size_t copied;

			if (end_offset < folio_pos(folio))
				break;
			if (i > 0)
				folio_mark_accessed(folio);
			if (writably_mapped)
				flush_dcache_folio(folio);

			copied = copy_folio_to_iter(folio, offset, bytes, iter);

			already_read += copied;
			iocb->ki_pos += copied;
			last_pos = iocb->ki_pos;

			if (copied < bytes) {
				error = -EFAULT;
				break;
			}
		}
put_folios:
		for (i = 0; i < folio_batch_count(&fbatch); i++) {
			struct folio *fb = fbatch.folios[i];
			filemap_end_dropbehind_read(fb);
			folio_put(fb);
		}
		folio_batch_init(&fbatch);
	} while (iov_iter_count(iter) && iocb->ki_pos < isize && !error);
```

- 一旦已拷贝了数据,异步读(`IOCB_WAITQ`)就要升级为 `NOWAIT`,因为此时不能再返回 `-EIOCBQUEUED` 让文件系统异步完成——必须以同步语义收尾。
- `end_offset` 取 `min(isize, pos + count)`:文件末尾部分页中越过 `i_size` 的零填充区域不拷给用户(除非期间文件又被扩展,这是期望行为)。
- `mapping_writably_mapped()` 为真时需要 `flush_dcache_folio()`,防止 aliasing(用户通过 mmap 写入的页,内核侧看到旧内容)。

### 4.3 `mm/filemap.c:4361(generic_perform_write)` 核心

```c
		bytes = iov_iter_count(i);
retry:
		offset = pos & (chunk - 1);
		bytes = min(chunk - offset, bytes);
		balance_dirty_pages_ratelimited(mapping);

		if (fatal_signal_pending(current)) {
			status = -EINTR;
			break;
		}

		/* Some filesystems can extend i_size even when nothing was copied.
		 * Prefault writes beyond EOF to catch unreadable source buffers. */
		if (unlikely(pos > i_size_read(mapping->host)) &&
		    fault_in_iov_iter_readable(i, bytes) == bytes) {
			status = -EFAULT;
			break;
		}

		status = a_ops->write_begin(iocb, mapping, pos, bytes,
						&folio, &fsdata);
		if (unlikely(status < 0))
			break;

		offset = offset_in_folio(folio, pos);
		if (bytes > folio_size(folio) - offset)
			bytes = folio_size(folio) - offset;

		if (mapping_writably_mapped(mapping))
			flush_dcache_folio(folio);

		copied = copy_folio_from_iter_atomic(folio, offset, bytes, i);
		flush_dcache_folio(folio);

		status = a_ops->write_end(iocb, mapping, pos, bytes, copied,
						folio, fsdata);
		if (unlikely(status != copied)) {
			iov_iter_revert(i, copied - max(status, 0L));
			if (unlikely(status < 0))
				break;
		}
		cond_resched();
		/* ...status == 0 的短拷贝处理:缩小 chunk 重试 / fault_in 预热... */
		pos += status;
		written += status;
	} while (iov_iter_count(i));
```

- `chunk = mapping_max_folio_size(mapping)`:每次最多处理一个(大)folio 的片段;短拷贝时把 `chunk` 减半,退回小页重试。
- `write_begin()` 返回后 folio 已锁定且(对常规文件系统)uptodate;`bytes` 要按实际拿到的 folio 大小重新裁剪。
- `iov_iter_revert()` 把 `copy_*_atomic` 多消费但 `write_end` 未确认的字节退回迭代器,下一轮重写。

### 4.4 `mm/filemap.c:4533(generic_file_write_iter)`

```c
ssize_t generic_file_write_iter(struct kiocb *iocb, struct iov_iter *from)
{
	struct file *file = iocb->ki_filp;
	struct inode *inode = file->f_mapping->host;
	ssize_t ret;

	inode_lock(inode);
	ret = generic_write_checks(iocb, from);
	if (ret > 0)
		ret = __generic_file_write_iter(iocb, from);
	inode_unlock(inode);

	if (ret > 0)
		ret = generic_write_sync(iocb, ret);
	return ret;
}
```

- `inode_lock()` 把 `generic_write_checks()`(读 `i_size` 定位 `O_APPEND`)、写入本身串行化,保证 `O_APPEND` 的原子性。
- `generic_write_sync()` 放在放锁之后:`vfs_fsync_range()` 可能很慢,不要在持 `i_rwsem` 时等待 I/O(源码注释:"we want to avoid syncing under i_rwsem")。

## 5. 配置与开关

| 选项 / 参数 | 位置 | 影响 |
| ----------- | ---- | ---- |
| `O_DIRECT` | `do_dentry_open()` 要求 `FMODE_CAN_ODIRECT`;`generic_file_read_iter()`/`__generic_file_write_iter()` 分流 | 绕过页缓存;不对齐时由文件系统决定是否退回缓冲 I/O |
| `O_SYNC`/`O_DSYNC`/`RWF_SYNC`/`RWF_DSYNC` | `iocb_flags()`、`kiocb_set_rw_flags()`、`generic_write_sync()` | 写完后 `vfs_fsync_range()` |
| `O_APPEND`/`RWF_APPEND`/`RWF_NOAPPEND` | `generic_write_checks_count()` | 位置取 `i_size`;`RWF_NOAPPEND` 可临时覆盖 `O_APPEND` |
| `RWF_NOWAIT` | `kiocb_set_rw_flags()` 要求 `FMODE_NOWAIT`;`generic_write_checks_count()` 要求 DIO 或 `FOP_BUFFER_WASYNC` | 全程不阻塞,否则 `-EAGAIN` |
| `RWF_ATOMIC` | `generic_write_checks()`、`generic_atomic_write_valid()`(`fs/read_write.c:1821`) | 原子写:长度为 2 的幂、与偏移对齐、必须 DIO |
| `RWF_DONTCACHE` | `IOCB_DONTCACHE`:`ractl.dropbehind`、`__folio_set_dropbehind`、`generic_write_sync()` 中 `filemap_dontcache_kick_writeback()` | 读/写后尽快丢弃页缓存(需要 `FOP_DONTCACHE`) |
| `RWF_HIPRI` | `IOCB_HIPRI` | 允许轮询式完成 |
| `posix_fadvise` | `FMODE_RANDOM`/`FMODE_NOREUSE`、`ra_pages` 调整 | 影响 readahead 与页回收优先级 |
| `/sys/class/block/*/queue/read_ahead_kb` | bdi `ra_pages` | readahead 窗口上限 |
| `vm.dirty_ratio`、`vm.dirty_background_ratio`、`vm.dirty_expire_centisecs`、per-cgroup `memory.dirty_*` | `balance_dirty_pages_ratelimited()` | 缓冲写的限流与回写时机 |
| `RLIMIT_FSIZE` | `generic_write_check_limits()` | 超限发 `SIGXFSZ`、返回 `-EFBIG` |
| `mount -o noatime/sync/dirsync/lazytime` | `file_accessed()`、`inode_needs_sync()`、`generic_update_time()` | atime 与同步语义 |
| ext4 `data=journal`/`delalloc`/`dioread_nolock`、`nodelalloc` | `ext4_journalled_aops`/`ext4_da_aops`/`ext4_aops`(`fs/ext4/inode.c:3949`–`4020`) | 不同的 `address_space_operations` |
| `CONFIG_FS_DAX` | `IS_DAX()` 分支 | DAX 文件不走缓冲 I/O 回退 |
| `CONFIG_SWAP` | `IS_SWAPFILE()` | 交换文件不可写 |
| `CONFIG_BLOCK` | `a_ops->bmap`、buffer_head 相关 | 无块层时部分路径简化 |

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| 内存管理 | 页缓存 folio 的分配(`filemap_alloc_folio`)、LRU 活跃度(`folio_mark_accessed`)、`invalidate_lock`、`truncate_inode_pages()` 与读写的竞争、`balance_dirty_pages()` |
| mmap | `filemap_fault()` 与 `filemap_read()` 共享同一页缓存;`mapping_writably_mapped()`/`flush_dcache_folio()` 处理别名(见 [14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)) |
| 回写 | `__mark_inode_dirty()`、bdi flusher、`writeback_single_inode()`(见 [15-vfs-inode.md](./15-vfs-inode.md) 3.8) |
| 块层 / iomap | `->read_folio`/`->readahead`/`->writepages`/`->direct_IO` 最终通过 `submit_bio()`;iomap 把文件偏移映射到块(`Documentation/filesystems/iomap/`) |
| `struct file` | `fdget_pos()` 的 `f_pos_lock`、`f_mode`、`f_iocb_flags`、`f_ra`、`f_wb_err`(见 [17-vfs-file.md](./17-vfs-file.md)) |
| fsnotify | `fsnotify_access()`/`fsnotify_modify()`/`fsnotify_file_area_perm()` |
| LSM | `security_file_permission()`(每次读写)、`security_file_ioctl()` |
| 信号 | `fatal_signal_pending()` → `-EINTR`;短读/短写后返回已传输字节数 |
| io_uring / aio | `ki_complete`、`-EIOCBQUEUED`、`IOCB_NOIO`/`IOCB_WAITQ`、`FMODE_NOWAIT` |
| 进程统计 | `add_rchar()`/`add_wchar()`/`inc_syscr()`/`inc_syscw()`(`/proc/<pid>/io`) |

## 7. 参考资料

- `Documentation/filesystems/vfs.rst` —— `file_operations`、`address_space_operations` 各回调的语义(尤其 `->write_begin()`/`->write_end()` 与 `->direct_IO()` 的约定)。
- `Documentation/filesystems/locking.rst` —— 回调的锁上下文。
- `Documentation/filesystems/iomap/design.rst`、`operations.rst` —— iomap 路径的 buffered write 与 direct I/O。
- `Documentation/filesystems/ext4/allocators.rst`、`journal.rst` —— `delalloc`(延迟分配)与 `data=journal` 模式,对应 `ext4_da_aops`/`ext4_journalled_aops`。
- `Documentation/admin-guide/sysctl/vm.rst` —— `dirty_ratio`、`dirty_background_ratio`、`dirtytime_expire_seconds`。
- `Documentation/block/` 下关于 readahead(`read_ahead_kb`)的说明。
- `mm/readahead.c` 文件头注释 —— readahead 窗口的设计。
- 相关文档:[15-vfs-inode.md](./15-vfs-inode.md)、[16-vfs-dentry.md](./16-vfs-dentry.md)、[17-vfs-file.md](./17-vfs-file.md)、[31-vfs-superblock.md](./31-vfs-superblock.md)(`sync_filesystem()`、冻结与 `sb_start_write()`)、[33-vfs-mount.md](./33-vfs-mount.md)(`mnt_want_write()`)、[14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)、[10-syscall.md](../syscall/10-syscall.md)。
