# 07 XFS

> **对应源码**:`fs/xfs/xfs_super.c`、`fs/xfs/xfs_file.c`、`fs/xfs/xfs_aops.c`、`fs/xfs/xfs_iomap.c`、`fs/xfs/xfs_trans.c`、`fs/xfs/xfs_mount.h`、`fs/xfs/xfs_inode.h`、`fs/xfs/xfs_buf.h`、`fs/xfs/libxfs/`
> **内核版本**:v7.3.9

## 1. 概述

XFS 是高性能 64 位日志文件系统:把卷划分为多个 allocation group(AG),每个 AG 有自己的空闲空间 B+tree 与 inode 分配器,天然支持大卷与并行;文件数据用 BMBT(B+tree extent)管理,支持延迟分配、reflink(CoW)、DAX、实时子卷(rt)、配额、在线 scrub/repair。XFS 的写路径大量基于 iomap 框架:缓冲写经 `iomap_file_buffered_write()`,回写经 `iomap_writepages()`,由 `xfs_map_blocks()` 提供区间映射。元数据变更由 `xfs_trans_t` 事务与日志(`xfs_log`)保证。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct xfs_mount` | `fs/xfs/xfs_mount.h:154` | 挂载实例:`m_super`、`m_agcount`/`m_sb`、`m_log`、`m_perag`(per-AG 树)、`m_trans`、特性位 |
| `struct xfs_inode` | `fs/xfs/xfs_inode.h:25` | inode 私有:`i_df`(数据 fork 的 extent 列表)、`i_cowfp`、`i_lock`、`i_flags`、`i_mount` |
| `struct xfs_trans` | `fs/xfs/xfs_trans.h:125` | 事务:`t_items`(日志项)、`t_flags`、日志预留 `t_log_res`、`t_dfops`(deferred ops) |
| `struct xfs_buftarg` | `fs/xfs/xfs_buf.h:81` | 日志/元数据缓冲目标(设备或内存) |
| `struct iomap` | `include/linux/iomap.h:130` | XFS 与 iomap 层交换的区间映射 |

## 3. 核心流程

### 3.1 挂载

```text
mount(2) → xfs_fs_get_tree()        fs/xfs/xfs_super.c:2031
  └─ get_tree_bdev(fc, xfs_fs_fill_super)   fs/xfs/xfs_super.c:2034
       └─ xfs_fs_fill_super()       fs/xfs/xfs_super.c:1702
            ├─ xfs_setup_devices()/读 AG 头与超级块
            ├─ xfs_log_mount()      初始化并恢复日志
            ├─ xfs_mountfs()        建立 per-AG、root inode
            └─ 失败路径 xfs_fs_put_super()
```

`xfs_fs_fill_super()` 负责把 `xfs_mount` 与 VFS superblock 关联,设置 `s_op`、`s_export_op` 等;日志恢复在 `xfs_log_mount()` 中完成。

### 3.2 写路径

```text
write(2)
  └─ xfs_file_write_iter()          fs/xfs/xfs_file.c:1160
       ├─ DAX: xfs_file_dax_write()
       ├─ O_DIRECT: xfs_file_dio_write()
       └─ 缓冲: xfs_file_buffered_write()  fs/xfs/xfs_file.c:1033
            └─ iomap_file_buffered_write(iocb, from,
                    &xfs_buffered_write_iomap_ops,    fs/xfs/xfs_iomap.c:2202
                    &xfs_iomap_write_ops, ...)
                 └─ iomap_write_begin()/iomap_write_end()
                      └─ xfs_iomap_begin → 读取/分配 extent
```

回写:

```text
writeback → xfs_vm_writepages()     fs/xfs/xfs_aops.c:513
  └─ iomap_writepages()             fs/iomap/buffered-io.c:2072
       └─ xfs_map_blocks()          fs/xfs/xfs_aops.c:159
            ├─ 检查 CoW fork 是否覆盖
            ├─ xfs_ilock(XFS_ILOCK_SHARED) 查 extent
            └─ 必要时 xfs_iomap_write_unwritten()  fs/xfs/xfs_iomap.c:621
       └─ iomap_add_to_ioend()      fs/iomap/ioend.c:213 → bio
```

`xfs_map_blocks()` 使用 `wpc->iomap` 缓存上次映射,并用 `if_seq` 验证缓存是否仍然有效;CoW 覆盖时优先走 COW fork。

### 3.3 事务与日志

- `xfs_trans_alloc()`(`fs/xfs/xfs_trans.c:234`):分配事务并预留日志空间(`t_log_res`)。
- `xfs_trans_commit()`(`fs/xfs/xfs_trans.c:909`):先 `xfs_defer_finish_noroll()` 处理延迟操作(如 extent free/attr),再 `__xfs_trans_commit()` 写日志项;失败则 `xfs_trans_cancel()`。
- 延迟操作机制:`xfs_defer_finish_noroll()` 的声明在 `fs/xfs/libxfs/xfs_defer.h:42`,把跨事务的 extent 清理等推迟到提交时执行。

### 3.4 读与特殊路径

- `xfs_file_read_iter()`(`fs/xfs/xfs_file.c:311`):DAX/DIO/缓冲三路。
- DAX 回写:`xfs_dax_writepages()`(`fs/xfs/xfs_aops.c:549`)。
- zoned 设备:`xfs_file_buffered_write_zoned()`(`fs/xfs/xfs_file.c:1098`)。

## 4. 关键代码走读

### 4.1 `fs/xfs/xfs_file.c:1160(xfs_file_write_iter)`

```c
	if (IS_DAX(inode))
		return xfs_file_dax_write(iocb, from);

	if (iocb->ki_flags & IOCB_DIRECT) {
		/*
		 * Allow a directio write to fall back to a buffered
		 * write *only* in the case that we're doing a reflink
		 * CoW.  In all other directio scenarios we do not
		 * allow an operation to fall back to buffered mode.
		 */
		ret = xfs_file_dio_write(iocb, from);
		if (ret != -ENOTBLK)
			return ret;
	}

	if (xfs_is_zoned_inode(ip))
		return xfs_file_buffered_write_zoned(iocb, from);
	return xfs_file_buffered_write(iocb, from);
```

要点:DIO 只在 reflink CoW 场景允许回退到缓冲写(`-ENOTBLK`),其余情况严格保持 O_DIRECT 语义;zoned 设备走独立的 zone 对齐路径。

### 4.2 `fs/xfs/xfs_aops.c:159(xfs_map_blocks)` 映射检查

```c
	if (xfs_imap_valid(wpc, ip, offset))
		return 0;

	/*
	 * If we don't have a valid map, now it's time to get a new one for this
	 * offset.  This will convert delayed allocations (including COW ones)
	 * into real extents.  If we return without a valid map, it means we
	 * landed in a hole and we skip the block.
	 */
retry:
	cow_fsb = NULLFILEOFF;
	whichfork = XFS_DATA_FORK;
	xfs_ilock(ip, XFS_ILOCK_SHARED);
	/* ... 先查 COW fork,再查 data fork ... */
```

要点:回写路径先复用上次 `wpc->iomap`;失效时才加 ILOCK 重新查询,延迟分配的 extent 在此转换为真实分配。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_XFS_FS` | 编译 XFS |
| `CONFIG_XFS_QUOTA` | 配额 |
| `CONFIG_XFS_POSIX_ACL` | ACL |
| `CONFIG_XFS_ONLINE_SCRUB` / `CONFIG_XFS_ONLINE_REPAIR` | 在线检查/修复(`fs/xfs/scrub/`) |
| `CONFIG_XFS_DEBUG` / `CONFIG_XFS_ASSERT` | 调试断言 |

挂载选项(`norecovery`、`nouuid`、`allocsize`、`inode64`、`reflink`、`bigtime` 等)在 `xfs_fs_context` 参数表中解析。

## 6. 与其他模块的交互

- **iomap**:核心映射框架,见 [12-fs-netfs-iomap.md](./12-fs-netfs-iomap.md)。
- **DAX**:`fs/dax.c`,见 `CONFIG_FS_DAX`。
- **exportfs**:`fs/xfs/xfs_export.c` 支持 NFS 导出。
- **quota**:`fs/xfs/xfs_dquot.c`、`fs/xfs/xfs_qm_syscalls.c`,见 [13-fs-quota.md](./13-fs-quota.md)。
- **块层**:日志与数据 bio 最终进入 `block/`。

## 7. 参考资料

- `Documentation/filesystems/xfs/`
- `fs/xfs/DesignData/` 中的设计文档
