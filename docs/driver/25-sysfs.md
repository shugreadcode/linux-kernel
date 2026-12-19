# 25 kobject 与 sysfs

> **对应源码**:`lib/kobject.c`、`lib/kobject_uevent.c`、`fs/sysfs/dir.c`、`fs/sysfs/file.c`、`fs/sysfs/symlink.c`、`fs/sysfs/group.c`、`fs/sysfs/mount.c`、`fs/kernfs/dir.c`、`fs/kernfs/file.c`、`fs/kernfs/inode.c`、`fs/kernfs/mount.c`、`include/linux/kobject.h`、`include/linux/sysfs.h`、`include/linux/kernfs.h`、`drivers/base/core.c`(设备属性部分)
> **内核版本**:v7.3.9

## 1. 概述

设备模型中的每个对象(设备、驱动、总线、类)都要在用户态"看得见":有目录、有属性文件、能被 udev 感知到增删。承担这件事的是三层结构:

```text
kobject (lib/kobject.c)        对象:名字、parent、kref、ktype 回调
   │ 每个 kobject 对应一个目录
   ▼
sysfs (fs/sysfs/)              把 kobject 树映射成目录树;把 struct attribute 映射成文件;
   │                           show()/store() 通过 ktype->sysfs_ops 分派
   ▼
kernfs (fs/kernfs/)            通用的"内核文件系统"基础设施:节点、权限、激活引用、seq_file、poll;
                               sysfs、cgroupfs、debugfs(部分)都建立在它之上
```

uevent(用户态事件)是第四部分:当 kobject 增删时,`kobject_uevent()` 组装 `ACTION=`/`DEVPATH=`/`SUBSYSTEM=`/`MODALIAS=` 等环境变量,通过 netlink 组播给 udev,并(可选地)调用 `uevent_helper`。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct kobject` | 见 [23-driver-model.md](./23-driver-model.md) 第 2.1 节 | `include/linux/kobject.h:64` |
| `struct kobj_type` | `release`、`sysfs_ops`、`default_groups`、命名空间与 ownership 回调 | `include/linux/kobject.h:116` |
| `struct kset` | kobject 集合 + `uevent_ops` | `include/linux/kobject.h:235` |
| `struct kset_uevent_ops` | `filter`(是否发送)、`name`(SUBSYSTEM=)、`uevent`(追加变量) | `include/linux/kobject.h:133` |
| `struct kobj_uevent_env` | uevent 环境变量缓冲:`envp[]` + `buf` | `include/linux/kobject.h:125` |
| `struct attribute` | 一个 sysfs 文件:`name` + `mode` | `include/linux/sysfs.h:30` |
| `struct attribute_group` | 一组属性,可带 `name`(子目录)和 `is_visible`(动态权限) | `include/linux/sysfs.h:105` |
| `struct sysfs_ops` | `show`/`store` 分派函数 | `include/linux/sysfs.h:392` |
| `struct kernfs_node` | kernfs 节点;kobject 的 `sd` 直接指向它 | `include/linux/kernfs.h` |
| `struct kernfs_ops` | kernfs 文件操作:`seq_show`/`read`/`write`/`open`/`poll` 等 | `include/linux/kernfs.h:280` |
| `struct kernfs_open_file` | 一次 open 的状态:`kn`、`prealloc_buf`、`seq_file`、`priv` | `include/linux/kernfs.h` |
| `struct bin_attribute` | 二进制属性(读/写/mmap 回调,大小可 > PAGE_SIZE) | `include/linux/sysfs.h:311` |
| `struct device_attribute` | 把 `struct attribute` 与设备绑定的 show/store | `include/linux/device.h:111` |

### 2.1 `struct attribute` 与 `struct attribute_group`

`include/linux/sysfs.h:30`

```c
struct attribute {
	const char		*name;
	umode_t			mode;		/* 0444 只读、0644 读写、0200 只写 */
#ifdef CONFIG_DEBUG_LOCK_ALLOC
	bool			ignore_lockdep:1;
	struct lock_class_key	*key;
	struct lock_class_key	skey;
#endif
};
```

`struct attribute_group`(`:105`):

```c
struct attribute_group {
	const char		*name;			/* 非 NULL 时创建子目录 */
	umode_t			(*is_visible)(struct kobject *, struct attribute *, int);	/* 返回 0 表示不创建 */
	umode_t			(*is_bin_visible)(struct kobject *, const struct bin_attribute *, int);
	size_t			(*bin_size)(struct kobject *, const struct bin_attribute *, int);
	union {
		struct attribute	**attrs;
		const struct attribute	*const *attrs_const;
	};
	const struct bin_attribute	*const *bin_attrs;
};
```

`attribute` 本身**不带回调**,回调在 `ktype->sysfs_ops` 里,签名只认 `struct kobject *` 和 `struct attribute *`。所以每种对象都要自己定义一个"带回调的结构"并把它嵌入/强转:

| 对象类型 | 属性结构 | 宏 | 分派函数 |
| -------- | -------- | -- | -------- |
| 设备 | `struct device_attribute` | `DEVICE_ATTR_RW/RO/WO`、`DEVICE_ATTR_ADMIN_RW` | `dev_attr_show/store`(`drivers/base/core.c:2483`、`:2501`) |
| 驱动 | `struct driver_attribute` | `DRIVER_ATTR_RW/RO/WO` | `drv_attr_show/store`(`drivers/base/bus.c:105`、`:117`) |
| 总线 | `struct bus_attribute` | `BUS_ATTR_RW/RO/WO` | `bus_attr_show/store`(`drivers/base/bus.c:150`、`:163`) |
| 类 | `struct class_attribute` | `CLASS_ATTR_RW/RO/WO` | `class_attr_show/store`(`drivers/base/class.c:69`、`:81`) |
| 通用 kobject | `struct kobj_attribute` | `__KOBJ_ATTR_RW/RO/WO` | `kobj_attr_show/store`(`lib/kobject.c:820`、`:834`) |

`DEVICE_ATTR(foo, 0644, foo_show, foo_store)` 展开(`include/linux/device.h:242`):

```c
struct device_attribute dev_attr_foo = {
	.attr	= { .name = "foo", .mode = 0644 },
	.show	= foo_show,
	.store	= foo_store,
};
```

### 2.2 `struct kset_uevent_ops` 与 `struct kobj_uevent_env`

`include/linux/kobject.h:133`、`:125`

```c
struct kset_uevent_ops {
	int (* const filter)(const struct kobject *kobj);		/* 返回 0 则丢弃事件 */
	const char *(* const name)(const struct kobject *kobj);		/* SUBSYSTEM= 的值 */
	int (* const uevent)(const struct kobject *kobj, struct kobj_uevent_env *env);	/* 追加变量 */
};

struct kobj_uevent_env {
	char *argv[3];			/* uevent_helper 的 argv:[0]=helper, [1]=subsystem, NULL */
	char *envp[UEVENT_NUM_ENVP];	/* 环境变量指针数组 */
	int envp_idx;
	char buf[UEVENT_BUFFER_SIZE];	/* 环境变量字符串实际存放处 */
	int buflen;
};
```

设备 kset 的 `uevent_ops` 是 `device_uevent_ops`(`drivers/base/core.c:2793`):`filter` 排除未初始化/未注册的对象(`dev_uevent_filter`,`:2673`),`name` 返回设备所在 kset 的名字(`dev_uevent_name`,`:2687`),`uevent` 是 `dev_uevent()`(`:2727`)。

## 3. 核心流程

### 3.1 对象到目录:`kobject_add()` → `sysfs_create_dir_ns()`

```mermaid
flowchart LR
    K["kobject_add(kobj, parent, fmt)或 kobject_init_and_add()<br/>lib/kobject.c:410 / :448"]
    KAV["kobject_add_vargs():kobject_set_name_vargs()"]
    KAI["kobject_add_internal()<br/>lib/kobject.c:210"]
    KAI1["parent 为空则取 kset->kobj;<br/>kobj_kset_join() 挂到 kset->list"]
    CD["create_dir(kobj)<br/>lib/kobject.c:67"]
    SCD["sysfs_create_dir_ns(kobj, ns)<br/>fs/sysfs/dir.c:40"]
    KC["kernfs_create_dir_ns(parent, name, 0755, uid, gid, kobj, ns)<br/>→ kobj->sd = kn"]
    DG["sysfs_create_groups(kobj, ktype->default_groups)"]
    NS["若 ktype->child_ns_type:sysfs_enable_ns(sd)"]
    SG["sysfs_get(kobj->sd):多持一个引用,防止祖先先消失"]
    K --> KAV --> KAI --> KAI1 --> CD --> SCD --> KC --> DG --> NS --> SG
```

要点:

- **`kobj->sd` 是 kernfs 节点**,目录的"实体";kobject 与 kernfs 节点之间是 1:1 映射,kernfs 节点的 `priv` 指回 kobject(`sysfs_file_kobj()` 用它还原);
- **目录的 parent** 来自 `kobj->parent->sd`,没有 parent 则挂到 `sysfs_root_kn`(即 `/sys/`);
- **`sysfs_get()` 多持一个 `sd` 引用**,因为祖先目录被删时会把子节点一起从 kernfs 树上摘掉,但 kobject 可能还活着,需要保证 `kobj->sd` 不被释放;
- **命名空间**:`kobj_child_ns_ops()` 返回非空(如网络命名空间的 `net_ns`)时给节点打上 `KERNFS_NS` 标志,同一个 kobject 在不同命名空间中呈现不同内容。

### 3.2 属性到文件:`sysfs_create_file()` → `kernfs`

```mermaid
flowchart LR
    DC["device_create_file(dev, attr)<br/>drivers/base/core.c:3120"]
    SCF["sysfs_create_file_ns(kobj, attr, ns)<br/>fs/sysfs/file.c:367"]
    SAF["sysfs_add_file_mode_ns(parent_sd, attr, mode, uid, gid, ns)<br/>fs/sysfs/file.c:276"]
    OPS{"ktype->sysfs_ops 有 show/store?"}
    O1["sysfs_file_kfops_ro / rw / wo"]
    KCF["__kernfs_create_file(parent, name, mode, PAGE_SIZE, ops, attr, ...)<br/>fs/kernfs/dir.c"]
    DC --> SCF --> SAF --> OPS --> O1 --> KCF
```

`sysfs_add_file_mode_ns()` 根据 `sysfs_ops` 提供了哪些回调选择一组 `kernfs_ops`(只读/读写/只写),并把 `attr` 作为 `kn->priv` 存进去 —— 这就是读取时能找回 `struct attribute *` 的地方。

**`is_visible` 机制**:`sysfs_create_group()`(以及设备用的 `device_add_groups()`,`drivers/base/core.c:2910`)对组内每个属性先调用 `is_visible()`;返回 0 就不创建文件,返回的 mode 覆盖属性里的 mode。这是**按设备实例裁剪属性**的标准方法(如只在支持 wakeup 的设备上创建 `power/wakeup`,`drivers/base/power/sysfs.c:691`)。

### 3.3 读一个 sysfs 文件

```mermaid
sequenceDiagram
    participant U as 用户态 read()
    participant V as VFS
    participant KF as fs/kernfs/file.c
    participant SF as fs/sysfs/file.c
    participant D as drivers/base/core.c
    participant DRV as 驱动的 foo_show()
    U->>V: read(fd, buf, n)
    V->>KF: kernfs_fop_read_iter() (file.c:293)
    Note over KF: 节点带 KERNFS_HAS_SEQ_SHOW
    KF->>KF: seq_read_iter() → seq_file
    KF->>SF: sysfs_kf_seq_show(sf, v) (file.c:46)
    SF->>SF: sysfs_file_ops(kn) 取 ktype->sysfs_ops
    SF->>SF: seq_get_buf():获得 ≥ PAGE_SIZE 的页缓冲,清零
    SF->>D: ops->show(kobj, kn->priv, buf)
    D->>D: dev_attr_show():attribute → device_attribute,kobj → device
    D->>DRV: dev_attr->show(dev, dev_attr, buf)
    DRV-->>D: 返回写入长度(应使用 sysfs_emit())
    D-->>SF: len
    SF->>SF: len >= PAGE_SIZE 则 WARN 并截断为 PAGE_SIZE-1
    SF-->>KF: seq_commit(count)
    KF-->>U: 拷贝到用户缓冲
```

关键约束:

- **`show()` 的缓冲区恰好一页**(`PAGE_SIZE`),返回值 `>= PAGE_SIZE` 会被 `WARN` 并截断(`sysfs_kf_seq_show()` 与 `dev_attr_show()` 都检查),所以要在一页内写完;
- **必须用 `sysfs_emit()`/`sysfs_emit_at()`**(`fs/sysfs/file.c:751`)而不是 `sprintf()`:它们以 `PAGE_SIZE` 为上限,并且 `WARN` 检查 `buf` 必须页对齐;
- **`show()` 可能被并发调用**,不能依赖上一次的输出,也不应有副作用;
- 普通 sysfs 文件还有一条 `sysfs_kf_read()`(`:106`)路径(非 seq_file,使用 `prealloc_buf`),适用于 `SYSFS_PREALLOC` 的属性;两种路径都最终调用 `ops->show()`。

### 3.4 写一个 sysfs 文件

`kernfs_fop_write_iter()`(`fs/kernfs/file.c:310`)把用户数据**一次性**拷入内核缓冲(最多 `PAGE_SIZE`,除非 kernfs 节点声明了 `atomic_write_len`),尾部补 `\0`,再调用 `sysfs_kf_write()`(`fs/sysfs/file.c:136`)→ `ops->store(kobj, attr, buf, count)` → `dev_attr_store()` → 驱动的 `foo_store()`。

- **不支持分多次写**,每次 `write()` 必须写完整内容;
- 驱动的 `store()` 要自己解析字符串(`kstrtobool()`、`kstrtoint()`、`sysfs_match_string()` 等),并返回接受的字节数(通常直接返回 `count`)。

### 3.5 符号链接

`sysfs_create_link(kobj, target, name)`(`fs/sysfs/symlink.c:89`)在 `kobj` 目录下创建指向 `target` 目录的相对路径符号链接。设备模型大量使用它来建立"多个视角":

| 链接 | 创建位置 | 用途 |
| ---- | -------- | ---- |
| `/sys/bus/<bus>/devices/<dev>` → 设备目录 | `bus_add_device()` | 按总线视角看设备 |
| `/sys/devices/.../<dev>/subsystem` → `/sys/bus/<bus>` | `bus_add_device()` | 从设备回到总线 |
| `/sys/class/<class>/<dev>` → 设备目录 | `device_add_class_symlinks()`(`core.c:3493`) | 按功能视角看设备 |
| `/sys/bus/<bus>/drivers/<drv>/<dev>` → 设备目录 | `driver_sysfs_add()`(`dd.c:484`) | 驱动绑定了哪些设备 |
| `/sys/devices/.../<dev>/driver` → 驱动目录 | `driver_sysfs_add()` | 设备绑定了哪个驱动 |
| `/sys/dev/char/<maj>:<min>` → 设备目录 | `device_create_sys_dev_entry()`(`core.c:3581`) | 按设备号找设备 |
| `/sys/module/<mod>/drivers/<drv>` → 驱动目录 | `module_add_driver()` | 模块提供哪些驱动 |

### 3.6 uevent:`kobject_uevent_env()`

`lib/kobject_uevent.c:476`

```mermaid
flowchart TD
    KE["kobject_uevent(kobj, action)<br/>lib/kobject_uevent.c:657"]
    ENV["kobject_uevent_env(kobj, action, envp_ext)<br/>:476"]
    S1["找到所属 kset:沿 parent 向上直到有 kset 的对象"]
    S2["uevent_suppress? → 丢弃"]
    S3["uevent_ops->filter(kobj) 为 0? → 丢弃"]
    S4["subsystem = uevent_ops->name(kobj) 或 kset 名"]
    S5["add_uevent_var:ACTION= DEVPATH= SUBSYSTEM="]
    S6["追加调用者的 envp_ext[]"]
    S7["uevent_ops->uevent(kobj, env) → dev_uevent():MAJOR/MINOR/DEVNAME/DEVTYPE/DRIVER/MODALIAS/OF_"]
    S8["KOBJ_UNBIND 时 zap_modalias_env()"]
    S9["SEQNUM=<全局递增>"]
    S10["kobject_uevent_net_broadcast():组播到 NETLINK_KOBJECT_UEVENT"]
    S11{"CONFIG_UEVENT_HELPER 且 uevent_helper[0]?"}
    S12["call_usermodehelper_exec(helper, UMH_NO_WAIT)"]
    KE --> ENV --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10 --> S11
    S11 -- 是 --> S12
    S11 -- 否 --> DONE["返回"]
    S10 --> DONE
```

**`kobject_action` 枚举**(`include/linux/kobject.h:53`)与字符串:`KOBJ_ADD`→"add"、`KOBJ_REMOVE`→"remove"、`KOBJ_CHANGE`→"change"、`KOBJ_MOVE`→"move"、`KOBJ_ONLINE`→"online"、`KOBJ_OFFLINE`→"offline"、`KOBJ_BIND`→"bind"、`KOBJ_UNBIND`→"unbind"。

**`dev_uevent()` 追加的变量**(`drivers/base/core.c:2727`):

| 变量 | 来源 | 用途 |
| ---- | ---- | ---- |
| `MAJOR=`、`MINOR=` | `dev->devt` | udev 创建设备节点 |
| `DEVNAME=`、`DEVMODE=`、`DEVUID=`、`DEVGID=` | `device_get_devnode()` | 节点名、权限、属主 |
| `DEVTYPE=` | `dev->type->name` | 区分同类设备(如 `usb_interface`) |
| `DRIVER=` | `dev_driver_string(dev)` | 已绑定的驱动名 |
| `OF_NAME=`、`OF_FULLNAME=`、`OF_COMPATIBLE_N=`、`OF_MODALIAS=` | `of_device_uevent()`(`drivers/of/device.c:214`) | 设备树信息,供用户态 modprobe |
| `MODALIAS=` | `bus->uevent()`(如 `platform_uevent()` 输出 `MODALIAS=platform:<name>` 或 `of:NxxxT<type>C<compat>`) | **模块自动加载的依据** |
| 其他 | `class->dev_uevent()`、`type->uevent()` | 子系统特有 |

**`MODALIAS` 与模块自动加载**:内核构建时用脚本从 `of_match_table`/`acpi_match_table`/`platform_device_id` 生成模块别名(`MODULE_ALIAS_OF`、`MODULE_ALIAS` 等),写入模块的 `.modinfo` 段;udev 收到 `MODALIAS=` 后调用 `modprobe <modalias>`,内核按别名匹配到模块。这就是设备树里一个 `compatible = "fsl,imx6q-i2c"` 就能自动加载 `i2c-imx.ko` 的原理。`KOBJ_UNBIND` 时 `zap_modalias_env()` 把 `MODALIAS` 清空,避免解绑事件又触发模块加载。

**netlink 组播**:`kobject_uevent_net_broadcast()`(`:382`)把环境变量打包成一个 skb,分别以"未打标签"和"按网络命名空间打标签"两种方式发到 `NETLINK_KOBJECT_UEVENT` 组(`uevent_net_init()`,`:773`);用户态用 `libudev` 或直接 `socket(AF_NETLINK, SOCK_DGRAM, NETLINK_KOBJECT_UEVENT)` 接收。

**`uevent_helper`**(`CONFIG_UEVENT_HELPER`):早期启动没有 udev 时,通过 `/sys/kernel/uevent_helper` 指定一个程序(如 `/sbin/hotplug`),内核用 `call_usermodehelper()` 调用它并传环境变量。现代发行版基本不用。

### 3.7 手动触发 uevent

- **`/sys/.../uevent` 读**:`uevent_show()`(`core.c:2799`)调用 kset 的 `uevent()` 生成变量并以文本形式返回(只含子系统的变量,不含 `ACTION/DEVPATH/SEQNUM`);
- **`/sys/.../uevent` 写**:`uevent_store()`(`:2842`)→ `kobject_synth_uevent()`(`kobject_uevent.c:191`)解析 `"add"`/`"change"` 加上额外的 `KEY=VALUE`,发送合成 uevent;
- **`/sys/bus/<bus>/uevent` 写**:`bus_uevent_store()`(`bus.c:922`)同上。

## 4. 关键代码走读

### 4.1 `kobject_add_internal()`:加入 kset、创建目录

`lib/kobject.c:210`(节选)

```c
static int kobject_add_internal(struct kobject *kobj)
{
	int error = 0;
	struct kobject *parent;

	if (!kobj->name || !kobj->name[0]) {
		WARN(1, "kobject: (%p): attempted to be registered with empty name!\n", kobj);
		return -EINVAL;
	}

	parent = kobject_get(kobj->parent);

	/* join kset if set, use it as parent if we do not already have one */
	if (kobj->kset) {
		if (!parent)
			parent = kobject_get(&kobj->kset->kobj);
		kobj_kset_join(kobj);		/* 挂到 kset->list */
		kobj->parent = parent;
	}

	error = create_dir(kobj);
	if (error) {
		kobj_kset_leave(kobj);
		kobject_put(parent);
		kobj->parent = NULL;
		if (error == -EEXIST)
			pr_err("%s failed for %s with -EEXIST, don't try to register things with the same name in the same directory.\n",
			       __func__, kobject_name(kobj));
	} else
		kobj->state_in_sysfs = 1;

	return error;
}
```

**同一目录下同名会 `-EEXIST`**:这就是 `bus_register()` 对重复总线名、`device_add()` 对重复设备名报错的来源。

### 4.2 `kobject_cleanup()`:释放时自动从 sysfs 摘除

`lib/kobject.c:663`(节选)

```c
static void kobject_cleanup(struct kobject *kobj)
{
	struct kobject *parent = kobj->parent;
	const struct kobj_type *t = get_ktype(kobj);
	const char *name = kobj->name;

	if (t && !t->release)
		pr_debug("'%s' (%p): does not have a release() function, ...");

	/* remove from sysfs if the caller did not do it */
	if (kobj->state_in_sysfs) {
		pr_debug("'%s' (%p): auto cleanup kobject_del\n", kobject_name(kobj), kobj);
		__kobject_del(kobj);
	} else {
		/* avoid dropping the parent reference unnecessarily */
		parent = NULL;
	}

	if (t && t->release)
		t->release(kobj);

	if (name)
		kfree_const(name);

	kobject_put(parent);
}
```

即使调用方忘了 `kobject_del()`,引用计数归零时也会自动把目录从 sysfs 删掉;但没有 `release()` 的 ktype 会被记为"broken"。

### 4.3 `sysfs_kf_seq_show()`:读路径的核心

`fs/sysfs/file.c:46`

```c
static int sysfs_kf_seq_show(struct seq_file *sf, void *v)
{
	struct kernfs_open_file *of = sf->private;
	struct kobject *kobj = sysfs_file_kobj(of->kn);
	const struct sysfs_ops *ops = sysfs_file_ops(of->kn);
	ssize_t count;
	char *buf;

	if (WARN_ON_ONCE(!ops->show))
		return -EINVAL;

	/* acquire buffer and ensure that it's >= PAGE_SIZE and clear */
	count = seq_get_buf(sf, &buf);
	if (count < PAGE_SIZE) {
		seq_commit(sf, -1);
		return 0;
	}
	memset(buf, 0, PAGE_SIZE);

	count = ops->show(kobj, of->kn->priv, buf);
	if (count < 0)
		return count;

	/*
	 * The code works fine with PAGE_SIZE return but it's likely to
	 * indicate truncated result or overflow in normal use cases.
	 */
	if (count >= PAGE_SIZE) {
		WARN(1, "OOB write or bad count %zd at %pS\n", count, ops->show);
		/* Try to struggle along */
		count = PAGE_SIZE - 1;
	}
	seq_commit(sf, count);
	return 0;
}
```

### 4.4 `sysfs_add_file_mode_ns()`:选择 kernfs_ops

`fs/sysfs/file.c:276`(节选)

```c
int sysfs_add_file_mode_ns(struct kernfs_node *parent,
		const struct attribute *attr, umode_t mode, kuid_t uid,
		kgid_t gid, const struct ns_common *ns)
{
	struct kobject *kobj = parent->priv;
	const struct sysfs_ops *sysfs_ops = kobj->ktype->sysfs_ops;
	const struct kernfs_ops *ops = NULL;
	struct kernfs_node *kn;

	/* every kobject with an attribute needs a ktype assigned */
	if (WARN(!sysfs_ops, KERN_ERR
			"missing sysfs attribute operations for kobject: %s\n",
			kobject_name(kobj)))
		return -EINVAL;

	if (mode & SYSFS_PREALLOC) {
		if (sysfs_ops->show && sysfs_ops->store)
			ops = &sysfs_prealloc_kfops_rw;
		else if (sysfs_ops->show)
			ops = &sysfs_prealloc_kfops_ro;
		else if (sysfs_ops->store)
			ops = &sysfs_prealloc_kfops_wo;
	} else {
		if (sysfs_ops->show && sysfs_ops->store)
			ops = &sysfs_file_kfops_rw;
		else if (sysfs_ops->show)
			ops = &sysfs_file_kfops_ro;
		else if (sysfs_ops->store)
			ops = &sysfs_file_kfops_wo;
	}

	if (!ops)
		ops = &sysfs_file_kfops_empty;
	/* ... lockdep key ... */

	kn = __kernfs_create_file(parent, attr->name, mode & 0777, uid, gid,
				  PAGE_SIZE, ops, (void *)attr, ns, key);
	if (IS_ERR(kn)) {
		if (PTR_ERR(kn) == -EEXIST)
			sysfs_warn_dup(parent, attr->name);
		return PTR_ERR(kn);
	}
	return 0;
}
```

### 4.5 `dev_attr_show()`:从 `attribute` 还原到 `device`

`drivers/base/core.c:2483`

```c
static ssize_t dev_attr_show(struct kobject *kobj, struct attribute *attr, char *buf)
{
	struct device_attribute *dev_attr = to_dev_attr(attr);	/* container_of */
	struct device *dev = kobj_to_dev(kobj);			/* container_of */
	ssize_t ret = -EIO;

	if (dev_attr->show)
		ret = dev_attr->show(dev, dev_attr, buf);
	else if (dev_attr->show_const)
		ret = dev_attr->show_const(dev, dev_attr, buf);
	if (ret >= (ssize_t)PAGE_SIZE) {
		printk("dev_attr_show: %pS/%pS returned bad count\n",
				dev_attr->show, dev_attr->show_const);
	}
	return ret;
}
```

这是整个属性机制的"多态"实现:内核不知道驱动定义了什么 `device_attribute`,只知道 `attribute` 和 `kobject`,通过 `container_of` 两次换算找到驱动的回调。`show_const`/`store_const` 变体是为了 CFI(Control Flow Integrity)下允许 `const struct device_attribute *` 签名。

### 4.6 `kobject_uevent_env()`:uevent 的组装与分发

`lib/kobject_uevent.c:476`(节选)

```c
int kobject_uevent_env(struct kobject *kobj, enum kobject_action action,
		       char *envp_ext[])
{
	struct kobj_uevent_env *env;
	const char *action_string = kobject_actions[action];
	const char *devpath = NULL;
	const char *subsystem;
	struct kobject *top_kobj;
	struct kset *kset;
	const struct kset_uevent_ops *uevent_ops;
	int retval = 0;

	if (action == KOBJ_REMOVE)
		kobj->state_remove_uevent_sent = 1;

	/* search the kset we belong to */
	top_kobj = kobj;
	while (!top_kobj->kset && top_kobj->parent)
		top_kobj = top_kobj->parent;

	if (!top_kobj->kset)
		return -EINVAL;		/* 没有 kset 的 kobject 不能发 uevent */

	kset = top_kobj->kset;
	uevent_ops = kset->uevent_ops;

	if (kobj->uevent_suppress)
		return 0;			/* 1. 被抑制 */
	if (uevent_ops && uevent_ops->filter)
		if (!uevent_ops->filter(kobj))
			return 0;			/* 2. 被 filter 丢弃 */

	/* originating subsystem */
	if (uevent_ops && uevent_ops->name)
		subsystem = uevent_ops->name(kobj);
	else
		subsystem = kobject_name(&kset->kobj);
	if (!subsystem)
		return 0;

	env = kzalloc_obj(struct kobj_uevent_env);
	if (!env)
		return -ENOMEM;

	devpath = kobject_get_path(kobj, GFP_KERNEL);	/* /devices/platform/xxx */
	if (!devpath) {
		retval = -ENOENT;
		goto exit;
	}

	/* default keys */
	retval = add_uevent_var(env, "ACTION=%s", action_string);
	if (retval)
		goto exit;
	retval = add_uevent_var(env, "DEVPATH=%s", devpath);
	if (retval)
		goto exit;
	retval = add_uevent_var(env, "SUBSYSTEM=%s", subsystem);
	if (retval)
		goto exit;

	/* keys passed in from the caller */
	if (envp_ext) {
		for (i = 0; envp_ext[i]; i++) {
			retval = add_uevent_var(env, "%s", envp_ext[i]);
			if (retval)
				goto exit;
		}
	}

	/* let the kset specific function add its stuff */
	if (uevent_ops && uevent_ops->uevent) {
		retval = uevent_ops->uevent(kobj, env);	/* dev_uevent() 等 */
		if (retval)
			goto exit;
	}

	switch (action) {
	case KOBJ_ADD:
		kobj->state_add_uevent_sent = 1;
		break;
	case KOBJ_UNBIND:
		zap_modalias_env(env);		/* 清掉 MODALIAS,防止再 modprobe */
		break;
	default:
		break;
	}

	/* we will send an event, so request a new sequence number */
	retval = add_uevent_var(env, "SEQNUM=%llu", atomic64_inc_return(&uevent_seqnum));
	if (retval)
		goto exit;

	retval = kobject_uevent_net_broadcast(kobj, env, action_string, devpath);
	/* ... CONFIG_UEVENT_HELPER 分支 ... */
exit:
	kfree(devpath);
	kfree(env);
	return retval;
}
```

`add_uevent_var()`(`:671`)是 `vsnprintf()` 到 `env->buf + env->buflen` 的封装,成功后把新字符串的指针放进 `env->envp[envp_idx++]`,供 netlink 组播和 `uevent_helper` 使用。

### 4.7 `dev_uevent()`:设备特有的变量

见第 3.6 节的表格;源码在 `drivers/base/core.c:2727`。它按"设备号 → 类型 → 驱动 → 设备树 → 总线 → 类 → 设备类型"的顺序追加变量,后者可以覆盖前者。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_SYSFS` | 是否编译 sysfs;关闭后 `kobject_add()` 仍设置 parent/kset,但不创建目录 | `fs/sysfs/Kconfig`、`create_dir()` |
| `CONFIG_UEVENT_HELPER` / `CONFIG_UEVENT_HELPER_PATH` | 允许 `uevent_helper`;默认路径 | `lib/kobject_uevent.c` 末尾、`drivers/base/Kconfig:7` |
| `CONFIG_DEBUG_KOBJECT_RELEASE` | 延迟释放 | `lib/kobject.c:702` |
| `CONFIG_NET` / `CONFIG_SYSFS` | netlink 组播 uevent | `lib/kobject_uevent.c:773` `uevent_net_init()` |
| `CONFIG_DEBUG_LOCK_ALLOC` | 为每个属性分配 lockdep key;`*_ATTR_IGNORE_LOCKDEP` 宏可用 | `include/linux/sysfs.h:30` |
| `CONFIG_CFI` | 启用 `show_const`/`store_const` 双签名 | `include/linux/device.h:111` |
| `/sys/kernel/uevent_helper` | 写入 helper 路径(需 `CONFIG_UEVENT_HELPER`) | `lib/kobject_uevent.c:844` |
| `/sys/kernel/uevent_seqnum` | 当前 uevent 序号(只读) | — |

## 6. 与其他模块的交互

- **设备模型**:kobject 是 `device`/`bus_type`/`class`/`device_driver` 的底座,见 [23-driver-model.md](./23-driver-model.md)。
- **绑定与探测**:`driver_sysfs_add()` 创建 `driver` 链接和 bind/unbind 文件,见 [24-driver-bind.md](./24-driver-bind.md)。
- **VFS**:sysfs 是一个文件系统(`sysfs_fs_type`),`kernfs_fop_open/read_iter/write_iter` 实现 `file_operations`;`/sys` 的挂载由 `fs/kernfs/mount.c` 处理,见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md)。
- **设备树**:`/sys/firmware/devicetree/` 由 `of_core_init()`(`drivers/of/base.c:201`)创建,每个属性是一个二进制文件(`__of_add_property_sysfs()`,`drivers/of/kobj.c:66`),见 [27-devicetree.md](./27-devicetree.md)。
- **电源管理**:`/sys/.../power/` 属性组,见 [29-driver-pm.md](./29-driver-pm.md)。
- **网络命名空间**:`kobj_ns_type_operations` 让 `/sys/class/net/` 在不同 netns 下显示不同内容。
- **用户态**:udev/systemd-udevd 监听 netlink,根据 `DEVPATH` 在 `/sys` 下读取更多属性,根据 `DEVNAME/MAJOR/MINOR/DEVMODE` 创建 `/dev` 节点(或依赖 devtmpfs),根据 `MODALIAS` 加载模块。
- **cgroup**:cgroupfs 也基于 kernfs(`kernel/cgroup/cgroup.c`),与 sysfs 共享 `kernfs_root` 机制但不共享 `sysfs_root`。

## 7. 参考资料

- `Documentation/core-api/kobject.rst` —— kobject/kset/ktype 设计原理与常见错误(必读)
- `Documentation/filesystems/sysfs.rst` —— sysfs 属性的约定:`sysfs_emit()`、`is_visible`、二进制属性、文本格式规范
- `Documentation/cgroup-v2.rst` —— kernfs 的另一个使用者(cgroupfs),可对照理解 kernfs 节点与激活引用
- `include/linux/sysfs.h` —— `__ATTR_*`、`ATTRIBUTE_GROUPS()`、`bin_attribute`
- `include/linux/kobject.h` —— `kobject`、`kset`、`kset_uevent_ops`、`kobj_uevent_env`
- 相关文档:
  - [23-driver-model.md](./23-driver-model.md) —— kobject 如何被设备模型使用
  - [24-driver-bind.md](./24-driver-bind.md) —— bind/unbind 属性的实现
  - [27-devicetree.md](./27-devicetree.md) —— `/sys/firmware/devicetree/` 与 `MODALIAS` 中的 OF 信息
  - [30-chardev.md](./30-chardev.md) —— `/sys/dev/char/` 与 devtmpfs
