# 28 ACPI 枚举

> **对应源码**:`drivers/acpi/scan.c`、`drivers/acpi/bus.c`、`drivers/acpi/glue.c`、`drivers/acpi/acpi_platform.c`、`drivers/acpi/resource.c`、`drivers/acpi/property.c`、`drivers/acpi/osl.c`、`include/linux/acpi.h`、`include/acpi/acpi_bus.h`、`include/acpi/actbl.h`、`include/linux/device-id/acpi.h`
> **内核版本**:v7.3.9

## 1. 概述

ACPI(Advanced Configuration and Power Interface)是 x86 和 arm64(SBBR)平台上固件与内核之间的接口。与设备树的纯静态描述不同,ACPI 由一组**表**(DSDT、SSDT、FADT、MADT、MCFG …)组成,表中除了被动的数据,还可以包含 **AML 方法**(如 `_CRS` 返回当前资源、`_STA` 返回设备状态),由内核内置的 ACPICA 解释器执行。

枚举(enumeration)指的是:**遍历 ACPI 命名空间,为每个设备对象创建 `struct acpi_device`,再把其中"普通设备"转换为驱动核心认识的 `struct platform_device`**,让现有的 platform 驱动能同时支持 DT 和 ACPI。本文聚焦这条枚举链路;AML 解释、电源管理(S 状态)、热插拔通知只做简要说明。

在本版本中有一个重要的架构事实:`struct acpi_driver` 已经不存在,`acpi_bus_type.match()` 恒返回 0(`drivers/acpi/bus.c:1123`)—— **没有任何驱动通过驱动核心直接绑定到 `acpi_device` 上**。ACPI 设备的驱动分两类:

| 类别 | 机制 | 例子 |
| ---- | ---- | ---- |
| 普通设备 | 转换为 `platform_device`,由 platform 驱动通过 `acpi_match_table` 匹配 | I2C 控制器、GPIO 控制器、LPSS、Serial |
| 特殊设备类 | 由 `struct acpi_scan_handler` 在枚举阶段接管,自己创建对应子系统(PCI、CPU、内存、PNP、容器…)的设备 | PCI 根桥(`acpi_pci_root_init()`)、处理器(`acpi_processor_init()`)、PNP(`acpi_pnp_init()`) |

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct acpi_device` | 命名空间中一个设备对象的内核表示 | `include/acpi/acpi_bus.h:445` |
| `struct acpi_device_pnp` | 标识信息:`bus_id`、`_ADR`、`_UID`、`_HID`/`_CID`/`_CLS` 列表 | `include/acpi/acpi_bus.h:228` |
| `struct acpi_hardware_id` | 一个 `_HID`/`_CID` 字符串 | `include/acpi/acpi_bus.h` |
| `struct acpi_scan_handler` | 特殊设备类的枚举处理器:`ids`、`match`、`attach`、`detach`、`bind`/`unbind` | `include/acpi/acpi_bus.h:139` |
| `struct acpi_device_id` | 驱动的 ACPI 匹配表项 | `include/linux/device-id/acpi.h:12` |
| `struct acpi_resource` | `_CRS` 返回的一项资源 | `include/acpi/actbl.h` |
| `acpi_bus_type` | `acpi_device` 所在的总线(仅用于模型层次,不做匹配) | `drivers/acpi/bus.c:1133` |
| `acpi_root` | 命名空间根 `\_SB_` 对应的 `acpi_device` | `drivers/acpi/scan.c` |
| `physical_node_list` | 一个 ACPI 设备关联的多个物理设备 | `include/acpi/acpi_bus.h`(`acpi_device` 内) |

### 2.1 `struct acpi_device`

`include/acpi/acpi_bus.h:445`(节选)

```c
struct acpi_device {
	u32 pld_crc;
	int device_type;			/* ACPI_BUS_TYPE_DEVICE / PROCESSOR / THERMAL / POWER / ... */
	acpi_handle handle;			/* ACPICA 命名空间句柄;固定硬件(电源按钮)为 NULL */
	struct fwnode_handle fwnode;		/* 嵌入的固件节点抽象 */
	struct list_head wakeup_list;
	struct acpi_device_status status;	/* _STA 的结果:present/functional/enabled */
	struct acpi_device_flags flags;		/* visited、initialized、enumeration_by_parent ... */
	struct acpi_device_pnp pnp;		/* 标识信息 */
	struct acpi_device_power power;		/* 电源状态与资源 */
	struct acpi_device_wakeup wakeup;
	struct acpi_device_perf performance;
	struct acpi_device_dir dir;
	struct acpi_device_data data;		/* _DSD 属性、of_compatible */
	struct acpi_scan_handler *handler;	/* 接管该设备的扫描处理器,普通设备为 NULL */
	struct acpi_hotplug_context *hp;
	struct acpi_device_software_nodes *swnodes;
	const struct acpi_gpio_mapping *driver_gpios;
	void *driver_data;
	struct device dev;			/* 嵌入的通用设备,bus = &acpi_bus_type */
	unsigned int physical_node_count;	/* 关联的物理设备数 */
	unsigned int dep_unmet;			/* 未满足的 _DEP 依赖数 */
	struct list_head physical_node_list;
	struct mutex physical_node_lock;
	void (*remove)(struct acpi_device *);
};
```

### 2.2 `struct acpi_device_pnp` 与 `struct acpi_device_id`

`include/acpi/acpi_bus.h:228`、`include/linux/device-id/acpi.h:12`

```c
struct acpi_device_pnp {
	acpi_bus_id bus_id;		/* 命名空间中的 4 字符名,如 "I2C0"、"GPO0" */
	int instance_no;		/* 同名对象的实例号 */
	struct acpi_pnp_type type;	/* platform_id / bus_address / backlight 等标志 */
	acpi_bus_address bus_address;	/* _ADR */
	char *unique_id;		/* _UID */
	struct list_head ids;		/* _HID 和 _CIDs(每项 struct acpi_hardware_id) */
};

#define ACPI_ID_LEN	16

struct acpi_device_id {
	__u8 id[ACPI_ID_LEN];		/* "ACME0001" 这样的 HID/CID,或 "ACPI000C" */
	kernel_ulong_t driver_data;	/* 命中后由 acpi_device_get_match_data() 返回 */
	__u32 cls;			/* PCI 定义的 class code(用 ACPI_DEVICE_CLASS() 填) */
	__u32 cls_msk;			/* class 掩码 */
};
```

### 2.3 `struct acpi_scan_handler`

`include/acpi/acpi_bus.h:139`

```c
struct acpi_scan_handler {
	struct list_head list_node;
	const struct acpi_device_id *ids;	/* 处理器负责的 HID 列表 */
	bool (*match)(const char *idstr, const struct acpi_device_id **matchid);
	int (*attach)(struct acpi_device *dev, const struct acpi_device_id *id);	/* 返回 1 表示已处理 */
	void (*detach)(struct acpi_device *dev);
	void (*post_eject)(struct acpi_device *dev);
	void (*bind)(struct device *phys_dev);	/* 物理设备(如 pci_dev)绑定时回调 */
	void (*unbind)(struct device *phys_dev);
	struct acpi_hotplug_profile hotplug;
};
```

`acpi_scan_init()`(`drivers/acpi/scan.c:2896`)在遍历命名空间之前先注册各子系统 的 handler:`acpi_pci_root_init()`、`acpi_processor_init()`、`acpi_pnp_init()`、`acpi_memory_hotplug_init()`、`acpi_container_init()` …,最后 `acpi_scan_add_handler(&generic_device_handler)`。

## 3. 核心流程

### 3.1 初始化与表加载

```mermaid
flowchart TD
    FW["固件:RSDP → XSDT → DSDT/SSDT/FADT/MADT"]
    EARLY["start_kernel():acpi_early_init()<br/>init/main.c:1165"]
    TBL["acpi_table_init() → acpi_os_initialize()<br/>扫描 RSDP/XSDT,映射各表"]
    BUSINIT["acpi_bus_init()<br/>drivers/acpi/bus.c:1366"]
    LOAD["acpi_load_tables():解析 DSDT/SSDT 为 AML 字节码"]
    OSPM["acpi_enable_subsystem():初始化事件、GPE、EC 等基础设施"]
    REG["bus_register(&acpi_bus_type)<br/>bus.c:1454"]
    SCAN["acpi_scan_init()<br/>bus.c:1499 → scan.c:2896"]
    HANDLERS["注册 scan handler:PCI root、processor、PNP、memory、container、LPSS、APD、CMOS RTC、watchdog、generic"]
    WALK["acpi_bus_scan(ACPI_ROOT_OBJECT)<br/>scan.c:2798"]
    SYSINIT["start_kernel():acpi_subsystem_init()<br/>init/main.c:1198 → acpi_enable_subsystem(剩余部分)"]
    FW --> EARLY --> TBL --> BUSINIT --> LOAD --> OSPM --> REG --> SCAN --> HANDLERS --> WALK
    WALK --> SYSINIT
```

### 3.2 `acpi_bus_scan()`:两遍遍历命名空间

`drivers/acpi/scan.c:2798`

```c
int acpi_bus_scan(acpi_handle handle)
{
	struct acpi_device *device = NULL;

	/* Pass 1: Avoid enumerating devices with missing dependencies. */
	if (ACPI_SUCCESS(acpi_bus_check_add(handle, true, &device)))
		acpi_walk_namespace(ACPI_TYPE_ANY, handle, ACPI_UINT32_MAX,
				    acpi_bus_check_add_1, NULL, NULL,
				    (void **)&device);

	if (!device)
		return -ENODEV;

	acpi_mipi_scan_crs_csi2();
	acpi_mipi_init_crs_csi2_swnodes();

	acpi_bus_attach(device, (void *)true);		/* 第一遍 attach */

	/* Pass 2: Enumerate all of the remaining devices. */
	acpi_scan_postponed();

	acpi_mipi_crs_csi2_cleanup();

	return 0;
}
```

- **Pass 1** 只创建 `_DEP` 依赖都已满足的设备(`acpi_bus_check_add(handle, first_pass=true, ...)`),然后 `acpi_bus_attach()` 处理它们;
- **Pass 2** `acpi_scan_postponed()` 处理因 `_DEP` 而被推迟的设备 —— 这样 supplier(如 OperationRegion 所在的设备)总是先于 consumer 被枚举。

每个命名空间对象经 `acpi_bus_check_add_1()`(`:2256`)→ `acpi_add_single_object()`(`:1931`)创建 `struct acpi_device`:

| 步骤 | 函数 | 做什么 |
| ---- | ---- | ------ |
| 分配与初始化 | `acpi_init_device_object()`(`:1876`) | 设置 `device_type`、`handle`、`dev.bus = &acpi_bus_type`、`fwnode` |
| 状态 | `acpi_scan_init_status()`(`:1925`) | 执行 `_STA`,填 `status.present/functional/enabled` |
| 电源/唤醒标志 | `acpi_bus_get_power_flags()`、`acpi_bus_get_wakeup_device_flags()` | 执行 `_PRW` 等 |
| 依赖 | `acpi_scan_dep_init()`(`:1904`) | 解析 `_DEP` 操作区域依赖,填 `dep_unmet` |
| 加入命名空间 | `acpi_tie_acpi_dev()` | 以 handle 为键放入 `acpi_device` 哈希表(`acpi_fetch_acpi_dev()` 可查) |
| 注册设备 | `acpi_device_add()`(`:806`) | 分配 `bus_id`(如 `LNXSYBUS:00`)、设置父子关系、`device_add()` |

### 3.3 `acpi_bus_attach()`:为每个设备决定去向

`drivers/acpi/scan.c:2406`(节选)

```c
static int acpi_bus_attach(struct acpi_device *device, void *first_pass)
{
	bool skip = !first_pass && device->flags.visited;
	/* ... */

	device->flags.initialized = true;

	acpi_bus_get_status(device);
	/* ... PCI companion 检查 ... */
	if (!acpi_dev_ready_for_enumeration(device)) {
		acpi_device_clear_enumerated(device);
		return 0;
	}

	if (device->handler)
		goto ok;

	acpi_ec_register_opregions(device);
	acpi_bus_init_power(device);

	if (device->flags.visited)
		goto ok;

	ret = acpi_scan_attach_handler(device);		/* 1. 尝试 scan handler */
	if (ret < 0)
		return 0;

	if (ret > 0 && !device->flags.enumeration_by_parent) {
		acpi_device_set_enumerated(device);
		goto ok;				/* handler 已接管 */
	}

	if (device->pnp.type.platform_id || device->pnp.type.backlight ||
	    device->flags.enumeration_by_parent)
		acpi_default_enumeration(device);	/* 2. 普通设备 → platform_device */
	else
		acpi_device_set_enumerated(device);	/* 3. 纯命名空间对象,不创建设备 */

ok:
	acpi_dev_for_each_child(device, acpi_bus_attach, first_pass);	/* 递归子节点 */
	/* ... hotplug notify_online ... */
	return 0;
}
```

`acpi_scan_attach_handler()`(`:2377`)遍历设备的每个 HID,查 `acpi_scan_handlers` 列表(`acpi_scan_match_handler()`),命中则调用 `handler->attach()`;返回 1 表示该设备已由处理器创建为其他子系统的设备(如 PCI host bridge),不再创建 platform 设备。

`acpi_default_enumeration()`(`:2315`)处理剩下的:

```c
static void acpi_default_enumeration(struct acpi_device *device)
{
	if (device->flags.enumeration_by_parent) {	/* 由父设备驱动枚举(如 I2C/SPI 从设备) */
		blocking_notifier_call_chain(&acpi_reconfig_chain,
					     ACPI_RECONFIG_DEVICE_ADD, device);
		return;
	}
	if (match_string(acpi_system_dev_ids, -1, acpi_device_hid(device)) >= 0) {
		/* PNPN0C01/PNP0C02 等系统资源设备:不建设备,但延后保留其 _CRS 资源 */
		sd = kmalloc_obj(*sd);
		if (sd) {
			sd->adev = device;
			list_add_tail(&sd->node, &acpi_scan_system_dev_list);
		}
	} else if (device->pnp.type.backlight) {
		acpi_create_video_bus_device(device, parent);	/* 背光/视频设备 */
	} else {
		/* For a regular device object, create a platform device. */
		acpi_create_platform_device(device, NULL);
	}
	acpi_device_set_enumerated(device);
}
```

### 3.4 `acpi_create_platform_device()`:`acpi_device` → `platform_device`

`drivers/acpi/acpi_platform.c:144`(节选)

```c
struct platform_device *acpi_create_platform_device(struct acpi_device *adev,
						    const struct property_entry *properties)
{
	struct acpi_device *p = acpi_dev_parent(adev);
	struct device *parent __free(put_device) = acpi_bus_get_primary_device(p);
	struct platform_device *pdev = NULL;
	struct platform_device_info pdevinfo;
	struct resource *resources = NULL;
	int count = 0;

	/* If the ACPI node already has a physical device attached, skip it. */
	if (adev->physical_node_count && !adev->pnp.type.backlight)
		return NULL;

	match = acpi_match_acpi_device(forbidden_id_list, adev);	/* 不应创建 platform 设备的 HID */
	/* ... */

	if (adev->device_type == ACPI_BUS_TYPE_DEVICE) {
		LIST_HEAD(resource_list);

		count = acpi_dev_get_resources(adev, &resource_list, NULL, NULL);	/* 执行 _CRS */
		if (count < 0)
			return ERR_PTR(-ENODATA);

		if (count > 0) {
			/* 把 acpi_resource 转换成 struct resource,过滤/调整 */
			resources = kzalloc_objs(*resources, count);
			/* ... acpi_platform_adjust_resources() / acpi_platform_fill_resource() ... */
			acpi_dev_free_resource_list(&resource_list);
		}
	}

	memset(&pdevinfo, 0, sizeof(pdevinfo));
	pdevinfo.parent = parent;			/* 父 ACPI 设备的主物理设备 */
	pdevinfo.name = dev_name(&adev->dev);		/* 如 "ACME0001:00" */
	pdevinfo.id = PLATFORM_DEVID_NONE;
	pdevinfo.res = resources;
	pdevinfo.num_res = count;
	pdevinfo.fwnode = acpi_fwnode_handle(adev);	/* 关键:platform 设备的 fwnode 指向 acpi_device */
	pdevinfo.properties = properties;		/* _DSD 属性转换为 property_entry */

	if (acpi_dma_supported(adev))
		pdevinfo.dma_mask = DMA_BIT_MASK(32);
	else
		pdevinfo.dma_mask = 0;

	pdev = platform_device_register_full(&pdevinfo);
	/* ... */
	return pdev;
}
```

**关键链接:`pdevinfo.fwnode = acpi_fwnode_handle(adev)`**。`platform_device_register_full()` → `device_set_node()` 把它写进 `pdev->dev.fwnode`,于是:

- `platform_match()` 的 ACPI 分支 `acpi_driver_match_device()` 能用 `ACPI_COMPANION(dev)` 找到 `acpi_device`,按 `acpi_match_table` 匹配;
- `platform_get_irq()` 能用 `ACPI_HANDLE_FWNODE(fwnode)` 执行 `_CRS`/`_PRT` 取中断;
- `platform_dma_configure()` 能调用 `acpi_dma_configure()`。

`platform_device_register_full()` 内部最终调用 `device_add()`,而 ACPI 子系统通过 **`acpi_platform_notifier`**(`acpi_platform.c:45`,`acpi_reconfig_chain`)或 `platform_device_register_full()` 中的 `ACPI_COMPANION_SET` 路径触发 `acpi_bind_one()`(`drivers/acpi/glue.c:239`)把两者正式关联:`acpi_device->physical_node_list` 加入新设备,`adev->physical_node_count++`,并在 sysfs 创建 `/sys/devices/.../<pdev>/firmware_node → ACPI 设备` 与 `/sys/devices/acpi/.../physical_node0 → pdev` 两条符号链接。

### 3.5 驱动侧:通过 `acpi_match_table` 匹配 platform 设备

```c
static const struct acpi_device_id foo_acpi_ids[] = {
	{ "ACME0001", .driver_data = (kernel_ulong_t)&foo_cfg_v1 },
	{ "ACME0002", .driver_data = (kernel_ulong_t)&foo_cfg_v2 },
	{ ACPI_DEVICE_CLASS(0x0c0301, 0xffffff) },	/* 按 PCI class 匹配 */
	{ }
};

static struct platform_driver foo_driver = {
	.probe	= foo_probe,
	.driver	= {
		.name		= "foo",
		.acpi_match_table	= foo_acpi_ids,	/* 也可同时给 of_match_table */
	},
};
module_platform_driver(foo_driver);
```

匹配路径:`platform_match()` → `acpi_driver_match_device()`(`drivers/acpi/bus.c:1106`)→ `__acpi_match_device()`(`:998`):

```c
static bool __acpi_match_device(const struct acpi_device *device,
				const struct acpi_device_id *acpi_ids,
				const struct of_device_id *of_ids,
				const struct acpi_device_id **acpi_id,
				const struct of_device_id **of_id)
{
	list_for_each_entry(hwid, &device->pnp.ids, list) {
		/* First, check the ACPI/PNP IDs provided by the caller. */
		if (acpi_ids) {
			for (id = acpi_ids; id->id[0] || id->cls; id++) {
				if (id->id[0] && !strcmp((char *)id->id, hwid->id))
					goto out_acpi_match;	/* _HID/_CID 字符串匹配 */
				if (id->cls && __acpi_match_device_cls(id, hwid))
					goto out_acpi_match;	/* _CLS class 匹配 */
			}
		}

		/*
		 * Next, check ACPI_DT_NAMESPACE_HID and try to match the
		 * "compatible" property if found.
		 */
		if (!strcmp(ACPI_DT_NAMESPACE_HID, hwid->id))
			return acpi_of_match_device(device, of_ids, of_id);	/* _DSD 中的 compatible → of_match_table */
	}
	return false;
	/* ... */
}
```

`ACPI_DT_NAMESPACE_HID`(`"PRP0001"`,`drivers/acpi/internal.h:303`)是设备树覆盖 ACPI 时使用的特殊 HID:固件在 `_DSD` 中提供 `compatible` 属性,内核允许用驱动的 `of_match_table` 匹配 —— 这是让同一份 DT 风格驱动在 ACPI 平台上工作的桥梁(`Documentation/firmware-guide/acpi/enumeration.rst`)。

`acpi_device_get_match_data()`(`:1078`)返回 `acpi_device_id.driver_data`;通用驱动应使用 `device_get_match_data(dev)` 同时兼容 OF 与 ACPI。

### 3.6 资源:`acpi_dev_get_resources()` 与 `_CRS`

`drivers/acpi/resource.c:1000`。执行设备的 `_CRS`(Current Resource Settings)方法,返回一个 `acpi_resource` 列表(内存、I/O、IRQ、DMA、GPIO、I2C/SPI 串行总线连接等);`acpi_platform.c` 把其中的 MEM/IO 转成 `struct resource`,IRQ 保留 `IORESOURCE_DISABLED` 占位(实际中断号在 `platform_get_irq()` 时经 `acpi_irq_get()` 执行 `_PRS`/`_PRT`/`_SRS` 得到)。`_CRS` 可以在运行时变化(固件动态重配),所以 ACPI 设备的资源语义与 DT 的静态 `reg` 不同。

### 3.7 热插拔与通知

ACPI 设备通过 **Notify 事件**报告变化:`acpi_bus_notify()`(`drivers/acpi/bus.c:576`)接收 `ACPI_NOTIFY_*`(Device Check、Eject Request、Bus Check …),对支持热插拔的设备调用 `acpi_device_hotplug()`(`scan.c:505`)→ `acpi_bus_scan()`(添加)或 `acpi_scan_check_and_detach()`(`:320`)(移除)。platform 设备被移除时,`acpi_platform_device_remove_notify()`(`drivers/acpi/acpi_platform.c:45`)监听 `platform_bus_type` 的 `BUS_NOTIFY_DEL_DEVICE`,对 `/sys/.../firmware_node` 指向的 ACPI 设备执行 `acpi_bus_trim()`,保证两侧同步消失。PCI、CPU、内存热插拔由各自的 scan handler 处理。

## 4. 关键代码走读

### 4.1 `acpi_scan_init()`:注册处理器并启动遍历

`drivers/acpi/scan.c:2896`(节选)

```c
void __init acpi_scan_init(void)
{
	acpi_status status;

	acpi_pci_root_init();		/* PNP0A03/PNP0A08:PCI 根桥 */
	acpi_pci_link_init();
	acpi_processor_init();		/* ACPI0007:CPU */
	acpi_platform_init();		/* 注册 acpi_platform_notifier */
	acpi_lpss_init();		/* INT-LPSS 等:LPSS 设备 */
	acpi_apd_init();		/* AMD/ARM 的 APD 设备 */
	acpi_cmos_rtc_init();
	acpi_container_init();		/* PNP0A05/PNP0A06:容器 */
	acpi_memory_hotplug_init();	/* PNP0C80:内存 */
	acpi_watchdog_init();
	acpi_pnp_init();		/* PNP0xxx:老式 PNP 设备 */
	acpi_power_resources_init();
	acpi_init_lpit();

	acpi_scan_add_handler(&generic_device_handler);	/* PRP0001:DT 兼容设备 */

	/* ... STAO 表处理 ... */

	mutex_lock(&acpi_scan_lock);
	if (acpi_bus_scan(ACPI_ROOT_OBJECT))	/* 从 \_SB_ 开始 */
		goto unlock;

	acpi_root = acpi_fetch_acpi_dev(ACPI_ROOT_OBJECT);

	/* Fixed feature devices do not exist on HW-reduced platform */
	if (!acpi_gbl_reduced_hardware)
		acpi_bus_scan_fixed();	/* 电源按钮、睡眠按钮 */

	acpi_turn_off_unused_power_resources();
	acpi_scan_initialized = true;
unlock:
	mutex_unlock(&acpi_scan_lock);
}
```

### 4.2 `acpi_add_single_object()`:创建一个 `acpi_device`

见第 3.2 节表格;源码 `drivers/acpi/scan.c:1931`。

### 4.3 `acpi_set_pnp_ids()`:从 `_HID`/`_CID`/`_CLS`/`_ADR`/`_UID` 填充标识

`drivers/acpi/scan.c:1459`(节选)

```c
static void acpi_set_pnp_ids(acpi_handle handle, struct acpi_device_pnp *pnp,
			     int device_type)
{
	struct acpi_device_info *info = NULL;

	switch (device_type) {
	case ACPI_BUS_TYPE_DEVICE:
		if (handle == ACPI_ROOT_OBJECT) {
			acpi_add_id(pnp, ACPI_SYSTEM_HID);	/* "LNXSYSTM":\_SB_ 的根 */
			break;
		}

		acpi_get_object_info(handle, &info);	/* 执行 _HID/_CID/_UID/_CLS/_ADR */
		if (!info) {
			pr_err("%s: Error reading device info\n", __func__);
			return;
		}

		if (info->valid & ACPI_VALID_HID) {
			acpi_add_id(pnp, info->hardware_id.string);	/* 第一个 ID 即 HID */
			pnp->type.platform_id = 1;			/* 可创建 platform 设备 */
		}
		if (info->valid & ACPI_VALID_CID) {
			cid_list = &info->compatible_id_list;
			for (i = 0; i < cid_list->count; i++)
				acpi_add_id(pnp, cid_list->ids[i].string);	/* 兼容 ID */
		}
		if (info->valid & ACPI_VALID_ADR) {
			pnp->bus_address = info->address;	/* 父总线上的地址(如 PCI 的 BDF) */
			pnp->type.bus_address = 1;
		}
		if (info->valid & ACPI_VALID_UID)
			pnp->unique_id = kstrdup(info->unique_id.string, GFP_KERNEL);
		if (info->valid & ACPI_VALID_CLS)
			acpi_add_id(pnp, info->class_code.string);	/* "SSSSSS" 形式的 class code */

		kfree(info);

		/* Some devices don't reliably have _HIDs & _CIDs, so add synthetic HIDs */
		if (acpi_is_video_device(handle)) {
			acpi_add_id(pnp, ACPI_VIDEO_HID);
			pnp->type.backlight = 1;
			break;
		}
		if (acpi_bay_match(handle))
			acpi_add_id(pnp, ACPI_BAY_HID);
		else if (acpi_dock_match(handle))
			acpi_add_id(pnp, ACPI_DOCK_HID);
		/* ... */
		else if (list_empty(&pnp->ids) && acpi_object_is_system_bus(handle)) {
			acpi_add_id(pnp, ACPI_BUS_HID);	/* \_SB_、\_TZ_、LNXSYBUS */
		}
		break;
	/* 其他 device_type:电源资源、处理器、热区、固定按钮 ... 各有固定 HID */
	}
}
```

`acpi_device_hid()`(`:1388`)返回 `pnp.ids` 的第一项。

### 4.4 `acpi_bind_one()`:物理设备与 ACPI 设备互链

`drivers/acpi/glue.c:239`(节选)

```c
int acpi_bind_one(struct device *dev, struct acpi_device *acpi_dev)
{
	struct acpi_device_physical_node *physical_node, *pn;
	/* ... */
	guard(mutex)(&acpi_dev->physical_node_lock);

	/* Keep the list sorted by node_id so that the IDs of removed nodes can be recycled easily. */
	physnode_list = &acpi_dev->physical_node_list;
	node_id = 0;
	list_for_each_entry(pn, &acpi_dev->physical_node_list, node) {
		if (pn->dev == dev) {		/* 已绑定 */
			/* ... */
			return 0;
		}
		if (pn->node_id == node_id) {
			physnode_list = &pn->node;
			node_id++;
		}
	}

	physical_node = kzalloc_obj(*physical_node);

	acpi_dev_get(acpi_dev);
	get_device(dev);

	physical_node->node_id = node_id;
	physical_node->dev = dev;
	list_add(&physical_node->node, physnode_list);
	acpi_dev->physical_node_count++;

	if (!comp_dev)
		ACPI_COMPANION_SET(dev, acpi_dev);	/* dev->fwnode = &acpi_dev->fwnode */

	acpi_physnode_link_name(physical_node_name, node_id);	/* "physical_node0" */
	retval = sysfs_create_link(&acpi_dev->dev.kobj, &dev->kobj, physical_node_name);

	retval = sysfs_create_link(&dev->kobj, &acpi_dev->dev.kobj, "firmware_node");

	if (acpi_dev->wakeup.flags.valid)
		device_set_wakeup_capable(dev, true);

	return 0;
}
```

`ACPI_COMPANION(dev)`(`include/linux/acpi.h:58`)就是 `to_acpi_device_node(dev->fwnode)`,所以"设备有没有 ACPI 陪伴"完全取决于 `fwnode` 的类型。

### 4.5 `acpi_bus_type`:一个不做匹配的总线

`drivers/acpi/bus.c:1133`

```c
static int acpi_bus_match(struct device *dev, const struct device_driver *drv)
{
	return 0;	/* 永不匹配 */
}

const struct bus_type acpi_bus_type = {
	.name		= "acpi",
	.match		= acpi_bus_match,
	.uevent		= acpi_device_uevent,
};
```

它的作用只是让 `acpi_device` 能进入设备模型(`/sys/devices/acpi/LNXSYBUS:00/...`)、参与 PM(`acpi_device` 有自己的 `dev_pm_ops` 走 `_PS0`/`_PS3`)和 sysfs;驱动绑定一律通过物理设备(platform、pci、i2c …)进行。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_ACPI` | ACPI 总开关 | `drivers/acpi/` |
| `CONFIG_ACPI_TABLE_LIB` | 仅编译 ACPICA 的表解析库,供不启用完整 ACPI 的平台(如 ARM 早期启动)使用 | `drivers/acpi/Kconfig:62` |
| `CONFIG_ACPI_SPCR_TABLE` | 解析 SPCR 表(串口控制台) | `acpi_parse_spcr()` |
| `CONFIG_ACPI_THERMAL`、`CONFIG_ACPI_CPU_FREQ_PSS`、`CONFIG_ACPI_PROCESSOR` … | 各 ACPI 子系统 | `drivers/acpi/Kconfig` |
| `CONFIG_PCI` | PCI 根桥 handler(`acpi_pci_root_add`) | `drivers/acpi/pci_root.c` |
| `CONFIG_PNP` | PNP 设备 handler | `drivers/acpi/pnp.c` |
| `CONFIG_X86` / `CONFIG_ARM64` | `acpi_arch_init()` 的架构实现 | — |
| `acpi=off` / `acpi=ht` / `acpi=noirq` / `acpi=strict` / `acpi_rsdp=` | 启动参数:关闭、仅 HT、不使用 ACPI IRQ、严格模式、指定 RSDP | `Documentation/admin-guide/kernel-parameters.rst` |
| `initrd=` + `ACPI_TABLE_UPGRADE` | 从 initrd 中加载新版 ACPI 表(`acpi_table_upgrade()`) | `drivers/acpi/tables.c` |
| `/sys/firmware/acpi/tables/*` | 所有已加载的 ACPI 表(`dynamic`/`static` 子目录) | `drivers/acpi/sysfs.c` |
| `/sys/firmware/acpi/tables/dynamic/SSDT*` | 运行时加载的 SSDT(`/sys/kernel/config/acpi/table/load`) | `drivers/acpi/sysfs.c`、`configfs` |
| `/sys/devices/acpi/` | 所有 `acpi_device` | — |
| `/sys/bus/platform/devices/<pdev>/firmware_node` | 指向 ACPI 设备 | `acpi_bind_one()` |
| `/sys/devices/acpi/<adev>/physical_nodeN` | 指向物理设备 | `acpi_bind_one()` |
| `/sys/devices/acpi/<adev>/{hid,uid,path,modalias,physical_nodeN}` | ACPI 设备的标识、命名空间路径、模块别名与物理设备链接 | `drivers/acpi/device_sysfs.c` |

## 6. 与其他模块的交互

- **platform 总线**:ACPI 普通设备的归宿,见 [26-platform.md](./26-platform.md)。
- **设备模型**:`acpi_device.dev` 和转换出的 `platform_device` 都走 `device_add()`;fw_devlink 根据 `_DEP`/`_DSD` 引用建链,见 [23-driver-model.md](./23-driver-model.md)。
- **设备树**:`ACPI_DT_NAMESPACE_HID` + `_DSD compatible` 让 OF 匹配表在 ACPI 上生效,见 [27-devicetree.md](./27-devicetree.md)。
- **PCI**:`acpi_pci_root` handler 创建 `pci_host_bridge`,ACPI 设备与 `pci_dev` 通过 `acpi_bind_one()` 互链,`_PRT` 提供 PCI 中断路由。
- **中断**:`acpi_irq_get()` 解析 `_CRS`/`_PRS` 得到 GSI,经 irq_domain 映射,见 [../interrupt/07-irq.md](../interrupt/07-irq.md)。
- **电源管理**:`acpi_device` 的 `dev_pm_ops` 调用 `_PS0`/`_PS3`;系统睡眠 S1–S4 由 `drivers/acpi/sleep.c` 实现;设备唤醒由 `_PRW` 与 `wakeup` 字段处理,见 [29-driver-pm.md](./29-driver-pm.md)。
- **I2C/SPI 从设备**:`enumeration_by_parent` 标志让 ACPI 描述的从设备由 I2C/SPI 控制器驱动(它们在 `acpi_reconfig_chain` 上监听)创建 `i2c_client`/`spi_device`。
- **软件节点**:`_DSD` 属性通过 `property_entry` 转换为 swnode,供 `device_property_read_*()` 读取(`drivers/acpi/property.c`)。
- **sysfs / uevent**:`acpi_device_uevent()` 输出 `MODALIAS=acpi:<HID>:<CID>`,见 [25-sysfs.md](./25-sysfs.md)。

## 7. 参考资料

- `Documentation/firmware-guide/acpi/enumeration.rst` —— ACPI 枚举:设备 ID、`_DEP`、`enumeration_by_parent`、`ACPI_DT_NAMESPACE_HID`(**必读**)
- `Documentation/firmware-guide/acpi/namespace.rst` —— ACPI 命名空间与设备对象的 sysfs 布局
- `Documentation/firmware-guide/acpi/non-d0-probe.rst` —— 非 D0 状态下的 probe 语义
- `Documentation/firmware-guide/acpi/dsd/data-node-references.rst` —— `_DSD` 引用
- `Documentation/admin-guide/acpi/initrd_table_override.rst` —— 从 initrd 升级 ACPI 表
- `Documentation/admin-guide/acpi/ssdt-overlays.rst` —— 运行时加载 SSDT
- `include/acpi/acpi_bus.h`、`include/acpi/actbl.h` —— `acpi_device`、`acpi_resource`、ACPI 表结构
- `include/linux/acpi.h` —— `ACPI_COMPANION()`、`acpi_dev_found()`、`acpi_dev_get_first_match_dev()`
- 相关文档:
  - [26-platform.md](./26-platform.md) —— `acpi_create_platform_device()` 的产物
  - [27-devicetree.md](./27-devicetree.md) —— 另一种固件描述及其与 ACPI 的互通
  - [29-driver-pm.md](./29-driver-pm.md) —— ACPI 电源资源与设备唤醒
