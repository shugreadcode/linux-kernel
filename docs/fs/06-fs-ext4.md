# 06 ext4

> **对应源码**:`fs/ext4/super.c`、`fs/ext4/inode.c`、`fs/ext4/extents.c`、`fs/ext4/mballoc.c`、`fs/ext4/extents_status.c`、`fs/ext4/page-io.c`、`fs/ext4/fsync.c`、`fs/ext4/namei.c`、`fs/ext4/ext4_jbd2.c`、`fs/ext4/ext4.h`、`fs/ext4/ext4_extents.h`
> **内核版本**:v7.3.9

## 1. 概述

ext4 是 Linux 默认的日志文件系统:基于 extents 的文件映射(替代间接块)、`data=ordered` 日志模式、延迟分配(delayed allocation)、多块分配器(mballoc)、extent status tree 缓存、日志校验与在线 fsck。写路径的典型流程是:写入页缓存 → 标记延迟分配 → 回写时 `ext4_writepages()` 统一为脏页分配物理块并构造 bio → 元数据变更走 JBD2 事务。ext4 兼容 ext2/ext3 的磁盘布局,并通过 `ext4_get_tree()` 接入 VFS。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct ext4_sb_info` | `fs/ext4/ext4.h:1592` | 超级块私有:日志指针、块组信息、`s_cluster_ratio`、挂载选项、`s_es` 指向磁盘超级块 |
| `struct ext4_inode_info` | `fs/ext4/ext4.h:1048` | inode 私有:extent 树根 `i_es_tree`、`i_data_sem`、延迟分配 reserved 空间、`i_disksize` |
| `struct ext4_extent` | `fs/ext4/ext4_extents.h:56` | 一个 extent:`ee_block`(逻辑块)、`ee_len`、`ee_start_lo/hi`(物理块) |
| `struct ext4_extent_header` | `fs/ext4/ext4_extents.h:78` | extent 树节点头:魔数、深度、项数、generation |
| `struct ext4_group_desc` | `fs/ext4/ext4.h:402` | 块组描述符:位图/inode 表位置、空闲计数 |

extent 树是一棵高度通常 ≤ 3 的 B+ 树:叶子存 `ext4_extent`(映射),中间节点存 `ext4_extent_idx`(指向下一层)。逻辑块号到物理块号的映射在内存中还有 extent status tree(`fs/ext4/extents_status.c`)缓存,区分 written/unwritten/delayed/hole 四种状态。

## 3. 核心流程

### 3.1 挂载

```text
mount(2) → ext4_get_tree()          fs/ext4/super.c:5903
  └─ get_tree_bdev(fc, ext4_fill_super)
       └─ ext4_fill_super()         fs/ext4/super.c:5853
            ├─ 读取超级块、校验魔数/特性
            ├─ 解析挂载选项、初始化块组、inode 位图
            ├─ ext4_setup_super()/日志初始化
            └─ ext4_register_li_request() 等
```

### 3.2 写路径(延迟分配)

```text
write(2)
  └─ ext4_file_write_iter()         fs/ext4/file.c:769
       └─ generic_file_write_iter → ext4_da_write_begin()  fs/ext4/inode.c:3125
            └─ 预留延迟分配空间(ext4_es_delayed),不分配物理块
... 回写:
ext4_writepages()                  fs/ext4/inode.c:3016
  └─ ext4_do_writepages()
       └─ mpage_prepare_extent_to_map()  fs/ext4/inode.c:2609
            └─ mpage_map_and_submit_extent()  fs/ext4/inode.c:2453
                 ├─ ext4_map_blocks()   fs/ext4/inode.c:700
                 │    ├─ ext4_es_lookup_extent()  fs/ext4/extents_status.c:1092
                 │    ├─ ext4_ext_map_blocks()    fs/ext4/extents.c:4275
                 │    │    └─ ext4_mb_new_blocks()  fs/ext4/mballoc.c:6230
                 │    └─ ext4_ind_map_blocks()     fs/ext4/indirect.c:530
                 ├─ mpage_process_page_bufs()  fs/ext4/inode.c:2174
                 └─ ext4_bio_write_folio()    fs/ext4/page-io.c:462
```

`ext4_map_blocks()` 先查 extent status tree,未命中再持 `i_data_sem` 读锁查询 extent 树;需要分配时在 mballoc 中分配连续物理块(考虑 flex_bg、分配目标 group),并更新 extent 树与 status tree。延迟分配让 ext4 可以在回写时一次性看到整段文件布局,减少碎片。

### 3.3 读路径与 fsync

- 读:`ext4_file_read_iter()`(`fs/ext4/file.c:134`)→ `generic_file_read_iter` → 页缓存未命中时 `ext4_read_folio()`(`fs/ext4/readpage.c:321`),bio 完成回调 `mpage_end_io()`(`fs/ext4/readpage.c:103`)。
- fsync:`ext4_sync_file()`(`fs/ext4/fsync.c:128`)先 `file_write_and_wait_range()` 刷数据,再 `jbd2_journal_start()` 提交元数据事务(必要时 `jbd2_log_wait_commit()`)。

### 3.4 元数据与截断

- `ext4_create()`(`fs/ext4/namei.c:2815`)、`ext4_unlink()`(`fs/ext4/namei.c:3302`)、`ext4_rename()`(`fs/ext4/namei.c:3800`)、`ext4_setattr()`(`fs/ext4/inode.c:6019`)。
- `ext4_truncate()`(`fs/ext4/inode.c:4626`)释放 extent 与块;`ext4_punch_hole()`(`fs/ext4/inode.c:4459`)、`ext4_zero_range()`(`fs/ext4/extents.c:4780`)、`ext4_fallocate()`(`fs/ext4/extents.c:4949`)实现打洞/预分配。
- 预分配丢弃:`ext4_discard_preallocations()`(`fs/ext4/mballoc.c:5608`)。

## 4. 关键代码走读

### 4.1 `fs/ext4/inode.c:700(ext4_map_blocks)` 查缓存

```c
	/* Lookup extent status tree firstly */
	if (ext4_es_lookup_extent(inode, map->m_lblk, NULL, &es, &map->m_seq)) {
		if (ext4_es_is_written(&es) || ext4_es_is_unwritten(&es)) {
			map->m_pblk = ext4_es_pblock(&es) +
					map->m_lblk - es.es_lblk;
			map->m_flags |= ext4_es_is_written(&es) ?
					EXT4_MAP_MAPPED : EXT4_MAP_UNWRITTEN;
			retval = es.es_len - (map->m_lblk - es.es_lblk);
			if (retval > map->m_len)
				retval = map->m_len;
			map->m_len = retval;
		} else if (ext4_es_is_delayed(&es) || ext4_es_is_hole(&es)) {
			map->m_pblk = 0;
			map->m_flags |= ext4_es_is_delayed(&es) ?
					EXT4_MAP_DELAYED : 0;
			/* ... */
			retval = 0;
		} else {
			BUG();
		}
		/* ... 命中则直接返回 ... */
	}
	/* 未命中:持 i_data_sem 读锁查询 extent 树 */
	down_read(&EXT4_I(inode)->i_data_sem);
	retval = ext4_map_query_blocks(handle, inode, map, flags);
	up_read((&EXT4_I(inode)->i_data_sem));
```

要点:status tree 是无锁/RCU 友好的快速路径,把 written/unwritten/delayed/hole 四种状态缓存在内存;只有未命中才进入 extent 树查询,减少 `i_data_sem` 争用。

### 4.2 `fs/ext4/inode.c:3016(ext4_writepages)` 结构

```c
static int ext4_writepages(struct address_space *mapping,
			   struct writeback_control *wbc)
{
	struct super_block *sb = mapping->host->i_sb;
	struct mpage_da_data mpd = {
		.inode = mapping->host,
		.wbc = wbc,
		.can_map = 1,
	};
	int ret;
	int alloc_ctx;

	ret = ext4_emergency_state(sb);
	if (unlikely(ret))
		return ret;

	alloc_ctx = ext4_writepages_down_read(sb);
	ret = ext4_do_writepages(&mpd);
	/* data=journal 时可能还有延迟脏页,再试一次 */
	if (!ret && mpd.journalled_more_data)
		ret = ext4_do_writepages(&mpd);
	ext4_writepages_up_read(sb, alloc_ctx);

	return ret;
}
```

要点:`ext4_writepages_down_read()` 对 `s_writepages` 的 percpu rwsem 取读侧,阻止并发的 `remount`/`freeze` 改变状态;`can_map=1` 表示允许在此路径分配块(delalloc → real extent)。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_EXT4_FS` | 编译 ext4 |
| `CONFIG_EXT4_FS_POSIX_ACL` / `CONFIG_EXT4_FS_SECURITY` | ACL / xattr 安全标签 |
| `CONFIG_EXT4_DEBUG` / `CONFIG_EXT4_KUNIT_TESTS` | 调试与单元测试 |

挂载选项如 `data=journal|ordered|writeback`、`delalloc`/`nodelalloc`、`dioread_nolock`、`journal_checksum`、` barriers ` 等在 `ext4_fill_super()` 中解析。

## 6. 与其他模块的交互

- **JBD2**:所有元数据修改都包在 `ext4_journal_start()`/`ext4_journal_stop()` 中,见 [05-fs-jbd2.md](./05-fs-jbd2.md)。
- **页缓存/回写**:`address_space_operations` 与 `mm/filemap.c`、`mm/page-writeback.c`,见 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md)。
- **VFS 读写**:[../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **fsverity/fscrypto**:ext4 支持 `CONFIG_FS_VERITY`、`CONFIG_FS_ENCRYPTION`。

## 7. 参考资料

- `Documentation/filesystems/ext4/`
- `fs/ext4/ext4.h` 中对 extent 树与挂载选项的注释
