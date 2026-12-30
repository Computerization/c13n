---
title: "Linux 内核网络协议栈的实现原理"
author: "王思成"
date: "Dec 30, 2026"
description: "Linux 内核网络协议栈：从网卡到套接字全路径解析"
latex: true
pdf: true
---


在现代数据中心与云原生环境中，网络吞吐与端到端延迟已经成为决定系统整体表现的关键因素。Linux 内核网络协议栈承担着把物理链路上的比特流最终转换成应用程序可见的套接字这一核心任务。理解这一过程，既需要掌握从网卡驱动到传输层的完整数据流，也需要熟悉 `sk_buff`、`sock` 等关键数据结构，以及 eBPF、XDP 等新兴技术在协议栈中的应用。本文以 Linux 5.x/6.x 长期支持分支为背景，结合内核源码路径与实际调优经验，系统梳理内核如何把「比特」变成「应用可见的 socket」。

## 整体架构与数据流

Linux 网络协议栈可视为对经典七层模型的内核实现。L1-L2 对应网卡驱动与 `struct sk_buff`；L3 由 `ip_rcv`/`ip_output` 完成；L4 包含 `tcp_v4_rcv`/`udp_rcv`；而 L5-L7 则通过 socket 文件描述符暴露给用户态。收发路径总体上遵循 Netdev → Driver → NAPI → Protocol → Socket → Application 的顺序。核心结构体包括表示网络设备的 `net_device`、贯穿协议栈的 `sk_buff`、代表套接字的 `sock` 及其派生类型 `inet_sock`、`request_sock`。内核通过这些结构把硬件收到的帧逐层解析、路由、状态机处理，最终交付给应用或回送远端。

## 网卡驱动与 DMA

以 `drivers/net/ethernet/` 目录下的驱动为例，网卡初始化流程通常从 PCI 总线 `probe` 开始，成功后调用 `register_netdevice` 把 `net_device` 注册进内核网络命名空间。接收方向上，驱动预先分配 RX Ring 与 DMA 描述符，硬件把帧直接写入内存，随后通过 `napi_schedule` 触发软中断；发送方向则依赖 TX Ring，驱动可借助 GSO/TSO 卸载把大包在硬件层面分片，并通过 `xmit_more` 标志批量提交。RSS、RPS、RFS、XPS 等特性进一步把中断与排队与 CPU 亲和性绑定，减少跨核缓存抖动。

## 软中断与 NAPI 轮询

当硬件产生中断后，内核首先在 `do_IRQ` 中标记 `NET_RX_SOFTIRQ`，随后由 `do_softirq` 调度执行。NAPI 的核心是 `napi_struct` 状态机：当 `NAPI_STATE_SCHED` 被置位后，驱动的 `poll` 函数被反复调用，直到处理完 `netdev_budget` 个 skb 或配额耗尽，再调用 `complete` 归还控制权。busy-polling 通过 `SO_BUSY_POLL` 选项允许用户态线程在无新数据时主动 spin，避免上下文切换，适用于极端低延迟场景。

## 协议栈入口：`__netif_receive_skb_core`

软中断上下文进入 `__netif_receive_skb_core` 后，内核依次剥离 VLAN、处理 Bonding 与 Bridge、调用 TC（traffic control）分类器，再根据 `ptype_base` 或 `ptype_all` 哈希表把 skb 分发给 ARP、IP、IPv6、LLDP 等协议处理器。GRO（Generic Receive Offload）会在此时把同流量的多个小包合并为一个大包，降低后续协议栈的 per-packet 开销。

## 网络层接收路径

IP 层入口为 `ip_rcv`，它在完成版本、校验和等基础检查后调用 `ip_rcv_finish`。内核使用 FIB Trie 进行最长前缀匹配，同时支持策略路由与 Multipath ECMP。Netfilter 在 PREROUTING、INPUT、FORWARD 三个 hook 点插入 `iptables`/`nftables` 规则，实现包过滤与 NAT。分片重组逻辑位于 `ip_defrag`，它把 `inet_frag_queue` 中的分片按标识和偏移聚合成完整数据报，最后经 `ip_local_deliver` 交给传输层。

## 网络层发送路径

发送时，传输层调用 `ip_queue_xmit`，IP 层经由 `ip_output` 完成 TTL 递减与选项处理，再由 `ip_finish_output2` 查找邻居表。邻居子系统通过 `neigh_resolve_output` 触发 ARP/NDISC 解析，NUD 状态机管理可达性。需要分片时，`ip_fragment` 依据 PMTU 把大包切割；POSTROUTING 与 OUTPUT hook 同样允许 Netfilter 进行地址转换或策略路由。

## 传输层：UDP

UDP 接收入口 `udp_rcv` 直接调用 `__udp4_lib_rcv`，后者查找哈希表定位 `udp_sock`，再把 skb 挂到 `sk_receive_queue`。多播与广播通过 `udp_v4_unicast_delivery` 与 `udp_v4_multicast_delivery` 完成。零拷贝发送则依赖 `sendpage` 或 `zerocopy_sg_from_iter`，把用户页直接映射到 DMA 描述符，避免 `copy_from_user`。`rmem_alloc` 负责统计套接字接收缓冲占用，防止内存耗尽。

## 传输层：TCP 状态机

TCP 状态机围绕 LISTEN、SYN_SENT、ESTABLISHED、TIME_WAIT 等状态展开。接收路径上，`tcp_v4_rcv` 校验后调用 `tcp_rcv_established`，再把数据插入 `tcp_data_queue`；SACK、F-RTO、D-SACK、RACK-TLP 等算法在这里协同工作。发送路径中，`tcp_write_xmit` 按拥塞窗口与对端接收窗口裁剪数据段，`tcp_transmit_skb` 负责封装首部与 TSO/GSO 标志。拥塞控制可选 CUBIC、BBR、DCTCP；滑动窗口、Nagle 与 Delayed ACK 共同抑制小包。定时器包括重传、延迟确认、keep-alive 与零窗口探测，保障在丢包或对端异常时的鲁棒性。三次握手、四次挥手、TCP Fast Open 与 Tail Loss Probe 则在连接建立与关闭阶段发挥作用。

## Socket 与用户态接口

内核把套接字抽象成文件，通过 `socket_file_ops` 与 VFS 集成；`sock_map_fd` 分配文件描述符。系统调用 `socket`、`bind`、`listen`、`accept`、`connect`、`sendmsg`/`recvmsg` 最终落到 `inet_create`、`inet_bind` 等函数。收发队列同步依靠 `sk_data_ready` 与 `sk_write_space` 唤醒等待队列。`setsockopt`/`getsockopt` 可配置 TCP_NODELAY、SO_REUSEPORT、TCP_CONGESTION 等参数；SO_REUSEPORT 与 SO_ATTACH_REUSEPORT_EBPF 让多线程/多进程安全地共享监听套接字。

## eBPF 与可编程数据平面

XDP 程序在 `bpf_prog_run_xdp` 中运行，可在驱动层实现 early drop 或 redirect；TC eBPF 则挂在 `sch_clsact` qdisc 下，通过 `__sk_buff` 上下文访问 skb 元数据。Socket Filter 通过 `SO_ATTACH_FILTER` 或 `SO_ATTACH_BPF` 把 eBPF 指令注入内核。Lightweight Tunnel 与 IPVS/iptables-ebpf 协同，进一步把策略下沉到数据平面。

## 性能剖析与调优

常用工具包括 `perf`、`bpftrace`、`mpstat`、`sar -n DEV`、`ss` 与 `nstat`。瓶颈往往出现在 `skb` 分配、`copy_to_user` 与 cache line 对齐。零拷贝技术如 `mmap`+`sendfile`、`splice`、`MSG_ZEROCOPY` 可显著降低 CPU 占用。内核参数 `net.core.rmem_max`、`net.ipv4.tcp_congestion_control`、`netdev_max_backlog` 需结合网卡队列数与 CPU 拓扑进行调优；硬中断与软中断隔离、RSS 队列与 CPU 亲和性绑定是生产环境常见做法。

## 调试与排障

`netconsole` 可在内核崩溃时远程输出日志；`ftrace` 与 `/proc/net/snmp` 提供协议统计；`dropwatch` 与 `pwru` 能追踪 skb 在协议栈中的丢弃点。典型故障包括 packet loss、retransmits、TCP zero window 与 high softirq，可通过上述工具定位。

## 未来演进

QUIC 协议已在用户态库 `lsquic`、`msquic`、`quic-go` 中成熟，内核 QUIC 实现正逐步推进。io_uring 网络接口 `IORING_OP_SEND`/`RECV` 把异步 I/O 与零拷贝进一步统一。AF_XDP 允许用户态协议栈直接访问 DMA 缓冲，绕过内核协议栈。Rust for Linux 项目已在 `net` 子系统启动实验性重写，旨在利用所有权系统提升安全性。

## 参考资料与延伸阅读

《Understanding Linux Network Internals》系统梳理了早期内核实现；`Documentation/networking/` 与 `net/` 源码树是最新实践的权威来源；`kernel/Documentation/dev-tools/ktap` 与 eBPF 官方文档提供了可编程数据平面的详细指南；NSDI、SIGCOMM 等会议论文持续跟踪内核旁路与 RDMA 的前沿进展。
