# 16 VFS dentry:目录项与 dentry 缓存(dcache)

> **对应源码**:`fs/dcache.c`、`include/linux/dcache.h`、`fs/namei.c`、`fs/super.c`、`include/linux/list_lru.h`
> **内核版本**:v7.3.9

## 1. 概述

`struct dentry`(directory entry,目录项)代表**路径中的一个名字分量**:它把"父目录 dentry + 名字"映射到一个 `struct inode`。dentry 不是磁盘上的数据结构,而是内核为加速路径解析而维护的内存缓存——dcache(dentry cache)。

dcache 要解决的核心问题是 `open("/home/alice/a.txt")` 这类路径解析的开销:每经过一个分量都要在父目录里查一次名字。如果每次都调用文件系统的 `->lookup()` 读目录块,代价不可接受。dcache 把解析结果(名字 → dentry → inode)缓存在内存里,后续查找只需一次哈希定位:

```text
路径 "/home/alice/a.txt"
  ┌──────┐  d_parent   ┌───────┐  d_parent   ┌───────┐  d_parent   ┌────┐
  │ a.txt│──────────▶│ alice │──────────▶│ home  │──────────▶│ /  │(IS_ROOT)
  └──┬───┘            └───┬───┘            └───┬───┘            └────┘
     │d_inode             │d_inode             │d_inode
     ▼                    ▼                    ▼
  inode(文件)          inode(目录)         inode(目录)
```

几个贯穿全文的概念:

- **正/负 dentry(positive/negative)**:`d_inode != NULL` 为正;为负表示"这个名字不存在",缓存负结果可以避免对不存在的名字反复查找(`DCACHE_MISS_TYPE`)。
- **in-lookup dentry**:并发查找同一名字时,第一个线程分配的 dentry 带 `DCACHE_PAR_LOOKUP`,挂在独立的 in-lookup 哈希链上,其他线程在它上面等待,避免重复调用 `->lookup()`。
- **哈希与树**:所有**已哈希**的 dentry 用 `(parent 地址, hash(name))` 挂到全局哈希表 `dentry_hashtable`;同时用 `d_parent`/`d_children`/`d_sib` 组成一棵树,供 `d_walk()`、`d_path()` 等自顶向下遍历。
- **dcache 是 icache 的主人**(`fs/dcache.c:9`–`15` 注释):只要 dentry 存在,它引用的 inode 就一定存在;shrinker 先回收 dentry,再回收 inode(见 [15-vfs-inode.md](./15-vfs-inode.md))。

入口:路径解析用 `__d_lookup_rcu()`/`__d_lookup()`;文件系统 `->lookup()` 收到一个由 `d_alloc_parallel()` 分配的 dentry 并用 `d_splice_alias()`/`d_add()` 填充;释放引用用 `dput()`。

## 2. 关键数据结构

### 2.1 `struct qstr`:名字与哈希

`include/linux/dcache.h:49`:

```c
struct qstr {
	union {
		struct { HASH_LEN_DECLARE; };   /* unsigned int hash; unsigned int len; */
		u64 hash_len;                   /* 两者打包,便于一次比较 */
	};
	const unsigned char *name;
};
```

`hash_len` 把 hash 与 len 打包成一个 64 位值,`dentry_cmp()`/`__d_lookup_rcu()` 先比较 `d_name.hash_len` 再比较内容。哈希由 `full_name_hash(parent, name, len)` 计算——**父目录 dentry 的地址参与了哈希**,因此同一个名字在不同目录下落在不同桶中。大小写不敏感文件系统可通过 `d_op->d_hash()`/`d_compare()` 替换默认行为(`DCACHE_OP_HASH`/`DCACHE_OP_COMPARE`)。

### 2.2 `struct dentry`

定义于 `include/linux/dcache.h:93`,布局刻意把"RCU 查找会碰的字段"放在第一条缓存行内:

| 字段 | 含义 | 保护 |
| ---- | ---- | ---- |
| `d_flags` | `DCACHE_*` 标志,见 2.3 | `d_lock`;RCU 读者用 `smp_load_acquire`/`READ_ONCE` 读 |
| `d_seq` | per-dentry seqcount,RCU 查找用它验证读到的 `d_parent`/`d_name`/`d_inode` 一致 | `write_seqcount_begin()` 在 rename/instantiate 时 |
| `d_hash` | 全局哈希链节点(`hlist_bl_node`,桶锁是位自旋锁) | 桶锁 + RCU |
| `d_parent` | 父 dentry;根 dentry 指向自己(`IS_ROOT()`) | `d_lock`;改名时在 `d_seq` 写侧保护下变化 |
| `__d_name` / `d_name` | `struct qstr`;`__d_name` 只在 `fs/dcache.c` 内部改 | `d_lock` + `d_seq` |
| `d_inode` | 指向的 inode,`NULL` 为负 dentry | `d_lock` + `d_seq` |
| `d_shortname` | 内联名字存储(`DNAME_INLINE_LEN` 字节,64 位下 40 字节);更长名字用 `struct external_name`(`fs/dcache.c:333`) | |
| `d_op` | `struct dentry_operations *` | 分配后只设一次(`d_set_d_op()`) |
| `d_sb` | 所属超级块;决定 LRU、`d_op` 默认值 | |
| `d_time` | 供 `d_revalidate` 使用(NFS 记录验证时刻) | 文件系统私有 |
| `d_fsdata` | 文件系统私有数据 | |
| `d_lockref` | `lockref`:自旋锁 `d_lock` 与引用计数 `count` 打包在同一缓存行,支持无锁 `lockref_put_return()` | `include/linux/lockref.h` |
| `d_lru` | 超级块 dentry LRU 节点 | `s_dentry_lru` 的 list_lru 锁 |
| `d_sib` | 在父目录 `d_children` 中的兄弟链节点(v7.x 由 `d_child`/`d_subdirs` 改名而来,见 `Documentation/filesystems/porting.rst`) | 父的 `d_lock` |
| `d_children` | 本 dentry(目录)的子 dentry 链表头 | 本 `d_lock` |
| 联合体 `d_alias` / `d_in_lookup_hash` / `d_rcu` / `waiters` | 正 dentry:挂到 `inode->i_dentry` 别名链;in-lookup:挂到 in-lookup 哈希;已销毁:RCU 头;负 dentry 被隔离时:等待者链表 | 互斥使用 |

> **别名(alias)**:一个 inode 可以有多个 dentry(硬链接、NFS `d_obtain_alias()`、bind mount 不产生别名但产生多个 `struct path`)。目录 inode 原则上只允许一个别名——`d_splice_alias()` 负责维护这一点。

### 2.3 `d_flags` 标志位

`include/linux/dcache.h:189`–`240`:

| 标志 | 含义 |
| ---- | ---- |
| `DCACHE_OP_HASH` / `DCACHE_OP_COMPARE` / `DCACHE_OP_REVALIDATE` / `DCACHE_OP_WEAK_REVALIDATE` / `DCACHE_OP_DELETE` / `DCACHE_OP_PRUNE` / `DCACHE_OP_REAL` | 由 `d_op_flags()`(`fs/dcache.c:2109`)根据 `d_op` 中非空的方法自动置位,让快路径免于判空 |
| `DCACHE_DISCONNECTED` | dentry 尚未连接到 dcache 树(父是自己或同样 disconnected);nfsd 用前必须先连接 |
| `DCACHE_REFERENCED` | 在 LRU 上但最近被用过;回收时再给一轮机会 |
| `DCACHE_DONTCACHE` | 最后一次 `dput()` 时立即销毁(`d_mark_dontcache()`) |
| `DCACHE_CANT_MOUNT` | 此处不允许再挂载(`dont_mount()`) |
| `DCACHE_LOOKUP_WAITERS` | 有线程正等待 `DCACHE_PAR_LOOKUP` 清除 |
| `DCACHE_SHRINK_LIST` | `d_lru` 当前在本地 shrink 链表而非 LRU 上 |
| `DCACHE_NFSFS_RENAMED` | "silly rename":最后一次 `dput()` 时要真正删除 |
| `DCACHE_FSNOTIFY_PARENT_WATCHED` | 父目录被 fsnotify 监听,子项变化需发事件 |
| `DCACHE_DENTRY_KILLED` | 已被 `dentry_kill()` 标记死亡(`lockref_mark_dead()`) |
| `DCACHE_MOUNTED` | 此 dentry 上有挂载点(`d_set_mounted()`) |
| `DCACHE_NEED_AUTOMOUNT` | 需要触发 automount(`IS_AUTOMOUNT(inode)`) |
| `DCACHE_MANAGE_TRANSIT` | autofs 需要控制经过此目录项 |
| `DCACHE_LRU_LIST` | `d_lru` 在用(LRU 或 shrink 链表) |
| `DCACHE_ENTRY_TYPE`(bits 19–21) | `DCACHE_MISS_TYPE`(负)/`WHITEOUT_TYPE`/`DIRECTORY_TYPE`/`AUTODIR_TYPE`/`REGULAR_TYPE`/`SPECIAL_TYPE`/`SYMLINK_TYPE`,由 `d_flags_for_inode()` 根据 inode 类型设置,路径解析可直接从 `d_flags` 判断类型 |
| `DCACHE_NOKEY_NAME` | fscrypt:名字在无密钥状态下编码 |
| `DCACHE_PAR_LOOKUP` | 正在被并行查找,挂在 in-lookup 哈希上 |
| `DCACHE_DENTRY_CURSOR` | readdir 用的游标 dentry(`d_alloc_cursor()`) |
| `DCACHE_NORCU` | 释放时无需 RCU 宽限期(从未对 RCU 可见的伪 dentry) |
| `DCACHE_PERSISTENT` | 不会被 shrinker 回收,仅 umount 时释放(autofs、binfmt_misc、configfs 用 `d_make_persistent()`;`d_make_discardable()` 可解除) |

`DCACHE_MANAGED_DENTRY = DCACHE_MOUNTED | DCACHE_NEED_AUTOMOUNT | DCACHE_MANAGE_TRANSIT`,路径解析的 `traverse_mounts()` 用它判断是否需要额外处理。

### 2.4 `struct dentry_operations`

`include/linux/dcache.h:160`:

| 方法 | 用途 |
| ---- | ---- |
| `d_revalidate(dir, name, dentry, flags)` | 每次命中缓存时询问文件系统"还有效吗"(NFS、网络文件系统)。返回 1 有效、0 无效(VFS 会 `d_invalidate()`)、`-ECHILD` 要求退出 RCU 模式重做。**v7.3.9 签名新增父目录 inode 与 `qstr *`**(见 `Documentation/filesystems/porting.rst`) |
| `d_weak_revalidate(dentry, flags)` | 路径解析末尾对最终 dentry 的弱验证(`complete_walk()`) |
| `d_hash(dir, qstr *)` / `d_compare(dentry, len, name, qstr *)` | 自定义哈希/比较(大小写不敏感文件系统) |
| `d_delete(dentry)` | `dput()` 时询问是否保留缓存(返回非 0 表示不保留) |
| `d_init(dentry)` | 分配后初始化私有数据 |
| `d_release(dentry)` / `d_prune(dentry)` | 销毁/被 shrinker 回收时的清理钩子 |
| `d_iput(dentry, inode)` | 替代默认 `iput()` 放掉 inode 引用 |
| `d_dname()` | 自定义 `/proc` 中显示的名字(伪文件系统,如 `socket:[1234]`) |
| `d_automount(path *)` / `d_manage(path *, rcu_walk)` | autofs:触发挂载、控制通行 |
| `d_real(dentry, type)` | overlayfs 取底层真实 dentry/inode |
| `d_unalias_trylock()` / `d_unalias_unlock()` | `__d_unalias()` 把别名 dentry 搬回树之前让文件系统加私有锁(overlayfs) |

### 2.5 dcache 全局结构

`fs/dcache.c:78`–`147`:

```c
static int sysctl_vfs_cache_pressure __read_mostly = 100;          /* vm.vfs_cache_pressure */
__cacheline_aligned_in_smp DEFINE_SEQLOCK(rename_lock);           /* 全局 rename seqlock */
static struct kmem_cache *__dentry_cache __ro_after_init;         /* "dentry" slab */
static struct hlist_bl_head *dentry_hashtable __ro_after_init;    /* 全局哈希表 */
#define IN_LOOKUP_SHIFT 10
static struct hlist_bl_head in_lookup_hashtable[1 << IN_LOOKUP_SHIFT];  /* in-lookup 哈希(1024 桶) */
static DEFINE_PER_CPU(long, nr_dentry);        /* dentry 总数 */
static DEFINE_PER_CPU(long, nr_dentry_unused); /* LRU 上的数量 */
static DEFINE_PER_CPU(long, nr_dentry_negative); /* LRU 上负 dentry 数 */
static int dentry_negative_policy;              /* fs.dentry-negative */
```

- `d_hash(hashlen)`(`fs/dcache.c:119`):`dentry_hashtable + (hashlen >> d_hash_shift)`,两者都是 runtime constant(`runtime_const_ptr`/`runtime_const_shift_right_32`),x86 下可被直接内联为立即数。
- `in_lookup_hash(parent, hash)`(`fs/dcache.c:128`):把 `parent / L1_CACHE_BYTES` 混入后取 10 位,与主哈希表分离,避免 in-lookup dentry 被普通查找看到。
- `rename_lock`:`d_move()`/`d_exchange()`/`d_splice_alias()` 持写侧;`d_lookup()` 持读侧以避免并发 rename 导致漏查。

## 3. 核心流程

### 3.1 初始化

```text
start_kernel()
  ├─ vfs_caches_init_early()   fs/dcache.c:3550 → dcache_init_early()  fs/dcache.c:3494
  │     ├─ 初始化 in_lookup_hashtable[1024]
  │     └─ alloc_large_system_hash("Dentry cache", hlist_bl_head, dhash_entries, 13, ...)
  │        d_hash_shift = 32 - shift;runtime_const_init(shift/ptr)
  └─ vfs_caches_init()         fs/dcache.c:3561 → dcache_init()        fs/dcache.c:3518
        ├─ KMEM_CACHE_USERCOPY(dentry, SLAB_RECLAIM_ACCOUNT|SLAB_PANIC|SLAB_ACCOUNT, d_shortname.string)
        └─ hashdist 时此时才分配哈希表
```

dentry slab 用 `KMEM_CACHE_USERCOPY` 允许把 `d_shortname.string` 复制到用户空间(`readlink` 等场景);没有构造函数——初始化在 `__d_alloc()` 中完成,因为缓存对象生命周期短,构造函数不划算(源码注释)。启动参数 `dhash_entries=`(`fs/dcache.c:3488`)指定桶数。

### 3.2 锁规则

`fs/dcache.c:40`–`77`:

```text
i_lock          保护 inode->i_dentry 及别名的 d_alias/d_inode
桶锁(hlist_bl)  保护哈希链表
s_roots_lock    保护 sb->s_roots(二级根:disconnected 以外的匿名根)
s_dentry_lru 锁 保护 LRU 链表与计数
d_lock          保护 d_flags、d_name、d_lru、d_count、d_unhashed()、
                d_parent/d_children、子项的 d_sib/d_parent、d_alias、d_inode

顺序:i_lock → d_lock → {s_dentry_lru 锁 | 桶锁 | s_roots 锁}
祖先关系:祖先的 d_lock → ... → 后代的 d_lock
无祖先关系:由 rename_lock 串行化,顺序任意
```

`d_lock` 嵌套子类:`DENTRY_D_LOCK_NORMAL`/`DENTRY_D_LOCK_NESTED`(`include/linux/dcache.h:149`),`__d_move()` 中对 dentry/target 分别用子类 2、3。

### 3.3 查找:三条路径

```mermaid
flowchart LR
    subgraph RCU["RCU-walk(无锁,不取引用)"]
        A1[__d_lookup_rcu] --> A2[raw_seqcount_begin d_seq] --> A3[比较 parent / hash_len / dentry_cmp / unhashed] --> A4[返回 dentry + seq]
    end
    subgraph REF["ref-walk(取引用)"]
        B1[d_lookup] --> B2[rename_lock 读侧] --> B3[__d_lookup] --> B4["rcu 遍历桶;命中后 spin_lock d_lock 复查"] --> B5[d_lockref.count++]
    end
    subgraph SLOW["慢路径(调用文件系统)"]
        C1[__lookup_slow fs/namei.c:1899] --> C2[d_alloc_parallel] --> C3{i_in_lookup?}
        C3 -- 是 --> C4[i_op->lookup] --> C5[d_lookup_done] --> C6[d_splice_alias]
        C3 -- 否 --> C7[d_revalidate]
    end
    A4 -- 校验 d_seq 失败/-ECHILD --> B1
    B4 -- 未命中 --> C1
```

**`__d_lookup_rcu(parent, name, seqp)`**(`fs/dcache.c:2515`):

- `raw_seqcount_begin()` 不等待进行中的写者,直接读 `(parent, hash_len, dentry_cmp)`;若父目录有 `DCACHE_OP_COMPARE`,转 `__d_lookup_rcu_op_compare()`(`fs/dcache.c:2451`),它必须先拿到稳定的 `(name, len)` 再调用 `d_compare()`。
- 返回前把 `d_seq` 快照写入 `*seqp`;调用者(`lookup_fast()`,`fs/namei.c:1849`)随后用 `read_seqcount_retry(&dentry->d_seq, seq)` 与父目录的 `d_seq` 验证整条链路一致。
- **不取引用**。返回的 dentry 只能在 RCU 临界区内使用;要用必须 `dget()` 后退出 RCU 模式(`try_to_unlazy()`)。

**`__d_lookup(parent, name)`**(`fs/dcache.c:2633`):`rcu_read_lock()` 遍历桶,对候选 `spin_lock(&dentry->d_lock)`,在锁内复查 `d_parent`、`d_unhashed()`、`d_same_name()`(`fs/dcache.c:2433`),然后 `d_lockref.count++`。它可能与并发 rename 产生**假阴性**(漏查),所以只允许在失败后会回退到慢路径的地方使用;`d_lookup()`(`fs/dcache.c:2603`)用 `rename_lock` seqlock 重试消除假阴性。

**`d_hash_and_lookup(dir, name)`**(`fs/dcache.c:2696`):先 `full_name_hash(dir, name, len)`,若 `DCACHE_OP_HASH` 再调 `d_op->d_hash()`(可改写 `name->hash`),然后 `d_lookup()`。供文件系统自己(如 NFS `encode_fh` 回查)使用。

**慢路径**:`__lookup_slow()`(`fs/namei.c:1899`)先 `d_alloc_parallel()`,`d_in_lookup()` 为真表示自己负责调用 `i_op->lookup()`,完成后 `d_lookup_done()`;否则说明别人已完成,只需 `d_revalidate()`。

### 3.4 分配:`__d_alloc()` 与变体

`__d_alloc(sb, name)`(`fs/dcache.c:1943`):

1. `kmem_cache_alloc_lru(dentry_cache, &sb->s_dentry_lru, GFP_KERNEL)`——slab 对象与所属 LRU 绑定(memcg 感知);
2. 名字长度 `≤ DNAME_INLINE_LEN - 1` 时直接拷进 `d_shortname.string`,否则 `kmalloc_flex(struct external_name, name, len + 1)`;`smp_store_release(&__d_name.name, dname)` 保证读者看到 name 指针时内容已就绪;
3. `lockref_init(&d_lockref)`(count = 1)、`seqcount_spinlock_init(&d_seq, &d_lock)`、`d_parent = dentry`(根)、`d_sb = sb`、`d_op = sb->__s_d_op`、`d_flags = sb->s_d_flags`(`set_default_d_op()` 预先算好的 `DCACHE_OP_*` 位);
4. `d_op->d_init()` 钩子;`this_cpu_inc(nr_dentry)`。

| 变体 | 用途 |
| ---- | ---- |
| `d_alloc(parent, name)` `fs/dcache.c:2030` | 在 `__d_alloc` 后 `dget_dlock(parent)`,并 `hlist_add_head(&d_sib, &parent->d_children)`(持父 `d_lock`) |
| `d_alloc_anon(sb)` `fs/dcache.c:2048` | `__d_alloc(sb, NULL)`,名字为 `/`(`slash_name`),`IS_ROOT` |
| `d_alloc_pseudo(sb, name)` `fs/dcache.c:2079` | 管道、socket、anon_inode 等伪文件:`DCACHE_NORCU`,默认 `anon_ops.d_dname = simple_dname`。唯一公开入口是 `alloc_file_pseudo()` |
| `d_alloc_cursor(parent)` `fs/dcache.c:2054` | readdir 游标:`DCACHE_DENTRY_CURSOR | DCACHE_NORCU`,`d_parent = dget(parent)` 但不挂到 `d_children` |
| `d_alloc_name(parent, const char *)` `fs/dcache.c:2094` | 用 `hashlen_string()` 构造 `qstr` 后 `d_alloc()` |
| `d_alloc_parallel(parent, name)` `fs/dcache.c:2806` | 见 3.5 |

`d_set_d_op(dentry, op)`(`fs/dcache.c:2131`)只允许调用一次(`WARN_ON_ONCE(dentry->d_op)`),并通过 `d_op_flags()` 把 `op` 中存在的方法翻译成 `DCACHE_OP_*` 位。

### 3.5 并行查找:`d_alloc_parallel()` 与 in-lookup 哈希

```mermaid
sequenceDiagram
    participant T1 as 线程 A
    participant T2 as 线程 B
    participant IL as in_lookup_hashtable
    participant FS as i_op->lookup
    T1->>T1: __d_alloc + DCACHE_PAR_LOOKUP,挂入 parent->d_children
    T1->>T1: RCU __d_lookup_rcu 未命中;检查 i_dir_seq 为偶数
    T1->>IL: 锁桶;复查 i_dir_seq 未变;链上无匹配 → 挂入 new
    T1->>FS: lookup(dir, new, flags)(A 负责磁盘读取)
    T2->>T2: d_alloc_parallel:RCU 未命中
    T2->>IL: 锁桶,发现 A 的 dentry 匹配 → dget_dlock
    T2->>T2: d_wait_lookup():置 DCACHE_LOOKUP_WAITERS,等待 PAR_LOOKUP 清除
    T1->>T1: d_lookup_done → __d_lookup_unhash_wake:摘链、清 PAR_LOOKUP、唤醒 B
    T1->>T1: d_splice_alias(inode, dentry):实例化并重新哈希到主表
    T2->>T2: 复查 hash/parent/unhashed/name 仍匹配 → 返回该 dentry
```

- `i_dir_seq`(`start_dir_add()`/`end_dir_add()`,`fs/dcache.c:2779`/`2790`):目录修改期间为奇数。`d_alloc_parallel()` 在检查 in-lookup 链前后读它,保证链上内容在持桶锁期间稳定。
- `d_lookup_done()`(`include/linux/dcache.h:423`)→ `__d_lookup_unhash_wake()`(`fs/dcache.c:2956`):从 in-lookup 哈希摘除、清 `DCACHE_PAR_LOOKUP`、`dentry->waiters = NULL`、唤醒 `DCACHE_LOOKUP_WAITERS`。文件系统 `->lookup()` 返回前**必须**调用,否则其他线程永远等待。

### 3.6 实例化:把 inode 挂到 dentry 上

| 函数 | 行为 |
| ---- | ---- |
| `__d_instantiate(dentry, inode)` `fs/dcache.c:2184` | `d_flags_for_inode()` 算类型位 → `hlist_add_head(&d_alias, &inode->i_dentry)` → 在 `d_seq` 写侧 `__d_set_inode_and_type()` → `fsnotify_update_flags()` |
| `d_instantiate(entry, inode)` `fs/dcache.c:2218` | `BUG_ON(d_really_is_positive(entry))`;`security_d_instantiate()`;持 `i_lock` + `d_lock` 调上面。**调用者持有的 inode 引用转移给 dentry** |
| `d_instantiate_new(entry, inode)` `fs/dcache.c:2238` | `d_instantiate()` + `unlock_new_inode()`,用于刚读入的新 inode |
| `d_add(entry, inode)` `fs/dcache.c:3007` | 实例化 + `__d_rehash()` 到主哈希表(`__d_add()`,`fs/dcache.c:2967`,会处理 in-lookup 摘链) |
| `d_splice_alias(inode, dentry)` `fs/dcache.c:3364` | 文件系统 `->lookup()` 的**推荐**返回方式,见下 |
| `d_flags_for_inode(inode)` `fs/dcache.c:2149` | 由 `i_mode` 得出 `DIRECTORY/AUTODIR/REGULAR/SPECIAL/SYMLINK` 类型位,`IS_AUTOMOUNT()` 时加 `DCACHE_NEED_AUTOMOUNT`;顺带缓存 `IOP_LOOKUP`/`IOP_NOFOLLOW` 到 `i_opflags` |

`d_splice_alias()` → `d_splice_alias_ops()`(`fs/dcache.c:3284`)的逻辑:

1. `inode == NULL` 或 `IS_ERR` → 直接 `__d_add(dentry, inode, ops)`,返回 `NULL`(负 dentry 进缓存,或错误透传);
2. 非目录 → `__d_add(dentry, inode, ops)`,返回 `NULL`;
3. 目录且 `__d_find_dir_alias(inode)` 找到已有别名 `new`(例如 NFS 先通过 filehandle 拿到了一个 disconnected dentry):
   - `new` 是 `dentry` 的祖先 → `-ELOOP`;
   - `new` 不是根 → `__d_unalias(dentry, new)`(`fs/dcache.c:3251`:`trylock(s_vfs_rename_mutex)`、共享锁别名父目录 `i_rwsem`、`d_unalias_trylock`),再 `__d_move(new, dentry)` 把别名搬到正确位置;
   - `new` 是根(可能是二级根)→ `unlink_secondary_root()` 后 `__d_move()`;
   - `iput(inode)`(别名的 inode 引用已经足够),返回 `new`。

返回值与 `->lookup()` 的约定一致:返回非 `NULL` 时用返回的 dentry,否则用传入的 dentry。

### 3.7 引用计数与 `dput()`

- `dget(dentry)`:`lockref_get(&d_lockref)`,**调用者必须已持有引用**(不能用于 count 为 0 的 dentry);`dget_dlock()` 持 `d_lock` 时直接 `count++`;`dget_parent()`(`fs/dcache.c:1120`)借助 `d_seq` 与 `d_lock` 安全地从子项拿父项引用。
- `dput(dentry)`(`fs/dcache.c:1049`)= `fast_dput()` + `finish_dput()`:

```text
fast_dput(dentry)                                      fs/dcache.c:943
  ├─ rcu_read_lock();ret = lockref_put_return(&d_lockref)
  ├─ ret < 0(锁被占)→ 拿 d_lock,count--;进入 locked 复查
  ├─ ret > 0(不是最后引用)→ 返回 true(保留)
  └─ ret == 0(归零)
       ├─ retain_dentry(dentry, locked=false) 无锁判定值得保留 → true
       └─ 拿 d_lock;若 count 又非 0 或 retain_dentry(locked=true) → true
          否则返回 false:d_lock 持有、count == 0、决定不保留

finish_dput(dentry)                                    fs/dcache.c:1012
  └─ while ((dentry = dentry_kill(dentry)) != NULL):
        若 retain_dentry(dentry, true) → 放锁返回;否则继续向上杀父项
```

`retain_dentry(dentry, locked)`(`fs/dcache.c:878`)决定"是否留在缓存":

- 未哈希(`d_unhashed`)、`DCACHE_DISCONNECTED`、`DCACHE_DONTCACHE` → 不保留;
- `DCACHE_OP_DELETE` → 由 `d_op->d_delete()` 决定(未持锁时先回退到持锁路径);
- 不在 LRU(`!DCACHE_LRU_LIST`)→ `d_lru_add()`;在 LRU 但无 `DCACHE_REFERENCED` → 置位。两者都需要 `d_lock`,无锁版本返回 false 让调用者拿锁重试。

`dentry_kill(dentry)`(`fs/dcache.c:813`)是所有 dentry 销毁的唯一出口,调用者持 `d_lock` 且 count 已为 0:

```text
lock_for_kill(dentry)            # fs/dcache.c:739:count==0;若 d_inode 非空还需 i_lock(顺序 i_lock → d_lock)
lockref_mark_dead(&d_lockref)    # 此后任何 lockref_get 都失败 → DCACHE_DENTRY_KILLED 语义
d_op->d_prune(dentry)
若在 LRU(非 shrink 链)→ d_lru_del
__d_drop(dentry)                 # 摘哈希,write_seqcount_invalidate(d_seq)
d_inode ? dentry_unlink_inode(dentry)  # 清 d_inode/d_alias,放锁,d_iput 或 iput
         : spin_unlock(&d_lock)
nr_dentry--; d_op->d_release(dentry)
cond_resched_tasks_rcu_qs()
若非根:spin_lock(&d_parent->d_lock);spin_lock_nested(&d_lock)
dentry_unlist(dentry)            # 从 d_sib 摘除;处理 s_roots 中的二级根
若在 shrink 链 → can_free = false(由 shrink_dentry_list 释放)
dentry_free(dentry)              # 外部名字引用计数--;DCACHE_NORCU 立即释放,否则 call_rcu
若 --parent->count == 0 → 返回 parent(持其 d_lock,让调用者继续处理);否则放锁返回 NULL
```

"父项引用计数递归向上"是 dput 的精髓:一个只被子项钉住的空目录,在最后一个子项被杀后也会被杀;用循环而非递归实现以避免栈溢出(源码注释)。

### 3.8 LRU 与回收

dentry 的 LRU 是**每个超级块**的 `list_lru`(`sb->s_dentry_lru`),位标志与计数器的维护集中在 `d_lru_add()`/`d_lru_del()`/`d_shrink_add()`/`d_shrink_del()`/`d_lru_isolate()`/`d_lru_shrink_move()`(`fs/dcache.c:515`–`577`),`D_FLAG_VERIFY()` 断言 `DCACHE_LRU_LIST`/`DCACHE_SHRINK_LIST` 组合合法:

| 状态位 | 含义 | `nr_dentry_unused` | `nr_dentry_negative` |
| ------ | ---- | ------------------ | -------------------- |
| 无 | 不在任何链表 | — | — |
| `DCACHE_LRU_LIST` | 在 `s_dentry_lru` 上 | +1 | 负 dentry +1 |
| `DCACHE_LRU_LIST \| DCACHE_SHRINK_LIST` | 在本地 shrink 链表上 | +1 | 不计 |

```text
内存压力 → shrinker "sb-<fs>:<dev>" → super_cache_scan()  fs/super.c:181
  └─ prune_dcache_sb(sb, sc)                               fs/dcache.c:1392
       ├─ list_lru_shrink_walk(&sb->s_dentry_lru, sc, dentry_lru_isolate, &dispose)
       │     dentry_lru_isolate:                           fs/dcache.c:1322
       │       trylock d_lock 失败 → LRU_SKIP
       │       d_lockref.count != 0 → d_lru_isolate,LRU_REMOVED(懒删除)
       │       DCACHE_REFERENCED → 清位,LRU_ROTATE(移到尾部,再给一轮)
       │       否则 d_lru_shrink_move → 本地 dispose 链,LRU_REMOVED
       └─ shrink_dentry_list(&dispose)                    fs/dcache.c:1304
             从尾部取,d_shrink_del;若 DCACHE_DENTRY_KILLED → dentry_free
             否则 shrink_kill → 循环 dentry_kill
```

`vm.vfs_cache_pressure`(`fs/dcache.c:78`,`vfs_pressure_ratio()` 把比例调整为 `pressure/denom`,`denom` 默认 100)影响上层对 dentry/inode 的扫描力度。

**按需收缩**(非 shrinker):

| 函数 | 场景 |
| ---- | ---- |
| `shrink_dcache_parent(parent)` `fs/dcache.c:1796` | rmdir 之后、`d_invalidate()` 中:回收 `parent` 子树里所有 count 为 0 的 dentry。内部 `shrink_dcache_tree()`(`fs/dcache.c:1744`)用 `d_walk()`(`fs/dcache.c:1465`,自顶向下遍历 `d_children`)+ `select_collect()`(`fs/dcache.c:1670`)把它们移到本地链表;对"正在被别人杀"的 dentry 用 `d_add_waiter()`/`completion_list` 等待 |
| `shrink_dcache_for_umount(sb)` `fs/dcache.c:1845` | `generic_shutdown_super()`:对 `sb->s_root` 与 `sb->s_roots` 中每个根 `do_one_tree()`(`fs/dcache.c:1824`),`select_collect_umount()` 顺带清 `DCACHE_PERSISTENT`,`umount_check()` 对仍 busy 的 dentry `WARN` |
| `shrink_dcache_sb(sb)` `fs/dcache.c:1431` | 循环 `list_lru_walk(..., dentry_lru_isolate_shrink, 1024)` 直到 LRU 为空(不看 `DCACHE_REFERENCED`) |
| `d_prune_aliases(inode)` `fs/dcache.c:1281` | 杀掉 inode 所有没有引用的别名(NFS revalidate) |

### 3.9 删除与失效

| 函数 | 行为 |
| ---- | ---- |
| `d_delete(dentry)` `fs/dcache.c:2733` | `unlink()`/`rmdir()` 后调用。持 `i_lock` + `d_lock`;若 `count == 1`(只剩调用者):若 `fs.dentry-negative`(`dentry_negative_policy`)为 1 则 `__d_drop()` 不留负项;否则清 `DCACHE_CANT_MOUNT` 并 `dentry_unlink_inode()` → **变成负 dentry 留在缓存**。若 `count > 1`(他人正在用):只 `__d_drop()`,等最后一个 `dput()` 销毁 |
| `d_drop(dentry)` / `__d_drop(dentry)` `fs/dcache.c:616`/`588` | 从哈希表摘除(`hlist_bl_lock` 桶锁),`d_hash.pprev = NULL`,`write_seqcount_invalidate(&d_seq)`。dentry 仍然可能是正的,直到最后一个 `dput()` |
| `d_invalidate(dentry)` `fs/dcache.c:1896` | 彻底失效:`__d_drop()` → 负 dentry 直接返回 → 等 `d_set_mounted_lock` 序列稳定 → `shrink_dcache_parent()` → 循环 `d_walk(find_submount)` + `detach_mounts()` 拆掉子挂载 → 再收缩。用于 NFS `d_revalidate()` 返回 0、`d_revalidate` 判定过期 |
| `d_rehash(dentry)` `fs/dcache.c:2771` | 重新挂回哈希表(`d_splice_alias`、`__d_move` 内部用 `__d_rehash()`) |
| `d_make_discardable(dentry)` `fs/dcache.c:1060` | 对 `DCACHE_PERSISTENT` 的 dentry(如 tmpfile)清掉持久位并归还它额外持有的引用,然后 `finish_dput()`,于是它重新变得可回收 |

### 3.10 rename:`d_move()` 与 `d_exchange()`

`d_move(dentry, target)`(`fs/dcache.c:3195`):持 `rename_lock` 写侧后 `__d_move(dentry, target, exchange=false)`(`fs/dcache.c:3101`)。调用者必须已持两个目录的 `i_rwsem`(独占)、不同的 sb 时还有 `s_vfs_rename_mutex`(`lock_rename()`),并且 `target` 是一个未哈希的负 dentry(新名字),`dentry` 是要搬动的正 dentry。

```text
__d_move(dentry, target, exchange)
  ├─ 按祖先顺序锁 target->d_parent / old_parent(嵌套子类),再锁 dentry(2)、target(3)
  ├─ target 若 in-lookup:start_dir_add(dir) + __d_lookup_unhash(target)
  ├─ write_seqcount_begin(dentry->d_seq);write_seqcount_begin_nested(target->d_seq)
  ├─ ___d_drop(dentry);___d_drop(target)              # 两者都摘哈希
  ├─ dentry->d_parent = target->d_parent
  │   非 exchange:copy_name(dentry, target)           # 名字存储整体换过来(含外部名字引用)
  │                target->d_hash.pprev = NULL        # target 从此未哈希
  │   exchange:  target->d_parent = old_parent;swap_names(...)
  ├─ 调整父子引用计数(dget 新父、放旧父)
  ├─ 更新 d_sib/d_children;__d_rehash();fsnotify_update_flags();fscrypt_handle_d_move()
  ├─ write_seqcount_end(target);write_seqcount_end(dentry)
  └─ 若 target 曾 in-lookup:end_dir_add(dir) + __d_wake_in_lookup_waiters(target)
```

`dentry->d_inode` 与 `d_alias` 不变——rename 只改"名字→dentry"的映射,inode 不动。`d_exchange()`(`fs/dcache.c:3208`)用 `exchange=true`,两个正 dentry 互换名字。

### 3.11 匿名 dentry 与伪文件

| 函数 | 用途 |
| ---- | ---- |
| `__d_obtain_alias(inode, disconnected)` `fs/dcache.c:2274` | 先 `d_find_any_alias(inode)`,没有则 `d_alloc_anon()` 一个并 `__d_set_inode_and_type()` + 挂 `d_alias`;`disconnected` 为真加 `DCACHE_DISCONNECTED`,否则在 `s_roots_lock` 下加入 `sb->s_roots`。成功时 inode 引用转给 dentry,失败时 `iput()` |
| `d_obtain_alias(inode)` `fs/dcache.c:2345` | `disconnected = true`:NFS `fh_to_dentry`、`open_by_handle_at` 得到的"不知道父目录"的 dentry;nfsd 之后通过查找逐步把它接入树(`d_splice_alias` 的别名搬移) |
| `d_obtain_root(inode)` `fs/dcache.c:2366` | `disconnected = false`:文件系统根 dentry(块设备的 `blockdev_superblock`、`pipefs` 等被多个挂载共享的 sb 上各有一根,因此 `s_roots` 是链表) |
| `d_make_root(inode)` `fs/dcache.c:2259` | `d_alloc_anon()` + `d_instantiate()`,老式根构造 |
| `d_make_persistent(dentry, inode)` `fs/dcache.c:3017` | 实例化并置 `DCACHE_PERSISTENT` + `dget`,供 autofs/configfs/binfmt_misc 等需要让 dentry 活到 umount 的伪文件系统使用 |
| `d_tmpfile(file, inode)` / `d_mark_tmpfile()` `fs/dcache.c:3449`/`3410` | `O_TMPFILE`:把匿名 dentry 命名为 `#<inode 号>` 并实例化,它是一个 `d_unlinked()` 的孤立 dentry,随 file 的 `dput()` 一起销毁 |

### 3.12 挂载点与 automount

- `d_set_mounted(dentry)`(`fs/dcache.c:1616`):在 `rename_lock` 读侧与 `d_set_mounted_lock`(seqlock)写侧下,先确认所有祖先仍已哈希(与 `d_invalidate()` 互斥),再确认本 dentry 未被 unlink、尚未是挂载点,然后置 `DCACHE_MOUNTED`。
- 路径解析每一步(`traverse_mounts()`,`fs/namei.c:1641`)用 `smp_load_acquire(&dentry->d_flags)` 读标志:无 `DCACHE_MANAGED_DENTRY` 直接通过;有 `DCACHE_MOUNTED` 则 `lookup_mnt()` 跳到挂载根;有 `DCACHE_NEED_AUTOMOUNT` 则 `follow_automount()`(RCU 模式下会先 `try_to_unlazy()`)。完整的跨越挂载点流程见 [32-vfs-namei.md](./32-vfs-namei.md) 3.6,挂载点对象与挂载树见 [33-vfs-mount.md](./33-vfs-mount.md)。
- `path_has_submounts(parent)`(`fs/dcache.c:1593`)用 `d_walk(path_check_mount)` 判断子树是否有挂载点,rmdir/umount 路径使用。

## 4. 关键代码走读

### 4.1 `fs/dcache.c:2515(__d_lookup_rcu)`

```c
	hlist_bl_for_each_entry_rcu(dentry, node, b, d_hash) {
		unsigned seq;
		/*
		 * The dentry sequence count protects us from concurrent
		 * renames, and thus protects parent and name fields.
		 * ... raw_seqcount_begin() does *not* wait for the writer ...
		 */
		seq = raw_seqcount_begin(&dentry->d_seq);
		if (dentry->d_parent != parent)
			continue;
		if (dentry->d_name.hash_len != hashlen)
			continue;
		if (unlikely(dentry_cmp(dentry, str, hashlen_len(hashlen)) != 0))
			continue;
		/*
		 * Check for the dentry being unhashed.
		 * ... we *can't* skip it because of a race window ...
		 */
		if (unlikely(d_unhashed(dentry)))
			continue;
		*seqp = seq;
		return dentry;
	}
	return NULL;
```

- 整个循环没有一次写操作、没有原子操作,这是 RCU-walk 的性能来源;代价是调用者必须做 `read_seqcount_retry()` 校验。
- 注释特别强调 `raw_seqcount_begin()` 仍然执行 `smp_rmb()`,所以读到 `d_name.name` 时,内容一定是 NUL 结尾的(`__d_alloc()` 中先写内容再 `smp_store_release` 名字指针)。

### 4.2 `fs/dcache.c:878(retain_dentry)`

```c
static inline bool retain_dentry(struct dentry *dentry, bool locked)
{
	unsigned int d_flags;

	smp_rmb();
	d_flags = READ_ONCE(dentry->d_flags);

	// Unreachable? Nobody would be able to look it up, no point retaining
	if (unlikely(d_unhashed(dentry)))
		return false;

	// Same if it's disconnected
	if (unlikely(d_flags & DCACHE_DISCONNECTED))
		return false;

	// ->d_delete() might tell us not to bother, but that requires
	// ->d_lock; can't decide without it
	if (unlikely(d_flags & DCACHE_OP_DELETE)) {
		if (!locked || dentry->d_op->d_delete(dentry))
			return false;
	}

	// Explicitly told not to bother
	if (unlikely(d_flags & DCACHE_DONTCACHE))
		return false;

	/* ...需要 ->d_lock 的动作:上 LRU 或置 DCACHE_REFERENCED... */
	if (unlikely(!(d_flags & DCACHE_LRU_LIST))) {
		if (!locked)
			return false;
		d_lru_add(dentry);
	} else if (unlikely(!(d_flags & DCACHE_REFERENCED))) {
		if (!locked)
			return false;
		dentry->d_flags |= DCACHE_REFERENCED;
	}
	return true;
}
```

- `locked == false` 时的"false"并不等于"不要",而是"不拿锁无法判断"——`fast_dput()` 随后会拿锁再调一次。
- 未哈希的 dentry 没人能再查到它,保留毫无意义;disconnected 的同理。

### 4.3 `fs/dcache.c:813(dentry_kill)`

```c
static struct dentry *dentry_kill(struct dentry *dentry)
{
	struct dentry *parent = NULL;
	bool can_free = true;

	if (unlikely(!lock_for_kill(dentry)))
		return NULL;

	/*
	 * The dentry is now unrecoverably dead to the world.
	 */
	lockref_mark_dead(&dentry->d_lockref);

	/*
	 * inform the fs via d_prune that this dentry is about to be
	 * unhashed and destroyed.
	 */
	if (dentry->d_flags & DCACHE_OP_PRUNE)
		dentry->d_op->d_prune(dentry);

	if (dentry->d_flags & DCACHE_LRU_LIST) {
		if (!(dentry->d_flags & DCACHE_SHRINK_LIST))
			d_lru_del(dentry);
	}
	/* if it was on the hash then remove it */
	__d_drop(dentry);
	if (dentry->d_inode)
		dentry_unlink_inode(dentry);
	else
		spin_unlock(&dentry->d_lock);
	this_cpu_dec(nr_dentry);
	if (dentry->d_op && dentry->d_op->d_release)
		dentry->d_op->d_release(dentry);

	cond_resched_tasks_rcu_qs();
	/* now that it's negative, ->d_parent is stable */
	if (!IS_ROOT(dentry)) {
		parent = dentry->d_parent;
		spin_lock(&parent->d_lock);
	}
	/* ...dentry_unlist、dentry_free、父项计数处理... */
```

- `lock_for_kill()`(`fs/dcache.c:739`)若 `d_inode` 非空需按 `i_lock → d_lock` 顺序拿两把锁;拿不到 `i_lock` 时会放 `d_lock` 重排,期间用显式 `rcu_read_lock()` 维持 RCU 读侧临界区连续,保证 dentry 不被释放。
- `dentry_unlink_inode()`(`fs/dcache.c:469`)负责放 inode 引用并放掉 `i_lock`/`d_lock`;它返回时两把锁都已释放,所以之后要重新拿父项锁。
- "now that it's negative, `->d_parent` is stable":负 dentry 不参与 rename,父指针不会再变,可安全读取。

## 5. 配置与开关

| 选项 / 参数 | 位置 | 影响 |
| ----------- | ---- | ---- |
| `CONFIG_64BIT` | `include/linux/dcache.h:67`–`82` | `DNAME_INLINE_WORDS = 5`(内联名 40 字节,结构体约 192 字节);32 位为 9/11 个字 |
| `CONFIG_SYSCTL` | `fs/dcache.c:204`/`223` | `fs.dentry-state`(dentry 总数、LRU 数、负 dentry 数)、`fs.dentry-negative`、`vm.vfs_cache_pressure`、`vm.vfs_cache_pressure_denom` |
| `fs.dentry-negative` | `fs/dcache.c:147`,`d_delete()` | 置 1 后 `d_delete()` 不保留负 dentry(直接 `__d_drop()`),减少负项占用,代价是重复查不存在名字要再走文件系统 |
| `dhash_entries=` 启动参数 | `fs/dcache.c:3488` | 主哈希表桶数(默认按内存,`alloc_large_system_hash` 位移 13) |
| `hashdist` | `dcache_init_early()`/`dcache_init()` | 哈希表 NUMA 分布 |
| `CONFIG_DCACHE_...`? | — | dcache 本身无独立 Kconfig;依赖 `CONFIG_FSNOTIFY`(`DCACHE_FSNOTIFY_PARENT_WATCHED`)、`CONFIG_FS_ENCRYPTION`(`DCACHE_NOKEY_NAME`、`fscrypt_handle_d_move()`) |
| mount `nordirplus`/`lookupcache=` 等 | NFS 的 `d_revalidate` | 决定网络文件系统对缓存 dentry 的信任程度 |

## 6. 与其他模块的交互

| 模块 | 关系 |
| ---- | ---- |
| inode | dentry 持有 inode 引用(`d_instantiate()` 接收调用者的引用,`dentry_unlink_inode()` 用 `d_iput`/`iput` 归还);`inode->i_dentry` 是别名链;目录的 `i_dir_seq` 配合并行查找;shrinker 先 dentry 后 inode |
| namei | `lookup_fast()`/`__lookup_slow()` 使用本文的查找与分配;`step_into()`/`traverse_mounts()` 读 `d_flags` 类型位与 `DCACHE_MANAGED_DENTRY`;`complete_walk()` 调 `d_weak_revalidate()` |
| 文件系统 `->lookup()` | 收到 `d_alloc_parallel()` 分配的 dentry;找到 inode 则 `d_splice_alias(inode, dentry)`(或 `d_instantiate_new()` + `d_add()`),没找到则保持负 dentry 并返回 `NULL`,错误返回 `ERR_PTR()`。无论哪种情况,VFS 在 `__lookup_slow()` 中都会调用 `d_lookup_done()` 结束 in-lookup 状态 |
| mount | `d_set_mounted()`/`lookup_mnt()`/`detach_mounts()`;`d_mountpoint()` |
| autofs | `d_automount()`、`d_manage()`、`DCACHE_NEED_AUTOMOUNT`/`MANAGE_TRANSIT` |
| overlayfs | `d_real()`、`d_unalias_trylock()`;upper/work 目录 `I_OVL_INUSE` |
| fscrypt | `d_move()` 后 `fscrypt_handle_d_move()` 更新名字密钥状态;`DCACHE_NOKEY_NAME` |
| fsnotify | `fsnotify_update_flags()` 维护 `DCACHE_FSNOTIFY_PARENT_WATCHED`,让 `dentry_needs_remove_privs()`、open 等快路径知道是否要发事件 |
| NFS/exportfs | `d_obtain_alias()`、`d_splice_alias()`、`d_weak_revalidate()`、`DCACHE_DISCONNECTED` |
| `struct file` | `f_path.dentry` 持引用,`__fput()` 中 `dput()`;伪文件用 `d_alloc_pseudo()`(见 [17-vfs-file.md](./17-vfs-file.md)) |
| `d_path()`/proc | `d_walk()` 与 `d_parent` 链用于生成路径字符串(`fs/d_path.c`) |

## 7. 参考资料

- `Documentation/filesystems/vfs.rst` —— "Dentries and the Dcache"、`dentry_operations` 说明。
- `Documentation/filesystems/path-lookup.txt` —— RCU-walk/ref-walk 与 `d_seq` 的设计。
- `Documentation/filesystems/locking.rst` —— `d_revalidate()` 等回调的锁约定。
- `Documentation/filesystems/porting.rst` —— `d_revalidate()` 新参数、`d_children`/`d_sib` 改名。
- `lib/list_lru.c`、`include/linux/list_lru.h` —— 超级块级 LRU 与 memcg 感知。
- `lib/lockref.c` —— `lockref` 的无锁快路径与 `lockref_mark_dead()`。
- 相关文档:[15-vfs-inode.md](./15-vfs-inode.md)、[17-vfs-file.md](./17-vfs-file.md)、[18-vfs-read-write.md](./18-vfs-read-write.md)、[32-vfs-namei.md](./32-vfs-namei.md)(在 dcache 之上的路径查找)、[31-vfs-superblock.md](./31-vfs-superblock.md)、[33-vfs-mount.md](./33-vfs-mount.md)。
