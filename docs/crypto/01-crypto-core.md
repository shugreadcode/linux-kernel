# 01 Crypto 核心 API 与算法管理

> **对应源码**:`crypto/api.c`、`crypto/algapi.c`、`crypto/internal.h`、`crypto/cipher.c`、`crypto/algboss.c`、`crypto/testmgr.c`、`crypto/fips.c`、`crypto/proc.c`、`crypto/Kconfig`、`crypto/Makefile`、`include/linux/crypto.h`、`include/crypto/algapi.h`、`include/crypto/internal/cipher.h`、`include/crypto/internal/skcipher.h`
> **内核版本**:v7.3.9

## 1. 概述

[00 篇](./00-crypto-overview.md)给出了子系统的分层与两条主干路径;本篇只看**核心 API 层**——介于类型化 API(`crypto_skcipher_*` 等)与算法实现(`aes-lib`、`cbc-aes-aesni` 等)之间的一两千行代码。它回答四个问题:

1. **算法如何被登记**:所有 `crypto_alg` 都挂在同一张全局链表 `crypto_alg_list`(`crypto/api.c:26`)上,由 `crypto_alg_sem`(`:28`)保护;模板实例、larval(算法尚未就绪时的"幼虫"占位符)与普通算法混在同一张表里,靠 `cra_flags` 中的 `CRYPTO_ALG_INSTANCE`/`CRYPTO_ALG_LARVAL` 区分。
2. **按名字如何找到算法**:`crypto_alg_mod_lookup()`(`crypto/api.c:338`)把调用者的 `type/mask` 加工成查找条件;`__crypto_alg_lookup()`(`:58`)在表上做"类型匹配 + 驱动名精确匹配 / 算法名模糊匹配取最高优先级";找不到就加载模块,还没有就创建 larval 并请 `cryptomgr` 实例化模板。
3. **算法如何变成可用的 tfm**:`crypto_create_tfm_node()`(`:495`)按 `crypto_type->tfmsize + sizeof(crypto_tfm) + extsize` 分配一块连续内存,调用 `crypto_type->init_tfm()` 把它初始化成类型化句柄;`crypto_destroy_tfm()`(`:617`)反向释放。
4. **算法之间的依赖如何维护**:模板实例通过 `crypto_spawn` 引用底层算法;`crypto_remove_spawns()`(`crypto/algapi.c:165`)在底层算法注销或被更高优先级实现取代时,沿 `cra_users` 链做深度优先遍历,把所有受影响的实例标记死亡。

文件分工:`crypto/api.c` 是**消费者侧**加全局注册表(`crypto_alg_list`/`crypto_alg_sem`/`crypto_chain`、查找、larval、`crypto_tfm` 分配与销毁、`crypto_req_done()`);`crypto/algapi.c` 是**提供者侧**(`crypto_check_alg`、算法/模板/实例的注册与注销、spawn 依赖图、`crypto_queue`、`/proc/crypto` 初始化、启动期自测);`crypto/cipher.c` + `include/crypto/internal/cipher.h` 是单块 cipher API;`crypto/algboss.c`(`cryptomgr`)监听 `crypto_chain`,按需实例化模板并在 kthread 中运行自测;`crypto/testmgr.c` 是自测框架;`crypto/fips.c` 是 FIPS 200 开关。

贯穿全篇的三组名字要先分清:

- **算法名(generic name)`cra_name`**:算法的"通用名",多个实现可以同名,如 `aes`、`cbc(aes)`;调用者一般用它请求算法。
- **驱动名(driver name)`cra_driver_name`**:一个实现的唯一名,如 `aes-lib`(`crypto/aes.c:141`)、`ecb-aes-aesni`(`arch/x86/crypto/aesni-intel_glue.c:518`);`/proc/crypto` 的 `driver` 列就是它。
- **模板名(template name)**:如 `cbc`(`crypto/cbc.c:167`)、`hmac`、`gcm`。模板不是算法,不在 `crypto_alg_list` 中,而在 `crypto_template_list`(`crypto/algapi.c:23`)中;只有被实例化后的 `crypto_instance` 才是算法。

## 2. 关键数据结构

### 2.1 `struct crypto_alg`(`include/linux/crypto.h:332`)

| 字段 | 含义 | 谁读 |
| --- | --- | --- |
| `cra_list` / `cra_users` | 挂到 `crypto_alg_list`;引用了本算法的 `crypto_spawn` 链(依赖图的反向边,`__crypto_register_alg` 中初始化,`crypto/algapi.c:312`) | 查找 / 注销 / `crypto_remove_spawns` |
| `cra_flags` | 类型位(低 4 位)+ 状态位 + 能力位,见 §2.2 | 到处 |
| `cra_blocksize` | 最小处理单位;`crypto_check_alg` 限制 ≤ `MAX_ALGAPI_BLOCKSIZE`(160),单块 cipher ≤ `MAX_CIPHER_BLOCKSIZE`(16)(`include/crypto/algapi.h:23`) | 类型化 API、模板 |
| `cra_ctxsize` | tfm 上下文大小;`crypto_ctxsize()`(`crypto/api.c:379`)在此基础上按 `cra_alignmask` 补齐 | 分配 tfm |
| `cra_alignmask` | 缓冲区对齐掩码,必须是 2^n−1(`crypto/algapi.c:39`) | `crypto_cipher_*`、`skcipher_walk` |
| `cra_priority` | 同名算法的选择依据,必须 ≥ 0(`crypto/algapi.c:59`);larval 固定为 −1(`crypto/api.c:116`) | `__crypto_alg_lookup` |
| `cra_refcnt` | 引用计数;`crypto_mod_get/put` 同时管理模块引用 | 全部 |
| `cra_name` / `cra_driver_name` | 见 §1 | 查找 |
| `cra_type` / `cra_u.cipher` / `cra_reqsize` | 类型前端(**只有单块 cipher 为 NULL**,`crypto_ctxsize` 据此分支);单块 cipher 的 `cia_setkey/encrypt/decrypt`(`struct cipher_alg`,`include/linux/crypto.h:251`);请求对象 `__ctx[]` 额外大小 | `crypto_create_tfm_node`、`/proc/crypto`、Netlink |
| `cra_init` / `cra_exit` | 已标 deprecated,但类型化层在 `init_tfm()` 之后若 `tfm->exit` 未设仍会调用(`crypto/api.c:422`、`:518`) | — |
| `cra_destroy` | 引用计数归零时的析构:实例用 `crypto_destroy_instance`,larval 用 `crypto_larval_destroy`,`CRYPTO_ALG_DUP_FIRST` 副本用 `crypto_free_alg` | `crypto_destroy_alg`(`crypto/api.c:660`) |
| `cra_module` | 所属模块;实例的 `cra_module` 是**模板**的模块(`crypto/algapi.c:677`) | `crypto_mod_get` |

### 2.2 `CRYPTO_ALG_*` 标志(`include/linux/crypto.h:24`–`140`)

| 类别 | 标志 | 含义 |
| --- | --- | --- |
| 类型(低 4 位,`CRYPTO_ALG_TYPE_MASK` = 0x0f) | `TYPE_CIPHER` 0x01 … `TYPE_AHASH` 0x0f | 取值表见 [00 篇 §1.3](./00-crypto-overview.md);注意 `TYPE_HASH == TYPE_SHASH == 0x0e` |
| 生命周期 | `LARVAL` 0x10、`DEAD` 0x20、`DYING` 0x40 | `crypto_is_moribund()`(`crypto/internal.h:188`)= `DEAD \| DYING`,查找时跳过 |
| 能力 | `ASYNC` 0x80、`NEED_FALLBACK` 0x100、`OPTIONAL_KEY` 0x4000、`REQ_VIRT` 0x40000 | `ASYNC`、`NEED_FALLBACK`、`ALLOCATES_MEMORY` 合称 `CRYPTO_ALG_INHERITED_FLAGS`(`include/crypto/algapi.h:242`),实例从底层算法继承 |
| 测试 / 合规 | `TESTED` 0x400、`FIPS_INTERNAL` 0x20000 | 自测通过 / 只能作为 FIPS 批准算法的内部构件 |
| 来源 | `INSTANCE` 0x800、`DUP_FIRST` 0x200 | 模板实例 / 注册时复制一份算法结构(当前树内无使用者) |
| 可见性 | `INTERNAL` 0x2000、`KERN_DRIVER_ONLY` 0x1000 | `INTERNAL` 默认被 `crypto_alg_mod_lookup` 排除;`KERN_DRIVER_ONLY` 由 AF_ALG(`include/crypto/if_alg.h:271`)和 fscrypt 排除 |
| 约束 | `ALLOCATES_MEMORY` 0x10000、`NO_FALLBACK` 0x80000 | 调用者可通过 `type/mask` 要求"不分配内存"、"不允许回退" |
| 查找提示 | `NOLOAD` 0x8000 | 只查表,不触发 `request_module()` |

### 2.3 `struct crypto_tfm` 与类型化句柄的内存布局

`include/linux/crypto.h:411`:`crt_flags`(运行时 `CRYPTO_TFM_*` 标志,如 `CRYPTO_TFM_NEED_KEY`、`CRYPTO_TFM_REQ_MAY_SLEEP`)、`node`(NUMA 节点)、`fb`(fallback tfm)、`exit`(类型化层的析构回调)、`__crt_alg`、`__crt_ctx[]`。`crypto_create_tfm_node()` 返回的指针是**类型化句柄**,`crypto_tfm` 位于其后 `tfmsize` 字节处,上下文紧随 `crypto_tfm`:

```text
mem ──► ┌──────────────────────────┐ ◄─ crypto_create_tfm_node() 的返回值(struct crypto_skcipher * 等)
        │ 类型化头部,大小 tfmsize │    skcipher 只有 unsigned int reqsize(include/crypto/skcipher.h:53)
        ├──────────────────────────┤ ◄─ &skcipher->base,即 struct crypto_tfm:crt_flags、node、fb、exit、__crt_alg ──► crypto_alg
        ├──────────────────────────┤ ◄─ __crt_ctx,大小 = crypto_type->extsize(alg);crypto_tfm_ctx(tfm) 返回此处
        │ 算法上下文(cra_ctxsize)│    (include/crypto/algapi.h:185)
        └──────────────────────────┘
```

`tfmsize = offsetof(struct crypto_xxx, base)`,由各类型的 `crypto_type` 给出(§2.4);所以 `crypto_destroy_tfm(mem, tfm)` 需要两个指针——释放的是 `mem`,析构的是 `tfm`。

### 2.4 `struct crypto_type`(`crypto/internal.h:35`)

| 回调 / 字段 | 用途 | 调用点 |
| --- | --- | --- |
| `ctxsize` / `extsize(alg)` | 上下文大小;**当前树内没有类型设置 `ctxsize`**,都用 `extsize`(含对齐补齐),多数类型是 `crypto_alg_extsize`(`crypto/algapi.c:1053`),skcipher/ahash/acomp 另有实现 | `crypto_ctxsize()`(`crypto/api.c:379`)、`crypto_create_tfm_node` |
| `init_tfm(tfm)` | 把裸 `crypto_tfm` 初始化为类型化句柄;可再调 `crypto_create_tfm()` 建一个**另一类型**的子 tfm(如 lskcipher → skcipher) | `crypto_create_tfm_node` |
| `show` / `report` | `/proc/crypto` 与 Netlink 的类型化输出 | `crypto/proc.c:64`、`crypto/crypto_user.c` |
| `free(inst)` | 实例内存的释放回调(模板提供的 `inst->free`) | `crypto_free_instance`(`crypto/algapi.c:67`) |
| `destroy(alg)` | 算法级析构;当前只有 `crypto_scomp_type` 使用(`crypto/scompress.c:334`) | `crypto_destroy_alg` |
| `type` / `maskclear` / `maskset` | 查找时把调用者的 `type/mask` 加工成本类型的默认条件 | `crypto_find_alg`(`crypto/api.c:535`) |
| `tfmsize` / `algsize` | 见 §2.3;`algsize = offsetof(struct xxx_alg, base)`,供 `CRYPTO_ALG_DUP_FIRST` 复制算法结构(`crypto/algapi.c:442`) | — |

各类型的实际取值(行号为 `crypto_type` 定义处):

| 前端 | `type` | `maskset` | 位运算上能通过类型检查的实现类型 | `init_tfm` 对"异类"的处理 | 定义 |
| --- | --- | --- | --- | --- | --- |
| skcipher | 0x05 | 0x0e | skcipher、lskcipher | `crypto_init_lskcipher_ops_sg()`(`crypto/lskcipher.c:308`)把 lskcipher 包成 skcipher | `crypto/skcipher.c:608` |
| ahash | 0x0f | 0x0e | ahash、shash | `crypto_init_ahash_using_shash()`(`crypto/ahash.c:251`) | `crypto/ahash.c:813` |
| lskcipher / shash | 0x04 / 0x0e | 0x0f | 仅本类型 | — | `crypto/lskcipher.c:284`、`crypto/shash.c:357` |
| aead / sig / kpp / rng / scomp | 各自 | 0x0f | 仅本类型 | — | `crypto/aead.c:173`、`crypto/sig.c:63`、`crypto/kpp.c:65`、`crypto/rng.c:84`、`crypto/scompress.c:331` |
| acomp | 0x0a | 0x0e | acomp、scomp | `crypto_init_scomp_ops_async()`(`crypto/scompress.c:299`) | `crypto/acompress.c:132` |
| akcipher | 0x06 | 0x0e | akcipher;**按位运算 sig(0x07)也能通过** | `crypto_akcipher_init_tfm()`(`crypto/akcipher.c:61`)没有包装逻辑,且宏名 `CRYPTO_ALG_TYPE_AHASH_MASK` 出现在 `crypto/akcipher.c:21`,疑似从 ahash 复制遗留(推测) | `crypto/akcipher.c:82` |

`maskset = 0x0e` 的含义是:比较 type 的 bit1–3、忽略 bit0,于是 `0x04/0x05`、`0x0e/0x0f`、`0x0a/0x0b` 各成一对——这是"用 `crypto_alloc_skcipher()` 也能拿到线性 skcipher 实现"的根源。`maskclear = ~TYPE_MASK` 则保证调用者在 `type/mask` 里写的类型位被前端覆盖,不会因类型位不符而误判。

### 2.5 `crypto_instance` / `crypto_template` / `crypto_spawn`(`include/crypto/algapi.h:59`、`:74`、`:87`)

```mermaid
flowchart LR
    T["crypto_template cbc<br/>name / create / module<br/>instances、dead、free_work"]
    I["crypto_instance<br/>alg.cra_flags 含 INSTANCE<br/>tmpl → T<br/>list ∈ T.instances(注册后)<br/>spawns(注册前)"]
    S1["crypto_spawn<br/>frontend = crypto_lskcipher_type<br/>alg → A1,inst → I<br/>list ∈ A1.cra_users"]
    A1["crypto_alg: ecb(aes) 实例<br/>(它再 spawn 到 aes)"]
    T -->|"crypto_register_instance"| I
    I -->|"crypto_grab_spawn × N"| S1
    S1 -->|"crypto_spawn_tfm2()"| A1
```
- `crypto_instance`:内嵌 `crypto_alg`,对查找者而言它就是一个算法;`union { list; spawns }` 在注册前用作 `inst->spawns` 单链表头(`crypto_grab_spawn` 头插,`crypto/algapi.c:765`),注册后改挂到 `tmpl->instances`(`:709`);`__ctx[]` 是实例私有区,模板通常把 `crypto_spawn` 放在这里(`skcipher_instance_ctx()`,`include/crypto/internal/skcipher.h:124`)。
- `crypto_template`:`list` 挂到 `crypto_template_list`;`instances` 是已注册实例;`dead` 是待释放实例(`crypto_remove_instance` 摘下后放这里,`crypto/algapi.c:152`);`free_work` 延迟释放(`crypto_destroy_instance_workfn`,`:72`);`create()` 由 `cryptomgr_probe()` 调用。
- `crypto_spawn`:一条**从实例指向底层算法**的边。`list` 挂到底层算法的 `cra_users`;`alg` 持有底层算法引用(注册时 `crypto_mod_put`,`crypto/algapi.c:696`);`inst`/`next` 复用——注册前 `next` 串成 `inst->spawns`,注册后 `inst` 回指(`:692`);`frontend` 决定 `crypto_spawn_tfm2()` 用哪个 `crypto_type` 建子 tfm;`mask` 记录实例对底层算法的标志要求,`crypto_remove_spawns()` 用 `(spawn->alg->cra_flags ^ new_type) & spawn->mask` 判断"新算法能否替代旧算法"(`:177`);`dead`/`registered` 是遍历状态。

### 2.6 `struct crypto_larval`(`crypto/internal.h:27`)与判定函数

| 字段 / 函数 | 说明 |
| --- | --- |
| `alg` | 伪装成算法挂在 `crypto_alg_list` 上:`cra_flags \|= CRYPTO_ALG_LARVAL`、`cra_priority = -1`、`cra_destroy = crypto_larval_destroy`(`crypto_larval_alloc`,`crypto/api.c:104`) |
| `adult` | 真正的算法;`ERR_PTR(err)` 表示实例化 / 自测失败 |
| `completion` | `crypto_larval_wait()` 等待的对象 |
| `mask` | 创建时的 `mask`,去掉 `TESTED` 位后作为模板参数 `CRYPTOA_TYPE` 的类型掩码传给 `cryptomgr_schedule_probe` |
| `test_started` | 防止重复触发自测(`crypto_start_test`,`crypto/api.c:181`) |
| `crypto_is_larval` / `crypto_is_dead` / `crypto_is_moribund`(`crypto/internal.h:178`、`:183`、`:188`) | 分别检查 `LARVAL`、`DEAD`、`DEAD \| DYING` |
| `crypto_is_test_larval`(`crypto/internal.h:204`) | **以 `cra_driver_name[0]` 非空作为"测试 larval"的判据**:请求 larval 只填 `cra_name`;测试 larval 由 `crypto_alloc_test_larval()` 额外拷入驱动名(`crypto/algapi.c:294`) |

两种 larval 来源不同、等的东西不同,但共用同一结构:

| | 请求 larval(request larval) | 测试 larval(test larval) |
| --- | --- | --- |
| 创建者 | `crypto_larval_add()`(`crypto/api.c:126`),消费者查找失败时 | `crypto_alloc_test_larval()`(`crypto/algapi.c:274`),算法注册时(`CONFIG_CRYPTO_SELFTESTS` 且非 `INTERNAL`) |
| 名字 | 请求的名字,如 `cbc(aes)` | 新算法的 `cra_name`;驱动名 = 新算法的驱动名 |
| 等谁 | `cryptomgr_probe()` 填 `adult` 后 `complete_all()` | `cryptomgr_test()` → `crypto_alg_tested()` 后 `complete_all()` |
| 引用计数 | 初始 2(`crypto/api.c:136`:链表 1 + 调用者 1),`cryptomgr_schedule_probe` 再 `crypto_alg_get` 1 | 初始 1(`crypto/algapi.c:293`),注册者另持 1 |
| 结束 | `crypto_larval_kill()`(`crypto/api.c:155`)摘表并 put | `crypto_alg_tested()`(`crypto/algapi.c:359`)摘表并 put |

### 2.7 其他小结构

- `struct crypto_queue`(`include/crypto/algapi.h:102`):`list`、`backlog`(指向第一个 backlog 请求,`crypto_get_backlog()` 返回它)、`qlen`、`max_qlen`。`crypto_enqueue_request()`(`crypto/algapi.c:969`)在队列满时对带 `CRYPTO_TFM_REQ_MAY_BACKLOG` 的请求返回 `-EBUSY` 并入队,否则 `-ENOSPC`;`crypto_dequeue_request()`(`:1003`)出队并推进 `backlog`。cryptd、`crypto_engine` 和大量硬件驱动(`drivers/crypto/atmel-*`、`inside-secure/*`、`qce/*`)用它排队。
- `struct crypto_attr_type`(`include/crypto/algapi.h:126`)/ `struct crypto_attr_alg`(`:122`):模板参数的两种 `rtattr` 载荷。`CRYPTOA_TYPE` 固定在 `tb[0]`,其后 `tb[1..]` 是 `CRYPTOA_ALG`,由 `cryptomgr_schedule_probe()` 从算法名字符串解析而来;`crypto_get_attr_type()`(`crypto/algapi.c:877`)、`crypto_check_attr_type()`(`:911`)、`crypto_attr_alg_name()`(`:927`)负责校验与读取。
- `struct crypto_async_request`(`include/linux/crypto.h:188`):`list`、`complete`、`data`、`tfm`、`flags`。`crypto_request_set_callback()`(`:497`)保留 `CRYPTO_TFM_REQ_ON_STACK` 位;`crypto_stack_request_init()`(`:519`)置该位并绑定 tfm。`crypto_request_clone()`(`crypto/api.c:669`)把栈上请求复制到堆(清掉 `REQ_ON_STACK`),分配失败则把 `req->tfm` 切到 `tfm->fb` 并原样返回——`fb` 正是为"不能异步完成的栈上请求"准备的同步回退(ahash 在 `crypto_ahash_init_tfm` 中分配,`crypto/ahash.c:736`)。配套的同步等待组合是 `struct crypto_wait`(`include/linux/crypto.h:364`)+ `DECLARE_CRYPTO_WAIT`(`:372`)+ `crypto_wait_req()`(`:381`)+ `crypto_req_done()`(`crypto/api.c:648`):后者忽略 `-EINPROGRESS`,把最终错误码写进 `wait->err` 后 `complete()`。

## 3. 核心流程

### 3.1 算法注册(`crypto_register_alg()`,`crypto/algapi.c:430`)

```text
crypto_register_alg(alg)                                    crypto/algapi.c:430
  ├─ :437 清 DEAD;:32(crypto_check_alg)  FIPS 下模块签名无效则 panic(:27);名字非空、alignmask 为 2^n−1、
  │                                     blocksize/alignmask 上限、priority ≥ 0、refcnt = 1
  ├─ :442 CRYPTO_ALG_DUP_FIRST:kmemdup 整个算法结构,cra_destroy = crypto_free_alg
  ├─ down_write(crypto_alg_sem) → :302(__crypto_register_alg)
  │     ├─ 同名/同驱动名、驱动名与别人的算法名相同、同名 larval 驱动名冲突 → -EEXIST
  │     ├─ :274(crypto_alloc_test_larval)  自测开启且非 INTERNAL → 测试 larval,adult = alg
  │     ├─ list_add(alg);有测试 larval 则清 alg 的 TESTED 并把 larval 挂表,否则置 TESTED 并
  │     │   :245(crypto_alg_finish_registration):对同名且会被取代的旧实现 crypto_remove_spawns;notify(ALG_LOADED)
  │     └─ :458 larval->test_started = crypto_boot_test_finished()
  └─ test_started ? crypto_schedule_test(larval) : crypto_remove_final(&algs_to_put)
```

要点:注册时**不一定**立即运行自测——启动阶段(`crypto_boot_test_finished()` 为假)只把测试 larval 挂表,由 `late_initcall` 的 `crypto_start_tests()` 统一触发;之后注册的算法(`test_started = true`)才当场调度。`CRYPTO_ALG_INTERNAL` 算法不做自测,注册即视为已测试。

### 3.2 查找:`type/mask` 的逐层加工

以 `crypto_alloc_skcipher("cbc(aes)", CRYPTO_ALG_ASYNC, CRYPTO_ALG_ASYNC)` 为例(`crypto/skcipher.c:634` → `crypto_alloc_tfm` → `crypto_alloc_tfm_node`,`crypto/api.c:573`):

| 阶段 | 函数 | 对 `type` / `mask` 的加工 | 结果 |
| --- | --- | --- | --- |
| 调用者 | — | 要求异步实现 | 0x80 / 0x80 |
| 前端归一 | `crypto_find_alg()`(`crypto/api.c:535`) | `type &= ~0x0f; mask &= ~0x0f; type \|= 0x05; mask \|= 0x0e` | 0x85 / 0x8e |
| 排除内部算法 | `crypto_alg_mod_lookup()`(`:338`) | 调用者未提 `INTERNAL` 则 `mask \|= 0x2000` | 0x85 / 0x28e |
| 清位 + 要求已测试 | `crypto_larval_lookup()`(`:290`)、`crypto_alg_lookup()`(`:253`) | 前者去掉 `LARVAL`/`DEAD`;后者未提 `TESTED` 则 `test \|= 0x400`,先按 `type\|test` / `mask\|test` 查,且清掉 `FIPS_INTERNAL` 位再查 | 0x485 / 0x68e |
| 匹配 | `__crypto_alg_lookup()`(`:58`) | `(cra_flags ^ type) & mask == 0`;驱动名精确命中即返回,否则算法名相同者取 `cra_priority` 最高 | — |
| FIPS 复查 / 未测检测 | `crypto_alg_lookup()` | 调用者未提 FIPS 位 → 要求结果不含 `FIPS_INTERNAL`,否则 `-ENOENT`;第一轮落空则按原始 type/mask 再查,命中非 larval 说明"存在但未通过自测"→ `-ELIBBAD` | — |
| 模块加载 | `crypto_larval_lookup()` | `mask` 不含 `NOLOAD`:`request_module("crypto-%s")`;调用者未禁止 `NEED_FALLBACK` 时再 `request_module("crypto-%s-all")`(加载所有同名实现),然后重查 | — |
| 创建占位 | `crypto_larval_lookup()` | `mask` 不含 `TESTED` → `crypto_larval_add()` | 返回 larval |
| 触发实例化 | `crypto_alg_mod_lookup()` | `crypto_probing_notify(CRYPTO_MSG_ALG_REQUEST, larval)`;得到 `NOTIFY_STOP` 则 `crypto_larval_wait()`,否则 `crypto_mod_put` + `-ENOENT`;最后 `crypto_larval_kill()`(`:366`) | 返回实例 |

`type/mask` 的语义:`mask` 为 1 的位参与比较,`type` 是期望值。因此"要求异步"写 `type = mask = CRYPTO_ALG_ASYNC`,"禁止异步"写 `type = 0, mask = CRYPTO_ALG_ASYNC`,"不在乎"两者都不设。`crypto_has_alg()`(`crypto/api.c:634`)与 `crypto_type_has_alg()`(`crypto/algapi.c:1060`)走同一套查找但不创建 tfm,仅回答"能否分配"。

### 3.3 larval 生命周期

```text
          crypto_larval_add(refcnt = 2,挂表)
                   │
                   ▼
   ┌────────────  LIVE(larval 在表中)  ────────────┐
   │ 消费者:crypto_larval_wait 等待 completion ≤ 60s │  成功:adult = 实例 / 测试 larval
   │ cryptomgr_probe:tmpl->create() 后填 adult        │  失败:adult = ERR_PTR(err)
   └─────────────────────────────────────────────────┘  两者都 complete_all();置 DEAD;put 自己的引用
     │
     ▼
  消费者重新 crypto_alg_lookup(cra_name):命中实例 → crypto_mod_get → 返回;命中测试 larval → goto again 等自测
  调用结束:crypto_larval_kill 摘表、complete、put;refcnt 归零 → crypto_larval_destroy:put(adult);kfree
```

`crypto_larval_wait()`(`crypto/api.c:201`)的返回值约定:被信号打断 `-EINTR`;60 秒超时 `-ETIMEDOUT`(测试 larval 还会被 kill);`adult == NULL`(probe 返回 0,即"已创建,请重查")或 `-EEXIST`(两个并发 probe 分别用算法名和驱动名)→ 重查一次,查不到才返回 `-EAGAIN`/`-EEXIST`;`adult` 是测试 larval 且未 `TESTED` → `-EAGAIN`;`adult` 带 `FIPS_INTERNAL` → `-EAGAIN`(让上层重查,由 `crypto_alg_lookup` 的 FIPS 复查决定是否拒绝)。`-EAGAIN` 在 `crypto_alloc_base()`/`crypto_alloc_tfm_node()` 的循环里被重试,直到成功、其他错误或致命信号。

### 3.4 模板实例化(`cryptomgr`)

```text
crypto_probing_notify(CRYPTO_MSG_ALG_REQUEST, larval)        crypto/api.c:324
  └─ blocking_notifier_call_chain(crypto_chain)               没人响应则 request_module("cryptomgr")(:330)再试
     └─ crypto/algboss.c:220(cryptomgr_notify) → :75(cryptomgr_schedule_probe)
         ├─ 解析 "authenc(hmac(sha256),cbc(aes))":模板名 = 首个 '(' 前的 [A-Za-z0-9_-]+
         ├─ tb[0] = CRYPTOA_TYPE{type = larval.cra_flags & ~TESTED, mask = larval.mask & ~TESTED}
         ├─ tb[1..n] = CRYPTOA_ALG{"hmac(sha256)", "cbc(aes)"},tb[n+1] = NULL;超过 CRYPTO_MAX_ATTRS(32)失败
         ├─ crypto_alg_get(larval);kthread_run(cryptomgr_probe, "cryptomgr_probe") → NOTIFY_STOP;失败则 NOTIFY_OK
  └─ crypto/algboss.c:50(cryptomgr_probe)
     ├─ crypto_lookup_template(template)  crypto/algapi.c:657:try_then_request_module("crypto-%s")
     ├─ do { err = tmpl->create(tmpl, tb); } while (err == -EAGAIN && !signal_pending(current));
     └─ larval->adult = ERR_PTR(err);置 DEAD;complete_all;put;kthread 退出
```

以 `cbc(aes)` 为例:`crypto_cbc_create()`(`crypto/cbc.c:138`)→ `lskcipher_alloc_instance_simple()`(`crypto/lskcipher.c:480`):`crypto_check_attr_type(tb, CRYPTO_ALG_TYPE_LSKCIPHER, &mask)` 校验请求类型与实例类型兼容并算出继承掩码;`crypto_grab_lskcipher(spawn, inst, "aes", 0, mask)` 抓底层算法,**抓不到就改抓 `ecb(aes)`**(`:509`)——所以 `cbc(aes)` 实例的 spawn 指向 `ecb(aes)` 实例,后者再 spawn 到 `aes`;`crypto_inst_setname(inst, "cbc", cipher_alg)` 生成 `cra_name = "cbc(aes)"`、`cra_driver_name = "cbc(" + 底层驱动名 + ")"`(`__crypto_inst_setname`,`crypto/algapi.c:945`);继承 `cra_priority`、`cra_blocksize`、`cra_alignmask`、密钥长度、`ivsize`;最后 `lskcipher_register_instance()`(`crypto/cbc.c:157`)→ `crypto_register_instance()`(`crypto/algapi.c:664`)。模板细节见 [03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)。

### 3.5 spawn 依赖与实例销毁

实例比普通算法多几种"死法":

1. **底层算法消失**:`crypto_unregister_alg()`(`crypto/algapi.c:490`)→ `crypto_remove_alg()`(`:477`)置 `DEAD`、摘表,然后 `crypto_remove_spawns(alg, list, NULL)`(`:165`)沿 `cra_users` 做深度优先遍历:把与 `alg` 类型兼容的 spawn 入 `top`,逐个下探到实例自己的 `cra_users`,标记 `spawn->dead = !registered || inst->alg != nalg`(`:198`);`crypto_more_spawns()`(`:113`)负责回溯并把未被标记死亡的 spawn 移回原链("复活")。遍历结束后,死亡的已注册实例由 `crypto_remove_instance()`(`:137`)处理:置 `DEAD`、摘表、挂到 `tmpl->dead`、`crypto_alg_put`。
2. **被更高优先级实现取代**:`crypto_alg_finish_registration()`(`:245`)对同名、且"驱动名相同,或旧优先级 ≤ 新优先级"的旧实现调用 `crypto_remove_spawns(q, list, alg)`,此时 `nalg = alg` 表示"依赖新算法的实例可以活"。
3. **实例自己被注销**:`crypto_unregister_instance()`(`:727`)先 `crypto_remove_spawns(&inst->alg, ...)` 清理依赖它的实例,再 `crypto_remove_instance()`。
4. **模板注销**:`crypto_unregister_template()`(`:598`)对所有 `tmpl->instances` 调 `crypto_remove_alg()`(`:612`),再逐个 `crypto_free_instance()`(`:621`),最后 `flush_work(&tmpl->free_work)`。

实例内存的真正释放发生在 `cra_refcnt` 归零时:`crypto_destroy_alg()` → `cra_destroy = crypto_destroy_instance()`(`:93`)把 `refcnt` 置为 −1(`:100`)并 `schedule_work(&tmpl->free_work)`;`crypto_destroy_instance_workfn()`(`:72`)只处理 `refcnt == -1` 的实例,调用 `cra_type->free(inst)`(即模板提供的 `inst->free`,它会 `crypto_drop_spawn()` 并 `kfree`)。`-1` 是"已死亡、待释放"的哨兵,避免 `crypto_alg_put()` 再次触发析构。

### 3.6 tfm 创建与销毁

```text
crypto_alloc_tfm_node(name, frontend, type, mask, node)        crypto/api.c:573
  └─ for (;;) {                                           -EAGAIN 时重试,致命信号 → -EINTR
       alg = crypto_find_alg(...)                            :535 → crypto_alg_mod_lookup
       tfm = crypto_create_tfm_node(alg, frontend, node)     :495
         ├─ size = tfmsize + sizeof(crypto_tfm) + extsize(alg);kzalloc_node(size, GFP_KERNEL, node)
         ├─ tfm = mem + tfmsize;__crt_alg = alg;node;fb = tfm
         ├─ frontend->init_tfm(tfm)                          设置 tfm->exit、reqsize、上下文;可建另一类型的子 tfm
         └─ 若 tfm->exit 未设且 alg->cra_init:调 cra_init(:518);失败走 crypto_exit_ops + kfree
       成功返回 mem(类型化句柄)
     }
crypto_destroy_tfm(mem, tfm)  :617  若 tfm->exit 未设且 cra_exit 则调之;crypto_exit_ops(tfm)(:371)→ tfm->exit(tfm);
                                 crypto_mod_put(alg);kfree_sensitive(mem)(清零,避免密钥残留)
```

`init_tfm` 与 `cra_init` 互斥:`init_tfm` 若设置了 `tfm->exit`(说明类型化层接管了初始化),就不再调 `cra_init`;失败的 `init_tfm` 自己负责清理,失败的 `cra_init` 由 `crypto_exit_ops()` 补调 `exit`。`-EAGAIN` 表示算法在初始化期间被判死亡(如 `crypto_init_lskcipher_ops_sg` 里 `crypto_mod_get` 失败,`crypto/lskcipher.c:314`),此时 `crypto_shoot_alg()`(`crypto/api.c:400`)给它加 `DYING`,下次查找会跳过它。

`crypto_alloc_base()`(`crypto/api.c:461`)是 `frontend == NULL` 的特化:分配 `sizeof(crypto_tfm) + crypto_ctxsize()`,只调 `cra_init`;当前只有单块 cipher 走这条路(`crypto_alloc_cipher()`,`include/crypto/internal/cipher.h:56`)。`crypto_spawn_tfm()`(`crypto/algapi.c:818`)与 `crypto_spawn_tfm2()`(`:844`)是同一套逻辑用于实例内部的子 tfm:前者要求调用者给 `type/mask` 并再校验一次,只有单块 cipher 使用(`include/crypto/internal/cipher.h:210`);后者用 `spawn->frontend` 走 `crypto_create_tfm()`。

### 3.7 自测与 FIPS

```text
late_initcall crypto_algapi_init(crypto/algapi.c:1119)
  ├─ crypto_init_proc()                         /proc/crypto
  └─ crypto_start_tests() :1075                 set_crypto_boot_test_finished();逐个 test larval:test_started = true;crypto_schedule_test
                                                        │
算法/实例注册 ── crypto_schedule_test(larval)(crypto/api.c:172) ─┘
  └─ crypto_probing_notify(CRYPTO_MSG_ALG_REGISTER, larval->adult)
     └─ cryptomgr_schedule_test(crypto/algboss.c:187):kthread "cryptomgr_test" → cryptomgr_test(:173)
         └─ err = alg_test(driver, alg, type, CRYPTO_ALG_TESTED);crypto_alg_tested(driver, err)
```

`crypto_alg_tested(name, err)`(`crypto/algapi.c:359`)在写锁下按**驱动名**找到测试 larval:`err == -ECANCELED` → 算法置 `FIPS_INTERNAL`(`:389`,FIPS 模式下未获批准但可作构件);`err == 0` → 清 `FIPS_INTERNAL`、置 `TESTED`、`crypto_alg_finish_registration()`(`:397`);其他错误 → 不置 `TESTED`,算法留在表里但默认查找永远不会选中(`/proc/crypto` 显示 `selftest : unknown`)。最后摘除 larval、`complete_all`、put。

`alg_test()`(`crypto/testmgr.c:5619`)与 FIPS 的交互:

| 条件 | 行为 |
| --- | --- |
| `!fips_enabled && notests`(`:5625`) | 直接返回 0;**`notests` 在 FIPS 模式下无效** |
| 单块 cipher | 用 `ecb(<alg>)` 的测试向量;FIPS 下该向量 `fips_allowed == 0` → `-ECANCELED` |
| 按算法名、驱动名都找不到向量 | 打印 "No test";若 `type & FIPS_INTERNAL` → `-ECANCELED`,否则 0(视为通过) |
| FIPS 下驱动名命中但 `fips_allowed == 0` | `-EINVAL`(算法被批准,但这个实现不被批准) |
| FIPS 下算法名命中但 `fips_allowed == 0` | `-ECANCELED`(整个算法不批准,降级为内部构件) |
| 测试失败且 `fips_enabled` | `fips_fail_notify()` + `panic()`(`:5675`) |
| FIPS 下测试通过 | 打印 `self-tests for %s (%s) passed` |

分派函数:`alg_test_cipher`(`:3438`,内部用 `test_cipher()` `:2712` 调单块 API)、`alg_test_skcipher`(`:3213`,还会与 `generic_driver` 指定的通用实现对比,`test_skcipher_vs_generic_impl` `:3058`)、`alg_test_aead`(`:2656`)、`alg_test_hash`(`:1988`)、`alg_test_comp`(`:3462`)、`alg_test_drbg`(`:3547`)、`alg_test_kpp`(`:3726`)、`alg_test_akcipher`(`:3909`)、`alg_test_sig`(`:4020`)、`alg_test_null`(`:4040`,如 `cbc(paes)` 这类密钥在硬件里的算法)。向量表 `alg_test_descs[]`(`:4050`)按算法名排序,`alg_find_test()`(`:5587`)二分查找;每个条目的 `generic_driver` 指定对比基准(如 `"ecb(aes)"` → `"ecb(aes-lib)"`,`:4656`)。

### 3.8 单块 cipher API(`crypto/cipher.c`)

用途:`CRYPTO_ALG_TYPE_CIPHER` 算法只提供 `cia_setkey/cia_encrypt/cia_decrypt` 三个回调,一次处理一个 `cra_blocksize` 的块,不做 IV 和链接。这层 API 是给**模板实现**(ctr、xts、cts、ccm、essiv、adiantum、hctr2、xcbc、cmac)和 `testmgr` 用的,`drivers/crypto/intel/qat`、`geode-aes` 也直接调用;导出符号带 `CRYPTO_INTERNAL` 命名空间(`crypto/cipher.c:56`、`:84`、`:91`),使用者需 `MODULE_IMPORT_NS("CRYPTO_INTERNAL")`(如 `crypto/testmgr.c:41`)。普通驱动应使用 `crypto_alloc_skcipher("ecb(aes)")` 之类的 skcipher API。

限制:

- 只能整块处理,缓冲区至少 `cra_blocksize` 字节;`crypto_cipher_setkey()`(`:42`)校验 `cia_min_keysize ≤ keylen ≤ cia_max_keysize`,密钥长度决定 AES-128/192/256。
- `cipher_crypt_one()`(`:58`)是 `crypto_cipher_encrypt_one()`(`:79`)/`crypto_cipher_decrypt_one()`(`:86`)的共同实现,`dst | src` 未按 `cra_alignmask` 对齐时用栈上 `MAX_CIPHER_BLOCKSIZE + MAX_CIPHER_ALIGNMASK`(31 字节)的缓冲过渡;`setkey_unaligned()`(`:20`)同理用 `kmalloc(GFP_ATOMIC)`。对齐的缓冲区没有这次拷贝:

```c
	if (unlikely(((unsigned long)dst | (unsigned long)src) & alignmask)) {
		unsigned int bs = crypto_cipher_blocksize(tfm);
		u8 buffer[MAX_CIPHER_BLOCKSIZE + MAX_CIPHER_ALIGNMASK];	/* 31 字节, crypto_check_alg 保证够用 */
		u8 *tmp = (u8 *)ALIGN((unsigned long)buffer, alignmask + 1);

		memcpy(tmp, src, bs);
		fn(crypto_cipher_tfm(tfm), tmp, tmp);	/* 原地,实现须支持 dst == src */
		memcpy(dst, tmp, bs);
	} else
		fn(crypto_cipher_tfm(tfm), dst, src);
```
- `cia_encrypt/cia_decrypt` 不得修改 tfm 上下文(可对同一 tfm 并行调用),`crypto_cipher_encrypt_one/decrypt_one` 返回 `void`——错误只能从 `crypto_cipher_setkey` 的返回值得知。栈缓冲大小由 `crypto_check_alg()` 对单块 cipher 的上限校验(`crypto/algapi.c:52`)保证够用。
- `crypto_alloc_cipher()`(`include/crypto/internal/cipher.h:56`)把 `type` 低 4 位强制为 `TYPE_CIPHER`、`mask |= TYPE_MASK`,所以无法用 `type/mask` 换成 skcipher 实现;`crypto_grab_cipher()`/`crypto_spawn_cipher()`(`:183`、`:204`)是模板侧的对应物。

## 4. 关键代码走读

### 4.1 `crypto/api.c:58(__crypto_alg_lookup)` —— 名字、类型、优先级三重匹配
完整代码见 [00 篇 §4.1](./00-crypto-overview.md),这里只记三个不显眼的点:
- 类型匹配只看 `mask` 选中的位;larval 也能通过——它的类型位来自创建者,`crypto_larval_alloc` 用 `mask ?: CRYPTO_ALG_TYPE_MASK` 只保留调用者关心的位(`crypto/api.c:112`)。
- `best` 初值 −2,larval 优先级 −1(`:116`):**同名 larval 会取代空结果**成为候选,调用者随后用 `crypto_is_larval()` 识别。
- 精确匹配(驱动名)**立刻 `break`**,不再比优先级——这是指定驱动名(如 `"cbc-aes-aesni"`)绕过默认选择的机制;模糊匹配遍历全表取最高优先级,所以 `aes` 落到 `aes-aesni`(400)而不是 `aes-lib`(100)。每个候选先 `crypto_mod_get()`(模块引用 + 算法引用),落选者立即 `put`;模块正在卸载的实现被跳过。

### 4.2 `crypto/api.c:253(crypto_alg_lookup)` —— TESTED 与 FIPS 位的两轮查找
```c
	if (!((type | mask) & CRYPTO_ALG_TESTED))
		test |= CRYPTO_ALG_TESTED;

	alg = __crypto_alg_lookup(name, (type | test) & ~fips,
				  (mask | test) & ~fips);
	if (alg) {
		if (((type | mask) ^ fips) & fips)
			mask |= fips;
		mask &= fips;

		if (!crypto_is_larval(alg) &&
		    ((type ^ alg->cra_flags) & mask)) {
			/* Algorithm is disallowed in FIPS mode. */
			crypto_mod_put(alg);
			alg = ERR_PTR(-ENOENT);
		}
	} else if (test) {
		alg = __crypto_alg_lookup(name, type, mask);
		if (alg && !crypto_is_larval(alg))
			alg = ERR_PTR(-ELIBBAD);	/* Test failed */
	}
```
- 第一轮**故意清掉** `FIPS_INTERNAL` 位(`& ~fips`),让 FIPS 内部算法也能被找到,再显式判断:调用者既没在 `type` 也没在 `mask` 里提到 FIPS 位(`((type | mask) ^ fips) & fips` 非零)时,把 `mask` 收窄为只剩 FIPS 位,若结果带 `FIPS_INTERNAL` 则拒绝。调用者写了 `type |= FIPS_INTERNAL`(想要)或 `mask |= FIPS_INTERNAL` 而 `type` 不带(禁止)时,`mask` 保持原样,按原条件复查。
- 第二轮只在第一轮落空且加过 `TESTED` 时进行:用原始条件能找到非 larval 的算法,说明它存在但未通过自测,返回 `-ELIBBAD`;调用者因此不会把它当作"不存在"去创建 larval。整个函数在 `crypto_alg_sem` 读锁内完成。

### 4.3 `crypto/api.c:201(crypto_larval_wait)` —— 60 秒等待与错误归类
```c
	time_left = wait_for_completion_killable_timeout(&larval->completion, 60 * HZ);

	alg = larval->adult;
	if (time_left < 0)
		alg = ERR_PTR(-EINTR);
	else if (!time_left) {
		if (crypto_is_test_larval(larval))
			crypto_larval_kill(larval);
		alg = ERR_PTR(-ETIMEDOUT);
	} else if (!alg || PTR_ERR(alg) == -EEXIST) {
		int err = alg ? -EEXIST : -EAGAIN;
		alg = crypto_alg_lookup(alg->cra_name, type, mask) ?: ERR_PTR(err);
	} else if (IS_ERR(alg))
		;
	else if (crypto_is_test_larval(larval) && !(alg->cra_flags & CRYPTO_ALG_TESTED))
		alg = ERR_PTR(-EAGAIN);
	else if (alg->cra_flags & CRYPTO_ALG_FIPS_INTERNAL)
		alg = ERR_PTR(-EAGAIN);
	else if (!crypto_mod_get(alg))
		alg = ERR_PTR(-EAGAIN);
	crypto_mod_put(&larval->alg);

	if (!IS_ERR(alg) && crypto_is_larval(alg))
		goto again;
```
- 函数开头在 `!crypto_boot_test_finished()` 时调 `crypto_start_test()`(`crypto/api.c:181`):启动期等待任何 larval 都会顺手触发一次自测,这是内置算法自测的第二条触发路径(第一条是 `crypto_start_tests()`)。
- 重查结果若是**测试 larval**(自测尚未完成),`goto again` 继续等;若是另一个并发请求的 larval(probe 以 `-EEXIST` 结束时可能出现),同样等它。
- 对 `adult` 的三次"放行检查"——已测试、非 FIPS 内部、模块可取——任一不满足都返回 `-EAGAIN`,交给 `crypto_alloc_*` 的循环重试,而不是报错。

### 4.4 `crypto/algapi.c:359(crypto_alg_tested)` —— 自测结果如何改写注册表
```c
found:
	q->cra_flags |= CRYPTO_ALG_DEAD;
	alg = test->adult;

	if (crypto_is_dead(alg))
		goto complete;

	if (err == -ECANCELED)
		alg->cra_flags |= CRYPTO_ALG_FIPS_INTERNAL;
	else if (err)
		goto complete;
	else
		alg->cra_flags &= ~CRYPTO_ALG_FIPS_INTERNAL;

	alg->cra_flags |= CRYPTO_ALG_TESTED;

	crypto_alg_finish_registration(alg, &list);

complete:
	list_del_init(&test->alg.cra_list);	/* 摘除 larval、complete_all、put */
```
- 函数开头在写锁下遍历 `crypto_alg_list`,按 `cra_driver_name` 找到未 moribund 的 larval;找不到则打印 "Unexpected test result" 直接返回。
- `crypto_alg_finish_registration()` 在**测试通过之后**才调用,所以"新实现取代旧实现并清理旧实例"发生在自测完成那一刻,而不是注册那一刻——避免未通过自测的实现把可用的旧实现踢掉。
- `-ECANCELED` 的语义是"FIPS 模式下该算法不在批准列表":它仍然可以被注册、被实例抓取(`crypto_grab_spawn` 总是带 `FIPS_INTERNAL` 去找,`crypto/algapi.c:756`),但不能被普通调用者直接分配。
- `crypto_remove_final()`(`:410`)对 `crypto_remove_spawns()` 摘下的死亡实例逐个 `list_del_init` + `crypto_alg_put`,引用归零即触发 §3.5 的延迟释放。

### 4.5 `crypto/algapi.c:742(crypto_grab_spawn)` —— 建立实例对底层的依赖
```c
	alg = crypto_find_alg(name, spawn->frontend,
			      type | CRYPTO_ALG_FIPS_INTERNAL, mask);
	if (IS_ERR(alg))
		return PTR_ERR(alg);

	down_write(&crypto_alg_sem);
	if (!crypto_is_moribund(alg)) {
		list_add(&spawn->list, &alg->cra_users);
		spawn->alg = alg;
		spawn->mask = mask;
		spawn->next = inst->spawns;
		inst->spawns = spawn;
		inst->alg.cra_flags |=
			(alg->cra_flags & CRYPTO_ALG_INHERITED_FLAGS);
		err = 0;
	}
	up_write(&crypto_alg_sem);
	if (err)
		crypto_mod_put(alg);
```
- 底层查找总是带 `FIPS_INTERNAL`,因为实例允许用非批准构件组装批准算法(`ffdhe2048(dh)`);`spawn->frontend` 由 `crypto_grab_skcipher()` 等设置,所以 `type/mask` 会被归一成底层类型的条件。`mask` 通常是 `crypto_check_attr_type()` 算出的 `crypto_algt_inherited_mask(algt)`——只把调用者明确要求的 `ASYNC`/`NEED_FALLBACK`/`ALLOCATES_MEMORY` 位传下去。
- `crypto_register_instance()` 把每个 spawn 回指到实例(`spawn->inst`、`registered = true`,`crypto/algapi.c:692`)、释放这里的算法引用(`:696`),并把所有 spawn 的 `FIPS_INTERNAL` 或起来继承(`:701`);任一 `spawn->dead` 则整体 `-EAGAIN`。
- `crypto_spawn_tfm()`(`:818`)先经 `crypto_spawn_alg()`(`:793`)读锁下检查 `!spawn->dead` 并取引用(模块引用失败则 `crypto_shoot_alg()` 底层算法并返回 `-EAGAIN`),再校验 `(cra_flags ^ type) & mask`,最后 `__crypto_alloc_tfm()`。

### 4.6 `crypto/algboss.c:75(cryptomgr_schedule_probe)` —— 名字解析
```c
	for (p = name; isalnum(*p) || *p == '-' || *p == '_'; p++)
		;
	len = p - name;
	if (!len || *p != '(')			/* 不是 "tmpl(...)" 形式 */
		goto err_free_param;
	memcpy(param->template, name, len);

	i = 0;
	for (;;) {
		name = ++p;
		for (; isalnum(*p) || *p == '-' || *p == '_'; p++)
			;
		if (*p == '(') {			/* 内层括号按 recursion 计数整体跳过 */
			/* ... for (;;) { if (!*++p) goto err; if (*p=='(') recursion++;
			 *       else if (*p==')' && !recursion--) break; } ... */
			p++;
		}
		/* ... 填 param->attrs[i](CRYPTOA_ALG)、param->tb[i + 1];遇 ')' 结束 ... */
```
- 模板名只允许 `[A-Za-z0-9_-]`,后面必须紧跟 `(`;因此 `aes` 这类单块算法名走到这里会以 `NOTIFY_OK` 失败,`crypto_alg_mod_lookup()` 随即返回 `-ENOENT`(它前面已经尝试过 `request_module("crypto-aes")`)。
- 参数解析按最外层括号配对(计数 `recursion`),内层 `hmac(sha256)` 整体作为一个 `CRYPTOA_ALG`;这正是"cryptomgr 只拆最外层"的实现。
- `param->type.data.type = larval->alg.cra_flags & ~CRYPTO_ALG_TESTED`:把请求者的类型位(如 skcipher 0x05)作为 `CRYPTOA_TYPE` 传给模板,模板用 `crypto_check_attr_type()` 判断自己产出的类型是否兼容。

### 4.7 `crypto/testmgr.c:5619(alg_test)` —— FIPS 分支
```c
	if (!fips_enabled && notests) {
		printk_once(KERN_INFO "alg: self-tests disabled\n");
		return 0;
	}
	/* ... 单块 cipher:改用 "ecb(%s)" 的向量 ... */

	i = alg_find_test(alg);
	j = alg_find_test(driver);
	if (i < 0 && j < 0)
		goto notest;

	if (fips_enabled) {
		if (j >= 0 && !alg_test_descs[j].fips_allowed)
			return -EINVAL;

		if (i >= 0 && !alg_test_descs[i].fips_allowed)
			goto non_fips_alg;
	}
	/* ... 分别按 i、j 跑 alg_test_descs[].test();失败且 fips_enabled:fips_fail_notify() + panic() ... */
```
- 同一个实现可能被两套向量覆盖:按算法名(如 `ecb(aes)`)和按驱动名(如 `ecb-aes-aesni`,可附加实现特有的边界用例),两者都跑。
- `fips_allowed` 的判定粒度不同:驱动名条目若为 0 直接 `-EINVAL`(实现不被批准);算法名条目若为 0 则 `-ECANCELED`(整个算法不批准,可降级为内部构件)。
- FIPS 下失败直接 `panic`,这是 FIPS 140-3 "预运行自检失败即进入错误状态"的要求;`fips_fail_notify()` 让订阅 `fips_fail_notif_chain` 的其他子系统也能收到失败事件。

## 5. 配置与开关

| 选项 | 位置 | 影响 |
| --- | --- | --- |
| `CONFIG_CRYPTO` | `crypto/Kconfig`(`menuconfig`) | 编译 `crypto/api.o`、`crypto/cipher.o`(`crypto/Makefile:9`) |
| `CONFIG_CRYPTO_ALGAPI` / `CRYPTO_ALGAPI2` | `crypto/Kconfig:55` / `:61` | `crypto/algapi.o`、`scatterwalk.o`、`proc.o`(`crypto/Makefile:14`–`16`);`ALGAPI` select `ALGAPI2`。只有 `IS_BUILTIN(CONFIG_CRYPTO_ALGAPI)` 时才有启动期静态键 `__crypto_boot_test_finished`(`crypto/api.c:34`)与 `crypto_start_tests()`(`crypto/algapi.c:1077`) |
| `CONFIG_CRYPTO_MANAGER` / `CRYPTO_MANAGER2` | `:138` / `:146` | `cryptomgr.o = algboss.o + testmgr.o`(`crypto/Makefile:70`);`MANAGER` 在 `CRYPTO_SELFTESTS` 时默认跟随 `ALGAPI`;`MANAGER2` 是类型化 API 的依赖并 select 各 `*2`。没有它:`crypto_probing_notify()` 找不到 notifier,`request_module("cryptomgr")` 也失败,模板名永远 `-ENOENT` |
| `CONFIG_CRYPTO_SELFTESTS` / `_FULL` | `:166` / `:185` | 前者依赖 `EXPERT`,启用 `crypto_alloc_test_larval()`、`cryptomgr_schedule_test()` 与完整的 `alg_test()`;未启用时 `alg_test()` 是空桩(`crypto/testmgr.c:63`),注册即视为 `TESTED`。`_FULL` 打开慢速与模糊测试(`noslowtests`/`fuzz_iterations`) |
| `CONFIG_CRYPTO_FIPS` | `:24` | `bool`,依赖 `CRYPTO_DRBG=y && CRYPTO_SELFTESTS` 和 `(MODULE_SIG \|\| !MODULES)`;编译 `crypto/fips.o`(`crypto/Makefile:12`)。未启用时 `fips_enabled` 是宏 `0`(`include/linux/fips.h`),所有 FIPS 分支被编译掉 |
| `CONFIG_CRYPTO_FIPS_NAME` / `_CUSTOM_VERSION` / `_VERSION` | `:34` / `:42` / `:47` | `/proc/sys/crypto/fips_name`(默认 "Linux Kernel Cryptographic API")与 `fips_version`(默认 `UTS_RELEASE`) |
| `CONFIG_CRYPTO_USER` / `CONFIG_PROC_FS` | `:157` / — | Netlink `CRYPTO_MSG_*`(用 `crypto_type->report`,见 [12-crypto-userspace.md](./12-crypto-userspace.md));`/proc/crypto`(`crypto/proc.c:95`),无 `PROC_FS` 则 `crypto_init_proc()` 为空 |

模块参数(`crypto/testmgr.c`,仅 `CRYPTO_SELFTESTS` 编译时有效):`notests`(`:43`,非 FIPS 模式下跳过全部自测,FIPS 下被忽略)、`noslowtests`(`:48`,仅 `_FULL`:跳过慢速测试)、`fuzz_iterations`(`:52`,仅 `_FULL`:模糊测试轮数,默认 100)。

启动参数与 proc:

| 入口 | 实现 | 说明 |
| --- | --- | --- |
| `fips=0\|1` | `crypto/fips.c:25(fips_enable)`,`__setup` 于 `:35` | 置 `fips_enabled`;FIPS 下 `crypto_check_module_sig()`(`crypto/algapi.c:27`)对签名无效的算法模块 `panic()` |
| `/proc/sys/crypto/fips_enabled` | `crypto/fips.c:49` | 0444,只读;真正的开关只在启动时设定 |
| `/proc/sys/crypto/fips_name`、`fips_version` | `:56`、`:63` | 0444;由 `register_sysctl("crypto", ...)`(`:75`)在 `module_init(fips_init)`(`:101`)创建 |
| `/proc/crypto` | `crypto/proc.c:40(c_show)` | 每个算法一段:`name`、`driver`、`module`、`priority`、`refcnt`、`selftest`、`internal`、FIPS 下的 `fips` 列(`no` 表示 `FIPS_INTERNAL`),再由 `cra_type->show` 输出类型化字段;larval 显示 `type : larval`。读时持有 `crypto_alg_sem` 读锁 |

## 6. 与其他模块的交互

| 方向 | 模块 | 交互点 |
| --- | --- | --- |
| 上游 | 类型化 API 层 | `crypto_alloc_*()` → `crypto_alloc_tfm_node()` + 各 `crypto_type`;`crypto_free_*()` → `crypto_destroy_tfm()`;`crypto_has_*()` → `crypto_type_has_alg()`。[02-crypto-skcipher.md](./02-crypto-skcipher.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[05-crypto-aead.md](./05-crypto-aead.md)、[06-crypto-asymmetric.md](./06-crypto-asymmetric.md)、[08-crypto-rng.md](./08-crypto-rng.md)、[09-crypto-acomp.md](./09-crypto-acomp.md) |
| 上游 | 模板层 | `crypto_register_template()`、`crypto_check_attr_type()`、`crypto_attr_alg_name()`、`crypto_grab_*()`、`crypto_inst_setname()`、`*_register_instance()`、`crypto_drop_*()`。[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md) |
| 上游 | 异步包装与引擎 | cryptd/simd/engine 用 `crypto_queue`、`CRYPTO_TFM_REQ_ON_STACK`、`tfm->fb`。[10-crypto-async.md](./10-crypto-async.md) |
| 上游 | 算法实现 | `crypto_register_alg()/algs()`、`MODULE_ALIAS_CRYPTO()`(`include/crypto/algapi.h:45`,同时生成 `name` 与 `crypto-name` 两个别名)、`CRYPTO_ALG_DUP_FIRST`。硬件驱动通过 `drivers/crypto/` 注册 |
| 上游 | 其他子系统 | `crypto_has_alg()` 的直接调用者:`net/tipc/crypto.c:337`、`security/integrity/ima/ima_policy.c:1428`;块层消费者见 [../block/10-block-crypto.md](../block/10-block-crypto.md) |
| 下游 | 模块加载器 / notifier | `request_module("crypto-%s")`、`"crypto-%s-all"`、`"cryptomgr"`;`MODULE_SOFTDEP("pre: cryptomgr")`(`crypto/algapi.c:1140`)。`crypto_chain` 是 `BLOCKING_NOTIFIER_HEAD`,回调可睡眠,`crypto_probing_notify()` 期望 `NOTIFY_STOP` 表示"有人接手"。[../module/00-module-overview.md](../module/00-module-overview.md) |
| 下游 | kthread / workqueue / 同步原语 | `cryptomgr_probe`、`cryptomgr_test` 各一个 kthread;实例释放走 `tmpl->free_work`;`crypto_alg_sem`(查找读、注册/注销/spawn 遍历写)、`larval->completion`、`__crypto_boot_test_finished` 静态键。[../process/62-kthread.md](../process/62-kthread.md)、[../sync/21-workqueue.md](../sync/21-workqueue.md)、[../sync/51-rwlock-rwsem.md](../sync/51-rwlock-rwsem.md)、[../sync/50-completion-semaphore.md](../sync/50-completion-semaphore.md) |
| 下游 | 初始化 | `late_initcall(crypto_algapi_init)`(`crypto/algapi.c:1135`)、`module_init(cryptomgr_init)`(`crypto/algboss.c:250`)、`module_init(fips_init)`、`__setup("fips=")`。[../boot/03-init.md](../boot/03-init.md) |
| 同层 | FIPS / RNG / 非对称 | `fips_fail_notify()` 的订阅者、`CRYPTO_ALG_FIPS_INTERNAL` 的产生与消费见 [08-crypto-rng.md](./08-crypto-rng.md)、[07-crypto-asymmetric-keys.md](./07-crypto-asymmetric-keys.md) |
| 同层 | 用户态与控制面 | `/proc/crypto`、Netlink、AF_ALG 的 `CRYPTO_ALG_KERN_DRIVER_ONLY` 过滤。[12-crypto-userspace.md](./12-crypto-userspace.md) |

## 7. 参考资料

- `Documentation/crypto/architecture.rst` —— 算法注册、模板/实例、`crypto_alg` 字段、自测(对应 §2–§3)
- `Documentation/crypto/intro.rst`、`api-intro.rst`、`api-samples.rst` —— API 用法与示例
- `Documentation/crypto/devel-algos.rst` —— 如何新增算法/模板(`cra_*` 字段填写规范)
- `Documentation/crypto/api-skcipher.rst`、`api-digest.rst`、`api-aead.rst`、`api-rng.rst`、`api-akcipher.rst`、`api-kpp.rst`、`api-sig.rst` —— 各类型 API
- 本系列:[00-crypto-overview.md](./00-crypto-overview.md)、[02-crypto-skcipher.md](./02-crypto-skcipher.md)、[03-crypto-skcipher-templates.md](./03-crypto-skcipher-templates.md)、[04-crypto-hash.md](./04-crypto-hash.md)、[08-crypto-rng.md](./08-crypto-rng.md)、[10-crypto-async.md](./10-crypto-async.md)、[12-crypto-userspace.md](./12-crypto-userspace.md)
- 相关文档:[../block/10-block-crypto.md](../block/10-block-crypto.md)、[../module/00-module-overview.md](../module/00-module-overview.md)、[../process/62-kthread.md](../process/62-kthread.md)、[../sync/51-rwlock-rwsem.md](../sync/51-rwlock-rwsem.md)、[../boot/03-init.md](../boot/03-init.md)
