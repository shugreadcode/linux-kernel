# 01 块设备文件层:gendisk、block_device 与块设备文件

> **对应源码**:`block/bdev.c`、`block/fops.c`、`block/genhd.c`、`block/holder.c`、`block/ioctl.c`、`block/ioprio.c`、`include/linux/blkdev.h`、`include/linux/blk_types.h`
> **内核版本**:v7.3.9

## 1. 概述

块设备文件层是块层与 VFS 之间的"胶水层":驱动只认识 `struct gendisk`(一块磁盘)和 `struct request_queue`,而用户态只认识 `/dev/sda`、`/dev/sda1` 这样的特殊文件。本层负责三件事:

1. **对象管理**:把驱动构造好的 `gendisk` 注册进内核(`device_add_disk()`),并为整盘与每个分区各分配一个 `struct block_device`;
2. **文件语义**:用一个私有的 `bdev` 伪文件系统为每个 `dev_t` 提供一个 `struct inode`,使块设备也能拥有页缓存、`struct file` 和 `read/write/mmap/fsync`;
3. **操作翻译**:实现 `def_blk_fops`,把 VFS 的读写请求翻译成对 `bd_mapping` 的页缓存操作,或绕过页缓存直接构造 bio 下发。

与旧版资料相比,本版本(v7.3.9)有几处结构性差异,阅读时务必注意:

- 旧的 `blkdev_get_by_dev()`/`blkdev_put()` 已经**不存在**,取而代之的是 `bdev_file_open_by_dev()`/`bdev_file_open_by_path()` 与 `bdev_fput()`,打开结果是一个 `struct file` 而非裸 `block_device`;
- 打开流程集中到单个函数 `block/bdev.c:971(bdev_open)`,不再有 `blkdev_get()` 的多层包装;
- "已挂载的块设备禁止写"由 `bd_writers` 计数实现,并受 `CONFIG_BLK_DEV_WRITE_MOUNTED` 控制;
- holder 机制从 `bd_link_disk_holder()` 的 sysfs 符号链接,升级为 `struct blk_holder_ops` 回调(`mark_dead`/`sync`/`freeze`/`thaw`),文件系统由此接管设备的死亡、同步与冻结。

初始化入口有三处:`block/bdev.c:489(bdev_cache_init)`(由 `vfs_caches_init()` 在 `fs/dcache.c:3570` 处调用)创建 bdev 伪文件系统;`block/genhd.c:999(genhd_device_init)`(subsys_initcall)注册 `block_class` 并创建 `/sys/block`;`block/fops.c:1029(blkdev_init)`(module_init)创建 O_DIRECT 用的 bio 池 `blkdev_dio_pool`。

## 2. 关键数据结构

### 2.1 `struct gendisk`:一块磁盘

定义于 `include/linux/blkdev.h:144(struct gendisk)`。它代表**一个磁盘设备**,分区只是挂在它 `part_tbl` 上的 `block_device`,因此容量、队列、事件等"磁盘级"属性都在这里。

| 字段 | 含义 |
| ---- | ---- |
| `major` / `first_minor` / `minors` | 传统设备号方案。新驱动应全部留 0,由块层从扩展 dev_t 空间(`BLOCK_EXT_MAJOR`)自动分配 |
| `disk_name[DISK_NAME_LEN]` | 磁盘名,如 `sda`,决定 `/sys/block/sda` 与 `/dev/sda` |
| `events` / `event_flags` | 支持的媒体事件(如 `DISK_EVENT_MEDIA_CHANGE`)与行为标志;`DISK_EVENT_FLAG_BLOCK_ON_EXCL_WRITE`(`include/linux/blkdev.h:106(DISK_EVENT_FLAG_BLOCK_ON_EXCL_WRITE)`)表示独占写打开期间停止事件轮询 |
| `part_tbl` / `part0` | 分区表 `xarray`(索引即分区号)与 part0;`part0` 同时是 gendisk 的引用计数载体 |
| `fops` | `struct block_device_operations`,含 `open`/`release`/`ioctl`/`submit_bio`/`check_events` 等(`include/linux/blkdev.h:1572(block_device_operations)`) |
| `queue` / `queue_kobj` | 请求队列及其在 sysfs 中的 `queue/` 目录 |
| `bio_split` | 拆分超大 bio 用的 `bio_set` |
| `flags` | `GENHD_FL_REMOVABLE`/`GENHD_FL_HIDDEN`/`GENHD_FL_NO_PART`(`include/linux/blkdev.h:90(GENHD_FL_REMOVABLE)`) |
| `state` | `GD_*` 位图:`GD_NEED_PART_SCAN`、`GD_READ_ONLY`、`GD_DEAD`、`GD_ADDED`、`GD_OWNS_QUEUE` 等 |
| `open_mutex` | 串行化 open/close/分区扫描的互斥锁,**所有** `bd_openers` 修改都在其保护下进行 |
| `open_partitions` | 已被打开的分区个数,分区扫描期间必须为 0 |
| `bdi` / `slave_dir` | 回写设备信息;`slaves/` 目录(dm/md 用) |
| `ev` / `bb` | 磁盘事件轮询状态、坏块表(`badblocks`) |
| `diskseq` | 全局单调递增序号,用于把 uevent 与"这一代"磁盘实例对应起来 |
| `ia_ranges` | 独立访问区间(CS 设备) |

`diskseq` 的动机见 `block/genhd.c:40` 附近的注释:设备名(如 `loop0`)会被复用,用户空间仅靠名字无法判断事件属于哪一代设备,于是每个 gendisk 分配时通过 `block/genhd.c:1593(inc_diskseq)`取一个唯一序号,并由 `block/genhd.c:1324(block_uevent)`以 `DISKSEQ=` 环境变量随 uevent 发出。

### 2.2 `struct block_device`:整盘与分区共用

定义于 `include/linux/blk_types.h:41(struct block_device)`。**整盘(part0)和每个分区都是同一个结构体**,靠 `BD_PARTNO` 位区分;part0 的 `bd_disk` 指向 gendisk,分区的 `bd_disk` 指向所属磁盘。

| 字段 | 含义 |
| ---- | ---- |
| `bd_start_sect` / `bd_nr_sectors` | 分区起始扇区(整盘为 0)与扇区数;`bd_nr_sectors` 与 bdev inode 的 `i_size` 由 `bd_size_lock` 保护同步更新 |
| `bd_disk` / `bd_queue` | 所属 gendisk 与请求队列 |
| `bd_stats` | per-CPU `struct disk_stats`,供 `/proc/diskstats`、`/sys/block/*/stat` 使用 |
| `__bd_flags` | 原子位图:`BD_PARTNO`(低 8 位,一次性赋值)、`BD_READ_ONLY`、`BD_WRITE_HOLDER`、`BD_HAS_SUBMIT_BIO`、`BD_RO_WARNED` |
| `bd_dev` / `bd_mapping` | `dev_t`;`bd_mapping` 指向 bdev inode 的 `i_data`,即块设备的页缓存 |
| `bd_openers` | 打开者计数;`include/linux/blkdev.h:245(disk_openers)`就是读 part0 的这个值 |
| `bd_claiming` / `bd_holder` / `bd_holder_ops` / `bd_holders` | 独占声明:正在声明者、当前持有者、持有者回调、持有计数;`bd_holder_lock` 保护 `bd_holder`/`bd_holder_ops` |
| `bd_holder_dir` | `/sys/block/<disk>/holders/` 目录的 kobject |
| `bd_fsfreeze_count` / `bd_fsfreeze_mutex` | 冻结计数:**正数**表示冻结层数,**负数**表示"禁止冻结"的层数,0 表示空闲 |
| `bd_meta_info` | 分区标签信息(`PARTUUID`/`PARTNAME`) |
| `bd_writers` | 写者计数;`>0` 有写者,`<0` 被独占写者阻塞 |
| `bd_device` | 内嵌的 `struct device`,把 bdev 接入设备模型/sysfs |

辅助判断:`include/linux/blkdev.h:1223(bdev_is_partition)`即 `bdev_partno(bdev) != 0`;`bdev_whole(bdev)` 展开为 `bdev->bd_disk->part0`(`include/linux/blk_types.h:85(bdev_whole)`)。

### 2.3 bdev 伪文件系统:两个 inode 的区分

块设备涉及**两个不同的 inode**,这是理解本层的关键:

- **设备节点 inode**:devtmpfs/tmpfs 上的 `/dev/sda1`,`i_mode` 为 `S_IFBLK`,`i_rdev` 保存 `dev_t`。它由 `fs/inode.c:2700(init_special_inode)`统一赋 `i_fop = &def_blk_fops`;
- **bdev inode**:属于私有的 `bdev` 伪文件系统,`i_ino == i_rdev == dev_t`,内嵌 `struct block_device`。用户看到的 `struct file` 其实关联的是后者。

```c
/* block/bdev.c:36 */
struct bdev_inode {
	struct block_device bdev;
	struct inode vfs_inode;
};

/* block/bdev.c:51 */
struct block_device *I_BDEV(struct inode *inode)
{
	return &BDEV_I(inode)->bdev;
}
```

`bdev_inode` 把 `block_device` 与 `inode` 打包在一个 slab 对象里(`bdev_cachep`),`I_BDEV()` 就是 `container_of`。伪文件系统由以下几件套构成:

| 组件 | 位置 | 作用 |
| ---- | ---- | ---- |
| `bdev_cachep` | `block/bdev.c:489(bdev_cache_init)` | `kmem_cache_create("bdev_cache", sizeof(struct bdev_inode), ...)`,带 `SLAB_RECLAIM_ACCOUNT|SLAB_ACCOUNT` |
| `bdev_sops` | `block/bdev.c:462(bdev_sops)` | `super_operations`:`.alloc_inode = bdev_alloc_inode`、`.free_inode = bdev_free_inode`、`.drop_inode = inode_just_drop` |
| `bd_init_fs_context()` | `block/bdev.c:469(bd_init_fs_context)` | `init_pseudo(fc, BDEVFS_MAGIC)` 并置 `SB_I_CGROUPWB`(支持 cgroup 回写统计) |
| `bd_type` | `block/bdev.c:479(bd_type)` | `file_system_type`,名字 `bdev`,`kill_sb = kill_anon_super` |
| `blockdev_superblock` | `block/bdev.c:485(blockdev_superblock)` | `kern_mount()` 后导出给全局使用,回写子系统直接拿它遍历所有 bdev inode |

`block/bdev.c:420(bdev_alloc_inode)`在分配时把内嵌的 `block_device` 清零并调用 `security_bdev_alloc()`;`block/bdev.c:435(bdev_free_inode)`负责释放 per-CPU 统计、`bd_meta_info`,并在 part0 场景下放掉 gendisk 与 bdi、归还扩展次设备号。

### 2.4 dev_t → block_device:inode 哈希

bdev 的查找完全复用 VFS 的 **inode 哈希表**,键是 `i_ino`(= `dev_t`),没有独立的 `bdev` 哈希:

```text
bdev_alloc(disk, partno)  → new_inode(blockdev_superblock),i_mode = S_IFBLK
bdev_add(bdev, dev)       → bd_dev = dev;i_ino = i_rdev = dev;insert_inode_hash(inode)
bdev_unhash(bdev)         → remove_inode_hash(inode)          # 之后无法再被查找
bdev_drop(bdev)           → iput(inode)                       # 释放 inode 与 bdev
blkdev_get_no_open(dev)   → ilookup(blockdev_superblock, dev) → kobject_get_unless_zero
```

- `block/bdev.c:501(bdev_alloc)`:`atomic_set(&bdev->__bd_flags, partno)` 把分区号塞进标志位,并继承 part0 的 `BD_HAS_SUBMIT_BIO`;
- `block/bdev.c:540(bdev_add)`:若 `bdev_stable_writes()` 为真则给 mapping 设置 `stable_writes`,这是给要求写原子性的设备(如某些 eMMC)用的;
- `block/bdev.c:551(bdev_unhash)`:`__del_gendisk()` 在持有 `open_mutex` 时对所有分区调用它,**先摘哈希再释放**,保证并发打开者要么拿到引用要么拿到 `-ENXIO`;
- `block/bdev.c:863(blkdev_get_no_open)`:`ilookup()` 拿到 inode 引用后,转成对 `bd_device.kobj` 的 `kobject_get_unless_zero()`,再 `iput(inode)`——因为 inode 本身不保证 gendisk 存活,引用必须落在 device 上。

`blkdev_get_no_open()` 还承担**遗留按需加载**:找不到 inode 且 `CONFIG_BLOCK_LEGACY_AUTOLOAD` 打开时,调用 `block/genhd.c:897(blk_request_module)`执行 `request_module("block-major-%d-%d")`,并打印弃用警告。

### 2.5 holder:独占与写限制

`struct blk_holder_ops` 定义于 `include/linux/blkdev.h:1662(struct blk_holder_ops)`:

| 回调 | 触发点 |
| ---- | ---- |
| `mark_dead(bdev, surprise)` | `block/bdev.c:1313(bdev_mark_dead)`:设备被移除 |
| `sync(bdev)` | `block/ioctl.c:510(blkdev_flushbuf)`:`BLKFLSBUF` |
| `freeze(bdev)` / `thaw(bdev)` | `block/bdev.c:300(bdev_freeze)`/`block/bdev.c:341(bdev_thaw)` |

文件系统挂载时通过 `fs/super.c:1644(fs_bdev_file_open_by_dev)`传入 `fs/super.c:1588(fs_holder_ops)`,于是"设备死亡 → 通知文件系统回写并失效缓存"、"冻结 → 冻结文件系统"这些跨层动作得以双向打通。`bdev->bd_holder` 为 `NULL` 表示无主,为 `bd_may_claim` 函数指针表示"整盘被某个分区的 claim 占住",为其它指针表示真正的持有者。

## 3. 核心流程

### 3.1 磁盘注册:`blk_mq_alloc_disk()` → `device_add_disk()`

```text
驱动 probe()
 ├─ blk_mq_alloc_tag_set()                     # 分配共享 tag set
 ├─ blk_mq_alloc_disk()                        # include/linux/blk-mq.h:734
 │    └─ __blk_mq_alloc_disk()                 # block/blk-mq.c:4498
 │         ├─ blk_mq_alloc_queue()             # block/blk-mq.c:4445:分配 request_queue
 │         └─ __alloc_disk_node()              # block/genhd.c:1454
 │              ├─ bdev_alloc(disk, 0)         # block/bdev.c:501:part0
 │              ├─ blkcg_init_disk()           # block/blk-cgroup.c:1481
 │              └─ inc_diskseq()               # block/genhd.c:1593
 ├─ 填写 disk->disk_name / fops / private_data / major / minors
 └─ device_add_disk()                          # block/genhd.c:627
      └─ add_disk_fwnode()                     # block/genhd.c:588
           ├─ __add_disk()                     # block/genhd.c:427:device_add + holders/slaves + 队列注册
           └─ add_disk_final()                 # block/genhd.c:405:bdev_add + 分区扫描 + uevent
```

`block/genhd.c:427(__add_disk)`可以分成六段:

1. **合法性检查**:mq 队列不得提供 `->submit_bio`/`->poll_bio`;bio-based 队列**必须**提供 `->submit_bio`,并给 part0 打上 `BD_HAS_SUBMIT_BIO`;zoned 设备强制 `GENHD_FL_NO_PART`。
2. **设备号分配**:`disk->major` 非 0 时用驱动的 `major/first_minor/minors`;否则 `block/genhd.c:327(blk_alloc_ext_minor)`从 `ext_devt_ida` 取一个动态次设备号,`major = BLOCK_EXT_MAJOR`。
3. **设备模型注册**:`dev_set_uevent_suppress(ddev, 1)` 先压制 uevent,再 `device_add()`、`block/disk-events.c:433(disk_alloc_events)`、`/sys/block/<name>` 符号链接、`pm_runtime_set_memalloc_noio()`。
4. **holders/slaves 目录**:`disk->part0->bd_holder_dir` 与 `disk->slave_dir` 分别创建为 `holders`/`slaves`。
5. **队列注册**:`block/blk-sysfs.c:950(blk_register_queue)`——内部依次做 `kobject_add("queue")`、`block/blk-mq-sysfs.c:220(blk_mq_sysfs_register)`、debugfs、`disk_register_independent_access_ranges()`、内联加密 sysfs、`block/elevator.c:729(elevator_set_default)`、`block/blk-wbt.c:775(wbt_init_enable_default)`,最后发 `KOBJ_ADD` uevent 并把队列切到 percpu ref 模式。
6. **bdi 注册**:非 hidden 磁盘 `bdi_register()` 并建立 `bdi` 符号链接。

随后 `block/genhd.c:405(add_disk_final)`做收尾:非 hidden 磁盘先 `bdev_add(disk->part0, devt)` 把 part0 挂进 inode 哈希——**从此刻起 `/dev/sda` 才可被打开**;若容量非 0 则 `block/genhd.c:363(disk_scan_partitions)`扫描分区表;最后解除 uevent 压制并 `disk_uevent(disk, KOBJ_ADD)`,把磁盘与全部分区一次性广播给 udev。

分区扫描的实质是:`disk_scan_partitions()` 置 `GD_NEED_PART_SCAN`,再以 `BLK_OPEN_READ` 打开整盘,触发 `blkdev_get_whole()` 里的 `block/partitions/core.c:644(bdev_disk_changed)`,后者调用 `blk_add_partitions()` 逐个 `block/partitions/core.c:295(add_partition)`——每个分区都会 `bdev_alloc()` + `device_add()` + `bdev_add()`,并挂进 `disk->part_tbl`。

### 3.2 打开:从 `/dev/sda1` 到 `struct file`

```mermaid
flowchart TD
    U["open('/dev/sda1', O_RDWR)"] --> N["路径解析得到 devtmpfs inode<br/>i_fop = def_blk_fops"]
    N --> O["blkdev_open()  fops.c:671"]
    O --> M["file_to_blk_mode()  fops.c:641<br/>FMODE_* → BLK_OPEN_*"]
    O --> P["bdev_permission()  bdev.c:827<br/>devcgroup 检查"]
    O --> G["blkdev_get_no_open()  bdev.c:863<br/>ilookup(bdev_sb, dev) + kobject_get"]
    G --> B["bdev_open()  bdev.c:971"]
    B --> C{"holder != NULL?"}
    C -- 是 --> CL["bd_prepare_to_claim()  bdev.c:627"]
    C -- 否 --> LM
    CL --> LM["disk_block_events() + open_mutex"]
    LM --> LV{"disk_live() && bdev_may_open()?"}
    LV -- 否 --> AB["bd_abort_claiming()"]
    LV -- 是 --> GW{"bdev_is_partition()?"}
    GW -- 是 --> GP["blkdev_get_part()  bdev.c:802"]
    GW -- 否 --> GO["blkdev_get_whole()  bdev.c:769"]
    GP --> WA["bdev_claim_write_access()  bdev.c:919"]
    GO --> WA
    WA --> FC["bd_finish_claiming()  bdev.c:679"]
    FC --> FM["设置 f_mode/f_mapping/f_wb_err/private_data"]
```

两条打开入口:

- **用户态**:`block/fops.c:671(blkdev_open)`——`file_to_blk_mode()` 把 `f_mode`/`f_flags` 翻成 `BLK_OPEN_*`;若带 `O_EXCL`,用 `file` 自身作为 holder 写入 `private_data`;
- **内核态**:`block/bdev.c:1079(bdev_file_open_by_dev)`先 `bdev_permission()`,再 `blkdev_get_no_open(dev, true)`,然后 `alloc_file_pseudo_noaccount()` 直接在 bdev inode 上造 file,`ihold()` 后调 `bdev_open()`。`block/bdev.c:1115(bdev_file_open_by_path)`只是多了 `block/bdev.c:1259(lookup_bdev)`与"只读设备拒绝写打开"的复查。

打开成功后 `file->f_mapping` 指向 `bdev->bd_mapping`,因此**块设备的页缓存与设备节点所在文件系统完全无关**,即使 `/dev` 是 tmpfs,缓存页也挂在 bdev inode 上。

### 3.3 claim 协商状态机

独占打开不是一个简单的标志位,而是一套可等待的协商协议(`bdev_lock` 是全局互斥锁):

```mermaid
stateDiagram-v2
    [*] --> Unclaimed: bd_holder == NULL
    Unclaimed --> Claiming: bd_prepare_to_claim()<br/>whole->bd_claiming = holder
    Claiming --> Claimed: bd_finish_claiming()<br/>bd_holder = holder, bd_holders++
    Claiming --> Unclaimed: bd_abort_claiming()<br/>wake_up_var(bd_claiming)
    Claimed --> Unclaimed: bd_end_claim()<br/>最后一个 holder 释放
    Claimed --> Claimed: 同一 holder 可重入<br/>bd_may_claim() 返回 true
```

`block/bdev.c:585(bd_may_claim)`的三条规则:同一 holder 可重入;已有其它 holder 则失败;若 claim 的是**分区**,而整盘的 `bd_holder` 既非空又不等于 `bd_may_claim`,也失败——这保证"整盘被某文件系统占用"时不能再独占打开其分区。

### 3.4 读写路径

```text
read()/write()
 └─ blkdev_read_iter()  fops.c:844 / blkdev_write_iter()  fops.c:757
     ├─ O_DIRECT → blkdev_direct_IO()  fops.c:409
     │     ├─ 同步且 ≤ BIO_MAX_VECS → __blkdev_direct_IO_simple()  fops.c:69
     │     ├─ 异步且 ≤ BIO_MAX_VECS → __blkdev_direct_IO_async()  fops.c:337
     │     └─ 其它(多 bio)          → __blkdev_direct_IO()        fops.c:190
     └─ 缓冲 IO → iomap_file_buffered_write() / filemap_read()
           └─ blkdev_iomap_begin()  fops.c:458:整个设备一个 IOMAP_MAPPED 区间
                 回写:blkdev_writepages()  fops.c:570 → iomap_writepages()
                 读入:blkdev_read_folio()  fops.c:533 → iomap_bio_read_folio()
```

缓冲读写只需把 `bdev` 当作"一个从 0 到 `i_size` 的连续文件",因为 `blkdev_iomap_begin()` 把整个设备映射成一个 `IOMAP_MAPPED` 区间;`CONFIG_BUFFER_HEAD=y` 时则退回 `buffer_head` 实现(`block/fops.c:483(blkdev_get_block)`、`def_blk_aops` `block/fops.c:523(def_blk_aops)`)。

### 3.5 注销与死亡标记

```text
del_gendisk()  genhd.c:813
 └─ __del_gendisk()  genhd.c:697
     ├─ disk_del_events()
     ├─ 持 open_mutex:对所有分区 bdev_unhash()      # 新的 open() 立刻失败
     ├─ blk_report_disk_dead(disk, false)           # 通知文件系统回写、失效缓存
     ├─ __blk_mark_disk_dead(disk)  genhd.c:660     # GD_DEAD + 容量清零 + 队列排空
     ├─ drop_partition()  partitions/core.c:273     # 删除所有分区
     └─ blk_unregister_queue() / bdi_unregister() / device_del() / blk_mq_exit_queue()
```

Surprise 移除走 `block/genhd.c:689(blk_mark_disk_dead)`:置 `QUEUE_FLAG_DYING` → `__blk_mark_disk_dead()` → `blk_report_disk_dead(disk, true)` → 每个 bdev 的 `bdev_mark_dead(bdev, true)`(`block/bdev.c:1313`)。注意 `bdev_mark_dead()` 在 `surprise` 为真时**跳过 `sync_blockdev()`**——设备已经消失,同步只会永远等下去。

## 4. 关键代码走读

### 4.1 `block/bdev.c:971(bdev_open)`

```c
	if (holder) {
		mode |= BLK_OPEN_EXCL;
		ret = bd_prepare_to_claim(bdev, holder, hops);
		if (ret)
			return ret;
	} else if (WARN_ON_ONCE(mode & BLK_OPEN_EXCL))
		return -EIO;

	disk_block_events(disk);
	mutex_lock(&disk->open_mutex);
	ret = -ENXIO;
	if (!disk_live(disk))
		goto abort_claiming;
	if (!try_module_get(disk->fops->owner))
		goto abort_claiming;
	ret = -EBUSY;
	if (!bdev_may_open(bdev, mode))
		goto put_module;
	if (bdev_is_partition(bdev))
		ret = blkdev_get_part(bdev, mode);
	else
		ret = blkdev_get_whole(bdev, mode);
	if (ret)
		goto put_module;
	bdev_claim_write_access(bdev, mode);
	if (holder)
		bd_finish_claiming(bdev, holder, hops);
	/* ... 若为独占写且磁盘要求,置 BD_WRITE_HOLDER 并保持事件阻塞 ... */
	mutex_unlock(&disk->open_mutex);
```

要点:

- **先 claim 再上锁**:`bd_prepare_to_claim()` 可能睡眠等待其它 claim 完成,而 `open_mutex` 是长时间持有的粗粒度锁,顺序不能反;
- `disk_live()` 用 `inode_unhashed(BD_INODE(disk->part0))` 判断(`block/bdev.c:1442(disk_live)`),`__del_gendisk()` 摘哈希后新打开者立刻得到 `-ENXIO`;
- `block/disk-events.c:73(disk_block_events)`在整个打开期间停止事件轮询,避免驱动在介质检查中与 `->open` 竞争;若本次打开是"独占写"且磁盘声明了 `DISK_EVENT_FLAG_BLOCK_ON_EXCL_WRITE`,则置 `BD_WRITE_HOLDER` 并**不**解除阻塞,直到最后一个 claim 释放;
- 成功后统一设置 `f_flags |= O_LARGEFILE`、`FMODE_CAN_ODIRECT`、按需 `FMODE_NOWAIT`/`FMODE_WRITE_RESTRICTED`,并把 `f_mapping` 换成 `bdev->bd_mapping`。

### 4.2 `block/bdev.c:1079(bdev_file_open_by_dev)`

```c
	ret = bdev_permission(dev, mode, holder);
	if (ret)
		return ERR_PTR(ret);

	bdev = blkdev_get_no_open(dev, true);
	if (!bdev)
		return ERR_PTR(-ENXIO);

	flags = blk_to_file_flags(mode);
	bdev_file = alloc_file_pseudo_noaccount(BD_INODE(bdev),
			blockdev_mnt, "", flags | O_LARGEFILE, &def_blk_fops);
	if (IS_ERR(bdev_file)) {
		blkdev_put_no_open(bdev);
		return bdev_file;
	}
	ihold(BD_INODE(bdev));

	ret = bdev_open(bdev, mode, holder, hops, bdev_file);
	if (ret) {
		/* We failed to open the block device. Let ->release() know. */
		bdev_file->private_data = ERR_PTR(ret);
		fput(bdev_file);
		return ERR_PTR(ret);
	}
	return bdev_file;
```

- `alloc_file_pseudo_noaccount()` 在 bdev 伪文件系统的 vfsmount 上造一个 `file`(`FMODE_NOACCOUNT`,不计入全局 `nr_files`),其 `f_path` 直接指向 bdev inode;
- `ihold()` 先给 inode 一个引用,使 `bdev_open()` 期间 inode 不会被回收;
- 失败路径很巧妙:把 `ERR_PTR(ret)` 塞进 `private_data`,让随后的 `fput()` → `blkdev_release()` → `bdev_release()` 认出"这不是一次成功打开",从而只做 `blkdev_put_no_open()`。

`block/bdev.c:1057(blk_to_file_flags)`负责把 `BLK_OPEN_*` 反向翻译成 `O_*`:同时有读写 → `O_RDWR`;`BLK_OPEN_WRITE_IOCTL`(软盘的历史怪癖)→ `O_RDWR|O_WRONLY`;仅写 → `O_WRONLY`;`BLK_OPEN_NDELAY` → `O_NDELAY`。

### 4.3 `block/bdev.c:1153(bdev_release)`

```c
	if (IS_ERR(holder))
		goto put_no_open;

	if (atomic_read(&bdev->bd_openers) == 1)
		sync_blockdev(bdev);

	mutex_lock(&disk->open_mutex);
	bdev_yield_write_access(bdev_file);

	if (holder)
		bd_yield_claim(bdev_file);

	disk_flush_events(disk, DISK_EVENT_MEDIA_CHANGE);

	if (bdev_is_partition(bdev))
		blkdev_put_part(bdev);
	else
		blkdev_put_whole(bdev);
	mutex_unlock(&disk->open_mutex);

	module_put(disk->fops->owner);
put_no_open:
	blkdev_put_no_open(bdev);
```

- **提前同步**:`bd_openers == 1` 时先 `sync_blockdev()`,避免在持有 `open_mutex` 的情况下做可能长达数分钟的回写;
- `block/bdev.c:936(bdev_yield_write_access)`归还写配额:被 `bdev_yield_claim()` 标记为"未 claim"的 file 直接返回;否则按 `FMODE_WRITE_RESTRICTED`/`FMODE_WRITE` 减计数;
- `block/bdev.c:1139(bd_yield_claim)`只在 `private_data` 不是哨兵时才真正 `bd_end_claim()`;
- `disk_flush_events()` 触发一次事件检查,让 `eject(1)` 这类用户态命令导致的介质移除能被驱动感知;
- `block/bdev.c:852(blkdev_put_part)`/`block/bdev.c:761(blkdev_put_whole)` 递减打开计数,最后一个关闭者负责 `block/bdev.c:753(blkdev_flush_mapping)`(同步 + `kill_bdev()` + 回写 inode)。

与之配套的还有 `block/bdev.c:1206(bdev_yield_claim)`(只让出 claim、不关闭 file)与 `block/bdev.c:1238(bdev_fput)`(先让 claim 再 `fput()`)。后者很重要:`fput()` 是延迟执行的,如果不在 `fput()` 之前显式释放 claim,卸载模块/移除设备的等待方可能永远等不到 `bd_holder` 变空。

### 4.4 `block/bdev.c:627(bd_prepare_to_claim)`

```c
	struct block_device *whole = bdev_whole(bdev);

	if (WARN_ON_ONCE(!holder))
		return -EINVAL;
retry:
	mutex_lock(&bdev_lock);
	/* if someone else claimed, fail */
	if (!bd_may_claim(bdev, holder, hops)) {
		mutex_unlock(&bdev_lock);
		return -EBUSY;
	}

	/* if claiming is already in progress, wait for it to finish */
	if (whole->bd_claiming) {
		wait_queue_head_t *wq = __var_waitqueue(&whole->bd_claiming);
		DEFINE_WAIT(wait);

		prepare_to_wait(wq, &wait, TASK_UNINTERRUPTIBLE);
		mutex_unlock(&bdev_lock);
		schedule();
		finish_wait(wq, &wait);
		goto retry;
	}

	/* yay, all mine */
	whole->bd_claiming = holder;
	mutex_unlock(&bdev_lock);
	return 0;
```

`bd_claiming` 存在整盘上而不是分区上:claim 任意分区都会锁住整盘的协商通道,从而与其它分区扫描/独占打开互斥。等待使用 `__var_waitqueue()` 这种"把变量地址当等待队列"的轻量手法,唤醒方 `block/bdev.c:661(bd_clear_claiming)`用 `wake_up_var()`。

`block/bdev.c:679(bd_finish_claiming)`完成提交:`whole->bd_holders++`、`whole->bd_holder = bd_may_claim`(哨兵)、`bdev->bd_holders++`、在 `bd_holder_lock` 下写 `bd_holder`/`bd_holder_ops`,最后 `bd_clear_claiming()`。`block/bdev.c:718(bd_end_claim)`对称地递减,并在最后一个 holder 释放时清空 `bd_holder`,若设置了 `BD_WRITE_HOLDER` 还要 `disk_unblock_events()`。

### 4.5 `block/genhd.c:405(add_disk_final)`

```c
	static void add_disk_final(struct gendisk *disk)
	{
		struct device *ddev = disk_to_dev(disk);

		if (!(disk->flags & GENHD_FL_HIDDEN)) {
			bdev_add(disk->part0, ddev->devt);
			if (get_capacity(disk))
				disk_scan_partitions(disk, BLK_OPEN_READ);

			/*
			 * Announce the disk and partitions after all partitions are
			 * created. (for hidden disks uevents remain suppressed forever)
			 */
			dev_set_uevent_suppress(ddev, 0);
			disk_uevent(disk, KOBJ_ADD);
		}

		blk_apply_bdi_limits(disk->bdi, &disk->queue->limits);
		disk_add_events(disk);
		set_bit(GD_ADDED, &disk->state);
	}
```

这段代码体现了 add_disk 的"原子发布"思想:uevent 被压制到分区扫描完成之后,udev 收到 `KOBJ_ADD` 时 `/sys/block/sda/sda1` 已经存在,不会出现"用户态看到磁盘却看不到分区"的窗口。`hidden` 磁盘(如整盘被 dm 接管时的底层设备)则永远不发布,只通过 `slaves/` 暴露关系。

`blk_apply_bdi_limits()` 把队列限制同步到 bdi,供回写阈值计算;`set_bit(GD_ADDED)` 供 `disk_release()` 判断是否需要额外清理。

### 4.6 `block/genhd.c:697(__del_gendisk)`

```c
	disk_del_events(disk);

	/*
	 * Prevent new openers by unlinked the bdev inode.
	 */
	mutex_lock(&disk->open_mutex);
	xa_for_each(&disk->part_tbl, idx, part)
		bdev_unhash(part);
	mutex_unlock(&disk->open_mutex);

	/* Tell the file system to write back all dirty data ... */
	if (!test_bit(GD_DEAD, &disk->state))
		blk_report_disk_dead(disk, false);

	mutex_lock(&disk->open_mutex);
	start_drain = __blk_mark_disk_dead(disk);
	if (start_drain)
		blk_freeze_acquire_lock(q);
	xa_for_each_start(&disk->part_tbl, idx, part, 1)
		drop_partition(part);
	mutex_unlock(&disk->open_mutex);
```

顺序很讲究:**先摘哈希**(`bdev_unhash`),使并发 `open()` 拿到 `-ENXIO`;**再通知文件系统**(`blk_report_disk_dead` → `bdev_mark_dead`),让它回写脏页并失效缓存;**最后才 `drop_partition()`**,避免还有打开者的分区被过早释放。`block/genhd.c:660(__blk_mark_disk_dead)`会 `set_capacity(disk, 0)` 并 `blk_queue_start_drain()`,阻止新 I/O 越过 `bio_queue_enter()`。

### 4.7 `block/fops.c:757(blkdev_write_iter)`

```c
	if (bdev_read_only(bdev))
		return -EPERM;
	if (IS_SWAPFILE(bd_inode) && !is_hibernate_resume_dev(bd_inode->i_rdev))
		return -ETXTBSY;
	if (iocb->ki_pos >= size)
		return -ENOSPC;
	if ((iocb->ki_flags & (IOCB_NOWAIT | IOCB_DIRECT)) == IOCB_NOWAIT)
		return -EOPNOTSUPP;
	/* ... 截断到设备末尾、atomic 写校验 ... */
	if (iocb->ki_flags & IOCB_DIRECT) {
		ret = blkdev_direct_write(iocb, from);
		if (ret >= 0 && iov_iter_count(from)) {
			if (iocb->ki_flags & (IOCB_NOWAIT | IOCB_ATOMIC)) {
				if (!ret)
					ret = -EAGAIN;
				else if (!blkdev_dio_fua(iocb, bdev))
					need_sync = true;
			} else {
				ret2 = blkdev_buffered_write(iocb, from);
				ret = direct_write_fallback(iocb, from, ret, ret2);
				need_sync = true;
			}
		} else if (ret > 0 && !blkdev_dio_fua(iocb, bdev)) {
			need_sync = true;
		}
	} else {
		ret = blkdev_buffered_write(iocb, from);
		need_sync = true;
	}
```

- 只读设备 `-EPERM`;正在被 swapon/休眠使用的设备 `-ETXTBSY`;
- `IOCB_NOWAIT` 而非 `IOCB_DIRECT` 直接 `-EOPNOTSUPP`:缓冲写会在 `i_rwsem` 和回写上阻塞,无法兑现非阻塞语义;
- **DIO 短写回退**:直通写只能写到块边界,剩余部分转缓冲写(`direct_write_fallback()`);但 `NOWAIT`/`ATOMIC` 不允许回退,直接返回短写并让调用者重试;
- `need_sync` 决定最后是否 `generic_write_sync()`:只要没有用 `REQ_FUA`,O_DSYNC 语义就需要一次显式 flush。

`block/fops.c:707(blkdev_direct_write)`在提交 DIO 前先 `kiocb_invalidate_pages()` 打掉冲突的脏页缓存,完成后 `kiocb_invalidate_post_direct_write()`,保证 DIO 与缓冲 IO 的一致性。

### 4.8 `block/fops.c:409(blkdev_direct_IO)`

```c
	if (blkdev_dio_invalid(bdev, iocb, iter))
		return -EINVAL;

	/* HIPRI needs private as bio; HAS_METADATA keeps it as uio_meta */
	if ((iocb->ki_flags & IOCB_HIPRI) &&
	    (iocb->ki_flags & IOCB_HAS_METADATA))
		return -EOPNOTSUPP;
	/* ... 写流(write stream)选择 ... */
	nr_pages = bio_iov_vecs_to_alloc(iter, BIO_MAX_VECS + 1);
	if (likely(nr_pages <= BIO_MAX_VECS &&
		   !(iocb->ki_flags & IOCB_HAS_METADATA))) {
		if (is_sync_kiocb(iocb))
			return __blkdev_direct_IO_simple(iocb, iter, bdev,
							nr_pages);
		return __blkdev_direct_IO_async(iocb, iter, bdev, nr_pages);
	} else if (iocb->ki_flags & IOCB_ATOMIC) {
		return -EINVAL;
	}
	return __blkdev_direct_IO(iocb, iter, bdev, bio_max_segs(nr_pages));
```

三条路径的取舍标准是"**能否用一个 bio 装下**":

| 路径 | 条件 | 特点 |
| ---- | ---- | ---- |
| `block/fops.c:69(__blkdev_direct_IO_simple)` | 同步 + 单 bio | bio 在栈上(`DIO_INLINE_BIO_VECS = 4`),`submit_bio_wait()` 同步等待,无额外内存 |
| `block/fops.c:337(__blkdev_direct_IO_async)` | 异步 + 单 bio | `bio_iov_iter_set()` 直接引用用户 iovec,不做 `iov_iter_advance`,省一次拷贝 |
| `block/fops.c:190(__blkdev_direct_IO)` | 多 bio | 用 `blk_start_plug()` 批量提交,`blkdev_dio` 内嵌在第一个 bio 里,`dio->ref` 引用计数汇聚完成 |

`blkdev_dio_pool` 在 `block/fops.c:1029(blkdev_init)`中创建,`front_pad = offsetof(struct blkdev_dio, bio)`,因此 `container_of(bio, struct blkdev_dio, bio)` 成立:

```c
static __init int blkdev_init(void)
{
	return bioset_init(&blkdev_dio_pool, 4,
				offsetof(struct blkdev_dio, bio),
				BIOSET_NEED_BVECS|BIOSET_PERCPU_CACHE);
}
```

写操作的 op 由 `block/fops.c:43(dio_bio_write_op)`决定:`REQ_OP_WRITE | REQ_SYNC | REQ_IDLE`,若 `block/fops.c:29(blkdev_dio_fua)`为真再加 `REQ_FUA`——异步 DIO 无法回退到 `generic_write_sync()`,必须用 FUA;同步 DIO 仅在设备原生支持 FUA 时才用,否则交给后续 flush。

`block/fops.c:53(blkdev_dio_invalid)`只检查 `(pos | count) & (logical_block_size - 1)`:块设备不要求页对齐,只要求逻辑块对齐(用户可用 `statx` 的 `STATX_DIOALIGN` 查询,见 `block/bdev.c:1404(bdev_statx)`)。

### 4.9 `block/bdev.c:300(bdev_freeze)` 与 `block/bdev.c:341(bdev_thaw)`

```c
	mutex_lock(&bdev->bd_fsfreeze_mutex);

	/* A device being removed from its filesystem refuses freezes. */
	if (!atomic_inc_unless_negative(&bdev->bd_fsfreeze_count)) {
		mutex_unlock(&bdev->bd_fsfreeze_mutex);
		return -EBUSY;
	}
	if (atomic_read(&bdev->bd_fsfreeze_count) > 1) {
		mutex_unlock(&bdev->bd_fsfreeze_mutex);
		return 0;
	}

	mutex_lock(&bdev->bd_holder_lock);
	if (bdev->bd_holder_ops && bdev->bd_holder_ops->freeze) {
		error = bdev->bd_holder_ops->freeze(bdev);
		lockdep_assert_not_held(&bdev->bd_holder_lock);
	} else {
		mutex_unlock(&bdev->bd_holder_lock);
		error = sync_blockdev(bdev);
	}
```

`bd_fsfreeze_count` 是**符号编码**的:`>0` 冻结层数,`<0` 禁止冻结层数,`0` 空闲。于是:

- `atomic_inc_unless_negative()` 保证有 denier 时拒绝冻结(`-EBUSY`);
- 计数从 0 变 1 的那一次才真正调用 `->freeze()`(有 holder ops 时交给文件系统,否则只做 `sync_blockdev()`),嵌套冻结直接返回 0;
- `bdev_thaw()` 在计数降为 0 前保持正值,防止 thaw 过程中被 `bdev_deny_freeze()` 插入;
- `block/bdev.c:393(bdev_deny_freeze)`用 `atomic_dec_unless_positive()`,`block/bdev.c:405(bdev_allow_freeze)`再 `atomic_inc()` 复位。文件系统在增删成员设备期间用它保护 claim 不被冻结流程拆掉。

### 4.10 `block/fops.c:641(file_to_blk_mode)` 与 `block/fops.c:671(blkdev_open)`

```c
blk_mode_t file_to_blk_mode(struct file *file)
{
	blk_mode_t mode = 0;

	if (file->f_mode & FMODE_READ)
		mode |= BLK_OPEN_READ;
	if (file->f_mode & FMODE_WRITE)
		mode |= BLK_OPEN_WRITE;
	/*
	 * do_dentry_open() clears O_EXCL from f_flags, use file->private_data
	 * to determine whether the open was exclusive for already open files.
	 */
	if (file->private_data)
		mode |= BLK_OPEN_EXCL;
	else if (file->f_flags & O_EXCL)
		mode |= BLK_OPEN_EXCL;
	if (file->f_flags & O_NDELAY)
		mode |= BLK_OPEN_NDELAY;
	/* ... O_ACCMODE == O_RDWR|O_WRONLY → BLK_OPEN_WRITE_IOCTL ... */
	return mode;
}
```

这个函数既服务于"正在打开"的 file(此时 `f_flags` 里还有 `O_EXCL`),也服务于"已经打开"的 file(此时 `O_EXCL` 已被 `do_dentry_open()` 清掉,只能靠 `private_data` 判断)。`blkdev_open()` 在 `O_EXCL` 时提前把 `filp->private_data = filp`,正是为了配合后半段逻辑:

```c
static int blkdev_open(struct inode *inode, struct file *filp)
{
	struct block_device *bdev;
	blk_mode_t mode;
	int ret;

	mode = file_to_blk_mode(filp);
	/* Use the file as the holder. */
	if (mode & BLK_OPEN_EXCL)
		filp->private_data = filp;
	ret = bdev_permission(inode->i_rdev, mode, filp->private_data);
	if (ret)
		return ret;

	bdev = blkdev_get_no_open(inode->i_rdev, true);
	if (!bdev)
		return -ENXIO;

	if (bdev_can_atomic_write(bdev))
		filp->f_mode |= FMODE_CAN_ATOMIC_WRITE;
	if (blk_get_integrity(bdev->bd_disk))
		filp->f_mode |= FMODE_HAS_METADATA;

	ret = bdev_open(bdev, mode, filp->private_data, NULL, filp);
	if (ret)
		blkdev_put_no_open(bdev);
	return ret;
}
```

`hops` 传 `NULL`:用户态打开没有 holder 回调,设备的死亡/冻结只能由块层自己兜底(`sync_blockdev()`/`invalidate_bdev()`)。`FMODE_CAN_ATOMIC_WRITE`/`FMODE_HAS_METADATA` 则把队列能力透传给 VFS,供 `O_DIRECT` 的原子写与带元数据写路径判断。

### 4.11 `block/fops.c:925(blkdev_fallocate)` 与其余 `file_operations`

```c
	/* Fail if we don't recognize the flags. */
	if (mode & ~BLKDEV_FALLOC_FL_SUPPORTED)
		return -EOPNOTSUPP;
	/* ... 边界与逻辑块对齐检查 ... */
	inode_lock(inode);
	filemap_invalidate_lock(inode->i_mapping);

	switch (mode) {
	case FALLOC_FL_ZERO_RANGE:
	case FALLOC_FL_ZERO_RANGE | FALLOC_FL_KEEP_SIZE:
		flags = BLKDEV_ZERO_NOUNMAP;
		break;
	case FALLOC_FL_PUNCH_HOLE | FALLOC_FL_KEEP_SIZE:
		flags = BLKDEV_ZERO_NOFALLBACK;
		break;
	case FALLOC_FL_WRITE_ZEROES:
		flags = 0;
		break;
	default:
		error = -EOPNOTSUPP;
		goto fail;
	}

	error = truncate_bdev_range(bdev, file_to_blk_mode(file), start, end);
	if (error)
		goto fail;

	error = blkdev_issue_zeroout(bdev, start >> SECTOR_SHIFT,
				     len >> SECTOR_SHIFT, GFP_KERNEL, flags);
```

块设备**没有** `FIEMAP` 支持(`FS_IOC_FIEMAP` 会落到驱动的 `->ioctl` 或返回 `-ENOTTY`),`fallocate` 的三种模式全部落到 `blkdev_issue_zeroout()`,差别只在是否允许 unmap、是否允许回退到写零。`block/bdev.c:110(truncate_bdev_range)`负责在打洞前清掉对应范围的页缓存,非独占打开时会临时升级为独占 claim,避免把正在被文件系统使用的缓冲区丢弃。

其余操作:

| 方法 | 实现 | 说明 |
| ---- | ---- | ---- |
| `blkdev_llseek()` | `block/fops.c:599(blkdev_llseek)` | `fixed_size_llseek(file, offset, whence, i_size_read(bd_inode))`,以设备大小为上界 |
| `blkdev_fsync()` | `block/fops.c:610(blkdev_fsync)` | `file_write_and_wait_range()` + `blkdev_issue_flush()`;`-EOPNOTSUPP` 视为成功 |
| `blkdev_splice_read()` | `block/fops.c:909(blkdev_splice_read)` | 持 `i_rwsem` 共享锁后 `filemap_splice_read()`,与 `set_blocksize()` 互斥 |
| `blkdev_mmap_prepare()` | `block/fops.c:999(blkdev_mmap_prepare)` | 只读设备用 `generic_file_readonly_mmap_prepare()`,其余 `generic_file_mmap_prepare()` |
| `blkdev_uring_cmd()` | `block/ioctl.c:978(blkdev_uring_cmd)` | 仅支持 `BLOCK_URING_CMD_DISCARD` 与 `BLOCK_URING_CMD_ZONE_RESET_ALL` |
| `def_blk_fops` | `block/fops.c:1009(def_blk_fops)` | `.fop_flags = FOP_BUFFER_RASYNC | FOP_DONTCACHE`,前者允许缓冲读异步完成,后者禁止 drop-caches 式回收 |

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 作用 |
| ---- | ---- | ---- |
| `CONFIG_BLOCK` | `block/Kconfig:5` | 块层总开关;关闭后 `init_special_inode()` 不会给设备节点赋 `def_blk_fops`,块设备文件不可用 |
| `CONFIG_BLOCK_LEGACY_AUTOLOAD` | `block/Kconfig:29` | 允许通过访问设备节点按需加载模块。`blkdev_get_no_open()` 中的 `block/genhd.c:897(blk_request_module)`与 `block/genhd.c:880(blk_probe_dev)`都受它保护;关闭后未注册的设备号直接 `-ENXIO` |
| `CONFIG_BLK_DEV_WRITE_MOUNTED` | `block/Kconfig:77` | 默认 y。置 n 时 `bdev_allow_write_mounted` 初值为 false,`bdev_may_open()`/`bdev_claim_write_access()` 才会真正维护 `bd_writers` |
| `CONFIG_BLOCK_HOLDER_DEPRECATED` | `block/Kconfig:218` | 隐藏选项,仅供仍在使用 `block/holder.c:62(bd_link_disk_holder)`/`block/holder.c:138(bd_unlink_disk_holder)`的旧驱动(dm/md),新代码应改用 `blk_holder_ops` |
| `CONFIG_BUFFER_HEAD` | `init/Kconfig` | 决定 `def_blk_aops` 是 `buffer_head` 版(`block/fops.c:523(def_blk_aops)`)还是 iomap 版(`block/fops.c:582(def_blk_aops)`) |

### 5.2 启动参数与模块参数

- `bdev_allow_write_mounted=`:由 `block/bdev.c:1454(setup_bdev_allow_write_mounted)`解析,可覆盖 `CONFIG_BLK_DEV_WRITE_MOUNTED` 的默认值;
- `events_dfl_poll_msecs`:`block/disk-events.c:427(events_dfl_poll_msecs)` 的模块参数,设置磁盘事件轮询的默认间隔。

### 5.3 sysfs

`/sys/block/<disk>/` 由 `block/genhd.c:1346(disk_type)`的 `block/genhd.c:1255(disk_attr_groups)`提供:

| 属性 | 实现函数 | 说明 |
| ---- | -------- | ---- |
| `dev` / `size` / `range` / `ext_range` | `block/genhd.c:1060(part_size_show)`、`block/genhd.c:1017(disk_range_show)` | 设备号、容量(512B 扇区)、传统/扩展分区数 |
| `ro` / `removable` / `hidden` | `block/genhd.c:1052(disk_ro_show)` 等 | 只读、可移除、隐藏磁盘 |
| `alignment_offset` / `discard_alignment` | `block/genhd.c:1134(disk_alignment_offset_show)`/`block/genhd.c:1143(disk_discard_alignment_show)` | 对齐偏移 |
| `capability` | `block/genhd.c:1127(disk_capability_show)` | **已弃用**,读时打印警告并恒返回 0 |
| `stat` / `inflight` | `block/genhd.c:1066(part_stat_show)`、`block/genhd.c:1115(part_inflight_show)` | 与 `/proc/diskstats` 同源 |
| `badblocks` | `block/genhd.c:855(disk_badblocks_show)` | 仅当 `disk->bb` 非空时可见(`block/genhd.c:1240(disk_visible)`) |
| `diskseq` | `block/genhd.c:1152(diskseq_show)` | 与 uevent 中 `DISKSEQ=` 对应 |
| `partscan` | `block/genhd.c:1160(partscan_show)` | `disk_has_partscan()` 的结果 |
| `events` / `events_async` / `events_poll_msecs` | `block/disk-events.c:342(disk_events_show)` 起 | 事件能力与轮询间隔 |
| `holders/`、`slaves/` | `__add_disk()` 创建 | 谁占用了本设备、本设备由谁组成 |

分区 `/sys/block/<disk>/<part>/` 由 `part_type`(`block/partitions/core.c:266`)提供 `partition`、`start`、`size`、`ro`、`alignment_offset`、`discard_alignment`、`stat`、`inflight`,以及仅对"扩展分区"出现的 `whole_disk` 文件;`block/partitions/core.c:254(part_uevent)`额外输出 `PARTN=`、`PARTNAME=`、`PARTUUID=`。

### 5.4 /proc

| 文件 | 实现 | 内容 |
| ---- | ---- | ---- |
| `/proc/partitions` | `partitions_op` → `block/genhd.c:960(show_partition_start)` / `block/genhd.c:970(show_partition)` | `major minor #blocks name`,`#blocks` 是 `bdev_nr_sectors() >> 1`(1KB 块) |
| `/proc/diskstats` | `diskstats_op` → `block/genhd.c:1361(diskstats_show)` | 每个磁盘/分区一行,含读写/discard/flush 的次数、合并数、扇区数、毫秒数 |
| `/proc/devices` | `block/genhd.c:196(blkdev_show)` | 遍历 `major_names` 哈希表列出已注册的块主设备号 |
| `/proc/meminfo` 的 `Buffers` | `block/bdev.c:561(nr_blockdev_pages)` | 遍历 bdev 超级块的 inode 链表累加 `nrpages` |

三者均由 `block/genhd.c:1431(proc_genhd_init)`(module_init)创建,迭代器 `block/genhd.c:915(disk_seqf_start)`基于 `class_dev_iter` 遍历 `block_class` 中的 `disk_type` 设备。

### 5.5 ioctl

`block/ioctl.c:747(blkdev_ioctl)`是一个两级分发器:

1. **本函数直接处理**(数据结构在 compat 下不兼容):`HDIO_GETGEO`、`BLKPG`、`BLKRAGET`/`BLKFRAGET`、`BLKGETSIZE`、`BLKBSZGET`、`BLKBSZSET`、`BLKGETSIZE64`、`BLKTRACESETUP`;
2. **`blkdev_common_ioctl()`**(`block/ioctl.c:648(blkdev_common_ioctl)`)处理其余通用命令;
3. 返回 `-ENOIOCTLCMD` 时再转给 `bdev->bd_disk->fops->ioctl()`。

与 bdev 对象本身相关的命令:

| 命令 | 实现 | 说明 |
| ---- | ---- | ---- |
| `BLKBSZSET` | `block/ioctl.c:616(blkdev_bszset)` | 设置块大小。非独占打开时先独占打开一次再 `set_blocksize()`,避免与并发 IO 竞争 |
| `BLKROSET` | `block/ioctl.c:528(blkdev_roset)` | 置/清 `BD_READ_ONLY`,并调用驱动的 `->set_read_only()` |
| `BLKFLSBUF` | `block/ioctl.c:510(blkdev_flushbuf)` | 有 `->sync` 回调则交给文件系统,否则 `sync_blockdev()`;随后 `invalidate_bdev()` |
| `BLKGETSIZE64` | `blkdev_ioctl()` 内 `bdev_nr_bytes()` | 返回设备字节数 |
| `BLKGETDISKSEQ` | `blkdev_common_ioctl()` | 返回 `disk->diskseq` |
| `BLKRRPART` | `block/genhd.c:363(disk_scan_partitions)` | 重新扫描分区表,带 `BLK_OPEN_STRICT_SCAN` 以返回扫描错误 |

其余命令(discard/zeroout/zone/PR/crypto/trace)分别由 `block/ioctl.c`、`block/blk-zoned.c`、`block/blk-crypto.c` 等实现,详见 [07-block-partitions.md](./07-block-partitions.md) 与 [09-block-zoned.md](./09-block-zoned.md)。

### 5.6 ioprio

`block/ioprio.c` 只提供两个系统调用(`ioprio_set`/`ioprio_get`)和三个辅助函数:

- `block/ioprio.c:33(ioprio_check_cap)`:`IOPRIO_CLASS_RT` 需要 `CAP_SYS_ADMIN` 或 `CAP_SYS_NICE`;`IOPRIO_CLASS_BE`/`IDLE` 无权限要求;`IOPRIO_CLASS_NONE` 的 level 必须为 0;`IOPRIO_CLASS_INVALID` 直接 `-EINVAL`。类别常量定义在 `include/uapi/linux/ioprio.h:29(IOPRIO_CLASS_NONE)`;
- `block/ioprio.c:138(get_task_ioprio)`与 `block/ioprio.c:158(get_task_raw_ioprio)`:前者在 `io_context` 未设置 ioprio 时按 nice 值推导出 BE 类优先级,后者原样返回 `ioc->ioprio`(未设置则 `IOPRIO_DEFAULT`),用于区分"从未设置"与"显式设置为默认值";
- `block/ioprio.c:175(ioprio_best)`:`min(aprio, bprio)`,数值越小优先级越高,用于进程组/用户级查询时取最优值。

真正把 ioprio 变成调度决策的是 `blk-ioc.c` 的 `block/blk-ioc.c:244(set_task_ioprio)`与 bio 的 `bi_ioprio` 字段,由 [05-block-iosched.md](./05-block-iosched.md) 展开。

## 6. 与其他模块的交互

- **VFS**:块设备节点由 `fs/inode.c:2700(init_special_inode)`绑定 `def_blk_fops`;`file`/`inode`/页缓存的生命周期遵循 [17-vfs-file.md](../vfs/17-vfs-file.md) 与 [18-vfs-read-write.md](../vfs/18-vfs-read-write.md);缓冲读写最终落在 [35-mm-page-cache.md](../memory/35-mm-page-cache.md) 描述的 address_space 上。
- **iomap**:`block/fops.c:458(blkdev_iomap_begin)`把设备映射成单个 `IOMAP_MAPPED` 区间,缓冲写/回写复用 [12-fs-netfs-iomap.md](../fs/12-fs-netfs-iomap.md) 的 iomap 基础设施。
- **请求层**:`blkdev_direct_IO()` 构造 bio 后调用 `submit_bio()`,进入 [02-block-bio.md](./02-block-bio.md) 与 [03-block-blk-mq.md](./03-block-blk-mq.md) 的提交路径;`blk_register_queue()` 建立的 `queue/` 属性见 [04-block-queue-limits.md](./04-block-queue-limits.md)。
- **分区**:`disk_scan_partitions()` → `bdev_disk_changed()` → `add_partition()`,细节见 [07-block-partitions.md](./07-block-partitions.md)。
- **文件系统**:挂载时通过 `fs/super.c:1644(fs_bdev_file_open_by_dev)`传入 `fs/super.c:1588(fs_holder_ops)`,从而接收 `mark_dead`/`sync`/`freeze`/`thaw` 回调。
- **设备模型**:`gendisk` 内嵌 `struct device`,由 [23-driver-model.md](../driver/23-driver-model.md) 的 kobject/uevent 机制驱动 `block/genhd.c:342(disk_uevent)`与 `part_uevent()`。
- **字符设备**:`/dev/sda` 这样的设备节点本身是 devtmpfs 文件,与 [30-chardev.md](../driver/30-chardev.md) 描述的 cdev 机制并列(`S_IFBLK` 走 `def_blk_fops`,`S_IFCHR` 走 `def_chr_fops`)。
- **整体定位**:[00-block-overview.md](./00-block-overview.md)。

## 7. 参考资料

- `Documentation/block/blk-mq.rst`:blk-mq 的软件/硬件队列模型,解释 `blk_mq_alloc_disk()` 所建立的队列层次;
- `Documentation/block/writeback_cache_control.rst`:块设备页缓存回写控制(`/sys/block/<disk>/queue/` 下的 `write_cache`/`read_cache` 等);
- `Documentation/block/ioprio.rst`:ioprio 的用户态接口与类别语义;
- `Documentation/admin-guide/devices.txt`:已分配的主设备号列表(`Documentation/block/` 内亦引用);
- 本系列文档:[00-block-overview.md](./00-block-overview.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[05-block-iosched.md](./05-block-iosched.md)、[07-block-partitions.md](./07-block-partitions.md)、[09-block-zoned.md](./09-block-zoned.md)、[11-block-misc.md](./11-block-misc.md)。
