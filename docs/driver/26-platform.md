# 26 platform 总线

> **对应源码**:`drivers/base/platform.c`、`include/linux/platform_device.h`、`include/linux/ioport.h`、`kernel/resource.c`、`drivers/of/platform.c`(枚举入口)、`drivers/acpi/acpi_platform.c`(ACPI 入口)
> **内核版本**:v7.3.9

## 1. 概述

platform 总线是一条**伪总线**(pseudo bus):它不对应任何硬件总线,而是给那些"直接挂在 SoC 总线上、不能自我枚举"的设备(串口、I2C/SPI 控制器、GPIO 控制器、时钟、复位控制器、加密引擎、显示控制器……)一个统一的归宿。这些设备的资源(寄存器地址、中断号、DMA 通道)由固件(设备树或 ACPI)或板级代码(`platform_device_info`)告诉内核,而不是像 PCI 那样从配置空间读出来。

platform 总线做了三件事:

1. **资源管理**:把 `struct resource` 数组挂到设备上,提供 `platform_get_resource()`/`platform_get_irq()` 等按类型和索引取资源的 API,并在注册时向全局资源树(`iomem_resource`/`ioport_resource`)申请占位,防止两个设备抢同一段寄存器;
2. **匹配**:实现 `platform_match()`,依次尝试 `driver_override` → 设备树 `compatible` → ACPI `_HID` → `id_table` → 名字比较;
3. **probe 包装**:`platform_probe()` 在调用驱动 `probe()` 之前设置默认时钟、附着电源域,并处理 `prevent_deferred_probe`。

所有 platform 设备的父设备是 `platform_bus`(`drivers/base/platform.c:42`,名字为 `"platform"`,出现在 `/sys/devices/platform/`)。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct platform_device` | 一个 platform 设备 | `include/linux/platform_device.h:26` |
| `struct platform_device_info` | 创建 platform 设备的参数包 | `include/linux/platform_device.h:150` |
| `struct platform_driver` | 一个 platform 驱动 | `include/linux/platform_device.h:278` |
| `struct platform_device_id` | 名字匹配表 | `include/linux/mod_devicetable.h` |
| `struct resource` | 一段资源:地址/中断/DMA,带类型标志 | `include/linux/ioport.h:22` |
| `struct platform_object` | `platform_device_alloc()` 的实际分配单元(设备 + 名字字符串) | `drivers/base/platform.c:562` |
| `platform_bus_type` | 总线对象 | `drivers/base/platform.c:1577` |
| `platform_bus` | 所有 platform 设备的默认父设备 | `drivers/base/platform.c:42` |
| `platform_devid_ida` | `PLATFORM_DEVID_AUTO` 的 ID 分配器 | `drivers/base/platform.c` |

### 2.1 `struct platform_device`

`include/linux/platform_device.h:26`

```c
struct platform_device {
	const char	*name;		/* 基础名,如 "imx-i2c" */
	int		id;			/* 实例号;PLATFORM_DEVID_NONE(-1) 或 PLATFORM_DEVID_AUTO(-2) */
	bool		id_auto;		/* id 由 ida 动态分配 */
	struct device	dev;			/* 嵌入的通用设备 */
	u64		platform_dma_mask;	/* dma_mask 的存储 */
	struct device_dma_parameters dma_parms;
	u32		num_resources;		/* resource[] 的长度 */
	struct resource	*resource;		/* 资源数组 */
	const struct platform_device_id	*id_entry;	/* 命中 id_table 时指向该项 */
	struct mfd_cell *mfd_cell;		/* 由 MFD 拆分出来时指向 cell */
	struct pdev_archdata	archdata;
};

#define to_platform_device(x) container_of((x), struct platform_device, dev)
```

设备名规则(`platform_device_add()`):`id == PLATFORM_DEVID_NONE` 时名字就是 `name`;`id >= 0` 时为 `name.id`;`PLATFORM_DEVID_AUTO` 时为 `name.id.auto`。设备树生成的设备名是 `<地址>.<节点名>`(如 `2000000.i2c`,由 `of_device_make_bus_id()` 生成)。

### 2.2 `struct platform_driver`

`include/linux/platform_device.h:278`

```c
struct platform_driver {
	int (*probe)(struct platform_device *);		/* 参数是 platform_device,不是 device */
	void (*remove)(struct platform_device *);
	void (*shutdown)(struct platform_device *);
	int (*suspend)(struct platform_device *, pm_message_t state);	/* legacy,已被 dev_pm_ops 取代 */
	int (*resume)(struct platform_device *);
	struct device_driver driver;			/* 嵌入的通用驱动 */
	const struct platform_device_id *id_table;	/* 名字匹配表 */
	bool prevent_deferred_probe;			/* 不允许返回 -EPROBE_DEFER(会变成 -ENXIO) */
	bool driver_managed_dma;				/* 驱动自己管 DMA(如 VFIO),跳过默认 IOMMU 域 */
};
```

注册用 `module_platform_driver()`(`include/linux/platform_device.h:334`),它展开为 `module_driver(drv, platform_driver_register, platform_driver_unregister)`,最终调用 `__platform_driver_register()`(`drivers/base/platform.c:988`):

```c
int __platform_driver_register(struct platform_driver *drv, struct module *owner,
			       const char *mod_name)
{
	drv->driver.owner = owner;
	drv->driver.bus = &platform_bus_type;
	drv->driver.mod_name = mod_name;

	return driver_register(&drv->driver);
}
```

### 2.3 `struct resource`

`include/linux/ioport.h:22`

```c
struct resource {
	resource_size_t start;		/* 起始地址 / 中断号 / DMA 通道号 */
	resource_size_t end;		/* 结束地址(含);中断资源中 end == start */
	const char *name;		/* 如 "regs"、"irq"、"mem" */
	unsigned long flags;		/* IORESOURCE_MEM/IO/IRQ/DMA + 属性位 */
	unsigned long desc;		/* IORES_DESC_*:扩展描述(如 ACPI 的 _CRS 类型) */
	struct resource *parent, *sibling, *child;	/* 全局资源树的链接 */
};
```

常用标志:

| 标志 | 含义 |
| ---- | ---- |
| `IORESOURCE_MEM` | 内存映射寄存器(`ioremap()`/`devm_ioremap_resource()`) |
| `IORESOURCE_IO` | I/O 端口(x86 的 `inb/outb`) |
| `IORESOURCE_IRQ` | 中断;`IORESOURCE_BITS` 中可以携带 `IRQF_TRIGGER_*` 触发类型 |
| `IORESOURCE_DMA` | DMA 通道(传统) |
| `IORESOURCE_REG` | 寄存器偏移(regmap 用) |
| `IORESOURCE_DISABLED` | 固件声明了但当前不可用(ACPI 常见) |
| `IORESOURCE_BUSY` | 已被某驱动占用 |
| `IORESOURCE_MEM_64` | 64 位地址 |

## 3. 核心流程

### 3.1 platform 总线的初始化

`platform_bus_init()`(`drivers/base/platform.c:1613`),由 `driver_init()` 调用:

```c
int __init platform_bus_init(void)
{
	int error;

	early_platform_cleanup();

	error = device_register(&platform_bus);		/* /sys/devices/platform */
	if (error) {
		put_device(&platform_bus);
		return error;
	}
	error =  bus_register(&platform_bus_type);	/* /sys/bus/platform */
	if (error)
		device_unregister(&platform_bus);

	return error;
}
```

`platform_bus_type`(`:1577`):

```c
const struct bus_type platform_bus_type = {
	.name		= "platform",
	.dev_groups	= platform_dev_groups,		/* modalias、numa_node */
	.driver_override = true,				/* 支持 /sys/.../driver_override */
	.match		= platform_match,
	.uevent		= platform_uevent,
	.probe		= platform_probe,
	.remove		= platform_remove,
	.shutdown	= platform_shutdown,
	.dma_configure	= platform_dma_configure,	/* probe 前配置 DMA/IOMMU */
	.dma_cleanup	= platform_dma_cleanup,
	.pm		= &platform_dev_pm_ops,		/* 把 drv->pm 的回调转发给 platform_driver 的回调 */
};
```

### 3.2 创建一个 platform 设备的三种方式

```mermaid
flowchart LR
    subgraph DT["设备树"]
        OFP["of_platform_populate()<br/>drivers/of/platform.c:443"] --> OFPC["of_platform_bus_create() → of_platform_device_create_pdata()"]
        OFPC --> OFDA["of_device_alloc():platform_device_alloc(空名) + of_address_to_resource() 填充 resource[]"]
        OFDA --> OFADD["of_device_add() → platform_device_add()"]
    end
    subgraph ACPI_PATH["ACPI"]
        ACPI_CREATE["acpi_create_platform_device()<br/>drivers/acpi/acpi_platform.c:144"] --> RSRC["acpi_dev_get_resources():_CRS → resource[]"]
        RSRC --> PRF["platform_device_register_full(&pdevinfo)"]
    end
    subgraph BOARD_PATH["板级代码"]
        BOARD_INFO["platform_device_info 参数包<br/>(name, id, res, num_res, fwnode, data, dma_mask)"]
        BOARD_INFO --> PRF2["platform_device_register_full()"]
    end
    PRF --> PADD
    PRF2 --> PADD
    OFADD --> PADD["platform_device_add()<br/>drivers/base/platform.c:774"]
    PADD --> PDA["device_add() → bus_probe_device()"]
```

| 方式 | 典型调用 | 适用 |
| ---- | -------- | ---- |
| 设备树 | `of_platform_default_populate_init()`(`arch_initcall_sync`)自动遍历;驱动也可对自己的子节点调 `devm_of_platform_populate()` | 嵌入式、ARM/RISCV 服务器 |
| ACPI | `acpi_scan_init()` 遍历命名空间时对普通设备调用 | x86、SBBR 的 arm64 |
| 板级代码 | `platform_device_register_full()`、`platform_device_register_simple()`、`platform_create_bundle()` | 无固件描述的老平台、x86 的 PNP 风格设备、测试 |

### 3.3 `platform_device_add()`:申请资源、注册设备

`drivers/base/platform.c:774`(节选)

```c
int platform_device_add(struct platform_device *pdev)
{
	struct device *dev = &pdev->dev;
	u32 i;
	int ret;

	if (!dev->parent)
		dev->parent = &platform_bus;		/* 默认父设备 */

	dev->bus = &platform_bus_type;

	switch (pdev->id) {
	default:
		dev_set_name(dev, "%s.%d", pdev->name,  pdev->id);
		break;
	case PLATFORM_DEVID_NONE:
		dev_set_name(dev, "%s", pdev->name);
		break;
	case PLATFORM_DEVID_AUTO:
		ret = ida_alloc(&platform_devid_ida, GFP_KERNEL);
		if (ret < 0)
			return ret;
		pdev->id = ret;
		pdev->id_auto = true;
		dev_set_name(dev, "%s.%d.auto", pdev->name, pdev->id);
		break;
	}

	for (i = 0; i < pdev->num_resources; i++) {
		struct resource *p, *r = &pdev->resource[i];

		if (r->name == NULL)
			r->name = dev_name(dev);

		p = r->parent;
		if (!p) {
			if (resource_type(r) == IORESOURCE_MEM)
				p = &iomem_resource;		/* 全局内存资源树 */
			else if (resource_type(r) == IORESOURCE_IO)
				p = &ioport_resource;		/* 全局端口资源树 */
		}

		if (p) {
			ret = insert_resource(p, r);		/* 插入并检查重叠 */
			if (ret) {
				dev_err(dev, "failed to claim resource %d: %pR\n", i, r);
				goto failed;
			}
		}
	}

	ret = device_add(dev);
	if (ret)
		goto failed;

	return 0;

 failed:
	if (pdev->id_auto) {
		ida_free(&platform_devid_ida, pdev->id);
		pdev->id = PLATFORM_DEVID_AUTO;
	}
	while (i--) {
		struct resource *r = &pdev->resource[i];
		if (r->parent)
			release_resource(r);
	}
	return ret;
}
```

**`insert_resource()`**(`kernel/resource.c:1010`)把资源插入 `iomem_resource` 树,如果与已存在的兄弟区间重叠则返回 `-EBUSY`。这就是 `cat /proc/iomem` 里能看到设备名的原因,也是两个设备声明同一段寄存器时第二个注册失败的来源。注意中断资源(`IORESOURCE_IRQ`)不在这棵树里,它们由 irq_domain 管理。

### 3.4 `platform_match()`:五级匹配

`drivers/base/platform.c:1436`

```c
static int platform_match(struct device *dev, const struct device_driver *drv)
{
	struct platform_device *pdev = to_platform_device(dev);
	struct platform_driver *pdrv = to_platform_driver(drv);
	int ret;

	/* When driver_override is set, only bind to the matching driver */
	ret = device_match_driver_override(dev, drv);
	if (ret >= 0)				/* 1. override:命中返回 1,否则 0,直接结束 */
		return ret;

	/* Attempt an OF style match first */
	if (of_driver_match_device(dev, drv))	/* 2. 设备树 compatible */
		return 1;

	/* Then try ACPI style match */
	if (acpi_driver_match_device(dev, drv))	/* 3. ACPI _HID/_CID */
		return 1;

	/* Then try to match against the id table */
	if (pdrv->id_table)			/* 4. platform_device_id 名字表 */
		return platform_match_id(pdrv->id_table, pdev) != NULL;

	/* fall-back to driver name match */
	return (strcmp(pdev->name, drv->name) == 0);	/* 5. 设备名 == 驱动名 */
}
```

| 级别 | 检查内容 | 返回值语义 |
| ---- | -------- | ---------- |
| 1 `driver_override` | 用户向 `/sys/.../driver_override` 写入了驱动名 | 命中 1 / 不命中 0,**不再继续** |
| 2 设备树 | `dev->of_node` 存在且 `of_match_node(drv->of_match_table, np)` 命中 | 1 |
| 3 ACPI | `dev->fwnode` 是 ACPI 设备且 `acpi_match_device_ids()` 命中 `acpi_match_table` | 1 |
| 4 `id_table` | `platform_match_id()` 按名字精确比较,命中时记录到 `pdev->id_entry` | 1 / 0 |
| 5 名字 | `strcmp(pdev->name, drv->name)` | 1 / 0 |

`platform_match()` 的返回值只有 0/1;match 阶段返回 `-EPROBE_DEFER` 的能力留给少数需要在匹配时解析资源的总线,platform 不使用。

### 3.5 `platform_probe()`:驱动 probe 的包装

`drivers/base/platform.c:1481`

```c
static int platform_probe(struct device *_dev)
{
	struct platform_driver *drv = to_platform_driver(_dev->driver);
	struct platform_device *dev = to_platform_device(_dev);
	int ret;

	/*
	 * A driver registered using platform_driver_probe() cannot be bound
	 * again later because the probe function usually lives in __init code
	 * and so is gone. For these drivers .probe is set to
	 * platform_probe_fail in __platform_driver_probe(). Don't even prepare
	 * clocks and PM domains for these to match the traditional behaviour.
	 */
	if (unlikely(drv->probe == platform_probe_fail))
		return -ENXIO;

	ret = of_clk_set_defaults(_dev->of_node, false);	/* DT 中 assigned-clocks/assigned-clock-rates */
	if (ret < 0)
		return ret;

	ret = dev_pm_domain_attach(_dev, PD_FLAG_ATTACH_POWER_ON |
					 PD_FLAG_DETACH_POWER_OFF);	/* 电源域 */
	if (ret)
		goto out;

	if (drv->probe)
		ret = drv->probe(dev);

out:
	if (drv->prevent_deferred_probe && ret == -EPROBE_DEFER) {
		dev_warn(_dev, "probe deferral not supported\n");
		ret = -ENXIO;
	}

	return ret;
}
```

所以驱动的 `probe()` 拿到的是 `struct platform_device *`,不需要自己做 `to_platform_device()`。

### 3.6 取资源:`platform_get_resource()` 与 `platform_get_irq()`

`platform_get_resource(pdev, type, num)`(`:55`)线性扫描 `pdev->resource[]`,返回第 `num` 个类型为 `type` 的资源(按出现顺序计数)。

`platform_get_irq()`(`:301`)→ `platform_get_irq_optional()`(`:278`)→ `platform_get_irq_affinity()`(`:182`),流程比内存资源复杂:

```mermaid
flowchart TD
    A["platform_get_irq_affinity(pdev, num)"]
    B{"dev->fwnode 是设备树节点?"}
    B -- 是 --> C["of_irq_get(np, num)<br/>drivers/of/irq.c:528<br/>解析 interrupts/interrupts-extended,<br/>经 irq_domain 映射为 Linux IRQ"]
    C -- "ret > 0 或 -EPROBE_DEFER" --> OUT
    C -- 其他 --> R
    B -- 否 --> R["r = platform_get_resource(pdev, IORESOURCE_IRQ, num)"]
    R --> D{"是 ACPI 设备且 r 带 IORESOURCE_DISABLED?"}
    D -- 是 --> E["acpi_irq_get(handle, num, r):执行 _CRS/ _PRT 得到真正的 IRQ"]
    D -- 否 --> F
    E --> F{"r 带 IORESOURCE_BITS 触发类型?"}
    F -- 是 --> G["irqd_set_trigger_type(irqd, flags & IORESOURCE_BITS)"]
    F -- 否 --> H
    G --> H{"r 存在?"}
    H -- 是 --> OUT["返回 r->start"]
    H -- 否 --> I{"num == 0 且是 ACPI 设备?"}
    I -- 是 --> J["acpi_dev_gpio_irq_get():GpioInt 回退"]
    I -- 否 --> X["-ENXIO"]
    J --> OUT
```

**优先从固件取中断**是因为 DT/ACPI 中的 `interrupts` 属性可以指向中断控制器(经 irq_domain 映射),而 `resource[]` 中的 IRQ 可能只是占位。`platform_get_irq()` 在失败时通过 `dev_err_probe()` 打印原因(包括 `-EPROBE_DEFER` 的延迟原因),`platform_get_irq_optional()` 则静默。

### 3.7 `platform_dma_configure()`:probe 前的 DMA 配置

`drivers/base/platform.c:1540`:`really_probe()` 在调用 `probe()` 之前调用 `bus->dma_configure()`。对 platform 设备,它根据 `fwnode` 类型调用 `of_dma_configure()`(`drivers/of/device.c:83`,解析 `dma-ranges`、`#address-cells`、`dma-coherent` 等)或 `acpi_dma_configure()`;然后 `iommu_device_use_default_domain()` 为设备接上 IOMMU 默认域(除非驱动设置了 `driver_managed_dma`)。

## 4. 关键代码走读

### 4.1 `platform_device_register_full()`:一步到位的注册

`drivers/base/platform.c:923`(节选)

```c
struct platform_device *platform_device_register_full(const struct platform_device_info *pdevinfo)
{
	int ret;
	struct platform_device *pdev;

	/* swnode 与 properties 互斥,且都不能与 fwnode 中的 swnode 重复 */
	if ((pdevinfo->swnode && pdevinfo->properties) ||
	    (pdevinfo->swnode && is_software_node(pdevinfo->fwnode)) ||
	    (pdevinfo->properties && is_software_node(pdevinfo->fwnode)))
		return ERR_PTR(-EINVAL);

	pdev = platform_device_alloc(pdevinfo->name, pdevinfo->id);
	if (!pdev)
		return ERR_PTR(-ENOMEM);

	pdev->dev.parent = pdevinfo->parent;
	device_set_node(&pdev->dev, fwnode_handle_get(pdevinfo->fwnode));	/* 设置 of_node/fwnode */
	dev_assign_of_node_reused(&pdev->dev, pdevinfo->of_node_reused);

	if (pdevinfo->dma_mask) {
		pdev->platform_dma_mask = pdevinfo->dma_mask;
		pdev->dev.dma_mask = &pdev->platform_dma_mask;
		pdev->dev.coherent_dma_mask = pdevinfo->dma_mask;
	}

	ret = platform_device_add_resources(pdev, pdevinfo->res, pdevinfo->num_res);	/* 深拷贝 */
	if (ret)
		goto err;

	ret = platform_device_add_data(pdev, pdevinfo->data, pdevinfo->size_data);	/* 深拷贝 */
	if (ret)
		goto err;

	if (pdevinfo->swnode) {
		ret = device_add_software_node(&pdev->dev, pdevinfo->swnode);
		if (ret)
			goto err;
	} else if (pdevinfo->properties) {
		ret = device_create_managed_software_node(&pdev->dev,
							  pdevinfo->properties, NULL);
		if (ret)
			goto err;
	}

	ret = platform_device_add(pdev);
	if (ret) {
err:
		ACPI_COMPANION_SET(&pdev->dev, NULL);
		platform_device_put(pdev);
		return ERR_PTR(ret);
	}

	return pdev;
}
```

注释强调:**`name`、`res`、`data`、`properties` 都会被深拷贝**,调用方在函数返回后无需保留它们。

### 4.2 `platform_device_alloc()`:分配与默认 DMA 掩码

`drivers/base/platform.c:630`

```c
struct platform_device *platform_device_alloc(const char *name, int id)
{
	struct platform_object *pa;

	pa = kzalloc(sizeof(*pa) + strlen(name) + 1, GFP_KERNEL);
	if (pa) {
		strcpy(pa->name, name);
		pa->pdev.name = pa->name;		/* 名字紧跟在对象后面,一次分配 */
		pa->pdev.id = id;
		device_initialize(&pa->pdev.dev);	/* kref=1, kobj.kset=devices_kset */
		pa->pdev.dev.release = platform_device_release;	/* 释放函数 */
		setup_pdev_dma_masks(&pa->pdev);	/* 默认 32 位 DMA 掩码 */
	}

	return pa ? &pa->pdev : NULL;
}
```

`platform_device_release()`(`:597`)负责释放 `platform_data`、`mfd_cell`、`resource[]`、fwnode 引用和对象自身 —— 这就是为什么 `platform_device_register_full()` 可以安全地深拷贝所有输入。

### 4.3 `platform_uevent()`:MODALIAS 的来源

`drivers/base/platform.c:1463`

```c
static int platform_uevent(const struct device *dev, struct kobj_uevent_env *env)
{
	const struct platform_device *pdev = to_platform_device(dev);
	int rc;

	/* Some devices have extra OF data and an OF-style MODALIAS */
	rc = of_device_uevent_modalias(dev, env);	/* MODALIAS=of:NxxxTyyyCcompatible */
	if (rc != -ENODEV)
		return rc;

	rc = acpi_device_uevent_modalias(dev, env);	/* MODALIAS=acpi:XXX0001: */
	if (rc != -ENODEV)
		return rc;

	add_uevent_var(env, "MODALIAS=%s%s", PLATFORM_MODULE_PREFIX, pdev->name);	/* platform:<name> */
	return 0;
}
```

`PLATFORM_MODULE_PREFIX` 是 `"platform:"`。三种 MODALIAS 对应 `MODULE_ALIAS()`、`MODULE_DEVICE_TABLE(of, ...)`、`MODULE_DEVICE_TABLE(acpi, ...)` 生成的别名。

### 4.4 `platform_dev_group`:`is_visible` 的典型用法

`drivers/base/platform.c:1375-1425`

```c
static ssize_t modalias_show(struct device *dev, struct device_attribute *attr, char *buf)
{
	struct platform_device *pdev = to_platform_device(dev);
	int len;

	len = of_device_modalias(dev, buf, PAGE_SIZE);
	if (len != -ENODEV)
		return len;

	len = acpi_device_modalias(dev, buf, PAGE_SIZE - 1);
	if (len != -ENODEV)
		return len;

	return sysfs_emit(buf, "platform:%s\n", pdev->name);
}
static DEVICE_ATTR_RO(modalias);

static umode_t platform_dev_attrs_visible(struct kobject *kobj,
					  struct attribute *a, int n)
{
	struct device *dev = container_of(kobj, typeof(*dev), kobj);

	if (a == &dev_attr_numa_node.attr && dev_to_node(dev) == NUMA_NO_NODE)
		return 0;			/* 没有 NUMA 信息的设备不创建 numa_node 文件 */

	return a->mode;
}
```

`/sys/.../modalias` 与 uevent 中的 `MODALIAS=` 内容一致,供冷启动时 udev 重新读取。

### 4.5 驱动侧的典型写法

```c
static int foo_probe(struct platform_device *pdev)
{
	struct foo_priv *priv;
	int irq, ret;

	priv = devm_kzalloc(&pdev->dev, sizeof(*priv), GFP_KERNEL);
	if (!priv)
		return -ENOMEM;

	platform_set_drvdata(pdev, priv);	/* dev_set_drvdata(&pdev->dev, ...) */

	priv->base = devm_platform_ioremap_resource(pdev, 0);	/* 第 0 个 IORESOURCE_MEM 并 ioremap */
	if (IS_ERR(priv->base))
		return PTR_ERR(priv->base);

	irq = platform_get_irq(pdev, 0);	/* 第 0 个中断;失败时已打印原因 */
	if (irq < 0)
		return irq;

	ret = devm_request_threaded_irq(&pdev->dev, irq, NULL, foo_thread,
					IRQF_ONESHOT, dev_name(&pdev->dev), priv);
	if (ret)
		return dev_err_probe(&pdev->dev, ret, "failed to request irq %d\n", irq);

	pm_runtime_enable(&pdev->dev);

	return 0;
}

static const struct of_device_id foo_of_match[] = {
	{ .compatible = "vendor,foo" },
	{ }
};
MODULE_DEVICE_TABLE(of, foo_of_match);

static struct platform_driver foo_driver = {
	.probe	= foo_probe,
	.driver	= {
		.name		= "foo",
		.of_match_table	= foo_of_match,
		.pm		= pm_ptr(&foo_pm_ops),
	},
};
module_platform_driver(foo_driver);
```

`devm_platform_ioremap_resource()`(`drivers/base/platform.c:122`)= `platform_get_resource(pdev, IORESOURCE_MEM, index)` + `devm_request_mem_region()` + `devm_ioremap()`,全部走 devres,probe 失败时自动回滚。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_HAS_IOMEM` | 是否支持 `ioremap()`;关闭时 `devm_platform_ioremap_resource()` 返回错误指针 | `include/linux/platform_device.h` |
| `CONFIG_PM_SLEEP` | 是否编译 legacy 的 `platform_pm_suspend()` 等 | `drivers/base/platform.c:1225` |
| `CONFIG_OF` / `CONFIG_ACPI` | `platform_match()` 中的固件匹配分支 | `drivers/base/platform.c:1448`、`:1452` |
| `CONFIG_GENERIC_MSI_IRQ` | `of_msi_configure()` | `drivers/of/platform.c` |
| `CONFIG_PM_DOMAIN` | `dev_pm_domain_attach()` | `platform_probe()` |
| `CONFIG_COMMON_CLK` | `of_clk_set_defaults()` | `platform_probe()` |
| `CONFIG_IOMMU` | `iommu_device_use_default_domain()` | `platform_dma_configure()` |

| 接口 | 内容 |
| ---- | ---- |
| `/sys/bus/platform/devices/<name>/modalias` | `platform:<name>` / `of:...` / `acpi:...` |
| `/sys/bus/platform/devices/<name>/numa_node` | 设备所属 NUMA 节点(有信息时才存在) |
| `/sys/bus/platform/devices/<name>/driver_override` | 强制匹配驱动 |
| `/proc/iomem` | 全局内存资源树,含 platform 设备占用的区间 |
| `/proc/ioports` | 全局端口资源树 |

## 6. 与其他模块的交互

- **设备模型 / 绑定**:`platform_bus_type` 的各回调由 [23-driver-model.md](./23-driver-model.md)、[24-driver-bind.md](./24-driver-bind.md) 描述的通用机制调用。
- **设备树**:`of_platform_populate()` 创建 platform 设备、`platform_match()` 的 OF 分支、`of_irq_get()`,见 [27-devicetree.md](./27-devicetree.md)。
- **ACPI**:`acpi_create_platform_device()`、`acpi_driver_match_device()`、`acpi_irq_get()`,见 [28-acpi-enumeration.md](./28-acpi-enumeration.md)。
- **中断**:`platform_get_irq()` 最终经 irq_domain 得到 Linux IRQ 号,见 [../interrupt/07-irq.md](../interrupt/07-irq.md)。
- **电源管理**:`dev_pm_domain_attach()`、`platform_dev_pm_ops`、`pm_runtime_enable()`,见 [29-driver-pm.md](./29-driver-pm.md)。
- **DMA**:`platform_dma_configure()`、`devm_platform_ioremap_resource()` 与 dma-mapping API 的关系。
- **MFD**:`mfd_cell` 字段由 `mfd_add_devices()` 设置,表示该 platform 设备是由一个多功能父设备拆分出来的。
- **sysfs**:平台设备属性组、`driver_override`,见 [25-sysfs.md](./25-sysfs.md)。

## 7. 参考资料

- `Documentation/driver-api/driver-model/platform.rst` —— platform 设备/驱动 API 的官方说明
- `include/linux/platform_device.h` —— 所有 `platform_*` API 声明与 `module_platform_driver()` 宏
- `include/linux/ioport.h` —— `struct resource`、`IORESOURCE_*`、`request_mem_region()`
- `kernel/resource.c` —— 全局资源树的实现
- `drivers/of/platform.c` —— 设备树到 platform 设备的转换
- `drivers/acpi/acpi_platform.c` —— ACPI 到 platform 设备的转换
- 相关文档:
  - [23-driver-model.md](./23-driver-model.md) —— 设备模型核心
  - [24-driver-bind.md](./24-driver-bind.md) —— `platform_probe()` 之后的探测流程
  - [27-devicetree.md](./27-devicetree.md) —— 设备树
  - [28-acpi-enumeration.md](./28-acpi-enumeration.md) —— ACPI 枚举
  - [29-driver-pm.md](./29-driver-pm.md) —— 电源管理与电源域
