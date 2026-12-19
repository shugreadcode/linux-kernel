# 27 设备树

> **对应源码**:`drivers/of/fdt.c`、`drivers/of/base.c`、`drivers/of/property.c`、`drivers/of/platform.c`、`drivers/of/device.c`、`drivers/of/irq.c`、`drivers/of/address.c`、`drivers/of/kobj.c`、`drivers/of/overlay.c`、`drivers/of/dynamic.c`、`include/linux/of.h`、`include/linux/of_fdt.h`、`include/linux/of_platform.h`、`include/linux/of_device.h`、`include/linux/device-id/of.h`
> **内核版本**:v7.3.9

## 1. 概述

设备树(Device Tree,DT)是一种**由 bootloader 传给内核的、描述硬件拓扑的数据结构**:它用一棵节点树描述 SoC 上有哪些控制器、它们的寄存器地址、中断、时钟、引脚配置以及彼此的连接关系。内核拿到的是一个扁平二进制 blob(FDT,Flattened Device Tree),由设备树源文件(`.dts`/`.dtsi`)经 `dtc` 编译而来。

内核对设备树的处理分四个阶段:

| 阶段 | 时机 | 做什么 | 关键函数 |
| ---- | ---- | ------ | -------- |
| **早期扫描** | `setup_arch()` 中,内存管理尚未完整 | 校验 blob 头、读取 `/chosen` 中的启动参数与 initrd、解析 `memory` 节点得到内存布局 | `early_init_dt_scan()`(`drivers/of/fdt.c:1247`) |
| **展开(unflatten)** | `setup_arch()` 后期 | 把扁平 blob 转成内核里的 `struct device_node` 树 | `unflatten_device_tree()`(`drivers/of/fdt.c:1282`) |
| **导出 sysfs** | `driver_init()` → `of_core_init()` | 在 `/sys/firmware/devicetree/` 下镜像整棵树 | `of_core_init()`(`drivers/of/base.c:201`) |
| **创建设备** | `arch_initcall_sync` | 遍历带 `compatible` 的节点,创建 `platform_device`(或 AMBA 设备) | `of_platform_default_populate_init()`(`drivers/of/platform.c:501`) |

之后驱动在 `probe()` 中通过 `of_property_read_*()` 读取属性、通过 `of_parse_phandle*()` 找到引用的节点(时钟、复位、GPIO、regulator……),这些引用关系同时被 **fw_devlink** 用来建立设备链接,保证 supplier 先 probe。

与 ACPI 的对比见 [28-acpi-enumeration.md](./28-acpi-enumeration.md):两者都是"固件描述硬件",但 DT 是静态声明式、ACPI 是带方法的动态表;内核通过 `fwnode_handle` 把它们统一到同一套 API 下。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct device_node` | 树中的一个节点 | `include/linux/of.h:48` |
| `struct property` | 节点中的一个属性:`name` + `length` + `value` | `include/linux/of.h`(前向声明,定义在 `drivers/of/of_private.h`) |
| `struct of_phandle_args` | 一个 phandle 引用及其参数(如 `<&gpio0 5 0>`) | `include/linux/of.h:71` |
| `struct of_phandle_iterator` | 遍历 phandle 列表的迭代器 | `include/linux/of.h:77` |
| `struct of_device_id` | 驱动的 DT 匹配表项 | `include/linux/device-id/of.h:8` |
| `struct fwnode_handle` | 固件节点抽象,`device_node.fwnode` 嵌入其中 | `include/linux/fwnode.h` |
| `struct of_changeset` | 设备树变更集(overlay/动态修改用) | `include/linux/of.h` |
| `struct alias_prop` | `/aliases` 中的一条别名 | `drivers/of/of_private.h` |
| `initial_boot_params` | 指向原始 FDT blob | `drivers/of/fdt.c` |
| `of_root` | 根节点(`/`) | `drivers/of/base.c` |
| `of_kset` | `/sys/firmware/devicetree` 这个 kset | `drivers/of/of_private.h` |
| `phandle_cache[]` | phandle → device_node 的哈希缓存 | `drivers/of/base.c` |

### 2.1 `struct device_node`

`include/linux/of.h:48`

```c
struct device_node {
	const char *name;		/* 节点名,"@" 之前的部分,如 "i2c" */
	phandle phandle;		/* 节点的 phandle(若声明),用于被引用 */
	const char *full_name;		/* 完整路径,如 "/soc/i2c@2000000" */
	struct fwnode_handle fwnode;	/* 嵌入的固件节点抽象,是 of_node 与 swnode/acpi 的统一接口 */

	struct property *properties;	/* 属性链表 */
	struct property *deadprops;	/* 已删除(动态修改时)的属性 */
	struct device_node *parent;
	struct device_node *child;	/* 第一个子节点 */
	struct device_node *sibling;	/* 下一个兄弟节点 */
#if defined(CONFIG_OF_KOBJ)
	struct kobject kobj;		/* /sys/firmware/devicetree/... 下的目录 */
#endif
	unsigned long _flags;		/* OF_POPULATED、OF_POPULATED_BUS、OF_DETACHED 等 */
	void *data;			/* 附加数据(如 of_device_ptr) */
};
```

节点只有 `child`/`sibling` 单链,遍历子节点用 `for_each_child_of_node_scoped(parent, child)`(`include/linux/of.h:1556`)或 `for_each_available_child_of_node()`(跳过 `status != "okay"`)。

### 2.2 `struct of_device_id`

`include/linux/device-id/of.h:8`

```c
struct of_device_id {
	char name[32];		/* 匹配节点名(很少用,通常为空) */
	char type[32];		/* 匹配 device_type 属性(很少用) */
	char compatible[128];	/* 匹配 compatible 属性(最常用) */
	const void *data;	/* 命中后可通过 of_device_get_match_data() 取回 */
};
```

匹配表以 `{ }` 空项结尾,`__of_match_node()`(`drivers/of/base.c:1157`)遍历每一项,`__of_device_is_compatible()`(`:355`)对 `compatible`/`type`/`name` 三项打分,**分数最高者胜**(这样可以先用具体兼容名、再用通用兼容名作为回退)。

### 2.3 FDT blob 的内存布局

```text
struct fdt_header {          ← 32 字节,magic = 0xd00dfeed
	u32 magic; u32 totalsize; u32 off_dt_struct; u32 off_dt_strings;
	u32 off_mem_rsvmap; u32 version; u32 last_comp_version; ...
};
内存保留块(rsvmap)      ← (addr, size) 对,0 结尾
结构块(dt_struct)         ← FDT_BEGIN_NODE / 属性 / FDT_END_NODE / FDT_END 标记序列
字符串块(dt_strings)      ← 属性名去重后集中存放
```

展开时 `unflatten_dt_nodes()`(`drivers/of/fdt.c:270`)先扫一遍算出需要多少内存,**第二次**才真正创建 `device_node` 和 `property`;`__unflatten_device_tree()`(`:351`)在两次扫描之间用 `dt_alloc()` 一次性分配整块内存,末尾写 `0xdeadbeef` 作为越界检测哨兵。

## 3. 核心流程

### 3.1 从 bootloader 到 `device_node` 树

```mermaid
flowchart TD
    BL["bootloader:r2/x0 指向 FDT blob<br/>(arm64:r0;arm:r2;riscv:a1;x86:device_tree= 参数)"]
    ARCH["arch/*/kernel/setup*.S / head*.S<br/>把指针保存为 initial_boot_params"]
    EID["early_init_dt_scan() / early_init_dt_verify()<br/>drivers/of/fdt.c:1247"]
    EID1["early_init_dt_scan_nodes()<br/>:1228"]
    EID2["early_init_dt_scan_chosen():bootargs、stdout-path、initrd-*<br/>:1091"]
    EID3["early_init_dt_scan_memory():/memory 节点 → memblock"]
    UDT["unflatten_device_tree()<br/>:1282"]
    UDT1["fdt_scan_reserved_mem_late():/reserved-memory"]
    UDT2["__unflatten_device_tree(initial_boot_params, NULL, &of_root, ...)"]
    UDT3["of_alias_scan():/aliases → alias_prop 链表"]
    OCI["of_core_init()<br/>drivers/base/init.c → drivers/of/base.c:201"]
    OCI1["kset_create_and_add('devicetree')"]
    OCI2["for_each_of_allnodes: __of_attach_node_sysfs(np)"]
    OCI3["proc_symlink('/proc/device-tree')"]
    POP["of_platform_default_populate_init()<br/>drivers/of/platform.c:501(arch_initcall_sync)"]
    BL --> ARCH --> EID --> EID1 --> EID2 --> EID3 --> UDT --> UDT1 --> UDT2 --> UDT3 --> OCI --> POP
```

### 3.2 `of_platform_populate()`:从节点到 `platform_device`

`drivers/of/platform.c:443`

```mermaid
flowchart TD
    P["of_platform_populate(root, matches, lookup, parent)"]
    P1["device_links_supplier_sync_state_pause()"]
    P2["for_each_child_of_node_scoped(root, child):<br/>of_platform_bus_create(child, matches, lookup, parent, strict=true)"]
    BC["of_platform_bus_create(bus, ...)"]
    BC1{"strict 且无 compatible?"} -- 是 --> SKIP["跳过(纯容器节点)"]
    BC2{"在 of_skipped_node_table 中?"} -- 是 --> SKIP
    BC3{"已 OF_POPULATED_BUS?"} -- 是 --> SKIP
    BC4["of_dev_lookup():查找 of_dev_auxdata(老式 board 文件的 platform_data 覆盖)"]
    BC5{"compatible 含 arm,primecell?"} -- 是 --> AMBA["of_amba_device_create()"]
    BC5 -- 否 --> PD["of_platform_device_create_pdata()"]
    PD --> PD1["of_device_is_available() 且 test_and_set OF_POPULATED"]
    PD1 --> PD2["of_device_alloc(np, bus_id, parent)"]
    PD2 --> PD3["设置 32 位 DMA 掩码、bus=platform_bus_type、platform_data、of_msi_configure()"]
    PD3 --> PD4["of_device_add() → platform_device_add() → device_add()"]
    PD4 --> PD5{"of_match_node(matches, bus)?"}
    PD5 -- 是 --> REC["递归:for_each_child_of_node_scoped(bus, child)<br/>of_platform_bus_create(child, ..., &dev->dev)"]
    PD5 -- 否 --> DONE
    REC --> DONE["of_node_set_flag(bus, OF_POPULATED_BUS)"]
    AMBA --> DONE
    DONE --> P3["device_links_supplier_sync_state_resume()"]
```

关键规则:

- **只有带 `compatible` 的节点才会创建设备**(`strict=true`),`/soc`、`/` 这类容器节点靠 `simple-bus`/`simple-mfd`/`isa`/`arm,amba-bus` 这些 `matches` 项决定是否递归进去;
- **`OF_POPULATED`** 标志防止同一节点被创建两次(例如总线驱动对自己的子节点调 `devm_of_platform_populate()`,而全局 populate 又扫到它);
- **`status` 不是 `okay`**(`of_device_is_available()` 为假)的节点跳过;
- **设备名**由 `of_device_make_bus_id()`(`drivers/of/device.c:283`)生成:有 `reg` 且可翻译时为 `<地址>.<节点名>`(如 `2000000.i2c`);否则用 `kbasename(full_name)`(如 `gpio-keys`),重名时向上拼父节点名。

`of_device_alloc()`(`drivers/of/platform.c:97`)把 DT 中的 `reg` 属性转换成 `IORESOURCE_MEM` 资源:

```c
num_reg = of_address_count(np);		/* reg 中有几组 (address, size) */
if (num_reg) {
	res = kzalloc_objs(*res, num_reg);
	dev->num_resources = num_reg;
	dev->resource = res;
	for (i = 0; i < num_reg; i++, res++) {
		rc = of_address_to_resource(np, i, res);	/* 经 #address-cells/#size-cells 和 ranges 翻译 */
		WARN_ON(rc);
	}
}
```

**中断不在这里转换**:`platform_get_irq()` 时才通过 `of_irq_get()` 按需解析,因为那时 irq_domain 通常已经注册。

### 3.3 驱动如何读取属性

| 需求 | API | 说明 |
| ---- | --- | ---- |
| 属性是否存在 | `of_property_present(np, "name")`(`include/linux/of.h:1344`) | 只查链表 |
| 布尔属性 | `of_property_read_bool(np, "name")`(`drivers/of/property.c:45`) | 存在即真(空属性) |
| 整数 | `of_property_read_u32/u64()`(内联,`:1489`) | 单值 |
| 整数数组 | `of_property_read_variable_u32_array(np, name, out, sz_min, sz_max)`(`:405`) | `sz_max` 可为 0 表示不限;`of_property_count_u32_elems()` 先数个数 |
| 字符串 | `of_property_read_string(np, "name", &s)`(`:530`) | 字符串列表中的第一个或指定索引 |
| 字符串匹配 | `of_property_match_string(np, "names", "foo")`(`:560`) | 返回索引 |
| 遍历 u32 列表 | `of_property_for_each_u32(np, name, u)`(`:1516`) | |
| 节点引用 | `of_parse_phandle(np, "clocks", index)`(`include/linux/of.h:1051`,内联封装) | 返回被引用节点(需 `of_node_put()`) |
| 带参数的引用 | `of_parse_phandle_with_args(np, "clocks", "#clock-cells", index, &args)`(`:1455`) | `args.np` + `args.args[]` |
| 遍历引用列表 | `of_for_each_phandle(&it, rc, np, list_name, cells_name, cell_count)` | 基于 `of_phandle_iterator_init/next()`(`:1320`/`:1353`) |
| 按路径找节点 | `of_find_node_by_path("/soc/i2c@2000000")`(`:992`) | 需 `of_node_put()` |
| 按 compatible 找 | `of_find_compatible_node(NULL, NULL, "vendor,foo")`(`:1108`) | 全树搜索 |
| 按 phandle 找 | `of_find_node_by_phandle(phandle)`(`:1276`) | 查 `phandle_cache` |
| 子节点遍历 | `for_each_child_of_node_scoped()`、`of_get_child_by_name()`(`:899`) | |
| 设备匹配信息 | `of_match_device(matches, dev)`(`drivers/of/device.c:25`)、`of_device_get_match_data(dev)`(`:172`) | 后者返回 `of_device_id.data` |

所有返回 `struct device_node *` 的查找函数都**持有引用**,调用者用完必须 `of_node_put()`(`CONFIG_OF_DYNAMIC` 下是 kref 操作,否则为空)。`*_scoped` 宏用 cleanup 机制自动释放。

### 3.4 `of_irq_get()`:中断解析

`drivers/of/irq.c:528`

```c
int of_irq_get(struct device_node *dev, int index)
{
	int rc;
	struct of_phandle_args oirq;
	struct irq_domain *domain;

	rc = of_irq_parse_one(dev, index, &oirq);	/* 解析 interrupts 或 interrupts-extended */
	if (rc)
		return rc;

	domain = irq_find_host(oirq.np);		/* 中断控制器节点对应的 irq_domain */
	if (!domain) {
		rc = -EPROBE_DEFER;			/* 控制器驱动还没注册 → 延迟探测 */
		goto out;
	}

	rc = irq_create_of_mapping(&oirq);		/* hwirq → Linux IRQ */
out:
	of_node_put(oirq.np);
	return rc;
}
```

**`irq_find_host()` 返回 NULL 就是 `-EPROBE_DEFER`** —— 这是设备树平台上延迟探测最常见的来源:设备的 probe 早于中断控制器(如 GIC 的子控制器、GPIO 中断控制器)的 probe。

### 3.5 sysfs 与用户态视图

`of_core_init()`(`drivers/of/base.c:201`)在 `firmware_kobj` 下创建 `devicetree` kset,对每个节点调用 `__of_attach_node_sysfs()`(`drivers/of/kobj.c`),目录名经 `safe_name()` 把非 `[a-zA-Z0-9,_]` 字符替换为 `_`。每个属性是一个只读二进制文件(`of_node_property_read()`),内容就是属性的原始字节。同时 `/proc/device-tree` 是指向 `/sys/firmware/devicetree/base` 的符号链接,供老工具使用。

### 3.6 overlay 与动态修改

- **`of_overlay_fdt_apply()`**(`drivers/of/overlay.c:1009`):把一个额外的 FDT blob 应用到当前树上(新增节点/属性、覆盖属性),用于运行时描述可插拔硬件(FPGA、扩展板)。overlay 中的 `fragment@N { __overlay__ { ... } }` 被 `target` 属性或符号解析到基树中的目标节点;
- **`of_changeset_*()`**(`drivers/of/dynamic.c`):驱动代码直接增删节点/属性并一次性 `of_changeset_apply()`(`:791`);
- 修改后通过 `of_reconfig_notifier` 通知枚举层 `of_platform_notify()`(`drivers/of/platform.c:727`)创建或删除对应的 `platform_device`。

## 4. 关键代码走读

### 4.1 `__unflatten_device_tree()`:两遍扫描

`drivers/of/fdt.c:351`(节选)

```c
void *__unflatten_device_tree(const void *blob,
			      struct device_node *dad,
			      struct device_node **mynodes,
			      void *(*dt_alloc)(u64 size, u64 align),
			      bool detached)
{
	int size;
	void *mem;
	int ret;

	if (fdt_check_header(blob)) {
		pr_err("Invalid device tree blob header\n");
		return NULL;
	}

	/* First pass, scan for size */
	size = unflatten_dt_nodes(blob, NULL, dad, NULL);	/* mem==NULL:只统计 */
	if (size <= 0)
		return NULL;

	size = ALIGN(size, 4);

	/* Allocate memory for the expanded device tree */
	mem = dt_alloc(size + 4, __alignof__(struct device_node));
	if (!mem)
		return NULL;

	*(__be32 *)(mem + size) = cpu_to_be32(0xdeadbeef);	/* 哨兵 */

	/* Second pass, do actual unflattening */
	ret = unflatten_dt_nodes(blob, mem, dad, mynodes);

	if (be32_to_cpup(mem + size) != 0xdeadbeef)
		pr_warn("End of tree marker overwritten: %08x\n",
			be32_to_cpup(mem + size));

	/* ... */
	return mem;
}
```

早期启动时 `dt_alloc` 是 `early_init_dt_alloc_memory_arch()`(从 memblock 分配),运行时(overlay)则是 `kernel_tree_alloc()`(kzalloc)。

### 4.2 `of_get_property()` 与 `of_find_property()`

`drivers/of/base.c:316`、`:246`

```c
struct property *of_find_property(const struct device_node *np,
				  const char *name, int *lenp)
{
	struct property *pp;

	if (!np)
		return NULL;

	raw_spin_lock_irqsave(&devtree_lock, flags);	/* 与动态修改互斥 */
	pp = __of_find_property(np, name, lenp);
	raw_spin_unlock_irqrestore(&devtree_lock, flags);

	return pp;
}

const void *of_get_property(const struct device_node *np, const char *name,
			    int *lenp)
{
	struct property *pp = of_find_property(np, name, lenp);

	return pp ? pp->value : NULL;
}
```

属性值是**大端**(`__be32`)字节序列,所以读取时要用 `be32_to_cpup()` 转换,这也是 `of_property_read_u32()` 内部做的事。

### 4.3 `of_property_read_variable_u32_array()`:带范围检查的数组读取

`drivers/of/property.c:405`

```c
int of_property_read_variable_u32_array(const struct device_node *np,
			       const char *propname, u32 *out_values,
			       size_t sz_min, size_t sz_max)
{
	size_t sz, count;
	const __be32 *val = of_find_property_value_of_size(np, propname,
						(sz_min * sizeof(*out_values)),
						(sz_max * sizeof(*out_values)),
						&sz);

	if (IS_ERR(val))
		return PTR_ERR(val);

	if (!sz_max)
		sz = sz_min;
	else
		sz /= sizeof(*out_values);

	count = sz;
	while (count--)
		*out_values++ = be32_to_cpup(val++);

	return sz;
}
```

错误码:`-EINVAL` 属性不存在、`-ENODATA` 属性无值、`-EOVERFLOW` 长度不在 `[sz_min, sz_max]` 内。`of_property_read_u32(np, name, &val)` 是 `sz_min = sz_max = 1` 的封装。

### 4.4 `of_match_device()` 与 `of_device_get_match_data()`

`drivers/of/device.c:25`、`:172`

```c
const struct of_device_id *of_match_device(const struct of_device_id *matches,
					   const struct device *dev)
{
	if (!matches || !dev->of_node || dev_of_node_reused(dev))
		return NULL;
	return of_match_node(matches, dev->of_node);
}

const void *of_device_get_match_data(const struct device *dev)
{
	const struct of_device_id *match;

	match = of_match_device(dev->driver->of_match_table, dev);
	if (!match)
		return NULL;

	return match->data;
}
```

`dev_of_node_reused()` 检查 `DEV_FLAG_OF_NODE_REUSED`:当一个设备节点被多个设备共享(如 PCI host 桥与其下的 platform 设备)时不允许通过 OF 表匹配,避免误绑定。驱动最常用的写法是:

```c
static const struct of_device_id foo_of_match[] = {
	{ .compatible = "vendor,foo-v1", .data = &foo_v1_cfg },
	{ .compatible = "vendor,foo-v2", .data = &foo_v2_cfg },
	{ }
};
...
const struct foo_cfg *cfg = of_device_get_match_data(dev);	/* 也可以用 device_get_match_data() 同时兼容 ACPI */
```

### 4.5 `of_platform_bus_create()`:递归创建

`drivers/of/platform.c:325`(节选,见第 3.2 节流程图)。要点是 **`of_match_node(matches, bus)` 判断是否递归**:`matches` 默认是 `simple-bus`、`simple-mfd`、`isa`、`arm,amba-bus`,只有这些"容器"节点才把子节点也创建为设备,其他普通设备的子节点由它们自己的驱动(如 I2C 控制器)负责枚举。

### 4.6 `of_device_make_bus_id()`:设备名的来源

`drivers/of/device.c:283`,见第 3.2 节。这解释了 `/sys/bus/platform/devices/` 下为什么既有 `2000000.i2c` 这样的地址名,也有 `gpio-keys` 这样的节点名,以及 `soc:gpio-keys` 这种父节点前缀形式(重名回退)。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_OF` | 设备树支持总开关 | 整个 `drivers/of/` |
| `CONFIG_OF_EARLY_FLATTREE` | 启动早期(`setup_arch()` 阶段)就能解析 FDT | `drivers/of/fdt.c` 中 `unflatten_device_tree()` 等 |
| `CONFIG_OF_UNITTEST` | `of_unittest()` 自检(需要 `test_data` 设备树) | `drivers/of/unittest.c` |
| `CONFIG_OF_OVERLAY` | 支持 overlay | `drivers/of/overlay.c` |
| `CONFIG_OF_DYNAMIC` | 支持运行时增删节点/属性;`of_node_get/put()` 真正计数 | `drivers/of/dynamic.c`、`include/linux/of.h:128` |
| `CONFIG_OF_KOBJ` | 在 `/sys/firmware/devicetree` 暴露节点 | `drivers/of/kobj.c` |
| `CONFIG_OF_RESERVED_MEM` | `/reserved-memory` 节点处理 | `drivers/of/of_reserved_mem.c` |
| `CONFIG_OF_NUMA` | 从 DT 解析 NUMA 拓扑 | `drivers/of/of_numa.c` |

| 接口 | 内容 |
| ---- | ---- |
| `/sys/firmware/fdt` | 原始 FDT blob(`of_fdt_raw_init()`,`drivers/of/fdt.c:1331`;CRC 校验通过才创建) |
| `/sys/firmware/devicetree/` | 整棵树的镜像,属性为二进制文件 |
| `/proc/device-tree` | 指向上者的符号链接 |
| `/sys/bus/platform/devices/<dev>/of_node` | 指向设备对应的 DT 节点目录 |
| `/sys/bus/platform/devices/<dev>/of_node/modalias` | `of:NxxxTyyyCcompatible` 形式的别名 |
| `/sys/firmware/devicetree/base/__symbols__/` | overlay 用的符号表(`__symbols__` 节点) |

## 6. 与其他模块的交互

- **platform 总线**:DT 节点默认创建为 platform 设备,`platform_match()` 的 OF 分支,见 [26-platform.md](./26-platform.md)。
- **设备模型 / 绑定**:`device_set_node()` 设置 `dev->fwnode`/`of_node`;fw_devlink 根据 DT 引用建链,见 [23-driver-model.md](./23-driver-model.md)、[24-driver-bind.md](./24-driver-bind.md)。
- **sysfs / uevent**:`of_core_init()`、`of_device_uevent()` 添加 `OF_*` 变量,见 [25-sysfs.md](./25-sysfs.md)。
- **中断**:`of_irq_get()` 经 irq_domain 映射,见 [../interrupt/07-irq.md](../interrupt/07-irq.md)。
- **启动流程**:各架构如何把 DTB 传给内核,见 [../arch/arm64/00-boot.md](../arch/arm64/00-boot.md)、[../arch/riscv/00-boot.md](../arch/riscv/00-boot.md)、[../arch/arm/00-boot.md](../arch/arm/00-boot.md)。
- **时钟 / pinctrl / GPIO / regulator**:这些子系统都提供 `of_*_get()` API,内部用 `of_parse_phandle_with_args()` 解析 `clocks`、`pinctrl-N`、`*-gpios`、`*-supply` 属性。
- **ACPI**:在 DT 和 ACPI 都存在的系统(如 arm64 SBBR + DT 描述的 SoC 外设)上,`acpi_of_match_device()` 允许用 `compatible` 匹配 ACPI 设备,见 [28-acpi-enumeration.md](./28-acpi-enumeration.md)。

## 7. 参考资料

- `Documentation/devicetree/usage-model.rst` —— 设备树在内核中的使用模型(驱动作者必读)
- `Documentation/devicetree/kernel-api.rst` —— OF 内核 API 参考
- `Documentation/devicetree/changesets.rst` —— `of_changeset` API
- `Documentation/devicetree/overlay-notes.rst` —— overlay 机制
- `Documentation/devicetree/dynamic-resolution-notes.rst` —— 符号解析
- `Documentation/devicetree/bindings/` —— 所有 `*-bindings.yaml` 绑定规范(`yaml` 化的 DT ABI 文档)
- `scripts/dtc/` —— 设备树编译器;`Documentation/devicetree/bindings/writing-schema.rst` —— 如何写绑定
- 相关文档:
  - [26-platform.md](./26-platform.md) —— `of_platform_populate()` 的产物
  - [28-acpi-enumeration.md](./28-acpi-enumeration.md) —— 另一种固件描述
  - [25-sysfs.md](./25-sysfs.md) —— `/sys/firmware/devicetree/` 的实现基础
  - [../interrupt/07-irq.md](../interrupt/07-irq.md) —— `of_irq_get()` 之后的 irq_domain 映射
