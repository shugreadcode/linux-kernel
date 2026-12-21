# 06 cgroup IO 控制器与 rq_qos:throttle、iolatency、iocost、ioprio、wbt

> **对应源码**:`block/blk-cgroup.c`、`block/blk-cgroup.h`、`block/blk-cgroup-rwstat.c`、`block/blk-cgroup-fc-appid.c`、`block/blk-rq-qos.c`、`block/blk-rq-qos.h`、`block/blk-throttle.c`、`block/blk-throttle.h`、`block/blk-iolatency.c`、`block/blk-iocost.c`、`block/blk-ioprio.c`、`block/blk-wbt.c`、`block/blk-wbt.h`、`block/blk-stat.c`、`block/blk-stat.h`、`include/linux/blk-cgroup.h`、`include/linux/blkdev.h`、`include/linux/blk_types.h`、`include/linux/ioprio.h`
> **内核版本**:v7.3.9

## 1. 概述

cgroup IO 控制器(`io_cgrp_subsys`,legacy 名 `blkio`)把"哪个 cgroup 发出的 bio 打到哪块盘"这一对应关系抽象成 `struct blkcg_gq`(blkg),并在其上挂接两类服务:一是**统计**(`io.stat` 的字节/IO 数,由 rstat 框架按 CPU 汇总),二是**策略**(policy)。本篇涉及的策略分三档:blk-throttle 做**硬限速**(BPS/IOPS 上限,`io.max`);blk-iolatency 与 blk-iocost 做**基于延迟目标/成本模型的保护或比例分配**(`io.latency`、`io.weight` + `io.cost.qos`/`io.cost.model`);blk-ioprio 只改写 bio 的 ioprio class(`io.prio.class`)。后三者与无 cgroup 概念的 wbt(回写节流,CoDel 思路)共用同一个块层钩子框架 **rq_qos**:它在 bio 提交、request 发放、完成、合并、重排等位置挂一组链式回调,并附带 `rq_qos_wait()` 这一"按在途数限流并睡眠"的通用等待原语。`block/blk-stat.c` 则提供"request 完成延迟按桶累计、定时汇总后回调"的基础设施,wbt 完全建立在它之上。

入口分散在三处:`block/blk-core.c:956(submit_bio)` 经 `block/blk-core.c:935(bio_set_ioprio)` 调用 `block/blk-ioprio.c:133(blkcg_set_ioprio)` 决定 ioprio;`block/blk-core.c:817(submit_bio_noacct)` 先过 `blk_throtl_bio()`;`block/blk-core.c:762(submit_bio_noacct_nocheck)` 调 `block/blk-cgroup.c:2220(blk_cgroup_bio_start)` 记账后进入 blk-mq,`block/blk-mq.c:3115(blk_mq_submit_bio)` 及其后续路径触发 rq_qos 各钩子。

| 文件 | 职责 |
| ---- | ---- |
| `block/blk-cgroup.c` | blkcg/blkg 生命周期、policy 注册/激活、bio↔blkg 关联、rstat 统计与 `io.stat`、`blkg_conf_*` 配置解析、任务级延迟惩罚(`blkcg_*_delay/throttle`) |
| `block/blk-cgroup.h` | 私有结构 `struct blkcg`/`blkcg_gq`/`blkg_policy_data`/`blkcg_policy` 及 `blkg_lookup/get/put` 内联 |
| `block/blk-cgroup-rwstat.c`、`.h` | legacy `struct blkg_rwstat`(v1 `blkio.throttle.io_service_bytes` 等) |
| `block/blk-cgroup-fc-appid.c` | FC(NVMe-FC/lpfc)应用标识 `fc_app_id` |
| `block/blk-rq-qos.c`、`.h` | rq_qos 框架:链表分发、`rq_qos_wait()`、`rq_depth` 深度缩放 |
| `block/blk-throttle.c`、`.h` | 硬限速(`io.max`),按 slice 记账、逐级向上派发 |
| `block/blk-iolatency.c` | 延迟目标(`io.latency`),父子 scale cookie + 队列深度限流 |
| `block/blk-iocost.c` | 成本模型比例控制(`io.weight`/`io.cost.qos`/`io.cost.model`),vtime 债务与周期定时器 |
| `block/blk-ioprio.c` | `io.prio.class`,只有 cpd 没有 pd |
| `block/blk-wbt.c`、`.h` | 回写节流(`wbt_lat_usec`),CoDel 式深度缩放 |
| `block/blk-stat.c`、`.h` | request 延迟统计回调(`blk_stat_callback`) |
| `include/linux/blk-cgroup.h` | 对外原型:`blkcg_root_css`、`blk_cgroup_congested()`、fc appid |
| `include/linux/blkdev.h` | `BLKCG_MAX_POLS`、`request_queue` 的 `rq_qos`/`root_blkg`/`td`/`blkcg_pols` 与相关 `QUEUE_FLAG_*` |
| `include/linux/blk_types.h` | `bio->bi_blkg`/`bi_ioprio`/`issue_time_ns`、`struct blk_rq_stat` |

**v7.3.9 与旧内核的差异**(阅读旧笔记时注意):策略激活函数名为 `blkcg_activate_policy()`/`blkcg_deactivate_policy()`(旧名 `blkg_*`);`struct cgroup_subsys io_cgrp_subsys` 定义在 `block/blk-cgroup.c:1539(io_cgrp_subsys)` 而非 `include/linux/cgroup-defs.h`;`include/linux/blkdev.h:56(BLKCG_MAX_POLS)`(=6)而非定义在 blk-cgroup 头;`struct blkcg_policy` 已无 `cpd_init_fn`/`cpd_bind_fn`/`pd_bind_fn`;`rq_qos_add()` 纯头插、不按 id 排序,debugfs 注册改由 `blk_mq_debugfs_register_rq_qos()` 单独完成;`rq_qos_issue()` 只在 `QUEUE_FLAG_STATS` 置位时被调用;新增 `cleanup` 钩子;`rq_qos_done_bio()` 以 bio 上的 `BIO_QOS_THROTTLED`/`BIO_QOS_MERGED` 为门;blk-throttle 的 qnode 拆成 `bios_bps`/`bios_iops` 两条链并引入 carryover;iocost 把超预算处理抽成 `iocg_handle_over_budget()`,新增 `ioc_rqos_merge()`;wbt 的等待队列是 bg/swap/discard 三条而非 per-class,并用 `disk->rqos_state_mutex` 保护状态翻转。

```mermaid
flowchart LR
    subgraph bio 提交路径
        S[submit_bio] --> P[bio_set_ioprio<br/>blkcg_set_ioprio]
        P --> N[submit_bio_noacct<br/>blk_throtl_bio]
        N --> C[submit_bio_noacct_nocheck<br/>blk_cgroup_bio_start]
        C --> M[blk_mq_submit_bio]
    end
    subgraph rqos["rq_qos 链(q->rq_qos)"]
        W[wbt RQ_QOS_WBT]
        L[iolatency RQ_QOS_LATENCY]
        I[iocost RQ_QOS_COST]
    end
    M -- throttle / track --> I --> L --> W
    Q["blk-mq 完成 / 合并 / 重排"] -- done / done_bio / merge / requeue / issue --> I
    I -- blkcg_policy_iocost --> BG[blkg pd]
    L -- blkcg_policy_iolatency --> BG
    N -- blkcg_policy_throtl --> BG
    C -- iostat_cpu --> RS["rstat llist → io.stat"]
```

## 2. 关键数据结构

### 2.1 `struct blkcg` — `block/blk-cgroup.h:92(struct blkcg)`

cgroup 侧对象,`css` 内嵌在首位,`block/blk-cgroup.h:120(css_to_blkcg)` 即 `container_of`。全局根为 `block/blk-cgroup.c:50(blkcg_root)`。

| 字段 | 含义 |
| ---- | ---- |
| `lock` | 保护 `blkg_tree`/`blkg_list`/`blkg_hint`;锁序 `q->blkcg_mutex` → `q->queue_lock` → `blkcg->lock` |
| `online_pin` | 阻止 blkcg 在关联 cgwb(cgroup writeback)仍活跃时下线,见 3.1 |
| `congestion_count` + 全局 `blkcg_nr_congested` | 该 cgroup 有多少 blkg 处于"延迟惩罚"状态;`include/linux/blk-cgroup.h:45(blk_cgroup_congested)` 先用全局计数做快路径,供 readahead/swap 判断是否退让 |
| `blkg_tree` / `blkg_hint` / `blkg_list` | 以 `q->id` 为键的 radix tree、最近命中的 blkg 提示、hlist;`block/blk-cgroup.h:258(blkg_lookup)` 先看 root 再看 hint 再查树 |
| `cpd[BLKCG_MAX_POLS]` | 每策略的 per-cgroup 数据(`struct blkcg_policy_data`),ioprio/iocost 用它存 cgroup 级权重 |
| `all_blkcgs_node` | 挂在 `all_blkcgs`,策略注册时遍历它给所有 blkcg 分配 cpd |
| `lhead` | **per-CPU** `struct llist_head`,记录"自上次 flush 以来哪些 blkg 的 per-CPU iostat 被更新过",避免遍历全部 blkg |
| `fc_app_id[FC_APPID_LEN]`(`include/linux/blk-cgroup.h:25(FC_APPID_LEN)`,129 字节) | FC 应用标识,`block/blk-cgroup-fc-appid.c:11(blkcg_set_fc_appid)` 写、`block/blk-cgroup-fc-appid.c:51(blkcg_get_fc_appid)` 读 |
| `cgwb_list` | `CONFIG_CGROUP_WRITEBACK` 下挂 `bdi_writeback`,`block/blk-cgroup.c:1236(blkcg_get_cgwb_list)` 返回 |

### 2.2 `struct blkcg_gq`(blkg)— `block/blk-cgroup.h:56(struct blkcg_gq)`

"blkcg × request_queue"的关联对象,同时被两侧索引:`blkcg_node` 挂到 `blkcg->blkg_list`,`q_node` 挂到 `include/linux/blkdev.h:582(blkg_list)`。

| 字段 | 含义 |
| ---- | ---- |
| `q`、`blkcg` | 所属队列与 cgroup;blkg 对二者各持一引用(`blk_get_queue`/`css_tryget_online`) |
| `parent` | 父 blkg,非 root blkg 保证存在(`blkg_create` 从 root 向下逐级创建) |
| `refcnt` | `percpu_ref`;`blkg_get/tryget/put`。归零经 RCU → `block/blk-cgroup.c:117(blkg_free_workfn)` 在 workqueue 中释放 |
| `online` | 双锁保护;`blkg_destroy()` 先把各 pd offline 再清零 |
| `iostat_cpu` / `iostat` | per-CPU 与全局 `block/blk-cgroup.h:46(struct blkg_iostat_set)`:`cur`/`last` 两份 `bytes[]/ios[]`(READ/WRITE/DISCARD,`block/blk-cgroup.h:33(enum blkg_iostat_type)`)、`lnode`、`lqueued` |
| `pd[BLKCG_MAX_POLS]` | 每策略的 per-blkg 数据,`blkg_to_pd()`/`pd_to_blkg()` 互转;策略把私有结构以 `struct blkg_policy_data pd` 为首成员嵌入(如 `struct throtl_grp`) |
| `use_delay`/`delay_nsec`/`delay_start`/`last_delay`/`last_use` | 任务级延迟惩罚账本,见 3.9;`use_delay < 0` 表示由 `blkcg_set_delay()` 直接设定、不衰减 |
| `async_bio_lock`/`async_bios`/`async_bio_work` | `CONFIG_BLK_CGROUP_PUNT_BIO`:共享 kthread 代发的 bio 排队处,见 3.3 |

### 2.3 策略描述:`struct blkcg_policy` — `block/blk-cgroup.h:172(struct blkcg_policy)`

| 字段 | 说明 |
| ---- | ---- |
| `plid` | 注册时在 `block/blk-cgroup.c:59(blkcg_policy)` 数组里分配的下标;`q->blkcg_pols` 位图按 plid 置位表示"该盘已激活此策略",`block/blk-cgroup.h:477(blkcg_policy_enabled)` |
| `dfl_cftypes` / `legacy_cftypes` | v2/v1 控制文件表;`blkcg_policy_register()` 把它们加到 `io_cgrp_subsys` |
| `cpd_alloc_fn`/`cpd_free_fn` | 可选,cgroup 级数据(必须成对出现) |
| `pd_alloc_fn`/`pd_free_fn` | 可选,blkg 级数据(必须成对出现);没有它们的策略不能被激活(ioprio) |
| `pd_init_fn`/`pd_online_fn`/`pd_offline_fn` | blkg 创建时 init+online;销毁或策略停用时 offline |
| `pd_reset_stats_fn`/`pd_stat_fn` | `blkio.reset_stats` 与 `io.stat` 追加字段 |

四个策略:`block/blk-throttle.c:1696(blkcg_policy_throtl)`(仅 pd)、`block/blk-iolatency.c:1070(blkcg_policy_iolatency)`(仅 pd)、`block/blk-iocost.c:3676(blkcg_policy_iocost)`(cpd+pd)、`block/blk-ioprio.c:125(ioprio_policy)`(仅 cpd)。

### 2.4 bio 侧字段 — `include/linux/blk_types.h:254(bi_blkg)`

`bi_blkg`:关联的 blkg(持一引用,`block/bio.c:180(bio_uninit)` 放回);`include/linux/blk_types.h:217(bi_ioprio)`;`issue_time_ns`:仅当 `QUEUE_FLAG_BIO_ISSUE_TIME` 置位时由 `block/blk-mq.c:408(blk_mq_bio_issue_init)` 记录,iolatency 用它算 bio 级延迟;`bi_iocost_cost`(iocost):提交时算出的 vtime 成本,完成时累加到 `iocg->done_vtime`。相关 flag:`include/linux/blk_types.h:311(BIO_CGROUP_ACCT)`(已按整块计过字节)、`BIO_QOS_THROTTLED`/`BIO_QOS_MERGED`(经过 rq_qos 的门)、`BIO_BPS_THROTTLED`/`BIO_TG_BPS_THROTTLED`(throttle 的 bps 记账标记)。

### 2.5 rq_qos 框架 — `block/blk-rq-qos.h`

- `block/blk-rq-qos.h:16(enum rq_qos_id)`:`RQ_QOS_WBT`、`RQ_QOS_LATENCY`、`RQ_QOS_COST`;**没有** throttle 的 id,blk-throttle 不走 rq_qos。
- `block/blk-rq-qos.h:27(struct rq_qos)`:`ops`、`disk`、`id`、`next`(单链表,`q->rq_qos` 为头)、`debugfs_dir`。
- `block/blk-rq-qos.h:37(struct rq_qos_ops)`:`throttle`/`track`/`merge`/`issue`/`requeue`/`done`/`done_bio`/`cleanup`/`queue_depth_changed`/`exit` + `debugfs_attrs`。
- `block/blk-rq-qos.h:22(struct rq_wait)`:`wait` 等待队列 + `inflight` 在途计数,wbt/iolatency 各自内嵌若干个。
- `block/blk-rq-qos.h:51(struct rq_depth)`:`max_depth`、`scale_step`、`scaled_max`、`queue_depth`(驱动报告的 `q->queue_depth`)、`default_depth`,仅 wbt 使用。

### 2.6 blk-throttle — `block/blk-throttle.h:69(struct throtl_grp)`

| 字段 | 含义 |
| ---- | ---- |
| `pd` / `rb_node` / `td` | 策略数据首成员;挂在父 service_queue `pending_tree` 上的节点(按 `disptime` 排序);所属 `block/blk-throttle.c:31(struct throtl_data)`(每队列一个:`service_queue`、`nr_queued[2]`、`dispatch_work`) |
| `service_queue`(`block/blk-throttle.h:37(struct throtl_service_queue)`) | `parent_sq`(v2 下指向父 tg,否则直接指向 `td->service_queue`)、`queued[2]`(`throtl_qnode` 链表)、`nr_queued_bps[2]`/`nr_queued_iops[2]`、`pending_tree`、`nr_pending`、`first_pending_disptime`、`pending_timer` |
| `qnode_on_self[2]` / `qnode_on_parent[2]`(`block/blk-throttle.h:30(struct throtl_qnode)`) | 本组 bio 与"派发给父组"的 bio 分别用自己的 qnode,`bios_bps`/`bios_iops` 两条 bio_list;qnode 在 sq 上轮转,防止某一来源独占派发窗口,同时 pin 住 blkg |
| `disptime` / `flags`(`block/blk-throttle.h:58(enum tg_state_flags)`) | 预计可派发时刻(jiffies);`THROTL_TG_PENDING`/`WAS_EMPTY`/`IOPS_WAS_EMPTY`/`CANCELING` |
| `has_rules_bps[]`/`has_rules_iops[]` | 本组或任一祖先是否配置了对应限速;全无则 `block/blk-throttle.h:166(blk_should_throtl)` 直接放行 |
| `bps[2]`/`iops[2]` | 限值,`U64_MAX`/`UINT_MAX` 表示无限;`block/blk-throttle.c:84(tg_bps_limit)`/`block/blk-throttle.c:94(tg_iops_limit)` 在 v2 下把 root 视为无限 |
| `bytes_disp[]`/`io_disp[]`(有符号) | 当前 slice 已派发量;配置变更时 `__tg_update_carryover()` 把"已等待量"写成负值 |
| `slice_start[]`/`slice_end[]` | slice 窗口,长度 `DFL_THROTL_SLICE` = HZ/10 |
| `stat_bytes`/`stat_ios` | v1 用的 `block/blk-cgroup-rwstat.h:26(struct blkg_rwstat)` |

### 2.7 blk-iolatency — `block/blk-iolatency.c:139(struct iolatency_grp)`

每个有 `pd` 的 blkg 一个:`min_lat_nsec`(目标,0 为未配置)、`cur_win_nsec`(窗口,`max(target<<4, 100ms)` 且 ≤1s)、`max_depth`(在途上限,初始 `UINT_MAX`)、`rq_wait`、`scale_cookie`(本地看到的父 cookie)、`child_lat`(`block/blk-iolatency.c:108(struct child_latency_info)`:`scale_cookie`、`scale_lat`、`scale_grp`、`nr_samples`、`last_scale_event`)、per-CPU `stats`(`block/blk-iolatency.c:132(struct latency_stat)`:SSD 用 `total/missed` 两个计数,否则用 `blk_rq_stat` 均值)、`lat_avg`(负载平均值式滑动均值)。设备级 `block/blk-iolatency.c:87(struct blk_iolatency)`:`rqos`、`timer`、`enabled`、`enable_cnt`、`enable_work`。

### 2.8 blk-iocost — `block/blk-iocost.c:407(struct ioc)`、`block/blk-iocost.c:463(struct ioc_gq)`、`block/blk-iocost.c:557(struct ioc_cgrp)`

- `ioc`(每盘):`params`(`qos[]`、`i_lcoefs[]`、`lcoefs[]`、`too_fast/slow_vrate_pct`)、`margins`(min/low/target)、`period_us`、`vrate_min/max`、`timer`、`active_iocgs`、`running`(`IOC_IDLE/RUNNING/STOP`)、`vtime_rate`、`vtime_base_rate`、`vtime_err`、`period_seqcount`+`period_at`/`period_at_vtime`、`busy_level`、`autop_idx`、债务赦免字段、per-CPU `missed[]`/`rq_wait_ns`。
- `ioc_gq`(每 blkg):`weight`(有效权重)、`cfg_weight`、`active`/`inuse`(含 donation 调整)、`cursor`(判随机 IO)、`vtime`/`done_vtime`(发出/完成的 vtime 游标)、`abs_vdebt`、`delay`/`delay_at`、`active_period`/`active_list`、`child_*_sum`、`hweight_cache`(代际+层级权重打包成一个 atomic64)、`waitq` + `waitq_timer`(hrtimer)、统计。
- `ioc_cgrp`(每 cgroup):仅 `dfl_weight`。

### 2.9 blk-wbt — `block/blk-wbt.c:65(struct rq_wb)`

`wb_background`/`wb_normal`(两个在途阈值)、`enable_state`(`WBT_STATE_ON/OFF_DEFAULT/MANUAL` 四态)、`unknown_cnt`、`win_nsec`/`cur_win_nsec`、`cb`(`blk_stat_callback`)、`sync_issue`/`sync_cookie`、`last_issue`/`last_comp`、`min_lat_nsec`、`rqos`、`rq_wait[WBT_NUM_RWQ]`(bg/swap/discard 三条)、`rq_depth`。bio/request 侧用 `include/linux/blk-mq.h:141(wbt_flags)` 记录 `WBT_TRACKED/READ/SWAP/DISCARD`(`block/blk-wbt.c:37(enum wbt_flags)`)。

### 2.10 blk-stat — `block/blk-stat.h:19(struct blk_stat_callback)`、`include/linux/blk_types.h:514(struct blk_rq_stat)`

`blk_rq_stat`:`mean`/`min`/`max`/`nr_samples`/`batch`(min 初始化为 `-1ULL`,`block/blk-stat.c:20(blk_rq_stat_init)`)。`blk_stat_callback`:`list`、`timer`、per-CPU `cpu_stat[buckets]`、`bucket_fn(rq)`(返回桶号或 -1)、`stat[buckets]`(汇总值)、`timer_fn`、`data`。每个队列的 `q->stats`(`block/blk-stat.c:14(struct blk_queue_stats)`)挂回调链表并计数 `accounting`。

## 3. 核心流程

### 3.1 blkcg 生命周期与 blkg 三阶段销毁

```text
cgroup mkdir ─→ block/blk-cgroup.c:1396(blkcg_css_alloc)   分配 blkcg、lhead、各策略 cpd,挂 all_blkcgs
            ─→ block/blk-cgroup.c:1461(blkcg_css_online)   blkcg_pin_online(parent)
cgroup rmdir ─→ block/blk-cgroup.c:1357(blkcg_css_offline) wb_blkcg_offline + blkcg_unpin_online(self)
                   └─ online_pin 归零 → block/blk-cgroup.c:1289(blkcg_destroy_blkgs)
                        对每个 blkg 调 block/blk-cgroup.c:531(blkg_destroy):pd_offline_fn、摘链、percpu_ref_kill
            ─→ 最后一个 blkg 释放 → css 引用归零 → block/blk-cgroup.c:1366(blkcg_css_free) 释放 cpd、lhead、blkcg
磁盘侧       block/blk-cgroup.c:1481(blkcg_init_disk)  alloc+create root blkg → q->root_blkg;block/genhd.c:1483(blkcg_init_disk) 调用
             block/blk-cgroup.c:1526(blkcg_exit_disk)  block/blk-cgroup.c:578(blkg_destroy_all) + blk_throtl_exit;block/genhd.c:1305(blkcg_exit_disk) 调用
```

三阶段设计的原因见 `block/blk-cgroup.c:1263(blkcg_get_first_blkg)` 上方的注释:cgwb(cgroup writeback)可能持有大量回写,必须等它们结束才能让 blkg 下线,否则这些 IO 会被无策略地甩到 root。blkg 本身的释放是异步的:`block/blk-cgroup.c:196(blkg_release)` 先把所有 CPU 的 rstat llist 刷干净,`call_rcu` → `block/blk-cgroup.c:177(__blkg_release)` → `block/blk-cgroup.c:164(blkg_free)` → `blkg_free_workfn()` 在进程上下文依次调 `pd_free_fn`、放父 blkg、从 `q->blkg_list` 摘除、放 css/queue 引用。

### 3.2 blkg 创建与策略激活

`block/blk-cgroup.c:481(blkg_lookup_create)` 在 IO 路径上未命中时,从 root 向目标 cgroup 逐级调 `block/blk-cgroup.c:393(blkg_create)`;任一级失败就返回最近的祖先 blkg,保证 bio 永远有一个可用的 blkg(可能是 root)。`block/blk-cgroup.c:317(blkg_alloc)` 对**每个已在该盘激活的策略**调 `pd_alloc_fn`。

策略按需激活:`block/blk-throttle.c:1318(blk_throtl_init)`、`block/blk-iolatency.c:759(blk_iolatency_init)`、`block/blk-iocost.c:2991(blk_iocost_init)` 都在**首次写对应控制文件**时才被调用(`tg_set_conf`/`tg_set_limit`、`iolatency_set_limit`、`ioc_qos_write`/`ioc_cost_model_write`),它们分配每盘私有数据、`rq_qos_add()`(throttle 除外)、再 `block/blk-cgroup.c:1601(blkcg_activate_policy)` 为盘上现有全部 blkg 补 pd 并 online。策略注册 `block/blk-cgroup.c:1760(blkcg_policy_register)` 在 module_init 时完成:分配 plid、给所有已存在 blkcg 分配 cpd、挂控制文件。

### 3.3 bio 与 blkg 的关联、记账

1. `block/bio.c:217(bio_init)` 末尾即 `block/blk-cgroup.c:2175(bio_associate_blkg)`:passthrough op 跳过;已有 `bi_blkg` 则复用其 css 重新关联(队列可能已变),否则取 `block/blk-cgroup.c:107(blkcg_css)`(优先 `kthread_blkcg()`,否则 `task_css(current, io_cgrp_id)`)。`block/blk-cgroup.c:2148(bio_associate_blkg_from_css)` → `block/blk-cgroup.c:2104(blkg_tryget_closest)`:RCU 查找 → 失败则持 `queue_lock` 走 `blkg_lookup_create()` → `block/blk-cgroup.c:2083(blkg_lookup_tryget)` 沿 parent 向上找活的。root css 直接绑 `q->root_blkg`。`block/blk-cgroup.c:2204(bio_clone_blkg_association)` 供克隆 bio 使用。
2. `submit_bio_noacct_nocheck()` 开头调 `blk_cgroup_bio_start()`:只对 v2 且非 root 生效,更新 per-CPU `iostat_cpu`,`BIO_CGROUP_ACCT` 保证拆分 bio 不重复计字节,然后把该 blkg 的 `blkg_iostat_set` 挂到 `blkcg->lhead` 并 `__css_rstat_updated()`。注意 `submit_bio_noacct()` 是先 `blk_throtl_bio()` 再进 `submit_bio_noacct_nocheck()`,所以**被 throttle 的 bio 在真正派发时才记账**(`block/blk-throttle.c:1207(blk_throtl_dispatch_work_fn)` 用 `submit_bio_noacct_nocheck` 重放)。
3. `CONFIG_BLK_CGROUP_PUNT_BIO`(btrfs 选用):共享 kthread 代 cgroup 发 bio 时,用 `block/blk-cgroup.c:248(blkcg_punt_bio_submit)` 把 bio 挂到 blkg 的 `async_bios`,由 `block/blk-cgroup.c:217(blkg_async_bio_workfn)` 在 `blkcg_punt_bio` workqueue 上提交,避免 kthread 被某个 cgroup 的节流卡住造成优先级反转;root blkg 不转交。
4. 合并条件 `block/blk-cgroup.h:471(blk_cgroup_mergeable)`:两个 bio 必须同 blkg 且 `block/blk-cgroup.h:244(bio_issue_as_root_blkg)`(`REQ_META|REQ_SWAP`)一致。

### 3.4 rq_qos 调用链(与 blk-mq 的接缝)

| 钩子 | 内联入口(均先测 `QUEUE_FLAG_QOS_ENABLED`) | 调用点 | 使用者 |
| ---- | ---- | ---- | ---- |
| `throttle` | `block/blk-rq-qos.h:160(rq_qos_throttle)`,置 `BIO_QOS_THROTTLED` | `block/blk-mq.c:3056(rq_qos_throttle)`(`blk_mq_get_new_requests`)、`block/blk-mq.c:3187(rq_qos_throttle)`(`blk_mq_submit_bio` 复用 cached rq) | wbt、iolatency、iocost |
| `cleanup` | `block/blk-rq-qos.h:113(rq_qos_cleanup)` | `block/blk-mq.c:3066(rq_qos_cleanup)`:分配 request 失败回滚 throttle 的在途计数 | wbt |
| `track` | `block/blk-rq-qos.h:168(rq_qos_track)` | `block/blk-mq.c:3202(rq_qos_track)`(`blk_mq_submit_bio`),bio→request 后 | wbt(把 bio flags 记到 `rq->wbt_flags`) |
| `merge` | `block/blk-rq-qos.h:175(rq_qos_merge)`,置 `BIO_QOS_MERGED` | `block/blk-merge.c:950(rq_qos_merge)`/`block/blk-merge.c:989(rq_qos_merge)`/`block/blk-merge.c:1021(rq_qos_merge)`(后/前/discard 合并) | iocost |
| `issue` | `block/blk-rq-qos.h:126(rq_qos_issue)` | `block/blk-mq.c:1368(rq_qos_issue)`(`blk_mq_start_request`),**仅当 `QUEUE_FLAG_STATS`** 且非 passthrough | wbt |
| `requeue` | `block/blk-rq-qos.h:132(rq_qos_requeue)` | `block/blk-mq.c:1531(rq_qos_requeue)`(`__blk_mq_requeue_request`) | wbt |
| `done` | `block/blk-rq-qos.h:119(rq_qos_done)`,跳过 passthrough | `block/blk-mq.c:846(rq_qos_done)`(`blk_mq_free_request`)、`block/blk-mq.c:1156(rq_qos_done)`(`__blk_mq_end_request`)、`block/blk-mq.c:1206(rq_qos_done)`(`blk_mq_end_request_batch`) | wbt、iocost |
| `done_bio` | `block/blk-rq-qos.h:138(rq_qos_done_bio)`,要求 bio 带 `BIO_QOS_THROTTLED`/`BIO_QOS_MERGED` 且本队列有 rqos | `block/bio.c:1919(rq_qos_done_bio)`(`bio_endio`) | iolatency、iocost |
| `queue_depth_changed` | `block/blk-rq-qos.h:184(rq_qos_queue_depth_changed)` | `block/blk-settings.c:1035(rq_qos_queue_depth_changed)`(`blk_set_queue_depth`) | wbt、iocost |
| `exit` | — | `block/blk-rq-qos.c:313(rq_qos_exit)` ← `block/genhd.c:769(rq_qos_exit)` | 全部 |

链表顺序由 `block/blk-rq-qos.c:325(rq_qos_add)` 决定:`rqos->next = q->rq_qos; q->rq_qos = rqos;` 纯头插,因此**后注册者先被调用**。典型顺序:wbt 在 `block/blk-sysfs.c:950(blk_register_queue)` 末尾经 `block/blk-sysfs.c:995(wbt_init_enable_default)` 最早注册,iocost/iolatency 首次配置时才注册,于是链为 iocost → iolatency → wbt。`rq_qos_exit()` 反过来从头部逐个调 `exit`。`rq_qos_done_bio` 对多层设备(NVMe multipath)做了防御:bio 可能带着底层设备的 QOS flag 在上层队列完成。

### 3.5 blk-throttle(`io.max`)状态机

```mermaid
flowchart TD
    A["submit_bio_noacct<br/>block/blk-core.c:923(blk_throtl_bio)"] --> B{"blk_should_throtl?<br/>q->td 且 policy 已激活<br/>且 has_rules"}
    B -- 否 --> Z[直接提交]
    B -- 是 --> C["block/blk-throttle.c:1814(__blk_throtl_bio)<br/>取 queue_lock"]
    C --> D{"当前 tg 通过 tg_within_limit?"}
    D -- 是 --> E[charge iops 与 bps<br/>throtl_trim_slice]
    E --> F{已到顶层 td?}
    F -- 否 --> D
    F -- 是 --> Z2[置 BIO_BPS_THROTTLED 放行]
    D -- 否且 issue_as_root --> E
    D -- 否 --> G["block/blk-throttle.c:936(throtl_add_bio_tg)<br/>挂到 tg 的 qnode"]
    G --> H["block/blk-throttle.c:968(tg_update_disptime)<br/>算最早可派发时间,入 parent 的 pending_tree"]
    H --> I["block/blk-throttle.c:490(throtl_schedule_next_dispatch)<br/>arm pending_timer"]
    I --> J["block/blk-throttle.c:1128(throtl_pending_timer_fn)<br/>throtl_select_dispatch → throtl_dispatch_tg"]
    J --> K["block/blk-throttle.c:1005(tg_dispatch_one_bio)<br/>bio 移到父 sq;start_parent_slice_with_credit"]
    K --> F2{"到达 td->service_queue?"}
    F2 -- 否 --> I
    F2 -- 是 --> L["queue_work kthrotld<br/>block/blk-throttle.c:1207(blk_throtl_dispatch_work_fn)<br/>submit_bio_noacct_nocheck"]
```

要点:(1)v2 下每个 tg 的限额作用于**整个子树**,实现方式是 bio 必须逐级通过每一层 tg 的 `block/blk-throttle.c:1786(tg_within_limit)`,超限就停在该层排队;(2)FIFO 规则:同方向已有排队 bio 时新 bio 必须排,即使自己算出来能过;(3)记账基于 100ms slice:`block/blk-throttle.c:852(tg_update_slice)` 决定开新 slice 还是延长,`block/blk-throttle.c:658(throtl_trim_slice)` 按时间把旧的 `bytes_disp/io_disp` 扣掉,`block/blk-throttle.c:791(tg_within_bps_limit)`/`block/blk-throttle.c:768(tg_within_iops_limit)` 按 slice 内已用量算等待 jiffies;(4)`REQ_META`/`REQ_SWAP` 不排队但记账,债务由后续 bio 承担;(5)派发是**自下而上**的:子 tg 的 bio 被移到父 tg 的 `qnode_on_parent`,父 tg 再按自己的限额判断;`block/blk-throttle.c:1047(throtl_dispatch_tg)` 每轮最多 8 个 bio(读 75%/写 25%),`block/blk-throttle.c:1080(throtl_select_dispatch)` 每轮全部 tg 合计 32 个;(6)控制文件写入 `block/blk-throttle.c:1542(tg_set_limit)` 解析 `rbps/wbps/riops/wiops`,`block/blk-throttle.c:755(tg_update_carryover)` 保留已等待量,`block/blk-throttle.c:1270(tg_conf_updated)` 重启 slice、更新子树 `has_rules` 并强制重新调度 timer;(7)删除 cgroup/磁盘时 `block/blk-throttle.c:1672(throtl_pd_offline)` 经 `tg_flush_bios()` 置 `THROTL_TG_CANCELING` 让 timer 把剩余 bio 全部放行并把统计并入父组,`del_gendisk` 时 `block/blk-throttle.c:1747(blk_throtl_cancel_bios)`(`block/genhd.c:761(blk_throtl_cancel_bios)` 调用)则直接 `bio_io_error`。

### 3.6 blk-iolatency(`io.latency`)控制环

设计见文件头注释:每个**配置了 target 的节点**只关心自己的平均延迟;若超标,缩小的不是自己而是**同一父节点下 target 更大(要求更低)的兄弟**的队列深度。两层机制:队列深度限流(`iolat->max_depth` 从 `UINT_MAX` 向 1 收缩)和任务级延迟(`blkcg_use_delay`/`blkcg_add_delay`,见 3.9)。

```text
提交 block/blk-iolatency.c:463(blkcg_iolatency_throttle)
  沿 blkg→parent 逐层:block/blk-iolatency.c:399(check_scale_change) 比较本地 scale_cookie 与父 child_lat.scale_cookie
      ├ 父 cookie 变小(需收紧):block/blk-iolatency.c:373(scale_change) down → max_depth >>= 1
      │   已到 1 仍需收紧 → blkcg_use_delay() 触发任务延迟
      └ 父 cookie 回到默认 → max_depth=UINT_MAX,blkcg_clear_delay,wake all
  block/blk-iolatency.c:286(__blkcg_iolatency_throttle) → rq_qos_wait(rq_wait, iolat_acquire_inflight)
  mod_timer(timer, 1s)
完成 block/blk-iolatency.c:583(blkcg_iolatency_done_bio)  逐层 inflight--
  block/blk-iolatency.c:488(iolatency_record_time)  now - bio->issue_time_ns 记入 per-CPU stats
  窗口到期(cur_win_nsec)→ block/blk-iolatency.c:515(iolatency_check_latencies)
      汇总 per-CPU;延迟 OK 且父 cookie 已默认 → 返回
      OK(≥5 个样本)→ 父 child_lat:block/blk-iolatency.c:329(scale_cookie_change) up
      超标 → 记 scale_grp=iolat,scale_lat=min_lat → scale_cookie_change down
      BLKIOLATENCY_MIN_ADJUST_TIME 500ms 内不重复调整
block/blk-iolatency.c:652(blkiolatency_timer_fn) 每秒:cookie 仍非默认且 5s 无事件 → 清 scale_grp,避免无限期惩罚
block/blk-iolatency.c:729(blkiolatency_enable_work_fn):enable_cnt 跨 0 时冻结队列翻转 enabled 与 QUEUE_FLAG_BIO_ISSUE_TIME
```

`block/blk-iolatency.c:829(iolatency_set_limit)` 解析 `MAJ:MIN target=<usec>|max`;`block/blk-iolatency.c:789(iolatency_set_min_lat_nsec)` 同时调整 `cur_win_nsec` 并增减 `enable_cnt`;`block/blk-iolatency.c:811(iolatency_clear_scaling)` 把父 `child_lat` 复位。`block/blk-iolatency.c:1027(iolatency_pd_offline)` 在 cgroup 删除时清零 target。

### 3.7 blk-iocost(`io.weight` + `io.cost.qos`)控制环

iocost 用"虚拟时间(vtime)"把不同设备的 IO 能力归一:每个 bio 按线性成本模型折算 `cost`,cgroup 的 `vtime` 游标随提交前进,设备全局 `vnow` 以速率 `vrate` 前进;一个 cgroup 的 `vtime + cost ≤ vnow` 即在预算内。权重决定 `vtime` 推进速度换算(`block/blk-iocost.c:707(abs_cost_to_cost)`),`vrate` 则由周期定时器根据延迟达标情况调节。

```text
提交 block/blk-iocost.c:2758(ioc_rqos_throttle)
  calc_vtime_cost → block/blk-iocost.c:1308(iocg_activate)(首次 IO:入 active_iocgs,vtime 对齐 vnow-target,启动周期 timer)
  block/blk-iocost.c:2535(adjust_inuse_and_calc_cost)(按当前 hweight 折算 cost,同时微调 inuse)
  预算内且无等待者 → block/blk-iocost.c:720(iocg_commit_bio)(记 bi_iocost_cost、推进 vtime)
  超预算 → block/blk-iocost.c:2684(iocg_handle_over_budget)
      root 身份/致命信号 → block/blk-iocost.c:1464(iocg_incur_debt)(inuse→0 把份额让出),block/blk-iocost.c:1399(iocg_kick_delay) 施加任务延迟
      否则挂 iocg->waitq,block/blk-iocost.c:1546(iocg_kick_waitq) 用 vbudget 唤醒可负担的等待者并安排 hrtimer
  睡眠直到 wait.committed(由 block/blk-iocost.c:1514(iocg_wake_fn) 代为 commit)
完成 block/blk-iocost.c:2905(ioc_rqos_done_bio) → done_vtime += cost;block/blk-iocost.c:2913(ioc_rqos_done) 统计 rlat/wlat 达标率与 rq_wait
周期 block/blk-iocost.c:2303(ioc_timer_fn)(每 period_us = 2~10× 延迟目标)
  ioc_lat_stat → block/blk-iocost.c:2235(ioc_check_iocgs)(kick_waitq、停用空闲 iocg)
  遍历 active_iocgs:有盈余者计算 donation → block/blk-iocost.c:1914(transfer_surpluses);短缺者 inuse 回到 active
  busy_level 按 rq_wait_pct/missed ppm 升降 → block/blk-iocost.c:1024(ioc_adjust_base_vrate) 调 vrate
  block/blk-iocost.c:2142(ioc_forgive_debts)(设备空闲、100ms 平均用量 <50% 时债务减半)→ block/blk-iocost.c:1097(ioc_start_period)
```

成本模型:`block/blk-iocost.c:899(calc_lcoefs)` 把用户给的 `rbps/rseqiops/rrandiops`(读)与 `wbps/wseqiops/wrandiops` 换成每页/每顺序 IO/每随机 IO 的 vtime 系数;`block/blk-iocost.c:2596(calc_vtime_cost_builtin)` 对读/写取对应系数,`seek_pages > 4096`(16MB)按随机 IO 计,再加页数×每页成本。`block/blk-iocost.c:838(ioc_autop_idx)` 在 `ctrl=auto` 时按 HDD/SSD-QD1/SSD/快速 SSD 选默认参数;`block/blk-iocost.c:796(ioc_refresh_period_us)` 把周期定为延迟目标的 2~10 倍并夹在 1ms~1s。`io.cost.qos` 的 `enable=1` 会 `wbt_disable_default()`(反之 `wbt_enable_default()`),避免两个控制器叠加。`block/blk-iocost.c:2846(ioc_rqos_merge)` 对合并进 request 的 bio 单独计费,预算不足时记债。

### 3.8 blk-wbt(CoDel)状态机

```text
bio 提交 block/blk-wbt.c:646(wbt_wait)
  block/blk-wbt.c:619(bio_to_wbt_flags):读→WBT_READ;可节流写/擦除→WBT_TRACKED(+SWAP/DISCARD);block/blk-wbt.c:601(wbt_should_throttle) 排除 O_DIRECT
  读:记 last_issue;被跟踪:block/blk-wbt.c:588(__wbt_wait) → rq_qos_wait(rq_wait[class], wbt_inflight_cb)
     block/blk-wbt.c:537(get_limit):REQ_HIPRIO(SYNC|META|PRIO|SWAP)或刚被 balance_dirty_pages 睡过→max_depth;
                 REQ_BACKGROUND 或 100ms 内有其它 IO 完成→wb_background;否则 wb_normal;擦除恒为 wb_background
  统计回调未激活 → block/blk-wbt.c:401(rwb_arm_timer)
block/blk-wbt.c:664(wbt_track) → rq->wbt_flags;block/blk-wbt.c:670(wbt_issue) 记录读请求的 sync_issue;
完成 block/blk-wbt.c:248(wbt_done) → block/blk-wbt.c:232(__wbt_done) → block/blk-wbt.c:198(wbt_rqw_done) 唤醒
定时器 block/blk-stat.c:77(blk_stat_timer_fn) 汇总 per-CPU → block/blk-wbt.c:425(wb_timer_fn)
  block/blk-wbt.c:307(latency_exceeded):同步读在途超过窗口/min_lat → LAT_EXCEEDED;读样本 min > min_lat → LAT_EXCEEDED;
                   样本不足 → LAT_UNKNOWN(_WRITES);否则 LAT_OK
  EXCEEDED → block/blk-wbt.c:392(scale_down)(block/blk-rq-qos.c:177(rq_depth_scale_down),step++,max_depth 减半)
  OK / UNKNOWN_WRITES → block/blk-wbt.c:382(scale_up)(step--,上限 3/4×queue_depth)
  UNKNOWN 连续 ≥5 次 → 向 step=0 回归
  block/blk-wbt.c:369(calc_wb_limits):wb_normal=(max_depth+1)/2,wb_background=(max_depth+3)/4
  rwb_arm_timer:窗口 = 100ms×16/sqrt((step+1)<<8),step 越大窗口越短
```

`block/blk-rq-qos.c:110(rq_depth_calc_max_depth)` 对 QD=1 设备特殊处理(保持 2 以便完成时有一个就绪)。默认参数 `RWB_DEF_DEPTH`=16、`RWB_WINDOW_NSEC`=100ms、`RWB_MIN_WRITE_SAMPLES`=3;默认延迟目标 75ms(机械盘)/2ms(非机械盘)(`block/blk-wbt.c:799(wbt_default_latency_nsec)`)。启用:`CONFIG_BLK_WBT_MQ` 下 `block/blk-wbt.c:775(wbt_init_enable_default)` 判定可启用后调 `block/blk-wbt.c:960(wbt_init)`,除非 `QUEUE_FLAG_DISABLE_WBT_DEF`(BFQ 切换时设置,`block/bfq-iosched.c:7351(QUEUE_FLAG_DISABLE_WBT_DEF)`)。写 `wbt_lat_usec` → `block/blk-wbt.c:990(wbt_set_lat)` 在冻结/静默队列后 `block/blk-wbt.c:511(wbt_set_min_lat)` 切换 `WBT_STATE_ON/OFF_MANUAL`。

### 3.9 统计 flush 与任务级延迟惩罚

- **`io.stat`**:`block/blk-cgroup.c:1202(blkcg_print_stat)` 对非 root 先 `css_rstat_flush()` → `block/blk-cgroup.c:1091(blkcg_rstat_flush)` 按 CPU 调 `block/blk-cgroup.c:1015(__blkcg_rstat_flush)`:`llist_del_all` 取下脏 `blkg_iostat_set`,`block/blk-cgroup.c:1000(blkcg_iostat_update)` 把 `cur - last` 的增量累加到 blkg 全局 `iostat`,再把父 blkg 的 `iostat` 挂到父 blkcg 的 llist 逐级向上传播;root 不维护自己的统计,读 `io.stat` 时 `block/blk-cgroup.c:1110(blkcg_fill_root_iostats)` 直接用 `disk_stats` 填充。`block/blk-cgroup.c:1150(blkcg_print_one_stat)` 输出 `dname rbytes= wbytes= rios= wios= dbytes= dios=`,`blkcg_debug_stats` 时追加 `use_delay=`/`delay_nsec=`,再调各策略 `pd_stat_fn`。
- **任务级延迟**:`blkcg_use_delay()`/`blkcg_set_delay()`(`block/blk-cgroup.h` 内联)标记 blkg 并更新 `congestion_count`;控制器调用 `block/blk-cgroup.c:2046(blkcg_schedule_throttle)` 设置 `current->throttle_disk` 并 `set_notify_resume()`;返回用户态时 `include/linux/resume_user_mode.h:41(resume_user_mode_work)` 调 `block/blk-cgroup.c:1996(blkcg_maybe_throttle_current)` → `block/blk-cgroup.c:1930(blkcg_maybe_throttle_blkg)`:沿 parent 取最大 `delay_nsec`(`block/blk-cgroup.c:1873(blkcg_scale_delay)` 每秒衰减一次),上限 250ms,用 `schedule_hrtimeout` 睡眠,可选计入 PSI memstall。`block/blk-cgroup.c:2075(blkcg_add_delay)` 供 iolatency 为 root 身份代发的 bio 记账。
- **`blkg_rwstat`**(`block/blk-cgroup-rwstat.c:8(blkg_rwstat_init)`):percpu_counter + `aux_cnt`,仅 v1 文件与 `blk_should_throtl()` 在非默认层级使用。

## 4. 关键代码走读

### 4.1 `blkg_create()` — `block/blk-cgroup.c:393(blkg_create)`

```c
	/* 若调用者未预分配,则以 GFP_NOWAIT 分配 */
	if (!new_blkg)
		new_blkg = blkg_alloc(blkcg, disk, GFP_NOWAIT);
	blkg = new_blkg;

	/* link parent */
	if (blkcg_parent(blkcg)) {
		blkg->parent = blkg_lookup(blkcg_parent(blkcg), disk->queue);
		if (WARN_ON_ONCE(!blkg->parent)) {
			ret = -ENODEV;
			goto err_free_blkg;
		}
		blkg_get(blkg->parent);
	}

	/* invoke per-policy init */
	for (i = 0; i < BLKCG_MAX_POLS; i++) {
		struct blkcg_policy *pol = blkcg_policy[i];
		if (blkg->pd[i] && pol->pd_init_fn)
			pol->pd_init_fn(blkg->pd[i]);
	}
	/* insert */
	spin_lock(&blkcg->lock);
	ret = radix_tree_insert(&blkcg->blkg_tree, disk->queue->id, blkg);
	if (likely(!ret)) {
		hlist_add_head_rcu(&blkg->blkcg_node, &blkcg->blkg_list);
		list_add(&blkg->q_node, &disk->queue->blkg_list);
		/* ... 对每个 pd 调 pd_online_fn,置 pd->online 与 blkg->online */
	}
	spin_unlock(&blkcg->lock);
```

调用者必须持 `queue_lock`。父 blkg 必须已存在——这是 `blkg_lookup_create()` 自 root 向下逐级创建的原因;插入成功后同一临界区内把 pd 置为 online,因此持任一锁并测 `blkcg_policy_enabled()` 即可安全解引用 pd(见 `blkcg_activate_policy()` 的注释)。`radix_tree_insert` 失败(并发创建)走 `percpu_ref_kill` 释放。

### 4.2 `blkcg_activate_policy()` — `block/blk-cgroup.c:1601(blkcg_activate_policy)`

```c
	list_for_each_entry_reverse(blkg, &q->blkg_list, q_node) {
		struct blkg_policy_data *pd;

		if (blkg->pd[pol->plid])
			continue;
		if (hlist_unhashed(&blkg->blkcg_node))
			continue;

		/* If prealloc matches, use it; otherwise try GFP_NOWAIT */
		if (blkg == pinned_blkg) {
			pd = pd_prealloc;
			pd_prealloc = NULL;
		} else {
			pd = pol->pd_alloc_fn(disk, blkg->blkcg, GFP_NOWAIT);
		}
		/* ... GFP_NOWAIT 失败:pin 住 blkg,放锁用 GFP_NOIO 预分配后 goto retry */

		spin_lock(&blkg->blkcg->lock);
		pd->blkg = blkg;
		pd->plid = pol->plid;
		WRITE_ONCE(blkg->pd[pol->plid], pd);
		if (pol->pd_init_fn)
			pol->pd_init_fn(pd);
		if (pol->pd_online_fn)
			pol->pd_online_fn(pd);
		pd->online = true;
		spin_unlock(&blkg->blkcg->lock);
	}

	__set_bit(pol->plid, q->blkcg_pols);
```

blk-mq 队列先 `blk_mq_freeze_queue`,保证激活期间无 IO 访问 blkg。`blkg_list` 是头插的,所以**反向遍历先初始化父再初始化子**(throtl_pd_init、iolatency_pd_init 都要读父 pd)。全部成功后才置位 `q->blkcg_pols`;失败则 `block/blk-cgroup.c:1563(blkcg_policy_teardown_pds)` 回滚。此后新建的 blkg 由 `blkg_alloc()` 直接按 `blkcg_policy_enabled()` 分配 pd。

### 4.3 `blk_cgroup_bio_start()` — `block/blk-cgroup.c:2220(blk_cgroup_bio_start)`

```c
	cpu = get_cpu();
	bis = per_cpu_ptr(bio->bi_blkg->iostat_cpu, cpu);
	flags = u64_stats_update_begin_irqsave(&bis->sync);

	/* 拆分 bio 已按整块计过字节,只计 ios */
	if (!bio_flagged(bio, BIO_CGROUP_ACCT)) {
		bio_set_flag(bio, BIO_CGROUP_ACCT);
		bis->cur.bytes[rwd] += bio->bi_iter.bi_size;
	}
	bis->cur.ios[rwd]++;

	/* 首次更新:把该 blkg 的 per-CPU iostat 挂到 blkcg 的 per-CPU llist */
	if (!READ_ONCE(bis->lqueued)) {
		struct llist_head *lhead = this_cpu_ptr(blkcg->lhead);

		llist_add(&bis->lnode, lhead);
		WRITE_ONCE(bis->lqueued, true);
	}

	u64_stats_update_end_irqrestore(&bis->sync, flags);
	__css_rstat_updated(&blkcg->css, cpu);
	put_cpu();
```

热路径上无锁:per-CPU 计数用 `u64_stats_sync` 保护 32 位平台的读一致性;`lqueued` 避免重复入队,`__blkcg_rstat_flush()` 清标志时与 `llist_add()` 用 `smp_mb()` 配对。`__css_rstat_updated()` 只是标记该 cgroup 在此 CPU 有更新,真正的汇总在用户读 `io.stat`(或内存压力下的周期 flush)时发生。

### 4.4 `rq_qos_wait()` — `block/blk-rq-qos.c:254(rq_qos_wait)`

```c
	if (!waitqueue_active(&rqw->wait) && acquire_inflight_cb(rqw, private_data))
		return;

	init_wait_func(&data.wq, rq_qos_wake_function);
	first_waiter = prepare_to_wait_exclusive(&rqw->wait, &data.wq,
						 TASK_UNINTERRUPTIBLE);
	/* ... */
	if (!data.got_token && first_waiter && acquire_inflight_cb(rqw, private_data)) {
		finish_wait(&rqw->wait, &data.wq);
		if (data.got_token)	/* 与 waker 同时拿到两个名额,归还一个 */
			cleanup_cb(rqw, private_data);
		return;
	}

	/* we are now relying on the waker to increase our inflight counter. */
	do {
		if (data.got_token)
			break;
		io_schedule();
		set_current_state(TASK_UNINTERRUPTIBLE);
	} while (1);
	finish_wait(&rqw->wait, &data.wq);
```

令牌语义:`acquire_inflight_cb`(wbt 用 `rq_wait_inc_below(rqw, limit)`,iolatency 用 `max_depth`)成功即自增在途数并返回;失败则入队。关键点是**名额由唤醒者分配**:`block/blk-rq-qos.c:205(rq_qos_wake_function)` 在遍历等待队列时调用 `cb`,成功才唤醒并把 `got_token` 置真,失败返回 -1 中断唤醒循环——避免惊群后大家又都睡回去。`first_waiter` 的再检查保证前向进度(入队前可能已无人 in-flight 却无人唤醒)。

### 4.5 `__blk_throtl_bio()` — `block/blk-throttle.c:1814(__blk_throtl_bio)`

```c
	while (true) {
		if (tg_within_limit(tg, bio, rw)) {
			/* 限额内:计 iops(及 bps)直接放行,并 trim slice */
			throtl_charge_iops_bio(tg, bio);
			throtl_trim_slice(tg, rw);
		} else if (bio_issue_as_root_blkg(bio)) {
			/* REQ_META/REQ_SWAP:记债直接放行 */
			throtl_charge_bps_bio(tg, bio);
			throtl_charge_iops_bio(tg, bio);
		} else {
			break;	/* 超限:跳出,在本层排队 */
		}
		/* 本层放行,向上爬一层;到顶层则直接执行 */
		qn = &tg->qnode_on_parent[rw];
		sq = sq->parent_sq;
		tg = sq_to_tg(sq);
		if (!tg) {
			bio_set_flag(bio, BIO_BPS_THROTTLED);
			goto out_unlock;
		}
	}
	/* out-of-limit, queue to @tg ... */
	td->nr_queued[rw]++;
	throtl_add_bio_tg(bio, qn, tg);
	throttled = true;
	if (tg->flags & THROTL_TG_WAS_EMPTY ||
	    tg->flags & THROTL_TG_IOPS_WAS_EMPTY) {
		tg_update_disptime(tg);
		throtl_schedule_next_dispatch(tg->service_queue.parent_sq, true);
	}
```

循环从 bio 所属 blkg 的 tg 开始:`qn` 保存"上一层放行时用的 qnode",这样一旦在某一层超限,bio 会用上层的 `qnode_on_parent` 排队(而不是本层的 `qnode_on_self`),保持来源可区分。到顶层置 `BIO_BPS_THROTTLED`,后续 rq_qos 阶段不再重复 bps 记账。返回 `true` 表示 bio 已被接管,调用方 `submit_bio_noacct()` 直接返回。

### 4.6 `throtl_pending_timer_fn()` — `block/blk-throttle.c:1128(throtl_pending_timer_fn)`

```c
again:
	parent_sq = sq->parent_sq;
	dispatched = false;
	while (true) {
		if (throtl_select_dispatch(sq))
			dispatched = true;
		if (throtl_schedule_next_dispatch(sq, false))
			break;
		/* this dispatch windows is still open, relax and repeat */
		spin_unlock_irq(&q->queue_lock);
		cpu_relax();
		spin_lock_irq(&q->queue_lock);
	}
	if (!dispatched)
		goto out_unlock;
	if (parent_sq) {
		/* @parent_sq is another throl_grp, propagate dispatch */
		if (tg->flags & THROTL_TG_WAS_EMPTY ||
		    tg->flags & THROTL_TG_IOPS_WAS_EMPTY) {
			tg_update_disptime(tg);
			if (!throtl_schedule_next_dispatch(parent_sq, false)) {
				sq = parent_sq;	/* window is already open, repeat */
				tg = sq_to_tg(sq);
				goto again;
			}
		}
	} else {
		/* reached the top-level, queue issuing */
		queue_work(kthrotld_workqueue, &td->dispatch_work);
	}
```

每个 `throtl_service_queue` 自己带 timer,到期时把子 tg 中"已到 disptime"的 bio 往上挪一层(`throtl_select_dispatch` 只处理 `disptime <= jiffies` 的 tg)。若本层因此首次非空(`WAS_EMPTY`),还要向上传播:父窗口未开就 arm 父 timer,已开就直接 `goto again` 在父层继续派发。到 `td->service_queue` 后交给 workqueue 用 `submit_bio_noacct_nocheck()` 重放,避免在定时器上下文提交 bio。`block/blk-throttle.c:453(throtl_schedule_pending_timer)` 把到期时间夹在 8 个 slice 内,防止配置变更后睡过头。

### 4.7 `check_scale_change()` — `block/blk-iolatency.c:399(check_scale_change)`

```c
	lat_info = &parent->child_lat;
	cur_cookie = atomic_read(&lat_info->scale_cookie);
	scale_lat = READ_ONCE(lat_info->scale_lat);

	if (cur_cookie < our_cookie)
		direction = -1;
	else if (cur_cookie > our_cookie)
		direction = 1;
	else
		return;

	if (!atomic_try_cmpxchg(&iolat->scale_cookie, &our_cookie, cur_cookie))
		return;	/* Somebody beat us to the punch, just bail. */
	if (direction < 0 && iolat->min_lat_nsec) {
		/* ... 受保护组自身样本 <5% 时不因这次收紧而缩深度 */
	}
	/* We're as low as we can go. */
	if (iolat->max_depth == 1 && direction < 0) {
		blkcg_use_delay(lat_to_blkg(iolat));
		return;
	}
	/* We're back to the default cookie, unthrottle all the things. */
	if (cur_cookie == DEFAULT_SCALE_COOKIE) {
		blkcg_clear_delay(lat_to_blkg(iolat));
		iolat->max_depth = UINT_MAX;
		wake_up_all(&iolat->rq_wait.wait);
		return;
	}

	scale_change(iolat, direction > 0);
```

父子通过 **cookie** 解耦:父在 `child_lat.scale_cookie` 上做增减(`scale_cookie_change`,上调加 `qd/16`、下调减 `qd/2`),每个子在自己的 IO 路径上比较"我上次看到的 cookie"与"父当前 cookie"来决定方向;cookie 相等则零开销返回。`DEFAULT_SCALE_COOKIE`(1000000)表示未节流;收紧到深度 1 仍不够,就改用任务级延迟(`blkcg_use_delay`),这也是 iolatency 唯一会让提交路径调用 `blkcg_schedule_throttle()` 的情形。

### 4.8 `ioc_rqos_throttle()` — `block/blk-iocost.c:2758(ioc_rqos_throttle)`

```c
	abs_cost = calc_vtime_cost(bio, iocg, false);
	if (!abs_cost)
		return;
	if (!iocg_activate(iocg, &now))
		return;
	iocg->cursor = bio_end_sector(bio);
	vtime = atomic64_read(&iocg->vtime);
	cost = adjust_inuse_and_calc_cost(iocg, vtime, abs_cost, &now);
	if (!waitqueue_active(&iocg->waitq) && !iocg->abs_vdebt &&	/* 预算内 */
	    time_before_eq64(vtime + cost, now.vnow)) {
		iocg_commit_bio(iocg, bio, abs_cost, cost);
		return;
	}
	/* 超预算:root 身份/致命信号 → 记债;否则挂到 waitq */
	use_debt = bio_issue_as_root_blkg(bio) || fatal_signal_pending(current);
	ioc_locked = use_debt || READ_ONCE(iocg->abs_vdebt);
retry_lock:
	/* ... 按需持 ioc->lock + waitq.lock 调 iocg_handle_over_budget(),再放锁 */
	switch (action) {
	case action_retry:
		ioc_locked = true;
		goto retry_lock;
	case action_return:	/* action_commit 则先 iocg_commit_bio() 再 return */
		return;
	case action_wait:
		break;
	}
	/* ... 此后在 wait.committed 为真前 io_schedule() 睡眠,再 finish_wait() */
```

与 rq_qos_wait 不同,iocost 的等待者带自己的 `abs_cost`,唤醒者 `iocg_wake_fn()` 按预算 `-cost` 逐个放行并代为 `iocg_commit_bio`,提交者醒来时 vtime 已被推进。锁分两档:只有涉及债务(`abs_vdebt`,会改 `inuse` 并向上传播权重)或 `action_retry` 时才需要 `ioc->lock`。`iocg_activate()` 对"有活跃子孙"(`child_active_sum`)或"祖先链上已有活跃节点"的 iocg 返回 false(按 root 处理),即 iocost 维持活跃节点互不为祖先/后代的状态,只在叶子 cgroup 上计费。

### 4.9 `wb_timer_fn()` — `block/blk-wbt.c:425(wb_timer_fn)`

```c
	status = latency_exceeded(rwb, cb->stat);

	/* ... */
	switch (status) {
	case LAT_EXCEEDED:
		scale_down(rwb, true);
		break;
	case LAT_OK:
		scale_up(rwb);
		break;
	case LAT_UNKNOWN_WRITES:
		/* 只有写:允许 step 为负,提升写性能 */
		scale_up(rwb);
		break;
	case LAT_UNKNOWN:
		if (++rwb->unknown_cnt < RWB_UNKNOWN_BUMP)
			break;
		if (rqd->scale_step > 0)
			scale_up(rwb);
		else if (rqd->scale_step < 0)
			scale_down(rwb, false);
		break;
	default:
		break;
	}

	/* Re-arm timer, if we have IO in flight */
	if (rqd->scale_step || inflight)
		rwb_arm_timer(rwb);
```

`cb->stat[]` 由 `blk_stat_timer_fn()` 在调用前用 per-CPU 桶汇总好,按 `block/blk-wbt.c:701(wbt_data_dir)` 分 READ/WRITE 两桶。`latency_exceeded()` 先看"同步读在途时间"(flooded 设备上单个读可能几个窗口都没完成),再看读最小延迟是否超 `min_lat_nsec`。缩放快速(`scale_down` 硬限速时直接 `step++` 减半),恢复缓慢(`scale_up` 每次只回退一步,`scaled_max` 标志封顶),符合 CoDel"降快升慢"的思想。`scale_step == 0 && 无在途` 时不再武装定时器,系统零开销。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 位置 | 作用 |
| ---- | ---- | ---- |
| `BLK_CGROUP` | `init/Kconfig:1130` | 通用 blkcg 基础设施,注册 `io`/`blkio` 控制器与 `io.stat`;`CONFIG_MEMCG` 下 `.depends_on = memory_cgrp_id`(`block/blk-cgroup.c:1539(io_cgrp_subsys)` 内) |
| `BLK_CGROUP_RWSTAT` | `block/Kconfig:42` | legacy `blkg_rwstat`,被 `BLK_DEV_THROTTLING` 与 BFQ 选中 |
| `BLK_CGROUP_PUNT_BIO` | `block/Kconfig:45` | `blkcg_punt_bio_submit()`,由 btrfs 选中 |
| `BLK_CGROUP_FC_APPID` | `block/Kconfig:145` | `fc_app_id`,依赖 `NVME_FC` |
| `BLK_DEV_THROTTLING` | `block/Kconfig:106` | blk-throttle(`io.max`) |
| `BLK_CGROUP_IOLATENCY` | `block/Kconfig:134` | `io.latency` |
| `BLK_CGROUP_IOCOST` | `block/Kconfig:154` | `io.weight`;select `BLK_RQ_ALLOC_TIME`(`block/Kconfig:39`,记录 `rq->alloc_time_ns` 供 `ioc_rqos_done` 用) |
| `BLK_CGROUP_IOPRIO` | `block/Kconfig:164` | `io.prio.class` |
| `BLK_WBT` / `BLK_WBT_MQ` | `block/Kconfig:118` / `:127` | wbt 支持;后者默认 y,决定 `block/blk-wbt.c:739(__wbt_enable_default)` 是否自动启用 |
| `BLK_DEBUG_FS` | `block/Kconfig:173` | `/sys/kernel/debug/block/<dev>/rqos/<wbt|latency|cost>/`;只有 wbt 提供 `debugfs_attrs`(`block/blk-wbt.c:933(wbt_debugfs_attrs)`:`curr_win_nsec`、`enabled`、`id`、`inflight`、`min_lat_nsec`、`unknown_cnt`、`wb_normal`、`wb_background`),iolatency/iocost 目录为空 |

### 5.2 cgroup 控制文件

| 文件(层级/位置) | 实现 | 格式 |
| ---- | ---- | ---- |
| `io.stat`(v2,所有 cgroup) | `block/blk-cgroup.c:1219(blkcg_files)` → `blkcg_print_stat` | `8:16 rbytes=N wbytes=N rios=N wios=N dbytes=N dios=N`;`blkcg_debug_stats=1` 时追加 `use_delay=`/`delay_nsec=`、iolatency 的 `depth= avg_lat= win=`(`block/blk-iolatency.c:948(iolatency_pd_stat)`)、iocost 的 `cost.wait= cost.indebt= cost.indelay=`;iocost 启用时始终有 `cost.vrate=`(root)与 `cost.usage=`(`block/blk-iocost.c:3178(ioc_pd_stat)`)。**本版本没有 `io.cost.stat` 文件** |
| `io.max`(v2,非 root) | `block/blk-throttle.c:1624(throtl_files)` → `tg_set_limit`/`block/blk-throttle.c:1535(tg_print_limit)` | `8:16 rbps=N wbps=N riops=N wiops=N`,值 `max` 表示不限;首次写入触发 `blk_throtl_init()` |
| `io.latency`(v2,非 root) | `block/blk-iolatency.c:1060(iolatency_files)` → `iolatency_set_limit` | `8:16 target=<微秒>` 或 `target=max`;首次写入触发 `blk_iolatency_init()` |
| `io.weight`(v2,非 root) | `block/blk-iocost.c:3654(ioc_files)` → `block/blk-iocost.c:3225(ioc_weight_write)` | `default 100`、`8:16 200`、`8:16 default`,范围 1–10000;**需先在 root 启用 `io.cost.qos`**,否则 `blkg_conf_prep` 返回 `-EOPNOTSUPP` |
| `io.cost.qos`(v2,仅 root) | 同上 → `block/blk-iocost.c:3353(ioc_qos_write)`/`block/blk-iocost.c:3328(ioc_qos_show)` | `8:16 enable=1 ctrl=auto\|user rppm=… rlat=<微秒> wppm=… wlat=<微秒> min=<比率> max=<比率>`;首次写入触发 `blk_iocost_init()`,并互斥地关/开 wbt |
| `io.cost.model`(v2,仅 root) | 同上 → `block/blk-iocost.c:3556(ioc_cost_model_write)` | `8:16 ctrl=user model=linear rbps=… rseqiops=… rrandiops=… wbps=… wseqiops=… wrandiops=…` |
| `io.prio.class`(v1/v2) | `block/blk-ioprio.c:116(ioprio_files)` → `block/blk-ioprio.c:82(ioprio_set_prio_policy)` | `no-change`、`promote-to-rt`、`restrict-to-be`、`idle`、`none-to-rt`(= promote-to-rt) |
| `io.pressure` | PSI | 见 `Documentation/admin-guide/cgroup-v2.rst` 与 `Documentation/accounting/psi.rst` |
| `blkio.reset_stats`(v1) | `block/blk-cgroup.c:1227(blkcg_legacy_files)` → `block/blk-cgroup.c:663(blkcg_reset_stats)` | 写任意值清零 blkg iostat 与各 pd 统计 |
| `blkio.throttle.{read,write}_{bps,iops}_device`、`throttle.io_service_bytes[_recursive]`、`throttle.io_serviced[_recursive]`(v1) | `block/blk-throttle.c:1442(throtl_legacy_files)` → `block/blk-throttle.c:1353(tg_set_conf)` | `8:16 <值>`;v1 层级是"扁平"的,tg 的 `parent_sq` 直接指向 `td->service_queue`(`block/blk-throttle.c:299(throtl_pd_init)`) |

控制文件写入的通用前置:`blkg_conf_init()` → `block/blk-cgroup.c:791(blkg_conf_open_bdev)`(解析 `MAJ:MIN`,拒绝分区,`blkdev_get_no_open` 并持 `q->rq_qos_mutex` 直到 `blkg_conf_close_bdev()`)→ `block/blk-cgroup.c:845(blkg_conf_prep)`(持 `blkcg_mutex`+`queue_lock` 查找/逐级创建 blkg,返回时 `queue_lock` 仍持有)→ 策略解析 → `block/blk-cgroup.c:959(blkg_conf_unprep)` 放 `queue_lock` → `block/blk-cgroup.c:971(blkg_conf_close_bdev)`。锁序 `rq_qos_mutex` → `blkcg_mutex` → `queue_lock` → `blkcg->lock`,模块初始化(`*_init`)正是在 `rq_qos_mutex` 保护下与 `rq_qos_add()` 原子进行的。

### 5.3 sysfs、模块参数与 trace

- `/sys/block/<dev>/queue/wbt_lat_usec`(`block/blk-sysfs.c:731(queue_wb_lat)`):读返回当前目标(微秒,禁用为 0,无 wbt 为 `-EINVAL`);写 `N`(>0)启用并设目标,`0` 关闭,`-1` 恢复默认。**本版本没有 `wbt_account` 属性**。
- `/sys/block/<dev>/queue/nr_requests`:blk-mq 的 `nr_requests` 不直接通知 rq_qos;wbt/iocost 关心的是驱动通过 `block/blk-settings.c:1032(blk_set_queue_depth)` 报告的 `q->queue_depth`。
- 模块参数 `block/blk-cgroup.c:2281(blkcg_debug_stats)`(bool,0644):`io.stat` 追加延迟与策略内部统计。
- tracepoint:`wbt_stat`/`wbt_lat`/`wbt_step`/`wbt_timer`(`include/trace/events/wbt.h`);`iocost_ioc_vrate_adj`、`iocost_inuse_*` 等(`include/trace/events/iocost.h`);throttle 走 blktrace 消息(`block/blk-throttle.c:113(throtl_log)`)。

## 6. 与其他模块的交互

- **bio/提交路径**:bio 分配即关联 blkg(`bio_init`),拆分/克隆保持关联;`submit_bio_noacct` → throttle → `submit_bio_noacct_nocheck` → blk-mq。见 [02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)(rq_qos 钩子全部在 blk-mq 路径,bio-based 队列如 dm 无 rq_qos;blk-throttle 例外,它在 bio 层生效)。
- **cgroup 核心**:`css_alloc/online/offline/free/rstat_flush` 回调、`cgroup_add_dfl_cftypes()`、`css_rstat_flush()`、`cgroup_subsys_on_dfl()` 区分 v1/v2 语义;与 memcg 的 `.depends_on`,与 cgroup writeback(`cgwb_list`、`blkcg_pin_online`)。memcg 的 cgroup 基础见 [40-mm-memcg.md](../memory/40-mm-memcg.md)(本系列未单独写 cgroup 核心文档)。
- **回写与内存管理**:wbt 的上游是页缓存回写 [35-mm-page-cache.md](../memory/35-mm-page-cache.md):`wb_recent_wait()` 读 `bdi->last_bdp_sleep` 判断刚被 `balance_dirty_pages` 限过速的写者,`REQ_BACKGROUND` 来自 background writeback;反过来 `blk_cgroup_congested()` 让 readahead(`mm/readahead.c:577(page_cache_sync_ra)` 等)与 swap 限速(`mm/swapfile.c:3982(__folio_throttle_swaprate)`)在 cgroup 被节流时退让。
- **I/O 调度器**:`io.prio.class` 的结果写入 `bio->bi_ioprio`,由 mq-deadline/bfq/kyber 消费,见 [05-block-iosched.md](./05-block-iosched.md);BFQ 自带 cgroup 权重支持,切换到 BFQ 时禁用 wbt 默认启用(`QUEUE_FLAG_DISABLE_WBT_DEF`)并 `blk_stat_enable_accounting()`。ioprio 的 task 侧与 `ioprio_set(2)` 见 [01-block-bdev.md](./01-block-bdev.md)。
- **等待/定时器**:`rq_qos_wait()` 建立在独占等待队列与 `io_schedule()` 之上([49-wait-queue.md](../sync/49-wait-queue.md));iolatency/wbt 用 `timer_list`,iocost 混用 `timer_list`(周期)与 hrtimer(`waitq_timer`),任务级延迟用 `schedule_hrtimeout`。
- **gendisk/队列生命周期**:`blkcg_init_disk`/`blkcg_exit_disk`、`wbt_init_enable_default`/`rq_qos_exit`/`blk_throtl_cancel_bios` 挂在 `blk_register_queue()`/`del_gendisk()`/`disk_release()`([01-block-bdev.md](./01-block-bdev.md)、[04-block-queue-limits.md](./04-block-queue-limits.md))。
- **驱动/多层设备**:`blk_set_queue_depth()` 通知 wbt/iocost;NVMe multipath 下 rq_qos 的 bio flag 可能跨队列,`rq_qos_done_bio()` 做了检查;FC 驱动(lpfc/nvme-fc)读写 `fc_app_id`。
- **PSI**:iolatency/iocost 的延迟可选计入 memory pressure(`use_memdelay`),`io.pressure` 由 PSI 通用框架提供。

## 7. 参考资料

- `Documentation/admin-guide/cgroup-v2.rst` — "IO" 节(`io.stat`/`io.max`/`io.latency`/`io.weight`/`io.cost.qos`/`io.cost.model`/`io.prio.class`/`io.pressure`)与 "IO Latency"、"IO Priority" 节
- `Documentation/admin-guide/cgroup-v1/blkio-controller.rst` — v1 `blkio.throttle.*` 文件
- `Documentation/block/ioprio.rst` — I/O 优先级与 `io.prio.class`
- `Documentation/block/stat.rst` — `/sys/block/<dev>/stat` 与 cgroup `io.stat` 的键说明
- `Documentation/block/writeback_cache_control.rst` — 设备易失写回缓存与 flush/FUA(wbt 作用对象的背景)
- 本系列:[00-block-overview.md](./00-block-overview.md)、[02-block-bio.md](./02-block-bio.md)、[03-block-blk-mq.md](./03-block-blk-mq.md)、[04-block-queue-limits.md](./04-block-queue-limits.md)、[05-block-iosched.md](./05-block-iosched.md)、[01-block-bdev.md](./01-block-bdev.md)
- 其他目录:[35-mm-page-cache.md](../memory/35-mm-page-cache.md)、[40-mm-memcg.md](../memory/40-mm-memcg.md)、[49-wait-queue.md](../sync/49-wait-queue.md)
