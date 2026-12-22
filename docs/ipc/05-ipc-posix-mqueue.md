# 05 POSIX 消息队列:mqueuefs 与 mq_open/mq_timedsend/mq_timedreceive/mq_notify

> **对应源码**:`ipc/mqueue.c`、`ipc/mq_sysctl.c`、`include/uapi/linux/mqueue.h`、`include/linux/msg.h`、`include/linux/ipc_namespace.h`、`ipc/msgutil.c`(`load_msg`/`store_msg`/`free_msg`)、`net/netlink/af_netlink.c`(SIGEV_THREAD 通知);`fs/proc/` 下没有 mqueue 相关代码,`/dev/mqueue` 由用户态挂载(§5),本篇不展开
> **内核版本**:v7.3.9

## 1. 概述

POSIX 消息队列(POSIX message queue)是内核托管的**有名**消息队列:进程用 `mq_open(2)` 按名字创建或打开一个队列并得到描述符,用 `mq_timedsend(2)` 发送带 0..32767 **优先级**的消息,用 `mq_timedreceive(2)` 取走优先级最高(同优先级 FIFO)的那条,用 `mq_notify(2)` 登记"队列由空变非空"时的一次性异步通知,用 `mq_getsetattr(2)` 查询/修改属性,用 `mq_unlink(2)` 删除名字。与 SysV 消息队列([02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md))不同,它**不经过 `ipc/util.c` 的 idr/key 通用层**:命名、权限与生命周期全部交给 VFS —— 整个子系统就是 `ipc/mqueue.c` 实现的一个伪文件系统 mqueue(message queue filesystem,消息队列文件系统,下称 mqueuefs),每个队列是一个 regular inode,消息头复用 SysV 的 `struct msg_msg` 与 `load_msg()`/`free_msg()`(`ipc/msgutil.c`),但按优先级组织成"红黑树 + 每个优先级一条 FIFO 链表";阻塞收发用栈上的 `struct ext_wait_queue` + hrtimer 绝对超时,发送者与接收者互相"直接交付"(pipelined send/receive),通知支持 `SIGEV_SIGNAL`(信号)与 `SIGEV_THREAD`(向用户给定的 netlink socket 发一块 cookie)。

六个系统调用的入口都在 `ipc/mqueue.c`:`ipc/mqueue.c:936(SYSCALL_DEFINE4)`(mq_open)、`ipc/mqueue.c:946(SYSCALL_DEFINE1)`(mq_unlink)、`ipc/mqueue.c:1239(SYSCALL_DEFINE5)`(mq_timedsend)、`ipc/mqueue.c:1253(SYSCALL_DEFINE5)`(mq_timedreceive)、`ipc/mqueue.c:1381(SYSCALL_DEFINE2)`(mq_notify)、`ipc/mqueue.c:1433(SYSCALL_DEFINE3)`(mq_getsetattr)。文件系统由 `ipc/mqueue.c:1649(init_mqueue_fs)` 以 `device_initcall` 注册,每个 IPC 命名空间在 `ipc/mqueue.c:1626(mq_init_ns)` 里得到一个内核内部挂载 `ns->mq_mnt`;`mq_open(2)` **永远在这个内部挂载上操作**(`ipc/mqueue.c:920`),用户态 `mount -t mqueue none /dev/mqueue` 看到的只是同一棵 dentry 树的另一个窗口。

本文结构:§2 讲 `struct mqueue_inode_info`、消息树节点、等待者结构、`mq_attr`/`sigevent` 与命名空间级字段;§3 按挂载/初始化、队列生灭、发送、接收、等待与唤醒、异步通知、属性与 poll、compat 的顺序展开,并给出三张图;§4 逐段走读 17 组关键函数;§5 列出 Kconfig、`fs.mqueue.*`、`RLIMIT_MSGQUEUE` 与 `/dev/mqueue`;§6 讲与 SysV 消息层、VFS、调度器/hrtimer、netlink、ucounts、命名空间的交互并给出本系列索引。命名空间的创建/释放归 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md),`msg_msg` 的分段分配归 [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md)。

```text
mq_open(name, oflag, mode, attr)      ipc/mqueue.c:936 → do_mq_open() :917 → mqueue_file_open() :894
      ├─ start_creating_noperm() fs/namei.c:3515(锁根目录 + 查名)→ prepare_open() :867
      │     ├─ 不存在且 O_CREAT → vfs_mkobj() fs/namei.c:4210 → mqueue_create_attr() :573 → mqueue_get_inode() :289
      │     └─ 已存在 → inode_permission() → dentry_open() fs/open.c:1113 → FD_ADD(O_CLOEXEC)
mq_timedsend(mqdes, buf, len, prio, abs_timeout)  :1239 → prepare_timeout() :844 → do_mq_timedsend() :1043
      ├─ 队列满:  wq_sleep(info, SEND) :715(hrtimer 绝对超时;醒来无锁检查 STATE_READY)
      ├─ 有等待的接收者: pipelined_send() :1016(直接交付,不进队列)
      └─ 否则 msg_insert() :190 入树;队列由空变非空时 __do_notify() :784
mq_timedreceive(mqdes, buf, len, prio, abs_timeout) :1253 → do_mq_timedreceive() :1148
      ├─ 队列空:  wq_sleep(info, RECV) :715;醒来后 wait.msg 已由发送者填好
      └─ 否则 msg_get() :247(最高优先级)→ pipelined_receive() :1027 → store_msg() ipc/msgutil.c:159
mq_notify(mqdes, sigevent)            :1381 → do_mq_notify() :1272(SIGEV_NONE / SIGEV_SIGNAL / SIGEV_THREAD+netlink)
mq_getsetattr(mqdes, new, old)        :1433 → do_mq_getsetattr() :1393
mq_unlink(name)                       :946 → start_removing_noperm() fs/namei.c:3540 → vfs_unlink() fs/namei.c:5628 → mqueue_unlink() :623
```

## 2. 关键数据结构

### 2.1 `struct mqueue_inode_info`(`ipc/mqueue.c:133`):一个队列 = 一个 inode

队列的 VFS inode 是 `struct inode vfs_inode`,它被**内嵌**在更大的 `struct mqueue_inode_info` 里,两者从同一个 slab 对象(`mqueue_inode_cache`)分配,`MQUEUE_I()`(`ipc/mqueue.c:166(MQUEUE_I)`)用 `container_of` 从 inode 反算。除 `vfs_inode` 外的字段都由 `info->lock` 保护(两个例外见 §3.5)。

| 字段 | 含义 | 定义位置 |
| --- | --- | --- |
| `lock` | 每队列 spinlock:保护消息树、`attr.mq_curmsgs`、`qsize`、两条等待链与通知状态 | `ipc/mqueue.c:134(lock)` |
| `vfs_inode` | 内嵌的 VFS inode(`S_IFREG`,`i_fop = &mqueue_file_operations`,`i_size = FILENT_SIZE`) | `ipc/mqueue.c:135(vfs_inode)` |
| `wait_q` | 给 `poll`/`select`/`epoll` 用的等待队列头,**与** `e_wait_q` 无关 | `ipc/mqueue.c:136(wait_q)` |
| `msg_tree` | 消息红黑树根,键为优先级,节点类型 `struct posix_msg_tree_node` | `ipc/mqueue.c:138(msg_tree)` |
| `msg_tree_rightmost` | 缓存树的最右节点(最高优先级),`msg_get()` 由此 O(1) 取队首 | `ipc/mqueue.c:139(msg_tree_rightmost)` |
| `node_cache` | 一个空闲的 `posix_msg_tree_node`,让锁内的 `msg_insert()` 通常不必 `GFP_ATOMIC` 分配 | `ipc/mqueue.c:140(node_cache)` |
| `attr` | `struct mq_attr`:`mq_maxmsg`/`mq_msgsize` 创建后不可变,`mq_curmsgs` 随收发变化;`mq_flags` **不存这里**,来自 `file->f_flags` | `ipc/mqueue.c:141(attr)` |
| `notify` | 登记的 `struct sigevent`(`sigev_notify`/`sigev_signo`/`sigev_value`) | `ipc/mqueue.c:143(notify)` |
| `notify_owner` / `notify_self_exec_id` / `notify_user_ns` | 注册进程的 `struct pid`(tgid)、注册时的 `self_exec_id`(execve 后不再投递)、注册时的 user namespace(用于映射 `si_uid`) | `ipc/mqueue.c:144(notify_owner)`、`:145`、`:146` |
| `notify_sock` / `notify_cookie` | `SIGEV_THREAD` 用的 `struct sock` 与 32 字节 cookie 的 `sk_buff` | `ipc/mqueue.c:148(notify_sock)`、`:149` |
| `ucounts` | 创建者的 ucounts,用于 `RLIMIT_MSGQUEUE` 记账;`NULL` 表示创建时未记账 | `ipc/mqueue.c:147(ucounts)` |
| `e_wait_q[2]` | 睡眠的发送者(`SEND` = 0)/接收者(`RECV` = 1)链表头,节点在睡眠任务的内核栈上 | `ipc/mqueue.c:152(e_wait_q)`、`ipc/mqueue.c:54(SEND)`、`ipc/mqueue.c:55(RECV)` |
| `qsize` | 队列中全部消息正文(`m_ts`)字节之和,即 `read(2)` 显示的 QSIZE | `ipc/mqueue.c:154(qsize)` |

```text
mqueuefs 超级块(ns->mq_mnt,kern 挂载)                  s_fs_info = struct ipc_namespace(没有单独的 sb_info 结构)
  s_root: dentry "/" → 根目录 inode(S_IFDIR|S_ISVTX|0777,mqueue_dir_inode_operations / simple_dir_operations)
  └─ dentry "myq"(DCACHE_PERSISTENT,不会被 shrinker 回收)──► inode(S_IFREG,mqueue_file_operations) = MQUEUE_I()->vfs_inode
          ┌──────────────────────────────────────────────────────────────────────────┐
          │ struct mqueue_inode_info                                                     │
          │  lock   msg_tree ──► node(priority=1) ──► node(priority=5) ◄─ rightmost │
          │           msg_list: m1 → m2     msg_list: m3 → m4(struct msg_msg,FIFO)  │
          │  attr{mq_maxmsg=10, mq_msgsize=8192, mq_curmsgs=4}   qsize = Σ m_ts     │
          │  e_wait_q[SEND]: 等空间的发送者  e_wait_q[RECV]: 等消息的接收者          │
          │  notify / notify_owner / notify_user_ns / notify_sock / notify_cookie   │
          │  wait_q(poll/select/epoll 用,状态变化时 wake_up())                    │
          └───────────────────────────────────────────────────────────────────────────┘
```

### 2.2 消息树节点与复用的 `struct msg_msg`

| 结构 | 字段 | 含义 | 定义位置 |
| --- | --- | --- | --- |
| `struct posix_msg_tree_node` | `rb_node` | 挂在 `info->msg_tree` 上的节点,键是 `priority` | `ipc/mqueue.c:61(rb_node)` |
| | `msg_list` | 同一优先级消息的 FIFO 链表:入 `list_add_tail()`,出 `list_first_entry()` | `ipc/mqueue.c:62(msg_list)` |
| | `priority` | 等于 `msg_msg.m_type`,即用户的 `msg_prio`,范围 `0 .. MQ_PRIO_MAX-1` | `ipc/mqueue.c:63(priority)` |
| `struct msg_msg` | `m_list` / `m_type` / `m_ts` / `next` / `security` | 复用 SysV 消息头:`m_type` 在 mqueue 里存**优先级**,`m_ts` 正文长度,`next` 是超过一页时的分段链 | `include/linux/msg.h:9(struct msg_msg)` |

源码里没有 `msg_load_priq` 之类的辅助函数:优先级逻辑全部在 `msg_insert()`/`msg_get()`/`msg_tree_erase()` 三个函数里。树的**键是优先级而不是消息**,所以树的规模由"当前使用的不同优先级个数 P"决定:插入 O(log P)、同一优先级追加 O(1);`msg_tree_rightmost` 让取最高优先级通常 O(1),只有该优先级取空时才需要一次 `rb_prev()` + `rb_erase()`。`node_cache` 让 `msg_insert()` 在锁内几乎不做分配:收发路径在锁外用 `kmalloc_obj(*new_leaf)`(GFP_KERNEL)预算一个节点(`ipc/mqueue.c:1097`、`ipc/mqueue.c:1190`),拿到锁后若 `info->node_cache` 为空就把它填进去,否则 `kfree`。

### 2.3 等待者 `struct ext_wait_queue`(`ipc/mqueue.c:126`)

| 字段 | 含义 | 定义位置 |
| --- | --- | --- |
| `task` | 睡眠的任务 | `ipc/mqueue.c:127(task)` |
| `list` | 挂到 `info->e_wait_q[SEND|RECV].list` 的节点 | `ipc/mqueue.c:128(list)` |
| `msg` | 发送者:等待期间由本任务持有的消息;接收者:醒来后由 `pipelined_send()` 填入的消息 | `ipc/mqueue.c:129(msg)` |
| `state` | `STATE_NONE`(0)/`STATE_READY`(1):唤醒者用 `smp_store_release()` 置 READY,睡眠者用 `READ_ONCE()` 读 | `ipc/mqueue.c:130(state)`、`ipc/mqueue.c:57(STATE_NONE)`、`ipc/mqueue.c:58(STATE_READY)` |

与 SysV 的 `msg_receiver`/`msg_sender` 一样,等待节点在调用者的内核栈上(`do_mq_timedsend()`/`do_mq_timedreceive()` 的局部变量 `wait`),所以任务退出不会留下悬空节点。链表头 `e_wait_q[2]` 只有 `list` 字段被用到(`INIT_LIST_HEAD(&info->e_wait_q[0].list)`,`ipc/mqueue.c:316`)。

### 2.4 uAPI:`struct mq_attr`、`struct sigevent` 与常量

| 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `struct mq_attr` | `mq_flags`(只允许 `O_NONBLOCK`)、`mq_maxmsg`、`mq_msgsize`、`mq_curmsgs`、`__reserved[4]`;compat 用 `struct compat_mq_attr`(`ipc/mqueue.c:1460(compat_mq_attr)`) | `include/uapi/linux/mqueue.h:28(struct mq_attr)` |
| `MQ_PRIO_MAX` = 32768 | 优先级上限(不含):`msg_prio >= MQ_PRIO_MAX` 返回 `-EINVAL` | `include/uapi/linux/mqueue.h:24(MQ_PRIO_MAX)`、`ipc/mqueue.c:1057` |
| `MQ_BYTES_MAX` = 819200 | `RLIMIT_MSGQUEUE` 的默认值(`include/asm-generic/resource.h:25(RLIMIT_MSGQUEUE)`),uapi 注释称其为 "per-uid limit of kernel memory used by mqueue" | `include/uapi/linux/mqueue.h:26(MQ_BYTES_MAX)` |
| `NOTIFY_NONE` / `NOTIFY_WOKENUP` / `NOTIFY_REMOVED`,`NOTIFY_COOKIE_LEN` = 32 | `SIGEV_THREAD` 的 cookie 长度,以及 cookie **最后一个字节**被内核改写的取值 | `include/uapi/linux/mqueue.h:50(NOTIFY_NONE)`、`:51`、`:52`、`include/uapi/linux/mqueue.h:54(NOTIFY_COOKIE_LEN)` |
| `struct sigevent` | `sigev_value`、`sigev_signo`、`sigev_notify`、`_sigev_un`;`SIGEV_THREAD` 时 `sigev_signo` 是 **AF_NETLINK socket 的 fd**,`sigev_value.sival_ptr` 指向 32 字节 cookie | `include/uapi/asm-generic/siginfo.h:336(sigevent)`、`include/uapi/linux/mqueue.h:36` |
| `SIGEV_SIGNAL` / `SIGEV_NONE` / `SIGEV_THREAD` / `SIGEV_THREAD_ID` | mqueue 只接受前三种(`ipc/mqueue.c:1285`),`SIGEV_THREAD_ID` 返回 `-EINVAL` | `include/uapi/asm-generic/siginfo.h:319(SIGEV_SIGNAL)`、`:320`、`:321`、`:322` |

### 2.5 命名空间级字段、全局锁与 slab 缓存

| 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `ns->mq_mnt` | 本命名空间 mqueuefs 的内核内部挂载(`kern_mount` 语义),ns 持一份引用 | `include/linux/ipc_namespace.h:56(mq_mnt)` |
| `ns->mq_queues_count` | 本 ns 的队列数,由全局 `mq_lock` 保护;非 `CAP_SYS_RESOURCE` 时不能超过 `mq_queues_max` | `include/linux/ipc_namespace.h:59(mq_queues_count)`、`ipc/mqueue.c:588` |
| `ns->mq_queues_max` / `mq_msg_max` / `mq_msgsize_max` / `mq_msg_default` / `mq_msgsize_default` | sysctl `fs.mqueue.*` 的五个整数 | `include/linux/ipc_namespace.h:62(mq_queues_max)`–`:66` |
| `ns->mq_set` / `ns->mq_sysctls` | sysctl 表集(`ctl_table_set`)与已注册的表头 | `include/linux/ipc_namespace.h:68(mq_set)`、`:69` |
| `mq_lock` | 全局自旋锁,定义在 `ipc/msgutil.c:22(mq_lock)`(该文件在 `CONFIG_SYSVIPC` 或 `CONFIG_POSIX_MQUEUE` 任一开启时都编译,注释见 `ipc/msgutil.c:24`);保护 `mq_queues_count`、`s_fs_info → ipc_ns` 的取引用与 ucounts 记账的原子性 | `include/linux/ipc_namespace.h:84(mq_lock)` |
| `mqueue_inode_cachep` | `mqueue_inode_cache`:对象大小 `sizeof(struct mqueue_inode_info)`,`SLAB_HWCACHE_ALIGN|SLAB_ACCOUNT`,构造函数 `init_once()` 只调 `inode_init_once()` | `ipc/mqueue.c:164(mqueue_inode_cachep)`、`ipc/mqueue.c:490(init_once)`、`ipc/mqueue.c:1653` |
| `struct mqueue_fs_context` | `fs_context` 私有数据:`ipc_ns` + `newns`(`mq_create_mount()` 置真,表示 ipc ns 刚创建、无需查找已有 sb) | `ipc/mqueue.c:45(mqueue_fs_context)` |
| `DFLT_QUEUESMAX` 256、`MIN_MSGMAX` 1、`DFLT_MSG` 10、`DFLT_MSGMAX` 10、`HARD_MSGMAX` 65536、`MIN_MSGSIZEMAX` 128、`DFLT_MSGSIZE` 8192、`DFLT_MSGSIZEMAX` 8192、`HARD_MSGSIZEMAX` 16 MiB | `mq_init_ns()` 的初值、sysctl 的取值范围与 `CAP_SYS_RESOURCE` 的硬上限;`include/linux/ipc_namespace.h:95` 起的注释解释了各值的 POSIX 依据 | `include/linux/ipc_namespace.h:118(DFLT_QUEUESMAX)`–`:126` |

## 3. 核心流程

### 3.1 初始化与挂载:mqueuefs 的两个入口

```text
init_mqueue_fs()  ipc/mqueue.c:1649(device_initcall)
  ├─ kmem_cache_create("mqueue_inode_cache")                 ipc/mqueue.c:1653
  ├─ setup_mq_sysctls(&init_ipc_ns)                          ipc/mq_sysctl.c:117
  ├─ register_filesystem(&mqueue_fs_type)                    name "mqueue",init_fs_context,kill_sb = kill_anon_super,FS_USERNS_MOUNT
  ├─ spin_lock_init(&mq_lock)
  └─ mq_init_ns(&init_ipc_ns)  ipc/mqueue.c:1626 ── 新 ipc ns 也走这里(ipc/namespace.c:73)
        └─ mq_create_mount(ns)  ipc/mqueue.c:468
              ├─ fs_context_for_mount(&mqueue_fs_type, SB_KERNMOUNT) → mqueue_init_fs_context() :448
              ├─ ctx->newns = true;ctx->ipc_ns = ns;fc->user_ns = ns->user_ns
              └─ fc_mount_longterm(fc)  fs/namespace.c:1291 → vfs_get_tree → mqueue_get_tree :425
                    ├─ newns:  fc->s_fs_info = ipc_ns;get_tree_nodev()   (永远新建 sb)
                    └─ 用户 mount -t mqueue:get_tree_keyed(fc, mqueue_fill_super, ipc_ns)
                          └─ sget_fc(test_keyed_super):s_fs_info 相同则共享 kern 挂载的 sb
                → mqueue_fill_super :403:根目录 inode(S_IFDIR|S_ISVTX|0777),s_op = mqueue_super_ops
```

要点:

1. **每个 IPC 命名空间一个 mqueuefs 超级块**。`sb->s_fs_info` 直接指向 `struct ipc_namespace`(`ipc/mqueue.c:176`、`ipc/mqueue.c:406`),7.3.9 里没有单独的 `mqueue_sb_info` 结构。`sget_fc()`(`fs/super.c:811(sget_fc)`)把 `fc->s_fs_info` 交给新 sb(`fs/super.c:852`),这份 ipc ns 引用由 `mqueue_fs_context_free()`(`ipc/mqueue.c:440(mqueue_fs_context_free)`)的 `put_ipc_ns()` 对应;sb 本身不需要额外的 ns 引用,因为 ns → `mq_mnt` → sb 的持有关系保证了 sb 不会比 ns 活得久,ns 临终时用 `mq_clear_sbinfo()`(`ipc/mqueue.c:1644(mq_clear_sbinfo)`)在 `mq_lock` 下把 `s_fs_info` 置空(细节归 06 篇)。
2. **`mount -t mqueue` 不会创建第二棵树**:`mqueue_get_tree()` 对非 `newns` 走 `get_tree_keyed()`(`fs/super.c:1392(get_tree_keyed)`),`test_keyed_super()`(`fs/super.c:1327(test_keyed_super)`)按 `s_fs_info == ipc_ns` 找到 kern 挂载的 sb 并共享;因此 `/dev/mqueue/foo` 与 `mq_open("/foo", ...)` 是同一个 inode。
3. **内核不会自动挂载 `/dev/mqueue`**:在源码树中(排除 `Documentation/`、`tools/`)检索 `dev/mqueue` 无匹配,`fs/proc/` 下也没有任何 mqueue 代码(`rg -n mqueue fs/proc/` 为空);`/dev/mqueue` 由用户空间(systemd 的 `dev-mqueue.automount` 或 fstab)执行 `mount -t mqueue none /dev/mqueue` 得到。mqueue 自身不解析任何挂载选项:`mqueue_fs_context_ops` 只有 `free` 与 `get_tree`(`ipc/mqueue.c:1614(mqueue_fs_context_ops)`)。
4. `fc_mount_longterm()` 在 `fc_mount()` 之上把 `real_mount(mnt)->mnt_ns` 置为 `MNT_NS_INTERNAL`,所以这个内部挂载不出现在 `/proc/*/mounts`;`kill_sb = kill_anon_super`(`fs/super.c:1312(kill_anon_super)`)。

### 3.2 队列的生灭:名字即 dentry

- **创建**(`mq_open` 带 `O_CREAT`,或对 `/dev/mqueue/foo` 做 `open(O_CREAT)`):`mqueue_file_open()` 先 `start_creating_noperm(mnt->mnt_root, &QSTR(name->name))`(`fs/namei.c:3515(start_creating_noperm)`):`lookup_noperm_common()`(`fs/namei.c:3091(lookup_noperm_common)`)拒绝空名、`.`/`..` 以及**含 `/` 或 `\0` 的名字**(`-EACCES`),然后 `start_dirop()`(`fs/namei.c:2945(start_dirop)`)对根目录 `inode_lock_nested(I_MUTEX_PARENT)` 并查 dcache;`prepare_open()` 发现 dentry 为负且带 `O_CREAT` 时调 `vfs_mkobj(dentry, mode & ~current_umask(), mqueue_create_attr, attr)`(`fs/namei.c:4210(vfs_mkobj)`),它经 `may_create_dentry()`(`fs/namei.c:3737(may_create_dentry)`)对根目录做 `inode_permission(MAY_WRITE|MAY_EXEC)`(根目录是 1777,人人可写)、`security_inode_create()`,再调 `mqueue_create_attr()` 并 `fsnotify_create()`。VFS 路径的 `mqueue_create()`(`ipc/mqueue.c:617(mqueue_create)`)只是 `mqueue_create_attr(dentry, mode, NULL)`。**持久 dentry**:创建成功后 `d_make_persistent(dentry, inode)`(`fs/dcache.c:3017(d_make_persistent)`)实例化 inode、置 `DCACHE_PERSISTENT` 并多持一份 dentry 引用,使队列名不会被 dentry shrinker 回收 —— 队列"存在"等价于"dentry 在哈希表中"。
- **打开已存在的队列**:dentry 为正时 `prepare_open()` 只做 `O_CREAT|O_EXCL → -EEXIST`、非法访问模式 `-EINVAL`、`inode_permission(&nop_mnt_idmap, inode, oflag2acc[oflag & O_ACCMODE])`,然后 `dentry_open()`(`fs/open.c:1113(dentry_open)`)走普通的 `->open` 流程(mqueue 没有自己的 `->open`,`do_dentry_open()` 按 `f_op->read`/`write` 置 `FMODE_CAN_READ`/`FMODE_CAN_WRITE`,`fs/open.c:1003(FMODE_CAN_READ)`),最后 `FD_ADD(O_CLOEXEC, ...)`(`include/linux/file.h:252(FD_ADD)`)一步完成"分配 fd + `fd_install()`"。
- **删除**:`mq_unlink()` → `start_removing_noperm()`(`fs/namei.c:3540(start_removing_noperm)`)锁根目录并查名(dentry 为负时随后的 `vfs_unlink()` 返回 `-ENOENT`)→ `vfs_unlink()`(`fs/namei.c:5628(vfs_unlink)`)→ `mqueue_unlink()`(`ipc/mqueue.c:623(mqueue_unlink)`):`dir->i_size -= DIRENT_SIZE; simple_unlink(dir, dentry)`(`fs/libfs.c:776(simple_unlink)`),后者 `d_make_discardable()`(`fs/dcache.c:1060(d_make_discardable)`)清掉 `DCACHE_PERSISTENT` 并归还那份引用,dentry 随即变得可回收。已打开的 `struct file` 仍持有 inode(`i_count`),**最后一个描述符关闭**时 `iput()` → `evict()` → `mqueue_evict_inode()` 才真正丢弃消息并归还记账 —— 与 POSIX "unlink 后队列在最后一次 close 时消失" 一致。
- **命名空间销毁**:`put_ipc_ns()`(`ipc/namespace.c:202(put_ipc_ns)`)在引用归零时 `mq_clear_sbinfo()`,`free_ipc_ns()` 对 `ns->mq_mnt` 做 `mntput()`(`ipc/namespace.c:156(mntput)`),`kill_anon_super()` → `generic_shutdown_super()` 批量驱逐全部 inode,每个队列走同一个 `mqueue_evict_inode()`;此时 `s_fs_info` 已为 NULL,`get_ns_from_inode()` 返回 NULL,代码据此跳过 `mq_queues_count--`(`ipc/mqueue.c:563`–`:564`)。

### 3.3 发送:`do_mq_timedsend` 的决策树

```text
fd 合法?(f_op == &mqueue_file_operations,FMODE_WRITE)         否 → -EBADF         ipc/mqueue.c:1067–1078
msg_prio < MQ_PRIO_MAX?  否 → -EINVAL;  msg_len ≤ attr.mq_msgsize?  否 → -EMSGSIZE   :1057、:1080
load_msg():锁外分配并 copy_from_user(可睡眠)                   失败 → -ENOMEM/-EFAULT  :1085
node_cache 为空则预算一个 posix_msg_tree_node(GFP_KERNEL,锁外)                         :1096–1097
spin_lock(&info->lock);预算的节点填入 node_cache(已满则 kfree)                            :1099–1108
├─ mq_curmsgs == mq_maxmsg(满)                                                            :1110
│    ├─ O_NONBLOCK → -EAGAIN
│    └─ 否则 wait.msg = msg_ptr;state = STATE_NONE;wq_sleep(SEND):入 e_wait_q[SEND],hrtimer 绝对超时睡眠
│         醒来 state == STATE_READY(接收者已把本消息插入队列)→ 0;信号 → -ERESTARTSYS;超时 → -ETIMEDOUT
├─ 未满 且 e_wait_q[RECV] 非空:wq_get_first_waiter(RECV) → pipelined_send():消息直接交给它,不进队列  :1127–1130
└─ 未满 且 无等待的接收者:msg_insert() 入树;mq_curmsgs 变为 1 时 __do_notify();更新 inode 时间戳  :1132–1138
ret != 0 → free_msg(msg_ptr)(成功时所有权已转移给队列或接收者)                               :1142–1145
```

注意三个细节:(1)`load_msg()` 在拿锁**之前**执行,所以锁内没有用户态拷贝;(2)队列满时睡眠的发送者,其消息可能被后来的接收者通过 `pipelined_receive()` 直接入队,这时发送者本身不需要再做任何事,醒来即返回 0;(3)`__do_notify()` 只在"消息进入队列且 `mq_curmsgs == 1`"时触发,pipelined 交付的消息不经过队列、也不触发通知(此时有同步等待的接收者,POSIX 规定不需要通知)。

### 3.4 接收:`do_mq_timedreceive`

```text
fd 合法?(FMODE_READ)                                        否 → -EBADF                       ipc/mqueue.c:1177
msg_len ≥ attr.mq_msgsize(缓冲区必须能装下最大消息)         否 → -EMSGSIZE                   :1181
预算树节点;spin_lock(&info->lock)                                                           :1189–1200
├─ mq_curmsgs == 0(空)                                                                     :1202
│    ├─ O_NONBLOCK → -EAGAIN
│    └─ 否则 state = STATE_NONE;wq_sleep(RECV):醒来后 msg_ptr = wait.msg(由 pipelined_send 填好)
└─ 非空:msg_get()(最高优先级、同优先级 FIFO)→ pipelined_receive():
         有等待的发送者就把它的消息 msg_insert() 入队并唤醒它;没有则 wake_up_interruptible(&wait_q);锁外拷回  :1216–1236
```

`msg_len` 的检查与发送方向相反:接收缓冲区必须**不小于**队列的 `mq_msgsize`,而不是不小于实际消息 —— 这是 POSIX 的规定,内核在拿锁前读 `info->attr.mq_msgsize`(`ipc/mqueue.c:1181`,该字段创建后不变,无锁读取是安全的)。

### 3.5 等待、唤醒与 MQ_BARRIER

**等待链的顺序**(`wq_add()`,`ipc/mqueue.c:696(wq_add)`):从头遍历 `e_wait_q[sr].list`,在第一个满足 `walk->task->prio <= current->prio` 的节点**之前**插入;于是链表从头到尾按 `prio` 值**降序**(优先级升序)排列,同优先级的新来者排在先到者前面;`wq_get_first_waiter()`(`ipc/mqueue.c:764(wq_get_first_waiter)`)取 `list.prev`,即**尾部 = `prio` 值最小 = 调度优先级最高、且同优先级中最早到达**的任务。数值越小优先级越高,与 `task_struct.prio` 的约定一致。

**睡眠**(`wq_sleep()`,`ipc/mqueue.c:715(wq_sleep)`):入链后在循环里 `__set_current_state(TASK_INTERRUPTIBLE)` → **释放** `info->lock` → `schedule_hrtimeout_range_clock(timeout, 0, HRTIMER_MODE_ABS, CLOCK_REALTIME)`(`kernel/time/sleep_timeout.c:189(schedule_hrtimeout_range_clock)`;`timeout == NULL` 时退化为 `schedule()`,否则是 CLOCK_REALTIME 绝对超时,到期返回 0)→ 醒来先**不拿锁**读 `state`,已是 `STATE_READY` 就直接返回 0;否则重新拿锁再查一次,再依次判断信号(`-ERESTARTSYS`,由系统调用出口决定重启或 `-EINTR`)与超时(`-ETIMEDOUT`);两者都不是则继续睡。

**唤醒**(发送者与接收者对称):

- `pipelined_send()`(`ipc/mqueue.c:1016(pipelined_send)`):发送者把 `receiver->msg = message`,然后 `__pipelined_op()`(`ipc/mqueue.c:999(__pipelined_op)`)把接收者摘链、`get_task_struct()`、`smp_store_release(&this->state, STATE_READY)`、`wake_q_add_safe()`(`kernel/sched/core.c:1169(wake_q_add_safe)`)把它放进 `wake_q`;发送者在 `spin_unlock(&info->lock)` **之后**才 `wake_up_q()`(`kernel/sched/core.c:1175(wake_up_q)`)。
- `pipelined_receive()`(`ipc/mqueue.c:1027(pipelined_receive)`):接收者取走一条消息后队列有了空位,取 `e_wait_q[SEND]` 尾部的发送者,把它的 `sender->msg` 用 `msg_insert()` 入队,再 `__pipelined_op()` 唤醒它(它的 `do_mq_timedsend()` 醒来直接返回 0)。

```mermaid
sequenceDiagram
    participant R as 接收者 mq_timedreceive
    participant Q as info.lock 与 e_wait_q
    participant S as 发送者 mq_timedsend
    R->>Q: spin_lock,mq_curmsgs == 0
    R->>Q: wq_add(RECV),state = STATE_NONE
    R->>Q: spin_unlock,schedule_hrtimeout_range_clock(绝对超时)
    Note over R: TASK_INTERRUPTIBLE 睡眠
    S->>Q: spin_lock,队列未满,wq_get_first_waiter(RECV) == R
    S->>Q: pipelined_send,R.msg = msg,list_del,get_task_struct
    S->>Q: smp_store_release(R.state, STATE_READY),wake_q_add_safe(R)
    S->>Q: spin_unlock,wake_up_q() → wake_up_process(R)
    R->>R: 醒来,READ_ONCE(state) == STATE_READY,smp_acquire__after_ctrl_dep(),不再拿锁,返回 0
    R->>R: store_msg(R.msg) → free_msg
```

**MQ_BARRIER**(`ipc/mqueue.c:78(MQ_BARRIER)` 注释)解释了为什么要这样写:`ext_wait_queue` 在睡眠者的栈上,唤醒者与醒来者在 `state` 上用 `smp_store_release()`/`READ_ONCE()` + `smp_acquire__after_ctrl_dep()` 配对,解决三个竞态:(1)若先用普通 `wake_q_add()`,任务可能在 `get_task_struct()` 之前就已经超时返回并退出(注释给出 `sys_exit()` 后 `get_task_struct()` 的 UAF 时序),所以 `__pipelined_op()` 先 `get_task_struct()` 再置 READY,并改用 `wake_q_add_safe()`;(2)没有 release/acquire 屏障时,醒来者可能读到尚未写入的 `wait.msg`(`receiver->msg = message` 被重排到 `state = STATE_READY` 之后);(3)`__set_current_state(TASK_INTERRUPTIBLE)` 与唤醒路径之间不需要额外屏障,因为 `spin_unlock(&info->lock)`/`spin_lock(&info->lock)` 已经提供了 release/acquire 配对。真正的 `wake_up_process()` 一律在锁外(`wake_up_q()`),见 [49-wait-queue.md](../sync/49-wait-queue.md) §2.5。

### 3.6 异步通知:三种方式与一次性语义

```text
mq_notify(mqdes, &sigevent)  → do_mq_notify()  ipc/mqueue.c:1272
   ├─ SIGEV_NONE     仅登记 notify_owner(占位,队列变化时不发任何东西)
   ├─ SIGEV_SIGNAL   记 sigev_signo / sigev_value / self_exec_id / 当前 user_ns
   └─ SIGEV_THREAD   alloc_skb(32) ← copy_from_user(sival_ptr);netlink_getsockbyfd(sigev_signo);
                     netlink_attachskb() 预留 socket 接收缓冲;队列接管 sock 与 skb   ipc/mqueue.c:1293–1325
   ▼  info->lock 下:notification == NULL 且调用者是 owner → remove_notification();owner 已存在 → -EBUSY;
      否则填 notify* 字段,notify_owner = get_pid(task_tgid(current))              ipc/mqueue.c:1341–1373
   ▼
触发点:发送者把消息放入空队列且没有同步等待的接收者 → __do_notify()  ipc/mqueue.c:784
   ├─ SIGEV_NONE 什么都不发
   ├─ SIGEV_SIGNAL: do_send_sig_info(si_code = SI_MESGQ,si_pid/si_uid 映射到 owner 的命名空间,
   │                 且 owner 的 self_exec_id 未变)                                ipc/mqueue.c:796–828
   └─ SIGEV_THREAD: cookie[31] = NOTIFY_WOKENUP;netlink_sendskb(notify_sock, cookie)  ipc/mqueue.c:830–833
   ▼
一次性:put_pid(notify_owner);notify_owner = NULL;wake_up(&info->wait_q)(poll)     ipc/mqueue.c:835–841
提前移除:mq_notify(NULL) / 注册者 close() 任意一个描述符(.flush) / inode 驱逐 → remove_notification()
         SIGEV_THREAD 时先发 cookie[31] = NOTIFY_REMOVED                               ipc/mqueue.c:854–865
```

要点:(1)注册者是**进程**(`task_tgid(current)`),不是线程;(2)同一时刻只能有一个注册者,否则 `-EBUSY`;非注册者调 `mq_notify(NULL)` 被静默忽略(POSIX 未定义,见 `ipc/mqueue.c:1269` 注释);(3)信号用 `do_send_sig_info()`(`kernel/signal.c:1298(do_send_sig_info)`)而不是 `kill_pid_info()`,以绕过 `check_kill_permission()`,代价是要自己核对 `self_exec_id`,防止发给 execve 之后不认识这个信号的程序;(4)`SIGEV_THREAD` 在 Linux 里**不是**创建线程,而是把用户准备好的 32 字节 cookie 投递到一个 AF_NETLINK socket(`include/uapi/linux/mqueue.h:36` 注释),glibc 的 `mq_notify()` 用一个内部线程 `recv()` 这个 cookie 再调用用户回调(推测,libc 行为不在树内);内核只改 cookie 的最后一个字节。

### 3.7 属性、poll 与 read

- `mq_getsetattr`:`do_mq_getsetattr()`(`ipc/mqueue.c:1393(do_mq_getsetattr)`)只允许 `mq_flags` 含 `O_NONBLOCK`(`ipc/mqueue.c:1398`);`old` 得到 `info->attr` 的拷贝并把 `mq_flags` 换成 `f_flags & O_NONBLOCK`(`ipc/mqueue.c:1413`–`:1416`);`new` 的 `O_NONBLOCK` 在 `file->f_lock` 下写进 `f_flags`(`ipc/mqueue.c:1418`–`:1424`)。`mq_maxmsg`/`mq_msgsize` 创建后不可改。
- `poll`/`select`/`epoll`:`mqueue_poll_file()`(`ipc/mqueue.c:677(mqueue_poll_file)`)在 `info->wait_q` 上 `poll_wait()`,然后持 `info->lock` 报告:`mq_curmsgs != 0 → EPOLLIN|EPOLLRDNORM`,`mq_curmsgs < mq_maxmsg → EPOLLOUT|EPOLLWRNORM`。唤醒点有两个:`__do_notify()` 末尾无条件 `wake_up(&info->wait_q)`(`ipc/mqueue.c:841`),以及 `pipelined_receive()` 在**没有**等待的发送者时 `wake_up_interruptible()`(`ipc/mqueue.c:1034`);有发送者被 pipelined 时 `mq_curmsgs` 先减后加、不变,队列的空/满状态没有变化,所以不需要唤醒。
- `read(2)`:`mqueue_read_file()`(`ipc/mqueue.c:636(mqueue_read_file)`)在 `info->lock` 下格式化一行 `QSIZE:%-10lu NOTIFY:%-5d SIGNO:%-5d NOTIFY_PID:%-6d`,`cat /dev/mqueue/myq` 得到的就是它(`NOTIFY_PID` 经 `pid_vnr()` 按读取者的 pid 命名空间显示)。`mqueue_file_operations` 没有 `.write`/`.write_iter`(`ipc/mqueue.c:1600(mqueue_file_operations)`),`do_dentry_open()` 因此不置 `FMODE_CAN_WRITE`,`write(2)` 返回 `-EINVAL`(`fs/read_write.c:669(vfs_write)`);消息只能经 `mq_timedsend`/`mq_timedreceive` 交换。
- `.flush`:`mqueue_flush_file()`(`ipc/mqueue.c:665(mqueue_flush_file)`)在每次 `close(fd)` 时经 `filp_flush()` 被调用(`filp_close()`(`fs/open.c:1530(filp_close)`)与 `close_fd()` 路径都走它,不是最后一次引用时),若 `task_tgid(current) == info->notify_owner` 就 `remove_notification()`。

### 3.8 compat 与 `_time32` 变体

`CONFIG_COMPAT` 段(`ipc/mqueue.c:1458(CONFIG_COMPAT)`–`:1550`)提供 `COMPAT_SYSCALL_DEFINE4(mq_open)`(`ipc/mqueue.c:1499(COMPAT_SYSCALL_DEFINE4)`,只在 `oflag & O_CREAT` 时转换 `compat_mq_attr`)、`COMPAT_SYSCALL_DEFINE2(mq_notify)`(`ipc/mqueue.c:1512(COMPAT_SYSCALL_DEFINE2)`,`get_compat_sigevent()` 后把 `SIGEV_THREAD` 的 `sival_int` 转成 `compat_ptr()`)、`COMPAT_SYSCALL_DEFINE3(mq_getsetattr)`(`ipc/mqueue.c:1526(COMPAT_SYSCALL_DEFINE3)`)。`mq_timedsend`/`mq_timedreceive` 没有 compat 变体 —— 参数 `struct __kernel_timespec` 在 32/64 位布局一致;只有 `CONFIG_COMPAT_32BIT_TIME` 下的 `old_timespec32` 版本 `mq_timedsend_time32`/`mq_timedreceive_time32`(`ipc/mqueue.c:1563`、`:1578`),它们经 `compat_prepare_timeout()`(`ipc/mqueue.c:1553(compat_prepare_timeout)`)转换后复用同一个 `do_mq_*()`。`mq_unlink` 只有一个字符串参数,无需转换。

### 3.9 与旧版本的差异

以下每条先给 7.3.9 的核实结果,旧版行为按常见 5.15/6.x 资料描述并标注推测:

1. **路径解析 API**:`mqueue_file_open()` 用 `start_creating_noperm()`/`end_creating()`(`include/linux/namei.h:118(end_creating)`)、`vfs_mkobj()`,`mq_unlink()` 用 `start_removing_noperm()`/`end_removing()`(`include/linux/namei.h:156(end_removing)`);旧版(推测)用 `kern_path_create()`/`done_path_create()` 配 `vfs_create()`/`vfs_unlink()`,并用 `getname()`/`putname()` 而不是 `CLASS(filename, name)`(`include/linux/fs.h:2589(filename)`)。
2. **fd 安装**:`FD_ADD(O_CLOEXEC, ...)` 一步完成分配 fd 与 `fd_install()`;旧版(推测)`get_unused_fd_flags(O_CLOEXEC)` + `fd_install()` 两步。
3. **持久 dentry**:`d_make_persistent()` + `DCACHE_PERSISTENT`,`simple_unlink()` 经 `d_make_discardable()` 归还;`sb->s_d_flags = DCACHE_DONTCACHE`(`ipc/mqueue.c:413`)。旧版(推测)创建时 `d_instantiate()` + `dget()`,没有 `s_d_flags`。
4. **内核内部挂载**:`mq_create_mount()` 用 `fc_mount_longterm()` 并置 `MNT_NS_INTERNAL`;旧版(推测)为 `kern_mount_data()` 或 `fc_mount()`。
5. **inode 分配/释放**:`mqueue_alloc_inode()` 用 `alloc_inode_sb(sb, mqueue_inode_cachep, GFP_KERNEL)`(`ipc/mqueue.c:497(mqueue_alloc_inode)`),释放走 `super_operations.free_inode`(`ipc/mqueue.c:507(mqueue_free_inode)`);旧版(推测)`kmem_cache_alloc()` + `call_rcu()` 回调释放。
6. **驱逐时清理通知**:`mqueue_evict_inode()` 调 `remove_notification()`(`ipc/mqueue.c:537`),注释指出 `CLONE_FILES` 共享文件表可能让注册者退出而不经过 `->flush`;旧版(推测)只在 `do_mq_notify(NULL)` 与 `mqueue_flush_file()` 里移除通知。
7. **`wake_q_add_safe()` 与 MQ_BARRIER 注释**:5.15 资料(推测)中 `__pipelined_op()` 已有 `smp_store_release()`,`wq_sleep()` 已有 `smp_acquire__after_ctrl_dep()`,但 `get_task_struct()` 前移 + `wake_q_add_safe()` 以及注释里列出的三个竞态是之后加的。
8. **fd 与时间戳**:`CLASS(fd, f)`/`fd_file(f)` 作用域守卫(自动 `fdput()`)与 `audit_file()`;时间戳改用 `simple_inode_init_ts()`/`inode_set_atime_to_ts(inode, inode_set_ctime_current(inode))`;旧版(推测)`fget()`/`fdput()` 并直接写 `i_mtime`/`i_ctime`。

## 4. 关键代码走读

### 4.1 `ipc/mqueue.c:190(msg_insert)` —— 按优先级下行,FIFO 追加

```c
	p = &info->msg_tree.rb_node;
	while (*p) {                       /* 按优先级下行:小者向左,大者向右 */
		parent = *p;
		leaf = rb_entry(parent, struct posix_msg_tree_node, rb_node);
		if (likely(leaf->priority == msg->m_type))
			goto insert_msg;          /* 已有该优先级的节点:FIFO 追加即可 */
		else if (msg->m_type < leaf->priority) {
			p = &(*p)->rb_left;
			rightmost = false;
		} else
			p = &(*p)->rb_right;
	}
	/* 无该优先级的节点:取 info->node_cache,否则 kmalloc_obj(*leaf, GFP_ATOMIC) */
	leaf->priority = msg->m_type;
	if (rightmost)
		info->msg_tree_rightmost = &leaf->rb_node;   /* 维护"最右"缓存 */
	rb_link_node(&leaf->rb_node, parent, p);
	rb_insert_color(&leaf->rb_node, &info->msg_tree);
insert_msg:
	info->attr.mq_curmsgs++;
	info->qsize += msg->m_ts;
	list_add_tail(&msg->m_list, &leaf->msg_list);   /* 同优先级 FIFO */
	return 0;
```

- 键比较只用 `m_type`(优先级),相同即停止下行;`rightmost` 初值为真,只有向左走过才清零,所以新节点若是当前最大优先级,就把 `msg_tree_rightmost` 指向它。
- 新节点优先从 `info->node_cache` 取(收发路径在锁外用 GFP_KERNEL 预算,§4.11),否则 `kmalloc_obj(*leaf, GFP_ATOMIC)` 并可能返回 `-ENOMEM` —— 这就是 `do_mq_timedsend()` 里 `msg_insert()` 失败后 `goto out_unlock` 的来源。
- 计数与字节之和在锁内更新;`list_add_tail()` 保证同优先级消息按到达顺序排队,`msg_get()` 用 `list_first_entry()` 从头取。

### 4.2 `ipc/mqueue.c:247(msg_get)` —— O(1) 取最高优先级,取空后缓存节点

```c
static inline struct msg_msg *msg_get(struct mqueue_inode_info *info)
{
	struct rb_node *parent = NULL;
	struct posix_msg_tree_node *leaf;
	struct msg_msg *msg;

try_again:
	/* 插入时低优先级向左、高优先级向右;接收要最高优先级,所以直接取最右节点 */
	parent = info->msg_tree_rightmost;
	if (!parent) {
		/* ... mq_curmsgs 非零却无节点:pr_warn_once 并把 mq_curmsgs 清零 */
		return NULL;
	}
	leaf = rb_entry(parent, struct posix_msg_tree_node, rb_node);
	if (unlikely(list_empty(&leaf->msg_list))) {
		/* ... 空叶子意味着不一致("lazy leaf delete"未实现):erase 后重试 */
		msg_tree_erase(leaf, info);
		goto try_again;
	} else {
		msg = list_first_entry(&leaf->msg_list, struct msg_msg, m_list);
		list_del(&msg->m_list);
		if (list_empty(&leaf->msg_list)) {
			msg_tree_erase(leaf, info);   /* 该优先级已取空 */
		}
	}
	info->attr.mq_curmsgs--;
	info->qsize -= msg->m_ts;
	return msg;
}
```

`msg_tree_erase()`(`ipc/mqueue.c:232(msg_tree_erase)`)只有 14 行:若被删节点就是 `msg_tree_rightmost`,先把缓存改成 `rb_prev(node)`(可能为 NULL),再 `rb_erase()`;叶子节点要么进 `info->node_cache`(已有一个缓存时 `kfree`)。于是"每次只发一种优先级"的常见用法下,树里始终只有一个节点反复复用,不会抖动;`do_mq_timedsend()` 里的 `new_leaf` 预算则保证锁内几乎不会走到 `GFP_ATOMIC` 分配。

### 4.3 `ipc/mqueue.c:289(mqueue_get_inode)` —— 队列 inode 的初始化与 `RLIMIT_MSGQUEUE` 记账

`S_ISREG` 分支(`ipc/mqueue.c:306`–`:332`)把 `i_fop` 设为 `mqueue_file_operations`、`i_size = FILENT_SIZE`,`MQUEUE_I(inode)` 取出 `info` 后初始化 `lock`/`wait_q`/两条等待链/`msg_tree`/`node_cache`,默认属性取 `min(上限, 默认值)`(`ipc/mqueue.c:326`–`:329`,所以把 `msg_default` 调得比 `msg_max` 大也只会得到 `msg_max`),用户给了 `attr` 就以其为准。随后做三层检查:都 `> 0`(`-EINVAL`)、非 `CAP_SYS_RESOURCE` 时不超过命名空间的 `mq_msg_max`/`mq_msgsize_max`,有特权时不超过 `HARD_MSGMAX`/`HARD_MSGSIZEMAX`(`ipc/mqueue.c:351`–`:359`)、`mq_msgsize * mq_maxmsg` 不溢出(`-EOVERFLOW`,`ipc/mqueue.c:360`–`:363`)。最后按**最大可能占用**记账:

```c
		mq_treesize = info->attr.mq_maxmsg * sizeof(struct msg_msg) +
			min_t(unsigned int, info->attr.mq_maxmsg, MQ_PRIO_MAX) *
			sizeof(struct posix_msg_tree_node);
		mq_bytes = info->attr.mq_maxmsg * info->attr.mq_msgsize;
		if (mq_bytes + mq_treesize < mq_bytes)
			goto out_inode;
		mq_bytes += mq_treesize;
		info->ucounts = get_ucounts(current_ucounts());
		if (info->ucounts) {
			long msgqueue;

			spin_lock(&mq_lock);
			msgqueue = inc_rlimit_ucounts(info->ucounts, UCOUNT_RLIMIT_MSGQUEUE, mq_bytes);
			if (msgqueue == LONG_MAX || msgqueue > rlimit(RLIMIT_MSGQUEUE)) {
				dec_rlimit_ucounts(info->ucounts, UCOUNT_RLIMIT_MSGQUEUE, mq_bytes);
				spin_unlock(&mq_lock);
				/* put_ucounts();info->ucounts = NULL; */
				ret = -EMFILE;
				goto out_inode;
			}
			spin_unlock(&mq_lock);
		}
```

`mq_bytes` = 每条消息一个 `msg_msg` 头 + 最多 `min(mq_maxmsg, 32768)` 个树节点 + `mq_maxmsg * mq_msgsize` 正文(注释 `ipc/mqueue.c:334`–`:346` 解释了从"静态指针数组"改成 rbtree 后为何仍按最坏情况算)。`inc_rlimit_ucounts()`(`kernel/ucount.c:253(inc_rlimit_ucounts)`)沿着 user namespace 层级逐级累加并与各级上限比较,所以记账是**按创建者的用户**(跨命名空间聚合)而不是按队列所在 ipc ns;超过 `RLIMIT_MSGQUEUE` 返回 `-EMFILE` 并回滚。这段在 `mq_lock` 下执行,使检查与累加对其他创建者原子。`S_ISDIR` 分支(根目录)只设 `inc_nlink`、`i_size = 2 * DIRENT_SIZE`、`i_op = &mqueue_dir_inode_operations`、`i_fop = &simple_dir_operations`(`ipc/mqueue.c:389`–`:394`),不会初始化队列字段。

### 4.4 `ipc/mqueue.c:403(mqueue_fill_super)` —— 根目录与超级块属性

```c
static int mqueue_fill_super(struct super_block *sb, struct fs_context *fc)
{
	struct inode *inode;
	struct ipc_namespace *ns = sb->s_fs_info;

	sb->s_iflags |= SB_I_NOEXEC | SB_I_NODEV;
	sb->s_blocksize = PAGE_SIZE;
	sb->s_blocksize_bits = PAGE_SHIFT;
	sb->s_magic = MQUEUE_MAGIC;
	sb->s_op = &mqueue_super_ops;
	sb->s_d_flags = DCACHE_DONTCACHE;

	inode = mqueue_get_inode(sb, ns, S_IFDIR | S_ISVTX | S_IRWXUGO, NULL);
	if (IS_ERR(inode))
		return PTR_ERR(inode);

	sb->s_root = d_make_root(inode);
	if (!sb->s_root)
		return -ENOMEM;
	return 0;
}
```

`ns = sb->s_fs_info` 成立是因为 `sget_fc()` 已把 `fc->s_fs_info` 复制进 sb(`fs/super.c:852`);根目录模式是 `S_IFDIR | S_ISVTX | 0777`(sticky + 人人可读写执行,这正是 `mq_open(O_CREAT)` 对根目录做 `inode_permission(MAY_WRITE|MAY_EXEC)` 能通过的原因)。`SB_I_NOEXEC|SB_I_NODEV` 禁止执行与设备节点;`s_magic = MQUEUE_MAGIC`(`ipc/mqueue.c:50(MQUEUE_MAGIC)`)供 `statfs()` 识别。

`mqueue_get_tree()`(`ipc/mqueue.c:425(mqueue_get_tree)`)决定"新建还是共享":`mq_create_mount()`(`ipc/mqueue.c:468(mq_create_mount)`)先 `fs_context_for_mount(&mqueue_fs_type, SB_KERNMOUNT)` 由 `mqueue_init_fs_context()`(`ipc/mqueue.c:448(mqueue_init_fs_context)`)填好当前进程的 ipc ns,再把它换成刚创建的 ns、置 `ctx->newns = true`;`get_tree()` 看到 `newns` 就 `fc->s_fs_info = ctx->ipc_ns; return get_tree_nodev(fc, mqueue_fill_super)`(`fs/super.c:1376(get_tree_nodev)`,不查找已有 sb,一定新建);用户态 `mount(2)` 则 `return get_tree_keyed(fc, mqueue_fill_super, ctx->ipc_ns)`,共享同 ns 的 sb。两支都把 `fc->user_ns` 设为 ipc ns 的 `user_ns`,配合 `FS_USERNS_MOUNT`(`ipc/mqueue.c:1623(FS_USERNS_MOUNT)`)使拥有该 ipc ns 的 user namespace 里的进程也能挂载,而 `sget_fc()` 的 `s_user_ns` 必须一致才能共享(`fs/super.c:811(sget_fc)` 的 `share_extant_sb` 分支)。`mqueue_fs_context_free()` 只做 `put_ipc_ns(ctx->ipc_ns)` 与 `kfree(ctx)`。

### 4.5 `ipc/mqueue.c:573(mqueue_create_attr)` —— 队列数限制与持久 dentry

```c
	spin_lock(&mq_lock);
	ipc_ns = __get_ns_from_inode(dir);          /* s_fs_info → ipc_ns 并持引用;NULL 则 -EACCES */
	if (ipc_ns->mq_queues_count >= ipc_ns->mq_queues_max &&
	    !capable(CAP_SYS_RESOURCE)) {
		error = -ENOSPC;
		goto out_unlock;
	}
	ipc_ns->mq_queues_count++;
	spin_unlock(&mq_lock);

	inode = mqueue_get_inode(dir->i_sb, ipc_ns, mode, attr);
	if (IS_ERR(inode)) {
		error = PTR_ERR(inode);
		spin_lock(&mq_lock);
		ipc_ns->mq_queues_count--;              /* 失败回滚计数 */
		goto out_unlock;
	}

	put_ipc_ns(ipc_ns);
	dir->i_size += DIRENT_SIZE;
	simple_inode_init_ts(dir);

	d_make_persistent(dentry, inode);           /* 实例化 + dget + DCACHE_PERSISTENT */
	return 0;
```

- `__get_ns_from_inode()`(`ipc/mqueue.c:174(__get_ns_from_inode)`)就是 `get_ipc_ns(inode->i_sb->s_fs_info)`,必须在 `mq_lock` 下调用,因为 `put_ipc_ns()` 在引用归零时会在同一把锁下把 `s_fs_info` 清空(`ipc/namespace.c:205(mq_clear_sbinfo)`),否则这里可能对一个即将释放的 ns `refcount_inc()`。`s_fs_info == NULL` 时 `get_ipc_ns()` 返回 NULL → `-EACCES`。
- `mq_queues_count` 在**创建 inode 之前**先加一,失败再回滚,使检查与修改对其他创建者原子;`CAP_SYS_RESOURCE` 可以越过 `queues_max`。
- `d_make_persistent()` 返回后 dentry 已带一份额外引用并在 dcache 哈希表中,`end_creating()` 的 `dput()` 不会把它杀掉;`dir->i_size` 按 `DIRENT_SIZE`(20)累加,只是给 `ls -l` 看的"目录大小"。

### 4.6 `ipc/mqueue.c:512(mqueue_evict_inode)` —— 队列的最后清理

```c
	if (S_ISDIR(inode->i_mode))
		return;

	ipc_ns = get_ns_from_inode(inode);
	info = MQUEUE_I(inode);
	spin_lock(&info->lock);
	while ((msg = msg_get(info)) != NULL)
		list_add_tail(&msg->m_list, &tmp_msg);
	kfree(info->node_cache);
	spin_unlock(&info->lock);
	/* 共享文件表可能让注册者退出而不经过 ->flush();锁外清理通知,
	 * 因为 netlink_sendskb() 可能放掉 socket 的最后一个引用 */
	remove_notification(info);

	list_for_each_entry_safe(msg, nmsg, &tmp_msg, m_list) {
		list_del(&msg->m_list);
		free_msg(msg);
	}
```

驱逐发生在 unlink 后最后一个 `file` 被 `fput()`、或命名空间销毁时 `evict_inodes()`。函数先用 `msg_get()` 把整棵树搬到一个栈上链表(锁内只做摘除),锁外逐条 `free_msg()`;`remove_notification()` 放在锁外是因为 `netlink_sendskb()` 可能放掉 socket 的最后一个引用(`net/netlink/af_netlink.c:1294(netlink_sendskb)` 末尾 `sock_put()`),其析构可能睡眠。之后(`ipc/mqueue.c:547`–`:567`)用与创建时**相同的公式**重算 `mq_bytes`,在 `mq_lock` 下 `dec_rlimit_ucounts()`(`kernel/ucount.c:270(dec_rlimit_ucounts)`)并 `ipc_ns->mq_queues_count--`(仅当 `ipc_ns` 非空,即 ns 仍活着),最后 `put_ucounts()`/`put_ipc_ns()`。这里没有显式唤醒等待者:能走到驱逐说明已经没有任何 `file`,也就没有在 `wq_sleep()` 里的任务(它们都持有 `fd`)。

### 4.7 `ipc/mqueue.c:867(prepare_open)` —— mq_open 的三条分支

```c
static int prepare_open(struct dentry *dentry, int oflag, int ro,
			umode_t mode, struct filename *name,
			struct mq_attr *attr)
{
	int acc;

	if (d_really_is_negative(dentry)) {
		if (!(oflag & O_CREAT))
			return -ENOENT;
		if (ro)
			return ro;
		audit_inode_parent_hidden(name, dentry->d_parent);
		return vfs_mkobj(dentry, mode & ~current_umask(),
				  mqueue_create_attr, attr);
	}
	/* it already existed */
	audit_inode(name, dentry, 0);
	if ((oflag & (O_CREAT|O_EXCL)) == (O_CREAT|O_EXCL))
		return -EEXIST;
	if ((oflag & O_ACCMODE) == (O_RDWR | O_WRONLY))
		return -EINVAL;
	acc = oflag2acc[oflag & O_ACCMODE];
	return inode_permission(&nop_mnt_idmap, d_inode(dentry), acc);
}
```

三条分支:不存在 → 无 `O_CREAT` 则 `-ENOENT`,只读挂载则返回 `ro`,否则创建;存在 → `O_CREAT|O_EXCL` 则 `-EEXIST`,访问模式 3(`O_ACCMODE` 本身,非法)则 `-EINVAL`,其余按 `O_RDONLY/O_WRONLY/O_RDWR` 经 `oflag2acc[]`(`ipc/mqueue.c:871`)映射为 `MAY_READ/MAY_WRITE` 做 `inode_permission()`(DAC + LSM)。调用者 `mqueue_file_open()`(`ipc/mqueue.c:894(mqueue_file_open)`)的骨架是 `start_creating_noperm()` → `prepare_open()` → 成功则 `dentry_open(&{mnt, dentry}, oflag, current_cred())` → `end_creating(dentry)`(`ipc/mqueue.c:902`–`:913`)。外层 `do_mq_open()`:`audit_mq_open()` → `CLASS(filename, name)(u_name)`(作用域结束自动 `putname()`)→ `mnt = current->nsproxy->ipc_ns->mq_mnt`(`ipc/mqueue.c:920`)→ `ro = mnt_want_write(mnt)` → `FD_ADD(O_CLOEXEC, mqueue_file_open(...))` → `if (!ro) mnt_drop_write(mnt)`(`ipc/mqueue.c:923`–`:933`)。`ro` 来自对**内部挂载**的 `mnt_want_write()`,用户把 `/dev/mqueue` 挂成只读并不影响 `mq_open()`。`SYSCALL_DEFINE4(mq_open)` 只多一件事:`u_attr` 非空就 `copy_from_user()` 一个 `struct mq_attr`(`ipc/mqueue.c:940`)。`mq_unlink()`(`ipc/mqueue.c:946(SYSCALL_DEFINE1)`)的骨架与此对称:`audit_inode_parent_hidden()` → `mnt_want_write()` → `start_removing_noperm()` → `ihold(inode)` → `vfs_unlink(&nop_mnt_idmap, root, dentry, NULL)` → `end_removing()` → `iput(inode)` → `mnt_drop_write()`(`ipc/mqueue.c:958`–`:977`);`ihold()`/`iput()` 让 inode 在 `end_removing()` 的 `dput()` 期间始终持有一份引用,把驱逐推迟到显式的 `iput()`。

### 4.8 `ipc/mqueue.c:696(wq_add)` / `ipc/mqueue.c:764(wq_get_first_waiter)` —— 按 `task->prio` 排序的等待链

```c
/* Adds current to info->e_wait_q[sr] before element with smaller prio */
static void wq_add(struct mqueue_inode_info *info, int sr,
			struct ext_wait_queue *ewp)
{
	struct ext_wait_queue *walk;

	list_for_each_entry(walk, &info->e_wait_q[sr].list, list) {
		if (walk->task->prio <= current->prio) {
			list_add_tail(&ewp->list, &walk->list);
			return;
		}
	}
	list_add_tail(&ewp->list, &info->e_wait_q[sr].list);
}

static struct ext_wait_queue *wq_get_first_waiter(
		struct mqueue_inode_info *info, int sr)
{
	struct list_head *ptr;
	ptr = info->e_wait_q[sr].list.prev;
	if (ptr == &info->e_wait_q[sr].list)
		return NULL;
	return list_entry(ptr, struct ext_wait_queue, list);
}
```

例:链表已有 A(prio 100)、B(prio 110),C(prio 105)到来 —— 走到 A 时 `100 <= 105` 成立,C 被插在 A **之前**,链表变为 C, A, B;`list_add_tail(new, head)` 是"插在 head 前面",所以链表从头到尾 `prio` 值递减,尾部是 `prio` 值最小(调度优先级最高)者;同 `prio` 的先到者更靠近尾部,因此 FIFO。`wq_get_first_waiter()` 取 `list.prev`,空链返回 NULL。`task->prio` 是调度器的动态优先级,所以这条规则让高优先级进程先拿到消息/空位 —— 注意这与消息的 `msg_prio` 无关。

### 4.9 `ipc/mqueue.c:715(wq_sleep)` —— hrtimer 绝对超时与无锁返回

```c
	wq_add(info, sr, ewp);                    /* 先按优先级把自己插入等待链 */
	for (;;) {
		__set_current_state(TASK_INTERRUPTIBLE);
		spin_unlock(&info->lock);
		time = schedule_hrtimeout_range_clock(timeout, 0, HRTIMER_MODE_ABS, CLOCK_REALTIME);
		if (READ_ONCE(ewp->state) == STATE_READY) {          /* see MQ_BARRIER */
			smp_acquire__after_ctrl_dep();
			retval = 0;
			goto out;                     /* 无锁快速返回:锁已不在手里 */
		}
		spin_lock(&info->lock);
		if (READ_ONCE(ewp->state) == STATE_READY) {   /* 持锁再查一次 */
			retval = 0;
			goto out_unlock;
		}
		if (signal_pending(current)) {
			retval = -ERESTARTSYS;
			break;
		}
		if (time == 0) {                   /* hrtimer 到期 */
			retval = -ETIMEDOUT;
			break;
		}
	}
	list_del(&ewp->list);                 /* 超时/信号:自己摘除 */
out_unlock:
	spin_unlock(&info->lock);
out:
	return retval;
```

- 函数签名带 `__releases(&info->lock)`:进入时必须持锁,返回时**不持锁**(三个出口都不持锁),所以 `do_mq_timedsend()` 在 `wq_sleep()` 之后直接 `goto out_free`,不再 `spin_unlock`。
- `schedule_hrtimeout_range_clock()` 的返回值:`timeout == NULL` 时内部 `schedule()` 并返回 `-EINTR`,永远不会等于 0,于是没有超时的睡眠只在 `STATE_READY` 或信号时结束;有超时时返回 0 表示到期。超时值由 `prepare_timeout()`(`ipc/mqueue.c:844(prepare_timeout)`)用 `get_timespec64()` 读入并经 `timespec64_valid()`(`include/linux/time64.h:97(timespec64_valid)`)校验,再由 `timespec64_to_ktime()` 转成 CLOCK_REALTIME 绝对时间(`ipc/mqueue.c:1060`–`:1063`)。
- 为什么醒来后先不拿锁:唤醒者在 `STATE_READY` 之前已经把本节点从链表上摘掉(`__pipelined_op()` 的 `list_del()`),睡眠者只需读 `state` 即可知道"消息/空位已经到手";若先被超时或信号唤醒,则重新拿锁后再查一次 `state` —— 这一步与唤醒者持锁修改链表是互斥的,保证"自己摘除"与"被别人摘除"只发生其一。`-ERESTARTSYS` 的处理见 [10-syscall.md](../syscall/10-syscall.md)、[58-signal.md](../process/58-signal.md)。

### 4.10 `ipc/mqueue.c:999(__pipelined_op)` / `ipc/mqueue.c:1016(pipelined_send)` —— 直接交付

```c
static inline void __pipelined_op(struct wake_q_head *wake_q,
				  struct mqueue_inode_info *info,
				  struct ext_wait_queue *this)
{
	struct task_struct *task;
	list_del(&this->list);
	task = get_task_struct(this->task);

	/* see MQ_BARRIER for purpose/pairing */
	smp_store_release(&this->state, STATE_READY);
	wake_q_add_safe(wake_q, task);
}

/* pipelined_send():直接交给睡在 mq_timedreceive 里的任务,不进队列 */
static inline void pipelined_send(struct wake_q_head *wake_q,
				  struct mqueue_inode_info *info,
				  struct msg_msg *message,
				  struct ext_wait_queue *receiver)
{
	receiver->msg = message;
	__pipelined_op(wake_q, info, receiver);
}
```

`receiver->msg = message` 是普通写,但它与睡眠者读 `wait.msg` 之间由 `smp_store_release()`/`READ_ONCE()` + `smp_acquire__after_ctrl_dep()` 定序(MQ_BARRIER 竞态 2);`get_task_struct()` 先于 `state = READY`,使任务即使在置 READY 之后立刻超时返回并退出,`wake_q` 里也持有一份有效引用(MQ_BARRIER 竞态 1)。`info` 参数在 7.3.9 里未被使用(保留以对称)。接收方向的 `pipelined_receive()`(`ipc/mqueue.c:1027(pipelined_receive)`)先 `wq_get_first_waiter(info, SEND)`;没有等待的发送者就 `wake_up_interruptible(&info->wait_q)` 返回(给 poll 用);有则 `msg_insert(sender->msg, info)` 后 `__pipelined_op(wake_q, info, sender)` —— 接收者刚 `msg_get()` 腾出一个位置,所以注释写 "we have one free place for sure";若 `msg_insert()` 失败(锁内 `GFP_ATOMIC` 分配树节点失败),发送者**继续留在链表上**,等下一个接收者或它自己的超时。

### 4.11 `ipc/mqueue.c:1043(do_mq_timedsend)` —— 校验、预算、三分支

前半段(`ipc/mqueue.c:1057`–`:1098`)都是锁外准备:`msg_prio >= MQ_PRIO_MAX → -EINVAL`;`CLASS(fd, f)` 取 fd 后用 `fd_file(f)->f_op != &mqueue_file_operations` 把"不是消息队列的 fd"挡在 `MQUEUE_I()` 之前(否则 `container_of` 会把任意 inode 解释成 `mqueue_inode_info`),再检查 `FMODE_WRITE`、`msg_len <= attr.mq_msgsize`(`-EMSGSIZE`);`load_msg()`(`ipc/msgutil.c:93(load_msg)`)在锁外完成分配与拷贝,`m_type` 直接复用为优先级;最后在 `node_cache` 为空时 `kmalloc_obj(*new_leaf)` 预算一个树节点。拿到 `info->lock` 后先把它填进 `node_cache`(已满则 `kfree`, `ipc/mqueue.c:1099`–`:1108`),然后:

```c
	if (info->attr.mq_curmsgs == info->attr.mq_maxmsg) {   /* 队列已满 */
		if (fd_file(f)->f_flags & O_NONBLOCK) {
			ret = -EAGAIN;
		} else {
			wait.task = current;
			wait.msg = (void *) msg_ptr;   /* 等待期间消息由本任务持有 */
			WRITE_ONCE(wait.state, STATE_NONE);
			ret = wq_sleep(info, SEND, timeout, &wait);   /* 返回时锁已释放 */
			goto out_free;
		}
	} else {
		receiver = wq_get_first_waiter(info, RECV);
		if (receiver) {
			pipelined_send(&wake_q, info, msg_ptr, receiver);   /* 直接交付 */
		} else {
			ret = msg_insert(msg_ptr, info);                   /* adds message to the queue */
			if (ret)
				goto out_unlock;
			__do_notify(info);                                 /* 空 → 非空:通知 */
		}
		simple_inode_init_ts(inode);
	}
out_unlock:
	spin_unlock(&info->lock);
	wake_up_q(&wake_q);                 /* 锁外唤醒 pipelined 的接收者 */
out_free:
	if (ret)
		free_msg(msg_ptr);              /* 失败才释放;成功时所有权已转移 */
	return ret;
```

- 队列满时,`wait.msg = msg_ptr` 让 `pipelined_receive()` 能替它入队;睡眠返回 0 后消息已在队列里(或已被取走),返回非 0 才 `free_msg()`。
- `O_NONBLOCK` 直接读 `f_flags`,与 `do_mq_getsetattr()` 在 `f_lock` 下的写并不严格同步,但只有单个位且语义是"尽力而为"。
- `wake_up_q()` 放在 `spin_unlock()` 之后:唤醒对象的 `struct task_struct` 已由 `wake_q_add_safe()` 持引用,不依赖 `info->lock`。

### 4.12 `ipc/mqueue.c:1148(do_mq_timedreceive)` —— 取消息、替发送者入队

```c
	if (info->attr.mq_curmsgs == 0) {
		if (fd_file(f)->f_flags & O_NONBLOCK) {
			spin_unlock(&info->lock);
			ret = -EAGAIN;
		} else {
			wait.task = current;
			WRITE_ONCE(wait.state, STATE_NONE);
			ret = wq_sleep(info, RECV, timeout, &wait);
			msg_ptr = wait.msg;             /* pipelined_send 填好的消息 */
		}
	} else {
		DEFINE_WAKE_Q(wake_q);
		msg_ptr = msg_get(info);            /* 最高优先级、同优先级 FIFO */
		/* There is now free space in queue. */
		pipelined_receive(&wake_q, info);   /* 替一个等待的发送者把消息入队 */
		spin_unlock(&info->lock);
		wake_up_q(&wake_q);
		ret = 0;
	}
```

与发送方向相同的骨架:预算节点(`ipc/mqueue.c:1189`–`:1200`)、`FMODE_READ`、`msg_len >= attr.mq_msgsize`、`O_NONBLOCK` 判断、`wq_sleep()`。差别在非空分支:先 `msg_get()`(可能触发 `msg_tree_erase()` 把节点放进 `node_cache`),再 `pipelined_receive()` —— 它内部若 `msg_insert(sender->msg)` 成功会**消耗掉刚缓存的节点**,这是两个方向都预算 `new_leaf` 的原因。锁外(`ipc/mqueue.c:1227`–`:1236`):`ret = msg_ptr->m_ts`(返回值 = 实际消息长度),`put_user(m_type, u_msg_prio)` 与 `store_msg()`(`ipc/msgutil.c:159(store_msg)`)逐段拷回,任一失败则 `-EFAULT`,最后 `free_msg()`。注意拷回失败时消息已经被消费(不会放回队列),这是 POSIX 允许的"接收错误时消息可能丢失"的情形。

### 4.13 `ipc/mqueue.c:784(__do_notify)` —— 队列由空变非空时的一次性通知

```c
	if (info->notify_owner &&
	    info->attr.mq_curmsgs == 1) {            /* 由空变非空 */
		switch (info->notify.sigev_notify) {
		case SIGEV_NONE:
			break;
		case SIGEV_SIGNAL: {
			/* struct kernel_siginfo sig_i; struct task_struct *task; clear_siginfo() */
			/* ... sigev_signo 为 0 则 break */
			sig_i.si_signo = info->notify.sigev_signo;
			sig_i.si_code = SI_MESGQ;
			sig_i.si_value = info->notify.sigev_value;
			rcu_read_lock();
			/* map current pid/uid into info->owner's namespaces */
			sig_i.si_pid = task_tgid_nr_ns(current,
						ns_of_pid(info->notify_owner));
			sig_i.si_uid = from_kuid_munged(info->notify_user_ns,
						current_uid());
			/* 不能用 kill_pid_info():要绕过 check_kill_permission();
			 * 用 self_exec_id 避免发给 execve 之后"不认识"该信号的程序 */
			task = pid_task(info->notify_owner, PIDTYPE_TGID);
			if (task && task->self_exec_id ==
						info->notify_self_exec_id) {
				do_send_sig_info(info->notify.sigev_signo,
						&sig_i, task, PIDTYPE_TGID);
			}
			rcu_read_unlock();
			break;
		}
```

- 触发条件 `mq_curmsgs == 1` 加上"调用点在 `pipelined_send()` 的 else 分支"共同保证:只有队列从空变为非空、且此刻没有同步等待的接收者时才通知(函数头注释,`ipc/mqueue.c:786`–`:790`)。
- `si_code = SI_MESGQ`(`include/uapi/asm-generic/siginfo.h:178(SI_MESGQ)`),`si_value` 原样回传注册时的 `sigev_value`;`si_pid`/`si_uid` 是**发送者**在注册者的 pid/user 命名空间里的视图,让接收信号的一方能正确识别来源。
- `self_exec_id` 的检查:注册时记下 `current->self_exec_id`,若注册者之后 `execve` 过,就不再投递(新程序不会注册过这个通知)。收尾部分:

```c
		case SIGEV_THREAD:
			set_cookie(info->notify_cookie, NOTIFY_WOKENUP);
			netlink_sendskb(info->notify_sock, info->notify_cookie);
			break;
		}
		/* after notification unregisters process */
		put_pid(info->notify_owner); put_user_ns(info->notify_user_ns);
		info->notify_owner = NULL;
	}
	wake_up(&info->wait_q);          /* poll/select:队列非空 */
```

`set_cookie()`(`ipc/mqueue.c:776(set_cookie)`)把 cookie 的第 31 字节改成 `NOTIFY_WOKENUP`;此时 skb 只被 `netlink_attachskb()` 记了账、尚未入队,所以直接改 `skb->data` 是安全的。`netlink_sendskb()` 把它挂到 socket 接收队列、调 `sk_data_ready`,并放掉 `do_mq_notify()` 时取得的 socket 引用。无论哪种方式,通知后立即注销(`notify_owner = NULL`),`notify_sock`/`notify_cookie` 留着但再也不会被用到(所有访问都以 `notify_owner` 为前提)。最后的 `wake_up(&info->wait_q)` 在 `if` 之外,对所有入队都执行。

### 4.14 `ipc/mqueue.c:1272(do_mq_notify)` —— 校验、netlink 预备、持锁登记

入口先拒绝 `SIGEV_THREAD_ID` 等未知方式(`ipc/mqueue.c:1285`–`:1288`),`SIGEV_SIGNAL` 的 `sigev_signo` 必须非零且 `valid_signal()`(`ipc/mqueue.c:1289`–`:1292`)。`SIGEV_THREAD` 要在拿锁前把 cookie skb 准备好并挂到目标 socket 的接收记账上:

```c
retry:
			sock = netlink_getsockbyfd(notification->sigev_signo);
			if (IS_ERR(sock)) {
				kfree_skb(nc);
				return PTR_ERR(sock);
			}
			timeo = MAX_SCHEDULE_TIMEOUT;
			ret = netlink_attachskb(sock, nc, &timeo, NULL);
			if (ret == 1)
				goto retry;
			if (ret)
				return ret;
		}
	}

	CLASS(fd, f)(mqdes);
	if (fd_empty(f)) {
		ret = -EBADF;
		goto out;
	}
```

前面的 `alloc_skb(NOTIFY_COOKIE_LEN, GFP_KERNEL)` + `copy_from_user(nc->data, sigev_value.sival_ptr, 32)` + `skb_put()` 在 `ipc/mqueue.c:1297`–`:1309`。`netlink_getsockbyfd()`(`net/netlink/af_netlink.c:1183(netlink_getsockbyfd)`)要求 fd 是 `AF_NETLINK` socket(`-ENOTSOCK`/`-EINVAL`)并 `sock_hold()`;`netlink_attachskb()`(`net/netlink/af_netlink.c:1236(netlink_attachskb)`)把 `skb->truesize` 记到目标 `sk_rmem_alloc`,超限时用 `MAX_SCHEDULE_TIMEOUT` 睡眠等待(非阻塞调用才会 `-EAGAIN`),醒来后返回 1 表示"等待期间 socket 引用已放掉,请重新查 fd",于是 `goto retry`;成功后 skb 归 socket 的接收记账所有,但还没入队。随后同样用 `f_op == &mqueue_file_operations` 校验描述符,再进入锁内登记:

```c
	spin_lock(&info->lock);
	if (notification == NULL) {                       /* 注销 */
		if (info->notify_owner == task_tgid(current)) {
			remove_notification(info);            /* 非注册者:静默忽略;随后更新时间戳 */
		}
	} else if (info->notify_owner != NULL) {          /* 已被注册:POSIX 的 EBUSY */
		ret = -EBUSY;
	} else {
		switch (notification->sigev_notify) {
		case SIGEV_THREAD:
			info->notify_sock = sock;              /* 队列接管 skb 与 socket */
			info->notify_cookie = nc; sock = NULL; nc = NULL;
			info->notify.sigev_notify = SIGEV_THREAD;
			break;
		case SIGEV_SIGNAL:
			info->notify.sigev_signo = notification->sigev_signo;
			info->notify.sigev_value = notification->sigev_value;   /* sigev_value 原样保存 */
			info->notify.sigev_notify = SIGEV_SIGNAL; info->notify_self_exec_id = current->self_exec_id;
			break;
		}
		info->notify_owner = get_pid(task_tgid(current));   /* 注册者 = 调用进程(tgid) */
		info->notify_user_ns = get_user_ns(current_user_ns());
		inode_set_atime_to_ts(inode, inode_set_ctime_current(inode));
	}
	spin_unlock(&info->lock);
out:
	if (sock)
		netlink_detachskb(sock, nc);       /* 失败路径:释放 skb 并放掉 socket 引用 */
	return ret;
```

- `SIGEV_NONE` 分支只记 `sigev_notify`,什么都不发;`sock = NULL; nc = NULL` 把所有权交给 `info`,函数末尾的 `netlink_detachskb()`(`net/netlink/af_netlink.c:1302(netlink_detachskb)`)只会处理"已预备但没用上"的情况(如 `-EBADF`、`-EBUSY`)。注销分支(`notification == NULL`)只在调用者就是 owner 时 `remove_notification()` 并更新 inode 时间戳(`ipc/mqueue.c:1342`–`:1346`)。
- `remove_notification()`(`ipc/mqueue.c:854(remove_notification)`)对 `SIGEV_THREAD` 发送 `NOTIFY_REMOVED` 后同样 `put_pid()`/`put_user_ns()` 并清空 `notify_owner`;它被 `do_mq_notify(NULL)`、`mqueue_flush_file()` 与 `mqueue_evict_inode()` 三处调用。

### 4.15 `ipc/mqueue.c:1393(do_mq_getsetattr)` —— 只能改 `O_NONBLOCK`

```c
	if (new && (new->mq_flags & (~O_NONBLOCK)))     /* mq_flags 只允许 O_NONBLOCK */
		return -EINVAL;
	/* ... CLASS(fd, f)、f_op 与 -EBADF 检查同收发路径 */
	spin_lock(&info->lock);
	if (old) {
		*old = info->attr;                      /* mq_maxmsg/mq_msgsize 创建后不变 */
		old->mq_flags = fd_file(f)->f_flags & O_NONBLOCK;
	}
	/* if (new):audit_mq_getsetattr();在 f_lock 下置/清 f_flags 的 O_NONBLOCK;更新 inode 时间戳 */
	spin_unlock(&info->lock);
	return 0;
```

`mq_flags` 是**每个描述符**的属性(`file->f_flags`),而 `mq_maxmsg`/`mq_msgsize`/`mq_curmsgs` 是队列的属性(`info->attr`);`new` 分支(`ipc/mqueue.c:1417`–`:1426`)在 `file->f_lock` 下改 `f_flags`,使并发的 `fcntl(F_SETFL)` 与本系统调用互斥。`SYSCALL_DEFINE3(mq_getsetattr)` 把两个用户态指针转成 `new`/`old` 并在成功后 `copy_to_user()`。

### 4.16 `ipc/mq_sysctl.c:117(setup_mq_sysctls)` —— 每命名空间一张 `fs/mqueue` 表

```c
	setup_sysctl_set(&ns->mq_set, &set_root, set_is_seen);
	tbl = kmemdup(mq_sysctls, sizeof(mq_sysctls), GFP_KERNEL);
	if (tbl) {
		int i;
		for (i = 0; i < ARRAY_SIZE(mq_sysctls); i++) {
			if (tbl[i].data == &init_ipc_ns.mq_queues_max)
				tbl[i].data = &ns->mq_queues_max;
			/* ... msg_max / msgsize_max / msg_default / msgsize_default 同理 */
			else
				tbl[i].data = NULL;
		}
		ns->mq_sysctls = __register_sysctl_table(&ns->mq_set, "fs/mqueue", tbl,
						 ARRAY_SIZE(mq_sysctls));
	}
	/* ... 注册失败:kfree(tbl)、retire_sysctl_set(&ns->mq_set)、返回 false */
```

模板表 `mq_sysctls[]`(`ipc/mq_sysctl.c:23(mq_sysctls)`)的 `.data` 指向 `init_ipc_ns` 的字段;每个命名空间 `kmemdup()` 一份并把 `.data` 改指向自己的字段,再以路径 `"fs/mqueue"` 注册,所以用户看到的是 `/proc/sys/fs/mqueue/{queues_max,msg_max,msgsize_max,msg_default,msgsize_default}`。可见性由 `set_lookup()`/`set_is_seen()`(`ipc/mq_sysctl.c:69(set_lookup)`、`:74(set_is_seen)`)按 `current->nsproxy->ipc_ns->mq_set` 决定 —— 进程只能看到自己 ipc ns 的那张表。`set_root.permissions = mq_permissions`(`ipc/mq_sysctl.c:92(mq_permissions)`):先由 `mq_set_ownership()`(`ipc/mq_sysctl.c:79(mq_set_ownership)`)把表项属主设为**该 ipc ns 的 user ns 的 root**(不合法则退回全局 root),再把 `0644` 按"调用者是 ns root / 在 ns root 组 / 其他"右移,最后把三位复制到 u/g/o 三组;效果是:初始命名空间里 root 读写、其他只读,用户命名空间里的 root 对自己 ipc ns 的表也拥有读写权。`retire_mq_sysctls()`(`ipc/mq_sysctl.c:159(retire_mq_sysctls)`)反注册并 `kfree(tbl)`。

### 4.17 `ipc/mqueue.c:1626(mq_init_ns)` —— 初值与内部挂载

```c
int mq_init_ns(struct ipc_namespace *ns)
{
	struct vfsmount *m;
	ns->mq_queues_count  = 0;
	ns->mq_queues_max    = DFLT_QUEUESMAX;
	ns->mq_msg_max       = DFLT_MSGMAX;
	ns->mq_msgsize_max   = DFLT_MSGSIZEMAX;
	ns->mq_msg_default   = DFLT_MSG;
	ns->mq_msgsize_default  = DFLT_MSGSIZE;
	m = mq_create_mount(ns);
	if (IS_ERR(m))
		return PTR_ERR(m);
	ns->mq_mnt = m;
	return 0;
}
```

初值来自 `include/linux/ipc_namespace.h:118`–`:126`:`queues_max 256`、`msg_max 10`、`msgsize_max 8192`、`msg_default 10`、`msgsize_default 8192`。初始命名空间在 `init_mqueue_fs()`(`ipc/mqueue.c:1649(init_mqueue_fs)`)里初始化,其他命名空间在 `create_ipc_ns()` 里紧跟 `mq_init_ns()` 之后 `setup_mq_sysctls()`(`ipc/namespace.c:73`–`:82`,失败则 `kern_unmount(ns->mq_mnt)`,见 06 篇)。`init_mqueue_fs()` 的顺序是 `kmem_cache_create("mqueue_inode_cache", sizeof(struct mqueue_inode_info), 0, SLAB_HWCACHE_ALIGN|SLAB_ACCOUNT, init_once)` → `setup_mq_sysctls(&init_ipc_ns)` → `register_filesystem()` → `spin_lock_init(&mq_lock)` → `mq_init_ns(&init_ipc_ns)`(`ipc/mqueue.c:1653`–`:1671`),每一步都是下一步的前提(创建 inode 需要缓存、`mq_create_mount()` 需要已注册的文件系统类型)。`mqueue_fs_type`(`ipc/mqueue.c:1619(mqueue_fs_type)`)的四个字段已在 §3.1 列出;`mqueue_super_ops`(`ipc/mqueue.c:1607(mqueue_super_ops)`)提供 `alloc_inode`/`free_inode`/`evict_inode`/`statfs = simple_statfs`,`mqueue_dir_inode_operations`(`ipc/mqueue.c:1594(mqueue_dir_inode_operations)`)提供 `simple_lookup`(`fs/libfs.c:69(simple_lookup)`,只在 dcache 里查)/`mqueue_create`/`mqueue_unlink` —— 没有 `mkdir`、`rename`、`setattr`,所以 `chmod`/`mv` 等普通文件操作在 mqueuefs 上都不可用。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 定义位置 | 影响 |
| --- | --- | --- |
| `CONFIG_POSIX_MQUEUE` | `init/Kconfig:500(POSIX_MQUEUE)`,依赖 `NET`(`SIGEV_THREAD` 需要 netlink) | 编译 `mqueue.o msgutil.o`(`ipc/Makefile:9`);`mq_init_ns()`/`mq_clear_sbinfo()` 有实体(`include/linux/ipc_namespace.h:92(CONFIG_POSIX_MQUEUE)`);关闭后没有 `mq_*` 系统调用 |
| `CONFIG_POSIX_MQUEUE_SYSCTL` | `init/Kconfig:516(POSIX_MQUEUE_SYSCTL)`(`depends on SYSCTL`,`default y`) | 编译 `mq_sysctl.o`(`ipc/Makefile:11`),提供 `fs.mqueue.*`;关闭时 `setup_mq_sysctls()` 退化为返回 true 的空桩(`include/linux/ipc_namespace.h:194`) |
| `CONFIG_IPC_NS` | `init/Kconfig:1443(IPC_NS)`(`depends on SYSVIPC || POSIX_MQUEUE`) | 每个 ipc ns 一个 mqueuefs 超级块与一份 `mq_*` 参数;`ipc/namespace.c:73(mq_init_ns)` 调用 |
| `CONFIG_COMPAT` / `CONFIG_COMPAT_32BIT_TIME` | `ipc/mqueue.c:1458(CONFIG_COMPAT)`、`ipc/mqueue.c:1552` | compat 的 `mq_open`/`mq_notify`/`mq_getsetattr` 与 `_time32` 收发变体(§3.8) |
| `CONFIG_USER_NS` | `ipc/mqueue.c:1623(FS_USERNS_MOUNT)` + `mqueue_init_fs_context()` 设置 `fc->user_ns` | 允许在拥有该 ipc ns 的 user namespace 内 `mount -t mqueue` |

### 5.2 sysctl `fs.mqueue.*`(`ipc/mq_sysctl.c`)

| sysctl | 字段 | 处理函数 / 范围 | 生效点(都只影响之后创建的队列) |
| --- | --- | --- | --- |
| `queues_max` | `mq_queues_max` | `proc_dointvec`,无范围检查 | `mqueue_create_attr()`:`mq_queues_count >= mq_queues_max` 且无 `CAP_SYS_RESOURCE` → `-ENOSPC`;默认 256 |
| `msg_max` | `mq_msg_max` | `proc_dointvec_minmax`,`[MIN_MSGMAX=1, HARD_MSGMAX=65536]` | 非 `CAP_SYS_RESOURCE` 时 `mq_open` 的 `mq_maxmsg` 上限;也是 `msg_default` 的 min 对象;默认 10 |
| `msgsize_max` | `mq_msgsize_max` | `proc_dointvec_minmax`,`[MIN_MSGSIZEMAX=128, HARD_MSGSIZEMAX=16 MiB]` | `mq_msgsize` 的非特权上限;默认 8192 |
| `msg_default` | `mq_msg_default` | 同 `msg_max` 范围 | `mq_open` 不带 attr 时的 `mq_maxmsg = min(mq_msg_max, mq_msg_default)`(`ipc/mqueue.c:326`);默认 10 |
| `msgsize_default` | `mq_msgsize_default` | 同 `msgsize_max` 范围 | 不带 attr 时的 `mq_msgsize = min(mq_msgsize_max, mq_msgsize_default)`(`ipc/mqueue.c:328`);默认 8192 |

范围变量 `msg_max_limit_min/max`、`msg_maxsize_limit_min/max` 是文件内的 `static int`(`ipc/mq_sysctl.c:17`–`:21`)。官方说明见 `Documentation/admin-guide/sysctl/fs.rst:288`。这些表项按 ipc ns 复制(§4.16),per-namespace sysctl 的通用机制归 06 篇。

### 5.3 `RLIMIT_MSGQUEUE` 与 `/dev/mqueue`

- **`RLIMIT_MSGQUEUE`**(默认 `MQ_BYTES_MAX` = 819200 字节,`include/asm-generic/resource.h:25(RLIMIT_MSGQUEUE)`):按用户(`ucounts`,沿 user namespace 层级聚合)限制"所有队列的最大可能占用之和",公式见 §4.3;超限 `mq_open` 返回 `-EMFILE`。每个 user namespace 的上限初值取创建者的 `rlimit(RLIMIT_MSGQUEUE)`(`kernel/user_namespace.c:146`)。
- **`/dev/mqueue`**:内核不自动挂载(§3.1),用户空间执行 `mount -t mqueue none /dev/mqueue`;挂载后每个队列是一个普通文件,`cat` 得到 QSIZE/NOTIFY/SIGNO/NOTIFY_PID 一行,`ls`/`rm` 分别对应 `simple_lookup`/`mqueue_unlink`,`rm` 等价于 `mq_unlink()`。因为与内部挂载共享同一个 sb,用 `mq_open()` 创建的队列会立刻出现在该目录下。挂载本身的机制(`fs_context`、`get_tree`、`do_add_mount`)见 [31-vfs-superblock.md](../vfs/31-vfs-superblock.md)、[33-vfs-mount.md](../vfs/33-vfs-mount.md)。

## 6. 与其他模块的交互

### 6.1 SysV 消息层的复用部分(02 篇)

`ipc/mqueue.c` 只从 `ipc/msgutil.c` 取 `load_msg()`/`store_msg()`/`free_msg()` 与 `struct msg_msg`(`include/linux/msg.h:9(struct msg_msg)`),以及 `load_msg()` 内部的 `security_msg_msg_alloc()` LSM 钩子;它**不用** `ipc/util.c` 的 `ipc_ids`/`ipcperms`/RCU 生命周期,也不调用 `security_msg_queue_*` 钩子 —— mqueue 的安全检查全部经 VFS(`may_create_dentry()` → `security_inode_create()`、`inode_permission()` → `security_inode_permission()`、`dentry_open()` → `security_file_open()`)。`msg_msg` 的分段分配与 `kmem_buckets` 见 [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md)。`ipc/msgutil.c:22(mq_lock)` 与 `init_ipc_ns` 也定义在 `msgutil.c`(`ipc/msgutil.c:29(init_ipc_ns)`),因为它是两个选项共用的唯一文件。

### 6.2 VFS:伪文件系统、dentry 生命周期与 fs_context

- 注册/挂载:`register_filesystem()`、`fs_context_for_mount()`、`get_tree_nodev()`/`get_tree_keyed()`、`sget_fc()`、`fc_mount_longterm()`/`MNT_NS_INTERNAL` 见 [31-vfs-superblock.md](../vfs/31-vfs-superblock.md) 与 [33-vfs-mount.md](../vfs/33-vfs-mount.md);伪文件系统的通论见 [14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)。
- inode:`alloc_inode_sb()`/`->free_inode()`/`->evict_inode()`、`new_inode()`、`iput()` → `evict()` 见 [15-vfs-inode.md](../vfs/15-vfs-inode.md);dentry 的 `d_make_persistent()`/`DCACHE_PERSISTENT`/`d_make_discardable()` 见 [16-vfs-dentry.md](../vfs/16-vfs-dentry.md)。file:`dentry_open()` → `do_dentry_open()` 的 `FMODE_CAN_READ/CAN_WRITE`、`filp_close()` → `->flush`、`f_flags` 的使用见 [17-vfs-file.md](../vfs/17-vfs-file.md)。

### 6.3 调度器、hrtimer、等待队列与信号

- 睡眠:`schedule_hrtimeout_range_clock()`(`kernel/time/sleep_timeout.c:189(schedule_hrtimeout_range_clock)`)用栈上 `hrtimer_sleeper`,绝对时间、CLOCK_REALTIME;无超时时退化为 `schedule()`;唤醒:`DEFINE_WAKE_Q`、`wake_q_add_safe()`、`wake_up_q()`(`kernel/sched/core.c:1169`、`:1175`)保证 `wake_up_process()` 在 `info->lock` 之外;`wake_q` 的语义见 [49-wait-queue.md](../sync/49-wait-queue.md) §2.5,`wait_q` 上的 `poll_wait()`/`wake_up()` 见同篇与 [03-fs-eventpoll.md](../fs/03-fs-eventpoll.md)。
- 信号:`wq_sleep()` 返回 `-ERESTARTSYS`,由系统调用出口层决定重启或 `-EINTR`([10-syscall.md](../syscall/10-syscall.md)、[58-signal.md](../process/58-signal.md));`SIGEV_SIGNAL` 通知经 `do_send_sig_info()` 入队一条带 `SI_MESGQ` 的 `sigqueue`(实时信号逐条排队,见 58 篇)。

### 6.4 netlink(SIGEV_THREAD)

`do_mq_notify()` 用 `netlink_getsockbyfd()` 取 socket 引用、`netlink_attachskb()` 预留接收缓冲,`__do_notify()`/`remove_notification()` 用 `netlink_sendskb()` 投递并放掉引用,失败路径用 `netlink_detachskb()`。这与 `netlink_unicast()` 的用户态发送路径是同一组原语(`net/netlink/af_netlink.c:1354(netlink_unicast)`),见 [05-net-netlink.md](../net/05-net-netlink.md);socket 本身见 [04-net-socket.md](../net/04-net-socket.md)。这也是 `CONFIG_POSIX_MQUEUE` 依赖 `NET` 的原因。

### 6.5 ucounts 与 rlimit

`inc_rlimit_ucounts()`/`dec_rlimit_ucounts()`(`kernel/ucount.c:253(inc_rlimit_ucounts)`、`kernel/ucount.c:270(dec_rlimit_ucounts)`)按 user namespace 层级累加 `UCOUNT_RLIMIT_MSGQUEUE`(`include/linux/user_namespace.h:69(UCOUNT_RLIMIT_MSGQUEUE)`),每级上限来自 `set_userns_rlimit_max()`(`kernel/user_namespace.c:146`)。

### 6.6 命名空间与 sysctl(06 篇)

`create_ipc_ns()` 调 `mq_init_ns()` + `setup_mq_sysctls()`,`put_ipc_ns()` 在 `mq_lock` 下 `mq_clear_sbinfo()`,`free_ipc_ns()` `mntput()` + `retire_mq_sysctls()`;`__get_ns_from_inode()`/`get_ns_from_inode()` 与 `put_ipc_ns()` 之间的竞态由 `mq_lock` 消解。这些归 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

### 6.7 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | 整体架构 |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | 通用层:ipcget、ipcperms、idr 与 RCU |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | SysV 消息队列(`msg_msg`、`load_msg`/`free_msg`) |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | SysV 信号量 |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | SysV 共享内存 |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | 本篇:POSIX 消息队列 |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、sysctl、ipc(2) 多路复用与 compat |

## 7. 参考资料

- `ipc/mqueue.c:78(MQ_BARRIER)` 起的锁与内存屏障说明,以及 `ipc/mqueue.c:980` 起 "Pipelined send and receive functions" 注释(直接交付算法的四步)。
- `include/uapi/linux/mqueue.h:36` 起 `SIGEV_THREAD implementation` 注释:`sigev_signo` 为 netlink fd、cookie 长度与 `NOTIFY_*` 约定。
- `include/linux/ipc_namespace.h:95` 起关于 `MIN_*/DFLT_*/HARD_*` 取值依据的注释(POSIX 要求与 16 MiB 上限的由来)。
- `Documentation/admin-guide/sysctl/fs.rst:288`:`/proc/sys/fs/mqueue` 五个参数的官方说明。`tools/testing/selftests/mqueue/mq_open_tests.c`、`mq_perf_tests.c`:队列属性、`RLIMIT_MSGQUEUE` 与 sysctl 边界的自测。
- 相关文档:[02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md)、[06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)、[00-ipc-overview.md](./00-ipc-overview.md);[31-vfs-superblock.md](../vfs/31-vfs-superblock.md)、[33-vfs-mount.md](../vfs/33-vfs-mount.md)、[15-vfs-inode.md](../vfs/15-vfs-inode.md)、[16-vfs-dentry.md](../vfs/16-vfs-dentry.md)、[17-vfs-file.md](../vfs/17-vfs-file.md)、[14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)、[03-fs-eventpoll.md](../fs/03-fs-eventpoll.md);[49-wait-queue.md](../sync/49-wait-queue.md)、[58-signal.md](../process/58-signal.md)、[05-net-netlink.md](../net/05-net-netlink.md)、[04-net-socket.md](../net/04-net-socket.md)、[10-syscall.md](../syscall/10-syscall.md)。
