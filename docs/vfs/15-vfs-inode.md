# 15 VFS inode:索引节点对象与 inode 缓存

> **对应源码**:`fs/inode.c`、`fs/fs-writeback.c`、`include/linux/fs.h`、`include/linux/fs/super_types.h`、`fs/super.c`、`fs/attr.c`、`fs/stat.c`
> **内核版本**:v7.3.9

## 1. 概述

VFS(Virtual File System,虚拟文件系统)用四个核心对象描述"文件":

| 对象 | 代表什么 | 本文 |
| ---- | -------- | ---- |
| `struct super_block` | 一个已挂载的文件系统实例 | [31-vfs-superblock.md](./31-vfs-superblock.md) |
| `struct inode` | **一个文件/目录的元数据**(类型、权限、属主、大小、链接数、时间戳) | 本篇 |
| `struct dentry` | 路径中的一个名字分量,把名字映射到 inode | [16-vfs-dentry.md](./16-vfs-dentry.md) |
| `struct file` | 一次 `open()` 建立的访问会话(位置、模式、操作表) | [17-vfs-file.md](./17-vfs-file.md) |

`struct inode` 既是 `ls -l`/`stat` 看到的全部持久属性,也是内核内部的状态载体:引用计数、脏标志、回写队列位置、LRU 位置。具体文件系统负责把磁盘上的 inode **读出并填充**成 `struct inode`;VFS 负责公共部分——**查找、缓存、引用计数、脏化、回写调度与回收**。这一套缓存机制称为 inode cache(icache)。

icache 由三部分组成:

1. **全局哈希表** `inode_hashtable`:按 `(super_block, inode 号)` 快速定位 inode,`iget_locked()` 的核心;
2. **每个超级块的 `s_inodes` 链表**:遍历该文件系统所有 inode(umount、配额、writeback);
3. **每个超级块的 `s_inode_lru`**:引用计数为 0 的空闲 inode 在此排队,内存紧张时由 shrinker 回收。

常用入口:文件系统读入一个 inode 用 `iget_locked()`/`iget5_locked()`;新建 inode 用 `new_inode()`;释放引用用 `iput()`;修改属性用 `notify_change()`;读取属性用 `vfs_getattr()`。

## 2. 关键数据结构

### 2.1 `struct inode`

定义于 `include/linux/fs.h:762`。源码把"RCU 路径查找与 `stat` 经常读的字段"放在结构体开头以获得较好的缓存局部性;下面按用途分组:

| 分组 | 字段 | 含义 | 保护 / 备注 |
| ---- | ---- | ---- | ----------- |
| 类型与权限 | `i_mode` | 文件类型(`S_IFREG`/`S_IFDIR`/`S_IFLNK`/…)与 `rwx` 位 | 修改需持 `i_rwsem` |
| | `i_opflags` | `IOP_*` 缓存位:`IOP_LOOKUP`、`IOP_FASTPERM`、`IOP_NOFOLLOW`、`IOP_XATTR`、`IOP_CACHED_LINK`、`IOP_MGTIME`… | 避免反复检查 `i_op` 是否实现某方法;`include/linux/fs.h:619` |
| | `i_flags` | `S_*` 标志:`S_SYNC`、`S_IMMUTABLE`、`S_NOATIME`、`S_I_VERSION`… | `include/linux/fs.h` "Inode flags" |
| | `i_acl`、`i_default_acl` | POSIX ACL 缓存,`ACL_NOT_CACHED` 表示未缓存 | `CONFIG_FS_POSIX_ACL` |
| 属主 | `i_uid`、`i_gid` | 属主/属组(`kuid_t`/`kgid_t`,始终是 init user namespace 中的值) | 写入用 `i_uid_write()`/`i_gid_write()` |
| 关联对象 | `i_op` | `struct inode_operations *` | 见 2.3 |
| | `i_sb` | 所属超级块 | |
| | `i_mapping` | 页缓存/回写用的 `address_space`,几乎总是 `&i_data` | |
| 统计数据 | `i_ino` | inode 号 | |
| | `i_nlink` / `__i_nlink` | 硬链接数(联合体)。读用 `i_nlink`,**改必须用** `inc_nlink()`/`drop_nlink()`/`set_nlink()`/`clear_nlink()` | 这些 helper 同时维护 `sb->s_remove_count` |
| | `i_rdev` | 设备号(字符/块设备) | |
| | `i_size` | 文件大小 | 读 `i_size_read()`(`include/linux/fs.h:1125`),写 `i_size_write()`(`include/linux/fs.h:1154`)。64 位下用 `smp_load_acquire`/`smp_store_release` 配对;32 位 SMP 用 `i_size_seqcount` |
| | `i_atime_sec/i_mtime_sec/i_ctime_sec`、`*_nsec` | 三个时间戳 | 用 `inode_get_atime()`/`inode_get_mtime()`/`inode_get_ctime()` 读 |
| 锁 | `i_lock` | 自旋锁,保护 `i_state`、`i_hash`、`__iget()`、`i_io_list`、`i_blocks`/`i_bytes` | `fs/inode.c:34` |
| | `i_rwsem` | inode 主锁(读写信号量),`inode_lock()`/`inode_unlock()` | `include/linux/fs.h:1024` |
| 状态 | `i_state` | `struct inode_state_flags`,**必须**通过 `inode_state_read()`/`inode_state_set()`/`inode_state_clear()`/`inode_state_assign()`/`inode_state_replace()` 访问 | `include/linux/fs.h:880`–`946` |
| | `dirtied_when`、`dirtied_time_when` | 脏化时刻(jiffies),用于回写排序与 lazytime 过期 | |
| 链表 | `i_hash` | 哈希链节点 | `inode_hash_lock` + RCU |
| | `i_io_list` | 回写队列节点(`wb->b_dirty`/`b_io`/`b_more_io`/`b_dirty_time`) | `wb->list_lock` |
| | `i_wb` | 关联的 cgroup writeback | `CONFIG_CGROUP_WRITEBACK` |
| | `i_lru` | 超级块 inode LRU 节点 | `s_inode_lru` 的 list_lru 锁 |
| | `i_sb_list` | `sb->s_inodes` 链表节点 | `sb->s_inode_list_lock` |
| | `i_wb_list` | `sb->s_inodes_wb` 链表节点(sync 时等待回写完成) | |
| | `i_dentry` / `i_rcu` | 联合体:指向本 inode 的所有 dentry(别名链表)头;释放后复用为 RCU 头 | |
| 计数 | `i_count` | 引用计数 | 读用 `icount_read()`(需 `i_lock`)/`icount_read_once()`;`ihold()`/`igrab()`/`iput()` |
| | `i_dio_count` | 进行中的直接 I/O 数,`inode_dio_wait()` | |
| | `i_writecount` | 写者计数:正数表示有写打开(`get_write_access()`),负数表示拒绝写(`deny_write_access()`,正在 `exec`) | `include/linux/fs.h:2838` |
| | `i_readcount` | 只读打开计数 | `CONFIG_IMA` 或 `CONFIG_FILE_LOCKING` |
| 操作表 | `i_fop` / `free_inode` | 联合体:默认 `file_operations`,释放阶段复用为 `->free_inode` 回调 | `do_dentry_open()` 用 `fops_get(inode->i_fop)` |
| | `i_flctx` | 文件锁上下文 | |
| 页缓存 | `i_data` | 内嵌的 `struct address_space` | |
| 特殊类型 | `i_devices` / `i_linklen` | 联合体:字符设备链表,或缓存符号链接的长度 | |
| | `i_pipe` / `i_cdev` / `i_link` / `i_dir_seq` | 联合体:管道、字符设备、符号链接目标、目录修改序号(`start_dir_add()`) | |
| 其他 | `i_version`、`i_sequence` | inode 版本号(NFS 委派、`I_VERSION`)/ futex 用序列号 | |
| | `i_fsnotify_mask`、`i_fsnotify_marks` | fsnotify 监听 | `CONFIG_FSNOTIFY` |
| | `i_private` | 文件系统私有指针 | |

> **与经典资料不同**:`i_state` 不是裸 `unsigned long`,而是 `struct inode_state_flags`,并被一组 `inode_state_*()` inline helper 包裹(`include/linux/fs.h:880`–`946`),带 `lockdep_assert_held(&inode->i_lock)` 检查;持 `i_lock` 的版本与 `*_once` 无锁版本严格区分。引用计数也改为通过 `icount_read()` 读取。

### 2.2 `i_state` 状态位

定义于 `include/linux/fs.h:723`(`enum inode_state_flags_enum`),注释见 `include/linux/fs.h:632`–`712`:

| 标志 | 含义 |
| ---- | ---- |
| `I_NEW` | 新 inode 尚未填充完成。既是"锁"(`iget_locked()` 返回时设置,文件系统填完后 `unlock_new_inode()` 清除)又是"完成通知"(其他查找者在 `__I_NEW` 位上等待) |
| `I_CREATING` | 新 inode 正在分配 inode 号的过程中(`insert_inode_locked()`),并发查找到它时返回 `-ESTALE`/`-EBUSY` |
| `I_DIRTY_SYNC` | inode 本身脏(通常只是时间戳),`fdatasync()` 不必写 |
| `I_DIRTY_DATASYNC` | 与数据相关的 inode 变化(如大小),`fdatasync()` 需要写 |
| `I_DIRTY_PAGES` | inode 有脏页;inode 自身可能干净 |
| `I_DIRTY_TIME` | lazytime 下仅时间戳脏;一旦 `I_DIRTY_INODE` 置位就被吸收 |
| `I_SYNC` | inode 正在回写;回写期间该位也把 inode 钉在内存中 |
| `I_REFERENCED` | 在 LRU 上但最近被引用过(`iput_final()` 设置),回收时给它再一次机会 |
| `I_WILL_FREE` | `i_count == 0`,调用 `write_inode_now()` 前必须设置;之后必须转 `I_FREEING` |
| `I_FREEING` | inode 即将释放,仍可能有脏页/脏数据待处理 |
| `I_CLEAR` | `clear_inode()` 设置,inode 已干净可销毁;保留 `I_FREEING` |
| `I_LRU_ISOLATING` | 正在从 LRU 隔离(可能在丢弃页缓存),没有持 `i_count` |
| `I_WB_SWITCH` | cgroup writeback 切换中 |
| `I_LINKABLE` | 允许 `i_nlink` 从 0 变回 1(如 overlayfs / 目录 rename) |
| `I_OVL_INUSE` | overlayfs 占用 upper/work 目录 |
| `I_DONTCACHE` | 一旦不再使用立即驱逐(`d_mark_dontcache()`) |
| `I_SYNC_QUEUED` | 已在 `b_io`/`b_more_io` 中,`mark_inode_dirty()` 不再移动它 |
| `I_PINNING_NETFS_WB` | 为 netfs/fscache 回写钉住 inode |
| `I_METADATA_WRITEBACK` | inode 元数据 I/O 已提交但未完成,`fsync` 需等待 |

组合宏:`I_DIRTY_INODE = I_DIRTY_SYNC | I_DIRTY_DATASYNC`,`I_DIRTY = I_DIRTY_INODE | I_DIRTY_PAGES`,`I_DIRTY_ALL = I_DIRTY | I_DIRTY_TIME`。

### 2.3 `struct inode_operations`

定义于 `include/linux/fs.h:1998`,由具体文件系统提供,决定"对 inode 本身能做什么":

| 方法 | 用途 |
| ---- | ---- |
| `lookup(dir, dentry, flags)` | 在目录中按名查找,填充一个负 dentry(见 16 篇) |
| `permission(idmap, inode, mask)` | 自定义权限检查;未实现则走 `generic_permission()` |
| `get_inode_acl()` / `get_acl()` / `set_acl()` | POSIX ACL |
| `get_link()` | 解析符号链接 |
| `readlink()` | 旧式 readlink(未缓存链接的文件系统) |
| `create()`、`link()`、`unlink()`、`symlink()`、`mkdir()`、`rmdir()`、`mknod()`、`rename()` | 命名空间操作,由 `vfs_*()` 在持父目录 `i_rwsem` 后调用 |
| `setattr(idmap, dentry, iattr *)` | 修改属性;未实现则 `setattr_copy()` + `mark_inode_dirty()` |
| `getattr(idmap, path, kstat *, request_mask, flags)` | 填充 `struct kstat`;未实现则 `generic_fillattr()` |
| `listxattr()`、`fiemap()` | 扩展属性、extent 映射 |
| `update_time(inode, type, flags)`、`sync_lazytime(inode)` | 时间戳更新(默认 `generic_update_time()`) |
| `atomic_open()`、`tmpfile()` | 无锁 open、`O_TMPFILE` |
| `fileattr_get()` / `fileattr_set()` | `FS_IOC_GETFLAGS`/`SETFLAGS` 风格的标志 |

### 2.4 `struct super_operations`

定义于 `include/linux/fs/super_types.h:83`,与 inode 生命周期直接相关的回调:

| 方法 | 说明 |
| ---- | ---- |
| `alloc_inode(sb)` | 从文件系统自己的 slab(通常内嵌 `struct ext4_inode_info`)分配 inode;未实现则用全局 `inode_cachep` |
| `destroy_inode(inode)` / `free_inode(inode)` | 释放阶段的回调,见 3.6 |
| `dirty_inode(inode, flags)` | `__mark_inode_dirty()` 通知文件系统 inode 被脏化(如写日志) |
| `write_inode(inode, wbc)` | 把 inode 本身写回磁盘 |
| `sync_inode_metadata(inode, wbc)` | 等待/提交已发出的元数据 I/O(配合 `I_METADATA_WRITEBACK`) |
| `drop_inode(inode)` | `i_count` 归零时决定是否驱逐;默认 `inode_generic_drop()` = `!i_nlink || inode_unhashed()` |
| `evict_inode(inode)` | 驱逐时释放资源;未实现则 `truncate_inode_pages_final()` + `clear_inode()` |
| `nr_cached_objects()` / `free_cached_objects()` | 文件系统私有缓存的 shrinker 回调 |

### 2.5 icache 全局变量

`fs/inode.c:59`–`75`:

```c
static unsigned int i_hash_mask __ro_after_init;            /* 哈希桶数 - 1 */
static unsigned int i_hash_shift __ro_after_init;
static struct hlist_head *inode_hashtable __ro_after_init;  /* 全局哈希表 */
static __cacheline_aligned_in_smp DEFINE_SPINLOCK(inode_hash_lock);
const struct address_space_operations empty_aops = {};      /* 未初始化 inode 的空 aops */
static DEFINE_PER_CPU(unsigned long, nr_inodes);            /* 系统中 inode 总数(近似) */
static DEFINE_PER_CPU(unsigned long, nr_unused);            /* LRU 上空闲 inode 数 */
static struct kmem_cache *inode_cachep __ro_after_init;     /* "inode_cache" slab */
```

哈希函数 `fs/inode.c:654(hash)`:输入 `(sb, hashval)` 混合 `GOLDEN_RATIO_PRIME` 与 `L1_CACHE_BYTES`,再按 `i_hash_shift` 折叠到 `i_hash_mask` 范围内;桶地址为 `inode_hashtable + hash(sb, hashval)`。

## 3. 核心流程

### 3.1 初始化

```text
start_kernel()
  ├─ vfs_caches_init_early()           # init/main.c:1059
  │    └─ inode_init_early()           # fs/inode.c:2654:分配 inode_hashtable
  │                                    #   (alloc_large_system_hash "Inode-cache";
  │                                    #    NUMA hashdist 时推迟到下面)
  └─ vfs_caches_init()                 # init/main.c:1185
       └─ inode_init()                 # fs/inode.c:2674
            ├─ kmem_cache_create("inode_cache", ..., init_once)
            └─ 若 hashdist,此时才分配哈希表
```

- `init_once()`(slab 构造函数)→ `inode_init_once()`(`fs/inode.c:493`):`memset` 清零、初始化各链表头、`__address_space_init_once()`、`i_size_ordered_init()`。这些只需在对象首次分配时做一次。
- `inode_init_always_gfp()`(`fs/inode.c:223`)在**每次**分配时重置字段:`i_count = 1`、`__i_nlink = 1`、`i_op = &empty_iops`、`i_fop = &no_open_fops`、`mapping->a_ops = &empty_aops`、`i_mapping = &i_data`、`i_acl = ACL_NOT_CACHED`、`security_inode_alloc()` 等。
- 内核参数 `ihash_entries=`(`fs/inode.c:2646`)可指定哈希桶数。

### 3.2 锁规则

`fs/inode.c:32`–`57` 的注释给出了完整规则,摘录:

```text
inode->i_lock 保护:        i_state、i_hash、__iget()、i_io_list
s_inode_list_lock 保护:    sb->s_inodes、inode->i_sb_list
s_inode_lru 的 list_lru 锁: sb->s_inode_lru、inode->i_lru
wb->list_lock 保护:        wb->b_{dirty,io,more_io,dirty_time}、inode->i_io_list
inode_hash_lock 保护:      inode_hashtable、inode->i_hash

锁顺序:
  s_inode_list_lock → i_lock → inode LRU 锁
  wb->list_lock     → i_lock
  inode_hash_lock   → i_lock
```

`i_rwsem` 是另一维度的锁(可睡眠),按 lockdep 子类区分:`I_MUTEX_PARENT`、`I_MUTEX_CHILD`、`I_MUTEX_XATTR`、`I_MUTEX_NONDIR2`、`I_MUTEX_PARENT2`(`include/linux/fs.h:1003`),用于 rename 等需要同时锁两个 inode 的场景(`lock_two_nondirectories()`,`fs/inode.c:1266`)。

### 3.3 查找与创建:`iget_locked()` 系列

```mermaid
flowchart TD
    A[iget_locked sb, ino] --> B[find_inode_fast 无锁 RCU 查找]
    B -- 命中且 igrab_from_hash 成功 --> R[返回,引用 +1]
    B -- 命中但 I_FREEING/I_WILL_FREE --> W[__wait_on_freeing_inode 等待 I_NEW 位]
    W --> B
    B -- 命中但仍在 I_NEW --> WN[wait_on_new_inode] --> R
    B -- 未命中 --> AL[alloc_inode sb]
    AL --> L[spin_lock inode_hash_lock]
    L --> B2[find_inode_fast 再查一次]
    B2 -- 已被他人插入 --> D[destroy_inode 新对象] --> R
    B2 -- 仍未命中 --> I["i_ino = ino; i_state = I_NEW;<br/>hlist_add_head_rcu; inode_sb_list_add"]
    I --> RN[返回带 I_NEW 的 inode]
    RN --> FS[文件系统从磁盘读入并填充字段]
    FS --> U["unlock_new_inode:<br/>清 I_NEW|I_CREATING 并唤醒等待者"]
```

要点:

1. **两段式无锁查找**。`find_inode_fast()`(`fs/inode.c:1091`)在 `rcu_read_lock()` 下遍历桶链表;命中后先尝试 `igrab_from_hash()`(`fs/inode.c:1656`)——若 `i_state` 不含 `I_NEW|I_CREATING|I_FREEING|I_WILL_FREE` 且 `atomic_add_unless(&i_count, 1, 0)` 成功,则完全不拿 `i_lock` 就拿到引用。否则拿 `i_lock` 复查:`I_FREEING|I_WILL_FREE` 则 `__wait_on_freeing_inode()` 等待 evict 完成后重来;`I_CREATING` 则返回 `-ESTALE`;`I_NEW` 则 `__iget()` 后由调用者 `wait_on_new_inode()` 等待填充完成。
2. **失败后再分配、再加锁复查**。`alloc_inode()`(`fs/inode.c:332`)优先调用 `sb->s_op->alloc_inode`,否则 `alloc_inode_sb(sb, inode_cachep, GFP_KERNEL)`;拿 `inode_hash_lock` 后再 `find_inode_fast(hash_locked=true)`,防止两人同时分配同一 inode 号。若已有人插入,自己刚分配的 `destroy_inode()` 掉。
3. **返回约定**。新插入的 inode 带 `I_NEW`,`i_count == 1`,调用者(文件系统)**必须**填充后调用 `unlock_new_inode()`(`fs/inode.c:1226`:`smp_wmb()` → 清 `I_NEW | I_CREATING` → `inode_wake_up_bit(__I_NEW)`);填充失败则 `discard_new_inode()`(`fs/inode.c:1241`,清 `I_NEW` 后 `iput()`)。

同族函数:

| 函数 | 场景 |
| ---- | ---- |
| `iget5_locked(sb, hashval, test, set, data)` `fs/inode.c:1395` | inode 号不足以唯一标识(如 FAT 用 `i_pos`),由 `test()` 比较、`set()` 初始化 hash 值。`ilookup5()` 命中则直接返回,否则 `alloc_inode()` + `inode_insert5()` |
| `inode_insert5(inode, hashval, test, set, data)` `fs/inode.c:1318` | 对**已分配**的 inode 做"查找或插入",返回带 `I_NEW` 的 inode 或已存在者 |
| `iget5_locked_rcu()` `fs/inode.c:1428` | 同上,但 `test()` 需容忍 inode 不稳定(可在 RCU 下调用) |
| `insert_inode_locked(inode)` / `insert_inode_locked4()` `fs/inode.c:1903` / `1957` | 文件系统**自选**新 inode 号后插入;若撞号返回 `-EBUSY`。插入时置 `I_NEW | I_CREATING`,使并发查找者得到 `-ESTALE` 而非拿到半成品 |
| `ilookup(sb, ino)` / `ilookup5()` `fs/inode.c:1750` / `1720` | 只查找不分配,会等待 `I_NEW` |
| `ilookup5_nowait()` `fs/inode.c:1689` / `find_inode_nowait()` `fs/inode.c:1798` | 不等待版本,供需要严格非阻塞的调用者 |
| `find_inode_rcu()` / `find_inode_by_ino_rcu()` `fs/inode.c:1846` / `1884` | RCU 查找不取引用 |
| `iunique(sb, max_reserved)` `fs/inode.c:1572` | 为没有持久 inode 号的文件系统生成唯一 inode 号(在哈希表中检查) |
| `new_inode(sb)` `fs/inode.c:1188` | 分配 + `inode_sb_list_add()`,不哈希;文件系统随后自行选号并 `insert_inode_locked()` |

### 3.4 引用计数

`i_count` 是 `atomic_t`,规则很简单:

- `ihold(inode)`(`fs/inode.c:1599`):**已经持有**一个引用时再取一个(`WARN_ON(atomic_inc_return() < 2)`)。
- `igrab(inode)`(`fs/inode.c:1606`):从任意合法引用(如 dentry、LRU 遍历中)尝试取引用;若 inode 正在释放返回 `NULL`。
- `__iget(inode)`(`include/linux/fs.h:3037`):持 `i_lock` 且已确认不在 `I_FREEING|I_WILL_FREE` 时使用。
- `iput(inode)`(`fs/inode.c:2048`):放引用,可能睡眠。

### 3.5 生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> I_NEW: iget_locked / insert_inode_locked
    I_NEW --> Live: unlock_new_inode
    I_NEW --> [*]: discard_new_inode (填充失败)
    Live --> Dirty: __mark_inode_dirty (I_DIRTY_*)
    Dirty --> Live: __writeback_single_inode 清脏位
    Live --> LRU: iput 最后引用, drop_inode==0 且 SB_ACTIVE
    LRU --> Live: igrab / iget_locked 再命中
    LRU --> I_FREEING: prune_icache_sb (inode_lru_isolate)
    Live --> I_WILL_FREE: iput 最后引用, drop_inode!=0 且 nlink>0
    I_WILL_FREE --> I_FREEING: write_inode_now 完成
    Live --> I_FREEING: iput 最后引用, nlink==0 (直接丢弃)
    I_FREEING --> I_CLEAR: clear_inode
    I_CLEAR --> [*]: destroy_inode → call_rcu → i_callback
```

`iput()` 的最后引用处理在 `iput_final()`(`fs/inode.c:1992`)中决定去留:

```text
iput(inode)
  ├─ atomic_add_unless(&i_count, -1, 1) 成功 → 直接返回(快路径)
  ├─ sync_lazytime(inode) 需要写回 → retry
  ├─ 拿 i_lock;若 I_DIRTY_TIME 且 nlink>0 → 放锁 retry(让 lazytime 先落盘)
  └─ atomic_dec_and_test(&i_count) 归零 → iput_final(inode)
        drop = op->drop_inode ? op->drop_inode(inode) : inode_generic_drop(inode)
        if (!drop && !(I_DONTCACHE) && (sb->s_flags & SB_ACTIVE))
              __inode_lru_list_add(inode, rotate=true)   # 留在缓存
        else if (drop)  I_FREEING
        else            I_WILL_FREE → write_inode_now(inode, 1) → I_FREEING
        inode_lru_list_del(inode); evict(inode)
```

`__inode_lru_list_add()`(`fs/inode.c:551`)只把**干净、空闲、页缓存可回收**的 inode 放上 LRU:跳过带 `I_DIRTY_ALL | I_SYNC | I_FREEING | I_WILL_FREE` 的、`icount_read()` 非零的、`SB_ACTIVE` 未置位的、`!mapping_shrinkable()` 的。若已在 LRU 上且 `rotate` 为真,则置 `I_REFERENCED`。

### 3.6 驱逐:`evict()` 与销毁

`evict()`(`fs/inode.c:798`)是所有 inode 释放的必经之路,前置条件:已置 `I_FREEING`、已不在 LRU 上。

```text
evict(inode)
  ├─ inode_io_list_del(inode)             # 从 wb 的 b_dirty/b_io/... 摘除
  ├─ inode_sb_list_del(inode)             # 从 sb->s_inodes 摘除
  ├─ 持 i_lock:inode_wait_for_lru_isolating(); inode_wait_for_writeback()
  ├─ if (i_nlink && I_METADATA_WRITEBACK) sync_inode_metadata(inode, 1)
  ├─ op->evict_inode ? op->evict_inode(inode)
  │                   : truncate_inode_pages_final(&i_data); clear_inode(inode)
  ├─ S_ISCHR && i_cdev → cd_forget(inode)
  ├─ remove_inode_hash(inode) → __remove_inode_hash()
  ├─ inode_wake_up_bit(inode, __I_NEW)    # 唤醒在 __wait_on_freeing_inode 的人
  ├─ BUG_ON(i_state != I_FREEING | I_CLEAR)
  └─ destroy_inode(inode)
```

`clear_inode()`(`fs/inode.c:754`):销毁 `i_pages` xarray(`xa_destroy`),断言 `nrpages == 0`,把状态置为 `I_FREEING | I_CLEAR`。

`destroy_inode()`(`fs/inode.c:380`,static):先 `__destroy_inode()`(`fs/inode.c:359`:脱离 wb、`security_inode_free()`、`fsnotify_inode_delete()`、释放锁上下文和 ACL、`nr_inodes--`),然后调用 `ops->destroy_inode()`;最终通过 `call_rcu(&i_rcu, i_callback)` 在宽限期后调用 `ops->free_inode` 或 `free_inode_nonrcu()`(`kmem_cache_free`)。RCU 延迟是因为 `find_inode_*()` 允许无锁遍历哈希链。

批量驱逐:`evict_inodes(sb)`(`fs/inode.c:885`)在 `generic_shutdown_super()` 清掉 `SB_ACTIVE` 后调用,把所有 `i_count == 0` 的 inode 置 `I_FREEING` 并移到本地链表,再 `dispose_list()` 逐个 `evict()`。

### 3.7 回收:shrinker 路径

```text
内存压力 → shrinker "sb-<fs>:<dev>" (fs/super.c:383 注册)
  └─ super_cache_scan()                       fs/super.c:181
       ├─ 按对象数比例切分 nr_to_scan:dentries / inodes / fs_objects
       ├─ prune_dcache_sb()                   (先回收 dentry,因为它钉住 inode)
       └─ prune_icache_sb(sb, sc)             fs/inode.c:1025
            ├─ list_lru_shrink_walk(&sb->s_inode_lru, sc, inode_lru_isolate, &freeable)
            └─ dispose_list(&freeable)        → evict()
```

`inode_lru_isolate()`(`fs/inode.c:939`)对每个 LRU 上的 inode:

1. `spin_trylock(&i_lock)` 失败 → `LRU_SKIP`;正在 `I_LRU_ISOLATING` → `LRU_SKIP`;
2. 若 `icount != 0`,或状态里除 `I_REFERENCED | I_METADATA_WRITEBACK` 外还有别的位(被重新引用/脏化),或 `!mapping_shrinkable()` → **懒删除**:`list_lru_isolate()`,`LRU_REMOVED`(不释放);
3. 若带 `I_REFERENCED` → 清位并 `LRU_ROTATE`(移到 LRU 尾部,再给一轮机会);
4. 若页缓存非空 → `inode_pin_lru_isolating()`,放锁,`invalidate_mapping_pages(&i_data, 0, -1)` 回收页缓存,`LRU_RETRY`;回收的页计入 `PGINODESTEAL`/`KSWAPD_INODESTEAL`;
5. 否则置 `I_FREEING`,`list_lru_isolate_move()` 到 `freeable`,`LRU_REMOVED`。

### 3.8 脏化与回写

脏化的统一入口是 `__mark_inode_dirty(inode, flags)`(`fs/fs-writeback.c:2716`),外层包装 `mark_inode_dirty()`(置 `I_DIRTY_INODE`)与 `mark_inode_dirty_sync()`(只置 `I_DIRTY_SYNC`)在 `include/linux/fs.h:2208`/`2213`。

```text
__mark_inode_dirty(inode, flags)
  ├─ flags 含 I_DIRTY_INODE:
  │    ├─ 若原已有 I_DIRTY_TIME → 一并带上,通知时让文件系统顺带写时间戳
  │    ├─ sb->s_op->dirty_inode(inode, I_DIRTY_INODE|I_DIRTY_TIME)   (如 ext4 写日志)
  │    │   或 (仅 I_DIRTY_TIME 被吸收时) i_op->sync_lazytime(inode)
  │    └─ flags &= ~I_DIRTY_TIME          (I_DIRTY_INODE 吸收 I_DIRTY_TIME)
  ├─ smp_mb();若 i_state 已含全部 flags → 返回(无锁快路径)
  ├─ 持 i_lock:was_dirty = i_state & I_DIRTY; inode_attach_wb(); i_state |= flags
  ├─ 若 !was_dirty:wb = locked_inode_to_wb_and_lock_list(inode) 并再拿 i_lock
  ├─ 若 I_SYNC_QUEUED → 只是更新状态(flusher 稍后会重新归位)
  ├─ 非 blkdev 且 inode_unhashed → 不入队;I_FREEING → 不入队
  └─ 若 !was_dirty:
       dirtied_when = jiffies (dirtytime 时还记 dirtied_time_when)
       dirty_list = I_DIRTY ? &wb->b_dirty : &wb->b_dirty_time
       inode_io_list_move_locked(inode, wb, dirty_list)
       若是该 bdi 第一个脏 inode → wb_wakeup_delayed(wb)
```

回写入口 `writeback_single_inode(inode, wbc)`(`fs/fs-writeback.c:1906`):

```text
writeback_single_inode
  ├─ 持 i_lock:若已在 I_SYNC:WB_SYNC_NONE 直接返回;WB_SYNC_ALL 等待
  ├─ 若 !I_DIRTY_ALL(且 WB_SYNC_ALL 时无 WRITEBACK 页、无 I_METADATA_WRITEBACK)→ 返回
  ├─ i_state |= I_SYNC; wbc_attach_and_unlock_inode()
  ├─ __writeback_single_inode(inode, wbc)            fs/fs-writeback.c:1798
  │    ├─ do_writepages(mapping, wbc)                → a_ops->writepages 写脏页
  │    ├─ WB_SYNC_ALL 且非 for_sync → filemap_fdatawait(mapping) 等数据落盘
  │    ├─ I_DIRTY_TIME 且(完整性同步或已过期)→ sync_lazytime(inode)
  │    ├─ 持 i_lock:读取并清掉 I_DIRTY 位;smp_mb();
  │    │   若 mapping 仍带 PAGECACHE_TAG_DIRTY → 重新置 I_DIRTY_PAGES
  │    ├─ 若脏的不只是页 → write_inode() → sb->s_op->write_inode(inode, wbc)
  │    └─ WB_SYNC_ALL 且 I_METADATA_WRITEBACK → 清位并 s_op->sync_inode_metadata()
  ├─ wb = inode_to_wb_and_lock_list(inode); 持 i_lock
  └─ 若仍脏:未 queued 则 redirty_tail_locked() 回 b_dirty 尾部 / 回 b_dirty_time
     否则 inode_cgwb_move_to_attached();inode_sync_complete(inode) 清 I_SYNC 并唤醒
```

按需回写的封装:`sync_inode_metadata(inode, wait)`(`fs/fs-writeback.c:3115`,`nr_to_write = 0` 只写元数据)与 `write_inode_now(inode, sync)`(`fs/fs-writeback.c:3089`)都构造 `writeback_control` 后调用 `writeback_single_inode()`。

**lazytime**:挂载选项 `lazytime`(`SB_LAZYTIME`)下,纯时间戳更新只置 `I_DIRTY_TIME`,inode 进入 `b_dirty_time`;`dirtytime_expire_seconds`(默认 12 小时,`vm.dirtytime_expire_seconds`)到期由 `wakeup_dirtytime_writeback()`(`fs/fs-writeback.c:2635`)唤醒 flusher,或在 `iput()` 最后引用时由 `sync_lazytime()`(`fs/fs-writeback.c:1774`)转为真正的 `I_DIRTY_SYNC`。

### 3.9 时间戳

| 函数 | 位置 | 作用 |
| ---- | ---- | ---- |
| `current_time(inode)` | `fs/inode.c:2447` | 取粗粒度实时时钟;多粒度时间戳(`IOP_MGTIME`)且 ctime 被查询过(`I_CTIME_QUERIED`)时用精细时钟;最后 `timestamp_truncate()` 到文件系统粒度 |
| `inode_update_time(inode, type, flags)` | `fs/inode.c:2233` | `FS_UPD_ATIME` → `inode_update_atime()`;`FS_UPD_CMTIME` → `inode_update_cmtime()`(同时处理 `i_version`)。返回应标记的 `I_DIRTY_*` |
| `generic_update_time()` | `fs/inode.c:2256` | `inode_update_time()` + `__mark_inode_dirty()`;`IOCB_NOWAIT` 且有 `->dirty_inode` 时返回 `-EAGAIN` |
| `atime_needs_update(path, inode)` / `touch_atime(path)` | `fs/inode.c:2288` / `2324` | 读路径更新 atime:先看 `S_NOATIME`/`MNT_NOATIME`/`SB_NODIRATIME` 等,`relatime` 由 `relatime_need_update()`(`fs/inode.c:2133`)判断(mtime/ctime 不早于 atime,或距上次 ≥ 1 天才更新)。用 `sb_start_write_trylock()` + `mnt_get_write_access()`,失败就静默跳过 |
| `file_update_time(file)` | `fs/inode.c:2523` | 写路径更新 mtime/ctime:`need_cmtime_update()` 避免无变化时脏化 |
| `file_modified(file)` / `kiocb_modified(iocb)` | `fs/inode.c:2569` / `2586` | 写之前的"标准动作":`file_remove_privs_flags()` 清 suid/sgid(`dentry_needs_remove_privs()` → `notify_change(ATTR_FORCE | ATTR_KILL_SUID | ATTR_KILL_SGID | ATTR_KILL_PRIV)`)再 `file_update_time_flags()` |

### 3.10 属性修改与读取

- **修改**:`chmod/chown/utimes/truncate` 最终都走 `notify_change(idmap, dentry, iattr *, delegated_inode *)`(`fs/attr.c:427`):`setattr_prepare()` 检查合法性(`fs/attr.c:161`)→ 调用 `i_op->setattr()` 或 `setattr_copy()`(`fs/attr.c:342`)把 `iattr` 复制进 inode → `mark_inode_dirty()`。
- **读取**:`vfs_getattr()`(`fs/stat.c:258`)→ `vfs_getattr_nosec()` → `i_op->getattr()` 或 `generic_fillattr()`(`fs/stat.c:82`)从 inode 字段直接填 `struct kstat`。
- **特殊文件**:`init_special_inode(inode, mode, rdev)`(`fs/inode.c:2700`)按类型给 `i_fop` 赋 `def_chr_fops`/`def_blk_fops`/`pipefifo_fops`,socket 保持 `no_open_fops`。
- **新建时的属主**:`inode_init_owner(idmap, inode, dir, mode)`(`fs/inode.c:2740`)处理 setgid 目录继承与 `S_ISGID` 清理。

## 4. 关键代码走读

### 4.1 `fs/inode.c:1472(iget_locked)`

```c
again:
	inode = find_inode_fast(sb, head, ino, false, &isnew);
	if (inode) {
		if (IS_ERR(inode))
			return NULL;
		if (unlikely(isnew))
			wait_on_new_inode(inode);
		if (unlikely(inode_unhashed(inode))) {
			iput(inode);
			goto again;
		}
		return inode;
	}

	inode = alloc_inode(sb);
	if (inode) {
		struct inode *old;

		spin_lock(&inode_hash_lock);
		/* We released the lock, so.. */
		old = find_inode_fast(sb, head, ino, true, &isnew);
		if (!old) {
			inode->i_ino = ino;
			spin_lock(&inode->i_lock);
			inode_state_assign(inode, I_NEW);
			hlist_add_head_rcu(&inode->i_hash, head);
			spin_unlock(&inode->i_lock);
			spin_unlock(&inode_hash_lock);
			inode_sb_list_add(inode);
			/* Return the locked inode with I_NEW set, the
			 * caller is responsible for filling in the contents
			 */
			return inode;
		}
		/* ...有人抢先插入:销毁刚分配的,改用旧对象... */
```

- `isnew` 告诉调用者命中时 inode 是否仍处于 `I_NEW`;若是,说明另一个线程正在填充,`wait_on_new_inode()` 等它 `unlock_new_inode()`。
- `inode_unhashed()` 复查是因为在拿到引用与检查之间,inode 可能已被 `evict()` 摘除哈希;此时放掉引用重新查找。
- 新插入的 inode 用 `inode_state_assign(I_NEW)` 而非 `|=`,确保从干净状态开始。

### 4.2 `fs/inode.c:2048(iput)` 与 `fs/inode.c:1992(iput_final)`

```c
void iput(struct inode *inode)
{
	might_sleep();
	if (unlikely(!inode))
		return;

retry:
	lockdep_assert_not_held(&inode->i_lock);
	VFS_BUG_ON_INODE(inode_state_read_once(inode) & (I_FREEING | I_CLEAR), inode);
	VFS_BUG_ON_INODE(icount_read_once(inode) < 1, inode);

	if (atomic_add_unless(&inode->i_count, -1, 1))
		return;                                   /* 不是最后引用 */

	if (inode->i_nlink && sync_lazytime(inode))
		goto retry;

	spin_lock(&inode->i_lock);
	if (unlikely((inode_state_read(inode) & I_DIRTY_TIME) && inode->i_nlink)) {
		spin_unlock(&inode->i_lock);
		goto retry;
	}

	if (!atomic_dec_and_test(&inode->i_count)) {
		spin_unlock(&inode->i_lock);
		return;
	}
	/* iput_final() drops ->i_lock, we can't assert on it as the inode may
	 * be deallocated by the time the call returns.
	 */
	iput_final(inode);
}
```

- 快路径 `atomic_add_unless(&i_count, -1, 1)`:只有当计数 `> 1` 时才递减,这样"归零"的判定只在慢路径持 `i_lock` 时发生,避免与 `__iget()` 的 0→1 竞争。
- 归零前先处理 lazytime:若 inode 仍有链接且只有时间戳脏,`sync_lazytime()` 把它升级成真正的脏并 `retry`——这样 inode 会留在脏链表上而不是被当作干净 inode 回收。
- `iput_final()` 内部会放掉 `i_lock` 并可能已释放 inode,所以返回后不能再访问 `inode`。

### 4.3 `fs/inode.c:939(inode_lru_isolate)`

```c
	if (icount_read(inode) ||
	    (inode_state_read(inode) &
	     ~(I_REFERENCED | I_METADATA_WRITEBACK)) ||
	    !mapping_shrinkable(&inode->i_data)) {
		list_lru_isolate(lru, &inode->i_lru);
		spin_unlock(&inode->i_lock);
		this_cpu_dec(nr_unused);
		return LRU_REMOVED;
	}

	/* Recently referenced inodes get one more pass */
	if (inode_state_read(inode) & I_REFERENCED) {
		inode_state_clear(inode, I_REFERENCED);
		spin_unlock(&inode->i_lock);
		return LRU_ROTATE;
	}
	/* ...页缓存非空:inode_pin_lru_isolating → invalidate_mapping_pages → LRU_RETRY ... */

	WARN_ON(inode_state_read(inode) & I_NEW);
	inode_state_set(inode, I_FREEING);
	list_lru_isolate_move(lru, &inode->i_lru, freeable);
	spin_unlock(&inode->i_lock);

	this_cpu_dec(nr_unused);
	return LRU_REMOVED;
```

- 第一段是"懒删除":LRU 顺序并不严格(`igrab()` 不把 inode 摘出 LRU),所以在 LRU 上的 inode 可能已被重新引用或变脏,这里顺手清理。注意 `~(I_REFERENCED | I_METADATA_WRITEBACK)` 的掩码——只允许这两个"无害"位存在。
- 第二段实现两次机会(two-pass)策略:第一次碰到置 `I_REFERENCED` 的只清位并轮转,第二次才真正回收。

### 4.4 `fs/fs-writeback.c:2716(__mark_inode_dirty)`

```c
	spin_lock(&inode->i_lock);
	if ((inode_state_read(inode) & flags) != flags) {
		const int was_dirty = inode_state_read(inode) & I_DIRTY;

		inode_attach_wb(inode, NULL);

		inode_state_set(inode, flags);

		/*
		 * Grab inode's wb early because it requires dropping i_lock and we
		 * need to make sure following checks happen atomically with dirty
		 * list handling so that we don't move inodes under flush worker's
		 * hands.
		 */
		if (!was_dirty) {
			wb = locked_inode_to_wb_and_lock_list(inode);
			spin_lock(&inode->i_lock);
		}
		/* ...I_SYNC_QUEUED / unhashed / I_FREEING 检查... */
		if (!was_dirty) {
			struct list_head *dirty_list;
			bool wakeup_bdi = false;

			inode->dirtied_when = jiffies;
			if (dirtytime)
				inode->dirtied_time_when = jiffies;

			if (inode_state_read(inode) & I_DIRTY)
				dirty_list = &wb->b_dirty;
			else
				dirty_list = &wb->b_dirty_time;

			wakeup_bdi = inode_io_list_move_locked(inode, wb,
							       dirty_list);
			if (wakeup_bdi &&
			    (wb->bdi->capabilities & BDI_CAP_WRITEBACK))
				wb_wakeup_delayed(wb);
			/* ... */
```

- 只有"从干净变脏"(`!was_dirty`)才操作 wb 链表,避免破坏 `b_dirty` 的时间顺序;已脏的 inode 只更新标志位。
- 锁顺序 `wb->list_lock → i_lock`,所以 `locked_inode_to_wb_and_lock_list()` 需要先放 `i_lock` 再按顺序拿回。

## 5. 配置与开关

| 选项 / 参数 | 位置 | 影响 |
| ----------- | ---- | ---- |
| `CONFIG_SYSCTL` | `fs/inode.c:165` | 暴露 `fs.inode-nr`(inode 总数/空闲数)与 `fs.inode-state` |
| `ihash_entries=` 启动参数 | `fs/inode.c:2646` | 指定哈希表桶数(默认按内存大小,`alloc_large_system_hash` 位移 14) |
| `hashdist`(NUMA) | `fs/inode.c:2651`/`2674` | 哈希表跨 NUMA 节点分布,推迟到 `vfs_caches_init()` 分配 |
| `CONFIG_FS_POSIX_ACL` | `struct inode` | 存在 `i_acl`/`i_default_acl` |
| `CONFIG_CGROUP_WRITEBACK` | `struct inode` | 存在 `i_wb` 与 foreign inode 检测字段;`inode_attach_wb()` 按 cgroup 选择 wb |
| `CONFIG_IMA` / `CONFIG_FILE_LOCKING` | `struct inode` | 存在 `i_readcount` |
| `CONFIG_FSNOTIFY` | `struct inode` | `i_fsnotify_mask`/`i_fsnotify_marks` |
| `CONFIG_SECURITY` | `struct inode` | `i_security`;`security_inode_alloc()`/`security_inode_free()` |
| `CONFIG_FS_VERITY` | `clear_inode()` | 清理 verity 信息 |
| `CONFIG_DEBUG_LOCK_ALLOC` | `inode_init_always_gfp()`、`lockdep_annotate_inode_mutex_key()` | 目录 inode 的 `i_rwsem` 使用独立 lockdep key |
| `SB_ACTIVE` / `SB_LAZYTIME` | `iput_final()`、`__inode_lru_list_add()`、`generic_update_time()` | 非活动 sb 上归零的 inode 立即驱逐;lazytime 把时间戳脏化降级为 `I_DIRTY_TIME` |
| `vm.dirtytime_expire_seconds` | `fs/fs-writeback.c:2668` | lazytime inode 最长滞留时间,默认 43200 秒 |
| `vm.vfs_cache_pressure` | `fs/dcache.c:78` | 影响 shrinker 扫描 dentry/inode 的比例(见 16 篇) |
| mount `noatime`/`relatime`/`lazytime`/`sync`/`dirsync` | `atime_needs_update()`、`inode_needs_sync()` | 分别影响 atime 更新策略与 `fsync` 行为 |

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| dcache | dentry 通过 `d_inode` 持有 inode 的引用;`d_instantiate()`/`d_splice_alias()` 把 inode 挂到 dentry 上并加入 `i_dentry` 别名链;`dentry_unlink_inode()` 放引用(`d_iput` 或 `iput`)。dcache 是 icache 的"主人"——有 dentry 就有 inode,shrinker 先回收 dentry |
| `struct file` | `f_inode` 指向 inode;`do_dentry_open()` 从 `i_fop` 取操作表,写打开时 `get_write_access()` 增加 `i_writecount`,只读打开 `i_readcount_inc()`(见 17 篇) |
| 页缓存 / 回写 | `i_data`(`address_space`)承载页缓存;`__mark_inode_dirty()` 把 inode 挂到 bdi writeback 队列;`writeback_single_inode()` 调 `a_ops->writepages()` 和 `s_op->write_inode()`(读写路径见 [18-vfs-read-write.md](./18-vfs-read-write.md)) |
| namei | `inode_permission()`(`fs/namei.c:628`)做权限检查;`i_op->lookup()` 在目录 inode 上执行;目录修改由 `i_rwsem` 串行化,`i_dir_seq` 让 RCU 查找与目录修改并发 |
| 属性 | `notify_change()`/`setattr_copy()`/`generic_fillattr()` 读写 inode 字段 |
| fsnotify | `fsnotify_inode_delete()`(销毁)、`fsnotify_inoderemove()`(最后一个别名消失) |
| LSM | `security_inode_alloc()`、`security_inode_free()`、`security_inode_permission()` |
| 配额 | `sb->s_inodes` 遍历 |
| exec | `deny_write_access()` 把 `i_writecount` 变负,防止运行中的可执行文件被改写 |
| 块设备/字符设备 | `init_special_inode()` 设置 `i_rdev` 与默认 `i_fop`;`cd_forget()` 在 evict 时解除 cdev 关联 |

## 7. 参考资料

- `Documentation/filesystems/vfs.rst` —— "Inodes" 一节与 `struct inode_operations` 说明。
- `Documentation/filesystems/locking.rst` —— 各 inode 操作的锁约定。
- `Documentation/filesystems/porting.rst` —— VFS/文件系统接口的变更记录。
- `Documentation/admin-guide/sysctl/vm.rst` 中 `dirtytime_expire_seconds` 条目;`Documentation/filesystems/multigrain-ts.rst`(多粒度时间戳,`IOP_MGTIME`/`I_CTIME_QUERIED`)。
- 相关文档:[31-vfs-superblock.md](./31-vfs-superblock.md)(super_block 生命周期与 `sget_fc()`)、[16-vfs-dentry.md](./16-vfs-dentry.md)(dentry 缓存)、[17-vfs-file.md](./17-vfs-file.md)(打开文件对象)、[18-vfs-read-write.md](./18-vfs-read-write.md)(读写路径与页缓存)、[32-vfs-namei.md](./32-vfs-namei.md)(路径查找与权限检查)、[33-vfs-mount.md](./33-vfs-mount.md)(挂载树与 umount)。
