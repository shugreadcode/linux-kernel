# 11 辅助子模块:badblocks、disk events、SED Opal、bsg、IA ranges、错误注入、PM 与 debugfs

> **对应源码**:`block/badblocks.c`、`include/linux/badblocks.h`、`block/disk-events.c`、`block/sed-opal.c`、`block/opal_proto.h`、`include/linux/sed-opal.h`、`include/uapi/linux/sed-opal.h`、`block/bsg.c`、`block/bsg-lib.c`、`include/linux/bsg.h`、`include/linux/bsg-lib.h`、`block/blk-ia-ranges.c`、`block/error-injection.c`、`block/error-injection.h`、`block/blk-pm.c`、`block/blk-pm.h`、`include/linux/blk-pm.h`、`block/blk-mq-sysfs.c`、`block/blk-mq-debugfs.c`、`block/blk-mq-debugfs.h`、`block/blk-timeout.c`、`block/blk-core.c`(故障注入属性)
> **内核版本**:v7.3.9

## 1. 概述

除了 bio 提交、blk-mq 与 I/O 调度器这些核心路径,`block/` 目录下还有一组「辅助子模块」。它们各管一件事:记录坏扇区区间(badblocks)、轮询可移动介质的换盘/弹出事件(disk events)、通过 TCG Opal 协议管理自加密硬盘(SED Opal)、给用户态提供 SCSI 透传字符设备(bsg)、描述多执行器硬盘的独立访问范围(IA ranges)、提供可配置的错误注入与经典的 fault injection 接口、配合 runtime PM 让队列在设备挂起期间只放行 PM 请求,以及把 blk-mq 的内部状态导出到 sysfs/debugfs。这些模块几乎都挂在 `struct gendisk` 或 `struct request_queue` 上,由 `__add_disk()` → `block/blk-sysfs.c:950(blk_register_queue)` 统一注册;它们彼此之间基本不互相调用,但都是驱动开发与故障诊断时最常接触的接口。本篇按子模块组织 §2/§3/§4,每节内再按子模块分小节。

| 子模块 | 核心源码 | Kconfig | 用户接口 |
| --- | --- | --- | --- |
| badblocks | `block/badblocks.c` | 无(始终编译) | `/sys/block/<dev>/badblocks` |
| disk events | `block/disk-events.c` | 无 | `/sys/block/<dev>/events*`、`block.events_dfl_poll_msecs` |
| SED Opal | `block/sed-opal.c` | `BLK_SED_OPAL` | `IOC_OPAL_*` ioctl(由 sd/nvme 驱动分发) |
| bsg | `block/bsg.c`、`block/bsg-lib.c` | `BLK_DEV_BSG_COMMON`、`BLK_DEV_BSGLIB` | `/dev/bsg/<name>`:SG_IO / io_uring |
| IA ranges | `block/blk-ia-ranges.c` | 无 | `/sys/block/<dev>/queue/independent_access_ranges/` |
| 错误注入 | `block/error-injection.c`、`block/blk-timeout.c`、`block/blk-core.c` | `BLK_ERROR_INJECTION`、`FAIL_MAKE_REQUEST`、`FAIL_IO_TIMEOUT` | debugfs `error_injection`、`fail_*`;sysfs `make-it-fail`、`io-timeout-fail` |
| PM | `block/blk-pm.c` | `BLK_PM` | 由驱动调用,无直接用户接口 |
| mq sysfs / debugfs | `block/blk-mq-sysfs.c`、`block/blk-mq-debugfs.c` | `BLK_DEBUG_FS`(debugfs) | `/sys/block/<dev>/mq/`、`/sys/kernel/debug/block/<dev>/` |

## 2. 关键数据结构

### 2.1 badblocks:单页坏块表

`struct badblocks`(`include/linux/badblocks.h:28(struct badblocks)`):

| 字段 | 含义 |
| --- | --- |
| `dev` | `devm_init_badblocks()` 设置的宿主设备,决定 `page` 用 `devm_kfree` 还是 `kfree` 释放 |
| `count` | 表中已排序的坏块区间数,上限 `MAX_BADBLOCKS` = `PAGE_SIZE/8` = 512 |
| `unacked_exist` | 可能存在「未确认(acknowledged)」区间;只有读操作确认全部已确认后才清零 |
| `shift` | 扇区→块大小的移位;`-1` 表示禁用,`0` 表示按扇区记录 |
| `page` | 指向一页内存的 `u64 *`,每个元素是一条区间记录 |
| `changed` | 表被修改过;`ack_all_badblocks()` 据此拒绝确认 |
| `lock` | `seqlock_t`:写者(set/clear)独占,读者(check/show)乐观重试 |
| `sector`/`size` | 仅由 md 记录超级块中坏块日志的位置(`drivers/md/md.c:2216(super_1_sync)`),badblocks.c 自身不使用 |

每条记录是一个 64 位整数,由 `include/linux/badblocks.h:19(BB_MAKE)` 打包:低 9 位存「长度 − 1」(`BB_LEN_MASK`,所以单条区间最长 `BB_MAX_LEN` = 512 扇区),中间 54 位是起始扇区(`BB_OFFSET`,可寻址 8 EiB),最高位是 acknowledged 标志(`BB_ACK`)。本版本采用单页设计(旧版的 `pages[]/page_lens[]` 多页数组已经不存在),因此表的硬上限是 512 条区间,`_badblocks_set()` 必须尽量合并相邻区间来节省槽位。`struct badblocks_context`(`include/linux/badblocks.h:45(struct badblocks_context)`)是 set/clear/check 过程中描述「当前正在处理的那一段」的栈上结构:`start`、`len`、`ack`。

### 2.2 disk events

`struct disk_events`(`block/disk-events.c:10(struct disk_events)`)是私有结构,只通过 `gendisk->ev` 访问:

| 字段 | 含义 |
| --- | --- |
| `node`/`disk` | 全局链表 `disk_events` 的挂接点与所属 `gendisk` |
| `lock` | 保护 `block`/`pending`/`clearing`/`poll_msecs` 的自旋锁 |
| `block_mutex`/`block` | 事件阻塞深度;`block > 0` 时不得轮询,首个阻塞者负责 `cancel_delayed_work_sync` |
| `pending` | 已被驱动报告、尚未被 `disk_clear_events()` 取走的事件 |
| `clearing` | 已调度、尚未传给驱动 `->check_events()` 的「请清除」掩码 |
| `poll_msecs` | 每盘轮询间隔,`-1` 表示使用系统默认 |
| `dwork` | `delayed_work`,跑在 `system_freezable_power_efficient_wq` 上 |

驱动侧通过 `struct gendisk` 的三个字段声明能力(`include/linux/blkdev.h:155(events)`):`events` 是支持的事件位(`DISK_EVENT_MEDIA_CHANGE` / `DISK_EVENT_EJECT_REQUEST`,`include/linux/blkdev.h:96(DISK_EVENT_MEDIA_CHANGE)`),`event_flags` 是处理方式(`DISK_EVENT_FLAG_POLL` 即使未设置轮询间隔也轮询、`DISK_EVENT_FLAG_UEVENT` 转发给 udev、`DISK_EVENT_FLAG_BLOCK_ON_EXCL_WRITE` 被独占写打开时停止轮询,`include/linux/blkdev.h:102(DISK_EVENT_FLAG_POLL)`),`fops->check_events` 是驱动的探测回调(`include/linux/blkdev.h:1582(check_events)`)。

### 2.3 SED Opal

- `struct opal_step`(`block/sed-opal.c:38(struct opal_step)`):`{ int (*fn)(struct opal_dev *, void *data); void *data; }`。每个 Opal 操作(加锁、改口令、激活……)都被描述成一张 `opal_step` 数组,`execute_steps()` 逐个执行;这正是 Opal 代码「表驱动」的核心。
- `struct opal_dev`(`block/sed-opal.c:82(struct opal_dev)`):`data` + `send_recv` 是驱动提供的传输层回调(`include/linux/sed-opal.h:19(sec_send_recv)`,SCSI 用 SECURITY PROTOCOL IN/OUT,NVMe 用 Admin Security Send/Recv);`comid` 是从 Discovery 0 得到的通信 ID;`hsn`/`tsn` 是当前会话的 host/TPer 会话号;`cmd`/`resp` 是两个 `IO_BUFFER_LENGTH`(2048 字节)缓冲;`parsed` 是解析后的响应 token;`prev_data`/`prev_d_len` 暂存上一步读到的数据;`unlk_lst` 记录 `IOC_OPAL_SAVE` 保存的解锁信息,供 S3 唤醒后重新解锁;`flags` 保存 `OPAL_FL_*` 能力位(`include/uapi/linux/sed-opal.h:186(OPAL_FL_SUPPORTED)`)。
- 协议常量在 `block/opal_proto.h`:`enum opal_uid`(`block/opal_proto.h:101(enum opal_uid)`)列出 Admin SP / Locking SP / SID / Admin1 / User1.. / PSID 等对象的 8 字节 UID,`enum opal_method`(`block/opal_proto.h:142(enum opal_method)`)列出 STARTSESSION/REVERT/ACTIVATE/GET/SET 等方法名,`enum opal_token`(`block/opal_proto.h:162(enum opal_token)`)是数据流编码中的 token,`struct opal_header`(`block/opal_proto.h:271(struct opal_header)`)是 compacket/packet/subpacket 三层头。
- 用户态 ABI 在 `include/uapi/linux/sed-opal.h`:`struct opal_key`(`include/uapi/linux/sed-opal.h:57(struct opal_key)`)描述 `{lr, key_len, key_type, key[]}`,`key_type` 为 `OPAL_KEYRING` 时表示口令来自内核 keyring;`opal_session_info`、`opal_lock_unlock`、`opal_new_pw`、`opal_lr_act` 等都以 `opal_key` 为成员;ioctl 号从 `IOC_OPAL_SAVE`(`include/uapi/linux/sed-opal.h:222(IOC_OPAL_SAVE)`)到 `IOC_OPAL_STACK_RESET`,magic 均为 `'p'`。

### 2.4 bsg

bsg 分两层:

- 字符设备层 `struct bsg_device`(`block/bsg.c:24(struct bsg_device)`):`queue`(所属 `request_queue`)、内嵌 `device` + `cdev`、`max_queue`/`timeout`/`reserved_size`(兼容 sg 的可调参数),以及两个回调指针 `sg_io_fn`/`uring_cmd_fn`(类型见 `include/linux/bsg.h:12(bsg_sg_io_fn)`)。通常一个 `request_queue` 对应一个 `bsg_device`。
- 传输库层:`struct bsg_set`(`block/bsg-lib.c:21(struct bsg_set)`)内嵌 `blk_mq_tag_set`,并记录 `bd`、`job_fn`、`timeout_fn`、`reply_len`;`struct bsg_job`(`include/linux/bsg-lib.h:29(struct bsg_job)`)作为 request 的 PDU,含 `request`/`reply` 缓冲、`request_payload`/`reply_payload` 两个 `bsg_buffer`(scatterlist)、`result`、`reply_payload_rcv_len`、`kref` 以及驱动私有区 `dd_data`。

### 2.5 IA ranges

`struct blk_independent_access_range`(`include/linux/blkdev.h:475(struct blk_independent_access_range)`)只有 `kobj`、`sector`、`nr_sectors` 三个字段;`struct blk_independent_access_ranges`(`include/linux/blkdev.h:481(struct blk_independent_access_ranges)`)是变长容器:`kobj`、`sysfs_registered`、`nr_ia_ranges`、柔性数组 `ia_range[]`。它挂在 `gendisk->ia_ranges`(`include/linux/blkdev.h:227(ia_ranges)`),语义约束写在注释里:各范围不得重叠、不得有空洞、必须覆盖整个磁盘容量。

### 2.6 错误注入与故障注入

- `struct blk_error_inject`(`block/error-injection.c:12(struct blk_error_inject)`):一条注入规则,含 `start`/`end` 扇区区间、`op`(`enum req_op`)、`status`(`blk_status_t`)、`chance`(每 1/chance 概率触发一次)。所有规则通过 `disk->error_injection_list`(`include/linux/blkdev.h:231` 的 `error_injection_list`)挂在 gendisk 上,受 `error_injection_lock` 保护,读侧用 RCU。
- 静态键 `blk_error_injection_enabled`(`block/error-injection.h:7(blk_error_injection_enabled)`)和 `gendisk->state` 的 `GD_ERROR_INJECT` 位(`include/linux/blkdev.h:177(GD_ERROR_INJECT)`):前者让全局没有任何规则时 `blk_error_inject()` 内联为一条 jump label,后者让「有其它盘配置了规则」时本盘仍能快速跳过。
- fault injection 属性:`fail_make_request`(`block/blk-core.c:541(fail_make_request)`)配合 `block_device` 的 `BD_MAKE_IT_FAIL` 标志;`fail_io_timeout`(`block/blk-timeout.c:15(fail_io_timeout)`)配合队列标志 `QUEUE_FLAG_FAIL_IO`(`include/linux/blkdev.h:667(QUEUE_FLAG_FAIL_IO)`)。

### 2.7 PM

`struct request_queue` 中与 runtime PM 相关的字段(均只在 `CONFIG_PM` 下存在):`dev`(队列所属设备,`q->dev` 为 NULL 表示不参与)、`rpm_status`(`include/linux/blkdev.h:541(rpm_status)`,取 `RPM_ACTIVE`/`RPM_SUSPENDING`/`RPM_SUSPENDED`/`RPM_RESUMING`)、`pm_only`(`include/linux/blkdev.h:548(pm_only)`,计数器,非零时只有带 `RQF_PM` 的请求才能进入队列)。请求侧 `RQF_PM`(`include/linux/blk-mq.h:79(RQF_PM)`)由 `BLK_MQ_REQ_PM`(`include/linux/blk-mq.h:766(BLK_MQ_REQ_PM)`)分配标志转化而来。

### 2.8 blk-mq sysfs 与 debugfs

- sysfs:`q->mq_kobj`(名为 `mq`)、每个 `blk_mq_hw_ctx` 的 `kobj`(名为 `<queue_num>`)、每个 `blk_mq_ctx` 的 `kobj`(名为 `cpu<N>`)。属性表 `default_hw_ctx_attrs`(`block/blk-mq-sysfs.c:117`)只有 `nr_tags`、`nr_reserved_tags`、`cpu_list` 三个只读项;`cpu<N>` 目录本身没有属性(`blk_mq_ctx_ktype` 只定义了 release)。
- debugfs:`struct blk_mq_debugfs_attr`(`block/blk-mq-debugfs.h:11(struct blk_mq_debugfs_attr)`)用 `{name, mode, show, write, seq_ops}` 描述一个文件,`show` 与 `seq_ops` 二选一;`debugfs_create_file_aux()` 把 attr 与 data 分别存进 inode->i_private 与 file 的 aux 指针。队列级属性表 `blk_mq_debugfs_queue_attrs`(`block/blk-mq-debugfs.c:155(blk_mq_debugfs_queue_attrs)`)、hctx 级 `blk_mq_debugfs_hctx_attrs`(`block/blk-mq-debugfs.c:601(blk_mq_debugfs_hctx_attrs)`)、ctx 级 `blk_mq_debugfs_ctx_attrs`(`block/blk-mq-debugfs.c:617(blk_mq_debugfs_ctx_attrs)`)。

## 3. 核心流程

### 3.1 badblocks:set / clear / check

`badblocks_set()`(`block/badblocks.c:1341(badblocks_set)`)只是 `_badblocks_set()` 的薄封装。真正的算法在 `block/badblocks.c:839(_badblocks_set)` 中:先按 `bb->shift` 把起始扇区向下、结束扇区向上对齐(宁可多标不可漏标),取写 seqlock,然后把待设置区间 `S` 从头到尾切成小段循环处理,每段只面对一个「起点 ≤ 当前段起点」的已有区间 `E = p[prev]`:

```mermaid
flowchart TD
    A["re_insert: bad.start = s, bad.len = sectors"] --> E{表已满?}
    E -- 是 --> OUT
    E -- 否 --> F{表为空?}
    F -- 是 --> G["insert_at(bb, 0)"] --> UPD
    F -- 否 --> H["prev = prev_badblocks(hint): 先 prev_by_hint 快路径, 再二分"]
    H --> I{"prev < 0 ?"}
    I -- 是 --> J["截到 p[0] 起点前, insert_at(bb, 0)"] --> UPD
    I -- 否 --> K{can_combine_front?}
    K -- 是 --> L["front_combine(prev, prev-1), count--"] --> UPD
    K -- 否 --> M{can_merge_front?}
    M -- 是 --> N["front_merge 并入 p[prev]"] --> UPD
    M -- 否 --> O{overlap_front?}
    O -- 是 --> P{can_front_overwrite?}
    P -- 是 --> Q["front_overwrite, count += extra, 再试 combine"] --> UPD
    P -- 否 --> R{"extra > 0 ?"}
    R -- 是 --> OUT
    R -- 否 --> S1["跳过与 p[prev] 重叠的部分"] --> UPD
    O -- 否 --> T["若与 p[prev+1] 重叠则截短, insert_at(prev+1)"] --> UPD
    UPD["update_sectors: s += len, sectors -= len"] --> U{"sectors > 0 ?"}
    U -- 是 --> A
    U -- 否 --> V["try_adjacent_combine: 尾部向后合并"] --> OUT
    OUT["out: set_changed; 更新 unacked_exist; 解锁"]
```

语义要点:`can_merge_front()`(`block/badblocks.c:534(can_merge_front)`)要求 ack 值相同且(重叠或相邻且合并后 ≤ `BB_MAX_LEN`);`can_front_overwrite()`(`block/badblocks.c:673(can_front_overwrite)`)只允许「新段 ack ≥ 旧段 ack」的覆盖(即 acked 可覆盖 unacked,反之拒绝,拒绝的那段直接跳过不算失败),并预先算出需要额外分裂出的槽位数 `extra`(0/1/2),表装不下就返回 false;`prev_badblocks()`(`block/badblocks.c:481(prev_badblocks)`)优先用上一轮的 `hint` 走 `prev_by_hint()` 快路径,避免每段都二分。只有全部区间都设置成功才返回 true,部分成功也算失败(但已写入的部分不会回滚)。

`_badblocks_clear()`(`block/badblocks.c:1049(_badblocks_clear)`)结构相同但更简单:对齐方向相反(起点向上、终点向下),每轮只处理与 `p[prev]` 前向重叠的部分——完全覆盖则删除整条(`front_clear` 置 `deleted`)、覆盖头部/尾部则收缩、命中中间则 `front_splitting_clear()`(`block/badblocks.c:1031(front_splitting_clear)`)把区间一分为二(表满时放弃分裂,视为成功跳过)。`badblocks_check()`(`block/badblocks.c:1298(badblocks_check)`)用 `read_seqbegin`/`read_seqretry` 乐观读,`_badblocks_check()`(`block/badblocks.c:1186(_badblocks_check)`)返回 0/1/−1 分别表示无坏块/全部已确认/含未确认,并通过 `first_bad`/`bad_sectors` 带回第一个重叠区间(返回的是整条 `p[prev]` 的起点与长度,可能比查询范围更大);调用者(md 的 `is_badblock`、nvdimm pmem 的 DAX 路径、null_blk)据此避免向坏扇区发放读请求或把读失败映射为 `EHWPOISON`。

### 3.2 disk events 生命周期

```text
add_disk_fwnode()                           block/genhd.c:588(add_disk_fwnode)
  ├─ __add_disk()                            block/genhd.c:427(__add_disk)
  │    └─ disk_alloc_events()                block/disk-events.c:433(disk_alloc_events)
  │         仅当 fops->check_events && disk->events; block=1, poll_msecs=-1, INIT_DELAYED_WORK
  └─ add_disk_final()                        block/genhd.c:405(add_disk_final)
       └─ disk_add_events()                  block/disk-events.c:458(disk_add_events)
            挂入全局 disk_events 链表; __disk_unblock_events(check_now=true) 触发首次检查
            └─ queue_delayed_work(..., 0) ──► disk_events_workfn()   :308
                 └─ disk_check_events()      :184
                      ├─ events = disk->fops->check_events(disk, clearing)   (如 sd_check_events)
                      ├─ ev->pending |= 新事件; *clearing_ptr &= ~clearing
                      ├─ 若未阻塞且间隔非 0 → 重新 queue_delayed_work(intv) 轮询
                      ├─ MEDIA_CHANGE → inc_diskseq()
                      └─ DISK_EVENT_FLAG_UEVENT → disk_event_uevent() 发 KOBJ_CHANGE
__del_gendisk()                              block/genhd.c:697(__del_gendisk)
  └─ disk_del_events()                       block/disk-events.c:474(disk_del_events): block + 摘链
disk_release()                               block/genhd.c:1280(disk_release)
  └─ disk_release_events()                   block/disk-events.c:485(disk_release_events): kfree
```

轮询间隔由 `disk_events_poll_jiffies()`(`block/disk-events.c:41(disk_events_poll_jiffies)`)决定:每盘 `ev->poll_msecs ≥ 0` 时用它;否则仅当设置了 `DISK_EVENT_FLAG_POLL` 才用系统默认 `events_dfl_poll_msecs`(默认 0,即不轮询)。同步路径 `disk_clear_events()`(`block/disk-events.c:227(disk_clear_events)`)先 `disk_block_events()` 取消在途 work,再直接调用一次 `disk_check_events()`,然后取出并清掉 `ev->pending & mask`;`disk_check_media_change()`(`block/disk-events.c:272(disk_check_media_change)`)在发现 `MEDIA_CHANGE` 时置 `GD_NEED_PART_SCAN` 并返回 true,SCSI sd/sr、floppy 等驱动的 `->open`/重验证路径(如 `drivers/scsi/sd.c:1580(sd_need_revalidate)`、`drivers/scsi/sr.c:495(sr_block_open)`)据此重扫分区。打开/关闭块设备时 `bdev_open()`(`block/bdev.c:971(bdev_open)`)会先 `disk_block_events()`、结束再 `disk_unblock_events()`;若盘带 `DISK_EVENT_FLAG_BLOCK_ON_EXCL_WRITE` 且本次是首个写持有者,则保持阻塞直到最后一个写持有者释放。`bdev_release()`(`block/bdev.c:1153(bdev_release)`)最后调用 `disk_flush_events(disk, DISK_EVENT_MEDIA_CHANGE)`,让弹出命令后的介质移除能被及时探测。

### 3.3 SED Opal:Discovery、会话与步骤表

```mermaid
sequenceDiagram
    participant U as 用户态(sedcli / sed-op-cli)
    participant D as sd_ioctl / nvme_ctrl_ioctl
    participant S as sed_ioctl()
    participant E as execute_steps()
    participant T as 设备 TPer
    U->>D: ioctl(IOC_OPAL_LOCK_UNLOCK, struct opal_lock_unlock)
    D->>S: is_sed_ioctl(cmd) → sed_ioctl(opal_dev, cmd, arg)
    S->>S: capable(CAP_SYS_ADMIN); memdup_user(); opal_lock_unlock()
    S->>E: execute_steps(unlock_steps[], 3)
    E->>T: opal_discovery0_step(): Security Protocol In, comid=0x0001
    T-->>E: TPer/Locking/Geometry 特征 → dev.flags 与 dev.comid
    E->>T: start_auth_opal_session(): STARTSESSION(hsn=0x41, SP, HostChallenge)
    T-->>E: hsn/tsn → start_opal_session_cont() 校验并保存
    E->>T: lock_unlock_locking_range(): SET(ReadLocked, WriteLocked)
    E->>T: end_opal_session(): ENDOFSESSION, hsn=tsn=0
    E-->>S: 0(任一步失败且 state 非零时 end_opal_session_error())
    S-->>U: 0
```

- 初始化:`init_opal_dev()`(`block/sed-opal.c:2598(init_opal_dev)`)分配 `opal_dev` 与两个 2048 字节缓冲,`check_opal_support()`(`block/sed-opal.c:2559(check_opal_support)`)调用 `opal_discovery0_step()`(`block/sed-opal.c:688(opal_discovery0_step)`),由 `opal_discovery0_end()`(`block/sed-opal.c:571(opal_discovery0_end)`)解析 Level 0 Discovery 响应:`check_tper()` 要求支持同步会话,`check_lcksuppt()`/`check_locked()` 等填充 `OPAL_FL_*`,并从 OPAL V100/V200 特征页取出 `comid`。SD 在 `sd_probe()`(`drivers/scsi/sd.c:4006(sd_probe)`)检测到设备报告 security 特征时调用;NVMe 在 `nvme_configure_opal()`(`drivers/nvme/host/core.c:2688(nvme_configure_opal)`)中按 `OACS` 安全支持位调用。
- 传输:每个步骤先用 `cmd_start()`(`block/sed-opal.c:1195(cmd_start)`)写入 `CALL UID METHOD [`,再由步骤函数用 `add_token_*()` 追加参数,`finalize_and_send()`(`block/sed-opal.c:1262(finalize_and_send)`)调用 `cmd_finalize()`(`block/sed-opal.c:851(cmd_finalize)`)补上 `ENDLIST ENDOFDATA [0 0 0 ]`、填 hsn/tsn 与三层长度并 4 字节对齐,然后 `opal_send_recv()`(`block/sed-opal.c:497(opal_send_recv)`)→ `opal_send_cmd()` / `opal_recv_cmd()` / `opal_recv_check()`(后者在 `outstandingData` 置位时继续接收),最后调用该步骤的 `cont` 回调(通常 `parse_and_check_status`)解析方法状态。
- 口令:`opal_get_key()`(`block/sed-opal.c:339(opal_get_key)`)对 `OPAL_KEYRING` 类型调用 `read_sed_opal_key()`(`block/sed-opal.c:308(read_sed_opal_key)`)从 `sed_opal_init()`(`block/sed-opal.c:3703(sed_opal_init)`,`late_initcall`)创建的 `.sed_opal_keyring` 中读 `opal-boot-pin`;该 keyring 初值来自 pSeries PLPKS(`sed_read_key`,`CONFIG_PSERIES_PLPKS_SED`)或空。`opal_set_new_pw()`(`block/sed-opal.c:3173(opal_set_new_pw)`)成功后把新口令写回 keyring。
- 挂起恢复:`IOC_OPAL_SAVE` 把 `opal_lock_unlock` 存入 `dev->unlk_lst`(`opal_save`,`block/sed-opal.c:2805(opal_save)`),驱动 `->resume` 时调用 `opal_unlock_from_suspend()`(`block/sed-opal.c:3259(opal_unlock_from_suspend)`)重新解锁所有 LR 并补 `MBR Done`。

### 3.4 bsg:注册与两条 SG_IO 路径

```text
启动:  bsg_init()  block/bsg.c:284(bsg_init)   (device_initcall)
        class_register("bsg"); alloc_chrdev_region("bsg", 1<<MINORBITS) → bsg_major
注册:  scsi_sysfs_add_sdev() drivers/scsi/scsi_sysfs.c:1401  ──► scsi_bsg_register_queue()  drivers/scsi/scsi_bsg.c:285
        fc/iscsi/sas/ufs 传输驱动 ──► bsg_setup_queue()  block/bsg-lib.c:367(bsg_setup_queue)
        └─ bsg_register_queue(q, parent, name, sg_io_fn, uring_cmd_fn)   block/bsg.c:221
             ida 分配次设备号; device_initialize + cdev_device_add → /dev/bsg/<name>
             sysfs_create_link(&disk->queue_kobj, ..., "bsg") → /sys/block/<dev>/queue/bsg

路径 A(SCSI 命令,sg_io_fn = scsi_bsg_sg_io_fn):
  ioctl(SG_IO) → bsg_ioctl() block/bsg.c:106 → bsg_sg_io() :59 → bd->sg_io_fn(q, &hdr, write, timeout)
  → scsi_alloc_request(REQ_OP_DRV_IN/OUT) + blk_rq_map_user + blk_execute_rq + 回填 sg_io_v4

路径 B(传输协议,sg_io_fn = bsg_transport_sg_io_fn  block/bsg-lib.c:29):
  bsg_sg_io() → 校验 BSG_SUB_PROTOCOL_SCSI_TRANSPORT、CAP_SYS_RAWIO
  → blk_mq_alloc_request → job = blk_mq_rq_to_pdu(rq), memdup_user(request)
  → blk_execute_rq()  block/blk-mq.c:1498
       → bsg_queue_rq()  :275 → bsg_prepare_job()  :235 (sg 列表、kref、get_device)
       → bset->job_fn(job)   ← 传输驱动的分发函数(如 fc_bsg_dispatch、ufs_bsg_request)
       ← 驱动完成后 bsg_job_done()  :192 → blk_mq_complete_request → bsg_complete()  :208
       → bsg_job_put() → bsg_teardown_job()  :159 → blk_mq_end_request(BLK_STS_OK)
  ← 把 job->result / reply 复制回 sg_io_v4(device_status、transport_status、response)
```

`bsg_ioctl()` 同时兼容 sg 的 `SG_GET/SET_COMMAND_Q`、`SG_SET/GET_TIMEOUT`、`SG_GET/SET_RESERVED_SIZE` 等,但 `SCSI_IOCTL_SEND_COMMAND` 直接返回 `-EINVAL`。`bsg_uring_cmd()`(`block/bsg.c:175(bsg_uring_cmd)`)要求 io_uring 以大 SQE/CQE(`IO_URING_F_SQE128|IO_URING_F_CQE32`)提交(`bsg_check_uring_features`,`block/bsg.c:166(bsg_check_uring_features)`),再转给队列注册的 `uring_cmd_fn`;SCSI 的实现是 `scsi_bsg_uring_cmd()`(`drivers/scsi/scsi_bsg.c:102(scsi_bsg_uring_cmd)`),传输库路径不提供该回调(`bsg_setup_queue` 传 NULL)。

### 3.5 IA ranges:从 VPD 页到 sysfs

```text
sd_revalidate_disk → sd_read_cpr()  drivers/scsi/sd.c:3593(sd_read_cpr)
  读 SCSI VPD页 0xB9(Concurrent Positioning Ranges),每 32 字节一条,最多 256 条;只有 1 条时视为普通盘
  └─ disk_alloc_independent_access_ranges(disk, n)  block/blk-ia-ranges.c:262
  └─ 填 ia_range[i].sector / nr_sectors
  └─ disk_set_independent_access_ranges(disk, iars)  block/blk-ia-ranges.c:285
       ├─ disk_check_ia_ranges(): 依次从 sector=0 找覆盖该扇区的范围并交换到第 i 位(原地按 LBA 排序),
       │   同时保证无空洞、无重叠;最后要求总和 == get_capacity(disk),否则丢弃
       ├─ disk_ia_ranges_changed(): 与旧表逐项比较,相同则释放新表直接返回
       ├─ disk_unregister_independent_access_ranges(): 删除旧 sysfs
       └─ 若队列已注册(blk_queue_registered)→ disk_register_independent_access_ranges(): 建立 kobject 树
```

注册时机有二:设备首次 `blk_register_queue()`(`block/blk-sysfs.c:950(blk_register_queue)`,调用点在第 983 行)以及之后每次重验证;注销由 `__del_gendisk()`(`block/genhd.c:697(__del_gendisk)`)调用 `blk_unregister_queue()`(`block/blk-sysfs.c:1036(blk_unregister_queue)`)完成。kobject 父节点是 `disk->queue_kobj`,因此路径是 `/sys/block/<dev>/queue/independent_access_ranges/<N>/{sector,nr_sectors}`。使用者目前只有 bfq:`bfq_init_queue()`(`block/bfq-iosched.c:7196(bfq_init_queue)`)把各范围起点复制为 `bfqd->sector[]`,把请求数据按执行器分组以减少寻道(上限 `BFQ_MAX_ACTUATORS`)。

### 3.6 错误注入与故障注入的三条路径

```text
(1) 可配置错误注入  CONFIG_BLK_ERROR_INJECTION
    submit_bio_noacct_nocheck()  block/blk-core.c:762(submit_bio_noacct_nocheck)
      └─ blk_error_inject(bio)  block/error-injection.h:12(blk_error_inject)   ← 内联,静态键 + GD_ERROR_INJECT 双重过滤
           └─ __blk_error_inject()  block/error-injection.c:25(__blk_error_inject)
                RCU 遍历 disk->error_injection_list:op 相同 ∧ 扇区区间相交 ∧ 1/chance 命中
                → bio->bi_status = status; bio_endio(bio); 返回 true(该 bio 不再向下提交)
    规则来源:debugfs /sys/kernel/debug/block/<dev>/error_injection(0600)
      写 "add,op=READ,status=IOERR,start=0,nr_sectors=1024,chance=10" 或 "removeall"
      blk_error_injection_write()  :254 → blk_error_injection_parse_options()  :185 → error_inject_add()  :61 / error_inject_removeall()  :118

(2) fail_make_request  CONFIG_FAIL_MAKE_REQUEST
    submit_bio_noacct()  block/blk-core.c:817(submit_bio_noacct)  → should_fail_bio()  block/blk-core.c:586(should_fail_bio)
      └─ should_fail_request(whole_bdev, bytes)  block/blk-core.c:549(should_fail_request)
           条件:bdev 带 BD_MAKE_IT_FAIL(来自 /sys/block/<dev>/make-it-fail) ∧ should_fail(&fail_make_request)
    另在 bio_submit_split_bioset()  block/blk-merge.c:119(bio_submit_split_bioset) 与 blk_partition_remap()  block/blk-core.c:621(blk_partition_remap)(按分区标志)各检查一次
    should_fail_bio 带 ALLOW_ERROR_INJECTION,可被 bpf override 用于测试

(3) fail_io_timeout  CONFIG_FAIL_IO_TIMEOUT
    驱动完成路径:if (!blk_should_fake_timeout(q)) blk_mq_complete_request(rq)   include/linux/blk-mq.h:988(blk_should_fake_timeout)
      └─ 条件:QUEUE_FLAG_FAIL_IO(来自 /sys/block/<dev>/io-timeout-fail,part_timeout_store  block/blk-timeout.c:48(part_timeout_store))
               ∧ __blk_should_fake_timeout()  block/blk-timeout.c:23(__blk_should_fake_timeout) → should_fail(&fail_io_timeout, 1)
      命中后驱动"忘记"完成请求 → 触发 blk-mq 超时处理;块层自身的 bsg_job_done() 也走同一检查
```

### 3.7 PM:runtime suspend/resume 时的队列状态

```mermaid
stateDiagram-v2
    [*] --> RPM_ACTIVE: blk_pm_runtime_init()
    RPM_ACTIVE --> RPM_SUSPENDING: blk_pre_runtime_suspend(): rpm_status=SUSPENDING, blk_set_pm_only, freeze→等 in-flight 归零→unfreeze
    RPM_SUSPENDING --> RPM_ACTIVE: 有 in-flight(-EBUSY)或驱动 runtime_suspend 失败: blk_post_runtime_suspend(err) → mark_last_busy, blk_clear_pm_only
    RPM_SUSPENDING --> RPM_SUSPENDED: blk_post_runtime_suspend(0)
    RPM_SUSPENDED --> RPM_RESUMING: blk_pre_runtime_resume()
    RPM_RESUMING --> RPM_ACTIVE: blk_post_runtime_resume(): rpm_status=ACTIVE, pm_request_autosuspend, blk_clear_pm_only → 唤醒 mq_freeze_wq
    RPM_ACTIVE --> RPM_ACTIVE: 上次恢复失败时已是 ACTIVE, pre_runtime_resume 不改状态
```

驱动在 `->runtime_suspend` 回调首尾分别调用 `blk_pre_runtime_suspend()`(`block/blk-pm.c:59(blk_pre_runtime_suspend)`)与 `blk_post_runtime_suspend()`(`block/blk-pm.c:120(blk_post_runtime_suspend)`),在 `->runtime_resume` 首尾调用 `blk_pre_runtime_resume()`(`block/blk-pm.c:151(blk_pre_runtime_resume)`)与 `blk_post_runtime_resume()`(`block/blk-pm.c:177(blk_post_runtime_resume)`);SCSI 中间层统一封装在 `drivers/scsi/scsi_pm.c:145(sdev_runtime_suspend)` 与 `drivers/scsi/scsi_pm.c:174(sdev_runtime_resume)`,sd/sr/ufs 在 probe 时调用 `blk_pm_runtime_init()`(`block/blk-pm.c:29(blk_pm_runtime_init)`)。`pm_only > 0` 期间,`blk_try_enter_queue()`(`block/blk.h:66(blk_try_enter_queue)`)拒绝非 PM 进入者,`blk_queue_enter()`(`block/blk-core.c:347(blk_queue_enter)`)的等待条件里带 `blk_pm_resume_queue()`(`block/blk-pm.h:9(blk_pm_resume_queue)`):普通 I/O 等待时会顺手 `pm_request_resume()` 唤醒设备,而带 `RQF_PM` 的请求(例如 sd 的 `sd_sec_submit()` 用 `BLK_MQ_REQ_PM` 发送 Opal 命令)即使在 `RPM_SUSPENDED` 状态也放行。每个非 PM 请求释放时 `blk_pm_mark_last_busy()`(`block/blk-pm.h:19(blk_pm_mark_last_busy)`)更新设备的 busy 时间,推迟 autosuspend。

### 3.8 sysfs / debugfs 注册顺序

```text
blk_register_queue()  block/blk-sysfs.c:950(blk_register_queue)
  ├─ kobject_add(&disk->queue_kobj, dev, "queue")                 → /sys/block/<dev>/queue/
  ├─ blk_mq_sysfs_register(disk)  block/blk-mq-sysfs.c:220        → /sys/block/<dev>/mq/[<N>/[cpu<M>/]]
  ├─ debugfs_create_dir(disk_name, blk_debugfs_root)              → /sys/kernel/debug/block/<dev>/
  ├─ blk_error_injection_init(disk)  block/error-injection.c:307  → error_injection
  ├─ blk_mq_debugfs_register(q)  block/blk-mq-debugfs.c:644       → 队列文件 + hctx<N>/ + cpu<M>/ + rqos/
  ├─ disk_register_independent_access_ranges(disk)  block/blk-ia-ranges.c:108
  └─ blk_crypto_sysfs_register(disk)(见 10-block-crypto.md)
所有 debugfs 操作都在 blk_debugfs_lock()  block/blk.h:817(blk_debugfs_lock)(memalloc_noio + debugfs_mutex)下进行,
避免创建文件时的内存回收再进入块层造成死锁。blk_debugfs_root 由 blk_dev_init()  block/blk-core.c:1314(blk_dev_init) 创建。
```

## 4. 关键代码走读

### 4.1 `block/badblocks.c:839(_badblocks_set)`:区间设置主循环

```c
re_insert:
	bad.start = s;
	bad.len = sectors;
	len = 0;
	if (badblocks_full(bb))
		goto out;
	/* ... badblocks_empty(bb): insert_at(bb, 0, &bad); prev < 0: 截到 p[0] 起点后 insert_at(0) ... */
	prev = prev_badblocks(bb, &bad, hint);	/* 先按 hint 试探, 失败再二分 */
	/* ... can_combine_front(): 先把 p[prev-1] 与 p[prev] 合并腾出槽位 ... */
	if (can_merge_front(bb, prev, &bad)) {	/* 同 ack 且重叠或相邻, 合并后 ≤ BB_MAX_LEN */
		len = front_merge(bb, prev, &bad);
		added++;
		hint = prev;
		goto update_sectors;
	}
	/* ... overlap_front / can_front_overwrite / insert_at(prev + 1) ... */
update_sectors:
	s += len;
	sectors -= len;
	if (sectors > 0)
		goto re_insert;
	try_adjacent_combine(bb, prev);		/* 尾部向后合并 */
out:
	/* ... if (added) { set_changed(bb); 更新 unacked_exist } ... */
	write_sequnlock_irqrestore(&bb->lock, flags);
	return sectors == 0;
```

解释:每次 `re_insert` 只处理 `bad.len` 这一段。`prev < 0` 表示新段在所有已有区间之前,若它延伸到 `p[0]` 之后,就先截断到 `p[0]` 起点,剩余部分留给下一轮(下一轮 `prev` 就指向 `p[0]`)。`can_combine_front` 是表满时的「腾槽位」手段:当 `p[prev-1]` 恰好结束于 `p[prev]` 起点且同 ack,先用 `front_combine` 把两条合成一条使 `count--`,再由随后的 `can_merge_front` 把新段并入。`insert_at()` 返回实际插入长度(最多 `BB_MAX_LEN`),`update_sectors` 据此推进 `s`;`hint` 让下一轮 `prev_badblocks()` 从 `prev` 开始线性探测两条,大多数情况下命中,省掉 `O(log n)` 二分。函数返回 `sectors == 0`:只要有一段没放下(表满或 `can_front_overwrite` 因空间不足失败且 `extra > 0`)就返回 false。

### 4.2 `block/disk-events.c:184(disk_check_events)`:一次事件检查

```c
static void disk_check_events(struct disk_events *ev,
			      unsigned int *clearing_ptr)
{
	struct gendisk *disk = ev->disk;
	unsigned int clearing = *clearing_ptr;
	unsigned int events;
	unsigned long intv;

	/* check events */
	events = disk->fops->check_events(disk, clearing);

	/* accumulate pending events and schedule next poll if necessary */
	spin_lock_irq(&ev->lock);
	events &= ~ev->pending;
	ev->pending |= events;
	*clearing_ptr &= ~clearing;

	intv = disk_events_poll_jiffies(disk);
	if (!ev->block && intv)
		queue_delayed_work(system_freezable_power_efficient_wq,
				&ev->dwork, intv);
	spin_unlock_irq(&ev->lock);

	if (events & DISK_EVENT_MEDIA_CHANGE)
		inc_diskseq(disk);
	if (disk->event_flags & DISK_EVENT_FLAG_UEVENT)
		disk_event_uevent(disk, events);
}
```

解释:`clearing_ptr` 既可能是 work 使用的 `&ev->clearing`,也可能是 `disk_clear_events()` 栈上的局部变量,这样同步路径能把自己关心的掩码合并进去而不受阻塞计数影响(`disk_flush_events` 可能在阻塞期间继续往 `ev->clearing` 里加位)。只有「新出现」的事件(`events &= ~ev->pending`)才触发 `inc_diskseq` 和 uevent,避免重复上报;`->check_events` 可睡眠,因此在锁外调用,锁内只做位运算与重新排队。`intv == 0` 时不再排队,轮询自然停止,直到 `disk_flush_events()`/`disk_unblock_events()`/写 `events_poll_msecs` 再次 `mod_delayed_work(..., 0)`。

### 4.3 `block/sed-opal.c:537(execute_steps)`:步骤表执行器

```c
static int execute_steps(struct opal_dev *dev,
			 const struct opal_step *steps, size_t n_steps)
{
	size_t state = 0;
	int error;

	/* first do a discovery0 */
	error = opal_discovery0_step(dev);
	if (error)
		return error;

	for (state = 0; state < n_steps; state++) {
		error = execute_step(dev, &steps[state], state);
		if (error)
			goto out_error;
	}
	return 0;

out_error:
	/* 若第一步就失败,会话尚未建立,不应再发 ENDOFSESSION */
	if (state > 0)
		end_opal_session_error(dev);
	return error;
}
```

解释:所有 Opal 操作在执行前都重新做一次 Discovery 0(`opal_discovery0_step`),因为它顺便把 `dev->comid` 刷新并再次确认设备支持 Opal,代价只是一次 `Security Protocol In`。`execute_step()`(`block/sed-opal.c:523(execute_step)`)只调用 `step->fn(dev, step->data)` 并在失败时打印步骤序号、函数指针符号和 `opal_error_to_human()` 的可读错误。失败处理:表中第一步总是 `start_*_opal_session`,所以 `state > 0` 时才用 `end_opal_session_error()`(`block/sed-opal.c:2543(end_opal_session_error)`)发 ENDOFSESSION,避免在没有会话时再发一条只会失败的命令。调用方以 `const struct opal_step xxx_steps[] = {...}` 的形式把流程写成静态表(例如 `block/sed-opal.c:2903(__opal_lock_unlock)`),持 `dev_lock` 互斥后调用本函数。

### 4.4 `block/sed-opal.c:2174(lock_unlock_locking_range)`:对锁定范围加/解锁

```c
	if (build_locking_range(lr_buffer, sizeof(lr_buffer),
				lkul->session.opal_key.lr) < 0)
		return -ERANGE;

	switch (lkul->l_state) {	/* OPAL_RO: 读解锁写锁定; OPAL_RW: 全解锁; OPAL_LK: 全锁定 */
	case OPAL_RO:
		read_locked = 0;
		write_locked = 1;
		break;
	case OPAL_RW:
		read_locked = 0;
		write_locked = 0;
		break;
	case OPAL_LK:
		/* vars are initialized to locked */
		break;
	default:
		return OPAL_INVAL_PARAM;
	}

	err = cmd_start(dev, lr_buffer, opalmethod[OPAL_SET]);
	add_token_u8(&err, dev, OPAL_STARTNAME);
	add_token_u8(&err, dev, OPAL_VALUES);
	add_token_u8(&err, dev, OPAL_STARTLIST);
	/* ... {[ReadLocked: read_locked][WriteLocked: write_locked]} ... */
	return finalize_and_send(dev, parse_and_check_status);
```

解释:这一步在 `start_auth_opal_session` 建立的 Locking SP 会话里,对目标 Locking Range 对象执行 `SET {ReadLocked, WriteLocked}`。`build_locking_range()` 把用户给的 `lr` 编号编成 8 字节 UID(`...0000 03 00 lr`)。三个状态 `OPAL_RO`/`OPAL_RW`/`OPAL_LK` 映射为两个布尔:置 0 即解除对应方向的锁定,置 1 即上锁,因此 `IOC_OPAL_LOCK_UNLOCK` 既用于解锁也用于上锁。Single User Mode(`session.sum`)走另一张表 `lock_unlock_locking_range_sum()`(`block/sed-opal.c:2230(lock_unlock_locking_range_sum)`),它用 `generic_lr_enable_disable()` 在同一条 SET 里同时写 ReadLockEnabled/WriteLockEnabled(均置 1)与 ReadLocked/WriteLocked。所有 `add_token_*()` 都把错误累积在 `err` 中,任一步越界(`can_add` 检查 `IO_BUFFER_LENGTH`)后续添加都被跳过,`finalize_and_send` 前统一检查。

### 4.5 `block/bsg-lib.c:275(bsg_queue_rq)`:传输驱动收到 SG 请求

```c
static blk_status_t bsg_queue_rq(struct blk_mq_hw_ctx *hctx,
				 const struct blk_mq_queue_data *bd)
{
	struct request_queue *q = hctx->queue;
	struct device *dev = q->queuedata;
	struct request *req = bd->rq;
	struct bsg_set *bset =
		container_of(q->tag_set, struct bsg_set, tag_set);
	blk_status_t sts = BLK_STS_IOERR;
	int ret;

	blk_mq_start_request(req);
	if (!get_device(dev))
		return BLK_STS_IOERR;
	if (!bsg_prepare_job(dev, req))
		goto out;
	ret = bset->job_fn(blk_mq_rq_to_pdu(req));
	if (!ret)
		sts = BLK_STS_OK;
out:
	put_device(dev);
	return sts;
}
```

解释:这是 `bsg_mq_ops`(`block/bsg-lib.c:349(bsg_mq_ops)`)的 `->queue_rq`。`blk_mq_start_request()` 后请求处于 `MQ_RQ_IN_FLIGHT`,超时计时开始;`bsg_prepare_job()`(`block/bsg-lib.c:235(bsg_prepare_job)`)把 `req->bio` 与 `job->bidi_rq` 映射成 scatterlist(`bsg_map_buffer`),设置 `job->dev`、`get_device`、`kref_init`。`job_fn` 返回 0 表示传输驱动已接管请求(通常是排队后异步完成),返回非零则由 blk-mq 以 `BLK_STS_IOERR` 结束请求;驱动异步完成时调用 `bsg_job_done()`(`block/bsg-lib.c:192(bsg_job_done)`)记录 `result`/`reply_payload_rcv_len` 并 `blk_mq_complete_request()`,最终 `bsg_complete()` → `bsg_job_put()` → `bsg_teardown_job()`(`block/bsg-lib.c:159(bsg_teardown_job)`)释放 sg 列表、`put_device`,并 `blk_mq_end_request(rq, BLK_STS_OK)`——注意真正的事务状态通过 `job->result` 回传,blk-mq 层面永远是 OK。超时由 `bsg_timeout()`(`block/bsg-lib.c:339(bsg_timeout)`)转给 `bset->timeout_fn`,未提供时返回 `BLK_EH_DONE` 交给块层默认处理。

### 4.6 `block/blk-ia-ranges.c:191(disk_check_ia_ranges)`:校验并原地排序

```c
	sector_t sector = 0;
	/* ... */
	for (i = 0; i < iars->nr_ia_ranges; i++) {
		tmp = disk_find_ia_range(iars, sector);	/* 找覆盖游标的范围 */
		if (!tmp || tmp->sector != sector) {
			pr_warn("Invalid non-contiguous independent access ranges\n");
			return false;
		}

		iar = &iars->ia_range[i];
		if (tmp != iar) {			/* 交换到第 i 个槽位 */
			swap(iar->sector, tmp->sector);
			swap(iar->nr_sectors, tmp->nr_sectors);
		}

		sector += iar->nr_sectors;
	}

	if (sector != capacity) {
		pr_warn("Independent access ranges do not match disk capacity\n");
		return false;
	}
	return true;
```

解释:这段同时完成三件事:排序、连续性检查、容量检查。它维护游标 `sector`(从 0 开始),每轮调用 `disk_find_ia_range()`(`block/blk-ia-ranges.c:174(disk_find_ia_range)`)找到覆盖游标的范围,要求其起点恰好等于游标(否则说明有空洞或重叠),再把这条范围交换到第 `i` 个槽位;全部处理完后游标必须正好等于 `get_capacity(disk)`。因为 `sd_read_cpr()` 要求容量先设置好,这个校验放在 `disk_set_independent_access_ranges()` 中 `q->sysfs_lock` 保护下执行;失败则整张表被 `kfree` 并视为没有多执行器。

### 4.7 `block/error-injection.c:25(__blk_error_inject)`:bio 级错误注入

```c
bool __blk_error_inject(struct bio *bio)
{
	struct gendisk *disk = bio->bi_bdev->bd_disk;
	struct blk_error_inject *inj;

	rcu_read_lock();
	list_for_each_entry_rcu(inj, &disk->error_injection_list, entry) {
		if (bio_op(bio) != inj->op)
			continue;
		/* 零长度 bio(flush、ZONE_RESET_ALL)永远不会命中 */
		if (bio->bi_iter.bi_sector > inj->end ||
		    bio_end_sector(bio) <= inj->start)
			continue;
		if (inj->chance > 1 && (get_random_u32() % inj->chance) != 0)
			continue;

		pr_info_ratelimited("%pg: injecting %s error for %s at sector %llu:%u\n",
				disk->part0, blk_status_to_str(inj->status),
				blk_op_str(inj->op), bio->bi_iter.bi_sector,
				bio_sectors(bio));
		bio->bi_status = inj->status;
		rcu_read_unlock();
		bio_endio(bio);
		return true;
	}
	rcu_read_unlock();
	return false;
}
```

解释:规则表用 `list_add_rcu` 挂在链表头(`error_inject_add`),因此新规则优先匹配、可部分覆盖旧规则,重复规则也被允许。区间判断是「相交即命中」:`bi_sector > end` 或 `bio_end_sector <= start` 才跳过;注释解释了为什么零长度 bio 不命中——纯 flush 请求在 bio 层仍用 `REQ_OP_WRITE` 表达,若让 WRITE 规则命中它们会让所有 flush 都失败。命中后直接在提交路径最前面(`submit_bio_noacct_nocheck` 第一行)以指定 `bi_status` 结束 bio,于是上层(文件系统、dm)看到的是真实的 `blk_status_t`,例如 `BLK_STS_MEDIUM`、`BLK_STS_NOSPC`。`blk_error_injection_init/exit`(`block/error-injection.c:307(blk_error_injection_init)`、`block/error-injection.c:313(blk_error_injection_exit)`)分别创建 debugfs 文件和在删盘时清空规则并递减静态键。

### 4.8 `block/blk-pm.c:59(blk_pre_runtime_suspend)`:判断能否挂起

```c
	WARN_ON_ONCE(q->rpm_status != RPM_ACTIVE);
	spin_lock_irq(&q->queue_lock);
	q->rpm_status = RPM_SUSPENDING;
	spin_unlock_irq(&q->queue_lock);

	/* 先抬高 pm_only,再检查是否还有非 PM 进入者,避免新请求钻空子 */
	blk_set_pm_only(q);
	ret = -EBUSY;
	/* Switch q_usage_counter from per-cpu to atomic mode. */
	blk_freeze_queue_start(q);
	/* 等待进入 atomic 模式后,之后的 blk_queue_enter() 必然看到 pm-only */
	percpu_ref_switch_to_atomic_sync(&q->q_usage_counter);
	if (percpu_ref_is_zero(&q->q_usage_counter))
		ret = 0;
	/* Switch q_usage_counter back to per-cpu mode. */
	blk_mq_unfreeze_queue_nomemrestore(q);

	if (ret < 0) {
		spin_lock_irq(&q->queue_lock);
		q->rpm_status = RPM_ACTIVE;
		pm_runtime_mark_last_busy(q->dev);
		spin_unlock_irq(&q->queue_lock);
		blk_clear_pm_only(q);
	}
	return ret;
```

解释:这里借用 blk-mq 的 freeze 机制做「排空检测」:`blk_freeze_queue_start()`(`block/blk-mq.c:182(blk_freeze_queue_start)`)把 `q_usage_counter` 切到 atomic 模式,`percpu_ref_switch_to_atomic_sync()` 等待切换完成后,`percpu_ref_is_zero()` 为真即表示没有任何 `blk_queue_enter()` 在途,也没有 `RQF_PM` 请求正在处理。随后立即 `blk_mq_unfreeze_queue_nomemrestore()`(`block/blk-mq.c:230(blk_mq_unfreeze_queue_nomemrestore)`)恢复 percpu 模式——队列并没有真正冻结,只是 `pm_only` 让普通进入者在 `blk_try_enter_queue` 处等待。失败时恢复 `RPM_ACTIVE`、`mark_last_busy` 并清 `pm_only`,`blk_clear_pm_only()`(`block/blk-core.c:280(blk_clear_pm_only)`)归零时唤醒 `mq_freeze_wq` 上等待的提交者。

### 4.9 `block/blk-mq-debugfs.c:268(__blk_mq_debugfs_rq_show)`:请求状态打印

`hctx<N>/dispatch`、`hctx<N>/busy` 与 `cpu<M>/*_rq_list` 都通过 `blk_mq_debugfs_rq_show()`(`block/blk-mq-debugfs.c:298(blk_mq_debugfs_rq_show)`)把 `list_entry_rq(v)` 转成 request 后交给本函数。它依次打印 `.op`(`blk_op_str`)、`.cmd_flags`(去掉 `REQ_OP_MASK` 后按 `cmd_flag_name` 解码)、`.rq_flags`(按 `rqf_name` 解码)、`.state`(`blk_mq_rq_state()` 的 idle/in_flight/complete)、`.tag`/`.internal_tag`,最后给驱动 `mq_ops->show_rq` 一个追加字段的机会(例如 SCSI 打印 CDB 与 sense)。位域解码由 `blk_flags_show()`(`block/blk-mq-debugfs.c:57(blk_flags_show)`)完成:按位遍历,有名字就用名字,否则打印位号;各名字表(`cmd_flag_name`、`rqf_name`、`hctx_flag_name`、`blk_queue_flag_name`)都用 `BUILD_BUG_ON(ARRAY_SIZE(...) == 位宽)` 锁定长度,新增标志而忘记补名字时编译期即报错。`hctx_busy_show()`(`block/blk-mq-debugfs.c:359(hctx_busy_show)`)在 `elevator_lock` 保护下用 `blk_mq_tagset_busy_iter` 遍历所有在途请求,并以 `hctx_show_busy_rq()`(`block/blk-mq-debugfs.c:349(hctx_show_busy_rq)`)过滤出属于本 hctx 的请求;`queue_state_write()`(`block/blk-mq-debugfs.c:119(queue_state_write)`)则接受 `run`/`start`/`kick` 三个命令,分别对应 `blk_mq_run_hw_queues`、`blk_mq_start_stopped_hw_queues`、`blk_mq_kick_requeue_list`。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 作用 |
| --- | --- | --- |
| `BLK_DEV_BSG_COMMON` | `block/Kconfig:48(BLK_DEV_BSG_COMMON)` | 编译 `block/bsg.c`(字符设备层);由 `BLK_DEV_BSGLIB` 与 `drivers/scsi/Kconfig:156(BLK_DEV_BSG)` 选中 |
| `BLK_DEV_BSGLIB` | `block/Kconfig:54(BLK_DEV_BSGLIB)` | 编译 `block/bsg-lib.c`(传输驱动用);fc/iscsi/sas/ufs 选中 |
| `BLK_DEBUG_FS` | `block/Kconfig:173(BLK_DEBUG_FS)` | 编译 `blk-mq-debugfs.o`,默认 y,依赖 `DEBUG_FS` |
| `BLK_SED_OPAL` | `block/Kconfig:185(BLK_SED_OPAL)` | 编译 `sed-opal.o`;依赖 `KEYS`,PPC pseries 选中 `PSERIES_PLPKS_SED` |
| `BLK_ERROR_INJECTION` | `block/Kconfig:224(BLK_ERROR_INJECTION)` | 编译 `error-injection.o`;`select JUMP_LABEL` |
| `BLK_PM` | `block/Kconfig:214(BLK_PM)` | `def_bool PM`,编译 `blk-pm.o` |
| `FAIL_MAKE_REQUEST` | `lib/Kconfig.debug:2076` | `block/blk-core.c` 中的 `fail_make_request` 属性与 `/sys/block/*/make-it-fail` |
| `FAIL_IO_TIMEOUT` | `lib/Kconfig.debug:2082` | `block/blk-timeout.c` 中的 `fail_io_timeout` 属性与 `/sys/block/*/io-timeout-fail` |

badblocks、disk-events、blk-ia-ranges、blk-mq-sysfs 无独立开关,始终编入 `block` 核心(`block/Makefile` 第 12–14 行)。

### 5.2 sysfs

| 路径 | 实现 | 说明 |
| --- | --- | --- |
| `/sys/block/<dev>/badblocks` | `block/genhd.c:855(disk_badblocks_show)` / `block/genhd.c:867(disk_badblocks_store)` → `badblocks_show/store` | 仅当 `disk->bb` 非空时可见(`disk_visible`);读为每行 `起始扇区 长度`(单位已按 `shift` 还原),写同样格式,`-ENOSPC` 表示表满 |
| `/sys/block/<dev>/events`、`events_async`、`events_poll_msecs` | `block/disk-events.c:391`(`DEVICE_ATTR`) | `events` 列出 `disk->events`;`events_async` 恒为空(兼容);`events_poll_msecs` 读 `-1` 表示用默认,写法阻塞→改值→立即检查一次 |
| `/sys/block/<dev>/queue/independent_access_ranges/<N>/{sector,nr_sectors}` | `block/blk-ia-ranges.c:33`、`:38` 两个属性 | 只读;目录存在即表示多执行器盘 |
| `/sys/block/<dev>/mq/<N>/{nr_tags,nr_reserved_tags,cpu_list}` | `block/blk-mq-sysfs.c:104`–`:115` | 只读,`cpu_list` 为逗号分隔的 CPU 号 |
| `/sys/block/<dev>/queue/bsg` | `block/bsg.c:257` | 指向 bsg class 设备的符号链接 |
| `/sys/block/<dev>/make-it-fail`、`io-timeout-fail` | `block/genhd.c:1189(part_fail_store)`、`block/blk-timeout.c:48(part_timeout_store)` | 分别置位 `BD_MAKE_IT_FAIL`(`CONFIG_FAIL_MAKE_REQUEST`)与 `QUEUE_FLAG_FAIL_IO`(`CONFIG_FAIL_IO_TIMEOUT`),与对应 fault attr 同时满足才生效 |

### 5.3 debugfs 与模块参数

| 路径 | 实现 | 说明 |
| --- | --- | --- |
| `/sys/kernel/debug/block/<dev>/` | `block/blk-sysfs.c:968`(`blk_register_queue` 内) | 根目录 `blk_debugfs_root` 由 `blk_dev_init` 创建;删盘时 `blk_debugfs_remove()`(`block/blk-sysfs.c:931(blk_debugfs_remove)`)递归删除 |
| `.../error_injection`(0600) | `block/error-injection.c:254(blk_error_injection_write)`、`block/error-injection.c:272(blk_error_injection_show)` | 读:每行 `start:end op=…,status=…,chance=N`;写:`add,op=…,status=…[,start=,nr_sectors=,chance=]` 或 `removeall` |
| `.../{poll_stat,requeue_list,pm_only,state,zone_wplugs}` | `block/blk-mq-debugfs.c:155` | `state` 可写 `run`/`start`/`kick`(`queue_state_write`,`block/blk-mq-debugfs.c:119(queue_state_write)`);`poll_stat` 在本版本是只返回 0 的桩 |
| `.../hctx<N>/{state,flags,dispatch,busy,ctx_map,tags,tags_bitmap,sched_tags,sched_tags_bitmap,active,dispatch_busy,type}` | `block/blk-mq-debugfs.c:601` | `dispatch` 列出派发队列中的请求;`busy` 列出在途请求;`tags*` 打印 sbitmap 位图 |
| `.../hctx<N>/cpu<M>/{default_rq_list,read_rq_list,poll_rq_list}` | `block/blk-mq-debugfs.c:617` | 软件队列 `rq_lists[]` 内容 |
| `.../sched/`、`.../rqos/`、`.../hctx<N>/sched/` | `block/blk-mq-debugfs.c:722(blk_mq_debugfs_register_sched)`、`block/blk-mq-debugfs.c:783(blk_mq_debugfs_register_rq_qos)` | 由调度器/rq_qos 提供属性表,见 [05-block-iosched.md](./05-block-iosched.md)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md) |
| `/sys/kernel/debug/fail_make_request`、`/sys/kernel/debug/fail_io_timeout` | `block/blk-core.c:555(fail_make_request_debugfs)`、`block/blk-timeout.c:29(fail_io_timeout_debugfs)` | 标准 fault attr 目录(`probability`、`interval`、`times`、`space`、`verbose`…);启动参数 `fail_make_request=`/`fail_io_timeout=`(`block/blk-core.c:543(setup_fail_make_request)`、`block/blk-timeout.c:17(setup_fail_io_timeout)`)用 `setup_fault_attr()` 格式预设,如 `fail_make_request=10,100,0,1` |
| 模块参数 `block.events_dfl_poll_msecs` | `block/disk-events.c:427`(`module_param_cb`),setter `block/disk-events.c:402(disk_events_set_dfl_poll_msecs)` | 默认 0(关闭轮询);写入后对所有盘 `disk_flush_events(disk, 0)` 以新间隔重新调度;`/sys/module/block/parameters/events_dfl_poll_msecs` |

### 5.4 ioctl

| ioctl | 入口 | 说明 |
| --- | --- | --- |
| `IOC_OPAL_SAVE` … `IOC_OPAL_STACK_RESET` | `block/sed-opal.c:3592(sed_ioctl)`,经 `include/linux/sed-opal.h:31(is_sed_ioctl)` 识别 | 需要 `CAP_SYS_ADMIN`;参数结构体 `memdup_user` 后按 `IOC_IN` 释放;分发点在 `drivers/scsi/sd.c:1736(sd_ioctl)` 与 `drivers/nvme/host/ioctl.c:586(nvme_ctrl_ioctl)`,块层 `block/ioctl.c` 不参与 |
| `SG_IO`、`SG_*` | `block/bsg.c:106(bsg_ioctl)` | `sg_io_v4` 头 `guard` 必须为 `'Q'`;`SCSI_IOCTL_SEND_COMMAND` 不支持 |

## 6. 与其他模块的交互

- **注册框架**:除 Opal/bsg 外,所有子模块都由 gendisk/queue 注册流程驱动——`__add_disk()`(`block/genhd.c:427(__add_disk)`)依次完成 `disk_alloc_events()`(第 503 行)、`blk_register_queue()`(第 531 行,含 mq sysfs、debugfs、IA ranges、错误注入)、`add_disk_fwnode()`(`block/genhd.c:588(add_disk_fwnode)`)末尾 `add_disk_final()` 中的 `disk_add_events()`(第 423 行);析构由 `__del_gendisk()`/`disk_release()` 对称完成。gendisk/sysfs 的整体框架见 [01-block-bdev.md](./01-block-bdev.md),设备模型与 sysfs 见 [../driver/23-driver-model.md](../driver/23-driver-model.md)、[../driver/25-sysfs.md](../driver/25-sysfs.md)。
- **blk-mq 与调度器**:bsg 传输库与 `blk_execute_rq`、debugfs 文件都直接操作 `blk_mq_hw_ctx`/`blk_mq_ctx`/`blk_mq_tags`;`blk_mq_debugfs_register_hctx`(`block/blk-mq-debugfs.c:672(blk_mq_debugfs_register_hctx)`)在 `__blk_mq_update_nr_hw_queues()`(`block/blk-mq.c:5163(__blk_mq_update_nr_hw_queues)`)中被成对调用以重建 `hctx<N>`;`blk_mq_debugfs_register_sched_hctx`(`block/blk-mq-debugfs.c:797(blk_mq_debugfs_register_sched_hctx)`)由调度器切换调用(`block/blk-mq-sched.c:394(blk_mq_sched_reg_debugfs)`)。IA ranges 目前只被 bfq 消费(`bfq_init_queue`),mq-deadline/kyber 忽略它。见 [03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[05-block-iosched.md](./05-block-iosched.md)。
- **bio 提交路径**:`blk_error_inject()` 位于 `submit_bio_noacct_nocheck()` 第一行,`should_fail_bio()` 位于 `submit_bio_noacct()` 中 `bio_check_eod` 之前,分区重映射时还有一次 `should_fail_request(p)`。[02-block-bio.md](./02-block-bio.md)。
- **PM 子系统**:`blk-pm.c` 只调用 `pm_runtime_*` 四个接口(`set_autosuspend_delay`、`use_autosuspend`、`mark_last_busy`、`request_autosuspend/resume`);系统睡眠(S3)不经过这些函数,Opal 的 S3 后重新解锁由驱动 `->resume` 自行调用 `opal_unlock_from_suspend()`。[../driver/29-driver-pm.md](../driver/29-driver-pm.md)。
- **工作队列**:disk events 的 `delayed_work` 跑在 `system_freezable_power_efficient_wq` 上,系统挂起期间被冻结。[../sync/21-workqueue.md](../sync/21-workqueue.md)。
- **密钥与安全**:Opal 使用 kernel keyring(`.sed_opal_keyring`)与 pSeries PLPKS;与内联加密(blk-crypto)无关——后者保护的是数据传输路径而非设备锁定,见 [10-block-crypto.md](./10-block-crypto.md)。
- **SCSI / NVMe 驱动与 io_uring**:sd/sr 提供 `->check_events`、`sd_sec_submit`、`sd_need_revalidate` 中的 `disk_check_media_change`;NVMe 提供 `nvme_sec_submit`。SCSI 层在 `scsi_sysfs_add_sdev()`(`drivers/scsi/scsi_sysfs.c:1401(scsi_sysfs_add_sdev)`)中为每个 sdev 注册 bsg 设备;`bsg_uring_cmd` 则通过 `file_operations->uring_cmd` 接收 `IORING_OP_URING_CMD`。分区重扫由 `disk_check_media_change()` 置 `GD_NEED_PART_SCAN` 后触发,见 [07-block-partitions.md](./07-block-partitions.md)、[09-block-zoned.md](./09-block-zoned.md)。
- **md/dm/nvdimm**:md 在 `super_1_load()`(`drivers/md/md.c:1817(super_1_load)`)中把超级块的坏块日志用 `badblocks_set(..., 1)` 灌入 `rdev->badblocks`,运行期 `rdev_set_badblocks()`(`drivers/md/md.c:10694(rdev_set_badblocks)`)记未确认坏块、`md_update_sb()`(`drivers/md/md.c:2811(md_update_sb)`)写回后 `ack_all_badblocks()`;nvdimm 由 `nvdimm_badblocks_populate()` 填表并设置 `disk->bb`(见 `drivers/nvdimm/pmem.c:463(pmem_attach_disk)`),使 `/sys/block/pmem0/badblocks` 可读;`null_blk` 通过 configfs 的 `nullb_device_badblocks_store()`(`drivers/block/null_blk/main.c:540(nullb_device_badblocks_store)`)写入,并在 `null_handle_badblocks()`(`drivers/block/null_blk/main.c:1354(null_handle_badblocks)`)中模拟读失败。
- **整体架构**见 [00-block-overview.md](./00-block-overview.md);io_uring 命令路径的系统调用侧见 [../syscall/10-syscall.md](../syscall/10-syscall.md)。

## 7. 参考资料

- `Documentation/block/error-injection.rst`:可配置错误注入的 `error_injection` debugfs 接口与示例。
- `Documentation/ABI/stable/sysfs-block`:`independent_access_ranges`(第 393 行起)、`io_timeout` 等队列属性的 ABI 说明。
- `Documentation/fault-injection/fault-injection.rst`:`fail_make_request`、`fail_io_timeout` 等故障注入属性的通用语法(`probability,interval,times,space`)。
- `Documentation/scsi/scsi_fc_transport.rst`、`Documentation/scsi/ufs.rst`:fc/ufs 传输驱动使用 bsg-lib 的说明。
- 相关文档:[00-block-overview.md](./00-block-overview.md)、[01-block-bdev.md](./01-block-bdev.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[05-block-iosched.md](./05-block-iosched.md)、[06-block-cgroup-rqos.md](./06-block-cgroup-rqos.md)、[07-block-partitions.md](./07-block-partitions.md)、[09-block-zoned.md](./09-block-zoned.md)、[10-block-crypto.md](./10-block-crypto.md)、[../driver/29-driver-pm.md](../driver/29-driver-pm.md)。
