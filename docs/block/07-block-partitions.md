# 07 分区:分区表解析、分区对象与 BLKPG/ioctl

> **对应源码**:`block/partitions/core.c`、`block/partitions/check.h`、`block/partitions/msdos.c`、`block/partitions/efi.c`、`block/partitions/efi.h`、`block/partitions/cmdline.c`、`block/partitions/ldm.c`、`block/partitions/Kconfig`、`block/genhd.c`、`block/bdev.c`、`block/ioctl.c`、`block/early-lookup.c`、`include/linux/blkdev.h`、`include/linux/blk_types.h`、`include/linux/msdos_partition.h`、`include/uapi/linux/blkpg.h`
> **内核版本**:v7.3.9

## 1. 概述

一块物理磁盘上通常有分区表(MBR/GPT 等描述"第几个分区从哪个扇区开始、多长"),分区子系统的任务就是在**盘注册时读出这张表**,把每个分区实现为一个独立的 `struct block_device`,挂到 `gendisk->part_tbl` 中,并通过 sysfs/uevent 暴露给用户态(`/dev/sda1`、`PARTUUID=`)。

在内核中的位置:`block/partitions/` 目录是"表格式解析器"集合,`core.c` 是与格式无关的骨架(遍历解析器、创建/删除分区对象、sysfs 属性);扫描入口在 `block/genhd.c`(`add_disk()` 的末尾)与 `block/bdev.c`(打开整盘时);运行时增删改分区走 `block/ioctl.c` 的 `BLKPG`;启动早期 `root=` 的解析在 `block/early-lookup.c`。

核心调用链:`device_add_disk` → `disk_scan_partitions` → `bdev_open` → `blkdev_get_whole` → `bdev_disk_changed` → `blk_add_partitions` → `check_partition`(依次尝试 `check_part[]` 中的解析器)→ `blk_add_partition` → `add_partition`。每个解析器只负责把结果填进中间结构 `parsed_partitions`,不直接创建设备,因此所有格式共享同一套"创建分区设备"的代码。

## 2. 关键数据结构

### 2.1 分区就是 `struct block_device`

分区和整盘在内核里是同一种对象,靠分区号区分(`include/linux/blk_types.h:41(struct block_device)`):

| 字段 | 含义 |
| ---- | ---- |
| `bd_start_sect` | 分区起始扇区(512 字节单位),相对整盘;part0 恒为 0 |
| `bd_nr_sectors` | 分区长度(扇区),同时写入 bdev inode 的 `i_size` |
| `bd_disk` | 所属 `gendisk`;`bdev_whole()` 即 `bd_disk->part0` |
| `__bd_flags` | 低 8 位 `BD_PARTNO` 是分区号("assign-once"),高位是 `BD_READ_ONLY` 等标志 |
| `bd_meta_info` | 指向 `struct partition_meta_info`,可为 NULL |
| `bd_openers` / `bd_device` | 打开计数;内嵌的 `struct device` 用于 sysfs/uevent |

辅助函数:`bdev_partno()`(`include/linux/blkdev.h:803`)、`bdev_is_partition()`(`include/linux/blkdev.h:1223`,`partno != 0`)、`get_start_sect()`(`include/linux/blkdev.h:841`)、`bdev_nr_sectors()`(`include/linux/blkdev.h:846`)。`get_capacity(disk)` 就是 `disk->part0` 的 `bd_nr_sectors`(`include/linux/blkdev.h:856`)。

`struct partition_meta_info`(`include/linux/blkdev.h:68`)只有两个字符串数组:`uuid[PARTITION_META_INFO_UUIDLTH]`(37 字节,兼容 36 字符的 GPT UUID 与 11 字符的 MBR UUID)和 `volname[PARTITION_META_INFO_VOLNAMELTH]`(64 字节)。它们分别对应 uevent 变量 `PARTUUID=`/`PARTNAME=` 与 `root=PARTUUID=`/`PARTLABEL=`。

### 2.2 `gendisk` 中与分区相关的字段(`include/linux/blkdev.h:144(struct gendisk)`)

| 字段 | 含义 |
| ---- | ---- |
| `part_tbl` | `struct xarray`,索引 = 分区号;索引 0 是 `part0`(`__alloc_disk_node` 在 `block/genhd.c:1480` 插入) |
| `part0` | 整盘自身的 `block_device`,`disk_to_dev()` 即其 `bd_device` |
| `major` / `first_minor` / `minors` | 连续设备号区间;`partno < minors` 的分区用 `MKDEV(major, first_minor + partno)`,其余从 `BLOCK_EXT_MAJOR` 动态分配(`blk_alloc_ext_minor`,`block/genhd.c:327`) |
| `flags` | `GENHD_FL_NO_PART`(不支持分区,`add_partition` 与 `bdev_add_partition` 都拒绝)、`GENHD_FL_HIDDEN`、`GENHD_FL_REMOVABLE`(`include/linux/blkdev.h:89`) |
| `state` | 位图:`GD_NEED_PART_SCAN`(打开时需要重扫)、`GD_NATIVE_CAPACITY`(已调用过解锁原生容量)、`GD_SUPPRESS_PART_SCAN`(`include/linux/blkdev.h:169`) |
| `open_mutex` | 保护分区表修改(`add_partition`/`drop_partition`/`bdev_*_partition` 都要求持有) |
| `open_partitions` | 已打开的分区数,非零时拒绝重扫(`-EBUSY`) |

`disk_has_partscan()`(`include/linux/blkdev.h:259`)= 未设 `NO_PART`/`HIDDEN` 且未设 `GD_SUPPRESS_PART_SCAN`。单个盘最多 `DISK_MAX_PARTS`= 256 个分区(`include/linux/blkdev.h:58`),分区号用 `u8` 保存。

整盘、分区与设备模型的关系:

```text
struct gendisk "sda"                      struct block_device (part0, partno=0)
  major/first_minor/minors ──┐               bd_start_sect = 0, bd_nr_sectors = 容量
  part_tbl (xarray) ────────┼─[0]────────►  bd_disk ──► gendisk
    │                       │               bd_device  ◄── /sys/block/sda (disk_type)
    │                       ├─[1]──► block_device (partno=1, bd_start_sect=2048 ...)
    │                       │          bd_meta_info = { uuid, volname }
    │                       │          bd_device.parent = &part0->bd_device ◄── /sys/block/sda/sda1 (part_type)
    │                       └─[2]──► block_device (partno=2 ...)
  open_mutex / open_partitions
```

`part0` 既是整盘对象也是 gendisk 的引用计数载体(分区 `get_device(disk_to_dev(disk))` 持有它);分区的 `bd_device` 以整盘 `bd_device` 为 parent,所以 sysfs 路径天然是 `/sys/block/sda/sda1`。

### 2.3 解析中间态 `struct parsed_partitions`(`block/partitions/check.h:11`)

- `parts[]`:按分区号索引的数组(`allocate_partitions`,`block/partitions/core.c:93`,共 `DISK_MAX_PARTS` 项),每项含 `from`、`size`(扇区)、`flags`(`ADDPART_FLAG_*`,`block/blk.h:645`)、`has_info`、`info`(`partition_meta_info`)。
- `next`:下一个可用分区号(MSDOS 逻辑分区从 5 开始编号靠它推进)。
- `limit`:`parts[]` 长度;`access_beyond_eod`:解析器曾试图读超过磁盘容量的扇区。
- `pp_buf`:`seq_buf`,收集 " sda1 sda2 < sda5 >" 这样的日志行,识别成功后一次性 `printk`。
- `read_part_sector()`(`block/partitions/core.c:714`)通过 part0 的页缓存读取第 n 个 512 字节扇区,返回 folio 内指针,调用者用 `put_dev_sector()` 释放;越界读置 `access_beyond_eod` 并返回 NULL。

### 2.4 盘上结构

- MBR 分区表项 `struct msdos_partition`(`include/linux/msdos_partition.h:7`),16 字节:CHS 起止、`sys_ind`(类型)、`start_sect`、`nr_sects`;位于 LBA0 偏移 0x1be,共 4 项;偏移 0x1b8 是 32 位磁盘签名,偏移 510 是 `0x55AA`。类型常量见 `enum msdos_sys_ind`(`include/linux/msdos_partition.h:20`)。
- GPT 头 `gpt_header`(`block/partitions/efi.h:55`)、分区项 `gpt_entry`(`block/partitions/efi.h:84`,含 `partition_type_guid`、`unique_partition_guid`、`starting_lba`、`ending_lba`、UTF-16 `partition_name[36]`)、保护性 MBR `legacy_mbr`(`block/partitions/efi.h:107`)。

### 2.5 用户态接口结构

`struct blkpg_ioctl_arg`(`include/uapi/linux/blkpg.h:11`,`op`/`flags`/`datalen`/`data`)与 `struct blkpg_partition`(`include/uapi/linux/blkpg.h:28`,`start`/`length` 单位为字节,`pno` 为分区号;`devname`/`volname` 未使用)。

## 3. 核心流程

### 3.1 从 `add_disk` 到重扫分区

```mermaid
flowchart TD
    A["device_add_disk<br/>genhd.c:627"] --> B["add_disk_final<br/>genhd.c:405"]
    B -->|"get_capacity != 0"| C["disk_scan_partitions<br/>genhd.c:363"]
    C -->|"set GD_NEED_PART_SCAN;<br/>bdev_file_open_by_dev(part0)"| D["bdev_open / blkdev_get_whole<br/>bdev.c:971 / :769"]
    D -->|"test_bit(GD_NEED_PART_SCAN)"| E["bdev_disk_changed<br/>core.c:644"]
    E -->|"bdev_unhash + drop_partition 旧分区"| F["blk_add_partitions<br/>core.c:583"]
    F --> G["check_partition<br/>core.c:119"]
    G -->|"依次调用 check_part[i]"| H["efi_partition / msdos_partition / ...<br/>put_partition 填 state->parts"]
    H --> I["blk_add_partition<br/>core.c:531"]
    I --> J["add_partition<br/>core.c:295"]
    J --> K["bdev_alloc + xa_insert + bdev_add<br/>KOBJ_ADD uevent"]
```

1. **注册阶段** `__add_disk`(`block/genhd.c:427`):zoned 队列强制 `GENHD_FL_NO_PART`(`block/genhd.c:454`);驱动给了 `major` 就必须给 `minors`(上限 `DISK_MAX_PARTS`),否则整体从 `BLOCK_EXT_MAJOR` 动态分配(`block/genhd.c:464`)。`add_disk_final`(`block/genhd.c:405`)先 `bdev_add(part0)` 把整盘 inode 挂入哈希,容量非零则 `disk_scan_partitions(disk, BLK_OPEN_READ)`,最后才解除 uevent 抑制并对整盘与所有分区发 `KOBJ_ADD`——保证 udev 看到盘时分区已就位。
2. **`disk_scan_partitions`**(`block/genhd.c:363`):`open_partitions` 非零返回 `-EBUSY`;非独占模式先 `bd_prepare_to_claim()` 与其他独占打开者/扫描者串行化;置 `GD_NEED_PART_SCAN`,以 `mode & ~BLK_OPEN_EXCL` 打开整盘,完成后清位并 `bd_abort_claiming()`。它只是一个"触发器",真正的工作在打开路径里。
3. **打开路径** `bdev_open`(`block/bdev.c:971`)持有 `disk->open_mutex`,整盘走 `blkdev_get_whole`(`block/bdev.c:769`):调用驱动 `->open`,`bd_openers++`,若 `GD_NEED_PART_SCAN` 仍置位则调用 `bdev_disk_changed(disk, false)`;只有带 `BLK_OPEN_STRICT_SCAN`(BLKRRPART)时扫描错误才向上传递。介质不存在(`-ENOMEDIUM`)且待扫描时也会触发一次 `invalidate=true` 的重扫(`block/bdev.c:778`)。
4. **`bdev_disk_changed`**(`block/partitions/core.c:644`):`open_partitions` 非零返回 `-EBUSY`;`sync_blockdev` + `invalidate_bdev(part0)`;遍历 `part_tbl` 从 1 起,对每个旧分区 `bdev_unhash`(从 inode 哈希摘除,新的查找立即失败)→ `invalidate_bdev` → `drop_partition`;清 `GD_NEED_PART_SCAN`;`invalidate` 时把容量置 0(可移动介质换盘场景);容量非零则 `blk_add_partitions`,返回 `-EAGAIN` 表示解锁原生容量后需再来一轮(`goto rescan`)。
5. **`blk_add_partitions`**(`block/partitions/core.c:583`):`disk_has_partscan()` 为假直接返回;`check_partition` 返回 `-ENOSPC`(表在 EOD 之外)时尝试 `disk_unlock_native_capacity` 并返回 `-EAGAIN`;zoned 盘忽略分区表;`state->access_beyond_eod` 时同样尝试解锁;向整盘发 `KOBJ_CHANGE`;最后对 `parts[1..limit)` 逐个 `blk_add_partition`。
6. **`blk_add_partition`**(`block/partitions/core.c:531`):`size==0` 跳过;起点超过 EOD → 警告并尝试解锁原生容量;终点超过 EOD → 警告并把长度截断到盘尾(源码注释:相机固件写坏的表也不能产生非法设备);`add_partition` 失败仅打印(除非 `-ENXIO`);`ADDPART_FLAG_RAID` 交给 `md_autodetect_dev()`。
7. **`disk_unlock_native_capacity`**(`block/partitions/core.c:518`):`GD_NATIVE_CAPACITY` 位保证只调用一次 `fops->unlock_native_capacity`(`include/linux/blkdev.h:1584`,如 `sd_unlock_native_capacity` 把 HPA 解锁、容量变大),之后重扫即可容纳原来"越界"的分区。

`bdev_disk_changed` 中"先清空再重建"的核心段:

```c
rescan:
	if (disk->open_partitions)
		return -EBUSY;
	sync_blockdev(disk->part0);
	invalidate_bdev(disk->part0);

	xa_for_each_start(&disk->part_tbl, idx, part, 1) {
		/* 先从 inode 哈希摘除:即使旧打开者还拿着引用,新的查找也立即失败 */
		bdev_unhash(part);
		WARN_ON_ONCE(atomic_read(&part->bd_openers));
		invalidate_bdev(part);
		drop_partition(part);
	}
	clear_bit(GD_NEED_PART_SCAN, &disk->state);
	/* invalidate 时按历史兼容规则 set_capacity(disk, 0) */
	if (get_capacity(disk)) {
		ret = blk_add_partitions(disk);
		if (ret == -EAGAIN)
			goto rescan;
	}
```

解释:重扫总是删除全部分区再按新表重建,因此分区号对应的 `block_device` 对象会被替换——用户态 `BLKRRPART` 之后必须重新打开分区设备。`-EAGAIN` 只在解锁原生容量后出现,此时容量已变,直接再来一轮。

### 3.2 `check_partition` 与 `check_part[]`(`block/partitions/core.c:17`)

解析器按固定顺序尝试,**第一个返回 >0 的即被采用**,后面的不再执行;返回 <0 表示读盘 I/O 错误,被记到 `err` 后继续尝试下一个(这样 ADFS 解析器读 0xdc0 处失败不影响 MSDOS 识别)。本版本没有"多个格式同时命中则 WARN"的逻辑——顺序表本身就是消歧规则(例如 GPT 必须排在 MSDOS 之前,否则保护性 MBR 会被当成普通 MBR)。

| 序 | 函数 | Kconfig | 说明 |
| -- | ---- | ------- | ---- |
| 1–3 | `adfspart_check_ICS` / `_POWERTEC` / `_EESOX` | `ACORN_PARTITION_ICS` / `_POWERTEC` / `_EESOX` | 表在 LBA0 且 0xdc0 有 ADFS 引导块 |
| 4–5 | `adfspart_check_CUMANA` / `_ADFS` | `ACORN_PARTITION_CUMANA` / `_ADFS` | 仅 0xdc0 处有信息,可能残留 PC 表,故排在 msdos 前 |
| 6 | `cmdline_partition` | `CMDLINE_PARTITION` | 内核命令行,优先于 OF |
| 7 | `of_partition` | `OF_PARTITION` | 设备树 |
| 8 | `efi_partition` | `EFI_PARTITION` | GPT,**必须先于 msdos** |
| 9 | `sgi_partition` | `SGI_PARTITION` | |
| 10 | `ldm_partition` | `LDM_PARTITION` | Windows 动态磁盘,**必须先于 msdos** |
| 11 | `msdos_partition` | `MSDOS_PARTITION` | MBR;内部再转调 `aix_partition` 及 BSD/Solaris/UnixWare/Minix 子解析 |
| 12–19 | `osf_partition`、`sun_partition`、`amiga_partition`、`atari_partition`、`mac_partition`、`ultrix_partition`、`ibm_partition`、`karma_partition`、`sysv68_partition` | 同名 `*_PARTITION` | |

每个解析器的契约:`-1` 读盘失败、`0` 不是本格式、`1` 识别成功;成功前用 `put_partition()`(`block/partitions/check.h:38`)填 `parts[n].from/size` 并把名字追加到 `pp_buf`。

### 3.3 MSDOS(MBR)解析流程(`block/partitions/msdos.c:560(msdos_partition)`)

1. 读 LBA0;先检查 AIX 魔数(`aix_magic_present`,`block/partitions/msdos.c:72`,EBCDIC "IBMA" 且有 `_LVM` 记录)→ 转调 `aix_partition`。
2. 检查 `0x55AA`(`msdos_magic_present`,`block/partitions/msdos.c:62`);再检查 4 个表项的 `boot_ind` 必须为 0 或 0x80,否则视为 FAT 引导扇区而非分区表(第 1 项且是合法 FAT 则返回 1 以阻止后续解析器误判)。
3. 若任一表项类型为 `0xEE`(GPT 保护性 MBR)则返回 0,把盘让给 `efi_partition`。
4. 读 32 位磁盘签名;`state->next = 5`,第一遍处理 4 个主分区槽:普通分区 `put_partition(slot, ...)` + `set_info()`;扩展分区(类型 5/0x0f/0x85,`is_extended_partition`,`block/partitions/msdos.c:51`)本身只登记 2 个逻辑扇区(防止对它 mkfs),然后进入 `parse_extended`。
5. 第二遍按 `subtypes[]`(`block/partitions/msdos.c:549`)对 FreeBSD/NetBSD/OpenBSD/Minix/UnixWare/Solaris x86 类型的主分区调用对应子解析器,读其内部的 disklabel/VTOC 生成更多分区。

`parse_extended`(`block/partitions/msdos.c:130`)沿 EBR(Extended Boot Record,扩展分区引导记录)链表走:每个 EBR 第 1 项是数据分区(起点相对当前 EBR),第 2 项指向下一个 EBR(起点相对扩展分区开头)。代码先处理数据项(第 3/4 项做范围校验以过滤垃圾),用 `state->next` 依次编号(5、6、7…),`loopct` 限制连续 100 个无数据链接后放弃。

### 3.4 EFI(GPT)解析流程(`block/partitions/efi.c:713(efi_partition)`)

`find_valid_gpt`(`block/partitions/efi.c:581`)→ 主 GPT(`is_gpt_valid` LBA1)→ 备 GPT(主头中的 `alternate_lba`)→ 优先用主表;主表坏则用备表并打印 "Primary GPT is invalid, using alternate GPT."。内核**不回写修复**损坏的表,只告警。`gpt` 内核参数(`force_gpt`,`block/partitions/efi.c:97`)可跳过保护性 MBR 检查并强制尝试盘尾的备 GPT 与 `fops->alternative_gpt_sector`(Android/MMC 场景)。

## 4. 关键代码走读

### 4.1 `block/partitions/core.c:119(check_partition)`

```c
	state->disk = hd;
	strscpy(state->name, hd->disk_name);
	seq_buf_printf(&state->pp_buf, " %s:", state->name);
	if (isdigit(state->name[strlen(state->name)-1]))
		sprintf(state->name, "p");
	/* ... */
	i = res = err = 0;
	while (!res && check_part[i]) {
		memset(state->parts, 0, state->limit * sizeof(state->parts[0]));
		res = check_part[i++](state);
		if (res < 0) {
			/* We have hit an I/O error which we don't report now.
			 * But record it, and let the others do their job. */
			err = res;
			res = 0;
		}
	}
	if (res > 0) {
		printk(KERN_INFO "%s", seq_buf_str(&state->pp_buf));
		kfree(state->pp_buf.buffer);
		return state;
	}
	/* ... 未识别:access_beyond_eod ? -ENOSPC : err;并打印 unable to read */
```

解释:盘名末位是数字(`mmcblk0`)时分区名要加 `p`(`mmcblk0p1`),这个规则后面 `add_partition` 用 `dev_set_name` 时再实现一次。每轮前清空 `parts[]`,避免上一个失败解析器留下的残留。识别成功后 `pp_buf` 里的 " sda: sda1 sda2 < sda5 sda6 >" 一行被 `printk`,这就是 dmesg 里熟悉的输出。

### 4.2 `block/partitions/core.c:295(add_partition)`

```c
	if (partno >= DISK_MAX_PARTS)
		return ERR_PTR(-EINVAL);
	/* zoned 设备拒绝分区 */
	if (bdev_is_zoned(disk->part0)) { /* pr_warn ... */ return ERR_PTR(-ENXIO); }
	if (xa_load(&disk->part_tbl, partno))
		return ERR_PTR(-EBUSY);
	get_device(disk_to_dev(disk));           /* 分区持有整盘的引用 */
	bdev = bdev_alloc(disk, partno);          /* block/bdev.c:501, partno 写入 BD_PARTNO */
	bdev->bd_start_sect = start;
	bdev_set_nr_sectors(bdev, len);           /* block/bdev.c:532, 同步 i_size */
	/* 命名:盘名以数字结尾则 "%sp%d",否则 "%s%d";type = &part_type, parent = 整盘 device */
	if (bdev_partno(bdev) < disk->minors)     /* 连续 minor 区间内 */
		devt = MKDEV(disk->major, disk->first_minor + bdev_partno(bdev));
	else { err = blk_alloc_ext_minor(); devt = MKDEV(BLOCK_EXT_MAJOR, err); }
	if (info)
		bdev->bd_meta_info = kmemdup(info, sizeof(*info), GFP_KERNEL);
	dev_set_uevent_suppress(pdev, 1);
	err = device_add(pdev);
	bdev->bd_holder_dir = kobject_create_and_add("holders", &pdev->kobj);
	/* ADDPART_FLAG_WHOLEDISK -> whole_disk 属性;ADDPART_FLAG_READONLY -> BD_READ_ONLY */
	err = xa_insert(&disk->part_tbl, partno, bdev, GFP_KERNEL);
	bdev_add(bdev, devt);                     /* block/bdev.c:540, 插入 inode 哈希,可被查找 */
	if (!dev_get_uevent_suppress(ddev))
		kobject_uevent(&pdev->kobj, KOBJ_ADD);
```

解释:`add_partition` 必须在 `open_mutex` 保护下调用。顺序很讲究——先 `device_add` 但抑制 uevent,建好 `holders/` 目录后再把 bdev 插入 `part_tbl` 与 inode 哈希,最后才发 `KOBJ_ADD`,这样 udev 收到事件时 `/sys/.../holders` 与 `/dev/sdaN` 都已可用。分区号 ≥ `disk->minors` 时改用扩展主设备号,这就是为什么超过 15 个分区的盘在 `/proc/partitions` 里显示 `259:x` 之类的 major。`part_release`(`block/partitions/core.c:248`)在设备模型释放时 `put_disk` + `bdev_drop`。

### 4.3 `block/partitions/msdos.c:560(msdos_partition)`:第一遍主/扩展分区(第 641–673 行)

```c
	state->next = 5;
	for (slot = 1 ; slot <= 4 ; slot++, p++) {
		sector_t start = start_sect(p)*sector_size;
		sector_t size = nr_sects(p)*sector_size;
		if (!size)
			continue;
		if (is_extended_partition(p)) {
			/* 扩展分区本身只占 2 个逻辑扇区,防止对其 mkfs/mkswap */
			sector_t n = 2;
			n = min(size, max(sector_size, n));
			put_partition(state, slot, start, n);
			seq_buf_puts(&state->pp_buf, " <");
			parse_extended(state, start, size, disksig);
			seq_buf_puts(&state->pp_buf, " >");
			continue;
		}
		put_partition(state, slot, start, size);
		set_info(state, slot, disksig);
		if (p->sys_ind == LINUX_RAID_PARTITION)
			state->parts[slot].flags = ADDPART_FLAG_RAID;
		/* DM6_PARTITION -> "[DM]", EZD_PARTITION -> "[EZD]" 仅日志 */
	}
```

解释:`start_sect()`/`nr_sects()` 用 `get_unaligned_le32` 读取,因为表项偏移是 2 mod 4。`sector_size` 是逻辑块大小/512,所有值换算为 512 字节扇区。`set_info`(`block/partitions/msdos.c:108`)把 uuid 写成 `"%08x-%02x"`(磁盘签名-槽号),这就是 `root=PARTUUID=12345678-01` 的来源。逻辑分区的 `set_info` 在 `parse_extended` 中以同样规则生成,但编号是 `state->next`(≥5)。

`block/partitions/msdos.c:130(parse_extended)` 沿 EBR 链表前进的主循环:

```c
	this_sector = first_sector;  this_size = first_size;
	while (1) {
		if (++loopct > 100) return;            /* 连续 100 个无数据链接则放弃 */
		if (state->next == state->limit) return;
		data = read_part_sector(state, this_sector, &sect);
		if (!data) return;
		if (!msdos_magic_present(data + 510)) goto done;
		p = (struct msdos_partition *) (data + 0x1be);
		/* 第一遍:处理数据分区 */
		for (i = 0; i < 4; i++, p++) {
			if (!nr_sects(p) || is_extended_partition(p)) continue;
			offs = start_sect(p)*sector_size;  size = nr_sects(p)*sector_size;
			next = this_sector + offs;        /* 数据分区起点相对当前 EBR */
			if (i >= 2) { /* 第 3/4 项常是垃圾,做范围校验 */ /* ... */ }
			put_partition(state, state->next, next, size);
			set_info(state, state->next, disksig);
			if (p->sys_ind == LINUX_RAID_PARTITION)
				state->parts[state->next].flags = ADDPART_FLAG_RAID;
			loopct = 0;
			if (++state->next == state->limit) goto done;
		}
		/* 第二遍:找第一个扩展类型的项作为下一条链接 */
		p -= 4;
		for (i = 0; i < 4; i++, p++)
			if (nr_sects(p) && is_extended_partition(p)) break;
		if (i == 4) goto done;
		this_sector = first_sector + start_sect(p) * sector_size; /* 相对扩展分区开头 */
		this_size = nr_sects(p) * sector_size;
		put_dev_sector(sect);
	}
```

解释:两种偏移基准不同——数据分区的 `start_sect` 相对**当前 EBR 所在扇区**,链接项的 `start_sect` 相对**扩展分区首扇区**,这是 MBR 扩展分区最容易出错的地方。`loopct` 在每找到一个数据分区时清零,因此它限制的是"连续空链接"而不是逻辑分区总数;`state->next` 单调递增,所以逻辑分区编号连续且不受 EBR 链表顺序之外的因素影响。

### 4.4 `block/partitions/efi.c:581(find_valid_gpt)`:选择主/备表(第 615–657 行)

```c
	good_pgpt = is_gpt_valid(state, GPT_PRIMARY_PARTITION_TABLE_LBA, &pgpt, &pptes);
        if (good_pgpt)
		good_agpt = is_gpt_valid(state, le64_to_cpu(pgpt->alternate_lba), &agpt, &aptes);
        if (!good_agpt && force_gpt)
                good_agpt = is_gpt_valid(state, lastlba, &agpt, &aptes);
        if (!good_agpt && force_gpt && fops->alternative_gpt_sector) {
		/* fops->alternative_gpt_sector(disk, &agpt_sector) 后再试一次 */
        }
        if (!good_pgpt && !good_agpt)
                goto fail;
        compare_gpts(pgpt, agpt, lastlba);     /* 不一致只 pr_warn,不改写磁盘 */
        if (good_pgpt) { *gpt = pgpt; *ptes = pptes; /* ... */ return 1; }
        else if (good_agpt) { *gpt = agpt; *ptes = aptes;
		pr_warn("Primary GPT is invalid, using alternate GPT.\n"); return 1; }
```

解释:只有在没有 `gpt` 参数时才先要求 `is_pmbr_valid`(`block/partitions/efi.c:172`)通过——LBA0 签名 0xAA55 且存在类型 0xEE、`starting_lba == 1` 的保护性项;其他非零类型则判定为 hybrid MBR(`GPT_MBR_HYBRID`),同样放行。`is_gpt_valid`(`block/partitions/efi.c:334`)依次校验:签名 "EFI PART"、`header_size` 在 `[sizeof(gpt_header), 逻辑块大小]`、头部 CRC32(计算时把 `header_crc32` 字段清零,`efi_crc32` 用 `crc32(~0)^~0`)、`my_lba == lba`、`first/last_usable_lba` 不超过 `last_lba()`、`sizeof_partition_entry == sizeof(gpt_entry)`、表大小不超过 `KMALLOC_MAX_SIZE`、最后用 `alloc_read_gpt_entries` 读出条目数组并校验其 CRC32。`read_lba`(`block/partitions/efi.c:234`)按 512 字节逐个 `read_part_sector` 拼出任意长度缓冲。

`block/partitions/efi.c:334(is_gpt_valid)` 的头部与条目数组校验段(第 371–438 行,省略号处为 `pr_debug`):

```c
	/* Check the GUID Partition Table header CRC */
	origcrc = le32_to_cpu((*gpt)->header_crc32);
	(*gpt)->header_crc32 = 0;
	crc = efi_crc32((const unsigned char *) (*gpt), le32_to_cpu((*gpt)->header_size));
	if (crc != origcrc) { pr_debug("... CRC is wrong\n"); goto fail; }
	(*gpt)->header_crc32 = cpu_to_le32(origcrc);
	/* my_lba 必须等于读取时使用的 lba,防止把备份头错当主头 */
	if (le64_to_cpu((*gpt)->my_lba) != lba) goto fail;
	/* first_usable_lba / last_usable_lba 必须落在盘内且前者 <= 后者 */
	lastlba = last_lba(state->disk);
	if (le64_to_cpu((*gpt)->first_usable_lba) > lastlba) goto fail;
	if (le64_to_cpu((*gpt)->last_usable_lba)  > lastlba) goto fail;
	if (le64_to_cpu((*gpt)->last_usable_lba)  < le64_to_cpu((*gpt)->first_usable_lba)) goto fail;
	/* sizeof_partition_entry 必须等于 sizeof(gpt_entry)(128) */
	if (le32_to_cpu((*gpt)->sizeof_partition_entry) != sizeof(gpt_entry)) goto fail;
	pt_size = (u64)le32_to_cpu((*gpt)->num_partition_entries) * le32_to_cpu((*gpt)->sizeof_partition_entry);
	if (pt_size > KMALLOC_MAX_SIZE) goto fail;
	if (!(*ptes = alloc_read_gpt_entries(state, *gpt))) goto fail;
	crc = efi_crc32((const unsigned char *) (*ptes), pt_size);
	if (crc != le32_to_cpu((*gpt)->partition_entry_array_crc32)) goto fail_ptes;
	return 1;
```

解释:CRC 覆盖的是 `header_size` 字节而非整个扇区(UEFI 规范规定头之后的空间保留为 0,但校验长度以 `header_size` 为准),计算前必须把 `header_crc32` 字段本身清零再恢复。条目数组的大小来自头部的两个 32 位字段,乘积先用 `u64` 算再和 `KMALLOC_MAX_SIZE` 比较,防止磁盘上的恶意值触发整数溢出式的超大分配。所有失败路径都把 `*gpt`/`*ptes` 置 NULL 并释放,调用方无需区分失败原因。

`efi_partition` 对每个条目:`is_pte_valid`(非零类型 GUID 且 LBA 范围在盘内)→ `put_partition(state, i+1, start*ssz, size*ssz)`(分区号 = 条目索引 + 1)→ `PARTITION_LINUX_RAID_GUID` 置 `ADDPART_FLAG_RAID` → `efi_guid_to_str(unique_partition_guid, info->uuid)` → `utf16_le_to_7bit`(`block/partitions/efi.c:678`,取低 7 位,不可打印字符替换为 `'!'`)填 `volname`。GPT 分区没有 PARTUUID 以外的"磁盘签名"概念,盘 GUID 不保存在 `partition_meta_info` 中。

### 4.5 `block/partitions/cmdline.c:352(cmdline_partition)`

```c
	if (cmdline) {                           /* 第一次被调用时解析 __setup 保存的串 */
		if (bdev_parts) cmdline_parts_free(&bdev_parts);
		if (cmdline_parts_parse(&bdev_parts, cmdline)) { cmdline = NULL; return -1; }
		cmdline = NULL;
	}
	if (!bdev_parts) return 0;
	parts = cmdline_parts_find(bdev_parts, state->disk->disk_name);
	if (!parts) return 0;
	disk_size = get_capacity(state->disk) << 9;
	cmdline_parts_set(parts, disk_size, state);   /* 自动补 from、截断 size */
	cmdline_parts_verifier(1, state);             /* 重叠只警告 */
	seq_buf_puts(&state->pp_buf, "\n");
	return 1;
```

解释:语法为 `blkdevparts=<dev>:<size>[@<offset>](<name>)[ro][lk][,...][;<dev>:...]`,由 `cmdline_parts_parse`(`block/partitions/cmdline.c:176`,按 `;` 分设备)、`parse_parts`(`:116`,按 `:` 分名字、`,` 分分区)、`parse_subpart`(`:42`,`memparse` 解析带 K/M/G 后缀的大小,`-` 表示剩余全部)三层解析成 `struct cmdline_parts`/`cmdline_subpart` 链表。`cmdline_parts_set`(`:253`)从 slot 1 起顺序分配,未指定 `@offset` 的分区紧接上一个结尾;`add_part`(`:228`)把名字写入 `volname`(不支持 uuid),`ro` 对应 `ADDPART_FLAG_READONLY`;`lk`(`PF_POWERUP_LOCK`)被解析但当前未使用。该解析器只在 `check_part[]` 中命中名字匹配的盘,其他盘返回 0 继续尝试后续格式。

### 4.6 运行时增删改:`block/partitions/core.c:429(bdev_add_partition)` 与 BLKPG

```c
int bdev_add_partition(struct gendisk *disk, int partno, sector_t start, sector_t length)
{
	mutex_lock(&disk->open_mutex);
	if (!disk_live(disk)) { ret = -ENXIO; goto out; }
	if (disk->flags & GENHD_FL_NO_PART) { ret = -EINVAL; goto out; }
	if (partition_overlaps(disk, start, length, -1)) { ret = -EBUSY; goto out; }
	part = add_partition(disk, partno, start, length, ADDPART_FLAG_NONE, NULL);
	ret = PTR_ERR_OR_ZERO(part);
out:	mutex_unlock(&disk->open_mutex); return ret;
}
```

`partition_overlaps`(`block/partitions/core.c:408`)在 RCU 保护下遍历 `part_tbl` 中 partno ≥ 1 的分区,判断 `start < p.start + p.len && start + len > p.start`,`skip_partno` 用于 resize 时排除自身。`bdev_del_partition`(`:459`)要求分区存在且 `bd_openers == 0`(否则 `-EBUSY`),然后 `bdev_unhash` → `invalidate_bdev` → `drop_partition`(`block/partitions/core.c:273`:`xa_erase`、`kobject_put(holders)`、`device_del`、`put_device`)。`bdev_resize_partition`(`:491`)要求起点不变(`-EINVAL`)且新范围不与其他分区重叠(`-EBUSY`),只调用 `bdev_set_nr_sectors` 改大小——已在使用的分区(例如其上有文件系统)可以在线扩大。

用户态入口 `blkpg_do_ioctl`(`block/ioctl.c:22`):`capable(CAP_SYS_ADMIN)`;只能对整盘操作(`bdev_is_partition` → `-EINVAL`);`pno <= 0` 非法;ADD/RESIZE 要求 `start|length` 按逻辑块大小对齐且不超出容量;分别转调上面三个函数。`blkpg_ioctl`(`block/ioctl.c:68`)从 `struct blkpg_ioctl_arg` 取 `op` 与 `data` 指针;`compat_blkpg_ioctl`(`block/ioctl.c:88`)处理 32 位进程的指针宽度差异。`BLKRRPART` 在 `blkdev_common_ioctl`(`block/ioctl.c:648`)中,同样要求 `CAP_SYS_ADMIN` 且目标是整盘,然后 `disk_scan_partitions(disk, mode | BLK_OPEN_STRICT_SCAN)`——所以对已打开分区的盘执行 `blockdev --rereadpt` 会得到 `-EBUSY`。

### 4.7 `block/early-lookup.c:244(early_lookup_bdev)`

```c
int __init early_lookup_bdev(const char *name, dev_t *devt)
{
	if (strncmp(name, "PARTUUID=", 9) == 0)
		return devt_from_partuuid(name + 9, devt);
	if (strncmp(name, "PARTLABEL=", 10) == 0)
		return devt_from_partlabel(name + 10, devt);
	if (strncmp(name, "/dev/", 5) == 0)
		return devt_from_devname(name + 5, devt);
	return devt_from_devnum(name, devt);
}
```

解释:支持 `root=` 的五种写法——`PARTUUID=`、`PARTLABEL=`、`/dev/<name>`、`<major>:<minor>`(或十六进制 `b302`)。`devt_from_partuuid`(`block/early-lookup.c:46`)用 `class_find_device(&block_class, ..., match_dev_by_uuid)` 在所有块设备中按 `bd_meta_info->uuid` 前缀不区分大小写匹配,并支持 `PARTUUID=<uuid>/PARTNROFF=<n>`(在命中分区号上加偏移,`part_devt()`,`block/genhd.c:1440`);`devt_from_partlabel`(`:112`)按 `volname` 精确匹配。两者都依赖分区扫描阶段已填好 `bd_meta_info`,这正是 MSDOS 的 `set_info` 与 GPT 的 `efi_guid_to_str` 的用途。`devt_from_devname`(`:153`)先查整盘名,再把尾部数字(或 `p<数字>`)截掉后用 `blk_lookup_devt(disk, partno)` 推算设备号——分区此刻可能还不存在(如分区型 md),只要 `partno < disk->minors` 就按 `first_minor + partno` 给出。`devt_from_devnum`(`:197`)解析 `maj:min` 或纯十六进制。它被 `init/do_mounts.c` 的 `parse_root_device()`/`wait_for_root()` 调用;挂载根失败时 `printk_all_partitions`(`block/early-lookup.c:272`)以十六进制设备号列出所有非空分区及其 UUID,格式与 `root=` 可接受的写法一致。

### 4.8 其他解析器一览

| 解析器 | 格式与关键步骤 |
| ------ | -------------- |
| `acorn.c` | `adfspart_check_ICS`(`block/partitions/acorn.c:347`)用 32 位累加校验和识别 LBA0 的 ICS 表,负长度表示非 ADFS 分区,若首扇区含 "LinuxPart" 则跳过一扇区;`_POWERTEC`(`:443`)字节校验和,最多 12 项;`_EESOX`(`:504`)读 LBA7 并用固定字符串异或"解密",表里只有起点,大小由下一项推算;`_CUMANA`(`:156`)/`_ADFS`(`:247`)从 LBA6 的 ADFS 引导块出发,根据低 4 位类型再分别调用 `riscix_partition`(`:69`)或 `linux_partition`(`:122`)。 |
| `aix.c` | `aix_partition`(`block/partitions/aix.c:154`,仅由 `msdos_partition` 转调)读 LBA7 的 `lvm_rec`,再读 VGDA 的 `vgda`/`lvd`/`lvname`/`pvd`,只对物理分区**连续**的逻辑卷生成 `put_partition`,不连续的打印 "not contiguous"。 |
| `amiga.c` | `amiga_partition`(`block/partitions/amiga.c:36`)在 LBA0 起最多 `RDB_ALLOCATION_LIMIT` 个块内找 `RDSK` 魔数且校验和为 0 的 RigidDiskBlock,沿 `rdb_PartitionList` 单链读 PartitionBlock,按柱面/磁头/扇区数换算起止。 |
| `atari.c` | `atari_partition`(`block/partitions/atari.c:34`)要求逻辑块 512,校验 4 个主项至少一项合法;`XGM` 类型是扩展分区,沿链表读子分区根扇区;若无扩展分区再尝试 `ICD` 格式的 8 个附加项。 |
| `ibm.c` | `ibm_partition`(`block/partitions/ibm.c:318`,S/390 DASD)通过 `dasd_biodasdinfo` 取几何,`find_label` 找 `VOL1`/`LNX1`/`CMS1` 卷标,分别由 `find_vol1_partitions`(`:168`,读 VTOC 的 format1/8 标签,跳过 4/5/7/9)、`find_lnx1_partitions`(`:228`)、`find_cms1_partitions`(`:273`)生成单个数据分区。 |
| `karma.c` | `karma_partition`(`block/partitions/karma.c:15`)识别 LBA0 偏移 432 处魔数 `0xAB56`,只接受 `p_fstype == 0x4d` 的 2 个分区项。 |
| `ldm.c` | `ldm_partition`(`block/partitions/ldm.c:1429`):`ldm_validate_partition_table`(`:490`)要求 MBR 有类型 0x42 的分区;`ldm_validate_privheads`(`:263`)解析 LBA6 的 PRIVHEAD 得到数据库起点 `config_start`;`ldm_validate_tocblocks`(`:351`)与 `ldm_validate_vmdb`(`:425`)定位 VMDB(卷数据库)的 `vblk_size`/`vblk_offset`/`last_vblk_seq`;`ldm_get_vblks`(`:1341`)逐扇区读 VBLK,多记录的碎片用 `ldm_frag_add` 拼接后 `ldm_ldmdb_add` 按类型(disk/volume/component/partition)挂入链表;最后 `ldm_create_data_partitions`(`:568`)只保留属于本盘 obj_id 的分区,偏移加上 `logical_disk_start`。分区 1 固定是 LDM 数据库占位。 |
| `mac.c` | `mac_partition`(`block/partitions/mac.c:33`)先读 LBA0 的 `mac_driver_desc` 取块大小,再从第二块起读 Apple Partition Map,每块一项,`map_count` 给出项数;PowerMac 下还挑出"最像根分区"的可启动分区通知引导代码。 |
| `of.c` | `of_partition`(`block/partitions/of.c:68`)要求磁盘设备的 DT 节点带 `compatible = "fixed-partitions"`,两遍遍历子节点:先 `validate_of_partition` 校验 `reg` 的 cells 数与 512 字节对齐,再 `add_of_partition` 按 `reg = <offset size>` 生成分区,`label`/`name` 属性写入 `volname`,`read-only` 置 `ADDPART_FLAG_READONLY`。 |
| `osf.c` | `osf_partition`(`block/partitions/osf.c:16`)读 LBA0 偏移 64 的 Tru64 disklabel,要求两处魔数 `0x82564557` 均正确,最多 18 个分区。 |
| `sgi.c` | `sgi_partition`(`block/partitions/sgi.c:36`)校验魔数 `0x0be5a941` 与整标签 32 位累加和为 0,固定 16 个分区,类型 0xfd 置 RAID 标志。 |
| `sun.c` | `sun_partition`(`block/partitions/sun.c:21`)要求魔数 `0xDABE` 且 16 位异或校验和为 0;若 VTOC 合法(`sanity == 0x600DDEEE`、版本 1、`nparts <= 8`)则用 VTOC 的分区数与标志(id 0xfd → RAID,id 5 → `ADDPART_FLAG_WHOLEDISK`,会生成 `whole_disk` 属性)。 |
| `sysv68.c` | `sysv68_partition`(`block/partitions/sysv68.c:49`)要求 LBA0 含 "MOTOROLA",从第二个 256 字节扇区的 `ios_slcblk`/`ios_slccnt` 找到 slice 表,最后一个 slice 代表整盘被跳过。 |
| `ultrix.c` | `ultrix_partition`(`block/partitions/ultrix.c:12`)读 16 KiB 末尾的 disklabel,`pt_magic == 0x032957 && pt_valid == 1` 时输出 8 个分区。 |

## 5. 配置与开关

### 5.1 Kconfig(`block/partitions/Kconfig`,菜单 "Partition Types")

| 选项 | 作用 | 默认 / 依赖 |
| ---- | ---- | ----------- |
| `PARTITION_ADVANCED` | 是否询问非 PC 格式;本身不影响内核 | — |
| `MSDOS_PARTITION` | MBR;也是 `aix_partition` 与各子 disklabel 的入口 | `default y` |
| `BSD_DISKLABEL` / `MINIX_SUBPARTITION` / `SOLARIS_X86_PARTITION` / `UNIXWARE_DISKLABEL` | MSDOS 分区内的 FreeBSD/NetBSD/OpenBSD、Minix、Solaris x86 VTOC、UnixWare slice 子表 | `PARTITION_ADVANCED && MSDOS_PARTITION` |
| `EFI_PARTITION` | GPT | `default y`,`select CRC32` |
| `CMDLINE_PARTITION` | `blkdevparts=` | `PARTITION_ADVANCED` |
| `OF_PARTITION` | 设备树 `fixed-partitions` | `OF` |
| `LDM_PARTITION` / `LDM_DEBUG` | Windows 动态磁盘 / 详细日志 | `PARTITION_ADVANCED` |
| `ACORN_PARTITION` 及 `_CUMANA` `_EESOX` `_ICS` `_ADFS` `_POWERTEC` `_RISCIX` | Acorn 各厂商格式;`_RISCIX` 不是独立解析器,只在 `_ADFS`/`_CUMANA` 内按分区类型调用 | `ARCH_ACORN` 默认 y |
| `AIX_PARTITION` | AIX LVM(经 msdos 转调) | `PARTITION_ADVANCED` |
| `OSF_PARTITION` | Tru64 | `ALPHA` 默认 y |
| `AMIGA_PARTITION` | Amiga RDB | `AMIGA || AFFS_FS=y` |
| `ATARI_PARTITION` | Atari AHDI/ICD | `ATARI` |
| `IBM_PARTITION` | S/390 DASD | `PARTITION_ADVANCED && S390` |
| `MAC_PARTITION` | Apple Partition Map | `MAC || PPC_PMAC` |
| `SGI_PARTITION` | SGI | `DEFAULT_SGI_PARTITION` |
| `SUN_PARTITION` | Sun VTOC | `SPARC || SUN3 || SUN3X` |
| `ULTRIX_PARTITION` | Ultrix | `MACH_DECSTATION` |
| `KARMA_PARTITION` | Rio Karma | `PARTITION_ADVANCED` |
| `SYSV68_PARTITION` | Motorola VME | `VME` |

编译规则见 `block/partitions/Makefile:6`:`core.o` 随 `CONFIG_BLOCK` 总是编入,其余每个 `obj-$(CONFIG_*_PARTITION)` 对应一个解析器文件。

### 5.2 内核启动参数

- `blkdevparts=<...>`(`block/partitions/cmdline.c:287`,`__setup`):命令行分区表,格式见 `Documentation/block/cmdline-partition.rst`。
- `gpt`(`block/partitions/efi.c:104`):跳过保护性 MBR 校验,主 GPT 无效时仍尝试盘尾/驱动指定的备 GPT。
- `root=PARTUUID=...`、`root=PARTLABEL=...`:由 `early_lookup_bdev` 解析,依赖本篇的 `bd_meta_info`。

### 5.3 sysfs 与 procfs

- 分区目录 `/sys/block/<disk>/<part>/`(`part_type`,`block/partitions/core.c:266`):`partition`(`bdev_partno`)、`start`(`bd_start_sect`)、`size`(扇区,`part_size_show`,`block/genhd.c:1060`)、`ro`、`alignment_offset`、`discard_alignment`、`stat`(`part_stat_show`,`block/genhd.c:1066`)、`inflight`、`holders/`、`uevent`(`part_uevent`,`block/partitions/core.c:254`:导出 `PARTN=`、`PARTNAME=`、`PARTUUID=`);`whole_disk` 仅 `ADDPART_FLAG_WHOLEDISK` 的分区才有(`block/partitions/core.c:289`,`:377` 创建);`make-it-fail` 需 `CONFIG_FAIL_MAKE_REQUEST`。
- 整盘目录:`range`(`disk->minors`)、`ext_range`(`DISK_MAX_PARTS` 或 `NO_PART` 时为 1,`block/genhd.c:1025`)、`partscan`(`disk_has_partscan`,`block/genhd.c:1160`)。
- `/proc/partitions`(`show_partition`,`block/genhd.c:970`;`proc_genhd_init` 注册,`block/genhd.c:1431`):列出每个非空分区的 major/minor、KiB 大小与名字;`/proc/diskstats` 同文件。

### 5.4 ioctl

| 命令 | 定义 | 语义 |
| ---- | ---- | ---- |
| `BLKPG` | `include/uapi/linux/blkpg.h:8` | 载荷 `blkpg_ioctl_arg`,`op` 取 `BLKPG_ADD_PARTITION=1` / `BLKPG_DEL_PARTITION=2` / `BLKPG_RESIZE_PARTITION=3`(`include/uapi/linux/blkpg.h:19`),需 `CAP_SYS_ADMIN` 且只能对整盘下发 |
| `BLKRRPART` | `include/uapi/linux/fs.h:271` | 重扫分区表(`disk_scan_partitions` + `BLK_OPEN_STRICT_SCAN`),需 `CAP_SYS_ADMIN` 且目标是整盘;有分区被打开时返回 `-EBUSY` |

## 6. 与其他模块的交互

- **gendisk / block_device**:分区的创建、打开、删除都建立在 `block/bdev.c` 的 `bdev_alloc`/`bdev_add`/`bdev_unhash`/`bdev_drop` 之上,扫描由整盘的打开路径触发,详见 [01-block-bdev.md](./01-block-bdev.md);整体架构见 [00-block-overview.md](./00-block-overview.md)。
- **I/O 路径**:提交到分区的 bio 在进入 `submit_bio` 时按 `bdev->bd_start_sect` 加上偏移并检查 `bd_nr_sectors`,因此 resize 分区后新大小立即生效,详见 [02-block-bio.md](./02-block-bio.md)。
- **设备模型 / udev**:`add_partition` 构造 `struct device`(`part_type`),uevent 变量 `PARTN`/`PARTNAME`/`PARTUUID` 是 udev 生成 `/dev/disk/by-partuuid/` 的依据,详见 [../driver/23-driver-model.md](../driver/23-driver-model.md) 与 [../driver/25-sysfs.md](../driver/25-sysfs.md)。
- **RCU**:`part_tbl` 的读取(`partition_overlaps`、`part_devt`、`printk_all_partitions`)在 `rcu_read_lock()` 下用 `xa_for_each`/`xa_load`,修改则需 `disk->open_mutex`,详见 [../sync/20-rcu.md](../sync/20-rcu.md)。
- **页缓存**:`read_part_sector` 通过 part0 的 `bd_mapping` 读 folio,所以分区表读取走普通 page cache read(回读模式),依赖 [../memory/35-mm-page-cache.md](../memory/35-mm-page-cache.md)。
- **md**:`ADDPART_FLAG_RAID` 分区在 `blk_add_partition` 中交给 `md_autodetect_dev()`,用于 `CONFIG_BLK_DEV_MD` 内建时的分区 RAID 自动组装。
- **驱动回调**:`fops->open`/`->release`(扫描前后的介质检查)、`fops->unlock_native_capacity`(sd 的 HPA 解锁后重扫)、`fops->alternative_gpt_sector`(MMC 指定备 GPT 位置)。loop、dasd、ublk、nvme 多路径也会直接调用 `bdev_disk_changed()` 重扫。
- **VFS 启动**:`init/do_mounts.c` 在 `prepare_namespace()` 中调用 `early_lookup_bdev()` 把 `root=` 解析为 `dev_t`,失败时 `printk_all_partitions()`;根文件系统挂载见 [../vfs/31-vfs-superblock.md](../vfs/31-vfs-superblock.md)。
- **zoned 设备**:`__add_disk` 对 zoned 队列设 `GENHD_FL_NO_PART`,`add_partition` 对 `bdev_is_zoned` 的盘再检查一次,详见 [09-block-zoned.md](./09-block-zoned.md)。
- **其他 ioctl**(几何、只读、discard 等)与 zoned 专用 ioctl 分别见 [01-block-bdev.md](./01-block-bdev.md) 与 [09-block-zoned.md](./09-block-zoned.md)。

## 7. 参考资料

- `Documentation/block/cmdline-partition.rst`:命令行分区语法与示例。
- `Documentation/admin-guide/ldm.rst`:Windows LDM 动态磁盘数据库布局。
- `Documentation/admin-guide/kernel-parameters.txt`:`blkdevparts=`、`gpt`、`root=` 条目。
- UEFI 规范(Chapter 5 GUID Partition Table):GPT 头/条目字段与 CRC32 定义(`block/partitions/efi.h` 中常量的来源)。
- 本系列文档:[00-block-overview.md](./00-block-overview.md)、[01-block-bdev.md](./01-block-bdev.md)、[02-block-bio.md](./02-block-bio.md)、[09-block-zoned.md](./09-block-zoned.md)。
