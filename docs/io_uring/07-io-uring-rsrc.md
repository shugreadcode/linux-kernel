# 07 注册资源:fixed files 与 fixed buffers

> **对应源码**:`io_uring/rsrc.c`、`io_uring/rsrc.h`、`io_uring/filetable.c`、`io_uring/filetable.h`、`io_uring/register.c`、`io_uring/io_uring.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

io_uring 处理一个 SQE 时,如果 `sqe->fd` 是普通描述符,每个请求都要 `fget()`(查进程 fd 表、增加 `file->f_count`)并在完成后 `fput()`;如果缓冲区是普通用户地址,每个请求都要 `import_iovec()` 对地址做 get_user_pages 快路径或慢路径。**fixed file**(预注册文件,固定文件)与 **fixed buffer**(预注册缓冲区,固定缓冲区)把这两步"一次注册、多次复用":文件在注册时 `fget()` 一次,之后 SQE 用 `IOSQE_FIXED_FILE` + 索引引用;缓冲区在注册时 `pin_user_pages_fast()` 固定页并预先构造好 `bio_vec` 数组,请求侧只需把 `iov_iter` 指向这段 bvec。

它们在 io_uring 中处于**资源层**:上游是 `io_uring_register(2)` 的分发函数 `io_uring/register.c:800(__io_uring_register)`,以及少量 SQE(`IORING_OP_FILES_UPDATE`、带 `file_slot` 的 openat/close/pipe);下游被 09(读写)、10(open/close/uring_cmd)、11(网络)、12(zcrx)等 opcode 的 `->prep()`/`->issue()` 通过 `io_file_get_fixed()`、`io_import_reg_buf()`、`io_import_reg_vec()` 使用。两类资源共用同一套抽象 —— `struct io_rsrc_node`(资源节点,普通 int 引用计数 + `tag`),分别由 `ctx->file_table`、`ctx->buf_table` 持有;因此"注册 / 更新 / 注销 / 请求引用 / 延迟释放"对文件与缓冲区是同一套代码,`IORING_REGISTER_FILES2`/`BUFFERS2` 更是共用一个入口 `io_uring/rsrc.c:472(io_register_rsrc)`。

本篇结构:§2 数据结构 → §3 生命周期图与注册 / 更新 / 请求引用 / clone / 销毁流程 → §4 逐函数走读 → §5 Kconfig、资源限制、tracepoint、fdinfo → §6 上下游、与旧版本差异、系列索引 → §7 参考资料。provided buffer(`IOSQE_BUFFER_SELECT`)归 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md);ring fd 自注册(`IORING_REGISTER_RING_FDS`)归 [15-io-uring-task-work.md](./15-io-uring-task-work.md);`io_pin_pages()` 与 memmap region 归 [01-io-uring-setup.md](./01-io-uring-setup.md),本篇只引用。

## 2. 关键数据结构

### 2.1 `struct io_rsrc_node`:一个槽位的化身

`io_uring/rsrc.h:17(struct io_rsrc_node)`,类型枚举在 `io_uring/rsrc.h:12`:

```c
enum {
	IORING_RSRC_FILE		= 0,
	IORING_RSRC_BUFFER		= 1,
};

struct io_rsrc_node {
	unsigned char			type;
	int				refs;

	u64 tag;
	union {
		unsigned long file_ptr;
		struct io_mapped_ubuf *buf;
	};
};
```

| 字段 | 含义 | 谁读写 |
| ---- | ---- | ------ |
| `type` | `IORING_RSRC_FILE` 或 `IORING_RSRC_BUFFER`,`io_free_rsrc_node()` 据此分派释放 | `io_rsrc_node_alloc()` 写,`io_free_rsrc_node()` 读 |
| `refs` | **普通 `int`,不是原子量**:注册表持 1 份,每个引用它的请求 +1;所有增减都在 `ctx->uring_lock` 下进行(`io_put_rsrc_node()` 有 `lockdep_assert_held`) | `io_rsrc_node_alloc()` 置 1;`io_file_get_fixed()`/`io_find_buf_node()`/splice 加;`io_req_put_rsrc_nodes()`/`io_reset_rsrc_node()` 减 |
| `tag` | 用户给的 user_data;节点最终被释放(`refs` 归零)时以它投递一个 `res = 0` 的 CQE。**它让用户知道"旧资源已经没有请求在用"** —— 更新/注销并不等待在途请求(§3.4) | 注册/更新时写;失败回滚时由 `io_clear_table_tags()` 清零;`io_free_rsrc_node()` 读 |
| `file_ptr` | `type == FILE`:`struct file *` 与两个低位标志(`FFS_NOWAIT`/`FFS_ISREG`)拼在一起,见 §2.3 | `io_fixed_file_set()` 写,`io_slot_file()`/`io_slot_flags()` 读 |
| `buf` | `type == BUFFER`:指向 `struct io_mapped_ubuf` | `io_sqe_buffer_register()`/`io_kernel_buffer_init()`/`io_clone_buffers()` 写 |

节点从 `ctx->node_cache`(`io_alloc_cache`,最多 `IO_ALLOC_CACHE_MAX = 128` 个,`io_uring/alloc_cache.h:11`)分配,归零后由 `io_cache_free()` 放回缓存或 `kvfree()`。

### 2.2 `struct io_rsrc_data` 与 `struct io_file_table`:两张注册表

`include/linux/io_uring_types.h:91(struct io_rsrc_data)`、`include/linux/io_uring_types.h:96(struct io_file_table)`:

```c
struct io_rsrc_data {
	unsigned int			nr;
	struct io_rsrc_node		**nodes;
};

struct io_file_table {
	struct io_rsrc_data data;
	unsigned long *bitmap;
	unsigned int alloc_hint;
};
```

| 字段 | 含义 |
| ---- | ---- |
| `nr` | 表长(注册时的个数,**之后不变**;更新只能改槽位内容,不能扩容)。fixed files 上限 `IORING_MAX_FIXED_FILES = 1U << 20` 且不超过 `RLIMIT_NOFILE`(`io_uring/rsrc.c:642-645`);fixed buffers 上限 `IORING_MAX_REG_BUFFERS = 1U << 14`(`io_uring/rsrc.c:80`,`BUILD_BUG_ON` 保证能放进 u16) |
| `nodes[]` | `kvmalloc_objs(..., __GFP_ZERO)`,`NULL` 表示空槽(sparse 注册、被删除或从未安装) |
| `bitmap` | 仅文件表有:bit i 置位 = 槽位 i 已安装文件;`io_file_bitmap_get()` 从中找空位 |
| `alloc_hint` | 下次 `find_next_zero_bit()` 的起点;`io_file_bitmap_set()` 后置为 `bit + 1`,`io_file_bitmap_clear()` 后置为 `bit`(刚释放的槽位优先复用) |
| `ctx->file_alloc_start/end` | 自动分配允许的 `[start, end)` 区间,由 `IORING_REGISTER_FILE_ALLOC_RANGE`(`include/uapi/linux/io_uring.h:1021` 的 `struct io_uring_file_index_range`)设置,默认整张表(`io_uring/rsrc.c:692`) |

缓冲区表 `ctx->buf_table` 就是一个裸 `io_rsrc_data`,没有位图 —— buffer 索引由用户显式给出,没有"自动挑空位"的语义。

### 2.3 slot 内嵌标志:`file_ptr` 的低两位

`io_uring/filetable.h:36-55`。`struct file` 指针至少 4 字节对齐,低 2 位空出来缓存"该文件是否支持 nowait / 是否常规文件"(`FFS_NOWAIT = 0x1`、`FFS_ISREG = 0x2`、`FFS_MASK` 取反屏蔽),这样 `io_file_get_fixed()` 不必再碰 `file->f_inode`。三个访问器:`io_fixed_file_set()`(`io_uring/filetable.h:51(io_fixed_file_set)`)写 `file_ptr = (unsigned long)file | (io_file_get_flags(file) >> REQ_F_SUPPORT_NOWAIT_BIT)`;`io_slot_file()`(`io_uring/filetable.h:46(io_slot_file)`)返回 `file_ptr & FFS_MASK`;`io_slot_flags()`(`io_uring/filetable.h:40(io_slot_flags)`)返回 `(file_ptr & ~FFS_MASK) << REQ_F_SUPPORT_NOWAIT_BIT`。

`io_file_get_flags()`(`io_uring/io_uring.c:1418(io_file_get_flags)`)返回 `REQ_F_ISREG`(`S_ISREG`)与 `REQ_F_SUPPORT_NOWAIT`(`O_NONBLOCK` 或 `FMODE_NOWAIT`),两个 bit 相邻(`BUILD_BUG_ON` 在 `io_uring/io_uring.c:1421`);`io_slot_flags()` 再左移回 `REQ_F_SUPPORT_NOWAIT_BIT`。普通文件请求在 `io_prep_async_work()` 里按 inode 哈希串行化时要算这两位(`io_uring/io_uring.c:375`),fixed file 则在 `io_file_get_fixed()` 里直接 `req->flags |= io_slot_flags(node)` 一次恢复。

### 2.4 `struct io_mapped_ubuf`:fixed buffer 的内核化身

`io_uring/rsrc.h:32(struct io_mapped_ubuf)`:

```c
enum {
	IO_REGBUF_F_KBUF		= 1,
};

struct io_mapped_ubuf {
	u64		ubuf;
	size_t		len;
	unsigned int	nr_bvecs;
	unsigned int    folio_shift;
	refcount_t	refs;
	u8		flags;
	u8		dir;
	void		(*release)(void *);
	void		*priv;
	struct bio_vec	bvec[] __counted_by(nr_bvecs);
};
```

| 字段 | 含义 |
| ---- | ---- |
| `ubuf` / `len` | 用户地址与长度;`validate_fixed_range()` 用它们判断请求的 `[buf_addr, buf_addr+len)` 是否落在缓冲区内 |
| `nr_bvecs` / `folio_shift` | bvec 段数与"每段多少字节"的对数:普通页 `PAGE_SHIFT`,合并后的大 folio 用 `folio_shift(folio)`。`io_import_fixed()` 的快速定位算法依赖"除首尾外每段等长"这一不变量 |
| `refs` | **真正的 `refcount_t`**,用于 clone buffers:多个 ring 的节点可共享同一个 `imu` |
| `flags` | `IO_REGBUF_F_KBUF`:不是用户页,而是内核 buffer(由驱动经 `io_buffer_register_request()`/`io_buffer_register_bvec()` 注册);此类 buffer 不记账(`io_buffer_account_pin()` 只在 `ctx->user` 非空且非 KBUF 时工作),读写路径拒绝把它交给 `->read_iter()`(`io_uring/rw.c:689`) |
| `dir` | 允许的方向:用户 buffer 为 `IO_BUF_DEST | IO_BUF_SOURCE`;内核 buffer 由驱动指定单向。`io_import_fixed()` 对方向不符返回 `-EFAULT` |
| `release` / `priv` | 释放回调与参数:用户 buffer 为 `io_release_ubuf`/`imu` 自身;内核 buffer 为驱动回调(如 ublk 的 `ublk_io_release`)与 `struct request *` |
| `bvec[]` | 柔性数组;段数 ≤ `IO_CACHED_BVECS_SEGS = 32` 时整个对象从 `ctx->imu_cache` 分配,否则 `kvmalloc_flex()`(`io_uring/rsrc.c:161-176`) |

`struct io_imu_folio_data`(`io_uring/rsrc.h:45`)是注册期的临时结构:`nr_pages_head`/`nr_pages_mid`/`folio_shift`/`nr_folios`/`first_folio_page_idx`,描述"这段 buffer 覆盖了哪些 folio、首 folio 从中间哪一页开始",供 `io_check_coalesce_buffer()` 与 `io_coalesce_buffer()` 使用(§4.11)。

### 2.5 `struct iou_vec` 与请求侧字段

`struct iou_vec`(`include/linux/io_uring_types.h:173`)只有 `union { struct iovec *iovec; struct bio_vec *bvec; }` 与 `nr`("number of struct iovec it can hold")。同一块内存先存放从用户拷来的 `struct iovec[]`(`io_prep_reg_iovec()`),随后**原地**被切成 `struct bio_vec[]`(`io_vec_fill_bvec()`),因为 64 位上二者都是 16 字节;32 位上 `bio_vec`(12 字节)比 `iovec`(8 字节)大,`io_import_reg_vec()` 要按比例放大申请(§4.15)。它嵌在 `io_async_rw.vec`/`io_async_msghdr.vec`/`io_async_cmd.vec` 中,随 `async_data` 进入 `rw_cache`/`netmsg_cache`/`cmd_cache`;回收时 `io_alloc_cache_vec_kasan()`(`io_uring/rsrc.h:150`)保证 KASAN 下不复用,`nr > IO_VEC_CACHE_SOFT_CAP(256)` 的直接 `io_vec_free()` 以免缓存撑爆(如 `io_uring/rw.c:141`)。

| 字段 / 标志 | 谁设置 | 谁消费 | 说明 |
| ---------- | ------ | ------ | ---- |
| `REQ_F_FIXED_FILE`(bit 0 = `IOSQE_FIXED_FILE_BIT`,`include/linux/io_uring_types.h:579`) | `io_init_req()` 整体拷贝 `sqe->flags`(`io_uring/io_uring.c:1816-1817`) | `io_assign_file()` 走 `io_file_get_fixed()`;`io_put_file()`(`io_uring/io_uring.h:427(io_put_file)`)不 `fput()`;`io_prep_async_work()` 不重算文件属性;`io_files_update_prep()` 拒绝 | `sqe->fd` 是表索引 |
| `req->file_node`(`include/linux/io_uring_types.h:808`) | `io_file_get_fixed()` | `io_req_put_rsrc_nodes()`;`io_poison_req()` 回收时写 `IO_URING_PTR_POISON`(`io_uring/io_uring.c:170`) | 被引用的 file 节点 |
| `req->buf_index`(`include/linux/io_uring_types.h:784`) | opcode prep 读 `sqe->buf_index`(`io_uring/rw.c:260`、`io_uring/net.c:411`;`URING_CMD` 要求 `IORING_URING_CMD_FIXED`,`io_uring/uring_cmd.c:201`);`IOSQE_BUFFER_SELECT` 时改存 `buf_group` | `io_find_buf_node()` 查 `ctx->buf_table` | 双重身份见 03 篇 §2.4 |
| `REQ_F_BUF_NODE` + `req->buf_node`(`include/linux/io_uring_types.h:798`,bit 定义 `include/linux/io_uring_types.h:617`) | `io_find_buf_node()` 首次命中 | `io_req_put_rsrc_nodes()`;`io_uring/rw.c:689` 拒绝对 KBUF 做 `->read_iter()` | `io_find_buf_node()` 第二次调用直接返回缓存 |
| `REQ_F_IMPORT_BUFFER`(bit 定义 `include/linux/io_uring_types.h:620`) | `io_prep_reg_iovec()`;net/uring_cmd 的 prep | rw/net 的 `->issue()` 看到它才调 `io_import_reg_vec()`/`io_import_reg_buf()`,完成后清位(`io_uring/rw.c:398`、`io_uring/net.c:667`) | "iovec 已拷好,发起前需转成 bvec" |

### 2.6 `struct io_ring_ctx` 中的相关字段

| 字段 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `file_table` / `buf_table` | 两张注册表(§2.2) | `include/linux/io_uring_types.h:398`、`include/linux/io_uring_types.h:399` |
| `node_cache` / `imu_cache` | 节点与 `io_mapped_ubuf` 的 per-ring 缓存,`io_rsrc_cache_init()` 创建(`io_uring/io_uring.c:270`),`io_rsrc_cache_free()` 释放 | `include/linux/io_uring_types.h:400`、`include/linux/io_uring_types.h:401` |
| `file_alloc_start` / `file_alloc_end` | 自动分配槽位的区间 | `include/linux/io_uring_types.h:487`、`include/linux/io_uring_types.h:488` |
| `hpage_acct` | xarray:key 为复合页 head 的 `struct page *`,value 为引用它的 buffer 数;用于"同一大页被多个 buffer 覆盖只记一次账" | `include/linux/io_uring_types.h:498`;`io_uring/io_uring.c:237` 初始化,`io_uring/io_uring.c:2300` 销毁 |
| `user` / `mm_account` | 记账对象:**仅当创建者没有 `CAP_IPC_LOCK` 时** `user = get_uid(current_user())`(`io_uring/io_uring.c:3123-3124`);`mm_account = mmgrab(current->mm)`(`io_uring/io_uring.c:3148`),注释说明只是为了进程退出后仍能 `unaccount` | `include/linux/io_uring_types.h:506`、`include/linux/io_uring_types.h:508` |

### 2.7 uAPI 速查(`include/uapi/linux/io_uring.h`)

| 结构 / 常量 | 用于 | 要点 | 位置 |
| ---------- | ---- | ---- | ---- |
| `IOSQE_FIXED_FILE` | SQE | `sqe->fd` 解释为索引 | `include/uapi/linux/io_uring.h:157` |
| `IORING_FILE_INDEX_ALLOC`(`~0U`) | openat/close/pipe 的 `file_slot`;`IORING_OP_FILES_UPDATE` 的 `off` | 让内核挑空位;用户给的 `file_slot` 是 **1 基**,内核返回的是 **0 基**索引(`__io_fixed_fd_install()` 做 `file_slot--`,`io_close_fixed()` 做 `file_slot - 1`,`io_uring/openclose.c:219`) | `include/uapi/linux/io_uring.h:141` |
| `IORING_REGISTER_FILES_SKIP`(`-2`) | `FILES_UPDATE`/`FILES_UPDATE2` 的 fd 数组 | 跳过该项;`-1` 表示删除槽位 | `include/uapi/linux/io_uring.h:801` |
| `struct io_uring_rsrc_register` | `FILES2` / `BUFFERS2` | `nr`、`flags`(`IORING_RSRC_REGISTER_SPARSE`)、`data`(数组指针,稀疏时必须为 0)、`tags` | `include/uapi/linux/io_uring.h:777` |
| `struct io_uring_rsrc_update` / `io_uring_rsrc_update2` | `FILES_UPDATE` / `FILES_UPDATE2`、`BUFFERS_UPDATE` | 前三个字段(`offset`、`resv`、`data`)布局一致,后者多 `tags`、`nr`、`resv2` | `include/uapi/linux/io_uring.h:785`、`include/uapi/linux/io_uring.h:791` |
| `struct io_uring_clone_buffers` | `CLONE_BUFFERS` | `src_fd`、`flags`(`IORING_REGISTER_SRC_REGISTERED`/`DST_REPLACE`)、`src_off`、`dst_off`、`nr`、`pad` 必须为 0 | `include/uapi/linux/io_uring.h:848` |

## 3. 核心流程

### 3.1 生命周期总览:注册表 → `io_rsrc_node` → 请求引用

```mermaid
flowchart TD
    subgraph CTX["io_ring_ctx(全部在 uring_lock 下)"]
        FT["file_table<br/>nodes[i] → node(type=FILE)<br/>file_ptr = file | FFS 位<br/>bitmap / alloc_hint"]
        BT["buf_table<br/>nodes[i] → node(type=BUFFER)<br/>node->buf = imu(bvec[] 指向 pin 住的 folio)"]
        NC["node_cache / imu_cache"]
    end
    REG["注册 / 更新<br/>io_sqe_files_register / __io_sqe_files_update<br/>io_sqe_buffers_register / __io_sqe_buffers_update<br/>openat/pipe → io_install_fixed_file<br/>驱动 → io_buffer_register_*"] -->|"io_rsrc_node_alloc(): refs = 1<br/>占住 nodes[i]"| FT
    REG -->|"同上"| BT
    REQ1["请求:io_file_get_fixed()<br/>sqe->fd = i, IOSQE_FIXED_FILE"] -->|"refs++; req->file_node = node<br/>req->flags |= io_slot_flags()"| FT
    REQ2["请求:io_find_buf_node()<br/>sqe->buf_index = i"] -->|"refs++; req->buf_node = node<br/>REQ_F_BUF_NODE"| BT
    DONE["io_free_batch_list()<br/>io_put_file():FIXED_FILE 不 fput<br/>io_req_put_rsrc_nodes(): refs--"] --> REQ1
    DONE --> REQ2
    UPD["更新/删除:io_reset_rsrc_node()<br/>nodes[i] = NULL,旧 node refs--"] --> FT
    UPD --> BT
    UNREG["注销:io_free_file_tables()<br/>io_rsrc_data_free()<br/>逐槽 io_put_rsrc_node()"] --> FT
    UNREG --> BT
    FREE["refs == 0 → io_free_rsrc_node()<br/>tag≠0 → io_post_aux_cqe(tag, 0, 0)<br/>FILE: fput(io_slot_file)<br/>BUFFER: io_buffer_unmap()"] -.-> NC
    FT -.-> FREE
    BT -.-> FREE
    REQ1 -.-> FREE
    REQ2 -.-> FREE
```

图中省略了 splice(`SPLICE_F_FD_IN_FIXED`)、msg_ring、cancel 对文件表的额外引用,见 §4.9。读图的三个要点:(1)**注册表、请求都是 `refs` 的持有者**,更新/注销只是让注册表放手,真正释放一定发生在最后一个持有者之后,而那可能发生在 `io_free_batch_list()` 中;(2)`refs` 是普通 int,因为所有路径都持 `uring_lock` —— 请求侧若来自 io-wq(`IO_URING_F_UNLOCKED`),由 `io_ring_submit_lock()`(`io_uring/io_uring.h:441(io_ring_submit_lock)`)临时加锁;(3)`tag` 的 CQE 在 `io_free_rsrc_node()` 中投递,等价于"该资源的所有在途请求已完成"的通知。

### 3.2 fixed files:注册、分配、安装、移除、注销

```text
io_uring_register(IORING_REGISTER_FILES)        io_uring/register.c:843   [uring_lock]
 └─ io_sqe_files_register()                     io_uring/rsrc.c:630
     ├─ io_alloc_file_tables()                  io_uring/filetable.c:43   nodes[] + bitmap
     ├─ 逐项:fget(fd) → io_rsrc_node_alloc(FILE) → io_fixed_file_set() → io_file_bitmap_set()
     └─ io_file_table_set_alloc_range(ctx, 0, nr)                       io_uring/filetable.h:58
IORING_REGISTER_FILES2 → io_register_rsrc()    io_uring/rsrc.c:472      同上,允许 SPARSE 与 tags
IORING_REGISTER_FILES_UPDATE(_2) → io_register_files_update():443 / io_register_rsrc_update():458
 └─ __io_register_rsrc_update():423 → __io_sqe_files_update():300      逐项替换/删除,io_reset_rsrc_node()
IORING_OP_FILES_UPDATE(SQE) → io_files_update_prep():504 → io_files_update():571
 ├─ off == IORING_FILE_INDEX_ALLOC → io_files_update_with_index_alloc():521 → __io_fixed_fd_install()
 └─ 否则 → __io_register_rsrc_update(IORING_RSRC_FILE)
openat/pipe(SQE 带 file_slot) → io_fixed_fd_install()       io_uring/filetable.c:114
 └─ __io_fixed_fd_install():90 → io_file_bitmap_get():16 挑空位 → io_install_fixed_file():62 安装
close(SQE 带 file_slot) → __io_close_fixed() io_uring/openclose.c:203 → io_fixed_fd_remove():129
IORING_UNREGISTER_FILES → io_sqe_files_unregister():620 → io_free_file_tables():55
IORING_REGISTER_FILE_ALLOC_RANGE → io_register_file_alloc_range():146
请求:io_assign_file() io_uring/io_uring.c:411 → io_file_get_fixed():1671 → io_rsrc_node_lookup() + refs++
完成:io_free_batch_list():1158 → io_put_file()(不 fput) → io_req_put_rsrc_nodes():1146
```

三条安装路径(`io_sqe_files_register()`、`__io_sqe_files_update()`、`io_install_fixed_file()`)的共同规则:拒绝 io_uring 自己的文件(`io_uring/io_uring.c:2820(io_is_uring_fops)`),槽位已被占时先 `io_reset_rsrc_node()` 放掉旧节点,再 `io_fixed_file_set()`、`io_file_bitmap_set()`。区别在于:`io_install_fixed_file()` 还拒绝 `FMODE_PATH`(`io_uring/filetable.c:69`,注释说 `fget()` 本来也会拒绝),并且只有它需要处理"槽位为空时要置位图"(`io_uring/filetable.c:83-84`:旧节点存在则位已置,不存在才 `io_file_bitmap_set()`)。`io_fixed_fd_remove()`(`io_uring/filetable.c:129(io_fixed_fd_remove)`)查表、reset、`io_file_bitmap_clear()`(把 `alloc_hint` 拉回该位),空槽返回 `-EBADF`;`io_register_file_alloc_range()`(`io_uring/filetable.c:146(io_register_file_alloc_range)`)校验 `off + len` 不溢出且不超过表长后调 `io_file_table_set_alloc_range()`(`io_uring/filetable.h:58(io_file_table_set_alloc_range)`,同时重置 `alloc_hint = off`),`len == 0` 等于关闭自动分配 —— `io_sqe_files_unregister()` 正是用 `(ctx, 0, 0)` 做到这一点。

### 3.3 fixed buffer:用户 iov → pin pages → bvec → 请求 iov_iter

```mermaid
flowchart LR
    A["用户 iovec[]<br/>iov_base / iov_len"] --> B["io_sqe_buffers_register():964<br/>iovec_from_user() 逐项拷贝<br/>arg==NULL 则全部稀疏"]
    B --> C["io_sqe_buffer_register():869<br/>io_validate_user_buf_range():131<br/>len≠0、≤1TB、地址无溢出"]
    C --> D["io_pin_pages()  io_uring/memmap.c:55<br/>pin_user_pages_fast(FOLL_WRITE|FOLL_LONGTERM)<br/>返回 struct page *[]"]
    D --> E{"nr_pages>1 且<br/>io_check_coalesce_buffer():822<br/>同尺寸 folio 内页连续?"}
    E -- "是且 folio>1 页" --> F["io_coalesce_buffer():784<br/>每个 folio 只保留 head 页<br/>unpin_user_folio(nr-1)<br/>folio_shift = folio 的 shift"]
    E -- "否" --> G["folio_shift = PAGE_SHIFT"]
    F --> H["io_buffer_account_pin():737<br/>非复合页逐页计数;复合页按 head 去重<br/>hpage_acct_ref():33 → io_account_mem():114"]
    G --> H
    H --> I["io_alloc_imu():161<br/>≤32 段走 imu_cache<br/>填 ubuf/len/dir/refs=1/release<br/>每页或每 folio 一个 bvec"]
    I --> J["ctx->buf_table.nodes[i] = node"]
    J --> K["标量:io_import_reg_buf():1281<br/>io_find_buf_node():1258 refs++<br/>io_import_fixed():1206 定位起始 bvec<br/>直接设 iter->iov_offset"]
    J --> L["向量:io_prep_reg_iovec():1755<br/>拷 iovec 到 iou_vec,置 REQ_F_IMPORT_BUFFER<br/>io_import_reg_vec():1687 估段数<br/>io_vec_fill_bvec():1542 原地切出 bvec"]
    K --> M["iov_iter(ITER_BVEC) → read_iter / sendmsg"]
    L --> M
    M --> N["io_req_put_rsrc_nodes(): refs--<br/>注销/替换 → io_buffer_unmap():211<br/>unpin_user_folio × nr_bvecs<br/>io_unaccount_mem()"]
```

固定缓冲区的价值在最后两步:请求路径**不再触碰页表** —— `iov_iter_bvec()` 只是把 `iter->bvec` 指向 `imu->bvec` 中的某一段,偏移由 `iter->iov_offset` 直接给出;块层随后把 bvec 合并进 bio(见 [../block/02-block-bio.md](../block/02-block-bio.md))。

### 3.4 更新语义:替换、删除、跳过与 tag

| 操作 | fixed files | fixed buffers |
| ---- | ----------- | ------------- |
| 替换 | `fd >= 0`:`fget()` → 新节点 → `io_reset_rsrc_node()` 放旧节点 → 安装 | `iov_base != NULL`:注册新 buffer → `io_reset_rsrc_node()` → 安装 |
| 删除 | `fd == -1`(且 `tag == 0`) | `iov_base == NULL && iov_len == 0`(`io_sqe_buffer_register()` 返回 `NULL`,`io_uring/rsrc.c:881-886`);`iov_base == NULL` 但 `iov_len != 0` → `-EFAULT` |
| 跳过 | `fd == IORING_REGISTER_FILES_SKIP(-2)`(且 `tag == 0`),只存在于更新路径;`io_sqe_files_register()` 对 `-2` 不做特殊处理,`fget(-2)` 失败返回 `-EBADF` | 无 |
| 稀疏注册 | `IORING_REGISTER_FILES` 传 `fds == NULL` 或 `fd == -1`;`FILES2` 用 `IORING_RSRC_REGISTER_SPARSE` 且 `data == 0` | `BUFFERS` 传 `arg == NULL`;`BUFFERS2` 同 FILES2 |
| tag | 每项可带;替换后旧节点归零时投 CQE | 同左;稀疏项带 tag → `-EINVAL` |

更新函数返回**已处理的项数**(>0)或首个错误(<0),`done ? done : err`(`io_uring/rsrc.c:367`、`io_uring/rsrc.c:420`),这是 io_uring 注册类接口的通用约定。注册失败时先 `io_clear_table_tags()`(`io_uring/rsrc.c:263(io_clear_table_tags)`)把所有节点 tag 清零再注销(`io_uring/rsrc.c:694-696`、`io_uring/rsrc.c:1025-1027`),避免回滚路径为从未生效的 tag 投递 CQE。

### 3.5 请求侧取用 fixed buffer 的两条路径

- **标量**:`READ_FIXED`/`WRITE_FIXED`、带 `IORING_RECVSEND_FIXED_BUF` 的 `SEND`/`RECV`/`SEND_ZC`、带 `IORING_URING_CMD_FIXED` 的 `URING_CMD`。opcode prep 只记录 `req->buf_index`,真正的 `io_import_reg_buf()` 推迟到 `->issue()`(rw 在 `io_uring/rw.c:359(io_init_rw_fixed)` 中进行,且 `io->bytes_done != 0` 的重试不再重做)。
- **向量**:`READV_FIXED`/`WRITEV_FIXED`(`io_uring/rw.c:412(io_prep_readv_fixed)`)、`SEND_VECTORIZED + FIXED_BUF`。prep 阶段 `io_prep_reg_iovec()` 把用户 `iovec[]` 拷进 `iou_vec.iovec` 并置 `REQ_F_IMPORT_BUFFER`;issue 阶段 `io_import_reg_vec()` 把它原地切成 bvec。每个 iovec 必须完整落在同一个注册 buffer 内(`validate_fixed_range()` 逐个检查);由于 `req->buf_index` 只有一个,一次向量操作只能引用一个 buffer(推测:与 5.x 行为一致)。

### 3.6 clone buffers(`IORING_REGISTER_CLONE_BUFFERS`)

目的:把 ring A 已注册的 buffer 表复制到 ring B,**不重新 pin 页、不重新记账**,只共享 `imu`(`refcount_inc(&src_node->buf->refs)`)。流程(`io_uring/rsrc.c:1473(io_register_clone_buffers)` → `io_uring/rsrc.c:1353(io_clone_buffers)`):

1. 校验 flags、`pad`、目标表是否为空(非空必须带 `IORING_REGISTER_DST_REPLACE`);`src_fd` 可用 `IORING_REGISTER_SRC_REGISTERED` 从 `tctx->registered_rings[]` 取(`io_uring/io_uring.c:2665(io_uring_ctx_get_file)`,归 15 篇)。
2. 两个 ring 不同时:`mutex_unlock(&ctx->uring_lock)` 后 `io_uring/rsrc.c:1344(lock_two_rings)` 按地址顺序加锁(避免 ABBA),第二个用 `mutex_lock_nested`;若源 ring 设置了 `IORING_SETUP_SINGLE_ISSUER` 且提交者不是当前任务 → `-EEXIST`。
3. `io_clone_buffers()` 要求 `ctx->user`/`mm_account` 与源相同(`io_uring/rsrc.c:1367`),因为记账是共享的;按 `dst_off`/`src_off`/`nr` 构造新表:范围前的旧节点 `refs++` 保留,范围内每个源节点新建一个目标节点指向同一 `imu` 并 `io_uring/rsrc.c:1293(io_buffer_acct_cloned_hpages)` 给复合页引用 +1,范围后的旧节点保留;`DST_REPLACE` 时 `io_rsrc_data_free()` 放掉整张旧表。**节点不共享,`imu` 共享**:`imu->refs` 是这条共享链的计数;大页引用只加 `hpage_acct` 不加配额(内存只记一次账)。
4. 解锁源 ring;非 registered 的源 `fput()`。

### 3.7 ring 销毁时的释放顺序

`io_ring_ctx_free()`(`io_uring/io_uring.c:2250(io_ring_ctx_free)`)在 `uring_lock` 下先 `io_sqe_buffers_unregister()`、`io_sqe_files_unregister()`(`io_uring/io_uring.c:2256-2257`),再注销 zcrx/eventfd、`io_free_alloc_caches()`(含 `io_rsrc_cache_free()`),之后 `mmdrop(ctx->mm_account)`、`free_uid(ctx->user)`、`xa_destroy(&ctx->hpage_acct)`(`io_uring/io_uring.c:2300`)。顺序有意义:注销时 `io_unaccount_mem()` 还要访问 `mm_account->pinned_vm` 与 `user->locked_vm`,所以它们必须晚于两张表释放;缓存也必须晚于最后一个节点归还。

## 4. 关键代码走读

### 4.1 `io_uring/rsrc.c:229(io_rsrc_node_alloc)` 与 `io_uring/rsrc.c:600(io_free_rsrc_node)` —— 节点的生与死

```c
struct io_rsrc_node *io_rsrc_node_alloc(struct io_ring_ctx *ctx, int type)
{
	struct io_rsrc_node *node = io_cache_alloc(&ctx->node_cache,
						   GFP_KERNEL_ACCOUNT);

	if (node) {
		node->type = type;
		node->refs = 1;
		node->tag = 0;		/* file_ptr 同样清零 */
	}
	return node;
}

void io_free_rsrc_node(struct io_ring_ctx *ctx, struct io_rsrc_node *node)
{
	if (node->tag)
		io_post_aux_cqe(ctx, node->tag, 0, 0);

	switch (node->type) {
	case IORING_RSRC_FILE:
		fput(io_slot_file(node));
		break;
	case IORING_RSRC_BUFFER:
		io_buffer_unmap(ctx, node->buf);	/* §4.12 */
		break;
	}
	io_cache_free(&ctx->node_cache, node);
}
```

分配:先查 `node_cache`,空则 `kvmalloc`(`io_uring/alloc_cache.h:54(io_cache_alloc)`);成功时 `refs = 1` 归注册表,`file_ptr = 0` 让 `io_slot_file()` 返回 NULL。释放:调用者持 `uring_lock`(由 `io_put_rsrc_node()` 断言);tag 非零先投 CQE(`io_post_aux_cqe()` 会走 CQ 溢出链,`io_uring/io_uring.c:892(io_post_aux_cqe)`),再按类型释放:`FILE` 的 `fput()` 可能触发文件真正关闭,`BUFFER` 的 `io_buffer_unmap()` 见 §4.12;最后节点回缓存。省略的 `default` 分支只有 `WARN_ON_ONCE(1)`。

### 4.2 `io_uring/rsrc.h:100(io_put_rsrc_node)` 与 `io_uring/rsrc.h:107(io_reset_rsrc_node)` —— 引用计数原语

```c
static inline void io_put_rsrc_node(struct io_ring_ctx *ctx, struct io_rsrc_node *node)
{
	lockdep_assert_held(&ctx->uring_lock);
	if (!--node->refs)
		io_free_rsrc_node(ctx, node);
}

static inline bool io_reset_rsrc_node(struct io_ring_ctx *ctx,
				      struct io_rsrc_data *data,
				      unsigned int index)
{
	struct io_rsrc_node *node;

	if (index >= data->nr)
		return false;
	index = array_index_nospec(index, data->nr);
	node = data->nodes[index];
	if (!node)
		return false;
	io_put_rsrc_node(ctx, node);
	data->nodes[index] = NULL;
	return true;
}
```

`io_rsrc_node_lookup()`(`io_uring/rsrc.h:92(io_rsrc_node_lookup)`):`index < nr` 时返回 `nodes[array_index_nospec(index, nr)]`,否则 NULL —— `array_index_nospec()` 阻止 CPU 用越界索引投机访问 `nodes[]`。`put`:前减后判零,归零即释放;返回 void。`reset`:返回"槽位原本是否有节点",有的话放掉引用并把槽位置 NULL —— 调用方用它决定是否要动文件表位图(§4.4)。`io_rsrc_data_free()`(`io_uring/rsrc.c:275(io_rsrc_data_free)`)就是对整张表逆序做 reset 再 `kvfree(nodes)`;`io_rsrc_data_alloc()`(`io_uring/rsrc.c:289(io_rsrc_data_alloc)`)分配 `nodes[]` 并写 `nr`。

### 4.3 `io_uring/filetable.c:16(io_file_bitmap_get)` 与 `io_uring/filetable.h:29(io_file_bitmap_set)` —— 位图与 `alloc_hint`

```c
	if (table->alloc_hint < ctx->file_alloc_start ||
	    table->alloc_hint >= ctx->file_alloc_end)
		table->alloc_hint = ctx->file_alloc_start;

	do {
		ret = find_next_zero_bit(table->bitmap, nr, table->alloc_hint);
		if (ret != nr)
			return ret;

		if (table->alloc_hint == ctx->file_alloc_start)
			break;
		nr = table->alloc_hint;
		table->alloc_hint = ctx->file_alloc_start;
	} while (1);

	return -ENFILE;
```

`io_file_bitmap_get()`:无输入,读 `ctx->file_alloc_start/end`(`nr` 初值 `file_alloc_end`)与 `table->alloc_hint`;调用者持 `uring_lock`。先在 `[hint, end)` 找 0 位;找不到再回头扫 `[start, hint)` 一次;两段都满返回 `-ENFILE`。没有位图(`bitmap == NULL`,从未注册文件)也返回 `-ENFILE`。两个内联函数对称:`io_file_bitmap_set()` 是 `WARN_ON_ONCE(test_bit)` + `__set_bit` + `alloc_hint = bit + 1`;`io_file_bitmap_clear()`(`io_uring/filetable.h:22(io_file_bitmap_clear)`)是 `WARN_ON_ONCE(!test_bit)` + `__clear_bit` + `alloc_hint = bit`,于是刚关闭的槽位会被下一次自动分配优先复用。

### 4.4 `io_uring/filetable.c:62(io_install_fixed_file)` 与 `io_uring/filetable.c:90(__io_fixed_fd_install)` —— 安装一个文件

```c
static int io_install_fixed_file(struct io_ring_ctx *ctx, struct file *file,
				 u32 slot_index)
{
	struct io_rsrc_node *node;

	if (io_is_uring_fops(file))
		return -EBADF;
	if (file->f_mode & FMODE_PATH)
		return -EBADF;
	if (!ctx->file_table.data.nr)
		return -ENXIO;
	if (slot_index >= ctx->file_table.data.nr)
		return -EINVAL;

	node = io_rsrc_node_alloc(ctx, IORING_RSRC_FILE);
	if (!node)
		return -ENOMEM;

	if (!io_reset_rsrc_node(ctx, &ctx->file_table.data, slot_index))
		io_file_bitmap_set(&ctx->file_table, slot_index);
	/* ... nodes[slot_index] = node; io_fixed_file_set(node, file) */
	return 0;
}
```

`io_install_fixed_file()`(`__must_hold(&ctx->uring_lock)`)接管调用者的 `file` 引用(来自 `fget()` 或 `open` 刚得到的引用),成功后由节点持有;失败时**不** `fput()`,由调用方处理。返回:0 成功;`-EBADF`(io_uring 文件或 `FMODE_PATH`)、`-ENXIO`(无表)、`-EINVAL`(槽位越界)、`-ENOMEM`。`__io_fixed_fd_install()` 把用户的 1 基槽位 `file_slot--`,或用 `io_file_bitmap_get()` 挑空位;成功且为自动分配时返回 0 基槽位(≥ 0),否则返回 0 或负错误。外层 `io_fixed_fd_install()`(`io_uring/filetable.c:114(io_fixed_fd_install)`)加锁并在失败时 `fput(file)`(注释明确这是它的契约)。

### 4.5 `io_uring/rsrc.c:630(io_sqe_files_register)` —— 批量注册与稀疏表

```c
	/* 已有表 -EBUSY;nr_args == 0 -EINVAL;超过 IORING_MAX_FIXED_FILES 或
	 * RLIMIT_NOFILE -EMFILE;io_alloc_file_tables() 失败 -ENOMEM */
	for (i = 0; i < nr_args; i++) {
		struct io_rsrc_node *node;
		u64 tag = 0;

		ret = -EFAULT;
		if (tags && copy_from_user(&tag, &tags[i], sizeof(tag)))
			goto fail;
		if (fds && copy_from_user(&fd, &fds[i], sizeof(fd)))
			goto fail;
		/* allow sparse sets */
		if (!fds || fd == -1) {
			ret = -EINVAL;
			if (tag)
				goto fail;
			continue;
		}
		/* ... fget(fd) → io_is_uring_fops() → io_rsrc_node_alloc()
		 *     → nodes[i] = node → io_fixed_file_set() → io_file_bitmap_set() */
	}
	io_file_table_set_alloc_range(ctx, 0, ctx->file_table.data.nr);	/* 整张表 */
	return 0;
fail:
	io_clear_table_tags(&ctx->file_table.data);
	io_sqe_files_unregister(ctx);
	return ret;
```

一次只能注册一张表,不能重复调用扩容。`fds == NULL` 或 `fd == -1` 的槽位是稀疏的(无节点、位图清零),但稀疏项不允许带 tag。逐项 `fget()`,拒绝 io_uring 文件(`-EBADF`);任何一项失败都整体回滚:清 tag、`io_sqe_files_unregister()`(`io_uring/rsrc.c:620(io_sqe_files_unregister)`,内部 `io_free_file_tables()`(`io_uring/filetable.c:55(io_free_file_tables)`)逐节点 `put`、`fput` 已装的文件,再 `io_file_table_set_alloc_range(ctx, 0, 0)` 让自动分配失效)。成功时分配区间设为整张表。

### 4.6 `io_uring/rsrc.c:300(__io_sqe_files_update)` —— 逐项替换 / 删除 / 跳过

```c
		if ((fd == IORING_REGISTER_FILES_SKIP || fd == -1) && tag) {
			err = -EINVAL;
			break;
		}
		if (fd == IORING_REGISTER_FILES_SKIP)
			continue;

		i = array_index_nospec(up->offset + done, ctx->file_table.data.nr);

		if (fd != -1) {
			struct file *file = fget(fd);
			struct io_rsrc_node *node;
			/* ... -EBADF / io_is_uring_fops() / io_rsrc_node_alloc() */
			if (io_reset_rsrc_node(ctx, &ctx->file_table.data, i))
				io_file_bitmap_clear(&ctx->file_table, i);
			ctx->file_table.data.nodes[i] = node;
			if (tag)
				node->tag = tag;
			io_fixed_file_set(node, file);
			io_file_bitmap_set(&ctx->file_table, i);
		} else if (io_reset_rsrc_node(ctx, &ctx->file_table.data, i)) {
			io_file_bitmap_clear(&ctx->file_table, i);
		}
	}
	return done ? done : err;
```

前置检查 `-ENXIO`(无表)与 `-EINVAL`(`offset + nr_args` 越界);每轮先 `copy_from_user()` 读 `tags[done]`(若有)与 `fds[done]`,失败 `-EFAULT`。循环里每个 `fd` 三种语义见 §3.4;替换时先 `clear` 再 `set` 位图,使 `alloc_hint` 落在 `i + 1`;删除时只在槽位确有节点时清位图。注意:**旧节点的释放是"放下引用"而非等待** —— 若有在途请求还握着它,`fput()` 推迟到那些请求完成;tag CQE 就是这一时刻的通知。省略部分的 `fput(file)` 只出现在 `-EBADF`/`-ENOMEM` 分支。`__io_sqe_buffers_update()`(`io_uring/rsrc.c:370(__io_sqe_buffers_update)`)结构完全相同,只是用 `iovec_from_user()` 逐项读 `struct iovec`(compat 下步进 `sizeof(struct compat_iovec)`)、调 `io_sqe_buffer_register()`,对 `ctx->buf_table` 操作、不涉及位图。

### 4.7 `io_uring/rsrc.c:472(io_register_rsrc)` 与 `io_uring/rsrc.c:423(__io_register_rsrc_update)` —— FILES2/BUFFERS2 的统一入口

```c
	/* keep it extendible */
	if (size != sizeof(rr))
		return -EINVAL;

	memset(&rr, 0, sizeof(rr));
	if (copy_from_user(&rr, arg, size))
		return -EFAULT;
	if (!rr.nr || rr.resv2)
		return -EINVAL;
	if (rr.flags & ~IORING_RSRC_REGISTER_SPARSE)
		return -EINVAL;

	switch (type) {
	case IORING_RSRC_FILE:
		if (rr.flags & IORING_RSRC_REGISTER_SPARSE && rr.data)
			break;
		return io_sqe_files_register(ctx, u64_to_user_ptr(rr.data),
					     rr.nr, u64_to_user_ptr(rr.tags));
	/* case IORING_RSRC_BUFFER 同构,调 io_sqe_buffers_register() */
	}
	return -EINVAL;
```

`size` 必须等于 `struct io_uring_rsrc_register` 的大小(注释 "keep it extendible":将来扩字段靠 size 区分版本)。`SPARSE` 与非零 `data` 互斥。更新侧 `io_register_rsrc_update()`(`io_uring/rsrc.c:458(io_register_rsrc_update)`)校验 `size == sizeof(up2)`、`up.nr != 0`、`resv/resv2 == 0` 后以 `up.nr` 为项数;旧接口 `io_register_files_update()`(`io_uring/rsrc.c:443(io_register_files_update)`)把更短的 `struct io_uring_rsrc_update` 拷到清零后的 `update2` 前缀上,项数来自系统调用参数 `nr_args`。二者都汇入 `__io_register_rsrc_update()`:`lockdep_assert_held(&ctx->uring_lock)`、`check_add_overflow(offset, nr_args)` → `-EOVERFLOW`,再按 `type` 分派。

### 4.8 `io_uring/rsrc.c:571(io_files_update)` 与 `io_uring/rsrc.c:504(io_files_update_prep)` —— 用 SQE 更新文件表

```c
int io_files_update_prep(struct io_kiocb *req, const struct io_uring_sqe *sqe)
{
	struct io_rsrc_update *up = io_kiocb_to_cmd(req, struct io_rsrc_update);
	/* 拒绝 REQ_F_FIXED_FILE | REQ_F_BUFFER_SELECT、rw_flags、splice_fd_in */
	up->offset = READ_ONCE(sqe->off);
	up->nr_args = READ_ONCE(sqe->len);
	if (!up->nr_args)
		return -EINVAL;
	up->arg = READ_ONCE(sqe->addr);
	return 0;
}

int io_files_update(struct io_kiocb *req, unsigned int issue_flags)
{
	/* ... up = cmd;up2 = {offset = up->offset, data = up->arg, 其余 0} */
	if (up->offset == IORING_FILE_INDEX_ALLOC) {
		ret = io_files_update_with_index_alloc(req, issue_flags);
	} else {
		io_ring_submit_lock(ctx, issue_flags);
		ret = __io_register_rsrc_update(ctx, IORING_RSRC_FILE,
						&up2, up->nr_args);
		io_ring_submit_unlock(ctx, issue_flags);
	}
	/* ... ret < 0 → req_set_fail();io_req_set_res(req, ret, 0) */
	return IOU_COMPLETE;
}
```

SQE 约定:`off` = 起始槽位或 `IORING_FILE_INDEX_ALLOC`,`addr` = `__s32 fd[]` 用户地址,`len` = 个数;该 opcode 不接受 `IOSQE_FIXED_FILE`/`BUFFER_SELECT` 与 `rw_flags`/`splice_fd_in`。`offset == IORING_FILE_INDEX_ALLOC` 时走 `io_files_update_with_index_alloc()`(`io_uring/rsrc.c:521(io_files_update_with_index_alloc)`):逐个 `get_user(fd)` → `fget()` → **持锁调 `__io_fixed_fd_install()` 并保持锁直到 `put_user(ret, &fds[done])` 写回槽位号**(注释:若中间放锁,槽位可能被关闭并复用);写回失败则 `io_fixed_fd_remove()` 回滚。结果写入 `cqe->res`(已处理个数或错误),总是返回 `IOU_COMPLETE`。

### 4.9 `io_uring/io_uring.c:1671(io_file_get_fixed)` 与 `io_uring/io_uring.c:411(io_assign_file)` —— 请求如何拿到文件

```c
inline struct file *io_file_get_fixed(struct io_kiocb *req, int fd,
				      unsigned int issue_flags)
{
	struct io_ring_ctx *ctx = req->ctx;
	struct io_rsrc_node *node;
	struct file *file = NULL;

	io_ring_submit_lock(ctx, issue_flags);
	node = io_rsrc_node_lookup(&ctx->file_table.data, fd);
	if (node) {
		node->refs++;
		req->file_node = node;
		req->flags |= io_slot_flags(node);
		file = io_slot_file(node);
	}
	io_ring_submit_unlock(ctx, issue_flags);
	return file;
}
```

`fd` 是 `sqe->fd`(提交期暂存在 `req->cqe.fd`,见 03 篇 §3.3)。持锁查表、`refs++`、记 `req->file_node`、用 slot 内嵌位恢复 `REQ_F_SUPPORT_NOWAIT`/`REQ_F_ISREG`;槽位为空返回 NULL → `io_assign_file()`(`req->file` 已有或 `!def->needs_file` 时直接返回 true,否则按 `REQ_F_FIXED_FILE` 二选一)返回 false → 请求以 `-EBADF` 失败。完成后 `io_put_file()` 因 `REQ_F_FIXED_FILE` 跳过 `fput()`,`io_free_batch_list()`(`io_uring/io_uring.c:1158(io_free_batch_list)`)紧接着调 `io_req_put_rsrc_nodes()`(`io_uring/io_uring.c:1146(io_req_put_rsrc_nodes)`)对 `file_node` 与 `buf_node` 各 `put` 一次。其他引用点:`io_splice_get_file()`(`io_uring/splice.c:59(io_splice_get_file)`,`SPLICE_F_FD_IN_FIXED`,把节点存进 `sp->rsrc_node` 由 cleanup 放)、`io_msg_grab_file()`(`io_uring/msg_ring.c:176(io_msg_grab_file)`,在锁内 `get_file()` 而不加节点引用)、`__io_sync_cancel()`(`io_uring/cancel.c:281`)、`IORING_OP_NOP`(`io_uring/nop.c:65`)。

### 4.10 `io_uring/rsrc.c:737(io_buffer_account_pin)` 与 `io_uring/rsrc.c:33(hpage_acct_ref)` / `io_uring/rsrc.c:84(__io_account_mem)` —— 记账

```c
	for (i = 0; i < nr_pages; i++) {
		struct page *hpage;
		bool acct_new;

		if (!PageCompound(pages[i])) {
			acct_pages++;
			continue;
		}

		hpage = compound_head(pages[i]);
		if (hpage == seen)
			continue;
		seen = hpage;

		ret = hpage_acct_ref(ctx, hpage, &acct_new);
		if (ret) {
			io_buffer_unaccount_hpages(ctx, pages, i);
			return ret;
		}
		if (acct_new)
			acct_pages += page_size(hpage) >> PAGE_SHIFT;
		cond_resched();
	}
```

记账有两层。**页层**:`hpage_acct_ref()` 以复合页 head 指针为 key 在 `ctx->hpage_acct` xarray 中计数(`xa_load`/`xa_reserve`/`xa_store`,持 `uring_lock`),通过 `acct_new` 告知调用者该 ring 是否首次引用此大页;只有首次引用才把整个大页的页数计入 `acct_pages`,普通页逐页计;函数开头 `!ctx->user` 直接返回 0。**配额层**:`io_account_mem()`(`io_uring/rsrc.c:114(io_account_mem)`)先 `__io_account_mem()` 用 `atomic_long_try_cmpxchg` 把页数累加到 `user->locked_vm`,超过 `RLIMIT_MEMLOCK >> PAGE_SHIFT` 返回 `-ENOMEM`;成功再 `atomic64_add(nr_pages, &mm_account->pinned_vm)`。失败回滚:`io_buffer_unaccount_hpages()`(`io_uring/rsrc.c:712(io_buffer_unaccount_hpages)`)按同样的 head 去重规则把 xarray 计数退回。源码中没有 memcg 相关调用,`GFP_KERNEL_ACCOUNT` 只影响内核对象本身的 memcg 记费。

### 4.11 `io_uring/rsrc.c:869(io_sqe_buffer_register)` —— pin、合并、构 bvec

```c
	/* iov_base == NULL:iov_len != 0 → -EFAULT;iov_len == 0 → 返回 NULL(删除) */
	/* ... io_validate_user_buf_range();node = io_rsrc_node_alloc(ctx, IORING_RSRC_BUFFER) */
	pages = io_pin_pages((unsigned long) iov->iov_base, iov->iov_len,
				&nr_pages);
	/* If it's huge page(s), try to coalesce them into fewer bvec entries */
	if (nr_pages > 1 && io_check_coalesce_buffer(pages, nr_pages, &data)) {
		if (data.nr_pages_mid != 1)
			coalesced = io_coalesce_buffer(&pages, &nr_pages, &data);
	}
	/* ... imu = io_alloc_imu(ctx, nr_pages);imu->nr_bvecs = nr_pages;
	 *     io_buffer_account_pin(ctx, pages, nr_pages);imu->ubuf/len 填用户值 */
	imu->folio_shift = PAGE_SHIFT;
	imu->release = io_release_ubuf;
	imu->priv = imu;
	imu->dir = IO_BUF_DEST | IO_BUF_SOURCE;
	if (coalesced)
		imu->folio_shift = data.folio_shift;
	refcount_set(&imu->refs, 1);

	off = (unsigned long)iov->iov_base & ~PAGE_MASK;
	if (coalesced)
		off += data.first_folio_page_idx << PAGE_SHIFT;

	node->buf = imu;
	/* 循环 nr_pages 次:bvec_set_page(&imu->bvec[i], pages[i],
	 *   min(size, folio_size - off), off);之后 off = 0、size -= vec_len */
```

返回三态:`NULL` = 删除该项;`ERR_PTR` = 错误;节点 = 成功。`io_pin_pages()`(`io_uring/memmap.c:55(io_pin_pages)`)返回按页排列的 `page *[]`(已 pin,`FOLL_WRITE | FOLL_LONGTERM`,见 [../memory/48-mm-gup.md](../memory/48-mm-gup.md))。合并判定 `io_check_coalesce_buffer()`(`io_uring/rsrc.c:822(io_check_coalesce_buffer)`):首 folio 可以从中间开始(`first_folio_page_idx`),其后每个 folio 必须整块、同尺寸、页连续;满足且 folio 大于 1 页时 `io_coalesce_buffer()`(`io_uring/rsrc.c:784(io_coalesce_buffer)`)把页数组压缩成 folio head 数组,并对每个 folio `unpin_user_folio(folio, nr - 1)` 只留一个 pin(`io_release_ubuf()`(`io_uring/rsrc.c:149(io_release_ubuf)`)之后每 bvec 放 1 个,正好平衡)。末尾的 bvec 构造保证"除首段(含页内偏移 `off`)与尾段外,每段恰好一个 folio",这是 `io_import_fixed()` 算术的前提。失败路径(`done:` 标签)unpin 全部页、`io_free_imu()`、节点回缓存。

### 4.12 `io_uring/rsrc.c:211(io_buffer_unmap)` 与 `io_uring/rsrc.c:178(io_buffer_unaccount_pages)` —— 释放与去重

```c
		hpage = compound_head(page);
		if (hpage == seen)
			continue;
		seen = hpage;

		/* Unaccount on last reference */
		if (hpage_acct_unref(ctx, hpage))
			acct += page_size(hpage) >> PAGE_SHIFT;
		cond_resched();
	}
	return acct;
}

static void io_buffer_unmap(struct io_ring_ctx *ctx, struct io_mapped_ubuf *imu)
{
	unsigned long acct_pages;

	/* Always decrement, so it works for cloned buffers too */
	acct_pages = io_buffer_unaccount_pages(ctx, imu);
	if (unlikely(refcount_read(&imu->refs) > 1)) {
		if (!refcount_dec_and_test(&imu->refs))
			return;
	}
	/* ... io_unaccount_mem();imu->release(imu->priv);io_free_imu(ctx, imu) */
}
```

`io_buffer_unaccount_pages()` 对 KBUF 或 `!ctx->user` 直接返回 0;否则遍历 bvec(合并后每段一个 head 页;未合并时同一 folio 的相邻页 `compound_head` 相同,被 `seen` 过滤),普通页 `acct++`,`hpage_acct_unref()`(`io_uring/rsrc.c:58(hpage_acct_unref)`)在计数归零时 `xa_erase` 并返回 true,此时才把整页数计入归还量。`io_buffer_unmap()` **总是**先做这一步(克隆 ring 的节点也要递减自己在 `hpage_acct` 中的引用,注释 "so it works for cloned buffers too"),然后仅当自己是 `imu->refs` 的最后一个持有者才 `io_unaccount_mem()`(`io_uring/rsrc.c:104(io_unaccount_mem)`,回到 `locked_vm`/`pinned_vm`)、调 `release()`、释放 `imu`。这样 N 个克隆节点各退一次大页引用,但配额只退一次。

### 4.13 `io_uring/rsrc.c:964(io_sqe_buffers_register)` —— 表级注册

```c
	/* 已有表 -EBUSY;nr_args 超过 IORING_MAX_REG_BUFFERS -EINVAL;io_rsrc_data_alloc() */
	if (!arg)
		memset(iov, 0, sizeof(*iov));

	for (i = 0; i < nr_args; i++) {
		/* ... 有 arg:iov = iovec_from_user(uvec, 1, 1, &fast_iov, compat),
		 *     按 sizeof(iovec 或 compat_iovec) 推进 arg;读 tags[i] */
		node = io_sqe_buffer_register(ctx, iov);
		if (IS_ERR(node)) {
			ret = PTR_ERR(node);
			break;
		}
		if (tag && !node) {			/* 稀疏项不许带 tag */
			ret = -EINVAL;
			break;
		}
		if (tag)
			node->tag = tag;
		data.nodes[i] = node;
	}

	ctx->buf_table = data;
	if (ret) {
		io_clear_table_tags(&ctx->buf_table);
		io_sqe_buffers_unregister(ctx);
	}
	return ret;
```

与文件表的区别:先在**局部** `data` 上构造,最后一次性 `ctx->buf_table = data` 发布;失败时发布后再注销(这样 `io_sqe_buffers_unregister()`(`io_uring/rsrc.c:700(io_sqe_buffers_unregister)`)能统一回滚,它对空表返回 `-ENXIO`,否则 `io_rsrc_data_free()` 逐节点 `put` 并清空)。`arg == NULL` 得到全稀疏表(每项都是 `NULL` 节点),配合 `BUFFERS2 + SPARSE` 用于"先占位、后用 `BUFFERS_UPDATE` 逐个填"。

### 4.14 `io_uring/rsrc.c:1206(io_import_fixed)` —— O(1) 定位起始 bvec

```c
	ret = validate_fixed_range(buf_addr, len, imu);
	if (unlikely(ret))
		return ret;
	if (!(imu->dir & (1 << ddir)))
		return -EFAULT;
	/* len == 0 → 空 iter;KBUF → io_import_kbuf()(只能 iov_iter_advance()) */
	offset = buf_addr - imu->ubuf;
	folio_mask = (1UL << imu->folio_shift) - 1;
	bvec = imu->bvec;
	if (offset >= bvec->bv_len) {
		unsigned long seg_skip;

		/* skip first vec */
		offset -= bvec->bv_len;
		seg_skip = 1 + (offset >> imu->folio_shift);
		bvec += seg_skip;
		offset &= folio_mask;
	}
	nr_segs = (offset + len + bvec->bv_offset + folio_mask) >> imu->folio_shift;
	iov_iter_bvec(iter, ddir, bvec, nr_segs, len);
	iter->iov_offset = offset;
	return 0;
```

输入:请求的 `buf_addr`/`len` 与方向。`validate_fixed_range()`(`io_uring/rsrc.c:1181(validate_fixed_range)`)要求区间完全落在 `[imu->ubuf, ubuf+len)` 内、`len <= MAX_RW_COUNT`。利用"每段等长"的不变量:若请求起点已越过首段,则跳过 `1 + (offset >> folio_shift)` 个整 folio 段并在 folio 内取余;`nr_segs` 由 `(offset + len + 首段偏移)` 向上取整得到。`iter->iov_offset` 直接赋值,绕开 `iov_iter_advance()` 逐段推进的循环(源码注释解释:对大 fixed buffer 的后段,`iov_iter_advance()` "really slow")。内核 buffer 走 `io_import_kbuf()`(`io_uring/rsrc.c:1196(io_import_kbuf)`),它只能 `iov_iter_advance()` 因为驱动 bvec 段长不规则。返回 0 或 `-EFAULT`。

### 4.15 `io_uring/rsrc.c:1258(io_find_buf_node)`、`io_uring/rsrc.c:1281(io_import_reg_buf)`、`io_uring/rsrc.c:1755(io_prep_reg_iovec)` / `io_uring/rsrc.c:1687(io_import_reg_vec)` —— 请求侧入口:标量与向量

```c
inline struct io_rsrc_node *io_find_buf_node(struct io_kiocb *req,
					     unsigned issue_flags)
{
	struct io_ring_ctx *ctx = req->ctx;
	struct io_rsrc_node *node;

	if (req->flags & REQ_F_BUF_NODE)
		return req->buf_node;
	req->flags |= REQ_F_BUF_NODE;

	io_ring_submit_lock(ctx, issue_flags);
	node = io_rsrc_node_lookup(&ctx->buf_table, req->buf_index);
	if (node) {
		node->refs++;
		req->buf_node = node;
		io_ring_submit_unlock(ctx, issue_flags);
		return node;
	}
	req->flags &= ~REQ_F_BUF_NODE;
	io_ring_submit_unlock(ctx, issue_flags);
	return NULL;
}
```

`REQ_F_BUF_NODE` 既是"已持有引用"的标记也是幂等保证:一个请求(含重试、`-EAGAIN` 后再次 issue、multishot)无论调多少次都只 `refs++` 一次,释放时也只 `put` 一次。`io_import_reg_buf()`(`io_uring/rsrc.c:1281(io_import_reg_buf)`)只是 `io_find_buf_node()` + `io_import_fixed(ddir, iter, node->buf, buf_addr, len)`,找不到节点返回 `-EFAULT`(与访问了无效用户地址同义);它是 rw/net/uring_cmd 的公共入口:`io_init_rw_fixed()`、`__io_read()`/`io_write()` 的 `REQ_F_IMPORT_BUFFER` 分支(`io_uring/rw.c:907`、`io_uring/rw.c:1123`)、`io_sendmsg()`/`io_recvmsg()`、`io_uring_cmd_import_fixed()`(`io_uring/uring_cmd.c:289(io_uring_cmd_import_fixed)`)。

向量路径的 prep 端 `io_prep_reg_iovec()`:`uvec_segs > iv->nr` 时 `io_vec_realloc()`(`io_uring/rsrc.c:1527(io_vec_realloc)`,`GFP_KERNEL_ACCOUNT | __GFP_NOWARN`)并置 `REQ_F_NEED_CLEANUP`;然后 `iovec_off = iv->nr - uvec_segs`(注释 "pad iovec to the right",左边留空给 bvec 扩张),`iovec_from_user()` 把用户数组拷到 `iv->iovec` 右端,成功后置 `REQ_F_IMPORT_BUFFER` 并返回 0,拷贝失败返回 `PTR_ERR`。issue 端 `io_import_reg_vec()`(`io_uring/rsrc.c:1687(io_import_reg_vec)`):取节点、检查方向;`io_estimate_bvec_size()`(`io_uring/rsrc.c:1596(io_estimate_bvec_size)`)按每个 iovec 最多 `(len >> shift) + 2` 段估算上界(内核 buffer 走精确的 `io_kern_bvec_size()`);32 位上把 `bio_vec` 数换算成 `iovec` 数;若超过 `vec->nr` 则分配新的 `tmp_vec`,把 iovec 拷到新数组右端,替换 `*vec`;最后 `io_vec_fill_bvec()`(`io_uring/rsrc.c:1542(io_vec_fill_bvec)`)对每个 iovec 做 `validate_fixed_range()`,按 folio 切成 bvec 并 `iov_iter_bvec()`。返回 0 或 `-EFAULT`/`-EOVERFLOW`/`-EINVAL`(总长超 `MAX_RW_COUNT`)。

### 4.16 `io_uring/rsrc.c:1353(io_clone_buffers)` 与 `io_uring/rsrc.c:1077(io_buffer_register_request)` —— 共享 `imu` 的两种非常规来源

```c
		src_node = io_rsrc_node_lookup(&src_ctx->buf_table, i);
		if (!src_node) {
			dst_node = NULL;
		} else {
			dst_node = io_rsrc_node_alloc(ctx, IORING_RSRC_BUFFER);
			/* ... -ENOMEM 时 io_rsrc_data_free(ctx, &data) */

			refcount_inc(&src_node->buf->refs);
			dst_node->buf = src_node->buf;
			/* track compound references to clones */
			ret = io_buffer_acct_cloned_hpages(ctx, src_node->buf);
			/* ... 失败:refcount_dec、节点回缓存、释放 data */
		}
		data.nodes[off++] = dst_node;
		i++;
	}
```

`io_clone_buffers()` 的两个 ring 都已加锁(调用者负责,`lockdep_assert_held` ×2),它要求 `ctx->user`/`mm_account` 与源相同(`io_uring/rsrc.c:1367`)。另一种共享 `imu` 的来源是驱动:`io_buffer_register_request()`(`io_uring/rsrc.c:1077(io_buffer_register_request)`)供 `uring_cmd` 驱动(本树只有 ublk,`drivers/block/ublk_drv.c:1717` 等)把**内核 request 的 bvec** 注册到 `ctx->buf_table[index]`:持锁调 `io_kernel_buffer_init()`(`io_uring/rsrc.c:1032(io_kernel_buffer_init)`,要求表已存在且槽位为空,`-EINVAL`/`-EBUSY`;置 `IO_REGBUF_F_KBUF`、`ubuf = 0`、`release`/`priv` 为驱动回调与 `rq`),再 `rq_for_each_bvec()` 拷入 bvec。`io_buffer_register_bvec()`(`io_uring/rsrc.c:1116(io_buffer_register_bvec)`)则拷贝调用者给的 `bio_vec[]`(本树中 FUSE over io_uring 使用,`fs/fuse/dev_uring.c:830`)。`io_buffer_unregister()`(`io_uring/rsrc.c:1148(io_buffer_unregister)`)只允许注销 `IO_REGBUF_F_KBUF` 的槽位(`-EBUSY`),`io_put_rsrc_node()` 后清槽 —— 若仍有请求引用,`release()`(如 `ublk_io_release`)推迟到最后一个请求放手时调用,这是驱动侧的 tag 等价物。

### 4.17 `io_uring/register.c:800(__io_uring_register)` —— 分发与参数拷贝

```c
	if (WARN_ON_ONCE(percpu_ref_is_dying(&ctx->refs)))
		return -ENXIO;

	if (ctx->submitter_task && ctx->submitter_task != current)
		return -EEXIST;
	/* ... IO_RING_F_REG_RESTRICTED 时按 restrictions.register_op 过滤 */

	switch (opcode) {
	case IORING_REGISTER_BUFFERS:
		ret = -EFAULT;
		if (!arg)
			break;
		ret = io_sqe_buffers_register(ctx, arg, nr_args, NULL);
		break;
	case IORING_UNREGISTER_BUFFERS:
		ret = -EINVAL;
		if (arg || nr_args)
			break;
		ret = io_sqe_buffers_unregister(ctx);
		break;
	/* case IORING_REGISTER_FILES / UNREGISTER_FILES 同构 (:843 / :849) */
```

所有资源类 opcode 都在 `io_uring_register(2)`(`io_uring/register.c:1102`)持有 `uring_lock` 后进入此函数。`submitter_task` 检查使 `IORING_SETUP_SINGLE_ISSUER` ring 只能由创建者注册;注释明说"注册不再 quiesce 引用"(§6.2)。各 case 的参数约定:`BUFFERS`/`FILES`(`io_uring/register.c:831`/`io_uring/register.c:843`)`arg` 为数组指针、`nr_args` 为个数、不支持 tags;`UNREGISTER_*`(`io_uring/register.c:837`/`io_uring/register.c:849`)要求 `arg == NULL && nr_args == 0`;`FILES_UPDATE`(`io_uring/register.c:855`)`arg` 为 `struct io_uring_rsrc_update`,`nr_args` 为个数;`FILES2`/`BUFFERS2`(`io_uring/register.c:903`/`io_uring/register.c:910`)与 `FILES_UPDATE2`/`BUFFERS_UPDATE`(`io_uring/register.c:906`/`io_uring/register.c:913`)的 `nr_args` 是结构体大小;`FILE_ALLOC_RANGE`(`io_uring/register.c:959`)与 `CLONE_BUFFERS`(`io_uring/register.c:989`)要求 `nr_args == 1`。返回后 `trace_io_uring_register(ctx, opcode, nr_files, nr_bufs, ret)`(`io_uring/register.c:1127`)记录两张表的大小。

## 5. 配置与开关

| 选项 / 限制 | 影响 | 位置 |
| ---------- | ---- | ---- |
| `CONFIG_IO_URING` | `rsrc.o`、`filetable.o` 随 `io_uring.o` 无条件编译,没有单独开关 | `init/Kconfig:1965`、`io_uring/Makefile:9` |
| `CONFIG_COMPAT` | `io_is_compat()`(`io_uring/io_uring.h:267(io_is_compat)`)在关闭时恒 false;开启时 `iovec_from_user()` 以 `sizeof(struct compat_iovec)` 步进用户数组 | `arch/x86/Kconfig:3125`(x86) |
| `CONFIG_PROC_FS` | fdinfo 的 `UserFiles:`/`UserBufs:` 段(`io_uring/fdinfo.c:214`、`io_uring/fdinfo.c:226`)分别列出每个已安装文件的路径与每个 buffer 的 `ubuf/len`,`<none>` 表示空槽 | `fs/proc/Kconfig:2` |
| `CONFIG_KASAN` | `io_alloc_cache_vec_kasan()` 在 KASAN 下总是 `io_vec_free()`,不复用 iovec 数组 | `io_uring/rsrc.h:150` |
| `CONFIG_MEMCG` | `rsrc.c` 中没有 memcg 调用;`GFP_KERNEL_ACCOUNT` 只让 `nodes[]`、`imu`、节点等内核对象按 memcg 记费,被 pin 的用户页**不**在 rsrc.c 中额外 charge(推测:由 `pin_user_pages()` 的 FOLL_LONGTERM 语义与 mm 侧决定) | `init/Kconfig:1090` |
| `CONFIG_TRANSPARENT_HUGEPAGE` / `HUGETLB_PAGE` | 合并逻辑不依赖配置,只看 `PageCompound()`/`folio_shift()`;大页 folio 越大,`imu->bvec` 越短 | `mm/Kconfig:835` |
| `RLIMIT_MEMLOCK` | `ctx->user` 非空时,fixed buffer 的页数(大页按整页)受 `RLIMIT_MEMLOCK >> PAGE_SHIFT` 约束;`CAP_IPC_LOCK` 让 `ctx->user == NULL` 从而免于记账 | `io_uring/rsrc.c:84`、`io_uring/io_uring.c:3123` |
| `RLIMIT_NOFILE`、`IORING_MAX_FIXED_FILES`(1M)、`IORING_MAX_REG_BUFFERS`(16K) | 文件表个数同时受三者约束;buffer 个数上限硬编码 | `io_uring/rsrc.c:642-645`、`io_uring/rsrc.c:79-80` |
| `kernel.io_uring_disabled` | 只影响 `io_uring_setup()`,对注册无直接影响 | `Documentation/admin-guide/sysctl/kernel.rst:496` |

tracepoint(`include/trace/events/io_uring.h`;`io_uring/rsrc.c` 与 `io_uring/filetable.c` 中没有任何 `trace_*` 调用):

| tracepoint | 用途 | 触发点 |
| ---------- | ---- | ------ |
| `io_uring_register` | `opcode` 可筛出本文各注册号,附带注册后的 `nr_user_files`/`nr_user_bufs` 与返回值 | `io_uring/register.c:1127` |
| `io_uring_file_get` | 只在**普通 fd** 路径 `io_file_get_normal()` 触发,因此"有 fixed file 却仍频繁出现该 trace"说明某处没用 `IOSQE_FIXED_FILE` | `io_uring/io_uring.c:1694` |

## 6. 与其他模块的交互

### 6.1 上下游调用关系

| 方向 | 模块 | 交互 |
| ---- | ---- | ---- |
| 上游 | `io_uring_register(2)` | `__io_uring_register()` 分发各资源类 opcode(§4.17);`IORING_REGISTER_RING_FDS` 走 `io_uring/tctx.c:324(io_ringfd_register)`,归 15 篇 |
| 上游 | VFS 文件表、open/close/pipe opcode | `fget()`/`fput()`/`get_file()`、`FMODE_PATH`、`f_mode`/`f_flags`(见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md));`io_fixed_fd_install()`/`__io_fixed_fd_install()`/`io_fixed_fd_remove()`(见 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md)) |
| 上游 | GUP / mm | `io_pin_pages()` → `pin_user_pages_fast(FOLL_WRITE \| FOLL_LONGTERM)`,`unpin_user_folio()`;`mm->pinned_vm`、`user->locked_vm` 记账;复合页/folio 见 [../memory/48-mm-gup.md](../memory/48-mm-gup.md)、[../memory/12-mm-buddy.md](../memory/12-mm-buddy.md) |
| 下游 | rw / net / uring_cmd | `io_import_reg_buf()`、`io_import_reg_vec()`、`io_prep_reg_iovec()`、`io_uring_cmd_import_fixed*()`,见 [09-io-uring-rw.md](./09-io-uring-rw.md)、[11-io-uring-net.md](./11-io-uring-net.md)、[10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) |
| 下游 | splice / msg_ring / cancel / nop | 直接 `io_rsrc_node_lookup(&ctx->file_table.data, fd)` 取第二个文件或目标 ring,见 09/14 篇 |
| 下游 | 块层 | 请求的 `iov_iter` 是 `ITER_BVEC`,bio 直接引用 bvec 页,见 [../block/02-block-bio.md](../block/02-block-bio.md);`io_buffer_register_request()` 反向把 `struct request` 的 bvec 注册进来(ublk) |
| 下游 | 请求生命周期 / alloc_cache | `io_free_batch_list()` → `io_req_put_rsrc_nodes()`(`io_clean_op()` 不碰资源节点);`node_cache`/`imu_cache` 与 `rw_cache` 同机制,见 [03-io-uring-request.md](./03-io-uring-request.md)、[17-io-uring-misc.md](./17-io-uring-misc.md) |
| 平行 | provided buffers | 另一套"预注册缓冲区",由 `ctx->io_bl_xa` 管理、按 `buf_group` 选取,与 `buf_table` 无关,见 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) |
| 平行 | memmap region / zcrx | 同样用 `io_pin_pages()` 与 `__io_account_mem()`,但目的不同(环内存、零拷贝接收区),见 [01-io-uring-setup.md](./01-io-uring-setup.md)、[12-io-uring-zcrx.md](./12-io-uring-zcrx.md) |

### 6.2 与旧版本的差异

以下"本树现状"均已用 `rg` 核实;"旧版如何"来自常见 5.15/6.x 资料,未在本树核实,标为「推测」。

1. **没有 `io_rsrc_ref_quiesce()` / `struct io_rsrc_ref` / `io_switch_rsrc_node()`**:全树不存在这些符号,`struct io_rsrc_data` 只有 `nr` 与 `nodes`(`include/linux/io_uring_types.h:91`),没有 percpu_ref。`__io_uring_register()` 的注释 "We don't quiesce the refs for register anymore"(`io_uring/register.c:807-809`)明确说明了这一点。推测:6.x 及以前更新/注销要先等所有引用旧节点的请求退出(percpu_ref 杀死 + 等待),期间的请求被挡在 `io_rsrc_ref_quiesce()` 之外。现在的替换方式是**纯引用计数 + tag CQE**:更新只放下注册表那一份引用,旧节点由最后一个请求在 `io_free_batch_list()` 中释放;用户若需要知道"可以安全 close 旧 fd"的时刻,就看 tag 的 CQE。
2. **`struct io_rsrc_node` 很小**:`type`、`refs`、`tag` 与 union 四个字段(`io_uring/rsrc.h:17`),没有指回 `io_rsrc_data` 的指针与链表节点;缓冲区注册的输入从"(表,索引,iov)"改为"单个 iov",返回 `NULL` 表示删除(`io_uring/rsrc.c:881-886`)。
3. **`struct io_mapped_ubuf` 用 `release`/`priv` 回调 + `refs`**(`io_uring/rsrc.h:32`)替代了旧版固定的页释放分支,并新增 `IO_REGBUF_F_KBUF` 的"内核 buffer"类型供 ublk/FUSE 注册 request bvec(`io_buffer_register_request()`/`io_buffer_register_bvec()` 为本树 API,`include/linux/io_uring/cmd.h:94-102`)。
4. **`io_pin_pages()` 在 `io_uring/memmap.c:55`**,与 memmap region、zcrx 共用;`rsrc.c` 不自己实现页固定与部分失败回滚。
5. **记账多了 `mm->pinned_vm` 一份**:`io_account_mem()`(`io_uring/rsrc.c:114`)同时累加 `user->locked_vm` 与 `mm_account->pinned_vm`,`ctx->mm_account` 由 `mmgrab()` 持有(`io_uring/io_uring.c:3148`,注释 "just grabbed for accounting purposes")。推测:6.x 只更新 `user->locked_vm`。
6. **`IORING_REGISTER_CLONE_BUFFERS` 的锁协议**:先 `mutex_unlock(&ctx->uring_lock)` 再 `lock_two_rings()` 按地址顺序加锁(`io_uring/rsrc.c:1497-1498`、`io_uring/rsrc.c:1344`),并在源 ring 为 `SINGLE_ISSUER` 且非本任务时返回 `-EEXIST`(`io_uring/rsrc.c:1500-1503`)。推测:该 opcode 在 6.7 引入,本树的 `SRC_REGISTERED` 标志与之配套。
7. **`IORING_OP_FILES_UPDATE` 的 SQE 字段**:`off`/`addr`/`len`(`io_uring/rsrc.c:504(io_files_update_prep)`),不接受 `rw_flags`/`splice_fd_in`;liburing 的旧示例中这些字段曾被忽略(推测)。
8. **没有 rsrc 专用 tracepoint**:`io_uring/rsrc.c` 与 `io_uring/filetable.c` 没有任何 `trace_*`;只有 `io_uring_register`(`io_uring/register.c:1127`)与 `io_uring_file_get`(`io_uring/io_uring.c:1694`)能间接观察。

### 6.3 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | ---- | ---- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建 / mmap / 销毁(`io_pin_pages()`、memmap region) |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接(`REQ_F_FIXED_FILE`/`REQ_F_BUF_NODE` 位定义) |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed files / fixed buffers(本篇) |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写 / splice / fsync / advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close / 文件系统元数据操作 / uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll / epoll / timeout / eventfd / clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work(`IORING_REGISTER_RING_FDS`) |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- 本树 `Documentation/` 下**没有** io_uring 核心文档(无 `Documentation/io_uring/`、`Documentation/userspace-api/io_uring/`),`io_uring_register(2)` 各 opcode 的权威定义以 `include/uapi/linux/io_uring.h:653-727` 的枚举与 `include/uapi/linux/io_uring.h:775-848` 的结构体注释为准;man 页以 liburing 项目为准。
- `Documentation/admin-guide/sysctl/kernel.rst:496`:`io_uring_disabled`/`io_uring_group`,只影响 ring 创建。
- `Documentation/networking/iou-zcrx.rst`:zcrx 区域注册同样基于 `io_pin_pages()`/`io_account_mem()`(12 篇)。
- `Documentation/block/ublk.rst`、`Documentation/filesystems/fuse/fuse-io-uring.rst`:`io_buffer_register_request()`/`io_buffer_register_bvec()` 的两个使用者(10 篇)。
- 源码注释:`io_uring/rsrc.c:709-711`(`io_buffer_unaccount_hpages()` 的用途)、`io_uring/rsrc.c:1231-1239`(`io_import_fixed()` 为何不用 `iov_iter_advance()`)、`io_uring/register.c:807-809`(不再 quiesce)、`io_uring/io_uring.c:3141-3147`(`mm_account` 只为记账)。
- 相关文档:[../memory/48-mm-gup.md](../memory/48-mm-gup.md)(pin_user_pages 与 FOLL_LONGTERM)、[../memory/12-mm-buddy.md](../memory/12-mm-buddy.md)(复合页与 folio)、[../memory/14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)(`locked_vm`/`pinned_vm` 所在的 mm)、[../vfs/17-vfs-file.md](../vfs/17-vfs-file.md)(`fget()`/`fput()` 与 `struct file`)、[../block/02-block-bio.md](../block/02-block-bio.md)(`bio_vec` 与 `iov_iter`)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)(传统 AIO 的 buffer 校验对比)。
