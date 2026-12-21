# 15 其他文件系统家族概览

> **对应源码**:`fs/fat/`、`fs/exfat/`、`fs/ntfs3/`、`fs/jffs2/`、`fs/ubifs/`、`fs/squashfs/`、`fs/cramfs/`、`fs/erofs/`、`fs/isofs/`、`fs/gfs2/`、`fs/ocfs2/`、`fs/nfs/`、`fs/nfsd/`、`fs/ceph/`、`fs/afs/`、`fs/9p/`、`fs/smb/` 等
> **内核版本**:v7.3.9

## 1. 概述

`fs/` 下有 60 余个文件系统目录,除 [06-fs-ext4.md](./06-fs-ext4.md)~[11-fs-fuse.md](./11-fs-fuse.md) 已单独成文的几个大块外,其余可按存储介质与访问方式分成几个家族:FAT/exFAT/NTFS(可移动介质与 Windows 兼容)、闪存文件系统(JFFS2/UBIFS)、只读压缩文件系统(squashfs/erofs/cramfs/isofs)、集群/共享存储(GFS2/OCFS2)、网络文件系统(NFS/Ceph/AFS/9p/SMB/NFSD)以及若干历史/特殊文件系统。本文给出每个家族的核心机制与关键函数,便于按需深入。

## 2. 关键数据结构

| 家族 | 代表结构体 | 定义位置 |
| ---- | ---------- | -------- |
| FAT | `struct msdos_sb_info`、`struct fat_inode_info` | `fs/fat/fat.h` |
| exFAT | `struct exfat_sb_info`、`struct exfat_inode_info` | `fs/exfat/exfat_fs.h` |
| NTFS3 | `struct ntfs_sb_info`、`struct ntfs_inode` | `fs/ntfs3/ntfs_fs.h` |
| JFFS2 | `struct jffs2_sb_info`、`struct jffs2_inode_info` | `fs/jffs2/jffs2_fs_sb.h:49`、`fs/jffs2/jffs2_fs_i.h` |
| UBIFS | `struct ubifs_info`、`struct ubifs_inode` | `fs/ubifs/ubifs.h` |
| squashfs | `struct squashfs_sb_info` | `fs/squashfs/squashfs_fs_sb.h` |
| NFS | `struct nfs_server`、`struct nfs_inode` | `include/linux/nfs_fs_sb.h:142`、`include/linux/nfs_fs.h` |
| Ceph | `struct ceph_fs_client`、`struct ceph_inode_info` | `fs/ceph/super.h:389`、`fs/ceph/ceph_fs.h` |

## 3. 核心流程与各家族要点

### 3.1 FAT / exFAT / NTFS3

- FAT:`fat_fill_super()`(`fs/fat/inode.c:1570`)解析 BPB、建立簇位图与 FAT 表缓存;`fat_alloc_inode()`(`fs/fat/inode.c:786`)分配私有 inode。FAT 没有日志,靠 fsck 保证一致性。
- exFAT:`exfat_fill_super()`(`fs/exfat/super.c:663`);`exfat_write_inode()`(`fs/exfat/inode.c:113`)把内存 inode 写回目录项。exFAT 使用分配位图与簇链,支持大文件与时间戳。
- NTFS3:`ntfs_fill_super()`(`fs/ntfs3/super.c:1288`)读取 MFT、建立 runlist 缓存;NTFS 的压缩、稀疏文件、日志($LogFile)都在此实现。

### 3.2 闪存文件系统:JFFS2 与 UBIFS

JFFS2 是直接在 NOR/NAND 闪存上工作的日志结构文件系统:

- 写:`jffs2_write_begin()`(`fs/jffs2/file.c:29`/`:128`,根据是否 `O_TRUNC`/压缩分支)、`jffs2_write_end()`(`fs/jffs2/file.c:243`)、`jffs2_read_folio()`(`fs/jffs2/file.c:117`)。
- GC:`jffs2_garbage_collect_pass()`(`fs/jffs2/gc.c:124`)选择脏块并迁移有效节点;`jffs2_flush_wbuf_gc()`(`fs/jffs2/wbuf.c:702`)处理写缓冲区与 GC 的交互;`jffs2_add_full_dnode_to_inode()`(`fs/jffs2/nodelist.c:363`)把新节点挂入 inode 的节点树。
- 空间回收依赖 `jffs2_reserve_space_gc()`(`fs/jffs2/nodemgmt.c:216`)。

UBIFS 构建在 UBI(未加工闪存)之上,使用 B+tree 索引与日志:

- 写:`ubifs_write_begin()`(`fs/ubifs/file.c:407`)→ `ubifs_write_end()`(`fs/ubifs/file.c:518`);回写 `ubifs_writepage()`(`fs/ubifs/file.c:982`)。
- 读:`ubifs_read_folio()`(`fs/ubifs/file.c:874`)。
- 提交:`ubifs_run_commit()`(`fs/ubifs/commit.c:410`)→ `do_commit()`(`fs/ubifs/commit.c:108`);`ubifs_jnl_write_inode()`(`fs/ubifs/journal.c:975`)。
- 预算:`ubifs_getattr()`(`fs/ubifs/dir.c:1670`)等路径会进行空间预算检查,避免 GC 无法推进。

### 3.3 只读压缩文件系统

- squashfs:`squashfs_fill_super()`(`fs/squashfs/super.c:180`)读取超级块与压缩块表;`squashfs_read_folio()`(`fs/squashfs/file.c:462`)按需解压(zlib/lzo/xz/zstd)。
- erofs:`erofs_read_folio()`(`fs/erofs/data.c:398`)支持 inline data、压缩与 fragment。
- cramfs:`cramfs_read_folio()`(`fs/cramfs/inode.c:821`),旧式线性压缩镜像。
- isofs:`isofs_fill_super()`(`fs/isofs/inode.c:574`)解析 ISO9660/Rock Ridge/Joliet。

### 3.4 集群/共享存储

- GFS2:`gfs2_fill_super()`(`fs/gfs2/ops_fstype.c:1114`),基于 lock module(dlm)与 glock 层实现集群锁。
- OCFS2:`ocfs2_fill_super()`(`fs/ocfs2/super.c:974`),类似 GFS2 的共享磁盘集群文件系统。

### 3.5 网络文件系统

- NFS 客户端:`nfs_fill_super()`(`fs/nfs/super.c:1072`);读 `nfs_file_read()`(`fs/nfs/file.c:162`);写 `nfs_write_begin()`(`fs/nfs/file.c:389`);pgio 引擎 `nfs_pageio_add_request()`(`fs/nfs/pagelist.c:1298`),回调 `nfs_initiate_read()`(`fs/nfs/read.c:212`)/`nfs_initiate_write()`(`fs/nfs/write.c:1348`);fsync `nfs_file_fsync()`(`fs/nfs/file.c:262`)。
- NFSD(服务端):`nfsd_startup_generic()`(`fs/nfsd/nfssvc.c:261`)、`nfsd_startup_net()`(`fs/nfsd/nfssvc.c:355`)。
- Ceph:`ceph_get_tree()`(`fs/ceph/super.c:1314`)→ `ceph_real_mount()`(`fs/ceph/super.c:1163`);读写经 ceph 的 messenger/caps。
- AFS:`afs_fill_super()`(`fs/afs/super.c:448`)。
- 9p:`v9fs_session_init()`(`fs/9p/v9fs.c:464`),查找 `v9fs_vfs_lookup()`(`fs/9p/vfs_inode.c:717`)。
- SMB/CIFS:`cifs_direct_write_iter()`(`fs/smb/client/file.c:3479`)、`cifs_loose_read_iter()`(`fs/smb/client/file.c:3488`),底层走 netfs。

### 3.6 其他

- ecryptfs:堆叠式加密文件系统(叠加在 lower fs 上);orangefs/coda/vboxsf/hostfs:特定用途;nilfs2:连续快照日志文件系统;zonefs:zoned 块设备的文件视图;jfs/hfs/hfsplus/udf/romfs/minix/adfs/affs/hpfs/omfs/qnx4/qnx6/ufs/bfs:历史或专用格式。

## 4. 关键代码走读

### 4.1 `fs/fat/inode.c:1570(fat_fill_super)` 要点

```text
fat_fill_super(sb, fc, ...)
  ├─ 读取第一个扇区,识别 FAT12/16/32 与 exFAT
  ├─ 解析 BPB:每簇扇区数、FAT 数量、根目录项数、隐藏扇区
  ├─ 分配 msdos_sb_info,建立 FAT 表缓存与 inode 位图
  ├─ 设置 sb->s_op、export_ops、quota_ops
  └─ 读取根目录 inode
```

要点:FAT 的挂载选项(iocharset、shortname、utf8、flush)在 `fat_fill_super()` 中解析;由于没有日志,写回依赖 `fat_write_inode()` 更新目录项与 FAT 表。

### 4.2 `fs/ubifs/commit.c:410(ubifs_run_commit)` 要点

```text
ubifs_run_commit(c)
  ├─ 获取 c->commit_sem,确保单写者
  ├─ do_commit(c)  fs/ubifs/commit.c:108
  │    ├─ 写日志提交节点、同步脏 LEB(日志 eraseblock)
  │    └─ 更新主节点(master node)的两份副本
  └─ ubifs_commit_end 阶段唤醒等待者
```

要点:UBIFS 的提交是把日志中的索引更新持久化到主节点,保证崩溃后可通过日志重放恢复;提交期间的新写入被阻塞在 `commit_sem` 上。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_FAT_FS` / `CONFIG_EXFAT_FS` / `CONFIG_NTFS3_FS` | FAT 家族 |
| `CONFIG_JFFS2_FS` / `CONFIG_UBIFS_FS` | 闪存文件系统(UBIFS 依赖 `CONFIG_MTD_UBI`) |
| `CONFIG_SQUASHFS` / `CONFIG_EROFS_FS` / `CONFIG_CRAMFS` / `CONFIG_ISO9660_FS` | 只读压缩 |
| `CONFIG_GFS2_FS` / `CONFIG_OCFS2_FS` | 集群文件系统 |
| `CONFIG_NFS_FS` / `CONFIG_NFSD` / `CONFIG_CEPH_FS` / `CONFIG_AFS_FS` / `CONFIG_9P_FS` / `CONFIG_SMBFS` | 网络文件系统 |
| `CONFIG_MISC_FILESYSTEMS` | 杂项菜单(见 `fs/Kconfig:295`) |

## 6. 与其他模块的交互

- **netfs/iomap**:CIFS/AFS/9p/Ceph 等使用 netfs,见 [12-fs-netfs-iomap.md](./12-fs-netfs-iomap.md)。
- **MTD/UBI**:JFFS2/UBIFS 依赖 `drivers/mtd/`。
- **网络**:NFS/Ceph/9p 依赖 `net/`,见 [../net/00-net-overview.md](../net/00-net-overview.md)。
- **VFS**:所有文件系统通过 `register_filesystem()`/`get_tree` 接入,见 [00-fs-overview.md](./00-fs-overview.md)。

## 7. 参考资料

- `Documentation/filesystems/` 下各文件系统目录
- `Documentation/admin-guide/` 中挂载选项说明
