# 35 页缓存与回写:filemap、预读与脏页

> **对应源码**:`mm/filemap.c`、`mm/readahead.c`、`mm/page-writeback.c`、`mm/truncate.c`、`mm/folio.c`、`include/linux/fs.h`、`include/linux/pagemap.h`、`include/linux/backing-dev.h`
> **内核版本**:v7.3.9

## 1. 概述

页缓存(page cache)是文件内容在内存中的缓存:它把磁盘块或远端数据按文件偏移切成 folio 放在 RAM 里,让 `read(2)`、`write(2)`、`mmap(2)` 缺页多数只需内存拷贝。整个子系统以 `struct address_space` 为中心:每个 inode 内嵌一个 `i_mapping`,其 xarray `i_pages` 以页索引为 key 存放 folio、swap 条目和 shadow entry(被回收 folio 的影子)。缓冲读走 `filemap_read()`,缓冲写走 `generic_perform_write()`,mmap 缺页走 `filemap_fault()`,三者共用同一套查找/插入原语;`mm/readahead.c` 决定预读(readahead,预取)的窗口,`mm/page-writeback.c` 负责脏页记账、阈值与写者限流,`mm/truncate.c` 负责截断与失效。系统调用层、`kiocb`/`iov_iter`、O_DIRECT 见 [18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。

| 文件 | 职责 |
| ---- | ---- |
| `mm/filemap.c` | 查找/插入/删除(`filemap_get_folio`、`filemap_add_folio`、`filemap_remove_folio`)、folio 锁、`filemap_read()`、`filemap_fault()`、`generic_perform_write()`、fsync 等待 |
| `mm/readahead.c` | 预读策略 `page_cache_sync_ra`/`page_cache_async_ra`、`readahead_expand`、批量分配 folio 并提交 `a_ops->readahead` |
| `mm/page-writeback.c` | 脏页标记与记账(`__folio_mark_dirty`)、阈值(`global_dirty_limits`)、限流(`balance_dirty_pages`)、回写迭代(`writeback_iter`)、writeback 开始/结束 |
| `mm/truncate.c` | `truncate_inode_pages_range`、`invalidate_mapping_pages`、部分 folio 置零、shadow entry 清理 |
| `mm/folio.c` | `__folio_put`、`folio_add_lru`、`folio_mark_accessed` |
| `include/linux/fs.h` | `struct address_space`、`address_space_operations`、`file_ra_state`、`PAGECACHE_TAG_*` |
| `include/linux/pagemap.h` | `enum mapping_flags`(`AS_*`)、`FGP_*`、folio 锁内联、`struct readahead_control` |
| `include/linux/backing-dev.h`、`backing-dev-defs.h` | `backing_dev_info`(`ra_pages`、`BDI_CAP_WRITEBACK`)、`bdi_writeback`(flusher、脏 inode 链表、带宽估计) |

**v7.3.9 与旧内核的命名差异**(以当前源码为准):`ondemand_readahead()` 已拆成 `mm/readahead.c:577(page_cache_sync_ra)` 与 `:653(page_cache_async_ra)`,`include/linux/pagemap.h:1453`/`1475` 的 `page_cache_sync_readahead()`/`page_cache_async_readahead()` 只是内联包装;`__filemap_get_folio()`(`include/linux/pagemap.h:758`)是 `mm/filemap.c:1958(__filemap_get_folio_mpol)` 的内联包装,`filemap_lookup_folio()` 已不存在;脏页记账改名为 `folio_account_dirtied()`/`folio_account_cleaned()`,`private_lock` 改名 `i_private_lock`,`do_set_pte()` 改为 `mm/memory.c:5758(set_pte_range)`;`/proc/sys/vm/readahead` 已不存在,`vm.laptop_mode` 已废弃(`mm/page-writeback.c:2218`)。

## 2. 关键数据结构

### 2.1 `struct address_space` — `include/linux/fs.h:471`

内嵌在 `struct inode->i_mapping`(`host` 指回该 inode;块设备用 `bdev` 的 mapping)。

| 字段 | 含义与保护 |
| ---- | ---- |
| `host` | 拥有者 inode;`inode_to_bdi(host)` 取 bdi,`inode_to_wb(host)` 取回写实体 |
| `i_pages` | `struct xarray`:页索引 → folio / `xa_is_value()` 的 swap、shadow 条目;写者持 `xa_lock`,读者在 RCU 下 `xas_load()`。三个 mark:`PAGECACHE_TAG_DIRTY`/`WRITEBACK`/`TOWRITE`(XA_MARK_0/1/2,`include/linux/fs.h:493`–`495`) |
| `nrpages` | 已缓存页数(hugetlb 不计),`i_pages` 锁下增减;`mapping_needs_writeback()` 只看它(`mm/filemap.c:631`) |
| `invalidate_lock` | rwsem:读路径填充 folio 持读锁,truncate/hole punch 持写锁,保证"文件偏移→磁盘块"映射与页缓存一致(`filemap_invalidate_lock*()`,`include/linux/fs.h:1079` 起) |
| `i_mmap` / `i_mmap_rwsem` / `i_mmap_writable` | 映射该文件的 VMA 树及其 rwsem、可写共享映射计数(`mapping_writably_mapped()` 为真时读路径要 `flush_dcache_folio()`) |
| `a_ops` / `gfp_mask` / `flags` | 见 2.3;分配 folio 的 GFP 掩码(`readahead_gfp_mask()` 额外加 `__GFP_NORETRY | __GFP_NOWARN`,`include/linux/pagemap.h:670`);`enum mapping_flags` 位图,见 2.4 |
| `wb_err` / `writeback_index` | `errseq_t` 回写错误序号(`file_check_and_advance_wb_err()` 据此向 `fsync()` 报告一次性错误)/ cyclic 回写起点(`wbc->range_cyclic`) |
| `i_private_lock` | mapping 拥有者自用;buffer_head 文件系统用它保护 `folio->private` 链表(`block_dirty_folio()`,`fs/buffer.c:693`) |

### 2.2 `struct folio` — `include/linux/mm_types.h:404`

与 `struct page` 是同一块内存的两种视图。

| 字段 | 说明 |
| ---- | ---- |
| `flags` | `memdesc_flags_t`(包装的 `unsigned long`)承载 `PG_*` 位,枚举 `include/linux/page-flags.h:93(enum pageflags)`;页缓存关心 `PG_locked`/`PG_uptodate`/`PG_dirty`/`PG_writeback`/`PG_lru`/`PG_readahead`(= `PG_reclaim`)/`PG_workingset`/`PG_error`/`PG_private`/`PG_dropbehind`,见 3.8 |
| `lru` | lruvec 链表节点;与 mlock 计数共用 union |
| `mapping` / `index` | 所属 `address_space`(匿名页最低位为 1)/ 在 `i_pages` 中的页索引(大 folio 为首索引)。**从页缓存删除时 `mapping` 置 NULL 但 `index` 保留**,截断查找依赖这一点(`page_cache_delete()`,`mm/filemap.c:129`) |
| `private` | 文件系统私有数据,通常是 `buffer_head` 链表(`PG_private`);`PG_private_2` 表示 netfs 等附加状态。任一置位或 `AS_RELEASE_ALWAYS` 即 `folio_needs_release()`(`mm/internal.h:709`) |
| `_mapcount` / `_refcount` | PTE 映射数 − 1;引用计数。加入页缓存本身持有 1 个引用(大 folio 每页 1 个,`folio_put_refs(folio, nr)` 一次性归还);归零走 `folio_put()` → `__folio_put()`(`mm/folio.c:91`):下 LRU、memcg 解绑、`free_frozen_pages()` |

### 2.3 `struct address_space_operations` — `include/linux/fs.h:401`

以 ext4 的 `ext4_aops`(`fs/ext4/inode.c:3949`)为例:

| 回调 | 调用时机 | ext4 实现 |
| ---- | ---- | ---- |
| `read_folio(file, folio)` | 同步读一个已锁定、未 uptodate 的 folio(`filemap_read_folio()`,`mm/filemap.c:2521`) | `ext4_read_folio` → `mpage_read_folio()`(`fs/mpage.c:386`) |
| `readahead(rac)` | 批量异步读(`read_pages()`,`mm/readahead.c:160`),用 `readahead_folio()` 逐个取出 | `ext4_readahead` → `mpage_readahead()`(`fs/mpage.c:358`) |
| `writepages(mapping, wbc)` | 回写(fsync、flusher) | `ext4_writepages`(`fs/ext4/inode.c:3016`),用 `writeback_iter()` 迭代 |
| `write_begin` / `write_end` | `generic_perform_write()` 前后 | `ext4_write_begin`(`fs/ext4/inode.c:1278`,调 `write_begin_get_folio()`)、`ext4_write_end`(`:1433`) |
| `dirty_folio(mapping, folio)` | `folio_mark_dirty()` 分派;返回 true 表示"本次调用把它弄脏了" | `ext4_dirty_folio` → `block_dirty_folio()` |
| `invalidate_folio(folio, offset, len)` | 截断/打洞释放磁盘块之前 | `ext4_invalidate_folio` → `block_invalidate_folio()`(`fs/ext4/inode.c:3391`) |
| `release_folio(folio, gfp)` / `free_folio(folio)` | folio 离开页缓存时释放私有数据 / 删除通知 | `ext4_release_folio` → `try_to_free_buffers()`;`free_folio` 未填 |
| `migrate_folio(...)` | 页迁移 / 内存压实 | `buffer_migrate_folio` |

### 2.4 `enum mapping_flags`(`AS_*`) — `include/linux/pagemap.h:198`

| 位 | 含义 |
| ---- | ---- |
| `AS_EIO` / `AS_ENOSPC` | 回写出错;`filemap_check_errors()`(`mm/filemap.c:345`)读并清除,向 `fsync()` 返回 `-EIO`/`-ENOSPC` |
| `AS_MM_ALL_LOCKS`、`AS_UNEVICTABLE`、`AS_EXITING`、`AS_NO_WRITEBACK_TAGS` | `mm_take_all_locks()` 期间;ramfs/`SHM_LOCK` 不可回收;inode 正在退出;不使用 DIRTY/WRITEBACK 标签的 mapping(shmem/swapcache) |
| `AS_RELEASE_ALWAYS`、`AS_STABLE_WRITES`、`AS_INACCESSIBLE`、`AS_KERNEL_FILE` | 即便无私有数据也调 `->release_folio()`;回写完成前不得修改 folio(`folio_wait_stable()`);secretmem 等禁止内核直接读写;内核伪文件不计用户 memcg |
| `AS_FOLIO_ORDER_MIN/MAX`(bit 16–25) | 该 mapping 支持的大 folio 阶数范围(`mapping_set_folio_order_range()`/`mapping_set_large_folios()`);无 `CONFIG_TRANSPARENT_HUGEPAGE` 时 `mapping_max_folio_order()` 恒为 0 |

### 2.5 `struct xa_state` 与 `XA_STATE` — `include/linux/xarray.h:1354`

页缓存的增删改都先用 `XA_STATE(name, array, index)`(`:1396`)或 `XA_STATE_ORDER()`(`:1410`)在栈上声明游标(`xa_index`、`xa_node`,`XAS_RESTART`/`XAS_BOUNDS`/`XAS_ERROR` 为特殊值;`xa_update` 是节点释放回调,`mapping_set_update()` 用它挂 `workingset_update_node`)。常用操作:`xas_load()`(`lib/xarray.c:237`)、`xas_store()`(`:783`)、`xas_set_mark()`(`:884`)、`xas_retry()`/`xas_reload()`(`include/linux/xarray.h:1532`/`1614`)、`xas_for_each_conflict()`(`:1851`)、`xas_nomem()`(`lib/xarray.c:301`,节点分配失败时先放锁再分配)。

### 2.6 `struct file_ra_state` — `include/linux/fs.h:1210` 与 `struct readahead_control` — `include/linux/pagemap.h:1408`

`file_ra_state` 内嵌在 `struct file->f_ra`,描述"最近一次预读":

| 字段 | 含义 |
| ---- | ---- |
| `start` / `size` | 本次预读窗口的起始页索引 / 页数 |
| `async_size` | 窗口尾部"纯异步"部分的页数;`start + size - async_size` 处的 folio 被打 `PG_readahead`,应用读到它就触发下一次预读 |
| `ra_pages` / `order` | 窗口上限(`file_ra_state_init()` 从 `bdi->ra_pages` 拷贝)/ 本次预读尝试的大 folio 阶数 |
| `mmap_miss` / `prev_pos` | mmap 连续 miss 计数(超过 `MMAP_LOTSAMISS`,`mm/filemap.c:3292`,放弃 read-around)/ 上一次读的最后一个字节 |

`readahead_control` 是一次预读请求的载体:`file`、`mapping`、`ra`,以及私有的 `_index`、`_nr_pages`(待提交页数)、`_batch_count`、`dropbehind`、`_workingset`/`_pflags`(PSI 停顿标记)。`->readahead()` 实现通过 `readahead_folio()`(`:1511`)依次取出已锁定 folio,`readahead_count()`(`:1579`)归零表示处理完。

### 2.7 回写实体

- `struct backing_dev_info`(`include/linux/backing-dev-defs.h:171`):`ra_pages`、`io_pages`(单次 I/O 上限)、`capabilities`(`BDI_CAP_WRITEBACK`、`BDI_CAP_STRICTLIMIT`)、内嵌根 `wb`。
- `struct bdi_writeback`(`:109`):`b_dirty`/`b_io`/`b_more_io` 脏 inode 链表、`stat[]`(`WB_RECLAIMABLE`、`WB_WRITEBACK`、`WB_DIRTIED`)、带宽估计(`write_bandwidth`、`dirty_ratelimit`)、`dwork`(flusher 工作项);`CONFIG_CGROUP_WRITEBACK` 下每个 memcg 可有自己的 wb。
- `struct dirty_throttle_control`(`include/linux/writeback.h:308`):`balance_dirty_pages()` 的参数包(`thresh`、`bg_thresh`、`pos_ratio`、`freerun`、`dirty_exceeded`),全局域与 memcg 域各一份。

## 3. 核心流程

```text
read(2) / mmap 缺页 ──► filemap_get_folio ──miss──► page_cache_sync_ra ──► a_ops->read_folio / readahead
write(2) ──► write_begin(filemap_get_folio) ──► copy ──► write_end ──► folio_mark_dirty ──► __mark_inode_dirty
        └─► balance_dirty_pages ──超 bg_thresh──► wb_start_background_writeback ──► flusher wb_workfn
folio 脏 + TAG_DIRTY ──► flusher / fsync 的 do_writepages ──► writeback_iter ──► folio_clear_dirty_for_io ──► a_ops->writepages
truncate(2) ──► truncate_inode_pages ──► delete_from_page_cache_batch ──► folio_put ──► LRU/回收(37)
```

### 3.1 查找:`filemap_get_folio()` → `filemap_get_entry()`

```text
filemap_get_folio()  include/linux/pagemap.h:802 → __filemap_get_folio()  :758(均为内联)
  └─ __filemap_get_folio_mpol()  mm/filemap.c:1958
       ├─ filemap_get_entry()  mm/filemap.c:1910(filemap_get_entry)(见 4.1):RCU + xas_load + folio_try_get + xas_reload
       ├─ FGP_LOCK: folio_trylock()/folio_lock(),醒来后复查 folio->mapping == mapping(未被截断)
       ├─ FGP_ACCESSED: folio_mark_accessed();FGP_STABLE: folio_wait_stable()
       └─ FGP_CREAT:按 mapping_min/max_folio_order 分配并 filemap_add_folio(),失败逐级降阶;-EEXIST 则 repeat
```

查找是 **RCU + 引用计数** 的无锁算法:`xas_load()` 返回的指针可能在取引用前就被替换,取到引用后必须 `xas_reload()` 比对。`FGP_FOR_MMAP` 让 `filemap_fault()` 拿到已解锁的新建 folio,统一走"先 `folio_trylock()`、失败则放掉 mmap_lock"的流程。常用组合:`filemap_lock_folio()`(`:820`)= `FGP_LOCK`,`filemap_grab_folio()` = `FGP_LOCK|FGP_CREAT`,`write_begin_get_folio()`(`:777`)= `FGP_WRITEBEGIN`(`FGP_LOCK|FGP_WRITE|FGP_CREAT|FGP_STABLE`)。

### 3.2 加入:`filemap_add_folio()`

`filemap_add_folio()`(`mm/filemap.c:954`)依次做:`mem_cgroup_charge()`(失败直接返回)→ `__folio_set_locked()`(调用者拿到的是已锁定 folio)→ `__filemap_add_folio(..., &shadow)`(`mm/filemap.c:847`,见 4.2);失败则 `mem_cgroup_uncharge()` + `__folio_clear_locked()`,成功则 `shadow` 非空且非写时 `workingset_refault(folio, shadow)`,最后 `folio_add_lru(folio)`。大 folio 必须自然对齐(`VM_BUG_ON_FOLIO(index & (folio_nr_pages(folio) - 1))`),阶数不得低于 `mapping_min_folio_order()`;失败时 folio 仍归调用者所有。

### 3.3 读:缓冲读与 mmap 缺页

```text
filemap_read(iocb, iter, 0)                                   mm/filemap.c:2798
  do {
    filemap_get_pages(iocb, count, &fbatch, false)        mm/filemap.c:2697
      ├─ filemap_get_read_batch()  mm/filemap.c:2480:RCU 下批量取 uptodate 且不带 PG_readahead 的 folio
      ├─ 批为空 ⇒ page_cache_sync_ra()(同步预读);仍为空 ⇒ filemap_create_folio()  mm/filemap.c:2630
      ├─ 批尾 folio 带 PG_readahead ⇒ page_cache_async_ra()(异步预读)
      └─ 批尾 folio 非 uptodate ⇒ filemap_update_page()  mm/filemap.c:2574:持 invalidate_lock 共享锁、锁 folio,必要时 filemap_read_folio()
    for 每个 folio:copy_folio_to_iter();folio_mark_accessed();folio_put()
  } while (iter 还有数据 && pos < isize && !error);file_accessed(filp);ra->prev_pos = last_pos

do_read_fault(vmf)  mm/memory.c:6050
  ├─ do_fault_around()  mm/memory.c:6004 → vm_ops->map_pages() = filemap_map_pages()  mm/filemap.c:3907:RCU 遍历 i_pages 只收
  │       uptodate、未锁、未标记 readahead 的 folio;能整 PMD 则 do_set_pmd(),否则逐 PTE set_pte_range();已映射 ⇒ VM_FAULT_NOPAGE
  ├─ __do_fault(vmf) → vm_ops->fault = filemap_fault(vmf)  mm/filemap.c:3560(filemap_fault)(见 4.3);返回时 vmf->page 已锁定
  └─ finish_fault(vmf)  mm/memory.c:5823:pte_alloc();do_set_pmd() 或 pte_offset_map_lock() 后 set_pte_range()  mm/memory.c:5758
        (mk_pte、folio_add_file_rmap_ptes、set_ptes);do_read_fault 自己 folio_unlock(vmf->page)
```

`filemap_read_folio()`(`mm/filemap.c:2521`)调用 `filler(file, folio)`(即 `a_ops->read_folio`)后 `folio_wait_locked_killable()`——**I/O 完成以 folio 解锁为信号**:ext4 的 `mpage_read_end_io()`(`fs/mpage.c:45`)对每个 folio 调 `folio_end_read(folio, ok)` 一次性翻转 `PG_locked`/`PG_uptodate`,失败则读路径返回 `-EIO`。

### 3.4 预读:窗口、`PG_readahead` 与大 folio

```text
                 |<------------- ra->size ------------->|
     |===========|===================#==================|
     ^ra->start  ^本次请求 req_count  ^start+size-async_size:该 folio 被打 PG_readahead
                                      |<--- async_size -->|

(1) cache miss  page_cache_sync_readahead() → page_cache_sync_ra()  mm/readahead.c:577(page_cache_sync_ra)(见 4.4):ra_pages==0 / cgroup 拥塞 /
      FMODE_RANDOM ⇒ force_page_cache_ra()(只读请求本身);文件头 / 超窗口 / 顺序 miss ⇒ ra->size = get_init_ra_size(req, max)(390);
      否则 page_cache_prev_miss() 找前面连续已缓存页数(交错顺序流)
(2) 命中带 PG_readahead 的 folio  page_cache_async_readahead() → page_cache_async_ra()  mm/readahead.c:653:顺序推进 ⇒
      ra->start += size;size = get_next_ra_size()(408);async_size = size(全异步);ra->order += 2
(3) 两者 → page_cache_ra_order(ractl, ra)  mm/readahead.c:481:支持大 folio 时按阶 ra_alloc_folio()(459),否则/有空洞
      ⇒ do_page_cache_ra()  mm/readahead.c:326 → page_cache_ra_unbounded()  mm/readahead.c:222(page_cache_ra_unbounded)  memalloc_nofs_save();
      xa_load 查已有页;ractl_alloc_folio() + filemap_add_folio();i == mark ⇒ folio_set_readahead())
      → read_pages(ractl)  mm/readahead.c:160:blk_start_plug();a_ops->readahead(rac);未被取走的 folio → filemap_remove_folio() + 解锁
(4) mmap:do_sync_mmap_readahead()  mm/filemap.c:3334:VM_HUGEPAGE ⇒ 按 ≤2MB THP 预读;VM_SEQ_READ ⇒ page_cache_sync_ra;否则
      read-around(start = pgoff - ra_pages/2,async_size = ra_pages/4);do_async_mmap_readahead()  mm/filemap.c:3457:命中 + PG_readahead ⇒ async_ra
(5) 文件系统侧可调用 readahead_expand(ractl, new_start, new_len)  mm/readahead.c:786 向两侧补 folio
```

设计意图(`mm/readahead.c:12` 起的 `DOC: Readahead Overview`):应用读到异步部分的第一个 folio 时就提交下一轮预读,让应用计算与磁盘 I/O 重叠;顺序流建立后 `async_size == size`,预读完全异步。`->readahead()` 可以不读某些 folio(拥塞、资源不足),它们会被 `read_pages()` 从页缓存删除,后续由同步 `->read_folio()` 重试。

### 3.5 写:`generic_perform_write()` 与脏页标记

```text
generic_file_write_iter → __generic_file_write_iter → generic_perform_write(iocb, iter)   mm/filemap.c:4361
  do {
    balance_dirty_pages_ratelimited(mapping)                 mm/page-writeback.c:2102
    a_ops->write_begin(iocb, mapping, pos, bytes, &folio, &fsdata)
       ext4:write_begin_get_folio()(FGP_WRITEBEGIN)→ 查找/创建/锁定/等待回写完成 → 开日志句柄 → 块映射
    copied = copy_folio_from_iter_atomic(folio, offset, bytes, iter)   ← 原子拷贝,不触发缺页
    a_ops->write_end(iocb, mapping, pos, bytes, copied, folio, fsdata)
       ext4:block_write_end() → block_commit_write() → mark_buffer_dirty()  fs/buffer.c:1009:folio_test_set_dirty()
             ⇒ __folio_mark_dirty(folio, mapping, 1);__mark_inode_dirty(host, I_DIRTY_PAGES);folio_unlock(folio)
    短拷贝:iov_iter_revert();status==0 ⇒ chunk 折半重试或 fault_in_iov_iter_readable()
  } while (iter 还有数据);iocb->ki_pos += written
}
```

脏页标记的分派链:`folio_mark_dirty(folio)`(`mm/page-writeback.c:2774`)→ `a_ops->dirty_folio()`:无 buffer_head 的文件系统用 `filemap_dirty_folio()`(`:2705`,`folio_test_set_dirty()` + `__folio_mark_dirty()` + `__mark_inode_dirty(I_DIRTY_PAGES)`),不支持回写的 mapping 用 `noop_dirty_folio()`(`:2592`)。`balance_dirty_pages_ratelimited()` 只在 `current->nr_dirtied >= current->nr_dirtied_pause` 时才进入 `balance_dirty_pages()`(`:1793`)。

### 3.6 回写:从脏页阈值到 I/O 提交

```text
写者:folio_mark_dirty → __folio_mark_dirty → __mark_inode_dirty(I_DIRTY_PAGES) → inode 挂到 wb->b_dirty
写者:balance_dirty_pages_ratelimited → balance_dirty_pages()  mm/page-writeback.c:1793:balance_domain_limits()
      (global_dirty_limits()(419)+ memcg 域);nr_dirty > bg_thresh ⇒ wb_start_background_writeback(wb)  fs/fs-writeback.c:1392;
      超过 thresh ⇒ io_schedule_timeout(pause) 节流,循环直到 freerun
flusher:wb_workfn() fs/fs-writeback.c:2501 → wb_do_writeback(2465) → wb_writeback(2248) → __writeback_single_inode(1798)
      → do_writepages(mapping, wbc)  mm/page-writeback.c:2551 → a_ops->writepages:writeback_iter()(2462):
      filemap_get_folios_tag(DIRTY/TOWRITE) → writeback_get_folio()(2409) → folio_prepare_writeback()(2369)
      folio_clear_dirty_for_io(folio)(2868):folio_mkclean、清 PG_dirty、记账
      __folio_start_writeback(folio)(2991):PG_writeback + PAGECACHE_TAG_WRITEBACK
bio 完成:folio_end_writeback() → __folio_end_writeback()(2954):清标记、WB_WRITEBACK−nr、唤醒等待者
```

- **阈值与触发**:`global_dirty_limits()` 用 `vm_dirty_ratio`(20%)或 `vm_dirty_bytes` 算 `thresh`,`dirty_background_ratio`(10%)或 `dirty_background_bytes` 算 `bg_thresh`(`_bytes` 非零者优先),基数是 `global_dirtyable_memory()`(`mm/page-writeback.c:316`)。写者超过 `bg_thresh` 即唤醒 flusher;周期回写由 `dirty_writeback_interval`(500 厘秒)驱动、只写过期(`dirty_expire_interval`,3000 厘秒)的脏 inode;`fsync()`/`sync()` 走 `filemap_write_and_wait_range()`(`mm/filemap.c:674`)→ `do_writepages(WB_SYNC_ALL)`,末尾 `filemap_check_errors()` 取回错误。`wbc_to_tag()`(`include/linux/writeback.h:192`):`WB_SYNC_ALL`/`tagged_writepages` 扫 `PAGECACHE_TAG_TOWRITE`,否则扫 `PAGECACHE_TAG_DIRTY`;`tag_pages_for_writeback()`(`mm/page-writeback.c:2347`)先把当前脏页打上 TOWRITE,回写只处理这一批,避免被持续产生的脏页"活锁"。
- **folio 状态与错误**:`folio_clear_dirty_for_io()`(`:2868`)先 `folio_mkclean()` 清 PTE 脏位,有脏 PTE 则 `folio_mark_dirty()` 走一遍记账,再 `folio_test_clear_dirty()` 并扣减 `NR_FILE_DIRTY`/`WB_RECLAIMABLE`——用 folio 主脏位串行化"页表脏、缓冲区脏、回写清脏"三方竞争;xarray 的 DIRTY 标签留到 `__folio_start_writeback()` 发现 folio 已不脏才清。回写失败由 `mapping_set_error()` 置 `AS_EIO`/`AS_ENOSPC`,`fsync()` 经 `filemap_check_errors()` 取到并清除;`__filemap_fdatawait_range()`(`mm/filemap.c:509`)遍历 `PAGECACHE_TAG_WRITEBACK` 等待。

### 3.7 截断与失效

```text
truncate(2)/fallocate(PUNCH_HOLE):vfs_truncate → do_truncate → truncate_pagecache()  mm/truncate.c:794
  → truncate_inode_pages(mapping, lstart)  mm/truncate.c:489 → truncate_inode_pages_range()  mm/truncate.c:368(truncate_inode_pages_range)(见 4.6)
         pass 1:find_lock_entries() 批量锁定(不等待)→ 清 shadow → truncate_cleanup_folio()
                 → delete_from_page_cache_batch() → 解锁
         两端非页对齐:truncate_inode_partial_folio() 置零并按需拆分大 folio
         pass 2:find_get_entries() + folio_lock + folio_wait_writeback → truncate_inode_folio() 直到全部消失
truncate_cleanup_folio()  mm/truncate.c:154:unmap_mapping_folio()  mm/memory.c:4545 → folio_invalidate()  mm/truncate.c:135 → folio_cancel_dirty()
delete_from_page_cache_batch()  mm/filemap.c:312:filemap_unaccount_folio()(150) + page_cache_delete_batch()(mapping=NULL、nrpages-=)
fadvise(DONTNEED)/O_DIRECT 写前失效:invalidate_inode_pages2_range()  mm/truncate.c:682(invalidate_inode_pages2_range)(强失效:先写回)
回收路径"顺便丢弃干净页"/drop_caches:invalidate_mapping_pages() → mapping_try_invalidate()  mm/truncate.c:605/540
  → mapping_evict_folio()(327):只丢弃干净、未回写、无多余引用的 folio → filemap_release_folio() → remove_mapping()
```

两遍策略:第一遍不等待锁和回写,先拿走容易的页;第二遍才等待,避免在截断区域制造过多 I/O(见函数注释)。

### 3.8 folio 生命周期与标志位

生命周期:`filemap_alloc_folio()` 分配的 folio 经 `filemap_add_folio()` 以"已锁定、未 uptodate"状态进入页缓存并挂 LRU;读 I/O 完成后 `folio_end_read()` 置 `PG_uptodate`;写入置 `PG_dirty` + `PAGECACHE_TAG_DIRTY`;回写经 `folio_clear_dirty_for_io()` 变成 `PG_writeback` + `PAGECACHE_TAG_WRITEBACK`,bio 完成后 `__folio_end_writeback()` 清除;截断/失效置 `mapping = NULL` 并归还页缓存引用;最后一个 `folio_put()` → `__folio_put()` 下 LRU、memcg 解绑、还给伙伴系统。回收只能拿走干净且未锁定的 folio,被回收的页留下 shadow entry,重新读入时 `workingset_refault()`。

| 标志 | 置位 / 清除 | 用途 |
| ---- | ---- | ---- |
| `PG_locked` | `__folio_set_locked()`、`folio_lock()`;`folio_unlock()`、`folio_end_read()` 清 | 串行化读填充、写修改、截断;持有它即保证 `folio->mapping` 稳定(`include/linux/pagemap.h:1201`–`1202`);`folio_unlock()` 原子翻转并唤醒 `PG_waiters`(`mm/filemap.c:1521`) |
| `PG_uptodate` | `folio_mark_uptodate()`(`include/linux/page-flags.h:812`,先 `smp_wmb()`)或 `folio_end_read()` | 内容有效;`folio_test_uptodate()` 侧 `smp_rmb()` 配对,保证先看到标志再看到数据 |
| `PG_dirty` | `folio_test_set_dirty()`;`folio_test_clear_dirty()`(`folio_clear_dirty_for_io`)、`__folio_cancel_dirty` | 页级主脏位;与 xarray DIRTY 标签在回写期间短暂不一致 |
| `PG_writeback` | `__folio_start_writeback()`;`__folio_end_writeback()` | 正在回写;截断与释放路径用 `folio_wait_writeback()` 等待 |
| `PG_readahead`(=`PG_reclaim`) | `folio_set_readahead()`(预读 mark 位置);`page_cache_async_ra()` 清 | "该开始下一次预读了" |
| `PG_workingset` / `PG_dropbehind` / `PG_error` | `workingset_refault()` / `FGP_DONTCACHE`(`folio_end_dropbehind()`) / 文件系统 I/O 出错 | 曾被回收过 / `RWF_DONTCACHE` 非缓存缓冲 I/O / 读路径返回 `-EIO` |

## 4. 关键代码走读

### 4.1 `mm/filemap.c:1910(filemap_get_entry)`

```c
void *filemap_get_entry(struct address_space *mapping, pgoff_t index)
{
	XA_STATE(xas, &mapping->i_pages, index);
	struct folio *folio;

	rcu_read_lock();
repeat:
	xas_reset(&xas);
	folio = xas_load(&xas);
	if (xas_retry(&xas, folio))
		goto repeat;
	/* A shadow entry of a recently evicted page, or a swap entry from
	 * shmem/tmpfs.  Return it without attempting to raise page count. */
	if (!folio || xa_is_value(folio))
		goto out;

	if (!folio_try_get(folio))
		goto repeat;

	if (unlikely(folio != xas_reload(&xas))) {
		folio_put(folio);
		goto repeat;
	}
out:
	rcu_read_unlock();

	return folio;
}
```

- `xas_load()` 在 RCU 下找到槽位;`xa_is_value()` 的 shadow/swap 条目没有 `struct folio` 可引用,**不取引用直接返回**(由 `__filemap_get_folio_mpol` 当作 NULL、`filemap_add_folio` 当作 `*shadowp` 交给 `workingset_refault()`)。`folio_try_get()` 是 `folio_ref_add_unless_zero()`:计数为 0 则失败重来;取到引用后再 `xas_reload()` 比对,指针变了就放掉重来——RCU 无锁查找的"取引用—验证"模式。
- `__filemap_get_folio_mpol()`(`mm/filemap.c:1958`)叠加 `FGP_*`:`FGP_LOCK` 时 `folio_trylock()`(`FGP_NOWAIT` 下失败返回 `-EAGAIN`)或 `folio_lock()`,醒来复查 `folio->mapping`;`FGP_CREAT` 时按 `max(mapping_min_folio_order(), FGF_GET_ORDER(fgf))` 分配并 `filemap_add_folio()`,失败 `order--` 降阶重试,`-EEXIST` 回到 `repeat`,`FGP_FOR_MMAP` 下成功后 `folio_unlock()`。

### 4.2 `mm/filemap.c:847(__filemap_add_folio)`

```c
	XA_STATE_ORDER(xas, &mapping->i_pages, index, folio_order(folio));
	gfp &= GFP_RECLAIM_MASK;
	folio_ref_add(folio, nr);		/* 页缓存自身持有的引用 */
	folio->mapping = mapping;
	folio->index = xas.xa_index;		/* 已按阶对齐 */
	for (;;) {	/* 中间节点分配失败:xas_nomem() 后重试 */
		xas_lock_irq(&xas);
		xas_for_each_conflict(&xas, entry) {	/* 与已有条目冲突 */
			old = entry;
			if (!xa_is_value(entry)) {	/* 已有 folio */
				xas_set_err(&xas, -EEXIST);
				goto unlock;
			}
			/* ... 更大的 swap/shadow 条目:xas_try_split() 拆分 ... */
		}
		if (old && shadowp)
			*shadowp = old;		/* 交给调用者做 workingset_refault() */

		xas_store(&xas, folio);		/* 真正插入 */
		if (xas_error(&xas))
			goto unlock;
		mapping->nrpages += nr;
		/* ... lruvec_stat_mod_folio(folio, NR_FILE_PAGES, nr) 等 ... */
unlock:
		xas_unlock_irq(&xas);
		if (!xas_nomem(&xas, gfp))
			break;
	}
	/* 成功返回 0;失败则 folio->mapping = NULL 并 folio_put_refs(folio, nr) 回滚 */
```

- `XA_STATE_ORDER()` 让 `xas_store()` 一次占用 `nr` 个槽位;`xas_for_each_conflict()` 枚举冲突条目:已有 folio ⇒ `-EEXIST`,shadow/swap 值条目 ⇒ 覆盖并经 `*shadowp` 交给调用者,更大的条目先 `xas_try_split()` 拆小。`xas_nomem()` 是"先放锁再分配节点"的约定:返回真则重试,返回假则跳出——此时若 `xa_node` 仍是 `XAS_ERROR` 就回滚 `mapping` 和引用(`index` 保留,截断路径依赖它)。`ALLOW_ERROR_INJECTION(__filemap_add_folio, ERRNO)` 允许故障注入。

### 4.3 `mm/filemap.c:3560(filemap_fault)`

```c
	folio = filemap_get_folio(mapping, index);
	if (likely(!IS_ERR(folio))) {
		if (!(vmf->flags & FAULT_FLAG_TRIED))	/* 命中:先异步预读 */
			fpin = do_async_mmap_readahead(vmf, folio);
		if (unlikely(!folio_test_uptodate(folio))) {
			filemap_invalidate_lock_shared(mapping);
			mapping_locked = true;
		}
	} else {	/* miss:PGMAJFAULT++,VM_FAULT_MAJOR,同步预读 */
		fpin = do_sync_mmap_readahead(vmf);
retry_find:
		folio = __filemap_get_folio(mapping, index,
					  FGP_CREAT|FGP_FOR_MMAP, vmf->gfp_mask);
		if (IS_ERR(folio)) { /* OOM 或 out_retry */ }
	}
	if (!lock_folio_maybe_drop_mmap(vmf, folio, &fpin))
		goto out_retry;
	if (unlikely(folio->mapping != mapping)) {	/* 等锁期间被截断 */
		folio_unlock(folio); folio_put(folio);
		goto retry_find;
	}
	/* ... 非 uptodate:持 invalidate_lock 下 filemap_read_folio() 重读一次;
	 *     fpin 非空 ⇒ 解锁并 out_retry;释放 invalidate_lock ... */
	max_idx = DIV_ROUND_UP(i_size_read(inode), PAGE_SIZE);	/* 锁下复查 i_size */
	if (unlikely(index >= max_idx)) {
		folio_unlock(folio); folio_put(folio);
		return VM_FAULT_SIGBUS;
	}
	vmf->page = folio_file_page(folio, index);
	return ret | VM_FAULT_LOCKED;
```

- 两次 `i_size` 检查(开头、持锁后)保证不会把截断后的区域映射进 PTE(保留 SIGBUS 语义)。**miss 路径**先 `do_sync_mmap_readahead()`(需要 I/O 时 `maybe_unlock_mmap_for_io()` 放掉 mmap_lock 并返回 `fpin` 文件引用),再 `__filemap_get_folio(FGP_CREAT|FGP_FOR_MMAP)` 取回或读入 folio;`FGP_FOR_MMAP` 让新建 folio 返回时**未锁定**,与命中路径一致。
- `lock_folio_maybe_drop_mmap()`(`mm/filemap.c:3305`)先 `folio_trylock()`,失败则放掉 mmap_lock 再睡眠等锁(`FAULT_FLAG_RETRY_NOWAIT` 直接返回 0);返回 0 ⇒ `out_retry` 返回 `VM_FAULT_RETRY`。`folio->mapping != mapping`(等锁期间被截断)回到 `retry_find`;`fpin` 非空(mmap_lock 已放)即便 folio 可用也返回 `VM_FAULT_RETRY`。返回时 folio 仍锁定、`VM_FAULT_LOCKED` 置位,由 `do_read_fault()` 在 `finish_fault()` 后解锁。

### 4.4 `mm/readahead.c:577(page_cache_sync_ra)` 与 `mm/readahead.c:326(do_page_cache_ra)`

```c
	max_pages = ractl_max_pages(ractl, req_count);
	prev_index = (unsigned long long)ra->prev_pos >> PAGE_SHIFT;
	/* A start of file, oversized read, or sequential cache miss */
	if (!index || req_count > max_pages || index - prev_index <= 1UL) {
		ra->start = index;
		ra->size = get_init_ra_size(req_count, max_pages);
		ra->async_size = ra->size > req_count ? ra->size - req_count :
							ra->size >> 1;
		goto readit;
	}

	/* 向前找"连续已缓存"的历史,推断交错顺序流 */
	rcu_read_lock();
	miss = page_cache_prev_miss(ractl->mapping, index - 1, max_pages);
	rcu_read_unlock();
	contig_count = index - miss - 1;
	/* Standalone, small random read: read as is, do not pollute ra state */
	if (contig_count <= req_count) {
		do_page_cache_ra(ractl, req_count, 0);
		return;
	}
	if (miss == ULONG_MAX)	/* 文件从开头缓存至今:长顺序流 */
		contig_count *= 2;
	ra->start = index;
	ra->size = min(contig_count + req_count, max_pages);
	ra->async_size = 1;
readit:
	ra->order = 0;
	ractl->_index = ra->start;
	page_cache_ra_order(ractl, ra);
```

- 函数开头(未贴出):`ra_pages == 0`、blk-cgroup 拥塞或 `FMODE_RANDOM` 都退化为 `force_page_cache_ra()`(只读请求本身)。第一段是"顺序流起点":文件头、超窗口请求、或 `index - prev_index <= 1` 直接建立新窗口,大小 `get_init_ra_size()`(请求向上取 2 的幂后 ×4/×2/封顶),`async_size` 是窗口减去请求(至少一半)。
- 第二段处理**多个顺序流交错在同一 fd**:`ra` 会被别的流覆盖,于是用 `page_cache_prev_miss()` 向前找第一个空洞,已缓存页数 `contig_count` 即"上一轮预读"的估计;连请求都覆盖不了则当作随机读、不动 `ra`;文件从开头缓存至今(`miss == ULONG_MAX`)则翻倍。`readit:` 交给 `page_cache_ra_order()`,不支持大 folio 或遇空洞时 fallback 到 `do_page_cache_ra()`(`mm/readahead.c:326`):裁到 `i_size`,在 `invalidate_lock` 共享锁下调用 `page_cache_ra_unbounded()`(`:222`,`memalloc_nofs_save()`;`ractl_alloc_folio()` + `filemap_add_folio()`,`i == mark` 时 `folio_set_readahead()`),防止预读在截断释放磁盘块后又把旧数据读回页缓存。

### 4.5 `mm/page-writeback.c:2665(__folio_mark_dirty)`

```c
void __folio_mark_dirty(struct folio *folio, struct address_space *mapping,
			     int warn)
{
	unsigned long flags;

	/*
	 * Shmem writeback relies on swap, and swap writeback is LRU based,
	 * not using the dirty mark.
	 */
	VM_WARN_ON_ONCE(folio_test_swapcache(folio) || shmem_mapping(mapping));

	xa_lock_irqsave(&mapping->i_pages, flags);
	if (folio->mapping) {	/* Race with truncate? */
		WARN_ON_ONCE(warn && !folio_test_uptodate(folio));
		folio_account_dirtied(folio, mapping);
		__xa_set_mark(&mapping->i_pages, folio->index,
			      PAGECACHE_TAG_DIRTY);
	}
	xa_unlock_irqrestore(&mapping->i_pages, flags);
}
```

- `folio->mapping` 检查与打标签必须在 `i_pages` 锁内成对出现:`page_cache_delete()` 同样在该锁下把 `mapping` 置 NULL 并 `xas_init_marks()`,不会"页已删、标签残留";`__xa_set_mark()` 是"调用者已持锁"版本(`lib/xarray.c:2081`),标签存在 xarray 节点位图上,回写扫描 `filemap_get_folios_tag()` 只走带标签节点。
- `folio_account_dirtied()`(`:2605`)只在 `mapping_can_writeback()` 为真时记账:`NR_FILE_DIRTY`、`NR_ZONE_WRITE_PENDING`、`WB_RECLAIMABLE`、`WB_DIRTIED`,`current->nr_dirtied += nr` 并累加 per-CPU `bdp_ratelimits`(3.5 节限流的触发器),并把 inode 绑定到当前 memcg 的 wb。本函数**不碰 `PG_dirty`**:页级脏位由上层 `folio_test_set_dirty()` 先置好,它只负责"记账 + 打标签"。

### 4.6 `mm/truncate.c:368(truncate_inode_pages_range)`

```c
	while (index < end && find_lock_entries(mapping, &index, end - 1,
			&fbatch, indices)) {		/* 第一遍:只拿能立即锁定的 */
		truncate_folio_batch_exceptionals(mapping, &fbatch, indices);
		for (i = 0; i < folio_batch_count(&fbatch); i++)
			truncate_cleanup_folio(fbatch.folios[i]);
		delete_from_page_cache_batch(mapping, &fbatch);
		for (i = 0; i < folio_batch_count(&fbatch); i++)
			folio_unlock(fbatch.folios[i]);
		folio_batch_release(&fbatch);
	}
	/* ... 两端非页对齐:__filemap_get_folio(FGP_LOCK) 后 truncate_inode_partial_folio()
	 *     置零并拆分;拆分失败则收缩 start/end;start >= end 则返回 ... */
	index = start;
	while (true) {			/* 第二遍:可以阻塞等待 */
		if (!find_get_entries(mapping, &index, end - 1, &fbatch, indices)) {
			if (index == start)
				break;	/* If all gone from start onwards, we're done */
			index = start;	/* Otherwise restart to make sure all gone */
			continue;
		}
		for (i = 0; i < folio_batch_count(&fbatch); i++) {
			struct folio *folio = fbatch.folios[i];	/* shadow 条目跳过 */
			folio_lock(folio);
			folio_wait_writeback(folio);
			truncate_inode_folio(mapping, folio);	/* 失败则忽略,下轮再查 */
			folio_unlock(folio);
		}
		truncate_folio_batch_exceptionals(mapping, &fbatch, indices);
		folio_batch_release(&fbatch);
	}
```

- 第一遍 `find_lock_entries()` 只收能立即锁定的 folio,每批先清 shadow,再 `truncate_cleanup_folio()`(解映射 + `->invalidate_folio` + 取消脏),一次性 `delete_from_page_cache_batch()` 归还页缓存引用后才解锁——被唤醒的等待者看到 `mapping == NULL` 会放弃;两端非页对齐部分由 `truncate_inode_partial_folio()` 置零并按需拆分大 folio,拆分失败则收缩 `start`/`end`。第二遍 `find_get_entries()` 取引用再 `folio_lock()` 阻塞等待并 `folio_wait_writeback()`,直到 `start`..`end` 一个条目都不剩;返回后 `nrpages` 可能仍非零(其他 CPU 可能正在 `__filemap_remove_folio()` 中,`mm/truncate.c:484`–`487` 注释),inode 驱逐路径还要配合 `truncate_inode_pages_final()`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 定义位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_TRANSPARENT_HUGEPAGE` | `mm/Kconfig:835` | 页缓存大 folio 的总开关:`mapping_max_folio_order()`、`MAX_PAGECACHE_ORDER`、`page_cache_ra_order()` 的大 folio 分支、`do_sync_mmap_readahead()` 的 `VM_HUGEPAGE` 强制预读都依赖它。详见 [41-mm-thp.md](./41-mm-thp.md) |
| `CONFIG_FS_DAX` | `fs/Kconfig:58` | DAX 文件(`IS_DAX(inode)`)绕过页缓存:`generic_file_read_iter()` 不回退到缓冲读,`mapping_set_update()` 对 `dax_mapping()` 不挂 shadow 节点回调;DAX 条目仍占用 `i_pages` 槽位 |
| `CONFIG_NUMA` | `arch/*/Kconfig` | `filemap_alloc_folio_noprof()` 接受 `mempolicy`,`__filemap_get_folio_mpol()` 可按策略分配 |
| `CONFIG_CGROUP_WRITEBACK` | `init/Kconfig:1152`(`MEMCG && BLK_CGROUP`,默认 y) | 每个 memcg 独立的 `bdi_writeback` 与脏页阈值(`mdtc`),`balance_dirty_pages()` 同时满足全局与 memcg 两个域;见 [40-mm-memcg.md](./40-mm-memcg.md) |
| `CONFIG_SYSCTL` / `CONFIG_HIGHMEM` | `fs/proc/Kconfig:83` / `arch/*/Kconfig` | 是否注册 `vm.dirty_*`;`HIGHMEM` 额外提供 `vm.highmem_is_dirtyable` |
| `CONFIG_DEBUG_VM`、`CONFIG_PAGE_IDLE_FLAG` | `lib/Kconfig.debug:857`、`mm/Kconfig:1174` | `VM_BUG_ON_FOLIO`/`VM_WARN_ON` 生效;增加 `PG_idle` 位(缓冲写时清掉) |

### 5.2 运行期开关

| 开关 | 默认值 | 作用 |
| ---- | ---- | ---- |
| `vm.dirty_background_ratio` / `vm.dirty_background_bytes` | 10 / 0 | 后台回写阈值;写 ratio 时 bytes 清零,bytes 非零时优先 |
| `vm.dirty_ratio` / `vm.dirty_bytes` | 20 / 0 | 写者开始被节流的阈值;bytes 最小 `2 * PAGE_SIZE` |
| `vm.dirty_expire_centisecs` / `vm.dirty_writeback_centisecs` | 3000 / 500 | 脏页最长停留时间 / 周期 flusher 间隔(写 0 关闭周期回写,`mm/page-writeback.c:2164`) |
| `vm.highmem_is_dirtyable` | 0 | 高端内存计入可脏内存(`CONFIG_HIGHMEM`);`vm.laptop_mode` 已废弃只打印警告 |
| `/sys/class/bdi/<bdi>/read_ahead_kb` | 128 | `bdi->ra_pages = kb >> (PAGE_SHIFT - 10)`(`mm/backing-dev.c:260`),`file_ra_state_init()` 拷贝到 `f_ra.ra_pages`;0 表示关闭预读 |
| `/sys/class/bdi/<bdi>/{min,max}_ratio{,_fine}`、`{min,max}_bytes`、`strict_limit` | — | per-bdi 脏页份额与严格限制(`BDI_CAP_STRICTLIMIT`),见 `Documentation/ABI/testing/sysfs-class-bdi` |
| `/sys/kernel/debug/fault_around_bytes` | 64KB | `fault_around_pages`,`do_fault_around()` 的映射范围(`mm/memory.c:5944`,2 的幂且 ≤PMD) |
| `posix_fadvise(RANDOM/WILLNEED/DONTNEED)`、`readahead(2)`、`RWF_DONTCACHE` | — | `FMODE_RANDOM` → `do_forced_ra`;`WILLNEED`/`readahead(2)`(`mm/readahead.c:724`)→ `force_page_cache_ra()`;`DONTNEED` → `invalidate_inode_pages2_range()`;`RWF_DONTCACHE` → `ractl.dropbehind` + `PG_dropbehind` |
| `/proc/meminfo` 的 `Cached` / `Dirty` / `Writeback` | — | `NR_FILE_PAGES - swapcache - bufferram` / `NR_FILE_DIRTY` / `NR_WRITEBACK`(`fs/proc/meminfo.c:64`、`:97`、`:99`) |
| `/proc/vmstat` 的 `nr_dirty_threshold`、`nr_dirty_background_threshold`;`/proc/sys/vm/drop_caches` | — | 最近一次 `global_dirty_limits()` 的结果(`mm/vmstat.c:1319`);`iterate_supers()` + `invalidate_mapping_pages()` 丢弃干净页缓存 |

## 6. 与其他模块的交互

```mermaid
flowchart TB
    subgraph MM["内存管理"]
        PC["页缓存 address_space / folio"]
        BUDDY["伙伴系统 filemap_alloc_folio"]
        LRU["LRU 与回收 shrink_folio_list"]
        RMAP["rmap / 页表 folio_add_file_rmap_ptes / folio_mkclean"]
        FAULT["缺页处理 do_read_fault / finish_fault"]
        MEMCG["memcg mem_cgroup_charge / cgwb"]
        MIG["迁移 / 压实 a_ops->migrate_folio"]
    end
    VFS["VFS read/write、mmap、fsync、truncate"] --> PC
    PC --> BUDDY
    PC --> LRU
    LRU -->|"脏页先回写"| FSWB["fs/fs-writeback.c __mark_inode_dirty、flusher"]
    PC --> RMAP
    FAULT --> PC
    PC --> MEMCG
    MIG --> PC
    FSWB -->|"do_writepages"| FS["文件系统 a_ops"]
    PC -->|"read_folio / readahead / write_begin"| FS
    FS --> BLK["块层 bio"]
```

| 模块 | 关系 | 关键函数 |
| ---- | ---- | ---- |
| VFS 读写/mmap | 上游入口;`f_ra`、`f_wb_err` 挂在 `struct file` 上 | `generic_file_read_iter`、`generic_file_write_iter`、`filemap_fault` |
| 缺页异常 | `do_read_fault()` 先 `->map_pages` 批量映射再 `->fault`;`finish_fault()` 建 rmap 与 PTE;写保护缺页用 `folio_mkclean()` 的结果重新脏化 | `do_fault_around`、`finish_fault`、`set_pte_range` |
| 伙伴系统 | 预读/写路径分配 folio(`filemap_alloc_folio` → `folio_alloc`),大 folio 需对齐且受水位/回收影响 | 见 [12-mm-buddy.md](./12-mm-buddy.md) |
| LRU 与回收 | `folio_add_lru()` 进 per-CPU 批再上非活跃链表;`folio_mark_accessed()` 升级;回收需要 folio 干净且未锁定,脏页触发回写;被回收的页留下 shadow entry,重新读入时 `workingset_refault()` 恢复活跃度 | `shrink_folio_list`、`workingset_refault`、`invalidate_mapping_pages` |
| 反向映射 / 页表 / VMA | `folio_mapped()`、`folio_mkclean()`、`unmap_mapping_folio()` 靠 rmap;`vm_ops->fault`/`->map_pages` 由 `filemap_fault`/`filemap_map_pages` 实现,`VM_SEQ_READ`/`VM_RAND_READ`/`VM_HUGEPAGE` 影响预读策略 | `folio_add_file_rmap_ptes`、`try_to_unmap`、`unmap_mapping_pages` |
| inode 回写 | 脏页 → `__mark_inode_dirty(I_DIRTY_PAGES)`(`fs/fs-writeback.c:2716`)→ `wb->b_dirty` → flusher → `do_writepages()` | `__mark_inode_dirty`、`wb_workfn`、`__writeback_single_inode` |
| memcg / THP / 迁移 / GUP | `mem_cgroup_charge()` 计费与 cgwb;PMD 级页缓存 folio 由 `page_cache_ra_order()` 产生、`do_set_pmd()` 整块映射;`a_ops->migrate_folio` 在 folio 锁下搬数据;GUP 固定的页会让 `filemap_release_folio()` 失败 | 见 [40-mm-memcg.md](./40-mm-memcg.md)、[41-mm-thp.md](./41-mm-thp.md)、[45-mm-migration.md](./45-mm-migration.md)、[48-mm-gup.md](./48-mm-gup.md) |
| 块层、锁/RCU/SLUB | `->readahead()` 用 `blk_start_plug()` 合并 bio,`blk_cgroup_congested()` 抑制预读;查找依赖 `rcu_read_lock()` + `folio_try_get()`,folio 锁是 `PG_locked` 位等待队列;`struct address_space` 内嵌在 SLUB 分配的 `struct inode` 中 | 见 [19-lock.md](../sync/19-lock.md)、[20-rcu.md](../sync/20-rcu.md)、[13-mm-slub.md](./13-mm-slub.md) |

**与现有文档的关系**:

| 文档 | 分工 |
| ---- | ---- |
| [18-vfs-read-write.md](../vfs/18-vfs-read-write.md) | 系统调用层 → `kiocb`/`iov_iter` → `->read_iter`/`->write_iter` 的上游链路、O_DIRECT、ext4 实例;本篇只从 `filemap_read()`/`generic_perform_write()` 往下讲页缓存内部 |
| [15-vfs-inode.md](../vfs/15-vfs-inode.md) | `struct inode`、`i_mapping`、`i_state` 脏状态与 `__mark_inode_dirty()`、inode 驱逐时的 `truncate_inode_pages_final()` |
| [34-mm-page-fault.md](./34-mm-page-fault.md) | 缺页异常的整体分类与 `do_fault()`;本篇只讲文件页读缺页这一支 |
| [36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[38-mm-swap.md](./38-mm-swap.md) | rmap 内部实现(`folio_add_file_rmap_ptes`、`folio_mkclean`、`unmap_mapping_folio`);LRU 与 `shrink_folio_list()` 如何与页缓存交互;shmem 的 swap 条目为何能与 folio 共存于 `i_pages` |
| [11-mm-page-table.md](./11-mm-page-table.md)、[12-mm-buddy.md](./12-mm-buddy.md)、[13-mm-slub.md](./13-mm-slub.md)、[14-mm-virtual-memory.md](./14-mm-virtual-memory.md) | 页表填充、folio 来源、inode 所在 slab、VMA 与 `vm_ops` |

## 7. 参考资料

- `Documentation/mm/page_cache.rst` —— 页缓存与 folio 的官方概述,`folio` 与 `page` 的关系、`folio_get`/`folio_put` 约定。
- `Documentation/core-api/folio_queue.rst`、`Documentation/core-api/cachetlb.rst` —— folio 队列抽象(netfs);cache/TLB 刷新接口。
- `Documentation/admin-guide/sysctl/vm.rst` —— `dirty_background_bytes`、`dirty_background_ratio`、`dirty_bytes`、`dirty_expire_centisecs`、`dirty_ratio`、`dirty_writeback_centisecs`、`drop_caches`。
- `Documentation/ABI/testing/sysfs-class-bdi` —— `/sys/class/bdi/<bdi>/read_ahead_kb`、`min_ratio`/`max_ratio`/`strict_limit`。
- `Documentation/filesystems/vfs.rst`、`Documentation/filesystems/locking.rst` —— `address_space_operations` 各回调的语义、`write_begin`/`write_end` 约定与锁上下文。
- `Documentation/filesystems/porting.rst`、`Documentation/filesystems/netfs_library.rst` —— 向 folio API 迁移;netfs 如何使用 `readahead_control` 与 `readahead_expand()`。
- `mm/readahead.c` 文件头的 `DOC: Readahead Overview` 注释(`mm/readahead.c:12`)—— 预读设计的一手说明。
- 相关文档:[18-vfs-read-write.md](../vfs/18-vfs-read-write.md)、[34-mm-page-fault.md](./34-mm-page-fault.md)、[36-mm-rmap.md](./36-mm-rmap.md)、[37-mm-reclaim.md](./37-mm-reclaim.md)、[40-mm-memcg.md](./40-mm-memcg.md)、[41-mm-thp.md](./41-mm-thp.md)
