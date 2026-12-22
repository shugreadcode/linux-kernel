# 04 消息摘要与 MAC

> **对应源码**:`include/crypto/hash.h`、`include/crypto/internal/hash.h`、`include/crypto/hmac.h`、`include/crypto/kdf_sp800108.h`、`include/crypto/internal/kdf_selftest.h`、`crypto/ahash.c`、`crypto/shash.c`、`crypto/hash.h`、`crypto/hmac.c`、`crypto/cmac.c`、`crypto/xcbc.c`、`crypto/kdf_sp800108.c`、`crypto/Kconfig`、`crypto/Makefile`
> **内核版本**:v7.3.9

## 1. 概述

消息摘要(message digest,把任意长度输入压缩成固定长度输出的单向函数)与 MAC(message authentication code,消息认证码,带密钥的摘要)是内核里使用最广的密码原语:IPsec AH/ESP、TCP-AO、TLS、IMA/EVM、fscrypt、ubifs 校验、Kerberos、keyctl DH 的 KDF,以及 `authenc`/`ccm`/`essiv` 等更高层模板,都要先拿到一个"摘要句柄"。Crypto 子系统为此提供两套 API:

- **shash(synchronous hash,同步摘要)**:类型 `CRYPTO_ALG_TYPE_SHASH`,句柄 `struct crypto_shash` + 每次运算的状态 `struct shash_desc`,输入是虚拟地址 `(const u8 *data, unsigned int len)`,函数直接返回结果。
- **ahash(asynchronous hash,异步摘要)**:类型 `CRYPTO_ALG_TYPE_AHASH`,句柄 `struct crypto_ahash` + 请求 `struct ahash_request`,输入是 scatterlist(或带 `CRYPTO_AHASH_REQ_VIRT` 标志的虚拟地址),可以返回 `-EINPROGRESS`/`-EBUSY`,再经完成回调交付结果。

两者共用算法描述头 `struct hash_alg_common`(`digestsize`、`statesize`),而且 ahash 前端能包装任意 shash 算法(`crypto_init_ahash_using_shash()`,`crypto/ahash.c:251`),所以 `crypto_alloc_ahash("sha256")` 既能命中硬件异步实现,也能命中纯软件 shash。本篇按"数据结构 → 注册/分配/使用流程 → 代码走读 → Kconfig"展开;HMAC/CMAC/XCBC 模板和 SP800-108 KDF 作为摘要 API 之上的消费者一并覆盖。

### 1.1 shash 与 ahash 的适用场景

| 维度 | shash | ahash |
| ---- | ----- | ----- |
| 输入形态 | 虚拟连续缓冲 | scatterlist(`ahash_request_set_crypt()`,`include/crypto/hash.h:693`)或虚拟地址(`ahash_request_set_virt()`,`:716`,置 `CRYPTO_AHASH_REQ_VIRT`) |
| 完成模型 | 同步,返回 0/负错 | 同步或异步;`-EINPROGRESS`/`-EBUSY` 后由 `req->base.complete()` 回调 |
| 上下文限制 | "Softirq or process context"(`crypto_shash_digest()` 注释) | 栈上请求只能配同步 tfm:`ahash_req_on_stack(req) && ahash_is_async(tfm)` → `-EAGAIN`(`crypto/ahash.c:379`) |
| 能命中的算法 | 只有 shash(`crypto_shash_type.maskset = CRYPTO_ALG_TYPE_MASK`,`crypto/shash.c:368`) | shash + ahash(`crypto_ahash_type.maskset = CRYPTO_ALG_TYPE_AHASH_MASK = 0x0e`,不比较类型最低位,`crypto/ahash.c:30`、`:824`) |
| 典型消费者 | IMA/EVM(`security/integrity/ima/ima_crypto.c`、`evm_crypto.c`)、ubifs(`fs/ubifs/auth.c`)、`crypto/essiv.c`、keyctl KDF(`security/keys/dh.c`)、Kerberos(`crypto/krb5/`)、HMAC/CMAC/XCBC 模板内部 | IPsec AH(`net/ipv4/ah4.c`)、AF_ALG(`crypto/algif_hash.c`)、`authenc`/`ccm`、testmgr(始终先经 ahash 测试,`crypto/testmgr.c:1917`) |

选择原则:数据已经在连续内存、运行在进程/软中断上下文,用 shash 最省(无请求对象、少一次间接调用);数据在 scatterlist、要交给硬件引擎、或者希望一套代码同时覆盖 shash/ahash 实现,用 ahash。

### 1.2 v7.3.9 相对旧版资料的变化

| 旧写法(5.x/6.x 资料) | v7.3.9 实际情况 |
| --- | --- |
| `crypto_shash_update()`/`crypto_shash_final()`/`crypto_ahash_final()` 是 `crypto/shash.c`、`crypto/ahash.c` 导出的函数 | 三者都是 `include/crypto/hash.h` 的 inline:`update` → `crypto_shash_finup(desc, data, len, NULL)`(`:995`),`final` → `crypto_shash_finup(desc, NULL, 0, out)`(`:1015`),`crypto_ahash_final` → `nbytes = 0; crypto_ahash_finup(req)`(`:504`) |
| CMAC/XCBC 在自己的 `update()` 里保留最后一块 | 改用 `CRYPTO_AHASH_ALG_BLOCK_ONLY`:API 层在 desc/req 上下文尾部维护"部分块缓冲 + 长度字节",算法的 `update()` 只处理整块并返回剩余字节数(`include/crypto/internal/hash.h:15`) |
| 状态只有 `export`/`import` | 新增 `export_core`/`import_core`(不含部分块),不支持时置 `CRYPTO_AHASH_ALG_NO_EXPORT_CORE`(`:24`) |
| `hmac` 模板只生成 shash 实例 | `hmac` 模板按请求类型生成 ahash 或 shash 实例,另有只生成 shash 的 `hmac-shash` 模板(`crypto/hmac.c:522`) |

## 2. 关键数据结构

### 2.1 算法侧:`hash_alg_common`、`shash_alg`、`ahash_alg`

`include/crypto/hash.h:56` 用宏 `HASH_ALG_COMMON` 定义公共头,再分别展开进 `struct ahash_alg`(`:153`)和 `struct shash_alg`(`:246`,通过 `union { HASH_ALG_COMMON; struct hash_alg_common halg; }`):

```c
struct hash_alg_common {                 /* include/crypto/hash.h:56,被 ahash_alg/shash_alg 内嵌 */
	unsigned int digestsize;             /* 摘要长度;final/finup 写出这么多字节 */
	unsigned int statesize;              /* export/import 所需的缓冲区长度 */
	struct crypto_alg base;
};
struct shash_alg {                       /* :246 */
	int (*init)(struct shash_desc *desc);
	int (*update)(struct shash_desc *desc, const u8 *data, unsigned int len);
	int (*final)(struct shash_desc *desc, u8 *out);
	int (*finup)(struct shash_desc *desc, const u8 *data, unsigned int len, u8 *out);
	int (*digest)(struct shash_desc *desc, const u8 *data, unsigned int len, u8 *out);
	int (*export)(struct shash_desc *desc, void *out);
	int (*import)(struct shash_desc *desc, const void *in);
	/* export_core/import_core、setkey、init_tfm/exit_tfm:签名见 ahash_alg */
	unsigned int descsize;               /* shash_desc.__ctx 的大小 */
	union { struct HASH_ALG_COMMON; struct hash_alg_common halg; };
};
```

`struct ahash_alg` 的回调签名全部换成 `struct ahash_request *`,`setkey`/`init_tfm`/`exit_tfm` 换成 `struct crypto_ahash *`,没有 `descsize`,请求上下文大小走 `halg.base.cra_reqsize`。回调语义(`include/crypto/hash.h:77` 起的注释):

- `init`/`update`/`final` **必选**;`finup`、`digest` 可选,缺省由 `shash_default_finup()`/`shash_default_digest()`(`crypto/shash.c:89`、`:176`)或 `ahash_def_finup()`(`crypto/ahash.c:618`)补齐;
- `update` 对 block-only 算法**返回未处理的字节数**(非负),其余情况返回 0 或负错;
- `setkey` 只对带密钥的摘要有意义;SHAx/MDx 不实现,`shash_prepare_alg()` 会装上 `shash_no_setkey()`(`crypto/shash.c:37`,返回 `-ENOSYS`);
- `export`/`import` 可省略:省略即"上下文可直接 memcpy",此时 `statesize` 默认等于 `descsize`(`crypto/shash.c:454`),API 层直接 `memcpy` 而不做间接调用。

类型相关的私有标志(`include/crypto/internal/hash.h:15`–`24`,占 `cra_flags` 的 `0x01000000`–`0x08000000`):

| 标志 | 含义 | 设置者 |
| ---- | ---- | ------ |
| `CRYPTO_AHASH_ALG_BLOCK_ONLY` | 算法只处理整块,不足一块的数据由 API 层缓冲 | 算法自己:CMAC/XCBC/`cbcmac`(`crypto/cmac.c:200`、`crypto/xcbc.c:162`、`crypto/ccm.c:880`)、rmd160/wp512/streebog、s390/padlock/nx 等驱动 |
| `CRYPTO_AHASH_ALG_FINAL_NONZERO` | `final` 至少要 1 字节(最后一块必须留给 `finup`) | CMAC、XCBC |
| `CRYPTO_AHASH_ALG_FINUP_MAX` | `finup` 能一次吃下多块 | s390 hmac、padlock |
| `CRYPTO_AHASH_ALG_NO_EXPORT_CORE` | 不支持 `export_core`,API 置位(`crypto/shash.c:467`、`crypto/ahash.c:919`) | API |

### 2.2 句柄:`crypto_shash`、`crypto_ahash`

`include/crypto/hash.h:273`、`:280`:

```c
struct crypto_ahash {
	bool using_shash;        /* 底层是 shash 算法:ctx 里存 struct crypto_shash * */
	unsigned int statesize;  /* init_tfm 时从 halg.statesize 拷入 */
	unsigned int reqsize;    /* ahash_request.__ctx 的大小 */
	struct crypto_tfm base;
};

struct crypto_shash {
	struct crypto_tfm base;
};
```

- `crypto_shash` 没有额外字段:`crypto_shash_digestsize()`/`statesize()`/`descsize()` 每次都从 `__crt_alg` 经 `container_of` 取(`:817`、`:822`、`:857`)。
- `crypto_ahash` 把 `statesize`/`reqsize` 缓存在句柄里(`crypto_ahash_set_statesize()`/`crypto_ahash_set_reqsize()`,`include/crypto/internal/hash.h:187`、`:193`),因为 ahash 前端会在 `crypto_ahash_init_tfm()` 中调整 `reqsize`(§3.2)。
- 带密钥的算法把密钥放在 **tfm 上下文**(`crypto_shash_ctx()`/`crypto_ahash_ctx()`),与 per-operation 的 desc/request 分离;一个 tfm 可以同时服务多个并发运算。

### 2.3 状态对象:`shash_desc` 与 `ahash_request` 的区别

`include/crypto/hash.h:171`、`:58`:

```c
struct shash_desc {                       /* :171 */
	struct crypto_shash *tfm;
	void *__ctx[] __aligned(ARCH_SLAB_MINALIGN);   /* 算法运行上下文,descsize 字节 */
};
struct ahash_request {                    /* :58 */
	struct crypto_async_request base;   /* list / complete / data / tfm / flags */
	unsigned int nbytes;
	union { struct scatterlist *src; const u8 *svirt; };  /* svirt:CRYPTO_AHASH_REQ_VIRT 时有效 */
	u8 *result;
	struct scatterlist sg_head[2];      /* BLOCK_ONLY 拼接缓冲区用的临时 sg */
	crypto_completion_t saved_complete; /* def_finup / BLOCK_ONLY 续做时保存原回调 */
	void *saved_data;
	void *__ctx[] CRYPTO_MINALIGN_ATTR;
};
```

| | `shash_desc` | `ahash_request` |
| --- | --- | --- |
| 大小 | `sizeof(struct shash_desc) + crypto_shash_descsize(tfm)` | `sizeof(struct ahash_request) + crypto_ahash_reqsize(tfm)` |
| 分配方式 | 通常栈上:`SHASH_DESC_ON_STACK(desc, tfm)`(`:201`,按 `HASH_MAX_DESCSIZE` 留足);或嵌入调用者结构 | 堆:`ahash_request_alloc()`(`:612`);栈:`HASH_REQUEST_ON_STACK()`(`:206`,只能配同步 tfm,见 §3.3) |
| `__ctx` 内容 | 算法私有上下文(如 `struct sha256_ctx`) | 原生 ahash:驱动私有;shash 包装:一个完整的 `struct shash_desc` + 内层 descsize(`prepare_shash_desc()`,`crypto/ahash.c:162`) |
| 并发 | 一个 desc 同一时刻只能跑一个运算 | 同上;多个 request 共享一个 tfm 可并行 |
| 完成语义 | 直接返回 | `-EINPROGRESS`/`-EBUSY` 表示已提交,结果经 `base.complete()` |

### 2.4 实例、spawn 与 walk:`include/crypto/internal/hash.h`

| 对象 | 位置 | 作用 |
| ---- | ---- | ---- |
| `struct shash_instance` | `:59` | `free` 回调 + `union { struct { head; struct crypto_instance base; }; struct shash_alg alg; }`:`crypto_instance` 内嵌在 `shash_alg.base` 的位置,`shash_crypto_instance()`/`shash_instance()`(`:279`、`:285`)做双向转换 |
| `struct ahash_instance` | `:48` | 同上,内嵌位置是 `ahash_alg.halg.base` |
| `struct crypto_shash_spawn` / `crypto_ahash_spawn` | `:74` / `:70` | 对 `struct crypto_spawn` 的薄包装;`crypto_grab_shash()`/`crypto_grab_ahash()`(`crypto/shash.c:374`、`crypto/ahash.c:830`)把 `frontend` 设成对应 `crypto_type` 后转调 `crypto_grab_spawn()`;`crypto_spawn_shash()`/`crypto_spawn_ahash()`(`:302`、`:256`)在实例注册后生成子 tfm |
| `struct crypto_hash_walk` | `:35` | shash 包装 ahash 时把 scatterlist 逐页映射成虚拟地址的游标:`data`、`pg`、`offset`、`entrylen`(当前 sg 项剩余)、`total`(整体剩余)、`sg`、`flags` |

`shash_free_singlespawn_instance()`/`ahash_free_singlespawn_instance()`(`crypto/shash.c:540`、`crypto/ahash.c:1015`)是"只有一个 spawn 的实例"的标准 `free` 实现:`crypto_drop_spawn()` + `kfree(inst)`,HMAC/CMAC/XCBC 都直接用它。

### 2.5 `descsize`、`statesize`、`reqsize` 三者的关系

```text
非 block-only 算法的 shash_desc.__ctx:
┌────────────────────────────────────────┐
│ 算法上下文(descsize)                    │
└────────────────────────────────────────┘
block-only 算法的 shash_desc.__ctx(shash_prepare_alg 追加 bs + 1),也是 export()/import() 缓冲区(statesize)的布局:
┌────────────────────────────────────────┬───────────────┬───┐
│ 核心状态(= export_core 的内容)          │ 部分块缓冲(bs) │len│  ← 最后 1 字节是已缓冲长度
└────────────────────────────────────────┴───────────────┴───┘
export_core()/import_core() 只含"核心状态",长度 statesize - (bs + 1) = crypto_shash_coresize()
```

- **`statesize` 的作用**:告诉调用者 `export()`/`import()` 需要多大的不透明缓冲(用途是保存中间状态后多次复用:先算公共前缀、`export`,再对每个后缀 `import` + `finup`;IPsec/TLS 的分片处理、`ahash_do_req_chain()` 的 fallback 切换、testmgr 的溢出检测都依赖它)。对 block-only 算法,`statesize` 末尾包含部分块缓冲和长度字节(`crypto/shash_export()`,`crypto/shash.c:233`);`crypto_shash_coresize()`(`include/crypto/internal/hash.h:347`)给出去掉这部分后的长度。
- **上界**:`HASH_MAX_DIGESTSIZE = 64`(`include/crypto/hash.h:176`);`HASH_MAX_STATESIZE = HASH_STATE_AND_BLOCK(200, 144)`(`:186`,最坏情况 sha3-224 的 200 字节状态 + 144 字节块 + 1);`HASH_MAX_DESCSIZE = sizeof(struct shash_desc) + 216 + 144 + 1`(`:196`,最坏情况 `hmac(sha3-224-s390)` 嵌套 desc);`MAX_SYNC_HASH_REQSIZE`(`:198`)。这些常量决定了栈上宏的尺寸和 `ahash_do_req_chain()` 里 `u8 state[HASH_MAX_STATESIZE]` 的合法性。
- **`reqsize`**:shash 算法的 `cra_reqsize` 被设为 `sizeof(struct shash_desc) + descsize`(`crypto/shash.c:475`),这正是 ahash 包装它时 `ahash_request.__ctx` 需要的大小;原生 ahash 的 `reqsize` 由驱动通过 `cra_reqsize` 给出,block-only 时 API 再追加 `bs + 1`。

## 3. 核心流程

### 3.1 注册:`crypto_register_shash()` / `crypto_register_ahash()`

```text
crypto_register_shash(alg)                 crypto/shash.c:480
  └─ shash_prepare_alg(alg)                crypto/shash.c:422
      ├─ export/import 必须成对;hash_prepare_alg(&alg->halg)      :396(digestsize ≤ 64,alignmask 必须为 0,清类型位)
      ├─ cra_type = &crypto_shash_type;置 TYPE_SHASH、CRYPTO_ALG_REQ_VIRT
      ├─ 缺省回调 finup/digest/setkey;无 export 且 statesize == 0 → statesize = descsize(:454)
      ├─ BLOCK_ONLY:descsize += bs+1,statesize += bs+1,export_core = export;否则 export_core 缺省 -ENOSYS 并置 NO_EXPORT_CORE(:467)
      └─ descsize ≤ HASH_MAX_DESCSIZE,statesize ≤ HASH_MAX_STATESIZE,cra_reqsize = sizeof(shash_desc) + descsize(:475)
  └─ crypto_register_alg(&alg->base)
crypto_register_ahash(alg)                 crypto/ahash.c:925
  └─ ahash_prepare_alg(alg)                crypto/ahash.c:873
      ├─ statesize != 0;设了 cra_reqsize 则 cra_reqsize ≥ statesize;非 ASYNC 时 cra_reqsize ≤ MAX_SYNC_HASH_REQSIZE
      ├─ NEED_FALLBACK 与 NO_FALLBACK 互斥;hash_prepare_alg();置 TYPE_AHASH
      ├─ 非"ASYNC 且 REQ_VIRT"且未设 NO_FALLBACK → 置 NEED_FALLBACK(:899,§3.7);setkey 缺省 ahash_nosetkey
      └─ BLOCK_ONLY:必须实现 finup;cra_reqsize += bs+1;statesize += bs+1;export_core = export
  └─ crypto_register_alg(&alg->halg.base)
```

模板实例走 `shash_register_instance()`/`ahash_register_instance()`(`crypto/shash.c:524`、`crypto/ahash.c:969`):`WARN_ON(!inst->free)` → `*_prepare_alg()` → `crypto_register_instance()`(见 [01-crypto-core.md](./01-crypto-core.md) §3.1)。自测由 `alg_test_hash()`(`crypto/testmgr.c:1988`)完成:它**总是先经 ahash API 测**(`:1917`),能拿到 shash 时再补一遍 shash API(`:1936`),并在 `FLUSH_TYPE_REIMPORT` 配置下测试 `export`/`import`、用毒值检测状态缓冲越界(`:1401`)。

### 3.2 分配:`crypto_alloc_shash()` / `crypto_alloc_ahash()` 与 shash 包装

```text
crypto_alloc_shash(name, type, mask)       crypto/shash.c:383
  └─ crypto_alloc_tfm(name, &crypto_shash_type, …) → crypto_find_alg()   crypto/api.c:535
        type |= SHASH(0x0e),mask |= TYPE_MASK(0x0f)   → 只命中 shash 算法
crypto_alloc_ahash(name, type, mask)       crypto/ahash.c:839
  └─ crypto_alloc_tfm(name, &crypto_ahash_type, …)     type |= AHASH(0x0f),mask |= 0x0e → shash(0x0e)与 ahash(0x0f)都命中,按 cra_priority 选
  └─ crypto_create_tfm_node():extsize = crypto_ahash_extsize()       crypto/ahash.c:774
        shash 算法 → sizeof(struct crypto_shash *);ahash 算法 → crypto_alg_extsize()
  └─ crypto_ahash_init_tfm(tfm)            crypto/ahash.c:714
        ├─ statesize ← halg.statesize;reqsize ← cra_reqsize
        ├─ cra_type == &crypto_shash_type → crypto_init_ahash_using_shash()   :251
        │     用同一个 crypto_alg 再建一个 crypto_shash;using_shash = true;*ctx = shash;tfm->exit = crypto_exit_ahash_using_shash
        ├─ NEED_FALLBACK → crypto_alloc_ahash(同名, type = REQ_VIRT,mask 排除 ASYNC | REQ_VIRT | NO_EXPORT_CORE) 存入 tfm->fb(:727)
        ├─ ahash_set_needkey();tfm->exit = crypto_ahash_exit_tfm;alg->init_tfm 或 cra_init
        └─ 同步算法 reqsize ≤ MAX_SYNC_HASH_REQSIZE;reqsize 至少抬到 HASH_MAX_DESCSIZE
```

要点:`crypto_find_alg()`(`crypto/api.c:535`)把前端的 `type`/`maskset` 或进调用者的 `type`/`mask`,所以 ahash 的匹配位是 `0x0e`,`0x0e ^ 0x0f = 0x01` 不参与比较,这就是 ahash 能看到 shash 算法的原因。`hmac_create_ahash()` 给 ahash 实例 `cra_priority + 100`(`crypto/hmac.c:457`),保证按 ahash 类型查找 `hmac(sha256)` 时优先命中原生 ahash 实例而不是 shash 包装。

### 3.3 一次摘要的调用链

```text
shash(crypto/shash.c)
  crypto_shash_digest(desc, data, len, out)      :183  NEED_KEY → -ENOKEY;→ crypto_shash_op_and_zero(alg->digest)  :98(返回后清零 desc 上下文)
  crypto_shash_init(desc)                        :81   NEED_KEY → -ENOKEY;block-only 时清长度字节;→ alg->init
  crypto_shash_update(desc, data, len)           include/crypto/hash.h:995  = crypto_shash_finup(desc, data, len, NULL)
  crypto_shash_final(desc, out)                  :1015 = crypto_shash_finup(desc, NULL, 0, out)
  crypto_shash_finup(...)                        :110  见 §3.4
  crypto_shash_setkey(tfm, key, keylen)          :50   失败置 NEED_KEY,成功清 NEED_KEY
ahash(crypto/ahash.c;using_shash 为真时全部转成 struct shash_desc 走上面的路径)
  crypto_ahash_digest(req)                       :570  → shash_ahash_digest(req, prepare_shash_desc(req, tfm))  :205
     └─ 栈请求 + 异步 tfm → -EAGAIN;NEED_KEY → -ENOKEY;→ ahash_do_req_chain(req, &alg->digest)  :322
  crypto_ahash_update(req)                       :447  → shash_ahash_update(req, ahash_request_ctx(req))       :171
     └─ 非 block-only → ahash_do_req_chain(req, &alg->update)
        block-only:不足一块直接拷进 req 尾部缓冲;否则把缓冲拼成 sg_head[0] 链到 src 前,ahash_save_req(req, ahash_update_done)
        后调 alg->update,ahash_update_finish()(:405)把驱动返回的"剩余字节"从 src 尾部拷回缓冲
  crypto_ahash_final(req)                        include/crypto/hash.h:504  = nbytes = 0 的 crypto_ahash_finup(req)
  crypto_ahash_finup(req)                        :528  → shash_ahash_finup()  :184;无 ->finup → ahash_def_finup()  :618;否则同 update 的拼接后调 alg->finup
  crypto_ahash_export/import(req, out/in)        :641 / :678   using_shash → crypto_shash_export/import(内层 desc)
```

`shash_ahash_update()`/`shash_ahash_finup()` 用 `crypto_hash_walk_first()`/`crypto_hash_walk_done()`(`crypto/ahash.c:102`、`:125`)把 scatterlist **逐页** `kmap_local_page()` 后喂给 `crypto_shash_update()`:`hash_walk_next()`(`:73`)每次最多映射 `min(entrylen, PAGE_SIZE - offset)` 字节,`walk_done()` 负责 `kunmap_local()`、`crypto_yield()`(`MAY_SLEEP` 时 `cond_resched`)并在同一 sg 项内翻页或 `sg_next()` 进入下一项;`finup` 只在 `crypto_hash_walk_last()`(`include/crypto/internal/hash.h:82`,`!(entrylen | total)`)为真时改调 `crypto_shash_finup()` 输出结果。`shash_ahash_digest()` 有三条快路径:虚拟地址或空输入直接 `crypto_shash_digest()`;单个 sg 项且不跨页时直接用 `lowmem_page_address()`(`!HIGHMEM`)或 `kmap_local_page()`;其余退化为 `init` + `shash_ahash_finup()`。

便捷入口:`crypto_shash_tfm_digest()`(`crypto/shash.c:196`)在栈上建 desc 后调 `crypto_shash_digest()`(ubifs `fs/ubifs/auth.c:33` 即此用法);`crypto_hash_digest()`(`crypto/ahash.c:999`)在栈上建 request 并 `set_virt` 后调 `crypto_ahash_digest()`,且**总是用 `crypto_ahash_fb(tfm)`**(栈请求必须是同步的,`:1002`)。

### 3.4 block-only:API 层的部分块缓冲(`crypto_shash_finup()`)

对 `CRYPTO_AHASH_ALG_BLOCK_ONLY` 算法,`update()` 只处理整块并返回剩余字节数,`finup()` 必须能接收 0(或 1,若 `FINAL_NONZERO`)到 `bs` 字节的最后一块。`crypto_shash_finup()`(`crypto/shash.c:110`)承担缓冲:

```text
blenp = desc_ctx + descsize - 1(len 字节);buf = blenp - bs(部分块缓冲)
非 block-only:out == NULL → alg->update;否则直接 alg->finup
block-only:
  (1) 没有缓冲且算法 FINUP_MAX → 直接 alg->finup(多块也行)
  (2) while (blen + len >= bs + nonzero):缓冲非空则先补满一帧从 buf 喂;否则直接喂 len - nonzero 字节
      err = alg->update();按 err(未处理字节数)重新推进 data/len;blen = 0
  (3) 剩余 (< bs + nonzero):out == NULL → 拷入 buf 返回 0;否则 data = buf, len = blen
  (4) finup:crypto_shash_op_and_zero(alg->finup, desc, data, len, out)
```

`__crypto_shash_init()`(`:67`)在 `init` 时把 `len` 字节清零;`crypto_shash_export()`/`import()`(`:233`、`:282`)把尾部 `bs + 1` 字节一并导出/导入,`import` 还检查 `len >= bs + 1` 返回 `-EOVERFLOW`。原生 ahash 的 block-only 逻辑在 `crypto_ahash_update()`/`finup()` 中用 `req->sg_head[0]` + `sg_chain()` 把缓冲拼到 `src` 前面实现同样效果(`crypto/ahash.c:482`、`:555`),差别只在于数据源是 sg list,要用 `memcpy_from_sglist()`(`crypto/scatterwalk.c:63`)拷回剩余字节。

### 3.5 状态 export / import

- `crypto_shash_export()`(`crypto/shash.c:233`)/`crypto_ahash_export()`(`crypto/ahash.c:641`,shash 包装时转调前者):block-only 算法先把尾部 `bs + 1` 字节拷到 `out` 末尾;`__crypto_shash_export()`(`:206`)有 `->export` 则调用,否则 `memcpy(desc_ctx → out, statesize - (bs + 1))`。`export_core`/`import_core` 同理但不含部分块。
- `crypto_shash_import()`(`:282`)/`crypto_ahash_import()`(`:678`):`NEED_KEY → -ENOKEY`;block-only 先把尾部拷回 desc/req,长度非法返回 `-EOVERFLOW`;再调 `->import` 或 `memcpy`。

两种合法用法:(a)**续算**:`export` 后 `import` 到另一个 desc/request 继续算;(b)**预计算**:把"吸收了固定前缀后的状态"存起来反复 `import`,HMAC 的 ipad/opad 状态(§3.8)就是靠它把每次 `init` 的开销从"哈希一个块"降到"一次 memcpy"。`ahash_do_req_chain()` 在 fallback 之间切换时也用 `export`/`import` 搬状态(§3.7)。`import` 不校验输入,缓冲必须来自同一算法实例的 `export`。

### 3.6 `ahash_def_finup()` 的回退逻辑

算法没有 `->finup` 时,`crypto_ahash_finup()` 退到 `ahash_def_finup()`(`crypto/ahash.c:618`),把 `finup` 拆成 `update` + `final`,且要兼容异步:

```text
ahash_def_finup(req)                              :618
  ├─ ahash_save_req(req, ahash_def_finup_done1)    :391  保存原 complete/data,换成自己的
  ├─ err = crypto_ahash_update(req)
  │     └─ -EINPROGRESS/-EBUSY → 直接返回;完成时 ahash_def_finup_done1() → ahash_op_done(data, err, ahash_def_finup_finish1)  :50
  │           (-EINPROGRESS → 继续等;否则清 MAY_SLEEP,调 finish)
  └─ ahash_def_finup_finish1(req, err)             :595
        err != 0 → restore 后返回;否则 req->base.complete = ahash_def_finup_done2;err = alg->final(req)
        异步 → 返回;同步 → ahash_restore_req() 后返回
ahash_def_finup_done2()                           :584  -EINPROGRESS → 等待;否则 restore + ahash_request_complete()
```

`ahash_op_done()`(`:50`)是三个续做回调(`ahash_update_done`/`ahash_finup_done`/`ahash_def_finup_done1`)共用的胶水:从 `saved_complete`/`saved_data` 取回调用者的回调,子步骤仍返回 `-EINPROGRESS` 就继续等,否则把最终错误码交给调用者。由于 `crypto_ahash_final()` 是 `nbytes = 0` 的 `finup`,没有 `->finup` 的算法其 `->update` 必须能接受空请求。

### 3.7 `NEED_FALLBACK` 与 `ahash_do_req_chain()`

`ahash_prepare_alg()` 给"不是同时具备 `CRYPTO_ALG_ASYNC` 和 `CRYPTO_ALG_REQ_VIRT`"的算法置 `CRYPTO_ALG_NEED_FALLBACK`(`crypto/ahash.c:899`),`crypto_ahash_init_tfm()` 据此分配一个异步、支持虚拟地址、无 `NO_EXPORT_CORE` 的同名 fallback(`:727`)。`ahash_do_req_chain()`(`:322`)的职责:

1. tfm 支持虚拟地址,或请求本身是 sg list → 直接调 `op`(`:328`)。
2. 否则(虚拟地址请求 + 只收 sg 的 tfm):`statesize > HASH_MAX_STATESIZE`、无 fallback、无 `export_core` 任一成立 → `-ENOSYS`;满足条件时在栈上 `u8 state[HASH_MAX_STATESIZE]`,`export` 当前状态 → 切到 fallback `import` → 执行 `op`(`digest`/`finup` 到此结束;`update` 还要 `export` 回原 tfm `import`,`:349`–`:363`)。`crypto_ahash_setkey()` 会把密钥同步给 fallback(`:310`),`crypto_ahash_exit_tfm()` 释放它(`:711`)。

### 3.8 HMAC 模板:`hmac` 与 `hmac-shash`

`hmac_create()`(`crypto/hmac.c:488`)按 `cryptomgr` 传入的请求类型分流:要 ahash → `hmac_create_ahash()`(`:418`,实例名 `hmac(<alg>)`,`cra_priority = alg->cra_priority + 100`,继承 `CRYPTO_ALG_INHERITED_FLAGS`,强制 `REQ_VIRT`,`reqsize = sizeof(struct ahash_request) + alg->cra_reqsize`,内嵌一个子 ahash 请求);要 shash → `__hmac_create_shash()`(`:168`,实例名 `hmac(<alg>)`、驱动名 `hmac-shash(<driver>)`,`ctxsize = sizeof(struct hmac_ctx) + 2 * statesize`);`hmac-shash` 模板只走后者(`:510`)。两条路都要求底层算法不带密钥(`crypto_*_alg_needs_key()`)且 `digestsize <= blocksize <= statesize`(`:199`–`:200`),因为 ipad/opad 各占 `statesize` 字节而密钥材料最多 `blocksize` 字节。

**密钥归一化(`hmac_setkey()`,`:35`;ahash 版 `hmac_setkey_ahash()`,`:236` 逻辑相同)**:

```text
keylen > bs ?  ipad = digest(key)(ds 字节,直接写进 pads[0])  :  ipad = key
ipad 补零到 bs;opad = ipad
ipad[i] ^= 0x36(HMAC_IPAD_VALUE);opad[i] ^= 0x5c(HMAC_OPAD_VALUE)      include/crypto/hmac.h:5-6
ipad = export(inner: init, update(ipad))     ← 预计算"吸收 ipad 后"的内层状态
opad = export(inner: init, update(opad))     ← 预计算"吸收 opad 后"的外层状态
FIPS 模式下 keylen < 112/8 → -EINVAL(:48、:249)
```

**运算**:`hmac_init()`(`:115`)就是 `hmac_import(pdesc, &tctx->pads[0])`,把 ipad 状态 `import` 进嵌在内层 `shash_desc_ctx(pdesc)` 里的子 desc;`hmac_update()` 透传;`hmac_finup()`(`:130`)= 子 desc `finup(data) → out`,再 `import(opad 状态)`,再 `finup(out, ds, out)` 把内层摘要当最后一段数据原地算出最终 MAC。`hmac_export/import` 直接导出/导入内层 desc(`:82`、`:89`),所以 HMAC 的 `statesize` 等于内层算法的 `statesize`,`descsize = sizeof(struct shash_desc) + 内层 descsize`。ahash 版把嵌套 desc 换成嵌套 `ahash_request`(`ahash_request_ctx(preq)`),`hmac_finup_ahash()`(`:371`)在子请求异步完成时由 `hmac_finup_done()`(`:356`)接着跑外层。

### 3.9 CMAC 与 XCBC:用分组密码构造 MAC

两者都是 `shash` 模板实例,`spawn` 的是 **cipher**(单块加密,`crypto_grab_cipher()`),`digestsize = blocksize`,`descsize = blocksize`(链值 `prev`),并置 `BLOCK_ONLY | FINAL_NONZERO`(`crypto/cmac.c:200`、`crypto/xcbc.c:162`):API 层保证最后一块(1..bs 字节)留给 `finup`。

**CMAC(`crypto/cmac.c`,NIST SP800-38B / RFC 4493)** 子密钥生成在 `crypto_cmac_digest_setkey()`(`:37`):

```text
L  = E_K(0^bs)                       ← 加密全零块
K1 = msb(L) == 0 ? L << 1 : (L << 1) ^ Rb      Rb = 0x87(bs=16)/ 0x1b(bs=8)
K2 = msb(K1) == 0 ? K1 << 1 : (K1 << 1) ^ Rb
consts[0..bs) = K1,consts[bs..2bs) = K2
```

`cmac_create()` 只接受 `cra_blocksize` 为 16 或 8 的 cipher(`:183`),`_const[]`/`consts[]` 用 `__be64` 做大端移位(`:55`–`:85`)。`update()`(`:99`)对每个整块做 `prev = E_K(prev xor M_i)`,`finup()`(`:117`):`prev ^= M_n`,不足一块则 `prev[len] ^= 0x80` 补位,再 `^= (len == bs ? K1 : K2)`,最后 `E_K` 输出。

**XCBC(`crypto/xcbc.c`,RFC 3566)** 固定 `XCBC_BLOCKSIZE = 16`(`:36`):`setkey()`(`:38`)先用用户密钥 K 加密三个常量 `0x0101…`/`0x0202…`/`0x0303…`(`ks[]`,`:18`)得到 K1/K2/K3 存入 `consts`,然后把子 cipher 的密钥**换成 K1**;`update`/`finup` 与 CMAC 同构(`:67`、`:85`),只是子密钥来自 K 而不是 E_K(0),K3 在 MAC 路径中未被使用。XCBC 的 `init_tfm`/`exit_tfm` 走 `cra_init`/`cra_exit`(`:168`)而非 `shash_alg` 回调。

### 3.10 SP800-108 Counter KDF(`crypto/kdf_sp800108.c`)

KDF(key derivation function,密钥派生函数)不是模板,而是两个导出符号,输入是一个已 `crypto_alloc_shash()` 的句柄:

- `crypto_kdf108_setkey(kmd, key, keylen, ikm, ikmlen)`(`:77`):拒绝 IKM(密钥材料须直接放在 `key`),按 SP800-108 §7.2 要求 `keylen >= digestsize`,然后转调 `crypto_shash_setkey()`。用普通摘要做 KDF 时可跳过此步。
- `crypto_kdf108_ctr_generate(kmd, info, info_nvec, dst, dlen)`(`:17`):

```text
counter = 1(大端 32 位,从 1 开始)
while dlen:
  init;update(counter‖info[0]‖…‖info[n-1]);final → h 字节
  dlen < h → 写入临时缓冲后拷贝 dlen 字节并 memzero;否则直接写入 dst
  dst += h;dlen -= h;counter++
出错 → memzero 整个输出缓冲;结束前 shash_desc_zero()
```

调用者需按 SP800-108 把 `Label || 0x00 || Context` 放进 `info`。模块 `module_init` 用 NIST CAVP 的 `hmac(sha256)` 向量做自测(`:126`),FIPS 模式下失败直接 `panic()`。内核内唯一消费者是 keyctl DH:`security/keys/dh.c:67(kdf_alloc)` 按用户给的算法名分配 shash,`:109` 调 `crypto_kdf108_ctr_generate()`,`outbuf_len` 向上取整到 `digestsize` 的倍数。

## 4. 关键代码走读

### 4.1 `crypto/shash.c:110(crypto_shash_finup)` —— shash 的全部数据路径

```c
int crypto_shash_finup(struct shash_desc *desc, const u8 *data, unsigned int len, u8 *out)
{
	nonzero = crypto_shash_final_nonzero(tfm);
	blenp += crypto_shash_descsize(tfm) - 1;   /* 长度字节 */
	bs = crypto_shash_blocksize(tfm);
	buf = blenp - bs;                          /* 部分块缓冲 */
	while ((*blenp + len) >= bs + nonzero) {
		unsigned int nbytes = len - nonzero; const u8 *src = data;
		if (*blenp) {
			memcpy(buf + *blenp, data, bs - *blenp);
			nbytes = bs;
			src = buf;
		}
		err = crypto_shash_alg(tfm)->update(desc, src, nbytes);
		if (err < 0)
			return err;
		data += nbytes - err - *blenp;          /* err = 未处理字节数 */
		len -= nbytes - err - *blenp;
		*blenp = 0;
	}
	if (*blenp || !out) {
		memcpy(buf + *blenp, data, len);
		*blenp += len;
		if (!out)
			return 0;
		data = buf; len = *blenp;
	}
finup:
	return crypto_shash_op_and_zero(crypto_shash_alg(tfm)->finup, desc, data, len, out);
}
```

- `update`/`final`/`finup`/`digest` 四个入口共用这一个函数:`out == NULL` 即 `update`,`data == NULL && len == 0` 即 `final`。非 block-only 算法在此直接 `alg->update()` 或 `goto finup`;block-only 且无缓冲、算法又声明了 `FINUP_MAX` 时也直接 `goto finup`。
- 对 block-only 算法,`alg->update()` 的返回值被解释为"剩余字节数"(`rmd160_update()` 返回 `remain`,`crypto/rmd160.c:267`),循环按 `nbytes - err - blen` 推进,驱动无需自己维护缓冲。
- `nonzero` 让 `FINAL_NONZERO` 算法的最后一块总是留给 `finup`(CMAC/XCBC 要对最后一块做子密钥 XOR 与补位)。
- `crypto_shash_op_and_zero()`(`:98`)在 `finup`/`digest` 返回后立刻清零 desc 上下文,避免密钥相关状态残留。

### 4.2 `crypto/ahash.c:714(crypto_ahash_init_tfm)` 与 `:251(crypto_init_ahash_using_shash)`

```c
static int crypto_init_ahash_using_shash(struct crypto_tfm *tfm)
{
	struct crypto_alg *calg = tfm->__crt_alg;
	struct crypto_ahash *crt = __crypto_ahash_cast(tfm);
	struct crypto_shash **ctx = crypto_tfm_ctx(tfm);
	struct crypto_shash *shash;

	if (!crypto_mod_get(calg))
		return -EAGAIN;
	shash = crypto_create_tfm(calg, &crypto_shash_type);   /* 同一个 alg 再建 shash tfm */
	if (IS_ERR(shash)) { crypto_mod_put(calg); return PTR_ERR(shash); }
	crt->using_shash = true;
	*ctx = shash;
	tfm->exit = crypto_exit_ahash_using_shash;
	crypto_ahash_set_flags(crt, crypto_shash_get_flags(shash) & CRYPTO_TFM_NEED_KEY);
	return 0;
}
```

- `crypto_ahash_init_tfm()`(`:714`)在 `cra_type == &crypto_shash_type` 时直接 `return crypto_init_ahash_using_shash(tfm)`;否则 `crypto_ahash_need_fallback(hash)` 为真时以 `type = CRYPTO_ALG_REQ_VIRT`、`mask = CRYPTO_ALG_ASYNC | CRYPTO_ALG_REQ_VIRT | CRYPTO_AHASH_ALG_NO_EXPORT_CORE` 分配同名 fallback 存入 `tfm->fb`。
- 包装后 `ahash_to_shash(tfm)`(`:157`)从 ctx 取出内层 shash,`crypto_ahash_extsize()` 为 shash 算法返回 `sizeof(struct crypto_shash *)` 正是为了放下这个指针。
- 各数据入口(`init`/`update`/`finup`/`digest`/`export`/`import`/`setkey`)都以 `if (likely(tfm->using_shash))` 开头,把请求转成 `struct shash_desc`(放在 `req->__ctx`)后走 shash 路径,**完全同步,不经过任何 ahash 回调**。
- fallback 的查找条件"异步 + 接受虚拟地址 + 支持 `export_core`"与 `ahash_do_req_chain()` 的三个 `-ENOSYS` 检查一一对应。

### 4.3 `crypto/hmac.c:35(hmac_setkey)` —— ipad/opad 与预计算状态

```c
static int hmac_setkey(struct crypto_shash *parent, const u8 *inkey, unsigned int keylen)
{
	int bs = crypto_shash_blocksize(parent), ds = crypto_shash_digestsize(parent);
	int ss = crypto_shash_statesize(parent);
	struct hmac_ctx *tctx = crypto_shash_ctx(parent);
	u8 *ipad = &tctx->pads[0], *opad = &tctx->pads[ss];
	SHASH_DESC_ON_STACK(shash, tctx->hash);   /* 内层 desc;shash->tfm = tctx->hash */

	if (fips_enabled && (keylen < 112 / 8))
		return -EINVAL;
	if (keylen > bs) {
		err = crypto_shash_digest(shash, inkey, keylen, ipad);  /* 长密钥先摘要 */
		keylen = ds;
	} else
		memcpy(ipad, inkey, keylen);
	memset(ipad + keylen, 0, bs - keylen);
	memcpy(opad, ipad, bs);
	for (i = 0; i < bs; i++) {
		ipad[i] ^= HMAC_IPAD_VALUE;     /* 0x36 */
		opad[i] ^= HMAC_OPAD_VALUE;     /* 0x5c */
	}
	err = crypto_shash_init(shash) ?: crypto_shash_update(shash, ipad, bs) ?:
	      crypto_shash_export(shash, ipad) ?:
	      crypto_shash_init(shash) ?: crypto_shash_update(shash, opad, bs) ?:
	      crypto_shash_export(shash, opad);
	shash_desc_zero(shash);
	return err;
}
```

- `ds <= bs <= ss` 由 `create` 保证(`:199`),所以摘要后的密钥能放进 `ipad`,`ipad/opad` 能放进 `pads`。
- 两次 `export` 把 ipad/opad 吸收后的内层状态各 `ss` 字节存回 `pads`,`hmac_init()` 只需 `import`;`crypto_shash_digest()` 返回时已由 `crypto_shash_op_and_zero()` 清零 desc 上下文,`setkey` 结束前又 `shash_desc_zero(shash)`,不留密钥痕迹。
- `hmac_ctx` 布局:`struct crypto_shash *hash` 后跟 `u8 pads[2 * ss]`(`:23`);`hmac_exit_tfm()` 在 tfm 销毁时释放子 shash(`:161`)。

### 4.4 `crypto/cmac.c:37(crypto_cmac_digest_setkey)` —— 子密钥 K1/K2

```c
static int crypto_cmac_digest_setkey(struct crypto_shash *parent, const u8 *inkey, unsigned int keylen)
{
	struct cmac_tfm_ctx *ctx = crypto_shash_ctx(parent);
	unsigned int bs = crypto_shash_blocksize(parent);
	__be64 *consts = ctx->consts;
	u64 _const[2];                        /* _const[0] 高 64 位,_const[1] 低 64 位 */
	int i, err;                           /* err = crypto_cipher_setkey(child, inkey, keylen);出错即返回 */
	u8 msb_mask, gfmask;

	memset(consts, 0, bs);
	crypto_cipher_encrypt_one(ctx->child, (u8 *)consts, (u8 *)consts);   /* L = E_K(0) */
	switch (bs) {
	case 16:
		gfmask = 0x87;
		_const[0] = be64_to_cpu(consts[1]);
		_const[1] = be64_to_cpu(consts[0]);
		/* 两次 "doubling",依次得到 K1、K2,以大端写回 consts[0..3] */
		for (i = 0; i < 4; i += 2) {
			msb_mask = ((s64)_const[1] >> 63) & gfmask;
			_const[1] = (_const[1] << 1) | (_const[0] >> 63);
			_const[0] = (_const[0] << 1) ^ msb_mask;
			consts[i + 0] = cpu_to_be64(_const[1]);
			consts[i + 1] = cpu_to_be64(_const[0]);
		}
		break;
	/* case 8:gfmask = 0x1B,单字 doubling 得到 K1、K2,此处省略 */
	}
	return 0;
}
```

- `_const[0]` 是 128 位值的高 64 位,`_const[1]` 是低 64 位,`msb_mask` 在移位前捕获最高位,实现 GF(2^128) 上的 "doubling":左移一位,若溢出则异或 `Rb`。
- `cmac_tfm_ctx` 是 `struct crypto_cipher *child` + `__be64 consts[]`(`:32`),`ctxsize = sizeof(struct cmac_tfm_ctx) + 2 * bs`(`:198`);`cmac_init_tfm()`(`:137`)从 `shash_instance_ctx()` 里的 `crypto_cipher_spawn` 取子 cipher。

## 5. 配置与开关

| Kconfig 选项 | 位置 | 作用 |
| ------------ | ---- | ---- |
| `CONFIG_CRYPTO_HASH` | `crypto/Kconfig:92`,`tristate`,无提示 | shash/ahash API 的对外开关:`select CRYPTO_HASH2`、`CRYPTO_ALGAPI`;由 `CRYPTO_HMAC`/`CRYPTO_CMAC`/`CRYPTO_XCBC`/各 `CRYPTO_SHA*` 等 `select` |
| `CONFIG_CRYPTO_HASH2` | `crypto/Kconfig:97` | 内部依赖:`select CRYPTO_ALGAPI2`;`crypto/Makefile:32`–`34` 把 `ahash.o`、`shash.o` 组成 `crypto_hash.o` |
| `CONFIG_CRYPTO_HMAC` | `crypto/Kconfig:880` | `hmac.o`(`crypto/Makefile:75`),注册 `hmac`/`hmac-shash` 模板;IPsec AH/ESP 必需 |
| `CONFIG_CRYPTO_CMAC` | `crypto/Kconfig:872` | `cmac.o`,注册 `cmac` 模板(NIST SP800-38B、RFC 4493);IPsec(`cmac(aes)`)与 TCP-AO 使用 |
| `CONFIG_CRYPTO_XCBC` | `crypto/Kconfig:994` | `xcbc.o`,注册 `xcbc` 模板(RFC 3566);IPsec `xfrm_algo.c` 列出 `xcbc(aes)` |
| `CONFIG_CRYPTO_KDF800108_CTR` | `crypto/Kconfig:1237`,无提示 | `kdf_sp800108.o`(`crypto/Makefile:205`),`select CRYPTO_HMAC`、`CRYPTO_SHA256`(自测向量);由 `KEY_DH_OPERATIONS`(`security/keys/Kconfig:113`)选中 |

运行期控制面:`/proc/crypto` 中 shash/ahash 条目由 `crypto_shash_show()`/`crypto_ahash_show()` 输出 `type`、`async`、`blocksize`、`digestsize`(`crypto/shash.c:347`、`crypto/ahash.c:802`);Netlink 报告用 `CRYPTOCFGA_REPORT_HASH`。调用者通过 `type`/`mask` 控制选择,例如 `crypto_alloc_ahash(name, CRYPTO_ALG_ASYNC, CRYPTO_ALG_ASYNC)` 只要异步实现、`crypto_alloc_ahash(name, 0, CRYPTO_ALG_ASYNC)` 只要同步实现,`CRYPTO_ALG_ALLOCATES_MEMORY` 未置位时保证 `finup` 不分配内存(`include/linux/crypto.h:121` 起的 ahash 约束)。自测由 `CONFIG_CRYPTO_SELFTESTS` 控制(见 [01-crypto-core.md](./01-crypto-core.md) §5)。

## 6. 与其他模块的交互

| 方向 | 交互点 | 说明 |
| ---- | ------ | ---- |
| 核心 API | `crypto_alloc_tfm()`、`crypto_find_alg()`、`crypto_grab_spawn()`、`crypto_register_instance()` | 查找/实例化/注册机制见 [01-crypto-core.md](./01-crypto-core.md);本篇的 `crypto_shash_type`/`crypto_ahash_type` 就是两个 `struct crypto_type` 前端 |
| skcipher | `crypto_grab_cipher()`(CMAC/XCBC/`cbcmac`) | MAC 以单块 cipher 为子算法,见 [01-crypto-core.md](./01-crypto-core.md) 的 `crypto_cipher`;`crypto/essiv.c` 用 shash 派生 IV,见 [03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md) |
| AEAD | `crypto_grab_ahash()`:`authenc`/`authencesn`(`crypto/authenc.c:379`)抓认证用摘要;`ccm`(`crypto/ccm.c:463`)抓 `cbcmac(aes)` —— `cbcmac` 是 `crypto/ccm.c` 用 `shash_register_instance()` 注册的 block-only shash 实例(`:880`),经 ahash 前端包装后使用 | `authenc(hmac(sha256),cbc(aes))` 把本篇的 HMAC 当认证部分,见 [05-crypto-aead.md](./05-crypto-aead.md) |
| 异步包装 | `crypto/cryptd.c` 用 `crypto_grab_shash()` 把同步 shash 变成可睡眠上下文可用的异步 ahash;`crypto/simd.c` | 见 [10-crypto-async.md](./10-crypto-async.md) |
| Kerberos | `crypto/krb5/*` 用 `crypto_shash_*` 实现 RFC 3961/8009 的 KDF 与校验(`crypto/krb5/krb5_api.c:292`) | 见 [11-crypto-krb5.md](./11-crypto-krb5.md) |
| 用户态 | `crypto/algif_hash.c` 用 `crypto_alloc_ahash()` 实现 `AF_ALG` 的 hash 类型;`/proc/crypto`、Netlink | 见 [12-crypto-userspace.md](./12-crypto-userspace.md) |
| 网络 | IPsec AH(`net/ipv4/ah4.c`)、ESP 的 `authenc`/`hmac`、TCP-AO(`net/ipv4/tcp_ao.c` 的 `hmac(sha1)`/`hmac(sha256)`,并把 `cmac(aes)` 作为别名接受) | `net/xfrm/xfrm_algo.c` 列出 `hmac(md5…sha512)`、`xcbc(aes)`、`cmac(aes)`、`hmac(sm3)`;WireGuard 走 `lib/crypto` 的 blake2s/chacha20poly1305,不经本篇 API |
| 安全/完整性 | IMA(`security/integrity/ima/ima_crypto.c`)、EVM(`security/integrity/evm/evm_crypto.c`)用 `crypto_alloc_shash()` | 模块签名与证书验证走非对称 API,见 [06-crypto-asymmetric.md](./06-crypto-asymmetric.md)、[07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md) |
| 文件系统 | ubifs(`fs/ubifs/auth.c` 的 `crypto_shash_tfm_digest()`)、fscrypt 的 key 派生、btrfs/erofs 校验 | 块层内联加密的密钥与 fscrypt 的关系见 [../block/10-block-crypto.md](../block/10-block-crypto.md) |
| 密钥服务 | `security/keys/dh.c` 的 `keyctl_dh_compute` 用 SP800-108 KDF | `KEY_DH_OPERATIONS` 选中 `CRYPTO_KDF800108_CTR` |
| 架构加速 | `arch/x86/crypto/sha*-ni`、`arch/arm64/crypto/sha*-ce`、`arch/s390/crypto/sha*hmac`、`drivers/crypto/*` 的 `ahash_alg` | 以更高 `cra_priority` 注册同名算法,调用者无感 |

## 7. 参考资料

- `Documentation/crypto/api-digest.rst` —— `hash_alg_common`、`ahash_alg`/`shash_alg` 回调契约、`ahash_request_*`、`crypto_shash_*` API 说明
- `Documentation/crypto/architecture.rst` —— 同步/异步 API 的关系、scatterlist 约束
- `Documentation/crypto/api-samples.rst` —— shash/ahash 使用示例
- `Documentation/crypto/devel-algos.rst` —— 注册 shash/ahash 算法的检查清单
- `Documentation/crypto/userspace-if.rst` —— AF_ALG hash 接口(12 篇)
- `Documentation/crypto/krb5.rst` —— Kerberos 对摘要/KDF 的使用(11 篇)
- NIST SP 800-108(Counter Mode KDF)、FIPS 198-1 / RFC 2104(HMAC)、NIST SP 800-38B / RFC 4493(CMAC)、RFC 3566(XCBC)
- 本系列文档:[00-crypto-overview.md](./00-crypto-overview.md)、[01-crypto-core.md](./01-crypto-core.md)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)、[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)、[05-crypto-aead.md](./05-crypto-aead.md)、[06-crypto-asymmetric.md](./06-crypto-asymmetric.md)、[07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md)、[08-crypto-rng.md](./08-crypto-rng.md)、[09-crypto-acomp.md](./09-crypto-acomp.md)、[10-crypto-async.md](./10-crypto-async.md)、[11-crypto-krb5.md](./11-crypto-krb5.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)
- 相关文档:[../block/10-block-crypto.md](../block/10-block-crypto.md)(内联加密)、[../net/00-net-overview.md](../net/00-net-overview.md)(网络协议栈总览;IPsec/TLS 对摘要 API 的使用)
