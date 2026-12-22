# 03 分组密码工作模式模板

> **对应源码**:`crypto/ecb.c`、`crypto/cbc.c`、`crypto/ctr.c`、`crypto/xctr.c`、`crypto/xts.c`、`crypto/lrw.c`、`crypto/cts.c`、`crypto/hctr2.c`、`crypto/essiv.c`、`crypto/adiantum.c`、`crypto/skcipher.c`、`crypto/lskcipher.c`、`crypto/algboss.c`、`include/crypto/internal/skcipher.h`
> **内核版本**:v7.3.9

## 1. 概述

`cbc(aes)`、`xts(aes)`、`cts(cbc(aes))` 这类"分组密码 + 工作模式"的算法名,在内核里不是预先注册好的静态算法,而是由**模板(template)**在第一次被申请时现场实例化出来的。一个模板就是 `struct crypto_template` 的一个实例,只有三个字段:`name`(算法名里括号前的部分)、`create()`(实例化回调)、`module`;模块初始化时调 `crypto_register_template()` 把它挂进全局 `crypto_template_list`。模板本身不做加解密,它只负责"看名字 → 抓下层算法 → 填一个 `skcipher_instance`/`lskcipher_instance` → 注册"。

skcipher/lskcipher 两个前端 API、spawn(抓取下层算法的机制)与 `skcipher_walk` 见 [02-crypto-skcipher.md](./02-crypto-skcipher.md);模板查找、larval 与实例注册的通用框架见 [01-crypto-core.md](./01-crypto-core.md)。本篇只讲这些模式模板自己的骨架与各模式的差异,按实现形态分三类:

| 形态 | 模板 | 特点 |
| --- | --- | --- |
| **lskcipher 模板** | `ecb`、`cbc` | 只处理线性缓冲(`crypto/cbc.c` 全文 187 行);底层是单块 `cipher` 或另一个 lskcipher 实例 |
| **简单 skcipher 模板** | `ctr`、`xctr` | 用 `skcipher_alloc_instance_simple()` 抓一个单块 cipher,自己驱动 `skcipher_walk` |
| **复合 skcipher 模板** | `xts`、`lrw`、`cts`、`rfc3686`、`hctr2`、`essiv`、`adiantum` | 手写 `create()`,抓 1~2 个下层算法,把一个请求拆成多个子请求(可能异步) |

## 2. 关键数据结构

### 2.1 模板、实例与三段上下文

模式模板的内存布局是固定的三段:`struct crypto_template`(静态常量)→ 实例(`skcipher_instance`/`lskcipher_instance`)+ 紧随其后的**实例上下文**(spawn)+ 每个 tfm 的**算法上下文** + 每个请求的**请求上下文**(`req->__ctx[]`)。

| 结构体 | 定义位置 | 说明 |
| --- | --- | --- |
| `struct crypto_template` | `include/crypto/algapi.h` | `name`/`create`/`module`;`crypto_register_template()` 挂链表,`crypto_register_templates()` 一次注册一组(`crypto/algapi.c:580`,`ctr` 与 `hctr2` 用它,因为一个模块提供两个模板) |
| `struct skcipher_instance` / `struct lskcipher_instance` | `include/crypto/internal/skcipher.h:27` / `:38` | 实例既是 `crypto_instance` 又是 `skcipher_alg`(`union`),另有 `free` 回调;`skcipher_register_instance()` 强制要求 `free` 非空(`crypto/skcipher.c:765`) |
| 实例上下文 | 各模式文件 | 存 spawn:`crypto_cipher_spawn`(ctr/xctr,以及 ecb 的第二条路)、`crypto_lskcipher_spawn`(cbc/ecb)、`crypto_skcipher_spawn`(cts/lrw)、两个 spawn(`xts_instance_ctx{spawn, tweak_spawn}`、`hctr2_instance_ctx{xctr_spawn, blockcipher_spawn}`、`adiantum_instance_ctx{streamcipher_spawn, blockcipher_spawn}`) |
| 算法上下文(`tfm->__crt_ctx`) | 各模式文件 | `struct skcipher_ctx_simple { struct crypto_cipher *cipher; }`(`include/crypto/internal/skcipher.h:273`,ctr/xctr)、`struct crypto_lskcipher *`(cbc/ecb)、`xts_tfm_ctx { child; tweak; }`、`lrw_tfm_ctx { child; gf128mul_64k *table; mulinc[128]; }`、`crypto_cts_ctx { child; }`、`essiv_tfm_ctx`、`hctr2_tfm_ctx`、`adiantum_tfm_ctx` |
| 请求上下文(`req->__ctx[]`) | 各模式文件 | `xts_request_ctx { le128 t; sg[2]; *tail; subreq; }`、`lrw_request_ctx { be128 t; subreq; }`、`crypto_cts_reqctx { sg[2]; offset; subreq; }`、`crypto_rfc3686_req_ctx { iv[16]; subreq; }`。大小由 `crypto_skcipher_set_reqsize()` 在 `->init()` 中按"子请求 + 子算法 reqsize + 对齐填充"算出(如 `xts_init_tfm()`,`crypto/xts.c:296`) |

### 2.2 模式速查表

| 算法名 | `create()` | `cra_blocksize` | `ivsize` | `min/max_keysize` | 下层算法 |
| --- | --- | --- | --- | --- | --- |
| `ecb(aes)` | `crypto/ecb.c:171` | 16(继承) | 0 | 继承 cipher | 单块 cipher(`crypto_cipher`) |
| `cbc(aes)` | `crypto/cbc.c:138` | 16(继承) | = 底层 blocksize | 继承 | `ecb(aes)` lskcipher 实例 |
| `ctr(aes)` | `crypto/ctr.c:127` | **1**(流式) | = 底层 blocksize | 继承 | 单块 cipher |
| `rfc3686(ctr(aes))` | `crypto/ctr.c:257` | 1 | 8 | 底层 + 4(nonce) | 任意 blocksize=1、ivsize=16 的流式 skcipher |
| `xctr(aes)` | `crypto/xctr.c:131` | 1 | = 底层 blocksize | 继承 | 单块 cipher(blocksize 必须 16) |
| `xts(aes)` | `crypto/xts.c:341` | 16 | 16 | 底层 × 2 | `ecb(aes)`(数据)+ `aes`(tweak) |
| `lrw(aes)` | `crypto/lrw.c:299` | 16 | 16 | 底层 + 16 | `ecb(aes)`(数据) |
| `cts(cbc(aes))` | `crypto/cts.c:324` | 16(继承) | 16 | 继承 | 名字必须以 `cbc(` 开头的 skcipher |
| `hctr2(aes)` | `crypto/hctr2.c:433` | 16 | 32(tweak) | = xctr 的 | `xctr(aes)` + 单块 cipher |
| `essiv(cbc(aes),sha256)` | `crypto/essiv.c:440` | 继承 | 继承 | 继承 | inner cipher + 一个 shash |
| `adiantum(xchacha12,aes)` | `crypto/adiantum.c:571` | 16 | 32(tweak) | = 流密码的 | 流密码 + 单块 cipher |

## 3. 核心流程

### 3.1 从算法名到实例:`cbc(aes)` 的诞生

```text
crypto_alloc_skcipher("cbc(aes)", 0, 0)
  └─ crypto_find_alg(): type |= CRYPTO_ALG_TYPE_SKCIPHER(0x05),mask |= 0x0e     crypto/api.c
      └─ crypto_alg_mod_lookup() → crypto_larval_lookup()                       crypto/api.c:338 / :290
          ├─ crypto_alg_lookup() 未命中 → request_module("crypto-cbc(aes)")    (整名对不上别名,无害)
          ├─ crypto_larval_add(): 以 "cbc(aes)" 为名挂一个 larval(占位算法)     crypto/api.c:126
          └─ crypto_probing_notify(CRYPTO_MSG_ALG_REQUEST) → cryptomgr
                └─ cryptomgr_schedule_probe(): 把 "cbc(aes)" 拆成 template="cbc"、tb[1]="aes"   crypto/algboss.c:75
                      └─ kthread: cryptomgr_probe()                              crypto/algboss.c:51
                            ├─ crypto_lookup_template("cbc")                     crypto/algapi.c:657
                            │     └─ 未命中则 request_module("crypto-cbc")
                            │        ← cbc.c 的 MODULE_ALIAS_CRYPTO("cbc") 提供这个别名
                            └─ tmpl->create(tmpl, tb) = crypto_cbc_create()       crypto/cbc.c:138
                                  └─ lskcipher_register_instance()               crypto/lskcipher.c:407
                                        └─ crypto_register_instance():用实例顶替 larval,唤醒等待者  crypto/algapi.c:664
```

要点:

- **模板是按需加载的**:`crypto_lookup_template()`(`crypto/algapi.c:657`)用 `try_then_request_module()` 包住查找,模块别名来自每个模板文件末尾的 `MODULE_ALIAS_CRYPTO("cbc")`(展开为 `MODULE_INFO(alias, "crypto-cbc")`,`include/crypto/algapi.h:45`)。
- **参数就是 `tb[]`**:`cryptomgr_schedule_probe()` 把括号里的每个以逗号分隔的标识符做成一条 `CRYPTOA_ALG` 属性放在 `tb[1]`、`tb[2]`…,`tb[0]` 是 `CRYPTOA_TYPE`(调用者的 type/mask,`crypto/algboss.c:146`–`147`)。所以 `create()` 里统一用 `crypto_attr_alg_name(tb[1])` 取第一个参数。
- **类型检查**:`create()` 开头的 `crypto_check_attr_type(tb, 本模板产出的类型, &mask)` 只比较 `(algt->type ^ type) & algt->mask`。cbc 产出 lskcipher(0x04),而 skcipher 前端请求的是 0x05 / mask 0x0e:`(0x05 ^ 0x04) & 0x0e == 0`,所以**只造 lskcipher 实例的模板也能响应 skcipher 请求**,拿到后由前端包一层适配器(见 [02-crypto-skcipher.md](./02-crypto-skcipher.md) 3.6)。
- **实例名**:`crypto_inst_setname(inst, tmpl->name, alg)` 生成 `"<模板名>(<底层 cra_name>)"`,三参数形式把 driver_name 也设成同一个字符串(`include/crypto/algapi.h:167` → `__crypto_inst_setname()`,`crypto/algapi.c:945`),因此 `/proc/crypto` 里 `cbc(aes)` 的 `driver` 一栏同样是 `cbc(aes)`。

### 3.2 三种实现形态

```text
① lskcipher 模板(crypto/cbc.c:138 crypto_cbc_create)
     lskcipher_alloc_instance_simple(tmpl, tb)      crypto/lskcipher.c:480
       ├─ crypto_grab_lskcipher("aes") 失败 → 改抓 "ecb(aes)"(模板名不是 "ecb" 时)
       ├─ 继承 blocksize/alignmask/priority/keysize/statesize;ivsize = blocksize
       └─ 默认 ctx = struct crypto_lskcipher *,默认 setkey/init/exit 转调底层
     补 encrypt/decrypt → lskcipher_register_instance()

② 简单 skcipher 模板(crypto/ctr.c:127 crypto_ctr_create)
     skcipher_alloc_instance_simple(tmpl, tb)       crypto/skcipher.c:831
       ├─ crypto_check_attr_type(..., CRYPTO_ALG_TYPE_SKCIPHER, ...)
       ├─ 实例上下文只有一个 crypto_cipher_spawn → crypto_grab_cipher("aes")
       ├─ 继承 blocksize/alignmask/priority/min|max_keysize;ivsize = cra_blocksize
       └─ 默认 ctx = skcipher_ctx_simple{cipher},默认 setkey/init/exit
     改写 cra_blocksize / chunksize → 填 encrypt/decrypt(同一个函数,CTR 加解密同构)
     → skcipher_register_instance()

③ 复合 skcipher 模板(crypto/xts.c:341 xts_create)
     手写:crypto_check_attr_type → kzalloc(实例 + 两个 spawn)→ crypto_grab_skcipher/ecb 回退
       → 校验(blocksize == 16、ivsize == 0)→ 自己拼 cra_name("xts(aes)")→ 第二个 spawn 抓 tweak cipher
       → 填 setkey/encrypt/decrypt/init/exit/free → skcipher_register_instance()
     encrypt():xor tweak → 子请求交 ecb(aes) → 再 xor tweak;异步时靠 done() 回调续做
```

### 3.3 各模式的数据流

- **ECB**(`crypto/ecb.c:16(crypto_ecb_crypt)`):整块循环调 `cia_encrypt`/`cia_decrypt`,`ivsize = 0`;`final` 标志下仍有剩余字节则 `-EINVAL`。`create()`(`:171`)有两条路:先试 `lskcipher_alloc_instance_simple()`(要求底层是 `ivsize == 0` 的 lskcipher,此时直接沿用底层的 `setkey/encrypt/decrypt`),失败则退到 `crypto_ecb_create2()`(`:149`),用 ecb.c 自带的 `lskcipher_alloc_instance_simple2()`(`:97`,抓**单块 cipher** 的变体)构造实例——`ecb(aes)` 走的是后者,因为不存在名为 `aes` 的 lskcipher。
- **CBC**(`crypto/cbc.c:53(crypto_cbc_encrypt)`、`:122(crypto_cbc_decrypt)`):加密先 `crypto_xor(iv, src)` 再加密,密文成为下一轮 IV;解密先解密再与上一块密文异或。原地(`src == dst`)解密走 `crypto_cbc_decrypt_inplace()`(`:94`)——从**最后一块倒着**处理,因为正序会提前破坏后面要用的密文,为此先备份 `last_iv`。
- **CTR**(`crypto/ctr.c:99(crypto_ctr_crypt)`):`keystream = E(counter)`,与数据异或后 `crypto_inc()` 大端递增;加解密同一个函数。`cra_blocksize = 1`、`chunksize = 底层 blocksize`,因此只有最后一段可能出现非整块,交给 `crypto_ctr_crypt_final()`(`crypto/ctr.c:28`)用 `crypto_xor_cpy()` 收尾。
- **XCTR**(`crypto/xctr.c:100`):与 CTR 同构,但计数器按 little-endian、每 16 字节加一(`crypto/xctr.c:41`),专供 HCTR2 使用。
- **XTS**(`crypto/xts.c:262(xts_encrypt)`):`xts_init_crypt()` 算首个 tweak,`xts_xor_tweak_pre()` → 子请求 `ecb(aes)` → `xts_xor_tweak_post()`;长度非 16 整数倍时走 `xts_cts_final()`(`:160`)做 ciphertext stealing。密钥对半分,后半给 tweak cipher(`xts_setkey`,`:42`),`xts_verify_key()` 顺便检查 FIPS 下的弱密钥(`include/crypto/xts.h`)。
- **LRW**(`crypto/lrw.c:243`):与 XTS 同构,但 tweak 是 GF(2^128) 乘法,用 `gf128mul_init_64k_bbe()` 建表、`lrw_next_index()`(`:114`)按"最低置位位"递增,免去每次乘法。
- **CTS**(`crypto/cts.c:143(crypto_cts_encrypt)`、`:237(crypto_cts_decrypt)`):前 `rounddown(len-1, 16)` 字节交给 `cbc(aes)`,最后两块由 `cts_cbc_encrypt()`/`cts_cbc_decrypt()`(`:98`/`:179`)按 CBC-CS3 规则拼接处理,尾块用 `scatterwalk_ffwd()` 定位(`crypto/scatterwalk.c`)。
- **复合模式**:`essiv(inner,shash)` 用 shash 派生密钥、加密调用者的 IV 后再把请求转给 inner(`crypto/essiv.c:141`);`hctr2(aes)` 与 `adiantum(xchacha12,aes)` 是宽块/tweakable 模式,分别组合 XCTR+hash 与 XChaCha12+AES,用于磁盘加密。

## 4. 关键代码走读

### 4.1 `crypto/cbc.c:138(crypto_cbc_create)` —— 最小的模式模板

```c
static int crypto_cbc_create(struct crypto_template *tmpl, struct rtattr **tb)
{
	struct lskcipher_instance *inst;
	int err;

	inst = lskcipher_alloc_instance_simple(tmpl, tb);
	if (IS_ERR(inst))
		return PTR_ERR(inst);

	err = -EINVAL;
	if (!is_power_of_2(inst->alg.co.base.cra_blocksize))
		goto out_free_inst;

	if (inst->alg.co.statesize)
		goto out_free_inst;

	inst->alg.encrypt = crypto_cbc_encrypt;
	inst->alg.decrypt = crypto_cbc_decrypt;

	err = lskcipher_register_instance(tmpl, inst);
	if (err) {
out_free_inst:
		inst->free(inst);
	}
	return err;
}
```

- 通用部分(抓算法、起名、继承字段、默认 setkey/init/exit)全部由 `lskcipher_alloc_instance_simple()` 做完,模板只补两件事:模式相关的**约束**与 `encrypt/decrypt` 回调。
- 两个约束都有实现上的原因:`is_power_of_2(cra_blocksize)` 是因为原地解密用 `nbytes & (bsize - 1)` 取余;`statesize == 0` 是因为 CBC 的全部状态就是 IV(`ivsize` 字节),没有额外状态可存。
- `create()` 失败必须 `inst->free(inst)` 释放:实例里已经 `crypto_grab_*` 抓了下层算法,不释放会漏引用;`inst->free` 由 `*_alloc_instance_simple()` 设为 `crypto_drop_* + kfree`(`crypto/skcipher.c:809`)。

### 4.2 `crypto/ctr.c:99(crypto_ctr_crypt)` —— 流式模式如何用 walk

```c
	err = skcipher_walk_virt(&walk, req, false);

	while (walk.nbytes >= bsize) {
		if (walk.src.virt.addr == walk.dst.virt.addr)
			nbytes = crypto_ctr_crypt_inplace(&walk, cipher);
		else
			nbytes = crypto_ctr_crypt_segment(&walk, cipher);

		err = skcipher_walk_done(&walk, nbytes);
	}

	if (walk.nbytes) {
		crypto_ctr_crypt_final(&walk, cipher);
		err = skcipher_walk_done(&walk, 0);
	}
```

- `create()` 里把 `cra_blocksize` 改成 1、`chunksize` 设成底层 blocksize(`crypto/ctr.c:149`、`:155`),含义是"我按流式算长度,但 walk 每次给我的必须是整块,只在最后一段允许有零头"——循环条件 `walk.nbytes >= bsize` 与循环后的 `final` 正是按这个契约写的。
- 原地与非原地分成两个函数:非原地时 `fn(tfm, dst, ctrblk)` 直接把密钥流写进 dst 再 `crypto_xor(dst, src, bsize)`;原地时必须先把密钥流放到栈上对齐的 `keystream` 缓冲,否则会覆盖尚未异或的明文。

### 4.3 `crypto/xts.c:341(xts_create)` —— 名字改写与 `ecb` 依赖

```c
	err = crypto_grab_skcipher(&ctx->spawn, skcipher_crypto_instance(inst),
				   cipher_name, 0, mask);
	if (err == -ENOENT && memcmp(cipher_name, "ecb(", 4)) {
		if (snprintf(name, CRYPTO_MAX_ALG_NAME, "ecb(%s)", cipher_name) >=
		    CRYPTO_MAX_ALG_NAME)
			goto err_free_inst;
		err = crypto_grab_skcipher(&ctx->spawn, ..., name, 0, mask);
	}
	/* ... */
	if (!memcmp(cipher_name, "ecb(", 4)) {   /* 从 "ecb(aes)" 里剥出 "aes" */
		len = strscpy(name, cipher_name + 4);
		/* ... 去掉结尾 ')' 后 cra_name = "xts(aes)" ... */
	} else
		goto err_free_inst;
```

- XTS 的数据层需要"没有 IV 的 ECB",所以先按原名抓一次(可能有人注册了裸的 `aes` skcipher),失败且名字不是 `ecb(` 时改抓 `ecb(<name>)`;随后要求 `cra_blocksize == 16 && ivsize == 0`。
- 因为 `ecb(aes)` 才是真正抓到的算法,`cra_name` 要从 `ecb(aes)` 里剥出 `aes` 再拼成 `xts(aes)`,否则 `/proc/crypto` 里会出现 `xts(ecb(aes))` 这种名字(注释直言 "Alas we screwed up the naming")。`lrw_create()` 有完全相同的一段(`crypto/lrw.c:359`–`379`)。
- 同理,实例 `cra_priority` 不是简单继承:hctr2 取两个下层算法的加权平均(`(2 * xctr + blockcipher) / 3`,`crypto/hctr2.c:391`),adiantum 取 `(4 * 流密码 + 分组密码) / 5` 并注明理由——分组密码每条消息只用一次,性能权重应当更低(`crypto/adiantum.c:646`)。

### 4.4 `crypto/cts.c:143(crypto_cts_encrypt)` —— 一个请求拆两次

```c
	offset = rounddown(nbytes - 1, bsize);
	rctx->offset = offset;
	skcipher_request_set_callback(subreq, req->base.flags,
				      crypto_cts_encrypt_done, req);
	skcipher_request_set_crypt(subreq, req->src, req->dst, offset, req->iv);

	return crypto_skcipher_encrypt(subreq) ?:
	       cts_cbc_encrypt(req);
```

- 这就是"复合模板"的标准写法:先让子请求处理前面所有整块(`offset` 字节),剩下的交给 `cts_cbc_encrypt()`;`?:` 让子请求同步完成时直接续做,异步(`-EINPROGRESS`)时由 `crypto_cts_encrypt_done()` 在回调里续做。
- 子请求的 `reqsize`、回调、`data` 都来自父请求,`rctx->subreq` 放在 `__ctx[]` 起始处;`crypto_cts_init_tfm()` 把 `reqsize` 设为"reqctx + 子算法 reqsize + 对齐 + 一个块"(`crypto/cts.c:301`–`306`),其中那个块是解密时要保存的 IV 副本。

## 5. 配置与开关

| Kconfig 选项 | 位置 | 作用 |
| --- | --- | --- |
| `CONFIG_CRYPTO_ECB` | `crypto/Kconfig:678` | 编入 `ecb.o`(`crypto/Makefile:90`);只 `select CRYPTO_SKCIPHER2`,是最基础的模式 |
| `CONFIG_CRYPTO_CBC` | `crypto/Kconfig:651` | `cbc.o`;IPSec ESP 的 legacy 模式会用到 |
| `CONFIG_CRYPTO_CTR` | `crypto/Kconfig:660` | `ctr.o`,同时提供 `ctr` 与 `rfc3686` 两个模板 |
| `CONFIG_CRYPTO_XCTR` | `crypto/Kconfig:717` | `xctr.o`,无提示符,被 `CRYPTO_HCTR2` 选中 |
| `CONFIG_CRYPTO_XTS` | `crypto/Kconfig:729` | `xts.o`;磁盘加密的主力模式,`select CRYPTO_ECB`(抓 `ecb(...)` 需要) |
| `CONFIG_CRYPTO_LRW` | `crypto/Kconfig:700` | `lrw.o`;`select CRYPTO_ECB`、`CRYPTO_LIB_GF128MUL` |
| `CONFIG_CRYPTO_CTS` | `crypto/Kconfig:667` | `cts.o`,CBC-CS3 变体,Kerberos 的 AES 加密需要 |
| `CONFIG_CRYPTO_HCTR2` | `crypto/Kconfig:685` | `hctr2.o`,`select CRYPTO_XCTR`、`CRYPTO_LIB_GF128HASH` |
| `CONFIG_CRYPTO_ADIANTUM` | `crypto/Kconfig:590` | `adiantum.o`,`select CRYPTO_CHACHA20`、`CRYPTO_LIB_NH`、`CRYPTO_LIB_POLY1305` |
| `CONFIG_CRYPTO_ESSIV` | `crypto/Kconfig:821` | `essiv.o`(`crypto/Makefile:175`),同时支持 skcipher 与 `authenc` 型 AEAD |

运行期没有开关,只有加载与否:`xts.c`、`lrw.c` 还带 `MODULE_SOFTDEP("pre: ecb")`,保证 `ecb` 模板先于自己加载,避免 `create()` 因抓不到 `ecb(...)` 而失败。观测手段是 `/proc/crypto`(实例的 `name`/`driver`/`blocksize`/`ivsize`/`chunksize`/`walksize`)与 `crypto_user` netlink 的 `CRYPTO_MSG_GETALG`。

## 6. 与其他模块的交互

| 方向 | 交互点 | 说明 |
| --- | --- | --- |
| Crypto 核心 | `crypto_register_template()`、`crypto_register_instance()`、`crypto_grab_*()`、`crypto_inst_setname()` | 见 [01-crypto-core.md](./01-crypto-core.md) |
| skcipher / lskcipher 前端 | `skcipher_register_instance()`、`lskcipher_register_instance()`、`skcipher_walk_virt()`、`skcipher_cipher_simple()` | 见 [02-crypto-skcipher.md](./02-crypto-skcipher.md) |
| 单块 cipher | `crypto_grab_cipher()`、`crypto_cipher_encrypt_one()`、`cia_encrypt/cia_decrypt` | 所有模式的最底层,如 `crypto/aes.c`、`arch/*/crypto/aesni-intel_glue.c` |
| AEAD | `essiv` 的 AEAD 分支要求 inner 必须是 `authenc(...)`(`crypto/essiv.c:511`);`gcm`/`ccm` 内部依赖 `ctr` | 见 [05-crypto-aead.md](./05-crypto-aead.md) |
| 块层 | `blk-crypto` 的模式表 `xts(aes)`/`essiv(cbc(aes),sha256)`/`adiantum(xchacha12,aes)`/`xts(sm4)`(`block/blk-crypto.c:24`–`45`) | 见 [../block/10-block-crypto.md](../block/10-block-crypto.md) |
| 文件系统 | fscrypt 的 `fscrypt_modes[]`(`fs/crypto/keysetup.c:17`–`68`):`xts(aes)`、`cts(cbc(aes))`、`essiv(cbc(aes),sha256)`、`adiantum(xchacha12,aes)` | 见 [../fs/06-fs-ext4.md](../fs/06-fs-ext4.md) |
| 设备映射 | dm-crypt 按用户给的 `cipher`/`chainmode`/`iv` 拼 `essiv(...)` 等名字(`drivers/md/dm-crypt.c:2914`、`:3000`) | — |
| 密钥 | `encrypted-keys` 用 `cbc(aes)`(`security/keys/encrypted-keys/encrypted.c:41`) | — |
| 硬件加速 | `arch/*/crypto` 与 `drivers/crypto` 直接注册 `cbc-aes-aesni` 一类**具体算法**,priority 高于通用实例,于是模板实例只在无加速实现时才被选中 | 见 [00-crypto-overview.md](./00-crypto-overview.md) |

## 7. 参考资料

- `Documentation/crypto/api-skcipher.rst` —— skcipher API 与 `skcipher_alloc_instance_simple()` 的 kerneldoc
- `Documentation/crypto/devel-algos.rst` —— 算法/模板实现者指南(实例、spawn、`cra_priority` 的约定)
- `Documentation/crypto/architecture.rst` —— scatterlist 与同步/异步模型
- `Documentation/crypto/userspace-if.rst` —— 用户态如何指定 `cbc(aes)` 这类算法名
- 本系列:[00-crypto-overview.md](./00-crypto-overview.md)、[01-crypto-core.md](./01-crypto-core.md)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[05-crypto-aead.md](./05-crypto-aead.md)
- 相关文档:[../block/10-block-crypto.md](../block/10-block-crypto.md)、[../fs/06-fs-ext4.md](../fs/06-fs-ext4.md)
