# 07 非对称密钥与证书解析(X.509/PKCS#7/PKCS#8/PE 签名)

> **对应源码**:`crypto/asymmetric_keys/{asymmetric_type.c, asymmetric_keys.h, signature.c, restrict.c, public_key.c, x509_cert_parser.c, x509_public_key.c, x509_loader.c, x509_parser.h, x509.asn1, x509_akid.asn1, pkcs7_parser.c, pkcs7_verify.c, pkcs7_trust.c, pkcs7_parser.h, pkcs7.asn1, pkcs7_key_type.c, pkcs8_parser.c, pkcs8.asn1, verify_pefile.c, verify_pefile.h, mscode_parser.c, mscode.asn1, selftest.c, selftest.h, selftest_rsa.c, selftest_ecdsa.c, Makefile, Kconfig}`、`certs/system_keyring.c`、`certs/blacklist.c`、`include/keys/asymmetric-type.h`、`include/keys/asymmetric-subtype.h`、`include/keys/asymmetric-parser.h`、`include/keys/system_keyring.h`、`include/crypto/public_key.h`、`include/crypto/pkcs7.h`、`include/linux/verification.h`、`include/linux/keyctl.h`、`include/linux/key-type.h`、`include/linux/oid_registry.h`、`include/uapi/linux/keyctl.h`、`include/uapi/linux/module_signature.h`、`lib/asn1_decoder.c`、`include/linux/asn1_ber_bytecode.h`、`scripts/asn1_compiler.c`、`scripts/Makefile.build`、`security/keys/key.c`、`security/keys/keyring.c`、`security/keys/keyctl.c`、`security/keys/keyctl_pkey.c`、`kernel/module/signing.c`、`crypto/Makefile`、`certs/Kconfig`、`init/Kconfig`、`security/integrity/Kconfig`
> **内核版本**:v7.3.9

## 1. 概述

[06 篇](./06-crypto-asymmetric.md)讲的是"怎么算":akcipher/kpp/sig 三类 Crypto API 以及 RSA、ECDSA、ML-DSA 等算法实现。本篇讲的是"信谁":内核把公钥、证书和签名消息装进 **keyring**,解析 X.509 证书与 PKCS#7 签名消息,沿证书链一路验到一张**系统信任的**证书,最后把"这段数据是否被某个可信密钥签过"的结论交给模块加载器、kexec、固件加载、IMA/EVM 等消费者。

`crypto/asymmetric_keys/` 围绕四个概念组织:

- **`asymmetric` 密钥类型**(`asymmetric_type.c`):一个"容器"类型,本身不懂任何密钥格式。`add_key("asymmetric", …)` 收到的 blob 交给一串**解析器**(`struct asymmetric_key_parser`)依次尝试,第一个认出格式的解析器负责填充 payload 并决定子类型。
- **子类型**(`struct asymmetric_key_subtype`):描述"这把钥匙能做什么"。树内只有 `public_key` 一个子类型(`crypto/asymmetric_keys/public_key.c:461`),它把 `struct public_key` 里的裸密钥交给 Crypto API 的 `sig`/`akcipher` 前端去验证、签名、加解密。
- **证书/消息格式解析器**:X.509(`x509_cert_parser.c` + `x509_public_key.c`)和 PKCS#8 私钥(`pkcs8_parser.c`)是 `asymmetric` 类型的解析器;PKCS#7(`pkcs7_parser.c`)不是密钥解析器,而是"签名消息"的解析/验证/信任链库,由 `verify_pkcs7_signature()` 统一驱动;PE/Authenticode(`verify_pefile.c`)再包一层。
- **信任**(`restrict.c`、`pkcs7_trust.c`、`certs/system_keyring.c`):谁能把证书链进 `.builtin_trusted_keys`/`.secondary_trusted_keys` 等系统密钥环(`restrict_link_by_*`),以及一条 PKCS#7 签名链怎样才算"落在我信任的密钥上"(`pkcs7_validate_trust()`)。

所有 ASN.1 格式都用构建期生成的解码器解析:`scripts/asn1_compiler` 把 `*.asn1` 编译成 `*.asn1.c/.h`(`scripts/Makefile.build:454`–`:459`),运行时 `lib/asn1_decoder.c:167(asn1_ber_decoder)` 按字节码逐标签匹配并回调 C 函数。各解析器就是一组"回调把看到的字段记到上下文里"的函数。

```mermaid
flowchart TD
    U["用户态:add_key(2) / keyctl(KEYCTL_PKEY_*, KEYCTL_RESTRICT_KEYRING)"]
    K["security/keys/:key_create_or_update → preparse → restrict check → instantiate<br/>keyctl_pkey.c → key_type.asym_query / asym_eds_op / asym_verify_signature"]
    T["key_type_asymmetric  asymmetric_type.c<br/>解析器链 x509 → pkcs8;id:/ex:/dn: 匹配;find_asymmetric_key"]
    R["restrict.c:restrict_link_by_signature / by_ca / by_digsig / key_or_keyring[_chain]"]
    S["public_key 子类型 public_key.c<br/>software_key_determine_akcipher → sig/akcipher 名字"]
    X["x509_cert_parser.c + x509.asn1/x509_akid.asn1<br/>x509_public_key.c:x509_key_preparse"]
    P8["pkcs8_parser.c + pkcs8.asn1(仅 RSA 私钥)"]
    C["Crypto API:crypto_sig / crypto_akcipher(06 篇)"]
    V["verify_pkcs7_signature()  certs/system_keyring.c"]
    P7["pkcs7_parser.c + pkcs7.asn1 → pkcs7_verify.c → pkcs7_trust.c"]
    PE["verify_pefile.c + mscode_parser.c(Authenticode)"]
    KR["系统密钥环:.builtin_trusted_keys / .secondary_trusted_keys / .machine / .platform<br/>certs/system_keyring.c;黑名单 certs/blacklist.c"]
    L["消费者:kernel/module/signing.c、kexec、firmware、IMA/EVM、fs-verity、dm-verity、ubifs、BPF kfunc、IPE"]

    U --> K
    K --> T
    T --> X
    T --> P8
    X --> S
    P8 --> S
    T --> R
    S --> C
    L --> V
    L --> PE
    V --> P7
    PE --> V
    P7 --> X
    P7 --> S
    P7 --> KR
    R --> KR
    V --> KR
```

几条贯穿全篇的事实,先放在这里:

1. `asymmetric` 类型的 payload 是四个指针字(`include/keys/asymmetric-type.h:22`):`asym_crypto`(密钥本体,这里是 `struct public_key *`)、`asym_subtype`、`asym_key_ids`(`struct asymmetric_key_ids *`,三个标识符)、`asym_auth`(`struct public_key_signature *`,签发者的签名;PKCS#8 私钥没有,为 NULL)。
2. 密钥的查找不走描述符哈希,而是 `keyring_search()` 的**遍历模式**(`KEYRING_SEARCH_LOOKUP_ITERATE`,`crypto/asymmetric_keys/asymmetric_type.c:342`),按 `id:<hex>`/`ex:<hex>`/`dn:<hex>` 三种前缀比较二进制标识符。
3. 验证分三步且彼此独立:`pkcs7_verify()` 只检查消息**内部**自洽(摘要、签名、消息里自带的证书链),`pkcs7_validate_trust()` 才去系统密钥环里找**外部**信任锚,`is_key_on_revocation_list()` 再把黑名单密钥环当作"信任环"跑一遍同样的函数,命中即拒绝。
4. 子类型、解析器都是可插拔的,但树内只有 `public_key` 一个子类型、x509/pkcs8 两个解析器;TPM 等硬件子类型的接口早已预留(`Documentation/crypto/asymmetric-keys.rst` "Asymmetric Key Subtypes")。

## 2. 关键数据结构

### 2.1 四个 payload 槽位与两类"插件"

| 对象 | 定义 | 内容 / 约定 |
| ---- | ---- | ----------- |
| `enum asymmetric_payload_bits` | `include/keys/asymmetric-type.h:22` | `asym_crypto`(0)、`asym_subtype`(1)、`asym_key_ids`(2)、`asym_auth`(3);取回用 `asymmetric_key_ids()`(`:70`)、`asymmetric_key_public_key()`(`:76`)、`asymmetric_key_subtype()`(`include/keys/asymmetric-subtype.h:55`) |
| `struct asymmetric_key_subtype` | `include/keys/asymmetric-subtype.h:24` | `owner`(模块,preparse 时 `__module_get`,destroy 时 `module_put`)、`name`/`name_len`、`describe()`、`destroy(crypto, auth)`、`query()`、`eds_op()`(加解密/签名)、可选的 `verify_signature()`(`:43`) |
| `struct asymmetric_key_parser` | `include/keys/asymmetric-parser.h:18` | `link`、`owner`、`name`、`parse(struct key_preparsed_payload *)`;**约定返回 `-EBADMSG` 表示"不是我"**,类型前端据此试下一个(`:27`) |
| `struct key_type key_type_asymmetric` | `crypto/asymmetric_keys/asymmetric_type.c:607` | `.preparse`/`.free_preparse`/`.match_preparse`/`.match_free`/`.destroy`/`.describe`/`.lookup_restriction`,以及 `.instantiate = generic_key_instantiate`(`security/keys/key.c:1213`,把 preparsed 四个字直接拷进 `key->payload`)和三个 `asym_*` 钩子(`:617`–`:619`) |

`struct key_type` 里的 `asym_query`/`asym_eds_op`/`asym_verify_signature` 三个钩子(`include/linux/key-type.h:156`–`:160`)是 KEYCTL_PKEY 系列的入口;只有 `key_type_asymmetric` 填了它们,所以其他类型的密钥对 `KEYCTL_PKEY_*` 返回 `-EOPNOTSUPP`(`security/keys/keyctl_pkey.c:103`、`:194`–`:208`)。

### 2.2 标识符:`asymmetric_key_id` 与 `asymmetric_key_ids`

```c
struct asymmetric_key_id {                  /* include/keys/asymmetric-type.h:50 */
	unsigned short	len;
	unsigned char	data[] __counted_by(len);
};
struct asymmetric_key_ids {                 /* :55 */
	void		*id[3];
};
```

`struct asymmetric_key_ids` 三个槽位的**实际**语义(以 X.509 路径为准,`crypto/asymmetric_keys/x509_public_key.c:218`–`:220`):

| 槽位 | X.509 填入的内容 | 来源 | 谁用它查找 |
| ---- | ---------------- | ---- | ---------- |
| `id[0]` | 签发者 DN ‖ 序列号(`raw_issuer ‖ raw_serial`) | `crypto/asymmetric_keys/x509_cert_parser.c:120(asymmetric_key_generate_id)` | PKCS#7 SignerInfo 的 `issuerAndSerialNumber`(CMS ver 1);`find_asymmetric_key(.., id_0, id_1, ..)` 的首选;`ex:` 匹配 |
| `id[1]` | `subjectKeyIdentifier` 扩展(可选) | `crypto/asymmetric_keys/x509_cert_parser.c:594` | CMS ver 3 的 `subjectKeyIdentifier`;`id:` 的部分匹配;描述符里的末尾 4 字节(`crypto/asymmetric_keys/asymmetric_type.c:383`) |
| `id[2]` | 主体 DN(`raw_subject`) | `crypto/asymmetric_keys/x509_public_key.c:220` | `dn:` 精确匹配(`asymmetric_key_cmp_name`,`crypto/asymmetric_keys/asymmetric_type.c:285`) |

头文件注释(`:29`–`:48`)把 (2)/(3) 描述为"Issuer & Subject Unique IDs"和"Auth & Subject Key Identifiers",这是设计初衷;实际代码把 `id[1]` 当 SKID、`id[2]` 当主体 DN 用,PKCS#7 侧把 `auth_ids[]` 也按同样布局填(`crypto/asymmetric_keys/pkcs7_parser.c:733`)。`id[0]` 是"把 PKCS#7 签名映射到 X.509 证书的唯一合法方式",因为它正是 `x509_note_issuer`/`x509_note_serial` 与 `pkcs7_sig_note_issuer`/`pkcs7_sig_note_serial` 各自从**同一对 DER 字段**上切下来的字节,比较时不做任何规范化(`crypto/asymmetric_keys/pkcs7_verify.c:190`),所以签发者名字的编码必须逐字节一致。

三个比较函数:`asymmetric_key_id_same()`(长度相等且 `memcmp` 为 0,`crypto/asymmetric_keys/asymmetric_type.c:168`)、`asymmetric_key_id_partial()`(`kid1` **以** `kid2` 为后缀即匹配,`:185`,注意方向:钥匙的 ID 以后缀方式包含查询串)、`asymmetric_key_generate_id(val1, len1, val2, len2)`(把两段拼成一个 ID,`:140`,做溢出检查)。描述符里的 `id:` 查询经 `asymmetric_key_hex_to_key_id()`(`:232`)转成二进制;`__asymmetric_key_hex_to_key_id()`(`:225`)是给 `ca_keys=` 启动参数复用的预分配版本。

### 2.3 `struct public_key` 与 `struct public_key_signature`

```c
struct public_key {                         /* include/crypto/public_key.h:23 */
	void *key;          /* DER 编码的 SubjectPublicKeyInfo.subjectPublicKey 内容(BIT STRING 去掉首字节) */
	u32 keylen;
	enum OID algo;      /* SubjectPublicKeyInfo.algorithm 的 OID */
	void *params;       /* AlgorithmIdentifier.parameters 的原始 DER */
	u32 paramlen;
	bool key_is_private;
	const char *id_type;     /* "X509" / "PKCS8" */
	const char *pkey_algo;   /* "rsa"、"ecdsa-nist-p256"、"ecrdsa"、"mldsa65"… */
	unsigned long key_eflags;    /* KEY_EFLAG_CA / DIGITALSIG / KEYCERTSIGN,bit 0/1/2  :33-:35 */
};
struct public_key_signature {               /* :43 */
	struct asymmetric_key_id *auth_ids[3];  /* 签发者 serial‖issuer、签发者 SKID、签发者 DN */
	u8 *s;   u8 *m;                         /* 签名;待验证的摘要或原始数据 */
	u32 s_size, m_size;
	bool m_free;                            /* m 是否由本结构持有 */
	bool algo_takes_data;                   /* T:算法自己处理"摘要"(ML-DSA),m 是原始数据 */
	const char *pkey_algo, *hash_algo, *encoding;
};
```

`public_key` 的 `key` 字段就是 Crypto API `set_pub_key()` 收到的 blob(见 §3.10),`algo`/`params` 来自 X.509 的第二个 `AlgorithmIdentifier`(`crypto/asymmetric_keys/x509_cert_parser.c:485(x509_note_params)`:只在 `raw_subject` 已出现且 `key` 尚未出现时记录,即跳过 TBSCertificate.signature、取 subjectPublicKeyInfo 里的那个、忽略外层 signatureAlgorithm)。`key_eflags` 是从 `keyUsage`/`basicConstraints` 扩展提炼出来的三个布尔位,专供 `restrict_link_by_ca()`/`restrict_link_by_digsig()` 使用。

`public_key_signature` 同时服务于"证书的签发者签名"(`asym_auth` 槽位)和"PKCS#7 SignerInfo 的签名"。`hash_algo == "none"` 只出现在两种情形:RSA `pkcs1` 编码且调用者没给哈希(`crypto/asymmetric_keys/public_key.c:96`),以及 `algo_takes_data` 的算法(ML-DSA)。`m_free` 为真时 `public_key_signature_free()`(`crypto/asymmetric_keys/signature.c:23`)会释放 `m`,PKCS#7 在"直接引用消息内容"时把它置假(`crypto/asymmetric_keys/pkcs7_verify.c:39`)。

### 2.4 `struct x509_certificate`(`crypto/asymmetric_keys/x509_parser.h:14`)

| 字段组 | 字段 | 说明 |
| ------ | ---- | ---- |
| 链表/链 | `next`、`signer`、`index` | `next` 串起 PKCS#7 携带的证书列表;`signer` 由 `pkcs7_verify_sig_chain()` 填,指向列表中签发它的证书(自签根指向自己);`index` 是列表序号,从 1 起 |
| 密钥与签名 | `pub`、`sig` | 解析完就被 `x509_key_preparse()` 搬走(`crypto/asymmetric_keys/x509_public_key.c:236`–`:239`) |
| 黑名单 | `sha256[32]`、`blacklisted` | TBS 的 SHA-256,`x509_get_sig_params()` 算出后查 `BLACKLIST_HASH_X509_TBS` |
| 名字与 ID | `issuer`、`subject`(拼出的字符串)、`id`、`skid` | 字符串由 `x509_fabricate_name()` 从 O/CN/email 拼出 |
| 有效期 | `valid_from`、`valid_to`(`time64_t`) | `x509_decode_time()` |
| 原始 DER 指针 | `tbs`/`tbs_size`、`raw_sig`、`raw_serial`、`raw_issuer`、`raw_subject`、`raw_skid` | 全部**指向输入缓冲**,不拷贝;解析函数返回后输入 blob 必须仍然有效,直到 `x509_key_preparse()` 完成 |
| 状态 | `seen`、`verified`、`self_signed`、`unsupported_sig`、`blacklisted` | `seen`/`verified` 是 `pkcs7_verify_sig_chain()` 与 `pkcs7_validate_trust_one()` 的循环防护与缓存 |

### 2.5 `struct pkcs7_message` 与 `struct pkcs7_signed_info`(`crypto/asymmetric_keys/pkcs7_parser.h:52`、`:17`)

```c
struct pkcs7_message {
	struct x509_certificate *certs;   /* 消息携带的证书(链表) */
	struct x509_certificate *crl;
	struct pkcs7_signed_info *signed_infos;   /* 每个 SignerInfo 一块 */
	u8 version;           /* SignedData.version:1(PKCS#7/CMS v1)或 3(CMS v3) */
	bool have_authattrs;  /* 任一 SignerInfo 带 authenticatedAttributes */
	bool authattrs_rej_waivable;   /* CONFIG_PKCS7_WAIVE_AUTHATTRS_REJECTION_FOR_MLDSA */
	enum OID data_type;   /* OID_data 或 OID_msIndirectData(Authenticode) */
	size_t data_len, data_hdrlen;  const void *data;   /* 内容;分离签名时为 NULL */
};
struct pkcs7_signed_info {
	struct pkcs7_signed_info *next;
	struct x509_certificate *signer;     /* pkcs7_find_key() 找到的签发者证书 */
	unsigned index;
	bool unsupported_crypto, blacklisted;
	const void *msgdigest;  unsigned msgdigest_len;    /* messageDigest 属性 */
	const void *authattrs;  unsigned authattrs_len;    /* [0] IMPLICIT SET OF 的原始 DER(含头) */
	unsigned long aa_set;   /* sinfo_has_content_type / signing_time / message_digest / smime_caps / ms_opus_info / ms_statement_type */
	time64_t signing_time;
	struct public_key_signature *sig;
};
```

要点:`pkcs7_message`、所有 `pkcs7_signed_info` 和它们的 `sig` 都是 `kzalloc` 出来的独立对象,但 `certs` 链表里的 `x509_certificate` 是 `pkcs7_extract_cert()` 调 `x509_cert_parse()` **完整解析**出来的(包括自签名检查),其 `raw_*` 指针同样落在输入缓冲内。`pkcs7_free_message()`(`crypto/asymmetric_keys/pkcs7_parser.c:57`)负责整体回收。

### 2.6 KEYCTL_PKEY 参数(`include/linux/keyctl.h:13`–`:40`)

| 结构 | 字段 | 来源 |
| ---- | ---- | ---- |
| `struct kernel_pkey_query` | `supported_ops`(`KEYCTL_SUPPORTS_*` 位)、`key_size`(位)、`max_data_size`、`max_sig_size`、`max_enc_size`、`max_dec_size` | 由子类型 `query()` 填;`keyctl_pkey_params_get_2()` 用它校验用户给的 `in_len`/`out_len` 并把 `out_len` 钳到上限(`security/keys/keyctl_pkey.c:151`–`:188`) |
| `struct kernel_pkey_params` | `key`、`encoding`(默认 `"raw"`,`:87`)、`hash_algo`、`info`(`enc=… hash=…` 串的副本,`:38(keyctl_pkey_params_parse)`)、`in_len`、`out_len`/`in2_len`(union)、`op` | 用户态 `struct keyctl_pkey_params` + info 串 |

`enum kernel_pkey_operation`(`:22`)四种取值直接对应 `KEYCTL_PKEY_ENCRYPT/DECRYPT/SIGN/VERIFY`(`include/uapi/linux/keyctl.h:65`–`:68`)。

## 3. 核心流程

### 3.1 注册:类型、解析器链与初始化顺序

```text
crypto/Makefile:198                obj-$(CONFIG_ASYMMETRIC_KEY_TYPE) += asymmetric_keys/
asymmetric_keys/Makefile:6-13      asymmetric_keys-y = asymmetric_type.o restrict.o signature.o;obj-… += public_key.o
asymmetric_key_init()              asymmetric_type.c:671   module_init → register_key_type(&key_type_asymmetric)
x509_key_init()                    x509_public_key.c:256  module_init → register_asymmetric_key_parser(&x509_key_parser{name="x509",:247})
pkcs8_key_init()                   pkcs8_parser.c:166      module_init → register_asymmetric_key_parser(&pkcs8_key_parser{name="pkcs8",:159})
register_asymmetric_key_parser()   asymmetric_type.c:627   down_write;按 name 查重 → -EEXIST;list_add_tail;pr_notice
system_trusted_keyring_init()      certs/system_keyring.c:226  device_initcall:分配 .builtin_trusted_keys(:231)、.secondary_trusted_keys(:242)并链接
load_system_certificate_list()     certs/system_keyring.c:279  late_initcall → x509_load_certificate_list(编译进内核的证书, builtin)
fips_signature_selftest_init()     selftest.c:68           late_initcall:RSA/ECDSA 自测(§5)
```

三个 `module_init` 之间没有显式顺序依赖:`x509_key_parser` 与 `pkcs8_key_parser` 只在 `parse()` 被调用时才引用 `public_key_subtype`,而 `asymmetric_type.o` 在 `asymmetric_keys-y` 中排第一位(`Makefile:8`),同一目标内先注册。`x509_key_parser.o` 等 X.509 对象依赖生成的 `x509.asn1.h`/`x509_akid.asn1.h`(`Makefile:30`–`:35`),PKCS#7 同理(`:53`–`:62`)。

### 3.2 `add_key("asymmetric")`:从 blob 到密钥

```text
key_create_or_update()                     security/keys/key.c:1032
  ├─ key->type->preparse(&prep)            :1117
  │    asymmetric_key_preparse()           asymmetric_type.c:399
  │      ├─ datalen == 0 → -EINVAL
  │      ├─ ret = -EBADMSG                  :411
  │      └─ down_read(parsers_sem);list_for_each_entry(parser)  :412
  │            ret = parser->parse(prep);ret != -EBADMSG 即 break
  │      x509_key_preparse()               x509_public_key.c:164   → §3.3/§3.4
  │      pkcs8_key_preparse()               pkcs8_parser.c:136     → §3.13
  ├─ __key_link_begin → restrict_link->check(keyring, type, &prep.payload, restrict_link->key)   key.c:900-904
  │      (KEY_ALLOC_BYPASS_RESTRICTION 时跳过;check 即 §3.11 的 restrict_link_by_*)
  └─ generic_key_instantiate()             key.c:1213   把 prep.payload.data[0..3] 与 description 搬进 struct key
```

解析器链顺序即注册顺序(本树通常是 x509、pkcs8),解析器之间靠 `-EBADMSG` 区分"格式不符"与"格式对但内容坏":后者应返回别的错误码让链**停止**。例如 X.509 解析器把所有 ASN.1 错误统一成 `-EBADMSG`(`asn1_ber_decoder` 返回值)或 `-ENOPKG`(算法不支持),所以一个畸形的 X.509 blob 不会再被交给 PKCS#8 解析器——除非它的顶层标签碰巧也过不了 X.509 的第一个 `SEQUENCE`。

### 3.3 X.509 解析:`x509_cert_parse()` 与 ASN.1 回调

```text
x509_cert_parse(data, datalen)                    x509_cert_parser.c:61
  ├─ kzalloc cert / cert->pub / cert->sig / ctx,均挂 __free() 自动释放
  ├─ asn1_ber_decoder(&x509_decoder, ctx, data, datalen)        :85   按下表回调顺序填充
  ├─ if (ctx->raw_akid) asn1_ber_decoder(&x509_akid_decoder, …) :93   AKID 第二遍
  ├─ cert->pub->key = kmemdup(ctx->key, key_size)                :101  唯一的深拷贝
  ├─ cert->pub->params/paramlen/algo = ctx->params/…/key_algo
  ├─ x509_get_sig_params(cert)                                   :115  → §4.3
  ├─ cert->id = serial ‖ issuer                                  :120
  └─ x509_check_for_self_signed(cert)                            :129  → §4.3
```

`x509.asn1` 的字段顺序与回调(解码器严格按文法顺序匹配,所以回调被调用的先后是确定的):

| 文法位置 | 回调(定义行) | 做了什么 |
| -------- | ------------- | -------- |
| `Certificate.tbsCertificate` | `x509_note_tbs_certificate` `:161` | `cert->tbs = value - hdrlen`、`tbs_size = vlen + hdrlen`:保留**含头**的 TBS 原文,供摘要 |
| `serialNumber` | `x509_note_serial` `:336` | 记 `raw_serial`/`raw_serial_size`(DER INTEGER 内容,可能带前导 0) |
| `TBSCertificate.signature` → `algorithm` OID | `x509_note_OID`(`:141`,只记 `ctx->last_oid`) → `x509_note_sig_algo` `:178` | 把 OID 翻成 `sig->hash_algo`/`pkey_algo`/`encoding`(见下表),并保存 `ctx->sig_algo` |
| `issuer` | `x509_note_issuer` `:452` | 记 `raw_issuer`;若 `auth_ids[2]` 为空则填入 issuer DN(`:466`);`x509_fabricate_name()` 拼字符串 |
| `validity.notBefore/notAfter` | `x509_note_not_before`/`_after` `:762`/`:770` → `x509_decode_time` `:685` | UTCTime/GeneralizedTime → `time64_t` |
| `subject` | `x509_note_subject` `:472` | 记 `raw_subject`,拼字符串 |
| `subjectPublicKeyInfo.algorithm.parameters` | `x509_note_params` `:485` | 记 SPKI 的 AlgorithmIdentifier 原文(§2.3) |
| `subjectPublicKeyInfo.subjectPublicKey` | `x509_extract_key_data` `:506` | 按 OID 定 `pub->pkey_algo`;去掉 BIT STRING 首字节(未用位数,必须为 0)后记 `ctx->key` |
| `extensions[*].extnValue` | `x509_note_OID` → `x509_process_extension` `:570` | SKID(`:580`)、keyUsage(`:599`)、AKID(`:627`,只记原文)、basicConstraints(`:634`) |
| `Certificate.signatureAlgorithm` | `x509_note_sig_algo`(再次) | 必须与 TBS 内的 OID 一致,见 `x509_note_signature` |
| `Certificate.signature` | `x509_note_signature` `:297` | `last_oid != ctx->sig_algo` → `-EINVAL`(`:310`);去掉 BIT STRING 首字节后记 `raw_sig` |

签名算法 OID 到 `(pkey_algo, encoding, hash_algo)` 的映射(`x509_note_sig_algo`,`:178`–`:292`):

| OID 组 | `pkey_algo` | `encoding` | `hash_algo` | 其他 |
| ------ | ----------- | ---------- | ----------- | ---- |
| `sha{1,224,256,384,512}WithRSAEncryption`、`id_rsassa_pkcs1_v1_5_with_sha3_{256,384,512}` | `rsa` | `pkcs1` | 对应 sha* | `rsa_pkcs1:` `:271` |
| `id_ecdsa_with_sha{1,224,256,384,512}`、`id_ecdsa_with_sha3_*` | `ecdsa` | `x962` | 对应 sha* | `ecdsa:` `:281`;签名侧 `pkey_algo` 是不带曲线的 `"ecdsa"`,与钥匙侧 `"ecdsa-nist-pXXX"` 的差异由 `public_key_verify_signature()` 特判(§3.10) |
| `gost2012Signature256/512` | `ecrdsa` | `raw` | `streebog256/512` | `:276` |
| `id_ml_dsa_44/65/87` | `mldsa44/65/87` | `raw` | `none`,`algo_takes_data = true` | `ml_dsa:` `:286` |
| 其他 | — | — | — | `-ENOPKG`(`:187`),整个证书解析失败 |

钥匙算法 OID 到 `pub->pkey_algo`(`x509_extract_key_data`,`:506`–`:562`):`rsaEncryption` → `rsa`(`:515`);`gost2012PKey256/512` → `ecrdsa`;`id_ecPublicKey` → 再解一次 `params` 里的曲线 OID,`prime192v1/prime256v1/ansip384r1/ansip521r1` → `ecdsa-nist-p192/256/384/521`(`:522`–`:540`),其他曲线 `-ENOPKG`;`id_ml_dsa_44/65/87` → `mldsa44/65/87`(`:543`–`:550`)。

扩展的提炼规则(`x509_process_extension`):

- **subjectKeyIdentifier**:要求 `v[0] == ASN1_OTS`、`v[1] == vlen - 2`(`:582`–`:585`),即 OCTET STRING 里直接套 OCTET STRING;重复出现 `-EBADMSG`;`cert->skid` = 内容本身。
- **keyUsage**:`v[3] & 0x80` → `KEY_EFLAG_DIGITALSIG`;`v[3] & 0x04`(在 `v[1] == 0x02` 或 `0x03` 两种长度下)→ `KEY_EFLAG_KEYCERTSIGN`(`:619`–`:623`);`v[2] >= 8`(未用位数不合理)拒绝。bit 位置来自 RFC 5280 §4.2.1.3。
- **authorityKeyIdentifier**:只保存 `raw_akid`/`raw_akid_size`,主解码结束后再跑一遍 `x509_akid_decoder`:`keyIdentifier [0]` → `auth_ids[1]`(`x509_akid_note_kid` `:781`),`authorityCertIssuer.[4] directoryName` → 暂存 `akid_raw_issuer`(`:804`),`authorityCertSerialNumber [2]` → `auth_ids[0] = serial ‖ akid_raw_issuer`(`:820`,要求 issuer 先出现)。
- **basicConstraints**:空 `SEQUENCE` 视为 `CA:FALSE`(DER 省略默认值,`:654`–`:656`);`BOOLEAN TRUE(0xFF)` → `KEY_EFLAG_CA`(`:658`);其他编码 `-EBADMSG`。

名字拼凑(`x509_fabricate_name` `:378`):优先 `CN`,若有 `O` 且 CN 不以 O(或 O 的前 7 字节)开头则拼成 `O: CN`;否则退到 `O`,再退到 `emailAddress`;三段都空则空串。`x509_extract_name_segment()`(`:349`)在遍历 Name 时按 `last_oid` 记录三段的大小与偏移。

### 3.4 从证书到密钥:`x509_key_preparse()`

```text
x509_key_preparse(prep)                       x509_public_key.c:164
  ├─ cert = x509_cert_parse(prep->data, prep->datalen)
  ├─ cert->pub->id_type = "X509"              :181
  ├─ if (cert->unsupported_sig) 释放 cert->sig 并置 NULL   :183-185  (证书可以被加载,但无法证明谁签的它)
  ├─ if (cert->blacklisted) return -EKEYREJECTED           :192
  ├─ 描述符 = "<subject>: <hex(skid 或 serial)>"           :196-213   (有 SKID 用 SKID,否则用序列号)
  ├─ kids->id[0]=cert->id; id[1]=cert->skid; id[2]= raw_subject   :218-220
  ├─ __module_get(public_key_subtype.owner)               :227
  ├─ prep->payload.data[asym_subtype/asym_key_ids/asym_crypto/asym_auth] = …   :228-231
  ├─ prep->description = desc; prep->quotalen = 100        :232-233
  └─ cert->pub/id/skid/sig = NULL(所有权转移,让 __free 不再释放)   :236-239
```

### 3.5 查找与匹配:`id:`/`ex:`/`dn:`

`asymmetric_key_match_preparse()`(`crypto/asymmetric_keys/asymmetric_type.c:308`)识别三种前缀:`id:`(部分匹配,`:318`)、`ex:`(精确匹配 id[0]/id[1],`:323`)、`dn:`(精确匹配 id[2],`:327`);其余走默认的描述符精确匹配。三者都设 `lookup_type = KEYRING_SEARCH_LOOKUP_ITERATE`(`:342`),因此 keyring 不做哈希查找,而是对每个候选 key 调 `cmp`(`asymmetric_key_cmp` `:259` → `asymmetric_match_key_ids` `:203` 对 `kids->id[0]`、`id[1]` 各试一次)。

`find_asymmetric_key(keyring, id_0, id_1, id_2, partial)`(`:43`)是内核内部的标准入口:

```text
选择 lookup 串:id_0 优先,其次 id_1,再次 id_2;全空 → WARN_ON + -EINVAL      :55-66
拼串:(!id_0 && !id_1) ? "dn:" : (partial ? "id:" : "ex:") + bin2hex(lookup)     :69-86
ref = keyring_search(keyring, &key_type_asymmetric, req, true)                    :90
  └─ -EACCES/-ENOTDIR/-EAGAIN 统一改报 -ENOKEY                                    :97-104
key = key_ref_to_ptr(ref)
if (id_0 && id_1):  找到的 key 必须 kids->id[1] 非空且 == id_1,否则 -EKEYREJECTED   :108-118
```

注意两点:(1)`id_1` 只在"同时给了 `id_0`"时参与**二次校验**,它自己不会成为 lookup 串——所以 CMS ver 3 只带 SKID 的 SignerInfo 要靠调用者把 SKID 放在 `id_0` 位置(`crypto/asymmetric_keys/pkcs7_parser.c:718`–`:724` 正是这么做的);(2)查到一把 key 后 `keyring_search` 已持有引用,拒绝路径必须 `key_put()`(`:126`)。

### 3.6 PKCS#7 解析:`pkcs7_parse_message()`

```text
pkcs7_parse_message(data, datalen)             pkcs7_parser.c:136
  ├─ kzalloc ctx / msg / sinfo / sinfo->sig
  ├─ asn1_ber_decoder(&pkcs7_decoder, …)        :160
  │    PKCS7ContentInfo.contentType        pkcs7_check_content_type :345  只接受 OID_signed_data
  │    SignedData.version                  pkcs7_note_signeddata_version :362  只接受 1 或 3
  │    contentInfo                         pkcs7_note_content :497  OID_data 或 OID_msIndirectData → msg->data_type
  │    [0] EXPLICIT content                 pkcs7_note_data :517  → msg->data/data_len/data_hdrlen(分离签名时缺失)
  │    certificates [0]/[2]                pkcs7_extract_cert :439 → x509_cert_parse(修正 hdrlen、处理不定长 EOC :457-461)  :463
  │                                         pkcs7_note_certificate_list :479  把链表挂到 msg->certs
  │    SignerInfo.version                  pkcs7_note_signerinfo_version :396  1 → issuerAndSerialNumber;3 → SKID(expect_skid)
  │    digestAlgorithm                     pkcs7_sig_note_digest_algo :243  sha1/224/256/384/512、sm3、streebog、sha3-* → hash_algo
  │    authenticatedAttributes [0]         pkcs7_sig_note_authenticated_attr :534 / pkcs7_sig_note_set_of_authattrs :617
  │    digestEncryptionAlgorithm           pkcs7_sig_note_pkey_algo :293 → pkey_algo/encoding(mldsa 还置 algo_takes_data)
  │    encryptedDigest                     pkcs7_sig_note_signature :687 → sig->s(kmemdup)
  │    SignerInfo 结束                     pkcs7_note_signed_info :704 → auth_ids[0] = serial‖issuer 或 skid;挂链表;分配下一个 sinfo
  ├─ pkcs7_check_authattrs(msg)                :166  → 见下
  └─ 释放 ctx 上未挂链的证书与多余 sinfo
```

SignerInfo 版本决定签名者标识:ver 1 用 `issuerAndSerialNumber`(回调 `pkcs7_sig_note_issuer` `:658`/`pkcs7_sig_note_serial` `:645`),ver 3 用 `[0] subjectKeyIdentifier`(`pkcs7_sig_note_skid` `:671`);`pkcs7_note_signed_info()` 在 `:718`–`:724` 按此生成 `auth_ids[0]`。ver 1 与 SignedData ver 3(或反之)的组合是 `-EBADMSG`(`:431`)。

认证属性的处理:

- `pkcs7_sig_note_authenticated_attr()`(`:534`)按 OID 记录:`contentType` 必须与全局 `data_type` 一致(`:545`–`:554`,否则 `-EBADMSG`);`messageDigest` 必须是 OCTET STRING(`:566`);`signingTime` 用 `x509_decode_time()` 解析;`smimeCapabilities`、`msSpOpusInfo`、`msStatementType` 只允许出现在 Authenticode(`OID_msIndirectData`)消息里,否则 `-EKEYREJECTED`(`:575`–`:606`)。每个属性只允许出现一次,重复 `-EKEYREJECTED`(`:610`)。
- `pkcs7_sig_note_set_of_authattrs()`(`:617`)要求 `contentType` 与 `messageDigest` 必须都在(`:625`–`:627`),然后**原样保存** `[0] IMPLICIT SET OF …` 的 DER(含头):`authattrs = value - hdrlen`、`authattrs_len = vlen + hdrlen`(`:637`)。摘要时要把它改回 `SET` 标签(§4.4)。
- `pkcs7_check_authattrs()`(`:86`)要求所有 SignerInfo 要么都有、要么都没有 authattrs(`-EINVAL`);对没有 authattrs 且 `algo_takes_data` 的签名把 `hash_algo` 设为 `"none"`(`:107`、`:122`);`CONFIG_PKCS7_WAIVE_AUTHATTRS_REJECTION_FOR_MLDSA` 下 `authattrs_rej_waivable` 初值 true,只要任一带 authattrs 的 SignerInfo 不是 ML-DSA 就清零(`:96`–`:118`),`pkcs7_verify()` 据此决定是否放行模块签名的 authattrs(§3.7)。

### 3.7 PKCS#7 验证:`pkcs7_verify()` —— 消息内部自洽

```text
pkcs7_verify(pkcs7, usage)                         pkcs7_verify.c:412
  ├─ usage 检查(见下表)                           :420-462
  └─ for each sinfo: pkcs7_verify_one(pkcs7, sinfo)  :334
       ├─ pkcs7_digest(pkcs7, sinfo)                :22   → §4.4
       ├─ pkcs7_find_key(pkcs7, sinfo)              :176  在 msg->certs 里找 id == sig->auth_ids[0] 的证书 → sinfo->signer(:190-:196);找不到不报错,留给信任阶段
       ├─ (有 signingTime)必须在 signer 有效期内    :363-369  否则 -EKEYREJECTED(不比系统时钟)
       ├─ public_key_verify_signature(signer->pub, sinfo->sig)   :372
       └─ pkcs7_verify_sig_chain(pkcs7, sinfo)      :211  → §4.5
  返回值:任一 sinfo 验过 → 0;全为 -ENOPKG(缺算法)→ -ENOPKG;黑名单 → -EKEYREJECTED(仅当没有别的成功);其他错误立即返回   :466-483
```

`usage` 决定对消息形态的硬性要求(`:421`–`:462`):

| `usage` | `data_type` | authattrs | 备注 |
| ------- | ----------- | --------- | ---- |
| `VERIFYING_MODULE_SIGNATURE` | 必须 `OID_data` | **禁止**;`authattrs_rej_waivable` 时 `pr_warn_once` 放行 | `:422`–`:436`;模块签名是 `CMS_NOATTR` 的分离签名 |
| `VERIFYING_FIRMWARE_SIGNATURE` | 必须 `OID_data` | **必须** | `:438` |
| `VERIFYING_KEXEC_PE_SIGNATURE` | 必须 `OID_msIndirectData` | 解析器已强制 | `:448` |
| `VERIFYING_UNSPECIFIED_SIGNATURE`、`VERIFYING_BPF_SIGNATURE` | 必须 `OID_data` | 不限 | `:455` |
| 其他(含 `VERIFYING_KEY_SIGNATURE`/`KEY_SELF_SIGNATURE`) | — | — | `-EINVAL`;这两个枚举值在本源码树里没有任何调用者 |

### 3.8 信任链:`pkcs7_validate_trust()` —— 外部信任锚

```text
pkcs7_validate_trust(pkcs7, trust_keyring)        pkcs7_trust.c:158
  ├─ for each cert: seen = false
  └─ for each sinfo: pkcs7_validate_trust_one(pkcs7, sinfo, trust_keyring)   :22  → §4.6
       三级回退:(1) 链上每张证书本身在信任环里 (:50)  (2) 根证书的签发者在信任环里 (:81-:91)  (3) SignerInfo 的签名者直接在信任环里 (:99-:107)
       链上遇到未知的自签名根(x509->signer == x509 且信任环里没有)→ 立即 -ENOKEY (:68-70)
       命中后 verify_signature(key, sig)  :115,成功则沿 signer→x509 路径标 verified  :124-:129
  聚合:默认 -ENOKEY;遇 -ENOPKG 升级为 -ENOPKG;任一成功 → 0;其他错误原样返回   :163-:186
```

"信任环"通常就是 `.builtin_trusted_keys` / `.secondary_trusted_keys` / `.platform`(`certs/system_keyring.c:339`–`:357`),但 `is_key_on_revocation_list()`(`certs/blacklist.c:289`)把 **`.blacklist` 密钥环**也当成信任环喂给同一函数:撤销列表里存的是被吊销证书的 X.509(`add_key_to_revocation_list()` `:263`),如果消息的签名链能被其中某张证书"背书",说明签名的正是被吊销的证书,返回 `-EKEYREJECTED`(`:293`–`:298`)。

### 3.9 总入口:`verify_pkcs7_signature()`(`certs/system_keyring.c:396`)

```text
verify_pkcs7_signature(data, len, raw_pkcs7, pkcs7_len, trusted_keys, usage, view_content, ctx)
  ├─ pkcs7_parse_message()                                  :408
  └─ verify_pkcs7_message_sig()                             :311
       ├─ data 非空 → pkcs7_supply_detached_data();消息自带内容则 -EBADMSG   :323-:327
       ├─ pkcs7_verify(pkcs7, usage)                         :329
       ├─ is_key_on_revocation_list(pkcs7);非 -ENOKEY 即拒绝  :333-:337
       ├─ 解析 trusted_keys:NULL → builtin;VERIFY_USE_SECONDARY_KEYRING(1UL)→ secondary(无则 builtin);VERIFY_USE_PLATFORM_KEYRING(2UL)→ platform(无则 -ENOKEY)   :339-:357
       ├─ pkcs7_validate_trust(pkcs7, trusted_keys)          :359
       └─ if (view_content) pkcs7_get_content_data() → view_content(ctx, data, len, asn1hdrlen)   :366-:376
```

这是模块签名(`kernel/module/signing.c:64`)、kexec、固件、fs-verity、dm-verity、ubifs、BPF kfunc、IPE 等所有消费者的统一入口;`verify_pkcs7_message_sig()` 是给已经持有 `struct pkcs7_message` 的调用者(如 `pkcs7_get_digest()` 之前的 IMA 路径)的拆分版本。模块签名的完整路径:

```text
module_sig_check(info, flags)                 kernel/module/signing.c:70
  ├─ 末尾有 "~Module signature appended~\n"(include/uapi/linux/module_signature.h:15)→ 截掉标记,mod_verify_sig()   :82-:90
  │     mod_verify_sig():读末尾 struct module_signature → mod_check_sig() → sig_len;info->len -= sig_len + sizeof(ms)   :43-:62
  │     verify_pkcs7_signature(mod, modlen, mod+modlen, sig_len, VERIFY_USE_SECONDARY_KEYRING, VERIFYING_MODULE_SIGNATURE, NULL, NULL)   :64
  │     成功 → info->sig_ok = true   :89
  └─ 失败分类:-ENODATA 未签名 / -ENOPKG 缺算法 / -ENOKEY 缺密钥 为"可原谅";其余(含 -EKEYREJECTED 签名不符)一律致命   :99-:117
       可原谅错误在 sig_enforce(CONFIG_MODULE_SIG_FORCE 或 module.sig_enforce=1)时拒绝,否则 lockdown 决定是否 taint   :119-:124
```

### 3.10 子类型到 Crypto API:`software_key_determine_akcipher()`

`crypto/asymmetric_keys/public_key.c:67` 把 `(pkey_algo, encoding, hash_algo, op)` 翻译成 Crypto API 算法名,并决定走 `sig` 还是 `akcipher` 前端(`*sig`):

| `pkey_algo` | `encoding` | `hash_algo` 要求 | 算法名 | 前端 / 操作 |
| ---------- | ---------- | ---------------- | ------ | ----------- |
| `rsa` | `pkcs1` | 加解密:允许任意(历史原因,忽略);签名/验证:NULL 视为 `none` | 加解密 `pkcs1pad(rsa)`(`:91`);签名 `pkcs1(rsa,<hash>)`(`:97`) | `akcipher` sync encrypt/decrypt;`sig` sign/verify |
| `rsa` | `raw` | **必须为 NULL** | `rsa` | `akcipher`;`*sig = false` |
| `ecdsa-*` | `x962` 或 `p1363` | 必须是 sha1/224/256/384/512/sha3-256/384/512 之一 | `x962(ecdsa-nist-pXXX)` 等(`:134`) | `sig`(只有验证,§06) |
| `ecrdsa` | `raw` | `streebog256`/`streebog512` | `ecrdsa` | `sig` |
| `mldsa44/65/87` | `raw` | `none` 或 `sha512` | 原名 | `sig`,verify 的 `digest` 实为原始消息 |
| 其他 | — | — | — | `-ENOPKG`(`:157`) |

交给 `set_pub_key()`/`set_priv_key()` 的 blob 布局:`key ‖ algo(u32 LE) ‖ paramlen(u32 LE) ‖ params`(`pkey_pack_u32`,`:164`;三处打包代码 `:188`–`:196`、`:296`–`:304`、`:418`–`:428`),但传给 Crypto API 的长度只有 `keylen`(`:211`、`:247`、`:315`、`:328`、`:432`)。这个"长度短于实际缓冲"是刻意为之:`crypto/ecrdsa.c:183(ecrdsa_set_pub_key)` 先用 `keylen` 解 OCTET STRING,再**越过 `keylen`** 读出 `algo`/`paramlen`/`params` 解 ECRDSA 参数(注释 "Key parameters is in the key after keylen");RSA/ECDSA 只看前 `keylen` 字节。整个临时缓冲用 `kfree_sensitive()` 清除。

`public_key_verify_signature()`(`:378`)在翻译前先核对 `sig->pkey_algo` 与钥匙的 `pkey_algo`(`:401`–`:405`):必须相等,唯一的例外是钥匙 `ecdsa-*` 对签名 `ecdsa`。调用 `crypto_sig_verify()` 后把任何正返回值改成 `-EINVAL`(`:445`)。

三个子类型回调:`software_key_query()`(`:173`)用 `kernel_pkey_sign` 作为 op 去试分配,填 `key_size`(sig 路径为位,akcipher 路径为 `maxsize × 8`)、`max_sig_size`、`max_data_size`(sig 路径 = `digestsize`)、`max_enc/dec_size`(仅 `pkcs1`)与 `supported_ops`(`:217`–`:262`);`software_key_eds_op()`(`:277`)按 op 分派到 `crypto_akcipher_sync_encrypt/decrypt`(`:342`/`:348`,成功时返回 `maxsize`)或 `crypto_sig_sign`(`:354`,返回签名长度);`public_key_verify_signature_2()`(`:453`)只是从 `asym_crypto` 取出 `public_key` 再调 `public_key_verify_signature()`。

### 3.11 密钥环链接限制:`restrict.c`

`asymmetric_lookup_restriction()`(`crypto/asymmetric_keys/asymmetric_type.c:504`)解析 `KEYCTL_RESTRICT_KEYRING` 的参数串(`security/keys/keyring.c:1068`):

| 参数串 | 检查函数 | 语义 |
| ------ | -------- | ---- |
| `builtin_trusted` | `restrict_link_by_builtin_trusted`(`certs/system_keyring.c:45`)→ `restrict_link_by_signature(.., builtin_trusted_keys)` | 新证书必须被内置可信环里的某把钥匙签过 |
| `builtin_and_secondary_trusted` | `restrict_link_by_builtin_and_secondary_trusted`(`:87`) | 同上,但搜索 secondary 环(它链接了 builtin 环,keyring 搜索会跟随链接);放行把 builtin 环本身链进 secondary(`:96`–`:100`) |
| `key_or_keyring:<serial>` | `restrict_link_by_key_or_keyring`(`crypto/asymmetric_keys/restrict.c:335`) | 只用指定 key/密钥环做背书 |
| `key_or_keyring:<serial>:chain` | `restrict_link_by_key_or_keyring_chain`(`:363`) | 再加上"目标环里已有的钥匙"也能背书(`check_dest = true`);serial 为 0 时允许不指定钥匙(`crypto/asymmetric_keys/asymmetric_type.c:548`–`:556`) |

`restrict_link_by_signature()`(`:73`)是核心:没有 `asym_auth` 签名或三个 `auth_ids` 全空 → `-ENOPKG`/`-ENOKEY`;`ca_keys=` 指定了 `id:` 时,签发者 SKID 必须以它为后缀(`:96`,`asymmetric_key_id_partial`);在信任环里 `find_asymmetric_key(auth_ids[0], auth_ids[1], auth_ids[2], false)`(`:100`),找不到 `-ENOKEY`;`ca_keys=builtin` 时签发者必须带 `KEY_FLAG_BUILTIN`(`:106`);`CONFIG_SECONDARY_TRUSTED_KEYRING_SIGNED_BY_BUILTIN` 下链进 `.secondary_trusted_keys` 的证书同样必须由 builtin 钥匙签(`:108`–`:111`);最后 `verify_signature(key, sig)`(`:113`)。注意这里**没有**调用 `key_validate()`,过期/被吊销的签发者在这里不会被拦(`key_or_keyring_common` 则会,`:309`)。

`restrict_link_by_ca()`(`:133`)与 `restrict_link_by_digsig()`(`:174`)是按用途限制:`by_ca` 要求 `KEY_EFLAG_CA` 且 `KEY_EFLAG_KEYCERTSIGN`,且 `CONFIG_INTEGRITY_CA_MACHINE_KEYRING_MAX` 下不得同时带 `DIGITALSIG`(`:146`–`:153`),通过即可链接、**不验签**;`by_digsig` 要求带 `DIGITALSIG` 且不带 `CA`/`KEYCERTSIGN`(`:189`–`:196`),然后再走 `restrict_link_by_signature()`。它们分别用于 `.machine` 密钥环和 `.secondary_trusted_keys` 的数字签名用途限制(`certs/system_keyring.c:65`、`:117`)。

`key_or_keyring_common()`(`:209`)处理"信任锚是一把钥匙"的情形,匹配规则见 §4.8。

### 3.12 KEYCTL_PKEY 路径

```text
keyctl(KEYCTL_PKEY_*)                        security/keys/keyctl.c:1998-:2015
  keyctl_pkey_query(id, info, _res)          security/keys/keyctl_pkey.c:211
  keyctl_pkey_e_d_s(KEYCTL_PKEY_ENCRYPT/DECRYPT/SIGN, …)   :263
  keyctl_pkey_verify(_params, _info, in, in2)               :351
    ├─ keyctl_pkey_params_get():strndup_user(info) → 解析 enc=/hash=;lookup_user_key(KEY_NEED_SEARCH);要求 type->asym_query  :78-:104
    ├─ keyctl_pkey_params_get_2():copy_from_user(uparams);asym_query() 取上限;按 op 校验 in_len/out_len/in2_len;检查 type->asym_eds_op / asym_verify_signature  :113-:199
    ├─ e_d_s:params.op = kernel_pkey_encrypt/decrypt/sign(:281-:287) → type->asym_eds_op(params, in, out)
    │        asymmetric_key_eds_op()  asymmetric_type.c:568  → subtype->eds_op = software_key_eds_op
    └─ verify:params.op = kernel_pkey_verify(:377) → type->asym_verify_signature(params, in, in2)
             asymmetric_key_verify_signature()  asymmetric_type.c:592  把 params 拼成栈上 struct public_key_signature{s=in2, m=in} → verify_signature(key, &sig)  :604
```

`in` 是待签名/加密的数据或签名,`in2` 只在 verify 时使用(签名)。info 串默认 `encoding = "raw"`(`:87`),所以对 RSA 钥匙不写 `enc=pkcs1` 会落到裸 RSA 的 akcipher 路径;`hash=` 对 ECDSA 必填(§3.10)。

### 3.13 PKCS#8 私钥(`pkcs8_parser.c`)

`pkcs8_parse()`(`:97`)解 `PrivateKeyInfo ::= SEQUENCE { version(必须 0,`:57`), algorithm(只接受 `rsaEncryption`,`:73`), privateKey OCTET STRING(`pkcs8_note_key` `:83`,整个 RSAPrivateKey DER,之后由 `rsa_set_priv_key` 再解一遍), attributes }`,然后 `pub->key_is_private = true`(`:124`)。`pkcs8_key_preparse()`(`:136`)设 `id_type = "PKCS8"`(`:145`),`asym_key_ids = NULL`、`asym_auth = NULL`(`:150`–`:152`),**不设描述符**——由调用者在 `add_key()` 时提供。因为 `kids == NULL`,`asymmetric_key_ids(key)` 为 NULL,任何 `id:`/`ex:`/`dn:` 查找都不会命中它,`asymmetric_key_describe()` 也只打印 `描述: PKCS8.rsa`(`crypto/asymmetric_keys/public_key.c:30`)。私钥装的 RSA 钥匙可通过 KEYCTL_PKEY_SIGN/DECRYPT 做运算(`key_is_private` 让 `supported_ops` 多出 `SIGN`/`DECRYPT`,`crypto/asymmetric_keys/public_key.c:224`、`:232`、`:262`)。

### 3.14 PE/Authenticode 签名(`verify_pefile.c`)

```text
verify_pefile_signature(pebuf, pelen, trusted_keys, usage)     :427
  ├─ pefile_parse_binary()      :22   DOS 头 → PE 头 → 可选头(PE32/PE32+)→ 数据目录的证书表项(Certificate Table);无证书 → -ENODATA(:103)
  ├─ pefile_strip_sig_wrapper() :127 剥 WIN_CERTIFICATE{length, revision=2.0(:154), cert_type=PKCS_SIGNED_DATA(:158)};按 DER 长度字段裁掉尾部 8 字节对齐填充(:176-:206)
  ├─ verify_pkcs7_signature(NULL, 0, pkcs7, len, trusted_keys, usage, mscode_parse, &ctx)   :445-:448
  │     mscode_parse()  mscode_parser.c:20  解 SpcIndirectDataContent:contentType(允许 msPeImageDataObjId 或 pesign 用错的 msIndividualSPKeyPurpose,:56-:57)、digestAlgorithm、digest
  └─ pefile_digest_pe(pebuf, pelen, &ctx)    :329  → §4.9
```

### 3.15 系统密钥环与编译进内核的证书

`x509_load_certificate_list()`(`crypto/asymmetric_keys/x509_loader.c:7`)遍历 `certs/extract-cert` 产出的扁平列表:每张证书以 `30 82` 开头、长度为 2 字节大端(`:23`–`:28`),用 `key_create_or_update("asymmetric", NULL, blob, …)` 装入,权限 `KEY_POS_ALL & ~SETATTR | USR_VIEW | USR_READ`,分配标志 `KEY_ALLOC_NOT_IN_QUOTA | KEY_ALLOC_BUILT_IN | KEY_ALLOC_BYPASS_RESTRICTION`(`:31`–`:40`):`BUILT_IN` 置 `KEY_FLAG_BUILTIN`(`security/keys/key.c:306`),供 `ca_keys=builtin` 和 `SECONDARY_TRUSTED_KEYRING_SIGNED_BY_BUILTIN` 判断;`BYPASS_RESTRICTION` 让内置证书不必被自己签名。`load_system_certificate_list()`(`certs/system_keyring.c:279`)在 `CONFIG_MODULE_SIG` 下整张表进 builtin 环,否则跳过 `module_cert_size` 字节的模块签名证书(`:286`–`:291`);`load_module_cert()`(`:265`)则在 IMA 模块签名开关下把那一段单独装进 IMA 的密钥环。描述符为 NULL,所以每张证书的名字都由 `x509_key_preparse()` 生成。

## 4. 关键代码走读

### 4.1 `asymmetric_key_preparse()`:解析器链的"试错"协议,`crypto/asymmetric_keys/asymmetric_type.c:399`

```c
	if (prep->datalen == 0)
		return -EINVAL;

	down_read(&asymmetric_key_parsers_sem);

	ret = -EBADMSG;
	list_for_each_entry(parser, &asymmetric_key_parsers, link) {
		pr_debug("Trying parser '%s'\n", parser->name);

		ret = parser->parse(prep);
		if (ret != -EBADMSG) {
			pr_debug("Parser recognised the format (ret %d)\n",
				 ret);
			break;
		}
	}

	up_read(&asymmetric_key_parsers_sem);
```

要点:`-EBADMSG` 是"不认识"的唯一信号,其他任何返回值(包括其他负错误码)都会终止链条;`prep` 在多个解析器之间复用,解析器在返回 `-EBADMSG` 之前**不能**往 `prep` 里留东西(两个树内解析器都在全部成功后才填 `prep`)。解析器卸载与 preparse 之间用 `asymmetric_key_parsers_sem` 读写锁互斥(`:627`/`:658` 写侧)。

### 4.2 `find_asymmetric_key()`:为什么需要二次校验,`crypto/asymmetric_keys/asymmetric_type.c:43`

```c
	if (id_0) {
		lookup = id_0->data;
		len = id_0->len;
	} else if (id_1) {
		lookup = id_1->data;
		len = id_1->len;
	} else if (id_2) {
		lookup = id_2->data;
		len = id_2->len;
	} else {
		WARN_ON(1);
		return ERR_PTR(-EINVAL);
	}

	/* Construct an identifier "id:<keyid>". */
	p = req = kmalloc(2 + 1 + len * 2 + 1, GFP_KERNEL);
	...
	ref = keyring_search(make_key_ref(keyring, 1),
			     &key_type_asymmetric, req, true);
	...
	key = key_ref_to_ptr(ref);
	if (id_0 && id_1) {
		const struct asymmetric_key_ids *kids = asymmetric_key_ids(key);

		if (!kids->id[1]) {
			pr_debug("First ID matches, but second is missing\n");
			goto reject;
		}
		if (!asymmetric_key_id_same(id_1, kids->id[1])) {
			pr_debug("First ID matches, but second does not\n");
			goto reject;
		}
	}
```

要点:`keyring_search()` 只能带一个查询串,所以 `id_0` 决定 lookup 串,`id_1` 作为"附带条件"在命中后手工校验——这就是 `restrict_link_by_signature()` 用 `(auth_ids[0], auth_ids[1], auth_ids[2])` 一次调用实现 RFC 5280 §4.2.1.1 "AKID 的 keyIdentifier 与 issuer/serial 都给时必须同时匹配"的方式。`partial` 参数只影响前缀(找到后仍按精确/部分规则由 `cmp` 函数决定),`crypto/asymmetric_keys/pkcs7_trust.c:50` 传 `false`,`crypto/asymmetric_keys/restrict.c:96` 对 `ca_keyid` 用的是 `asymmetric_key_id_partial` 而不是这里。

### 4.3 `x509_get_sig_params()` 与 `x509_check_for_self_signed()`:`crypto/asymmetric_keys/x509_public_key.c:25`、`:108`

```c
	/* x509_get_sig_params */
	sha256(cert->tbs, cert->tbs_size, cert->sha256);
	ret = is_hash_blacklisted(cert->sha256, sizeof(cert->sha256),
				  BLACKLIST_HASH_X509_TBS);
	if (ret == -EKEYREJECTED) {
		pr_err("Cert %*phN is blacklisted\n", ...);
		cert->blacklisted = true;
		ret = 0;
	}

	sig->s = kmemdup(cert->raw_sig, cert->raw_sig_size, GFP_KERNEL);
	sig->s_size = cert->raw_sig_size;

	if (sig->algo_takes_data) {
		/* The signature algorithm does whatever passes for hashing. */
		sig->m = kmemdup(cert->tbs, cert->tbs_size, GFP_KERNEL);
		sig->m_size = cert->tbs_size;
		sig->m_free = true;
		goto out;
	}

	tfm = crypto_alloc_shash(sig->hash_algo, 0, 0);
	if (IS_ERR(tfm)) {
		if (PTR_ERR(tfm) == -ENOENT) {
			cert->unsupported_sig = true;
			return 0;
		}
		return PTR_ERR(tfm);
	}
	...
	ret = crypto_shash_digest(desc, cert->tbs, cert->tbs_size, sig->m);

	/* x509_check_for_self_signed */
	if (cert->raw_subject_size != cert->raw_issuer_size ||
	    memcmp(cert->raw_subject, cert->raw_issuer, cert->raw_issuer_size) != 0)
		goto not_self_signed;

	if (cert->sig->auth_ids[0] || cert->sig->auth_ids[1]) {
		bool a = asymmetric_key_id_same(cert->skid, cert->sig->auth_ids[1]);
		bool b = asymmetric_key_id_same(cert->id, cert->sig->auth_ids[0]);

		if (!a && !b)
			goto not_self_signed;

		ret = -EKEYREJECTED;
		if (((a && !b) || (b && !a)) &&
		    cert->sig->auth_ids[0] && cert->sig->auth_ids[1])
			goto out;
	}

	if (cert->unsupported_sig) {
		ret = 0;
		goto out;
	}

	ret = public_key_verify_signature(cert->pub, cert->sig);
	if (ret < 0) {
		if (ret == -ENOPKG) {
			cert->unsupported_sig = true;
			ret = 0;
		}
		goto out;
	}
	cert->self_signed = true;
```

要点:(1)黑名单检查在**解析**阶段就做,`sha256()` 用的是 `lib/crypto` 的库函数而不是 shash,所以不依赖哈希算法是否可用;被拉黑只置标志,让 `x509_key_preparse()` 决定拒绝(`-EKEYREJECTED`),`pkcs7_verify_sig_chain()` 则用它把整条链标黑。(2)"自签名"分两级:subject == issuer 只是**形式**自签;只有真正用自己的公钥验过 TBS 签名(`self_signed = true`)才是**已验证**的自签,`pkcs7_verify_sig_chain()` 只把后者当链根(`:255`–`:260`);形式自签但验不过(`-EKEYREJECTED`)的证书会直接让 `x509_cert_parse()` 失败。(3)AKID 存在时,`auth_ids[0]`(issuer+serial)或 `auth_ids[1]`(SKID)至少一个要指向自己;两者都在却只有一个匹配是矛盾的,拒绝。(4)`unsupported_sig` 让证书在缺少哈希算法时仍可加载,只是没有 `asym_auth`——`restrict_link_by_signature()` 对此返回 `-ENOPKG`(`:90`–`:92`),因此**缺算法的证书永远链不进受限密钥环**。

### 4.4 `pkcs7_digest()`:三段摘要与 `[0]` → `SET` 改写,`crypto/asymmetric_keys/pkcs7_verify.c:22`

```c
	if (!sinfo->authattrs && sig->algo_takes_data) {
		/* There's no intermediate digest and the signature algo
		 * doesn't want the data prehashing.
		 */
		sig->m = (void *)pkcs7->data;
		sig->m_size = pkcs7->data_len;
		sig->m_free = false;
		return 0;
	}

	/* The digest was calculated already. */
	if (sig->m)
		return 0;
	...
	tfm = crypto_alloc_shash(sinfo->sig->hash_algo, 0, 0);
	...
	sig->m = kmalloc(umax(sinfo->authattrs_len, sig->m_size), GFP_KERNEL);
	...
	/* Digest the message [RFC2315 9.3] */
	ret = crypto_shash_digest(desc, pkcs7->data, pkcs7->data_len, sig->m);
	...
	if (sinfo->authattrs) {
		if (!sinfo->msgdigest) { ... ret = -EKEYREJECTED; goto error; }
		if (sinfo->msgdigest_len != sig->m_size) { ... ret = -EBADMSG; goto error; }
		if (memcmp(sig->m, sinfo->msgdigest, sinfo->msgdigest_len) != 0) {
			pr_warn("Sig %u: Message digest doesn't match\n", ...);
			ret = -EKEYREJECTED;
			goto error;
		}

		/* We then calculate anew, using the authenticated attributes
		 * as the contents of the digest instead.  Note that we need to
		 * convert the attributes from a CONT.0 into a SET before we
		 * hash it.
		 * ...
		 */
		memcpy(sig->m, sinfo->authattrs, sinfo->authattrs_len);
		sig->m[0] = ASN1_CONS_BIT | ASN1_SET;

		if (sig->algo_takes_data) {
			sig->m_size = sinfo->authattrs_len;
			ret = 0;
		} else {
			ret = crypto_shash_digest(desc, sig->m, sinfo->authattrs_len, sig->m);
			...
		}
	}
```

要点:(1)无 authattrs 时签名的对象是**内容的摘要**(ML-DSA 则直接是内容);有 authattrs 时签名对象是**改写标签后的 authattrs DER 的摘要**,而内容摘要只用来与 `messageDigest` 属性比对——这就是 RFC 2315 §9.3 的两步。(2)缓冲区按 `umax(authattrs_len, digestsize)` 分配,因为同一块先放内容摘要再放 authattrs 原文再原地摘要。(3)`sig->m` 非空即视为已算过(`pkcs7_get_digest()` 与 `pkcs7_verify()` 可能先后调用)。`pkcs7_get_digest()`(`:138`)给 IMA 用,只支持单签名消息(`-EBADMSG`),ML-DSA 没有"中间摘要"时返回 `-EINVAL`(`:153`–`:155`)。

### 4.5 `pkcs7_verify_sig_chain()`:在消息内部走链,`crypto/asymmetric_keys/pkcs7_verify.c:211`

```c
	for (p = pkcs7->certs; p; p = p->next)
		p->seen = false;

	for (;;) {
		x509->seen = true;

		if (x509->blacklisted) {
			/* If this cert is blacklisted, then mark everything
			 * that depends on this as blacklisted too.
			 */
			sinfo->blacklisted = true;
			for (p = sinfo->signer; p != x509; p = p->signer)
				p->blacklisted = true;
			return 0;
		}
		...
		if (x509->self_signed) {
			if (x509->unsupported_sig)
				goto unsupported_sig_in_x509;
			x509->signer = x509;
			return 0;
		}

		auth = sig->auth_ids[0];
		if (auth) {
			for (p = pkcs7->certs; p; p = p->next) {
				if (asymmetric_key_id_same(p->id, auth))
					goto found_issuer_check_skid;
			}
		} else if (sig->auth_ids[1]) {
			auth = sig->auth_ids[1];
			for (p = pkcs7->certs; p; p = p->next) {
				if (!p->skid)
					continue;
				if (asymmetric_key_id_same(p->skid, auth))
					goto found_issuer;
			}
		}

		/* We didn't find the root of this chain */
		return 0;

	found_issuer_check_skid:
		if (sig->auth_ids[1] &&
		    !asymmetric_key_id_same(p->skid, sig->auth_ids[1])) {
			pr_warn("Sig %u: X.509 chain contains auth-skid nonmatch (%u->%u)\n", ...);
			return -EKEYREJECTED;
		}
	found_issuer:
		if (p->seen) {
			pr_warn("Sig %u: X.509 chain contains loop\n", ...);
			return 0;
		}
		ret = public_key_verify_signature(p->pub, x509->sig);
		if (ret < 0)
			return ret;
		x509->signer = p;
		if (x509 == p) {
			return 0;
		}
		x509 = p;
		might_sleep();
	}

unsupported_sig_in_x509:
	/* Just prune the certificate chain at this point if we lack some
	 * crypto module to go further.  Note, however, we don't want to set
	 * sinfo->unsupported_crypto as the signed info block may still be
	 * validatable against an X.509 cert lower in the chain that we have a
	 * trusted copy of.
	 */
	return 0;
```

要点:(1)本函数**只看消息自带的证书**,找不到签发者不是错误(`return 0`),因为信任阶段可能直接在系统密钥环里命中;(2)链上每张证书的签名都用其**子证书视角的签发者**公钥验一次(`p->pub` 验 `x509->sig`),所以一条完整的中间 CA 链在消息里会被全部验证;(3)`blacklisted` 向上传染到 `sinfo`,`pkcs7_verify()` 据此返回 `-EKEYREJECTED`(`:468`–`:472`);(4)`unsupported_sig` 的证书处**截断**链而不置 `unsupported_crypto`,理由见注释:签名者证书可能仍能被链下方的、系统里有可信副本的证书验证。

### 4.6 `pkcs7_validate_trust_one()`:三级回退找信任锚,`crypto/asymmetric_keys/pkcs7_trust.c:22`

```c
	if (sinfo->unsupported_crypto) {
		kleave(" = -ENOPKG [cached]");
		return -ENOPKG;
	}

	for (x509 = sinfo->signer; x509; x509 = x509->signer) {
		if (x509->seen) {
			if (x509->verified)
				goto verified;
			kleave(" = -ENOKEY [cached]");
			return -ENOKEY;
		}
		x509->seen = true;

		key = find_asymmetric_key(trust_keyring, x509->id, x509->skid, NULL, false);
		if (!IS_ERR(key)) {
			goto matched;
		}
		if (key == ERR_PTR(-ENOMEM))
			return -ENOMEM;

		if (x509->signer == x509) {
			kleave(" = -ENOKEY [unknown self-signed]");
			return -ENOKEY;
		}

		might_sleep();
		last = x509;
		sig = last->sig;
	}

	/* No match - see if the root certificate has a signer amongst the trusted keys. */
	if (last && (last->sig->auth_ids[0] || last->sig->auth_ids[1])) {
		key = find_asymmetric_key(trust_keyring, last->sig->auth_ids[0],
					  last->sig->auth_ids[1], NULL, false);
		if (!IS_ERR(key)) {
			x509 = last;
			goto matched;
		}
		if (PTR_ERR(key) != -ENOKEY)
			return PTR_ERR(key);
	}

	/* As a last resort, see if we have a trusted public key that matches the signed info directly. */
	key = find_asymmetric_key(trust_keyring, sinfo->sig->auth_ids[0], NULL, NULL, false);
	if (!IS_ERR(key)) {
		x509 = NULL;
		sig = sinfo->sig;
		goto matched;
	}
	if (PTR_ERR(key) != -ENOKEY)
		return PTR_ERR(key);

	kleave(" = -ENOKEY [no backref]");
	return -ENOKEY;

matched:
	ret = verify_signature(key, sig);
	key_put(key);
	if (ret < 0) {
		if (ret == -ENOMEM)
			return ret;
		kleave(" = -EKEYREJECTED [verify %d]", ret);
		return -EKEYREJECTED;
	}

verified:
	if (x509) {
		x509->verified = true;
		for (p = sinfo->signer; p != x509; p = p->signer)
			p->verified = true;
	}
```

要点:(1)第一级沿 `signer` 链逐张在信任环里找"同一张证书"(按 `id` 精确、`skid` 附带校验,即 §4.2 的二次校验),命中就用**信任环里那份**去验**子证书的签名**——这样即使消息里的证书被篡改,只要信任环里有正本,篡改会被发现;(2)第二级把链的**根**(消息里找不到签发者的那张)的 AKID 拿去信任环找签发者,用信任环里的 CA 验根的签名;(3)第三级直接拿 SignerInfo 的签名者标识去信任环找钥匙验 SignerInfo 签名(适用于钥匙不是 X.509 证书、或消息不带证书的情形),此时 `x509 = NULL`,不标 verified;(4)所有非 `-ENOKEY`/`-ENOMEM` 的错误都被压成 `-EKEYREJECTED`,所以"信任环里有对应的钥匙但签名不符"是致命错误,而"根本没找到"只是继续尝试下一个 SignerInfo;(5)`seen`/`verified` 让多签名者消息共享同一张证书时只验一次。

### 4.7 `software_key_determine_akcipher()`:名字翻译里的几处细节,`crypto/asymmetric_keys/public_key.c:67`

```c
	if (strcmp(pkey->pkey_algo, "rsa") == 0) {
		if (strcmp(encoding, "pkcs1") == 0) {
			*sig = op == kernel_pkey_sign ||
			       op == kernel_pkey_verify;
			if (!*sig) {
				n = snprintf(alg_name, CRYPTO_MAX_ALG_NAME,
					     "pkcs1pad(%s)", pkey->pkey_algo);
			} else {
				if (!hash_algo)
					hash_algo = "none";
				n = snprintf(alg_name, CRYPTO_MAX_ALG_NAME,
					     "pkcs1(%s,%s)", pkey->pkey_algo, hash_algo);
			}
			return n >= CRYPTO_MAX_ALG_NAME ? -EINVAL : 0;
		}
		if (strcmp(encoding, "raw") != 0)
			return -EINVAL;
		if (hash_algo)
			return -EINVAL;
		*sig = false;
	} else if (strncmp(pkey->pkey_algo, "ecdsa", 5) == 0) {
		if (strcmp(encoding, "x962") != 0 &&
		    strcmp(encoding, "p1363") != 0)
			return -EINVAL;
		...
		if (!hash_algo)
			return -EINVAL;
		if (strcmp(hash_algo, "sha1") != 0 && ... strcmp(hash_algo, "sha3-512") != 0)
			return -EINVAL;
		n = snprintf(alg_name, CRYPTO_MAX_ALG_NAME, "%s(%s)",
			     encoding, pkey->pkey_algo);
		return n >= CRYPTO_MAX_ALG_NAME ? -EINVAL : 0;
	} else if (strcmp(pkey->pkey_algo, "ecrdsa") == 0) {
		...
	} else if (strcmp(pkey->pkey_algo, "mldsa44") == 0 || ...) {
		...
	} else {
		return -ENOPKG;
	}
	if (strscpy(alg_name, pkey->pkey_algo, CRYPTO_MAX_ALG_NAME) < 0)
		return -EINVAL;
```

要点:`*sig` 的初值是 `true`(`:74`),只有 RSA 加解密与裸 RSA 把它清掉,所以 ECDSA/ECRDSA/ML-DSA 一律走 `sig` 前端。`op` 来自 `kernel_pkey_params`,因此 `software_key_query()` 以 `kernel_pkey_sign` 试探时 RSA+pkcs1 一定走 sig 路径,再额外用 `key_size / 8` 填 `max_enc/dec_size` 报告加解密能力(`:226`–`:233`);ECDSA 的哈希白名单之所以宽松,见注释:验证者本应固定一种哈希,但实践中 ECDSA 与多种 SHA 组合使用。ECRDSA/ML-DSA 的名字就是算法名本身(`:159`),曲线/参数来自钥匙 blob 尾部(§3.10)。

### 4.8 `key_or_keyring_common()`:`trusted` 是一把钥匙时的 ID 匹配,`crypto/asymmetric_keys/restrict.c:209`

```c
		} else if (trusted->type == &key_type_asymmetric) {
			const struct asymmetric_key_ids *kids;
			const struct asymmetric_key_id **signer_ids;

			kids = asymmetric_key_ids(trusted);
			if (!kids)
				return -ENOKEY;

			signer_ids = (const struct asymmetric_key_id **)kids->id;

			if (!sig->auth_ids[0] && !sig->auth_ids[1]) {
				if (asymmetric_key_id_same(signer_ids[2], sig->auth_ids[2]))
					key = __key_get(trusted);
			} else if (!sig->auth_ids[0] || !sig->auth_ids[1]) {
				const struct asymmetric_key_id *auth_id;

				auth_id = sig->auth_ids[0] ?: sig->auth_ids[1];
				if (match_either_id(signer_ids, auth_id))
					key = __key_get(trusted);
			} else if (asymmetric_key_id_same(signer_ids[1], sig->auth_ids[1]) &&
				   match_either_id(signer_ids, sig->auth_ids[0])) {
				key = __key_get(trusted);
			}
		}
	...
	if (check_dest && !key) {
		key = find_asymmetric_key(dest_keyring, sig->auth_ids[0],
					  sig->auth_ids[1], sig->auth_ids[2], false);
		...
	}
	if (!key)
		return -ENOKEY;

	ret = key_validate(key);
	if (ret == 0)
		ret = verify_signature(key, sig);
```

要点:这里把 §4.2 里由 `keyring_search` 隐式完成的匹配**手工**重做了一遍,因为"信任锚"不是密钥环而是单个 key,无法用 `keyring_search`。三种情形:(a)候选证书只有 issuer DN(`auth_ids[2]`)→ 与信任钥匙的主体 DN 比;(b)只有 `auth_ids[0]` 或只有 `auth_ids[1]` → 与信任钥匙的 `id[0]` 或 `id[1]` 任一匹配;(c)两者都有 → `auth_ids[1]` 必须等于信任钥匙的 `id[1]`,`auth_ids[0]` 匹配 `id[0]`/`id[1]` 之一。`trusted` 是密钥环时直接 `find_asymmetric_key()`(`:238`–`:243`)。与 `restrict_link_by_signature()` 不同,这里验证前调用了 `key_validate()`(`:309`,检查过期、被吊销、失效),所以 `key_or_keyring:` 限制比 `builtin_trusted:` 更严格。

### 4.9 `pefile_digest_pe_contents()` 与 `x509_decode_time()`

PE 摘要的三段跳过(`crypto/asymmetric_keys/verify_pefile.c:250`–`:322`):头部到 `image_checksum_offset` 为止做摘要,跳过 4 字节校验和;继续到证书表项 `cert_dirent_offset`,跳过一个 `data_dirent`(8/16 字节);继续到 `header_size`;然后按**规范化顺序**(节表按 `data_addr`、`virtual_address`、`name`、`virtual_size`、`raw_data_size` 插入排序,`:213(pefile_compare_shdrs)`)对每个非空节的原始数据做摘要;最后如果文件尾部(证书表之后)还有字节,也一并摘要。算出的摘要与 `mscode_parse()` 从 PKCS#7 SpcIndirectData 里取出的 `digest` 比较(`:382`–`:386`),摘要算法名由 `mscode_note_digest_algo()` 给出(`crypto/asymmetric_keys/mscode_parser.c:68`),`digest_size` 必须与之一致(`:350`)。`kfree_sensitive(ctx.digest)` 收尾(`:461`)。

`x509_decode_time()`(`crypto/asymmetric_keys/x509_cert_parser.c:685`)只接受 `UTCTime`(13 字节,`YYMMDDHHMMSSZ`,YY ≥ 50 视为 19xx 否则 20xx,`:702`–`:705`)和 `GeneralizedTime`(15 字节,年份必须在 1950–2049 之外,`:711`,这是 RFC 5280 §4.1.2.5 的强约束);逐项校验月份、闰年二月、日、`hour ≤ 24`(ISO 8601 允许 24:00:00)、`min ≤ 59`、`sec ≤ 60`(闰秒),最后 `mktime64()`(`:748`)。`year < 1970` 直接拒绝,所以所有 `time64_t` 都非负。

## 5. 配置与开关

| Kconfig 选项 | 位置 | 作用 |
| ------------ | ---- | ---- |
| `CONFIG_ASYMMETRIC_KEY_TYPE` | `crypto/asymmetric_keys/Kconfig:2`(`menuconfig`,依赖 `KEYS`) | 编译 `asymmetric_keys.o` = `asymmetric_type.o + restrict.o + signature.o`(`Makefile:6`–`:11`);`crypto/Makefile:198` 挂入 `asymmetric_keys/` |
| `CONFIG_ASYMMETRIC_PUBLIC_KEY_SUBTYPE` | `:13` | `public_key.o`(`Makefile:13`);select `MPILIB`、`CRYPTO_HASH_INFO`、`CRYPTO_AKCIPHER`、`CRYPTO_SIG`、`CRYPTO_HASH`。X.509 与 PKCS#8 都 `depends on` 它 |
| `CONFIG_X509_CERTIFICATE_PARSER` | `:26` | `x509_key_parser.o` = 两个 `.asn1.o` + `x509_cert_parser.o` + `x509_loader.o` + `x509_public_key.o`(`Makefile:18`–`:24`);select `ASN1`、`CRYPTO_LIB_SHA256`(TBS 黑名单哈希)、`OID_REGISTRY` |
| `CONFIG_PKCS8_PRIVATE_KEY_PARSER` | `:37` | `pkcs8_key_parser.o`(`Makefile:40`–`:43`) |
| `CONFIG_PKCS7_MESSAGE_PARSER` | `:47` | `pkcs7_message.o` = `pkcs7.asn1.o + pkcs7_parser.o + pkcs7_trust.o + pkcs7_verify.o`(`Makefile:53`–`:59`);依赖 X.509 解析器 |
| `CONFIG_PKCS7_WAIVE_AUTHATTRS_REJECTION_FOR_MLDSA` | `:57` | 编译 `authattrs_rej_waivable`(`crypto/asymmetric_keys/pkcs7_parser.h:59`),允许 ML-DSA 模块签名带 authattrs(OpenSSL < 4.0 不支持 `CMS_NOATTR` + ML-DSA) |
| `CONFIG_PKCS7_TEST_KEY` | `:68` | `pkcs7_test_key.o` = `pkcs7_key_type.c`:注册 `pkcs7_test` 密钥类型,把经信任验证的 PKCS#7 内容当 user 密钥装入;模块参数 `usage=`(`crypto/asymmetric_keys/pkcs7_key_type.c:20`) |
| `CONFIG_SIGNED_PE_FILE_VERIFICATION` | `:80` | `verify_signed_pefile.o` = `verify_pefile.o + mscode_parser.o + mscode.asn1.o`(`Makefile:73`–`:77`);要求 `PKCS7_MESSAGE_PARSER=y` |
| `CONFIG_FIPS_SIGNATURE_SELFTEST`(+`_RSA`/`_ECDSA`) | `:91`/`:103`/`:110` | `x509_selftest.o` = `selftest.o` + 按开关加 `selftest_rsa.o`/`selftest_ecdsa.o`(`Makefile:25`–`:27`) |
| `CONFIG_SYSTEM_TRUSTED_KEYRING` | `certs/Kconfig:77` | 启用 `certs/system_keyring.c` 的内置密钥环;关闭时 `restrict_link_by_builtin_trusted` 被宏定义为 `restrict_link_reject`(`include/keys/system_keyring.h:33`) |
| `CONFIG_SECONDARY_TRUSTED_KEYRING` / `CONFIG_SECONDARY_TRUSTED_KEYRING_SIGNED_BY_BUILTIN` | `certs/Kconfig:120`/`:129` | `.secondary_trusted_keys` 及"链进去的证书必须由 builtin 签"`crypto/asymmetric_keys/restrict.c:108` |
| `CONFIG_SYSTEM_BLACKLIST_KEYRING` / `CONFIG_SYSTEM_REVOCATION_LIST` | `certs/Kconfig:142`/`:163` | `is_hash_blacklisted()` 与 `is_key_on_revocation_list()`;关闭时二者为内联空函数(返回 0 / `-ENOKEY`,`include/keys/system_keyring.h:83`–`:106`) |
| `CONFIG_INTEGRITY_PLATFORM_KEYRING` / `CONFIG_INTEGRITY_MACHINE_KEYRING` / `CONFIG_INTEGRITY_CA_MACHINE_KEYRING_MAX` | `security/integrity/Kconfig:56`/`:66`/`:89` | `.platform`/`.machine` 密钥环;`CA_MACHINE_KEYRING_MAX` 让 `restrict_link_by_ca()` 拒绝同时带 digitalSignature 的 CA |
| `CONFIG_SYSTEM_DATA_VERIFICATION` | `init/Kconfig:2233` | 编译 `verify_pkcs7_signature()`/`verify_pefile_signature()`(`include/linux/verification.h:42`–`:71`) |
| `CONFIG_MODULE_SIG` / `CONFIG_MODULE_SIG_FORCE` | `kernel/module/Kconfig:252`/`:274` | 模块签名;`sig_enforce` 初值取自 `SIG_FORCE`(`kernel/module/signing.c:22`),`module.sig_enforce=1` 只能置位 |

启动参数与运行期开关:

- `ca_keys=<值>`(`crypto/asymmetric_keys/restrict.c:27(ca_keys_setup)`、`:53(__setup)`,仅 `!MODULE`):`id:<hex>` 限定唯一认可的根 CA(SHA-1 后缀,最多 10 字节,`ca_keyid`);`builtin` 要求签发者带 `KEY_FLAG_BUILTIN`;缺省不限制。它只影响 `restrict_link_by_signature()`,不影响 PKCS#7 信任链。
- `module.sig_enforce`、`CONFIG_MODULE_SIG_FORCE`、`security_locked_down(LOCKDOWN_MODULE_SIGNATURE)`(`kernel/module/signing.c:119`–`:124`):决定"可原谅"的签名错误是 taint 还是拒绝。
- `pkcs7_test.usage=<n>`(`crypto/asymmetric_keys/pkcs7_key_type.c:20`–`:22`):`pkcs7_test` 密钥类型验证时使用的 `key_being_used_for`,必须 < `NR__KEY_BEING_USED_FOR`(`:55`)。
- `/proc/keys` 中非对称密钥的描述:`<描述>: <id_type>.<pkey_algo> <id[1] 末 4 字节 hex> []`(`crypto/asymmetric_keys/asymmetric_type.c:360(asymmetric_key_describe)`、`crypto/asymmetric_keys/public_key.c:30`);`[]` 里本应放能力位,目前为空。

自测:`CONFIG_FIPS_SIGNATURE_SELFTEST` 下 `fips_signature_selftest_init()`(`crypto/asymmetric_keys/selftest.c:68`,`late_initcall`)依次调用 `fips_signature_selftest_rsa()`/`_ecdsa()`(`crypto/asymmetric_keys/selftest_rsa.c:162`、`crypto/asymmetric_keys/selftest_ecdsa.c:79`),每条路径用编译进内核的证书、数据和分离签名走一遍完整流程——`keyring_alloc(".certs_selftest")`(`:26`)→ `x509_load_certificate_list()`(`:36`)→ `pkcs7_parse_message()`(`:42`)→ `pkcs7_supply_detached_data()`(`:46`)→ `pkcs7_verify(VERIFYING_MODULE_SIGNATURE)`(`:48`)→ `pkcs7_validate_trust()`(`:52`)——任一步失败即 `panic()`。`CONFIG_PKCS7_TEST_KEY` 配合 `keyctl add pkcs7_test desc @p /sig.p7s` 是用户态的端到端测试手段。

## 6. 与其他模块的交互

- **Crypto API**([06-crypto-asymmetric.md](./06-crypto-asymmetric.md)):`public_key.c` 是 `crypto_sig`/`crypto_akcipher` 最大的消费者之一——`crypto_alloc_sig()`/`crypto_sig_set_pubkey()`/`crypto_sig_verify()`(`:414`–`:438`)、`crypto_alloc_akcipher()`/`crypto_akcipher_sync_encrypt/decrypt()`(`:342`/`:348`)、`crypto_sig_sign()`(`:354`)、`crypto_sig_keysize/maxsize/digestsize()`(`:217`–`:220`);摘要用 `crypto_alloc_shash()` + `crypto_shash_digest()`(`crypto/asymmetric_keys/x509_public_key.c:67`–`:91`、`crypto/asymmetric_keys/pkcs7_verify.c:53`–`:73`、`verify_pefile.c`)和 `lib/crypto` 的 `sha256()`(`crypto/asymmetric_keys/x509_public_key.c:38`)。TBS/内容的摘要在本层算好,`sig` 前端只收摘要(ML-DSA 例外,收原文)。
- **密钥保留设施**(`security/keys/`):`key_create_or_update()`(`security/keys/key.c:1032`)→ `preparse()`(`:1117`)→ 限制检查(`:900`–`:904`)→ `generic_key_instantiate()`(`:1213`);`KEYCTL_RESTRICT_KEYRING` → `security/keys/keyring.c:1068` 的 `lookup_restriction`;`KEYCTL_PKEY_*` → `keyctl_pkey.c`;`key_validate()`(`security/keys/permission.c:102`)在 `key_or_keyring_common()` 中检查签发者有效性。密钥的 quota(配额)由 `prep->quotalen = 100` 决定(`crypto/asymmetric_keys/x509_public_key.c:233`、`crypto/asymmetric_keys/pkcs8_parser.c:153`),与证书实际大小无关。
- **证书与黑名单**(`certs/`):`system_keyring.c` 创建系统密钥环、加载编译进内核的证书、实现 `verify_pkcs7_signature()`;`blacklist.c` 的 `is_hash_blacklisted()`(`:225`)在 X.509 解析期查 TBS 哈希,`is_key_on_revocation_list()`(`:289`)把撤销列表当信任环复用 `pkcs7_validate_trust()`;`certs/extract-cert` 在构建期把 `CONFIG_SYSTEM_TRUSTED_KEYS` 指定的 PEM 转成 `x509_load_certificate_list()` 能读的扁平 DER 列表。
- **模块加载器**([../module/00-module-overview.md](../module/00-module-overview.md)):`kernel/module/signing.c:70(module_sig_check)` 识别 `~Module signature appended~\n` 尾部,`mod_verify_sig()`(`:43`)读 `struct module_signature` 并以 `VERIFY_USE_SECONDARY_KEYRING` + `VERIFYING_MODULE_SIGNATURE` 调 `verify_pkcs7_signature()`;`sig_enforce`/lockdown 决定失败后果。
- **其他消费者**:kexec(`kernel/kexec*.c`、`arch/s390/kernel/machine_kexec_file.c`,PE 签名用 `VERIFYING_KEXEC_PE_SIGNATURE`)、固件加载(`VERIFYING_FIRMWARE_SIGNATURE`)、fs-verity(`fs/verity/signature.c`)、dm-verity(`drivers/md/dm-verity-verify-sig.c`)、ubifs(`fs/ubifs/auth.c`)、BPF kfunc `bpf_verify_pkcs7_signature()`(`kernel/bpf/helpers.c:4339`,内核态直接调 `verify_pkcs7_signature()`)、IPE(`security/ipe/policy.c`)、无线 regdb(`net/wireless/reg.c`)。
- **IMA/EVM**(`security/integrity/`):IMA 模块签名走的是拆分接口——`security/integrity/ima/ima_modsig.c:73(pkcs7_parse_message)` → `:110(pkcs7_supply_detached_data)` → `:115(pkcs7_get_digest)` 取内容摘要供 appraisal 比较 → `:121(verify_pkcs7_message_sig)` 用 IMA 密钥环验信任;IMA/EVM 的旧式 v2/v3 签名不走 PKCS#7,而是 `security/integrity/digsig_asymmetric.c:135(asymmetric_verify)`/`:260(asymmetric_verify_v3)` 自己拼 `public_key_signature` 后直接调 `verify_signature()`(`:129`/`:255`)。`.machine`/`.platform` 密钥环由 `set_machine_trusted_keys()`/`set_platform_trusted_keys()`(`certs/system_keyring.c:187`/`:424`)注入。
- **ASN.1 与 OID**:`scripts/asn1_compiler` 生成的 `*_decoder`(`include/linux/asn1_ber_bytecode.h:21`)由 `lib/asn1_decoder.c:167` 解释执行;`look_up_OID()`/`sprint_oid()`(`include/linux/oid_registry.h`)把 OID 转成枚举,各解析器只认枚举表里登记过的 OID。
- **哈希算法可用性**:整个验证栈对"算法模块可能尚未加载"的处理是 `-ENOPKG` 传染——`x509_get_sig_params()` 置 `unsupported_sig`、`pkcs7_verify()` 置 `sinfo->unsupported_crypto`、`pkcs7_validate_trust()` 优先返回 `-ENOPKG`;模块签名把 `-ENOPKG` 列为"可原谅"并在 `sig_enforce` 时拒绝,模块加载器随后的 `request_module("crypto-%s")` 可能补齐算法,但**本轮**验证不会重试。

## 7. 参考资料

- `Documentation/crypto/asymmetric-keys.rst` — 本子系统的 kernel-doc 汇编:密钥标识(`id:`/`ex:`/`dn:`)、子类型、解析器、`KEYCTL_RESTRICT_KEYRING` 的限制串语法
- `Documentation/crypto/api-sig.rst`、`api-akcipher.rst`、`architecture.rst` — 本层调用的 Crypto API 契约
- `Documentation/admin-guide/module-signing.rst` — 用 openssl 签模块、生成 X.509 与 PKCS#7 的流程(`scripts/sign-file`)
- `certs/extract-cert`、`scripts/sign-file.c` — 构建期证书列表与签名工具
- RFC 5280(X.509 v3:TBSCertificate、AKI/SKI/keyUsage/basicConstraints、§4.1.2.5 时间)、RFC 2315(PKCS#7 §9 SignedData、§9.3 认证属性)、RFC 5652(CMS v3 SignerInfo、`subjectKeyIdentifier`)、RFC 5208/5958(PKCS#8 PrivateKeyInfo)、RFC 8017(RSASSA-PKCS1-v1_5)、RFC 8555 之外的 Authenticode 规范(PE `WIN_CERTIFICATE`、SpcIndirectDataContent)
- 本系列文档:[00-crypto-overview.md](./00-crypto-overview.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[06-crypto-asymmetric.md](./06-crypto-asymmetric.md)、[08-crypto-rng.md](./08-crypto-rng.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)、[../module/00-module-overview.md](../module/00-module-overview.md)
