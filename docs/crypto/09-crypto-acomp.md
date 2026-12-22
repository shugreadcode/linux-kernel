# 09 压缩:acompress 与 scompress 前端

> **对应源码**:`crypto/acompress.c`、`crypto/scompress.c`、`crypto/compress.h`、`include/crypto/acompress.h`、`include/crypto/internal/acompress.h`、`include/crypto/internal/scompress.h`、`include/crypto/scatterwalk.h`、`include/linux/crypto.h`、`crypto/deflate.c`、`crypto/zstd.c`、`crypto/lzo.c`、`crypto/lzo-rle.c`、`crypto/lz4.c`、`crypto/lz4hc.c`、`crypto/842.c`、`crypto/Kconfig`、`crypto/Makefile`
> **内核版本**:v7.3.9

## 1. 概述

Crypto 子系统的压缩(compression)部分只有两个前端文件:`crypto/acompress.c`(588 行,异步压缩)和 `crypto/scompress.c`(402 行,同步压缩)。它们定义了两个算法类型——`CRYPTO_ALG_TYPE_ACOMPRESS`(0x0a,`include/linux/crypto.h:32`)与 `CRYPTO_ALG_TYPE_SCOMPRESS`(0x0b,`include/linux/crypto.h:33`)——以及把后者适配成前者的 glue。本树中通过这两个前端注册的算法有:软件的 `deflate`(`crypto/deflate.c:234`,原生 acomp)、`zstd`(`crypto/zstd.c:287`,原生 acomp)、`lzo`/`lzo-rle`/`lz4`/`lz4hc`/`842`(各自 `crypto/*.c` 里的 `struct scomp_alg`),以及硬件的 `qat_deflate`/`qat_zstd`(Intel QAT)、`deflate-iaa`(Intel IAA)、`hisi-deflate-acomp`/`hisi-lz4-acomp`(HiSilicon ZIP)、`842-nx`(IBM NX-P8)。

压缩前端和 [04-crypto-hash.md](./04-crypto-hash.md) 里的 `ahash`/`shash` 是同一套设计思路的两个实例:

| 角色 | 哈希 | 压缩 | 差别 |
| ---- | ---- | ---- | ---- |
| 异步类型 | `CRYPTO_ALG_TYPE_AHASH`,请求对象 `struct ahash_request` | `CRYPTO_ALG_TYPE_ACOMPRESS`,请求对象 `struct acomp_req` | 压缩没有多段 update/finup,一次请求就是一次完整变换,结果长度用 `req->dlen` 回传 |
| 同步类型 | `CRYPTO_ALG_TYPE_SHASH`,`struct shash_desc` | `CRYPTO_ALG_TYPE_SCOMPRESS`,**没有请求对象** | scomp 直接用 `(tfm, src, slen, dst, &dlen, ctx)` 六参数回调 |
| 同步 → 异步适配 | `crypto_init_ahash_using_shash()` | `crypto_init_scomp_ops_async()`(`crypto/scompress.c:299`) | 都在 `crypto_type->init_tfm()` 里按 `cra_type` 分派 |
| 同步 fallback tfm | `crypto_ahash_fb()` | `crypto_acomp_fb()`(`include/crypto/internal/acompress.h:222`) | 都用 `struct crypto_tfm` 的 `fb` 字段(`include/linux/crypto.h:417`) |

三件事决定了这两个文件的全部复杂度:

1. **查找掩码的技巧**:`crypto_acomp_type.maskset` 是 `CRYPTO_ALG_TYPE_ACOMPRESS_MASK`(= 0x0e,`include/linux/crypto.h:39`),它**不比较 type 的第 0 位**。`0x0a & 0x0e == 0x0b & 0x0e`,于是 `crypto_alloc_acomp("lzo")` 既能命中原生 acomp 算法,也能命中只注册成 scomp 的算法;`crypto_acomp_init_tfm()`(`crypto/acompress.c:79`)再用 `cra_type` 判断"命中的是谁",决定是初始化原生 acomp 还是调用 `crypto_init_scomp_ops_async()` 现场包装。这就是压缩 API 只有一套 `crypto_alloc_acomp()`、却能同时服务软件与硬件实现的原因。
2. **请求对象的双模输入输出**:`struct acomp_req` 的 `src`/`dst` 是 `struct scatterlist *` 与虚拟地址(`svirt`/`dvirt`)的 union(`include/crypto/acompress.h:85`),由 `CRYPTO_ACOMP_REQ_SRC_VIRT`/`DST_VIRT` 等 flag 区分。调用者可以给 SG 表、可以直接给虚拟地址、也可以给 folio;而算法侧可能只支持 SG(硬件 DMA 引擎)。`crypto_acomp_compress()`(`crypto/acompress.c:278`)负责在这两者之间做转换(§3.3),因此它**不再是一个薄包装**。
3. **per-CPU 资源的惰性分配**:压缩算法多数需要一块不可重入的 workspace(zlib 的 `z_stream_s`、LZO 的 `LZO1X_MEM_COMPRESS`、zstd 的 `wksp`),内核为此提供 per-CPU 的 `struct crypto_acomp_stream` 机制(`include/crypto/internal/acompress.h:59`);scomp 包装层额外需要一张 per-CPU 的 **scratch page**(源 SG 无法直接映射时的中转缓冲)。两者的 per-CPU 实例都是"先用 CPU0 的,同时调度 workitem 给本 CPU 补一份"的惰性模式(§3.5、§3.6)。

### 1.1 文件分工

| 文件 | 行数 | 角色 | 关键符号 |
| --- | ---- | ---- | -------- |
| `crypto/acompress.c` | 588 | ACOMP 前端本体:`crypto_type`、注册/注销、`crypto_acomp_compress()`/`decompress()` 的分派逻辑、请求链、per-CPU streams、`acomp_walk_*`、`acomp_request_clone()` | `crypto_acomp_type`(`:132`)、`crypto_acomp_init_tfm`(`:79`)、`crypto_acomp_compress`(`:278`)、`acomp_walk_virt`(`:524`) |
| `crypto/scompress.c` | 402 | SCOMP 前端本体 + "scomp → acomp"适配层 + per-CPU scratch 页 | `crypto_scomp_type`(`:331`)、`crypto_init_scomp_ops_async`(`:299`)、`scomp_acomp_comp_decomp`(`:166`) |
| `crypto/compress.h` | 21 | 两个前端共享的私有原型 | `crypto_init_scomp_ops_async()`(`:17`)、`comp_prepare_alg()`(`:19`) |
| `include/crypto/acompress.h` | 558 | 消费者侧 API:`struct acomp_req`、`struct crypto_acomp`、请求分配/设置函数、`ACOMP_REQUEST_ON_STACK`/`ACOMP_REQUEST_CLONE` | `acomp_request_set_params`(`:348`)、`acomp_request_set_src_folio`(`:436`)、`acomp_request_alloc`(`:266`) |
| `include/crypto/internal/acompress.h` | 246 | 提供者侧 API:`struct acomp_alg`、`struct acomp_walk`、streams、`ACOMP_FBREQ_ON_STACK` | `struct acomp_alg`(`:47`)、`acomp_walk_virt`(`:209`)、`acomp_fbreq_on_stack_init`(`:227`) |
| `include/crypto/internal/scompress.h` | 109 | 提供者侧 API:`struct scomp_alg`、`crypto_scomp_compress()`/`decompress()` inline | `struct scomp_alg`(`:27`)、`crypto_scomp_compress`(`:68`) |
| `include/crypto/scatterwalk.h` | — | SG 游走底座:`scatterwalk_start/next/advance/done_src/done_dst`、`memcpy_from_sglist` | `scatterwalk_next`(`:141`)、`scatterwalk_done_dst`(`:214`) |

### 1.2 一个请求的四条可能路径

同一个 `crypto_acomp_compress(req)` 调用,根据"算法是否支持虚拟地址"和"调用者给的是 SG 还是虚拟地址"走完全不同的路径:

| 情形 | 判定条件(`crypto/acompress.c:278`) | 走哪里 |
| ---- | ---- | ---- |
| (a) 纯 SG 请求 | `acomp_request_issg(req)` 为真 | 直接调 `tfm->compress(req)`,算法看到的就是调用者的 SG |
| (b) 算法声明 `CRYPTO_ALG_REQ_VIRT` | `crypto_acomp_req_virt(tfm)` 为真(软件实现、所有 scomp 包装) | 直接调 `tfm->compress(req)`,算法自己用 `acomp_walk_virt()` 处理虚拟地址 |
| (c) SG-only 算法 + 虚拟地址 | 以上都不成立(典型:QAT/IAA/HiSilicon 等硬件) | `acomp_do_req_chain()`:把虚拟地址包成单项 SG(`sg_init_one`),异步完成时再还原 |
| (d) 虚拟地址不可用于 DMA | `CRYPTO_ACOMP_REQ_SRC_NONDMA`/`DST_NONDMA` 置位 | `acomp_do_nondma()`:改投同步 fallback tfm(`ACOMP_FBREQ_ON_STACK`) |

```mermaid
flowchart TD
    A["crypto_acomp_compress(req)<br/>crypto/acompress.c:278"] --> B{"req 在栈上 且<br/>算法是 async ?"}
    B -- 是 --> E1["返回 -EAGAIN<br/>(调用者需 clone 后重投)"]
    B -- 否 --> C{"算法支持 virt ?<br/>crypto_acomp_req_virt(tfm)"}
    C -- 是 --> D1["tfm->compress(req)<br/>算法自己处理 virt"]
    C -- 否 --> C2{"请求是纯 SG ?<br/>acomp_request_issg(req)"}
    C2 -- 是 --> D1
    C2 -- 否 --> F["acomp_do_req_chain() :265<br/>acomp_save_req 换回调"]
    F --> G{"req 是 nondma ?<br/>acomp_request_isnondma"}
    G -- 是 --> H["acomp_do_nondma :217<br/>ACOMP_FBREQ_ON_STACK(fbreq)<br/>投给同步 fallback tfm"]
    G -- 否 --> I["acomp_virt_to_sg :191<br/>sg_init_one(&chain.ssg/dsg)"]
    I --> J["tfm->compress(req)"]
    H --> K{"返回 -EBUSY/-EINPROGRESS ?"}
    J --> K
    K -- 是 --> L["保留链式回调,<br/>完成时 acomp_reqchain_done :248"]
    K -- 否 --> M["acomp_reqchain_finish :241<br/>还原 src/dst 与 complete/data"]
```

### 1.3 与直觉不符的几点

以下每条都能在当前源码树中直接核实,也是读旧资料时最容易踩的坑:

| 常见说法/直觉 | v7.3.9 实际情况 |
| --- | --- |
| "`crypto_alloc_acomp("lzo")` 拿到的是 acomp 算法" | `lzo` 只以 `struct scomp_alg` 注册(`crypto/lzo.c:72`),`crypto_find_alg()` 靠 0x0e 掩码把它挑出来,再由 `crypto_acomp_init_tfm()` 现场包成 acomp:`/proc/crypto` 里 `lzo` 的 type 显示为 `scomp`(`crypto/scompress.c:59`),而 `deflate`/`zstd` 显示为 `acomp`(`crypto/acompress.c:61`) |
| "`crypto_acomp_compress()` 就是调 `tfm->compress()`" | 它还有 `-EAGAIN` 拒绝、virt 直通、请求链三条分支(`crypto/acompress.c:278`);同步完成时也会走 `acomp_reqchain_finish()` 还原请求 |
| "压缩 API 有 setkey" | 没有。`struct crypto_acomp` 只有 `compress`/`decompress`/`reqsize` 三个字段(`include/crypto/acompress.h:113`),压缩是无密钥算法 |
| "`req->slen`/`req->dlen` 只是输入参数" | `dlen` 是**双向**的:输入时是输出缓冲容量,返回时是实际产出字节数;`crypto_acomp_compress()` 的包装路径还会改写 `req->src`/`req->dst`(指向 `req->chain.ssg/dsg`)并在完成时还原 |
| "栈上请求对象可以随便用" | `ACOMP_REQUEST_ON_STACK` 不带算法上下文(`MAX_SYNC_COMP_REQSIZE == 0`,`include/crypto/acompress.h:42`),只能喂给 `cra_reqsize == 0` 的同步算法;喂给 async 算法直接 `-EAGAIN`(`crypto/acompress.c:283`) |
| "scomp 只是 acomp 的同步版本,两者结构一样" | scomp 没有请求对象、没有异步回调,回调签名是 `(tfm, src, slen, dst, &dlen, ctx)`,其中 `ctx` 是 per-CPU workspace(由调用者加锁取用) |

### 1.4 消费者与提供者一览

| 角色 | 代码位置 | 用法要点 |
| --- | --- | --- |
| zswap | `mm/zswap.c:808`(`crypto_alloc_acomp_node`)、`:876`(`crypto_wait_req(crypto_acomp_compress(...))`) | per-CPU tfm + request,`sg_set_page` 给源页、`sg_init_one` 给一页输出缓冲;同步等完成 |
| UBIFS | `fs/ubifs/compress.c:94`(`ACOMP_REQUEST_ON_STACK`)、`:109`(`ACOMP_REQUEST_CLONE`) | 先用栈上请求试一次,`-EAGAIN` 时 clone 到堆上再投;folio 输入用 `acomp_request_set_src_folio()` |
| EROFS | `fs/erofs/decompressor_crypto.c:45` | 多页解压:`sg_alloc_table_from_pages_segment()` 建多段 SG,解压后 `req->dlen` 为实际长度 |
| xfrm IPComp | `net/xfrm/xfrm_ipcomp.c:347`(分配)、`:214`/`:289`(解/压缩) | 每个 SA 一个 tfm,`CRYPTO_TFM_REQ_MAY_SLEEP` |
| 休眠镜象 | `kernel/power/swap.c:750`/`:1254`(`CRYPTO_ALG_ASYNC`)、`:681`(`acomp_request_set_src_nondma`) | 唯一使用 `*_nondma` 接口的调用者:源/目的都在 vmalloc 或页缓冲里,不能 DMA |
| 自测 | `crypto/testmgr.c:3468`(`crypto_alloc_acomp`)、`:3321`(压缩)、`:3337`(解压) | `test_acomp()` 压缩再解压比对 |
| 硬件驱动内部 | `drivers/crypto/intel/qat/qat_common/qat_comp_algs.c:497`、`drivers/crypto/hisilicon/zip/zip_crypto.c:120`、`drivers/crypto/intel/iaa/iaa_crypto_main.c:1022` | 自己再分配一个同步 acomp 作为 fallback,用 `ACOMP_FBREQ_ON_STACK` 处理不可 DMA 的请求 |

## 2. 关键数据结构

### 2.1 `struct acomp_alg`(`include/crypto/internal/acompress.h:47`)

```c
struct acomp_alg {
	int (*compress)(struct acomp_req *req);
	int (*decompress)(struct acomp_req *req);
	int (*init)(struct crypto_acomp *tfm);
	void (*exit)(struct crypto_acomp *tfm);

	union {
		struct COMP_ALG_COMMON;      /* 匿名结构,内含 struct crypto_alg base; */
		struct comp_alg_common calg; /* 同一块内存的具名视图,供共用代码使用 */
	};
};
```

`COMP_ALG_COMMON` 定义在 `include/crypto/acompress.h:120`,只有一行 `struct crypto_alg base;`。union 的两种写法等价:算法实现里写 `.base.cra_name = ...`(初始化匿名结构),共用代码里写 `&alg->calg.base`(`crypto/acompress.c:311`)。`struct scomp_alg`(`include/crypto/internal/scompress.h:27`)在同样的 union 之外多一个 `struct crypto_acomp_streams streams`,并且把 `compress`/`decompress` 换成六参数的同步回调。

本树中几个实例的字段对照:

| 字段 | `deflate`(`crypto/deflate.c:234`) | `zstd`(`crypto/zstd.c:287`) | `qat_zstd`(QAT) | `lzo`(`crypto/lzo.c:72`,scomp) |
| --- | --- | --- | --- | --- |
| `compress`/`decompress` | `deflate_compress`(`:116`)/`deflate_decompress`(`:200`) | `zstd_compress`(`:97`)/`zstd_decompress`(`:208`) | `qat_comp_alg_compress` 等硬件路径 | `lzo_scompress`/`lzo_sdecompress` |
| `init` | `deflate_init`(`:223`):分配 streams | `zstd_init`(`:67`):分配 streams | 建 ctx、建 fallback tfm | 无(由 `crypto_scomp_init_tfm` 代劳) |
| `exit` | 无 | 无 | 释放 ctx | 无 |
| `streams` | 静态 `deflate_streams`(`:57`),不入 `acomp_alg` | 静态 `zstd_streams`(`:62`) | — | `.streams = { .alloc_ctx, .free_ctx }`(`crypto/lzo.c:73`) |
| `cra_flags` | `CRYPTO_ALG_REQ_VIRT` | `CRYPTO_ALG_REQ_VIRT` | `CRYPTO_ALG_ASYNC \| CRYPTO_ALG_ALLOCATES_MEMORY [\| NEED_FALLBACK]` | 注册时由 `scomp_prepare_alg()` 加 `CRYPTO_ALG_REQ_VIRT`(`crypto/scompress.c:354`) |
| `cra_reqsize` | 0 | 0 | `sizeof(struct qat_compression_req)` | 0 |
| `cra_priority` | 0(默认) | 0(默认) | 4001 | 0 |

**两条容易忽略的规则**:

- `crypto_register_acomp()`(`crypto/acompress.c:309`)会先 `comp_prepare_alg()`(`:302`)把 `cra_flags` 的类型位清掉,再强制 `cra_flags |= CRYPTO_ALG_TYPE_ACOMPRESS`、`cra_type = &crypto_acomp_type`——提供者不必(也不该)自己填类型。
- 原生 acomp 算法的 streams **必须自己在 `module_exit` 里释放**(`crypto/deflate.c:249` 的 `deflate_mod_fini()` 调 `crypto_acomp_free_streams()`),因为 `crypto_acomp_type` 没有 `.destroy` 回调;scomp 算法则由 `crypto_scomp_destroy()`(`crypto/scompress.c:324`)在算法对象销毁时代劳。

### 2.2 `struct crypto_acomp` 与 tfm 内存布局

`include/crypto/acompress.h:113`:

```c
struct crypto_acomp {
	int (*compress)(struct acomp_req *req);
	int (*decompress)(struct acomp_req *req);
	unsigned int reqsize;
	struct crypto_tfm base;
};
```

`crypto_acomp_type.tfmsize = offsetof(struct crypto_acomp, base)`(`crypto/acompress.c:144`),而 `crypto_create_tfm_node()`(`crypto/api.c:495`)是这样分配的:

```c
size = frontend->tfmsize + sizeof(*tfm) + frontend->extsize(alg);   /* :504 */
mem = kzalloc_node(size, GFP_KERNEL, node);
tfm = (struct crypto_tfm *)(mem + frontend->tfmsize);                /* :509 */
tfm->__crt_alg = alg;
tfm->fb = tfm;                  /* :512 默认 fallback 指向自己 */
err = frontend->init_tfm(tfm);  /* :514 对 acomp 来说就是 crypto_acomp_init_tfm */
```

于是一次 `crypto_alloc_acomp()` 得到的内存布局是:

```text
      ┌──────────────────────┬──────────────────────┬──────────────────────────────┐
mem ─►│struct crypto_acomp   │struct crypto_tfm     │__crt_ctx[]                   │
      │ compress             │ crt_flags / node     │  native acomp: alg ctx       │
      │ decompress           │ fb / exit            │  scomp wrap: crypto_scomp *  │
      │ reqsize              │ __crt_alg            │                              │
      └──────────────────────┴──────────────────────┴──────────────────────────────┘
      ▲
      `__crypto_acomp_tfm(tfm)` = container_of(tfm, struct crypto_acomp, base) = mem
```

三个方框依次是:实例自己的三个字段(64 位下共 24 字节,`tfmsize` 就取它)、公共的 `struct crypto_tfm`、以及 `extsize` 决定的上下文区。

三个要点:

- **`compress`/`decompress` 是实例字段**,不是直接从算法里取。`crypto_acomp_init_tfm()` 把它们抄进实例(`crypto/acompress.c:102`),scomp 包装则直接改写成 `scomp_acomp_compress`/`decompress`(`crypto/scompress.c:318`)——这是同一份 `crypto_acomp` 能挂两套实现的原因。
- **`reqsize` 也来自算法**:`acomp->reqsize = alg->base.cra_reqsize`(`crypto/acompress.c:104`),`acomp_request_alloc()` 据此多分配 `__ctx[]`。
- **`fb` 默认指向自己**(`crypto/api.c:512`),只有 async 算法才在 `crypto_acomp_init_tfm()` 里换成一个真正的同步 tfm(`crypto/acompress.c:99`)。

`crypto_acomp_extsize()`(`crypto/acompress.c:122`)决定 `__ctx[]` 的大小:

```c
static unsigned int crypto_acomp_extsize(struct crypto_alg *alg)
{
	int extsize = crypto_alg_extsize(alg);       /* cra_ctxsize + 对齐填充 */

	if (alg->cra_type != &crypto_acomp_type)     /* 说明这是 scomp 算法 */
		extsize += sizeof(struct crypto_scomp *);

	return extsize;
}
```

多出来的 `sizeof(struct crypto_scomp *)` 就是包装后的 tfm 上下文的第一个字:`crypto_init_scomp_ops_async()` 把子 scomp tfm 的指针写进 `crypto_tfm_ctx(tfm)`(`crypto/scompress.c:315`),`scomp_acomp_comp_decomp()` 再从 `acomp_tfm_ctx(tfm)` 把它取出来(`crypto/scompress.c:169`–`:172`)。这是"acomp 外壳 + scomp 内核"两者共存的全部粘合剂。

### 2.3 `struct acomp_req` 与 `struct acomp_req_chain`

`include/crypto/acompress.h:85`:

```c
struct acomp_req {
	struct crypto_async_request base;
	union {
		struct scatterlist *src;
		const u8 *svirt;
	};
	union {
		struct scatterlist *dst;
		u8 *dvirt;
	};
	unsigned int slen;
	unsigned int dlen;

	struct acomp_req_chain chain;      /* API 私有,调用者不要碰 */

	void *__ctx[] CRYPTO_MINALIGN_ATTR;
};
```

请求 flag 定义在 `include/crypto/acompress.h:24`–`:38`:

| flag | 值 | 含义 | 由谁设置 |
| --- | --- | --- | --- |
| `CRYPTO_ACOMP_REQ_SRC_VIRT` | 0x02 | `src` 是虚拟地址而非 SG | `acomp_request_set_src_dma()`(`:395`)/`_nondma()`(`:415`) |
| `CRYPTO_ACOMP_REQ_SRC_NONDMA` | 0x04 | 该虚拟地址**不能**用于 DMA | `acomp_request_set_src_nondma()`(`:415`) |
| `CRYPTO_ACOMP_REQ_DST_VIRT` | 0x08 | `dst` 是虚拟地址 | `acomp_request_set_dst_dma()`(`:475`)/`_nondma()`(`:495`) |
| `CRYPTO_ACOMP_REQ_DST_NONDMA` | 0x10 | 目的虚拟地址不能用于 DMA | `acomp_request_set_dst_nondma()`(`:495`) |
| `CRYPTO_ACOMP_REQ_PRIVATE` | 上面四者的或 | 私有位,`acomp_request_set_callback()` 会保留它们不被调用者覆盖(`:330`) | — |

`struct acomp_req_chain`(`include/crypto/acompress.h:56`)是 API 自己的"请求链"状态:保存调用者原始的 `compl`/`data`(被换成链式回调之前的样子)、两份内嵌的单项 SG `ssg`/`dsg`、以及原始 `src`/`dst` 指针与 flag。它直接嵌在请求里,所以 `acomp_virt_to_sg()` 不需要额外分配。

`dlen` 的双向语义是压缩 API 最容易出错的地方:

- 输入前:`dlen` = 输出缓冲容量(`acomp_request_set_params()` 的注释写明,`include/crypto/acompress.h:348`);
- 返回后:`dlen` = 实际产出字节数(`scomp_acomp_comp_decomp()` 在 `crypto/scompress.c:257` 回写;`acomp_walk` 系算法在 `deflate_compress_one()` 里 `req->dlen = stream->total_out`,`crypto/deflate.c:112`);
- 失败时不要用 `dlen`。

请求对象的分配/设置函数一览(全部在 `include/crypto/acompress.h`):

| 函数 | 行号 | 说明 |
| --- | --- | --- |
| `acomp_request_alloc()` / `_extra()` | `:266`–`:284` | `kzalloc_noprof(sizeof(struct acomp_req) + reqsize [ + extra])`,对齐到 `CRYPTO_MINALIGN`;外层用 `alloc_hooks()` 包裹 |
| `acomp_request_free()` | `:307` | `kfree_sensitive()`,栈上请求直接返回 |
| `acomp_request_set_callback()` | `:325` | 保留私有 flag 后转调 `crypto_request_set_callback()` |
| `acomp_request_set_params()` | `:348` | 一次设四个字段,并清空四个 VIRT/NONDMA 位 |
| `acomp_request_set_{src,dst}_sg()` | `:374`/`:454` | 给 SG,清 VIRT/NONDMA |
| `acomp_request_set_{src,dst}_dma()` | `:395`/`:475` | 给可用于 DMA 的虚拟地址,置 VIRT、清 NONDMA |
| `acomp_request_set_{src,dst}_nondma()` | `:415`/`:495` | 给不可 DMA 的虚拟地址,置 VIRT+NONDMA |
| `acomp_request_set_{src,dst}_folio()` | `:436`/`:515` | 用 `req->chain.ssg/dsg` 建单项 SG(`sg_set_folio`)后按 SG 方式设置 |
| `ACOMP_REQUEST_ON_STACK(name, tfm)` | `:44` | 在栈上开 `sizeof(struct acomp_req) + MAX_SYNC_COMP_REQSIZE` |
| `ACOMP_REQUEST_CLONE(name, gfp)` | `:50` | 把栈上请求克隆到堆上,失败则退化为走 fallback tfm |

### 2.4 `struct acomp_walk`(`include/crypto/internal/acompress.h:74`)

给**算法实现者**用的游走器,把"SG 或虚拟地址"统一成"一段一段可直接访问的内核虚拟地址":

```c
struct acomp_walk {
	union {
		struct { struct { const void *const addr; } virt; } src;
		struct scatter_walk in;    /* API 私有 */
	};
	union {
		struct { struct { void *const addr; } virt; } dst;
		struct scatter_walk out;   /* API 私有 */
	};
	unsigned int slen;
	unsigned int dlen;
	int flags;
};
```

两个 union 是关键:`src.virt.addr` 与 `struct scatter_walk in` 共享内存,所以 `scatterwalk_next()` 写入的 `walk->in.__addr` 正好就是算法读的 `walk->src.virt.addr`。`flags` 的三个比特是 `crypto/acompress.c:31` 的私有枚举:

| flag | 含义 | 影响 |
| --- | --- | --- |
| `ACOMP_WALK_SLEEP` | 请求允许睡眠(`CRYPTO_TFM_REQ_MAY_SLEEP` 且非 atomic 上下文) | 每段之后 `cond_resched()`;不可抢占内核里把每段截到 `PAGE_SIZE` |
| `ACOMP_WALK_SRC_LINEAR` | 源是虚拟地址 | `acomp_walk_next_src()` 直接返回 `min(slen, max)`,不映射 |
| `ACOMP_WALK_DST_LINEAR` | 目的是虚拟地址 | 同上,针对目的 |

线性模式下 `walk->in.sg` 被**当作缓冲区基址**使用(`acomp_walk_virt()` 里 `walk->in.sg = (void *)req->svirt`,`crypto/acompress.c:545`),`in.offset` 则是段内偏移,`next_src()` 用 `(u8 *)walk->in.sg + walk->in.offset` 算地址(`crypto/acompress.c:498`)。这是一个刻意的类型双关,读代码时不要当成真的 SG。

### 2.5 streams 与 scratch:两种 per-CPU 资源

```c
struct crypto_acomp_stream {          /* include/crypto/internal/acompress.h:59 */
	spinlock_t lock;
	void *ctx;                    /* 算法 workspace,如 z_stream_s、LZO1X_MEM_COMPRESS */
};

struct crypto_acomp_streams {         /* :64 */
	void *(*alloc_ctx)(void);     /* 必须排在最前:struct scomp_alg 把它嵌在开头 */
	void (*free_ctx)(void *);
	struct crypto_acomp_stream __percpu *streams;
	struct work_struct stream_work;
	cpumask_t stream_want;        /* 还缺 ctx 的 CPU 集合 */
};
```

`struct crypto_acomp_streams` 的前两个字段位置是硬约束——注释写明 "These must come first because of struct scomp_alg"(`:65`),这样 `struct scomp_alg` 才能把 `streams` 嵌在自己的开头并用 `.streams = { .alloc_ctx = ..., .free_ctx = ... }` 初始化。

scomp 包装层另有一套**全局**的 per-CPU 资源(`crypto/scompress.c:28`):

```c
struct scomp_scratch {
	spinlock_t lock;
	union {
		void	*src __guarded_by(&lock);
		unsigned long saddr __guarded_by(&lock);
	};
};
static DEFINE_PER_CPU(struct scomp_scratch, scomp_scratch) = { ... };  /* :36 */
static DEFINE_MUTEX(scomp_lock);                                        /* :41 */
static int scomp_scratch_users __guarded_by(&scomp_lock);               /* :42 */
```

`src` 用于读写,`saddr` 用于 `free_page()`(同一地址的两种视图)。`__guarded_by` / `__context_unsafe` / `__acquires_ret` 是 Clang 上下文分析注解(`include/linux/compiler-context-analysis.h`),不影响运行时行为。

### 2.6 两个 `struct crypto_type` 对照

| 字段 | `crypto_acomp_type`(`crypto/acompress.c:132`) | `crypto_scomp_type`(`crypto/scompress.c:331`) |
| --- | --- | --- |
| `extsize` | `crypto_acomp_extsize`(scomp 算法时多留一个指针) | `crypto_alg_extsize` |
| `init_tfm` | `crypto_acomp_init_tfm`(按 `cra_type` 双向分派) | `crypto_scomp_init_tfm`(分配 streams + 首个 scratch) |
| `destroy` | 无 | `crypto_scomp_destroy`(释放 streams) |
| `show` | `"type : acomp"` | `"type : scomp"` |
| `report` | `CRYPTOCFGA_REPORT_ACOMP` | `CRYPTOCFGA_REPORT_COMPRESS` |
| `maskclear` | `~CRYPTO_ALG_TYPE_MASK` | `~CRYPTO_ALG_TYPE_MASK` |
| `maskset` | `CRYPTO_ALG_TYPE_ACOMPRESS_MASK`(0x0e) | `CRYPTO_ALG_TYPE_MASK`(0x0f) |
| `type` | `CRYPTO_ALG_TYPE_ACOMPRESS` | `CRYPTO_ALG_TYPE_SCOMPRESS` |
| `tfmsize` | `offsetof(struct crypto_acomp, base)` | `offsetof(struct crypto_scomp, base)`(= 0) |

`maskset` 的差别就是 §1 那条"掩码技巧"的落点:acomp 前端忽略 type 的最低位,因此能同时匹配 0x0a 与 0x0b。

## 3. 核心流程

### 3.1 注册:两种算法,一个入口风格

```text
crypto_register_acomp(&acomp)                       crypto/acompress.c:309
  ├─ comp_prepare_alg(&alg->calg)                   :302  清 cra_flags 里的类型位
  ├─ base->cra_type  = &crypto_acomp_type
  ├─ base->cra_flags |= CRYPTO_ALG_TYPE_ACOMPRESS
  └─ crypto_register_alg(base)                      → 算法出现在 crypto_alg_list,触发自测

crypto_register_scomp(&scomp)                       crypto/scompress.c:357
  ├─ scomp_prepare_alg(alg)                         :348
  │    ├─ comp_prepare_alg(&alg->calg)
  │    └─ base->cra_flags |= CRYPTO_ALG_REQ_VIRT     :354  ← 同步实现天然支持虚拟地址
  ├─ base->cra_type  = &crypto_scomp_type
  ├─ base->cra_flags |= CRYPTO_ALG_TYPE_SCOMPRESS
  └─ crypto_register_alg(base)
```

批量注册 `crypto_register_acomps()`(`crypto/acompress.c:328`)/`crypto_register_scomps()`(`crypto/scompress.c:376`)是简单的循环 + 失败回滚(注意回滚方向与注册相反,`crypto_unregister_acomps()` 从 `count-1` 倒着来,`crypto/acompress.c:344`)。

### 3.2 分配:`crypto_alloc_acomp()` 的两条岔路

```mermaid
flowchart TD
    A["crypto_alloc_acomp(name, type, mask)<br/>crypto/acompress.c:148"] --> B["crypto_alloc_tfm()<br/>type=ACOMPRESS, maskset=0x0e"]
    B --> C["crypto_find_alg → crypto_alg_mod_lookup<br/>0x0a/0x0b 都匹配"]
    C --> D{"命中算法的 cra_type"}
    D -- "&crypto_acomp_type<br/>(deflate / zstd / 硬件)" --> E["crypto_acomp_init_tfm :79"]
    E --> F{"acomp_is_async ?"}
    F -- 是 --> G["crypto_alloc_acomp(cra_name, 0,<br/>CRYPTO_ALG_ASYNC)  ← 要求同步实现<br/>且 reqsize ≤ MAX_SYNC_COMP_REQSIZE(0)"]
    G --> H["tfm->fb = 同步 tfm"]
    F -- 否 --> I
    H --> I["acomp->compress/decompress = alg->*<br/>acomp->reqsize = cra_reqsize<br/>base.exit = crypto_acomp_exit_tfm"]
    I --> J["alg->init(acomp)  ← 通常分配 streams"]
    D -- "&crypto_scomp_type<br/>(lzo / lz4 / 842 …)" --> K["crypto_init_scomp_ops_async<br/>crypto/scompress.c:299"]
    K --> L["crypto_mod_get(calg)"]
    L --> M["crypto_create_tfm(calg, &crypto_scomp_type)<br/>→ crypto_scomp_init_tfm :120"]
    M --> N["分配 streams、首个 scratch 页"]
    N --> O["*ctx = 子 scomp tfm;tfm->exit = crypto_exit_scomp_ops_async<br/>crt->compress = scomp_acomp_compress"]
```

几个必须记住的细节:

- **fallback 的分配条件**是 `type=0, mask=CRYPTO_ALG_ASYNC`(`crypto/acompress.c:90`):`type & mask == 0` 表示"ASYNC 位必须为 0",即找一个**同步**的同名实现。找不到就整个分配失败(`-ENOENT`/`-EAGAIN`),所以 `qat_zstd`、`hisi-deflate-acomp` 这类 async 算法都依赖一个优先级更低的通用实现存在。
- **fallback 必须是"零上下文"的**:`crypto_acomp_reqsize(fb) > MAX_SYNC_COMP_REQSIZE`(= 0)直接 `-EINVAL`(`crypto/acompress.c:96`)。因为 `ACOMP_FBREQ_ON_STACK` 只在栈上开 `sizeof(struct acomp_req)`(`include/crypto/internal/acompress.h:20`),没有 `__ctx[]`。这与 `ahash` 的 `base->cra_reqsize > MAX_SYNC_HASH_REQSIZE` 检查(`crypto/ahash.c:885`)是同一套约定。
- **`acomp->base.exit` 一旦被设置,`alg->cra_exit` 就不会再被调用**:`crypto_destroy_tfm()` 的判断是 `if (!tfm->exit && alg->cra_exit)`(`crypto/api.c:626`),实际析构改由 `crypto_exit_ops()` 里的 `tfm->exit(tfm)` 完成(`crypto/api.c:371`)。同理 `__crypto_alloc_tfm()` 也靠 `!tfm->exit` 决定要不要调 `cra_init`(`crypto/api.c:422`)。
- **包装路径的模块引用要手工加**:`crypto_create_tfm()` 只建对象不拿引用,所以 `crypto_init_scomp_ops_async()` 先 `crypto_mod_get(calg)`(`crypto/scompress.c:306`),由子 tfm 销毁时的 `crypto_mod_put()` 归还(`crypto/api.c:629`)。
- **两个 tfm 同时存在**:`crypto_alloc_acomp("lzo")` 实际上分配了 acomp 外壳和 scomp 内核两个 `crypto_tfm`,`/proc/crypto` 里的算法对象只有一个。

### 3.3 执行:请求链与完成回调

`crypto_acomp_compress()`(`crypto/acompress.c:278`):

```c
int crypto_acomp_compress(struct acomp_req *req)
{
	struct crypto_acomp *tfm = crypto_acomp_reqtfm(req);

	if (acomp_req_on_stack(req) && acomp_is_async(tfm))
		return -EAGAIN;
	if (crypto_acomp_req_virt(tfm) || acomp_request_issg(req))
		return crypto_acomp_reqtfm(req)->compress(req);
	return acomp_do_req_chain(req, true);
}
```

四条规则的顺序不能变:

1. **栈上请求 + async 算法 → `-EAGAIN`**。因为 async 完成时栈帧可能已经消失,调用者只能像 `fs/ubifs/compress.c:109` 那样 `ACOMP_REQUEST_CLONE()` 到堆上再重投。
2. **算法支持 virt 或请求本来就是 SG → 直通**。
3. 否则进入请求链 `acomp_do_req_chain()`(`crypto/acompress.c:265`):

```c
static int acomp_do_req_chain(struct acomp_req *req, bool comp)
{
	int err;

	acomp_save_req(req, acomp_reqchain_done);   /* 换 complete/data,记下原值 */

	err = acomp_do_one_req(req, comp);
	if (err == -EBUSY || err == -EINPROGRESS)
		return err;                              /* 链留在请求上,等完成回调 */

	return acomp_reqchain_finish(req, err);     /* 同步完成:立刻还原 */
}
```

4. `acomp_do_one_req()`(`:231`)先看是否 nondma,是则投 fallback(`acomp_do_nondma`,`:217`),否则 `acomp_virt_to_sg()` 把虚拟地址包成单项 SG 再投算法。

`acomp_virt_to_sg()`(`:191`)做的事:

```c
	state->flags = req->base.flags & (CRYPTO_ACOMP_REQ_SRC_VIRT |
					  CRYPTO_ACOMP_REQ_DST_VIRT);
	if (acomp_request_src_isvirt(req)) {
		state->src = svirt;                       /* 记下原指针 */
		sg_init_one(&state->ssg, svirt, slen);    /* 用 chain.ssg 建单项 SG */
		acomp_request_set_src_sg(req, &state->ssg, slen);
	}
	/* dst 同理,用 chain.dsg */
```

注意 `state->flags` 只保存两个 VIRT 位,不保存 NONDMA;还原时用的是 `acomp_request_set_src_dma()`/`set_dst_dma()`(`acomp_reqchain_virt`,`:179`),它们会清掉 NONDMA、重新置 VIRT。NONDMA 只在"投给硬件"这一步有意义,请求结束后的 flag 不再有语义。

异步完成时,算法调用的 `req->base.complete` 已经被换成 `acomp_reqchain_done()`(`:248`):

```c
static void acomp_reqchain_done(void *data, int err)
{
	struct acomp_req *req = data;
	crypto_completion_t compl;

	compl = req->chain.compl;
	data = req->chain.data;

	if (err == -EINPROGRESS)
		goto notify;                    /* 只是 backlog 通知,请求还在飞,不动 */

	err = acomp_reqchain_finish(req, err);   /* 还原 src/dst 与 complete/data */

notify:
	compl(data, err);                        /* 用调用者原来的 data 回调 */
}
```

`-EINPROGRESS` 直接透传是必须的:内核 crypto API 把 `-EINPROGRESS` 当作"已入队、稍后再回调",此时请求仍在硬件队列里,不能改它的 `src`/`dst`。

### 3.4 scomp 适配:`scomp_acomp_comp_decomp()` 的四条映射分支

`crypto/scompress.c:166` 是整个 scompress.c 里唯一真正干活的地方。它要把 `struct acomp_req` 的输入输出变成 scomp 回调需要的两个**内核虚拟地址**,于是有四种组合:

| 分支 | 条件 | 处理 |
| --- | --- | --- |
| 目的是虚拟地址 | `dst_isvirt` | `dst = req->dvirt`(`:190`) |
| 目的是 SG 且首段够长 | `dlen <= req->dst->length` | `dpage = sg_page(req->dst)`,`doff = offset`;若跨 highmem 页边界则 `-ENOSYS`(`:192`–`:206`) |
| 源是虚拟地址 | `src_isvirt` | `src = req->svirt`(`:210`) |
| 源是 SG 但首段不够长 / 跨 highmem 边界 | 循环里 `break` 后 `src == NULL` | 借用 per-CPU **scratch page**:`memcpy_from_sglist(scratch->src, req->src, 0, slen)` 后用它当源(`:234`–`:247`) |

真正的压缩/解压调用夹在两把锁之间:

```c
	struct crypto_acomp_stream *stream =
		crypto_acomp_lock_stream_bh(&crypto_scomp_alg(scomp)->streams);   /* :232 */

	if (!src_isvirt && !src) {
		struct scomp_scratch *scratch = scomp_lock_scratch();              /* :235 */
		const u8 *src = scratch->src;

		memcpy_from_sglist(scratch->src, req->src, 0, slen);               /* :238 */
		ret = dir ? crypto_scomp_compress(scomp, src, slen, dst, &dlen, stream->ctx)
			  : crypto_scomp_decompress(scomp, src, slen, dst, &dlen, stream->ctx);
		scomp_unlock_scratch(scratch);
	} else if (dir)
		ret = crypto_scomp_compress(scomp, src, slen, dst, &dlen, stream->ctx);
	else
		ret = crypto_scomp_decompress(scomp, src, slen, dst, &dlen, stream->ctx);

	crypto_acomp_unlock_stream_bh(stream);                                  /* :255 */
	req->dlen = dlen;                                                        /* :257 */
```

收尾工作同样重要(`:259`–`:270`):源 SG 映射过就 `kunmap_local(src)`;目的 SG 要 `kunmap_local(dst)`,并按 `[doff, doff+dlen)` 逐页 `flush_dcache_page()`(非一致性 DMA 架构上必须)。

**两条硬限制**(都由代码直接可见,调用者要注意):

- 目的 SG 必须在**第一段**装得下全部输出(`dlen <= req->dst->length`),否则 `-ENOSYS`——scomp 包装不支持多段输出。
- 源 SG 首段装不下时借用 scratch,而 scratch 只有**一页**(`scomp_alloc_scratch()` 用 `alloc_pages_node(node, GFP_KERNEL, 0)`,`crypto/scompress.c:84`);代码没有对 `slen` 与页大小的检查,因此从代码推断:多段源且总长超过一页的请求会写越界。现实中调用者(zswap/UBIFS 一次一页、休眠镜像一次一页)不会触发,但新调用者若想一次压多页,应当改用原生 acomp 算法(`deflate`/`zstd`)或让 SG 首段覆盖全部输入。

### 3.5 per-CPU streams 的惰性分配

```text
crypto_acomp_alloc_streams(&alg->streams)          crypto/acompress.c:406
  ├─ 已分配?直接返回 0                              :413
  ├─ alloc_percpu(struct crypto_acomp_stream)      :416
  ├─ ctx = s->alloc_ctx()                           :420   ← 只给第一个 possible CPU 一份
  ├─ per_cpu_ptr(streams, cpumask_first(...))->ctx = ctx   :426-428
  ├─ for_each_possible_cpu: spin_lock_init(&ps->lock)     :430-433
  └─ INIT_WORK(&s->stream_work, acomp_stream_workfn)      :437

_crypto_acomp_lock_stream_bh(&alg->streams)        crypto/acompress.c:442
  ├─ ps = 本 CPU 的 stream;spin_lock_bh(&ps->lock)         :449-450
  ├─ likely(ps->ctx) → 返回(锁仍持有)                :451-452
  ├─ 否则:cpumask_set_cpu(cpu, &s->stream_want);schedule_work(&s->stream_work)  :455-456
  └─ 退而求其次:返回 cpumask_first(cpu_possible_mask) 那个 stream(已加锁)       :458-460

acomp_stream_workfn(work)                          crypto/acompress.c:353
  └─ for_each_cpu(cpu, &s->stream_want):
       已有 ctx → continue;alloc_ctx() 失败 → break
       spin_lock_bh(&ps->lock); ps->ctx = ctx; spin_unlock_bh(&ps->lock)
       cpumask_clear_cpu(cpu, &s->stream_want)
```

三条规则:

- **取用与归还必须成对**:`crypto_acomp_lock_stream_bh()` 返回时持有 `ps->lock` 且 BH 关闭,用完必须 `crypto_acomp_unlock_stream_bh()`(`include/crypto/internal/acompress.h:199`)。宏包装 `crypto_acomp_lock_stream_bh()`(`:195`)带 `__acquire_ret` 注解,让 Clang 知道"返回对象的 lock 已持有"。
- **启动期会串行化**:在 workitem 补齐本 CPU 的 ctx 之前,所有 CPU 都挤在第一个 possible CPU 的那把锁上。这是有意的——冷启动时先用一份,避免每个 tfm 初始化都分配全部 possible CPU 的 workspace。
- **`crypto_acomp_free_streams()`(`:380`)先 `s->streams = NULL`,再 `cancel_work_sync()`**,然后逐 CPU `free_ctx()`、`free_percpu()`。它只在模块卸载(`crypto/deflate.c:252`)或算法对象销毁(`crypto/scompress.c:324`)时调用。

### 3.6 scomp 的 scratch 页惰性分配

机制与 streams 同构,但资源是**全局**的(所有 scomp 算法共用),因此要用 `scomp_scratch_users` 计数:

```text
crypto_scomp_init_tfm(tfm)                     crypto/scompress.c:120
  └─ mutex_lock(&scomp_lock)
     ├─ crypto_acomp_alloc_streams(&alg->streams)      ← 算法私有,每个 scomp_alg 一份
     └─ if (!scomp_scratch_users++) {                  ← 全局第一用户
            crypto_scomp_alloc_scratches()             :110  只分配第一个 possible CPU 的一页
            if (ret) scomp_scratch_users--;
        }
     mutex_unlock(&scomp_lock)

_scomp_lock_scratch()                          crypto/scompress.c:141
  ├─ 本 CPU 的 scratch:spin_lock;有 src 就返回
  ├─ cpumask_set_cpu(cpu, &scomp_scratch_want);schedule_work(&scomp_scratch_work)
  └─ 否则返回第一个 possible CPU 的 scratch(已加锁)

scomp_scratch_workfn(work)                     crypto/scompress.c:93
  └─ for_each_cpu(cpu, &scomp_scratch_want): scomp_alloc_scratch(scratch, cpu)

crypto_exit_scomp_ops_async(tfm)               crypto/scompress.c:286
  ├─ crypto_free_scomp(*ctx)
  ├─ flush_work(&scomp_scratch_work)           ← 先停掉补页的 workitem
  └─ mutex_lock; if (!--scomp_scratch_users) crypto_scomp_free_scratches(); mutex_unlock
```

**锁序**:代码总是先 `crypto_acomp_lock_stream_bh()`(BH 关闭),再 `scomp_lock_scratch()`(普通 `spin_lock`),不会反序——因为 BH 已关闭,里层不必再用 `_bh` 变体。

## 4. 关键代码走读

### 4.1 类型掩码:`0x0e` 的作用

`include/linux/crypto.h:39`:

```c
#define CRYPTO_ALG_TYPE_ACOMPRESS_MASK	0x0000000e
```

`crypto_find_alg()`(`crypto/api.c:535`)把它叠进调用者的 mask:

```c
	if (frontend) {
		type &= frontend->maskclear;     /* 清掉类型位 */
		mask &= frontend->maskclear;
		type |= frontend->type;          /* ACOMPRESS = 0x0a */
		mask |= frontend->maskset;       /* 0x0e → 不比较 bit0 */
	}
```

于是 `__crypto_alg_lookup()`(`crypto/api.c:58`)的匹配条件

```c
		if ((q->cra_flags ^ type) & mask)     /* crypto/api.c:71 */
			continue;
```

在 ACOMPRESS(0x0a)与 SCOMPRESS(0x0b)上都成立——两者只差被掩码忽略的 bit0。

这个"忽略最低位"的掩码并非压缩前端独有:`0x0e` 同时也是 `crypto_skcipher_type`(`crypto/skcipher.c:29`、`:619`,让 `skcipher`/`lskcipher` 互换)、`crypto_ahash_type`(`crypto/ahash.c:30`、`:824`,让 `ahash`/`shash` 互换)与 `crypto_akcipher_type`(`crypto/akcipher.c:21`、`:93`)的 maskset;而 `aead`/`kpp`/`rng`/`shash`/`sig`/`lskcipher`/`scomp` 用的是精确的 `CRYPTO_ALG_TYPE_MASK`。换句话说,这是内核 crypto 里"同一个前端可以挑出两种类型的算法"的标准手法。

### 4.2 `crypto_acomp_init_tfm()`:一次分派,两种身份

`crypto/acompress.c:79`:

```c
	if (tfm->__crt_alg->cra_type != &crypto_acomp_type)
		return crypto_init_scomp_ops_async(tfm);      /* :86-87 命中的是 scomp */

	if (acomp_is_async(acomp)) {                        /* :89 硬件算法 */
		fb = crypto_alloc_acomp(crypto_acomp_alg_name(acomp), 0,
					CRYPTO_ALG_ASYNC);
		if (IS_ERR(fb))
			return PTR_ERR(fb);
		err = -EINVAL;
		if (crypto_acomp_reqsize(fb) > MAX_SYNC_COMP_REQSIZE)
			goto out_free_fb;
		tfm->fb = crypto_acomp_tfm(fb);                 /* :99 */
	}

	acomp->compress = alg->compress;                    /* :102 */
	acomp->decompress = alg->decompress;
	acomp->reqsize = alg->base.cra_reqsize;

	acomp->base.exit = crypto_acomp_exit_tfm;           /* :106 */
	/* ... */
	err = alg->init(acomp);                             /* :111 通常分配 streams */
```

`crypto_acomp_exit_tfm()`(`:67`)与之对称:先 `alg->exit(acomp)`,再在 async 情况下 `crypto_free_acomp(crypto_acomp_fb(acomp))` 释放 fallback。注意 `crypto_free_acomp()` 对 `NULL`/错误指针是安全的(`include/crypto/acompress.h:218`)。

### 4.3 请求链的保存与还原

`crypto/acompress.c:163`–`:177`:

```c
static void acomp_save_req(struct acomp_req *req, crypto_completion_t cplt)
{
	struct acomp_req_chain *state = &req->chain;

	state->compl = req->base.complete;    /* 记下调用者的回调与 data */
	state->data = req->base.data;
	req->base.complete = cplt;            /* 换成 acomp_reqchain_done */
	req->base.data = req;                 /* 回调拿到的就是请求本身 */
}

static void acomp_restore_req(struct acomp_req *req)
{
	req->base.complete = req->chain.compl;
	req->base.data = req->chain.data;
}
```

`acomp_reqchain_finish()`(`:241`)把"还原指针"和"还原回调"合成一步,同步与异步两条完成路径共用它,避免漏掉一半。

### 4.4 nondma:改投同步 fallback

`crypto/acompress.c:217`:

```c
static int acomp_do_nondma(struct acomp_req *req, bool comp)
{
	ACOMP_FBREQ_ON_STACK(fbreq, req);
	int err;

	if (comp)
		err = crypto_acomp_compress(fbreq);
	else
		err = crypto_acomp_decompress(fbreq);

	req->dlen = fbreq->dlen;
	return err;
}
```

`ACOMP_FBREQ_ON_STACK`(`include/crypto/internal/acompress.h:20`)展开成"栈上开一块 `sizeof(struct acomp_req)` + `acomp_fbreq_on_stack_init()`"。后者(`:227`)做三件事:

1. `crypto_stack_request_init(&req->base, crypto_acomp_tfm(crypto_acomp_fb(tfm)))` —— 把 tfm 换成 **fallback**;
2. 拷贝调用者的 flag(只保留非私有位)与 `src`/`dst`/`slen`/`dlen`;
3. 把私有位(VIRT/NONDMA)原样复制过去。

于是 fbreq 与原请求指向同样的缓冲区、同样的长度,唯一区别是"投给谁"。递归的 `crypto_acomp_compress(fbreq)` 会因为 fallback 是同步算法(且软件实现都带 `CRYPTO_ALG_REQ_VIRT`)而直通到算法,不会再进入请求链。硬件驱动也用同一套机制处理自己的不可 DMA 请求:`drivers/crypto/hisilicon/zip/zip_crypto.c:120`(`hisi_zip_fallback_do_work`)、`drivers/crypto/intel/iaa/iaa_crypto_main.c:1022`。

### 4.5 `acomp_walk_*`:算法侧怎么用

以 `crypto/deflate.c:62`(`deflate_compress_one`)为例,这是软件算法的标准写法:

```c
	ret = acomp_walk_virt(&walk, req, true);      /* atomic=true:拿流锁期间不能睡 */
	if (ret)
		return ret;

	do {
		dcur = acomp_walk_next_dst(&walk);   /* 取一段可写地址 */
		if (!dcur)
			return -ENOSPC;

		stream->avail_out = dcur;
		stream->next_out = walk.dst.virt.addr;

		do {
			scur = acomp_walk_next_src(&walk);
			if (scur) {
				if (acomp_walk_more_src(&walk, scur))
					flush = Z_NO_FLUSH;  /* 后面还有数据,别收尾 */
				stream->avail_in = scur;
				stream->next_in = walk.src.virt.addr;
			}

			ret = zlib_deflate(stream, flush);

			if (scur) {
				scur -= stream->avail_in;
				acomp_walk_done_src(&walk, scur);   /* 只推进被消费的部分 */
			}
		} while (ret == Z_OK && stream->avail_out);

		acomp_walk_done_dst(&walk, dcur);
	} while (ret == Z_OK);
```

四个 walk 函数的分工(`crypto/acompress.c:464`–`:556`):

| 函数 | 行号 | 作用 |
| --- | --- | --- |
| `acomp_walk_virt(walk, req, atomic)` | `:524` | 初始化:拷 `slen`/`dlen`、按 flag 选线性或 SG、`slen`/`dlen` 任一为 0 则 `-EINVAL` |
| `acomp_walk_next_src()` / `_dst()` | `:490`/`:507` | 取下一段:线性模式直接算地址返回 `min(len, max)`;SG 模式 `scatterwalk_next()`(会 `kmap_local`) |
| `acomp_walk_done_src()` / `_dst()` | `:464`/`:477` | 推进 `used` 字节:线性 `scatterwalk_advance()`,SG `scatterwalk_done_src/dst()`(后者多一次 dcache flush);`ACOMP_WALK_SLEEP` 时 `cond_resched()` |
| `acomp_walk_more_src()` | `include/crypto/internal/acompress.h:212` | `walk->slen != cur`,用于判断"这一段是不是最后一段" |

`max` 的取值是个精妙的可扩展性补丁(`crypto/acompress.c:493`–`:496`):

```c
	unsigned int max = UINT_MAX;

	if (!preempt_model_preemptible() && (walk->flags & ACOMP_WALK_SLEEP))
		max = PAGE_SIZE;
```

在**不可抢占**内核(`PREEMPT_NONE`/`PREEMPT_VOLUNTARY`,`preempt_model_preemptible()` 为假,`include/linux/preempt.h:543`)上,一个几 MB 的缓冲区如果整段交给 zlib,就会长时间不调度;把每段截到 `PAGE_SIZE`,配合 `acomp_walk_done_*()` 里的 `cond_resched()` 就能周期性让出 CPU。全抢占/RT 内核不需要这个补丁。

### 4.6 `_crypto_acomp_lock_stream_bh()` 与 `_scomp_lock_scratch()`

两者结构完全一致(`crypto/acompress.c:442`、`crypto/scompress.c:141`),是本子系统最值得抄走的模式:

```c
struct crypto_acomp_stream *_crypto_acomp_lock_stream_bh(
	struct crypto_acomp_streams *s)
{
	struct crypto_acomp_stream __percpu *streams = s->streams;
	int cpu = raw_smp_processor_id();
	struct crypto_acomp_stream *ps;

	ps = per_cpu_ptr(streams, cpu);
	spin_lock_bh(&ps->lock);
	if (likely(ps->ctx))
		return ps;                       /* 快路径:本 CPU 已有 workspace */
	spin_unlock(&ps->lock);

	cpumask_set_cpu(cpu, &s->stream_want);
	schedule_work(&s->stream_work);     /* 慢路径:异步补一份 */

	ps = per_cpu_ptr(streams, cpumask_first(cpu_possible_mask));
	spin_lock(&ps->lock);               /* 借用第一个 possible CPU 的那份 */
	return ps;
}
```

注意快路径用 `spin_lock_bh()`、回退路径用普通 `spin_lock()`:中间那句 `spin_unlock(&ps->lock)` 只释放自旋锁,**BH 仍处于关闭状态**,所以后半段不需要(也不应该)再用 `_bh` 变体。调用者只通过带 `__acquire_ret` 注解的宏 `crypto_acomp_lock_stream_bh()`(`include/crypto/internal/acompress.h:195`)使用它。

### 4.7 `acomp_request_clone()`:从栈到堆

`crypto/acompress.c:559`:

```c
struct acomp_req *acomp_request_clone(struct acomp_req *req, size_t total, gfp_t gfp)
{
	struct crypto_tfm *tfm = req->base.tfm;
	struct acomp_req *nreq;
	size_t len;

	len = sizeof(*req) + crypto_acomp_reqsize(crypto_acomp_reqtfm(req));
	len = ALIGN(len, CRYPTO_MINALIGN);

	nreq = kzalloc(len, gfp);
	if (!nreq) {
		req->base.tfm = tfm->fb;      /* 分配失败:退化为投给同步 fallback */
		return req;
	}

	memcpy(nreq, req, sizeof(*req));
	nreq->base.flags &= ~CRYPTO_TFM_REQ_ON_STACK;

	if (req->src == &req->chain.ssg)      /* 内嵌 SG 指向自身,要改指新请求 */
		nreq->src = &nreq->chain.ssg;
	if (req->dst == &req->chain.dsg)
		nreq->dst = &nreq->chain.dsg;
	return nreq;
}
```

三处细节:长度按 `CRYPTO_MINALIGN` 对齐(与 `acomp_request_alloc_extra_noprof()` 一致);清掉 `CRYPTO_TFM_REQ_ON_STACK`(`crypto_request_free()` 与 `-EAGAIN` 判断都看它);`chain.ssg/dsg` 内嵌在请求里,克隆后必须改指新地址,否则异步完成时会写回已释放的栈内存。

分配失败时的兜底很讲究:把 `req->base.tfm` 换成 `tfm->fb`(同步 fallback),返回原请求。调用者(如 `fs/ubifs/compress.c:109`)拿到的仍是合法请求,只是改由软件同步完成——"降级"而不是"失败"。

### 4.8 `/proc/crypto` 与 Netlink 报告

- `crypto_acomp_show()`(`crypto/acompress.c:61`)输出 `type         : acomp`;`crypto_scomp_show()`(`crypto/scompress.c:59`)输出 `type         : scomp`。`crypto/proc.c:64` 优先调用 `alg->cra_type->show`,所以这两行就是 `/proc/crypto` 里压缩算法的 type 字段。
- `crypto_acomp_report()`(`crypto/acompress.c:51`)填 `struct crypto_report_acomp { .type = "acomp" }` 并以 `CRYPTOCFGA_REPORT_ACOMP` 下发;`crypto_scomp_report()`(`crypto/scompress.c:48`)同理用 `"scomp"` + `CRYPTOCFGA_REPORT_COMPRESS`。两者都受 `CONFIG_CRYPTO_USER` 保护,`show` 受 `CONFIG_PROC_FS` 保护。

## 5. 配置与开关

| Kconfig | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_CRYPTO_ACOMP2` | `crypto/Kconfig:128` | 压缩前端本体;`select CRYPTO_ALGAPI2`、`select SGL_ALLOC`;`crypto/Makefile:66`–`:68` 把 `acompress.o`、`scompress.o` 组成 `crypto_acompress.o`。**隐藏选项**(无提示,只能被 `select`) |
| `CONFIG_CRYPTO_ACOMP` | `crypto/Kconfig:133` | `select CRYPTO_ACOMP2` + `CRYPTO_ALGAPI`;本树只有 `drivers/crypto/intel/qat/Kconfig:4` 选它(QAT 驱动),各压缩算法(`CRYPTO_DEFLATE` `crypto/Kconfig:1039`、`CRYPTO_LZO` `:1050`、`CRYPTO_842` `:1061`、`CRYPTO_LZ4` `:1072`、`CRYPTO_LZ4HC` `:1083`、`CRYPTO_ZSTD` `:1094`)则直接 `select CRYPTO_ACOMP2` |
| `CONFIG_CRYPTO_MANAGER2` | `crypto/Kconfig:146` | 自测打开时 `select CRYPTO_ACOMP2 if CRYPTO_SELFTESTS`,保证 `testmgr` 能 `crypto_alloc_acomp()` |
| `CONFIG_CRYPTO_SELFTESTS` | `crypto/Kconfig:166` | 打开后 `alg_test_comp()`(`crypto/testmgr.c:3462`)在注册时跑一遍压缩/解压向量 |
| `CONFIG_CRYPTO_USER` | `crypto/Kconfig:157` | 启用 `crypto_type->report`,即 Netlink 的 `CRYPTOCFGA_REPORT_ACOMP`/`_COMPRESS` |
| `CONFIG_PROC_FS` | — | 启用 `crypto_type->show`,否则 `/proc/crypto` 里压缩算法没有 type 行 |
| `CONFIG_HIGHMEM` | — | 影响 `scatterwalk_clamp()` 是否把每段截在页边界(`include/crypto/scatterwalk.h:52`),以及 `scomp_acomp_comp_decomp()` 是否可能返回 `-ENOSYS` |
| `CONFIG_PREEMPT_*` | — | 决定 `preempt_model_preemptible()`,进而决定 `acomp_walk_next_*()` 是否把每段截到 `PAGE_SIZE`(`crypto/acompress.c:495`) |
| `CONFIG_PREEMPT_RT` | — | 两个文件里没有任何 RT 分支(无 `local_lock`、无 RT 条件编译):流锁与 scratch 锁始终是"普通自旋锁 + BH 关闭",临界区内不做可能睡眠的事 |

模块参数:两个前端都没有模块参数。可调的只有编译期的 `CRYPTO_ACOMP_DST_MAX`(= 131072,`include/crypto/acompress.h:40`,供调用者作为输出缓冲上限参考)和 `MAX_SYNC_COMP_REQSIZE`(= 0,`include/crypto/acompress.h:42`)。

## 6. 与其他模块的交互

```mermaid
flowchart LR
    subgraph 消费者
        Z["zswap<br/>mm/zswap.c"]
        U["UBIFS<br/>fs/ubifs/compress.c"]
        E["erofs<br/>fs/erofs/decompressor_crypto.c"]
        X["xfrm IPComp<br/>net/xfrm/xfrm_ipcomp.c"]
        P["休眠镜像<br/>kernel/power/swap.c"]
        T["自测<br/>crypto/testmgr.c"]
    end
    subgraph 前端
        A["crypto/acompress.c<br/>ACOMPRESS 类型 + 请求链 + walk + streams"]
        S["crypto/scompress.c<br/>SCOMPRESS 类型 + 适配层 + scratch"]
    end
    subgraph 提供者
        SW["软件: deflate / zstd(原生 acomp)<br/>lzo / lzo-rle / lz4 / lz4hc / 842(scomp)"]
        HW["硬件: QAT / IAA / HiSilicon ZIP / NX-842"]
    end
    subgraph 底座
        C["crypto/api.c、algapi.c<br/>查找/实例化/引用计数"]
        W["scatterwalk、memcpy_{from,to}_sglist"]
        Q["workqueue、percpu、cpumask"]
        R["procfs /proc/crypto、Netlink crypto_user"]
    end
    Z --> A
    U --> A
    E --> A
    X --> A
    P --> A
    T --> A
    A --> S
    A --> SW
    A --> HW
    S --> SW
    S --> HW
    A --> C
    S --> C
    A --> W
    S --> W
    A --> Q
    S --> Q
    C --> R
```

| 交互对象 | 关系 | 代码依据 |
| --- | --- | --- |
| `crypto/api.c`、`crypto/algapi.c` | 查找(`crypto_find_alg` 的 maskset)、实例化(`crypto_create_tfm_node` 的 `tfmsize`/`extsize`)、引用计数(`crypto_mod_get/put`) | `crypto/api.c:495`、`:535`、`:617`;详见 [01-crypto-core.md](./01-crypto-core.md) |
| `include/crypto/scatterwalk.h` | SG 游走底座:`acomp_walk_*` 直接包它的 `scatterwalk_next/advance/done_*`;scomp 用 `memcpy_from_sglist()` 做 SG → 线性拷贝 | `include/crypto/scatterwalk.h:141`、`:232`;`crypto/scompress.c:238` |
| `lib/zlib_deflate`、`lib/lzo`、`lib/lz4`、`lib/zstd`、`lib/842` | 各算法真正的压缩实现 | `crypto/deflate.c`、`crypto/lzo.c`、`crypto/lz4.c`、`crypto/zstd.c`、`crypto/842.c` |
| workqueue | `acomp_stream_workfn()`、`scomp_scratch_workfn()` 惰性补 per-CPU 资源 | `crypto/acompress.c:353`、`crypto/scompress.c:93` |
| `crypto/crypto_user.c` | Netlink 上报算法类型 | `CRYPTOCFGA_REPORT_ACOMP`/`_COMPRESS` |
| `crypto/proc.c` | `/proc/crypto` 的 type 行 | `crypto/proc.c:64` |
| `crypto/testmgr.c` | 注册时自测;`alg_test_comp()` 走完整的 alloc → compress → decompress 流程 | `crypto/testmgr.c:3269`、`:3462` |
| `crypto/ahash.c` | 同构设计:`shash → ahash` 适配、`MAX_SYNC_HASH_REQSIZE` 检查、`CRYPTO_ALG_REQ_VIRT` 支持 | `crypto/ahash.c:251`、`:885`;详见 [04-crypto-hash.md](./04-crypto-hash.md) |

## 7. 参考资料

- `Documentation/crypto/api-intro.rst`:Crypto API 的整体说明(注意:本树**没有** `api-acomp.rst`,压缩 API 没有独立的 Documentation 页面)。
- `include/crypto/acompress.h` 的 `DOC: Asynchronous Compression API` 注释块(`:125`)。
- `crypto/deflate.c`、`crypto/zstd.c`:原生 acomp 算法 + `acomp_walk_*` 的标准用法。
- `crypto/lzo.c`、`crypto/842.c`:scomp 算法 + `.streams` 的最小实现。
- `drivers/crypto/intel/qat/qat_common/qat_comp_algs.c`、`drivers/crypto/hisilicon/zip/zip_crypto.c`、`drivers/crypto/intel/iaa/iaa_crypto_main.c`:async 硬件算法如何配合 fallback 与 `ACOMP_FBREQ_ON_STACK`。
- `mm/zswap.c`、`fs/ubifs/compress.c`、`fs/erofs/decompressor_crypto.c`、`net/xfrm/xfrm_ipcomp.c`、`kernel/power/swap.c`:五类消费者的用法对照。
- 相关文档:[00-crypto-overview.md](./00-crypto-overview.md)(总览与索引)、[01-crypto-core.md](./01-crypto-core.md)(查找/实例化机制)、[04-crypto-hash.md](./04-crypto-hash.md)(同构的 ahash/shash 前端)、[10-crypto-async.md](./10-crypto-async.md)(cryptd/simd/engine 等异步包装;本系列计划中的篇目)
