# 10 内联加密:blk-crypto、keyslot 与 fallback

> **对应源码**:`block/blk-crypto.c`、`block/blk-crypto-profile.c`、`block/blk-crypto-fallback.c`、`block/blk-crypto-sysfs.c`、`block/blk-crypto-internal.h`、`include/linux/blk-crypto.h`、`include/linux/blk-crypto-profile.h`、`include/uapi/linux/blk-crypto.h`
> **内核版本**:v7.3.9

## 1. 概述

内联加密(inline encryption)硬件位于内存与磁盘之间,在数据进出磁盘时按数据单元(data unit,通常是文件系统块或扇区)做加解密;每个单元的 tweak/IV 由 data unit number(DUN)决定,密钥、算法、数据单元大小则由软件预先配置。与传统 crypto API 加速器作用于内存区域不同,它作用于 I/O 请求,因此由块层而非 crypto 子系统管理。大多数硬件只有固定数量的 keyslot(密钥槽),I/O 请求里只携带 keyslot 索引与 DUN,密钥必须先「编程」进某个 keyslot。

blk-crypto 子系统为此提供三样东西:(1)`struct blk_crypto_key`/`struct bio_crypt_ctx` 这套与设备无关的 bio 级 API,文件系统(fscrypt)在构造 bio 时附加加密上下文;(2)`struct blk_crypto_profile` 描述设备的内联加密能力与 keyslot 管理,由 UFS、MMC、dm 等驱动注册;(3)`blk-crypto-fallback`,在没有硬件或硬件不支持所需配置时,用 kernel crypto API 的 skcipher 在 CPU 上完成同样的加解密,使上层只需一套 API。本文按「数据结构 → 提交/完成路径 → keyslot → fallback → 密钥管理」展开。

## 2. 关键数据结构

### 2.1 密钥与配置:`blk_crypto_config`、`blk_crypto_key`、模式表

| 结构体/枚举 | 定义位置 | 关键字段 |
| ----------- | -------- | -------- |
| `enum blk_crypto_mode_num` | `include/linux/blk-crypto.h:13(enum blk_crypto_mode_num)` | `BLK_ENCRYPTION_MODE_AES_256_XTS`、`AES_128_CBC_ESSIV`、`ADIANTUM`、`SM4_XTS`(本版本没有 HWESS 之类的硬件专用模式) |
| `enum blk_crypto_key_type` | `include/linux/blk-crypto.h:26(enum blk_crypto_key_type)` | 位标志:`BLK_CRYPTO_KEY_TYPE_RAW`(明文软件密钥,0x1)、`BLK_CRYPTO_KEY_TYPE_HW_WRAPPED`(硬件封装密钥,0x2);本版本没有 `RAW_WRAPPED` 类型 |
| `struct blk_crypto_config` | `include/linux/blk-crypto.h:91(struct blk_crypto_config)` | `crypto_mode`、`data_unit_size`(2 的幂)、`dun_bytes`(DUN 使用的最大字节数)、`key_type`、`flags`(`BLK_CRYPTO_CFG_ALLOW_HW`,`include/linux/blk-crypto.h:78(BLK_CRYPTO_CFG_ALLOW_HW)`:未置位则强制走 CPU) |
| `struct blk_crypto_key` | `include/linux/blk-crypto.h:112(struct blk_crypto_key)` | `crypto_cfg`、`data_unit_size_bits`、`size`、`bytes[BLK_CRYPTO_MAX_ANY_KEY_SIZE]`;创建后不可变,可被多个 bio 共享,必须先从所有设备驱逐才能释放 |
| `struct blk_crypto_mode` | `block/blk-crypto-internal.h:13(struct blk_crypto_mode)` | 每种算法的 `name`(sysfs 用)、`cipher_str`(fallback 用的 crypto API 名)、`keysize`、`security_strength`、`ivsize` |

全局表 `blk_crypto_modes[]`(`block/blk-crypto.c:21(blk_crypto_modes)`)给出 AES-256-XTS(64 字节密钥、16 字节 IV)、AES-128-CBC-ESSIV、Adiantum(32 字节 IV)、SM4-XTS 四种模式;`BLK_CRYPTO_MAX_IV_SIZE` 为 32,`BLK_CRYPTO_DUN_ARRAY_SIZE`(`include/linux/blk-crypto.h:120(BLK_CRYPTO_DUN_ARRAY_SIZE)`)= 32/8 = 4 个 `u64`,DUN 因此被当作 4 肢多字长整数处理。

### 2.2 bio 与 request 上的加密上下文:`bio_crypt_ctx`

```c
struct bio_crypt_ctx {
	const struct blk_crypto_key	*bc_key;	/* 密钥、算法、数据单元大小 */
	u64				bc_dun[BLK_CRYPTO_DUN_ARRAY_SIZE];	/* 起始 DUN */
};
```

定义于 `include/linux/blk-crypto.h:131(struct bio_crypt_ctx)`。上下文不记录加密还是解密——WRITE 即加密、READ 即解密。`struct bio`(`include/linux/blk_types.h:210(struct bio)`)的 `bi_crypt_context` 指向它,`bio_has_crypt_ctx()`(`include/linux/blk-crypto.h:141(bio_has_crypt_ctx)`)据此判断;`struct request`(`include/linux/blk-mq.h:105(struct request)`)则有 `crypt_ctx`(从第一个 bio 拷贝的上下文)与 `crypt_keyslot`(下发前取得的 keyslot)两个指针。`struct request_queue`(`include/linux/blkdev.h:488(struct request_queue)`)的 `crypto_profile`/`crypto_kobject` 两个字段(`include/linux/blkdev.h:567(crypto_profile)`)指向设备画像与 sysfs 对象。加密上下文由 `bio_crypt_ctx_pool` 分配,`bio_crypt_ctx_init()`(`block/blk-crypto.c:67(bio_crypt_ctx_init)`)在 `subsys_initcall` 中创建 slab 与 mempool。

### 2.3 设备画像:`blk_crypto_profile`、`blk_crypto_ll_ops`、`blk_crypto_keyslot`

`struct blk_crypto_profile`(`include/linux/blk-crypto-profile.h:126(struct blk_crypto_profile)`)分公开与私有两部分。驱动必须填写:`ll_ops`(`struct blk_crypto_ll_ops`,`include/linux/blk-crypto-profile.h:22(struct blk_crypto_ll_ops)`:必选的 `keyslot_program`/`keyslot_evict`,支持硬件封装密钥时可选的 `derive_sw_secret`/`import_key`/`generate_key`/`prepare_key`)、`max_dun_bytes_supported`、`key_types_supported`、`modes_supported[BLK_ENCRYPTION_MODE_MAX]`(每位表示一种 2 的幂数据单元大小)、可选的 `dev`(调用 `ll_ops` 前后做 runtime PM)。块层私有:`num_slots`、`lock`(`rw_semaphore`,序列化所有 `ll_ops` 调用与哈希表变更)、`idle_slots_wait_queue` + `idle_slots`(LRU 链表,最少使用者在前)+ `idle_slots_lock`、`slot_hashtable`/`log_slot_ht_size`(按 `blk_crypto_key` 指针哈希,O(1) 查找)、`slots[]`。

`struct blk_crypto_keyslot`(`block/blk-crypto-profile.c:37(struct blk_crypto_keyslot)`)代表一个硬件槽:`slot_refs`(原子引用计数,同时表示是否有 I/O 在用)、`idle_slot_node`(LRU 链表节点)、`hash_node`、`key`(当前编程的密钥)、`profile`。驱动用 `blk_crypto_keyslot_index()`(`block/blk-crypto-profile.c:226(blk_crypto_keyslot_index)`)把指针换算成硬件索引。

### 2.4 fallback 私有结构

`struct bio_fallback_crypt_ctx`(`block/blk-crypto-fallback.c:40(struct bio_fallback_crypt_ctx)`)内嵌一个 `bio_crypt_ctx`、提交时的 `crypt_iter`(只加解密提交时那一段,因为 bio 可能被拆分后重提交),以及一个 union:写路径不用,读路径用 `work`+`bio` 或 `bi_private_orig`+`bi_end_io_orig` 保存被替换的 bio 字段。`struct blk_crypto_fallback_keyslot`(`block/blk-crypto-fallback.c:76(struct blk_crypto_fallback_keyslot)`)含当前 `crypto_mode` 与每种模式一个 `crypto_sync_skcipher *tfms[]`。fallback 自己也有一个 `blk_crypto_profile`(`blk_crypto_fallback_profile`,`block/blk-crypto-fallback.c:81(blk_crypto_fallback_profile)`),复用同一套 keyslot 管理代码。

## 3. 核心流程

### 3.1 设备能力注册与堆叠

驱动先调用 `blk_crypto_profile_init()`(`block/blk-crypto-profile.c:76(blk_crypto_profile_init)`)(或 devm 版本 `devm_blk_crypto_profile_init()`,`block/blk-crypto-profile.c:155(devm_blk_crypto_profile_init)`)分配 `slots[]`、初始化 LRU 与哈希表,然后填写 `ll_ops`、`max_dun_bytes_supported`、`key_types_supported`、`modes_supported`,最后 `blk_crypto_register()`(`block/blk-crypto-profile.c:433(blk_crypto_register)`)把 profile 挂到 `q->crypto_profile`——若队列支持 T10 PI 则拒绝注册(二者互斥)。UFS 是完整示例:`ufshcd_hba_init_crypto_capabilities()`(`drivers/ufs/core/ufshcd-crypto.c:148(ufshcd_hba_init_crypto_capabilities)`)、`ufshcd_crypto_register()`(`drivers/ufs/core/ufshcd-crypto.c:233(ufshcd_crypto_register)`)。`blk_register_queue()`(`block/blk-sysfs.c:950(blk_register_queue)`)调用 `blk_crypto_sysfs_register()`(`block/blk-crypto-sysfs.c:164(blk_crypto_sysfs_register)`)创建 `/sys/block/<dev>/queue/crypto/`。dm 在 `dm_table_construct_crypto_profile()`(`drivers/md/dm-table.c:1403(dm_table_construct_crypto_profile)`)中从「全支持」出发,对每个底层设备调用 `blk_crypto_intersect_capabilities()`(`block/blk-crypto-profile.c:554(blk_crypto_intersect_capabilities)`)取交集,并用 `blk_crypto_has_capabilities()`(`block/blk-crypto-profile.c:583(blk_crypto_has_capabilities)`)保证新表不比旧表更严格;表切换时 `dm_update_crypto_profile()`(`drivers/md/dm-table.c:1478(dm_update_crypto_profile)`)在首次注册与 `blk_crypto_update_capabilities()`(`block/blk-crypto-profile.c:633(blk_crypto_update_capabilities)`)之间二选一。

### 3.2 bio 提交路径

```text
fscrypt_set_bio_crypt_ctx()                 fs/crypto/block.c:227(fscrypt_set_bio_crypt_ctx)
  └─ bio_crypt_set_ctx()                    block/blk-crypto.c:101(bio_crypt_set_ctx)
文件系统提交:blk_crypto_submit_bio()         include/linux/blk-crypto.h:209(blk_crypto_submit_bio)
  └─ __blk_crypto_submit_bio()              block/blk-crypto.c:252(__blk_crypto_submit_bio)
       ├─ 原生支持 → submit_bio() → submit_bio_noacct()  block/blk-core.c:817(submit_bio_noacct)
       │     └─ blk_crypto_supported()      block/blk-crypto-internal.h:86(blk_crypto_supported) 不支持则 -EOPNOTSUPP
       │     └─ blk_mq_submit_bio()         block/blk-mq.c:3115(blk_mq_submit_bio)
       │          ├─ bio_split_io_at()      按 data_unit_size 对齐拆分点
       │          ├─ blk_mq_bio_to_request()        block/blk-mq.c:2678(blk_mq_bio_to_request)
       │          │    └─ blk_crypto_rq_bio_prep()  拷贝 bc 到 rq->crypt_ctx
       │          └─ blk_crypto_rq_get_keyslot()    block/blk-crypto-internal.h:177(blk_crypto_rq_get_keyslot),失败→blk_mq_end_request()
       │               └─ blk_crypto_get_keyslot()  block/blk-crypto-profile.c:248(blk_crypto_get_keyslot)
       │     驱动:ufshcd_crypto_fill_prdt() 把 keyslot 索引与 DUN 写进传输请求
       └─ 不原生支持 → blk_crypto_fallback_bio_prep()  block/blk-crypto-fallback.c:488(blk_crypto_fallback_bio_prep)
```

`blk_crypto_submit_bio()` 由文件系统直接调用(ext4 回写的 `ext4_io_submit()`(`fs/ext4/page-io.c:389(ext4_io_submit)`)、读路径 `fs/ext4/readpage.c`、fscrypt 的 `fscrypt_zeroout_range()`(`fs/crypto/block.c:373(fscrypt_zeroout_range)`)等),返回 `true` 表示 bio 已被消费(fallback 加密 bio 已提交)。

### 3.3 keyslot 管理

```mermaid
sequenceDiagram
  participant R as blk_mq_submit_bio
  participant P as blk_crypto_get_keyslot
  participant H as ll_ops.keyslot_program
  R->>P: profile, key
  P->>P: down_read(lock) 查哈希表 find_and_grab
  alt 命中:slot_refs++ 并移出 LRU
    P-->>R: slot
  else 未命中
    loop 直到 idle_slots 非空
      P->>P: blk_crypto_hw_enter (down_write + runtime resume)
      P->>P: 再查一次(防止并发编程)
      P->>P: 无空闲则 wait_event(idle_slots_wait_queue)
    end
    P->>H: keyslot_program(key, idx)
    H-->>P: 0
    P->>P: 挂入哈希桶, slot_refs = 1
    P-->>R: slot
  end
  R->>R: rq->crypt_keyslot = slot
```

`blk_crypto_get_keyslot()`(`block/blk-crypto-profile.c:248(blk_crypto_get_keyslot)`)先用读锁快速查找(`blk_crypto_find_and_grab_keyslot`,`block/blk-crypto-profile.c:205(blk_crypto_find_and_grab_keyslot)`);没有则拿写锁、等待空闲槽,从 LRU 头取一个「最久未用」的槽(所有空闲槽都没有 I/O 在用,无需显式驱逐)调用 `keyslot_program`,再挂入新密钥的哈希桶。`blk_crypto_put_keyslot()`(`block/blk-crypto-profile.c:325(blk_crypto_put_keyslot)`)在引用归零时把槽放回 LRU 尾部并唤醒等待者。没有 keyslot 概念的设备(dm、无密钥槽硬件)`num_slots == 0`,直接返回 `NULL`。驱逐由 `blk_crypto_evict_key()`(`block/blk-crypto.c:434(blk_crypto_evict_key)`)→ `__blk_crypto_evict_key()`(`block/blk-crypto-profile.c:343(__blk_crypto_evict_key)`)完成:找到槽、要求 `slot_refs == 0`、调用 `keyslot_evict`、从哈希表摘除。设备复位后 `blk_crypto_reprogram_all_keys()`(`block/blk-crypto-profile.c:398(blk_crypto_reprogram_all_keys)`)重新编程所有槽。

### 3.4 合并、拆分与克隆

- 合并条件:`bio_crypt_ctx_mergeable()`(`block/blk-crypto.c:214(bio_crypt_ctx_mergeable)`)要求两侧都没有上下文,或同一把密钥且 DUN 连续(`bio_crypt_dun_is_contiguous`,`block/blk-crypto.c:167(bio_crypt_dun_is_contiguous)`)。`bio_crypt_ctx_back_mergeable()`/`bio_crypt_ctx_front_mergeable()`/`bio_crypt_ctx_merge_rq()`(`block/blk-crypto-internal.h:37(bio_crypt_ctx_back_mergeable)`、`block/blk-crypto-internal.h:44(bio_crypt_ctx_front_mergeable)`、`block/blk-crypto-internal.h:51(bio_crypt_ctx_merge_rq)`)分别在 `ll_back_merge_fn()`(`block/blk-merge.c:573(ll_back_merge_fn)`)、`ll_front_merge_fn()`(`block/blk-merge.c:591(ll_front_merge_fn)`)、`ll_merge_requests_fn()`(`block/blk-merge.c:628(ll_merge_requests_fn)`)中调用;`blk_rq_merge_ok()`(`block/blk-merge.c:895(blk_rq_merge_ok)`)先用 `bio_crypt_rq_ctx_compatible()`(`block/blk-crypto.c:204(bio_crypt_rq_ctx_compatible)`)排除密钥不同的情况。前向合并后 `bio_attempt_front_merge()`(`block/blk-merge.c:972(bio_attempt_front_merge)`)用 `bio_crypt_do_front_merge()`(`block/blk-crypto-internal.h:166(bio_crypt_do_front_merge)`)把 request 的起始 DUN 更新为新 bio 的 DUN;后向合并 `bio_attempt_back_merge()`(`block/blk-merge.c:941(bio_attempt_back_merge)`)吸收 bio 后调用 `bio_crypt_free_ctx()`(`block/blk-crypto-internal.h:160(bio_crypt_free_ctx)`)释放其上下文;请求合并 `attempt_merge()`(`block/blk-merge.c:774(attempt_merge)`)在吞并 `next` 之前先调用 `blk_crypto_rq_put_keyslot(next)`(`block/blk-merge.c:845(blk_crypto_rq_put_keyslot)`),避免 slot 引用泄漏。
- 拆分:`bio_split_io_at()`(`block/blk-merge.c:335(bio_split_io_at)`)把 `data_unit_size - 1` 并入起始/长度对齐掩码,保证拆分点落在数据单元边界;`__bio_advance()`(`block/bio.c:1678(__bio_advance)`)调用 `__bio_crypt_advance()`(`block/blk-crypto.c:155(__bio_crypt_advance)`),用 `bio_crypt_dun_increment()`(`block/blk-crypto.c:137(bio_crypt_dun_increment)`)按 `bytes >> data_unit_size_bits` 推进 DUN。
- 克隆与释放:`__bio_clone()`(`block/bio.c:856(__bio_clone)`)调用 `__bio_crypt_clone()`(`block/blk-crypto.c:127(__bio_crypt_clone)`)复制上下文;`bio_uninit()`(`block/bio.c:180(bio_uninit)`)释放;`bio_reset()`(`block/bio.c:274(bio_reset)`)对复用仍带加密上下文的 bio 发出 `WARN_ON_ONCE`。

### 3.5 完成路径

keyslot 必须在最后一个 `bio_endio()` 之前释放,否则上层可能在 I/O 仍在使用时驱逐密钥:`blk_complete_request()`(`block/blk-mq.c:905(blk_complete_request)`)在结束 bio 之前调用 `blk_crypto_rq_put_keyslot()`;部分完成时 `blk_update_request()`(`block/blk-mq.c:974(blk_update_request)`)只在 `nr_bytes >= blk_rq_bytes(req)` 时调用 `__blk_crypto_rq_put_keyslot()`(`block/blk-crypto.c:230(__blk_crypto_rq_put_keyslot)`);`__blk_mq_free_request()`(`block/blk-mq.c:819(__blk_mq_free_request)`)与 `blk_mq_end_request_batch()`(`block/blk-mq.c:1186(blk_mq_end_request_batch)`)调用 `blk_crypto_free_request()`(`block/blk-crypto-internal.h:192(blk_crypto_free_request)`)释放 `rq->crypt_ctx`(并警告仍未释放的 keyslot)。passthrough 克隆请求由 `blk_insert_cloned_request()`(`block/blk-mq.c:3245(blk_insert_cloned_request)`)取得 keyslot,`blk_rq_prep_clone()`(`block/blk-mq.c:3359(blk_rq_prep_clone)`)拷贝上下文。

### 3.6 fallback:无硬件时的软件加解密

- **写**:替换 bio。`blk_crypto_fallback_bio_prep()`(`block/blk-crypto-fallback.c:488(blk_crypto_fallback_bio_prep)`)→ `blk_crypto_fallback_encrypt_bio()`(`block/blk-crypto-fallback.c:356(blk_crypto_fallback_encrypt_bio)`)先从 fallback profile 取 keyslot(即取一把已 `setkey` 的 skcipher),然后 `__blk_crypto_fallback_encrypt_bio()`(`block/blk-crypto-fallback.c:242(__blk_crypto_fallback_encrypt_bio)`)为每个源 bvec 段分配 bounce 页(`blk_crypto_alloc_enc_bio`,`block/blk-crypto-fallback.c:172(blk_crypto_alloc_enc_bio)`,先 `alloc_pages_bulk` 再补 mempool),逐数据单元 `crypto_skcipher_encrypt` 到 bounce 页,把 bounce 页组成新 bio(无加密上下文,看起来像普通 bio)提交;源 bio 保留不动,等所有加密 bio 完成后由 `blk_crypto_fallback_encrypt_endio()`(`block/blk-crypto-fallback.c:144(blk_crypto_fallback_encrypt_endio)`)归还页面并 `bio_endio(src)`。
- **读**:挂完成回调。同一个 prep 函数为读 bio 分配 `bio_fallback_crypt_ctx`,保存 `bi_private`/`bi_end_io`,把 `bi_end_io` 换成 `blk_crypto_fallback_decrypt_endio()`(`block/blk-crypto-fallback.c:451(blk_crypto_fallback_decrypt_endio)`),然后摘掉 bio 的加密上下文再下发;数据到达后回调把工作项排入 `blk_crypto_wq`(`WQ_UNBOUND | WQ_HIGHPRI | WQ_MEM_RECLAIM`),`blk_crypto_fallback_decrypt_bio()`(`block/blk-crypto-fallback.c:421(blk_crypto_fallback_decrypt_bio)`)→ `__blk_crypto_fallback_decrypt_bio()`(`block/blk-crypto-fallback.c:373(__blk_crypto_fallback_decrypt_bio)`)原地解密并恢复原 `bi_end_io`。
- **初始化**:惰性。`blk_crypto_start_using_key()`(`block/blk-crypto.c:406(blk_crypto_start_using_key)`)在数据路径之外调用 `blk_crypto_fallback_start_using_mode()`(`block/blk-crypto-fallback.c:624(blk_crypto_fallback_start_using_mode)`),按模式为每个 fallback keyslot 分配 skcipher 并 `smp_store_release(&tfms_inited[mode])`;I/O 路径用 `smp_load_acquire` 校验,未初始化即 `WARN_ON_ONCE` 并失败。`blk_crypto_fallback_init()`(`block/blk-crypto-fallback.c:537(blk_crypto_fallback_init)`)创建 bioset、profile、workqueue、bounce 页池与上下文 mempool。

### 3.7 硬件封装密钥与 ioctl

硬件封装密钥(HW-wrapped key)在内核内存中只以临时封装(ephemerally-wrapped)形式存在,只能由硬件解封:长期封装(long-term wrapped)形式通过 `BLKCRYPTOIMPORTKEY`/`BLKCRYPTOGENERATEKEY` 生成,`BLKCRYPTOPREPAREKEY` 转成临时封装形式供 `blk_crypto_init_key()` 使用;`blk_crypto_ioctl()`(`block/blk-crypto.c:579(blk_crypto_ioctl)`)由 `blkdev_common_ioctl()`(`block/ioctl.c:648(blkdev_common_ioctl)`)分发,分别调用 `blk_crypto_import_key()`/`generate_key()`/`prepare_key()`(`block/blk-crypto-profile.c:484(blk_crypto_import_key)`、`block/blk-crypto-profile.c:504(blk_crypto_generate_key)`、`block/blk-crypto-profile.c:522(blk_crypto_prepare_key)`)并转发给 `ll_ops`。`blk_crypto_derive_sw_secret()`(`block/blk-crypto-profile.c:462(blk_crypto_derive_sw_secret)`)让 fscrypt 从封装密钥派生出软件密钥(文件名加密等)。

## 4. 关键代码走读

### 4.1 `blk_crypto_init_key()`:校验并填充密钥

`block/blk-crypto.c:308(blk_crypto_init_key)`

```c
	mode = &blk_crypto_modes[crypto_mode];
	switch (key_type) {
	case BLK_CRYPTO_KEY_TYPE_RAW:
		if (key_size != mode->keysize)
			return -EINVAL;
		break;
	case BLK_CRYPTO_KEY_TYPE_HW_WRAPPED:
		if (key_size < mode->security_strength ||
		    key_size > BLK_CRYPTO_MAX_HW_WRAPPED_KEY_SIZE)
			return -EINVAL;
		if (!(flags & BLK_CRYPTO_CFG_ALLOW_HW))
			return -EINVAL;
		break;
	default:
		return -EINVAL;
	}
	if (dun_bytes == 0 || dun_bytes > mode->ivsize)
		return -EINVAL;
	if (!is_power_of_2(data_unit_size))
		return -EINVAL;

	blk_key->crypto_cfg.crypto_mode = crypto_mode;
	/* ... dun_bytes / data_unit_size / key_type / flags ... */
	blk_key->data_unit_size_bits = ilog2(data_unit_size);
	blk_key->size = key_size;
	memcpy(blk_key->bytes, key_bytes, key_size);
```

解释:RAW 密钥长度必须恰好等于模式要求的 `keysize`;HW_WRAPPED 密钥长度可变但不得小于 `security_strength`,且必须允许使用硬件(fallback 不支持封装密钥)。`dun_bytes` 不能超过 IV 大小,`data_unit_size` 必须是 2 的幂,以便 DUN 推进只用移位。fscrypt 的 `fscrypt_prepare_inline_crypt_key()`(`fs/crypto/block.c:78(fscrypt_prepare_inline_crypt_key)`)调用它后,再对每个设备调用 `blk_crypto_start_using_key()`。

### 4.2 `__blk_crypto_submit_bio()`:原生还是 fallback

`block/blk-crypto.c:252(__blk_crypto_submit_bio)`

```c
bool __blk_crypto_submit_bio(struct bio *bio)
{
	const struct blk_crypto_key *bc_key = bio->bi_crypt_context->bc_key;
	struct block_device *bdev = bio->bi_bdev;

	/* Error if bio has no data. */
	if (WARN_ON_ONCE(!bio_has_data(bio))) {
		bio_io_error(bio);
		return false;
	}

	/*
	 * If the device does not natively support the encryption context, try to use
	 * the fallback if available.
	 */
	if (!blk_crypto_config_supported_natively(bdev, &bc_key->crypto_cfg)) {
		if (!IS_ENABLED(CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK)) {
			pr_warn_once("%pg: crypto API fallback disabled; failing request.\n",
					bdev);
			bio_endio_status(bio, BLK_STS_NOTSUPP);
			return false;
		}
		return blk_crypto_fallback_bio_prep(bio);
	}

	return true;
}
```

解释:`blk_crypto_config_supported_natively()`(`block/blk-crypto.c:370(blk_crypto_config_supported_natively)`)检查 `q->crypto_profile` 的模式/数据单元大小位图、`max_dun_bytes_supported` 与 `key_types_supported`,并要求 `BLK_CRYPTO_CFG_ALLOW_HW`。返回 `true` 时调用方 `blk_crypto_submit_bio()` 继续 `submit_bio()`;`submit_bio_noacct()`(`block/blk-core.c:817(submit_bio_noacct)`)再做一次 `blk_crypto_supported()`(`block/blk-crypto-internal.h:86(blk_crypto_supported)`)检查,因为 bio 可能被 dm 等重定向到另一个队列;不通过则 `-EOPNOTSUPP`。

### 4.3 `blk_crypto_get_keyslot()`:查找、等待、编程

`block/blk-crypto-profile.c:248(blk_crypto_get_keyslot)`(节选)

```c
	if (profile->num_slots == 0)
		return BLK_STS_OK;

	down_read(&profile->lock);
	slot = blk_crypto_find_and_grab_keyslot(profile, key);
	up_read(&profile->lock);
	if (slot)
		goto success;

	for (;;) {
		blk_crypto_hw_enter(profile);
		slot = blk_crypto_find_and_grab_keyslot(profile, key);
		if (slot) {
			blk_crypto_hw_exit(profile);
			goto success;
		}
		/* If we're here, that means there wasn't a slot that was
		 * already programmed with the key. So try to program it. */
		if (!list_empty(&profile->idle_slots))
			break;
		blk_crypto_hw_exit(profile);
		wait_event(profile->idle_slots_wait_queue,
			   !list_empty(&profile->idle_slots));
	}

	slot = list_first_entry(&profile->idle_slots, struct blk_crypto_keyslot,
				idle_slot_node);
	slot_idx = blk_crypto_keyslot_index(slot);
	err = profile->ll_ops.keyslot_program(profile, key, slot_idx);
	/* ... 成功后挂入哈希桶、slot_refs = 1、移出 LRU ... */
```

解释:`blk_crypto_find_and_grab_keyslot()`(`block/blk-crypto-profile.c:205(blk_crypto_find_and_grab_keyslot)`)在 `atomic_inc_return` 返回 1 时说明拿的是第一个引用,顺手把它从 LRU 链表摘掉。写锁路径(`blk_crypto_hw_enter`,`block/blk-crypto-profile.c:45(blk_crypto_hw_enter)`,先 runtime resume 再 `down_write`)再查一次哈希表,避免并发编程同一密钥。空闲槽取 LRU 头部(最久未用),因为空闲槽的 `slot_refs` 为 0,直接覆盖即可;只有 `blk_crypto_evict_key()` 会显式调用 `keyslot_evict`。

### 4.4 `__blk_crypto_evict_key()`:驱逐

`block/blk-crypto-profile.c:343(__blk_crypto_evict_key)`(节选)

```c
	if (profile->num_slots == 0) {
		if (profile->ll_ops.keyslot_evict) {
			blk_crypto_hw_enter(profile);
			err = profile->ll_ops.keyslot_evict(profile, key, -1);
			blk_crypto_hw_exit(profile);
			return err;
		}
		return 0;
	}

	blk_crypto_hw_enter(profile);
	slot = blk_crypto_find_keyslot(profile, key);
	if (!slot) {
		/* Not an error, since a key not in use by I/O is not guaranteed
		 * to be in a keyslot.  There can be more keys than keyslots. */
		err = 0;
		goto out;
	}
	if (WARN_ON_ONCE(atomic_read(&slot->slot_refs) != 0)) {
		/* BUG: key is still in use by I/O */
		err = -EBUSY;
		goto out_remove;
	}
	err = profile->ll_ops.keyslot_evict(profile, key,
					    blk_crypto_keyslot_index(slot));
out_remove:
	/* Callers free the key even on error, so unlink the key ... */
	hlist_del(&slot->hash_node);
	slot->key = NULL;
```

解释:无 keyslot 的层叠设备只需向下层传播驱逐(`slot = -1`);有 keyslot 时找不到对应槽是正常的(密钥数可能多于槽数),找到但仍有引用则是 bug。无论硬件驱逐是否成功都把槽从哈希表摘除,因为调用者(fscrypt 释放密钥)之后会释放 `blk_crypto_key`,悬空指针会污染哈希查找。

### 4.5 `bio_crypt_dun_is_contiguous()` 与 `bio_crypt_ctx_mergeable()`:合并判定

`block/blk-crypto.c:167(bio_crypt_dun_is_contiguous)`

```c
bool bio_crypt_dun_is_contiguous(const struct bio_crypt_ctx *bc,
				 unsigned int bytes,
				 const u64 next_dun[BLK_CRYPTO_DUN_ARRAY_SIZE])
{
	int i;
	unsigned int carry = bytes >> bc->bc_key->data_unit_size_bits;

	for (i = 0; i < BLK_CRYPTO_DUN_ARRAY_SIZE; i++) {
		if (bc->bc_dun[i] + carry != next_dun[i])
			return false;
		/* If the addition in this limb overflowed, then we need to carry 1 into the next limb. */
		if ((bc->bc_dun[i] + carry) < carry)
			carry = 1;
		else
			carry = 0;
	}
	/* If the DUN wrapped through 0, don't treat it as contiguous. */
	return carry == 0;
}
```

解释:把 DUN 看作小端序的 4 肢 256 位整数,`bc_dun + 数据单元数` 必须逐肢等于下一个 bio 的 DUN;最高肢仍有进位说明 DUN 回绕,为安全起见不合并。`bio_crypt_ctx_mergeable()`(`block/blk-crypto.c:214(bio_crypt_ctx_mergeable)`)先要求 `bc_key` 指针相同(`bio_crypt_ctx_compatible`,`block/blk-crypto.c:195(bio_crypt_ctx_compatible)`:两者皆空或同一把密钥),再检查连续性;`bio_crypt_dun_increment()`(`block/blk-crypto.c:137(bio_crypt_dun_increment)`)是同一套多肢加法,供 bio 推进与 fallback 逐单元加密复用。

### 4.6 `blk_crypto_fallback_bio_prep()`:分流读写

`block/blk-crypto-fallback.c:488(blk_crypto_fallback_bio_prep)`(节选)

```c
	if (WARN_ON_ONCE(!tfms_inited[bc->bc_key->crypto_cfg.crypto_mode])) {
		/* User didn't call blk_crypto_start_using_key() first */
		bio_io_error(bio);
		return false;
	}
	if (bc->bc_key->crypto_cfg.key_type != BLK_CRYPTO_KEY_TYPE_RAW) {
		bio_endio_status(bio, BLK_STS_NOTSUPP);
		return false;
	}
	if (bio_data_dir(bio) == WRITE) {
		blk_crypto_fallback_encrypt_bio(bio);
		return false;
	}

	/* bio READ case: Set up a f_ctx in the bio's bi_private ... */
	f_ctx = mempool_alloc(bio_fallback_crypt_ctx_pool, GFP_NOIO);
	f_ctx->crypt_ctx = *bc;
	f_ctx->crypt_iter = bio->bi_iter;
	f_ctx->bi_private_orig = bio->bi_private;
	f_ctx->bi_end_io_orig = bio->bi_end_io;
	bio->bi_private = (void *)f_ctx;
	bio->bi_end_io = blk_crypto_fallback_decrypt_endio;
	bio_crypt_free_ctx(bio);
	return true;
```

解释:写路径同步加密(在提交者上下文)后返回 `false`,bio 已被消费;读路径把上下文搬到 `bi_private`、摘掉 `bi_crypt_context`,这样下层驱动和 blk-integrity 看到的都是普通 bio,返回 `true` 让调用者继续提交。`crypt_iter` 记录提交时的范围,防止 bio 被拆分后重提交时对错误范围解密。

### 4.7 `__blk_crypto_fallback_encrypt_bio()`:逐单元加密并组装新 bio

`block/blk-crypto-fallback.c:242(__blk_crypto_fallback_encrypt_bio)`(节选)

```c
new_bio:
	nr_enc_pages = min(bio_segments(src_bio), BIO_MAX_VECS);
	enc_bio = blk_crypto_alloc_enc_bio(src_bio, nr_enc_pages, &enc_pages);
	enc_idx = 0;
	for (;;) {
		struct bio_vec src_bv = bio_iter_iovec(src_bio, src_bio->bi_iter);
		struct page *enc_page = enc_pages[enc_idx];

		if (!IS_ALIGNED(src_bv.bv_len | src_bv.bv_offset, data_unit_size)) {
			enc_bio->bi_status = BLK_STS_INVAL;
			goto out_free_enc_bio;
		}
		__bio_add_page(enc_bio, enc_page, src_bv.bv_len, src_bv.bv_offset);
		sg_set_page(&src, src_bv.bv_page, data_unit_size, src_bv.bv_offset);
		sg_set_page(&dst, enc_page, data_unit_size, src_bv.bv_offset);
		enc_idx++;

		for (i = 0; i < src_bv.bv_len; i += data_unit_size) {
			blk_crypto_dun_to_iv(curr_dun, &iv);
			if (crypto_skcipher_encrypt(ciph_req)) { /* ... */ }
			bio_crypt_dun_increment(curr_dun, 1);
			src.offset += data_unit_size;
			dst.offset += data_unit_size;
		}
		bio_advance_iter_single(src_bio, &src_bio->bi_iter, src_bv.bv_len);
		/* ... 一个 enc_bio 装满则 bio_inc_remaining + submit_bio 后 goto new_bio ... */
	}
	submit_bio(enc_bio);
```

解释:每个数据单元做一次 skcipher 请求,IV 由 `blk_crypto_dun_to_iv()`(`block/blk-crypto-fallback.c:233(blk_crypto_dun_to_iv)`)按小端放入;源 bvec 的长度与偏移必须对齐数据单元,否则整个源 bio 以 `BLK_STS_INVAL` 失败。一个源 bio 可能产生多个加密 bio,每多提交一个就 `bio_inc_remaining(src_bio)`,确保源 bio 在最后一个加密 bio 完成时才结束。

### 4.8 `blk_crypto_intersect_capabilities()`:层叠设备取交集

`block/blk-crypto-profile.c:554(blk_crypto_intersect_capabilities)`

```c
void blk_crypto_intersect_capabilities(struct blk_crypto_profile *parent,
				       const struct blk_crypto_profile *child)
{
	if (child) {
		unsigned int i;

		parent->max_dun_bytes_supported =
			min(parent->max_dun_bytes_supported,
			    child->max_dun_bytes_supported);
		for (i = 0; i < ARRAY_SIZE(child->modes_supported); i++)
			parent->modes_supported[i] &= child->modes_supported[i];
		parent->key_types_supported &= child->key_types_supported;
	} else {
		parent->max_dun_bytes_supported = 0;
		memset(parent->modes_supported, 0, sizeof(parent->modes_supported));
		parent->key_types_supported = 0;
	}
}
```

解释:`child == NULL` 对应没有 `DM_TARGET_PASSES_CRYPTO` 特性的 target(自行消费加密上下文的 dm-crypt/dm-inlinecrypt,或不透传的 target),此时父设备能力全部清零;dm-linear/dm-stripe/dm-thin 等则透传底层设备的能力。与完整性的 `queue_limits_stack_integrity()` 要求子设备「完全一致」不同,这里允许各子设备能力不同,只要取交集即可;`blk_crypto_has_capabilities()` 用于拒绝会缩小能力的表切换,因为 bio 创建时宣告的能力必须持续到其完成。

## 5. 配置与开关

| 项 | 位置 | 说明 |
| -- | ---- | ---- |
| `CONFIG_BLK_INLINE_ENCRYPTION` | `block/Kconfig:195` | 启用 blk-crypto;关闭后 `bio_crypt_ctx()` 恒为 `NULL`,所有检查返回 `true`/`false` 空桩 |
| `CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK` | `block/Kconfig:202`,`select CRYPTO_SKCIPHER` | 启用 CPU 回退;关闭后不支持原生加密的 bio 以 `BLK_STS_NOTSUPP` 失败,`blk_crypto_start_using_key()` 返回 `-ENOPKG` |
| `num_prealloc_crypt_ctxs` | `block/blk-crypto.c:58(num_prealloc_crypt_ctxs)`,权限 0444 | `bio_crypt_ctx_pool` 预分配数,默认 128,须 ≥ 并发线程数 × bio 递归深度 |
| `num_keyslots` | `block/blk-crypto-fallback.c:31(num_keyslots)`,变量 `blk_crypto_num_keyslots` | fallback 的 keyslot 数,默认 100;每个模式在每个 keyslot 上各有一把 tfm |
| `num_prealloc_bounce_pg` | `block/blk-crypto-fallback.c:25(num_prealloc_bounce_pg)` | bounce 页池预分配数,默认 `BIO_MAX_VECS` |
| `num_prealloc_fallback_crypt_ctxs` | `block/blk-crypto-fallback.c:35(num_prealloc_fallback_crypt_ctxs)` | `bio_fallback_crypt_ctx_pool` 预分配数,默认 128 |
| `/sys/block/<dev>/queue/crypto/raw_keys`、`hw_wrapped_keys` | `blk_crypto_is_visible()`,`block/blk-crypto-sysfs.c:68(blk_crypto_is_visible)` | 文件存在即表示支持该密钥类型,内容固定为 `supported` |
| `/sys/block/<dev>/queue/crypto/max_dun_bits`、`num_keyslots` | `block/blk-crypto-sysfs.c:41(max_dun_bits_show)`、`block/blk-crypto-sysfs.c:47(num_keyslots_show)` | DUN 位数(= 8 × `max_dun_bytes_supported`)与 keyslot 数 |
| `/sys/block/<dev>/queue/crypto/modes/<AES-256-XTS 等>` | `blk_crypto_mode_show()`,`block/blk-crypto-sysfs.c:116(blk_crypto_mode_show)` | 支持的数据单元大小位图(0x…),模式属性在 `blk_crypto_sysfs_init()`(`block/blk-crypto-sysfs.c:193(blk_crypto_sysfs_init)`)中按 `blk_crypto_modes[]` 动态生成 |
| `BLKCRYPTOIMPORTKEY`/`BLKCRYPTOGENERATEKEY`/`BLKCRYPTOPREPAREKEY` | `include/uapi/linux/blk-crypto.h:40(BLKCRYPTOIMPORTKEY)`;处理函数 `block/blk-crypto.c:457(blk_crypto_ioctl_import_key)`、`block/blk-crypto.c:501(blk_crypto_ioctl_generate_key)`、`block/blk-crypto.c:535(blk_crypto_ioctl_prepare_key)` | 硬件封装密钥的导入/生成/准备,参数结构体 `blk_crypto_*_key_arg` 含 `reserved[]` 必须为 0 |
| 与 blk-integrity 互斥 | `blk_crypto_register()`(`block/blk-crypto-profile.c:433(blk_crypto_register)`)与 `queue_limits_commit_update_frozen()`(`block/blk-settings.c:590(queue_limits_commit_update_frozen)`) | 任一方向发现对方已启用即拒绝(`-EINVAL`/返回 `false`) |

## 6. 与其他模块的交互

- **bio**:`bio_crypt_set_ctx()`(`block/blk-crypto.c:101(bio_crypt_set_ctx)`)从 mempool 分配上下文(要求 `gfp_mask` 含 `__GFP_DIRECT_RECLAIM` 以保证不失败);克隆、推进、释放分别由 `__bio_clone()`、`__bio_advance()`、`bio_uninit()`(`block/bio.c:856(__bio_clone)`、`block/bio.c:1678(__bio_advance)`、`block/bio.c:180(bio_uninit)`)调用对应的 `__bio_crypt_*()`,详见 [02-block-bio.md](./02-block-bio.md)。
- **blk-mq**:上下文在 `blk_mq_bio_to_request()`(`block/blk-mq.c:2678(blk_mq_bio_to_request)`)中拷入 request,keyslot 在 `blk_mq_submit_bio()`(`block/blk-mq.c:3115(blk_mq_submit_bio)`)插入调度器/硬件队列前取得,完成时先于 `bio_endio()` 释放,详见 [03-block-blk-mq.md](./03-block-blk-mq.md)。
- **合并与拆分**:DUN 连续性是合并的前置条件,拆分点受数据单元对齐约束,见 [04-block-queue-limits.md](./04-block-queue-limits.md)。
- **数据完整性**:二者都是 bio 的附加数据,但硬件同时启用会互相干扰,注册与 limits 提交阶段双向拒绝;fallback 也不支持与 PI 共存,见 [08-block-integrity.md](./08-block-integrity.md)。
- **fscrypt**:`fscrypt_set_bio_crypt_ctx()`(`fs/crypto/block.c:227(fscrypt_set_bio_crypt_ctx)`)按文件偏移生成 DUN 并调用 `bio_crypt_set_ctx()`;`fscrypt_prepare_inline_crypt_key()`(`fs/crypto/block.c:78(fscrypt_prepare_inline_crypt_key)`)、`fscrypt_destroy_inline_crypt_key()`(`fs/crypto/block.c:147(fscrypt_destroy_inline_crypt_key)`)、`fscrypt_derive_sw_secret()`(`fs/crypto/block.c:174(fscrypt_derive_sw_secret)`)封装密钥的整个生命周期(本系列暂无 fscrypt 文档)。
- **device-mapper**:带 `DM_TARGET_PASSES_CRYPTO` 的 target(dm-linear、dm-stripe、dm-thin)自动继承底层设备硬件加密能力的交集,dm-crypt/dm-inlinecrypt 则把能力清零;dm 的 profile 没有 keyslot(`blk_crypto_profile_init(profile, 0)`),`ll_ops.keyslot_evict` 负责向下层设备传播驱逐,见 `drivers/md/dm-table.c`。
- **驱动**:UFS(`drivers/ufs/core/ufshcd-crypto.c`,`ufshcd_crypto_ops`)与 MMC(`drivers/mmc/core/crypto.c`)实现 `ll_ops`,在构造传输请求时用 `blk_crypto_keyslot_index(rq->crypt_keyslot)` 取索引、用 `rq->crypt_ctx->bc_dun` 填 DUN。
- **总览**:[00-block-overview.md](./00-block-overview.md)。

## 7. 参考资料

- `Documentation/block/inline-encryption.rst`:设计目标、约束、blk-crypto-fallback 与硬件封装密钥章节(本文写作时已确认存在)。
- 相关文档:[00-block-overview.md](./00-block-overview.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[08-block-integrity.md](./08-block-integrity.md)。
