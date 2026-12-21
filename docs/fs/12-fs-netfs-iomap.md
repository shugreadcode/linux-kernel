# 12 netfs 与 iomap:共享 I/O 基础设施

> **对应源码**:`fs/netfs/`、`include/linux/netfs.h`、`fs/iomap/`、`include/linux/iomap.h`
> **内核版本**:v7.3.9

## 1. 概述

`fs/netfs/` 与 `fs/iomap/` 是 fs/ 目录中两个"半公共"层:

- **netfs** 面向网络/分布式文件系统(NFS、CIFS/SMB、AFS、9p、Ceph 等):提供带缓存的缓冲读、多流写回、直接 I/O、重试与 fscache 接口。文件系统只需实现 `struct netfs_request_ops` 中的少量回调(issue_read/issue_write 等),即可复用整套请求拆分与完成处理。
- **iomap** 面向所有需要"文件区间 → 磁盘块"映射的文件系统(XFS、GFS2、ext4 的部分路径、zonefs 等):用 `struct iomap_ops` 把文件切成若干 `struct iomap` 区段(已映射/未写入/洞/延迟分配/内联),再由 iomap 层实现缓冲读写、回写、DIO、seek、bmap、swapfile、fiemap 等通用逻辑。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct netfs_inode` | `include/linux/netfs.h:58` | 嵌入 inode:缓存与请求状态、ops 指针 |
| `struct netfs_io_request` | `include/linux/netfs.h:222` | 一个 I/O 请求(可含多个 subrequest/stream) |
| `struct netfs_io_subrequest` | `include/linux/netfs.h:175` | 请求中的一次下发给文件系统的子操作 |
| `struct netfs_request_ops` | `include/linux/netfs.h:290` | 回调表:init_request、issue_read、issue_write、prepare_write、expand_readahead 等 |
| `struct iomap` | `include/linux/iomap.h:130` | 一个映射区段:offset/length/type/addr/bdev/inline_data |
| `struct iomap_ops` | `include/linux/iomap.h:242` | 回调表:iomap_begin/iomap_end(或 iomap_next) |
| `struct iomap_iter` | `include/linux/iomap.h:263` | 区间迭代器:当前 pos/len/status、`iomap`/`srcmap` |

`iomap` 的类型(`IOMAP_*`)区分 `MAPPED`(已分配)、`UNWRITTEN`(已分配未写)、`HOLE`、`DELALLOC`、`INLINE`(数据在 inode 中)等,不同类型驱动不同的 I/O 路径。

## 3. 核心流程

### 3.1 netfs 缓冲写

```text
write(2) → netfs_file_write_iter()      fs/netfs/buffered_write.c:510
  └─ netfs_perform_write()              fs/netfs/buffered_write.c:87
       ├─ O_SYNC/DSYNC: netfs_begin_writethrough()  fs/netfs/write_issue.c:621
       ├─ 逐 folio:fault_in → netfs_grab_folio_for_write → 拷贝数据
       └─ 标记脏,可能触发 writeback
writeback → netfs_writepages()          fs/netfs/write_issue.c:550
  └─ netfs_write_collection()           fs/netfs/write_collect.c:361
       ├─ 构造 stream(上传 + 缓存)的 subrequest
       ├─ 文件系统 issue_write 回调
       └─ netfs_retry_writes()           fs/netfs/write_retry.c:208(失败重试)
```

netfs 的写模型允许同一批 folio 同时上传到服务器和写入本地缓存(fscache),因此引入多 stream;`netfs_write_collection()` 是写回的"总调度",在 folio 上叠加 stream,完成后统一推进 folio 的脏区。

### 3.2 netfs 缓冲读

```text
read → netfs_read_folio()               fs/netfs/buffered_read.c:594
  └─ 构造 netfs_io_request,按最大读尺寸拆 subrequest
       └─ issue_read 回调 → 底层网络文件系统
netfs_read_subreq_terminated()          fs/netfs/read_collect.c:597
  └─ 子请求完成:填充 folio、处理缓存复制、错误与重试
```

直接 I/O 走 `netfs_unbuffered_write_iter()`(`fs/netfs/direct_write.c:332`),不经过页缓存。

### 3.3 iomap 迭代框架

```text
iomap_iter(iter, ops)                   fs/iomap/iter.c:115
  ├─ ops->iomap_next 或 iomap_iter_next(iomap_begin)
  ├─ 把映射结果填入 iter->iomap / iter->srcmap
  └─ 调用方循环:iomap_iter_advance() 推进 pos/len
```

典型用法(缓冲写):`iomap_file_buffered_write()`(`fs/iomap/buffered-io.c:1296`)循环调用 `iomap_iter()`,对每个区段调用 `iomap_write_begin()`(`fs/iomap/buffered-io.c:1034`)与 `iomap_write_end()`(`fs/iomap/buffered-io.c:1169`)。回写:`iomap_writepages()`(`fs/iomap/buffered-io.c:2072`)把脏 folio 映射后交给 `iomap_add_to_ioend()`(`fs/iomap/ioend.c:213`)合并 bio。

### 3.4 其他 iomap 入口

- 读:`iomap_read_folio()`(`fs/iomap/buffered-io.c:651`)、`iomap_readahead()`(`fs/iomap/buffered-io.c:728`)。
- DIO:`iomap_dio_rw()`(`fs/iomap/direct-io.c:914`)。
- seek:`iomap_seek_hole()`(`fs/iomap/seek.c:30`)、`iomap_seek_data()`(`fs/iomap/seek.c:76`)。
- `bmap`:`iomap_bmap()`(`fs/iomap/fiemap.c:94`);swapfile:`iomap_swapfile_activate()`(`fs/iomap/swapfile.c:140`)。
- 截断/打洞:`iomap_zero_range()`(`fs/iomap/buffered-io.c:1742`)、`iomap_truncate_page()`(`fs/iomap/buffered-io.c:1793`)。
- mmap 写保护:`iomap_page_mkwrite()`(`fs/iomap/buffered-io.c:1828`)。

## 4. 关键代码走读

### 4.1 `fs/iomap/iter.c:115(iomap_iter)`

```c
int iomap_iter(struct iomap_iter *iter, const struct iomap_ops *ops)
{
	int ret;

	trace_iomap_iter(iter, ops, _RET_IP_);

	if (ops->iomap_next)
		ret = ops->iomap_next(iter, &iter->iomap, &iter->srcmap);
	else
		ret = iomap_iter_next(iter, &iter->iomap, &iter->srcmap,
				ops->iomap_begin, ops->iomap_end);

	iter->status = 0;
	if (ret > 0)
		iomap_iter_done(iter);
	else if (ret < 0)
		iomap_iter_clean_fbatch(iter, &iter->iomap);

	return ret;
}
```

要点:`iomap_next` 是新的批量迭代接口(可一次返回多个映射),旧的 `iomap_begin/iomap_end` 仍兼容;返回值 >0 表示映射了 `ret` 字节,调用方处理完后 `iomap_iter_advance()`;负值表示错误。

### 4.2 `fs/netfs/buffered_write.c:87(netfs_perform_write)` 关键步骤

```c
	if (unlikely(iocb->ki_flags & (IOCB_DSYNC | IOCB_SYNC))) {
		wbc_attach_fdatawrite_inode(&wbc, mapping->host);

		ret = filemap_write_and_wait_range(mapping, pos, pos + iter->count);
		/* ... */
		wreq = netfs_begin_writethrough(iocb, iter->count);
		/* ... */
	}

	do {
		/* ... */
		part = min(max_chunk - offset, iov_iter_count(iter));
		ret = -EFAULT;
		if (unlikely(fault_in_iov_iter_readable(iter, part) == part))
			break;

		folio = netfs_grab_folio_for_write(mapping, pos, part);
		if (IS_ERR(folio)) {
			ret = PTR_ERR(folio);
			break;
		}
		/* ... 等待写回、拷贝数据、标记脏 ... */
	} while (iov_iter_count(iter));
```

要点:先 `fault_in_iov_iter_readable()` 预先固定用户页,避免拷贝时缺页与回写死锁;`netfs_grab_folio_for_write()` 负责获取/创建 folio 并加锁;writethrough 路径用于 O_SYNC。

## 5. 配置与开关

| Kconfig | 位置 | 影响 |
| ------- | ---- | ---- |
| `CONFIG_NETFS_SUPPORT` | `fs/netfs/Kconfig:3` | 编译 `fs/netfs/`(被 NFS/CIFS/AFS/9p/Ceph 等选中) |
| `CONFIG_FS_IOMAP` | `fs/Kconfig:18` | 编译 `fs/iomap/` |
| `CONFIG_FSCACHE` | `fs/fscache/`(如存在) | netfs 的本地缓存后端 |

## 6. 与其他模块的交互

- **XFS/GFS2/zonefs**:iomap 的主要用户,见 [07-fs-xfs.md](./07-fs-xfs.md)。
- **CIFS/SMB、AFS、9p、Ceph**:netfs 的主要用户,见 [15-fs-misc-filesystems.md](./15-fs-misc-filesystems.md)。
- **页缓存/回写**:netfs 与 iomap 都构建在 folio 与 address_space 之上,见 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md)。
- **fscache/cachefiles**:netfs 的缓存写入流。

## 7. 参考资料

- `Documentation/filesystems/netfs_library.rst`(以当前树为准)
- `Documentation/filesystems/iomap/`(设计文档)
- `include/linux/iomap.h` 中对 `IOMAP_*` 类型的注释
