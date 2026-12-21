# 08 Btrfs

> **对应源码**:`fs/btrfs/disk-io.c`、`fs/btrfs/super.c`、`fs/btrfs/ctree.c`、`fs/btrfs/file.c`、`fs/btrfs/inode.c`、`fs/btrfs/extent_io.c`、`fs/btrfs/transaction.c`、`fs/btrfs/volumes.c`、`fs/btrfs/bio.c`、`fs/btrfs/fs.h`、`fs/btrfs/ctree.h`、`fs/btrfs/btrfs_inode.h`、`fs/btrfs/transaction.h`
> **内核版本**:v7.3.9

## 1. 概述

Btrfs 是写时复制(CoW)的通用文件系统:所有元数据组织在多棵 B+tree 中(extent tree、root tree、chunk tree、checksum tree、free space tree 等),数据与元数据块在修改前先复制到新位置,旧块在事务提交后由 cleaner 回收。它原生支持多设备(striping/mirror/raid)、子卷与快照、压缩、校验和、reflink、在线平衡(balance)与 scrub。挂载时 `open_ctree()` 读取 chunk tree 建立设备→逻辑地址映射,再读取各棵树的根。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct btrfs_fs_info` | `fs/btrfs/fs.h:503` | 全局实例:`fs_devices`、`chunk_root`、`tree_root`、`extent_root`、`running_transaction`、`generation`、空间信息 `space_info` |
| `struct btrfs_root` | `fs/btrfs/ctree.h:172` | 一棵树的根:`node`/`commit_root`、`root_key`、`fs_info`、`state`(SHAREABLE/TRACK_DIRTY 等) |
| `struct btrfs_inode` | `fs/btrfs/btrfs_inode.h:133` | inode 私有:`root`、`io_tree`、`extent_tree`、`delalloc` 计数、`lock`、`flags`、`disk_i_size` |
| `struct btrfs_trans_handle` | `fs/btrfs/transaction.h:152` | 事务句柄:`transaction`、`transid`、`bytes_reserved`、`delayed_ref` 相关 |
| `struct extent_buffer` | `fs/btrfs/extent_io.h:85` | 树节点的内存表示(一个块大小的页数组) |
| `struct btrfs_key` | `include/uapi/linux/btrfs_tree.h:479` | 磁盘键:`objectid`、`type`、`offset`,所有树项按它排序 |

## 3. 核心流程

### 3.1 挂载

```text
mount(2) → btrfs_get_tree()             fs/btrfs/super.c:2142
  └─ btrfs_get_tree_subvol()            fs/btrfs/super.c:2065
       └─ btrfs_get_tree_super()        fs/btrfs/super.c:1865
            └─ open_ctree()             fs/btrfs/disk-io.c:3394
                 ├─ 读取 sys chunk array、建立设备映射
                 ├─ 读取 chunk tree / root tree / extent tree 等根
                 ├─ 日志树重放(log tree replay)
                 └─ btrfs_fill_super()  fs/btrfs/super.c:949
```

`open_ctree()` 失败路径会撤销设备与内存结构;成功后 `btrfs_fill_super()` 把 `btrfs_super_block` 接到 VFS。

### 3.2 CoW 写路径

```text
write(2)
  └─ btrfs_file_write_iter()            fs/btrfs/file.c:1445
       └─ btrfs_buffered_write()        fs/btrfs/file.c:1318
            ├─ btrfs_inode_lock()
            ├─ generic_write_checks()/btrfs_write_check()
            └─ copy_one_range()          逐段写入页缓存,预留 delalloc 空间
... 回写:
btrfs_writepages()                      fs/btrfs/extent_io.c:2960
  └─ extent_write_cache_pages()      遍历脏 folio,按 extent map 拆分 bio
       └─ btrfs_submit_bio()            fs/btrfs/bio.c:542
            ├─ btrfs_map_block()        fs/btrfs/volumes.c:7272
            └─ btrfs_lookup_bio_sums()  fs/btrfs/file-item.c:348
```

元数据修改:

```text
btrfs_start_transaction()               fs/btrfs/transaction.c:841
  └─ btrfs_search_slot()                fs/btrfs/ctree.c:1994
       └─ btrfs_cow_block()             fs/btrfs/ctree.c:648
            ├─ should_cow_block()       判断是否需要复制
            └─ btrfs_force_cow_block()  分配新块、复制、更新父指针
  └─ btrfs_mark_buffer_dirty() → 记入事务
btrfs_commit_transaction()              fs/btrfs/transaction.c:2239
```

`btrfs_cow_block()` 要求必须在运行事务中,且事务 generation 与 fs_info 一致;树块 CoW 时会更新 delayed refs(引用计数变化),提交时统一写入 extent tree。

### 3.3 读路径与数据完整性

- 读:`btrfs_do_readpage()`(`fs/btrfs/extent_io.c:1053`)根据 extent map 拆分 bio,支持压缩与镜像。
- 校验和:写数据时计算 CRC32C(或 xxhash/sha),存入 checksum tree;读时 `btrfs_lookup_bio_sums()` 取出校验。
- 失效/截断:`btrfs_invalidate_folio()`(`fs/btrfs/inode.c:7636`)、`btrfs_truncate()`(`fs/btrfs/inode.c:7801`)。
- 空间管理:`btrfs_init_space_info()`(`fs/btrfs/space-info.c:336`)按 data/metadata/system 分类维护空间。

### 3.4 子卷/快照

每个子卷有独立的 `btrfs_root` 与 root tree;快照通过 CoW root tree 实现,`btrfs_insert_root()`(`fs/btrfs/root-tree.c:203`)/`btrfs_update_root()`(`fs/btrfs/root-tree.c:128`)维护 root tree 中的根项。

## 4. 关键代码走读

### 4.1 `fs/btrfs/ctree.c:648(btrfs_cow_block)` 校验

```c
	/*
	 * COWing must happen through a running transaction, which always
	 * matches the current fs generation (it's a transaction with a state
	 * less than TRANS_STATE_UNBLOCKED). If it doesn't, then turn the fs
	 * into error state to prevent the commit of any transaction.
	 */
	if (unlikely(trans->transaction != fs_info->running_transaction ||
		     trans->transid != fs_info->generation)) {
		btrfs_abort_transaction(trans, -EUCLEAN);
		/* ... */
		return -EUCLEAN;
	}

	if (!should_cow_block(trans, root, buf)) {
		*cow_ret = buf;
		return 0;
	}
```

要点:CoW 必须发生在当前运行事务中,否则说明调用上下文错误,直接让文件系统进入 error 状态;`should_cow_block()` 允许跳过无需复制的块(例如本次事务已 CoW 过)。

### 4.2 `fs/btrfs/file.c:1318(btrfs_buffered_write)` 主体

```c
	ret = btrfs_inode_lock(BTRFS_I(inode), ilock_flags);
	if (ret < 0)
		return ret;

	old_isize = i_size_read(inode);

	ret = generic_write_checks(iocb, iter);
	if (ret <= 0)
		goto out;

	ret = btrfs_write_check(iocb, ret);
	if (ret < 0)
		goto out;

	pos = iocb->ki_pos;
	while (iov_iter_count(iter) > 0) {
		ret = copy_one_range(BTRFS_I(inode), iter, &data_reserved, pos, nowait);
		if (ret < 0)
			break;
		pos += ret;
		num_written += ret;
		cond_resched();
	}
```

要点:Btrfs 的缓冲写在持 inode 锁的情况下按段(`copy_one_range()`)进行,每段先预留 delalloc 空间再拷贝;`pagecache_isize_extended()` 维护 `i_size` 的一致性。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_BTRFS_FS` | 编译 Btrfs |
| `CONFIG_BTRFS_FS_POSIX_ACL` | ACL |
| `CONFIG_BTRFS_FS_CHECK_INTEGRITY` | 校验和完整性检查 |
| `CONFIG_BTRFS_DEBUG` / `CONFIG_BTRFS_ASSERT` | 调试 |
| `CONFIG_BTRFS_FS_REF_VERIFY` | 引用计数校验 |

挂载选项:`compress`/`compress-force`、`ssd`、`noatime`、`space_cache=v2`、`subvol=`/`subvolid=`、`thread_pool=` 等。

## 6. 与其他模块的交互

- **页缓存**:delalloc folio、`btrfs_dirty_folio()`(`fs/btrfs/file.c:63`)。
- **块层/设备映射**:`btrfs_map_block()` 处理多设备条带/镜像,`btrfs_submit_bio()` 最终提交 bio。
- **压缩**:内置 lzo/zlib/zstd。
- **VFS**:子卷挂载通过 `btrfs_get_tree_subvol()`,与 [../vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md) 的 mount 树交互。

## 7. 参考资料

- `Documentation/filesystems/btrfs/`
- `fs/btrfs/ctree.h` 对树结构与键的注释
