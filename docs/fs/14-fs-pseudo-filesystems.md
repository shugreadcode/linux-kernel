# 14 伪文件系统:proc、debugfs、tracefs、configfs、pstore 等

> **对应源码**:`fs/proc/`、`fs/debugfs/`、`fs/tracefs/`、`fs/configfs/`、`fs/pstore/`、`fs/nsfs.c`、`fs/pidfs.c`、`fs/ramfs/`、`fs/devpts/`、`fs/hugetlbfs/`、`mm/shmem.c`
> **内核版本**:v7.3.9

## 1. 概述

伪文件系统不对应磁盘上的数据,而是把内核对象(进程、调试接口、跟踪实例、配置项、崩溃记录、命名空间等)以文件接口暴露给用户态。它们的共同点是:实现 `file_system_type` 与 `fs_context_operations`,在 `fill_super` 中用 `simple_fill_super()`/`pseudo_fs_fill_super()` 或自定义 `dentry` 树建立根;inode 号与 dentry 通常由内核动态生成,不落盘。sysfs/kernfs 已在 [../driver/25-sysfs.md](../driver/25-sysfs.md) 讨论,本文覆盖其余主要伪文件系统。

## 2. 关键数据结构

| 结构体/对象 | 定义位置 | 作用 |
| ----------- | -------- | ---- |
| `struct proc_fs_info` | `include/linux/proc_fs.h:67` | proc 挂载的 pid namespace、`hide_pid` 等 |
| `struct proc_dir_entry` | `fs/proc/internal.h:31` | proc 目录树节点(名称、ops、parent、subdir 链表) |
| `struct tracefs_fs_info` | `fs/tracefs/inode.c:258` | tracefs 实例与挂载选项 |
| `struct config_item`/`config_group` | `include/linux/configfs.h:38` / `include/linux/configfs.h:77` | 用户态可创建/删除的配置对象 |
| `struct pstore_info` | `include/linux/pstore.h:181` | 后端(ramoops、efi-pstore 等)注册的记录接口 |
| pidfs inode/dentry | `fs/pidfs.c` | pidfd 背后的 inode 与 dentry |

## 3. 核心流程

### 3.1 procfs

```text
mount -t proc → proc_get_tree()        fs/proc/root.c:321
  └─ proc_fill_super()                 fs/proc/root.c:251
       ├─ 设置 s_op、根 inode
       └─ proc_root_init()             fs/proc/root.c:377 (内核启动时注册顶层条目)
查找:
  proc_root_lookup()                   fs/proc/root.c:415
  ├─ /proc/<pid> → proc_pid_lookup()   fs/proc/base.c:3480
  │    └─ find_task_by_pid_ns() → proc_pid_instantiate()
  │         └─ proc_pid_make_inode()   fs/proc/base.c:1923
  ├─ /proc/<pid>/fd → proc_readfd_common()  fs/proc/fd.c:243
  │    └─ proc_fd_instantiate()        fs/proc/fd.c:197
  └─ 其他条目 → proc_lookup_de()       fs/proc/generic.c:246
       └─ proc_pident_lookup()         fs/proc/base.c:2689
```

proc 的顶层条目(cpuinfo、meminfo、stat、sys/ 等)由 `proc_root_init()` 在 `start_kernel()` 中创建(`init/main.c:1189`);每个 `<pid>` 目录的 inode 在查找时按需生成,`proc_pid_make_inode()` 把 `task_struct` 绑定到 inode,`proc_pid_instantiate()` 负责 dentry 与 inode 的关联。

### 3.2 debugfs

```text
mount -t debugfs → debugfs_get_tree()  fs/debugfs/inode.c:286
  └─ get_tree_single(fc, debugfs_fill_super)
       └─ debugfs_fill_super()         fs/debugfs/inode.c:268
            └─ simple_fill_super() + debugfs_super_operations
创建文件:
  debugfs_create_file_unsafe()         fs/debugfs/inode.c:507
  debugfs_create_dir()                 fs/debugfs/inode.c:573
删除:
  debugfs_remove()                     fs/debugfs/inode.c:778
活跃引用:
  debugfs_file_get()/debugfs_file_put()  fs/debugfs/file.c:160 / :175
```

debugfs 的 dentry 默认带 `DCACHE_DONTCACHE`,不支持永久缓存;文件内容通过 `debugfs_full_proxy_file_operations` 转发到驱动提供的 `file_operations`。

### 3.3 tracefs / configfs / pstore

- tracefs:`tracefs_fill_super()`(`fs/tracefs/inode.c:464`)建立 `events/`、`trace`、`trace_pipe` 等文件;`tracefs_create_instance_dir()`(`fs/tracefs/inode.c:724`)为每个 trace instance 创建子目录。
- configfs:`configfs_fill_super()`(`fs/configfs/mount.c:61`),用户态 `mkdir` 触发 `config_group` 的创建,`rmdir` 触发析构。
- pstore:`pstore_fill_super()`(`fs/pstore/inode.c:413`)在挂载时调用 `pstore_get_records()`(`fs/pstore/inode.c:401`)读取后端记录;后端通过 `pstore_register()`(`fs/pstore/platform.c:466`)注册。

### 3.4 nsfs / pidfs

- `fs/nsfs.c`:为每个命名空间提供 `/proc/<pid>/ns/<type>` 与 `NS_GET_nsid` 等 ioctl;`ns_get_name()`(`fs/nsfs.c:370`)生成命名空间名称。
- `fs/pidfs.c`:pidfd 的 inode 与 dentry;`pidfd_show_fdinfo()`(`fs/pidfs.c:272`)输出 pid 信息。

### 3.5 ramfs/tmpfs/devpts/hugetlbfs

- ramfs(`fs/ramfs/`):最简单的内存文件系统,`simple_` 系列操作,常用于 initramfs。
- tmpfs:`shmem_init()`(`mm/shmem.c:5468`),基于 shmem 的页缓存文件系统,支持 swap。
- devpts(`fs/devpts/`):伪终端设备文件。
- hugetlbfs(`fs/hugetlbfs/`):大页文件系统。

## 4. 关键代码走读

### 4.1 `fs/proc/base.c:3480(proc_pid_lookup)`

```c
struct dentry *proc_pid_lookup(struct dentry *dentry, unsigned int flags)
{
	struct task_struct *task;
	unsigned tgid;
	struct proc_fs_info *fs_info;
	struct pid_namespace *ns;
	struct dentry *result = ERR_PTR(-ENOENT);

	tgid = name_to_int(&dentry->d_name);
	if (tgid == ~0U)
		goto out;

	fs_info = proc_sb_info(dentry->d_sb);
	ns = fs_info->pid_ns;
	rcu_read_lock();
	task = find_task_by_pid_ns(tgid, ns);
	if (task)
		get_task_struct(task);
	rcu_read_unlock();
	if (!task)
		goto out;

	/* Limit procfs to only ptraceable tasks */
	if (fs_info->hide_pid == HIDEPID_NOT_PTRACEABLE) {
		if (!has_pid_permissions(fs_info, task, HIDEPID_NO_ACCESS))
			goto out_put_task;
	}

	result = proc_pid_instantiate(dentry, task, NULL);
out_put_task:
	put_task_struct(task);
out:
	return result;
}
```

要点:进程号从 dentry 名解析;按挂载的 pid namespace 查找;`hide_pid` 控制 ptrace 权限;inode 在 `proc_pid_instantiate()` 中按需创建。

### 4.2 `fs/debugfs/inode.c:268(debugfs_fill_super)`

```c
static int debugfs_fill_super(struct super_block *sb, struct fs_context *fc)
{
	static const struct tree_descr debug_files[] = {{""}};
	int err;

	err = simple_fill_super(sb, DEBUGFS_MAGIC, debug_files);
	if (err)
		return err;

	sb->s_op = &debugfs_super_operations;
	set_default_d_op(sb, &debugfs_dops);
	sb->s_d_flags |= DCACHE_DONTCACHE;

	debugfs_apply_options(sb);

	return 0;
}
```

要点:debugfs 用 `simple_fill_super()` 建立只有一个空根的树;`DCACHE_DONTCACHE` 让 dentry 不进入 dcache 长期缓存;真正的文件由 `debugfs_create_file*()` 动态添加。

## 5. 配置与开关

| Kconfig | 位置 | 影响 |
| ------- | ---- | ---- |
| `CONFIG_PROC_FS` | `fs/proc/Kconfig:2` | procfs |
| `CONFIG_DEBUG_FS` | `lib/Kconfig.debug` | debugfs |
| `CONFIG_TRACING` | `kernel/trace/Kconfig:179` | tracefs |
| `CONFIG_CONFIGFS_FS` | `fs/configfs/Kconfig` | configfs |
| `CONFIG_PSTORE` | `fs/pstore/Kconfig` | pstore |
| `CONFIG_EFIVAR_FS` | `fs/efivarfs/Kconfig` | efivarfs |
| `CONFIG_TMPFS` / `CONFIG_HUGETLBFS` | `fs/Kconfig` | tmpfs/hugetlbfs |
| `CONFIG_RESCTRL_FS` | `fs/resctrl/Kconfig` | resctrl |

## 6. 与其他模块的交互

- **进程**:`/proc/<pid>/*` 与 [../process/04-process.md](../process/04-process.md)、[../process/59-namespace.md](../process/59-namespace.md)。
- **驱动/设备模型**:debugfs 常用于驱动调试;sysfs 见 [../driver/25-sysfs.md](../driver/25-sysfs.md)。
- **tracing**:tracefs 与 [../ebpf/06-ebpf-tracing.md](../ebpf/06-ebpf-tracing.md)。
- **内存**:tmpfs/hugetlbfs 与 [../memory/41-mm-thp.md](../memory/41-mm-thp.md)。

## 7. 参考资料

- `Documentation/filesystems/proc.rst`、`Documentation/filesystems/debugfs.rst`
- `Documentation/trace/`、`Documentation/filesystems/pstore.rst`
