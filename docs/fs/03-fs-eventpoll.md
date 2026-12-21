# 03 eventpoll:epoll 与 select/poll

> **对应源码**:`fs/eventpoll.c`、`fs/select.c`、`include/linux/eventpoll.h`、`include/linux/poll.h`
> **内核版本**:v7.3.9

## 1. 概述

epoll 是 Linux 的 I/O 多路复用机制:一个 epoll 实例(`struct eventpoll`)监视多个 fd,被监视文件的状态变化通过等待队列回调把对应的 `epitem` 挂入就绪链表,`epoll_wait()` 只需检查该链表,因此活跃连接数多时开销远低于 `select()`/`poll()` 的线性扫描。`fs/select.c` 提供传统 `select()`/`poll()`,每次调用都要遍历全部 fd 并重新安装等待队列项。epoll 还支持水平触发(LT,默认)与边缘触发(ET)、`EPOLLONESHOT`、嵌套 epoll 以及 `epoll_pwait2` 的超时精度。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct eventpoll` | `fs/eventpoll.c:295` | epoll 实例:`wq`(等待 `epoll_wait` 的任务)、`poll_wait`(被 epoll 自身 poll 时使用)、`rdllist`(就绪 epitem)、`rbr`(按 fd 的 RB 树)、`ovflist`(正在向用户复制事件时的溢出链表)、`lock`、`user`/`max_user_watches` |
| `struct epitem` | `fs/eventpoll.c:252` | 一个被监视的 (file, fd) 对:`ffd`、`event`、`rdllink`、`fllink`、`pwqlist`、`nwait` |
| `struct eppoll_entry` | `fs/eventpoll.c:229` | epitem 与被监视文件等待队列之间的桥:内嵌 `wait_queue_entry` 与 `wait_queue_head *whead` |
| `struct eventpoll_fops` | `fs/eventpoll.c:1381` | epoll 实例本身的文件操作(poll/read),使 epoll 可被嵌套 |

## 3. 核心流程

### 3.1 创建与注册

```text
epoll_create1(2)            fs/eventpoll.c:2540
  └─ eventpoll_init()       fs/eventpoll.c:3013 (fs_initcall, 分配 slab)
  └─ anon_inode_getfile("[eventpoll]")  绑定 eventpoll_fops
epoll_ctl(2)                fs/eventpoll.c:2765
  └─ do_epoll_ctl()         fs/eventpoll.c:2741
       ├─ ADD: ep_insert()  fs/eventpoll.c:1896
       ├─ DEL: ep_remove()  fs/eventpoll.c:1154
       └─ MOD: 修改 epitem->event 并重新检查就绪
```

`ep_insert()` 的关键步骤:分配 `epitem` → `ep_register_epitem()` 建立 fd→epitem 的 RB 树/链表 → 用 `init_poll_funcptr(&epq.pt, ep_ptable_queue_proc)` 初始化 poll_table → `ep_item_poll()` 对目标文件做一次 poll,回调 `ep_ptable_queue_proc()`(`fs/eventpoll.c:1609`)把 `eppoll_entry` 挂到文件的每个等待队列上并记录 `whead` → 若已有事件则把 epitem 加入 `rdllist` 并唤醒 `ep->wq`。

### 3.2 事件到达:回调路径

被监视文件的状态变化 → 其等待队列唤醒 → `ep_poll_callback()`(在 `fs/eventpoll.c` 中)→ 检查 `epitem->event.events` 与当前 revents → 把 epitem 挂入 `ep->rdllist`(若已在则不重复)→ 唤醒 `ep->wq` 与 `ep->poll_wait`。如果事件到达时 `epoll_wait` 正在向用户态复制(`ep->rdllist` 被取走),则挂入 `ovflist`,由 `ep_start_scan()`/`ep_done_scan()` 的两阶段处理避免丢失。

### 3.3 等待:`epoll_wait`

`ep_poll()`(`fs/eventpoll.c:2270`)循环:

1. `ep_events_available()` 检查 `rdllist` 是否非空(或 `ovflist` 非空),有则 `ep_try_send_events()` → `ep_send_events()`(`fs/eventpoll.c:2136`)把事件复制到用户数组。
2. 无事件:计算超时,`init_wait()` + `ep_autoremove_wake_function` 挂到 `ep->wq`,`TASK_INTERRUPTIBLE` 睡眠。
3. 被唤醒后重试;信号 pending 返回 `-EINTR`。

LT 与 ET 的区别在 `ep_send_events()` 中:LT 模式下,只要 `ep_item_poll()` 仍报告事件,就把 epitem 重新放回 `rdllist`;ET 模式(`EPOLLET`)只在状态变化时报告一次,应用必须一次把数据读完(或写到 `EAGAIN`)。`EPOLLONESHOT` 则在报告一次后禁用 epitem,需 `EPOLL_CTL_MOD` 重新武装。

### 3.4 select/poll

- `do_select()`(`fs/select.c:483`):对三组 fd_set 逐位调用 `do_pollfd()`(`fs/select.c:860`)安装等待队列项并收集 revents,全部遍历后无事件则在 `poll_wqueues` 上睡眠,被唤醒后重新扫描。
- `do_poll()`(`fs/select.c:883`):`poll(2)` 的实现,与 select 类似但使用 `pollfd` 数组。
- `core_sys_select()`(`fs/select.c:621`):select 的入口,处理 fd_set 拷贝。

## 4. 关键代码走读

### 4.1 `fs/eventpoll.c:1896(ep_insert)` 核心片段

```c
	/* Initialize the poll table using the queue callback */
	epq.epi = epi;
	init_poll_funcptr(&epq.pt, ep_ptable_queue_proc);

	/*
	 * Attach the item to the poll hooks and get current event bits.
	 * We can safely use the file* here because its usage count has
	 * been increased by the caller of this function.
	 */
	revents = ep_item_poll(epi, &epq.pt, 1);

	/* ep_ptable_queue_proc() signals allocation failure by clearing epq.epi. */
	if (unlikely(!epq.epi)) {
		ep_remove(ep, epi);
		return -ENOMEM;
	}

	/* Drop the new item onto the ready list if it is already ready. */
	spin_lock_irq(&ep->lock);

	ep_set_busy_poll_napi_id(epi);

	if (revents && !ep_is_linked(epi)) {
		list_add_tail(&epi->rdllink, &ep->rdllist);
		ep_pm_stay_awake(epi);

		if (waitqueue_active(&ep->wq))
			wake_up(&ep->wq);
		if (waitqueue_active(&ep->poll_wait))
			pwake++;
	}

	spin_unlock_irq(&ep->lock);
```

要点:注册时立刻做一次 poll,保证"注册前已就绪"的事件不会丢;`ep_is_linked()` 防止重复入链;`pwake` 延后到锁外唤醒嵌套 epoll 的等待者,避免锁内唤醒。

### 4.2 `fs/eventpoll.c:2270(ep_poll)` 等待循环

```c
	eavail = ep_events_available(ep);

	while (1) {
		if (eavail) {
			res = ep_try_send_events(ep, events, maxevents);
			if (res)
				return res;
		}

		if (timed_out)
			return 0;

		eavail = ep_busy_loop(ep);
		if (eavail)
			continue;

		if (signal_pending(current))
			return -EINTR;

		init_wait(&wait);
		wait.func = ep_autoremove_wake_function;

		spin_lock_irq(&ep->lock);
		__set_current_state(TASK_INTERRUPTIBLE);
		/* ... 检查后加入 ep->wq 并睡眠 ... */
```

要点:先尝试收集事件再睡眠,避免丢失唤醒;`ep_busy_loop()` 支持 `SO_BUSY_POLL` 的低延迟轮询;`ep_autoremove_wake_function` 保证唤醒后自动摘除等待项,多等待者时唤醒不会"吞掉"。

## 5. 配置与开关

| Kconfig / 参数 | 影响 |
| -------------- | ---- |
| `CONFIG_EPOLL` | 编译 `fs/eventpoll.c` |
| `/proc/sys/fs/epoll/max_user_watches` | 单用户可注册的 epitem 总数上限 |

## 6. 与其他模块的交互

- **等待队列**:epoll 完全构建在 `wait_queue_head`/`poll_table` 之上,见 [../sync/49-wait-queue.md](../sync/49-wait-queue.md)。
- **管道**:pipe 的 poll 回调通过 `pipe_poll()` 报告可读/可写,见 [02-fs-pipe-splice.md](./02-fs-pipe-splice.md)。
- **socket**:网络 socket 的 poll 与 epoll 是高性能服务器的基础,见 [../net/04-net-socket.md](../net/04-net-socket.md)。
- **anon_inodes**:epoll 实例通过 `anon_inode_getfile()` 创建,见 `fs/anon_inodes.c`。

## 7. 参考资料

- `Documentation/userspace-api/poll/epoll.rst`
- `fs/eventpoll.c` 文件头对 lock 嵌套与 `ep->lock`/`ep->mtx` 的说明
