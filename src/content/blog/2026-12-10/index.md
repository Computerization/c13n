---
title: "Linux 内存交换机制（swap、zram、zswap）的原理与调优"
author: "李睿远"
date: "Dec 10, 2026"
description: "Linux 内存交换：Swap、zram、zswap 原理对比与调优实践"
latex: true
pdf: true
---


在现代操作系统中，物理内存资源始终是有限的，应用程序对内存的需求却可能在任意时刻超过可用容量，这就必然引发内存不足的问题。Linux 内核通过交换机制将暂时不用的内存页面写到外部存储介质，从而释放物理内存给更紧急的进程，这种「以空间换时间」的策略构成了虚拟内存体系的核心。

交换在 Linux 内存管理中的定位十分关键，它既是物理内存的延伸，也是页面回收算法的重要出口。内核在物理内存紧张时，会通过页面帧回收算法（PFRA）选择合适的匿名页或文件页，把它们送入交换子系统。交换方案的演进形成了三条主流路径：传统基于磁盘的 Swap 分区或文件、驻留在内存并实时压缩的 zram、以及位于真实 Swap 前端的压缩缓存层 zswap。

本文将沿着「原理剖析—方案对比—参数调优—实战验证」的路径，系统梳理这三种交换机制在实现细节、性能特征和适用场景上的差异，帮助读者在不同硬件和负载条件下做出合理选择。

## 传统 Swap 分区/文件的原理

### Swap 的位置与格式

传统 Swap 可以是独立磁盘分区，也可以是普通文件。分区方式通过 `mkswap /dev/sdXn` 将设备格式化为交换格式，文件方式则先用 `fallocate` 或 `dd` 创建固定大小文件，再执行同样的 `mkswap`。内核在 `swapon` 系统调用时，会解析分区或文件头部的签名，注册对应的 `struct swap_info_struct`，并建立从逻辑扇区到物理位置的映射关系。

### 内核 Swap 子系统架构

内核用 `struct swap_info_struct` 描述每个激活的交换区，其中的 `swap_map` 数组记录每个交换槽的使用状态：0 表示空闲、1 表示独占、大于 1 表示共享引用。`swap_extent` 则把不连续的物理块组织成链表，供后续读写时定位扇区。交换缓存（swap cache）是已换出但仍被进程映射的页面缓存，当页面被再次访问时，可直接从缓存命中而无需真正读盘。

### 页面换入换出流程

当空闲内存低于 `zone watermark` 时，kswapd 守护线程或直接回收路径（direct reclaim）会扫描 LRU 链表，选中匿名页后调用 `try_to_unmap` 解除页表映射，再把页面内容写入 Swap 槽位。换入路径则由缺页异常触发，内核通过 `do_swap_page` 读取对应槽位数据，重建页表并插入活动 LRU。

### 优缺点

传统 Swap 的最大优点是实现简单、兼容所有块设备；缺点在于磁盘 I/O 延迟高、随机小块写入易导致碎片，且在 SSD 上可能造成额外磨损。

## zram：基于内存的压缩交换

### 设计思想

zram 将 Swap 设备放在物理内存里，写入时实时压缩，读取时解压，彻底消除磁盘 I/O。它的设计目标是在嵌入式或低内存笔记本上，用少量 CPU 换取数倍的「逻辑内存」。

### 实现细节

zram 驱动位于 `drivers/block/zram`，创建设备时会分配一个 `struct zram` 对象，内部维护 `zram_table_entry` 数组记录每个页的压缩后句柄（handle）和长度。压缩算法可通过模块参数 `comp_algorithm` 指定，当前主流包括 lzo、lz4 和 zstd。内存池由后端分配器 `zs_malloc` 管理，压缩后的数据以「句柄 + 偏移」形式存放在物理页中。

### 工作流程

当匿名页被选中换出时，zram 首先申请一个物理页，把原始内容压缩后写入该页，并把 handle 填入 `zram_table_entry`。换入时，内核根据 handle 找到压缩数据，解压到新物理页，最后建立页表映射。整个过程零磁盘 I/O，但会消耗 CPU 周期。

### 优缺点与适用场景

zram 的优势是延迟极低、零外部 I/O；缺点是占用物理内存（典型压缩比 2:1~3:1），且高并发场景下 CPU 成为瓶颈。它最适合嵌入式设备、笔记本低内存场景。

## zswap：内核级 Swap 缓存层

### 设计思想

zswap 位于真实 Swap 与内存之间，充当压缩缓存。匿名页首先尝试进入 zswap 池，若池满或页面老化，再回写到真实 Swap，从而兼顾低延迟与较大容量。

### 实现细节

zswap 通过 frontswap API 钩子 `store`、`load`、`invalidate` 介入交换流程。压缩后的页面由 zbud 或 z3fold 分配器管理，它们把多个压缩页打包进一个物理页，减少内部碎片。池大小上限由 `zswap.max_pool_percent` 控制，默认 20%。

### 工作流程

当 `frontswap_store` 被调用时，zswap 先压缩页面，若成功则存入 zbud 池；若压缩失败或池满，则直接写入真实 Swap。页面老化时，shrinker 回调会把最久未访问的压缩页解压后写回 Swap，并释放 zbud 槽位。

### 参数与控制

关键参数包括 `zswap.enabled`、`zswap.compressor` 和 `zswap.max_pool_percent`。通过 `debugfs` 可查看 `pool_limit_hit`、`stored_pages` 等统计，评估命中率与回写压力。

## 三种方案的对比

存储介质方面，传统 Swap 使用磁盘或 SSD，zram 和 zswap 都驻留在内存但前者完全不落盘、后者在池满后仍会落盘。延迟上，zram 最低，传统 Swap 最高，zswap 介于两者之间。CPU 开销正好相反：传统 Swap 最低，zram 最高，zswap 适中。内存利用率上，传统 Swap 100% 原样存储，zram 压缩后约为 30%，zswap 视负载动态浮动在 50% 左右。实现复杂度从低到高依次为传统 Swap、zram、zswap。典型场景分别为大内存服务器备份、嵌入式/低内存笔记本、云桌面/容器混部。

## 调优策略与最佳实践

### 传统 Swap

`vm.swappiness` 取值 0~200，数值越高越倾向换出匿名页；多块 Swap 可通过 `pri` 参数设置优先级，数值越大越优先使用。I/O 调度器建议在机械盘上保留 CFQ，在 SSD 上切换为 deadline 以降低延迟。

### zram

压缩算法选 lz4 可获得更高吞吐，选 zstd 可提升压缩率。大小规划一般为物理内存的 50%~100%，`num_devices` 可设为 CPU 核心数以提升并发。

### zswap

池大小上限建议 20%，压缩算法与 zram 类似，z3fold 比 zbud 更省内存但 CPU 稍高。与真实 Swap 共存时，zswap 会优先使用，池满后再落盘。

### 混合部署示例

笔记本可配置 zram 为主、Swap 文件为辅；云服务器可开 zswap 并挂载 SSD Swap；容器环境建议用 zram 并限制 cgroup memory，避免 OOM。

## 性能测试与监控

测试工具可用 `stress-ng --vm` 制造内存压力，`fio` 测量 Swap I/O 延迟，`perf record -e page-faults` 采样缺页开销。关键指标包括 `vmstat` 中的 `si/so` 速率、`zramctl --stats` 的压缩比，以及 `bcc` 工具追踪的单次换入换出延迟。可视化方案推荐 Prometheus + Grafana 监控 zswap 池使用率，`htop` 或 `smem` 实时查看 Swap 占用。

## 踩坑与排错指南

zram 若压缩失败可能导致 OOM，需确保内存充足且算法稳定。zswap 池实际占用可能超过 `max_pool_percent`，需通过 `shrinker` 回调及时回写。SSD 长期小块随机写会加速磨损，建议开启 TRIM 并预留超量分配空间。容器环境下 cgroup v2 对 Swap 的记账方式与 v1 不同，需检查 `memory.swap.max` 配置。排查命令包括 `dmesg | grep -i swap`、`cat /proc/vmstat | grep pswp` 以及 `grep Swap /proc/<pid>/status`。


没有一种交换方案能同时满足所有场景，必须根据硬件特性、延迟要求和 CPU 预算做出权衡。未来方向包括 CXL、HBM 等异构内存对交换层的影响，以及 Intel IAA、ARM SVE 等硬件压缩引擎在 zswap/zram 中的集成。读者可立即执行的三条命令是：`sudo swapon --show` 查看当前 Swap、`echo lz4 | sudo tee /sys/block/zram0/comp_algorithm` 切换算法、`cat /sys/kernel/debug/zswap/stats` 查看 zswap 统计。

## 附录

内核配置示例可在 `/etc/default/grub` 中添加 `zswap.enabled=1 zswap.compressor=lz4`，并在 `sysctl.d/` 下写入 `vm.swappiness=10`。各发行版默认策略差异明显：Ubuntu 22.04 默认启用 zswap 并使用 lz4，Fedora 38 使用 zram 且大小为内存 50%，Arch 默认不开启任何压缩交换，需手动配置。参考文献与内核源码路径索引可查阅 `Documentation/admin-guide/mm/zswap.rst`、`mm/zswap.c` 以及 `drivers/block/zram/zram_drv.c`。
