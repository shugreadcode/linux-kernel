# Linux 内核源码阅读文档

> 内核版本:v7.3.9(以根目录 `Makefile` 中的 `VERSION`/`PATCHLEVEL`/`SUBLEVEL` 为准)

本目录是 Linux 内核源码阅读笔记:只产出文档,不修改内核源码;所有结论以当前源码树为准。

## 通用主题

通用主题文档(跨架构的机制)按子系统分目录存放,目录内按 `NN-topic.md` 命名;序号为最初的全局编号,保留不变以便交叉引用。

| 目录 | 主题 | 文档数 |
| ---- | ---- | ------ |
| [`boot/`](./boot/) | 启动 | 2 |
| [`build/`](./build/) | 构建系统 | 2 |
| [`process/`](./process/) | 进程 | 8 |
| [`interrupt/`](./interrupt/) | 中断 | 2 |
| [`syscall/`](./syscall/) | 系统调用与用户态/内核态 | 2 |
| [`memory/`](./memory/) | 内存管理 | 19 |
| [`vfs/`](./vfs/) | 虚拟文件系统(VFS) | 7 |
| [`sync/`](./sync/) | 并发同步(锁、RCU、工作队列、等待队列、完成量/信号量、读写锁、seqlock、futex、原子与内存屏障、per-CPU 同步、ww_mutex、membarrier) | 12 |
| [`driver/`](./driver/) | 设备驱动(设备模型、探测、sysfs、platform、设备树、ACPI、电源管理、字符设备) | 9 |

### 启动(`boot/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 00 | [boot/00-boot.md](./boot/00-boot.md) | 内核启动协议(bootloader/固件与内核的接口契约,跨架构对照) | `arch/x86/boot/header.S`、`arch/arm64/kernel/head.S`、`arch/arm/boot/compressed/head.S`、`arch/riscv/kernel/head.S`、`drivers/firmware/efi/libstub/` |
| 03 | [boot/03-init.md](./boot/03-init.md) | 内核初始化:`start_kernel` → `rest_init` → initcall → 用户态 init | `init/main.c`、`init/do_mounts.c`、`init/initramfs.c`、`fs/exec.c`、`fs/binfmt_elf.c` |

### 构建系统(`build/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 01 | [build/01-build.md](./build/01-build.md) | 内核构建系统(Kconfig + Kbuild,递归 make 与增量编译) | `Makefile`、`Kbuild`、`scripts/Makefile.build`、`scripts/Kbuild.include`、`scripts/kconfig/` |
| 02 | [build/02-make-targets.md](./build/02-make-targets.md) | make 目标清单与定义位置(配置/构建/模块/安装/打包/架构镜像) | `Makefile`、`scripts/kconfig/Makefile`、`scripts/Makefile.package`、`arch/*/Makefile` |

### 进程(`process/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 04 | [process/04-process.md](./process/04-process.md) | 进程管理与生命周期(task_struct、fork/clone、exit、zombie 回收) | `include/linux/sched.h`、`kernel/fork.c`、`kernel/exit.c`、`init/init_task.c` |
| 05 | [process/05-sched.md](./process/05-sched.md) | 进程调度器(sched_class 分层、EEVDF、pick_next_task、context_switch) | `kernel/sched/core.c`、`kernel/sched/fair.c`、`kernel/sched/sched.h`、`include/asm-generic/vmlinux.lds.h` |
| 06 | [process/06-task-struct.md](./process/06-task-struct.md) | task_struct 结构体(布局、字段分区、锁归属、生命周期) | `include/linux/sched.h`、`kernel/fork.c`、`arch/x86/include/asm/processor.h`、`include/linux/compiler_types.h` |
| 58 | [process/58-signal.md](./process/58-signal.md) | 信号(两套 pending 队列、`__send_signal_locked`/`complete_signal`、`get_signal` 投递与 job control、系统调用重启、`do_group_exit`) | `kernel/signal.c`、`include/linux/sched/signal.h`、`include/linux/signal_types.h`、`include/linux/sched/jobctl.h`、`kernel/exit.c`、`arch/x86/kernel/signal.c` |
| 59 | [process/59-namespace.md](./process/59-namespace.md) | 命名空间(`nsproxy`、八种 ns、`copy_namespaces`/`create_new_namespaces`、`unshare`/`setns` 两段式、PID ns 的延迟生效、user ns 映射) | `kernel/nsproxy.c`、`include/linux/nsproxy.h`、`include/linux/ns/ns_common_types.h`、`kernel/pid_namespace.c`、`kernel/user_namespace.c`、`fs/proc/namespaces.c`、`fs/nsfs.c` |
| 60 | [process/60-ptrace.md](./process/60-ptrace.md) | ptrace(attach 与 `__ptrace_may_access`、`PT_SEIZED`、`ptrace_stop` 四种停止、`ptrace_event` 与 fork 继承、`ptrace_request` 分发、seccomp 接缝) | `kernel/ptrace.c`、`include/linux/ptrace.h`、`kernel/signal.c`、`kernel/fork.c`、`kernel/seccomp.c`、`arch/x86/kernel/ptrace.c` |
| 61 | [process/61-cred.md](./process/61-cred.md) | 凭证与权限(`struct cred` 与 COW、五个 capability 集、`copy_creds`/`prepare_creds`/`commit_creds`、setuid 族规则、`cap_capable_helper` 的 ns 遍历、exec 凭据公式) | `include/linux/cred.h`、`kernel/cred.c`、`kernel/sys.c`、`kernel/capability.c`、`security/commoncap.c`、`fs/exec.c` |
| 62 | [process/62-kthread.md](./process/62-kthread.md) | 内核线程(`kthread_create`/`kthreadd` 三方握手、`kthread_stop`/`kthread_park` 与 `TASK_PARKED`、绑定与亲和、`kthread_use_mm`、smpboot per-CPU 线程、kthread_worker) | `kernel/kthread.c`、`include/linux/kthread.h`、`kernel/smpboot.c`、`include/linux/smpboot.h`、`init/main.c`、`kernel/workqueue.c` |

### 中断(`interrupt/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 07 | [interrupt/07-irq.md](./interrupt/07-irq.md) | 硬中断子系统(irq_desc/irq_chip/irqaction/irq_domain、流控与线程化) | `kernel/irq/handle.c`、`kernel/irq/chip.c`、`kernel/irq/manage.c`、`include/linux/irqdesc.h` |
| 08 | [interrupt/08-softirq.md](./interrupt/08-softirq.md) | 软中断(softirq 向量、pending 位图、ksoftirqd、tasklet、四种下半部选型) | `kernel/softirq.c`、`include/linux/interrupt.h`、`arch/x86/include/asm/hardirq.h` |

### 系统调用与用户态/内核态(`syscall/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 09 | [syscall/09-user-kernel.md](./syscall/09-user-kernel.md) | 用户态与内核态(特权级、地址空间隔离、系统调用入口/出口、uaccess) | `arch/x86/entry/entry_64.S`、`arch/x86/entry/syscall_64.c`、`include/linux/entry-common.h`、`include/linux/uaccess.h` |
| 10 | [syscall/10-syscall.md](./syscall/10-syscall.md) | 系统调用(编号表、SYSCALL_DEFINEx 三层展开、pt_regs 参数编组、重启语义) | `include/linux/syscalls.h`、`arch/x86/include/asm/syscall_wrapper.h`、`arch/x86/entry/syscalls/syscall_64.tbl`、`arch/x86/entry/syscall_64.c` |

### 内存管理(`memory/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 11 | [memory/11-mm-page-table.md](./memory/11-mm-page-table.md) | 页表(五级命名与折叠、PTE 位域、分配/缺页填充/拆除/fork 复制、TLB 刷新) | `include/linux/pgtable.h`、`mm/memory.c`、`mm/pgtable-generic.c`、`mm/mmu_gather.c`、`arch/x86/include/asm/pgtable_types.h`、`arch/x86/mm/fault.c` |
| 12 | [memory/12-mm-buddy.md](./memory/12-mm-buddy.md) | 伙伴系统(free_area×migratetype、PCP、水位线、expand/合并、fallback、慢路径回收压缩、初始化) | `mm/page_alloc.c`、`mm/page_alloc.h`、`include/linux/mmzone.h`、`include/linux/pageblock-flags.h`、`mm/mm_init.c`、`mm/page_isolation.c`、`mm/page_reporting.c` |
| 13 | [memory/13-mm-slub.md](./memory/13-mm-slub.md) | SLUB 对象分配器(sheaf/barn 两级缓存、freelist_counters、分配/释放快慢路径、slab 创建、kmalloc 缓存族) | `mm/slub.c`、`mm/slab.h`、`mm/slab_common.c`、`include/linux/slab.h` |
| 14 | [memory/14-mm-virtual-memory.md](./memory/14-mm-virtual-memory.md) | 虚拟内存(mm_struct/VMA、maple tree、per-VMA 锁、mmap/munmap/mprotect/mremap/madvise、fork/exit) | `mm/mmap.c`、`mm/vma.c`、`mm/vma_init.c`、`mm/mmap_lock.c`、`include/linux/mm_types.h`、`include/linux/mm.h`、`kernel/fork.c`、`fs/proc/task_mmu.c` |
| 34 | [memory/34-mm-page-fault.md](./memory/34-mm-page-fault.md) | 缺页异常(CPU 异常入口、`handle_pte_fault` 分发、匿名/文件/swap/COW/NUMA/uffd、错误路径) | `arch/x86/mm/fault.c`、`mm/memory.c`、`mm/huge_memory.c`、`mm/swap_state.c`、`mm/userfaultfd.c` |
| 35 | [memory/35-mm-page-cache.md](./memory/35-mm-page-cache.md) | 页缓存与回写(`address_space`/folio、filemap 查找/加入、预读、脏页标记、balance_dirty_pages、truncate) | `mm/filemap.c`、`mm/readahead.c`、`mm/page-writeback.c`、`mm/truncate.c` |
| 36 | [memory/36-mm-rmap.md](./memory/36-mm-rmap.md) | 反向映射(anon_vma/chain、`address_space->i_mmap`、`try_to_unmap`、`page_vma_mapped_walk`、fork/rmap 生命周期) | `mm/rmap.c`、`mm/page_vma_mapped.c`、`include/linux/rmap.h` |
| 37 | [memory/37-mm-reclaim.md](./memory/37-mm-reclaim.md) | LRU 与页面回收(lruvec/LRU 链表、kswapd、direct reclaim、`shrink_folio_list`、MGLRU、shrinker、workingset) | `mm/vmscan.c`、`mm/folio.c`、`mm/workingset.c`、`mm/shrinker.c`、`mm/list_lru.c` |
| 38 | [memory/38-mm-swap.md](./memory/38-mm-swap.md) | 交换与 swap cache(`swp_entry_t`、swap 设备/slot、换出/换入、swap cache、zswap) | `mm/swapfile.c`、`mm/swap_state.c`、`mm/page_io.c`、`mm/zswap.c` |
| 39 | [memory/39-mm-oom.md](./memory/39-mm-oom.md) | OOM killer(入口、`oom_badness` 选点、`oom_kill_process`、oom_reaper、memcg OOM) | `mm/oom_kill.c`、`mm/page_alloc.c`、`mm/memcontrol.c` |
| 40 | [memory/40-mm-memcg.md](./memory/40-mm-memcg.md) | 内存 cgroup(page_counter 四档限制、计费/库存、按 cgroup 回收、memcg OOM、memory.stat、v1 兼容) | `mm/memcontrol.c`、`mm/memcontrol-v1.c`、`mm/page_counter.c`、`mm/vmscan.c` |
| 41 | [memory/41-mm-thp.md](./memory/41-mm-thp.md) | 透明大页(THP 分配、PMD 映射、`__split_huge_pmd`、folio 拆分、khugepaged 塌缩、sysfs) | `mm/huge_memory.c`、`mm/khugepaged.c`、`include/linux/huge_mm.h` |
| 42 | [memory/42-mm-vmalloc.md](./memory/42-mm-vmalloc.md) | vmalloc 与内核虚拟地址空间(vmap_area、vmalloc/vmap/vunmap、ioremap、memremap、execmem) | `mm/vmalloc.c`、`arch/x86/mm/ioremap.c`、`kernel/iomem.c`、`mm/execmem.c` |
| 43 | [memory/43-mm-percpu.md](./memory/43-mm-percpu.md) | percpu 分配器(chunk/unit、embed/page first chunk、pcpu_alloc/free、balance、`per_cpu_ptr`) | `mm/percpu.c`、`mm/percpu-vm.c`、`include/linux/percpu.h` |
| 44 | [memory/44-mm-numa.md](./memory/44-mm-numa.md) | NUMA 与内存策略(mempolicy 模式、`get_vma_policy`、mbind、NUMA balancing、memory tiers) | `mm/mempolicy.c`、`mm/memory-tiers.c`、`kernel/sched/fair.c`、`include/linux/mempolicy.h` |
| 45 | [memory/45-mm-migration.md](./memory/45-mm-migration.md) | 页面迁移与压缩(migrate_pages、migration entry、compact_zone、CMA、热插拔迁移) | `mm/migrate.c`、`mm/compaction.c`、`mm/cma.c`、`mm/page_isolation.c` |
| 46 | [memory/46-mm-memory-hotplug.md](./memory/46-mm-memory-hotplug.md) | 内存热插拔(add_memory、online/offline、memory_block sysfs、页隔离、altmap/memmap_on_memory) | `mm/memory_hotplug.c`、`mm/page_isolation.c`、`drivers/base/memory.c` |
| 47 | [memory/47-mm-early-memory.md](./memory/47-mm-early-memory.md) | 早期内存管理(memblock 内存图/分配、sparsemem/mem_section、vmemmap、zone/pgdat 初始化、交给伙伴系统) | `mm/memblock.c`、`mm/sparse.c`、`mm/sparse-vmemmap.c`、`mm/mm_init.c`、`arch/x86/kernel/e820.c` |
| 48 | [memory/48-mm-gup.md](./memory/48-mm-gup.md) | GUP(快路径 gup_fast、慢路径 `__get_user_pages`、FOLL_*、pin/get 语义、refcount) | `mm/gup.c`、`include/linux/mm.h`、`include/linux/page_ref.h` |

### 虚拟文件系统(VFS)(`vfs/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 15 | [vfs/15-vfs-inode.md](./vfs/15-vfs-inode.md) | VFS inode(struct inode、i_state 访问器、inode 哈希/LRU、iget_locked/iput 生命周期、脏化与回写、时间戳) | `fs/inode.c`、`fs/fs-writeback.c`、`include/linux/fs.h`、`include/linux/fs/super_types.h`、`fs/super.c`、`fs/attr.c`、`fs/stat.c` |
| 16 | [vfs/16-vfs-dentry.md](./vfs/16-vfs-dentry.md) | VFS dentry(struct dentry、d_flags、dcache 哈希/树/LRU、RCU 查找、d_alloc_parallel 并行查找、d_splice_alias、dput/dentry_kill、d_move) | `fs/dcache.c`、`include/linux/dcache.h`、`fs/namei.c`、`fs/super.c` |
| 17 | [vfs/17-vfs-file.md](./vfs/17-vfs-file.md) | VFS file(struct file、f_mode、file_operations、files_struct/fdtable、fdget 借用与克隆、file_ref、open/close/do_dentry_open、__fput) | `fs/file_table.c`、`fs/file.c`、`fs/open.c`、`fs/namei.c`、`include/linux/fs.h`、`include/linux/fdtable.h`、`include/linux/file.h`、`include/linux/file_ref.h` |
| 18 | [vfs/18-vfs-read-write.md](./vfs/18-vfs-read-write.md) | VFS 文件读写(read/write/preadv 系统调用、kiocb/iov_iter、generic_file_read_iter/filemap_read、readahead、generic_perform_write/write_begin/write_end、脏页回写、O_DIRECT、ext4 实例) | `fs/read_write.c`、`mm/filemap.c`、`mm/readahead.c`、`mm/page-writeback.c`、`include/linux/fs.h`、`include/linux/uio.h`、`lib/iov_iter.c`、`fs/ext4/file.c`、`fs/ext4/inode.c` |
| 31 | [vfs/31-vfs-superblock.md](./vfs/31-vfs-superblock.md) | VFS super_block(struct super_block 字段与 s_active/s_passive 双引用计数、SB_BORN/DYING/DEAD 生命周期、file_system_type 注册、fs_context、sget_fc 查找或新建、get_tree_bdev/nodev/single/keyed、vfs_get_tree、deactivate_super/kill_sb/generic_shutdown_super、remount/sync/freeze) | `fs/super.c`、`fs/filesystems.c`、`fs/fs_context.c`、`fs/sync.c`、`include/linux/fs/super_types.h`、`include/linux/fs.h`、`include/linux/fs_context.h` |
| 32 | [vfs/32-vfs-namei.md](./vfs/32-vfs-namei.md) | VFS 路径查找(getname、nameidata、path_init、link_path_walk/walk_component、lookup_fast/lookup_slow、RCU-walk 与 ref-walk 切换、跨越挂载点与 `..`、符号链接与魔法链接、inode_permission/ACL、path_lookupat/filename_lookup、open 最后一步 open_last_lookups/lookup_open/do_open、start_dirop/start_creating) | `fs/namei.c`、`fs/dcache.c`、`fs/namespace.c`、`fs/open.c`、`fs/internal.h`、`include/linux/namei.h`、`include/linux/dcache.h`、`include/linux/fs.h` |
| 33 | [vfs/33-vfs-mount.md](./vfs/33-vfs-mount.md) | VFS 挂载树与挂载命名空间(vfsmount/mount/mnt_namespace/mountpoint、mount_lock 与 namespace_sem、mount(2) 全链路 path_mount/do_new_mount/fc_mount/do_add_mount/attach_recursive_mnt、bind/move/传播类型/remount、umount(2) 与 umount_tree/mntput/cleanup_mnt、mnt_want_write 与 WRITE_HOLD、fsopen/fsmount/move_mount/open_tree 新 API、匿名命名空间、copy_mnt_ns/pivot_root) | `fs/namespace.c`、`fs/mount.h`、`fs/pnode.c`、`fs/super.c`、`fs/fs_context.c`、`include/linux/mount.h`、`include/linux/ns_common.h`、`include/linux/fs_pin.h` |

### 并发同步(`sync/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 19 | [sync/19-lock.md](./sync/19-lock.md) | 锁机制(qspinlock/MCS 排队、spinlock 的 irqsave/bh/irq 变体、mutex 快慢路径与 handoff、rtmutex 优先级继承、lockdep 死锁检测、PREEMPT_RT 差异) | `kernel/locking/qspinlock.c`、`kernel/locking/mutex.c`、`kernel/locking/rtmutex.c`、`kernel/locking/lockdep.c`、`include/linux/spinlock_types.h`、`include/linux/mutex_types.h`、`include/linux/lockdep_types.h` |
| 20 | [sync/20-rcu.md](./sync/20-rcu.md) | RCU(读侧临界区、`rcu_assign_pointer`/`rcu_dereference`、`rcu_segcblist` 四段回调、`rcu_node` 组合树与 QS 上报、GP kthread 状态机、加速宽限期、SRCU) | `kernel/rcu/tree.c`、`kernel/rcu/tree_plugin.h`、`kernel/rcu/rcu_segcblist.c`、`kernel/rcu/srcutree.c`、`include/linux/rcupdate.h`、`include/linux/rcu_segcblist.h`、`include/linux/rcu_node_tree.h` |
| 21 | [sync/21-workqueue.md](./sync/21-workqueue.md) | 工作队列(cmwq、`work_struct->data` 位域、`worker_pool`/`pool_workqueue`/`worker`、max_active 与 inactive_works、flush 颜色机制、cancel_work_sync、rescuer、BH 队列) | `kernel/workqueue.c`、`include/linux/workqueue.h`、`include/linux/workqueue_types.h`、`kernel/workqueue_internal.h` |
| 49 | [sync/49-wait-queue.md](./sync/49-wait-queue.md) | 等待队列与唤醒(`wait_queue_head`/`swait`/`wait_bit` 三套队列、`wait_queue_entry` 与 `WQ_FLAG_*`、`wait_event` 宏族、exclusive/priority 唤醒、`wake_q` 延迟唤醒、`wait_on_bit`/`wait_var_event`) | `include/linux/wait.h`、`include/linux/swait.h`、`include/linux/wait_bit.h`、`include/linux/sched/wake_q.h`、`kernel/sched/wait.c`、`kernel/sched/swait.c`、`kernel/sched/wait_bit.c` |
| 50 | [sync/50-completion-semaphore.md](./sync/50-completion-semaphore.md) | 完成量与信号量(`struct completion` 与 `swait`、`complete`/`complete_all`、`wait_for_completion` 族与 `try_wait_for_completion`;`struct semaphore`、`down` 族、`up` 的 FIFO 交接、中断上下文规则、与 mutex 的选型) | `include/linux/completion.h`、`kernel/sched/completion.c`、`include/linux/semaphore.h`、`kernel/locking/semaphore.c` |
| 51 | [sync/51-rwlock-rwsem.md](./sync/51-rwlock-rwsem.md) | 读写锁与读写信号量(qrwlock 的 `cnts` 编码与读写快慢路径、`rw_semaphore` 的 count 位域/owner/乐观自旋/handoff/读者批量唤醒、`downgrade_write`、percpu_rw_semaphore 的 `rcu_sync` + `block` 排空、RT 的 rwbase_rt) | `include/asm-generic/qrwlock.h`、`kernel/locking/qrwlock.c`、`include/linux/rwsem.h`、`kernel/locking/rwsem.c`、`include/linux/percpu-rwsem.h`、`kernel/locking/percpu-rwsem.c` |
| 52 | [sync/52-seqlock.md](./sync/52-seqlock.md) | 序列锁(`seqcount_t`/`seqlock_t`/`seqcount_latch_t`、奇偶序列号与 `smp_rmb`/`smp_wmb` 配对、带关联锁的 `seqcount_LOCKNAME_t`、PREEMPT_RT 读者让路、latch 双副本切换) | `include/linux/seqlock.h`、`include/linux/seqlock_types.h` |
| 53 | [sync/53-futex.md](./sync/53-futex.md) | futex(futex word、`union futex_key` 与 GUP、全局/per-mm 私有哈希表、`FUTEX_WAIT`/`WAKE` 的锁序、requeue、PI futex 与 rtmutex、robust list、`FUTEX_ROBUST_UNLOCK`、futex2 系统调用) | `kernel/futex/core.c`、`kernel/futex/waitwake.c`、`kernel/futex/requeue.c`、`kernel/futex/pi.c`、`kernel/futex/syscalls.c`、`include/linux/futex.h`、`include/uapi/linux/futex.h` |
| 54 | [sync/54-atomic-barrier.md](./sync/54-atomic-barrier.md) | 原子操作、引用计数与内存屏障(`atomic_t` 族与 x86 `lock` 前缀、四种 ordering 变体、`smp_mb`/acquire-release/控制依赖、`refcount_t` 饱和语义、kref、percpu_ref 的 percpu→atomic 切换) | `include/linux/atomic.h`、`arch/x86/include/asm/atomic.h`、`arch/x86/include/asm/cmpxchg.h`、`include/asm-generic/barrier.h`、`include/linux/refcount.h`、`include/linux/percpu-refcount.h`、`lib/percpu-refcount.c` |
| 55 | [sync/55-percpu-sync.md](./sync/55-percpu-sync.md) | per-CPU 同步:local_lock 与 percpu-refcount(非 RT 的 `preempt_disable` 实现、RT 的 per-CPU spinlock、`local_trylock` 的 NMI 安全、`preempt_count` 位域、`percpu_ref` 的 percpu→atomic→dead 状态机与 RCU 汇总) | `include/linux/local_lock.h`、`include/linux/local_lock_internal.h`、`include/linux/preempt.h`、`include/linux/percpu-refcount.h`、`lib/percpu-refcount.c` |
| 56 | [sync/56-ww-mutex.md](./sync/56-ww-mutex.md) | ww_mutex 事务锁(`ww_class`/`ww_acquire_ctx`/`ww_mutex`、stamp 排序、Wait-Die 与 Wound-Wait、`__ww_mutex_add_waiter`/`check_kill`/`wound`、快路径竞争、RT 的 rtmutex 变体、dma-resv 使用) | `include/linux/ww_mutex.h`、`kernel/locking/ww_mutex.h`、`kernel/locking/mutex.c`、`kernel/locking/ww_rt_mutex.c`、`include/linux/dma-resv.h` |
| 57 | [sync/57-membarrier.md](./sync/57-membarrier.md) | membarrier 跨线程内存屏障(`membarrier(2)` 命令、`mm->membarrier_state`/`rq->membarrier_state`、注册与 runqueue 同步、`GLOBAL` 的 `synchronize_rcu`、expedited IPI、SYNC_CORE/RSEQ、内存序场景) | `include/uapi/linux/membarrier.h`、`include/linux/sched/mm.h`、`kernel/sched/membarrier.c`、`kernel/sched/sched.h` |

### 设备驱动(`driver/`)

| 序号 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| 22 | [driver/22-driver-overview.md](./driver/22-driver-overview.md) | 设备驱动整体架构(分层结构、总线-设备-驱动-类四元模型、从设备树到 `/dev` 的完整链路、子模块地图、初始化顺序) | `drivers/base/`、`lib/kobject.c`、`fs/sysfs/`、`fs/char_dev.c`、`drivers/of/`、`drivers/acpi/`、`drivers/base/power/` |
| 23 | [driver/23-driver-model.md](./driver/23-driver-model.md) | 设备模型核心(`device`/`device_driver`/`bus_type`/`class`、`subsys_private`/`device_private`、kobject/kset/klist 底座、注册/注销/引用计数、`device_link` 与 fw_devlink) | `drivers/base/core.c`、`drivers/base/bus.c`、`drivers/base/driver.c`、`drivers/base/class.c`、`drivers/base/init.c`、`drivers/base/base.h`、`include/linux/device.h`、`include/linux/device/*.h`、`include/linux/kobject.h`、`lib/kobject.c` |
| 24 | [driver/24-driver-bind.md](./driver/24-driver-bind.md) | 设备绑定与探测(设备侧/驱动侧两条入口、`really_probe()` 十二步、deferred probe 双链表与超时、async probe 两趟扫描、bind/unbind、devres 托管资源与资源组) | `drivers/base/dd.c`、`drivers/base/bus.c`、`drivers/base/devres.c`、`include/linux/device/driver.h`、`include/linux/device/devres.h` |
| 25 | [driver/25-sysfs.md](./driver/25-sysfs.md) | kobject 与 sysfs(kobject→sysfs→kernfs 三层、`attribute`/`attribute_group`/`sysfs_ops`/`DEVICE_ATTR`、读写路径与 `sysfs_emit()`、符号链接、uevent 组装与 netlink/uevent_helper、MODALIAS 与模块自动加载) | `lib/kobject.c`、`lib/kobject_uevent.c`、`fs/sysfs/`、`fs/kernfs/`、`include/linux/kobject.h`、`include/linux/sysfs.h`、`drivers/base/core.c` |
| 26 | [driver/26-platform.md](./driver/26-platform.md) | platform 总线(`platform_device`/`platform_driver`、`struct resource` 与全局资源树、三种创建方式、五级 `platform_match()`、`platform_probe()` 包装、`platform_get_irq()` 的 DT/ACPI 回退、DMA 配置) | `drivers/base/platform.c`、`include/linux/platform_device.h`、`include/linux/ioport.h`、`kernel/resource.c`、`drivers/of/platform.c`、`drivers/acpi/acpi_platform.c` |
| 27 | [driver/27-devicetree.md](./driver/27-devicetree.md) | 设备树(FDT 布局与两遍展开、`device_node`/`property`/`of_device_id`、`of_property_read_*`/phandle API、`of_platform_populate()` 递归创建设备、`of_irq_get()` 与延迟探测、sysfs 镜像、overlay/changeset) | `drivers/of/fdt.c`、`drivers/of/base.c`、`drivers/of/property.c`、`drivers/of/platform.c`、`drivers/of/device.c`、`drivers/of/irq.c`、`drivers/of/address.c`、`include/linux/of.h`、`include/linux/device-id/of.h` |
| 28 | [driver/28-acpi-enumeration.md](./driver/28-acpi-enumeration.md) | ACPI 枚举(表加载与 ACPICA、`acpi_bus_scan()` 两遍遍历、`acpi_device`/`_HID`/`_CID`/`_CLS`、scan handler 与普通设备分流、`acpi_create_platform_device()`、`acpi_bind_one()` 互链、`acpi_match_table` 与 `PRP0001` 兼容、热插拔通知) | `drivers/acpi/scan.c`、`drivers/acpi/bus.c`、`drivers/acpi/glue.c`、`drivers/acpi/acpi_platform.c`、`drivers/acpi/resource.c`、`drivers/acpi/property.c`、`include/acpi/acpi_bus.h`、`include/linux/acpi.h`、`include/linux/device-id/acpi.h` |
| 29 | [driver/29-driver-pm.md](./driver/29-driver-pm.md) | 设备电源管理(`dev_pm_ops`/`dev_pm_info`、系统睡眠四阶段与回调优先级、direct_complete、运行时 PM 计数器与状态机、`pm_runtime_get/put` 族、autosuspend、唤醒源与 `wakeup_count`、PM QoS、`/sys/.../power/`) | `drivers/base/power/main.c`、`drivers/base/power/runtime.c`、`drivers/base/power/wakeup.c`、`drivers/base/power/qos.c`、`drivers/base/power/sysfs.c`、`drivers/base/power/generic_ops.c`、`include/linux/pm.h`、`include/linux/pm_runtime.h`、`include/linux/pm_wakeup.h`、`kernel/power/suspend.c` |
| 30 | [driver/30-chardev.md](./driver/30-chardev.md) | 字符设备与设备号(`dev_t` 编码、设备号区间注册与重叠检查、`struct cdev`/`kobj_map`、`chrdev_open()` 分派、`request_module` 兜底、devtmpfs 自动创建节点、`/proc/devices`、`/sys/dev/char/`) | `fs/char_dev.c`、`drivers/base/map.c`、`drivers/base/devtmpfs.c`、`fs/inode.c`、`include/linux/cdev.h`、`include/linux/kdev_t.h`、`include/linux/fs.h` |

## 架构相关

架构文档放在 `docs/arch/<arch>/` 下,子目录名与源码树 `arch/` 下的目录名保持一致。完整索引见 [arch/README.md](./arch/README.md)。

| 架构 | 文档 | 主题 | 关键源码 |
| ---- | ---- | ---- | -------- |
| x86 | [arch/x86/00-boot.md](./arch/x86/00-boot.md) | x86 启动流程 | `arch/x86/boot/header.S`、`arch/x86/boot/compressed/head_64.S`、`arch/x86/kernel/head_64.S`、`arch/x86/kernel/setup.c` |
| arm64 | [arch/arm64/00-boot.md](./arch/arm64/00-boot.md) | arm64 启动流程 | `arch/arm64/kernel/head.S`、`arch/arm64/kernel/pi/map_kernel.c`、`arch/arm64/kernel/setup.c`、`arch/arm64/mm/mmu.c` |
| arm | [arch/arm/00-boot.md](./arch/arm/00-boot.md) | 32 位 ARM 启动流程 | `arch/arm/boot/compressed/head.S`、`arch/arm/kernel/head.S`、`arch/arm/kernel/head-common.S`、`arch/arm/mm/mmu.c` |
| riscv | [arch/riscv/00-boot.md](./arch/riscv/00-boot.md) | riscv 启动流程 | `arch/riscv/kernel/head.S`、`arch/riscv/mm/init.c`、`arch/riscv/kernel/setup.c`、`arch/riscv/kernel/smpboot.c` |
