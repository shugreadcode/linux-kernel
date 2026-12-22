# 10 文件系统类操作:open/close、路径与属性、uring_cmd

> **对应源码**:`io_uring/openclose.c`、`io_uring/fs.c`、`io_uring/statx.c`、`io_uring/xattr.c`、`io_uring/truncate.c`、`io_uring/uring_cmd.c`、`io_uring/mock_file.c`、`include/linux/io_uring/cmd.h`、`include/uapi/linux/io_uring.h`
> **内核版本**:v7.3.9

## 1. 概述

本篇讲 io_uring 中"读写之外"的文件系统类操作码,分四组:① **打开/关闭/安装 fd**——`IORING_OP_OPENAT`/`OPENAT2`/`CLOSE`/`FIXED_FD_INSTALL`/`PIPE`(`io_uring/openclose.c`);② **路径与目录**——`RENAMEAT`/`UNLINKAT`/`MKDIRAT`/`SYMLINKAT`/`LINKAT`(`io_uring/fs.c`);③ **属性**——`STATX`(`io_uring/statx.c`)、`FTRUNCATE`(`io_uring/truncate.c`)、`FSETXATTR`/`SETXATTR`/`FGETXATTR`/`GETXATTR`(`io_uring/xattr.c`);④ **透传命令**——`IORING_OP_URING_CMD`/`URING_CMD128`(`io_uring/uring_cmd.c`),它把 SQE 里的一段任意载荷原样交给 `file_operations->uring_cmd()`(passthrough 命令回调),让 NVMe、FUSE、ublk、socket 这类驱动/文件系统把私有命令直接挂进 ring,而不必为每种命令新增 opcode。

前三组遵循同一个模板:**prep 在提交上下文把所有用户态参数(含路径名)拷进请求,issue 在 io-wq worker 里调用 VFS 的同步接口,完成即返回 `IOU_COMPLETE`**。除 open/close/pipe 允许内联非阻塞尝试外,其余 opcode 的 `->prep()` 都无条件置 `REQ_F_FORCE_ASYNC`,`->issue()` 开头 `WARN_ON_ONCE(issue_flags & IO_URING_F_NONBLOCK)`——路径解析可能睡眠、可能触发回写或 NFS 委托回收,没有"非阻塞试一次"的意义。第四组完全不同:核心只负责校验、传递 `issue_flags` 和收尾,真正的异步完成由驱动通过 `io_uring_cmd_done()` 一族 API 回调核心,因此要额外处理"驱动持有请求期间"的取消(`ctx->cancelable_uring_cmd`)、`-EAGAIN` 重发(`IORING_URING_CMD_REISSUE`)、SQE 生命周期(`io_uring_cmd_sqe_copy`)、128 字节 SQE / 32 字节 CQE、multishot + provided buffer 等问题。`io_uring/mock_file.c` 是一个只用于测试的 misc 设备(`/dev/io_uring_mock`),通过 uring_cmd 创建可配置延迟、可 poll 的 "mock file",在没有真实硬件的情况下覆盖这些边角。

本篇结构:§2 数据结构(opdef 私有结构、`delayed_filename`、`io_uring_cmd`/`io_async_cmd`、SQE 字段约定)→ §3 流程(open 全路径、FORCE_ASYNC 模板、xattr 的内存生命周期、uring_cmd 时序与取消、mock_file、与旧版本差异)→ §4 逐函数走读(13 个小节、16 个函数)→ §5 Kconfig → §6 模块交互与系列索引。fixed file 表内部归 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md);请求通用生命周期归 [03-io-uring-request.md](./03-io-uring-request.md);task_work 归 [15-io-uring-task-work.md](./15-io-uring-task-work.md);socket 上的 uring_cmd 归 [11-io-uring-net.md](./11-io-uring-net.md);BPF filter 归 [16-io-uring-bpf.md](./16-io-uring-bpf.md);poll 多发归 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)。

## 2. 关键数据结构

### 2.1 opcode 私有结构一览

所有 opcode 私有结构都通过 `io_kiocb_to_cmd()`(`include/linux/io_uring_types.h:755(io_kiocb_to_cmd)`)overlay 到 `req->cmd`——`struct io_cmd_data`(`include/linux/io_uring_types.h:745(io_cmd_data)`)是一个 `struct file *` 加 56 字节 `data[]`,总共 64 字节;私有结构的第一个成员必须是 `struct file *`(03 篇 §2.2 的约定),超出 64 字节由 `io_kiocb_cmd_sz_check()` 在编译期拒绝。

| 结构 | 字段 | 定义位置 | 服务的 opcode / 备注 |
| --- | --- | --- | --- |
| `struct io_open` | `file`、`dfd`、`file_slot`、`filename`(`struct delayed_filename`)、`how`(`struct open_how`)、`nofile` | `io_uring/openclose.c:22(struct io_open)` | OPENAT/OPENAT2;共 56 字节,`how` 整个落在 `cmd.data` 内(§2.2) |
| `struct io_close` | `file`、`fd`、`file_slot` | `io_uring/openclose.c:31(struct io_close)` | CLOSE;`file_slot` 非零时关闭 fixed file |
| `struct io_fixed_install` | `file`、`o_flags` | `io_uring/openclose.c:37(struct io_fixed_install)` | FIXED_FD_INSTALL;`o_flags` 只会是 `O_CLOEXEC` 或 0 |
| `struct io_pipe` | `file`、`fds`(`int __user *`)、`flags`、`file_slot`、`nofile` | `io_uring/openclose.c:321(struct io_pipe)` | PIPE |
| `struct io_rename` | `file`、`old_dfd`、`new_dfd`、`oldpath`、`newpath`、`flags` | `io_uring/fs.c:18(struct io_rename)` | RENAMEAT |
| `struct io_unlink` | `file`、`dfd`、`flags`、`filename` | `io_uring/fs.c:27(struct io_unlink)` | UNLINKAT;`flags` 只允许 `AT_REMOVEDIR` |
| `struct io_mkdir` | `file`、`dfd`、`mode`(`umode_t`)、`filename` | `io_uring/fs.c:34(struct io_mkdir)` | MKDIRAT |
| `struct io_link` | `file`、`old_dfd`、`new_dfd`、`oldpath`、`newpath`、`flags` | `io_uring/fs.c:41(struct io_link)` | SYMLINKAT(`new_dfd` 为目标目录,`oldpath` 为链接内容)与 LINKAT(`flags` 为 `AT_SYMLINK_FOLLOW`/`AT_EMPTY_PATH`) |
| `struct io_statx` | `file`、`dfd`、`mask`、`flags`、`filename`、`buffer`(`struct statx __user *`) | `io_uring/statx.c:14(struct io_statx)` | STATX |
| `struct io_ftrunc` | `file`、`len`(`loff_t`) | `io_uring/truncate.c:18(struct io_ftrunc)` | FTRUNCATE;`len` 来自 `sqe->off` |
| `struct io_xattr` | `file`、`ctx`(`struct kernel_xattr_ctx`)、`filename` | `io_uring/xattr.c:19(struct io_xattr)` | 4 个 XATTR;路径版用 `filename`,fd 版不用 |
| `struct io_uring_cmd` | `file`、`sqe`、`cmd_op`、`flags`、`pdu[32]`、`unused[8]` | `include/linux/io_uring/cmd.h:14(io_uring_cmd)` | URING_CMD/URING_CMD128;64 字节,是本篇唯一用满 `io_cmd_data` 的结构(§2.4) |

### 2.2 `struct open_how`:openat2 的参数块与 HARDENED_USERCOPY

`struct open_how`(`include/uapi/linux/openat2.h:19(open_how)`)是 openat2(2) 的参数结构:`flags`(`O_*`)、`mode`、`resolve`(`RESOLVE_NO_XDEV`/`NO_MAGICLINKS`/`NO_SYMLINKS`/`BENEATH`/`IN_ROOT`/`CACHED`)。两种打开方式用不同途径得到它:

- `IORING_OP_OPENAT`:`build_open_how(sqe->open_flags, sqe->len)`(`fs/open.c:1186(build_open_how)`)从两个 SQE 字段合成,与 `openat(2)` 一样只保留 `VALID_OPEN_FLAGS`、`O_PATH` 压倒一切、非创建类打开把 `mode` 清零。
- `IORING_OP_OPENAT2`:`io_openat2_prep()` 要求 `sqe->len >= OPEN_HOW_SIZE_VER0`,然后用 `copy_struct_from_user()`(`io_uring/openclose.c:119`)把用户结构按**其声明长度**拷进 `open->how`——多出的尾部必须为零,少的部分补零,这是 openat2(2) 的前向/后向兼容规则(`fs/open.c:1452` 同样检查)。与系统调用路径相比少了一步 `audit_openat2_how()`(`fs/open.c:1461`),多了 `sqe->file_index` 的 fixed slot 语义。

`copy_struct_from_user()` 直接写进 slab 对象 `req->cmd.data`,这正是 `io_uring_init()` 用 `kmem_cache_args.useroffset/usersize` 把 `offsetof(struct io_kiocb, cmd.data)` 到 `cmd.data + 56` 标记为"允许用户拷贝"的原因(`io_uring/io_uring.c:3261`,注释 `io_uring/io_uring.c:3352`):开启 `CONFIG_HARDENED_USERCOPY`(`security/Kconfig.hardening:221`)后,未标注的区域做 `copy_from_user()` 会被 `usercopy` 检查拒绝。

issue 时 `build_open_flags()`(`fs/open.c:1202(build_open_flags)`)把 `open_how` 翻译成内核内部的 `struct open_flags`(`fs/internal.h:186(open_flags)`:`open_flag`、`mode`、`acc_mode`、`intent`、`lookup_flags`):剥掉 `O_CLOEXEC`、校验 `RESOLVE_*` 互斥、把 `RESOLVE_*` 映射为 `LOOKUP_NO_XDEV`/`LOOKUP_BENEATH`/…;`RESOLVE_CACHED` 对 `O_TRUNC|O_CREAT|__O_TMPFILE` 直接返回 `-EAGAIN`(`fs/open.c:1347(RESOLVE_CACHED)`),与 io_uring 自己的 `io_openat_force_async()` 规则一致。

### 2.3 `struct delayed_filename`:prep 取、issue 用、cleanup 放

```c
/* include/linux/fs.h:2578 */
struct delayed_filename {
	struct filename *__incomplete_filename;	// don't touch
};
```

传统路径查找用 `getname()`(`fs/namei.c:225(getname_flags)`)在系统调用入口把路径拷进 `struct filename`、结束时 `putname()`。io_uring 的请求可能在 prep 与 issue 之间挂很久(排队到 io-wq、成为链接成员、被取消),所以 7.3.9 的 VFS 为它提供了"延迟完成"的一组接口,全部围绕这个只含一个指针的结构:

| 函数 | 位置 | 做什么 |
| --- | --- | --- |
| `INIT_DELAYED_FILENAME(p)` | `include/linux/fs.h:2581(INIT_DELAYED_FILENAME)` | 清零;xattr 的 prep 用它显式初始化,其它结构的 slab 分配本身已清零(03 篇 §2.1) |
| `delayed_getname()` / `delayed_getname_uflags()` | `fs/namei.c:322(delayed_getname)`、`fs/namei.c:327(delayed_getname_uflags)` | 调 `__delayed_getname()`(`fs/namei.c:315(__delayed_getname)`)→ `do_getname(string, flags, incomplete = true)`(`fs/namei.c:180(do_getname)`):拷贝路径、`initname()`,但**跳过 `audit_getname()`**;`uflags` 只看 `AT_EMPTY_PATH`→`LOOKUP_EMPTY`(空路径表示"对 dfd 本身操作") |
| `CLASS(filename_complete_delayed, name)(&x->filename)` | 宏 `include/linux/fs.h:2594(EXTEND_CLASS)`,构造函数 `complete_getname()`(`fs/namei.c:350(complete_getname)`) | issue 开头:从请求里**取走**指针(`no_free_ptr`),此时才 `audit_getname()`;作用域结束时的析构是 `putname()`,所以路径在 issue 返回时释放 |
| `putname_to_delayed()` | `fs/namei.c:334(putname_to_delayed)` | open 的 `-EAGAIN` 重试专用:把已取走的 `struct filename` 放回请求(引用计数为 1 就原样复用,否则按内容重新做一份未完成副本),析构函数看到 NULL 就不再释放 |
| `dismiss_delayed_filename()` | `fs/namei.c:345(dismiss_delayed_filename)` | 请求没走到 issue(链接失败、被取消)时由冷表 `cleanup` 调用,就是 `putname()`;指针已被取走时是空操作 |

字段注释 `// don't touch` 提醒 op 代码不要直接读写它,只能通过上述接口。效果是:**用户内存只在提交上下文被访问一次**(拷路径),issue 时不再碰路径指针;审计记录的名字产生于真正执行时(为什么延迟审计,源码没有说明,推测是为了与"请求可能根本不会执行"的事实保持一致)。

### 2.4 `struct io_uring_cmd`、`struct io_async_cmd` 与标志位

```c
/* include/linux/io_uring/cmd.h:14 */
struct io_uring_cmd {
	struct file	*file;
	const struct io_uring_sqe *sqe;
	u32		cmd_op;
	u32		flags;
	u8		pdu[32]; /* available inline for free use */
	u8		unused[8];
};
/* io_uring/uring_cmd.h:6 */
struct io_async_cmd {
	struct iou_vec			vec;
	struct io_uring_sqe		sqes[2];
};
```

| 字段 / 符号 | 含义 |
| --- | --- |
| `file` | 即 `req->file`;`io_uring_cmd_prep()` 不单独赋值,靠 overlay 共享(第一个成员) |
| `sqe` | 指向 SQ 环里**原始** SQE(`io_uring_cmd_prep()` 的 `ioucmd->sqe = sqe`,`io_uring/uring_cmd.c:215`);请求离开提交上下文时由 `io_uring_cmd_sqe_copy()` 改指 `ac->sqes`。驱动只应在 `->uring_cmd()` 回调期间读它 |
| `cmd_op` | 驱动私有的子命令号,来自 `sqe->cmd_op`(与 `sqe->off`/`addr2` 共用一个 union 的低 32 位,`include/uapi/linux/io_uring.h:41(cmd_op)`),高 32 位是必须为 0 的 `__pad1`(`include/uapi/linux/io_uring.h:42(__pad1)`)。核心不解释它,只原样传递 |
| `flags` | 低 2 位是 uapi 的 `IORING_URING_CMD_FIXED`/`IORING_URING_CMD_MULTISHOT`(`include/uapi/linux/io_uring.h:334(IORING_URING_CMD_FIXED)`、`include/uapi/linux/io_uring.h:335(IORING_URING_CMD_MULTISHOT)`),由 prep 从 `sqe->uring_cmd_flags` 读入并用 `IORING_URING_CMD_MASK`(`include/uapi/linux/io_uring.h:336(IORING_URING_CMD_MASK)`)校验;bit 30/31 是内核私有的 `IORING_URING_CMD_CANCELABLE`/`IORING_URING_CMD_REISSUE`(`include/linux/io_uring/cmd.h:10(IORING_URING_CMD_CANCELABLE)`、`include/linux/io_uring/cmd.h:12(IORING_URING_CMD_REISSUE)`)。`include/linux/io_uring/cmd.h:9` 的注释"only top 8 bits … for kernel internal use"与 `io_uring_init()` 里的 `BUILD_BUG_ON((IORING_URING_CMD_MASK & 0xff000000) != 0)`(`io_uring/io_uring.c:3344`)把这个划分锁死 |
| `pdu[32]` | 驱动私有区:驱动用 `io_uring_cmd_to_pdu(cmd, type)`(`include/linux/io_uring/cmd.h:39(io_uring_cmd_to_pdu)`)把它解释为自己的结构,`BUILD_BUG_ON` 保证不超过 32 字节。例如 NVMe 的 `nvme_uring_cmd_pdu`(`drivers/nvme/host/ioctl.c:423(nvme_uring_cmd_pdu)`):`req`、`bio`、`result`、`status` 四个字段,注释写明"This overlays struct io_uring_cmd pdu" |
| `unused[8]` | 预留;让结构恰为 64 字节,用满 `io_cmd_data` |

SQE 里的载荷不在 `pdu` 里,而在 `sqe->cmd[0]`(`include/uapi/linux/io_uring.h:106(addr3)` 之后的 union 成员,偏移 48):64 字节 SQE 给驱动 16 字节,128 字节 SQE(`IORING_SETUP_SQE128`/`IORING_OP_URING_CMD128`)给 80 字节。驱动用 `io_uring_sqe_cmd()`/`io_uring_sqe128_cmd()`(`include/linux/io_uring/cmd.h:29(io_uring_sqe_cmd)`、`include/linux/io_uring/cmd.h:23(io_uring_sqe128_cmd)`)把 `sqe->cmd` 强转成自己的命令结构,并在编译期检查大小。

`struct io_async_cmd`(`io_uring/uring_cmd.h:6(io_async_cmd)`)挂在 `req->async_data`(`.async_size = sizeof(struct io_async_cmd)`,`io_uring/opdef.c:417(IORING_OP_URING_CMD)`),从 per-ring 的 `ctx->cmd_cache` 分配(`io_uring/io_uring.c:266`,`IO_ALLOC_CACHE_MAX` = 128,`io_uring/alloc_cache.h:11(IO_ALLOC_CACHE_MAX)`;缓存初始化时 `init_clear = sizeof(struct io_async_cmd)`,见 §4.10):`vec` 保存 `io_uring_cmd_import_fixed_vec()` 导入的 iovec 数组,`sqes[2]` 是 128 字节的 SQE 副本空间。

`issue_flags` 的取值来自 `enum io_uring_cmd_flags`(`include/linux/io_uring_types.h:30(io_uring_cmd_flags)`):通用的 `IO_URING_F_COMPLETE_DEFER`/`UNLOCKED`/`MULTISHOT`/`IOWQ`/`INLINE`/`NONBLOCK`(`INT_MIN`),以及只对 uring_cmd 有意义的 ctx 状态位 `IO_URING_F_SQE128`(1<<8)、`IO_URING_F_CQE32`(1<<9)、`IO_URING_F_IOPOLL`(1<<10)、`IO_URING_F_CANCEL`(1<<11)、`IO_URING_F_COMPAT`(1<<12)。`cmd.h` 的注释反复强调:**驱动不得自己拼 `issue_flags`,只能把核心传进来的值原样回传给完成 API**。

### 2.5 SQE 字段在本篇 opcode 中的含义

| SQE 字段 | OPENAT | OPENAT2 | CLOSE | STATX | RENAMEAT | UNLINKAT | MKDIRAT | SYMLINKAT | LINKAT | FTRUNCATE | XATTR(路径版) | XATTR(fd 版) | FIXED_FD_INSTALL | PIPE | URING_CMD |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `fd` | dirfd | dirfd | 要关的 fd | dirfd | old dirfd | dirfd | dirfd | 新链接所在 dirfd | old dirfd | (文件) | (未用,须非 fixed) | (文件) | (必须是 fixed file) | 须为 0 | (文件) |
| `addr` | path | `open_how *` | 0 | path | oldpath | path | path | 链接内容 | oldpath | 0 | name | name | 0 | `int fds[2]` 用户指针 | 驱动定义 |
| `addr2` | — | — | 0 | `struct statx *` | newpath | — | — | newpath | newpath | 0 | value | value | 0 | — | 驱动定义 |
| `addr3` | — | — | — | — | — | 须 0 | — | — | — | 须 0 | path | — | 须 0 | 须 0 | 驱动定义(mock 用作 copy 目标) |
| `len` | mode | `open_how` 长度 | 0 | mask | new dirfd | 须 0 | mode | 须 0 | new dirfd | 须 0 | size | size | 须 0 | — | 驱动定义 |
| `off` | — | — | 须 0 | — | — | 须 0 | 须 0 | — | — | 截断长度 | — | — | 须 0 | 须 0 | `cmd_op` + `__pad1` |
| `rw_flags` 族 | `open_flags` | — | 须 0 | `statx_flags` | `rename_flags` | `unlink_flags` | 须 0 | 须 0 | `hardlink_flags` | 须 0 | `xattr_flags`(get 须 0) | `xattr_flags` | `install_fd_flags` | `pipe_flags` | `uring_cmd_flags` |
| `file_index` | file_slot | file_slot | file_slot(与 fd 互斥) | — | — | — | — | — | — | — | — | — | — | file_slot | 驱动定义 |
| `buf_index` | 须 0 | 须 0 | 须 0 | 须 0 | 须 0 | 须 0 | 须 0 | 须 0 | 须 0 | 须 0 | 未校验 | 未校验 | 须 0 | — | `FIXED` 时为注册缓冲索引,否则为 buf_group |

"—"表示 prep 不读该字段,"须 0"表示非零时 `-EINVAL`,细节以各 `*_prep()` 为准(§4)。两个容易踩的点:路径版 xattr **不读 `sqe->fd`**,issue 时固定 `filename_getxattr(AT_FDCWD, name, LOOKUP_FOLLOW, …)`(`io_uring/xattr.c:117`)、`filename_setxattr(AT_FDCWD, …)`(`io_uring/xattr.c:194`)——路径永远相对于当前工作目录且跟随符号链接;`IORING_OP_CLOSE` 的 `fd` 与 `file_index` 互斥,前者关普通 fd,后者关 fixed file(`file_index - 1` 为表内下标)。

### 2.6 本篇 opcode 在 opdef 表中的属性(`io_uring/opdef.c`)

| opcode | `needs_file` | `buffer_select` | `plug` | `iopoll` | `hash_reg_file` | `audit_skip` | `filter_pdu_size` / `filter_populate` | `async_size` | 冷表 `sqe_copy` / `cleanup` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| OPENAT / OPENAT2(`io_uring/opdef.c:221(IORING_OP_OPENAT)`、`io_uring/opdef.c:309(IORING_OP_OPENAT2)`) | – | – | – | – | – | – | `sizeof_field(struct io_uring_bpf_ctx, open)` / `io_openat_bpf_populate` | – | – / `io_open_cleanup` |
| CLOSE(`io_uring/opdef.c:227(IORING_OP_CLOSE)`) | – | – | – | – | – | – | – | – | – / – |
| STATX(`io_uring/opdef.c:237(IORING_OP_STATX)`) | – | – | – | – | – | ✓ | – | – | – / `io_statx_cleanup` |
| RENAMEAT…LINKAT(`io_uring/opdef.c:362(IORING_OP_RENAMEAT)`–`io_uring/opdef.c:378(IORING_OP_LINKAT)`) | – | – | – | – | – | – | – | – | – / 各自 cleanup,SYMLINKAT 复用 `io_link_cleanup` |
| FSETXATTR / FGETXATTR(`io_uring/opdef.c:388(IORING_OP_FSETXATTR)`、`io_uring/opdef.c:397(IORING_OP_FGETXATTR)`) | ✓ | – | – | – | – | – | – | – | – / `io_xattr_cleanup` |
| SETXATTR / GETXATTR(`io_uring/opdef.c:393(IORING_OP_SETXATTR)`、`io_uring/opdef.c:402(IORING_OP_GETXATTR)`) | – | – | – | – | – | – | – | – | – / `io_xattr_cleanup` |
| URING_CMD / URING_CMD128(`io_uring/opdef.c:417(IORING_OP_URING_CMD)`、`io_uring/opdef.c:584(IORING_OP_URING_CMD128)`) | ✓ | ✓ | ✓ | ✓ | – | – | – | `sizeof(struct io_async_cmd)` | `io_uring_cmd_sqe_copy`(`io_uring/opdef.c:780(io_uring_cmd_sqe_copy)`)/ `io_uring_cmd_cleanup`(`io_uring/opdef.c:781(io_uring_cmd_cleanup)`) |
| FIXED_FD_INSTALL(`io_uring/opdef.c:492(IORING_OP_FIXED_FD_INSTALL)`) | ✓ | – | – | – | – | – | – | – | – / – |
| FTRUNCATE(`io_uring/opdef.c:497(IORING_OP_FTRUNCATE)`) | ✓ | – | – | – | ✓ | – | – | – | – / – |
| PIPE(`io_uring/opdef.c:573(IORING_OP_PIPE)`) | – | – | – | – | – | – | – | – | – / – |

属性的后果(04 篇 §3 的规则):`needs_file = 0` 的 op 不把 `sqe->fd` 解析成文件、`io_assign_file()` 直接返回,所以 RENAMEAT 等可以带 `IOSQE_ASYNC` 却不会去查 fd;它们还要求 `REQ_F_FIXED_FILE` 未置位(否则 `-EBADF`),因为 `IOSQE_FIXED_FILE` 对它们没有意义。`URING_CMD128` 多一个 `.is_128`,`io_init_req()` 要求 ring 带 `IORING_SETUP_SQE128` 或 `IORING_SETUP_SQE_MIXED` 且 SQ 中还有第二个 entry(`io_uring/io_uring.c:1836`)。`FTRUNCATE` 的 `hash_reg_file` 让 io-wq 对同一常规文件的截断与读写按 inode 串行化(05 篇)。STATX 是本组唯一 `audit_skip` 的 op:它的名字审计由 `complete_getname()` 在 issue 时完成。

## 3. 核心流程

### 3.1 open/close 家族:从 SQE 到 fd

```text
io_submit_sqes() → io_init_req()[needs_file=0,不取 file] → io_openat_prep()/io_openat2_prep()
  ├─ build_open_how() 或 copy_struct_from_user(&open->how)      ← open_how 落在 req->cmd.data
  └─ __io_openat_prep():delayed_getname_uflags() 取路径 → REQ_F_NEED_CLEANUP
       file_index 非零且 O_CLOEXEC → -EINVAL;O_TRUNC|O_CREAT|__O_TMPFILE → REQ_F_FORCE_ASYNC
io_queue_sqe()[IO_URING_F_NONBLOCK|COMPLETE_DEFER|INLINE]  (FORCE_ASYNC 时改走 io_queue_sqe_fallback → io-wq)
  └─ io_openat2()
       ├─ build_open_flags();NONBLOCK 上下文 → LOOKUP_CACHED + O_NONBLOCK
       ├─ 非 fixed:__get_unused_fd_flags(how.flags, open->nofile) 先占 fd 号
       ├─ do_file_open(dfd, name, &op) → path_openat():RCU 轮 → -ECHILD 回退 REF 轮 → -ESTALE 回退 REVAL 轮
       │     失败且 -EAGAIN、应用未要 RESOLVE_CACHED:putname_to_delayed() 把路径存回请求,返回 -EAGAIN
       │           → io_queue_async():io_arm_poll_handler()=ABORTED(无 pollin/pollout)→ io_queue_iowq()
       │           → worker 以 IO_URING_F_UNLOCKED|IOWQ 重新 issue(无 NONBLOCK,不再加 LOOKUP_CACHED)
       ├─ 成功:应用未要求 O_NONBLOCK 则清掉 file->f_flags 的 O_NONBLOCK
       │        fd_install(ret, file)  或  io_fixed_fd_install(req, issue_flags, file, file_slot)
       └─ err:清 REQ_F_NEED_CLEANUP;io_req_set_res();IOU_COMPLETE → io_req_complete_defer()
CLOSE:io_close_prep() → io_close():file_slot ? io_close_fixed() : 查 fd 表 → 有 ->flush 且 NONBLOCK 则 -EAGAIN 转 io-wq
      → file_close_fd_locked() → filp_close(file, current->files)
FIXED_FD_INSTALL:io_install_fixed_fd_prep()(必须是 fixed file,禁 personality)→ receive_fd(req->file, NULL, o_flags)
```

几个关键决定:

1. **fd 号先于打开分配。**`__get_unused_fd_flags(open->how.flags, open->nofile)`(`io_uring/openclose.c:148`)用 `how.flags`(含 `O_CLOEXEC`)设置 close-on-exec 位;打开失败就 `put_unused_fd()`(`fs/file.c:633(put_unused_fd)`),注释说明不在重试时保留它("marginal gain")。`open->nofile` 在 prep 期取 `rlimit(RLIMIT_NOFILE)`,保证提交与 io-wq 重试用同一上限。
2. **非阻塞尝试只对"纯查找"有效。**`IO_URING_F_NONBLOCK` 时强制加 `LOOKUP_CACHED`(dentry 不在 dcache 就返回 `-EAGAIN`)和 `O_NONBLOCK`(打开 FIFO 等可能阻塞的文件时立即返回),然后 `WARN_ON_ONCE(io_openat_force_async(open))`——带 `O_TRUNC`/`O_CREAT`/`__O_TMPFILE` 的请求在 prep 期就被标成 `REQ_F_FORCE_ASYNC`,根本不会走到这里。成功后若应用没有要 `O_NONBLOCK` 就清掉它(`io_uring/openclose.c:175`)。
3. **`-EAGAIN` 的重试要带着路径。**`CLASS(filename_complete_delayed, name)` 在函数返回时会 `putname()`,所以重试前必须 `putname_to_delayed(&open->filename, no_free_ptr(name))` 把名字存回请求(`io_uring/openclose.c:167`);io-wq 重新 issue 时再次 `complete_getname()`。如果应用自己指定了 `RESOLVE_CACHED`,则 `-EAGAIN` 原样返回给应用,不重试。
4. **fixed file 的安装。**`io_fixed_fd_install()`(`io_uring/filetable.c:114(io_fixed_fd_install)`)在 `uring_lock` 下调 `__io_fixed_fd_install()`(`io_uring/filetable.c:90(__io_fixed_fd_install)`):`file_index == IORING_FILE_INDEX_ALLOC`(`include/uapi/linux/io_uring.h:141(IORING_FILE_INDEX_ALLOC)`)时用 `io_file_bitmap_get()` 挑空槽并把槽号作为返回值,否则用 `file_index - 1`;`io_install_fixed_file()`(`io_uring/filetable.c:62(io_install_fixed_file)`)拒绝 io_uring 自身的文件(`io_is_uring_fops`)、`FMODE_PATH` 文件、未注册表(`-ENXIO`)和越界槽位。失败时 `io_fixed_fd_install()` 自己 `fput(file)`,成功时文件的引用转移到 fixed file 表。反方向 `IORING_OP_FIXED_FD_INSTALL`(`io_uring/openclose.c:278(io_install_fixed_fd_prep)`,`io_uring/openclose.c:308(io_install_fixed_fd)`)把 `req->file`(fixed)经 `receive_fd()`(`fs/file.c:1389(receive_fd)`:LSM 检查、`FD_PREPARE()` 分配 fd 号、`get_file()`、`fd_publish()`)装进普通 fd 表,`cqe.res` 为新 fd;默认 `O_CLOEXEC`,`IORING_FIXED_FD_NO_CLOEXEC`(`include/uapi/linux/io_uring.h:483(IORING_FIXED_FD_NO_CLOEXEC)`)关闭它;`REQ_F_CREDS` → `-EPERM`,因为 `receive_fd()` 用的是 `current_cred()`/`current->files`,不能与 personality 覆盖的 creds 混用。
5. **close 的两个安全阀。**`io_is_uring_fops(file)` 为真直接 `-EBADF`:不允许通过 io_uring 关闭另一个 io_uring 实例(`io_file_get_normal()` 对这类文件有 `io_req_track_inflight()` 的特殊处理,`io_uring/io_uring.c:1690(io_file_get_normal)`);文件有 `->flush`(tty、某些驱动)时,非阻塞上下文返回 `-EAGAIN` 交给 io-wq,因为 flush 可能睡眠。真正关闭用 `filp_close(file, current->files)`(`fs/open.c:1530(filp_close)`):`filp_flush()` + `fput_close()`(延迟 fput,worker 会在睡眠前跑完 task_work)。io-wq worker 与提交者共享 `files_struct`(05 篇:`create_io_thread` 用 `CLONE_FILES`),所以 `current->files` 就是提交者的 fd 表。fixed 关闭走 `io_close_fixed()` → `__io_close_fixed()`(`io_uring/openclose.c:203(__io_close_fixed)`)→ `io_fixed_fd_remove()`(`io_uring/filetable.c:129(io_fixed_fd_remove)`),锁由 `io_ring_submit_lock()`(`io_uring/io_uring.h:441(io_ring_submit_lock)`)按 `IO_URING_F_UNLOCKED` 决定是否真取 `uring_lock`。
6. **PIPE。**`io_pipe()`(`io_uring/openclose.c:429(io_pipe)`)先 `create_pipe_files(files, p->flags)`(`fs/pipe.c:1009(create_pipe_files)`)得到读端 `files[0]`、写端 `files[1]`(`O_NOTIFICATION_PIPE` 变成 watch_queue;两端都置 `FMODE_NOWAIT`),再按 `file_index` 选择 `io_pipe_fd()`(`io_uring/openclose.c:400(io_pipe_fd)`:先取两个 fd 号、`copy_to_user()` 成功后才 `fd_install()`,失败只 `put_unused_fd()`)或 `io_pipe_fixed()`(§4.4)。出错时 `io_pipe()` 直接返回负错而不是 `IOU_COMPLETE`,由核心 `io_queue_async()` 的 fail 分支完成;成功时 `cqe.res = 0`,fd 号/槽号在用户数组里。

### 3.2 路径/目录/属性类:统一的 FORCE_ASYNC 模板

fs.c 的五个 op、statx、truncate 与 xattr 共用一个三段式模板,以 RENAMEAT 为例:

```text
prep(提交上下文,持 uring_lock)                 issue(io-wq worker,可睡眠)              cleanup(io_clean_op,释放请求时)
io_renameat_prep():                            io_renameat():                        io_renameat_cleanup():
  buf_index/splice_fd_in 非零 → -EINVAL          WARN_ON_ONCE(NONBLOCK)                dismiss_delayed_filename(&oldpath)
  REQ_F_FIXED_FILE → -EBADF                       CLASS(filename_complete_delayed, old) dismiss_delayed_filename(&newpath)
  old_dfd=fd, addr→oldpath, addr2→newpath         CLASS(filename_complete_delayed, new) (指针已取走时为空操作)
  new_dfd=len, flags=rename_flags                 filename_renameat2(old_dfd, old, new_dfd, new, flags)
  delayed_getname(&oldpath) / delayed_getname(&newpath)
  REQ_F_NEED_CLEANUP | REQ_F_FORCE_ASYNC          req->flags &= ~REQ_F_NEED_CLEANUP
                                                  io_req_set_res();return IOU_COMPLETE
```

为什么走 io-wq 而不是内联:`REQ_F_FORCE_ASYNC` 让 `io_submit_sqe()` 直接走 `io_queue_sqe_fallback()`(`io_uring/io_uring.c:1759(io_queue_sqe_fallback)`),`io_prep_async_work()` 同时给它 `IO_WQ_WORK_CONCURRENT`(`io_uring/io_uring.c:372`),于是同一进程的多个 rename/unlink 可以并发执行而不被 hash 串行化。`io_wq_submit_work()`(`io_uring/io_uring.c:1575(io_wq_submit_work)`)以 `IO_URING_F_UNLOCKED | IO_URING_F_IOWQ` 调 `->issue()`;由于这些 op 没有 `pollin`/`pollout`,即便 SQE 带了 `IOSQE_ASYNC` 以外的东西也不会先试 poll。

路径名在 prep 期取、在 issue 的 `CLASS` 作用域内使用、在作用域结束时释放;issue 成功返回前清 `REQ_F_NEED_CLEANUP`,这样 `io_clean_op()`(`io_uring/io_uring.c:312(io_clean_op)`)不会再调 `cleanup`(即使调了也只是 `putname(NULL)`)。只有请求没有走到 issue(链接头失败、被取消、prep 之后的提交失败)才由冷表 `cleanup` 释放。`io_statx()` 没有清这个标志(`io_uring/statx.c:58`–`:60`),因此 STATX 总是在释放时多进一次 `io_statx_cleanup()`——行为等价,只是少了一个微优化。

这些 op 的 VFS 落点都是 fs/ 内部接口(`fs/internal.h:56(filename_rmdir)`–`:64` 一组 `filename_*()`),与对应系统调用共享实现,只是参数从 `const char __user *` 换成了预拷贝的 `struct filename *`:RENAMEAT → `filename_renameat2()`(`fs/namei.c:6252(filename_renameat2)`,内部 `filename_parentat()` 两次、`vfs_rename()`,处理 `RENAME_NOREPLACE`/`EXCHANGE`/`WHITEOUT`、NFS 委托与 `retry_estale`);UNLINKAT → `AT_REMOVEDIR` ? `filename_rmdir()`(`fs/namei.c:5538(filename_rmdir)`): `filename_unlinkat()`(`fs/namei.c:5682(filename_unlinkat)`);MKDIRAT → `filename_mkdirat()`(`fs/namei.c:5432(filename_mkdirat)`,mode 经 `mode_strip_umask()`);SYMLINKAT → `filename_symlinkat()`(`fs/namei.c:5806(filename_symlinkat)`,`from->name` 是链接文本,`to` 是新建路径);LINKAT → `filename_linkat()`(`fs/namei.c:5954(filename_linkat)`,`AT_EMPTY_PATH` 需 `CAP_DAC_READ_SEARCH` 或与 dfd 打开时的 creds 一致);STATX → `do_statx()`(`fs/stat.c:757(do_statx)`,`vfs_statx()` 后 `cp_statx()` 拷回用户);FTRUNCATE → `do_ftruncate()`(`fs/open.c:164(do_ftruncate)`,检查 `S_ISREG`、`FMODE_WRITE`、`IS_APPEND`、`O_LARGEFILE`,再在 `super_write` 保护下 `do_truncate()`)。返回值就是系统调用的返回值(0 或负 errno),直接进 `cqe.res`。`io_ftruncate_prep()`(`io_uring/truncate.c:23(io_ftruncate_prep)`)只读 `sqe->off` 作长度,没有私有资源所以也没有 cleanup。

### 3.3 xattr:名字在 prep 拷、值在 worker 拷、结果一次完成

xattr 的四个 op 没有"额外 CQE"或"两次完成":get 的 `cqe.res` 就是 `getxattr(2)` 的语义(`size == 0` 时返回属性长度,否则返回实际拷贝的字节数),set 成功为 0。它们的特殊之处在于把 `fs/xattr.c` 对用户内存的访问拆成了两段:

```text
prep(提交上下文)                                   issue(worker)                                cleanup
__io_getxattr_prep():                              io_fgetxattr(): file_getxattr(req->file, &ctx)   io_xattr_cleanup():
  kname = kmalloc_obj(struct xattr_name)            io_getxattr(): filename_getxattr(AT_FDCWD, name,  kfree(ctx.kname)
  import_xattr_name():拷名字(≤ 255 字节)                        LOOKUP_FOLLOW, &ctx)                 kvfree(ctx.kvalue)
  flags 须为 0                                        → do_getxattr():kvzalloc(size) → vfs_getxattr()   dismiss_delayed_filename(&filename)
__io_setxattr_prep():                                            → copy_to_user(ctx.value)              io_xattr_finish():
  setxattr_copy():拷名字 + vmemdup_user(cvalue, size)      io_fsetxattr()/io_setxattr():file_setxattr()    清 NEED_CLEANUP;调 cleanup;
  → ctx.kvalue 有了内核副本                                    /filename_setxattr() → vfs_setxattr()        io_req_set_res()
```

- **get 侧**不在 prep 拷任何值(`ix->ctx.kvalue = NULL`),值缓冲在 worker 里由 `do_getxattr()`(`fs/xattr.c:790(do_getxattr)`)按 `ctx.size` 临时分配并 `copy_to_user()` 回 `ctx.value`——此时在 io-wq 上下文,可以睡眠。`io_xattr_cleanup()` 对 `kvalue` 用 `kvfree()`,对 get 来说是对 NULL 的空操作。
- **set 侧**必须在 prep 把值拷进内核(`setxattr_copy()`(`fs/xattr.c:630(setxattr_copy)`):`XATTR_SIZE_MAX` 上限、`vmemdup_user()`),因为 worker 不应再信任 `sqe->addr2` 指向的内存在 prep 之后仍然有效(io_uring 的通用约定:issue 只碰显式的结果缓冲)。`ctx.flags` 只允许 `XATTR_CREATE`/`XATTR_REPLACE`,由 `setxattr_copy()` 校验。
- `io_xattr_finish()`(`io_uring/xattr.c:34(io_xattr_finish)`)在 issue 返回前就调 `io_xattr_cleanup()` 并清 `REQ_F_NEED_CLEANUP`——与 fs.c 不同,这里释放发生在 `IOU_COMPLETE` 之前而不是请求释放时,原因是 `kname`/`kvalue` 与路径名一样都属于"本次执行"的资源。cleanup 幂等:`kfree(NULL)`/`kvfree(NULL)` 合法,`putname(NULL)` 是空操作。
- fd 版(`FGETXATTR`/`FSETXATTR`)走 `file_getxattr()`/`file_setxattr()`(`fs/xattr.c:822(file_getxattr)`、`fs/xattr.c:666(file_setxattr)`),后者需要 `mnt_want_write_file()`;路径版走 `filename_getxattr()`/`filename_setxattr()`(`fs/xattr.c:828(filename_getxattr)`、`fs/xattr.c:678(filename_setxattr)`),总是 `AT_FDCWD` + `LOOKUP_FOLLOW`(见 §2.5)。POSIX ACL 名字被 `is_posix_acl_xattr()` 分流到 `do_get_acl()`/`do_set_acl()`。

### 3.4 uring_cmd:提交 → 驱动 → 完成的完整时序

```mermaid
sequenceDiagram
    autonumber
    participant U as 应用
    participant C as io_uring 核心
    participant D as 驱动(uring_cmd 回调)
    participant T as task_work(提交者任务, 持 uring_lock)
    U->>C: SQE(URING_CMD/URING_CMD128): cmd_op、uring_cmd_flags、cmd[] 载荷
    C->>C: io_init_req(): needs_file → io_file_get_fixed()/io_file_get_normal();128B op 需 SQE128 或 SQE_MIXED
    C->>C: io_uring_cmd_prep(): 校验 __pad1 与 uring_cmd_flags;读 cmd_op;分配 io_async_cmd;ioucmd->sqe = SQE
    C->>D: io_uring_cmd(): security_uring_cmd();issue_flags 追加 SQE128/CQE32/COMPAT/IOPOLL;调 ->uring_cmd(ioucmd, issue_flags)
    alt ret 为 0/正数/负错误:同步完成
        C->>C: io_req_uring_cleanup();io_req_set_res(ret);IOU_COMPLETE → io_req_complete_defer()
    else ret == -EAGAIN
        C->>C: 置 IORING_URING_CMD_REISSUE;io_queue_async(): io_req_sqe_copy() 把 SQE 拷到 ac->sqes
        C->>D: io_queue_iowq() → worker 以 IO_URING_F_UNLOCKED|IOWQ 再次调 ->uring_cmd()
    else ret == -EIOCBQUEUED(== IOU_ISSUE_SKIP_COMPLETE):驱动接管
        opt 驱动调 io_uring_cmd_mark_cancelable()
            D->>C: 置 CANCELABLE;hlist_add_head(&req->hash_node, &ctx->cancelable_uring_cmd)(uring_lock)
        end
        Note over D: 驱动异步执行(下发硬件命令 / 交给用户态服务进程 / 等 poll)
        D->>C: io_uring_cmd_done()/io_uring_cmd_done32() → __io_uring_cmd_done(ret, res2, issue_flags)
        C->>C: io_uring_cmd_del_cancelable();ret<0 则 req_set_fail();io_req_set_res();CQE32 时写 big_cqe.extra1
        alt REQ_F_IOPOLL
            C->>C: smp_store_release(&req->iopoll_completed, 1) → io_do_iopoll() 收割
        else issue_flags 含 IO_URING_F_COMPLETE_DEFER
            C->>C: io_req_complete_defer()
        else 其它上下文(未持 uring_lock)
            C->>T: io_req_task_work_add(io_req_task_complete)
            T->>C: io_req_complete_defer() → io_fill_cqe_req()
        end
        T-->>U: CQE(res;混合 CQ 上带 IORING_CQE_F_32 + big_cqe[0])
    end
    Note over C,D: 取消:io_uring_try_cancel_requests() → io_uring_try_cancel_uring_cmd():<br/>对每个 CANCELABLE 请求调 ->uring_cmd(cmd, IO_URING_F_CANCEL|COMPLETE_DEFER),驱动负责完成它
```

逐段说明:

- **prep 不拷载荷。**`io_uring_cmd_prep()` 只读 `sqe->cmd_op`、`sqe->uring_cmd_flags`、`sqe->__pad1`、`sqe->buf_index`,分配 `io_async_cmd`,并让 `ioucmd->sqe` 指向 SQ 环里的原 SQE;驱动在 `->uring_cmd()` 里通过 `ioucmd->sqe` 直接读 `cmd[]`(这就是 §2.4 说的 `io_uring_sqe_cmd()`)。`pdu[32]` 是另一回事:它是给驱动存放跨完成周期私有状态的内联空间,不是 SQE 载荷的副本。
- **SQE 何时被拷走。**只有当请求要离开"提交上下文"时:`io_req_sqe_copy()`(`io_uring/io_uring.c:1702(io_req_sqe_copy)`)调冷表 `sqe_copy`(`io_uring_cmd_sqe_copy()`,`io_uring/uring_cmd.c:231(io_uring_cmd_sqe_copy)`),按 `uring_sqe_size()`(`io_uring/uring_cmd.c:223(uring_sqe_size)`)拷 64 或 128 字节到 `ac->sqes`,并把 `ioucmd->sqe` 改指副本。三个触发点:成为链接成员、`-EAGAIN` 转 async、FORCE_ASYNC/失败的 fallback(04 篇 §4.8)。`REQ_F_SQE_COPIED` 保证只拷一次。
- **返回值三分支**(`io_uring/uring_cmd.c:275`–`:286`):`-EAGAIN` → 置 `IORING_URING_CMD_REISSUE` 并原样返回,核心 `io_queue_async()`(`io_uring/io_uring.c:1717(io_queue_async)`)先拷 SQE,再 `io_arm_poll_handler()`(`io_uring/poll.c:739(io_arm_poll_handler)`)——由于 URING_CMD 没有 `pollin`/`pollout` 必然 `IO_APOLL_ABORTED`,于是 `io_queue_iowq()`;worker 重新进入 `->uring_cmd()` 时能看到 `REISSUE` 位与 `IO_URING_F_IOWQ`,btrfs 用它判断是否复用上次分配的内存(`fs/btrfs/ioctl.c:4771`)。`-EIOCBQUEUED` 在数值上就是 `IOU_ISSUE_SKIP_COMPLETE`(`io_uring/io_uring.h:106(IOU_ISSUE_SKIP_COMPLETE)`),核心据此不投 CQE,若 `REQ_F_IOPOLL` 则 `io_iopoll_req_issued()`;其余返回值同步完成:先 `io_req_uring_cleanup()` 回收 async 数据,再 `io_req_set_res()`,返回 `IOU_COMPLETE`。
- **issue_flags 的追加位**(`io_uring/uring_cmd.c:257`–`:273`):`IO_URING_F_SQE128`(ring 是 `SQE128` 或 op 是 `URING_CMD128`;FUSE 据此拒绝 64 字节 SQE,`fs/fuse/dev_uring.c:1658`)、`IO_URING_F_CQE32`(`CQE32` 或 `CQE_MIXED`)、`IO_URING_F_COMPAT`(compat 进程,驱动要按 32 位布局解析 `sqe->cmd`)、`IO_URING_F_IOPOLL`(仅当 ring 是 `IOPOLL` 且驱动提供 `->uring_cmd_iopoll`,`include/linux/fs.h:1962(uring_cmd_iopoll)`;HYBRID_IOPOLL 还清 `REQ_F_IOPOLL_STATE` 并记 `iopoll_start`)。这些位与 `inline`/`iowq`/`unlock` 一起,是驱动判断"能否睡眠、SQE 多大、CQE 多大、谁收割"的全部依据。
- **安全与审计。**`security_uring_cmd()`(`security/security.c:5698(security_uring_cmd)`)是 LSM 钩子,SELinux 对它检查 `io_uring cmd` 权限(`security/selinux/hooks.c:7605(selinux_uring_cmd)`);URING_CMD 没有 `audit_skip`,所以 `__io_issue_sqe()` 还会做 `audit_uring_entry()/audit_uring_exit()`(`io_uring/io_uring.c:1473`)。creds:若 SQE 带 personality,`__io_issue_sqe()` 用 `override_creds()` 让驱动在提交者指定的 creds 下运行(creds 机制见 [../process/61-cred.md](../process/61-cred.md));`io_prep_async_work()` 给走 io-wq 的请求捕获 `get_current_cred()`。
- **完成 API 的三种上下文**(§4.9):IOPOLL 环只能置 `iopoll_completed`,由 `io_do_iopoll()` → `io_uring_classic_poll()`(`io_uring/rw.c:1240(io_uring_classic_poll)`)→ `->uring_cmd_iopoll()`(`io_uring/rw.c:1249(uring_cmd_iopoll)`)收割;带 `IO_URING_F_COMPLETE_DEFER`(提交上下文或 task_work 内,持 `uring_lock`)直接 `io_req_complete_defer()`;其它上下文(例如驱动的完成回调直接调用 `io_uring_cmd_done()`)挂 `io_req_task_complete` 的 task_work,由提交者任务在 `uring_lock` 下完成。NVMe 的选择是:IOPOLL 且在同 ring 的 `io_do_iopoll()` 内联完成,否则 `io_uring_cmd_do_in_task_lazy()`(`drivers/nvme/host/ioctl.c:447(nvme_uring_cmd_end_io)`),避免在中断上下文里直接完成。

### 3.5 uring_cmd 的取消:cancelable 链表

```text
取消入口:io_uring_try_cancel_requests(ctx, tctx, cancel_all)      io_uring/cancel.c:586(io_uring_try_cancel_uring_cmd)
  └─ 持 ctx->uring_lock,遍历 ctx->cancelable_uring_cmd(io_ring_ctx 字段,include/linux/io_uring_types.h:425)
       └─ (!cancel_all && req->tctx != tctx) → 跳过
          cmd->flags & IORING_URING_CMD_CANCELABLE → file->f_op->uring_cmd(cmd, IO_URING_F_CANCEL | IO_URING_F_COMPLETE_DEFER)
  └─ io_submit_flush_completions(ctx):驱动在 CANCEL 调用里完成的请求在这里投递
驱动:->uring_cmd() 看到 IO_URING_F_CANCEL → 自己的取消逻辑(NVMe:abort;FUSE:从队列摘除;ublk:置 ABORT)
      → io_uring_cmd_done(cmd, -EINTR/-ECANCELED/…, issue_flags)
      → __io_uring_cmd_done() → io_uring_cmd_del_cancelable():清 CANCELABLE,hlist_del_init(&req->hash_node)
```

规则(`io_uring/uring_cmd.c:94`–`:102` 的注释):驱动在 `->uring_cmd()` 里调 `io_uring_cmd_mark_cancelable()`(`io_uring/uring_cmd.c:103(io_uring_cmd_mark_cancelable)`)把请求挂进链表;之后核心调 `->uring_cmd()` 时带 `IO_URING_F_CANCEL`,核心保证此时命令**尚未完成**,但"取消与正常完成的竞争"由驱动负责(典型做法:完成路径与取消路径竞争同一个状态位)。`REQ_F_IOPOLL` 的请求不能标记:`req->hash_node` 与 `iopoll_node` 共用一个 union(`include/linux/io_uring_types.h:819`),且块层轮询请求无法取消。`io_ring_ctx` 里该字段的注释仍写着 `io_uring_cmd_insert_cancelable()`,是过期的名字。使用者:FUSE(`fs/fuse/dev_uring.c:614(io_uring_cmd_mark_cancelable)`)、ublk(`drivers/block/ublk_drv.c:3256(io_uring_cmd_mark_cancelable)`);NVMe 不标记。调用点只有 `io_uring_try_cancel_requests()`(进程退出/exec 时的 `io_uring_cancel_generic()`、ring 关闭等,14 篇);按 `user_data` 取消单个 uring_cmd 的 `IORING_OP_ASYNC_CANCEL` 不遍历这张链表,能否取消取决于驱动是否另行登记(归 14 篇)。

### 3.6 uring_cmd 的 fixed buffer 与 multishot

- **`IORING_URING_CMD_FIXED`**:prep 把 `sqe->buf_index` 读进 `req->buf_index`(`io_uring/uring_cmd.c:201`),驱动在 `->uring_cmd()` 里调 `io_uring_cmd_import_fixed()`(单段,`io_uring/uring_cmd.c:289(io_uring_cmd_import_fixed)`,直接 `io_import_reg_buf()`(`io_uring/rsrc.c:1281(io_import_reg_buf)`))或 `io_uring_cmd_import_fixed_vec()`(`io_uring/uring_cmd.c:303(io_uring_cmd_import_fixed_vec)`,多段 iovec 描述注册缓冲内的片段,§4.11)得到 `iov_iter`/bvec。与 `IORING_URING_CMD_MULTISHOT` 互斥(prep 期 `-EINVAL`),因为 provided buffer 本身可能就是注册缓冲(08 篇)。
- **`IORING_URING_CMD_MULTISHOT`** 必须与 `IOSQE_BUFFER_SELECT` 同设(`io_uring/uring_cmd.c:204`–`:206`),`req->buf_index` 此时是 buffer group。驱动侧的三个帮手:`io_uring_cmd_buffer_select()`(`io_uring/uring_cmd.c:363(io_uring_cmd_buffer_select)`)选缓冲区,`io_uring_mshot_cmd_post_cqe()`(`io_uring/uring_cmd.c:387(io_uring_mshot_cmd_post_cqe)`)用同一个 `io_br_sel` 投一条带 `IORING_CQE_F_MORE` 的 CQE,`io_cmd_poll_multishot()`(`io_uring/uring_cmd.c:332(io_cmd_poll_multishot)`)用 `io_arm_apoll()`(`io_uring/poll.c:713(io_arm_apoll)`)把命令挂到文件的 poll 上(§4.12)。`io_uring_cmd_post_mshot_cqe32()`(`io_uring/uring_cmd.c:348(io_uring_cmd_post_mshot_cqe32)`)是 32 字节 CQE 的版本,要求 `IO_URING_F_MULTISHOT`。`__io_uring_cmd_done()`/`__io_uring_cmd_do_in_task()` 对 `REQ_F_APOLL_MULTISHOT` 请求 `WARN_ON_ONCE` 并拒绝——multishot 命令只能通过 `io_uring_mshot_cmd_post_cqe()` 结束。buffer 选择与归还的内部机制归 [08-io-uring-kbuf.md](./08-io-uring-kbuf.md),poll 多发归 [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md)。

### 3.7 mock_file:一个用来"造边角"的测试桩

`io_uring/mock_file.c` 对外呈现为两层:`/dev/io_uring_mock`(`struct miscdevice`,`io_uring/mock_file.c:323`,名 `io_uring_mock`,`MISC_DYNAMIC_MINOR`)是**管理设备**,它的 `fops.uring_cmd = iou_mock_mgr_cmd`(`io_uring/mock_file.c:304(iou_mock_mgr_cmd)`)要求 `CAP_SYS_ADMIN`,只认两个 `cmd_op`:`IORING_MOCK_MGR_CMD_PROBE`(`io_probe_mock()`(`io_uring/mock_file.c:278(io_probe_mock)`,回填 `features = IORING_MOCK_FEAT_END`)和 `IORING_MOCK_MGR_CMD_CREATE`(`io_create_mock_file()`,§4.13)。后者按用户填的 `struct io_uring_mock_create`(`include/uapi/linux/io_uring/mock_file.h:26(io_uring_mock_create)`:文件大小 ≤ 1G、读写延迟 ≤ 1 s、`flags`、输出 `out_fd`)创建一个 anon inode 文件 `[io_uring_mock]`,并把 fd 号拷回用户;`add_taint(TAINT_TEST)` 给内核打上测试污点。

mock file 的行为由创建时的两个标志决定(`include/uapi/linux/io_uring/mock_file.h:21(IORING_MOCK_CREATE_F_SUPPORT_NOWAIT)`、`IORING_MOCK_CREATE_F_POLL`):

| 能力 | 实现 | 训练 io_uring 的哪条路径 |
| --- | --- | --- |
| 读返回全零、写丢弃(有大小上限) | `io_mock_read_iter()`/`io_mock_write_iter()`(`io_uring/mock_file.c:131(io_mock_read_iter)`、`io_uring/mock_file.c:146(io_mock_write_iter)`)用 `iov_iter_zero()`/`iov_iter_advance()` | 常规文件的 buffered read/write 内联完成路径(09 篇) |
| `rw_delay_ns` 非零时异步完成 | `io_mock_delay_rw()`(`io_uring/mock_file.c:113(io_mock_delay_rw)`)起一个 hrtimer 并返回 `-EIOCBQUEUED`;定时器到期 `io_mock_rw_timer_expired()`(`io_uring/mock_file.c:102(io_mock_rw_timer_expired)`)调 `kiocb->ki_complete` | `ki_complete` 回调式完成(短读/`-EAGAIN`/IOPOLL 收割),对应 `IORING_MOCK_FEAT_RW_ASYNC` |
| `SUPPORT_NOWAIT` | 给 `file->f_mode` 加 `FMODE_NOWAIT` | `REQ_F_SUPPORT_NOWAIT`、`RWF_NOWAIT`/`-EAGAIN` 的分流 |
| `POLL` | 换用 `io_mock_poll_fops`,`io_mock_poll()`(`io_uring/mock_file.c:168(io_mock_poll)`)永远报告 `EPOLLIN|EPOLLOUT` | armed poll(`-EAGAIN` → `io_arm_poll_handler()`)与 `io_file_can_poll()` 分支 |
| `IORING_MOCK_CMD_COPY_REGBUF` | `io_mock_cmd()`(`io_uring/mock_file.c:93(io_mock_cmd)`)→ `io_cmd_copy_regbuf()`(`io_uring/mock_file.c:65(io_cmd_copy_regbuf)`)→ `io_uring_cmd_import_fixed_vec()` + `io_copy_regbuf()`(`io_uring/mock_file.c:31(io_copy_regbuf)`)在注册缓冲与用户缓冲之间搬运 | `IORING_URING_CMD_FIXED` + 向量导入(§4.11),对应 `IORING_MOCK_FEAT_CMD_COPY` |

`io_cmd_copy_regbuf()` 的参数全在 SQE 里:`addr` 指向描述注册缓冲片段的 iovec 数组、`len` 为段数、`addr3` 为另一端的用户地址、`file_index` 为方向(`IORING_MOCK_COPY_FROM` 表示从注册缓冲拷出),`io_uring_cmd_import_fixed_vec()` 得到的 `iov_iter` 方向(`ITER_SOURCE`/`ITER_DEST`)决定 `io_copy_regbuf()` 是"iter → 用户"还是"用户 → iter",中间用一页的临时缓冲分块搬运。本树里没有任何 `Documentation/` 或 `tools/` 条目提到它,`init/Kconfig:1987` 的帮助文本说得很直白:"Enable mock files for io_uring subsystem testing. The ABI might still change"。`io_probe_mock()` 返回的 `features` 直接是 `IORING_MOCK_FEAT_END`(= 5),并不是逐位枚举各特性——是否有意如此,源码没有说明(推测:它只用于让用户态确认设备存在)。

### 3.8 与旧版本的差异

以下只列本树源码核实的事实,与 5.15/6.x 资料对照时以本树为准:

- 路径类 op 不再直接调 `getname()`/`putname()`,而是用 `struct delayed_filename` + `delayed_getname*()`/`CLASS(filename_complete_delayed, …)`;`io_openat2()` 调的是 `do_file_open()`(`fs/namei.c:5024(do_file_open)`),本树没有 `do_filp_open()`。
- `IORING_OP_URING_CMD128`、`IORING_SETUP_SQE128`/`SQE_MIXED`、`IORING_SETUP_CQE32`/`CQE_MIXED`、`IORING_CQE_F_32`(`include/uapi/linux/io_uring.h:544(IORING_CQE_F_32)`)与 `io_uring_cmd_done32()`(`include/linux/io_uring/cmd.h:211(io_uring_cmd_done32)`)存在:`io_uring_cmd()` 据 ctx/op 给驱动传 `IO_URING_F_SQE128`/`CQE32`,`__io_uring_cmd_done()` 在混合 CQ 上为 32 字节 CQE 置 `IORING_CQE_F_32`。
- `IORING_URING_CMD_MULTISHOT` 与 `io_uring_cmd_buffer_select()`/`io_uring_mshot_cmd_post_cqe()`/`io_cmd_poll_multishot()`/`io_uring_cmd_post_mshot_cqe32()` 存在;multishot 的 uring_cmd 用 `REQ_F_APOLL_MULTISHOT` + armed poll,与 `IORING_OP_READ_MULTISHOT` 同一套机制。
- `-EAGAIN` 时核心给 `cmd->flags` 置内核私有位 `IORING_URING_CMD_REISSUE`,btrfs 据此复用内存;`io_uring_cmd_import_fixed_vec()`(向量版)与单段的 `io_uring_cmd_import_fixed()` 并存。
- `IORING_OP_FIXED_FD_INSTALL`、`IORING_OP_PIPE`、`IORING_OP_FTRUNCATE` 是独立 opcode;open 的 `-EAGAIN` 重试通过 `putname_to_delayed()` 保留路径名。
- `struct io_async_cmd` 从 `ctx->cmd_cache` 分配,`io_req_uring_cleanup()` 在 `IO_URING_F_UNLOCKED` 下不回收(交给 `io_clean_op()`),`vec.nr > 256` 不缓存。
- 路径版 xattr 固定 `AT_FDCWD` + `LOOKUP_FOLLOW` 且不读 `sqe->fd`。

## 4. 关键代码走读

### 4.1 `io_uring/openclose.c:53(__io_openat_prep)` —— OPENAT/OPENAT2 的公共 prep

```c
static int __io_openat_prep(struct io_kiocb *req, const struct io_uring_sqe *sqe)
{
	struct io_open *open = io_kiocb_to_cmd(req, struct io_open);
	/* ... */
	if (unlikely(sqe->buf_index))
		return -EINVAL;
	if (unlikely(req->flags & REQ_F_FIXED_FILE))
		return -EBADF;
	if (!(open->how.flags & O_PATH) && force_o_largefile())
		open->how.flags |= O_LARGEFILE;
	open->dfd = READ_ONCE(sqe->fd);
	fname = u64_to_user_ptr(READ_ONCE(sqe->addr));
	if (open->how.flags & O_EMPTYPATH)
		uflags = AT_EMPTY_PATH;
	ret = delayed_getname_uflags(&open->filename, fname, uflags);
	if (unlikely(ret))
		return ret;
	req->flags |= REQ_F_NEED_CLEANUP;
	open->file_slot = READ_ONCE(sqe->file_index);
	if (open->file_slot && (open->how.flags & O_CLOEXEC))
		return -EINVAL;
	open->nofile = rlimit(RLIMIT_NOFILE);
	if (io_openat_force_async(open))
		req->flags |= REQ_F_FORCE_ASYNC;
	return 0;
}
```

输入:`open->how` 已由 `io_openat_prep()`(`io_uring/openclose.c:97(io_openat_prep)`,`build_open_how`)或 `io_openat2_prep()`(`io_uring/openclose.c:107(io_openat2_prep)`,`len < OPEN_HOW_SIZE_VER0 → -EINVAL`,否则 `copy_struct_from_user()` 后调本函数)填好;上下文:提交者,持 `uring_lock`。`REQ_F_FIXED_FILE` 被拒:打开操作没有"输入文件"。`force_o_largefile()`(`include/linux/fcntl.h:43`,32 位 off_t 架构下为假)与 `openat2(2)` 的处理相同。`file_slot` 非零(fixed)与 `O_CLOEXEC` 互斥——fixed file 不走 exec 关闭。`io_openat_force_async()`(`io_uring/openclose.c:42(io_openat_force_async)`)只看 `O_TRUNC | O_CREAT | __O_TMPFILE`:注释解释测 `__O_TMPFILE` 而不是 `O_TMPFILE`,因为后者包含 `O_DIRECTORY`。返回 0 或 `-EINVAL`/`-EBADF`/路径拷贝错误(`-EFAULT`/`-ENAMETOOLONG`/空路径 `-ENOENT`)。

### 4.2 `io_uring/openclose.c:126(io_openat2)` —— 实际打开、重试与安装

```c
	bool fixed = !!open->file_slot;
	CLASS(filename_complete_delayed, name)(&open->filename);
	/* ... build_open_flags(&open->how, &op) 失败则 goto err ... */
	nonblock_set = op.open_flag & O_NONBLOCK;
	resolve_nonblock = open->how.resolve & RESOLVE_CACHED;
	if (issue_flags & IO_URING_F_NONBLOCK) {
		WARN_ON_ONCE(io_openat_force_async(open));
		op.lookup_flags |= LOOKUP_CACHED;
		op.open_flag |= O_NONBLOCK;
	}
	if (!fixed) {
		ret = __get_unused_fd_flags(open->how.flags, open->nofile);
		if (ret < 0)
			goto err;
	}
	file = do_file_open(open->dfd, name, &op);
	if (IS_ERR(file)) {
		/* ... 非 fixed 时 put_unused_fd(ret) 归还刚占的 fd 号 ... */
		ret = PTR_ERR(file);
		/* only retry if RESOLVE_CACHED wasn't already set by application */
		if (ret == -EAGAIN && !resolve_nonblock &&
		    (issue_flags & IO_URING_F_NONBLOCK)) {
			ret = putname_to_delayed(&open->filename, no_free_ptr(name));
			if (likely(!ret))
				return -EAGAIN;
		}
		goto err;
	}
```

```c
	if ((issue_flags & IO_URING_F_NONBLOCK) && !nonblock_set)
		file->f_flags &= ~O_NONBLOCK;
	if (!fixed)
		fd_install(ret, file);
	else
		ret = io_fixed_fd_install(req, issue_flags, file, open->file_slot);
err:
	req->flags &= ~REQ_F_NEED_CLEANUP;
	if (ret < 0)
		req_set_fail(req);
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
}
```

`CLASS(...)` 在函数开头取得路径并补审计;`fixed = !!open->file_slot` 决定是否先占 fd。`-EAGAIN` 分支的三个条件:内核自己加了 `LOOKUP_CACHED`(`NONBLOCK`)、应用没有显式要求 `RESOLVE_CACHED`、路径成功存回请求;返回 `-EAGAIN` 让核心走 `io_queue_async()` → io-wq 重试,此时 `REQ_F_NEED_CLEANUP` 仍置位,若重试前被取消则 `io_open_cleanup()`(`io_uring/openclose.c:196(io_open_cleanup)`)释放路径。`O_NONBLOCK` 只是内核为了非阻塞打开临时加的,应用没要就清掉(`nonblock_set` 记录 `build_open_flags()` 之后 `op.open_flag` 里是否已有它)。普通路径 `fd_install()`(`fs/file.c:679(fd_install)`)把文件放进 `current->files`;fixed 路径 `io_fixed_fd_install()` 失败时自己 `fput()`,成功时 `ret` 为分配的槽号(`IORING_FILE_INDEX_ALLOC`)或 0。`err` 标签是所有路径的汇合点:`cqe.res` = fd 号 / 槽号 / 0 / 负错,返回 `IOU_COMPLETE`,由 `io_issue_sqe()` 调 `io_req_complete_defer()`(INLINE)或 `io_req_complete_post()`(IOWQ)。`io_openat()`(`io_uring/openclose.c:191(io_openat)`)只是转发到本函数。

### 4.3 `io_uring/openclose.c:239(io_close)` —— 普通关闭、fixed 关闭与 flush 回退

```c
	if (close->file_slot) {
		ret = io_close_fixed(req, issue_flags);
		goto err;
	}
	spin_lock(&files->file_lock);
	file = files_lookup_fd_locked(files, close->fd);
	if (!file || io_is_uring_fops(file)) {
		spin_unlock(&files->file_lock);
		goto err;
	}
	/* if the file has a flush method, be safe and punt to async */
	if (file->f_op->flush && (issue_flags & IO_URING_F_NONBLOCK)) {
		spin_unlock(&files->file_lock);
		return -EAGAIN;
	}
	file = file_close_fd_locked(files, close->fd);
	spin_unlock(&files->file_lock);
	if (!file)
		goto err;
	/* No ->flush() or already async, safely close from here */
	ret = filp_close(file, current->files);
err:
	if (ret < 0)
		req_set_fail(req);
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
}
```

fixed 分支:`io_close_fixed()`(`io_uring/openclose.c:215(io_close_fixed)`)→ `__io_close_fixed(ctx, issue_flags, file_slot - 1)`,在 `io_ring_submit_lock()` 下调 `io_fixed_fd_remove()`:找到节点则 `io_reset_rsrc_node()` 释放文件引用并清 bitmap,否则 `-EBADF`。普通分支先在 `files->file_lock` 下**只查不取**(`files_lookup_fd_locked()`,`include/linux/fdtable.h:88(files_lookup_fd_locked)`),因为需要先判断 flush 与 io_uring 文件;真正的摘除是 `file_close_fd_locked()`(`fs/file.c:714(file_close_fd_locked)`)。两次加锁之间 fd 可能被别的线程关掉,第二次返回 NULL 就按 `-EBADF` 完成。`io_close_prep()`(`io_uring/openclose.c:222(io_close_prep)`)要求 `off/addr/len/rw_flags/buf_index` 全零、非 fixed file、`fd` 与 `file_index` 不同时非零。返回 `-EAGAIN` 的情况不带 `IOU_COMPLETE`,由核心 `io_queue_async()` 转 io-wq;worker 里没有 `NONBLOCK`,直接 flush。

### 4.4 `io_uring/openclose.c:346(io_pipe_fixed)` —— PIPE 的 fixed 安装与回滚

```c
	if (p->flags & O_CLOEXEC)
		return -EINVAL;
	alloc_slot = slot == IORING_FILE_INDEX_ALLOC;
	io_ring_submit_lock(ctx, issue_flags);
	ret = __io_fixed_fd_install(ctx, files[0], slot);
	if (ret < 0)
		goto err;
	fds[0] = alloc_slot ? ret : slot - 1;
	files[0] = NULL;
	/* If a specific slot is given, next one will be used for the write side. */
	if (!alloc_slot)
		slot++;
	ret = __io_fixed_fd_install(ctx, files[1], slot);
	if (ret < 0)
		goto err;
	fds[1] = alloc_slot ? ret : slot - 1;
	files[1] = NULL;
	if (!copy_to_user(p->fds, fds, sizeof(fds))) {	/* 持锁拷回用户 */
		io_ring_submit_unlock(ctx, issue_flags);
		return 0;
	}
	ret = -EFAULT;
err:
	if (fds[0] != -1)
		io_fixed_fd_remove(ctx, fds[0]);
	if (fds[1] != -1)
		io_fixed_fd_remove(ctx, fds[1]);
	io_ring_submit_unlock(ctx, issue_flags);
	return ret;
}
```

fixed 模式:读端装 `slot`,写端装 `slot + 1`(或再 `ALLOC` 一个),回给用户的是 0 起的槽号数组;整段在 `uring_lock` 下进行,**包括 `copy_to_user`**——注释解释这样做是为了失败时两个槽位仍是刚装进去的内容,可以安全地 `io_fixed_fd_remove()` 回滚;安装成功后 `files[i] = NULL`,避免 `io_pipe()` 的错误路径再次 `fput()`。`io_pipe_prep()`(`io_uring/openclose.c:329(io_pipe_prep)`)要求 `fd/off/addr3` 为零、`pipe_flags` 只含 `O_CLOEXEC | O_NONBLOCK | O_DIRECT | O_NOTIFICATION_PIPE`;与 `O_CLOEXEC` 互斥是因为 fixed file 没有 close-on-exec 的概念。

### 4.5 `io_uring/fs.c:50(io_renameat_prep)` 与 `io_uring/fs.c:82(io_renameat)` —— 路径类 op 的模板

```c
	/* io_renameat_prep():两次取名,第二次失败要释放第一个 */
	err = delayed_getname(&ren->oldpath, oldf);
	if (unlikely(err))
		return err;
	err = delayed_getname(&ren->newpath, newf);
	if (unlikely(err)) {
		dismiss_delayed_filename(&ren->oldpath);
		return err;
	}
	req->flags |= REQ_F_NEED_CLEANUP;
	req->flags |= REQ_F_FORCE_ASYNC;
	return 0;
	/* io_renameat(): */
	CLASS(filename_complete_delayed, old)(&ren->oldpath);
	CLASS(filename_complete_delayed, new)(&ren->newpath);
	WARN_ON_ONCE(issue_flags & IO_URING_F_NONBLOCK);
	ret = filename_renameat2(ren->old_dfd, old, ren->new_dfd, new, ren->flags);
	req->flags &= ~REQ_F_NEED_CLEANUP;
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
```

`io_renameat_prep()` 开头校验 `buf_index`/`splice_fd_in` 为零、非 fixed file,并把 `fd/addr/addr2/len/rename_flags` 分别读成 `old_dfd/oldpath/newpath/new_dfd/flags`。两个路径中第二个失败时要手动释放第一个(此时 `REQ_F_NEED_CLEANUP` 还没置)。`io_renameat_cleanup()`(`io_uring/fs.c:99(io_renameat_cleanup)`)只 `dismiss` 两个名字。同文件其余 op 的差别只在字段与 VFS 落点:`io_unlinkat_prep()`(`io_uring/fs.c:107(io_unlinkat_prep)`)额外检查 `addr3`/`__pad2[0]` 并限制 `unlink_flags & ~AT_REMOVEDIR`;`io_symlinkat_prep()`(`io_uring/fs.c:206(io_symlinkat_prep)`)复用 `struct io_link`;`io_linkat_prep()`(`io_uring/fs.c:252(io_linkat_prep)`)用 `delayed_getname_uflags(&lnk->oldpath, oldf, lnk->flags)` 把 `AT_EMPTY_PATH` 传给旧路径;`io_statx_prep()`(`io_uring/statx.c:23(io_statx_prep)`)/`io_statx()`(`io_uring/statx.c:50(io_statx)`)与 `io_ftruncate_prep()`(`io_uring/truncate.c:23(io_ftruncate_prep)`)/`io_ftruncate()`(`io_uring/truncate.c:37(io_ftruncate)`)是同样的"校验 → 取名 → FORCE_ASYNC"与"WARN → VFS 调用 → 设结果"结构。

### 4.6 `io_uring/xattr.c:122(__io_setxattr_prep)` 与 `io_uring/xattr.c:34(io_xattr_finish)` —— xattr 的资源生命周期

```c
	/* __io_setxattr_prep():prep 期拷名字和值 */
	INIT_DELAYED_FILENAME(&ix->filename);
	name = u64_to_user_ptr(READ_ONCE(sqe->addr));
	ix->ctx.cvalue = u64_to_user_ptr(READ_ONCE(sqe->addr2));
	ix->ctx.kvalue = NULL;
	ix->ctx.size = READ_ONCE(sqe->len);
	ix->ctx.flags = READ_ONCE(sqe->xattr_flags);
	ix->ctx.kname = kmalloc_obj(*ix->ctx.kname);
	if (!ix->ctx.kname)
		return -ENOMEM;
	ret = setxattr_copy(name, &ix->ctx);
	if (ret) {
		kfree(ix->ctx.kname);
		return ret;
	}
	req->flags |= REQ_F_NEED_CLEANUP;
	req->flags |= REQ_F_FORCE_ASYNC;
	return 0;
	/* io_xattr_finish():四个 issue 函数的公共收尾 */
	req->flags &= ~REQ_F_NEED_CLEANUP;
	io_xattr_cleanup(req);
	io_req_set_res(req, ret, 0);
```

`setxattr_copy()` 在 prep 完成"名字 + 值"的拷贝与校验,失败时 prep 自己释放 `kname`(`REQ_F_NEED_CLEANUP` 尚未置位,`io_xattr_cleanup()` 不会被调)。外层 `io_setxattr_prep()`(`io_uring/xattr.c:151(io_setxattr_prep)`)先拒绝 `REQ_F_FIXED_FILE` 再取 `addr3` 路径;`io_fsetxattr_prep()`(`io_uring/xattr.c:169(io_fsetxattr_prep)`)直接返回。get 侧 `__io_getxattr_prep()`(`io_uring/xattr.c:42(__io_getxattr_prep)`)结构相同,只是用 `import_xattr_name()` 只拷名字(`-ERANGE` 表示 256 字节内无结束符)、`flags` 须为 0、`ctx.value` 保留用户指针;`io_fgetxattr()`(`io_uring/xattr.c:97(io_fgetxattr)`)/`io_getxattr()`(`io_uring/xattr.c:109(io_getxattr)`)、`io_fsetxattr()`(`io_uring/xattr.c:174(io_fsetxattr)`)/`io_setxattr()`(`io_uring/xattr.c:186(io_setxattr)`)都是"WARN → VFS 调用 → `io_xattr_finish()` → `IOU_COMPLETE`"。`io_xattr_cleanup()`(`io_uring/xattr.c:25(io_xattr_cleanup)`)释放 `kname`、`kvalue` 与路径名,可被重复调用。

### 4.7 `io_uring/uring_cmd.c:186(io_uring_cmd_prep)` —— 校验与 async 数据分配

```c
	if (sqe->__pad1)
		return -EINVAL;
	ioucmd->flags = READ_ONCE(sqe->uring_cmd_flags);
	if (ioucmd->flags & ~IORING_URING_CMD_MASK)
		return -EINVAL;
	if (ioucmd->flags & IORING_URING_CMD_FIXED) {
		if (ioucmd->flags & IORING_URING_CMD_MULTISHOT)
			return -EINVAL;
		req->buf_index = READ_ONCE(sqe->buf_index);
	}
	if (!!(ioucmd->flags & IORING_URING_CMD_MULTISHOT) !=
	    !!(req->flags & REQ_F_BUFFER_SELECT))
		return -EINVAL;
	ioucmd->cmd_op = READ_ONCE(sqe->cmd_op);
	ac = io_uring_alloc_async_data(&req->ctx->cmd_cache, req);
	if (!ac)
		return -ENOMEM;
	if (ac->vec.iovec)
		req->flags |= REQ_F_NEED_CLEANUP;
	ioucmd->sqe = sqe;
	return 0;
}
```

四条校验:`__pad1`(cmd_op 的高 32 位)为 0;`uring_cmd_flags` 只含 uapi 的两位;`FIXED` 与 `MULTISHOT` 互斥且 `FIXED` 时读 `buf_index`;`MULTISHOT` 与 `IOSQE_BUFFER_SELECT` 必须同进同出。`io_uring_alloc_async_data()`(`io_uring/io_uring.h:393(io_uring_alloc_async_data)`)从 `cmd_cache` 取对象并置 `REQ_F_ASYNC_DATA`——缓存对象在非 KASAN 下**不清零**(`io_alloc_cache_get()` 只在 KASAN 下清 `init_clear` 范围,`io_uring/alloc_cache.h:33(io_alloc_cache_get)`),上一条请求留下的 `vec.iovec` 可能仍在,所以 `ac->vec.iovec` 非空就先置 `REQ_F_NEED_CLEANUP`,保证本条请求不调 `io_prep_reg_iovec()` 也会在 `io_req_uring_cleanup()` 里释放它。

### 4.8 `io_uring/uring_cmd.c:243(io_uring_cmd)` —— 调驱动的 `->uring_cmd()`

```c
	if (!file->f_op->uring_cmd)
		return -EOPNOTSUPP;
	ret = security_uring_cmd(ioucmd);
	if (ret)
		return ret;
	if (ctx->flags & IORING_SETUP_SQE128 || req->opcode == IORING_OP_URING_CMD128)
		issue_flags |= IO_URING_F_SQE128;
	if (ctx->flags & (IORING_SETUP_CQE32 | IORING_SETUP_CQE_MIXED))
		issue_flags |= IO_URING_F_CQE32;
	if (io_is_compat(ctx))
		issue_flags |= IO_URING_F_COMPAT;
	if (ctx->flags & IORING_SETUP_IOPOLL && file->f_op->uring_cmd_iopoll) {
		req->flags |= REQ_F_IOPOLL;
		issue_flags |= IO_URING_F_IOPOLL;
		req->iopoll_completed = 0;
		/* HYBRID_IOPOLL:清 REQ_F_IOPOLL_STATE(只阻塞一次),记 iopoll_start */
	}
	ret = file->f_op->uring_cmd(ioucmd, issue_flags);
	if (ret == -EAGAIN) {
		ioucmd->flags |= IORING_URING_CMD_REISSUE;
		return ret;
	}
	if (ret == -EIOCBQUEUED)		/* == IOU_ISSUE_SKIP_COMPLETE */
		return ret;
	if (ret < 0)
		req_set_fail(req);
	io_req_uring_cleanup(req, issue_flags);
	io_req_set_res(req, ret, 0);
	return IOU_COMPLETE;
}
```

锁上下文:INLINE 时持 `uring_lock` 且不可睡眠(`IO_URING_F_NONBLOCK`);io-wq 时 `UNLOCKED|IOWQ`,驱动可睡眠。`-EOPNOTSUPP`/LSM 错误直接返回,请求以该错误完成(`io_queue_async()` 的 fail 分支)。返回值语义见 §3.4。同步完成分支先 `io_req_uring_cleanup()` 再设结果——若 cleanup 在 UNLOCKED 下被跳过,`io_clean_op()` 会在释放时兜底。

### 4.9 `io_uring/uring_cmd.c:152(__io_uring_cmd_done)` —— 驱动侧完成的唯一入口

```c
	struct io_kiocb *req = cmd_to_io_kiocb(ioucmd);
	if (WARN_ON_ONCE(req->flags & REQ_F_APOLL_MULTISHOT))
		return;
	io_uring_cmd_del_cancelable(ioucmd, issue_flags);
	if (ret < 0)
		req_set_fail(req);
	io_req_set_res(req, ret, 0);
	if (is_cqe32) {
		if (req->ctx->flags & IORING_SETUP_CQE_MIXED)
			req->cqe.flags |= IORING_CQE_F_32;
		io_req_set_cqe32_extra(req, res2, 0);
	}
	io_req_uring_cleanup(req, issue_flags);
	if (req->flags & REQ_F_IOPOLL) {
		/* order with io_do_iopoll() checking ->iopoll_completed */
		smp_store_release(&req->iopoll_completed, 1);
	} else if (issue_flags & IO_URING_F_COMPLETE_DEFER) {
		if (WARN_ON_ONCE(issue_flags & IO_URING_F_UNLOCKED))
			return;
		io_req_complete_defer(req);
	} else {
		req->io_task_work.func = io_req_task_complete;
		io_req_task_work_add(req);
	}
```

两个内联封装:`io_uring_cmd_done()`(`include/linux/io_uring/cmd.h:205(io_uring_cmd_done)`,16 字节 CQE,`res2 = 0`)和 `io_uring_cmd_done32()`(`include/linux/io_uring/cmd.h:211(io_uring_cmd_done32)`,把 `res2` 写进 `big_cqe.extra1`——`io_req_set_cqe32_extra()`(`io_uring/uring_cmd.c:141(io_req_set_cqe32_extra)`);`io_fill_cqe_req()`(`io_uring/io_uring.h:320(io_fill_cqe_req)`)在 `CQE32` 环或 `IORING_CQE_F_32` 置位时把两个 extra 拷进 CQE 的 `big_cqe[0..1]`)。注释要求"调用者只能回传核心给的 `issue_flags`":IOPOLL 分支假定在 `io_do_iopoll()` 的 `uring_lock` 下运行;`COMPLETE_DEFER` 分支要求持 `uring_lock` 且不能是 `UNLOCKED`;兜底分支用 task_work 把完成搬到提交者任务的 `uring_lock` 下(`io_req_task_complete()`(`io_uring/io_uring.c:1366(io_req_task_complete)`)就是 `io_req_complete_defer()`)。ublk/FUSE 在自己的提交路径里以 `IO_URING_F_UNLOCKED` 调 `io_uring_cmd_done()` 时走兜底分支,`io_req_uring_cleanup()` 被跳过,由 `io_clean_op()` 收尾。

### 4.10 `io_uring/uring_cmd.c:127(__io_uring_cmd_do_in_task)` 与 `io_uring/uring_cmd.c:26(io_req_uring_cleanup)` —— 搬回任务上下文与回收

```c
/* include/linux/io_uring/cmd.h */
#define IO_URING_CMD_TASK_WORK_ISSUE_FLAGS IO_URING_F_COMPLETE_DEFER
static inline void io_uring_cmd_do_in_task_lazy(struct io_uring_cmd *ioucmd,
			io_req_tw_func_t task_work_cb)
{
	__io_uring_cmd_do_in_task(ioucmd, task_work_cb, IOU_F_TWQ_LAZY_WAKE);
}
/* io_uring/uring_cmd.c */
void __io_uring_cmd_do_in_task(struct io_uring_cmd *ioucmd,
			io_req_tw_func_t task_work_cb, unsigned flags)
{
	struct io_kiocb *req = cmd_to_io_kiocb(ioucmd);
	if (WARN_ON_ONCE(req->flags & REQ_F_APOLL_MULTISHOT))
		return;
	req->io_task_work.func = task_work_cb;
	__io_req_task_work_add(req, flags);
}
```

```c
static void io_req_uring_cleanup(struct io_kiocb *req, unsigned int issue_flags)
{
	struct io_async_cmd *ac = req->async_data;
	if (issue_flags & IO_URING_F_UNLOCKED)
		return;		/* cmd_cache 受 uring_lock 保护,留给 io_clean_op() */
	io_alloc_cache_vec_kasan(&ac->vec);
	if (ac->vec.nr > IO_VEC_CACHE_SOFT_CAP)
		io_vec_free(&ac->vec);
	if (io_alloc_cache_put(&req->ctx->cmd_cache, ac)) {
		ioucmd->sqe = NULL;
		io_req_async_data_clear(req, REQ_F_NEED_CLEANUP);
	} else {
		io_vec_free(&ac->vec);
	}
}
void io_uring_cmd_sqe_copy(struct io_kiocb *req)
{
	if (WARN_ON_ONCE(ioucmd->sqe == ac->sqes))
		return;
	memcpy(ac->sqes, ioucmd->sqe, uring_sqe_size(req));
	ioucmd->sqe = ac->sqes;
}
```

驱动在不能持 `uring_lock` 的上下文(中断、自己的 kthread、io-wq worker)完成命令时,用 `io_uring_cmd_do_in_task_lazy()`(`include/linux/io_uring/cmd.h:179(io_uring_cmd_do_in_task_lazy)`)或 `io_uring_cmd_complete_in_task()`(`include/linux/io_uring/cmd.h:185(io_uring_cmd_complete_in_task)`,不带 lazy)把回调排到提交者的 task_work:`__io_req_task_work_add()`(`io_uring/tw.h:40(__io_req_task_work_add)`)在 `IORING_SETUP_DEFER_TASKRUN` 下走 `io_req_local_work_add()`,否则 `io_req_normal_work_add()` 并给任务发通知信号;task_work 运行时持 `uring_lock`,回调里再以 `IO_URING_CMD_TASK_WORK_ISSUE_FLAGS`(= `IO_URING_F_COMPLETE_DEFER`,`include/linux/io_uring/cmd.h:176(IO_URING_CMD_TASK_WORK_ISSUE_FLAGS)`)调 `io_uring_cmd_done()`,正好命中 `__io_uring_cmd_done()` 的 defer 分支——NVMe 的 `nvme_uring_task_cb()`(`drivers/nvme/host/ioctl.c:437(nvme_uring_task_cb)`)就是这样做的,驱动用 `io_uring_cmd_from_tw()`(`include/linux/io_uring/cmd.h:170(io_uring_cmd_from_tw)`)从 task_work 参数反查 `ioucmd`。`_lazy` 版本带 `IOU_F_TWQ_LAZY_WAKE`(15 篇),只适用于"不再产生额外 CQE"的请求。本树没有名为 `io_uring_cmd_do_in_task()` 或 `io_uring_cmd_complete()` 的内联。

`io_req_uring_cleanup()`:`UNLOCKED`(io-wq)上下文直接返回,把回收留给 `io_clean_op()` → 冷表 `cleanup`(`io_uring_cmd_cleanup()`(`io_uring/uring_cmd.c:46(io_uring_cmd_cleanup)`),以 `issue_flags = 0` 再调本函数)或在无 `NEED_CLEANUP` 时 `kfree(req->async_data)`。KASAN 下不缓存带 iovec 的对象(`io_alloc_cache_vec_kasan()`(`io_uring/rsrc.h:150(io_alloc_cache_vec_kasan)`)),`vec.nr` 超过 `IO_VEC_CACHE_SOFT_CAP`(256,`io_uring/rsrc.h:10(IO_VEC_CACHE_SOFT_CAP)`)的也不缓存。`io_alloc_cache_put()`(`io_uring/alloc_cache.h:21(io_alloc_cache_put)`)成功即通过 `io_req_async_data_clear()`(`io_uring/io_uring.h:414(io_req_async_data_clear)`)清 `REQ_F_ASYNC_DATA|NEED_CLEANUP`,失败则释放 `vec`、对象留给 `kfree`。ring 销毁时 `io_cmd_cache_free()`(`io_uring/uring_cmd.c:18(io_cmd_cache_free)`)释放缓存里每个对象的 `vec`。`io_uring_cmd_sqe_copy()`(`io_uring/uring_cmd.c:231(io_uring_cmd_sqe_copy)`)按 `uring_sqe_size()` 拷 64/128 字节并把 `ioucmd->sqe` 改指副本;`ioucmd->sqe = NULL` 防止悬空指针被驱动再次访问。

### 4.11 `io_uring/uring_cmd.c:103(io_uring_cmd_mark_cancelable)` 与 `io_uring/uring_cmd.c:303(io_uring_cmd_import_fixed_vec)` —— 登记可取消与取注册缓冲

```c
	/* io_uring_cmd_mark_cancelable():hash_node 与 iopoll_node 共用 union,IOPOLL 请求不可登记 */
	if (req->flags & REQ_F_IOPOLL)
		return;
	if (!(cmd->flags & IORING_URING_CMD_CANCELABLE)) {
		cmd->flags |= IORING_URING_CMD_CANCELABLE;
		io_ring_submit_lock(ctx, issue_flags);
		hlist_add_head(&req->hash_node, &ctx->cancelable_uring_cmd);
		io_ring_submit_unlock(ctx, issue_flags);
	}
	/* io_uring_cmd_import_fixed_vec():uvec 是用户指针,需在能访问用户内存的上下文调用 */
	if (WARN_ON_ONCE(!(ioucmd->flags & IORING_URING_CMD_FIXED)))
		return -EINVAL;
	ret = io_prep_reg_iovec(req, &ac->vec, uvec, uvec_segs);
	if (ret)
		return ret;
	return io_import_reg_vec(ddir, iter, req, &ac->vec, uvec_segs, issue_flags);
```

`mark_cancelable` 幂等(第二次直接返回),入链表要在 `uring_lock` 下——驱动可能在 INLINE(已持锁)或 io-wq(`UNLOCKED`)上下文调用,所以用 `io_ring_submit_lock()` 按位取锁;取消遍历 `io_uring_try_cancel_uring_cmd()`(`io_uring/uring_cmd.c:51(io_uring_try_cancel_uring_cmd)`)用 `_safe` 版本,因为驱动的 `->uring_cmd(IO_URING_F_CANCEL)` 通常会立即调 `io_uring_cmd_done()` → `io_uring_cmd_del_cancelable()`(`io_uring/uring_cmd.c:79(io_uring_cmd_del_cancelable)`)把节点摘掉;`IO_URING_F_COMPLETE_DEFER` 让驱动在持锁状态下完成,不必绕 task_work;遍历后 `io_submit_flush_completions(ctx)`。向量导入复用 09 篇 `READV_FIXED` 的两步:`io_prep_reg_iovec()`(`io_uring/rsrc.c:1755(io_prep_reg_iovec)`)把用户 iovec 数组拷进 `ac->vec`(需要时 `io_vec_realloc()` 并置 `REQ_F_NEED_CLEANUP`,并置 `REQ_F_IMPORT_BUFFER`),`io_import_reg_vec()`(`io_uring/rsrc.c:1687(io_import_reg_vec)`)再按 folio 切成 bvec 建 `iov_iter`;`issue_flags` 决定 `io_find_buf_node()`(`io_uring/rsrc.h:62(io_find_buf_node)`)查表时是否取 `uring_lock`。使用者:NVMe 的 `NVME_URING_CMD_IO_VEC`(`drivers/nvme/host/ioctl.c:532`)、mock_file 的 `IORING_MOCK_CMD_COPY_REGBUF`。

### 4.12 `io_uring/uring_cmd.c:332(io_cmd_poll_multishot)` 与 `io_uring/uring_cmd.c:387(io_uring_mshot_cmd_post_cqe)` —— multishot 的两个帮手

```c
	/* io_cmd_poll_multishot():首次调用才挂 poll,之后直接返回 */
	if (likely(req->flags & REQ_F_APOLL_MULTISHOT))
		return 0;
	req->flags |= REQ_F_APOLL_MULTISHOT;
	mask &= ~EPOLLONESHOT;
	ret = io_arm_apoll(req, issue_flags, mask);
	return ret == IO_APOLL_OK ? -EIOCBQUEUED : -ECANCELED;
	/* io_uring_mshot_cmd_post_cqe():sel 来自 io_uring_cmd_buffer_select() */
	if (!(ioucmd->flags & IORING_URING_CMD_MULTISHOT))
		return true;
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

`io_cmd_poll_multishot()`:首次调用时置 `REQ_F_APOLL_MULTISHOT`、去掉 `ONESHOT` 并 `io_arm_apoll()`;驱动拿到 `-EIOCBQUEUED` 原样返回即可,之后每次 poll 事件由 `io_poll_task_func()` 重新调 `->uring_cmd()`(带 `IO_URING_F_MULTISHOT`,13 篇)。`io_uring_mshot_cmd_post_cqe()`:驱动先 `io_uring_cmd_buffer_select()` 得到 `sel`(`sel->val` 是缓冲区大小,`sel->buf_list` 是所属 buffer group 的链表),往里写完后由本函数用 `sel->val` 作为"消费了多少字节"去 `io_put_kbuf()` 归还缓冲,并通过 `io_req_post_cqe()`(`io_uring/io_uring.c:928(io_req_post_cqe)`)投一条 `IORING_CQE_F_MORE` 的 CQE(要求 task_work 上下文 + `uring_lock`);投递成功返回 false(请求继续 armed),否则回收缓冲、设置最终结果并返回 true——驱动据此结束请求;注释强调必须在同一个 uring_cmd 提交上下文里用同一个 `sel` 完成提交(08 篇 §4.14)。本树中 ublk 的 `UBLK_U_IO_FETCH_IO_CMDS` 是典型用户(`drivers/block/ublk_drv.c:3256` 一带,`Documentation/block/ublk.rst:436(uring_cmd)`)。

### 4.13 `io_uring/mock_file.c:210(io_create_mock_file)` —— 用 uring_cmd 造一个 mock file

```c
	add_taint(TAINT_TEST, LOCKDEP_STILL_OK);	/* "It's a testing only driver" */
	uarg = u64_to_user_ptr(READ_ONCE(sqe->addr));
	uarg_size = READ_ONCE(sqe->len);
	/* ... 校验 ioprio/__pad1/addr3/file_index 为零、uarg_size == sizeof(mc)、__resv 全零 ... */
	if (mc.flags & ~IO_VALID_CREATE_FLAGS)
		return -EINVAL;
	if (mc.file_size > SZ_1G)
		return -EINVAL;
	if (mc.rw_delay_ns > NSEC_PER_SEC)
		return -EINVAL;
	mf = kzalloc_obj(*mf, GFP_KERNEL_ACCOUNT);
	init_waitqueue_head(&mf->poll_wq);
	mf->size = mc.file_size;
	mf->rw_delay_ns = mc.rw_delay_ns;
	if (mc.flags & IORING_MOCK_CREATE_F_POLL) {
		fops = &io_mock_poll_fops;
		mf->pollable = true;
	}
	FD_PREPARE(fdf, O_RDWR | O_CLOEXEC,
		   anon_inode_create_getfile("[io_uring_mock]", fops, mf,
					     O_RDWR | O_CLOEXEC, NULL));
	/* ... 设 f_mode(FMODE_NOWAIT 可选),mc.out_fd = fd_prepare_fd(fdf),copy_to_user 后 fd_publish() ... */
```

`mc` 是 `struct io_uring_mock_create`,从 `sqe->addr` 拷入,校验后把 `out_fd` 拷回同一块内存。`FD_PREPARE()` + `anon_inode_create_getfile()` 先创建 `struct file` 并预留 fd 号,`copy_to_user()` 成功后才 `fd_publish()`——失败时 `__free(kfree)` 清理守卫与 `FD_PREPARE` 的析构会释放 `mf` 和文件。mock file 的 `release`(`io_mock_release()`(`io_uring/mock_file.c:180(io_mock_release)`)释放 `mf`;读写在 §3.7 的表里。管理设备本身只有 `uring_cmd` 一个操作(`iou_mock_dev_fops`,`io_uring/mock_file.c:318`),没有 read/write/ioctl——它只是 uring_cmd 的入口。

## 5. 配置与开关

| 项 | 位置 | 作用 |
| --- | --- | --- |
| `CONFIG_IO_URING` | `init/Kconfig:1965`(`default y`,`select IO_WQ`) | 整个 io_uring;`io_uring/Makefile:9`–`:17` 把 `openclose.o`、`fs.o`、`statx.o`、`truncate.o`、`xattr.o`、`uring_cmd.o`、`filetable.o` 都挂在它下面 |
| `CONFIG_IO_URING_MOCK_FILE` | `init/Kconfig:1987`(tristate,`if EXPERT`,`default n`,`depends on IO_URING`;"ABI might still change") | `io_uring/Makefile:24` 编入 `mock_file.o`,提供 `/dev/io_uring_mock` 与 `IORING_MOCK_*` 命令 |
| `CONFIG_HARDENED_USERCOPY` | `security/Kconfig.hardening:221` | 让未标注区域的 `copy_from_user()` 被拒绝;io_uring 用 `useroffset/usersize` 标注 `io_kiocb.cmd.data` 以允许 `io_openat2_prep()` 直接拷入(§2.2) |
| `CONFIG_SECURITY` | `security/security.c:5698(security_uring_cmd)` 的 `call_int_hook` | `->uring_cmd()` 前的 LSM 检查;SELinux 实现 `selinux_uring_cmd` |
| `CONFIG_AUDITSYSCALL` | `include/linux/audit.h:361(audit_uring_entry)` | `audit_uring_entry()/exit()` 对非 `audit_skip` 的 op(含 URING_CMD、OPENAT、CLOSE)生效;路径名审计由 `complete_getname()` 在 issue 时完成 |
| `CONFIG_COMPAT` | `io_is_compat(ctx)` → `IO_URING_F_COMPAT` | 驱动按 32 位布局解析 `sqe->cmd`(NVMe 的 `COMPAT_FOR_U64_ALIGNMENT`) |
| `CONFIG_KASAN` | `io_alloc_cache_vec_kasan()` | `io_req_uring_cleanup()` 不缓存带 iovec 的 `io_async_cmd`;alloc cache 复用时清零 `init_clear` 范围 |
| `CONFIG_ARCH_32BIT_OFF_T` | `include/linux/fcntl.h:43(force_o_largefile)` | 决定 open 是否自动补 `O_LARGEFILE` |
| `CONFIG_BLK_DEV_NVME` / `NVME_CORE` | `drivers/nvme/host/Kconfig:5(BLK_DEV_NVME)` | NVMe 字符设备的 `->uring_cmd`/`->uring_cmd_iopoll`(`nvme_ns_chr_uring_cmd`,`drivers/nvme/host/ioctl.c:709(nvme_ns_chr_uring_cmd)`;`nvme_dev_uring_cmd`,`drivers/nvme/host/ioctl.c:820(nvme_dev_uring_cmd)`),需要 `CAP_SYS_ADMIN` |
| `CONFIG_FUSE_IO_URING` | `fs/fuse/Kconfig:68(FUSE_IO_URING)` | 编入 `fs/fuse/dev_uring.o`,`fuse_dev_fops.uring_cmd = fuse_uring_cmd`(`fs/fuse/dev.c:2429(fuse_uring_cmd)`、`fs/fuse/dev_uring.c:1645(fuse_uring_cmd)`),要求 128 字节 SQE |
| `CONFIG_BLK_DEV_UBLK` | `drivers/block/Kconfig:328(BLK_DEV_UBLK)` | `select IO_URING`;控制设备 `ublk_ctl_fops.uring_cmd`(`drivers/block/ublk_drv.c:6022(ublk_ctrl_uring_cmd)`)与队列设备 `ublk_ch_fops.uring_cmd`(`drivers/block/ublk_drv.c:4267(ublk_ch_uring_cmd)`),支持 multishot + provided buffer 与 cancelable |
| `CONFIG_NET` | `io_uring/Makefile:24`(`cmd_net.o`) | socket 文件的 `->uring_cmd`(`net/socket.c:166(io_uring_cmd_sock)` → `io_uring/cmd_net.c:180(io_uring_cmd_sock)`),归 11 篇 |

运行期开关:`IORING_SETUP_SQE128`/`SQE_MIXED`(128 字节 SQE 与 `URING_CMD128`/`NOP128`)、`IORING_SETUP_CQE32`/`CQE_MIXED`(32 字节 CQE,`IORING_CQE_F_32`)、`IORING_SETUP_IOPOLL` + `->uring_cmd_iopoll`(驱动轮询完成,`REQ_F_IOPOLL`)、`IORING_SETUP_HYBRID_IOPOLL`(先睡再轮询,`iopoll_start`)、`IORING_SETUP_DEFER_TASKRUN`(task_work 只在提交者上下文跑,影响 `__io_uring_cmd_do_in_task()` 的投递方式)。SQE 级:`IOSQE_FIXED_FILE`(路径类 op 拒绝;URING_CMD/FIXED_FD_INSTALL/FTRUNCATE/fd 版 xattr 从 fixed 表取文件)、`IOSQE_ASYNC`(`REQ_F_FORCE_ASYNC`)、`IOSQE_BUFFER_SELECT`(URING_CMD 须与 `IORING_URING_CMD_MULTISHOT` 同设)、`IOSQE_IO_LINK`(触发 `sqe_copy`)、`sqe->personality`(`REQ_F_CREDS`;FIXED_FD_INSTALL 拒绝)。tracepoint(`include/trace/events/io_uring.h`):`io_uring_file_get`(`:108`,普通 fd 取文件时)、`io_uring_submit_req`、`io_uring_complete`、`io_uring_req_failed`(prep 失败)、`io_uring_poll_arm`(`:408`,uring_cmd multishot 挂 poll)。

## 6. 与其他模块的交互

- **上游**:SQE 由 `io_submit_sqes()` → `io_init_req()`(`io_uring/io_uring.c:1805(io_init_req)`)读入,查表 [04-io-uring-opdef.md](./04-io-uring-opdef.md);`io_queue_sqe()`(`io_uring/io_uring.c:1742(io_queue_sqe)`)以 `NONBLOCK|COMPLETE_DEFER|INLINE` 调 `->issue()`,`-EAGAIN` 经 `io_queue_async()` 转 armed poll 或 io-wq;`REQ_F_FORCE_ASYNC` 的请求经 `io_queue_sqe_fallback()` 直接 `io_queue_iowq()`(`io_uring/io_uring.c:437(io_queue_iowq)`)。io-wq 的 bound/unbound/hash 规则见 [05-io-uring-io-wq.md](./05-io-uring-io-wq.md);请求生命周期、链接、`io_clean_op()` 见 [03-io-uring-request.md](./03-io-uring-request.md)。
- **VFS**:路径解析(`path_openat()`、`filename_parentat()`/`filename_create()`、`LOOKUP_*`)见 [../vfs/32-vfs-namei.md](../vfs/32-vfs-namei.md);`struct file`、fd 表(`fd_install()`、`file_close_fd_locked()`、`filp_close()`)、`do_sys_openat2()` 见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md);inode 属性、`vfs_getxattr()`/`vfs_statx()`/`do_truncate()` 见 [../vfs/15-vfs-inode.md](../vfs/15-vfs-inode.md)。本篇 op 调用的 `filename_*()`/`do_file_open()`/`file_*xattr()`/`create_pipe_files()` 都是与系统调用共用的 fs/ 内部接口。
- **pipe**:`IORING_OP_PIPE` 复用 `create_pipe_files()`(含 `O_NOTIFICATION_PIPE` 的 watch_queue 初始化),pipe 内部结构见 [../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md);io_uring 侧的 splice/tee 归 [09-io-uring-rw.md](./09-io-uring-rw.md)。
- **fixed file 表**:`io_fixed_fd_install()`/`__io_fixed_fd_install()`/`io_fixed_fd_remove()`(`io_uring/filetable.c`)操作 `ctx->file_table`,节点与延迟释放归 [07-io-uring-rsrc.md](./07-io-uring-rsrc.md);fixed buffer 的 `io_import_reg_buf()`/`io_import_reg_vec()` 见 07 篇与 [09-io-uring-rw.md](./09-io-uring-rw.md)。
- **完成与 task_work**:`io_req_complete_defer()`/`__io_submit_flush_completions()`、`IOU_F_TWQ_LAZY_WAKE` 见 [15-io-uring-task-work.md](./15-io-uring-task-work.md);CQE 填充、32 字节 CQE 与溢出见 [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md);IOPOLL 收割(`io_do_iopoll()` → `->uring_cmd_iopoll()`)与 SQPOLL 见 [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md)、[09-io-uring-rw.md](./09-io-uring-rw.md)。
- **取消**:`io_uring_try_cancel_uring_cmd()` 的调用者 `io_uring_try_cancel_requests()` 与 `io_uring_cancel_generic()` 见 [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md)。
- **creds/LSM/audit**:personality 与 `override_creds()` 见 [../process/61-cred.md](../process/61-cred.md);`security_uring_cmd()` 钩子、`audit_uring_entry()` 与系统调用路径的对比见 [../syscall/10-syscall.md](../syscall/10-syscall.md)。
- **uring_cmd 的使用者**:NVMe(`drivers/nvme/host/ioctl.c`:`nvme_ns_uring_cmd()`/`nvme_dev_uring_cmd()`,`pdu` 存 `request *`/`bio`,用 `io_uring_sqe128_cmd()` 读 `struct nvme_uring_cmd`,`io_uring_cmd_import_fixed_vec()` 支持向量载荷,完成经 `nvme_uring_cmd_end_io()` → `io_uring_cmd_done32()`(同 ring 的 IOPOLL 内联)或 task_work);FUSE(`fs/fuse/dev_uring.c` 的 `fuse_uring_cmd()`,把 FUSE 请求通过 128 字节 SQE 交给服务进程,`io_uring_cmd_mark_cancelable()`,见 [../fs/11-fs-fuse.md](../fs/11-fs-fuse.md) 与 `Documentation/filesystems/fuse/fuse-io-uring.rst`);ublk(`drivers/block/ublk_drv.c` 的 `ublk_ctrl_uring_cmd()`/`ublk_ch_uring_cmd()`,用户态块设备的服务端用 multishot uring_cmd 领取 I/O,见 [../block/01-block-bdev.md](../block/01-block-bdev.md) 与 `Documentation/block/ublk.rst`);socket(`io_uring/cmd_net.c`,归 [11-io-uring-net.md](./11-io-uring-net.md));另有 btrfs 编码读(`fs/btrfs/file.c:3841(btrfs_uring_cmd)`,用 `IORING_URING_CMD_REISSUE`)与 `/dev/null` 等字符设备的空实现(`drivers/char/mem.c:654(uring_cmd_null)`)。块层的 `bio`/`request` 生命周期归 [../block/02-block-bio.md](../block/02-block-bio.md)、[../block/03-block-blk-mq.md](../block/03-block-blk-mq.md)。
- **BPF filter**:`io_openat_bpf_populate()`(`io_uring/openclose.c:88(io_openat_bpf_populate)`)把 `open->how` 的 `flags/mode/resolve` 填进 `io_uring_bpf_ctx.open`(`include/uapi/linux/io_uring/bpf_filter.h:25(open)`),由 `io_uring_populate_bpf_ctx()`(`io_uring/bpf_filter.c:26(io_uring_populate_bpf_ctx)`)在 prep 之后、issue 之前调用,允许 cBPF 过滤器按打开参数拒绝请求;细节归 [16-io-uring-bpf.md](./16-io-uring-bpf.md)。
- **总览**:[00-io-uring-overview.md](./00-io-uring-overview.md)、[../fs/00-fs-overview.md](../fs/00-fs-overview.md)。

### 6.1 本系列文档索引

| 序号 | 文档 | 主题 |
| --- | --- | --- |
| 00 | [00-io-uring-overview.md](./00-io-uring-overview.md) | 整体架构 |
| 01 | [01-io-uring-setup.md](./01-io-uring-setup.md) | ring 创建/mmap/销毁 |
| 02 | [02-io-uring-sq-cq.md](./02-io-uring-sq-cq.md) | SQ/CQ 环与提交完成主干 |
| 03 | [03-io-uring-request.md](./03-io-uring-request.md) | 请求生命周期与链接 |
| 04 | [04-io-uring-opdef.md](./04-io-uring-opdef.md) | 操作码定义表 |
| 05 | [05-io-uring-io-wq.md](./05-io-uring-io-wq.md) | io-wq 工作线程池 |
| 06 | [06-io-uring-sqpoll-napi.md](./06-io-uring-sqpoll-napi.md) | SQPOLL 与 NAPI 忙轮询 |
| 07 | [07-io-uring-rsrc.md](./07-io-uring-rsrc.md) | 注册资源:fixed buffers/files |
| 08 | [08-io-uring-kbuf.md](./08-io-uring-kbuf.md) | provided buffers 与 pbuf ring |
| 09 | [09-io-uring-rw.md](./09-io-uring-rw.md) | 文件读写/splice/fsync/advise |
| 10 | [10-io-uring-fs-ops.md](./10-io-uring-fs-ops.md) | open/close/文件系统元数据操作/uring_cmd(本篇) |
| 11 | [11-io-uring-net.md](./11-io-uring-net.md) | 网络操作与 zerocopy 发送通知 |
| 12 | [12-io-uring-zcrx.md](./12-io-uring-zcrx.md) | 零拷贝接收 |
| 13 | [13-io-uring-poll-timeout.md](./13-io-uring-poll-timeout.md) | poll/epoll/timeout/eventfd/clock |
| 14 | [14-io-uring-cancel-wait.md](./14-io-uring-cancel-wait.md) | cancel/waitid/futex/msg_ring |
| 15 | [15-io-uring-task-work.md](./15-io-uring-task-work.md) | 任务上下文与 task_work |
| 16 | [16-io-uring-bpf.md](./16-io-uring-bpf.md) | BPF filter/struct_ops/loop |
| 17 | [17-io-uring-misc.md](./17-io-uring-misc.md) | register 总览/fdinfo/alloc_cache/query |

## 7. 参考资料

- `Documentation/filesystems/vfs.rst:1041(uring_cmd)`:`struct file_operations` 的 `->uring_cmd`/`->uring_cmd_iopoll` 成员声明(本树没有 io_uring 核心的专门文档,也没有 openat2/statx/xattr 的 user API 文档)。
- `Documentation/block/ublk.rst:436(uring_cmd)` 一带:ublk 服务端如何用 uring_cmd 消费请求与注册缓冲("Zero copy"/"Usage Requirements" 小节)。
- `Documentation/filesystems/fuse/fuse-io-uring.rst` 与 `Documentation/filesystems/fuse/uapi/fuse-uapi-io-uring.rst`:基于 `IORING_OP_URING_CMD` 的 FUSE 通信设计与 uAPI。
- `Documentation/filesystems/splice.rst`、`Documentation/filesystems/locking.rst`:pipe 与 `file_operations` 的锁约定;`Documentation/admin-guide/sysctl/kernel.rst`(`io_uring_disabled`)。
- 源码注释:`include/uapi/linux/io_uring.h` 中 `io_uring_sqe` 各字段 union 的注释、`IORING_FILE_INDEX_ALLOC`、`IORING_URING_CMD_*`、`IORING_SETUP_SQE128/CQE32/CQE_MIXED/SQE_MIXED`、`IORING_CQE_F_32`、`IORING_FIXED_FD_NO_CLOEXEC`;`include/linux/io_uring/cmd.h` 关于 `issue_flags` 不可硬编码的注释;`io_uring/uring_cmd.c:94` 关于取消竞争的责任划分;`include/uapi/linux/io_uring/mock_file.h` 的 `IORING_MOCK_*` 定义。
- 外部手册页:`io_uring_enter(2)`、`io_uring_setup(2)`、`io_uring_register(2)`(liburing 项目),与本文对照时以本树源码为准。
- 对比阅读:[../vfs/32-vfs-namei.md](../vfs/32-vfs-namei.md)(`getname()`/路径解析/`LOOKUP_*`)、[../vfs/17-vfs-file.md](../vfs/17-vfs-file.md)(`open(2)`/`close(2)`/fd 表)、[../vfs/15-vfs-inode.md](../vfs/15-vfs-inode.md)(属性与 xattr)、[../fs/02-fs-pipe-splice.md](../fs/02-fs-pipe-splice.md)(pipe)、[../fs/11-fs-fuse.md](../fs/11-fs-fuse.md)(FUSE over io_uring)、[../block/03-block-blk-mq.md](../block/03-block-blk-mq.md)(NVMe/ublk 下层)、[../process/61-cred.md](../process/61-cred.md)(creds)。
