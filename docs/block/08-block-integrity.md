# 08 数据完整性:T10 protection information 与 bio_integrity

> **对应源码**:`block/bio-integrity.c`、`block/bio-integrity-auto.c`、`block/bio-integrity-fs.c`、`block/t10-pi.c`、`block/blk-integrity.c`、`block/blk-settings.c`、`include/linux/bio-integrity.h`、`include/linux/blk-integrity.h`、`include/linux/t10-pi.h`、`include/linux/blkdev.h`
> **内核版本**:v7.3.9

## 1. 概述

块层数据完整性框架实现 T10 Protection Information(PI,保护信息):在每个 protection interval(通常是逻辑块)的数据后面附带一小段元数据——guard tag(校验和)、application tag(应用标签)与 reference tag(参考标签,通常为 LBA)——让 HBA/设备或主机在每个 I/O 路径节点都能校验数据,从而在写入时而非数月后的读取时发现损坏。按 SCSI 术语,`DIF`(Data Integrity Field)指 PI 由 HBA 生成/校验、主机不可见,`DIX`(Data Integrity Extension)指 PI 由主机(操作系统或文件系统)生成/校验并通过独立的 scatter-gather 列表与 HBA 交换;块层实现的是后者,并额外提供「块层自动生成/校验」模式,使不感知 PI 的文件系统也能受益。

在 v7.3.9 中,设备能力不再是旧的 `struct blk_integrity_profile` + `blk_integrity_register()`,而是直接填写在 `struct queue_limits`(`include/linux/blkdev.h:380(struct queue_limits)`)末尾的 `integrity` 字段——一个 7 字节的 `struct blk_integrity`(`include/linux/blkdev.h:119(struct blk_integrity)`),由驱动在分配磁盘前设置、`blk_validate_limits()` 统一校验。PI 元数据在 bio 上由 `struct bio_integrity_payload`(简称 bip)承载,有三个来源:

- **块层自动**(`block/bio-integrity-auto.c`):`blk_mq_submit_bio()` 调用 `bio_integrity_action()` 决定动作后,`bio_integrity_prep()` 分配缓冲、写时生成、读完成时校验;
- **文件系统自备**(`block/bio-integrity-fs.c`):iomap/xfs 通过 `fs_bio_integrity_alloc/generate/verify` 在提交者一侧完成同样工作,以便在 bio 交给块层前就把 PI 放好;
- **用户态提供**(`bio_integrity_map_iter()`/`bio_integrity_map_user()`):io_uring 带 PI 属性的读写、NVMe ioctl 的 `metadata` 缓冲,把用户内存中的 PI 直接映射进 bip。

## 2. 关键数据结构

### 2.1 磁盘格式:`t10_pi_tuple` 与 `crc64_pi_tuple`

| 结构体 | 定义位置 | 布局 | 说明 |
| ------ | -------- | ---- | ---- |
| `struct t10_pi_tuple` | `include/linux/t10-pi.h:42(struct t10_pi_tuple)` | `guard_tag`(2B)+ `app_tag`(2B)+ `ref_tag`(4B) | 传统 8 字节 T10 PI;guard 为 CRC-16 T10DIF(`crc_t10dif_update`)或 IP checksum |
| `struct crc64_pi_tuple` | `include/linux/t10-pi.h:56(struct crc64_pi_tuple)` | `guard_tag`(8B)+ `app_tag`(2B)+ `ref_tag`(6B) | 扩展 PI(ext PI):64 位 guard(`crc64_nvme`)、48 位 ref tag,共 16 字节 |

T10 定义了 4 种保护类型(`enum t10_dif_type`,`include/linux/t10-pi.h:22(enum t10_dif_type)`):Type 0 不保护;Type 1 定义 guard 与 ref tag(ref tag = 目标 LBA 的低 32 位,设备逐块递增校验);Type 2 与 Type 1 类似但通过 32 字节 CDB 指定起始 ref tag;Type 3 只定义 guard tag(ref tag 不校验)。块层用 `BLK_INTEGRITY_REF_TAG` 标志区分「需要校验 ref tag」(Type 1/2)与「不校验」(Type 3),用 `csum_type` 区分校验算法,组合出的名字由 `blk_integrity_profile_name()`(`block/blk-integrity.c:203(blk_integrity_profile_name)`)给出:`T10-DIF-TYPE1-CRC`、`T10-DIF-TYPE3-IP`、`EXT-DIF-TYPE1-CRC64` 等。

辅助函数 `t10_pi_ref_tag(rq)`/`ext_pi_ref_tag(rq)`(`include/linux/t10-pi.h:51(t10_pi_ref_tag)`、`include/linux/t10-pi.h:71(ext_pi_ref_tag)`)供驱动在构造 CDB/命令时计算期望的参考标签,`full_pi_ref_tag()`(`include/linux/t10-pi.h:29(full_pi_ref_tag)`)在设备设置了 `interval_exp` 时按 protection interval 而非逻辑块大小换算。

### 2.2 `struct blk_integrity`:设备能力描述

定义于 `include/linux/blkdev.h:119(struct blk_integrity)`,嵌在 `struct queue_limits`(`include/linux/blkdev.h:380(struct queue_limits)`)的 `integrity` 字段中,随 limits 一起被校验、堆叠和复制:

| 字段 | 含义 |
| ---- | ---- |
| `flags` | `BLK_INTEGRITY_*` 位(`include/linux/blk-integrity.h:11(enum blk_integrity_flags)`):`NOVERIFY`/`NOGENERATE`(用户通过 sysfs 关闭校验/生成)、`DEVICE_CAPABLE`(HBA/设备自身能处理 PI,即 DIF)、`REF_TAG`(校验/生成 ref tag,Type 1/2)、`STACKED`(由 `queue_limits_stack_integrity()` 堆叠而来)、`SPLIT_INTERVAL_CAPABLE`(允许一个 protection interval 跨越多个 bvec) |
| `csum_type` | `enum blk_integrity_checksum`(`include/linux/blkdev.h:112(enum blk_integrity_checksum)`):`BLK_INTEGRITY_CSUM_NONE/IP/CRC/CRC64` |
| `metadata_size` | 每个 protection interval 对应的元数据总字节数(≥ `pi_tuple_size`) |
| `pi_offset` | PI 在元数据块内的偏移(前面可以有其他 opaque 元数据,其字节也参与 guard 计算) |
| `interval_exp` | protection interval 大小的 log2,未设置时取逻辑块大小 |
| `tag_size` | 文件系统可用的 app tag 字节数:SCSI 仅在设备自身可处理 PI 且支持 ATO 时设置,NVMe 对 Type 1/2 给 2、Type 3 给 6 或 8 |
| `pi_tuple_size` | PI 元组大小:8(`t10_pi_tuple`)或 16(`crc64_pi_tuple`) |

常用内联访问器都在 `include/linux/blk-integrity.h`:`blk_integrity_queue_supports_integrity()`(`include/linux/blk-integrity.h:44(blk_integrity_queue_supports_integrity)`,以 `metadata_size != 0` 判断)、`blk_get_integrity()`(`include/linux/blk-integrity.h:49(blk_get_integrity)`)、`bdev_get_integrity()`(`include/linux/blk-integrity.h:57(bdev_get_integrity)`)、`queue_max_integrity_segments()`(`include/linux/blk-integrity.h:63(queue_max_integrity_segments)`)、`bio_integrity_intervals()`/`bio_integrity_bytes()`(`include/linux/blk-integrity.h:78(bio_integrity_intervals)`、`include/linux/blk-integrity.h:84(bio_integrity_bytes)`,把 512 字节扇区数换算成 interval 数与元数据字节数)、`blk_integrity_rq()`(`include/linux/blk-integrity.h:90(blk_integrity_rq)`,检查 `REQ_INTEGRITY`)。`bdev_has_integrity_csum()`(`include/linux/blkdev.h:1400(bdev_has_integrity_csum)`)被 xfs 用来决定是否设置 `IOMAP_F_INTEGRITY`(`fs/xfs/xfs_iomap.c:100(xfs_bmbt_to_iomap)`),也被 `bdev_stable_writes()` 用于禁止写合并。

### 2.3 `struct bio_integrity_payload`:bio 上的 PI 元数据

定义于 `include/linux/bio-integrity.h:23(struct bio_integrity_payload)`,比旧版本精简了很多(不再内嵌 `bip_work`/`bip_bio`/`bip_inline_vecs`):

```c
struct bio_integrity_payload {
	struct bvec_iter	bip_iter;	/* 元数据游标:bi_sector 存 seed */
	unsigned short		bip_vcnt;	/* 已使用的 bvec 数 */
	unsigned short		bip_max_vcnt;	/* bvec 槽位数 */
	unsigned short		bip_flags;	/* BIP_* 控制标志 */
	u16			app_tag;	/* 用户指定的 application tag */
	struct bio_vec		*bip_vec;	/* 元数据页数组 */
};
```

`bip_iter.bi_sector` 被复用为 seed(`bip_get_seed()`/`bip_set_seed()`,`include/linux/bio-integrity.h:64(bip_get_seed)`),即第一个 interval 的 ref tag 值。bio 通过 `bio->bi_integrity` 指向 bip 并置 `REQ_INTEGRITY`;`bio_integrity()`(`include/linux/bio-integrity.h:46(bio_integrity)`)仅在 `REQ_INTEGRITY` 置位时返回 bip,没有 `CONFIG_BLK_DEV_INTEGRITY` 时恒返回 `NULL`。`enum bip_flags`(`include/linux/bio-integrity.h:7(enum bip_flags)`)中需要关注的有:`BIP_BLOCK_INTEGRITY`(块层自动模式所有,完成时由块层释放)、`BIP_MAPPED_INTEGRITY`(ref tag 已重映射到物理 LBA)、`BIP_IP_CHECKSUM`、`BIP_COPY_USER`(使用了 bounce buffer)、`BIP_CHECK_GUARD/REFTAG/APPTAG`(三者合称 `BIP_CHECK_FLAGS`,决定是否生成/校验)、`BIP_DISK_NOCHECK`(要求 HBA 不校验)、`BIP_MEMPOOL`(缓冲来自 `integrity_buf_pool`)。`BIP_CLONE_FLAGS`(`include/linux/bio-integrity.h:34(BIP_CLONE_FLAGS)`)列出克隆 bio 时允许继承的标志。

### 2.4 动作枚举与两种私有包装

`enum bio_integrity_action`(`include/linux/blk-integrity.h:179(enum bio_integrity_action)`):`BI_ACT_BUFFER`(需要分配缓冲)、`BI_ACT_CHECK`(需要生成/校验 PI)、`BI_ACT_ZERO`(缓冲需清零,避免把内核内存泄漏到盘上)。两种模式各自有一个把 bip 与资源打包的结构:`struct bio_integrity_data`(`block/bio-integrity-auto.c:16(struct bio_integrity_data)`,含 `bio` 回指针、`saved_bio_iter`、`work`、内嵌 `bip` 与 `bvec`)和 `struct fs_bio_integrity_buf`(`block/bio-integrity-fs.c:9(struct fs_bio_integrity_buf)`,内嵌 `bip` 与 `bvec`),分别由 `bid_pool`、`fs_bio_integrity_pool` 两个 mempool 供给。

## 3. 核心流程

### 3.1 设备能力声明与校验

驱动在 `queue_limits` 中填写 `integrity` 后调用 `blk_mq_alloc_disk()`,其内部 `__blk_alloc_disk()`(`block/genhd.c:1520(__blk_alloc_disk)`)→ `blk_alloc_queue()`(`block/blk-core.c:436(blk_alloc_queue)`)→ `blk_set_default_limits()`(`block/blk-settings.c:528(blk_set_default_limits)`)→ `blk_validate_limits()`(`block/blk-settings.c:346(blk_validate_limits)`)→ `blk_validate_integrity_limits()`(`block/blk-settings.c:126(blk_validate_integrity_limits)`)校验;运行期通过 sysfs 修改则走 `queue_limits_commit_update_frozen()`(`block/blk-settings.c:590(queue_limits_commit_update_frozen)`)。规则如下:无 `metadata_size` 时必须没有校验类型/tag/ref tag,并强制设置 `NOGENERATE|NOVERIFY`;`pi_offset + pi_tuple_size ≤ metadata_size`;`pi_tuple_size` 必须与 `csum_type` 对应元组大小一致;`interval_exp` 不小于 9 且不大于逻辑块大小的 log2;不支持 interval 跨 bvec 的设备(`!BLK_SPLIT_INTERVAL_CAPABLE`)会提高 `dma_alignment`;最后用 `max_integrity_io_size()`(`include/linux/blkdev.h:1815(max_integrity_io_size)`)收紧 `max_sectors`,保证块层自动模式能用单段缓冲装下整个 bio 的元数据。堆叠设备由 `queue_limits_stack_integrity()`(`block/blk-settings.c:980(queue_limits_stack_integrity)`)取交集,dm 在 `dm_calculate_queue_limits()`(`drivers/md/dm-table.c:1778(dm_calculate_queue_limits)`)和 `dm_set_device_limits()`(`drivers/md/dm-table.c:421(dm_set_device_limits)`)中调用。硬件内联加密与 PI 不能并存:`blk_crypto_register()`(`block/blk-crypto-profile.c:433(blk_crypto_register)`)遇到支持完整性的队列会拒绝注册;`queue_limits_commit_update_frozen()`(`block/blk-settings.c:590(queue_limits_commit_update_frozen)`)在队列已有 crypto profile 且 `integrity.tag_size` 非零时也返回 `-EINVAL`。

### 3.2 提交路径:决定动作

```text
submit_bio() → submit_bio_noacct()                 block/blk-core.c:817(submit_bio_noacct)
  └─ blk_mq_submit_bio()                           block/blk-mq.c:3115(blk_mq_submit_bio)
       ├─ __bio_split_to_limits()                  (bio_integrity_trim 同步裁剪)
       ├─ bio_integrity_action()                   include/linux/blk-integrity.h:193(bio_integrity_action)
       │    └─ __bio_integrity_action()            block/bio-integrity.c:25(__bio_integrity_action)
       ├─ bio_integrity_prep(bio, action)          block/bio-integrity-auto.c:83(bio_integrity_prep)
       │    ├─ bio_integrity_alloc_buf()           block/bio-integrity.c:68(bio_integrity_alloc_buf)
       │    ├─ bio_integrity_setup_default()       block/bio-integrity.c:103(bio_integrity_setup_default)
       │    └─ bio_integrity_generate()  [WRITE]   block/t10-pi.c:349(bio_integrity_generate)
       ├─ blk_mq_attempt_bio_merge()               (blk_integrity_merge_bio 判定)
       └─ blk_mq_bio_to_request()                  block/blk-mq.c:2678(blk_mq_bio_to_request)
            └─ blk_rq_count_integrity_sg()         block/blk-integrity.c:28(blk_rq_count_integrity_sg)
  驱动下发:blk_mq_start_request()                  block/blk-mq.c:1357(blk_mq_start_request)
       └─ blk_integrity_prepare(rq)  [WRITE, REF_TAG]  block/t10-pi.c:559(blk_integrity_prepare)
```

### 3.3 生成与校验循环

`bio_integrity_generate()`/`bio_integrity_verify()`(`block/t10-pi.c:364(bio_integrity_verify)`)都调用 `blk_integrity_iterate()`(`block/t10-pi.c:307(blk_integrity_iterate)`):它用 `struct blk_integrity_iter`(`block/t10-pi.c:28(struct blk_integrity_iter)`)同时维护数据游标 `data_iter` 与元数据游标 `prot_iter`,以 `interval_remaining` 追踪当前 interval 已累计的字节数。每读完 `interval` 字节数据就进入 `blk_integrity_interval()`(`block/t10-pi.c:270(blk_integrity_interval)`):先由 `blk_integrity_csum_offset()`(`block/t10-pi.c:75(blk_integrity_csum_offset)`)把 PI 前面的 opaque 元数据并入校验和,然后直接在元数据页上(或拷到栈上的 `union pi_tuple`)做 `blk_integrity_verify()`(`block/t10-pi.c:211(blk_integrity_verify)`)/`blk_integrity_set()`(`block/t10-pi.c:254(blk_integrity_set)`),最后 `seed++`、校验和归零。

```mermaid
flowchart LR
  subgraph submit["提交(blk_mq_submit_bio)"]
    A[bio 无 bip] -->|bio_integrity_action| B{action}
    B -->|BUFFER\|CHECK| C[bio_integrity_prep<br/>分配 bio_integrity_data]
    B -->|0| D[直接下发]
    C -->|WRITE| E[bio_integrity_generate<br/>blk_integrity_iterate verify=false]
    C -->|READ| F[保存 saved_bio_iter]
    E --> G[blk_mq_bio_to_request<br/>计数 nr_integrity_segments]
    F --> G
  end
  subgraph done["完成"]
    G --> H[bio_endio] --> I{READ 且 BIP_CHECK_FLAGS?}
    I -->|是| J[kintegrityd_wq<br/>bio_integrity_verify_fn] --> K[bio_integrity_verify<br/>失败→BLK_STS_PROTECTION]
    I -->|否| L[bio_integrity_finish<br/>释放 bip 与缓冲]
    K --> L --> M[调用 bi_end_io]
  end
```

### 3.4 读完成路径

`bio_endio()`(`block/bio.c:1909(bio_endio)`)在调用 `bi_end_io` 之前先执行 `bio_integrity_endio()`(`block/blk.h:261(bio_integrity_endio)`);若 bip 带 `BIP_BLOCK_INTEGRITY`,进入 `__bio_integrity_endio()`(`block/bio-integrity-auto.c:56(__bio_integrity_endio)`):读请求且无 I/O 错误且需要校验时,把工作项挂到 `kintegrityd_wq`(高优先级、CPU 密集型、每 CPU 最大并发 1 的 workqueue)并返回 `false` 让 `bio_endio()` 暂不完成;`bio_integrity_verify_fn()`(`block/bio-integrity-auto.c:36(bio_integrity_verify_fn)`)在进程上下文校验,把结果写入 `bio->bi_status`,释放资源后再次 `bio_endio()`。写请求直接释放。

### 3.5 reference tag 重映射

块层生成的 PI 用 bio 的 `bi_sector` 作 seed,用户提供的 PI 用 `meta->seed`;若 bio 在提交后被重映射(分区偏移、dm 克隆后改 sector),PI 里的 ref tag 就与设备看到的 LBA 不一致。为此 `blk_mq_start_request()`(`block/blk-mq.c:1357(blk_mq_start_request)`)对带 `REF_TAG` 的写请求调用 `blk_integrity_prepare()`(`block/t10-pi.c:559(blk_integrity_prepare)`),沿 `__rq_for_each_bio` 把每个元组的 ref tag 从虚拟值改为 `blk_rq_pos(rq)` 对应的物理值并置 `BIP_MAPPED_INTEGRITY`;读完成时 `blk_complete_request()`/`blk_update_request()`(`block/blk-mq.c:905(blk_complete_request)`、`block/blk-mq.c:974(blk_update_request)`)调用 `blk_integrity_complete()`(`block/t10-pi.c:564(blk_integrity_complete)`)改回虚拟值。只有当元组中的 ref 恰好等于虚拟值时才改写,用户填了其它值(例如 escape)的元组保持原样。

### 3.6 request 侧:合并与段计数

每个带 bip 的 bio 被并入 request 时,`blk_mq_bio_to_request()`(`block/blk-mq.c:2678(blk_mq_bio_to_request)`)用 `blk_rq_count_integrity_sg()`(`block/blk-integrity.c:28(blk_rq_count_integrity_sg)`)统计物理段数到 `rq->nr_integrity_segments`(`include/linux/blk-mq.h:105(struct request)`);合并前 `ll_new_hw_segment()`(`block/blk-merge.c:542(ll_new_hw_segment)`)、`ll_merge_requests_fn()`(`block/blk-merge.c:628(ll_merge_requests_fn)`)分别调用 `blk_integrity_merge_bio()`/`blk_integrity_merge_rq()`(`block/blk-integrity.c:170(blk_integrity_merge_bio)`、`block/blk-integrity.c:140(blk_integrity_merge_rq)`):两侧必须同时带或同时不带 PI,`bip_flags` 必须相同,app tag 相同,段数之和不超过 `max_integrity_segments`,并且 `ll_back_merge_fn()`/`ll_front_merge_fn()`(`block/blk-merge.c:573(ll_back_merge_fn)`、`block/blk-merge.c:591(ll_front_merge_fn)`)用 `integrity_req_gap_back_merge()`(`block/blk.h:275(integrity_req_gap_back_merge)`)检查元数据段之间没有 SG gap。驱动侧用 `blk_rq_map_integrity_sg()`(`block/blk-mq-dma.c:404(blk_rq_map_integrity_sg)`)把 bip 映射成独立的 scatterlist(如 SCSI 的 `scsi_alloc_sgtables()`,`drivers/scsi/scsi_lib.c:1154(scsi_alloc_sgtables)`)。

## 4. 关键代码走读

### 4.1 `__bio_integrity_action()`:根据设备与操作决定动作

`block/bio-integrity.c:25(__bio_integrity_action)`

```c
unsigned int __bio_integrity_action(struct bio *bio)
{
	struct blk_integrity *bi = blk_get_integrity(bio->bi_bdev->bd_disk);

	if (WARN_ON_ONCE(bio_has_crypt_ctx(bio)))
		return 0;

	switch (bio_op(bio)) {
	case REQ_OP_READ:
		if (bi->flags & BLK_INTEGRITY_NOVERIFY) {
			if (bi_offload_capable(bi))	/* metadata_size == pi_tuple_size */
				return 0;
			return BI_ACT_BUFFER;
		}
		return BI_ACT_BUFFER | BI_ACT_CHECK;
	case REQ_OP_WRITE:
	case REQ_OP_ZONE_APPEND:
		/* ... flush 伪装成 write 时返回 0 ... */
		if (bi->flags & BLK_INTEGRITY_NOGENERATE) {
			if (bi_offload_capable(bi))
				return 0;
			return BI_ACT_BUFFER | BI_ACT_ZERO;
		}
		if (bi->metadata_size > bi->pi_tuple_size)
			return BI_ACT_BUFFER | BI_ACT_CHECK | BI_ACT_ZERO;
		return BI_ACT_BUFFER | BI_ACT_CHECK;
	default:
		return 0;
	}
}
```

解释:默认情况下(用户未通过 sysfs 关闭)读写都带 `BI_ACT_CHECK`,即使设备是 DIF 能力的,块层也会在主机侧再生成/校验一遍。只有关闭 `read_verify`/`write_generate` 且设备没有额外 opaque 元数据(`bi_offload_capable`,`block/bio-integrity.c:20(bi_offload_capable)`)时,才完全交给 HBA 处理、不分配缓冲;若存在额外元数据,缓冲仍要分配(写时还要清零,防止泄漏内核内存)。带内联加密上下文的 bio 不允许同时带 PI。外层 `bio_integrity_action()`(`include/linux/blk-integrity.h:193(bio_integrity_action)`)在设备不支持或 bio 已有 bip(文件系统/用户提供)时直接返回 0。

### 4.2 `bio_integrity_prep()`:块层自动模式的准备

`block/bio-integrity-auto.c:83(bio_integrity_prep)`

```c
void bio_integrity_prep(struct bio *bio, unsigned int action)
{
	struct bio_integrity_data *bid;

	bid = mempool_alloc(&bid_pool, GFP_NOIO);
	bio_integrity_init(bio, &bid->bip, &bid->bvec, 1);
	bid->bio = bio;
	bid->bip.bip_flags |= BIP_BLOCK_INTEGRITY;
	bio_integrity_alloc_buf(bio, GFP_NOIO, action & BI_ACT_ZERO);
	if (action & BI_ACT_CHECK)
		bio_integrity_setup_default(bio);

	/* Auto-generate integrity metadata if this is a write */
	if (bio_data_dir(bio) == WRITE && (bid->bip.bip_flags & BIP_CHECK_FLAGS))
		bio_integrity_generate(bio);
	else
		bid->saved_bio_iter = bio->bi_iter;
}
```

解释:从 `bid_pool` 取一个 `bio_integrity_data`,`bio_integrity_init()`(`block/bio-integrity.c:132(bio_integrity_init)`)把内嵌 bip 挂到 bio 上并置 `REQ_INTEGRITY`;`bio_integrity_alloc_buf()`(`block/bio-integrity.c:68(bio_integrity_alloc_buf)`)用 `kmalloc` 分配 `bio_integrity_bytes()` 字节的连续缓冲(失败时退回 `integrity_buf_pool` 的整页并置 `BIP_MEMPOOL`)。`bio_integrity_setup_default()`(`block/bio-integrity.c:103(bio_integrity_setup_default)`)以 `bi_sector` 为 seed,按设备能力设置 `BIP_CHECK_GUARD`、`BIP_IP_CHECKSUM`、`BIP_CHECK_REFTAG`。写请求立即生成 PI;读请求保存当前 `bi_iter`,供完成时从正确的起始扇区开始校验。

### 4.3 `blk_integrity_iterate()` 与 `blk_integrity_interval()`:按 interval 推进

`block/t10-pi.c:307(blk_integrity_iterate)`(节选核心循环)

```c
	while (iter.data_iter.bi_size && ret == BLK_STS_OK) {
		struct bio_vec bv = bvec_iter_bvec(iter.bio->bi_io_vec,
						   iter.data_iter);
		void *kaddr = bvec_kmap_local(&bv);
		void *data = kaddr;
		unsigned int len;

		bvec_iter_advance_single(iter.bio->bi_io_vec, &iter.data_iter,
					 bv.bv_len);
		while (bv.bv_len && ret == BLK_STS_OK) {
			len = min(iter.interval_remaining, bv.bv_len);
			blk_calculate_guard(&iter, data, len);
			bv.bv_len -= len;
			data += len;
			iter.interval_remaining -= len;
			if (!iter.interval_remaining)
				ret = blk_integrity_interval(&iter, verify);
		}
		kunmap_local(kaddr);
	}
```

解释:外层逐个数据 bvec 做 `kmap_local`,内层把 bvec 切成不超过 `interval_remaining` 的片段累加校验和(`blk_calculate_guard`,`block/t10-pi.c:39(blk_calculate_guard)`,按 `csum_type` 分别调用 `crc64_nvme`、`crc_t10dif_update`、`csum_partial`);一个 interval 凑满就调用 `blk_integrity_interval()`(`block/t10-pi.c:270(blk_integrity_interval)`)。后者先由 `blk_integrity_csum_offset()`(`block/t10-pi.c:75(blk_integrity_csum_offset)`)把 `pi_offset` 之前的 opaque 元数据也算进 guard 并由 `blk_integrity_csum_finish()`(`block/t10-pi.c:60(blk_integrity_csum_finish)`)折叠 IP 校验和,然后若元数据 bvec 剩余长度足够就直接原地处理并跳过 `metadata_size - pi_offset`,否则(校验时)拷到栈上 `union pi_tuple`;最后重置 `interval_remaining`、`csum`,`seed++`。

### 4.4 `blk_verify_pi()`:guard/ref tag 比对

`block/t10-pi.c:165(blk_verify_pi)`

```c
static blk_status_t blk_verify_pi(struct blk_integrity_iter *iter,
				      struct t10_pi_tuple *pi, u16 guard)
{
	u32 seed = lower_32_bits(iter->seed);
	u32 ref = get_unaligned_be32(&pi->ref_tag);
	u16 app = get_unaligned_be16(&pi->app_tag);

	if (iter->bi->flags & BLK_INTEGRITY_REF_TAG) {
		if (app == APP_TAG_ESCAPE)		/* 0xffff: 应用层接管 */
			return BLK_STS_OK;
		if (ref != seed) {
			pr_err("%s: ref tag error at location %u (rcvd %u)\n", ...);
			return BLK_STS_PROTECTION;
		}
	} else if (app == APP_TAG_ESCAPE && ref == REF_TAG_ESCAPE) {
		return BLK_STS_OK;
	}
	if (guard != (u16)iter->csum) {
		pr_err("%s: guard tag error at sector %llu (rcvd %04x, want %04x)\n", ...);
		return BLK_STS_PROTECTION;
	}
	return BLK_STS_OK;
}
```

解释:app tag 为 `0xffff` 表示该元组由应用层接管、跳过校验;Type 1/2 设备先比对 ref tag,Type 3 设备只有 app/ref 都为 escape 时才跳过;guard 不匹配返回 `BLK_STS_PROTECTION`(块层状态表 `block/blk-core.c:165(PROTECTION)` 把它映射为 `-EILSEQ`),并在内核日志中打印设备名与扇区。`blk_verify_t10_pi()`/`blk_verify_ip_pi()`(`block/t10-pi.c:195(blk_verify_t10_pi)`、`block/t10-pi.c:203(blk_verify_ip_pi)`)只是按大端或本机字节序取出 guard;`blk_verify_ext_pi()`(`block/t10-pi.c:134(blk_verify_ext_pi)`)处理 64 位 guard 与 48 位 ref tag 的 ext PI 格式。生成侧对应的 `blk_set_pi()`/`blk_set_ext_pi()`(`block/t10-pi.c:234(blk_set_pi)`、`block/t10-pi.c:226(blk_set_ext_pi)`)把校验和、0 app tag、seed 写入元组。

### 4.5 `__bio_integrity_endio()`:推迟到进程上下文校验

`block/bio-integrity-auto.c:56(__bio_integrity_endio)`

```c
bool __bio_integrity_endio(struct bio *bio)
{
	struct bio_integrity_payload *bip = bio_integrity(bio);
	struct bio_integrity_data *bid =
		container_of(bip, struct bio_integrity_data, bip);

	if (bio_op(bio) == REQ_OP_READ && !bio->bi_status &&
	    (bip->bip_flags & BIP_CHECK_FLAGS)) {
		INIT_WORK(&bid->work, bio_integrity_verify_fn);
		queue_work(kintegrityd_wq, &bid->work);
		return false;
	}

	bio_integrity_finish(bid);
	return true;
}
```

解释:返回值告诉 `bio_endio()` 是否可以继续完成。校验工作由 `bio_integrity_verify_fn()`(`block/bio-integrity-auto.c:36(bio_integrity_verify_fn)`)执行:`bio->bi_status = bio_integrity_verify(bio, &bid->saved_bio_iter)`,然后 `bio_integrity_finish()`(`block/bio-integrity-auto.c:28(bio_integrity_finish)`)断开 bip、释放缓冲与 `bid_pool` 对象,再次 `bio_endio()`。设备删除时 `__del_gendisk()`(`block/genhd.c:697(__del_gendisk)`)调用 `blk_flush_integrity()`(`block/bio-integrity-auto.c:103(blk_flush_integrity)`)排空 workqueue。

### 4.6 `bio_integrity_map_user()`:把用户态 PI 挂到 bio

`block/bio-integrity.c:367(bio_integrity_map_user)`(节选)

```c
	copy = iov_iter_alignment(iter) &
			blk_lim_dma_alignment_and_pad(&q->limits);

	/* Reference-tag remapping must operate on a private copy of user PI. */
	if (bio_op(bio) == REQ_OP_WRITE &&
	    (q->limits.integrity.flags & BLK_INTEGRITY_REF_TAG))
		copy = true;
	/* ... iov_iter_extract_pages() 固定用户页 ... */
	nr_bvecs = bvec_from_pages(bvec, pages, nr_vecs, bytes, offset, &is_p2p);
	if (nr_bvecs > queue_max_integrity_segments(q))
		copy = true;
	if (is_p2p)
		bio->bi_opf |= REQ_NOMERGE;

	if (copy)
		ret = bio_integrity_copy_user(bio, bvec, nr_bvecs, bytes);
	else
		ret = bio_integrity_init_user(bio, bvec, nr_vecs, bytes);
```

解释:直接 pin 用户页建 bvec(`bio_integrity_init_user`,`block/bio-integrity.c:318(bio_integrity_init_user)`)是最快路径;但若地址未对齐、段数超限,或写请求的 ref tag 需要重映射(不能修改用户内存),则走 `bio_integrity_copy_user()`(`block/bio-integrity.c:261(bio_integrity_copy_user)`)分配 bounce buffer 并置 `BIP_COPY_USER`,读完成时由 `bio_integrity_unmap_user()`(`block/bio-integrity.c:201(bio_integrity_unmap_user)`)拷回并 `unpin`。外层 `bio_integrity_map_iter()`(`block/bio-integrity.c:469(bio_integrity_map_iter)`)从 `struct uio_meta`(`include/linux/uio.h:87(struct uio_meta)`)取出 `IO_INTEGRITY_CHK_*` 标志与 `app_tag`(`bio_uio_meta_to_bip`,`block/bio-integrity.c:455(bio_uio_meta_to_bip)`),用 `meta->seed` 设置 seed 并推进迭代器。调用者有三类:块设备直接 I/O(`__blkdev_direct_IO`/`__blkdev_direct_IO_async`,`block/fops.c:190(__blkdev_direct_IO)`、`block/fops.c:337(__blkdev_direct_IO_async)`)、io_uring 的 `io_prep_rw_pi()`(`io_uring/rw.c:218(io_prep_rw_pi)`)以及 NVMe ioctl 经 `blk_rq_integrity_map_user()`(`block/blk-integrity.c:123(blk_rq_integrity_map_user)`),后者由 `nvme_map_user_request()`(`drivers/nvme/host/ioctl.c:156(nvme_map_user_request)`)调用并在 `blk_rq_unmap_user()`(`block/blk-map.c:615(blk_rq_unmap_user)`)中解除映射。

### 4.7 `blk_validate_integrity_limits()`:能力合法性

`block/blk-settings.c:126(blk_validate_integrity_limits)`(节选)

```c
	if (bi->pi_offset + bi->pi_tuple_size > bi->metadata_size) {
		pr_warn("pi_offset (%u) + pi_tuple_size (%u) exceeds metadata_size (%u)\n", ...);
		return -EINVAL;
	}
	switch (bi->csum_type) {
	case BLK_INTEGRITY_CSUM_NONE:
		if (bi->pi_tuple_size) { pr_warn("pi_tuple_size must be 0 ..."); return -EINVAL; }
		break;
	case BLK_INTEGRITY_CSUM_CRC:
	case BLK_INTEGRITY_CSUM_IP:
		if (bi->pi_tuple_size != sizeof(struct t10_pi_tuple)) { ... return -EINVAL; }
		break;
	case BLK_INTEGRITY_CSUM_CRC64:
		if (bi->pi_tuple_size != sizeof(struct crc64_pi_tuple)) { ... return -EINVAL; }
		break;
	}
	if (!bi->interval_exp)
		bi->interval_exp = ilog2(lim->logical_block_size);
	/* ... 对齐与 max_sectors 收紧 ... */
```

解释:这段规则驱动了 `t10-pi.c` 中 `union pi_tuple` 可以安全在栈上分配的假设(`blk_validate_integrity_limits() guarantees pi_tuple_size matches the sizeof one of these two types`)。SCSI 的 `sd_dif_config_host()`(`drivers/scsi/sd_dif.c:27(sd_dif_config_host)`)与 NVMe 的 `nvme_init_integrity()`(`drivers/nvme/host/core.c:1852(nvme_init_integrity)`)是两个典型的填写者:前者根据 HBA 的 guard 类型选 IP 或 CRC、Type≠3 置 `REF_TAG`、`dif` 能力时置 `DEVICE_CAPABLE`;后者按 `pi_type`/`guard_type` 选择 16 位或 64 位 guard 并设置 `BLK_SPLIT_INTERVAL_CAPABLE`。

### 4.8 `queue_limits_stack_integrity()`:堆叠设备取交集

`block/blk-settings.c:980(queue_limits_stack_integrity)`(节选)

```c
	if (ti->flags & BLK_INTEGRITY_STACKED) {
		if (ti->metadata_size != bi->metadata_size)	goto incompatible;
		if (ti->interval_exp != bi->interval_exp)	goto incompatible;
		/* tag_size / csum_type / pi_tuple_size / REF_TAG 同理 ... */
		if ((ti->flags & BLK_SPLIT_INTERVAL_CAPABLE) &&
		    !(bi->flags & BLK_SPLIT_INTERVAL_CAPABLE))
			ti->flags &= ~BLK_SPLIT_INTERVAL_CAPABLE;
	} else {
		ti->flags = BLK_INTEGRITY_STACKED |
			    (bi->flags & (BLK_INTEGRITY_DEVICE_CAPABLE |
					  BLK_INTEGRITY_REF_TAG |
					  BLK_SPLIT_INTERVAL_CAPABLE));
		ti->csum_type = bi->csum_type;
		/* pi_tuple_size / metadata_size / pi_offset / interval_exp / tag_size ... */
	}
	return true;
incompatible:
	memset(ti, 0, sizeof(*ti));
	return false;
```

解释:第一个子设备直接复制,之后的子设备必须与之完全一致,否则整个堆叠设备的完整性能力被清零。与旧版不同,这里只复制三个标志位,`NOVERIFY/NOGENERATE` 不会从下层继承。

### 4.9 `blk_integrity_merge_rq()`:请求合并条件

`block/blk-integrity.c:140(blk_integrity_merge_rq)`

```c
	if (blk_integrity_rq(req) == 0 && blk_integrity_rq(next) == 0)
		return true;
	if (blk_integrity_rq(req) == 0 || blk_integrity_rq(next) == 0)
		return false;

	bip = bio_integrity(req->bio);
	bip_next = bio_integrity(next->bio);
	if (bip->bip_flags != bip_next->bip_flags)
		return false;
	if (bip->bip_flags & BIP_CHECK_APPTAG && bip->app_tag != bip_next->app_tag)
		return false;
	if (req->nr_integrity_segments + next->nr_integrity_segments >
	    q->limits.max_integrity_segments)
		return false;
	if (integrity_req_gap_back_merge(req, next->bio))
		return false;
	return true;
```

解释:驱动只根据 request 首 bio 的 bip 决定命令的保护参数(例如 SCSI 的 `scmd->prot_flags` 取自 `rq->bio`),其余 bio 的元数据段由 `blk_rq_map_integrity_sg()` 串进同一个 scatterlist,因此要求两个首 bio 的 `bip_flags` 完全相同(块层自动生成的 bio 与用户提供的 bio 不能混合),app tag 检查打开时值也要一致。`blk_integrity_merge_bio()`(`block/blk-integrity.c:170(blk_integrity_merge_bio)`)逻辑相同,只是段数用 `blk_rq_count_integrity_sg()` 现场计算。合并成功的 `ll_merge_requests_fn()` 把 `next->nr_integrity_segments` 累加到 `req`。

### 4.10 `__blk_reftag_remap()`:ref tag 双向改写

`block/t10-pi.c:509(__blk_reftag_remap)`

```c
	if (prep && bip->bip_flags & BIP_MAPPED_INTEGRITY) {
		*ref += bio->bi_iter.bi_size >> bi->interval_exp;
		return;
	}
	while (iter.bi_size && *intervals) {
		ptuple = blk_tuple_remap_begin(&tuple, bi, bip, &iter);
		if (prep)
			blk_reftag_remap_prepare(bi, ptuple, virt, *ref);
		else
			blk_reftag_remap_complete(bi, ptuple, virt, *ref);
		blk_tuple_remap_end(&tuple, ptuple, bi, bip, &iter);
		(*intervals)--;
		(*ref)++;
		virt++;
	}
	if (prep)
		bip->bip_flags |= BIP_MAPPED_INTEGRITY;
```

解释:`blk_tuple_remap_begin()`/`blk_tuple_remap_end()`(`block/t10-pi.c:399(blk_tuple_remap_begin)`、`block/t10-pi.c:421(blk_tuple_remap_end)`)负责跳过 `pi_offset`、在元组跨页时拷入/拷出栈缓冲。`blk_set_t10_map_ref()`(`block/t10-pi.c:483(blk_set_t10_map_ref)`)只在 `ref == virt` 时改写为物理值,`blk_set_t10_unmap_ref()`(`block/t10-pi.c:448(blk_set_t10_unmap_ref)`)只在 `ref == 物理值` 时改回虚拟值;ext PI 对应 `blk_set_ext_map_ref()`(`block/t10-pi.c:474(blk_set_ext_map_ref)`)。已映射过的 bio(例如重入队)只需推进 `ref`,不重复改写。

## 5. 配置与开关

| 项 | 位置 | 说明 |
| -- | ---- | ---- |
| `CONFIG_BLK_DEV_INTEGRITY` | `block/Kconfig:63`, `select CRC_T10DIF`、`CRC64` | 关闭后所有接口变成内联空桩,`blk_get_integrity()` 恒为 `NULL`;驱动仍可声明能力但 `blk_validate_integrity_limits()` 返回 `-EINVAL` |
| `/sys/block/<dev>/integrity/format` | `format_show()`,`block/blk-integrity.c:258(format_show)` | 显示 `blk_integrity_profile_name()` 给出的名字或 `none` |
| `/sys/block/<dev>/integrity/tag_size` | `tag_size_show()`,`block/blk-integrity.c:268(tag_size_show)` | 文件系统可用 app tag 字节数 |
| `/sys/block/<dev>/integrity/protection_interval_bytes` | `protection_interval_bytes_show()`,`block/blk-integrity.c:276(protection_interval_bytes_show)` | `1 << interval_exp` |
| `/sys/block/<dev>/integrity/read_verify` | `read_verify_store()`,`block/blk-integrity.c:286(read_verify_store)` | 写 0 置 `BLK_INTEGRITY_NOVERIFY`;经 `flag_store()`(`block/blk-integrity.c:226(flag_store)`)走 `queue_limits_start_update()/commit_update_frozen()` 路径,注意值与标志位相反 |
| `/sys/block/<dev>/integrity/write_generate` | `write_generate_store()`,`block/blk-integrity.c:299(write_generate_store)` | 写 0 置 `BLK_INTEGRITY_NOGENERATE` |
| `/sys/block/<dev>/integrity/device_is_integrity_capable` | `device_is_integrity_capable_show()`,`block/blk-integrity.c:312(device_is_integrity_capable_show)` | `BLK_INTEGRITY_DEVICE_CAPABLE` |
| `/sys/block/<dev>/queue/max_integrity_segments` | `block/blk-sysfs.c:617(QUEUE_LIM_RO_ENTRY)` | 元数据 SG 段上限 |
| `FS_IOC_GETLBMD_CAP` ioctl | `blk_get_meta_cap()`(`block/blk-integrity.c:58(blk_get_meta_cap)`);分发于 `blkdev_common_ioctl()`(`block/ioctl.c:648(blkdev_common_ioctl)`) | 向用户态导出 `struct logical_block_metadata_cap`:interval、元数据/PI 大小、偏移、guard 类型、ref tag 大小 |
| io_uring PI 属性 | `io_prep_rw_pi()`,`io_uring/rw.c:218(io_prep_rw_pi)` | `struct io_uring_attr_pi` 携带 `IO_INTEGRITY_CHK_GUARD/REFTAG/APPTAG`(`include/uapi/linux/fs.h:44(IO_INTEGRITY_CHK_GUARD)`)、`app_tag`、`seed` 与元数据缓冲 |
| `kintegrityd` workqueue | `blk_integrity_auto_init()`,`block/bio-integrity-auto.c:108(blk_integrity_auto_init)` | `WQ_MEM_RECLAIM | WQ_HIGHPRI | WQ_CPU_INTENSIVE | WQ_PERCPU`,并发 1 |
| `integrity_buf_pool` | `bio_integrity_initfn()`,`block/bio-integrity.c:566(bio_integrity_initfn)` | 每页 `BLK_INTEGRITY_MAX_SIZE`(2 MiB,`include/linux/blkdev.h:1807(BLK_INTEGRITY_MAX_SIZE)`)的页池,`BIO_POOL_SIZE` 个 |

属性组 `blk_integrity_attr_group`(`block/blk-integrity.c:339(blk_integrity_attr_group)`,名为 `integrity`)挂在 `disk_attr_groups`(`block/genhd.c:1255(disk_attr_groups)`)上,因此路径是 `/sys/block/<dev>/integrity/` 而非 `queue/` 之下。SCSI 另有 `/sys/class/scsi_disk/*/protection_type`/`protection_mode`(驱动私有,`drivers/scsi/sd.c`)。与 blk-crypto 的硬件内联加密互斥(见 3.1)。

## 6. 与其他模块的交互

- **bio 与 request**:`bio_uninit()`(`block/bio.c:180(bio_uninit)`)释放提交者自备的 bip(`bio_integrity_free`,`block/bio-integrity.c:125(bio_integrity_free)`);`__bio_clone()`(`block/bio.c:856(__bio_clone)`)调用 `bio_integrity_clone()`(`block/bio-integrity.c:546(bio_integrity_clone)`)共享 `bip_vec` 并只继承 `BIP_CLONE_FLAGS`;`__bio_advance()`(`block/bio.c:1678(__bio_advance)`)调用 `bio_integrity_advance()`(`block/bio-integrity.c:513(bio_integrity_advance)`)按比例推进元数据游标与 seed;`bio_split()`(`block/bio.c:1972(bio_split)`)与 `bio_trim()`(`block/bio.c:2025(bio_trim)`)对拆出的 bio 调用 `bio_integrity_trim()`(`block/bio-integrity.c:529(bio_integrity_trim)`)重算 `bi_size`;dm 的 `alloc_tio()`(`drivers/md/dm.c:613(alloc_tio)`)对裁剪过的克隆同样调用它。bio 的生命周期见 [02-block-bio.md](./02-block-bio.md),提交与完成路径见 [03-block-blk-mq.md](./03-block-blk-mq.md)。
- **limits 与合并**:`blk_stack_limits()`(`block/blk-settings.c:786(blk_stack_limits)`)对 `max_integrity_segments` 取 `min_not_zero`,完整性能力则由 `queue_limits_stack_integrity()` 处理;合并判定在 `blk-merge.c` 中与数据段同步进行,详见 [04-block-queue-limits.md](./04-block-queue-limits.md)。
- **passthrough 映射**:`blk_rq_unmap_user()`(`block/blk-map.c:615(blk_rq_unmap_user)`)负责解除用户 PI 的映射,`blk_rq_integrity_dma_map_iter_start()`/`blk_rq_integrity_dma_map_iter_next()`(`block/blk-mq-dma.c:343(blk_rq_integrity_dma_map_iter_start)`、`block/blk-mq-dma.c:380(blk_rq_integrity_dma_map_iter_next)`)为带 IOMMU 的驱动提供元数据的 DMA 迭代器,见 [04-block-queue-limits.md](./04-block-queue-limits.md)。
- **内联加密**:`blk_crypto_register()`(`block/blk-crypto-profile.c:433(blk_crypto_register)`)与 `queue_limits_commit_update_frozen()`(`block/blk-settings.c:590(queue_limits_commit_update_frozen)`)双向拒绝二者并存,`__bio_integrity_action()` 与 `bio_integrity_alloc()`(`block/bio-integrity.c:154(bio_integrity_alloc)`)对带 crypt ctx 的 bio 直接报警/返回 `-EOPNOTSUPP`;fallback 也不支持同时使用,见 [10-block-crypto.md](./10-block-crypto.md)。
- **文件系统**:iomap 在 `IOMAP_F_INTEGRITY` 置位时为读 bio 调用 `fs_bio_integrity_alloc()`(`block/bio-integrity-fs.c:17(fs_bio_integrity_alloc)`,如 `iomap_bio_submit_read_endio`(`fs/iomap/bio.c:81(iomap_bio_submit_read_endio)`)),同步读在 `iomap_bio_read_folio_range_sync()`(`fs/iomap/bio.c:167(iomap_bio_read_folio_range_sync)`)中提交后立即 `fs_bio_integrity_verify()`(`block/bio-integrity-fs.c:55(fs_bio_integrity_verify)`)并 `fs_bio_integrity_free()`(`block/bio-integrity-fs.c:35(fs_bio_integrity_free)`);回写由 `iomap_ioend_writeback_submit()`(`fs/iomap/ioend.c:137(iomap_ioend_writeback_submit)`)和 xfs 的 `xfs_zoned_writeback_submit()`(`fs/xfs/xfs_aops.c:482(xfs_zoned_writeback_submit)`)调用 `fs_bio_integrity_generate()`(`block/bio-integrity-fs.c:47(fs_bio_integrity_generate)`)。文件系统通过 `fs_bio_integrity_alloc()` 的返回值拿到动作位,再决定是否生成;因为 bip 没有 `BIP_BLOCK_INTEGRITY`,块层完成路径不会插手。ext4 的使用方式见 [../fs/06-fs-ext4.md](../fs/06-fs-ext4.md);xfs 在 `xfs_bmbt_to_iomap()` 中根据 `bdev_has_integrity_csum()` 设置 `IOMAP_F_INTEGRITY`(本系列暂无 xfs 文档)。
- **驱动**:SCSI `sd_setup_protect_cmnd()`(`drivers/scsi/sd.c:922(sd_setup_protect_cmnd)`)把 `BIP_IP_CHECKSUM`/`BIP_CHECK_GUARD`/`BIP_CHECK_REFTAG`/`BIP_DISK_NOCHECK` 翻译成 `scmd->prot_flags`;NVMe 在 `nvme_init_integrity()` 中声明能力,并读取 `bio_integrity(req->bio)->app_tag` 填命令。它们都是 PI 的最终消费者或生产者。
- **总览**:[00-block-overview.md](./00-block-overview.md)。

## 7. 参考资料

- `Documentation/block/data-integrity.rst`:DIF/DIX 背景、块层完整性 API、sysfs 开关(本文写作时已确认存在)。
- `Documentation/block/inline-encryption.rst`:说明为何内联加密与完整性暂不支持同时使用。
- 相关文档:[00-block-overview.md](./00-block-overview.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[10-block-crypto.md](./10-block-crypto.md)、[../fs/06-fs-ext4.md](../fs/06-fs-ext4.md)。
