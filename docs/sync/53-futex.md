# 53 futex:用户态锁、PI 继承与 robust 清理

> **对应源码**:`kernel/futex/core.c`、`kernel/futex/waitwake.c`、`kernel/futex/requeue.c`、`kernel/futex/pi.c`、`kernel/futex/syscalls.c`、`kernel/futex/futex.h`、`include/linux/futex.h`、`include/linux/futex_types.h`、`include/uapi/linux/futex.h`
> **内核版本**:v7.3.9

## 1. 概述

pthread_mutex、condvar、二值信号量等用户态同步对象如果每次加锁/解锁都走系统调用,无竞争时的代价过高。futex(Fast Userspace muTEX,快速用户态互斥)把锁状态放在**用户态内存里的一个对齐的 32 位字**(futex word,当前实现只支持 32 位,见 `futex_flags_valid()` `kernel/futex/futex.h:90`):无竞争时用户态用一条原子指令(`cmpxchg`/`xchg`)完成,完全不进内核;发生竞争才通过 `futex(2)` 让内核把等待者挂到**哈希等待队列**上睡眠,释放方再调 `FUTEX_WAKE` 唤醒。内核不常驻维护任何 futex 对象,只有在有等待者时才临时分配 `struct futex_q`——这就是"用户态快路径 + 内核慢路径"。

内核只在三类时刻介入:

1. **等待与唤醒**:`FUTEX_WAIT`/`FUTEX_WAKE`(及 `BITSET` 变体)、条件变量用的 `REQUEUE`;
2. **优先级继承(PI,Priority Inheritance)**:`FUTEX_LOCK_PI`/`UNLOCK_PI`/`TRYLOCK_PI`/`LOCK_PI2`,底层复用 rtmutex,见 [19-lock.md](./19-lock.md);
3. **退出清理**:robust futex 在持锁线程死亡时把 `FUTEX_OWNER_DIED` 写回 futex word 并唤醒等待者。

`FUTEX_PRIVATE_FLAG`(bit 7,`include/uapi/linux/futex.h:26`)声明"这个 futex 只在本进程地址空间内使用":内核直接用 `(mm, address)` 作 key,跳过 GUP 与 inode 查找,并使用 per-mm 私有哈希表。不设置则为 shared futex,key 退化为 `(inode 序列号, 页偏移, 页内偏移)` 或 `(mm 序列号, 地址)`,需要 GUP 钉住页面来确定身份。

为什么比信号量更适合做用户态锁:SysV/POSIX 信号量的每次 P/V 都是系统调用,无竞争也要内核态往返;futex 把"状态"本身留在用户内存,内核只在冲突时介入。此外 futex word 的编码(TID、`FUTEX_WAITERS`、`FUTEX_OWNER_DIED`)允许用户态自己实现 trylock、robust list 与 PI 快路径,而不需要向内核"注册"锁对象(`Documentation/locking/robust-futexes.rst`、`Documentation/locking/pi-futex.rst`)。

v7.3.9 相对老版本的几个新点,本文都会覆盖:

- `CONFIG_FUTEX_PRIVATE_HASH`:per-mm 私有哈希表,`prctl(PR_FUTEX_HASH_SET_SLOTS)` 可调整;
- `FUTEX_ROBUST_UNLOCK`:内核替用户态"原子地"完成解锁 + 清 `list_op_pending`,消除 robust unlock 的竞争窗口(目前仅 x86 选中 `HAVE_FUTEX_ROBUST_UNLOCK`);
- futex2:`futex_waitv(2)`、`futex_wait(2)`、`futex_wake(2)`、`futex_requeue(2)`,支持 `FUTEX2_NUMA`/`FUTEX2_MPOL`;
- `FUTEX_LOCK_PI2`:`LOCK_PI` 的可选时钟版本(默认 `CLOCK_MONOTONIC`,可带 `CLOCK_REALTIME`)。

源码按职责拆成 5 个文件(`kernel/futex/Makefile`):

| 文件 | 职责 |
| ---- | ---- |
| `kernel/futex/core.c` | key 计算、全局/私有哈希表、入队/出队、robust 清理、退出状态机 |
| `kernel/futex/waitwake.c` | `FUTEX_WAIT`/`WAKE`/`WAKE_OP`、`futex_waitv` 的多路等待 |
| `kernel/futex/requeue.c` | `FUTEX_REQUEUE`/`CMP_REQUEUE`/`WAIT_REQUEUE_PI`/`CMP_REQUEUE_PI` |
| `kernel/futex/pi.c` | PI futex:pi_state 生命周期、`LOCK_PI`/`UNLOCK_PI` |
| `kernel/futex/syscalls.c` | `futex(2)`、`set/get_robust_list(2)`、futex2 四个系统调用 |

## 2. 关键数据结构

### 2.1 `union futex_key`:futex 的身份

`include/linux/futex.h:32`:

```c
union futex_key {
	/* For FUT_OFF_INODE */
	struct {
		u64 i_seq;
		unsigned long pgoff;
		unsigned int offset;
		/* unsigned int node; */
	} shared;

	/* For FUT_OFF_MMSHARED or private */
	struct {
		union {
			struct mm_struct *mm; /* for private */
			u64 mm_seq; /* for FUT_OFF_MMSHARED */
		};
		unsigned long address;
		unsigned int offset;
		/* unsigned int node; */
	} private;

	struct {
		u64 ptr;
		unsigned long word;
		unsigned int offset;
		unsigned int node;	/* NOT hashed! */
	} both;
};
```

`offset` 是页内偏移,天然 4 字节对齐,于是低两位被复用为 key 的类型标签(`include/linux/futex.h:29-30`):`00` private(不持有 inode/mm 引用)、`01` `FUT_OFF_INODE`(文件页,按 `i_seq + pgoff`)、`10` `FUT_OFF_MMSHARED`(共享映射里的匿名页,按 `mm_seq + address`)。`both` 视图让 `futex_match()`(`kernel/futex/futex.h:272`)只需比较 `word`/`ptr`/`offset` 三个字段即可判定两个 key 是否相等;`futex_key_is_private()`(`:137`)则只看 `offset` 的低两位。`node` 注释 "NOT hashed!" 指它不参与 jhash 输入,而是决定用哪个 NUMA 节点的哈希表。

### 2.2 `struct futex_hash_bucket` 与两张哈希表

`kernel/futex/futex.h:151`:

```c
struct futex_hash_bucket {
	atomic_t waiters;
	spinlock_t lock;
	struct plist_head chain;
} ____cacheline_aligned_in_smp;
```

- `chain`:优先级链表(plist)。入队时取 `min(current->normal_prio, MAX_RT_PRIO)` 作优先级(`__futex_queue()`,`kernel/futex/core.c:869`),RT 线程按 `normal_prio` 排在前面,普通线程统一用 `MAX_RT_PRIO` 落在 FIFO 段;
- `waiters`:供唤醒侧**无锁读**的计数,配合 `smp_mb()` 让 `FUTEX_WAKE` 在无等待者时不拿 `hb->lock` 就返回;
- `lock`:保护 `chain`,并串行化"读 futex word + 入队"与"改 word + 唤醒"两个方向。

哈希表有两张(`kernel/futex/core.c`):

- **全局表**:`__futex_queues[nr_node_ids]`(`kernel/futex/core.c:60`),每个 NUMA 节点一张,大小为 `256 * num_possible_cpus() / num_possible_nodes()` 向上取 2 的幂(`:2103`),由 `futex_init()`(`:2094`)在 `core_initcall` 中分配;`__futex_mask`/`__futex_shift` 是通过 `runtime_const` 修补的掩码与移位。
- **私有表**:`struct futex_private_hash`(`kernel/futex/core.c:67`):

```c
struct futex_private_hash {
	int		state;		/* FR_PERCPU / FR_ATOMIC:引用计数模式 */
	unsigned int	hash_mask;	/* 0 表示未启用,回落到全局表 */
	struct rcu_head	rcu;
	void		*mm;
	bool		custom;		/* 用户通过 prctl 指定大小 */
	struct futex_hash_bucket queues[];
};
```

每个 `mm_struct` 持有 `struct futex_mm_data futex`(`include/linux/mm_types.h:1282`),其中 `phash`(`struct futex_mm_phash`,`include/linux/futex_types.h:45`)包含 `mutex lock`、`__rcu hash`(当前表)、`hash_new`(待切换表)以及 per-CPU `ref` + `atomic` 双计数器(类 percpu-refcount);`unique_id` 是 `FUT_OFF_MMSHARED` key 的来源。

```text
mm->futex.phash.hash (RCU)                全局 __futex_queues[node]
        │                                         │
        ▼                                         ▼
futex_private_hash                       futex_hash_bucket[hash & mask]
  state / hash_mask / mm                     ┌───────────────────────┐
  queues[0..hash_mask] ─┐                    │ waiters  (atomic_t)   │
                        │                    │ lock     (spinlock_t) │
                        ▼                    │ chain    (plist_head) │
              futex_hash_bucket              └───────────▲───────────┘
              ┌───────────────────────┐                   │
              │ waiters / lock / chain│                   │
              └───────────▲───────────┘                   │
                          │  同一 key 的多个 futex_q 按优先级挂在 chain 上
        futex_q ─ plist_node ─┘   (不同 key 碰撞到同桶,靠 futex_match() 过滤)
```

### 2.3 `struct futex_q`:每个等待者一个

`kernel/futex/futex.h:208`:

```c
struct futex_q {
	struct plist_node list;
	struct task_struct *task;
	spinlock_t *lock_ptr;		/* 指向所在 hb->lock,可能因 rehash/requeue 改变 */
	futex_wake_fn *wake;		/* 默认 futex_wake_mark,waitv 也用它 */
	void *wake_data;
	union futex_key key;
	struct futex_pi_state *pi_state;	/* PI futex 专用 */
	struct rt_mutex_waiter *rt_waiter;	/* requeue_pi 专用 */
	union futex_key *requeue_pi_key;
	u32 bitset;
	atomic_t requeue_state;		/* Q_REQUEUE_PI_* 状态机 */
	struct futex_private_hash *drop_fph;	/* 给 PI 唤醒路径保留的私有哈希引用 */
#ifdef CONFIG_PREEMPT_RT
	struct rcuwait requeue_wait;
#endif
} __randomize_layout;
```

头文件注释里对"已唤醒"的定义是理解所有唤醒路径的钥匙:`q` 被认为已唤醒当且仅当 `plist_node_empty(&q->list) || q->lock_ptr == NULL`,且顺序永远是**先从链表删除,再清 `lock_ptr`**(`__futex_wake_mark()`,`kernel/futex/waitwake.c:110`)。`futex_q_init`(`kernel/futex/requeue.c:60`)给出默认值:`wake = futex_wake_mark`、`bitset = FUTEX_BITSET_MATCH_ANY`、`requeue_state = Q_REQUEUE_PI_NONE`。

### 2.4 `struct futex_pi_state`:用户态锁到 rtmutex 的桥

`kernel/futex/futex.h:160`:

```c
struct futex_pi_state {
	struct list_head list;		/* 挂到 owner->futex.pi_state_list */
	struct rt_mutex_base pi_mutex;	/* 真正的 PI 对象 */
	struct task_struct *owner;
	refcount_t refcount;
	union futex_key key;
} __randomize_layout;
```

第一个等待者到来时由 `alloc_pi_state()`(`kernel/futex/pi.c:36`)从 `current->futex.pi_state_cache` 取一个(每个 task 缓存一个,`refill_pi_state_cache()` 预分配,`kernel/futex/pi.c:13`),`rt_mutex_init_proxy_locked()` 把 rtmutex 初始化为"已被 owner 持有"(`kernel/locking/rtmutex_api.c:278`)。`list` 把 pi_state 挂到**持有者**的 `task_struct.futex.pi_state_list` 上,持有者退出时 `exit_pi_state_list()` 据此遍历并 `rt_mutex_futex_unlock()`。

### 2.5 robust list 与 futex_waitv(用户态 ABI)

`include/uapi/linux/futex.h:143`、`:155`:

```c
struct robust_list {
	struct robust_list __user *next;	/* bit0 = FUTEX_ROBUST_MOD_PI */
};

struct robust_list_head {
	struct robust_list list;		/* 空时指向自身 */
	long futex_offset;			/* entry → futex word 的相对偏移 */
	struct robust_list __user *list_op_pending;	/* 正在操作的 entry */
};
```

futex word 的高两位是 `FUTEX_WAITERS`(`0x80000000`)与 `FUTEX_OWNER_DIED`(`0x40000000`),低 30 位 `FUTEX_TID_MASK` 是持有者 TID(`include/uapi/linux/futex.h:185-198`)。链表长度上限 `ROBUST_LIST_LIMIT = 2048`(`:204`),防止恶意构造的环。

`struct futex_waitv`(`include/uapi/linux/futex.h:122`)是 futex2 向量化等待的元素:`val`、`uaddr`(u64)、`flags`(低 2 位 size,bit2 NUMA,bit3 MPOL,bit7 PRIVATE)、`__reserved`。数组上限 `FUTEX_WAITV_MAX = 128`(`:113`)。

### 2.6 per-task 字段与退出状态

`struct futex_sched_data`(`include/linux/futex_types.h:23`)嵌在 `task_struct`(`include/linux/sched.h:1366`):`robust_list`/`compat_robust_list`、`pi_state_list`、`pi_state_cache`、`exit_mutex`、`state`。`state` 取 `FUTEX_STATE_OK/EXITING/DEAD`(`include/linux/futex.h:64`),由 `futex_init_task()`(`:69`)在 `copy_process()` 中初始化(`kernel/fork.c:2379`)。它告诉 PI 等待者"owner 是否正在退出",详见 §3.7。

## 3. 核心流程

### 3.1 操作码与分发

`futex(2)` 的 `op` 低 7 位是命令,`FUTEX_CMD_MASK`(`include/uapi/linux/futex.h:31`)把它与 `FUTEX_PRIVATE_FLAG`/`FUTEX_CLOCK_REALTIME`/`FUTEX_ROBUST_UNLOCK`/`FUTEX_ROBUST_LIST32` 四个 flag 位分开。`do_futex()`(`kernel/futex/syscalls.c:108`)先做两项合法性检查——`FLAGS_CLOCKRT` 只允许 `WAIT_BITSET`/`WAIT_REQUEUE_PI`/`LOCK_PI2`(`:114`),`FLAGS_ROBUST_UNLOCK` 只允许 `WAKE`/`WAKE_BITSET`/`UNLOCK_PI`(`:121`)——再按命令分发(`:129-159`):

| 命令 | 处理函数 | 说明 |
| ---- | -------- | ---- |
| `FUTEX_WAIT` / `WAIT_BITSET` | `futex_wait()` | `WAIT` 等价于 bitset 全 1(`:129`) |
| `FUTEX_WAKE` / `WAKE_BITSET` | `futex_wake()` | `val` = 唤醒数,`val3` = bitset;`uaddr2` 被复用为 `pop`(pending op 指针) |
| `FUTEX_REQUEUE` / `CMP_REQUEUE` | `futex_requeue()` | `val` = wake 数,`val2` = requeue 数(经 `timeout` 参数位置传入) |
| `FUTEX_WAKE_OP` | `futex_wake_op()` | 对 `uaddr2` 原子执行 op,按比较结果唤醒 `uaddr1`/`uaddr2` |
| `FUTEX_LOCK_PI` / `LOCK_PI2` / `TRYLOCK_PI` | `futex_lock_pi()` | `LOCK_PI` 强制 `FLAGS_CLOCKRT`(`:146`,历史 ABI);`LOCK_PI2` 才可按 flag 选时钟 |
| `FUTEX_UNLOCK_PI` | `futex_unlock_pi()` | `uaddr2` 被复用为 `pop` |
| `WAIT_REQUEUE_PI` / `CMP_REQUEUE_PI` | `futex_wait_requeue_pi()` / `futex_requeue(..., 1)` | 条件变量 + PI mutex |

`futex_to_flags()`(`kernel/futex/futex.h:47`)把 `op` 翻译成内部 `FLAGS_SIZE_32 | FLAGS_SHARED | FLAGS_CLOCKRT | FLAGS_ROBUST_UNLOCK | ...`;注意是**没有** `FUTEX_PRIVATE_FLAG` 才置 `FLAGS_SHARED`。

### 3.2 `get_futex_key()`:private / shared 分流

`kernel/futex/core.c:514(get_futex_key)` 的流程:

1. 检查自然对齐(`address % size == 0`,`:535`)与 `access_ok()`(`:539`);`FLAGS_NUMA` 时 size 翻倍,第二个 word 存 node(`:529`)。
2. NUMA/MPOL 解析 node:`FUTEX2_NUMA` 从用户内存读 node 并校验(`:547`),缺省用 `numa_node_id()` 写回;`FUTEX2_MPOL` 走 `futex_mpol()` 读 VMA 的 mempolicy(`:559`,实现于 `:339`,先用 `mmap_lock_speculate_*()` 无锁探测,失败再拿 `mmap_read_lock`)。
3. **private 快路径**(`:583-597`):`key->private.mm = mm; key->private.address = address; return 0;`——不查 VMA、不 GUP。mm 在系统调用期间不会消失,所以 key 里的裸指针是安全的。
4. **shared 慢路径**:`get_user_pages_fast(address, 1, FOLL_WRITE, &page)`(`:604`,`mm/gup.c:3304`);写权限失败且操作只需读(`FUTEX_READ`)时退回只读 GUP 并记 `ro = 1`(`:609-611`)。随后看 `folio->mapping`:
   - 匿名页:`offset |= FUT_OFF_MMSHARED`,`mm_seq = get_object_id(&mm->futex.unique_id)`,`address`(`:692-694`);只读匿名页被拒绝;
   - 文件页:`offset |= FUT_OFF_INODE`,`i_seq = get_inode_sequence_number(inode)`,`pgoff = page_pgoff()`(`:727-729`);inode 在 RCU 读锁下访问,`folio->mapping` 复核不一致则 `goto again`;
   - `mapping == NULL`(ZERO 页、被 truncate/holepunch、shmem 换出):锁 folio 判断,是 swapcache 则重试,否则 `-EFAULT`(`:661-670`)。
5. `folio_put()` 释放 GUP 引用——key 里**不保留页引用**,只保留 `(i_seq, pgoff, offset)` 或 `(mm_seq, address, offset)`。

对象序列号 `get_object_id()`(`kernel/futex/core.c:447`)是机器级单调递增的 u64,首次访问 `inode->i_sequence`(`include/linux/fs.h:841`)或 `mm->futex.unique_id` 时分配。注释指出:inode 被驱逐再读入会得到新序号,只会造成**假阴性**(匹配不上),不会假阳性,这对 PI futex 至关重要。

### 3.3 `__futex_hash()` / `futex_hash()`

`__futex_hash()`(`kernel/futex/core.c:374`):

```c
	if (node == FUTEX_NO_NODE && futex_key_is_private(key)) {
		if (!fph)
			fph = rcu_dereference(key->private.mm->futex.phash.hash);
		if (fph && fph->hash_mask) {
			if (fph_p)
				*fph_p = fph;
			return __futex_hash_private(key, fph);
		}
	}

	hash = jhash2((u32 *)key, offsetof(typeof(*key), both.offset) / sizeof(u32),
		      key->both.offset);
```

- private key 且 mm 已有私有表:`__futex_hash_private()` 只对 `address` 做 `jhash2(..., offset)`(`:159`)。表小、cache 局部性好,且不同进程的私有 futex 不再互相碰撞;
- 否则(或 NUMA futex):对 key 的 `ptr/word/offset` 做 `jhash2`(`include/linux/jhash.h:117`),hash 的高位选 NUMA 节点(`:404`),低位 `hash & __futex_mask` 选桶(`:410`)。

`futex_hash()`(`:266`)是对外入口:包在 RCU 读侧里,并通过 `futex_private_hash_get(fph)` 给私有表**加一个引用**;若表正处于"死亡"(`FR_ATOMIC` 且计数即将归零),就调用 `futex_pivot_hash()` 切换到新表后重试。调用方用 `CLASS(hbr, hbr)(&key)`(`DEFINE_CLASS(hbr, ...)`,`kernel/futex/futex.h:257`)取得 `{hb, fph}`,作用域结束时自动 `futex_private_hash_put()`。

**碰撞处理**:多个不同 key 可能落到同一个 `hb`,所以 `chain` 上每个 `futex_q` 都带 `key`,`futex_wake()` 用 `futex_match()` 过滤;同一 key 的多个等待者在同一 `chain` 上按优先级排列。所有对 `chain` 的访问都在 `hb->lock` 下。

### 3.4 `FUTEX_WAIT`:锁序与睡眠

```mermaid
sequenceDiagram
    participant W as 等待者 FUTEX_WAIT
    participant U as 用户内存 *uaddr
    participant HB as hb.lock / chain
    participant S as 调度器
    participant K as 唤醒者 FUTEX_WAKE
    W->>W: 用户态读到 val,判断需要等
    W->>W: get_futex_key() → futex_hash() → hb
    W->>W: futex_hb_waiters_inc(hb) + smp_mb (A)
    W->>HB: spin_lock(hb.lock)
    W->>U: futex_get_value_locked(&uval, uaddr)
    alt uval != val
        W->>HB: unlock, futex_hb_waiters_dec
        W-->>W: return -EWOULDBLOCK
    else 相等
        W->>W: set_current_state(TASK_INTERRUPTIBLE)
        W->>HB: plist_add(q) 入队, unlock
        W->>S: futex_do_wait() → schedule()
        Note over K,U: 写 *uaddr = newval,然后 sys_futex(WAKE)
        K->>K: futex_hb_waiters_pending(hb) + smp_mb (B)
        K->>HB: spin_lock
        K->>HB: 匹配 key/bitset → __futex_wake_mark: plist_del, lock_ptr=NULL
        K->>HB: unlock,然后 wake_up_q()
        S-->>W: 被唤醒
        W->>W: futex_unqueue(&q) == 0 → 已被唤醒,return 0
    end
```

- `futex_wait()`(`kernel/futex/waitwake.c:741`)先用 `futex_setup_timer()` 建立绝对超时(`FLAGS_CLOCKRT` 选 `CLOCK_REALTIME`,否则 `CLOCK_MONOTONIC`;`timer_slack_ns` 作 range),再进入 `__futex_wait()`(`:701`)。
- `__futex_wait()`:`futex_wait_setup()` 成功时 `hb->lock` 已释放、`q` 已入队 → `futex_do_wait()` 启动 hrtimer 并 `schedule()`(`:370-390`)→ 醒来后 `futex_unqueue()`:返回 0 表示别人已把我出队(真被唤醒),返回 1 表示自己出队(超时/信号/伪唤醒),依次判定 `-ETIMEDOUT`、伪唤醒 `goto retry`、`-ERESTARTSYS`(`:725-738`)。
- **锁序**:`futex_wait_setup()`(`:622`)的注释是 futex 正确性的核心——**先锁 hb,再读 `*uaddr`**。若先读后锁,唤醒者可能在"读"与"锁"之间改值并发现队列为空,等待者就会永远睡下去。
- **无锁快路径的内存序**:`futex_wake()` 在 `futex_hb_waiters_pending(hb) == 0` 时直接返回(`kernel/futex/waitwake.c:202`),这要求"等待者递增计数 + 读 word"与"唤醒者写 word + 读计数"之间有全屏障:即 `futex_hb_waiters_inc()` 里的 `smp_mb__after_atomic()`(`kernel/futex/futex.h:352`)与 `futex_hb_waiters_pending()` 里的 `smp_mb()`(`:367`)。`futex_q_lock()`(`kernel/futex/core.c:832`)因此**先递增计数再拿锁**,出错路径由 `futex_q_unlock()` 回退(`:850`)。该推理在 `kernel/futex/waitwake.c:13-108` 的头注释里有完整的 CPU0/CPU1 交错表。
- **超时与重启**:带超时且被信号打断时,`futex_wait()` 把参数存进 `current->restart_block.futex`(`include/linux/restart_block.h:31`)并 `set_restart_fn(restart, futex_wait_restart)`(`kernel/futex/waitwake.c:761-767`),信号处理完后由 `futex_wait_restart()`(`:773`)用**原始绝对时间**重启,避免相对超时被重复计时;无超时时直接返回 `-ERESTARTSYS`,由体系结构信号代码透明重启(见 [10-syscall.md](../syscall/10-syscall.md))。

### 3.5 `FUTEX_WAKE`

`futex_wake()`(`kernel/futex/waitwake.c:178`):

1. `bitset == 0` 非法;`get_futex_key(..., FUTEX_READ)`;
2. `FLAGS_ROBUST_UNLOCK` 时先 `futex_robust_unlock()`:用 `unsafe_atomic_store_release_user(0, uaddr)` 把 word 清零(release 语义),再 `futex_robust_list_clear_pending(pop)` 清 `list_op_pending`(`:155-169`);
3. `FLAGS_STRICT && !nr_wake` 直接返回 0(`:195`,futex2 的 `nr == 0` 严格语义;传统 `FUTEX_WAKE` 的 `val = 0` 按下面的循环实际会唤醒 1 个);
4. 取 `hb`,`futex_hb_waiters_pending()` 为 0 则返回;否则锁 `hb->lock`,遍历 `chain`:`futex_match(key)`、`bitset` 有交集、且不是 PI 等待者的,调用 `this->wake(&wake_q, this)`(即 `futex_wake_mark`,`:134`):`get_task_struct` → `__futex_wake_mark()` 出队并 `smp_store_release(&q->lock_ptr, NULL)` → `wake_q_add_safe()` 攒起来;
5. 解锁后 `wake_up_q()` 批量唤醒(`kernel/sched/core.c:1175`)——**先出队、后唤醒**,且唤醒在锁外进行,避免持自旋锁调用调度器。

`FUTEX_WAKE_OP`(`:278`)在两个 hb 都锁住后(`double_lock_hb()` 按地址排序避免 AB-BA),对 `uaddr2` 执行 `futex_atomic_op_inuser()`(`:229`,SET/ADD/OR/ANDN/XOR),再按比较结果唤醒 `uaddr1`/`uaddr2`。

### 3.6 requeue:`FUTEX_REQUEUE` / `CMP_REQUEUE` / `CMP_REQUEUE_PI`

`futex_requeue()`(`kernel/futex/requeue.c:390`)服务于 `pthread_cond_broadcast`:把等待在 condvar 上的线程整体"搬家"到 mutex 上,避免惊群。

- **普通 requeue**:先 `futex_hb_waiters_inc(hb2)`(让目标桶的 wake 侧看到即将到来的等待者,`:475`),`double_lock_hb(hb1, hb2)`,`CMP` 变体校验 `*uaddr1 == cmpval`(否则 `-EAGAIN`),然后遍历 `hb1->chain`:前 `nr_wake` 个调用 `wake()`,其余 `requeue_futex(this, hb1, hb2, &key2)`(`:76`)——从 `hb1` 删、向 `hb2` 加、`q->lock_ptr = &hb2->lock`、`q->key = key2`;两个 key 同桶时只改 key 不动链表(`:84`)。
- **requeue_pi**(`CMP_REQUEUE_PI`,对应 glibc 的 PI 版 `pthread_cond_signal`):要求 `nr_wake == 1`(`:441`),目标必须是 PI futex。核心是**在持有两把 hb 锁时替队首等待者"代理加锁"**:`futex_proxy_trylock_atomic()`(`:289`)→ `futex_lock_pi_atomic()`;成功则 `requeue_pi_wake_futex()`(`:238`)直接唤醒队首(`Q_REQUEUE_PI_LOCKED`);其余等待者先 `rt_mutex_start_proxy_lock()` 入 rtmutex 等待队列,再 `requeue_futex()` 搬到 hb2(`:656-674`)。这样 rtmutex 在任何时刻都有 owner,PI 链不会断。
- **等待者侧** `futex_wait_requeue_pi()`(`:797`)用 `q.requeue_state` 这个小型状态机(`Q_REQUEUE_PI_NONE/IGNORE/IN_PROGRESS/WAIT/DONE/LOCKED`,定义于 `:51-58`)与 requeue 侧同步,处理"超时/信号提前醒来"与"正在被 requeue"交错的情况;PREEMPT_RT 下 hb 锁会睡眠,所以用 `rcuwait` 等待(`:193`)而不是在 hb 锁上自旋(文件头注释 `:10-49` 有完整的状态迁移表)。

### 3.7 PI futex:TID 编码、加锁、解锁与退出

PI futex 的 word:`0` = 未锁,`TID` = 持有,`FUTEX_WAITERS | TID` = 持有且有内核等待者,`FUTEX_OWNER_DIED` 表示持有者死亡。用户态快路径:`cmpxchg(0 → TID)` 成功即拿到锁;解锁 `cmpxchg(TID → 0)` 成功则不进内核。

**加锁 `futex_lock_pi()`**(`kernel/futex/pi.c:988`):

1. 锁 hb 后调用 `futex_lock_pi_atomic()`(`:581`,详见 §4.5):在 hb 锁下读 word、判自死锁、找 `futex_top_waiter()`、置 `FUTEX_WAITERS` 并 `attach_to_pi_owner()` 建立 pi_state;返回 1 表示无人竞争直接拿到锁。
2. 否则 `__futex_queue()` 入队(`:1060`);`TRYLOCK` 走 `rt_mutex_futex_trylock()`(`:1063`);正常路径先拿 `wait_lock` 再放 `hb->lock`(`:1094-1095`),`__rt_mutex_start_proxy_lock()`(`kernel/locking/rtmutex_api.c:335`)把 `rt_waiter` 挂到 rtmutex 并**强制死锁检测**(`RT_MUTEX_FULL_CHAINWALK`),然后 `rt_mutex_wait_proxy_lock()`(`:420`)睡眠;
3. 醒来后 `rt_mutex_cleanup_proxy_lock()` 处理失败回滚,`fixup_pi_owner()`(`:942`)把用户态 TID 与 `pi_state->owner` 对齐(含被高优先级者"抢锁"的情况),最后 `futex_unqueue_pi()` 出队(`:1157`)。

**`attach_to_pi_owner()`**(`:456`)按 word 里的 TID `find_get_task_by_vpid()` 查到持有者,拒绝 kthread(`:476`),在 `p->pi_lock` 下检查 `p->futex.state`(`:491-494`):`EXITING` 则返回 `-EBUSY` 并把 task 存入 `exiting`,调用方 `wait_for_owner_exiting()` 等 `exit_mutex` 释放后重试(`kernel/futex/core.c:788`);对 private key 还要求 `p->mm == key->private.mm`(`:526`)。随后 `__attach_to_pi_owner()`(`:421`)分配 pi_state、`rt_mutex_init_proxy_locked(&pi_mutex, p)`、挂到 `p->futex.pi_state_list`。已存在等待者时改走 `attach_to_pi_state()`(`:255`),在 `wait_lock` 下复核 uval 并按注释里的 10 种状态表判定合法性(`:108-162`)。

**解锁 `futex_unlock_pi()`** → `__futex_unlock_pi()`(`:1196`):校验 `(uval & FUTEX_TID_MASK) == vpid`(否则 `-EPERM`),锁 hb;若有 top waiter,则在 `wait_lock` 下 `wake_futex_pi()`(`:680`):`cmpxchg` 把 word 改为 `FUTEX_WAITERS | 新 owner TID`(`:699`),`pi_state_update_owner()` 过户,`__rt_mutex_futex_unlock()`(`kernel/locking/rtmutex_api.c:206`)选出下一个等待者并返回是否需要 `rt_mutex_postunlock()` 做 deboost + 唤醒。无等待者则 `cmpxchg(uval → 0)`(`:1323`)。

```mermaid
flowchart LR
    H["高优先级任务 H<br/>FUTEX_LOCK_PI 阻塞"] -->|"rt_waiter 挂到<br/>pi_state.pi_mutex"| RT["rt_mutex_base<br/>owner = L"]
    RT -->|"task_blocks_on_rt_mutex<br/>rt_mutex_adjust_prio_chain"| L["低优先级任务 L<br/>futex word = TID_L"]
    L -.->|"继承 H 的优先级"| L
    M["中优先级任务 M"] -. "无法抢占 L" .-> L
    L -->|"FUTEX_UNLOCK_PI<br/>wake_futex_pi"| RT2["word = WAITERS + TID_H<br/>pi_state.owner = H"]
    RT2 --> H
    L -.->|"deboost 恢复原优先级"| L
```

**退出**:持锁者死亡时,robust 清理对 PI futex 只置 `FUTEX_OWNER_DIED`,不唤醒(`handle_futex_death()` 中 `pi` 为真时跳过 `futex_wake`,`kernel/futex/core.c:1119`);真正唤醒由 `exit_pi_state_list()`(`:1353`)完成:遍历 `pi_state_list`,`rt_mutex_futex_unlock()` 把 rtmutex 交给下一个等待者,该等待者的 `fixup_pi_owner()` 再把 word 的 TID 换成自己并保留 `OWNER_DIED`。

### 3.8 robust futex:`set_robust_list()` 与 `exit_robust_list()`

- **注册**:`set_robust_list(head, len)`(`kernel/futex/syscalls.c:28`)只校验 `len == sizeof(struct robust_list_head)`,存 `current->futex.robust_list`;`get_robust_list()`(`:94`)需要 `ptrace_may_access(PTRACE_MODE_READ_REALCREDS)` 并在 `exec_update_lock` 读锁下读取。compat 任务有独立的 `compat_robust_list`(`:481`)。
- **用户态协议**(`Documentation/locking/robust-futex-ABI.rst`):加锁前先写 `list_op_pending = entry`,拿到锁后把 entry 链入链表,再清 `list_op_pending`;解锁对称。这样线程在任意一点死亡,内核都能通过"链表 + pending"覆盖所有**可能**持有的锁。
- **退出路径**:`exit_mm()`(`kernel/exit.c:558`)→ `mm_exit_exec_release()`(`kernel/fork.c:1496`)→ `futex_exit_exec_release()`(`kernel/futex/core.c:1568`):`futex_cleanup_begin()` 持 `exit_mutex` 并把状态切到 `EXITING`(`:1512`)→ `futex_cleanup()`(`:1467`)依次 `exit_robust_list()`、`compat_exit_robust_list()`、`exit_pi_state_list()` → `futex_cleanup_end()` 置 `DEAD` 并释放 `exit_mutex`(`:1539`)。exec 走同一路径(`fs/exec.c:859`),切换到新 mm 后 `futex_exec_done()` 恢复 `OK`(`fs/exec.c:911`)。
- **`exit_robust_list()`**(`:1151`):读链表头、`futex_offset`、`list_op_pending`,最多走 `ROBUST_LIST_LIMIT` 项(`:1200`),任何读失败都**静默放弃**(用户态链表不可信);先取下一项再处理当前项,`entry != pending` 才处理(`:1188`),最后单独处理 pending(`:1207`)。
- **`handle_futex_death()`**(`:980`):
  - `owner = uval & FUTEX_TID_MASK`(`:1064`)不是自己 → 通常直接返回;但若 `pending_op && !pi && (!owner || !(uval & FUTEX_WAITERS))` 则补一次 `futex_wake()`(`:1066-1070`),解决"被唤醒的等待者还没拿到锁/还没置 WAITERS 就死了"造成的丢失唤醒;
  - 是自己 → `mval = (uval & FUTEX_WAITERS) | FUTEX_OWNER_DIED`(`:1084`),`futex_cmpxchg_value_locked()` 写回(页错误用 `fault_in_user_writeable()` 修,`-EAGAIN` 重试,`:1095-1110`);
  - 非 PI 且原来有 `FUTEX_WAITERS` → `futex_wake()` 唤醒一个(`:1119`)。

### 3.9 `FUTEX_ROBUST_UNLOCK`:把"解锁 + 清 pending"做成原子

用户态 robust unlock 的竞争窗口:`cmpxchg(TID→0)` 成功后、`list_op_pending = NULL` 之前被信号杀死,内核退出清理会访问一个可能已被 munmap 的 pending 地址(UAF,见 `Documentation/locking/robust-futex-ABI.rst` "Robust release is racy")。v7.3.9 的解法分两路:

- **无竞争路径(vDSO)**:`__vdso_futex_robust_list64_try_unlock()`/`..._list32_try_unlock()`(`include/vdso/futex.h`)做 `cmpxchg(lock, &tid, 0); *pop = NULL;`。若 cmpxchg 成功而任务恰在清 `pop` 前被信号打断,返回用户态时 `__exit_to_user_mode_loop()`(`kernel/entry/common.c:42`)会在投递信号前调用 `futex_fixup_robust_unlock(regs)`(`kernel/entry/common.c:65`):它检查 `ip` 是否落在 vDSO 映射时登记的临界区(`futex_set_vdso_cs_range()`,`arch/x86/entry/vdso/vma.c:88`;x86 用 `regs->dx` 与 `ZF` 取出 pop 地址,`arch/x86/include/asm/futex_robust.h:7`),是则 `futex_robust_list_clear_pending()` 补清。
- **有竞争路径(系统调用)**:用户态带 `FUTEX_ROBUST_UNLOCK` 调 `futex(FUTEX_WAKE | ...)`/`FUTEX_WAKE_BITSET`/`FUTEX_UNLOCK_PI`,`uaddr2` 传 `pop`。内核在 `futex_wake()` 里 `futex_robust_unlock()` 先 `store_release(0)` 再清 pending,然后才唤醒(`kernel/futex/waitwake.c:155`);`FUTEX_UNLOCK_PI` 则在 `__futex_unlock_pi()` 成功后清(`kernel/futex/pi.c:1360`)。`FUTEX_ROBUST_LIST32` 用于 compat 任务的 32 位 pop 指针(`futex_robust_list_clear_pending()`,`kernel/futex/core.c:1438`)。

### 3.10 futex2:`futex_waitv()` / `futex_wait()` / `futex_wake()` / `futex_requeue()`

四个新系统调用(`arch/x86/entry/syscalls/syscall_64.tbl`:449/454/455/456),全部复用现有核心函数:

| 系统调用 | 实现 | 关键点 |
| -------- | ---- | ------ |
| `futex_waitv(waiters, nr, flags, timeout, clockid)` | `kernel/futex/syscalls.c:321` → `futex_wait_multiple()` | `nr ∈ [1, 128]`,`futex_parse_waitv()`(`:223`)逐项校验 flags;超时为**绝对时间**,clockid 只能是 `CLOCK_MONOTONIC`/`CLOCK_REALTIME`(`futex2_setup_timeout()`,`:258`);返回被唤醒元素的索引 |
| `futex_wait(uaddr, val, mask, flags, timeout, clockid)` | `:401` → `__futex_wait()` | 等价于 `FUTEX_WAIT_BITSET`,但 flags 里带 size/NUMA/MPOL |
| `futex_wake(uaddr, mask, nr, flags)` | `:369` → `futex_wake(FLAGS_STRICT \| flags)` | `nr == 0` 严格不唤醒 |
| `futex_requeue(waiters[2], flags, nr_wake, nr_requeue)` | `:445` → `futex_requeue()` | 两个元素 flags 必须相同,`waiters[0].val` 作 cmpval |

flags 布局(`include/uapi/linux/futex.h:85-93`):低 2 位 size(`FUTEX2_SIZE_U8/U16/U32/U64`)、bit2 `FUTEX2_NUMA`、bit3 `FUTEX2_MPOL`、bit7 `FUTEX2_PRIVATE`;`FUTEX2_VALID_MASK`(`kernel/futex/futex.h:66`)之外的位必须为 0。但 `futex_flags_valid()`(`:90`)当前**只接受 32 位**("Only 32bit futexes are implemented -- for now",`:99`),其他 size 返回 `-EINVAL`;NUMA 时还要保证 word 能表示所有 node id(`:106-112`)。

`futex_wait_multiple_setup()`(`kernel/futex/waitwake.c:431`)的难点在注释里:入队多个 futex 时不能持着上一把 hb 锁去做下一个 `get_futex_key()`(它会 GUP 睡眠),而 `set_current_state()` 又必须在入队前完成。所以分两步:先为所有元素算好 key(`get_futex_key` 可睡眠),再 `set_current_state(TASK_INTERRUPTIBLE|TASK_FREEZABLE)`(`:470`),然后逐个 `futex_q_lock → 读值 → futex_queue()`(每个桶锁完即放,`:479-491`)。任一元素值不匹配或页错误,就 `futex_unqueue_multiple()` 回滚已入队的;若回滚时发现某个已被唤醒,返回该索引而不是错误(`:504-506`)。

## 4. 关键代码走读

### 4.1 `kernel/futex/core.c:583(get_futex_key)`:private 快路径

```c
	if (!fshared) {
		/*
		 * On no-MMU, shared futexes are treated as private, therefore
		 * we must not include the current process in the key. Since
		 * there is only one address space, the address is a unique key
		 * on its own.
		 */
		if (IS_ENABLED(CONFIG_MMU))
			key->private.mm = mm;
		else
			key->private.mm = NULL;

		key->private.address = address;
		return 0;
	}
```

- 前面已通过 `access_ok()` 保证地址在用户空间范围内,但**没有**检查页是否映射——futex word 的实际读写由后面 `futex_get_value_locked()` 的 `get_user()` 完成,缺页返回 `-EFAULT` 后由 `futex_wait_setup()` 丢锁再 `get_user()` 触发缺页重试(`kernel/futex/waitwake.c:661-671`)。
- NOMMU 下共享 futex 也按 private 处理,`mm` 置 NULL 避免把进程身份混进 key。
- `FLAGS_SHARED` 在 `!CONFIG_MMU` 时定义为 0(`kernel/futex/futex.h:29-36`),让编译器把共享路径整体优化掉。

同函数的共享路径,`kernel/futex/core.c:682-694` 与 `:727-729`:

```c
	if (folio_test_anon(folio)) {
		/* ... 只读匿名页拒绝 ... */
		key->both.offset |= FUT_OFF_MMSHARED;
		key->private.mm_seq = get_object_id(&mm->futex.unique_id);
		key->private.address = address;
	} else {
		struct inode *inode;
		/* ... RCU 读锁下复核 folio->mapping 与 mapping->host ... */
		key->both.offset |= FUT_OFF_INODE; /* inode-based key */
		key->shared.i_seq = get_inode_sequence_number(inode);
		key->shared.pgoff = page_pgoff(folio, page);
		rcu_read_unlock();
	}
```

为什么共享匿名页也要用 mm 序列号:两个进程通过 `fork` + `MAP_SHARED|MAP_ANONYMOUS` 看到同一个物理页,但 `MAP_SHARED` 的映射语义要求 futex 挂到"对象"而非进程;用"mm 的唯一 id + 地址"既避免持有 mm 引用,又让 mm 销毁后 key 自然失效。文件页则必须用 `pgoff`,因为同一文件在不同进程里可以映射到不同虚拟地址。

### 4.2 `kernel/futex/waitwake.c:622(futex_wait_setup)`:锁序

```c
retry_private:
	if (1) {
		CLASS(hbr, hbr)(&q->key);
		auto hb = hbr.hb;

		futex_q_lock(q, hb);		/* waiters++ (A); lock hb */

		ret = futex_get_value_locked(&uval, uaddr);
		if (ret) {				/* 缺页:放锁后再触发 */
			futex_q_unlock(hb);
			__release(q->lock_ptr);
			ret = get_user(uval, uaddr);	/* 可睡眠 */
			if (ret)
				return ret;
			if (!(flags & FLAGS_SHARED))
				goto retry_private;
			goto retry;
		}

		if (uval != val) {
			futex_q_unlock(hb);
			__release(q->lock_ptr);
			return -EWOULDBLOCK;
		}
		/* ... requeue_pi 的 key2 相同检查 (:681) ... */
		if (task == current)
			set_current_state(TASK_INTERRUPTIBLE|TASK_FREEZABLE);
		futex_queue(q, hb, task);	/* 入队 + unlock hb */
	}
```

函数开头先 `get_futex_key()`(可睡眠,因为 shared 路径要 GUP),然后进入 `retry_private:` 段:

- **先锁 hb 再读 word**:读到的 `uval == val` 与入队在同一把 `hb->lock` 临界区内。唤醒者要么在锁前改了 word(我们读到新值,返回 `-EWOULDBLOCK`),要么在锁后发现我们已在 `chain` 上。
- `futex_get_value_locked()` 在 `pagefault_disable()` 下用 `get_user_inline()`(`kernel/futex/futex.h:302`);缺页时**释放 hb 锁**再 `get_user()` 触发缺页。shared futex 必须从头 `retry`(GUP 可能得到不同的页/inode),private 只需 `retry_private`。
- `set_current_state()` 必须在 `futex_queue()`(含 `spin_unlock`)之前:它自带 `smp_store_mb`,与解锁的屏障配对,保证不会丢失唤醒。
- `task == current` 的判断给 `futex_wait_multiple_setup()` 之类提前设置 state 的调用方留出余地。

### 4.3 `kernel/futex/waitwake.c:178(futex_wake)`:匹配循环

```c
	CLASS(hbr, hbr)(&key);
	auto hb = hbr.hb;

	/* Make sure we really have tasks to wakeup */
	if (!futex_hb_waiters_pending(hb))
		return ret;

	spin_lock(&hb->lock);

	plist_for_each_entry_safe(this, next, &hb->chain, list) {
		if (futex_match (&this->key, &key)) {
			if (this->pi_state || this->rt_waiter) {
				ret = -EINVAL;
				break;
			}

			/* Check if one of the bits is set in both bitsets */
			if (!(this->bitset & bitset))
				continue;

			this->wake(&wake_q, this);
			if (++ret >= nr_wake)
				break;
		}
	}

	spin_unlock(&hb->lock);
	wake_up_q(&wake_q);
	return ret;
```

- 前半段(`get_futex_key()` → `futex_robust_unlock()` → `FLAGS_STRICT` 检查)见 §3.5;`ret` 复用为"已唤醒计数",初始值是 `get_futex_key()` 的返回值 0。
- `_safe` 遍历是必要的:`this->wake()` 会把 `this` 从链表删除,并在锁释放后允许等待者释放 `futex_q`,必须先把 `next` 取好。
- PI 等待者被普通 `FUTEX_WAKE` 命中属于用户态错误(混用 PI 与非 PI),返回 `-EINVAL` 而不是唤醒——PI 必须经 `futex_unlock_pi()` 走 rtmutex。
- plist 的顺序保证高优先级等待者先被唤醒;同优先级的普通等待者按 FIFO。

### 4.4 `kernel/futex/core.c:887(futex_unqueue)`:`lock_ptr` 竞争与 RCU

```c
int futex_unqueue(struct futex_q *q)
{
	spinlock_t *lock_ptr;
	int ret = 0;

	/* RCU so lock_ptr is not going away during locking. */
	guard(rcu)();
retry:
	lock_ptr = READ_ONCE(q->lock_ptr);
	if (lock_ptr != NULL) {
		spin_lock(lock_ptr);
		/*
		 * q->lock_ptr can change between reading it and spin_lock(),
		 * causing us to take the wrong lock.  This corrects the race.
		 * ... It cannot, however, change back to the original value.
		 */
		if (unlikely(lock_ptr != q->lock_ptr)) {
			spin_unlock(lock_ptr);
			goto retry;
		}
		__futex_unqueue(q);

		BUG_ON(q->pi_state);

		spin_unlock(lock_ptr);
		ret = 1;
	}

	return ret;
}
```

- `q->lock_ptr` 在等待期间会被三类人改:(a) `requeue_futex()` 改成目标桶的锁;(b) `futex_rehash_private()` 私有哈希扩容时把 `futex_q` 搬到新桶(`kernel/futex/core.c:165`);(c) 唤醒者 `__futex_wake_mark()` 置 NULL。
- 旧桶(或旧私有表)的锁可能随 `kvfree_rcu()` 被释放,所以必须在 **RCU 读侧**内加锁(`guard(rcu)()`);`futex_q_lockptr_lock()`(`:932`)用同样的模式。这与 [19-lock.md](./19-lock.md) 中 "preempt_disable 即 RCU 读侧" 的关系一致,RCU 细节见 [20-rcu.md](./20-rcu.md)。
- "不会变回原值"是关键不变量:`lock_ptr` 的变化序列单调前进(requeue/rehash 都指向新对象),因此加锁后再比较一次就足够,不需要额外的版本号。
- 返回 1/0 的语义决定了 `__futex_wait()` 是"自己出队(超时/信号/伪唤醒)"还是"已被唤醒"。

### 4.5 `kernel/futex/pi.c:581(futex_lock_pi_atomic)`:hb 锁下的一次原子判定

```c
	if (futex_get_value_locked(&uval, uaddr))
		return -EFAULT;
	if ((unlikely((uval & FUTEX_TID_MASK) == vpid)))	/* 自死锁 */
		return -EDEADLK;

	top_waiter = futex_top_waiter(hb, key);
	if (top_waiter)
		return attach_to_pi_state(uaddr, uval, top_waiter->pi_state, ps);

	if (!(uval & FUTEX_TID_MASK)) {		/* 无持有者:接管,保留 OWNER_DIED */
		newval = uval & FUTEX_OWNER_DIED;
		newval |= vpid;
		if (set_waiters)
			newval |= FUTEX_WAITERS;
		ret = lock_pi_update_atomic(uaddr, uval, newval);
		if (ret) /* -EAGAIN:值已变,调用者重试 */
			return ret;
		if (set_waiters) {
			raw_spin_lock_irq(&task->pi_lock);
			__attach_to_pi_owner(task, key, ps);
			raw_spin_unlock_irq(&task->pi_lock);
		}
		return 1;
	}

	/* 第一个等待者:先置 WAITERS,再挂到 owner */
	newval = uval | FUTEX_WAITERS;
	ret = lock_pi_update_atomic(uaddr, uval, newval);
	if (ret)
		return ret;
	return attach_to_pi_owner(uaddr, newval, key, ps, exiting);
```

- 整个函数在 `hb->lock` 下运行,所以"读 word → 看 top waiter → cmpxchg"相对其他 `futex_lock_pi`/`futex_unlock_pi` 是原子的。
- 自死锁检测:word 的 TID 等于自己直接 `-EDEADLK`(`:606`)。
- **已有等待者**时不碰 word,直接挂到现成的 `pi_state`(`attach_to_pi_state()` 会再读一次 word 复核)。
- **无持有者但走进了系统调用**:通常是 `WAITERS`/`OWNER_DIED` 残留位让用户态 `cmpxchg(0→TID)` 失败;这里直接把 TID 写进去并保留 `OWNER_DIED`,返回 1。`set_waiters` 只在 requeue_pi 场景使用,它同时给 `task`(队首等待者)预建 pi_state。
- **有持有者且无等待者**:先置 `FUTEX_WAITERS`(`lock_pi_update_atomic()`,失败返回 `-EAGAIN` 让调用者重试),**再**找 owner 挂 pi_state。顺序不能反:先置 WAITERS 后,owner 的解锁快路径 `cmpxchg(TID→0)` 必然失败,被迫进入 `futex_unlock_pi()` 并阻塞在 `hb->lock` 上,直到我们挂好 pi_state 释放锁。

## 5. 配置与开关

| Kconfig | 位置 | 作用 |
| ------- | ---- | ---- |
| `CONFIG_FUTEX` | `init/Kconfig:1881` | futex 总开关,`default y`,仅 `EXPERT` 可关;关闭后 `do_futex()` 等退化为返回 `-EINVAL` 的内联桩(`include/linux/futex.h:98`),`kernel/Makefile:68` 不再编译 `kernel/futex/` |
| `CONFIG_FUTEX_PI` | `init/Kconfig:1891` | `depends on FUTEX && RT_MUTEXES`,默认 y;PI futex 与 requeue_pi。关闭后 `futex_lock_pi()` 等返回 `-ENOSYS`,`exit_pi_state_list()` 变空函数 |
| `CONFIG_FUTEX_PRIVATE_HASH` | `init/Kconfig:1896` | `depends on FUTEX && !BASE_SMALL && MMU`,默认 y;per-mm 私有哈希表 + `prctl(PR_FUTEX_HASH_SET_SLOTS/GET_SLOTS)`(`include/uapi/linux/prctl.h:385`,`kernel/sys.c:2888` → `futex_hash_prctl()`) |
| `CONFIG_FUTEX_MPOL` | `init/Kconfig:1901` | `depends on FUTEX && NUMA`,默认 y;`FUTEX2_MPOL` 从 VMA mempolicy 推导 node |
| `CONFIG_FUTEX_ROBUST_UNLOCK` | `init/Kconfig:1909` | `def_bool FUTEX && GENERIC_IRQ_ENTRY && RSEQ && HAVE_FUTEX_ROBUST_UNLOCK`;目前只有 x86 `select HAVE_FUTEX_ROBUST_UNLOCK`(`arch/x86/Kconfig:242`) |
| `CONFIG_FAIL_FUTEX` | `lib/Kconfig.debug:2093` | `depends on FAULT_INJECTION && FUTEX`;`should_fail_futex()`(`kernel/futex/core.c:96`)在 key 计算、PI 路径随机注入 `-EFAULT`;启动参数 `fail_futex=`,debugfs `fail_futex/ignore-private` |
| `CONFIG_PREEMPT_RT` | `kernel/Kconfig.preempt:92` | `hb->lock` 变成可睡眠的 rtmutex;`futex_q` 多一个 `rcuwait requeue_wait`(`kernel/futex/futex.h:222`),`futex_lock_pi()` 在调用 rtmutex 代理锁之前先放 hb 锁(`kernel/futex/pi.c:1094-1095`) |
| `CONFIG_BASE_SMALL` | `init/Kconfig:1874` | 打开后全局表固定 16 项(`kernel/futex/core.c:2101`),且私有哈希不可用 |

运行期:

- 私有哈希大小:`prctl(PR_FUTEX_HASH_SET_SLOTS, n)` 要求 n 为 2 的幂或 0;`0` 表示永久改用全局表,之后 custom 请求返回 `-EBUSY`(`futex_hash_allocate()`,`kernel/futex/core.c:1848`)。默认大小在创建 `CLONE_VM` 线程时按 `4 × min(线程数, 在线 CPU)` 取 2 的幂并夹在 `[16, 全局表大小]`(`futex_hash_allocate_default()`,`:1986`;调用点 `kernel/fork.c:2447`)。
- 启动日志 `futex hash table entries: ...`(`kernel/futex/core.c:2140`)可核对全局表规模。

## 6. 与其他模块的交互

- **GUP(`mm/gup.c`)**:shared futex 的 key 计算调用 `get_user_pages_fast()`(`mm/gup.c:3304`)钉住一页以稳定 `folio->mapping`/inode;写权限失败时退回只读。只取 key、不长期持页引用。详见 [48-mm-gup.md](../memory/48-mm-gup.md)。
- **rtmutex(`kernel/locking/rtmutex.c`、`kernel/locking/rtmutex_api.c`)**:PI futex 不自己实现 PI,而是把 `struct rt_mutex_base` 嵌进 `futex_pi_state`,通过 `rt_mutex_init_proxy_locked()`、`__rt_mutex_start_proxy_lock()`、`rt_mutex_wait_proxy_lock()`、`__rt_mutex_futex_unlock()` 等 "futex variants"(不走 cmpxchg 快路径)操作;优先级链由 `task_blocks_on_rt_mutex()`(`kernel/locking/rtmutex.c:1212`)→ `rt_mutex_adjust_prio_chain()`(`:686`)完成。详见 [19-lock.md](./19-lock.md) §3.5。
- **调度器**:`futex_do_wait()` 直接 `schedule()`(`kernel/sched/core.c:7403`);唤醒统一走 `wake_q` 机制,在锁外 `wake_up_q()`(`kernel/sched/core.c:1175`)批量 `wake_up_state()`(`:4588`),rtmutex 的 `rt_wake_q_head` 另带 deboost。plist 的优先级取 `min(current->normal_prio, MAX_RT_PRIO)`(`kernel/futex/core.c:869`),所以 RT 线程优先被唤醒。详见 [05-sched.md](../process/05-sched.md)。
- **mm**:`mm_struct.futex`(`include/linux/mm_types.h:1282`)承载私有哈希与 `unique_id`;`mm_init()` 调 `futex_mm_init()`(`kernel/fork.c:1104`),`__mmput()` 调 `futex_hash_free()`(`kernel/fork.c:1189`)释放 per-CPU 计数与哈希表;私有哈希的 resize 依赖 RCU(`get_state_synchronize_rcu()`、`kvfree_rcu()`、`call_rcu_hurry()`)保证旧表在所有读者离开后释放。
- **进程生命周期**:`copy_process()` → `futex_init_task()`(`kernel/fork.c:2379`);`exit_mm()` → `futex_exit_exec_release()`;`make_task_dead()` 的递归故障路径 → `futex_exit_recursive()`(`kernel/exit.c:1085`)直接置 `DEAD`;`exec()` 结束 → `futex_exec_done()`(`fs/exec.c:911`)。`mm_release()` 还会用 `do_futex(FUTEX_WAKE)` 唤醒等待 `clear_child_tid` 的父进程(`kernel/fork.c:1482`)。详见 [04-process.md](../process/04-process.md)、[06-task-struct.md](../process/06-task-struct.md)。
- **信号返回路径(`kernel/entry/common.c`)**:`FUTEX_ROBUST_UNLOCK` 依赖 `__exit_to_user_mode_loop()` 在投递信号前 `futex_fixup_robust_unlock(regs)`(`:65`),临界区地址由 vDSO 映射代码(`arch/x86/entry/vdso/vma.c:88`)登记到 `mm->futex.unlock.cs_ranges`。
- **NUMA/mempolicy**:`FUTEX2_NUMA` 的第二个 word 与 `FUTEX2_MPOL` 的 `vma_lookup()` + `mmap_lock_speculate_*()` 无锁探测(`kernel/futex/core.c:322`)。详见 [44-mm-numa.md](../memory/44-mm-numa.md)。
- **系统调用重启**:`restart_block.futex`(`include/linux/restart_block.h:31`)保存带超时的 `futex_wait()` 参数。详见 [10-syscall.md](../syscall/10-syscall.md)。

## 7. 参考资料

### 官方文档

- `Documentation/locking/pi-futex.rst` —— PI futex 的动机与用户态/内核态分工
- `Documentation/locking/robust-futexes.rst` —— robust futex 设计(为何不用 VMA 扫描)
- `Documentation/locking/robust-futex-ABI.rst` —— robust list 用户态协议、`list_op_pending`、"Robust release is racy" 与 `FUTEX_ROBUST_UNLOCK`
- `Documentation/locking/futex-requeue-pi.rst` —— `requeue_pi` 的动机与 proxy lock 接口
- `Documentation/userspace-api/futex2.rst` —— futex2 系统调用与 `struct futex_waitv`

### 相关文档

- [19-lock.md](./19-lock.md) —— 锁机制:rtmutex 的优先级继承链、PREEMPT_RT 下 `spinlock_t` 的语义
- [20-rcu.md](./20-rcu.md) —— RCU:`futex_unqueue()` 的 `guard(rcu)`、私有哈希表的 `kvfree_rcu()` 回收
- [48-mm-gup.md](../memory/48-mm-gup.md) —— GUP:`get_user_pages_fast()` 与 FOLL_WRITE
- [05-sched.md](../process/05-sched.md) —— 调度器:`wake_q`、`schedule()`
- [10-syscall.md](../syscall/10-syscall.md) —— 系统调用:`restart_block` 与 `-ERESTARTSYS`
