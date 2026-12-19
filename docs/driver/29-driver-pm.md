# 29 设备电源管理

> **对应源码**:`drivers/base/power/main.c`、`drivers/base/power/runtime.c`、`drivers/base/power/wakeup.c`、`drivers/base/power/qos.c`、`drivers/base/power/sysfs.c`、`drivers/base/power/generic_ops.c`、`drivers/base/power/clock_ops.c`、`drivers/base/power/wakeirq.c`、`include/linux/pm.h`、`include/linux/pm_runtime.h`、`include/linux/pm_wakeup.h`、`include/linux/pm_domain.h`、`kernel/power/suspend.c`、`kernel/power/hibernate.c`
> **内核版本**:v7.3.9

## 1. 概述

设备电源管理(Device PM)解决两个层面的问题:

| 层面 | 触发者 | 粒度 | 目的 |
| ---- | ------ | ---- | ---- |
| **系统睡眠**(system sleep) | 用户态写 `/sys/power/state`,或 `mem`/`freeze`/`standby`、休眠到磁盘 | 整机 | 进入 S3/S4 等低功耗状态;所有设备依次经历 prepare → suspend → suspend_late → suspend_noirq,唤醒时逆序 |
| **运行时 PM**(runtime PM) | 驱动自身在访问设备前后调用 `pm_runtime_get()/put()` | 单个设备 | 设备空闲时进入 D0 以下的低功耗状态(关时钟、断电、放到 retention),需要时再恢复,对用户透明 |

驱动核心为两者提供统一的**回调分派**:`struct dev_pm_ops` 描述驱动的能力,PM 核心按 **电源域 → 设备类型 → 类 → 总线 → 驱动** 的优先级选择回调(`device_suspend()`,`drivers/base/power/main.c:1940`);同一套 `dev_pm_ops` 既被系统睡眠调用,也被运行时 PM 调用(不同回调)。

此外还有两个支撑机制:**唤醒源**(wakeup source)记录"系统能被谁唤醒、是否有事件在处理",在睡眠前检查 `pm_wakeup_pending()` 防止丢失事件;**PM QoS** 让驱动/用户态约束设备的唤醒延迟,阻止过于激进的运行时挂起。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct dev_pm_ops` | 驱动的 PM 回调表 | `include/linux/pm.h:288` |
| `struct dev_pm_info` | 每设备 PM 状态,嵌在 `struct device` 的 `power` 字段 | `include/linux/pm.h:666` |
| `struct dev_pm_domain` | 电源域:一组设备的共享电源 | `include/linux/pm.h:751` |
| `struct generic_pm_domain` | `genpd` 框架的电源域实现 | `include/linux/pm_domain.h:195` |
| `struct wakeup_source` | 一个唤醒源(可以是设备,也可以是无设备的逻辑源) | `include/linux/pm_wakeup.h` |
| `struct wake_irq` | 专用于唤醒的中断 | `include/linux/pm_wakeup.h` |
| `enum rpm_status` / `enum rpm_request` | 运行时 PM 状态 / 挂起请求 | `include/linux/pm.h:599`、`:623` |
| `dpm_list` 等 | 全局设备链表 | `drivers/base/power/main.c` |
| `pm_wq` | 运行时 PM 的工作队列 | `drivers/base/power/runtime.c` |

### 2.1 `struct dev_pm_ops`

`include/linux/pm.h:288`(节选)

```c
struct dev_pm_ops {
	int (*prepare)(struct device *dev);		/* 系统睡眠:最早,可失败 */
	void (*complete)(struct device *dev);		/* 恢复:最晚 */

	/* 系统睡眠,三个阶段 × 三种场景(suspend/freeze/poweroff, resume/thaw/restore) */
	int (*suspend)(struct device *dev);
	int (*resume)(struct device *dev);
	int (*freeze)(struct device *dev);
	int (*thaw)(struct device *dev);
	int (*poweroff)(struct device *dev);
	int (*restore)(struct device *dev);
	int (*suspend_late)(struct device *dev);
	int (*resume_early)(struct device *dev);
	int (*freeze_late)(struct device *dev);
	int (*thaw_early)(struct device *dev);
	int (*poweroff_late)(struct device *dev);
	int (*restore_early)(struct device *dev);
	int (*suspend_noirq)(struct device *dev);
	int (*resume_noirq)(struct device *dev);
	int (*freeze_noirq)(struct device *dev);
	int (*thaw_noirq)(struct device *dev);
	int (*poweroff_noirq)(struct device *dev);
	int (*restore_noirq)(struct device *dev);

	/* 运行时 PM */
	int (*runtime_suspend)(struct device *dev);
	int (*runtime_resume)(struct device *dev);
	int (*runtime_idle)(struct device *dev);
};
```

便捷宏(`include/linux/pm.h:314-368`):

| 宏 | 填充的字段 |
| -- | ---------- |
| `SYSTEM_SLEEP_PM_OPS(suspend_fn, resume_fn)` | `suspend`/`resume`/`freeze`/`thaw`/`poweroff`/`restore`(同一对函数用于三种场景) |
| `SET_SYSTEM_SLEEP_PM_OPS(suspend_fn, resume_fn)` | 仅 `suspend`/`resume`(legacy,`CONFIG_SUSPEND`/`CONFIG_HIBERNATION` 依赖) |
| `SET_RUNTIME_PM_OPS(suspend_fn, resume_fn, idle_fn)` | 三个 runtime 回调 |
| `RUNTIME_PM_OPS(...)` + `NO_USER_SYSTEM_SLEEP_PM_OPS` | runtime + 显式声明"没有系统睡眠回调" |
| `pm_ptr(&ops)` | `CONFIG_PM=n` 时展开为 `NULL`,避免代码被引用 |

### 2.2 `struct dev_pm_info`:每设备的 PM 状态

`include/linux/pm.h:666`(节选)

```c
struct dev_pm_info {
	pm_message_t		power_state;		/* 当前系统睡眠状态 */
	bool			can_wakeup:1;		/* 能否唤醒系统 */
	bool			async_suspend:1;	/* 系统睡眠时允许异步 */
	bool			in_dpm_list:1;		/* 在 dpm_list 中 */
	bool			is_prepared:1;		/* prepare 已成功 */
	bool			is_suspended:1;
	bool			is_noirq_suspended:1;
	bool			is_late_suspended:1;
	bool			no_pm:1;			/* 跳过系统睡眠回调 */
	bool			direct_complete:1;	/* 已 runtime suspended,可跳过系统睡眠回调 */
	u32			driver_flags;		/* DPM_FLAG_* */
	spinlock_t		lock;			/* 保护 runtime 字段 */
#ifdef CONFIG_PM_SLEEP
	struct list_head	entry;			/* dpm_list 链表节点 */
	struct completion	completion;		/* 异步 suspend/resume 同步 */
	struct wakeup_source	*wakeup;		/* 该设备的唤醒源 */
	bool			work_in_progress:1;
	bool			wakeup_path:1;		/* 处于唤醒路径 */
	bool			syscore:1;			/* syscore 设备:在 noirq 阶段之后才处理 */
	bool			no_pm_callbacks:1;
	bool			smart_suspend:1;
	bool			must_resume:1;
	bool			may_skip_resume:1;
	/* ... */
#endif
#ifdef CONFIG_PM
	struct hrtimer		suspend_timer;	/* autosuspend 定时器 */
	u64			timer_expires;
	struct work_struct	work;			/* pm_runtime_work 的载体 */
	wait_queue_head_t	wait_queue;
	struct wake_irq		*wakeirq;
	atomic_t		usage_count;	/* 驱动/核心持有的"使用计数",>0 时不挂起 */
	atomic_t		child_count;	/* 活跃子设备数 */
	unsigned int		disable_depth:3;	/* >0 时 runtime PM 被禁用 */
	bool			idle_notification:1;
	bool			request_pending:1;
	bool			deferred_resume:1;
	bool			needs_force_resume:1;
	bool			runtime_auto:1;	/* 允许 autosuspend */
	bool			ignore_children:1;
	bool			no_callbacks:1;
	bool			irq_safe:1;		/* 回调可在原子上下文运行 */
	bool			use_autosuspend:1;
	bool			timer_autosuspends:1;
	bool			memalloc_noio:1;
	unsigned int		links_count;
	enum rpm_request	request;			/* 挂起的请求 */
	enum rpm_status		runtime_status;		/* RPM_ACTIVE/RESUMING/SUSPENDING/SUSPENDED */
	enum rpm_status		last_status;
	int			runtime_error;
	int			autosuspend_delay;	/* 毫秒 */
	u64			last_busy;
	u64			active_time;
	u64			suspended_time;
	/* ... */
#endif
};
```

**`usage_count` 与 `child_count` 是运行时 PM 的核心计数器**:设备只有当 `usage_count == 0 && child_count == 0` 且没有待处理请求时才允许挂起(`rpm_check_suspend_allowed()`,`runtime.c:271`)。

### 2.3 `struct dev_pm_domain` 与 `struct generic_pm_domain`

`include/linux/pm.h:751`

```c
struct dev_pm_domain {
	struct dev_pm_ops	ops;		/* 域级回调,优先级最高 */
	int (*start)(struct device *dev);
	void (*detach)(struct device *dev, bool power_off);
	int (*activate)(struct device *dev);	/* probe 前调用 */
	void (*sync)(struct device *dev);
	void (*dismiss)(struct device *dev);
	int (*set_performance_state)(struct device *dev, unsigned int state);
};
```

`dev->pm_domain` 在 `platform_probe()` 中由 `dev_pm_domain_attach()` 设置(SoC 厂商的 genpd 框架负责创建 `generic_pm_domain` 并把设备加进去)。PM 核心调用回调时**先问 pm_domain**,所以域可以在驱动回调之外统一做上电/断电。

## 3. 核心流程

### 3.1 系统睡眠:四个阶段 × 正反两个方向

```mermaid
flowchart LR
    U["用户态:echo mem > /sys/power/state"]
    KS["kernel/power/suspend.c:enter_state()"]
    P["dpm_prepare()<br/>main.c:2284<br/>(冻结进程之后)"]
    S["dpm_suspend()<br/>main.c:2082"]
    SL["dpm_suspend_late()<br/>main.c:1793"]
    SN["dpm_suspend_noirq()<br/>main.c:1662"]
    OFF["关闭非引导 CPU、平台进入 S3"]
    RN["dpm_resume_noirq()<br/>main.c:951"]
    RE["dpm_resume_early()<br/>main.c:1047"]
    R["dpm_resume()<br/>main.c:1226"]
    C["dpm_complete()<br/>main.c:1329"]
    U --> KS --> P --> S --> SL --> SN --> OFF --> RN --> RE --> R --> C
```

| 阶段 | 阶段 | 回调 | 上下文 / 允许的操作 |
| ---- | ---- | ---- | ------------------- |
| prepare | suspend 前 | `.prepare` | 可睡眠;可失败(设备忙)并中止整个挂起 |
| suspend | 设备可见 | `.suspend` | 可睡眠;保存上下文、关时钟 |
| suspend_late | 大部分设备已挂起 | `.suspend_late` | 可睡眠;依赖的其他设备已不可用 |
| suspend_noirq | 已禁用 IRQ | `.suspend_noirq` | **不可睡眠、不可同步**;最后一步硬件操作 |
| — | 平台进入低功耗状态 | — | 唤醒事件发生后从 noirq 恢复点继续 |
| resume_noirq | 禁 IRQ | `.resume_noirq` | 恢复最基本的寄存器 |
| resume_early | 可睡眠但其他设备可能未就绪 | `.resume_early` | |
| resume | 全部设备可用 | `.resume` | 完整恢复 |
| complete | 最后 | `.complete` | 解除 prepare 的限制 |

休眠到磁盘(`hibernate`)用同一组回调的 `freeze/thaw/poweroff/restore` 变体,语义是"保存快照前停设备 / 快照后恢复 / 关机前停设备 / 从快照恢复"。

**遍历顺序**:`dpm_suspend()` 按 `dpm_prepared_list` **逆序**(后注册的先挂起),`dpm_resume()` 按正序 —— 保证 consumer 先于 supplier 挂起、后于 supplier 恢复。延迟探测的设备被 `device_pm_move_to_tail()` 移到链表尾部以维持这个不变量。

**异步**:若 `power.async_suspend` 为真(通过 `/sys/.../power/async` 或 `power.async` 默认),设备由 `async_schedule()` 在线程池里处理,`dpm_suspend()` 只等待子设备(`dpm_wait_for_subordinate()`)和有设备链接关系的设备。

### 3.2 `device_suspend()`:回调选择与 direct_complete 优化

`drivers/base/power/main.c:1940`(节选)

```c
static void device_suspend(struct device *dev, pm_message_t state, bool async)
{
	pm_callback_t callback = NULL;
	const char *info = NULL;
	int error = 0;
	DECLARE_DPM_WATCHDOG_ON_STACK(wd);

	dpm_wait_for_subordinate(dev, async);		/* 等 consumer 完成 */

	if (READ_ONCE(async_error))
		goto Complete;

	pm_runtime_barrier(dev);			/* 等待运行时 PM 操作完成 */

	if (pm_wakeup_pending()) {			/* 有唤醒事件在处理 → 放弃本次挂起 */
		dev->power.direct_complete = false;
		WRITE_ONCE(async_error, -EBUSY);
		goto Complete;
	}

	if (dev->power.syscore)
		goto Complete;

	if (device_may_wakeup(dev) || device_wakeup_path(dev))
		dev->power.direct_complete = false;

	if (dev->power.direct_complete) {		/* 已经 runtime suspended:跳过 */
		if (pm_runtime_status_suspended(dev)) {
			pm_runtime_disable(dev);
			if (pm_runtime_status_suspended(dev)) {
				pm_dev_dbg(dev, state, "direct-complete ");
				dev->power.is_suspended = true;
				goto Complete;
			}
			pm_runtime_enable(dev);
		}
		dev->power.direct_complete = false;
	}

	dev->power.may_skip_resume = true;
	dev->power.must_resume = !dev_pm_test_driver_flags(dev, DPM_FLAG_MAY_SKIP_RESUME);

	dpm_watchdog_set(&wd, dev);
	device_lock(dev);

	if (dev->pm_domain) {				/* 1. 电源域 */
		info = "power domain ";
		callback = pm_op(&dev->pm_domain->ops, state);
		goto Run;
	}

	if (dev->type && dev->type->pm) {		/* 2. 设备类型 */
		info = "type ";
		callback = pm_op(dev->type->pm, state);
		goto Run;
	}

	if (dev->class && dev->class->pm) {		/* 3. 类 */
		info = "class ";
		callback = pm_op(dev->class->pm, state);
		goto Run;
	}

	if (dev->bus) {					/* 4. 总线 */
		if (dev->bus->pm) {
			info = "bus ";
			callback = pm_op(dev->bus->pm, state);
		} else if (dev->bus->suspend) {		/* legacy 回调 */
			error = legacy_suspend(dev, state, dev->bus->suspend, "legacy bus ");
			goto End;
		}
	}

 Run:
	if (!callback && dev->driver && dev->driver->pm) {	/* 5. 驱动 */
		info = "driver ";
		callback = pm_op(dev->driver->pm, state);
	}

	error = dpm_run_callback(callback, dev, state, info);

 End:
	if (!error) {
		dev->power.is_suspended = true;
		if (device_may_wakeup(dev))
			dev->power.wakeup_path = true;
		dpm_propagate_wakeup_to_parent(dev);
		dpm_clear_superiors_direct_complete(dev);
	}

	device_unlock(dev);
	dpm_watchdog_clear(&wd);
	/* ... 错误处理与 complete_all() ... */
}
```

**`direct_complete`**:如果设备在系统挂起前**已经处于运行时挂起状态**且驱动声明了 `DPM_FLAG_NO_DIRECT_COMPLETE` 之外的许可(`device_prepare_smart_suspend()`),PM 核心直接认为它"已挂起",不调用任何系统睡眠回调 —— 这是最常见的优化,很多设备平时就处于 runtime suspended。

**`pm_op()`**(`:369`)根据 `state.event`(`PM_EVENT_SUSPEND/FREEZE/POWEROFF`)选择 `suspend`/`freeze`/`poweroff`;`pm_late_early_op()`、`pm_noirq_op()` 同理。

### 3.3 `dpm_prepare()`:挂起前的全局准备

`drivers/base/power/main.c:2284`。先 `wait_for_device_probe()` 等所有 probe 完成,然后 `device_block_probing()` 阻止新探测(见 [24-driver-bind.md](./24-driver-bind.md)),再对每个设备调用 `.prepare`(可失败,失败则整个挂起中止并 `dpm_complete()`)。这是挂起流程中**唯一允许失败并干净回滚**的阶段。

### 3.4 运行时 PM:计数器与状态机

```mermaid
stateDiagram-v2
    [*] --> RPM_SUSPENDED: device_initialize() → pm_runtime_init(), 初始 RPM_SUSPENDED 且 disable_depth=1
    RPM_SUSPENDED --> RPM_ACTIVE: probe 中 pm_runtime_set_active()
    RPM_ACTIVE --> RPM_SUSPENDING: rpm_suspend():usage==0 && child==0
    RPM_SUSPENDING --> RPM_SUSPENDED: runtime_suspend() 返回 0
    RPM_SUSPENDING --> RPM_ACTIVE: runtime_suspend() 失败
    RPM_SUSPENDED --> RPM_RESUMING: rpm_resume():pm_runtime_get()
    RPM_RESUMING --> RPM_ACTIVE: runtime_resume() 返回 0
    RPM_RESUMING --> RPM_SUSPENDED: runtime_resume() 失败
```

`runtime_status` 之外还有两个门槛:`disable_depth > 0` 时任何 get/put 都不触发状态转换(仅调整计数);设备链接的 supplier 未就绪时 `pm_runtime_block_if_disabled()` 用 `last_status = RPM_BLOCKED` 记录,`pm_runtime_enable()` 时若仍被阻塞则 `WARN`。`enum rpm_status` 中的 `RPM_BLOCKED` 只出现在 `last_status`,不是 `runtime_status` 的取值。

驱动常用的 API(`include/linux/pm_runtime.h`):

| API | 计数 | 同步性 | 典型用途 |
| --- | ---- | ------ | -------- |
| `pm_runtime_get(dev)`(`:492`) | `usage_count++` | 异步(`RPM_ASYNC`)排队 resume | 访问设备前"预约" |
| `pm_runtime_get_sync(dev)`(`:511`) | `usage_count++` | 同步 | 访问寄存器前(失败时计数不回退,推荐用 `pm_runtime_resume_and_get()`) |
| `pm_runtime_resume_and_get(dev)`(`:537`) | 成功才 `++` | 同步 | 推荐:失败时不留多余计数 |
| `pm_runtime_put(dev)`(`:549`) | `usage_count--`,为 0 时排队 idle | 异步 | 访问结束 |
| `pm_runtime_put_sync(dev)`(`:677`) | 同上 | 同步(idle 回调 + 可能 suspend) | 需要立即低功耗 |
| `pm_runtime_put_sync_suspend(dev)`(`:705`) | `--`,为 0 时同步 suspend | 同步 | |
| `pm_runtime_put_autosuspend(dev)`(`:599`) | `--`,为 0 时启动 autosuspend 定时器 | 延迟 | 空闲一段时间后再挂起 |
| `pm_runtime_mark_last_busy(dev)`(`:233`) | — | — | 更新 `last_busy` 时间戳,autosuspend 以此计时 |
| `pm_runtime_get_noresume()` / `pm_runtime_put_noidle()` | `++`/`--` 不触发 resume/idle | — | 探测期间防止挂起 |
| `pm_runtime_set_active(dev)`(`:752`) | — | — | probe 时声明"设备已上电" |
| `pm_runtime_enable(dev)` / `pm_runtime_disable(dev)` | `disable_depth--`/`++` | — | `device_initialize()` 后默认 disabled(`disable_depth=1`),驱动 probe 末尾必须 enable |
| `pm_runtime_irq_safe(dev)` | — | — | 回调可在原子上下文运行(parent 必须保持活跃) |
| `pm_runtime_use_autosuspend(dev)` + `pm_runtime_set_autosuspend_delay(dev, ms)` | — | — | 启用 autosuspend |
| `pm_runtime_barrier(dev)` | — | 同步 | 系统睡眠前等待运行时操作完成 |
| `pm_runtime_force_suspend/resume()`(`runtime.c:2020`、`:2082`) | — | 同步 | 让 genpd 在自己的 suspend 中复用驱动的 runtime 回调 |

### 3.5 `rpm_suspend()` 与 `rpm_resume()` 的要点

`drivers/base/power/runtime.c:587`、`:790`:

- **挂起条件**:`rpm_check_suspend_allowed()`(`:271`)要求 `disable_depth == 0`、`usage_count == 0`、`child_count == 0`(除非 `ignore_children`)、`runtime_status == RPM_ACTIVE`、没有更高优先级的挂起请求、没有被 PM QoS 的 resume latency = 0 阻止;
- **父子关系**:挂起成功后 `parent->power.child_count--`,并尝试让 parent 和 supplier 进入 idle(`rpm_idle(parent, RPM_ASYNC)`、`rpm_suspend_suppliers()`);恢复前先 `pm_runtime_get_noresume(parent)` + `rpm_resume(parent, 0)` 保证 parent 活跃,成功后 `parent->child_count++`;
- **并发**:同一设备的 `power.lock` 自旋锁保护;若另一个线程正在 `RPM_SUSPENDING`/`RPM_RESUMING`,同步调用者在 `wait_queue` 上等待,异步调用返回 `-EINPROGRESS`;
- **`deferred_resume`**:suspend 正在进行时来了 resume 请求,异步路径置 `deferred_resume = true`,suspend 完成后立刻 resume,并向上返回 `-EAGAIN`;
- **autosuspend**:`RPM_AUTO` 标志下,若 `last_busy + autosuspend_delay` 还没到,启动 hrtimer 而不是立即挂起;`pm_suspend_timer_fn()` 到期后再排队 `RPM_REQ_AUTOSUSPEND`;
- **`irq_safe`**:允许在原子上下文调用 get/put(用自旋锁而非 mutex,等待用 `cpu_relax()` 轮询),代价是 parent 必须始终活跃;
- **错误**:`runtime_suspend()` 返回 `-EBUSY`/`-EAGAIN` 视为暂时性失败,不记录 `runtime_error`;其他错误记录后 `rpm_resume()` 会返回 `-EINVAL` 直到 `pm_runtime_set_active()` 清除。

### 3.6 唤醒源与 wakeup

| 概念 | 说明 |
| ---- | ---- |
| **能否唤醒** | `device_init_wakeup(dev, true)`(`include/linux/pm_wakeup.h:234`)= `device_set_wakeup_capable()` + `device_wakeup_enable()`:创建 `wakeup_source` 挂到 `dev->power.wakeup`,并登记到全局 `wakeup_sources` 链表;`/sys/.../power/wakeup` 可读写 |
| **事件通知** | `pm_wakeup_event(dev, msec)`(`:213`)= `pm_wakeup_dev_event()`:调用 `__pm_stay_awake(ws)`(`wakeup.c:598`)→ `wakeup_source_activate()`,增加 `combined_event_count`,并在超时后自动 deactivate;中断上下文可用 |
| **阻止挂起** | `pm_stay_awake(dev)`(`wakeup.c:626`)显式保持唤醒直到 `pm_relax(dev)`(`:735`);`/sys/power/wakeup_count` + `pm_wakeup_pending()`(`:871`)让用户态在写 `state` 前确认没有事件在处理,否则挂起返回 `-EBUSY` |
| **专用唤醒中断** | `dev_pm_set_dedicated_wake_irq(dev, irq)`(`wakeirq.c`):设备 runtime suspended 时只使能这条中断,`device_wakeup_arm_wake_irqs()` 在 `suspend_noirq` 后统一 arm |
| **唤醒路径标记** | `dev->power.wakeup_path` 在 resume 时若设备是唤醒者置位,供 `dpm_propagate_wakeup_to_parent()` 向上传播,用于智能唤醒策略 |
| **PM QoS** | `dev_pm_qos_add_request()`/`dev_pm_qos_expose_resume_latency()`:约束 `power/pm_qos_resume_latency_us`,为 0 时设备不能 runtime suspend;`no_power_off`、`latency_tolerance` 类似 |

### 3.7 sysfs 接口

`dpm_sysfs_add()`(`drivers/base/power/sysfs.c:691`)在 `device_add()` 中被调用,创建 `/sys/devices/.../power/` 目录:

| 文件 | 含义 |
| ---- | ---- |
| `control` | `on`/`auto`:是否允许 runtime PM(`control_store()`,`sysfs.c:107`) |
| `runtime_status` | `active`/`suspended`/`resuming`/`suspending`(`:149`) |
| `runtime_usage` / `runtime_active_kids` / `runtime_enabled` | 计数器与使能状态 |
| `runtime_active_time` / `runtime_suspended_time` | 累计时间 |
| `autosuspend_delay_ms` | autosuspend 延迟(`:191`) |
| `async` | 系统睡眠时是否异步(`:596`) |
| `wakeup` | 能否唤醒系统(`:331`) |
| `wakeup_count`、`wakeup_active_count`、`wakeup_active`、`wakeup_total_time_ms`、`wakeup_max_time_ms`、`wakeup_last_time_ms`、`wakeup_abort_count`、`wakeup_expire_count`、`wakeup_prevent_sleep_time_ms` | 唤醒统计(仅 `device_can_wakeup()` 的设备) |
| `pm_qos_resume_latency_us`、`pm_qos_latency_tolerance_us`、`pm_qos_no_power_off` | QoS 约束 |

只有驱动提供了对应回调的属性组才会被创建(`sysfs_merge_group()` 按是否存在回调合并),所以不同设备的 `power/` 目录内容不同。

## 4. 关键代码走读

### 4.1 `dpm_suspend()`:逆序遍历与异步

`drivers/base/power/main.c:2082`(节选)

```c
int dpm_suspend(pm_message_t state)
{
	ktime_t starttime = ktime_get();
	struct device *dev;
	int error;

	might_sleep();

	devfreq_suspend();
	cpufreq_suspend();

	pm_transition = state;
	async_error = 0;

	mutex_lock(&dpm_list_mtx);

	/*
	 * Start processing "async" leaf devices upfront so they don't need to
	 * wait for the "sync" devices they don't depend on.
	 */
	list_for_each_entry_reverse(dev, &dpm_prepared_list, power.entry) {
		dpm_clear_async_state(dev);
		if (dpm_leaf_device(dev))			/* 没有子设备 → 可以先开始 */
			dpm_async_with_cleanup(dev, async_suspend);
	}

	while (!list_empty(&dpm_prepared_list)) {
		dev = to_device(dpm_prepared_list.prev);	/* 逆序:最后注册的先挂起 */

		list_move(&dev->power.entry, &dpm_suspended_list);

		if (dpm_async_fn(dev, async_suspend))		/* 异步:排队后继续 */
			continue;

		get_device(dev);
		mutex_unlock(&dpm_list_mtx);			/* 调回调时不持 dpm_list_mtx */

		device_suspend(dev, state, false);		/* 同步 */

		put_device(dev);
		mutex_lock(&dpm_list_mtx);

		if (READ_ONCE(async_error)) {			/* 有设备失败:把剩余设备全部移到 suspended 以便正确恢复 */
			dpm_async_suspend_complete_all(&dpm_prepared_list);
			list_splice_init(&dpm_prepared_list, &dpm_suspended_list);
			break;
		}
	}

	mutex_unlock(&dpm_list_mtx);

	async_synchronize_full();				/* 等所有异步 suspend 完成 */

	error = READ_ONCE(async_error);
	if (error)
		dpm_save_failed_step(SUSPEND_SUSPEND);

	dpm_show_time(starttime, state, error, NULL);
	return error;
}
```

### 4.2 `pm_op()` 与 `dpm_run_callback()`

`drivers/base/power/main.c:369`、`:500`(节选)

```c
static pm_callback_t pm_op(const struct dev_pm_ops *ops, pm_message_t state)
{
	switch (state.event) {
#ifdef CONFIG_SUSPEND
	case PM_EVENT_SUSPEND:
		return ops->suspend;
	case PM_EVENT_RESUME:
		return ops->resume;
#endif
#ifdef CONFIG_HIBERNATION
	case PM_EVENT_FREEZE:
	case PM_EVENT_QUIESCE:
		return ops->freeze;
	case PM_EVENT_HIBERNATE:
		return ops->poweroff;
	case PM_EVENT_THAW:
	case PM_EVENT_RECOVER:
		return ops->thaw;
	case PM_EVENT_RESTORE:
		return ops->restore;
#endif
	default:
		return NULL;
	}
}

static int dpm_run_callback(pm_callback_t cb, struct device *dev,
			    pm_message_t state, const char *info)
{
	ktime_t calltime;
	int error;

	if (!cb)
		return 0;

	calltime = initcall_debug_start(dev, cb);

	pm_dev_dbg(dev, state, info);
	error = cb(dev);					/* 调用回调 */
	suspend_test_result(LATE_SUSPEND, error);	/* test_power_level 注入点 */

	initcall_debug_report(dev, calltime, cb);
	trace_device_pm_report_time(dev, info, NULL, error,
				    ktime_us_delta(ktime_get(), calltime), state.event);

	return error;
}
```

### 4.3 `__pm_runtime_resume()` / `__pm_runtime_suspend()` / `__pm_runtime_idle()`

`drivers/base/power/runtime.c:1195`、`:1159`、`:1121`(节选,见第 3.4 节 API 表)

```c
int __pm_runtime_resume(struct device *dev, int rpmflags)
{
	unsigned long flags;
	int retval;

	might_sleep_if(!(rpmflags & RPM_ASYNC) && !dev->power.irq_safe &&
			dev->power.runtime_status != RPM_ACTIVE);

	if (rpmflags & RPM_GET_PUT)
		atomic_inc(&dev->power.usage_count);	/* 先加计数 */

	spin_lock_irqsave(&dev->power.lock, flags);
	retval = rpm_resume(dev, rpmflags);		/* 状态机 */
	spin_unlock_irqrestore(&dev->power.lock, flags);

	return retval;
}

int __pm_runtime_idle(struct device *dev, int rpmflags)
{
	if (rpmflags & RPM_GET_PUT) {
		retval = rpm_drop_usage_count(dev);	/* 先减计数,下溢则警告并回退 */
		if (retval < 0)
			return retval;
		else if (retval > 0)			/* 还有其他使用者:不 idle */
			return 0;
	}
	spin_lock_irqsave(&dev->power.lock, flags);
	retval = rpm_idle(dev, rpmflags);		/* 有 runtime_idle 回调则调用,然后 rpm_suspend(RPM_AUTO) */
	spin_unlock_irqrestore(&dev->power.lock, flags);
	return retval;
}
```

**`pm_runtime_get_sync()` 的陷阱**:即使 resume 失败,`usage_count` 已经 `++` 且不回退(文档明确写了 "remains incremented in all cases"),调用方若直接 `return err;` 会留下一个永不清零的计数,设备再也挂不下去;`pm_runtime_resume_and_get()` 在失败时 `pm_runtime_put_noidle()` 回退,应优先使用。

### 4.4 `rpm_idle()`:idle 回调与自动挂起

`drivers/base/power/runtime.c:492`。若驱动提供 `runtime_idle`,在锁外调用它(回调通常 `pm_runtime_autosuspend()` 或返回 `-EBUSY` 阻止挂起);无论回调结果如何,最后 `return retval ? retval : rpm_suspend(dev, rpmflags | RPM_AUTO)` —— 即 idle 回调**不能**直接挂起设备,只能通过 autosuspend 延迟或阻止。

### 4.5 `pm_runtime_work()`:异步请求的处理

`drivers/base/power/runtime.c:987`。在 `pm_wq` 中执行,根据 `dev->power.request` 分发到 `rpm_idle`/`rpm_suspend`/`rpm_resume`(都带 `RPM_NOWAIT`,不等待其他线程)。

### 4.6 `wakeup_source_activate()` / `pm_wakeup_pending()`

`drivers/base/power/wakeup.c:554`、`:871`(节选)

```c
static void wakeup_source_activate(struct wakeup_source *ws)
{
	if (WARN_ONCE(wakeup_source_not_usable(ws), "unusable wakeup source\n"))
		return;

	ws->active = true;
	ws->active_count++;
	ws->last_time = ktime_get();
	if (ws->autosleep_enabled)
		ws->start_prevent_time = ws->last_time;

	/* Increment the counter of events in progress. */
	cec = atomic_inc_return(&combined_event_count);
	trace_wakeup_source_activate(ws->name, cec);
}

bool pm_wakeup_pending(void)
{
	bool ret = false;

	raw_spin_lock_irqsave(&events_lock, flags);
	if (events_check_enabled) {
		unsigned int cnt, inpr;

		split_counters(&cnt, &inpr);
		ret = (cnt != saved_count || inpr > 0);	/* 计数变化或有事件在处理 */
		events_check_enabled = !ret;		/* 只检查一次 */
	}
	raw_spin_unlock_irqrestore(&events_lock, flags);

	if (ret) {
		pm_pr_dbg("Wakeup pending, aborting suspend\n");
		pm_print_active_wakeup_sources();
	}

	return ret || atomic_read(&pm_abort_suspend) > 0;
}
```

用户态写 `/sys/power/wakeup_count` 时 `pm_save_wakeup_count()`(`:996`)记录 `saved_count` 并开启 `events_check_enabled`;之后 `device_suspend()` 每处理一个设备都调用 `pm_wakeup_pending()`,一旦发现计数变化就中止挂起(`-EBUSY`)。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_PM` | 运行时 PM 总开关 | `dev_pm_info` 的运行时字段、`drivers/base/power/runtime.c` |
| `CONFIG_PM_SLEEP` | 系统睡眠(S3) | `dev_pm_info` 的睡眠字段、`main.c`、`/sys/.../power/` 大部分属性 |
| `CONFIG_PM_STD_PARTITION` / `CONFIG_SUSPEND` / `CONFIG_HIBERNATION` | 休眠到磁盘 | `kernel/power/hibernate.c` |
| `CONFIG_PM_AUTOSLEEP` | `/sys/power/autosleep` | `kernel/power/autosleep.c` |
| `CONFIG_PM_WAKELOCKS` | Android 风格 wakelock | `kernel/power/wakelock.c` |
| `CONFIG_PM_GENERIC_DOMAINS` | genpd 框架 | `drivers/pmdomain/core.c` |
| `CONFIG_PM_QOS` | PM QoS | `kernel/power/qos.c`、`drivers/base/power/qos.c` |
| `CONFIG_PM_DEBUG` | `/sys/power/pm_print_times`、`pm_test_levels`、`/sys/power/debug_level` | `kernel/power/main.c`、`drivers/base/power/main.c` |
| `CONFIG_PM_CLK` | `pm_clk_*()` 时钟门控辅助 | `drivers/base/power/clock_ops.c` |
| `CONFIG_DEBUG_FS` | `/sys/kernel/debug/wakeup_sources` | `wakeup.c` |
| `pm_print_times` / `pm_debug_messages` | 启动参数/模块参数:打印每设备 PM 回调耗时 | `main.c` |
| `pm_test=<level>` | 启动参数:在指定阶段(`freeze`/`processors`/`platform`/`devices`/`core`)停下来测试 | `kernel/power/main.c`、`suspend_test()` |
| `no_console_suspend` | 挂起时不暂停控制台 | `kernel/power/suspend.c` |
| `/sys/power/state` | `freeze`/`standby`/`mem`/`disk` | `kernel/power/main.c` |
| `/sys/power/pm_test` | 同启动参数 | |
| `/sys/power/wakeup_count` | 读写以检查唤醒事件 | |
| `/sys/power/pm_wakeup_irq` | 最近唤醒系统的 IRQ | `wakeup.c:945` |
| `/sys/kernel/debug/wakeup_sources` | 所有唤醒源的统计 | `wakeup.c:1046` |

## 6. 与其他模块的交互

- **设备模型**:`dev->power`、`dev->pm_domain`、`device_pm_add()`(`main.c:147`)在 `device_add()` 中被调用,见 [23-driver-model.md](./23-driver-model.md)。
- **绑定与探测**:probe 期间对 parent/supplier 做 `pm_runtime_get_sync()`,`device_block_probing()` 被 `dpm_prepare()` 调用,`pm_runtime_reinit()` 在 `device_unbind_cleanup()` 中重置,见 [24-driver-bind.md](./24-driver-bind.md)。
- **platform / ACPI / genpd**:`platform_probe()` 调用 `dev_pm_domain_attach()`;ACPI 设备的 `dev_pm_ops` 执行 `_PS0`/`_PS3`,见 [26-platform.md](./26-platform.md)、[28-acpi-enumeration.md](./28-acpi-enumeration.md)。
- **sysfs**:`/sys/.../power/`、`/sys/power/`,见 [25-sysfs.md](./25-sysfs.md)。
- **工作队列 / 定时器**:`pm_wq`、`suspend_timer`(hrtimer)、`dpm_watchdog`,见 [../sync/21-workqueue.md](../sync/21-workqueue.md)。
- **中断**:`dev_pm_set_dedicated_wake_irq()`、`irq_set_irq_wake()`,见 [../interrupt/07-irq.md](../interrupt/07-irq.md)。
- **进程冻结**:`kernel/power/process.c` 在 `dpm_prepare()` 之前冻结用户态进程(`try_to_freeze_tasks()`),见 [../process/04-process.md](../process/04-process.md)。
- **时间管理**:autosuspend 用 hrtimer;系统睡眠时 `timekeeping_suspend()` 保存时钟。

## 7. 参考资料

- `Documentation/power/runtime_pm.rst` —— 运行时 PM 的权威文档(计数器语义、回调规则、常见错误)
- `Documentation/power/swsusp.rst`、`Documentation/power/s2ram.rst` —— 系统睡眠与休眠
- `Documentation/power/drivers-testing.rst` —— 用 `pm_test` 测试驱动的 PM 回调
- `Documentation/power/suspend-and-interrupts.rst` —— 挂起期间中断的处理
- `Documentation/power/pm_qos_interface.rst` —— PM QoS
- `Documentation/power/energy-model.rst` —— 能耗模型(调度器用)
- `Documentation/driver-api/pm/devices.rst` —— 设备 PM 回调(`suspend/resume/runtime_*`)的语义与规则(**驱动作者必读**)
- `Documentation/driver-api/pm/notifiers.rst` —— PM 通知链(`pm_notifier`)
- `Documentation/driver-api/pm/types.rst` —— 系统睡眠各阶段(`pm_message_t`)
- `include/linux/pm.h`、`pm_runtime.h`、`pm_wakeup.h` —— 全部 PM API 声明与详细注释
- 相关文档:
  - [23-driver-model.md](./23-driver-model.md) —— `struct device` 中的 PM 字段
  - [24-driver-bind.md](./24-driver-bind.md) —— probe 期间的 runtime PM 与 `device_block_probing()`
  - [26-platform.md](./26-platform.md) —— `platform_probe()` 与电源域
