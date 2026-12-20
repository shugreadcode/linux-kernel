# 10 TCP 拥塞控制与丢失恢复

> **对应源码**:`net/ipv4/tcp_cong.c`、`net/ipv4/tcp_input.c`、`net/ipv4/tcp_output.c`、`net/ipv4/tcp_timer.c`、`net/ipv4/tcp_recovery.c`、`net/ipv4/tcp_cubic.c`、`net/ipv4/tcp_bbr.c`、`net/ipv4/tcp_dctcp.c`、`net/ipv4/bpf_tcp_ca.c`、`net/ipv4/tcp.c`、`net/ipv4/sysctl_net_ipv4.c`、`include/net/tcp.h`、`include/net/tcp_ecn.h`、`include/linux/tcp.h`
> **内核版本**:v7.3.9

## 1. 概述

TCP 发送方永远在回答两个问题:**现在可以往网络里放多少数据**(cwnd,拥塞窗口),以及**哪些数据丢了、什么时候重传**。本篇讲的"发送控制环"就是围绕这两个问题的全部机制:ACK 到达后如何被 `tcp_ack()` 拆解成 RTT 样本、速率样本和 SACK 记分板;`tcp_fastretrans_alert()` 这台状态机(Open/Disorder/CWR/Recovery/Loss)如何在 RACK、DUPACK、ECE、RTO 的驱动下切换;`tcp_cong_control()` 如何把"增窗"交给可插拔的 `tcp_congestion_ops`(CUBIC/BBR/Reno/DCTCP…),把"减窗"交给 PRR;以及 `tcp_write_xmit()` 在真正发包时怎样用 `tcp_cwnd_test()`、pacing 和 TSQ 把 cwnd 变成实际的发送节奏。

它在协议栈中的位置:[09-net-tcp.md](./09-net-tcp.md) 讲的 `tcp_rcv_established()` 在 step 5 调用 `tcp_ack()`(`net/ipv4/tcp_input.c:6728`),ACK 处理完再把数据交给 `tcp_data_queue()`;发送侧 `tcp_sendmsg()`/`__tcp_push_pending_frames()` 进入 `tcp_write_xmit()`(`net/ipv4/tcp_output.c:2964`)。本篇的入口因此有三类:ACK 入口 `tcp_ack`(`net/ipv4/tcp_input.c:4277`)、定时器入口 `tcp_retransmit_timer`(`net/ipv4/tcp_timer.c:538`)和输出入口 `tcp_write_xmit`。

```mermaid
flowchart TD
    subgraph RX["ACK 处理(软中断上下文,持 sock 锁)"]
        A["tcp_rcv_established<br/>net/ipv4/tcp_input.c:6550"] --> B["tcp_ack<br/>tcp_input.c:4277"]
        B --> C["tcp_clean_rtx_queue<br/>RTT 样本 / pkts_acked / 速率样本锚点"]
        B --> D["tcp_fastretrans_alert<br/>状态机 + RACK/NewReno 丢包检测"]
        B --> E["tcp_rate_gen → tcp_cong_control<br/>icsk_ca_ops->cong_avoid / cong_control"]
        E --> F["tcp_xmit_recovery<br/>快速重传 / F-RTO 新数据"]
    end
    subgraph TX["发送(进程上下文或 TSQ workqueue)"]
        G["tcp_write_xmit<br/>net/ipv4/tcp_output.c:2964"] --> H["tcp_pacing_check → tcp_cwnd_test<br/>→ tcp_snd_wnd_test → tcp_small_queue_check"]
        H --> I["tcp_transmit_skb<br/>tcp_rate_skb_sent 快照"]
        I --> J["tcp_cwnd_validate / tcp_schedule_loss_probe"]
    end
    subgraph TIMER["定时器 tcp_write_timer_handler"]
        T1["ICSK_TIME_RETRANS<br/>tcp_retransmit_timer → tcp_enter_loss"] 
        T2["ICSK_TIME_LOSS_PROBE<br/>tcp_send_loss_probe"]
        T3["ICSK_TIME_REO_TIMEOUT<br/>tcp_rack_reo_timeout"]
    end
    F -.-> G
    D -. 置 FLAG_SET_XMIT_TIMER .-> TIMER
    TIMER --> D
```

### 1.1 v7.3.9 与旧版内核/教科书的命名差异

下面这些名字在旧文档里很常见,但在本仓库中**不存在或已改名**。本文一律以源码为准:

| 旧名称 | v7.3.9 中的实际情况 |
| ------ | ------------------- |
| `tcp_rate.c`(旧版位于 `net/ipv4/`) | **v7.3.9 中已无此文件**。`tcp_rate_skb_sent()` 在 `net/ipv4/tcp_output.c:1473`,`tcp_rate_gen()`/`tcp_rate_skb_delivered()` 在 `net/ipv4/tcp_input.c:1725`/`:1809`,`tcp_rate_check_app_limited()` 在 `net/ipv4/tcp.c:1102` |
| `tcp_mark_tcp_lost()` | 改名 `tcp_mark_skb_lost()`(`net/ipv4/tcp_input.c:1330`) |
| `tcp_cwnd_validation()` | 改名 `tcp_cwnd_validate()`(`net/ipv4/tcp_output.c:2156`),且增加了 `is_cwnd_limited` 入参 |
| `tcp_update_cwnd()`/直接写 `tp->snd_cwnd` | 改为访问器 `tcp_snd_cwnd()`/`tcp_snd_cwnd_set()`(`include/net/tcp.h:1532`/`:1537`),并引入 `snd_cwnd_clamp` 上限(`TCP_MAX_SND_CWND`,`include/net/tcp.h:1530`) |
| `cwnd_event(CA_EVENT_TX_START)` | 拆成独立回调 `cwnd_event_tx_start`,`tcp_ca_event()`(`include/net/tcp.h:1458`)对 `CA_EVENT_TX_START` 直接分派 |
| `tcp_init_cwnd()` 在 `tcp_output.c` | 现位于 `net/ipv4/tcp_input.c:1203` |
| `tcp_clamp_rto()` | 不存在;对应逻辑是 `tcp_clamp_rto_to_user_timeout()`(`net/ipv4/tcp_timer.c:28`)与 `tcp_bound_rto()`(`include/net/tcp.h:874`) |
| `tcp_retransmit_collapse()`/`tcp_retransmit_high()`/`tcp_retransmit_stamp()` | 改为 `tcp_retrans_try_collapse()`(`net/ipv4/tcp_output.c:3509`,受 `tcp_retrans_collapse` sysctl 控制);时间戳字段是 `tp->retrans_stamp` |
| `tcp_tasklet_func()`/`tcp_tsq_handler` 的 tasklet | TSQ 改为 workqueue:`tcp_wfree()` → `system_bh_wq` → `tcp_tsq_workfn()`(`net/ipv4/tcp_output.c:1304`) |
| FACK(`tcp_fack`、`packets_out - sacked_out` 判据) | 已删除;`tcp_time_to_recover()`(`net/ipv4/tcp_input.c:2718`)只剩 `lost_out != 0`,FACK 的位置由 RACK 接管 |
| `tcp_rack_init()`/`tcp_rack_update_reordering()`/`tcp_rack_elastic()` | 不存在;`tp->rack` 在 `tcp_init_sock()` 中直接初始化(`net/ipv4/tcp.c:465`),`tcp_rack_update_reo_wnd()` 在 `net/ipv4/tcp_input.c:4251` |
| `tcp_init_cwr()`/`tcp_check_cwnd_reduction()`/`tcp_keep_open()`/`tcp_hybrid_update()`/`tcp_pacing_shift()`/`tcp_internal_pacing()` | 均不存在;分别是 `tcp_init_cwnd_reduction()`、`tcp_cwnd_reduction()`、`tcp_try_keep_open()`、(无)、`sk->sk_pacing_shift`、`tcp_needs_internal_pacing()` |
| `tcp_ecn_rcv_est()`/`tcp_ecn_rcv_cwr()` | 不存在;数据段 ECN 处理是 `tcp_data_ecn_check()`(`net/ipv4/tcp_input.c:345`),CWR 接收是 `tcp_ecn_accept_cwr()`(`include/net/tcp_ecn.h:48`);此外新增 AccECN(RFC 9768)整套函数 `tcp_accecn_*` |

## 2. 关键数据结构

| 结构/符号 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct tcp_congestion_ops` | 拥塞控制算法回调表:`cong_avoid` 或 `cong_control` 二选一、`ssthresh`、`undo_cwnd`(必选),`set_state`/`cwnd_event`/`cwnd_event_tx_start`/`in_ack_event`/`pkts_acked`/`min_tso_segs`/`sndbuf_expand`/`get_info`/`init`/`release`(可选),以及 `name`、`owner`、`list`、`key`、`flags` | `include/net/tcp.h:1330` |
| `TCP_CONG_NON_RESTRICTED`/`TCP_CONG_NEEDS_ECN`/`TCP_CONG_NEEDS_ACCECN`/`TCP_CONG_ECT_1_NEGOTIATION`/`TCP_CONG_NO_FALLBACK_RFC3168` | `ops->flags`:无特权可用 / 要求 ECN / 要求 AccECN / 握手期用 ECT(1) / 不允许回退到 RFC3168 | `include/net/tcp.h:1282` 起 |
| `enum tcp_ca_event` / `enum tcp_ca_ack_event_flags` | `cwnd_event()` 的事件:`CA_EVENT_TX_START`、`CA_EVENT_CWND_RESTART`、`CA_EVENT_COMPLETE_CWR`、`CA_EVENT_LOSS`、`CA_EVENT_ECN_NO_CE`、`CA_EVENT_ECN_IS_CE`;`in_ack_event()` 的标志:`CA_ACK_SLOWPATH`、`CA_ACK_WIN_UPDATE`、`CA_ACK_ECE` | `include/net/tcp.h:1256`、`include/net/tcp.h:1266` |
| `struct rate_sample` | 一次 ACK 产生的投递速率样本:`prior_mstamp`、`prior_delivered(_ce)`、`delivered(_ce)`、`interval_us`、`snd/rcv_interval_us`、`rtt_us`、`losses`、`acked_sacked`、`prior_in_flight`、`last_end_seq`、`is_app_limited`、`is_retrans`、`is_ack_delayed` | `include/net/tcp.h:1311` |
| `struct ack_sample` | `pkts_acked()` 的参数:`pkts_acked`、`rtt_us`、`in_flight` | `include/net/tcp.h:1297` |
| `struct tcp_skb_cb` 的 `tx.*` 子结构 | 每个 skb 发送时的投递快照:`is_app_limited:1`、`delivered_ce:20`、`delivered`、`first_tx_mstamp`、`delivered_mstamp`;`sacked` 字段上的 `TCPCB_SACKED_ACKED`/`TCPCB_SACKED_RETRANS`/`TCPCB_LOST`/`TCPCB_EVER_RETRANS` 构成记分板 | `include/net/tcp.h:1113`、`include/net/tcp.h:1095` |
| `struct tcp_sock` 的拥塞控制字段 | `snd_cwnd`、`snd_ssthresh`、`snd_cwnd_clamp`、`snd_cwnd_cnt`、`snd_cwnd_stamp`、`snd_cwnd_used`、`max_packets_out`、`is_cwnd_limited`、`cwnd_usage_seq`、`prior_cwnd`、`prior_ssthresh`、`high_seq`、`undo_marker`/`undo_retrans`、`retrans_stamp`、`prr_delivered`/`prr_out`、`reordering`/`reord_seen`、`app_limited`、`rate_delivered`/`rate_interval_us`/`rate_app_limited`、`lost`/`delivered`/`delivered_ce`、`tlp_high_seq`/`tlp_retrans`、`frto`、`tsorted_sent_queue` | `include/linux/tcp.h:200` |
| `struct tcp_rack`(嵌入 `tcp_sock.rack`) | RACK 状态:`mstamp`、`rtt_us`、`end_seq`(最近被 (S)ACK 的"最新"包)、`reo_wnd_steps`、`reo_wnd_persist`、`dsack_seen`、`advanced`、`last_delivered` | `include/linux/tcp.h:386` |
| `struct inet_connection_sock` 的 `icsk_ca_*` | `icsk_ca_ops`(当前算法)、`icsk_ca_state`(CA 状态)、`icsk_ca_priv[104 字节]`(算法私有区)、`icsk_ca_initialized`/`icsk_ca_setsockopt`/`icsk_ca_dst_locked` | `include/net/inet_connection_sock.h:81` |
| `ICSK_TIME_RETRANS`/`ICSK_TIME_PROBE0`/`ICSK_TIME_LOSS_PROBE`/`ICSK_TIME_REO_TIMEOUT` | 四个共用 `sk->tcp_retransmit_timer` 的事件类型,`icsk_pending` 记录当前挂的是哪一个 | `include/net/inet_connection_sock.h:146` |
| `enum sk_pacing` | `SK_PACING_NONE`/`SK_PACING_NEEDED`/`SK_PACING_FQ`:不 pacing / TCP 内部 hrtimer pacing / 交给 sch_fq | `include/net/sock.h:612` |
| `tcp_cong_list` + `tcp_cong_list_lock` | 已注册算法链表,读侧 RCU、写侧自旋锁 | `net/ipv4/tcp_cong.c:22` |

### 2.1 `struct tcp_congestion_ops`:两种接入方式

`include/net/tcp.h:1330`,节选:

```c
struct tcp_congestion_ops {
	/* (a) "classic" response: calculate new cwnd. */
	void (*cong_avoid)(struct sock *sk, u32 ack, u32 acked);
	/* (b) "custom" response: call when packets are delivered to update
	 * cwnd and pacing rate, after all the ca_state processing. */
	void (*cong_control)(struct sock *sk, u32 ack, int flag, const struct rate_sample *rs);
	u32 (*ssthresh)(struct sock *sk);            /* return slow start threshold (required) */
	void (*set_state)(struct sock *sk, u8 new_state);
	void (*cwnd_event)(struct sock *sk, enum tcp_ca_event ev);
	void (*cwnd_event_tx_start)(struct sock *sk);  /* CA_EVENT_TX_START 专用 */
	void (*in_ack_event)(struct sock *sk, u32 flags);
	void (*pkts_acked)(struct sock *sk, const struct ack_sample *sample);
	u32 (*min_tso_segs)(struct sock *sk);
	u32  (*undo_cwnd)(struct sock *sk);          /* new value of cwnd after loss (required) */
	u32 (*sndbuf_expand)(struct sock *sk);
	size_t (*get_info)(struct sock *sk, u32 ext, int *attr, union tcp_cc_info *info);
	char 			name[TCP_CA_NAME_MAX];
	struct module		*owner;
	struct list_head	list;
	u32			key;
	u32			flags;
	void (*init)(struct sock *sk);
	void (*release)(struct sock *sk);
} ____cacheline_aligned_in_smp;
```

**为什么分成两类**:`cong_avoid` 类算法(CUBIC、Reno、DCTCP 等)只负责"增窗",减窗(`tcp_cwnd_reduction`)、ECN 响应、空闲后重启、`sk_pacing_rate` 的计算都由协议栈核心代劳;`cong_control` 类算法(BBR)在每个 ACK 的末尾拿到完整的 `rate_sample`,自己决定 cwnd 和 pacing rate,核心不再调用 `tcp_cwnd_reduction()`/`tcp_update_pacing_rate()`。`tcp_validate_congestion_control()`(`net/ipv4/tcp_cong.c:78`)强制要求 `ssthresh`、`undo_cwnd` 以及 `cong_avoid`/`cong_control` 之一存在。注释开头那句 "fast path fields are put first to fill one cache line" 解释了字段顺序:`cong_avoid`/`cong_control`/`ssthresh` 是每个 ACK 都要碰的,`get_info`/`init`/`release` 则放在尾部。

### 2.2 `tcp_skb_cb.tx.*`:每个 skb 的投递快照

`include/net/tcp.h:1113`,节选:

```c
	union {
		struct {
#define TCPCB_DELIVERED_CE_MASK ((1U<<20) - 1)
			__u32 is_app_limited:1, /* cwnd not fully used? */
			      delivered_ce:20,
			      unused:11;
			__u32 delivered;        /* pkts S/ACKed so far upon tx of skb */
			u64 first_tx_mstamp;    /* start of send pipeline phase */
			u64 delivered_mstamp;   /* when we reached the "delivered" count */
		} tx;   /* only used for outgoing skbs */
		union {
			struct inet_skb_parm	h4;
			struct inet6_skb_parm	h6;
		} header;	/* For incoming skbs */
	};
```

发送时 `tcp_rate_skb_sent()` 把 `tp->delivered` 等计数"拍快照"进 skb;该 skb 被 (S)ACK 时,`tcp_rate_skb_delivered()` 用快照恢复出"从它发出到现在投递了多少包、过了多久",这就是一个速率样本。`tx` 与 `header` 共用一个 union,是因为发送路径不需要 IP 控制块、接收路径不需要投递快照——`skb->cb` 只有 48 字节,必须精打细算。`delivered_ce` 只有 20 位,所以 `tcp_rate_gen()` 要用 `TCPCB_DELIVERED_CE_MASK` 取差值。

## 3. 核心流程

### 3.1 拥塞控制框架:注册、选择与初始化

**注册表**(`net/ipv4/tcp_cong.c`):全局 `tcp_cong_list` 是一条 RCU 保护的链表。`tcp_register_congestion_control()`(`net/ipv4/tcp_cong.c:93`)先校验必选回调,再用 `jhash(ca->name, sizeof(ca->name), strlen(ca->name))` 算出 `ca->key`——这个 key 会写进路由的 `RTAX_CC_ALGO` 和 `tcp_metrics`,所以必须在注册时固定;持 `tcp_cong_list_lock` 检查 key 不重复后 `list_add_tail_rcu()`。`tcp_unregister_congestion_control()`(`net/ipv4/tcp_cong.c:124`)`list_del_rcu()` 后 `synchronize_rcu()`,保证模块卸载前所有读者已离开。`tcp_update_congestion_control()`(`net/ipv4/tcp_cong.c:146`)供 BPF struct_ops 原地替换同名算法:先加新、再删旧,中间不出现空窗。查找靠 `tcp_ca_find()`(`net/ipv4/tcp_cong.c:26`,按名字线性比较)和 `tcp_ca_find_key()`(`net/ipv4/tcp_cong.c:66`,按 key);`tcp_ca_find_autoload()`(`net/ipv4/tcp_cong.c:50`)找不到时对有 `CAP_NET_ADMIN` 的调用者 `request_module("tcp_%s")`。

**选择算法的四个来源**(优先级从低到高):

| 来源 | 实现点 | 说明 |
| ---- | ------ | ---- |
| netns 默认值 `net->ipv4.tcp_congestion_control` | `tcp_set_default_congestion_control()`(`net/ipv4/tcp_cong.c:284`),由 sysctl `net.ipv4.tcp_congestion_control` 和 `tcp_congestion_default()`(`net/ipv4/tcp_cong.c:314`,`late_initcall`,读 `CONFIG_DEFAULT_TCP_CONG`)设置 | 非 init netns 只能选 `TCP_CONG_NON_RESTRICTED` 的算法 |
| socket 创建 | `tcp_assign_congestion_control()`(`net/ipv4/tcp_cong.c:216`),在 `tcp_init_sock()`(`net/ipv4/tcp.c:462`)中调用 | `bpf_try_module_get()` 失败则退回 `tcp_reno`;清零 `icsk_ca_priv`;按 `TCP_CONG_NEEDS_ECN` 设置 `INET_ECN_xmit_ect_1_negotiation()` |
| 路由 `RTAX_CC_ALGO` | `tcp_ca_dst_init()`(`net/ipv4/tcp_output.c:4084`),由 `tcp_connect_init()`(`net/ipv4/tcp_output.c:4130`)调用 | 仅主动打开方;`icsk_ca_dst_locked` 置位后 `TCP_CONGESTION` 选项被拒(`-EPERM`) |
| `setsockopt(TCP_CONGESTION)` | `tcp_set_congestion_control()`(`net/ipv4/tcp_cong.c:415`),`do_tcp_setsockopt` 入口 `net/ipv4/tcp.c:3863` | 无 `CAP_NET_ADMIN` 只能用 `TCP_CONG_NON_RESTRICTED`;经 `tcp_reinit_congestion_control()`(`net/ipv4/tcp_cong.c:250`)清私有区并在非 CLOSE/LISTEN 状态下立即重新 init |

**初始化**:`tcp_init_congestion_control()`(`net/ipv4/tcp_cong.c:236`)调 `ops->init()`、置 `icsk_ca_initialized`,并在 `tcp_ca_needs_ecn()` 时 `INET_ECN_xmit(sk)`。它由 `tcp_init_transfer()`(`net/ipv4/tcp_input.c:6755`)调用——这是三次握手完成、`tcp_metrics` 恢复(`tcp_init_metrics()`,`net/ipv4/tcp_metrics.c:474`,可从缓存恢复 `snd_ssthresh`、`reordering` 与 `snd_cwnd_clamp`)之后的统一入口,同时在 `tp->total_retrans > 1` 时把 cwnd 压到 1(RFC 5681 §5,SYN 重传过的连接用保守 IW),否则 `tcp_init_cwnd()`(`net/ipv4/tcp_input.c:1203`,取 `RTAX_INITCWND` 或 `TCP_INIT_CWND=10`,再被 `snd_cwnd_clamp` 封顶)。模块引用计数由 `bpf_try_module_get()`/`bpf_module_put()` 对统一处理(既能拿 module 也能拿 BPF struct_ops),`tcp_cleanup_congestion_control()`(`net/ipv4/tcp_cong.c:270`)在 `tcp_v4_destroy_sock` 中 `release()` 并放引用。

`tcp_set_ca_state()`(`net/ipv4/tcp_cong.c:38`)是状态切换的唯一入口:先 trace,再回调 `ops->set_state(sk, new_state)`,最后写 `icsk->icsk_ca_state`。注意回调时新状态尚未写入,算法在 `set_state` 里看到的 `icsk_ca_state` 仍是旧值——DCTCP 的 `dctcp_state()` 正是靠这一点判断"刚进入 Recovery"。

### 3.2 增窗与减窗的核心:`tcp_cong_control`、PRR 与 cwnd 验证

```text
tcp_ack()
  └─ tcp_rate_gen()                       填 rate_sample(delivered / interval / losses)
  └─ tcp_cong_control()                   net/ipv4/tcp_input.c:3859
       ├─ ops->cong_control ?  ops->cong_control(sk, ack, flag, rs)   ← BBR,直接返回
       ├─ tcp_in_cwnd_reduction(sk) ?  tcp_cwnd_reduction()           ← CWR/Recovery:PRR 减窗
       │      else tcp_may_raise_cwnd() ?  tcp_cong_avoid() → ops->cong_avoid  ← Reno/CUBIC/DCTCP
       └─ tcp_update_pacing_rate()        sk_pacing_rate = cwnd*mss/srtt × (200% | 120%)
```

- **`tcp_may_raise_cwnd()`**(`net/ipv4/tcp_input.c:3839`):正常只在 `FLAG_DATA_ACKED`(按序确认新数据)时增窗;若 `tp->reordering` 超过 `sysctl_tcp_reordering`,说明路径乱序严重,改为看 `FLAG_FORWARD_PROGRESS`(SACK 也算)。
- **`tcp_cwnd_reduction()`**(`net/ipv4/tcp_input.c:2986`)实现 RFC 6937 PRR(Proportional Rate Reduction),见 §4.3。
- **Reno 式增窗**:`tcp_reno_cong_avoid()`(`net/ipv4/tcp_cong.c:499`)先 `tcp_is_cwnd_limited()`,慢启动用 `tcp_slow_start()`,否则 `tcp_cong_avoid_ai(tp, cwnd, acked)`。`tcp_slow_start()`(`net/ipv4/tcp_cong.c:459`)把 cwnd 顶到 `snd_ssthresh` 为止,剩余 acked 交给拥塞避免——"慢启动退出时把多余的 ACK 还回去"是它的返回值语义。`tcp_cong_avoid_ai()`(`net/ipv4/tcp_cong.c:473`)用 `snd_cwnd_cnt` 累计分数包,避免 `cwnd += acked / cwnd` 的整型截断。
- **cwnd 上限**:两处都 `min(cwnd, tp->snd_cwnd_clamp)`。`snd_cwnd_clamp` 默认 `TCP_MAX_SND_CWND`(1<<20),`tcp_init_metrics()` 可用路由缓存中的 `TCP_METRIC_CWND` 把它压低。上限存在的原因是对端窗口最多 65535<<14 字节,且 CUBIC 的 `bictcp_update()` 要求 cwnd 不超过约一百万包。

**cwnd 是否被"用满"——`tcp_is_cwnd_limited` 与 `tcp_cwnd_validate`**。RFC 2861 的思想是"只有上一窗口用满了 cwnd 才允许继续增长"。v7.3.9 的实现分两半:

- 发送侧 `tcp_cwnd_validate()`(`net/ipv4/tcp_output.c:2156`)在 `tcp_write_xmit()` 末尾被调用,用 `cwnd_usage_seq`(当前窗口右沿)、`is_cwnd_limited`、`max_packets_out` 三个字段记录"本窗口是否受 cwnd 限制、最多发了多少";若连续一个 RTO 没用满(`tcp_jiffies32 - snd_cwnd_stamp >= icsk_rto`),`tcp_cwnd_application_limited()`(`net/ipv4/tcp_output.c:2138`)把 cwnd 收缩到 `(cwnd + max(snd_cwnd_used, init_win)) / 2`。对 `cong_control` 类算法(BBR)跳过。
- ACK 侧 `tcp_is_cwnd_limited()`(`include/net/tcp.h:1608`):慢启动阶段放宽为 `cwnd < 2 * max_packets_out`(允许 cwnd 长到已确认量的两倍),拥塞避免阶段严格看 `tp->is_cwnd_limited`。这样应用受限的流不会把 cwnd 无限吹大,又不必发填充包。

**空闲后重启**:`tcp_slow_start_after_idle_check()`(`include/net/tcp.h:1730`)在 `tcp_push()`(`net/ipv4/tcp.c:711`)和窗口重开时(`net/ipv4/tcp_input.c:3976`)被调用,若距上次发数据超过一个 RTO,`tcp_cwnd_restart()`(`net/ipv4/tcp_output.c:160`)每个 RTO 把 cwnd 减半、下限 `tcp_init_cwnd()`,同时 `snd_ssthresh = tcp_current_ssthresh()` 并发 `CA_EVENT_CWND_RESTART`。

### 3.3 ACK 处理主链路:`tcp_ack`

`net/ipv4/tcp_input.c:4277`。一个 ACK 走三条路之一:

```text
tcp_ack(sk, skb, flag)
  ├─ before(ack, snd_una):旧 ACK → 发挑战 ACK(RFC 5961)或 goto old_ack
  │     old_ack:仍处理其中的 SACK(DSACK 可触发 undo),返回 0
  ├─ after(ack, snd_nxt):确认了没发过的数据 → 挑战 ACK,丢弃
  └─ 正常:
      ① after(ack, snd_una) → FLAG_SND_UNA_ADVANCED,icsk_retransmits = 0,TLS clean_acked
      ② 纯 ACK 且窗口不变(无 FLAG_SLOWPATH)→ 快路径只推 snd_una,TCPHPACKS++
         否则:tcp_ack_update_window / tcp_sacktag_write_queue(SACK 记分板)/ ECE→FLAG_ECE
               / tcp_count_delivered(SACK 的包计入 delivered)
      ③ tcp_ecn_accept_cwr();若 prior_packets==0 → no_queue(只处理 DSACK undo、probe timer)
      ④ tcp_clean_rtx_queue()          ← RTT、速率锚点、pkts_acked、FLAG_SET_XMIT_TIMER
      ⑤ tcp_rack_update_reo_wnd()      ← DSACK 驱动的 RACK 乱序窗口自适应
      ⑥ AccECN:tcp_accecn_process() → delivered_ce,可能补 FLAG_ECE
      ⑦ tcp_in_ack_event()             ← ops->in_ack_event(DCTCP 在此更新 alpha)
      ⑧ tlp_high_seq 非零 → tcp_process_tlp_ack()
      ⑨ tcp_ack_is_dubious() → tcp_fastretrans_alert()   ← 状态机(§3.4)
      ⑩ FLAG_SET_XMIT_TIMER → tcp_set_xmit_timer():先试 TLP,不行再 RTO
      ⑪ tcp_newly_delivered() → tcp_rate_gen() → tcp_cong_control() → tcp_xmit_recovery()
```

要点:

- **`tcp_ack_is_dubious()`**(`net/ipv4/tcp_input.c:3832`):`!(flag & FLAG_NOT_DUP) || (flag & FLAG_CA_ALERT) || icsk_ca_state != TCP_CA_Open`。也就是说纯重复 ACK、带 SACK/ECE/DSACK 的 ACK,或者任何非 Open 状态下,都会进入状态机;完全正常的 ACK 且处于 Open 态则跳过——这是 Open 态快路径的关键。
- **`tcp_clean_rtx_queue()`**(`net/ipv4/tcp_input.c:3603`)从重传队列(红黑树 `sk->tcp_rtx_queue`)头部摘掉已确认的 skb:累计 `pkts_acked`,记录 `first_ackt`/`last_ackt`(最早/最晚一个**未被重传**的已确认包的发送时间,用于 Karn 算法下的 RTT),若确认到 `TCPCB_RETRANS` 包则置 `FLAG_RETRANS_DATA_ACKED`;对 SACK 连接,`tcp_rack_advance()`(`net/ipv4/tcp_input.c:1584`)用被 (S)ACK 包的发送时间推进 RACK 的 `rack.mstamp`;每个被 (S)ACK 的 skb 调一次 `tcp_rate_skb_delivered()`;MTU 探测包被确认则 `tcp_mtup_probe_success()`;单包、无乱序、无 CE 的 ACK 被标 `FLAG_ACK_MAYBE_DELAYED`;最后 `tcp_ack_update_rtt()`,并在 `FLAG_ACKED` 时置 `FLAG_SET_XMIT_TIMER`。`FLAG_ORIG_SACK_ACKED` 在这里或 `tcp_sacktag_one()` 中置位——"从未重传的数据被 SACK"是 F-RTO 和 `tcp_try_undo_loss()` 判定伪 RTO 的依据。
- **`FLAG_SET_XMIT_TIMER` 的语义**:只有真正推进了 `snd_una`(或 SACK RTT 表明队头仍需计时)才重置定时器,防止 RTO 被无关 ACK 无限推迟。

**RTT 估计**:`tcp_ack_update_rtt()`(`net/ipv4/tcp_input.c:3460`)优先用 ACK 自带时间(`seq_rtt_us`),其次 SACK 时间,最后 TS-ECR(`tcp_rtt_tsopt_us()`);Karn 算法——有重传数据被确认的 ACK 不采样。有效样本依次经过 `tcp_update_rtt_min()`(`net/ipv4/tcp_input.c:3444`,窗口 `tcp_min_rtt_wlen` 秒的 `minmax_running_min`,跳过疑似延迟 ACK 以免高估传播时延)→ `tcp_rtt_estimator()`(`net/ipv4/tcp_input.c:1071`,Jacobson SRTT/RTTVAR,§4.4)→ `tcp_set_rto()`(`net/ipv4/tcp_input.c:1176`,`icsk_rto = srtt>>3 + rttvar`,`tcp_bound_rto()` 封顶)→ `icsk_backoff = 0`。

**SACK 记分板**:`tcp_sacktag_write_queue()`(`net/ipv4/tcp_input.c:2221`)先 `tcp_check_dsack()` 识别 D-SACK,逐块校验(`tcp_is_sackblock_valid()`),按序排列后借 `recv_sack_cache` 跳过已处理区域,再由 `tcp_sacktag_walk()`(`net/ipv4/tcp_input.c:2093`)遍历重传队列,对每段调 `tcp_sacktag_one()`(`net/ipv4/tcp_input.c:1613`)打 `TCPCB_SACKED_ACKED`,或调 `tcp_shift_skb_data()`(`net/ipv4/tcp_input.c:1955`)把 SACKed 字节合并到前一个 SACKed skb(`tcp_shifted_skb`/`tcp_skb_shift`),让重传只发"洞"。`tcp_sacktag_one()` 里对"从未重传的洞被 SACK 填上"的判断触发 `state->reord`,最终由 `tcp_check_sack_reordering()`(`net/ipv4/tcp_input.c:1276`)把 `tp->reordering` 抬到 `fack - low_seq` 的包数(上限 `tcp_max_reordering`)。

### 3.4 丢包检测与 CA 状态机:`tcp_fastretrans_alert`

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Disorder: SACK / DUPACK(tcp_try_keep_open)
    Disorder --> Recovery: tcp_time_to_recover() 为真 → tcp_enter_recovery
    Open --> CWR: ECE / 本地拥塞 / cdg → tcp_enter_cwr
    Disorder --> CWR: ECE → tcp_try_to_open → tcp_enter_cwr
    CWR --> Open: snd_una 越过 high_seq(tcp_end_cwnd_reduction)
    Recovery --> Open: high_seq 被确认 → tcp_try_undo_recovery / tcp_end_cwnd_reduction
    Recovery --> Loss: RTO → tcp_enter_loss
    Disorder --> Loss: RTO → tcp_enter_loss
    Open --> Loss: RTO → tcp_enter_loss
    Loss --> Recovery: 重传丢失 / undo 后仍有丢包(tcp_process_loss fallthrough)
    Loss --> Open: recovered 或 tcp_try_undo_loss
```

`net/ipv4/tcp_input.c:3329`。函数头部的注释把五个状态解释得很清楚:Open 正常;Disorder "见到 SACK 或 dupack,需要多一点注意",把慢路径处理从快路径里分出来;CWR 因 ECN/本地拥塞减窗;Recovery 快速重传中;Loss 因 RTO 或 SACK reneging。处理分 A–E 五步:

- **A. ECE**:置 `tp->prior_ssthresh = 0`——ECN 证明拥塞是真的,**禁止 undo**。
- **B. SACK reneging**:`tcp_check_sack_reneging()`(`net/ipv4/tcp_input.c:2612`),`snd_una` 推进到了曾被 SACK 的序号,说明接收方丢了乱序队列;先给 `max(RTT/16, 10ms)` 的宽限再清记分板。
- **C.** `tcp_verify_left_out()` 断言 `sacked_out + lost_out <= packets_out`。
- **D. 退出条件**:`snd_una` 到达 `high_seq`(进入减窗状态时的 `snd_nxt`)。CWR 要等 `snd_una != high_seq`(有 high_seq 之上的数据被确认,CWR 位已送达对端)才 `tcp_end_cwnd_reduction()`(`net/ipv4/tcp_input.c:3014`:非 `cong_control` 算法把 cwnd 置回 `snd_ssthresh`,发 `CA_EVENT_COMPLETE_CWR`)并回 Open;Recovery 先 `tcp_try_undo_recovery()`,再 `tcp_end_cwnd_reduction()`。
- **E. 按状态处理**:Recovery 中,非推进 ACK 对 Reno 加 dupack(`tcp_add_reno_sack`),推进 ACK 试 `tcp_try_undo_partial()`;`tcp_try_undo_dsack()` 成功则 `tcp_try_to_open()`;然后 `tcp_identify_packet_loss()`;若 undo 把状态改回 Open 但仍有丢包,重新 `tcp_enter_recovery()`。Loss 中走 `tcp_process_loss()`(`net/ipv4/tcp_input.c:3215`,含 F-RTO),之后只有在回 Open 或重传再次丢失(`FLAG_LOST_RETRANS`)时才落入 default 分支。default(Open/Disorder/CWR)分支:Reno 用 `tcp_add_reno_sack()` 累计 dupack;`tcp_identify_packet_loss()`;`tcp_time_to_recover()` 为假则 `tcp_try_to_open()`(有 ECE 则 `tcp_enter_cwr`,否则 `tcp_try_keep_open()` 在 Open/Disorder 间切换);为真则**MTU 探测失败 special-case**(不 减 cwnd,`tcp_mtup_probe_failed()` + `tcp_simple_retransmit()`),否则 `tcp_enter_recovery()`(`net/ipv4/tcp_input.c:3178`)。最后 `*rexmit = REXMIT_LOST` 通知 `tcp_ack` 做快速重传。

**丢包检测 `tcp_identify_packet_loss()`**(`net/ipv4/tcp_input.c:3298`)只有两个分支:

- 无 SACK(Reno):`tcp_newreno_mark_lost()`(`net/ipv4/tcp_recovery.c:142`)——Open/Disorder 下 `sacked_out >= reordering`(即 3 个 dupack)或 Recovery 中收到推进 ACK(RFC 6582 NewReno 的 partial ACK),把队头一个 MSS 标丢(TSO 包先 `tcp_fragment()` 拆出一段)。
- 有 SACK:`tcp_rack_mark_lost()`(§3.5)。若它安排了 reordering 定时器,就清掉 `FLAG_SET_XMIT_TIMER`,避免 `tcp_ack` 末尾又把 RTO 盖上去;若本次有重传包被标丢(`retrans_out` 减少),置 `FLAG_LOST_RETRANS`。

`tcp_time_to_recover()`(`net/ipv4/tcp_input.c:2718`)只剩一行 `return tp->lost_out != 0;`——"进入 Recovery 的时机"完全交给丢包检测(RACK 或 dupack 阈值)决定;老版本里 FACK/sc/k 的三种判据已随 FACK 一起删除。

**进入 Recovery/CWR/Loss**:`tcp_enter_recovery()`(`net/ipv4/tcp_input.c:3178`)先 `tcp_retrans_stamp_cleanup()`,计 `TCPRENORECOVERY`/`TCPSACKRECOVERY`,`tcp_init_undo()`(`net/ipv4/tcp_input.c:2506`:记 `undo_marker = snd_una`、`undo_retrans = retrans_out`(+在途 TLP 重传),为 0 时置 -1 表示"还没重传,可 undo"),若尚未处于减窗态则 `tcp_init_cwnd_reduction()`(`net/ipv4/tcp_input.c:2972`:`high_seq = snd_nxt`、`prior_cwnd`、`prr_*` 清零、`snd_ssthresh = ops->ssthresh()`、`tcp_ecn_queue_cwr()`),最后 `TCP_CA_Recovery`。`tcp_enter_cwr()`(`net/ipv4/tcp_input.c:3031`)清 `prior_ssthresh`/`undo_marker` 后同样 `tcp_init_cwnd_reduction()` 再置 `TCP_CA_CWR`;它还被 `__tcp_transmit_skb()` 在本地 qdisc 返回拥塞(`NET_XMIT_CN`)时调用(`net/ipv4/tcp_output.c:1721`),这是"本地设备拥塞"也算 CWR 的来源。`tcp_enter_loss()` 见 §3.7。

### 3.5 RACK 与 TLP

**RACK(RFC 8985,`net/ipv4/tcp_recovery.c`)** 的思想:如果"比它晚发的包已经被 (S)ACK 了",且经过 `RTT + 乱序窗口` 还没被 (S)ACK,这个包就是丢了。两个状态量:

- `tp->rack.mstamp`/`rtt_us`/`end_seq`:最近被 (S)ACK 的"最新"包的发送时间与序号,由 `tcp_rack_advance()` 在 `tcp_sacktag_one()`/`tcp_clean_rtx_queue()` 中推进。对重传包的 SACK,若测得 RTT 小于 `tcp_min_rtt()` 则丢弃该样本(分不清确认的是原件还是重传件)。
- `reo_wnd`:`tcp_rack_reo_wnd()`(`net/ipv4/tcp_recovery.c:5`)——没见过乱序时,若已在 Recovery 或 `sacked_out >= reordering`(`TCP_RACK_NO_DUPTHRESH` 未置),直接返回 0 退化为 dupack 阈值;否则等 `min_rtt/4 × reo_wnd_steps`,上限 srtt(`srtt_us >> 3`,`srtt_us` 存放时 ×8)。`tcp_rack_update_reo_wnd()`(`net/ipv4/tcp_input.c:4251`)在每次收到"疑似因乱序引发的伪恢复"的 DSACK 时把 `reo_wnd_steps` 加 1(每 RTT 最多一次),`reo_wnd_persist` 计满 `TCP_RACK_RECOVERY_THRESH`(16)次成功恢复后回到 1。

`tcp_rack_mark_lost()`(`net/ipv4/tcp_recovery.c:95`)只在 `rack.advanced` 时扫描 `tp->tsorted_sent_queue`(按发送时间排队的已发未 (S)ACK 包,比红黑树按序号排序更适合"按时间找早发的包"),`tcp_rack_detect_loss()`(`net/ipv4/tcp_recovery.c:58`)对每个比 `rack.mstamp` 早发的包算 `tcp_rack_skb_timeout()`(`net/ipv4/tcp_recovery.c:32`)= `rack.rtt_us + reo_wnd - 年龄`,≤0 标丢(`tcp_mark_skb_lost()`),否则记最大剩余时间;有剩余时间就挂 `ICSK_TIME_REO_TIMEOUT`,到期 `tcp_rack_reo_timeout()`(`net/ipv4/tcp_recovery.c:117`)再扫一遍,若有新丢包且不在 Recovery 就 `tcp_enter_recovery()`(并对非 `cong_control` 算法补一次 `tcp_cwnd_reduction()`),然后 `tcp_xmit_retransmit_queue()`。**与 TLP 的分工**:`tcp_ack` 末尾 `tcp_set_xmit_timer()` 先试 TLP,RACK 自己管 reordering 定时器,三者共用一个 `tcp_retransmit_timer` 定时器槽位。

**TLP(Tail Loss Probe,RFC 8983)**:`tcp_schedule_loss_probe()`(`net/ipv4/tcp_output.c:3099`)在 `tcp_write_xmit()` 发出数据后和 `tcp_set_xmit_timer()` 中被调用:要求 `tcp_early_retrans` 为 3/4、SACK 连接、状态 Open/CWR;超时 = `2×RTT`(`srtt_us >> 2`)+(`packets_out == 1` ? `tcp_rto_min_us()`:`TCP_TIMEOUT_MIN_US`),再与 RTO 剩余时间取小。到期 `tcp_send_loss_probe()`(`net/ipv4/tcp_output.c:3170`):有新数据且窗口允许就 `tcp_write_xmit(..., push_one = 2)` 强发一个包(`push_one == 2` 让 `tcp_cwnd_test()` 为 0 时也放行 1 个),否则重传重传队列尾包(TSO 包先拆出最后一个 MSS),记 `tlp_high_seq = snd_nxt`、`tlp_retrans`。ACK 回来后 `tcp_process_tlp_ack()`(`net/ipv4/tcp_input.c:4143`):确认到 `tlp_high_seq` 之前忽略;新数据 TLP 被确认 → 结束;重传 TLP 收到 `FLAG_DSACK_TLP` → 两者都到了,没丢;ACK 超过 `tlp_high_seq` → 尾包确实丢了,`tcp_init_cwnd_reduction()` + `TCP_CA_CWR` + 立即 `tcp_end_cwnd_reduction()`,计 `TCPLOSSPROBERECOVERY`;纯 dupack → 没丢。

### 3.6 恢复:PRR、undo 与 F-RTO

**PRR(RFC 6937)**:进入 CWR/Recovery 时 `snd_ssthresh` 已降、`prior_cwnd` 已记,之后每个 ACK 由 `tcp_cwnd_reduction()` 决定"cwnd 相对在途包数留多少余量"。在途仍多于 ssthresh 时按比例缩(`ssthresh × prr_delivered / prior_cwnd - prr_out`),否则按包守恒(`prr_delivered - prr_out`,至少等于本次新确认数)并允许每 ACK 多 1 个向 ssthresh 慢启动;`prr_out` 在 `tcp_write_xmit()`/`tcp_xmit_retransmit_queue()` 发包时累加。恢复结束 `tcp_end_cwnd_reduction()` 把 cwnd 钉在 ssthresh。

**undo**:伪重传(乱序或 RTO 过短)会错减 cwnd,内核用两类证据撤销:

- 时间戳:`tcp_packet_delayed()`(`net/ipv4/tcp_input.c:2743`)——ACK 回显的 TSecr 早于第一次重传的 `retrans_stamp`(或还没重传过),说明原件只是迟到了;
- D-SACK:`tcp_try_undo_dsack()`(`net/ipv4/tcp_input.c:2923`)——重传件被 D-SACK 说明原件已到。

`tcp_may_undo()`(`net/ipv4/tcp_input.c:2873`)要求 `undo_marker` 存在且(没有重传,或 `tcp_packet_delayed()`)。`tcp_undo_cwnd_reduction()`(`net/ipv4/tcp_input.c:2844`)调 `ops->undo_cwnd()`(Reno 返回 `max(cwnd, prior_cwnd)`),恢复 `prior_ssthresh`,`tcp_ecn_withdraw_cwr()` 撤回尚未发出的 CWR 位,并置 `rack.advanced = 1` 让 RACK 重新检查。四个调用点:`tcp_try_undo_recovery()`(`net/ipv4/tcp_input.c:2894`,Recovery 结束时,计 `TCPFULLUNDO`)、`tcp_try_undo_dsack()`(计 `TCPDSACKUNDO`)、`tcp_try_undo_partial()`(`net/ipv4/tcp_input.c:3269`,部分 ACK 时若洞被迟到包填上,计 `TCPPARTIALUNDO`)、`tcp_try_undo_loss()`(`net/ipv4/tcp_input.c:2939`,Loss 态,计 `TCPLOSSUNDO`)。

**F-RTO(RFC 5682)**:`tcp_enter_loss()` 在非连续 RTO 时置 `tp->frto`;`tcp_process_loss()` 在首个 RTO 重传得到推进 ACK 后不继续重传,而是发新数据(`REXMIT_NEW`);若随后收到 `FLAG_ORIG_SACK_ACKED`(未重传数据被 SACK)则 `tcp_try_undo_loss(sk, true)`,计 `TCPSPURIOUSRTOS`。

### 3.7 RTO:`tcp_enter_loss`、重传与指数回退

**进入 Loss**:`tcp_enter_loss()`(`net/ipv4/tcp_input.c:2555`,代码见 §4.8)先 `tcp_timeout_mark_lost()`(`net/ipv4/tcp_input.c:2525`)把队列标丢:队头已被 SACK 说明接收方 reneging,清掉所有 SACK 标记并置 `is_sack_reneg`;否则 RACK 认为刚发不久的包(`tcp_rack_skb_timeout > 0`)暂不标丢,只重传真正的老包。ssthresh 只在每个窗口减一次:状态 ≤ Disorder、或 `high_seq` 已被确认、或 Loss 态首次重传时才 `snd_ssthresh = ops->ssthresh()`、`CA_EVENT_LOSS`、`tcp_init_undo()`;然后 `cwnd = packets_in_flight + 1`(经典"RTO 后回到 1 个包",但在途重传仍占窗口),`TCP_CA_Loss`,`high_seq = snd_nxt`,`tcp_ecn_queue_cwr()`,决定是否启用 F-RTO。

**定时器链**:`tcp_write_timer()`(`net/ipv4/tcp_timer.c:733`)→ `tcp_write_timer_handler()`(`net/ipv4/tcp_timer.c:698`)按 `icsk_pending` 分派:REO_TIMEOUT → `tcp_rack_reo_timeout`,LOSS_PROBE → `tcp_send_loss_probe`,RETRANS → `tcp_retransmit_timer()`(`net/ipv4/tcp_timer.c:538`),PROBE0 → `tcp_probe_timer()`。socket 被用户持锁时置 `TCP_WRITE_TIMER_DEFERRED`,由 `tcp_release_cb()`(`net/ipv4/tcp_output.c:1337`)在 `release_sock()` 时补跑。

**`tcp_retransmit_timer()`**:Fast Open 的 SYN-ACK 另有 `tcp_fastopen_synack_timer()`;无在途包直接返回;零窗口时转为窗口探测(`tcp_rtx_probe0_timed_out()` 判死);否则 `TCPTIMEOUTS++`,`tcp_write_timeout()` 判是否放弃,`tcp_enter_loss()`,`tcp_update_rto_stats()`(`net/ipv4/tcp_timer.c:442`:首次 RTO 记 `rto_stamp`、`total_rto_recoveries++`,`total_rto++`),`tcp_retransmit_skb(head, 1)`;发送失败(本地拥塞)则 `TCP_RESOURCE_PROBE_INTERVAL` 后再试。**回退**:`icsk_backoff++`,`icsk_rto = min(icsk_rto << 1, tcp_rto_max(sk))`,`tcp_rto_max()`(`include/net/tcp.h:869`)读每 socket 的 `icsk_rto_max`(默认 `tcp_rto_max_ms` = 120 s);细流(`tcp_stream_is_thin()`,`include/net/tcp.h:2414`:`packets_out < 4` 且不在初始慢启动)在 `tp->thin_lto` 或 `tcp_thin_linear_timeouts` 打开时,前 `TCP_THIN_LINEAR_RETRIES`(6)次 RTO 不倍增;SYN_SENT 在 `tcp_syn_linear_timeouts` 次内线性。最后用 `tcp_clamp_rto_to_user_timeout()`(`net/ipv4/tcp_timer.c:28`)把 RTO 夹到 `TCP_USER_TIMEOUT` 的剩余时间内,超过 `tcp_retries1 + 1` 则 `__sk_dst_reset()`。

**放弃判据 `tcp_write_timeout()`**(`net/ipv4/tcp_timer.c:243`):SYN_SENT/SYN_RECV 看 `tcp_syn_retries`(+SYN_SENT 的线性次数); Established 先用 `retransmits_timed_out(sk, tcp_retries1, 0)`(`net/ipv4/tcp_timer.c:215`,按 `tcp_model_timeout()`(`net/ipv4/tcp_timer.c:188`)把"从 `TCP_RTO_MIN` 起指数增长到 `tcp_rto_max` 后线性"的累计时间与 `retrans_stamp` 比较)判断**是否该怀疑黑洞**——是则 `tcp_mtu_probing()`(`net/ipv4/tcp_timer.c:166`:`tcp_mtu_probing` 打开时把 `search_low` 减半到 `tcp_base_mss`~`tcp_mtu_probe_floor` 之间重新启用 MTU 探测)并 `__dst_negative_advice()`;再用 `tcp_retries2`(孤儿 socket 用 `tcp_orphan_retries()`,`net/ipv4/tcp_timer.c:150`)和 `icsk_user_timeout` 判 `expired`;孤儿还要过 `tcp_out_of_resources()`(`net/ipv4/tcp_timer.c:107`:`tcp_check_oom()`(`net/ipv4/tcp.c:3137`)看孤儿数(`tcp_orphan_update()` 每 100 ms 汇总的 `tcp_orphan_cache`)和 TCP 内存压力,超限则 RST/关闭,计 `TCPABORTONMEMORY`)。`expired` 则 `tcp_write_err()`(`net/ipv4/tcp_timer.c:77`,错误码 `sk_err_soft ?: ETIMEDOUT`,`TCPABORTONTIMEOUT`);未过期但允许时 `__sk_rethink_txhash_reset_dst()` 换 ECMP 哈希并计 `TCPTIMEOUTREHASH`。

**MTU 探测(RFC 4821 式的黑洞探测)**:`tcp_mtup_init()`(`net/ipv4/tcp_output.c:2042`)在 `sysctl_tcp_mtu_probing > 1` 时为连接启用主动探测(`search_low` 取 `tcp_base_mss`,`search_high` 取协商的 `mss_clamp` + 头部长度);值为 1 时只在 RTO 黑洞检测里被动降 MSS(上文 `tcp_mtu_probing()`)。`tcp_mtu_probe()`(`net/ipv4/tcp_output.c:2684`)在 `tcp_write_xmit()` 开头、Open 态、cwnd ≥ 11、无 SACK 时,用 `search_low`/`search_high` 二分出一个大包(需要 `(reordering + 1)` 个 MSS 的余量),成功发出后 cwnd 减 1(它相当于两个包)。探测包被确认 → `tcp_mtup_probe_success()`(`net/ipv4/tcp_input.c:3084`,按 MTU 比例换算 cwnd 与 ssthresh,`search_low` 上移);`tcp_fastretrans_alert()` 发现 `snd_una == probe_seq_start` 即判定探测失败 → `tcp_mtup_probe_failed()`(`net/ipv4/tcp_input.c:3075`,`search_high = probe_size - 1`),补回 cwnd 后 `tcp_simple_retransmit()`(`net/ipv4/tcp_input.c:3136`:把大于 MSS 的包全标丢,**不**减 cwnd,`tcp_non_congestion_loss_retransmit()` 进入 Loss 态以便清 `retrans_stamp`)。超过 `tcp_probe_interval` 秒可 `tcp_mtu_check_reprobe()`(`net/ipv4/tcp_output.c:2565`)重探。被动路径 `tcp_v4_mtu_reduced()`(`net/ipv4/tcp_ipv4.c:373`)则处理 ICMP FRAG_NEEDED:`tcp_sync_mss()` 后同样 `tcp_simple_retransmit()`,即"快速 PMTUD"。

### 3.8 重传执行:`tcp_xmit_retransmit_queue` 与 `__tcp_retransmit_skb`

`tcp_xmit_retransmit_queue()`(`net/ipv4/tcp_output.c:3725`)从 `retransmit_skb_hint`(或队头)开始扫重传队列:每个包前先 `tcp_pacing_check()`;`segs = cwnd - packets_in_flight`,≤0 停;`retrans_out >= lost_out` 停(该重传的都发了);非 `TCPCB_LOST` 的包记为 `hole` 跳过——这是 NewReno/SACK 的"一个 RTT 只重传一个洞"的保守策略,`hole` 只用于更新提示指针;已 SACK 或已重传在途的跳过;`tcp_small_queue_check(sk, skb, 1)`(重传时 TSQ 限额加倍);`tcp_retransmit_skb(sk, skb, segs)`;处于减窗态则 `prr_out += pcount`;重传了队头就重置 RTO。

`tcp_retransmit_skb()`(`net/ipv4/tcp_output.c:3695`)包一层 `__tcp_retransmit_skb()`(`net/ipv4/tcp_output.c:3550`):成功后打 `TCPCB_RETRANS`、`retrans_out += pcount`;无论成功与否,第一次(尝试)重传记 `retrans_stamp`,`undo_retrans` 从 -1 变 0 后累加。`__tcp_retransmit_skb()` 本身:清除 MTU 探测状态;`skb_still_in_host_queue()`(fast clone 仍在 qdisc 里)则 `-EBUSY`;队头被部分确认的先 `tcp_trim_head()`;`rebuild_header()`;按接收窗口裁剪长度,窗口外且不是 `snd_una` 的包 `-EAGAIN`(零窗口时队头包充当探测);`skb->len > len` 则 `tcp_fragment()`(`net/ipv4/tcp_output.c:1844`,`TCP_FRAG_IN_RTX_QUEUE`,拆分后新包插到 `tsorted_sent_queue` 同一位置并复制 `tx` 快照),否则按新 MSS 重算 TSO 段数,空间够就 `tcp_retrans_try_collapse()`(`net/ipv4/tcp_output.c:3509`,把后续小包合并进来减少报文数,`tcp_retrans_collapse` sysctl 控制,跳过 SYN 包、SACKed 包、克隆/非线性包);AccECN/RFC3168 回退:`!tcp_ecn_mode_pending() || icsk_retransmits > 1` 时对带 `TCPHDR_SYN_ECN` 的 SYN 调 `tcp_ecn_clear_syn()`(`include/net/tcp_ecn.h:634`)——重传的 SYN 去掉 ECN 位,对端若是坏掉的中间盒就能通过;统计 `RETRANSSEGS`/`TCPSYNRETRANS`/`total_retrans`/`bytes_retrans`;头部未对齐或 headroom 过大则复制后再发,否则直接 `tcp_transmit_skb(sk, skb, 1, ...)`;调 BPF `BPF_SOCK_OPS_RETRANS_CB`;**总是**打 `TCPCB_EVER_RETRANS`,即使发送失败——否则失败的发送时间戳会被当成 RTT 样本。

### 3.9 ECN 与 AccECN

**模式与协商**。v7.3.9 的 ECN 不只是 RFC 3168:`enum tcp_ecn_mode`(`include/net/tcp_ecn.h:18`)定义了 `tcp_ecn` sysctl 的六个值(0 关闭;1 入 ECN 出 ECN;2 入 ECN 出非 ECN,**默认**;3~5 AccECN 的三种组合)。每连接的 `tp->ecn_flags`(`include/linux/tcp.h:294`)用两位表示模式:`TCP_ECN_MODE_RFC3168`(`include/net/tcp.h:424`)、`TCP_ECN_MODE_ACCECN`,两者同时置位表示 `PENDING`(SYN 已带 AE/CWR/ECE,等待 SYN-ACK 反馈),全零表示 `TCP_ECN_DISABLED`;`tcp_ecn_mode_set()`(`include/net/tcp.h:461`)负责切换,`tcp_ecn_mode_rfc3168()`/`tcp_ecn_mode_accecn()`/`tcp_ecn_mode_pending()`/`tcp_ecn_disabled()` 四个判断函数在收发路径随处可见。

- **主动方**:`tcp_connect()` → `tcp_ecn_send_syn()`(`include/net/tcp_ecn.h:597`):`use_ecn` 由 sysctl、`tcp_ca_needs_ecn()`(DCTCP 等 `TCP_CONG_NEEDS_ECN` 算法)、BPF 算法、`use_accecn`(`tcp_ca_needs_accecn()` 或 sysctl == 3)决定;SYN 置 `ECE|CWR`(RFC 3168),AccECN 再置 `AE`,模式置 `PENDING`。
- **被动方**:`tcp_conn_request()` → `tcp_ecn_create_request()`(`net/ipv4/tcp_input.c:7513`):对端 SYN 请求 AccECN 且本端 `tcp_ecn >= 3` 或算法需要 → `accecn_ok`;对端 `ECE|CWR` 且本端允许(或路由带 `DST_FEATURE_ECN_CA`、算法/BPF 需要 ECN)→ `ecn_ok`。`tcp_rcv_syn()`(`include/net/tcp_ecn.h:547`)在服务端收到 3WHS 的 ACK 时定模式;`tcp_ecn_send_synack()`(`include/net/tcp_ecn.h:577`)清掉 SYN-ACK 的 CWR,AccECN 用 `tcp_accecn_reflector_flags()` 把收到的 IP-ECN 回显到 AE/CWR/ECE 三位;客户端 `tcp_ecn_rcv_synack()`(`include/net/tcp_ecn.h:490`)按 SYN-ACK 的三位 ACE 值决定 ACCECN/RFC3168/禁用——`tcp_ca_no_fallback_rfc3168()` 的算法在只拿到 RFC3168 反馈时直接禁用。

**发送端对 CE 的响应**(RFC 3168 §6.1.2):接收方在 `tcp_data_ecn_check()`(`net/ipv4/tcp_input.c:345`)收到 CE 段时置 `TCP_ECN_DEMAND_CWR` 并 `tcp_enter_quickack_mode()`,之后 `tcp_ecn_send()`(`net/ipv4/tcp_output.c:342`)在发送的数据段上置 ECE(直到收到 CWR),收到 CWR 后 `tcp_ecn_accept_cwr()`(`include/net/tcp_ecn.h:48`)清 DEMAND_CWR。发送端 `tcp_ack()` 用 `tcp_ecn_rcv_ecn_echo()`(`include/net/tcp_ecn.h:568`,非 SYN 段带 ECE 且 RFC3168 模式)置 `FLAG_ECE`,被 SACK/确认的包数经 `tcp_count_delivered()`(`net/ipv4/tcp_input.c:484`)计入 `delivered_ce`;`tcp_fastretrans_alert` 的 `tcp_try_to_open()` 看到 ECE 调 `tcp_enter_cwr()`,随后 `tcp_cwnd_reduction()` 用 PRR 减窗;`tcp_init_cwnd_reduction()` 里的 `tcp_ecn_queue_cwr()`(`include/net/tcp_ecn.h:41`,AccECN 模式下不设)排队 CWR 位,`tcp_ecn_send()` 在下一个**新数据段**上把 CWR 发出去(纯 ACK 不带,这是与 RFC 3168 "第一个新数据包" 一致;但接收端 `tcp_ecn_accept_cwr` 对纯 ACK 上的 CWR 也接受,源码注释说明这是对广泛部署实现的妥协)。CWR 态要等到 `high_seq` 之上的数据被确认才退出,保证 CWR 位已送达。

**DCTCP 的用法**:算法用 `cwnd_event(CA_EVENT_ECN_IS_CE/CA_EVENT_ECN_NO_CE)`(`tcp_data_ecn_check` 中,仅 `tcp_ca_needs_ecn()` 时触发)跟踪接收侧 CE 状态,用 `in_ack_event` 读 `tp->delivered_ce`/`delivered` 算 α,见 §3.12。

**AccECN(RFC 9768)**:AE/CWR/ECE 三位成为 3 bit 的 ACE(Accurate ECN Echo)计数器,`tcp_accecn_set_ace()`(`include/net/tcp_ecn.h:425`)发送时填 `received_ce + TCP_ACCECN_CEP_INIT_OFFSET`;接收侧 `tcp_ecn_received_counters()`(`include/net/tcp_ecn.h:275`)统计 CE 包数与三种 ECN 的字节计数并按需要求 AccECN 选项;发送侧 `tcp_accecn_process()`(`net/ipv4/tcp_input.c:582`)→ `__tcp_accecn_process()` 用 ACE 增量和 AccECN 选项字节计数估算 `delivered_ce`,有增量就置 `FLAG_ECE`,走与 RFC3168 相同的 CWR 路径。`tcp_ecn_fallback` sysctl 打开时还会检测中间盒篡改(`tcp_accecn_validate_syn_feedback()`、`tcp_ect_transition_valid()`)。

### 3.10 速率采样:没有 `tcp_rate.c` 的 delivery-rate 估计

v7.3.9 的速率采样代码分散在三处,机制与 BBR 论文一致:`bw = min(发送速率, ACK 速率)`。

1. **发送时快照** `tcp_rate_skb_sent()`(`net/ipv4/tcp_output.c:1473`):`packets_out == 0` 时把 `first_tx_mstamp`/`delivered_mstamp` 重置为现在(新窗口起点);把 `tp->first_tx_mstamp`、`delivered_mstamp`、`delivered`、`delivered_ce`、`app_limited ? 1 : 0` 写进 `TCP_SKB_CB(skb)->tx.*`。用 `packets_out` 而不是 `tcp_packets_in_flight()` 判断"是否有在途包",是因为后者受丢包标记影响,会让区间被人为缩短。
2. **(S)ACK 时选锚点** `tcp_rate_skb_delivered()`(`net/ipv4/tcp_input.c:1809`):一个 ACK 可能确认多个 skb,取其中**发送时间最晚**(`tcp_skb_sent_after`)的 skb 的快照填 `rs->prior_*`,并把"发送阶段"时长 `rs->interval_us = first_tx_mstamp - tx.first_tx_mstamp` 算出来;被 SACK 的 skb 清掉 `delivered_mstamp` 防止被累计 ACK 时再用一次。
3. **生成样本** `tcp_rate_gen()`(`net/ipv4/tcp_input.c:1725`):`delivered = tp->delivered - prior_delivered`,`interval_us = max(发送阶段, ACK 阶段)`,`interval < min_rtt` 的样本丢弃(`interval = -1`);SACK reneging 期间样本也无效。非应用受限或"应用受限但比历史更快"的样本写入 `tp->rate_delivered`/`rate_interval_us`/`rate_app_limited`,供 `tcp_get_info()` 的 `tcpi_delivery_rate` 使用。`rs->losses = tp->lost - 上次 lost`(PRR 用它判断是否允许 +1),`rs->acked_sacked = delivered`(传给 `cong_control`)。

**应用受限标记** `tcp_rate_check_app_limited()`(`net/ipv4/tcp.c:1102`):在 `tcp_sendmsg_locked()`(`net/ipv4/tcp.c:1196`)、BPF sendmsg、TLS、espintcp 中调用。四个条件——写队列不足一个 MSS、`sk_wmem_alloc` 已空(TSQ 不欠账)、`packets_in_flight < cwnd`、丢包都已重传——同时成立时 `app_limited = delivered + packets_in_flight`(0 时置 1,`tcp_rate_gen()` 用 `after(delivered, app_limited)` 判气泡已被 ACK 排出)。BBR 在 `PROBE_RTT` 期间也直接写 `tp->app_limited`,让这段低速率样本不拉低带宽估计。

### 3.11 pacing、TSQ、notsent_lowat:cwnd 之外的三个闸门

cwnd 只决定"最多允许多少在途",实际发包还要过三道闸;它们与 09 篇的边界是:09 讲这些检查在 `tcp_write_xmit()` 中的位置,这里讲它们如何反过来限制 cwnd 的发挥。

```text
tcp_write_xmit()
  ├─ tcp_mtu_probe()
  └─ for each skb:
       ├─ tcp_pacing_check()        闸门 1:下一个包的出发时刻 tcp_wstamp_ns 未到 → 起 hrtimer,退出
       ├─ tcp_cwnd_test()           cwnd 闸门:in_flight >= cwnd → 退出;否则至少给 halfcwnd(≥1)
       ├─ tcp_snd_wnd_test()        接收窗口
       ├─ tcp_nagle_test / tcp_tso_should_defer   (is_cwnd_limited / is_rwnd_limited 在此判定)
       ├─ tcp_mss_split_point()     取 min(cwnd_quota, 窗口) 个 MSS
       ├─ tso_fragment()
       ├─ tcp_small_queue_check()   闸门 2:sk_wmem_alloc 超过 TSQ 限额 → TSQ_THROTTLED,退出
       └─ tcp_transmit_skb() → tcp_update_skb_after_send():按 pacing_rate 推进 tcp_wstamp_ns
  └─ tcp_cwnd_validate(is_cwnd_limited) / prr_out / tcp_schedule_loss_probe()
```

**闸门 1:pacing**。`sk_pacing_status` 三态:`SK_PACING_FQ` 由 sch_fq 在首个包入队时设置(`net/sched/sch_fq.c:400`),此后 TCP 不再自己 pace;`SK_PACING_NEEDED` 由 BBR(`bbr_init` 中 `cmpxchg`)或 `SO_MAX_PACING_RATE`(`net/core/sock.c:1266`)设置,`tcp_needs_internal_pacing()`(`include/net/tcp.h:1628`)据此让 `tcp_pacing_check()`(`net/ipv4/tcp_output.c:2815`)比较 `tcp_wstamp_ns` 与 `tcp_clock_cache`,未到点就起 `tp->pacing_timer`(`tcp_pace_kick()` → `tcp_tsq_handler()` → `tcp_tsq_write()` → 回到 `tcp_write_xmit()`)。`tcp_wstamp_ns` 在 `tcp_update_skb_after_send()`(`net/ipv4/tcp_output.c:1446`)中按 `skb->len / sk_pacing_rate` 推进,前 10 个 MSS 不 pace(与 sch_fq 一致),并扣除至多一半的 OS 抖动。`sk_pacing_rate` 对 `cong_avoid` 类算法由 `tcp_update_pacing_rate()`(`net/ipv4/tcp_input.c:1139`)给出:`cwnd × mss / srtt × (慢启动前半段 tcp_pacing_ss_ratio=200%,否则 tcp_pacing_ca_ratio=120%)`,封顶 `sk_max_pacing_rate`;因此 pacing 速率总是略高于 cwnd 允许的稳态速率,真正限制发送的是 cwnd 而非 pacing——除非 BBR 这类自己设 rate 的算法。定时器还要加 `tcp_pacing_delay()`(`include/net/tcp.h:1636`)的偏移,避免 RTO 在 pace 间隔内过早触发(`tcp_reset_xmit_timer` 的 `pace_delay` 参数)。

**闸门 2:TSQ(TCP Small Queues)**。`tcp_small_queue_check()`(`net/ipv4/tcp_output.c:2857`):限额 = `max(2 × skb->truesize, sk_pacing_rate >> sk_pacing_shift)`(默认 shift 10,即约 1 ms 的数据量),封顶 `tcp_limit_output_bytes`,重传时 ×2,有 `tcp_tx_delay` 时再加补偿;`sk_wmem_alloc` 超限则置 `TSQ_THROTTLED` 并停止发送——除非重传队列空或只有一个包(避免死等 TX 完成回调)。解除靠 `tcp_wfree()`(`net/ipv4/tcp_output.c:1387`,skb 析构):`sk_wmem_alloc` 降到约一个 skb 以下且不是在 `ksoftirqd` 中(系统已经过载时宁可多等),把 socket 挂到本 CPU 的 `tsq_work` 并 `queue_work(system_bh_wq)`;`tcp_tsq_workfn()` 逐个 `tcp_tsq_handler()`,用户持锁时改走 `TCP_TSQ_DEFERRED` → `tcp_release_cb()`。TSQ 对 cwnd 的意义:**cwnd 再大,qdisc 与网卡队列里也只允许约 1 ms 的数据**,这让 RTT 估计更准(队列不在本地)、丢包恢复更快,并且与 `tcp_cwnd_validate()` 配合——TSQ 限流时 `is_cwnd_limited` 为真,cwnd 不会被误收缩。

**闸门 3:notsent_lowat**。`tcp_stream_memory_free()`(`net/ipv4/tcp.c:509`):`write_seq - snd_nxt < tcp_notsent_lowat(tp)`(`include/net/tcp.h:2469`,socket 级 `TCP_NOTSENT_LOWAT` 优先,否则 `tcp_notsent_lowat`,默认 `UINT_MAX` 即关闭)。它通过 `sk_stream_memory_free()`(`include/net/sock.h:1423`)决定 `EPOLLOUT` 是否就绪、`sendmsg()` 是否阻塞在 `sk_stream_wait_memory()`,从而限制"写队列里未发的数据量"。对 cwnd 的影响:写队列被排空后 `tcp_write_xmit()` 无包可发,`tcp_cwnd_validate()` 看到"非 cwnd 受限" → 一个 RTO 后 `tcp_cwnd_application_limited()` 收缩 cwnd,同时 `tcp_rate_check_app_limited()` 标记应用受限,速率样本不计入带宽估计。若 `sk_socket` 带 `SOCK_NOSPACE`(sndbuf 不足),还会用 `tcp_chrono_start(TCP_CHRONO_SNDBUF_LIMITED)` 记录 `tcpi_sndbuf_limited`。

**sndbuf 与 cwnd 的耦合**:`tcp_sndbuf_expand()`(`net/ipv4/tcp_input.c:606`)按 `nr_segs = max(TCP_INIT_CWND, cwnd, reordering + 1)` × 每 MSS 内存 × `ops->sndbuf_expand ? : 2`(CUBIC 用默认 2,BBR 返回 3)扩大 `sk_sndbuf`,上限 `tcp_wmem[2]`;在 `tcp_init_buffer_space()`(`net/ipv4/tcp_input.c:741`)和 `tcp_new_space()`(`net/ipv4/tcp_input.c:6122`,仅当 `tcp_should_expand_sndbuf()` 判定 cwnd 已用满)中调用。否则 cwnd 再大也会被 sndbuf 卡住。

### 3.12 代表性算法

#### CUBIC(`net/ipv4/tcp_cubic.c`,默认算法)

私有区 `struct bictcp`(`net/ipv4/tcp_cubic.c:86`):`cnt`、`last_max_cwnd`、`bic_origin_point`、`bic_K`、`epoch_start`、`tcp_cwnd`/`ack_cnt`(TCP 友好性)、`delay_min`/`sample_cnt`/`found`(HyStart)。

- `cubictcp_cong_avoid()`(`net/ipv4/tcp_cubic.c:321`):`tcp_is_cwnd_limited()` 为假直接返回;慢启动交给 `tcp_slow_start()`;剩余 ACK 先 `bictcp_update()`(`net/ipv4/tcp_cubic.c:211`)算出 `cnt`——每 ACK 最多重算一次(每 jiffy);新 epoch(`epoch_start == 0`)时记录 `bic_origin_point`(上次 `last_max_cwnd` 或当前 cwnd)与 `bic_K = cbrt((W_max - cwnd) × C × RTT)`(`cubic_root()` 用查表 + 一次牛顿迭代,`net/ipv4/tcp_cubic.c:164`);`W(t) = W_max + C(t-K)³/RTT`,`cnt = cwnd / (W(t) - cwnd)`,最后 `tcp_cong_avoid_ai(tp, cnt, acked)`。`cnt >= 2` 的下限把 cwnd 增速封在"每 2 个 ACK 增 1",即每 RTT 1.5 倍。`tcp_friendliness` 打开时模拟 Reno 的 `tcp_cwnd`,若 Reno 更快则采用 Reno 的增速。
- `cubictcp_recalc_ssthresh()`(`net/ipv4/tcp_cubic.c:338`):`ssthresh = cwnd × beta / 1024`(beta 默认 717,即乘性减 0.7);快速收敛——若 `cwnd < last_max_cwnd` 则 `last_max_cwnd = cwnd × (1024 + beta) / 2048`,让后续竞争流更快回到 `W_max`。
- `cubictcp_acked()`(`net/ipv4/tcp_cubic.c:449`)即 `pkts_acked` 回调:维护 `delay_min`,慢启动中调用 `hystart_update()`(`net/ipv4/tcp_cubic.c:383`)做 HyStart——ACK train(ACK 间隔 ≤ 2 ms 且本轮持续时间超过 `delay_min/2`(有 pacing 时为 `delay_min + hystart_ack_delay()`)或延迟梯度(8 个样本后 RTT 超过 `delay_min + clamp(delay_min/8, 4ms, 16ms)`)任一命中,就把 `snd_ssthresh` 钉在当前 cwnd 退出慢启动。
- `cubictcp_cwnd_event_tx_start()`(`net/ipv4/tcp_cubic.c:142`):应用受限空闲后把 `epoch_start` 平移,使曲线按"实际发送时间"而非墙钟增长。`cubictcp_state()`(`net/ipv4/tcp_cubic.c:355`)在进入 Loss 时重置私有区。

#### BBR(`net/ipv4/tcp_bbr.c`,`cong_control` 类)

四个模式 `BBR_STARTUP → DRAIN → PROBE_BW ↔ PROBE_RTT`(`enum bbr_mode`,`net/ipv4/tcp_bbr.c:82`)。`bbr_main()`(`net/ipv4/tcp_bbr.c:1028`)每 ACK 三步:`bbr_update_model()`(`net/ipv4/tcp_bbr.c:1017`)、`bbr_set_pacing_rate(bw × pacing_gain)`、`bbr_set_cwnd()`。

- **模型**:`bbr_update_bw()`(`net/ipv4/tcp_bbr.c:762`)按 `rs->prior_delivered` 是否越过 `next_rtt_delivered` 判定"一个 round"(按包计时的 RTT),`bw = delivered << 24 / interval_us` 进 10 个 round 的 `minmax_running_max` 窗口(应用受限样本仅在 ≥ 当前估计时纳入);`bbr_lt_bw_sampling()`(`net/ipv4/tcp_bbr.c:689`)检测"限速器"(两个连续区间损失率 >20% 且 bw 相近 → 用长期 bw);`bbr_check_full_bw_reached()`(`net/ipv4/tcp_bbr.c:874`)连续 3 个 round 增幅 <25% 判 STARTUP 填满管道;`bbr_check_drain()`(`net/ipv4/tcp_bbr.c:894`)inflight 降到 BDP 以下退出 DRAIN;`bbr_update_min_rtt()`(`net/ipv4/tcp_bbr.c:942`)维护 10 s 窗口的 min_rtt,窗口过期进入 PROBE_RTT 把 in-flight 压到 4(`bbr_cwnd_min_target`)至少 200 ms 并置 `app_limited`;`bbr_update_gains()`(`net/ipv4/tcp_bbr.c:988`)按模式选增益:STARTUP 2.885(=2/ln2,每 RTT 翻倍),DRAIN 1/2.885,PROBE_BW 按 8 相位循环 `bbr_pacing_gain[]`(`net/ipv4/tcp_bbr.c:163`:1.25/0.75/1×6),cwnd_gain 稳态为 2。
- **输出**:`bbr_set_pacing_rate()`(`net/ipv4/tcp_bbr.c:287`)写入 `sk_pacing_rate`(含 1% 余量,只在填满管道后或速率更高时更新,避免抖动);`bbr_set_cwnd()`(`net/ipv4/tcp_bbr.c:520`)目标 `bdp = bw × min_rtt × cwnd_gain` + ACK 聚合补偿(`bbr_update_ack_aggregation`,`net/ipv4/tcp_bbr.c:818`)+ 量化预算(`bbr_quantization_budget`,`net/ipv4/tcp_bbr.c:396`,应对 TSO/GSO 突发),填满管道后 `cwnd = min(cwnd + acked, target)`,下限 4,PROBE_RTT 时压到 4;`bbr_set_cwnd_to_recover_or_restore()`(`net/ipv4/tcp_bbr.c:481`)在丢包恢复期用包守恒。
- **其他回调**:`bbr_init()`(`net/ipv4/tcp_bbr.c:1040`)置 `snd_ssthresh = TCP_INFINITE_SSTHRESH`、把 `sk_pacing_status` 改为 `SK_PACING_NEEDED`;`bbr_ssthresh()`(`net/ipv4/tcp_bbr.c:1102`)只保存 cwnd(`bbr_save_cwnd`)不改 ssthresh——BBR 不靠丢包减窗;`bbr_undo_cwnd()`(`net/ipv4/tcp_bbr.c:1091`)重置 full_bw 检测;`bbr_set_state()`(`net/ipv4/tcp_bbr.c:1130`)把 RTO 当作 round 结束并做一次 LT 采样;`bbr_cwnd_event_tx_start()`(`net/ipv4/tcp_bbr.c:333`)处理空闲重启;`bbr_sndbuf_expand()`(`net/ipv4/tcp_bbr.c:1082`)返回 3;`bbr_min_tso_segs()`(`net/ipv4/tcp_bbr.c:300`)按带宽决定最小 TSO 段数;`bbr_get_info()`(`net/ipv4/tcp_bbr.c:1108`)导出 `INET_DIAG_BBRINFO`(`ss -i` 的 `bbr:` 行)。

#### Reno 与 DCTCP

- **Reno**:`tcp_reno_cong_avoid()`/`tcp_reno_ssthresh()`(`net/ipv4/tcp_cong.c:518`,`max(cwnd/2, 2)`)/`tcp_reno_undo_cwnd()`(`net/ipv4/tcp_cong.c:526`,`max(cwnd, prior_cwnd)`),`tcp_reno`(`net/ipv4/tcp_cong.c:535`)带 `TCP_CONG_NON_RESTRICTED`,是所有回退的终点(模块拿不到引用、DCTCP 无 ECN 时都是它)。它只有这三个回调,因此 §3.2 的空闲重启与 cwnd 验证对它(以及所有没有 `cong_control` 的算法)都生效。
- **DCTCP**(`net/ipv4/tcp_dctcp.c`):`dctcp_init()`(`net/ipv4/tcp_dctcp.c:89`)若连接未启用 ECN 则**直接把 `icsk_ca_ops` 换成 `dctcp_reno`**(`net/ipv4/tcp_dctcp.c:270`,名为 `dctcp-reno`)并 `INET_ECN_dontxmit()`;`in_ack_event = dctcp_update_alpha()`(`net/ipv4/tcp_dctcp.c:127`)每个 RTT 用 `delivered_ce / delivered` 的分数按 `α = (1-g)α + g·F`(g=1/16)更新;`dctcp_ssthresh()`(`net/ipv4/tcp_dctcp.c:118`)= `cwnd × (1 - α/2^11)`——α 是 11 位定点;`dctcp_cwnd_event()`(`net/ipv4/tcp_dctcp.c:193`)处理 `CA_EVENT_ECN_IS_CE`/`ECN_NO_CE`(跟踪接收侧 CE 状态,决定是否置 ECE)与 `CA_EVENT_LOSS`(`dctcp_react_to_loss()` 记 `loss_cwnd`,并 `tcp_plb_update_state_upon_rto()`);`dctcp_cwnd_event_tx_start()`(`net/ipv4/tcp_dctcp.c:212`)顺带 `tcp_plb_check_rehash()`。DCTCP 是目前唯一内嵌 PLB(Protective Load Balancing,`net/ipv4/tcp_plb.c`,连续多个 round 拥塞或 RTO 后换 ECMP 哈希)的算法。

#### 其他算法一览(`CONFIG_TCP_CONG_ADVANCED` 下)

| 算法 | Kconfig / 模块 | ops 名 | 核心思想 | 用到的回调 |
| ---- | ------------- | ------ | -------- | ---------- |
| BIC | `TCP_CONG_BIC` / `tcp_bic.c` | `bic` | 二分搜索 cwnd,Unique Response 高速版 | `cong_avoid`、`set_state`、`pkts_acked` |
| H-TCP | `TCP_CONG_HTCP` / `tcp_htcp.c` | `htcp` | 按距离上次丢包的时间调 AI 增量 | `cong_avoid`、`set_state`、`pkts_acked`(吞吐测量) |
| HighSpeed | `TCP_CONG_HSTCP` / `tcp_highspeed.c` | `highspeed` | 查表:随 cwnd 增大更激进的 AIMD | `cong_avoid` |
| Westwood+ | `TCP_CONG_WESTWOOD` / `tcp_westwood.c` | `westwood` | 用带宽估计设置 ssthresh 而非减半 | Reno `cong_avoid` + `cwnd_event`、`in_ack_event`、`pkts_acked` |
| Veno | `TCP_CONG_VENO` / `tcp_veno.c` | `veno` | 区分随机丢包与拥塞丢包(无线) | `cong_avoid`、`pkts_acked`、`set_state`、`cwnd_event` |
| Hybla | `TCP_CONG_HYBLA` / `tcp_hybla.c` | `hybla` | 消除长 RTT 惩罚(卫星) | `cong_avoid`、`set_state` |
| Scalable | `TCP_CONG_SCALABLE` / `tcp_scalable.c` | `scalable` | 每 ACK +1、乘性减到 `cwnd/100` | `cong_avoid` |
| TCP-NV | `TCP_CONG_NV` / `tcp_nv.c` | `nv` | 用 RTT 与 cwnd 的关系替代丢包信号 | `cong_avoid`、`pkts_acked`、`set_state`、`get_info` |
| Illinois | `TCP_CONG_ILLINOIS` / `tcp_illinois.c` | `illinois` | 按排队延迟调 AI/MD | `cong_avoid`、`pkts_acked`、`set_state`、`get_info` |
| YeAH | `TCP_CONG_YEAH` / `tcp_yeah.c` | `yeah` | Vegas 基础上的混合低速/高速模式 | `cong_avoid` + Vegas 的 `pkts_acked`/`set_state`/`cwnd_event` |
| TCP Low Priority | `TCP_CONG_LP` / `tcp_lp.c` | `lp` | 用延迟推断可用带宽,主动让路 | `cong_avoid`、`pkts_acked` |
| CDG | `TCP_CONG_CDG` / `tcp_cdg.c` | `cdg` | 延迟梯度丢包检测,非 ECN 下的 AQM 响应 | `cong_avoid`、`cwnd_event`、`pkts_acked` |
| Vegas | `TCP_CONG_VEGAS` / `tcp_vegas.c` | `vegas` | 基于排队延迟的窗口调整 | `cong_avoid`、`pkts_acked`、`set_state`、`cwnd_event`、`get_info` |

Reno 没有 Kconfig 开关,内建于 `tcp_cong.o`。

### 3.13 BPF 拥塞控制(`net/ipv4/bpf_tcp_ca.c`,简述)

BBR/CUBIC 源码中大量 `__bpf_kfunc` 标记的函数,就是给 BPF struct_ops 程序复用的。`tcp_congestion_ops` 以 `struct_ops` 名 `tcp_congestion_ops` 注册(`net/ipv4/bpf_tcp_ca.c:332`):`reg`/`unreg`/`update` 分别对接 `tcp_register_congestion_control()`/`tcp_unregister_congestion_control()`/`tcp_update_congestion_control()`(`net/ipv4/bpf_tcp_ca.c:238`–`:248`),`validate` 调 `tcp_validate_congestion_control()`,`init_member`(`net/ipv4/bpf_tcp_ca.c:210`)只允许用户设置 `flags`(限 `TCP_CONG_MASK`)和 `name`;BPF 程序可以覆盖 §2.1 表中除 `name`/`owner`/`key`/`list` 之外的全部回调,`cfi_stubs` 指向一组空实现。kfunc 集合 `bpf_tcp_ca_check_kfunc_ids`(`net/ipv4/bpf_tcp_ca.c:191`)开放给 BPF 的五个 helper:`tcp_reno_ssthresh`、`tcp_reno_cong_avoid`、`tcp_reno_undo_cwnd`、`tcp_slow_start`、`tcp_cong_avoid_ai`——BPF 算法可以"借用"Reno 的慢启动/AI;`tcp_ca_event()`/`tcp_in_ack_event()` 由协议栈调用,BPF 侧通过 `cwnd_event`/`in_ack_event` 回调接收,不需要 kfunc。验证器(`bpf_tcp_ca_verifier_ops`)允许 BPF 程序读 `tcp_sock`/`sock`,写则仅限白名单(`sk_pacing_rate`、`sk_pacing_status`、`icsk_ca_priv`、`icsk_ack.pending`、`snd_cwnd`、`snd_cwnd_cnt`、`snd_cwnd_stamp`、`snd_ssthresh`、`ecn_flags`、`app_limited`,`net/ipv4/bpf_tcp_ca.c:61`),并允许 `bpf_tcp_send_ack`、`sk_storage_get/delete`、`set/getsockopt`(release 回调除外)。注册的算法还各自登记了可被 BPF 调用的 kfunc 集(如 `tcp_bbr_check_kfunc_ids`、`tcp_cubic_check_kfunc_ids`、`tcp_dctcp_check_kfunc_ids`),供更高阶的 BPF 变体复用其内部函数。验证器细节见 [14-net-xdp.md](./14-net-xdp.md)。

## 4. 关键代码走读

### 4.1 `net/ipv4/tcp_cong.c:459(tcp_slow_start)` 与 `:473(tcp_cong_avoid_ai)`

```c
__bpf_kfunc u32 tcp_slow_start(struct tcp_sock *tp, u32 acked)
{
	u32 cwnd = min(tcp_snd_cwnd(tp) + acked, tp->snd_ssthresh);

	acked -= cwnd - tcp_snd_cwnd(tp);
	tcp_snd_cwnd_set(tp, min(cwnd, tp->snd_cwnd_clamp));

	return acked;
}
```

- 慢启动每个 ACK 加 1(`acked` 来自实际被确认的 MSS 数,stretched ACK 算 N 个,不是 RFC 3465 的字节计数),到 `snd_ssthresh` 封顶,**把没用完的 `acked` 返回**给拥塞避免——一个 ACK 跨越阈值时两部分都不丢。
- `tcp_cong_avoid_ai(tp, w, acked)` 是"每 `w` 个 ACK 加 1"的通用实现,`w` 由算法给(CUBIC 是 `cnt`,Reno 是 `cwnd`):用 `snd_cwnd_cnt` 累计分数包避免整型截断;开头先处理 `w` 突然变小(CUBIC 重算后)时残留的计数,防止"credits 累积在更大的 w 上"造成补偿性暴涨。两处 `snd_cwnd_clamp` 封顶是 v7.3.9 新增的防御:CUBIC 的 `cnt` 最小为 2,cwnd 可能涨到对端窗口毫无意义的大小。

### 4.2 `net/ipv4/tcp_input.c:3859(tcp_cong_control)`

```c
static void tcp_cong_control(struct sock *sk, u32 ack, u32 acked_sacked,
			     int flag, const struct rate_sample *rs)
{
	const struct inet_connection_sock *icsk = inet_csk(sk);

	if (icsk->icsk_ca_ops->cong_control) {
		icsk->icsk_ca_ops->cong_control(sk, ack, flag, rs);
		return;
	}

	if (tcp_in_cwnd_reduction(sk)) {
		/* Reduce cwnd if state mandates */
		tcp_cwnd_reduction(sk, acked_sacked, rs->losses, flag);
	} else if (tcp_may_raise_cwnd(sk, flag)) {
		/* Advance cwnd if state allows */
		tcp_cong_avoid(sk, ack, acked_sacked);
	}
	tcp_update_pacing_rate(sk);
}
```

- 这是 ACK 处理的"终极"汇聚点:状态机(`tcp_fastretrans_alert`)已经决定处于 CWR/Recovery 还是 Open,这里只按状态二选一——减窗永远优先于增窗,一个 ACK 不可能既减又增。
- `cong_control` 算法拿到的是 `flag` 与完整 `rate_sample`(含 `losses`、`is_app_limited`、`is_ack_delayed`),并且**不会**再有 `tcp_update_pacing_rate()`——BBR 自己写 `sk_pacing_rate`。
- 注释强调"所有发送与重传都推迟到之后":本函数在 `tcp_ack()` 中位于 `tcp_xmit_recovery()` 之前,保证发送时看到的 cwnd 已是最新值。

### 4.3 `net/ipv4/tcp_input.c:2986(tcp_cwnd_reduction)`:PRR

```c
void tcp_cwnd_reduction(struct sock *sk, int newly_acked_sacked, int newly_lost, int flag)
{
	struct tcp_sock *tp = tcp_sk(sk);
	int sndcnt = 0;
	int delta = tp->snd_ssthresh - tcp_packets_in_flight(tp);

	if (newly_acked_sacked <= 0 || WARN_ON_ONCE(!tp->prior_cwnd))
		return;

	tp->prr_delivered += newly_acked_sacked;
	if (delta < 0) {
		u64 dividend = (u64)tp->snd_ssthresh * tp->prr_delivered + tp->prior_cwnd - 1;
		sndcnt = div_u64(dividend, tp->prior_cwnd) - tp->prr_out;
	} else {
		sndcnt = max_t(int, tp->prr_delivered - tp->prr_out, newly_acked_sacked);
		if (flag & FLAG_SND_UNA_ADVANCED && !newly_lost)
			sndcnt++;
		sndcnt = min(delta, sndcnt);
	}
	/* Force a fast retransmit upon entering fast recovery */
	sndcnt = max(sndcnt, (tp->prr_out ? 0 : 1));
	tcp_snd_cwnd_set(tp, tcp_packets_in_flight(tp) + sndcnt);
}
```

- PRR 不直接改 cwnd,而是算 `sndcnt`:"在当前在途量之外还允许发几个"。`cwnd = packets_in_flight + sndcnt`,所以每个 ACK 到来时 cwnd 自动跟随在途量下降,再按策略补一点余量。
- `delta < 0`(在途仍高于 ssthresh):按比例缩——理想情况下整个恢复期发送总量为 `ssthresh × delivered / prior_cwnd`,减去已发的 `prr_out`。
- `delta >= 0`(在途已低于 ssthresh):包守恒,至少允许发回与本次确认等量的包;若 `snd_una` 推进且**没有新丢包**(`!newly_lost`,`rs->losses` 来自 RACK 标丢),多给 1 个,让 cwnd 向 ssthresh 慢启动,加快修复。
- 最后 `max(sndcnt, prr_out ? 0 : 1)`:刚进入恢复期尚未发任何重传时至少放行 1 个,保证快速重传能发出去,即使 ACK 只 SACK 了一个小包。

### 4.4 `net/ipv4/tcp_input.c:1071(tcp_rtt_estimator)` 与 `:1176(tcp_set_rto)`

```c
	if (srtt != 0) {
		m -= (srtt >> 3);	/* m is now error in rtt est */
		srtt += m;		/* rtt = 7/8 rtt + 1/8 new */
		if (m < 0) {
			m = -m;		/* m is now abs(error) */
			m -= (tp->mdev_us >> 2);   /* similar update on mdev */
			if (m > 0)
				m >>= 3;
		} else {
			m -= (tp->mdev_us >> 2);
		}
		tp->mdev_us += m;		/* mdev = 3/4 mdev + 1/4 new */
		if (tp->mdev_us > tp->mdev_max_us) {
			tp->mdev_max_us = tp->mdev_us;
			if (tp->mdev_max_us > tp->rttvar_us)
				tp->rttvar_us = tp->mdev_max_us;
		}
		if (after(tp->snd_una, tp->rtt_seq)) {
			if (tp->mdev_max_us < tp->rttvar_us)
				tp->rttvar_us -= (tp->rttvar_us - tp->mdev_max_us) >> 2;
			tp->rtt_seq = tp->snd_nxt;
			tp->mdev_max_us = tcp_rto_min_us(sk);
			tcp_bpf_rtt(sk, mrtt_us, srtt);
		}
	} else { /* 首个样本:srtt = m << 3,mdev = m << 1 → rto = 3×rtt */ }
	WRITE_ONCE(tp->srtt_us, max(1U, srtt));
```

- Jacobson 1988 的 RTT/RTTVAR 估计(`srtt_us` 存放时已 ×8,避免浮点)。Linux 的差异在 `m < 0`(RTT 下降)分支:误差减去 `mdev/4` 后若仍为正,再 `>>= 3`——即 RTT 变小时大误差几乎不抬高 mdev(源码注释:类似 Eifel,阻止 RTO 在 RTT 下降时反而增长),而 mdev 向下衰减的速度不变。
- `rttvar_us` 取 `mdev_max` 的上界,每个 RTT(`snd_una` 越过 `rtt_seq`)后 `mdev_max` 重置为 `tcp_rto_min_us()`,`rttvar` 向下衰减 1/4:这样一次尖峰会抬高 RTO,但持续几个 RTT 后回到 `rtt_min`。`tcp_rto_min()`(`include/net/tcp.h:901`)取 `icsk_rto_min`(sysctl `tcp_rto_min_us`,默认 `TCP_RTO_MIN`)与路由 `RTAX_RTO_MIN` 中被锁定者。
- RTO = `srtt + rttvar`:`tcp_set_rto()`(`net/ipv4/tcp_input.c:1176`)只有两行——`icsk_rto = __tcp_set_rto(tp)`(`include/net/tcp.h:879`,即 `(srtt_us >> 3) + rttvar_us`)和 `tcp_bound_rto()`(`include/net/tcp.h:874`,封顶 `icsk_rto_max`)。它在每次有效 RTT 样本后被调用,`tcp_ack_update_rtt()` 随后清 `icsk_backoff`;RTO 指数回退只在 `tcp_retransmit_timer()` 中修改 `icsk_rto`,不污染这里的估计。

### 4.5 `net/ipv4/tcp_input.c:3329(tcp_fastretrans_alert)`:状态机 E 步

```c
	switch (icsk->icsk_ca_state) {
	case TCP_CA_Recovery:
		if (!(flag & FLAG_SND_UNA_ADVANCED)) {
			if (tcp_is_reno(tp))
				tcp_add_reno_sack(sk, num_dupack, ece_ack);
		} else if (tcp_try_undo_partial(sk, prior_snd_una))
			return;

		if (tcp_try_undo_dsack(sk))
			tcp_try_to_open(sk, flag);

		tcp_identify_packet_loss(sk, ack_flag);
		if (icsk->icsk_ca_state != TCP_CA_Recovery) {
			if (!tcp_time_to_recover(tp))
				return;
			/* Undo reverts the recovery state. If loss is evident,
			 * starts a new recovery (e.g. reordering then loss);
			 */
			tcp_enter_recovery(sk, ece_ack);
		}
		break;
	case TCP_CA_Loss:
		tcp_process_loss(sk, flag, num_dupack, rexmit);
		if (icsk->icsk_ca_state != TCP_CA_Loss)
			tcp_update_rto_time(tp);
		tcp_identify_packet_loss(sk, ack_flag);
		if (!(icsk->icsk_ca_state == TCP_CA_Open ||
		      (*ack_flag & FLAG_LOST_RETRANS)))
			return;
		fallthrough;
	default:
		/* Reno: tcp_add_reno_sack();Open/Disorder: tcp_try_undo_dsack() */
		tcp_identify_packet_loss(sk, ack_flag);
		if (!tcp_time_to_recover(tp)) {
			tcp_try_to_open(sk, flag);
			return;
		}
		/* MTU probe failure: don't reduce cwnd  ... */
		tcp_enter_recovery(sk, ece_ack);
	}
	*rexmit = REXMIT_LOST;
```

- Recovery 分支的顺序很讲究:先处理"非推进 ACK"(Reno 的 dupack 累计)或"推进 ACK"(partial ACK 的 undo 机会),再试 DSACK undo,然后才做丢包检测。`tcp_try_undo_dsack()` 成功会调 `tcp_try_to_open()` 把状态改为 Open/Disorder,此时若 RACK 仍找到新丢包,就**重新**进入 Recovery——注释 "reordering then loss" 描述的正是这种先乱序后真丢包的场景。
- Loss 分支只有在 `tcp_process_loss()` 把状态改回 Open,或重传本身又丢了(`FLAG_LOST_RETRANS`)时才 `fallthrough` 到 default;前者让"undo 后发现仍有洞"的连接能立刻走快速恢复,后者让重传的丢失直接触发下一轮 Recovery 而不是再等 RTO。`tcp_update_rto_time()` 累计 `total_rto_time`(供 `tcp_info` 的 `tcpi_total_rto_time`)。
- default 分支中 `tcp_time_to_recover()` 为假时 `tcp_try_to_open()`:有 ECE 就进 CWR,否则按是否有左外包/重传在 Open 与 Disorder 之间摆动——Disorder 的存在只是为了让 Open 的 ACK 处理保持在快路径。

### 4.6 `net/ipv4/tcp_recovery.c:58(tcp_rack_detect_loss)`

```c
static void tcp_rack_detect_loss(struct sock *sk, u32 *reo_timeout)
{
	struct tcp_sock *tp = tcp_sk(sk);
	u32 reo_wnd = tcp_rack_reo_wnd(sk);

	*reo_timeout = 0;
	list_for_each_entry_safe(skb, n, &tp->tsorted_sent_queue, tcp_tsorted_anchor) {
		struct tcp_skb_cb *scb = TCP_SKB_CB(skb);
		s32 remaining;

		/* Skip ones marked lost but not yet retransmitted */
		if ((scb->sacked & TCPCB_LOST) && !(scb->sacked & TCPCB_SACKED_RETRANS))
			continue;

		if (!tcp_skb_sent_after(tp->rack.mstamp, tcp_skb_timestamp_us(skb),
					tp->rack.end_seq, scb->end_seq))
			break;

		remaining = tcp_rack_skb_timeout(tp, skb, reo_wnd);
		if (remaining <= 0) {
			tcp_mark_skb_lost(sk, skb);
			list_del_init(&skb->tcp_tsorted_anchor);
		} else {
			*reo_timeout = max_t(u32, *reo_timeout, remaining);
		}
	}
}
```

- 遍历的是 `tsorted_sent_queue`——按发送时间升序排列的"已发、未被 SACK/未标丢"的 skb 链表(`tcp_update_skb_after_send()` 入队,`tcp_mark_skb_lost()` 后由调用者摘除)。因此一旦遇到比 `rack.mstamp` 晚发的包就可以 `break`,复杂度与"比最新已确认包更早发的包数"成正比,而不是整个窗口。
- 已标丢但尚未重传的包跳过(不要重复标);`tcp_rack_skb_timeout()` 为正说明还没过 `RTT + reo_wnd`,记录最大剩余时间作为 reordering 定时器的到期点。
- 与老式 dupthresh 相比,RACK 的判据在时间域而非计数域,天然覆盖尾丢包(TLP 负责最后的"没有任何更新包"场景)和重传包的再丢失。

### 4.7 `net/ipv4/tcp_output.c:3099(tcp_schedule_loss_probe)`:TLP 何时发

```c
	early_retrans = READ_ONCE(sock_net(sk)->ipv4.sysctl_tcp_early_retrans);
	if ((early_retrans != 3 && early_retrans != 4) ||
	    !tcp_is_sack(tp) ||
	    (icsk->icsk_ca_state != TCP_CA_Open && icsk->icsk_ca_state != TCP_CA_CWR))
		return false;

	if (tp->srtt_us) {
		timeout_us = tp->srtt_us >> 2;               /* 2 × RTT */
		if (tp->packets_out == 1)
			timeout_us += tcp_rto_min_us(sk);   /* 给延迟 ACK 留时间 */
		else
			timeout_us += TCP_TIMEOUT_MIN_US;
		timeout = usecs_to_jiffies(timeout_us);
	} else {
		timeout = TCP_TIMEOUT_INIT;
	}
	rto_delta_us = advancing_rto ? jiffies_to_usecs(inet_csk(sk)->icsk_rto) : tcp_rto_delta_us(sk);
	if (rto_delta_us > 0)
		timeout = min_t(u32, timeout, usecs_to_jiffies(rto_delta_us));
	tcp_reset_xmit_timer(sk, ICSK_TIME_LOSS_PROBE, timeout, true);
```

- TLP 是对 RACK 的补充:RACK 需要"有更新包被确认"作为参照,而尾丢包时后面没有任何包。TLP 在 2×RTT 后主动发一个探测,其 ACK(DSACK 或推进)给 RACK 提供参照。
- 只在 Open/CWR 且 SACK 连接上做;`tcp_early_retrans` 历史上控制 SACK Reneging/FRTO 等分级开关,v7.3.9 中只剩 3/4 两档有意义(都启用 TLP)。
- 只剩一个在途包时等待 `tcp_rto_min_us()`(通常 200 ms)而不是 2 ms,是因为对端可能延迟 ACK;无论哪种都不能晚于 RTO(`tcp_rto_delta_us()` 算出 RTO 距现在多久),否则 TLP 就失去"抢在 RTO 之前"的意义。`pace_delay = true` 让超时再加上 pacing 间隔。

### 4.8 `net/ipv4/tcp_input.c:2555(tcp_enter_loss)`

```c
	tcp_timeout_mark_lost(sk);

	/* Reduce ssthresh if it has not yet been made inside this window. */
	if (icsk->icsk_ca_state <= TCP_CA_Disorder ||
	    !after(tp->high_seq, tp->snd_una) ||
	    (icsk->icsk_ca_state == TCP_CA_Loss && !icsk->icsk_retransmits)) {
		tp->prior_ssthresh = tcp_current_ssthresh(sk);
		tp->prior_cwnd = tcp_snd_cwnd(tp);
		WRITE_ONCE(tp->snd_ssthresh, icsk->icsk_ca_ops->ssthresh(sk));
		tcp_ca_event(sk, CA_EVENT_LOSS);
		tcp_init_undo(tp);
	}
	tcp_snd_cwnd_set(tp, tcp_packets_in_flight(tp) + 1);
	tp->snd_cwnd_cnt   = 0;
	tp->snd_cwnd_stamp = tcp_jiffies32;
	/* ... reordering 上界收紧 ... */
	tcp_set_ca_state(sk, TCP_CA_Loss);
	tp->high_seq = tp->snd_nxt;
	tp->tlp_high_seq = 0;
	tcp_ecn_queue_cwr(tp);
	tp->frto = READ_ONCE(net->ipv4.sysctl_tcp_frto) &&
		   (new_recovery || icsk->icsk_retransmits) &&
		   !inet_csk(sk)->icsk_mtup.probe_size;
```

- "每个窗口只减一次 ssthresh"的三个条件:Open/Disorder(新窗口)、`high_seq` 已被确认(上一个恢复期结束)、Loss 态的首次重传(`!icsk_retransmits`)。连续 RTO 在同一个窗口内时不再重复乘性减,只做 `cwnd = packets_in_flight + 1` 的线性压缩。
- `cwnd = packets_in_flight + 1` 而不是 1:在途的(重传)包仍占用窗口,这一项保证至少能再发 1 个重传。`tcp_init_undo()` 记下 `undo_marker`,使 F-RTO 能判断这次 RTO 是否伪超时。
- `CA_EVENT_LOSS` 让 DCTCP 等算法在此处做一次性调整;`tcp_ecn_queue_cwr()` 排队 CWR(RTO 后 cwnd 很小,必须告知对端)。F-RTO 由 `sysctl_tcp_frto`(默认 2)、`new_recovery || icsk_retransmits` 与"未在做 MTU 探测"三者共同决定,语义见源码注释引用的 RFC 5682 §3.1 步骤 1 与 §3.2;`tcp_process_loss()` 中的 F-RTO 逻辑见 §3.6。

### 4.9 `net/ipv4/tcp_timer.c:538(tcp_retransmit_timer)`:RTO 回退

```c
	if (sk->sk_state == TCP_ESTABLISHED &&
	    (tp->thin_lto || READ_ONCE(net->ipv4.sysctl_tcp_thin_linear_timeouts)) &&
	    tcp_stream_is_thin(tp) &&
	    icsk->icsk_retransmits <= TCP_THIN_LINEAR_RETRIES) {
		icsk->icsk_backoff = 0;
		icsk->icsk_rto = clamp(__tcp_set_rto(tp), tcp_rto_min(sk), tcp_rto_max(sk));
	} else if (sk->sk_state != TCP_SYN_SENT ||
		   tp->total_rto > READ_ONCE(net->ipv4.sysctl_tcp_syn_linear_timeouts)) {
		icsk->icsk_backoff++;
		icsk->icsk_rto = min(icsk->icsk_rto << 1, tcp_rto_max(sk));
	}
	tcp_reset_xmit_timer(sk, ICSK_TIME_RETRANS, tcp_clamp_rto_to_user_timeout(sk), false);
	if (retransmits_timed_out(sk, READ_ONCE(net->ipv4.sysctl_tcp_retries1) + 1, 0))
		__sk_dst_reset(sk);
```

- 指数回退只翻倍 `icsk_rto`、不动 `srtt/rttvar`——`tcp_rtt_estimator()` 永远基于样本,RTO 倍增是独立的临时量;一旦收到有效 RTT 样本 `tcp_set_rto()` 重算并清 `icsk_backoff`。
- 细流(交互式、`packets_out < 4`)的线性超时:这些流对延迟敏感而带宽无益,倍增只会卡住;限 6 次后恢复指数,防止对黑洞持续高频重传。SYN_SENT 同理有 `tcp_syn_linear_timeouts` 次线性。
- `tcp_clamp_rto_to_user_timeout()` 把 RTO 夹在 `TCP_USER_TIMEOUT` 剩余时间内(超时返回 1 jiffy 立即触发);`tcp_retries1 + 1` 次仍失败则丢弃路由缓存,下次 `rebuild_header()` 重新查路由(可能换路径)。

### 4.10 `net/ipv4/tcp_output.c:2815(tcp_pacing_check)` 与 `tcp_small_queue_check()` 的双重检查

```c
static bool tcp_pacing_check(struct sock *sk)
{
	struct tcp_sock *tp = tcp_sk(sk);

	if (!tcp_needs_internal_pacing(sk))
		return false;
	if (tp->tcp_wstamp_ns <= tp->tcp_clock_cache)
		return false;
	if (!hrtimer_is_queued(&tp->pacing_timer)) {
		hrtimer_start(&tp->pacing_timer, ns_to_ktime(tp->tcp_wstamp_ns),
			      HRTIMER_MODE_ABS_PINNED_SOFT);
		sock_hold(sk);
	}
	return true;
}
```

- 这个闸门返回"是否应该停止本次 `tcp_write_xmit()`"。pacing 只在 `SK_PACING_NEEDED` 时介入——sch_fq 存在时 TCP 完全不管;`tcp_wstamp_ns` 是下一个包的出发时刻(由上一个包按速率推进),`tcp_clock_cache` 是本次进入发送路径时刷新的"现在"。hrtimer 到期后 `tcp_pace_kick()` 持 `sock_hold` 的引用回到 `tcp_tsq_handler()`。
- `tcp_small_queue_check()` 的限额取 "2 个 skb 的 truesize" 与 "`sk_pacing_rate >> sk_pacing_shift`(约 1 ms 数据量)" 的较大者,再被 `tcp_limit_output_bytes` 封顶、`<< factor`(重传 ×2);`sk_wmem_alloc` 超限则置 `TSQ_THROTTLED`,但**置位后再检查一次**——TX 完成回调可能在第一次判断和置位之间发生,这是经典的双重检查,漏掉会导致连接被永久节流。重传队列空或只有一个包时直接放行,避免死等 TX 完成回调。
- hrtimer 用 `HRTIMER_MODE_ABS_PINNED_SOFT`:绝对时间、绑定本 CPU、软中断回调——与 `tcp_clock_cache` 用同一个时钟源(`tcp_mstamp_refresh_inline()` 把 `tcp_clock_ns()` 换算成微秒存进 `tcp_mstamp`,`include/net/tcp.h:1023`)。

### 4.11 `net/ipv4/tcp_cubic.c:321(cubictcp_cong_avoid)` 与 `:211(bictcp_update)` 核心

```c
__bpf_kfunc static void cubictcp_cong_avoid(struct sock *sk, u32 ack, u32 acked)
{
	if (!tcp_is_cwnd_limited(sk))
		return;
	if (tcp_in_slow_start(tp)) {
		acked = tcp_slow_start(tp, acked);
		if (!acked)
			return;
	}
	bictcp_update(ca, tcp_snd_cwnd(tp), acked);
	tcp_cong_avoid_ai(tp, ca->cnt, acked);
}
```

```c
	t = (s32)(tcp_jiffies32 - ca->epoch_start) + usecs_to_jiffies(ca->delay_min);
	t <<= BICTCP_HZ;  do_div(t, HZ);              /* 单位换成 2^10 / 秒 */
	offs = (t < ca->bic_K) ? ca->bic_K - t : t - ca->bic_K;
	delta = (cube_rtt_scale * offs * offs * offs) >> (10 + 3 * BICTCP_HZ);
	bic_target = (t < ca->bic_K) ? ca->bic_origin_point - delta : ca->bic_origin_point + delta;
	if (bic_target > cwnd)
		ca->cnt = cwnd / (bic_target - cwnd);
	else
		ca->cnt = 100 * cwnd;              /* 非常小的增量 */
	if (ca->last_max_cwnd == 0 && ca->cnt > 20)
		ca->cnt = 20;                      /* 首个 epoch:每 RTT 5% */
	/* tcp_friendliness ... */
	ca->cnt = max(ca->cnt, 2U);
```

- 与 Reno 的结构完全一样,只是把 `w = cwnd` 换成 `w = cnt`;CUBIC 函数只在每 jiffy 最多重算一次,其余 ACK 直接用缓存的 `cnt`。
- `delay_min`(HyStart 测得的最小 RTT)被加进 t:把时间原点回推到"上一个包发出"的时刻,使凹形段在 RTT 内平滑。`bic_K` 是从当前 cwnd 回到 `W_max` 需要的时间(单位 bictcp_HZ),`t < K` 时是凹的、之后凸的。
- `cnt = cwnd / (W(t) - cwnd)` 把连续的 W(t) 离散成"每 cnt 个 ACK 加 1";`cnt >= 2` 保证 CUBIC 在凸段的增速不超过每 RTT 1.5 倍——这是 BBR 之前防止高速链路上 cwnd 暴涨的关键限制。

### 4.12 `net/ipv4/tcp_bbr.c:1028(bbr_main)` 与 `:520(bbr_set_cwnd)`

```c
__bpf_kfunc static void bbr_main(struct sock *sk, u32 ack, int flag, const struct rate_sample *rs)
{
	bbr_update_model(sk, rs);
	bw = bbr_bw(sk);
	bbr_set_pacing_rate(sk, bw, bbr->pacing_gain);
	bbr_set_cwnd(sk, rs, rs->acked_sacked, bw, bbr->cwnd_gain);
}
```

```c
	if (!acked)
		goto done;                         /* 没有完整 ACK 的包,只套上限 */
	if (bbr_set_cwnd_to_recover_or_restore(sk, rs, acked, &cwnd))
		goto done;                         /* 恢复期包守恒 */
	target_cwnd = bbr_bdp(sk, bw, gain);   /* bw × min_rtt × cwnd_gain */
	target_cwnd += bbr_ack_aggregation_cwnd(sk);
	target_cwnd = bbr_quantization_budget(sk, target_cwnd);
	if (bbr_full_bw_reached(sk))            /* 只有填满管道后才允许向下收敛 */
		cwnd = min(cwnd + acked, target_cwnd);
	else if (cwnd < target_cwnd || tp->delivered < TCP_INIT_CWND)
		cwnd = cwnd + acked;
	cwnd = max(cwnd, bbr_cwnd_min_target);
done:
	tcp_snd_cwnd_set(tp, min(cwnd, tp->snd_cwnd_clamp));
	if (bbr->mode == BBR_PROBE_RTT)
		tcp_snd_cwnd_set(tp, min(tcp_snd_cwnd(tp), bbr_cwnd_min_target));
```

- `bbr_main` 是 `cong_control` 回调:三个动作——更新模型、写 pacing rate、写 cwnd。cwnd 在 BBR 里只是"允许的在途上限"(防止突发),发送节奏主要由 pacing rate 决定。
- `cwnd` 向 `target_cwnd` 收敛的方式是"每 ACK 增 acked,但不超过 target":这意味着 cwnd 永远不会突变,只会以 ACK 为时钟平滑靠近目标;`min(cwnd, 4)` 在 PROBE_RTT 中把队列排空。`bbr_set_cwnd_to_recover_or_restore()` 在 `CA_Recovery/CWR/Loss` 时进入包守恒并在恢复结束时恢复 `prior_cwnd`——即便如此,`tcp_end_cwnd_reduction()` 对 BBR 直接返回,BBR 的 cwnd 不被协议栈钉到 ssthresh。

## 5. 配置与开关

### 5.1 Kconfig

| 选项 | 作用 | 影响点 |
| ---- | ---- | ------ |
| `CONFIG_TCP_CONG_ADVANCED` | 打开"高级拥塞控制"菜单;关闭时只有 CUBIC(内建)+ Reno | `net/ipv4/Kconfig:468` |
| `CONFIG_TCP_CONG_CUBIC` | CUBIC;非 ADVANCED 时自动 `default y` | `net/ipv4/Makefile:50` |
| `CONFIG_DEFAULT_TCP_CONG` + `CONFIG_DEFAULT_*` 选择项 | 默认算法名(默认 `cubic`;可选 `bic`/`htcp`/`hybla`/`vegas`/`westwood`/`veno`/`reno`/`dctcp`/`cdg`/`bbr`) | `tcp_congestion_default()`(`net/ipv4/tcp_cong.c:314`) |
| `CONFIG_TCP_CONG_BBR` | BBR(`default n`) | `net/ipv4/Makefile:47`;需配合 sch_fq 以获得 `SK_PACING_FQ` |
| `CONFIG_TCP_CONG_DCTCP` | DCTCP + `dctcp-reno` | `net/ipv4/Makefile:51` |
| `CONFIG_TCP_CONG_BIC`/`HSTCP`/`HTCP`/`HYBLA`/`VEGAS`/`WESTWOOD`/`VENO`/`NV`/`SCALABLE`/`LP`/`YEAH`/`ILLINOIS`/`CDG` | 其他算法,均为 tristate | `net/ipv4/Makefile:48`–`:62` |
| `CONFIG_BPF_SYSCALL` | 编译 `bpf_tcp_ca.o`,允许 BPF struct_ops 拥塞控制 | `net/ipv4/Makefile:72` |
| Reno | 无开关,内建于 `tcp_cong.o` | `net/ipv4/Makefile:11` |

### 5.2 sysctl(`net.ipv4.*`,注册于 `net/ipv4/sysctl_net_ipv4.c`,默认值在 `net/ipv4/tcp_ipv4.c:3450` 起)

| sysctl | 默认 | 作用与影响点 |
| ------ | ---- | ------------ |
| `tcp_congestion_control` | `cubic` | netns 默认算法;`proc_tcp_congestion_control()`(`net/ipv4/sysctl_net_ipv4.c:221`)→ `tcp_set_default_congestion_control()` |
| `tcp_available_congestion_control` | 只读 | 已注册算法列表(`tcp_get_available_congestion_control`) |
| `tcp_allowed_congestion_control` | `reno cubic` | 非 `CAP_NET_ADMIN` 可用集合;`tcp_set_allowed_congestion_control()` 三遍扫描(校验、清旧、置新) |
| `tcp_ecn` | 2 | 0 关闭、1 入出 ECN、2 入 ECN 出非 ECN、3~5 AccECN;`tcp_ecn_send_syn()`/`tcp_ecn_create_request()` |
| `tcp_ecn_fallback` | 1 | AccECN 握手反馈校验与回退(`tcp_accecn_validate_syn_feedback()`) |
| `tcp_ecn_option` / `tcp_ecn_option_beacon` | 2 / 0 | AccECN 选项发送策略(最小/完整/持续)与信标周期 |
| `tcp_recovery` | 1(`TCP_RACK_LOSS_DETECTION`) | bit0 启用 RACK;bit1 `TCP_RACK_STATIC_REO_WND` 固定 reo_wnd;bit2 `TCP_RACK_NO_DUPTHRESH` 不再退化为 dupack 阈值 |
| `tcp_early_retrans` | 3 | 3/4 启用 TLP(`tcp_schedule_loss_probe()`) |
| `tcp_reordering` / `tcp_max_reordering` | 3 / 300 | 初始乱序度与上限;RACK/NewReno 用它做 dupack 阈值 |
| `tcp_frto` | 2 | F-RTO 开关 |
| `tcp_sack` / `tcp_dsack` | 1 / 1 | SACK 协商;关闭后走 `tcp_newreno_mark_lost()` 路径 |
| `tcp_thin_linear_timeouts` | 0 | 细流线性 RTO(也可用 `TCP_THIN_LINEAR_TIMEOUTS` 选项,`tp->thin_lto`) |
| `tcp_retrans_collapse` | 1 | 允许重传时合并 skb(`tcp_retrans_try_collapse()`) |
| `tcp_mtu_probing` / `tcp_base_mss` / `tcp_mtu_probe_floor` / `tcp_min_snd_mss` | 0 / 1024 / 48 / 48 | PLPMTUD:0 关闭;1 仅在检测到黑洞时启用(RTO 超过 `tcp_retries1`,`tcp_mtu_probing()` 把 `search_low` 降到 base 以下);2 始终启用(`tcp_mtup_init()`);`tcp_base_mss` 是探测起点,`tcp_mtu_probe_floor` 是降 MSS 的下限 |
| `tcp_probe_threshold` / `tcp_probe_interval` | 8 / 600 | RFC 4821 主动探测的搜索区间下限与重探周期 |
| `tcp_retries1` / `tcp_retries2` / `tcp_orphan_retries` / `tcp_syn_retries` / `tcp_syn_linear_timeouts` | 3 / 15 / 0 / 6 / 4 | `tcp_write_timeout()` 的各个阈值(见 §3.7) |
| `tcp_rto_min_us` / `tcp_rto_max_ms` | 200000 / 120000 | 每 socket 的 RTO 上下限(`icsk_rto_min`/`icsk_rto_max`),路由 `RTAX_RTO_MIN` 可覆盖下限 |
| `tcp_min_rtt_wlen` | 300 | `tcp_update_rtt_min()` 的最小 RTT 窗口(秒) |
| `tcp_slow_start_after_idle` | 1 | 空闲超过 RTO 后 `tcp_cwnd_restart()`;也控制 `tcp_cwnd_application_limited()` |
| `tcp_pacing_ss_ratio` / `tcp_pacing_ca_ratio` | 200 / 120 | `tcp_update_pacing_rate()` 的百分比 |
| `tcp_limit_output_bytes` | 4194304 | TSQ 限额上限(字节) |
| `tcp_min_tso_segs` / `tcp_tso_rtt_log` | 2 / 9 | TSO 自动分段(`tcp_tso_autosize()`) |
| `tcp_notsent_lowat` | `UINT_MAX` | 写队列未发数据上限,影响 `tcp_stream_memory_free()` 与 cwnd 验证 |
| `tcp_plb_enabled` / `tcp_plb_rehash_rounds` / `tcp_plb_idle_rehash_rounds` / `tcp_plb_suspend_rto_sec` / `tcp_plb_cong_thresh` | 0 / 12 / 3 / 60 / 32768 | PLB(Protective Load Balancing):开关、触发 rehash 的连续拥塞 round 数、空闲 rehash round 数、RTO 后暂停秒数、拥塞比例阈值(`1 << TCP_PLB_SCALE` / 2);目前仅 DCTCP 内嵌调用 `tcp_plb_*` |

### 5.3 `/proc`、socket 选项与观测

| 入口 | 内容 |
| ---- | ---- |
| `/proc/sys/net/ipv4/tcp_available_congestion_control`、`tcp_allowed_congestion_control` | 算法列表(见上表) |
| `setsockopt(TCP_CONGESTION)` / `getsockopt` | 每连接切换(`net/ipv4/tcp.c:3863`),受 `icsk_ca_dst_locked` 与 `TCP_CONG_NON_RESTRICTED` 约束 |
| `setsockopt(TCP_NOTSENT_LOWAT)`、`SO_MAX_PACING_RATE`、`TCP_USER_TIMEOUT`、`TCP_THIN_LINEAR_TIMEOUTS` | 分别改 `tp->notsent_lowat`、`sk_max_pacing_rate`(并置 `SK_PACING_NEEDED`)、`icsk_user_timeout`、`tp->thin_lto` |
| `ss -i`(`tcp_get_info()`,`net/ipv4/tcp.c:4225`) | `tcpi_snd_cwnd`、`tcpi_snd_ssthresh`、`tcpi_ca_state`、`tcpi_unacked/lost/retrans`、`tcpi_reordering`、`tcpi_pacing_rate/max_pacing_rate`、`tcpi_delivery_rate(_app_limited)`、`tcpi_delivered(_ce)`、`tcpi_min_rtt`、`tcpi_reord_seen`、`tcpi_dsack_dups`、`tcpi_total_rto*`、`tcpi_busy_time/rwnd_limited/sndbuf_limited`、`tcpi_ecn_mode`、`tcpi_received_ce` 等;算法私有信息由 `tcp_diag_get_info()`(`net/ipv4/tcp_diag.c:21`)→ `ops->get_info()` 导出(BBR 为 `bbr:(bw, mrtt, pacing_gain, cwnd_gain)`,DCTCP/Vegas/Westwood/NV/Illinois 各有自己的字段) |
| `/proc/net/snmp`、`/proc/net/netstat` | `Tcp:` 的 `RetransSegs`、`OutSegs`、`CurrEstab` 等;`TcpExt:` 的 `TCPTimeouts`、`TCPLossProbes`、`TCPSackRecovery`、`TCPFullUndo`、`TCPDSACKUndo`、`TCPSpuriousRTOs`、`TCPRetransFail`、`TCPRenoFailures`、`TCPMTUPFail/Success`、`TCPDelivered(_CE)`、`TCPHystartTrain/DelayDetect`、`TCPTimeoutRehash` 等(含义见 `Documentation/networking/snmp_counter.rst`) |
| 模块参数 | `tcp_cubic`:`fast_convergence`、`beta`、`bic_scale`、`tcp_friendliness`、`hystart`、`hystart_detect`、`hystart_low_window`、`hystart_ack_delta_us`(`net/ipv4/tcp_cubic.c:49` 起) |

## 6. 与其他模块的交互

- **TCP 收发主流程**:[09-net-tcp.md](./09-net-tcp.md) —— `tcp_rcv_established()` 中 `tcp_ack()` 的三个调用点(快路径纯 ACK `net/ipv4/tcp_input.c:6639`、快路径带数据 `:6692`、慢路径 `:6728`)与 `tcp_rcv_state_process()` 的两处(`:6983` SYN-ACK、`:7290` 其他状态);`tcp_data_queue()` 在 `tcp_ack()` 之后处理载荷,本身不调用 `tcp_ack()`。发送侧 `tcp_sendmsg()` → `tcp_push()` → `__tcp_push_pending_frames()` → `tcp_write_xmit()`、`tcp_transmit_skb()` → IP 层。
- **发送闸门在 `tcp_write_xmit()` 中的位置**(与 09 的分工):`tcp_mtu_probe()` → 循环内 `tcp_pacing_check()` → `tcp_cwnd_test()` → `tcp_snd_wnd_test()` → Nagle/`tcp_tso_should_defer()` → `tcp_mss_split_point()` → `tso_fragment()` → `tcp_small_queue_check()` → `tcp_transmit_skb()`;循环后 `tcp_cwnd_validate()`、`tcp_schedule_loss_probe()`。定时器:`tcp_retransmit_timer()` 在 `tcp_write_timer_handler()` 的 `ICSK_TIME_RETRANS` 分支(`net/ipv4/tcp_timer.c:724`)。
- **IP 层**:[06-net-ip.md](./06-net-ip.md) —— `__ip_queue_xmit()` 是 TCP 的出口;PMTU 变化经 `icsk_pmtu_cookie`/`tcp_sync_mss()` 影响每个包的分段,ICMP FRAG_NEEDED 由 `tcp_v4_err()` 记入 `tp->mtu_info`,再由 `tcp_v4_mtu_reduced()` 触发 `tcp_simple_retransmit()`(不减 cwnd 的重传);ECN 依赖 IP 头的 DS 字段(`INET_ECN_xmit()`/`INET_ECN_dontxmit()`)。
- **路由**:[07-net-route.md](./07-net-route.md) —— `RTAX_CC_ALGO`(`tcp_ca_dst_init()`)、`RTAX_INITCWND`(`tcp_init_cwnd()`)、`RTAX_RTO_MIN`(`tcp_rto_min()`)、`RTAX_FEATURE_ECN`(`tcp_ecn_send_syn()`);`__sk_dst_reset()`/`__dst_negative_advice()` 在 RTO 中被调用。
- **qdisc / pacing**:[12-net-sched.md](./12-net-sched.md) —— sch_fq 把 `sk_pacing_status` 置为 `SK_PACING_FQ` 后接管 pacing;TSQ 通过 `sk_wmem_alloc` 感知 qdisc/驱动队列长度;`NET_XMIT_CN` 触发 CWR。
- **整体定位与收包路径**:[00-net-overview.md](./00-net-overview.md)、[03-net-tx-rx.md](./03-net-tx-rx.md);UDP 不涉及本篇机制,见 [11-net-udp.md](./11-net-udp.md)。
- **netfilter / BPF**:[13-net-netfilter.md](./13-net-netfilter.md) 只在 ACK 入口之前起作用,不改变拥塞控制逻辑;[14-net-xdp.md](./14-net-xdp.md) 涉及 BPF 验证器对 `tcp_congestion_ops` struct_ops 的支持(§3.13)。
- **软中断与进程调度**:ACK 处理在软中断(NAPI → `tcp_v4_rcv`)或 `tcp_release_cb()` 中进行,socket 被用户持锁时 ACK 进入 backlog,见 [../interrupt/08-softirq.md](../interrupt/08-softirq.md);TSQ 回调跑在 `system_bh_wq`,见 [../sync/21-workqueue.md](../sync/21-workqueue.md);`tcp_write_timer()`/`tcp_pace_kick()` 等定时器回调在软中断上下文持 `bh_lock_sock()` 运行;`ksoftirqd` 判定影响 `tcp_wfree()` 的行为,见 [../process/05-sched.md](../process/05-sched.md)。
- **skb**:[01-net-skbuff.md](./01-net-skbuff.md) —— `skb->cb` 中的 `tcp_skb_cb`、`skb_split()`/`tcp_fragment()`、`skb->tstamp`(EDT 发送时间)与 `tcp_tsorted_anchor`。
- **tcp_metrics(简述)**:`tcp_init_metrics()` 恢复 `snd_ssthresh`/`reordering`/`snd_cwnd_clamp` 与 RTT,`tcp_ca_get_key_by_name()`/`tcp_ca_get_name_by_key()`(`net/ipv4/tcp_cong.c:181`/`:199`)供 metrics 按名或 key 存取算法。**tcp_plb(简述)**:`net/ipv4/tcp_plb.c` 提供按连续拥塞 round 数与 RTO 触发 ECMP rehash 的通用状态机,由 DCTCP 调用。

## 7. 参考资料

- `Documentation/networking/ip-sysctl.rst` —— 上表全部 sysctl 的权威说明(含 `tcp_ecn` 各值、`tcp_recovery` 位含义)
- `Documentation/networking/snmp_counter.rst` —— `TcpExt:` 中 undo/RTO/TLP/MTU 探测各计数器的增长点
- `Documentation/networking/dctcp.rst` —— DCTCP 的 α 更新与 sysctl
- `Documentation/networking/tcp-thin.rst` —— 细流线性超时
- `Documentation/networking/proc_net_tcp.rst` —— `/proc/net/tcp` 字段
- `Documentation/networking/segmentation-offloads.rst` —— TSO/GSO 与 `tcp_tso_segs()`/`tso_fragment()` 的背景
- `Documentation/networking/net_cachelines/tcp_sock.rst` —— `struct tcp_sock` 缓存行布局(解释 `tcp_sock_read_txrx`/`write_tx` 分组)
- `Documentation/bpf/libbpf/program_types.rst` —— `struct_ops` 程序类型(`tcp_congestion_ops`)
- 源码注释:`net/ipv4/tcp_input.c:2627` 起的状态机总注释、`net/ipv4/tcp_bbr.c` 文件头的状态图、`net/ipv4/tcp_recovery.c:36` 起的 RACK 说明
- 相关文档:
  - [09-net-tcp.md](./09-net-tcp.md) —— ACK 的上游与 `tcp_write_xmit()` 的完整流程
  - [06-net-ip.md](./06-net-ip.md) —— PMTU、ECN 位、`ip_queue_xmit`
  - [07-net-route.md](./07-net-route.md) —— `RTAX_*` 路由度量
  - [12-net-sched.md](./12-net-sched.md) —— sch_fq 与 pacing
  - [14-net-xdp.md](./14-net-xdp.md) —— BPF struct_ops 与验证器
  - [00-net-overview.md](./00-net-overview.md) —— 整体架构
