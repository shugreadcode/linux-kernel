# 06 非对称算法(akcipher/kpp/sig)

> **对应源码**:`crypto/akcipher.c`、`crypto/kpp.c`、`crypto/sig.c`、`crypto/rsa.c`、`crypto/rsa_helper.c`、`crypto/rsa-pkcs1pad.c`、`crypto/rsassa-pkcs1.c`、`crypto/rsapubkey.asn1`、`crypto/rsaprivkey.asn1`、`crypto/dh.c`、`crypto/dh_helper.c`、`crypto/ecdh.c`、`crypto/ecdh_helper.c`、`crypto/ecc.c`、`crypto/ecc_curve_defs.h`、`crypto/ecdsa.c`、`crypto/ecdsa-x962.c`、`crypto/ecdsa-p1363.c`、`crypto/ecdsasignature.asn1`、`crypto/ecrdsa.c`、`crypto/ecrdsa_defs.h`、`crypto/ecrdsa_params.asn1`、`crypto/ecrdsa_pub_key.asn1`、`crypto/mldsa.c`、`include/crypto/akcipher.h`、`include/crypto/kpp.h`、`include/crypto/sig.h`、`include/crypto/dh.h`、`include/crypto/ecdh.h`、`include/crypto/ecc_curve.h`、`include/crypto/mldsa.h`、`include/crypto/internal/{akcipher,kpp,sig,rsa,ecc}.h`、`lib/crypto/mpi/`、`lib/crypto/mldsa.c`、`crypto/Kconfig`、`lib/Kconfig`、`lib/crypto/Kconfig`
> **内核版本**:v7.3.9

## 1. 概述

内核里的非对称算法主要服务四类消费者:**验证**模块签名、kexec 度量、IMA/EVM、X.509/PKCS#7 证书(`crypto/asymmetric_keys/`,见 [07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md));`keyctl(KEYCTL_DH_COMPUTE)`(`security/keys/dh.c`);NVMe、TPM2、蓝牙等协议的**密钥协商**;以及通过 `KEYCTL_PKEY_*` 暴露给用户态的加密/解密/签名。因此本子系统的重心是"用公钥做验证"和"协商共享秘密",签名生成只有 RSA 实现了,ECDSA/ECRDSA/ML-DSA 都只做验证。

Crypto API 把非对称算法拆成三类接口,分别对应三种不同的"运算语义":

- **akcipher**(asymmetric cipher,公钥加密/解密,`CRYPTO_ALG_TYPE_AKCIPHER` = 0x06,`include/linux/crypto.h:29`):`encrypt` = 用公钥运算,`decrypt` = 用私钥运算。对 RSA 而言这只是 `m^e mod n` / `c^d mod n` 的"裸"运算,**不含任何 padding**;PKCS#1 v1.5 加密 padding 由模板 `pkcs1pad(rsa)` 在 akcipher 之上拼出来。异步接口,数据走 scatterlist。
- **kpp**(Key-agreement Protocol Primitive,密钥协商原语,`CRYPTO_ALG_TYPE_KPP` = 0x08,`include/linux/crypto.h:31`):先 `set_secret()` 装入"私钥包",再在同一个请求对象上做 `generate_public_key()`(算出自己的公钥)或 `compute_shared_secret()`(用对端公钥算共享秘密)。异步接口。
- **sig**(public key signature,签名/验证,`CRYPTO_ALG_TYPE_SIG` = 0x07,`include/linux/crypto.h:30`):无请求对象、纯同步、线性缓冲区;`sign()` 返回签名长度,`verify()` 返回 0 或负错误码。RSA 的 RSASSA-PKCS1、ECDSA、ECRDSA、ML-DSA 都挂在这一类下。

`crypto/akcipher.c`、`crypto/kpp.c`、`crypto/sig.c` 三个文件只是类型前端(`struct crypto_type`),负责 tfm 初始化、实例销毁、`/proc/crypto` 与 Netlink 上报;具体算法在 `rsa.c`、`dh.c`、`ecdh.c`、`ecdsa*.c`、`ecrdsa.c`、`mldsa.c`;大数运算靠 `lib/crypto/mpi/`(RSA、DH),椭圆曲线运算靠 `crypto/ecc.c`(ECDH、ECDSA、ECRDSA 共用),格运算靠 `lib/crypto/mldsa.c`。

```mermaid
flowchart TD
    C["调用者:asymmetric_keys/public_key.c、KEYCTL_PKEY、security/keys/dh.c、NVMe/TPM/蓝牙"]
    S["sig 前端 crypto/sig.c<br/>pkcs1(rsa,sha256)、ecdsa-nist-pXXX、x962/p1363(ecdsa-…)、ecrdsa、mldsa44/65/87"]
    A["akcipher 前端 crypto/akcipher.c<br/>rsa、pkcs1pad(rsa)"]
    K["kpp 前端 crypto/kpp.c<br/>dh、ffdheXXXX(dh)、ecdh-nist-p192/256/384"]
    T["模板实例:pkcs1pad.c、rsassa-pkcs1.c、ecdsa-x962.c、ecdsa-p1363.c、dh.c(ffdhe)"]
    R["裸算法:rsa.c、dh.c、ecdh.c、ecdsa.c、ecrdsa.c、mldsa.c"]
    M["数学库:lib/crypto/mpi、crypto/ecc.c、lib/crypto/mldsa.c"]
    H["硬件:qat/hpre/ccp/starfive 的 rsa;qat/hpre 的 dh;hpre/atmel 的 ecdh"]
    C --> S
    C --> A
    C --> K
    S --> T
    S --> R
    K --> T
    T --> R
    A --> R
    R --> M
    A -.同名高优先级.-> H
    K -.同名高优先级.-> H
```

## 2. 关键数据结构

### 2.1 三类接口对照

| 维度 | akcipher | kpp | sig |
| ---- | -------- | --- | --- |
| tfm 句柄 | `struct crypto_akcipher`(`reqsize` + `base`,`include/crypto/akcipher.h:46`) | `struct crypto_kpp`(`reqsize` + `base`,`include/crypto/kpp.h:48`) | `struct crypto_sig`(仅 `base`,`include/crypto/sig.h:18`) |
| 请求对象 | `struct akcipher_request`:`base`、`src`/`dst` scatterlist、`src_len`/`dst_len`、`__ctx[]`(`include/crypto/akcipher.h:30`) | `struct kpp_request`,字段同上(`include/crypto/kpp.h:31`) | 无 |
| 算法回调 | `encrypt`/`decrypt`(req)、`set_pub_key`/`set_priv_key`(tfm, key, keylen)、`max_size`、`init`/`exit`(`include/crypto/akcipher.h:84`) | `set_secret`(tfm, buf, len)、`generate_public_key`/`compute_shared_secret`(req)、`max_size`、`init`/`exit`(`include/crypto/kpp.h:77`) | `sign`/`verify`(tfm, src, slen, dst/digest, dlen)、`set_pub_key`/`set_priv_key`、`key_size`、`digest_size`、`max_size`、`init`/`exit`(`include/crypto/sig.h:53`) |
| 注册 | `crypto/akcipher.c:135(crypto_register_akcipher)` | `crypto/kpp.c:112(crypto_register_kpp)` | `crypto/sig.c:137(crypto_register_sig)` |
| 分配 | `crypto/akcipher.c:108(crypto_alloc_akcipher)` | `crypto/kpp.c:82(crypto_alloc_kpp)` | `crypto/sig.c:80(crypto_alloc_sig)` |
| 实例/spawn | `akcipher_instance`/`crypto_akcipher_spawn`(`include/crypto/internal/akcipher.h:13`/`:24`),`crypto/akcipher.c:157(akcipher_register_instance)` | `kpp_instance`/`crypto_kpp_spawn`(`include/crypto/internal/kpp.h:20`/`:41`),`crypto/kpp.c:127(kpp_register_instance)` | `sig_instance`/`crypto_sig_spawn`(`include/crypto/internal/sig.h:13`/`:24`),`crypto/sig.c:156(sig_register_instance)` |
| 同步入口 | `crypto_akcipher_sync_encrypt/decrypt()`(`crypto/akcipher.c:214`/`:232`) | 无专门包装;调用者用 `crypto_wait_req()` 等待 | 本身即同步 |
| 典型名字 | `rsa`、`pkcs1pad(rsa)` | `dh`、`ffdhe2048(dh)`、`ecdh-nist-p256` | `pkcs1(rsa,sha256)`、`ecdsa-nist-p256`、`x962(ecdsa-nist-p256)`、`p1363(ecdsa-nist-p384)`、`ecrdsa`、`mldsa65` |

两点说明:(1)本版本的 `include/crypto/akcipher.h` 里**没有** `crypto_akcipher_sign()/verify()`,签名/验证统一走 sig API;(2)kpp 没有 `crypto_kpp_set_params()`,参数与私钥一起装进 `set_secret()` 的包里;`include/crypto/internal/` 下也没有 `dh.h`/`ecdh.h`/`ecdsa.h`,公开助手在 `include/crypto/dh.h`、`include/crypto/ecdh.h`,ECDSA 共用的内部定义在 `include/crypto/internal/ecc.h`。

### 2.2 请求对象与算法回调

`struct akcipher_alg`(`include/crypto/akcipher.h:84`)的回调是 `encrypt`/`decrypt`(`struct akcipher_request *`)、`set_pub_key`/`set_priv_key`(tfm + BER 密钥指针 + 长度)、`max_size`、`init`/`exit`,末尾是 `struct crypto_alg base`;`struct kpp_alg`(`include/crypto/kpp.h:77`)则是 `set_secret`、`generate_public_key`、`compute_shared_secret`、`max_size`、`init`/`exit`。两类请求对象的 `dst_len` 语义相同:"输入:dst 缓冲区大小,输出:结果实际长度";缓冲区不够时实现应把它改成所需大小并返回 `-EOVERFLOW`(pkcs1pad 即如此,见 §3.4)。`include/crypto/akcipher.h:182(akcipher_request_alloc)`按 `sizeof(*req) + reqsize` 分配,`include/crypto/akcipher.h:236(akcipher_request_set_crypt)`填 src/dst/长度;kpp 用 `include/crypto/kpp.h:232(kpp_request_set_input)`/`include/crypto/kpp.h:249(kpp_request_set_output)`。

所有 KPP 私钥包都以一个 4 字节头开始,用于区分协议(`include/crypto/kpp.h:270`):

```c
enum {
	CRYPTO_KPP_SECRET_TYPE_UNKNOWN,
	CRYPTO_KPP_SECRET_TYPE_DH,
	CRYPTO_KPP_SECRET_TYPE_ECDH,
};

struct kpp_secret {
	unsigned short type;
	unsigned short len;      /* 整个包的长度,含头 */
};
```

DH 包 = 头 + `key_size`/`p_size`/`g_size`(3 个 `int`)+ key + p + g(`crypto/dh_helper.c:40(crypto_dh_encode_key)`);ECDH 包 = 头 + `key_size`(`unsigned short`)+ key(`crypto/ecdh_helper.c:33(crypto_ecdh_encode_key)`)。包的布局不是 ABI,只要求编解码两端一致。

### 2.3 `struct sig_alg`

`include/crypto/sig.h:53`:

```c
struct sig_alg {
	int (*sign)(struct crypto_sig *tfm, const void *src, unsigned int slen,
		    void *dst, unsigned int dlen);           /* 返回签名长度 */
	int (*verify)(struct crypto_sig *tfm, const void *src, unsigned int slen,
		      const void *digest, unsigned int dlen); /* 0 或负错误码 */
	int (*set_pub_key)(struct crypto_sig *tfm, const void *key, unsigned int keylen);  /* 必选 */
	int (*set_priv_key)(struct crypto_sig *tfm, const void *key, unsigned int keylen);
	unsigned int (*key_size)(struct crypto_sig *tfm);      /* 位,必选 */
	unsigned int (*digest_size)(struct crypto_sig *tfm);   /* 字节,可选 */
	unsigned int (*max_size)(struct crypto_sig *tfm);      /* 最大签名长度,可选 */
	/* init / exit / base 省略 */
};
```

`verify` 的 `src` 是签名、`digest` 是待比较的数据;对 RSASSA-PKCS1/ECDSA/ECRDSA,`digest` 是调用者**已经算好的摘要**,对 ML-DSA 则是**原始消息**(pure ML-DSA 内部再做 SHAKE,见 §3.9)。

### 2.4 实例与 spawn

三个 `*_instance` 都用同样的 union 技巧让 `crypto_instance` 与 `*_alg` 在 `base` 字段处重叠(`include/crypto/internal/akcipher.h:13(akcipher_instance)`、`include/crypto/internal/kpp.h:20(kpp_instance)`、`include/crypto/internal/sig.h:13(sig_instance)`):`include/crypto/internal/akcipher.h:80(akcipher_crypto_instance)`用 `container_of(&inst->alg.base, struct crypto_instance, alg)` 转换,`include/crypto/internal/kpp.h:105(kpp_crypto_instance)`直接返回 `&inst->s.base`,sig 同 akcipher(`include/crypto/internal/sig.h:66(sig_crypto_instance)`)。模板私有的上下文放在实例末尾,通过 `include/crypto/internal/akcipher.h:98(akcipher_instance_ctx)`、`include/crypto/internal/kpp.h:144(kpp_instance_ctx)`、`include/crypto/internal/sig.h:72(sig_instance_ctx)`取回;运行期从 tfm 反查实例用 `include/crypto/internal/akcipher.h:92(akcipher_alg_instance)`、`include/crypto/internal/kpp.h:128(kpp_alg_instance)`、`include/crypto/internal/sig.h:61(sig_alg_instance)`。

### 2.5 算法侧的密钥与上下文结构

| 结构体 | 定义位置 | 内容 |
| ------ | -------- | ---- |
| `struct rsa_key` | `include/crypto/internal/rsa.h:32` | 指向输入 BER 缓冲内部的 `n/e/d/p/q/dp/dq/qinv` 指针与长度;仅在 set_key 期间有效 |
| `struct rsa_mpi_key` | `crypto/rsa.c:16` | tfm 上下文:上述 8 个分量的 MPI |
| `struct pkcs1pad_ctx` / `struct rsassa_pkcs1_ctx` | `crypto/rsa-pkcs1pad.c:19` / `crypto/rsassa-pkcs1.c:148` | `child`(`crypto_akcipher *`)+ `key_size`(模数字节数) |
| `struct dh` / `struct dh_ctx` | `include/crypto/dh.h:32` / `crypto/dh.c:17` | 前者是 `key/p/g` 与三个长度;后者是 MPI `p/g/xa` |
| `struct ecdh` / `struct ecdh_ctx` | `include/crypto/ecdh.h:37` / `crypto/ecdh.c:16` | 前者 `key` + `key_size`;后者 `curve_id`、`ndigits`、`private_key[ECC_MAX_DIGITS]` |
| `struct ecc_curve` / `struct ecc_point` | `include/crypto/ecc_curve.h:36` / `:16` | 曲线参数 `name/nbits/g/p/n/a/b`;点 `x/y`(u64 数组)+ `ndigits` |
| `struct ecdsa_raw_sig` | `include/crypto/internal/ecc.h:52` | `r[ECC_MAX_DIGITS]`、`s[ECC_MAX_DIGITS]`,sig 模板与裸 ECDSA 算法之间的签名格式 |
| `struct ecc_ctx` | `crypto/ecdsa.c:13` | `curve_id`、`curve`、`pub_key_set`、公钥点 |
| `struct ecrdsa_ctx` | `crypto/ecrdsa.c:33` | 算法/曲线/摘要 OID、`curve`、`digest_len`、公钥点 |
| `struct crypto_mldsa_ctx` | `crypto/mldsa.c:10` | 按最大参数集预留的 `pk[]`、`pk_len`、`strength`、`key_set` |

## 3. 核心流程

### 3.1 注册:三个类型前端

```text
crypto_register_akcipher(alg)         crypto/akcipher.c:135
  ├─ encrypt/decrypt/set_priv_key 为空 → 填 akcipher_default_op/-set_key(返回 -ENOSYS)   :124/:129
  ├─ akcipher_prepare_alg():cra_type = &crypto_akcipher_type,类型位置 0x06              :115
  └─ crypto_register_alg()             crypto/algapi.c:430
crypto_register_kpp(alg)               crypto/kpp.c:112   kpp_prepare_alg() 后直接注册,无默认回调
crypto_register_sig(alg)               crypto/sig.c:137
  ├─ sig_prepare_alg():sign/verify/set_priv_key 缺省填 -ENOSYS;set_pub_key、key_size 缺失 → -EINVAL  :111
  │   max_size/digest_size 缺省 = DIV_ROUND_UP_POW2(key_size, BITS_PER_BYTE)            :106
  └─ crypto_register_alg()
模板实例:akcipher_register_instance()/kpp_register_instance()/sig_register_instance()
  → 要求 inst->free 非空 → prepare_alg → crypto_register_instance()  crypto/algapi.c:664
```

三个 `crypto_type` 的 `tfmsize`/`algsize` 都是 `offsetof(…, base)`,因此 `crypto/algapi.c:844(crypto_spawn_tfm2)`用 `spawn->frontend->init_tfm()` 就能把子算法 tfm 初始化成正确类型。`crypto/api.c:535(crypto_find_alg)`把前端的 `maskclear/maskset/type` 叠加到调用者的 type/mask 上。一个值得注意的差异:akcipher 的 `maskset` 是 `CRYPTO_ALG_TYPE_AHASH_MASK`(0x0e,`crypto/akcipher.c:21`、`:93`),kpp/sig 用完整的 `CRYPTO_ALG_TYPE_MASK`(0x0f)。推论:akcipher 查找时类型最低位不参与比较,`(0x07 ^ 0x06) & 0x0e == 0`,sig 算法在类型位上也能通过 akcipher 的筛选——所以 akcipher 与 sig 只能靠**算法名**区分,不能靠类型。另外 `set_pub_key` 与 `max_size` 没有默认实现,注册时也不校验(`crypto/akcipher.c:135-149`),未提供而调用的后果是空指针解引用;sig 则在注册时显式拒绝。

模板由算法模块 `module_init` 一并注册:`crypto/rsa.c:401(rsa_init)`注册 `rsa` + `rsa_pkcs1pad_tmpl` + `rsassa_pkcs1_tmpl`;`ecdsa_init()` 注册四个裸算法 + `ecdsa_x962_tmpl` + `ecdsa_p1363_tmpl`;`crypto/dh.c:892(dh_init)`注册 `dh` + 五个 `ffdhe*` 模板(`crypto/dh.c:857`,需 `CONFIG_CRYPTO_DH_RFC7919_GROUPS`)。实例名由 `crypto_inst_setname()` 按 `"%s(%s)"` 生成(`crypto/algapi.c:948`),pkcs1pad/pkcs1 则手工拼成 `pkcs1pad(%s)`、`pkcs1(%s,%s)`。

### 3.2 akcipher:分配、装钥、运算与同步包装

```text
crypto_alloc_akcipher("pkcs1pad(rsa)", 0, 0)   → crypto_alloc_tfm() → crypto_akcipher_init_tfm()  crypto/akcipher.c:61
crypto_akcipher_set_pub_key()/set_priv_key()   include/crypto/akcipher.h:348/:370  → alg->set_*_key(BER 密钥)
crypto_akcipher_maxsize()                      include/crypto/akcipher.h:258     → alg->max_size()
akcipher_request_alloc() + akcipher_request_set_crypt()/set_callback()
crypto_akcipher_encrypt()/decrypt()            include/crypto/akcipher.h:275/:292 → alg->encrypt/decrypt(req)
   ├─ 返回 0:同步完成
   └─ 返回 -EINPROGRESS/-EBUSY:完成时 req->base.complete(data, err),err 为最终结果
crypto_free_akcipher()                         include/crypto/akcipher.h:169
```

同步包装 `crypto_akcipher_sync_encrypt/decrypt()`(`crypto/akcipher.c:214`/`:232`)把线性缓冲区拼成单段 scatterlist、用 `crypto_wait_req()` 等待,见 §4.2。`decrypt` 版返回**明文长度**而不是 0(`crypto/akcipher.c:244`–`:247`),`encrypt` 版返回 0。

### 3.3 密钥格式与 ASN.1 解析

| 算法 | `set_*_key()` 收到的 blob | 解析代码 |
| ---- | ------------------------- | -------- |
| RSA(公钥) | DER `RsaPubKey ::= SEQUENCE { n INTEGER, e INTEGER }`(`crypto/rsapubkey.asn1`,RFC 8017 A.1.1) | `crypto/rsa_helper.c:162(rsa_parse_pub_key)`→ `asn1_ber_decoder(&rsapubkey_decoder)` → 回调 `rsa_get_n()`/`rsa_get_e()`(`:16`/`:46`) |
| RSA(私钥) | DER `RsaPrivKey ::= SEQUENCE { version, n, e, d, prime1, prime2, exponent1, exponent2, coefficient }`(`crypto/rsaprivkey.asn1`,RFC 8017 A.1.2 的 RSAPrivateKey,无 otherPrimeInfos) | `crypto/rsa_helper.c:181(rsa_parse_priv_key)`→ `rsa_get_d/p/q/dp/dq/qinv()`(`:61`–`:136`) |
| ECRDSA | `EcrdsaPubKey ::= OCTET STRING`(原始公钥点)+ 尾随 `algo`(u32)+ `paramlen`(u32)+ `AlgorithmIdentifier.parameters`(`EcrdsaParams ::= SEQUENCE { curve OID, digest OID OPTIONAL }`) | `crypto/ecrdsa.c:183(ecrdsa_set_pub_key)`先解 OCTET STRING,再从 `key + keylen` 读出 OID/参数并解 `ecrdsa_params_decoder` |
| ECDSA | `0x04 || X || Y` 未压缩点(RFC 5480),无 OID | `crypto/ecdsa.c:122(ecdsa_set_pub_key)`,曲线由算法名决定 |
| ML-DSA | 裸公钥,长度必须精确等于 1312/1952/2592 | `crypto/mldsa.c:56(crypto_mldsa_set_pub_key)` |

ASN.1 解码器由构建系统从 `.asn1` 文件生成(`crypto/Makefile:44`–`:46`、`:56`、`:186`–`:188`)。`rsa_get_*()` 回调**只记录指向输入缓冲的指针**(`key->n = value`,`crypto/rsa_helper.c:40`),不拷贝;`struct rsa_key` 仅在 `set_key` 调用期间有效,`crypto/rsa.c:269(rsa_set_pub_key)`随即用 `lib/crypto/mpi/mpicoder.c:36(mpi_read_raw_data)`转成 MPI 存入 tfm 上下文,之后原始缓冲可以释放。`rsa_get_n()` 在 FIPS 模式下要求去掉前导零后 ≥ 256 字节(`crypto/rsa_helper.c:27`–`:34`);`crypto/rsa.c:217(rsa_check_key_length)`只接受 512/1024/1536/2048/3072/4096 位,前三档在 `fips_enabled` 时拒绝;`rsa_check_exponent_fips()`(`:235`)要求 e 为奇数且 2^16 < e < 2^256。对端公钥参数尾随在密钥后的布局由 `crypto/asymmetric_keys/public_key.c:164(pkey_pack_u32)` 打包,X.509 侧在 `x509_cert_parse()`(`crypto/asymmetric_keys/x509_cert_parser.c:61`,`:101`–`:112`)中填充。

### 3.4 RSA:裸运算、PKCS#1 v1.5 加密与 RSASSA-PKCS1 签名

**裸 RSA**(`rsa`,`rsa-generic`,优先级 100,`crypto/rsa.c:385`)。`crypto/rsa.c:120(rsa_enc)`用 `mpi_read_raw_from_sgl()`(大端)读入 m,`crypto/rsa.c:51(_rsa_enc)`先调 `crypto/rsa.c:27(rsa_check_payload)`要求 1 < m < n-1(比 RFC 8017 更严,对齐 SP 800-56B),再 `mpi_powm(c, m, e, n)`;`crypto/rsa.c:159(rsa_dec)`走 `crypto/rsa.c:72(_rsa_dec_crt)`用 CRT 五参数做私钥运算(§4.3)。结果用 `lib/crypto/mpi/mpicoder.c:248(mpi_write_to_sgl)`写出:大端、左侧补零到 `dst_len`,`dst_len` 小于模数字节数返回 `-EOVERFLOW`,`dst_len` 被改成所需值。`crypto/rsa.c:371(rsa_max_size)`返回 `mpi_get_size(n)`,即模数字节数。pkcs1pad 与 rsassa-pkcs1 两个模板都要求子算法 `cra_name == "rsa"`(`crypto/rsa-pkcs1pad.c:310(pkcs1pad_create)`、`crypto/rsassa-pkcs1.c:355(rsassa_pkcs1_create)` 内的检查),因此硬件 `rsa`(qat/hpre/ccp/starfive)会被自动选用。

**PKCS#1 v1.5 加密模板 `pkcs1pad(rsa)`**(`crypto/rsa-pkcs1pad.c`)。`set_key` 直接转给子 RSA 并用 `include/crypto/internal/rsa.h:60(rsa_set_key)`记录模数长度;`max_size` 即使对解密也返回 `key_size`(`crypto/rsa-pkcs1pad.c:50(pkcs1pad_get_max_size)`)。加密时在 `key_size - 1` 字节的缓冲里拼 `EM = 0x02 || PS || 0x00 || M`,PS 为非零随机字节、至少 8 字节(§4.4);因为输入只有 `key_size - 1` 字节,天然满足 m < n,不需要前导 0x00。子算法输出可能不足 `key_size`(前导零被 MPI 剥掉),`crypto/rsa-pkcs1pad.c:75(pkcs1pad_encrypt_complete)`负责左补零并置 `dst_len = key_size`。解密要求 `src_len == key_size`,先把结果解到临时缓冲,`crypto/rsa-pkcs1pad.c:175(pkcs1pad_decrypt_complete)`再检查:可选前导 0x00、首字节必须是 0x02、分隔 0x00 的位置 ≥ 9、之后的内容拷回 `dst`,`dst_len` 更新为明文长度;格式错误统一返回 `-EINVAL`。

**RSASSA-PKCS1 签名模板 `pkcs1(rsa,<hash>)`**(`crypto/rsassa-pkcs1.c`,sig 类型)。它与 pkcs1pad 是**同一个 EMSA-PKCS1-v1_5 编码族的两个分支**:加密用 `0x02` 块类型 + 随机填充,签名用 `0x01` 块类型 + `0xFF` 填充 + DigestInfo。签名 = 用私钥对 `key_size - 1` 字节的 `EM = 0x01 || FF…FF || 00 || prefix || H` 做 RSA 私钥运算,代码复用 `crypto_akcipher_sync_decrypt()`(§4.5);验证 = 公钥运算(`crypto_akcipher_encrypt`,`:255`)后解析块、用 `crypto_memneq()` 比较 DigestInfo 前缀(`:287`)、`memcmp()` 比较摘要,不匹配返回 `-EKEYREJECTED`,编码格式错返回 `-EBADMSG`。DigestInfo 前缀表在 `hash_prefixes[]`(`:96`),覆盖 md5/sha1/rmd160/sha224–512/sha3-256/384/512,以及 `none`——为 TLS 1.1 及更早、IKEv1 这类不带 DigestInfo 的老协议保留(`rsassa_pkcs1_invalid_hash_len`,`:125`,用前缀最后一个字节校验摘要长度)。`key_size` 返回位数(`:300`),`max_size`/`digest_size` 未设置,取默认值 = 模数字节数。

### 3.5 DH:`set_secret`、公钥与共享秘密、FFDHE 与硬件回退

```text
调用者                                           crypto/dh.c
struct dh params = { .key, .key_size, .p, .p_size, .g, .g_size }
buf[crypto_dh_key_len(&params)]  ← crypto_dh_encode_key()      crypto/dh_helper.c:40
crypto_kpp_set_secret(tfm, buf, len)                            include/crypto/kpp.h:290
  └─ dh_set_secret()                                   :71
      ├─ crypto_dh_decode_key()  crypto/dh_helper.c:94  key_size ≤ p_size、g_size ≤ p_size、p ≠ 0
      ├─ dh_set_params()          :55  p ≥ 1536 bit(FIPS 下 ≥ 2048,:47);p、g → MPI
      └─ xa = mpi_read_raw_data(key)
crypto_kpp_maxsize() = mpi_get_size(p)                           :251
kpp_request_set_output(req, dst, crypto_kpp_maxsize())
crypto_kpp_generate_public_key(req)(src = NULL)                 → dh_compute_value()  :167  base = g
crypto_kpp_compute_shared_secret(req)(src = 对端 y)             → dh_compute_value()        base = y
```

`dh_compute_value()` 对两种操作一视同仁:`val = base^xa mod p`(`crypto/dh.c:36(_compute_val)`),再 `mpi_write_to_sgl()` 左补零写到 `dst_len`(通常取 `maxsize`,即 p 的字节数,所以 DH 的共享秘密是**固定长度**的)。FIPS 模式额外做三件事:对端公钥要满足 2 ≤ y ≤ p-2 且 y^q mod p = 1(q = (p-1)/2,`crypto/dh.c:107(dh_is_pubkey_valid)`);共享秘密 z 不能是 ≤ 1 或 p-1(SP800-56A 5.7.1.1);自己生成的公钥若未通过检查则返回 `-EAGAIN`。

**FFDHE 模板 `ffdhe2048(dh)` … `ffdhe8192(dh)`**:`crypto/dh.c:545(__dh_safe_prime_create)`spawn 一个由模板参数指定的 KPP 算法(必须叫 `dh`),实例上下文记录内置安全素数表(`crypto/dh.c:611` 起,含 `max_strength` 与 `p`)。`crypto/dh.c:451(dh_safe_prime_set_secret)`接受 `buffer == NULL` 或只含 key 的包(不允许带 p/g),填入内置 p 和 g = 2,若没有 key 则按 SP800-56A 5.6.1.1.1/5.6.1.1.3 用 `crypto_stdrng_get_bytes()` 生成私钥(`crypto/dh.c:350(dh_safe_prime_gen_privkey)`),重新编码成 DH 包后转交给子 tfm;`generate_public_key`/`compute_shared_secret` 只是转发(`crypto/dh.c:524(dh_safe_prime_generate_public_key)`/`crypto/dh.c:531(dh_safe_prime_compute_shared_secret)`)。NVMe 认证就是这样用的:`crypto_alloc_kpp("ffdhe2048(dh)")` + `crypto_kpp_set_secret(tfm, NULL, 0)`(`drivers/nvme/common/auth.c:45`–`:53`、`:384`)。

**硬件实现**:Intel QAT 注册 `qat-dh`(优先级 1000,`CRYPTO_ALG_NEED_FALLBACK`,`drivers/crypto/intel/qat/qat_common/qat_asym_algs.c:1329`–`:1334`),`qat_dh_set_secret()`(`:475`)只接受 p 为 1536/2048/3072/4096 位(`qat_dh_check_params_length`,`:416`),其余长度置 `fallback` 并转给软件子 tfm;Hisilicon HPRE 注册 `hpre-dh`(`drivers/crypto/hisilicon/hpre/hpre_crypto.c:1716`)。两者 `cra_name` 都是 `dh`,所以 `ffdhe*(dh)` 和 `crypto_alloc_kpp("dh")` 都会按优先级拿到硬件实现。`security/keys/dh.c:210` 是 KEYCTL_DH_COMPUTE 的入口。

### 3.6 ECDH:`set_secret`、公钥生成与共享秘密

三个裸算法 `ecdh-nist-p192/256/384`(`crypto/ecdh.c:141`/`:166`/`:191`),曲线在 tfm 初始化时由 `ecdh_nist_p*_init_tfm()` 写入 `curve_id`/`ndigits`;没有 P-521 的 ECDH。`ecdh_set_secret()`(`:26`,§4.7)解 ECDH 包,私钥为空就 `ecc_gen_privkey()` 随机生成,否则按大端转成 vli 并用 `ecc_is_key_valid()` 校验范围 [2, n-3]。

`ecdh_compute_value()`(`:55`)同样用 `req->src` 区分两种操作:

- **生成公钥**(`src == NULL`):`crypto/ecc.c:1612(ecc_make_pub_key)`算 d·G,顺带做 SP800-56A 5.6.2.1.3 的公钥自检;输出 `X || Y`,各 `ndigits*8` 字节大端,**不带** `0x04` 前缀,共 `crypto/ecdh.c:123(ecdh_max_size)` = 2·ndigits·8 字节。
- **共享秘密**(`src` = 对端 `X || Y`):长度必须精确等于 `2·ndigits·8`,拷入后 `crypto/ecc.c:1708(crypto_ecdh_shared_secret)`做部分公钥校验、用随机 `rand_z` 做射影坐标随机化的点乘,只取结果点的 **x 坐标**作为秘密;输出被截到 `min(nbytes, dst_len)`。

消费者:蓝牙 `net/bluetooth/ecdh_helper.c`、TPM2 `crypto_alloc_kpp("ecdh-nist-p256", CRYPTO_ALG_INTERNAL, 0)`(`drivers/char/tpm/tpm2-sessions.c:515`)。FIPS 模式下 `ecc_get_curve()` 对 P-192 返回 NULL(`crypto/ecc.c:53`–`:58`),所以 p192 的 tfm 初始化会失败。

### 3.7 ECC 核心:`crypto/ecc.c`

本节未写文件名的行号均指 `crypto/ecc.c`。

- **表示**:多精度整数是 `u64` 数组(vli,variable-length integer),低位字在前;`ECC_MAX_DIGITS` = 9(P-521),`ECC_DIGITS_TO_BYTES_SHIFT` = 3(`include/crypto/internal/ecc.h:33`–`:39`)。`crypto/ecc.c:71(ecc_digits_from_bytes)`把大端字节串转成 vli,`vli_from_be64()`/`vli_from_le64()`(`:203`/`:213`)按 64 位字转换。
- **曲线**:`struct ecc_curve { name, nbits, g, p, n, a, b }`;NIST 曲线常量在 `crypto/ecc_curve_defs.h`(如 `crypto/ecc_curve_defs.h:18(nist_p192)`),`crypto/ecc.c:53(ecc_get_curve)`按 id 查表,`ecc_get_curve25519()`(`:47`)单独返回 `ecc_25519`。ECRDSA 的 GOST 曲线不在这张表里,而在 `crypto/ecrdsa_defs.h`(按 OID 选用,见 §3.8)。
- **模约减**:`vli_mod_mult_fast()`(`:1037`)先 `vli_mult()`(`:440`)再做 `vli_mmod_fast()`(`:978`):非 NIST 曲线按素数形状选 `vli_mmod_special()`(`:576`,伪梅森素数)或 `vli_mmod_special2()`(`:610`,curve25519),否则 Barrett 约减(`:709`);NIST 曲线有 192/256/384/521 四个专用快速路径(`:735`、`:762`、`:845`、`:956`)。对群阶 n 的乘法用通用的 `vli_mod_mult_slow()`(`:1026`),模逆 `vli_mod_inv()`(`:1061`)是二进制扩展欧几里得。
- **点运算**:倍点用 Jacobian 坐标 `ecc_point_double_jacobian()`(`:1151`);点加用 co-Z 形式 `xycz_add()`/`xycz_add_c()`(`:1253`/`:1296`),`apply_z()`(`:1216`)把射影坐标换算回仿射。`ecc_point_mult()`(`:1351`)是 micro-ecc 风格的"双累加器"标量乘:把标量 k 或 k+n 中带进位的那个选为实际标量(`vli_add(sk[0], scalar, curve->n)`,`:1366`),保证扫描固定的位数且最高位为 1;`initial_z` 用于射影随机化(ECDH 共享秘密用它)。`ecc_point_mult_shamir()`(`:1449`)一次算出 u1·P + u2·Q,供 ECDSA/ECRDSA 验证使用。
- **密钥校验**:`ecc_is_pubkey_valid_partial()`(`:1649`,SP800-56A 5.6.2.3.4:非零点、坐标在 [1, p-1]、在曲线上)、`ecc_is_pubkey_valid_full()`(`:1682`,再加 n·Q = O)、`ecc_gen_privkey()`(`:1573`,用 stdrng 做拒绝采样,范围 [2, n-3])。

### 3.8 ECDSA 与 ECRDSA:只做验证

**ECDSA**:四个裸算法 `ecdsa-nist-p192/256/384/521`(`crypto/ecdsa.c:260`/`:237`/`:214`/`:191`)只填 `verify`、`set_pub_key`、`key_size`(位数)、`digest_size`(固定 `SHA512_DIGEST_SIZE`,`:173`),`sign`/`set_priv_key` 由 `sig_prepare_alg()` 补成 `-ENOSYS`。`ecdsa_verify()`(`:66`)要求 `src` 是 `struct ecdsa_raw_sig`(r、s 各 `ECC_MAX_DIGITS` 个 u64),把摘要按大端截到 `ndigits*8` 字节后调 `_ecdsa_verify()`(`:23`,§4.8):u1 = h·s⁻¹,u2 = r·s⁻¹,R = u1·G + u2·Q,比较 R.x mod n 与 r。

签名有**两种外部编码**,由两个 sig 模板负责,它们与裸算法之间的内部格式都是 `ecdsa_raw_sig`:

| 编码 | 模板 | 签名字节布局 | 解析代码 | `max_size` |
| ---- | ---- | ----------- | -------- | ---------- |
| DER(X9.62 / SEC1 / RFC 5480 `ECDSA-Sig-Value`) | `x962(ecdsa-nist-pXXX)`,`crypto/ecdsa-x962.c:232` | `SEQUENCE { r INTEGER, s INTEGER }`(`crypto/ecdsasignature.asn1`),r、s 各带可能的前导 0x00 | `asn1_ber_decoder()` → `ecdsa_get_signature_r/s()`(`:58`/`:67`)→ `ecdsa_get_signature_rs()`(`:29`,§4.9) | `1 + (len ≥ 128) + 1 + 2·(keybytes + 2 (+1))`(`:102`) |
| P1363(IEEE P1363 / TLS 1.3 的 raw 格式) | `p1363(ecdsa-nist-pXXX)`,`crypto/ecdsa-p1363.c:155` | `r || s`,各恰好 `ceil(keybits/8)` 字节大端,无标签与长度 | `ecdsa_p1363_verify()`(`:19`)直接按长度切两半 | `2·ceil(keybits/8)`(`:45`) |

两个模板都要求子算法名以 `ecdsa` 开头(`crypto/ecdsa-x962.c:202`、`crypto/ecdsa-p1363.c:125`),公钥原样转发给子算法。`crypto/asymmetric_keys/public_key.c:134` 按 `"%s(%s)"` 选用 `x962(...)` 或 `p1363(...)`;证书里密钥算法是 `ecdsa-nist-*`,签名算法却写作 `ecdsa`,二者允许不匹配(`crypto/asymmetric_keys/public_key.c:399`–`:405`)。

**ECRDSA**(GOST R 34.10-2012 / RFC 7091,`crypto/ecrdsa.c`):单个算法 `ecrdsa`(`:262`),只做验证。`ecrdsa_set_pub_key()`(`:183`)从 OID 推出摘要(`OID_gost2012PKey256` → `streebog256`,`…512` → `streebog512`)与曲线(`get_curve_by_oid()`,`:46`:cp256a/b/c、tc512a/b),要求摘要长度、曲线阶长度、公钥长度(小端 x||y)三者匹配。验证 `ecrdsa_verify()`(`:70`):签名是大端 `s || r`(注意 s 在前),摘要是**小端**(`vli_from_le64`),e = h mod q(为 0 时置 1),v = e⁻¹ mod q,z1 = s·v,z2 = −r·v,C = z1·P + z2·Q(`ecc_point_mult_shamir`),R = C.x mod q 与 r 比较。

### 3.9 ML-DSA:后量子签名验证(FIPS 204)

`crypto/mldsa.c` 注册 `mldsa44`/`mldsa65`/`mldsa87` 三个 sig 算法(`crypto_mldsa_algs[]`,`:125`,驱动名 `*-lib`,优先级 5000);`sign` 与 `set_priv_key` 都返回 `-EOPNOTSUPP`(`:19`/`:71`)。参数集(`include/crypto/mldsa.h:13`–`:25`):

| 算法 | 公钥字节 | 签名字节 | k × l(矩阵 A) | c~ 长度 | τ | γ1 |
| ---- | ------- | ------- | ------------ | ------- | - | -- |
| `mldsa44` | 1312 | 2420 | 4 × 4 | 32 | 39 | 2^17 |
| `mldsa65` | 1952 | 3309 | 6 × 5 | 48 | 49 | 2^19 |
| `mldsa87` | 2592 | 4627 | 8 × 7 | 64 | 60 | 2^19 |

(k、l、c~、τ、γ1 取自 `lib/crypto/mldsa.c:82` 的 `mldsa_parameter_sets[]`,与 FIPS 204 第 4 节一致。)接口语义:`src` 是签名(长度必须精确匹配),`digest` 参数位置传的是**消息**本身——`lib/crypto/mldsa.c:528(mldsa_verify)`实现的是 pure ML-DSA、上下文串为空(FIPS 204 Algorithm 3)。流程:校验 pk/sig 长度 → 解码签名 `c~ || z || h`(`decode_z()`,`:313`;`decode_hint_vector()`,`:360`)→ 由 c~ 恢复挑战 `sample_in_ball()`(`:386`)并做 NTT(`ntt()`,`:224`)→ μ = H(tr || 0 || 0 || msg),其中 tr = H(pk)→ 对 A 的每一行 i 计算 w'≈ NTT(A)·NTT(z) − NTT(c)·NTT(t1·2^d),A 的元素由 `rej_ntt_poly()`(`:414`)从 ρ 即时展开,再做 `invntt_and_mul_2_32()`(`:249`)、`use_hint_elem()`(`:484`)、`encode_w1()`(`:505`)并喂给 SHAKE → 比较重新算出的 c~' 与签名里的 c~,不同返回 `-EKEYREJECTED`。`crypto/asymmetric_keys/public_key.c:145`–`:153` 允许 `hash_algo` 为 `none` 或 `sha512`。

一个注意点:`crypto/mldsa.c:39(crypto_mldsa_key_size)`返回的是公钥**字节数**(如 1312),而 `include/crypto/sig.h:131` 的注释和其他实现(`rsassa_pkcs1_key_size` 返回位数,`ecdsa_key_size` 返回 `curve->nbits`)都以**位**为单位;`crypto/asymmetric_keys/public_key.c:217` 直接把它当作 `key_size` 位上报。推测这是实现疏漏,使用 `crypto_sig_keysize()` 时需按算法区分。

### 3.10 MPI 大数库

`lib/crypto/mpi/` 是来自 GnuPG 的多精度整数库,由 `CONFIG_MPILIB`(`lib/Kconfig:453`)编入,`CRYPTO_RSA`/`CRYPTO_DH` 都 `select MPILIB`。RSA 用 `mpi_read_raw_data()`/`mpi_read_raw_from_sgl()`(`lib/crypto/mpi/mpicoder.c:36`/`:331`)导入、`mpi_powm()`(`lib/crypto/mpi/mpi-pow.c:26`,带 Karatsuba 乘法的模幂)、`mpi_mulm()`/`mpi_addm()`(`lib/crypto/mpi/mpi-mul.c:106`/`lib/crypto/mpi/mpi-add.c:108`)做 CRT、`lib/crypto/mpi/mpicoder.c:248(mpi_write_to_sgl)`导出;DH 用 `mpi_powm()`、`lib/crypto/mpi/mpi-bit.c:105(mpi_rshift)`和比较函数。ECC 不用 MPI,用 `crypto/ecc.c` 自己的定长 vli;ML-DSA 用 `s32` 系数的多项式环。

## 4. 关键代码走读

### 4.1 `sig_prepare_alg()`:`crypto/sig.c:111`

```c
	if (!alg->sign)
		alg->sign = sig_default_sign;             /* -ENOSYS */
	if (!alg->verify)
		alg->verify = sig_default_verify;         /* -ENOSYS */
	if (!alg->set_priv_key)
		alg->set_priv_key = sig_default_set_key;  /* -ENOSYS */
	if (!alg->set_pub_key)
		return -EINVAL;                           /* 必选 */
	if (!alg->key_size)
		return -EINVAL;                           /* 必选 */
	if (!alg->max_size)
		alg->max_size = sig_default_size;         /* ceil(key_size / 8) */
	if (!alg->digest_size)
		alg->digest_size = sig_default_size;
	base->cra_type = &crypto_sig_type;
	base->cra_flags &= ~CRYPTO_ALG_TYPE_MASK;
	base->cra_flags |= CRYPTO_ALG_TYPE_SIG;
```

要点:验证专用算法(ECDSA/ECRDSA/ML-DSA)只需提供 `verify` + `set_pub_key` + `key_size`;`sig_default_size()`(`:106`)用 `crypto_sig_keysize()` 推导最大签名长度,这也是 RSA/ML-DSA 不单独设置 `max_size` 的原因。

### 4.2 `crypto_akcipher_sync_prep()`:同步包装如何拼请求,`crypto/akcipher.c:167`

```c
	mlen = max(data->slen, data->dlen);
	len = sizeof(*req) + reqsize + mlen;
	if (len < mlen)
		return -EOVERFLOW;
	req = kzalloc(len, GFP_KERNEL);   /* 请求 + 算法上下文 + 输入输出缓冲,一次分配 */
	/* ... */
	buf = (u8 *)(req + 1) + reqsize;
	data->buf = buf;
	memcpy(buf, data->src, data->slen);

	sg = &data->sg;
	sg_init_one(sg, buf, mlen);
	akcipher_request_set_crypt(req, sg, sg, data->slen, data->dlen);   /* 同一段既读又写 */

	crypto_init_wait(&data->cwait);
	akcipher_request_set_callback(req, CRYPTO_TFM_REQ_MAY_SLEEP,
				      crypto_req_done, &data->cwait);
```

要点:缓冲区长度取 `max(slen, dlen)` 所以原地运算不会越界;完成回调固定为 `crypto/api.c:648(crypto_req_done)`,`crypto/akcipher.c:204(crypto_akcipher_sync_post)`用 `crypto_wait_req()` 等待后把结果从 `buf` 拷回调用者的 `dst`,并用 `kfree_sensitive()` 清除临时副本。签名(rsassa-pkcs1)、KEYCTL_PKEY 加解密(`crypto/asymmetric_keys/public_key.c:342`/`:348`)都走这条路。

### 4.3 `_rsa_dec_crt()`:CRT 私钥运算,`crypto/rsa.c:72`

```c
	if (rsa_check_payload(c, key->n))        /* 1 < c < n-1,SP 800-56B */
		return -EINVAL;
	/* ... m2、m12_or_qh = mpi_alloc(0) ... */
	/* (2i) m_1 = c^dP mod p */
	ret = mpi_powm(m_or_m1_or_h, c, key->dp, key->p);
	if (ret)
		goto err_free_mpi;
	/* (2i) m_2 = c^dQ mod q */
	ret = mpi_powm(m2, c, key->dq, key->q);
	if (ret)
		goto err_free_mpi;
	/* (2iii) h = (m_1 - m_2) * qInv mod p */
	ret = mpi_sub(m12_or_qh, m_or_m1_or_h, m2) ?:
	      mpi_mulm(m_or_m1_or_h, m12_or_qh, key->qinv, key->p);
	/* (2iv) m = m_2 + q * h */
	ret = ret ?:
	      mpi_mul(m12_or_qh, key->q, m_or_m1_or_h) ?:
	      mpi_addm(m_or_m1_or_h, m2, m12_or_qh, key->n);
err_free_mpi:
	mpi_free(m12_or_qh);
	mpi_free(m2);
	return ret;
```

要点:两次半尺寸模幂代替一次全尺寸模幂,速度约为 4 倍;`?:` 链在任一步出错时短路。这个函数也是 RSASSA-PKCS1 签名的实际执行者(`crypto_akcipher_sync_decrypt()` → `rsa_dec()` → 此处)。

### 4.4 `pkcs1pad_encrypt()`:构造 v1.5 加密块,`crypto/rsa-pkcs1pad.c:127`

```c
	if (req->src_len > ctx->key_size - 11)   /* PS ≥ 8 字节 + 2 个类型/结束字节 */
		return -EOVERFLOW;
	if (req->dst_len < ctx->key_size) {
		req->dst_len = ctx->key_size;    /* 告诉调用者需要多大 */
		return -EOVERFLOW;
	}
	req_ctx->in_buf = kmalloc(ctx->key_size - 1 - req->src_len, GFP_KERNEL);
	/* ... */
	ps_end = ctx->key_size - req->src_len - 2;
	req_ctx->in_buf[0] = 0x02;
	for (i = 1; i < ps_end; i++)
		req_ctx->in_buf[i] = get_random_u32_inclusive(1, 255);
	req_ctx->in_buf[ps_end] = 0x00;

	pkcs1pad_sg_set_buf(req_ctx->in_sg, req_ctx->in_buf,
			ctx->key_size - 1 - req->src_len, req->src);
	/* ... 子请求:in_sg → req->dst,src_len = key_size - 1 ... */
	err = crypto_akcipher_encrypt(&req_ctx->child_req);
	if (err != -EINPROGRESS && err != -EBUSY)
		return pkcs1pad_encrypt_complete(req, err);   /* 同步完成:左补零 */
	return err;
```

要点:填充串 PS 与消息 M 不拷贝,M 仍留在调用者的 `src` scatterlist 里,通过 `sg_chain()` 把 `in_sg` 与 `req->src` 串成两段链表交给子算法(`pkcs1pad_sg_set_buf()`,`:63`);子算法同步返回时直接走 complete 路径,异步时由回调在完成上下文中补零(用 `GFP_ATOMIC`,`:75`)。解密侧 `pkcs1pad_decrypt()`(`:242`)反过来复用输入、新分配输出缓冲,因为要对明文做格式检查而不能直接写进调用者缓冲区。

### 4.5 `rsassa_pkcs1_sign()`:EMSA-PKCS1-v1_5 编码 + 私钥运算,`crypto/rsassa-pkcs1.c:158`

```c
	if (rsassa_pkcs1_invalid_hash_len(slen, hash_prefix))   /* slen 必须等于前缀声明的摘要长度 */
		return -EINVAL;
	if (slen + hash_prefix->size > ctx->key_size - 11)
		return -EOVERFLOW;

	pad_len = ctx->key_size - slen - hash_prefix->size - 1;

	/* RFC 8017 sec 8.2.1 step 1 - EMSA-PKCS1-v1_5 encoding generation */
	in_buf = dst;
	memmove(in_buf + pad_len + hash_prefix->size, src, slen);
	memcpy(in_buf + pad_len, hash_prefix->data, hash_prefix->size);
	ps_end = pad_len - 1;
	in_buf[0] = 0x01;
	memset(in_buf + 1, 0xff, ps_end - 1);
	in_buf[ps_end] = 0x00;

	/* RFC 8017 sec 8.2.1 step 2 - RSA signature */
	err = crypto_akcipher_sync_decrypt(ctx->child, in_buf,
					   ctx->key_size - 1, in_buf, ctx->key_size);
	/* ... err < 0 返回错误;结果短于 key_size 时左补零;返回 ctx->key_size ... */
```

要点:`src` 是调用者算好的摘要;编码块直接在调用者的 `dst` 里就地构造,再用同步包装做私钥运算。与 §4.4 对比可见:签名块以 `0x01` 开头、填充全 `0xFF`、无随机性,因此同一摘要的签名是确定的;而加密块以 `0x02` 开头、填充随机。验证函数 `rsassa_pkcs1_verify()`(`:216`)是它的镜像:公钥运算后逐项检查 `0x00? 0x01 FF…FF 00 prefix digest`。

### 4.6 `dh_compute_value()`:一个函数两种用途,`crypto/dh.c:167`

```c
	if (req->src) {                        /* 对端公钥 → 共享秘密 */
		base = mpi_read_raw_from_sgl(req->src, req->src_len);
		/* ... */
		ret = dh_is_pubkey_valid(ctx, base);   /* 仅 FIPS 下做检查 */
		if (ret)
			goto err_free_base;
	} else {                               /* src == NULL → 自己的公钥 */
		base = ctx->g;
	}

	ret = _compute_val(ctx, base, val);    /* val = base^xa mod p */
	if (ret)
		goto err_free_base;

	if (fips_enabled) {
		/* 共享秘密:1 < z < p-1(SP800-56A 5.7.1.1);
		 * 公钥:dh_is_pubkey_valid(),失败返回 -EAGAIN ... */
	}

	ret = mpi_write_to_sgl(val, req->dst, req->dst_len, &sign);   /* 左补零到 dst_len */
	if (ret)
		goto err_free_base;
	if (sign < 0)
		ret = -EBADMSG;
err_free_base:
	if (req->src)
		mpi_free(base);
err_free_val:
	mpi_free(val);
	return ret;
```

要点:kpp 没有 `set_params`,p、g 随私钥一起在 `set_secret()` 时装好,所以每次运算只需一个"底数";底数为内置的 `g` 时不需要释放。`dst_len` 由调用者设为 `crypto_kpp_maxsize()`,`mpi_write_to_sgl()` 左补零,保证不同对端得到的共享秘密长度一致。

### 4.7 `ecdh_set_secret()`:`crypto/ecdh.c:26`

```c
	if (crypto_ecdh_decode_key(buf, len, &params) < 0 ||
	    params.key_size > sizeof(u64) * ctx->ndigits)
		return -EINVAL;

	memset(ctx->private_key, 0, sizeof(ctx->private_key));

	if (!params.key || !params.key_size)          /* 空 key:自动生成私钥 */
		return ecc_gen_privkey(ctx->curve_id, ctx->ndigits, ctx->private_key);

	ecc_digits_from_bytes(params.key, params.key_size, ctx->private_key, ctx->ndigits);

	if (ecc_is_key_valid(ctx->curve_id, ctx->ndigits,
			     ctx->private_key, params.key_size) < 0) {
		memzero_explicit(ctx->private_key, params.key_size);
		ret = -EINVAL;
	}
```

要点:私钥可以是"空"的——`crypto_ecdh_encode_key()` 允许 `key_size == 0`,此时算法自己用 stdrng 生成,调用者随后用 `generate_public_key()` 取公钥;私钥长度不得超过曲线位长,范围检查交给 `ecc_is_key_valid()`。蓝牙的 `net/bluetooth/ecdh_helper.c` 就是这种用法。

### 4.8 `_ecdsa_verify()`:`crypto/ecdsa.c:23`

```c
	/* 0 < r < n  and 0 < s < n */
	if (vli_is_zero(r, ndigits) || vli_cmp(r, curve->n, ndigits) >= 0 ||
	    vli_is_zero(s, ndigits) || vli_cmp(s, curve->n, ndigits) >= 0)
		return -EBADMSG;
	/* s1 = (s^-1) mod n */
	vli_mod_inv(s1, s, curve->n, ndigits);
	/* u1 = (hash * s1) mod n;u2 = (r * s1) mod n */
	vli_mod_mult_slow(u1, hash, s1, curve->n, ndigits);
	vli_mod_mult_slow(u2, r, s1, curve->n, ndigits);
	/* res = u1*G + u2 * pub_key */
	ecc_point_mult_shamir(&res, u1, &curve->g, u2, &ctx->pub_key, curve);
	/* res.x = res.x mod n (if res.x > order) */
	if (unlikely(vli_cmp(res.x, curve->n, ndigits) == 1))
		vli_sub(res.x, res.x, curve->n, ndigits);
	if (!vli_cmp(res.x, r, ndigits))
		return 0;
	return -EKEYREJECTED;
```

要点:r、s 越界属于"签名格式坏"(`-EBADMSG`),而点运算结果不匹配属于"签名无效"(`-EKEYREJECTED`),调用者可据此区分。`hash` 已由 `ecdsa_verify()`(`:66`)按大端截断到曲线长度;由于 NIST 曲线的 n 都略小于 2^nbits,这里只需减一次 n。

### 4.9 DER 与 P1363 的解析差异

`crypto/ecdsa-x962.c:29(ecdsa_get_signature_rs)`:

```c
	if (!value || !vlen || vlen > bufsize + 1)   /* bufsize = ndigits * 8 */
		return -EINVAL;
	/* vlen 可能比 bufsize 多 1 字节:INTEGER 为正且最高位为 1 时的前导 0 */
	if (vlen > bufsize) {
		if (*d == 0) {
			vlen -= 1;
			d++;
		} else {
			return -EINVAL;
		}
	}
	ecc_digits_from_bytes(d, vlen, dest, ndigits);
```

`crypto/ecdsa-p1363.c:19(ecdsa_p1363_verify)`:

```c
	if (slen != 2 * keylen)                     /* r、s 各定长 keylen 字节 */
		return -EINVAL;
	ecc_digits_from_bytes(src, keylen, sig.r, ndigits);
	ecc_digits_from_bytes(src + keylen, keylen, sig.s, ndigits);
	return crypto_sig_verify(ctx->child, &sig, sizeof(sig), digest, dlen);
```

要点:DER 编码里 INTEGER 的长度随数值变化(P-192/256/384 可能多一个前导 0,P-521 从不需要),所以 x962 的 `max_size` 要按最坏情况估算(`:102`);P1363 的 r、s 定长,长度检查只有一条,`max_size` 精确等于 2·keylen。两者最终都转成 `ecdsa_raw_sig` 交给同一个裸算法,因此同一把公钥可以配合两种编码模板使用。

## 5. 配置与开关

| Kconfig 选项 | 位置 | 作用 |
| ------------ | ---- | ---- |
| `CONFIG_CRYPTO_AKCIPHER` / `CRYPTO_AKCIPHER2` | `crypto/Kconfig:114`/`:110` | 编译 `crypto/akcipher.o`(`crypto/Makefile:36` 由 `AKCIPHER2` 控制);`AKCIPHER` 额外 `select CRYPTO_ALGAPI` |
| `CONFIG_CRYPTO_KPP` / `CRYPTO_KPP2` | `crypto/Kconfig:123`/`:119` | 编译 `crypto/kpp.o`(`crypto/Makefile:38`) |
| `CONFIG_CRYPTO_SIG` / `CRYPTO_SIG2` | `crypto/Kconfig:73`/`:78` | 编译 `crypto/sig.o`(`crypto/Makefile:37`);`CRYPTO_RSA`/`CRYPTO_ECDSA`/`CRYPTO_ECRDSA`/`CRYPTO_MLDSA` 都 `select CRYPTO_SIG` |
| `CONFIG_CRYPTO_RSA` | `crypto/Kconfig:278` | `rsa_generic`:`rsapubkey.asn1.o`、`rsaprivkey.asn1.o`、`rsa.o`、`rsa_helper.o`、`rsa-pkcs1pad.o`、`rsassa-pkcs1.o`(`crypto/Makefile:48`–`:54`);select `CRYPTO_AKCIPHER`、`CRYPTO_MANAGER`、`CRYPTO_SIG`、`MPILIB`、`ASN1` |
| `CONFIG_CRYPTO_DH` | `crypto/Kconfig:288` | `dh_generic` = `dh.o` + `dh_helper.o`;select `CRYPTO_KPP`、`MPILIB` |
| `CONFIG_CRYPTO_DH_RFC7919_GROUPS` | `crypto/Kconfig:295` | 启用 `ffdhe2048/3072/4096/6144/8192` 模板(`crypto/dh.c:611`–`:889`),否则模板数组为空 |
| `CONFIG_CRYPTO_ECC` | `crypto/Kconfig:307` | 隐藏选项,编译 `crypto/ecc.o`(`crypto/Makefile:174`);由 `CRYPTO_ECDH`/`CRYPTO_ECDSA`/`CRYPTO_ECRDSA` select |
| `CONFIG_CRYPTO_ECDH` | `crypto/Kconfig:310` | `ecdh_generic` = `ecdh.o` + `ecdh_helper.o`;select `CRYPTO_ECC`、`CRYPTO_KPP` |
| `CONFIG_CRYPTO_ECDSA` | `crypto/Kconfig:318` | `ecdsa_generic` = `ecdsa.o` + `ecdsa-x962.o` + `ecdsa-p1363.o` + `ecdsasignature.asn1.o`;select `CRYPTO_ECC`、`CRYPTO_SIG`、`ASN1`;仅验证 |
| `CONFIG_CRYPTO_ECRDSA` | `crypto/Kconfig:330` | `ecrdsa_generic` = `ecrdsa.o` + 两个 `.asn1.o`;select `CRYPTO_ECC`、`CRYPTO_SIG`、`CRYPTO_STREEBOG`、`OID_REGISTRY`、`ASN1`;仅验证 |
| `CONFIG_CRYPTO_MLDSA` | `crypto/Kconfig:344` | `crypto/mldsa.o`(`crypto/Makefile:64`);select `CRYPTO_SIG`、`CRYPTO_LIB_MLDSA` |
| `CONFIG_CRYPTO_LIB_MLDSA` | `lib/crypto/Kconfig:168` | `lib/crypto/libmldsa.o` = `mldsa.o`(`lib/crypto/Makefile:190`–`:191`);select `CRYPTO_LIB_SHA3` |
| `CONFIG_MPILIB` | `lib/Kconfig:453` | `lib/crypto/mpi/`(`lib/crypto/Makefile:377`);`CRYPTO_RSA`/`CRYPTO_DH`/`SIGNATURE` select |

任务清单里提到的 `CRYPTO_DH_RSA_DEFAULT` 在本源码树中**不存在**(`rg` 无结果);与 DH 相关的开关只有 `CRYPTO_DH` 与 `CRYPTO_DH_RFC7919_GROUPS`。

运行期开关 `fips_enabled`(`include/linux/fips.h:6`)对非对称算法的约束:RSA 模数 < 2048 位、e 不在 (2^16, 2^256) 的密钥被 `set_key` 拒绝;DH 的 p < 2048 位被拒绝,且对端公钥与共享秘密都要做 SP800-56A 检查(§3.5);`ecc_get_curve()` 对 P-192 返回 NULL,ECDH/ECDSA 的 p192 算法注册失败(`crypto/ecdh.c:212`、`crypto/ecdsa.c:281` 的注释);`lib/crypto/mldsa.c:659(mldsa_mod_init)` 在 `subsys_initcall` 用 ML-DSA-65 向量做一次 FIPS 自检,失败即 `panic()`。

自测:`CONFIG_CRYPTO_SELFTESTS` 下 `crypto/testmgr.c:5619(alg_test)`按类型分派到 `alg_test_kpp()`(`:3726`)、`alg_test_akcipher()`(`:3909`)、`alg_test_sig()`(`:4020`);向量在 `crypto/testmgr.c` 的 `alg_test_descs[]`,如 `dh`(`:4639`)、`ecdh-nist-p192`(`:4786`)、`ecdsa-nist-p192`(`:4806`)、`ecrdsa`(`:4833`)、`ffdhe2048(dh)`(`:4856`)、`p1363(ecdsa-nist-p192)`(`:5121`)、`pkcs1(rsa,none)`(`:5169`)、`pkcs1pad(rsa)`(`:5209`)、`rsa`(`:5289`)、`x962(ecdsa-nist-p192)`(`:5405`)。ML-DSA 没有 testmgr 向量,只有上述 FIPS 自检。

## 6. 与其他模块的交互

- **非对称密钥子系统**(`crypto/asymmetric_keys/`,见 [07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md))是最大的消费者。`crypto/asymmetric_keys/public_key.c:67(software_key_determine_akcipher)`把密钥算法 + 编码 + 哈希名拼成 Crypto API 名:RSA 加解密 → `pkcs1pad(rsa)`,RSA 签名 → `pkcs1(rsa,<hash>)`,`raw` → `rsa`(`:92`–`:108`);ECDSA → `x962(ecdsa-nist-pXXX)` 或 `p1363(…)`(`:134`);`ecrdsa`、`mldsa44/65/87` 直接用原名。`public_key_verify_signature()` 用 `crypto_alloc_sig()` + `crypto_sig_verify()`(`:414`–`:438`);KEYCTL_PKEY 的加密/解密/签名用 `crypto_akcipher_sync_encrypt/decrypt()`、`crypto_sig_sign()`(`:342`–`:354`);`KEYCTL_QUERY` 用 `crypto_sig_keysize()/maxsize()/digestsize()` 上报能力(`:217`–`:220`)。密钥 blob 的 `algo`/`paramlen`/`params` 尾部由 `pkey_pack_u32()`(`:164`)打包,X.509 侧的来源是 `crypto/asymmetric_keys/x509_cert_parser.c:61(x509_cert_parse)`。
- **KEYCTL_DH_COMPUTE**:`security/keys/dh.c:210` `crypto_alloc_kpp("dh")`,用 `crypto_dh_encode_key()` 打包后 `crypto_kpp_set_secret()`(`:216`),再 `crypto_kpp_generate_public_key()`/`compute_shared_secret()`。
- **NVMe 认证**:`drivers/nvme/common/auth.c:45`–`:53` 按 DH group 选 `ffdhe2048(dh)` 等名字,`nvme_auth_gen_privkey()` 用 `crypto_kpp_set_secret(tfm, NULL, 0)` 让模板自动生成私钥。
- **蓝牙、TPM2**:`net/bluetooth/smp.c:1386`、`drivers/char/tpm/tpm2-sessions.c:515` 用 `ecdh-nist-p256`(TPM 带 `CRYPTO_ALG_INTERNAL`)。
- **Crypto 核心**([01-crypto-core.md](./01-crypto-core.md)):三类前端都经由 `crypto/api.c:573(crypto_alloc_tfm_node)`、`crypto_register_alg()`/`crypto_register_instance()`(`crypto/algapi.c:430`/`:664`)、`crypto_grab_spawn()`(`:742`);模板实例化与 larval 等待机制见 00 篇。`/proc/crypto` 中类型显示为 `akcipher`/`kpp`/`sig`(`crypto_akcipher_show()`、`crypto_kpp_show()`、`crypto_sig_show()`),Netlink 上报 `CRYPTOCFGA_REPORT_AKCIPHER/KPP/SIG`([12-crypto-userspace.md](./12-crypto-userspace.md))。
- **随机数**([08-crypto-rng.md](./08-crypto-rng.md)):`ecc_gen_privkey()`、`dh_safe_prime_gen_privkey()` 用 `include/crypto/rng.h:76(crypto_stdrng_get_bytes)`;pkcs1pad 的填充用 `get_random_u32_inclusive()`。
- **哈希**([04-crypto-hash.md](./04-crypto-hash.md)):sig API 不负责摘要,RSASSA-PKCS1/ECDSA/ECRDSA 的摘要由调用者(`asymmetric_keys` 用 shash)计算;ML-DSA 直接用 `lib/crypto` 的 SHAKE(`crypto/sha3.h`)。
- **硬件驱动**:QAT(`qat-rsa`/`qat-dh`)、HPRE(`hpre-rsa`/`hpre-dh`/`hpre-ecdh-nist-*`)、AMD CCP(`rsa-ccp`)、StarFive(`starfive-rsa`)、Atmel(`atmel-ecdh`)通过同名高优先级算法接入,模板与调用者无需改动;QAT/HPRE 的 DH 带回退(§3.5)。
- **块层**([../block/10-block-crypto.md](../block/10-block-crypto.md)):内联加密只用对称算法,与本篇无直接关系。

## 7. 参考资料

- `Documentation/crypto/api-akcipher.rst`、`api-kpp.rst`、`api-sig.rst` — 三类 API 的 kernel-doc 汇编(内容来自对应头文件)
- `Documentation/crypto/architecture.rst`、`devel-algos.rst` — 类型前端、模板、算法开发流程
- `Documentation/crypto/asymmetric-keys.rst`、`libcrypto-signature.rst` — 非对称密钥框架、`mldsa_verify()` 的库接口
- `Documentation/crypto/api-samples.rst` — `crypto_akcipher_*` 使用示例
- RFC 8017(PKCS #1 v2.2,RSASP1/RSADP/EMSA-PKCS1-v1_5)、RFC 2631(DH)、RFC 7919(FFDHE)、RFC 5480(ECDSA 公钥与签名格式)、RFC 7091(EC-RDSA)、FIPS 186-5(ECDSA)、FIPS 204(ML-DSA)、SP 800-56A/B(密钥校验)
- 本系列文档:[00-crypto-overview.md](./00-crypto-overview.md)、[01-crypto-core.md](./01-crypto-core.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md)、[08-crypto-rng.md](./08-crypto-rng.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)
