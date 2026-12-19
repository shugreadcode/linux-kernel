# 23 设备模型核心

> **对应源码**:`drivers/base/core.c`、`drivers/base/bus.c`、`drivers/base/driver.c`、`drivers/base/class.c`、`drivers/base/init.c`、`drivers/base/base.h`、`include/linux/device.h`、`include/linux/device/bus.h`、`include/linux/device/driver.h`、`include/linux/device/class.h`、`include/linux/kobject.h`、`include/linux/klist.h`、`lib/kobject.c`、`lib/klist.c`
> **内核版本**:v7.3.9

## 1. 概述

设备模型(device model)是整个驱动子系统的骨架。它用四种对象 —— **设备**(`struct device`)、**驱动**(`struct device_driver`)、**总线**(`struct bus_type`)、**类**(`struct class`) —— 描述"系统里有什么、谁负责驱动、彼此如何连接",并在此基础上提供三件事:

1. **拓扑**:每个设备有 parent,形成一棵以 `/sys/devices` 为根的树;每条总线有自己的 `devices/`、`drivers/` 子目录;
2. **生命周期**:所有对象用 kobject 引用计数管理,`get_device()`/`put_device()` 配对,最后一个引用释放时调用 `release()`;
3. **绑定关系**:`dev->driver` 记录当前绑定的驱动,`device_lock()` 保证 probe/remove 串行化,设备链接(`device_link`)记录 supplier/consumer 依赖。

本篇讲四种对象的**静态结构**与**注册/注销**;配对与探测的**动态过程**在 [24-driver-bind.md](./24-driver-bind.md) 展开;对象如何映射到 sysfs 目录在 [25-sysfs.md](./25-sysfs.md) 展开。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct kobject` | 引用计数 + 名字 + parent + kset + sysfs 入口,所有模型对象的底座 | `include/linux/kobject.h:64` |
| `struct kobj_type` | kobject 的"虚函数表":`release`、`sysfs_ops`、`default_groups`、命名空间回调 | `include/linux/kobject.h:116` |
| `struct kset` | 一组 kobject 的集合,自己也是一个 kobject;总线、类、`/sys/devices` 都是 kset | `include/linux/kobject.h:235` |
| `struct device` | 一件设备的通用表示 | `include/linux/device.h:708` |
| `struct device_type` | 设备子类型(分区、USB 接口等):额外的属性组、`release`、`pm`、`need_parent_lock` | `include/linux/device.h:91` |
| `struct device_private` | 设备的驱动核心私有数据:klist 节点、deferred 链表、`dead` | `drivers/base/base.h:112` |
| `struct dev_links_info` | supplier/consumer 链表与 `DL_DEV_*` 状态 | `include/linux/device.h:490` |
| `struct device_link` | 一条设备依赖边 | `include/linux/device.h:854` |
| `struct device_driver` | 驱动的通用表示 | `include/linux/device/driver.h:100` |
| `struct driver_private` | 驱动的私有数据:kobject、klist_devices、`knode_bus` | `drivers/base/base.h:80` |
| `struct bus_type` | 总线:match/probe/remove/uevent 回调 | `include/linux/device/bus.h:81` |
| `struct subsys_private` | 总线或类的私有数据:两个 kset、两个 klist、notifier、mutex | `drivers/base/base.h:43` |
| `struct class` | 类:按功能分组 | `include/linux/device/class.h:50` |
| `struct class_interface` | 类的扩展点:类下每出现/消失一个设备时回调 | `include/linux/device/class.h:215` |
| `struct subsys_interface` | 总线的扩展点:总线下每出现/消失一个设备时回调 | `include/linux/device.h:62` |
| `struct klist` / `struct klist_node` | 带 get/put 回调、可安全并发遍历与删除的链表 | `include/linux/klist.h:18`、`:37` |

### 2.1 `struct kobject`:所有对象的公共底座

`include/linux/kobject.h:64`

```c
struct kobject {
	const char		*name;		/* sysfs 目录名 */
	struct list_head	entry;		/* 挂到 kset->list 上 */
	struct kobject		*parent;	/* sysfs 目录的父目录 */
	struct kset		*kset;		/* 所属集合 */
	const struct kobj_type	*ktype;		/* 回调表 */
	struct kernfs_node	*sd;		/* sysfs 目录入口(fs/kernfs) */
	struct kref		kref;		/* 引用计数 */

	unsigned int state_initialized:1;
	unsigned int state_in_sysfs:1;
	unsigned int state_add_uevent_sent:1;
	unsigned int state_remove_uevent_sent:1;
	unsigned int uevent_suppress:1;
};
```

`struct kobj_type`(`:116`)是最重要的部分:

```c
struct kobj_type {
	void (*release)(struct kobject *kobj);		/* 引用计数归零时调用,**必须**实现 */
	const struct sysfs_ops *sysfs_ops;		/* show/store 分派表 */
	const struct attribute_group **default_groups;	/* 注册时自动创建的属性组 */
	const struct kobj_ns_type_operations *(*child_ns_type)(const struct kobject *kobj);
	const struct ns_common *(*namespace)(const struct kobject *kobj);
	void (*get_ownership)(const struct kobject *kobj, kuid_t *uid, kgid_t *gid);
};
```

**`struct device` 把 `kobj` 放在第一个成员**(`include/linux/device.h:709`),所以 `&dev->kobj` 的地址就是 `dev`,`kobj_to_dev()` 用 `container_of_const()` 换算。驱动的 `kobj` 则单独分配在 `driver_private` 中。

### 2.2 `struct device`:核心字段

`include/linux/device.h:708`(完整字段见 [22-driver-overview.md](./22-driver-overview.md) 第 3.1 节)

| 字段组 | 字段 | 用途 |
| ------ | ---- | ---- |
| 身份 | `kobj`、`init_name`、`type`、`id` | 名字由 `dev_set_name()` 写入 `kobj.name`;`init_name` 用于静态分配的设备 |
| 拓扑 | `parent`、`bus`、`class` | 决定 sysfs 目录位置和所属的 klist |
| 驱动绑定 | `driver`、`driver_override`、`mutex` | `mutex` 即 `device_lock()`,保护 `driver` 字段;`driver_override` 用于手动指定驱动 |
| 私有数据 | `platform_data`、`driver_data`、`p` | `driver_data` 由 `dev_set_drvdata()/dev_get_drvdata()` 访问 |
| 依赖 | `links` | supplier/consumer 设备链接 |
| 电源 | `power`、`pm_domain` | 见 [29-driver-pm.md](./29-driver-pm.md) |
| 固件描述 | `of_node`、`fwnode` | `fwnode` 是统一入口;`of_node` 是 DT 特有的快捷方式 |
| 设备号 | `devt` | 非 0 时创建 `/sys/.../dev` 与 `/sys/dev/char|block/` 链接、devtmpfs 节点 |
| 托管资源 | `devres_lock`、`devres_head` | devres 链表 |
| 属性 | `groups`、`release` | 默认属性组;`release` **必须**提供 |

### 2.3 `struct device_private`:核心私有的设备数据

`drivers/base/base.h:112`

```c
struct device_private {
	struct klist klist_children;		/* 子设备的 klist */
	struct klist_node knode_parent;		/* 挂到 parent->p->klist_children */
	struct klist_node knode_driver;		/* 挂到 drv->p->klist_devices */
	struct klist_node knode_bus;		/* 挂到 bus->p->klist_devices */
	struct klist_node knode_class;		/* 挂到 class->p->klist_devices */
	struct list_head deferred_probe;	/* 挂到 deferred_probe_pending/active_list */
	const struct device_driver *async_driver;	/* 异步探测时暂存的驱动 */
	char *deferred_probe_reason;		/* dev_err_probe() 记录的延迟原因 */
	struct device *device;			/* 指回所属设备 */
	u8 dead:1;				/* 正在被/已经被 device_del() */
};
```

一个设备同时挂在四条链表上(parent、driver、bus、class),每条链表对应一种遍历需求(`device_for_each_child()`、`driver_for_each_device()`、`bus_for_each_dev()`、`class_for_each_device()`)。`device_is_bound()`(`drivers/base/dd.c:441`)通过检查 `knode_driver` 是否仍挂在链表上来判断设备是否已绑定,比读取 `dev->driver` 更可靠。

### 2.4 `struct bus_type` 与 `struct subsys_private`

`include/linux/device/bus.h:81`

```c
struct bus_type {
	const char		*name;
	const char		*dev_name;	/* 设备名前缀,如 "usb" → usb1 */
	const struct attribute_group *const *bus_groups;
	const struct attribute_group *const *dev_groups;	/* 自动加到每个设备的属性 */
	const struct attribute_group *const *drv_groups;	/* 自动加到每个驱动的属性 */

	int (*match)(struct device *dev, const struct device_driver *drv);	/* 配对判定 */
	int (*uevent)(const struct device *dev, struct kobj_uevent_env *env);	/* 生成 MODALIAS 等 */
	int (*probe)(struct device *dev);		/* 总线级 probe 包装,通常再调 drv->probe */
	void (*remove)(struct device *dev);
	void (*shutdown)(struct device *dev);
	int (*online)(struct device *dev);		/* 支持 hotplug 的总线:CPU、memory、PCI */
	int (*offline)(struct device *dev);
	int (*suspend)(struct device *dev, pm_message_t state);	/* legacy */
	int (*resume)(struct device *dev);
	int (*dma_configure)(struct device *dev);	/* 在 probe 前配置 DMA/IOMMU */
	void (*dma_cleanup)(struct device *dev);
	const struct dev_pm_ops *pm;		/* 总线级默认 PM 回调 */
	bool driver_override;		/* 是否支持 /sys/.../driver_override */
};
```

`struct subsys_private`(`drivers/base/base.h:43`)在 `bus_register()` 时分配,`bus_type` 本身可以保持 `const`:

```c
struct subsys_private {
	struct kset subsys;		/* /sys/bus/<name> 这个 kset 本身 */
	struct kset *devices_kset;	/* /sys/bus/<name>/devices */
	struct kset *drivers_kset;	/* /sys/bus/<name>/drivers */
	struct klist klist_devices;	/* 与 devices_kset 同步的链表,便于遍历 */
	struct klist klist_drivers;
	struct list_head interfaces;	/* subsys_interface 链表 */
	struct mutex mutex;		/* 保护 interfaces 与 klist_devices */
	struct blocking_notifier_head bus_notifier;	/* BUS_NOTIFY_* 事件 */
	unsigned int drivers_autoprobe:1;	/* /sys/bus/<name>/drivers_autoprobe */
	const struct bus_type *bus;	/* 指回 bus_type */
	struct device *dev_root;	/* 该总线的默认父设备,如 platform_bus */
	struct kset glue_dirs;		/* 类设备的"胶水"目录 */
	const struct class *class;	/* 若作为 class 使用 */
	struct lock_class_key lock_key;
};
```

**同一个结构体既服务 `bus_type` 也服务 `class`**(`class_to_subsys()`,`drivers/base/class.c:42`),两者都通过 `subsys.kset` 挂到全局 `bus_kset` / `class_kset` 下。

### 2.5 `struct class`

`include/linux/device/class.h:50`

```c
struct class {
	const char		*name;		/* /sys/class/<name> */
	const struct attribute_group	*const *class_groups;	/* /sys/class/<name>/ 下的文件 */
	const struct attribute_group	*const *dev_groups;	/* 自动加到类下每个设备 */
	int (*dev_uevent)(const struct device *dev, struct kobj_uevent_env *env);
	char *(*devnode)(const struct device *dev, umode_t *mode);	/* 决定 /dev 下的节点名和权限 */
	void (*class_release)(const struct class *class);
	void (*dev_release)(struct device *dev);
	int (*shutdown_pre)(struct device *dev);
	const struct kobj_ns_type_operations *ns_type;	/* 命名空间标签(网络命名空间等) */
	const struct ns_common *(*namespace)(const struct device *dev);
	void (*get_ownership)(const struct device *dev, kuid_t *uid, kgid_t *gid);
	const struct dev_pm_ops *pm;		/* 类级默认 PM 回调 */
};
```

`devnode()` 是 `class` 最常用的回调:`device_get_devnode()`(`drivers/base/core.c:4052`)依次尝试 `class->devnode` → `type->devnode` → `bus->dev_name` + `dev->id`,返回的名字供 devtmpfs 和 udev 创建节点使用。

### 2.6 `struct klist`:可并发遍历的链表

`include/linux/klist.h:18`

```c
struct klist {
	spinlock_t		k_lock;
	struct list_head	k_list;
	void			(*get)(struct klist_node *);	/* 迭代器取到节点时调用,加引用 */
	void			(*put)(struct klist_node *);	/* 迭代器释放节点时调用 */
};

struct klist_node {
	void			*n_klist;	/* 指回 klist,最低位是 KNODE_DEAD 标志 */
	struct list_head	n_node;
	struct kref		n_ref;
};
```

普通 `list_head` 在遍历时被删除会崩;`klist` 的 `klist_next()`(`lib/klist.c:383`)在返回节点前调用 `k->get()` 给**所属对象**加引用(总线上的设备链表用 `klist_devices_get` → `get_device()`,`drivers/base/bus.c:906`),调用方用完后 `klist_iter_exit()` 释放。`klist_del()` 把节点标记为 dead 并从链表摘下,但对象内存要等 `n_ref` 归零才释放。

## 3. 核心流程

### 3.1 设备注册:`device_register()` = `device_initialize()` + `device_add()`

```mermaid
flowchart TD
    R["device_register(dev)<br/>drivers/base/core.c:3857"]
    I["device_initialize(dev)<br/>core.c:3233<br/>kobject_init、mutex、devres、links、PM 初始化"]
    A["device_add(dev)<br/>core.c:3645"]
    A1["get_device(dev) · device_private_init()"]
    A2["dev_set_name():init_name 或 bus->dev_name+id"]
    A3["get_device_parent():决定 sysfs 父目录"]
    A4["kobject_add():在 /sys 下创建目录"]
    A5["device_create_file(uevent) · device_add_class_symlinks · device_add_attrs"]
    A6["bus_add_device(dev)<br/>bus.c:545"]
    A7["dpm_sysfs_add + device_pm_add"]
    A8{"devt != 0 ?"}
    A9["device_create_file(dev) · device_create_sys_dev_entry · devtmpfs_create_node"]
    A10["bus_notify(ADD_DEVICE) · kobject_uevent(KOBJ_ADD)"]
    A11["fw_devlink_link_device() · dev_set_ready_to_probe()"]
    A12["bus_probe_device(dev)"]
    A13["挂到 parent->p->klist_children、class->p->klist_devices"]
    R --> I --> A --> A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7 --> A8
    A8 -- 是 --> A9 --> A10
    A8 -- 否 --> A10
    A10 --> A11 --> A12 --> A13
```

`device_add()` 的顺序是有讲究的,注释里写明了几条约束:

- `bus_notify(BUS_NOTIFY_ADD_DEVICE)` **必须在 `dpm_sysfs_add()` 之后、`kobject_uevent()` 之前**;
- `fw_devlink_link_device()` 必须在 `device_pm_add()` 之后(设备链接要求 supplier 已注册),在 `bus_probe_device()` 之前(让等待的 consumer 先建链);
- `dev_set_ready_to_probe()` 在 `device_lock()` 下设置,防止设备在 `device_add()` 完成前被其他线程 probe。

### 3.2 设备注销:`device_unregister()` = `device_del()` + `put_device()`

`device_del()`(`drivers/base/core.c:3921`)基本是 `device_add()` 的逆序:先 `device_lock()` + `kill_device()` 置 `dead`,再依次通知 `BUS_NOTIFY_DEL_DEVICE`、删 sysfs、`bus_remove_device()`(内部会 `device_release_driver()`)、`device_pm_remove()`、`driver_deferred_probe_del()`、`device_links_purge()`、`devres_release_all()`,最后 `kobject_uevent(KOBJ_REMOVE)` + `kobject_del()`。`device_unregister()`(`:4005`)在 `device_del()` 之后调用 `put_device()` 释放调用者的引用。

### 3.3 引用计数与释放

```text
get_device(dev)  = kobject_get(&dev->kobj)           kref +1
put_device(dev)  = kobject_put(&dev->kobj)           kref -1
                   └─ kref_put(kref, kobject_release)
                        └─ kobject_cleanup(kobj)     lib/kobject.c:663
                             ├─ 若仍在 sysfs:__kobject_del()
                             ├─ ktype->release(kobj)  → device_release()  core.c:2616
                             │     ├─ devres_release_all(dev)
                             │     ├─ kfree(dev->driver_override.name)
                             │     ├─ dev->release(dev)  或  type->release  或  class->dev_release
                             │     └─ kfree(dev->p)
                             ├─ kfree_const(kobj->name)
                             └─ kobject_put(parent)
```

**规则**:`device_initialize()` 之后,**永远不要直接 `kfree(dev)`**,必须 `put_device()`;`device_add()` 失败时也只能 `put_device()`(注释 `core.c:3636` 明确写了这条)。

### 3.4 总线注册:`bus_register()`

```mermaid
flowchart LR
    BR["bus_register(bus)<br/>bus.c:955"]
    SP["kzalloc subsys_private<br/>priv->bus = bus"]
    KS["kobject_set_name · kset_register(&priv->subsys)<br/>→ /sys/bus/&lt;name&gt;"]
    UF["bus_create_file(bus, uevent)"]
    DK["kset_create_and_add('devices')<br/>→ /sys/bus/&lt;name&gt;/devices"]
    RK["kset_create_and_add('drivers')<br/>→ /sys/bus/&lt;name&gt;/drivers"]
    KL["klist_init(klist_devices, klist_devices_get/put)<br/>klist_init(klist_drivers)"]
    PF["add_probe_files:drivers_probe、drivers_autoprobe、uevent"]
    GR["sysfs_create_groups(bus_groups)"]
    BR --> SP --> KS --> UF --> DK --> RK --> KL --> PF --> GR
```

`drivers_autoprobe` 默认为 1(`bus.c:977`),可以通过 `/sys/bus/<name>/drivers_autoprobe` 关闭,关闭后新设备/新驱动不再自动配对,只能手动 `bind`。

### 3.5 驱动注册:`driver_register()`

`drivers/base/driver.c:150` 只做检查与转发:

```c
int driver_register(struct device_driver *drv)
{
	int ret;
	struct device_driver *other;

	if (!bus_is_registered(drv->bus)) {
		pr_err("Driver '%s' was unable to register with bus_type '%s' because the bus was not initialized.\n",
			   drv->name, drv->bus->name);
		return -EINVAL;
	}

	if ((drv->bus->probe && drv->probe) ||
	    (drv->bus->remove && drv->remove) ||
	    (drv->bus->shutdown && drv->shutdown))
		pr_warn("Driver '%s' needs updating - please use bus_type methods\n", drv->name);

	other = driver_find(drv->name, drv->bus);
	if (other) {
		pr_err("Error: Driver '%s' is already registered, aborting...\n", drv->name);
		return -EBUSY;
	}

	ret = bus_add_driver(drv);
	if (ret)
		return ret;
	ret = driver_add_groups(drv, drv->groups);
	if (ret) {
		bus_remove_driver(drv);
		return ret;
	}
	kobject_uevent(&drv->p->kobj, KOBJ_ADD);
	deferred_probe_extend_timeout();

	return ret;
}
```

- **总线必须先注册**:`bus_is_registered()`(`bus.c:1449`)通过在 `bus_kset` 中查找确认;
- **同名驱动不能重复注册**;
- **`bus_add_driver()`**(`bus.c:746`)分配 `driver_private`,在 `drivers_kset` 下创建 `/sys/bus/<bus>/drivers/<name>`,挂到 `klist_drivers`,若 `drivers_autoprobe` 则调用 `driver_attach()` 尝试绑定总线上已有设备,然后创建 `bind`/`unbind` 文件(除非 `suppress_bind_attrs`);
- **`deferred_probe_extend_timeout()`**(`dd.c:321`):每注册一个新驱动,若延迟探测超时定时器已排队,就把它往后推 —— 给新驱动一个被依赖方 probe 的机会。

### 3.6 类注册:`class_register()`

`drivers/base/class.c:178`。校验 `ns_type` 与 `namespace` 必须同时有或同时无,分配 `subsys_private`,在 `class_kset` 下创建 `/sys/class/<name>`,创建 `class_groups`。`class_create()`(`:266`)是便捷封装:分配一个只有 `name` 和 `class_release` 的 `struct class` 再注册。

### 3.7 设备链接:`device_link_add()`

`drivers/base/core.c:806`。设备链接表达"**consumer 依赖 supplier**":

| 标志 | 含义 |
| ---- | ---- |
| `DL_FLAG_STATELESS` | 无状态链接,调用方自己 `device_link_del()`,不影响 probe 顺序 |
| `DL_FLAG_MANAGED` | 受管链接,由驱动核心维护状态并影响 probe/remove 顺序(非 STATELESS 时自动加上) |
| `DL_FLAG_AUTOREMOVE_CONSUMER` / `DL_FLAG_AUTOREMOVE_SUPPLIER` | consumer/supplier 驱动解绑时自动删除链接 |
| `DL_FLAG_PM_RUNTIME` | 运行时 PM 依赖:consumer 活跃时保持 supplier 活跃 |
| `DL_FLAG_RPM_ACTIVE` | 创建链接时就 resume supplier |
| `DL_FLAG_SYNC_STATE_ONLY` | 仅用于 `sync_state()` 回调,不阻止 probe |
| `DL_FLAG_INFERRED` | 由 fw_devlink 根据 DT/ACPI 自动推断出来的链接 |

受管链接的状态(`enum device_link_state`):`DL_STATE_NONE` → supplier 无驱动 → `DL_STATE_CONSUMER_PROBE`(supplier 已绑定,允许 consumer probe)→ `DL_STATE_ACTIVE`(双方都绑定)→ `DL_STATE_SUPPLIER_UNBIND`(supplier 要解绑,先解绑 consumer)。状态机由 `device_links_driver_bound()`(`core.c:1374`)、`device_links_no_driver()`(`:1528`)、`device_links_driver_cleanup()`(`:1565`)推进;probe 前的 `device_links_check_suppliers()`(`:1129`)根据 supplier 状态决定放行还是 `-EPROBE_DEFER`。

**fw_devlink** 是在 `device_add()` 末尾 `fw_devlink_link_device()`(`core.c:2386`)中根据 `dev->fwnode` 的引用(clocks、resets、gpios、*-supply、interrupt-parent …)自动创建的 `DL_FLAG_INFERRED | DL_FLAG_MANAGED` 链接,严格程度由 `fw_devlink=` 启动参数控制。

## 4. 关键代码走读

### 4.1 `device_initialize()`:注册前必须完成的初始化

`drivers/base/core.c:3233`

```c
void device_initialize(struct device *dev)
{
	dev->kobj.kset = devices_kset;		/* 默认挂到 /sys/devices */
	kobject_init(&dev->kobj, &device_ktype);	/* kref=1, ktype=device_ktype */
	INIT_LIST_HEAD(&dev->dma_pools);
	mutex_init(&dev->mutex);			/* device_lock() */
	spin_lock_init(&dev->driver_override.lock);
	lockdep_set_novalidate_class(&dev->mutex);
	spin_lock_init(&dev->devres_lock);
	INIT_LIST_HEAD(&dev->devres_head);
	device_pm_init(dev);				/* runtime PM 初始状态 */
	set_dev_node(dev, NUMA_NO_NODE);
	INIT_LIST_HEAD(&dev->links.consumers);
	INIT_LIST_HEAD(&dev->links.suppliers);
	INIT_LIST_HEAD(&dev->links.defer_sync);
	dev->links.status = DL_DEV_NO_DRIVER;
	dev_assign_dma_coherent(dev, dma_default_coherent);
	swiotlb_dev_init(dev);
}
```

注意 `device_ktype`(`core.c:2665`)的 `sysfs_ops` 是 `dev_sysfs_ops`(`:2515`),它把 `struct attribute` 强转回 `struct device_attribute` 再调用 `show/store` —— 这就是 `DEVICE_ATTR_*` 能工作的原因。

### 4.2 `device_add()`:注册的主流程

`drivers/base/core.c:3645`(节选,完整 goto 错误处理见源码)

```c
int device_add(struct device *dev)
{
	struct subsys_private *sp;
	struct device *parent;
	struct kobject *kobj;
	int error = -EINVAL;
	struct kobject *glue_dir = NULL;

	dev = get_device(dev);			/* 自己持有一个引用 */
	if (!dev)
		goto done;

	if (!dev->p) {
		error = device_private_init(dev);	/* 分配 device_private */
		if (error)
			goto done;
	}

	if (dev->init_name) {			/* 静态分配设备的名字 */
		error = dev_set_name(dev, "%s", dev->init_name);
		dev->init_name = NULL;
	}

	if (dev_name(dev))
		error = 0;
	else if (dev->bus && dev->bus->dev_name)	/* "<dev_name><id>",如 "usb1" */
		error = dev_set_name(dev, "%s%u", dev->bus->dev_name, dev->id);
	else
		error = -EINVAL;
	if (error)
		goto name_error;

	parent = get_device(dev->parent);
	kobj = get_device_parent(dev, parent);	/* 决定 sysfs 目录挂在哪 */
	if (IS_ERR(kobj)) {
		error = PTR_ERR(kobj);
		goto parent_error;
	}
	if (kobj)
		dev->kobj.parent = kobj;

	if (parent && (dev_to_node(dev) == NUMA_NO_NODE))
		set_dev_node(dev, dev_to_node(parent));

	/* first, register with generic layer. */
	error = kobject_add(&dev->kobj, dev->kobj.parent, NULL);	/* 创建目录 */
	if (error) {
		glue_dir = kobj;
		goto Error;
	}

	device_platform_notify(dev);
	error = device_create_file(dev, &dev_attr_uevent);
	if (error)
		goto attrError;
	error = device_add_class_symlinks(dev);	/* /sys/class/<class>/<name> → 设备 */
	if (error)
		goto SymlinkError;
	error = device_add_attrs(dev);		/* class/type/dev 的属性组 */
	if (error)
		goto AttrsError;
	error = bus_add_device(dev);		/* 总线设备链表 + /sys/bus/<bus>/devices/<name> */
	if (error)
		goto BusError;
	error = dpm_sysfs_add(dev);		/* /sys/.../power/ */
	if (error)
		goto DPMError;
	device_pm_add(dev);			/* 加入 dpm_list */

	if (MAJOR(dev->devt)) {
		error = device_create_file(dev, &dev_attr_dev);	/* "dev" 文件:major:minor */
		if (error)
			goto DevAttrError;
		error = device_create_sys_dev_entry(dev);	/* /sys/dev/char/<maj:min> → 设备 */
		if (error)
			goto SysEntryError;
		devtmpfs_create_node(dev);		/* /dev 节点 */
	}

	bus_notify(dev, BUS_NOTIFY_ADD_DEVICE);
	kobject_uevent(&dev->kobj, KOBJ_ADD);

	if (dev->fwnode && !dev->fwnode->dev) {
		dev->fwnode->dev = dev;
		fw_devlink_link_device(dev);	/* 根据固件描述建依赖链接 */
	}

	device_lock(dev);
	dev_set_ready_to_probe(dev);		/* 允许 probe */
	device_unlock(dev);

	bus_probe_device(dev);			/* 尝试匹配驱动 */

	if (dev->fwnode && fw_devlink_drv_reg_done && !dev_can_match(dev))
		fw_devlink_unblock_consumers(dev);

	if (parent)
		klist_add_tail(&dev->p->knode_parent, &parent->p->klist_children);

	sp = class_to_subsys(dev->class);
	if (sp) {
		mutex_lock(&sp->mutex);
		klist_add_tail(&dev->p->knode_class, &sp->klist_devices);
		list_for_each_entry(class_intf, &sp->interfaces, node)
			if (class_intf->add_dev)
				class_intf->add_dev(dev);	/* 通知 class_interface */
		mutex_unlock(&sp->mutex);
		subsys_put(sp);
	}
done:
	put_device(dev);
	return error;
	/* ... 逐级回滚 ... */
}
```

几个值得注意的细节:

- **`get_device_parent()`**(`core.c:3316`):有 `class` 的设备放在父目录下的 `<class>` 子目录(如 `/sys/devices/platform/soc/2000000.i2c/i2c-0/`... 的 `i2c-0` 由 bus 的 `dev_name` 决定,而 `/sys/devices/virtual/tty/` 由 `virtual_device_parent()` 提供);无 parent 但有 bus 的设备挂到 `bus->dev_root`(platform 是 `platform_bus`,即 `/sys/devices/platform/`);都没有则直接在 `/sys/devices/` 下;
- **错误路径全部用 goto 标签逐级回滚**,这是内核处理多步注册的标准写法;
- **`put_device(dev)` 在 `done` 标签处无条件执行**,与开头的 `get_device()` 配对。

### 4.3 `device_release()`:引用计数归零

`drivers/base/core.c:2616`

```c
static void device_release(struct kobject *kobj)
{
	struct device *dev = kobj_to_dev(kobj);
	struct device_private *p = dev->p;

	/*
	 * Some platform devices are driven without driver attached
	 * and managed resources may have been acquired.  Make sure
	 * all resources are released.
	 */
	devres_release_all(dev);

	kfree(dev->dma_range_map);
	kfree(dev->driver_override.name);

	if (dev->release)
		dev->release(dev);
	else if (dev->type && dev->type->release)
		dev->type->release(dev);
	else if (dev->class && dev->class->dev_release)
		dev->class->dev_release(dev);
	else
		WARN(1, KERN_ERR "Device '%s' does not have a release() function, ...");
	kfree(p);
}
```

### 4.4 `bus_register()`:一条总线在 sysfs 中的形态

`drivers/base/bus.c:955`(节选)

```c
int bus_register(const struct bus_type *bus)
{
	int retval;
	struct subsys_private *priv;
	struct kobject *bus_kobj;

	priv = kzalloc_obj(struct subsys_private);
	if (!priv)
		return -ENOMEM;

	priv->bus = bus;
	BLOCKING_INIT_NOTIFIER_HEAD(&priv->bus_notifier);

	bus_kobj = &priv->subsys.kobj;
	retval = kobject_set_name(bus_kobj, "%s", bus->name);
	if (retval)
		goto out;

	bus_kobj->kset = bus_kset;		/* 挂到 /sys/bus */
	bus_kobj->ktype = &bus_ktype;
	priv->drivers_autoprobe = 1;

	retval = kset_register(&priv->subsys);	/* /sys/bus/<name> */
	if (retval)
		goto out;

	retval = bus_create_file(bus, &bus_attr_uevent);	/* /sys/bus/<name>/uevent */
	if (retval)
		goto bus_uevent_fail;

	priv->devices_kset = kset_create_and_add("devices", NULL, bus_kobj);
	if (!priv->devices_kset) {
		retval = -ENOMEM;
		goto bus_devices_fail;
	}

	priv->drivers_kset = kset_create_and_add("drivers", NULL, bus_kobj);
	if (!priv->drivers_kset) {
		retval = -ENOMEM;
		goto bus_drivers_fail;
	}

	INIT_LIST_HEAD(&priv->interfaces);
	key = &priv->lock_key;
	lockdep_register_key(key);
	__mutex_init(&priv->mutex, "subsys mutex", key);
	klist_init(&priv->klist_devices, klist_devices_get, klist_devices_put);
	klist_init(&priv->klist_drivers, NULL, NULL);

	retval = add_probe_files(bus);		/* drivers_probe、drivers_autoprobe */
	if (retval)
		goto bus_probe_files_fail;

	retval = sysfs_create_groups(bus_kobj, bus->bus_groups);
	if (retval)
		goto bus_groups_fail;

	pr_debug("bus: '%s': registered\n", bus->name);
	return 0;
	/* ... 回滚 ... */
}
```

注册完成后 `/sys/bus/platform/` 的布局:

```text
/sys/bus/platform/
├── devices/              ← devices_kset;每个符号链接指向 /sys/devices/platform/<name>
│   ├── 2000000.i2c -> ../../../devices/platform/2000000.i2c
│   └── ...
├── drivers/              ← drivers_kset;每个子目录是一个驱动
│   └── i2c-imx/
│       ├── bind          ← 写设备名手动绑定
│       ├── uevent
│       ├── unbind        ← 写设备名手动解绑
│       └── 2000000.i2c -> ../../../../devices/platform/2000000.i2c  ← 绑定后创建
├── drivers_autoprobe     ← 1/0
├── drivers_probe         ← 写设备名手动探测
└── uevent                ← 写 "add" 触发 KOBJ_ADD
```

### 4.5 `bus_add_device()`:把设备挂到总线上

`drivers/base/bus.c:545`(节选)

```c
int bus_add_device(struct device *dev)
{
	struct subsys_private *sp;
	int error;

	if (!dev->bus)		/* 没有总线的设备(如纯 class 设备)直接返回 */
		return 0;

	sp = bus_to_subsys(dev->bus);	/* 查找并持有 subsys_private 引用 */
	if (!sp) {
		pr_err("%s: cannot add device '%s' to unregistered bus '%s'\n",
		       __func__, dev_name(dev), dev->bus->name);
		return -EINVAL;
	}

	error = device_add_groups(dev, sp->bus->dev_groups);	/* 总线默认属性 */
	if (error)
		goto out_put;

	if (dev->bus->driver_override) {
		error = device_add_group(dev, &driver_override_dev_group);
		if (error)
			goto out_groups;
	}

	error = sysfs_create_link(&sp->devices_kset->kobj, &dev->kobj, dev_name(dev));
	if (error)
		goto out_override;

	error = sysfs_create_link(&dev->kobj, &sp->subsys.kobj, "subsystem");
	if (error)
		goto out_subsys;

	klist_add_tail(&dev->p->knode_bus, &sp->klist_devices);
	return 0;
	/* ... */
}
```

**`bus_to_subsys()` 返回带引用的 `subsys_private`**(`bus.c:60`),因为它要在 `bus_kset->list` 中查找,而 `bus_type` 可能随时被 `bus_unregister()`;这就是 `bus.c` 中到处可见的 `subsys_put(sp)` 的来源。

### 4.6 `bus_for_each_dev()`:安全遍历

`drivers/base/bus.c:369`(节选)

```c
int bus_for_each_dev(const struct bus_type *bus, struct device *start,
		     void *data, device_iter_t fn)
{
	struct subsys_private *sp = bus_to_subsys(bus);
	struct klist_iter i;
	struct device *dev;
	int error = 0;

	if (!sp)
		return -EINVAL;

	klist_iter_init_node(&sp->klist_devices, &i,
			     (start ? &start->p->knode_bus : NULL));
	while (!error && (dev = next_device(&i)))
		error = fn(dev, data);
	klist_iter_exit(&i);
	subsys_put(sp);
	return error;
}
```

`next_device()` 调 `klist_next()`,后者对返回的节点调用 `klist_devices_get()` → `get_device()`,所以回调 `fn()` 中拿到的 `dev` 在本次迭代内是有效的;回调返回非 0 则停止遍历。`bus_find_device()`(`:405`)是同样模式但返回带引用的设备给调用方。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_SYSFS` | kobject 是否创建 sysfs 目录 | `kobject_add_internal()` 中的 `create_dir()` |
| `CONFIG_DEBUG_KOBJECT_RELEASE` | 延迟 1–5 秒释放 kobject,暴露悬空引用 | `lib/kobject.c:702` `kobject_delayed_cleanup()` |
| `CONFIG_DEBUG_TEST_DRIVER_REMOVE` | probe 后立即 remove 再 probe | `really_probe()` 中的 `test_remove` |
| `CONFIG_PM_SLEEP` | `dev_pm_info` 中增加 dpm_list 相关字段、`/sys/.../power/` 属性 | `include/linux/pm.h:666`、`dpm_sysfs_add()` |
| `CONFIG_DEVTMPFS` | 设备号注册时自动创建 `/dev` 节点 | `device_add()` 中的 `devtmpfs_create_node()` |
| `CONFIG_BLOCK` | `is_blockdev()`、`/sys/dev/block` | `drivers/base/base.h`、`devices_init()` |
| `CONFIG_PINCTRL` | probe 前自动 `pinctrl_bind_pins()` | `really_probe()` |
| `CONFIG_IOMMU` / `CONFIG_DMA_OPS` | `iommu_group`、`dma_ops` 字段 | `include/linux/device.h` |
| `CONFIG_NUMA` | `numa_node` 字段与继承父节点逻辑 | `device_add()` 中 `set_dev_node()` |
| `CONFIG_FW_DEVLINK` / 启动参数 `fw_devlink=` | 自动设备链接的严格程度 | `drivers/base/core.c:1728` |

| sysfs 入口 | 作用 |
| ---------- | ---- |
| `/sys/bus/<bus>/drivers_autoprobe` | 关闭自动配对 |
| `/sys/bus/<bus>/drivers_probe` | 写设备名手动 probe |
| `/sys/bus/<bus>/drivers/<drv>/{bind,unbind}` | 写设备名手动绑定/解绑 |
| `/sys/bus/<bus>/uevent` | 写 `add`/`change` 等触发 uevent |
| `/sys/devices/.../driver_override` | 写驱动名强制下次匹配只认该驱动(`platform_match()` 首先检查) |
| `/sys/devices/.../uevent` | 读:显示 ACTION/DEVPATH/SUBSYSTEM/MODALIAS 等环境变量;写:触发 uevent |
| `/sys/devices/.../online`、`offline` | 支持热插拔的总线(CPU/memory/PCI)上下线 |

## 6. 与其他模块的交互

- **kobject/sysfs**:所有对象通过 kobject 暴露到 sysfs,见 [25-sysfs.md](./25-sysfs.md)。
- **绑定与探测**:`bus_probe_device()`、`driver_attach()` 的内部流程,见 [24-driver-bind.md](./24-driver-bind.md)。
- **电源管理**:`device_pm_add()` 把设备加入 `dpm_list`,`/sys/.../power/` 属性,见 [29-driver-pm.md](./29-driver-pm.md)。
- **设备树 / ACPI**:`dev->fwnode` 由枚举层设置,`fw_devlink` 据此建链,见 [27-devicetree.md](./27-devicetree.md)、[28-acpi-enumeration.md](./28-acpi-enumeration.md)。
- **模块系统**:`bus_add_driver()` → `module_add_driver()` 在 `/sys/module/<mod>/drivers/` 下建符号链接,`driver_find()` 也用模块链表。
- **并发**:`device_lock()`(mutex)、`device_links_read_lock()`(SRCU)、`klist`(kref + spinlock)、`bus_notifier`(blocking notifier,调用方可能睡眠)。
- **启动**:`driver_init()` 的调用位置见 [../boot/03-init.md](../boot/03-init.md)。

## 7. 参考资料

- `Documentation/driver-api/driver-model/overview.rst`、`device.rst`、`driver.rst`、`bus.rst` —— 设备模型各对象的设计与 API
- `Documentation/driver-api/driver-model/design-patterns.rst` —— 容器_of、静态设备、动态设备等常见模式
- `Documentation/core-api/kobject.rst` —— kobject/kset/kobj_type 的详细说明
- `Documentation/driver-api/device_link.rst` —— 设备链接(supplier/consumer)的语义与状态机
- 相关文档:
  - [22-driver-overview.md](./22-driver-overview.md) —— 设备驱动整体架构与子模块地图
  - [24-driver-bind.md](./24-driver-bind.md) —— 匹配、探测、延迟探测、异步探测与 devres
  - [25-sysfs.md](./25-sysfs.md) —— kobject、sysfs、kernfs 与 uevent
  - [26-platform.md](./26-platform.md) —— platform 总线如何使用这些对象
