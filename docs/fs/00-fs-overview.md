# 00 fs/ 文件系统子系统整体架构

> **对应源码**:`fs/`(目录整体)、`fs/filesystems.c`、`fs/super.c`、`fs/libfs.c`、`fs/Makefile`、`fs/Kconfig`
> **内核版本**:v7.3.9

## 1. 概述

`fs/` 是内核文件系统子系统的源码目录,内容可以分成三类:

1. **VFS 核心实现**:`fs/open.c`、`fs/read_write.c`、`fs/namei.c`、`fs/dcache.c`、`fs/inode.c`、`fs/super.c`、`fs/namespace.c` 等根目录文件,实现与具体文件系统无关的抽象层。这部分已在 [`docs/vfs/`](../vfs/) 系列文档中逐对象剖析。
2. **跨文件系统的共享基础设施**:`fs/iomap/`(基于区间映射的 I/O 框架)、`fs/netfs/`(网络文件系统读写/缓存辅助)、`fs/jbd2/`(通用日志层)、`fs/buffer.c`(buffer_head 块映射)、`fs/dax.c`(DAX)、`fs/quota/`(配额)、`fs/notify/`(inotify/fanotify)、`fs/unicode/`、`fs/verity/`、`fs/crypto/`、`fs/nls/`、`fs/exportfs/` 等。
3. **具体文件系统实现**:60 余个目录,覆盖本地文件系统(ext4、XFS、Btrfs、F2FS、FAT/exFAT/NTFS3、UBIFS/JFFS2、erofs/squashfs 等)、伪文件系统(proc、sysfs、debugfs、tracefs、configfs、pstore 等)、网络/分布式文件系统(NFS、Ceph、AFS、9p、SMB、GFS2/OCFS2)以及联合/堆叠文件系统(overlayfs、ecryptfs、FUSE)。

所有文件系统通过同一套接口接入内核:实现 `struct file_system_type` 并调用 `register_filesystem()`,挂载时由 `vfs_get_tree()` → `fc->ops->get_tree()` 创建或复用 superblock,再由 VFS 完成 dentry/inode/file 的组织。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct file_system_type` | `include/linux/fs.h:2289` | 文件系统在内核中的"身份证":名字、挂载/卸载回调、`fs_flags` |
| `struct super_block` | `include/linux/fs/super_types.h:142` | 一个已挂载文件系统实例的根 |
| `struct inode` | `include/linux/fs.h:762` | 文件系统对象,承载权限、大小、`address_space` |
| `struct dentry` | `include/linux/dcache.h:93` | 目录项,组成 dcache 与挂载树 |
| `struct file` | `include/linux/fs.h:1257` | 打开的文件实例,指向 `file_operations` |
| `struct file_operations` | `include/linux/fs.h:1921` | 文件级操作表(`read_iter`/`write_iter`/`open`/`fsync` …) |
| `struct iomap` / `struct iomap_ops` | `include/linux/iomap.h:130`、`include/linux/iomap.h:242` | "文件区间 → 磁盘映射"抽象,见 [12-fs-netfs-iomap.md](./12-fs-netfs-iomap.md) |
| `struct netfs_request_ops` | `include/linux/netfs.h:290` | 网络文件系统向 netfs 提供的回调表 |

## 3. 核心流程

### 3.1 分层关系

```mermaid
flowchart TD
    A["用户态 mount(2) / fsopen+fsmount+move_mount"] --> B["VFS: fs/super.c fs/namespace.c fs/fs_context.c"]
    B --> C{"fc->ops->get_tree"}
    C -->|块设备| D["get_tree_bdev fs/super.c:1840"]
    C -->|伪文件系统| E["init_pseudo fs/libfs.c:698"]
    D --> F["具体文件系统 fill_super"]
    E --> F
    F --> G["ext4 / xfs / btrfs / f2fs / overlayfs / fuse / nfs ..."]
    G --> H["address_space_operations / file_operations"]
    H --> I["页缓存 mm/filemap.c"]
    H --> J["共享层: fs/iomap fs/netfs fs/jbd2 fs/buffer.c fs/dax.c"]
    I --> K[submit_bio]
    J --> K
    K --> L["块层 block/"]
```

### 3.2 文件系统注册与查找

- `fs/filesystems.c:99(register_filesystem)`:校验参数描述、拒绝名字中含 `.`、查重后用 `hlist_add_tail_rcu()` 挂入全局 `file_systems` 链表。
- `fs/filesystems.c:129(unregister_filesystem)`:从链表摘除并 `synchronize_rcu()`。
- `fs/filesystems.c:393(get_fs_type)`:先按名字在链表中查找(`find_filesystem()`,`fs/filesystems.c:76`),未命中时尝试 `request_module()` 加载 `fs-<name>` 模块后重试,并对命中的 `file_system_type` 取模块引用。

### 3.3 挂载:从 `file_system_type` 到 superblock

1. `vfs_get_tree()`(`fs/super.c:1870`)检查 `fc->root` 未设置后调用 `fc->ops->get_tree()`。
2. 块设备文件系统通常使用 `get_tree_bdev()`(`fs/super.c:1840`,内部转调 `get_tree_bdev_flags()`):打开块设备 → `sget_fc()` 查找或新建 superblock → 调用文件系统的 `fill_super` 回调。
3. 伪文件系统使用 `init_pseudo()`(`fs/libfs.c:698`)/`pseudo_fs_fill_super()`(`fs/libfs.c:646`),或 `get_tree_nodev()`(`fs/super.c:1376`)。
4. 各具体文件系统的 `get_tree` 回调示例:`fs/ext4/super.c:5903(ext4_get_tree)`、`fs/xfs/xfs_super.c:2031(xfs_fs_get_tree)`、`fs/btrfs/super.c:2142(btrfs_get_tree)`、`fs/f2fs/super.c:5688(f2fs_get_tree)`、`fs/fuse/inode.c:1853(fuse_get_tree)`、`fs/overlayfs/super.c:1637(ovl_fs_type)`。

### 3.4 初始化顺序

```text
start_kernel()
  ├─ vfs_caches_init_early()      init/main.c:1059
  ├─ ... (内存、调度、中断等初始化) ...
  └─ vfs_caches_init()            init/main.c:1185
       ├─ dcache_init()           fs/dcache.c:3518
       ├─ inode_init()            fs/inode.c:2674
       ├─ files_init()            fs/file_table.c:633
       └─ mnt_init()              fs/namespace.c:6505
            └─ ... 挂载 rootfs ...
```

各子系统的 initcall 级别示例(数值越小越早):

- `core_initcall`:`fs/binfmt_elf.c:2139(init_elf_binfmt)`、`fs/binfmt_script.c:156(init_script_binfmt)`、`fs/binfmt_misc.c:1691(init_misc_binfmt)`。
- `fs_initcall`:`fs/eventpoll.c:3045(eventpoll_init)`、`fs/pipe.c:1635(init_pipe_fs)`、`fs/coredump.c:1552(init_fs_coredump_sysctls)`、`fs/anon_inodes.c:357(anon_inode_init)`。
- `__initcall`:`fs/aio.c:358(aio_setup)`。
- `late_initcall`:`fs/binfmt_misc_bpf.c:463(bm_bpf_struct_ops_init)`。

## 4. 关键代码走读

### 4.1 `fs/filesystems.c:99(register_filesystem)`

```c
int register_filesystem(struct file_system_type *fs)
{
	if (fs->parameters &&
	    !fs_validate_description(fs->name, fs->parameters))
		return -EINVAL;

	BUG_ON(strchr(fs->name, '.'));
	if (!hlist_unhashed_lockless(&fs->list))
		return -EBUSY;

	guard(spinlock)(&file_systems_lock);
	if (find_filesystem(fs->name, strlen(fs->name)))
		return -EBUSY;
	hlist_add_tail_rcu(&fs->list, &file_systems);
	invalidate_filesystems_string();
	return 0;
}
```

要点:名字中不允许出现 `.`(避免与 sysfs/proc 的转义规则冲突);重复注册返回 `-EBUSY`;链表用 RCU 原语插入,读取侧可无锁遍历;`invalidate_filesystems_string()` 让 `/proc/filesystems` 的缓存字符串失效。

### 4.2 `fs/super.c:1840(get_tree_bdev)`

```c
int get_tree_bdev(struct fs_context *fc,
		int (*fill_super)(struct super_block *,
				  struct fs_context *))
{
	return get_tree_bdev_flags(fc, fill_super, 0);
}
```

要点:这是绝大多数磁盘文件系统的挂载入口。`get_tree_bdev_flags()` 负责解析 `fc->source` 打开块设备、`sget_fc()` 查找/创建 superblock、调用 `fill_super`,失败路径负责释放块设备引用。ext4/XFS/Btrfs/F2FS 的 `get_tree` 都走这条辅助路径。

## 5. 配置与开关

| Kconfig | 位置 | 影响 |
| ------- | ---- | ---- |
| `CONFIG_FS_IOMAP` | `fs/Kconfig:18` | 启用 `fs/iomap/`,XFS/GFS2 等依赖 |
| `CONFIG_FS_STACK` | `fs/Kconfig:22` | `fs/backing-file.c`,overlayfs 等堆叠文件系统使用 |
| `CONFIG_BUFFER_HEAD` | `fs/Kconfig:25` | `fs/buffer.c`、`fs/mpage.c`,传统 buffer_head 路径 |
| `CONFIG_LEGACY_DIRECT_IO` | `fs/Kconfig:29` | `fs/direct-io.c` 旧式直接 I/O |
| `CONFIG_FS_DAX` | `fs/Kconfig:58` | `fs/dax.c`,持久内存 DAX 支持 |
| `CONFIG_FS_POSIX_ACL` | `fs/Kconfig:102` | `fs/posix_acl.c` |
| `CONFIG_FILE_LOCKING` | `fs/Kconfig:114` | `fs/locks.c` |
| `CONFIG_NETFS_SUPPORT` | `fs/netfs/Kconfig:3` | `fs/netfs/` |
| `CONFIG_MISC_FILESYSTEMS` | `fs/Kconfig:295` | 杂项文件系统菜单 |
| `CONFIG_NETWORK_FILESYSTEMS` | `fs/Kconfig` 中 `menuconfig NETWORK_FILESYSTEMS` | NFS/Ceph/9p 等菜单 |

另外 `fs/Makefile` 中有一条历史注释:ext4 必须排在 ext2 之前,否则干净的 ext3 根文件系统可能被 ext2 驱动挂载(它不认识日志)。

## 6. 与其他模块的交互

- **内存管理**:页缓存(`mm/filemap.c`)、回写(`mm/page-writeback.c`)、folio 是所有缓存文件系统的公共底座,见 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md)。
- **块层**:最终 I/O 通过 `submit_bio()` 进入 `block/`;buffer_head 文件系统经 `fs/buffer.c`。
- **VFS 文档**:[../vfs/31-vfs-superblock.md](../vfs/31-vfs-superblock.md)、[../vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md)。
- **设备模型**:`fs/sysfs/`、`fs/char_dev.c` 与 [../driver/25-sysfs.md](../driver/25-sysfs.md)、[../driver/30-chardev.md](../driver/30-chardev.md)。
- **网络**:NFS/Ceph/9p 依赖 `net/` 的 socket 与 RPC 层,见 [../net/00-net-overview.md](../net/00-net-overview.md)。

## 7. 参考资料

- `Documentation/filesystems/`(各文件系统文档)
- `Documentation/filesystems/vfs.rst`
- 本目录其他文档:[01-fs-exec-binfmt.md](./01-fs-exec-binfmt.md) … [15-fs-misc-filesystems.md](./15-fs-misc-filesystems.md)
