# 00 Crypto 子系统整体架构

> **对应源码**:`crypto/`(`api.c`、`algapi.c`、`internal.h`、`cipher.c`、`skcipher.c`、`lskcipher.c`、`aead.c`、`ahash.c`、`shash.c`、`akcipher.c`、`kpp.c`、`sig.c`、`rng.c`、`acompress.c`、`scompress.c`、`algboss.c`、`testmgr.c`、`fips.c`、`proc.c`、`crypto_user.c`、`af_alg.c`、`cryptd.c`、`simd.c`、`pcrypt.c`、`crypto_engine.c`、`async_tx/`、`asymmetric_keys/`、`krb5/`)、`include/linux/crypto.h`、`include/crypto/`、`include/uapi/linux/if_alg.h`、`include/uapi/linux/cryptouser.h`、`lib/crypto/`
> **内核版本**:v7.3.9

## 1. 概述

Crypto 子系统要解决的问题是:**为内核其余部分和用户态提供一套统一、可组合、可异步、可替换的密码学服务**。内核里需要密码学的地方非常多——块层加密(`dm-crypt`、`blk-crypto`)、网络协议(IPsec、TLS、WireGuard、WPA/Bluetooth)、安全机制(模块签名、kexec 度量、IMA/EVM、证书验证)、文件系统(`fscrypt`、`erofs`、`btrfs` 校验)、压缩(`zswap`、`zram`)以及随机数生成——这些调用者的算法需求、性能约束和上下文限制各不相同。Crypto 子系统用一个**算法注册/查找/实例化框架**把这些差异屏蔽掉:调用者只按名字(如 `cbc(aes)`、`hmac(sha256)`、`gcm(aes)`)和算法类型申请一个变换句柄(`struct crypto_tfm` 及其类型化包装),不必关心背后是通用 C 实现、架构加速(如 x86 AES-NI、arm64 Crypto Extensions)还是硬件加速设备。

Linux 把这套东西放在 `crypto/` 下:`crypto/` 本身约 9.4 万行 C/头文件(其中 `testmgr.h` 的测试向量约 3.8 万行),加上 `include/linux/crypto.h`、`include/crypto/` 等头文件,以及 `arch/*/crypto/`、`drivers/crypto/` 下的硬件加速实现。整个子系统在内核中的位置是:

- **向上**:通过 `include/crypto/*.h` 中的类型化 API(`crypto_skcipher_*`、`crypto_aead_*`、`crypto_ahash_*`/`crypto_shash_*`、`crypto_akcipher_*`、`crypto_kpp_*`、`crypto_sig_*`、`crypto_rng_*`、`crypto_acomp_*`)服务内核各子系统;通过 `AF_ALG` socket(`crypto/af_alg.c` + `algif_*.c`)向用户态提供同样的算法能力;
- **向下**:通过 `crypto_register_alg()`、`crypto_register_skcipher()`、`crypto_register_aead()` 等注册接口,对接 `arch/*/crypto/` 的指令级实现和 `drivers/crypto/` 的硬件驱动;
- **横向**:依赖模块加载器(`request_module("crypto-%s")`)、notifier chain、workqueue/kthread、scatterlist、Netlink、procfs、keyring(`AF_ALG` 的 `ALG_SET_KEY_BY_KEY_SERIAL`)等基础设施。

本篇是 `docs/crypto/` 系列的总览:给出分层结构、目录地图、算法类型与 API 对照、注册/查找/实例化两条主干路径、核心对象与所有权关系、同步/异步模型、初始化顺序、Kconfig 与其他子系统的交互,以及各子模块的索引;每个子模块的细节在 01–12 篇展开。

### 1.1 分层架构

```mermaid
flowchart TD
    U["内核消费者:dm-crypt / blk-crypto / IPsec / TLS / WireGuard / fscrypt / 模块签名 / IMA / 随机数<br/>用户态:AF_ALG socket(crypto/af_alg.c、algif_*.c)"]
    T["类型化 API 层<br/>skcipher / lskcipher / aead / ahash / shash / akcipher / kpp / sig / rng / acompress / scomp<br/>crypto_skcipher.c、aead.c、ahash.c、shash.c、akcipher.c、kpp.c、sig.c、rng.c、acompress.c"]
    C["核心 API 层 crypto/api.c、algapi.c、internal.h<br/>crypto_alg_list、crypto_larval、crypto_instance、crypto_template、crypto_spawn<br/>crypto_alloc_tfm → lookup → instance → tfm"]
    I["算法实现层<br/>单块 cipher(crypto/aes.c 等)、shash(sha*.c)、模板(cbc.c、gcm.c、hmac.c …)<br/>架构加速 arch/x86/crypto、arch/arm64/crypto …;硬件驱动 drivers/crypto"]
    M["管理与控制面<br/>cryptomgr(algboss.c)、testmgr.c、fips.c、proc.c(/proc/crypto)<br/>crypto_user.c(Netlink)、AF_ALG(af_alg.c)、tcrypt.c(benchmark)"]
    L["lib/crypto 库<br/>不依赖 Crypto API 的底层原语(sha256、aes、chacha、poly1305、curve25519、mldsa、memneq、utils)"]
    U --> T --> C --> I
    M -.-> C
    M -.-> T
    L -.-> U
```

| 层 | 职责 | 代表文件 | 本系列文档 |
| -- | ---- | -------- | ---------- |
| 类型化 API 层 | 把 `crypto_tfm` 包装成各算法类型的专用句柄(`crypto_skcipher`/`crypto_aead`/`crypto_ahash`/…),提供 `setkey`、请求对象、同步/异步入口和 `walk`/`scatterlist` 处理 | `crypto/skcipher.c`、`crypto/lskcipher.c`、`crypto/aead.c`、`crypto/ahash.c`、`crypto/shash.c`、`crypto/akcipher.c`、`crypto/kpp.c`、`crypto/sig.c`、`crypto/rng.c`、`crypto/acompress.c`、`crypto/scompress.c`、`include/crypto/*.h` | 02–09 |
| 核心 API 层 | 算法注册表(`crypto_alg_list`)、`type/mask` 匹配、优先级选择、larval(算法未注册时的占位对象)、模板实例化、spawn、`crypto_tfm` 的创建/销毁 | `crypto/api.c`、`crypto/algapi.c`、`crypto/internal.h`、`include/linux/crypto.h`、`include/crypto/algapi.h` | [01-crypto-core.md](./01-crypto-core.md) |
| 算法实现层 | 单块分组密码、消息摘要、分组模式模板、AEAD 模板、非对称算法、压缩算法;以及架构/硬件加速实现 | `crypto/aes.c`、`crypto/sha*.c`、`crypto/cbc.c`、`crypto/gcm.c`、`crypto/hmac.c`、`crypto/rsa.c`、`crypto/deflate.c`、`arch/*/crypto/`、`drivers/crypto/` | 03–09 |
| 管理与控制面 | 算法管理器(按需实例化模板)、自测、FIPS 开关、`/proc/crypto`、Netlink 配置、AF_ALG 用户态接口、benchmark | `crypto/algboss.c`、`crypto/testmgr.c`、`crypto/fips.c`、`crypto/proc.c`、`crypto/crypto_user.c`、`crypto/af_alg.c`、`crypto/tcrypt.c` | 01、08、12 |
| `lib/crypto` | 在 Crypto API 不可用(早期启动、不能分配内存、不能睡眠)时使用的底层密码原语库 | `lib/crypto/*.c`、`include/crypto/*.h` | 本篇 §1.10 简述 |

**一个贯穿 crypto 子系统的约定**:调用者只认**算法名 + 类型**,不认具体实现;核心层用 `crypto_alg_list` + `type/mask` + `cra_priority` 选出最合适的 `crypto_alg`,再用该算法的 `cra_type->init_tfm()` 把通用 `crypto_tfm` 初始化成类型化句柄;模板(`cbc(aes)`、`hmac(sha256)`、`authenc(hmac(sha256),cbc(aes))`)在需要时由 `cryptomgr` 按需实例化,实例(`crypto_instance`)再 `spawn` 底层算法。所有类型化 API 的请求对象(`skcipher_request`、`aead_request`、`ahash_request` 等)都内嵌 `crypto_async_request`,从而共用同一套异步完成、backlog 和等待机制。这是 crypto 子系统能用一套核心代码同时服务软件实现、指令加速和硬件设备,又能按 Kconfig 裁剪的根本原因。

### 1.2 目录地图

`crypto/` 顶层文件按职责可分成以下几组(行数以 v7.3.9 为准):

| 组 | 文件 | 说明 |
| -- | ---- | ---- |
| 核心 | `api.c`(687 行)、`algapi.c`(1140 行)、`internal.h`、`cipher.c` | 算法注册/查找/实例化、`crypto_tfm` 生命周期、单块 cipher API |
| 管理与测试 | `algboss.c`、`testmgr.c`/`testmgr.h`、`fips.c`、`proc.c`、`tcrypt.c` | cryptomgr 按需实例化、自测、FIPS、`/proc/crypto`、benchmark |
| skcipher | `skcipher.c`、`lskcipher.c`、`skcipher.h`、`scatterwalk.c`、`bpf_crypto_skcipher.c` | 对称加密 API、线性 skcipher、scatterlist 游走、BPF kfunc |
| 分组模式模板 | `ecb.c`、`cbc.c`、`ctr.c`、`cts.c`、`lrw.c`、`xts.c`、`xctr.c`、`hctr2.c`、`essiv.c`、`adiantum.c` | 由单块 cipher 组合出的多块模式 |
| 哈希 | `ahash.c`、`shash.c`、`hash.h`、`hmac.c`、`cmac.c`、`xcbc.c`、`kdf_sp800108.c` | 异步/同步摘要 API 与 MAC/KDF 模板 |
| AEAD | `aead.c`、`gcm.c`、`ccm.c`、`chacha20poly1305.c`、`aegis128-core.c`、`aegis128-neon*.c`、`authenc.c`、`authencesn.c`、`krb5enc.c`、`geniv.c`、`seqiv.c`、`echainiv.c` | 认证加密 API、GCM/CCM/ChaCha20-Poly1305/AEGIS、组合模板、IV 生成 |
| 非对称 | `akcipher.c`、`kpp.c`、`sig.c`、`rsa.c`、`rsa_helper.c`、`rsa-pkcs1pad.c`、`rsassa-pkcs1.c`、`dh.c`、`dh_helper.c`、`ecdh.c`、`ecdh_helper.c`、`ecc.c`、`ecdsa.c`、`ecdsa-x962.c`、`ecdsa-p1363.c`、`ecrdsa.c`、`mldsa.c` | RSA/DH/ECDH/ECDSA/ECRDSA/ML-DSA 与公钥加密、密钥协商、签名 API |
| 非对称密钥与证书 | `asymmetric_keys/` | X.509、PKCS#7、PKCS#8、PE 签名解析与验证 |
| 随机数 | `rng.c`、`drbg.c`、`jitterentropy.c`、`jitterentropy-kcapi.c`、`jitterentropy-testing.c` | 默认 RNG、DRBG、抖动熵源 |
| 压缩 | `acompress.c`、`scompress.c`、`deflate.c`、`lzo.c`、`lzo-rle.c`、`lz4.c`、`lz4hc.c`、`zstd.c`、`842.c` | 异步/同步压缩 API 与各算法 |
| 异步包装与引擎 | `cryptd.c`、`simd.c`、`pcrypt.c`、`crypto_engine.c`、`async_tx/` | 把同步实现包装成异步、SIMD 上下文保护、padata 并行、硬件引擎队列、异步 memcpy/xor/pq/raid6 |
| Kerberos | `krb5/`、`krb5enc.c` | RFC 3961/3962/6803/8009 的 Kerberos 加密类型与 KDF |
| 用户态 | `af_alg.c`、`algif_hash.c`、`algif_skcipher.c`、`algif_aead.c`、`algif_rng.c` | `AF_ALG` socket 协议族 |
| Netlink | `crypto_user.c` | `CRYPTO_MSG_*` 配置与查询 |

### 1.3 算法类型与 API 对照

Crypto API 用 `CRYPTO_ALG_TYPE_*`(定义于 `include/linux/crypto.h:24`–`37`)区分算法类型;每种类型有自己的 tfm 句柄、请求对象和注册函数。调用者一般只用 `include/crypto/*.h` 中的类型化 API,不直接操作 `crypto_tfm`。

| 类型 | 类型值 | tfm / 请求对象 | 注册函数 | 典型算法名 | 详见 |
| ---- | ------ | -------------- | -------- | ---------- | ---- |
| 单块 cipher | `CRYPTO_ALG_TYPE_CIPHER` = 0x01 | `struct crypto_cipher`;无请求对象 | `crypto_register_alg()` | `aes`、`des`、`sm4` | [01-crypto-core.md](./01-crypto-core.md) |
| 线性 skcipher | `CRYPTO_ALG_TYPE_LSKCIPHER` = 0x04 | `struct crypto_lskcipher`;无请求对象 | `crypto_register_lskcipher()` | `cbc(aes)` 的 lskcipher 包装 | [02-crypto-skcipher.md](./02-crypto-skcipher.md) |
| skcipher | `CRYPTO_ALG_TYPE_SKCIPHER` = 0x05 | `struct crypto_skcipher` + `struct skcipher_request` | `crypto_register_skcipher()` | `cbc(aes)`、`ctr(aes)`、`xts(aes)` | [02-crypto-skcipher.md](./02-crypto-skcipher.md) |
| AEAD | `CRYPTO_ALG_TYPE_AEAD` = 0x03 | `struct crypto_aead` + `struct aead_request` | `crypto_register_aead()` | `gcm(aes)`、`ccm(aes)`、`chacha20poly1305` | [05-crypto-aead.md](./05-crypto-aead.md) |
| 同步摘要 | `CRYPTO_ALG_TYPE_SHASH` = 0x0e | `struct crypto_shash` + `struct shash_desc` | `crypto_register_shash()` | `sha256`、`sha512`、`sm3` | [04-crypto-hash.md](./04-crypto-hash.md) |
| 异步摘要 | `CRYPTO_ALG_TYPE_AHASH` = 0x0f | `struct crypto_ahash` + `struct ahash_request` | `crypto_register_ahash()` | `sha256`、`hmac(sha256)` | [04-crypto-hash.md](./04-crypto-hash.md) |
| 公钥加密 | `CRYPTO_ALG_TYPE_AKCIPHER` = 0x06 | `struct crypto_akcipher` + `struct akcipher_request` | `crypto_register_akcipher()` | `rsa`、`pkcs1pad(rsa)` | [06-crypto-asymmetric.md](./06-crypto-asymmetric.md) |
| 签名 | `CRYPTO_ALG_TYPE_SIG` = 0x07 | `struct crypto_sig`;无请求对象 | `crypto_register_sig()` | `pkcs1(rsa,sha256)`、`ecdsa-nist-p256`、`mldsa44` | [06-crypto-asymmetric.md](./06-crypto-asymmetric.md) |
| 密钥协商 | `CRYPTO_ALG_TYPE_KPP` = 0x08 | `struct crypto_kpp` + `struct kpp_request` | `crypto_register_kpp()` | `dh`、`ecdh` | [06-crypto-asymmetric.md](./06-crypto-asymmetric.md) |
| 随机数 | `CRYPTO_ALG_TYPE_RNG` = 0x0c | `struct crypto_rng`;无请求对象 | `crypto_register_rng()` | `stdrng`、`drbg_nopr_hmac_sha512`、`jitterentropy_rng` | [08-crypto-rng.md](./08-crypto-rng.md) |
| 异步压缩 | `CRYPTO_ALG_TYPE_ACOMPRESS` = 0x0a | `struct crypto_acomp` + `struct acomp_req` | `crypto_register_acomp()` | `deflate`、`lz4`、`zstd` | [09-crypto-acomp.md](./09-crypto-acomp.md) |
| 同步压缩 | `CRYPTO_ALG_TYPE_SCOMPRESS` = 0x0b | `struct crypto_scomp`;无请求对象 | `crypto_register_scomp()` | `deflate`、`lz4`、`zstd` | [09-crypto-acomp.md](./09-crypto-acomp.md) |

类型之间还有两条常用的"包装"关系:

- **ahash 包装 shash**:`crypto_init_ahash_using_shash()`(`crypto/ahash.c:251`)把一个同步 `shash` 适配成异步 `ahash`,使没有原生异步实现的摘要算法也能通过 `crypto_alloc_ahash()` 使用;
- **acompress 包装 scompress**:`crypto_init_scomp_ops_async()`(`crypto/scompress.c:299`)把同步 `scomp` 适配成异步 `acomp`。

### 1.4 核心对象与所有权

| 对象 | 定义位置 | 一句话职责 |
| ---- | -------- | ---------- |
| `struct crypto_alg` | `include/linux/crypto.h:332` | 一个算法的描述:名字/驱动名、类型标志、块大小、上下文大小、对齐掩码、优先级、`cra_type`、`cra_init/exit/destroy`、所属模块、引用计数 |
| `struct crypto_tfm` | `include/linux/crypto.h:411` | 调用者拿到的变换句柄:指向 `crypto_alg`,后面跟 `__crt_ctx[]` 上下文区;类型化句柄(`crypto_skcipher` 等)都把它嵌在开头 |
| `struct crypto_async_request` | `include/linux/crypto.h:188` | 所有异步请求的公共头部:完成回调、`data`、`tfm`、`flags`;`skcipher_request`/`aead_request`/`ahash_request`/`akcipher_request`/`kpp_request`/`acomp_req` 都内嵌它 |
| `struct crypto_instance` | `include/crypto/algapi.h:59` | 模板实例化出来的算法:内嵌 `crypto_alg`,再带 `tmpl` 指针和 `__ctx[]`;注册后与普通 `crypto_alg` 一样出现在 `crypto_alg_list` |
| `struct crypto_template` | `include/crypto/algapi.h:74` | 模板:名字(如 `cbc`)、`create()` 回调、实例链表;`crypto_register_template()` 注册 |
| `struct crypto_spawn` | `include/crypto/algapi.h:87` | 实例对底层算法的引用:记录 `frontend`、`mask`,注册前串成链表,注册后指向实例;`crypto_grab_spawn()`/`crypto_spawn_tfm()` |
| `struct crypto_larval` | `crypto/internal.h:27` | 算法尚未注册时的"幼虫"占位符:内嵌 `crypto_alg`、`adult` 指针、`completion`;用于等待 `cryptomgr` 实例化或模块加载 |
| `struct crypto_type` | `crypto/internal.h:35` | 算法类型的前端操作集:`ctxsize`、`extsize`、`init_tfm`、`show`、`report`、`free`、`destroy`、`type/maskclear/maskset/tfmsize/algsize` |
| `struct crypto_queue` | `include/crypto/algapi.h:102` | 算法实例的请求队列(`qlen`/`max_qlen`/`backlog`),供 cryptd、engine 等排队使用 |

所有权与生命周期的几条规则:

1. **`crypto_alg` 的引用计数**是 `cra_refcnt`。`crypto_mod_get()`(`crypto/api.c:43`)同时拿模块引用和算法引用;`crypto_mod_put()`(`crypto/api.c:49`)成对释放。查找路径返回的算法都持有这份引用,调用者用完必须 `crypto_mod_put()`。
2. **`crypto_tfm` 持有 `crypto_alg`**:创建时 `__crypto_alloc_tfm()`(`crypto/api.c:408`)把 `alg` 存进 `tfm->__crt_alg`,并调用 `crypto_type->init_tfm()`;销毁时 `crypto_destroy_tfm()`(`crypto/api.c:617`)调用 `exit`,再 `crypto_mod_put(alg)`。
3. **`crypto_instance` 持有模板和 spawn**:实例创建时通过 `crypto_grab_spawn()`(`crypto/algapi.c:742`)登记对底层算法的依赖;注册时 `crypto_register_instance()`(`crypto/algapi.c:664`)把实例挂到 `crypto_alg_list` 和模板的 `instances` 链;注销或底层算法消失时,`crypto_remove_spawns()`(`crypto/algapi.c:165`)负责清理。
4. **`crypto_larval` 是临时对象**:只在没有现成算法时创建,等待 `cryptomgr` 或模块加载完成后,`crypto_larval_wait()`(`crypto/api.c:201`)返回真正的 `adult` 算法,larval 本身被 kill/释放。

### 1.5 两条主干路径

**路径一:算法注册与自测(算法提供者 → 全局注册表)**

```text
算法模块 module_init(如 aes_mod_init)
  └─ crypto_register_alg() / crypto_register_skcipher() / crypto_register_aead() …
      └─ crypto/algapi.c:430(crypto_register_alg)
          ├─ :32(crypto_check_alg)                 校验名字、块大小、对齐、ctxsize 等
          └─ :302(__crypto_register_alg)
              ├─ 检查同名/同驱动名算法;若存在则返回 -EEXIST
              ├─ :274(crypto_alloc_test_larval)   为自测创建 larval(若启用 CRYPTO_SELFTESTS)
              ├─ list_add(&alg->cra_list, &crypto_alg_list)
              └─ 未创建 test larval 时::245(crypto_alg_finish_registration)
                    └─ 通知 crypto_chain(CRYPTO_MSG_ALG_REGISTER)
                    └─ 自测完成后 :359(crypto_alg_tested) 置 CRYPTO_ALG_TESTED、唤醒等待者
```

内置算法通过 `module_init()` 注册;`crypto/algapi.c:1119(crypto_algapi_init)` 由 `:1135` 的 `late_initcall` 调用,它在所有内置算法注册完之后运行,调用 `crypto_start_tests()`(`crypto/algapi.c:1075`)对尚未测试的 larval 逐个触发自测。`cryptomgr` 本身是 `module_init`(`crypto/algboss.c:250`),并在 `algapi.c` 中用 `MODULE_SOFTDEP("pre: cryptomgr")` 保证它先于需要实例化的调用者加载。

**路径二:分配与使用(算法消费者 → 具体 tfm)**

以 `crypto_alloc_skcipher("cbc(aes)", 0, 0)` 为例:

```text
crypto_alloc_skcipher("cbc(aes)")
  └─ crypto/api.c:573(crypto_alloc_tfm_node)
      └─ :535(crypto_find_alg) → :338(crypto_alg_mod_lookup)
          └─ :290(crypto_larval_lookup)
              ├─ :253(crypto_alg_lookup) → :58(__crypto_alg_lookup)   在 crypto_alg_list 中按 type/mask + 优先级查找
              ├─ 未找到:request_module("crypto-cbc(aes)")、request_module("crypto-cbc(aes)-all")
              ├─ 仍未找到:crypto_larval_add() 创建 larval 占位
              └─ :324(crypto_probing_notify(CRYPTO_MSG_ALG_REQUEST, larval))
                  └─ crypto/algboss.c:75(cryptomgr_schedule_probe) → :50(cryptomgr_probe)
                      └─ tmpl->create()(如 cbc_create) → crypto_register_instance() 注册 "cbc(aes)" 实例
      └─ :495(crypto_create_tfm_node) → crypto_type->init_tfm()(skcipher_init_tfm)
  └─ crypto_skcipher_setkey() → skcipher_alg->setkey()
  └─ skcipher_request_alloc() / SYNC_SKCIPHER_REQUEST_ON_STACK
  └─ crypto_skcipher_encrypt(req) → crypto/skcipher.c:435 → alg->encrypt()
      └─ 异步:return -EINPROGRESS/-EBUSY,完成时 req->base.complete()
      └─ 同步:return 0 或错误码
  └─ crypto_free_skcipher() → crypto_destroy_tfm()
```

`cryptomgr_probe()` 是模板实例化的核心:它把 larval 的名字按最后一个 `(` 拆成模板名和参数,构造 `rtattr` 参数数组,调用 `tmpl->create()`(例如 `cbc.c` 的 `cbc_create`),后者再 `crypto_grab_spawn()` 抓取底层 `aes`、创建 `skcipher_instance` 并 `crypto_register_instance()`。实例注册后 `crypto_alg_tested()` 唤醒 larval,原调用者从 `crypto_larval_wait()` 拿到实例算法。

### 1.6 名称、type/mask 与优先级

- **`cra_name` 与 `cra_driver_name`**:`cra_name` 是标准算法名(如 `aes`、`cbc(aes)`),`cra_driver_name` 是具体实现名(如 `aes-aesni`、`cbc-aes-aesni`)。查找时 `__crypto_alg_lookup()`(`crypto/api.c:58`)先按 `cra_driver_name` 精确匹配,再按 `cra_name` 模糊匹配并选择 `cra_priority` 最高者;精确匹配命中后立即返回。
- **`type` / `mask`**:调用者用 `type` 指定必须具备的标志,用 `mask` 指定哪些位参与比较。例如 `crypto_alloc_skcipher(name, CRYPTO_ALG_ASYNC, CRYPTO_ALG_ASYNC)` 要求异步实现;`CRYPTO_ALG_TESTED` 位默认会被自动加入,以排除未通过自测的算法(`crypto_alg_lookup()`,`crypto/api.c:253`)。
- **`cra_priority`**:同一名字有多个实现时选优先级最高者。硬件加速通常高于通用实现;模板实例的优先级继承底层算法(见各模板的 `create()`)。
- **`CRYPTO_ALG_TESTED`**:算法通过自测后由 `crypto_alg_tested()` 设置;未测试的算法默认不会被 `crypto_alloc_*()` 选中。
- **`CRYPTO_ALG_ASYNC`**:表示实现是异步的;同步实现也可以通过 `cryptd`/`simd` 等包装成异步。
- **`CRYPTO_ALG_INTERNAL` / `CRYPTO_ALG_FIPS_INTERNAL`**:仅供内核内部或 FIPS 模块内部使用,普通调用者默认排除(`crypto_alg_mod_lookup()` 在 `crypto/api.c:338` 中默认把 `CRYPTO_ALG_INTERNAL` 加入 mask)。
- **`CRYPTO_ALG_ALLOCATES_MEMORY`**:实现可能在数据路径分配内存;对 `skcipher`/`aead`/`ahash` 等有额外的对齐与分块使用约束(见 `include/linux/crypto.h:100` 起的注释)。
- **`CRYPTO_ALG_NEED_FALLBACK` / `CRYPTO_ALG_NO_FALLBACK`**:前者要求调用者提供回退算法(常用于 SIMD 包装),后者禁止回退(如 `phmac`)。

模板的命名是递归的:`authenc(hmac(sha256),cbc(aes))` 中,`authenc` 是模板,`hmac(sha256)` 和 `cbc(aes)` 是它的两个底层算法;`hmac`、`cbc` 又分别是模板。`cryptomgr_probe()` 只拆最外层的模板名和参数,内层名字作为 `CRYPTOA_ALG` 属性传给模板的 `create()`,由模板自己再 `crypto_grab_spawn()` 抓取。

### 1.7 同步、异步与请求生命周期

Crypto API 同时提供同步和异步两套用法,但二者共享同一个请求对象和完成机制:

- **同步用法**:调用 `crypto_skcipher_encrypt()` 返回 0 表示已完成,负值表示错误;适合单块 cipher、`shash`、`lskcipher`、`scomp` 等天然同步的实现,或通过 `crypto_alloc_sync_skcipher()`/`SYNC_SKCIPHER_REQUEST_ON_STACK` 把异步实现同步化。
- **异步用法**:调用返回 `-EINPROGRESS`(已提交)或 `-EBUSY`(队列满,backlog 中);完成时调用 `req->base.complete(req->base.data, err)`。调用者可用 `crypto_wait_req()` + `DECLARE_CRYPTO_WAIT()` 等待(`include/linux/crypto.h`),或自己管理完成回调。
- **完成回调的上下文**:可能是硬中断、软中断、kthread 或调用者上下文,取决于实现;回调中不能睡眠。
- **`CRYPTO_TFM_REQ_MAY_SLEEP` / `CRYPTO_TFM_REQ_MAY_BACKLOG`**:前者允许实现在数据路径睡眠,后者允许请求进入 backlog 并在队列满时返回 `-EBUSY`。
- **请求对象的分配**:`skcipher_request_alloc()` 用 `kmalloc` 从 `tfm` 的 `reqsize` 分配;`SYNC_SKCIPHER_REQUEST_ON_STACK` 在栈上分配,仅用于同步请求(保证在返回前完成)。
- **`cryptd` / `simd`**:把同步 SIMD 实现包装成异步,并在 `crypto_simd_usable()` 为假时切换到可睡眠的 `cryptd` 工作队列,避免在禁止 SIMD 的上下文(如硬中断)里使用向量寄存器。

### 1.8 初始化顺序

| 阶段 | 入口 | 说明 |
| ---- | ---- | ---- |
| 内置算法注册 | 各算法文件的 `module_init()`(编译进内核时为 `device_initcall` 级别) | 注册 `aes`、`sha256`、`cbc` 模板、`gcm` 模板等;通常只注册算法和模板,不创建实例 |
| cryptomgr | `crypto/algboss.c:250` 的 `module_init(cryptomgr_init)` | 注册 `crypto_chain` notifier,准备按需实例化模板;`algapi.c` 用 `MODULE_SOFTDEP("pre: cryptomgr")` 保证顺序 |
| 核心 API 收尾 | `crypto/algapi.c:1119(crypto_algapi_init)`,由 `:1135` 的 `late_initcall` 调用 | 此时所有内置算法已注册;`crypto_init_proc()` 创建 `/proc/crypto`,`crypto_start_tests()` 对未测试算法触发自测 |
| FIPS | `crypto/fips.c:101` 的 `module_init(fips_init)` | 创建 `/proc/sys/crypto/{fips_enabled,fips_name,fips_version}`;`fips=1` 命令行由 `__setup("fips=", fips_enable)` 解析 |
| AF_ALG | `crypto/af_alg.c:1312` 的 `module_init(af_alg_init)` | 注册 `AF_ALG` 协议族、`alg_proto`、`/proc/net/...`(若启用) |
| Netlink | `crypto/crypto_user.c:488` 的 `crypto_user_init()` | 注册 `NETLINK_CRYPTO` 协议族与 `CRYPTO_MSG_*` 处理函数 |
| 模块按需加载 | `crypto_larval_lookup()` 中的 `request_module("crypto-%s", name)` | 未找到算法时尝试加载 `crypto-<name>`;`crypto-%s-all` 用于加载所有同名实现 |

### 1.9 Kconfig 总览

`crypto/Kconfig` 以 `menuconfig CRYPTO` 为根,下分 10 个菜单(行号见 v7.3.9):

| 菜单 | 内容 | 代表选项 |
| ---- | ---- | -------- |
| Crypto core or helper(`:22`) | 核心 API、管理器、自测、FIPS、用户态接口 | `CONFIG_CRYPTO`、`CRYPTO_ALGAPI`、`CRYPTO_MANAGER`、`CRYPTO_SELFTESTS`、`CRYPTO_FIPS`、`CRYPTO_USER` |
| Public-key cryptography(`:276`) | RSA、DH、ECDH、ECDSA、ECRDSA、ML-DSA | `CONFIG_CRYPTO_RSA`、`CRYPTO_DH`、`CRYPTO_ECDH`、`CRYPTO_ECDSA`、`CRYPTO_MLDSA` |
| Block ciphers(`:355`) | AES、DES、SM4、ChaCha20 等 | `CONFIG_CRYPTO_AES`、`CRYPTO_DES`、`CRYPTO_SM4`、`CRYPTO_CHACHA20` |
| Length-preserving ciphers and modes(`:588`) | ECB/CBC/CTR/CTS/LRW/XTS/XCTR/HCTR2/ESSIV/Adiantum | `CONFIG_CRYPTO_ECB`、`CRYPTO_CBC`、`CRYPTO_CTR`、`CRYPTO_XTS`、`CRYPTO_HCTR2`、`CRYPTO_ESSIV`、`CRYPTO_ADIANTUM` |
| AEAD(`:744`) | GCM、CCM、ChaCha20-Poly1305、AEGIS128、authenc | `CONFIG_CRYPTO_GCM`、`CRYPTO_CCM`、`CRYPTO_CHACHA20POLY1305`、`CONFIG_CRYPTO_AEGIS128`、`CRYPTO_AUTHENC` |
| Hashes, digests, and MACs(`:852`) | MD5/SHA-1/SHA-2/SHA-3/SM3/Streebog、HMAC/CMAC/XCBC | `CONFIG_CRYPTO_SHA256`、`CRYPTO_SHA3`、`CRYPTO_HMAC`、`CRYPTO_CMAC` |
| CRCs(`:1013`) | CRC32/CRC32C | `CONFIG_CRYPTO_CRC32`、`CRYPTO_CRC32C` |
| Compression(`:1037`) | deflate、LZO、LZ4、Zstd、842 | `CONFIG_CRYPTO_DEFLATE`、`CRYPTO_LZO`、`CRYPTO_LZ4`、`CRYPTO_ZSTD` |
| Random number generation(`:1107`) | RNG、DRBG、jitterentropy | `CONFIG_CRYPTO_RNG`、`CRYPTO_DRBG`、`CRYPTO_JITTERENTROPY` |
| Userspace interface (deprecated)(`:1243`) | AF_ALG | `CONFIG_CRYPTO_USER_API` 及 `_HASH`/`_SKCIPHER`/`_RNG`/`_AEAD` |

此外,`CONFIG_CRYPTO_SELFTESTS` 依赖 `EXPERT`,分 `CRYPTO_SELFTESTS` 与 `CRYPTO_SELFTESTS_FULL`;`CONFIG_CRYPTO_FIPS` 依赖 `CRYPTO_DRBG=y && CRYPTO_SELFTESTS`,并提供 `CRYPTO_FIPS_NAME`/`CRYPTO_FIPS_VERSION`。

### 1.10 与其他子系统的交互

| 方向 | 交互点 | 说明 |
| ---- | ------ | ---- |
| 块层 | `dm-crypt`、`blk-crypto`(内联加密) | `dm-crypt` 通过 skcipher/aead API 做磁盘加密;`blk-crypto` 的 fallback 也用 skcipher。详见 [block/10-block-crypto.md](../block/10-block-crypto.md) |
| 网络 | IPsec(ESP)、TLS、WireGuard、WPA/Bluetooth、`af_alg` | IPsec 用 aead/skcipher;TLS 用 aead/ahash;WireGuard 用 chacha20poly1305;蓝牙/WiFi 用 ecb/cbc/aes |
| 安全 | 模块签名、kexec 度量、IMA/EVM、keyring、证书验证 | `asymmetric_keys/` 解析 X.509/PKCS#7/PKCS#8/PE;`crypto_sig`/`akcipher` 做签名验证;`x509_load_certificate_list` 等 |
| 文件系统 | `fscrypt`、`erofs`、`btrfs`、`squashfs`、`zswap` | `fscrypt` 用 skcipher/aead/essiv;`erofs`/`squashfs` 用 acomp;`btrfs` 用 crc32c/sha256 校验;`zswap` 用 acomp |
| 内核基础设施 | `get_random_bytes()`、`random.c`、`kexec`、`module` | crypto RNG 与 `drivers/char/random.c` 的熵池互补;模块签名用 `asymmetric_keys` |
| 架构 | `arch/x86/crypto/`、`arch/arm64/crypto/`、`arch/riscv/crypto/` 等 | 指令级加速实现通过 `crypto_register_*()` 注册,优先级高于通用实现 |
| `lib/crypto` | `lib/crypto/*.c` | 在 Crypto API 不可用(早期启动、不能分配内存)时提供底层原语;`include/crypto/*.h` 中有一部分是直接导出给库用户的 |

### 1.11 本系列文档索引

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [crypto/00-crypto-overview.md](./00-crypto-overview.md) | Crypto 子系统整体架构(分层、目录地图、算法类型与 API 对照、注册/查找/实例化两条主干路径、核心对象与所有权、同步/异步模型、初始化顺序、Kconfig、与其他子系统的交互) | `crypto/`、`include/linux/crypto.h`、`include/crypto/`、`include/uapi/linux/if_alg.h`、`include/uapi/linux/cryptouser.h`、`lib/crypto/` |
| 01 | [crypto/01-crypto-core.md](./01-crypto-core.md) | 核心 API 与算法管理(`crypto_alg`/`crypto_tfm`/`crypto_type`/`crypto_instance`/`crypto_template`/`crypto_spawn`/`crypto_larval`、`crypto_register_alg()`/`crypto_register_instance()`、`crypto_alg_mod_lookup()`/`crypto_larval_wait()`、`cryptomgr` 按需实例化、`testmgr` 自测、FIPS、单块 cipher API) | `crypto/api.c`、`crypto/algapi.c`、`crypto/internal.h`、`crypto/cipher.c`、`crypto/algboss.c`、`crypto/testmgr.c`、`crypto/fips.c`、`include/linux/crypto.h`、`include/crypto/algapi.h`、`include/crypto/internal/cipher.h` |
| 02 | [crypto/02-crypto-skcipher.md](./02-crypto-skcipher.md) | skcipher/lskcipher API(`crypto_skcipher`/`skcipher_request`、`skcipher_walk`、`crypto_skcipher_setkey`/`encrypt`/`decrypt`、`SYNC_SKCIPHER_REQUEST_ON_STACK`、同步/异步、lskcipher 线性接口、scatterwalk、`crypto_spawn_skcipher`、BPF kfunc) | `crypto/skcipher.c`、`crypto/lskcipher.c`、`crypto/scatterwalk.c`、`crypto/skcipher.h`、`crypto/bpf_crypto_skcipher.c`、`include/crypto/skcipher.h`、`include/crypto/internal/skcipher.h`、`include/crypto/scatterwalk.h` |
| 03 | [crypto/03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md) | 分组密码工作模式模板(ECB/CBC/CTR/CTS/LRW/XTS/XCTR/HCTR2/ESSIV/Adiantum 的实例化、IV 处理、walk 分块、并行化与宽块构造) | `crypto/ecb.c`、`crypto/cbc.c`、`crypto/ctr.c`、`crypto/cts.c`、`crypto/lrw.c`、`crypto/xts.c`、`crypto/xctr.c`、`crypto/hctr2.c`、`crypto/essiv.c`、`crypto/adiantum.c`、`include/crypto/gf128mul.h`、`include/crypto/nh.h`、`include/crypto/poly1305.h` |
| 04 | [crypto/04-crypto-hash.md](./04-crypto-hash.md) | 消息摘要与 MAC(`crypto_ahash`/`ahash_request`、`crypto_shash`/`shash_desc`、init/update/final/digest、export/import 状态、ahash 包装 shash、HMAC/CMAC/XCBC 模板、SP800-108 KDF) | `crypto/ahash.c`、`crypto/shash.c`、`crypto/hash.h`、`crypto/hmac.c`、`crypto/cmac.c`、`crypto/xcbc.c`、`crypto/kdf_sp800108.c`、`include/crypto/hash.h`、`include/crypto/internal/hash.h` |
| 05 | [crypto/05-crypto-aead.md](./05-crypto-aead.md) | AEAD(`crypto_aead`/`aead_request`、`setauthsize`、encrypt/decrypt、GCM/CCM/ChaCha20-Poly1305/AEGIS128、authenc/authencesn/krb5enc 组合模板、geniv/seqiv/echainiv IV 生成) | `crypto/aead.c`、`crypto/gcm.c`、`crypto/ccm.c`、`crypto/chacha20poly1305.c`、`crypto/aegis128-core.c`、`crypto/authenc.c`、`crypto/authencesn.c`、`crypto/krb5enc.c`、`crypto/geniv.c`、`crypto/seqiv.c`、`crypto/echainiv.c`、`include/crypto/aead.h`、`include/crypto/internal/aead.h` |
| 06 | [crypto/06-crypto-asymmetric.md](./06-crypto-asymmetric.md) | 非对称算法(akcipher/kpp/sig 三类 API、RSA/PKCS#1/RSASSA-PKCS1、DH/ECDH、ECC/ECDSA/ECRDSA、ML-DSA、ASN.1 密钥解析、MPI 库) | `crypto/akcipher.c`、`crypto/kpp.c`、`crypto/sig.c`、`crypto/rsa.c`、`crypto/rsa_helper.c`、`crypto/rsa-pkcs1pad.c`、`crypto/rsassa-pkcs1.c`、`crypto/dh.c`、`crypto/dh_helper.c`、`crypto/ecdh.c`、`crypto/ecdh_helper.c`、`crypto/ecc.c`、`crypto/ecdsa.c`、`crypto/ecdsa-x962.c`、`crypto/ecdsa-p1363.c`、`crypto/ecrdsa.c`、`crypto/mldsa.c`、`include/crypto/akcipher.h`、`include/crypto/kpp.h`、`include/crypto/sig.h`、`include/crypto/internal/*.h`、`lib/crypto/mpi/` |
| 07 | [crypto/07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md) | 非对称密钥与证书解析(X.509、PKCS#7、PKCS#8、PE 签名、public_key、restrict、signature、自测) | `crypto/asymmetric_keys/`、`include/crypto/public_key.h`、`include/crypto/pkcs7.h`、`include/keys/asymmetric-type.h`、`include/keys/asymmetric-parser.h` |
| 08 | [crypto/08-crypto-rng.md](./08-crypto-rng.md) | 随机数生成(`crypto_rng`/`rng_alg`、默认 RNG、`crypto_rng_reset`/`get_bytes`、DRBG(HMAC_DRBG/SHA-512)、jitterentropy、FIPS 200) | `crypto/rng.c`、`crypto/drbg.c`、`crypto/jitterentropy.c`、`crypto/jitterentropy-kcapi.c`、`crypto/jitterentropy-testing.c`、`crypto/fips.c`、`include/crypto/rng.h`、`include/crypto/internal/rng.h`、`include/linux/fips.h` |
| 09 | [crypto/09-crypto-acomp.md](./09-crypto-acomp.md) | 压缩(`crypto_acomp`/`acomp_req`、`crypto_scomp`、stream/walk、scomp 包装 acomp、deflate/LZO/LZ4/Zstd/842) | `crypto/acompress.c`、`crypto/scompress.c`、`crypto/deflate.c`、`crypto/lzo.c`、`crypto/lzo-rle.c`、`crypto/lz4.c`、`crypto/lz4hc.c`、`crypto/zstd.c`、`crypto/842.c`、`include/crypto/acompress.h`、`include/crypto/internal/acompress.h`、`include/crypto/internal/scompress.h` |
| 10 | [crypto/10-crypto-async.md](./10-crypto-async.md) | 异步包装与引擎(cryptd、simd、pcrypt/padata、crypto_engine、async_tx 的 memcpy/xor/pq/raid6) | `crypto/cryptd.c`、`crypto/simd.c`、`crypto/pcrypt.c`、`crypto/crypto_engine.c`、`crypto/async_tx/`、`include/crypto/cryptd.h`、`include/crypto/internal/simd.h`、`include/crypto/pcrypt.h`、`include/crypto/engine.h`、`include/linux/async_tx.h` |
| 11 | [crypto/11-crypto-krb5.md](./11-crypto-krb5.md) | Kerberos 加密(RFC 3961 简化轮廓、RFC 3962 AES、RFC 6803 Camellia、RFC 8009 AES2、key usage、KDF、krb5enc 模板、自测) | `crypto/krb5/`、`crypto/krb5enc.c`、`include/crypto/krb5.h` |
| 12 | [crypto/12-crypto-userspace.md](./12-crypto-userspace.md) | 用户态与控制面(AF_ALG socket、`algif_hash`/`skcipher`/`aead`/`rng`、`ALG_SET_*`、`/proc/crypto`、Netlink `CRYPTO_MSG_*`、tcrypt benchmark) | `crypto/af_alg.c`、`crypto/algif_hash.c`、`crypto/algif_skcipher.c`、`crypto/algif_aead.c`、`crypto/algif_rng.c`、`crypto/proc.c`、`crypto/crypto_user.c`、`crypto/tcrypt.c`、`include/uapi/linux/if_alg.h`、`include/uapi/linux/cryptouser.h` |

## 2. 关键数据结构

### 2.1 `struct crypto_alg`

`include/linux/crypto.h:332`:

```c
struct crypto_alg {
	struct list_head cra_list;          /* 挂到 crypto_alg_list */
	struct list_head cra_users;         /* 使用该算法的 spawn 链 */

	u32 cra_flags;                      /* CRYPTO_ALG_* 类型/状态标志 */
	unsigned int cra_blocksize;         /* 分组大小(字节) */
	unsigned int cra_ctxsize;           /* tfm 上下文大小 */
	unsigned int cra_alignmask;         /* 上下文对齐掩码 */
	unsigned int cra_reqsize;           /* 请求对象额外大小 */

	int cra_priority;                   /* 同名算法的选择优先级 */
	refcount_t cra_refcnt;              /* 引用计数 */

	char cra_name[CRYPTO_MAX_ALG_NAME];       /* 标准名,如 "cbc(aes)" */
	char cra_driver_name[CRYPTO_MAX_ALG_NAME];/* 实现名,如 "cbc-aes-aesni" */

	const struct crypto_type *cra_type; /* 类型前端(若为实例/类型化算法) */

	union {
		struct cipher_alg cipher;    /* 单块 cipher 的回调 */
	} cra_u;

	int (*cra_init)(struct crypto_tfm *tfm);
	void (*cra_exit)(struct crypto_tfm *tfm);
	void (*cra_destroy)(struct crypto_alg *alg);

	struct module *cra_module;
} CRYPTO_MINALIGN_ATTR;
```

`cra_flags` 的低 4 位是类型(`CRYPTO_ALG_TYPE_MASK` = 0x0f),其余位是 `CRYPTO_ALG_LARVAL`、`CRYPTO_ALG_DEAD`、`CRYPTO_ALG_DYING`、`CRYPTO_ALG_ASYNC`、`CRYPTO_ALG_TESTED`、`CRYPTO_ALG_INSTANCE`、`CRYPTO_ALG_INTERNAL`、`CRYPTO_ALG_FIPS_INTERNAL`、`CRYPTO_ALG_ALLOCATES_MEMORY` 等状态/能力位(定义见 `include/linux/crypto.h:24`–`140`)。

### 2.2 `struct crypto_tfm`

`include/linux/crypto.h:411`:

```c
struct crypto_tfm {
	u32 crt_flags;                 /* CRYPTO_TFM_* 运行时标志 */
	int node;                      /* NUMA 节点 */
	struct crypto_tfm *fb;         /* fallback tfm(如 simd 需要) */
	void (*exit)(struct crypto_tfm *tfm);
	struct crypto_alg *__crt_alg;  /* 指向算法 */
	void *__crt_ctx[] CRYPTO_MINALIGN_ATTR; /* 算法上下文,紧随其后 */
};
```

类型化句柄都把 `struct crypto_tfm base` 放在结构体开头,因此可以通过 `container_of` 在两者之间转换。`crypto_tfm_ctx(tfm)` 返回 `__crt_ctx`,其大小由 `crypto_type->ctxsize()` 或 `cra_ctxsize` 决定。

### 2.3 `struct crypto_async_request`

`include/linux/crypto.h:188`:

```c
struct crypto_async_request {
	struct list_head list;          /* 挂到实现自己的队列 */
	crypto_completion_t complete;   /* 完成回调 */
	void *data;                     /* 回调参数 */
	struct crypto_tfm *tfm;         /* 所属 tfm */
	u32 flags;                      /* CRYPTO_TFM_* */
};
```

所有异步请求对象都内嵌它;`crypto_req_done()`(`crypto/api.c:648`)是最常用的完成回调,与 `struct crypto_wait` 配合使用。

### 2.4 `struct crypto_instance` / `struct crypto_template` / `struct crypto_spawn`

`include/crypto/algapi.h:59`、`:74`、`:87`:

```c
struct crypto_instance {
	struct crypto_alg alg;          /* 实例也是算法 */
	struct crypto_template *tmpl;   /* 所属模板 */
	union {
		struct hlist_node list; /* 注册后挂到 tmpl->instances */
		struct crypto_spawn *spawns; /* 注册前挂 spawn 链 */
	};
	void *__ctx[] CRYPTO_MINALIGN_ATTR;
};

struct crypto_template {
	struct list_head list;          /* 挂到 crypto_template_list */
	struct hlist_head instances;    /* 已注册实例 */
	struct hlist_head dead;         /* 待销毁实例 */
	struct module *module;
	struct work_struct free_work;
	int (*create)(struct crypto_template *tmpl, struct rtattr **tb);
	char name[CRYPTO_MAX_ALG_NAME];
};

struct crypto_spawn {
	struct list_head list;
	struct crypto_alg *alg;         /* 抓到的底层算法 */
	union {
		struct crypto_instance *inst; /* 注册后回指实例 */
		struct crypto_spawn *next;    /* 注册前串成链 */
	};
	const struct crypto_type *frontend;
	u32 mask;
	bool dead;
	bool registered;
};
```

### 2.5 `struct crypto_larval` / `struct crypto_type`

`crypto/internal.h:27`、`:35`:

```c
struct crypto_larval {
	struct crypto_alg alg;          /* 伪装成算法 */
	struct crypto_alg *adult;       /* 真正的算法 */
	struct completion completion;   /* 等待实例化/模块加载 */
	u32 mask;
	bool test_started;
};

struct crypto_type {
	unsigned int (*ctxsize)(struct crypto_alg *alg, u32 type, u32 mask);
	unsigned int (*extsize)(struct crypto_alg *alg);
	int (*init_tfm)(struct crypto_tfm *tfm);
	void (*show)(struct seq_file *m, struct crypto_alg *alg);
	int (*report)(struct sk_buff *skb, struct crypto_alg *alg);
	void (*free)(struct crypto_instance *inst);
	void (*destroy)(struct crypto_alg *alg);

	unsigned int type;
	unsigned int maskclear;
	unsigned int maskset;
	unsigned int tfmsize;
	unsigned int algsize;
};
```

### 2.6 各类型的请求对象

| 类型 | 请求对象 | 关键字段 |
| ---- | -------- | -------- |
| skcipher | `struct skcipher_request` | `base`、`cryptlen`、`iv`、`src`、`dst`、`__ctx[]` |
| AEAD | `struct aead_request` | `base`、`cryptlen`、`iv`、`assoclen`、`src`、`dst`、`__ctx[]` |
| ahash | `struct ahash_request` | `base`、`nbytes`、`src`、`result`、`__ctx[]` |
| akcipher | `struct akcipher_request` | `base`、`src`、`dst`、`src_len`、`dst_len`、`__ctx[]` |
| kpp | `struct kpp_request` | `base`、`src`、`dst`、`src_len`、`dst_len`、`__ctx[]` |
| acomp | `struct acomp_req` | `base`、`src`、`dst`、`slen`、`dlen`、`__ctx[]` |

这些请求对象都用 `*_request_alloc(tfm, gfp)` 从堆分配,或用 `*_REQUEST_ON_STACK` 在栈上分配(仅同步场景);`tfm->reqsize` 决定 `__ctx[]` 的大小。

## 3. 核心流程

### 3.1 算法注册

以 `crypto_register_skcipher()`(`crypto/skcipher.c:716`)为例:

```text
crypto_register_skcipher(alg)
  └─ skcipher_prepare_alg(alg)                 crypto/skcipher.c:689
      ├─ 校验 base.cra_blocksize、ivsize、chunksize、walksize、alignmask
      └─ 设置 base.cra_type = &crypto_skcipher_type、cra_flags |= CRYPTO_ALG_TYPE_SKCIPHER
  └─ crypto_register_alg()                     crypto/algapi.c:430
      ├─ crypto_check_alg()                    crypto/algapi.c:32
      │     校验名字长度、块大小、对齐掩码、ctxsize 等
      └─ __crypto_register_alg()               crypto/algapi.c:302
          ├─ 检查是否已存在同名/同驱动名算法;若存在则返回 -EEXIST
          ├─ crypto_alloc_test_larval()         crypto/algapi.c:274(启用自测时)
          ├─ list_add(&alg->cra_list, &crypto_alg_list)
          └─ 未创建 test larval 时:crypto_alg_finish_registration()  crypto/algapi.c:245
                ├─ crypto_probing_notify(CRYPTO_MSG_ALG_REGISTER, alg)
                └─ 若启用自测:crypto_alloc_test_larval() + crypto_schedule_test()
```

`crypto_register_instance()`(`crypto/algapi.c:664`)是模板实例的注册入口:它先调用 `crypto_check_alg()`,把 `inst->alg.cra_module` 设为模板所属模块、置 `CRYPTO_ALG_INSTANCE` 标志、`cra_destroy` 设为 `crypto_destroy_instance`,然后遍历 `inst->spawns` 把每个 spawn 回指到实例并释放其算法引用,最后 `__crypto_register_alg()`,并把 `inst` 挂到 `tmpl->instances`。实例的 `cra_module` 是模板所属模块,而不是底层算法的模块。

### 3.2 算法查找与模块自动加载

`crypto_alg_mod_lookup()`(`crypto/api.c:338`)是所有 `crypto_alloc_*()` 的公共查找入口:

```text
crypto_alg_mod_lookup(name, type, mask)
  ├─ 默认把 CRYPTO_ALG_INTERNAL 加入 mask(排除内部算法)
  ├─ crypto_larval_lookup(name, type, mask)          crypto/api.c:290
  │     ├─ crypto_alg_lookup(name, type, mask)       crypto/api.c:253
  │     │     └─ __crypto_alg_lookup()               crypto/api.c:58
  │     │           按 (cra_flags ^ type) & mask 过滤,再按 driver_name 精确匹配
  │     │           或 cra_name 模糊匹配 + cra_priority 最高
  │     ├─ 未找到且 mask 不含 CRYPTO_NOLOAD:
  │     │     request_module("crypto-%s", name)
  │     │     request_module("crypto-%s-all", name)(需要 fallback 时)
  │     │     再 crypto_alg_lookup()
  │     ├─ 仍未找到且 mask 不含 CRYPTO_ALG_TESTED:crypto_larval_add() 创建 larval
  │     └─ 若得到 larval:crypto_larval_wait()
  └─ 若仍是 larval:crypto_probing_notify(CRYPTO_MSG_ALG_REQUEST, larval)
        └─ cryptomgr_schedule_probe() → cryptomgr_probe() → tmpl->create()
```

`CRYPTO_NOLOAD` 是 `include/linux/crypto.h` 中的标志,表示"只查表,不加载模块";`CRYPTO_ALG_TESTED` 默认会被加入 `type/mask`,以排除未自测的算法。

### 3.3 模板实例化

`cryptomgr_probe()`(`crypto/algboss.c:50`)的流程:

1. `crypto_lookup_template()`(`crypto/algapi.c:657`)按模板名找模板;
2. 调用 `tmpl->create(tmpl, param->tb)`,参数 `tb[]` 来自 larval 名字的解析结果(最外层模板名 + 括号内的参数);
3. `create()` 通常会:
   - `crypto_grab_skcipher()`/`crypto_grab_aead()`/`crypto_grab_shash()` 等抓取底层算法(内部是 `crypto_grab_spawn()`,`crypto/algapi.c:742`);
   - 分配 `*_instance`,设置 `inst->alg.cra_name`/`cra_driver_name`/`cra_priority`;
   - 调用 `skcipher_register_instance()`/`aead_register_instance()` 等,最终进入 `crypto_register_instance()`;
4. 成功后 `param->larval->adult` 指向新实例,`complete_all()` 唤醒等待者;失败时 `adult = ERR_PTR(err)`。

### 3.4 tfm 创建与销毁

`crypto_alloc_tfm_node()`(`crypto/api.c:573`)的核心是 `crypto_create_tfm_node()`(`crypto/api.c:495`):

```text
crypto_create_tfm_node(alg, frontend, node)
  ├─ tfm_size = frontend->tfmsize + frontend->extsize(alg) + crypto_ctxsize(alg, type, mask)
  ├─ tfm = kzalloc(tfm_size)
  ├─ tfm->__crt_alg = alg; tfm->node = node; tfm->exit = frontend->init_tfm 的退出回调
  ├─ frontend->init_tfm(tfm)       // 如 crypto_skcipher_init_tfm
  └─ 失败则 crypto_destroy_tfm()
```

`crypto_destroy_tfm()`(`crypto/api.c:617`)调用 `tfm->exit(tfm)`,再 `crypto_mod_put(tfm->__crt_alg)`,最后 `kfree_sensitive(tfm)`。类型化 API 的 `crypto_free_*()` 都是对它的包装。

### 3.5 请求生命周期(以 skcipher 为例)

```text
crypto_alloc_skcipher("cbc(aes)")
  → crypto_skcipher_setkey(tfm, key, keylen)       // alg->setkey
  → skcipher_request_alloc(tfm, GFP_KERNEL)        // 分配 req + __ctx
      或 SYNC_SKCIPHER_REQUEST_ON_STACK(req, tfm)  // 同步场景
  → skcipher_request_set_crypt(req, src, dst, cryptlen, iv)
  → skcipher_request_set_callback(req, flags, complete, data)
  → crypto_skcipher_encrypt(req)                    // crypto/skcipher.c:435
      ├─ 同步实现:直接返回 0/错误
      └─ 异步实现:返回 -EINPROGRESS/-EBUSY,完成时 complete()
  → crypto_wait_req(err, &wait)                    // 可选:同步等待
  → skcipher_request_free(req)
  → crypto_free_skcipher(tfm)
```

`skcipher_walk` 是 skcipher 实现的通用游走器:它把 `src`/`dst` scatterlist 按算法的 `walksize`/`chunksize` 切块,处理跨页、跨元素和 IV 复制;`skcipher_walk_first()`(`crypto/skcipher.c:266`)、`skcipher_walk_next()`(`crypto/skcipher.c:210`)、`skcipher_walk_done()`(`crypto/skcipher.c:71`)是三个关键函数。

### 3.6 异步完成与等待

- 实现完成请求时调用 `req->base.complete(req->base.data, err)`;`err` 为 0 表示成功,`-EINPROGRESS`/`-EBUSY` 只应作为提交返回值,不应作为完成码。
- `crypto_req_done()`(`crypto/api.c:648`)把 `err` 存入 `struct crypto_wait`,并 `complete()`;`crypto_wait_req()`(`include/linux/crypto.h`)等待完成并返回最终错误码。
- 对 `skcipher`/`aead`,如果实现返回 `-EBUSY`,表示请求已进入 backlog;调用者可以选择等待或重试。
- 对 `ahash`/`shash`,同步 API 没有 backlog;异步实现通过 `ahash_request` 的完成回调返回。

### 3.7 自测与 FIPS

- `CONFIG_CRYPTO_SELFTESTS=y` 时,`crypto_algapi_init()` 在 `late_initcall` 阶段调用 `crypto_start_tests()`(`crypto/algapi.c:1075`),对 `crypto_alg_list` 中未测试的算法创建 test larval 并 `crypto_schedule_test()`;`cryptomgr` 的 `cryptomgr_test()`(`crypto/algboss.c:173`)在 kthread 中调用 `alg_test()`(`crypto/testmgr.c:5619`),成功后 `crypto_alg_tested()` 设置 `CRYPTO_ALG_TESTED`,失败则保持 larval 并让等待者看到错误。
- `alg_test()` 按 `CRYPTO_ALG_TYPE_*` 分派到 `alg_test_cipher()`(`:3438`)、`alg_test_skcipher()`(`:3213`)、`alg_test_aead()`(`:2656`)、`alg_test_hash()`(`:1988`)、`alg_test_comp()`(`:3462`)、`alg_test_drbg()`(`:3547`)、`alg_test_kpp()`(`:3726`)、`alg_test_akcipher()`(`:3909`)、`alg_test_sig()`(`:4020`)等;测试向量在 `crypto/testmgr.h`。
- `CONFIG_CRYPTO_FIPS=y` 时,`fips=1` 命令行置 `fips_enabled`(`crypto/fips.c:15`),`alg_test()` 会拒绝 `fips_allowed == false` 的算法;`/proc/sys/crypto/fips_enabled`、`fips_name`、`fips_version` 由 `crypto_proc_fips_init()`(`crypto/fips.c:73`)创建。`fips_fail_notify()`(`crypto/fips.c:83`)用于 FIPS 模式下的失败通知。

## 4. 关键代码走读

### 4.1 `__crypto_alg_lookup()`(`crypto/api.c:58`)

```c
static struct crypto_alg *__crypto_alg_lookup(const char *name, u32 type,
					      u32 mask)
{
	struct crypto_alg *q, *alg = NULL;
	int best = -2;

	list_for_each_entry(q, &crypto_alg_list, cra_list) {
		int exact, fuzzy;

		if (crypto_is_moribund(q))
			continue;
		if ((q->cra_flags ^ type) & mask)
			continue;

		exact = !strcmp(q->cra_driver_name, name);
		fuzzy = !strcmp(q->cra_name, name);
		if (!exact && !(fuzzy && q->cra_priority > best))
			continue;

		if (unlikely(!crypto_mod_get(q)))
			continue;

		best = q->cra_priority;
		if (alg)
			crypto_mod_put(alg);
		alg = q;

		if (exact)
			break;
	}
	return alg;
}
```

要点:

- `crypto_is_moribund()` 排除 `CRYPTO_ALG_DEAD|DYING` 的算法;
- `(q->cra_flags ^ type) & mask` 为 0 表示类型/标志匹配;
- 先 `cra_driver_name` 精确匹配,再 `cra_name` 模糊匹配 + 优先级最高;
- 返回的算法已持有 `crypto_mod_get()` 引用,调用者负责 `crypto_mod_put()`。

### 4.2 `crypto_larval_lookup()`(`crypto/api.c:290`)

```c
static struct crypto_alg *crypto_larval_lookup(const char *name, u32 type,
					       u32 mask)
{
	struct crypto_alg *alg;

	if (!name)
		return ERR_PTR(-ENOENT);

	type &= ~(CRYPTO_ALG_LARVAL | CRYPTO_ALG_DEAD);
	mask &= ~(CRYPTO_ALG_LARVAL | CRYPTO_ALG_DEAD);

	alg = crypto_alg_lookup(name, type, mask);
	if (!alg && !(mask & CRYPTO_NOLOAD)) {
		request_module("crypto-%s", name);

		if (!((type ^ CRYPTO_ALG_NEED_FALLBACK) & mask &
		      CRYPTO_ALG_NEED_FALLBACK))
			request_module("crypto-%s-all", name);

		alg = crypto_alg_lookup(name, type, mask);
	}

	if (!IS_ERR_OR_NULL(alg) && crypto_is_larval(alg))
		alg = crypto_larval_wait(alg, type, mask);
	else if (alg)
		;
	else if (!(mask & CRYPTO_ALG_TESTED))
		alg = crypto_larval_add(name, type, mask);
	else
		alg = ERR_PTR(-ENOENT);

	return alg;
}
```

要点:

- 先按 `type/mask` 查表;
- 未找到则 `request_module("crypto-%s")` 和 `"crypto-%s-all"`,再查一次;
- 仍未找到且允许未测试算法,则 `crypto_larval_add()` 创建 larval;
- 若拿到的是 larval,`crypto_larval_wait()` 等待其完成。

### 4.3 `crypto_alg_mod_lookup()`(`crypto/api.c:338`)

```c
struct crypto_alg *crypto_alg_mod_lookup(const char *name, u32 type, u32 mask)
{
	struct crypto_alg *alg;
	struct crypto_alg *larval;
	int ok;

	if (!((type | mask) & CRYPTO_ALG_INTERNAL))
		mask |= CRYPTO_ALG_INTERNAL;

	larval = crypto_larval_lookup(name, type, mask);
	if (IS_ERR(larval) || !crypto_is_larval(larval))
		return larval;

	ok = crypto_probing_notify(CRYPTO_MSG_ALG_REQUEST, larval);

	if (ok == NOTIFY_STOP)
		alg = crypto_larval_wait(larval, type, mask);
	else {
		crypto_mod_put(larval);
		alg = ERR_PTR(-ENOENT);
	}
	crypto_larval_kill(container_of(larval, struct crypto_larval, alg));
	return alg;
}
```

要点:

- 默认把 `CRYPTO_ALG_INTERNAL` 加入 mask,排除内部算法;
- 如果 `crypto_larval_lookup()` 返回的是 larval,则发 `CRYPTO_MSG_ALG_REQUEST` 通知 `cryptomgr` 实例化;
- `crypto_probing_notify()` 在没有 notifier 响应时会 `request_module("cryptomgr")` 再试一次(`crypto/api.c:324`);
- 无论成功失败,最后 `crypto_larval_kill()` 清理 larval。

### 4.4 `__crypto_alloc_tfm()` 与 `crypto_create_tfm_node()`(`crypto/api.c:408`、`:495`)

```c
struct crypto_tfm *__crypto_alloc_tfm(struct crypto_alg *alg, u32 type,
				      u32 mask)
{
	struct crypto_tfm *tfm;
	unsigned int tfm_size;
	int err = -ENOMEM;

	tfm_size = sizeof(*tfm) + crypto_ctxsize(alg, type, mask);
	tfm = kzalloc(tfm_size, GFP_KERNEL);
	if (tfm == NULL)
		goto out_err;

	tfm->__crt_alg = alg;

	if (!tfm->exit && alg->cra_init && (err = alg->cra_init(tfm)))
		goto cra_init_failed;

	goto out;

cra_init_failed:
	crypto_exit_ops(tfm);
	if (err == -EAGAIN)
		crypto_shoot_alg(alg);
	kfree(tfm);
out_err:
	tfm = ERR_PTR(err);
out:
	return tfm;
}
```

要点:

- `crypto_ctxsize()`(`crypto/api.c:379`)根据 `cra_alignmask` 和 `cra_type->ctxsize()` 计算上下文大小;
- `tfm->exit` 由 `frontend->init_tfm()` 设置;若没有 `exit`,则直接调用算法的 `cra_init()`;
- `-EAGAIN` 表示算法正在死亡/被替换,调用 `crypto_shoot_alg()` 标记 `CRYPTO_ALG_DYING`,让调用者重试;
- `crypto_create_tfm_node()`(`crypto/api.c:495`)是类型化版本:按 `frontend->tfmsize + sizeof(struct crypto_tfm) + frontend->extsize(alg)` 分配,把 `crypto_tfm` 放在偏移 `frontend->tfmsize` 处,记录 `alg`、`node`、`fb`,再调用 `frontend->init_tfm(tfm)`;失败时 `crypto_exit_ops()` + `kfree()`,同样处理 `-EAGAIN`。

### 4.5 `__crypto_register_alg()`(`crypto/algapi.c:302`)

```c
static struct crypto_larval *
__crypto_register_alg(struct crypto_alg *alg,
			  struct list_head *algs_to_put)
	__must_hold(&crypto_alg_sem)
{
	struct crypto_alg *q;
	struct crypto_larval *larval;
	int ret = -EAGAIN;

	if (crypto_is_dead(alg))
		goto err;

	INIT_LIST_HEAD(&alg->cra_users);

	ret = -EEXIST;

	list_for_each_entry(q, &crypto_alg_list, cra_list) {
		if (q == alg)
			goto err;
		if (crypto_is_moribund(q))
			continue;
		if (crypto_is_larval(q)) {
			if (!strcmp(alg->cra_driver_name, q->cra_driver_name))
				goto err;
			continue;
		}
		if (!strcmp(q->cra_driver_name, alg->cra_name) ||
		    !strcmp(q->cra_driver_name, alg->cra_driver_name) ||
		    !strcmp(q->cra_name, alg->cra_driver_name))
			goto err;
	}

	larval = crypto_alloc_test_larval(alg);
	if (IS_ERR(larval))
		goto out;

	list_add(&alg->cra_list, &crypto_alg_list);

	if (larval) {
		/* No cheating! */
		alg->cra_flags &= ~CRYPTO_ALG_TESTED;
		list_add(&larval->alg.cra_list, &crypto_alg_list);
	} else {
		alg->cra_flags |= CRYPTO_ALG_TESTED;
		crypto_alg_finish_registration(alg, algs_to_put);
	}

out:
	return larval;

err:
	larval = ERR_PTR(ret);
	goto out;
}
```

要点:

- `crypto_check_alg()` 在调用者 `crypto_register_alg()`(`crypto/algapi.c:430`)中完成,这里不再重复校验;
- 已存在同名/同驱动名算法时返回 `-EEXIST`;若同名 larval 存在,也返回 `-EEXIST`,由调用者处理;
- 启用自测时,`crypto_alloc_test_larval()` 创建 test larval 并挂到全局表,新算法的 `CRYPTO_ALG_TESTED` 位被清掉,等待 `crypto_alg_tested()` 置位;
- 未启用自测时,直接置 `CRYPTO_ALG_TESTED` 并调用 `crypto_alg_finish_registration()`;
- 返回值是 `crypto_larval *`(非 NULL 表示创建了 test larval),错误用 `ERR_PTR`。

### 4.6 `crypto_register_instance()`(`crypto/algapi.c:664`)

```c
int crypto_register_instance(struct crypto_template *tmpl,
			     struct crypto_instance *inst)
{
	struct crypto_larval *larval;
	struct crypto_spawn *spawn;
	u32 fips_internal = 0;
	LIST_HEAD(algs_to_put);
	int err;

	err = crypto_check_alg(&inst->alg);
	if (err)
		return err;

	inst->alg.cra_module = tmpl->module;
	inst->alg.cra_flags |= CRYPTO_ALG_INSTANCE;
	inst->alg.cra_destroy = crypto_destroy_instance;

	down_write(&crypto_alg_sem);

	larval = ERR_PTR(-EAGAIN);
	for (spawn = inst->spawns; spawn;) {
		struct crypto_spawn *next;

		if (spawn->dead)
			goto unlock;

		next = spawn->next;
		spawn->inst = inst;
		spawn->registered = true;

		fips_internal |= spawn->alg->cra_flags;

		crypto_mod_put(spawn->alg);

		spawn = next;
	}

	inst->alg.cra_flags |= (fips_internal & CRYPTO_ALG_FIPS_INTERNAL);

	larval = __crypto_register_alg(&inst->alg, &algs_to_put);
	if (IS_ERR(larval))
		goto unlock;
	else if (larval)
		larval->test_started = true;

	hlist_add_head(&inst->list, &tmpl->instances);
	inst->tmpl = tmpl;

unlock:
	up_write(&crypto_alg_sem);

	if (IS_ERR(larval))
		return PTR_ERR(larval);

	if (larval)
		crypto_schedule_test(larval);
	else
		crypto_remove_final(&algs_to_put);

	return 0;
}
```

要点:

- 实例的 `alg.cra_flags` 必须带 `CRYPTO_ALG_INSTANCE`,`cra_destroy` 设为 `crypto_destroy_instance`;
- 注册前 `inst->spawns` 串着所有 `crypto_grab_spawn()` 抓到的底层算法;注册时把每个 `spawn->inst` 指向实例、`registered = true`,并释放之前持有的算法引用;
- 若任一 `spawn->dead`,说明底层算法已消失,返回 `-EAGAIN`;
- 实例继承底层算法的 `CRYPTO_ALG_FIPS_INTERNAL` 标志;
- 注册成功后挂到 `tmpl->instances`;若创建了 test larval,则 `crypto_schedule_test()`;
- 模板注销时 `crypto_unregister_template()` 会销毁所有实例。

### 4.7 `cryptomgr_probe()`(`crypto/algboss.c:50`)

```c
static int cryptomgr_probe(void *data)
{
	struct cryptomgr_param *param = data;
	struct crypto_template *tmpl;
	int err = -ENOENT;

	tmpl = crypto_lookup_template(param->template);
	if (!tmpl)
		goto out;

	do {
		err = tmpl->create(tmpl, param->tb);
	} while (err == -EAGAIN && !signal_pending(current));

	crypto_tmpl_put(tmpl);

out:
	param->larval->adult = ERR_PTR(err);
	param->larval->alg.cra_flags |= CRYPTO_ALG_DEAD;
	complete_all(&param->larval->completion);
	crypto_alg_put(&param->larval->alg);
	kfree(param);
	module_put_and_kthread_exit(0);
}
```

要点:

- `cryptomgr_schedule_probe()` 解析 larval 名字,构造 `param->tb[]` 和 `param->template`;
- `tmpl->create()` 可能返回 `-EAGAIN`(底层算法正在加载),此时重试直到成功或被信号打断;
- 无论成功失败,最后都 `complete_all()` 唤醒等待者,并把 larval 标记为 `CRYPTO_ALG_DEAD`。

### 4.8 `alg_test()`(`crypto/testmgr.c:5619`)

```c
int alg_test(const char *driver, const char *alg, u32 type, u32 mask)
{
	int i, j, rc;

	if (!fips_enabled && notests) {
		printk_once(KERN_INFO "alg: self-tests disabled\n");
		return 0;
	}

	DO_ONCE(testmgr_onetime_init);

	if ((type & CRYPTO_ALG_TYPE_MASK) == CRYPTO_ALG_TYPE_CIPHER) {
		char nalg[CRYPTO_MAX_ALG_NAME];

		if (snprintf(nalg, sizeof(nalg), "ecb(%s)", alg) >= sizeof(nalg))
			return -ENAMETOOLONG;

		i = alg_find_test(nalg);
		if (i < 0)
			goto notest;

		if (fips_enabled && !alg_test_descs[i].fips_allowed)
			goto non_fips_alg;

		rc = alg_test_cipher(alg_test_descs + i, driver, type, mask);
		goto test_done;
	}

	i = alg_find_test(alg);
	j = alg_find_test(driver);
	if (i < 0 && j < 0)
		goto notest;
	/* ... */
}
```

要点:

- 单块 cipher 没有直接的测试向量,`alg_test()` 把它包装成 `ecb(<alg>)` 来测试;
- 先按标准名 `alg` 找测试向量,再按驱动名 `driver` 找;
- FIPS 模式下拒绝 `fips_allowed == false` 的算法;
- `notests` 模块参数可关闭非 FIPS 模式下的自测。

## 5. 配置与开关

| Kconfig 选项 | 作用 | 影响 |
| ------------ | ---- | ---- |
| `CONFIG_CRYPTO` | Crypto API 根开关 | 编译 `crypto/api.o`、`crypto/cipher.o` |
| `CONFIG_CRYPTO_ALGAPI` / `CRYPTO_ALGAPI2` | 算法 API 层 | `crypto/algapi.o`、`scatterwalk.o`、`proc.o`;`ALGAPI` 会 select `ALGAPI2` |
| `CONFIG_CRYPTO_MANAGER` / `CRYPTO_MANAGER2` | 算法管理器 | `cryptomgr.o`(`algboss.o` + `testmgr.o`);`MANAGER2` 是 `MANAGER` 的内部依赖,负责实例化与自测 |
| `CONFIG_CRYPTO_SELFTESTS` | 启用自测 | 注册/分配时运行 `alg_test()`;依赖 `EXPERT` |
| `CONFIG_CRYPTO_SELFTESTS_FULL` | 完整自测向量 | 开发/发布前测试用,生产内核建议关闭 |
| `CONFIG_CRYPTO_FIPS` | FIPS 200 合规 | 提供 `fips=1`、`/proc/sys/crypto/*`;依赖 `CRYPTO_DRBG=y && CRYPTO_SELFTESTS` |
| `CONFIG_CRYPTO_USER` | Netlink 配置 | `crypto/crypto_user.o`;提供 `CRYPTO_MSG_*` |
| `CONFIG_CRYPTO_USER_API` | AF_ALG 用户态接口 | `crypto/af_alg.o`;`_HASH`/`_SKCIPHER`/`_RNG`/`_AEAD` 分别编译 `algif_*.o` |
| `CONFIG_CRYPTO_SKCIPHER` / `CRYPTO_SKCIPHER2` | skcipher API | `crypto/skcipher.o`、`lskcipher.o` |
| `CONFIG_CRYPTO_HASH` / `CRYPTO_HASH2` | ahash/shash API | `crypto/ahash.o`、`shash.o` |
| `CONFIG_CRYPTO_AEAD` / `CRYPTO_AEAD2` | AEAD API | `crypto/aead.o`、`geniv.o` |
| `CONFIG_CRYPTO_AKCIPHER` / `CRYPTO_AKCIPHER2` | 公钥加密 API | `crypto/akcipher.o` |
| `CONFIG_CRYPTO_KPP` / `CRYPTO_KPP2` | 密钥协商 API | `crypto/kpp.o` |
| `CONFIG_CRYPTO_SIG` / `CRYPTO_SIG2` | 签名 API | `crypto/sig.o` |
| `CONFIG_CRYPTO_RNG` / `CRYPTO_RNG2` | RNG API | `crypto/rng.o` |
| `CONFIG_CRYPTO_ACOMP` / `CRYPTO_ACOMP2` | 异步压缩 API | `crypto/acompress.o`、`scompress.o` |
| `CONFIG_CRYPTO_SIMD` | SIMD 包装 | `crypto/simd.o` |
| `CONFIG_CRYPTO_CRYPTD` | cryptd 异步包装 | `crypto/cryptd.o` |
| `CONFIG_CRYPTO_PCRYPT` | pcrypt 并行 | `crypto/pcrypt.o` |
| `CONFIG_CRYPTO_ENGINE` | 硬件引擎队列 | `crypto/crypto_engine.o` |
| `CONFIG_ASYNC_CORE` 等 | async_tx | `crypto/async_tx/*.o` |
| `CONFIG_CRYPTO_KRB5` / `CRYPTO_KRB5ENC` | Kerberos | `crypto/krb5/*.o`、`crypto/krb5enc.o` |

## 6. 与其他模块的交互

Crypto 子系统在内核中的直接消费者非常多,按子系统归纳如下:

1. **块层**:`dm-crypt` 用 skcipher/aead 做全盘加密;`blk-crypto` 用 skcipher 做内联加密的 fallback。两者都通过 `crypto_alloc_skcipher()`/`crypto_alloc_aead()` 按名字申请算法。详见 [block/10-block-crypto.md](../block/10-block-crypto.md)。
2. **网络**:IPsec 的 ESP 用 aead(如 `gcm(aes)`、`rfc4106(gcm(aes))`)或 skcipher + authenc;TLS 用 aead/ahash;WireGuard 用 `chacha20poly1305`;WPA/Bluetooth 用 AES-ECB/CBC/CMAC。网络子系统还通过 `crypto_alloc_*()` 的 `type/mask` 要求异步实现(如 `CRYPTO_ALG_ASYNC`)。
3. **安全**:模块签名、kexec 度量、IMA/EVM 用 `asymmetric_keys/` 解析 X.509/PKCS#7,并用 `crypto_sig`/`akcipher` 验证签名;keyring 保存非对称密钥;`x509_load_certificate_list` 从 blob 加载证书。
4. **文件系统**:`fscrypt` 用 skcipher/aead/essiv;`erofs`/`squashfs` 用 acomp 压缩;`btrfs` 用 crc32c/sha256 校验;`zswap` 用 acomp 压缩;`ntfs3`/`exfat` 等也可能用 crypto 做校验。
5. **内核基础设施**:`drivers/char/random.c` 的 `get_random_bytes()` 与 crypto RNG 互补;`kexec`、`module` 的签名验证依赖 `asymmetric_keys`;`AF_ALG` 依赖 socket 层。
6. **架构加速**:`arch/x86/crypto/`(AES-NI、VAES、GFNI、PCLMULQDQ)、`arch/arm64/crypto/`(Crypto Extensions、NEON)、`arch/riscv/crypto/`(向量)、`arch/s390/crypto/`(CPACF)等通过 `crypto_register_*()` 注册高优先级实现;`drivers/crypto/` 下还有 Intel QAT、AMD CCP、Hisilicon、Marvell、 inside Secure 等硬件驱动。
7. **`lib/crypto`**:当 Crypto API 不可用(早期启动、原子上下文、不能分配内存)时,内核代码可以直接调用 `lib/crypto/` 中的底层原语(如 `sha256()`、`aes_expandkey()`、`chacha20poly1305()`);`include/crypto/*.h` 中有一部分 API 是给 `lib/crypto` 用户使用的,不走 `crypto_alloc_*()`。

## 7. 参考资料

- `Documentation/crypto/intro.rst` — Crypto API 简介
- `Documentation/crypto/architecture.rst` — 架构、模板、同步/异步
- `Documentation/crypto/api-intro.rst`、`api-skcipher.rst`、`api-aead.rst`、`api-digest.rst`、`api-akcipher.rst`、`api-kpp.rst`、`api-rng.rst`、`api-sig.rst` — 各类型 API
- `Documentation/crypto/api-samples.rst` — 使用示例
- `Documentation/crypto/devel-algos.rst` — 算法开发指南
- `Documentation/crypto/userspace-if.rst` — AF_ALG 用户态接口
- `Documentation/crypto/asymmetric-keys.rst` — 非对称密钥
- `Documentation/crypto/async-tx-api.rst`、`crypto_engine.rst`、`krb5.rst` — 异步、引擎、Kerberos
- `Documentation/crypto/libcrypto*.rst` — `lib/crypto` 库接口
- 本系列文档:[01-crypto-core.md](./01-crypto-core.md)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)、[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[05-crypto-aead.md](./05-crypto-aead.md)、[06-crypto-asymmetric.md](./06-crypto-asymmetric.md)、[07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md)、[08-crypto-rng.md](./08-crypto-rng.md)、[09-crypto-acomp.md](./09-crypto-acomp.md)、[10-crypto-async.md](./10-crypto-async.md)、[11-crypto-krb5.md](./11-crypto-krb5.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)
- 相关文档:[block/10-block-crypto.md](../block/10-block-crypto.md)(内联加密)、[arch/x86/01-bpf-jit.md](../arch/x86/01-bpf-jit.md)(BPF JIT,非 crypto 但同属代码生成)
