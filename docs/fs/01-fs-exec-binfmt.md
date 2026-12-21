# 01 exec 与可执行文件格式加载(binfmt)

> **对应源码**:`fs/exec.c`、`fs/binfmt_elf.c`、`fs/binfmt_script.c`、`fs/binfmt_misc.c`、`fs/binfmt_misc_bpf.c`、`fs/coredump.c`、`include/linux/binfmts.h`
> **内核版本**:v7.3.9

## 1. 概述

`execve(2)`/`execveat(2)` 要解决的问题是:把磁盘上的一个可执行文件变成一个新进程的地址空间与执行起点。内核把"如何识别并加载某种格式"抽象为 `struct linux_binfmt`:每种格式注册一个 `load_binary` 回调,`execve` 依次尝试,直到某个处理器认领该文件或返回 `-ENOEXEC`。ELF 是主力格式(`binfmt_elf.c`),脚本靠 `#!`(`binfmt_script.c`),此外还有 `binfmt_misc`(运行时可配置的解释器规则)、`binfmt_flat`、`binfmt_elf_fdpic` 以及 BPF 支持的 `binfmt_misc_bpf`。`fs/coredump.c` 则在进程异常终止时把核心镜像写入管道或文件。

## 2. 关键数据结构

| 结构体 | 定义位置 | 作用 |
| ------ | -------- | ---- |
| `struct linux_binprm` | `include/linux/binfmts.h:28` | 一次 exec 的全部中间状态:`file`、`interpreter`/`loader`、`mm`、`cred`、`argc/argv/envp`、`buf` 中的文件头、`point_of_no_return` |
| `struct linux_binfmt` | `include/linux/binfmts.h:126` | 格式处理器:`load_binary`、`load_shlib`、`core_dump` 回调,挂入全局 `formats` 链表 |
| `struct elfhdr` / `struct elf_phdr` | `include/linux/elf.h`(由 `binfmt_elf.c` 使用) | ELF 头与程序头 |
| `struct coredump_params` | `include/linux/coredump.h` | coredump 的上下文(文件、信号、寄存器、vma 列表) |

## 3. 核心流程

### 3.1 execve 主链路

```text
execve(2) / execveat(2)              fs/exec.c:2035 / :2045
  └─ do_execveat_common()            fs/exec.c:1900
       └─ bprm_execve()              fs/exec.c:1846
            ├─ prepare_bprm_creds()
            ├─ exec_binprm()         fs/exec.c:1797   (解释器递归,带深度限制)
            │    └─ search_binary_handler()  fs/exec.c:1763
            │         └─ fmt->load_binary(bprm)
            │              ├─ load_elf_binary()    fs/binfmt_elf.c:829
            │              ├─ load_script()        fs/binfmt_script.c:34
            │              └─ load_misc_binary()   fs/binfmt_misc.c:621
            │                   └─ begin_new_exec()        fs/exec.c:1136
            │                        ├─ bprm_creds_from_file()  计算 setuid/caps
            │                        ├─ de_thread()             杀掉同组线程
            │                        ├─ exec_mmap()             切换 mm
            │                        └─ setup_new_exec()         fs/exec.c:1384
            │                             finalize_exec()       fs/exec.c:1410
            └─ 返回用户态,从新入口开始执行
```

### 3.2 `search_binary_handler()` 的尝试顺序

`formats` 链表的顺序由注册顺序决定:`core_initcall` 注册的 ELF、script、misc 先于模块注册的格式。每个处理器的 `load_binary` 返回 `-ENOEXEC` 表示"不认识",`search_binary_handler()` 继续下一个;其他错误码直接失败。`bprm->point_of_no_return` 置位后(通常在 `begin_new_exec()` 内)任何错误都必须以 `SIGSEGV` 终止进程,不能返回原程序。

### 3.3 ELF 加载要点(`load_elf_binary`)

1. 校验 `e_ident` 魔数、`e_type`(只接受 `ET_EXEC`/`ET_DYN`)、`elf_check_arch()`,并 `can_mmap_file()`。
2. 扫描程序头:找 `PT_INTERP`(动态链接器,如 `/lib64/ld-linux-x86-64.so.2`),`load_elf_interp()`(`fs/binfmt_elf.c:642`)负责映射解释器。
3. `setup_arg_pages()`(`fs/binfmt_elf.c:1028`)建立用户栈并放置 argv/envp。
4. 对每个 `PT_LOAD` 调用 `elf_map()`(`fs/binfmt_elf.c:368`)建立 VMA;处理 `ET_DYN` 的 load_bias(PIE)。
5. `create_elf_tables()`(`fs/binfmt_elf.c:165`)写入 auxv、argv/envp 指针数组。
6. `START_THREAD()`(`fs/binfmt_elf.c:1376`)设置入口地址与新栈,返回用户态。

### 3.4 binfmt_misc 与 BPF 处理器

- `binfmt_misc` 通过 `/proc/sys/fs/binfmt_misc/register` 写入规则(`:name:type:offset:magic:mask:interpreter:flags`),`load_misc_binary()` 按魔数匹配后把解释器路径填入 `bprm->interpreter` 并重新进入 `search_binary_handler()`。
- `fs/binfmt_misc_bpf.c` 提供 BPF struct_ops 形式的处理器(`bm_bpf_struct_ops_init()` 在 `late_initcall` 注册),用 `:entry:B::::<handler-name>:` 规则激活,可把 BPF 程序作为可执行格式的判定/加载器(见该文件头部注释)。

### 3.5 coredump

`do_coredump()`(`fs/coredump.c:1087`)按 core_pattern 选择管道(交给 usermode helper,`call_usermodehelper_exec()`,`kernel/umh.c:399`)或文件,再按段调用 `dump_emit()`(`fs/coredump.c:1248`)/`dump_skip()`(`fs/coredump.c:1265`)。

## 4. 关键代码走读

### 4.1 `fs/exec.c:1763(search_binary_handler)`

```c
static int search_binary_handler(struct linux_binprm *bprm)
{
	struct linux_binfmt *fmt;
	int retval;

	retval = prepare_binprm(bprm);
	if (retval < 0)
		return retval;

	retval = security_bprm_check(bprm);
	if (retval)
		return retval;

	read_lock(&binfmt_lock);
	list_for_each_entry(fmt, &formats, lh) {
		if (!try_module_get(fmt->module))
			continue;
		read_unlock(&binfmt_lock);

		retval = fmt->load_binary(bprm);

		read_lock(&binfmt_lock);
		put_binfmt(fmt);
		if (bprm->point_of_no_return || (retval != -ENOEXEC)) {
			read_unlock(&binfmt_lock);
			return retval;
		}
	}
	read_unlock(&binfmt_lock);

	return -ENOEXEC;
}
```

要点:遍历期间释放读锁执行 `load_binary`(可能睡眠);`-ENOEXEC` 是唯一允许继续尝试的返回值;`point_of_no_return` 置位后立即返回,由上层 `bprm_execve()` 的 `out:` 分支用 `SIGSEGV` 终止进程。

### 4.2 `fs/binfmt_elf.c:829(load_elf_binary)` 开头

```c
static int load_elf_binary(struct linux_binprm *bprm)
{
	struct file *interpreter = NULL;
	unsigned long load_bias = 0, phdr_addr = 0;
	int first_pt_load = 1;
	/* ... */
	struct elfhdr *elf_ex = (struct elfhdr *)bprm->buf;
	struct mm_struct *mm;
	struct pt_regs *regs;

	retval = -ENOEXEC;
	/* First of all, some simple consistency checks */
	if (memcmp(elf_ex->e_ident, ELFMAG, SELFMAG) != 0)
		goto out;

	if (elf_ex->e_type != ET_EXEC && elf_ex->e_type != ET_DYN)
		goto out;
	if (!elf_check_arch(elf_ex))
		goto out;
	if (elf_check_fdpic(elf_ex))
		goto out;
	if (!can_mmap_file(bprm->file))
		goto out;

	elf_phdata = load_elf_phdrs(elf_ex, bprm->file);
	if (!elf_phdata)
		goto out;
	/* ... 扫描 PT_INTERP / PT_LOAD ... */
}
```

要点:`bprm->buf` 中的前 256 字节是 `prepare_binprm()` 读入的文件头;`ET_DYN` 既可能是共享库也可能是 PIE 可执行文件,后面由 `load_bias` 决定映射基址。

## 5. 配置与开关

| Kconfig | 影响 |
| ------- | ---- |
| `CONFIG_BINFMT_ELF` | 编译 `binfmt_elf.c`(`core_initcall`) |
| `CONFIG_BINFMT_SCRIPT` | `#!` 脚本支持 |
| `CONFIG_BINFMT_MISC` | 运行时可配置规则(`/proc/sys/fs/binfmt_misc`) |
| `CONFIG_BINFMT_MISC_BPF` | BPF struct_ops 处理器 |
| `CONFIG_BINFMT_FLAT` / `CONFIG_BINFMT_ELF_FDPIC` | 无 MMU / fdpic 平台格式 |
| `CONFIG_COREDUMP` | `fs/coredump.c` |

`/proc/sys/fs/binfmt_misc/status`、`/proc/sys/fs/binfmt_misc/<entry>` 可在运行时启用/禁用 misc 规则。

## 6. 与其他模块的交互

- **凭证**:`begin_new_exec()` → `bprm_creds_from_file()` 计算 setuid/setgid 与 capability,见 [../process/61-cred.md](../process/61-cred.md)。
- **内存管理**:`exec_mmap()`、`setup_arg_pages()`、`elf_map()` 与 VMA/页表交互,见 [../memory/14-mm-virtual-memory.md](../memory/14-mm-virtual-memory.md)。
- **VFS**:文件读取经 `kernel_read_file()`/`read_mapping_page()`,见 [../vfs/18-vfs-read-write.md](../vfs/18-vfs-read-write.md)。
- **信号与退出**:exec 失败时的 `force_fatal_sig(SIGSEGV)`、coredump 与 [../process/58-signal.md](../process/58-signal.md)。

## 7. 参考资料

- `Documentation/filesystems/elf.rst`、`Documentation/admin-guide/binfmt-misc.rst`
- `fs/binfmt_misc_bpf.c` 文件头注释(BPF 处理器使用方式)
