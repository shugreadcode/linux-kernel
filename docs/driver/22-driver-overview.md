# 22 设备驱动整体架构

> **对应源码**:`drivers/base/`(`core.c`、`bus.c`、`dd.c`、`driver.c`、`class.c`、`platform.c`、`devres.c`、`init.c`)、`lib/kobject.c`、`lib/kobject_uevent.c`、`fs/sysfs/`、`fs/kernfs/`、`fs/char_dev.c`、`drivers/of/`、`drivers/acpi/`、`drivers/base/power/`
> **内核版本**:v7.3.9

## 1. 概述

内核支持上千种硬件,而且大部分硬件**不能自我描述**(SoC 上的控制器没有 PCI 那样的枚举能力),内核事先并不知道"有什么设备、在哪、由谁驱动"。设备驱动子系统要解决的就是这个问题:建立一套统一的**设备模型**(device model),把每件硬件抽象成 `struct device`,把每个驱动抽象成 `struct device_driver`,由总线(`struct bus_type`)负责把两者**配对**,配对成功后调用驱动的 `probe()` 完成初始化;再通过 kobject/sysfs 把整个模型**导出到用户态**(`/sys`、uevent、`/dev`),并通过 devres、PM 等机制帮驱动管理资源与电源。

驱动核心(driver core)位于 `drivers/base/`,与具体硬件类型无关;具体的总线(PCI、USB、I2C、SPI)和具体驱动(`drivers/net`、`drivers/gpu` …)都建立在它之上。整个子系统在 `start_kernel()` → `do_basic_setup()` → `driver_init()`(`init/main.c:1470`)中初始化,随后 `do_initcalls()` 逐级运行各总线的 initcall。

本篇是设备驱动子系统的总览,给出分层结构、核心对象、一条完整链路以及各子模块的索引;每个子模块的细节在后续篇章展开。

### 1.1 分层架构

```mermaid
flowchart TD
    U["用户态<br/>open/read/write/ioctl · udev/mdev · /dev · /sys"]
    V["VFS 与系统调用<br/>fs/open.c、fs/read_write.c"]
    C["字符设备层<br/>fs/char_dev.c · drivers/base/map.c · drivers/base/devtmpfs.c"]
    D["驱动核心 drivers/base/<br/>device/driver/bus/class · probe/bind · devres · PM"]
    S["kobject / sysfs / kernfs<br/>lib/kobject.c · lib/kobject_uevent.c · fs/sysfs/ · fs/kernfs/"]
    E["枚举层<br/>drivers/of/(设备树) · drivers/acpi/(ACPI) · PCI/USB/I2C/SPI 等可枚举总线"]
    P["具体设备驱动<br/>drivers/net · drivers/gpu · drivers/tty · drivers/i2c ..."]
    H["硬件"]
    U --> V --> C --> D
    U -. uevent / netlink .-> S
    U -. read/write .-> S
    D --> S
    D --> E
    E --> D
    D --> P
    P --> H
```

| 层 | 职责 | 代表文件 |
| -- | ---- | -------- |
| 用户态接口 | `/dev/<node>` 的 open/read/write/ioctl;`/sys` 下的属性文件;接收 uevent 创建设备节点 | `fs/open.c`、`fs/sysfs/`、`drivers/base/devtmpfs.c` |
| 字符设备层 | 主/次设备号分配、`cdev` 注册、`chrdev_open()` 把 inode 分派到驱动的 `file_operations` | `fs/char_dev.c`、`drivers/base/map.c` |
| 驱动核心 | 设备模型的四种对象及其注册/注销;match/probe/remove;devres;电源管理 | `drivers/base/*.c` |
| kobject/sysfs | 引用计数、对象层次、sysfs 目录/文件、uevent 组播 | `lib/kobject.c`、`fs/sysfs/`、`fs/kernfs/` |
| 枚举层 | 从固件描述(设备树 blob、ACPI 命名空间、PCI 配置空间)中读出设备并创建 `struct device` | `drivers/of/`、`drivers/acpi/`、`drivers/pci/` |
| 具体驱动 | 实现某个硬件的 `probe/remove/read/write/ioctl` | `drivers/<class>/` |

**一个关键约定**:驱动核心只认 `struct device` / `struct device_driver` / `struct bus_type`,不认具体的 `pci_dev`、`usb_interface`、`platform_device`。后者都是把 `struct device` **嵌入**在自身内部,再通过 `container_of()` 换算回来 —— 这是 C 语言实现"继承"的标准手法,也是整个设备模型能统一的根本原因。



## 2. 关键数据结构:总线-设备-驱动-类

| 对象 | 结构体 | 定义位置 | 一句话职责 |
| ---- | ------ | -------- | ---------- |
| kobject | `struct kobject` | `include/linux/kobject.h:64` | 引用计数 + 父子层次 + 对应的 sysfs 目录;所有可导出到 sysfs 的对象的底座 |
| 设备 | `struct device` | `include/linux/device.h:708` | 一件硬件(或一个逻辑设备)在内核中的全部状态:name、parent、bus、driver、devt、of_node/fwnode、power、devres、links |
| 驱动 | `struct device_driver` | `include/linux/device/driver.h:100` | 一类设备的驱动代码:probe/remove/shutdown/suspend/resume 回调、of/acpi 匹配表、PM ops |
| 总线 | `struct bus_type` | `include/linux/device/bus.h:81` | 设备与驱动的"媒人":`match()` 判断能否配对,`probe()` 发起探测,`uevent()` 生成 MODALIAS |
| 类 | `struct class` | `include/linux/device/class.h:50` | 从**功能**角度(而不是拓扑角度)组织设备:`/sys/class/tty`、`/sys/class/block` |
| 固件节点 | `struct fwnode_handle` | `include/linux/fwnode.h` | 设备树节点、ACPI 设备、软件节点(swnode)的统一抽象;`device->fwnode` 指向它 |

### 2.1 `struct device` 中与驱动核心相关的字段

`include/linux/device.h:708`

```c
struct device {
	struct kobject		kobj;		/* 嵌入的 kobject,sysfs 目录由它负责 */
	struct device		*parent;	/* 拓扑上的父设备 */

	struct device_private	*p;		/* 驱动核心私有数据:klist 节点、deferred_probe、dead 标志 */

	const char		*init_name;
	const struct device_type *type;	/* 子类型(如 usb_interface、partitions),影响锁与 PM 回调选择 */
	const struct bus_type	*bus;		/* 所在总线 */
	struct device_driver	*driver;	/* 绑定到的驱动,未绑定时为 NULL */
	void			*platform_data;
	void			*driver_data;	/* dev_set_drvdata()/dev_get_drvdata() */
	struct mutex		mutex;		/* device_lock():保护 driver 字段的读写与 probe/remove 串行化 */

	struct dev_links_info	links;		/* supplier/consumer 设备链接 */
	struct dev_pm_info	power;		/* 运行时/系统电源管理状态 */
	struct dev_pm_domain	*pm_domain;	/* 电源域(如 Rockchip/Exynos 的 PM domain) */
	/* ... DMA 相关字段 ... */
	struct device_node	*of_node;	/* 关联的设备树节点 */
	struct fwnode_handle	*fwnode;	/* 关联的固件节点(可能是 of_node、ACPI 或 swnode) */
	dev_t			devt;		/* 设备号;非 0 时在 sysfs 创建 "dev" 文件并创建 /dev 节点 */
	spinlock_t		devres_lock;
	struct list_head	devres_head;	/* devres(托管资源)链表 */
	const struct class	*class;
	const struct attribute_group **groups;	/* 设备的默认 sysfs 属性组 */
	void (*release)(struct device *dev);	/* 引用计数归零时的释放函数,**必须**提供 */
	struct iommu_group	*iommu_group;
	struct dev_iommu	*iommu;
	/* ... */
};
```

几个要点:

- **`kobj` 是第一个成员**,所以 `&dev->kobj == (struct kobject *)dev`,`kobj_to_dev()` 用 `container_of_const()` 还原;
- **`driver` 字段只在持有 `device_lock(dev)` 时写入**(`device_set_driver()`,`drivers/base/base.h:204`),`__device_attach()` 等函数都依赖这把锁来串行化 probe/remove;
- **`release` 不能为空**:引用计数归零时 `device_release()`(`drivers/base/core.c:2616`)按 `dev->release` → `dev->type->release` → `dev->class->dev_release` 的顺序查找,都找不到就 `WARN()` 并泄漏内存;
- **`devt` 非 0** 才会创建 `/sys/.../dev` 文件、`/sys/dev/char/<major>:<minor>` 链接以及 devtmpfs 节点。

### 2.2 `struct device_driver`:驱动的通用部分

`include/linux/device/driver.h:100`

```c
struct device_driver {
	const char		*name;		/* 在总线内唯一;也用于 module_autoalias */
	const struct bus_type	*bus;
	struct module		*owner;		/* 所属模块,用于 refcount 与 autoload */
	bool suppress_bind_attrs;		/* 不在 sysfs 暴露 bind/unbind */
	enum probe_type probe_type;		/* PROBE_DEFAULT_STRATEGY / PROBE_PREFER_ASYNCHRONOUS / PROBE_FORCE_SYNCHRONOUS */

	const struct of_device_id	*of_match_table;	/* 设备树匹配表 */
	const struct acpi_device_id	*acpi_match_table;	/* ACPI 匹配表 */

	int (*probe) (struct device *dev);
	int (*remove) (struct device *dev);
	void (*shutdown) (struct device *dev);
	int (*suspend) (struct device *dev, pm_message_t state);
	int (*resume) (struct device *dev);
	const struct attribute_group *const *groups;	/* 驱动自身的 sysfs 属性 */
	const struct attribute_group *const *dev_groups;	/* 绑定后加到每个设备上的属性 */
	const struct dev_pm_ops	*pm;		/* 电源管理回调表 */
	void (*coredump) (struct device *dev);
	struct driver_private *p;			/* 驱动核心私有数据 */
};
```

**`bus->probe` 与 `drv->probe` 二选一**:现代总线(如 platform)实现 `bus_type.probe()`,由它再调用 `drv->probe()`;`driver_register()` 在两者同时存在时会警告(`drivers/base/driver.c:162`)。

### 2.3 四种对象的关系

```mermaid
classDiagram
    class kobject {
        +const char *name
        +struct kobject *parent
        +struct kset *kset
        +struct kernfs_node *sd
        +struct kref kref
    }
    class device {
        +struct kobject kobj
        +struct device *parent
        +const struct bus_type *bus
        +struct device_driver *driver
        +dev_t devt
        +struct fwnode_handle *fwnode
    }
    class device_driver {
        +const char *name
        +const struct bus_type *bus
        +probe()
        +remove()
        +shutdown()
        +of_match_table acpi_match_table
        +const struct dev_pm_ops *pm
    }
    class bus_type {
        +const char *name
        +match(dev, drv)
        +probe(dev)
        +remove(dev)
        +uevent(dev, env)
        +dma_configure(dev)
    }
    class class {
        +const char *name
        +dev_uevent(dev, env)
        +devnode(dev, mode)
        +const struct dev_pm_ops *pm
    }
    kobject <.. device : 嵌入
    bus_type <-- device : bus
    device_driver --> bus_type : bus
    device --> device_driver : driver(绑定后)
    class <-- device : class
    bus_type ..> subsys_private : p(核心私有)
    class ..> subsys_private : p(核心私有)
    device_driver ..> driver_private : p
```

`subsys_private`(`drivers/base/base.h:43`)、`driver_private`(`:80`)、`device_private`(`:112`)是驱动核心的私有数据,分别挂在 `bus_type`/`class`、`device_driver`、`device` 上。它们由 `kzalloc_obj()` 分配,存放 kset、klist、notifier 链表等**不能静态初始化**的内容,使得 `bus_type`、`class` 可以放在 `const` 只读数据段。

## 3. 核心流程:从设备树节点到 `/dev` 节点

以一个 SoC 上的 I2C 控制器驱动为例,走一遍从启动到用户态可用的全过程:

```mermaid
sequenceDiagram
    participant FW as 固件(bootloader 传入 DTB)
    participant OF as drivers/of
    participant CORE as drivers/base
    participant DRV as 驱动(i2c controller)
    participant SYS as sysfs / devtmpfs
    participant U as udev / 用户态

    Note over FW,OF: 启动早期
    FW->>OF: initial_boot_params 指向 FDT blob
    OF->>OF: unflatten_device_tree() 展开为 device_node 树
    Note over OF,CORE: do_basic_setup() → driver_init()
    CORE->>CORE: devices_init()/buses_init()/classes_init()<br/>platform_bus_init()
    Note over OF,CORE: do_initcalls():arch_initcall_sync
    OF->>CORE: of_platform_default_populate()
    CORE->>CORE: platform_device_register_full() → device_add()
    CORE->>CORE: bus_add_device() → bus_probe_device()
    Note over CORE: 此时无驱动匹配,设备"挂起等待"
    CORE->>SYS: kobject_uevent(KOBJ_ADD) + devtmpfs_create_node()
    SYS->>U: /sys/devices/platform/xxx 出现
    Note over U,CORE: 驱动被 modprobe 或已 built-in(module_init 级)
    U->>CORE: driver_register(&i2c_driver)
    CORE->>CORE: bus_add_driver() → driver_attach()
    CORE->>CORE: platform_match()(of_match_table 命中)
    CORE->>CORE: driver_probe_device() → really_probe()
    CORE->>DRV: drv->probe(dev)
    DRV-->>CORE: 0(成功)/ -EPROBE_DEFER(依赖未就绪)
    CORE->>SYS: driver_sysfs_add():/sys/bus/platform/drivers/xxx → 设备的符号链接
    CORE->>U: kobject_uevent(KOBJ_BIND)
    Note over DRV,U: 驱动内部:alloc_chrdev_region + cdev_add + device_create
    DRV->>SYS: device_create() → 带 devt 的 device
    SYS->>U: /dev/i2c-N 节点 + uevent(add)
```

这条链路涉及的所有函数都在本系列的后续篇章里逐一展开:

| 步骤 | 关键函数 | 所在篇章 |
| ---- | -------- | -------- |
| 展开 DTB | `unflatten_device_tree()`(`drivers/of/fdt.c:1282`) | [27-devicetree.md](./27-devicetree.md) |
| 从 DT 创建 platform 设备 | `of_platform_populate()` → `of_platform_bus_create()` → `platform_device_register_full()` | [26-platform.md](./26-platform.md)、[27-devicetree.md](./27-devicetree.md) |
| 注册设备 | `device_register()` → `device_initialize()` + `device_add()` | [23-driver-model.md](./23-driver-model.md) |
| 创建 sysfs 目录 | `kobject_add()` → `sysfs_create_dir_ns()` | [25-sysfs.md](./25-sysfs.md) |
| 注册驱动并匹配 | `driver_register()` → `bus_add_driver()` → `driver_attach()` → `platform_match()` | [23-driver-model.md](./23-driver-model.md)、[24-driver-bind.md](./24-driver-bind.md) |
| 探测 | `driver_probe_device()` → `__driver_probe_device()` → `really_probe()` → `call_driver_probe()` | [24-driver-bind.md](./24-driver-bind.md) |
| 托管资源 | `devm_kmalloc()` 等 | [24-driver-bind.md](./24-driver-bind.md) |
| ACPI 路径 | `acpi_scan_init()` → `acpi_bus_scan()` → `acpi_create_platform_device()` | [28-acpi-enumeration.md](./28-acpi-enumeration.md) |
| 系统睡眠 / 运行时 PM | `dpm_suspend()` / `pm_runtime_get()` | [29-driver-pm.md](./29-driver-pm.md) |
| 字符设备接口 | `alloc_chrdev_region()` → `cdev_add()` → `chrdev_open()` | [30-chardev.md](./30-chardev.md) |

### 3.1 初始化顺序

驱动核心的初始化分三个阶段:

**阶段一:`driver_init()`**(`drivers/base/init.c:21`,由 `do_basic_setup()` 调用),代码见第 4 节。

**阶段二:`do_initcalls()` 按级别运行**

| 级别 | 典型内容 |
| ---- | -------- |
| `early` / `pure` / `core` | 架构相关总线 early 初始化 |
| `postcore` | `devlink_class_init()`(`drivers/base/core.c:735`)创建 `/sys/class/devlink` |
| `arch_initcall_sync` | `of_platform_default_populate_init()`(`drivers/of/platform.c:501`):从设备树创建所有 platform 设备 |
| `subsys_initcall` | PCI、USB、I2C、SPI 等总线注册 + 枚举 |
| `fs_initcall` | 各类驱动注册(`module_init()` 在 built-in 时展开为 `device_initcall`) |
| `late_initcall` | `deferred_probe_initcall()`(`drivers/base/dd.c:341`):启用延迟探测重试队列,启动超时定时器 |

ACPI 的初始化更早:`acpi_early_init()` 在 `start_kernel()` 中(`init/main.c:1165`)解析表,`acpi_subsystem_init()`(`init/main.c:1198`)→ `acpi_bus_init()` → `acpi_scan_init()` 遍历命名空间。

**阶段三:运行期热插拔**。设备出现时由总线驱动调用 `device_add()`;驱动加载时调用 `driver_register()`。两边都会尝试匹配,匹配与探测的细节见 [24-driver-bind.md](./24-driver-bind.md)。

## 4. 关键代码走读:`driver_init()`

`drivers/base/init.c:21`

```c
void __init driver_init(void)
{
	/* These are the core pieces */
	bdi_init(&noop_backing_dev_info);
	devtmpfs_init();	/* 启动 devtmpfs 守护线程 */
	devices_init();		/* /sys/devices kset、/sys/dev/{block,char} */
	buses_init();		/* /sys/bus kset、/sys/devices/system kset */
	classes_init();		/* /sys/class kset */
	firmware_init();	/* /sys/firmware */
	hypervisor_init();

	/* These are also core pieces, but must come after the core core pieces. */
	faux_bus_init();	/* faux 总线(由 fwnode 直接创建设备的轻量总线) */
	of_core_init();		/* /sys/firmware/devicetree */
	software_node_init();
	platform_bus_init();	/* 注册 platform_bus 设备与 platform_bus_type */
	auxiliary_bus_init();
	/* ... cpu/node/memory/container 设备 ... */
}
```

`devices_init()`(`drivers/base/core.c:4216`)创建 `devices_kset`(即 `/sys/devices`),所有没有显式 parent 的设备都会挂到它下面;`buses_init()`(`drivers/base/bus.c:1487`)创建 `/sys/bus`;`classes_init()`(`drivers/base/class.c:648`)创建 `/sys/class`。三者都是 kset,后面每注册一个 bus/class 就在对应 kset 下多一个目录。

## 5. 配置与开关

| Kconfig | 作用 | 影响点 |
| ------- | ---- | ------ |
| `CONFIG_SYSFS` | 启用 sysfs;关闭后 `kobject_add()` 不再创建目录,uevent 仍可发送 | `fs/sysfs/Kconfig` |
| `CONFIG_DEVTMPFS` | 内核自动维护 `/dev` 下的设备节点 | `drivers/base/devtmpfs.c`;`device_add()` 中的 `devtmpfs_create_node()` |
| `CONFIG_DEVTMPFS_MOUNT` | 挂载根文件系统后自动把 devtmpfs 挂到 `/dev` | `init/do_mounts.c:484` |
| `CONFIG_UEVENT_HELPER` | 允许通过 `/sys/kernel/uevent_helper` 指定用户态 helper(现代系统用 netlink,通常关闭) | `lib/kobject_uevent.c` 末尾的 `call_usermodehelper_exec()` |
| `CONFIG_MODULES` | 支持模块;影响 deferred probe 超时默认值与 `driver_deferred_probe_check_state()` 语义 | `drivers/base/dd.c:286` |
| `CONFIG_DRIVER_DEFERRED_PROBE_TIMEOUT` | `deferred_probe_timeout` 的默认值(有模块时 10 秒,否则 0) | `drivers/base/Kconfig:76` |
| `CONFIG_DEBUG_TEST_DRIVER_REMOVE` | probe 成功后立刻 remove 再重新 probe,用于测试驱动 remove 路径 | `really_probe()` 中的 `test_remove` |
| `CONFIG_DEBUG_KOBJECT_RELEASE` | 延迟释放 kobject 以暴露 use-after-free | `lib/kobject.c:702` |
| `CONFIG_OF` / `CONFIG_OF_EARLY_FLATTREE` | 设备树支持 / 启动早期展开 DTB | `drivers/of/` |
| `CONFIG_ACPI` | ACPI 支持 | `drivers/acpi/` |
| `CONFIG_PM` / `CONFIG_PM_SLEEP` | 运行时 PM / 系统睡眠支持 | `drivers/base/power/` |
| `CONFIG_AUXILIARY_BUS` | auxiliary 总线 | `drivers/base/auxiliary.c` |
| `CONFIG_SYS_HYPERVISOR` | 在 `/sys/hypervisor` 暴露 hypervisor 信息 | `drivers/base/hypervisor.c` |

| 启动参数 | 作用 |
| -------- | ---- |
| `deferred_probe_timeout=<秒>` | 延迟探测超时;超时后仍 pending 的设备放弃等待并打印 `deferred probe pending:` 警告(`drivers/base/dd.c:263`) |
| `driver_async_probe=<drv1,drv2>` / `*` | 强制指定驱动异步探测(`drivers/base/dd.c:925`) |
| `initcall_debug` | 打印每个 probe 的耗时(`really_probe_debug()`,`drivers/base/dd.c:781`) |
| `fw_devlink=<off/permissive/enabled/strict>` | 固件设备链接的严格程度:让 DT/ACPI 中声明的依赖关系阻止 consumer 先于 supplier probe(`drivers/base/core.c:1728`) |

调试入口:

| 路径 | 内容 |
| ---- | ---- |
| `/sys/kernel/debug/devices_deferred` | 延迟探测队列中的设备及其原因(`drivers/base/dd.c:245`) |
| `/sys/bus/<bus>/drivers_probe` | 写入设备名触发手动 probe(`drivers/base/bus.c:309`) |
| `/sys/bus/<bus>/drivers_autoprobe` | 关闭后新设备/驱动不再自动配对 |
| `/sys/bus/<bus>/drivers/<drv>/{bind,unbind}` | 手动绑定/解绑(`drivers/base/bus.c:235`、`:258`) |
| `/proc/devices` | 已注册的字符/块设备号(`fs/char_dev.c:52`) |

## 6. 子模块地图

`drivers/base/` 下的文件按职责分组如下(只列本系列涉及的部分):

| 子模块 | 职责 | 关键源码 | 文档 |
| ------ | ---- | -------- | ---- |
| **设备模型核心** | `device`/`driver`/`bus`/`class` 四种对象的注册、注销、引用计数、父子关系、device link | `drivers/base/core.c`、`bus.c`、`driver.c`、`class.c`、`init.c`、`base.h` | [23-driver-model.md](./23-driver-model.md) |
| **绑定与探测** | 总线 match → probe 的完整流程、deferred probe、异步 probe、手动 bind/unbind、devres 托管资源 | `drivers/base/dd.c`、`devres.c` | [24-driver-bind.md](./24-driver-bind.md) |
| **kobject 与 sysfs** | 对象层次与引用计数、sysfs 目录/属性/符号链接、kernfs、uevent 组播 | `lib/kobject.c`、`lib/kobject_uevent.c`、`fs/sysfs/`、`fs/kernfs/` | [25-sysfs.md](./25-sysfs.md) |
| **platform 总线** | 不可枚举设备的伪总线:资源(`struct resource`)声明与获取、`platform_device`/`platform_driver` | `drivers/base/platform.c`、`include/linux/platform_device.h`、`kernel/resource.c` | [26-platform.md](./26-platform.md) |
| **设备树** | FDT blob 展开、`device_node` 树、属性解析、`of_platform_populate()` 创建设备、`of_match_device()` | `drivers/of/`、`include/linux/of.h` | [27-devicetree.md](./27-devicetree.md) |
| **ACPI 枚举** | ACPI 命名空间遍历、`acpi_device` 创建、`_HID`/`_CID` 匹配、转换为 platform 设备 | `drivers/acpi/scan.c`、`bus.c`、`acpi_platform.c`、`resource.c` | [28-acpi-enumeration.md](./28-acpi-enumeration.md) |
| **设备电源管理** | 系统睡眠(`suspend/resume`)、运行时 PM(`pm_runtime_get/put`)、唤醒源、PM QoS | `drivers/base/power/` | [29-driver-pm.md](./29-driver-pm.md) |
| **字符设备** | 主/次设备号、`cdev`、`chrdev_open()` 分派、devtmpfs | `fs/char_dev.c`、`drivers/base/map.c`、`drivers/base/devtmpfs.c` | [30-chardev.md](./30-chardev.md) |

### 6.1 其他驱动支撑框架(本系列不单独展开)

| 框架 | 用途 | 源码 |
| ---- | ---- | ---- |
| auxiliary bus | 一个设备拆成多个子设备、由不同驱动分别驱动的轻量级总线 | `drivers/base/auxiliary.c` |
| component framework | 多个组件(如显示控制器 + 编码器)全部就绪后由 master 统一 bind | `drivers/base/component.c` |
| software node(swnode) | 由 C 代码(而非固件)描述设备属性,常与 `property_entry` 一起给无 DT 平台的设备提供属性 | `drivers/base/swnode.c`、`property.c` |
| regmap | 寄存器访问抽象(I2C/SPI/MMIO 统一 API) | `drivers/base/regmap/` |
| devcoredump | 驱动崩溃时生成 dump 到 `/sys/class/devcoredump/` | `drivers/base/devcoredump.c` |
| cpu/node/memory/container | 把 CPU、NUMA 节点、内存条、容器也建模成 `struct device` | `drivers/base/cpu.c`、`node.c`、`memory.c`、`container.c` |
| firmware loader | 内核固件加载(`request_firmware()`) | `drivers/base/firmware_loader/` |

模块本身的加载(`init_module` 系统调用、`load_module()`、`module_init()` 展开)属于 `kernel/module/`,与 Kbuild 相关内容见 [../build/01-build.md](../build/01-build.md)。

## 7. 与其他模块的交互

- **VFS 与系统调用**:用户态对 `/dev` 节点的 `open()` 最终走到 `chrdev_open()` 换成驱动的 `file_operations`;对 `/sys` 文件的读写走 kernfs → `sysfs_ops->show/store`。见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md)、[30-chardev.md](./30-chardev.md)。
- **中断**:驱动的 `probe()` 通过 `request_irq()`/`platform_get_irq()` 注册中断处理,见 [../interrupt/07-irq.md](../interrupt/07-irq.md);设备树中的 `interrupts` 属性由 `of_irq_get()`(`drivers/of/irq.c:528`)解析成 Linux IRQ 号。
- **内存管理**:`devm_kmalloc()` 基于 `kmalloc`/SLUB;DMA 缓冲区通过 dma-mapping API(`kernel/dma/`)分配;IOMMU 域由 `device_add()` → `bus->dma_configure()` 配置。见 [../memory/13-mm-slub.md](../memory/13-mm-slub.md)。
- **并发同步**:`device_lock()` 是 mutex,保护 `dev->driver`;`device_links_read_lock()` 基于 SRCU;kobject 引用计数基于 kref。见 [../sync/19-lock.md](../sync/19-lock.md)、[../sync/20-rcu.md](../sync/20-rcu.md)。
- **工作队列**:延迟探测、异步 probe、设备链接删除、runtime PM 都使用 workqueue(`system_dfl_wq`、`system_percpu_wq`、`pm_wq`)。见 [../sync/21-workqueue.md](../sync/21-workqueue.md)。
- **启动流程**:初始化入口见 [../boot/03-init.md](../boot/03-init.md);架构相关的设备树传入方式见 [../arch/arm64/00-boot.md](../arch/arm64/00-boot.md)、[../arch/riscv/00-boot.md](../arch/riscv/00-boot.md)。
- **用户态**:udev/mdev 监听 `NETLINK_KOBJECT_UEVENT`,根据 `MODALIAS=` 自动 modprobe 对应模块,并根据 `/sys/.../uevent` 中的 `DEVNAME=`、`MAJOR=`、`MINOR=` 创建设备节点(或由 devtmpfs 直接创建)。

## 8. 参考资料

- `Documentation/driver-api/driver-model/overview.rst` —— 设备模型官方概览
- `Documentation/driver-api/driver-model/binding.rst` —— 驱动绑定与 unbind 的 sysfs 接口
- `Documentation/driver-api/driver-model/device.rst`、`driver.rst`、`bus.rst`、`platform.rst`、`devres.rst` —— 各对象的 API 说明
- `Documentation/core-api/kobject.rst` —— kobject 的设计原理(必读)
- `Documentation/filesystems/sysfs.rst` —— sysfs 属性的写法约定
- `Documentation/devicetree/usage-model.rst` —— 设备树在内核中的使用模型(驱动如何通过 OF API 获取资源)
- `Documentation/devicetree/kernel-api.rst` —— OF 内核 API 参考
- `Documentation/power/runtime_pm.rst`、`Documentation/power/swsusp.rst` —— 运行时 PM 与系统睡眠
- `Documentation/admin-guide/acpi/` —— ACPI 枚举与 SSDT overlay
- 相关文档(本系列):
  - [23-driver-model.md](./23-driver-model.md) —— 设备模型核心:四种对象及其注册、注销、引用计数
  - [24-driver-bind.md](./24-driver-bind.md) —— 匹配、探测、延迟探测、异步探测与 devres
  - [25-sysfs.md](./25-sysfs.md) —— kobject、sysfs、kernfs 与 uevent
  - [26-platform.md](./26-platform.md) —— platform 总线与资源管理
  - [27-devicetree.md](./27-devicetree.md) —— 设备树:展开、属性、`of_platform_populate()`
  - [28-acpi-enumeration.md](./28-acpi-enumeration.md) —— ACPI 命名空间枚举
  - [29-driver-pm.md](./29-driver-pm.md) —— 设备电源管理
  - [30-chardev.md](./30-chardev.md) —— 字符设备与设备号
