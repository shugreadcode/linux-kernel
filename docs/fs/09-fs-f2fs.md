# 09 F2FS

> **对应源码**:`fs/f2fs/super.c`、`fs/f2fs/data.c`、`fs/f2fs/node.c`、`fs/f2fs/segment.c`、`fs/f2fs/gc.c`、`fs/f2fs/checkpoint.c`、`fs/f2fs/namei.c`、`fs/f2fs/file.c`、`fs/f2fs/f2fs.h`、`fs/f2fs/segment.h`
> **内核版本**:v7.3.9

## 1. 概述

F2FS(Flash-Friendly File System)是面向 NAND 闪存/SSD 的日志结构文件系统(LFS):它把卷划分为固定大小的 segment,再组成 section/zone,写操作总是追加到当前活跃 segment(多热点 log:node/data 冷热分离),旧块通过垃圾回收(GC)迁移。元数据由 NAT(Node Address Table)、SIT(Segment Information Table)、SSA(Segment Summary Area)和 checkpoint 管理,崩溃后通过 checkpoint 恢复。F2FS 支持 TRIM/discard、多设备、zoned 块设备、压缩、加密与文件级热数据分离。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct f2fs_sb_info` | `fs/f2fs/f2fs.h:1786` | 全局实例:超级块、`nm_info`、`sm_info`、`ckpt`、GC 线程、挂载选项、`cp_global_sem` |
| `struct f2fs_inode_info` | `fs/f2fs/f2fs.h:952` | inode 私有:`i_xattr`、node page 引用、delalloc 计数、`i_sem` |
| `struct f2fs_nm_info` | `fs/f2fs/f2fs.h:1078` | NAT 缓存:nat set 哈希、dirty nat 列表、nat bitmap |
| `struct f2fs_sm_info` | `fs/f2fs/f2fs.h:1198` | segment 管理器:`curseg_array`、`free_info`、sit 位图、discard 信息 |
| `struct seg_entry` | `fs/f2fs/segment.h:186` | 单个 segment 的 SIT 缓存项(有效块数、类型、有效性位图) |
| `struct curseg_info` | `fs/f2fs/segment.h:279` | 当前活跃 segment(日志写入位置) |
| `struct free_segmap_info` | `fs/f2fs/segment.h:245` | 空闲 segment 位图与计数 |

## 3. 核心流程

### 3.1 挂载

```text
mount(2) → f2fs_get_tree()          fs/f2fs/super.c:5688
  └─ get_tree_bdev(fc, f2fs_fill_super)
       └─ f2fs_fill_super()         fs/f2fs/super.c:5159
            ├─ 读取超级块与 checkpoint
            ├─ f2fs_build_segment_manager()  fs/f2fs/segment.c:5854
            ├─ f2fs_build_node_manager()     fs/f2fs/node.c:3511
            ├─ f2fs_build_gc_manager()       fs/f2fs/gc.c:2136
            └─ 建立 sb 与根 inode
```

### 3.2 写路径

```text
write(2)
  └─ f2fs_write_begin()             fs/f2fs/data.c:3886
       └─ f2fs_write_end()          fs/f2fs/data.c:4030
            └─ f2fs_map_blocks()    fs/f2fs/data.c:1668
                 ├─ 查 extent cache / read extent cache
                 ├─ f2fs_get_dnode_of_data()  fs/f2fs/node.c:819
                 ├─ f2fs_reserve_new_blocks() fs/f2fs/data.c:1246
                 │    └─ 分配新 node/data 块,写 NAT/SIT
                 └─ f2fs_allocate_data_block() fs/f2fs/segment.c:3955
                      └─ f2fs_submit_page_bio()  fs/f2fs/data.c:757
                           └─ f2fs_submit_write_bio() fs/f2fs/data.c:575
... 回写:
f2fs_write_data_pages()             fs/f2fs/data.c:3655
f2fs_readahead()                    fs/f2fs/data.c:2839
```

`f2fs_map_blocks()` 是数据块映射的核心:先查缓存,再沿 NAT 找 direct node,未命中则分配新块(可能触发 `f2fs_balance_fs()` 检查空间与 GC 需求)。

### 3.3 fsync 与 checkpoint

```text
fsync(2) → f2fs_sync_file()         fs/f2fs/file.c:483
  └─ 若需要:f2fs_write_checkpoint()  fs/f2fs/checkpoint.c:1945
       ├─ block_operations()      阻塞写操作
       ├─ f2fs_flush_merged_writes()
       ├─ f2fs_sync_node_pages()  fs/f2fs/segment.c:2129
       ├─ 写 NAT/SIT/SSA 与 checkpoint pack
       └─ unblock_operations()
```

checkpoint 是 F2FS 的一致性点:把 NAT/SIT 等内存状态落盘,并记录 checkpoint pack(两个交替)。

### 3.4 垃圾回收

```text
GC 线程 → do_garbage_collect()      fs/f2fs/gc.c:1771
  ├─ gc_node_segment()              fs/f2fs/gc.c:1035   迁移 node 块
  └─ gc_data_segment()              fs/f2fs/gc.c:1579   迁移 data 块
f2fs_balance_fs()                   fs/f2fs/segment.c:426
f2fs_issue_flush()                  fs/f2fs/segment.c:658
f2fs_issue_discard()                fs/f2fs/segment.c:2142
```

GC 由后台 GC 线程与前台 `f2fs_balance_fs()` 共同驱动;victim segment 的选择依据有效块数、年龄与迁移窗口。zoned 设备还要满足 zone 顺序写约束。

### 3.5 节点管理

- `f2fs_get_node_info()`(`fs/f2fs/node.c:575`):查询 NAT 缓存,必要时读 NAT 页。
- `f2fs_get_dnode_of_data()`(`fs/f2fs/node.c:819`):沿 direct node 链定位文件逻辑块对应的 node page。
- `f2fs_sync_node_pages()`(`fs/f2fs/segment.c:2129`):回写脏 node 页。

## 4. 关键代码走读

### 4.1 `fs/f2fs/data.c:1668(f2fs_map_blocks)` 入口

```c
int f2fs_map_blocks(struct inode *inode, struct f2fs_map_blocks *map, int flag)
{
	/* ... */
	int mode = map->m_may_create ? ALLOC_NODE : LOOKUP_NODE;
	/* ... */
	if (!map->m_may_create && f2fs_map_blocks_cached(inode, map, flag)) {
		struct extent_info ei;
		/* 命中 extent cache,且未要求覆盖整个范围 */
		pgofs =	(pgoff_t)map->m_lblk + map->m_len;
		if (map->m_len == maxblocks ||
		    map->m_multidev_dio ||
		    f2fs_lookup_read_extent_cache(inode, pgofs, &ei))
			goto out;
		ofs = map->m_len;
		goto map_more;
	}
	/* 未命中:沿 node 链查询,必要时分配 */
	set_new_dnode(&dn, inode, NULL, NULL, 0);
	err = f2fs_get_dnode_of_data(&dn, pgofs, mode);
	/* ... */
```

要点:先查 extent cache 快速路径;未命中才进入 `f2fs_get_dnode_of_data()`,避免每次 I/O 都走 NAT 查询。

### 4.2 `fs/f2fs/checkpoint.c:1945(f2fs_write_checkpoint)` 骨架

```c
	if (cpc->reason != CP_RESIZE)
		f2fs_down_write_trace(&sbi->cp_global_sem, &lc);
	/* ... */
	err = block_operations(sbi);
	/* ... */
	f2fs_flush_merged_writes(sbi);
	/* ... 回写 node 页、写 NAT/SIT、checkpoint pack ... */
	unblock_operations(sbi);
	/* ... */
```

要点:`cp_global_sem` 串行化 checkpoint 与其他需要全局一致性的操作;`block_operations()` 先阻塞新写、等待进行中的 I/O,再写元数据,保证 checkpoint 的一致性。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_F2FS_FS` | 编译 F2FS |
| `CONFIG_F2FS_FS_COMPRESSION` | 内核侧压缩(lzo/zstd/lz4) |
| `CONFIG_F2FS_FS_ENCRYPTION` | fscrypto 集成 |
| `CONFIG_F2FS_CHECK_FS` | 挂载时一致性检查 |
| `CONFIG_F2FS_FAULT_INJECTION` | 故障注入(调试) |

挂载选项:`discard`/`nodiscard`、`gc_urgent`、`background_gc=off`、`adaptive`/`lfs` 模式、`checkpoint=disable`、`compress_algorithm=` 等。

## 6. 与其他模块的交互

- **块层**:zoned 设备依赖 `blk-zoned` 接口;discard 经 `blkdev_issue_discard()`。
- **页缓存**:delalloc、`f2fs_invalidate_folio()`(`fs/f2fs/data.c:4085`)。
- **加密/verity**:与 `fs/crypto/`、`fs/verity/` 集成。
- **VFS**:`f2fs_create()`(`fs/f2fs/namei.c:368`)、`f2fs_unlink()`(`fs/f2fs/namei.c:625`)。

## 7. 参考资料

- `Documentation/filesystems/f2fs/`
- `Documentation/admin-guide/f2fs.rst`
