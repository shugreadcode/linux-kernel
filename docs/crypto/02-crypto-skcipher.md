# 02 skcipher 与 lskcipher API

> **对应源码**:`include/crypto/skcipher.h`、`include/crypto/internal/skcipher.h`、`include/crypto/scatterwalk.h`、`include/linux/bpf_crypto.h`、`crypto/skcipher.c`、`crypto/lskcipher.c`、`crypto/scatterwalk.c`、`crypto/skcipher.h`、`crypto/bpf_crypto_skcipher.c`、`kernel/bpf/crypto.c`
> **内核版本**:v7.3.9

## 1. 概述

skcipher(symmetric key cipher,对称密钥密码)API 是内核 Crypto 子系统对"分组密码 + 工作模式"的统一抽象:调用者用算法名(`cbc(aes)`、`ctr(aes)`、`xts(chacha12)` …)申请一个 `struct crypto_skcipher` 句柄,填一个 `struct skcipher_request`,再调 `crypto_skcipher_encrypt()/decrypt()`,不必关心背后是通用 C 实现、AES-NI 一类的指令加速,还是硬件引擎。算法注册、查找、模板实例化的通用机制见 [00-crypto-overview.md](./00-crypto-overview.md) 与 [01-crypto-core.md](./01-crypto-core.md),本篇只讲 skcipher 这一类型自己的东西:

1. **API 语义与请求生命周期**:`crypto_skcipher`(算法 + 密钥句柄,可并发共享)与 `skcipher_request`(单次操作,不可并发复用)的分工;`reqsize` 的含义与来源;同步(`crypto_sync_skcipher` + `SYNC_SKCIPHER_REQUEST_ON_STACK`)与异步(`-EINPROGRESS`/`-EBUSY` + 完成回调)两种用法及各自的约束。
2. **walk 机制**:`skcipher_walk`(`crypto/skcipher.c`)如何把任意形状的 src/dst scatterlist 按 `walksize`/`chunksize`/`blocksize` 切成算法一次能处理的块,并处理跨页、跨 sg 元素、未对齐和"剩余不足一块";它下面的 `scatter_walk`(`crypto/scatterwalk.c`、`include/crypto/scatterwalk.h`)提供 scatterlist 游标与拷贝原语。
3. **lskcipher(linear symmetric key cipher,线性缓冲对称密码)与 skcipher 的关系**:lskcipher 以线性 `src/dst` 指针 + `siv`(IV + 内部状态)为接口、没有请求对象、天然同步。v7.3.9 中 `ecb`/`cbc` 等简单模式只注册为 lskcipher 实例;`crypto_alloc_skcipher()` 查到 lskcipher 后由 skcipher 前端现场包一层适配器(`crypto_init_lskcipher_ops_sg()`),再经 `skcipher_walk` 驱动。

此外覆盖算法提供者一侧的注册接口(`crypto_register_skcipher()`、`skcipher_alloc_instance_simple()`、`skcipher_register_instance()` 及 lskcipher 对应物)、`scatterwalk_*` 辅助函数,以及 BPF 侧的 `crypto/bpf_crypto_skcipher.c` + `kernel/bpf/crypto.c`。

```text
调用者(dm-crypt / fscrypt / blk-crypto / IPsec / AF_ALG / BPF …)
  │ crypto_alloc_skcipher / crypto_skcipher_setkey / skcipher_request_* / encrypt / decrypt
  ▼
include/crypto/skcipher.h ──► crypto/skcipher.c(crypto_skcipher_type 前端)
                                ├─ 原生 skcipher 实现:alg->encrypt(req)   ← 硬件、SIMD glue、cryptd/simd、ctr/xts/lrw 模板
                                ├─ lskcipher 包装:crypto_init_lskcipher_ops_sg() + crypto_lskcipher_*_sg()
                                └─ skcipher_walk_virt()/skcipher_walk_done()   ← 也被 aead 实现复用
                                      ▼
                                crypto/lskcipher.c(crypto_lskcipher_type 前端)
                                └─ alg->encrypt(tfm, src, dst, len, siv, flags)   ← ecb/cbc/arc4
                                      ▼
                                include/crypto/scatterwalk.h + crypto/scatterwalk.c(scatter_walk 游标)
```

**v7.3.9 与旧资料的命名差异**(按旧名 `rg` 不到时先查这里):

| 旧名/旧说法 | v7.3.9 实际情况 |
| --- | --- |
| `SKCIPHER_REQUEST_ON_STACK(req, tfm)` | 已删除,只剩 `SYNC_SKCIPHER_REQUEST_ON_STACK`(`include/crypto/skcipher.h:221`),且只接受 `struct crypto_sync_skcipher *`(宏内做类型检查) |
| `crypto_skcipher_walksize()` | 不存在(`include/linux/crypto.h:111` 的注释仍提到它,属于过期注释);`walksize` 只是 `struct skcipher_alg` 的字段(`include/crypto/skcipher.h:162`),用 `crypto_skcipher_alg(tfm)->walksize` 读,`/proc/crypto` 的 `walksize` 行也来自它 |
| `scatterwalk_done()`、`scatterwalk_copychunks()`、`scatterwalk_map_and_copy()` 负责拷贝 | `scatterwalk_done()` 拆成 `scatterwalk_done_src()`/`scatterwalk_done_dst()`;拷贝改用 `memcpy_{from,to}_scatterwalk()`/`memcpy_{from,to}_sglist()`/`memcpy_sglist()`;`scatterwalk_map_and_copy()` 只是 `memcpy_{from,to}_sglist()` 的兼容包装(`include/crypto/scatterwalk.h:242`) |
| BPF kfunc `bpf_crypto_skcipher_encrypt/decrypt` | 不存在;kfunc 名为 `bpf_crypto_encrypt()`/`bpf_crypto_decrypt()`(`kernel/bpf/crypto.c:341`/`:320`);`crypto/bpf_crypto_skcipher.c` 只注册一个名为 `"skcipher"` 的 `struct bpf_crypto_type`,底层实际用的是 **lskcipher** |
| `CONFIG_CRYPTO_LSKCIPHER` | 不存在;`lskcipher.o` 随 `CONFIG_CRYPTO_SKCIPHER2` 一起链入 `crypto_skcipher.o`(`crypto/Makefile:21`–`24`) |
| `cbc(aes)` 是 skcipher 实例 | 本版 `cbc` 模板只创建 lskcipher 实例(`crypto/cbc.c:138(crypto_cbc_create)`),skcipher API 透明包装 |

## 2. 关键数据结构

### 2.1 对象关系

```mermaid
flowchart LR
    A["struct skcipher_alg<br/>setkey / encrypt / decrypt / export / import / init / exit<br/>walksize<br/>co: skcipher_alg_common(min/max_keysize, ivsize, chunksize, statesize, base: crypto_alg)"]
    T["struct crypto_skcipher<br/>reqsize<br/>base: crypto_tfm(__crt_alg → A, __crt_ctx[] 算法上下文)"]
    R["struct skcipher_request<br/>cryptlen / iv / src / dst<br/>base: crypto_async_request(complete, data, tfm, flags)<br/>__ctx[]: reqsize 字节私有区"]
    L["struct crypto_lskcipher<br/>base: crypto_tfm(无 reqsize)"]
    LA["struct lskcipher_alg<br/>setkey / encrypt / decrypt / init / exit<br/>co: skcipher_alg_common"]
    I["struct skcipher_instance<br/>free<br/>union( s.base: crypto_instance, alg: skcipher_alg )"]
    W["struct skcipher_walk<br/>in / out: scatter_walk(src.virt.addr, dst.virt.addr)<br/>nbytes / total / page / buffer / oiv / iv / ivsize<br/>flags / blocksize / stride / alignmask"]
    A -- "crypto_skcipher_init_tfm" --> T
    T -- "req->base.tfm;多个 req 可共享一个 tfm" --> R
    T -. "cra_type == crypto_lskcipher_type 时:<br/>ctx 存 crypto_lskcipher *,req->__ctx 存对齐的 IV+state" .-> L
    L --> LA
    I -- "alg" --> A
    W -- "skcipher_walk_virt(walk, req)" --> R
```

### 2.2 结构体一览

| 结构体 | 定义位置 | 关键字段与含义 |
| --- | --- | --- |
| `struct crypto_skcipher` | `include/crypto/skcipher.h:53` | `reqsize`(`:54`):每个请求私有区 `__ctx[]` 的字节数;`base`:`crypto_tfm`,其 `__crt_ctx` 是算法上下文(轮密钥等) |
| `struct crypto_sync_skcipher` | `include/crypto/skcipher.h:59` | 只是 `struct crypto_skcipher base` 的包装类型,用于类型检查,保证 `SYNC_SKCIPHER_REQUEST_ON_STACK` 只配合同步算法 |
| `struct skcipher_request` | `include/crypto/skcipher.h:40` | `cryptlen`:本次处理字节数;`iv`:IV 缓冲,完成后被更新为下一次可用的 IV;`src`/`dst`:scatterlist;`base`:`crypto_async_request`(回调、`data`、`tfm`、`flags`);`__ctx[]`:实现私有区,大小 `reqsize` |
| `struct skcipher_alg_common` | `include/crypto/skcipher.h:86`–`95` | `min_keysize`/`max_keysize`、`ivsize`、`chunksize`、`statesize`、`base`(`crypto_alg`);被 `skcipher_alg.co` 与 `lskcipher_alg.co` 共用,使两种算法类型共享同一套校验(`skcipher_prepare_alg_common()`) |
| `struct skcipher_alg` | `include/crypto/skcipher.h:152` | `setkey`/`encrypt`/`decrypt`/`export`/`import`/`init`/`exit` 回调(`:153`–`160`);`walksize`(`:162`);`co`(匿名 union 成员,`.min_keysize` 等可直接访问) |
| `struct crypto_lskcipher` | `include/crypto/skcipher.h:63` | 只有 `base`;没有 `reqsize`,没有请求对象 |
| `struct lskcipher_alg` | `include/crypto/skcipher.h:203` | `encrypt/decrypt(tfm, src, dst, len, siv, flags)`(`:206`–`209`):`siv` 长度为 `ivsize + statesize`;`co` |
| `struct skcipher_instance` | `include/crypto/internal/skcipher.h:27` | `free` 回调 + union:`s.base`(`crypto_instance`,前面用 `head[]` 填充到 `offsetof(struct skcipher_alg, base)`)与 `alg`(`skcipher_alg`)重叠——实例既是 `crypto_instance` 又是 `skcipher_alg`;`skcipher_register_instance()` 强制要求 `free` 非空(`WARN_ON(!inst->free)`,`crypto/skcipher.c:765`),实例销毁时由 `crypto_skcipher_free_instance()`(`:565`)回调它;`lskcipher_instance` 同构(`:38`) |
| `struct crypto_skcipher_spawn` | `include/crypto/internal/skcipher.h:49` | `struct crypto_spawn base`;模板用 `crypto_grab_skcipher()` 抓取底层 skcipher 算法(`:139`) |
| `struct skcipher_walk` | `include/crypto/internal/skcipher.h:57` | `in`/`out`:union,算法只读 `walk->src.virt.addr`/`walk->dst.virt.addr`,API 内部当作 `scatter_walk in/out`;`nbytes`:本步可处理字节数;`total`:剩余总字节;`page`(COPY 路径的 bounce page)/`buffer`(SLOW 路径或对齐 IV 的缓冲)/`oiv`(调用者的 IV)/`iv`(实际使用的 IV);`flags`(`SKCIPHER_WALK_*`);`blocksize`/`stride`/`alignmask` |
| `struct skcipher_ctx_simple` | `include/crypto/internal/skcipher.h:273` | `struct crypto_cipher *cipher`:`skcipher_alloc_instance_simple()` 默认的 tfm 上下文 |
| `struct scatter_walk` | `include/crypto/algapi.h:110` | `addr`(当前映射地址,必须是第一个成员以便与 `skcipher_walk.src.virt.addr` 重叠)、`sg`、`offset` |
| `struct bpf_crypto_type` | `include/linux/bpf_crypto.h:6` | `alloc_tfm/free_tfm/has_algo/setkey/setauthsize/encrypt/decrypt/ivsize/statesize/get_flags/owner/name[14]`:BPF crypto 框架与具体算法类型之间的 ops 表 |

### 2.3 三个"size":blocksize、chunksize、walksize

| 字段 | 含义 | 例:`arch/x86/crypto/aesni-intel_glue.c` 的 alg 表 |
| --- | --- | --- |
| `cra_blocksize` | 算法一次能处理的最小单位;walk 用它判断"剩余不足一块"(`crypto/skcipher.c:216`、`:221`);`crypto_skcipher_blocksize()` 返回它(`include/crypto/skcipher.h:439`) | CBC/ECB:16;CTR:1(`:566`) |
| `chunksize` | IV 的粒度:即使 `blocksize == 1`(流式模式),增量更新也必须按 `chunksize` 的整数倍进行,因为 IV 没有子块粒度(`include/crypto/skcipher.h:466`–`471` 的注释);未设置时 `skcipher_prepare_alg_common()` 把它默认为 `cra_blocksize`(`crypto/skcipher.c:681`);lskcipher 要求它是 2 的幂(`crypto/lskcipher.c:354`),因为 `crypto_lskcipher_crypt_unaligned()` 用 `chunk &= ~(cs - 1)` 取整(`:101`) | CTR:16(`:573`);XTS:16 |
| `walksize` | walk 每一步**希望**交给算法的字节数:能并行处理多块的实现(AES-NI 的 CBC/XTS、arm64 NEON)把它设为 `chunksize` 的倍数,摊薄每次调用的固定开销;默认等于 `chunksize`(`crypto/skcipher.c:701`);上限 `PAGE_SIZE / 8`(`:698`) | CBC-AESNI:`2 * AES_BLOCK_SIZE`(`:556`);XTS-AESNI:32(`:590`) |

`stride`(`skcipher_walk.stride`)是 walk 实际使用的步长:原生 skcipher 取 `walksize`,被包装的 lskcipher 取 `chunksize`(`crypto/skcipher.c:313`、`:315`)。

## 3. 核心流程

### 3.1 一次 skcipher 操作的完整生命周期

```text
crypto_alloc_skcipher("xts(aes)", type, mask)          crypto/skcipher.c:634
  └─ crypto_alloc_tfm_node(name, &crypto_skcipher_type, type, mask)   查找/实例化见 01 篇
      └─ crypto_create_tfm_node() → crypto_skcipher_init_tfm()          crypto/skcipher.c:527
          ├─ skcipher_set_needkey():max_keysize != 0 则置 CRYPTO_TFM_NEED_KEY        :371
          ├─ [lskcipher 算法] reqsize = 对齐填充 + ivsize + statesize;crypto_init_lskcipher_ops_sg()
          └─ [原生 skcipher] reqsize = cra_reqsize;有 alg->exit 则记录;调 alg->init()
crypto_skcipher_setkey(tfm, key, keylen)               crypto/skcipher.c:398
  ├─ 校验 keylen ∈ [min_keysize, max_keysize];key 未对齐则经临时缓冲(skcipher_setkey_unaligned)
  └─ 成功后清 CRYPTO_TFM_NEED_KEY,失败则置位
skcipher_request_alloc(tfm, gfp)  或  SYNC_SKCIPHER_REQUEST_ON_STACK(req, tfm)
skcipher_request_set_callback(req, flags, complete, data)   include/crypto/skcipher.h:903
skcipher_request_set_crypt(req, src, dst, cryptlen, iv)     include/crypto/skcipher.h:929
crypto_skcipher_encrypt(req)                          crypto/skcipher.c:435
  ├─ NEED_KEY → -ENOKEY
  ├─ lskcipher 包装 → crypto_lskcipher_encrypt_sg()    crypto/lskcipher.c:204(解密走 crypto_lskcipher_decrypt_sg(),:213)
  └─ 原生 → alg->encrypt(req):同步返回 0/错误;异步返回 -EINPROGRESS/-EBUSY
crypto_wait_req(err, &wait)                           include/linux/crypto.h:381(异步时等待)
skcipher_request_free(req)                            include/crypto/skcipher.h:866(栈上请求随作用域结束)
crypto_free_skcipher(tfm) → crypto_destroy_tfm()      include/crypto/skcipher.h:328、crypto/api.c:617
```

### 3.2 `crypto_skcipher` 与 `skcipher_request` 的分工

- **`crypto_skcipher` 是"算法 + 密钥"的句柄**:`setkey` 把密钥写进 `__crt_ctx`;`skcipher_alg` 的 `@encrypt` 注释要求 encrypt/decrypt 不得修改 tfm 上下文,因为它们可能与同一 tfm 并发调用(`include/crypto/skcipher.h:118`–`119`)。因此一个 tfm 可以被多个请求**并发**复用,典型做法是少量 tfm 配合请求队列(如 `dm-crypt` 的 `cc->cipher_tfm.tfms[]`,`drivers/md/dm-crypt.c:2308`)。
- **`skcipher_request` 是"一次操作"的句柄**:持有 `src/dst/cryptlen/iv`、完成回调和实现的私有区 `__ctx[]`。一个 req 同一时刻只能有一个 in-flight 操作;异步实现常把 `__ctx[]` 当作子请求或硬件描述符的存放处(`crypto_skcipher_set_reqsize(tfm, sizeof(struct xxx_reqctx))`)。
- **`reqsize` 的三个来源**:① 实现在 `->init()` 里用 `crypto_skcipher_set_reqsize()` 设置(`include/crypto/internal/skcipher.h:187`;`_dma` 变体额外按 `crypto_dma_align()` 对齐,`:193`);② 未设置则取 `cra_reqsize`(`crypto/skcipher.c:546`);③ lskcipher 包装由前端固定为"对齐填充 + ivsize + statesize"(`crypto/skcipher.c:538`–`541`),`__ctx[]` 被用作对齐的 `siv` 缓冲。`skcipher_request_alloc()` 按这个大小 `kmalloc`(`include/crypto/skcipher.h:847`),`skcipher_request_zero()` 也按它清零(`:871`)。

### 3.3 同步与异步

| 维度 | 异步用法(通用) | 同步用法 |
| --- | --- | --- |
| 分配 | `crypto_alloc_skcipher(name, type, mask)`;需要异步实现时 `type = mask = CRYPTO_ALG_ASYNC` | `crypto_alloc_sync_skcipher(name, type, mask)`(`crypto/skcipher.c:641`):`mask \|= CRYPTO_ALG_ASYNC \| CRYPTO_ALG_SKCIPHER_REQSIZE_LARGE`,`type` 清掉这两位,因此只会选中同步且 `reqsize ≤ 384` 的实现;分配后再 `WARN_ON(reqsize > MAX_SYNC_SKCIPHER_REQSIZE)` |
| 请求对象 | `skcipher_request_alloc()` 堆分配,或嵌入调用者自己的对象 | `SYNC_SKCIPHER_REQUEST_ON_STACK(req, tfm)`:在栈上放 `sizeof(struct skcipher_request) + 384` 字节、按 `CRYPTO_MINALIGN` 对齐的缓冲,宏内部已把 `req->base.tfm` 指向 `tfm`(`include/crypto/skcipher.h:221`–`228`) |
| 返回值 | `0`(已完成)、`-EINPROGRESS`(已提交)、`-EBUSY`(队列满,进入 backlog)或其他负错误 | 只会返回 `0` 或负错误 |
| 完成通知 | `req->base.complete(req->base.data, err)`,可能在硬中断/软中断/kthread 中调用,不能睡眠;常配 `crypto_req_done` + `DECLARE_CRYPTO_WAIT` + `crypto_wait_req()` | 回调永远不被调用;不少调用者直接传 `NULL`(`block/blk-crypto-fallback.c:258`、`fs/crypto/crypto.c:131`) |
| 典型用户 | `dm-crypt`(`CRYPTO_TFM_REQ_MAY_BACKLOG`,`drivers/md/dm-crypt.c:1448`)、IPsec、virtio-crypto 等硬件路径 | `fscrypt`(`fs/crypto/crypto.c:127`)、`blk-crypto-fallback`(`block/blk-crypto-fallback.c:247`)、`net/ceph/crypto.c:267`、`net/mac802154/llsec.c:625` |

**`SYNC_SKCIPHER_REQUEST_ON_STACK` 的使用限制**(都可在源码中落到具体位置):

1. 只能配合 `struct crypto_sync_skcipher *`:宏用 `crypto_sync_skcipher_tfm((_tfm))` 做类型检查(`include/crypto/skcipher.h:227`),传普通 `crypto_skcipher *` 编译报错;而 `crypto_sync_skcipher` 只能从 `crypto_alloc_sync_skcipher()` 得到,该函数保证实现不带 `CRYPTO_ALG_ASYNC` 且 `reqsize ≤ MAX_SYNC_SKCIPHER_REQSIZE`(384)。同步实现保证 `encrypt/decrypt` 返回时操作已完成,栈上的请求不会在返回后再被引用——这正是旧的、不限同步的 `SKCIPHER_REQUEST_ON_STACK` 被删除的原因。
2. 宏不初始化 `base.flags/complete/data` 和 `src/dst/iv`:使用前必须 `skcipher_request_set_crypt()`;若希望 walk 在需要内存时用 `GFP_KERNEL`,还要 `skcipher_request_set_callback(req, CRYPTO_TFM_REQ_MAY_SLEEP, ...)`——`skcipher_walk_virt()` 只在 `MAY_SLEEP` 置位且 `atomic == false` 时设置 `SKCIPHER_WALK_SLEEP`(`crypto/skcipher.c:297`),否则 `skcipher_walk_gfp()` 返回 `GFP_ATOMIC`(`:42`)。
3. 不能在硬中断上下文使用 walk 型实现:`skcipher_walk_first()` 对 `in_hardirq()` 直接 `WARN_ON_ONCE` 并返回 `-EDEADLK`(`crypto/skcipher.c:268`),因为 SLOW/COPY 路径可能分配内存、HIGHMEM 下 `scatterwalk_map()` 要 `kmap_local_page()`。
4. 请求生命周期受作用域约束:`fscrypt` 把宏和加解密放在同一个 `{ }` 块里(`fs/crypto/crypto.c:126`–`141`),避免"栈请求逃逸"。

同步实现若 `reqsize > 384`(如 `arch/x86/crypto/aria_gfni_avx512_glue.c:182` 的 `.cra_flags = CRYPTO_ALG_SKCIPHER_REQSIZE_LARGE`)必须打上该标志(复用 `CRYPTO_ALG_OPTIONAL_KEY` 位,`include/crypto/internal/skcipher.h:22`),让 `crypto_alloc_sync_skcipher()` 在查找阶段就排除它,而不是分配后才 WARN。

### 3.4 skcipher_walk:按 stride 切块并处理跨页/跨元素

walk 是 skcipher 实现的通用"游标":实现只需写一个循环,每轮拿到一对**连续虚拟地址** `walk.src.virt.addr`/`walk.dst.virt.addr` 和长度 `walk.nbytes`,处理完后调 `skcipher_walk_done(&walk, 0)`。

```text
skcipher_walk_virt(walk, req, atomic)              crypto/skcipher.c:283
  ├─ total = cryptlen;iv = oiv = req->iv;flags = SLEEP if (MAY_SLEEP && !atomic)
  ├─ !total → return 0(nbytes 保持 0,循环体不执行)
  ├─ scatterwalk_start(&in, src) / scatterwalk_start(&out, dst)
  ├─ blocksize/ivsize/alignmask 来自 tfm;stride = lskcipher ? chunksize : walksize
  └─ skcipher_walk_first()                          :266
        ├─ in_hardirq() → -EDEADLK
        ├─ IV 地址未按 alignmask 对齐 → skcipher_copy_iv():kmalloc 对齐缓冲,stride 之后放 IV   :244
        └─ skcipher_walk_next()                     :210
              ├─ bsize = min(stride, max(total, blocksize))        ← 本步"至少要凑齐"的长度   :216
              ├─ n = clamp(in) ∧ clamp(out)                         ← 当前 sg 元素(及页)内可用长度 :217-218
              ├─ n < bsize:
              │     total < blocksize → skcipher_walk_done(walk, -EINVAL)   ← 长度不是块的整数倍  :221-222
              │     否则 skcipher_next_slow(bsize)  :143   SLOW:把 bsize 字节 memcpy 进对齐临时缓冲(可跨 sg 元素),原地处理
              ├─ in.offset | out.offset 未按 alignmask 对齐:
              │     __get_free_page() 失败 → slow;否则 skcipher_next_copy()  :173   COPY:先把 n 字节拷进 page,原地处理
              └─ 否则 skcipher_next_fast()          :190   DIFF(in/out 页或页内偏移不同)→ 分别 map;否则同一地址

skcipher_walk_done(walk, res)                      crypto/skcipher.c:71
  ├─ n = nbytes - res(res > 0 表示算法有未处理字节,如 lskcipher 的剩余;SLOW 路径下 res > 0 视为 -EINVAL)
  ├─ FAST:scatterwalk_advance(&in, n) + scatterwalk_done_dst(&out, n)
  ├─ DIFF:scatterwalk_done_src(&in, n) + scatterwalk_done_dst(&out, n)
  ├─ COPY:advance in;map out;memcpy(out ← page, n);done_dst
  ├─ SLOW:memcpy_to_scatterwalk(&out, buffer, n)(in 在 next_slow 中已推进)
  ├─ total -= n;nbytes = 0;若 SLEEP 则 cond_resched()
  ├─ total > 0:清 SLOW/COPY/DIFF 标志 → return skcipher_walk_next()(尾调用,不增加栈深)
  └─ total == 0:iv != oiv → memcpy(oiv, iv, ivsize) 把更新后的 IV 写回调用者;释放 buffer/page
```

要点:

- **切块粒度由 `bsize`/`n` 共同决定**:每步最多 `stride` 字节,但会被当前 sg 元素边界和(HIGHMEM 下)页边界截断(`scatterwalk_clamp()`,`include/crypto/scatterwalk.h:52`);非 HIGHMEM 时单步可以跨页,但仍被 `PAGE_SIZE` 封顶——注释说明这是为了让 SIMD 实现不必长时间关抢占,也是 walk 的 bounce 页所需要的(`:62`–`78`)。
- **跨页/跨元素**:clamp 保证一步不越过 sg 元素;`skcipher_next_fast()` 用 `offset_in_page` 之差和页指针之差判断 in/out 是否同一地址(`crypto/skcipher.c:194`–`197`),不同则分别 map 并置 `SKCIPHER_WALK_DIFF`。
- **未对齐**:sg 偏移或 IV 地址不满足 `alignmask` 时走 COPY/`skcipher_copy_iv()`;本元素内剩余不足一块走 SLOW。这三条路径都会分配内存(`kzalloc`/`__get_free_page`/`kmalloc`),`gfp` 由 `skcipher_walk_gfp()` 决定。这也是 `CRYPTO_ALG_ALLOCATES_MEMORY` 注释里对调用者的约束来源:IV 与 sg 元素按 `alignmask` 对齐、按 `walksize` 切分后每块不跨页/跨元素(`include/linux/crypto.h:107`–`112`);满足这些条件就只走 FAST 路径,不会分配内存。
- **长度校验与跨元素拼块**:`skcipher_prepare_alg_common()` 不检查 `cryptlen`;walk 中若 `total < blocksize` 则返回 `-EINVAL`(`:221`)。FAST 路径下 `walk.nbytes` 可能被 sg 元素边界截断成非块整数倍(如 100 字节),算法处理整块部分后把剩余(4 字节)作为 `res` 传给 `skcipher_walk_done()`,FAST/DIFF/COPY 路径下这些字节不被消费;下一步 `n < bsize` 且 `total ≥ blocksize`,于是走 SLOW 路径把跨元素的一整块(16 字节)凑进临时缓冲再处理。
- **AEAD 复用**:`skcipher_walk_aead_encrypt/decrypt()`(`:349`/`:359`)用 `scatterwalk_start_at_pos()` 跳过 assoclen,`stride = chunksize`,供 GCM/CCM/ChaCha20-Poly1305 等实现驱动([05-crypto-aead.md](./05-crypto-aead.md))。

### 3.5 lskcipher:线性缓冲接口与 sg 适配器

lskcipher 的 `encrypt/decrypt` 直接吃 `src/dst` 线性地址与 `siv`(IV 后紧跟 `statesize` 字节的内部状态),没有 scatterlist、没有请求对象,因此:

- **天然同步、可重入**:`encrypt` 不得修改 tfm 上下文(`include/crypto/skcipher.h:183`–`185`)。
- **增量处理靠 flags**:`CRYPTO_LSKCIPHER_FLAG_CONT`(本次是上一次的延续,`siv` 中已含更新后的 IV/状态)和 `CRYPTO_LSKCIPHER_FLAG_FINAL`(最后一次调用;此时若仍有不足一块的剩余,算法应报错,参见 `crypto_cbc_decrypt()` 的 `rem && final ? -EINVAL : rem`,`crypto/cbc.c:135`)。返回值 `> 0` 表示未处理的剩余字节数。
- **公开 API 永远只发 FINAL**:`crypto_lskcipher_encrypt()/decrypt()`(`crypto/lskcipher.c:143`/`:152`)经 `crypto_lskcipher_crypt()`(`:126`)调用;`src/dst/siv` 任一未对齐时走 `crypto_lskcipher_crypt_unaligned()`(`:69`):用两个 `PAGE_SIZE` 缓冲按 `chunksize` 倍数分块、逐块 `memcpy` 后调用算法,并在每块上传 CONT/FINAL 标志模拟增量调用。
- **sg 适配器**:`crypto_lskcipher_crypt_sg()`(`:161`)把 `skcipher_request` 翻译成 lskcipher 调用——
  1. `siv = PTR_ALIGN(skcipher_request_ctx(req), alignmask + 1)`,拷入 `req->iv` 的前 `ivsize` 字节;其后的 state 区由 `crypto_skcipher_import()` 预先填入或保留上一次请求的值;
  2. `flags`:`MAY_SLEEP` 透传,`CRYPTO_SKCIPHER_REQ_CONT` → `CONT`,没有 `CRYPTO_SKCIPHER_REQ_NOTFINAL` 则置 `FINAL`(`:182`–`186`);
  3. `skcipher_walk_virt(&walk, req, false)`,循环对每个 `walk.nbytes` 调用算法,**仅当 `walk.nbytes == walk.total`(最后一块)时保留 `FINAL`**,其余块清掉(`:190`–`195`);返回的剩余字节数交给 `skcipher_walk_done()`;
  4. 每轮之后置 `CONT`;循环结束把 `siv` 前 `ivsize` 字节拷回 `req->iv`(`:199`)。

`CRYPTO_SKCIPHER_REQ_CONT`/`NOTFINAL` 配合 `crypto_skcipher_export()/import()`(`crypto/skcipher.c:497`/`:508`;lskcipher 包装时从 `__ctx[]` 中 `ivsize` 之后拷出/拷入 `statesize` 字节,`:461`–`:484`)实现"分多次 recvmsg 解密一个流":AF_ALG 的 `algif_skcipher` 在 `MSG_MORE` 时置 `NOTFINAL`,完成后 `export` 状态;下一次请求前 `import` 并置 `CONT`(`crypto/algif_skcipher.c:148`、`:180`、`:79`–`95`)。对原生 skcipher,`statesize == 0` 时 `skcipher_prepare_alg()` 把 `export/import` 填成空函数(`crypto/skcipher.c:704`–`706`)。

### 3.6 算法注册与模板实例化

```text
原生 skcipher 实现(硬件 / SIMD glue / cryptd、simd / ctr、xts、lrw、cts 等需要 sg 的模板)
  └─ crypto_register_skcipher(alg)                 crypto/skcipher.c:716
      └─ skcipher_prepare_alg()                    :689
          ├─ skcipher_prepare_alg_common()         :672
          │     ivsize ≤ PAGE_SIZE/8、chunksize ≤ PAGE_SIZE/8、statesize ≤ PAGE_SIZE/2、ivsize+statesize ≤ PAGE_SIZE/2
          │     chunksize 默认 = cra_blocksize;清掉 cra_flags 的类型位
          ├─ walksize ≤ PAGE_SIZE/8,默认 = chunksize
          ├─ statesize == 0 → noimport/noexport;非 0 则 import/export 必须成对,否则 -EINVAL
          └─ cra_type = &crypto_skcipher_type;cra_flags |= CRYPTO_ALG_TYPE_SKCIPHER
      └─ crypto_register_alg()

用 skcipher_alloc_instance_simple 的模板(ctr、xctr 等)
  └─ tmpl->create():
        inst = skcipher_alloc_instance_simple(tmpl, tb)        crypto/skcipher.c:831
          ├─ crypto_check_attr_type(tb, CRYPTO_ALG_TYPE_SKCIPHER, &mask)
          ├─ 实例上下文只放一个 crypto_cipher_spawn,crypto_grab_cipher() 抓单块 cipher
          ├─ crypto_inst_setname():cra_name = "ctr(aes)",cra_driver_name = "ctr-aes-generic" 之类
          ├─ 默认 blocksize/alignmask/priority/min/max_keysize/ivsize 继承底层 cipher;ivsize = cra_blocksize
          └─ 默认 setkey/init/exit:skcipher_setkey_simple / skcipher_init_tfm_simple / skcipher_exit_tfm_simple
             (ctx 为 skcipher_ctx_simple { struct crypto_cipher *cipher },init 时 crypto_spawn_cipher())
        填 encrypt/decrypt 后 skcipher_register_instance(tmpl, inst)       crypto/skcipher.c:760
          └─ WARN_ON(!inst->free) → skcipher_prepare_alg(&inst->alg) → crypto_register_instance()

lskcipher 实现(arc4 直接注册;ecb / cbc 模板)
  └─ crypto_register_lskcipher(alg)                crypto/lskcipher.c:363
      └─ lskcipher_prepare_alg()                   :345(skcipher_prepare_alg_common;chunksize 必须是 2 的幂;cra_type = &crypto_lskcipher_type)
  └─ lskcipher_alloc_instance_simple(tmpl, tb)     :480
        ├─ 先按名字抓 lskcipher;抓不到且模板名不是 "ecb" 时改抓 "ecb(<name>)"
        │   (所以 cbc(aes) 是 lskcipher 实例,底层是 ecb(aes) lskcipher 实例,再底层是 aes 单块 cipher)
        ├─ 禁止嵌套(cra_flags & CRYPTO_ALG_INSTANCE → -ELOOP);要求底层 ivsize == 0
        └─ 默认 ctx 为 struct crypto_lskcipher *,默认 setkey/init/exit 转调底层 lskcipher
  └─ lskcipher_register_instance(tmpl, inst)       :407
      (内层 tfm 由 crypto_lskcipher_init_tfm() :230 创建:有 alg->exit 则记录 crypto_lskcipher_exit_tfm,再调 alg->init)
```

**为什么 `crypto_alloc_skcipher("cbc(aes)")` 能拿到 lskcipher 实例**:`crypto_skcipher_type` 的 `maskset = CRYPTO_ALG_TYPE_SKCIPHER_MASK = 0x0e`、`type = CRYPTO_ALG_TYPE_SKCIPHER = 0x05`(`crypto/skcipher.c:29`、`:618`–`620`);lskcipher 的类型位是 `0x04`(`include/linux/crypto.h:27`)。`(0x04 ^ 0x05) & 0x0e == 0`,所以查找时两种类型都匹配,再按 `cra_priority` 选最优;而 `crypto_lskcipher_type` 的 `maskset` 是完整的 `CRYPTO_ALG_TYPE_MASK`(`crypto/lskcipher.c:294`–`296`),`crypto_alloc_lskcipher()` 只接受 lskcipher。选中 lskcipher 后,`crypto_skcipher_init_tfm()` 发现 `cra_type != &crypto_skcipher_type`,于是把 `reqsize` 设为对齐 IV+state 的大小,并调用 `crypto_init_lskcipher_ops_sg()` 用**同一个 `crypto_alg`**、换 `crypto_lskcipher_type` 前端再创建一个 `crypto_lskcipher` tfm 存进 skcipher 的 ctx(`crypto/lskcipher.c:308`–`326`;`crypto_skcipher_extsize()` 为此把 ctx 扩展为 `sizeof(struct crypto_lskcipher *)`,`crypto/skcipher.c:557`)。硬件加速实现(如 `cbc-aes-aesni`,priority 400)是原生 skcipher,优先级高于通用 lskcipher 实例,所以 x86 上默认拿到的仍是 AES-NI 版本。

**适用场景差异**:

| | skcipher(原生) | lskcipher |
| --- | --- | --- |
| 数据布局 | 任意 scatterlist,由 walk 切块 | 单段线性缓冲 |
| 异步/硬件 | 支持(`CRYPTO_ALG_ASYNC`、backlog、DMA 引擎) | 不支持,调用即完成 |
| 实现复杂度 | 需自己驱动 `skcipher_walk` 循环、处理 IV 回写;若异步还要管理 `__ctx[]` 与完成路径 | 只需处理一段连续字节与 IV/状态,框架负责对齐、分块、sg 适配 |
| 典型实现者 | `ctr`/`xts`/`lrw`/`cts`/`hctr2`/`adiantum` 模板、`cryptd`/`simd` 包装、`arch/*/crypto` 与 `drivers/crypto` | `arc4`、`ecb`/`cbc` 的通用实例、BPF crypto |

## 4. 关键代码走读

### 4.1 `crypto/skcipher.c:527(crypto_skcipher_init_tfm)` —— 原生与包装的分叉点

```c
static int crypto_skcipher_init_tfm(struct crypto_tfm *tfm)
{
	struct crypto_skcipher *skcipher = __crypto_skcipher_cast(tfm);
	struct skcipher_alg *alg = crypto_skcipher_alg(skcipher);

	skcipher_set_needkey(skcipher);

	if (tfm->__crt_alg->cra_type != &crypto_skcipher_type) {
		unsigned am = crypto_skcipher_alignmask(skcipher);
		unsigned reqsize;

		reqsize = am & ~(crypto_tfm_ctx_alignment() - 1);
		reqsize += crypto_skcipher_ivsize(skcipher);
		reqsize += crypto_skcipher_statesize(skcipher);
		crypto_skcipher_set_reqsize(skcipher, reqsize);

		return crypto_init_lskcipher_ops_sg(tfm);
	}
	/* ... 原生:reqsize = cra_reqsize;有 alg->exit 则 skcipher->base.exit = crypto_skcipher_exit_tfm();调 alg->init ... */
```

- `skcipher_set_needkey()`(`:371`):`max_keysize != 0` 的算法在 setkey 之前处于 `CRYPTO_TFM_NEED_KEY` 状态,`encrypt/decrypt` 直接返回 `-ENOKEY`(`:441`、`:454`)。
- 对齐填充 `am & ~(crypto_tfm_ctx_alignment() - 1)`:保证 `PTR_ALIGN(__ctx, alignmask + 1)` 之后仍有 `ivsize + statesize` 字节可用;`crypto_lskcipher_crypt_sg()` 与 `crypto_lskcipher_export/import()` 都按同一公式定位 `siv`。
- `crypto_init_lskcipher_ops_sg()`(`crypto/lskcipher.c:308`)先 `crypto_mod_get(calg)`(`:314`)再 `crypto_create_tfm(calg, &crypto_lskcipher_type)`(`:317`),并把 `tfm->exit` 设为 `crypto_lskcipher_exit_tfm_sg()`(`:324`),销毁 skcipher 时连带释放内层 lskcipher tfm。

### 4.2 `crypto/skcipher.c:210(skcipher_walk_next)` —— 三条路径的选择

```c
static int skcipher_walk_next(struct skcipher_walk *walk)
{
	unsigned int bsize;
	unsigned int n;

	n = walk->total;
	bsize = min(walk->stride, max(n, walk->blocksize));
	n = scatterwalk_clamp(&walk->in, n);
	n = scatterwalk_clamp(&walk->out, n);

	if (unlikely(n < bsize)) {
		if (unlikely(walk->total < walk->blocksize))
			return skcipher_walk_done(walk, -EINVAL);
slow_path:
		return skcipher_next_slow(walk, bsize);
	}
	walk->nbytes = n;

	if (unlikely((walk->in.offset | walk->out.offset) & walk->alignmask)) {
		if (!walk->page) {
			gfp_t gfp = skcipher_walk_gfp(walk);

			walk->page = (void *)__get_free_page(gfp);
			if (!walk->page)
				goto slow_path;
		}
		walk->flags |= SKCIPHER_WALK_COPY;
		return skcipher_next_copy(walk);
	}

	return skcipher_next_fast(walk);
}
```

- `bsize = min(stride, max(total, blocksize))`:剩余很多时本步想要 `stride` 字节;剩余很少时至少要 `blocksize`。`max(n, blocksize)` 的作用是在 `total < blocksize` 时让 `bsize = blocksize`,从而必然进入 `n < bsize` 分支并报 `-EINVAL`。
- `scatterwalk_clamp()` 先把已走完的 sg 元素跳到下一个,再取 `min3(nbytes, 元素剩余, limit)`。
- COPY 路径的 `walk->page` 只分配一次(`__get_free_page`),后续步复用;整个 walk 最多一页 bounce,这也是 `walksize`/`chunksize` 被限制在 `PAGE_SIZE / 8` 的原因。

### 4.3 `crypto/skcipher.c:143(skcipher_next_slow)` 与 `:244(skcipher_copy_iv)` —— 共用一个缓冲

```c
static int skcipher_next_slow(struct skcipher_walk *walk, unsigned int bsize)
{
	unsigned alignmask = walk->alignmask;
	unsigned n;
	void *buffer;

	if (!walk->buffer)
		walk->buffer = walk->page;
	buffer = walk->buffer;
	if (!buffer) {
		/* Min size for a buffer of bsize bytes aligned to alignmask */
		n = bsize + (alignmask & ~(crypto_tfm_ctx_alignment() - 1));

		buffer = kzalloc(n, skcipher_walk_gfp(walk));
		if (!buffer)
			return skcipher_walk_done(walk, -ENOMEM);
		walk->buffer = buffer;
	}

	buffer = PTR_ALIGN(buffer, alignmask + 1);
	memcpy_from_scatterwalk(buffer, &walk->in, bsize);
	walk->out.__addr = buffer;
	walk->in.__addr = walk->out.addr;
	/* ... nbytes = bsize;flags |= SKCIPHER_WALK_SLOW;return 0 ... */
```

- `skcipher_copy_iv()` 分配的缓冲大小是 `ALIGN(stride, alignmask + 1) + ivsize + 填充`(`:248`–`254`):前段给 SLOW 路径放数据,后段放 IV;所以 `skcipher_next_slow()` 先 `walk->buffer = walk->page`(COPY 的页可复用),再退到 `kzalloc`。
- SLOW 路径在设置阶段就把 `in` 推进了 `bsize` 字节(`memcpy_from_scatterwalk()` 内部每段调 `scatterwalk_done_src()`),`out` 在 `skcipher_walk_done()` 里用 `memcpy_to_scatterwalk()` 写回并推进。

### 4.4 `crypto/lskcipher.c:161(crypto_lskcipher_crypt_sg)` —— sg → 线性的翻译

```c
	ivsize = crypto_lskcipher_ivsize(tfm);
	ivs = PTR_ALIGN(ivs, crypto_skcipher_alignmask(skcipher) + 1);
	memcpy(ivs, req->iv, ivsize);

	flags = req->base.flags & CRYPTO_TFM_REQ_MAY_SLEEP;
	if (req->base.flags & CRYPTO_SKCIPHER_REQ_CONT)
		flags |= CRYPTO_LSKCIPHER_FLAG_CONT;
	if (!(req->base.flags & CRYPTO_SKCIPHER_REQ_NOTFINAL))
		flags |= CRYPTO_LSKCIPHER_FLAG_FINAL;

	err = skcipher_walk_virt(&walk, req, false);

	while (walk.nbytes) {
		err = crypt(tfm, walk.src.virt.addr, walk.dst.virt.addr,
			    walk.nbytes, ivs,
			    flags & ~(walk.nbytes == walk.total ?
			    0 : CRYPTO_LSKCIPHER_FLAG_FINAL));
		err = skcipher_walk_done(&walk, err);
		flags |= CRYPTO_LSKCIPHER_FLAG_CONT;
	}

	memcpy(req->iv, ivs, ivsize);
```

- **块可能跨 sg 元素**:FAST 路径下 `walk.nbytes` 可能不是 `chunksize` 的整数倍(被元素边界截断,例如 100 字节):算法只处理整块部分(96 字节)并返回剩余(4),`skcipher_walk_done()` 只消费 96;下一步 `n = 4 < bsize = 16` 而 `total ≥ blocksize`,于是走 SLOW 路径把跨元素边界的 16 字节凑进临时缓冲,并由 `nbytes == total` 决定是否带 FINAL。只有最后一步仍不足一块(`total < blocksize`)才是 `-EINVAL`。
- `skcipher_walk_done(&walk, err)` 把算法返回的剩余字节数当作 `res`:FAST 路径下这些字节不会被消费,留给下一步;这正是 `CRYPTO_SKCIPHER_REQ_NOTFINAL` 时"只处理整块、尾巴留给下一次请求"的实现方式。

### 4.5 `include/crypto/scatterwalk.h` —— scatterlist 游标原语

| 函数 | 位置 | 作用 |
| --- | --- | --- |
| `scatterwalk_start()` | `:29` | 把游标放到 sg 链表头:`sg = head;offset = head->offset` |
| `scatterwalk_start_at_pos()` | `:40` | 跳过 `pos` 字节(逐个元素减 `sg->length`),AEAD 用它跳过 assoclen |
| `scatterwalk_clamp()` | `:52` | 跳过已耗尽的元素;返回 `min3(nbytes, 本元素剩余, limit)`,HIGHMEM 下 `limit = PAGE_SIZE - offset_in_page(offset)`,否则 `PAGE_SIZE` |
| `scatterwalk_map()` / `scatterwalk_unmap()` | `:100` / `:150` | 计算虚拟地址(HIGHMEM 用 `kmap_local_page()`,否则 `page_address() + offset`),写 `walk->__addr` |
| `scatterwalk_next()` | `:141` | clamp + map,返回本段长度;调用者随后必须 `scatterwalk_done_src()` 或 `scatterwalk_done_dst()` |
| `scatterwalk_done_src()` / `scatterwalk_done_dst()` | `:170` / `:214` | unmap + `offset += nbytes`;dst 版在 `ARCH_IMPLEMENTS_FLUSH_DCACHE_PAGE` 的架构上还刷 dcache |
| `scatterwalk_advance()` | `:156` | 仅 `offset += nbytes`(不 unmap),给 in/out 同址的 FAST 路径用 |
| `scatterwalk_get_sglist()` | `:89` | 用两个 sg 条目(链到原链表)表示剩余数据 |
| `scatterwalk_map_and_copy()` | `:242` | 兼容包装:`out ? memcpy_to_sglist() : memcpy_from_sglist()` |

`crypto/scatterwalk.c` 提供 sg 与线性缓冲之间的拷贝:`memcpy_from_scatterwalk()`(`:33`)、`memcpy_to_scatterwalk()`(`:48`)按 `scatterwalk_next()` 逐段拷贝并推进游标;`memcpy_from_sglist()`/`memcpy_to_sglist()`(`:63`/`:76`)是"从指定偏移拷 N 字节"的一次性接口;`memcpy_sglist()`(`:100`)做 sg→sg 拷贝,处理 HIGHMEM 映射、同页不同偏移以及"源和目的完全是同一块内存"的去重。`scatterwalk_skip()`(`:18`)是跳过 N 字节的早期接口。

### 4.6 `crypto/scatterwalk.c:183(scatterwalk_ffwd)` —— 跳过前 N 字节

```c
struct scatterlist *scatterwalk_ffwd(struct scatterlist dst[2],
				     struct scatterlist *src,
				     unsigned int len)
{
	for (;;) {
		if (!len)
			return src;
		if (src->length > len)
			break;
		len -= src->length;
		src = sg_next(src);
	}

	sg_init_table(dst, 2);
	sg_set_page(dst, sg_page(src), src->length - len, src->offset + len);
	scatterwalk_crypto_chain(dst, sg_next(src), 2);

	return dst;
}
```

用途:实现先处理了开头若干字节,再把"剩余部分"作为一个新 scatterlist 交给下层算法,而不必复制数据。新链表最多两条:第一条是当前元素被 `len` 切剩的部分,第二条用 `sg_chain()` 链到原链表的下一个元素(没有则 `sg_mark_end()`,`scatterwalk_crypto_chain()`,`include/crypto/scatterwalk.h:20`)。`arch/x86/crypto/aesni-intel_glue.c:243`、`arch/riscv/crypto/aes-riscv64-glue.c:205` 的 CBC/CTS 用它在处理完首块后把余下数据交给并行实现。

### 4.7 BPF kfunc:`crypto/bpf_crypto_skcipher.c` 与 `kernel/bpf/crypto.c`

BPF 侧分两层:

1. **类型注册**(`crypto/bpf_crypto_skcipher.c`):模块 `bpf_crypto_skcipher` 在 `module_init` 中 `bpf_crypto_register_type(&bpf_crypto_lskcipher_type)`(`:69`–`71`;`bpf_crypto_register_type()` 按 `name` 去重后挂入全局链表,`kernel/bpf/crypto.c:60`),类型名 `"skcipher"`(`:66`)。注意 ops 表全部是 **lskcipher** 包装:`alloc_tfm = crypto_alloc_lskcipher(algo, 0, 0)`(`:8`),`has_algo = crypto_has_skcipher(algo, CRYPTO_ALG_TYPE_LSKCIPHER, CRYPTO_ALG_TYPE_MASK)`(`:18`),`encrypt/decrypt = crypto_lskcipher_encrypt/decrypt`(`:43`/`:49`)。因此 BPF 只能用有 lskcipher 实现的算法(`ecb(aes)`、`cbc(aes)`;`ctr(aes)` 在本版只有 skcipher 实现,`has_algo` 返回 false)。
2. **kfunc 本身**(`kernel/bpf/crypto.c`,由 `CONFIG_CRYPTO && CONFIG_BPF_SYSCALL` 编入,`kernel/bpf/Makefile:58`–`60`):

| kfunc | 位置 | 语义 |
| --- | --- | --- |
| `bpf_crypto_ctx_create(params, params__sz, err)` | `:145` | 按 `params->type`(`"skcipher"`)查类型、`has_algo(algo)`、`alloc_tfm` + `setkey`;`siv_len = ivsize + statesize`(`:208`);带 `KF_ACQUIRE \| KF_RET_NULL \| KF_SLEEPABLE`,只注册给 `BPF_PROG_TYPE_SYSCALL`,因为分配用 `GFP_KERNEL` |
| `bpf_crypto_ctx_acquire()` / `bpf_crypto_ctx_release()` | `:243` / `:259` | 引用计数;归零后 `call_rcu()` 释放 tfm 与 ctx(`crypto_free_cb`,`:224`);`bpf_crypto_ctx_release_dtor()`(`:265`)被注册为 map 中 kptr 的析构器 |
| `bpf_crypto_encrypt(ctx, src, dst, siv__nullable)` / `bpf_crypto_decrypt()` | `:341` / `:320` | `KF_RCU`;`bpf_crypto_crypt()`(`:271`)检查 dst 可写、`src_len ≤ dst_len`、`siv` 大小必须等于 `ctx->siv_len`(`:285`–`:291`),取 dynptr 的线性地址后调 `type->encrypt/decrypt(tfm, psrc, pdst, src_len, piv)`——即 `crypto_lskcipher_encrypt()` 的 FINAL 调用,长度不是块整数倍时返回剩余字节数或 `-EINVAL` |

注册:`crypto_kfunc_init()`(`:380`,`late_initcall`)把 `crypt_kfunc_set`(encrypt/decrypt,`:366`–`373`)注册到 `BPF_PROG_TYPE_SCHED_CLS`、`SCHED_ACT`、`XDP`,把 `crypt_init_kfunc_set`(create/acquire/release,`:355`–`363`)注册到 `BPF_PROG_TYPE_SYSCALL`,并注册析构 kfunc。BPF 程序的用法见 `tools/testing/selftests/bpf/progs/crypto_common.h` 与 `crypto_basic.c`:在 `syscall` 程序里 `bpf_crypto_ctx_create()`,把 ctx 作为 `__kptr` 存进 map;在 tc/xdp 程序里取出后 `bpf_crypto_decrypt()`。

## 5. 配置与开关

| Kconfig 选项 | 位置 | 作用 |
| --- | --- | --- |
| `CONFIG_CRYPTO_SKCIPHER` | `crypto/Kconfig:82` | "需要 skcipher API"的开关(tristate,无提示符,只能被 `select`):`select CRYPTO_SKCIPHER2`、`CRYPTO_ALGAPI`、`CRYPTO_ECB`;被 `dm-crypt`、`fscrypt`、`xfrm`、`virtio-crypto` 等数十处 `select` |
| `CONFIG_CRYPTO_SKCIPHER2` | `crypto/Kconfig:88` | 真正编入 API 代码:`obj-$(CONFIG_CRYPTO_SKCIPHER2) += crypto_skcipher.o`(`crypto/Makefile:24`),而 `crypto_skcipher-y += lskcipher.o skcipher.o`(`:21`–`22`)——所以 **lskcipher 没有独立开关**,两者总是一起编入;`select CRYPTO_ALGAPI2`(`scatterwalk.o` 随 `crypto_algapi.o` 编入,`crypto/Makefile:15`) |
| `CONFIG_CRYPTO_SKCIPHER2` + `CONFIG_BPF_SYSCALL` | `crypto/Makefile:25`–`27` | 编入 `bpf_crypto_skcipher.o`;kfunc 框架 `kernel/bpf/crypto.o` 由 `CONFIG_CRYPTO && CONFIG_BPF_SYSCALL` 编入(`kernel/bpf/Makefile:58`–`60`) |
| `CONFIG_CRYPTO_SIMD` | `crypto/Kconfig:261` | `crypto/simd.o`:把同步 SIMD skcipher/aead 包装成异步,并在不可用 SIMD 的上下文回退到 cryptd(`select CRYPTO_CRYPTD`);细节见 [10-crypto-async.md](./10-crypto-async.md) |
| `CONFIG_CRYPTO_USER_API_SKCIPHER` | `crypto/Kconfig:1267` | AF_ALG 的 skcipher 接口 `algif_skcipher.o`,见 [12-crypto-userspace.md](./12-crypto-userspace.md) |

运行时可观测:`/proc/crypto` 中 skcipher 条目由 `crypto_skcipher_show()` 输出(`crypto/skcipher.c:573`):`type : skcipher`、`async`、`blocksize`、`min/max keysize`、`ivsize`、`chunksize`、`walksize`、`statesize`;lskcipher 条目由 `crypto_lskcipher_show()` 输出(`crypto/lskcipher.c:252`),`type : lskcipher`,没有 `async`/`walksize` 行。Netlink `CRYPTO_MSG_GETALG` 的报告结构是 `crypto_report_blkcipher`(`crypto_skcipher_report()`,`crypto/skcipher.c:590`)。

## 6. 与其他模块的交互

| 方向 | 交互点 | 说明 |
| --- | --- | --- |
| 核心 API | `crypto_alloc_tfm_node()`、`crypto_create_tfm_node()`、`crypto_register_alg()`、`crypto_register_instance()`、`crypto_grab_spawn()`、`crypto_spawn_tfm2()` | 句柄分配、注册、spawn 机制见 [01-crypto-core.md](./01-crypto-core.md);skcipher 前端只是 `struct crypto_type` 的一个实例(`crypto_skcipher_type`,`crypto/skcipher.c:608`) |
| 分组模式模板 | `skcipher_alloc_instance_simple()`、`skcipher_register_instance()`、`lskcipher_alloc_instance_simple()` | ECB/CBC/CTR/XTS/LRW/CTS/HCTR2/ESSIV/Adiantum 如何基于本篇 API 实现见 [03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md) |
| AEAD | `skcipher_walk_aead_encrypt/decrypt()`(`crypto/skcipher.c:349`/`:359`)、`skcipher_walk_done()` | GCM/CCM/ChaCha20-Poly1305 复用 walk 处理明文部分,见 [05-crypto-aead.md](./05-crypto-aead.md) |
| 异步包装 | `cryptd` 用 `skcipher_register_instance()` 注册实例(`crypto/cryptd.c:428`),实现里再 `crypto_spawn_skcipher()`(`include/crypto/internal/skcipher.h:175`)取底层 tfm | 见 [10-crypto-async.md](./10-crypto-async.md) |
| 块层 | `dm-crypt`(`crypto_alloc_skcipher(ciphermode, 0, CRYPTO_ALG_ALLOCATES_MEMORY)`,`drivers/md/dm-crypt.c:2308`)、`blk-crypto-fallback`(`crypto_alloc_sync_skcipher` + `SYNC_SKCIPHER_REQUEST_ON_STACK`,`block/blk-crypto-fallback.c:247`) | 见 [../block/10-block-crypto.md](../block/10-block-crypto.md) |
| 文件系统 | `fscrypt` 用 `crypto_alloc_sync_skcipher()`(`fs/crypto/keysetup.c:105`)与栈上请求 | 见 [../fs/06-fs-ext4.md](../fs/06-fs-ext4.md) |
| 网络 | IPsec ESP(xfrm)主要用 aead,legacy 的 `cbc(aes)` + authenc 走 skcipher;`mac802154`/`ceph` 用同步 skcipher | 见 [../net/00-net-overview.md](../net/00-net-overview.md) |
| 用户态 | `AF_ALG` 的 `algif_skcipher` 是 `CRYPTO_SKCIPHER_REQ_CONT/NOTFINAL` + `export/import` 增量用法的内核内消费者 | 见 [12-crypto-userspace.md](./12-crypto-userspace.md) |
| eBPF | `kernel/bpf/crypto.c` 的 kfunc、验证器对 kfunc 参数与 `KF_ACQUIRE/KF_RELEASE/KF_RCU` 的引用跟踪 | 见 [../ebpf/02-ebpf-verifier.md](../ebpf/02-ebpf-verifier.md)、[../ebpf/05-ebpf-runtime.md](../ebpf/05-ebpf-runtime.md) |
| 内存管理 | `scatterwalk_map()` 的 `kmap_local_page()`(HIGHMEM,`include/linux/highmem.h`)、walk 的 `__get_free_page()`/`kmalloc()` bounce 缓冲、`sg_page()`/`offset_in_page()` | 见 [../memory/13-mm-slub.md](../memory/13-mm-slub.md) |

## 7. 参考资料

- `Documentation/crypto/api-skcipher.rst` —— skcipher API 的 kerneldoc 汇总(本篇大部分内联 API 的说明)
- `Documentation/crypto/api-intro.rst`、`Documentation/crypto/api-samples.rst` —— 请求对象、`CRYPTO_TFM_REQ_*` 标志与示例代码
- `Documentation/crypto/architecture.rst` —— scatterlist、同步/异步模型
- `Documentation/crypto/devel-algos.rst` —— 算法实现者指南(`skcipher_alloc_instance_simple`、`statesize`、`walksize`)
- `Documentation/crypto/userspace-if.rst` —— AF_ALG skcipher 接口
- `Documentation/bpf/kfuncs.rst` —— kfunc 的定义、BTF 标志与注册方式
- `tools/testing/selftests/bpf/progs/crypto_common.h`、`crypto_basic.c`、`crypto_sanity.c` —— BPF crypto kfunc 的使用样例
- 本系列:[00-crypto-overview.md](./00-crypto-overview.md)、[01-crypto-core.md](./01-crypto-core.md)、[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)、[05-crypto-aead.md](./05-crypto-aead.md)、[10-crypto-async.md](./10-crypto-async.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)
- 相关文档:[../block/10-block-crypto.md](../block/10-block-crypto.md)、[../ebpf/02-ebpf-verifier.md](../ebpf/02-ebpf-verifier.md)、[../memory/13-mm-slub.md](../memory/13-mm-slub.md)
