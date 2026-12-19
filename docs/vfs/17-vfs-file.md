# 17 VFS file:打开文件对象、fd 表与 open/close

> **对应源码**:`fs/file_table.c`、`fs/file.c`、`fs/open.c`、`fs/namei.c`、`include/linux/fs.h`、`include/linux/fdtable.h`、`include/linux/file.h`、`include/linux/file_ref.h`
> **内核版本**:v7.3.9

## 1. 概述

`struct file` 代表**一次成功的 `open()` 所建立的访问会话**,POSIX 称之为 open file description。它与 `struct inode` 的分工是:

- `inode` 是文件的**持久元数据**,同一时刻内存中通常只有一份;
- `file` 是**会话状态**:当前偏移 `f_pos`、打开方式 `f_mode`/`f_flags`、凭证 `f_cred`、异步读状态 `f_ra`……同一个 inode 可以同时对应多个 `file`(多次 `open()`),而同一个 `file` 又可以被多个文件描述符(fd)共享——`dup()`、`fork()`、`SCM_RIGHTS` 传 fd 都只复制 fd 表项,不复制 `file`。

```text
进程 A                    进程 B(fork 自 A,共享 files_struct 或各自复制)
 files_struct             files_struct
 ┌──────────────┐         ┌──────────────┐
 │ fdt->fd[0] ──┼───┐     │ fdt->fd[0] ──┼───┐        ┌─────────────────┐
 │ fdt->fd[3] ──┼─┐ │     │ fdt->fd[3] ──┼─┐ │  ┌────▶│ struct file #1  │──▶ dentry ──▶ inode
 │ fdt->fd[4] ──┼─┼─┼───▶ │ fdt->fd[7] ──┼─┼─┼──┘ ┌──▶│ f_pos, f_mode,  │
 └──────────────┘ │ │     └──────────────┘ │ │  │    │ f_op, f_inode   │
                  │ └──────────────────────┼─┼──┘    └─────────────────┘
                  └────────────────────────┘ │  ┌─────────────────┐
                                           └─▶│ struct file #2  │──▶ 同一个 inode
                                              └─────────────────┘
```

围绕 `file` 有三条主线:

1. **open**:路径解析 → 分配 `file` → `do_dentry_open()` 把它与 inode、操作表绑定 → 分配 fd 并安装;
2. **fd 表**:`files_struct`/`fdtable` 的组织、`fdget()` 的"借用 vs 克隆"引用策略、`f_pos_lock`;
3. **close**:`close_fd()` 摘掉 fd → `filp_close()` 调 `->flush` → `fput()` 最后引用 → `__fput()` 调 `->release` 并放掉 dentry/mnt/inode。

> **与经典资料不同**:当前源码树中 `file` 的引用计数是 `file_ref_t f_ref`(`include/linux/file_ref.h`),而不是旧文档里的 `atomic_long_t f_count`;它是一个带"饱和区/死亡区"的引用计数实现,`SLAB_TYPESAFE_BY_RCU` 下也能安全复用对象。经典文档中的 file LRU(`mark_file_accessed()`、`f_lru`)已不存在,`struct file` 中没有 `f_lru` 字段。

## 2. 关键数据结构

### 2.1 `struct file`

定义于 `include/linux/fs.h:1257`,三条缓存行:

| 字段 | 含义 |
| ---- | ---- |
| `f_lock` | 自旋锁,保护 `f_owner`、`f_flags` 的部分修改、`f_pos`(非 `FMODE_ATOMIC_POS` 文件的 SEEK_CUR)、epoll 入口等 |
| `f_mode` | `FMODE_*` 位,见 2.2。由 `OPEN_FMODE(flags)` 从 `O_ACCMODE` 推出读写位,再在 open 过程中增删 |
| `f_op` | `struct file_operations *`,来自 `inode->i_fop` 或伪文件系统显式指定;`fops_get()` 取模块引用 |
| `f_mapping` | 页缓存/回写用的 `address_space`,通常等于 `inode->i_mapping` |
| `private_data` | 驱动/文件系统私有数据(如 tty、socket、ext4 目录的 htree 状态 `ext4_htree_free_dir_info()`) |
| `f_inode` | 指向的 inode |
| `f_flags` | 用户可见的 `O_*` 标志;`do_dentry_open()` 末尾清掉 `O_CREAT|O_EXCL|O_NOCTTY|O_TRUNC|__O_REGULAR` |
| `f_iocb_flags` | 预计算的 `IOCB_APPEND|IOCB_DIRECT|IOCB_DSYNC|IOCB_SYNC`(`iocb_flags()`),`init_sync_kiocb()` 直接拷进 `kiocb` |
| `f_cred` | 打开者的凭证(`get_cred()`),后续 `io_uring` 等用 `file->f_cred` 做权限判断 |
| `f_owner` | `struct fown_struct *`(指针,按需分配,`file_f_owner_release()` 释放),记录 `F_SETOWN` 的信号接收者 |
| `f_path` | `struct path { mnt, dentry }`,持有二者的引用 |
| `f_pos_lock` / `f_pipe` | 联合体:常规文件与目录用它串行化 `f_pos`;管道复用这块空间存 `f_pipe` |
| `f_pos` | 当前偏移;`FMODE_STREAM` 文件恒为 0 |
| `f_security` | LSM 私有数据 |
| `f_wb_err` / `f_sb_err` | `errseq_t`:open 时采样(`filemap_sample_wb_err()`/`file_sample_sb_err()`),`fsync` 时用于报告自 open 以来发生的回写错误 |
| `f_ep` | epoll 关联(`CONFIG_EPOLL`) |
| `f_task_work` / `f_llist` / `f_ra` / `f_freeptr` | 联合体:延迟 `fput` 的 task_work 链、延迟 fput 的 llist 节点、读ahead状态、slab 自由指针——前两者只在释放阶段使用,与 `f_ra` 生命周期不重叠 |
| `f_ref` | `file_ref_t` 引用计数,初始化为 1 |

### 2.2 `f_mode` 标志

`include/linux/fs.h:108`–`214`:

| 标志 | 置位时机 | 含义 |
| ---- | -------- | ---- |
| `FMODE_READ` / `FMODE_WRITE` | `init_file()`:`OPEN_FMODE(flags) = (flags + 1) & O_ACCMODE`,`O_RDONLY→READ`,`O_WRONLY→WRITE`,`O_RDWR→两者` | 访问模式;所有读写入口用它判 `-EBADF` |
| `FMODE_LSEEK` / `FMODE_PREAD` / `FMODE_PWRITE` | `do_dentry_open()` 默认三者全置,`->open()` 可清除 | 可 seek / 可 `pread` / 可 `pwrite`;`nonseekable_open()` 清三者,`stream_open()` 再加 `FMODE_STREAM` |
| `FMODE_EXEC` | `execve()` | 以执行方式打开 |
| `FMODE_CAN_ODIRECT` | `a_ops->direct_IO` 存在,或文件系统 `->open()` 自行置位(如 `ext4_file_open()`,`fs/ext4/file.c:996`) | 允许 `O_DIRECT`,否则 open 返回 `-EINVAL` |
| `FMODE_NOCMTIME` | 内部使用 | 不更新 ctime/mtime(XFS `open_by_handle`) |
| `FMODE_RANDOM` | `posix_fadvise(POSIX_FADV_RANDOM)` | 关闭读ahead启发式 |
| `FMODE_PATH` | `O_PATH` | 仅持有路径,几乎所有操作 `-EBADF` |
| `FMODE_ATOMIC_POS` | `S_ISREG`/`S_ISDIR` | `f_pos` 需要原子更新,共享时 `fdget_pos()` 加 `f_pos_lock` |
| `FMODE_WRITER` | 写打开且非特殊文件,`file_get_write_access()` 成功 | 已持有 `i_writecount` 与 mnt 写访问 |
| `FMODE_CAN_READ` / `FMODE_CAN_WRITE` | `f_op->read_iter||read` / `write_iter||write` 存在且模式允许 | 快速判断是否有读/写方法 |
| `FMODE_OPENED` | `do_dentry_open()` 末尾 / `file_init_path()` | 已完成打开;`__fput()` 据此决定是否走完整释放流程 |
| `FMODE_CREATED` | `open_last_lookups()` 中由本进程创建 | `do_open()` 跳过权限检查与 `O_TRUNC` |
| `FMODE_STREAM` | `stream_open()` | 无位置概念,`file_ppos()` 返回 `NULL` |
| `FMODE_NOREUSE` | `posix_fadvise(POSIX_FADV_NOREUSE)` | 提示页缓存可优先回收 |
| `FMODE_BACKING` | `alloc_empty_backing_file()` | overlayfs/fuse 的" backing file",内嵌在更大的 `struct backing_file` 中,不能装入 fd 表 |
| `FMODE_NONOTIFY` / `FMODE_NONOTIFY_PERM` | `file_set_fsnotify_mode()` | 抑制 fsnotify 事件 / 仅抑制权限事件;伪文件默认 `FMODE_NONOTIFY` |
| `FMODE_NOWAIT` | 文件系统 `->open()`(ext4) | 支持 `RWF_NOWAIT`/`IOCB_NOWAIT` |
| `FMODE_NEED_UNMOUNT` | 内核内部 | `__fput()` 时 `dissolve_on_fput()` 拆掉匿名挂载 |
| `FMODE_NOACCOUNT` | `alloc_empty_file_noaccount()`、backing file | 不计入 `nr_files`(`fs.file-nr`) |
| `FMODE_WRITE_RESTRICTED` / `FMODE_CAN_ATOMIC_WRITE` | 块设备 / ext4 原子写 | 写受限 / 支持 `IOCB_ATOMIC` |
| `FMODE_32BITHASH` / `FMODE_64BITHASH` | `->open()` | 目录 `llseek` 以哈希为偏移 |

### 2.3 `struct file_operations`

`include/linux/fs.h:1921`,由文件系统/驱动提供:

| 方法 | 用途 |
| ---- | ---- |
| `read()` / `write()` | 旧式接口,直接给用户缓冲区;VFS 只在 `read_iter()`/`write_iter()` 缺席时使用 |
| `read_iter()` / `write_iter()` | **现代读写接口**,参数是 `struct kiocb *` + `struct iov_iter *`(见 [18-vfs-read-write.md](./18-vfs-read-write.md)) |
| `iopoll()` | io_uring 的忙轮询完成 |
| `llseek()` | seek;未提供则 `FMODE_LSEEK` 被清 |
| `iterate_shared()` | `getdents()`;目录的 readdir(独占式 `iterate()` 已被 `WRAP_DIR_ITER()` 取代) |
| `poll()` | poll/select/epoll |
| `unlocked_ioctl()` / `compat_ioctl()` | ioctl |
| `mmap()` / `mmap_prepare()` | 两者互斥;`mmap_prepare()` 是面向 `vm_area_desc` 的新接口(`vfs_mmap()` 自动选择) |
| `open()` | 打开钩子(设备驱动常驻、文件系统可选) |
| `flush()` | 每次 `close(fd)` 时调用,**不是**最后引用时 |
| `release()` | 最后一个引用释放时调用(真正的关闭) |
| `fsync()` / `fasync()` / `lock()` / `flock()` / `setlease()` | 同步与文件锁 |
| `splice_read()` / `splice_write()` / `splice_eof()` | splice/sendfile |
| `fallocate()` / `copy_file_range()` / `remap_file_range()` | 空间管理、复制/克隆 |
| `show_fdinfo()` | `/proc/<pid>/fdinfo/<fd>` |
| `uring_cmd()` / `uring_cmd_iopoll()` | io_uring 直通命令(NVMe) |

`fop_flags` 字段(`FOP_*`,`include/linux/fs.h:1968`–`1984`)描述实现能力:`FOP_BUFFER_RASYNC`/`WASYNC`(异步缓冲读写)、`FOP_MMAP_SYNC`、`FOP_DIO_PARALLEL_WRITE`、`FOP_UNSIGNED_OFFSET`、`FOP_ASYNC_LOCK`、`FOP_DONTCACHE`、`FOP_IMMUTABLE`。

### 2.4 fd 表:`struct fdtable` 与 `struct files_struct`

`include/linux/fdtable.h:26`/`38`:

```c
struct fdtable {
	unsigned int max_fds;               /* 当前容量 */
	struct file __rcu **fd;             /* fd → struct file * */
	unsigned long *close_on_exec;       /* O_CLOEXEC 位图 */
	unsigned long *open_fds;            /* 已分配 fd 位图 */
	unsigned long *full_fds_bits;       /* 二级位图:open_fds 每个字全 1 时置位,加速 find_next_fd */
	struct rcu_head rcu;                /* 旧表 RCU 释放 */
};

struct files_struct {
	atomic_t count;                     /* 共享此表的线程数;1 表示独占 */
	bool resize_in_progress;            /* 正在扩容(fd_install 需走慢路径) */
	wait_queue_head_t resize_wait;
	struct fdtable __rcu *fdt;          /* 当前表,通常是 &fdtab,扩容后指向新分配的 */
	struct fdtable fdtab;               /* 内嵌的初始表 */
	spinlock_t file_lock ____cacheline_aligned_in_smp;
	unsigned int next_fd;               /* 下一个最可能空闲的 fd */
	unsigned long close_on_exec_init[1];
	unsigned long open_fds_init[1];
	unsigned long full_fds_bits_init[1];
	struct file __rcu *fd_array[NR_OPEN_DEFAULT];   /* BITS_PER_LONG 个槽位 */
};
```

- 读者走 RCU(`rcu_dereference_raw(files->fdt)`)不拿 `file_lock`;写者(分配/关闭/扩容)持 `file_lock`。
- `files_lookup_fd_raw()` 用 `array_index_mask_nospec()` 把越界 fd 掩成 `NULL`,同时防御 Spectre 推测执行。
- 上限:进程级 `RLIMIT_NOFILE`(`alloc_fd()` 的 `end`),系统级 `fs.nr_open`(默认 1048576);`fs.file-max` 限制系统 `struct file` 总数。

### 2.5 `struct fd`:借用还是克隆

`include/linux/file.h:38`:一个 `unsigned long word`,低两位是标志,其余是指针:

| 标志 | 含义 |
| ---- | ---- |
| `FDPUT_FPUT` | 调用者**克隆**了一个引用,`fdput()` 时要 `fput()` |
| `FDPUT_POS_UNLOCK` | `fdget_pos()` 已持 `f_pos_lock`,`fdput_pos()` 要解锁 |

`fd_file(f)` 取指针,`fd_empty(f)` 判空。`CLASS(fd, f)(fd)`/`CLASS(fd_pos, f)(fd)`/`CLASS(fd_raw, f)(fd)` 是作用域包装(`include/linux/file.h:85` 等),离开作用域自动 `fdput()`/`fdput_pos()`。

### 2.6 `file_ref_t`

`include/linux/file_ref.h`:64 位下是 `atomic64_t`,计数空间被划成几段:

```text
0x0000…0000  0x7FFF…FFFF   有效区:0 表示唯一引用(FILE_REF_ONEREF),n 表示还有 n 个额外引用
0x8000…0000  0xBFFF…FFFF   饱和区(FILE_REF_SATURATED 起):并发 get 风暴时不再增长
0xC000…0000  0xDFFF…FFFF   已释放区(FILE_REF_RELEASED)
0xE000…0000  0xFFFF…FFFE   死亡区(FILE_REF_DEAD):对象已释放
0xFFFF…FFFF               FILE_REF_NOREF:不再可能有引用,调用者可以释放对象
```

- `file_ref_get()`:无条件 `atomic_long_inc_return()`,结果落在饱和区以上则按需回落;`SLAB_TYPESAFE_BY_RCU` 保证即使对象被复用也不会写坏别人的计数。
- `file_ref_put()`(`include/linux/file_ref.h:139`):`guard(preempt)` 后 `atomic_long_dec_return()`,`>= 0` 直接返回 false;否则进入 `__file_ref_put()`(`fs/file.c:68`)处理最后引用(0 → `FILE_REF_DEAD` 并返回 true)与死亡区的竞争。
- `file_ref_put_close()`(`include/linux/file_ref.h:178`):`close()` 路径专用,先读计数,若恰为 `FILE_REF_ONEREF` 则一次 `try_cmpxchg` 到 `FILE_REF_DEAD`,省掉第二次原子操作。

## 3. 核心流程

### 3.1 open(2) 总览

```mermaid
flowchart TD
    S[SYSCALL open / openat / openat2] --> H[build_open_how:屏蔽非法 flags,O_PATH 只留 O_PATH_FLAGS]
    H --> B["build_open_flags fs/open.c:1202:<br/>校验 flags、算 acc_mode、intent=LOOKUP_OPEN|CREATE|EXCL、lookup_flags"]
    B --> O[do_sys_openat2 fs/open.c:1409]
    O --> W[do_file_open fs/namei.c:5024 → path_openat]
    W --> |LOOKUP_RCU| W
    W --> |-ECHILD 退化为 ref-walk, -ESTALE 加 LOOKUP_REVAL| W
    W --> F["path_openat fs/namei.c:4985:<br/>alloc_empty_file(op->open_flag, current_cred())"]
    F --> |__O_TMPFILE| T[do_tmpfile → vfs_tmpfile]
    F --> |O_PATH| P[do_o_path → vfs_open]
    F --> |普通| L[link_path_walk + open_last_lookups:<br/>dcache 查找 / i_op->lookup / atomic_open / 创建]
    L --> D[do_open fs/namei.c:4794:<br/>complete_walk、may_open、vfs_open、handle_truncate]
    D --> V[vfs_open → do_dentry_open fs/open.c:934]
    V --> A[FD_ADD:get_unused_fd_flags + fd_install]
```

关键函数:

- `build_open_flags()`(`fs/open.c:1202`)把用户 flags 翻译成 `struct open_flags {open_flag, mode, acc_mode, intent, lookup_flags}`(`fs/internal.h:186`):`O_TRUNC` 追加 `MAY_WRITE`,`O_APPEND` 追加 `MAY_APPEND`,`O_PATH` 清 `acc_mode`;`__O_SYNC` 隐含 `O_DSYNC`;`openat2()` 的 `RESOLVE_*` 转成 `LOOKUP_NO_XDEV`/`LOOKUP_BENEATH`/`LOOKUP_IN_ROOT`/`LOOKUP_CACHED` 等;`O_CREAT|O_EXCL` 强制 `O_NOFOLLOW`。
- `do_file_open()`(`fs/namei.c:5024`)最多尝试三次 `path_openat()`:`LOOKUP_RCU` → 去掉 RCU → 加 `LOOKUP_REVAL`。路径查找本身(`link_path_walk()`、`open_last_lookups()`、`lookup_open()` 的创建分支)见 [32-vfs-namei.md](./32-vfs-namei.md) 3.10。
- `path_openat()`(`fs/namei.c:4985`):先 `alloc_empty_file()`,再按 `__O_TMPFILE`/`O_PATH`/普通三路分发,成功后要求 `FMODE_OPENED`,否则 `fput_close()`。
- `do_open()`(`fs/namei.c:4794`):`complete_walk()` 退出 RCU;`O_CREAT` 的各种 `-EEXIST`/`-EISDIR`/sticky 检查;普通文件 `O_TRUNC` 先 `mnt_want_write()`;`may_open()`(`fs/namei.c:4237`,按 `S_IFMT` 检查:目录不可写、设备需 `may_open_dev()`、`append-only` 必须以 `O_APPEND` 写、`O_NOATIME` 需属主)→ `inode_permission(MAY_OPEN|acc_mode)`;`atomic_open` 未完成打开的调 `vfs_open()`;`security_file_post_open()`;最后 `handle_truncate()`。
- `do_sys_openat2()` 用 `FD_ADD(how->flags, do_file_open(...))`(`include/linux/file.h:252`):先 `get_unused_fd_flags()` 预留 fd,再调用 open,成功后 `fd_publish()` → `fd_install()`;失败自动 `put_unused_fd()` + `fput()`。**先占 fd 再 open** 避免并发 `close()` 把同一个 fd 号分配两次。

### 3.2 `alloc_empty_file()` 与 `init_file()`

`fs/file_table.c:243`/`179`:

- `get_nr_files() >= files_stat.max_files` 且无 `CAP_SYS_ADMIN` → `-ENFILE`(先做精确的 `percpu_counter_sum_positive()` 复查)。
- `kmem_cache_alloc(filp_cache, GFP_KERNEL)`;`filp_cache` 由 `files_init()`(`fs/file_table.c:633`)创建:`SLAB_HWCACHE_ALIGN | SLAB_PANIC | SLAB_ACCOUNT | SLAB_TYPESAFE_BY_RCU`,自由指针偏移设在 `f_freeptr`。
- `init_file(f, flags, cred)`:`f_cred = get_cred(cred)`、`security_file_alloc()`、`f_lock`/`f_pos_lock` 初始化、`f_flags = flags`、`f_mode = OPEN_FMODE(flags)`、默认 `FMODE_NONOTIFY_PERM`、`f_owner = NULL`、`f_ep = NULL`、`f_pos = 0`,**最后**才 `file_ref_init(&f->f_ref, 1)`——`SLAB_TYPESAFE_BY_RCU` 下别的读者可能已经拿到了正在复用的对象,必须先填好字段再发布计数。

变体:`alloc_empty_file_noaccount()`(`FMODE_NOACCOUNT`,内核内部使用不装 fd 表)、`alloc_empty_backing_file()`(分配更大的 `struct backing_file`,`FMODE_BACKING|FMODE_NOACCOUNT`)。

### 3.3 `do_dentry_open()`:把 file 和 inode 绑定

`fs/open.c:934`,是所有打开路径的汇聚点(`vfs_open()`、`finish_open()`、`file_init_path()` 都做类似的事):

```text
do_dentry_open(f, open)
  ├─ path_get(&f->f_path);f_inode = inode;f_mapping = inode->i_mapping
  │   f_wb_err = filemap_sample_wb_err();f_sb_err = file_sample_sb_err()
  ├─ O_PATH:f_mode = FMODE_PATH|FMODE_OPENED;f_op = &empty_fops;返回 0
  ├─ 只读:i_readcount_inc(inode)
  │   可写且非特殊文件:file_get_write_access(f)
  │       = get_write_access(inode) + mnt_get_write_access(mnt) [+ backing 的 user mnt]
  │       成功 → FMODE_WRITER
  ├─ S_ISREG || S_ISDIR → FMODE_ATOMIC_POS
  ├─ f_op = fops_get(inode->i_fop)(为 NULL → -ENODEV)
  ├─ security_file_open(f);fsnotify_open_perm_and_set_mode(f);break_lease()
  ├─ f_mode |= FMODE_LSEEK|FMODE_PREAD|FMODE_PWRITE
  ├─ open ? open(inode, f) : f_op->open(inode, f)        # 驱动/文件系统的钩子,可改 f_mode
  ├─ f_mode |= FMODE_OPENED
  ├─ FMODE_CAN_READ / FMODE_CAN_WRITE(按 f_op 是否有 read/write 方法)
  ├─ FMODE_LSEEK && !f_op->llseek → 清 FMODE_LSEEK
  ├─ a_ops->direct_IO → FMODE_CAN_ODIRECT
  ├─ f_flags &= ~(O_CREAT|O_EXCL|O_NOCTTY|O_TRUNC|__O_REGULAR);f_iocb_flags = iocb_flags(f)
  ├─ file_ra_state_init(&f->f_ra, ...)
  └─ O_DIRECT && !FMODE_CAN_ODIRECT → -EINVAL
```

`get_write_access()`(`include/linux/fs.h:2838`)增加 `inode->i_writecount`,`deny_write_access()` 在 `execve()` 时把它减成负数——于是正在运行的程序无法被写打开(`-ETXTBSY`);`mnt_get_write_access()` 配合 `sb_start_write` 冻结保护,确保 r/o 挂载或冻结中的文件系统不会被写入。

伪文件(管道、socket、anon_inode、`alloc_file_pseudo()`,`fs/file_table.c:415`)不走 inode 的 `i_fop`,而是由创建者显式给 `fops`,用 `file_init_path()`(`fs/file_table.c:361`)完成同样的绑定。

### 3.4 fd 的分配、安装与查找

**分配 `alloc_fd(start, end, flags)`**(`fs/file.c:569`):

```text
持 files->file_lock
fd = max(start, files->next_fd)
若 fd < fdt->max_fds:fd = find_next_fd(fdt, fd)      # 先查 open_fds 所在字,再查 full_fds_bits
fd >= end → -EMFILE                                  # end = rlimit(RLIMIT_NOFILE)
fd >= max_fds → expand_files(files, fd) 扩容后 repeat
start <= next_fd → next_fd = fd + 1
__set_open_fd(fd, fdt, flags & O_CLOEXEC)
VFS_BUG_ON(fdt->fd[fd] != NULL)
```

**扩容**:`expand_files()`(`fs/file.c:288`)→ `expand_fdtable()`(`fs/file.c:252`):`alloc_fdtable()` 分配新数组与位图,`copy_fdtable()` 复制,置 `resize_in_progress` 并唤醒 `resize_wait`,`rcu_assign_pointer(files->fdt, new_fdt)`,旧表 `call_rcu` 释放。

**安装 `fd_install(fd, file)`**(`fs/file.c:679`):`rcu_read_lock_sched()`;若 `resize_in_progress` 走慢路径持 `file_lock`;否则 `smp_rmb()`(与扩容的 `smp_wmb()` 配对)后直接 `rcu_assign_pointer(fdt->fd[fd], file)`。该函数**消费**调用者的 file 引用。`FMODE_BACKING` 的文件禁止装入。

**查找 `fdget()` / `fget()`**:

```text
fdget(fd) → __fget_light(fd, FMODE_PATH)                    fs/file.c:1180
  ├─ atomic_read_acquire(&files->count) == 1(表独占)
  │     file = files_lookup_fd_raw(files, fd)
  │     返回 BORROWED_FD(file):不增引用,依赖"同一线程不会并发 close(fd)"
  └─ 否则:__fget_files() → __fget_files_rcu()
        rcu_dereference(fdt->fd[fd]) → file_ref_get() → 复查 fdt->fd[fd] 仍是同一指针
        返回 CLONED_FD(file)(FDPUT_FPUT)
fdget_raw(fd):同上但不过滤 FMODE_PATH(io_uring 用)
fget(fd):总是取引用
fget_task(task, fd):跨进程(pidfd_getpidfd 等),需 task_lock
```

**`fdget_pos(fd)`**(`fs/file.c:1256`):在 `fdget()` 基础上,若 `file_needs_f_pos_lock()`(`fs/file.c:1227`:`FMODE_ATOMIC_POS` 且引用数 ≠ 1,或有 `iterate_shared`)则 `mutex_lock(&f->f_pos_lock)` 并置 `FDPUT_POS_UNLOCK`。这保证多线程/多进程共享同一 `file` 时 `read()` 的"读 `f_pos` → 传输 → 写回 `f_pos`"是原子的。

**关闭 `close(fd)`**(`fs/open.c:1546`):`file_close_fd()`(`fs/file.c:878`,持 `file_lock` 把 `fdt->fd[fd]` 置 `NULL` 并 `__put_unused_fd()`)→ `filp_flush(file, current->files)` → `fput_close_sync(file)`。`close_fd()`(`fs/file.c:733`)是同一逻辑的内核内部版本,供 `close_range()` 等使用。

**dup**:`dup3()`/`dup2()` → `ksys_dup3()`(`fs/file.c:1427`):`fdget_raw(oldfd)` → `get_unused_fd_flags` 或复用 `newfd`(先 `do_dup2` 式地摘掉旧文件)→ `fd_install()`;`fcntl(F_DUPFD)` → `f_dupfd()`(`fs/file.c:1500`)。`fork` 时 `dup_fd()`(`fs/file.c:383`)复制整张表并对每个 `file` `get_file()`;`CLONE_FILES` 则共享 `files_struct`(`atomic_inc(&files->count)`)。`execve` 时 `do_close_on_exec()`(`fs/file.c:890`)关闭 `close_on_exec` 位图中的 fd。

### 3.5 close 的后半段:`fput()` → `__fput()`

```mermaid
flowchart TD
    C[fput / fput_close / fput_close_sync] --> R{file_ref_put:<br/>最后一个引用?}
    R -- 否 --> X[返回]
    R -- 是 --> D{中断上下文 / PF_KTHREAD?}
    D -- 否 --> TW["task_work_add(current, f_task_work, TWA_RESUME)<br/>返回用户态前执行 ____fput"]
    D -- 是 --> DL["llist_add → schedule_delayed_work(delayed_fput_work)"]
    TW --> F[__fput]
    DL --> F
    F --> F1["fsnotify_close;eventpoll_release;locks_remove_file;security_file_release"]
    F1 --> F2["f_op->fasync(-1) 若 FASYNC;f_op->release(inode, file)"]
    F2 --> F3["字符设备 cdev_put;fops_put(f_op);file_f_owner_release;put_file_access"]
    F3 --> F4["dput(dentry);FMODE_NEED_UNMOUNT ? dissolve_on_fput : mntput"]
    F4 --> FF["file_free:security_file_free;nr_files--;put_cred;kmem_cache_free"]
```

- `fput()`(`fs/file_table.c:587`)是通用版;`fput_close_sync()` 用于 `close(2)`,因为它马上要返回用户态,没必要再走 task_work;`__fput_sync()` 给可能要在 umount 中工作的内核线程使用;`flush_delayed_fput()` 只在启动早期使用。
- `__fput()`(`fs/file_table.c:486`)只对 `FMODE_OPENED` 的文件做完整释放;`FMODE_PATH` 文件跳过 `cdev_put`。
- `filp_close()`(`fs/open.c:1530`)= `filp_flush()`(`f_op->flush`、`dnotify_flush`、`locks_remove_posix`) + `fput_close()`。注意 `->flush` 在**每个** fd 关闭时都会调用,而 `->release` 只在最后引用时调用。
- 为什么延迟?`__fput()` 可能睡眠(`->release`、`dput` 级联、`mntput` 触发 umount),不能在中断或持有锁的上下文进行;`TWA_RESUME` 让工作在系统调用返回用户态之前完成,保证 `close()` 返回后资源确实已释放。

### 3.6 `f_pos` 与 seek

- `FMODE_ATOMIC_POS` 的文件:`fdget_pos()` 在共享时持 `f_pos_lock`;`ksys_read()`/`ksys_write()` 把 `f_pos` 拷到栈上 `pos`,传 `&pos`,成功后写回(`fs/read_write.c:707`/`730`)。
- `FMODE_STREAM` 文件(`stream_open()`):`file_ppos()` 返回 `NULL`,读写函数收到 `ppos == NULL`,`pread` 返回 `-ESPIPE`。
- `vfs_setpos(file, offset, maxsize)`(`fs/read_write.c:85`):校验范围后写 `f_pos`;`generic_file_llseek()` 用 `i_size` 处理 `SEEK_END`,并借助 `f_lock`/`i_size_seqcount` 避免与并发扩展竞争。
- `nonseekable_open()`、`stream_open()`(`fs/open.c:1610`/`1628`)是给设备驱动的两个常用 `->open()` 辅助。

### 3.7 特殊 file 类型

| 类型 | 创建方式 | 特点 |
| ---- | -------- | ---- |
| `O_PATH` | `do_o_path()` → `do_dentry_open()` 早期返回 | `FMODE_PATH`,不调 `->open`,不取写访问,`fdget()` 会把它过滤成空;`openat(fd, "", O_EMPTYPATH)` 可用它重新打开 |
| 伪文件 | `alloc_file_pseudo()`(`fs/file_table.c:415`):`d_alloc_pseudo()` + `alloc_file()` | 管道、socket、anon_inode、eventfd 等;`DCACHE_NORCU` 的孤立 dentry,名字由 `d_dname` 生成 |
| backing file | `alloc_empty_backing_file()` | overlayfs/fuse 代表用户文件做实际 I/O 的内部 file,`FMODE_BACKING`,带 `user_path` |
| 克隆 | `alloc_file_clone()`(`fs/file_table.c:471`) | 共享 `f_path` 与 `f_mapping`,`f_mapping` 可与 `f_inode->i_mapping` 不同 |
| 内核内部打开 | `filp_open()` / `file_open_root()` / `file_open_name()`(`fs/open.c:1390`/`1397`/`1369`) | 不装 fd 表,调用者负责 `fput()` |

## 4. 关键代码走读

### 4.1 `fs/open.c:934(do_dentry_open)`

```c
	if (unlikely(f->f_flags & O_PATH)) {
		f->f_mode = FMODE_PATH | FMODE_OPENED;
		file_set_fsnotify_mode(f, FMODE_NONOTIFY);
		f->f_op = &empty_fops;
		return 0;
	}

	if ((f->f_mode & (FMODE_READ | FMODE_WRITE)) == FMODE_READ) {
		i_readcount_inc(inode);
	} else if (f->f_mode & FMODE_WRITE && !special_file(inode->i_mode)) {
		error = file_get_write_access(f);
		if (unlikely(error))
			goto cleanup_file;
		f->f_mode |= FMODE_WRITER;
	}

	/* POSIX.1-2008/SUSv4 Section XSI 2.9.7 */
	if (S_ISREG(inode->i_mode) || S_ISDIR(inode->i_mode))
		f->f_mode |= FMODE_ATOMIC_POS;

	f->f_op = fops_get(inode->i_fop);
	if (WARN_ON(!f->f_op)) {
		error = -ENODEV;
		goto cleanup_all;
	}

	error = security_file_open(f);
	if (unlikely(error))
		goto cleanup_all;
	/* ...fsnotify_open_perm_and_set_mode / break_lease... */

	/* normally all 3 are set; ->open() can clear them if needed */
	f->f_mode |= FMODE_LSEEK | FMODE_PREAD | FMODE_PWRITE;
	if (!open)
		open = f->f_op->open;
	if (open) {
		error = open(inode, f);
		if (error)
			goto cleanup_all;
	}
	f->f_mode |= FMODE_OPENED;
```

- 特殊文件(FIFO、socket、字符/块设备)写打开**不**取 `i_writecount`,因为它们的"写"语义由驱动定义,与 `exec` 的 `deny_write_access` 无关。
- `FMODE_ATOMIC_POS` 的判定来自 POSIX 对 `pread`/`read` 原子性的要求,只有常规文件与目录需要。

### 4.2 `fs/file.c:1180(__fget_light)`

```c
	if (likely(atomic_read_acquire(&files->count) == 1)) {
		file = files_lookup_fd_raw(files, fd);
		if (!file || unlikely(file->f_mode & mask))
			return EMPTY_FD;
		return BORROWED_FD(file);
	} else {
		file = __fget_files(files, fd, mask);
		if (!file)
			return EMPTY_FD;
		return CLONED_FD(file);
	}
```

- `atomic_read_acquire()` 与 `put_files_struct()` 的 `atomic_dec_and_test()` 配对:若另一个线程正在 `exit_files()` 之后 `put_files_struct()`,本线程必须先看到新的 `count` 再看表内容,否则可能返回一个正在被释放的 file。
- 借用模式成立的依据是:单线程独占表时,系统调用期间没人能 `close(fd)`(信号处理也在返回用户态之后才运行)。

### 4.3 `fs/file_table.c:486(__fput)`

```c
static void __fput(struct file *file)
{
	struct dentry *dentry = file->f_path.dentry;
	struct vfsmount *mnt = file->f_path.mnt;
	struct inode *inode = file->f_inode;
	fmode_t mode = file->f_mode;

	if (unlikely(!(file->f_mode & FMODE_OPENED)))
		goto out;

	might_sleep();

	fsnotify_close(file);
	/*
	 * The function eventpoll_release() should be the first called
	 * in the file cleanup chain.
	 */
	eventpoll_release(file);
	locks_remove_file(file);

	security_file_release(file);
	if (unlikely(file->f_flags & FASYNC)) {
		if (file->f_op->fasync)
			file->f_op->fasync(-1, file, 0);
	}
	if (file->f_op->release)
		file->f_op->release(inode, file);
	if (unlikely(S_ISCHR(inode->i_mode) && inode->i_cdev != NULL &&
		     !(mode & FMODE_PATH))) {
		cdev_put(inode->i_cdev);
	}
	fops_put(file->f_op);
	file_f_owner_release(file);
	put_file_access(file);
	dput(dentry);
	if (unlikely(mode & FMODE_NEED_UNMOUNT))
		dissolve_on_fput(mnt);
	else
		mntput(mnt);
out:
	file_free(file);
}
```

- 顺序有意为之:`eventpoll_release()` 必须最先,否则 epoll 回调可能在文件半拆解时仍被触发;`dput()` 放在最后,因为 dentry 级联释放可能牵连 inode 驱逐。
- `put_file_access()` 归还 `i_writecount`/`i_readcount`/mnt 写访问(与 `do_dentry_open()` 中 `file_get_write_access()` 对称)。

## 5. 配置与开关

| 选项 / 参数 | 位置 | 影响 |
| ----------- | ---- | ---- |
| `CONFIG_SYSCTL` + `CONFIG_PROC_FS` | `fs/file_table.c:133` | `fs.file-nr`(已分配数/空闲数为 0/上限)、`fs.file-max`(系统 `struct file` 上限,`files_maxfiles_init()` 按内存的约 10% 估算,`fs/file_table.c:658`)、`fs.nr_open`(单进程 fd 上限) |
| `RLIMIT_NOFILE` | `alloc_fd()` 的 `end` | 单进程软/硬限制 |
| `CONFIG_EPOLL` | `struct file.f_ep` | epoll 关联链表 |
| `CONFIG_SECURITY` | `struct file.f_security`、`security_file_alloc/open/free` | LSM 钩子 |
| `CONFIG_FANOTIFY_ACCESS_PERMISSIONS` | `FMODE_FSNOTIFY_*` 宏 | 决定 `FMODE_NONOTIFY_PERM` 的实际含义 |
| `CONFIG_COMPAT` | `fs/open.c` | `compat_open/openat` 不自动加 `O_LARGEFILE` |
| `CONFIG_64BIT` | `file_ref.h` | `file_ref_t` 为 `atomic64_t`,否则 `atomic_t` |
| `CONFIG_TRANSPARENT_HUGEPAGE` 等 | — | 无直接影响 |
| `O_CLOEXEC` | `alloc_fd()` → `__set_open_fd()` | `execve` 时自动关闭 |
| `O_PATH`/`O_EMPTYPATH`/`O_TMPFILE` | `do_dentry_open()`/`do_tmpfile()` | 仅路径 / tmpfile 语义 |
| `mount -o ro`、冻结 | `mnt_get_write_access()`/`sb_start_write` | 写打开失败 `-EROFS` |

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| dcache | `f_path.dentry` 持引用;`__fput()` 的 `dput()` 可能级联释放整棵空闲子树(见 [16-vfs-dentry.md](./16-vfs-dentry.md)) |
| inode | `f_inode`、`f_op = inode->i_fop`、`i_writecount`/`i_readcount`、`break_lease()`(见 [15-vfs-inode.md](./15-vfs-inode.md)) |
| 读写 | `vfs_read()`/`vfs_write()`/`vfs_readv()` 等以 `file` 为第一参数,用 `f_mode`、`f_op`、`f_pos_lock`(见 [18-vfs-read-write.md](./18-vfs-read-write.md)) |
| namei | open 的路径解析、`may_open()`、`atomic_open()`/`finish_open()` |
| mount namespace | `f_path.mnt` 持引用;`mnt_get_write_access()`;`FMODE_NEED_UNMOUNT` 与匿名挂载(`dissolve_on_fput()`) |
| 进程 | `task_struct->files` 指向 `files_struct`;`fork`/`exit`/`exec` 中的 `dup_fd()`/`exit_files()`/`do_close_on_exec()`(`fs/file.c:383`/`518`/`890`) |
| fsnotify | `fsnotify_open_perm_and_set_mode()`、`fsnotify_open()`、`fsnotify_close()`;`FMODE_NONOTIFY*` |
| epoll | `f_ep`、`eventpoll_release()` |
| 文件锁/租约 | `locks_remove_file()`、`locks_remove_posix()`、`break_lease()` |
| 字符设备 | `cdev_put()` |
| LSM | `security_file_alloc()`/`security_file_open()`/`security_file_post_open()`/`security_file_permission()`/`security_file_release()`/`security_file_free()` |
| io_uring | `fdget_raw()`、`file_ref_get()` 的无锁取引用、`f_cred`、`f_iocb_flags` |

## 7. 参考资料

- `Documentation/filesystems/vfs.rst` —— `struct file`、`file_operations`、`->flush()` 与 `->release()` 的区别。
- `Documentation/filesystems/locking.rst` —— 各 `file_operations` 回调的锁约定。
- `rust/kernel/file.rs` —— `fdget()`/`fput_light()` 借用模式的约束说明(Rust 侧注释,`fs/file.c:1178` 引用)。
- `Documentation/admin-guide/sysctl/fs.rst` —— `file-max`、`file-nr`、`nr_open`。
- 相关文档:[15-vfs-inode.md](./15-vfs-inode.md)、[16-vfs-dentry.md](./16-vfs-dentry.md)、[18-vfs-read-write.md](./18-vfs-read-write.md)、[32-vfs-namei.md](./32-vfs-namei.md)(open 之前的路径查找)、[31-vfs-superblock.md](./31-vfs-superblock.md)、[33-vfs-mount.md](./33-vfs-mount.md)(`mnt_want_write()`、`FMODE_NEED_UNMOUNT`)、[04-process.md](../process/04-process.md)(fork/exit 对 files_struct 的处理)。
