# 08 随机数生成:Crypto API 的 RNG 前端、Jitterentropy 熵源与 DRBG

> **对应源码**:`crypto/rng.c`、`crypto/drbg.c`、`crypto/jitterentropy.c`、`crypto/jitterentropy-kcapi.c`、`crypto/jitterentropy-testing.c`、`crypto/jitterentropy.h`、`include/crypto/rng.h`、`include/crypto/internal/rng.h`、`crypto/Kconfig`、`crypto/Makefile`
> **内核版本**:v7.3.9

## 1. 概述

Crypto 子系统的随机数生成器(random number generator,RNG)前端很小:`crypto/rng.c` 一共 245 行,负责 `struct rng_alg` 的注册、`struct crypto_rng` 句柄的分配/复位/取数,外加一个给 FIPS 模式用的"默认 RNG"。本树中通过这套前端注册的算法只有两个:`stdrng`(`crypto/drbg.c`,NIST SP800-90A 的 DRBG,确定性随机比特生成器)和 `jitterentropy_rng`(`crypto/jitterentropy-kcapi.c` + `crypto/jitterentropy.c`,基于 CPU 执行时间抖动的非物理熵源,对应 NIST SP800-90B)。本篇覆盖 `crypto/rng.c` 的全部内容、Jitterentropy 的三个文件,以及 `crypto/drbg.c` 的 DRBG 内部机制(§7);§6 说明它与本篇的接口关系。

文件分工:

| 文件 | 角色 | 关键符号 |
| --- | --- | --- |
| `include/crypto/rng.h` | 消费者侧 API:`struct rng_alg`、`struct crypto_rng`、`crypto_stdrng_get_bytes()` 与一组 inline 包装 | `crypto_rng_generate()`(`:159`)、`crypto_rng_get_bytes()`(`:177`)、`crypto_rng_reset()`(`:199`)、`crypto_rng_seedsize()`(`:214`) |
| `include/crypto/internal/rng.h` | 提供者侧:注册函数原型、`crypto_rng_ctx()`、`crypto_rng_set_entropy()`、`crypto_del_default_rng()` 的空桩 | `:15`–`:36` |
| `crypto/rng.c` | RNG 前端本体:`crypto_type`、注册/注销、`crypto_rng_reset()`、默认 RNG | `crypto_rng_type`(`:84`)、`crypto_register_rng()`(`:184`)、`__crypto_stdrng_get_bytes()`(`:143`) |
| `crypto/jitterentropy.c` | 与用户态 jitterentropy-library 共享的"独立"核心(库版本 3.4.0,`:55`):噪声源、stuck 测试、APT/RCT 健康测试、熵池驱动、启动自检;必须以 `-O0` 编译(`:53`) | `jent_measure_jitter()`(`:519`)、`jent_gen_entropy()`(`:555`)、`jent_read_entropy()`(`:602`)、`jent_entropy_init()`(`:704`) |
| `crypto/jitterentropy-kcapi.c` | 内核胶水:内存分配器、高精度时钟、SHA3-256 调理函数、`struct rng_alg` 注册、模块初始化 | `jent_get_nstime()`(`:84`)、`jent_hash_time()`(`:102`)、`jent_read_random_block()`(`:155`)、`jent_alg`(`:263`) |
| `crypto/jitterentropy-testing.c` | 可选(`CONFIG_CRYPTO_JITTERENTROPY_TESTINTERFACE`)的 debugfs 原始时间戳采集接口 | `jent_raw_hires_entropy_store()`(`:255`)、`jent_testing_init()`(`:281`) |

三点先说清楚:

1. **RNG 前端的形态**:类型 `CRYPTO_ALG_TYPE_RNG`(0x0c,`include/linux/crypto.h:34`),算法描述 `struct rng_alg{generate, seed, set_ent, seedsize}`,句柄 `struct crypto_rng` 只包一个 `crypto_tfm`,**没有请求对象、没有异步**——`generate`/`seed` 直接同步返回结果。`crypto_rng_reset()` 调 `seed` 回调做实例化/重播种,`crypto_rng_get_bytes()` 调 `generate` 回调取数。
2. **两套随机数的分工**:内核常规随机数走 `drivers/char/random.c` 的 CRNG(`get_random_bytes()` 等),与 Crypto API 无关。RNG 前端只在两种场景被用到:(a)FIPS 模式下 `crypto_stdrng_get_bytes()` 改走 SP800-90A DRBG;(b)显式需要一个 DRBG 或熵源(DRBG 用 Jitterentropy 做种子熵源、AF_ALG 的 rng 类型、CAVP 测试)。`fips_enabled == 0` 时 `crypto_stdrng_get_bytes()` 就是 `get_random_bytes_wait()`(`include/crypto/rng.h:76`)。
3. **Jitterentropy 的位置**:它不是通用随机数源,而是 SP800-90C 意义下的**熵源**,输出直接作为 DRBG 的种子材料(`crypto/drbg.c:275`);它自己只做 SHA3-256 调理(conditioning,把带噪样本压缩成接近均匀的输出),不做 DRBG 式的拉伸,Kconfig 里也写明 "does not perform any cryptographic whitening"(`crypto/Kconfig:1130`)。

### 1.1 三个取随机数的入口

| 入口 | 实现 | 走哪里 | 典型调用者 |
| --- | --- | --- | --- |
| `get_random_bytes()` / `get_random_bytes_wait()` | `drivers/char/random.c`、`include/linux/random.h:126` | 内核 CRNG(ChaCha20),总是可用 | 绝大多数内核代码;`crypto_rng_reset()` 替需要种子的 RNG 取种子(`crypto/rng.c:40`);DRBG 的种子材料之一(`crypto/drbg.c:265`) |
| `crypto_alloc_rng(name)` + `crypto_rng_get_bytes()` | `crypto/rng.c:100`、`include/crypto/rng.h:177` | 指定名字的 `rng_alg`:`stdrng`(DRBG)或 `jitterentropy_rng` | DRBG(`crypto/drbg.c:457`,实例化时分配 `"jitterentropy_rng"`)、AF_ALG(`crypto/algif_rng.c:218`)、自测(`crypto/testmgr.c:3494`)、默认 RNG(`crypto/rng.c:113`) |
| `crypto_stdrng_get_bytes()` | `include/crypto/rng.h:76` | 非 FIPS:`get_random_bytes_wait()`;FIPS:`__crypto_stdrng_get_bytes()` → 默认 RNG(`"stdrng"`) | `crypto/ecc.c:1600`、`crypto/dh.c:391`(私钥)、`crypto/geniv.c:115`(IV salt)、`net/tipc/crypto.c:369`、`drivers/crypto/hisilicon/hpre/hpre_crypto.c:1334`、`drivers/crypto/intel/keembay/keembay-ocs-ecc.c:233` |

"需要密码学安全的随机字节"的内核代码应该用 `get_random_bytes()`(可能睡眠时用 `_wait` 变体)或 `crypto_stdrng_get_bytes()`(FIPS 合规路径),而不是自己 `crypto_alloc_rng()`——后者只用于明确需要一个可实例化、可重播种的 DRBG 对象的场合。

### 1.2 v7.3.9 与旧资料的差异

| 旧名/旧说法 | v7.3.9 实际情况 |
| --- | --- |
| `krng` 算法(包装 `get_random_bytes()` 的 Crypto API RNG) | 本树**没有任何地方注册 `krng`**:`rg '"krng"'` 只命中 `include/crypto/rng.h:104` 与 `crypto/algif_rng.c:97` 两处过期注释 |
| `crypto_rng_generate()`、`crypto_rng_get_bytes()`、`crypto_rng_seedsize()`、`crypto_free_rng()` 是 `crypto/rng.c` 导出的函数 | 全部是 `include/crypto/rng.h` 的 inline(`:159`、`:177`、`:214`、`:140`);`crypto/rng.c` 导出的只有 `crypto_rng_reset()`(`:51`)、`crypto_alloc_rng()`(`:104`)、`__crypto_stdrng_get_bytes()`(`:155`)、`crypto_del_default_rng()`(`:176`)和四个注册/注销函数;旧资料中的 `crypto_has_stdrng()` 本树不存在 |
| 旧版 jitterentropy 文档里的初始化错误码 `JENT_EVARVAR`(5)、`JENT_ESTUCK`(8)、`JENT_EHASH`(11),以及"APT 只比较时间戳低 16 位(`JENT_APT_LSB`)" | 三个错误码只剩定义(`crypto/jitterentropy.c:117`、`:120`、`:123`),`jent_entropy_init()` 不会返回它们;`JENT_APT_LSB`/`JENT_APT_WORD_MASK`(`:98`–`:99`)定义了但未使用,APT 比较的是完整的 64 位时间差(`:334`) |
| 旧版 `crypto/drbg.c` 同时提供 CTR_DRBG、HMAC_DRBG、Hash_DRBG,算法名如 `drbg_nopr_ctr_aes256`、`drbg_nopr_sha256` | 本树只实现 HMAC-SHA512,唯一算法名 `drbg_nopr_hmac_sha512`(`crypto/drbg.c:577`);`rg -n 'ctr' crypto/drbg.c` 只命中 `reseed_ctr`, `rg -n 'hash' crypto/drbg.c` 无命中,详见 §7.1 |

## 2. 关键数据结构

### 2.1 `struct rng_alg`(`include/crypto/rng.h:45`)

```c
struct rng_alg {
	int (*generate)(struct crypto_rng *tfm,
			const u8 *src, unsigned int slen,     /* 附加数据,可为 NULL */
			u8 *dst, unsigned int dlen);
	int (*seed)(struct crypto_rng *tfm, const u8 *seed, unsigned int slen);
	void (*set_ent)(struct crypto_rng *tfm, const u8 *data, unsigned int len);  /* 仅测试用 */
	unsigned int seedsize;                           /* 调用者必须提供的种子长度;0 = 算法自取 */
	struct crypto_alg base;
};
```

本树只有两个实例,字段取值对照:

| 字段 | 含义 | `stdrng`(`crypto/drbg.c:575`) | `jitterentropy_rng`(`crypto/jitterentropy-kcapi.c:263`) |
| --- | --- | --- | --- |
| `generate` | `crypto_rng_generate()`/`crypto_rng_get_bytes()` 的后端 | `drbg_kcapi_generate`,`src/slen` 作为 SP800-90A 的 additional input | `jent_kcapi_random`,**忽略** `src/slen` |
| `seed` | `crypto_rng_reset()` 的后端 | `drbg_kcapi_seed`:未实例化则 instantiate,已实例化则 reseed(`:440`);`seed` 被当作 personalization string(`:430`) | `jent_kcapi_reset`:空操作,返回 0 |
| `set_ent` | `crypto_rng_set_entropy()` 的后端,CAVP 测试注入固定熵 | `drbg_kcapi_set_entropy`(`:418`) | 未设置,注册时填入空函数 `rng_default_set_ent`(`crypto/rng.c:179`、`:196`) |
| `seedsize` | 调用者需提供的种子长度 | 0(DRBG 在 `seed` 回调里自己取熵) | 0 |
| `base.cra_name` / `cra_driver_name` | 查找用的通用名/驱动名 | `stdrng` / `drbg_nopr_hmac_sha512` | 同为 `jitterentropy_rng` |
| `base.cra_priority` | 同名算法的选择依据 | 201;FIPS 下 `+2000`(`crypto/drbg.c:601`),保证请求 `"stdrng"` 一定命中它 | 100 |
| `base.cra_ctxsize` | tfm 上下文大小 | `sizeof(struct drbg_state)` | `sizeof(struct jitterentropy)` |
| `base.cra_init` / `cra_exit` | tfm 构造/析构 | `drbg_kcapi_init` / `drbg_kcapi_exit` | `jent_kcapi_init` / `jent_kcapi_cleanup` |
| `base.cra_type` | 类型前端 | 两者都不填,由 `crypto_register_rng()` 写成 `&crypto_rng_type`(`crypto/rng.c:191`) | 同左 |

### 2.2 `struct crypto_rng` 与句柄内存布局

`include/crypto/rng.h:58`:

```c
struct crypto_rng {
	struct crypto_tfm base;
};
```

`crypto_rng_type.tfmsize = offsetof(struct crypto_rng, base)` = 0(`crypto/rng.c:96`),所以 `crypto_alloc_rng()` 返回的指针**就是** `struct crypto_tfm`,`crypto_rng_tfm(tfm)` 是恒等映射(`:113`);算法上下文(`cra_ctxsize`)紧随其后,`crypto_rng_ctx()`(`include/crypto/internal/rng.h:29`)返回 `crypto_tfm_ctx(&tfm->base)`:

```text
mem ──► ┌──────────────────────────────┐ ◄─ crypto_alloc_rng() 返回的 struct crypto_rng *
        │ struct crypto_tfm            │    (tfmsize = 0,所以它就是 crypto_tfm;__crt_alg → rng_alg.base,fb = 自身)
        ├──────────────────────────────┤ ◄─ crypto_rng_ctx(tfm):jitterentropy_rng 为 struct jitterentropy,stdrng 为 struct drbg_state
        │ 算法上下文(cra_ctxsize)     │
        └──────────────────────────────┘
```

`crypto_rng_type.init_tfm = crypto_rng_init_tfm()`(`crypto/rng.c:53`)只 `return 0`,**不设 `tfm->exit`**;于是 `crypto_create_tfm_node()` 在它之后调用算法的 `cra_init`(`crypto/api.c:518`),`crypto_destroy_tfm()` 调用 `cra_exit`(`:626`)并以 `kfree_sensitive()` 清零释放整块内存。这就是两个 RNG 算法都用 `.cra_init/.cra_exit` 而不是 `init_tfm/exit_tfm` 的原因(机制见 [01-crypto-core.md §3.6](./01-crypto-core.md))。

### 2.3 `struct crypto_type crypto_rng_type`(`crypto/rng.c:84`)

| 字段 | 取值 | 效果 |
| --- | --- | --- |
| `extsize` | `crypto_alg_extsize`(`crypto/algapi.c:1053`) | `cra_ctxsize` 再按 `cra_alignmask` 补齐;两个 RNG 算法的 `alignmask` 都是 0 |
| `init_tfm` | `crypto_rng_init_tfm` | 空操作,见 §2.2 |
| `show` | `crypto_rng_show`(`:77`,`CONFIG_PROC_FS`) | `/proc/crypto` 输出 `type : rng` 与 `seedsize : N` |
| `report` | `crypto_rng_report`(`:65`,`CONFIG_CRYPTO_USER`) | Netlink `CRYPTOCFGA_REPORT_RNG`,载荷 `struct crypto_report_rng{char type[64]; unsigned int seedsize;}`(`include/uapi/linux/cryptouser.h:194`),`type = "rng"` |
| `maskclear` / `maskset` / `type` | `~0x0f` / `0x0f` / `0x0c` | 调用者 `type/mask` 的类型位被前端覆盖;`maskset` 覆盖全部 4 个类型位,只有类型恰为 `CRYPTO_ALG_TYPE_RNG` 的算法能通过 |
| `tfmsize` / `algsize` | 0 / `offsetof(struct rng_alg, base)` | 见 §2.2;`algsize` 供 `CRYPTO_ALG_DUP_FIRST` 复制算法结构(本树无 RNG 使用该标志) |

### 2.4 默认 RNG 的全局状态(`crypto/rng.c:26`–`:28`)

- `crypto_default_rng_lock`(mutex):保护下面两个变量。首次分配在锁内完成 `crypto_alloc_rng()` + `crypto_rng_reset()`,两者都可睡眠(`GFP_KERNEL`、`get_random_bytes_wait()`),所以用 mutex 而不是 spinlock。
- `crypto_default_rng`:`"stdrng"` 的 `crypto_rng` 句柄,懒加载;只在 `crypto_del_default_rng()` 中释放。
- `crypto_default_rng_refcnt`:当前正通过 `__crypto_stdrng_get_bytes()` 使用默认 RNG 的调用者数。`crypto_put_default_rng()` 只减计数(`:139`),**减到零也不释放**。

### 2.5 `struct rand_data`(`crypto/jitterentropy.c:64`)—— Jitterentropy 熵收集器

| 字段 | 含义 |
| --- | --- |
| `hash_state`(`:71`) | 熵池:调用者提供的 `struct sha3_ctx`,由 `jent_hash_time()` 吸收、`jent_read_random_block()` 挤出;标注 SENSITIVE |
| `prev_time` / `last_delta` / `last_delta2`(`:72`–`:74`) | 上一次时间戳、上一次时间差、上一次时间差之差;stuck 测试用它们算高阶导数 |
| `flags` / `osr`(`:76`–`:77`) | 初始化标志(本树恒为 0:`JENT_DISABLE_MEMORY_ACCESS`(`:109`)只被 `:664` 检查、无人设置);过采样率(oversampling rate),每个输出块采集 `(DATA_SIZE_BITS + 安全余量) × osr` 个样本,`osr == 0` 时取 1(`:681`) |
| `mem` / `memlocation` / `memblocks` / `memblocksize` / `memaccessloops`(`:82`–`:88`) | 内存访问噪声源的工作区:`CONFIG_CRYPTO_JITTERENTROPY_MEMORY_BLOCKS × _BLOCKSIZE` 字节(默认 64 × 32 = 2048 B,`JENT_MEMORY_SIZE`,`:79`);每次测量在 `memaccessloops`(128)+ 随机 1..128 次循环里对工作区"读-改-写"一个字节,指针步长 `memblocksize − 1` 回绕 |
| `rct_count`(`:91`) | 重复计数测试(Repetition Count Test,RCT)的连续 stuck 计数;失败后置 `(unsigned int)-1` |
| `apt_cutoff` / `apt_cutoff_permanent`(`:94`–`:95`) | 自适应比例测试(Adaptive Proportion Test,APT)的间歇/永久失败阈值,按 `osr` 查表(`:176`–`:181`) |
| `apt_observations` / `apt_count` / `apt_base`(`:100`–`:102`) | APT 窗口内观测数(窗口 `JENT_APT_WINDOW_SIZE = 512`)、与基准值相同的次数、基准值 |
| `health_failure`(`:103`) | 位掩码:`JENT_RCT_FAILURE = 1`、`JENT_APT_FAILURE = 2`(间歇),永久失败位在 bit 16 及以上(`JENT_PERMANENT_FAILURE_SHIFT`,`:128`–`:131`) |
| `apt_base_set`(`:105`) | APT 基准是否已建立 |

### 2.6 错误码与健康测试位(`crypto/jitterentropy.c:114`–`:131`)

| 常量 | 值 | 谁返回 |
| --- | --- | --- |
| `JENT_ENOTIME` | 1 | `jent_entropy_init()`:时间戳为 0,平台没有可用计数器 |
| `JENT_ECOARSETIME` | 2 | `jent_entropy_init()`:连续两次读数的时间差为 0,分辨率不够 |
| `JENT_ENOMONOTONIC` | 3 | `jent_entropy_init()`:时间倒退超过 3 次 |
| `JENT_EVARVAR` / `JENT_ESTUCK` / `JENT_EHASH` | 5 / 8 / 11 | 本树无返回点(库历史遗留) |
| `JENT_EHEALTH` / `JENT_ERCT` | 9 / 10 | `jent_entropy_init()`:自检期间 APT / RCT 失败(仅 FIPS 下可能,见 §3.6) |
| `JENT_EMEM` | 12 | `jent_entropy_init()`:分配临时收集器失败 |
| `JENT_RCT_FAILURE` / `JENT_APT_FAILURE` | 1 / 2 | `health_failure` 的间歇失败位:重跑自检通过后清除,`jent_read_entropy()` 返回 −2 |
| `JENT_RCT_FAILURE_PERMANENT` / `JENT_APT_FAILURE_PERMANENT` | `1<<16` / `2<<16` | 永久失败位:实例报废,`jent_read_entropy()` 返回 −3 |

### 2.7 `struct jitterentropy`(`crypto/jitterentropy-kcapi.c:175`)—— tfm 上下文

```c
struct jitterentropy {
	struct mutex jent_lock;               /* 串行化对同一 tfm 的 generate */
	struct rand_data *entropy_collector;  /* jent_entropy_collector_alloc() 的结果,含噪声工作区 */
	struct sha3_ctx hash_state;           /* 熵池;rand_data->hash_state 指向这里 */
};
```

每个 `crypto_alloc_rng("jitterentropy_rng")` 都得到一份独立的收集器与熵池(`cra_init = jent_kcapi_init`,`:195`),不同句柄之间不共享状态,也没有跨实例锁;`cra_exit = jent_kcapi_cleanup`(`:181`)在锁内清零哈希状态并释放收集器。

### 2.8 `struct jent_testing`(`crypto/jitterentropy-testing.c:17`)

`jent_testing_rb[1024]`(u64 环形缓冲,`JENT_TEST_RINGBUFFER_SIZE = 1<<10`)、`rb_reader`(读者索引,受 `lock` 保护)、`rb_writer`(atomic 写者计数,只增不减,用作索引时 `& (1024 − 1)`)、`jent_testing_enabled`(是否允许运行期采集)、`lock`(spinlock,`irqsave`)、`read_wait`(读者等待新样本的等待队列)。全树只有一个实例 `jent_raw_hires`(`:248`),静态初始化。

## 3. 核心流程

### 3.1 注册:`crypto_register_rng()`(`crypto/rng.c:184`)

```text
crypto_register_rng(alg)                                         crypto/rng.c:184
  ├─ :188 alg->seedsize > PAGE_SIZE / 8 → -EINVAL
  ├─ :191 base->cra_type = &crypto_rng_type                      /proc/crypto、Netlink、crypto_create_tfm_node 都靠它
  ├─ :192 base->cra_flags &= ~TYPE_MASK; |= CRYPTO_ALG_TYPE_RNG  调用者写错的类型位被纠正
  ├─ :196 !alg->set_ent → rng_default_set_ent                    空函数
  └─ crypto_register_alg(base)                                   crypto/algapi.c:430(见 01 篇 §3.1)
       └─ CONFIG_CRYPTO_SELFTESTS:测试 larval → cryptomgr_test → alg_test(driver, ...)
            ├─ "drbg_nopr_hmac_sha512" → alg_test_drbg,CAVP 向量,fips_allowed = 1(crypto/testmgr.c:4648)
            └─ "jitterentropy_rng"    → alg_test_null,fips_allowed = 1(crypto/testmgr.c:5025)
crypto_register_rngs(algs, count)  :208  逐个注册,任一失败则 crypto_unregister_rngs() 回滚已注册者
crypto_unregister_rngs(algs, count) :224  逆序注销
```

要点:

- 类型位由 `crypto_register_rng()` 强制写入;`crypto_check_alg()`(`crypto/algapi.c:32`)的通用条件(名字非空、`alignmask` 为 2ⁿ−1、`priority ≥ 0` 等)照常适用,而 `cra_type` 非空使它走类型化算法的分支,不再套用单块 cipher 的额外限制(`:50`)。
- `jitterentropy_rng` 真正的"自测"不在 testmgr 里:`jent_mod_init()` 在注册**之前**先跑一次 `jent_entropy_init()` 启动自检(§3.7),通过才 `crypto_register_rng()`(`crypto/jitterentropy-kcapi.c:287`–`:299`);`alg_test_null` 只是让它拿到 `TESTED` 位。`fips_allowed = 1` 使 FIPS 模式下它不会被降级为 `CRYPTO_ALG_FIPS_INTERNAL`(见 [01-crypto-core.md §3.7](./01-crypto-core.md))。
- 两个算法都用 `MODULE_ALIAS_CRYPTO()` 登记模块别名(`include/crypto/algapi.h:45`,同时生成 `name` 与 `crypto-name`):`crypto/drbg.c:616`(`stdrng`、`drbg_nopr_hmac_sha512`)、`crypto/jitterentropy-kcapi.c:314`。`crypto_alloc_rng("stdrng")` 找不到时会 `request_module("crypto-stdrng")`,`crypto_alloc_rng("jitterentropy_rng")` 同理。
- 本树没有硬件 RNG 走 Crypto API 注册:`struct rng_alg` 的实例只有 `crypto/drbg.c` 与 `crypto/jitterentropy-kcapi.c` 两处;硬件随机数走 `drivers/char/hw_random/` 框架,与本篇无关。

### 3.2 分配、使用与释放

```text
crypto_alloc_rng("jitterentropy_rng", 0, 0)              crypto/rng.c:100
  └─ crypto_alloc_tfm() → crypto_alloc_tfm_node()         crypto/api.c:573
       ├─ crypto_find_alg():type/mask 低 4 位被 crypto_rng_type 覆盖为 0x0c / 0x0f   crypto/api.c:535
       ├─ crypto_create_tfm_node():kzalloc(0 + sizeof(crypto_tfm) + extsize)       crypto/api.c:495
       │    ├─ crypto_rng_init_tfm()  返回 0,不设 tfm->exit
       │    └─ cra_init = jent_kcapi_init():mutex_init、sha3_256_init(hash_state)、
       │         jent_entropy_collector_alloc(CONFIG_CRYPTO_JITTERENTROPY_OSR, 0, &hash_state)
       │         失败 → jent_kcapi_cleanup() 后返回 -ENOMEM
       └─ 返回 mem(== struct crypto_rng *)
crypto_rng_get_bytes(tfm, buf, len) → crypto_rng_generate(tfm, NULL, 0, buf, len) → rng_alg->generate   rng.h:177 / :159
crypto_rng_reset(tfm, seed, slen)                                                                   crypto/rng.c:30,见 §3.3
crypto_free_rng(tfm) → crypto_destroy_tfm(mem, tfm):cra_exit → jent_kcapi_cleanup;kfree_sensitive   rng.h:140 / api.c:617
```

`jent_entropy_collector_alloc()`(`crypto/jitterentropy.c:654`)在分配后立刻调一次 `jent_gen_entropy()` 预填熵池(`:692`),所以 `jent_kcapi_init()` 返回时熵池已经吸收了一批样本、`prev_time` 也已预热;`jent_kcapi_cleanup()` 再对 `hash_state` 做 `memzero_explicit()`,收集器经 `jent_entropy_collector_free()`(`:697`)用 `kvfree_sensitive()`/`kfree_sensitive()` 清零释放。

### 3.3 `crypto_rng_reset()` 与"种子"的两种语义

`crypto_rng_reset()`(`crypto/rng.c:30`)只做一件事:必要时替调用者准备种子,然后调 `alg->seed()`:

- `seed != NULL`:原样传给 `seed` 回调,长度应为 `seedsize`(DRBG 把它当 personalization string,`crypto/drbg.c:430`)。
- `seed == NULL && slen != 0`:`kmalloc(slen)` + `get_random_bytes_wait(buf, slen)`(`:40`,等 CRNG 就绪)后传入,最后 `kfree_sensitive(buf)`(`:48`)。
- `seed == NULL && slen == 0`:不取随机数,直接 `seed(tfm, NULL, 0)`——两个算法 `seedsize` 都是 0,所以默认 RNG 的 `crypto_rng_reset(rng, NULL, crypto_rng_seedsize(rng))`(`:118`)走的正是这条路,DRBG 在回调里自己取熵(内核 CRNG + Jitterentropy)。

Jitterentropy 的 `seed` 回调是空操作:它的"种子"就是采集到的时间抖动,调用者无从提供,`crypto_rng_reset()` 对它没有效果。

### 3.4 默认 RNG 与 `crypto_stdrng_get_bytes()`(FIPS 路径)

```text
crypto_stdrng_get_bytes(buf, len)                           include/crypto/rng.h:76
  ├─ fips_enabled == 0 → get_random_bytes_wait(buf, len)      直接用内核 CRNG
  └─ fips_enabled != 0 → __crypto_stdrng_get_bytes()          crypto/rng.c:143
        ├─ crypto_get_default_rng()                            :106
        │    持 crypto_default_rng_lock:
        │    └─ 首次:crypto_alloc_rng("stdrng", 0, 0)  → "drbg_nopr_hmac_sha512"(FIPS 下优先级 2201)
        │              crypto_rng_reset(rng, NULL, 0)  → drbg_kcapi_seed → instantiate
        │       refcnt++
        ├─ crypto_rng_get_bytes(crypto_default_rng, buf, len)  不持默认 RNG 锁;DRBG 内部用 drbg_mutex
        └─ crypto_put_default_rng():refcnt--                   :136
```

默认 RNG 的生命周期只有两个出口:`rng_exit()`(`crypto/rng.c:233`,`rng.o` 作为模块卸载时)和 Netlink `CRYPTO_MSG_DELRNG`(`crypto/crypto_user.c:362(crypto_del_rng)`,需 `CAP_NET_ADMIN`),二者都调 `crypto_del_default_rng()`(`:158`):`refcnt != 0` 返回 `-EBUSY`,否则 `crypto_free_rng()` 并把指针清空;下一次 `__crypto_stdrng_get_bytes()` 再懒加载。

没有 `CONFIG_CRYPTO_DRBG` 时 `"stdrng"` 不存在,`crypto_get_default_rng()` 把 `crypto_alloc_rng()` 的负错误码(通常 `-ENOENT`)原样返回;而 `CONFIG_CRYPTO_FIPS` 本身依赖 `CRYPTO_DRBG=y`(`crypto/Kconfig:26`),所以 FIPS 下不会出现这种情况。

### 3.5 Jitterentropy:一个 32 字节输出块的生成

```text
jent_kcapi_random(tfm, src, slen, dst, dlen)                       kcapi.c:219
  └─ mutex_lock(&rng->jent_lock)                                     :226
     jent_read_entropy(ec, dst, dlen)                                jitterentropy.c:602
       └─ 每 32 字节(DATA_SIZE_BITS / 8):
            jent_gen_entropy(ec)                                     :555
              ├─ jent_measure_jitter(ec, NULL)     预热 prev_time    :563
              └─ while (!jent_health_failure(ec)):                    FIPS 下健康测试失败即退出
                   ├─ jent_measure_jitter(ec, NULL)                  :567   一次测量,见下
                   ├─ 返回 stuck → continue(不计入 k)
                   └─ ++k ≥ (256 + 64·[FIPS]) × osr → break           :574
            健康测试结果:永久失败 → -3;间歇失败 → jent_entropy_init(0, 0, NULL, ec) 重跑自检后 -2   :616–:637
            jent_read_random_block(pool, p, min(32, len))            kcapi.c:155
     mutex_unlock
  错误码转换:-3 → FIPS panic / 否则 -EFAULT;-2 → -EAGAIN;-1 → -EINVAL    :230–:250
```

一次测量 `jent_measure_jitter()`(`:519`)是整个 RNG 的心脏:

```text
jent_measure_jitter(ec, &delta)
  ├─ jent_memaccess(ec, 0)                     :465   噪声源 1:129..256 次"读-改-写"一个字节,步长 memblocksize−1 回绕
  ├─ jent_get_nstime(&time)                    kcapi.c:84  random_get_entropy()(x86: rdtsc)→ 为 0 则 ktime_get_ns()
  ├─ current_delta = jent_delta(prev_time, time); prev_time = time        :533  回绕安全的差值
  ├─ stuck = jent_stuck(ec, current_delta)     :322   APT + RCT + 三阶导数
  └─ jent_condition_data(ec, current_delta, stuck)   :422
       └─ jent_hash_time(pool, time, {rct_count, apt_observations, apt_count, apt_base}, 8, stuck)   kcapi.c:102
            ├─ 8 × {sha3_256_init; update(intermediary ‖ addtl); final}   ← 被计时的"工作循环":8 次 Keccak-f[1600]
            ├─ sha3_update(pool, intermediary, 32)
            └─ sha3_update(pool, stuck ? 0 : time, 8)                   stuck 样本的时间戳不入池,但入池长度不变
```

被测量的时间间隔是**上一次 `jent_get_nstime()` 到这一次之间执行的全部代码**:上一轮的 `jent_stuck()` + `jent_condition_data()`(8 次 Keccak 置换 + 熵池吸收)加上这一轮的 `jent_memaccess()`(在 2 KiB 的默认工作区上写 129..256 次)。设计意图是让这段时间同时受"执行时间抖动"和"访存等待状态"两类不可预测因素影响(见 `jent_memaccess()` 前的注释,`:440`–`:463`)。

输出块:`jent_read_random_block()`(`crypto/jitterentropy-kcapi.c:155`)对熵池 `sha3_final()` 挤出 32 字节,再 `sha3_256_init()` 重新初始化并把刚挤出的块吸收回去——熵池从不处于"已 final"状态,下一个输出块依赖之前的全部历史。`jent_read_entropy()` 按请求长度截断最后一块。

### 3.6 健康测试:APT 与 RCT(`crypto/jitterentropy.c:154`–`:366`)

两项测试对应 SP800-90B §4.4 的健康测试,本实现把它们做成**每个输出块期间持续统计**,由 `jent_health_failure()`(`:360`)汇总。关键前提:`jent_health_failure()` 在 `fips_enabled == 0` 时恒返回 0——非 FIPS 内核里计数器照常维护,但 `jent_gen_entropy()` 不会提前退出、`jent_read_entropy()` 不会返回 −2/−3、`jent_entropy_init()` 不会返回 `JENT_ERCT`/`JENT_EHEALTH`。

| 测试 | 输入 | 统计量 | 间歇失败阈值 | 永久失败阈值 | 何时清零 |
| --- | --- | --- | --- | --- | --- |
| stuck 测试(`:322`) | 时间差 `current_delta`(一阶)、`delta2 = current_delta − last_delta`(二阶)、`delta3 = delta2 − last_delta2`(三阶) | 三者任一为 0 → stuck | —(stuck 本身不是失败) | — | 非 stuck 样本使 `rct_count = 0` |
| RCT 重复计数测试(`:266`) | 每个样本是否 stuck | `rct_count`:一个输出块内连续 stuck 数 | `30 × osr`(α = 2⁻³⁰) | `60 × osr`(α = 2⁻⁶⁰) | 非 stuck 样本 |
| APT 自适应比例测试(`:219`) | 每个样本的完整 64 位 `current_delta` | 512 个观测的窗口内等于基准 `apt_base` 的次数 `apt_count` | `jent_apt_cutoff_lookup[osr−1]`:osr = 1 → 325,osr = 3 → 459 | `jent_apt_cutoff_permanent_lookup[osr−1]`:osr = 1 → 355,osr = 3 → 479 | 窗口满 512 后 `jent_apt_reset()`,以当前样本为新基准 |

阈值表的来源:`jent_apt_init()`(`:183`)按 `osr` 选表项,`osr ≥ 15` 取最后一项;注释(`:159`–`:175`)给出 APT 阈值的计算公式 `C = 2 + qbinom(1 − 2^(−30), 511, 2^(−1/osr))`,RCT 阈值来自 `C = ceil(−log₂(α)/H)`,`H = 1/osr`。超过阈值时的处理:

| 场景 | FIPS 下 | 非 FIPS 下 |
| --- | --- | --- |
| 采集期间 `apt_count`/`rct_count` 越过间歇阈值 | `health_failure \|= 1 或 2`;`jent_gen_entropy()` 的 `while` 立即退出,余下样本不再采集;`jent_read_entropy()` 调 `jent_entropy_init(0, 0, NULL, ec)` 重跑自检:通过 → 清间歇位、返回 −2(调用者可重试);自检又失败 → 置永久位、返回 −3 | 无影响,继续采集到满额 |
| 越过永久阈值 | `health_failure \|= 1<<16 或 2<<16`;`jent_read_entropy()` 返回 −3,实例报废——`jent_entropy_init()` 重用 ec 时只清间歇位(`:729`–`:730`),永久位保留 | 无影响 |
| `jent_kcapi_random()` 收到 −3 | `panic("Jitter RNG permanent health test failure")`(`crypto/jitterentropy-kcapi.c:239`):FIPS 140 模块的 SP800-90B 永久健康测试失败等价于模块错误 | `pr_err` + 返回 `-EFAULT`(`:242`) |
| 收到 −2 | `pr_warn_ratelimited("Reset Jitter RNG due to intermittent health test failure")` + `-EAGAIN`(`:245`–`:246`) | 不会发生 |

### 3.7 启动自检:`jent_entropy_init()`(`crypto/jitterentropy.c:704`)

```text
jent_entropy_init(osr, flags, hash_state, p_ec)
  ├─ p_ec == NULL:临时分配 jent_entropy_collector_alloc(osr, flags, hash_state),失败 → JENT_EMEM     (模块加载时)
  └─ p_ec != NULL:重置 APT(基准重新建立)、RCT,清间歇失败位,保留永久位                              (间歇失败后重试)
  for i in 0..1123:                                                  TESTLOOPCOUNT 1024 + CLEARCACHE 100(:757–:758)
     ├─ jent_measure_jitter(ec, &delta)                               样本顺便送入熵池
     ├─ start_time / end_time 为 0 → JENT_ENOTIME                      (:768)
     ├─ delta == 0 → JENT_ECOARSETIME                                 (:778)
     └─ i ≥ 100 且 end_time ≤ start_time → time_backwards++           预热 100 轮后才开始数倒退
  time_backwards > 3 → JENT_ENOMONOTONIC                              (:805)
  jent_health_failure(ec) → JENT_ERCT(RCT 位)或 JENT_EHEALTH           仅 FIPS 下可能
  临时 ec 则 jent_entropy_collector_free()
```

1024 个样本满足 SP800-90B 对启动测试的最少周期数;前 100 轮用来"弄脏"缓存与分支预测器,以测到最坏情况;允许 3 次时间倒退是为了容忍 NTP 校时对时钟的干扰。函数注释(`:733`–`:743`)明确不做统计检验:样本太少容易误报,且目标平台是当代硬件。

调用点:

- `jent_mod_init()`(`crypto/jitterentropy-kcapi.c:287`):`osr = CONFIG_CRYPTO_JITTERENTROPY_OSR`,`p_ec = NULL`,用栈上的临时熵池。失败时 FIPS 下 `panic()`,否则 `pr_info` 并返回 `-EFAULT`——**模块拒绝加载**(`:292`–`:297`)。
- `jent_read_entropy()` 间歇失败后(`:629`):重用真实 ec,自检数据同时进入真实熵池。

### 3.8 模块初始化与退出(`crypto/jitterentropy-kcapi.c:278`–`:309`)

```text
jent_mod_init()                                  模块 jitterentropy_rng = jitterentropy.o + jitterentropy-kcapi.o(Makefile:165)
  ├─ jent_testing_init()                         debugfs 目录(TESTINTERFACE 关闭时为空桩)
  ├─ jent_entropy_init(OSR, 0, &hash_state, NULL) 启动自检;失败 → FIPS panic / 非 FIPS -EFAULT
  └─ crypto_register_rng(&jent_alg)              此时算法才出现在 /proc/crypto
jent_mod_exit()
  ├─ jent_testing_exit()                         移除 debugfs
  └─ crypto_unregister_rng(&jent_alg)
```

内建时 DRBG 与 Jitterentropy 的 `module_init` 顺序由 `crypto/Makefile` 的链接顺序决定:`rng.o`(`:159`,没有 init 函数,只有 `module_exit`)→ `drbg.o`(`:160`)→ `jitterentropy_rng.o`(`:161`);它们互不依赖——DRBG 到第一次 `crypto_rng_reset()` 实例化时才 `crypto_alloc_rng("jitterentropy_rng")`(`crypto/drbg.c:457`),届时若模块尚未加载则按需 `request_module("crypto-jitterentropy_rng")`。

### 3.9 测试接口:`jitterentropy-testing.c`

`jent_get_nstime()` 每读一次时间戳就调 `jent_raw_hires_entropy_store(tmp)`(`crypto/jitterentropy-kcapi.c:99`)。`CONFIG_CRYPTO_JITTERENTROPY_TESTINTERFACE` 关闭时它是返回 0 的 inline 空桩(`crypto/jitterentropy.h:32`);打开时 `jitterentropy-testing.o` 随内核内建(`crypto/Makefile:166`),把原始 64 位时间戳写入环形缓冲,供特权进程经 debugfs 读取做 SP800-90B 统计分析。

```text
/sys/kernel/debug/jitterentropy_testing/jent_raw_hires    0400 只读(debugfs_create_file_unsafe,:283–:287)
jitterentropy_testing.boot_raw_hires_test = 0 | 1 | 2      模块参数,0644(:243–:247)
  0  无启动测试:每次 read() 期间开启运行期采集,read() 返回即关闭
  1  启动测试:不要求 enabled 直接采集;writer > 1024 后置 2 并停止
  2  启动测试完成:不采集,直到 read() 把它清为 0
```

- **运行期采集**(`boot == 0`):`jent_testing_reader()`(`:121`)进入时 `jent_testing_data_init()` 重置环并置 `enabled = 1`;有数据就按 u64 字拷出,没数据就 `wait_event_interruptible()` 等 RNG 产生新样本(没人用 RNG 时 `read()` 会阻塞,可被信号打断,`-ERESTARTSYS`);退出时 `jent_testing_fini()` 关闭采集。
- **启动测试**(`boot == 1`):`jent_testing_store()`(`:75`)不检查 `enabled`(`:80`),从第一次 `jent_get_nstime()`——也就是 `jent_mod_init()` 的启动自检——开始记录;存第二个样本时(`writer == 1`)打印 "One time data collection test enabled";`writer > 1024` 时置 `boot = 2`、`pr_warn_once` 并停止(`:89`–`:96`)。读者读完环内数据后把 `boot` 清为 0(`:143`–`:145`),之后转入普通运行期模式。
- `jent_testing_extract_user()`(`:180`)每次最多分配 `125 × sizeof(u64) + sizeof(u64)` 字节,按 ≤ 1000 字节分块拷到用户态;请求大于 256 字节时在 `need_resched()` 下主动 `schedule()`。Kconfig 明确警告:采集期间原始噪声暴露给读者,RNG 处于不安全模式(`crypto/Kconfig:1203`–`:1206`)。

## 4. 关键代码走读

### 4.1 `crypto/rng.c:30(crypto_rng_reset)` —— 种子的来源与清理

```c
int crypto_rng_reset(struct crypto_rng *tfm, const u8 *seed, unsigned int slen)
{
	u8 *buf = NULL;
	int err;

	if (!seed && slen) {                       /* :35 */
		buf = kmalloc(slen, GFP_KERNEL);
		if (!buf)
			return -ENOMEM;

		err = get_random_bytes_wait(buf, slen); /* :40:等 CRNG 就绪再取 */
		if (err)
			goto out;
		seed = buf;
	}

	err = crypto_rng_alg(tfm)->seed(tfm, seed, slen);   /* :46 */
out:
	kfree_sensitive(buf);                        /* :48:清零再释放 */
	return err;
}
```

- 三种参数组合的语义见 §3.3。`get_random_bytes_wait()` 返回值只可能是 `wait_for_random_bytes()` 的错误(被信号打断 `-ERESTARTSYS`),此时不调 `seed` 回调。
- 种子材料用 `kfree_sensitive()` 清零;`seed` 回调(DRBG)自己也把熵材料放在栈上并以 `memzero_explicit()` 擦除(`crypto/drbg.c:312`)。
- 对 `jitterentropy_rng`,`seed` 回调恒返回 0,这个函数等于空操作。

### 4.2 `crypto/rng.c:106(crypto_get_default_rng)` —— 懒加载、引用计数与"从不释放"

```c
	mutex_lock(&crypto_default_rng_lock);
	if (!crypto_default_rng) {
		rng = crypto_alloc_rng("stdrng", 0, 0);                 /* :113 */
		err = PTR_ERR(rng);
		if (IS_ERR(rng))
			goto unlock;

		err = crypto_rng_reset(rng, NULL, crypto_rng_seedsize(rng));   /* :118 */
		if (err) {
			crypto_free_rng(rng);
			goto unlock;
		}

		crypto_default_rng = rng;                                  /* :124 */
	}

	crypto_default_rng_refcnt++;                                  /* :127 */
```

- 整个分配+实例化在 mutex 内完成:两个并发调用者不会各建一份;代价是后来者要等首次实例化(含 DRBG 取熵、Jitterentropy 采集)结束。
- `"stdrng"` 的解析:`stdrng` 是 DRBG 的 `cra_name`,普通配置下唯一候选是 `drbg_nopr_hmac_sha512`(优先级 201),FIPS 下提到 2201(`crypto/drbg.c:601`),以免被别的同名实现抢占。
- `refcnt` 是"正在使用"的计数而非所有权:`crypto_put_default_rng()` 永不释放。释放只发生在 `crypto_del_default_rng()`:它要求 `refcnt == 0`,而 `__crypto_stdrng_get_bytes()` 的 get/put 与它都在同一把 mutex 下读写 `refcnt`,所以 Netlink `DELRNG` 不会释放一个正在生成中的句柄。对 `rng_exit()` 这条路径该检查基本是防御性的:能调用 `__crypto_stdrng_get_bytes()` 的模块都持有 `rng.o` 的模块引用,有调用者在运行时 `rng.o` 不会被卸载。
- 取数 `crypto_rng_get_bytes()` 在锁外进行,多个调用者可并发使用同一个 DRBG 句柄,由 DRBG 自己的 `drbg_mutex` 串行化。

### 4.3 `crypto/rng.c:184(crypto_register_rng)` —— 类型位纠正与 `set_ent` 默认值

```c
int crypto_register_rng(struct rng_alg *alg)
{
	struct crypto_alg *base = &alg->base;

	if (alg->seedsize > PAGE_SIZE / 8)             /* :188 */
		return -EINVAL;

	base->cra_type = &crypto_rng_type;             /* :191 */
	base->cra_flags &= ~CRYPTO_ALG_TYPE_MASK;
	base->cra_flags |= CRYPTO_ALG_TYPE_RNG;

	if (!alg->set_ent)
		alg->set_ent = rng_default_set_ent;    /* :196 */

	return crypto_register_alg(base);
}
```

- `seedsize` 上限 `PAGE_SIZE / 8`(4 KiB 页即 512 字节)同时限制了 `crypto_rng_reset()` 用 `kmalloc()` 取种子时的单次分配大小。
- `cra_type` 是类型前端:`/proc/crypto`(`crypto/proc.c:64`)、Netlink report(`crypto/crypto_user.c:112`)和 `crypto_create_tfm_node()` 都通过它分派;`crypto_rng_type.algsize` 让 `CRYPTO_ALG_DUP_FIRST` 复制时知道 `rng_alg` 的头部大小。
- `set_ent` 是测试专用后门:`crypto_rng_set_entropy()`(`include/crypto/internal/rng.h:34`)只被 `crypto/testmgr.c:3504`、`:3512` 调用,用于给 DRBG 注入 CAVP 向量的固定熵。Jitterentropy 不需要,注册时补一个空函数,`crypto_rng_alg(tfm)->set_ent` 就永远不会是 NULL。

### 4.4 `crypto/jitterentropy.c:322(jent_stuck)` —— 三阶导数,APT 先于 stuck 判定

```c
static int jent_stuck(struct rand_data *ec, __u64 current_delta)
{
	__u64 delta2 = jent_delta(ec->last_delta, current_delta);
	__u64 delta3 = jent_delta(ec->last_delta2, delta2);

	ec->last_delta = current_delta;
	ec->last_delta2 = delta2;

	/* 每个样本(不论是否 stuck)都先喂给 APT */
	jent_apt_insert(ec, current_delta);              /* :334 */

	if (!current_delta || !delta2 || !delta3) {      /* 任一阶导数为 0 */
		jent_rct_insert(ec, 1);                  /* RCT 记一个 stuck */
		return 1;
	}

	jent_rct_insert(ec, 0);                          /* 非 stuck 清 RCT */
	return 0;
}
```

- `jent_delta()`(`:300`)是模 2⁶⁴ 的 `next − prev`,计数器回绕也得到正确差值。
- "stuck"不只看时间差本身为 0(两次读数相同),还看时间差的变化为 0(计时器步进完全规律)以及变化的变为 0——分别对应一、二、三阶导数,比 SP800-90B 原始 RCT "相邻两个值相同"的判据更严,所以 `jent_rct_insert()` 前的注释称它为 "enhanced version of the Repetition Count Test"(`:244`–`:257`)。
- APT 看的是**全部**样本(含 stuck 的),输入是完整时间差而不是旧版的低 16 位;第一个样本只用来建立基准 `apt_base`(`:222`–`:227`),不计入观测数。
- RCT 越过阈值后 `rct_count = -1`(`:288`、`:291`):`unsigned int` 自增回绕到 0,下一次 stuck 计数从 0 重新开始;失败位则保留到 `jent_entropy_init()` 重置。

### 4.5 `crypto/jitterentropy.c:555(jent_gen_entropy)` 与 `:602(jent_read_entropy)` —— 采样次数与错误分级

```c
static void jent_gen_entropy(struct rand_data *ec)
{
	unsigned int k = 0, safety_factor = 0;

	if (fips_enabled)
		safety_factor = JENT_ENTROPY_SAFETY_FACTOR;   /* 64,仅 FIPS */

	/* priming of the ->prev_time value */
	jent_measure_jitter(ec, NULL);                      /* :563 */

	while (!jent_health_failure(ec)) {
		/* If a stuck measurement is received, repeat measurement */
		if (jent_measure_jitter(ec, NULL))         /* :567 */
			continue;

		if (++k >= ((DATA_SIZE_BITS + safety_factor) * ec->osr))   /* :574 */
			break;
	}
}
```

- 采样次数 `(256 + 64·[FIPS]) × osr`:假设每个样本至少含 `1/osr` 位最小熵,则 FIPS 下共 320 × osr 位,再经 SHA3-256 调理成 256 位;多出的 64 位是 `JENT_ENTROPY_SAFETY_FACTOR`,注释(`:133`–`:145`)解释为抵消调理函数输出碰撞带来的熵损失,使输出的每位最小熵 ≥ 1 − ε、ε ≤ 2⁻³²(SP800-90C 附录 A.4)。非 FIPS 下没有这个余量:256 × osr 位进、256 位出。
- 预热调用(`:563`)的结果被丢弃:距上次采集可能隔了很久,第一个差值不反映当前抖动。
- stuck 样本不计数但**仍被执行**(其时间戳以 0 入池),这就是 RCT 注释里说的 "output block will be calculated completely but discarded at the end"(`:254`–`:257`)。
- 非 FIPS 下 `jent_health_failure()` 恒为 0,循环必定采满;FIPS 下任何健康测试失败都会让循环提前退出。

`jent_read_entropy()`(`:602`)的错误分级:

```c
		jent_gen_entropy(ec);

		health_test_result = jent_health_failure(ec);
		if (health_test_result > JENT_PERMANENT_FAILURE_SHIFT) {   /* 含永久位 */
			/* 实例报废,调用者不应再用 */
			return -3;
		} else if (health_test_result) {                           /* 仅间歇位 */
			/* 重跑启动自检;失败则把间歇位升级为永久位 */
			if (jent_entropy_init(0, 0, NULL, ec)) {
				ec->health_failure &=
					JENT_RCT_FAILURE_PERMANENT |
					JENT_APT_FAILURE_PERMANENT;
				return -3;
			}

			return -2;
		}

		tocopy = min(DATA_SIZE_BITS / 8, len);                     /* 每块 32 字节 */
		jent_read_random_block(ec->hash_state, p, tocopy);
```

`> JENT_PERMANENT_FAILURE_SHIFT`(= 16)用来区分"只有 bit 0/1"与"含 bit 16 以上":间歇位是 1 和 2,永久位是 65536 和 131072。间歇失败后即便自检通过也返回 −2 而不是继续生成:本块不交付,调用者(DRBG)看到 `-EAGAIN` 自行决定重试。

### 4.6 `crypto/jitterentropy-kcapi.c:84(jent_get_nstime)` 与 `:102(jent_hash_time)` —— 时钟来源与被计时的循环

```c
void jent_get_nstime(__u64 *out)
{
	__u64 tmp = 0;

	tmp = random_get_entropy();            /* :88 */
	if (tmp == 0)
		tmp = ktime_get_ns();       /* :96 */

	*out = tmp;
	jent_raw_hires_entropy_store(tmp);     /* :99:测试钩子 */
}
```

- `random_get_entropy()` 是 `/dev/random` 用的同一个高精度计数器(`include/linux/timex.h:69`–`:87`):x86 为 `rdtsc()`,无 TSC 时退到 `random_get_entropy_fallback()`(`arch/x86/include/asm/timex.h:8`);通用定义是 `get_cycles()`,没有 `get_cycles()` 的架构直接用 `random_get_entropy_fallback()`——读当前 clocksource(`kernel/time/timekeeping.c:2975`),timekeeping 挂起或时钟未注册时返回 0。
- 返回 0 时改用 `ktime_get_ns()`;若连它也不可用,启动自检的 `JENT_ENOTIME`/`JENT_ECOARSETIME` 会把这样的平台挡在模块加载阶段。注释(`:76`–`:83`)特意说明"返回 0 时运行期测试会检测到并且不产生输出"。

```c
	for (j = 0; j < hash_loop_cnt; j++) {           /* SHA3_HASH_LOOP = 8 */
		sha3_256_init(&tmp_state);
		sha3_update(&tmp_state, intermediary, sizeof(intermediary));   /* 32 字节 */
		sha3_update(&tmp_state, addtl, addtl_len);                      /* 16 字节 */
		sha3_final(&tmp_state, intermediary);                           /* 填充 + 1 次 Keccak-f[1600] */
	}

	sha3_update(hash_state, intermediary, sizeof(intermediary));       /* 中间值入池 */

	if (stuck)                                                          /* :147 */
		time = 0;
	sha3_update(hash_state, (u8 *)&time, sizeof(__u64));                /* 时间戳入池 */
	memzero_explicit(intermediary, sizeof(intermediary));
```

- SHA3-256 的 rate 是 136 字节(`SHA3_256_BLOCK_SIZE`,`include/crypto/sha3.h:18`),每次迭代只吸收 48 字节,所以 `sha3_update()` 只做 XOR,`sha3_final()` 恰好做一次 Keccak 置换(`lib/crypto/sha3.c:233`–`:240`)——每轮迭代 = 一次置换,每个样本 8 次。这个循环存在的目的不是产出数据,而是给计时器一段确定会执行的密码学工作量;注释(`:112`–`:124`)把它称为 SP800-90A 意义上"不含熵的附加信息"。
- 熵池每个样本固定吸收 32 + 8 = 40 字节:stuck 样本的时间戳用 0 代替而不是省略,注释(`:132`–`:146`)解释这是为了遵守 SP800-90B §3.1.5 "调理函数每次输入长度相同"的要求。
- `addtl` 把 `rct_count`、`apt_observations`、`apt_count`、`apt_base` 四个健康测试计数器也带进哈希(`jent_condition_data()`,`crypto/jitterentropy.c:422`–`:435`),让中间值随测试状态变化。
- `kmsan_unpoison_memory(intermediary, ...)`(`:110`):KMSAN 会把第一轮迭代对未初始化 `intermediary` 的读取报为使用未初始化内存,而这些字节本来就只是"附加信息",所以显式标记为已初始化以消除报告。`tmp_state` 由 `sha3_final()` 清零(`include/crypto/sha3.h:196`–`:198`),`intermediary` 用完后 `memzero_explicit()`。

### 4.7 `crypto/jitterentropy-kcapi.c:155(jent_read_random_block)` —— 挤出后回灌

```c
	u8 jent_block[SHA3_256_DIGEST_SIZE];

	/* Obtain data from entropy pool and re-initialize it */
	sha3_final(hash_state, jent_block);              /* :161:填充、置换、拷出 32 字节、清零 ctx */
	sha3_256_init(hash_state);                       /* :162 */
	sha3_update(hash_state, jent_block, sizeof(jent_block));   /* :163:刚挤出的块立即吸收回去 */

	if (dst_len)
		memcpy(dst, jent_block, dst_len);

	memzero_explicit(jent_block, sizeof(jent_block));
```

- `sha3_final()` 会清零上下文,不重新初始化的话下一次 `sha3_update()` 会在已清零的 `digest_size`/`block_size` 上出错(`__sha3_update` 的 `WARN_ON_ONCE`,`lib/crypto/sha3.c:206`)。
- 把输出块吸收回去:新池状态由刚输出的块决定,下一个输出块依赖之前的全部样本,而不是从全零的空池开始只吸收新样本。
- 调用者一次请求超过 32 字节时,`jent_read_entropy()` 会为每 32 字节重新执行一遍完整的 `jent_gen_entropy()` 采集,而不是从一个块做密钥流拉伸——这是熵源与 DRBG 的本质区别。

### 4.8 `crypto/jitterentropy-kcapi.c:219(jent_kcapi_random)` —— 错误码到 errno 的映射

```c
	mutex_lock(&rng->jent_lock);

	ret = jent_read_entropy(rng->entropy_collector, rdata, dlen);

	if (ret == -3) {
		if (fips_enabled)                                   /* :238 */
			panic("Jitter RNG permanent health test failure\n");
		pr_err("Jitter RNG permanent health test failure\n");
		ret = -EFAULT;
	} else if (ret == -2) {
		pr_warn_ratelimited("Reset Jitter RNG due to intermittent health test failure\n");
		ret = -EAGAIN;
	} else if (ret == -1) {
		ret = -EINVAL;
	}

	mutex_unlock(&rng->jent_lock);
```

| `jent_read_entropy()` 返回 | 原因 | `generate` 返回 | DRBG 侧的处理(`crypto/drbg.c:275`–`:302`) |
| --- | --- | --- | --- |
| 0 | 成功 | 0 | 正常使用 |
| −3 | 永久健康测试失败 | FIPS:`panic()`;否则 `-EFAULT` | FIPS:实例化/reseed 失败;非 FIPS:改用双倍 CRNG 熵 |
| −2 | 间歇失败,已重跑自检 | `-EAGAIN` | FIPS:仅 reseed 时容忍(`!reseed \|\| ret != -EAGAIN` 则失败),首次实例化必须成功;非 FIPS:改用双倍 CRNG 熵 |
| −1 | `ec == NULL`(本树不会发生,`jent_kcapi_init` 失败即无 tfm) | `-EINVAL` | 同上 |

`-EAGAIN` 是 Crypto API 里少见的"可重试"同步返回值,DRBG 据此把它当作瞬时错误;`-EFAULT`/`-EINVAL` 则被视为致命。锁覆盖整个采集过程,同一 tfm 的并发 `generate` 完全串行。

### 4.9 `crypto/jitterentropy-testing.c:75(jent_testing_store)` —— 启动测试的状态机

```c
	if (!atomic_read(&data->jent_testing_enabled) && (*boot != 1))   /* :80 */
		return false;

	spin_lock_irqsave(&data->lock, flags);

	if (*boot) {
		if (((u32)atomic_read(&data->rb_writer)) >
		     JENT_TEST_RINGBUFFER_SIZE) {           /* :90:已写满 1024 + 1 个 */
			*boot = 2;
			pr_warn_once("One time data collection test disabled\n");
			spin_unlock_irqrestore(&data->lock, flags);
			return false;
		}

		if (atomic_read(&data->rb_writer) == 1)
			pr_warn("One time data collection test enabled\n");
	}

	data->jent_testing_rb[((u32)atomic_read(&data->rb_writer)) &
			      JENT_TEST_RINGBUFFER_MASK] = value;   /* 索引只取低 10 位 */
	atomic_inc(&data->rb_writer);
	/* ... 唤醒 read_wait 上的读者 */
```

- 两种模式互斥:运行期采集要求 `enabled`(由读者在读期间置位);启动测试要求 `boot == 1`,不要求 `enabled`。`boot == 2` 时两者都不满足,不再记录——所以启动测试的数据一旦写满就冻结在环里,直到被读走。
- `rb_writer` 是单调计数,不做回绕:启动测试期间写入 0..1023 号槽共 1024 个样本(第 1025 次调用发现 `writer > 1024` 而停止),读者在 `writer == rb_reader` 时认为读完;运行期模式下若读者落后超过 1024 个样本会读到被覆盖后的数据(这是测试接口,不保证完整性)。
- 调用上下文:`jent_raw_hires_entropy_store()` 可能在任意调用 `generate` 的进程上下文中执行,也可能在 `jent_mod_init()` 中执行,所以用 `spin_lock_irqsave` + atomic;写者从不睡眠。

## 5. 配置与开关

| 选项 | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_CRYPTO_RNG2` | `crypto/Kconfig:106` | 编译 `crypto/rng.o`(`crypto/Makefile:159`),select `CRYPTO_ALGAPI2`;无 prompt,由 `CRYPTO_RNG` select |
| `CONFIG_CRYPTO_RNG` | `:101` | 无 prompt;select `CRYPTO_RNG2`、`CRYPTO_ALGAPI`。被 `CRYPTO_USER`(`:161`)、`CRYPTO_DRBG`(`:1113`)、`CRYPTO_JITTERENTROPY`(`:1123`)、`CRYPTO_USER_API_RNG`(`:1291`)select。决定 `crypto_del_default_rng()` 是真函数(`crypto/rng.c:157`–`:177`)还是返回 0 的空桩(`include/crypto/internal/rng.h:23`) |
| `CONFIG_CRYPTO_DRBG` | `:1109` | tristate;select `CRYPTO_JITTERENTROPY`、`CRYPTO_LIB_SHA512`、`CRYPTO_RNG`;提供 `stdrng`。Kconfig 建议只在 FIPS 140 认证时启用,其余场景与内核常规 RNG 冗余 |
| `CONFIG_CRYPTO_JITTERENTROPY` | `:1120` | tristate;select `CRYPTO_LIB_SHA3`、`CRYPTO_RNG`;编译 `jitterentropy_rng.o = jitterentropy.o + jitterentropy-kcapi.o`(`crypto/Makefile:161`、`:165`);`CFLAGS_jitterentropy.o = -O0`(`:162`),关闭 KASAN/UBSAN 插桩(`:163`–`:164`)——`crypto/jitterentropy.c:53` 用 `#ifdef __OPTIMIZE__ #error` 强制不能优化,插桩会改变被测代码的时序 |
| `CRYPTO_JITTERENTROPY_MEMORY_BLOCKS` / `_MEMORY_BLOCKSIZE` | `:1166` / `:1173`(FIPS && EXPERT);`:1219` / `:1223`(其他) | 内存噪声源工作区大小:默认 64 × 32 = 2048 B;FIPS && EXPERT 下可选 512 × 256 = 128 KiB、1024 × 1024 = 1 MiB、4096 × 2048 = 8 MiB(`CRYPTO_JITTERENTROPY_MEMSIZE_*`),工作区越大越能测到 L2/L3/内存的等待状态 |
| `CRYPTO_JITTERENTROPY_OSR` | `:1180` / `:1227` | 过采样率:FIPS && EXPERT 下 1–15、默认 3;其他配置固定 1。同时决定 APT/RCT 阈值(§3.6) |
| `CRYPTO_JITTERENTROPY_TESTINTERFACE` | `:1196` / `:1231` | bool;编译内建的 `jitterentropy-testing.o`(`crypto/Makefile:166`),提供 debugfs 采集;关闭时 `jent_raw_hires_entropy_store()`/`jent_testing_init()`/`jent_testing_exit()` 为空桩(`crypto/jitterentropy.h:32`–`:34`) |
| `CONFIG_CRYPTO_FIPS` | `:24` | bool,依赖 `CRYPTO_DRBG=y && CRYPTO_SELFTESTS`;`fips_enabled` 成为真变量(`crypto/fips.c:18`),否则是宏 `0`(`include/linux/fips.h:12`),本篇所有 FIPS 分支被编译掉 |
| `CONFIG_CRYPTO_USER` | `:157` | Netlink 算法管理,含 `CRYPTO_MSG_DELRNG`(`crypto/crypto_user.c:362`、`:405`) |
| `CONFIG_CRYPTO_USER_API_RNG` / `_RNG_CAVP` | `:1286` / `:1307` | AF_ALG 的 rng 类型(`crypto/algif_rng.c`);CAVP 额外提供带附加数据的测试 ops。注意 `rng_allowlist` 为空(`:53`),`af_alg_restrict` 默认 1(`crypto/af_alg.c:32`)时 bind 任何 rng 算法都返回 `-ENOENT` |
| `CONFIG_CRYPTO_SELFTESTS` | `:166` | 决定注册时是否建测试 larval(`jitterentropy_rng` → `alg_test_null`);未启用时注册即视为 `TESTED` |

启动参数与运行期接口:

| 入口 | 实现 | 说明 |
| --- | --- | --- |
| `fips=1` | `crypto/fips.c`(`__setup`),见 [01-crypto-core.md §5](./01-crypto-core.md) | 置 `fips_enabled`:切换 `crypto_stdrng_get_bytes()` 的路径、启用健康测试强制、永久失败 `panic`、DRBG 优先级 +2000 |
| `jitterentropy_testing.boot_raw_hires_test=1` | `crypto/jitterentropy-testing.c:243`(`module_param`,0644) | 内建参数,可从命令行或 `/sys/module/jitterentropy_testing/parameters/` 设置;状态机见 §3.9 |
| `/sys/kernel/debug/jitterentropy_testing/jent_raw_hires` | `:281`–`:288` | 0400;读取即开启采集(或取走启动测试数据) |
| `/proc/crypto` | `crypto/proc.c:64` → `crypto_rng_show` | RNG 算法多出 `type : rng`、`seedsize : N` 两行 |

## 6. 与其他模块的交互

| 方向 | 模块 | 交互点 |
| --- | --- | --- |
| 上游 | DRBG(`crypto/drbg.c`) | 作为 `"stdrng"` 注册;实例化/重播种时 `crypto_alloc_rng("jitterentropy_rng")`(`:457`)并 `crypto_rng_get_bytes()` 取种子材料(`:275`),与 CRNG 字节拼接后送入 HMAC-SHA512;`set_ent`/`seed`/`generate` 三个回调由 `crypto_rng_reset()`、`crypto_rng_generate()`、`crypto_rng_set_entropy()` 调用。DRBG 内部机制(`struct drbg_state`、instantiate/reseed/generate、CTR/HMAC/HASH 构造)见 §7 |
| 上游 | 内核其他子系统 | `crypto_stdrng_get_bytes()` 的调用者(§1.1);AF_ALG `crypto/algif_rng.c`(`crypto_alloc_rng`、`crypto_rng_generate` 带附加数据、`crypto_rng_reset`、CAVP 模式);Netlink `CRYPTO_MSG_DELRNG`(`crypto/crypto_user.c:362`);testmgr 的 `drbg_cavs_test()`(`crypto/testmgr.c:3484`)与 `alg_test_null` |
| 下游 | Crypto 核心 | `crypto_alloc_tfm_node()`/`crypto_create_tfm_node()`/`crypto_destroy_tfm()`(`crypto/api.c:573`、`:495`、`:617`);`crypto_register_alg()`(`crypto/algapi.c:430`);`crypto_alg_extsize()`(`:1053`);`crypto_type->show/report`。见 [01-crypto-core.md](./01-crypto-core.md) |
| 下游 | lib/crypto SHA3 | `sha3_256_init()`、`sha3_update()`、`sha3_final()`(`include/crypto/sha3.h`、`lib/crypto/sha3.c`):熵池与工作循环;`CONFIG_CRYPTO_LIB_SHA3` 由 `CRYPTO_JITTERENTROPY` select |
| 下游 | 时钟与随机数 | `random_get_entropy()`(`include/linux/timex.h:69`,x86 `arch/x86/include/asm/timex.h:8`)、`random_get_entropy_fallback()`(`kernel/time/timekeeping.c:2975`)、`ktime_get_ns()`(`include/linux/timekeeping.h:172`);`get_random_bytes_wait()`/`wait_for_random_bytes()`(`include/linux/random.h:126`、`drivers/char/random.c:132`) |
| 下游 | 内存与工具函数 | `kvzalloc`/`kvfree_sensitive`/`kzalloc`/`kfree_sensitive`/`memzero_explicit`(`crypto/jitterentropy-kcapi.c:55`–`:73`);`kmsan_unpoison_memory()`(`:110`);`pr_warn_ratelimited` |
| 下游 | debugfs | `debugfs_create_dir(KBUILD_MODNAME)`、`debugfs_create_file_unsafe()`、`debugfs_remove_recursive()`(`crypto/jitterentropy-testing.c:281`–`:294`) |
| 同层 | FIPS | `fips_enabled` 决定 `crypto_stdrng_get_bytes()` 路径(`include/crypto/rng.h:76`)、健康测试是否生效(`crypto/jitterentropy.c:360`)、安全余量(`:559`)、永久失败是否 `panic`(`crypto/jitterentropy-kcapi.c:238`、`:292`)、DRBG 优先级(`crypto/drbg.c:601`)。见 [01-crypto-core.md §3.7](./01-crypto-core.md) |

## 7. DRBG:`crypto/drbg.c`

### 7.1 概述:SP800-90A 的三种 DRBG 与本树的取舍

`crypto/drbg.c` 一共 617 行,是 `stdrng` 的全部实现,文件头写明 "Implementation of the HMAC SHA-512 DRBG from NIST SP800-90A"(`crypto/drbg.c:3`)。SP800-90A 定义了三种 DRBG 构造,本树只实现其中一种:

| 构造 | 规范章节 | 内部状态 | 核心运算 | derivation function | prediction resistance | 本树 |
| --- | --- | --- | --- | --- | --- | --- |
| Hash_DRBG | §10.1.1 | `V`、`C`、`reseed_counter` | Hash + `Hash_DF` | 有(`Hash_DF`) | 可选 | **未实现** |
| HMAC_DRBG | §10.1.2 | `V`、`Key`、`reseed_counter` | HMAC | 无 | 可选 | **已实现**(SHA-512,无 PR) |
| CTR_DRBG | §10.2.1 | `Key`、`V`、`reseed_counter` | AES-CTR,可选 `Block_Cipher_df` | 可选 | 可选 | **未实现** |

三者共享同一个外部状态机:

```text
instantiate: entropy_input ‖ nonce ‖ personalization_string → Update → reseed_counter = 1
reseed:      entropy_input ‖ additional_input → Update → reseed_counter = 1
generate:    reseed_counter > 上限? → reseed;additional_input → Generate;reseed_counter++
uninstantiate: 擦除内部状态
```

本树的取舍:

- 只实现 **HMAC_DRBG + SHA-512**:`drbg_alg` 的驱动名是 `drbg_nopr_hmac_sha512`(`crypto/drbg.c:577`),`nopr` 表示不实现 prediction resistance;文件里只有 `drbg_hmac_update()`(`crypto/drbg.c:143`)和 `drbg_hmac_generate()`(`crypto/drbg.c:171`)两个核心原语。
- 不实现 CTR_DRBG / Hash_DRBG:`rg -n 'ctr' crypto/drbg.c` 只命中 `reseed_ctr`(`crypto/drbg.c:131`、`:309`、`:371`、`:386`),`rg -n 'hash' crypto/drbg.c` 无任何命中;没有任何 CTR/Hash 分支;testmgr 也只有 `drbg_nopr_hmac_sha512_tv_template`(`crypto/testmgr.h:23758`)。
- 不实现 derivation function:HMAC_DRBG 本身不需要 df;`drbg_seed()` 中 "With a derivation function, a nonce is required..."(`crypto/drbg.c:249`–`:256`)只是在解释为什么初次实例化要取 3/2 倍安全强度的种子材料。
- 不实现 prediction resistance:`drbg_kcapi_seed()` 的注释明确 9.1 step 2 implicit(`crypto/drbg.c:445`–`:448`);驱动名里的 `nopr` 与此对应。
- 旧版内核曾通过 `drbg_core`/`drbg_state.core` 同时支持三种构造,算法名包括 `drbg_nopr_ctr_aes256`、`drbg_nopr_sha256` 等;本树 `struct drbg_state`(`crypto/drbg.c:126`)没有这些字段,`stdrng` 只对应 `drbg_nopr_hmac_sha512`。

### 7.2 参数与常量

| 常量 | 值 | 位置 | 说明 |
| --- | --- | --- | --- |
| `DRBG_STATE_LEN` | 64(`SHA512_DIGEST_SIZE`) | `crypto/drbg.c:101` | 内部状态 `V` 和 HMAC key 的长度 |
| `DRBG_SEC_STRENGTH` | 32(`SHA512_DIGEST_SIZE / 2`) | `crypto/drbg.c:104` | 安全强度 256 位 |
| `DRBG_MAX_REQUESTS` | 4096 | `crypto/drbg.c:110` | 强制 reseed 前的最大请求数;SP800-90A 允许 2⁴⁸,本树取更低值 |
| `DRBG_MAX_REQUEST_BYTES` | 65536(`1 << 16`) | `crypto/drbg.c:116` | 单次 generate 的最大输出;SP800-90A 允许 2¹⁹ bits = 2¹⁶ bytes |
| `DRBG_MAX_ADDTL_BYTES` | `U32_MAX - 1` | `crypto/drbg.c:124` | additional input / personalization string 的最大长度;SP800-90A 允许 2³⁵ bits = 2³² bytes,这里少 1,以便健康检查验证"更大值会被拒绝" |

`drbg_seed()` 的 `entropy_buf[(32 + 16) * 2]`(`crypto/drbg.c:233`)是 96 字节:初次实例化最多用 48 + 48 = 96 字节,reseed 最多用 32 + 32 = 64 字节;`BUG_ON(entropylen * 2 > sizeof(entropy_buf))`(`crypto/drbg.c:262`)保证不会越界。

### 7.3 `struct drbg_state`(`crypto/drbg.c:126`)

```c
struct drbg_state {
	struct mutex drbg_mutex;	/* lock around DRBG */
	u8 V[DRBG_STATE_LEN];		/* internal state -- 10.1.2.1 1a */
	struct hmac_sha512_key key;	/* current key -- 10.1.2.1 1b */
	/* Number of RNG requests since last reseed -- 10.1.2.1 1c */
	size_t reseed_ctr;
	bool instantiated;
	struct crypto_rng *jent;
	const u8 *test_entropy;
	size_t test_entropylen;
};
```

```text
mem ──► ┌──────────────────────────────┐ ◄─ crypto_alloc_rng() 返回的 struct crypto_rng *
        │ struct crypto_tfm            │    (tfmsize = 0,见 §2.2)
        ├──────────────────────────────┤ ◄─ crypto_rng_ctx(tfm):struct drbg_state
        │ struct drbg_state            │    (cra_ctxsize = sizeof(struct drbg_state), crypto/drbg.c:579)
        └──────────────────────────────┘
```

| 字段 | 含义 |
| --- | --- |
| `drbg_mutex`(`crypto/drbg.c:127`) | 保护整个 DRBG 状态;`drbg_seed()`/`drbg_generate()` 标注 `__must_hold`(`:230`、`:330`) |
| `V[DRBG_STATE_LEN]`(`crypto/drbg.c:128`) | HMAC_DRBG 内部状态 `V`,对应 10.1.2.1 1a;长度 64 字节 |
| `key`(`crypto/drbg.c:129`) | 当前 HMAC key,对应 10.1.2.1 1b;`hmac_sha512_preparekey()` 预计算 ipad/opad(`include/crypto/sha2.h:810`),`struct hmac_sha512_key` 内部是 `istate`/`ostate` 两个 SHA-512 块状态(`include/crypto/sha2.h:552`–`:555`、`:797`–`:799`) |
| `reseed_ctr`(`crypto/drbg.c:131`) | 自上次 reseed 以来的请求数,对应 10.1.2.1 1c;`drbg_seed()` 置 1(`:309`),`drbg_generate()` 自增(`:386`),超限判断在 `:371` |
| `instantiated`(`crypto/drbg.c:132`) | 是否已完成实例化;`drbg_generate()` 用它拒绝未实例化的取数(`:334`),`drbg_kcapi_seed()` 用它区分 instantiate 与 reseed(`:440`–`:441`) |
| `jent`(`crypto/drbg.c:133`) | 每个实例一份的 `jitterentropy_rng` 句柄;首次实例化时分配(`:456`–`:457`),失败或退出时释放(`:469`、`:515`) |
| `test_entropy` / `test_entropylen`(`crypto/drbg.c:134`–`:135`) | CAVP 固定熵;由 `drbg_kcapi_set_entropy()` 写入(`:424`–`:425`)。非零时 `drbg_seed()` 不取真实熵(`:244`–`:247`),`drbg_hmac_generate()` 不追加 CRNG 字节(`:189`) |

要点:

- `struct drbg_state` 由 crypto core 在 `crypto_create_tfm_node()` 中 `kzalloc` 清零;`drbg_kcapi_init()` 只做 `mutex_init()`(`crypto/drbg.c:408`–`:415`)。因此初始状态是 `jent == NULL`、`instantiated == false`、`reseed_ctr == 0`。每个 `crypto_alloc_rng("stdrng")` 得到一份独立的 `struct drbg_state`,默认 RNG 和其他 `stdrng` 句柄互不共享 `V`/`key`/`reseed_ctr`。
- `drbg_kcapi_init()` 用 `crypto_tfm_ctx(tfm)`(`crypto/drbg.c:410`),其他回调用 `crypto_rng_ctx(tfm)`;因为 `crypto_rng_type.tfmsize = 0`,两者是同一个地址(见 §2.2)。
- `drbg_kcapi_exit()` 释放 `jent` 并对整个状态 `memzero_explicit()`(`crypto/drbg.c:511`–`:517`);`crypto_free_rng(NULL)` 是安全的(`include/crypto/rng.h:140`–`:143`),所以 `jent == NULL` 时也不会出错。
- `test_entropy` 是**指针**,`drbg_kcapi_set_entropy()` 不复制数据(`:424`–`:425`);testmgr 的向量是静态常量,生命周期没问题。设置它不会重置或重新播种 DRBG,只会影响后续的 `drbg_seed()` 和 `drbg_hmac_generate()`。

### 7.4 实例化:`drbg_kcapi_seed()` → `drbg_seed(reseed=false)`

```text
crypto_rng_reset(tfm, pers, slen)                         include/crypto/rng.h:199
  └─ drbg_kcapi_seed(tfm, pers, slen)                     crypto/drbg.c:430
       ├─ guard(mutex)(&drbg->drbg_mutex)                 :438
       ├─ drbg->instantiated? → drbg_seed(..., true)      :440–:441   已经实例化则走 reseed
       ├─ V = 0x01 × 64; key = 0x00 × 64                  :452–:453
       ├─ test_entropylen == 0?
       │    └─ drbg->jent = crypto_alloc_rng("jitterentropy_rng", 0, 0)   :456–:457
       │         失败:FIPS → return ret;非 FIPS → pr_info 继续,jent = NULL  :458–:464
       ├─ drbg_seed(drbg, pers, pers_len, false)          :467
       │    ├─ pers_len > DRBG_MAX_ADDTL_BYTES → -EINVAL   :238
       │    ├─ test mode: entropy = test_entropy           :244–:247
       │    └─ normal:
       │         entropylen = 3/2 × 32 = 48               :259
       │         get_random_bytes(entropy_buf, 48)        :265
       │         jent? → crypto_rng_get_bytes(jent, &buf[48], 48)   :275–:277
       │              FIPS 失败:initial 必须成功;reseed 仅容忍 -EAGAIN   :278–:296
       │              entropylen = 96                      :299
       │         drbg_hmac_update(entropy, pers)          :308
       │         reseed_ctr = 1                           :309
       │         memzero_explicit(entropy_buf)            :312
       └─ instantiated = true                             :473
```

- **`pers` 是 personalization string,不是熵**:`crypto_rng_reset()` 的 `seed` 参数在 DRBG 里被当作 SP800-90A 的 personalization string(`crypto/drbg.c:308`),真正的熵由 `drbg_seed()` 自己获取(`:265`、`:275`)。默认 RNG 调用 `crypto_rng_reset(rng, NULL, crypto_rng_seedsize(rng))`(`crypto/rng.c:118`),对 `stdrng` 来说就是 `NULL, 0`,所以 personalization string 为空。
- **`crypto_rng_reset(tfm, NULL, slen)` 也不会把随机字节当熵**:`crypto_rng_reset()` 会用 `get_random_bytes_wait()` 生成 `slen` 字节再传给 `seed` 回调(`crypto/rng.c:40`);对 DRBG 来说这些字节仍然只是 personalization string,不会替代 `drbg_seed()` 自己取的熵。
- **初次实例化的种子材料是 48 字节**:`((DRBG_SEC_STRENGTH + 1) / 2) * 3 = 48`(`:259`),即 3/2 × 32 字节;注释(`:249`–`:256`)解释为 entropy + nonce,nonce 至少是安全强度的一半。reseed 只取 `DRBG_SEC_STRENGTH = 32` 字节(`:261`)。
- **Jitterentropy 的失败策略**:FIPS 下首次实例化必须成功;reseed 只容忍 `-EAGAIN`,其他错误一律致命(`:278`–`:296`)。非 FIPS 下 `if (fips_enabled && ret)` 不成立,错误被忽略,流程继续;实际非 FIPS 下 Jitterentropy 的健康测试失败不会返回错误,所以这条路径基本不可达。
- **jent 分配失败**:FIPS 下返回错误(`:461`–`:462`);非 FIPS 下 `pr_info("DRBG: Continuing without Jitter RNG")` 后继续(`:463`),DRBG 退化为只用 CRNG 熵。
- **失败可重试**:`drbg_seed()` 失败时释放 `jent` 并置 NULL(`:469`–`:471`),`instantiated` 保持 false;调用者可以再次 `crypto_rng_reset()`。
- **没有 prediction resistance**:`drbg_kcapi_seed()` 的注释明确 9.1 step 2 implicit(`:445`–`:448`),驱动名中的 `nopr` 也由此而来。
- **9.1 的步骤映射**:step 1(DRBG 类型)、step 2(prediction resistance)、step 4(安全强度)都由所选构造隐含(`:443`–`:450`);显式做的是初始化 `V`/`key`(`:452`–`:453`)、取熵并 `drbg_hmac_update()`(`:467`–`:308`)。

### 7.5 重播种:`drbg_seed(reseed=true)`

DRBG 有两个 reseed 入口:

1. **显式 reseed**:实例化之后再调用 `crypto_rng_reset(tfm, seed, slen)`,`drbg_kcapi_seed()` 看到 `instantiated == true` 就直接 `drbg_seed(drbg, pers, pers_len, true)`(`crypto/drbg.c:440`–`:441`)。`seed` 仍是 personalization string,不是熵。
2. **自动 reseed**:`drbg_generate()` 发现 `reseed_ctr > DRBG_MAX_REQUESTS` 时,先用当前请求的 `addtl` 调 `drbg_seed(drbg, addtl, addtl_len, true)`,然后把 `addtl` 清空再生成(`:371`–`:379`,对应 9.3.1 step 7.1–7.4)。

reseed 的种子材料:

- CRNG 取 32 字节(`:261`、`:265`);如果 `jent` 存在,再从 Jitterentropy 取 32 字节(`:275`–`:277`),`entropylen *= 2`(`:299`),总共 64 字节。
- `drbg_hmac_update(entropy, pers)`(`:308`)后 `reseed_ctr = 1`(`:309`)。
- FIPS 下 `-EAGAIN` 只在 reseed 时被容忍;首次实例化遇到 `-EAGAIN` 仍然失败(`:295`–`:296`)。其他 Jitterentropy 错误在 FIPS 下致命;非 FIPS 下忽略。
- `DRBG_MAX_REQUESTS = 4096`(`:110`)远低于 SP800-90A 允许的 2⁴⁸;`reseed_ctr` 初值为 1,每次成功 generate 后自增(`:386`),所以第 4097 次 generate 会先触发 reseed,再输出。

注意:`crypto_rng_reset()` 的文档说它会"完全重新初始化"RNG,但对 DRBG 来说,**第一次调用是 instantiate,之后都是 reseed**;`drbg_kcapi_seed()` 只在 `instantiated == false` 时把 `V`/`key` 重置为初值(`:440`–`:453`),reseed 会在现有 `V`/`key` 上做 HMAC Update,而不是从初始状态重新开始。

### 7.6 生成:`drbg_kcapi_generate()` → `drbg_generate()` → `drbg_hmac_generate()`

```text
crypto_rng_generate(tfm, src, slen, dst, dlen)              include/crypto/rng.h:159
  └─ drbg_kcapi_generate(tfm, src, slen, dst, dlen)         crypto/drbg.c:485
       └─ do {
              n = min(dlen, 65536);                          :496
              mutex_lock(&drbg->drbg_mutex);                 :499
              err = drbg_generate(drbg, dst, n, src, slen);  :500
              │    └─ drbg_generate(drbg, out, outlen, addtl, addtl_len)   :328
              │         ├─ !instantiated → -EINVAL                   :334
              │         ├─ out == NULL || outlen == 0 → -EINVAL      :338
              │         ├─ addtl == NULL && addtl_len != 0 → -EINVAL :342
              │         ├─ outlen > 65536 → -EINVAL                  :348
              │         ├─ addtl_len > U32_MAX - 1 → -EINVAL         :356
              │         ├─ reseed_ctr > 4096 → drbg_seed(addtl, true); addtl = NULL   :371–:379
              │         ├─ drbg_hmac_generate(drbg, out, outlen, addtl, addtl_len)   :383
              │         └─ reseed_ctr++                              :386
              mutex_unlock(&drbg->drbg_mutex);               :501
              dst += n; dlen -= n;                           :504–:505
          } while (dlen);                                    :506
```

`drbg_hmac_generate()`(`crypto/drbg.c:171`)的步骤:

```text
addtl2[32]; addtl2_len = 0
if (!test_entropylen) { get_random_bytes(addtl2, 32); addtl2_len = 32; }   :174–:192
if (addtl1_len || addtl2_len)
    drbg_hmac_update(drbg, addtl1, addtl1_len, addtl2, addtl2_len);       :195–:196   10.1.2.5 step 2
while (outlen) {
    n = min(64, outlen);
    V = HMAC(key, V);                       :202                       step 4.1
    memcpy(out, V, n); out += n; outlen -= n;   :205–:207               step 4.2
}
drbg_hmac_update(drbg, addtl1, addtl1_len, addtl2, addtl2_len);           :211       step 6
memzero_explicit(addtl2);                                                   :213
```

要点:

- **附加输入 = 调用者的 `src/slen` + 32 字节 CRNG**(非测试模式,`:174`–`:192`)。这不是可选项:即使调用者没有传附加输入,DRBG 也会追加 32 字节 `get_random_bytes()`。注释(`:177`–`:188`)说明这是为了绕开 HMAC_DRBG 的 forward secrecy bug(Woodage & Shumow 2018),同时让 `random.c` 的 reseed 立即反映到 DRBG 输出中;FIPS 不要求 additional input 含熵,所以这里不需要再从 Jitterentropy 取。
- **不再单独检测 `random.c` 的 reseed**:`drbg_generate()` 的注释(`:363`–`:370`)说明,既然每次 generate 都把 CRNG 字节混进 additional input,这已经是 "de facto reseed",所以不再像旧版那样检测 `random.c` 的 generation 变化并主动调用 `drbg_seed()`。
- **输出就是 `V`**:每轮先 `V = HMAC(key, V)`,再把 `V` 的前 `n` 字节拷给调用者(`:198`–`:208`);最后一轮 `drbg_hmac_update()` 在输出之后改变状态(`:211`),所以输出块不会直接暴露下一次的 `V`。
- **请求分块**:`drbg_kcapi_generate()` 把大于 65536 字节的请求拆成多块(`:495`–`:507`),每块单独加锁、单独调用 `drbg_generate()`;调用者的 `src/slen` 会原样传给每一块。整个请求不是原子的,块与块之间其他调用者可以插入。
- **零长度请求会失败**:`drbg_generate()` 拒绝 `outlen == 0`(`:338`–`:341`),而 `drbg_kcapi_generate()` 的 `do-while` 至少执行一次,所以 `crypto_rng_get_bytes(tfm, buf, 0)` 返回 `-EINVAL`。
- **部分输出**:`drbg_kcapi_generate()` 是边生成边写 `dst`;如果后续块失败(例如自动 reseed 时 Jitterentropy 返回致命错误),前面块已经写入的 `dst` 不会被回滚。
- **不做事后自测**:`drbg_generate()` 的注释(`:388`–`:399`)解释了为什么不在生成若干随机数后重跑 SP800-90A §11.3.3 的自测:初始自测已通过,后续失败等价于内核完整性被破坏。

### 7.7 HMAC_DRBG 内部:`drbg_hmac_update()` 与 `drbg_hmac_generate()`

`drbg_hmac_update()`(`crypto/drbg.c:143`)实现 SP800-90A §10.1.2.2 的 Update:

```c
for (u8 i = 0; i < 2; i++) {
	hmac_sha512_init(&hmac_ctx, &drbg->key);
	hmac_sha512_update(&hmac_ctx, drbg->V, DRBG_STATE_LEN);
	hmac_sha512_update(&hmac_ctx, &i, 1);
	hmac_sha512_update(&hmac_ctx, data1, data1_len);
	hmac_sha512_update(&hmac_ctx, data2, data2_len);
	hmac_sha512_final(&hmac_ctx, new_key);              /* K = HMAC(K, V ‖ i ‖ data1 ‖ data2) */
	hmac_sha512_preparekey(&drbg->key, new_key, DRBG_STATE_LEN);

	hmac_sha512(&drbg->key, drbg->V, DRBG_STATE_LEN, drbg->V);   /* V = HMAC(K, V) */

	if (data1_len == 0 && data2_len == 0)
		break;                                     /* 10.1.2.2 step 3 */
}
memzero_explicit(new_key, sizeof(new_key));
```

- `i` 是 `0x00`/`0x01`,对应 §10.1.2.2 step 1 和 step 4 的两个不同前缀。
- 第一轮用旧 key 计算 `new_key`,第二轮用第一轮更新的 key 再算一次;`data1`/`data2` 都为空时只跑一轮。
- `hmac_sha512_final()` 会清零 `hmac_ctx`(`include/crypto/sha2.h:870`–`:879`);`new_key` 由 `memzero_explicit()` 擦除。
- `drbg_hmac_update()` 同时服务于 seed(`data1 = entropy`,`data2 = pers`,见 `:308`)和 generate(`data1 = addtl1`,`data2 = 32 字节 CRNG`,见 `:196`、`:211`)。

`drbg_hmac_generate()`(`crypto/drbg.c:171`)实现 §10.1.2.5 的 Generate,步骤见 §7.6。注意:

- key 长度是 `DRBG_STATE_LEN = 64` 字节,不是 32 字节的安全强度;`hmac_sha512_preparekey()` 把 64 字节 raw key 预计算成 `istate`/`ostate`(`include/crypto/sha2.h:797`–`:821`),所以 `struct hmac_sha512_key` 不是简单的 `u8[64]`。
- `drbg_hmac_generate()` 的 `addtl2` 是栈上 32 字节,用完 `memzero_explicit()`(`:213`);`drbg_hmac_update()` 的 `new_key` 同样擦除(`:167`)。
- HMAC_DRBG 的 `V` 和 `Key` 都是 64 字节,安全强度是 256 位;这是 SHA-512 的 HMAC_DRBG 在 SP800-90A 中的标准参数。

### 7.8 FIPS 健康检查与 CAVP 自测

`drbg_healthcheck_sanity()`(`crypto/drbg.c:529`)只做错误处理路径的测试:

- 只在 `fips_enabled` 下执行(`:537`);非 FIPS 直接返回 0。
- `kzalloc_obj(struct drbg_state)` 分配一个临时状态(`:540`),`guard(mutex_init)` 初始化 mutex(`:544`),`instantiated = true`(`:545`),然后故意传入超长参数:
  - additional input 长度 `DRBG_MAX_ADDTL_BYTES + 1`(`:556`–`:558`);
  - 输出长度 `DRBG_MAX_REQUEST_BYTES + 1`(`:560`–`:561`);
  - personalization string 长度 `DRBG_MAX_ADDTL_BYTES + 1`(`:564`–`:565`)。
- 每个都用 `BUG_ON(ret == 0)` 断言错误路径确实拒绝;注释(`:547`–`:553`)说明如果错误处理失效,很可能是缓冲区溢出,宁可 OOPS 也要暴露。
- 注释(`:523`–`:527`)说明两项不做:seed source 失败测试(本树的 `get_random_bytes()` 不会失败)和 reseed counter 强制(没有合理的测试方法)。
- `drbg_init()` 在注册前先跑 `drbg_healthcheck_sanity()`(`:592`);失败则模块初始化失败。
- FIPS 下 `drbg_alg.base.cra_priority += 2000`(`:600`–`:601`),把 201 提到 2201,确保 `"stdrng"` 一定命中本实现。

CAVP 自测在 `crypto/testmgr.c:3484(drbg_cavs_test)`:

```text
crypto_alloc_rng(driver, type, mask)                              :3494
crypto_rng_set_entropy(drng, test->entropy, test->entropylen)     :3504
crypto_rng_reset(drng, test->pers, test->perslen)                 :3505   instantiate
if (test->ent_reseed_len) {
    crypto_rng_set_entropy(drng, test->ent_reseed, ...);           :3512
    crypto_rng_reset(drng, test->addtl_reseed, ...);               :3514   reseed
}
crypto_rng_generate(drng, test->addtla, ..., buf, expectedlen);    :3522
crypto_rng_generate(drng, test->addtlb, ..., buf, expectedlen);    :3530
memcmp(test->expected, buf, test->expectedlen);                   :3538
```

- 测试模式由 `crypto_rng_set_entropy()` 触发:`drbg_seed()` 用 `test_entropy` 代替 CRNG + Jitterentropy(`:244`–`:247`),`drbg_hmac_generate()` 不再追加 CRNG 字节(`:189`),`drbg_kcapi_seed()` 不再分配 `jent`(`:456`),所以 CAVP 向量可复现。
- 注册项是 `drbg_nopr_hmac_sha512`(`crypto/testmgr.c:4648`–`:4652`),向量模板 `drbg_nopr_hmac_sha512_tv_template`(`crypto/testmgr.h:23758`);`alg_test_drbg()` 逐条跑 `drbg_cavs_test()`(`crypto/testmgr.c:3547`–`:3564`)。
- `drbg_kcapi_set_entropy()` 只保存指针(`:424`–`:425`),不复制;testmgr 的向量是静态常量,所以安全。设置测试熵不会自动 uninstantiate 或 reseed,只是改变后续 `drbg_seed()`/`drbg_hmac_generate()` 的行为。

### 7.9 错误码与边界

| 情况 | 返回 | 位置 |
| --- | --- | --- |
| 未实例化就 generate | `-EINVAL` | `crypto/drbg.c:334(drbg_generate)` |
| `out == NULL` 或 `outlen == 0` | `-EINVAL` | `crypto/drbg.c:338(drbg_generate)` |
| `addtl == NULL` 且 `addtl_len != 0` | `-EINVAL` | `crypto/drbg.c:342(drbg_generate)` |
| `outlen > 65536` | `-EINVAL` | `crypto/drbg.c:348(drbg_generate)` |
| `addtl_len > U32_MAX - 1` | `-EINVAL` | `crypto/drbg.c:356(drbg_generate)` |
| `pers_len > U32_MAX - 1` | `-EINVAL` | `crypto/drbg.c:238(drbg_seed)` |
| `crypto_alloc_rng("jitterentropy_rng")` 失败,FIPS | `PTR_ERR` | `crypto/drbg.c:461(drbg_kcapi_seed)` |
| 同上,非 FIPS | 继续,`jent = NULL` | `crypto/drbg.c:463(drbg_kcapi_seed)` |
| Jitterentropy 取数失败,FIPS 初次实例化 | `ret` | `crypto/drbg.c:295(drbg_seed)` |
| Jitterentropy 取数失败,FIPS reseed 且 `ret == -EAGAIN` | 容忍,继续 | `crypto/drbg.c:295(drbg_seed)` |
| Jitterentropy 取数失败,FIPS reseed 且其他错误 | `ret` | `crypto/drbg.c:295(drbg_seed)` |
| Jitterentropy 取数失败,非 FIPS | 忽略,继续 | `crypto/drbg.c:278(drbg_seed)` |
| 健康检查分配 `drbg_state` 失败 | `-ENOMEM` | `crypto/drbg.c:542(drbg_healthcheck_sanity)` |

补充:

- `-EAGAIN` 是 Jitterentropy 的"间歇失败"返回值(`crypto/jitterentropy-kcapi.c:243`–`:249`);DRBG 只在 FIPS reseed 时把它当作瞬时错误,首次实例化必须成功。
- `-EFAULT`/`-EINVAL` 来自 Jitterentropy 的永久失败或参数错误,DRBG 在 FIPS 下视为致命;非 FIPS 下 `if (fips_enabled && ret)` 不成立,错误被忽略。
- `drbg_kcapi_generate()` 的分块循环在 `dlen == 0` 时仍会调用一次 `drbg_generate()`,所以零长度请求返回 `-EINVAL`(`:338`–`:341`)。

### 7.10 并发、生命周期与接口

- **锁**:`drbg_mutex`(`crypto/drbg.c:127`)保护 `V`、`key`、`reseed_ctr`、`instantiated` 和 `jent` 的使用;`drbg_seed()`/`drbg_generate()` 标注 `__must_hold(&drbg->drbg_mutex)`(`:230`、`:330`)。`drbg_kcapi_seed()` 用 `guard(mutex)`(`:438`),`drbg_kcapi_set_entropy()` 用显式 `mutex_lock`/`mutex_unlock`(`:423`–`:426`)。
- **分块加锁**:`drbg_kcapi_generate()` 对每个 ≤ 65536 字节的块单独加锁(`:499`–`:501`),所以同一个大请求的块之间可能插入其他调用者;单块内部是原子的。
- **生命周期**:

```text
crypto_alloc_rng("stdrng")                 → cra_init = drbg_kcapi_init:mutex_init      :408–:415
crypto_rng_reset(pers)                     → seed = drbg_kcapi_seed
    第一次                                  → instantiate:分配 jent、取熵、V/key 初始化、drbg_seed(false)   :440–:473
    之后                                    → reseed:drbg_seed(true)                              :440–:441
crypto_rng_generate()/crypto_rng_get_bytes() → generate = drbg_kcapi_generate:drbg_generate
    reseed_ctr > 4096                       → 自动 reseed                                        :371–:379
crypto_free_rng()                          → cra_exit = drbg_kcapi_exit:free jent、memzero state  :511–:517
```

- **`drbg_alg`(`:575`–`:585`)**:`cra_name = "stdrng"`、`cra_driver_name = "drbg_nopr_hmac_sha512"`、`cra_priority = 201`、`cra_ctxsize = sizeof(struct drbg_state)`、`cra_module = THIS_MODULE`、`cra_init = drbg_kcapi_init`、`set_ent = drbg_kcapi_set_entropy`、`seed = drbg_kcapi_seed`、`generate = drbg_kcapi_generate`、`cra_exit = drbg_kcapi_exit`;字段语义见 §2.1。
- **与 RNG 前端的对应关系**:

| RNG 前端入口 | DRBG 回调 | 位置 |
| --- | --- | --- |
| `crypto_alloc_rng("stdrng")` | `cra_init = drbg_kcapi_init` | `crypto/drbg.c:408(drbg_kcapi_init)` |
| `crypto_rng_reset()` | `seed = drbg_kcapi_seed` | `crypto/drbg.c:430(drbg_kcapi_seed)` |
| `crypto_rng_generate()` / `crypto_rng_get_bytes()` | `generate = drbg_kcapi_generate` | `crypto/drbg.c:485(drbg_kcapi_generate)` |
| `crypto_rng_set_entropy()` | `set_ent = drbg_kcapi_set_entropy` | `crypto/drbg.c:418(drbg_kcapi_set_entropy)` |
| `crypto_free_rng()` | `cra_exit = drbg_kcapi_exit` | `crypto/drbg.c:511(drbg_kcapi_exit)` |

- `drbg_alg` 的 `seedsize` 没有显式赋值,默认是 0(`:575`–`:585`);所以 `crypto_rng_seedsize()` 返回 0,调用者通常用 `crypto_rng_reset(tfm, NULL, 0)` 让 DRBG 自己取熵。
- **Jitterentropy 的句柄是每个 DRBG 实例一份**:`drbg->jent`(`:133`)在首次实例化时分配(`:456`–`:457`),在 `drbg_seed()` 中通过 `crypto_rng_get_bytes()` 取种子材料(`:275`),在 `drbg_kcapi_exit()` 中释放(`:515`)。默认 RNG 和其他 `stdrng` 实例互不共享 `jent`,也就互不共享 Jitterentropy 的熵收集器。
- **默认 RNG 是共享的**:FIPS 下 `__crypto_stdrng_get_bytes()` 使用全局 `crypto_default_rng`(`crypto/rng.c:26`–`:28`),所有调用者共享同一个 `struct drbg_state`,由 `drbg_mutex` 串行化;`crypto_alloc_rng("stdrng")` 另行分配的句柄则各自独立。
- **模块初始化**:`drbg_init()` 先跑健康检查,再按 FIPS 调整优先级,最后 `crypto_register_rng(&drbg_alg)`(`:588`–`:603`);`drbg_exit()` 注销(`:606`–`:609`)。模块别名是 `stdrng` 和 `drbg_nopr_hmac_sha512`(`:616`–`:617`)。
- **内建顺序**:`rng.o` → `drbg.o` → `jitterentropy_rng.o`(`crypto/Makefile:159`–`:161`);DRBG 到第一次实例化才 `crypto_alloc_rng("jitterentropy_rng")`,所以即使 `jitterentropy_rng.o` 的 init 晚于 `drbg.o`,也会按需 `request_module("crypto-jitterentropy_rng")`。

### 7.11 与旧资料的差异

| 旧说法 | v7.3.9 实际情况 |
| --- | --- |
| DRBG 同时支持 CTR_DRBG、HMAC_DRBG、Hash_DRBG,算法名如 `drbg_nopr_ctr_aes256`、`drbg_nopr_sha256` | 只有 `drbg_nopr_hmac_sha512`(`crypto/drbg.c:577`);`rg -n 'ctr' crypto/drbg.c` 只命中 `reseed_ctr`(`:131`、`:309`、`:371`、`:386`),`rg -n 'hash' crypto/drbg.c` 无命中 |
| `struct drbg_state` 有 `core`/`drbg_core` 字段,运行时选择机制 | 本树 `struct drbg_state` 只有 mutex、`V`、`key`、`reseed_ctr`、`instantiated`、`jent`、`test_entropy`(`:126`–`:136`) |
| `crypto_rng_reset()` 会完全重新初始化 RNG | 对 DRBG,第一次是 instantiate,之后是 reseed(`:440`–`:441`);`V`/`key` 只在从未实例化时重置为初值 |
| DRBG 的种子全部来自 `get_random_bytes()` | 非测试模式下 CRNG 和 Jitterentropy 各取一半:初次 48 + 48,reseed 32 + 32(`:259`、`:261`、`:275`–`:299`) |
| `crypto_rng_generate()` 的 `src` 就是附加输入 | 是附加输入,但 DRBG 还会追加 32 字节 CRNG(非测试模式,`:189`–`:192`) |
| `stdrng` 优先级固定 201 | 非 FIPS 201,FIPS 下 2201(`:600`–`:601`) |

## 8. 参考资料

- `Documentation/crypto/api-rng.rst` —— RNG API 的 kernel-doc 索引(`rng_alg`、`crypto_alloc_rng`、`crypto_rng_reset` 等)
- `Documentation/crypto/architecture.rst`、`userspace-if.rst` —— 算法注册与 AF_ALG 接口(rng 类型的使用方式)
- `crypto/jitterentropy.c` 文件头的设计说明与各函数注释;Jitterentropy 库主页 https://www.chronox.de/jent/(设计文档、健康测试阈值推导)
- NIST SP800-90B §3.1.5(调理)、§4.4.1(RCT)、§4.4.2(APT);SP800-90C 附录 A.4(安全余量 64 的依据)
- NIST SP800-90A §9.1(instantiate)、§9.2(reseed)、§9.3(generate)、§10.1.1(Hash_DRBG)、§10.1.2(HMAC_DRBG)、§10.2.1(CTR_DRBG)、§11.3.2(错误处理测试)、§11.3.3(生成后自测);`crypto/drbg.c` 文件头与各函数注释
- Woodage & Shumow, "The Security of HMAC_DRBG" (2018), https://eprint.iacr.org/2018/349.pdf —— `drbg_hmac_generate()` 追加 32 字节 CRNG 附加输入的依据(`crypto/drbg.c:177`–`:188`)
- 本系列:[00-crypto-overview.md](./00-crypto-overview.md)、[01-crypto-core.md](./01-crypto-core.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[06-crypto-asymmetric.md](./06-crypto-asymmetric.md)(`crypto_stdrng_get_bytes()` 的调用者)、[12-crypto-userspace.md](./12-crypto-userspace.md)(AF_ALG rng、Netlink DELRNG)
