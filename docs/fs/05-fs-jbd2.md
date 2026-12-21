# 05 JBD2:通用日志块设备层

> **对应源码**:`fs/jbd2/journal.c`、`fs/jbd2/transaction.c`、`fs/jbd2/commit.c`、`fs/jbd2/checkpoint.c`、`fs/jbd2/recovery.c`、`fs/jbd2/revoke.c`、`include/linux/jbd2.h`、`include/linux/journal-head.h`
> **内核版本**:v7.3.9

## 1. 概述

JBD2(Journaling Block Device v2)是 ext4(以及早期 ext3、OCFS2 等)使用的通用日志层:它把元数据块的修改先写入日志区域,再在合适时机写回原位置,从而在崩溃后通过重放日志保证一致性。JBD2 只负责"日志",不理解 ext4 的 inode/extent;ext4 通过 `handle_t` 向 JBD2 申请"我想改 N 个块",JBD2 负责事务槽位、日志空间预留、提交与检查点。日志既可以放在独立块设备上,也可以放在文件(inode)里。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `journal_t` = `struct journal_s` | `include/linux/jbd2.h:765` | 日志控制块:`j_running_transaction`/`j_committing_transaction`、`j_tail_sequence`/`j_tail`、`j_head`、`j_free`、`j_dev`/`j_inode`、`j_wbuf`、`j_checkpoint_mutex`、`j_state_lock` |
| `transaction_t` = `struct transaction_s` | `include/linux/jbd2.h:572` | 一个事务:`t_tid`、`t_state`(见下)、`t_buffers`/`t_forget`/`t_checkpoint_list`、`t_outstanding_credits`、`t_handle_count` |
| `handle_t` = `struct jbd2_journal_handle` | `include/linux/jbd2.h:498` | 一次原子修改的凭据:`h_transaction`、`h_buffer_credits`、`h_revoke_credits`、`h_reserved`、`h_journal`、`h_line_no` |
| `struct journal_head` | `include/linux/journal-head.h:22` | `buffer_head` 的日志影子:`b_jlist`(所在链表)、`b_transaction`、`b_next_transaction`、`b_committed_data`/`b_frozen_data` |

事务状态(`include/linux/jbd2.h:589` 起):`T_RUNNING` → `T_LOCKED` → `T_FLUSH` → `T_COMMIT` → `T_COMMIT_DFLUSH` → `T_COMMIT_JFLUSH` → `T_COMMIT_CALLBACK` → `T_FINISHED`。

## 3. 核心流程

### 3.1 挂载/初始化

- `jbd2_journal_init_dev()`(`fs/jbd2/journal.c:1641`)/`jbd2_journal_init_inode()`(`fs/jbd2/journal.c:1667`):创建 `journal_t`,读取日志超级块。
- `jbd2_journal_load()`(`fs/jbd2/journal.c:2062`):读入日志 superblock,必要时 `jbd2_journal_recover()`(`fs/jbd2/recovery.c:282`)重放,创建初始事务。
- `jbd2_journal_check_used_features()`(`fs/jbd2/journal.c:2212`):校验特性兼容性。

### 3.2 事务生命周期

```text
ext4 调用方
  └─ ext4_journal_start()  宏 fs/ext4/ext4_jbd2.h:221
       └─ __ext4_journal_start_sb()  fs/ext4/ext4_jbd2.c:180
            └─ jbd2__journal_start()  fs/jbd2/transaction.c:466
                 └─ start_this_handle()  fs/jbd2/transaction.c:312
                      ├─ 选择 running transaction(无则新建)
                      ├─ 预留 h_buffer_credits 个日志块
                      └─ current->journal_info = handle
  ... 修改元数据:
      jbd2_journal_get_write_access()    fs/jbd2/transaction.c:1233
      jbd2_journal_get_create_access()   fs/jbd2/transaction.c:1288
  └─ jbd2_journal_stop()  fs/jbd2/transaction.c:1888
       └─ 归还剩余 credits;若是最后一个 handle 且事务需要提交则唤醒 jbd2 kernel thread
```

- `jbd2_journal_start()`(`fs/jbd2/transaction.c:539`)是最常用入口;`jbd2_journal_start_reserved()`(`fs/jbd2/transaction.c:581`)用于预先 `jbd2_journal_reserve()` 的场景(如 writeback 中不能睡眠)。
- `jbd2_journal_restart()`(`fs/jbd2/transaction.c:807`):handle credits 用完时申请新事务/新 handle。

### 3.3 提交与检查点

- `jbd2_journal_commit_transaction()`(`fs/jbd2/commit.c:376`):把 `j_running_transaction` 提升为 `j_committing_transaction`,等待所有 handle 结束,写出日志块(含 revoke、描述符、提交块),推进 `j_tail_sequence` 与 `j_head`,处理 fast-commit 特性。
- `jbd2_log_wait_commit()`(`fs/jbd2/journal.c:652`):等待指定 tid 提交完成。
- 检查点:`jbd2_log_do_checkpoint()`(`fs/jbd2/checkpoint.c:154`)把已提交事务的元数据写回原位置,释放日志空间;`jbd2_cleanup_journal_tail()`(`fs/jbd2/checkpoint.c:326`)更新日志尾部;`jbd2_log_start_commit()`(`fs/jbd2/journal.c:482`)触发提交。
- `jbd2_journal_flush()`(`fs/jbd2/journal.c:2422`):提交 + 检查点 + 更新 superblock,用于 fsync/umount。

### 3.4 崩溃恢复

`jbd2_journal_recover()` 扫描日志区域,按事务 tid 重放描述符块引用的元数据块,并处理 revoke 记录(`fs/jbd2/revoke.c`),最后更新日志超级块。

## 4. 关键代码走读

### 4.1 `fs/jbd2/transaction.c:539(jbd2_journal_start)`

```c
handle_t *jbd2_journal_start(journal_t *journal, int nblocks)
{
	return jbd2__journal_start(journal, nblocks, 0, 0, GFP_NOFS, 0, 0);
}
```

要点:这是最简形式;真正工作在 `jbd2__journal_start()`(`fs/jbd2/transaction.c:466`)→ `start_this_handle()`(`fs/jbd2/transaction.c:312`):选择 running transaction、预留 credits、把 handle 记入 `current->journal_info`(嵌套 handle 检测)。ext4 的 `ext4_journal_start()` 宏(`fs/ext4/ext4_jbd2.h:221`)只是加上 inode/sb 与行号用于错误报告。

### 4.2 `fs/jbd2/commit.c:376(jbd2_journal_commit_transaction)` 开头

```c
	/*
	 * First job: lock down the current transaction and wait for
	 * all outstanding updates to complete.
	 */

	/* Do we need to erase the effects of a prior jbd2_journal_flush? */
	if (journal->j_flags & JBD2_FLUSHED) {
		/* ... 更新 superblock 的日志尾部 ... */
	}

	J_ASSERT(journal->j_running_transaction != NULL);
	J_ASSERT(journal->j_committing_transaction == NULL);

	write_lock(&journal->j_state_lock);
	journal->j_flags |= JBD2_FULL_COMMIT_ONGOING;
	while (journal->j_flags & JBD2_FAST_COMMIT_ONGOING) {
		DEFINE_WAIT(wait);

		prepare_to_wait(&journal->j_fc_wait, &wait,
				TASK_UNINTERRUPTIBLE);
		write_unlock(&journal->j_state_lock);
		schedule();
		write_lock(&journal->j_state_lock);
		finish_wait(&journal->j_fc_wait, &wait);
	}
```

要点:提交前先等 fast-commit 完成;随后事务进入 `T_LOCKED`,拒绝新 handle;再等已有 handle 退出(`t_handle_count` 归零),之后进入 `T_FLUSH` 写日志。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_JBD2` | 编译 `fs/jbd2/` |
| `CONFIG_JBD2_DEBUG` | `jbd2_debug` 调试输出 |

日志特性通过 `jbd2_journal_check_used_features()` 与 superblock 中的 compat/ro_compat/incompat 位协商(如 64-bit、checksum、fast commit)。

## 6. 与其他模块的交互

- **ext4**:主要用户,见 [06-fs-ext4.md](./06-fs-ext4.md);`ext4_jbd2.c` 负责把 ext4 的 inode/sb 绑定到 handle。
- **buffer_head**:日志以 `buffer_head` 为单位管理元数据块,`journal_head` 挂在 bh 上。
- **块层**:日志读写通过 `submit_bh()`/bio 完成。
- **sysfs/proc**:JBD2 通过 `jbd2_journal` 的 debugfs/trace 点暴露状态。

## 7. 参考资料

- `Documentation/filesystems/ext4/journal.rst` 若存在(以当前树为准)
- `fs/jbd2/journal.c` 头部对日志区域布局与锁顺序的注释
