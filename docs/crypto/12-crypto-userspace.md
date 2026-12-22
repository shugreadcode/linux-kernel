# 12 用户态接口与控制面:`af_alg.c`、`proc.c`、四个 `algif_*.c`、`crypto_user.c` 与 `tcrypt.c`

> **对应源码**:`crypto/af_alg.c`、`crypto/proc.c`、`crypto/algif_hash.c`、`crypto/algif_skcipher.c`、`crypto/algif_aead.c`、`crypto/algif_rng.c`、`crypto/crypto_user.c`、`crypto/tcrypt.c`、`include/crypto/if_alg.h`、`include/uapi/linux/if_alg.h`、`include/uapi/linux/cryptouser.h`、`crypto/internal.h`、`crypto/tcrypt.h`、`crypto/api.c`、`crypto/algapi.c`、`crypto/testmgr.c`、`crypto/scatterwalk.c`、`crypto/Kconfig`、`crypto/Makefile`、`include/linux/crypto.h`、`include/linux/scatterlist.h`、`include/net/sock.h`、`include/net/netlink.h`、`net/core/sock.c`、`net/socket.c`、`net/netlink/af_netlink.c`、`net/core/net_namespace.c`、`kernel/sysctl.c`、`fs/proc/proc_sysctl.c`、`fs/proc/generic.c`、`fs/seq_file.c`、`include/linux/sysctl.h`、`include/linux/string_choices.h`、`include/linux/fips.h`、`include/linux/module.h`、`include/linux/compiler-context-analysis.h`、`include/linux/uio.h`、`lib/iov_iter.c`、`kernel/module/kmod.c`、`Documentation/crypto/userspace-if.rst`、`Documentation/crypto/api-intro.rst`、`Documentation/admin-guide/sysctl/crypto.rst`
> **内核版本**:v7.3.9
> **范围说明**:§1–§7 逐函数覆盖 `AF_ALG` 公共底座 `crypto/af_alg.c`(1316 行)与 `/proc/crypto` 的 `crypto/proc.c`(103 行);§8–§11 覆盖四种类型的实现 `crypto/algif_hash.c`(494 行)/`algif_skcipher.c`(441 行)/`algif_aead.c`(460 行)/`algif_rng.c`(348 行);§12 覆盖 Netlink 配置面 `crypto/crypto_user.c`(503 行);§13 覆盖基准测试模块 `crypto/tcrypt.c`(2874 行)。§1.4 与 §6 先给出这些文件与 `af_alg.c`/`proc.c` 之间的接口总览,各章再逐一展开;[00-crypto-overview.md](./00-crypto-overview.md) 的索引对第 12 篇的定义与此一致。

## 1. 概述

Linux 内核把同一套 Crypto API 通过 `AF_ALG`(`PF_ALG == 38`,`include/linux/socket.h:244`、`:301`)协议族暴露给用户态。这个接口在 v7.3.9 中已被官方标记为 **deprecated**:`crypto/Kconfig:1243` 的菜单标题是 "Userspace interface (deprecated)",`Documentation/crypto/userspace-if.rst:13`–`:26` 直言它"不安全、被认为是个错误、只为向后兼容而保留",并从 v7.3 起默认只放行一张受限的算法白名单。本篇覆盖这个接口在内核侧的两个文件:

- **`crypto/af_alg.c`(1316 行,`MODULE_DESCRIPTION("Crypto userspace interface")`,`:1314`)**:`AF_ALG` 协议族的**公共底座**。它自己不实现任何算法类型,只做四件事:(a)维护一张类型表 `alg_types`(`:59`),让 `algif_*.c` 通过 `af_alg_register_type()`(`crypto/af_alg.c:81`)注册 `"hash"`/`"skcipher"`/`"aead"`/`"rng"` 四个 `struct af_alg_type`;(b)实现 `socket()`/`bind()`/`accept()`/`setsockopt()`/`release()` 五个控制面操作,把类型查找、权限检查、按需加载模块、密钥复制集中在 `alg_bind()`(`:204`)与 `alg_setsockopt()`(`:411`);(c)提供四种类型共享的**数据面**——`af_alg_sendmsg()`(`:970`)把用户数据搬进内核页并组成 TX SGL,`af_alg_get_rsgl()`(`:1220`)把用户输出缓冲区钉成 RX SGL,再加上流控、等待/唤醒、`poll()`、请求对象的分配与释放;(d)`/proc/sys/crypto/af_alg_restrict` 三档限制策略(`af_alg_check_restriction()`,`:138`)。
- **`crypto/proc.c`(103 行,文件头注释 "Scatterlist Cryptographic API. Procfs information.")**:`/proc/crypto` 的 seq_file 实现。它在 `crypto_alg_sem`(`crypto/api.c:28`)读锁下遍历 `crypto_alg_list`(`crypto/api.c:26`),为每个 `struct crypto_alg` 输出一段记录;类型相关的字段交给 `alg->cra_type->show`(`crypto/proc.c:64`)。它对 AF_ALG 一无所知,读的是 Crypto API 自己的注册表,与 `alg_types` 是两张互不相干的表。

三件事决定了 `af_alg.c` 的全部复杂度:

1. **两个 socket 角色、一份 `struct alg_sock`。** `bind()` 作用于**父** socket,`accept()` 产出**子** socket;两者的 `struct sock` 都是 `struct alg_sock`(`include/crypto/if_alg.h:25`),`alg_proto.obj_size = sizeof(struct alg_sock)`(`crypto/af_alg.c:56`)。父 socket 持有算法实例 `ask->private` 与 `ask->type`;子 socket 创建时 `newsock->ops` 被整体替换为 `type->ops`(`:493`),此后 `sendmsg/recvmsg/poll` 直达 `algif_*`,不再经过 `alg_proto_ops`。父子之间靠 `ask->refcnt`/`ask->nokey_refcnt` 两个引用计数连接(`af_alg_accept()`,`:503`–`:507`;`af_alg_release_parent()`,`:188`)。
2. **TX 方向是"拷贝进内核页",RX 方向是"钉住用户页"。** `af_alg_sendmsg()` 用 `alloc_page()` + `memcpy_from_msg()` 把用户数据复制进整页(`:1087`、`:1095`),按页组成 `af_alg_tsgl` 链表;`af_alg_get_rsgl()` 用 `extract_iter_to_sg()` 把用户的输出缓冲区钉成 `af_alg_rsgl`(`:1258`)。两边各有一个与 `sk_sndbuf`/`sk_rcvbuf` 挂钩的字节记账(`ctx->used`、`ctx->rcvused`),`af_alg_writable()`/`af_alg_readable()` 据此做流控(`include/crypto/if_alg.h:214`、`:242`)。
3. **限制策略在 bind 时而不是 socket() 时判定。** `alg_create()` 只看 `af_alg_restrict == 2`(`:565`);某个算法能否绑定,由各类型的 `bind` 回调调用 `af_alg_check_restriction()` 决定,被拒时**返回 `-ENOENT` 而不是 `-EACCES`/`-EPERM`**,注释说明这是为了触发用户态的"算法不存在"回退路径(`:155`–`:163`)。

### 1.1 文件分工

| 文件 | 行数 | 角色 | 关键符号 |
| --- | --- | --- | --- |
| `crypto/af_alg.c` | 1316 | AF_ALG 协议族公共底座:类型表、控制面、数据面、sysctl | `af_alg_register_type`(`:81`)、`af_alg_check_restriction`(`:138`)、`alg_bind`(`:204`)、`alg_setsockopt`(`:411`)、`af_alg_accept`(`:464`)、`af_alg_sendmsg`(`:970`)、`af_alg_get_rsgl`(`:1220`)、`af_alg_init`(`:1282`) |
| `crypto/proc.c` | 103 | `/proc/crypto` | `c_start`(`:21`)、`c_next`(`:28`)、`c_stop`(`:34`)、`c_show`(`:40`)、`crypto_init_proc`(`:95`)、`crypto_exit_proc`(`:100`) |
| `include/crypto/if_alg.h` | 274 | 内核侧类型:`alg_sock`、`af_alg_type`、`af_alg_ctx`、TX/RX SGL 结构、流控内联函数、`AF_ALG_CRYPTOAPI_MASK`、`af_alg_*` 原型 | `struct alg_sock`(`:25`)、`struct af_alg_type`(`:44`)、`struct af_alg_ctx`(`:142`)、`af_alg_sndbuf`(`:198`)、`AF_ALG_CRYPTOAPI_MASK`(`:269`) |
| `include/uapi/linux/if_alg.h` | 61 | 用户态 ABI:`sockaddr_alg(_new)`、`af_alg_iv`、`ALG_SET_*`、`ALG_OP_*` | `struct sockaddr_alg`(`:19`)、`struct sockaddr_alg_new`(`:35`)、`ALG_SET_KEY_BY_KEY_SERIAL`(`:55`)、`ALG_OP_ENCRYPT`(`:59`) |
| `crypto/algif_hash.c` / `algif_skcipher.c` / `algif_aead.c` / `algif_rng.c` | 494 / 441 / 460 / 348 | 四个类型实现(§8–§11),各自注册一个 `af_alg_type` | `algif_type_hash`(`crypto/algif_hash.c:468`)、`algif_type_skcipher`(`crypto/algif_skcipher.c:415`)、`algif_type_aead`(`crypto/algif_aead.c:432`)、`algif_type_rng`(`crypto/algif_rng.c:323`) |
| `crypto/crypto_user.c` | 503 | Netlink `CRYPTO_MSG_*`(§12),与 proc.c 读同一张 `crypto_alg_list` | `crypto_alg_match`(`crypto/crypto_user.c:36`)、`crypto_report_one`(`:86`)、`crypto_user_rcv_msg`(`:409`) |
| `crypto/tcrypt.c` | 2874 | 自测入口与基准测试模块(§13),`late_initcall` 跑完即以 `-EAGAIN` 卸载 | `do_test`(`crypto/tcrypt.c:1478`)、`tcrypt_test`(`:1465`)、`tcrypt_mod_init`(`:2809`) |

### 1.2 一次 AF_ALG 会话的内核侧路径

下图只画到 `af_alg.c` 与 `algif_*.c` 的边界;虚框内是 §1–§7 覆盖的两个文件,`algif_*.c` 内部的实现在 §8–§11。

```mermaid
flowchart TD
    subgraph AF["crypto/af_alg.c(本篇)"]
        C["alg_create() :559<br/>restrict==2 → -EAFNOSUPPORT<br/>只收 SOCK_SEQPACKET/protocol 0"]
        B["alg_bind() :204<br/>alg_get_type → request_module(algif-类型) :231-:234<br/>type->bind(name) :240<br/>swap(ask->type/private) :251-:252"]
        O["alg_setsockopt() :411<br/>ALG_SET_KEY / _BY_KEY_SERIAL / _AEAD_AUTHSIZE / _DRBG_ENTROPY<br/>:428-:455"]
        A["af_alg_accept() :464<br/>sk_alloc 子 sock :480<br/>newsock->ops = type->ops :493<br/>type->accept(private, sk2) :494"]
        S["af_alg_sendmsg() :970<br/>cmsg → ctx;alloc_page + memcpy_from_msg → tsgl_list"]
        R["af_alg_get_rsgl() :1220<br/>extract_iter_to_sg 钉用户页"]
        W["af_alg_wait_for_data() :896 / af_alg_poll() :1153<br/>af_alg_count_tsgl() :705 / af_alg_pull_tsgl() :743<br/>af_alg_alloc_areq() :1181 / af_alg_free_resources() :1134"]
        L["af_alg_release() :178<br/>af_alg_release_parent() :188<br/>alg_sock_destruct() :552"]
    end
    subgraph AL["algif_*.c(§8–§11)"]
        T["algif_type_*.bind:af_alg_check_restriction + crypto_alloc_*(name, 0, AF_ALG_CRYPTOAPI_MASK)<br/>algif_type_*.accept / setkey / release"]
        P["skcipher/aead/hash 的 sendmsg/recvmsg/poll"]
    end
    U["用户态"] -->|"socket(AF_ALG, SOCK_SEQPACKET, 0)"| C
    C -->|"bind(fd, sockaddr_alg)"| B
    B --> T
    B -->|"setsockopt(SOL_ALG, …)"| O
    O --> T
    O -->|"accept(fd)"| A
    A --> T
    A -->|"子 fd:ops 已换成 type->ops"| P
    P --> S
    P --> R
    P --> W
    P --> L
    PC["/proc/crypto 读者:cat /proc/crypto"] -.->|"读 crypto_alg_list"| PR["crypto/proc.c:40(c_show)"]
```

### 1.3 与直觉不符的几点

以下每条都能在当前源码树中直接核实:

| 常见说法/直觉 | v7.3.9 实际情况 |
| --- | --- |
| "AF_ALG 是零拷贝接口" | 不是。TX 方向 `af_alg_sendmsg()` 用 `alloc_page()` 分配内核页并 `memcpy_from_msg()` 拷入(`crypto/af_alg.c:1087`–`:1095`);RX 方向 `af_alg_get_rsgl()` 用 `extract_iter_to_sg()` 钉用户页(`:1258`)。`Documentation/crypto/userspace-if.rst:399`–`:402` 明说零拷贝已被移除,splice/sendfile 只是内部拷贝的兼容壳 |
| "算法不在允许列表时 bind() 返回 `-EACCES`/`-EPERM`" | 返回 `-ENOENT`,注释原话:"Use -ENOENT (the error code for 'algorithm not found') instead of -EACCES or -EPERM, for the highest chance of correctly triggering fallback code paths in userspace programs",并且刻意不打印告警(`crypto/af_alg.c:155`–`:165`);`Documentation/admin-guide/sysctl/crypto.rst:40` 也如此描述 |
| "`af_alg_restrict=1` 只放行白名单里的算法" | 白名单分两档:带 `AF_ALG_UNPRIVILEGED` 的条目对任何进程开放;其余条目只对持有 `CAP_NET_ADMIN`(初始用户命名空间)或 `CAP_SYS_ADMIN` 的进程开放(`crypto/af_alg.c:149`–`:150`;`af_alg_capable()`,`:132`–`:136`) |
| "accept() 之后还能再 setsockopt 换密钥" | 不能。只要存在带密钥的子 socket,`atomic_read(&ask->refcnt) != atomic_read(&ask->nokey_refcnt)`,`alg_setsockopt()` 直接返回 `-EBUSY`(`:418`–`:420`)。例外是 nokey 子 socket:它们同时计入两个计数,差值仍为 0,所以此时仍允许补设密钥 |
| "`ALG_SET_AEAD_AUTHSIZE` 的 `optval` 指向一个整数" | 不是。`optlen` 本身就是 authsize:`type->setauthsize(ask->private, optlen)`(`:447`),`optval` 根本没有被读取 |
| "父 socket 不能重复 bind" | 可以。只要还没 accept 过(`atomic_read(&ask->refcnt) == 0`,`:247`–`:249`),第二次 bind 用 `swap()` 换掉旧的 type/private(`:251`–`:252`),再由 `alg_do_release()` 释放旧实例(`:259`) |
| "AF_ALG socket 的 `sendmsg`/`recvmsg` 由 `alg_proto_ops` 实现" | `alg_proto_ops` 里它们是 `sock_no_sendmsg`/`sock_no_recvmsg`(`:543`–`:544`);accept 时 `newsock->ops` 被整体替换为 `type->ops`(`:493`),数据面全在 `algif_*.c` 的 `algif_*_ops` 里(如 `crypto/algif_skcipher.c:249`–`:252`) |
| "用户传入的 `salg_feat`/`salg_mask` 会原样传给 `crypto_alloc_*()`" | 只允许 `CRYPTO_ALG_KERN_DRIVER_ONLY` 一个位,其它位一律 `-EINVAL`(`:206`、`:225`–`:226`);真正用于分配的掩码是各类型自己传的 `AF_ALG_CRYPTOAPI_MASK`(排除 `CRYPTO_ALG_ASYNC`/`CRYPTO_ALG_ALLOCATES_MEMORY`/`CRYPTO_ALG_KERN_DRIVER_ONLY`,`include/crypto/if_alg.h:269`–`:271`) |
| "`/proc/crypto` 的 `refcnt` 是当前 tfm 个数" | 注册表本身占 1:`crypto_check_alg()` 把 `cra_refcnt` 初始化为 1(`crypto/algapi.c:62`),每个活着的 tfm 再 +1;所以空闲算法显示 `refcnt : 1` |
| "`/proc/crypto` 按名字排序" | 不排序。新算法用 `list_add()` 插在表头(`crypto/algapi.c:339`,larval 在 `:345`,查找时按需创建的 larval 在 `crypto/api.c:142`),`c_next()` 沿 `cra_list.next` 走(`crypto/proc.c:31`),所以最近注册的排在前面 |
| "`/proc/crypto` 在整个 cat 过程中持有锁" | 锁只在每次 `read()` 系统调用的 `start`–`stop` 区间内持有(`crypto/proc.c:24`、`:37`);位置 `*pos` 是列表下标(`fs/seq_file.c:896`),两次 read 之间若有注册/注销,输出会跳过或重复某些条目(由 seq_file 语义推断) |
| "关掉 `CONFIG_PROC_FS` 后 `proc.c` 编译成空壳" | `proc.o` 根本不参与链接(`crypto/Makefile:14`:`crypto_algapi-$(CONFIG_PROC_FS) += proc.o`),`crypto_init_proc()`/`crypto_exit_proc()` 退化为 `crypto/internal.h:95`–`:98` 的空内联函数 |

### 1.4 消费者与提供者一览

| 角色 | 代码位置 | 用法要点 |
| --- | --- | --- |
| `algif_hash` | `crypto/algif_hash.c:468(algif_type_hash)`,`:401(hash_bind)` | `bind` → `af_alg_check_restriction(name, hash_allowlist)`(`:405`;白名单在 `:19`–`:34`,14 项)→ `crypto_alloc_ahash(name, 0, AF_ALG_CRYPTOAPI_MASK)`(`:409`);同时提供 `accept_nokey`/`ops_nokey`(`:473`、`:475`),hash 的 `hash_accept` 在自己的 `accept` 里再调 `af_alg_accept(ask->parent, …)`(`:273`)以实现"多次 accept 共享同一摘要状态" |
| `algif_skcipher` | `crypto/algif_skcipher.c:415(algif_type_skcipher)`,`:333(skcipher_bind)` | 白名单 `:38`–`:53`,14 项;`skcipher_sendmsg()` 直接 `return af_alg_sendmsg(sock, msg, size, ivsize)`(`:66`);recvmsg 依次调用 `af_alg_wait_for_data`(`:117`)→`af_alg_alloc_areq`(`:123`)→`af_alg_get_rsgl`(`:129`)→`af_alg_count_tsgl`(`:155`)→`af_alg_pull_tsgl`(`:166`)→`af_alg_free_resources`(`:198`),完成后 `af_alg_wmem_wakeup`(`:231`);析构 `skcipher_sock_destruct`(`:358`)调 `af_alg_pull_tsgl(sk, ctx->used, NULL)` 与 `af_alg_release_parent`(`:366`、`:371`) |
| `algif_aead` | `crypto/algif_aead.c:432(algif_type_aead)`,`:350(aead_bind)` | 白名单只有 `ccm(aes)`(`:37`–`:39`);`setauthsize = aead_setauthsize`(`:436`)由 `alg_setsockopt()` 的 `ALG_SET_AEAD_AUTHSIZE` 分支调用(`crypto/af_alg.c:447`);`aead_sendmsg()` 同样转调 `af_alg_sendmsg()`(`:67`);析构 `aead_sock_destruct`(`:376`)同样以 `af_alg_pull_tsgl(sk, ctx->used, NULL)`(`:385`)与 `af_alg_release_parent`(`:388`)收尾 |
| `algif_rng` | `crypto/algif_rng.c:323(algif_type_rng)`,`:204(rng_bind)` | 白名单**为空**(`:53`–`:55`),因此 `af_alg_restrict=1`(默认)时 bind 任何 rng 算法都会得到 `-ENOENT`,无论是否特权(由 `af_alg_check_restriction()` 逻辑推断;`Documentation/admin-guide/sysctl/crypto.rst:35`–`:37` 的两档名单都不含 rng);`setentropy` 仅在 `CONFIG_CRYPTO_USER_API_RNG_CAVP` 下存在(`:328`–`:330`);没有 `accept_nokey`/`ops_nokey` |
| `/proc/crypto` 的读者 | `crypto/proc.c:40(c_show)` | 读 Crypto API 的 `crypto_alg_list`,与 AF_ALG 类型表 `alg_types`(`crypto/af_alg.c:59`)无关;AF_ALG 绑定的算法与 `/proc/crypto` 条目之间唯一的联系是 `AF_ALG_CRYPTOAPI_MASK` 会把 `CRYPTO_ALG_KERN_DRIVER_ONLY` 等实现排除在 `crypto_alloc_*()` 之外 |

## 2. 关键数据结构

### 2.1 `struct alg_sock` 与 `struct af_alg_type`:两个 socket 角色、一张类型表

```c
struct alg_sock {                       /* include/crypto/if_alg.h:25 */
	struct sock sk;                     /* 必须是第一个成员,见 :26 的注释 */
	struct sock *parent;                /* 子 socket 指向父;父 socket 上为 NULL */
	atomic_t refcnt;                     /* 父:活着的子 socket 数;子:恒为 1 */
	atomic_t nokey_refcnt;               /* 父:nokey 子 socket 数;nokey 子 socket 上为 1 */
	const struct af_alg_type *type;
	void *private;                       /* 父:type->bind() 的产物;子:type->accept() 的产物 */
};

struct af_alg_type {                    /* include/crypto/if_alg.h:44 */
	void *(*bind)(const char *name);                  /* 按算法名创建实例 */
	void (*release)(void *private);
	int (*setkey)(void *private, const u8 *key, unsigned int keylen);
	int (*setentropy)(void *private, sockptr_t entropy, unsigned int len);
	int (*accept)(void *private, struct sock *sk);    /* 在子 sock 上建立上下文 */
	int (*accept_nokey)(void *private, struct sock *sk);
	int (*setauthsize)(void *private, unsigned int authsize);
	struct proto_ops *ops;                             /* 子 socket 的 proto_ops */
	struct proto_ops *ops_nokey;
	struct module *owner;
	char name[14];                                     /* 与 sockaddr_alg.salg_type 同长 */
};
```

- `alg_sk()` 就是 `struct sock *` 的强转(`include/crypto/if_alg.h:186`),因为 `sk` 是首成员且 `alg_proto.obj_size = sizeof(struct alg_sock)`(`crypto/af_alg.c:53`–`:57`)。
- **同一结构、两种角色**:父 socket 由 `alg_create()` 用 `sk_alloc(…, &alg_proto, …)` 分配(`:574`),子 socket 由 `af_alg_accept()` 用同一个 `alg_proto` 分配(`:480`)。父 socket 上 `parent == NULL`、`private` 是算法级上下文(如 `struct crypto_skcipher *`);子 socket 上 `parent` 指向父、`private` 是每个连接独立的 `struct af_alg_ctx` 派生结构。
- **类型表**是单链表 `alg_types`(`:59`)+ 读写信号量 `alg_types_sem`(`:60`),节点 `struct alg_type_list { const struct af_alg_type *type; struct list_head list; }`(`:48`–`:51`)。`af_alg_register_type()` 以 `type->name` 判重(`:88`),`alg_get_type()` 以同一个字段查找(`:69`)。
- `af_alg_type.name` 长度 14 与 `sockaddr_alg.salg_type[14]`(`include/uapi/linux/if_alg.h:21`)一致;`alg_bind()` 会把用户传来的 `salg_type[13]` 强制置 0(`:228`),保证 `strcmp()` 不会越界。

### 2.2 `struct af_alg_ctx`:子 socket 的数据面状态

`struct af_alg_ctx`(`include/crypto/if_alg.h:142`–`:164`)是 `af_alg.c` 与各 algif 之间的**共享状态块**。skcipher 与 aead 直接把它当作子 socket 的上下文——`ask->private` 就指向一个 `struct af_alg_ctx`,`iv`/`state` 指针各自另行 `sock_kmalloc()`,`len` 记录结构自身大小,`tsgl_list`/`wait` 在 accept 时初始化(`crypto/algif_skcipher.c:380`–`:398`);hash 与 rng 则各自定义 `struct hash_ctx`(`crypto/algif_hash.c:37`)、`struct rng_ctx`(`crypto/algif_rng.c:57`),不嵌入 `af_alg_ctx`,也不用 `af_alg_sendmsg()`。

| 字段 | 类型 | 谁写 | 含义 / 读写点 |
| --- | --- | --- | --- |
| `tsgl_list` | `struct list_head` | `af_alg_sendmsg()`/`af_alg_pull_tsgl()` | TX SGL 节点链表,`af_alg_alloc_tsgl()` 尾插(`:690`),`af_alg_pull_tsgl()` 头删(`:787`) |
| `iv` | `void *` | algif 分配;`af_alg_sendmsg()` 写内容 | 最近的 IV,`memcpy(ctx->iv, con.iv->iv, ivsize)`(`:1026`) |
| `state` | `void *` | 仅 algif | 续接状态(skcipher 的 export/import 用,见 [02-crypto-skcipher.md](./02-crypto-skcipher.md) §7),`af_alg.c` 不碰 |
| `aead_assoclen` | `size_t` | `af_alg_sendmsg()` | 来自 `ALG_SET_AEAD_ASSOCLEN` cmsg(`:1028`) |
| `wait` | `struct crypto_wait` | 仅 algif | 同步等待异步完成;`af_alg.c` 不碰 |
| `used` | `size_t` | `af_alg_sendmsg()` 加,`af_alg_pull_tsgl()` 减 | TX 方向已缓冲字节数;`af_alg_sndbuf()` 用它算剩余空间 |
| `rcvused` | `atomic_t` | `af_alg_get_rsgl()` 加(`:1273`),`af_alg_free_areq_sgls()` 减(`:813`) | RX 方向已钉住的用户缓冲字节数;原子量因为释放可能发生在完成回调里 |
| `more` | `bool:1` | `af_alg_sendmsg()` | `msg->msg_flags & MSG_MORE`(`:1119`);决定 `af_alg_wait_for_data()`/`af_alg_poll()` 是否认为"消息完整" |
| `merge` | `bool:1` | `af_alg_sendmsg()`/`af_alg_pull_tsgl()` | 最后一个 sg 的页尾是否未满,允许下一段数据直接续写(`:1037`–`:1051`、`:1111`);TX 清空时归零(`:792`) |
| `enc` | `bool:1` | `af_alg_sendmsg()` | `ALG_OP_ENCRYPT`/`ALG_OP_DECRYPT`(`:1024`) |
| `write` | `bool:1` | `af_alg_sendmsg()` | 并发 sendmsg 互斥,已置位则 `-EBUSY`(`:1005`–`:1009`),退出路径清零(`:1123`) |
| `init` | `bool:1` | `af_alg_sendmsg()` 置 1(`:1021`),`af_alg_pull_tsgl()` 置为 `ctx->more`(`:793`) | 本条消息是否已收到控制信息/数据;`af_alg_wait_for_data()` 以它为前提(`:915`) |
| `len` | `unsigned int` | 仅 algif | 上下文结构的分配长度(skcipher 下就是 `sizeof(struct af_alg_ctx)`),供 `sock_kfree_s()` 用 |
| `inflight` | `unsigned int` | `af_alg_alloc_areq()`/`af_alg_free_resources()` | 同一子 socket 同时只允许一个请求在飞,重复分配触发 `WARN_ON_ONCE` 并返回 `-EBUSY`(`:1188`–`:1189`);头文件注释说明"for debugging only"(`:140`) |

### 2.3 TX 侧:`af_alg_tsgl` 与 `MAX_SGL_ENTS`

```c
struct af_alg_tsgl {                    /* include/crypto/if_alg.h:66 */
	struct list_head list;
	unsigned int cur;                   /* 已使用的 sg 条目数 */
	struct scatterlist sg[];            /* 柔性数组,每个条目指向一个整页 */
};
#define MAX_SGL_ENTS ((4096 - sizeof(struct af_alg_tsgl)) / \
		      sizeof(struct scatterlist) - 1)        /* :72 */
```

- 每个节点用 `sock_kmalloc(sk, struct_size(sgl, sg, MAX_SGL_ENTS + 1), GFP_KERNEL)` 分配(`crypto/af_alg.c:677`),**多出的 1 项**留给 `sg_chain()`(`:687`):新节点分配时把上一个节点的末尾项取消 end 标记并链接到新节点的 `sg[0]`,于是整条 `tsgl_list` 从第一个节点的 `sg[0]` 出发可以用普通 scatterlist 遍历(调用者通常不这样做,而是 `af_alg_count_tsgl()` + `af_alg_pull_tsgl(…, dst)` 把页搬到一个紧凑的 `dst` 里,见 §3.9)。
- 公式的意图是让一个节点恰好装进 4096 字节。在 x86-64/arm64(`CONFIG_NEED_SG_DMA_LENGTH=y`,`arch/x86/Kconfig:316`、`arch/arm64/Kconfig:243`,`sizeof(struct scatterlist) == 32`)下 `sizeof(struct af_alg_tsgl) == 24`,`MAX_SGL_ENTS == 126`(由公式推算)。
- 一个节点在 `sgl->cur >= MAX_SGL_ENTS` 后不再追加(`:675`),`af_alg_sendmsg()` 的内层 `do … while (len && sgl->cur < MAX_SGL_ENTS)`(`:1109`)结束,外层循环再分配下一个节点。
- 每个 sg 条目指向一个**整页**:`alloc_page(GFP_KERNEL)`(`:1087`),一条记录最多 `PAGE_SIZE` 字节(`plen = min_t(size_t, len, PAGE_SIZE)`,`:1089`)。`sg[i].length` 是页内有效长度,`offset` 初始为 0;`af_alg_pull_tsgl()` 从前向后消费时同时调整二者(`:774`–`:775`)。

### 2.4 RX 侧:`af_alg_sgl`、`af_alg_rsgl` 与 `af_alg_async_req`

```c
#define ALG_MAX_PAGES 16                        /* include/crypto/if_alg.h:23 */
struct af_alg_sgl {                     /* :59 */
	struct sg_table sgt;
	struct scatterlist sgl[ALG_MAX_PAGES + 1];  /* 16 + 1,多出的给 sg_chain */
	bool need_unpin;                    /* extract_iter_to_sg() 是否钉了页 */
};
struct af_alg_rsgl {                    /* :76 */
	struct af_alg_sgl sgl;
	struct list_head list;
	size_t sg_num_bytes;                /* 该 rsgl 承载的字节数,用于归还 rcvused */
};
struct af_alg_async_req {               /* :94 */
	struct sock *sk;
	struct af_alg_rsgl first_rsgl;       /* 内嵌的第一个 rsgl,不需要额外分配 */
	struct af_alg_rsgl *last_rsgl;       /* 链接用 */
	struct list_head rsgl_list;
	struct scatterlist *tsgl;            /* 从 TX SGL "借"出来的页组成的紧凑 SGL */
	unsigned int tsgl_entries;
	unsigned int outlen;                 /* 由 algif 填写 */
	unsigned int areqlen;                /* 含尾部请求上下文的总长度 */
	union { struct aead_request aead_req; struct skcipher_request skcipher_req; } cra_u;
	/* req ctx trails this struct */    /* :112 */
};
```

- `af_alg_alloc_areq(sk, areqlen)` 分配 `areqlen` 字节(`:1190`),调用者把它算成 `sizeof(struct af_alg_async_req) + crypto_*_reqsize(tfm)`(如 `crypto/algif_skcipher.c:123`),子算法的请求上下文就落在 `cra_u` 之后。
- `first_rsgl.sgl.sgt.sgl = first_rsgl.sgl.sgl`(`:1201`)让第一个 rsgl 的 `sg_table` 指向内嵌数组;`af_alg_get_rsgl()` 对后续动态分配的 rsgl 也这样做(`:1252`)。`af_alg_free_sg()` 据此决定是否 `kvfree(sgt.sgl)`——只有 `sgt.sgl` 不等于内嵌数组时才需要释放(`:609`–`:610`)。
- 每个 rsgl 最多钉 `ALG_MAX_PAGES == 16` 页(`:1259`),不够就再分配一个并用 `af_alg_link_sg()` 链上(`:1266`–`:1269`;`:594`–`:599`)。
- `af_alg_async_req` 对 aead 与 skcipher 是同一个结构(联合体二选一);hash 与 rng 类型不用它——hash 自己维护 `struct af_alg_sgl sgl`(`crypto/algif_hash.c:38`),rng 不接收用户输入。

### 2.5 UAPI:`sockaddr_alg(_new)`、`af_alg_iv` 与 `ALG_SET_*`

| 结构/常量 | 位置 | 说明 |
| --- | --- | --- |
| `struct sockaddr_alg` | `include/uapi/linux/if_alg.h:19` | `salg_family`(`__u16`,应为 `AF_ALG`)、`salg_type[14]`(`"hash"`/`"skcipher"`/`"aead"`/`"rng"`)、`salg_feat`/`salg_mask`(`__u32`,只允许 `CRYPTO_ALG_KERN_DRIVER_ONLY`)、`salg_name[64]` |
| `struct sockaddr_alg_new` | `:35` | 前 24 字节(`salg_family` + `salg_type[14]` + `salg_feat` + `salg_mask`)与上同,`salg_name[]` 变成柔性数组;注释(`:27`–`:33`)说明 v4.12 起取消了 64 字节上限,老结构只为源码兼容保留,新代码应分配 `sizeof(struct sockaddr_alg_new) + strlen(algname) + 1` |
| `struct af_alg_iv` | `:43` | `__u32 ivlen; __u8 iv[] __counted_by(ivlen)`;经 `ALG_SET_IV` cmsg 传入,`cmsg_len` 必须 ≥ `CMSG_LEN(ivlen + sizeof(struct af_alg_iv))`(`crypto/af_alg.c:628`–`:633`) |
| `ALG_SET_KEY`(1)…`ALG_SET_KEY_BY_KEY_SERIAL`(7) | `:49`–`:55` | `SOL_ALG`(`include/linux/socket.h:394`)下的 `setsockopt` 选项;`AF_ALG`/`SOL_ALG` 的数值也写在 `Documentation/crypto/userspace-if.rst:111`–`:123`,供老头文件的用户态程序自行定义 |
| `ALG_OP_DECRYPT`(0)/`ALG_OP_ENCRYPT`(1) | `:58`–`:59` | `ALG_SET_OP` cmsg 的载荷(`u32`),`af_alg_sendmsg()` 只接受这两个值(`crypto/af_alg.c:989`–`:997`) |

`alg_bind()` 用两个 `BUILD_BUG_ON()`(`:217`–`:219`)保证新旧两个结构的 `salg_name` 偏移相同、且恰为 `sizeof(struct sockaddr_alg)`,因此同一段代码可以处理两种长度:`addr_len >= sizeof(*sa) + 1`(`:221`),然后把 `salg_name[addr_len - sizeof(*sa) - 1]` 置 0(`:229`)。这些写入落在**内核副本**上——`__sys_bind()`(`net/socket.c:1959`)先用 `move_addr_to_kernel()` 把用户地址拷进 `struct sockaddr_storage`(`:1972`)再调用 `->bind`。

### 2.6 流控:`af_alg_sndbuf()`/`af_alg_rcvbuf()` 与两个布尔判定

```c
/* include/crypto/if_alg.h */
af_alg_sndbuf(sk)   = max_t(int, max_t(int, sk->sk_sndbuf & PAGE_MASK, PAGE_SIZE) - ctx->used, 0);        /* :198 */
af_alg_writable(sk) = PAGE_SIZE <= af_alg_sndbuf(sk);                                                   /* :214 */
af_alg_rcvbuf(sk)   = max_t(int, max_t(int, sk->sk_rcvbuf & PAGE_MASK, PAGE_SIZE) - atomic_read(&ctx->rcvused), 0);  /* :226 */
af_alg_readable(sk) = PAGE_SIZE <= af_alg_rcvbuf(sk);                                                   /* :242 */
```

- `sk_sndbuf`/`sk_rcvbuf` 的初值来自 `sysctl_wmem_default`/`sysctl_rmem_default`(`net/core/sock.c:3768`–`:3769`;默认 `SK_WMEM_DEFAULT == SK_RMEM_DEFAULT == SKB_TRUESIZE(256) * 256`,`include/net/sock.h:3087`–`:3090`),即与 TCP 共用 `net.core.wmem_default`/`rmem_default`,用户也可以用 `SO_SNDBUF`/`SO_RCVBUF` 调整。子 socket 由 `af_alg_accept()` 里的 `sock_init_data(newsock, sk2)`(`crypto/af_alg.c:485`;实现在 `net/core/sock.c:3831`)取得默认值。
- 向下取整到页保证 `writable`/`readable` 为真时**至少还能放一页**,所以 `af_alg_sendmsg()` 在 `!af_alg_writable(sk)` 时进入等待(`:1062`–`:1065`),`af_alg_get_rsgl()` 在 `!af_alg_readable(sk)` 时停止钉页(`:1234`–`:1235`)。
- `ctx->used` 是 `size_t`,只在 `lock_sock(sk)` 保护下读写;`ctx->rcvused` 是 `atomic_t`,`af_alg_get_rsgl()` 还会把单段长度 `seglen` 再压到 `af_alg_rcvbuf(sk)` 以内(`:1240`,注释 "Never pin more pages than the remaining RX accounting budget")。
- 除字节记账外还有一道**分配记账**:`af_alg_tsgl` 节点、`af_alg_rsgl`、`af_alg_async_req`、密钥副本都用 `sock_kmalloc()`(`net/core/sock.c:2905`)分配,受 `net.core.optmem_max`(默认 `128 * 1024`,`net/core/net_namespace.c:401`)与 `sk_omem_alloc` 的约束,超出即 `NULL` → `-ENOMEM`。

## 3. 核心流程

### 3.1 模块初始化与协议族注册:`af_alg_init()`

```c
static int __init af_alg_init(void)                       /* crypto/af_alg.c:1282 */
{
	af_alg_header = register_sysctl("crypto", af_alg_table);   /* :1286 */
	err = proto_register(&alg_proto, 0);                         /* :1288,alloc_slab = 0 */
	err = sock_register(&alg_family);                            /* :1292 */
	...
out_unregister_proto:	proto_unregister(&alg_proto);           /* :1299 */
out_unregister_sysctl:	unregister_sysctl_table(af_alg_header);  /* :1301 */
}
module_init(af_alg_init);                                 /* :1312 */
MODULE_ALIAS_NETPROTO(AF_ALG);                            /* :1316 → "net-pf-38" */
```

- **sysctl**:`af_alg_table`(`:34`–`:44`)只有一个条目 `af_alg_restrict`,`int`,权限 `0644`,处理函数 `proc_dointvec_minmax`(`kernel/sysctl.c:864`),取值范围 `SYSCTL_ZERO`…`SYSCTL_TWO`(`include/linux/sysctl.h:41`、`:43`)。`register_sysctl("crypto", …)`(`include/linux/sysctl.h:296`)最终走到 `__register_sysctl_table()`(`fs/proc/proc_sysctl.c:1372`,`register_sysctl_sz()` 在 `:1435`),得到全局的 `/proc/sys/crypto/af_alg_restrict`;`Documentation/admin-guide/sysctl/crypto.rst:12` 起有官方说明。返回值未检查——`fs/proc/proc_sysctl.c:1457`–`:1459` 的注释说明失败时只是丢掉这个 sysctl。
- **协议族**:`alg_family = { .family = PF_ALG, .create = alg_create, .owner = THIS_MODULE }`(`:588`–`:592`),`sock_register()`(`net/socket.c:3333`)把它挂进 `net_families[]`。`socket(AF_ALG, …)` 时若该项为空,`__sock_create()` 会 `request_module("net-pf-%d", family)`(`net/socket.c:1657`),这正是 `MODULE_ALIAS_NETPROTO(AF_ALG)` 的用途。
- **`alg_proto`**:`.name = "ALG"`、`.obj_size = sizeof(struct alg_sock)`(`:53`–`:57`),`proto_register(&alg_proto, 0)` 不分配 slab,每个 socket 走 `sk_alloc()` 通用路径。
- **类型表此时为空**:`"hash"`/`"skcipher"`/`"aead"`/`"rng"` 由四个 algif 模块各自的 `module_init` 注册(`crypto/algif_hash.c:480(algif_hash_init)`、`crypto/algif_skcipher.c:427(algif_skcipher_init)`、`crypto/algif_aead.c:445(algif_aead_init)`、`crypto/algif_rng.c:336(rng_init)`),它们都是 `af_alg.ko` 的独立模块,由 bind 时的 `request_module("algif-%s")` 按需加载(§3.2)。
- **退出**:`af_alg_exit()`(`:1305`–`:1310`)按 `sock_unregister(PF_ALG)` → `proto_unregister` → `unregister_sysctl_table` 的逆序执行。注意它不触碰 `alg_types`——注册方各自负责 `af_alg_unregister_type()`。

### 3.2 类型注册、查找与按需加载

**`af_alg_register_type(type)`**(`:81`–`:108`):写锁 `alg_types_sem`(`:86`)→ 同名已存在则 `-EEXIST`(`:87`–`:90`)→ `kmalloc_obj(*node)`(`:92`)→ **把 `type->ops->owner` 与 `type->ops_nokey->owner` 改成本模块**(`:97`–`:99`)→ 尾插(`:101`)。`owner` 字段被改写意味着:子 socket 的 `proto_ops.owner` 始终是 af_alg.ko(与 `alg_proto.owner` 一致),与 `algif_*_ops` 实际定义在哪个模块无关(由代码推断,源码未加注释)。

**`af_alg_unregister_type(type)`**(`:111`–`:129`):写锁,按 `type->name` 找到节点后 `list_del` + `kfree`;找不到返回 `-ENOENT`。

**`alg_get_type(name)`**(`:62`–`:79`):读锁下遍历 `alg_types`,`strcmp` 命中后 `try_module_get(node->type->owner)`(`:72`),成功才返回该类型;否则返回 `ERR_PTR(-ENOENT)`。这个模块引用会在实例释放时由 `alg_do_release()` 的 `module_put(type->owner)` 归还(`:175`),所以**绑定期间 algif 模块不会被卸载**。

**按需加载**发生在 `alg_bind()`(`:231`–`:237`):

```c
	type = alg_get_type(sa->salg_type);
	if (PTR_ERR(type) == -ENOENT) {
		request_module("algif-%s", sa->salg_type);
		type = alg_get_type(sa->salg_type);
	}
	if (IS_ERR(type))
		return PTR_ERR(type);
```

algif 模块没有任何 `MODULE_ALIAS`(已检索),加载完全依赖**模块文件名**与 `"algif-hash"`/`"algif-skcipher"`/`"algif-aead"`/`"algif-rng"` 匹配。内核把名字原样交给用户态 modprobe(`kernel/module/kmod.c:72(call_modprobe)` 不做归一化),`-`/`_` 的等价处理由 modprobe 完成(由代码推断)。若类型名不存在(例如拼写错误),`alg_get_type()` 仍返回 `-ENOENT`,`bind()` 以 `-ENOENT` 失败——与"算法不允许"时的错误码相同(§4.1)。

### 3.3 限制策略:`af_alg_restrict` 与 `af_alg_check_restriction()`

| `af_alg_restrict` | `alg_create()`(`:565`) | `af_alg_check_restriction()`(`:138`) |
| --- | --- | --- |
| 0 | 正常 | `:143`–`:144` 直接返回 0,不看名单 |
| 1(默认,`:32`) | 正常 | 遍历类型的 `allowlist`;命中且(`AF_ALG_UNPRIVILEGED` 或调用者特权)→ 0(`:145`–`:154`);否则 `-ENOENT`(`:165`) |
| 2 | `-EAFNOSUPPORT`,`socket()` 直接失败 | 不可达 |

- 特权判定 `af_alg_capable()`(`:132`–`:136`):`ns_capable_noaudit(&init_user_ns, CAP_NET_ADMIN) || capable(CAP_SYS_ADMIN)`——**必须是初始用户命名空间**的 `CAP_NET_ADMIN`,容器内的 root 不算;`noaudit` 避免在审计日志里产生噪音。
- 名单由各类型以 `static const struct af_alg_allowlist_entry xxx_allowlist[]` 提供(`include/crypto/if_alg.h:168`,`flags` 位只有 `AF_ALG_UNPRIVILEGED` `:166`),以 `{}` 空项结尾(`ent->name` 为 NULL 时停止,`:146`)。注释说明"List contains at most one entry per name",所以命中第一个后无论是否放行都 `break`(`:153`)。
- 读取用 `READ_ONCE()`(`:141`),每次 bind 都重新读 sysctl,改值立即生效。
- 注意检查点在**类型回调**里而不在 `alg_bind()`:af_alg.c 不知道算法名对应的类型,只有 `type->bind(name)` 的实现者才同时握有 `name` 与名单。

### 3.4 创建与绑定:`alg_create()` → `alg_bind()`

**`alg_create(net, sock, protocol, kern)`**(`:559`–`:586`):

1. `READ_ONCE(af_alg_restrict) == 2` → `-EAFNOSUPPORT`(`:565`–`:566`)。
2. `sock->type != SOCK_SEQPACKET` → `-ESOCKTNOSUPPORT`;`protocol != 0` → `-EPROTONOSUPPORT`(`:568`–`:571`)。所以合法的调用只有 `socket(AF_ALG, SOCK_SEQPACKET, 0)`。
3. `sk_alloc(net, PF_ALG, GFP_KERNEL, &alg_proto, kern)`(`:574`),`sock->ops = &alg_proto_ops`(`:578`),`sock_init_data(sock, sk)`(`:579`),`sk->sk_destruct = alg_sock_destruct`(`:581`)。此时 `ask->type == NULL`、`ask->private == NULL`。

**`alg_bind(sock, uaddr, addr_len)`**(`:204`–`:262`):

| 步骤 | 行 | 内容 |
| --- | --- | --- |
| ① 前置检查 | `:214`–`:226` | 已 `SS_CONNECTED` → `-EINVAL`;`addr_len < sizeof(struct sockaddr_alg) + 1` → `-EINVAL`;`salg_feat`/`salg_mask` 含 `CRYPTO_ALG_KERN_DRIVER_ONLY` 之外的位 → `-EINVAL` |
| ② 截断字符串 | `:228`–`:229` | `salg_type[13] = 0`,`salg_name[addr_len - sizeof(*sa) - 1] = 0`(写的是内核副本,见 §2.5) |
| ③ 找类型 | `:231`–`:237` | `alg_get_type()`,失败则 `request_module("algif-%s")` 后重试(§3.2) |
| ④ 创建实例 | `:240`–`:243` | `private = type->bind(sa->salg_name)`;失败则 `module_put(type->owner)` 并返回错误——类型模块的引用由 `alg_get_type()` 取得,必须在这里归还 |
| ⑤ 独占检查 | `:246`–`:249` | `err = -EBUSY; lock_sock(sk); if (atomic_read(&ask->refcnt)) goto unlock;`——已有子 socket 则不允许再 bind |
| ⑥ 换入新实例 | `:251`–`:254` | `swap(ask->type, type); swap(ask->private, private); err = 0;` |
| ⑦ 收尾 | `:257`–`:259` | `release_sock(sk); alg_do_release(type, private);`——此时局部变量 `type/private` 已经是**旧**实例(或 ⑤ 失败时的**新**实例),统一在这里释放 |

`type->bind()` 是各 algif 实现的,典型形式(`crypto/algif_skcipher.c:333`–`:345`):

```c
static void *skcipher_bind(const char *name)                       /* crypto/algif_skcipher.c:333 */
{
	u32 mask = AF_ALG_CRYPTOAPI_MASK;                           /* :335 */
	int err;

	err = af_alg_check_restriction(name, skcipher_allowlist);  /* :338 */
	if (err)
		return ERR_PTR(err);                                   /* :339-:340 */

	if (strcmp(name, "cbc(paes)") == 0)
		mask = 0;                                              /* :342-:343   唯一的例外 */

	return crypto_alloc_skcipher(name, 0, mask);               /* :345 */
}
```

`AF_ALG_CRYPTOAPI_MASK`(`include/crypto/if_alg.h:269`–`:271`)把 `CRYPTO_ALG_ASYNC`、`CRYPTO_ALG_ALLOCATES_MEMORY`、`CRYPTO_ALG_KERN_DRIVER_ONLY` 的实现排除在外:AF_ALG 不要异步、不要会在请求路径上分配内存的实现、不要"仅限内核驱动"的实现(与 fscrypt 的 `FSCRYPT_CRYPTOAPI_MASK` 同源,注释 `:263`–`:268`)。唯一的例外是 skcipher 的 `cbc(paes)`(`:342`–`:343`):它只以内核驱动的形式存在(白名单注释 "caam and others",`crypto/algif_skcipher.c:44`),所以把 `mask` 清零放行。其它三个类型的 `bind` 没有 `cbc(paes)` 这样的特判(`crypto/algif_hash.c:409`、`crypto/algif_aead.c:358`、`crypto/algif_rng.c:218` 一律传 `AF_ALG_CRYPTOAPI_MASK`)。

### 3.5 设置密钥与参数:`alg_setsockopt()`(含 `ALG_SET_KEY_BY_KEY_SERIAL`)

**`alg_setsockopt(sock, level, optname, optval, optlen)`**(`:411`–`:462`)的判定顺序:

```text
lock_sock(sk)
err = -EBUSY;  if (refcnt != nokey_refcnt) goto unlock;          :418-:420   存在带密钥的子 socket
type = ask->type;
err = -ENOPROTOOPT;  if (level != SOL_ALG || !type) goto unlock;   :426      未 bind 或 level 错
switch (optname)                                                 :429
  ALG_SET_KEY / ALG_SET_KEY_BY_KEY_SERIAL:  SS_CONNECTED → -EBUSY; !type->setkey → -ENOPROTOOPT   :430-:435
      BY_KEY_SERIAL → alg_setkey_by_key_serial(ask, optval, optlen)   :437-:438
      否则          → alg_setkey(sk, optval, optlen)                  :439-:440
  ALG_SET_AEAD_AUTHSIZE:  … !type->setauthsize → -ENOPROTOOPT; type->setauthsize(private, optlen)   :442-:447
  ALG_SET_DRBG_ENTROPY:  … !type->setentropy → -ENOPROTOOPT; type->setentropy(private, optval, optlen)   :449-:455
unlock: release_sock(sk)                                         :458-:459
```

**`alg_setkey(sk, ukey, keylen)`**(`:264`–:`285`):`sock_kmalloc(sk, keylen, GFP_KERNEL)`(`:271`)→ `copy_from_sockptr()`(`:276`,失败 `-EFAULT`)→ `type->setkey(ask->private, key, keylen)`(`:279`)→ 无论成败都 `sock_kzfree_s()`(`:282`,`net/core/sock.c:2963`,内部 `kfree_sensitive()` 清零后释放)。

**`alg_setkey_by_key_serial(ask, optval, optlen)`**(`:342`–:`398`,需要 `CONFIG_KEYS`;否则是 `:402`–`:406` 的桩,恒返回 `-ENOPROTOOPT`):

| 步骤 | 行 | 内容 |
| --- | --- | --- |
| ① 取 serial | `:351`–`:356` | `optlen != sizeof(key_serial_t)` → `-EINVAL`;`copy_from_sockptr()` |
| ② 查 key | `:358`,`:331(lookup_key)` | `lookup_user_key(serial, 0, KEY_NEED_SEARCH)`(`:335`),即需要 `KEY_*_SEARCH` 权限,否则由密钥服务返回 `-EPERM`(`Documentation/crypto/userspace-if.rst:435`–`:436`) |
| ③ 持锁取载荷 | `:363`–`:376` | `down_read(&key->sem)` 后按 `key->type->name` 分派:`"user"`/`"logon"` → `user_key_payload_locked()`(`:289`,长度 `key->datalen`);`"encrypted"` → `decrypted_data`/`decrypted_datalen`(`:303`,需 `CONFIG_ENCRYPTED_KEYS`);`"trusted"` → `tkp->key`/`key_len`(`:317`,需 `CONFIG_TRUSTED_KEYS`);其它类型 → `-ENOPROTOOPT`。三个 `_locked` 取值函数在 key 已被吊销/无效时返回 `ERR_PTR(-EKEYREVOKED)` |
| ④ 复制到 socket 内存 | `:383` | `sock_kmemdup(&ask->sk, ret, key_datalen, GFP_KERNEL)`(`net/core/sock.c:2929`),失败 `-ENOMEM` |
| ⑤ 放 key | `:390`–`:391` | `up_read(&key->sem); key_put(key);` |
| ⑥ 设密钥 | `:393`–`:395` | `type->setkey(ask->private, key_data, key_datalen)`,然后 `sock_kzfree_s()` 清零释放副本 |

注意密钥副本在 ④ 之后才交给算法,算法的 `setkey` 看到的是一份普通内核内存,与 keyring 无关;`encrypted`/`trusted` 类型的 key 在此之前已经被密钥服务解密到 `decrypted_data`。

### 3.6 接受连接:`af_alg_accept()` 与父子引用计数

**`alg_accept()`**(`:526`–:`530`)只是 `return af_alg_accept(sock->sk, newsock, arg)`。**`af_alg_accept(sk, newsock, arg)`**(`:464`–:`523`)在父 socket 上执行:

| 步骤 | 行 | 内容 |
| --- | --- | --- |
| ① | `:473`–`:478` | `lock_sock(sk)`;`type = ask->type`,未 bind 则 `-EINVAL` |
| ② | `:480` | `sk2 = sk_alloc(sock_net(sk), PF_ALG, GFP_KERNEL, &alg_proto, arg->kern)`——与父 socket 同一个 `proto`,`arg->kern` 来自 `struct proto_accept_arg`(`include/net/sock.h:1281`),区分内核线程发起的 accept |
| ③ | `:485`–`:487` | `sock_init_data(newsock, sk2)`(设 `newsock->sk`、默认缓冲区);`security_sock_graft(sk2, newsock)`;`security_sk_clone(sk, sk2)`(`security/security.c:4571`、`:4530`)——把父 socket 的 LSM 标签复制给子 socket,这是 SELinux 对 AF_ALG 做细粒度控制的基础(`Documentation/crypto/userspace-if.rst:91`–`:92` 提到可用 SELinux 限制 AF_ALG) |
| ④ | `:493` | `newsock->ops = type->ops`;注释(`:489`–`:491`)说明提前赋值是为了让下一步 `type->accept` 在需要时覆盖 |
| ⑤ | `:494`–`:501` | `err = type->accept(ask->private, sk2)`;`nokey = (err == -ENOKEY)`;nokey 且有 `accept_nokey` 则 `err = type->accept_nokey(...)`;仍出错则 `goto unlock` |
| ⑥ | `:502`–`:503` | `if (atomic_inc_return_relaxed(&ask->refcnt) == 1) sock_hold(sk);`——**第一个子 socket** 对父 `struct sock` 取一个引用,保证父 socket 在 `close()` 后仍存活到最后一个子 socket 释放(父 fd 关闭时 `af_alg_release()` 只 `sock_put` 一次,`:181`) |
| ⑦ | `:505`–`:507` | nokey 时 `atomic_inc(&ask->nokey_refcnt)` 且子 socket 的 `nokey_refcnt = 1` |
| ⑧ | `:509`–`:510` | `alg_sk(sk2)->parent = sk; alg_sk(sk2)->type = type;` |
| ⑨ | `:512`–`:515` | `newsock->state = SS_CONNECTED`;nokey 时 `newsock->ops = type->ops_nokey` |

各 algif 的 `accept` 回调负责分配子 socket 的上下文(skcipher:`sock_kmalloc(sizeof(struct af_alg_ctx))` + 单独分配 `ctx->iv`,并 `INIT_LIST_HEAD(&ctx->tsgl_list)`、`crypto_init_wait(&ctx->wait)`,`crypto/algif_skcipher.c:380`–`:398`)、把 `sk2->sk_destruct` 换成自己的析构函数(`crypto/algif_skcipher.c:400`、`crypto/algif_aead.c:417`、`crypto/algif_hash.c:453`、`crypto/algif_rng.c:271`)、把 `sk2->private` 指向它,并在需要时做 `crypto_*_init_tfm` 级别的准备。nokey 路径用于 HMAC/`authenc` 这类"没设密钥也能先建连接"的类型:父 socket 尚未 setkey 时 `type->accept` 返回 `-ENOKEY`,子 socket 拿到 `ops_nokey`(其 `sendmsg/recvmsg` 先调 `*_check_key()` 检查父 socket 是否已有密钥,没有则 `-ENOKEY`,有则转调正常路径,`crypto/algif_skcipher.c:290`–`:300`),之后用户仍可对父 socket `setsockopt(ALG_SET_KEY)`——因为 ⑥⑦ 的计数使 `refcnt == nokey_refcnt`,§3.5 的 `-EBUSY` 判定不触发。

**`af_alg_release_parent(sk)`**(`:188`–:`201`)是子 socket 析构的最后一步:读子 socket 的 `nokey_refcnt`(`:191`),切到父 socket(`:193`–`:194`),nokey 子 socket 则递减父的 `nokey_refcnt`(`:196`–`:197`),再 `atomic_dec_and_test(&parent->refcnt)` 归零时 `sock_put(parent)`(`:199`–:`200`),与 ⑥ 的 `sock_hold` 配对。

### 3.7 发送路径:`af_alg_sendmsg()` 与 TX SGL 的构建

`af_alg_sendmsg(sock, msg, size, ivsize)`(`:970`–:`1127`)是 skcipher/aead 两种类型共享的 `sendmsg` 实现(hash 与 rng 不用它),调用者只需提供该算法的 `ivsize`:

1. **解析控制信息**(`:983`–:`1001`):`msg_controllen` 非零时调 `af_alg_cmsg_send()`(`:616`,见下表),标记 `init = true`;`con.op` 必须是 `ALG_OP_ENCRYPT`/`ALG_OP_DECRYPT`,否则 `-EINVAL`;若带 `ALG_SET_IV`,则 `con.iv->ivlen` 必须等于 `ivsize`,否则 `-EINVAL`。
2. **互斥与一致性检查**(`:1003`–:`1021`):`lock_sock`;`ctx->write` 已置位 → `-EBUSY`;置位。若上一条消息已 `init` 且**没有** `MSG_MORE` 却还有未消费的 `ctx->used` 字节,则 `-EINVAL`(用户在一条完整消息未被 recv 前又发了新消息);若 `used == 0` 则只 `pr_info_once("… sent an empty control message without MSG_MORE.")`(`:1017`–`:1019`)并继续——兼容"先发控制信息、再发数据"的两段式老用法。然后 `ctx->init = true`。
3. **记录控制信息**(`:1023`–:`1029`):有 cmsg 时更新 `ctx->enc`、`ctx->iv`、`ctx->aead_assoclen`;没有 cmsg 时沿用上一条消息的值(这就是两段式用法的实现方式)。
4. **主循环 `while (size)`**(`:1031`–:`1115`):

| 分支 | 行 | 行为 |
| --- | --- | --- |
| (a) 续写 | `:1037`–:`1057` | `ctx->merge` 为真:取最后一个 sg,`len = min(size, PAGE_SIZE - sg->offset - sg->length)`,`memcpy_from_msg()` 直接写进该页尾部,`sg->length += len`;重算 `ctx->merge = (sg->offset + sg->length) & (PAGE_SIZE - 1)`(`:1051`);`continue` |
| (b) 等空间 | `:1060`–:`1065` | `ctx->merge = 0`;`!af_alg_writable(sk)` 时 `af_alg_wait_for_wmem(sk, msg->msg_flags)`,出错(含 `-EAGAIN`)则 `goto unlock` |
| (c) 限长、分配节点 | `:1069`–`:1071` | `len = min(len, af_alg_sndbuf(sk))`(一次最多写满发送缓冲);`af_alg_alloc_tsgl(sk)` |
| (d) 解除旧 end 标记 | `:1079` | `if (sgl->cur)`:当前节点已有条目(不是刚分配的新节点)时,`sg_unmark_end(sg + sgl->cur - 1)` 去掉上一轮 `sg_mark_end()` 留下的结束标记(跨节点的链接由 `af_alg_alloc_tsgl()` 在 `:686`–`:687` 处理;这里只管同一节点内上一次写入留下的标记) |
| (e) 逐页拷贝 | `:1081`–:`1109` | `do { plen = min(len, PAGE_SIZE); pg = alloc_page(); sg_assign_page(); memcpy_from_msg(); sg[i].length = plen; used/copied += plen; size -= plen; sgl->cur++; } while (len && sgl->cur < MAX_SGL_ENTS);`——拷贝失败时 `__free_page` 并把 sg 清空(`:1098`–`:1099`) |
| (f) 收尾 | `:1111`–:`1114` | `ctx->merge = plen & (PAGE_SIZE - 1)`(最后一页未写满则允许续写);`size == 0` 时对最后一个 sg `sg_mark_end()` |

5. **记录 `MSG_MORE` 并返回**(`:1119`–:`1126`):`ctx->more = msg->msg_flags & MSG_MORE`;统一出口 `af_alg_data_wakeup(sk)`、`ctx->write = false`、`release_sock`;`return copied ?: err`——**只要拷贝了一部分就返回已拷贝字节数**,错误留给下一次调用(部分写语义)。

**`af_alg_cmsg_send(msg, con)`**(`:616`–:`656`)只认 `SOL_ALG` 级别的 cmsg,其它级别跳过(`:623`–`:624`);三种类型:

| cmsg_type | 行 | 载荷与校验 |
| --- | --- | --- |
| `ALG_SET_IV` | `:627`–:`635` | `con->iv = CMSG_DATA(cmsg)`;`cmsg_len` 必须 ≥ `CMSG_LEN(sizeof(*con->iv))`,再按 `iv->ivlen` 要求 ≥ `CMSG_LEN(ivlen + sizeof(*iv))` |
| `ALG_SET_OP` | `:636`–:`641` | `u32`,`con->op = *(u32 *)CMSG_DATA(cmsg)`;合法值由 `af_alg_sendmsg()` 再判 |
| `ALG_SET_AEAD_ASSOCLEN` | `:642`–:`649` | `u32`,`< 0x80000000` |
| 其它 | `:651` | `-EINVAL` |

### 3.8 等待与唤醒:四个函数的配对

```mermaid
flowchart LR
    SW["af_alg_wait_for_wmem() :839<br/>sendmsg 发现 !af_alg_writable"] -- "sk_wait_event(af_alg_writable)" --> SLP1["sk_sleep(sk) 睡眠"]
    RD["recvmsg 侧:af_alg_pull_tsgl() :743<br/>消费 TX 数据"] --> WW["af_alg_wmem_wakeup() :870<br/>(algif 在完成后调用,<br/>crypto/algif_skcipher.c:231)"]
    WW -- "wake_up_interruptible_sync_poll(EPOLLIN、EPOLLRDNORM、EPOLLRDBAND)<br/>sk_wake_async_rcu(SOCK_WAKE_WAITD)" --> SLP1
    SD["af_alg_wait_for_data() :896<br/>recvmsg 发现消息不完整"] -- "sk_wait_event(ctx->init 且 (无 MSG_MORE 或 used ≥ min))" --> SLP2["sk_sleep(sk) 睡眠"]
    SM["sendmsg 末尾:af_alg_data_wakeup() :935"] -- "ctx->used 非零时<br/>wake_up_interruptible_sync_poll(EPOLLOUT、EPOLLRDNORM、EPOLLRDBAND)<br/>sk_wake_async_rcu(SOCK_WAKE_SPACE)" --> SLP2
```

| 函数 | 行 | 语义 |
| --- | --- | --- |
| `af_alg_wait_for_wmem(sk, flags)` | `:839`–`:863` | `MSG_DONTWAIT` → `-EAGAIN`;置 `SOCKWQ_ASYNC_NOSPACE` 位;`add_wait_queue(sk_sleep(sk))`;循环直到 `signal_pending`(`-ERESTARTSYS`)或 `sk_wait_event(sk, &timeout, af_alg_writable(sk), &wait)` 为真(0)。`sk_wait_event` 宏(`include/net/sock.h:1225`)在睡眠前 `release_sock`、醒来后 `lock_sock`,并检测 `sk_disconnects` 变化返回 `-EPIPE` |
| `af_alg_wmem_wakeup(sk)` | `:870`–`:885` | 仅当 `af_alg_writable(sk)` 为真才唤醒;RCU 读侧取 `sk_wq`,`skwq_has_sleeper()` 时 `wake_up_interruptible_sync_poll(EPOLLIN \| EPOLLRDNORM \| EPOLLRDBAND)`,再 `sk_wake_async_rcu(sk, SOCK_WAKE_WAITD, POLL_IN)` 给 SIGIO 接收者 |
| `af_alg_wait_for_data(sk, flags, min)` | `:896`–`:927` | 同样的等待骨架,条件是 `ctx->init && (!ctx->more \|\| (min && ctx->used >= min))`(`:914`–`:917`):一条完整消息(没有 `MSG_MORE`),或者允许部分请求(`min != 0`)且已到最小长度;退出时清 `SOCKWQ_ASYNC_WAITDATA`(`:924`) |
| `af_alg_data_wakeup(sk)` | `:935`–`:952` | 仅当 `ctx->used` 非零;唤醒 `EPOLLOUT \| EPOLLRDNORM \| EPOLLRDBAND`,`sk_wake_async_rcu(sk, SOCK_WAKE_SPACE, POLL_OUT)` |

`af_alg_wmem_wakeup()` 以 `EPOLLIN` 唤醒而不是 `EPOLLOUT`,与 `af_alg_poll()` 一致:对 AF_ALG 子 socket 来说,"TX 腾出了空间"意味着 recvmsg 可以继续消费,对 poll 调用者表现为可读(§3.10)。

### 3.9 接收侧准备:areq、RX SGL、TX SGL 的移交与释放

skcipher/aead 的 `recvmsg` 把以下步骤串起来(以 `crypto/algif_skcipher.c:117`–`:198` 为例):

1. **`af_alg_wait_for_data(sk, flags, min)`**(`:896`):等到消息完整或达到最小长度。
2. **`af_alg_alloc_areq(sk, areqlen)`**(`:1181`–:`1205`):`WARN_ON_ONCE(ctx->inflight)` → `-EBUSY`;`sock_kmalloc(sk, areqlen)`;`memset` 清零;`ctx->inflight = true`;初始化 `first_rsgl.sgl.sgt.sgl`、`rsgl_list`(`:1201`–:`1202`)。
3. **`af_alg_get_rsgl(sk, msg, flags, areq, maxsize, outlen)`**(`:1220`–:`1279`):

```text
while (maxsize > len && msg_data_left(msg)):
    if (!af_alg_readable(sk)) break;                                   :1234-:1235   RX 记账不足,不再钉页
    seglen = min(maxsize - len, msg_data_left(msg));                   :1237-:1238
    seglen = min(seglen, af_alg_rcvbuf(sk));                           :1240
    rsgl = &areq->first_rsgl 或 sock_kmalloc(sizeof(*rsgl));           :1243-:1248
    rsgl->sgl.need_unpin = iov_iter_extract_will_pin(&msg->msg_iter);  :1250-:1251
    rsgl->sgl.sgt.sgl = rsgl->sgl.sgl;  :1252   list_add_tail(&rsgl->list, …)  :1255
    sg_init_table(rsgl->sgl.sgt.sgl, ALG_MAX_PAGES);                   :1257
    err = extract_iter_to_sg(&msg->msg_iter, seglen, &rsgl->sgl.sgt, ALG_MAX_PAGES, 0);   :1258-:1259
    sg_mark_end(最后一个 sg);                                           :1265
    if (areq->last_rsgl) af_alg_link_sg(&areq->last_rsgl->sgl, &rsgl->sgl);   :1268-:1269
    areq->last_rsgl = rsgl;  len += err;  atomic_add(err, &ctx->rcvused);  rsgl->sg_num_bytes = err;   :1271-:1274
*outlen = len;  return 0;
```

   `extract_iter_to_sg()`(`include/linux/uio.h:426`,实现在 `lib/iov_iter.c`)从 `msg->msg_iter` 中提取最多 `seglen` 字节到 sg 表里,钉页与否取决于 iterator 类型,所以要先问 `iov_iter_extract_will_pin()`(`include/linux/uio.h:420`)决定 `need_unpin`。`*outlen` 可能小于 `maxsize`(用户缓冲区不够或 RX 记账不足),调用者据此决定是否等待或报错。

4. **`af_alg_count_tsgl(sk, bytes)`**(`:705`–:`729`):从头遍历 `tsgl_list`,累计覆盖 `bytes` 字节所需的 sg 条目数(`sg[i].length >= bytes` 时停止,否则 `bytes -= sg[i].length`)。调用者用这个数分配 `areq->tsgl`(`sock_kmalloc(sk, count * sizeof(struct scatterlist))`,如 `crypto/algif_skcipher.c:158`)。
5. **`af_alg_pull_tsgl(sk, used, areq->tsgl)`**(`:743`–:`794`):从 `tsgl_list` 头部消费 `used` 字节。对每个 sg:`plen = min(used, sg[i].length)`;若给了 `dst`,则 `get_page(page)` 并 `sg_set_page(dst + j, page, plen, sg[i].offset)`(`:769`–:`770`,页引用从 TX 转移到请求);然后 `sg[i].length -= plen; sg[i].offset += plen; used -= plen; ctx->used -= plen`(`:774`–:`778`);sg 耗尽时 `put_page` 并 `sg_assign_page(NULL)`(`:783`–:`784`,给了 dst 时这一 put 与前面的 get 抵消,页归请求所有);整个节点耗尽后 `sock_kfree_s`(`:788`)。最后 `if (!ctx->used) ctx->merge = 0; ctx->init = ctx->more;`(`:791`–`:793`)——一条消息被完整取走后 `init` 回到 0,除非发送方还在 `MSG_MORE`。
6. **执行与完成**(algif 内部,§9.3 ⑧ 与 §10.3 ⑪)。
7. **`af_alg_free_resources(areq)`**(`:1134`–:`1144`)→ **`af_alg_free_areq_sgls(areq)`**(`:802`–:`830`):对每个 rsgl `atomic_sub(sg_num_bytes, &ctx->rcvused)`、`af_alg_free_sg(&rsgl->sgl)`(`:601`–:`613`:按 `need_unpin` 逐项 `unpin_user_page()`,动态 `sgt.sgl` 则 `kvfree`)、从链表摘除、非内嵌的 `sock_kfree_s`;然后对 `areq->tsgl` 的每一项 `put_page(sg_page(sg))`(`:822`–`:825`,与第 5 步的 `get_page` 配对),释放 `tsgl` 本身(`:828`);最后 `sock_kfree_s(sk, areq, areq->areqlen)`、`ctx->inflight = false`。

### 3.10 `poll()`:`af_alg_poll()`

`af_alg_poll(file, sock, wait)`(`:1153`–:`1171`)是 skcipher/aead 的 `proto_ops.poll`(`crypto/algif_skcipher.c:252`、`crypto/algif_aead.c:269`):

- `sock_poll_wait(file, sock, wait)` 注册等待队列;
- `if (!ctx->more || ctx->used) mask |= EPOLLIN | EPOLLRDNORM`(`:1164`–:`1165`)——消息已完整(没有 `MSG_MORE`),**或者**已经有数据可消费,就报告可读;
- `if (af_alg_writable(sk)) mask |= EPOLLOUT | EPOLLWRNORM | EPOLLWRBAND`(`:1167`–:`1168`)。

### 3.11 关闭:`af_alg_release()`、`af_alg_release_parent()`、`alg_sock_destruct()`

- **`af_alg_release(sock)`**(`:178`–:`185`)是 `alg_proto_ops.release`(`:547`)**也是**所有 algif `proto_ops.release`(如 `crypto/algif_skcipher.c:249`):只做 `sock_put(sock->sk); sock->sk = NULL`。`struct sock` 的真正释放由 socket 层在 `sk_refcnt` 归零时通过 `sk->sk_destruct` 完成。
- **父 socket**:`sk_destruct = alg_sock_destruct`(`:581`),析构时 `alg_do_release(ask->type, ask->private)`(`:552`–:`557`)→ `type->release(private)` + `module_put(type->owner)`(`:169`–:`176`;`type == NULL` 时直接返回,对应从未 bind 的 socket)。若此时仍有子 socket 存活,`sk_refcnt` 还被 `sock_hold` 顶着(`:503`–`:504`),析构会推迟到最后一个子 socket 调 `af_alg_release_parent()` 之后。
- **子 socket**:`sk_destruct` 已被 algif 替换(§3.6),其析构函数负责释放自己的 `af_alg_ctx`、用 `af_alg_pull_tsgl(sk, ctx->used, NULL)` 丢弃未消费的 TX 数据(`crypto/algif_skcipher.c:366`、`crypto/algif_aead.c:385`),最后调 `af_alg_release_parent(sk)`(§3.6)。

### 3.12 `/proc/crypto`:创建、迭代与加锁

**创建**:`crypto_init_proc()`(`crypto/proc.c:95`–:`98`)→ `proc_create_seq("crypto", 0, NULL, &crypto_seq_ops)`:父目录 `NULL` 即 `/proc` 根;`mode == 0` 由 procfs 补成只读(`fs/proc/generic.c:580`,`S_IRUGO`);`proc_create_seq` 展开为 `proc_create_seq_private(name, mode, parent, ops, 0, NULL)`(`include/linux/proc_fs.h:103`–:`104`)。它由 `crypto_algapi_init()`(`crypto/algapi.c:1119`)在 `late_initcall`(`:1135`)时调用,此时所有内置算法都已注册;`crypto_exit_proc()`(`:100`–:`103`)→ `remove_proc_entry("crypto", NULL)`。

**迭代器**(`crypto/proc.c:21`–:`38`):

```c
static void *c_start(struct seq_file *m, loff_t *pos)  __acquires_shared(&crypto_alg_sem)   /* :21-:26 */
{
	down_read(&crypto_alg_sem);
	return seq_list_start(&crypto_alg_list, *pos);      /* 按下标从头数到第 *pos 项,fs/seq_file.c:896 */
}
static void *c_next(struct seq_file *m, void *p, loff_t *pos)  __must_hold_shared(&crypto_alg_sem)   /* :28-:32 */
{
	return seq_list_next(p, &crypto_alg_list, pos);     /* 走到下一项,到表头返回 NULL,++*pos,fs/seq_file.c:917 */
}
static void *c_stop(struct seq_file *m, void *p)  __releases_shared(&crypto_alg_sem)   /* :34-:38 */
{
	up_read(&crypto_alg_sem);
}
```

`__acquires_shared`/`__must_hold_shared`/`__releases_shared` 是上下文分析注解(`include/linux/compiler-context-analysis.h:399`、`:391`、`:423`),与 `crypto/internal.h:64` 对 `crypto_alg_list` 的 `__guarded_by(&crypto_alg_sem)` 标注配套,让 sparse 能检查"遍历必须在读锁下"。锁在 `start` 与 `stop` 之间持有,即**每次 `read()` 系统调用**(seq_file 在 `seq_read_iter()` 中先调 `start`、反复 `show/next`、最后 `stop`),而不是整个文件的打开期间。

**写侧**与之配对的是 `crypto_alg_sem` 的写锁:`crypto_register_alg()`/`crypto_unregister_alg()`/`crypto_register_instance()`/`crypto_unregister_instance()`(`crypto/algapi.c:455`、`:495`、`:681`、`:731` 的 `down_write()`)以及按需创建 larval(`crypto/api.c:138`)。因此 `/proc/crypto` 永远不会看到半链接的表项,但两次 `read()` 之间表长变化时,`*pos` 下标会指向不同的算法(§1.3)。

## 4. 关键代码走读

### 4.1 `af_alg_check_restriction()`:为什么是 `-ENOENT`

```c
int af_alg_check_restriction(const char *name,                      /* crypto/af_alg.c:138 */
			     const struct af_alg_allowlist_entry allowlist[])
{
	int level = READ_ONCE(af_alg_restrict);                           /* :141 */

	if (level == 0)
		return 0;                                               /* :143-:144 */
	if (level == 1) {                                                /* :145 */
		for (const struct af_alg_allowlist_entry *ent = allowlist;
		     ent->name; ent++) {                                /* :146-:147 */
			if (strcmp(name, ent->name) == 0) {             /* :148 */
				if ((ent->flags & AF_ALG_UNPRIVILEGED) ||
				    af_alg_capable())                     /* :149-:150 */
					return 0;
				/* List contains at most one entry per name. */
				break;                                   /* :153 */
			}
		}
	}
	/* … Use -ENOENT … instead of -EACCES or -EPERM … iwd tries to bind a bunch of algorithms that it never uses. */
	return -ENOENT;                                                  /* :165 */
}
```

- 三个决策点都刻意"低调":错误码选 `-ENOENT`(让用户态库走"算法不可用"的回退路径,而不是把权限错误上报给用户)、`af_alg_capable()` 用 `ns_capable_noaudit()`(不产生审计记录)、拒绝时不打印(注释说 iwd 会尝试绑定一堆它从不使用的算法)。
- 名单比较用的是 `strcmp(name, ent->name)`,即用户传入的**原样算法名**;`cbc(aes)` 与 `cbc(armv8)` 这类驱动名不会命中 `cbc(aes)` 条目,必须用通用名绑定——与 `Documentation/crypto/userspace-if.rst:125`–`:126` "算法名与内核 API 一致、通用名按优先级选择实现"的约定相符。
- 名单匹配发生在 `crypto_alloc_*()` **之前**(`crypto/algif_skcipher.c:338` 先于 `:345`),所以被拒的算法不会触发 `request_module("crypto-…")`,也不会创建 larval。
- 这个函数本身是 `EXPORT_SYMBOL_GPL`(`:167`),但唯一的调用者是四个 algif 模块(已检索);`af_alg_restrict == 2` 不在这里处理,而在 `alg_create()`(`:565`)。

### 4.2 `alg_bind()`:`swap()` 与 `alg_do_release()` 的双向释放

```c
	err = -EBUSY;
	lock_sock(sk);
	if (atomic_read(&ask->refcnt))                                   /* crypto/af_alg.c:247-:249 */
		goto unlock;

	swap(ask->type, type);                                           /* :251 */
	swap(ask->private, private);                                     /* :252 */

	err = 0;

unlock:
	release_sock(sk);

	alg_do_release(type, private);                                   /* :259 */
```

这段代码的巧妙之处是**一个出口处理三种状态**:

| 路径 | 到达 `:259` 时局部变量 `type/private` | `alg_do_release()` 的效果 |
| --- | --- | --- |
| 首次 bind 成功 | 旧值 `NULL/NULL`(swap 后) | `type == NULL` → 直接返回(`:171`) |
| 重复 bind 成功 | 被 swap 出来的旧实例 | `old_type->release(old_private)` + `module_put(old_owner)`(`:174`–`:175`),旧实例被干净替换 |
| 已有子 socket(`-EBUSY`) | 第 ④ 步刚创建的新实例 | `new_type->release(new_private)` + `module_put(new_owner)`,新实例与第 ④ 步 `try_module_get` 取得的引用一起被释放 |

`alg_do_release()` 的另一个调用者是 `alg_sock_destruct()`(`:556`),对未 bind 的父 socket 来说 `type == NULL`,同一处 `if (!type) return;` 兜底。

### 4.3 `af_alg_accept()`:`-ENOKEY` 与 nokey 路径

```c
	newsock->ops = type->ops;                                        /* crypto/af_alg.c:493 */
	err = type->accept(ask->private, sk2);                           /* :494 */

	nokey = err == -ENOKEY;                                          /* :496 */
	if (nokey && type->accept_nokey)
		err = type->accept_nokey(ask->private, sk2);             /* :497-:498 */

	if (err)
		goto unlock;                                             /* :500-:501 */

	if (atomic_inc_return_relaxed(&ask->refcnt) == 1)
		sock_hold(sk);                                           /* :503-:504 */
	if (nokey) {
		atomic_inc(&ask->nokey_refcnt);
		atomic_set(&alg_sk(sk2)->nokey_refcnt, 1);                /* :505-:507 */
	}
	alg_sk(sk2)->parent = sk;
	alg_sk(sk2)->type = type;                                        /* :509-:510 */

	newsock->state = SS_CONNECTED;                                   /* :512 */

	if (nokey)
		newsock->ops = type->ops_nokey;                          /* :514-:515 */
```

- `-ENOKEY` 是**类型回调之间**的约定:hash(`crypto/algif_hash.c:472`)、skcipher(`:419`)、aead(`:437`)的 `accept` 在父 socket 没有 `setkey` 时返回它,并各自提供 `accept_nokey`/`ops_nokey`;rng 两者都没有(`crypto/algif_rng.c:323`–`:334`),所以对 rng 来说 nokey 路径不可达。
- `nokey_refcnt` 的用途只有一个:让 `alg_setsockopt()` 的 `refcnt != nokey_refcnt` 判定(`:420`)在"只有 nokey 子 socket"时放行,允许用户先 accept 再补密钥。nokey 子 socket 的 `ops_nokey` 以 `*_check_key()` 开头,父 socket 仍无密钥时返回 `-ENOKEY`(`crypto/algif_skcipher.c:290`–`:300`),父 socket 一旦设了密钥,**新的** accept 走正常路径,而旧 nokey 子 socket 的 `ops` 不会再变。
- `newsock->ops = type->ops` 先于 `type->accept` 赋值,是因为 accept 失败时 socket 层会调用 `newsock->ops->release`(即 `af_alg_release`,`:493` 之后 `sock_init_data()` 已把 `newsock->sk` 设为 `sk2`)来回收 `sk2`(由 `:489`–`:491` 的注释与 `net/socket.c` 的 accept 错误路径推断)。

### 4.4 `af_alg_sendmsg()`:merge、`sg_mark_end` 与 `ctx->more`

`ctx->merge` 与 `sg_mark_end` 是两个容易混淆的机制:

- **`ctx->merge`** 回答"能否把下一段数据直接续写到最后一页的尾部"。它只在两种情况下为真:续写分支里页尾仍未对齐(`(sg->offset + sg->length) & (PAGE_SIZE - 1) != 0`,`:1051`),或逐页拷贝分支的最后一页没写满(`plen & (PAGE_SIZE - 1)`,`:1111`)。主循环每次进入非续写分支前都先把它清零(`:1060`),`af_alg_pull_tsgl()` 在 TX 清空时也清零(`:792`)——因为那时"最后一页"已经不存在了。
- **`sg_mark_end()`** 标记 scatterlist 的结束位,供 `sg_last()`/`for_each_sg()` 等标准遍历停止。主循环只在 `size == 0` 时对最后一个 sg 打标记(`:1113`–`:1114`);节点内继续写入前,上一轮留下的 end 标记由 `:1079` 的 `sg_unmark_end()` 去掉;跨节点的链接由 `af_alg_alloc_tsgl()` 在新节点分配时完成(`:686`–`:687`:旧节点最后一项 `sg_unmark_end` + `sg_chain` 到新节点)。于是任意时刻,从 `tsgl_list` 第一个节点的 `sg[0]` 出发沿链遍历,都能在正确的位置停下来。
- **`ctx->more`** 在函数**末尾**才更新(`:1119`),而 `ctx->init` 在主循环**之前**就置 1(`:1021`)。因此一条带 `MSG_MORE` 的 sendmsg 之后,`af_alg_wait_for_data()` 的条件 `ctx->init && !ctx->more` 为假,recvmsg 会阻塞;下一条不带 `MSG_MORE` 的 sendmsg 把 `more` 清零后,recvmsg 才被 `af_alg_data_wakeup()` 唤醒并看到完整消息。

### 4.5 `af_alg_pull_tsgl()`:页面引用的移交

```c
			size_t plen = min_t(size_t, used, sg[i].length);             /* crypto/af_alg.c:757 */
			struct page *page = sg_page(sg + i);

			if (!page)
				continue;                                        /* :760-:761   被 memcpy 失败清空的项 */

			/*
			 * Assumption: caller created af_alg_count_tsgl(len)
			 * SG entries in dst.
			 */                                                   /* :763-:766 */
			if (dst && plen) {                                         /* :767-:772 */
				/* reassign page to dst */
				get_page(page);
				sg_set_page(dst + j, page, plen, sg[i].offset);
				j++;
			}

			sg[i].length -= plen;                                      /* :774 */
			sg[i].offset += plen;
			used -= plen;
			ctx->used -= plen;

			if (sg[i].length)                                          /* :780-:781 本 sg 只消费了一部分 */
				return;

			put_page(page);                                            /* :783   与 alloc_page 配对;有 dst 时被 get_page 抵消 */
			sg_assign_page(sg + i, NULL);
```

- 页所有权的转移靠 `get_page()` + `put_page()` 的配对完成:请求侧多了一个引用,TX 侧的引用随 sg 耗尽归还。`sg_set_page(dst + j, page, plen, sg[i].offset)` 把**当前偏移**带上,所以部分消费过的 sg 也能正确移交。
- 注释里的 "Assumption" 是一个隐式契约:`dst` 必须有至少 `af_alg_count_tsgl(sk, used)` 个条目。调用者都遵守(`crypto/algif_skcipher.c:155`–`:158`、`crypto/algif_aead.c:171`)。
- `return` 发生在"当前 sg 还剩数据"时,意味着传入的 `used` 正好落在某个 sg 中间;此时该 sg 的 `offset` 已前移、`length` 已缩短,下次 pull 从它继续。
- `ctx->init = ctx->more`(`:793`)只在 `used` 把 TX 全部取空后才有意义:`ctx->used == 0` 时 `tsgl_list` 必为空,消息边界到达,`init` 重置为"发送方是否还在继续"。
- `af_alg_pull_tsgl(sk, ctx->used, NULL)` 在子 socket 析构时被用来**丢弃**剩余 TX 数据(§3.11):`dst == NULL` 时只做消费与 `put_page`。

### 4.6 `c_show()`:公共字段、larval、`cra_type->show` 与 cipher 回退

```c
static int c_show(struct seq_file *m, void *p)                      /* crypto/proc.c:40 */
{
	struct crypto_alg *alg = list_entry(p, struct crypto_alg, cra_list);   /* :42 */

	seq_printf(m, "name         : %s\n", alg->cra_name);                 /* :44 */
	seq_printf(m, "driver       : %s\n", alg->cra_driver_name);         /* :45 */
	seq_printf(m, "module       : %s\n", module_name(alg->cra_module)); /* :46 */
	seq_printf(m, "priority     : %d\n", alg->cra_priority);             /* :47 */
	seq_printf(m, "refcnt       : %u\n", refcount_read(&alg->cra_refcnt));  /* :48 */
	seq_printf(m, "selftest     : %s\n", (alg->cra_flags & CRYPTO_ALG_TESTED) ? "passed" : "unknown");   /* :49-:51 */
	seq_printf(m, "internal     : %s\n", str_yes_no(alg->cra_flags & CRYPTO_ALG_INTERNAL));              /* :52-:53 */
	if (fips_enabled)
		seq_printf(m, "fips         : %s\n", str_no_yes(alg->cra_flags & CRYPTO_ALG_FIPS_INTERNAL));   /* :54-:56 */

	if (alg->cra_flags & CRYPTO_ALG_LARVAL) {                           /* :58 */
		seq_printf(m, "type         : larval\n");
		seq_printf(m, "flags        : 0x%x\n", alg->cra_flags);
		goto out;
	}

	if (alg->cra_type && alg->cra_type->show) {                         /* :64 */
		alg->cra_type->show(m, alg);
		goto out;
	}

	switch (alg->cra_flags & CRYPTO_ALG_TYPE_MASK) {                    /* :69 */
	case CRYPTO_ALG_TYPE_CIPHER:                                         /* :70 */
		seq_printf(m, "type         : cipher\n");
		seq_printf(m, "blocksize    : %u\n", alg->cra_blocksize);
		seq_printf(m, "min keysize  : %u\n", alg->cra_cipher.cia_min_keysize);
		seq_printf(m, "max keysize  : %u\n", alg->cra_cipher.cia_max_keysize);
		break;
	default:
		seq_printf(m, "type         : unknown\n");
		break;
	}

out:
	seq_putc(m, '\n');                                                   /* :84 */
	return 0;
}
```

逐字段说明:

| 字段 | 来源 | 备注 |
| --- | --- | --- |
| `name` / `driver` | `cra_name` / `cra_driver_name` | 通用名与实现名,见 [01-crypto-core.md](./01-crypto-core.md) §1 |
| `module` | `module_name(alg->cra_module)` | `include/linux/module.h:734`:`cra_module == NULL`(内置算法的 `THIS_MODULE`)显示 `kernel`;`!CONFIG_MODULES` 时恒为 `kernel`(`:840`) |
| `priority` | `cra_priority` | 同名算法按此选择实现 |
| `refcnt` | `refcount_read(&alg->cra_refcnt)` | 注册表占 1(§1.3);自测 larval 为 1(`crypto/algapi.c:293`),按名查找时创建的 larval 为 2(`crypto/api.c:136`);实例被销毁时 `crypto_destroy_instance()` 把它置为 `-1` 作"待释放"哨兵(`crypto/algapi.c:93`、`:100`),此时实例已被 `list_del_init()` 移出表(`:150`),不会再出现在 `/proc/crypto` 里 |
| `selftest` | `CRYPTO_ALG_TESTED`(`include/linux/crypto.h:67`) | 自测通过为 `passed`,否则 `unknown`;自测失败的算法也留在表里,仍是 `unknown`([01-crypto-core.md](./01-crypto-core.md) §4.3) |
| `internal` | `CRYPTO_ALG_INTERNAL`(`include/linux/crypto.h:83`) | 内部实现(`__` 前缀,如 `__aes_gcm_p10`),默认查找不选它;`str_yes_no()` 在 `include/linux/string_choices.h:80` |
| `fips` | `CRYPTO_ALG_FIPS_INTERNAL`(`include/linux/crypto.h:134`),**仅当 `fips_enabled`**(`include/linux/fips.h:6`,`!CONFIG_CRYPTO_FIPS` 时为常量 0,`:12`) | 用 `str_no_yes()` 取反:置位表示"未获 FIPS 批准、仅可作内部构件",显示 `no` |
| `type : larval` | `CRYPTO_ALG_LARVAL`(`include/linux/crypto.h:41`) | 测试/等待中的占位算法(`crypto/algapi.c:335`、`crypto/api.c:126`),只输出 `flags` |
| 类型化字段 | `alg->cra_type->show` | 11 种前端各自的 `show` 回调(§4.7;单块 cipher 没有 `show`,由 proc.c 自己打印);函数标 `__maybe_unused`,`crypto_*_type.show` 的赋值被 `#ifdef CONFIG_PROC_FS` 包住(如 `crypto/skcipher.c:612`–`:614`),无 procfs 时不赋值也不报未使用 |
| `type : cipher` 回退 | `cra_type == NULL` 且 `CRYPTO_ALG_TYPE_MASK == CRYPTO_ALG_TYPE_CIPHER` | 单块 cipher 是唯一 `cra_type == NULL` 的类型([01-crypto-core.md](./01-crypto-core.md) §2;`crypto/algapi.c:50` 的检查也依赖这一点),由 proc.c 自己输出 `blocksize`/`min keysize`/`max keysize` |
| `type : unknown` | 其它 `cra_type == NULL` 的类型位 | 理论分支;`crypto_check_alg()` 不接受 `cra_type == NULL` 的非 cipher 算法(`crypto/algapi.c:50` 起的检查,由代码推断) |

注意 `seq_printf()`/`seq_puts()` 的返回值全部被忽略:seq_file 会在缓冲区溢出时回滚 `m->count` 并在下次 `read()` 重发同一条记录,所以单条记录要么完整出现要么不出现。

### 4.7 `/proc/crypto` 的 `type` 行速查

`c_show()` 对非 larval 算法只自己打印 cipher;其它类型的 `type` 行与类型化字段来自各前端的 `show`:

| `type` 行 | `show` 回调 | 其它类型化字段 | 条件 |
| --- | --- | --- | --- |
| `cipher` | `crypto/proc.c:70`–`:77`(回退分支) | `blocksize`、`min keysize`、`max keysize` | `cra_type == NULL` |
| `skcipher` | `crypto_skcipher_show`(`crypto/skcipher.c:573`,`type` 行 `:578`) | `async`、`blocksize`、`min/max keysize`、`ivsize`、`chunksize`、`walksize`、`statesize` | `CONFIG_PROC_FS` |
| `lskcipher` | `crypto_lskcipher_show`(`crypto/lskcipher.c:252`,`:257`) | `blocksize`、`min/max keysize`、`ivsize`、`chunksize`、`statesize`(无 `async`/`walksize`) | 同上 |
| `shash` | `crypto_shash_show`(`crypto/shash.c:347`,`:352`) | `blocksize`、`digestsize` | 同上 |
| `ahash` | `crypto_ahash_show`(`crypto/ahash.c:802`,`:805`) | `async`、`blocksize`、`digestsize` | 同上 |
| `aead` | `crypto_aead_show`(`crypto/aead.c:152`,`:157`) | `async`、`blocksize`、`ivsize`、`maxauthsize`、`geniv`(恒 `<none>`) | 同上 |
| `rng` | `crypto_rng_show`(`crypto/rng.c:77`,`:80`) | `seedsize` | 同上 |
| `akcipher` / `kpp` / `sig` | `crypto_akcipher_show`(`crypto/akcipher.c:47`)、`crypto_kpp_show`(`crypto/kpp.c:30`)、`crypto_sig_show`(`crypto/sig.c:47`) | 无 | 同上 |
| `acomp` / `scomp` | `crypto_acomp_show`(`crypto/acompress.c:61`)、`crypto_scomp_show`(`crypto/scompress.c:59`) | 无 | 同上 |
| `larval` | `crypto/proc.c:58`–:`62` | `flags` | 自测占位 |

各前端的 `show` 都是 `static void __maybe_unused` 并在 `#ifdef CONFIG_PROC_FS` 下挂到 `crypto_*_type.show` 上(如 `crypto/skcipher.c:612`–`:614`),`CRYPTO_ALG_TYPE_MASK` 的低 4 位决定算法属于哪一类(`include/linux/crypto.h:24`–`:37`);[02-crypto-skcipher.md](./02-crypto-skcipher.md) §7、[04-crypto-hash.md](./04-crypto-hash.md) §5、[06-crypto-asymmetric.md](./06-crypto-asymmetric.md) §6、[08-crypto-rng.md](./08-crypto-rng.md) §5、[09-crypto-acomp.md](./09-crypto-acomp.md) §4.8 分别解释了各自的字段。

## 5. 配置与开关

| Kconfig / 参数 | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_CRYPTO_USER_API` | `crypto/Kconfig:1245`,`tristate`,无提示 | 编译 `crypto/af_alg.o`(`crypto/Makefile:168`);由下面四个 `select`。菜单标题 "Userspace interface (deprecated)" 在 `:1243` |
| `CONFIG_CRYPTO_USER_API_HASH` | `:1248` | `algif_hash.o`(`crypto/Makefile:169`),`select CRYPTO_HASH`;`hash` 类型与 14 项白名单 |
| `CONFIG_CRYPTO_USER_API_SKCIPHER` | `:1267` | `algif_skcipher.o`(`:170`),`select CRYPTO_SKCIPHER`;`skcipher` 类型与 14 项白名单 |
| `CONFIG_CRYPTO_USER_API_RNG` | `:1288` | `algif_rng.o`(`:171`),`select CRYPTO_RNG`;`rng` 类型,**白名单为空** |
| `CONFIG_CRYPTO_USER_API_RNG_CAVP` | `:1306`,`bool` | 给 `algif_rng` 加上 `setentropy` 与 CAVP 测试 ops(`crypto/algif_rng.c:199`–`:201`,`:328`–`:330`),于是 `alg_setsockopt()` 的 `ALG_SET_DRBG_ENTROPY` 分支才可达 |
| `CONFIG_CRYPTO_USER_API_AEAD` | `:1318` | `algif_aead.o`(`crypto/Makefile:172`),`select CRYPTO_AEAD`/`CRYPTO_SKCIPHER`;`aead` 类型与 `ccm(aes)` 白名单 |
| `CONFIG_CRYPTO_USER_API_ENABLE_OBSOLETE` | `:1339`,`bool`,默认 `y` | 允许选择已被内核淘汰、只剩用户态还在用的算法(菜单说明 `:1340`–`:1344`) |
| `CONFIG_CRYPTO_USER` | `crypto/Kconfig:157` | Netlink `crypto_user.o`(`crypto/Makefile:73`),§12;与 `/proc/crypto` 读同一张表,并决定各前端 `report` 回调是否挂上 |
| `CONFIG_CRYPTO_BENCHMARK` | `crypto/Kconfig:248`,`tristate`,`depends on m \|\| EXPERT` | `tcrypt.o`(`crypto/Makefile:167`),§13;内置时每次启动在 `late_initcall` 跑一遍 mode 1–199 的全部自测 |
| `CONFIG_PROC_FS` | — | `crypto_algapi-$(CONFIG_PROC_FS) += proc.o`(`crypto/Makefile:14`);关闭时 `crypto_init_proc()`/`crypto_exit_proc()` 为空(`crypto/internal.h:95`–:`98`),各前端 `*_show` 因 `__maybe_unused` 不报未使用 |
| `CONFIG_KEYS` | — | 决定 `alg_setkey_by_key_serial()` 是真实实现(`crypto/af_alg.c:287`–`:398`)还是 `-ENOPROTOOPT` 桩(`:400`–:`409`) |
| `CONFIG_ENCRYPTED_KEYS` / `CONFIG_TRUSTED_KEYS` | — | `IS_REACHABLE()`(`:369`、`:372`):未选中时 `"encrypted"`/`"trusted"` 类型的 key 走到 `-ENOPROTOOPT` |
| `CONFIG_CRYPTO_FIPS` | — | `fips_enabled` 是否可非零(`include/linux/fips.h:6`、`:12`),决定 `/proc/crypto` 是否有 `fips` 列 |
| sysctl `/proc/sys/crypto/af_alg_restrict` | `crypto/af_alg.c:32`(默认 1),`:34`–:`44` | 0/1/2 三档,§3.3;`READ_ONCE` 每次 bind/create 重读,即时生效 |
| `net.core.optmem_max` | 默认 `128 * 1024`(`net/core/net_namespace.c:401`),`net/core/sysctl_net_core.c:704` | `sock_kmalloc()` 的上限(`net/core/sock.c:2905`),约束每个 AF_ALG socket 的 tsgl/rsgl/areq/密钥副本总量 |
| `net.core.wmem_default` / `rmem_default` | `net/core/sock.c:289`–:`290` | 新建 socket 的 `sk_sndbuf`/`sk_rcvbuf` 初值(`:3768`–:`3769`),决定 `af_alg_sndbuf()`/`af_alg_rcvbuf()` 的预算;也可对单个 socket 用 `SO_SNDBUF`/`SO_RCVBUF` 调整 |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph 用户态
        APP["iwd / cryptsetup / bluez / libkcapi 等<br/>(Documentation/crypto/userspace-if.rst 列出的已知用户)"]
    end
    subgraph socket["socket 层"]
        NF["net/socket.c:sock_register / __sock_create<br/>request_module(net-pf-38)"]
        SK["net/core/sock.c:sk_alloc / sock_init_data<br/>sock_kmalloc / sock_kfree_s / sock_kzfree_s<br/>sk_wait_event / sk_sleep"]
        LSM["security/security.c:security_sock_graft / security_sk_clone"]
    end
    subgraph 本篇
        AF["crypto/af_alg.c"]
        PR["crypto/proc.c"]
    end
    subgraph algif["algif_*.c(§8–§11)"]
        H["algif_hash.c"];S["algif_skcipher.c"];E["algif_aead.c"];R["algif_rng.c"]
    end
    subgraph core["Crypto API(01 篇)"]
        API["crypto/api.c:crypto_alg_list / crypto_alg_sem<br/>crypto_alg_mod_lookup"]
        ALG["crypto/algapi.c:注册/注销、crypto_algapi_init"]
        FE["各前端 show 回调"]
    end
    subgraph 基础设施
        KEYS["密钥服务:lookup_user_key / user_key_payload_locked 等"]
        SYSCTL["kernel/sysctl.c、fs/proc/proc_sysctl.c"]
        SEQ["fs/seq_file.c、fs/proc/generic.c"]
        IOV["lib/iov_iter.c:extract_iter_to_sg"]
        KMOD["kernel/module/kmod.c:request_module"]
    end
    APP -- "socket/bind/accept/setsockopt" --> NF --> AF
    H -- "af_alg_register_type(algif_type_hash)" --> AF
    S -- "af_alg_register_type(algif_type_skcipher)" --> AF
    E -- "af_alg_register_type(algif_type_aead)" --> AF
    R -- "af_alg_register_type(algif_type_rng)" --> AF
    AF -- "alg_bind → type->bind → af_alg_check_restriction" --> H
    AF -- "alg_bind → type->bind → af_alg_check_restriction" --> S
    AF -- "alg_bind → type->bind → af_alg_check_restriction" --> E
    AF -- "alg_bind → type->bind → af_alg_check_restriction" --> R
    AF -- "request_module(algif-*)" --> KMOD
    KMOD --> H
    KMOD --> S
    KMOD --> E
    KMOD --> R
    AF --> SK
    AF --> LSM
    AF -- "ALG_SET_KEY_BY_KEY_SERIAL" --> KEYS
    AF -- "register_sysctl(crypto)" --> SYSCTL
    S -- "af_alg_sendmsg / get_rsgl / pull_tsgl / …" --> AF
    E -- "af_alg_sendmsg / get_rsgl / pull_tsgl / …" --> AF
    H -- "af_alg_accept / release_parent / free_sg" --> AF
    R -- "af_alg_accept / release_parent" --> AF
    H -- "crypto_alloc_ahash(name, 0, AF_ALG_CRYPTOAPI_MASK)" --> API
    S -- "crypto_alloc_skcipher(name, 0, mask)" --> API
    E -- "crypto_alloc_aead(name, 0, AF_ALG_CRYPTOAPI_MASK)" --> API
    R -- "crypto_alloc_rng(name, 0, AF_ALG_CRYPTOAPI_MASK)" --> API
    ALG -- "crypto_init_proc()" --> PR
    PR -- "down_read(crypto_alg_sem) + seq_list_*" --> API
    PR -- "cra_type->show" --> FE
    PR --> SEQ
    AF -- "extract_iter_to_sg" --> IOV
```

| 交互对象 | 关系 | 代码依据 |
| --- | --- | --- |
| `crypto/algif_hash.c`、`algif_skcipher.c`、`algif_aead.c`、`algif_rng.c` | **提供者 ↔ 消费者**:它们用 `af_alg_register_type()` 把类型挂进 `alg_types`,又在 bind 时调用 `af_alg_check_restriction()`;数据面全部建立在 `af_alg_sendmsg()`、`af_alg_get_rsgl()`、`af_alg_count_tsgl()`、`af_alg_pull_tsgl()`、`af_alg_alloc_areq()`、`af_alg_free_resources()`、`af_alg_wait_for_data()`、`af_alg_wmem_wakeup()`、`af_alg_poll()`、`af_alg_accept()`、`af_alg_release()`、`af_alg_release_parent()`、`af_alg_free_sg()` 之上 | §1.4 列出了每个调用点;`EXPORT_SYMBOL_GPL` 位于 `crypto/af_alg.c:109`、`:130`、`:167`、`:186`、`:202`、`:524`、`:614`、`:730`、`:795`、`:886`、`:928`、`:1128`、`:1145`、`:1172`、`:1206`、`:1280` |
| `crypto/api.c`、`crypto/algapi.c` | `proc.c` 遍历 `crypto_alg_list`(`crypto/api.c:26`)并持 `crypto_alg_sem`(`:28`,声明在 `crypto/internal.h:63`–`:64`);`crypto_init_proc()`/`crypto_exit_proc()` 由 `crypto_algapi_init()`/`crypto_algapi_exit()` 调用(`crypto/algapi.c:1121`、`:1128`);AF_ALG 侧经各类型的 `crypto_alloc_*()` 间接使用 [01-crypto-core.md](./01-crypto-core.md) 的查找与实例化 | `crypto/algapi.c:339`、`:345`、`crypto/api.c:142`(表项插入点,决定 `/proc/crypto` 顺序) |
| 各前端(`skcipher.c`、`lskcipher.c`、`shash.c`、`ahash.c`、`aead.c`、`rng.c`、`akcipher.c`、`kpp.c`、`sig.c`、`acompress.c`、`scompress.c`) | 提供 `crypto_*_type.show`,`c_show()` 经 `alg->cra_type->show` 分派 | §4.7 |
| `net/socket.c`、`net/core/sock.c`、`include/net/sock.h` | `sock_register()`(`net/socket.c:3333`)、`__sock_create()` 的 `request_module("net-pf-%d")`(`:1657`)、`__sys_bind()` 的地址拷贝(`:1959`、`:1972`)、`sk_alloc()`(`net/core/sock.c:2306`)、`sock_init_data()`(`:3831`)、`proto_register()`(`:4265`)、`sock_kmalloc()` 一族(`:2905`–`:2963`)、`sk_wait_event()` 宏(`include/net/sock.h:1225`)、`skwq_has_sleeper()`(`:2444`) | §3.1、§3.4、§3.8 |
| `security/security.c` | `security_sock_graft()`(`:4571`)、`security_sk_clone()`(`:4530`)让子 socket 继承父 socket 的 LSM 上下文;`Documentation/crypto/userspace-if.rst:91`–`:92` 建议用 SELinux 限制 AF_ALG | `crypto/af_alg.c:486`–`:487` |
| 密钥服务(`security/keys/`) | `lookup_user_key()`、`user_key_payload_locked()`、`dereference_key_locked()`,`<keys/*-type.h>` 的三个 payload 结构 | `crypto/af_alg.c:331`–`:339`、`:289`–:`327` |
| `kernel/sysctl.c`、`fs/proc/proc_sysctl.c` | `register_sysctl()` 创建 `/proc/sys/crypto/af_alg_restrict`,`proc_dointvec_minmax` + `SYSCTL_ZERO`/`SYSCTL_TWO` 限定取值 | `crypto/af_alg.c:1286`;`include/linux/sysctl.h:296`、`:41`、`:43` |
| `fs/seq_file.c`、`fs/proc/generic.c` | `seq_list_start()`/`seq_list_next()` 按下标遍历;`proc_create_seq()` 创建只读文件 | `fs/seq_file.c:896`、`:917`;`fs/proc/generic.c:580`、`:640` |
| `lib/iov_iter.c`、`include/linux/uio.h` | `extract_iter_to_sg()`、`iov_iter_extract_will_pin()`:`af_alg_get_rsgl()` 钉页的依据 | `include/linux/uio.h:420`、`:426` |
| `kernel/module/kmod.c` | `request_module("algif-%s")` 的执行者;`-`/`_` 归一化由用户态 modprobe 完成 | `kernel/module/kmod.c:72`、`:132` |
| `crypto/crypto_user.c`、`crypto/tcrypt.c` | 同属"用户态与控制面"主题,分别见 §12、§13;前者在 `crypto_alg_sem` 读锁下遍历同一张表(`crypto/crypto_user.c:36(crypto_alg_match)`,锁在 `:40`–`:42`),写操作再拿写锁;后者是 `alg_test()` 最大的显式调用者 | §12.4、§12.9、§13.4;另见 [01-crypto-core.md](./01-crypto-core.md) §5 的 `CONFIG_CRYPTO_USER` |

## 7. 注意事项与已知坑

1. **`af_alg_restrict` 默认为 1,且 rng 名单为空。** 升级到 v7.3+ 后依赖 AF_ALG rng 的程序会从 bind() 收到 `-ENOENT`;`Documentation/admin-guide/sysctl/crypto.rst:23`–`:44` 给出三档语义。想让容器内 root 也能绑定非 `AF_ALG_UNPRIVILEGED` 的算法,必须给它**初始用户命名空间**的 `CAP_NET_ADMIN`(`crypto/af_alg.c:134`),或者把 sysctl 调成 0。
2. **`-ENOENT` 的三种来源不可区分。** 类型名不存在(`:237`)、算法被限制(`:165`)、`crypto_alloc_*()` 找不到算法(各 `bind` 回调的返回值)都给用户态同一个错误码;排查时先 `cat /proc/crypto` 确认算法已注册,再看 sysctl 与权限。
3. **一条完整消息只能有一条。** 不带 `MSG_MORE` 的 sendmsg 之后,必须先 recvmsg 把数据取走(`af_alg_pull_tsgl()` 清空 `ctx->used`),否则下一次 sendmsg 得到 `-EINVAL`(`:1011`–`:1014`)。`ctx->write` 另外保证同一子 socket 不会并发 sendmsg(`:1005`)。
4. **`af_alg_alloc_areq()` 对同一子 socket 非重入。** `ctx->inflight` 为真时 `WARN_ON_ONCE` + `-EBUSY`(`:1188`–`:1189`);algif 的 recvmsg 在拿到 areq 后必须以 `af_alg_free_resources()` 收尾(成功、失败、同步与异步路径皆然,`crypto/algif_skcipher.c:198`、`:215`)。
5. **`af_alg_count_tsgl()` 与 `af_alg_pull_tsgl()` 必须成对使用同一 `used`。** `pull` 假定 `dst` 至少有 `count(len)` 项(`:763`–`:766` 注释);`count` 对 `bytes == 0` 返回 0(`:713`),调用者要自行处理空消息。
6. **`af_alg_get_rsgl()` 可能钉得比请求少。** `*outlen` 受用户缓冲区长度、`af_alg_readable()` 与 `af_alg_rcvbuf()` 三重限制(`:1234`–:`1240`);调用者必须自己处理这种情况:`algif_aead` 在 `usedpages < outlen` 时按差额**减少本次处理的输入**,让输出装得下,只有剩余输入连一个 tag 都不够时才 `-EINVAL`(`crypto/algif_aead.c:154`–`:163`)。已钉的页由 `af_alg_free_resources()` 统一归还。
7. **`sock_kmalloc()` 的预算是每 socket 的。** `optmem_max` 默认 128 KiB(`net/core/net_namespace.c:401`);一个 `af_alg_tsgl` 节点约 4 KiB(`:677`),一个 `af_alg_async_req` 含子算法 reqsize,一个 rsgl 含 `17` 个 sg。大消息会分配多个 tsgl 节点但每个节点只有 ~4 KiB,真正限制 TX 总量的是 `sk_sndbuf`(`af_alg_sndbuf()`),`optmem_max` 限制的是节点数与请求对象。
8. **`/proc/crypto` 的 `refcnt` 要减 1 才是 tfm 数**(`crypto/algapi.c:62`;larval 例外,见 §4.6);`selftest : unknown` 不一定表示自测失败,也可能是 `CONFIG_CRYPTO_SELFTESTS` 关闭或尚未运行([01-crypto-core.md](./01-crypto-core.md) §4.3)。
9. **`/proc/crypto` 两次 read 之间表可能变化。** seq_file 的位置是下标,不是算法名;脚本应一次读完(默认 seq_file 缓冲区不够时会分多次 read,但每次 read 内部持锁,单条记录不会撕裂)。
10. **`AF_ALG_CRYPTOAPI_MASK` 排除了所有异步实现。** 这意味着 `/proc/crypto` 里标 `async : yes` 的算法(如 `cryptd(...)`、硬件驱动的异步包装)无法通过 AF_ALG 使用(唯一例外是 skcipher 的 `cbc(paes)`,§3.4);这是刻意的——AF_ALG 的 recvmsg 是同步等待模型,而且官方已决定只放行软件实现(`Documentation/crypto/userspace-if.rst:85`–`:87`)。
11. **父 socket 不会变成 `SS_CONNECTED`。** `alg_bind()`/`alg_setsockopt()` 里的 `sock->state == SS_CONNECTED` 检查(`:214`、`:432`、`:443`、`:450`)对父 socket 恒为假(只有子 socket 在 `:512` 被置为 `SS_CONNECTED`),属于防御性代码;真正阻止重复操作的是 `ask->refcnt`。
12. **`alg_setsockopt()` 的 `-ENOPROTOOPT` 与 `type->setkey == NULL`。** rng 类型有 `setkey`(`crypto/algif_rng.c:327`,用作种子),hash/skcipher/aead 也有;但 `setauthsize` 只有 aead 有(`crypto/algif_aead.c:436`),`setentropy` 只有开了 CAVP 的 rng 有——对其它类型用这些选项名会得到 `-ENOPROTOOPT`(`:426`、`:445`、`:452`)。
13. **密钥与参数必须对父 fd 设置,不是 accept 返回的子 fd。** `Documentation/crypto/userspace-if.rst:411`–`:413` 写的是 "setsockopt 必须用 accept 返回的 fd",但 v7.3.9 里只有 `alg_proto_ops` 定义了 `setsockopt`(`:548`),algif 的 `proto_ops` 都没有这一项;对子 fd 调用会落到 `do_sock_setsockopt()` 的 `!ops->setsockopt` 分支得到 `-EOPNOTSUPP`(`net/socket.c:2394`–`:2395`)。父 fd 在 accept 后依然可用的前提是没有带密钥的子 socket(§3.5 的 `-EBUSY` 规则)。

## 8. `crypto/algif_hash.c`:`"hash"` 类型——同步钉页、`MSG_MORE` 续算与 accept 克隆

> **对应源码**:`crypto/algif_hash.c`(494 行,`MODULE_DESCRIPTION("Userspace interface for hash algorithms")`,`crypto/algif_hash.c:493`)、`include/crypto/if_alg.h`、`include/crypto/hash.h`、`crypto/ahash.c`、`lib/iov_iter.c`、`Documentation/crypto/userspace-if.rst:167`–`:206`(Message Digest API)。

### 8.1 文件定位与白名单

`algif_hash.c` 是 `"hash"` 类型的全部实现,也是四个 algif 中**唯一在 `sendmsg` 里就完成计算**的类型。它与 skcipher/aead 的根本区别在于没有 TX SGL:`af_alg_sendmsg()` 完全不被使用,用户页由 `extract_iter_to_sg()` 直接钉进 `ctx->sgl`(`crypto/algif_hash.c:81(hash_sendmsg)`,调用在 `:137`–`:138`),一次 `crypto_ahash_*()` 调用就地完成,随后 `af_alg_free_sg()` 解钉(`:178`)。`recvmsg` 只是把算好的摘要拷回用户态。

| 项 | 位置 | 说明 |
| --- | --- | --- |
| 白名单 `hash_allowlist[]` | `crypto/algif_hash.c:19`–`:35` | 14 项:`cmac(aes)`(iwd、bluez)、`hmac(md5/sha1/sha224/sha256/sha384/sha512)`、`md4`、`md5`、`sha1`、`sha224`、`sha256`、`sha384`、`sha512`(iwd);**只有 `sha1` 带 `AF_ALG_UNPRIVILEGED`**(`:29`,注释 "iwd, iproute2 < 7.0") |
| 类型对象 `algif_type_hash` | `:468` | `bind/release/setkey/accept/accept_nokey/ops/ops_nokey` 七个回调齐全;`name = "hash"`(`:476`) |
| 模块入口 | `:480(algif_hash_init)`、`:485(algif_hash_exit)` | `af_alg_register_type()`/`af_alg_unregister_type()`,退出时 `BUG_ON(err)`(`:488`) |
| Kconfig / Makefile | `CONFIG_CRYPTO_USER_API_HASH`(`crypto/Kconfig:1248`)/ `crypto/Makefile:169` | `select CRYPTO_HASH`;由 bind 时的 `request_module("algif-hash")` 按需加载(§3.2) |

### 8.2 `struct hash_ctx`:不嵌入 `af_alg_ctx` 的子 socket 上下文

```c
struct hash_ctx {                         /* crypto/algif_hash.c:37 */
	struct af_alg_sgl sgl;            /* :38  一次 sendmsg 迭代钉住的页(≤ ALG_MAX_PAGES) */
	u8 *result;                       /* :40  摘要缓冲区,digestsize 字节,惰性分配 */
	struct crypto_wait wait;          /* :42  同步等待异步 ahash 完成 */
	unsigned int len;                 /* :44  含尾部请求上下文的总分配长度 */
	bool more;                        /* :45  上一条消息是否带 MSG_MORE */
	struct ahash_request req;         /* :47  请求对象内嵌在 ctx 里(不是 areq) */
};
```

- 分配发生在 `hash_accept_parent_nokey()`(`:432`):`len = sizeof(*ctx) + crypto_ahash_reqsize(tfm)`(`:437`),`sock_kmalloc()` 后 `memset` 清零,`crypto_init_wait()`(`:445`),`ask->private = ctx`(`:447`),`ahash_request_set_tfm(&ctx->req, tfm)`(`:449`)——**绑定的 tfm 是父 socket 的 `pask->private`**,所有子 socket 共享同一个 `crypto_ahash`,这正是 `CRYPTO_TFM_NEED_KEY` 可以在 accept 时(`:462`)和 nokey 路径中(`:331`)直接读 tfm 标志的原因。回调固定为 `CRYPTO_TFM_REQ_MAY_BACKLOG` + `crypto_req_done`(`:450`–`:451`)。
- `hash_sock_destruct()`(`:422`)只做三件事:`hash_free_result()`、`sock_kfree_s(sk, ctx, ctx->len)`、`af_alg_release_parent()`(`:427`–`:429`);没有 `af_alg_pull_tsgl()`,因为没有 TX SGL。
- `result` 的惰性分配在 `hash_alloc_result()`(`:50`):`crypto_ahash_digestsize(crypto_ahash_reqtfm(&ctx->req))`(`:57`),`sock_kmalloc()` 并 `memset(0)`(`:59`–`:63`);`hash_free_result()`(`:68`)用 `sock_kzfree_s()` 清零释放(`:77`)。

### 8.3 `hash_sendmsg()`:三种调用形态与 ahash 操作的选择

`hash_sendmsg(sock, msg, ignored)`(`crypto/algif_hash.c:81(hash_sendmsg)`)在 `lock_sock(sk)` 下运行(`:95`),返回值是已消费的字节数 `copied ?: err`(`:187`)。

| 形态 | 条件 | 行为 | 行 |
| --- | --- | --- | --- |
| ① 开始新消息 | `!ctx->more` | 注释 "Discard a previous request that wasn't marked MSG_MORE":先 `hash_free_result()` 丢弃上一条未读结果;若本次零长度则 `goto done`(不启动新请求,返回 0);否则 `need_init = true` | `:98`–`:103` |
| ② 续算中、零长度 | `ctx->more && !msg_data_left` | 若**不带** `MSG_MORE`,就地 `crypto_ahash_final()` 收尾,让错误在此处暴露(注释 "so any error comes out here");然后 `goto done_more` | `:104`–`:120` |
| ③ 续算中、有数据 | `ctx->more && msg_data_left` | 进入主循环,`need_init` 保持 false | `:123` 起 |
| ④ 新消息、有数据 | `!ctx->more && msg_data_left` | 进入主循环,首个分块前先 `crypto_ahash_init()` | `:157`–`:163` |

主循环每轮最多钉 `max_pages = min(ALG_MAX_PAGES, DIV_ROUND_UP(sk->sk_sndbuf, PAGE_SIZE))` 页(`:92`–`:93`,即 ≤ 16 页):

1. 重置 `ctx->sgl.sgt`(`:124`–`:126`),`iov_iter_npages(&msg->msg_iter, max_pages)` 为 0 则 `-EIO`(`:128`–`:131`,有数据却数不出页,属异常 iterator)。
2. `sg_init_table(ctx->sgl.sgl, npages)`(`:133`),`need_unpin = iov_iter_extract_will_pin()`(`:135`),`extract_iter_to_sg(..., LONG_MAX, &ctx->sgl.sgt, npages, 0)`(`:137`–`:138`)——`LONG_MAX` 表示能取多少取多少,上限由 `npages` 决定;`len = err`(`:141`),`sg_mark_end()`(`:142`)。
3. 若这是本条消息的**最后一个**分块(`!msg_data_left`),先 `hash_alloc_result()`(`:144`–`:148`),保证 `final` 之前缓冲区就位。
4. `ahash_request_set_crypt(&ctx->req, sgl, ctx->result, len)`(`:150`–`:151`),然后按表选择操作:

| 条件 | 操作 | 行 |
| --- | --- | --- |
| 最后一块 && 不在续算 && 无 `MSG_MORE` | `crypto_ahash_digest()`(单发) | `:153`–`:155` |
| 其它,且 `need_init` | 先 `crypto_ahash_init()` 并等待 | `:157`–`:163` |
| 本调用还有数据,或带 `MSG_MORE` | `crypto_ahash_update()` | `:166`–`:167` |
| 否则(最后一块且无 `MSG_MORE`,但处于续算) | `crypto_ahash_finup()` | `:168`–`:169` |

   每轮 `continuing = true`(`:170`),`crypto_wait_req()` 同步等待(`:173`),`copied += len`,`af_alg_free_sg()` 解钉(`:177`–`:178`)。
5. `done_more:` 记录 `ctx->more = msg_flags & MSG_MORE`(`:181`–`:182`)。
6. 任何错误都走 `unlock_free` → `af_alg_free_sg()` → `unlock_free_result` → `hash_free_result()` + **`ctx->more = false`**(`:189`–`:193`):一次失败会终止整条多段消息,下一个不带 `MSG_MORE` 的 sendmsg 从头开始。

与 skcipher/aead 相比值得注意的三点:(a)`ctx->more` 在**函数末尾**更新,与 `af_alg_sendmsg()` 一致(§4.4);(b)hash 的 sendmsg 没有流控等待——`sk_sndbuf` 只用来限制单次钉页数量;(c)`copied` 在每轮循环后就累加,所以中途失败时仍返回已处理的字节数。

### 8.4 `hash_recvmsg()`:摘要的消费语义与 `MSG_TRUNC`

`hash_recvmsg(sock, msg, len, flags)`(`:197`):

1. `len > ds` 则截到 `ds`;`len < ds` 则置 `MSG_TRUNC`(`:207`–`:210`;`Documentation/crypto/userspace-if.rst:200`)。
2. `lock_sock` 后先快照 `result = ctx->result`(`:213`),再 `hash_alloc_result()`(`:214`)。
3. `ahash_request_set_crypt(&ctx->req, NULL, ctx->result, 0)`(`:218`),然后:

| 状态 | 动作 | 含义 |
| --- | --- | --- |
| `!result && !ctx->more` | `crypto_ahash_init()`(`:220`–`:225`) | 新 socket 或刚被清空:对空串求摘要 |
| `!result \|\| ctx->more` | `ctx->more = false; crypto_ahash_final()`(`:227`–`:233`) | 没有现成结果(例如 accept 克隆出 `more = true` 的子 socket),或发送方仍在 `MSG_MORE`:**recvmsg 隐式终结当前消息**,返回到目前为止数据的摘要 |

4. `memcpy_to_msg(msg, ctx->result, len)`(`:235`),`unlock:` 标签下**无条件** `hash_free_result()`(`:237`–`:238`),返回 `err ?: len`(`:241`)。

因此 recvmsg 是"取走即清空":读完之后 `result == NULL`、`more == false`,下一次 sendmsg 若不带 `MSG_MORE` 会重新 `init`。hash 类型**没有** `af_alg_wait_for_data()`:对空 socket 直接 recvmsg 得到的是空串摘要,而不是阻塞。

### 8.5 `hash_accept()`:用 export/import 克隆摘要状态

hash 是唯一给子 socket 装了真正 `.accept` 的类型(`algif_hash_ops.accept = hash_accept`,`:309`;skcipher/aead/rng 都是 `sock_no_accept`,`crypto/algif_skcipher.c:247`、`crypto/algif_aead.c:264`、`crypto/algif_rng.c:179`)。`hash_accept(sock, newsock, arg)`(`:244`)的流程:

1. `tfm = crypto_ahash_reqtfm(&ctx->req)`(`:259`),`state = kmalloc(crypto_ahash_statesize(tfm))`(`:260`,普通 `kmalloc`,不是 `sock_kmalloc`)。
2. `lock_sock(sk)` 下记录 `more = ctx->more`,**仅当 `more` 为真**时 `crypto_ahash_export(req, state)`(`:265`–`:267`;`crypto/ahash.c:641(crypto_ahash_export)`)。
3. `af_alg_accept(ask->parent, newsock, arg)`(`:273`)——注意传入的是**父 socket**:`accept` 在子 socket 上被调用,却要在父上再建一个兄弟子 socket;父的 `refcnt`/`nokey_refcnt` 由 `af_alg_accept()` 维护(§3.6)。
4. 取新子 socket 的 `ctx2`,令 `ctx2->more = more`(`:277`–`:280`);`more` 为真则 `crypto_ahash_import(&ctx2->req, state)`(`:285`;`crypto/ahash.c:678`);`kfree_sensitive(state)`(`:288`)。

用途是"前缀共享":对一个带 `MSG_MORE` 的 socket 连续 accept,每个新 fd 都从相同的中间状态出发继续 update,而原 socket 的状态不变。`Documentation/crypto/userspace-if.rst` 没有描述这一用法,它是 `hash_accept` 实现的事实标准。

### 8.6 nokey 路径:`hash_check_key()` 与"自升级"

`algif_hash_ops_nokey`(`:383`)的三个入口 `hash_sendmsg_nokey/hash_recvmsg_nokey/hash_accept_nokey`(`:347`、`:359`、`:371`)都先调 `hash_check_key()`(`:312`):

- `lock_sock(sk)` 后若 `atomic_read(&ask->nokey_refcnt) == 0` 直接返回 0(`:321`–`:323`)——说明这不是 nokey 子 socket(普通子 socket 的 `nokey_refcnt` 为 0,§3.6 ⑦)。
- 否则 `lock_sock_nested(psk, SINGLE_DEPTH_NESTING)`(`:330`),父 socket 的 tfm 仍带 `CRYPTO_TFM_NEED_KEY` 则 `-ENOKEY`(`:331`–`:332`);已设密钥则 `atomic_dec(&pask->nokey_refcnt)`、`atomic_set(&ask->nokey_refcnt, 0)`(`:334`–`:335`)——子 socket 从此走快速路径,父的 `refcnt == nokey_refcnt` 也重新成立,`alg_setsockopt()` 的 `-EBUSY` 判定(§3.5)随之放行。

`hash_accept_parent()`(`:458`)只在 `CRYPTO_TFM_NEED_KEY` 时返回 `-ENOKEY`(`:462`–`:463`),其余交给 `hash_accept_parent_nokey()`。非 keyed 摘要(`sha256` 等)分配后不会带 `NEED_KEY`,所以总是走正常路径;`hmac(*)`、`cmac(*)` 在 setkey 前都走 nokey。`hash_setkey()`(`:417`)只是 `crypto_ahash_setkey()`(`:419`),`hash_release()`(`:412`)是 `crypto_free_ahash()`。

### 8.7 注意事项

1. **默认限制下非特权进程只能绑 `sha1`。** `hash_allowlist` 里其它 13 项都没有 `AF_ALG_UNPRIVILEGED`(`:20`–`:33`),`af_alg_restrict=1` 时需要 `CAP_NET_ADMIN`(初始用户命名空间)或 `CAP_SYS_ADMIN`(§3.3)。
2. **hash 的 sendmsg 是同步计算,不是缓冲。** 大消息会在一次 `sendmsg()` 内完成整个摘要并占住 socket 锁;`sk_sndbuf` 只决定单轮钉页上限(`:92`–`:93`),不是总量限制。
3. **recvmsg 隐式终结 `MSG_MORE` 序列**(`:227`–`:229`);想保留中间状态必须用 `accept()` 克隆(§8.5),因为 recvmsg 之后状态已被 `final` 清空。
4. **一次错误终止整条消息。** `unlock_free_result` 把 `ctx->more` 清零(`:191`–`:193`),之后只能从头再来。
5. **`algif_hash_ops` 没有 `.poll`**(`:294`–`:310`),`sock_poll()` 对此直接返回 0(`net/socket.c:1502`–`:1503`):hash socket 永远不会"就绪",不要把它放进 epoll。
6. **`hash_accept` 的 export 只在 `more` 为真时发生**(`:267`):对已完成(`more == false`)的 socket 调 accept,新子 socket 得到的是一个全新空状态。

## 9. `crypto/algif_skcipher.c`:`"skcipher"` 类型——TX/RX SGL 模型与增量 `CONT/NOTFINAL`

> **对应源码**:`crypto/algif_skcipher.c`(441 行;文件头注释 `:11`–`:23` 解释了 TX/RX SGL 模型)、`include/crypto/if_alg.h`、`include/crypto/skcipher.h`、`crypto/skcipher.c`、`Documentation/crypto/userspace-if.rst:207`–`:260`(Symmetric Cipher API)、[02-crypto-skcipher.md](./02-crypto-skcipher.md) §7。

### 9.1 文件定位、白名单与 `cbc(paes)` 例外

| 项 | 位置 | 说明 |
| --- | --- | --- |
| 白名单 `skcipher_allowlist[]` | `crypto/algif_skcipher.c:38`–`:54` | 14 项;7 项带 `AF_ALG_UNPRIVILEGED`(`adiantum(xchacha12,aes)`、`adiantum(xchacha20,aes)`、`hctr2(aes)`、`xts(aes)`、`xts(camellia)`、`xts(serpent)`、`xts(twofish)`,`:39`–`:40`、`:48`–`:52`,注释均标 cryptsetup);其余 7 项(`cbc(aes)`、`cbc(des)`、`cbc(des3_ede)`、`cbc(paes)`、`ctr(aes)`、`ecb(aes)`、`ecb(des)`,`:41`–`:47`)标 iwd/bluez/caam |
| `skcipher_bind()` | `crypto/algif_skcipher.c:333(skcipher_bind)` | 唯一有特判的 bind:`cbc(paes)` 时 `mask = 0`(`:342`–`:343`),其余用 `AF_ALG_CRYPTOAPI_MASK`(§3.4) |
| 类型对象 | `:415(algif_type_skcipher)` | 与 hash 一样七个回调齐全 |
| 模块入口 | `:427(algif_skcipher_init)`、`:432(algif_skcipher_exit)` | 退出时 `BUG_ON(err)` |
| Kconfig / Makefile | `CONFIG_CRYPTO_USER_API_SKCIPHER`(`crypto/Kconfig:1267`)/ `crypto/Makefile:170` | `select CRYPTO_SKCIPHER` |

### 9.2 子 socket 上下文:`struct af_alg_ctx` + 独立分配的 `iv`

`skcipher_accept_parent_nokey()`(`crypto/algif_skcipher.c:374`)分配 `sizeof(struct af_alg_ctx)`(`:379`–`:384`),再单独 `sock_kmalloc` 一个 `crypto_skcipher_ivsize(tfm)` 字节并清零的 `ctx->iv`(`:386`–`:392`),`INIT_LIST_HEAD(&ctx->tsgl_list)`、`ctx->len = len`、`crypto_init_wait(&ctx->wait)`(`:394`–`:396`),`ask->private = ctx`,`sk->sk_destruct = skcipher_sock_destruct`(`:398`–`:400`)。`skcipher_accept_parent()`(`:405`)在 `CRYPTO_TFM_NEED_KEY` 时返回 `-ENOKEY`(`:409`–`:410`)。

`skcipher_sock_destruct()`(`:358`)的释放顺序:`af_alg_pull_tsgl(sk, ctx->used, NULL)` 丢弃未消费 TX 数据(`:366`)→ `sock_kzfree_s(ctx->iv)`(`:367`)→ 若有 `ctx->state` 则 `sock_kzfree_s`(`:368`–`:369`)→ 释放 ctx(`:370`)→ `af_alg_release_parent(sk)`(`:371`)。

`skcipher_sendmsg()`(`:56`)只是取父 socket tfm 的 `ivsize`(`:63`–`:64`)后转调 `af_alg_sendmsg(sock, msg, size, ivsize)`(`:66`);白名单检查在 bind 时已完成,sendmsg 不再碰 `crypto_*()`。`skcipher_setkey()`(`:353`)/`skcipher_release()`(`:348`)分别是对应的 `crypto_skcipher_*()` 一行包装。

### 9.3 `_skcipher_recvmsg()`:一次请求的完整走读

`_skcipher_recvmsg(sock, msg, ignored, flags)`(`crypto/algif_skcipher.c:101(_skcipher_recvmsg)`)是数据面的核心,`bs = crypto_skcipher_chunksize(tfm)`(`:110`):

| 步骤 | 行 | 内容 |
| --- | --- | --- |
| ① 等数据 | `:116`–`:120` | `!ctx->init \|\| (ctx->more && ctx->used < bs)` → `af_alg_wait_for_data(sk, flags, bs)`:要么消息完整,要么发送方还在 `MSG_MORE` 但至少攒够一个块 |
| ② 分配 areq | `:123`–`:126` | `af_alg_alloc_areq(sk, sizeof(struct af_alg_async_req) + crypto_skcipher_reqsize(tfm))`(§3.9 第 2 步) |
| ③ 钉 RX 页 | `:129` | `af_alg_get_rsgl(sk, msg, flags, areq, ctx->used, &len)`,`*outlen` 写入 `len` |
| ④ 块对齐裁剪 | `:137`–`:149` | 若 `ctx->more \|\| len < ctx->used`(本次只能处理一部分),`excess = len % bs`,`len -= excess`,`iov_iter_revert(&msg->msg_iter, excess)` 把多钉的迭代器退回;`len == 0` → `-EINVAL`(`:143`–`:145`);否则 `cflags \|= CRYPTO_SKCIPHER_REQ_NOTFINAL` |
| ⑤ 借 TX 页 | `:155`–`:166` | `af_alg_count_tsgl(sk, len)`,为 0 则置 1(空表也要一个 `sg_init_table` 可用),`sock_kmalloc` 紧凑 SGL,`sg_init_table`,`af_alg_pull_tsgl(sk, len, areq->tsgl)`(§4.5) |
| ⑥ 设请求 | `:169`–`:171` | `skcipher_request_set_tfm`、`set_crypt(areq->tsgl, areq->first_rsgl.sgl.sgt.sgl, len, ctx->iv)` |
| ⑦ 续接上一段 | `:173`–`:181` | 若 `ctx->state` 非空:`crypto_skcipher_import(req, ctx->state)`(`crypto/skcipher.c:508`),随后立刻 `sock_kzfree_s` 并置空;成功则 `cflags \|= CRYPTO_SKCIPHER_REQ_CONT` |
| ⑧ 提交并等待 | `:183`–`:191` | 回调标志 `cflags \| CRYPTO_TFM_REQ_MAY_SLEEP \| CRYPTO_TFM_REQ_MAY_BACKLOG` + `crypto_req_done`;`ctx->enc ? encrypt : decrypt`,`crypto_wait_req` 同步等待 |
| ⑨ 导出续接状态 | `:193`–`:195` | 成功则 `algif_skcipher_export(sk, req)` |
| ⑩ 收尾 | `:197`–`:200` | `af_alg_free_resources(areq)`;`return err ? err : len` |

### 9.4 `skcipher_recvmsg()`:外层循环与 AIO 约束

`skcipher_recvmsg()`(`:203`)在 `lock_sock(sk)` 下 `while (msg_data_left(msg))` 反复调 `_skcipher_recvmsg()`(`:209`–`:211`),每次把返回值累加进 `ret`(`:227`);`err <= 0` 时,`-EIOCBQUEUED` 或 `ret` 仍为 0 才把错误码作为返回值,否则返回已处理字节数(`:221`–`:225`,注释解释只能挂一个 AIO 请求)。退出前 `af_alg_wmem_wakeup(sk)`(`:231`)唤醒因 TX 满而等待的发送方(§3.8)。

因此**一次 `recvmsg()` 可能触发多次 crypto 请求**:用户缓冲区比 TX 数据小、或 `MSG_MORE` 下按块对齐裁剪时,循环会继续消费剩余 TX 数据,直到用户缓冲区满或数据耗尽。

### 9.5 增量处理:`algif_skcipher_export()` 与 `CONT/NOTFINAL`

`algif_skcipher_export(sk, req)`(`crypto/algif_skcipher.c:69(algif_skcipher_export)`)只在请求带 `CRYPTO_SKCIPHER_REQ_NOTFINAL`(`include/crypto/skcipher.h:27`)时工作(`:79`–`:80`):用 `sock_kmalloc(sk, statesize, GFP_ATOMIC)` 保存 `crypto_skcipher_export()`(`crypto/skcipher.c:497`)的结果(`:87`–`:92`);失败则释放并置空(`:93`–`:96`)。下一次 `_skcipher_recvmsg()` 通过 ⑦ 把它 `import` 回来并打上 `CRYPTO_SKCIPHER_REQ_CONT`(`include/crypto/skcipher.h:25`)。这对标志的语义见 [02-crypto-skcipher.md](./02-crypto-skcipher.md) §7:`NOTFINAL` 告诉实现"这不是最后一段,请保留流密码/XTS 等的续接状态",`CONT` 告诉实现"从导出状态继续"。它只在 ④ 的裁剪分支被置位,所以**只有被块对齐截断的消息才会产生 `ctx->state`**;一次性处理完整消息时 ⑨ 是空操作。

注意 `ctx->state` 的生命周期:它在 `crypto_wait_req()` 返回后(`:193`–`:195`)、持有 socket 锁的进程上下文中分配,却在 `skcipher_sock_destruct()` 中释放(`:368`–`:369`)——若用户在收到 `NOTFINAL` 段后再也不 recvmsg,这份状态会一直占用 socket 内存直到 close。

### 9.6 nokey 路径

与 §8.6 完全同构:`skcipher_check_key()`(`:255`)、`skcipher_sendmsg_nokey/recvmsg_nokey`(`:290`、`:302`)、`algif_skcipher_ops_nokey`(`:314`,仍带 `.poll = af_alg_poll`,`:330`)。`algif_skcipher_ops`(`:236`)的 `.accept = sock_no_accept`(`:247`)——子 socket 不能再 accept;`.release = af_alg_release`(`:249`)、`.sendmsg/.recvmsg/.poll`(`:250`–`:252`)。

### 9.7 注意事项

1. **`cbc(paes)` 是整个 AF_ALG 唯一被放行的 `CRYPTO_ALG_KERN_DRIVER_ONLY` 算法**(`:342`–`:343`);它只以内核驱动形式存在,mask 清零只是为了让 `crypto_alloc_skcipher()` 能命中 caam 驱动。
2. **`-EINVAL` 可能来自"用户缓冲区连一个块都装不下"**(`:143`–`:145`):`MSG_MORE` 下 `len` 被裁到 0。这与 §7.6 提到的 aead 行为不同——skcipher 不缩减输入,而是直接报错。
3. **`iov_iter_revert()` 退回的是迭代器,不是钉住的页。** `af_alg_get_rsgl()` 已经把 `excess` 字节的页钉进 rsgl 并计入 `ctx->rcvused`,这些页随后由 `af_alg_free_resources()` 释放(`lib/iov_iter.c:620(iov_iter_revert)`);裁剪不会造成泄漏,但会被 `af_alg_rcvbuf()` 临时记账。
4. **`ctx->state` 用 `GFP_ATOMIC` 分配**(`:88`),失败时 `export` 返回 `-ENOMEM` 并让 `_skcipher_recvmsg()` 以错误退出,由 `free:` 统一释放;这份状态只在裁剪路径产生,完整消息不会分配。
5. **`ctx->iv` 在 accept 时分配、destruct 时释放**(`:386`–`:392`、`:367`),内容来自最近一次 `ALG_SET_IV` cmsg(`crypto/af_alg.c:1026`),没有 cmsg 时沿用上一次的 IV(§3.7 第 3 步),调用方每条消息都应显式传 IV。

## 10. `crypto/algif_aead.c`:`"aead"` 类型——AAD 拷贝、输出缓冲区裁剪与 `-EBADMSG`

> **对应源码**:`crypto/algif_aead.c`(460 行;文件头注释 `:11`–`:24` 与 skcipher 相同的 TX/RX SGL 模型)、`include/crypto/internal/aead.h`、`include/crypto/scatterwalk.h`、`crypto/scatterwalk.c:100(memcpy_sglist)`、`Documentation/crypto/userspace-if.rst:261`–`:356`(AEAD Cipher API 与 AEAD Memory Structure)、[05-crypto-aead.md](./05-crypto-aead.md)。

### 10.1 定位、白名单与类型对象

| 项 | 位置 | 说明 |
| --- | --- | --- |
| 白名单 `aead_allowlist[]` | `crypto/algif_aead.c:37`–`:40` | **只有 `ccm(aes)`**(注释 bluez,`:38`),不带 `AF_ALG_UNPRIVILEGED` |
| `aead_bind()` | `crypto/algif_aead.c:350(aead_bind)` | 无特判:`af_alg_check_restriction` → `crypto_alloc_aead(name, 0, AF_ALG_CRYPTOAPI_MASK)`(`:354`、`:358`) |
| 类型对象 | `:432(algif_type_aead)` | 唯一带 `.setauthsize` 的类型(`:436`) |
| 模块入口 | `:445(algif_aead_init)`、`:450(algif_aead_exit)` | — |
| Kconfig / Makefile | `CONFIG_CRYPTO_USER_API_AEAD`(`crypto/Kconfig:1318`)/ `crypto/Makefile:172` | `select CRYPTO_AEAD`/`CRYPTO_SKCIPHER` |

### 10.2 `aead_sufficient_data()` 与内存布局

`aead_sufficient_data(sk)`(`:42`)的唯一判据是 `ctx->used >= ctx->aead_assoclen + (ctx->enc ? 0 : as)`(`:55`):AAD 必须到齐,解密时还得多一个 tag。它对应 `Documentation/crypto/userspace-if.rst:346`–`:355` 的布局约定:

| 方向 | TX(sendmsg 累积的 `ctx->used`) | RX(recvmsg 输出) |
| --- | --- | --- |
| 加密 | `AAD ∥ plaintext` | `ciphertext ∥ tag`(`outlen = used + as`) |
| 解密 | `AAD ∥ ciphertext ∥ tag` | `plaintext`(`outlen = used - as`) |

`:51`–`:54` 的注释 "the same check is also present in sendmsg" 指的是历史版本;v7.3.9 的 `aead_sendmsg()`(`:58`)已经不再做这个检查,只转调 `af_alg_sendmsg()`(`:67`),所以 recvmsg 里这次检查是**唯一**的保护(注释 `:102`–`:110` 明确说是为了内核完整性)。

### 10.3 `_aead_recvmsg()`:长度推导逐步走读

`_aead_recvmsg(sock, msg, ignored, flags)`(`crypto/algif_aead.c:70(_aead_recvmsg)`)用了四个长度变量(`:85`–`:88` 注释标明 in/out):

| 步骤 | 行 | 内容 |
| --- | --- | --- |
| ① 等完整消息 | `:90`–`:94` | `!ctx->init \|\| ctx->more` → `af_alg_wait_for_data(sk, flags, 0)`:`min = 0`,AEAD **不接受** `MSG_MORE` 下的部分处理 |
| ② 取输入长度 | `:100` | `used = ctx->used` |
| ③ 最小数据检查 | `:111`–`:112` | `!aead_sufficient_data(sk)` → `-EINVAL` |
| ④ 推导输出长度 | `:122`–`:125` | `enc ? used + as : used - as` |
| ⑤ 去掉 AAD | `:131` | `used -= ctx->aead_assoclen`(AAD 不参与加解密,但要原样拷到输出) |
| ⑥ 分配 areq(含 IV) | `:134`–`:141` | `sizeof(areq) + crypto_aead_reqsize(tfm) + ivsize`;`iv = aead_request_ctx(&req) + reqsize`,`memcpy(iv, ctx->iv, ivsize)`(§10.5) |
| ⑦ 钉 RX 页 | `:144` | `af_alg_get_rsgl(sk, msg, flags, areq, outlen, &usedpages)` |
| ⑧ 输出不够则裁剪输入 | `:155`–`:164` | `usedpages < outlen`:`less = outlen - usedpages`;若 `used < less + (enc ? 0 : as)` → `-EINVAL`;否则 `used -= less; outlen -= less`(注释:AIO 分块处理场景) |
| ⑨ 借 TX 页 | `:170`–`:183` | `processed = used + assoclen`(AAD 也在 TX 里);`count_tsgl`、`sock_kmalloc`、`pull_tsgl(sk, processed, areq->tsgl)`;`tsgl_src = areq->tsgl` |
| ⑩ 拷 AAD 到输出 | `:195`–`:197` | `rsgl_src = areq->first_rsgl.sgl.sgt.sgl`;`memcpy_sglist(rsgl_src, tsgl_src, assoclen)` |
| ⑪ 设请求并提交 | `:200`–`:212` | `set_crypt(tsgl_src, rsgl_src, used, iv)`、`set_ad(assoclen)`、`set_tfm`;回调 `MAY_SLEEP \| MAY_BACKLOG`;`enc ? encrypt : decrypt`;`crypto_wait_req` |
| ⑫ 收尾 | `:214`–`:217` | `af_alg_free_resources(areq)`;`return err ? err : outlen` |

注意 ⑧ 的裁剪不改变 `processed` 对 AAD 的处理:`assoclen` 始终整段拷贝,`used` 缩小只会让本次加密/解密的主体变短。与 skcipher 的"按块裁剪 + `NOTFINAL`"不同,AEAD **没有**续接状态——一次 recvmsg 就是一次完整的 AEAD 操作,裁剪后的剩余 TX 数据留给下一轮 `aead_recvmsg()` 循环当作**新的**一条消息处理(每条都需要自己的 AAD 前缀,否则 ③ 会 `-EINVAL`)。

### 10.4 AAD 拷贝:`memcpy_sglist()`

`:185`–`:192` 的注释说明:即使用户态做原地操作(同一缓冲区既 send 又 recv),内核也无从得知,所以 AAD 总是从 `tsgl_src`(TX 页)拷到 `rsgl_src`(RX 页)。`memcpy_sglist()`(`include/crypto/scatterwalk.h:238`,实现 `crypto/scatterwalk.c:100(memcpy_sglist)`)按 sg 逐段 `memcpy`,与 `crypto/authenc.c:205`、`crypto/gcm.c:690`、`crypto/seqiv.c:69` 用的是同一个帮手。这也是 `Documentation/crypto/userspace-if.rst:326`–`:356` "AEAD Memory Structure" 能成立的前提:输出缓冲区的前 `assoclen` 字节是 AAD 的副本,紧接着才是密文/明文。

### 10.5 IV 的存放:请求上下文尾部

`iv = (u8 *)aead_request_ctx(&areq->cra_u.aead_req) + crypto_aead_reqsize(tfm)`(`:139`–`:140`)。`af_alg_alloc_areq()` 分配的 `areqlen` 比结构体多出 `reqsize + ivsize`(`:134`–`:135`),`aead_request_ctx()`(`include/crypto/internal/aead.h:68`)返回 `cra_u` 之后的区域,跳过 `reqsize` 字节的算法私有上下文就是为 IV 预留的尾巴。这样 IV 与请求同生命周期、同一块 `sock_kmalloc` 内存,由 `af_alg_free_resources()` 一并释放。skcipher 不需要这一手,因为 `skcipher_request_set_crypt()` 可以直接指向 `ctx->iv`(`crypto/algif_skcipher.c:171`);aead 复制一份是因为请求可能异步完成,而 `ctx->iv` 的内容可能在下一次 sendmsg 中被改写——同一块内存随 areq 走更稳妥(由代码推断)。

### 10.6 `aead_recvmsg()`:`-EBADMSG` 透传

`aead_recvmsg()`(`:220`)与 `skcipher_recvmsg()` 同构(`:226`–`:245`),差别只有一处:`err == -EBADMSG` 与 `-EIOCBQUEUED` 同样被无条件作为返回值(`:239`)——认证失败的解密即使前面已有 `ret` 字节处理成功,也要把 `-EBADMSG` 报给用户(`Documentation/crypto/userspace-if.rst:324`)。`-EBADMSG` 来自 AEAD 实现的解密完成路径(如 `crypto/gcm.c` 的 tag 校验)。

### 10.7 nokey 与生命周期

`aead_check_key()`(`:272`)、`aead_sendmsg_nokey/recvmsg_nokey`(`:307`、`:319`)、`algif_aead_ops_nokey`(`:331`)与 §9.6 同构。`aead_accept_parent_nokey()`(`:391`)与 skcipher 版本只差 tfm 类型(`crypto_aead_ivsize`,`:397`);`aead_sock_destruct()`(`:376`)少一步 `ctx->state` 的释放(`:385`–`:388`)。`aead_setauthsize()`(`:366`)是 `alg_setsockopt()` 的 `ALG_SET_AEAD_AUTHSIZE` 分支(`crypto/af_alg.c:447`)唯一的后端,`optlen` 即 authsize(§1.3);`aead_setkey()`(`:371`)、`aead_release()`(`:361`)是一行包装。`algif_aead_ops`(`:253`)的 `.accept = sock_no_accept`(`:264`),`.poll = af_alg_poll`(`:269`)。

### 10.8 注意事项

1. **默认限制下非特权进程绑不了任何 AEAD。** 名单只有 `ccm(aes)` 且无 `AF_ALG_UNPRIVILEGED`(`:38`);`gcm(aes)`、`rfc7539esp(chacha20,poly1305)` 根本不在名单里,`af_alg_restrict=1` 时一律 `-ENOENT`(§3.3)。
2. **`as = crypto_aead_authsize(tfm)` 在 recvmsg 时读取**(`:79`);分配 tfm 时默认值是 `maxauthsize`(`crypto/aead.c:125`,`crypto_aead_init_tfm`),只有 `ALG_SET_AEAD_AUTHSIZE` 能改它——不设置就按最大 tag 推导 `outlen`,与算法约定的 tag 长度不一致时很容易得到 `-EINVAL`(⑧)或 `-EBADMSG`。
3. **AAD 不参与加解密但必须出现在 TX 流里**,并且会被**原样拷贝**到输出缓冲区前部(`:197`);用户的输出缓冲区至少要有 `outlen` 字节,否则触发 ⑧ 的裁剪。
4. **`MSG_MORE` 对 AEAD 只是"延迟 recvmsg"**:`af_alg_wait_for_data(sk, flags, 0)` 要等到消息完整;一旦完整,整条消息一次处理完。
5. **一次 recvmsg 可以连续处理多条消息**(`:227` 循环),前提是每条都自带 AAD 前缀;返回值是所有输出字节之和。

## 11. `crypto/algif_rng.c`:`"rng"` 类型——空名单、128 字节上限与 CAVP 测试接口

> **对应源码**:`crypto/algif_rng.c`(348 行)、`include/crypto/rng.h`、`crypto/rng.c`、`crypto/drbg.c`、`Documentation/crypto/userspace-if.rst:357`–`:395`(Random Number Generator API)、[08-crypto-rng.md](./08-crypto-rng.md)。

### 11.1 定位与空名单

| 项 | 位置 | 说明 |
| --- | --- | --- |
| 白名单 `rng_allowlist[]` | `crypto/algif_rng.c:53`–`:55` | **只有 `{}` 终止项**。`af_alg_restrict=1`(默认)下 `af_alg_check_restriction()` 找不到任何条目 → `-ENOENT`,无论是否特权(§3.3、§7.1) |
| `rng_bind()` | `crypto/algif_rng.c:204(rng_bind)` | 分配 `struct rng_parent_ctx`(`kzalloc_obj`,`:214`),`crypto_alloc_rng(name, 0, AF_ALG_CRYPTOAPI_MASK)`(`:218`),失败时释放 pctx(`:219`–`:222`) |
| 类型对象 | `:323(algif_type_rng)` | **没有** `accept_nokey`/`ops_nokey`(`:323`–`:334`),`.setentropy` 仅在 `CONFIG_CRYPTO_USER_API_RNG_CAVP` 下存在(`:328`–`:330`) |
| 模块入口 | `:336(rng_init)`、`:341(rng_exit)` | — |
| Kconfig / Makefile | `CONFIG_CRYPTO_USER_API_RNG`(`crypto/Kconfig:1288`)、`CONFIG_CRYPTO_USER_API_RNG_CAVP`(`:1306`)/ `crypto/Makefile:171` | `select CRYPTO_RNG` |

文件头是 BSD/GPL 双许可(`:1`–`:39`),与其它三个 algif 的纯 `SPDX-License-Identifier: GPL-2.0-or-later` 不同;`MODULE_LICENSE("GPL")` 在 `:49`。

### 11.2 上下文:`rng_ctx`(子)与 `rng_parent_ctx`(父)

```c
struct rng_ctx {                     /* crypto/algif_rng.c:57 */
#define MAXSIZE 128                  /* :58 */
	unsigned int len;            /* :59  供 sock_kfree_s */
	struct crypto_rng *drng;     /* :60  直接指向父的 pctx->drng,不是独立实例 */
	u8 *addtl;                   /* :61  CAVP "additional data" */
	size_t addtl_len;            /* :62 */
};
struct rng_parent_ctx {              /* :65 */
	struct crypto_rng *drng;     /* :66 */
	u8 *entropy;                 /* :67  非 NULL 表示已进入 CAVP 测试模式 */
};
```

`rng_bind()` 返回的是 `rng_parent_ctx` 而不是 `crypto_rng *`——四个类型中唯一需要额外记录状态的 bind 产物,因为 `setentropy` 要同时持有 `drng` 与 `entropy` 指针。

### 11.3 `_rng_recvmsg()`:每次最多 128 字节

`_rng_recvmsg(drng, msg, len, addtl, addtl_len)`(`crypto/algif_rng.c:77(_rng_recvmsg)`):

- `len == 0` → 0(`:84`–`:85`);`len > MAXSIZE` → 截到 128(`:86`–`:87`;`Documentation/crypto/userspace-if.rst:379`:"at most 128 bytes in one call")。
- `result[MAXSIZE]` 是**栈上**缓冲区,先 `memset(0)`(注释 "precaution against coding errors",`:89`–`:93`)。
- `crypto_rng_generate(drng, addtl, addtl_len, result, len)`(`:101`,`include/crypto/rng.h:163` 内联到 `rng_alg->generate`);`:95`–`:100` 的注释说明种子检查交给 RNG 实现:DRBG/krng 自动种子,X9.31 DRNG 未种子会返回错误。
- `memcpy_to_msg()` 后 `memzero_explicit(result, len)`(`:105`–`:106`),返回 `err ? err : len`(`:108`)。

`rng_recvmsg()`(`:111`)固定传 `addtl = NULL, addtl_len = 0`(`:118`);**没有** `lock_sock`——生成不修改 socket 状态。

### 11.4 `rng_accept_parent()`:共享 RNG 状态、CAVP 时替换 `proto_ops`

`rng_accept_parent(private, sk)`(`:249`):

1. `sock_kmalloc(sizeof(struct rng_ctx))`,`ctx->len = len`(`:256`–`:261`)。
2. `ctx->drng = pctx->drng`(`:269`);注释 `:263`–`:267` 明说"不在此处种子化,多次 accept 得到的 fd 指向同一 RNG 状态"(`Documentation/crypto/userspace-if.rst:381`–`:384` 的 WARNING)。
3. `ask->private = ctx`、`sk->sk_destruct = rng_sock_destruct`(`:270`–`:271`)。
4. **`IS_ENABLED(CONFIG_CRYPTO_USER_API_RNG_CAVP) && pctx->entropy` 时 `sk->sk_socket->ops = &algif_rng_test_ops`**(`:277`–`:278`):这是四个 algif 中唯一在 accept 回调里直接改写 `sk_socket->ops` 的地方。它发生在 `af_alg_accept()` 的 ⑤(`crypto/af_alg.c:494`)——此时 `newsock->ops` 已是 `type->ops`(`:493`),`sk_socket` 指向 `newsock`(`sock_init_data`,`:485`),所以改写立即生效;rng 没有 `ops_nokey`,不会与 ⑨ 的赋值冲突。

`rng_sock_destruct()`(`:239`):`rng_reset_addtl(ctx)`(`:244`)→ 释放 ctx → `af_alg_release_parent()`。`rng_release()`(`:228`)在父 socket 析构时释放 tfm、`kfree_sensitive(entropy)`、`kfree_sensitive(pctx)`(`:234`–`:236`)。

### 11.5 种子与熵:`rng_setkey()` 与 `rng_setentropy()`

| 回调 | 行 | 语义 |
| --- | --- | --- |
| `rng_setkey(pctx, seed, seedlen)` | `crypto/algif_rng.c:283(rng_setkey)` | `ALG_SET_KEY` 对 rng 的含义是**种子**(personalization string,`Documentation/crypto/userspace-if.rst:372`–`:376`):`crypto_rng_reset(pctx->drng, seed, seedlen)`(`:290`,`crypto/rng.c:30(crypto_rng_reset)`);长度是否足够由 RNG 实现判断(注释 `:286`–`:289`) |
| `rng_setentropy(pctx, entropy, len)` | `:293(rng_setentropy)`,仅 CAVP | `capable(CAP_SYS_ADMIN)` 否则 `-EACCES`(`:299`–`:300`);已有 entropy → `-EINVAL`(`:302`–`:303`);`len > 128` → `-EMSGSIZE`(`:305`–`:306`);`memdup_sockptr()`(`:309`,`include/linux/sockptr.h:132`)后 `crypto_rng_alg(drng)->set_ent(drng, kentropy, len)`(`:314`,`include/crypto/rng.h:50`);**指针保存到 `pctx->entropy`**(`:319`),因为注释 `:315`–`:318` 说明 RNG 实现不管理这块内存——DRBG 的 `drbg_kcapi_set_ent()` 只是把指针存进 `drbg->test_entropy`(`crypto/drbg.c:420`–`:427`),真正消费在下一次 seed 时 |

`alg_setsockopt()` 把 `optval`/`optlen` 原样以 `sockptr_t` 交给 `setentropy`(`crypto/af_alg.c:455`),所以这里拿到的是用户指针而非内核副本,需要自己 `memdup_sockptr()`——与 `alg_setkey()` 先拷到 socket 内存再传 `const u8 *` 的做法(§3.5)不同。

### 11.6 CAVP 测试接口:`algif_rng_test_ops`

`algif_rng_test_ops`(`:186`,`__maybe_unused`)把 `.sendmsg` 从 `sock_no_sendmsg`(`algif_rng_ops`,`:180`,返回 `-EOPNOTSUPP`,`net/core/sock.c:3598`–`:3601`)换成 `rng_test_sendmsg()`(`:137`),`.recvmsg` 换成 `rng_test_recvmsg()`(`:121`):

- `rng_test_sendmsg()`:`len > 128` → `-EMSGSIZE`(`:144`–`:147`);`rng_reset_addtl()` 后 `kmalloc(len)` 保存 "additional data",`memcpy_from_msg()` 失败则重置(`:149`–`:160`);返回 `len`。
- `rng_test_recvmsg()`:`lock_sock` 下把 `ctx->addtl/addtl_len` 作为 `crypto_rng_generate()` 的附加输入传给 `_rng_recvmsg()`,然后**立即 `rng_reset_addtl()`**(`:129`–`:132`)——additional data 只对下一次生成有效。

这套接口对应 `Documentation/crypto/userspace-if.rst:385`–`:394`:先 `ALG_SET_DRBG_ENTROPY`(需 `CAP_SYS_ADMIN`),之后 send 变为可用;它的存在只为 NIST CAVP 的 DRBG 测试向量,生产内核不应开启 `CONFIG_CRYPTO_USER_API_RNG_CAVP`。

### 11.7 注意事项

1. **默认配置下 rng 类型不可用。** 空名单(`:53`–`:55`)+ 默认 `af_alg_restrict=1` ⇒ `bind()` 必然 `-ENOENT`;要么 sysctl 设 0,要么自行修改名单(§7.1)。
2. **`recvmsg` 最多返回 128 字节**,即使缓冲区更大(`:86`–`:87`);需要更多就循环读。
3. **多个 accept fd 共享同一 RNG 实例与状态**(`:263`–`:267`、`:269`),不是独立的 DRBG 副本;并发调用的串行化由实现负责——例如 `drbg_kcapi_generate()` 在每次 `drbg_generate()` 前后持有 `drbg->drbg_mutex`(`crypto/drbg.c:485`、`:499`–`:501`)。
4. **`ALG_SET_KEY` 对 rng 是 re-seed**(`:290`),每次 setsockopt 都重置 DRBG 状态;与 skcipher/aead/hash 不同,rng 没有 nokey 子 socket,`refcnt == nokey_refcnt` 永远成立,`alg_setsockopt()` 的 `-EBUSY` 不会触发——可以在有子 socket 的情况下重新种子化(§3.5)。
5. **`setentropy` 只允许一次**(`:302`–`:303`),且必须在 accept 之前对父 socket 设置,因为 accept 回调是根据 `pctx->entropy` 决定是否切换 ops(`:277`);之后 accept 的子 socket 才会拿到 `algif_rng_test_ops`。
6. **`algif_rng_ops` 没有 `.poll`**(`:168`–`:184`),与 hash 一样 `sock_poll()` 返回 0;`read()`/`recvmsg()` 是唯一的取数途径。

## 12. `crypto/crypto_user.c`:Netlink `NETLINK_CRYPTO` 配置面

> **对应源码**:`crypto/crypto_user.c`(503 行,`MODULE_DESCRIPTION("Crypto userspace configuration API")`,`:502`)、`include/uapi/linux/cryptouser.h`、`crypto/internal.h`、`crypto/api.c`、`crypto/algapi.c`、`net/netlink/af_netlink.c`、`include/net/netlink.h`。

### 12.1 定位与消息集合

`crypto_user.c` 是 Crypto API 算法注册表暴露给用户态的第二个通道(第一个是 `/proc/crypto`,§3.12),而且是**双向**的:除查询外还能新建实例(`NEWALG`)、改优先级(`UPDATEALG`)、删除实例(`DELALG`)、删除默认 RNG(`DELRNG`)。它以 per-netns 的 `NETLINK_CRYPTO`(`include/uapi/linux/netlink.h:30`,protocol 21)套接字存在,`MODULE_ALIAS("net-pf-16-proto-21")`(`crypto/crypto_user.c:503`)让它可按需加载。

| 消息 | 值 | `doit` | `dump` / `done` | 最小载荷 | 权限 |
| --- | --- | --- | --- | --- | --- |
| `CRYPTO_MSG_NEWALG` | 0x10 | `crypto_add_alg`(`crypto/crypto_user.c:314`) | — | `sizeof(struct crypto_user_alg)`(`:380`) | `CAP_NET_ADMIN`(`:323`) |
| `CRYPTO_MSG_DELALG` | 0x11 | `crypto_del_alg`(`:276`) | — | 同上(`:381`) | `CAP_NET_ADMIN`(`:283`) |
| `CRYPTO_MSG_UPDATEALG` | 0x12 | `crypto_update_alg`(`:240`) | — | 同上(`:382`) | `CAP_NET_ADMIN`(`:248`) |
| `CRYPTO_MSG_GETALG` | 0x13 | `crypto_report`(`:164`) | `crypto_dump_report`(`:204`)/ `crypto_dump_report_done`(`:235`) | 同上(`:383`) | 无(unicast 回复) |
| `CRYPTO_MSG_DELRNG` | 0x14 | `crypto_del_rng`(`:362`) | — | 0(`:384`) | `CAP_NET_ADMIN`(`:365`) |
| `CRYPTO_MSG_GETSTAT` | 0x15 | `crypto_reportstat`(`:370`) | — | 同上(`:385`) | 恒 `-ENOTSUPP`(`:372`–`:373`;UAPI 标注 "No longer supported",`include/uapi/linux/cryptouser.h:35`) |

分派表 `crypto_dispatch[]`(`:397`–`:407`),最小长度表 `crypto_msg_min[]`(`:379`–`:386`),属性策略 `crypto_policy[]` 只有一个 `CRYPTOCFGA_PRIORITY_VAL`(`NLA_U32`,`:388`–`:390`)。枚举定义在 `include/uapi/linux/cryptouser.h:29`–`:36`,`CRYPTO_NR_MSGTYPES`(`:39`)是数组长度。

### 12.2 UAPI:`struct crypto_user_alg` 与属性

```c
struct crypto_user_alg {              /* include/uapi/linux/cryptouser.h:73 */
	char cru_name[CRYPTO_MAX_NAME];        /* :74  通用名,64 字节 */
	char cru_driver_name[CRYPTO_MAX_NAME]; /* :75  驱动名;非空 → 精确匹配 */
	char cru_module_name[CRYPTO_MAX_NAME]; /* :76  仅回复时填写 */
	__u32 cru_type;                         /* :77  请求:type 位掩码 */
	__u32 cru_mask;                         /* :78  请求:哪些 type 位必须匹配 */
	__u32 cru_refcnt;                       /* :79  仅回复 */
	__u32 cru_flags;                        /* :80  仅回复:cra_flags */
};
```

属性(`include/uapi/linux/cryptouser.h:44`–`:69`):`CRYPTOCFGA_PRIORITY_VAL`(`:46`,请求/回复都用),回复里按类型附一个 `CRYPTOCFGA_REPORT_*`(`:47`–`:57`、`:66`),`CRYPTOCFGA_STAT_*`(`:58`–`:65`)已废弃。`CRYPTO_REPORT_MAXSIZE = sizeof(struct crypto_user_alg) + sizeof(struct crypto_report_blkcipher)`(`:215`–`:216`)是单个回复的上界,用于 dump 预估(`crypto/crypto_user.c:434`)。所有请求都要求 `cru_name`/`cru_driver_name` 以 NUL 结尾(`null_terminated()`,`:25`;各处理函数开头的 `-EINVAL`,如 `:174`–`:175`)。

### 12.3 接收入口:`crypto_netlink_rcv()` → `crypto_user_rcv_msg()`

- `crypto_user_init()`(`crypto/crypto_user.c:488`)→ `register_pernet_subsys(&crypto_netlink_net_ops)`(`:490`);每个网络命名空间 `crypto_netlink_init()`(`:467`)→ `netlink_kernel_create(net, NETLINK_CRYPTO, &cfg)`(`:473`),`.input = crypto_netlink_rcv`;`net->crypto_nlsk` 是 per-netns 指针(`include/net/net_namespace.h:192`)。
- `crypto_netlink_rcv()`(`:460`)在 `crypto_cfg_mutex`(`:27`)保护下调 `netlink_rcv_skb(skb, &crypto_user_rcv_msg)`(`:462`–`:464`)——**所有 Netlink 处理串行化**,与 `crypto_alg_sem` 是两把不同的锁。
- `crypto_user_rcv_msg()`(`crypto/crypto_user.c:409(crypto_user_rcv_msg)`):`type > CRYPTO_MSG_MAX` → `-EINVAL`(`:418`–`:419`);`GETALG` 且 `NLM_F_DUMP` 走 dump 分支(`:424`–:`446`):读锁下按表长 × `CRYPTO_REPORT_MAXSIZE` 估算 `min_dump_alloc`(`:430`–:`434`,封顶 65535),`netlink_dump_start()`(`:443`,`net/netlink/af_netlink.c:2430(__netlink_dump_start)`);否则 `nlmsg_parse_deprecated(nlh, crypto_msg_min[type], …, CRYPTOCFGA_MAX, crypto_policy, extack)`(`:449`–:`450`,`include/net/netlink.h:825`)后调 `link->doit()`(`:457`)。

### 12.4 `crypto_alg_match()`:四维匹配与模块引用

`crypto_alg_match(p, exact)`(`crypto/crypto_user.c:36(crypto_alg_match)`)在 `crypto_alg_sem` 读锁下遍历 `crypto_alg_list`(`:40`–`:42`):

1. 跳过 larval(`crypto_is_larval`,`:45`–`:46`)。
2. `(q->cra_flags ^ p->cru_type) & p->cru_mask` 非零则跳过(`:48`–:`49`):**先异或再与掩码**——用户可以只要求某些位匹配(例如 `cru_mask = CRYPTO_ALG_TYPE_MASK`、`cru_type = CRYPTO_ALG_TYPE_SKCIPHER`)。
3. 名字规则:`cru_driver_name` 非空 → 按 `cra_driver_name` **精确**匹配(`:51`–:`53`);否则若 `!exact` → 按 `cra_name` 匹配(`:54`–:`55`);**`exact` 且 `cru_driver_name` 为空 → 永不匹配**(最终 `-ENOENT`)。
4. 命中后 `crypto_mod_get(q)`(`:60`,`crypto/api.c:49(crypto_mod_put)` 的配对):拿到一个算法引用,调用者必须 `crypto_mod_put()`(各处理函数的 `drop_alg:`/`:194`/`:274`/`:308`/`:340`/`:356`)。`crypto_mod_get()` 失败(正在注销)则 `continue` 继续找下一个同名算法。

`exact` 由调用者决定:`GETALG` 用 0(可按通用名查,`:177`),`UPDATEALG`/`DELALG` 用 1(只能按驱动名改/删,`:257`、`:289`),`NEWALG` 在 `cru_driver_name` 非空时用 1(`:329`–`:331`)。

### 12.5 `CRYPTO_MSG_GETALG`:`crypto_report()` 与 `crypto_dump_report()`

**单条查询** `crypto_report(in_skb, in_nlh, attrs)`(`:164(crypto_report)`):`crypto_alg_match(p, 0)` → `nlmsg_new(NLMSG_DEFAULT_SIZE)`(`:182`)→ `crypto_report_alg()`(`:191`)→ `crypto_mod_put()`(`:194`)→ `nlmsg_unicast(net->crypto_nlsk, skb, NETLINK_CB(in_skb).portid)`(`:201`)。**请求本身不需要特权**,任何能创建 `NETLINK_CRYPTO` 套接字的进程都能查。

**批量 dump** `crypto_dump_report(skb, cb)`(`:204`):`cb->args[0]` 是**列表下标**(`start_pos`,`:206`),读锁下 `list_for_each_entry` 跳过前 `start_pos` 项,对每项调 `crypto_report_alg()`(`:218`–`:227`);`-EMSGSIZE` 则 `break`(skb 满了,下次继续),其它错误 `goto out`;`cb->args[0] = pos` 记录进度(`:228`)。与 `/proc/crypto` 一样(§1.3、§7.9),下标语义意味着两次 `recvmsg` 之间表若变化,会漏项或重项。dump 期间**不调用 `crypto_mod_get()`**,所以回复里的算法可能在发送时已被注销——与 `crypto_report()` 单条查询持引用的做法不同。

`crypto_report_alg(alg, info)`(`:134`):`nlmsg_put(skb, portid, seq, CRYPTO_MSG_GETALG, sizeof(struct crypto_user_alg), flags)`(`:143`–`:144`;dump 时 `flags = NLM_F_MULTI`,`:215`),`ualg = nlmsg_data(nlh)`,`crypto_report_one()` 失败则 `nlmsg_cancel()` 回滚(`:152`–:`156`),成功 `nlmsg_end()`(`:158`)。

### 12.6 `crypto_report_one()`:与 `c_show()` 平行的三分支

`crypto_report_one(alg, ualg, skb)`(`crypto/crypto_user.c:86(crypto_report_one)`)与 `/proc/crypto` 的 `c_show()`(§4.6)是同一套字段的两张皮:

| 分支 | 行 | 内容 | proc.c 对应 |
| --- | --- | --- | --- |
| 公共字段 | `:89`–`:98` | `memset(ualg, 0)`;`strscpy` 三个名字(`cru_module_name = module_name(alg->cra_module)`);`cru_type = cru_mask = 0`(回复里不回显请求);`cru_flags = cra_flags`;`cru_refcnt = refcount_read(&cra_refcnt)`(同样含注册表那 1) | `crypto/proc.c:44`–`:53` |
| 优先级属性 | `:100`–`:101` | `nla_put_u32(CRYPTOCFGA_PRIORITY_VAL, cra_priority)`——**这是 Netlink 比 proc 多出的字段** | — |
| larval | `:102`–`:110` | `CRYPTOCFGA_REPORT_LARVAL{.type = "larval"}` 后 `goto out` | `crypto/proc.c:58`–`:62` |
| 类型化 | `:112`–`:117` | `alg->cra_type->report(skb, alg)` | `crypto/proc.c:64` |
| cipher 回退 | `:119`–`:125` | `switch (cra_flags & (TYPE_MASK \| LARVAL))`,`CRYPTO_ALG_TYPE_CIPHER` → `crypto_report_cipher()`(`:72`,`CRYPTOCFGA_REPORT_CIPHER`,字段 blocksize/min/max keysize) | `crypto/proc.c:69`–`:79` |

任何 `nla_put` 失败都归一为 `-EMSGSIZE`(`:130`–`:131`),让 dump 迭代器知道"skb 满了"。与 proc 的差异:`fips` 列(`CRYPTO_ALG_FIPS_INTERNAL`)没有对应的属性,只能从 `cru_flags` 位读出。

### 12.7 各前端 `report` 回调速查

| `type` 字符串 | `report` 回调 | 属性 | 字段 | 挂接条件 |
| --- | --- | --- | --- | --- |
| `cipher` | `crypto/crypto_user.c:72(crypto_report_cipher)` | `CRYPTOCFGA_REPORT_CIPHER` | `blocksize`、`min_keysize`、`max_keysize` | `cra_type == NULL` |
| `skcipher` | `crypto/skcipher.c:590(crypto_skcipher_report)` | `CRYPTOCFGA_REPORT_BLKCIPHER` | `blocksize`、`min/max keysize`、`ivsize`、`geniv = "<none>"` | `IS_ENABLED(CONFIG_CRYPTO_USER)`(`:615`–`:616`) |
| `lskcipher` | `crypto/lskcipher.c:266` | `REPORT_BLKCIPHER` | 同上 | 同上(`:291`–`:292`) |
| `shash` | `crypto/shash.c:333` | `CRYPTOCFGA_REPORT_HASH` | `blocksize`、`digestsize` | 同上(`:364`–`:365`) |
| `ahash` | `crypto/ahash.c:789` | `REPORT_HASH` | 同上 | 同上(`:820`–`:821`) |
| `aead` | `crypto/aead.c:136(crypto_aead_report)` | `CRYPTOCFGA_REPORT_AEAD` | `blocksize`、`maxauthsize`、`ivsize`、`geniv = "<none>"` | 同上(`:180`–`:181`) |
| `rng` | `crypto/rng.c:65(crypto_rng_report)` | `CRYPTOCFGA_REPORT_RNG` | `seedsize` | 同上(`:90`–`:91`) |
| `akcipher` / `kpp` / `sig` | `crypto/akcipher.c:36`、`crypto/kpp.c:20`、`crypto/sig.c:53` | `REPORT_AKCIPHER/KPP/SIG` | 仅 `type` | 同上 |
| `acomp` / `scomp` | `crypto/acompress.c:51`、`crypto/scompress.c:48` | `REPORT_ACOMP` | 仅 `type` | 同上 |
| `larval` | `crypto/crypto_user.c:102`–`:110` | `REPORT_LARVAL` | 仅 `type` | — |

与 `show` 一样,`report` 回调都是 `__maybe_unused`,在 `#if IS_ENABLED(CONFIG_CRYPTO_USER)` 下挂到 `crypto_*_type.report`(如 `crypto/skcipher.c:615`–`:616`、`crypto/ahash.c:820`–`:821`),所以**关掉 `CONFIG_CRYPTO_USER` 时 `crypto_user.c` 根本不编译,各前端的 `report` 也不挂**;`crypto/internal.h:40` 的 `struct crypto_type.report` 声明始终存在。

### 12.8 写操作:`NEWALG`/`UPDATEALG`/`DELALG`/`DELRNG`

| 函数 | 行 | 流程 | 要点 |
| --- | --- | --- | --- |
| `crypto_add_alg()` | `crypto/crypto_user.c:314(crypto_add_alg)` | `netlink_capable(CAP_NET_ADMIN)` → NUL 检查 → `cru_driver_name` 非空则 `exact = 1` → `priority` 属性要求 `exact`(`:333`–`:334`)→ 已存在则 `-EEXIST`(`:335`–`:338`)→ `crypto_alg_mod_lookup(name, cru_type, cru_mask)`(`:346`,`crypto/api.c:338`;按需 `request_module("crypto-…")` 与模板实例化,与 `crypto_alloc_*()` 同一入口)→ 写锁下设 `cra_priority`(`:350`–`:353`)→ `crypto_mod_put()` | 它**不注册**新算法,只是"确保实例存在"并可选改优先级;`crypto_mod_put()` 只归还查找引用,新生成的实例仍留在注册表中(所以 `NEWALG cbc(aes)` 之后 `/proc/crypto` 会多出 `cbc(aes)` 条目) |
| `crypto_update_alg()` | `:240(crypto_update_alg)` | 权限 → `priority` 属性要求 `cru_driver_name` 非空(`:253`–`:254`)→ `crypto_alg_match(p, 1)` → 写锁下 `crypto_remove_spawns(alg, &list, NULL)`(`:263`,`crypto/algapi.c:165`:注释 "remove all algorithms that depend on it through spawns",如 `cbc(aes)` 之于 `aes`)→ 设优先级 → 解锁 → `crypto_mod_put()` → `crypto_remove_final(&list)`(`:271`,`crypto/algapi.c:410`) | 改优先级会把依赖它的模板实例全部**注销**;已有 tfm 因持有 `crypto_alg` 引用继续可用,但新查找找不到,直到下次 `crypto_alloc_*()` 重新实例化(由引用计数推断) |
| `crypto_del_alg()` | `:276(crypto_del_alg)` | 权限 → `crypto_alg_match(p, 1)` → 必须是 `CRYPTO_ALG_INSTANCE`(`:299`–`:300`,`include/linux/crypto.h:72`,注释 `:294`–`:298`:核心算法如 `aes` 不能删)→ `refcount_read(&cra_refcnt) > 2` 则 `-EBUSY`(`:303`–`:304`:注册表 1 + 本函数的 `crypto_mod_get` 1,第 3 个引用说明有 tfm/spawn 在用)→ `crypto_unregister_instance()`(`:306`,`crypto/algapi.c:727`,内部自己拿写锁、`crypto_remove_spawns` + `crypto_remove_instance`)→ `crypto_mod_put()` | 非实例、被占用都拒绝 |
| `crypto_del_rng()` | `:362(crypto_del_rng)` | 权限 → `crypto_del_default_rng()`(`:367`,`crypto/rng.c:158`):`crypto_default_rng_refcnt` 非零则 `-EBUSY`,否则释放 `crypto_default_rng` | 影响的是 `crypto_get_default_rng()` 懒创建的全局 `stdrng` 实例([08-crypto-rng.md](./08-crypto-rng.md)) |

### 12.9 权限、锁与串行化

- **权限**用 `netlink_capable(skb, CAP_NET_ADMIN)`(`net/netlink/af_netlink.c:883`),它检查的是**发送者所在网络命名空间的用户命名空间**里的 `CAP_NET_ADMIN`,不是 `ns_capable(&init_user_ns)`——容器 root 可以对自己 netns 发起写操作,但 `crypto_alg_list` 是**全局**的,所以这实际上是一个跨容器的影响面(与 §3.3 的 `af_alg_capable()` 要求初始 ns 形成对比)。
- **三把锁**:`crypto_cfg_mutex`(`:27`)串行化所有 Netlink 请求;`crypto_alg_sem` 读锁用于匹配/dump,写锁用于改优先级与 `crypto_update_alg()` 的 `crypto_remove_spawns`;`crypto_del_default_rng` 内部有自己的 `crypto_default_rng_lock`(`crypto/rng.c:26`)。
- **模块引用**:`crypto_alg_match()` 对单条查询与写操作都持 `crypto_mod_get()`,保证处理期间算法模块不被卸载;dump 不持。

### 12.10 注意事项

1. **`GETSTAT` 恒返回 `-ENOTSUPP`**(`:370`–`:373`);旧的 `CRYPTOCFGA_STAT_*` 属性在 UAPI 里标注 "No longer supported, do not use"(`include/uapi/linux/cryptouser.h:58`–`:65`)。
2. **`NEWALG` 不是"注册算法"**(`:314`–`:360`),它只能触发现有模板/算法的实例化与优先级修改;要新注册算法只能加载内核模块。
3. **`UPDATEALG` 的副作用是级联注销**(`:263`):给 `aes` 改优先级会让所有 `*(aes)` 模板实例被摘除,直到下次有人 `crypto_alloc_*()` 重新实例化([01-crypto-core.md](./01-crypto-core.md))。
4. **`DELALG` 的 `-EBUSY` 阈值是 `> 2`**(`:303`):`/proc/crypto` 里 `refcnt : 1` 的实例(只有注册表)可以删——本函数的 `crypto_mod_get` 使其变为 2;`refcnt ≥ 2`(有 tfm 或 spawn 持有)则 `-EBUSY`。
5. **dump 结果没有一致性快照**:锁按 skb 释放(§12.5),`cb->args[0]` 是下标。
6. **`cru_type/cru_mask` 的匹配语义是"先异或再与掩码"**(`:48`),所以 `cru_mask = 0` 时任何类型都匹配;`crypto_add_alg()` 把它们原样交给 `crypto_alg_mod_lookup()`(`:346`),后者把 `type/mask` 再传给 `crypto_find_alg()`——掩码里不该包含优先级位。

## 13. `crypto/tcrypt.c`:自测入口与基准测试模块

> **对应源码**:`crypto/tcrypt.c`(2874 行,`MODULE_DESCRIPTION("Quick & dirty crypto benchmarking module")`,`crypto/tcrypt.c:2873`)、`crypto/tcrypt.h`(速度模板)、`crypto/testmgr.c:5619(alg_test)`、`crypto/Kconfig:248(CONFIG_CRYPTO_BENCHMARK)`、`crypto/Makefile:167`、`Documentation/crypto/api-intro.rst:83`。

### 13.1 定位:`late_initcall` + `-EAGAIN` 卸载技巧

`tcrypt_mod_init()`(`crypto/tcrypt.c:2809(tcrypt_mod_init)`)被声明为 `late_initcall`(`:2857`),模块加载时立即执行 `do_test(alg, type, mask, mode, num_mb)`(`:2825`);随后**故意返回 `-EAGAIN`**(`:2841`–`:2842`,注释 `:2834`–`:2840`)让内核不保留该模块——`modprobe tcrypt` 永远"失败",但测试已经跑完并把结果打到 `dmesg`。唯一的例外是 `fips_enabled`:FIPS 模式下返回真实结果,便于用户态通过"模块能否加载"判断自测是否通过。`tcrypt_mod_fini()` 是空函数(`:2855`),只为满足 `module_exit` 的存在性要求(注释 `:2851`–`:2854`)。

因为它同时是 `CONFIG_CRYPTO_BENCHMARK`(`crypto/Kconfig:248`,`depends on m || EXPERT`,`:250`,help 文本明说 "should not be enabled in production kernels")的一部分,内置编译时(`y`)会在每次启动的 late_initcall 阶段跑一遍**全部** mode 1–199 的自测(§13.4);模块形式下则由 `mode` 参数决定做什么。

### 13.2 模块参数

| 参数 | 行 | 含义 |
| --- | --- | --- |
| `alg` | `:79`,`module_param`(`:2860`) | 算法名;mode 0 时配合 `type/mask` 做"存在性检查";3xx/4xx/6xx 时指定单个算法做速度测试 |
| `type` / `mask` | `:80`–`:81`,`:2861`–`:2862` | 只用于 `crypto_has_alg(alg, type, mask ?: CRYPTO_ALG_TYPE_MASK)`(`:1486`–`:1487`);速度测试分配 tfm 时**不使用** |
| `mode` | `:82`,`:2863` | 测试编号(§13.4);0 且无 `alg` → 跑 1–199 全部自测 |
| `sec` | `:77`,`:2864` | 速度测试时长(秒);0 → 用 `get_cycles()` 测周期数(`MODULE_PARM_DESC`,`:2865`–`:2866`) |
| `num_mb` | `:83`(默认 8),`:2867` | 多缓冲并发请求数;为 0 时 `tcrypt_mod_init()` 强制为 1 并告警(`:2820`–`:2823`) |
| `klen` | `:84`,`:2869` | 密钥长度;hash 测试时若非零则 `crypto_ahash_setkey(tvmem[0], klen)`(`:932`–`:933`,用于 HMAC),mode 600 时作为唯一密钥长度(`:2602`) |

### 13.3 公共设施

- **`tvmem[TVMEMSIZE]`**(`:85`,`TVMEMSIZE = 4`,`:44`):4 个 `__get_free_page()` 页(`:2814`–`:2818`),充当密钥缓冲区——单缓冲 skcipher 测试把 key 放在 `tvmem[0]` 开头、明文从 `tvmem[0] + *keysize` 开始(`:1397`–`:1414`);AEAD 测试的密钥同样取自 `tvmem[0]`(或模板,`:625`–`:633`),明文在 `xbuf` 页;退出时释放(`:2844`–`:2846`)。
- **`testmgr_alloc_buf()`/`testmgr_free_buf()`**(`crypto/tcrypt.c:93(testmgr_alloc_buf)`/`:112`):为多缓冲测试的每个请求分配 `XBUFSIZE = 8`(`:90`)个页(`xbuf`/`xoutbuf`/`axbuf`)。
- **`sg_init_aead()`**(`:120`):AEAD 测试的 SGL 布局——`sg[0]` 是 AAD(`axbuf[0]`,`aad_size` 字节),其后 `np` 个整页 + 1 个余数页(`:134`–`:144`),总长 ≤ `XBUFSIZE * PAGE_SIZE`。
- **等待包装**:`tcrypt_{aead,ahash,skcipher}_request`(`:59`–`:72`)把请求指针和 `crypto_wait` 捆在一起;`do_one_*_op()`(`:147`、`:727`、`:1238`)只是 `crypto_wait_req(ret, &wait)`。所有回调都是 `CRYPTO_TFM_REQ_MAY_BACKLOG` + `crypto_req_done`,于是无论算法同步还是异步,测试路径都是同步的。
- **`get_driver_name(tfm_type, tfm)`**(`:57`):宏拼接出 `crypto_aead_tfm(tfm)` 等再调 `crypto_tfm_alg_driver_name()`(`include/linux/crypto.h:446`),输出里括号内的就是驱动名。
- **速度模板**(`crypto/tcrypt.h`):`speed_template_16_24_32[]`(`:53`)等是以 0 结尾的 `u8` 密钥长度表;`aead_speed_template_19`(`:64`,RFC 4309 CCM 的 19 字节 key)、`aead_speed_template_20_28_36`(RFC 4106 GCM,`:65`)、`aead_speed_template_36`(RFC 7539 ESP,`:66`);`generic_hash_speed_template[]`(`:71`)是 `struct hash_speed { blen, plen }`(`:25`)表,决定每次 update 的分块;`des3_speed_template[]`(`:35`,`DES3_SPEED_VECTORS = 1`,`:33`)提供真实的 3DES 密钥。
- **块大小表**:`block_sizes[] = {16, 64, 128, 256, 1024, 1420, 4096, 0}`(`:87`)用于 skcipher;`aead_sizes[] = {16, 64, 256, 512, 1024, 1420, 4096, 8192, 0}`(`:88`)用于 AEAD。实际块长 `round_up(*b_size, blocksize)`(如 `:613`、`:1364`)。

### 13.4 `do_test()`:mode 编号速查

`do_test(alg, type, mask, m, num_mb)`(`crypto/tcrypt.c:1478(do_test)`)是一个 `switch (m)`,返回所有子测试的**最小**返回值(`ret = min(ret, …)`),所以 0 表示全部通过。编号按百位分类:

| 区间 | 内容 | 入口 | 示例 |
| --- | --- | --- | --- |
| 0 | 存在性检查(`alg` 非空 → `crypto_has_alg`,否则跑 1–199) | `:1484`–`:1494` | `modprobe tcrypt mode=0 alg=cbc(aes)` |
| 1–59 | 单块 cipher/hash/压缩算法自测 | `:1496`– | 1 md5、2 sha1、10 `ecb/cbc/lrw/xts/ctr/rfc3686/xctr(aes)`、35 `gcm(aes)`、37 `ccm(aes)`、38 `cts(cbc(aes))`、48–51 sha3、52 sm3 |
| 100–116 | keyed hash / MAC 自测 | `:1715`– | 100 `hmac(md5)`、102 `hmac(sha256)`、106 `xcbc(aes)`、111–114 `hmac(sha3-*)` |
| 151–160 | AEAD / `authenc` / CMAC 自测 | `:1771`– | 151 `rfc4106(gcm(aes))`、153 `cmac(aes)`、155 `authenc(hmac(sha1),cbc(aes))`、158 `cbcmac(sm4)` |
| 181–193 | `authenc` 变体、sm4/aria、DH | `:1852`–`:1854` | 193 `ffdhe2048(dh)` |
| 200–229 | 单缓冲**速度**测试(同步 skcipher / AEAD) | `:1855`–`:2209` | 200 `ecb/cbc/lrw/xts/cts/ctr(aes)`、211 `rfc4106(gcm(aes))`/`gcm(aes)`、213 `rfc7539esp`、214 `chacha20`、219 adiantum、221 aegis128、226 `hctr2(aes)` |
| 300–328 | 同步 hash 速度(`test_hash_speed`,mask 含 `CRYPTO_ALG_ASYNC` 以排除异步) | `:2210`–`:2303` | 300 + `alg` 指定算法;否则 fallthrough 逐个 |
| 400–422 | 异步 ahash 速度(`test_ahash_speed`,mask 0) | `:2305`–`:2384` | 同上 |
| 500–519 | 异步 skcipher 速度(`test_acipher_speed`) | `:2386`–`:2599` | 500 aes 系列、518 sm4、519 aria |
| 600–610 | 多缓冲 skcipher 速度(`test_mb_skcipher_speed`) | `:2600`–`:2792` | 600 + `alg` 用 `klen` 做密钥长度(`:2602`) |

自测部分统一经 `tcrypt_test()`(`:1465(tcrypt_test)`)调 `alg_test(alg, alg, 0, 0)`(`:1471`,`crypto/testmgr.c:5619(alg_test)`;`CONFIG_CRYPTO_SELFTESTS` 关闭时 `crypto/testmgr.c:63` 是返回 0 的桩),并在 FIPS 模式下把 `-EINVAL`/`-ECANCELED`(`alg_fips_disabled`,`crypto/testmgr.c:5612`)视为通过(`:1472`–`:1474`)。

3xx/4xx 用 `if (mode > 300 && mode < 400) break;`(`:2218` 等)实现"指定编号只跑一个、`mode=300/400` 从头 fallthrough 到尾"的技巧。

### 13.5 计时骨架:jiffies 与 cycles

每个 `*_speed()` 函数都提供两套测量循环,由 `sec` 决定:

| 函数 | 行 | 做什么 | 输出格式 |
| --- | --- | --- | --- |
| `test_*_jiffies()` | `:187(test_mb_aead_jiffies)`、`:465(test_aead_jiffies)`、`:753(test_ahash_jiffies)`、`:1016`、`:1244` | `for (start = jiffies, end = start + secs * HZ; time_before(jiffies, end); bcount++)` 反复提交;调用方在每轮算法后 `cond_resched()`(`:429`、`:685`、`:950`、`:1209`、`:1426`) | `"%d operations in %d seconds (%llu bytes)"`(`:206`、`:484`、`:1035`、`:1265`)或 hash 的 `"%6u opers/sec, %9lu bytes/sec"`(`:747`、`:780`) |
| `test_*_cycles()` | `:214`、`:489`、`:786`/`:825`、`:1043`、`:1270` | 先 **4 次预热**,再 8 次用 `get_cycles()` 夹住;`(cycles + 4) / 8`(多缓冲再除以 `num_mb`)取平均 | `"1 operation in %lu cycles (%d bytes)"`(`:247`、`:526`、`:1076`、`:1312`)或 `"%6lu cycles/operation, %4lu cycles/byte"`(`:819`、`:877`) |

hash 另有 `_digest` 变体(`:732`、`:786`):`plen == blen` 时直接 `crypto_ahash_digest()`,否则 `init` + 若干 `update` + `final`(`:753`–`:783`、`:825`–`:880`),衡量的是"分块 update 的吞吐"。

### 13.6 各类 speed 函数的分工

| 函数 | 行 | 算法分配 | 缓冲区 | 说明 |
| --- | --- | --- | --- | --- |
| `test_cipher_speed()` → `test_skcipher_speed(…, async=false)` | `:1457` → `crypto/tcrypt.c:1318(test_skcipher_speed)` | `crypto_alloc_skcipher(algo, 0, CRYPTO_ALG_ASYNC)`(`:1338`;mask 含 `ASYNC` 位表示**排除**异步实现) | `tvmem`,跨页时逐页 `sg_set_buf`(`:1397`–`:1414`) | 同步 skcipher;`skcipher_request_set_crypt(req, sg, sg, bs, iv)` **原地**加解密(`:1421`) |
| `test_acipher_speed()` → `…(async=true)` | `:1449` | mask 0,优先选到异步驱动 | 同上 | 异步 skcipher |
| `test_aead_speed()` | `:532(test_aead_speed)` | `crypto_alloc_aead(algo, 0, 0)`(`:580`)+ `setauthsize`(`:587`) | `xbuf/axbuf/xoutbuf` 各 8 页;`sg = kmalloc(sizeof(*sg) * 9 * 2)` 拆成 `sg`/`sgout`(`:575`–`:578`) | 解密前先用反向缓冲区**加密一次**算出合法 tag(`:659`–`:676`),否则解密必 `-EBADMSG` |
| `test_mb_aead_speed()` | `:255(test_mb_aead_speed)` | 同上,但 `aead_request_alloc()` 每并发一个(`:325`) | `test_mb_aead_data`(`:152`)每组三份 8 页缓冲 | `do_mult_aead_op()`(`:161`)先全部提交再逐个 `crypto_wait_req`(`:175`–`:184`) |
| `test_hash_speed()` / `test_ahash_speed()` | `:977` / `:971` → `test_ahash_speed_common(algo, secs, speed, mask)`(`:883`) | `crypto_alloc_ahash(algo, 0, mask)`:前者 mask `CRYPTO_ALG_ASYNC`(排除),后者 0 | `test_hash_sg_init()`(`:716`)把 4 个 `tvmem` 页填 `0xff` 组成 SGL | 都走 ahash API;`klen` 非零则 `setkey`;`digestsize > MAX_DIGEST_SIZE(64)` 直接放弃(`:903`–`:906`) |
| `test_mb_skcipher_speed()` | `:1084(test_mb_skcipher_speed)` | `crypto_alloc_skcipher(algo, 0, 0)` | 每并发 `xbuf` 8 页,SGL 按 `bs` 切页(`:1183`–`:1199`) | 原地(`cur->sg, cur->sg`,`:1201`–`:1202`) |

密钥来源:模板里 `klen` 匹配的第一条,否则 `tvmem[0]` 填 `0xff`(如 `:625`–`:633`)。所有测试都 `crypto_*_clear_flags(tfm, ~0)` 后 `setkey`,失败则 `pr_err("setkey() failed flags=%x")` 并跳过该算法。

### 13.7 多缓冲(multibuffer)测试

`test_mb_*` 系列模拟 NVMe/块层那种"一次提交多个请求"的负载:`do_mult_aead_op()`(`:161`)、`do_mult_acipher_op()`(`:990`)先用一个 for 循环把 `num_mb` 个请求全部 `crypto_*_encrypt/decrypt()` 提交(返回值可能是 `-EINPROGRESS`/`-EBUSY`),再在第二个循环里逐个 `crypto_wait_req()` 收敛(`:175`–`:184`)。`num_mb` 默认 8(`:83`);硬件驱动若支持多队列/多槽,吞吐会随 `num_mb` 上升——这是挑选 `num_mb` 的依据。多缓冲版没有同步/异步之分(mask 都为 0),因为它本身就是为异步驱动设计的。

### 13.8 注意事项

1. **`modprobe tcrypt` 永远返回失败**(`-EAGAIN`,`:2841`–`:2842`,非 FIPS),这是设计;结果看 `dmesg`。
2. **内置(`y`)时每次启动都跑 mode 1–199 全部自测**(`:1492`–`:1493`),会拖慢启动且向 dmesg 刷屏;Kconfig 因此 `depends on m || EXPERT`(`crypto/Kconfig:250`)。
3. **速度测试的绝对值只在同一台机器、同一内核配置下可比**:`jiffies` 模式分辨率是 `HZ`,`cycles` 模式在 `get_cycles()` 不可用的架构上退化为 0(`include/linux/timex.h:77`–`:82`)。预热只有 4 次、采样 8 次,方差大。
4. **tcrypt 的 `type/mask` 参数只影响 `mode=0` 的存在性检查**(`:1486`–:`1487`),速度测试一律用固定 mask 分配 tfm。
5. **`test_aead_speed()` 解密前要先加密一次**(`:659`–`:676`):`0xff` 填充的"密文"没有合法 tag,直接解密会 `-EBADMSG`。
6. **tcrypt 是 `alg_test()` 最大的显式调用者**:它与 `crypto_alg_tested()` 的注册时自测路径([01-crypto-core.md](./01-crypto-core.md) §4.3)无关——`alg_test()` 在这里是被**显式**调用,不走 larval 等待。

## 14. 参考资料

- `crypto/af_alg.c`:文件头注释;`af_alg_check_restriction()` 的注释(`:155`–`:163`);`af_alg_accept()` 中关于 `newsock->ops` 提前赋值的注释(`:489`–`:491`);`af_alg_pull_tsgl()` 中关于 `af_alg_count_tsgl()` 的假设(`:763`–`:766`);各函数的 kernel-doc。
- `crypto/proc.c`:文件头注释;`c_start()`/`c_next()`/`c_stop()` 上的上下文分析注解。
- `include/crypto/if_alg.h`:`struct af_alg_ctx` 与 `struct af_alg_async_req` 的字段注释;`AF_ALG_CRYPTOAPI_MASK` 的注释(`:263`–`:268`);四个流控内联函数的 kernel-doc。
- `include/uapi/linux/if_alg.h`:`sockaddr_alg_new` 关于 64 字节上限的注释(`:27`–`:33`)。
- `Documentation/crypto/userspace-if.rst`:AF_ALG 的弃用声明(`:13`–`:26`)、CVE 列表(`:63`–:`81`)、各类型的用户态用法、`ALG_SET_*` 语义(`:405`–`:446`)、零拷贝移除说明(`:399`–`:402`)。
- `Documentation/admin-guide/sysctl/crypto.rst`:`af_alg_restrict` 三档语义(`:12`–`:44`)。
- `crypto/Kconfig`:"Userspace interface (deprecated)" 菜单各项的 help 文本(`:1243`–`:1348`)。
- `crypto/algif_hash.c`、`algif_skcipher.c`、`algif_aead.c`、`algif_rng.c`:四个 `af_alg_type` 实例与白名单;逐函数走读见 §8–§11。`algif_skcipher.c`/`algif_aead.c` 文件头关于 TX/RX SGL 模型的注释(`:11`–`:23`/`:11`–`:24`);`algif_rng.c` 的 BSD/GPL 双许可头(`:1`–`:39`)与 `_rng_recvmsg()` 关于种子检查的注释(`:95`–`:100`)。
- `crypto/crypto_user.c`(§12):`crypto_del_alg()` 关于"不能注销核心算法"的注释(`:294`–`:298`);`include/uapi/linux/cryptouser.h` 的 `crypto_user_alg`/`CRYPTOCFGA_*`/`crypto_report_*` 定义(`:29`–`:80`、`:156`–`:216`);`crypto/algapi.c:160`–`:163` 对 `crypto_remove_spawns()` 的注释。
- `crypto/tcrypt.c`(§13):文件头 "Quick & dirty crypto benchmarking module"(`:3`);`tcrypt_mod_init()` 关于 `-EAGAIN` 的注释(`:2834`–`:2840`);`crypto/tcrypt.h` 的速度模板;`Documentation/crypto/api-intro.rst:83` 把 tcrypt 称为 "regression test module"。
- `fs/seq_file.c`:`seq_list_start()`/`seq_list_next()` 的实现;`Documentation/filesystems/seq_file.rst`(若存在)关于 seq_file 迭代器协议的说明。
- `net/core/sock.c`:`sock_kmalloc()` 上方关于 option memory 的注释(`:2902`–`:2904`)。
- 本系列文档:[00-crypto-overview.md](./00-crypto-overview.md)(总览与索引)、[01-crypto-core.md](./01-crypto-core.md)(算法注册表、`crypto_alg_sem`、`/proc/crypto` 初始化时机、`CRYPTO_ALG_KERN_DRIVER_ONLY`)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)(skcipher 前端、`CONT/NOTFINAL` 增量用法)、[04-crypto-hash.md](./04-crypto-hash.md)(hash 类型背后的 ahash)、[05-crypto-aead.md](./05-crypto-aead.md)(AEAD 类型与 `ALG_SET_AEAD_AUTHSIZE`)、[08-crypto-rng.md](./08-crypto-rng.md)(rng 类型、CAVP、空名单)、[09-crypto-acomp.md](./09-crypto-acomp.md)(`show` 回调与 `/proc/crypto` 的 type 行)、[10-crypto-async.md](./10-crypto-async.md)(§4.7 `/proc/crypto` 与 Netlink 报告)。
