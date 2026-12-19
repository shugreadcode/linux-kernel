# 31 VFS super_block:超级块、文件系统类型与挂载钩子

> **对应源码**:`fs/super.c`、`fs/filesystems.c`、`fs/fs_context.c`、`fs/sync.c`、`fs/mount.h`、`include/linux/fs/super_types.h`、`include/linux/fs.h`、`include/linux/fs_context.h`
> **内核版本**:v7.3.9

## 1. 概述

`struct super_block` 代表**一个文件系统实例**:它持有该实例的全局参数(块大小、最大文件长度、挂载标志、时间戳粒度)、操作表 `s_op`、根 dentry `s_root`、所有 inode 的链表与 LRU,以及回写、冻结、内存回收所需的子系统状态。同一块磁盘上的文件系统被挂载两次(不同挂载点、不同选项)时通常**共享同一个 `super_block`**,只是创建两个 `struct mount`(见 [33-vfs-mount.md](./33-vfs-mount.md));`inode->i_sb`、`dentry->d_sb`、`vfsmount->mnt_sb` 都反向指回它。

VFS 的四个核心对象中,前三个分别已有文档,本篇补上最后一个:

| 对象 | 代表什么 | 本文 |
| ---- | -------- | ---- |
| `struct super_block` | **一个文件系统实例**(全局参数、操作表、inode/dentry 缓存、回写与冻结状态) | 本篇 |
| `struct inode` | 一个文件/目录的元数据 | [15-vfs-inode.md](./15-vfs-inode.md) |
| `struct dentry` | 路径分量 → inode 的映射 | [16-vfs-dentry.md](./16-vfs-dentry.md) |
| `struct file` | 一次 `open()` 建立的访问会话 | [17-vfs-file.md](./17-vfs-file.md) |

围绕 `super_block` 有四条主线:

1. **字段与引用计数**:两套引用计数 `s_active`/`s_passive`,四个生命周期位 `SB_BORN`/`SB_ACTIVE`/`SB_DYING`/`SB_DEAD`,以及把它们串起来的 `s_umount` 读写信号量;
2. **文件系统类型**:`struct file_system_type` 的注册(`register_filesystem()`)、按名查找(`get_fs_type()`)与 `fs_supers` 实例链;
3. **创建**:`fs_context` → `vfs_get_tree()` → `->get_tree()` → `sget_fc()`(查找或新建)→ `fill_super()` → `SB_BORN`;
4. **销毁**:`deactivate_super()` → `->kill_sb()` → `generic_shutdown_super()` → `SB_DYING` → `SB_DEAD` → RCU 释放。

常用入口:文件系统实现填 `struct file_system_type` 与 `->init_fs_context()`,在 `->get_tree()` 中调用 `get_tree_bdev()`/`get_tree_nodev()`/`get_tree_single()`/`get_tree_keyed()` 之一;需要遍历所有 sb 用 `iterate_supers()`;remount 走 `reconfigure_super()`;umount 最终走 `deactivate_super()`。

## 2. 关键数据结构

### 2.1 `struct super_block`

定义于 `include/linux/fs/super_types.h:142`。`s_list` 被要求放在第一位(`super_blocks` 链表用 `list_entry_is_head()` 判断遍历结束);其余字段按用途分组:

| 分组 | 字段 | 含义 | 保护 / 备注 |
| ---- | ---- | ---- | ----------- |
| 身份 | `s_list` | 全局 `super_blocks` 链表节点 | `sb_lock`(`fs/super.c:49`) |
| | `s_dev` | 设备号,块设备型 sb 的查找键;匿名 sb 用 `get_anon_bdev()` 分配的 `MKDEV(0, n)` | `sget_dev()`/`super_s_dev_test()` |
| | `s_super_dev` | 对 `s_dev` 的一个 claim,挂在 `super_dev_hash` 上,供 `for_each_dev_super()` 按设备遍历 | `super_dev_lock`;见 3.3 |
| | `s_type` | 所属 `file_system_type` | 创建后不变 |
| | `s_instances` | `s_type->fs_supers` 链表节点 | `sb_lock` |
| | `s_id[32]`、`s_uuid`、`s_sysfs_name` | 人类可读名字(可运行时改变)、UUID、`/sys/fs/<type>/` 下的句柄(不可变) | `strscpy(s->s_id, s->s_type->name)` 后可被 `setup_bdev_super()` 改成 `%pg` |
| 几何 | `s_blocksize`、`s_blocksize_bits` | 文件系统块大小 | `sb_set_blocksize()` |
| | `s_maxbytes` | 最大文件长度(`MAX_NON_LFS` 默认) | `vfs_get_tree()` 末尾 `WARN(sb->s_maxbytes < 0)` |
| | `s_time_gran`、`s_time_min`、`s_time_max` | 时间戳粒度与范围,供 `timestamp_truncate()` 夹逼 | |
| 标志 | `s_flags` | `SB_RDONLY`/`SB_SYNCHRONOUS`/`SB_NOATIME`/…(与 `MS_*` 对应的挂载选项)以及内核内部的 `SB_BORN`/`SB_ACTIVE`/`SB_DYING`/`SB_DEAD`/`SB_NOUSER`/`SB_KERNMOUNT` | 读用 `smp_load_acquire()`(`super_flags()`),写用 `super_wake()` 或 `WRITE_ONCE` |
| | `s_iflags` | 内部标志 `SB_I_*`:`SB_I_CGROUPWB`、`SB_I_NODEV`、`SB_I_STABLE_WRITES`、`SB_I_PERSB_BDI`、`SB_I_RETIRED`、`SB_I_NOIDMAP`、`SB_I_MULTIROOT`… | |
| 关联 | `s_root` | 根 dentry;**NULL 表示尚未填充或已经销毁**,是区分"新建 sb"与"已有 sb"的关键 | `generic_shutdown_super()` 后为 NULL |
| | `s_roots`、`s_roots_lock` | 额外根 dentry 链(NFS 导出、ex-mountpoint),`SB_I_MULTIROOT` | |
| | `s_op`、`dq_op`、`s_qcop`、`s_export_op`、`s_xattr`、`s_cop`、`s_vop`、`s_d_op` | 各类操作表 | 见 2.4 |
| | `s_fs_info` | 文件系统私有数据(ext4 的 `ext4_sb_info` 等) | 由 `set()` 回调或 `fill_super` 填 |
| | `s_bdev`、`s_bdev_file` | 底层块设备与其 `struct file`(`fs_bdev_file_open_by_dev()`) | `CONFIG_BLOCK` |
| | `s_bdi` | backing device info,回写线程所属;默认 `noop_backing_dev_info` | |
| | `s_mounts` | 挂载本 sb 的所有 `struct mount` 链表(`mnt_add_instance()`,`fs/namespace.c:710`) | `mount_lock` |
| | `s_user_ns` | 拥有该 sb 的 user namespace,决定 uid/gid 的解释与 `CAP_SYS_ADMIN` 归属 | 创建后不变 |
| | `s_security`、`s_fsnotify_mask`/`s_fsnotify_info` | LSM 私有数据、fsnotify sb 级 mark | |
| 缓存 | `s_inodes`、`s_inode_list_lock` | 所有 inode 链表 | 见 [15-vfs-inode.md](./15-vfs-inode.md) |
| | `s_inode_lru`、`s_dentry_lru` | 空闲 inode / dentry 的 LRU(`list_lru`) | 由 `s_shrinker` 驱动回收 |
| | `s_shrink` | per-sb shrinker `sb-<type>` | `super_cache_scan()` |
| | `s_remove_count` | `nlink == 0` 但仍被引用的 inode 数;remount-ro 前必须为 0 | |
| 回写 | `s_wb_err`、`s_min_writeback_pages`、`s_inodes_wb`、`s_inode_wblist_lock`、`s_isw_nr_in_flight` | `syncfs()` 的 errseq、回写批量阈值、等待回写完成的 inode 链表、cgroup wb 切换计数 | |
| | `s_sync_lock` | 串行化 `sync_filesystem()` | |
| 冻结 | `s_writers` | `struct sb_writers`:三级 percpu rwsem + 冻结状态 | 见 2.7 |
| 锁 | `s_umount` | **sb 主锁**(rwsem)。读者:大多数只读操作、shrinker;写者:remount、umount、冻结、`sget_fc()` 的新建路径 | `__super_lock()`/`super_unlock()` |
| | `s_vfs_rename_mutex` | 跨目录 rename 的 "Kludge" 锁,文件系统不得使用 | |
| | `s_pins` | `struct fs_pin` 链表(mount 时对 dentry 的 pin) | `group_pin_kill()` |
| 其他 | `s_max_links`、`s_d_flags`、`s_stack_depth`、`s_subtype`、`s_readonly_remount`、`s_dio_done_wq`、`s_quota_types`/`s_dquot`、`s_encoding`/`s_encoding_flags`、`s_magic` | 硬链接上限、默认 `d_flags`、栈式文件系统深度、`type.subtype`、ro 切换中、直接 I/O 完成队列、配额、大小写折叠编码、魔数 | |

> **与经典资料不同**:当前源码树把 sb 的"存在"与"活跃"拆成两个计数(`s_passive` 与 `s_active`),新增了 `SB_BORN`/`SB_DYING`/`SB_DEAD` 状态位与 `super_lock()` 等待原语,并允许一个 sb 拥有多个根 dentry(`s_roots`/`SB_I_MULTIROOT`)。旧文档里"`s_active` 归零就直接 `kfree`"的描述已不成立,见 2.2 与 3.6。

### 2.2 两套引用计数:`s_active` 与 `s_passive`

| 计数 | 类型 | 谁持有 | 归零时发生什么 |
| ---- | ---- | ------ | -------------- |
| `s_active` | `atomic_t` | **每个 `struct mount` 一份**(`setup_mnt()`,`fs/namespace.c:1237`);`sget_fc()` 新建的 sb 自带一份,随后由 `fs_context` 持有并在 `put_fs_context()` 归还;`freeze_super()` 在冻结期间额外持一份(`fs/super.c:2205`);`do_thaw_all_callback()`/`get_active_super()` 的调用者临时持一份 | `deactivate_super()` → `deactivate_locked_super()`:`shrinker_free()`、`->kill_sb()`、`kill_super_notify()`(置 `SB_DEAD`)、销毁两个 LRU、`put_super()` |
| `s_passive` | `refcount_t` | 任何只想"看一眼/等一等/走一遍"的路径:`__iterate_supers()`、`iterate_supers_type()`、`grab_super()`、`super_dev_add()`(对设备的 claim)、`super_cache_scan()` 注释所述的 shrinker 路径 | `put_super()`(`fs/super.c:412`):从 `super_blocks` 和 `fs_supers` 摘链,`WARN_ON(s_mounts)`,`call_rcu(&s->rcu, destroy_super_rcu)`,`put_filesystem(type)` |

两者分工:

- **`s_active` 决定文件系统是否"活着"**:归零即调用文件系统的 `->kill_sb()`。
- **`s_passive` 决定 `struct super_block` 这块内存是否还存在**:即使 `->kill_sb()` 已经跑完,遍历者手里的被动引用仍保证对象有效;最后一个被动引用释放时才 RCU 回收。
- 因此 `deactivate_locked_super()` 在 `->kill_sb()` 之后还要 `put_super()`,而 `super_lock()` 的注释明确写道:若在等锁期间 sb 被关闭,"`@sb->s_root` 为 NULL 且 `@sb->s_active` 为 0",此时它返回 **false** 且**不持锁**。

`sget_fc()` 返回的新建 sb:被动 1、活跃 1,并且**以写方式持有 `s_umount`**(`alloc_super()` 中的 `down_write_nested(&s->s_umount, SINGLE_DEPTH_NESTING)`,`fs/super.c:347`)。调用链 `do_new_mount_fc()` → `fc_mount()` 在 `vfs_get_tree()` 成功后 `up_write(&fc->root->d_sb->s_umount)`(`fs/namespace.c:1284`),所以 `fc_mount()` 返回时 sb 不再被锁。

### 2.3 `s_flags` 中的生命周期位

`include/linux/fs/super_types.h`:

| 位 | 含义 | 谁置位 | 谁检查 |
| -- | ---- | ------ | ------ |
| `SB_BORN`(BIT 29) | `->get_tree()` 已成功、`fc->root` 已就绪 | `vfs_get_tree()` 末尾 `super_wake(sb, SB_BORN)` | `super_lock()` 等待它;`super_trylock_shared()`、`super_cache_count()` |
| `SB_ACTIVE`(BIT 30) | `fill_super()` 已完成,root 可用 | `get_tree_super()`/`get_tree_bdev_flags()` 在 `fill_super` 成功后 | `fs_bdev_mark_dead()`/`fs_bdev_sync()` 判断 sb 是否需要处理;`generic_shutdown_super()` 清除 |
| `SB_DYING`(BIT 24) | `generic_shutdown_super()` 已执行完毕 | 同名函数 `super_wake(sb, SB_DYING)` | `super_lock()`/`super_trylock_shared()`/`grab_super()`;`sget_fc()` 的 `test()` 回调通常不检查它,但 `kill_super_notify()` 保证之后不再被复用 |
| `SB_DEAD`(BIT 21) | sb 已从 `super_blocks`/`fs_supers` 可见,不会再被 `sget_fc()` 匹配 | `kill_super_notify()` 在 `sb_lock` 下 `super_wake(sb, SB_DEAD)` | `sget_fc()` 遍历时跳过;`grab_super()` 等待它 |
| `SB_NOUSER`(BIT 31) | 不允许用户挂载 | 文件系统类型 | `do_add_mount()` → `graft_tree()` 返回 `-EINVAL` |
| `SB_KERNMOUNT`(BIT 22) | 由 `kern_mount()` 创建 | `vfs_kern_mount()` 传 `SB_KERNMOUNT` | `vfs_create_mount()` 据此给 mount 加 `MNT_INTERNAL` |

`super_wake()`(`fs/super.c:154`)用 `smp_store_release()` 置位并用 `wake_up_var(&sb->s_flags)` 唤醒 `wait_var_event()` 的等待者;`super_flags()`(`fs/super.c:88`)用 `smp_load_acquire()` 读,保证看到 `SB_BORN` 的同时也看到 `->get_tree()` 写入的所有字段。

### 2.4 `struct super_operations`

定义于 `include/linux/fs/super_types.h:83`,是文件系统与 VFS 之间最大的操作表。按生命周期排列:

| 阶段 | 回调 | 说明 |
| ---- | ---- | ---- |
| inode 分配/释放 | `alloc_inode`、`destroy_inode`/`free_inode`、`dirty_inode`、`write_inode`、`sync_inode_metadata`、`drop_inode`、`evict_inode` | 见 [15-vfs-inode.md](./15-vfs-inode.md);`alloc_super()` 先填一个全空的 `default_op`,文件系统的 `fill_super()` 再换成自己的 |
| sb 级 | `put_super`、`sync_fs`、`statfs`、`umount_begin`、`freeze_super`/`freeze_fs`、`thaw_super`/`unfreeze_fs`、`show_options`/`show_devname`/`show_path`/`show_stats`、`nr_cached_objects`/`free_cached_objects`、`remove_bdev`、`shutdown`、`report_error` | 见 3.7–3.10 |
| 配额 | `quota_read`/`quota_write`/`get_dquots`(`CONFIG_QUOTA`) | |

### 2.5 `struct file_system_type`

定义于 `include/linux/fs.h:2289`:

```c
struct file_system_type {
	const char *name;                 /* 不含 '.'(register_filesystem() 有 BUG_ON) */
	int fs_flags;                     /* FS_REQUIRES_DEV、FS_USERNS_MOUNT … */
	int (*init_fs_context)(struct fs_context *);   /* 新 mount API 的入口 */
	const struct fs_parameter_spec *parameters;    /* 参数描述,用于校验 */
	void (*kill_sb) (struct super_block *);        /* 通常填 kill_block_super/kill_anon_super */
	struct module *owner;
	struct hlist_node list;           /* file_systems 链表 */
	struct hlist_head fs_supers;      /* 该类型的所有 sb(s_instances) */
	struct lock_class_key s_lock_key, s_umount_key, s_vfs_rename_key,
	                       s_writers_key[SB_FREEZE_LEVELS];
	struct lock_class_key i_lock_key, i_mutex_key, invalidate_lock_key,
	                       i_mutex_dir_key;         /* 每种文件系统一个锁类,便于 lockdep 区分 */
};
```

常用 `fs_flags`:

| 标志 | 含义 |
| ---- | ---- |
| `FS_REQUIRES_DEV` | 需要块设备;`mount` 时必须给 source |
| `FS_HAS_SUBTYPE` | 允许 `type.subtype` 形式(fuse) |
| `FS_USERNS_MOUNT` | 允许在非初始 user namespace 中挂载(`mount_capable()` 据此选择 `capable()` 还是 `ns_capable()`) |
| `FS_USERNS_DELEGATABLE` | 允许从其他 user namespace 的 `fs_fd` 发起挂载(`sget_fc()` 开头的检查) |
| `FS_USERNS_MOUNT_RESTRICTED` | 在 userns 中只在已可见时允许挂载 |
| `FS_ALLOW_IDMAP` | 文件系统已支持 idmapped mount |
| `FS_RENAME_DOES_D_MOVE` | 文件系统自己在 rename 中调用 `d_move()` |
| `FS_POWER_FREEZE` | 睡眠/休眠时总是冻结 |
| `FS_DISALLOW_NOTIFY`/`FS_DISALLOW_NOTIFY_PERM` | 禁止 fsnotify mark / 权限事件 |

### 2.6 `struct fs_context` 与 `fs_context_operations`

`include/linux/fs_context.h:90`/`115`。`fs_context` 是 **mount/remount 的参数容器**,把"解析选项"与"作用到 sb"分开:

| 字段 | 含义 |
| ---- | ---- |
| `ops` | `fs_context_operations`:`free`、`dup`、`parse_param`、`parse_monolithic`、`get_tree`、`reconfigure` |
| `fs_type`、`fs_private`、`s_fs_info`、`sget_key` | 文件系统类型、文件系统私有上下文、提议的 `s_fs_info`、`sget_*()` 的比较键 |
| `root` | `->get_tree()` 成功后指向根 dentry(持引用,同时持一个 `s_active`) |
| `user_ns`、`net_ns`、`cred`、`log`、`security` | 挂载者环境:所属 user/net namespace、凭证、日志缓冲、LSM 选项 |
| `source` | 设备名/数据源 |
| `sb_flags`、`sb_flags_mask`、`s_iflags` | 提议的 `SB_*` 位、哪些位被修改、要 OR 进 `s_iflags` 的位 |
| `purpose` | `FS_CONTEXT_FOR_MOUNT` / `FS_CONTEXT_FOR_SUBMOUNT` / `FS_CONTEXT_FOR_RECONFIGURE` |
| `phase` | 新 API 的用户态阶段(`FS_CONTEXT_CREATING`、`FS_CONTEXT_AWAITING_MOUNT`…) |
| `global`、`oldapi`、`exclusive` | 进 `init_user_ns`;来自旧 `mount(2)`;禁止复用已有 sb(`fsconfig` 的 `exclusive`) |

创建入口:`fs_context_for_mount()`、`fs_context_for_reconfigure()`、`fs_context_for_submount()`(`fs/fs_context.c:306`/`314`/`334`),都经 `alloc_fs_context()`(`fs/fs_context.c:258`)分配并调用 `fs_type->init_fs_context(fc)`。

### 2.7 `struct sb_writers`:冻结层级

`include/linux/fs/super_types.h:53`:

```c
struct sb_writers {
	unsigned short			frozen;        /* SB_UNFROZEN…SB_FREEZE_COMPLETE */
	int				freeze_kcount; /* 内核冻结请求数 */
	int				freeze_ucount; /* 用户态冻结请求数 */
	const void			*freeze_owner;
	struct percpu_rw_semaphore	rw_sem[SB_FREEZE_LEVELS];   /* 3 级 */
};
```

`SB_FREEZE_LEVELS = SB_FREEZE_COMPLETE - 1 = 3`:`SB_FREEZE_WRITE`(写者)、`SB_FREEZE_PAGEFAULT`(缺页)、`SB_FREEZE_FS`(文件系统内部线程)。`sb_start_write()` 持第一级读锁;`freeze_super()` 逐级取写锁,所以冻结能等所有在途写完成。

## 3. 核心流程

### 3.1 文件系统类型的注册与查找

`fs/filesystems.c`:

- `register_filesystem(fs)`(`fs/filesystems.c:99`):校验 `fs->parameters`(`fs_validate_description()`)、`BUG_ON(strchr(fs->name, '.'))`、重复注册返回 `-EBUSY`,然后在 `file_systems_lock` 下 `hlist_add_tail_rcu()` 挂入 `file_systems`,并使 `/proc/filesystems` 的缓存失效(`invalidate_filesystems_string()`)。
- `unregister_filesystem()`(`fs/filesystems.c:129`):摘链后 `synchronize_rcu()`,返回后 `file_system_type` 可被释放。
- `find_filesystem()`(`fs/filesystems.c:76`)/`get_fs_type()`:RCU 遍历 `file_systems` 按名匹配;`get_fs_type()` 找不到时 `request_module("fs-%s", name)` 后再试,并 `get_filesystem()` 取模块引用。这就是 `mount -t foo` 能自动加载 `foo` 模块的来源(`MODULE_ALIAS_FS`)。

### 3.2 从 mount 请求到 `vfs_get_tree()`

以旧 API `mount(2)` 为例(新 API 的差异见 [33-vfs-mount.md](./33-vfs-mount.md) 3.9):

```mermaid
flowchart TD
    M["SYSCALL mount fs/namespace.c:4567"] --> DM["do_mount:4354<br/>user_path_at(dir, LOOKUP_FOLLOW)"]
    DM --> PM["path_mount:4275<br/>把 MS_* 拆成 sb_flags 与 mnt_flags"]
    PM --> DNM["do_new_mount:3952<br/>get_fs_type / fs_context_for_mount<br/>vfs_parse_fs_string(source, subtype)<br/>parse_monolithic_mount_data / mount_capable"]
    DNM --> DNMF["do_new_mount_fc:3919"]
    DNMF --> FCM["fc_mount:1280"]
    FCM --> VGT["vfs_get_tree:1870"]
    VGT --> GT["fc->ops->get_tree(fc)<br/>= get_tree_bdev / nodev / single / keyed"]
    GT --> SGET["sget_fc:811<br/>test() 找已有 sb,否则 alloc_super"]
    SGET -->|新建| FS["fill_super(sb, fc)<br/>文件系统读超级块、建 s_root"]
    FS --> ACT["s->s_flags |= SB_ACTIVE<br/>fc->root = dget(s->s_root)"]
    SGET -->|复用| ROOT["fc->root = dget(s->s_root)"]
    ACT --> BORN
    ROOT --> BORN["super_wake(sb, SB_BORN)<br/>security_sb_set_mnt_opts"]
    BORN --> VCM["vfs_create_mount:1260<br/>alloc_vfsmnt + setup_mnt(inc s_active)"]
    VCM --> ADD["do_add_mount:3882 → graft_tree → attach_recursive_mnt"]
```

要点:

- `path_mount()`(`fs/namespace.c:4275`)先做 `security_sb_mount()`、`may_mount()`,再把用户 flags 分成两类:**sb 级**(`SB_RDONLY|SB_SYNCHRONOUS|SB_DIRSYNC|SB_POSIXACL|SB_LAZYTIME|SB_I_VERSION`…)写入 `sb_flags`,**挂载点级**(`MNT_NOSUID|NODEV|NOEXEC|NOATIME|NODIRATIME|RELATIME|READONLY|NOSYMFOLLOW`)写入 `mnt_flags`。同一个 sb 被两个挂载共享时,`MNT_*` 可以不同而 `SB_*` 必须一致。
- `do_new_mount()`(`fs/namespace.c:3952`)处理 `FS_HAS_SUBTYPE` 的 `type.subtype`,用 `vfs_parse_fs_string(fc, "source", name)` 传入设备名,`parse_monolithic_mount_data()`(`fs/fs_context.c:515`)把 `data` 字符串交给 `fc->ops->parse_monolithic()`(默认 `generic_parse_monolithic()`,逗号分隔后逐个 `vfs_parse_fs_param()`)。
- `vfs_parse_fs_param()`(`fs/fs_context.c:113`)的优先级:`vfs_parse_sb_flag()`(标准位如 `ro`/`sync`)→ LSM → 文件系统 `->parse_param()` → 默认只接受 `source`。
- `mount_capable(fc)`(`fs/super.c:771`):`FS_USERNS_MOUNT` 时检查 `ns_capable(fc->user_ns, CAP_SYS_ADMIN)`,否则要求 `capable(CAP_SYS_ADMIN)`。
- `do_new_mount_fc()`(`fs/namespace.c:3919`):`fc_mount()` 得到 `vfsmount` 后,还要过 `security_sb_kern_mount()`、`mount_too_revealing()`(防止在 user namespace 中暴露父 namespace 隐藏的挂载)、`mnt_warn_timestamp_expiry()`,然后 `LOCK_MOUNT` 取得挂载点锁并 `do_add_mount()`。

### 3.3 `sget_fc()`:查找或新建超级块

`fs/super.c:811`。参数是一对回调:`test(sb, fc)` 判断已有 sb 是否可复用,`set(sb, fc)` 在新 sb 上写入比较键。

```text
sget_fc(fc, test, set)
  ├─ user_ns 检查:非 init_user_ns 且 fs 未声明 FS_USERNS_MOUNT|FS_USERNS_DELEGATABLE → -EPERM
retry:
  ├─ spin_lock(&sb_lock)
  │    遍历 fc->fs_type->fs_supers:跳过 SB_DEAD;test(old, fc) 命中 → share_extant_sb
  ├─ 没有预分配的 s → 解锁 alloc_super(),goto retry
  ├─ s->s_fs_info = fc->s_fs_info;set(s, fc) 失败 → destroy_unused_super(s)
  ├─ s->s_type = fc->fs_type;s->s_iflags |= fc->s_iflags;s->s_id = type->name
  ├─ list_add_tail(&s->s_list, &super_blocks);hlist_add_head(&s->s_instances, &fs_type->fs_supers)
  ├─ 解锁;super_dev_add(&s->s_super_dev, s, s->s_dev);get_filesystem(type);shrinker_register(s_shrink)
  └─ 返回 s(持 s_umount 写锁,s_active = s_passive = 1,SB_BORN 未置)
share_extant_sb:
  ├─ user_ns 不同或 fc->exclusive → -EBUSY
  ├─ grab_super(old) 失败(sb 正在死)→ goto retry
  └─ 返回 old(已持 s_umount 写锁,s_active +1)
```

几个细节:

- **为什么要 `retry`**:第一次进入时通常还没分配 `s`;先查一遍没有命中再分配,分配后重新持锁再查一次,避免两个并发挂载各建一个 sb。`alloc_super()` 在 `sb_lock` 之外睡眠。
- **`test` 回调的常见实现**:`super_s_dev_test()`(块设备,比较 `s_dev` 且排除 `SB_I_RETIRED`,`fs/super.c:1413`)、`test_bdev_super` 类似、`test_keyed_super()`(比较 `s_fs_info`,用于 nfs/cifs 等以配置为键的类型)、`test_single_super()`(恒真,整个类型只有一个 sb,如 procfs/sysfs)。
- **`grab_super()`**(`fs/super.c:604`):先取被动引用,`super_lock_excl()` 等 sb 变为 `SB_BORN` 或 `SB_DYING`;若成功锁住且 `atomic_inc_not_zero(&s_active)` 则拿到活跃引用;否则等待 `SB_DEAD` 后返回 false 让调用者重试。这解决了"一个挂载正在 umount,另一个挂载想复用它"的竞争。
- **`sget_dev()`**(`fs/super.c:1439`)把 `dev_t *` 存进 `fc->sget_key`,用 `super_s_dev_test`/`super_s_dev_set`。
- **设备哈希** `super_dev_hash`(`fs/super.c:438`):每个 sb 在创建时通过 `s_super_dev` 登记对 `s_dev` 的 claim;`fs_bdev_register()` 为"同一设备被多个 sb 使用"再增加 claim;`for_each_dev_super()` 游标遍历,被 `fs_bdev_mark_dead()`/`fs_bdev_sync()`/`fs_bdev_freeze()`/`fs_bdev_thaw()`/`user_get_super()` 使用——块层事件由此传播到所有相关 sb。

### 3.4 `->get_tree()` 的四个标准实现

文件系统的 `->get_tree()` 通常只做一件事:调用下列之一并传入自己的 `fill_super`:

| 函数 | 适用 | `test` | 新建时的额外工作 |
| ---- | ---- | ------ | ---------------- |
| `get_tree_bdev()` / `get_tree_bdev_flags()`(`fs/super.c:1840`/`1789`) | 块设备文件系统(ext4、xfs、btrfs…) | `s_dev` | `lookup_bdev(fc->source)` → `sget_dev()` → `setup_bdev_super()`(`fs_bdev_file_open_by_dev()`、RO/RW 检查、拒绝冻结中的设备、设置 `s_bdev`/`s_bdi`/`s_id`、`sb_set_blocksize()`)→ `fill_super()` |
| `get_tree_nodev()`(`1376`) | 无设备(tmpfs、ramfs、procfs…) | 无,总是新建 | `sget_fc(fc, NULL, set_anon_super_fc)` → `fill_super()` |
| `get_tree_single()`(`1384`) | 整个类型只有一个实例(sysfs、pipefs…) | `test_single_super` | 同上,但复用已有 sb |
| `get_tree_keyed()`(`1392`) | 以配置键区分实例(nfs 的 `s_fs_info`) | `test_keyed_super` | `fc->s_fs_info = key` |

四者最终都汇入 `get_tree_super()`(`fs/super.c:1347`):

```c
	sb = sget_fc(fc, test, set_anon_super_fc);
	if (IS_ERR(sb)) return PTR_ERR(sb);
	if (!sb->s_root) {                 /* 新建:填充 */
		err = fill_super(sb, fc);
		if (err) goto error;
		sb->s_flags |= SB_ACTIVE;
	}
	fc->root = dget(sb->s_root);      /* 复用:只取根 */
	return 0;
error:
	deactivate_locked_super(sb);
	return err;
```

`get_tree_bdev_flags()` 多一步:若 `s->s_root` 已存在(复用),要求 `(fc->sb_flags ^ s->s_flags) & SB_RDONLY == 0`,否则 `-EBUSY`——**不能通过再次挂载改变已有 sb 的读写状态**。

### 3.5 锁规则

| 锁 | 类型 | 保护 | 备注 |
| ---- | ---- | ---- | ---- |
| `sb_lock` | spinlock | `super_blocks`、`fs_type->fs_supers`、`s_list`/`s_instances`、`SB_DEAD` 的置位 | 不能睡眠;`sget_fc()` 分配 sb 时必须先释放 |
| `sb->s_umount` | rwsem | sb 的**存在与配置**:remount 改 `s_flags`、umount 驱逐 inode、冻结、`s_root` 的置空 | 读者:`super_trylock_shared()`(shrinker、bdev 事件)、`iterate_supers_type()`、`sync_filesystem()` 调用者;写者:`sget_fc()` 新建、`reconfigure_super()`、`deactivate_locked_super()`、`generic_shutdown_super()`、`freeze_super()`。**新 sb 创建时由 `alloc_super()` 写持有**,`fc_mount()` 释放 |
| `sb->s_inode_list_lock` | spinlock | `s_inodes` | 与 `i_lock` 的嵌套见 [15-vfs-inode.md](./15-vfs-inode.md) |
| `sb->s_roots_lock` | spinlock | `s_roots` | |
| `sb->s_sync_lock` | mutex | `sync_filesystem()` 串行化 | |
| `mount_lock` / `namespace_sem` | seqlock / rwsem | `s_mounts` 链表、挂载树 | 见 [33-vfs-mount.md](./33-vfs-mount.md) |

与挂载相关的顺序:`do_lock_mount()`(`fs/namespace.c:2860`)要求 **`inode_lock(mountpoint)` 在外、`namespace_lock()` 在内**,而 `do_remount()`(`fs/namespace.c:3519`)在 `namespace_sem` 之外单独 `down_write(&sb->s_umount)`。`reconfigure_super()` 要求调用者已持 `s_umount` 写锁。

### 3.6 生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> Nascent: sget_fc() / alloc_super()<br/>s_active=1, s_passive=1<br/>持 s_umount 写锁
    Nascent --> Born: vfs_get_tree()<br/>super_wake(SB_BORN)
    Nascent --> Dead: fill_super 失败<br/>deactivate_locked_super()
    Born --> Active: fill_super 置 SB_ACTIVE<br/>vfs_create_mount → setup_mnt()<br/>s_active++ (每个 mount 一份)
    Active --> Dying: 最后一个 s_active 归零<br/>deactivate_locked_super()<br/>→ kill_sb → generic_shutdown_super()<br/>super_wake(SB_DYING)
    Dying --> Dead: kill_super_notify()<br/>sb_lock 下 super_wake(SB_DEAD)
    Dead --> [*]: 最后一个 s_passive 归零<br/>put_super():摘链 + call_rcu(destroy_super_rcu)<br/>→ destroy_super_work():释放 s_writers 等
```

说明:

- `SB_BORN` 在 `SB_ACTIVE` 之前就置位(`vfs_get_tree()` 在 `->get_tree()` 返回后立即做),因此 `super_lock()` 的等待者看到的 sb 一定已经有 `fc->root`。
- `SB_ACTIVE` 是 `fs_bdev_mark_dead()` 等块层回调的判定依据:没有 `SB_ACTIVE` 的 sb(填充中或已关闭)不做 `sync_filesystem()`/`evict_inodes()`。
- `generic_shutdown_super()` 结束时解锁 `s_umount` 并置 `SB_DYING`,**但 `SB_DEAD` 要等 `kill_super_notify()`**——两者之间 `sget_fc()` 仍可能匹配到它,`grab_super()` 会在 `super_lock_excl()` 返回 false 后等待 `SB_DEAD`,然后 `goto retry`。

### 3.7 卸载:`deactivate_super()` → `->kill_sb()` → `generic_shutdown_super()`

`deactivate_super()`(`fs/super.c:582`):

```c
	if (!atomic_add_unless(&s->s_active, -1, 1)) {   /* 不能减到 0:先拿写锁 */
		__super_lock_excl(s);
		deactivate_locked_super(s);
	}
```

`atomic_add_unless(v, -1, 1)` 只在结果 ≥ 1 时成功;若这是最后一个活跃引用,必须先持 `s_umount` 写锁再进入 `deactivate_locked_super()`(`fs/super.c:553`):

1. `atomic_dec_and_test(&s->s_active)` 为真 → `shrinker_free(s->s_shrink)`;
2. `fs->kill_sb(s)`:块设备型是 `kill_block_super()`(`fs/super.c:1848`:`generic_shutdown_super()` → `sync_blockdev()` → `fs_bdev_file_release()`),匿名型是 `kill_anon_super()`(`fs/super.c:1312`:`generic_shutdown_super()` → `kill_super_notify()` → `free_anon_bdev()`);文件系统通常包装它们,在前后释放自己的 `s_fs_info`;
3. `kill_super_notify()`(`fs/super.c:518`):释放 `sget_fc()` 对 `s_dev` 的 claim,在 `sb_lock` 下 `super_wake(sb, SB_DEAD)`;
4. `list_lru_destroy()` 两个 LRU(可睡眠,所以放在 `put_super()` 之前);
5. `put_super()`:归还 `sget_fc()` 的被动引用;若这是最后一个,从 `super_blocks`/`fs_supers` 摘链并 `call_rcu()`。

`generic_shutdown_super()`(`fs/super.c:695`)做所有文件系统无关的关闭工作,**要求调用者持 `s_umount` 写锁,返回时已释放**:

```text
generic_shutdown_super(sb)
  if (sb->s_root)                               # 非新建失败的 sb
    fsnotify_sb_delete(sb)
    shrink_dcache_for_umount(sb)                # 丢弃 dcache 中本 sb 的 dentry(见 16)
    sync_filesystem(sb)                         # 写回脏页/inode
    sb->s_flags &= ~SB_ACTIVE
    fserror_unmount(sb); cgroup_writeback_umount(sb)
    evict_inodes(sb)                            # 回收所有 i_count == 0 的 inode(见 15)
    security_sb_delete(sb)
    销毁 s_dio_done_wq
    sop->put_super(sb)                          # 文件系统释放 s_fs_info 中与 inode 无关的部分
    fscrypt_destroy_keyring(sb)
    若 s_inodes 非空:CHECK_DATA_CORRUPTION 并把残留 inode 的 i_op/i_sb/i_mapping 置 VFS_PTR_POISON
  super_wake(sb, SB_DYING)
  super_unlock_excl(sb)                         # 释放 s_umount
  若 s_bdi 非 noop:bdi_unregister(若 SB_I_PERSB_BDI)+ bdi_put;s_bdi = noop
```

调用约束(函数注释):一旦进入 `generic_shutdown_super()`,文件系统**不得再改变属于本 sb 的 dentry 集合,也不得再改变 dentry 与 inode 的挂接**。

### 3.8 remount:`reconfigure_super()`

`fs/super.c:1036`,调用者持 `s_umount` 写锁(`do_remount()`,`fs/namespace.c:3519`):

- `fc->sb_flags_mask & ~MS_RMT_MASK` → `-EINVAL`(只允许改可在线修改的位);冻结中 → `-EBUSY`;
- `security_sb_remount()`;若要改 `SB_RDONLY`:块设备已 `bdev_read_only()` 则不能改 rw;`remount_ro`/`remount_rw` 二选一;
- `remount_ro` 时若 `s_pins` 非空,先 `group_pin_kill()` 杀掉 pin 再重新拿锁;`shrink_dcache_sb()`;非 force 时 `sb_prepare_remount_readonly()`(`fs/namespace.c:732`:遍历 `s_mounts` 对每个非只读 mount `mnt_hold_writers()`,有在途写者或 `s_remove_count` 非 0 → `-EBUSY`),然后 `sb_start_ro_state_change()`;
- `remount_rw` 时同样 `sb_start_ro_state_change()`,防止 reconfigure 期间有写入;
- `fc->ops->reconfigure(fc)`(文件系统自己改 `s_fs_info`);失败且非 force → 回滚;
- `WRITE_ONCE(sb->s_flags, (sb->s_flags & ~mask) | (fc->sb_flags & mask))`;`sb_end_ro_state_change()`;`remount_ro` 且有 `s_bdev` → `invalidate_bdev()`。

只改挂载点属性(`mount -o remount,ro` 作用于 bind mount)时不碰 sb,走 `do_reconfigure_mnt()`(`fs/namespace.c:3482`,只取 `s_umount` 读锁)。

### 3.9 全局遍历与 sync

- `iterate_supers(f, arg)`(`fs/super.c:967`)/`__iterate_supers()`(`fs/super.c:931`):在 `sb_lock` 下取下一个 sb 的被动引用并跳过 `SB_DYING`,释放 `sb_lock` 后 `super_lock(sb, excl)` 再调用回调;支持 `SUPER_ITER_EXCL`/`SUPER_ITER_UNLOCKED`/`SUPER_ITER_REVERSE`。`iterate_supers_type()`(`fs/super.c:981`)只遍历 `type->fs_supers`,持共享锁。
- `sync_filesystem(sb)`(`fs/sync.c:30`):`WARN_ON(!rwsem_is_locked(&sb->s_umount))`;只读 sb 直接返回;`writeback_inodes_sb(sb, WB_REASON_SYNC)` → `s_op->sync_fs(sb, 0)` → `sync_blockdev_nowait()` → `sync_inodes_sb()` → `s_op->sync_fs(sb, 1)` → `sync_blockdev()`:先异步提交、再等待。
- `emergency_remount()`(`fs/super.c:1151`,SysRq-u):在工作队列中**逆序**、以写锁遍历所有 sb,对非只读的块设备 sb 构造 `SB_RDONLY|SB_FORCE` 的 `fs_context` 并 `reconfigure_super()`。

### 3.10 冻结与 thaw

`freeze_super(sb, who, owner)`(`fs/super.c:2197`):`atomic_inc(&sb->s_active)` 保证冻结期间 sb 不消失;若已冻结,按 `FREEZE_MAY_NEST`/`freeze_kcount`/`freeze_ucount` 决定嵌套计数或返回 `-EBUSY`;否则按 `SB_FREEZE_WRITE` → `SB_FREEZE_PAGEFAULT` → `SB_FREEZE_FS` 逐级 `percpu_down_write()`,每级等待在途读者(`sb_wait_write()`,`fs/super.c:1975`);最后 `s_op->freeze_fs(sb)` 或 `s_op->freeze_super()`,成功后 `frozen = SB_FREEZE_COMPLETE`。`thaw_super()`(`fs/super.c:2365`)逆序解锁。块层的 `fs_bdev_freeze()`/`fs_bdev_thaw()`(`fs/super.c:1516`/`1561`)通过 `for_each_dev_super()` 对共享同一设备的所有 sb 各冻结一次。

### 3.11 per-sb shrinker

`alloc_super()` 为每个 sb 分配 `shrinker_alloc(SHRINKER_NUMA_AWARE | SHRINKER_MEMCG_AWARE, "sb-%s")`,`scan_objects = super_cache_scan`,`count_objects = super_cache_count`(`fs/super.c:181`/`238`)。

- `super_cache_scan()`:`!(sc->gfp_mask & __GFP_FS)` → `SHRINK_STOP`;`super_trylock_shared(sb)` 失败也返回 `SHRINK_STOP`(避免与 umount 竞争);按 `nr_cached_objects` + dentry LRU + inode LRU 的**比例**分配 `nr_to_scan`;**先 dentry 后 inode 再文件系统私有对象**——dcache 钉住 icache(见 [16-vfs-dentry.md](./16-vfs-dentry.md));每类至少扫 1 个。
- 函数头注释解释了为什么不取活跃引用而只 trylock:若 shrinker 持有最后一个活跃引用并在 shrinker 路径里触发 `shrinker_free()`,会在 `shrinker_mutex` 上死锁。

## 4. 关键代码走读

### 4.1 `fs/super.c:811(sget_fc)`

```c
retry:
	spin_lock(&sb_lock);
	if (test) {
		hlist_for_each_entry(old, &fc->fs_type->fs_supers, s_instances) {
			/* Only unlinked at the last passive reference. */
			if (super_flags(old, SB_DEAD))
				continue;
			if (test(old, fc))
				goto share_extant_sb;
		}
	}
	if (!s) {
		spin_unlock(&sb_lock);
		s = alloc_super(fc->fs_type, fc->sb_flags, user_ns);
		if (!s)
			return ERR_PTR(-ENOMEM);
		goto retry;
	}

	s->s_fs_info = fc->s_fs_info;
	err = set(s, fc);
	if (err) { /* ... destroy_unused_super(s) ... */ }
	VFS_WARN_ON_ONCE(!s->s_dev);
	fc->s_fs_info = NULL;
	s->s_type = fc->fs_type;
	s->s_iflags |= fc->s_iflags;
	strscpy(s->s_id, s->s_type->name, sizeof(s->s_id));
	list_add_tail(&s->s_list, &super_blocks);
	hlist_add_head(&s->s_instances, &s->s_type->fs_supers);
	spin_unlock(&sb_lock);
	scoped_guard(spinlock, &super_dev_lock)
		super_dev_add(&s->s_super_dev, s, s->s_dev);
	get_filesystem(s->s_type);
	shrinker_register(s->s_shrink);
	return s;
```

- `super_flags(old, SB_DEAD)` 用 `smp_load_acquire()` 读,与 `kill_super_notify()` 在 `sb_lock` 下的 `smp_store_release()` 配对,保证看到 `SB_DEAD` 为假时 `old` 仍挂在 `fs_supers` 上。
- `s` 在 `retry` 前已分配的情况下不会被重复分配;若第二次遍历命中了别人的 sb,`share_extant_sb` 分支会 `destroy_unused_super(s)`(它直接 `super_unlock_excl` 并同步释放,因为没有被动引用)。
- `s->s_fs_info` 在 `set()` 之前赋值,以便 `set()` 回调(如 `set_anon_super_fc()`)能读到;成功后 `fc->s_fs_info = NULL` 防止 `put_fs_context()` 重复释放。
- 返回时 `sb_lock` 已释放,但 `s_umount` 仍被写持有——这是 `vfs_get_tree()` 能安全调用 `->get_tree()` 的前提。

### 4.2 `fs/super.c:1870(vfs_get_tree)` 与 `fs/super.c:1789(get_tree_bdev_flags)`

```c
int vfs_get_tree(struct fs_context *fc)
{
	struct super_block *sb;
	int error;

	if (fc->root)
		return -EBUSY;
	error = fc->ops->get_tree(fc);          /* 文件系统入口 */
	if (error < 0)
		return error;
	if (!fc->root)
		BUG();                          /* 文件系统违约,锁状态未知 */
	sb = fc->root->d_sb;
	WARN_ON(!sb->s_bdi);
	super_wake(sb, SB_BORN);                 /* 对外可见 */
	error = security_sb_set_mnt_opts(sb, fc->security, 0, NULL);
	if (unlikely(error)) {
		fc_drop_locked(fc);             /* dput(root) + deactivate_locked_super */
		return error;
	}
	WARN((sb->s_maxbytes < 0), "%s set sb->s_maxbytes to negative value (%lld)\n",
	     fc->fs_type->name, sb->s_maxbytes);
	return 0;
}
```

- 注释说明为什么 `super_wake()` 要在 `security_sb_set_mnt_opts()` **之前**:它的屏障同时服务于 `super_cache_count()`,后者只检查 `SB_BORN` 就访问 sb 内容。
- `fc_drop_locked()`(`fs/fs_context.c:354`)用于已经持 `s_umount` 写锁的失败路径;`vfs_get_tree()` 返回错误后由 `put_fs_context()` 中的 `deactivate_super()` 处理尚未持锁的情形。

`get_tree_bdev_flags()` 的核心:

```c
	error = lookup_bdev(fc->source, &dev);          /* 路径 → dev_t */
	fc->sb_flags |= SB_NOSEC;
	s = sget_dev(fc, dev);                           /* 查找/新建 */
	if (s->s_root) {                                 /* 复用 */
		if ((fc->sb_flags ^ s->s_flags) & SB_RDONLY)
			return -EBUSY;                    /* 不改 RO/RW */
	} else {
		error = setup_bdev_super(s, fc->sb_flags, fc);  /* 打开 bdev、设 s_bdi/s_id */
		if (!error)
			error = fill_super(s, fc);
		if (error) { deactivate_locked_super(s); return error; }
		s->s_flags |= SB_ACTIVE;
	}
	fc->root = dget(s->s_root);
```

### 4.3 `fs/super.c:695(generic_shutdown_super)`

```c
	if (sb->s_root) {
		fsnotify_sb_delete(sb);
		shrink_dcache_for_umount(sb);
		sync_filesystem(sb);
		sb->s_flags &= ~SB_ACTIVE;
		fserror_unmount(sb);
		cgroup_writeback_umount(sb);
		/* Evict all inodes with zero refcount. */
		evict_inodes(sb);
		security_sb_delete(sb);
		if (sb->s_dio_done_wq) { destroy_workqueue(sb->s_dio_done_wq); sb->s_dio_done_wq = NULL; }
		if (sop->put_super)
			sop->put_super(sb);
		fscrypt_destroy_keyring(sb);
		if (CHECK_DATA_CORRUPTION(!list_empty(&sb->s_inodes), NULL, "VFS: Busy inodes after unmount of %s (%s)", ...)) {
			/* 把残留 inode 的指针毒化,让后续误用尽早崩溃 */
		}
	}
	super_wake(sb, SB_DYING);
	super_unlock_excl(sb);
	if (sb->s_bdi != &noop_backing_dev_info) {
		if (sb->s_iflags & SB_I_PERSB_BDI)
			bdi_unregister(sb->s_bdi);
		bdi_put(sb->s_bdi);
		sb->s_bdi = &noop_backing_dev_info;
	}
```

- 顺序有讲究:**先 dcache 再 sync 再 evict**:`shrink_dcache_for_umount()` 让 dentry 放掉对 inode 的引用,`sync_filesystem()` 趁 inode 还在把脏数据写回,`evict_inodes()` 回收引用归零的 inode;`put_super()` 放在最后,因为文件系统释放 `s_fs_info` 时 `evict_inode()` 可能还要用它。
- `sb->s_root` 为 NULL 表示 `sget_fc()` 创建后 `fill_super()` 失败的 sb,此时直接置 `SB_DYING`。

### 4.4 `fs/super.c:553(deactivate_locked_super)` 与 `fs/super.c:582(deactivate_super)`

```c
void deactivate_locked_super(struct super_block *s)
{
	struct file_system_type *fs = s->s_type;
	if (atomic_dec_and_test(&s->s_active)) {       /* 最后一个活跃引用 */
		shrinker_free(s->s_shrink);
		fs->kill_sb(s);
		kill_super_notify(s);
		list_lru_destroy(&s->s_dentry_lru);
		list_lru_destroy(&s->s_inode_lru);
		put_super(s);                          /* 归还 sget_fc() 的被动引用 */
	} else {
		super_unlock_excl(s);
	}
}

void deactivate_super(struct super_block *s)
{
	if (!atomic_add_unless(&s->s_active, -1, 1)) { /* 会归零:先拿写锁 */
		__super_lock_excl(s);
		deactivate_locked_super(s);
	}
}
```

- `deactivate_super()` 的 `atomic_add_unless` 只在计数仍 ≥ 1 时完成递减;否则必须持锁进入慢路径,保证 `->kill_sb()` 与 `super_lock()` 的读者互斥。
- `deactivate_locked_super()` 无论哪个分支返回时都不持 `s_umount`(`kill_sb` → `generic_shutdown_super()` 内部解锁;否则显式解锁)。
- `WARN_ON(s->s_mounts)` 在 `put_super()` 中:最后一个被动引用消失时必须没有任何 `struct mount` 还指着它——`cleanup_mnt()` 先 `deactivate_super()` 再 `mnt_free_id()`,顺序正确时该断言不会触发。

## 5. 配置与开关

| 选项 | 影响 |
| ---- | ---- |
| `CONFIG_BLOCK` | 决定 `get_tree_bdev()`、`setup_bdev_super()`、`kill_block_super()`、`s_bdev` 相关路径是否存在;关闭后只有匿名 sb |
| `CONFIG_USER_NS` | `FS_USERNS_MOUNT`/`FS_USERNS_DELEGATABLE`/`s_user_ns`、`mount_capable()` 的 user namespace 分支 |
| `CONFIG_SECURITY` | `s_security`、`security_sb_alloc()`/`security_sb_free()`、`security_sb_set_mnt_opts()` |
| `CONFIG_FSNOTIFY` | `s_fsnotify_mask`/`s_fsnotify_info`,`fsnotify_sb_delete()` |
| `CONFIG_FS_POSIX_ACL` | `SB_POSIXACL` 的意义、`inode` 的 ACL 缓存(见 [32-vfs-namei.md](./32-vfs-namei.md) 3.8) |
| `CONFIG_UNICODE` | `s_encoding`/`s_encoding_flags`、大小写折叠 d_op |
| `CONFIG_FS_ENCRYPTION` / `CONFIG_FS_VERITY` | `s_cop`/`s_master_keys`、`s_vop`、`fscrypt_destroy_keyring()` |
| `CONFIG_QUOTA` | `s_dquot`、`quota_read`/`quota_write` |
| `CONFIG_CGROUP_WRITEBACK` | `SB_I_CGROUPWB`、`s_isw_nr_in_flight`、`cgroup_writeback_umount()` |
| `CONFIG_SYSCTL` | `/proc/sys/fs/suid_dumpable`、`protected_*` 等与 namei 相关的开关;`/proc/sys/fs/mount-max` 见 [33-vfs-mount.md](./33-vfs-mount.md) |
| 启动参数 `mhash_entries=`/`mphash_entries=` | 挂载哈希表与挂载点哈希表的桶数(`fs/namespace.c:50`/`57`) |

用户可见接口:`/proc/filesystems`(`filesystems_proc_show()`,`fs/filesystems.c:350`,列出已注册类型及 `nodev` 标记);`/sys/fs/<type>/<s_sysfs_name>/`(由各文件系统通过 `fs_kobj` 自行创建,`fs_kobj` 在 `mnt_init()` 中建立)。

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| inode / dentry 缓存 | `s_inodes`、`s_inode_lru`、`s_dentry_lru`、`s_shrink`;`generic_shutdown_super()` 的 `shrink_dcache_for_umount()`/`evict_inodes()`(见 [15-vfs-inode.md](./15-vfs-inode.md)、[16-vfs-dentry.md](./16-vfs-dentry.md)) |
| 挂载树 | 每个 `struct mount` 持一个 `s_active`;`s_mounts` 链表用于 `sb_prepare_remount_readonly()` 遍历写者(见 [33-vfs-mount.md](./33-vfs-mount.md)) |
| 路径查找 | `s_roots`/`SB_I_MULTIROOT` 影响 `path_connected()`;`s_d_flags`/`__s_d_op` 决定新 dentry 的默认 `d_op`;`SB_RDONLY`/`SB_NOSUID` 等在权限与打开路径中被检查(见 [32-vfs-namei.md](./32-vfs-namei.md)) |
| 回写 | `s_bdi`、`s_wb_err`、`s_inodes_wb`、`sync_filesystem()`(见 [15-vfs-inode.md](./15-vfs-inode.md) 3.8、[18-vfs-read-write.md](./18-vfs-read-write.md)) |
| 块层 | `fs_bdev_file_open_by_dev()`/`fs_bdev_file_release()`、`blk_holder_ops fs_holder_ops`(`mark_dead`/`sync`/`freeze`/`thaw` → `fs_bdev_*()`)、`super_dev_hash` |
| fsnotify / LSM / audit | `fsnotify_sb_delete()`、`security_sb_*()`、`s_security` |
| user namespace | `s_user_ns` 决定 `ns_capable()` 的归属、`FS_USERNS_MOUNT` 与 `mount_too_revealing()` |
| 电源管理 | `filesystems_freeze()`/`filesystems_thaw()`(`fs/super.c:1234`/`1262`)在 suspend 前冻结 `FS_POWER_FREEZE` 或全部文件系统 |

## 7. 参考资料

- `Documentation/filesystems/vfs.rst`:VFS 概述与 `struct super_block`/`super_operations` 说明。
- `Documentation/filesystems/mount_api.rst`:`fs_context` 新挂载 API 的设计。
- `Documentation/filesystems/porting.rst`:文件系统向新 API 迁移(改用 `->init_fs_context()`/`get_tree_bdev()`)的说明。
- `Documentation/filesystems/locking.rst`:各操作表的锁定规则。
- 相关文档:[15-vfs-inode.md](./15-vfs-inode.md)(inode 缓存与驱逐)、[16-vfs-dentry.md](./16-vfs-dentry.md)(dcache 与 umount 时的收缩)、[32-vfs-namei.md](./32-vfs-namei.md)(路径查找)、[33-vfs-mount.md](./33-vfs-mount.md)(挂载树、mount/umount 系统调用)、[18-vfs-read-write.md](./18-vfs-read-write.md)(回写与 `fsync`)。
