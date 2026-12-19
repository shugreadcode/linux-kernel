# 32 VFS 路径查找(namei):RCU-walk、ref-walk 与 open 的最后一步

> **对应源码**:`fs/namei.c`、`fs/dcache.c`、`fs/namespace.c`、`fs/open.c`、`fs/internal.h`、`include/linux/namei.h`、`include/linux/dcache.h`、`include/linux/fs.h`
> **内核版本**:v7.3.9

## 1. 概述

路径查找(name resolution,内核里习惯叫 **namei**)把一个用户态字符串 `/home/alice/a.txt` 变成一对 `{vfsmount, dentry}`(`struct path`)。它是 `open()`、`stat()`、`chmod()`、`execve()`、`mount()`、`unlink()` 等几乎所有文件系统调用的第一步,也是内核里对性能最敏感的代码之一:一次查找要在每个分量上做哈希、dcache 比对、权限检查,还要处理挂载点、符号链接、`..`、自动挂载、并发 rename 等一堆边界情况。

[16-vfs-dentry.md](./16-vfs-dentry.md) 讲的是 dentry **缓存本身**(哈希、LRU、RCU 查找、`d_alloc_parallel()`);本篇讲**在缓存之上如何走完一条路径**:

| 问题 | 本篇章节 |
| ---- | -------- |
| 用户态字符串怎样进入内核 | 3.1 `do_getname()`/`struct filename` |
| 从哪里开始走(根、cwd、dirfd、`openat2` 的 root) | 3.2 `path_init()` |
| 一个分量怎样被解析 | 3.3–3.4 `link_path_walk()` → `walk_component()` → `lookup_fast()`/`lookup_slow()` → `step_into()` |
| 什么是 RCU-walk / ref-walk,怎样切换 | 3.5 `try_to_unlazy()`、`complete_walk()` |
| 遇到挂载点、`..` 跨挂载、自动挂载怎么办 | 3.6 `handle_mounts()`、`traverse_mounts()`、`follow_dotdot()` |
| 符号链接怎样跟随,循环怎样检测 | 3.7 `pick_link()`、`nd->stack`、`MAXSYMLINKS` |
| 目录搜索权限怎样检查 | 3.8 `may_lookup()` → `inode_permission()` |
| `open()` 的最后一个分量与普通查找有何不同 | 3.10 `path_openat()` → `open_last_lookups()` → `lookup_open()` → `do_open()` |
| 创建/删除类操作的入口 | 3.11 `filename_parentat()`/`start_dirop()`/`start_creating()` |

贯穿全文的两种模式:

- **RCU-walk**:在 `rcu_read_lock()` 下无锁遍历 dcache,靠每个 dentry 的 `d_seq` seqcount、全局 `rename_lock` 与 `mount_lock` 验证读到的数据一致;一旦需要睡眠或验证失败就返回 `-ECHILD`。
- **ref-walk**:对走过的每个 `{mnt, dentry}` 持真实引用(`mntget`/`dget`),可以调用可能睡眠的文件系统回调。

`-ECHILD` 是两者的"切换信号":上层(`filename_lookup()`/`do_file_open()`)收到它后,用相同参数再走一遍不带 `LOOKUP_RCU` 的查找。

## 2. 关键数据结构

### 2.1 `struct nameidata`:一次查找的全部状态

`fs/namei.c:734`,只在 `fs/namei.c` 内部使用,通过 `current->nameidata` 供 `nd_jump_link()` 等访问:

| 字段 | 含义 |
| ---- | ---- |
| `path` | 当前位置 `struct path {mnt, dentry}`(RCU 模式下不持引用) |
| `last` | 当前分量的 `qstr`(名字、长度、哈希);`last.name` 指向原始字符串 |
| `last_type` | `LAST_NORM`/`LAST_ROOT`/`LAST_DOT`/`LAST_DOTDOT` |
| `root` | 本次查找的根(进程根、`dirfd`、或 `openat2` 传入的 root) |
| `inode` | `path.dentry->d_inode` 的缓存 |
| `flags` | `LOOKUP_*` |
| `state` | `ND_ROOT_PRESET`(root 由调用者提供)/`ND_ROOT_GRABBED`(已对 root 取引用)/`ND_JUMPED`(曾经跳转,结果需弱重验证) |
| `seq`、`next_seq` | 当前 dentry / 下一个 dentry 的 `d_seq` 采样值 |
| `m_seq`、`r_seq`、`root_seq` | `mount_lock`、`rename_lock`、root dentry 的 seqcount 采样值 |
| `depth`、`stack[]`、`internal[EMBEDDED_LEVELS]` | 符号链接栈:每层保存 `link` 路径、`delayed_call done`(释放链接内容的回调)、剩余名字 `name`、`seq`。前 2 层内嵌,更多层 `kmalloc_objs()` 分配 |
| `total_link_count` | 已跟随的符号链接总数,上限 `MAXSYMLINKS`(40,`include/linux/namei.h:14`) |
| `name`、`pathname` | `struct filename` 与其 `name` 指针(用于 audit、`/proc/<pid>/fd` 等) |
| `saved` | 外层 `nameidata`(嵌套查找,如 `->atomic_open()` 内部再打开) |
| `dfd` | 起始 dirfd |
| `dir_vfsuid`、`dir_mode` | **最后一个分量所在目录**的属主与模式,供 `may_follow_link()`/`may_create_in_sticky()` 做 sticky 目录检查 |

### 2.2 名字与哈希:`struct qstr`、`hash_name()`

- `struct qstr` 把 `hash` 与 `len` 打包成 `u64 hash_len`(`include/linux/dcache.h`),`__d_lookup_rcu()` 先比较 `hash_len` 再比较内容。
- `hash_name()`(`fs/namei.c:2458`,`CONFIG_DCACHE_WORD_ACCESS`)一次读一个机器字并同时找 `/` 与 `NUL`,顺便识别单字分量 `.`/`..`(`LAST_WORD_IS_DOT`/`LAST_WORD_IS_DOTDOT`);**盐值是父 dentry 的地址** `y = (unsigned long)nd->path.dentry`,所以同一名字在不同目录下哈希不同。非 word-access 配置走逐字节版本(`fs/namei.c:2547`)。
- 大小写不敏感文件系统在 `DCACHE_OP_HASH` 时用 `d_op->d_hash()` 重算哈希(`link_path_walk()` 中 `parent->d_op->d_hash(parent, &nd->last)`)。
- `full_name_hash()`/`hashlen_string()`(`fs/namei.c:2403`/`2424`)是给已知长度/以 NUL 结尾字符串用的版本,供内核内部代码构造 `qstr` 时预先算好哈希(`lookup_one()` 系列就要求调用者已经算好)。

### 2.3 `LOOKUP_*` 标志

`include/linux/namei.h:17`–`45`:

| 类别 | 标志 | 含义 |
| ---- | ---- | ---- |
| 结果形态 | `LOOKUP_FOLLOW` | 最后一个分量若是符号链接要跟随 |
| | `LOOKUP_DIRECTORY` | 结果必须是目录(带尾斜杠、`O_DIRECTORY`) |
| | `LOOKUP_MOUNTPOINT` | 结果是挂载点本身而不是被覆盖的内容(`umount`) |
| | `LOOKUP_DOWN` | 起点(而非终点)若被挂载覆盖,要跟到最上层(`setns()` 进入新命名空间时用 `vfs_path_lookup(..., "/", LOOKUP_DOWN)` 取其根,`fs/namespace.c:6764`) |
| | `LOOKUP_AUTOMOUNT` | 允许触发自动挂载 |
| 起点 | `LOOKUP_EMPTY`、`LOOKUP_LINKAT_EMPTY` | 接受空路径;`linkat(AT_EMPTY_PATH)` 的凭证检查 |
| | `LOOKUP_IN_ROOT`、`LOOKUP_BENEATH`、`LOOKUP_NO_XDEV`、`LOOKUP_NO_MAGICLINKS`、`LOOKUP_NO_SYMLINKS` | `openat2(2)` 的 `RESOLVE_*` 对应位(见 `fs/open.c:1337`–`1348`);前两者合称 `LOOKUP_IS_SCOPED`,把 dirfd 当作根 |
| 模式 | `LOOKUP_RCU` | RCU-walk |
| | `LOOKUP_CACHED` | 只允许命中缓存,否则返回 `-EAGAIN`(`RESOLVE_CACHED`) |
| | `LOOKUP_REVAL` | 让 `->d_revalidate()` 不信任缓存(`-ESTALE` 后的重试) |
| 内部意图 | `LOOKUP_PARENT` | 正在查找最后一个分量的父目录(此时 `nd->last` 保存最后分量) |
| | `LOOKUP_OPEN`/`CREATE`/`EXCL`/`RENAME_TARGET` | 最后分量是 open/创建/必须不存在/rename 目标,供 `->atomic_open()`、`->lookup()` 判断 |

### 2.4 `struct path`、`struct filename`、`struct open_flags`

- `struct path { struct vfsmount *mnt; struct dentry *dentry; }`:查找结果;`path_get()`/`path_put()`(`fs/namei.c:713`/`726`)同时操作两个引用。
- `struct filename`(`include/linux/fs.h:2460`):`__filename_head{name, refcnt, aname}` + `iname[EMBEDDED_NAME_MAX]`,其中 `EMBEDDED_NAME_MAX = 192 - sizeof(head)`:短路径直接嵌在对象里,长路径另分配 `PATH_MAX`。
- `struct open_flags`(`fs/internal.h:186`):`open_flag`(`O_*`)、`mode`、`acc_mode`(`MAY_*`)、`intent`(`LOOKUP_OPEN|CREATE|EXCL`)、`lookup_flags`(`LOOKUP_*`),由 `build_open_flags()`(`fs/open.c`)从 `struct open_how` 翻译而来,详见 [17-vfs-file.md](./17-vfs-file.md) 3.1。

### 2.5 三个 seqcount 与 RCU 查找的正确性

| 机制 | 保护什么 | 谁写 |
| ---- | -------- | ---- |
| `dentry->d_seq` | `d_parent`、`d_name`、`d_inode` 的一致性(rename、`d_splice_alias`、`d_move` 等) | dcache 写侧(`write_seqcount_begin/end`) |
| `rename_lock`(seqlock) | 整棵 dentry 树的 rename 操作;`d_move()` 期间读者看到的是旧值或新值,不会是半成品 | `d_move()`、`d_exchange()`、`d_set_mounted()` |
| `mount_lock`(seqlock) | 挂载哈希、`mount->mnt_ns`、`mnt_flags`、挂载点关系 | mount/umount/pivot_root |
| `fs->seq` | `fs_struct` 的 `root`/`pwd` | `chroot`/`chdir`/`pivot_root` |

RCU-walk 的规则:**先用 `read_seqcount_begin()`/`read_seqbegin()` 取序号,读数据,再用 `read_seqcount_retry()` 复查**;任何一次复查失败就 `-ECHILD`。

## 3. 核心流程

### 3.1 把用户态路径拷进内核:`do_getname()`

`fs/namei.c:181`:

```text
do_getname(filename, flags, incomplete)
  result = kmem_cache_alloc(names_cache)          # names_cache 在 filename_init() 中创建
  result->name = result->iname                    # 先尝试嵌入
  len = strncpy_from_user(iname, filename, EMBEDDED_NAME_MAX)
  len <= 0:空路径且无 LOOKUP_EMPTY → -ENOENT;拷贝失败 → -EFAULT
  len == EMBEDDED_NAME_MAX:getname_long() 另分配 PATH_MAX 重拷,超长 → -ENAMETOOLONG
  initname();audit_getname()(审计记录,用于记录系统调用的路径参数)
```

`putname()`(`fs/namei.c:293`)归还:`refcnt != 1` 时只减计数(被 audit 等共享);`name != iname` 时先 `kfree(name)`。`getname_flags()`/`getname_uflags()`/`getname_kernel()`/`__getname_maybe_null()` 都是 `do_getname()`/`do_getname_kernel()` 的薄封装;`CLASS(filename, name)(...)` 这类 guard 在作用域结束时自动 `putname()`。

### 3.2 起点:`path_init()`

`fs/namei.c:2683`,必须与 `terminate_walk()` 配对:

```text
path_init(nd, flags)
  LOOKUP_CACHED 没有 LOOKUP_RCU → -EAGAIN(让上层换模式重试)
  空路径 → 清掉 LOOKUP_RCU(后面不需要 RCU)
  nd->flags = flags;nd->state |= ND_JUMPED(默认结果需要弱重验证)
  nd->m_seq = read_seqcount_begin(&mount_lock);nd->r_seq = read_seqcount_begin(&rename_lock);smp_rmb()
  ├─ ND_ROOT_PRESET(root 由调用者给定,如 do_file_open_root / openat2 的 dirfd-as-root)
  │     nd->path = nd->root;nd->inode = root->dentry->d_inode;RCU 下取 d_seq,否则 path_get()
  ├─ 绝对路径(且无 LOOKUP_IN_ROOT)→ nd_jump_root(nd)
  ├─ 相对路径且 dfd == AT_FDCWD
  │     RCU:在 fs->seq 下读 fs->pwd 与 dentry->d_seq;否则 get_fs_pwd()
  └─ 相对路径且 dfd 是 fd:fd_raw(dfd)
        LOOKUP_LINKAT_EMPTY 时要求 fd_file(f)->f_cred == current_cred() 或 CAP_DAC_READ_SEARCH
        路径非空且 fd 不是目录 → -ENOTDIR
        nd->path = fd_file(f)->f_path(RCU 下不取引用,否则 path_get)
  LOOKUP_IS_SCOPED → nd->root = nd->path(把 dirfd 当根)
```

`nd_jump_root()`(`fs/namei.c:1138`):`LOOKUP_BENEATH` → `-EXDEV`;`LOOKUP_NO_XDEV` 时起点必须已是 root 所在 mount;必要时 `set_root()`(`fs/namei.c:1111`,RCU 下从 `current->fs->root` 读,否则 `get_fs_root()` 并置 `ND_ROOT_GRABBED`);把 `nd->path` 换成 root 并置 `ND_JUMPED`。绝对路径开头的多个 `/` 由 `link_path_walk()` 跳过。

### 3.3 主循环:`link_path_walk()`

`fs/namei.c:2584`,把 `nd->pathname` 走到**最后一个分量的父目录**,并把最后分量留在 `nd->last`/`nd->last_type`:

```text
link_path_walk(name, nd)
  nd->last_type = LAST_ROOT;nd->flags |= LOOKUP_PARENT
  跳过前导 '/'
  空路径:nd->dir_mode = 0(短路 sticky 检查),返回 0
  loop:
    idmap = mnt_idmap(nd->path.mnt)
    may_lookup(idmap, nd)                           # 目录的 MAY_EXEC,见 3.8
    nd->last.name = name;name = hash_name(nd, name, &lastword)
    lastword 是 DOTDOT → LAST_DOTDOT,ND_JUMPED
    lastword 是 DOT    → LAST_DOT
    否则              → LAST_NORM,清 ND_JUMPED;DCACHE_OP_HASH → d_hash()
    *name == NUL → OK:                               # 这是最后一个分量
        depth == 0:记录 dir_vfsuid/dir_mode,清 LOOKUP_PARENT,返回 0
        否则:弹出符号链接栈:name = nd->stack[--depth].name;link = walk_component(nd, 0)
    否则:跳过随后的 '/';若随之结束 → 同 OK;否则 link = walk_component(nd, WALK_MORE)
    link 非 NULL(要跟随符号链接):nd->stack[depth++].name = name;name = link;continue
    !d_can_lookup(nd->path.dentry) → 中间分量不是目录 → -ENOTDIR(RCU 下先 try_to_unlazy)
```

关键设计:**`depth` 把"符号链接栈"和"主循环"统一**。遇到链接时把剩余名字压栈,把链接内容当作新的 `name` 继续;链接走完后(`depth > 0` 且到末尾)弹栈恢复。`WALK_MORE` 表示"后面还有分量",`walk_component()` 据此决定是否先 `put_link()` 释放上一层的链接。

### 3.4 一个分量:`walk_component()` → `lookup_fast()`/`lookup_slow()` → `step_into()`

```text
walk_component(nd, flags)                                  fs/namei.c:2271
  last_type != LAST_NORM → handle_dots(nd, last_type)        # "." / "..",见 3.6
  dentry = lookup_fast(nd)
     命中 → 直接返回(可能带引用,取决于是否仍在 RCU)
     未命中且已退出 RCU → NULL,交给 lookup_slow()
  dentry == NULL → lookup_slow(&nd->last, nd->path.dentry, nd->flags)
  depth && !(flags & WALK_MORE) → put_link(nd)
  return step_into(nd, flags, dentry)
```

**`lookup_fast()`**(`fs/namei.c:1849`):

- RCU:`__d_lookup_rcu(parent, &nd->last, &nd->next_seq)`(`fs/dcache.c:2515`);未命中 → `try_to_unlazy(nd)` 后返回 NULL(调用者用 ref-walk 的 `lookup_slow()`);命中后 `read_seqcount_retry(&parent->d_seq, nd->seq)` 验证父目录在此期间没变;然后 `d_revalidate()`(`fs/namei.c:1037`,仅 `DCACHE_OP_REVALIDATE` 时调 `->d_revalidate()`),返回 `<= 0` 则 `try_to_unlazy_next()` 并在 `-ECHILD` 时用非 RCU 再验证一次。
- 非 RCU:`__d_lookup(parent, &nd->last)`(`fs/dcache.c:2633`,持 `d_lock` 并 `dget`),同样 `d_revalidate()`。
- `d_revalidate()` 返回 0 表示"dentry 已无效",`d_invalidate()`(`fs/dcache.c:1896`)后按未命中处理。

**`lookup_slow()`**(`fs/namei.c:1935`):`inode_lock_shared(dir)` → `__lookup_slow()`(`fs/namei.c:1899`):`d_alloc_parallel()`(`fs/dcache.c:2806`)得到一个 in-lookup dentry;若它已被别人填好(`!d_in_lookup()`)只需 `d_revalidate()`;否则调用 `dir->i_op->lookup(dir, dentry, flags)`,再 `d_lookup_done()`。细节见 [16-vfs-dentry.md](./16-vfs-dentry.md) 3.5。`lookup_slow_killable()` 变体可被致命信号打断。

**`step_into()`**(`fs/namei.c:2136`):把 `dentry` 变成新的 `nd->path`:

```c
	if (likely((nd->flags & LOOKUP_RCU) && !d_managed(dentry) && !d_is_symlink(dentry))) {
		struct inode *inode = dentry->d_inode;
		if (read_seqcount_retry(&dentry->d_seq, nd->next_seq))
			return ERR_PTR(-ECHILD);
		if (unlikely(!inode))
			return ERR_PTR(-ENOENT);          /* 负 dentry:名字不存在 */
		nd->path.dentry = dentry;             /* mnt 不变:没跨挂载点 */
		nd->inode = inode;
		nd->seq = nd->next_seq;
		return NULL;
	}
	return step_into_slowpath(nd, flags, dentry);
```

`step_into_slowpath()`(`fs/namei.c:2103`):先 `handle_mounts()` 处理挂载点;再判断是否符号链接且需要跟随——`d_is_symlink()` 为真、非 `WALK_TRAILING`-且-无 `LOOKUP_FOLLOW`、非 `WALK_NOFOLLOW` 时进入 `pick_link()`;否则释放旧 `nd->path` 的引用(ref-walk)并把新路径写入 `nd->path`。

### 3.5 RCU-walk 与 ref-walk 的切换

```mermaid
flowchart LR
    R["RCU-walk<br/>rcu_read_lock(),无引用"] -- "需要睡眠:->lookup、ACL、d_manage、automount<br/>或 seqcount 复查失败" --> T{"try_to_unlazy()<br/>fs/namei.c:941"}
    T -- "legitimize 成功" --> F["ref-walk<br/>持 mntget/dget,可睡眠"]
    T -- "失败" --> E["-ECHILD → 上层整体重走"]
    F -- "complete_walk() 前仍在 RCU" --> C["complete_walk()<br/>fs/namei.c:1056"]
```

- `try_to_unlazy(nd)`:对 `nd->path`、每一层 `nd->stack[i].link`、`nd->root` 调 `legitimize_path()`(`fs/namei.c:871`):`__legitimize_mnt()`(`fs/namespace.c:780`,用 `mount_lock` 的 seqcount 验证 `mnt_ns` 并 `mntget`)、`lockref_get_not_dead(&dentry->d_lockref)`、`read_seqcount_retry(&dentry->d_seq, seq)`;任一失败就 `leave_rcu()` 返回 false,`nd->path` 被清空,调用者必须 `terminate_walk()`。
- `try_to_unlazy_next(nd, dentry)`:多验证一个"下一步要进入的 dentry",供 `lookup_fast()` 在需要重新验证时使用。
- `complete_walk(nd)`:查找成功后的收尾——仍在 RCU 则 `try_to_unlazy()`;`LOOKUP_IS_SCOPED` 时最终 `path_is_under(&nd->path, &nd->root)`,否则 `-EXDEV`(防止 namei bug 导致逃逸);若 `ND_JUMPED` 仍置位且 dentry 有 `->d_weak_revalidate()`,调用它(NFS 用它确认 `..`/挂载点跳转后的 dentry 仍有效),`-ESTALE` 由上层加 `LOOKUP_REVAL` 重试。
- `terminate_walk()`(`fs/namei.c:849`):释放所有链接(`drop_links()`)、`nd->path`、栈中的路径与 root,或退出 RCU。

### 3.6 挂载点、`..` 与自动挂载

**跨越挂载点 `handle_mounts()`**(`fs/namei.c:1734`):

- RCU 且 `d_managed(dentry)`(`DCACHE_MOUNTED|DCACHE_NEED_AUTOMOUNT|DCACHE_MANAGE_TRANSIT`,`include/linux/dcache.h:242`)→ `__follow_mount_rcu()`(`fs/namei.c:1693`):循环处理 `d_manage(path, true)`(autofs 允许/拒绝通行)、`DCACHE_MOUNTED` 时 `__lookup_mnt()`(`fs/namespace.c:832`)找到子挂载并跳到它的 `mnt_root`,置 `ND_JUMPED`、取新 `d_seq`;若 `mount_lock` 变了或需要 automount 则返回 false → `try_to_unlazy_next()` 后走慢路径。
- 慢路径 `traverse_mounts()`(`fs/namei.c:1641`)→ `__traverse_mounts()`(`fs/namei.c:1580`):`d_manage(path, false)`、`lookup_mnt()`(`fs/namespace.c:858`,带引用)、`follow_automount()`(`fs/namei.c:1544`:只在 `LOOKUP_PARENT|DIRECTORY|OPEN|CREATE|AUTOMOUNT` 时触发 `finish_automount()`(`fs/namespace.c:4038`),否则对 stat 返回 `-EISDIR` 表示"停在这里";`LOOKUP_NO_XDEV` → `-EXDEV`;计入 `total_link_count`,超过 `MAXSYMLINKS` → `-ELOOP`)。最终若 dentry 为负返回 `-ENOENT`。

**`..`:`handle_dots()` → `follow_dotdot_rcu()`/`follow_dotdot()`**(`fs/namei.c:2233`/`2161`/`2201`):

```text
.. 的处理
  path == nd->root → 停在 root(LAST_ROOT 语义;LOOKUP_BENEATH → -EXDEV/-ECHILD)
  dentry == mnt->mnt_root(在挂载根上)
      choose_mountpoint_rcu()(fs/namei.c:1494):沿 mnt_parent 向上找一个真正的挂载点 dentry,
      且不能越过 nd->root;找到 → nd->path = {parent mnt, mountpoint}
      找不到 → in_root
  parent = dentry->d_parent(RCU 下读 d_seq 并复查 old->d_seq)
  path_connected()(fs/namei.c:821):bind mount / 多根文件系统下确认 parent 仍在 mnt_root 之下,
      否则 rename 可能把目录移出挂载 → -ENOENT / -ECHILD
  step_into(nd, WALK_NOFOLLOW, parent)
  LOOKUP_IS_SCOPED:复查 mount_lock 与 rename_lock 未变,否则 -EAGAIN(无法保证没跳到 root 之上)
```

`..` 永远不跟随符号链接(`WALK_NOFOLLOW`),这是 POSIX 要求。

### 3.7 符号链接:`pick_link()`

`fs/namei.c:2013`:

```text
pick_link(nd, link, inode, flags)
  RCU:复查 link->dentry->d_seq == nd->next_seq;ref-walk:link->mnt != nd->path.mnt 时 mntget()
  reserve_stack(nd, link)(fs/namei.c:1985)
      total_link_count++ >= MAXSYMLINKS → -ELOOP
      depth == EMBEDDED_LEVELS(2)且栈还是 internal → nd_alloc_stack() 分配 MAXSYMLINKS 层
        (RCU 下分配需要 GFP_ATOMIC;失败则先 try_to_unlazy 再用 GFP_KERNEL 重试)
  nd->stack[depth++] = {link, done = {}, name = NULL, seq = next_seq}
  WALK_TRAILING → may_follow_link(nd, inode)       # 最后一个分量的链接
  LOOKUP_NO_SYMLINKS 或 mnt_flags & MNT_NOSYMFOLLOW → -ELOOP
  atime_needs_update(&link, inode) → touch_atime()(RCU 下先 try_to_unlazy)
  security_inode_follow_link(link.dentry, inode, nd->flags & LOOKUP_RCU)
  res = READ_ONCE(inode->i_link)                   # 快速链接(ext4 inline、procfs 的常量链接)
  res == NULL → i_op->get_link(dentry_or_NULL, inode, &done)
      RCU 下传 NULL dentry,文件系统若需要 dentry 可返回 ERR_PTR(-ECHILD),unlazy 后再调一次
      res == NULL → "纯跳转"(如 procfs 的 nd_jump_link 已直接改 nd->path):put_link();return NULL
  *res == '/' → nd_jump_root(nd)(绝对链接回到根)
  返回剩余字符串给 link_path_walk()
```

- **`may_follow_link()`**(`fs/namei.c:1280`,`fs.protected_symlinks`):仅当链接位于 **sticky 且 world-writable** 的目录(如 `/tmp`)时限制:允许链接属主 == 当前 fsuid,或目录属主 == 链接属主;否则 `-EACCES`(RCU 下先 `-ECHILD` 以便 audit 能拿到路径)。
- **栈的释放**:`put_link()`(`fs/namei.c:1202`)对栈顶执行 `do_delayed_call(&last->done)`(文件系统在 `get_link()` 中注册的释放回调,如 `page_put_link()`),ref-walk 下再 `path_put()`;`drop_links()` 在 `terminate_walk()` 中清空全部层。
- **魔法链接(magic link)**:`/proc/<pid>/fd/N`、`/proc/<pid>/cwd` 这类"链接"不是字符串而是直接跳到一个 `path`,由 `nd_jump_link()`(`fs/namei.c:1174`)完成:`LOOKUP_NO_MAGICLINKS` → `-ELOOP`;`LOOKUP_NO_XDEV` 且跨 mount → `-EXDEV`;`LOOKUP_IS_SCOPED` 不支持 → `-EXDEV`;然后替换 `nd->path` 并置 `ND_JUMPED`。这就是为什么 `openat2(RESOLVE_NO_MAGICLINKS)` 能防止通过 `/proc/self/fd` 逃逸。
- `readlink(2)`/`vfs_get_link()`(`fs/namei.c:6445`)不跟随链接,只把 `get_link()` 返回的字符串拷回用户态。

### 3.8 权限:`may_lookup()` → `inode_permission()`

每进入一个分量之前,`link_path_walk()` 都要对当前目录做搜索权限检查:

- `may_lookup()`(`fs/namei.c:1961`):RCU 下传 `MAY_NOT_BLOCK`;失败时若是 RCU 则 `try_to_unlazy()` 后重做,以排除"只是因为不能睡眠"的 `-ECHILD`。
- `lookup_inode_permission_may_exec()`(`fs/namei.c:683`):目录遍历的专用快路径——若 inode 带 `IOP_FASTPERM|IOP_FASTPERM_MAY_EXEC`、模式位含 `0111`、且没有 ACL,只调 `security_inode_permission()`;否则退回 `inode_permission(MAY_EXEC)`。
- `inode_permission()`(`fs/namei.c:628`):`sb_permission()`(只读 sb 上不能写常规文件/目录/链接 → `-EROFS`)→ `MAY_WRITE` 时检查 `IS_IMMUTABLE`(`-EPERM`)与 `HAS_UNMAPPED_ID` → `do_inode_permission()`(`fs/namei.c:578`:无 `->permission` 或已缓存 `IOP_FASTPERM` 时用 `generic_permission()`)→ `devcgroup_inode_permission()` → `security_inode_permission()`。
- `generic_permission()`(`fs/namei.c:521`)→ `acl_permission_check()`(`fs/namei.c:438`):

```c
	/* (mask & 7) * 0111 & ~mode == 0 表示 ugo 三组都有所需位 */
	if (!((mask & 7) * 0111 & ~mode)) {
		if (no_acl_inode(inode)) return 0;
		if (!IS_POSIXACL(inode)) return 0;
	}
	/* 是属主:只看 owner 位(ACL 不适用) */
	/* 有 ACL 且 group 位非 0:check_acl()(RCU 下只用缓存 ACL,否则 -ECHILD) */
	/* group 位与 other 位不同且在组内:看 group 位 */
	return (mask & ~mode) ? -EACCES : 0;
```

`generic_permission()` 再用 `CAP_DAC_READ_SEARCH`/`CAP_DAC_OVERRIDE` 兜底:目录可被完全覆盖;读可被 `CAP_DAC_READ_SEARCH` 覆盖;执行位只有在 inode 至少有一个 x 位时才可被 `CAP_DAC_OVERRIDE` 覆盖。

### 3.9 完整查找:`path_lookupat()` 与 `filename_lookup()`

`fs/namei.c:2807`:

```c
static int path_lookupat(struct nameidata *nd, unsigned flags, struct path *path)
{
	const char *s = path_init(nd, flags);
	if (flags & LOOKUP_DOWN) err = handle_lookup_down(nd);     /* 起点跨挂载 */
	while (!(err = link_path_walk(s, nd)) && (s = lookup_last(nd)) != NULL)
		;                                            /* 最后分量是链接且要跟随 → 继续 */
	if (!err && (flags & LOOKUP_MOUNTPOINT)) err = handle_lookup_down(nd), nd->state &= ~ND_JUMPED;
	if (!err) err = complete_walk(nd);
	if (!err && (flags & LOOKUP_DIRECTORY) && !d_can_lookup(nd->path.dentry)) err = -ENOTDIR;
	if (!err) { *path = nd->path; nd->path.mnt = NULL; nd->path.dentry = NULL; }
	terminate_walk(nd);
	return err;
}
```

`lookup_last()`(`fs/namei.c:2790`):最后一个分量后若有尾斜杠则加 `LOOKUP_FOLLOW|LOOKUP_DIRECTORY`,然后 `walk_component(nd, WALK_TRAILING)`——`WALK_TRAILING` 让 `step_into_slowpath()` 知道这是尾分量,只在 `LOOKUP_FOLLOW` 时跟随链接。

`filename_lookup()`(`fs/namei.c:2840`)是所有"用户态路径 → path"的公共入口:

```c
	set_nameidata(&nd, dfd, name, root);
	retval = path_lookupat(&nd, flags | LOOKUP_RCU, path);     /* 第一次:RCU */
	if (retval == -ECHILD) retval = path_lookupat(&nd, flags, path);          /* 第二次:ref-walk */
	if (retval == -ESTALE) retval = path_lookupat(&nd, flags | LOOKUP_REVAL, path); /* NFS 重试 */
	audit_inode(...); restore_nameidata();
```

它的封装:`kern_path()`(`fs/namei.c:3039`,内核字符串)、`user_path_at()`(`fs/namei.c:3643`,`AT_FDCWD`)、`user_path_at_empty()`、`vfs_path_lookup()`(`fs/namei.c:3079`,给定起点 `{dentry, mnt}`)。`path_parentat()`/`filename_parentat()`(`fs/namei.c:2862`/`2904`)只走到父目录并返回最后分量,供创建/删除/rename 使用。

### 3.10 `open()` 的最后一步:`path_openat()`

普通查找到 `complete_walk()` 就结束,但 `open()` 还要**创建、截断、绑定 `struct file`**,而且希望尽量把"查最后一个分量"和"打开"合并成一次文件系统调用(`->atomic_open()`)。`path_openat()`(`fs/namei.c:4985`):

```text
path_openat(nd, op, flags)
  file = alloc_empty_file(op->open_flag, current_cred())        # 先分配 file,atomic_open 需要它
  __O_TMPFILE → do_tmpfile();O_PATH → do_o_path();否则:
  s = path_init(nd, flags)
  while (!(error = link_path_walk(s, nd)) && (s = open_last_lookups(nd, file, op)) != NULL);
  if (!error) error = do_open(nd, file, op)
  terminate_walk(nd)
  要求 FMODE_OPENED,否则 -EINVAL;失败 fput_close(file);-EOPENSTALE → -ECHILD/-ESTALE
```

`do_file_open()`(`fs/namei.c:5024`)同样最多三轮(RCU → ref-walk → `LOOKUP_REVAL`)。

**`open_last_lookups()`**(`fs/namei.c:4739`):

1. `nd->flags |= op->intent`(`LOOKUP_OPEN`,以及 `O_CREAT`/`O_EXCL` 对应的 `LOOKUP_CREATE`/`LOOKUP_EXCL`);
2. `.`/`..` 走 `handle_dots()`;
3. `lookup_fast_for_open()`(`fs/namei.c:4709`):`O_CREAT` 带尾斜杠 → `-EISDIR`;`O_EXCL` 不做快查(必须调文件系统保证原子);尾斜杠加 `LOOKUP_FOLLOW|LOOKUP_DIRECTORY`;`lookup_fast()`;`O_CREAT` 下命中负 dentry 则丢弃并返回 NULL(要走创建路径);
4. 没命中且无 `O_CREAT`:必须已退出 RCU(`WARN_ON_ONCE`);有 `O_CREAT`:先 `try_to_unlazy()`(创建要写目录,不能在 RCU 下);
5. `lookup_open(nd, file, op)`;
6. 若文件系统已经通过 `->atomic_open()` 完成打开(`FMODE_OPENED|FMODE_CREATED`),直接 `nd->path.dentry = dentry` 返回;否则 `step_into(nd, WALK_TRAILING, dentry)`(尾分量可能是链接,按 `LOOKUP_FOLLOW` 决定)。

**`lookup_open()`**(`fs/namei.c:4437`)——查最后一个分量,必要时创建:

```text
可能写(O_CREAT|O_TRUNC|O_WRONLY|O_RDWR)→ mnt_want_write()(失败不立即返回,先算 create_error)
O_CREAT → inode_lock(dir);否则 inode_lock_shared(dir)
d_lookup(dir, &nd->last) → 没有 → d_alloc_parallel();非 in-lookup → d_revalidate()
已有正 dentry → out(交给 do_open 打开)
O_CREAT:mode = vfs_prepare_mode()(应用 umask 等);may_o_create()(MAY_WRITE|MAY_EXEC + LSM)→ create_error
create_error → 清掉 O_CREAT(记住错误码,稍后若确认不存在再报)
有 i_op->atomic_open → atomic_open()(fs/namei.c:4363):一次调用完成 lookup+create+open,
      文件系统要么 finish_open()(FMODE_OPENED)要么 finish_no_open()(返回 dentry)
否则 in-lookup → i_op->lookup()
负 dentry 且 O_CREAT:try_break_deleg(LEASE_BREAK_DIR_CREATE);FMODE_CREATED;i_op->create()
out:fsnotify_create()/fsnotify_open();解锁;mnt_drop_write;break_deleg_wait() 后可 retry
```

**`do_open()`**(`fs/namei.c:4794`):`complete_walk()`(未 OPENED/CREATED 时)→ `audit_inode()` → `O_CREAT` 的 `-EEXIST`/`-EISDIR`/`may_create_in_sticky()`(`fs/namei.c:1416`,`fs.protected_regular`/`protected_fifos`)→ `__O_REGULAR` → `LOOKUP_DIRECTORY` → 常规文件 `O_TRUNC` 先 `mnt_want_write()` → `may_open()`(`fs/namei.c:4237`:符号链接 `-ELOOP`、目录不可写/执行、设备需 `may_open_dev()`、`append-only` 必须 `O_APPEND`、`O_NOATIME` 需属主、`inode_permission(MAY_OPEN|acc_mode)`)→ 未 `FMODE_OPENED` 则 `vfs_open()` → `security_file_post_open()` → `handle_truncate()`。`vfs_open()` → `do_dentry_open()` 见 [17-vfs-file.md](./17-vfs-file.md) 3.3。

### 3.11 创建/删除/rename 的入口

这些操作只需要**父目录**和一个"锁定好的"最后分量 dentry,当前源码树提供了一组 `start_*()`/`end_*()` 配对(取代旧文档里的 `lookup_one_len()` + 手工加锁):

| 入口 | 作用 | 锁 |
| ---- | ---- | ---- |
| `filename_parentat()`(`fs/namei.c:2904`) | 走到父目录,返回 `struct path *parent`、`qstr *last`、`last_type` | 无 |
| `start_dirop(parent, name, lookup_flags)`(`fs/namei.c:2945`) | `inode_lock_nested(dir, I_MUTEX_PARENT)` + `lookup_one_qstr_excl()`(`fs/namei.c:1796`:dcache 查找,未命中 `d_alloc` + `i_op->lookup()`;负 dentry 无 `LOOKUP_CREATE` → `-ENOENT`;正 dentry 有 `LOOKUP_EXCL` → `-EEXIST`) | 父目录 `i_rwsem` 写锁 |
| `start_creating(idmap, parent, name)`(`fs/namei.c:3405`) | `lookup_one_common()`(权限/名字检查)+ `start_dirop(LOOKUP_CREATE)` | 同上 |
| `start_removing(idmap, parent, name)` | 同上,但要求名字存在 | 同上 |
| `end_dirop(dentry)`(`fs/namei.c:2958`) | `inode_unlock(de->d_parent->d_inode)` + `dput()` | |
| `filename_create()`(`fs/namei.c:5067`) | `filename_parentat()` + `mnt_want_write()` + `start_dirop(LOOKUP_CREATE\|LOOKUP_EXCL)`,供 `vfs_mknod`/`vfs_mkdir`/`vfs_symlink` 的调用者使用 | |
| `lookup_one()` / `lookup_one_unlocked()`(`fs/namei.c:3199`/`3232`) | 内核内部文件服务器(nfsd 等)的单分量查找,前者要求调用者持 `i_rwsem` | |
| `lock_rename()`/`lock_two_directories()`(`fs/namei.c:3788`/`3753`)、`start_renaming()`(`fs/namei.c:3950`) | 按地址顺序锁两个父目录,防止 `rename(a/b, b/a)` 死锁 | |

对应的 `vfs_*()`(`vfs_create`/`vfs_mkdir`/`vfs_mknod`/`vfs_symlink`/`vfs_link`/`vfs_unlink`/`vfs_rmdir`/`vfs_rename`)做权限与 sticky 检查后调用 `i_op->create/mkdir/...`,本文不展开。

## 4. 关键代码走读

### 4.1 `fs/namei.c:2584(link_path_walk)` 主循环

```c
	for(;;) {
		struct mnt_idmap *idmap;
		const char *link;
		unsigned long lastword;

		idmap = mnt_idmap(nd->path.mnt);
		err = may_lookup(idmap, nd);
		if (unlikely(err))
			return err;

		nd->last.name = name;
		name = hash_name(nd, name, &lastword);

		switch(lastword) {
		case LAST_WORD_IS_DOTDOT:
			nd->last_type = LAST_DOTDOT;
			nd->state |= ND_JUMPED;
			break;
		case LAST_WORD_IS_DOT:
			nd->last_type = LAST_DOT;
			break;
		default:
			nd->last_type = LAST_NORM;
			nd->state &= ~ND_JUMPED;
			/* ... DCACHE_OP_HASH → d_op->d_hash() ... */
		}

		if (!*name)
			goto OK;
		do { name++; } while (unlikely(*name == '/'));
		if (unlikely(!*name)) {
OK:
			if (likely(!depth)) {
				nd->dir_vfsuid = i_uid_into_vfsuid(idmap, nd->inode);
				nd->dir_mode = nd->inode->i_mode;
				nd->flags &= ~LOOKUP_PARENT;
				return 0;
			}
			name = nd->stack[--depth].name;
			link = walk_component(nd, 0);
		} else {
			link = walk_component(nd, WALK_MORE);
		}
		if (unlikely(link)) {
			if (IS_ERR(link))
				return PTR_ERR(link);
			nd->stack[depth++].name = name;
			name = link;
			continue;
		}
		/* ... !d_can_lookup(nd->path.dentry) → -ENOTDIR ... */
	}
```

- `ND_JUMPED` 的设置/清除决定了 `complete_walk()` 是否要做 `d_weak_revalidate()`:`..` 总是置位(可能跨挂载),普通分量清除;符号链接、魔法链接、挂载点跳转也会置位。
- `dir_vfsuid`/`dir_mode` 只在 `depth == 0`(不是在符号链接内部)时记录,因为 `protected_symlinks`/`protected_regular` 关心的是**用户给出的那个目录**。
- `hash_name()` 顺便判定了 `.`/`..`,所以这两个分量不会进入 dcache 查找——dcache 里也没有它们的 dentry。

### 4.2 `fs/namei.c:1849(lookup_fast)` 的 RCU 分支

```c
	if (nd->flags & LOOKUP_RCU) {
		dentry = __d_lookup_rcu(parent, &nd->last, &nd->next_seq);
		if (unlikely(!dentry)) {
			if (!try_to_unlazy(nd))
				return ERR_PTR(-ECHILD);
			return NULL;                 /* 交给 ref-walk 的 lookup_slow() */
		}
		/* 这个序号验证:查 dentry 期间父目录没有被改过 */
		if (read_seqcount_retry(&parent->d_seq, nd->seq))
			return ERR_PTR(-ECHILD);

		status = d_revalidate(nd->inode, &nd->last, dentry, nd->flags);
		if (likely(status > 0))
			return dentry;
		if (!try_to_unlazy_next(nd, dentry))
			return ERR_PTR(-ECHILD);
		if (status == -ECHILD)           /* ->d_revalidate 要求非 RCU 重做 */
			status = d_revalidate(nd->inode, &nd->last, dentry, nd->flags);
	}
```

- 注释解释了为什么这里不需要 rename seqlock:并发 rename 导致的假阴性(找不到)只会让调用者退到 `lookup_slow()`,代价正确。
- `__d_lookup_rcu()` 内部已经用 `d_seq` 校验了读到的 `d_parent`/`d_name`,但**父目录的 `d_seq`** 是另一个对象,需要单独复查——子 dentry 没变不代表它还挂在同一个父目录下。

### 4.3 `fs/namei.c:941(try_to_unlazy)` 与 `fs/namei.c:1056(complete_walk)`

```c
static bool try_to_unlazy(struct nameidata *nd)
{
	if (unlikely(nd->flags & LOOKUP_CACHED)) { drop_links(nd); nd->depth = 0; goto out1; }
	if (unlikely(nd->depth && !legitimize_links(nd))) goto out1;
	if (unlikely(!legitimize_path(nd, &nd->path, nd->seq))) goto out;
	if (unlikely(!legitimize_root(nd))) goto out;
	leave_rcu(nd);
	return true;
out1:	nd->path.mnt = NULL; nd->path.dentry = NULL;
out:	leave_rcu(nd);
	return false;
}
```

```c
static int complete_walk(struct nameidata *nd)
{
	if (nd->flags & LOOKUP_RCU) {
		nd->flags &= ~LOOKUP_CACHED;
		if (!try_to_unlazy(nd))
			return -ECHILD;
	}
	if (unlikely(nd->flags & LOOKUP_IS_SCOPED)) {
		if (!path_is_under(&nd->path, &nd->root))
			return -EXDEV;
	}
	if (likely(!(nd->state & ND_JUMPED)))
		return 0;
	if (likely(!(dentry->d_flags & DCACHE_OP_WEAK_REVALIDATE)))
		return 0;
	status = dentry->d_op->d_weak_revalidate(dentry, nd->flags);
	return status > 0 ? 0 : (status ? status : -ESTALE);
}
```

- 切换顺序:先链接栈(最老的),再当前位置,最后 root——每一级都要在 `leave_rcu()` 之前拿到引用。
- `complete_walk()` 对 `LOOKUP_IS_SCOPED` 的检查是最后一道防线:即使 namei 其他地方有 bug 让路径跳出了 dirfd,也不会把一个完全在 root 之外的 fd 交给用户态。

### 4.4 `fs/namei.c:1693(__follow_mount_rcu)`:RCU 下跳挂载点

```c
	for (;;) {
		if (unlikely(flags & DCACHE_MANAGE_TRANSIT)) {
			int res = dentry->d_op->d_manage(path, true);     /* rcu=true:不能阻塞 */
			if (res)
				return res == -EISDIR;
			flags = dentry->d_flags;
		}
		if (flags & DCACHE_MOUNTED) {
			struct mount *mounted = __lookup_mnt(path->mnt, dentry);
			if (mounted) {
				path->mnt = &mounted->mnt;
				dentry = path->dentry = mounted->mnt.mnt_root;
				nd->state |= ND_JUMPED;
				nd->next_seq = read_seqcount_begin(&dentry->d_seq);
				flags = dentry->d_flags;
				if (read_seqretry(&mount_lock, nd->m_seq))   /* 挂载树变了 */
					return false;
				continue;                                   /* 继续往上叠的挂载 */
			}
			if (read_seqretry(&mount_lock, nd->m_seq))
				return false;
		}
		return !(flags & DCACHE_NEED_AUTOMOUNT);              /* 需要 automount 则退出 RCU */
	}
```

- 返回 true 表示"可以直接 `step_into()`,不需要慢路径";false 表示需要 `try_to_unlazy_next()` 后走 `traverse_mounts()`。
- `d_manage(path, true)` 由 autofs 实现,返回 0 表示放行、`-EISDIR` 表示"停在这里"、其他错误传递。

### 4.5 `fs/namei.c:2013(pick_link)` 的链接获取

```c
	res = READ_ONCE(inode->i_link);
	if (!res) {
		const char * (*get)(struct dentry *, struct inode *, struct delayed_call *);
		get = inode->i_op->get_link;
		if (nd->flags & LOOKUP_RCU) {
			res = get(NULL, inode, &last->done);
			if (res == ERR_PTR(-ECHILD) && try_to_unlazy(nd))
				res = get(link->dentry, inode, &last->done);
		} else {
			res = get(link->dentry, inode, &last->done);
		}
		if (!res)
			goto all_done;                        /* 纯跳转 */
		if (IS_ERR(res))
			return res;
	}
	if (*res == '/') {
		error = nd_jump_root(nd);
		if (unlikely(error)) return ERR_PTR(error);
		while (unlikely(*++res == '/')) ;
	}
	if (*res)
		return res;
all_done:
	put_link(nd);
	return NULL;
```

- `inode->i_link` 是 6.x 加入的"常量链接"快速路径(ext4 快速符号链接、`procfs` 的固定目标),省去一次 `->get_link()` 调用。
- `get(NULL, ...)` 是 RCU 模式的约定:文件系统若需要读 dentry(如要 `dentry->d_inode` 以外的东西或可能睡眠),返回 `ERR_PTR(-ECHILD)`,内核退出 RCU 后再调一次。

### 4.6 `fs/namei.c:4437(lookup_open)` 的创建分支

```c
	if (d_in_lookup(dentry)) {
		struct dentry *res = dir_inode->i_op->lookup(dir_inode, dentry, nd->flags);
		d_lookup_done(dentry);
		if (unlikely(res)) {
			if (IS_ERR(res)) { error = PTR_ERR(res); goto out_dput; }
			dput(dentry); dentry = res;
		}
	}
	if (dentry->d_inode || !(op->open_flag & O_CREAT))
		goto out;                              /* 存在,或不要求创建 */

	audit_inode_child(dir_inode, dentry, AUDIT_TYPE_CHILD_CREATE);
	if (unlikely(create_error)) { error = create_error; goto out_dput; }

	error = try_break_deleg(dir_inode, LEASE_BREAK_DIR_CREATE, &delegated_inode);
	if (error) goto out_dput;

	file->f_mode |= FMODE_CREATED;
	if (!dir_inode->i_op->create) { error = -EACCES; goto out_dput; }
	error = dir_inode->i_op->create(idmap, dir_inode, dentry, mode);
	if (error) goto out_dput;
```

- **`create_error` 的延迟使用**:若目录不可写(`-EROFS`)或 `may_o_create()` 失败,并不立刻返回,而是清掉 `O_CREAT` 继续查找——如果文件其实存在,`open(O_CREAT)` 应当成功打开它;只有确认不存在时才报创建错误(`-EEXIST` 优先于 `-EROFS` 的语义靠 `O_EXCL` 清 `O_TRUNC` 和 `atomic_open()` 里的 `-ENOENT` 替换实现)。
- `try_break_deleg()` 处理 NFS 委托:创建前要先收回目录的 `LEASE_BREAK_DIR_CREATE` 委托,可能阻塞,所以此前已经 `try_to_unlazy()`。

## 5. 配置与开关

| 选项 / 开关 | 影响 |
| ----------- | ---- |
| `CONFIG_DCACHE_WORD_ACCESS` | `hash_name()`/`full_name_hash()` 用按字访问版本(`asm/word-at-a-time.h`),否则逐字节 |
| `CONFIG_FS_POSIX_ACL` | `check_acl()`、`IS_POSIXACL()`;关闭后 `no_acl_inode()` 恒真 |
| `CONFIG_SECURITY` | `security_inode_permission()`/`security_inode_follow_link()` 等 LSM 钩子 |
| `CONFIG_AUDIT` / `CONFIG_AUDITSYSCALL` | `audit_getname()`/`audit_inode()`/`audit_log_path_denied()`,记录被拒绝的符号链接跟随 |
| `CONFIG_SYSCTL` | `fs.protected_symlinks`、`fs.protected_hardlinks`、`fs.protected_fifos`、`fs.protected_regular`(`fs/namei.c:1210`–`1260`) |
| `CONFIG_PREEMPT_RT` | 不直接影响 namei;但 RCU 下允许的阻塞更少 |
| `openat2(2)` 的 `RESOLVE_*` | 运行时开关:把 `LOOKUP_NO_XDEV`/`NO_MAGICLINKS`/`NO_SYMLINKS`/`BENEATH`/`IN_ROOT`/`CACHED` 交给 `build_open_flags()`(`fs/open.c:1337`);`RESOLVE_CACHED` 与 `O_CREAT\|O_TRUNC\|__O_TMPFILE` 同时给出 → `-EAGAIN` |
| 挂载选项 `nosymlinkfollow` | `MNT_NOSYMFOLLOW` → `pick_link()` 返回 `-ELOOP` |

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| dcache | `__d_lookup_rcu()`/`__d_lookup()`/`d_alloc_parallel()`/`d_revalidate`/`d_invalidate()`;`d_seq`/`rename_lock` 是 RCU-walk 的正确性基础(见 [16-vfs-dentry.md](./16-vfs-dentry.md)) |
| inode | `->lookup()`、`->permission()`、`->get_link()`、`->atomic_open()`、`->create()`;`i_opflags` 的 `IOP_FASTPERM`/`IOP_FASTPERM_MAY_EXEC`/`IOP_CACHED_LINK`(见 [15-vfs-inode.md](./15-vfs-inode.md)) |
| 挂载树 | `__lookup_mnt()`/`lookup_mnt()`、`mount_lock`、`mnt_flags`、`d_manage()`/`finish_automount()`(见 [33-vfs-mount.md](./33-vfs-mount.md)) |
| super_block | `s_flags`(`SB_RDONLY`/`SB_NOSUID`)、`s_iflags`(`SB_I_MULTIROOT`→`path_connected()`)、`s_d_flags`/`s_d_op`(见 [31-vfs-superblock.md](./31-vfs-superblock.md)) |
| file | `path_openat()` 产出的 `file` 由 `do_open()` → `vfs_open()` → `do_dentry_open()` 绑定;`fd_raw(dfd)` 用 `f_path` 作起点(见 [17-vfs-file.md](./17-vfs-file.md)) |
| 进程 | `current->fs` 的 `root`/`pwd`(`fs->seq`)、`current->nameidata`、`current_cred()` 的 fsuid/fsgid 与 `CAP_*`(见 [04-process.md](../process/04-process.md)) |
| RCU | `rcu_read_lock()` 保护的范围与 `call_rcu` 延迟释放(见 [20-rcu.md](../sync/20-rcu.md)) |
| idmapped mount | `mnt_idmap()` 与 `i_uid_into_vfsuid()`/`vfsuid_eq_kuid()`:同一 inode 在不同挂载下可映射为不同 uid(`Documentation/filesystems/idmappings.rst`) |

## 7. 参考资料

- `Documentation/filesystems/path-lookup.rst`(及同目录 `path-lookup.txt`):RCU-walk/ref-walk 的权威说明,`link_path_walk()`/`step_into()` 的逐步讲解。
- `Documentation/filesystems/directory-locking.rst`:目录操作(`i_rwsem`)的锁定规则,`start_dirop()`/`lock_rename()` 的依据。
- `Documentation/filesystems/idmappings.rst`:idmapped mount 与 `mnt_idmap`。
- `Documentation/filesystems/porting.rst`:从 `lookup_one_len()` 等旧接口迁移到 `start_creating()`/`lookup_one()` 的说明。
- `Documentation/admin-guide/sysctl/fs.rst`:`protected_symlinks`、`protected_hardlinks`、`protected_fifos`、`protected_regular`。
- 相关文档:[16-vfs-dentry.md](./16-vfs-dentry.md)(dcache 与并行查找)、[17-vfs-file.md](./17-vfs-file.md)(open 系统调用与 `do_dentry_open()`)、[33-vfs-mount.md](./33-vfs-mount.md)(挂载点与挂载树)、[15-vfs-inode.md](./15-vfs-inode.md)(inode 操作表)。
