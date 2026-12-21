# 13 磁盘配额(quota)

> **对应源码**:`fs/quota/dquot.c`、`fs/quota/quota.c`、`fs/quota/quota_v1.c`、`fs/quota/quota_v2.c`、`include/linux/quota.h`、`include/linux/quotaops.h`
> **内核版本**:v7.3.9

## 1. 概述

配额子系统为用户(USRQUOTA)、组(GRPQUOTA)和项目(PRJQUOTA)分别统计已用块数与 inode 数,并在超限时拒绝分配。内核中的核心对象是 `struct dquot`:每个 (superblock, kqid) 组合对应一个 dquot,带引用计数、使用量、硬/软限制和宽限时间。配额可以由文件系统自己实现(ext4 使用 vfs 配额助手、XFS 有独立的 `xfs_dquot`),也可以使用通用 quota 文件格式(v1/v2)。`quotactl(2)`/`quotactl_fd(2)` 负责开关配额、查询与设置限制。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct dquot` | `include/linux/quota.h:296` | 单个配额对象:`dq_id`(kqid)、`dq_dqb`(使用量/限制)、`dq_flags`(`DQ_MOD`/`DQ_BLKS`…)、`dq_count`、`dq_lock`、哈希/inuse 链表 |
| `struct mem_dqinfo` | `include/linux/quota.h:222` | 每类配额(superblock 级)信息:格式操作、限额文件 inode、脏数据块列表、宽限时间 |
| `struct quota_info` | `include/linux/quota.h:521` | superblock 的配额总控:`info[MAXQUOTAS]`、`flags`、`dq_op`(回调表) |

`kqid` 由 `make_kqid()` 构造,包含 id 类型(USR/GRP/PRJ)与数值;在用户命名空间中还会做映射。

## 3. 核心流程

### 3.1 开关配额

```text
quotactl(2) / quotactl_fd(2)       fs/quota/quota.c:917 / :973
  └─ do_quotactl()                 fs/quota/quota.c:767
       ├─ Q_QUOTAON  → quota_enable()   fs/quota/quota.c:313
       │    └─ 读配额文件/格式,add_dquot_ref()  fs/quota/dquot.c:1047
       ├─ Q_QUOTAOFF → quota_disable()  fs/quota/quota.c:324
       │    └─ remove_dquot_ref()        fs/quota/dquot.c:1104
       ├─ Q_GETQUOTA → quota_getquota()  fs/quota/quota.c:201
       ├─ Q_SETQUOTA → quota_setquota()  fs/quota/quota.c:287
       ├─ Q_GETINFO  → quota_getinfo()   fs/quota/quota.c:119
       ├─ Q_SETINFO  → quota_setinfo()   fs/quota/quota.c:147
       └─ Q_XGETQUOTA/Q_XSETQUOTA → quota_getxquota()/quota_setxquota()
```

### 3.2 dquot 生命周期与记账

```text
inode 首次写 → dquot_initialize()  fs/quota/dquot.c:1522
  └─ 为 inode 的 uid/gid/project 各 dqget() 一个 dquot
dqget()                    fs/quota/dquot.c:950
  ├─ 哈希查找 find_dquot()
  ├─ 未命中:分配 dquot、挂入 inuse/hash 链表
  └─ sb->dq_op->acquire_dquot() 从配额文件读入
分配块 → __dquot_alloc_space()  fs/quota/dquot.c:1638
  └─ 检查硬/软限制与宽限时间,更新 dq_dqb.dqb_curspace
分配 inode → dquot_alloc_inode()  fs/quota/dquot.c:1709
释放 → __dquot_free_space()   fs/quota/dquot.c:1838
     dquot_free_inode()      fs/quota/dquot.c:1895
所有权变更 → dquot_transfer() fs/quota/dquot.c:2082
写回 → dquot_commit()        fs/quota/dquot.c:527
     dquot_write_dquot()     fs/quota/dquot.c:695
释放引用 → dqput()           fs/quota/dquot.c:880
```

`dquot_initialize()` 把 inode 关联到对应 dquot(按需);真正记账发生在 `__dquot_alloc_space()`:它检查硬限制(立即失败)、软限制(启动/检查宽限计时器),并更新 `dquot->dq_dqb.dqb_curspace`。超限时返回 `-EDQUOT`。

### 3.3 同步与写回

`dquot_scan_active()`(`fs/quota/dquot.c:654`)遍历活跃 dquot,把脏对象写回配额文件;`mark_info_dirty()`(`fs/quota/dquot.c:468`)标记 superblock 级元数据脏。配额文件本身通过 `dq_op->write_info`/`commit_dqblk` 回调写回。

## 4. 关键代码走读

### 4.1 `fs/quota/dquot.c:950(dqget)` 查找/创建

```c
	dquot = find_dquot(hashent, sb, qid);
	if (!dquot) {
		if (!empty) {
			spin_unlock(&dq_list_lock);
			empty = get_empty_dquot(sb, qid.type);
			if (!empty)
				schedule();	/* Try to wait for a moment... */
			goto we_slept;
		}
		dquot = empty;
		empty = NULL;
		dquot->dq_id = qid;
		/* all dquots go on the inuse_list */
		put_inuse(dquot);
		/* hash it first so it can be found */
		insert_dquot_hash(dquot);
		spin_unlock(&dq_list_lock);
		dqstats_inc(DQST_LOOKUPS);
	} else {
		__dqgrab(dquot);
		spin_unlock(&dq_list_lock);
		dqstats_inc(DQST_CACHE_HITS);
		dqstats_inc(DQST_LOOKUPS);
	}
	/* Wait for dq_lock - after this we know that either dquot_release() is
	 * already finished or it will be canceled due to dq_count > 0 test */
	wait_on_dquot(dquot);
	/* Read the dquot / allocate space in quota file */
	if (!dquot_active(dquot)) {
		int err;

		err = sb->dq_op->acquire_dquot(dquot);
		/* ... */
	}
```

要点:为避免在锁内分配内存,`dqget()` 先释放锁分配一个空 dquot 再重试;哈希插入在释放锁前完成,保证并发查找可见;`wait_on_dquot()` 等待正在释放的 dquot 结束,`acquire_dquot()` 从配额文件读入。

### 4.2 `fs/quota/dquot.c:1522(dquot_initialize)` 逻辑要点

```text
dquot_initialize(inode)
  ├─ 若 sb 未启用任何配额类型,直接返回 0
  ├─ 读取 inode 的 uid/gid/project id
  ├─ 对每个启用的类型: dqget(sb, kqid) 赋给 inode->i_dquot[type]
  └─ 失败时回滚已获取的 dquot
```

要点:配额是惰性初始化的——只有第一次需要记账(分配/释放/所有权变更)时才把 dquot 挂到 inode 上;`i_dquot[]` 数组在 `struct inode` 中,保存 USR/GRP/PRJ 三个指针。

## 5. 配置与开关

| Kconfig | 位置 | 影响 |
| ------- | ---- | ---- |
| `CONFIG_QUOTA` | `fs/quota/Kconfig:6` | 通用配额支持 |
| `CONFIG_QFMT_V1` / `CONFIG_QFMT_V2` | `fs/quota/Kconfig:48`(V2) | 配额文件格式 |
| `CONFIG_QUOTA_NETLINK_INTERFACE` | `fs/quota/Kconfig` | 超限 netlink 通知 |
| `CONFIG_XFS_QUOTA` / ext4 的 `CONFIG_QUOTA` | 各文件系统 | 文件系统侧配额 |

`quotactl(2)` 的 cmd 由 `QCMD(cmd, type)` 组合而成;`Q_SYNC`、`Q_GETSTATS` 等命令不需要指定 id。

## 6. 与其他模块的交互

- **VFS**:`fs/super.c` 在挂载/卸载时调用配额的 `quota_enable/disable`;`inode_operations` 的 setattr/权限路径可能触发 `dquot_transfer()`。
- **ext4/XFS**:文件系统通过 `dquot_operations`/`dq_op` 接入通用层或自管配额。
- **netlink**:超限事件经 `quota_netlink` 发送(若启用)。
- **proc/sys**:配额统计通过 `/proc/sys/fs/quota/` 暴露(若启用)。

## 7. 参考资料

- `Documentation/filesystems/quota/`
- `include/linux/quota.h` 中对 `DQ_*` 标志与 `struct dquot` 字段的注释
