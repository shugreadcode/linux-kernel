# 10 异步包装与引擎:cryptd、simd、pcrypt、crypto_engine、async_tx

> **对应源码**:`crypto/cryptd.c`、`crypto/simd.c`、`include/crypto/cryptd.h`、`include/crypto/internal/simd.h`、`lib/crypto/simd.c`、`include/linux/crypto.h`、`include/crypto/algapi.h`、`include/crypto/internal/skcipher.h`、`include/crypto/internal/aead.h`、`include/crypto/internal/hash.h`、`include/linux/local_lock.h`、`include/linux/local_lock_internal.h`、`include/linux/preempt.h`、`include/linux/workqueue.h`、`include/asm-generic/simd.h`、`arch/x86/include/asm/simd.h`、`arch/x86/kernel/fpu/core.c`、`arch/arm64/include/asm/simd.h`、`arch/arm/include/asm/simd.h`、`arch/riscv/include/asm/simd.h`、`arch/powerpc/crypto/aes-gcm-p10-glue.c`、`crypto/algapi.c`、`crypto/api.c`、`crypto/algboss.c`、`crypto/skcipher.c`、`crypto/aead.c`、`crypto/ahash.c`、`crypto/shash.c`、`crypto/testmgr.c`、`crypto/Kconfig`、`crypto/Makefile`、`crypto/pcrypt.c`、`include/crypto/pcrypt.h`、`kernel/padata.c`、`include/linux/padata.h`、`crypto/crypto_engine.c`、`include/crypto/engine.h`、`include/crypto/internal/engine.h`、`crypto/async_tx/`(`async_tx.c`、`async_memcpy.c`、`async_xor.c`、`async_pq.c`、`async_raid6_recov.c`、`raid6test.c`)、`include/linux/async_tx.h`、`include/linux/dmaengine.h`、`crypto/async_tx/Kconfig`、`crypto/async_tx/Makefile`、`init/Kconfig`、`drivers/dma/Kconfig`、`lib/Kconfig.debug`
> **内核版本**:v7.3.9
> **范围说明**:§1–§6 覆盖 `cryptd.c` 与 `simd.c` 两个文件;§7–§9 扩展到同属"异步包装与引擎"主题的另外三块——`crypto/pcrypt.c`(padata 并行 AEAD)、`crypto/crypto_engine.c`(硬件引擎队列与泵线程)、`crypto/async_tx/`(异步 memcpy/xor/pq/raid6,dmaengine 客户端);§10 给出四种机制的横向对照。

## 1. 概述

Linux 内核里有大量密码算法实现在内核态直接使用 SIMD/向量寄存器(x86 的 SSE/AVX、arm64 的 NEON/SVE、powerpc 的 VSX、riscv 的 V)。向量寄存器**不会**在所有上下文里被可靠保存:硬中断/NMI 里不能用、内核自己正在用 FPU 时不能嵌套、boot 早期还没初始化时也不能用。但 crypto 的调用者——网络协议栈、dm-crypt、AF_ALG——偏偏常常从软中断或 atomic 上下文调进来。于是有了两个"包装器":

- **`crypto/cryptd.c`(1029 行,"Software async crypto daemon")**:一个名为 `cryptd` 的**模板**(`crypto/cryptd.c:934(cryptd_tmpl)`),把任意**同步**软件算法包成**异步**算法,真正的工作在一个 per-CPU 的 kworker 里完成;另外导出一组 AEAD 专用 API(`cryptd_alloc_aead()` 等,`crypto/cryptd.c:940`),供 simd 使用。
- **`crypto/simd.c`(264 行,"Shared crypto SIMD helpers")**:把一个**内部**(`__` 前缀、`CRYPTO_ALG_INTERNAL`)AEAD 算法包成同名的公开 AEAD。`crypto_simd_usable()` 为真时**直接**调用内部算法;否则把请求转交给 `cryptd(<内部算法>)`,让它在可睡眠的 kworker 里执行。

两者的关系是单向的:本树中 **simd 是 `cryptd_alloc_aead()` 的唯一用户**(`crypto/simd.c:116(simd_aead_init)`,调用点 `:127`),而 cryptd 模板除了 simd 之外没有任何树内调用者会构造 `"cryptd(...)"` 名字——它只能由外部模块或用户态(AF_ALG 传入算法名)按需实例化。本树中 simd 的唯一用户是 powerpc P10 的 AES-GCM 驱动(`arch/powerpc/crypto/aes-gcm-p10-glue.c:408(p10_init)`),这也是 v7.3.9 里 simd.c 只剩 AEAD 支持、`skcipher`/`shash` 版本已被删除的原因。

三件事决定了这两个文件的全部复杂度:

1. **per-CPU 队列 + BH 关闭的本地锁 + "一次只处理一个"的 worker**:`cryptd_enqueue_request()`(`crypto/cryptd.c:132`)在 `local_bh_disable()` + `local_lock_nested_bh()` 保护下把请求挂进本 CPU 的 `struct crypto_queue`,`cryptd_queue_worker()`(`crypto/cryptd.c:166`)出队一个请求、完成它、若队列非空再把自己排回队列。`-EINPROGRESS`/`-EBUSY`/`-ENOSPC` 与 backlog 通知完全复用 [01-crypto-core.md](./01-crypto-core.md) 讲过的 `crypto_enqueue_request()` 语义。
2. **回调链——用请求自己的 `complete/data` 存放 worker 入口**:`cryptd_*_enqueue()` 把用户的 `complete/data` 藏进请求上下文里**内嵌的子请求**(或 `rctx`),再把请求自己的 `complete` 改成 `cryptd_skcipher_encrypt()` 之类的 worker 入口、`data` 改成请求本身。worker 只需 `crypto_request_complete(req, 0)` 就能"跳"进真正的执行函数。
3. **simd 的分流规则与 cryptd 的引用计数**:`simd_aead_encrypt()`(`crypto/simd.c:67`)在 `!crypto_simd_usable() || (in_atomic() && cryptd_aead_queued())` 时走 cryptd,否则直调子算法。`cryptd_aead_queued()`(`crypto/cryptd.c:973`)靠 `cryptd_aead_ctx.refcnt - 1` 得知"本 tfm 还有没有请求在排队";同一个 refcount 还负责在用户先于请求释放 tfm 时**延迟释放**(`cryptd_free_aead()`,`crypto/cryptd.c:981`)。

### 1.1 文件分工

| 文件 | 行数 | 角色 | 关键符号 |
| --- | ---- | ---- | -------- |
| `crypto/cryptd.c` | 1029 | `cryptd` 模板(三种前端:skcipher / ahash / aead)+ per-CPU 工作队列 + AEAD 导出 API | `cryptd_enqueue_request`(`:132`)、`cryptd_queue_worker`(`:166`)、`cryptd_create`(`:914`)、`cryptd_alloc_aead`(`:940`) |
| `include/crypto/cryptd.h` | 39 | `struct cryptd_aead` 与四个导出函数的原型 | `cryptd_aead_queued`(`:35`)、`__cryptd_aead_cast`(`:24`) |
| `crypto/simd.c` | 264 | SIMD 包装器:动态创建并注册 AEAD 包装算法 | `simd_aead_encrypt`(`:67`)、`simd_aead_init`(`:116`)、`simd_aead_create_compat`(`:150`)、`simd_register_aeads_compat`(`:209`) |
| `include/crypto/internal/simd.h` | 41 | `simd_register_aeads_compat()`/`simd_unregister_aeads()` 原型 + `crypto_simd_usable()` 宏 | `crypto_simd_usable()`(`:34`/`:37`) |
| `lib/crypto/simd.c` | 11 | 定义 per-CPU 的 `crypto_simd_disabled_for_test` | `:10` |
| `include/asm-generic/simd.h` 及各架构 `asm/simd.h` | — | `may_use_simd()`:本架构此刻能否使用向量寄存器 | x86 `:13`、arm64 `:27`、arm `:12`、riscv `:27`、generic `:17` |
| `include/crypto/algapi.h` | — | `struct crypto_queue`、`crypto_get_backlog()`、`crypto_request_complete()`、`CRYPTO_ALG_INHERITED_FLAGS` | `struct crypto_queue`(`:102`)、`crypto_get_backlog`(`:225`)、`crypto_request_complete`(`:267`) |
| `include/linux/local_lock.h` / `local_lock_internal.h` | — | `local_lock_nested_bh()` 系列:只能在中断关闭的上下文里用的本地锁 | `local_lock_nested_bh`(`include/linux/local_lock.h:97`)、`__local_lock_nested_bh`(`include/linux/local_lock_internal.h:219`,RT 版 `:279`) |

### 1.2 一个请求的三条路径

下面以 simd 包装的 AEAD(本树唯一的实例:powerpc `gcm(aes)` → `__gcm(aes)`)为例。同一个 `crypto_aead_encrypt(req)` 调用,根据当前上下文走三条不同的路径:

| 路径 | 判定条件(`crypto/simd.c:77`–`:78`) | 经过几层 | 在哪里执行子算法 | 返回值 |
| --- | --- | --- | --- | --- |
| (a) 直接调用 | `crypto_simd_usable()` 为真,且(非 atomic 或 cryptd 队列为空) | simd → `__x` | **调用者上下文**(可用 SIMD) | 子算法的同步返回值 |
| (b) 延迟到 cryptd | `crypto_simd_usable()` 为假(硬中断、NMI、FPU 被占用、自测强制禁用……) | simd → cryptd → `__x` | **本 CPU 的 kworker**(`WQ_PERCPU`) | `-EINPROGRESS`/`-EBUSY`,稍后回调 |
| (c) 为保序而延迟 | SIMD 可用,但 `in_atomic()` 且本 tfm 已有请求在 cryptd 队列里 | simd → cryptd → `__x` | 本 CPU 的 kworker | 同 (b) |

不经过 simd、直接用模板名分配 `cryptd(x)` 的调用者(AF_ALG、外部模块)只走 (b) 这一种路径,只是少了 simd 那一层。

```mermaid
flowchart TD
    U["用户 req(tfm = simd 包装 gcm(aes))"] --> E["simd_aead_encrypt<br/>crypto/simd.c:67"]
    E --> S["subreq = *req<br/>:75 把用户请求整体拷到 __ctx 区"]
    S --> D{"crypto_simd_usable() ?<br/>:77"}
    D -- 否 --> C1["child = cryptd tfm<br/>:79"]
    D -- 是 --> D2{"in_atomic() &&<br/>cryptd_aead_queued() ?<br/>:78"}
    D2 -- 是 --> C1
    D2 -- 否 --> C2["child = cryptd_aead_child()<br/>即内部算法 __x<br/>:81"]
    C1 --> F["aead_request_set_tfm(subreq, child)<br/>crypto_aead_encrypt(subreq)<br/>:83-85"]
    C2 --> Y["同步返回 err"]
    F --> G["cryptd_aead_encrypt_enqueue<br/>crypto/cryptd.c:814"]
    G --> H["cryptd_enqueue_request :132<br/>local_bh_disable + local_lock_nested_bh<br/>crypto_enqueue_request → -EINPROGRESS/-EBUSY/-ENOSPC<br/>refcount_inc;queue_work_on(本 CPU)"]
    H --> W["kworker: cryptd_queue_worker :166<br/>出队 1 个;backlog 先回调 -EINPROGRESS<br/>crypto_request_complete(req, 0)"]
    W --> R["cryptd_aead_crypt :728<br/>恢复用户回调;子请求指向 __x;<br/>crypt(subreq) 在 kworker 里同步执行"]
    R --> X["aead_request_complete(req, err)<br/>BH 关闭下调用用户回调<br/>refcount_dec_and_test → 可能释放 tfm"]
```

### 1.3 与直觉不符的几点

以下每条都能在当前源码树中直接核实:

| 常见说法/直觉 | v7.3.9 实际情况 |
| --- | --- |
| "cryptd 是一个内核线程(daemon)" | 没有专用线程。它是一个 `WQ_MEM_RECLAIM \| WQ_CPU_INTENSIVE \| WQ_PERCPU`、`max_active = 1` 的 workqueue(`crypto/cryptd.c:990(cryptd_init)`,`:994`–`:996`),加上每个 possible CPU 一个 `struct cryptd_cpu_queue`(`:36`)。"daemon" 只是历史名字 |
| "cryptd 可以把异步算法再包一层" | 不行。`cryptd_type_and_mask()` 把 `CRYPTO_ALG_ASYNC` 加进 mask、type 里该位为 0(`crypto/cryptd.c:211`),子算法**必须是同步**的;注释原话:"No point in cryptd wrapping an algorithm that's already async." |
| "cryptd(x) 包出来的是 ahash → ahash / skcipher → skcipher" | 三种前端的子算法分别是:**skcipher**(掩码 0x0e 下 lskcipher 也可,**skcipher 前端自己再适配**)、**shash**(不是 ahash,`crypto_grab_shash`,`crypto/cryptd.c:670`)、**aead**。哈希包装的 `export/import` 还是**同步**的(`:623`、`:630`),不入队 |
| "`cryptd(x)` 的 `cra_name` 就是 `cryptd(x)`" | `cra_name` 等于**子算法的** `cra_name`(`crypto/cryptd.c:224`),`cra_driver_name` 才是 `cryptd(<子算法 driver name>)`(`:220`);优先级是子算法 **+50**(`:226`)。于是对公开名字 `x` 而言,一旦 `cryptd(x)` 实例被创建,允许异步的按名查找会优先命中它(见 §4.2) |
| "cryptd_aead_queued() 查的是本 CPU 队列长度,所以注释要求不能换 CPU" | 实现是 `refcount_read(&ctx->refcnt) - 1`(`crypto/cryptd.c:977`),只读一个 refcount,与 CPU 无关;头文件里的 "Must be called without moving CPUs"(`include/crypto/cryptd.h:34`)是历史遗留(由代码推断) |
| "cryptd 的 tfm 由 `crypto_alloc_*()` 分配,`crypto_free_*()` 释放" | 模板实例路径确实如此,但 `cryptd_alloc_aead()` 路径的 tfm 带 **refcount**:`cryptd_free_aead()` 可能并不真正释放,要等最后一个在队请求完成(`crypto/cryptd.c:771`)。两个路径共用同一个 `cryptd_aead_ctx`,模板路径下 refcount 恒为 0,入队时跳过 `refcount_inc`(`:151`–`:154`) |
| "simd 只在 `!may_use_simd()` 时才用 cryptd" | 还有一种情况:SIMD 可用但 `in_atomic()` 且 cryptd 队列里已有同 tfm 的请求(`crypto/simd.c:78`),为了**不乱序**也走 cryptd |
| "simd 是 skcipher/shash/aead 都支持的通用包装" | v7.3.9 的 `crypto/simd.c` 只剩 AEAD(`simd_register_aeads_compat()`),文件头注释也只说 AEAD;唯一树内用户是 powerpc P10 AES-GCM |
| "setkey/setauthsize 也会被 cryptd 排到 kworker 里" | 不会。`cryptd_*_setkey`/`setauthsize` 都是同步地转给子算法,在**调用者上下文**执行(`crypto/cryptd.c:710`、`:719`);只有 `encrypt/decrypt`(哈希的 `init/update/final/finup/digest`)入队 |

### 1.4 消费者与提供者一览

| 角色 | 代码位置 | 用法要点 |
| --- | --- | --- |
| powerpc P10 AES-GCM 驱动 | `arch/powerpc/crypto/aes-gcm-p10-glue.c:371(gcm_aes_algs)`,`:415(simd_register_aeads_compat)` | 注册两个内部 AEAD `__gcm(aes)`/`__aes_gcm_p10`、`__rfc4106(gcm(aes))`/`__rfc4106_aes_gcm_p10`(优先级 2100,`CRYPTO_ALG_INTERNAL`,`:380`–`:403`);simd 为它们各生成公开包装 `gcm(aes)`/`aes_gcm_p10`、`rfc4106(gcm(aes))`/`rfc4106_aes_gcm_p10`。内部算法直接 `vsx_begin()`(`:70`)用 VSX,**自己不检查上下文**,完全依赖包装器 |
| simd(`crypto/simd.c`) | `:127(cryptd_alloc_aead)` | 每个 simd tfm 持有一个 `cryptd(__x)` tfm;`:78`/`:99` 用 `cryptd_aead_queued()` 决定是否保序 |
| 自测 | `crypto/testmgr.c:1182(crypto_disable_simd_for_test)`,`:1139`–`:1142`(生成 `nosimd` 配置) | `CONFIG_CRYPTO_SELFTESTS_FULL` 下把本 CPU 的 `crypto_simd_disabled_for_test` 置真,强制 simd 包装走 cryptd 路径,以测试"无 SIMD 回退" |
| 外部模块 / 用户态 AF_ALG | 名字 `"cryptd(<alg>)"` 经 cryptomgr 实例化(`crypto/algboss.c:61`) | 本树没有任何 C 源码构造这个名字;模板仍可用,`MODULE_ALIAS_CRYPTO("cryptd")`(`crypto/cryptd.c:1029`)保证按名自动加载 |

## 2. 关键数据结构

### 2.1 队列:三种结构叠在一起

```c
struct cryptd_cpu_queue {                 /* crypto/cryptd.c:36 */
	local_lock_t bh_lock;
	struct crypto_queue queue;
	struct work_struct work;
};

struct cryptd_queue {                     /* crypto/cryptd.c:42 */
	/*
	 * Protected by disabling BH to allow enqueueing from softinterrupt and
	 * dequeuing from kworker (cryptd_queue_worker()).
	 */
	struct cryptd_cpu_queue __percpu *cpu_queue;
};

struct crypto_queue {                     /* include/crypto/algapi.h:102 */
	struct list_head list;
	struct list_head *backlog;             /* 指向第一个"backlog"请求;== &list 表示没有 */
	unsigned int qlen;
	unsigned int max_qlen;
};
```

整个 cryptd 模块只有一个 `static struct cryptd_queue queue`(`crypto/cryptd.c:912`),所有实例、所有类型的 tfm 共用它;但每个 CPU 有自己的 `cryptd_cpu_queue`,彼此独立。

- **`bh_lock`** 不是自旋锁(非 RT 下),而是 `local_lock_t`:非 RT 内核上 `__local_lock_nested_bh()` 只做 `lockdep_assert_in_softirq()` + lockdep 标注(`include/linux/local_lock_internal.h:219`),真正的互斥靠 `local_bh_disable()` 保证本 CPU 的软中断不会插入;PREEMPT_RT 下它退化为真正的 `spin_lock()`(`:279`),因为 RT 的 `local_bh_disable()` 不再阻止抢占。
- **`queue`** 是通用的 `struct crypto_queue`,`crypto_init_queue(&cpu_queue->queue, max_cpu_qlen)`(`crypto/cryptd.c:112`)在 `cryptd_init_queue()` 里初始化,`max_cpu_qlen` 来自模块参数 `cryptd_max_cpu_qlen`(默认 1000,`crypto/cryptd.c:30`–`:31`)。
- **`work`** 每 CPU 一个 `work_struct`,回调是 `cryptd_queue_worker`(`:114`)。配合 `max_active = 1`,同一时刻每个 CPU 最多只有一个 cryptd 工作项在跑。

### 2.2 三种前端的实例 / tfm / 请求上下文

cryptd 为三种前端各定义了一组"实例上下文 + tfm 上下文 + 请求上下文"。它们的前两个字段布局是刻意对齐的:

| 类型 | 实例上下文(挂在 `crypto_instance` 后) | tfm 上下文(`cra_ctxsize`) | 请求上下文(`reqsize`) |
| --- | --- | --- | --- |
| skcipher | `struct skcipherd_instance_ctx`(`:57`):`crypto_skcipher_spawn spawn; cryptd_queue *queue` | `struct cryptd_skcipher_ctx`(`:70`):`refcount_t refcnt; crypto_skcipher *child` | `struct cryptd_skcipher_request_ctx`(`:75`)= 一个完整的 `struct skcipher_request` |
| ahash | `struct hashd_instance_ctx`(`:63`):`crypto_shash_spawn spawn; cryptd_queue *queue` | `struct cryptd_hash_ctx`(`:79`):`refcount_t refcnt; crypto_shash *child` | `struct cryptd_hash_request_ctx`(`:84`):`complete, data, struct shash_desc desc` |
| aead | `struct aead_instance_ctx`(`:69`):`crypto_aead_spawn aead_spawn; cryptd_queue *queue` | `struct cryptd_aead_ctx`(`:90`):`refcount_t refcnt; crypto_aead *child` | `struct cryptd_aead_request_ctx`(`:95`)= 一个完整的 `struct aead_request` |

两条布局约束:

- **三种 `crypto_*_spawn` 都恰好是 `struct crypto_spawn base;`**(`include/crypto/internal/skcipher.h:49`、`include/crypto/internal/hash.h:74`、`include/crypto/internal/aead.h:29`),所以 `struct cryptd_instance_ctx`(`:50`,从不真正分配)可以当作三种实例上下文的"公共视图":`cryptd_get_queue()`(`crypto/cryptd.c:193`)把实例上下文强转成它,只读第二个字段 `->queue`。
- **三种 tfm 上下文都以 `refcount_t refcnt` 开头**,所以 `cryptd_enqueue_request()` 可以不看前端类型,直接 `refcnt = crypto_tfm_ctx(request->tfm)` 取到引用计数(`:144`)。

`reqsize` 的计算在各自的 `init_tfm` 里:

```c
/* skcipher,crypto/cryptd.c:358 */
crypto_skcipher_set_reqsize(tfm, sizeof(struct cryptd_skcipher_request_ctx) +
			     crypto_skcipher_reqsize(cipher));
/* ahash,:449 */
crypto_ahash_set_reqsize(tfm, sizeof(struct cryptd_hash_request_ctx) +
			 crypto_shash_descsize(hash));
/* aead,:837 */
crypto_aead_set_reqsize(tfm, sizeof(struct cryptd_aead_request_ctx) +
			 crypto_aead_reqsize(cipher));
```

请求上下文都是一个"内嵌的子请求 + 子算法需要的上下文":`struct skcipher_request`/`struct aead_request` 末尾的 `__ctx[]`(`include/crypto/skcipher.h:50`、`include/crypto/aead.h:101`)紧跟在 `sizeof()` 之后,正好放子算法的 `reqsize`;`struct shash_desc` 末尾的 `__ctx[]`(`include/crypto/hash.h:173`)同理放子 shash 的 `descsize`。

### 2.3 simd 的结构

```c
struct simd_aead_alg {                    /* crypto/simd.c:38 */
	const char *ialg_name;                /* 内部算法的 driver name,带 "__",如 "__aes_gcm_p10" */
	struct aead_alg alg;                  /* 公开的包装算法,如 cra_name "gcm(aes)" */
};

struct simd_aead_ctx {                    /* crypto/simd.c:43 */
	struct cryptd_aead *cryptd_tfm;       /* 指向 cryptd(__x) 的 tfm */
};

struct cryptd_aead {                      /* include/crypto/cryptd.h:20 */
	struct crypto_aead base;               /* 对 struct crypto_aead 的零开销"类型标签" */
};
```

`struct cryptd_aead` 没有任何额外字段,`__cryptd_aead_cast()`(`include/crypto/cryptd.h:24`)就是一个指针强转。它的存在只是为了让 `cryptd_alloc_aead()` 返回一个与普通 `struct crypto_aead *` 类型不同的指针,从而只能交给 `cryptd_aead_child()`/`cryptd_aead_queued()`/`cryptd_free_aead()` 使用。`struct simd_aead_alg` 同理:它把 `ialg_name` 放在 `struct aead_alg` **前面**,`simd_aead_init()` 用 `container_of(alg, struct simd_aead_alg, alg)`(`crypto/simd.c:125`)从 tfm 的算法对象反查内部算法名。

### 2.4 请求对象的内存布局

**simd → cryptd → 子算法的三层链**。`simd_aead_init()` 这样算 reqsize(`crypto/simd.c:134`–`:136`):

```c
	reqsize = max(crypto_aead_reqsize(cryptd_aead_child(cryptd_tfm)),
		      crypto_aead_reqsize(&cryptd_tfm->base));
	reqsize += sizeof(struct aead_request);
```

其中 `crypto_aead_reqsize(&cryptd_tfm->base)` = `sizeof(struct aead_request) + reqsize(子算法)`(§2.2)。于是用户分配一个 simd 请求时,`__ctx[]` 区的布局是:

```text
      ┌────────────────────────────┬────────────────────────────┬────────────────────────────┬───────────────┐
req ─►│ struct aead_request  U     │ struct aead_request  S1     │ struct aead_request  S2     │ __x 的请求上下文│
      │ base.tfm   = simd 包装      │ base.tfm = cryptd(__x)      │ base.tfm = __x              │ (reqsize(__x)) │
      │ complete/data = 用户         │ complete/data = 用户(拷贝)  │ complete = NULL             │               │
      │ flags = 用户 flags           │ flags = 用户 flags          │ flags = MAY_SLEEP           │               │
      └────────────────────────────┴────────────────────────────┴────────────────────────────┴───────────────┘
        ▲ aead_request_ctx(U) = S1     ▲ aead_request_ctx(S1) = S2 = cryptd_aead_request_ctx.req
```

- **S1** 是 simd 的子请求:`*subreq = *req`(`crypto/simd.c:75`)整体拷贝 U,再把 `base.tfm` 改成 cryptd 或 `__x`(`:83`)。它的 `__ctx[]` 区就是 S2 开始的位置。
- **S2** 是 cryptd 的子请求:`cryptd_aead_enqueue()` 把用户的回调存进 `S2->base`(`crypto/cryptd.c:807`–`:808`),worker 里再把它指向 `__x`(`:749`)。S2 的 `__ctx[]` 区给 `__x` 自己用。
- 三层 `struct aead_request` 首尾相接,每层 `sizeof(struct aead_request)` 都是 80 字节(x86-64 下按字段推算:`crypto_async_request` 48 + `assoclen`/`cryptlen` 8 + `iv`/`src`/`dst` 24),所以 p10 GCM 这种 `reqsize(__x) == 0` 的算法,simd tfm 的 `reqsize` 恰好是 160。

**只有 cryptd 模板(无 simd)时**是一层链:用户请求的 `__ctx[]` 直接就是 `cryptd_*_request_ctx`,skcipher/aead 是一个内嵌子请求,ahash 是 `{complete, data, desc}`。

### 2.5 相关 flag

| flag | 值/位置 | 在本篇里的作用 |
| --- | --- | --- |
| `CRYPTO_ALG_ASYNC` | `0x80`,`include/linux/crypto.h:44` | cryptd 实例与 simd 包装**都置位**(实例向调用者声明"我可能 -EINPROGRESS");同时 `cryptd_type_and_mask()` 用它要求子算法**不带**该位 |
| `CRYPTO_ALG_INTERNAL` | `0x2000`,`include/linux/crypto.h:83` | 内部算法只允许被带 `CRYPTO_ALG_INTERNAL` 的查找命中;cryptd 把它从 `algt->type/mask` 里"过滤"出来传给子算法查找,并从子算法**继承**到实例上 |
| `CRYPTO_ALG_OPTIONAL_KEY` | `0x4000`,`include/linux/crypto.h:89` | 哈希实例从 shash 子算法继承(`crypto/cryptd.c:681`) |
| `CRYPTO_ALG_INHERITED_FLAGS` | `ASYNC \| NEED_FALLBACK \| ALLOCATES_MEMORY`,`include/crypto/algapi.h:242` | "外层算法在内层有这些 flag 时也必须有"的集合。`cryptd_type_and_mask()` 用 `crypto_algt_inherited_mask(algt)`(`:252`)把调用者对这些位的限制**下传**给子算法查找;simd 包装则直接把内层的这些位拷到包装算法上(`crypto/simd.c:170`–`:171`) |
| `CRYPTO_TFM_REQ_MAY_BACKLOG` | `0x400`,`include/linux/crypto.h:152` | 决定队满时 `-ENOSPC`(不入队)还是 `-EBUSY`(入队并成为 backlog) |
| `CRYPTO_TFM_REQ_MAY_SLEEP` | `0x200`,`include/linux/crypto.h:151` | cryptd 给子请求**强制**置上(`crypto/cryptd.c:264`、`:750`),因为子请求在 kworker 里执行 |
| `CRYPTO_TFM_REQ_ON_STACK` | `0x800`,`include/linux/crypto.h:153` | `crypto_ahash_init()` 对"栈上请求 + async 算法"返回 `-EAGAIN`(`crypto/ahash.c:379`);`crypto_skcipher_encrypt()`/`crypto_aead_encrypt()` **没有**这个检查(见 §1.3) |
| `CRYPTO_TFM_REQ_MASK` | `0x000fff00`,`include/linux/crypto.h:149` | `setkey` 时从父 tfm 复制到子 tfm 的 flag 集合(`crypto/cryptd.c:239`–`:241`、`:468`–`:470`、`crypto/simd.c:53`–`:54`) |

## 3. 核心流程

### 3.1 模块初始化:一个 workqueue、一套 per-CPU 队列、一个模板

```text
cryptd_init()                                            crypto/cryptd.c:990
  ├─ cryptd_wq = alloc_workqueue("cryptd",
  │       WQ_MEM_RECLAIM | WQ_CPU_INTENSIVE | WQ_PERCPU, 1)   :994-996
  ├─ cryptd_init_queue(&queue, cryptd_max_cpu_qlen)          :1000
  │    ├─ alloc_percpu(struct cryptd_cpu_queue)              :107
  │    └─ for_each_possible_cpu:
  │         crypto_init_queue(&cpu_queue->queue, max_cpu_qlen)
  │         INIT_WORK(&cpu_queue->work, cryptd_queue_worker)
  │         local_lock_init(&cpu_queue->bh_lock)              :110-114
  │    pr_info("cryptd: max_cpu_qlen set to %d\n", ...)       :116
  └─ crypto_register_template(&cryptd_tmpl)                   :1004
```

三个 workqueue 标志(`include/linux/workqueue.h:375`、`:377`、`:406`)的含义:

- **`WQ_MEM_RECLAIM`**:给这个 wq 配一个 rescuer 线程,保证在内存回收路径里也能推进——cryptd 的请求可能在 reclaim 相关的 crypto 调用中被提交,不能因为没有 worker 可调度而死锁。
- **`WQ_CPU_INTENSIVE`**:工作项不计入并发管理,长时间占用 CPU 的加解密不会阻塞同一 worker pool 的其他工作项。
- **`WQ_PERCPU`**(默认类型,显式写出):每个 CPU 一套 pwq。`cryptd_enqueue_request()` 用 `queue_work_on(smp_processor_id(), ...)`(`:149`)把工作项**钉在提交请求的 CPU**上,与 `cpu_queue` 的 CPU 一致,所以 `cryptd_queue_worker()` 里 `queue_work(cryptd_wq, &cpu_queue->work)`(`:190`)虽然没指定 CPU,对 per-cpu wq 来说仍是当前 CPU(`kernel/workqueue.c:2381`–`:2385`,`WORK_CPU_UNBOUND` 对非 unbound wq 取 `raw_smp_processor_id()`),而运行这个工作项的 kworker 本来就绑定在该 CPU 的 pool 上。

卸载顺序(`cryptd_exit`,`:1017`):`destroy_workqueue()` 先排空所有 pending 工作项(每个请求都会被完成),然后 `cryptd_fini_queue()` 对每个 CPU 做 `BUG_ON(cpu_queue->queue.qlen)`(`:127`)再 `free_percpu`,最后注销模板。

### 3.2 实例化:`cryptd_create()` 的一次三分派

调用者用 `"cryptd(x)"` 名字分配算法时,`crypto_alg_mod_lookup()` 找不到现成算法就会建一个 larval 并唤醒 `cryptomgr_probe`(`crypto/algboss.c:50`),后者调用 `tmpl->create(tmpl, tb)`(`:61`)。`tb[0]` 是 `struct crypto_attr_type`,其 `type/mask` 来自 larval(`crypto/algboss.c:147`–`:148`),也就是**前端**的 `crypto_type.type/maskset` 加上调用者的要求。

```c
static int cryptd_create(struct crypto_template *tmpl, struct rtattr **tb)   /* :914 */
{
	...
	switch (algt->type & algt->mask & CRYPTO_ALG_TYPE_MASK) {
	case CRYPTO_ALG_TYPE_LSKCIPHER:                                        /* :923 */
		return cryptd_create_skcipher(tmpl, tb, algt, &queue);
	case CRYPTO_ALG_TYPE_HASH:                                             /* :925 */
		return cryptd_create_hash(tmpl, tb, algt, &queue);
	case CRYPTO_ALG_TYPE_AEAD:                                             /* :927 */
		return cryptd_create_aead(tmpl, tb, algt, &queue);
	}
	return -EINVAL;
}
```

| 调用者 | 前端 type / maskset | `type & mask & 0x0f` | 分派到 |
| --- | --- | --- | --- |
| `crypto_alloc_skcipher("cryptd(x)")` | `SKCIPHER`(0x05)/ 0x0e(`crypto/skcipher.c:619`–`:620`) | 0x04 | `cryptd_create_skcipher()`(`:379`) |
| `crypto_alloc_ahash("cryptd(x)")` | `AHASH`(0x0f)/ 0x0e(`crypto/ahash.c:824`–`:825`) | 0x0e | `cryptd_create_hash()`(`:650`) |
| `crypto_alloc_aead("cryptd(x)")` | `AEAD`(0x03)/ 0x0f(`crypto/aead.c:184`–`:185`) | 0x03 | `cryptd_create_aead()`(`:857`) |
| `crypto_alloc_shash("cryptd(x)")` | `SHASH`(0x0e)/ 0x0f | 0x0e | 也进 `cryptd_create_hash()`,但实例注册成 AHASH(0x0f),之后按 shash 类型查找**对不上**,调用者得到 `-ENOENT` |
| `crypto_alloc_lskcipher("cryptd(x)")` | `LSKCIPHER`(0x04)/ 0x0f | 0x04 | 也进 `cryptd_create_skcipher()`,实例是 SKCIPHER(0x05),同样对不上 |

所以 `case CRYPTO_ALG_TYPE_LSKCIPHER` 的真实含义是"skcipher 家族(0x04 | 0x05)"——又是 [09-crypto-acomp.md](./09-crypto-acomp.md) §4.1 那个 0x0e 掩码技巧。

三个 `create_*` 的骨架完全一样:

```text
cryptd_create_skcipher(tmpl, tb, algt, queue)                 crypto/cryptd.c:379
  ├─ cryptd_type_and_mask(algt, &type, &mask)                 :200 → 见 §4.1
  ├─ inst = kzalloc(sizeof(*inst) + sizeof(*ctx))             :393
  ├─ ctx->queue = queue                                        :398
  ├─ crypto_grab_skcipher(&ctx->spawn, inst, crypto_attr_alg_name(tb[1]), type, mask)   :400
  │     └─ 子算法查找:type = SKCIPHER [| INTERNAL], mask = 0x0e | ASYNC [| INTERNAL | inherited]
  ├─ alg = crypto_spawn_skcipher_alg_common(&ctx->spawn)     :405
  ├─ cryptd_init_instance(inst, &alg->base)                   :406 → 见 §4.2
  ├─ inst->alg.base.cra_flags |= CRYPTO_ALG_ASYNC | (子算法的 INTERNAL)                  :410-411
  ├─ ivsize / chunksize / min_keysize / max_keysize 从子算法抄  :412-415
  ├─ cra_ctxsize = sizeof(struct cryptd_skcipher_ctx)         :417
  ├─ init / exit / setkey / encrypt / decrypt                 :419-424
  ├─ inst->free = cryptd_skcipher_free                        :426
  └─ skcipher_register_instance(tmpl, inst)                   :428 → crypto_register_instance(crypto/algapi.c:664)
```

`*_register_instance()` 会调各自的 `*_prepare_alg()` 设置 `cra_type` 与类型位(`crypto/skcipher.c:689(skcipher_prepare_alg)`、`crypto/ahash.c:873(ahash_prepare_alg)`、`crypto/aead.c:230(aead_prepare_alg)`),然后 `crypto_register_instance()` 把 `cra_module` 设成模板所属模块(`crypto/algapi.c:677`)——`cryptd_alloc_aead()` 正是靠这一点确认拿到的是 cryptd 实例(`:953`)。

三处细节差别:

- **哈希**:子算法是 shash,`crypto_grab_shash()` 用 `crypto_shash_type`(maskset 0x0f,`crypto/shash.c:368`),只有 shash 能命中。实例继承 `INTERNAL | OPTIONAL_KEY`(`crypto/cryptd.c:680`–`:681`),`digestsize`/`statesize` 抄自子算法(`:683`–`:684`),仅当子算法有 `setkey` 时才装 `cryptd_hash_setkey`(`:696`–`:697`)。`ahash_prepare_alg()` 要求 `statesize != 0`(`crypto/ahash.c:878`),cryptd 实例因为置了 `ASYNC` 而跳过 `MAX_SYNC_HASH_REQSIZE` 检查(`:884`–`:886`)。
- **AEAD**:`ivsize`/`maxauthsize` 抄自子算法(`:892`–`:893`),但 **`chunksize` 没有抄**,`aead_prepare_alg()` 会把它回落成 `cra_blocksize`(`crypto/aead.c:238`–`:239`);对 `gcm(aes)` 这类 blocksize = 1、chunksize = 16 的算法,`cryptd(gcm(aes))` 的 chunksize 变成 1。它只影响 `skcipher_walk_aead()` 的 stride(`crypto/skcipher.c:342`),即把 cryptd 实例再当作 `authenc` 等 AEAD 模板的内层时才会显现;simd 包装则正确地抄了 chunksize(`crypto/simd.c:180`)。
- **skcipher**:`chunksize` 有抄(`:413`);`walksize`/`statesize` 没设,由 `skcipher_prepare_alg()` 回落为 chunksize / `noimport`+`noexport`(`crypto/skcipher.c:701`–`:706`)。

### 3.3 入队:`cryptd_enqueue_request()`

```c
static int cryptd_enqueue_request(struct cryptd_queue *queue,          /* :132 */
				  struct crypto_async_request *request)
{
	int err;
	struct cryptd_cpu_queue *cpu_queue;
	refcount_t *refcnt;

	local_bh_disable();                                              /* :139 */
	local_lock_nested_bh(&queue->cpu_queue->bh_lock);               /* :140 */
	cpu_queue = this_cpu_ptr(queue->cpu_queue);                    /* :141 */
	err = crypto_enqueue_request(&cpu_queue->queue, request);      /* :142 */

	refcnt = crypto_tfm_ctx(request->tfm);                         /* :144 */

	if (err == -ENOSPC)                                            /* :146 */
		goto out;

	queue_work_on(smp_processor_id(), cryptd_wq, &cpu_queue->work); /* :149 */

	if (!refcount_read(refcnt))                                    /* :151 */
		goto out;

	refcount_inc(refcnt);                                          /* :154 */

out:
	local_unlock_nested_bh(&queue->cpu_queue->bh_lock);             /* :156 */
	local_bh_enable();                                              /* :157 */

	return err;
}
```

逐步解读:

1. **`local_bh_disable()` + `local_lock_nested_bh()`**:关 BH 后本 CPU 不会跑软中断,`this_cpu_ptr()` 取到的 `cpu_queue` 在临界区内稳定;`local_lock_nested_bh` 在非 RT 上只是 lockdep 标注(它断言"当前确实在 softirq 上下文",即 BH 已关),在 RT 上是一把真正的自旋锁。入队(软中断或进程上下文)与出队(kworker)用**同一把** `bh_lock`,所以 `cryptd_queue_worker()` 也用 `__local_lock_nested_bh()`(`:176`)。
2. **`crypto_enqueue_request()`**(`crypto/algapi.c:969`):返回值三选一——`-EINPROGRESS`(已入队)、`-EBUSY`(队列满但请求带 `MAY_BACKLOG`,已入队并成为 backlog 起点)、`-ENOSPC`(队列满且不允许 backlog,**未入队**)。
3. **`-ENOSPC` 直接走人**:不排队工作项、不增引用计数,调用者得到错误。
4. **`queue_work_on(本 CPU)`**:无论工作项是否已在队列/正在执行都调一次。worker 末尾的 `if (cpu_queue->queue.qlen) queue_work(...)`(`:189`–`:190`)在锁外检查,与入队侧的 `queue_work_on()` 互为兜底:只要"入队"发生了,就一定有人把工作项排上去;重复排队由 workqueue 的 pending 位去重。
5. **引用计数**:只有 `cryptd_alloc_aead()` 分配的 tfm 才把 `refcnt` 设成 1(`:959`);模板实例路径下 `refcnt` 恒为 0(kzalloc 的 ctx),这里读到 0 就跳过。非 0 则 `refcount_inc`,记录"这个 tfm 又多了一个在队请求"。

三种 `*_enqueue()` 在调用它之前做的事完全一样(`:327`–`:330`、`:482`–`:485`、`:807`–`:810`):把用户的 `complete/data` 存进子请求(或 `rctx`),再把请求自己的 `complete` 换成 worker 入口、`data` 换成请求本身:

```c
	subreq->base.complete = req->base.complete;   /* 藏起用户回调 */
	subreq->base.data = req->base.data;
	req->base.complete = compl;                   /* compl = cryptd_skcipher_encrypt 等 */
	req->base.data = req;
	return cryptd_enqueue_request(queue, &req->base);
```

### 3.4 出队:`cryptd_queue_worker()`

```c
static void cryptd_queue_worker(struct work_struct *work)               /* :166 */
{
	cpu_queue = container_of(work, struct cryptd_cpu_queue, work);

	local_bh_disable();                                              /* :175 */
	__local_lock_nested_bh(&cpu_queue->bh_lock);                   /* :176 */
	backlog = crypto_get_backlog(&cpu_queue->queue);               /* :177 */
	req = crypto_dequeue_request(&cpu_queue->queue);               /* :178 */
	__local_unlock_nested_bh(&cpu_queue->bh_lock);                 /* :179 */
	local_bh_enable();                                               /* :180 */

	if (!req)
		return;

	if (backlog)
		crypto_request_complete(backlog, -EINPROGRESS);        /* :186 */
	crypto_request_complete(req, 0);                                 /* :187 */

	if (cpu_queue->queue.qlen)
		queue_work(cryptd_wq, &cpu_queue->work);                  /* :190 */
}
```

- **一次只出一个**。注释:"Only handle one request at a time to avoid hogging crypto workqueue."(`:172`–`:174`)。处理完再把自己排回去,让同一 pool 里的其他工作项有机会插进来。
- **`crypto_get_backlog()`**(`include/crypto/algapi.h:225`)在出队**之前**取:若它非空,说明出队的这个请求就是 backlog 起点,先给它 `-EINPROGRESS` 通知("你已从 backlog 转为正在处理"),再以 `err = 0` 真正执行。`crypto_dequeue_request()`(`crypto/algapi.c:1003`)会把 `backlog` 指针推进到下一个。
- **`crypto_request_complete(req, 0)`**(`include/crypto/algapi.h:267`)就是 `req->complete(req->data, 0)`,而此时 `req->complete` 是 `cryptd_skcipher_encrypt`/`cryptd_hash_update`/`cryptd_aead_encrypt` 之类,`req->data` 是请求本身——这就是"跳"到执行函数的方式。
- 一个请求的生命周期里,同一个 `complete` 函数会被调用**最多两次**:`err = -EINPROGRESS`(backlog 通知,如果有)和 `err = 0`(执行)。

### 3.5 完成回调链:以 skcipher 为例

```c
static struct skcipher_request *cryptd_skcipher_prepare(          /* :246 */
	struct skcipher_request *req, int err)
{
	struct cryptd_skcipher_request_ctx *rctx = skcipher_request_ctx(req);
	struct skcipher_request *subreq = &rctx->req;

	req->base.complete = subreq->base.complete;                   /* :254 把用户回调还回请求 */
	req->base.data = subreq->base.data;                           /* :255 */

	if (unlikely(err == -EINPROGRESS))
		return NULL;                                         /* backlog 通知:什么都不做 */

	ctx = crypto_skcipher_ctx(crypto_skcipher_reqtfm(req));
	child = ctx->child;
	skcipher_request_set_tfm(subreq, child);                      /* :263 */
	skcipher_request_set_callback(subreq, CRYPTO_TFM_REQ_MAY_SLEEP, NULL, NULL);   /* :264 */
	skcipher_request_set_crypt(subreq, req->src, req->dst, req->cryptlen, req->iv); /* :266 */
	return subreq;
}

static void cryptd_skcipher_encrypt(void *data, int err)          /* :294 */
{
	struct skcipher_request *req = data;

	subreq = cryptd_skcipher_prepare(req, err);
	if (likely(subreq))
		err = crypto_skcipher_encrypt(subreq);               /* 子算法是同步的,这里返回最终 err */

	cryptd_skcipher_complete(req, err, cryptd_skcipher_encrypt);
}

static void cryptd_skcipher_complete(struct skcipher_request *req, int err,   /* :272 */
				     crypto_completion_t complete)
{
	int refcnt = refcount_read(&ctx->refcnt);                     /* :279 回调前先快照 */

	local_bh_disable();                                           /* :281 */
	skcipher_request_complete(req, err);                          /* :282 用户回调,BH 关闭 */
	local_bh_enable();

	if (unlikely(err == -EINPROGRESS)) {                          /* :285 backlog 通知 */
		subreq->base.complete = req->base.complete;           /* :286 再把用户回调藏回子请求 */
		subreq->base.data = req->base.data;
		req->base.complete = complete;                        /* :288 重新武装 worker 入口 */
		req->base.data = req;
	} else if (refcnt && refcount_dec_and_test(&ctx->refcnt))     /* :290 最终完成 */
		crypto_free_skcipher(tfm);
}
```

几个要点:

- **`prepare` 先无条件还原用户回调**,再判断 `err`。这样 backlog 通知路径(`err == -EINPROGRESS`)也能用正确的 `complete/data` 调用用户;执行路径则继续把子请求指向子算法、强制 `MAY_SLEEP`、抄 `src/dst/cryptlen/iv`。
- **`complete` 以 BH 关闭调用用户回调**。这与硬件驱动在中断/软中断里完成请求时的环境一致,`cryptd_aead_crypt()`(`:762`–`:764`)和 `cryptd_hash_complete()`(`:511`–`:513`)同样如此。
- **`-EINPROGRESS` 分支 = 重新武装**。backlog 通知之后请求还在队列里,worker 稍后出队时会再次 `crypto_request_complete(req, 0)`,所以必须把 `req->base.complete` 换回 worker 入口;用户回调则先存回 `subreq->base`,等下一轮 `prepare` 再取出来。
- **refcount 快照在回调之前**(`:279`):用户回调里可能调用 `crypto_free_*()` 释放 tfm,提前读好 refcount 就不必在回调之后再碰 `ctx`。
- **最终完成时 `refcount_dec_and_test()` 归还入队时拿的那份引用**;若减到 0,说明用户已先调用 `cryptd_free_aead()`,此时才真正 `crypto_free_skcipher(tfm)`/`crypto_free_aead(tfm)`。

### 3.6 AEAD 变体:`cryptd_aead_crypt()`

AEAD 把 `prepare` 与 `complete` 合成一个函数(`:728`),结构相同,但有三处差异:

1. 直接调用 `crypto_aead_alg(child)->encrypt/decrypt`(`:783`、`:795`)而不是 `crypto_aead_encrypt(subreq)`——绕过了 `CRYPTO_TFM_NEED_KEY` 检查(`crypto/aead.c:88`),不过子 tfm 的 key 是由 `cryptd_aead_setkey()` 同步设置的,状态一致。
2. 子请求多设置了 `assoclen`(`aead_request_set_ad`,`:754`)。
3. `cryptd_aead_setkey()`/`setauthsize()`(`:710`、`:719`)不传播 `CRYPTO_TFM_REQ_MASK` 标志,而 skcipher/hash 的 setkey 会传播(`:239`–`:241`、`:468`–`:470`)——无实际影响,只是不对称。

### 3.7 哈希变体:每个操作单独入队

`ahash` 的五个操作 `init/update/final/finup/digest` 各有自己的 `*_enqueue`(入队)和 `*_op` 工作函数:

| 用户调用 | `*_enqueue`(把 worker 入口设为) | worker 里的工作函数 | 实际执行 |
| --- | --- | --- | --- |
| `init` | `:542` → `cryptd_hash_init` | `:522` | `desc->tfm = child; crypto_shash_init(desc)`(`:534`–`:536`) |
| `update` | `:559` → `cryptd_hash_update` | `:547` | `shash_ahash_update(req, desc)`(SG 游走,`crypto/ahash.c:171`) |
| `final` | `:576` → `cryptd_hash_final` | `:564` | `crypto_shash_final(desc, req->result)` |
| `finup` | `:593` → `cryptd_hash_finup` | `:581` | `shash_ahash_finup(req, desc)`(`crypto/ahash.c:184`) |
| `digest` | `:618` → `cryptd_hash_digest` | `:598` | `desc->tfm = child; shash_ahash_digest(req, desc)`(`:610`–`:612`) |
| `export` / `import` | **不入队** | — | `:623` / `:630`,同步执行 |

状态保存在请求上下文里的 `struct shash_desc desc`(`:87`)——`desc->tfm` 在 `init`/`digest`/`import` 里设置,`update/final/finup` 直接复用。这意味着 `cryptd_hash_export()` 返回的是**子 shash 的内部状态**,与直接用该 shash 的 `export` 字节兼容(同一个 `statesize`),可以 import 给另一个普通 shash/ahash 实例。`cryptd_hash_complete()`(`:504`)与 skcipher 版唯一的不同是 `-EINPROGRESS` 判断没加 `unlikely`(`:515`)。

### 3.8 simd 注册:`simd_register_aeads_compat()`

```text
simd_register_aeads_compat(algs, count, simd_algs)             crypto/simd.c:209
  ├─ for i: WARN_ON(cra_name / cra_driver_name 不以 "__" 开头) → -EINVAL   :219-223
  ├─ crypto_register_aeads(algs, count)                        :225  先原样注册内部算法
  └─ for i:
       algname  = cra_name + 2           /* "__gcm(aes)"         → "gcm(aes)"          */   :230
       drvname  = cra_driver_name + 2    /* "__aes_gcm_p10"      → "aes_gcm_p10"       */   :231
       basename = cra_driver_name        /* 保留 "__",给 cryptd_alloc_aead 用           */   :232
       simd = simd_aead_create_compat(algs + i, algname, drvname, basename)                  :233
       simd_algs[i] = simd                                                                   :237
  失败:simd_unregister_aeads(algs, count, simd_algs)                                         :242
```

`simd_aead_create_compat()`(`:150`)构造的包装算法 `struct aead_alg`:

| 字段 | 取值 | 行号 |
| --- | --- | --- |
| `cra_name` / `cra_driver_name` | 去掉 `__` 的公开名 | `:162`–`:167` |
| `cra_flags` | `CRYPTO_ALG_ASYNC \| (内部算法 & CRYPTO_ALG_INHERITED_FLAGS)` | `:170`–`:171` |
| `cra_priority` / `cra_blocksize` / `cra_alignmask` | 与内部算法相同 | `:172`–`:174` |
| `cra_module` | **内部算法的模块**(不是 simd 模块) | `:175` |
| `cra_ctxsize` | `sizeof(struct simd_aead_ctx)` | `:176` |
| `ivsize` / `maxauthsize` / `chunksize` | 与内部算法相同 | `:178`–`:180` |
| `init` / `exit` / `setkey` / `setauthsize` / `encrypt` / `decrypt` | `simd_aead_*` | `:182`–`:188` |

- 包装算法**永远带 `CRYPTO_ALG_ASYNC`**(`:170`),所以 `crypto_alloc_sync_aead()`(`crypto/aead.c:210`)、`crypto_alloc_aead(name, 0, CRYPTO_ALG_ASYNC)` 这类"要求同步"的查找找不到它——文件头注释:"it won't be found by users who explicitly allocate a synchronous algorithm"。
- 包装算法与内部算法**优先级相同**、名字不同(内部的名字带 `__` 且 `INTERNAL`),两者不会在按名查找里竞争。
- `__` 前缀只是约定,`WARN_ON` 检查的也是前缀而非 `CRYPTO_ALG_INTERNAL` 位(`:220`–`:221`);真正的隔离靠驱动自己在 `cra_flags` 里写 `CRYPTO_ALG_INTERNAL`(`arch/powerpc/crypto/aes-gcm-p10-glue.c:387`、`:403`)。
- `simd_algs[]` 数组必须由调用者**零初始化**(当前唯一调用者用静态数组 `p10_simd_aeads`,`arch/powerpc/crypto/aes-gcm-p10-glue.c:406`),因为出错回滚和注销都会遍历全部 `count` 项、按非 NULL 判断是否已创建(`:254`–`:258`)。

### 3.9 simd 执行:决策规则

```c
static int simd_aead_encrypt(struct aead_request *req)            /* crypto/simd.c:67 */
{
	subreq = aead_request_ctx(req);
	*subreq = *req;                                             /* :75 整体拷贝 */

	if (!crypto_simd_usable() ||
	    (in_atomic() && cryptd_aead_queued(ctx->cryptd_tfm)))  /* :77-78 */
		child = &ctx->cryptd_tfm->base;                     /* 走 cryptd */
	else
		child = cryptd_aead_child(ctx->cryptd_tfm);         /* 直调内部算法 */

	aead_request_set_tfm(subreq, child);                        /* :83 */
	return crypto_aead_encrypt(subreq);                         /* :85 */
}
```

- `*subreq = *req` 把 `assoclen/cryptlen/iv/src/dst` 和 `base.flags`(含 `MAY_BACKLOG`/`MAY_SLEEP`/`ON_STACK`)全部拷到子请求;`aead_request_set_tfm()`(`include/linux/crypto.h:509`)再把 `base.tfm` 换掉并**清掉 `ON_STACK`**。因此 backlog 语义在 simd → cryptd 这一层是保留的。
- **直接路径**:子请求的 `__ctx[]` 区直接给内部算法用,`crypto_aead_encrypt()` 同步返回。
- **cryptd 路径**:`cryptd_aead_encrypt_enqueue()`(§3.3)把 S1 排进本 CPU 队列;用户的回调/数据已在 `*subreq = *req` 时带进 S1,再由 cryptd 转存到 S2(§2.4),最终用户回调的参数与直接路径完全一致。
- `setkey`/`setauthsize`(`:47`、`:59`)同步转给 **cryptd tfm**(`&ctx->cryptd_tfm->base`),再由 `cryptd_aead_setkey()` 转给内部算法;`setkey` 会传播 `CRYPTO_TFM_REQ_MASK` 标志(`:53`–`:54`)。
- `simd_aead_exit()`(`:109`)只做 `cryptd_free_aead()`;`simd_aead_init()`(`:116`)在分配 cryptd tfm 失败时直接把错误码返回给 `crypto_aead_init_tfm()`,tfm 创建失败。

### 3.10 `cryptd_alloc_aead()` 与引用计数

```c
struct cryptd_aead *cryptd_alloc_aead(const char *alg_name, u32 type, u32 mask)   /* crypto/cryptd.c:940 */
{
	snprintf(cryptd_alg_name, ..., "cryptd(%s)", alg_name)                    /* :947 */
	tfm = crypto_alloc_aead(cryptd_alg_name, type, mask);                     /* :950 */
	if (tfm->base.__crt_alg->cra_module != THIS_MODULE)                       /* :953 必须是 cryptd 实例 */
		...
	ctx = crypto_aead_ctx(tfm);
	refcount_set(&ctx->refcnt, 1);                                            /* :959 */
	return __cryptd_aead_cast(tfm);
}
```

simd 以 `CRYPTO_ALG_INTERNAL, CRYPTO_ALG_INTERNAL` 调用它(`crypto/simd.c:127`–`:128`),于是三层算法都是内部算法,普通用户只能看到最外层的 simd 包装:

```text
用户可见:gcm(aes) / aes_gcm_p10           ← simd 包装,ASYNC,模块 = p10 驱动
              │ 持有
              ▼
内部:     cryptd(__aes_gcm_p10)           ← cryptd 实例,ASYNC|INTERNAL,模块 = cryptd
              │ 持有
              ▼
内部:     __gcm(aes) / __aes_gcm_p10      ← 驱动原生算法,INTERNAL,同步
```

refcount 的生命周期:

| 事件 | refcount | 代码 |
| --- | --- | --- |
| `cryptd_alloc_aead()` | 0 → 1(持有者:simd tfm) | `:959` |
| 每个请求入队(仅 `refcnt != 0` 的 tfm) | +1 | `:154` |
| 每个请求最终完成(`err != -EINPROGRESS`) | −1,减到 0 则 `crypto_free_aead(tfm)` | `:771`–`:772` |
| `cryptd_free_aead()` | −1,减到 0 则 `crypto_free_aead(&tfm->base)` | `:985`–`:986` |
| `cryptd_aead_queued()` | 返回 `refcnt - 1` = 排队 + 正在处理的请求数 | `:977` |

典型时序:simd tfm 存活期间 refcnt ≥ 1;用户在请求完成前就 `crypto_free_aead()` 释放 simd tfm → refcnt 从 2 降到 1,cryptd tfm 继续存在直到最后一个请求完成才被 `:772` 释放。模板路径(`crypto_alloc_aead("cryptd(x)")`)的 tfm refcnt 恒为 0,`:151` 直接跳过增减,`:771` 的 `refcnt &&` 也让它不会误释放。

## 4. 关键代码走读

### 4.1 `cryptd_type_and_mask()`:只允许包装同步算法

```c
static void cryptd_type_and_mask(struct crypto_attr_type *algt, u32 *type, u32 *mask)   /* :200 */
{
	/* cryptd is allowed to wrap internal algorithms, but in that case the
	 * resulting cryptd instance will be marked as internal as well. */
	*type = algt->type & CRYPTO_ALG_INTERNAL;                           /* :207 */
	*mask = algt->mask & CRYPTO_ALG_INTERNAL;                           /* :208 */

	/* No point in cryptd wrapping an algorithm that's already async. */
	*mask |= CRYPTO_ALG_ASYNC;                                          /* :211 */

	*mask |= crypto_algt_inherited_mask(algt);                          /* :213 */
}
```

这段决定"子算法查找用什么 type/mask":

- 调用者对 `CRYPTO_ALG_INTERNAL` 的要求原样下传:要求内部 → 子算法必须内部,实例再从子算法继承该位(`:411`、`:681`、`:889`)成为内部实例。
- `*mask |= CRYPTO_ALG_ASYNC` 而 `*type` 里该位为 0 → 子算法的 `ASYNC` 位必须为 0。再经 `crypto_find_alg()`(`crypto/api.c:535`)叠上前端的 `maskclear/maskset/type`:`__crypto_alg_lookup()` 的 `(q->cra_flags ^ type) & mask`(`crypto/api.c:71`)把所有异步实现(包括别的 cryptd 实例、硬件算法)排除在外。
- `crypto_algt_inherited_mask(algt)`(`include/crypto/algapi.h:252`)= 调用者对 `ASYNC | NEED_FALLBACK | ALLOCATES_MEMORY` 这三位的限制;例如 dm-crypt 用 `mask = CRYPTO_ALG_ALLOCATES_MEMORY` 要求"不分配内存"(`drivers/md/dm-crypt.c:2308`),这个要求会传给子算法查找。

### 4.2 `cryptd_init_instance()`:名字、优先级与"遮蔽"效应

```c
snprintf(inst->alg.cra_driver_name, CRYPTO_MAX_ALG_NAME, "cryptd(%s)", alg->cra_driver_name)   /* :219-221 */
memcpy(inst->alg.cra_name, alg->cra_name, CRYPTO_MAX_ALG_NAME);                                 /* :224 */
inst->alg.cra_priority = alg->cra_priority + 50;                                                /* :226 */
inst->alg.cra_blocksize = alg->cra_blocksize;                                                   /* :227 */
inst->alg.cra_alignmask = alg->cra_alignmask;                                                   /* :228 */
```

- driver name 带模板前缀,超长返回 `-ENAMETOOLONG`;**`cra_name` 与子算法完全相同**。
- 优先级比子算法高 50。`__crypto_alg_lookup()`(`crypto/api.c:58`)对按名查找取"精确 driver name 优先,否则 `cra_name` 匹配里优先级最高者"(`:74`–`:82`)。于是对公开算法 `x`:只要有人实例化过 `cryptd(x)`,之后任何允许异步的 `crypto_alloc_*(x)` 都会**优先命中 cryptd 实例**而不是 `x` 本身(从代码推断;本树内没有会触发公开名实例化的调用者,simd 用的全是 `__` 内部名,不受影响)。
- `blocksize`/`alignmask` 抄自子算法,保证子算法对缓冲区对齐的要求传到调用者。

### 4.3 `local_lock_nested_bh()`:为什么是它而不是自旋锁

`cryptd_enqueue_request()`/`cryptd_queue_worker()` 访问的都是**本 CPU** 的 `cpu_queue`,天然不需要跨 CPU 互斥;需要防的是本 CPU 上的软中断重入(入队可能来自软中断,而出队的 kworker 运行在进程上下文但显式关 BH)。`local_bh_disable()` 已经提供了这一点,`local_lock_nested_bh()` 在非 RT 上只增加 lockdep 断言 `lockdep_assert_in_softirq()`(`include/linux/local_lock_internal.h:221`),在 RT 上则因为 `local_bh_disable()` 变成可抢占而补一把真正的 `spin_lock()`(`:279`–`:283`)。注意工作函数里用的是不带 `local_lock` 包装的 `__local_lock_nested_bh(&cpu_queue->bh_lock)`(`:176`),因为 `cpu_queue` 已经是本 CPU 的指针,不必再经过 `__this_cpu_local_lock()`。

### 4.4 `crypto_simd_usable()` 与各架构的 `may_use_simd()`

```c
#ifdef CONFIG_CRYPTO_SELFTESTS_FULL
#define crypto_simd_usable() \
	(may_use_simd() && !this_cpu_read(crypto_simd_disabled_for_test))   /* include/crypto/internal/simd.h:34-35 */
#else
#define crypto_simd_usable() may_use_simd()                             /* :37 */
#endif
```

| 架构 | `may_use_simd()` | 判定规则 |
| --- | --- | --- |
| x86 | `arch/x86/include/asm/simd.h:13` → `irq_fpu_usable()`(`arch/x86/kernel/fpu/core.c:74`) | NMI 直接 `WARN_ON_ONCE` 并返回假(`:76`);`kernel_fpu_allowed` 为假(FPU 未初始化或内核正在用 FPU)返回假(`:90`);非硬中断返回真(`:102`);硬中断里则要求软中断计数为 0(`:110`,即没有打断 `fpregs_lock()` 临界区)。**软中断上下文允许** |
| arm64 | `arch/arm64/include/asm/simd.h:27` | `system_capabilities_finalized()`(否则 `WARN_ON`)、`system_supports_fpsimd()`、`!in_hardirq() && !in_nmi()`(`:33`–`:35`);无 `CONFIG_KERNEL_MODE_NEON` 时恒假(`:40`) |
| arm(32) | `arch/arm/include/asm/simd.h:12` | `CONFIG_KERNEL_MODE_NEON && !in_hardirq() && !irqs_disabled()` |
| riscv | `arch/riscv/include/asm/simd.h:27` | `!in_hardirq() && !in_nmi() && !(riscv_v_flags() & RISCV_KERNEL_MODE_V)`(内核已占着 V 寄存器时不可嵌套);无 `RISCV_ISA_V` 时恒假(`:47`) |
| powerpc 及其他 | `include/asm-generic/simd.h:17`(powerpc 没有 `arch/powerpc/include/asm/simd.h`,`include/asm-generic/Kbuild:56` 把它列为 mandatory-y) | `!in_interrupt()`(`irq_count()`,`include/linux/preempt.h:169`)——**软中断里也算不可用**。所以 P10 GCM 在软中断里调用时会走 cryptd,而 x86 上同样情形可以直调 |

自测覆盖:`CONFIG_CRYPTO_SELFTESTS_FULL`(`crypto/Kconfig:185`)下,testmgr 随机生成 `nosimd` 配置(`crypto/testmgr.c:1139`–`:1142`,仅对不带 `CRYPTO_TFM_REQ_MAY_SLEEP` 的请求),用 `crypto_disable_simd_for_test()`(`:1182`)把本 CPU 的 `crypto_simd_disabled_for_test` 置真,让 simd 包装在没有真实中断上下文的情况下也能被逼进 cryptd 路径。

### 4.5 `in_atomic() && cryptd_aead_queued()`:为保序而排队

```c
	if (!crypto_simd_usable() ||
	    (in_atomic() && cryptd_aead_queued(ctx->cryptd_tfm)))     /* crypto/simd.c:77-78 */
```

第二个条件的来由:假设 SIMD 可用,但本 tfm 已有一个请求 R1 在 cryptd 队列里(排队或正在 kworker 里处理),此时若把新请求 R2 直调子算法,R2 会**同步完成**,而 R1 要等 kworker 稍后才完成——同一 tfm 上的请求完成顺序颠倒了。对依赖顺序的调用者(同一 SA 的 IPsec 包序号、AF_ALG 的流式加密)这是错误的。所以只要 `cryptd_aead_queued()` 非零,就也把 R2 送进 cryptd 队列,保持 FIFO。

`in_atomic()`(`include/linux/preempt.h:212`,`preempt_count() != 0`)把这个保护限制在 atomic/软中断上下文:这类调用者不能睡眠等待队列排空;而可睡眠的进程上下文调用者通常会 `crypto_wait_req()` 等上一个请求完成(`include/linux/crypto.h:381`),队列不会残留上一请求,直接走直调路径开销更低(由代码推断)。

### 4.6 `reqsize` 计算链

```text
__x(内部 AEAD)         reqsize = cra_reqsize(__x)                                crypto/aead.c:117(crypto_aead_init_tfm),:123
cryptd(__x)            reqsize = sizeof(struct aead_request) + reqsize(__x)      crypto/cryptd.c:837
simd 包装              reqsize = sizeof(struct aead_request) + max(reqsize(__x), reqsize(cryptd))   crypto/simd.c:134-136
                                                              = 2 × sizeof(struct aead_request) + reqsize(__x)
```

`max()` 的意义:直调路径只需要 `reqsize(__x)`,cryptd 路径需要 `reqsize(cryptd)`,而 cryptd 路径已经包含了 `reqsize(__x)`,所以 max 通常就是 `reqsize(cryptd)`;写成 max 是为了不依赖 cryptd 内部的 reqsize 公式。

### 4.7 `/proc/crypto` 与 Netlink 报告

cryptd 实例与 simd 包装的 `cra_type` 都是标准前端类型,`/proc/crypto` 的 `type` 行由 `alg->cra_type->show` 输出(`crypto/proc.c:64`):

| 算法 | driver name | type 行 | 来源 |
| --- | --- | --- | --- |
| `cryptd(cbc(aes-aesni))` | `cryptd(cbc-aes-aesni)` | `skcipher` | `crypto_skcipher_show`(`crypto/skcipher.c:573`,`:578`) |
| `cryptd(sha256-ni)` | `cryptd(sha256-ni)` | `ahash` | `crypto_ahash_show`(`crypto/ahash.c:802`,`:805`) |
| `cryptd(__aes_gcm_p10)` | `cryptd(__aes_gcm_p10)` | `aead` | `crypto_aead_show`(`crypto/aead.c:152`,`:157`) |
| `gcm(aes)`(simd 包装) | `aes_gcm_p10` | `aead` | 同上 |

Netlink 的 `CRYPTOCFGA_REPORT_*` 同理走前端自己的 `report`,cryptd/simd 没有自定义报告。

## 5. 配置与开关

| Kconfig / 参数 | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_CRYPTO_CRYPTD` | `crypto/Kconfig:214` | 编译 `crypto/cryptd.o`(`crypto/Makefile:124`);`select CRYPTO_AEAD`、`CRYPTO_SKCIPHER`、`CRYPTO_HASH`、`CRYPTO_MANAGER`(模板实例化依赖 cryptomgr) |
| `CONFIG_CRYPTO_SIMD` | `crypto/Kconfig:261` | 编译 `crypto/simd.o`(`crypto/Makefile:200`);隐藏选项,`select CRYPTO_CRYPTD`(`:264`)。本树只有 `arch/powerpc/crypto/Kconfig:34`(P10 AES-GCM)选它 |
| `CONFIG_CRYPTO_SELFTESTS_FULL` | `crypto/Kconfig:185` | 让 `crypto_simd_usable()` 多看一个 per-CPU 的 `crypto_simd_disabled_for_test`(`lib/crypto/simd.c:10`),testmgr 据此测 cryptd 回退路径 |
| `CONFIG_PREEMPT_RT` | — | `local_lock_nested_bh` 变为真自旋锁(`include/linux/local_lock_internal.h:279`);两个文件没有其他 RT 分支 |
| `CONFIG_KERNEL_MODE_NEON` / `CONFIG_RISCV_ISA_V` | — | 关闭时 arm64/riscv 的 `may_use_simd()` 恒假,simd 包装**永远**走 cryptd |
| `CONFIG_CRYPTO_MANAGER` | — | 关闭时模板无法按需实例化,`"cryptd(...)"` 名字会直接 `-ENOENT`;`cryptd_alloc_aead()` 也就失败 |
| 模块参数 `cryptd_max_cpu_qlen` | `crypto/cryptd.c:30`–`:32` | 每 CPU 队列深度,默认 1000,`uint` 类型、权限 0(只能在加载时指定);初始化时 `pr_info` 打印(`:116`)。超过即 `-EBUSY`(允许 backlog)或 `-ENOSPC`(不允许) |

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph 提供者
        P["powerpc P10 AES-GCM<br/>arch/powerpc/crypto/aes-gcm-p10-glue.c<br/>__gcm(aes)、__rfc4106(gcm(aes))"]
    end
    subgraph 包装层
        S["crypto/simd.c<br/>simd_aead_*"]
        C["crypto/cryptd.c<br/>cryptd 模板 + per-CPU 队列 + worker"]
    end
    subgraph 前端与底座
        AE["crypto/aead.c<br/>crypto_aead_encrypt / crypto_aead_init_tfm"]
        SK["crypto/skcipher.c、crypto/ahash.c、crypto/shash.c<br/>其他两种前端的 prepare/init_tfm"]
        API["crypto/api.c、crypto/algapi.c、crypto/algboss.c<br/>查找 / 实例化 / crypto_queue / spawn"]
        WQ["workqueue、local_lock、preempt"]
        TM["crypto/testmgr.c<br/>nosimd 自测"]
    end
    P -- "simd_register_aeads_compat" --> S
    S -- "cryptd_alloc_aead / cryptd_aead_queued" --> C
    S -- "直调" --> P
    C -- "crypto_spawn_aead 取子 tfm" --> P
    C -- "register_instance / enqueue / dequeue" --> API
    S -- "crypto_register_aead" --> AE
    C -- "skcipher/ahash/aead_register_instance" --> SK
    C --> WQ
    S --> WQ
    API --> AE
    TM -- "crypto_simd_disabled_for_test" --> S
    TM -- "注册时自测" --> C
```

| 交互对象 | 关系 | 代码依据 |
| --- | --- | --- |
| `crypto/algapi.c`、`crypto/api.c`、`crypto/algboss.c` | 模板实例化(`cryptomgr_probe` → `cryptd_create`)、子算法查找(`crypto_grab_*` → `crypto_find_alg` 的 mask 叠加)、`crypto_queue` 的入队/出队、实例注册(`cra_module` 设为 cryptd) | `crypto/algboss.c:61`、`crypto/algapi.c:664`、`:677`、`:969`、`:1003`;详见 [01-crypto-core.md](./01-crypto-core.md) |
| `crypto/skcipher.c`、`crypto/ahash.c`、`crypto/shash.c`、`crypto/aead.c` | 三种前端的 `*_prepare_alg`、`*_init_tfm`(调用实例的 `init`)、`*_exit_tfm`(调用实例的 `exit`)、`reqsize` 设置;`shash_ahash_*` 为 cryptd 哈希工作函数提供 SG → shash 的桥 | `crypto/skcipher.c:527`、`:689`、`crypto/ahash.c:171`、`:873`、`crypto/aead.c:117`、`:230` |
| `include/linux/crypto.h` | `CRYPTO_ALG_*`/`CRYPTO_TFM_REQ_*` 定义、`crypto_request_set_callback/tfm` 的 `ON_STACK` 处理、`crypto_wait_req()` 对 `-EBUSY`/`-EINPROGRESS` 的等待 | `include/linux/crypto.h:44`、`:149`–`:153`、`:497`、`:509`、`:381` |
| `include/asm-generic/simd.h` 及各架构 `asm/simd.h` | `may_use_simd()` 的架构实现 | §4.4 |
| `lib/crypto/simd.c`、`crypto/testmgr.c` | 自测强制禁用 SIMD 的 per-CPU 开关 | `lib/crypto/simd.c:10`、`crypto/testmgr.c:1182` |
| workqueue / local_lock / preempt | `alloc_workqueue` 三个标志、`queue_work_on` 的 CPU 选择、`__local_lock_nested_bh` 的 RT/非 RT 实现、`in_atomic()` | `include/linux/workqueue.h:375`–`:406`、`kernel/workqueue.c:2381`、`include/linux/local_lock_internal.h:219`、`:279`、`include/linux/preempt.h:212` |
| `crypto/pcrypt.c` | 同主题的另一种"异步化":用 padata 把 AEAD 请求并行分发到多个 CPU,再按 `seq_nr` 重排后在 `cb_cpu` 上回调;不经过 cryptd/simd | 见 §7 |
| `crypto/crypto_engine.c` | 硬件驱动的请求队列与泵线程:驱动把请求 `crypto_transfer_*_request_to_engine()`,engine 的 kworker 调用 `do_one_request()`,驱动完成后 `crypto_finalize_*_request()` | 见 §8 |
| `crypto/async_tx/` | 与 crypto API 无关的 dmaengine 客户端:`async_memcpy`/`async_xor`/`async_gen_syndrome`/`async_raid6_*_recov`,无硬件时同步回退 | 见 §9 |

## 7. pcrypt:用 padata 并行化 AEAD

### 7.1 定位:并行,而不是"搬到可睡眠上下文"

`crypto/pcrypt.c`(394 行,"Parallel crypto wrapper")是一个**只支持 AEAD** 的模板。它和 cryptd 一样把子算法包成异步算法(实例置 `CRYPTO_ALG_ASYNC`,`crypto/pcrypt.c:278`),但目的不同:cryptd 解决"调用者不能睡眠 / 不能用 SIMD",pcrypt 解决"**同一个 tfm 上的多个请求可以同时跑在多个 CPU 上**"。做法是把每个请求交给 padata:`padata_do_parallel()` 把请求排到 unbound 的 `parallel_wq`,加密完成后 `padata_do_serial()` 按**提交顺序**把请求送进 `cb_cpu` 上的串行队列,再回调用户。

三件事决定了 pcrypt 的全部行为:

1. **全局两个 padata 实例,每个 pcrypt 实例一对 shell**:`pencrypt`/`pdecrypt` 是模块级的 `struct padata_instance`(`crypto/pcrypt.c:20`–`:21`),每个 pcrypt 实例各分配一对 `padata_shell`(`:260`、`:264`)。加密与解密各有独立的序号空间与重排队列,互不阻塞(推测:这也是拆成两个实例的原因)。
2. **`cb_cpu` 在 tfm 初始化时轮询分配**:`pcrypt_aead_init_tfm()` 用 `atomic_inc_return(&ictx->tfm_count) % cpumask_weight(cpu_online_mask)` 给每个 tfm 选一个串行回调 CPU(`:194`–`:197`),把回调分散到不同 CPU 上。
3. **padata 忙时退化为非并行**:`padata_do_parallel()` 返回 `-EBUSY` 时,pcrypt 恢复用户回调并**直接**调用子算法(`:123`–`:128`),不排队、不等待。

### 7.2 关键数据结构

```c
struct pcrypt_instance_ctx {            /* crypto/pcrypt.c:24 */
	struct crypto_aead_spawn spawn;
	struct padata_shell *psenc;         /* encrypt 方向的 padata shell */
	struct padata_shell *psdec;         /* decrypt 方向 */
	atomic_t tfm_count;                 /* 给 cb_cpu 轮询用 */
};

struct pcrypt_aead_ctx {                /* crypto/pcrypt.c:31 */
	struct crypto_aead *child;
	unsigned int cb_cpu;                /* 串行回调所在 CPU */
};

struct pcrypt_request {                 /* include/crypto/pcrypt.h:16 */
	struct padata_priv padata;          /* padata 作业:seq_nr、info、parallel/serial */
	void *data;
	void *__ctx[] CRYPTO_MINALIGN_ATTR; /* 子 aead_request 从这里开始 */
};
```

`struct padata_priv`(`include/linux/padata.h:36`)是 padata 的作业描述:`seq_nr` 决定重排顺序,`info` 在 parallel 与 serial 两个阶段之间传递错误码,`parallel`/`serial` 是两个回调。pcrypt 把它嵌在请求上下文的最前面,`reqsize` 在 `pcrypt_aead_init_tfm()` 里算:

```c
	crypto_aead_set_reqsize(tfm, sizeof(struct pcrypt_request) +
				     sizeof(struct aead_request) +
				     crypto_aead_reqsize(cipher));   /* crypto/pcrypt.c:204-206 */
```

于是用户请求的 `__ctx[]` 布局是:

```text
aead_request_ctx(req)
  └─► struct pcrypt_request          ← preq = aead_request_ctx(req)
        ├─ padata  : seq_nr / info / parallel / serial
        ├─ data    : 未使用
        └─ __ctx[] ─► struct aead_request  creq   ← pcrypt_request_ctx(preq)
                        └─ __ctx[] ─► 子算法的请求上下文(reqsize(child))
```

`creq` 就是子请求:tfm 指向 `ctx->child`(`crypto/pcrypt.c:113`),`src/dst/cryptlen/iv/assoclen` 从用户请求抄过来(`:116`–`:118`)。

### 7.3 实例化:`pcrypt_create()` 一次一分派

```text
pcrypt_create(tmpl, tb)                                     crypto/pcrypt.c:303
  ├─ algt = crypto_get_attr_type(tb)                            :307
  ├─ switch (algt->type & algt->mask & CRYPTO_ALG_TYPE_MASK)
  │     case CRYPTO_ALG_TYPE_AEAD: → pcrypt_create_aead()        :312-313
  └─ return -EINVAL                                             :316(其他前端不支持)
```

`pcrypt_create_aead()`(`:244`)的骨架:

| 步骤 | 代码 | 说明 |
| --- | --- | --- |
| 分配实例 + 上下文 | `:253` | `sizeof(*inst) + sizeof(*ctx)` |
| 两个 padata shell | `:260`、`:264` | `padata_alloc_shell(pencrypt/pdecrypt)` |
| 抓子算法 | `:268`–`:269` | `crypto_grab_aead(..., 0, mask)`,其中 `mask = crypto_algt_inherited_mask(algt)`(`:250`) |
| 抄名字/优先级 | `:274` → `pcrypt_init_instance()`(`:228`) | driver name = `pcrypt(<子 driver name>)`(`:231`),`cra_name` = 子算法名(`:235`),优先级 **+100**(`:237`) |
| 抄参数 | `:278`–`:283` | `ASYNC`、`ivsize`、`maxauthsize`、`cra_ctxsize` |
| 挂回调 | `:285`–`:291` | `init/exit/setkey/setauthsize/encrypt/decrypt` |
| 注册 | `:295` | `aead_register_instance()`;失败走 `err_free_inst` → `pcrypt_free()`(`:298`) |

与 cryptd 的三个关键差别:

- **子算法可以异步**:pcrypt 没有像 `cryptd_type_and_mask()` 那样把 `CRYPTO_ALG_ASYNC` 加进 mask(`crypto/pcrypt.c:268` 的 type 是 0)。子算法若自己返回 `-EINPROGRESS`,`pcrypt_aead_enc()` 直接返回,等它回调 `pcrypt_aead_done()`。
- **子算法不能是内部算法**:查找用的 `type | mask` 都不含 `CRYPTO_ALG_INTERNAL`,`crypto_find_alg()` 会把 `INTERNAL` 补进 mask(`crypto/api.c:351`–`:352`),于是只有公开算法能被 pcrypt 包装。pcrypt 也**不从子算法继承** `INTERNAL`(对比 cryptd 的 `crypto/cryptd.c:411`)。
- **优先级 +100(cryptd 是 +50)**:同名公开算法一旦被 pcrypt 实例化,允许异步的按名查找会优先命中 pcrypt 实例。

`pcrypt_free()`(`:218`)依次 `crypto_drop_aead()`、释放两个 shell、`kfree(inst)`。

### 7.4 请求路径:并行 → 重排 → 串行回调

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as pcrypt_aead_encrypt<br/>crypto/pcrypt.c:95
    participant PD as padata_do_parallel<br/>kernel/padata.c:180
    participant W as padata_parallel_worker<br/>kernel/padata.c:150
    participant C as 子算法 child
    participant S as padata_do_serial<br/>kernel/padata.c:359
    participant SW as padata_serial_worker<br/>kernel/padata.c:318
    U->>P: crypto_aead_encrypt(req)
    P->>P: 子请求 creq 指向 child,callback=pcrypt_aead_done,data=req
    P->>PD: padata_do_parallel(psenc, padata, &cb_cpu)
    alt err == 0
        PD-->>P: 0
        P-->>U: -EINPROGRESS
        PD->>W: queue_work(parallel_wq)
        W->>C: local_bh_disable() 后 crypto_aead_encrypt(creq)
        C-->>W: 0(同步完成)
        W->>S: padata_do_serial(padata)
        S->>SW: 按 seq_nr 插入 reorder 队列,queue_work_on(cb_cpu)
        SW->>U: pcrypt_aead_serial() 完成用户请求
    else err == -EBUSY
        P->>C: 恢复用户 callback 后直接 crypto_aead_encrypt(creq)
        C-->>U: 用户回调
    else err < 0
        P-->>U: err
    end
```

`pcrypt_aead_encrypt()`(`crypto/pcrypt.c:95`)本身只做四件事:

```c
	memset(padata, 0, sizeof(struct padata_priv));               /* :108 */
	padata->parallel = pcrypt_aead_enc;                          /* :110 */
	padata->serial = pcrypt_aead_serial;                         /* :111 */

	aead_request_set_tfm(creq, ctx->child);                      /* :113 */
	aead_request_set_callback(creq, flags & ~CRYPTO_TFM_REQ_MAY_SLEEP,
				  pcrypt_aead_done, req);             /* :114-115 */
	aead_request_set_crypt(creq, req->src, req->dst,
			       req->cryptlen, req->iv);          /* :116-117 */
	aead_request_set_ad(creq, req->assoclen);                   /* :118 */

	err = padata_do_parallel(ictx->psenc, padata, &ctx->cb_cpu); /* :120 */
	if (!err)
		return -EINPROGRESS;                               /* :122 */
```

- **清掉 `MAY_SLEEP`**(`:114`):parallel 阶段在 `padata_parallel_worker()` 里以 `local_bh_disable()` 运行(`kernel/padata.c:156`–`:157`),BH 关闭时不能睡眠。
- **子请求的 `base.data` 存的是父请求**(`:115`):这是后面串行阶段能找回用户回调的关键。
- **返回值恒为 `-EINPROGRESS`**(`:122`):即使子算法在 parallel worker 里同步完成、用户回调已经跑过,提交函数仍然返回 `-EINPROGRESS`。调用者必须按"异步算法可能在返回前就完成"来写(与 `crypto_request_complete()` 的约定一致,`include/crypto/algapi.h:267`)。

三个回调各司其职:

| 回调 | 位置 | 职责 |
| --- | --- | --- |
| `pcrypt_aead_enc()` | `:80` | 在 parallel worker 里调 `crypto_aead_encrypt(req)`;子算法返回 `-EINPROGRESS`/`-EBUSY` 就什么都不做(`:87`),否则把 `ret` 存进 `padata->info`(`:91`)并 `padata_do_serial()`(`:92`) |
| `pcrypt_aead_done()` | `:66` | 子算法的完成回调(`data` = 父请求)。忽略 `-EINPROGRESS`(`:72`–`:73`),否则记下 `err` 并 `padata_do_serial()`(`:75`–`:77`) |
| `pcrypt_aead_serial()` | `:58` | 串行阶段:`req = pcrypt_request_ctx(preq)` 取到的是**子请求**,`aead_request_complete(req->base.data, padata->info)` 借子请求里保存的 `base.data` 完成用户请求(`:63`) |

`aead_request_complete()`(`include/crypto/internal/aead.h:83`)就是 `crypto_request_complete(&req->base, err)`,即 `req->base.complete(req->base.data, err)`;由于传进去的 `req->base.data` 是**用户请求**,被调用的正是用户自己的 `complete/data`。

`padata_do_serial()`(`kernel/padata.c:359`)把作业按 `seq_nr` 升序插进 `padata_cpu_hash(pd, seq_nr)` 对应的 per-CPU reorder 链表(`:362`–`:375`);如果它正好是下一个该处理的序号,`padata_reorder()`(`:280`)把它挂到 `cb_cpu` 的 serial 队列并 `queue_work_on(cb_cpu, pinst->serial_wq, ...)`(`:306`)。`padata_serial_worker()`(`:318`)在 BH 关闭下依次调用 `padata->serial()`(`:325`–`:346`)。

### 7.5 模块初始化、padata 实例与 sysfs

```text
pcrypt_init()                                              crypto/pcrypt.c:352
  ├─ pcrypt_kset = kset_create_and_add("pcrypt", NULL, kernel_kobj)   :356
  ├─ pcrypt_init_padata(&pencrypt, "pencrypt")                    :360
  │    ├─ padata_alloc("pencrypt")                               :335 → kernel/padata.c:949
  │    └─ pcrypt_sysfs_add()                                      :338 → /sys/kernel/pcrypt/pencrypt
  ├─ pcrypt_init_padata(&pdecrypt, "pdecrypt")                    :364
  └─ crypto_register_template(&pcrypt_tmpl)                      :368
```

- `padata_alloc()`(`kernel/padata.c:949`)为每个实例创建两个 workqueue:`parallel_wq` 是 `WQ_UNBOUND`(`:957`),`serial_wq` 是 `WQ_MEM_RECLAIM | WQ_CPU_INTENSIVE | WQ_PERCPU` 且 `max_active = 1`(`:964`–`:966`)。
- `pcrypt_sysfs_add()`(`crypto/pcrypt.c:319`)把 padata 实例的 kobject 挂进 `pcrypt_kset`(`:323`–`:324`),于是每个方向都有 `/sys/kernel/pcrypt/pencrypt/` 与 `/sys/kernel/pcrypt/pdecrypt/`,里面是 padata 提供的 `parallel_cpumask`、`serial_cpumask`(`Documentation/core-api/padata.rst:57`–`:62`)。
- 卸载顺序(`pcrypt_exit()`,`:378`):注销模板 → `padata_free(pencrypt/pdecrypt)` → `kset_unregister()`。`padata_free()`(`kernel/padata.c:1022`)只是 `kobject_put()`,真正的释放在 kobject 引用归零时。

### 7.6 与 cryptd 的对照

| 维度 | cryptd | pcrypt |
| --- | --- | --- |
| 支持的前端 | skcipher / ahash(子算法是 shash)/ aead | 仅 AEAD |
| 子算法要求 | 必须同步(`mask \|= CRYPTO_ALG_ASYNC`,`crypto/cryptd.c:211`) | 同步、异步都可以;但不能是 `INTERNAL` |
| 执行上下文 | 每 CPU 一个 kworker,一次只处理一个请求 | padata 的 unbound `parallel_wq` + per-CPU `serial_wq` |
| 顺序保证 | 每 CPU FIFO | 全局按 `seq_nr` 重排,回调固定在 `cb_cpu` |
| 队列满/忙 | `-EINPROGRESS`/`-EBUSY`/`-ENOSPC`(backlog 语义) | `-EBUSY` 时**退化**为非并行直调;其余错误原样返回 |
| 优先级 | 子算法 +50 | 子算法 +100 |
| 引用计数 | `cryptd_alloc_aead()` 路径有 refcount | 无 |

### 7.7 与直觉不符的几点

| 常见说法/直觉 | v7.3.9 实际情况 |
| --- | --- |
| "pcrypt 和 cryptd 一样是把同步算法异步化" | pcrypt 不要求子算法同步;它的核心是**跨 CPU 并行 + 全局保序** |
| "pcrypt 的回调在提交请求的 CPU 上" | 回调在 `ctx->cb_cpu` 上,该 CPU 在 tfm 初始化时按 `tfm_count` 轮询选出(`crypto/pcrypt.c:194`–`:197`);`padata_do_parallel()` 在它不在 serial cpumask 里时还会再选一次(`kernel/padata.c:196`–`:203`) |
| "提交函数返回 `-EINPROGRESS` 表示还没完成" | pcrypt 在 padata 路径上**总是**返回 `-EINPROGRESS`(`:122`),子算法可能已经在 parallel worker 里同步跑完并调用过用户回调 |
| "pcrypt 实例会继承子算法的 `INTERNAL`" | 不会。实例只置 `ASYNC`(`:278`),而且子算法查找要求非 `INTERNAL`(`crypto/api.c:351`) |
| "padata 忙时请求会被丢弃或报错" | `-EBUSY` 时退化为非并行直调(`:123`–`:128`),请求仍会完成 |

## 8. crypto_engine:硬件引擎的请求泵

### 8.1 定位:不是算法,是驱动侧的队列管理器

`crypto/crypto_engine.c`(656 行,"Crypto hardware engine framework")自己不定义任何算法(它只提供 `crypto_engine_register_*()` 把驱动提供的 `*_engine_alg` 转交给前端注册),也不是某个前端的包装器;它是给**硬件加密驱动**用的请求队列 + 泵线程。驱动的 `.encrypt`/`.decrypt` 不直接碰硬件,而是把请求交给 `crypto_transfer_*_request_to_engine()`;engine 的 kworker 从队列里取出请求,调用驱动注册的 `do_one_request()`,驱动完成后再调 `crypto_finalize_*_request()`。

engine 对请求类型一无所知——它只看 `struct crypto_async_request` 和 `req->tfm->__crt_alg`,靠 `container_of(async_req->tfm->__crt_alg, struct crypto_engine_alg, base)`(`crypto/crypto_engine.c:121`–`:122`)找回驱动的 `do_one_request`。这也是为什么五种 `*_engine_alg` 都把 `struct crypto_alg base` 放在第一个成员。

### 8.2 关键数据结构

```c
struct crypto_engine {                    /* include/crypto/internal/engine.h:38 */
	char			name[ENGINE_NAME_LEN];
	bool			busy;      /* 泵正在处理请求 */
	bool			running;   /* engine 已 start、未 stop */
	bool			retry_support; /* 硬件能否重试失败的请求 */
	bool			rt;        /* 泵线程是否实时优先级 */
	struct list_head	list;
	spinlock_t		queue_lock;
	struct crypto_queue	queue __guarded_by(&queue_lock);
	struct device		*dev;
	struct kthread_worker	*kworker;
	struct kthread_work	pump_requests;
	void			*priv_data;
	struct crypto_async_request	*cur_req; /* !retry_support 时正在处理的请求 */
};

struct crypto_engine_op {                 /* include/crypto/engine.h:24 */
	int (*do_one_request)(struct crypto_engine *engine, void *areq);
};

struct crypto_engine_alg {                /* crypto/crypto_engine.c:26 */
	struct crypto_alg base;               /* 五种 *_engine_alg 的公共前缀 */
	struct crypto_engine_op op;
};
```

| 类型 | 定义 | 内含的前端算法 |
| --- | --- | --- |
| `struct aead_engine_alg` | `include/crypto/engine.h:29` | `struct aead_alg` |
| `struct ahash_engine_alg` | `include/crypto/engine.h:34` | `struct ahash_alg` |
| `struct akcipher_engine_alg` | `include/crypto/engine.h:39` | `struct akcipher_alg` |
| `struct kpp_engine_alg` | `include/crypto/engine.h:44` | `struct kpp_alg` |
| `struct skcipher_engine_alg` | `include/crypto/engine.h:49` | `struct skcipher_alg` |

注意:`Documentation/crypto/crypto_engine.rst` 仍然描述"把 `struct crypto_engine` 放在 tfm ctx 开头 + `prepare_cipher_request`/`cipher_one_request`"的旧模型,当前源码里这些名字已不存在(全树检索无匹配);现在驱动持有 `struct crypto_engine *`(例如 `drivers/crypto/stm32/stm32-cryp.c:201`),回调只有 `do_one_request` 一个。

### 8.3 生命周期

```text
crypto_engine_alloc_init_and_set(dev, retry_support, rt, qlen)   crypto/crypto_engine.c:433
  ├─ devm_kzalloc(dev, sizeof(*engine), GFP_KERNEL)               :442
  ├─ name = "<dev_name>-engine"                                   :453-454
  ├─ guard(spinlock_init)(&engine->queue_lock)                    :456
  ├─ crypto_init_queue(&engine->queue, qlen)                      :457
  ├─ kworker = kthread_run_worker(0, "%s", engine->name)          :459
  ├─ kthread_init_work(&engine->pump_requests, crypto_pump_work)  :464
  └─ rt ? sched_set_fifo(engine->kworker->task)                   :466-469

crypto_engine_alloc_init(dev, rt)                                 :484
  └─ crypto_engine_alloc_init_and_set(dev, false, rt, CRYPTO_ENGINE_MAX_QLEN)  :486-487
```

- `CRYPTO_ENGINE_MAX_QLEN` 是 10(`:24`),即默认每 engine 最多排 10 个请求;驱动可以自己传 `qlen`(例如 CAAM 用同一个宏,`drivers/crypto/caam/jr.c:634`–`:635`)。
- `kthread_run_worker(0, ...)` 的第一个参数是 flags 而不是 worker 数;`kthread_create_worker*()` 只创建**一个**内核线程(`__kthread_create_worker_on_node()`,`kernel/kthread.c:1048`–`:1069`),所以同一个 engine 的泵不会并发。
- `rt = true` 时把泵线程设成 FIFO 实时优先级(`kernel/sched/syscalls.c:814(sched_set_fifo)`),适合"加密请求必须尽快被响应"的嵌入式场景。

```text
crypto_engine_start(engine)          :363  → running = true(:374),排队泵(:377)
crypto_engine_stop(engine)           :389  → 最多等 500 × 20ms 让队列排空(:401-405),
                                            仍有请求则 -EBUSY(:407-408),否则 running = false(:410)
crypto_engine_exit(engine)           :495  → stop 成功后 kthread_destroy_worker(:503)
```

`crypto_engine_stop()` 会 `msleep()`,必须在可睡眠上下文调用;`crypto_engine_exit()` 在 stop 失败时直接返回、不销毁 kworker(`:499`–`:502`)。

### 8.4 入队:`crypto_transfer_request()`

```c
static int crypto_transfer_request(struct crypto_engine *engine,
				   struct crypto_async_request *req,
				   bool need_pump)                 /* :188 */
{
	spin_lock_irqsave(&engine->queue_lock, flags);

	if (!engine->running) {                                  /* :197 */
		spin_unlock_irqrestore(&engine->queue_lock, flags);
		return -ESHUTDOWN;                               /* :199 */
	}

	ret = crypto_enqueue_request(&engine->queue, req);       /* :202 */

	if (!engine->busy && need_pump)                          /* :204 */
		kthread_queue_work(engine->kworker, &engine->pump_requests);  /* :205 */

	spin_unlock_irqrestore(&engine->queue_lock, flags);
	return ret;
}
```

- **`-ESHUTDOWN`**:engine 未 start 或已 stop。这与 cryptd 不同——cryptd 没有停用状态。
- **`crypto_enqueue_request()`** 的三种返回值(`crypto/algapi.c:969`):`-EINPROGRESS`(已入队)、`-EBUSY`(队满但带 `MAY_BACKLOG`,成为 backlog 起点)、`-ENOSPC`(队满且不允许 backlog,未入队)。
- **只在泵空闲时排队**(`!engine->busy`):泵忙的时候要么正在 `retry` 循环里继续取,要么会在 `crypto_finalize_request()` 里再排一次,重复排队由 `kthread_queue_work()` 的 pending 位去重(`kernel/kthread.c:1199`)。

五个按前端类型拆分的薄封装(`:229`–`:288`)只是把 `&req->base` 交给 `crypto_transfer_request()`。

### 8.5 出队:`crypto_pump_requests()` 的状态机

```mermaid
flowchart TD
    A["crypto_pump_requests(engine, in_kthread)<br/>crypto/crypto_engine.c:70"] --> B{"!retry_support &&<br/>cur_req ?<br/>:82"}
    B -- 是 --> OUT["out: 解锁返回<br/>:168"]
    B -- 否 --> C{"队列空 或 !running ?<br/>:86"}
    C -- 是 --> D{"busy ?<br/>:87"}
    D -- 否 --> OUT
    D -- 是 --> E{"in_kthread ?<br/>:91"}
    E -- 否 --> F["排队泵后返回<br/>:92-94"]
    E -- 是 --> G["busy = false<br/>:97"]
    G --> OUT
    C -- 否 --> H["start_request:<br/>取 backlog、出队一个<br/>:103-104"]
    H --> I{"取到请求 ?<br/>:105"}
    I -- 否 --> OUT
    I -- 是 --> J["记录 cur_req(仅 !retry_support)<br/>busy = true<br/>:113-117"]
    J --> K["解锁,调用 do_one_request<br/>:119-124"]
    K --> L{"ret < 0 ?<br/>:127"}
    L -- 否 --> R["retry:backlog 回调 -EINPROGRESS<br/>:157-159"]
    L -- 是 --> M{"!retry_support 或<br/>ret != -ENOSPC ?<br/>:133-134"}
    M -- 是 --> N["dev_err + 以 ret 完成请求<br/>:135-138, :154-155"]
    N --> R
    M -- 否 --> O["重新插到队首 + 排队泵<br/>:140-149"]
    O --> OUT
    R --> P{"retry_support ?<br/>:162"}
    P -- 是 --> H
    P -- 否 --> Q["返回<br/>:166"]
```

逐条解释:

- **`cur_req` + `!retry_support`**:硬件不能重试时,同一时刻只能有一个请求在飞。泵在 `:82`–`:83` 拒绝启动新请求,直到 `crypto_finalize_request()` 把 `cur_req` 清掉(`:47`–`:53`)。
- **空队列/停机分支**(`:86`–`:99`):泵被排队不一定意味着有请求。`busy` 为真说明上一个请求还在飞,此时如果不在 kthread 里(例如从 `crypto_transfer_request()` 排进来的),就把收尾工作推回 kthread(`:91`–`:94`);只有在 kthread 里才把 `busy` 清零(`:97`),避免与并发的 finalize 打架。
- **`retry_support` 的两条路径**:
  - `do_one_request()` 返回 `-ENOSPC`(硬件队列满)时,`retry_support` 为真则把请求**插回队首**(`crypto_enqueue_request_head()`,`:146`;`crypto/algapi.c:992`),保证顺序,然后重新排队泵(`:148`)。
  - `retry_support` 为假时,`-ENOSPC` 和其他负值一样走 `req_err_1`:打印 `dev_err` 并**以该错误完成请求**(`:154`–`:155`)。
- **backlog 通知**:出队前先 `crypto_get_backlog()`(`:103`),如果拿到的就是 backlog 起点,在处理完当前请求后以 `-EINPROGRESS` 通知它(`:157`–`:159`),语义与 cryptd 相同。
- **`retry_support` 的循环**:返回值 ≥ 0 时直接 `goto start_request`(`:162`–`:165`),在同一次泵里继续取下一个请求,把硬件队列填满;`!retry_support` 时只处理一个就返回(`:166`),下一个请求由 finalize 重新排队泵。

### 8.6 完成:`crypto_finalize_request()`

```c
static void crypto_finalize_request(struct crypto_engine *engine,
				    struct crypto_async_request *req, int err)  /* :37 */
{
	if (!engine->retry_support) {                        /* :47 */
		spin_lock_irqsave(&engine->queue_lock, flags);
		if (engine->cur_req == req)
			engine->cur_req = NULL;                  /* :49-51 */
		spin_unlock_irqrestore(&engine->queue_lock, flags);
	}

	lockdep_assert_in_softirq();                         /* :55 */
	crypto_request_complete(req, err);                   /* :56 */

	kthread_queue_work(engine->kworker, &engine->pump_requests);  /* :58 */
}
```

- **必须在软中断上下文调用**(`lockdep_assert_in_softirq()`,`:55`):驱动通常在硬中断里把下半部放到 tasklet/softirq 再 finalize。这与 cryptd 在 BH 关闭下调用用户回调的环境一致。
- **顺序很重要**:先清 `cur_req`、再回调用户、最后才排队泵(`:58`)。于是用户回调里可以安全地提交新请求,而不会被同一个泵重入。
- 五个 `crypto_finalize_*_request()`(`:295`–`:355`)只是把具体请求转成 `&req->base`。

### 8.7 驱动侧约定与实例

`crypto_engine_register_*()` 系列在注册前只检查一件事:`alg->op.do_one_request` 非空(例如 `crypto_engine_register_skcipher()`,`:614`–`:617`),然后调用前端的 `crypto_register_*()`。`do_one_request()` 的返回值约定(由 `crypto_pump_requests()` 的处理反推):

| 返回值 | engine 的处理 | 驱动应该做什么 |
| --- | --- | --- |
| `0`(或正数) | 视为"已交给硬件",继续取下一个(若 `retry_support`) | 稍后在软中断里 `crypto_finalize_*_request()` |
| `-ENOSPC` | `retry_support` 时插回队首重试;否则以 `-ENOSPC` 完成请求 | 什么都不做,等 engine 重试 |
| 其他负值 | 打印 `dev_err`,以该错误完成请求 | 已经清理过请求(例如 caam 在返回错误前 unmap/free,`drivers/crypto/caam/caamalg.c:1872`–`:1874`) |

一个完整例子(STM32 CRYP):

| 步骤 | 代码 |
| --- | --- |
| 创建/启动/退出 engine | `drivers/crypto/stm32/stm32-cryp.c:2645`(`crypto_engine_alloc_init(dev, 1)`)、`:2652`(`crypto_engine_start`)、`:2680`(`crypto_engine_exit`) |
| 注册 engine 算法 | `:2658`(`crypto_engine_register_skciphers`)、`:2665`(`crypto_engine_register_aeads`) |
| 请求入口 | `:1123`(`crypto_transfer_skcipher_request_to_engine`)、`:1137`(AEAD 版) |
| 泵调用的函数 | `:1748`(`stm32_cryp_cipher_one_req`)、`:1776`(AEAD 版) |
| 完成请求 | `:852`–`:854`(`crypto_finalize_aead_request`/`crypto_finalize_skcipher_request`) |

CAAM 是 `retry_support = true` 的例子(`drivers/crypto/caam/jr.c:634`),它的 `skcipher_do_one_req()` 在硬件队列满且支持重试时把 `-ENOSPC` 原样返回给 engine(`drivers/crypto/caam/caamalg.c:1869`–`:1870`)。

### 8.8 与 cryptd/pcrypt 的对照

| 维度 | cryptd | pcrypt | crypto_engine |
| --- | --- | --- | --- |
| 面向 | 软件算法 | 软件算法 | 硬件驱动 |
| 是否模板 | 是(`cryptd(...)`) | 是(`pcrypt(...)`) | 否,不注册算法名 |
| 队列 | per-CPU `crypto_queue` + BH 本地锁 | padata 内部队列 | 每个 engine 一个 `crypto_queue` + `spin_lock` |
| 泵 | per-CPU workqueue,`max_active=1` | padata 的 unbound/serial workqueue | 每个 engine 一个 kthread worker |
| 顺序 | 每 CPU FIFO | 全局 `seq_nr` 重排 | FIFO;`-ENOSPC` 重试插回队首 |
| 停用 | 无 | 无 | `running` 标志 + `-ESHUTDOWN` |
| 完成上下文 | BH 关闭 | BH 关闭 | 软中断(`lockdep_assert_in_softirq`) |

## 9. async_tx:DMA 引擎的异步内存操作

### 9.1 定位:不是 crypto,是 dmaengine 客户端

`crypto/async_tx/` 下的代码虽然放在 `crypto/` 目录,却与 `crypto_alg`、tfm、请求队列完全无关。它是 **dmaengine 的客户端**,在 `struct page` 之间做 memcpy/xor/PQ/RAID-6 恢复,并把一串有依赖关系的操作组成链。设计目标(`Documentation/crypto/async-tx-api.rst:31`–`:58`):

1. **隐式同步回退**:平台没有 offload 引擎时,同一个调用在软件里同步完成,调用者无需区分。
2. **跨通道依赖链**:自动处理 `xor → copy → xor` 这种链,以及链上相邻操作落在不同 DMA 通道时的"通道切换"。
3. **dmaengine 扩展**:支持多客户端、多种操作类型。

除自测模块外,本树中的消费者只有 md/raid456、raid5-ppl 与 dm-integrity(§9.7)。

### 9.2 关键数据结构与标志

```c
enum async_tx_flags {                    /* include/linux/async_tx.h:53 */
	ASYNC_TX_XOR_ZERO_DST = (1 << 0),   /* 同步路径下先把 dst 清零 */
	ASYNC_TX_XOR_DROP_DST = (1 << 1),   /* dst 同时也是 source,且在 src_list[0] */
	ASYNC_TX_ACK         = (1 << 2),    /* 提交后立即 ack,不再挂依赖 */
	ASYNC_TX_FENCE       = (1 << 3),    /* 下一个操作依赖本次结果 */
	ASYNC_TX_PQ_XOR_DST  = (1 << 4),    /* 不覆盖而是 XOR 进 P/Q(RMW) */
};

struct async_submit_ctl {                /* include/linux/async_tx.h:69 */
	enum async_tx_flags flags;
	struct dma_async_tx_descriptor *depend_tx;  /* 依赖的前一个操作 */
	dma_async_tx_callback cb_fn;
	void *cb_param;
	void *scribble;                      /* 调用者提供的地址转换缓冲 */
};
```

`init_async_submit()`(`:146`)是唯一的初始化入口;`async_tx_sync_epilog()`(`:132`)在同步路径末尾调用 `cb_fn(cb_param)`——**同步路径的回调就在调用者上下文里执行**,这是 `async-tx-api.rst` 3.5 节说的两种完成方式之一。

### 9.3 通道选择、提交与依赖

```text
async_<op>(..., submit)
  ├─ chan = async_tx_find_channel(submit, <DMA_...>, ...)     include/linux/async_tx.h:100
  │     └─ __async_tx_find_channel()                crypto/async_tx/async_tx.c:43
  │           ├─ 依赖所在通道有该能力 → 复用它(:49-51)
  │           └─ 否则 async_dma_find_channel(type)(:52)
  ├─ 有 chan 且对齐/映射成功 → prep + async_tx_submit()   crypto/async_tx/async_tx.c:143
  └─ 否则 → async_tx_quiesce(&submit->depend_tx) + 软件实现 + async_tx_sync_epilog()
```

`async_tx_submit()`(`crypto/async_tx/async_tx.c:143`)根据"新操作与依赖是否在同一通道、依赖是否已有 parent"分三种处置(`enum submit_disposition`,`:136`–`:140`):

| 处置 | 条件 | 动作 |
| --- | --- | --- |
| `ASYNC_TX_SUBMITTED` | 依赖已有 parent 且同通道(`:172`–`:174`) | `txd_chain()` 直接挂到依赖后面 |
| `ASYNC_TX_DIRECT_SUBMIT` | 依赖无 parent 且同通道(`:181`–`:182`) | 清掉 parent,`tx_submit()` 直接提交(`:194`–`:197`) |
| `ASYNC_TX_CHANNEL_SWITCH` | 不同通道 | `async_tx_channel_switch()`(`:64`) |

`async_tx_channel_switch()` 先尝试把新操作追加到依赖所在通道的链上(`:73`–`:78`);不行就申请一个 `DMA_INTERRUPT` 描述符(`:89`–`:90`),用它把依赖的完成事件"接"到新操作上(`:94`–`:116`);连中断描述符都拿不到时,退化成 `dma_wait_for_async_tx()` 等待依赖完成再提交(`:117`–`:121`)。

`ASYNC_TX_ACK` 的语义(`:204`–`:205`):提交后立即 `async_tx_ack()`,表示调用者不会再以它为依赖;同时如果本次有依赖,也会把依赖 ack 掉(`:207`–`:208`),让 DMA 驱动可以回收描述符。

`async_tx_quiesce()`(`:263`)是"把 tx 等到完成并归还"的标准方法:`dma_wait_for_async_tx()` 非 `DMA_COMPLETE` 直接 `panic()`(`:270`–`:272`),然后 `async_tx_ack()` 并把指针置 NULL。

### 9.4 各操作的实现要点

| 操作 | 入口 | DMA 能力 | 同步回退 | 要点 |
| --- | --- | --- | --- | --- |
| `async_memcpy()` | `crypto/async_tx/async_memcpy.c:32` | `DMA_MEMCPY` | `kmap_atomic()` + `memcpy()`(`:78`–`:84`) | 需 `is_dma_copy_aligned()`(`:45`);映射 2 个 page(`:43`、`:54`–`:58`) |
| `async_xor_offs()` | `crypto/async_tx/async_xor.c:169` | `DMA_XOR` | `do_sync_xor_offs()` → `xor_gen()`(`:124`) | `src_cnt > max_xor` 时由 `do_async_xor()`(`:23`)拆成多段并串成链(`:37`–`:94`) |
| `async_xor()` | `crypto/async_tx/async_xor.c:259` | 同上 | 同上 | `async_xor_offs(..., NULL, ...)` 的薄封装 |
| `async_xor_val_offs()` | `crypto/async_tx/async_xor.c:301` | `DMA_XOR_VAL` | 把结果 xor 进 `dest`,再 `page_is_zero()`(`:267`、`:362`–`:367`) | `CONFIG_ASYNC_TX_DISABLE_XOR_VAL_DMA` 时强制同步(`xor_val_chan()`,`:272`–`:280`) |
| `async_gen_syndrome()` | `crypto/async_tx/async_pq.c:178` | `DMA_PQ` | `do_sync_gen_syndrome()` → `raid6_gen_syndrome()`/`raid6_xor_syndrome()`(`:134`–`:140`) | NULL source 折叠、系数 `raid6_gfexp[i]`(`:211`–`:219`);P/Q 双向映射(`:225`–`:243`);超 `dma_maxpq()` 时用 `DMA_PREP_CONTINUE` 分段(`do_async_gen_syndrome()`,`:36`–`:101`) |
| `async_syndrome_val()` | `crypto/async_tx/async_pq.c:299` | `DMA_PQ_VAL` | 重算 P/Q 到 `spare` 再 `memcmp()`(`:401`–`:423`) | 同步路径要求调用者提供 `spare` 与 `scribble`(`:391`) |
| `async_raid6_2data_recov()` | `crypto/async_tx/async_raid6_recov.c:394` | `DMA_PQ` | `raid6_recov_2data()`(`:422`) | 无 DMA 或无 `scribble` 时走同步(`:412`);否则按非零 source 数选 `__2data_recov_4/5/n`(`:433`–`:458`) |
| `async_raid6_datap_recov()` | `crypto/async_tx/async_raid6_recov.c:472` | `DMA_PQ` | `raid6_recov_datap()`(`:505`) | 同理;只有一个好盘时退化为 memcpy + 单系数乘(`:547`–`:553`) |

### 9.5 同步回退的共同模式

除了 `async_tx.c` 里的公共代码,四个实现文件(async_memcpy / async_xor / async_pq / async_raid6_recov)都遵循同一个五步模式(以 `async_memcpy()` 为例):

```c
	chan = async_tx_find_channel(submit, DMA_MEMCPY, ...);          /* :36 */
	unmap = dmaengine_get_unmap_data(device->dev, 2, GFP_NOWAIT);   /* :43 */
	if (unmap && is_dma_copy_aligned(device, ...)) {
		... dma_map_page() ...
		tx = device->device_prep_dma_memcpy(chan, ..., dma_prep_flags);  /* :61 */
	}
	if (tx) {
		dma_set_unmap(tx, unmap);                               /* :69 */
		async_tx_submit(chan, tx, submit);                      /* :70 */
	} else {
		async_tx_quiesce(&submit->depend_tx);                   /* :76 */
		... 软件实现 ...
		async_tx_sync_epilog(submit);                           /* :86 */
	}
	dmaengine_unmap_put(unmap);                                   /* :89 */
```

要点:

- **找通道 → 拿 unmap 数据 → 对齐检查 → 映射 → prep**;任何一步失败(`chan == NULL`、`unmap == NULL`、不对齐、prep 返回 NULL)都落到同步分支,而不是报错。
- 同步分支必须先 `async_tx_quiesce(&submit->depend_tx)` 等依赖完成,否则读到的可能是还没写完的数据。
- `scribble` 是调用者提供的 `addr_conv_t` 数组,用来在"page 指针数组"和"虚拟地址数组"之间转换;没提供时有些实现会直接改写调用者的 `src_list[]`(例如 `do_sync_xor_offs()`,`crypto/async_tx/async_xor.c:109`–`:112`),所以 RAID-6 恢复路径在 `scribble == NULL` 时干脆走纯软件(`crypto/async_tx/async_raid6_recov.c:412`、`:495`)。

### 9.6 配置如何影响 async_tx

| 配置 | 影响 |
| --- | --- |
| `CONFIG_ASYNC_TX_DMA = n` | `async_dma_find_channel()` 是返回 NULL 的 inline(`include/linux/dmaengine.h:1527`–`:1531`),`async_tx_find_channel()` 也是返回 NULL 的 inline(`include/linux/async_tx.h:117`–`:124`),所有操作都走同步路径 |
| `CONFIG_DMA_ENGINE = n` | `async_tx.c` 的 `__async_tx_find_channel()` 整段不编译(`crypto/async_tx/async_tx.c:18`),`async_dmaengine_get/put()` 退化为空函数(`include/linux/dmaengine.h:1520`–`:1525`) |
| `CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH = y` | `txd_lock/txd_chain/txd_parent` 变成真实实现(`include/linux/dmaengine.h:704`–`:732`),`async_dma_find_channel()` 按操作类型找通道(`:1515`–`:1517`);未开启时 `txd_chain()` 是 `BUG()`(`:684`–`:687`) |
| `CONFIG_DMA_ENGINE_RAID = y` | 允许 DMA 驱动声明 XOR/PQ 能力;`dma_maxpq()` 据此计算最大源数(`include/linux/dmaengine.h:1459`) |
| `CONFIG_ASYNC_TX_DISABLE_XOR_VAL_DMA` / `..._PQ_VAL_DMA` | 即使有硬件也强制校验走同步(`crypto/async_tx/async_xor.c:272`–`:280`、`crypto/async_tx/async_pq.c:272`–`:279`),BCM SBA RAID 驱动会选中它们(`drivers/dma/Kconfig:135`–`:136`) |

注:`include/linux/async_tx.h:77` 判断的 `CONFIG_ASYNC_TX_CHANNEL_SWITCH` 在当前树里没有任何 Kconfig 定义(推测为历史遗留),实际起作用的是 `CONFIG_DMA_ENGINE` 与 `CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH`。

### 9.7 自测与消费者

- `crypto/async_tx/raid6test.c`(250 行)是 `CONFIG_ASYNC_RAID6_TEST` 的自测模块(`lib/Kconfig.debug:2434`):`NDISKS = 64`(`:17`),`raid6_test()`(`:192`)枚举所有双盘失效组合,用 `async_raid6_2data_recov()`/`async_raid6_datap_recov()` 恢复后再用 `async_syndrome_val()` 校验(`:108`–`:116`),以 `late_initcall` 运行(`:246`)。
- 树内消费者:`drivers/md/raid5.c`(RAID-4/5/6 的条带计算与重建,如 `:1705`、`:1833`、`:1839`、`:2250`、`:2277`)、`drivers/md/raid5-ppl.c`(Partial Parity Log,`:196`–`:199`、`:715`)、`drivers/md/dm-integrity.c`(`:942`)。这三个模块都 `select ASYNC_XOR`,RAID456 还 `select ASYNC_MEMCPY/PQ/RAID6_RECOV`(`drivers/md/Kconfig:170`–`:173`、`:660`)。

### 9.8 与 cryptd/pcrypt/crypto_engine 的对照

| 维度 | async_tx | crypto 框架的三种异步机制 |
| --- | --- | --- |
| 操作对象 | `struct page` + DMA 描述符 | `struct crypto_async_request` |
| 是否属于 crypto API | 否(dmaengine 客户端) | 是 |
| 队列 | 无队列;每次调用直接 prep + submit | `crypto_queue` / padata 队列 / engine 队列 |
| 顺序 | 由 `depend_tx` 链表达 | FIFO 或 `seq_nr` 重排 |
| 同步回退 | 内建(同一入口) | 无(cryptd 的子算法必须同步) |
| 完成上下文 | tasklet(异步)或调用者上下文(同步) | BH 关闭 / 软中断 |

## 10. 四种异步机制总览

```mermaid
flowchart LR
    subgraph 软件算法包装
        CD["cryptd<br/>同步 → 异步<br/>per-CPU kworker"]
        PC["pcrypt<br/>AEAD 跨 CPU 并行<br/>padata"]
        SM["simd<br/>SIMD 可用性分流"]
    end
    subgraph 硬件驱动
        EN["crypto_engine<br/>每引擎队列 + kthread 泵"]
        DRV["硬件驱动<br/>do_one_request"]
    end
    subgraph 内存操作
        AT["async_tx<br/>memcpy/xor/pq/raid6<br/>dmaengine 客户端"]
        DM["dmaengine 驱动"]
    end
    SM --> CD
    CD --> SW["同步软件算法"]
    PC --> SW
    EN --> DRV
    AT --> DM
    AT -- "无硬件" --> CPUX["软件 xor/raid6"]
```

| | cryptd | pcrypt | crypto_engine | async_tx |
| --- | --- | --- | --- | --- |
| 解决什么问题 | 调用者不能睡眠/不能用 SIMD | 单 tfm 多请求并行 | 硬件一次只能处理有限请求 | 用 DMA 引擎做批量内存操作 |
| 层次 | crypto 模板 | crypto 模板 | 驱动辅助库(无算法名) | dmaengine 客户端 |
| 请求类型 | skcipher/ahash/aead | 仅 AEAD | 五种前端的 `crypto_async_request` | `struct page` + `async_submit_ctl` |
| 并发单位 | 每 CPU 1 个 kworker | unbound `parallel_wq` | 每 engine 1 个 kthread worker | DMA 通道 |
| 保序 | 每 CPU FIFO | 全局 `seq_nr` | FIFO + `-ENOSPC` 插回队首 | `depend_tx` 链 |
| 失败/回退 | backlog 语义 | `-EBUSY` 退化直调 | `-ESHUTDOWN` / 完成请求 | 同步软件路径 |
| 配置 | `CRYPTO_CRYPTD` | `CRYPTO_PCRYPT` + `PADATA` | `CRYPTO_ENGINE` | `ASYNC_CORE`/`ASYNC_*` + `DMA_ENGINE` |

## 11. 配置与开关(补充:pcrypt / crypto_engine / async_tx)

| Kconfig / 参数 | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_CRYPTO_PCRYPT` | `crypto/Kconfig:204` | 编译 `crypto/pcrypt.o`(`crypto/Makefile:123`);`depends on SMP`,`select PADATA`、`CRYPTO_MANAGER`、`CRYPTO_AEAD` |
| `CONFIG_PADATA` | `init/Kconfig:2337` | padata 核心;`depends on SMP`,只被 `CRYPTO_PCRYPT` 等选中 |
| `CONFIG_CRYPTO_ENGINE` | `crypto/Kconfig:266` | 编译 `crypto/crypto_engine.o`(`crypto/Makefile:11`);隐藏选项,`select` 五种前端,由硬件驱动 Kconfig 选中(如 `drivers/crypto/stm32/Kconfig:12`) |
| `CONFIG_ASYNC_CORE` | `crypto/async_tx/Kconfig:2` | `async_tx.o`(公共提交/依赖代码,`crypto/async_tx/Makefile:2`) |
| `CONFIG_ASYNC_MEMCPY` | `crypto/async_tx/Kconfig:5` | `async_memcpy.o`;`select ASYNC_CORE` |
| `CONFIG_ASYNC_XOR` | `crypto/async_tx/Kconfig:9` | `async_xor.o`;`select ASYNC_CORE`、`XOR_BLOCKS` |
| `CONFIG_ASYNC_PQ` | `crypto/async_tx/Kconfig:14` | `async_pq.o`;`select ASYNC_CORE` |
| `CONFIG_ASYNC_RAID6_RECOV` | `crypto/async_tx/Kconfig:18` | `async_raid6_recov.o`;`select ASYNC_PQ`、`ASYNC_XOR` |
| `CONFIG_ASYNC_TX_DISABLE_XOR_VAL_DMA` / `_PQ_VAL_DMA` | `crypto/async_tx/Kconfig:24`、`:27` | 强制 xor/pq 校验走同步路径 |
| `CONFIG_ASYNC_TX_DMA` | `drivers/dma/Kconfig:771` | 让 async_tx 真正使用 offload 引擎;关闭时 `async_dma_find_channel()` 恒为 NULL |
| `CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH` | `drivers/dma/Kconfig:38` | 启用真实的 `txd_chain()`/`txd_lock()` 实现与按类型找通道 |
| `CONFIG_DMA_ENGINE_RAID` | `drivers/dma/Kconfig:790` | DMA 驱动声明 XOR/PQ 能力 |
| `CONFIG_ASYNC_RAID6_TEST` | `lib/Kconfig.debug:2434` | `raid6test.o`,启动时跑一遍 RAID-6 恢复自测 |

补充说明:

- pcrypt 没有模块参数;可调的只有 `/sys/kernel/pcrypt/{pencrypt,pdecrypt}/{parallel_cpumask,serial_cpumask}`(padata 提供,§7.5)。
- crypto_engine 的"参数"是 `crypto_engine_alloc_init_and_set()` 的 `qlen` 与 `retry_support`,由各驱动在 probe 时决定;默认 `CRYPTO_ENGINE_MAX_QLEN = 10`、`retry_support = false`(`crypto/crypto_engine.c:24`、`:484`–`:487`)。

## 12. 参考资料

- `crypto/cryptd.c` 文件头注释与 `cryptd_queue_worker()` 的注释(`:172`–`:174`);`crypto/simd.c` 文件头注释(说明包装器的目的与"同步用户找不到它"的约定)。
- `include/crypto/cryptd.h`:AEAD 导出 API 原型;`include/crypto/internal/simd.h`:`crypto_simd_usable()` 的注释。
- `Documentation/core-api/workqueue.rst`:`WQ_MEM_RECLAIM`、`WQ_CPU_INTENSIVE`、`WQ_PERCPU` 与 `alloc_workqueue(max_active)` 的语义。
- `arch/powerpc/crypto/aes-gcm-p10-glue.c`:内部 SIMD 算法 + `simd_register_aeads_compat()` 的标准用法(`vsx_begin()`/`vsx_end()` 不做上下文检查,依赖包装器)。
- `arch/x86/kernel/fpu/core.c(irq_fpu_usable)`、`arch/arm64/include/asm/simd.h`、`arch/riscv/include/asm/simd.h`、`include/asm-generic/simd.h`:`may_use_simd()` 的各架构规则。
- `crypto/testmgr.c`:`nosimd`/`nosimd_setkey` 配置的生成与 `crypto_disable_simd_for_test()`。
- 本树中没有 `Documentation/crypto/*.rst` 页面描述 cryptd 或 simd(已检索),以源码注释为准。
- 相关文档:[00-crypto-overview.md](./00-crypto-overview.md)(总览与索引)、[01-crypto-core.md](./01-crypto-core.md)(模板实例化、`crypto_queue`、`CRYPTO_TFM_REQ_ON_STACK`)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)(skcipher/lskcipher 前端与 0x0e 掩码)、[04-crypto-hash.md](./04-crypto-hash.md)(ahash/shash、`MAX_SYNC_HASH_REQSIZE`)、[05-crypto-aead.md](./05-crypto-aead.md)(AEAD 前端)、[09-crypto-acomp.md](./09-crypto-acomp.md)(同构的"同步→异步"适配思路与 0x0e 掩码技巧)。
- pcrypt 部分:`crypto/pcrypt.c` 文件头注释("Parallel crypto wrapper");`include/crypto/pcrypt.h` 的 `struct pcrypt_request` 与三个 inline 转换函数;`kernel/padata.c` 中 `padata_do_parallel()`/`padata_do_serial()` 的注释(明确要求"每个 parallel 过的对象都必须被 serial 看到");`Documentation/core-api/padata.rst`(实例、shell、cpumask 与 `/sys/kernel/pcrypt/` 的说明)。
- crypto_engine 部分:`crypto/crypto_engine.c` 各导出函数的 kerneldoc 注释;`include/crypto/engine.h`、`include/crypto/internal/engine.h`;`Documentation/crypto/crypto_engine.rst`(注意:它描述的 `prepare_cipher_request`/`cipher_one_request` 旧模型与当前 `do_one_request` 接口不一致,以源码为准)。
- async_tx 部分:`Documentation/crypto/async-tx-api.rst`(API 约定、描述符 ack 的三条规则、同步/异步完成方式、DMA 驱动一致性要求);`Documentation/driver-api/dmaengine/client.rst`;`include/linux/async_tx.h` 中 `enum async_tx_flags` 的注释。
- 驱动实例:`drivers/crypto/stm32/stm32-cryp.c`(`retry_support = false` 的完整用法)、`drivers/crypto/caam/jr.c` 与 `drivers/crypto/caam/caamalg.c`(`retry_support = true` 时 `-ENOSPC` 的返回约定)。
