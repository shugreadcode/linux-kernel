# 30 字符设备与设备号

> **对应源码**:`fs/char_dev.c`、`drivers/base/map.c`、`drivers/base/devtmpfs.c`、`drivers/base/core.c`(`device_get_devnode()`)、`fs/inode.c`(`init_special_inode()`)、`include/linux/cdev.h`、`include/linux/kdev_t.h`、`include/linux/fs.h`、`include/linux/kobj_map.h`
> **内核版本**:v7.3.9

## 1. 概述

字符设备(char device)是驱动面向用户态最经典的接口:`/dev/<node>` 上的 `open()`/`read()`/`write()`/`ioctl()` 被直接分派到驱动提供的 `file_operations`。与块设备不同,字符设备没有缓存、按字节流访问、可以随机定义 ioctl,串口、I2C 总线适配器、GPIO、帧缓冲、输入设备、`/dev/mem`、`/dev/null` 都属于这一类。

字符设备层要解决三个问题:

1. **设备号分配**:每个字符设备节点由一个 `dev_t`(`主设备号:次设备号`)标识。主设备号标识驱动,次设备号区分同一驱动下的不同实例;内核维护一张 `主设备号 → 驱动注册区间` 的表,并支持动态分配;
2. **打开时分派**:VFS 看到的 inode 只有 `i_rdev`(设备号),不知道该用哪个 `file_operations`。`chrdev_open()` 在 open 时根据 `i_rdev` 查表找到 `struct cdev`,把 `file->f_op` 替换成驱动的操作表;
3. **节点创建**:设备节点是特殊的 inode(`S_IFCHR`),需要有人创建。现代系统由 **devtmpfs**(内核自动维护的 tmpfs)在 `device_add()` 时创建,老系统由 udev 根据 sysfs 信息创建。

块设备的设备号管理复用同一套 `kobj_map`,但走 `def_blk_fops`;本文只讲字符设备。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `dev_t` | 设备号:`u32`,高 12 位主设备号 + 低 20 位次设备号 | `include/linux/kdev_t.h` |
| `MAJOR()` / `MINOR()` / `MKDEV()` | 设备号拆分/组合宏 | `include/linux/kdev_t.h:10-12` |
| `struct cdev` | 一个字符设备(或一组连续次设备号)的内核表示 | `include/linux/cdev.h:14` |
| `struct char_device_struct` | 设备号区间的注册记录(`chrdevs[]` 哈希表的节点) | `fs/char_dev.c:30` |
| `struct kobj_map` / `struct probe` | 设备号 → cdev 的查找结构 | `drivers/base/map.c:18` |
| `struct file_operations` | 驱动操作表 | `include/linux/fs.h` |
| `def_chr_fops` | 所有字符设备 inode 的默认 `file_operations`,只有 `.open = chrdev_open` | `fs/char_dev.c:449` |
| `chrdevs[]` | 按 `major % 255` 哈希的注册区间链表 | `fs/char_dev.c:42` |
| `cdev_map` | `kobj_map` 实例,open 时查 cdev | `fs/char_dev.c:29` |
| `chrdevs_lock` | 保护 `chrdevs[]` | `fs/char_dev.c:31` |
| `cdev_lock` | 保护 `inode->i_cdev` 与 `cdev->list` | `fs/char_dev.c:343` |

### 2.1 `dev_t` 与主/次设备号

`include/linux/kdev_t.h:7-12`

```c
#define MINORBITS	20
#define MINORMASK	((1U << MINORBITS) - 1)

#define MAJOR(dev)	((unsigned int) ((dev) >> MINORBITS))
#define MINOR(dev)	((unsigned int) ((dev) & MINORMASK))
#define MKDEV(ma,mi)	(((ma) << MINORBITS) | (mi))
```

主设备号范围 `0 .. 2^12-1 = 4095`,但内核实际限制为 `CHRDEV_MAJOR_MAX = 512`(`include/linux/fs.h:2622`);次设备号 20 位,共 2^20 个。`/proc/devices` 的第一列是主设备号。

### 2.2 `struct cdev`

`include/linux/cdev.h:14`

```c
struct cdev {
	struct kobject kobj;		/* 嵌入:用于引用计数和 /sys/cdev? 不暴露到 sysfs,只用 kref */
	struct module *owner;		/* 所属模块,open 时 try_module_get */
	const struct file_operations *ops;	/* 驱动操作表 */
	struct list_head list;		/* 打开过此 cdev 的 inode 链表(inode->i_devices) */
	dev_t dev;			/* 起始设备号 */
	unsigned int count;		/* 覆盖的连续次设备号个数 */
} __randomize_layout;
```

两种分配方式对应两种 `kobj_type`:

| 方式 | 函数 | ktype | 释放时 |
| ---- | ---- | ----- | ------ |
| 静态嵌入在驱动自己的结构里 | `cdev_init()`(`fs/char_dev.c:655`) | `ktype_cdev_default` | `cdev_default_release()` 提醒"kobj 仍嵌入在对象中,不应被释放" |
| 动态分配 | `cdev_alloc()`(`:637`) | `ktype_cdev_dynamic` | `cdev_dynamic_release()` `kfree(cdev)` |

### 2.3 `struct char_device_struct`:`chrdevs[]` 的节点

`fs/char_dev.c:30`

```c
static struct char_device_struct {
	struct char_device_struct *next;
	unsigned int major;
	unsigned int baseminor;		/* 区间起始次设备号 */
	int minorct;			/* 区间长度 */
	char name[64];			/* /proc/devices 中显示的名字 */
	struct cdev *cdev;		/* 由 __register_chrdev() 同时创建的 cdev */
} *chrdevs[CHRDEV_MAJOR_HASH_SIZE];	/* #define CHRDEV_MAJOR_HASH_SIZE 255 */
```

### 2.4 `struct kobj_map` 与 `struct probe`

`drivers/base/map.c:18`

```c
struct kobj_map {
	struct probe {
		struct probe *next;
		dev_t dev;			/* 区间起点 */
		unsigned long range;		/* 区间长度 */
		struct module *owner;
		kobj_probe_t *get;		/* 返回 kobject(exact_match) */
		int (*lock)(dev_t, void *);	/* 加引用(exact_lock) */
		void *data;			/* struct cdev * */
	} *probes[255];			/* 按 major % 255 哈希 */
	struct mutex *lock;
};
```

注释里作者(Al Viro)自己写道:"data structure needs to be changed. It works, but for large dev_t it will be too slow." —— 它是 2.5 时代留下的线性链表,但被字符设备和块设备共用至今。

## 3. 核心流程

### 3.1 注册一条设备号区间

```mermaid
flowchart LR
    R1["register_chrdev_region(from, count, name)<br/>fs/char_dev.c:197<br/>静态指定主设备号"]
    R2["alloc_chrdev_region(&dev, baseminor, count, name)<br/>:233<br/>动态分配主设备号"]
    R3["register_chrdev(major, name, fops)<br/>include/linux/fs.h:2639<br/>老接口:major=0 动态,次设备号 0..255"]
    CORE["__register_chrdev_region(major, baseminor, minorct, name)<br/>fs/char_dev.c:98"]
    CORE1{"major == 0?"} -- 是 --> DYN["find_dynamic_major()<br/>:66"]
    CORE1 -- 否 --> INS
    DYN --> INS["按 major 顺序插入 chrdevs[major % 255]<br/>检查区间重叠 → -EBUSY"]
    R3 --> RC["__register_chrdev(major, baseminor, count, name, fops)<br/>:265"]
    RC --> CORE
    RC --> CA["cdev_alloc() + cdev_add()"]
    R1 --> CORE
    R2 --> CORE
```

- **`register_chrdev_region()`** 用于已知主设备号(如驱动文档规定的 `/dev/foo` 固定 major);跨主设备号的区间会被拆成多次调用;
- **`alloc_chrdev_region()`** 让内核分配主设备号,`major == 0` 时 `__register_chrdev_region()` 调 `find_dynamic_major()` 从空闲区间里找;
- **`register_chrdev()`** 是老接口:`__register_chrdev(major, 0, 256, name, fops)`,一步完成"申请 256 个次设备号 + 创建 cdev + 注册到 cdev_map";对应 `unregister_chrdev()`。

### 3.2 现代 cdev 注册:`alloc_chrdev_region()` + `cdev_init()` + `cdev_add()` + `device_create()`

```c
static struct class *foo_class;
static dev_t foo_devt;
static struct cdev foo_cdev;

static int __init foo_init(void)
{
	int ret;

	/* 1. 申请设备号 */
	ret = alloc_chrdev_region(&foo_devt, 0, FOO_MAX_DEVS, "foo");
	if (ret)
		return ret;

	/* 2. 初始化 cdev 并加入 cdev_map */
	cdev_init(&foo_cdev, &foo_fops);
	foo_cdev.owner = THIS_MODULE;
	ret = cdev_add(&foo_cdev, foo_devt, FOO_MAX_DEVS);	/* 让设备号"可打开" */
	if (ret)
		goto err_cdev;

	/* 3. 创建 class 和 device(带 devt → sysfs "dev" 文件 + /dev 节点) */
	foo_class = class_create("foo");
	if (IS_ERR(foo_class)) { ret = PTR_ERR(foo_class); goto err_class; }

	for (i = 0; i < FOO_MAX_DEVS; i++) {
		struct device *dev = device_create(foo_class, NULL,
				MKDEV(MAJOR(foo_devt), MINOR(foo_devt) + i),
				NULL, "foo%d", i);
		/* ... */
	}
	return 0;
	/* ... */
}
```

**`cdev_add()` 与 `device_create()` 的分工**:`cdev_add()` 让 `open()` 能找到 `fops`(在 `cdev_map` 中登记);`device_create()` 创建 `struct device`,让 `/sys/class/foo/fooN/` 出现、`devtmpfs` 创建 `/dev/fooN`、uevent 通知 udev。**缺了前者,打开节点返回 `-ENXIO`;缺了后者,没有节点可打开**。`cdev_device_add()`(`fs/char_dev.c:541`)把两者合在一起(cdev 与 device 在同一个结构里时使用)。

### 3.3 `open()` 一个字符设备节点

```mermaid
sequenceDiagram
    participant U as 用户态 open("/dev/foo0")
    participant V as VFS fs/open.c
    participant I as fs/inode.c
    participant C as fs/char_dev.c
    participant M as drivers/base/map.c
    participant D as 驱动 foo_open()
    Note over I: 创建 inode 时:init_special_inode()<br/>S_IFCHR → i_fop = &def_chr_fops
    U->>V: open()
    V->>I: do_dentry_open():filp->f_op = inode->i_fop = &def_chr_fops
    V->>C: def_chr_fops.open = chrdev_open(inode, filp)  (char_dev.c:370)
    C->>C: spin_lock(cdev_lock); p = inode->i_cdev
    alt 首次打开该 inode
        C->>C: spin_unlock
        C->>M: kobj_lookup(cdev_map, inode->i_rdev, &idx)  (map.c:84)
        M->>M: 遍历 probes[MAJOR(dev) % 255],找覆盖 dev 的区间
        M->>C: exact_lock() → cdev_get(p):try_module_get + kobject_get
        M->>C: exact_match() → &p->kobj
        C->>C: container_of → struct cdev;spin_lock
        C->>C: inode->i_cdev = p; list_add(&inode->i_devices, &p->list)
    else 已打开过
        C->>C: cdev_get(p)
    end
    C->>C: spin_unlock
    C->>C: fops = fops_get(p->ops); replace_fops(filp, fops)
    C->>D: filp->f_op->open(inode, filp) = foo_open()
    D-->>C: 0
    C-->>V: 0(filp->f_op 现在是 foo_fops,后续 read/write/ioctl 直达驱动)
```

**关键点**:

- `inode->i_cdev` 缓存了查表结果,同一个节点文件第二次打开不用再查 `cdev_map`;
- `cdev->list` 串起所有打开过它的 inode,`cdev_del()` → `cdev_purge()` 可以在驱动卸载时把这些 inode 的 `i_cdev` 清空(`cd_forget()`),防止悬空指针;
- `replace_fops()` 用 `RCU` 替换 `filp->f_op`(配合 `fops_get()` 的 `try_module_get`),正在进行的系统调用仍能用旧的 ops。

### 3.4 `kobj_lookup()`:按设备号找 cdev

`drivers/base/map.c:84`(节选)

```c
struct kobject *kobj_lookup(struct kobj_map *domain, dev_t dev, int *index)
{
	struct kobject *kobj;
	struct probe *p;
	unsigned long best = ~0UL;

retry:
	mutex_lock(domain->lock);
	for (p = domain->probes[MAJOR(dev) % 255]; p; p = p->next) {
		if (p->dev > dev || p->dev + p->range - 1 < dev)
			continue;			/* 区间不包含 dev */
		if (p->range - 1 >= best)
			break;				/* 链表按 range 升序,后面只会更宽 */
		if (!try_module_get(p->owner))
			continue;
		owner = p->owner;
		data = p->data;
		probe = p->get;
		best = p->range - 1;
		*index = dev - p->dev;			/* 次设备号在区间内的偏移 */
		if (p->lock && p->lock(dev, data) < 0) {	/* exact_lock → cdev_get */
			module_put(owner);
			continue;
		}
		mutex_unlock(domain->lock);
		kobj = probe(dev, index, data);		/* exact_match → &cdev->kobj */
		module_put(owner);
		if (kobj)
			return kobj;
		goto retry;
	}
	mutex_unlock(domain->lock);
	return NULL;
}
```

**最窄区间优先**(`best` 记录当前最窄的 range):同一个主设备号可以注册多个区间(如一个驱动占 minor 0–15,另一个占 16–31),查表时精确区间优先于覆盖全 0–255 的兜底区间。`kobj_map_init()`(`:135`)给每个桶放一个 `range = ~0`、`get = base_probe` 的兜底 probe —— `base_probe()`(`fs/char_dev.c:663`)执行 `request_module("char-major-%d-%d")`,**这就是打开一个还没加载驱动的设备节点时内核自动 modprobe 的机制**(别名 `char-major-<major>-<minor>` 和 `char-major-<major>` 由模块的 `MODULE_ALIAS` 或 `MODULE_DEVICE_TABLE` 生成)。

### 3.5 devtmpfs:内核自动创建 `/dev`

`drivers/base/devtmpfs.c`。`driver_init()` → `devtmpfs_init()`(`:500`)挂载一个内部 tmpfs 实例并启动内核线程 `kdevtmpfs`(`devtmpfsd()`,`:485`),在自己的 mount namespace 中 `chroot` 进去。之后:

```mermaid
flowchart LR
    DA["device_add(dev):devt != 0<br/>drivers/base/core.c:3728"]
    DN["device_get_devnode(dev, &mode, &uid, &gid, &tmp)<br/>core.c:4052<br/>type->devnode → class->devnode → dev_name()"]
    CN["devtmpfs_create_node(dev)<br/>devtmpfs.c:179"]
    REQ["devtmpfs_submit_req(&req)<br/>:162 → 加入 req_list,唤醒 kdevtmpfs"]
    W["devtmpfs_work_loop()<br/>:440 → handle() → handle_create()<br/>:268 → vfs_mknod()/vfs_utimes()/chown"]
    DD["device_del(dev) → devtmpfs_delete_node(dev)<br/>:206 → handle_remove()"]
    DA --> DN --> CN --> REQ --> W
    DD
```

- **节点名**由 `device_get_devnode()` 决定:`type->devnode`(如 USB 接口) → `class->devnode`(如 `tty` 类返回 `ttyS%d`)→ 设备名(`dev_name(dev)`,其中的 `!` 替换成 `/` 以支持子目录,如 `input/event0` 由 `input!event0` 转来);
- **权限/属主**同样来自 `devnode()` 回调;默认 `0600 root:root`;
- **用户态仍可覆盖**:发行版通常在 `/dev` 上挂一个自己的 tmpfs 并让 udev 管理,devtmpfs 只是提供一个"内核视角"的默认节点集;`CONFIG_DEVTMPFS_MOUNT` 决定是否在挂载根文件系统后自动把 devtmpfs 挂到 `/dev`(`devtmpfs_mount()`,`:411`,由 `init/do_mounts.c:484` 调用)。

### 3.6 `/proc/devices` 与 `/sys/dev/char/`

- `/proc/devices` 由 `chrdev_show()`(`fs/char_dev.c:52`)输出 `chrdevs[]` 的内容:主设备号 + 名字;
- `/sys/dev/char/<major>:<minor>` 是符号链接,指向 `struct device` 的目录(`device_create_sys_dev_entry()`,`drivers/base/core.c:3581`),让用户态能从设备号反查 sysfs 属性(udev 的 `IMPORT{program}` 常用)。

## 4. 关键代码走读

### 4.1 `chrdev_open()`:分派的核心

`fs/char_dev.c:370`

```c
static int chrdev_open(struct inode *inode, struct file *filp)
{
	const struct file_operations *fops;
	struct cdev *p;
	struct cdev *new = NULL;
	int ret = 0;

	spin_lock(&cdev_lock);
	p = inode->i_cdev;
	if (!p) {
		struct kobject *kobj;
		int idx;
		spin_unlock(&cdev_lock);		/* 查表可能睡眠(kobj_lookup 取 mutex) */
		kobj = kobj_lookup(cdev_map, inode->i_rdev, &idx);
		if (!kobj)
			return -ENXIO;			/* 没有驱动注册这个设备号 */
		new = container_of(kobj, struct cdev, kobj);
		spin_lock(&cdev_lock);
		/* Check i_cdev again in case somebody beat us to it while we dropped the lock. */
		p = inode->i_cdev;
		if (!p) {
			inode->i_cdev = p = new;	/* 缓存到 inode */
			list_add(&inode->i_devices, &p->list);
			new = NULL;
		} else if (!cdev_get(p))
			ret = -ENXIO;
	} else if (!cdev_get(p))
		ret = -ENXIO;
	spin_unlock(&cdev_lock);
	cdev_put(new);				/* 若被别人抢先,释放多拿的引用 */
	if (ret)
		return ret;

	ret = -ENXIO;
	fops = fops_get(p->ops);			/* try_module_get(owner) + RCU */
	if (!fops)
		goto out_cdev_put;

	replace_fops(filp, fops);			/* 此后 read/write/ioctl 走驱动 */
	if (filp->f_op->open) {
		ret = filp->f_op->open(inode, filp);	/* 调驱动的 open */
		if (ret)
			goto out_cdev_put;
	}

	return 0;

 out_cdev_put:
	cdev_put(p);
	return ret;
}
```

`cdev_get()`(`:345`)同时 `try_module_get(owner)` 和 `kobject_get_unless_zero()`,保证驱动模块和 cdev 在打开期间不会被卸载。

### 4.2 `cdev_add()`:登记到 `cdev_map`

`fs/char_dev.c:476`

```c
int cdev_add(struct cdev *p, dev_t dev, unsigned count)
{
	int error;

	p->dev = dev;
	p->count = count;

	if (WARN_ON(dev == WHITEOUT_DEV)) {	/* 0:0 保留给 overlayfs 的 whiteout */
		error = -EBUSY;
		goto err;
	}

	error = kobj_map(cdev_map, dev, count, NULL,
			 exact_match, exact_lock, p);	/* 登记 */
	if (error)
		goto err;

	kobject_get(p->kobj.parent);		/* 若设置了 parent(cdev_set_parent),持有它 */

	return 0;
err:
	kfree_const(p->kobj.name);
	p->kobj.name = NULL;
	return error;
}
```

`kobj_map()`(`drivers/base/map.c:31`)为区间覆盖的**每个主设备号**分配一个 `probe` 并按 `range` 升序插入对应桶 —— 一个跨 major 的区间会被拆成多段。

### 4.3 `cdev_device_add()`:cdev 与 device 同生命周期

`fs/char_dev.c:541`

```c
int cdev_device_add(struct cdev *cdev, struct device *dev)
{
	int rc = 0;

	if (dev->devt) {
		cdev_set_parent(cdev, &dev->kobj);	/* cdev 持有 device 的 kobj 引用 */

		rc = cdev_add(cdev, dev->devt, 1);
		if (rc)
			return rc;
	}

	rc = device_add(dev);
	if (rc && dev->devt)
		cdev_del(cdev);			/* device_add 失败则撤销 cdev */

	return rc;
}
```

注释特别提醒:"Callers must assume that userspace was able to open the cdev and can call cdev fops callbacks at any time, even if this function fails." —— 因为 `cdev_add()` 之后节点就可能被打开(若 devtmpfs 已有同名节点)。

### 4.4 `__register_chrdev_region()`:区间重叠检查

`fs/char_dev.c:98`(节选)

```c
static struct char_device_struct *
__register_chrdev_region(unsigned int major, unsigned int baseminor,
			   int minorct, const char *name)
{
	struct char_device_struct *cd __free(kfree) = NULL;
	struct char_device_struct *curr, *prev = NULL;
	int ret;
	int i;

	if (major >= CHRDEV_MAJOR_MAX) {		/* 512 */
		pr_err("CHRDEV \"%s\" major requested (%u) is greater than the maximum (%u)\n",
		       name, major, CHRDEV_MAJOR_MAX-1);
		return ERR_PTR(-EINVAL);
	}

	if (minorct > MINORMASK + 1 - baseminor) {	/* 次设备号区间越界 */
		return ERR_PTR(-EINVAL);
	}

	cd = kzalloc_obj(struct char_device_struct);

	guard(mutex)(&chrdevs_lock);

	if (major == 0) {
		ret = find_dynamic_major();		/* 动态分配 */
		if (ret < 0)
			return ERR_PTR(ret);
		major = ret;
	}

	ret = -EBUSY;
	i = major_to_index(major);			/* major % 255 */
	for (curr = chrdevs[i]; curr; prev = curr, curr = curr->next) {
		if (curr->major < major)
			continue;			/* 还没到我们的 major */
		if (curr->major > major)
			break;				/* 已经过了 */
		/* 同一 major:检查 [baseminor, baseminor+minorct) 与 curr 是否重叠 */
		if (curr->baseminor + curr->minorct <= baseminor)
			continue;			/* curr 在我们左边,不重叠 */
		if (curr->baseminor >= baseminor + minorct)
			break;				/* curr 在我们右边,不重叠 */
		return ERR_PTR(ret);			/* 重叠 */
	}

	cd->major = major;
	cd->baseminor = baseminor;
	cd->minorct = minorct;
	strscpy(cd->name, name, sizeof(cd->name));

	if (!prev) {
		cd->next = curr;
		chrdevs[i] = cd;
	} else {
		cd->next = prev->next;
		prev->next = cd;
	}

	return_ptr(cd);
}
```

`find_dynamic_major()`(`:66`)在 `234..255`(老式动态区间)、`0..233`、`508..511`(扩展区间)三个范围里按顺序找第一个完全空闲的 major;这也是为什么 `alloc_chrdev_region()` 拿到的主设备号通常从 234 开始、`/proc/devices` 里 `234` 以上大多是动态分配的。

### 4.5 `init_special_inode()`:设备节点的 VFS 侧

`fs/inode.c`(`S_IFCHR` 分支)

```c
	case S_IFCHR:
		inode->i_fop = &def_chr_fops;	/* 所有字符设备 inode 共用这个"中转" ops */
		break;
```

devtmpfs/udev 调 `vfs_mknod()` 创建 `S_IFCHR` 节点时走到这里;`inode->i_rdev` 由 `init_special_inode()` 的调用者从 `dev_t` 设置。

### 4.6 `devtmpfs_create_node()`

`drivers/base/devtmpfs.c:179`

```c
int devtmpfs_create_node(struct device *dev)
{
	const char *tmp = NULL;
	struct req req;

	if (!thread)
		return 0;			/* devtmpfs 未启用或初始化失败 */

	req.mode = 0;
	req.uid = GLOBAL_ROOT_UID;
	req.gid = GLOBAL_ROOT_GID;
	req.name = device_get_devnode(dev, &req.mode, &req.uid, &req.gid, &tmp);
	if (!req.name)
		return -ENOMEM;

	if (req.mode == 0)
		req.mode = 0600;			/* 默认权限 */
	if (is_blockdev(dev))
		req.mode |= S_IFBLK;
	else
		req.mode |= S_IFCHR;

	req.dev = dev;

	return devtmpfs_submit_req(&req, tmp);	/* 异步:kdevtmpfs 线程执行 mknod */
}
```

`devtmpfs_submit_req()` 把请求挂到 `req_list`、唤醒 `kdevtmpfs`,然后**等待**完成(`wait_for_completion`),所以 `device_add()` 返回时节点已存在 —— 这保证 `insmod` 返回后 `/dev/foo0` 立即可用。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_DEVTMPFS` | 启用 devtmpfs 与 `kdevtmpfs` 线程 | `drivers/base/devtmpfs.c`;`device_add()` 中的 `devtmpfs_create_node()` 变为空函数 |
| `CONFIG_DEVTMPFS_MOUNT` | 挂载根文件系统后自动挂到 `/dev` | `init/do_mounts.c:484` |
| `CONFIG_PROC_FS` | `/proc/devices` | `fs/char_dev.c:52` |
| `CONFIG_SYSFS` | `/sys/dev/char/` 链接 | `drivers/base/core.c` |
| `CONFIG_MODULES` | `base_probe()` 的 `request_module("char-major-N-M")` | `fs/char_dev.c:663` |
| `devtmpfs.mount=0/1` | 启动参数,覆盖 `CONFIG_DEVTMPFS_MOUNT` | `drivers/base/devtmpfs.c:61` |
| `/proc/devices` | 已注册的字符/块设备号与名字 | `fs/proc/` → `chrdev_show()` |
| `/sys/dev/char/<maj>:<min>` | 设备号 → 设备目录的符号链接 | `devices_init()` 创建 `sysfs_dev_char_kobj` |
| `/sys/class/<class>/<dev>/dev` | `major:minor` 文本 | `dev_attr_dev` |

## 6. 与其他模块的交互

- **VFS**:`open()` → `do_dentry_open()` → `def_chr_fops.open` → `replace_fops()`;之后的 `read/write/ioctl/poll/mmap` 直接走驱动的 `file_operations`,见 [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md)、[../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **设备模型**:`device_create()` → `device_add()`;`devt` 字段触发 `dev` 文件、`/sys/dev/char` 链接与 devtmpfs 节点,见 [23-driver-model.md](./23-driver-model.md)。
- **sysfs / uevent**:`dev_uevent()` 输出 `MAJOR=`/`MINOR=`/`DEVNAME=`/`DEVMODE=`,见 [25-sysfs.md](./25-sysfs.md)。
- **模块系统**:`base_probe()` 的自动加载;`cdev_get()`/`fops_get()` 的模块引用计数,见 [../build/01-build.md](../build/01-build.md)。
- **kobject**:`struct cdev` 嵌入 `kobject` 仅用于引用计数,不进入 sysfs。
- **块设备**:`fs/block_dev.c` 复用 `kobj_map` 与 `__register_chrdev_region()` 同样的区间管理(通过 `blk_register_region()`),打开路径是 `blkdev_open()`。

## 7. 参考资料

- `Documentation/admin-guide/devices.rst` —— **设备号官方分配表**(LANANA 注册的 major/minor)与设备节点约定
- `Documentation/filesystems/tmpfs.rst` —— devtmpfs 的后端文件系统 tmpfs
- `include/linux/cdev.h`、`include/linux/fs.h` —— `cdev_*()`、`register_chrdev_region()`、`alloc_chrdev_region()`、`register_chrdev()` 的 API 注释
- 相关文档:
  - [23-driver-model.md](./23-driver-model.md) —— `device_create()` 与 `devt`
  - [25-sysfs.md](./25-sysfs.md) —— `/sys/dev/char/` 与 uevent 中的设备号
  - [../vfs/17-vfs-file.md](../vfs/17-vfs-file.md) —— `file_operations`、`fops_get()`、`replace_fops()`
