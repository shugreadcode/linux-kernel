# 09 bpffs、BPF token 与迭代器

> **对应源码**:`kernel/bpf/inode.c`、`kernel/bpf/token.c`、`kernel/bpf/bpf_iter.c`、`kernel/bpf/task_iter.c`、`kernel/bpf/cgroup_iter.c`、`kernel/bpf/map_iter.c`、`kernel/bpf/prog_iter.c`、`kernel/bpf/link_iter.c`、`kernel/bpf/kmem_cache_iter.c`、`kernel/bpf/dmabuf_iter.c`、`include/linux/bpf.h`(`struct bpf_iter_reg`)、`include/uapi/linux/bpf.h`(`union bpf_iter_link_info`)
> **内核版本**:v7.3.9

## 1. 概述

本篇覆盖三个相对独立、但都"把 BPF 对象暴露成文件"的子系统:

1. **bpffs**(`mount -t bpf bpf /sys/fs/bpf`,`kernel/bpf/inode.c`):让 BPF 对象(map / prog / link / 迭代器)拥有**路径名**。对象是匿名 fd,进程退出就没了;pin 到 bpffs 后,代理/监控这类长期程序才能在重启后重新 `open()` 到同一个 map;也是容器把 BPF 对象交给另一进程的标准方式。
2. **BPF token**(`kernel/bpf/token.c`):把 bpffs 超级块上的"委托权限"(`delegate_cmds/maps/progs/attachs` 挂载选项)变成一个 fd,容器内的非特权进程拿它就能加载 BPF——这是 v6.26+ 的容器友好方案,取代"在 init ns 里给 CAP_BPF"。
3. **迭代器**(`kernel/bpf/bpf_iter.c` + 各 `*_iter.c`):把"遍历内核对象"(task、cgroup、map、prog、tcp socket、VMA、kallsyms…)做成 `seq_file`,每遇到一个对象就运行一次 BPF 程序;用户态 `read()` 一个 anon inode 就能 dump 整个内核状态,无需一次把全部内容装进 map。

## 2. 关键数据结构

### 2.1 bpffs 与 token

| 结构 / 符号 | 位置 | 作用 |
| ----------- | ---- | ---- |
| `struct bpf_mount_opts` | `kernel/bpf/inode.c` | 挂载选项:`mode`、`uid`/`gid`、`delegate_cmds/maps/progs/attachs` 掩码;挂在 `sb->s_fs_info` |
| `bpf_fs_parameters` | `:985-995` | `fsparam_u32("uid")`、`gid`、`u32oct("mode")`、`fsparam_string("delegate_cmds"/"delegate_maps"/"delegate_progs"/"delegate_attachs")` |
| `bpf_fs_type` | `:1285-1289` | `.name = "bpf"`,`.init_fs_context = bpf_init_fs_context`,`.kill_sb = bpf_kill_super`,`.fs_flags = FS_USERNS_MOUNT`(非 init user ns 可挂载) |
| `bpf_super_ops` | `:968` | `statfs`、`show_options`、`free_inode` 等 |
| `bpffs_obj_fops` / `bpffs_map_fops` | `:364` / `:353` | pin 文件的 `file_operations`:`.open` 返回一个新的对象 fd(`bpffs_obj_open()`/`bpffs_map_open()`);支持 `cat` 的 map(`bpf_map_support_seq_show()`)用后者,其 `read` 走 map 的 `map_seq_show_elem()` 逐键 dump |
| `bpf_prog_iops` / `bpf_map_iops` / `bpf_link_iops` | `:392-420` | pin 文件的 `inode_operations`,随对象类型选 `i_fop` |
| `enum bpf_type` | `include/linux/bpf.h`(`BPF_MAP`/`BPF_PROG`/`BPF_LINK`) | `inode->i_private` 存对象指针,`i_fop` 决定类型 |
| `struct bpf_token` | `include/linux/bpf.h` | `allowed_cmds/maps/progs/attachs`、`userns`、`id`;`bpf_token_fops`(`kernel/bpf/token.c:107`) |

### 2.2 迭代器

| 结构 | 位置 | 作用 |
| ---- | ---- | ---- |
| `struct bpf_iter_reg` | `include/linux/bpf.h:3063` | 每个 target 的注册信息:`target`(名字,如 `"task"`)、`attach_target`/`detach_target`(可选:按 map/task/pid/cgroup 过滤)、`show_fdinfo`/`fill_link_info`、`get_func_proto`(可选的 target 专属 helper)、`ctx_arg_info[]` + `ctx_arg_info_size`(ctx 参数类型,`BPF_ITER_CTX_ARG_MAX` 个)、`feature`、`seq_info` |
| `struct bpf_iter_target_info` | `kernel/bpf/bpf_iter.c` | 注册表 `targets` 链表中的节点:`reg_info`、`btf_id`(函数 `bpf_iter_<target>` 的 BTF id,由 `cache_btf_id()` 缓存)、`list` |
| `struct bpf_iter_link` | `:16` | `struct bpf_link` + `tinfo` + `aux`(attach_target 的输出,如目标 map/task 指针) |
| `struct bpf_iter_priv_data` | `kernel/bpf/bpf_iter.c:23` | 每个 `read()` 会话(`seq->private`)的状态:`tinfo`、`seq_info`、`prog`、`session_id`、`seq_num`、`done_stop`、`target_private` |
| `struct bpf_iter_meta` | `include/linux/bpf.h:3075` | 程序看到的元数据:`struct seq_file *seq`(供 `bpf_seq_printf()`/`bpf_seq_write()` 输出)、`session_id`、`seq_num` |
| `struct bpf_iter_seq_info` | `include/linux/bpf.h` | `seq_ops` + `seq_priv_size` + `init_seq_private`/`fini_seq_private`(每 target 的 seq 实现) |
| `union bpf_iter_link_info` | `include/uapi/linux/bpf.h:132` | `map_fd`/`map_name`、`task_fd`/`pid`/`pid_fd`、`cgroup_fd`/`cgroup_id` 等 attach 过滤条件 |

## 3. 核心流程

### 3.1 bpffs:挂载、pin 与 get

```text
mount -t bpf [-o mode=0700,uid=...,gid=...,delegate_cmds=...,delegate_maps=...] bpf /sys/fs/bpf
  └─ bpf_init_fs_context()  kernel/bpf/inode.c:1251 → fs_context 带上 bpf_fs_parameters
      → bpf_parse_param()   :998  解析选项(委托项形如 "any" 或 "cmd1|cmd2" / "0x...")
      → bpf_get_tree()      :1232 → bpf_fill_super()  :1192
            sb->s_magic = BPF_FS_MAGIC;sb->s_op = &bpf_super_ops;
            sb->s_fs_info = opts;s_root = 目录 inode(S_IFDIR|0777,目录 iops 见下)

BPF_OBJ_PIN(fd, pathname)  → bpf_obj_pin_user()  :538
  └─ bpf_fd_probe_obj(ufd, &type)  :91  按 f_op 判断 fd 是 map/prog/link
     → bpf_obj_do_pin(path_fd, pathname, raw, type)  :496
          start_creating_user_path() → security_path_mknod()
          → vfs_mkobj(dentry, S_IFREG|0600, bpf_mkprog/bpf_mkmap/bpf_mklink)  :395/401/410
                (mkobj 回调把 inode->i_private = raw,i_fop = bpffs_obj_fops,并 bpf_any_get() 取引用 :53)

BPF_OBJ_GET(pathname)  → bpf_obj_get_user()  :587
  └─ user_path_at() → inode->i_fop == bpffs_obj_fops 或 bpffs_map_fops → bpf_any_get(inode->i_private, type)
     → anon_inode_getfd("bpf_map"/"bpf_prog"/"bpf_link", 对应 fops) —— 返回的是一个**新的匿名 fd**,不是 bpffs 文件
```

目录的 `inode_operations`(`:469-475`)提供 `lookup`/`mkdir`/`rename`/`unlink`(后两者用 VFS 的 `simple_*`):直接对 pin 文件 `open()`(不经 `BPF_OBJ_GET`)走 `bpffs_obj_open()`(`:359`)/`bpffs_map_open()`(`:306`):用 `anon_inode_getfd()` 再包一层并替换 `file->f_op`,效果等价于 `BPF_OBJ_GET`,差别只在权限检查走路径名而非 `bpf_map_get()`。pin 的迭代器文件用 `bpf_iter_fops`(`kernel/bpf/bpf_iter.c:292`),`open()` 后直接 `read()`。`bpf_mkdir()`(`kernel/bpf/inode.c:179`)创建目录(`S_IFDIR`,任意层级),目录本身没有对象,是 token 的载体;而 token 只能在挂载点**根目录**上创建(见 §3.2)。`BPF_OBJ_PIN` 用 `start_creating_user_path()`(支持 `path_fd` 相对路径,`BPF_OBJ_LAST_FIELD path_fd`)。

### 3.2 BPF token

```text
mount -t bpf -o delegate_cmds=... delegate_maps=... delegate_progs=... delegate_attachs=... bpf /sys/fs/bpf
  (容器内 uid 1000 的用户,拥有该 user ns 的 CAP_BPF)
BPF_TOKEN_CREATE{bpffs_fd} → bpf_token_create()  kernel/bpf/token.c:112
  ├─ fd 获取 bpffs 根目录的 path;要求:dentry == sb->s_root、sb->s_op == &bpf_super_ops
  ├─ userns = sb->s_user_ns;要求 current_user_ns() == userns 且 ns_capable(userns, CAP_BPF)
  │     且 current_user_ns() != &init_user_ns(init ns 里创建 token 无意义 → -EOPNOTSUPP)
  ├─ 至少一个 delegate_* 非零,否则 -ENOENT
  ├─ security_bpf_token_create()
  └─ anon_inode_getfd("bpf_token", &bpf_token_fops) → token->userns = userns;allowed_* 来自 mnt_opts
```

使用:`BPF_MAP_CREATE`/`BPF_PROG_LOAD` 带 `BPF_F_TOKEN_FD` + `*_token_fd`,verifier/系统调用层用 `bpf_token_capable(token, CAP_BPF)`(`:17`)代替 `bpf_capable()`,`bpf_token_allow_cmd/map_type/prog_type()`(`:238-255`)按掩码过滤。token 只能"缩小"权限,不能放大:它授予的 `CAP_NET_ADMIN`/`CAP_PERFMON` 同样要经 `ns_capable(token->userns, cap)`。fdinfo 输出 `allowed_cmds/maps/progs/attachs`。

### 3.3 迭代器:从加载到 `read()`

```text
1. 加载:BPF_PROG_TYPE_TRACING + attach_type = BPF_TRACE_ITER + attach_btf_id = **函数** bpf_iter_<target> 的 BTF id
     (每个 target 用 DEFINE_BPF_ITER_FUNC(target, struct bpf_iter_meta *meta, ...)  include/linux/bpf.h:3004
       生成一个空的 __init 函数,其 BTF 原型就是程序的 ctx 签名,如 DEFINE_BPF_ITER_FUNC(task, meta, struct task_struct *task))
     verifier: bpf_check_attach_target() 的 BPF_TRACE_ITER 分支(kernel/bpf/verifier.c:20599)要求目标是函数并提炼原型;
               bpf_iter_prog_supported()(kernel/bpf/bpf_iter.c:346)检查 attach_func_name 以 "bpf_iter_" 开头、去掉前缀后
               与某个已 register 的 reg_info->target 同名,并 cache_btf_id();ctx 参数类型取自 reg_info->ctx_arg_info
2. 挂载:BPF_LINK_CREATE{prog_fd, attach_type = BPF_TRACE_ITER, iter_info} → link_create() → bpf_iter_link_attach()  :523
     ├─ bpf_check_uarg_tail_zero(ulinfo) 拷入 union bpf_iter_link_info
     ├─ 找 tinfo,bpf_iter_target_support_prog()(:76) 检查 prog 的类型/attach_btf_id
     ├─ bpf_link_init(BPF_LINK_TYPE_ITER) + bpf_link_prime();link->tinfo = tinfo
     └─ 若 reg_info->attach_target 存在(map_fd/task/pid/cgroup...):tinfo->reg_info->attach_target(prog, &linfo, &link->aux)
        例:task_iter 的 bpf_iter_attach_task():按 pid/pid_fd/task_fd 找到 task,记录到 aux->task
3. 创建会话:BPF_ITER_CREATE{link_fd} → bpf_iter_create()  kernel/bpf/syscall.c:6207 → bpf_iter_new_fd(link)  :652
     └─ anon_inode_getfd("bpf_iter", &bpf_iter_fops)  → file->private_data = link
4. 读取:read() → bpf_seq_read()  :102(简化版 seq_read,不依赖 seq_file 的内部锁语义)
     ├─ 首次:prepare_seq_file(file, link)  :607:__seq_open_private(file, seq_info->seq_ops, total_priv_dsize)
     │     分配 bpf_iter_priv_data(其后紧跟 target_private),调 seq_info->init_seq_private(target_private, &link->aux),
     │     init_seq_meta() 记录 tinfo/seq_info/prog,生成 session_id
     ├─ seq_ops->start/next/show/stop:每到一个对象,show 回调(各 target 实现,如 task_iter.c 的 task_seq_show() `:194`)
     │     ├─ prog = bpf_iter_get_info(&meta, false)  :675  取 prog、session_id、seq_num
     │     ├─ 构造 ctx(struct bpf_iter_task{ meta, task }),bpf_iter_run_prog(prog, &ctx)  :698
     │     │     非 sleepable:rcu_read_lock_dont_migrate() + bpf_set_run_ctx();sleepable:rcu_read_lock_tasks_trace() + migrate_disable()
     │     │     返回 0 → 成功;1 → -EAGAIN(同一对象重试,用于 bpf_iter_num_next() 风格的循环)
     │     └─ 程序用 bpf_seq_printf(seq, fmt, ...)/bpf_seq_write(seq, data, len) 写到用户缓冲区
     │        (kernel/trace/bpf_trace.c:490/528,经 tracing_verifier_ops 的 bpf_tracing_func_proto() 放行)
     └─ stop:done_stop = true 后再以 in_stop = true 调一次 show(让程序输出收尾内容)
```

**程序内的迭代方式**:两种。(a) 老 style:程序体就是"每个对象调用一次",用 `bpf_seq_printf` 输出;(b) kfunc style:在程序里 `struct bpf_iter_num it; bpf_iter_num_new(&it, 0, 10); while ((v = bpf_iter_num_next(&it))) {...} bpf_iter_num_destroy(&it);`——verifier 对 `bpf_iter_<x>_new/next/destroy` 做专门的状态跟踪(`is_iter_new_kfunc()`/`process_iter_next_call()`,`kernel/bpf/verifier.c:7826/8144`),确保 `next` 只在 `new` 之后、`destroy` 之前调用,`destroy` 必然执行(包括提前 `return` 的路径)。`bpf_iter_num_*` 定义在 `kernel/bpf/bpf_iter.c:788-837`(`__bpf_kfunc`),其他 target 的 kfunc(如 `bpf_iter_css_new/next/destroy`、`bpf_iter_task_new`…)在各 `*_iter.c` 中,并带 `KF_ITER_NEW/NEXT/DESTROY` 标志注册到 BTF kfunc 集合(`btf_check_iter_kfuncs()`,`kernel/bpf/btf.c:8881`)。

**现有 target(v7.3.9,按 `bpf_iter_reg` 定义位置)**:`task`、`task_file`、`task_vma`(`kernel/bpf/task_iter.c`);`cgroup`(`cgroup_iter.c`,另有 `bpf_iter_css_*` kfunc);`bpf_map`、`bpf_map_elem`(`map_iter.c`,后者用于 `bpf_for_each_map_elem()`);`bpf_prog`(`prog_iter.c`);`bpf_link`(`link_iter.c`);`kmem_cache`(`kmem_cache_iter.c`);`dmabuf`(`dmabuf_iter.c`);`ksym`(`kernel/kallsyms.c`);`unix`、`udp`、`tcp`、`ipv6_route`(`net/` 下对应文件);`sockmap`(`net/core/sock_map.c`);`bpf_sk_storage_map`(`net/core/bpf_sk_storage.c`);`netlink`(`net/netlink/af_netlink.c`);`num`(无内核对象,纯计数器,`kernel/bpf/bpf_iter.c:788-837`);以及 BTF 相关的 `bpf_iter_btf_id`(由 `kernel/bpf/btf_iter.c`/libbpf 共享实现支持)。

## 4. 关键代码走读

### 4.1 `bpf_iter_run_prog()`:每个对象运行一次

`kernel/bpf/bpf_iter.c:698`

```c
int bpf_iter_run_prog(struct bpf_prog *prog, void *ctx)
{
	struct bpf_run_ctx run_ctx, *old_run_ctx;
	int ret;
	if (prog->sleepable) {
		rcu_read_lock_trace();  migrate_disable();  might_fault();
		old_run_ctx = bpf_set_run_ctx(&run_ctx);
		ret = bpf_prog_run(prog, ctx);
		bpf_reset_run_ctx(old_run_ctx);
		migrate_enable();  rcu_read_unlock_trace();
	} else {
		rcu_read_lock_dont_migrate();
		old_run_ctx = bpf_set_run_ctx(&run_ctx);
		ret = bpf_prog_run(prog, ctx);
		bpf_reset_run_ctx(old_run_ctx);
		rcu_read_unlock_migrate();
	}
	return ret == 0 ? 0 : -EAGAIN;   /* 1:重试同一对象;>1 视为错误 */
}
```

可睡眠程序用 `rcu_read_lock_trace()`(tasks-trace RCU),允许 `bpf_copy_from_user()`;`bpf_set_run_ctx()` 让 `bpf_get_attach_cookie()` 等生效。返回 `-EAGAIN` 时 seq 层不会推进到下一个对象。

### 4.2 `bpf_iter_get_info()`:识别"是不是迭代器在调我"

`kernel/bpf/bpf_iter.c:675`。同一个 tracing 程序理论上可以既被迭代器调用又被别处调用,`bpf_iter_get_info()` 通过 `seq->file->f_op == &bpf_iter_fops` 确认 `meta->seq` 确实来自迭代器会话,再从 `seq->private` 反推 `bpf_iter_priv_data`,取回 `session_id`/`seq_num`;`in_stop && done_stop` 时返回 NULL 防止 stop 回调被重复调用。`bpf_seq_printf()`/`bpf_seq_write()`(`kernel/bpf/helpers.c`)内部也会检查 `seq` 的身份。

## 5. 配置与开关

| 配置 | 影响 |
| ---- | ---- |
| `CONFIG_BPF_SYSCALL` | bpffs、token、迭代器全部依赖 |
| `CONFIG_USER_NS` | bpffs `FS_USERNS_MOUNT` 与 token 的 userns 语义 |
| `CONFIG_DEBUG_INFO_BTF` | 迭代器 attach 函数 `bpf_iter_<target>` 的 BTF、ctx 参数类型 |
| `CONFIG_BPF_EVENTS` | `BPF_PROG_TYPE_TRACING` 存在,迭代器程序类型才存在 |
| 各 target 所在文件的 Kconfig | 如 `CONFIG_PROC_FS`/`CONFIG_MMU`(task/vma)、`CONFIG_NET`(网络类)、`CONFIG_KALLSYMS`(`ksym`)等 |

## 6. 与其他模块的交互

- **系统调用**([03](./03-ebpf-syscall.md)):`BPF_OBJ_PIN/GET`、`BPF_TOKEN_CREATE`、`BPF_ITER_CREATE`。
- **verifier**([02](./02-ebpf-verifier.md)):`BPF_TRACE_ITER` 的 attach 校验、迭代器 kfunc 的状态跟踪。
- **tracing**([06](./06-ebpf-tracing.md)):迭代器是 `TRACING` 类型的一种 attach 目标,但不走 trampoline。
- **map**([04](./04-ebpf-maps.md)):`bpf_map`/`bpf_map_elem` 迭代器;`map_iter.c` 的 `map_for_each_callback`。
- **VFS**:bpffs 是标准 `file_system_type`,pin/get 复用路径名查找 —— [vfs/32-vfs-namei.md](../vfs/32-vfs-namei.md)、[vfs/33-vfs-mount.md](../vfs/33-vfs-mount.md)。
- **cgroup**([08](./08-ebpf-cgroup-lsm.md)):`cgroup`/`css` 迭代器。

## 7. 参考资料

- `Documentation/bpf/bpf_iterators.rst`:迭代器的用户态与内核侧说明。
- `include/uapi/linux/bpf.h` 中 `BPF_TOKEN_CREATE`、`BPF_ITER_CREATE`、`union bpf_iter_link_info` 的注释;`kernel/bpf/token.c` 文件头的委托说明。
- `tools/testing/selftests/bpf/prog_tests/bpf_iter.c`、`bpf_token.c`、`bpffs_refcnt.c`。
