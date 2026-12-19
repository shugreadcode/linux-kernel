# 24 设备绑定与探测

> **对应源码**:`drivers/base/dd.c`、`drivers/base/bus.c`、`drivers/base/devres.c`、`drivers/base/core.c`(`dev_err_probe()`)、`include/linux/device/driver.h`、`include/linux/device.h`
> **内核版本**:v7.3.9

## 1. 概述

设备模型解决了"怎么描述",本篇解决"怎么连起来":一个 `struct device` 和一个 `struct device_driver` 如何配对(match)、配对后如何初始化(probe)、初始化失败或依赖未就绪时怎么办(deferred probe)、如何在启动阶段并行加速(async probe)、probe 中申请的资源如何自动回收(devres)。

配对可以从**任一侧**发起:

- **设备先出现**(热插拔、枚举层注册):`device_add()` → `bus_probe_device()` → `__device_attach()`,遍历总线上所有驱动找匹配的;
- **驱动后出现**(`modprobe`、initcall):`driver_register()` → `bus_add_driver()` → `driver_attach()`,遍历总线上所有设备找匹配的。

两条路径最终都汇聚到 `driver_probe_device()` → `__driver_probe_device()` → `really_probe()`,`really_probe()` 调用驱动自己的 `probe()` 回调。

三个工程上的难点及对应的机制:

| 难点 | 机制 | 入口 |
| ---- | ---- | ---- |
| probe A 需要 B 先 probe,但 B 的驱动可能更晚加载 | **deferred probe**:返回 `-EPROBE_DEFER`,放入队列,有新驱动绑定或超时时重试 | `driver_deferred_probe_add()`(`dd.c:134`) |
| 启动时要 probe 上千个设备,串行太慢 | **async probe**:慢驱动在 `async` 线程池里并行探测 | `driver_allows_async_probing()`(`dd.c:937`) |
| probe 失败/驱动卸载时要逐个释放已申请的资源 | **devres**:`devm_*` 把释放函数登记到设备上,按逆序自动释放 | `devres_release_all()`(`devres.c:558`) |

## 2. 关键数据结构

| 结构/变量 | 含义 | 定义位置 |
| --------- | ---- | -------- |
| `struct device_attach_data` | `__device_attach()` 的遍历上下文:`check_async`、`want_async`、`have_async` | `drivers/base/dd.c:957` |
| `probe_count` / `probe_waitqueue` | 正在进行的 probe 计数,`wait_for_device_probe()` 等待其归零 | `dd.c:559`、`:560` |
| `deferred_probe_pending_list` / `deferred_probe_active_list` | 延迟探测的"待处理"/"本轮重试"两个链表 | `dd.c:56`、`:57` |
| `deferred_probe_mutex` | 保护两个链表与 `deferred_probe_reason` | `dd.c:55` |
| `deferred_trigger_count` | trigger 次数,用于检测 probe 期间是否发生过 trigger 的竞争 | `dd.c:58` |
| `defer_all_probes` | 置位后所有 probe 强制返回 `-EPROBE_DEFER`(用于挂起前阻止新探测) | `dd.c:71` |
| `struct devres` | 一个托管资源:节点 + 释放回调 + 数据 | `drivers/base/devres.c:19` |
| `struct devres_node` | 链表节点 + `release`/`free_node` 回调 + 调试信息 | `drivers/base/base.h:224` |
| `struct devres_group` | 由两个节点(开/闭标记)组成的资源组 | `devres.c:32` |
| `struct devres_action` | `devm_add_action()` 登记的通用回调 | `devres.c:755` |

### 2.1 `struct devres`:托管资源的统一载体

`drivers/base/devres.c:19`

```c
struct devres {
	struct devres_node		node;		/* 挂到 dev->devres_head */
	dr_release_t			release;	/* void (*)(struct device *, void *) */
	u8 __aligned(ARCH_DMA_MINALIGN) data[];	/* 资源数据紧跟在后面 */
};
```

`devres_node`(`drivers/base/base.h:224`):

```c
struct devres_node {
	struct list_head	entry;
	dr_node_release_t	release;	/* 释放数据(devres.c 的 dr_node_release)或组标记 */
	dr_node_free_t		free_node;	/* 释放节点自身内存 */
	const char		*name;		/* 调试名 */
	size_t			size;
};
```

所有 `devm_*` 分配器都遵循同一模式:`__devres_alloc_node(release, size, ...)` 分配 `sizeof(struct devres) + size` 的一整块,返回 `dr->data`;调用方用完后 `devres_add(dev, res)` 挂到设备上。释放时 `release_nodes()` 从链表尾部(最新分配的)向前依次调用 `release(dev, dr->data)`。

### 2.2 `enum probe_type`

`include/linux/device/driver.h:47`

```c
enum probe_type {
	PROBE_DEFAULT_STRATEGY,		/* 同步探测;可被 driver_async_probe= 命令行覆盖 */
	PROBE_PREFER_ASYNCHRONOUS,	/* 驱动自声明"我慢,请异步"(如 NVMe、USB 存储等) */
	PROBE_FORCE_SYNCHRONOUS,	/* 必须同步(例如 boot 依赖的关键设备) */
};
```

## 3. 核心流程

### 3.1 两条入口汇聚到 `really_probe()`

```mermaid
flowchart TD
    subgraph DEV["设备侧"]
        DA["device_add()<br/>core.c:3645"] --> BP["bus_probe_device()<br/>bus.c:630"]
        BP --> DIP["device_initial_probe()<br/>dd.c:1181"]
        DIP --> ADA["__device_attach(dev, allow_async=true)<br/>dd.c:1101"]
    end
    subgraph DRVS["驱动侧"]
        DR["driver_register()<br/>driver.c:150"] --> BAD["bus_add_driver()<br/>bus.c:746"]
        BAD --> DA2["driver_attach()<br/>dd.c:1315"]
        DA2 --> DAA["__driver_attach()<br/>dd.c:1240"]
    end
    ADA --> BFE["bus_for_each_drv()<br/>bus.c:486"]
    BFE --> DAD["__device_attach_driver()<br/>dd.c:990"]
    DAA --> DM["driver_match_device()<br/>base.h:170"]
    DAD --> DM
    DM -->|"match()==0"| END1["不匹配,继续下一个"]
    DM -->|"match()>0"| DP
    DM -->|"-EPROBE_DEFER"| DEF["driver_deferred_probe_add()"]
    DP["driver_probe_device()<br/>dd.c:893"] --> DPD["__driver_probe_device()<br/>dd.c:828"]
    DPD --> RP["really_probe()<br/>dd.c:653"]
    RP --> CDP["call_driver_probe()<br/>dd.c:622"]
    CDP --> P["drv->probe(dev) 或 bus->probe(dev)"]
    P -->|"0"| BOUND["driver_bound()<br/>dd.c:447"]
    P -->|"-EPROBE_DEFER"| DEF
    DEF --> WQ["deferred_probe_work_func()<br/>dd.c:82"]
    WQ --> BP
```

### 3.2 `really_probe()` 的步骤

`drivers/base/dd.c:653`,probe 回调前后驱动核心做了大量工作:

| 步骤 | 调用 | 说明 |
| ---- | ---- | ---- |
| 1 | `defer_all_probes` 检查 | 系统正在进入睡眠时直接返回 `-EPROBE_DEFER` |
| 2 | `device_links_check_suppliers()` | 所有 supplier 都已绑定?否则 `-EPROBE_DEFER`(或 best-effort 模式下 `-EAGAIN`) |
| 3 | 检查 `devres_head` 为空 | 上一次 probe 失败后没清理干净就 `dev_crit` + `-EBUSY` |
| 4 | `device_set_driver(dev, drv)` | 在加锁前先设好,让 probe 回调能通过 `dev->driver` 找到自己 |
| 5 | `pinctrl_bind_pins()` | 根据 DT/ACPI 的 pinctrl 配置绑定引脚 |
| 6 | `bus->dma_configure()` | 配置 DMA mask、IOMMU 域 |
| 7 | `driver_sysfs_add()` | 在驱动目录下建设备符号链接、在设备下建 `driver` 链接 |
| 8 | `pm_domain->activate()` | 电源域激活 |
| 9 | **`call_driver_probe()`** | 真正调用驱动的 probe |
| 10 | `device_add_groups(drv->dev_groups)` | 驱动声明的每设备属性组 |
| 11 | `state_synced` 文件 | 若驱动实现了 `sync_state` |
| 12 | `pinctrl_init_done()`、`pm_domain->sync()`、**`driver_bound()`** | 标记绑定完成,触发 deferred 重试 |

失败时沿 goto 标签逆序回滚:`device_remove()` → `driver_sysfs_remove()` → `bus_notify(DRIVER_NOT_BOUND)` → `dma_cleanup()` → `device_links_no_driver()` → `device_unbind_cleanup()`(释放所有 devres、清 `dev->driver`、重置 runtime PM)。

### 3.3 返回值约定

`driver_probe_device()`(`dd.c:893`)的注释写得很清楚:

| 返回值 | 含义 |
| ------ | ---- |
| `-ENODEV` | 设备已 dead 或未注册 |
| `-EBUSY` | 设备已有驱动 |
| `0` | 绑定成功 |
| **正数**(probe 错误码取反) | 驱动 probe 失败,例如 probe 返回 `-EINVAL` 则返回 `18` |

为什么是正数?`really_probe()` 在 `call_driver_probe()` 失败时执行 `ret = -ret`(`dd.c:722`),目的是让上层 `__device_attach_driver()` 能区分"驱动不匹配/总线错误"(负数,停止遍历)和"匹配了但 probe 失败"(正数,**继续尝试下一个驱动** —— `__device_attach_driver()` 中 `if (ret < 0) return ret; return ret == 0;`)。手动 bind 的 `device_driver_attach()` 会把正数转回负数(`dd.c:1215`),`-EPROBE_DEFER` 则转成 `-EAGAIN` 返回给用户态。

### 3.4 deferred probe:依赖顺序的解法

```mermaid
stateDiagram-v2
    [*] --> Pending: probe 返回 -EPROBE_DEFER, driver_deferred_probe_add() 入队
    Pending --> Active: driver_deferred_probe_trigger() 把 pending 拼接到 active 并 queue_work
    Active --> Pending: 重试仍返回 -EPROBE_DEFER
    Active --> [*]: 重试成功 driver_deferred_probe_del()
    Pending --> [*]: 超时:driver_deferred_probe_check_state() 返回 -ETIMEDOUT
```

- **两个链表**的必要性:`deferred_probe_work_func()`(`dd.c:82`)处理 active 链表时会释放 `deferred_probe_mutex` 去 probe(`bus_probe_device_deferred()`),probe 过程中可能再次 defer —— 新 defer 的设备进 pending 链表而不是 active,保证本轮遍历能终止;
- **何时 trigger**:每次 `driver_bound()` 成功都调用 `driver_deferred_probe_trigger()`(`dd.c:467`),因为新绑定的驱动可能正是别人等待的 supplier;`driver_register()` 也通过 `deferred_probe_extend_timeout()` 延长超时;
- **竞争处理**:`driver_probe_device()` 在 probe 前后各读一次 `deferred_trigger_count`,若期间发生了 trigger 就再 trigger 一次(`dd.c:906-909`),防止"我刚 defer,但 trigger 在我入队前已经跑完了"导致的饥饿;
- **超时**:`deferred_probe_initcall()`(`dd.c:341`,late_initcall)启用重试机制并启动 `deferred_probe_timeout`(默认 `CONFIG_DRIVER_DEFERRED_PROBE_TIMEOUT`,有模块时 10 秒);超时后 `deferred_probe_timeout_work_func()`(`dd.c:302`)把 `driver_deferred_probe_timeout` 置 0 并打印 `deferred probe pending:` 列表。驱动可以主动调用 `driver_deferred_probe_check_state()`(`dd.c:286`)把 `-EPROBE_DEFER` 换成 `-ETIMEDOUT`/`-ENODEV` 以便超时后放弃可选依赖;
- **延迟原因**:`dev_err_probe(dev, -EPROBE_DEFER, ...)`(`core.c:5151`)会把消息存到 `dev->p->deferred_probe_reason`,`/sys/kernel/debug/devices_deferred`(`dd.c:245`)可以查看。

### 3.5 async probe:启动加速

`__device_attach()` 和 `__driver_attach()` 都遵循"**两趟扫描**":

1. 第一趟 `want_async = false`,只同步探测不允许异步的驱动;
2. 若第一趟没找到且遇到允许异步的驱动(`have_async`),第二趟通过 `async_schedule_dev()` 在 async 线程池中探测。

原因在 `struct device_attach_data` 的注释里:`bus_for_each_drv()` 遍历时驱动指针不保证在进入下一个驱动后仍有效,所以不能在遍历中途直接发起异步探测,必须分两趟。

一个驱动是否允许异步由 `driver_allows_async_probing()`(`dd.c:937`)决定:`probe_type` → `driver_async_probe=` 命令行 → 模块的 async 标记。异步探测时设备引用计数被 `get_device()` 持有,直到 `__device_attach_async_helper()` 完成。

`wait_for_device_probe()`(`dd.c:817`)等待 deferred work 完成、`probe_count` 归零、`async_synchronize_full()`,是挂起前 `device_block_probing()`(`dd.c:205`)和 NFS 根挂载等场景的同步点。

### 3.6 解绑:`__device_release_driver()`

`dd.c:1326`。顺序与 probe 相反:`pm_runtime_get_sync(dev)` 保证设备活跃 → 若有 consumer 依赖(`device_links_busy()`)先解绑 consumer → `driver_sysfs_remove()` → `BUS_NOTIFY_UNBIND_DRIVER` → `pm_runtime_put_sync()` → `device_remove()`(`bus->remove` 或 `drv->remove`)→ `dma_cleanup()` → `device_unbind_cleanup()`(释放 devres、清 driver)→ `device_links_driver_cleanup()` → `klist_remove(knode_driver)` → `BUS_NOTIFY_UNBOUND_DRIVER` → `kobject_uevent(KOBJ_UNBIND)`。

`driver_detach()`(`dd.c:1423`)对驱动的每个设备循环执行上述过程,总是从链表**尾部**开始,保证 consumer(后 probe)先于 supplier 解绑。

### 3.7 devres:托管资源

```text
probe()                                   remove()/probe 失败/device_del()
  ├─ devm_kmalloc(dev, ...)               ─┐
  ├─ devm_request_mem_region(...)          │ devres_release_all(dev)
  ├─ devm_ioremap(...)                     │   ├─ spin_lock(devres_lock)
  ├─ devm_clk_get(...)                     │   ├─ remove_nodes():把节点从 devres_head 摘下放入 todo
  ├─ devm_request_threaded_irq(...)        │   ├─ spin_unlock
  └─ devm_add_action(dev, fn, ctx)        ─┘   └─ release_nodes():对 todo 逆序调用 release(dev, data)
                                                   (最后注册的最先释放)
```

- **释放顺序严格逆序**:clk 在 ioremap 之后申请,所以 ioremap 先释放 —— 与手工编写 cleanup 的顺序一致;
- **释放时不持锁**:`remove_nodes()` 在 spinlock 下只是把节点移到局部链表,`release_nodes()` 在锁外调用释放回调(回调可能睡眠);
- **`device_unbind_cleanup()`、`device_del()`、`device_release()` 三处都会调用 `devres_release_all()`**,注释解释了原因:无驱动的 platform 设备也可能有 devres;若某个 devres 持有了设备的引用导致 `device_release()` 永远不被调用,`device_del()` 需要先释放一次;
- **资源组**:`devres_open_group()`/`devres_release_group()`(`devres.c:600`、`:711`)插入开/闭两个标记节点,`remove_nodes()` 用两遍扫描给组"着色"(color==2 表示整组在释放范围内),实现"释放 probe 某一阶段之后申请的所有资源";
- **`devm_add_action()`**(`devres.c:790`)是最通用的形式:登记一个 `void (*)(void *)` 回调,用于封装没有 devm 版本的 API。

## 4. 关键代码走读

### 4.1 `__device_attach_driver()`:设备侧对每个驱动的尝试

`drivers/base/dd.c:990`(节选)

```c
static int __device_attach_driver(struct device_driver *drv, void *_data)
{
	struct device_attach_data *data = _data;
	struct device *dev = data->dev;
	bool async_allowed;
	int ret;

	ret = driver_match_device(drv, dev);		/* drv->bus->match(dev, drv) */
	if (ret == 0) {
		/* no match */
		return 0;
	} else if (ret == -EPROBE_DEFER) {		/* match 本身要求延迟 */
		dev_dbg(dev, "Device match requests probe deferral\n");
		dev_set_can_match(dev);
		driver_deferred_probe_add(dev);
		return ret;				/* 停止遍历其他驱动 */
	} else if (ret < 0) {				/* 总线 match 出错 */
		dev_dbg(dev, "Bus failed to match device: %d\n", ret);
		return ret;
	} /* ret > 0 means positive match */

	async_allowed = driver_allows_async_probing(drv);

	if (async_allowed)
		data->have_async = true;

	if (data->check_async && async_allowed != data->want_async)
		return 0;				/* 本趟不要这种驱动,跳过 */

	/*
	 * Ignore errors returned by ->probe so that the next driver can try
	 * its luck.
	 */
	ret = driver_probe_device(drv, dev);
	if (ret < 0)
		return ret;
	return ret == 0;
}
```

返回值语义:`bus_for_each_drv()` 遇到非 0 就停止。返回 1 表示已绑定,负数表示出错,`-EPROBE_DEFER` 表示加入延迟队列。

### 4.2 `__driver_attach()`:驱动侧对每个设备的尝试

`drivers/base/dd.c:1240`(节选)

```c
static int __driver_attach(struct device *dev, void *data)
{
	const struct device_driver *drv = data;
	bool async = false;
	int ret;

	ret = driver_match_device(drv, dev);
	if (ret == 0) {
		return 0;			/* 不匹配 */
	} else if (ret == -EPROBE_DEFER) {
		dev_dbg(dev, "Device match requests probe deferral\n");
		dev_set_can_match(dev);
		driver_deferred_probe_add(dev);
		return 0;			/* 驱动还能匹配别的设备,继续 */
	} else if (ret < 0) {
		dev_dbg(dev, "Bus failed to match device: %d\n", ret);
		return 0;
	} /* ret > 0 means positive match */

	if (driver_allows_async_probing(drv)) {
		dev_dbg(dev, "probing driver %s asynchronously\n", drv->name);
		device_lock(dev);
		if (!dev->driver && !dev->p->async_driver) {
			get_device(dev);
			dev->p->async_driver = drv;	/* 暂存,helper 里取出 */
			async = true;
		}
		device_unlock(dev);
		if (async)
			async_schedule_dev(__driver_attach_async_helper, dev);
		return 0;
	}

	__device_driver_lock(dev, dev->parent);
	driver_probe_device(drv, dev);
	__device_driver_unlock(dev, dev->parent);

	return 0;
}
```

与设备侧不同,这里**总是返回 0**(除了 match 的 `-EPROBE_DEFER`),因为一个驱动要尝试总线上所有设备,某个设备 probe 失败不应该影响其他设备。

`__device_driver_lock()`(`dd.c:1042`)处理 USB 接口这类 `type->need_parent_lock` 的设备:先锁 parent 再锁自己,保证与 USB 核心的锁序一致。

### 4.3 `__driver_probe_device()`:probe 前的运行时 PM 处理

`drivers/base/dd.c:828`(节选)

```c
static int __driver_probe_device(const struct device_driver *drv, struct device *dev)
{
	int ret = 0;

	if (dev->p->dead || !device_is_registered(dev))
		return -ENODEV;
	if (dev->driver)
		return -EBUSY;

	/*
	 * device_add() 在把设备挂入总线链表并广播 uevent 之后、完成足够初始化之前,
	 * 用户态可能已经触发 probe。此时告诉对方"稍后再试"。
	 */
	if (!dev_ready_to_probe(dev))
		return dev_err_probe(dev, -EPROBE_DEFER, "Device not ready to probe\n");

	dev_set_can_match(dev);
	pm_runtime_get_suppliers(dev);
	if (dev->parent)
		pm_runtime_get_sync(dev->parent);	/* 保证 parent 活跃 */

	pm_runtime_barrier(dev);				/* 等待进行中的 runtime PM 完成 */
	if (initcall_debug)
		ret = really_probe_debug(dev, drv);
	else
		ret = really_probe(dev, drv);
	pm_request_idle(dev);

	if (dev->parent)
		pm_runtime_put(dev->parent);
	pm_runtime_put_suppliers(dev);
	return ret;
}
```

**probe 期间设备本身不需要 active**(由驱动的 probe 自己决定是否 `pm_runtime_get_sync()`),但 **parent 和 supplier 必须 active**,因为 probe 中可能访问它们的寄存器或时钟。

### 4.4 `call_driver_probe()`:统一的总线/驱动 probe 入口

`drivers/base/dd.c:622`

```c
static int call_driver_probe(struct device *dev, const struct device_driver *drv)
{
	int ret = 0;

	if (dev->bus->probe)
		ret = dev->bus->probe(dev);
	else if (drv->probe)
		ret = drv->probe(dev);

	switch (ret) {
	case 0:
		break;
	case -EPROBE_DEFER:
		dev_dbg(dev, "Driver %s requests probe deferral\n", drv->name);
		break;
	case -ENODEV:
	case -ENXIO:
		dev_dbg(dev, "probe with driver %s rejects match %d\n", drv->name, ret);
		break;
	default:
		dev_err(dev, "probe with driver %s failed with error %d\n", drv->name, ret);
		break;
	}

	return ret;
}
```

日志级别的选择:`-EPROBE_DEFER` 是正常流程只打 debug;`-ENODEV`/`-ENXIO` 表示"设备其实不归我管"(如 `platform_probe()` 对 `platform_driver_probe()` 注册的驱动返回 `-ENXIO`);其他错误才打 `dev_err`。

### 4.5 `driver_probe_device()`:延迟探测的入队点

`drivers/base/dd.c:893`

```c
static int driver_probe_device(const struct device_driver *drv, struct device *dev)
{
	int trigger_count = atomic_read(&deferred_trigger_count);
	int ret;

	atomic_inc(&probe_count);
	ret = __driver_probe_device(drv, dev);
	if (ret == -EPROBE_DEFER || ret == EPROBE_DEFER) {
		driver_deferred_probe_add(dev);

		/*
		 * Did a trigger occur while probing? Need to re-trigger if yes
		 */
		if (trigger_count != atomic_read(&deferred_trigger_count) &&
		    !defer_all_probes)
			driver_deferred_probe_trigger();
	}
	atomic_dec(&probe_count);
	wake_up_all(&probe_waitqueue);
	return ret;
}
```

`ret == EPROBE_DEFER`(正数)的处理:`really_probe()` 对 probe 返回的错误取反,所以 `-EPROBE_DEFER` 变成 `EPROBE_DEFER`;这里两种都识别。

### 4.6 `deferred_probe_work_func()` 与 `driver_deferred_probe_trigger()`

`drivers/base/dd.c:82`、`:177`(节选)

```c
static void deferred_probe_work_func(struct work_struct *work)
{
	struct device *dev;
	struct device_private *private;

	mutex_lock(&deferred_probe_mutex);
	while (!list_empty(&deferred_probe_active_list)) {
		private = list_first_entry(&deferred_probe_active_list,
					typeof(*dev->p), deferred_probe);
		dev = private->device;
		list_del_init(&private->deferred_probe);

		get_device(dev);
		__device_set_deferred_probe_reason(dev, NULL);

		/* 释放 mutex 再 probe:probe 路径可能操作 deferred 链表 */
		mutex_unlock(&deferred_probe_mutex);

		/* 强制把设备移到 dpm_list 尾部:延迟探测破坏了注册顺序,
		 * 而 PM 假设注册顺序就是好的挂起顺序 */
		device_pm_move_to_tail(dev);

		bus_probe_device_deferred(dev);
		mutex_lock(&deferred_probe_mutex);
		put_device(dev);
	}
	mutex_unlock(&deferred_probe_mutex);
}

void driver_deferred_probe_trigger(void)
{
	if (!driver_deferred_probe_enable)
		return;

	mutex_lock(&deferred_probe_mutex);
	atomic_inc(&deferred_trigger_count);
	list_splice_tail_init(&deferred_probe_pending_list,
			      &deferred_probe_active_list);
	mutex_unlock(&deferred_probe_mutex);

	queue_work(system_dfl_wq, &deferred_probe_work);
}
```

`driver_deferred_probe_add()`(`dd.c:134`)只在 `dev_can_match(dev)` 为真时才入队 —— 这个标志由 `__driver_probe_device()` 在确认设备 ready 后设置,防止"设备还没注册完就被加入延迟队列"。

### 4.7 `devres_release_all()` 与 `remove_nodes()`

`drivers/base/devres.c:558`、`:479`(节选)

```c
int devres_release_all(struct device *dev)
{
	unsigned long flags;
	LIST_HEAD(todo);
	int cnt;

	if (WARN_ON(dev->devres_head.next == NULL))
		return -ENODEV;
	if (list_empty(&dev->devres_head))
		return 0;

	spin_lock_irqsave(&dev->devres_lock, flags);
	cnt = remove_nodes(dev, dev->devres_head.next, &dev->devres_head, &todo);
	spin_unlock_irqrestore(&dev->devres_lock, flags);

	release_nodes(dev, &todo);	/* 锁外逆序释放 */
	return cnt;
}

static void release_nodes(struct device *dev, struct list_head *todo)
{
	struct devres_node *node, *tmp;

	list_for_each_entry_safe_reverse(node, tmp, todo, entry) {
		devres_log(dev, node, "REL");
		node->release(dev, node);
		free_node(node);
	}
}
```

`remove_nodes()`(`:479`)两遍扫描:第一遍把普通节点移到 `todo`、重置组颜色;第二遍给组着色(开/闭标记都在范围内的组颜色为 2),整组一起移到 `todo`。

### 4.8 `devm_kmalloc()`:最常用的 devm 分配器

`drivers/base/devres.c:943`

```c
void *devm_kmalloc(struct device *dev, size_t size, gfp_t gfp)
{
	struct devres *dr;

	if (unlikely(!size))
		return ZERO_SIZE_PTR;

	/* use raw alloc_dr for kmalloc caller tracing */
	dr = alloc_dr(devm_kmalloc_release, size, gfp, dev_to_node(dev));
	if (unlikely(!dr))
		return NULL;

	devres_set_node_dbginfo(&dr->node, "devm_kzalloc_release", size);
	devres_add(dev, dr->data);
	return dr->data;
}
```

`devm_kzalloc()` 是 `devm_kmalloc(dev, size, gfp | __GFP_ZERO)` 的内联封装;`devm_kfree()`(`:1171`)用 `devres_destroy()` 从链表上摘掉并立即释放。

### 4.9 手动绑定:`bind_store()` / `unbind_store()`

`drivers/base/bus.c:258`、`:235`(节选)

```c
static ssize_t bind_store(struct device_driver *drv, const char *buf, size_t count)
{
	const struct bus_type *bus = bus_get(drv->bus);
	struct device *dev;
	int err = -ENODEV;

	dev = bus_find_device_by_name(bus, NULL, buf);
	if (dev && driver_match_device(drv, dev)) {	/* 仍需通过 match */
		err = device_driver_attach(drv, dev);
		if (!err)
			err = count;
	}
	put_device(dev);
	bus_put(bus);
	return err;
}
```

注释明确:**bind 不能绕过 match**。要强制使用某个驱动,用 `/sys/devices/.../driver_override`(`bus.c:507`),它会让 `platform_match()` 等首先检查 override。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_MODULES` | 有模块时 deferred 超时默认 10 秒;无模块时 0 且 `driver_deferred_probe_check_state()` 在 initcall 结束后返回 `-ENODEV` | `dd.c:286`、`drivers/base/Kconfig:76` |
| `CONFIG_DRIVER_DEFERRED_PROBE_TIMEOUT` | 超时默认值 | `dd.c:261` |
| `CONFIG_DEBUG_TEST_DRIVER_REMOVE` | probe 成功后立即 remove → cleanup → 重新 probe | `really_probe()` 中 `test_remove` |
| `CONFIG_DEBUG_DEVRES` | 可通过 `devres.log=1` 模块参数打印每次 devres 操作 | `devres.c:60` |
| `CONFIG_PINCTRL` | probe 前 `pinctrl_bind_pins()` | `dd.c:685` |
| `CONFIG_PM` | probe 前后对 parent/supplier 做 runtime PM get/put | `dd.c:861` |
| `CONFIG_DEV_COREDUMP` | 驱动有 `coredump` 回调时创建 `/sys/.../coredump` | `driver_sysfs_add()` |
| `deferred_probe_timeout=<秒>` | 启动参数,覆盖超时 | `dd.c:263` |
| `driver_async_probe=<drv,...>` / `*` | 启动参数,强制异步 | `dd.c:925` |
| `initcall_debug` | 打印每个 probe 的耗时(`really_probe_debug()`) | `dd.c:781` |

| 接口 | 作用 |
| ---- | ---- |
| `/sys/bus/<bus>/drivers/<drv>/bind` | 写设备名绑定 |
| `/sys/bus/<bus>/drivers/<drv>/unbind` | 写设备名解绑 |
| `/sys/bus/<bus>/drivers_probe` | 对指定设备重新 `device_attach()` |
| `/sys/bus/<bus>/drivers_autoprobe` | 新设备/驱动是否自动配对 |
| `/sys/devices/.../driver_override` | 强制匹配指定驱动 |
| `/sys/devices/.../state_synced` | 写 1 触发 `sync_state()` 回调 |
| `/sys/devices/.../coredump` | 写 1 触发驱动的 coredump |
| `/sys/kernel/debug/devices_deferred` | 延迟探测队列及原因 |
| 模块参数 `devres.log=1` | 打印每次 devres ADD/REL(需 `CONFIG_DEBUG_DEVRES`) |
| tracepoint `devres:devres_log` | 每次 devres 操作都会打 tracepoint,可用 ftrace/perf 查看 |

## 6. 与其他模块的交互

- **设备模型**:probe 的输入输出都是 `struct device`/`device_driver`,见 [23-driver-model.md](./23-driver-model.md)。
- **sysfs**:`driver_sysfs_add()` 创建 `driver` 符号链接和 bind/unbind 文件,见 [25-sysfs.md](./25-sysfs.md)。
- **platform / DT / ACPI**:具体总线的 `match()` 和 `probe()` 实现,见 [26-platform.md](./26-platform.md)、[27-devicetree.md](./27-devicetree.md)、[28-acpi-enumeration.md](./28-acpi-enumeration.md)。
- **电源管理**:`pm_runtime_get_suppliers()`、`device_pm_move_to_tail()`、`dev_pm_domain_attach()`;`device_block_probing()` 被挂起流程调用,见 [29-driver-pm.md](./29-driver-pm.md)。
- **工作队列**:`deferred_probe_work` 在 `system_dfl_wq`,超时 work 在 `system_percpu_wq`,异步探测用 `async_schedule_dev()`,见 [../sync/21-workqueue.md](../sync/21-workqueue.md)。
- **中断**:probe 中的 `devm_request_irq()` 是 devres 最典型的用例,见 [../interrupt/07-irq.md](../interrupt/07-irq.md)。
- **模块**:`driver_register()` 由模块 initcall 触发;`deferred_probe_extend_timeout()` 在每次驱动注册时延长超时。

## 7. 参考资料

- `Documentation/driver-api/driver-model/binding.rst` —— sysfs bind/unbind 接口
- `Documentation/driver-api/driver-model/devres.rst` —— devres 设计与 API 列表
- `include/linux/device/driver.h` —— `device_driver`、`probe_type`
- `include/linux/device.h` —— `dev_err_probe()`、`dev_set_drvdata()`
- `include/linux/device/devres.h` —— `devm_kmalloc()`、`devm_add_action()` 等 devm API 声明
- 相关文档:
  - [23-driver-model.md](./23-driver-model.md) —— 设备模型核心
  - [25-sysfs.md](./25-sysfs.md) —— bind/unbind 文件所在的 sysfs 层
  - [26-platform.md](./26-platform.md) —— `platform_probe()` 如何包装 `drv->probe()`
  - [29-driver-pm.md](./29-driver-pm.md) —— probe 期间的 runtime PM 处理
