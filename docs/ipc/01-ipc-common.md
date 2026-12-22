# 01 IPC 通用层:ipc_ids、标识符、权限与 RCU 生命周期

> **对应源码**:`ipc/util.c`、`ipc/util.h`、`include/linux/ipc.h`、`include/linux/ipc_namespace.h`、`include/uapi/linux/ipc.h`
> **内核版本**:v7.3.9

## 1. 概述

SysV IPC 的三类对象 —— 消息队列、信号量数组、共享内存段 —— 在用户态是三套互不相干的系统调用(`msgget(2)`/`msgctl(2)`、`semget(2)`/`semctl(2)`、`shmget(2)`/`shmctl(2)`),但在内核里共享同一个"对象模型":每个对象都嵌入一个权限头 `struct kern_ipc_perm`,由所在 IPC 命名空间的 `struct ipc_ids` 用 idr(基于基数树的整数标识符分配器)按**索引**管理、用 rhashtable(可自动扩缩容的哈希表)按**键**索引;对象对外用一个带"序列号"的整数 identifier(标识符)表示,序列号让被删除后复用的同一索引不会被旧持有者误认。`ipc/util.c` 就是这个模型的实现:它把 `*get` 的"按键查找或创建"决策(`ipcget`)、`*ctl` 的"取对象 + 审计 + 权限"前奏(`ipcctl_obtain_check`/`ipc_update_perm`)、权限位判定(`ipcperms`)、RCU(read-copy-update,读-拷贝-更新)加引用计数的生命周期,以及 `/proc/sysvipc/*` 的 seq_file(序列文件)接口集中在一处;三类对象只需各自提供 `struct ipc_ops` 里的 `getnew`/`associate`/`more_checks` 三个回调。

入口分两类。其一是初始化:`ipc_init()`(`ipc/util.c:90`)在 `device_initcall` 级别建 `/proc/sysvipc` 目录并依次调 `sem_init()`/`msg_init()`/`shm_init()`;每个 IPC 命名空间(包括 `init_ipc_ns`)创建时又经 `sem_init_ns()`/`msg_init_ns()`/`shm_init_ns()` 调 `ipc_init_ids()` 初始化三张表。其二是运行期:`ksys_msgget()`(`ipc/msg.c:298`)、`ksys_semget()`(`ipc/sem.c:602`)、`ksys_shmget()`(`ipc/shm.c:828`)全部归一到 `ipcget()`,`*ctl` 的 `IPC_SET`/`IPC_RMID` 则归一到各文件里的 `*ctl_down()` → `ipcctl_obtain_check()`。

本篇结构:§2 讲 `kern_ipc_perm`、`ipc_ids`、标识符位布局与 `ipc_ops`;§3 讲初始化、`ipcget` 决策树、`*ctl` 公共路径、锁层次与 RCU 生命周期;§4 逐段走读;§5 列 Kconfig、启动参数与 `/proc/sysvipc`;§6 讲交互并给出系列索引。三类对象各自的 `getnew`/`associate`/`more_checks` 实现归 [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md)、[03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md)、[04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md),命名空间与 sysctl 归 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

## 2. 关键数据结构

### 2.1 `struct kern_ipc_perm`:每个对象的权限头

`include/linux/ipc.h:12(struct kern_ipc_perm)`,被 `struct msg_queue`(`ipc/msg.c:49`)、`struct sem_array`(`ipc/sem.c:114`)、`struct shmid_kernel`(`ipc/shm.c:53`)作为第一个成员嵌入(`q_perm`/`sem_perm`/`shm_perm`)。通用层只认这个头,需要具体类型时再 `container_of()`。

| 字段 | 含义 | 保护 |
| ---- | ---- | ---- |
| `lock` | 对象自旋锁;`ipc_lock_object()`/`ipc_unlock_object()`(`ipc/util.h:208`/`:213`)直接操作它 | 持有者可改全部对象级字段 |
| `deleted` | 已被 `ipc_rmid()` 标记;`ipc_valid_object()`(`ipc/util.h:237`)返回 `!deleted`,供不持 `ids->rwsem` 的路径在拿到锁后排除与 RMID 的竞争 | `ids->rwsem` 写者 + `lock` |
| `id` | 对外标识符 = `seq << ipcmni_seq_shift() + idx`(`ipc/util.c:259`);在对象插入 idr **之后**才赋值,只能在拿到 `lock` 后读 | `lock` |
| `key` | 用户给定的键;`IPC_PRIVATE`(0)表示"不入键哈希表" | 创建时设置;`ipc_set_key_private()` 可改为 `IPC_PRIVATE` |
| `uid`/`gid` | 当前属主;`IPC_SET` 可改(`ipc_update_perm()`) | `lock` |
| `cuid`/`cgid` | 创建者的 euid(effective uid,有效用户 ID)/egid(`ipc_addid`,`ipc/util.c:299`),之后不变 | — |
| `mode` | 0777 权限位 + 高位标志(如 shm 的 `SHM_DEST` 01000,`ipc/shm.c:81`);`ipc_update_perm()` 只改低 9 位 | `lock` |
| `seq` | 序列号,创建时复制自 `ids->seq`(`ipc/util.c:246`);在指针发布前写好,之后**无锁可读** | — |
| `security` | LSM(Linux Security Module)私有指针 | LSM |
| `khtnode` | 挂进 `ids->key_ht` 的节点;`ipc_kht_params` 以 `key` 字段为哈希键(`ipc/util.c:101`) | `ids->rwsem` 写者 |
| `rcu`/`refcount` | 引用计数归零后经 `call_rcu()` 释放 | `lock` 下增减 |

整个结构体带 `____cacheline_aligned_in_smp __randomize_layout`(`include/linux/ipc.h:29`):前者让每个对象的锁独占缓存行,后者在 `CONFIG_RANDSTRUCT` 下打乱字段顺序。

### 2.2 `struct ipc_ids` 与 `struct ipc_namespace::ids[3]`

`include/linux/ipc_namespace.h:18(struct ipc_ids)`;`struct ipc_namespace` 以 `ids[3]`(`include/linux/ipc_namespace.h:32`)持有三类对象的表,下标是 `IPC_SEM_IDS`/`IPC_MSG_IDS`/`IPC_SHM_IDS` = 0/1/2(`ipc/util.h:123`),`sem_ids(ns)`/`msg_ids(ns)`/`shm_ids(ns)`(`ipc/sem.c:169`、`ipc/msg.c:100`、`ipc/shm.c:96`)是访问宏。

| 字段 | 含义 | 保护 |
| ---- | ---- | ---- |
| `in_use` | 当前对象数;`ipc_addid()` 用它与 `limit`(msgmni/semmni/shmmni)比较,`ipc_rmid()` 递减 | `rwsem` 写者 |
| `seq` | 当前序列号;`ipc_idr_alloc()` 在 idr 回绕时递增,到 `ipcid_seq_max()` 归零 | `rwsem` 写者 |
| `rwsem` | 表级读写信号量:创建、删除、遍历(含 `/proc/sysvipc`)必持;读者用于 `IPC_INFO` 等只读快照 | — |
| `ipcs_idr` | idx → `kern_ipc_perm *`;读者在 RCU 读侧 `idr_find()` | 写者串行,读者 RCU |
| `max_idx` | 当前最大已分配 idx 的缓存,`ipc_get_maxidx()`(`ipc/util.h:152`)直接返回它;删除最大者时由 `ipc_search_maxidx()` 重算 | `rwsem` |
| `last_idx` | 上一次分配的 idx,"For wrap around detection":新 idx ≤ 它说明 `idr_alloc_cyclic` 回绕了 | `rwsem` 写者 |
| `next_id` | 仅 `CONFIG_CHECKPOINT_RESTORE`:下一次 `ipc_addid()` 强制使用的 id(由 `sem_next_id`/`msg_next_id`/`shm_next_id` sysctl 设置,`ipc/ipc_sysctl.c:152`),用一次即清 | `rwsem` 写者 |
| `key_ht` | key → `kern_ipc_perm *` 的 rhashtable,`automatic_shrinking = true` | 写者修改,RCU 查找 |

### 2.3 标识符编码:idx + seq

`ipc/util.h:20` 的注释给出位布局,宏定义在 `ipc/util.h:29`–`:33`:

```text
 默认(IPCMNI_SHIFT = 15,ipc_mni = 32768)
  31   30                        15 14                              0
  +----+---------------------------+-------------------------------+
  | 0  |        seq(16 位)         |            idx(15 位)         |  id = (seq << 15) + idx
  +----+---------------------------+-------------------------------+
        ipcid_to_seqx(id) = id >> 15   ipcid_to_idx(id) = id & 0x7fff
        seq 取值 0..65534(ipcid_seq_max() = INT_MAX >> 15 = 65535)

 ipcmni_extend 启动参数(IPCMNI_EXTEND_SHIFT = 24,ipc_mni = 16777216)
  +----+--------------+--------------------------------------------+
  | 0  | seq(7 位)    |                idx(24 位)                 |  id = (seq << 24) + idx
  +----+--------------+--------------------------------------------+
        seq 取值 0..126(ipcid_seq_max() = INT_MAX >> 24 = 127)
```

- `ipcid_to_idx()`/`ipcid_to_seqx()`/`ipcid_seq_max()`(`ipc/util.h:127`–`:129`)是解码三件套。`ipcid_seq_max()` 基于 `INT_MAX`,保证 `seq << shift` 不越过 `int` 符号位 —— `id` 是 `int`,负值会被系统调用层当作错误码。
- `ipc_mni`/`ipc_mni_shift`/`ipc_min_cycle` 在 `CONFIG_SYSVIPC_SYSCTL` 下是 `ipc/ipc_sysctl.c:72`–`:74` 的全局变量(可被启动参数改写),否则是 `ipc/util.h:45`–`:48` 的编译期常量。
- seq 的意义:idx 被 `ipc_rmid()` 释放后可被新对象复用,但新对象的 seq 不同;`ipc_checkid()`(`ipc/util.h:203`)比较 id 中的 seq 与对象的 `seq`,不等即判定"旧 id"。seq 只在 idr 回绕时递增(`ipc/util.c:239`–`:243`),所以增长得很慢;扩展模式下 seq 只有 7 位,这个"只在回绕时递增"的规则尤其重要。

### 2.4 `struct ipc_params` 与 `struct ipc_ops`

`ipc/util.h:86(struct ipc_params)`:`key`、`flg`(`msgflg`/`semflg`/`shmflg`)、union `u`(`size` 用于 shm,`nsems` 用于 sem)。`ipc/util.h:105(struct ipc_ops)` 三个回调,由三张 `static const struct ipc_ops` 表分别填充:

| 回调 | 时机 | msg / sem / shm 的实现 |
| ---- | ---- | ---- |
| `getnew(ns, params)` | 需要创建新对象时(持 `ids->rwsem` 写锁) | `newque` / `newary` / `newseg`(`ipc/msg.c:301`、`ipc/sem.c:605`、`ipc/shm.c:831`) |
| `associate(ipcp, flg)` | 键已存在且权限位通过后,LSM 钩子 | `security_msg_queue_associate` / `security_sem_associate` / `security_shm_associate` |
| `more_checks(ipcp, params)` | 键已存在时、权限检查之前的对象相关校验 | msg 无;`sem_more_checks`(nsems 不得大于已有值,`ipc/sem.c:591`);`shm_more_checks`(size 不得大于已有段,`ipc/shm.c:817`) |

### 2.5 uAPI 常量与两种 `ipc_perm`

`include/uapi/linux/ipc.h`:`IPC_PRIVATE = 0`(`:7`)、`IPC_CREAT = 01000`/`IPC_EXCL = 02000`/`IPC_NOWAIT = 04000`(`:25`–`:27`)、`IPC_RMID`/`IPC_SET`/`IPC_STAT`/`IPC_INFO` = 0/1/2/3(`:39`–`:42`)、`IPC_OLD = 0`/`IPC_64 = 0x0100`(`:48`/`:50`)。`struct ipc_perm`(`include/uapi/linux/ipc.h:10`)是 libc5 时代的旧结构(16 位 uid/gid),`struct ipc64_perm`(`include/uapi/asm-generic/ipcbuf.h:22`)是 `IPC_64` 版本(32 位 uid/gid、`unsigned short seq`、显式填充);两者之间由 `ipc64_perm_to_ipc_perm()`(`ipc/util.c:606`)转换,见 §4.14。

## 3. 核心流程

### 3.1 初始化与 `/proc/sysvipc/*`

```text
启动:
 pure_initcall(ipc_ns_init)             ipc/shm.c:148   shm_init_ns(&init_ipc_ns) → ipc_init_ids(&shm_ids)
 device_initcall(ipc_init)              ipc/util.c:90
  ├─ proc_mkdir("sysvipc", NULL)
  ├─ sem_init()      ipc/sem.c:268 → sem_init_ns(&init_ipc_ns)  ipc_init_ids(&sem_ids)
  │                                ipc_init_proc_interface("sysvipc/sem", …, IPC_SEM_IDS, sysvipc_sem_proc_show)   :271
  ├─ msg_init()      ipc/msg.c:1369 → msg_init_ns(&init_ipc_ns)  ipc_init_ids(&msg_ids)
  │                                ipc_init_proc_interface("sysvipc/msg", …, IPC_MSG_IDS, sysvipc_msg_proc_show)   :1373
  └─ shm_init()      ipc/shm.c:156 → ipc_init_proc_interface("sysvipc/shm", …, IPC_SHM_IDS, sysvipc_shm_proc_show)   :158
 device_initcall(ipc_sysctl_init)       ipc/ipc_sysctl.c:324  注册 kernel.{shmmax,shmall,shmmni,…,msgmni,auto_msgmni,msgmnb,sem}

新建 IPC 命名空间:copy_ipcs() ipc/namespace.c:111 → create_ipc_ns() :39
  └─ msg_init_ns / sem_init_ns / shm_init_ns   :84 / :88 / :89   各自再调一次 ipc_init_ids()
销毁命名空间:free_ipc_ns() :150 → sem_exit_ns/msg_exit_ns/shm_exit_ns → free_ipcs() :127 → idr_destroy + rhashtable_destroy
```

`ipc_init_ids()` 把 `in_use`/`seq` 清零、初始化 `rwsem`、`rhashtable_init(&ids->key_ht, &ipc_kht_params)`、`idr_init`、`max_idx = last_idx = -1`、`next_id = -1`。注意 shm 的 init 命名空间初始化被单独放在 `pure_initcall` 的 `ipc_ns_init()` 里,所以 `shm_init()` 只注册 proc 接口。`ipc_init()` 的 kernel-doc 提到"注册内存热插拔 notifier 以重算 msgmni"已是历史:当前函数体只有四行,`auto_msgmni` 的 sysctl 处理函数也只打印 "writing to auto_msgmni has no effect"(`ipc/ipc_sysctl.c:36(proc_ipc_auto_msgmni)`)。

`/proc/sysvipc/{msg,sem,shm}` 由同一个 `sysvipc_proc_ops`(`ipc/util.c:921`)提供:`open()` 用 `__seq_open_private()` 分配 `struct ipc_proc_iter`(`ipc/util.c:770`),记下打开者的 ipc 命名空间与 pid 命名空间(各取一份引用);`start()` 对 `ids->rwsem` 取读锁并保持到 `stop()`,位置 0 返回 `SEQ_START_TOKEN` 以输出表头,位置 n 返回 idr 索引 ≥ n−1 的第一个对象(持 RCU 读锁 + 对象锁);`show()` 调各类型自己的 `sysvipc_*_proc_show`;`release()` 归还两个命名空间引用。细节见 §4.13。

### 3.2 `ipcget` 决策树

```mermaid
flowchart TD
    A["msgget / semget / shmget<br/>ksys_*get(): 填 ipc_params,static const ipc_ops"] --> B["ipcget()  ipc/util.c:670"]
    B -->|"key == IPC_PRIVATE"| N["ipcget_new() :339<br/>down_write(rwsem) → ops->getnew() → up_write"]
    B -->|"key != IPC_PRIVATE"| P["ipcget_public() :397<br/>down_write(ids->rwsem)"]
    P --> F["ipc_findkey() :172<br/>rhashtable_lookup_fast() → rcu_read_lock() → ipc_lock_object()"]
    F -->|"NULL(key 未使用)"| C{"flg & IPC_CREAT ?"}
    C -->|否| E1["-ENOENT"]
    C -->|是| G["ops->getnew() → newque/newary/newseg<br/>→ ipc_addid()"]
    F -->|"找到,对象已加锁"| X{"IPC_CREAT|IPC_EXCL ?"}
    X -->|是| E2["-EEXIST"]
    X -->|否| M["ops->more_checks ?(ipcp, params)"]
    M -->|err| ER["返回 err"]
    M -->|"0"| K["ipc_check_perms() :365<br/>ipcperms() 失败 → -EACCES<br/>通过 → ops->associate() → 返回 ipcp->id"]
    E2 --> U["ipc_unlock(ipcp)"]
    ER --> U
    K --> U
    U --> UP["up_write(ids->rwsem)"]
    E1 --> UP
    G --> UP
```

要点:

1. 无论走哪条分支,`ipcget_public()` 都以**写者**身份拿 `ids->rwsem` —— 注释明言"读锁不可升级"(`ipc/util.c:405`–`:407`),因为查键失败后可能立即创建。
2. `ipc_findkey()` 返回时对象已被 `rcu_read_lock()` + `ipc_lock_object()` 锁住,因此"存在"分支的每个出口都必须 `ipc_unlock()`(=`ipc_unlock_object()`+`rcu_read_unlock()`,`ipc/util.h:223`);这就是 `ipcget_public()` 把 `-EEXIST`/`-EACCES`/成功都收口到同一处 unlock 的原因。
3. 创建路径 `ops->getnew()` → `ipc_addid()` 返回的对象同样处于加锁状态,由 `newque` 等在收尾时 `ipc_unlock_object()` + `rcu_read_unlock()`(`ipc/msg.c:181`),并返回 `msq->q_perm.id` 而不是 idx。

### 3.3 `*ctl` 公共路径

```text
msgctl(IPC_SET | IPC_RMID)                       ipc/msg.c:597(ksys_msgctl)
 ├─ IPC_SET: copy_msqid_from_user(&msqid64, buf, version)   /* version = IPC_64 或 ipc_parse_version() 的结果 */
 └─ msgctl_down(ns, id, cmd, &msqid64.msg_perm, qbytes)     ipc/msg.c:401
      ├─ down_write(&msg_ids(ns).rwsem); rcu_read_lock()
      ├─ ipcctl_obtain_check()                               ipc/util.c:719
      │    ipc_obtain_object_check() → audit_ipc_obj() → [IPC_SET: audit_ipc_set_perm()]
      │    euid==cuid || euid==uid || ns_capable(ns->user_ns, CAP_SYS_ADMIN) ? ipcp : -EPERM
      ├─ security_msg_queue_msgctl(&msq->q_perm, cmd)         ipc/msg.c:420
      ├─ ipc_lock_object(); IPC_SET: ipc_update_perm()  ipc/util.c:684   IPC_RMID: freeque() → ipc_rmid()
      └─ up_write(&ids->rwsem)
semctl_down / shmctl_down 同构:ipc/sem.c:1601、ipc/shm.c:978
```

与 `*get` 不同,`*ctl` 的 `IPC_STAT`/`IPC_INFO` 走的是无 `rwsem` 写锁的路径:`IPC_INFO` 在 `down_read()` 下读 `in_use` 与 `ipc_get_maxidx()`(`ipc/msg.c:498`–`:502`),`IPC_STAT` 用 `ipc_obtain_object_idr()` → `ipcperms()` → `ipc_lock_object()` → `ipc_valid_object()` 排除与 RMID 的竞争(`ipc/msg.c:528`–`:556`)。`ipcperms()` 在加锁**之前**调用,即以权限位的无锁快照为据;随后拷回的 `msg_perm` 字段则在锁内读取(`ipc/msg.c:562`)。

### 3.4 生命周期、锁层次与 RCU 读侧约束

`ipc/util.c:20` 文件头给出的锁方案是整个子系统的契约:

```text
rcu_read_lock()
  ├─ idr_find(idx) 得到 kern_ipc_perm(未加锁)
  ├─ 不要求原子性的只读操作(IPC_INFO)、审计、权限初检、分配 sem 的 undo 结构
  ├─ ipc_lock_object()                     ← 自旋锁,持锁期间不得睡眠
  │     ├─ 要求原子性的只读操作(IPC_STAT / MSG_STAT)
  │     └─ 数据更新:IPC_SET、IPC_RMID、semop / msgsnd / msgrcv / shmat / shmdt
  └─ ipc_unlock_object()
rcu_read_unlock()
ids->rwsem(写):创建、删除、遍历表;遍历 /proc/sysvipc 时取读锁
```

| 锁 / 机制 | 保护什么 | 典型持有者 | 顺序约束 |
| -------- | -------- | ------ | -------- |
| `ids->rwsem`(写) | 表成员关系:`ipcs_idr`、`key_ht`、`in_use`、`seq`、`max_idx`、`next_id` | `ipcget_public()`/`ipcget_new()`、`*ctl_down()`、`free_ipcs()` | 最外层;不得在持有 `ipcp->lock` 时再去获取 |
| `ids->rwsem`(读) | 遍历快照 | `/proc/sysvipc` 的 `start()`→`stop()`,`IPC_INFO` | 最外层 |
| RCU 读侧 | 对象内存的 validity:`refcount` 归零后由 `call_rcu()` 延迟释放,读者在宽限期内仍可安全解引用 | 任何查表路径 | 可包在 `rwsem` 之内(`msgctl_down`)或单独使用(`shm_lock`,`ipc/shm.c:191`) |
| `ipcp->lock` | 对象字段、`deleted` | 持锁者;可嵌在 `rwsem` 之内 | 最内层;`rcu_read_lock()` 之内 |
| `refcount` | 对象内存有几份使用者 | `ipc_addid()` 置 1(表的引用);`ipc_rcu_getref()` 给长期持有者(睡眠中的发送/接收者 `ipc/msg.c:909`、`shm_open()` `ipc/shm.c:496`) | 归零 → `call_rcu()` |

所以固定的顺序是 **`rwsem`(可选)→ `rcu_read_lock()` → `ipcp->lock`**。`ipc_idr_alloc()` 的注释(`ipc/util.c:213`–`:221`)说明了 RCU 读侧在**不加对象锁**的情况下允许做什么:"permission checks, audit calls, allocation of undo structures"都会在指针进入 idr 的瞬间开始无锁进行;因此对象必须在发布前完全初始化,失败时必须走完整拆除序列("set new->deleted, reduce refcount, call_rcu()")。`ipc_addid()` 的错误路径与 `newque` 的 `ipc_rcu_putref()`(`ipc/msg.c:177`)正是这条序列。

`deleted` 标志的作用:`ipc_rmid()` 在持有 `rwsem` 写锁与 `ipcp->lock` 的情况下把对象从 idr 和键表中摘除并置 `deleted = true`;一条不持 `rwsem` 的路径(例如 `do_msgsnd()`)可能已经在 RCU 读侧拿到了指针,等它自旋拿到 `ipcp->lock` 时对象已被标记,`ipc_valid_object()` 返回假 → `-EIDRM`(`ipc/msg.c:888`、`ipc/shm.c:207`)。睡眠中的发送者是更微妙的例子:它在睡眠前用 `ipc_rcu_getref()` 取了一份引用(`ipc/msg.c:909`),RMID 之后被唤醒,重新 `rcu_read_lock()` + `ipc_lock_object()`,先 `ipc_rcu_putref()` 归还自己的引用(`ipc/msg.c:921`),再以 `ipc_valid_object()` 识别出对象已被删除(`ipc/msg.c:923`)—— 正因为释放走 RCU,这期间指针始终有效。sem 有一条绕过 `ipcp->lock` 的快路径:`sem_lock()`(`ipc/sem.c:389`)在单信号量操作时只拿 `sem->lock`,文件头注释特别提到了这一点,细节见 03 篇。

### 3.5 与旧版本的差异

- `ipc_init_proc_interface()` 用 `kmalloc_obj(*iface)`(`include/linux/slab.h:1124`)分配私有结构;旧版(5.15)是显式 `kzalloc(sizeof(*iface), GFP_KERNEL)`(推测)。
- `sysvipc_proc_open()` 调的 `get_ipc_ns()`(`include/linux/ipc_namespace.h:140`)经 `ns_ref_inc()` 宏(`include/linux/ns_common.h:119`)操作嵌入的 `struct ns_common` 引用计数;旧版直接 `refcount_inc(&ns->ns.count)`(推测)。
- `ipc_idr_alloc()` 给 `idr_alloc_cyclic()` 的上界是动态的 `max(in_use*3/2, ipc_min_cycle)`(`ipc/util.c:226`),不再直接用 `ipc_mni`;`ipc_min_cycle` 默认是 `RADIX_TREE_MAP_SIZE`(64,`include/linux/radix-tree.h:64`),`ipcmni_extend` 下为 4096(`ipc/util.h:31`)。旧版上界直接是 `ipc_mni`(推测),在 1600 万的扩展模式下,循环分配会让 idx 很快飘到高位,`ipc_search_maxidx()`/`idr_get_next()` 的遍历开销随之上升(推测)。
- 序列号上限宏 `ipcid_seq_max()` 基于 `INT_MAX`(`ipc/util.h:129`),与 `ipc_idr_alloc()` 中 `>=` 的归零判断(`ipc/util.c:241`)配合;旧版宏名为 `IPCMNI_SEQ_MAX()` 且基于 `UINT_MAX`(推测)。

## 4. 关键代码走读

### 4.1 `ipc/util.c:90(ipc_init)` —— 建目录、初始化 init 命名空间、注册 proc 接口

```c
static int __init ipc_init(void)
{
	proc_mkdir("sysvipc", NULL);
	sem_init();
	msg_init();
	shm_init();

	return 0;
}
device_initcall(ipc_init);
```

`sem_init()`(`ipc/sem.c:268`)、`msg_init()`(`ipc/msg.c:1369`)各做两件事:`*_init_ns(&init_ipc_ns)` 与 `ipc_init_proc_interface("sysvipc/…", 表头, IPC_*_IDS, show)`;`shm_init()`(`ipc/shm.c:156`)只做后者,因为 `shm_init_ns(&init_ipc_ns)` 已由 `pure_initcall` 的 `ipc_ns_init()`(`ipc/shm.c:148`)完成。三张表的 `ipc_init_ids()` 因此在 init 命名空间里各被执行一次,之后每新建一个 IPC 命名空间再各执行一次(`ipc/namespace.c:84`–`:89`)。

### 4.2 `ipc/util.c:115(ipc_init_ids)` —— 一张表的初值

```c
void ipc_init_ids(struct ipc_ids *ids)
{
	ids->in_use = 0;
	ids->seq = 0;
	init_rwsem(&ids->rwsem);
	rhashtable_init(&ids->key_ht, &ipc_kht_params);
	idr_init(&ids->ipcs_idr);
	ids->max_idx = -1;
	ids->last_idx = -1;
#ifdef CONFIG_CHECKPOINT_RESTORE
	ids->next_id = -1;
#endif
}
```

`ipc_kht_params`(`ipc/util.c:101`)用 `offsetof(struct kern_ipc_perm, khtnode)` 作节点偏移、`key` 字段作哈希键(`key_len = sizeof_field(...)`),并打开 `automatic_shrinking`;键表与 idr 是两套并行的索引,`ipc_addid()` 同时插入、`ipc_rmid()` 同时删除,一致性靠 `ids->rwsem` 写者保证。`max_idx = -1` 是"空表"的约定,`ipc_get_maxidx()` 与 `ipc_search_maxidx()` 都以 −1 表示没有对象。

### 4.3 `ipc/util.c:172(ipc_findkey)` —— 键 → 对象(加锁返回)

```c
static struct kern_ipc_perm *ipc_findkey(struct ipc_ids *ids, key_t key)
{
	struct kern_ipc_perm *ipcp;

	ipcp = rhashtable_lookup_fast(&ids->key_ht, &key,
					      ipc_kht_params);
	if (!ipcp)
		return NULL;

	rcu_read_lock();
	ipc_lock_object(ipcp);
	return ipcp;
}
```

`rhashtable_lookup_fast()` 内部自己进出 RCU 读侧(`include/linux/rhashtable.h:709`–`:711`),返回的指针在调用者持有 `ids->rwsem` 写锁的前提下是稳定的:能把它摘掉的 `ipc_rmid()` 同样需要写锁。随后显式 `rcu_read_lock()` 再加自旋锁,是为了与 `ipc_unlock()` 的 `rcu_read_unlock()` 配对,并遵守 §3.4 的锁顺序。`IPC_PRIVATE` 的对象从不进入键表(`ipc_addid()`,`ipc/util.c:308`),而 `ipcget()` 也从不把 `IPC_PRIVATE` 送进 `ipcget_public()`,所以这里不需要特判。

### 4.4 `ipc/util.c:202(ipc_idr_alloc)` —— 分配 idx、维护 seq、发布指针

```c
	if (next_id < 0) { /* !CHECKPOINT_RESTORE or next_id is unset */
		int max_idx;

		max_idx = max(ids->in_use*3/2, ipc_min_cycle);
		max_idx = min(max_idx, ipc_mni);
		/* allocate the idx, with a NULL struct kern_ipc_perm */
		idx = idr_alloc_cyclic(&ids->ipcs_idr, NULL, 0, max_idx,
					GFP_NOWAIT);

		if (idx >= 0) {
			/* Now calculate the sequence number and set the pointer for real. */
			if (idx <= ids->last_idx) {
				ids->seq++;
				if (ids->seq >= ipcid_seq_max())
					ids->seq = 0;
			}
			ids->last_idx = idx;

			new->seq = ids->seq;
			/* no need for smp_wmb(), this is done inside idr_replace,
			 * as part of rcu_assign_pointer */
			idr_replace(&ids->ipcs_idr, new, idx);
		}
	} else {
		new->seq = ipcid_to_seqx(next_id);
		idx = idr_alloc(&ids->ipcs_idr, new, ipcid_to_idx(next_id),
				ipc_mni, GFP_NOWAIT);
	}
	if (idx >= 0)
		new->id = (new->seq << ipcmni_seq_shift()) + idx;
```

分三步理解:

1. **占位**:`idr_alloc_cyclic()`(`lib/idr.c:119`)从上次的 `idr_next` 开始找空闲 idx,到 `end` 再回绕到 0,满了返回 `-ENOSPC`。上界 `max_idx` 随 `in_use` 增长(留 50% 余量)、至少 `ipc_min_cycle`、至多 `ipc_mni` —— idx 因此始终集中在一个远小于 `ipc_mni` 的窗口里(推测:目的是让扩展模式下 idr 树的层数、`ipc_search_maxidx()` 的探测次数与 `/proc/sysvipc` 的 `idr_get_next()` 都不随 1600 万的 `ipc_mni` 增长)。先以 `NULL` 占位是为了让"算 seq"和"发布对象"在同一个 `rwsem` 写临界区内完成。`GFP_NOWAIT` 可行是因为调用者 `ipc_addid()` 已 `idr_preload(GFP_KERNEL)` 预分配了节点(`lib/radix-tree.c:1469`)。
2. **seq**:`idx <= ids->last_idx` 说明发生了回绕,此时才递增 `ids->seq`(注释 `ipc/util.c:198`–`:200`:为了节省序列号空间);`>= ipcid_seq_max()` 时归零。
3. **发布**:`new->seq` 先写,再 `idr_replace()`(`lib/idr.c:292`)以 `rcu_assign_pointer()` 发布指针,保证 RCU 读者看到指针时一定能看到 `seq`(无锁读 `seq` 的地方是 `ipc_checkid()`)。`new->id` 在发布**之后**才写,所以读 `id` 必须持 `ipcp->lock`(如 `ipc_check_perms()` 返回 `ipcp->id`、`sysvipc_*_proc_show()` 打印它)。

`CONFIG_CHECKPOINT_RESTORE` 分支用 `next_id` 指定 idx 与 seq(`ipc/sysctl` 的 `*_next_id`),直接 `idr_alloc()` 发布;`next_id` 在函数开头被读出并清为 −1(`ipc/util.c:206`–`:209`)。

### 4.5 `ipc/util.c:278(ipc_addid)` —— 插入表并返回加锁对象

```c
	refcount_set(&new->refcount, 1);        /* 1) so that ipc_rcu_putref works */
	if (ids->in_use >= limit)
		return -ENOSPC;
	idr_preload(GFP_KERNEL);               /* 可睡眠,必须在拿锁之前 */
	spin_lock_init(&new->lock);
	rcu_read_lock();
	spin_lock(&new->lock);                 /* 返回时对象处于加锁状态 */
	current_euid_egid(&euid, &egid);
	new->cuid = new->uid = euid;
	new->gid = new->cgid = egid;
	new->deleted = false;
	idx = ipc_idr_alloc(ids, new);
	idr_preload_end();
	if (idx >= 0 && new->key != IPC_PRIVATE) {
		err = rhashtable_insert_fast(&ids->key_ht, &new->khtnode,
					     ipc_kht_params);
		if (err < 0) {
			idr_remove(&ids->ipcs_idr, idx);   /* 回滚 idr 占位 */
			idx = err;
		}
	}
	if (idx < 0) {
		new->deleted = true;
		spin_unlock(&new->lock);
		rcu_read_unlock();
		return idx;                     /* 调用方须 ipc_rcu_putref() */
	}
	ids->in_use++;
	if (idx > ids->max_idx)
		ids->max_idx = idx;
```

- `refcount = 1` 是**表**对该对象的引用;`ipc_rmid()` 不减它,由各类型的销毁函数(`freeque()`/`freeary()`/`shm_destroy()`)在 `ipc_rmid()` 之后 `ipc_rcu_putref()`(`ipc/msg.c:283`–`:295`)。
- `limit` 来自命名空间的 `msg_ctlmni`/`sc_semmni`/`shm_ctlmni`,被 `ipc_mni` 钳位;满了返回 `-ENOSPC`。
- `current_euid_egid()`(`include/linux/cred.h:412`)取当前 cred 的 euid/egid,创建者与属主在此刻相同;`IPC_SET` 只能改 `uid`/`gid`,`cuid`/`cgid` 终身不变。
- 键表插入失败时回滚 idr,并把对象置 `deleted`、解锁后返回错误 —— 与 §3.4 引用的"完整拆除序列"一致,调用方用 `ipc_rcu_putref(&msq->q_perm, msg_rcu_free)`(`ipc/msg.c:177`)释放。
- 返回值是 **idx**,不是 id;调用方(`newque`,`ipc/msg.c:174`–`:184`)收尾时解锁并返回 `msq->q_perm.id`。

### 4.6 `ipc/util.c:397(ipcget_public)` —— 查键或创建的决策核心

```c
	down_write(&ids->rwsem);
	ipcp = ipc_findkey(ids, params->key);
	if (ipcp == NULL) {
		/* key not used */
		if (!(flg & IPC_CREAT))
			err = -ENOENT;
		else
			err = ops->getnew(ns, params);
	} else {
		/* ipc object has been locked by ipc_findkey() */
		if (flg & IPC_CREAT && flg & IPC_EXCL)
			err = -EEXIST;
		else {
			err = 0;
			if (ops->more_checks)
				err = ops->more_checks(ipcp, params);
			if (!err)
				/* ipc_check_perms returns the IPC id on success */
				err = ipc_check_perms(ns, ipcp, ops, params);
		}
		ipc_unlock(ipcp);
	}
	up_write(&ids->rwsem);
	return err;
```

`ipc_check_perms()`(`ipc/util.c:365`)先调 `ipcperms()`,失败返回 `-EACCES`;再调 LSM 的 `ops->associate()`,通过则返回 `ipcp->id`。四种 flag 组合的结果:无 `IPC_CREAT` 且键不存在 → `-ENOENT`;`IPC_CREAT` 且键不存在 → 创建;`IPC_CREAT|IPC_EXCL` 且键存在 → `-EEXIST`;其余 → `more_checks` + 权限。`IPC_EXCL` 单独出现(无 `IPC_CREAT`)没有任何效果。`ipcget_new()`(`ipc/util.c:339`)是 `IPC_PRIVATE` 的直通版:同样 `down_write()` 后直接 `ops->getnew()`,因为私有对象永远不冲突。

### 4.7 `ipc/util.c:553(ipcperms)` —— owner/group/other + CAP_IPC_OWNER + LSM

```c
int ipcperms(struct ipc_namespace *ns, struct kern_ipc_perm *ipcp, short flag)
{
	kuid_t euid = current_euid();
	int requested_mode, granted_mode;

	audit_ipc_obj(ipcp);
	requested_mode = (flag >> 6) | (flag >> 3) | flag;
	granted_mode = ipcp->mode;
	if (uid_eq(euid, ipcp->cuid) ||
	    uid_eq(euid, ipcp->uid))
		granted_mode >>= 6;
	else if (in_group_p(ipcp->cgid) || in_group_p(ipcp->gid))
		granted_mode >>= 3;
	/* is there some bit set in requested_mode but not in granted_mode? */
	if ((requested_mode & ~granted_mode & 0007) &&
	    !ns_capable(ns->user_ns, CAP_IPC_OWNER))
		return -1;

	return security_ipc_permission(ipcp, flag);
}
```

- `flag` 用 `S_IRWXUGO` 形式表示(`ipc/msg.c:546` 传 `S_IRUGO`,`ipc/msg.c:884` 传 `S_IWUGO`),`(flag >> 6) | (flag >> 3) | flag` 把三个三元组折叠成低 3 位,之后按身份选用 `mode` 的哪一组。
- 身份判定:owner 是 euid 等于 `cuid` **或** `uid`(创建者即使被改掉属主也保留 owner 权限);group 用 `in_group_p()`(`kernel/groups.c:227`),它比较 `cred->fsgid` 与补充组 `group_info`,匹配 `cgid` 或 `gid`;其余按 other,`granted_mode` 不移位。`mode` 的高位(如 `SHM_DEST`)不参与判定。
- 缺少任一位时,只要在 **IPC 命名空间所属的** user namespace 里拥有 `CAP_IPC_OWNER`(`ns_capable()`,`kernel/capability.c:360`)即放行;普通文件语义里的 `CAP_DAC_OVERRIDE` 在这里不起作用。
- 最后交给 LSM:`security_ipc_permission()`(`security/security.c:3376`)可无条件拒绝(SELinux/Smack)。返回 0 表示允许。

### 4.8 `ipc/util.c:497(ipc_rmid)` —— 摘除两套索引、标记 deleted、重算 max_idx

```c
void ipc_rmid(struct ipc_ids *ids, struct kern_ipc_perm *ipcp)
{
	int idx = ipcid_to_idx(ipcp->id);

	WARN_ON_ONCE(idr_remove(&ids->ipcs_idr, idx) != ipcp);
	ipc_kht_remove(ids, ipcp);
	ids->in_use--;
	ipcp->deleted = true;

	if (unlikely(idx == ids->max_idx)) {
		idx = ids->max_idx-1;
		if (idx >= 0)
			idx = ipc_search_maxidx(ids, idx);
		ids->max_idx = idx;
	}
}
```

调用者必须同时持有 `ids->rwsem` 写锁与 `ipcp->lock`(kernel-doc)。`ipc_kht_remove()`(`ipc/util.c:447`)仅当 `key != IPC_PRIVATE` 时调 `rhashtable_remove_fast()`,并对失败 `WARN_ON_ONCE`。只有删掉的是当前最大 idx 时才重新搜索:`ipc_search_maxidx()`(`ipc/util.c:467`)从 `ilog2(limit+1)` 位开始逐位探测:以 `(retval | 1<<i) − 1` 为起点调 `idr_get_next()`(它返回索引 ≥ 起点的第一个存在项),找到就把该位置 1 —— 这是对 idr 的二分查找,复杂度 O(log ipc_mni)。`ipc_get_maxidx()` 平时直接返回缓存的 `max_idx`,`IPC_INFO` 用它告诉 `ipcs(1)` 应扫描到哪个索引(`ipc/msg.c:515`)。

同一文件里的 `ipc_set_key_private()`(`ipc/util.c:522`)只摘键表、把 `key` 改成 `IPC_PRIVATE`,不动 idr:`do_shm_rmid()`(`ipc/shm.c:133`)对仍有进程附着的段这样做,使它不能再被 `shmget()` 按键找到,但已附着的进程仍可用 id 操作,直到最后一个 `shmdt()` 才真正销毁(04 篇)。

### 4.9 `ipc/util.c:528(ipc_rcu_getref)` —— 引用计数的 get/put

```c
bool ipc_rcu_getref(struct kern_ipc_perm *ptr)
{
	return refcount_inc_not_zero(&ptr->refcount);
}

void ipc_rcu_putref(struct kern_ipc_perm *ptr,
			void (*func)(struct rcu_head *head))
{
	if (!refcount_dec_and_test(&ptr->refcount))
		return;

	call_rcu(&ptr->rcu, func);
}
```

`ipc/util.h:163`–`:171` 的注释给出契约:对象从引用计数 1 开始;`getref` 增加,`putref` 减到 0 的那一次安排 RCU 销毁;调用者自己保证加锁。`refcount_inc_not_zero()`(`include/linux/refcount.h:333`)在计数已为 0 时失败 —— 这用来识别"对象已在拆除中":`do_msgsnd()` 在睡眠前 `getref`(`ipc/msg.c:909`),失败即返回 `-EIDRM`,成功则保证自己醒来之前内存不会被释放,醒来后先 `ipc_rcu_putref()`(`ipc/msg.c:921`)再检查 `ipc_valid_object()`;`shm_open()` 则 `WARN_ON(!ipc_rcu_getref())`(`ipc/shm.c:496`)。由于真正的释放要等 RCU 宽限期(`call_rcu()`),即使拿到指针后才发现计数为 0,解引用仍然安全。`ipc_rcu_putref()` 按约定在 `ipcp->lock` 下调用,最终释放函数(`msg_rcu_free()`/`sem_rcu_free()`/`shm_rcu_free()`)在宽限期后的 RCU 回调上下文中运行,只能 `kfree()`/`kvfree()`,不能睡眠。持有引用的有:表本身(自 `ipc_addid()`)、睡眠中的发送/接收者(`ipc/msg.c:909`/`:921`)、`shm_open()`/`shm_close()`(`ipc/shm.c:496`/`:519`)。

### 4.10 `ipc/util.c:626(ipc_obtain_object_idr)` —— 按 id 查对象的两版与 `ipc_checkid`

```c
struct kern_ipc_perm *ipc_obtain_object_idr(struct ipc_ids *ids, int id)
{
	struct kern_ipc_perm *out;
	int idx = ipcid_to_idx(id);

	out = idr_find(&ids->ipcs_idr, idx);
	if (!out)
		return ERR_PTR(-EINVAL);

	return out;
}

struct kern_ipc_perm *ipc_obtain_object_check(struct ipc_ids *ids, int id)
{
	struct kern_ipc_perm *out = ipc_obtain_object_idr(ids, id);

	if (IS_ERR(out))
		goto out;

	if (ipc_checkid(out, id))
		return ERR_PTR(-EINVAL);
out:
	return out;
}
```

两者都要求在 RCU 读侧调用,返回时**不加锁**。区别只有一点:`_idr` 版只按 idx 查,忽略 seq;`_check` 版额外用 `ipc_checkid()`(`ipc/util.h:203`,`ipcid_to_seqx(id) != ipcp->seq`)核对序列号,不匹配返回 `-EINVAL`。选用规则:

- 持有 `rwsem` 写锁的路径(`*ctl_down()` → `ipcctl_obtain_check()`)用 `_check`:不可能有并发 RMID,seq 不匹配就是"旧 id",返回 `-EINVAL`。
- 不持 `rwsem` 的路径(`msq_obtain_object()` `ipc/msg.c:104`、`sem_obtain_object()` `ipc/sem.c:478`、`shm_lock()` `ipc/shm.c:191`)用 `_idr`:查到后再加锁,加锁后用 `ipc_valid_object()` 判断是否在自旋等锁期间被 `ipc_rmid()` 删掉,是则 `-EIDRM`(EIDRM = "Identifier removed",`ipc/shm.c:207`–`:213` 的注释完整描述了这个竞争)。

### 4.11 `ipc/util.c:719(ipcctl_obtain_check)` —— `*ctl_down` 的取对象 + 审计 + 属主检查

```c
	ipcp = ipc_obtain_object_check(ids, id);
	if (IS_ERR(ipcp)) {
		err = PTR_ERR(ipcp);
		goto err;
	}

	audit_ipc_obj(ipcp);
	if (cmd == IPC_SET)
		audit_ipc_set_perm(extra_perm, perm->uid,
				   perm->gid, perm->mode);

	euid = current_euid();
	if (uid_eq(euid, ipcp->cuid) || uid_eq(euid, ipcp->uid)  ||
	    ns_capable(ns->user_ns, CAP_SYS_ADMIN))
		return ipcp; /* successful lookup */
err:
	return ERR_PTR(err);
```

kernel-doc 要求"同时持有 rwsem 与 rcu 读锁"(`ipc/util.c:717`),三个调用者 `semctl_down()`/`shmctl_down()`/`msgctl_down()` 都遵守。它**不**拿 `ipcp->lock`:返回的对象未加锁,调用者只对 `IPC_SET`/`IPC_RMID` 再 `ipc_lock_object()`(`ipc/msg.c:426`、`:440`),`IPC_STAT` 等由各自的 `*ctl_stat()` 走 §3.3 的无写锁路径。审计点:`audit_ipc_obj()` 记录对象本身,`IPC_SET` 再记 `audit_ipc_set_perm(qbytes, uid, gid, mode)` —— `extra_perm` 对消息队列就是 `msg_qbytes`(`ipc/msg.c:411`),其他两类传 0。权限规则比 `ipcperms()` 严:只有创建者、当前属主、或在 ns 的 user namespace 里持有 `CAP_SYS_ADMIN` 的任务才能改权限/删除,没有 group/other 分支,`CAP_IPC_OWNER` 也不够。LSM 的 `security_*_msgctl()` 钩子由调用者紧接着调用(`ipc/msg.c:420`);`msg_qbytes` 超过 `msg_ctlmnb` 时还需要 `CAP_SYS_RESOURCE`(`ipc/msg.c:434`)。

### 4.12 `ipc/util.c:684(ipc_update_perm)` —— `IPC_SET` 只改 uid/gid 与低 9 位

```c
int ipc_update_perm(struct ipc64_perm *in, struct kern_ipc_perm *out)
{
	kuid_t uid = make_kuid(current_user_ns(), in->uid);
	kgid_t gid = make_kgid(current_user_ns(), in->gid);
	if (!uid_valid(uid) || !gid_valid(gid))
		return -EINVAL;

	out->uid = uid;
	out->gid = gid;
	out->mode = (out->mode & ~S_IRWXUGO)
		| (in->mode & S_IRWXUGO);

	return 0;
}
```

用户给出的 uid/gid 按**当前任务的** user namespace 解释(`make_kuid()`),映射不到合法 kuid/kgid 则 `-EINVAL`。`mode` 只取用户值的 `S_IRWXUGO`(0777)部分,高位标志原样保留 —— 对 shm 这意味着 `SHM_DEST`/`SHM_LOCKED`(`ipc/shm.c:81`–`:82`)不会被 `shmctl(IPC_SET)` 抹掉。`cuid`/`cgid` 不可修改。调用者持 `ipcp->lock`(`ipc/msg.c:440`–`:441`);权限变严后消息队列还要用 `expunge_all()`/`ss_wakeup()` 叫醒可能不再合格的睡眠者(`ipc/msg.c:452`–`:457`),这类对象级后续处理归 02/03/04 篇。

### 4.13 `ipc/util.c:835(sysvipc_proc_start)` —— seq_file 会话:读锁 + 表头/对象

```c
	ids = &iter->ns->ids[iface->ids];

	/*
	 * Take the lock - this will be released by the corresponding
	 * call to stop().
	 */
	down_read(&ids->rwsem);

	/* pos < 0 is invalid */
	if (*pos < 0)
		return NULL;

	/* pos == 0 means header */
	if (*pos == 0)
		return SEQ_START_TOKEN;

	/* Otherwise return the correct ipc structure */
	return sysvipc_find_ipc(ids, pos);
```

`sysvipc_find_ipc()`(`ipc/util.c:797`)把位置换算成 idr 索引(`*pos - 1`),`idr_get_next()` 返回 ≥ 该索引的第一个对象(自动跳过空洞),然后 `rcu_read_lock()` + `ipc_lock_object()` 把它锁住,并把 `*pos` 改写为 `tmpidx + 1`,这样 `sysvipc_proc_next()`(`ipc/util.c:816`)解锁上一个、`(*pos)++` 后再调它就能续读。位置 0 是表头(`SEQ_START_TOKEN`,`include/linux/seq_file.h:294`),由 `sysvipc_proc_show()`(`ipc/util.c:877`)输出 `iface->header`;其他位置转给各类型的 `sysvipc_*_proc_show()`。`sysvipc_proc_stop()`(`ipc/util.c:861`)负责解锁当前对象并 `up_read()` —— 读锁覆盖整个 `read()` 系统调用期间的 start→show→next→stop 循环,所以一次 `read()` 看到的是一致快照。

`sysvipc_proc_open()`(`ipc/util.c:897`)用 `__seq_open_private()`(`fs/seq_file.c:630`)分配 `struct ipc_proc_iter`,记录 `iface = pde_data(inode)`、`ns = get_ipc_ns(current->nsproxy->ipc_ns)`、`pid_ns = get_pid_ns(task_active_pid_ns(current))`;`ipc_seq_pid_ns()`(`ipc/util.c:776`)把后者交给 `sysvipc_msg_proc_show()`(`ipc/msg.c:1341`)等,用 `pid_nr_ns()` 把 lspid/lrpid 换算成**读取者所在 pid 命名空间**的编号。`sysvipc_proc_release()`(`ipc/util.c:912`)归还两份引用并 `seq_release_private()`。文件由 `ipc_init_proc_interface()` 以 `S_IRUGO` 创建(`ipc/util.c:152`–`:156`),`PROC_ENTRY_PERMANENT`(`ipc/util.c:922`)表示 pde 永不释放。

### 4.14 `ipc/util.c:587(kernel_to_ipc64_perm)` —— 内核权限头 → 用户态两种结构,以及 `ipc_parse_version`

```c
void kernel_to_ipc64_perm(struct kern_ipc_perm *in, struct ipc64_perm *out)
{
	out->key	= in->key;
	out->uid	= from_kuid_munged(current_user_ns(), in->uid);
	out->gid	= from_kgid_munged(current_user_ns(), in->gid);
	out->cuid	= from_kuid_munged(current_user_ns(), in->cuid);
	out->cgid	= from_kgid_munged(current_user_ns(), in->cgid);
	out->mode	= in->mode;
	out->seq	= in->seq;
}
```

uid/gid 用 `from_kuid_munged()` 换算到当前任务的 user namespace,映射不到的返回 overflowuid(65534,`include/linux/highuid.h:41`)而不是报错;`seq` 也原样导出,`ipcs(1)` 显示的 id 就是 `seq << shift | idx`。反方向 `ipc64_perm_to_ipc_perm()`(`ipc/util.c:606`)把 32 位值写进旧版 16 位字段,用 `SET_UID()`(`include/linux/highuid.h:70` → `__convert_uid()`,`:56`)在放不下时同样写 overflowuid。`ipc_parse_version()`(`ipc/util.c:757`)只在 `CONFIG_ARCH_WANT_IPC_PARSE_VERSION`(`arch/Kconfig:624`,x86 等架构 `select`,`arch/x86/Kconfig:14`)下编译:`*cmd & IPC_64` 为真则清掉该位并返回 `IPC_64`,否则返回 `IPC_OLD`;它服务于 x86 的 `old_msgctl(2)`(`ipc/msg.c:646`–`:656`)这类把版本位折在 `cmd` 里的老入口,新入口 `msgctl(2)` 直接传 `IPC_64`(`ipc/msg.c:640`–`:643`)。compat 版 `compat_ipc_parse_version()`(`ipc/util.h:275`)与 `ipc(2)` 多路复用 `ksys_ipc()`(`ipc/syscall.c:20`)见 06 篇。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_SYSVIPC` | `init/Kconfig:475` | 编译 `util.o msgutil.o msg.o sem.o shm.o syscall.o`(`ipc/Makefile:7`);关闭时 `*_init_ns`/`*_exit_ns` 变为空桩(`ipc/util.h:72`–`:79`) |
| `CONFIG_SYSVIPC_SYSCTL` | `init/Kconfig:490` | `ipc_mni`/`ipc_mni_shift`/`ipc_min_cycle` 变为全局变量(`ipc/util.h:35`–`:41`),否则是编译期常量(`:45`–`:48`);编译 `ipc_sysctl.o`(`ipc/Makefile:8`),注册 `kernel.*` 的 IPC sysctl(`ipc/ipc_sysctl.c:324`),其中 `shmmni`/`msgmni` 的上界绑到 `ipc_mni`(`ipc/ipc_sysctl.c:98`、`:125`),`sem` 的 `semmni` 由 `sem_check_semmni()`(`ipc/util.h:248`)钳位到 `[0, ipc_mni]` |
| `CONFIG_SYSVIPC_COMPAT` | `init/Kconfig:496` | 编译 `compat.o`(`ipc/Makefile:6`);配合 `CONFIG_COMPAT`,`ipc/util.h:259` 的 `struct compat_ipc_perm` 与 `compat_ipc_parse_version()`(`ipc/util.h:275`)供 32 位用户态使用 |
| `CONFIG_IPC_NS` | `init/Kconfig:1443` | 编译 `namespace.o`(`ipc/Makefile:10`);关闭时 `get_ipc_ns()`/`put_ipc_ns()` 是空实现(`include/linux/ipc_namespace.h:178`) |
| `CONFIG_CHECKPOINT_RESTORE` | `init/Kconfig:1483` | `struct ipc_ids` 多出 `next_id`(`include/linux/ipc_namespace.h:26`),`ipc_idr_alloc()` 走 `next_id` 分支(`ipc/util.c:253`),多出 `sem_next_id`/`msg_next_id`/`shm_next_id` 三个 sysctl(`ipc/ipc_sysctl.c:152`–`:180`),对持有 `CAP_CHECKPOINT_RESTORE` 的任务开放为 0666(`ipc/ipc_sysctl.c:206`) |
| `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` | `arch/Kconfig:624` | 编译 `ipc_parse_version()`(`ipc/util.c:746`);由 x86(`arch/x86/Kconfig:14`)、arm、mips、powerpc、s390、sparc、sh、m68k、alpha、microblaze、xtensa 选择 |
| `CONFIG_PROC_FS` | `ipc/util.c:129`、`:769` | 没有 proc 时 `ipc_init_proc_interface()` 变成空宏(`ipc/util.h:120`) |

### 5.2 启动参数 `ipcmni_extend`

`Documentation/admin-guide/kernel-parameters.txt:2721`:`ipcmni_extend [KNL,EARLY]`,把 SysV IPC 标识符上限从 32768 扩到 16777216。实现在 `ipc/ipc_sysctl.c:326(ipc_mni_extend)`,以 `early_param("ipcmni_extend", …)`(`ipc/ipc_sysctl.c:334`)注册,只做三件赋值:`ipc_mni = IPCMNI_EXTEND`、`ipc_mni_shift = IPCMNI_EXTEND_SHIFT`、`ipc_min_cycle = IPCMNI_EXTEND_MIN_CYCLE`,然后 `pr_info("IPCMNI extended to %d.\n", …)`。因为该文件只在 `CONFIG_SYSVIPC_SYSCTL` 下编译(`ipc/Makefile:8`),没有这个选项时参数无效。代价是 id 位布局从"15 位 idx + 16 位 seq"变成"24 位 idx + 7 位 seq"(§2.3),seq 的取值空间从 65535 个缩到 127 个,索引被复用后旧 id 碰巧仍能命中的概率随之升高。

### 5.3 `/proc/sysvipc/*`

`Documentation/filesystems/proc.rst:792` 列出的 `sysvipc` 目录由 `ipc_init()` 创建,三个文件 `msg`/`sem`/`shm` 分别绑定 `IPC_MSG_IDS`/`IPC_SEM_IDS`/`IPC_SHM_IDS`(`ipc/msg.c:1373`、`ipc/sem.c:271`、`ipc/shm.c:158`),权限 0444,列格式见各自的表头字符串(消息队列:key msqid perms cbytes qnum lspid lrpid uid gid cuid cgid stime rtime ctime)。读取语义见 §4.13:每个对象在自身锁下输出一行,整次 `read()` 持 `ids->rwsem` 读锁;pid 列按读取者的 pid 命名空间显示。`ipcs(1)` 不带参数时的列表即读这三个文件,`ipcs -i <id>` 则改走 `*ctl(IPC_STAT)`(util-linux 行为,推测)。

### 5.4 sysctl

`kernel.shmmax`/`shmall`/`shmmni`/`shm_rmid_forced`/`msgmax`/`msgmni`/`auto_msgmni`/`msgmnb`/`sem`(以及 `*_next_id`)的定义在 `ipc/ipc_sysctl.c:76`–`:181`,sysctl 处理函数直接改写 `struct ipc_namespace` 里的限额字段,`ipc_addid()` 的 `limit` 就取自这些字段(如 `ns->msg_ctlmni`,`ipc/msg.c:175`);这些值只在创建时起作用,已存在对象的配额不会被追溯修改。每个 IPC 命名空间各有一份表(`setup_ipc_sysctls()`,`ipc/ipc_sysctl.c:245`),细节归 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

## 6. 与其他模块的交互

### 6.1 调用方:三类对象与系统调用层

| 调用方 | 用到的通用层接口 | 说明 |
| ------ | ---------------- | ---- |
| `ksys_msgget()`/`newque()`/`msgctl_down()`/`freeque()`/`msgctl_stat()` 等(`ipc/msg.c`) | `ipcget()`、`ipc_addid()`、`ipc_rmid()`、`ipcctl_obtain_check()`、`ipc_update_perm()`、`ipc_obtain_object_*()`、`ipcperms()`、`ipc_lock_object()`、`ipc_valid_object()`、`ipc_rcu_getref/putref()`、`ipc_update_pid()` | 02 篇 |
| `ksys_semget()`/`newary()`/`semctl_down()`/`sem_lock()` 等(`ipc/sem.c`) | 同上,外加 `ipc_assert_locked_object()`(`ipc/util.h:218`) | 03 篇 |
| `ksys_shmget()`/`newseg()`/`shmctl_down()`/`shm_lock()`/`do_shm_rmid()` 等(`ipc/shm.c`) | 同上,外加 `ipc_set_key_private()` | 04 篇 |
| `copy_ipcs()`/`create_ipc_ns()`/`free_ipcs()`(`ipc/namespace.c`) | `ipc_init_ids()`、`ipc_lock_object()`;销毁时 `idr_destroy()` + `rhashtable_destroy()` | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) |
| `ksys_ipc()`(`ipc/syscall.c:20`)与 `ipc/compat.c` | 经 `ksys_*get/ctl()` 间接使用 | 06 篇 |

系统调用如何进入 `ksys_*get()`:x86 的 `SYSCALL_DEFINE2(msgget, …)`(`ipc/msg.c:315`)直接调用,老式 `ipc(2)` 多路复用经 `ksys_ipc()` 转发;`SYSCALL_DEFINEx` 的展开与参数编组见 [../syscall/10-syscall.md](../syscall/10-syscall.md)。

### 6.2 依赖的基础设施

| 模块 | 通用层用到的接口 | 相关文档 |
| ---- | ---------------- | -------- |
| idr / radix tree | `idr_alloc_cyclic()`/`idr_alloc()`/`idr_replace()`/`idr_remove()`/`idr_find()`/`idr_get_next()`/`idr_preload()`(`lib/idr.c`、`include/linux/idr.h:113`) | — |
| rhashtable | `rhashtable_init()`、`rhashtable_lookup_fast()`(`include/linux/rhashtable.h:703`)、`rhashtable_insert_fast()`(`:880`)、`rhashtable_remove_fast()`(`:1170`) | — |
| RCU | `rcu_read_lock()`/`call_rcu()`;对象内嵌 `struct rcu_head` | [../sync/20-rcu.md](../sync/20-rcu.md) |
| refcount | `refcount_set()`/`refcount_inc_not_zero()`/`refcount_dec_and_test()` | [../sync/54-atomic-barrier.md](../sync/54-atomic-barrier.md) |
| rwsem / spinlock | `down_write()`/`down_read()`/`up_read()`;`spin_lock()`;`assert_spin_locked()` | [../sync/19-lock.md](../sync/19-lock.md)、[../sync/51-rwlock-rwsem.md](../sync/51-rwlock-rwsem.md) |
| 凭证与 capability | `current_euid()`、`current_euid_egid()`(`include/linux/cred.h:412`)、`ns_capable()`(`kernel/capability.c:360`)、`CAP_IPC_OWNER`/`CAP_SYS_ADMIN`、`in_group_p()`(`kernel/groups.c:227`)、`from_kuid_munged()`/`make_kuid()` | [../process/61-cred.md](../process/61-cred.md) |
| 审计 | `audit_ipc_obj()`(`include/linux/audit.h:453`)、`audit_ipc_set_perm()`(`:463`) | — |
| LSM | `security_ipc_permission()`(`security/security.c:3376`)、`security_*_associate()`、`security_*_msgctl()` | — |
| proc / seq_file | `proc_mkdir()`、`proc_create_data()`(`fs/proc/generic.c:592`)、`__seq_open_private()`(`fs/seq_file.c:630`)、`seq_release_private()`(`:620`) | [../fs/14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md) |
| pid | `ipc_update_pid()`(`ipc/util.h:185`)的 `get_pid()`/`put_pid()`;`get_pid_ns()`、`pid_nr_ns()` | [../process/04-process.md](../process/04-process.md) |
| 命名空间 | `get_ipc_ns()`/`put_ipc_ns()`(`include/linux/ipc_namespace.h:140`)、`current->nsproxy->ipc_ns`、`task_active_pid_ns()` | [../process/59-namespace.md](../process/59-namespace.md) |

### 6.3 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | IPC 整体架构 |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | 通用层:ipc_ids、标识符、权限与 RCU 生命周期(本篇) |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | SysV 消息队列 |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | SysV 信号量 |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | SysV 共享内存 |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | POSIX 消息队列 |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、sysctl、`ipc(2)` 多路复用与 compat |

## 7. 参考资料

- `ipc/util.c:20` 文件头注释:SysV IPC 锁方案与 `ids->rwsem` 的使用规则。
- `ipc/util.h:20` 注释:标识符位布局;`ipc/util.h:163` 注释:RCU 引用计数契约。
- `Documentation/filesystems/proc.rst`:`/proc/sysvipc` 条目(`Documentation/filesystems/proc.rst:792`)。
- `Documentation/admin-guide/kernel-parameters.txt`:`ipcmni_extend`(`Documentation/admin-guide/kernel-parameters.txt:2721`)。
- `Documentation/admin-guide/sysctl/kernel.rst`:`shmmax`/`shmall`/`shmmni`/`msgmax`/`msgmni`/`auto_msgmni`/`msgmnb`/`sem` 的语义(06 篇展开)。
- `Documentation/RCU/listRCU.rst`、`Documentation/RCU/RTFP.txt`:RCU 基础与 "what RCU readers may do"。
- man-pages:`msgget(2)`、`semget(2)`、`shmget(2)`、`msgctl(2)`、`ipc(2)`、`ipcs(1)`、`ipcrm(1)`、`svipc(7)`。
- 相邻文档:[../sync/20-rcu.md](../sync/20-rcu.md)、[../sync/19-lock.md](../sync/19-lock.md)、[../process/61-cred.md](../process/61-cred.md)、[../process/59-namespace.md](../process/59-namespace.md)、[../fs/14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)、[../syscall/10-syscall.md](../syscall/10-syscall.md)。
