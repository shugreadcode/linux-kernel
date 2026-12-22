# 02 System V 消息队列:msgget/msgsnd/msgrcv/msgctl

> **对应源码**:`ipc/msg.c`、`ipc/msgutil.c`、`include/linux/msg.h`、`include/uapi/linux/msg.h`、`ipc/util.c`
> **内核版本**:v7.3.9

## 1. 概述

System V 消息队列(message queue,消息队列)是内核托管的一条**带类型的消息链表**:发送者用 `msgsnd(2)` 把「`long mtype` + 任意字节正文」追加到队尾,接收者用 `msgrcv(2)` 按**类型**(任意 / 等于 / 不等于 / 小于等于)从队列里**摘走**第一条匹配的消息 —— 它是数据报语义,而不是管道那样的字节流;`msgget(2)` 创建或打开队列并返回 msqid,`msgctl(2)` 负责取状态、改权限/容量与删除。在 IPC 子系统中,对象查找(idr + key 哈希表)、权限检查、序列号与 RCU 生命周期全部复用 `ipc/util.c` 的通用层(见 [01-ipc-common.md](./01-ipc-common.md));本篇只讲 `ipc/msg.c` 里消息队列自己的部分:队列结构 `struct msg_queue`、消息的分段存储 `struct msg_msg`(`ipc/msgutil.c`,同时被 POSIX mqueue 复用)、阻塞发送/接收的两条等待链表与「直接投递」(pipelined send,流水线发送)优化,以及 `msgctl` 的 old/compat 变体。四个系统调用的入口都在 `ipc/msg.c`:`ipc/msg.c:315(SYSCALL_DEFINE2)`(msgget)、`ipc/msg.c:971(SYSCALL_DEFINE4)`(msgsnd)、`ipc/msg.c:1270(SYSCALL_DEFINE5)`(msgrcv)、`ipc/msg.c:640(SYSCALL_DEFINE3)`(msgctl);`ipc(2)` 多路复用与 compat 版本最终都汇入同一组 `ksys_*` 函数。

本文结构:§2 讲 `msg_queue`、`msg_msg`/`msg_msgseg`、等待者结构、uAPI 结构与命名空间级限制;§3 按创建、发送、接收、等待/唤醒、控制、删除六条线展开,并给出 pipelined 投递与等待状态的图示;§4 逐段走读 14 个关键函数;§5 列出 Kconfig、sysctl 与 `/proc/sysvipc/msg`;§6 讲与通用层、调度器、LSM、POSIX mqueue、命名空间的交互并给出本系列索引。

```text
msgget(key, msgflg)          ipc/msg.c:315 → ksys_msgget() :298 → ipcget()  ipc/util.c:670(01 篇) → newque() :144
msgsnd(msqid, msgp, msgsz, msgflg)  :971 → ksys_msgsnd() :961 → do_msgsnd() :848(load_msg ipc/msgutil.c:93)
      ├─ 队列满: ss_add() :193 → schedule() → ss_del() :206,信号则 -ERESTARTNOHAND
      └─ pipelined_send() :816:有等待的接收者就直接交付,否则挂到 q_messages
msgrcv(msqid, msgp, msgsz, msgtyp, msgflg)  :1270 → ksys_msgrcv() :1264 → do_msgrcv() :1098
      ├─ convert_mode() :1002 → find_msg() :1074(testmsg :794)
      └─ 队列空: 挂 q_receivers → schedule() → READ_ONCE(r_msg) 无锁返回;命中则 do_msg_fill() :1026
msgctl(msqid, cmd, buf)      :640 → ksys_msgctl() :597 → msgctl_stat() :518 / msgctl_info() :477
      └─ IPC_SET / IPC_RMID → msgctl_down() :401 → freeque() :273
```

## 2. 关键数据结构

### 2.1 `struct msg_queue`(`ipc/msg.c:49`)

每个存在的队列一个,`newque()` 用 `kmalloc_obj()` 分配,RCU 回调 `msg_rcu_free()`(`ipc/msg.c:128`)释放。所有字段的读写都在 `q_perm.lock`(spinlock)之下;`IPC_SET`、`IPC_RMID` 还要持有 `msg_ids(ns).rwsem` 写锁。

| 字段 | 含义 | 定义位置 |
| --- | --- | --- |
| `q_perm` | 通用 IPC 权限/标识头:`lock`、`deleted`、`id`、`key`、`uid/gid/cuid/cgid`、`mode`、`seq`、`security`、`khtnode`、`rcu`、`refcount`(01 篇) | `ipc/msg.c:50(q_perm)`、`include/linux/ipc.h:12(struct kern_ipc_perm)` |
| `q_stime` / `q_rtime` / `q_ctime` | 最近一次 msgsnd / msgrcv / 变更(创建、IPC_SET)的时间,`ktime_get_real_seconds()`,经 `IPC_STAT` 原样拷回 | `ipc/msg.c:51(q_stime)`、`ipc/msg.c:52(q_rtime)`、`ipc/msg.c:53(q_ctime)` |
| `q_cbytes` | 队列中所有消息**正文**字节之和:入队时 `+= msgsz`,摘走时 `-= m_ts`;pipelined 直接交付的消息不经过这里 | `ipc/msg.c:54(q_cbytes)` |
| `q_qnum` | 队列中消息条数 | `ipc/msg.c:55(q_qnum)` |
| `q_qbytes` | 队列容量上限(字节):新建时取 `ns->msg_ctlmnb`,`IPC_SET` 可改,超过 `msg_ctlmnb` 需 `CAP_SYS_RESOURCE` | `ipc/msg.c:56(q_qbytes)` |
| `q_lspid` / `q_lrpid` | 最近发送者 / 接收者的 `struct pid`,经 `ipc_update_pid()` 持引用,`freeque()` 置 NULL | `ipc/msg.c:57(q_lspid)`、`ipc/msg.c:58(q_lrpid)`、`ipc/util.h:185(ipc_update_pid)` |
| `q_messages` | 已入队消息的链表头,节点是 `struct msg_msg.m_list`,`list_add_tail()` 保证 FIFO | `ipc/msg.c:60(q_messages)` |
| `q_receivers` | 正在等待消息的接收者(`struct msg_receiver.r_list`),节点在睡眠任务自己的内核栈上 | `ipc/msg.c:61(q_receivers)` |
| `q_senders` | 因队列满而阻塞的发送者(`struct msg_sender.list`),同样在栈上 | `ipc/msg.c:62(q_senders)` |

三条链表的分工是理解本篇的关键:`q_messages` 是队列的"内容";`q_receivers`/`q_senders` 是睡眠在 `do_msgrcv()`/`do_msgsnd()` 里的任务留在栈上的"占位符",任务醒来后自己把自己摘下来(`list_del`/`ss_del()`),唤醒者不负责摘除 —— 例外是 `pipelined_send()` 摘走被选中的接收者,以及 `ss_wakeup(kill=true)` 把 `list.next` 置 NULL 让发送者不必再碰即将释放的队列。

### 2.2 `struct msg_msg` 与分段链 `struct msg_msgseg`

| 结构 | 字段 | 含义 | 定义位置 |
| --- | --- | --- | --- |
| `struct msg_msg` | `m_list` | 挂到 `q_messages` 的节点 | `include/linux/msg.h:10(m_list)` |
| | `m_type` | 用户给出的消息类型(必须 ≥ 1),接收时用于匹配 | `include/linux/msg.h:11(m_type)` |
| | `m_ts` | 正文字节数(不含头部) | `include/linux/msg.h:12(m_ts)` |
| | `next` | 正文超过一页时指向第一段 `msg_msgseg` | `include/linux/msg.h:13(next)` |
| | `security` | LSM blob,`load_msg()` 末尾由 `security_msg_msg_alloc()` 分配 | `include/linux/msg.h:14(security)` |
| `struct msg_msgseg` | `next` | 下一段;紧跟结构体之后的内存就是该段数据 | `ipc/msgutil.c:34(struct msg_msgseg)` |

一条消息 = 一个 `msg_msg` 头 + 0..N 段,**每段不超过一页**,所以内核不需要高阶连续页就能存下 `msg_ctlmax`(可被 sysctl 调到 `INT_MAX`)以内的任意消息:

```text
struct msg_queue(kmalloc_obj, GFP_KERNEL_ACCOUNT)
  q_messages ──► msg_msg #1 ──► msg_msg #2 ──► ... ──► 回到 q_messages      FIFO
                   │ m_type = 7
                   │ m_ts   = 12000
                   │ next ──────────────────┐
                   │ [正文前 DATALEN_MSG 字节 = PAGE_SIZE - sizeof(msg_msg)]
                   ▼                        ▼
             msg_msgseg #1            msg_msgseg #2
               │ next ─────────────►  │ next = NULL
               │ [DATALEN_SEG 字节 = PAGE_SIZE - sizeof(msg_msgseg)]
               (每段 kmalloc 一页以内)
```

四个函数围绕这条链工作:`alloc_msg()`(`ipc/msgutil.c:54`)按 `min(len, DATALEN_MSG)`(`ipc/msgutil.c:39(DATALEN_MSG)`)决定头部后面跟多少数据,其余按 `DATALEN_SEG`(`ipc/msgutil.c:40(DATALEN_SEG)`)切段;`load_msg()`(`ipc/msgutil.c:93`)逐段 `copy_from_user`;`store_msg()`(`ipc/msgutil.c:159`)逐段 `copy_to_user`;`free_msg()`(`ipc/msgutil.c:178`)先 `security_msg_msg_free()` 再逐段 `kfree`。`DATALEN_MSG`/`DATALEN_SEG` 的定义在 `ipc/msgutil.c` 而不是头文件里,是因为 `struct msg_msgseg` 只在这个编译单元可见,外界只知道 `next` 指针。

### 2.3 等待者:`struct msg_receiver` / `struct msg_sender`

| 结构 | 字段 | 含义 | 定义位置 |
| --- | --- | --- | --- |
| `struct msg_receiver` | `r_list` | 挂到 `q_receivers` | `ipc/msg.c:77(r_list)` |
| | `r_tsk` | 睡眠的接收任务;投递时用它做 LSM 检查与 `wake_q_add()` | `ipc/msg.c:78(r_tsk)` |
| | `r_mode` / `r_msgtype` | `convert_mode()` 算出的匹配模式(`SEARCH_*`)与已取绝对值的 `msgtyp`;`pipelined_send()` 用它们调 `testmsg()` | `ipc/msg.c:80(r_mode)`、`ipc/msg.c:81(r_msgtype)` |
| | `r_maxsize` | 接收缓冲区大小,`MSG_NOERROR` 时为 `INT_MAX`;投递时若 `r_maxsize < m_ts` 则以 `-E2BIG` 唤醒 | `ipc/msg.c:82(r_maxsize)` |
| | `r_msg` | **交付槽**:发送者 / `expunge_all()` 用 `smp_store_release()` 写入 `msg_msg *` 或 `ERR_PTR`,接收者用 `READ_ONCE()` + `smp_acquire__after_ctrl_dep()` 读取,醒来后可以不拿锁直接返回 | `ipc/msg.c:84(r_msg)` |
| `struct msg_sender` | `list` / `tsk` / `msgsz` | 挂到 `q_senders`;`msgsz` 供 `ss_wakeup()` 判断唤醒后放不放得下 | `ipc/msg.c:89(list)`、`ipc/msg.c:90(tsk)`、`ipc/msg.c:91(msgsz)` |

`SEARCH_ANY`/`SEARCH_EQUAL`/`SEARCH_NOTEQUAL`/`SEARCH_LESSEQUAL`/`SEARCH_NUMBER`(`ipc/msg.c:94(SEARCH_ANY)` … `ipc/msg.c:98(SEARCH_NUMBER)`)是 `testmsg()` 的五种匹配模式,由 `convert_mode()` 从 `msgtyp` 与 `MSG_EXCEPT`/`MSG_COPY` 推出(§3.3)。`ipc/msg.c:66(MSG_BARRIER)` 处的注释说明了 `r_msg` 的屏障方案与 `ipc/mqueue.c:78(MQ_BARRIER)` 同源:唤醒方在锁内用 `smp_store_release()` 写 `r_msg` 并把目标任务放入 wake_q,真正的唤醒推迟到释锁后的 `wake_up_q()`;被唤醒方 `READ_ONCE()` 之后 `smp_acquire__after_ctrl_dep()`,看到指针就一定能看到消息内容。

### 2.4 uAPI 结构、命令与标志

| 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `struct msgbuf` | 用户态消息缓冲:`__kernel_long_t mtype` + `char mtext[1]`;`msgsz` 只计 `mtext`,对应内核的 `m_ts` | `include/uapi/linux/msg.h:38(struct msgbuf)` |
| `struct msqid_ds` | 旧式(IPC_OLD)状态结构:时间戳为 `__kernel_old_time_t`,`msg_cbytes/qnum/qbytes` 为 `unsigned short`,超出部分放进 `msg_lcbytes`/`msg_lqbytes`;`msg_first`/`msg_last` 已废弃 | `include/uapi/linux/msg.h:18(struct msqid_ds)` |
| `struct msqid64_ds` | 新式(IPC_64)状态结构:`unsigned long` 的 `msg_cbytes/qnum/qbytes`,32 位平台额外带 `*_high` 字段凑成 64 位时间戳 | `include/uapi/asm-generic/msgbuf.h:26(struct msqid64_ds)` |
| `struct msginfo` | `IPC_INFO`/`MSG_INFO` 的输出:`msgpool/msgmap/msgmax/msgmnb/msgmni/msgssz/msgtql/msgseg` | `include/uapi/linux/msg.h:44(struct msginfo)` |
| `MSG_NOERROR` | 消息比缓冲区大时截断而不是 `-E2BIG` | `include/uapi/linux/msg.h:13(MSG_NOERROR)` |
| `MSG_EXCEPT` | 取第一条类型 **不等于** `msgtyp` 的消息(`msgtyp > 0`) | `include/uapi/linux/msg.h:14(MSG_EXCEPT)` |
| `MSG_COPY` | 不摘走地复制队列中第 `msgtyp` 条消息(0 起),必须配 `IPC_NOWAIT`、不能配 `MSG_EXCEPT`;依赖 `CONFIG_CHECKPOINT_RESTORE`,否则 `-ENOSYS` | `include/uapi/linux/msg.h:15(MSG_COPY)` |
| `MSG_STAT` / `MSG_INFO` / `MSG_STAT_ANY` | Linux 扩展命令:`MSG_STAT` 把 `msqid` 当作 idr **索引**取状态并返回完整 id;`MSG_STAT_ANY` 免权限检查;`MSG_INFO` 返回实时计数 | `include/uapi/linux/msg.h:8(MSG_STAT)`、`include/uapi/linux/msg.h:10(MSG_STAT_ANY)` |
| `IPC_RMID`/`IPC_SET`/`IPC_STAT`/`IPC_INFO`、`IPC_CREAT`/`IPC_EXCL`/`IPC_NOWAIT`/`IPC_PRIVATE`、`IPC_OLD`/`IPC_64` | 通用命令、`msgget` 标志与结构版本位,01 篇 | `include/uapi/linux/ipc.h:39(IPC_RMID)`、`include/uapi/linux/ipc.h:25(IPC_CREAT)`、`include/uapi/linux/ipc.h:50(IPC_64)` |

### 2.5 命名空间级限制与计数器

| 字段(`struct ipc_namespace`) | 含义 | 初值 / sysctl | 定义位置 |
| --- | --- | --- | --- |
| `msg_ctlmax` | 单条消息正文上限:`do_msgsnd()` 入口检查 `msgsz > msg_ctlmax → -EINVAL`;`prepare_copy()` 也用它截断 | `MSGMAX` = 8192(`include/uapi/linux/msg.h:78(MSGMAX)`)/ `kernel.msgmax` | `include/linux/ipc_namespace.h:37(msg_ctlmax)` |
| `msg_ctlmnb` | 新建队列的默认 `q_qbytes`;`IPC_SET` 把 `q_qbytes` 改到它之上需 `CAP_SYS_RESOURCE` | `MSGMNB` = 16384(`include/uapi/linux/msg.h:79(MSGMNB)`)/ `kernel.msgmnb` | `include/linux/ipc_namespace.h:38(msg_ctlmnb)` |
| `msg_ctlmni` | 本命名空间最多的队列数,作为 `ipc_addid()` 的 `limit`,超过则 `-ENOSPC` | `MSGMNI` = 32000(`include/uapi/linux/msg.h:77(MSGMNI)`)/ `kernel.msgmni` | `include/linux/ipc_namespace.h:39(msg_ctlmni)` |
| `percpu_msg_bytes` / `percpu_msg_hdrs` | 全命名空间消息正文字节总数 / 消息头总数(per-CPU 计数器),只供 `MSG_INFO` 汇报(`msgtql`/`msgmap`),不参与限额 | `msg_init_ns()` 初始化为 0 | `include/linux/ipc_namespace.h:40(percpu_msg_bytes)`、`include/linux/ipc_namespace.h:41(percpu_msg_hdrs)` |

## 3. 核心流程

### 3.1 创建:`msgget` → `ipcget` → `newque`

```text
SYSCALL_DEFINE2(msgget)  ipc/msg.c:315 → ksys_msgget()  ipc/msg.c:298
   msg_ops = { .getnew = newque, .associate = security_msg_queue_associate }   (没有 more_checks)
   └─ ipcget(ns, &msg_ids(ns), &msg_ops, &params)            ipc/util.c:670(01 篇)
        key == IPC_PRIVATE → ipcget_new():down_write(rwsem) → ops->getnew()
        否则 ipcget_public():ipc_findkey()
              命中:IPC_CREAT|IPC_EXCL → -EEXIST;否则 ipc_check_perms():ipcperms + associate,返回 ipcp->id
              未命中:有 IPC_CREAT → ops->getnew(),否则 -ENOENT
              └─ newque()  ipc/msg.c:144:kmalloc_obj + security_msg_queue_alloc + 字段初始化(q_qbytes = msg_ctlmnb)
                   → ipc_addid(..., ns->msg_ctlmni)(in_use ≥ msg_ctlmni → -ENOSPC)→ 解锁 → 返回 q_perm.id
```

`struct ipc_ops`(`ipc/util.h:105(struct ipc_ops)`)是通用层给三种 SysV 对象留的三个钩子,消息队列只用了两个:创建(`getnew`)与"打开已存在队列"时的 LSM 审批(`associate`);`more_checks` 为空指针,`ipcget_public()` 用 `if (ops->more_checks)` 判空后跳过(`ipc/util.c:397(ipcget_public)`)。`newque()` 被调用时持有 `msg_ids.rwsem` 写锁;成功路径上 `ipc_addid()` 已经持有了 `q_perm.lock` 与 RCU 读锁,所以由 `newque()` 自己解锁退出。`ipc_addid()` 返回的是 idr 索引,`newque()` 返回的却是 `msq->q_perm.id`(序列号与索引的组合,01 篇)。

### 3.2 发送:`do_msgsnd`

```mermaid
flowchart TD
    A["ksys_msgsnd():get_user(mtype) → do_msgsnd():msgsz ≤ msg_ctlmax,mtype ≥ 1 → load_msg() 分段拷贝"]
    A --> D["rcu_read_lock + msq_obtain_object_check + ipc_lock_object"]
    D --> E{"ipcperms(S_IWUGO)、ipc_valid_object、LSM msgsnd 全部通过?"}
    E -- 否 --> X1["-EACCES / -EIDRM / LSM 错误码"]
    E -- 是 --> F{"msg_fits_inqueue()?不成立且 IPC_NOWAIT → -EAGAIN"}
    F -- 否,阻塞 --> H["ss_add():TASK_INTERRUPTIBLE,挂 q_senders<br/>ipc_rcu_getref → 解锁 → schedule()"]
    H --> I["醒来:重新加锁,ipc_rcu_putref,ss_del()<br/>signal_pending → -ERESTARTNOHAND"]
    I --> E
    F -- 是 --> J["更新 q_lspid / q_stime"]
    J --> K{"pipelined_send():q_receivers 有匹配且 LSM 放行的接收者?"}
    K -- 有,且 r_maxsize 不小于 m_ts --> L["r_msg = msg(smp_store_release),wake_q_add<br/>消息不进 q_messages,不计 q_cbytes/q_qnum"]
    K -- 无,或匹配者放不下(它被以 -E2BIG 唤醒) --> N["list_add_tail(q_messages),q_cbytes += msgsz,q_qnum++,percpu 计数"]
    L --> O["ipc_unlock_object → wake_up_q → rcu_read_unlock,msg = NULL"]
    N --> O
```

要点:

- **先拷贝再查队列**:`load_msg()` 在 `rcu_read_lock()` 之前完成,持锁期间不做用户态访问。
- **每次循环都重新检查**:权限(`ipcperms(S_IWUGO)`,`CAP_IPC_OWNER` 可越过模式位,01 篇)、`ipc_valid_object()`(`ipc/util.h:237(ipc_valid_object)`,即 `!deleted`)、LSM `msg_queue_msgsnd`,然后才是容量。容量判断对"接收者正在等"的情形同样生效:放不下的消息即使有人等也会阻塞或 `-EAGAIN`。
- **睡眠前后**:`ss_add()`(`ipc/msg.c:193`)在持锁时把状态置为 `TASK_INTERRUPTIBLE` 并挂链;`ipc_rcu_getref()` 失败说明队列已被拆到引用归零,直接 `-EIDRM`。醒来后先 `ipc_rcu_putref()`,再看 `deleted`、`ss_del()`,有信号则 `-ERESTARTNOHAND`(`include/linux/errno.h:16(ERESTARTNOHAND)`:没有信号处理函数时由系统调用出口重启,否则变 `-EINTR`,见 [58-signal.md](../process/58-signal.md))。被唤醒不代表放得下,循环回到权限检查重新走一遍。
- **交付**:`ipc/msg.c:936` 起更新 `q_lspid`(取 `task_tgid`)与 `q_stime`,然后 `pipelined_send()`;返回 0 时消息才真正入队并更新 `q_cbytes`/`q_qnum`/percpu 计数(`ipc/msg.c:941(list_add_tail)`)。

### 3.3 接收:`do_msgrcv`

类型匹配由 `convert_mode()`(`ipc/msg.c:1002`)与 `testmsg()`(`ipc/msg.c:794`)共同决定:

| 用户参数 | mode | `testmsg()` 规则 | `find_msg()` 行为 |
| --- | --- | --- | --- |
| `msgflg & MSG_COPY` | `SEARCH_NUMBER` | 恒真 | 返回队列中第 `msgtyp` 条(0 起)通过 LSM 的消息,**不摘走** |
| `msgtyp == 0` | `SEARCH_ANY` | 恒真 | 第一条 |
| `msgtyp > 0`,无 `MSG_EXCEPT` | `SEARCH_EQUAL` | `m_type == msgtyp` | 第一条该类型(同类型 FIFO) |
| `msgtyp > 0`,有 `MSG_EXCEPT` | `SEARCH_NOTEQUAL` | `m_type != msgtyp` | 第一条非该类型 |
| `msgtyp < 0` | `SEARCH_LESSEQUAL`(`msgtyp` 取反,`LONG_MIN` → `LONG_MAX`) | `m_type <= -msgtyp` | 整条链表中**类型最小**的那条(同类型取先入者);遇 `m_type == 1` 提前返回 |

```text
do_msgrcv(msqid, buf, bufsz, msgtyp, msgflg, msg_handler)        ipc/msg.c:1098
  msqid/bufsz 检查 → MSG_COPY 时 prepare_copy() 预分配副本 → convert_mode()
  rcu_read_lock + msq_obtain_object_check
  loop:
    ipcperms(S_IRUGO) → ipc_lock_object → ipc_valid_object → find_msg()
    命中:bufsz < m_ts 且无 MSG_NOERROR → -E2BIG(消息留在队列)
         MSG_COPY → copy_msg(msg, copy),返回副本,队列不变
         否则 list_del、q_qnum--、q_rtime/q_lrpid、q_cbytes -= m_ts、percpu 计数、ss_wakeup(false)
    未命中:IPC_NOWAIT → -ENOMSG
         否则 msr_d 挂 q_receivers,r_msg = -EAGAIN,TASK_INTERRUPTIBLE,解锁,rcu_read_unlock,schedule()
         醒来:rcu_read_lock,READ_ONCE(r_msg) ≠ -EAGAIN → acquire 屏障 → 不加锁返回(无锁接收)
               否则加锁再读一次;仍 -EAGAIN → list_del,signal_pending → -ERESTARTNOHAND,解锁后 loop
  msg_handler(buf, msg, bufsz) = do_msg_fill():put_user(mtype) + store_msg(mtext, min(bufsz, m_ts))
  free_msg(msg) → 返回实际拷贝的字节数
```

`-E2BIG` 的语义按 SUS:**消息留在队列里**,下一个缓冲区够大的接收者仍能取到。`MSG_COPY` 的 `msgtyp` 是序号而不是类型,`prepare_copy()`(`ipc/msg.c:1045`)用 `load_msg()` 从用户缓冲区预先分配一份同样分段结构的副本(`m_ts = bufsz`),`copy_msg()`(`ipc/msgutil.c:127`)要求 `src->m_ts <= dst->m_ts`,否则 `-EINVAL` —— 所以 `MSG_COPY` 遇到放不下的消息给的是 `-EINVAL` 而不是 `-E2BIG`。

### 3.4 pipelined 投递与等待/唤醒

发送者持锁发现 `q_receivers` 里有匹配的接收者时,消息**绕过队列**直接交到对方栈上的 `r_msg`,这就是 pipelined send;接收者醒来只需一次 `READ_ONCE()` 就能拿着消息返回,连 `q_perm.lock` 都不用拿。整条时序如下:

```mermaid
sequenceDiagram
    participant R as 接收者 do_msgrcv
    participant L as q_perm.lock
    participant S as 发送者 do_msgsnd
    participant F as freeque / IPC_SET
    R->>L: lock
    R->>R: find_msg 未命中,msr_d 挂 q_receivers,r_msg=-EAGAIN,set TASK_INTERRUPTIBLE
    R->>L: unlock + rcu_read_unlock
    Note over R: schedule() 睡眠
    S->>L: lock(权限、容量检查通过)
    S->>R: pipelined_send():testmsg + LSM(用 r_tsk),r_maxsize 不够则 r_msg=-E2BIG
    S->>R: 否则更新 q_rtime/q_lrpid,wake_q_add(r_tsk),r_msg=msg(smp_store_release)
    S->>L: unlock
    S->>R: wake_up_q() → wake_up_process
    R->>R: rcu_read_lock,READ_ONCE(r_msg) ≠ -EAGAIN → smp_acquire__after_ctrl_dep → 直接返回
    F->>L: lock
    F->>R: expunge_all(-EIDRM 或 -EAGAIN):r_msg=ERR_PTR,wake_q_add_safe
    F->>S: ss_wakeup(kill=true 或 false):放不下的发送者移到队尾,其余 wake_q_add
    F->>L: unlock,wake_up_q
```

谁在什么时机叫醒谁,汇总如下:

| 事件 | 接收者(`q_receivers`) | 发送者(`q_senders`) |
| --- | --- | --- |
| `do_msgsnd` 入队 / 交付 | `pipelined_send()`(`ipc/msg.c:816`):第一个匹配者拿到消息或 `-E2BIG`,并从链表摘除 | 不动 |
| `do_msgrcv` 摘走消息 | 不动 | `ss_wakeup(kill=false)`(`ipc/msg.c:212`):从头遍历,放不下的移到队尾,放得下的 `wake_q_add`;回到第一个放不下者即停 |
| `msgctl_down(IPC_SET)` | `expunge_all(-EAGAIN)`:全部唤醒重试(权限可能变严) | `ss_wakeup(false)`:容量可能变大 |
| `freeque(IPC_RMID)` / 命名空间销毁 | `expunge_all(-EIDRM)` | `ss_wakeup(kill=true)`:全部唤醒,`list.next = NULL` 让 `ss_del()` 不再碰链表 |
| 信号 | 自己在循环里检测 `signal_pending` → `-ERESTARTNOHAND` | 同左 |

```mermaid
stateDiagram-v2
    state "运行:持 q_perm.lock 做权限/容量/匹配检查" as RUN
    state "睡眠:TASK_INTERRUPTIBLE,节点在 q_senders 或 q_receivers" as SLEEP
    state "完成:消息入队/交付,或拿到消息/错误码" as DONE
    [*] --> RUN
    RUN --> SLEEP: 队列满且无 IPC_NOWAIT(发送)/ 队列空且无 IPC_NOWAIT(接收)
    SLEEP --> DONE: 对端写入 r_msg 或 -E2BIG/-EIDRM/-EAGAIN 错误码,接收者无锁返回
    SLEEP --> RUN: wake_up_q() 后 schedule() 返回,重新加锁重查
    RUN --> DONE: 条件满足
    RUN --> [*]: -EAGAIN / -ENOMSG / -EIDRM / -ERESTARTNOHAND
```

**为什么发送者要持引用而接收者不用**:`schedule()` 之前两者都 `rcu_read_unlock()`,睡眠期间不再是 RCU 读者;一个不持引用的睡眠任务在醒来、重新 `rcu_read_lock()` 之前,队列可能已被 `freeque()` 拆到引用归零并经 `call_rcu()` 释放。发送者醒来后第一件事就是拿 `msq->q_perm.lock`,所以睡眠前用 `ipc_rcu_getref()`(`ipc/util.c:528`)把 `kfree` 推迟到自己 `ipc_rcu_putref()` 之后。接收者则利用 `r_msg` 的写入顺序(注释 `ipc/msg.c:1200` 起):`freeque()` 总是先 `expunge_all(-EIDRM)` 改写 `r_msg`、最后才 `ipc_rcu_putref()`;接收者先 `rcu_read_lock()` 再读 `r_msg`,若读到的仍是 `-EAGAIN`,说明 `freeque()` 尚未走到释放那一步,而它此刻已在 RCU 读侧,之后的 `call_rcu()` 必须等它退出 —— 于是"不持引用"也安全。读到的不是 `-EAGAIN` 时,消息或错误码已经在自己栈上,根本不需要再碰 `msq`。

### 3.5 控制:`msgctl` 的四类命令

| cmd | 处理函数 | 查找 / 锁 | 说明 |
| --- | --- | --- | --- |
| `IPC_STAT` | `msgctl_stat()`(`ipc/msg.c:518`) | `msq_obtain_object_check()` + `ipcperms(S_IRUGO)`,持 `q_perm.lock` 填充 | 返回 0,数据经 `copy_msqid_to_user()`(`ipc/msg.c:320`)按 `version` 拷回 |
| `MSG_STAT` / `MSG_STAT_ANY` | 同上 | `msq_obtain_object()` 把 `msqid` 当索引;`MSG_STAT_ANY` 只 `audit_ipc_obj()` 不查权限 | 返回值是完整 `q_perm.id`(含序列号),供 `ipcs` 逐个枚举 |
| `IPC_INFO` / `MSG_INFO` | `msgctl_info()`(`ipc/msg.c:477`) | `down_read(rwsem)` 读 `in_use`/`max_idx` | 填 `struct msginfo`;`MSG_INFO` 额外给 `msgpool=in_use`、`msgmap`/`msgtql`=percpu 求和;返回 `max_idx`(空表返回 0) |
| `IPC_SET` | `msgctl_down()`(`ipc/msg.c:401`) | `down_write(rwsem)` + `ipcctl_obtain_check()`(owner 或 `CAP_SYS_ADMIN`)+ `q_perm.lock` | 只改 `uid/gid/mode` 与 `q_qbytes`;调大 `q_qbytes` 超过 `msg_ctlmnb` 需 `capable(CAP_SYS_RESOURCE)`;随后 `expunge_all(-EAGAIN)` + `ss_wakeup(false)` |
| `IPC_RMID` | 同上 | 同上 | `ipc_lock_object()` 后调 `freeque()`:**立即**删除并释放全部消息,等待者全部以 `-EIDRM` 唤醒 —— 与共享内存的"标记后延迟销毁"不同 |

`ksys_msgctl()`(`ipc/msg.c:597`)先拒绝负的 `msqid`/`cmd`,再按 cmd 分发;`IPC_SET` 先用 `copy_msqid_from_user()`(`ipc/msg.c:365`)把用户结构转成内核的 `msqid64_ds`,只取 `uid/gid/mode/qbytes` 四项(`IPC_OLD` 下 `msg_qbytes == 0` 时改用 `msg_lqbytes`,兼容 libc5)。`IPC_INFO` 里的 `msgpool`/`msgmap`/`msgtql` 是历史常量(`MSGPOOL`/`MSGMAP`/`MSGTQL`,头文件注明 "unused"),只有 `MSG_INFO` 的值才是实时的。

### 3.6 删除与命名空间销毁

`freeque()`(`ipc/msg.c:273`)的顺序固定:在锁内 `expunge_all(-EIDRM)` + `ss_wakeup(kill=true)` 收集唤醒 → `msg_rmid()`(`ipc/msg.c:123`,即 `ipc_rmid()`:idr 删除、key 哈希删除、`in_use--`、`deleted=true`,`ipc/util.c:497(ipc_rmid)`)→ 解锁并 `wake_up_q()` → 锁外逐条 `free_msg()`、扣 percpu 计数、放掉 `q_lspid`/`q_lrpid` → `ipc_rcu_putref()`。最后一步通常不是真正的释放:睡着的发送者还各持一份引用,它们醒来发现 `deleted` 后各自 `putref`,最后一个才触发 `call_rcu(msg_rcu_free)`。命名空间销毁时 `msg_exit_ns()`(`ipc/msg.c:1330`)通过 `free_ipcs()`(`ipc/namespace.c:127(free_ipcs)`)对每个队列调用同一个 `freeque()`,再销毁 idr、key 哈希表与两个 percpu 计数器。

### 3.7 与旧版本的差异

以下"旧版"描述来自公开的 5.15/6.x 资料,**未在本树核实**;7.3.9 的现状均已对照源码:

- `msg_msg` 头部的分配改用 `kmem_buckets`:`init_msg_buckets()`(`ipc/msgutil.c:44`)在 `subsys_initcall` 时调用 `kmem_buckets_create("msg_msg", SLAB_ACCOUNT, sizeof(struct msg_msg), DATALEN_MSG, NULL)`,为每个 kmalloc 尺寸级建一个**不与通用缓存合并**(`SLAB_NO_MERGE`)的专用缓存,并用 hardened usercopy 参数声明"只有 `[sizeof(struct msg_msg), +DATALEN_MSG)` 这段可以与用户态互换";`CONFIG_SLAB_BUCKETS` 未开时 `kmem_buckets_alloc()` 退化为 `kmalloc()`(`mm/slab_common.c:432(kmem_buckets_create)`)。旧版直接 `kmalloc(sizeof(*msg) + alen, GFP_KERNEL_ACCOUNT)`(推测)。后续的 `msg_msgseg` 段仍走普通 `kmalloc`。
- `newque()` 用 `kmalloc_obj(*msq, GFP_KERNEL_ACCOUNT)`(`ipc/msg.c:151`),队列头本身计入 memcg;旧版为裸 `kmalloc(sizeof(*msq), GFP_KERNEL)`(推测)。
- `init_ipc_ns` 与 `mq_lock` 定义在 `ipc/msgutil.c`(`ipc/msgutil.c:29(init_ipc_ns)`),注释说明这是 `CONFIG_SYSVIPC` 或 `CONFIG_POSIX_MQUEUE` 任一开启都会编译、且不依赖 `CONFIG_IPC_NS` 的唯一文件;旧版放在 `ipc/util.c` 并直接填 `.ns.inum`/`.ns.ops`(推测),现在改为 `NS_COMMON_INIT()` 宏,命名空间部分见 06 篇。
- 其余机制 —— `wake_q` 批量唤醒、`pipelined_send()`/`expunge_all()` 的 `smp_store_release()`/`READ_ONCE()` 配对、`ss_wakeup()` 的"放不下者移到队尾"、`MSG_COPY`、发送者的 `ipc_rcu_getref()`、接收者的无锁返回 —— 在 5.15 资料中已存在,行为一致(推测,未在旧树逐行核对)。

## 4. 关键代码走读

### 4.1 `ipc/msg.c:144(newque)` —— 分配并登记一个队列

```c
	msq = kmalloc_obj(*msq, GFP_KERNEL_ACCOUNT);
	if (unlikely(!msq))
		return -ENOMEM;

	msq->q_perm.mode = msgflg & S_IRWXUGO;
	msq->q_perm.key = key;

	msq->q_perm.security = NULL;
	/* security_msg_queue_alloc():失败则 kfree(msq) 并返回错误码 */

	msq->q_stime = msq->q_rtime = 0;
	msq->q_ctime = ktime_get_real_seconds();
	msq->q_cbytes = msq->q_qnum = 0;
	msq->q_qbytes = ns->msg_ctlmnb;
	msq->q_lspid = msq->q_lrpid = NULL;
	/* INIT_LIST_HEAD():q_messages / q_receivers / q_senders 三条链表 */

	/* ipc_addid() locks msq upon success. */
	retval = ipc_addid(&msg_ids(ns), &msq->q_perm, ns->msg_ctlmni);
	if (retval < 0) {
		ipc_rcu_putref(&msq->q_perm, msg_rcu_free);
		return retval;
	}
	/* ... ipc_unlock_object(&msq->q_perm); rcu_read_unlock(); return msq->q_perm.id; */
```

- `mode` 只取 `msgflg` 低 9 位(`S_IRWXUGO`),`IPC_CREAT|IPC_EXCL` 等标志不进入权限;`key` 原样保存,`IPC_PRIVATE` 的队列不会被插入 key 哈希表(`ipc_addid()` 内部判断)。
- `q_qbytes` 取**当前**命名空间的 `msg_ctlmnb`:之后调 `kernel.msgmnb` 不影响已有队列。
- `ipc_addid()`(`ipc/util.c:278(ipc_addid)`)把 `refcount` 置 1、填 `cuid/uid/cgid/gid`、分配 id 并持锁返回;失败时 `ipc_rcu_putref(..., msg_rcu_free)` 让 1 → 0 触发 `call_rcu()`,而 `msg_rcu_free()` 会先 `security_msg_queue_free()` 再 `kfree`,与 LSM blob 的分配配对。
- 三条链表在此初始化;`q_stime`/`q_rtime` 为 0,`q_ctime` 为创建时刻。

### 4.2 `ipc/msg.c:187(msg_fits_inqueue)` —— 两个上限

```c
static inline bool msg_fits_inqueue(struct msg_queue *msq, size_t msgsz)
{
	return msgsz + msq->q_cbytes <= msq->q_qbytes &&
		1 + msq->q_qnum <= msq->q_qbytes;
}
```

第一个条件是字节上限;第二个把**消息条数**也限制在 `q_qbytes` 以内:零长度消息不占 `q_cbytes`,没有它就可以无限塞空消息(每条至少占一个 `msg_msg` 头)。`do_msgsnd()` 与 `ss_wakeup()` 都用它,所以睡眠者被唤醒时用的是和入队时完全相同的判据。

### 4.3 `ipc/msg.c:212(ss_wakeup)` —— 只唤醒"放得下"的发送者

```c
static void ss_wakeup(struct msg_queue *msq,
		      struct wake_q_head *wake_q, bool kill)
{
	struct msg_sender *mss, *t;
	struct task_struct *stop_tsk = NULL;
	struct list_head *h = &msq->q_senders;

	list_for_each_entry_safe(mss, t, h, list) {
		if (kill)
			mss->list.next = NULL;

		/* Stop at the first task we don't wakeup (already iterated). */
		else if (stop_tsk == mss->tsk)
			break;
		/* ... move the sender to the tail to keep wakeup order. */
		else if (!msg_fits_inqueue(msq, mss->msgsz)) {
			if (!stop_tsk)
				stop_tsk = mss->tsk;

			list_move_tail(&mss->list, &msq->q_senders);
			continue;
		}

		wake_q_add(wake_q, mss->tsk);
	}
}
```

- 持 `q_perm.lock` 调用,发生在队列朝着发送者有利的方向变化之后(`do_msgrcv` 摘走消息、`IPC_SET` 调大容量)或销毁时;真正的唤醒推迟到调用方解锁后的 `wake_up_q()`。
- `kill == true`(`freeque()`):每个发送者的 `list.next` 置 NULL 并全部唤醒;`ss_del()` 以 `list.next` 是否为空决定要不要 `list_del()`,于是发送者醒来不会去动一个已随队列释放的链表头。
- `kill == false`:从链表头遍历,消息仍放不下的发送者被移到队尾并记为 `stop_tsk`(只记第一个),再次碰到它说明原始链表已转了一圈,停止。替仍在睡眠的任务移到队尾,是为了让下次唤醒顺序与新的链表顺序一致,并避免一个大消息者挡住后面的小消息者(没有队头阻塞)。
- 被唤醒者不从链表删除 —— 它们重新拿到锁后自己 `ss_del()`;`wake_q_add()` 对已在某个 wake_q 中的任务直接忽略([49-wait-queue.md](../sync/49-wait-queue.md) §2.5)。

### 4.4 `ipc/msg.c:848(do_msgsnd)` —— 发送主循环

入口检查(`ipc/msg.c:859`):`msgsz > ns->msg_ctlmax`、`msgsz` 作为有符号数为负、`msqid < 0` 都返回 `-EINVAL`,`mtype < 1` 也返回 `-EINVAL`;随后 `load_msg()`(`ipc/msg.c:864`)在无锁状态下完成用户态拷贝。持锁循环(`ipc/msg.c:880` 起)每轮依次做:`ipcperms(S_IWUGO)` 失败 → `-EACCES`;`ipc_valid_object()` 为假 → `-EIDRM`;`security_msg_queue_msgsnd()`;`msg_fits_inqueue()` 成立则 `break`,不成立且带 `IPC_NOWAIT` 则 `-EAGAIN`,否则进入等待路径(`ipc/msg.c:906` 起):

```c
		/* enqueue the sender and prepare to block */
		ss_add(msq, &s, msgsz);

		if (!ipc_rcu_getref(&msq->q_perm)) {
			err = -EIDRM;
			goto out_unlock0;
		}

		ipc_unlock_object(&msq->q_perm);
		rcu_read_unlock();
		schedule();

		rcu_read_lock();
		ipc_lock_object(&msq->q_perm);

		ipc_rcu_putref(&msq->q_perm, msg_rcu_free);
		/* raced with RMID? */
		if (!ipc_valid_object(&msq->q_perm)) {
			err = -EIDRM;
			goto out_unlock0;
		}
		ss_del(&s);

		if (signal_pending(current)) {
			err = -ERESTARTNOHAND;
			goto out_unlock0;
		}
	}
```

- `ss_add()`(`ipc/msg.c:193`)在锁内设 `current` 状态为 `TASK_INTERRUPTIBLE`(`ipc/msg.c:202`)并挂到 `q_senders` 尾部:先置状态再解锁,唤醒者必须在锁内才能看到它,所以不存在"丢失唤醒"的窗口。
- 引用计数的来由见 §3.4。`ipc_rcu_getref()` 失败只可能是队列已被 `freeque()` 拆到 0。
- 醒来后 `-EIDRM` 来自 `deleted` 标志;`-ERESTARTNOHAND` 而不是 `-EINTR`,是为了让没有安装处理函数的进程由系统调用出口层自动重启(58 篇)。循环回去重新做权限与容量判断,因为 `wake_q` 语义允许虚假唤醒。
- `ipcperms(S_IWUGO)` 对每个睡眠后重试的发送者重新执行:`IPC_SET` 收紧权限后,发送者会在下一次循环被 `-EACCES` 挡下。

### 4.5 `ipc/msg.c:816(pipelined_send)` —— 有接收者在等就直接交给它

```c
static inline int pipelined_send(struct msg_queue *msq, struct msg_msg *msg,
				 struct wake_q_head *wake_q)
{
	struct msg_receiver *msr, *t;
	list_for_each_entry_safe(msr, t, &msq->q_receivers, r_list) {
		if (testmsg(msg, msr->r_msgtype, msr->r_mode) &&
		    !security_msg_queue_msgrcv(&msq->q_perm, msg, msr->r_tsk,
					       msr->r_msgtype, msr->r_mode)) {

			list_del(&msr->r_list);
			if (msr->r_maxsize < msg->m_ts) {
				wake_q_add(wake_q, msr->r_tsk);

				/* See expunge_all regarding memory barrier */
				smp_store_release(&msr->r_msg, ERR_PTR(-E2BIG));
			} else {
				ipc_update_pid(&msq->q_lrpid, task_pid(msr->r_tsk));
				msq->q_rtime = ktime_get_real_seconds();

				wake_q_add(wake_q, msr->r_tsk);

				/* See expunge_all regarding memory barrier */
				smp_store_release(&msr->r_msg, msg);
				return 1;
			}
		}
	}
	return 0;
}
```

- 按 FIFO 扫描 `q_receivers`,用接收者保存的 `r_msgtype`/`r_mode` 调 `testmsg()`;LSM 的 `msg_queue_msgrcv` 以**接收者**的任务(`r_tsk`)为参数,因为 SELinux 一类 LSM 的收消息权限是按接收方判定的。
- 第一个匹配者先从链表摘除。若它的缓冲区放不下(`r_maxsize < m_ts`;`MSG_NOERROR` 时 `r_maxsize = INT_MAX`,不会走到这里),它被以 `-E2BIG` 唤醒、消息仍留在发送者手里,继续找下一个;这与它从队列路径取到大消息时的结果一致。
- 放得下:更新 `q_rtime`/`q_lrpid`(直接交付也算一次接收,`ipcs` 能看到),`wake_q_add()`,再 `smp_store_release()` 把消息指针写进对方栈上的 `r_msg`;返回 1 后 `do_msgsnd()` 不再把消息入队,也不计 `q_cbytes`/`q_qnum`,消息所有权转到接收者,由它 `free_msg()`。接收者侧的 `READ_ONCE()` + `smp_acquire__after_ctrl_dep()` 与这里的 release 配对,保证看到指针时一定能看到消息内容。
- `q_lspid`/`q_stime` 在调用它之前已更新(`ipc/msg.c:936`),所以无论走哪条路,发送者的记录都完整。顺带一提,直接交付时 `q_lrpid` 记的是接收者的 `task_pid`,而队列路径的接收者记 `task_tgid`(`ipc/msg.c:1166`)。

### 4.6 `ipc/msg.c:1002(convert_mode)` —— 把 `msgtyp` 翻译成匹配模式

```c
static inline int convert_mode(long *msgtyp, int msgflg)
{
	if (msgflg & MSG_COPY)
		return SEARCH_NUMBER;
	/* msgtyp = 0 => get first; msgtyp > 0 => first of matching type;
	 * msgtyp < 0 => least type < abs(msgtyp). */
	if (*msgtyp == 0)
		return SEARCH_ANY;
	if (*msgtyp < 0) {
		if (*msgtyp == LONG_MIN) /* -LONG_MIN is undefined */
			*msgtyp = LONG_MAX;
		else
			*msgtyp = -*msgtyp;
		return SEARCH_LESSEQUAL;
	}
	if (msgflg & MSG_EXCEPT)
		return SEARCH_NOTEQUAL;
	return SEARCH_EQUAL;
}
```

`MSG_COPY` 最先判断,此时 `msgtyp` 被当作序号;负数取反时特判 `LONG_MIN`(其相反值在 C 里未定义)。`msgtyp` 按指针回写,之后的 `find_msg()`、`testmsg()` 以及睡眠时保存的 `r_msgtype` 都用这个取过绝对值的版本,`pipelined_send()` 用同一套 `testmsg()` 就能得到与队列路径一致的选择结果。`testmsg()`(`ipc/msg.c:794`)只是 `switch (mode)`:`SEARCH_ANY`/`SEARCH_NUMBER` 恒真,`SEARCH_LESSEQUAL` 比 `m_type <= type`,`SEARCH_EQUAL`/`SEARCH_NOTEQUAL` 比等/不等。

### 4.7 `ipc/msg.c:1074(find_msg)` —— 线性扫描与两种特殊模式

```c
static struct msg_msg *find_msg(struct msg_queue *msq, long *msgtyp, int mode)
{
	struct msg_msg *msg, *found = NULL;
	long count = 0;

	list_for_each_entry(msg, &msq->q_messages, m_list) {
		if (testmsg(msg, *msgtyp, mode) &&
		    !security_msg_queue_msgrcv(&msq->q_perm, msg, current,
					       *msgtyp, mode)) {
			if (mode == SEARCH_LESSEQUAL && msg->m_type != 1) {
				*msgtyp = msg->m_type - 1;
				found = msg;
			} else if (mode == SEARCH_NUMBER) {
				if (*msgtyp == count)
					return msg;
			} else
				return msg;
			count++;
		}
	}

	return found ?: ERR_PTR(-EAGAIN);
}
```

- 对 `q_messages` 做 O(n) 扫描,每个候选都要同时通过 `testmsg()` 和 LSM 的 `msgrcv` 检查(这里的 target 是 `current`);未命中返回 `ERR_PTR(-EAGAIN)`,由调用方决定睡眠还是 `-ENOMSG`。
- `SEARCH_LESSEQUAL`:每遇到一条更小类型的消息就把门槛降到 `m_type - 1`,使后面只有类型**更小**的才能再匹配;扫完后 `found` 就是类型最小的那条(同类型取先入者),`m_type == 1` 时不可能更小,直接返回。
- `SEARCH_NUMBER`:`count` 只对通过 LSM 的消息计数,数到第 `*msgtyp` 条就返回,用于 `MSG_COPY` 枚举队列内容。

### 4.8 `ipc/msg.c:1098(do_msgrcv)` —— 接收主循环与无锁返回

循环每轮在锁内调 `find_msg()`(`ipc/msg.c:1144`);命中后若 `bufsz < m_ts` 且没有 `MSG_NOERROR`,返回 `-E2BIG` 而**消息留在队列**;带 `MSG_COPY` 则 `copy_msg(msg, copy)` 后返回副本,队列不变;否则 `list_del()`、`q_qnum--`、更新 `q_rtime`/`q_lrpid`(`task_tgid`)、`q_cbytes -= m_ts`、扣 percpu 计数并 `ss_wakeup(false)`。未命中且允许等待时,把自己的 `msg_receiver` 挂上(`ipc/msg.c:1181` 起):`r_maxsize` 在 `MSG_NOERROR` 时取 `INT_MAX`;`WRITE_ONCE(r_msg, ERR_PTR(-EAGAIN))` 与 `__set_current_state(TASK_INTERRUPTIBLE)`(`ipc/msg.c:1194`)都在锁内完成,然后解锁、`rcu_read_unlock()`、`schedule()`。醒来后(`ipc/msg.c:1196` 起):

```c
		ipc_unlock_object(&msq->q_perm);
		rcu_read_unlock();
		schedule();

		/* Lockless receive, part 1: 不持引用,靠 RCU 与 r_msg 的写入
		 * 顺序保证 msq 仍存在(见 §3.4)。 */
		rcu_read_lock();
		/* part 2: pipelined_send()/expunge_all() 写 r_msg、入 wake_q,
		 * 释锁后才真正唤醒。 */
		msg = READ_ONCE(msr_d.r_msg);
		if (msg != ERR_PTR(-EAGAIN)) {
			/* see MSG_BARRIER for purpose/pairing */
			smp_acquire__after_ctrl_dep();
			goto out_unlock1;
		}

		/* ... or see -EAGAIN, acquire the lock to check the message again. */
		ipc_lock_object(&msq->q_perm);
		msg = READ_ONCE(msr_d.r_msg);
		if (msg != ERR_PTR(-EAGAIN))
			goto out_unlock0;

		list_del(&msr_d.r_list);
		if (signal_pending(current)) {
			msg = ERR_PTR(-ERESTARTNOHAND);
			goto out_unlock0;
		}
		ipc_unlock_object(&msq->q_perm);
	}
```

- 快路径经 `out_unlock1` 只做 `rcu_read_unlock()`;慢路径经 `out_unlock0` 解锁并 `wake_up_q()`(本路径上 `ss_wakeup()` 收集的唤醒)。拿到消息后 `msg_handler()`(即 `do_msg_fill()`(`ipc/msg.c:1026`):`put_user(m_type)` + `store_msg(mtext, min(bufsz, m_ts))`)在**无锁**状态下把消息拷回用户态,再 `free_msg()`(`ipc/msg.c:1259`),返回拷贝字节数。
- 为什么慢路径要在锁内再读一次 `r_msg`:在 `READ_ONCE()` 与 `ipc_lock_object()` 之间,`pipelined_send()`/`expunge_all()` 可能已经写入并唤醒;它们写 `r_msg` 时持有同一把锁,所以持锁后读到的 `-EAGAIN` 才是定论,此时才能安全地 `list_del` 并检查信号,再回到循环开头重试。
- `MSG_COPY` 的副本 `copy` 在出错时由 `free_copy()` 释放;成功时 `copy_msg()` 返回的 `copy` 本身就是 `msg`,随 `free_msg()` 一起释放。

### 4.9 `ipc/msgutil.c:54(alloc_msg)` —— 按页分段分配

```c
	alen = min(len, DATALEN_MSG);
	msg = kmem_buckets_alloc(msg_buckets, sizeof(*msg) + alen,
				 GFP_KERNEL_ACCOUNT);
	if (msg == NULL)
		return NULL;

	/* msg->next = NULL; msg->security = NULL; */
	len -= alen;
	pseg = &msg->next;
	while (len > 0) {
		struct msg_msgseg *seg;

		cond_resched();

		alen = min(len, DATALEN_SEG);
		seg = kmalloc(sizeof(*seg) + alen, GFP_KERNEL_ACCOUNT);
		if (seg == NULL)
			goto out_err;
		*pseg = seg;
		seg->next = NULL;
		pseg = &seg->next;
		len -= alen;
	}

	return msg;
	/* out_err: free_msg(msg); return NULL; */
```

- 头部从 `msg_buckets` 分配,大小 `sizeof(struct msg_msg) + min(len, DATALEN_MSG)`,`kmem_buckets_alloc()` 按 `sizeof(*msg) + alen` 落到对应尺寸级的专用缓存;`GFP_KERNEL_ACCOUNT` 让消息内存计入发送者的 memcg。
- 余下的正文按 `DATALEN_SEG` 切成 `msg_msgseg`,每段一次 `kmalloc`;`cond_resched()` 保证一条超大消息(`msg_ctlmax` 可达 `INT_MAX`,约 50 万段)不会长时间霸占 CPU。
- `security` 显式置 NULL:中途失败走 `out_err` → `free_msg()` 时 `security_msg_msg_free()` 看到的是空 blob。
- 任何一段失败都整体回滚并返回 NULL,`load_msg()` 再转成 `-ENOMEM`。

### 4.10 `ipc/msgutil.c:93(load_msg)` —— 逐段 `copy_from_user`

```c
	msg = alloc_msg(len);
	if (msg == NULL)
		return ERR_PTR(-ENOMEM);

	alen = min(len, DATALEN_MSG);
	if (copy_from_user(msg + 1, src, alen))
		goto out_err;

	for (seg = msg->next; seg != NULL; seg = seg->next) {
		len -= alen;
		src = (char __user *)src + alen;
		alen = min(len, DATALEN_SEG);
		if (copy_from_user(seg + 1, src, alen))
			goto out_err;
	}

	/* err = security_msg_msg_alloc(msg); if (err) goto out_err; */

	return msg;

out_err:
	free_msg(msg);
	return ERR_PTR(err);
```

- 先拷头部后面的 `DATALEN_MSG` 字节,再沿 `next` 链逐段拷贝,`len -= alen; alen = min(len, DATALEN_SEG)` 与 `alloc_msg()` 的切分完全一致;任何一段 `-EFAULT` 都回滚整条链(`err` 初值即 `-EFAULT`,`ipc/msgutil.c:97`)。
- LSM blob 在数据拷完之后才分配(`security_msg_msg_alloc()`,`include/linux/security.h:545(security_msg_msg_alloc)`),`do_msgsnd()` 随后填 `m_type`/`m_ts`。
- `store_msg()`(`ipc/msgutil.c:159`)是它的镜像:逐段 `copy_to_user`,失败返回 -1,由 `do_msg_fill()` 转成 `-EFAULT`;`free_msg()`(`ipc/msgutil.c:178`)先 `security_msg_msg_free()`,再 `kfree` 头部与每一段(段间也 `cond_resched()`)。

### 4.11 `ipc/msg.c:401(msgctl_down)` —— `IPC_SET` / `IPC_RMID`

函数开头 `down_write(&msg_ids(ns).rwsem)` + `rcu_read_lock()`,用 `ipcctl_obtain_check()`(`ipc/util.c:719(ipcctl_obtain_check)`)查对象并做"调用者是 owner(`euid` 等于 `cuid` 或 `uid`)或在该命名空间具备 `CAP_SYS_ADMIN`"的检查(否则 `-EPERM`,所以 `IPC_RMID` 不需要写权限),再过 LSM 的 `msgctl` 钩子,然后按 cmd 分支(`ipc/msg.c:424` 起):

```c
	case IPC_RMID:
		ipc_lock_object(&msq->q_perm);
		/* freeque unlocks the ipc object and rcu */
		freeque(ns, ipcp);
		goto out_up;
	case IPC_SET:
	{
		DEFINE_WAKE_Q(wake_q);
		if (msg_qbytes > ns->msg_ctlmnb &&
		    !capable(CAP_SYS_RESOURCE)) {
			err = -EPERM;
			goto out_unlock1;
		}

		ipc_lock_object(&msq->q_perm);
		err = ipc_update_perm(perm, ipcp);
		if (err)
			goto out_unlock0;

		msq->q_qbytes = msg_qbytes;
		msq->q_ctime = ktime_get_real_seconds();
		/* 接收者可能被更严的权限排除;发送者可能因更大的容量而能发送 */
		expunge_all(msq, -EAGAIN, &wake_q);
		ss_wakeup(msq, &wake_q, false);
		ipc_unlock_object(&msq->q_perm);
		wake_up_q(&wake_q);

		goto out_unlock1;
	}
```

- `IPC_RMID`:`ipc_lock_object()` 后调 `freeque()`,由后者负责解锁与 `rcu_read_unlock()`(`__releases` 注解),本函数只 `up_write()`。删除立即生效,即使别的进程正阻塞在该队列上。
- `IPC_SET`:只有 `uid/gid/mode`(`ipc_update_perm()` 保留 `mode` 中非 `S_IRWXUGO` 的位,`ipc/util.c:684(ipc_update_perm)`)与 `q_qbytes` 可改;调大容量超过 `msg_ctlmnb` 用的是 `capable()` 而不是 `ns_capable()` —— 必须是**初始**用户命名空间里的 `CAP_SYS_RESOURCE`([61-cred.md](../process/61-cred.md));调小则 owner 即可,哪怕新的上限低于当前 `q_cbytes`,队列只是不再接受新消息直到被读空。改完后把所有睡眠的接收者以 `-EAGAIN` 唤醒重新做权限检查,并对发送者重新做容量判断 —— 不区分权限是否真的变严,统一重算最简单也最稳妥。

### 4.12 `ipc/msg.c:273(freeque)` —— 删除队列并唤醒所有等待者

```c
	struct msg_msg *msg, *t;
	struct msg_queue *msq = container_of(ipcp, struct msg_queue, q_perm);
	DEFINE_WAKE_Q(wake_q);

	expunge_all(msq, -EIDRM, &wake_q);
	ss_wakeup(msq, &wake_q, true);
	msg_rmid(ns, msq);
	ipc_unlock_object(&msq->q_perm);
	wake_up_q(&wake_q);
	rcu_read_unlock();

	list_for_each_entry_safe(msg, t, &msq->q_messages, m_list) {
		percpu_counter_sub_local(&ns->percpu_msg_hdrs, 1);
		free_msg(msg);
	}
	percpu_counter_sub_local(&ns->percpu_msg_bytes, msq->q_cbytes);
	ipc_update_pid(&msq->q_lspid, NULL);
	ipc_update_pid(&msq->q_lrpid, NULL);
	ipc_rcu_putref(&msq->q_perm, msg_rcu_free);
```

- 顺序即正确性:锁内先让所有等待者拿到 `-EIDRM` 并收集唤醒,再 `msg_rmid()` 置 `deleted`;解锁并真正唤醒后,发送者重新加锁看到 `deleted` 返回 `-EIDRM`,接收者要么直接从 `r_msg` 读到 `-EIDRM`,要么重试时 `ipc_valid_object()` 为假。随后在锁外释放消息 —— 此时队列已无法从 idr 或 key 表到达,不会有人再来碰 `q_messages`。
- `expunge_all()`(`ipc/msg.c:249`)对每个接收者先 `get_task_struct()` 再 `smp_store_release(&msr->r_msg, ERR_PTR(res))`、`wake_q_add_safe()`;先取引用是必须的,否则接收者可能看到错误码后立刻返回并退出,唤醒方再去 `get_task_struct()` 就是对已释放任务的访问(`ipc/mqueue.c:78(MQ_BARRIER)` 注释里有完整的竞争分析)。
- 最后的 `ipc_rcu_putref()` 通常只是把引用从 N 降到 N-1;真正的 `kfree` 由最后一个醒来的发送者触发,经 `call_rcu()` 在宽限期后执行 `msg_rcu_free()`。

### 4.13 `ipc/msg.c:320(copy_msqid_to_user)` / `ipc/msg.c:365(copy_msqid_from_user)` —— 三种用户态布局

```c
	case IPC_OLD:
	{
		struct msqid_ds out;

		memset(&out, 0, sizeof(out));
		ipc64_perm_to_ipc_perm(&in->msg_perm, &out.msg_perm);
		out.msg_stime		= in->msg_stime;
		/* ... msg_rtime / msg_ctime 同理 ... */
		if (in->msg_cbytes > USHRT_MAX)
			out.msg_cbytes	= USHRT_MAX;
		else
			out.msg_cbytes	= in->msg_cbytes;
		out.msg_lcbytes		= in->msg_cbytes;
		/* msg_qnum / msg_qbytes 同样截断到 USHRT_MAX,完整值放 msg_lqbytes */
		/* ... out.msg_lspid = in->msg_lspid; out.msg_lrpid = in->msg_lrpid; */
		return copy_to_user(buf, &out, sizeof(out));
	}
```

- 用哪种布局由 `version` 决定:`SYSCALL_DEFINE3(msgctl)`(`ipc/msg.c:640`)硬编码 `IPC_64`,直接 `copy_to_user` 整个 `msqid64_ds`;在 `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` 的架构上(x86、sparc、mips 等,`arch/x86/Kconfig:14`),`old_msgctl` 入口(`ipc/msg.c:653`)和 `ipc(2)` 多路复用器(`ipc/syscall.c:110(SYSCALL_DEFINE6)`)传入带 `IPC_64` 位(`include/uapi/linux/ipc.h:50`)的 `cmd`,由 `ipc_parse_version()`(`ipc/util.c:757(ipc_parse_version)`)剥掉该位并返回版本,`ksys_old_msgctl()`(`ipc/msg.c:646`)再把它交给 `ksys_msgctl()`。`IPC_SET` 方向 `copy_msqid_from_user()` 只读 `uid/gid/mode` 和 `qbytes`(`msg_qbytes == 0` 时取 `msg_lqbytes`)。
- compat 侧对应 `copy_compat_msqid_from_user()`(`ipc/msg.c:677`)/`copy_compat_msqid_to_user()`(`ipc/msg.c:697`),布局是 `struct compat_msqid64_ds`(`include/asm-generic/compat.h:134(compat_msqid64_ds)`)与 `ipc/msg.c:661(compat_msqid_ds)`;`compat_ksys_msgctl()`(`ipc/msg.c:732`)自己用 `cmd & ~IPC_64` 分发并把 `version` 作为参数,这样 `COMPAT_SYSCALL_DEFINE3(msgctl)`(`ipc/msg.c:774`,固定 `IPC_64`)与 `compat_ksys_old_msgctl()`(`ipc/msg.c:780`,需 `CONFIG_ARCH_WANT_COMPAT_IPC_PARSE_VERSION`,arm64 等选中它,`arch/arm64/Kconfig:91`)都能复用它。

### 4.14 `ipc/msg.c:1306(msg_init_ns)` / `ipc/msg.c:1369(msg_init)` —— 初始化与 proc 接口

```c
int msg_init_ns(struct ipc_namespace *ns)
{
	int ret;

	ns->msg_ctlmax = MSGMAX;
	ns->msg_ctlmnb = MSGMNB;
	ns->msg_ctlmni = MSGMNI;

	ret = percpu_counter_init(&ns->percpu_msg_bytes, 0, GFP_KERNEL);
	if (ret)
		goto fail_msg_bytes;
	ret = percpu_counter_init(&ns->percpu_msg_hdrs, 0, GFP_KERNEL);
	if (ret)
		goto fail_msg_hdrs;
	ipc_init_ids(&ns->ids[IPC_MSG_IDS]);
	/* return 0;失败标号处依次 percpu_counter_destroy() 并返回 ret */
	return 0;
}
```

- 每个新命名空间在 `create_ipc_ns()` 中调用它(`ipc/namespace.c:84`),初始命名空间由 `msg_init()`(`ipc/msg.c:1369`)调用;`msg_init()` 本身从 `ipc_init()`(`ipc/util.c:90(ipc_init)`)进入,后者在 `device_initcall` 先 `proc_mkdir("sysvipc")`,再依次初始化 sem/msg/shm。
- `msg_init()` 随后 `ipc_init_proc_interface("sysvipc/msg", header, IPC_MSG_IDS, sysvipc_msg_proc_show)`(`ipc/util.c:138(ipc_init_proc_interface)`),注册 `/proc/sysvipc/msg`;`sysvipc_msg_proc_show()`(`ipc/msg.c:1341`)在持有 `q_perm.lock` 的情况下(seq 迭代器 `sysvipc_find_ipc()` 负责加锁)按 `key msqid perms cbytes qnum lspid lrpid uid gid cuid cgid stime rtime ctime` 的顺序输出,pid 用读取者所在 pid 命名空间(`ipc_seq_pid_ns()`)转换,uid/gid 用读取者的 user 命名空间转换。
- `msg_exit_ns()`(`ipc/msg.c:1330`)只在使用 `CONFIG_IPC_NS` 时存在,负责命名空间退出时销毁全部队列与 idr。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 定义位置 | 影响 |
| --- | --- | --- |
| `CONFIG_SYSVIPC` | `init/Kconfig:475(SYSVIPC)` | 编译 `util.o msgutil.o msg.o sem.o shm.o syscall.o`(`ipc/Makefile`);关闭后没有 `msgget` 等系统调用 |
| `CONFIG_SYSVIPC_SYSCTL` | `init/Kconfig:490(SYSVIPC_SYSCTL)`(依赖 `SYSCTL`,默认 y) | 编译 `ipc_sysctl.o`,提供 `kernel.msgmax/msgmnb/msgmni/auto_msgmni` |
| `CONFIG_SYSVIPC_COMPAT` | `init/Kconfig:496(SYSVIPC_COMPAT)`(`COMPAT && SYSVIPC`) | 编译 `ipc/compat.o`;`ipc/msg.c` 中的 `CONFIG_COMPAT` 段(`compat_msqid_ds`、`compat_ksys_*`、`COMPAT_SYSCALL_DEFINE*`)取决于 `CONFIG_COMPAT` |
| `CONFIG_IPC_NS` | `init/Kconfig:1443(IPC_NS)` | 编译 `namespace.o`;`msg_exit_ns()` 存在;`msg_ctlmax/mnb/mni` 成为每命名空间参数 |
| `CONFIG_CHECKPOINT_RESTORE` | `init/Kconfig:1483(CHECKPOINT_RESTORE)` | `MSG_COPY` 的 `prepare_copy()`/`copy_msg()` 实现(否则 `-ENOSYS`)、`kernel.msg_next_id` |
| `CONFIG_ARCH_WANT_IPC_PARSE_VERSION` | `arch/Kconfig:624(ARCH_WANT_IPC_PARSE_VERSION)`,x86 等选中(`arch/x86/Kconfig:14`) | `old_msgctl` 系统调用与 `ipc_parse_version()` |
| `CONFIG_ARCH_WANT_COMPAT_IPC_PARSE_VERSION` | `arch/Kconfig:627(ARCH_WANT_COMPAT_IPC_PARSE_VERSION)`,arm64 compat 选中(`arch/arm64/Kconfig:91`) | compat 的 `old_msgctl` |
| `CONFIG_POSIX_MQUEUE` | `init/Kconfig:500(POSIX_MQUEUE)` | `msgutil.o` 也会被它编译进来,这就是 `init_ipc_ns` 定义在该文件的原因 |
| `CONFIG_SLAB_BUCKETS` | `mm/Kconfig:217(SLAB_BUCKETS)` | 决定 `kmem_buckets_create()` 是真的分离缓存还是退化为 `kmalloc()` |

### 5.2 sysctl(`kernel.msg*`,`ipc/ipc_sysctl.c`)

| sysctl | 命名空间字段 | 取值范围 / 处理函数 | 生效点 |
| --- | --- | --- | --- |
| `kernel.msgmax` | `msg_ctlmax` | 0 .. `INT_MAX`(`ipc/ipc_sysctl.c:110`) | `do_msgsnd()` 入口拒绝更大的 `msgsz`;`prepare_copy()` 截断 |
| `kernel.msgmnb` | `msg_ctlmnb` | 0 .. `INT_MAX`(`ipc/ipc_sysctl.c:137`) | 新建队列的默认 `q_qbytes`;`IPC_SET` 调大容量的非特权上限。**不影响已有队列** |
| `kernel.msgmni` | `msg_ctlmni` | 0 .. `ipc_mni`(`ipc/ipc_sysctl.c:119`) | `ipc_addid()` 的 `limit`;调小不会删除已有队列,只是禁止新建 |
| `kernel.auto_msgmni` | — | 写入只打印一次 "writing to auto_msgmni has no effect"(`ipc/ipc_sysctl.c:36(proc_ipc_auto_msgmni)`) | 历史遗留,无实际作用 |
| `kernel.msg_next_id`(`CONFIG_CHECKPOINT_RESTORE`) | `ids[IPC_MSG_IDS].next_id` | 0 .. `INT_MAX`(`ipc/ipc_sysctl.c:163`) | 下一次 `ipc_addid()` 尝试使用的 id(01 篇) |
| 启动参数 `ipcmni_extend` | `ipc_mni` | `ipc/ipc_sysctl.c:326(ipc_mni_extend)` 把 `ipc_mni` 从 32768 提到 2^24 | `msgmni` 的上限与 id 的序列号位数随之改变 |

这些 sysctl 都是**每个 IPC 命名空间一份**(`init_ipc_ns` 的表项在创建新命名空间时被复制并重定向到 `ns->msg_ctl*`),注册与 per-namespace 处理归 06 篇。

### 5.3 `/proc/sysvipc/msg`

文件由 `msg_init()` 经 `ipc_init_proc_interface()` 创建(`ipc/util.c:138`),读表时按 idr 顺序迭代并对每个对象加 `q_perm.lock`(`sysvipc_find_ipc()`),释放时 `ipc_unlock()` 并放弃 `rwsem` 读锁。列依次为 `key msqid perms cbytes qnum lspid lrpid uid gid cuid cgid stime rtime ctime`(`ipc/msg.c:1348`):`msqid` 是含序列号的完整 id;`cbytes`/`qnum` 来自 `q_cbytes`/`q_qnum`;`lspid`/`lrpid` 经 `pid_nr_ns()` 按读取者的 pid 命名空间显示,从未发生则为 0;uid/gid 经 `from_kuid_munged()` 按读取者的 user 命名空间显示;三个时间是 1970 起的秒数。proc 文件系统本身的机制见 [14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md)。

## 6. 与其他模块的交互

### 6.1 IPC 通用层(01 篇)

`msg_ids(ns)`(`ipc/msg.c:100(msg_ids)`)展开为 `ns->ids[IPC_MSG_IDS]`(`ipc/util.h:124(IPC_MSG_IDS)`)。`msgget` 走 `ipcget()`/`ipcget_new()`/`ipcget_public()`(`ipc/util.c:670`、`ipc/util.c:339(ipcget_new)`、`ipc/util.c:397`);对象查找走 `ipc_obtain_object_idr()`/`ipc_obtain_object_check()`(`ipc/util.c:647(ipc_obtain_object_check)`,后者核对序列号);权限走 `ipcperms()`(`ipc/util.c:553(ipcperms)`);生命周期走 `ipc_addid()`/`ipc_rmid()`/`ipc_rcu_getref()`/`ipc_rcu_putref()`;`ipc_lock_object()`/`ipc_valid_object()` 只是 `q_perm.lock` 与 `!deleted` 的封装(`ipc/util.h:208(ipc_lock_object)`)。这些的细节由 [01-ipc-common.md](./01-ipc-common.md) 讲,本篇不展开。

### 6.2 调度器、唤醒与信号

- 消息队列**不用** wait queue:`q_senders`/`q_receivers` 是自己的链表,唤醒统一经 `wake_q`(`DEFINE_WAKE_Q`、`wake_q_add()`/`wake_q_add_safe()`、`wake_up_q()`,`kernel/sched/core.c:1146(wake_q_add)`、`kernel/sched/core.c:1169(wake_q_add_safe)`、`kernel/sched/core.c:1175(wake_up_q)`),保证在 `q_perm.lock` 释放之后再 `wake_up_process()`;见 [49-wait-queue.md](../sync/49-wait-queue.md) §2.5。
- 睡眠用的是裸 `schedule()` + `TASK_INTERRUPTIBLE`,不走 `schedule_timeout()`:SysV 消息队列没有超时。信号打断返回 `-ERESTARTNOHAND`,系统调用出口层根据是否有处理函数决定重启还是 `-EINTR`([58-signal.md](../process/58-signal.md)、[10-syscall.md](../syscall/10-syscall.md) §3.4)。进程退出时不会残留:等待节点都在它自己的内核栈上,而且此刻它正在系统调用里,不会同时退出([04-process.md](../process/04-process.md))。

### 6.3 LSM

`msg.c`/`msgutil.c` 共调用八个钩子(`include/linux/security.h:545` 起):队列的 `security_msg_queue_alloc/free/associate/msgctl`、消息的 `security_msg_msg_alloc/free`,以及收发的 `security_msg_queue_msgsnd` / `security_msg_queue_msgrcv`(`security/security.c:3526(security_msg_queue_msgrcv)`)。`find_msg()` 与 `pipelined_send()` 都对**每条候选消息**调用 `msgrcv` 钩子,LSM 可以按消息的 security blob 拒绝接收;未启用 LSM 时这些钩子返回 0。

### 6.4 POSIX 消息队列(05 篇)

`ipc/mqueue.c` 不自己造消息结构,而是复用本篇的 `struct msg_msg` 与 `load_msg()`/`free_msg()`(例如 `ipc/mqueue.c:1043(do_mq_timedsend)` 调 `load_msg()`),差别只在排队策略(按优先级的红黑树)与等待方式(带超时)。详见 [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md)。

### 6.5 命名空间、sysctl 与 `ipc(2)` 多路复用(06 篇)

`current->nsproxy->ipc_ns` 决定用哪一份 `msg_ids` 与 `msg_ctl*`;新命名空间经 `msg_init_ns()`、退出经 `msg_exit_ns()`。`ipc(2)` 多路复用(`ipc/syscall.c:110`、compat 的 `ipc/syscall.c:205`)把 `MSGSND/MSGRCV/MSGGET/MSGCTL` 转给 `ksys_msgsnd()`/`ksys_msgrcv()`/`ksys_msgget()`/`ksys_old_msgctl()`,其中 `MSGRCV` 旧式参数用 `struct ipc_kludge` 传 `msgp`/`msgtyp`。详见 [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md)。

### 6.6 本系列文档索引

| 序号 | 文档 | 主题 |
| ---- | ---- | ---- |
| 00 | [00-ipc-overview.md](./00-ipc-overview.md) | 整体架构 |
| 01 | [01-ipc-common.md](./01-ipc-common.md) | 通用层 |
| 02 | [02-ipc-sysv-msg.md](./02-ipc-sysv-msg.md) | SysV 消息队列(本篇) |
| 03 | [03-ipc-sysv-sem.md](./03-ipc-sysv-sem.md) | SysV 信号量 |
| 04 | [04-ipc-sysv-shm.md](./04-ipc-sysv-shm.md) | SysV 共享内存 |
| 05 | [05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md) | POSIX 消息队列 |
| 06 | [06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md) | IPC 命名空间、sysctl、ipc(2) 多路复用与 compat |

## 7. 参考资料

- `ipc/msg.c` 文件头注释列出了历代作者的改造要点(threaded & wake-one semantics、sysctl 化、namespaces 支持);`ipc/msg.c:66(MSG_BARRIER)` 与 `ipc/mqueue.c:78(MQ_BARRIER)` 的注释是无锁返回路径的内存屏障说明。
- `include/uapi/linux/msg.h:55` 起的注释解释了 `MSGMNI`/`MSGMAX`/`MSGMNB` 默认值的来由(`MSGMAX` 取 `MSGMNB` 的一半以保证至少两条消息能进队列)。
- `Documentation/admin-guide/sysctl/kernel.rst:648`(`msgmax, msgmnb, and msgmni`)与 `Documentation/admin-guide/sysctl/kernel.rst:664`(`msg_next_id`)。
- `Documentation/filesystems/proc.rst:792`(`/proc/sysvipc` 条目)。
- `ipc/util.c` 中 `ipcget()`、`ipc_addid()`、`ipcctl_obtain_check()`、`ipc_parse_version()` 的 kerneldoc 注释(01 篇)。
- 相关文档:[01-ipc-common.md](./01-ipc-common.md)、[05-ipc-posix-mqueue.md](./05-ipc-posix-mqueue.md)、[06-ipc-namespace-sysctl.md](./06-ipc-namespace-sysctl.md);[49-wait-queue.md](../sync/49-wait-queue.md)、[20-rcu.md](../sync/20-rcu.md)、[55-percpu-sync.md](../sync/55-percpu-sync.md);[58-signal.md](../process/58-signal.md)、[61-cred.md](../process/61-cred.md)、[59-namespace.md](../process/59-namespace.md);[10-syscall.md](../syscall/10-syscall.md)、[09-user-kernel.md](../syscall/09-user-kernel.md)(`copy_from_user`/`copy_to_user`);[14-fs-pseudo-filesystems.md](../fs/14-fs-pseudo-filesystems.md);[13-mm-slub.md](../memory/13-mm-slub.md)。
