# 11 Kerberos 5 加密库:`crypto/krb5/` 与 `krb5enc`

> **对应源码**:`crypto/krb5/krb5_api.c`、`crypto/krb5/krb5_kdf.c`、`crypto/krb5/rfc3961_simplified.c`、`crypto/krb5/rfc3962_aes.c`、`crypto/krb5/rfc6803_camellia.c`、`crypto/krb5/rfc8009_aes2.c`、`crypto/krb5/selftest.c`、`crypto/krb5/selftest_data.c`、`crypto/krb5/internal.h`、`crypto/krb5/Kconfig`、`crypto/krb5/Makefile`、`crypto/krb5enc.c`、`include/crypto/krb5.h`、`include/crypto/authenc.h`
> **内核版本**:v7.3.9

## 1. 概述

Kerberos 5 的"加密"不是一个算法,而是一套按 **enctype**(encryption type)组织的协议框架:同一把 transport key(K0)经过按用途区分的密钥派生得到 Kc/Ke/Ki 三个子键,加密时在明文前塞随机 confounder、后面附截断的校验和,再整体用 CBC-CTS 加密。`crypto/krb5/` 把这套框架搬进内核,给网络文件系统(NFS/sunrpc 的 gsskrb5、rxrpc 的 RXGK/AFS、Ceph)提供"给我一个 etype、一把 K0、一个 usage,我替你完成派生 + 加密 + 校验"的库。它本身不注册任何 skcipher/ahash,而是把具体原语交给 Crypto API 里已有的算法(`cts(cbc(aes))`、`hmac(sha1)`、`cmac(camellia)`……)和一个专用的 AEAD 模板 `krb5enc`。

整个子系统分四层:

| 层 | 文件 | 职责 |
| -- | ---- | ---- |
| 公共 API | `crypto/krb5/krb5_api.c`、`include/crypto/krb5.h` | etype 查表、缓冲区尺寸计算、`prepare_*` 组装 tfm、`encrypt/decrypt/get_mic/verify_mic` 分发 |
| 密钥派生 | `crypto/krb5/krb5_kdf.c` + 各 profile 文件 | RFC 3961 的 DK/DR/n-fold、RFC 4402 的 PRF+、RFC 6803 的 KDF-FEEDBACK-CMAC、RFC 8009 的 KDF-HMAC-SHA2 |
| 轮廓(profile) | `rfc3961_simplified.c`、`rfc6803_camellia.c`、`rfc8009_aes2.c`、`rfc3962_aes.c` | 一张 `struct krb5_crypto_profile` 函数表 + 若干 `struct krb5_enctype` 常量,决定"这个 etype 用哪个 KDF、哪个 AEAD 名字、多长的 checksum" |
| AEAD 模板 | `crypto/krb5enc.c`(以及复用的 `crypto/authenc.c`) | 把"对明文算 MAC → 把 MAC 放到明文之后 → 加密"打包成标准 AEAD,供 `crypto_alloc_aead()` 直接分配 |

### 1.1 支持的 enctype 与它们落到的 AEAD

`krb5_supported_enctypes[]`(`crypto/krb5/krb5_api.c:19`)注册了六种 etype:

| name | etype | RFC | `encrypt_name`(分配的 AEAD) | `cksum_name` | key_bytes | Kc/Ke/Ki | conf_len | cksum_len | 定义处 |
| ---- | ----- | --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| aes128-cts-hmac-sha1-96 | 17 | 3962 | `krb5enc(hmac(sha1),cts(cbc(aes)))` | `hmac(sha1)` | 16 | 16/16/16 | 16 | 12 | `crypto/krb5/rfc3962_aes.c:71(krb5_aes128_cts_hmac_sha1_96)` |
| aes256-cts-hmac-sha1-96 | 18 | 3962 | 同上 | `hmac(sha1)` | 32 | 32/32/32 | 16 | 12 | `crypto/krb5/rfc3962_aes.c:94(krb5_aes256_cts_hmac_sha1_96)` |
| aes128-cts-hmac-sha256-128 | 19 | 8009 | `authenc(hmac(sha256),cts(cbc(aes)))` | `hmac(sha256)` | 16 | 16/16/16 | 16 | 16 | `crypto/krb5/rfc8009_aes2.c:318(krb5_aes128_cts_hmac_sha256_128)` |
| aes256-cts-hmac-sha384-192 | 20 | 8009 | `authenc(hmac(sha384),cts(cbc(aes)))` | `hmac(sha384)` | 32 | 24/32/24 | 16 | 24 | `crypto/krb5/rfc8009_aes2.c:341(krb5_aes256_cts_hmac_sha384_192)` |
| camellia128-cts-cmac | 25 | 6803 | `krb5enc(cmac(camellia),cts(cbc(camellia)))` | `cmac(camellia)` | 16 | 16/16/16 | 16 | 16 | `crypto/krb5/rfc6803_camellia.c:193(krb5_camellia128_cts_cmac)` |
| camellia256-cts-cmac | 26 | 6803 | 同上 | `cmac(camellia)` | 32 | 32/32/32 | 16 | 16 | `crypto/krb5/rfc6803_camellia.c:216(krb5_camellia256_cts_cmac)` |

六个 etype 的 `block_len` 都是 16、`key_len == key_bytes`、`random_to_key = NULL`(恒等)、`keyed_cksum = true`。

为什么是两种 AEAD?三份 RFC 的"线上格式"其实只有两种形态:

```text
RFC 3961 §5.3(AES-SHA1)与 RFC 6803 §6(Camellia-CMAC):          → krb5enc
    conf = 随机 conf_len 字节
    C    = E(Ke, conf ‖ plaintext ‖ pad)        CTS 的 m = 1,pad 为空
    M    = MAC(Ki, conf ‖ plaintext ‖ pad)[1..h]
    线上:C ‖ M                                  ← M 对明文计算,但明文传输、不加密

RFC 8009 §5(AES-SHA2):                                          → authenc + IV 作 AAD
    N    = 随机 16 字节;IV = cipher state(首条消息全零)
    C    = E(Ke, N ‖ plaintext)
    H    = HMAC(Ki, IV ‖ C)[1..h]
    线上:C ‖ H                                  ← 对密文计算(encrypt-then-MAC)
```

`krb5enc` 模板(`crypto/krb5enc.c`)就是为第一种形态而生:它与 `authenc` 结构完全同源(文件头注明 "Derived from authenc",`crypto/krb5enc.c:8`),唯一本质差别是 **hash 的对象从密文换成了明文、顺序从"加密→hash"换成"hash→加密"**。RFC 8009 形态则直接复用 `authenc`,由 `rfc8009_encrypt()` 把全零 IV 作为一个 AAD 段挂在数据前面(`crypto/krb5/rfc8009_aes2.c:224`)。详见 §4.7。

> 勘误:[05-crypto-aead.md](./05-crypto-aead.md) §4.6 写到 krb5enc 的 checksum "随密文一起加密传输"。按 RFC 3961 §5.3 的定义(`ciphertext = C1 | H1[1..h]`)和本实现(`crypto/krb5enc.c:153` 只加密 `req->cryptlen` 字节,MAC 紧随其后明文放置),checksum **不加密**。

```mermaid
flowchart TD
    U["调用者:net/sunrpc/auth_gss/gss_krb5_*.c<br/>net/rxrpc/rxgk*.c、fs/afs/cm_security.c、net/ceph/crypto.c"]
    API["crypto/krb5/krb5_api.c<br/>find_enctype · how_much_buffer/data · where_is_the_data · check_data_len<br/>prepare_encryption/checksum · encrypt · decrypt · get_mic · verify_mic"]
    P["struct krb5_crypto_profile<br/>rfc3961_simplified_profile · rfc6803_crypto_profile · rfc8009_crypto_profile"]
    KDF["KDF 原语<br/>krb5_kdf.c:PRF+、Kc/Ke/Ki 用法常量<br/>rfc3961_simplified.c:n-fold、DR、DK、PRF<br/>rfc6803_camellia.c:KDF-FEEDBACK-CMAC<br/>rfc8009_aes2.c:KDF-HMAC-SHA2"]
    T["AEAD 模板<br/>crypto/krb5enc.c:对明文 MAC → 加密<br/>crypto/authenc.c:加密 → 对密文 MAC"]
    S["底层 Crypto API<br/>cts(cbc(aes)) · cts(cbc(camellia))<br/>hmac(sha1/256/384) · cmac(camellia) · sha1"]
    U --> API --> P
    P --> KDF --> S
    P --> T --> S
    P -->|"get_mic / verify_mic"| S
```

## 2. 关键数据结构

### 2.1 `struct krb5_buffer` 与 `enum krb5_crypto_mode`

`include/crypto/krb5.h:79(struct krb5_buffer)`:`{ unsigned int len; void *data; }`,库里所有"一段字节串"(密钥、usage 常量、metadata、KDF 结果)都用它。**调用者负责按 `len` 分配 `data`**,被调用的 KDF 只往里写——`krb5_derive_Kc()` 等会先把 `key->len` 设成 `krb5->Kc_len/Ke_len/Ki_len`(`crypto/krb5/krb5_kdf.c:95`、`:119`、`:143`)再调 profile。

`include/crypto/krb5.h:74(enum krb5_crypto_mode)`:`KRB5_CHECKSUM_MODE`(只算 MIC)与 `KRB5_ENCRYPT_MODE`(完整加密)。它决定了缓冲区里要给什么留位置,见 §3.2。

### 2.2 `struct krb5_enctype` —— 一张 etype 的"身份证"

`include/crypto/krb5.h:87(struct krb5_enctype)`,字段很多,按用途分四组:

| 组 | 字段 | 谁读 | 说明 |
| -- | ---- | ---- | ---- |
| 身份 | `etype`、`ctype`、`name` | `crypto_krb5_find_enctype()`(`crypto/krb5/krb5_api.c:35`)按 `etype` 线性查表 | `ctype` 仅作记录,库内没有按 cksumtype 查表的功能 |
| 组装 tfm | `encrypt_name`、`cksum_name`、`hash_name`、`derivation_enc` | `krb5_prepare_encryption()`(`crypto/krb5/krb5_api.c:203`)分配 `encrypt_name`;`krb5_prepare_checksum()`(`:277`)分配 `cksum_name`;`rfc3961_calc_H()`(`crypto/krb5/rfc3961_simplified.c:138`)分配 `hash_name`;`rfc3961_calc_DK()`/`calc_E()`(`:264`/`:347`)分配 `derivation_enc` | Camellia 轮廓不用 hash,`hash_name = NULL`(`crypto/krb5/rfc6803_camellia.c:199`)——因为它的 PRF 不走 `rfc3961_calc_PRF()` |
| 尺寸 | `block_len`、`conf_len`、`cksum_len`、`key_bytes`、`key_len`、`hash_len`、`prf_len`、`Kc_len`、`Ke_len`、`Ki_len` | `how_much_*`、`*_encrypt`/`*_decrypt`、KDF | `conf_len` 是 confounder 长度(= block_len);`cksum_len` 是截断后传输的校验和长度 h;`key_bytes` 是 random-to-key 的输入长度,`key_len` 是最终协议密钥长度(这里两者相等) |
| 行为 | `keyed_cksum`、`random_to_key`、`profile` | `rfc3961_calc_DK()`(`crypto/krb5/rfc3961_simplified.c:327`) | `random_to_key == NULL` 表示恒等;`keyed_cksum` 六张表都置 `true`,但树内没有任何读者 |

### 2.3 `struct krb5_crypto_profile` —— 轮廓的 12 个回调

`crypto/krb5/internal.h:16(struct krb5_crypto_profile)` 是整条链路的"虚函数表",按职责分三组:

| 组 | 回调 | 签名要点 |
| -- | ---- | ---- |
| KDF 原语 | `calc_PRF` | `(krb5, protocol_key, octet_string, result, gfp)`,`result.len` 必须等于 `prf_len` |
| | `calc_Kc` / `calc_Ke` / `calc_Ki` | `(krb5, TK, usage_constant[5 字节], key, gfp)`,三个回调在各 RFC 里都由同一个函数实现 |
| 密钥打包 | `derive_encrypt_keys` | `(krb5, TK, usage, setkey, gfp)`:派生 Ke、Ki 并打包成 `krb5enc/authenc` 的 `setkey` blob(§2.5) |
| | `load_encrypt_keys` | `(krb5, Ke, Ki, setkey, gfp)`:直接打包调用者给的 Ke、Ki |
| | `derive_checksum_key` / `load_checksum_key` | 同上,但只涉及 Kc,结果是裸的 Kc 字节 |
| 操作 | `encrypt` / `decrypt` | 在 scatterlist 上就地完成"塞 confounder → AEAD → 调整 offset/len" |
| | `get_mic` / `verify_mic` | 用 `crypto_shash` 对 metadata + scatterlist 片段算/验 MIC |

三张 profile 的回调映射:

| 回调 | `rfc3961_simplified_profile`<br/>`crypto/krb5/rfc3961_simplified.c:780` | `rfc6803_crypto_profile`<br/>`crypto/krb5/rfc6803_camellia.c:178` | `rfc8009_crypto_profile`<br/>`crypto/krb5/rfc8009_aes2.c:303` |
| ---- | ---- | ---- | ---- |
| `calc_PRF` | `rfc3961_calc_PRF` `crypto/krb5/rfc3961_simplified.c:385` | `rfc6803_calc_PRF` `crypto/krb5/rfc6803_camellia.c:115` | `rfc8009_calc_PRF` `crypto/krb5/rfc8009_aes2.c:119` |
| `calc_Kc` | `rfc3961_calc_DK` `crypto/krb5/rfc3961_simplified.c:264` | `rfc6803_calc_KDF_FEEDBACK_CMAC` `crypto/krb5/rfc6803_camellia.c:24` | `rfc8009_calc_Ki` `crypto/krb5/rfc8009_aes2.c:157` |
| `calc_Ke` | `rfc3961_calc_DK` | 同上 | `rfc8009_calc_Ke` `crypto/krb5/rfc8009_aes2.c:138` |
| `calc_Ki` | `rfc3961_calc_DK` | 同上 | `rfc8009_calc_Ki` |
| `derive_encrypt_keys` | `authenc_derive_encrypt_keys` `crypto/krb5/rfc3961_simplified.c:432` | 同左 | 同左 |
| `load_encrypt_keys` | `authenc_load_encrypt_keys` `crypto/krb5/rfc3961_simplified.c:474` | 同左 | 同左 |
| `derive_checksum_key` | `rfc3961_derive_checksum_key` `crypto/krb5/rfc3961_simplified.c:502` | 同左 | 同左 |
| `load_checksum_key` | `rfc3961_load_checksum_key` `crypto/krb5/rfc3961_simplified.c:525` | 同左 | 同左 |
| `encrypt` | `krb5_aead_encrypt` `crypto/krb5/rfc3961_simplified.c:540` | 同左 | `rfc8009_encrypt` `crypto/krb5/rfc8009_aes2.c:172` |
| `decrypt` | `krb5_aead_decrypt` `crypto/krb5/rfc3961_simplified.c:608` | 同左 | `rfc8009_decrypt` `crypto/krb5/rfc8009_aes2.c:251` |
| `get_mic` | `rfc3961_get_mic` `crypto/krb5/rfc3961_simplified.c:656` | 同左 | 同左 |
| `verify_mic` | `rfc3961_verify_mic` `crypto/krb5/rfc3961_simplified.c:715` | 同左 | 同左 |

也就是说:三份 RFC 的差别只在 KDF 和(对 RFC 8009)加密/解密的 AAD 处理;密钥打包、MIC 的生成/校验是共用的。

### 2.4 常量与错误码

- enctype/cksumtype 编号:`include/crypto/krb5.h:22`–`:40`(enctype)、`:42`–`:56`(cksumtype)。库里只实现了上表六个 etype,其余(DES、RC4、DES3……)只有编号没有实现。
- 用途种子:`KEY_USAGE_SEED_CHECKSUM = 0x99`、`KEY_USAGE_SEED_ENCRYPTION = 0xAA`、`KEY_USAGE_SEED_INTEGRITY = 0x55`(`include/crypto/krb5.h:62`–`:64`),三份 RFC 都用它们拼 5 字节的 usage 常量。
- `KRB5_PROG_KEYTYPE_NOSUPP`(`include/crypto/krb5.h:69`):Kerberos 的"etype 不支持"错误码,rxrpc/AFS 用它把库返回的 `-ENOPKG` 翻译成协议层错误(`net/rxrpc/rxgk_app.c:276`、`fs/afs/misc.c:131`)。
- 错误码:库层统一用 `-ENOPKG`(算法模块不存在)、`-EPROTO`(报文太短/无法解析)、`-EBADMSG`(校验失败)、`-EMSGSIZE`(调用者给偏移错)、`-EFAULT`(scatterlist 装不下)、`-EINVAL`,详见 §3.4。

### 2.5 `krb5enc` 的三个结构与 setkey blob

`crypto/krb5enc.c:25(struct krb5enc_instance_ctx)`:`crypto_ahash_spawn auth`、`crypto_skcipher_spawn enc`、`unsigned int reqoff`;`crypto/krb5enc.c:31(struct krb5enc_ctx)` 持有两个子 tfm;`crypto/krb5enc.c:36(struct krb5enc_request_ctx)` 是 `src[2] + dst[2] + tail[]`。与 `authenc` 的三个结构逐字段相同,只是名字不同。

setkey 的 key blob 与 `authenc` **完全兼容**,由 `authenc_derive_encrypt_keys()`(`crypto/krb5/rfc3961_simplified.c:432`)拼装(下列行号均指 `crypto/krb5/rfc3961_simplified.c`):

```text
偏移   内容                                     来源
0      struct rtattr{rta_len=8, rta_type=1}    cpu 字节序(:451-452);类型 1 = CRYPTO_AUTHENC_KEYA_PARAM
4      __be32 enckeylen = Ke_len               大端(:454)
8      authkey = Ki[Ki_len]                    先放完整性键(:456)
8+Ki   enckey  = Ke[Ke_len]                    再放加密键(:457)
```

`crypto_krb5enc_extractkeys()`(`crypto/krb5enc.c:56`)负责解包:`RTA_OK()` 校验长度(`:62`)、类型必须是 `CRYPTO_AUTHENC_KEYA_PARAM`(`:64`)、payload 必须恰好 4 字节(`:73`),然后以 `enckeylen` 为界切成 `authkey`/`enckey`(`:86`–`:88`)。它是 `crypto_authenc_extractkeys()`(`crypto/authenc.c:44`)的逐行拷贝,差别只在导出符号:authenc 版是 `EXPORT_SYMBOL_GPL`(`crypto/authenc.c:80`),krb5enc 版是 `EXPORT_SYMBOL`(`crypto/krb5enc.c:91`)。

> `Documentation/crypto/krb5.rst` 末尾"The krb5enc AEAD algorithm"一节描述的是另一套格式("BE32 格式号 ‖ BE32 Ke 长度 ‖ BE32 Ki 长度 ‖ Ke ‖ Ki"),与当前代码不符;以源码为准——当前是 authenc 格式、**Ki 在前 Ke 在后**。`crypto/testmgr.h:37594(krb5_test_camellia_cts_cmac)` 的向量也是按 `Ki ‖ Ke` 写的。

## 3. 核心流程

### 3.1 一次完整的"发送/接收"生命周期

```text
── 发送端 ────────────────────────────────────────────────────────────────────
krb5 = crypto_krb5_find_enctype(etype)                         crypto/krb5/krb5_api.c:35
size = crypto_krb5_how_much_buffer(krb5, KRB5_ENCRYPT_MODE, len, &off)   :62   → off = conf_len
buf  = 分配 size;把明文拷到 buf[off]
aead = crypto_krb5_prepare_encryption(krb5, &K0, usage, gfp)    :248
  ├ profile->derive_encrypt_keys(krb5, K0, usage, &keys, gfp)  :256 → Ke、Ki、authenc blob
  ├ krb5_prepare_encryption(krb5, &keys, gfp)                  :203
  │   ├ crypto_alloc_aead(encrypt_name, 0, CRYPTO_ALG_ASYNC)   :210  只选同步实现;-ENOENT→-ENOPKG
  │   ├ crypto_aead_setkey(ci, keys.data, keys.len)            :218
  │   └ crypto_aead_setauthsize(ci, krb5->cksum_len)           :224
  └ kfree_sensitive(keys.data)                                 :266
n = crypto_krb5_encrypt(krb5, aead, sg, nr_sg, sg_len, off, len, false)   :370
  └ profile->encrypt(...)                                      :381 → krb5_aead_encrypt / rfc8009_encrypt
      ├ 塞随机 confounder(sg[0..conf_len))
      ├ AEAD 加密 cryptlen = conf_len + len,tag 落在 sg[secure_len..+cksum_len)
      └ 返回 conf_len + len + cksum_len
crypto_free_aead(aead)

── 接收端 ────────────────────────────────────────────────────────────────────
aead = crypto_krb5_prepare_encryption(krb5, &K0, usage, gfp)
off = 0; len = 收到的密文总长
crypto_krb5_check_data_len(krb5, KRB5_ENCRYPT_MODE, len, min_content)    :178  → -EBADMSG
crypto_krb5_decrypt(krb5, aead, sg, nr_sg, &off, &len)                   :407
  └ profile->decrypt(...)                                      :412 → krb5_aead_decrypt / rfc8009_decrypt
      ├ AEAD 解密 cryptlen = len,校验失败的 tag → -EBADMSG
      └ off += conf_len;len -= conf_len + cksum_len           rfc3961_simplified.c:643-644
之后(off, len)指向明文(含可能的 padding,由上层协议自己判断)
```

校验模式(`KRB5_CHECKSUM_MODE`)与之对称:`crypto_krb5_prepare_checksum()`(`crypto/krb5/krb5_api.c:316`)派生 Kc 并 `crypto_alloc_shash(cksum_name)`(`:284`),然后 `crypto_krb5_get_mic()`(`:437`)/`crypto_krb5_verify_mic()`(`:474`)。

### 3.2 缓冲区布局与四个长度函数

```text
KRB5_ENCRYPT_MODE                              KRB5_CHECKSUM_MODE
 ┌────────────┬─────────────┬──────────────┐   ┌────────────┬─────────────┐
 │ confounder │   data      │  checksum    │   │   MIC      │   data      │
 │ conf_len   │ data_len    │  cksum_len   │   │ cksum_len  │ data_len    │
 └────────────┴─────────────┴──────────────┘   └────────────┴─────────────┘
  0           data_offset = conf_len           0            data_offset = cksum_len
  total = conf_len + data_len + cksum_len      total = cksum_len + data_len
```

加密/校验时 `data_offset` **必须**分别等于 `conf_len`/`cksum_len`,否则 `krb5_aead_encrypt()` 返回 `-EINVAL`(`crypto/krb5/rfc3961_simplified.c:552`)、`rfc3961_get_mic()` 返回 `-EMSGSIZE`(`:667`);解密/验签时 `*_offset` 必须为 0(`krb5_aead_decrypt()`,`:619`)。

| 函数 | 位置 | 输入→输出 | 返回值 |
| ---- | ---- | --------- | ------ |
| `crypto_krb5_how_much_buffer()` | `crypto/krb5/krb5_api.c:62` | 想放 `data_size` 字节 → 需要的缓冲区大小,`*_offset = conf_len`/`cksum_len` | 缓冲区大小;非法 mode 时 `WARN_ON` 并返回 0 |
| `crypto_krb5_how_much_data()` | `:96` | 有 `*_buffer_size` 字节 → 能放多少数据,`*_offset` 同上 | 数据大小;缓冲区太小(`< conf_len + 1 + cksum_len`,`:110`)时 `WARN_ON` 返回 0。注意它**不会**回写 `*_buffer_size`(注释里的 "may be reduced" 尚未实现) |
| `crypto_krb5_where_is_the_data()` | `:141` | 收到的 `(offset, len)` → 数据区的 `(offset, len)`(只调边界,不解密) | 0;`-EBADMSG` 太短;`-EINVAL` 非法 mode |
| `crypto_krb5_check_data_len()` | `:178` | `len`、`min_content` → 是否至少能装下 `min_content` 字节内容 | 同上 |

### 3.3 密钥派生

**RFC 3961 §5.1 的 DK/DR(n-fold + CBC 反馈)**,`crypto/krb5/rfc3961_simplified.c`:

```text
usage_constant = BE32(usage) ‖ seed          krb5_derive_Kc/Ke/Ki   crypto/krb5/krb5_kdf.c:86/110/134
                                              seed ∈ {0x99, 0xAA, 0x55};key->len = Kc_len/Ke_len/Ki_len
Kc = DK(TK, usage‖0x99), Ke = DK(TK, usage‖0xAA), Ki = DK(TK, usage‖0x55)
DK(Key, Constant) = random_to_key(DR(Key, Constant))             rfc3961_calc_DK()  crypto/krb5/rfc3961_simplified.c:264
DR(Key, Constant) = k-truncate(K1 ‖ K2 ‖ …),Ki+1 = E(Key, Ki, iv=0)   反馈循环 :313-324
K1 的输入 = n-fold(Constant)(长度 ≠ block_len 时)                 rfc3961_nfold()  :187;lcm 在 :200
E()  = crypto_sync_skcipher(derivation_enc),iv 全零,in-place      rfc3961_do_encrypt() :104
random_to_key == NULL → 直接 memcpy                               :327-330
```

`rfc3961_calc_DK()` 每次调用都重新 `crypto_alloc_sync_skcipher()` + `setkey`(`:284`–`:289`),所以一次 `prepare_encryption` 要分配两个 skcipher、各加密 1–2 块(16/32 字节密钥)——性能不是这个库的设计目标。

**RFC 3961 §5.3 的 PRF**,`rfc3961_calc_PRF()`(`crypto/krb5/rfc3961_simplified.c:385`):`tmp1 = H(octet)`(`rfc3961_calc_H()`,`:138`,用 `hash_name` 临时分配 shash)→ `tmp2 = tmp1 截到 m 的倍数`(`:414`,m = block_len = 16)→ `derived_key = DK(protocol_key, "prf")`(`:417`,常量在 `:391`,长度取 `key_bytes`,`:402`)→ `PRF = E(derived_key, tmp2)`(`rfc3961_calc_E()`,`:347`)。结果长度必须是 `prf_len`(`:398`)。

**RFC 4402 的 PRF+**,`crypto_krb5_calc_PRFplus()`(`crypto/krb5/krb5_kdf.c:32`):`T_n = PRF(K, BE32(n) ‖ S)`,把 T 串起来截到 L 字节(`:55`–`:66`)。这是导出给上层的唯一 KDF 原语:rxrpc 的 RXGK 用它从会话密钥派生 transport key(`net/rxrpc/rxgk_kdf.c:86`)。缓冲区用 `round16()`(`crypto/krb5/internal.h:115`)分段对齐。

**RFC 6803 §3 的 KDF-FEEDBACK-CMAC**,`rfc6803_calc_KDF_FEEDBACK_CMAC()`(`crypto/krb5/rfc6803_camellia.c:24`);下列行号均指 `crypto/krb5/rfc6803_camellia.c`:

```text
n = ⌈k/128⌉,k = result.len × 8                           :36
K(0) = 0;K(i) = CMAC(key, K(i-1) ‖ BE32(i) ‖ constant ‖ 0x00 ‖ BE32(k))   data.len 在 :49,布局在 :69-75,循环在 :82-99
DR = k-truncate(K(1) ‖ … ‖ K(n));random-to-key 恒等
```

同一个函数被挂到 `calc_Kc/Ke/Ki` 三个槽位,靠 `result->len` 决定输出 16 还是 32 字节。PRF 是 `Kp = KDF-FEEDBACK-CMAC(K, "prf"); PRF = CMAC(Kp, octet)`(`rfc6803_calc_PRF()`,`crypto/krb5/rfc6803_camellia.c:115`)。

**RFC 8009 §3 的 KDF-HMAC-SHA2**,`rfc8009_calc_KDF_HMAC_SHA2()`(`crypto/krb5/rfc8009_aes2.c:28`):`K1 = HMAC(cksum_name)(key, BE32(1) ‖ label ‖ 0x00 ‖ context ‖ BE32(k))`,结果截到 `k/8` 字节(`:77`–`:86`、`:100`)。三个槽位的参数:

| 槽位 | 函数 | label | k | 行 |
| ---- | ---- | ----- | - | -- |
| `calc_PRF` | `rfc8009_calc_PRF` | `"prf"`,context = octet_string | `prf_len × 8`(256/384) | `crypto/krb5/rfc8009_aes2.c:119`–`:130` |
| `calc_Ke` | `rfc8009_calc_Ke` | usage‖0xAA,无 context | `key_bytes × 8`(128/256) | `:138`–`:147` |
| `calc_Kc` / `calc_Ki` | `rfc8009_calc_Ki` | usage‖0x99 / 0x55,无 context | `cksum_len × 8`(128 或 192) | `:157`–`:166` |

### 3.4 同步/异步与错误码

`crypto_krb5_prepare_encryption()` 用 `crypto_alloc_aead(name, 0, CRYPTO_ALG_ASYNC)`(`crypto/krb5/krb5_api.c:210`)。Crypto API 的匹配规则是 `((type ^ cra_flags) & mask) == 0`(`crypto/api.c:272`),`type = 0`、`mask = CRYPTO_ALG_ASYNC` 即"只接受 `cra_flags` 不含 ASYNC 的实现",效果等同于 `crypto_alloc_sync_aead()`;`krb5_prepare_checksum()` 分配的 shash 本身就是同步的(`crypto/krb5/krb5_api.c:284`);KDF 用的也是 `crypto_alloc_sync_skcipher()`(`crypto/krb5/rfc3961_simplified.c:284`)。因此 `crypto_krb5_encrypt()`/`decrypt()`/`get_mic()`/`verify_mic()` 在返回时一定已经完成。

错误码一览:

| 返回值 | 谁产生 | 含义 |
| ------ | ------ | ---- |
| `-ENOPKG` | `krb5_prepare_encryption()`/`checksum()`(`crypto/krb5/krb5_api.c:214`、`:288`)、`rfc3961_calc_H()`(`crypto/krb5/rfc3961_simplified.c:150`)、`rfc3961_calc_DK()`(`:286`)、`rfc6803_*`/`rfc8009_*`(`crypto/krb5/rfc6803_camellia.c:42`、`crypto/krb5/rfc8009_aes2.c:50`) | 底层算法模块未加载(把 `-ENOENT` 翻译过来) |
| `-EINVAL` | `krb5_aead_encrypt()`(`crypto/krb5/rfc3961_simplified.c:552`)、`rfc8009_encrypt()`(`crypto/krb5/rfc8009_aes2.c:185`)、`rfc3961_calc_DK()`(`crypto/krb5/rfc3961_simplified.c:279`) | `data_offset ≠ conf_len`,或 KDF 入参长度不符 |
| `-EMSGSIZE` | `crypto_krb5_encrypt()`/`get_mic()`(`crypto/krb5/krb5_api.c:380`、`:447`)、`rfc3961_get_mic()`(`crypto/krb5/rfc3961_simplified.c:667`) | 调用者给的 `[data_offset, data_offset+data_len)` 超出 `sg_len`,或 `data_offset ≠ cksum_len` |
| `-EFAULT` | `krb5_aead_encrypt()`(`crypto/krb5/rfc3961_simplified.c:560`)、`rfc3961_get_mic()`(`:698`)、`rfc3961_verify_mic()`(`:761`) | scatterlist 装不下 confounder+数据+checksum,或 `sg_pcopy_*` 拷贝长度不符 |
| `-EPROTO` | `krb5_aead_decrypt()`(`:622`)、`rfc3961_verify_mic()`(`:728`) | 报文太短、无法解析 |
| `-EBADMSG` | `crypto_krb5_where_is_the_data()`/`check_data_len()`(`crypto/krb5/krb5_api.c:148`、`:186`)、AEAD 解密(`krb5_aead_decrypt()` 透传)、`rfc3961_verify_mic()`(`crypto/krb5/rfc3961_simplified.c:767`) | 报文太短(API 层),或校验和/标签不匹配 |

注意"太短"在 API 层是 `-EBADMSG`,在 profile 层却是 `-EPROTO`;上层一般两者都当作"坏消息"处理。

## 4. 关键代码走读

### 4.1 `crypto/krb5/krb5_api.c`:公共 API 的薄分发

| 函数 | 行 | 要点 |
| ---- | -- | ---- |
| `crypto_krb5_find_enctype()` | `:35` | 对 `krb5_supported_enctypes[]`(`:19`)线性扫描;找不到返回 NULL |
| `crypto_krb5_how_much_buffer()` / `_data()` | `:62` / `:96` | 见 §3.2 |
| `crypto_krb5_where_is_the_data()` / `check_data_len()` | `:141` / `:178` | 见 §3.2;两者都先比较 `*_len` 再修改 |
| `krb5_prepare_encryption()`(内部) | `:203` | 分配同步 AEAD、setkey、setauthsize = `cksum_len`;失败路径逐级释放 |
| `crypto_krb5_prepare_encryption()` | `:248` | 先 `derive_encrypt_keys()`(`:256`),再调内部版本;两条路径都 `kfree_sensitive(keys.data)`(`:266`/`:269`) |
| `krb5_prepare_checksum()` / `crypto_krb5_prepare_checksum()` | `:277` / `:316` | 分配 `cksum_name` shash 并 setkey Kc |
| `crypto_krb5_encrypt()` | `:370` | 用 `WARN_ON` 检查 `data_offset ≤ sg_len`、`data_len ≤ sg_len`、`data_offset ≤ sg_len - data_len`(`:377`–`:379`,写法避免了无符号下溢),然后 `profile->encrypt()` |
| `crypto_krb5_decrypt()` | `:407` | 纯透传到 `profile->decrypt()` |
| `crypto_krb5_get_mic()` / `verify_mic()` | `:437` / `:474` | 同 encrypt/decrypt 的检查与透传 |
| `crypto_krb5_init()` / `exit()` | `:485` / `:491` | `init` 只跑 `krb5_selftest()`;自测失败则模块加载失败。`exit` 为空 |

### 4.2 `crypto/krb5/krb5_kdf.c`:PRF+ 与三个"用途常量"包装

三个 `krb5_derive_Kx()`(`crypto/krb5/krb5_kdf.c:86`、`:110`、`:134`)只做一件事:在栈上拼 5 字节 usage 常量(`u8 buf[5] __aligned(CRYPTO_MINALIGN)`,对齐是为了满足 shash 的对齐要求),设 `key->len`,调 `profile->calc_Kx()`。它们被 `authenc_derive_encrypt_keys()`、`rfc3961_derive_checksum_key()` 和自测代码共用。

`crypto_krb5_calc_PRFplus()`(`:32`)的分块:`buffer = kzalloc(round16(L + prf_len) + round16(4 + S->len), gfp)`(`:47`),前半是 T 序列、后半是 `BE32(n) ‖ S`(`:52`–`:53`);循环里只改写计数器字节(`:56`),每次 PRF 结果写到 `T_series.data + prf_len × (n-1)`(`:57`),直到 `T_series.len ≥ L`,最后 `memcpy(result, T_series, L)`(`:66`)。`result->data` 由调用者按 `L` 分配。

### 4.3 `crypto/krb5/rfc3961_simplified.c`:RFC 3961 简化轮廓

**基础工具**

- `crypto_shash_update_sg()`(`:83`):用 `sg_miter` 把 scatterlist 从 `offset` 起的 `len` 字节逐段喂给 `crypto_shash_update()`。注意它用 `sg_nents(sg)` 而不是 `nr_sg` 来确定链长(`:90`),所以调用者的 scatterlist 必须以 `sg_mark_end()` 结尾。
- `rfc3961_do_encrypt()`(`:104`):对 `in->data` 做一次同步 in-place skcipher 加密,IV 复制到栈上零初始化的 `local_iv[KRB5_MAX_BLOCKSIZE]`(`:108`,常量在 `:81`),用 `SYNC_SKCIPHER_REQUEST_ON_STACK`(`:109`);要求 `in->len == out->len`、长度是 blocksize 倍数、`ivsize ≤ 16`(`:112`–`:118`)。它是 KDF 里的 `E()`,也是 `rfc3961_calc_E()` 的后端。

**DK / n-fold / E / PRF** 已在 §3.3 讲过,对应 `:187`、`:264`、`:347`、`:385`。`rfc3961_calc_DK()` 的几处约束:`inkey->len == key_len && result->len == key_len`(`:279`);`random_to_key == NULL` 时还要求 `result->len == key_bytes`(`:281`);常量长度恰为 block_len 时直接 `memcpy`,否则 n-fold(`:306`–`:309`);反馈循环把上一块输出当作下一块输入(`:322`)。

**密钥打包**

- `authenc_derive_encrypt_keys()`(`:432`):算 blob 长度 `RTA_LENGTH(sizeof(param)) + Ke_len + Ki_len`(`:445`),`kzalloc(..., GFP_KERNEL)`(**忽略了传入的 gfp**,`:446`),填 rtattr 和 `enckeylen`(`:450`–`:454`),再分别派生 Ke、Ki 写进去(`:459`–`:466`)。派生失败时直接 `return ret`,`setkey->data` 由调用者释放。
- `authenc_load_encrypt_keys()`(`:474`):同样的布局,但 `memcpy` 调用者给的 Ki、Ke(`:493`–`:494`),供自测和"密钥已在手"的场景使用。
- `rfc3961_derive_checksum_key()`(`:502`)/`rfc3961_load_checksum_key()`(`:525`):分别派生/复制 `Kc_len` 字节的 Kc,不带任何头部——因为 `crypto_shash_setkey()` 吃裸密钥。

**加密:`krb5_aead_encrypt()`**(`crypto/krb5/rfc3961_simplified.c:540`)

```c
secure_offset = 0; base_len = conf_len + data_len; pad_len = 0;   /* :555-558 */
secure_len = base_len; cksum_offset = secure_len;
if (WARN_ON(cksum_offset + cksum_len > sg_len)) return -EFAULT;    /* :560 */
bsize = krb5_aead_size(aead) + krb5_aead_ivsize(aead);             /* :563 请求 + IV */
buffer = kzalloc(bsize, GFP_NOFS);                                 /* :565 IV 因此全零 = RFC 3961 的 initial cipher state */
if (!preconfounded) {                                              /* :571 */
        get_random_bytes(buffer, conf_len);                        /* :572 借用还没用的请求内存暂存随机数 */
        done = sg_pcopy_from_buffer(sg, nr_sg, buffer, conf_len, 0);/* :573 写到 sg 开头 */
}
req = buffer; iv = buffer + krb5_aead_size(aead);                   /* :587-588 */
aead_request_set_tfm(req, aead);
aead_request_set_callback(req, 0, NULL, NULL);                      /* :591 同步实现,完成回调为空 */
aead_request_set_crypt(req, sg, sg, secure_len, iv);                /* :592 cryptlen 不含 tag;assoclen 未设 → kzalloc 的 0 */
ret = crypto_aead_encrypt(req);                                    /* :593 */
return secure_len + cksum_len;                                     /* :597 */
```

`krb5_aead_size()`/`krb5_aead_ivsize()`(`crypto/krb5/internal.h:107`–`:110`)把 `aead_request + reqsize`、`ivsize` 都向上取整到 `CRYPTO_MINALIGN`,让后面的 IV 对齐。`pad_len` 恒为 0,因为 CTS 的消息块大小 m = 1,`crypto/krb5/rfc3961_simplified.c:580`–`:584` 的填充分支是死代码。

**解密:`krb5_aead_decrypt()`**(`:608`):`*_offset` 必须为 0(`:619`),`*_len ≥ conf_len + cksum_len`(`:622`),以 `cryptlen = *_len` 做一次 AEAD 解密(`:637`–`:638`);成功后 `*_offset += conf_len`、`*_len -= conf_len + cksum_len`(`:643`–`:644`)。tag 校验失败时 AEAD 层返回 `-EBADMSG`,此时明文已经被解密进 scatterlist,调用者必须丢弃。

**MIC:`rfc3961_get_mic()`**(`:656`)与 **`rfc3961_verify_mic()`**(`:715`)**

```text
get_mic:   desc 在 buffer[0],digest 在 buffer[krb5_shash_size]        :670-672
           init → (metadata ? update(metadata)) → update_sg(data) → final   :679-694
           把 digest 的前 cksum_len 字节拷到 sg[data_offset - cksum_len]    :699-700(截断到 h)
           返回 cksum_len + data_len                                     :704
verify_mic: cksum(计算值)、cksum2(收到值)各占 krb5_digest_size          :739-743
           init → (metadata) → update_sg → final → cksum                :748-759
           从 sg[offset] 读 cksum_len 字节到 cksum2                      :762
           memcmp → 不等则 -EBADMSG;相等则 *_offset += cksum_len、*_len -= cksum_len   :766-772
```

`rfc3961_verify_mic()` 把 `:758`–`:759` 两次 `crypto_shash_*` 的返回值丢掉了——如果底层 hash 出错,比较的将是未初始化的 `cksum`,大概率得到 `-EBADMSG` 而不是真正的错误码;因为用的是 `hmac(sha*)`/`cmac()` 这类不会失败的 shash,实际影响很小,但写新 profile 时不要照抄。

### 4.4 `crypto/krb5/rfc3962_aes.c`:两张表,别无其他

`krb5_aes128_cts_hmac_sha1_96`(`crypto/krb5/rfc3962_aes.c:71`)、`krb5_aes256_cts_hmac_sha1_96`(`:94`):`encrypt_name = "krb5enc(hmac(sha1),cts(cbc(aes)))"`,`cksum_name = "hmac(sha1)"`,`hash_name = "sha1"`,`derivation_enc = "cts(cbc(aes))"`,`hash_len = 20`,`prf_len = 16`,`cksum_len = 12`(RFC 3962 的 h = 96 位),`profile = &rfc3961_simplified_profile`。

### 4.5 `crypto/krb5/rfc6803_camellia.c`:CMAC 轮廓

除了 §3.3 讲过的 `rfc6803_calc_KDF_FEEDBACK_CMAC()`(`crypto/krb5/rfc6803_camellia.c:24`)和 `rfc6803_calc_PRF()`(`:115`),`rfc6803_crypto_profile`(`:178`)把密钥打包、MIC 和 AEAD 操作全部指向 rfc3961 的实现——所以 Camellia 的线上格式和 AES-SHA1 一样是 `E(Ke, conf‖pt) ‖ CMAC(Ki, conf‖pt)`,只是 MAC 从 HMAC-SHA1 换成了 CMAC-Camellia、`cksum_len` 变成 16。两张表(`:193`、`:216`)的 `hash_name = NULL`(`:199`、`:222`)是因为 CMAC 轮廓从不走 `rfc3961_calc_PRF()`。

两处细节:`rfc6803_calc_KDF_FEEDBACK_CMAC()` 用 `result->len × 8` 作为 k(`:36`),所以同一函数能派生 16 字节(Camellia-128)或 32 字节(Camellia-256)的键,循环到 `offset ≥ result->len` 为止(`:96`–`:99`);`rfc6803_calc_PRF()` 要求 `result->len == CMAC digestsize`(`:136`),即 prf_len = 16。

### 4.6 `crypto/krb5/rfc8009_aes2.c`:唯一走 `authenc` 的轮廓

`rfc8009_encrypt()`(`crypto/krb5/rfc8009_aes2.c:172`)与 `krb5_aead_encrypt()` 的差别只有一段:

```c
bsize = krb5_aead_size(aead) + krb5_aead_ivsize(aead) * 2;          /* :196-197 多留一块放 AAD */
iv = buffer + krb5_aead_size(aead);                                 /* :203 全零 */
ad = buffer + krb5_aead_size(aead) + krb5_aead_ivsize(aead);         /* :204 全零 */
...
sg_init_table(bsg, 2);                                              /* :224 */
sg_set_buf(&bsg[0], ad, krb5_aead_ivsize(aead));                    /* :225 AAD = IV 副本 */
sg_chain(bsg, 2, sg);                                               /* :226 再接上真正的数据 */
aead_request_set_ad(req, krb5_aead_ivsize(aead));                   /* :231 assoclen = ivsize */
aead_request_set_crypt(req, bsg, bsg, secure_len, iv);              /* :232 */
```

`authenc` 会先对 `AAD ‖ 密文` 做 HMAC,于是 HMAC 的输入恰好是 `IV ‖ C`,这就是 RFC 8009 §5 的 `H = HMAC(Ki, IV | C)`。解密端 `rfc8009_decrypt()`(`:251`)做同样的拼接(`:280`–`:282`、`:287`–`:288`)。因为库只为"单条消息"服务,IV 永远是全零初始状态,RFC 8009 里的"cipher state 从上一条密文推导"没有被实现。

这里 AAD 的长度用的是取整后的 `krb5_aead_ivsize()`,它只在 `round_up(16, CRYPTO_MINALIGN) == 16` 时才等于真实 IV 长度。x86/arm64/riscv 的 `CRYPTO_MINALIGN = ARCH_KMALLOC_MINALIGN = 8`、parisc 为 16,没问题;但 powerpc/xtensa/sh/nios2 及部分 mips 变体把 `ARCH_KMALLOC_MINALIGN` 定义成 `ARCH_DMA_MINALIGN = L1_CACHE_BYTES`(`include/linux/slab.h:615`–`:619`),`CRYPTO_MINALIGN`(`include/linux/crypto.h:171`)会变成 32/64/128,assoclen 将大于 16,HMAC 多覆盖若干零字节,与 RFC 8009 向量不兼容。这是 v7.3.9 里一个潜在的跨架构问题(见 §7)。

### 4.7 `crypto/krb5enc.c`:"对明文算 MAC 再加密"的 AEAD 模板

**注册与实例化** —— `crypto_krb5enc_tmpl`(`crypto/krb5enc.c:494`)名字是 `krb5enc`,由 `crypto_krb5enc_module_init()`(`:500`)注册,`MODULE_ALIAS_CRYPTO("krb5enc")`(`:515`)。`krb5enc_create()`(`:410`):

```text
crypto_check_attr_type(tb, CRYPTO_ALG_TYPE_AEAD, &mask)               :420
kzalloc(sizeof(aead_instance) + sizeof(krb5enc_instance_ctx))         :426
crypto_grab_ahash(&ictx->auth, inst, tb[1], 0, mask)                   :431  第一个参数 = MAC
crypto_grab_skcipher(&ictx->enc, inst, tb[2], 0, mask)                 :440  第二个参数 = cipher
ictx->reqoff = 2 × auth->digestsize                                   :448  给"算出的 hash"和"收到的 hash"留位
cra_name = "krb5enc(<auth>,<enc>)" / cra_driver_name 同构              :451-460
cra_priority = enc.priority × 10 + auth.priority                       :462
cra_blocksize / cra_alignmask / cra_ctxsize 取自 enc                   :464-466
ivsize = enc.ivsize;chunksize = enc.chunksize;maxauthsize = digestsize :468-470
init/exit/setkey/encrypt/decrypt/free                                   :472-479
aead_register_instance(tmpl, inst)                                      :481
```

与 `crypto_authenc_create()`(`crypto/authenc.c:359`)相比只有名字、结构体名和 `pr_err()` 文案不同。没有 `setauthsize` 回调,所以 `authsize` 可以在 0–`digestsize` 之间任意设;库固定设成 `cksum_len`(`crypto/krb5/krb5_api.c:224`)。

**tfm 初始化** —— `krb5enc_init_tfm()`(`crypto/krb5enc.c:355`)spawn 两个子算法(`:364`、`:368`),然后:

```c
crypto_aead_set_reqsize(tfm,
        sizeof(struct krb5enc_request_ctx) +    /* src[2] + dst[2] */
        ictx->reqoff +                          /* 2 × digestsize */
        umax(sizeof(struct ahash_request) + crypto_ahash_reqsize(auth),
             sizeof(struct skcipher_request) + crypto_skcipher_reqsize(enc)));   /* :376-381 */
```

请求上下文的内存布局:

```text
struct krb5enc_request_ctx(紧随 struct aead_request 之后)
┌──────────────┬──────────────┬──────────────────────┬─────────────────────────────────┐
│ src[2]       │ dst[2]       │ tail[0 .. reqoff)    │ tail[reqoff .. )                │
│ ffwd 后的源  │ ffwd 后的目的 │ calc_hash ‖ msg_hash │ ahash_request+ctx 或 skreq+ctx │
└──────────────┴──────────────┴──────────────────────┴─────────────────────────────────┘
  scatterwalk_ffwd() 用      krb5enc_dispatch_encrypt_hash()   两者共用同一块,取较大者
                              (:211) / verify_hash(:250-251)   krb5enc_dispatch_encrypt(:140)
```

`krb5enc_exit_tfm()`(`:390`)释放两个子 tfm,`krb5enc_free()`(`:398`)drop 两个 spawn 并 `kfree(inst)`。

**setkey** —— `krb5enc_setkey()`(`:93`):解 blob(`:103`)→ `crypto_ahash_setkey(auth, authkey=Ki)`(`:108`)→ `crypto_skcipher_setkey(enc, enckey=Ke)`(`:114`),两者都先把 tfm 的 `CRYPTO_TFM_REQ_*` 标志传给子算法(`:106`–`:107`、`:112`–`:113`);最后 `memzero_explicit(&keys)`(`:116`)擦掉栈上的密钥指针。

**加密:`krb5enc_encrypt()`**(`crypto/krb5enc.c:231`)永远是"先 hash,后加密"两步串行:

```text
krb5enc_dispatch_encrypt_hash(req)                                 :202
  ahash_request_set_crypt(ahreq, req->src, hash, assoclen + cryptlen)   :217  ← 对明文(含 AAD)
  err = crypto_ahash_digest(ahreq)                                 :219
  同步完成:krb5enc_insert_checksum(req, hash)                      :223
      └ scatterwalk_map_and_copy(hash, dst, assoclen + cryptlen, authsize, /*写*/1)   :166-168
  异步(-EINPROGRESS):krb5enc_encrypt() 直接返回,后续由回调继续
krb5enc_dispatch_encrypt(req, flags)                               :131
  src/dst = scatterwalk_ffwd(..., assoclen)                        :144-148  跳过 AAD
  skcipher_request_set_crypt(skreq, src, dst, req->cryptlen, iv)    :153   ← 只加密 cryptlen,不含 tag!
  crypto_skcipher_encrypt(skreq)                                   :155
  异步完成:krb5enc_encrypt_done → aead_request_complete           :120-125
回调链:krb5enc_encrypt_ahash_done(data, err)                       :175
  插入 checksum → dispatch_encrypt(flags = 0) → -EINPROGRESS 则返回,否则 complete   :187-194
```

注释里说"hash 和 cipher 理论上可以并行"(`:197`–`:201`、`:227`–`:230`),但实现是严格串行的——in-place 时必须先算完明文的 hash 才能让加密覆盖它。

**解密:`krb5enc_decrypt()`**(`:344`)反过来"先解密,后验 hash":

```text
krb5enc_dispatch_decrypt(req)                                      :317
  skcipher_request_set_crypt(skreq, src, dst, cryptlen - authsize, iv)   :338-339
  crypto_skcipher_decrypt(skreq)                                   :341
  异步完成:krb5enc_decrypt_done → dispatch_decrypt_hash(flags = 0)   :299-312
krb5enc_dispatch_decrypt_hash(req, flags)                          :272
  ahash_request_set_crypt(ahreq, req->dst, hash, assoclen + cryptlen - authsize)   :287-288 ← 对解密后的明文
  crypto_ahash_digest → 同步则 krb5enc_verify_hash,异步则 krb5enc_decrypt_hash_done   :292-296 / :260
krb5enc_verify_hash(req)                                           :242
  scatterwalk_map_and_copy(msg_hash, req->src, ahreq->nbytes, authsize, /*读*/0)   :253 读收到的 tag
  crypto_memneq(msg_hash, calc_hash, authsize) → -EBADMSG           :255-256
```

**与 `authenc` 的逐项对照**:

| 维度 | `authenc`(`crypto/authenc.c`) | `krb5enc`(`crypto/krb5enc.c`) |
| ---- | ---- | ---- |
| 加密顺序 | 先 `skcipher_encrypt`(`crypto/authenc.c:212`),完成后对 `dst` 做 HMAC(`crypto_authenc_genicv`,`:145`),把 tag 写到 `assoclen+cryptlen` | 先对 `src` 做 HMAC(`crypto/krb5enc.c:217`),把 tag 写到 `assoclen+cryptlen`(`:166`),再 `skcipher_encrypt` **仅 `cryptlen` 字节**(`:153`)——tag 留在密文之后、不加密 |
| HMAC 输入 | AAD ‖ **密文** | AAD ‖ **明文** |
| 解密顺序 | 先对密文验 HMAC(`crypto_authenc_decrypt`,`crypto/authenc.c:278`),通过后才解密(`crypto_authenc_decrypt_tail`,`:228`);失败时 `dst` 未被改动 | 先解密(`crypto/krb5enc.c:341`),再对明文验 HMAC(`:287`);失败时明文已写入 `dst`,调用者必须丢弃 |
| out-of-place 的 AAD | `memcpy_sglist()` 把 AAD 复制到 `dst`(`crypto/authenc.c:205`) | 不复制,与 AEAD API"内核不写 AAD"的约定一致 |
| 回调里的错误过滤 | `authenc_request_complete()` 吞掉 `-EINPROGRESS` 和 `-EBUSY`(`crypto/authenc.c:38`) | 只判断 `err == -EINPROGRESS`(`crypto/krb5enc.c:190`、`:307`),`-EBUSY` 会被当作完成码上报 |
| 密钥解包导出 | `EXPORT_SYMBOL_GPL(crypto_authenc_extractkeys)`(`crypto/authenc.c:80`) | `EXPORT_SYMBOL(crypto_krb5enc_extractkeys)`(`crypto/krb5enc.c:91`) |
| 典型用户 | IPsec ESP(`rfc4106`/`rfc4309` 等)、RFC 8009 enctype | RFC 3961/3962/6803 的 enctype;rxrpc/AFS、sunrpc gsskrb5、Ceph |

`-EBUSY` 的差异在实践中不会触发:库只分配同步 AEAD(`crypto/krb5/krb5_api.c:210`),子算法若也是同步的,`crypto_ahash_digest()`/`crypto_skcipher_encrypt()` 永远不会返回 `-EINPROGRESS`/`-EBUSY`;但若有人把 `krb5enc()` 模板单独拿去配异步驱动,这就是一个隐患。

### 4.8 `crypto/krb5/selftest.c` / `selftest_data.c`:模块加载时的自测

`CONFIG_CRYPTO_KRB5_SELFTESTS=y` 时 `krb5_selftest()`(`crypto/krb5/selftest.c:491`)在 `crypto_krb5_init()` 里运行;关闭时它是 `crypto/krb5/internal.h:238` 的内联 `return 0`。流程:分配 4096 字节工作缓冲(`:496`),依次跑四张表,每条用例先用 `crypto_krb5_find_enctype()` 找 etype,找不到返回 `-EOPNOTSUPP` 被当作"跳过"(`crypto/krb5/selftest.c:506`、`:515`、`:525`、`:535`),其余任何失败都会让 `ret < 0` 直接跳出、模块加载失败(`:543`)。

| 表 | 数据来源 | 条目数 | 测试函数 | 验证内容 |
| -- | ---- | ---- | ---- | ---- |
| `krb5_prf_tests[]`(`crypto/krb5/selftest_data.c:15`) | RFC 8009 附录 A | 2 | `krb5_test_one_prf()`(`crypto/krb5/selftest.c:118`) | `profile->calc_PRF()` 结果与向量比对 |
| `krb5_key_tests[]`(`crypto/krb5/selftest_data.c:38`) | RFC 8009 附录 A(2)、RFC 6803 §10(2) | 4 | `krb5_test_one_key()`(`crypto/krb5/selftest.c:210`)→`krb5_test_key()`(`:165`) | `krb5_derive_Kc/Ke/Ki()` 三把键 |
| `krb5_enc_tests[]`(`crypto/krb5/selftest_data.c:90`) | RFC 8009 附录 A(8)、RFC 6803 §10(8) | 16 | `krb5_test_one_enc()`(`crypto/krb5/selftest.c:241`) | 加密 → 比对密文;再解密 → 比对 confounder 与明文 |
| `krb5_mic_tests[]`(`crypto/krb5/selftest_data.c:245`) | RFC 8009 附录 A(2)、RFC 6803 §10(4) | 6 | `krb5_test_one_mic()`(`crypto/krb5/selftest.c:380`) | `get_mic` 比对;`verify_mic` 后 offset/len 与明文比对 |

几个实现细节:

- `VALID()`/`CHECK()` 宏(`crypto/krb5/selftest.c:16`、`:26`)在条件成立时打印 `!!! TESTINVAL/TESTFAIL file:line` 并把 `ret` 置 `-EBADMSG`,这样一行 `if (CHECK(x != y)) goto out;` 就完成了断言。
- `load_buf()`(`:81`)支持两种字符串:以 `'` 开头的是原文(去掉引号),否则是十六进制(`hex2bin`)。
- 加密用例若有 `K0`,走 `crypto_krb5_prepare_encryption()` 完整派生路径(`crypto/krb5/selftest.c:294`);否则加载向量里给的 `Ke`/`Ki`,走 `load_encrypt_keys()` + 内部 `krb5_prepare_encryption()`(`:267`、`:296`),分别覆盖"派生"和"打包"两段逻辑。加密时 `preconfounded = true`(`:308`)以使用向量里的 confounder。
- MIC 用例用 `sg_init_one(sg, buf, 1024)`(`:431`)构造一个比报文长的 scatterlist,顺带验证了 `data_len < sg_len` 的路径。
- 自测数据只覆盖 RFC 8009 与 RFC 6803 的向量;**RFC 3962 的 aes-*-cts-hmac-sha1-96 没有自测向量**。模板本身由 `crypto/testmgr.c` 在算法注册时测:`krb5enc(cmac(camellia),cts(cbc(camellia)))`(`crypto/testmgr.c:5029`,向量 `crypto/testmgr.h:37594`)、`authenc(hmac(sha256),cts(cbc(aes)))`(`crypto/testmgr.c:4204`)、`authenc(hmac(sha384),cts(cbc(aes)))`(`:4246`)。

## 5. 配置与开关

| 选项 | 位置 | 影响 |
| ---- | ---- | ---- |
| `CONFIG_CRYPTO_KRB5` | `crypto/krb5/Kconfig:1`(tristate,由 `crypto/Kconfig:1377` 引入) | 编入 `crypto/krb5/`(`obj-$(CONFIG_CRYPTO_KRB5) += krb5/`,`crypto/Makefile:207`);自动 select `CRYPTO_KRB5ENC`、`CRYPTO_AUTHENC`、`CRYPTO_SKCIPHER`、`CRYPTO_HMAC`、`CRYPTO_CMAC`、`CRYPTO_SHA1/256/512`、`CRYPTO_CBC`、`CRYPTO_CTS`、`CRYPTO_AES`、`CRYPTO_CAMELLIA`(`crypto/krb5/Kconfig:4`–`:16`) |
| `CONFIG_CRYPTO_KRB5_SELFTESTS` | `crypto/krb5/Kconfig:21`(bool) | 追加 `selftest.o`、`selftest_data.o`(`crypto/krb5/Makefile:14`–`:16`),模块加载/启动时跑 §4.8 的自测 |
| `CONFIG_CRYPTO_KRB5ENC` | `crypto/Kconfig:236`(tristate) | `crypto/krb5enc.o`(`crypto/Makefile:153`);select `CRYPTO_AEAD`、`CRYPTO_SKCIPHER`、`CRYPTO_HASH` |

谁会 select 它们:`net/sunrpc/Kconfig:24`(RPCSEC_GSS_KRB5)、`net/rxrpc/Kconfig:68`–`:70`(RXGK 还额外 select `CRYPTO_KRB5ENC`)、`fs/afs/Kconfig:8`、`net/ceph/Kconfig:9`。

`crypto/krb5/Makefile:3` 的注释写着 "Makefile for asymmetric cryptographic keys",是从别处复制来的遗留文案。

## 6. 与其他模块的交互

| 模块 | 调用的 API | 说明 |
| ---- | ---- | ---- |
| `net/sunrpc/auth_gss/gss_krb5_*.c` | `crypto_krb5_find_enctype`(`net/sunrpc/auth_gss/gss_krb5_mech.c:56`)、`prepare_encryption/checksum`(`net/sunrpc/auth_gss/gss_krb5_mech.c:79`–`:103`)、`encrypt`/`decrypt`(`net/sunrpc/auth_gss/gss_krb5_crypto.c:179`/`:230`)、`get_mic`(`net/sunrpc/auth_gss/gss_krb5_seal.c:141`)、`verify_mic`(`net/sunrpc/auth_gss/gss_krb5_unseal.c:122`) | Linux NFS 客户端/服务端的 Kerberos GSS 机制(RFC 4121 的 wrap/mic token);token 头由 sunrpc 自己填,库只处理 payload |
| `net/rxrpc/rxgk*.c` | `find_enctype`、`how_much_buffer/data`(`net/rxrpc/rxgk.c:310`–`:314`、`:940`)、`where_is_the_data`(`net/rxrpc/rxgk.c:484`)、`check_data_len`(`net/rxrpc/rxgk.c:537`)、`prepare_*`、`encrypt`/`decrypt`、`get_mic`/`verify_mic`;`crypto_krb5_calc_PRFplus`(`net/rxrpc/rxgk_kdf.c:86`) | RXGK 安全类(AFS 用):用 PRF+ 从会话密钥派生 transport key,再用本库做数据包的加密/校验 |
| `fs/afs/cm_security.c` | `find_enctype`、`prepare_encryption`/`checksum` | AFS 对 RXGK 的封装,读 `key_len` 生成随机 K0(`fs/afs/cm_security.c:157`) |
| `net/ceph/crypto.c` | `find_enctype`(固定 AES256-CTS-HMAC-SHA384-192,`net/ceph/crypto.c:52`)、`prepare_encryption`(`:63`) | Ceph 的 msgr2 安全模式;因为库不遵守 gfp,外面套了 `memalloc_noio_save()`(`:61`) |
| Crypto API 模板 `authenc`、skcipher `cts(cbc(...))`、shash `hmac`/`cmac` | 通过 `encrypt_name`/`cksum_name`/`derivation_enc`/`hash_name` 字符串按名分配 | 这些算法模块必须先于 `prepare_*` 加载,否则得到 `-ENOPKG` |

## 7. 注意事项与已知坑

1. **gfp 参数大部分地方不生效。** `crypto_krb5_prepare_encryption(…, gfp)` 把 `gfp` 传给 `derive_encrypt_keys()`,但 `authenc_derive_encrypt_keys()` 用 `GFP_KERNEL` 分配 blob(`crypto/krb5/rfc3961_simplified.c:446`);`crypto_alloc_aead/shash/sync_skcipher()` 内部一律 `GFP_KERNEL`(`crypto/krb5/krb5_api.c:210`、`:284`,`crypto/krb5/rfc3961_simplified.c:284`);加密/解密/MIC 路径的请求缓冲又硬编码 `GFP_NOFS`(`crypto/krb5/rfc3961_simplified.c:565`、`:627`、`:672`、`:735`;`crypto/krb5/rfc8009_aes2.c:198`、`:271`;`crypto/krb5/rfc6803_camellia.c:54`;`crypto/krb5/rfc8009_aes2.c:64`)。只有 `rfc3961_calc_DK()`/`calc_H()`/`calc_PRF()` 和 `crypto_krb5_calc_PRFplus()` 真正用了调用者的 `gfp`。在可能递归进文件系统的上下文里调用 `prepare_*` 的调用者(Ceph)只能自己用 `memalloc_noio_save()` 兜底(`net/ceph/crypto.c:61`)。
2. **checksum 不加密。** 见 §1 勘误;写抓包/互操作代码时不要把 M 当成密文的一部分去解。
3. **`Documentation/crypto/krb5.rst` 的 key 格式过时。** 以 §2.5 为准(authenc 格式,Ki ‖ Ke)。
4. **`rfc8009_encrypt()`/`decrypt()` 的 AAD 长度在 `CRYPTO_MINALIGN > 16` 的架构上是错的。** 见 §4.6:powerpc/xtensa/sh/nios2 及部分 mips 变体上 `krb5_aead_ivsize()` 会把 16 取整成 32/64/128,`assoclen` 与真实 IV 不符,RFC 8009 enctype 在这些平台上无法与其他实现对通。修法是用 `crypto_aead_ivsize()` 而不是取整值。
5. **`-EBUSY` 在 krb5enc 回调里未过滤**(`crypto/krb5enc.c:190`、`:307`);库内不会触发,单独复用模板配异步驱动时需留意。
6. **`rfc3961_verify_mic()` 忽略 hash 返回值**(`crypto/krb5/rfc3961_simplified.c:758`–`:759`)。
7. **`rfc8009_aes2.c` 两张表的 `hash_len = 20`**(`crypto/krb5/rfc8009_aes2.c:334`、`:357`)与 SHA-256/384 不符,但该字段只在 `rfc3961_calc_PRF()` 里用,而 RFC 8009 轮廓不走那条路径,所以是惰性错误;若将来有人把 rfc8009 表的 `profile` 改回 `rfc3961_simplified_profile`,PRF 会算错。
8. **不做 cipher state 链接。** RFC 3961 §5.3 / RFC 8009 §5 都定义了"下一条消息的 IV/状态来自上一条密文",本库每条消息都用全零初始状态(`krb5_aead_encrypt()` 的 `iv` 来自 `kzalloc`,`crypto/krb5/rfc3961_simplified.c:565`、`:588`),与 GSS-API/RXGK 的"每条消息独立"用法一致。
9. **scatterlist 必须正确终止。** `crypto_shash_update_sg()` 用 `sg_nents()` 而非 `nr_sg`(`crypto/krb5/rfc3961_simplified.c:90`)。
10. **`preconfounded` 只应给测试用。** 调用者自己填 confounder 时,随机性由调用者负责(`crypto/krb5/krb5_api.c:360` 的注释也这么建议)。
11. **`pad_len` 恒为 0。** CTS 的 m = 1,没有 padding;`how_much_buffer()` 也因此不考虑对齐(`crypto/krb5/krb5_api.c:73`)。解密后 `*_len` 包含明文本身,上层协议需自带长度或结束标记(RFC 3961 §3 decrypt 的要求)。
12. **`prepare_encryption()` 的派生开销可以摊销。** 它内部做两次 DK(各分配一个 skcipher),返回的 tfm 可以复用于同一 (K0, usage) 的多条消息;Ceph 就是为每个 usage 预先 prepare 了一组 tfm(`net/ceph/crypto.c:63`)。

## 8. 参考资料

- `Documentation/crypto/krb5.rst` —— 内核自带的 API 说明(key 格式一节已过时)
- `include/crypto/krb5.h` —— 公共 API 与常量;`crypto/krb5/internal.h` —— profile 与内部接口;`include/crypto/authenc.h` —— 共用的 key blob 定义
- RFC 3961 §5(simplified profile:DK/DR/n-fold/PRF/加密格式)、RFC 3962(AES-CTS-HMAC-SHA1-96)、RFC 4402(PRF+)、RFC 6803(Camellia-CTS-CMAC:§3 KDF、§6 加密格式、§10 向量)、RFC 8009(AES-CTS-HMAC-SHA2:§3 KDF、§5 格式、附录 A 向量)
- `crypto/authenc.c` —— `krb5enc` 的原型;`crypto/testmgr.c:5029`、`crypto/testmgr.h:37594` —— `krb5enc` 的 testmgr 向量
- 本系列:[04-crypto-hash.md](./04-crypto-hash.md)(shash/ahash、hmac/cmac)、[05-crypto-aead.md](./05-crypto-aead.md)(AEAD API、authenc、krb5enc 概览)、[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)(cts(cbc(...)))、[02-crypto-skcipher.md](./02-crypto-skcipher.md)
