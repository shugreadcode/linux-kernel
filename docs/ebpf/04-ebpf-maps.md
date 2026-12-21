# 04 eBPF map 子系统

> **对应源码**:`kernel/bpf/syscall.c`(`map_create_alloc()`、`bpf_map_*`)、`include/linux/bpf.h`(`struct bpf_map`、`struct bpf_map_ops`)、`kernel/bpf/hashtab.c`、`kernel/bpf/arraymap.c`、`kernel/bpf/ringbuf.c`、`kernel/bpf/bpf_local_storage.c`、`kernel/bpf/memalloc.c`、`kernel/bpf/bpf_lru_list.c`、`kernel/bpf/percpu_freelist.c`、`kernel/bpf/map_in_map.c`、`include/linux/bpf_types.h`
> **内核版本**:v7.3.9

## 1. 概述

map 是 eBPF 的数据平面:一块由内核管理、用户态与 BPF 程序都能访问的存储。它承担三种角色:

1. **键值存储**(`HASH`、`ARRAY`、`LRU_HASH`、`LPM_TRIE`、`QUEUE/STACK`、`BLOOM_FILTER`…),用于程序与用户态交换状态、程序之间共享数据;
2. **特殊对象容器**:`PROG_ARRAY`(tail call / 跳转表)、`PERF_EVENT_ARRAY`(perf 事件)、`DEVMAP`/`CPUMAP`/`XSKMAP`(XDP 重定向)、`STRUCT_OPS`、`ARENA`、`INSN_ARRAY`(7.3.9 新)、`RINGBUF`;
3. **挂在内核对象上的本地存储**:`SK_STORAGE`、`TASK_STORAGE`、`CGRP_STORAGE`、`INODE_STORAGE`。

所有 map 的公共入口是 `BPF_MAP_CREATE` → `map_create_alloc()`(`kernel/bpf/syscall.c:1389`),行为由 `include/linux/bpf_types.h` 中 `BPF_MAP_TYPE(id, ops)` 宏登记的 `struct bpf_map_ops` 决定。本篇讲通用框架(hash 表与数组两大实现、BTF/kptr/spinlock 元数据、内联查找、本地存储、`bpf_mem_alloc` 分配器);网络专用 map 见 [net/14-net-xdp.md](../net/14-net-xdp.md),`STRUCT_OPS` 见 [10](./10-ebpf-struct-ops.md)。

## 2. 关键数据结构

### 2.1 `struct bpf_map`(`include/linux/bpf.h:303`)

```c
struct bpf_map {
	u8 sha[SHA256_DIGEST_SIZE];         /* 内容摘要(7.3.x,用于 excl_prog_hash 匹配等) */
	const struct bpf_map_ops *ops;
	struct bpf_map *inner_map_meta;     /* map 套 map 时内层 map 的"模板" */
	enum bpf_map_type map_type;
	u32 key_size, value_size, max_entries;
	u64 map_extra;                      /* 按类型解释(bloom 的哈希个数、arena 的地址...) */
	u32 map_flags;                      /* BPF_F_NO_PREALLOC / BPF_F_MMAPABLE / BPF_F_RDONLY_PROG ... */
	u32 id;
	struct btf_record *record;          /* BTF 解析出的特殊字段:spin_lock / list_head / kptr / refcount */
	int numa_node;
	u32 btf_key_type_id, btf_value_type_id, btf_vmlinux_value_type_id;
	struct btf *btf;
	struct obj_cgroup *objcg;           /* memcg 计费 */
	char name[BPF_OBJ_NAME_LEN];
	struct mutex freeze_mutex;
	atomic64_t refcnt;                  /* 内核引用 */
	atomic64_t usercnt;                 /* 用户态 fd / bpffs / 程序引用 */
	atomic64_t writecnt;                /* 写者(用于 freeze 竞争检测) */
	spinlock_t owner_lock;  struct bpf_map_owner *owner;   /* 谁拥有它(如 struct_ops) */
	bool bypass_spec_v1, frozen, free_after_mult_rcu_gp, free_after_rcu_gp, was_inner_map;
	atomic64_t sleepable_refcnt;
	u64 cookie;
	char *excl_prog_sha;                /* 只允许指定 SHA256 的程序访问 */
	/* ... */
};
```

三个引用计数的分工:`refcnt` 是 BPF 程序 `used_maps`/内核内部持有的引用;`usercnt` 是用户态(fd、bpffs 文件、`mmap`)的引用,归零时 map 对用户态"消失"但可能仍被程序使用;`bpf_map_inc_with_uref()`/`bpf_map_put_with_uref()` 同时操作两者。`bpf_map_free()` 只在 `refcnt` 归零时调用;`bpf_map_put()`(`kernel/bpf/syscall.c:958`)先减 `refcnt`,为 0 时经工作队列 `bpf_map_free_deferred()`(`:923`)释放。

### 2.2 `struct bpf_map_ops`(`include/linux/bpf.h:87`)

| 回调 | 用途 | 典型实现 |
| ---- | ---- | -------- |
| `map_alloc_check` / `map_alloc` / `map_free` / `map_release` | 创建前校验、分配、释放、fd 关闭 | `htab_map_alloc_check()`(`kernel/bpf/hashtab.c:413`)/`htab_map_alloc()`(`:563`)/`htab_map_free()`(`:1652`) |
| `map_lookup_elem` / `map_update_elem` / `map_delete_elem` / `map_get_next_key` | BPF 程序 helper 调用的实际实现(返回指向值的**内核指针**) | `htab_map_lookup_elem()`(`:762`)、`htab_map_update_elem()`(`:1193`)、`htab_map_delete_elem()`(`:1527`) |
| `map_lookup_and_delete_elem`、`map_push_elem`/`map_pop_elem`/`map_peek_elem` | `QUEUE`/`STACK` 与 `LOOKUP_AND_DELETE` | `queue_stack_maps.c` |
| `map_lookup_percpu_elem` | `bpf_map_lookup_percpu_elem()` helper | percpu map |
| `map_*_batch` | `BPF_MAP_*_BATCH` 系统调用,未实现时用 `generic_map_*_batch()`(`kernel/bpf/syscall.c:2016-2130`) | |
| `map_fd_get_ptr` / `map_fd_put_ptr` / `map_fd_sys_lookup_elem` | fd 数组:在内核指针与 fd 之间转换 | `arraymap.c` 的 `PROG_ARRAY`/`PERF_EVENT_ARRAY`/`CGROUP_ARRAY` |
| **`map_gen_lookup`** | 返回一小段 BPF 指令,verifier 用它**内联**查找 | `htab_map_gen_lookup()`(`:783`)、`array_map_gen_lookup()`(`kernel/bpf/arraymap.c:218`) |
| `map_check_btf` / `map_seq_show_elem` | BTF 元数据校验、迭代器展示 | |
| `map_poke_track` / `map_poke_untrack` / `map_poke_run` | tail call 直接跳转的 patch 点(JIT 架构) | `prog_array_map_poke_run()`(`kernel/bpf/arraymap.c:1168`) |
| `map_direct_value_addr` / `map_direct_value_meta` | 让 `BPF_PSEUDO_MAP_VALUE` 能直接以常量地址访问(数组/insn array/arena) | `array_map_direct_value_addr()`(`:187`) |
| `map_mmap` / `map_mmap_fault` / `map_poll` | `BPF_F_MMAPABLE`、ringbuf 的 `poll()` | `array_map_mmap()`(`:609`)、`ringbuf_map_poll_kern()` |
| `map_for_each_callback` | `bpf_for_each_map_elem()` helper(`helpers.c`) | |

## 3. 核心流程

### 3.1 创建:`map_create_alloc()`

```text
kernel/bpf/syscall.c:1389(map_create_alloc)
 ├─ 校验 btf_*_type_id、numa_node、map_extra、excl_prog_hash(大小必须为 SHA256_DIGEST_SIZE)
 ├─ ops = bpf_map_types[map_type](:71 的表,由 bpf_types.h 展开);attr->map_ifindex 时换成 &bpf_map_offload_ops(:114)
 ├─ 权限:BPF_F_TOKEN_FD → bpf_token_get_from_fd/bpf_token_allow_cmd/bpf_token_allow_map_type;
 │        sysctl_unprivileged_bpf_disabled && !bpf_token_capable(CAP_BPF) → -EPERM;部分类型需 CAP_NET_ADMIN
 ├─ ops->map_alloc_check(attr)
 ├─ map = ops->map_alloc(attr);map->ops = ops;bpf_obj_name_cpy(map->name);map->cookie = gen_cookie_next()
 │   atomic64_set(refcnt/usercnt, 1);mutex_init(freeze_mutex);spin_lock_init(owner_lock)
 ├─ BTF:btf_get_by_fd(attr->btf_fd) → map_check_btf()(:1262):btf_type_id_size() 校验 key/value 类型大小与 map 一致,
 │   btf_parse_fields()(kernel/bpf/btf.c:4147)把 spin_lock/list_head/rb_root/kptr 字段解析到 map->record,再调 ops->map_check_btf()
 ├─ excl_prog_sha 拷贝(程序签名匹配);map->bypass_spec_v1 由 bpf_bypass_spec_v1() 决定
 └─ 返回 map;回到 map_create()(:1637):bpf_get_file_flag → security_bpf_map_create → bpf_map_alloc_id
     → bpf_map_save_memcg → bpf_map_new_fd(anon inode, bpf_map_fops)
```

分配内存一律走 `bpf_map_area_alloc()`(`:409`)/`bpf_map_area_mmapable_alloc()`(`:414`):小块用 `kmalloc_node`,大块用 `__vmalloc_node_range`,`gfp` 经 `bpf_memcg_flags()`(`include/linux/bpf.h:4219`)加 `__GFP_ACCOUNT` 做 memcg 计费;可 mmap 的按 `SHMLBA` 对齐并设 `VM_USERMAP`。小对象用 `bpf_map_kmalloc_node()`/`bpf_map_kzalloc()`(`:525`/`:551`),它们多一个 `map->frozen`/写者检查以配合 freeze。

### 3.2 两条访问路径:系统调用 vs BPF 程序

```text
用户态:map_lookup_elem()/map_update_elem()(syscall.c)
          → bpf_map_copy_value()/bpf_map_update_value() → map->ops->map_lookup_elem/map_update_elem
BPF 程序:bpf_map_lookup_elem(map, key)(kernel/bpf/helpers.c:45,BPF_CALL_2)
          → map->ops->map_lookup_elem(map, key)(直接调用,要求 bpf_rcu_lock_held())
          → verifier:返回 PTR_TO_MAP_VALUE_OR_NULL(配 id),判空后才能读写
          → bpf_do_misc_fixups()(kernel/bpf/fixups.c:2181)调 map_gen_lookup() 把"call + 判空 + 偏移"内联进程序
```

内联的意义:hash 表的 `htab_map_gen_lookup()` 仍调用 `__htab_map_lookup_elem()`,但省掉了 helper 调用约定(参数打包、返回值包装)与一次 `bpf_prog_run` 层的间接跳转;数组的 `array_map_gen_lookup()` 则完全展开成几条算术指令,并且当 `!map->bypass_spec_v1` 时插入 `AND index_mask`(Spectre v1 缓解)。

### 3.3 哈希表:`kernel/bpf/hashtab.c`

```c
struct bucket { struct hlist_nulls_head head; rqspinlock_t raw_lock; };  /* :81 */
struct bpf_htab {                                                           /* :86 */
	struct bpf_map map;
	struct bpf_mem_alloc ma, pcpu_ma;   /* 非预分配时的对象分配器 */
	struct bucket *buckets;
	void *elems;                        /* 预分配时连续的元素区 */
	union { struct pcpu_freelist freelist; struct bpf_lru lru; };
	struct htab_elem *__percpu *extra_elems;   /* 每 CPU 额外 1 个元素,避免 NMI 下死锁 */
	atomic_t count; u32 n_buckets, elem_size, hashrnd;
};
```

- **四种变体**由 `map_type`/`map_flags` 组合决定(`htab_map_alloc_check()`,`:413`):`HASH`/`PERCPU_HASH`、`LRU_HASH`/`LRU_PERCPU_HASH`;`BPF_F_NO_PREALLOC` 关闭预分配(用 `bpf_mem_alloc` 按需分配),`BPF_F_NO_COMMON_LRU` 让 LRU 变成每 CPU 独立,`BPF_F_ZERO_SEED` 关闭哈希随机化(测试用)。
- **查找无锁**:`__htab_map_lookup_elem()`(`:742`)要求 `bpf_rcu_lock_held()`,计算 `htab_map_hash()` → `select_bucket()` → `lookup_nulls_elem_raw()` 沿 nulls 链表比对 hash 与 key;读者不加锁,写者持 `bucket->raw_lock`(`rqspinlock`,`kernel/bpf/rqspinlock.c`,带 deadlock/timeout 检测)。
- **插入** `htab_map_update_elem()`(`:1193`)→ `alloc_htab_elem()`(`:1089`):预分配模式从 `pcpu_freelist_pop()`(`percpu_freelist.c`)拿一个空元素,不足时退回 `extra_elems`;非预分配用 `bpf_mem_alloc()`(percpu 变体走 `pcpu_ma`);LRU 表先 `bpf_lru_populate()`(`kernel/bpf/bpf_lru_list.c:645`)建表,淘汰时 `bpf_lru_push_free()`(`:583`)。in-place 更新(`htab_map_update_elem_in_place()`,`:1381`)在持锁下 `copy_map_value()`,尊重 BTF 记录的 `spin_lock` 字段(`BPF_F_LOCK`)。
- **`BPF_MAP_TYPE_RHASH`**(7.3.x 新,`rhtab_map_ops`,`:3546`):可动态扩容的哈希表,迭代器实现 `bpf_iter_init_rhash_map()`(`:3511`)。
- **map 套 map**(`HASH_OF_MAPS`,`htab_of_maps_map_ops`,`:2768`):值是内层 map 指针,创建时用 `bpf_map_meta_alloc()`(`kernel/bpf/map_in_map.c:10`)记录模板,更新时 `bpf_map_meta_equal()`(`:84`)校验内外层类型/大小一致;内层 map 若设置了 `excl_prog_sha` 则拒绝。

### 3.4 数组族:`kernel/bpf/arraymap.c`

`struct bpf_array` = `bpf_map` + `elem_size`/`index_mask` + `ptrs[]`(指针数组)或 `value[]`(内联值,`include/linux/bpf.h:2447-2453`)。`ARRAY`/`PERCPU_ARRAY` 查找就是 `array->value + (index & index_mask) * elem_size`(`array_map_lookup_elem()`,`:167`);更新 `array_map_update_elem()`(`:392`)按 `map_flags` 分支:`BPF_F_LOCK` 要求 BTF 里有 `spin_lock` 并用 `copy_map_value_locked()`,percpu 数组用 `this_cpu_ptr(array->pptrs[index])`。`PROG_ARRAY`(`prog_array_map_ops`,`:1277`)的值是 `struct bpf_prog *`,`bpf_fd_array_map_update_elem()`(`:959`)把 fd 换成程序指针并 `bpf_prog_map_compatible()` 校验 tail call 兼容性;`prog_array_map_poke_run()`(`:1168`)在数组元素变化时对所有"直接跳转"的 JIT 程序做 `bpf_arch_text_poke()`。`PERF_EVENT_ARRAY`(`:1383`)保存 perf 事件 fd,供 `bpf_perf_event_output()` 使用。`ARRAY_OF_MAPS` 见 `array_of_maps_map_ops`(`:1505`)。

### 3.5 ringbuf:`kernel/bpf/ringbuf.c`

```text
mmap 视图(BPF_F_MMAPABLE 不是必须的,ringbuf 本身支持 mmap):
 ┌──────────────┬──────────────┬──────────────────────────────┐
 │ consumer_pos │ producer_pos │ data 页 × N(环形,2 的幂大小)│
 └──────────────┴──────────────┴──────────────────────────────┘
  用户态写(消费后) 内核/BPF 写   每条记录:struct bpf_ringbuf_hdr{len(含 BUSY 位),pg_off} + 数据
```

`__bpf_ringbuf_reserve()`(`:463`):`smp_load_acquire(consumer_pos)` → 持 `rb->spinlock`(`raw_res_spin_lock_irqsave`)→ 检查被覆盖位置的旧记录 `len` 是否带 `BPF_RINGBUF_BUSY_BIT`(生产者未提交/丢弃)→ `bpf_ringbuf_has_space()` → 写入 `hdr->len = size | BUSY`、`pg_off` → `smp_store_release(producer_pos, new_prod_pos)` → 返回记录指针;程序随后 `bpf_ringbuf_submit()`(`:587`)/`bpf_ringbuf_discard()`(`:600`)清 BUSY 位并 `bpf_ringbuf_notify()`(`:154`,`irq_work_queue` 唤醒 `poll()`)。用户态只更新 `consumer_pos`。`USER_RINGBUF`(`user_ringbuf_map_ops`,`:393`)方向相反:用户态生产,`bpf_user_ringbuf_drain()`(`:748` `__bpf_user_ringbuf_peek()`)消费。7.3.x 新增 `overwrite_mode`(写满时覆盖旧记录而不是失败)。

### 3.6 本地存储:`bpf_local_storage.c` + 各 owner 文件

每个"owner"(socket/task/cgroup/inode)上挂一个 `struct bpf_local_storage`(`include/linux/bpf_local_storage.h:96`):`cache[BPF_LOCAL_STORAGE_CACHE_SIZE]` 最近使用的 map→数据缓存 + `list` 所有 `bpf_local_storage_elem`(每个元素含 `smap` 指针与内联数据)。`bpf_local_storage_update()`(`:574`)在 owner 的锁下查找/插入,`bpf_local_storage_lookup()`(`include/linux/bpf_local_storage.h:157`)先查缓存;owner 销毁时 `bpf_local_storage_destroy()`(`:760`)。四个前端只是提供"取 owner 的 storage 指针"和生命周期钩子:`bpf_sk_storage_get()`(`net/core/bpf_sk_storage.c:235`)、`bpf_task_storage_get()`(`kernel/bpf/bpf_task_storage.c:168`)、`bpf_cgrp_storage_get()`(`kernel/bpf/bpf_cgrp_storage.c:125`)、`bpf_inode_storage_get()`(`kernel/bpf/bpf_inode_storage.c:122`)。老的 `BPF_MAP_TYPE_CGROUP_STORAGE`(`local_storage.c`,`cgroup_storage_map_ops`)已标记 deprecated,由 `CGRP_STORAGE` + `bpf_get_local_storage()`(`kernel/bpf/cgroup.c:1854`)取代。

### 3.7 `bpf_mem_alloc`:`kernel/bpf/memalloc.c`

非预分配哈希表、`bpf_obj_new()`、local storage、cpumap 等都从 `struct bpf_mem_alloc` 拿对象:`bpf_mem_alloc_init(ma, size, percpu)`(`:539`)按大小建立一组 per-CPU `bpf_mem_cache`,每个 cache 维护两个 `llist`(free_list 与 free_llist)并由 `irq_work`(`bpf_mem_refill()`,`:457`)在空闲时批量补充页面;`bpf_mem_alloc()`/`bpf_mem_free()`(`include/linux/bpf_mem_alloc.h`)是无锁快路径;释放的对象经 `call_rcu_tasks_trace()` 批量回收(`do_call_rcu_ttrace()`,`:347`),所以 BPF 程序可以在 RCU 读侧安全地 `bpf_obj_drop()`。

## 4. 关键代码走读

### 4.1 `htab_map_gen_lookup()`:内联的查找

`kernel/bpf/hashtab.c:783`

```c
static int htab_map_gen_lookup(struct bpf_map *map, struct bpf_insn *insn_buf)
{
	struct bpf_insn *insn = insn_buf;
	const int ret = BPF_REG_0;
	*insn++ = BPF_EMIT_CALL(__htab_map_lookup_elem);       /* 仍是函数调用,但省掉 ops 间接层 */
	*insn++ = BPF_JMP_IMM(BPF_JEQ, ret, 0, 1);              /* 为 NULL 则返回 0 */
	*insn++ = BPF_ALU64_IMM(BPF_ADD, ret, offsetof(struct htab_elem, key)
				 + round_up(map->key_size, 8)); /* 跳过 key 得到 value */
	return insn - insn_buf;
}
```

这次内联发生在 **verifier 模拟结束之后** 的 `bpf_do_misc_fixups()`(`kernel/bpf/fixups.c:2163-2200`)中,且仅当 `prog->jit_requested && BITS_PER_LONG == 64`、被调用 helper 是 `map_lookup_elem` 且 `ops->map_gen_lookup` 存在时;插入的 `BPF_EMIT_CALL(__htab_map_lookup_elem)` 把 `imm` 设成"相对 `__bpf_call_base` 的偏移",解释器(`JMP_CALL`)与 JIT(`emit_call`)都把它当普通 helper 调用直接跳到内核函数。verifier 不会再模拟这几条指令——它们是内核自己生成的,受信任。

### 4.2 `map_check_btf()`:BTF 带来了什么

`kernel/bpf/syscall.c:1262`。有 `btf_key_type_id`/`btf_value_type_id` 时:用 `btf_type_id_size()` 取出类型与大小,要求与 `map->key_size`/`value_size` 完全一致;然后 `btf_parse_fields()`(`kernel/bpf/btf.c:4147`)扫描值类型里的 `struct bpf_spin_lock`、`bpf_list_head`/`bpf_rb_root`、kptr(`__kptr*`、`__kptr_ref`、`__kptr_untrusted`、`__percpu_kptr`)字段,生成 `map->record`;最后调 `ops->map_check_btf()` 让具体 map 类型做额外检查(如 struct_ops 要求特定成员)。verifier 对 `PTR_TO_MAP_VALUE` 的成员访问在 `check_mem_access()` 路径上交给 `btf_struct_access()`(`kernel/bpf/verifier.c:6289` → `kernel/bpf/btf.c:7481`),它读 `map->record` 判断:`spin_lock` 区域不可直接写,只能用 `bpf_spin_lock()`;kptr 字段只能用 `bpf_kptr_xchg()` 改;`list_head`/`rb_root` 只能用 kfunc 操作。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_BPF_SYSCALL` | 所有 map 类型;`include/linux/bpf_types.h` 中按配置裁剪(如 `CGROUP_BPF`、`NET`、`PERF_EVENTS`、`NET_CLS_BPF`、`CONFIG_INET`、`CONFIG_LWT`、`CONFIG_BPF_LSM`…) |
| `CONFIG_MEMCG` | `map->objcg` 计费 |
| `CONFIG_NUMA` | `numa_node` 参数 |
| `CONFIG_SECURITY` | `map->security` blob |
| `BPF_F_NO_PREALLOC` / `BPF_F_NO_COMMON_LRU` / `BPF_F_ZERO_SEED` / `BPF_F_MMAPABLE` / `BPF_F_RDONLY_PROG` / `BPF_F_WRONLY_PROG` / `BPF_F_LOCK` / `BPF_F_CPU` / `BPF_F_ALL_CPUS` / `BPF_F_INNER_MAP` / `BPF_F_LINK`(struct_ops) | 每张 map 的行为开关 |

## 6. 与其他模块的交互

- **verifier**([02](./02-ebpf-verifier.md)):`check_map_access()`/`check_map_access_type()` 校验边界与读写权限;`map_gen_lookup` 内联;`btf_struct_access()` 处理 BTF 字段。
- **系统调用**([03](./03-ebpf-syscall.md)):`map_create()`、`map_*()`、batch、freeze。
- **运行时**([05](./05-ebpf-runtime.md)):`PROG_ARRAY` 的 `map_poke_*` 与 tail call 直接跳转;`bpf_mem_alloc` 也用于 `bpf_obj_new()`。
- **网络**:`DEVMAP`/`CPUMAP`/`XSKMAP`/`SOCKMAP`/`SOCKHASH`/`REUSEPORT_SOCKARRAY` —— [net/14](../net/14-net-xdp.md)、[net/04](../net/04-net-socket.md)。
- **cgroup**:`CGRP_STORAGE`/`CGROUP_STORAGE`/`CGROUP_ARRAY` —— [08](./08-ebpf-cgroup-lsm.md)。
- **迭代器**:`map_iter.c`、`hashtab.c`/`arraymap.c` 中的 `bpf_iter_*` —— [09](./09-ebpf-bpffs-iter.md)。

## 7. 参考资料

- `Documentation/bpf/maps.rst`:map 概览与各类型的说明入口(`map_hash.rst`、`map_array.rst`、`ringbuf.rst`、`map_lpm_trie.rst`、`map_bloom_filter.rst`、`map_of_maps.rst`、`map_queue_stack.rst`、`map_cgrp_storage.rst`、`map_sk_storage.rst`、`map_sockmap.rst`、`map_cpumap.rst`、`map_devmap.rst`、`map_xskmap.rst`)。
- `Documentation/bpf/graph_ds_impl.rst`:BPF 链表/红黑树(依赖 map 的 BTF `list_head` 字段)。
- `include/uapi/linux/bpf.h` 中 `enum bpf_map_type` 与 `union bpf_attr.map_create` 的注释。
