# 10 overlayfs

> **对应源码**:`fs/overlayfs/super.c`、`fs/overlayfs/namei.c`、`fs/overlayfs/copy_up.c`、`fs/overlayfs/dir.c`、`fs/overlayfs/inode.c`、`fs/overlayfs/readdir.c`、`fs/overlayfs/file.c`、`fs/overlayfs/ovl_entry.h`
> **内核版本**:v7.3.9

## 1. 概述

overlayfs 是内核的联合文件系统(union mount):把多个"层"(lowerdir,只读)叠加在一个可写层(upperdir)之上,workdir 提供 copy-up 的临时工作目录。读操作尽量从 lower 读;写操作触发 copy-up(把文件从 lower 复制到 upper 再修改);删除用 whiteout 字符设备或 xattr 表示;目录合并、redirect_dir、index、metacopy、verity 等 xattr 扩展用于处理跨层一致性与性能。overlayfs 是容器存储(Docker/Kubernetes)的核心底座。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct ovl_fs` | `fs/overlayfs/ovl_entry.h:60` | 挂载实例:层列表 `layers`、upper/work/index 目录、配置特性位(`redirect_mode`、`index`、`metacopy` 等)、`namelen` |
| `struct ovl_layer` | `fs/overlayfs/ovl_entry.h:35` | 一个层:`mnt`、`fs`、`lowerstack` 相关 |
| `struct ovl_path` | `fs/overlayfs/ovl_entry.h:49` | (layer, dentry) 对 |
| `struct ovl_entry` | `fs/overlayfs/ovl_entry.h:54` | dentry 私有:`upperdentry`、`lowerstack[]`/`numlower`、`redirect`、`origin` |
| `struct ovl_inode` | `fs/overlayfs/ovl_entry.h:161` | inode 私有:upper inode、`ovl_entry`、`lock`、`version`、flags |
| `struct ovl_copy_up_ctx` | `fs/overlayfs/copy_up.c:579` | 一次 copy-up 的上下文:父 dentry、lowerpath、destdir、origin fh、flags |

## 3. 核心流程

### 3.1 挂载

```text
mount(2) → ovl_fs_type.init_fs_context = ovl_init_fs_context()
                                        fs/overlayfs/super.c:1640
  └─ ovl_fill_super()                fs/overlayfs/super.c:1596
       ├─ 解析 lowerdir/upperdir/workdir
       ├─ ovl_workdir_create()       fs/overlayfs/super.c:311
       ├─ ovl_get_indexdir()         fs/overlayfs/super.c:860
       ├─ ovl_check_rename_whiteout() fs/overlayfs/super.c:579
       └─ ovl_check_d_type_supported() fs/overlayfs/readdir.c:1203
```

`ovl_fs_type` 定义于 `fs/overlayfs/super.c:1637`,带 `FS_USERNS_MOUNT | FS_ALLOW_IDMAP` 标志,允许在用户命名空间中挂载。

### 3.2 查找与合并

```text
lookup → ovl_lookup()                fs/overlayfs/namei.c:1428
  └─ ovl_lookup_layers() → ovl_lookup_layer()  fs/overlayfs/namei.c:357
       ├─ 在 upper 找 upperdentry
       ├─ 逐层在 lower 找 dentry,组成 lowerstack
       ├─ 处理 redirect_dir / origin xattr
       └─ d_splice_alias() 生成合并 inode
```

合并 inode 的 `ovl_inode` 记录 upper 与 lower 栈;`ovl_get_inode()`(`fs/overlayfs/inode.c:1225`)负责复用或新建 VFS inode。

### 3.3 copy-up

```text
写操作 → ovl_copy_up()               fs/overlayfs/copy_up.c:1312
  └─ ovl_copy_up_flags()             fs/overlayfs/copy_up.c:1233
       └─ ovl_do_copy_up()           fs/overlayfs/copy_up.c:935
            ├─ 选择 workdir 或 O_TMPFILE 方式
            │    ├─ ovl_copy_up_workdir()  fs/overlayfs/copy_up.c:760
            │    └─ ovl_copy_up_tmpfile()  fs/overlayfs/copy_up.c:855
            ├─ ovl_copy_up_data()    fs/overlayfs/copy_up.c:641
            ├─ ovl_copy_xattr()      fs/overlayfs/copy_up.c:87
            ├─ ovl_set_upper_fh()    fs/overlayfs/copy_up.c:504  (记录 origin)
            └─ 链接/重命名到 upper 目标位置
metacopy: ovl_copy_up_meta_inode_data()  fs/overlayfs/copy_up.c:1104
```

copy-up 的目标是让 upper 拥有一份完整(或 metacopy 时仅元数据)的副本,并把 lower 的 origin 记录到 xattr/trusted.overlay.origin,供后续合并查找使用。

### 3.4 写/删除/重命名

- 打开:`ovl_open()`(`fs/overlayfs/file.c:198`)把操作转发给 real file(upper 或 lower),并按需 copy-up;`ovl_release()`(`fs/overlayfs/file.c:237`)。
- 创建/链接:`ovl_create_or_link()`(`fs/overlayfs/dir.c:658`)、`ovl_link()`(`fs/overlayfs/dir.c:779`)。
- 删除:`ovl_unlink()`(`fs/overlayfs/dir.c:997`)/`ovl_create_over_whiteout()`(`fs/overlayfs/dir.c:493`),必要时在 upper 创建 whiteout(字符设备 0/0)或 xattr whiteout;`ovl_cleanup_whiteouts()`(`fs/overlayfs/readdir.c:1158`)。
- 重命名:`ovl_rename()`(`fs/overlayfs/dir.c:1371`)处理跨层 rename,可能需要 copy-up 源和目标目录、处理 redirect_dir 与 index。
- 目录读取:`ovl_iterate()`(`fs/overlayfs/readdir.c:940`)合并 upper 与 lower 的目录项,缓存合并结果(`ovl_dir_read()`,`fs/overlayfs/readdir.c:375`)。
- 属性:`ovl_getattr()`(`fs/overlayfs/inode.c:171`)、`ovl_setattr()`(`fs/overlayfs/inode.c:21`)、`ovl_permission()`(`fs/overlayfs/inode.c:306`)。

## 4. 关键代码走读

### 4.1 `fs/overlayfs/namei.c:1428(ovl_lookup)` 主体

```c
	struct ovl_fs *ofs = OVL_FS(dentry->d_sb);
	struct ovl_entry *poe = OVL_E(dentry->d_parent);
	bool check_redirect = ovl_redirect_follow(ofs);
	struct ovl_lookup_ctx ctx = {
		.dentry = dentry,
	};
	struct ovl_lookup_data d = {
		.sb	= dentry->d_sb,
		.dentry = dentry,
		.name	= dentry->d_name,
		.last	= check_redirect ? false : !ovl_numlower(poe),
	};

	if (dentry->d_name.len > ofs->namelen)
		return ERR_PTR(-ENAMETOOLONG);

	with_ovl_creds(dentry->d_sb)
		err = ovl_lookup_layers(&ctx, &d);
	/* ... 清理中间结果 ... */
	return d_splice_alias(ctx.inode, dentry);
```

要点:`ovl_lookup_layers()` 逐层查找并把结果填入 `ctx`;`with_ovl_creds()` 使用挂载时的凭据执行 lower 查找,避免调用者凭据影响;`d.last` 控制 redirect_dir 的跟随深度。

### 4.2 `fs/overlayfs/copy_up.c:935(ovl_do_copy_up)` 决策

```c
	if (ovl_need_index(c->dentry)) {
		c->indexed = true;
		if (S_ISDIR(c->stat.mode))
			c->workdir = ovl_indexdir(c->dentry->d_sb);
		else
			to_index = true;
	}
	/* ... */
	if (to_index) {
		c->destdir = ovl_indexdir(c->dentry->d_sb);
		err = ovl_get_index_name(ofs, origin, &c->destname);
		/* ... */
	} else if (WARN_ON(!c->parent)) {
		err = -EIO;
	} else {
		take_dentry_name_snapshot(&name, c->dentry);
		c->destname = name.name;
		ovl_start_write(c->dentry);
		err = ovl_set_impure(c->parent, c->destdir);
		ovl_end_write(c->dentry);
	}
	/* Should we copyup with O_TMPFILE or with workdir? */
	if (S_ISREG(c->stat.mode) && ofs->tmpfile)
		/* ... 走 O_TMPFILE 路径 ... */
```

要点:需要 index 时直接复制到 indexdir 再硬链接到 upper;普通文件优先 `O_TMPFILE`(减少 workdir 可见性窗口);目录 copy-up 需要先确保父目录已在 upper。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_OVERLAY_FS` | 编译 overlayfs |
| `CONFIG_OVERLAY_FS_REDIRECT_DIR` | 目录重定向 xattr |
| `CONFIG_OVERLAY_FS_INDEX` | 索引目录(硬链接跨层一致性) |
| `CONFIG_OVERLAY_FS_METACOPY` | 仅元数据 copy-up |
| `CONFIG_OVERLAY_FS_XINO_AUTO` | 自动生成 inode 号位图 |

挂载选项:`lowerdir=`、`upperdir=`、`workdir=`、`redirect_dir=on/off/follow`、`index=on/off`、`metacopy=on/off`、`uuid=on/off`、`xino=on/off/auto`。

## 6. 与其他模块的交互

- **backing-file/FS_STACK**:`fs/backing-file.c` 提供叠加文件操作的安全转发,见 [00-fs-overview.md](./00-fs-overview.md) 的 `CONFIG_FS_STACK`。
- **VFS 挂载**:`ovl_fs_type`、`d_splice_alias()`,见 [../vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md)。
- **fsverity**:overlayfs 支持 verity 数据 copy-up。
- **user namespace**:`FS_USERNS_MOUNT` 允许非特权容器挂载。

## 7. 参考资料

- `Documentation/filesystems/overlayfs.rst`
- `fs/overlayfs/ovl_entry.h` 对各 xattr 的说明
