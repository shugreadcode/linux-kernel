# 05 AEAD 认证加密

> **对应源码**:`crypto/aead.c`、`crypto/gcm.c`、`crypto/ccm.c`、`crypto/chacha20poly1305.c`、`crypto/aegis128-core.c`、`crypto/authenc.c`、`crypto/authencesn.c`、`crypto/krb5enc.c`、`crypto/geniv.c`、`crypto/seqiv.c`、`crypto/echainiv.c`、`include/crypto/aead.h`、`include/crypto/internal/aead.h`、`include/crypto/internal/geniv.h`、`include/crypto/gcm.h`、`include/crypto/authenc.h`
> **内核版本**:v7.3.9

## 1. 概述

AEAD(Authenticated Encryption with Associated Data,带关联数据的认证加密)把"加密"和"认证"合成一次调用:输入明文与关联数据(associated data,只认证不加密的元数据,下称 AAD),输出"密文 ‖ 认证标签(tag)";解密时只有标签校验通过才返回明文,否则返回 `-EBADMSG`。与手工拼 "先 `cbc(aes)` 再 `hmac(sha256)`" 相比,AEAD 的标签同时覆盖 AAD 与密文,调用者不必自己拼接两次请求,也不容易漏掉认证。

在内核中,AEAD 是 Crypto API 的一等类型(`CRYPTO_ALG_TYPE_AEAD` = 0x03,`include/linux/crypto.h:26`),类型化入口是 `crypto_alloc_aead()` / `crypto_alloc_sync_aead()` 和 `crypto_aead_*` 内联 API(`include/crypto/aead.h`),公共实现只有 `crypto/aead.c`(313 行);具体算法分三类:

| 类别 | 代表名字 | 组装方式 | 详见 |
| ---- | -------- | -------- | ---- |
| 原生 AEAD | `gcm(aes)`、`ccm(aes)`、`rfc7539(chacha20,poly1305)`、`aegis128` | 自己就是 `struct aead_alg`,内部 spawn 底层 skcipher/ahash,或直接用 `lib/crypto` 原语 | §4.2–§4.5 |
| 组合模板 | `authenc(hmac(sha256),cbc(aes))`、`authencesn(...)`、`krb5enc(...)` | 模板 `create()` 抓取 ahash + skcipher,拼成一个 AEAD 实例 | §4.6 |
| IV 生成模板 | `seqiv(...)`、`echainiv(...)` | 包一层子 AEAD,把序列号变成 IV,再委托给子算法 | §4.7 |

```mermaid
flowchart TD
    U["调用者:IPsec ESP、TLS、dm-crypt、AF_ALG"]
    A["类型化 API:include/crypto/aead.h + crypto/aead.c<br/>alloc / setkey / setauthsize / encrypt / decrypt"]
    T1["原生 AEAD:gcm.c、ccm.c、chacha20poly1305.c、aegis128-core.c"]
    T2["组合模板:authenc.c、authencesn.c、krb5enc.c"]
    T3["IV 模板:geniv.c + seqiv.c / echainiv.c"]
    S["底层:skcipher(ctr/cbc/chacha20)、ahash(hmac/cbcmac)、<br/>lib:ghash、poly1305、aes"]
    U --> A
    A --> T1 --> S
    A --> T2 --> S
    A --> T3 --> T1
```

**API 的核心约定**(`include/crypto/aead.h:17` 起的 DOC 注释):`src` 必须是 `AAD ‖ 明文`(加密)或 `AAD ‖ 密文 ‖ tag`(解密);`dst` 布局相同,但加密时明文后面要**预留** `authsize` 字节放 tag,解密时 tag 被消费掉而不写出;即使 out-of-place,`dst` 也必须为 AAD 预留空间(内核不会替调用者写 AAD);in-place 用同一个 scatterlist 即可;被使用的 scatterlist 段内不允许零长度元素。

**一个容易踩的 quirk**:`rfc4106`、`rfc4309`、`rfc4543`、`rfc7539esp` 这四个 IPsec 变体要求 **AAD 的最后 `ivsize` 字节再放一份 IV 副本**(除了 `aead_request_set_crypt()` 传的那份)。两份必须一致,不同实现对不一致时的行为未定义。这个 quirk 由 `seqiv()` 之类的 IV 模板自动满足,手写调用者必须遵守。

## 2. 关键数据结构

### 2.1 `struct aead_request` —— 一次操作的完整描述

`include/crypto/aead.h:90`:

```c
struct aead_request {
	struct crypto_async_request base;   /* 完成回调、data、tfm、flags */

	unsigned int assoclen;               /* AAD 长度(字节) */
	unsigned int cryptlen;               /* 加密:明文长度;解密:密文+tag 长度 */

	u8 *iv;                              /* IV,长度 = crypto_aead_ivsize() */

	struct scatterlist *src;             /* 输入:AAD ‖ 明文/密文(+tag) */
	struct scatterlist *dst;             /* 输出:AAD ‖ 密文(+tag)/明文 */

	void *__ctx[] CRYPTO_MINALIGN_ATTR;  /* 实现的私有请求上下文 */
};
```

| 字段 | 谁设置 | 语义要点 |
| ---- | ------ | -------- |
| `base` | `aead_request_set_callback()`(`include/crypto/aead.h:565`) | `complete` 在完成时被调用;`flags` 可带 `CRYPTO_TFM_REQ_MAY_SLEEP`/`MAY_BACKLOG`;`tfm` 由 `aead_request_set_tfm()`(`:495`)填 |
| `assoclen` | `aead_request_set_ad()`(`:624`) | 只认证不加密的长度;IPsec 变体要求把末尾 IV 副本计入 |
| `cryptlen` | `aead_request_set_crypt()`(`:605`) | **不含 AAD**;解密时含 tag,`crypto_aead_decrypt()` 会检查 `cryptlen >= authsize`(`crypto/aead.c:102`) |
| `iv`、`src`/`dst` | 同上 | IV 长度 = `crypto_aead_ivsize()`(`seqiv`/`echainiv` 会改写它);布局见 §1,`src == dst` 即 in-place |
| `__ctx[]` | 分配时确定 | 大小 = `crypto_aead_reqsize(tfm)`,用 `aead_request_ctx()`(`include/crypto/internal/aead.h:68`)取用 |

### 2.2 `struct aead_alg` —— 算法描述

`include/crypto/aead.h:139`:`setkey`、`setauthsize`、`encrypt`、`decrypt`、`init`、`exit` 六个回调,加 `ivsize`、`maxauthsize`、`chunksize` 和内嵌的 `struct crypto_alg base`。除 `ivsize` 外全部必填;`init` 在 tfm 创建时调用一次(可放软件 fallback),`exit` 与之配对。

### 2.3 `struct crypto_aead` / `struct crypto_sync_aead` —— tfm 句柄

`struct crypto_aead`(`include/crypto/aead.h:155`)只有三个字段:`authsize`(当前生效的 tag 长度)、`reqsize`(`__ctx` 需要的额外字节数)和 `base`;`struct crypto_sync_aead`(`:162`)是它的薄包装,只用于类型检查。

- `authsize` 初值是 `alg->maxauthsize`(`crypto/aead.c:125`),`crypto_aead_setauthsize()` 成功后才改写;`crypto_aead_authsize()`(`include/crypto/aead.h:285`)返回的就是这个**当前值**,而 `crypto_aead_maxauthsize()`(`:300`)返回算法上限——头文件注释把前者写成 "maximum",读代码时不要被误导。
- `reqsize` 由各实现在 `init` 中用 `crypto_aead_set_reqsize()`(`include/crypto/internal/aead.h:120`)公布,`aead_request_alloc()`(`include/crypto/aead.h:518`)按 `sizeof(*req) + reqsize` 分配。
- `crypto_sync_aead` 只是一个强类型包装:`crypto_alloc_sync_aead()`(`crypto/aead.c:205`)强制 `mask |= CRYPTO_ALG_ASYNC`,即**只选非异步实现**,并要求 `reqsize <= MAX_SYNC_AEAD_REQSIZE`(384,`include/crypto/aead.h:166`),这样 `SYNC_AEAD_REQUEST_ON_STACK` 才能安全地在栈上放请求。

> 注:v7.3.9 中**没有** `AEAD_REQUEST_ON_STACK`,只有 `SYNC_AEAD_REQUEST_ON_STACK`(`include/crypto/aead.h:168`)。后者在栈上声明 `struct aead_request + 384` 字节并直接把 `base.tfm` 指向 `crypto_sync_aead_tfm(_tfm)`;因为同步实现保证返回前完成,请求对象不会被异步引用。

### 2.4 `struct aead_instance` / `struct crypto_aead_spawn` —— 实例与抓取

`include/crypto/internal/aead.h:18`:

```c
struct aead_instance {
	void (*free)(struct aead_instance *inst);
	union {
		struct { char head[offsetof(struct aead_alg, base)];
			 struct crypto_instance base; } s;
		struct aead_alg alg;
	};
};
```

这个 union 让同一块内存既能当 `struct aead_instance`(含 `free` 和 `aead_alg`)又能当 `struct crypto_instance`:`aead_crypto_instance()` 就是 `container_of(&inst->alg.base, struct crypto_instance, alg)`(`:47`),反向是 `aead_instance()`(`:53`)。实例的私有上下文紧跟其后,用 `aead_instance_ctx()`(`:63`,即 `crypto_instance_ctx()`)取。所有模板都按 `kzalloc(sizeof(*inst) + sizeof(*ctx))` 分配——v7.3.9 中**没有** `aead_alloc_instance()` 这样的辅助函数。

`struct crypto_aead_spawn`(`:29`)只是 `struct crypto_spawn` 的薄包装,配套接口:

| 接口 | 位置 | 作用 |
| ---- | ---- | ---- |
| `crypto_grab_aead(spawn, inst, name, type, mask)` | `crypto/aead.c:190` | 把 `spawn->base.frontend` 设为 `crypto_aead_type`,再 `crypto_grab_spawn()` |
| `crypto_spawn_aead(spawn)` | `include/crypto/internal/aead.h:114` | 从 spawn 生成子 `struct crypto_aead`(`crypto_spawn_tfm2`) |
| `crypto_spawn_aead_alg(spawn)` | `:108` | 取底层 `struct aead_alg`,用于读 `ivsize`/`maxauthsize` 做校验 |
| `crypto_drop_aead(spawn)` | `:103` | 实例销毁时释放引用 |

## 3. 核心流程

### 3.1 一次 AEAD 操作的生命周期

```text
crypto_alloc_aead("gcm(aes)", 0, 0)          crypto/aead.c:199
  └─ crypto_alloc_tfm() → crypto_aead_type.init_tfm = crypto_aead_init_tfm
       ├─ 置 CRYPTO_TFM_NEED_KEY、reqsize = alg->cra_reqsize、authsize = maxauthsize
       └─ alg->init(tfm)                      如 gcm 的 crypto_gcm_init_tfm(抓 ctr 子算法)
crypto_aead_setkey(tfm, key, keylen)          crypto/aead.c:44   成功后清 NEED_KEY
crypto_aead_setauthsize(tfm, authsize)        crypto/aead.c:65
aead_request_alloc() / SYNC_AEAD_REQUEST_ON_STACK
aead_request_set_crypt(req, src, dst, cryptlen, iv);aead_request_set_ad(req, assoclen)
crypto_aead_encrypt(req) / crypto_aead_decrypt(req)   crypto/aead.c:84 / :95
  └─ 同步:返回 0 / -EBADMSG / 其他负值;异步:返回 -EINPROGRESS 或 -EBUSY,完成时 complete()
```

`crypto_aead_setkey()` 还会处理未对齐的 key:`(unsigned long)key & alignmask` 非零时先 `kmalloc` 对齐缓冲再调用算法(`setkey_unaligned`,`crypto/aead.c:24`),失败时置 `CRYPTO_TFM_NEED_KEY`,之后 encrypt/decrypt 返回 `-ENOKEY`。

### 3.2 authsize 的默认值与约束

`crypto_aead_setauthsize()`(`crypto/aead.c:65`)的规则:

```c
	if ((!authsize && crypto_aead_maxauthsize(tfm)) ||
	    authsize > crypto_aead_maxauthsize(tfm))
		return -EINVAL;
	/* alg->setauthsize() 可进一步限制;两步都成功后才写 tfm->authsize */
	tfm->authsize = authsize;
```

即:先拒绝"0 但算法支持非 0"和"超过 maxauthsize",再让算法自己的 `setauthsize` 做进一步限制,**成功后才**写 `tfm->authsize`。各实现的取值范围:

| 算法 | maxauthsize | 默认 | 允许的 authsize | 依据 |
| ---- | ----------- | ---- | --------------- | ---- |
| `gcm(aes)` | 16 | 16 | 4、8、12、13、14、15、16 | `crypto/gcm.c:119` → `crypto_gcm_check_authsize()`(`include/crypto/gcm.h:13`) |
| `rfc4106(gcm(aes))` | 16 | 16 | 8、12、16 | `crypto/gcm.c:457` → `crypto_rfc4106_check_authsize()`(`include/crypto/gcm.h:34`) |
| `rfc4543(gcm(aes))` | 16 | 16 | 仅 16 | `crypto/gcm.c:665` |
| `ccm(aes)` | 16 | 16 | 4、6、8、10、12、14、16 | `crypto/ccm.c:105` |
| `rfc4309(ccm(aes))` | 16 | 16 | 8、12、16 | `crypto/ccm.c:581` |
| `rfc7539`/`rfc7539esp` | 16 | 16 | 仅 16 | `crypto/chacha20poly1305.c:320` |
| `aegis128` | 16 | 16 | 8–16 | `crypto/aegis128-core.c:376` |
| `authenc(hmac,skcipher)` | `digestsize` | `digestsize` | 0–`digestsize`(无 `setauthsize` 回调) | `crypto/authenc.c:359` |
| `authencesn(hmac,skcipher)` | `digestsize` | `digestsize` | 0 或 4–`digestsize` | `crypto/authencesn.c:47` |
| `krb5enc(hmac,skcipher)` | `digestsize` | `digestsize` | 0–`digestsize`(无 `setauthsize` 回调) | `crypto/krb5enc.c:410` |

### 3.3 数据布局与 AAD 规则

```text
加密:  src = AAD[assoclen] ‖ 明文[cryptlen]
       dst = AAD[assoclen] ‖ 密文[cryptlen] ‖ tag[authsize]
解密:  src = AAD[assoclen] ‖ 密文[cryptlen-authsize] ‖ tag[authsize]
       dst = AAD[assoclen] ‖ 明文[cryptlen-authsize]      (tag 不写出)
```

- `dst` 的 AAD 段**必须存在**(哪怕 out-of-place 内核也不会写它),这样 in-place/out-of-place 的处理一致;允许 `dst` 的 AAD 与 `src` 的 AAD 指向同一块内存。
- 被使用的 scatterlist 段内不能有零长度元素;没有 AAD 时第一个元素必须直接指向明文/密文。
- 校验失败返回 `-EBADMSG`。**AEGIS-128 在验签失败后会主动擦除 `dst`**(`crypto/aegis128-core.c:429`),这是它与其它实现的一个行为差异;GCM/CCM/ChaCha20-Poly1305 与 `krb5enc` 是先解密后验签,失败时明文已落在 `dst` 里,调用者必须丢弃;`authenc`/`authencesn` 则先验签后解密,失败时不动 `dst`。

### 3.4 同步/异步与错误码

| 返回值 | 含义 | 谁产生 |
| ------ | ---- | ------ |
| `0` | 已完成(同步实现,或异步完成时的 err) | 实现 |
| `-EINPROGRESS` | 已提交,等待 `complete()` | 异步实现 |
| `-EBUSY` | 队列满,请求进入 backlog | 异步实现 |
| `-EBADMSG` | 认证失败(解密) | 实现的 tag 比较 |
| `-ENOKEY` | 尚未 setkey 或 setkey 失败 | `crypto/aead.c:88`、`:99` |
| `-EINVAL` | 参数非法(如解密时 `cryptlen < authsize`) | `crypto/aead.c:102` 及各实现的 IV/assoclen 检查 |

实现内部完成时统一用 `aead_request_complete()`(`include/crypto/internal/aead.h:83`);`-EINPROGRESS`/`-EBUSY` 不应作为完成码,组合模板会自己过滤(如 `authenc_request_complete()`,`crypto/authenc.c:38`)。

### 3.5 注册与实例化

```text
算法提供者                                  模板实例化(cryptomgr 触发)
crypto_register_aead(alg)                   tmpl->create(tmpl, tb)
  crypto/aead.c:248                           如 crypto_gcm_create / crypto_authenc_create
  └ aead_prepare_alg(alg)  crypto/aead.c:230    ├ crypto_check_attr_type(..., CRYPTO_ALG_TYPE_AEAD, &mask)
      ├ max3(maxauthsize, ivsize, chunksize)     ├ kzalloc(sizeof(*inst) + sizeof(*ctx))
      │   > PAGE_SIZE/8 → -EINVAL                ├ crypto_grab_aead / ahash / skcipher
      ├ chunksize 为 0 则取 cra_blocksize        ├ 校验底层算法(ivsize/blocksize/名字前缀)
      └ 设 cra_type 与 CRYPTO_ALG_TYPE_AEAD      └ aead_register_instance(tmpl, inst)  crypto/aead.c:296
seqiv/echainiv 的 create() 也走这里                └ crypto_register_instance()  crypto/algapi.c:664(01 篇)
```

`aead_prepare_alg()`(`crypto/aead.c:230`)是两类注册共用的校验/规范化函数;`crypto_register_aead()` 只是它的薄包装。实例路径多一层 `crypto_register_instance()`,它负责挂 `crypto_alg_list`、把 spawn 回指实例、继承 `CRYPTO_ALG_FIPS_INTERNAL` 并触发自测。

## 4. 关键代码走读

### 4.1 `crypto/aead.c`:API 层的关键函数

`crypto/aead_init_tfm()`(`crypto/aead.c:117`):

```c
	crypto_aead_set_flags(aead, CRYPTO_TFM_NEED_KEY);
	crypto_aead_set_reqsize(aead, crypto_tfm_alg_reqsize(tfm));

	aead->authsize = alg->maxauthsize;

	if (alg->exit)
		aead->base.exit = crypto_aead_exit_tfm;

	if (alg->init)
		return alg->init(aead);
```

- 分配即 `NEED_KEY`,强制调用者先 `setkey`;
- `authsize` 默认取 `maxauthsize`,所以"不调 setauthsize"等于用最大 tag;
- `alg->init` 在这里调用,`crypto_gcm_init_tfm`、`crypto_ccm_init_tfm` 等都在这一步抓取子算法并公布 `reqsize`。

`crypto_aead_decrypt()`(`crypto/aead.c:95`)比 encrypt 多一条检查:`req->cryptlen < crypto_aead_authsize(aead)` 直接 `-EINVAL`,避免实现拿到一个连 tag 都装不下的请求。

### 4.2 GCM:GHASH 与 tag 的生成/校验

**密钥与 H 的推导**。`crypto_gcm_setkey()`(`crypto/gcm.c:69`)先把 key 交给 `ctr(aes)` 子算法,再用同一密钥加密一个全零块得到 GHASH 的 H:

```c
	err = crypto_skcipher_setkey(ctr, key, keylen);   /* 同一把 key 交给 ctr(aes) */
	/* ... */
	data = kzalloc(sizeof(*data) + crypto_skcipher_reqsize(ctr), GFP_KERNEL);
	/* sg_init_one(data->sg, data->h, sizeof(data->h));IV 全零,加密 16 字节零块 */
	err = crypto_wait_req(crypto_skcipher_encrypt(&data->req), &data->wait);
	/* ... */
	ghash_preparekey(&ctx->ghash, data->h);           /* H = E_K(0^128) */
```

`data` 由 `kzalloc` 得到,所以 IV 是全零,H = E_K(0^128),最后 `ghash_preparekey()`(`include/crypto/gf128hash.h:112`,实现于 `lib/crypto/gf128hash.c`)把它整理成平台相关的表示(x86/arm64 会预计算 H 的幂)。

**J0 与"tag 占位块"技巧**。`crypto_gcm_init_common()`(`crypto/gcm.c:125`)把 12 字节 IV 与大端计数器 1 拼成 16 字节 J0,并在 `pctx->src[0]` 放一个 16 字节的 `auth_tag` 缓冲:

```c
	memset(pctx->auth_tag, 0, sizeof(pctx->auth_tag));
	memcpy(pctx->iv, req->iv, GCM_AES_IV_SIZE);
	memcpy(pctx->iv + GCM_AES_IV_SIZE, &counter, 4);   /* counter = cpu_to_be32(1) */

	sg_init_table(pctx->src, 3);
	sg_set_buf(pctx->src, pctx->auth_tag, sizeof(pctx->auth_tag));
	sg = scatterwalk_ffwd(pctx->src + 1, req->src, req->assoclen);
	/* ... sg_chain() 把 req->src 接到占位块之后 ... */
```

随后 `crypto_gcm_init_crypt()`(`:150`)把 `cryptlen + 16` 字节交给 CTR(v7.3.9 中**没有** `gcm_request_walk()`,请求的切分完全交给底层 skcipher 的 walk):第一个 16 字节块(全零的 tag 占位)用 J0 加密,结果就是 E_K(J0)——正好是 GCM 的 tag 掩码;真正的数据从 J0+1 开始,符合 GCM 规范里"消息计数器从 2 开始"的要求。GHASH 输入则用 `sg_next()` 跳过这个占位块。

**GHASH 与 tag**。`gcm_hash()`(`crypto/gcm.c:190`)严格按规范组织输入:AAD(补零到 16 字节边界)‖ 密文(补零)‖ 长度块(两个大端 64 位比特长度),最后 `ghash_final()`:

```c
	__be64 lengths[2] = {
		cpu_to_be64(8 * (u64)req->assoclen),
		cpu_to_be64(8 * (u64)datalen),
	};
	/* ... */
	ghash_update_sg_and_pad(&ghash, req->src, req->assoclen);
	ghash_update_sg_and_pad(&ghash, ctext, datalen);
	ghash_update(&ghash, (const u8 *)lengths, sizeof(lengths));
	ghash_final(&ghash, out);
```

`gcm_add_auth_tag()`(`:215`)做 `auth_tag ^= iauth_tag` 后把前 `authsize` 字节写到 `dst` 的 `assoclen + cryptlen` 处;`crypto_gcm_verify()`(`:254`)用 `crypto_memneq()` 做常量时间比较,不一致返回 `-EBADMSG`。`crypto_gcm_encrypt()`(`:241`)写成 `crypto_skcipher_encrypt(skreq) ?: gcm_add_auth_tag(req)`,同一份代码兼容同步(返回 0 立即算 tag)与异步(回调 `gcm_encrypt_done` 里算 tag)。

**实例化约束**(`crypto_gcm_create_common()`,`crypto/gcm.c:333`):子算法必须是 `ctr(` 开头、`ivsize == 16`、`cra_blocksize == 1`;实例 `ivsize = GCM_AES_IV_SIZE`(12)、`maxauthsize = 16`、`chunksize` 继承 CTR。`gcm_base` 模板(`:413`)只接受 `ghash`/`ghash-lib` 作为第二个参数,注释明确说现在总是用最快的 GHASH 实现。

**IPsec 变体**:
- `rfc4106`(`crypto/gcm.c:575`):`ivsize = 8`,key 的最后 4 字节是 salt,`crypto_rfc4106_crypt()`(`:470`)把它和 8 字节 IV 拼成 12 字节 nonce;`assoclen` 必须是 16 或 20(`crypto_ipsec_check_assoclen()`,`include/crypto/gcm.h:51`),其中末尾 8 字节是 IV 副本,包装层把 AAD 截成 `assoclen - 8` 交给子算法。
- `rfc4543`(`crypto/gcm.c:761`):GMAC,`crypto_rfc4543_crypt()`(`:676`)加密时把 `cryptlen` 设为 0、把整个明文并入 AAD,解密时只把 tag 当密文——数据只被认证不被加密。

### 4.3 CCM:CBC-MAC 与 CTR 加密

CCM 实例抓两个子算法:`cbcmac(<cipher>)`(ahash)和 `ctr(<cipher>)`(skcipher),`crypto_ccm_create_common()`(`crypto/ccm.c:442`)要求两者名字里的分组密码一致。

`format_input()`(`crypto/ccm.c:124`)按 RFC 3610 构造 16 字节 B0:`iv[0]` 是 L' = L-1(取值 1–7,`crypto_ccm_check_iv()` 在 `:238` 校验),随后设置 Adata 位和 `(m-2)/2` 的 tag 长度字段,再用 `set_msg_len()` 把消息长度写进最后 L 字节。`format_adata()`(`:146`)在 AAD 长度 < 65280 时写 2 字节长度,否则写 `0xfffe` + 4 字节长度。

`crypto_ccm_auth()`(`crypto/ccm.c:165`)把 `B0 ‖ adata长度 ‖ AAD ‖ 补零 ‖ 明文` 交给 cbcmac,得到 16 字节 CBC-MAC:

```c
	sg_init_table(sg, 3);
	sg_set_buf(&sg[0], odata, 16);          /* B0 */

	if (assoclen) {
		ilen = format_adata(idata, assoclen);
		sg_set_buf(&sg[1], idata, ilen);
		sg_chain(sg, 3, req->src);           /* 接上 AAD 与明文 */
	} else {
		ilen = 0;
		sg_chain(sg, 2, req->src);
	}
	/* crypto_ahash_init/update/finup,输出 odata */
```

`crypto_ccm_init_crypt()`(`:247`)先把 IV 的计数字段清零(`memset(iv + 15 - iv[0], 0, iv[0] + 1)`,得到计数器 0 的 A0),再在 `pctx->src[0]` 放 16 字节的 tag 缓冲——和 GCM 同一个技巧:CTR 的第一个块用 A0 加密 CBC-MAC,结果就是 `T = CBC-MAC ⊕ E_K(A0)`,数据从计数器 1 开始。

`crypto_ccm_encrypt()`(`:282`)顺序是:算 CBC-MAC → CTR 加密 tag‖明文 → 把加密后的 tag 拷到 `dst` 尾部。`crypto_ccm_decrypt()`(`:341`)顺序相反:先把收到的 tag 放进 `pctx->src[0]`,CTR 解密(得到候选 CBC-MAC),再对明文重算 CBC-MAC,`crypto_memneq()` 不一致则 `-EBADMSG`。

`rfc4309` 变体(`crypto/ccm.c:700`)把 `ivsize` 降到 8,key 末尾 3 字节是 salt,`iv[0] = 3`(即 L' = 3、L = 4),同样要求 `assoclen` 为 16 或 20 并剥离末尾 8 字节 IV 副本。

### 4.4 ChaCha20-Poly1305:用流密码构造 AEAD

`chachapoly_create()`(`crypto/chacha20poly1305.c:371`)只抓一个 `chacha20` skcipher,Poly1305 直接用 `lib/crypto` 的 `poly1305_init/update/final()`(`include/crypto/poly1305.h`);模板第二个参数只做兼容性检查(必须是 `poly1305` 或 `poly1305-generic`)。两个实例化的差别只在 IV 长度:`rfc7539` 用 12 字节 nonce(`rfc7539_create`,`:452`),`rfc7539esp` 用 8 字节(`rfc7539esp_create`,`:457`),`saltlen = CHACHAPOLY_IV_SIZE - ivsize`,即 0 和 4。

`chacha_iv()`(`:70`)把 16 字节 ChaCha IV 拼成 `小端 ICB ‖ salt ‖ nonce`。`poly_genkey()`(`:202`)先用计数器 0 加密 32 个零字节得到 Poly1305 一次性密钥(流密码下 decrypt 与 encrypt 等价),对 `rfc7539esp` 还要把末尾 8 字节 IV 副本从 AAD 里剥掉:

```c
	rctx->assoclen = req->assoclen;

	if (crypto_aead_ivsize(tfm) == 8) {       /* rfc7539esp:IV 副本不算 AAD */
		if (rctx->assoclen < 8)
			return -EINVAL;
		rctx->assoclen -= 8;
	}

	memset(rctx->key, 0, sizeof(rctx->key));
	sg_init_one(creq->src, rctx->key, sizeof(rctx->key));
	chacha_iv(creq->iv, req, 0);              /* ICB = 0 */
	/* ... crypto_skcipher_decrypt(&creq->req) 得到 32 字节 Poly1305 key ... */
```

`poly_hash()`(`:130`)按 RFC 8439 组织输入:AAD(补零到 16)‖ 密文(补零到 16)‖ 两个小端 64 位长度;加密时它哈希 `req->dst`(密文已经生成),解密时哈希 `req->src`。两条调用链:

```text
加密: chachapoly_encrypt :272 → chacha_encrypt :241(ICB=1)→ poly_genkey :202 → poly_hash :130(写 tag)
解密: chachapoly_decrypt :287 → poly_genkey :202 → poly_hash :130 → chacha_decrypt :99 → poly_verify_tag :81
```

`chachapoly_setkey()`(`:303`)要求 `keylen == saltlen + CHACHA_KEY_SIZE`,即 `rfc7539` 为 32 字节、`rfc7539esp` 为 36 字节;`setauthsize()` 只接受 16。

### 4.5 AEGIS-128:基于 AES 的状态机

AEGIS-128 用 5 个 128 位寄存器维护状态(`struct aegis_state`,`crypto/aegis128-core.c:31`),每处理一个 16 字节块做一次状态更新:

```c
static void crypto_aegis128_update(struct aegis_state *state)
{
	union aegis_block tmp;
	unsigned int i;

	tmp = state->blocks[AEGIS128_STATE_BLOCKS - 1];
	for (i = AEGIS128_STATE_BLOCKS - 1; i > 0; i--)
		crypto_aegis_aesenc(&state->blocks[i], &state->blocks[i - 1],
				    &state->blocks[i]);
	crypto_aegis_aesenc(&state->blocks[0], &tmp, &state->blocks[0]);
}
```

即 `S'[i] = AES(S[i-1]) ⊕ S[i]`(i = 4..1),`S'[0] = AES(S[4]) ⊕ S[0]`;`crypto_aegis128_update_a()`(`:73`)在此基础上把消息块异或进 `S[0]`。`crypto_aegis128_init()`(`:98`)用 key、IV 和两个常量初始化 5 个寄存器,再做 5 轮 `update_a(key)` + `update_a(key ⊕ iv)`。

加密块(`crypto_aegis128_encrypt_chunk`,`:153`):

```c
		tmp = state->blocks[2];
		crypto_aegis_block_and(&tmp, &state->blocks[3]);
		crypto_aegis_block_xor(&tmp, &state->blocks[4]);
		crypto_aegis_block_xor(&tmp, &state->blocks[1]);
		crypto_aegis_block_xor(&tmp, src_blk);      /* Ci = (S2&S3)^S4^S1^Pi */

		crypto_aegis128_update_a(state, src_blk, false);   /* 用明文更新状态 */
```

解密块(`crypto/aegis128_decrypt_chunk`,`:214`)公式相同,但用**密文**更新状态。`crypto_aegis128_final()`(`:342`)把 `(assocbits, cryptbits) ⊕ S[3]` 再更新 7 轮,最后把 5 个寄存器全部异或进调用者传入的 `tag_xor`——这个"异或进已有值"的设计让解密校验只需 `crypto_memneq(tag, zeros, authsize)`(`:408` 的 decrypt 路径)。

`crypto_aegis128_encrypt_generic()`(`:386`)的骨架是:`skcipher_walk_aead_encrypt()` 初始化 walk(从 `assoclen` 开始,`crypto/skcipher.c:349`)→ `init` → `process_ad` → `process_crypt` → `final` → 把 tag 拷到 `dst` 尾部。解密(`crypto_aegis128_decrypt_generic`,`:408`)在 `crypto_memneq()` 失败时会重跑一次 `skcipher_walk_aead_decrypt()` 并用 `crypto_aegis128_wipe_chunk()`(`:147`)把已写入 `dst` 的明文擦掉,再 `memzero_explicit(&tag)` 后返回 `-EBADMSG`——这是 AEGIS 规范的要求,也是它与 GCM/CCM/ChaCha20-Poly1305 的一个行为差异。

算法以 `aead_alg` 形式直接注册(`crypto_aegis128_alg_generic`,`:504`),`ivsize = 16`、`maxauthsize = 16`、`chunksize = 16`、key 固定 16 字节;arm/arm64 另注册优先级更高的 `aegis128-simd`(`:522`),运行时用 `aegis128_do_simd()` 决定走 NEON 还是通用实现。

### 4.6 `authenc` / `authencesn` / `krb5enc`:用 ahash + skcipher 组合 AEAD

三者的共同骨架:实例抓一个 ahash(认证)和一个 skcipher(加密),`cra_priority = enc->priority * 10 + auth->priority`,`maxauthsize = auth->digestsize`,`ivsize`/`chunksize` 继承 skcipher;`reqsize = sizeof(request_ctx) + 2 * digestsize + max(ahash_reqsize + sizeof(ahash_request), skcipher_reqsize + sizeof(skcipher_request))`,多出来的 `2 * digestsize` 是 `reqoff`,用来放"计算出的 hash"和"收到的 hash"。

**密钥格式**。`crypto_authenc_extractkeys()`(`crypto/authenc.c:44`)解析 `rtattr ‖ __be32 enckeylen ‖ authkey ‖ enckey`:

```c
	param = RTA_DATA(rta);
	keys->enckeylen = be32_to_cpu(param->enckeylen);
	key += rta->rta_len;
	keylen -= rta->rta_len;
	if (keylen < keys->enckeylen)
		return -EINVAL;

	keys->authkeylen = keylen - keys->enckeylen;
	keys->authkey = key;
	keys->enckey = key + keys->authkeylen;
```

IPsec 在 `esp_init_authenc()`(`net/ipv4/esp4.c:1029`)里拼这个 blob;`krb5enc` 用同样的格式,`authkey` 是 Ki、`enckey` 是 Ke(`crypto_krb5enc_extractkeys()`,`crypto/krb5enc.c:56`)。

**authenc 的 encrypt-then-MAC**(`crypto_authenc_encrypt`,`crypto/authenc.c:187`):先跳过 AAD 加密明文,完成后在 `crypto_authenc_genicv()`(`:145`)里对 `dst` 的 `AAD ‖ 密文` 做 ahash,把结果写到 `dst` 尾部。解密(`:278`)先对 `src` 的 `AAD ‖ 密文`(去掉 tag)算 hash,`crypto_memneq()` 比对失败即 `-EBADMSG`,成功才解密(`crypto_authenc_decrypt_tail`,`:228`)。

**authencesn 的 ESN 处理**。ESN(Extended Sequence Number,扩展序列号)把 64 位序列号拆成"低 32 位在 IPsec 头里、高 32 位放在数据末尾"。`crypto_authenc_esn_genicv()`(`crypto/authencesn.c:113`)在算 hash 前把高 32 位搬到 `assoclen + cryptlen` 处、把 AAD 起点后移 4 字节:

```c
	/* Move high-order bits of sequence number to the end. */
	memcpy_from_sglist(tmp, dst, 0, 8);
	memcpy_to_sglist(dst, 4, tmp, 4);
	memcpy_to_sglist(dst, assoclen + cryptlen, tmp + 1, 4);

	/* ... sg_init_table + scatterwalk_ffwd(dst, 4),哈希从 AAD 第 4 字节开始 ... */
```

hash 完成后 `crypto_authenc_esn_genicv_tail()`(`:84`)再把高 32 位搬回去、写入 ICV。`authencesn` 的 `setauthsize` 只额外拒绝 `0 < authsize < 4`,因为 ESN 本身要求 ICV 至少 4 字节。

**krb5enc 与 authenc 的差别**(RFC 3961 简化轮廓,详见 [11-crypto-krb5.md](./11-crypto-krb5.md)):加密时先对明文(含 confounder)算 hash,并把 checksum **以明文形式插到密文之后**(`krb5enc_encrypt`,`crypto/krb5enc.c:231`;`krb5enc_insert_checksum`,`:162`),解密时先解密再对明文验 hash(`krb5enc_decrypt`,`:344`);它**没有** `setauthsize` 回调,`maxauthsize` 取 ahash 的 digestsize。注意 Kerberos 的 checksum 是对明文算的、且**不参与加密**(直接跟在密文后面),这与 authenc 的 encrypt-then-MAC(对密文算 MAC)不同。

### 4.7 `geniv` / `seqiv` / `echainiv`:IV 序列化

`geniv.c` 提供公共部分:`aead_geniv_alloc()`(`crypto/geniv.c:40`)抓取子 AEAD、要求 `ivsize >= sizeof(u64)`、把模板名拼成 `%s(%s)`,并挂上 `aead_geniv_setkey`/`aead_geniv_setauthsize`(直接转发给子算法);`aead_init_geniv()`(`:108`)用 `crypto_stdrng_get_bytes()` 给每个 tfm 生成随机 salt,并把 `reqsize` 设为 `child_reqsize + sizeof(struct aead_request)`——子请求就放在父请求的 `__ctx` 里。

**seqiv(Sequence Number IV,序列号 IV)**。`seqiv_aead_encrypt()`(`crypto/seqiv.c:47`)要求 `cryptlen >= 8`,把调用者 IV 缓冲里的 8 字节序列号与 salt 异或得到新 IV,明文写到 `dst` 的 AAD 之后、IV 紧跟其后:

```c
	aead_request_set_crypt(subreq, req->dst, req->dst,
			       req->cryptlen - ivsize, info);
	aead_request_set_ad(subreq, req->assoclen + ivsize);

	crypto_xor(info, ctx->salt, ivsize);
	scatterwalk_map_and_copy(info, req->dst, req->assoclen, ivsize, 1);

	err = crypto_aead_encrypt(subreq);
```

子算法看到的是"AAD 变长 8 字节、数据少 8 字节":IV 以明文形式放在数据区开头,并作为 AAD 被认证。解密(`:99`)则从 `src` 的 `assoclen` 处读回 IV 再交给子算法。`seqiv_aead_create()`(`:126`)要求 `ivsize == sizeof(u64)`。IPsec 的 `rfc4106(gcm(aes))` 就配 `.geniv = "seqiv"`(`net/xfrm/xfrm_algo.c:33`),最终名字是 `seqiv(rfc4106(gcm(aes)))`,这也解释了 §1 的 quirk:seqiv 写进 AAD 的那 8 字节正是 rfc4106 要求的"IV 副本"。

**echainiv(Encrypted Chain IV,加密链 IV)**。`echainiv_encrypt()`(`crypto/echainiv.c:26`)把 IV 缓冲末尾 8 字节当大端序列号,对每个 64 位字计算 `(salt_word | 1) * seqno`(`|1` 保证乘数是奇数、模 2^64 可逆),**先把数据区开头的 `ivsize` 字节清零**,再用生成的 IV 作为 CBC 的链值加密整个数据区:

```c
	memcpy(&nseqno, info + ivsize - 8, 8);      /* IV 缓冲末尾 8 字节 = 大端序列号 */
	seqno = be64_to_cpu(nseqno);
	memset(info, 0, ivsize);                 /* 先把 info 清零 */
	scatterwalk_map_and_copy(info, req->dst, req->assoclen, ivsize, 1);  /* 数据区开头写 0 */

	do {                                    /* 每个 64 位字: (salt|1) * seqno */
		u64 a;
		memcpy(&a, ctx->salt + ivsize - 8, 8);
		a |= 1;
		a *= seqno;
		memcpy(info + ivsize - 8, &a, 8);
	} while ((ivsize -= 8));

	return crypto_aead_encrypt(subreq);      /* 子算法用 info 作为 CBC IV */
```

由于第一个明文块被清零,第一个密文块就是 `E_K(IV)`——"用加密密钥加密 IV"的链式设计;接收方 `echainiv_decrypt()`(`:73`)把密文开头 `ivsize` 字节当作 AAD(只认证不解密),用它们作为 IV 解密剩余部分。因此 echainiv 只能配合"先加密后认证"的 authenc 使用(文件头注释明确说明),IPsec 的 `cbc(des)`/`cbc(des3_ede)` 等条目配的就是 `.geniv = "echainiv"`(`net/xfrm/xfrm_algo.c:374`)。

## 5. 配置与开关

| Kconfig 选项 | 位置 | 作用与影响 |
| ------------ | ---- | ---------- |
| `CONFIG_CRYPTO_AEAD` | `crypto/Kconfig:64` | AEAD API;`select CRYPTO_AEAD2`、`CRYPTO_ALGAPI` |
| `CONFIG_CRYPTO_AEAD2` | `crypto/Kconfig:69` | 内部依赖;`crypto/Makefile:18` 据 `CONFIG_CRYPTO_AEAD2` 编入 `aead.o` |
| `CONFIG_CRYPTO_GCM` | `crypto/Kconfig:783` | `gcm`/`gcm_base`/`rfc4106`/`rfc4543` 四个模板;`select CRYPTO_CTR`、`CRYPTO_LIB_GF128HASH`;IPsec ESP 必需 |
| `CONFIG_CRYPTO_CCM` | `crypto/Kconfig:773` | `ccm`/`ccm_base`/`rfc4309`/`cbcmac` 四个模板;`select CRYPTO_CTR`、`CRYPTO_HASH` |
| `CONFIG_CRYPTO_CHACHA20POLY1305` | `crypto/Kconfig:763` | `rfc7539`/`rfc7539esp`;`select CRYPTO_CHACHA20`、`CRYPTO_LIB_POLY1305` |
| `CONFIG_CRYPTO_AEGIS128` | `crypto/Kconfig:746` | AEGIS-128;`select CRYPTO_LIB_AES`(AES S-box) |
| `CONFIG_CRYPTO_AEGIS128_SIMD` | `crypto/Kconfig:753` | arm/arm64 NEON 实现;`default y`,仅当 `KERNEL_MODE_NEON` 可用 |
| `CONFIG_CRYPTO_AUTHENC` | `crypto/Kconfig:225` | `authenc`/`authencesn`;`select CRYPTO_SKCIPHER`、`CRYPTO_HASH`;IPsec ESP 必需 |
| `CONFIG_CRYPTO_KRB5ENC` | `crypto/Kconfig:236` | `krb5enc` 模板;sunrpc/NFS、rxrpc/AFS 使用 |
| `CONFIG_CRYPTO_GENIV` | `crypto/Kconfig:795` | 隐藏选项,无用户提示;`crypto/Makefile:19` 编入 `geniv.o` |
| `CONFIG_CRYPTO_SEQIV` | `crypto/Kconfig:800` | `seqiv` 模板;`select CRYPTO_GENIV`;IPsec ESP 必需 |
| `CONFIG_CRYPTO_ECHAINIV` | `crypto/Kconfig:811` | `echainiv` 模板;`select CRYPTO_GENIV`;CBC 的默认 IV 生成器 |
| `CONFIG_CRYPTO_USER_API_AEAD` | `crypto/Kconfig:1318` | AF_ALG 的 AEAD 接口 `algif_aead.o`;标记为 deprecated,详见 [12-crypto-userspace.md](./12-crypto-userspace.md) |

对应的 `crypto/Makefile` 行:`aead.o`(18)、`geniv.o`(19)、`seqiv.o`(29)、`echainiv.o`(30)、`gcm.o`(99)、`ccm.o`(100)、`chacha20poly1305.o`(101)、`aegis128.o`(102,由 `aegis128-core.o` 与可选的 NEON 对象组成)、`authenc.o`/`authencesn.o`(152)、`krb5enc.o`(153)、`algif_aead.o`(172)。

几点值得注意:

- `CRYPTO_AEAD2` 是"被 select 的内部符号",`CRYPTO_AEAD` 是用户可见的开关;两者都编进同一个 `aead.o`,所以只开 `CRYPTO_GCM` 也能把 AEAD 核心带进来。
- GCM 依赖 `CRYPTO_LIB_GF128HASH`(GHASH 的库实现),CCM 依赖 `CRYPTO_HASH`(cbcmac 是 shash),ChaCha20-Poly1305 依赖 `CRYPTO_LIB_POLY1305`——它们都不是走 `crypto_alloc_*` 的"算法",而是 `lib/crypto` 里的直接函数调用。
- `CRYPTO_GENIV` 没有 `prompt`,只能被 `CRYPTO_SEQIV`/`CRYPTO_ECHAINIV`(以及 `CRYPTO_ESSIV`)select。

## 6. 与其他模块的交互

| 方向 | 交互点 | 说明 |
| ---- | ------ | ---- |
| IPsec ESP | `net/ipv4/esp4.c`、`net/ipv6/esp6.c` | `esp_init_aead()`(`net/ipv4/esp4.c:998`)按 `"%s(%s)"` 拼 `geniv` 与算法名,得到 `seqiv(rfc4106(gcm(aes)))` 这类名字;`esp_init_authenc()`(`:1029`)拼 `echainiv(authenc(hmac(sha1),cbc(aes)))`,并自己构造 authenc 密钥 blob |
| TLS | `net/tls/tls_sw.c:2636`、`net/tls/tls_device_fallback.c:448` | 用 `crypto_alloc_aead()` 加载 `gcm(aes)`、`chacha20poly1305` 等;发送/接收路径把 AAD 设为 TLS 头 |
| dm-crypt | `drivers/md/dm-crypt.c:2335` | `crypto_alloc_aead()` 加密磁盘块;IV 生成由 dm-crypt 自己的 `iv_*` 生成器完成(ESSIV 见 [03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)) |
| WireGuard | `drivers/net/wireguard/*.c` | **不走** Crypto API,直接用 `lib/crypto` 的 `chacha20poly1305_encrypt/decrypt()`(见 `drivers/net/wireguard/send.c:216`、`drivers/net/wireguard/noise.c:467`) |
| AF_ALG | `crypto/algif_aead.c` | 用户态 AEAD 接口;`ALG_SET_AEAD_AUTHSIZE` 经 `crypto/af_alg.c:442` 转到 `aead_setauthsize()`(`crypto/algif_aead.c:366`),最终调 `crypto_aead_setauthsize()`;详见 [12-crypto-userspace.md](./12-crypto-userspace.md) |
| 异步包装 | `crypto/cryptd.c`、`crypto/pcrypt.c` | cryptd 用 `crypto_grab_aead()`(`crypto/cryptd.c:878`)把同步 AEAD 包成异步;pcrypt 用 padata 并行化 AEAD;详见 [10-crypto-async.md](./10-crypto-async.md) |
| 其他模板 | `crypto/essiv.c` | ESSIV 既可实例化为 skcipher 也可为 AEAD,AEAD 形态要求 authenc 风格的密钥格式(见 [03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)) |
| Kerberos | `crypto/krb5/` | `krb5enc` 是 RFC 3961 加密类型的公共底座,详见 [11-crypto-krb5.md](./11-crypto-krb5.md) |
| 底层 API | `crypto/skcipher.c`、`crypto/ahash.c`、`crypto/shash.c` | GCM/CCM/authenc 都靠 `skcipher_request`/`ahash_request` 完成实际工作;`skcipher_walk_aead_encrypt/decrypt()`(`crypto/skcipher.c:349`/`:359`)供 AEGIS 这类"直接处理 scatterlist"的实现使用;见 [02-crypto-skcipher.md](./02-crypto-skcipher.md)、[04-crypto-hash.md](./04-crypto-hash.md) |
| 块层 | `block/blk-crypto*.c` | 内联加密只支持 XTS/CBC-ESSIV/Adiantum 等 skcipher 模式,**不使用 AEAD**;见 [../block/10-block-crypto.md](../block/10-block-crypto.md) |
| 核心框架 | `crypto/api.c`、`crypto/algapi.c`、`crypto/algboss.c` | 分配、查找、模板实例化、自测(`alg_test_aead()`,`crypto/testmgr.c:2656`);见 [01-crypto-core.md](./01-crypto-core.md) |

## 7. 参考资料

- `Documentation/crypto/api-aead.rst` —— AEAD API 的 kernel-doc 汇总(`aead_request`、`aead_alg`、`crypto_aead_*`、`aead_request_*`)
- `Documentation/crypto/architecture.rst` —— 模板、实例化、同步/异步模型
- `Documentation/crypto/api-samples.rst` —— AEAD 使用示例
- `Documentation/crypto/devel-algos.rst` —— 新增算法/模板的开发指南
- `Documentation/crypto/userspace-if.rst` —— AF_ALG 的 AEAD 接口
- `Documentation/crypto/krb5.rst` —— Kerberos 加密类型与 `krb5enc`
- `Documentation/crypto/libcrypto-auth-encryption.rst` —— `lib/crypto` 的 AES-GCM/AES-CCM 库接口(与 Crypto API 平行的另一套实现)
- `include/crypto/aead.h:17` 起的 DOC 注释 —— AEAD 内存布局与 IPsec quirk 的权威说明
- 协议与标准:RFC 3610(CCM)、RFC 4106(GCM for ESP)、RFC 4309(CCMP)、RFC 4543(GMAC)、RFC 7539/8439(ChaCha20-Poly1305)、NIST SP 800-38D(GCM)、SP 800-38C(CCM)、AEGIS 规范(`competitions.cr.yp.to/round3/aegisv11.pdf`)
- 本系列:[00-crypto-overview.md](./00-crypto-overview.md)、[01-crypto-core.md](./01-crypto-core.md)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)、[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[10-crypto-async.md](./10-crypto-async.md)、[11-crypto-krb5.md](./11-crypto-krb5.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)
