# 07 硬中断子系统

> **对应源码**:`kernel/irq/handle.c`、`kernel/irq/chip.c`、`kernel/irq/manage.c`、`kernel/irq/irqdesc.c`、`kernel/irq/irqdomain.c`、`kernel/irq/spurious.c`、`include/linux/irqdesc.h`、`include/linux/irq.h`、`include/linux/interrupt.h`、`include/linux/irqdomain.h`
> **内核版本**:v7.3.9

## 1. 概述

硬中断子系统解决一个问题:**硬件说"我有事"之后,内核如何在有限时间内把这件事交给正确的驱动处理**。

它分成四层:

```
硬件 → 中断控制器 → 中断描述符 → 驱动处理函数
       (irq_chip)     (irq_desc)     (irqaction)
```

| 层 | 数据结构 | 职责 |
| --- | -------- | ---- |
| 控制器抽象 | `struct irq_chip` | 屏蔽/应答/触发类型等硬件操作 |
| 描述符 | `struct irq_desc` | 一个 Linux IRQ 号的完整状态 |
| 处理函数链 | `struct irqaction` | 驱动注册的 handler,可多个共享 |
| 编号映射 | `struct irq_domain` | 硬件中断号 ↔ Linux IRQ 号 |

关键约定:**Linux IRQ 号是虚拟的**。`/proc/interrupts` 里看到的号是内核分配的,和硬件引脚号不一定一致 —— 这个映射由 `irq_domain` 维护。

## 2. 关键数据结构

| 结构 | 含义 | 定义位置 |
| ---- | ---- | -------- |
| `struct irq_desc` | 一个 IRQ 的完整描述:控制器数据、状态、action 链表、锁 | `include/linux/irqdesc.h:81` |
| `struct irq_data` | `irq_desc` 的第一个成员,嵌套 `irq_common_data`,是 chip 回调的参数 | `include/linux/irq.h` |
| `struct irq_chip` | 控制器操作函数表 | `include/linux/irq.h:499` |
| `struct irqaction` | 一个 handler 注册 | `include/linux/interrupt.h:124` |
| `struct irq_domain` | 硬件号 ↔ Linux 号的映射域 | `include/linux/irqdomain.h:168` |
| `struct irq_common_data` | `irq_data` 的公共部分:`affinity`、`handler_data`、`chip_data` | `include/linux/irqdesc.h` |

### 2.1 `struct irq_desc`:一个 IRQ 的全部状态

`include/linux/irqdesc.h:81`

```c
struct irq_desc {
	struct irq_common_data	irq_common_data;
	struct irq_data		irq_data;
	struct irqstat __percpu	*kstat_irqs;
	irq_flow_handler_t	handle_irq;
	struct irqaction	*action;	/* IRQ action list */
	unsigned int		status_use_accessors;
	unsigned int		core_internal_state__do_not_mess_with_it;
	unsigned int		depth;		/* nested irq disables */
	unsigned int		wake_depth;	/* nested wake enables */
	/* ... */
	unsigned int		irq_count;	/* For detecting broken IRQs */
	unsigned int		irqs_unhandled;
	/* ... */
	raw_spinlock_t		lock;
#ifdef CONFIG_SMP
	struct irq_redirect	redirect;
	const struct cpumask	*affinity_hint;
	struct irq_affinity_notify *affinity_notify;
	cpumask_var_t		pending_mask;
#endif
	/* ... */
	struct mutex		request_mutex;
	int			parent_irq;
	const char		*name;
} ____cacheline_internodealigned_in_smp;
```

几个值得注意的字段:

- **`handle_irq`** —— 流控函数,**在 `request_irq()` 之前就由 chip 的 `irq_set_type()` 选好了**(`handle_level_irq`/`handle_edge_irq`/`handle_fasteoi_irq` 等);
- **`depth`** —— `disable_irq_nosync()` 可以嵌套调用,只有减到 0 才真正屏蔽;
- **`irq_count` / `irqs_unhandled`** —— `note_interrupt()` 用它检测"中断风暴"(见 `kernel/irq/spurious.c`);
- **`____cacheline_internodealigned_in_smp`** —— 强制跨节点缓存行对齐,减少 NUMA 上的伪共享。

### 2.2 `struct irqaction`:驱动的注册单元

`include/linux/interrupt.h:124`

```c
struct irqaction {
	irq_handler_t		handler;
	union {
		void		*dev_id;
		void __percpu	*percpu_dev_id;
	};
	const struct cpumask	*affinity;
	struct irqaction	*next;
	irq_handler_t		thread_fn;
	struct task_struct	*thread;
	struct irqaction	*secondary;
	unsigned int		irq;
	unsigned int		flags;
	unsigned long		thread_flags;
	unsigned long		thread_mask;
	const char		*name;
};
```

- **`handler`** —— 硬中断上下文执行,**不能睡眠**;
- **`thread_fn`** —— 线程化中断的处理函数,在内核线程里跑,可以睡眠;
- **`next`** —— 共享中断(`IRQF_SHARED`)时串成链表;
- **`dev_id`** —— 共享中断时用来区分是哪个设备,所以 `IRQF_SHARED` **必须**提供。

### 2.3 `struct irq_chip`:控制器抽象

`include/linux/irq.h:499`

```c
struct irq_chip {
	const char	*name;
	unsigned int	(*irq_startup)(struct irq_data *data);
	void		(*irq_shutdown)(struct irq_data *data);
	void		(*irq_enable)(struct irq_data *data);
	void		(*irq_disable)(struct irq_data *data);

	void		(*irq_ack)(struct irq_data *data);
	void		(*irq_mask)(struct irq_data *data);
	void		(*irq_mask_ack)(struct irq_data *data);
	void		(*irq_unmask)(struct irq_data *data);
	void		(*irq_eoi)(struct irq_data *data);

	int		(*irq_set_affinity)(struct irq_data *data, const cpumask *dest, bool force);
	int		(*irq_retrigger)(struct irq_data *data);
	int		(*irq_set_type)(struct irq_data *data, unsigned int flow_type);
	int		(*irq_set_wake)(struct irq_data *data, unsigned int on);
	/* ... */
};
```

**`irq_mask` 与 `irq_disable` 的区别**:`mask` 是"暂时挡住这个中断源",`disable` 是"彻底关掉"。有些控制器(如 x86 的 IO-APIC)两者实现相同,有些(如 MSI)则不同。

**`irq_ack` 与 `irq_eoi` 的区别**:`ack` 通常在 handler 开始时调用(清中断控制器的 pending 位),`eoi` 在结束时调用(通知控制器"处理完了")。level 触发的中断靠 `mask_ack` 防止重入,edge 触发的靠 `ack`。

## 3. 核心流程

### 3.1 一次中断的完整路径

```mermaid
flowchart TD
    HW["硬件拉高中断线"] --> CTL["中断控制器<br/>(APIC / GIC / PLIC)"]
    CTL --> ASM["架构入口<br/>arch/x86/kernel/entry_64.S"]
    ASM --> ENTER["irq_enter()<br/>kernel/softirq.c:708"]
    ENTER --> DISP["架构分发<br/>x86: sysvec_apic_timer_interrupt() 等"]
    DISP --> HANDLE["generic_handle_domain_irq()<br/>kernel/irq/irqdesc.c:733"]
    HANDLE --> RESOLVE["irq_resolve_mapping()<br/>hwirq → irq_desc"]
    RESOLVE --> FLOW["handle_irq_desc()<br/>kernel/irq/irqdesc.c:668"]
    FLOW --> FLOWFN["desc->handle_irq()<br/>handle_level_irq / edge / fasteoi"]
    FLOWFN --> MASK["mask_ack_irq()"]
    MASK --> EVENT["handle_irq_event()<br/>kernel/irq/handle.c:255"]
    EVENT --> ACTIONS["遍历 action 链表<br/>调用 handler()"]
    ACTIONS --> UNMASK["cond_unmask_irq()"]
    UNMASK --> EXIT["irq_exit()<br/>kernel/softirq.c:785"]
    EXIT --> SOFTIRQ["若 pending 则 __do_softirq()"]
```

### 3.2 `irq_enter()` / `irq_exit()`:硬中断的进出

`kernel/softirq.c:706` 与 `:785`:

```c
void irq_enter(void)
{
	ct_irq_enter();
	irq_enter_rcu();
}

void irq_exit(void)
{
	__irq_exit_rcu();
	ct_irq_exit();
	 /* must be last! */
	lockdep_hardirq_exit();
}
```

`irq_enter_rcu()` 做三件事:`__irq_enter_raw()`(给 `preempt_count` 加 `HARDIRQ_OFFSET`)、`hrtimer_rearm_deferred()`、`account_hardirq_enter()`。

`__irq_exit_rcu()`(`kernel/softirq.c:743`)的关键在最后:

```c
	preempt_count_sub(HARDIRQ_OFFSET);
	if (!in_interrupt() && local_softirq_pending()) {
		hrtimer_rearm_deferred();
		invoke_softirq();
	}
```

**离开硬中断时如果还有 pending 的软中断,就在这里处理** —— 这是软中断最常见的触发点。

### 3.3 三种流控函数

| 流控 | 适用 | 关键步骤 |
| ---- | ---- | -------- |
| `handle_level_irq()`(`kernel/irq/chip.c:689`) | 电平触发 | `mask_ack_irq()` → 处理 → `cond_unmask_irq()` |
| `handle_edge_irq()`(`kernel/irq/chip.c:827`) | 边沿触发 | `mask_ack_irq()` → 处理 → `unmask_irq()`,处理期间来的中断记为 pending |
| `handle_fasteoi_irq()`(`kernel/irq/chip.c:740`) | 现代控制器(MSI/x2APIC) | 不 mask,只在结束时 `eoi()` |

`handle_level_irq()` 只有四步(`kernel/irq/chip.c:689-700`):

```c
void handle_level_irq(struct irq_desc *desc)
{
	guard(raw_spinlock)(&desc->lock);
	mask_ack_irq(desc);

	if (!irq_can_handle(desc))
		return;

	kstat_incr_irqs_this_cpu(desc);
	handle_irq_event(desc);

	cond_unmask_irq(desc);
}
```

**电平触发的中断必须先 mask** —— 否则 handler 还在跑,中断线还是高电平,会立刻再次触发,形成中断风暴。这也是 `handle_level_irq()` 与 `handle_fasteoi_irq()` 最本质的区别。

### 3.4 `irq_domain`:硬件号与 Linux 号的映射

`include/linux/irqdomain.h:168`。三种映射方式:

| 方式 | 适用 | 复杂度 |
| ---- | ---- | ------ |
| linear | hwirq 连续且数量少 | O(1) 数组查找 |
| tree | hwirq 稀疏 | O(log n) 基数树 |
| no map | hwirq == Linux 号 | 直接返回 |

`irq_create_mapping_affinity()`(`kernel/irq/irqdomain.c:822`)负责创建映射:

```c
	mutex_lock(&domain->root->mutex);

	/* Check if mapping already exists */
	virq = irq_find_mapping(domain, hwirq);
	if (virq) {
		pr_debug("existing mapping on virq %d\n", virq);
		goto out;
	}

	virq = irq_create_mapping_affinity_locked(domain, hwirq, affinity);
out:
	mutex_unlock(&domain->root->mutex);
```

注意 **`irq_find_mapping()` 先查一遍** —— 同一个 hwirq 可能被多次请求映射(比如驱动的 probe 重试),必须幂等。

## 4. 关键代码走读

### 4.1 `__handle_irq_event_percpu()`:遍历 action 链表

`kernel/irq/handle.c:185`

```c
irqreturn_t __handle_irq_event_percpu(struct irq_desc *desc)
{
	irqreturn_t retval = IRQ_NONE;
	unsigned int irq = desc->irq_data.irq;
	struct irqaction *action;

	for_each_action_of_desc(desc, action) {
		irqreturn_t res;

		trace_irq_handler_entry(irq, action);
		res = action->handler(irq, action->dev_id);
		trace_irq_handler_exit(irq, action, res);

		if (WARN_ONCE(!irqs_disabled(),"irq %u handler %pS enabled interrupts\n",
			      irq, action->handler))
			local_irq_disable();

		switch (res) {
		case IRQ_WAKE_THREAD:
			if (unlikely(!action->thread_fn)) {
				warn_no_thread(irq, action);
				break;
			}
			__irq_wake_thread(desc, action);
			break;
		default:
			break;
		}

		retval |= res;
	}

	return retval;
}
```

三个要点:

- **handler 返回 `IRQ_WAKE_THREAD` 时唤醒线程化处理** —— 这是"primary handler 快速应答 + 线程里做耗时工作"的实现;
- **`WARN_ONCE(!irqs_disabled())`** —— handler 里偷偷开中断是严重错误,内核会立刻纠正并警告;
- **`retval |= res`** —— 多个 action 的返回值按位或,只要有一个返回 `IRQ_HANDLED` 就算处理了。这决定了 `note_interrupt()` 是否判定为 spurious。

### 4.2 `handle_irq_event()`:加锁的范围

`kernel/irq/handle.c:255`

```c
irqreturn_t handle_irq_event(struct irq_desc *desc)
{
	irqreturn_t ret;

	desc->istate &= ~IRQS_PENDING;
	irqd_set(&desc->irq_data, IRQD_IRQ_INPROGRESS);
	raw_spin_unlock(&desc->lock);

	ret = handle_irq_event_percpu(desc);

	raw_spin_lock(&desc->lock);
	irqd_clear(&desc->irq_data, IRQD_IRQ_INPROGRESS);
	return ret;
}
```

**调用 handler 时必须释放 `desc->lock`** —— handler 可能很慢(甚至唤醒线程),持锁会拖垮其他 CPU 上的中断。这是 IRQ 子系统里最重要的锁约定之一。

### 4.3 `request_threaded_irq()`:注册的入口

`kernel/irq/manage.c:2137`

```c
int request_threaded_irq(unsigned int irq, irq_handler_t handler,
			 irq_handler_t thread_fn, unsigned long irqflags,
			 const char *devname, void *dev_id)
{
	struct irqaction *action;
	struct irq_desc *desc;
	int retval;

	if (irq == IRQ_NOTCONNECTED)
		return -ENOTCONN;

	/* ... 参数合法性检查 ... */

	desc = irq_to_desc(irq);
	if (!desc)
		return -EINVAL;

	if (!handler) {
		if (!thread_fn)
			return -EINVAL;
		handler = irq_default_primary_handler;
	}

	action = kzalloc_obj(struct irqaction);
	/* ... */
	retval = __setup_irq(irq, desc, action);
	/* ... */
}
```

**`handler == NULL` 时自动填 `irq_default_primary_handler`** —— 这个默认 handler 只做一件事:返回 `IRQ_WAKE_THREAD`,把活全交给 `thread_fn`。这就是"纯线程化中断"的实现。

`request_irq()` 是它的宏封装(`include/linux/interrupt.h`),等价于 `thread_fn == NULL`。

### 4.4 `__setup_irq()`:共享与线程化的决策

`kernel/irq/manage.c:1479`

```c
	nested = irq_settings_is_nested_thread(desc);
	if (nested) {
		if (!new->thread_fn) {
			ret = -EINVAL;
			goto out_mput;
		}
		new->handler = irq_nested_primary_handler;
	} else {
		if (irq_settings_can_thread(desc)) {
			ret = irq_setup_forced_threading(new);
			if (ret)
				goto out_mput;
		}
	}

	if (new->thread_fn && !nested) {
		ret = setup_irq_thread(new, irq, false);
		if (ret)
			goto out_mput;
		if (new->secondary) {
			ret = setup_irq_thread(new->secondary, irq, true);
			if (ret)
				goto out_thread;
		}
	}
```

- **`nested`** —— 中断嵌套在另一个中断线程里(罕见),此时 primary handler 换成 `irq_nested_primary_handler`(被调用就警告);
- **`irq_setup_forced_threading()`** —— 处理 `threadirqs` 内核参数:把普通 handler 也强制放到线程里跑;
- **`setup_irq_thread()`** —— 为 `thread_fn` 创建内核线程(`irq/<irq>-<name>`),并处理 `IRQF_ONESHOT` 的 `secondary` 线程。

### 4.5 `generic_handle_domain_irq()`:分发的终点

`kernel/irq/irqdesc.c:733`

```c
int generic_handle_domain_irq(struct irq_domain *domain, irq_hw_number_t hwirq)
{
	return handle_irq_desc(irq_resolve_mapping(domain, hwirq));
}
```

一行做两件事:`irq_resolve_mapping()` 把 hwirq 转成 `irq_desc`,`handle_irq_desc()` 调用它的 `handle_irq` 流控函数。

`handle_irq_desc()`(`kernel/irq/irqdesc.c:668`)还有一条断言:

```c
	if (WARN_ON_ONCE(!in_hardirq() && irqd_is_handle_enforce_irqctx(data)))
		return -EPERM;
```

**某些中断必须在硬中断上下文处理**,标记了 `IRQD_HANDLE_ENFORCE_IRQCTX` 的 `irq_desc`(`include/linux/irq.h:248`)从别处调用会被拒绝。

## 5. 配置与开关

| Kconfig / 参数 | 作用 | 影响点 |
| ------------- | ---- | ------ |
| `CONFIG_SPARSE_IRQ` | `irq_desc` 用基数树而非静态数组 | `kernel/irq/irqdesc.c` 的分配路径 |
| `CONFIG_GENERIC_IRQ_DEBUGFS` | `/sys/kernel/debug/irq/` | `irqdesc.c` 的 debugfs 注册 |
| `CONFIG_IRQ_DOMAIN_HIERARCHY` | 层级 irq_domain(级联控制器) | `irq_domain.parent` |
| `CONFIG_IRQ_FORCED_THREADING` | 支持 `threadirqs` 强制线程化 | `irq_setup_forced_threading()` |
| `CONFIG_GENERIC_IRQ_MULTI_HANDLER` | 单一架构入口 `handle_arch_irq` | `generic_handle_arch_irq()` |
| `CONFIG_HARDIRQS_SW_RESEND` | 硬中断软件重发 | `kernel/irq/resend.c` |
| `CONFIG_GENERIC_IRQ_INJECTION` | 中断注入测试 | `kernel/irq/irq_test.c` |
| `threadirqs` | 启动参数,强制所有 handler 线程化 | `force_irqthreads()` |
| `irqfixup` / `noirqdebug` | 中断风暴的自动处理 | `kernel/irq/spurious.c` |

### 5.1 `IRQF_*` 标志

`include/linux/interrupt.h:74-88`:

| 标志 | 含义 |
| ---- | ---- |
| `IRQF_SHARED` | 允许多个设备共享同一中断线,**必须**提供 `dev_id` |
| `IRQF_PROBE_SHARED` | 探测阶段使用,未共享时也能注册 |
| `IRQF_PERCPU` | 每 CPU 独立的中断 |
| `IRQF_NOBALANCING` | 不参与中断亲和性均衡 |
| `IRQF_IRQPOLL` | 用于 `irqpoll` 驱动 |
| `IRQF_ONESHOT` | 线程化中断处理完之前保持屏蔽 |
| `IRQF_NO_SUSPEND` | 系统休眠时不停用 |
| `IRQF_FORCE_RESUME` | 休眠唤醒时强制重新启用 |
| `IRQF_NO_THREAD` | 即使 `threadirqs` 也不线程化 |
| `IRQF_EARLY_RESUME` | 在 `syscore` 阶段就恢复 |
| `IRQF_COND_SUSPEND` | 仅在共享时允许休眠 |
| `IRQF_NO_AUTOEN` | 注册时不自动启用 |
| `IRQF_NO_DEBUG` | 关闭 spurious 检测 |
| `IRQF_TIMER` | 定时器专用(`IRQF_NO_SUSPEND \| IRQF_NO_THREAD` 加一个标记位) |

触发类型(`IRQF_TRIGGER_*`)在 `include/linux/interrupt.h:31-38`: rising/falling/high/low。

## 6. 与其他模块的交互

- **软中断**:`irq_exit()` 末尾的 `invoke_softirq()` 是软中断最常用的触发点 —— 见 [08-softirq.md](./08-softirq.md)。
- **调度器**:`irq_enter()` 给 `preempt_count` 加 `HARDIRQ_OFFSET`,`in_interrupt()` 由此判断能否睡眠。
- **电源管理**:`irq_set_irq_wake()` 与 `wake_depth` 配合,让某个中断能唤醒系统。
- **CPU hotplug**:`kernel/irq/cpuhotplug.c` 在 CPU 下线时迁移中断。
- **procfs**:`/proc/interrupts` 由 `kernel/irq/proc.c` 输出,每行一个 `irq_desc`,列出每 CPU 的计数。
- **架构层**:`handle_arch_irq` / `sysvec_*` 是架构入口,`arch/x86/kernel/apic/` 下有 APIC 的具体分发。
- **启动流程**:[03-init.md](../boot/03-init.md) 里 `early_irq_init()`/`init_IRQ()` 就是这个子系统的初始化入口。

## 7. 参考资料

- `Documentation/core-api/genericirq.rst` —— Linux 中断子系统概述(最权威的入门)
- `Documentation/kernel-hacking/locking.rst` —— 中断上下文的锁规则
- `include/linux/interrupt.h` —— `irqaction`、`IRQF_*`、`request_irq()`
- `include/linux/irqdomain.h` —— `irq_domain` 的 API
- 相关文档:
  - [08-softirq.md](./08-softirq.md) —— 软中断:硬中断之后"下半部"的处理
  - [03-init.md](../boot/03-init.md) —— `init_IRQ()` 的调用位置
