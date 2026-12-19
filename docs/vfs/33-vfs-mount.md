# 33 VFS 挂载树与挂载命名空间:vfsmount、mount/umount 与新 mount API

> **对应源码**:`fs/namespace.c`、`fs/mount.h`、`fs/pnode.c`、`fs/super.c`、`fs/fs_context.c`、`include/linux/mount.h`、`include/linux/ns_common.h`、`include/linux/fs_pin.h`
> **内核版本**:v7.3.9

## 1. 概述

[31-vfs-superblock.md](./31-vfs-superblock.md) 讲的 `super_block` 是"**文件系统实例**",它不知道自己被挂在目录树的哪个位置。把一个 sb 的根 dentry 接到另一个 dentry 上、记录"从哪里能看到它"、维护每个挂载点自己的 `nosuid`/`ro`/`noatime` 属性,是**挂载树(mount tree)** 的职责。参与其中的对象有三层:

| 对象 | 定义位置 | 代表什么 | 数量关系 |
| ---- | -------- | -------- | -------- |
| `struct vfsmount` | `include/linux/mount.h:60` | 对外的、被 `struct path`/`struct file` 引用的轻量视图:`mnt_root`、`mnt_sb`、`mnt_flags`、`mnt_idmap` | 嵌在 `struct mount` 的第一个字段位置,对外指针 `&mnt->mnt` |
| `struct mount` | `fs/mount.h:48` | 挂载树中的**节点**:父挂载、挂载点 dentry、子挂载链表、namespace 归属、传播关系、引用计数 | 一个 sb 可对应多个 mount(多次挂载、bind mount) |
| `struct mnt_namespace` | `fs/mount.h:14` | 一个进程组看到的**整棵挂载树**(`nsproxy->mnt_ns`),含 rbtree 索引与 event 计数 | `clone(CLONE_NEWNS)`/`unshare`/`setns` 时复制 |

路径查找跨越挂载点时,用的是 `(父 vfsmount, 挂载点 dentry) → 子 vfsmount` 的哈希查找(`__lookup_mnt()`,见 [32-vfs-namei.md](./32-vfs-namei.md) 3.6);本篇讲这棵树怎样被**构建、查询、复制与拆除**:

1. 数据结构:`vfsmount`/`mount`/`mnt_namespace`/`mountpoint` 与三把全局锁;
2. `mount(2)`:从 `path_mount()` 到 `attach_recursive_mnt()` 的完整链路,以及 remount/bind/move/change-type 四个分支;
3. `umount(2)`:`do_umount()` → `umount_tree()` → `mntput()` → `cleanup_mnt()` → `deactivate_super()`;
4. 写访问保护 `mnt_want_write()` 与 `WRITE_HOLD`;
5. 新 mount API(`fsopen`/`fsconfig`/`fsmount`/`move_mount`/`open_tree`/`mount_setattr`)与匿名挂载命名空间;
6. 命名空间复制与 `pivot_root()`/`chroot`。

> **与经典资料不同**:当前源码树的 `struct mount` 多了 `mnt_cover`/`mnt_covers`(卸载父挂载时在挂载点留下的"替身",由 `nullfs` 的目录或普通文件充当,`__lookup_mnt()` 的注释)、`overmount`(直接指向盖在 `mnt_root` 上的那个挂载,`topmost_overmount()`)、`mnt_ns_visible`(`SB_I_USERNS_VISIBLE`);`struct mnt_namespace` 用 **rbtree**(`ns->mounts`,按 `mnt_id_unique` 排序)而不是链表组织挂载,并区分匿名命名空间(`is_anon`)。旧文档里"挂载点靠 `mnt_hash` 链表 + `namespace_sem` 保护"的描述仍成立,但挂载树的遍历与 `statmount()`/`listmount()` 已经改走 rbtree。

## 2. 关键数据结构

### 2.1 `struct vfsmount`:对外视图

`include/linux/mount.h:60`:

```c
struct vfsmount {
	struct dentry *mnt_root;         /* 被挂载树的根(bind mount 时可以是子目录) */
	struct super_block *mnt_sb;      /* 所属 sb */
	int mnt_flags;                   /* MNT_*:nosuid/nodev/noexec/atime/readonly/nosymfollow + 内部位 */
	struct mnt_idmap *mnt_idmap;     /* idmapped mount 的 uid/gid 映射 */
};
```

它是 `struct path.mnt`、`file->f_path.mnt` 的类型,通过 `real_mount()`(`fs/mount.h:131`,`container_of`)取回外层 `struct mount`。`mnt_flags` 中只有 `MNT_USER_SETTABLE_MASK` 的位来自用户;`MNT_INTERNAL_FLAGS`(`MNT_INTERNAL|DOOMED|SYNC_UMOUNT|LOCKED|UMOUNT`)是内核状态。

### 2.2 `struct mount`:挂载树节点

`fs/mount.h:48`,按用途分组:

| 分组 | 字段 | 含义 / 保护 |
| ---- | ---- | ---------- |
| 对外 | `mnt` | 内嵌的 `struct vfsmount` |
| 树形 | `mnt_parent`、`mnt_mountpoint`、`mnt_mp` | 父挂载、挂载点 dentry、挂载点对象;根挂载 `mnt_parent == mnt`(`mnt_has_parent()` 判假) |
| | `mnt_mounts`(子挂载链表头)、`mnt_child`(兄弟链表节点) | 子树遍历 `next_mnt()`(`fs/namespace.c:1193`) |
| | `overmount` | 盖在本挂载 **根** 上的那个子挂载(`make_visible()` 设置);`where_to_mount()`/`topmost_overmount()` 用它一次跳到最上层 |
| 索引 | `mnt_hash` | `mount_hashtable` 的节点,键为 `(父 vfsmount, 挂载点 dentry)`;`__lookup_mnt()` 查它 |
| | `mnt_node`(与 `mnt_rcu`/`mnt_llist` 共用) | `mnt_ns->mounts` rbtree 节点(`mnt_add_to_ns()`);`RB_EMPTY_NODE` 表示"未附着"(`mnt_ns_attached()`) |
| | `mnt_mp_list` / `mnt_umount` | 同一挂载点上的挂载链 / 已卸载挂载链(`namespace_unlock()` 处理) |
| 引用 | `mnt_pcp`(SMP)/`mnt_count` | percpu 的 `mnt_gets`/`mnt_puts`/`mnt_writers`;`mnt_get_count()` 汇总 |
| sb 关联 | `mnt_next_for_sb`、`mnt_pprev_for_sb` | `sb->s_mounts` 链表(`mnt_add_instance()`,`fs/namespace.c:710`);**`mnt_pprev_for_sb` 的最低位被借作 `WRITE_HOLD`**(`set_write_hold()`,见 3.11) |
| 身份 | `mnt_devname` | `/proc/mounts` 第一列(`/dev/sda1`、`none`…) |
| | `mnt_id`、`mnt_id_unique`、`mnt_group_id` | 可复用的小 id、重启内唯一的 id、共享组 id |
| | `mnt_t_flags` | `T_SHARED`/`T_UNBINDABLE`/`T_MARKED`/`T_UMOUNT_CANDIDATE`(`namespace_sem` 保护) |
| | `mnt_ns` | 所属 `mnt_namespace`;`NULL` = 已分离/已卸载,`MNT_NS_INTERNAL`(`ERR_PTR(-EINVAL)`) = `kern_mount()` 的长期内核挂载。`is_mounted()` = 既非 NULL 也非 INTERNAL |
| | `mnt_ns_visible` | `ns->mnt_visible_mounts` 链表节点(`FS_USERNS_MOUNT_RESTRICTED` 类型的根挂载) |
| 传播 | `mnt_share`(循环链表)、`mnt_slave_list`/`mnt_slave`、`mnt_master`、`mnt_group_id` | shared/subtree 传播,见 `Documentation/filesystems/sharedsubtree.rst` 与 `fs/pnode.c` |
| 生命周期 | `mnt_list`、`mnt_expire`、`mnt_expiry_mark`、`mnt_pins`、`mnt_cover`/`mnt_covers` | `umount_tree()` 的临时链、自动卸载过期链、`fs_pin`、卸载替身 |
| 通知 | `to_notify`、`prev_ns`、fsnotify 字段 | mount/unmount/move 事件 |

### 2.3 `struct mnt_namespace`:进程看到的挂载树

`fs/mount.h:14`:

| 字段 | 含义 |
| ---- | ---- |
| `ns` | `struct ns_common`:`setns`/`nsfs` 所需 |
| `root` | 命名空间的根挂载(`init_mnt_ns.root` 是 nullfs) |
| `mounts`、`mnt_last_node`、`mnt_first_node` | 按 `mnt_id_unique` 排序的 **rbtree**,`listmount()` 正反向遍历,`statmount()` 用 `mnt_find_id_at()` 二分 |
| `user_ns`、`ucounts` | 拥有者 user namespace 与 `UCOUNT_MNT_NAMESPACES` 配额 |
| `poll`、`event` | `/proc/mounts` 的 poll 支持;`event` 在每次挂载树变化时更新(`touch_mnt_namespace()`) |
| `seq_origin` | 匿名命名空间来源的"源命名空间序号",`check_anonymous_mnt()` 用它判断调用者是否有权使用 |
| `nr_mounts`、`pending_mounts` | 挂载数(受 `fs.mount-max` 限制,`count_mounts()`)与传播过程中的预留数 |
| `passive` | 被动引用计数(`ns_ref_get`/`ns_ref_put`);最后一个被动引用释放时 `put_mnt_ns()` 卸载整棵树 |
| `is_anon` | 匿名命名空间:`open_tree(OPEN_TREE_CLONE)`/`fsmount()` 产生的"游离挂载树",不属于任何进程 |

### 2.4 挂载点:`struct mountpoint` 与 `struct pinned_mountpoint`

- `struct mountpoint`(`fs/mount.h:41`):`m_hash`(全局 `mountpoint_hashtable`,按 dentry 哈希)、`m_dentry`、`m_list`(挂在此点上的所有 `struct mount`)、`m_covers`(卸载子挂载留下的替身)。一个 dentry 第一次被当作挂载点时 `get_mountpoint()` 分配它并 `d_set_mounted()`(`fs/dcache.c:1616`:持 `rename_lock` 与 `d_set_mounted_lock`,检查所有祖先未 `d_unhashed`,置 `DCACHE_MOUNTED`);最后一个挂载离开时 `maybe_free_mountpoint()` 清 `DCACHE_MOUNTED` 并释放。
- `struct pinned_mountpoint`(`fs/namespace.c:903`):`{node, mp, parent}`。`do_lock_mount()` 把 `node` 挂进 `mp->m_list`,使挂载点在操作期间不会被释放,**持它相当于持有一把"挂载点锁"**,由 `__unlock_mount()` 归还(`inode_unlock` → `unpin_mountpoint` → `namespace_unlock`)。

### 2.5 全局数据与锁

| 名称 | 类型 | 作用 |
| ---- | ---- | ---- |
| `mount_hashtable` | hashtable | `(父 vfsmount, 挂载点 dentry)` → `struct mount`(挂载可多个堆叠) |
| `mountpoint_hashtable` | hashtable | dentry → `struct mountpoint` |
| `mount_lock` | seqlock | 保护 `mnt_hash`、`mnt_ns`、`mnt_flags`、`mnt_parent`/`mnt_mountpoint`、`s_mounts`;写者 `lock_mount_hash()`;读者 RCU + `read_seqbegin()` 复查(`legitimize_mnt()`)。锁序:**`mount_lock` 在 `namespace_sem` 之内** |
| `namespace_sem` | rwsem | 保护挂载树的**结构**(谁挂在谁下面、传播关系、`ns->mounts`);`namespace_lock()`/`guard(namespace_excl)`;读者 `guard(namespace_shared)`。锁序:**`i_rwsem`(挂载点 inode)在 `namespace_sem` 之外** |
| `event` | 全局计数器 | 每次挂载树变化 `event++` 并唤醒 `ns->poll` |
| `sysctl_mount_max` | `/proc/sys/fs/mount-max` | 每个命名空间的挂载数上限(默认 100000,`fs/namespace.c:42`/`2543`) |

### 2.6 `MNT_*` 与 `SB_*`/`MS_*` 的对应

`path_mount()` 把用户 flags 拆成两份:`MS_NOSUID`→`SB_NOSUID`(sb 级,所有挂载共享)+ `MNT_NOSUID`(挂载点级)。只改挂载点属性(`mount -o remount,ro` 作用于 bind mount)只动 `MNT_*`;`do_remount()` 改 `SB_*` 时要求目标路径是 sb 的根(`path_mounted()` + 注释 "dir should be a physical root of filesystem")。`MNT_LOCK_READONLY`/`MNT_LOCK_NOSUID` 等 `MNT_LOCK_*` 位记录"在 user namespace 中创建该挂载时锁定的属性",`can_change_locked_flags()` 阻止子 namespace 解除它们。

## 3. 核心流程

### 3.1 初始化:`mnt_init()` → `init_mount_tree()`

`fs/namespace.c:6505`/`6434`:

1. `mnt_cache` slab、`mount_hashtable`/`mountpoint_hashtable`(`alloc_large_system_hash()`,可用 `mhash_entries=`/`mphash_entries=` 调整)、`kernfs_init()`、`sysfs_init()`、`fs_kobj`(即 `/sys/fs`)。
2. `init_mount_tree()` 按注释创建四个挂载:nullfs(id 1)、rootfs(id 2,盖在 nullfs 上)、内核线程专用的私有 nullfs `knullfs`(`SB_KERNMOUNT`,`kern_mount()`)、以及根在一个普通文件上的 `knullfs_file`。`init_task.nsproxy->mnt_ns = &init_mnt_ns`,root/pwd 指向 `knullfs`,所以 **kthread 从 nullfs 而不是 rootfs 开始**,不会误触发用户可见挂载点上的自动挂载。
3. `kern_mount(type)`(`fs/namespace.c:6548`)= `vfs_kern_mount(type, SB_KERNMOUNT, ...)` + `mnt_ns = MNT_NS_INTERNAL`:`kern_unmount()` 时先 `mnt_make_shortterm()`(把 `mnt_ns` 置 NULL)再 `synchronize_rcu()` 再 `mntput()`。

`vfs_kern_mount()`(`fs/namespace.c:1300`)是旧的内核内部挂载入口:`fs_context_for_mount()` → 解析 `source` 与 `data` → `fc_mount()`。

### 3.2 `mount(2)` 全链路

```mermaid
flowchart TD
    S["SYSCALL mount:4567<br/>copy_mount_string/copy_mount_options"] --> DM["do_mount:4354<br/>user_path_at(dir, LOOKUP_FOLLOW)"]
    DM --> PM["path_mount:4275<br/>security_sb_mount / may_mount<br/>sb_flags ← SB_*;mnt_flags ← MNT_*"]
    PM -->|MS_REMOUNT| RM["do_remount:3519 / do_reconfigure_mnt:3482"]
    PM -->|MS_BIND| LB["do_loopback:3131 → copy_tree/clone_mnt"]
    PM -->|MS_SHARED…| CT["do_change_type:3001"]
    PM -->|MS_MOVE| MV["do_move_mount_old:3864 → do_move_mount:3790"]
    PM -->|new mount| NM["do_new_mount:3952"]
    NM --> FCM["do_new_mount_fc:3919"]
    FCM --> F1["fc_mount:1280 = vfs_get_tree + vfs_create_mount"]
    F1 --> F2["security_sb_kern_mount / mount_too_revealing<br/>mnt_warn_timestamp_expiry"]
    F2 --> LK["LOCK_MOUNT → do_lock_mount:2860<br/>inode_lock(mp) → namespace_lock → get_mountpoint"]
    LK --> ADD["do_add_mount:3882<br/>拒绝同 sb 同根再挂、MNT_NOUSER、符号链接根"]
    ADD --> GR["graft_tree:2956 → attach_recursive_mnt:2649"]
    GR --> C1["count_mounts / propagate_mnt(共享对端)"]
    C1 --> C2["lock_mount_hash:umount_mnt 或 move_from_ns<br/>mnt_set_mountpoint → make_visible/commit_tree"]
    C2 --> U["unlock → namespace_unlock:1763<br/>synchronize_rcu_expedited"]
```

各步要点:

- **`path_mount()`**(`fs/namespace.c:4275`):`MS_MGC_MSK` 魔数丢弃;`MS_NOUSER` 拒绝;默认 `MNT_RELATIME`;`remount` 且未指定 atime 位则继承原挂载的 `MNT_ATIME_MASK`。
- **`do_new_mount()`**(`fs/namespace.c:3952`):`get_fs_type()`(找不到会 `request_module`)→ `FS_HAS_SUBTYPE` 处理 → `fs_context_for_mount()` → `fc->oldapi = true` → `vfs_parse_fs_string("subtype")`/`("source")` → `parse_monolithic_mount_data()` → `mount_capable()` → `do_new_mount_fc()`。`fs_context` 的细节见 [31-vfs-superblock.md](./31-vfs-superblock.md) 2.6、3.2。
- **`fc_mount()`**(`fs/namespace.c:1280`):`vfs_get_tree(fc)` 成功后 `up_write(&sb->s_umount)`(新建 sb 时 `alloc_super()` 以写锁持有它),再 `vfs_create_mount(fc)`(`fs/namespace.c:1260`):`alloc_vfsmnt(fc->source)` + `setup_mnt(mnt, fc->root)`(`fs/namespace.c:1237`:`atomic_inc(&sb->s_active)`、`mnt_sb`、`mnt_root = dget(root)`、`mnt_mountpoint = mnt_root`、`mnt_parent = mnt` 自环、`mnt_add_instance()` 挂进 `sb->s_mounts`)。`SB_KERNMOUNT` 时给 `MNT_INTERNAL`。此时 mount **尚未附着到任何地方**。
- **`do_lock_mount()`**(`fs/namespace.c:2860`):取得"挂载环境"——锁序为 **`inode_lock(挂载点 dentry)` → `namespace_lock()` → `get_mountpoint()`**;`where_to_mount()`(`fs/namespace.c:2808`)决定实际落在哪:若目标被盖,取 `topmost_overmount()` 的根;`beneath` 时取它的父。两阶段验证(拿 `namespace_sem` 前后各查一次 `where_to_mount()`),不一致则 `-EAGAIN` 重试。`cant_mount(dentry)`(`dont_mount()` 置位,如 sysfs 的 `s_restricted` 目录、knullfs 根)→ `-ENOENT`。
- **`do_add_mount()`**(`fs/namespace.c:3882`):`check_mnt(parent)` 要求父挂载在**当前**命名空间(除非是 `MNT_SHRINKABLE` 的自动挂载);**同一 sb 挂在同一 dentry 上 → `-EBUSY`**(防止 `mount /dev/sda1 /mnt` 两次);根是符号链接 → `-EINVAL`。
- **`graft_tree()`**(`fs/namespace.c:2956`):`SB_NOUSER` → `-EINVAL`;挂载点与被挂根的"是否目录"必须一致(`-ENOTDIR`);→ `attach_recursive_mnt()`。

### 3.3 `attach_recursive_mnt()`:把一棵树接到另一棵树上

`fs/namespace.c:2649`,新建挂载、bind mount、`move_mount` 共用:

```text
attach_recursive_mnt(source_mnt, dest)
  确定 user_ns:目标是匿名 ns 时以调用者 ns 为准(automount 跨 ns 传播的情形)
  预分配 root 挂载点(可能需要"挂在下面":mount --beneath)
  !moving → count_mounts(ns, source_mnt) 检查 fs.mount-max
  目标是 shared → invent_group_ids() + propagate_mnt(dest_mnt, dest_mp, source_mnt, &tree_list)
      把副本挂到所有共享对端的相同挂载点(fs/pnode.c:311)
  lock_mount_hash()
  moving(来源已附着)→ umount_mnt(source_mnt) 从原处摘下
  否则来源在匿名 ns → emptied_ns = source_mnt->mnt_ns;move_from_ns() 把整棵树摘出
  mnt_set_mountpoint(dest_mnt, dest_mp, source_mnt):设置 mnt_parent/mnt_mountpoint/mnt_mp
  对 tree_list 中每个副本:
      跨 user_ns 的副本 lock_mnt_tree()(置 MNT_LOCK_*/MNT_LOCKED,防止子 ns 解除属性)
      commit_tree(child):未附着则 mnt_add_to_ns()(写 mnt_ns、插 rbtree、nr_mounts += pending)
      make_visible():挂进 mount_hashtable 与父的 mnt_mounts;若盖在父根上置 parent->overmount
      touch_mnt_namespace()
      若目标处已有挂载 q:mnt_change_mountpoint(r, mp, q) 把原先在该挂载点上的 q 挪到新挂载的最上层之上(堆叠)
  unlock_mount_hash()
```

成功后调用者用 `retain_and_null_ptr(mnt)` 保留引用;失败时 `out_cleanup_ids` 用 `umount_tree(UMOUNT_SYNC)` 回滚副本。`namespace_unlock()` 看到 `emptied_ns` 后释放那个匿名命名空间。

### 3.4 挂载点查找:`__lookup_mnt()` 与 `lookup_mnt()`

`fs/namespace.c:832`:

```c
struct mount *__lookup_mnt(struct vfsmount *mnt, struct dentry *dentry)
{
	struct hlist_head *head = m_hash(mnt, dentry);
	hlist_for_each_entry_rcu(p, head, mnt_hash)
		if (&p->mnt_parent->mnt == mnt && p->mnt_mountpoint == dentry)
			return p;
	/* 父挂载本身已被卸载时,子挂载留下的 cover 顶上 */
	if (unlikely(data_race(mnt->mnt_flags) & MNT_UMOUNT)) {
		hlist_for_each_entry_rcu(cover, &real_mount(mnt)->mnt_covers, node)
			if (cover->dentry == dentry)
				return real_mount(d_is_dir(dentry) ? knullfs : knullfs_file);
	}
	return NULL;
}
```

- 调用者要么持 `mount_lock` 的自旋锁部分,要么在 RCU 下并在事后用 `read_seqretry(&mount_lock, seq)` 复查(namei 的 `__follow_mount_rcu()` 就是这样做的)。
- **cover 机制**:`umount_tree()` 卸载父挂载时,其子挂载若随父一起卸载,`leave_cover()` 把它的挂载点记到父的 `mnt_covers`;此后对父挂载点的查找返回 nullfs 替身而不是"下面被盖住的目录",保证已经拿到父挂载引用的进程看到的是一致的结果(例如 `umount -l` 后仍在访问旧树的进程)。`drop_cover()` 在父挂载点真正释放时清理。
- `lookup_mnt()`(`fs/namespace.c:858`):RCU + `legitimize_mnt()`(`fs/namespace.c:804`:`__legitimize_mnt()` 用 `mount_lock` 的 seqcount 验证 `mnt_ns` 未变并 `mntget`)返回带引用的 `vfsmount`,供 ref-walk 的 `__traverse_mounts()`、`path_is_mountpoint()` 等使用。

### 3.5 bind mount、move、传播类型、remount

| 操作 | 入口 | 核心函数 | 要点 |
| ---- | ---- | -------- | ---- |
| `mount --bind` | `do_loopback()`(`fs/namespace.c:3131`) | `kern_path(old, LOOKUP_FOLLOW\|LOOKUP_AUTOMOUNT)` → `LOCK_MOUNT` → `__do_loopback()`(`3101`):`recurse ? copy_tree() : clone_mnt()` → `graft_tree()` | `IS_MNT_UNBINDABLE` → `-EINVAL`;`mnt_ns_loop()` 防止 bind 一个 nsfs 文件造成环;`copy_tree()`(`2218`)递归复制子挂载并保持 `MNT_LOCKED`/过期链 |
| `mount --move` | `do_move_mount_old()`(`3864`)/`move_mount(2)` | `do_move_mount()`(`3790`):源在当前 ns 则必须可分离(非 `MNT_LOCKED`、父非 shared);源是匿名 ns 的根则必须整棵移动;`mount_is_ancestor()` 防 `-ELOOP`;→ `attach_recursive_mnt(moving=true)` | 不复制,只改 `mnt_parent`/`mnt_mountpoint` |
| `mount --make-shared/private/slave/unbindable` | `do_change_type()`(`3001`) | `flags_to_propagation_type()` 校验只传一个传播位;`may_change_propagation()`;`invent_group_ids()`;对(递归)每个挂载 `change_mnt_propagation()`(`fs/pnode.c:93`) | 只改传播关系,不动树形 |
| `mount -o remount` | `do_remount()`(`3519`) | `fs_context_for_reconfigure()` → `down_write(&sb->s_umount)` → `ns_capable(sb->s_user_ns, CAP_SYS_ADMIN)` → `reconfigure_super()`([31-vfs-superblock.md](./31-vfs-superblock.md) 3.8)→ `set_mount_attributes()` 改 `MNT_*` | 只改 `MNT_*` 时走 `do_reconfigure_mnt()`(`3482`),仅取 `s_umount` 读锁 |

### 3.6 `umount(2)`:从 `ksys_umount()` 到 `cleanup_mnt()`

```mermaid
flowchart TD
    U["SYSCALL umount:2129 → ksys_umount:2111<br/>flags 校验;LOOKUP_MOUNTPOINT[|LOOKUP_FOLLOW]"] --> PU["path_umount:2096"]
    PU --> CU["can_umount:2077<br/>may_mount / path_mounted / check_mnt / MNT_LOCKED"]
    CU --> DU["do_umount:1921"]
    DU -->|MNT_EXPIRE| EX["检查引用计数==2 且无子挂载;xchg mnt_expiry_mark → -EAGAIN"]
    DU -->|MNT_FORCE| FB["s_op->umount_begin(sb)(NFS 中断在途 RPC)"]
    DU -->|"卸载 current->fs->root 且非 DETACH"| RO["do_umount_root:1898<br/>remount-ro 而不是真的卸载"]
    DU --> NL["namespace_lock + lock_mount_hash<br/>重新 check_mnt / MNT_LOCKED / mnt_has_parent"]
    NL -->|MNT_DETACH 懒卸载| LA["umount_tree(mnt, UMOUNT_PROPAGATE)"]
    NL -->|"普通卸载"| SH["shrink_submounts(mnt) 收掉可过期的子挂载"]
    SH --> PB["propagate_mount_busy(mnt, 2)? 是 → -EBUSY"]
    PB --> SY["umount_tree(mnt, UMOUNT_PROPAGATE|UMOUNT_SYNC)"]
    LA --> UN["unlock + namespace_unlock:1763<br/>synchronize_rcu_expedited 对每个 unmounted mntput"]
    SY --> UN
    UN --> MP["mntput → mntput_no_expire_slowpath:1417<br/>MNT_DOOMED;mnt_del_instance;drop_cover"]
    MP --> TW["非内核线程:task_work(__cleanup_mnt)<br/>否则 delayed_mntput_work"]
    TW --> CM["cleanup_mnt:1382<br/>dput(mnt_root);deactivate_super(sb) → kill_sb"]
```

`umount_tree()`(`fs/namespace.c:1831`)是真正改树形的函数,**要求 `mount_lock` 写锁 + `namespace_sem` 写锁**:

1. `UMOUNT_PROPAGATE` → `propagate_mount_unlock()`;对子树中每个挂载置 `MNT_UMOUNT`,`mnt_ns_attached()` 的 `move_from_ns()`(摘出 rbtree),加入 `tmp_list`;
2. 从父的 `mnt_mounts` 摘掉 `mnt_child`;`UMOUNT_PROPAGATE` → `propagate_umount()` 把共享对端上的副本也加入;
3. `bulk_make_private()`;逐个:`nr_mounts--`、`WRITE_ONCE(p->mnt_ns, NULL)`、`UMOUNT_SYNC` 时置 `MNT_SYNC_UMOUNT`;有父则 `needs_cover()` 为真时 `leave_cover()`,再 `umount_mnt(p)`(`__umount_mnt()` 摘 `mnt_hash`、`mnt_mp_list`,`maybe_free_mountpoint()`),加入全局 `unmounted` 链;`mnt_notify_add()`。

`namespace_unlock()`(`fs/namespace.c:1763`)在释放 `namespace_sem` 后 `synchronize_rcu_expedited()`,再对 `unmounted` 中每个挂载 `mntput()`——这个引用就是挂载在树上期间持有那一个,所以只有 RCU 宽限期之后才可能归零,保证 RCU 读者不会访问已释放的 `struct mount`。

`mntput_no_expire()`(`fs/namespace.c:1467`):`rcu_read_lock()` 下若 `mnt_ns` 非 NULL 直接 `mnt_dec_count()`(还有树引用,不可能是最后一个);否则进入 `mntput_no_expire_slowpath()`:在 `mount_lock` 写锁下递减,为 0 则置 `MNT_DOOMED`、`mnt_del_instance()`、删除过期链、`drop_cover()`;然后**非内核线程**用 `task_work_add(TWA_RESUME)` 在返回用户态前执行 `__cleanup_mnt()` → `cleanup_mnt()`,内核线程走 `delayed_mntput_work`;`MNT_INTERNAL` 的内核挂载直接同步清理。`cleanup_mnt()`(`fs/namespace.c:1382`):`WARN_ON(mnt_get_writers(mnt))`、`mnt_pin_kill()`、`fsnotify_vfsmount_delete()`、`dput(mnt_root)`、**`deactivate_super(sb)`**(最后一个挂载消失时触发 `->kill_sb()`,见 [31-vfs-superblock.md](./31-vfs-superblock.md) 3.7)、`mnt_free_id()`、`call_rcu(delayed_free_vfsmnt)`。

两种语义:**`MNT_DETACH`(懒卸载)**只要挂载在当前 ns 中即可拆,正在使用旧树的进程继续用它们持有的引用;**普通卸载**要求 `propagate_mount_busy(mnt, 2)` 为假——引用计数为 2(父 + 本次 sys_umount)且传播对端都不忙,否则 `-EBUSY`;`MNT_EXPIRE` 只在"未被访问过"(`mnt_expiry_mark` 已置且计数为 2)时真正卸载,否则返回 `-EAGAIN`,供 `autofs` 等用过期机制。

`__detach_mounts()`(`fs/namespace.c:2034`)处理 `rmdir`/`unlink`/`d_drop` 导致挂载点 dentry 消失的情形:先 `d_drop(dentry)` 再对每个挂在该 dentry 上的挂载 `umount_tree(UMOUNT_COVER)`。

### 3.7 写访问:`mnt_want_write()` 与 `WRITE_HOLD`

文件系统写操作前要同时保证两件事:**sb 没被冻结**(`sb_start_write()`,见 [31-vfs-superblock.md](./31-vfs-superblock.md) 2.7)和**挂载/超级块没有在此期间变只读**(`mnt_want_write()`,`fs/namespace.c:527` = `sb_start_write()` + `mnt_get_write_access()`)。

`mnt_get_write_access()`(`fs/namespace.c:469`):

```c
	preempt_disable();
	mnt_inc_writers(mnt);              /* percpu 计数 +1 */
	smp_mb();                          /* 必须先于对 WRITE_HOLD 的读取可见 */
	while (__test_write_hold(READ_ONCE(mnt->mnt_pprev_for_sb)))
		cpu_relax();                /* 有人正在清点写者,等它数完 */
	smp_rmb();                         /* 与 sb_start_ro_state_change() 配对 */
	if (mnt_is_readonly(m)) {          /* s_readonly_remount 或 MNT_READONLY/SB_RDONLY */
		mnt_dec_writers(mnt);
		ret = -EROFS;
	}
	preempt_enable();
```

对端 `mnt_hold_writers()`(`fs/namespace.c:645`):在 `mount_locked_reader` 下置 `WRITE_HOLD`,`smp_mb()`,然后 `mnt_get_writers()` **先累加 puts 再累加 gets**,若大于 0 返回 `-EBUSY`(还有在途写者),否则调用者可以安全地把挂载改为只读(`mnt_make_readonly()`、`sb_prepare_remount_readonly()`)。`WRITE_HOLD` 偷用了 `mnt_pprev_for_sb` 的最低位,所以不需要额外字段。`mnt_want_write_file()`/`mnt_get_write_access_file()` 对已经以写方式打开(`FMODE_WRITER`)的文件跳过计数——open 时已经持有一份。umount 的 `-EBUSY` 判定也依赖这些计数:`propagate_mount_busy()` 检查的是 `mnt_get_count()` 而非写者,写者由 `cleanup_mnt()` 的 `WARN_ON(mnt_get_writers(mnt))` 兜底。

### 3.8 新 mount API:分离"创建 sb"、"创建挂载"、"附着"

旧 `mount(2)` 一次系统调用做完全部事情;新 API(`Documentation/filesystems/mount_api.rst`)把步骤拆开,每一步都可以失败、都可以被 `fsconfig()` 逐参数配置:

| 系统调用 | 做什么 | 关键代码 |
| -------- | ------ | -------- |
| `fsopen(type, flags)` | 创建 `fs_context`(`FS_CONTEXT_FOR_MOUNT`),返回一个 `fscontext_fops` 文件 | `fs/fs_context.c` |
| `fsconfig(fd, cmd, key, value, aux)` | 逐个设置参数(`FSCONFIG_SET_STRING` 等)、`FSCONFIG_CMD_CREATE` 触发 `vfs_get_tree()` | `vfs_parse_fs_param()` |
| `fsmount(fs_fd, flags, attr_flags)` | 为已创建的 sb **创建一个游离的 `struct mount`**,返回 `O_PATH` fd | `fs/namespace.c:4635`:`vfs_create_mount(fc)` → `alloc_mnt_ns(user_ns, anon=true)` 作为临时容器 → `dentry_open(&new_path, O_PATH)` 并置 `FMODE_NEED_UNMOUNT`(最后一个 fd 关闭时 `dissolve_on_fput()` 卸载它) |
| `open_tree(dfd, path, flags)` | 把现有挂载树(可 `OPEN_TREE_CLONE`)做成游离副本,返回 `O_PATH` fd | `vfs_open_tree()`(`3338`)→ `open_detached_copy()`(`3210`)→ `get_detached_copy()`(`3171`,`alloc_mnt_ns(anon=true)` + `copy_tree()`) |
| `move_mount(from_dfd, from_path, to_dfd, to_path, flags)` | 把游离挂载树(或已有挂载)接到目标挂载点;`MOVE_MOUNT_SET_GROUP` 设置传播组、`MOVE_MOUNT_BENEATH` 挂到下面 | `vfs_move_mount()`(`4753`)→ `do_move_mount()`;来源为空路径时用 `from_dfd` 的 `f_path` |
| `mount_setattr(dfd, path, flags, attr, usize)` | 修改挂载属性:`MOUNT_ATTR_RDONLY/NOSUID/…/IDMAP`、传播类型 | `do_mount_setattr()`(`5129`)、`do_idmap_mount()` |
| `open_tree_attr` | `open_tree` + `mount_setattr` 的组合 | `5393` |

匿名命名空间的作用:`fsmount()`/`open_tree()` 产生的游离树不属于任何进程的 `nsproxy`,放在一个 `is_anon` 的 `mnt_namespace` 中,通过 `O_PATH` fd 在进程间传递(`SCM_RIGHTS`)。`attach_recursive_mnt()` 把它接到位时,把 `emptied_ns` 指向这个匿名 ns,`namespace_unlock()` 释放它。`check_anonymous_mnt()`(`fs/namespace.c:1003`)用 `seq_origin` 保证只有同一来源命名空间的进程才能使用该游离树。

### 3.9 挂载命名空间的复制与切换

- `copy_mnt_ns(flags, ns, user_ns, new_fs)`(`fs/namespace.c:4423`):无 `CLONE_NEWNS` 时只 `get_mnt_ns()`;否则 `alloc_mnt_ns()`,在 `namespace_excl` 下 `copy_tree()`(或 `CLONE_EMPTY_MNTNS` 时只 `clone_mnt()` 根),跨 user namespace 时加 `CL_SLAVE`,并 `lock_mnt_tree()` 锁定副本(给已置位的 ro/nodev/nosuid/noexec/atime 加 `MNT_LOCK_*`,非根挂载再加 `MNT_LOCKED`,防止新 ns 内解除这些属性或卸载),然后**新老两棵树并行遍历**,把 `new_fs->root`/`pwd` 指向的 `vfsmount` 替换成副本中的对应项,`mnt_add_to_ns()` 逐个加入新 ns。
- `put_mnt_ns()`(`fs/namespace.c:6538`):最后一个被动引用 → `emptied_ns = ns` → `umount_tree(ns->root, 0)`。
- `pivot_root(new_root, put_old)`(`fs/namespace.c:4968` → `path_pivot_root()` `4871`):切换根挂载,`init` 切换到真正根文件系统时使用;`chroot()` 只改 `fs->root`,`current_chrooted()`(`6591`)供 `copy_mnt_ns()` 的 `CLONE_EMPTY_MNTNS` 检查 `CAP_SYS_CHROOT`。
- `setns(fd, CLONE_NEWNS)`:通过 nsfs 的 `mntns_operations`,把 `nsproxy->mnt_ns` 换成目标;`mntns_install()`(`fs/namespace.c:6738`)用 `vfs_path_lookup(..., "/", LOOKUP_DOWN, &root)` 取新命名空间的根(根被覆盖时跟到最上层)并重设 `fs->root`/`pwd`;`mnt_ns_from_dentry()`/`is_mnt_ns_file()` 识别 nsfs 中的命名空间文件,`mnt_ns_loop()` 防止 bind 它造成环。

### 3.10 遍历与导出:`/proc/[pid]/mounts`、`statmount()`、`listmount()`

- `mounts_op`(`m_start`/`m_next`/`m_show`,`fs/namespace.c:1610`–`1671`):在 `namespace_shared` 下按 rbtree 正向遍历,`m_show()` 调 `proc_mounts->show()`,即 `fs/proc_namespace.c` 中的 `show_vfsmnt()`(第一、二列 + `s_op->show_options()`/`show_devname()`/`show_path()`)或 `show_mountinfo()`(含传播关系与 `mnt_id`);`ns->poll` + `ns->event` 让 `poll()` 能感知挂载变化。
- `statmount(2)`(`6179`)/`listmount(2)`(`6343`):按 `mnt_id` 的二分查找(`mnt_find_id_at()`,`1563`)取出 `kstatmount`,支持按 `mnt_ns_id` 查询其他命名空间;字段由一组 `statmount_*()` 填充。它们是 `/proc/mounts` 的替代品,可扩展且不需要遍历整棵树。

## 4. 关键代码走读

### 4.1 `fs/namespace.c:1260(vfs_create_mount)` 与 `fs/namespace.c:1237(setup_mnt)`

```c
struct vfsmount *vfs_create_mount(struct fs_context *fc)
{
	struct mount *mnt;

	if (!fc->root)
		return ERR_PTR(-EINVAL);
	mnt = alloc_vfsmnt(fc->source);
	if (!mnt)
		return ERR_PTR(-ENOMEM);
	if (fc->sb_flags & SB_KERNMOUNT)
		mnt->mnt.mnt_flags = MNT_INTERNAL;
	setup_mnt(mnt, fc->root);
	return &mnt->mnt;
}

static void setup_mnt(struct mount *m, struct dentry *root)
{
	struct super_block *s = root->d_sb;

	atomic_inc(&s->s_active);              /* mount 持有 sb 的活跃引用 */
	m->mnt.mnt_sb = s;
	m->mnt.mnt_root = dget(root);
	m->mnt.mnt_mountpoint = m->mnt.mnt_root;
	m->mnt_parent = m;                     /* 自环:尚未附着 */
	guard(mount_locked_reader)();
	mnt_add_instance(m, s);                /* 挂进 sb->s_mounts */
}
```

- `alloc_vfsmnt()`(`fs/namespace.c:314`)分配 `mnt_cover`、`mnt_id`(`mnt_alloc_id()`)、`mnt_devname`、percpu 计数(初始 gets = 1),并把 `mnt_idmap` 设为 `&nop_mnt_idmap`。
- 这里的 `atomic_inc(&s->s_active)` 就是 [31-vfs-superblock.md](./31-vfs-superblock.md) 2.2 中"每个 mount 一份活跃引用"的来源;对应的释放是 `cleanup_mnt()` 的 `deactivate_super()`。
- 返回的 `vfsmount` 带一个引用,由 `fc_mount()` 的调用者持有,直到 `do_add_mount()` 成功后 `retain_and_null_ptr()`(失败时 `__free(mntput)` 自动归还)。

### 4.2 `fs/namespace.c:1921(do_umount)` 的主体

```c
	namespace_lock();
	lock_mount_hash();

	/* Repeat the earlier racy checks, now that we are holding the locks */
	retval = -EINVAL;
	if (!check_mnt(mnt))
		goto out;
	if (mnt->mnt.mnt_flags & MNT_LOCKED)
		goto out;
	if (!mnt_has_parent(mnt)) /* not the absolute root */
		goto out;

	event++;
	if (flags & MNT_DETACH) {
		umount_tree(mnt, UMOUNT_PROPAGATE);
		retval = 0;
	} else {
		shrink_submounts(mnt);
		retval = -EBUSY;
		if (!propagate_mount_busy(mnt, 2)) {
			umount_tree(mnt, UMOUNT_PROPAGATE|UMOUNT_SYNC);
			retval = 0;
		}
	}
out:
	unlock_mount_hash();
	namespace_unlock();
	return retval;
```

- `MNT_LOCKED` 的挂载不能被用户卸载:它们是在 user namespace 中随父命名空间"带进来"的,或者是为了防止子 namespace 卸载关键挂载而由 `lock_mnt_tree()` 锁定的。
- `propagate_mount_busy(mnt, 2)` 中的 **2** = 父挂载的引用 + 本次 `sys_umount` 持有的引用;多出来的引用都意味着有人正在使用(`may_umount_tree()`/`may_umount()` 的逻辑相同,供 nfsd 判断导出目录是否可卸载)。
- 锁序 `namespace_lock()` → `lock_mount_hash()` 与 `do_lock_mount()` 一致;`umount_tree()` 在注释中明确要求这两把锁。

### 4.3 `fs/namespace.c:1831(umount_tree)` 的收集阶段

```c
	if (how & UMOUNT_PROPAGATE)
		propagate_mount_unlock(mnt);

	/* Gather the mounts to umount */
	for (p = mnt; p; p = next_mnt(p, mnt)) {
		VFS_WARN_ON_ONCE(p->mnt.mnt_flags & MNT_UMOUNT);
		p->mnt.mnt_flags |= MNT_UMOUNT;
		if (mnt_ns_attached(p))
			move_from_ns(p);                 /* 摘出 ns->mounts rbtree */
		list_add_tail(&p->mnt_list, &tmp_list);
	}
	/* Hide the mounts from mnt_mounts */
	list_for_each_entry(p, &tmp_list, mnt_list)
		list_del_init(&p->mnt_child);
	if (how & UMOUNT_PROPAGATE)
		propagate_umount(&tmp_list);         /* 共享对端上的副本一起卸 */
	bulk_make_private(&tmp_list);
```

- `next_mnt()` 是子树的先序遍历,`mnt_mounts`/`mnt_child` 两条链表构成森林。
- `propagate_umount()`(`fs/pnode.c:736`)会把 shared 对端上对应的副本也加入 `tmp_list`,这就是"在一个 namespace 里 umount,所有 peer group 成员里同时消失"的实现。

### 4.4 `fs/namespace.c:832(__lookup_mnt)`:见 3.4 代码

### 4.5 `fs/namespace.c:469(mnt_get_write_access)`:见 3.7 代码

## 5. 配置与开关

| 选项 / 开关 | 影响 |
| ----------- | ---- |
| `CONFIG_USER_NS` | `FS_USERNS_MOUNT`、`mount_too_revealing()`、`lock_mnt_tree()`、`MNT_LOCK_*`、匿名 ns 的 `seq_origin` 检查 |
| `CONFIG_FSNOTIFY` | 挂载事件的 `to_notify`/`prev_ns`、`fsnotify_vfsmount_delete()`、`fsnotify_mntns_delete()` |
| `CONFIG_SMP` | `mnt_pcp` percpu 计数;否则单个 `mnt_count`/`mnt_writers` |
| `CONFIG_SYSCTL` | `/proc/sys/fs/mount-max`(`fs_namespace_sysctls`,`fs/namespace.c:6796`) |
| 启动参数 `mhash_entries=`、`mphash_entries=` | 两张哈希表的桶数 |
| `CONFIG_PROC_FS`/`CONFIG_SYSFS` | `/proc/mounts`、`/sys/fs` |
| 挂载标志 `nosuid/nodev/noexec/noatime/nodiratime/relatime/strictatime/ro/nosymfollow`、`MOUNT_ATTR_IDMAP` | 对应 `MNT_*` 位,见 2.6 |

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| super_block | 每个 mount 持 `s_active`;`s_mounts` 用于 remount-ro 遍历写者;最后一个 mount 消失触发 `->kill_sb()`(见 [31-vfs-superblock.md](./31-vfs-superblock.md)) |
| dentry | 挂载点 dentry 的 `DCACHE_MOUNTED`(`d_set_mounted()`)、`mnt_root` 的引用、`is_subdir()`/`path_connected()`(见 [16-vfs-dentry.md](./16-vfs-dentry.md)) |
| 路径查找 | `__lookup_mnt()`/`lookup_mnt()`、`follow_down()`/`follow_up()`、`d_manage()`/`finish_automount()`(autofs)(见 [32-vfs-namei.md](./32-vfs-namei.md) 3.6) |
| fs_context | `fc_mount()`、`fs_context_for_reconfigure()`、`fsmount()` 的 `fscontext_fops`(见 [31-vfs-superblock.md](./31-vfs-superblock.md) 2.6) |
| 进程 / nsproxy | `current->nsproxy->mnt_ns`、`fs->root`/`pwd`、`clone`/`unshare`/`setns`、`pivot_root`/`chroot`(见 [04-process.md](../process/04-process.md)) |
| 传播(pnode) | `fs/pnode.c` 的 shared/slave 关系与 `propagate_mnt()`/`propagate_umount()`/`propagate_mount_busy()` |
| 写保护 | `mnt_want_write()` 族被 `open`、`unlink`、`rename`、`write` 等调用;`WRITE_HOLD` 与 `sb_start_ro_state_change()` 配合 |
| 块层 / fsnotify / LSM | `mount_too_revealing()`、`security_sb_mount()`/`security_sb_umount()`/`security_sb_kern_mount()`;mount 事件通知 |
| autofs / NFS | `d_manage()`/`d_automount()`、`MNT_EXPIRE`/`mark_mounts_for_expiry()`、`s_op->umount_begin()` |

## 7. 参考资料

- `Documentation/filesystems/mount_api.rst`:`fs_context` 与 `fsopen`/`fsconfig`/`fsmount`/`move_mount` 新 API。
- `Documentation/filesystems/sharedsubtree.rst`、`Documentation/filesystems/propagate_umount.txt`:shared/subtree 传播与 `propagate_umount()`。
- `Documentation/filesystems/porting.rst`:文件系统向新 API 迁移(改用 `get_tree_bdev()` 等接口)的说明。
- `Documentation/filesystems/locking.rst`:挂载相关锁(`mount_lock`/`namespace_sem`)与操作表的锁定规则。
- `Documentation/userspace-api/unshare.rst`:`CLONE_NEWNS`。
- `Documentation/admin-guide/sysctl/fs.rst`:`mount-max`。
- 相关文档:[31-vfs-superblock.md](./31-vfs-superblock.md)(sb 生命周期与 `kill_sb`)、[32-vfs-namei.md](./32-vfs-namei.md)(跨越挂载点)、[16-vfs-dentry.md](./16-vfs-dentry.md)(挂载点 dentry 的 `DCACHE_MOUNTED`)、[17-vfs-file.md](./17-vfs-file.md)(`FMODE_NEED_UNMOUNT` 与 `dissolve_on_fput()`)、[04-process.md](../process/04-process.md)(命名空间)。
