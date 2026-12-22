# 08 provided buffers:从 PROVIDE_BUFFERS 到 pbuf ring

> **对应源码**:`io_uring/kbuf.c`、`io_uring/kbuf.h`、`io_uring/rw.c`、`io_uring/net.c`、`io_uring/uring_cmd.c`、`io_uring/register.c`、`include/linux/io_uring_types.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

普通的 io_uring 请求在 SQE 里直接写明缓冲区(`addr` + `len`),这对"完成时刻才知道该用哪块内存"的接收类操作并不方便:应用要么预先提交一批 RECV 把内存占住,要么每次完成后再补一次提交。**provided buffers(应用提供的缓冲区)** 解决这个问题:应用把若干缓冲区放进某个 buffer group(缓冲区组,用 16 位 `bgid` 标识),请求只带 `IOSQE_BUFFER_SELECT` 标志和 `bgid`,不指定地址;内核在**执行时**才从该组挑一个缓冲区,并把选中的 buffer ID(bid,缓冲区编号)放进 CQE 的 `flags >> 16`。它是所有 multishot(一次提交、多次完成)接收类操作 —— `IORING_OP_READ_MULTISHOT`、`IORING_OP_RECV` + `IORING_RECV_MULTISHOT`、`IORING_OP_URING_CMD` + `IORING_URING_CMD_MULTISHOT` —— 的**必要前提**(prep 阶段不带 `IOSQE_BUFFER_SELECT` 直接 `-EINVAL`),因为这些请求每次完成都要一块新内存。

本树有两套实现,共用同一张查找表 `ctx->io_bl_xa`(bgid → `struct io_buffer_list`),由 `bl->flags & IOBL_BUF_RING` 区分:**legacy provided buffers(传统链表式)** 通过 opcode `IORING_OP_PROVIDE_BUFFERS`/`IORING_OP_REMOVE_BUFFERS` 维护,内核为每个缓冲区 `kmalloc` 一个 `struct io_buffer` 挂到链表上,选中后归请求私有、CQE 投递时释放,应用若要复用必须重新 provide;**pbuf ring(环形 provided buffer ring)** 通过 `io_uring_register(IORING_REGISTER_PBUF_RING)` 注册,缓冲区描述符 `struct io_uring_buf` 放在应用与内核共享的环形数组里,内核只推进自己的 `head` 游标,支持一次选取多个缓冲区(bundle)与增量消费(`IOU_PBUF_RING_INC`)。两者的选择、消费、归还统一收敛到 `io_uring/kbuf.c:231(io_buffer_select)`、`io_uring/kbuf.c:347(io_buffers_select)`、`io_uring/kbuf.c:424(__io_put_kbufs)` 三个入口。

入口:控制面是 `io_uring/register.c:800(__io_uring_register)` 中的 `IORING_REGISTER_PBUF_RING`/`IORING_UNREGISTER_PBUF_RING`/`IORING_REGISTER_PBUF_STATUS` 三个 case(`io_uring/register.c:941`、`io_uring/register.c:947`、`io_uring/register.c:965`)以及 opdef 表里 PROVIDE/REMOVE_BUFFERS 的 `.prep`/`.issue`(`io_uring/opdef.c:333`、`io_uring/opdef.c:339`);数据面是 `io_uring/rw.c`、`io_uring/net.c`、`io_uring/uring_cmd.c` 对 `io_buffer_select()` 一族函数的调用。全部实现都在 `io_uring/kbuf.c`(782 行)与 `io_uring/kbuf.h` 中。

本篇结构:§2 数据结构(`io_buffer_list`、两套 uAPI、`io_br_sel`、`REQ_F_*` 与 CQE 标志)→ §3 流程(全景、legacy 增删、ring 注册与共享内存布局、三个选择入口、消费/归还/增量消费、一次 RECV 的时序)→ §4 逐函数走读 → §5 Kconfig → §6 上下游、与旧版本差异、系列索引 → §7 参考资料。fixed buffers(注册缓冲区,`IORING_OP_READ_FIXED`)归 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md);`io_mapped_region` 的通用实现归 [01-io-uring-setup.md](./01-io-uring-setup.md);CQE 投递归 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md);各 op 自身的细节归 09/10/11 篇。

## 2. 关键数据结构

### 2.1 `struct io_buffer_list`:一个 buffer group 的内核表示

`io_uring/kbuf.c` 用一个 xarray 把 16 位的 bgid 映射到 `struct io_buffer_list`(下称 bl)。两套机制共用这一个结构体,靠 `bl->flags & IOBL_BUF_RING` 决定 union 里是链表还是 ring:

| 字段 | 含义 | 依据 |
| --- | --- | --- |
| `union { buf_list; buf_ring; }` | legacy:`struct list_head`,挂着 `struct io_buffer`;ring:`struct io_uring_buf_ring *`,指向共享环形数组的**内核侧**虚拟地址 | `io_uring/kbuf.h:20` |
| `nbufs` | 仅 legacy:链表中缓冲区个数 | `io_uring/kbuf.h:25` |
| `bgid` | 所属 group;`io_buffer_add_list()` 在发布前写入 | `io_uring/kbuf.h:27`、`io_uring/kbuf.c:95` |
| `head` / `mask` | 仅 ring:内核消费游标(u16)与 `ring_entries - 1`;**`tail` 不在这里**而在共享内存中,每次选择时用 `smp_load_acquire()` 读 | `io_uring/kbuf.h:30`、`io_uring/kbuf.c:203` |
| `flags` | `IOBL_BUF_RING`(1)、`IOBL_INC`(2) | `io_uring/kbuf.h:33`、`io_uring/kbuf.h:8` |
| `min_left_sub_one` | 仅 `IOBL_INC`:缓冲区剩余量 ≤ 该值 + 1 时视为用完,`head` 前进到下一个 | `io_uring/kbuf.h:40` |
| `region` | 仅 ring:`struct io_mapped_region { pages, ptr, nr_pages, flags }`,持有 ring 所在页与内核侧指针 | `io_uring/kbuf.h:42`、`include/linux/io_uring_types.h:112` |

`ctx->io_bl_xa` 的注释(`include/linux/io_uring_types.h:405`)写明:修改受 `uring_lock` 与 `mmap_lock` 保护,bl 的 region 一旦发布就应保持稳定。因此所有 `xa_store`/`xa_erase` 都在 `uring_lock` 之下再套一层 `mmap_lock`(`io_buffer_add_list()`、`io_destroy_bl()`、`io_destroy_buffers()`、`io_unregister_pbuf_ring()`),而 mmap 路径只需 `mmap_lock` 即可 `xa_load`(`io_pbuf_get_region()`)—— 两边用同一把锁对齐"bl 变得可见"与"region 可被 mmap"这两个时刻。

### 2.2 legacy 侧:`struct io_provide_buf` 与 `struct io_buffer`

| 结构 / 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `struct io_provide_buf` | PROVIDE/REMOVE_BUFFERS 的 SQE 私有数据,经 `io_kiocb_to_cmd()` 覆盖在 `req->cmd.data` 上;首成员 `file` 是 `io_cmd_data` union 的要求。`addr`/`len`/`nbufs` 描述一段连续内存被均分为 `nbufs` 块,`bgid` 为目标组,`bid` 为起始编号 | `io_uring/kbuf.c:27` |
| `struct io_buffer` | 一个缓冲区的内核描述:`list`、`addr`、`len`、`bid`、`bgid`;`kmalloc_obj(GFP_KERNEL_ACCOUNT)` 分配;选中后由 `req->kbuf` 独占,不再挂在链表上 | `io_uring/kbuf.h:45` |
| `MAX_BIDS_PER_BGID` | 65536:每组 bid 上限,因为 CQE 只用 16 位携带 bid | `io_uring/kbuf.c:22` |
| `req->kbuf` / `REQ_F_BUFFER_SELECTED` | 与 `buf_node`(fixed buffers 的 rsrc 节点)共用一个 union;注释明确"valid IFF REQ_F_BUFFER_SELECTED is set" | `include/linux/io_uring_types.h:796`、`include/linux/io_uring_types.h:664` |
| `req->buf_index` | `u16`;提交时存 SQE 的 `buf_group`,选中后被覆盖为 bid,最终进 CQE | `include/linux/io_uring_types.h:784` |

### 2.3 ring 侧:uAPI 结构与 `tail` 的重叠约定

| 结构 / 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `struct io_uring_buf` | 环上一个槽,16 字节:`addr`(u64)、`len`(u32)、`bid`(u16)、`resv`(u16) | `include/uapi/linux/io_uring.h:857` |
| `struct io_uring_buf_ring` | 环形数组本体;union 把 `{resv1, resv2, resv3, tail}` 与 `bufs[]` 柔性数组叠在同一地址,**`tail` 复用 `bufs[0].resv`** | `include/uapi/linux/io_uring.h:864` |
| `enum io_uring_register_pbuf_ring_flags` | `IOU_PBUF_RING_MMAP`(1):内核分配 ring,应用随后用 `IORING_OFF_PBUF_RING | (bgid << IORING_OFF_PBUF_SHIFT)` mmap;`IOU_PBUF_RING_INC`(2):允许增量消费 | `include/uapi/linux/io_uring.h:897` |
| `struct io_uring_buf_reg` | 注册参数:`ring_addr`、`ring_entries`(2 的幂且 < 65536)、`bgid`、`flags`、`min_left`、`resv[5]` | `include/uapi/linux/io_uring.h:903` |
| `struct io_uring_buf_status` | `IORING_REGISTER_PBUF_STATUS` 参数:`buf_group` 输入、`head` 输出 | `include/uapi/linux/io_uring.h:913` |
| `IORING_OFF_PBUF_RING` / `IORING_OFF_PBUF_SHIFT` / `IORING_OFF_MMAP_MASK` | mmap 偏移 = `0x80000000 | (bgid << 16)`;`0xf8000000` 掩码把偏移分成"区域类型"与 bgid 两部分 | `include/uapi/linux/io_uring.h:554`、`include/uapi/linux/io_uring.h:555`、`include/uapi/linux/io_uring.h:556` |

```c
struct io_uring_buf_ring {
	union {
		/*
		 * To avoid spilling into more pages than we need to, the
		 * ring tail is overlaid with the io_uring_buf->resv field.
		 */
		struct {
			__u64 resv1;
			__u32 resv2;
			__u16 resv3;
			__u16 tail;
		};
		__DECLARE_FLEX_ARRAY(struct io_uring_buf, bufs);
	};
};
```

`io_uring_init()`(`io_uring/io_uring.c:3258(io_uring_init)`)用两条编译期断言把这一约定钉死:`offsetof(struct io_uring_buf_ring, bufs) == 0`(`io_uring/io_uring.c:3330`)保证 `io_ring_head_to_buf()` 宏(`io_uring/kbuf.c:25`,即 `&(br)->bufs[head & mask]`)的基址就是 `br` 本身;`offsetof(struct io_uring_buf, resv) == offsetof(struct io_uring_buf_ring, tail)`(`io_uring/io_uring.c:3331`)保证 16 字节的 `tail` 不额外占空间。于是一个 `ring_entries` 项的 ring 恰好占 `16 * ring_entries` 字节(`flex_array_size()`,`io_uring/kbuf.c:677`),所有槽位都可用,而不是"牺牲一个槽区分满/空"。`head`、`tail` 都是 u16 回绕计数,可用数 = `(u16)(tail - head)`;"满"意味着 `tail - head == ring_entries`,所以 `ring_entries >= 65536` 必须拒绝(`io_uring/kbuf.c:657`),否则满与空无法区分。

### 2.4 `struct io_br_sel` 与 `struct buf_sel_arg`:选择的结果与参数

| 结构 / 符号 | 含义 | 定义位置 |
| --- | --- | --- |
| `struct io_br_sel` | 选择函数的**返回值**:`buf_list`(bl 指针)+ union{ `addr`(用户态地址或 `NULL`)、`val`(有符号结果,供 `io_put_kbuf()` 取长度 } | `include/linux/io_uring_types.h:125` |
| `struct buf_sel_arg` | 多缓冲区选择的入参兼出参:`iovs`/`nr_iovs`(调用者提供的 iovec 数组)、`max_len`(长度上限,0 表示不限)、`buf_group`;返回时 `out_len` 为总长度、`partial_map` 表示最后一个缓冲区只用了前半段、`iovs` 可能已被换成更大的堆数组 | `io_uring/kbuf.h:60` |
| `KBUF_MODE_EXPAND` / `KBUF_MODE_FREE` | `arg->mode` 位:允许 `kmalloc_objs` 扩容 iovec 数组 / 扩容后释放原数组 | `io_uring/kbuf.h:53` |
| `PEEK_MAX_IMPORT` | 256:一次 peek 最多映射的缓冲区数(一页可容纳的 iovec 数) | `io_uring/kbuf.c:252` |

为什么选择结果不放进 `io_kiocb`?`io_br_sel` 定义处的注释(`include/linux/io_uring_types.h:119`)给出了答案:legacy 缓冲区被选中后就归请求所有,跨执行上下文保存引用没有问题;但 **ring 的 bl 在 `uring_lock` 放开后随时可能被 `IORING_UNREGISTER_PBUF_RING` 释放**,而 `io_kiocb` 会一直活到请求结束,所以 bl 指针只作为调用者的局部变量(`struct io_br_sel sel`)在"选择 → 执行 → put"这一段内传递,绝不存进 `req`。这正是 `io_put_kbuf(req, len, sel->buf_list)` 的第三个参数要从调用者传进来的原因;当 `buf_list == NULL` 时表示"无需 commit"(已经 commit 过、或是 legacy 路径)。

### 2.5 `REQ_F_*` 与 CQE 标志速查

| 标志 | 置位点 | 清除点 | 含义 |
| --- | --- | --- | --- |
| `REQ_F_BUFFER_SELECT` | `io_init_req`(`io_uring/io_uring.c:1863`)从 `IOSQE_BUFFER_SELECT` 拷入,与 `IOSQE_*` 共用低 8 位(`REQ_F_BUFFER_SELECT_BIT = IOSQE_BUFFER_SELECT_BIT`,`include/linux/io_uring_types.h:584`) | 请求结束 | 请求要求从 group 选缓冲区 |
| `REQ_F_BUFFER_SELECTED` | `io_provided_buffer_select()`(`io_uring/kbuf.c:149`) | `io_kbuf_drop_legacy()` / `io_kbuf_recycle_legacy()` | 已从 legacy 链表选中,`req->kbuf` 有效 |
| `REQ_F_BUFFER_RING` | `io_ring_buffer_select()`(`io_uring/kbuf.c:219`)、`io_ring_buffers_peek()`(`io_uring/kbuf.c:343`) | `__io_put_kbuf_ring()`、`io_kbuf_recycle_ring()` | 选中来自 ring 的缓冲区 |
| `REQ_F_BUFFERS_COMMIT` | 同上两处,以及 `io_buffers_select()`(`io_uring/kbuf.c:368`)、`io_buffers_peek()`(`io_uring/kbuf.c:400`) | `io_kbuf_commit()`、`io_kbuf_recycle_ring()` | `bl->head` 尚未推进,完成时必须 commit |
| `REQ_F_BL_EMPTY` | 选择后发现 `head + 1 == tail`(ring)或链表将空(legacy) | `io_mshot_prep_retry()`(`io_uring/net.c:202`)、请求结束 | 选走这个之后 group 就空了;bundle 据此决定不再继续 |
| `REQ_F_BL_NO_RECYCLE` | `io_buffers_select()`(`io_uring/kbuf.c:368`,SEND 路径) | `__io_put_kbufs()`(`io_uring/kbuf.c:432`) | 已在选择时 commit,失败/poll 重试时**不得**回收 |
| `REQ_F_BUF_MORE` | `io_kbuf_commit()` 返回 false 时(`io_uring/kbuf.c:225`、`io_uring/kbuf.c:370`) | `__io_put_kbuf_ring()`(`io_uring/kbuf.c:420`) | 增量缓冲区只被部分消费,CQE 要带 `IORING_CQE_F_BUF_MORE` |

CQE 侧(`include/uapi/linux/io_uring.h:538`–`include/uapi/linux/io_uring.h:546`):`IORING_CQE_F_BUFFER`(bit 0)置位表示高 16 位是 bid,应用用 `(cqe->flags >> IORING_CQE_BUFFER_SHIFT) & 0xffff` 解出;`IORING_CQE_F_BUF_MORE`(bit 4)表示该 bid 对应的缓冲区只被部分消费,后续 CQE 还会引用它,**应用此时不能把这块缓冲区重新放回 ring**。`io_do_buffer_select()`(`io_uring/kbuf.h:107`)是"还没选过"的判定:`REQ_F_BUFFER_SELECT` 置位且 `REQ_F_BUFFER_SELECTED`/`REQ_F_BUFFER_RING` 都未置位 —— 它让 io-wq 重试、poll 重试时能重新选择,而已经 commit 过的请求则在重试时沿用 `rw->addr`/`rw->len` 中保存的地址。

## 3. 核心流程

### 3.1 全景:从 `IOSQE_BUFFER_SELECT` 到带 bid 的 CQE

```text
io_uring_enter(SQE) → io_init_req()                               io_uring/io_uring.c:1805
  ├─ sqe->flags & IOSQE_BUFFER_SELECT                             io_uring/io_uring.c:1863
  │    ├─ def->buffer_select == 0 → -EOPNOTSUPP
  │    │   (只有 READV/READ/READ_MULTISHOT/RECV/RECVMSG/SEND/URING_CMD/URING_CMD128 置位:
  │    │    io_uring/opdef.c:65、:246、:457、:298、:155、:285、:418、:585)
  │    └─ req->buf_index = sqe->buf_group
  ├─ def->prep:把 bgid 搬进各 op 的私有数据
  │    rw.c   __io_prep_rw()          io->buf_group = req->buf_index   io_uring/rw.c:261
  │    net.c  io_recvmsg_prep()       sr->buf_group = req->buf_index   io_uring/net.c:828
  │           io_sendmsg_prep()       同上                              io_uring/net.c:417
  │           READ_MULTISHOT / RECV_MULTISHOT 不带 BUFFER_SELECT → -EINVAL
  │                                           io_uring/rw.c:442、io_uring/net.c:831
  └─ def->issue:执行时才选择(三选一)
       rw.c        __io_import_rw_buffer() → io_buffer_select()          io_uring/rw.c:109
       net.c       io_recv_buf_select()    → io_buffers_peek()(bundle)/ io_buffer_select()
       net.c       io_send_select_buffer() → io_buffers_select()         io_uring/net.c:618
       uring_cmd.c io_uring_cmd_buffer_select() → io_buffer_select()(驱动在自己的 issue 回调里调)
          ↓ I/O 完成
       io_put_kbuf()/io_put_kbufs() → __io_put_kbufs()
          → cflags = IORING_CQE_F_BUFFER | (req->buf_index << 16) [| IORING_CQE_F_BUF_MORE]
       io_req_set_res() / io_req_post_cqe() 把 cflags 写进 CQE             (02 篇)
```

### 3.2 legacy provided buffers:提供与移除

```text
         ctx->io_bl_xa(xarray,键 = bgid)
            │
            └─ bgid=N ──► struct io_buffer_list
                           ├ union { buf_list }  ──┐ list_head 哨兵
                           │                      ▼ next
                           │   io_buffer#0 ──next──► io_buffer#1 ──next──► io_buffer#3 ─┐
                           │   {bid=7,bgid=N}        {bid=8}         {addr,len,bid=9}  │ prev 回到哨兵
                           ├ nbufs = 3             ▲
                           └ bgid = N              链表头:list_first_entry() 从这里摘

PROVIDE_BUFFERS(addr=A,len=L,nbufs=3,bgid=N,bid=7)
  io_provide_buffers_prep() → io_provide_buf{nbufs=3,addr=A,len=L,bgid=N,bid=7}
  io_manage_buffers_legacy()(持 uring_lock)
    └─ __io_manage_buffers_legacy():bl 不存在则 kzalloc + io_buffer_add_list() 发布
         └─ io_add_buffers():循环 3 次,kmalloc io_buffer,addr 递增 L,bid 递增,list_add_tail()

选中(io_provided_buffer_select):list_first_entry() 摘下 #0 → req->kbuf = #0,
                                 req->flags |= REQ_F_BUFFER_SELECTED,req->buf_index = 7
归还(io_kbuf_recycle_legacy,-EAGAIN/失败时):list_add() 挂回**链表头**,#0 再次优先被选
消耗(io_kbuf_drop_legacy,CQE 投递时):kfree(#0) —— 应用想复用必须再次 PROVIDE_BUFFERS
```

PROVIDE/REMOVE_BUFFERS 两个 opcode 在 opdef 表里都是 `.audit_skip = 1, .iopoll = 1`,`.prep` 分别是 `io_provide_buffers_prep`/`io_remove_buffers_prep`,`.issue` 都是 `io_manage_buffers_legacy`(`io_uring/opdef.c:333`、`io_uring/opdef.c:339`)。它们在 issue 阶段同步完成并返回 `IOU_COMPLETE`,`cqe.res` 对 PROVIDE 是 0(部分成功也是 0,见 §4.2),对 REMOVE 是实际移除的个数;失败时 `req_set_fail()` 且 `cqe.res` 为负错误码。SQE 字段的用法:`fd` = `nbufs`、`addr` = 缓冲区起始地址、`len` = 每块长度、`off` = 起始 bid、`buf_group` = bgid;REMOVE 只用 `fd` 与 `buf_group`,其余字段必须为 0。

### 3.3 pbuf ring:注册、共享内存布局与查询

```text
            同一段物理页,两侧各自映射(内核侧 bl->region.ptr,用户侧 mmap 或应用自己的内存)
   ┌───────────────────────────────────────────────────────────────────────┐
   │ io_uring_buf_ring                                                     │
   │  +0   struct io_uring_buf bufs[0]: addr(8) | len(4) | bid(2) | resv(2) │ ◄─ resv 就是 tail(u16)
   │  +16  bufs[1]                                                           │
   │  ...                                                                   │
   │  +16*(n-1) bufs[ring_entries-1]                                         │
   └───────────────────────────────────────────────────────────────────────┘
        用户态                                                       内核态(io_uring/kbuf.c)
        ──────                                                       ──────────────────────
        应用写 bufs[tail & mask] = {addr,len,bid},                   smp_load_acquire(&br->tail)     :203
        然后 store-release tail+1(liburing 的约定)                   tail == head → 空,返回 addr=NULL
                                                                      buf = &bufs[head & mask]      :210
                                                                      bl->head(u16,内核私有游标)    kbuf.h:30
                                                                      bl->mask = ring_entries - 1
        应用看到 CQE 的 bid 后,把用完的缓冲区重新填到 bufs[tail & mask] 并推进 tail(非 INC 时)

内存来源(二选一):
  IOU_PBUF_RING_MMAP   io_create_region() → io_region_allocate_pages()(__GFP_ZERO,尝试复合页)
                       → io_region_init_ptr():单 folio 且非 highmem 用 page_address(),否则 vmap()
                       应用 mmap(offset = IORING_OFF_PBUF_RING | bgid << 16)
                       → io_uring_mmap() → io_mmap_get_region() → io_pbuf_get_region()[mmap_lock]
  应用自备内存         rd.user_addr = reg.ring_addr + IORING_MEM_REGION_TYPE_USER
                       → io_region_pin_pages() → io_pin_pages() → pin_user_pages_fast(FOLL_WRITE|FOLL_LONGTERM)
                       → 同样 io_region_init_ptr();对它 mmap 会被 io_region_validate_mmap() 拒绝
```

注册(`io_register_pbuf_ring()`,§4.4)在 `uring_lock` 下执行:校验 `struct io_uring_buf_reg`(resv 全零、flags 合法、`ring_entries` 为 2 的幂且 < 65536、非 INC 时 `min_left` 必须为 0)→ 查 `io_bl_xa`:若已有 ring 组或**非空**的 legacy 组返回 `-EEXIST`,若是空 legacy 组则 `io_destroy_bl()` 后用新 ring 替换("升级")→ 分配 bl、`io_create_region()` 建立 `bl->region` → 填 `mask`/`buf_ring`/`flags`/`min_left_sub_one` → `io_buffer_add_list()` 在 `mmap_lock` 下 `xa_store` 发布。注意本树的 `io_register_pbuf_ring()` **不调用** `io_region_publish()`(后者只在 `io_uring/register.c:796` 用于 `param_region`),它直接在 `bl->region` 上创建,再由 `io_buffer_add_list()` 把 bl 整体发布;`io_create_region()` 的第一个参数传 `NULL`,因此 pbuf ring 的内核分配**不做** `__io_account_mem()` 记账(`io_uring/memmap.c:242`)。

查询:`IORING_REGISTER_PBUF_STATUS` 把 `bl->head` 拷回用户态(§4.5),让应用知道内核已消费到哪,从而安全地回收/重填缓冲区;它只对 ring 组有效。注销:`io_unregister_pbuf_ring()` 要求 `reg.flags == 0`、组存在且是 ring,在 `mmap_lock` 下 `xa_erase` 后 `io_put_bl()` → `io_free_region(NULL, &bl->region)`。

### 3.4 三个选择入口

| 入口 | 调用者 | 缓冲区数 | legacy 分支 | ring 分支 | 何时 commit |
| --- | --- | --- | --- | --- | --- |
| `io_buffer_select()`(`io_uring/kbuf.c:231`) | rw `__io_import_rw_buffer()`;net `io_recv_buf_select()` 的非 bundle 路径;`io_uring_cmd_buffer_select()` | 1 | `io_provided_buffer_select()`:摘链表头 | `io_ring_buffer_select()`:读 `bufs[head]` | 由 `io_should_commit()` 决定:io-wq(`IO_URING_F_UNLOCKED`)或文件不可 poll 且非 uring_cmd 时立即 commit,否则延迟到 put |
| `io_buffers_select()`(`io_uring/kbuf.c:347`) | net `io_send_select_buffer()`(SEND/SENDMSG) | 1..n,填进 iovec 数组 | 单缓冲区 | `io_ring_buffers_peek()`:从 head 连续取多个 | **总是**立即 commit,并置 `REQ_F_BL_NO_RECYCLE`(发送数据正从这些缓冲区读出,别人也不能用) |
| `io_buffers_peek()`(`io_uring/kbuf.c:384`) | net `io_recv_buf_select()` 的 bundle 路径(RECV + `IORING_RECVSEND_BUNDLE`,且持锁) | 1..n | 单缓冲区 | `io_ring_buffers_peek()` | 延迟到 `io_put_kbufs(req, consumed, bl, nbufs)`,只置 `REQ_F_BUFFERS_COMMIT`;要求调用者已持 `uring_lock`(`lockdep_assert_held`) |

三者都通过 `io_buffer_get_list()`(要求 `uring_lock`)按 bgid 查 bl;组不存在时 `io_buffer_select()` 返回 `addr = NULL`(调用者转成 `-ENOBUFS`),另两个返回 `-ENOENT`。`io_ring_buffers_peek()` 本身**不推进 head**,它只把 `bufs[head..]` 映射成 iovec 并记下 `req->buf_index = bufs[head].bid`;真正的消费由随后的 `io_kbuf_commit(req, bl, out_len, nr)` 完成,所以 bundle 的 CQE 只报告起始 bid,应用按"从 bid 起 contiguous"的约定推算其余 bid(uAPI 注释 `include/uapi/linux/io_uring.h:426`)。

### 3.5 消费、归还与增量消费

| 场景 | 路径 | legacy | ring(非 INC) | ring(INC) |
| --- | --- | --- | --- | --- |
| 选择后立即 commit(io-wq / 不可 poll / SEND) | `io_kbuf_commit()` | 不适用 | `bl->head += nr`,整块消费 | `io_kbuf_inc_commit()`:按 `len` 推进,未完则 `REQ_F_BUF_MORE` |
| 正常完成 | `io_put_kbuf()`/`io_put_kbufs()` → `__io_put_kbufs()` → `__io_put_kbuf_ring()` | `io_kbuf_drop_legacy()`:`kfree`,`cflags` 带 bid | 若 `REQ_F_BUFFERS_COMMIT` 仍在则 `io_kbuf_commit(len)`,否则只清标志 | 同左;返回 false 时 `cflags |= IORING_CQE_F_BUF_MORE` |
| `-EAGAIN` 交给 poll、multishot 重试、出错 | `io_kbuf_recycle()` | `io_kbuf_recycle_legacy()`:`list_add()` 挂回链表头,`nbufs++` | `io_kbuf_recycle_ring()`:只清 `REQ_F_BUFFER_RING|REQ_F_BUFFERS_COMMIT`,head 没动过,缓冲区天然"还在" | 同左 |
| 失败(`len < 0`)时 commit | `io_kbuf_commit()` | — | 返回 true 但**不**推进 head:出错不消耗缓冲区 | 同左 |
| 已 commit 但要 poll 重试 | `REQ_F_BL_NO_RECYCLE` → `io_kbuf_recycle()` 返回 false | — | 缓冲区已被消耗,重试时不再选新的,沿用已保存的地址 | 同左 |
| ring 销毁时请求仍在飞 | — | `io_kbuf_recycle_legacy()` 查到 bl 已是 ring 或不存在 → `kfree` | bl 指针只在局部 `sel` 中,`__io_put_kbufs()` 在 `uring_lock` 下操作,注销必须先拿到同一把锁 | 同左 |

增量消费(`IOU_PBUF_RING_INC` → `IOBL_INC`)的核心是 `io_kbuf_inc_commit()`(`io_uring/kbuf.c:36`):从 `bl->head` 开始,对每个槽取 `this_len = min(len, buf->len)`,把 `buf->addr += this_len`、`buf->len -= this_len` **写回共享内存**(应用与内核因此看到同一个"当前读写位置");若剩余量 `> min_left_sub_one`(还够用)就停下并返回 false(→ `REQ_F_BUF_MORE`),否则 `buf->len = 0`、`head++`、继续消耗下一个。这样应用可以注册一大块缓冲区,每次 recv 只吃掉实际收到的字节数,直到剩余不足 `min_left` 才换下一块。

### 3.6 一次 RECV + IOSQE_BUFFER_SELECT 的时序

```mermaid
sequenceDiagram
    participant App as 应用
    participant SQ as 提交路径(io_init_req → io_issue_sqe)
    participant Net as net.c io_recv
    participant KB as kbuf.c
    participant Sock as 协议栈 sock_recvmsg
    participant CQ as CQE
    App->>SQ: SQE{RECV, IOSQE_BUFFER_SELECT, buf_group=N}
    SQ->>SQ: REQ_F_BUFFER_SELECT, req->buf_index = N, prep 把 N 存进 sr->buf_group
    SQ->>Net: io_recv(req, issue_flags) 持 uring_lock,除非 io-wq
    Net->>KB: io_recv_buf_select() → io_buffer_select(req, &len, N)
    alt bl 为 legacy 链表
        KB->>KB: io_provided_buffer_select():摘链表头,REQ_F_BUFFER_SELECTED,req->kbuf
    else bl 为 ring
        KB->>KB: io_ring_buffer_select():tail==head? 否则取 bufs[head],置 RING|COMMIT
        opt io_should_commit():io-wq 或文件不可 poll
            KB->>KB: io_kbuf_commit():head++(或增量推进),sel.buf_list = NULL
        end
    end
    KB-->>Net: sel{addr, buf_list},addr==NULL → -ENOBUFS
    Net->>Sock: sock_recvmsg() 写入 sel.addr
    alt -EAGAIN 且非阻塞
        Net->>KB: io_kbuf_recycle(req, sel.buf_list)
        KB-->>Net: ring:仅清标志,legacy:挂回链表头
        Net-->>SQ: IOU_RETRY(交给 poll)
    else 成功,consumed 字节
        Net->>KB: io_recv_finish() → io_put_kbuf(req, consumed, sel.buf_list)
        KB->>KB: __io_put_kbufs():ring → io_kbuf_commit(head += 1),legacy → kfree
        KB-->>Net: cflags = IORING_CQE_F_BUFFER | (bid << 16) [| BUF_MORE]
        Net->>CQ: io_req_post_cqe(req, ret, cflags [| IORING_CQE_F_MORE 若 multishot 仍 armed])
        CQ-->>App: cqe.res = 字节数,(cqe.flags >> 16) & 0xffff = bid
    end
```

## 4. 关键代码走读

### 4.1 `io_uring/kbuf.c:519(io_provide_buffers_prep)` —— 把 SQE 字段翻译成 `io_provide_buf` 并做范围校验

`IORING_OP_PROVIDE_BUFFERS` 的 `.prep`,在提交路径(`io_init_req`)执行;全部用 `READ_ONCE()` 读 SQE 字段。输入:`sqe->fd` 是个数、`sqe->addr`/`len` 是缓冲区、`off` 是起始 bid、`buf_group` 是 bgid;`rw_flags` 与 `splice_fd_in` 必须为 0。

```c
	if (sqe->rw_flags || sqe->splice_fd_in)
		return -EINVAL;
	tmp = READ_ONCE(sqe->fd);                    /* nbufs:0 或 > 65536 → -E2BIG */
	p->nbufs = tmp;
	p->addr = READ_ONCE(sqe->addr);
	p->len = READ_ONCE(sqe->len);                /* 0 → -EINVAL */
	/* ... check_mul_overflow(len, nbufs) / check_add_overflow(addr, size) → -EOVERFLOW;
	 *     access_ok(addr, size) → -EFAULT ... */
	p->bgid = READ_ONCE(sqe->buf_group);
	tmp = READ_ONCE(sqe->off);                    /* 起始 bid,> USHRT_MAX → -E2BIG */
	if (tmp + p->nbufs > MAX_BIDS_PER_BGID)
		return -EINVAL;
	p->bid = tmp;
	return 0;
```

要点:① `len * nbufs` 的乘法溢出与 `addr + size` 的加法溢出各报 `-EOVERFLOW`,`access_ok()` 只检查整段区间是否落在用户空间,不 pin 页;② 单块长度 `len` 不能为 0,但 `nbufs` 块是否真的可读写要到 issue 时 `io_add_buffers()` 逐个 `kmalloc` 时才可能失败;③ `off + nbufs <= 65536`,因为 bid 是 u16。返回 0 后,`struct io_provide_buf` 留在 `req->cmd.data` 里等 issue。`io_remove_buffers_prep()`(`io_uring/kbuf.c:500`)更简单:`rw_flags`/`addr`/`len`/`off`/`splice_fd_in` 全为 0,`fd`(1..65536)是待移除个数,`buf_group` 是 bgid。

### 4.2 `io_uring/kbuf.c:590(__io_manage_buffers_legacy)` —— 按需建组,再分派给 add/remove

`.issue` 函数 `io_manage_buffers_legacy()`(`io_uring/kbuf.c:618`)在 `io_ring_submit_lock()` 之后查 bl 并调用本函数;返回负值则 `req_set_fail()`,最后 `io_req_set_res(req, ret, 0)` 并返回 `IOU_COMPLETE`。

```c
	if (!bl) {
		if (req->opcode != IORING_OP_PROVIDE_BUFFERS)
			return -ENOENT;
		bl = kzalloc_obj(*bl, GFP_KERNEL_ACCOUNT);
		if (!bl)
			return -ENOMEM;
		INIT_LIST_HEAD(&bl->buf_list);
		ret = io_buffer_add_list(req->ctx, bl, p->bgid);
		/* ... 失败:kfree(bl) 并返回 ret ... */
	}
	/* can't use provide/remove buffers command on mapped buffers */
	if (bl->flags & IOBL_BUF_RING)
		return -EINVAL;
	if (req->opcode == IORING_OP_PROVIDE_BUFFERS)
		return io_add_buffers(req->ctx, p, bl);
	return io_remove_buffers_legacy(req->ctx, bl, p->nbufs);
```

分支语义:组不存在时只有 PROVIDE 能新建(REMOVE → `-ENOENT`);组是 ring 时两者都 `-EINVAL`(ring 组只能用 `IORING_UNREGISTER_PBUF_RING` 销毁)。`io_add_buffers()`(`io_uring/kbuf.c:555`)的核心循环:

```c
	for (i = 0; i < pbuf->nbufs; i++) {
		if (bl->nbufs == MAX_BIDS_PER_BGID) {
			ret = -EOVERFLOW;
			break;
		}
		buf = kmalloc_obj(*buf, GFP_KERNEL_ACCOUNT);
		if (!buf)
			break;
		list_add_tail(&buf->list, &bl->buf_list);   /* FIFO */
		bl->nbufs++;
		buf->addr = addr;
		buf->len = min_t(__u32, pbuf->len, MAX_RW_COUNT);
		buf->bid = bid;
		buf->bgid = pbuf->bgid;                   /* 归还时用它回查 bl */
		addr += pbuf->len;
		bid++;
		cond_resched();
	}
	return i ? 0 : ret;                           /* 部分成功也报 0 */
```

注意返回值 `i ? 0 : ret`:只要成功加入了至少一块就报 0(应用无法从 CQE 得知部分失败),一块都没加才返回 `-ENOMEM`/`-EOVERFLOW`。每块 `len` 被截到 `MAX_RW_COUNT`,`addr` 按原始 `pbuf->len` 递增;`list_add_tail` 保证 FIFO —— 先 provide 的先被选中。`io_remove_buffers_legacy()`(`io_uring/kbuf.c:444`)从链表头逐个 `list_del` + `kfree`,返回实际移除个数,`cond_resched()` 让大组不独占 CPU。

### 4.3 `io_uring/kbuf.c:136(io_provided_buffer_select)` —— 摘链表头、截断 len、标记请求

调用者 `io_buffer_select()`/`io_provided_buffers_select()` 已持 `uring_lock`。

```c
	if (!list_empty(&bl->buf_list)) {
		kbuf = list_first_entry(&bl->buf_list, struct io_buffer, list);
		list_del(&kbuf->list);
		bl->nbufs--;
		if (*len == 0 || *len > kbuf->len)
			*len = kbuf->len;
		if (list_empty(&bl->buf_list))
			req->flags |= REQ_F_BL_EMPTY;
		req->flags |= REQ_F_BUFFER_SELECTED;
		req->kbuf = kbuf;
		req->buf_index = kbuf->bid;
		return u64_to_user_ptr(kbuf->addr);
	}
	return NULL;
```

输入 `*len` 是请求给出的上限:0 表示不限,大于缓冲区长度时被截到 `kbuf->len`(请求想要的比缓冲区小则保留请求值,但整块缓冲区仍归请求所有)。链表空返回 `NULL`(`io_buffer_select()` 的 `sel.addr == NULL`,调用者转 `-ENOBUFS`)。归还路径 `io_kbuf_recycle_legacy()`(`io_uring/kbuf.c:109`):

```c
	io_ring_submit_lock(ctx, issue_flags);
	buf = req->kbuf;
	bl = io_buffer_get_list(ctx, buf->bgid);
	/* If the buffer list was upgraded to a ring-based one, or removed,
	 * while the request was in-flight in io-wq, drop it. */
	if (bl && !(bl->flags & IOBL_BUF_RING)) {
		list_add(&buf->list, &bl->buf_list);
		bl->nbufs++;
	} else {
		kfree(buf);
	}
	req->flags &= ~REQ_F_BUFFER_SELECTED;   /* 同时 req->kbuf = NULL */
	io_ring_submit_unlock(ctx, issue_flags);
	return true;
```

它用 `io_ring_submit_lock()`(`io_uring/io_uring.h:441`):若 `issue_flags` 带 `IO_URING_F_UNLOCKED`(io-wq 上下文)就真的 `mutex_lock(&ctx->uring_lock)`,否则只做 `lockdep_assert_held()`。注释点出了竞态:请求在 io-wq 里飞行期间,应用可能已经 `IORING_REGISTER_PBUF_RING` 把这个 bgid "升级"成 ring,或 REMOVE/注销了它,此时 `kfree` 而不是挂回去。`list_add()` 挂到**链表头**,所以被归还的缓冲区下次优先被选中(与 `list_add_tail` 的 FIFO 搭配,让 `-EAGAIN` 的请求重试时大概率拿到同一块)。返回值恒为 true,让 `io_read_mshot()` 据此把 `rw->len` 清零。

### 4.4 `io_uring/kbuf.c:636(io_register_pbuf_ring)` —— 校验参数、建立 region、发布 bl

`IORING_REGISTER_PBUF_RING` 的实现,`lockdep_assert_held(&ctx->uring_lock)`,由 `__io_uring_register()` 在 `mutex_lock(&ctx->uring_lock)` 之下调用。

```c
	/* ... copy_from_user 失败 → -EFAULT;resv 非零、flags 含未知位、
	 *     ring_entries 非 2 的幂 → -EINVAL ... */
	/* cannot disambiguate full vs empty due to head/tail size */
	if (reg.ring_entries >= 65536)
		return -EINVAL;
	/* minimum left byte count is a property of incremental buffers */
	if (!(reg.flags & IOU_PBUF_RING_INC) && reg.min_left)
		return -EINVAL;
	bl = io_buffer_get_list(ctx, reg.bgid);
	if (bl) {
		/* if mapped buffer ring OR classic exists, don't allow */
		if (bl->flags & IOBL_BUF_RING || !list_empty(&bl->buf_list))
			return -EEXIST;
		io_destroy_bl(ctx, bl);          /* 空的 legacy 组:销毁后用 ring 替换 */
	}
```

后半段建立内存并发布:

```c
	mmap_offset = (unsigned long)reg.bgid << IORING_OFF_PBUF_SHIFT;
	ring_size = flex_array_size(br, bufs, reg.ring_entries);
	memset(&rd, 0, sizeof(rd));
	rd.size = PAGE_ALIGN(ring_size);
	if (!(reg.flags & IOU_PBUF_RING_MMAP)) {
		rd.user_addr = reg.ring_addr;
		rd.flags |= IORING_MEM_REGION_TYPE_USER;
	}
	ret = io_create_region(NULL, &bl->region, &rd, mmap_offset);
	if (ret)
		goto fail;
	br = io_region_get_ptr(&bl->region);
	/* ... SHM_COLOUR(parisc)对齐检查 ... */
	bl->mask = reg.ring_entries - 1;
	bl->flags |= IOBL_BUF_RING;
	bl->buf_ring = br;
	if (reg.min_left)
		bl->min_left_sub_one = reg.min_left - 1;   /* 非 INC 时 min_left 必为 0 */
	if (reg.flags & IOU_PBUF_RING_INC)
		bl->flags |= IOBL_INC;
	ret = io_buffer_add_list(ctx, bl, reg.bgid);
```

`io_create_region()`(`io_uring/memmap.c:215`)把 `struct io_uring_region_desc` 变成 `io_mapped_region`:校验 `size` 页对齐、`mmap_offset`/`id` 为 0;`user` 为 `NULL` 所以跳过记账;按 `IORING_MEM_REGION_TYPE_USER` 选择 `io_region_pin_pages()`(`io_uring/memmap.c:156`,pin 用户页)或 `io_region_allocate_pages()`(`io_uring/memmap.c:174`,零页分配);最后 `io_region_init_ptr()`(`io_uring/memmap.c:136`)给出内核指针。`io_region_get_ptr()`(`io_uring/memmap.h:25`)只是读 `mr->ptr`。失败路径 `fail:` 释放 region 与 bl。SHM_COLOUR 检查只在没有 `IOU_PBUF_RING_MMAP` 且平台定义了 `SHM_COLOUR`(本树仅 parisc,`arch/parisc/include/asm/shmparam.h:21`)时编译。

### 4.5 `io_uring/kbuf.c:748(io_register_pbuf_status)` 与 `io_uring/kbuf.c:771(io_pbuf_get_region)` —— 查询 head 与 mmap 反查

```c
/* io_register_pbuf_status():uring_lock 已持有 */
	bl = io_buffer_get_list(ctx, buf_status.buf_group);
	if (!bl)
		return -ENOENT;
	if (!(bl->flags & IOBL_BUF_RING))
		return -EINVAL;
	buf_status.head = bl->head;
	/* ... copy_to_user 回写,失败 → -EFAULT;返回 0 ... */
/* io_pbuf_get_region():只拿 mmap_lock,不碰 uring_lock */
	lockdep_assert_held(&ctx->mmap_lock);
	bl = xa_load(&ctx->io_bl_xa, bgid);
	if (!bl || !(bl->flags & IOBL_BUF_RING))
		return NULL;
	return &bl->region;
```

`io_pbuf_get_region()` 由 `io_mmap_get_region()`(`io_uring/memmap.c:264`)在 `IORING_OFF_PBUF_RING` 分支调用:`id = (offset & ~IORING_OFF_MMAP_MASK) >> IORING_OFF_PBUF_SHIFT`(`io_uring/memmap.c:278`)。随后 `io_region_validate_mmap()`(`io_uring/memmap.c:289`)对 `IO_REGION_F_USER_PROVIDED` 的 region 返回 `-EINVAL` —— 这就是"应用自备内存的 ring 不能也不需要再 mmap"的实现点;MMU 下 `io_region_mmap()` 用 `vm_insert_pages()` 把同一组页插进 VMA,无 MMU 时走 `io_uring/memmap.c:419` 的 nommu 版本(要求 shared mapping,并对每页 `get_page`)。

### 4.6 `io_uring/kbuf.c:193(io_ring_buffer_select)` —— 从 ring 取一个缓冲区并决定是否立即 commit

输入:`*len` 为上限(0 表示不限),`issue_flags` 决定是否持锁;调用者 `io_buffer_select()` 已持 `uring_lock`。返回 `io_br_sel`:`addr == NULL` 表示空或地址非法;`buf_list` 非 NULL 表示"尚未 commit,put 时请传回"。

```c
	tail = smp_load_acquire(&br->tail);
	if (unlikely(tail == head))
		return sel;
	if ((__u16)(head + 1) == tail)
		req->flags |= REQ_F_BL_EMPTY;      /* 取走后即空 */
	buf = io_ring_head_to_buf(br, head, bl->mask);
	buf_len = READ_ONCE(buf->len);
	if (*len == 0 || *len > buf_len)
		*len = buf_len;
	sel.addr = u64_to_user_ptr(READ_ONCE(buf->addr));
	if (unlikely(!access_ok(sel.addr, *len))) {
		sel.addr = NULL;
		return sel;
	}
	req->flags |= REQ_F_BUFFER_RING | REQ_F_BUFFERS_COMMIT;
	req->buf_index = READ_ONCE(buf->bid);
	sel.buf_list = bl;
	if (io_should_commit(req, issue_flags)) {
		if (!io_kbuf_commit(req, sel.buf_list, *len, 1))
			req->flags |= REQ_F_BUF_MORE;
		sel.buf_list = NULL;
	}
	return sel;
```

关键点:① `smp_load_acquire()` 与应用写完 `bufs[tail]` 后的 store-release 配对,保证看到新 `tail` 时槽位内容已就绪;② `head` 读的是 `bl->head`(内核私有,持锁修改),所以整个选择对同一 ring 是串行的;③ `access_ok()` 失败时**不置任何标志**,缓冲区不会被消费,调用者按 `-ENOBUFS` 处理;④ `io_should_commit()`(`io_uring/kbuf.c:172`):`IO_URING_F_UNLOCKED`(io-wq,`io_uring/io_uring.c:1575(io_wq_submit_work)` 设置)时必须立即 commit,因为 `uring_lock` 即将放开,不消费的话其他请求可能选到同一块;持锁时若 `!io_file_can_poll(req) && !io_is_uring_cmd(req)` 也立即 commit(没有 poll 重试的机会,不必要地持有 commit 状态没有意义);只有持锁 + 可 poll(或 uring_cmd)时才把 commit 推迟到 put 或 recycle。立即 commit 时用的是**选择时的 `*len`**(缓冲区大小或请求上限),而不是实际传输量。

### 4.7 `io_uring/kbuf.c:36(io_kbuf_inc_commit)` 与 `io_uring/kbuf.c:63(io_kbuf_commit)` —— 消费的两种粒度

```c
/* io_kbuf_inc_commit():仅 IOBL_INC,按字节推进 */
	if (!len)
		return false;
	while (len) {
		buf = io_ring_head_to_buf(bl->buf_ring, bl->head, bl->mask);
		buf_len = READ_ONCE(buf->len);
		this_len = min_t(u32, len, buf_len);
		buf_len -= this_len;
		/* Stop looping for invalid buffer length of 0 */
		if (buf_len > bl->min_left_sub_one || !this_len) {
			WRITE_ONCE(buf->addr, READ_ONCE(buf->addr) + this_len);
			WRITE_ONCE(buf->len, buf_len);
			return false;                    /* 还没吃完:CQE 带 BUF_MORE */
		}
		WRITE_ONCE(buf->len, 0);
		bl->head++;
		len -= this_len;
	}
	return true;
```

```c
/* io_kbuf_commit():唯一的 commit 入口 */
	if (unlikely(!(req->flags & REQ_F_BUFFERS_COMMIT)))
		return true;
	req->flags &= ~REQ_F_BUFFERS_COMMIT;
	if (unlikely(len < 0))
		return true;
	if (bl->flags & IOBL_INC)
		return io_kbuf_inc_commit(bl, len);
	bl->head += nr;
	return true;
```

`io_kbuf_commit()` 的返回值语义是"缓冲区是否已全部处理完":没有待 commit 返回 true(无事可做);`len < 0`(出错)返回 true 但**不动 head** —— 出错的缓冲区不被消耗,下次仍可被选中;非 INC 直接 `head += nr`(`nr` 为用到的缓冲区数,bundle 时由 `io_bundle_nbufs()` 算出);INC 交给 `io_kbuf_inc_commit()`。后者对 `len == 0` 返回 false 且不碰任何槽(`io_ring_buffer_select()` 据此置 `REQ_F_BUF_MORE`,CQE 带 `IORING_CQE_F_BUF_MORE`,告诉应用这块缓冲区还在);循环内每次把当前槽的 `addr`/`len` 原地改写 —— 这是内核**写共享内存中 `bufs[]`** 的唯一地方,因此必须用 `WRITE_ONCE`/`READ_ONCE`。`!this_len` 分支处理 `buf->len == 0` 的非法槽:原地改写(等于没变)并返回 false,避免死循环。

### 4.8 `io_uring/kbuf.c:254(io_ring_buffers_peek)` —— 不消费地把多个缓冲区映射成 iovec

输入 `arg`:`iovs`/`nr_iovs` 是调用者数组,`max_len` 为 0 表示"能装多少装多少",`mode` 带扩展/释放位。返回 iovec 个数或负错误;只置标志,不推进 head。

```c
	tail = smp_load_acquire(&br->tail);
	head = bl->head;
	nr_avail = min_t(__u16, tail - head, UIO_MAXIOV);
	if (unlikely(!nr_avail))
		return -ENOBUFS;
	/* MAX_RW_COUNT is the universal Linux per-call IO maximum */
	arg->max_len = min_t(size_t, arg->max_len, MAX_RW_COUNT);
	buf = io_ring_head_to_buf(br, head, bl->mask);
	if (arg->max_len) {
		u32 len = READ_ONCE(buf->len);
		size_t needed;
		if (unlikely(!len))
			return -ENOBUFS;
		needed = (arg->max_len + len - 1) / len;
		needed = min_not_zero(needed, (size_t) PEEK_MAX_IMPORT);
		if (nr_avail > needed)
			nr_avail = needed;
	}
	/* ... KBUF_MODE_EXPAND 且 nr_avail > nr_iovs 且 max_len:kmalloc_objs 分配新数组 ... */
```

`needed = ceil(max_len / 首块长度)` 是按首块大小估算"装满 max_len 需要几块",再封顶 `PEEK_MAX_IMPORT`;`min_not_zero` 让 `needed == 0` 时取 256。只有确实有数据可装(`max_len != 0`)时才扩容,避免"试探性 peek"白白分配。主循环:

```c
	req->buf_index = READ_ONCE(buf->bid);
	do {
		u32 len = READ_ONCE(buf->len);
		/* truncate end piece, if needed, for non partial buffers */
		if (len > arg->max_len) {
			len = arg->max_len;
			if (!(bl->flags & IOBL_INC)) {
				arg->partial_map = 1;
				if (iov != arg->iovs)
					break;
			}
		}
		iov->iov_base = u64_to_user_ptr(READ_ONCE(buf->addr));
		iov->iov_len = len;
		/* ... access_ok() 失败:释放展开的数组,返回 -EFAULT ... */
		iov++;
		arg->out_len += len;
		arg->max_len -= len;
		/* ... max_len 用尽则 head++ 并跳出循环 ... */
		buf = io_ring_head_to_buf(br, ++head, bl->mask);
	} while (--nr_iovs);
	/* ... 若展开过数组且带 KBUF_MODE_FREE,释放原数组 ... */
	if (head == tail)
		req->flags |= REQ_F_BL_EMPTY;
	req->flags |= REQ_F_BUFFER_RING;
	return iov - arg->iovs;
```

`partial_map` 的处理值得注意:非 INC ring 下,若最后一块只用了前半段(`len > max_len`),这一块也会被**整块**消费(commit 按块数推进 head),所以要记 `partial_map = 1` 让 `io_recv_buf_select()` 置 `IORING_RECV_PARTIAL_MAP`,接收路径据此避免重复使用其尾部;若已经扩容了数组(`iov != arg->iovs`),则干脆不装这半块(`break`),因为扩容的目的是多装而不是截断。`head` 是局部变量,循环结束后与 `tail` 比较决定 `REQ_F_BL_EMPTY`。调用者拿到返回值后:SEND 路径(`io_buffers_select()`)立刻 `io_kbuf_commit(..., out_len, ret)`;RECV bundle 路径(`io_buffers_peek()`)等收到数据后按实际 `consumed` 与 `io_bundle_nbufs()` 算出的块数 commit。

### 4.9 `io_uring/kbuf.c:347(io_buffers_select)` —— SEND 侧的选择:多取、立即 commit、禁止回收

```c
	io_ring_submit_lock(ctx, issue_flags);
	sel->buf_list = io_buffer_get_list(ctx, arg->buf_group);
	if (unlikely(!sel->buf_list))
		goto out_unlock;
	if (sel->buf_list->flags & IOBL_BUF_RING) {
		ret = io_ring_buffers_peek(req, arg, sel->buf_list);
		/*
		 * Don't recycle these buffers if we need to go through poll.
		 * ... (已经 commit,无法放回队列)
		 */
		if (ret > 0) {
			req->flags |= REQ_F_BUFFERS_COMMIT | REQ_F_BL_NO_RECYCLE;
			if (!io_kbuf_commit(req, sel->buf_list, arg->out_len, ret))
				req->flags |= REQ_F_BUF_MORE;
		}
	}
	/* ... else:legacy 单缓冲区,arg->out_len = arg->max_len 后 io_provided_buffers_select() ... */
out_unlock:
	if (issue_flags & IO_URING_F_UNLOCKED) {
		sel->buf_list = NULL;
		mutex_unlock(&ctx->uring_lock);
	}
	return ret;
```

与 `io_buffer_select()` 的区别:① 它先置 `REQ_F_BUFFERS_COMMIT` 再立刻 commit(commit 会清掉该位),commit 用的长度是映射总量 `out_len`、块数是 `ret` —— 对非 INC ring 等价于 `head += ret`;② 置 `REQ_F_BL_NO_RECYCLE`,于是 `io_kbuf_recycle()` 直接返回 false,`io_send()` 在 `-EAGAIN` 时不会把缓冲区放回去(注释解释:数据本来就要从这些缓冲区读出,应用侧用普通缓冲区发送时也是这样;而且已经 commit,回不去);③ 自己处理解锁:unlocked 时 `sel->buf_list = NULL` 再 `mutex_unlock`。`io_buffers_peek()`(`io_uring/kbuf.c:384`)是对应的"只看不 commit"版本:`lockdep_assert_held(&ctx->uring_lock)` 要求调用者持锁,ring 分支调 `io_ring_buffers_peek()` 后只置 `REQ_F_BUFFERS_COMMIT` 并把 `bl` 交给 `sel->buf_list`;legacy 分支单缓冲区且 `sel->buf_list = NULL`。

### 4.10 `io_uring/kbuf.c:424(__io_put_kbufs)` 与 `io_uring/kbuf.h:114(io_kbuf_recycle)` —— 完成时的两个出口

`io_put_kbuf()`/`io_put_kbufs()`(`io_uring/kbuf.h:126`、`io_uring/kbuf.h:134`)只是包装:没有 `REQ_F_BUFFER_RING | REQ_F_BUFFER_SELECTED` 就返回 0(没用缓冲区),否则调 `__io_put_kbufs()`。`__io_put_kbufs()` 先算 `IORING_CQE_F_BUFFER | (bid << 16)` —— 无论成功失败,只要选过缓冲区,CQE 就带 bid;legacy 走 `io_kbuf_drop_legacy()`(`kfree(req->kbuf)`,缓冲区生命终结);ring 走 `__io_put_kbuf_ring()`(`io_uring/kbuf.c:410`):`bl` 非 NULL 时先 `io_kbuf_commit(req, bl, len, nr)`,若结果为 true 且 `REQ_F_BUF_MORE` 仍置位则改判为 false,最后统一清 `REQ_F_BUFFER_RING | REQ_F_BUF_MORE` 并返回 —— 调用者据此给 `cflags` 加 `IORING_CQE_F_BUF_MORE`。`bl == NULL`(已 commit)时跳过 commit,只做翻译。回收出口:

```c
/* __io_put_kbufs():生成 CQE flags */
	ret = IORING_CQE_F_BUFFER | (req->buf_index << IORING_CQE_BUFFER_SHIFT);
	/* only covers the buffer(s) being put, not a later selection */
	req->flags &= ~REQ_F_BL_NO_RECYCLE;
	if (unlikely(!(req->flags & REQ_F_BUFFER_RING))) {
		io_kbuf_drop_legacy(req);
		return ret;
	}
	if (!__io_put_kbuf_ring(req, bl, len, nbufs))
		ret |= IORING_CQE_F_BUF_MORE;
	return ret;
```

```c
/* io_kbuf_recycle():-EAGAIN / 出错 / multishot 重试时调用 */
	if (req->flags & REQ_F_BL_NO_RECYCLE)
		return false;
	if (req->flags & REQ_F_BUFFER_RING)
		return io_kbuf_recycle_ring(req, bl);
	if (req->flags & REQ_F_BUFFER_SELECTED)
		return io_kbuf_recycle_legacy(req, issue_flags);
	return false;
```

`io_kbuf_recycle_ring()`(`io_uring/kbuf.h:97`)仅当 `bl` 非 NULL 时清 `REQ_F_BUFFER_RING|REQ_F_BUFFERS_COMMIT` 并返回 true —— 持锁路径下 head 从未移动,缓冲区仍在 ring 原位,不需要任何"放回"动作;`bl == NULL`(已 commit)返回 false,调用者据此知道缓冲区已被消耗、重试时要沿用旧地址(`io_read_mshot()` 只在返回 true 时把 `rw->len` 清零)。

### 4.11 `io_uring/kbuf.c:475(io_destroy_buffers)` 与 `io_uring/kbuf.c:723(io_unregister_pbuf_ring)` —— 销毁

```c
/* io_destroy_buffers():io_ring_ctx_free() 在 uring_lock 下调用 */
	while (1) {
		unsigned long index = 0;
		scoped_guard(mutex, &ctx->mmap_lock) {
			bl = xa_find(&ctx->io_bl_xa, &index, ULONG_MAX, XA_PRESENT);
			if (bl)
				xa_erase(&ctx->io_bl_xa, bl->bgid);
		}
		if (!bl)
			break;
		io_put_bl(ctx, bl);
	}
/* io_unregister_pbuf_ring() 的主体(同一模式:先摘除,后释放)*/
	if (!mem_is_zero(reg.resv, sizeof(reg.resv)) || reg.flags)
		return -EINVAL;
	bl = io_buffer_get_list(ctx, reg.bgid);
	if (!bl)
		return -ENOENT;
	if (!(bl->flags & IOBL_BUF_RING))
		return -EINVAL;
	scoped_guard(mutex, &ctx->mmap_lock)
		xa_erase(&ctx->io_bl_xa, bl->bgid);
	io_put_bl(ctx, bl);
	return 0;
```

两者都遵循"先在 `mmap_lock` 下从 xarray 摘除,再在锁外释放"的顺序,这样 `io_pbuf_get_region()` 要么看不到 bl,要么看到完整可用的 region。`io_put_bl()`(`io_uring/kbuf.c:465`)按类型分派:ring → `io_free_region(NULL, &bl->region)`(unpin 或 release 页、`vunmap`),legacy → `io_remove_buffers_legacy(ctx, bl, -1U)` 逐个 `kfree`;最后 `kfree(bl)`。`io_destroy_bl()`(`io_uring/kbuf.c:493`)是单项版本,带 `WARN_ON_ONCE(xa_erase(...) != bl)`。注销不检查是否仍有请求持有该组的缓冲区:legacy 请求由 `io_kbuf_recycle_legacy()` 兜底(查不到就 `kfree`),ring 请求只在局部 `sel` 中持有 bl 且 put 时在 `uring_lock` 下进行 —— 这正是 §2.4 那条注释的意义。

### 4.12 `io_uring/rw.c:96(__io_import_rw_buffer)` 与 `io_uring/rw.c:1026(io_read_mshot)` —— READ/READ_MULTISHOT 的用法

```c
	size_t sqe_len = rw->len;
	sel->addr = u64_to_user_ptr(rw->addr);
	if (def->vectored && !(req->flags & REQ_F_BUFFER_SELECT))
		return io_import_vec(ddir, req, io, sel->addr, sqe_len);
	if (io_do_buffer_select(req)) {
		*sel = io_buffer_select(req, &sqe_len, io->buf_group, issue_flags);
		if (!sel->addr)
			return -ENOBUFS;
		rw->addr = (unsigned long) sel->addr;
		rw->len = sqe_len;
	}
	return import_ubuf(ddir, sel->addr, sqe_len, &io->iter);
```

READV 带 `IOSQE_BUFFER_SELECT` 时不走 `io_import_vec()`,而是把 SQE 里那**一个** iovec 的 `iov_len` 当上限(`io_iov_buffer_select_prep()`,`io_uring/rw.c:52`,要求 `rw->len == 1` 即只有一段,并忽略其 `iov_base`),然后调 `io_buffer_select()`;选中后把地址与长度写回 `rw->addr`/`rw->len`,这样 io-wq 重试时 `io_do_buffer_select()` 返回 false(`REQ_F_BUFFER_RING` 仍在)就沿用同一块。`io_rw_do_import()`(`io_uring/rw.c:299`)在 prep 阶段看到 `io_do_buffer_select()` 为真就直接返回,把选择推迟到 issue;`__io_read()`(`io_uring/rw.c:897`)在 `io_do_buffer_select()` 时才调用它。完成侧:`io_read()`(`io_uring/rw.c:1011`)同步完成走 `kiocb_done()`(`io_uring/rw.c:633`)→ `io_put_kbuf(req, ret, sel->buf_list)`;异步完成走 `io_req_rw_complete()`(`io_uring/rw.c:567`)→ `io_put_kbuf(req, res, NULL)`(bl 为 NULL,因为能异步完成的前提是已经 commit);`io_read()` 在 `__io_read()` 失败且 `REQ_F_BUFFERS_COMMIT` 仍在时 `io_kbuf_recycle()`。multishot 版本:

```c
	if (!io_file_can_poll(req))
		return -EBADFD;
	/* make it sync, multishot doesn't support async execution */
	rw->kiocb.ki_complete = NULL;
	ret = __io_read(req, &sel, issue_flags);
	if (ret == -EAGAIN) {
		if (io_kbuf_recycle(req, sel.buf_list, issue_flags))
			rw->len = 0;
		return IOU_RETRY;
	} else if (ret <= 0) {
		io_kbuf_recycle(req, sel.buf_list, issue_flags);
		/* ... ret < 0:req_set_fail(req) ... */
	} else if (!(req->flags & REQ_F_APOLL_MULTISHOT)) {
		cflags = io_put_kbuf(req, ret, sel.buf_list);
	} else {
		cflags = io_put_kbuf(req, ret, sel.buf_list);
		rw->len = 0; /* similarly to above, reset len to 0 */
		if (io_req_post_cqe(req, ret, cflags | IORING_CQE_F_MORE)) {
			/* ... IO_URING_F_MULTISHOT 下 io_poll_multishot_retry() ... */
			return IOU_RETRY;
		}
	}
```

`READ_MULTISHOT` 强制同步(`ki_complete = NULL`,只允许可 poll 的文件),每次被 poll 唤醒都 `__io_read()` 重新选一块缓冲区(上次 `rw->len` 已清零,所以不会被旧的长度限制),读到数据后 `io_put_kbuf()` 消费并 `io_req_post_cqe(... | IORING_CQE_F_MORE)` 投递一条带 bid 的 CQE,然后 `IOU_RETRY` 留在 poll 上;`-EAGAIN`/`ret <= 0` 时回收(对 INC ring 来说,"增量消费"体现在 `io_put_kbuf(req, ret, ...)` 用实际读取量 commit,缓冲区未用完时 CQE 带 `IORING_CQE_F_BUF_MORE`;但 `__io_put_kbuf_ring()` 已清掉 `REQ_F_BUFFER_RING`,请求下次仍会重新选择)。

### 4.13 `io_uring/net.c:1152(io_recv_buf_select)` 与 `io_uring/net.c:1228(io_recv)` —— RECV 的单缓冲区与 bundle 两条路

```c
	if (!(issue_flags & IO_URING_F_UNLOCKED) &&
	    sr->flags & IORING_RECVSEND_BUNDLE) {
		struct buf_sel_arg arg = {
			.iovs = &kmsg->fast_iov,
			.nr_iovs = 1,
			.mode = KBUF_MODE_EXPAND,
			.buf_group = sr->buf_group,
		};
		/* ... 已有 vec 则复用(KBUF_MODE_FREE);max_len 取
		 *     sel->val / msg_inq / mshot_total_len 的限制 ... */
		ret = io_buffers_peek(req, &arg, sel);
		if (unlikely(ret < 0))
			return ret;
		/* ... 展开数组挂到 kmsg->vec;partial_map → IORING_RECV_PARTIAL_MAP;
		 *     ret == 1 时直接用 arg.iovs[0] 走 map_ubuf ... */
		iov_iter_init(&kmsg->msg.msg_iter, ITER_DEST, arg.iovs, ret,
			      arg.out_len);
		len = arg.out_len;
	} else {
		len = sel->val;
		*sel = io_buffer_select(req, &len, sr->buf_group, issue_flags);
		if (!sel->addr)
			return -ENOBUFS;
		len = min_t(size_t, len, MAX_RW_COUNT);   /* ring 缓冲区可达 4G,len 保持 int */
		sr->buf = sel->addr;
		sr->len = len;
map_ubuf:
		/* ... import_ubuf(ITER_DEST, sr->buf, sr->len, &kmsg->msg.msg_iter) ... */
	}
	return len;
```

bundle 路径的两个前提注释写得很清楚:必须持锁(`!(IO_URING_F_UNLOCKED)`,因为 peek 与 put 之间若会解锁,另一请求可能消费同一批缓冲区),且 SQE 带 `IORING_RECVSEND_BUNDLE`。`io_buffers_peek()` 只挂 `REQ_F_BUFFERS_COMMIT`,由 `io_recv_finish()`(`io_uring/net.c:870`)在收到数据后 `io_put_kbufs(req, consumed, sel->buf_list, io_bundle_nbufs(kmsg, consumed))` 按实际用量 commit;`consumed = min(ret, len)`(`io_uring/net.c:1315`)是为了处理 `MSG_TRUNC`(协议栈返回包长而非实际拷贝量)。`io_recv()` 中与 kbuf 相关的重试逻辑:`sock_recvmsg()` 返回 `-EAGAIN` 且非阻塞时 `io_kbuf_recycle()` 后 `IOU_RETRY` 交给 poll(`io_uring/net.c:1287`);短传输且 `io_net_retry()` 为真时,还要 `io_net_kbuf_can_retry()`(`io_uring/net.c:491`)点头才走 `io_net_kbuf_recyle()`(`io_uring/net.c:501`):它置 `REQ_F_BL_NO_RECYCLE`,把已填部分 `io_kbuf_commit(req, bl, len, io_bundle_nbufs(kmsg, len))` 后 `IOU_RETRY`。`io_net_kbuf_can_retry()` 的规则是:没 commit 过(legacy 或选择时已 commit)返回 true;否则要求 `!(bl->flags & IOBL_INC) && iter_is_ubuf(...)` —— 对整块消费的单缓冲区,commit 等于"这块归本次所有,尾部浪费";对 INC 缓冲区的尾部或 bundle 里没用到的后续缓冲区,commit 会把别人也能用的部分错误地占为己有,所以不允许重试。SEND 侧的 `io_send_select_buffer()`(`io_uring/net.c:595`)则简单地构造 `buf_sel_arg`(`max_len = min_not_zero(sr->len, INT_MAX)`,非 bundle 时 `nr_iovs = 1`,bundle 时加 `KBUF_MODE_EXPAND`)调 `io_buffers_select()`,再把返回的 iovec 组装成 `ITER_UBUF`(1 段)或 `ITER_IOVEC`(多段)。

### 4.14 `io_uring/uring_cmd.c:363(io_uring_cmd_buffer_select)` 与 `io_uring/uring_cmd.c:387(io_uring_mshot_cmd_post_cqe)` —— 驱动侧的导出接口

```c
/* io_uring_cmd_buffer_select():驱动在自己的 issue 回调中调用 */
	if (!(ioucmd->flags & IORING_URING_CMD_MULTISHOT))
		return (struct io_br_sel) { .val = -EINVAL };
	if (WARN_ON_ONCE(!io_do_buffer_select(req)))
		return (struct io_br_sel) { .val = -EINVAL };
	return io_buffer_select(req, len, buf_group, issue_flags);

/* io_uring_mshot_cmd_post_cqe():同一个提交上下文内 commit 并投递 CQE */
	if (sel->val > 0) {
		cflags = io_put_kbuf(req, sel->val, sel->buf_list);
		if (io_req_post_cqe(req, sel->val, cflags | IORING_CQE_F_MORE))
			return false;
	}
	io_kbuf_recycle(req, sel->buf_list, issue_flags);
	if (sel->val < 0)
		req_set_fail(req);
	io_req_set_res(req, sel->val, cflags);
	return true;
```

这两个 `EXPORT_SYMBOL_GPL` 接口把 kbuf.c 的能力开放给驱动:只有 `IORING_URING_CMD_MULTISHOT` 命令能选缓冲区;驱动拿到 `sel.addr` 后自己往里写数据,再用**同一个** `sel` 调 `io_uring_mshot_cmd_post_cqe()`,它用 `sel->val` 作为"写入了多少字节"去 `io_put_kbuf()`,成功投递 `IORING_CQE_F_MORE` CQE 时返回 false(请求继续 armed),否则走结束路径(回收 + `io_req_set_res`)。注释强调"必须在同一个 uring_cmd 提交上下文里"用 `sel` 完成提交 —— 这正是 §2.4 所说 bl 指针不能跨 `uring_lock` 生命期的约束。典型用户是 ublk 的 `UBLK_U_IO_FETCH_IO_CMDS`(`drivers/block/ublk_drv.c:1953`,`Documentation/block/ublk.rst:378` 称其为"typical multishot io_uring request with provided buffer")。`io_cmd_poll_multishot()`(`io_uring/uring_cmd.c:332`)只负责 `io_arm_apoll()` 把 multishot 命令挂到 poll 上(返回 `-EIOCBQUEUED`/`-ECANCELED`),不直接调用 kbuf.c。uring_cmd 的其余细节归 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md)。

## 5. 配置与开关

| 选项 / 开关 | 影响 | 位置 |
| --- | --- | --- |
| `CONFIG_IO_URING` | io_uring 全部;`kbuf.o` 随 `io_uring.o` 无条件编译(`obj-$(CONFIG_IO_URING) += ... kbuf.o`)。**没有**针对 provided buffers 的专门 Kconfig(本树 `io_uring/` 下没有 `Kconfig` 文件,`init/Kconfig` 只有 `IO_URING`、`GCOV_PROFILE_URING`、`IO_URING_MOCK_FILE` 等) | `init/Kconfig:1965`、`io_uring/Makefile:9` |
| `CONFIG_NET` | RECV/RECVMSG/SEND/SENDMSG 表项的 `.prep`/`.issue` 在 `#if defined(CONFIG_NET)` 内,否则 `io_eopnotsupp_prep`,`.buffer_select` 位虽仍在但 opcode 不可用;`READ`/`READV`/`READ_MULTISHOT`/`URING_CMD` 不受影响 | `io_uring/opdef.c:301`、`io_uring/opdef.c:157` |
| `CONFIG_MMU` | MMU 下 `io_uring_mmap()`(`io_uring/memmap.c:326`)用 `vm_insert_pages()` 映射 `IOU_PBUF_RING_MMAP` ring;无 MMU 时 `io_uring/memmap.c:419` 的版本要求 shared mapping、整段长度相等并逐页 `get_page`,VMA 关闭时 `put_page` | `io_uring/memmap.c:326`、`io_uring/memmap.c:419` |
| `SHM_COLOUR`(仅 parisc) | 应用自备内存的 ring 必须让 `ring_addr` 与内核映射地址按 `SHM_COLOUR` 对齐,否则 `-EINVAL`;liburing 应改用 `IOU_PBUF_RING_MMAP` | `io_uring/kbuf.c:690`、`arch/parisc/include/asm/shmparam.h:21` |
| `kernel.io_uring_disabled` | 2 全禁;1 仅 `CAP_SYS_ADMIN` 或 `io_uring_group` 成员;0 仅 LSM。无 provided buffer 专属的 sysctl/LSM 钩子 | `io_uring/io_uring.c:130`、`Documentation/admin-guide/sysctl/kernel.rst:496` |
| `IORING_SETUP_R_DISABLED` + restrictions | 启用注册限制后,`__io_uring_register()` 用 `test_bit(opcode, restrictions.register_op)` 拒绝未授权的注册 opcode,`IORING_REGISTER_PBUF_RING`(22)/`UNREGISTER_PBUF_RING`(23)/`PBUF_STATUS`(26)同样受限 | `io_uring/register.c:822`、`include/uapi/linux/io_uring.h:685` |

tracepoint(`include/trace/events/io_uring.h`):没有 kbuf 专用 tracepoint;`io_uring_submit_req`(`include/trace/events/io_uring.h:364`)记录的 `buf_index` 对 `IOSQE_BUFFER_SELECT` 请求就是 SQE 的 `buf_group`;`io_uring_register` 的 `opcode` 为 22/23/26 时即 pbuf ring 的注册/注销/查询。fdinfo(`io_uring/fdinfo.c`)不输出 `io_bl_xa` 的内容。

## 6. 与其他模块的交互

### 6.1 上下游调用关系

| 方向 | 模块 | 交互 |
| --- | --- | --- |
| 上游 | `io_uring_register(2)` | `SYSCALL_DEFINE4(io_uring_register)`(`io_uring/register.c:1102`)持 `uring_lock` 调 `__io_uring_register()`(`io_uring/register.c:800`),case 22/23/26 分别进入 `io_register_pbuf_ring()`/`io_unregister_pbuf_ring()`/`io_register_pbuf_status()`;见 [17-io-uring-misc.md](./17-io-uring-misc.md) |
| 上游 | 提交引擎 | `io_init_req()`(`io_uring/io_uring.c:1805`)校验 `def->buffer_select` 并把 `buf_group` 存进 `req->buf_index`;`io_issue_sqe()`(`io_uring/io_uring.c:1490`)调用各 op 的 issue;opdef 表见 [04-io-uring-opdef.md](./04-io-uring-opdef.md),请求生命周期见 [03-io-uring-request.md](./03-io-uring-request.md) |
| 上游 | io-wq | `io_wq_submit_work()`(`io_uring/io_uring.c:1575`)以 `IO_URING_F_UNLOCKED | IO_URING_F_IOWQ` 重新 issue,这使 `io_should_commit()` 返回 true、`io_ring_submit_lock()` 真正加锁;见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) |
| 上游 | poll / task_work | multishot 的 `IOU_RETRY` 由 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) 的 apoll 重新驱动;`io_req_post_cqe()`(`io_uring/io_uring.c:928`)要求从 task_work 中调用,见 [15-io-uring-task-work.md](./15-io-uring-task-work.md) |
| 下游 | memmap / 内存管理 | `io_create_region()`、`io_free_region()`、`io_uring_mmap()`;用户页经 `io_pin_pages()` → `pin_user_pages_fast(FOLL_WRITE | FOLL_LONGTERM)`,见 [../memory/48-mm-gup.md](../memory/48-mm-gup.md);`vmap`/`page_address` 见 [../memory/14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md) |
| 下游 | `iov_iter` / `import_ubuf` | 选中后统一变成 `ITER_UBUF`(单段)或 `ITER_IOVEC`(bundle),见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md);net 侧的消息头与 `sock_recvmsg()` 见 [../net/01-net-skbuff.md](../net/01-net-skbuff.md) |
| 下游 | 使用者 op | rw.c(READ/READV/READ_MULTISHOT,见 [09-io-uring-rw.md](./09-io-uring-rw.md))、net.c(RECV/RECVMSG/SEND/SENDMSG,见 [11-io-uring-net.md](./11-io-uring-net.md))、uring_cmd.c(驱动接口,见 [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md));零拷贝接收 `RECV_ZC` 不使用 provided buffers,见 [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) |
| 下游 | 驱动 | `io_uring_cmd_buffer_select()`/`io_uring_mshot_cmd_post_cqe()` 被 `drivers/block/ublk_drv.c:1953`、`drivers/block/ublk_drv.c:865` 使用(`Documentation/block/ublk.rst:378`) |
| 平行 | AF_XDP 的 RX/TX ring | 同样是"用户态环形数组 + 内核读 tail"的共享内存环,但 AF_XDP 用 `xdp_desc` + 缓存游标(`cached_prod/cons`),io_uring pbuf ring 只有 `head`(内核私有)/`tail`(共享)两个 u16;见 [../net/14-net-xdp.md](../net/14-net-xdp.md) |
| 平行 | pipe ring buffer | 内核态的页环形数组(`pipe_inode_info->bufs`),没有用户态共享内存;见 [../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md) |
| 平行 | fixed buffers | `IORING_OP_READ_FIXED` 用 `req->buf_index` 索引**注册**缓冲区,与 `req->kbuf` 共用 union 的 `buf_node`;见 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) |
| 平行 | 传统 AIO | 没有"内核挑缓冲区"的概念,`io_submit()` 的 iocb 必须带 `aio_buf`;见 [../fs/04-fs-aio.md](../fs/04-fs-aio.md) |

### 6.2 与旧版本的差异

以下各条描述本树可核实的现状;涉及"旧版如何"的对照来自常见 5.15/6.x 资料,未在本树核实,标为「推测」。

1. **选择结果以值返回**:`io_buffer_select()` 返回 `struct io_br_sel`(`include/linux/io_uring_types.h:125`),`io_put_kbuf()`/`io_put_kbufs()`/`io_kbuf_recycle()`/`io_kbuf_commit()` 都要求调用者把 `sel->buf_list` 传回去。推测:6.x 的 `io_buffer_select()` 直接返回 `void __user *`,`__io_put_kbufs()` 用 `io_buffer_get_list(ctx, req->buf_index)` 在 put 时重新查表 —— 这在 `uring_lock` 放开后与 `IORING_UNREGISTER_PBUF_RING` 竞争,正是本树注释(`include/linux/io_uring_types.h:119`)要避免的。
2. **PROVIDE/REMOVE_BUFFERS 拆成 prep/issue**:`.prep = io_provide_buffers_prep`、`.issue = io_manage_buffers_legacy`(`io_uring/opdef.c:333`),`struct io_provide_buf` 以 `file` 为首成员以便 `io_kiocb_to_cmd()` 复用 `io_cmd_data`。推测:5.15 的 `io_provide_buffers()` 在 issue 时才解析 SQE,没有 prep 阶段。
3. **ring 内存走 `io_mapped_region`**:`io_register_pbuf_ring()` 调 `io_create_region()`(`io_uring/kbuf.c:685`),`IOU_PBUF_RING_MMAP` 让内核分配、应用以 `IORING_OFF_PBUF_RING | (bgid << 16)` mmap(`io_uring/memmap.c:277`)。推测:6.1 引入 pbuf ring 时没有 `IOU_PBUF_RING_MMAP`,应用必须自己分配并传入 `ring_addr`;本树 `io_create_region()` 对 pbuf ring 传 `user = NULL`,不做 `__io_account_mem()` 记账。
4. **增量消费**:`IOU_PBUF_RING_INC`、`reg.min_left`/`bl->min_left_sub_one`、`io_kbuf_inc_commit()`、`REQ_F_BUF_MORE`、`IORING_CQE_F_BUF_MORE`(uAPI 注释 `include/uapi/linux/io_uring.h:520`)是一整套,旧版(推测 6.9 之前)只能整块消费。
5. **多缓冲区选择与 bundle**:`io_buffers_select()`/`io_buffers_peek()`/`buf_sel_arg`/`KBUF_MODE_*`/`PEEK_MAX_IMPORT`,以及 `REQ_F_BL_EMPTY`、`REQ_F_BL_NO_RECYCLE`、`io_net_kbuf_can_retry()`/`io_net_kbuf_recyle()` 都服务于 `IORING_RECVSEND_BUNDLE`(uAPI `include/uapi/linux/io_uring.h:426`)。推测 6.6 之前只有单缓冲区的 `io_buffer_select()`;legacy 路径至今也只支持单缓冲区(`io_buffers_peek()` 的注释 "don't support multiple buffer selections for legacy")。
6. **legacy 组可被 ring "升级"**:`io_register_pbuf_ring()` 对已存在但**为空**的 legacy 组先 `io_destroy_bl()` 再替换(`io_uring/kbuf.c:664`),非空则 `-EEXIST`;反向(`PROVIDE_BUFFERS` 对 ring 组)一律 `-EINVAL`。
7. **`access_ok()` 失败不消费缓冲区**:`io_ring_buffer_select()`(`io_uring/kbuf.c:215`)返回 `addr = NULL` 且不置 `REQ_F_BUFFER_RING`,调用者按 `-ENOBUFS` 处理。

### 6.3 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建 / mmap / 销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers / files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring(本篇) |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写 / splice / fsync / advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close / 文件系统元数据操作 / uring_cmd |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll / epoll / timeout / eventfd / clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel / waitid / futex / msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter / struct_ops / loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览 / fdinfo / alloc_cache / query |

## 7. 参考资料

- `include/uapi/linux/io_uring.h:515`–`include/uapi/linux/io_uring.h:546`:CQE `flags` 注释(`IORING_CQE_F_BUFFER`、`IORING_CQE_F_BUF_MORE`、`IORING_CQE_BUFFER_SHIFT`);`include/uapi/linux/io_uring.h:880`–`include/uapi/linux/io_uring.h:900`:`IOU_PBUF_RING_MMAP`/`IOU_PBUF_RING_INC` 的语义;`include/uapi/linux/io_uring.h:426`:`IORING_RECVSEND_BUNDLE`。
- `io_uring/io_uring.c:34`:文件头关于内核/应用共享数据一律用 `READ_ONCE`/`WRITE_ONCE` 的约定,pbuf ring 的 `tail`、`bufs[]` 访问遵循它。
- `Documentation/block/ublk.rst:378`:ublk 的 fetch 命令作为"typical multishot io_uring request with provided buffer"的说明,是 `io_uring_cmd_buffer_select()` 的内核内用户。
- `Documentation/networking/iou-zcrx.rst:161`:`IORING_OP_RECV_ZC` + `IORING_RECV_MULTISHOT` 的例子,用于对比零拷贝接收(不需要 provided buffers)。
- `Documentation/admin-guide/sysctl/kernel.rst:496`:`io_uring_disabled`、`io_uring_group`。
- 本树没有 `Documentation/userspace-api/io_uring/` 目录,`io_uring_register(2)` 的 `IORING_REGISTER_PBUF_RING` 说明与 `io_uring_prep_provide_buffers(3)`、`io_uring_prep_buf_ring_register(3)` 等 man 页由 liburing 项目维护,不在源码树内。
- 相关文档:[../net/14-net-xdp.md](../net/14-net-xdp.md)(AF_XDP 的共享环对比)、[../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md)(pipe ring buffer 对比)、[../fs/04-fs-aio.md](../fs/04-fs-aio.md)(传统 AIO)、[../memory/48-mm-gup.md](../memory/48-mm-gup.md)(GUP pin 用户页)、[../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)(`iov_iter`)。
