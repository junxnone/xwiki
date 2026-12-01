-----

| Title     | Network eBPF XDP                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:44Z`                               |
| Updated @ | `2026-12-01T14:43:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/674) |

-----

# eBPF 与 XDP 网络

**eBPF**（extended Berkeley Packet Filter）让你可以把**小程序安全地加载进 Linux
内核**运行，而无需修改内核源码或加载内核模块。在网络领域它能在**协议栈的各个关键点**对包做过滤、改写、转发、统计，性能接近内核原生。**XDP**（eXpress
Data Path）是 eBPF 在**网卡驱动入口**的钩子，可以在包进入内核协议栈**之前**处理，用于 DDoS
防护、负载均衡、高速转发。传统 BPF 过滤器见 [BPF
过滤表达式](https://junxnone.github.io/xwiki/#/0660_Network_BPF_Filter)。

## eBPF 是什么

``` mermaid
flowchart LR
    A["eBPF 程序<br/>(C / Rust 编译成字节码)"] --> B["加载：bpf() 系统调用"]
    B --> V["验证器 Verifier<br/>保证安全：不越界、有界循环、必终止"]
    V --> J["JIT 编译为机器码"]
    J --> H["挂到内核钩子：XDP / tc / socket / kprobe / tracepoint / cgroup"]
    H <--> M["eBPF Maps：与用户态共享数据<br/>(哈希表、数组、环形缓冲)"]
```

图中：程序先编译成 eBPF 字节码，经 `bpf()`
加载；**验证器**静态检查保证不会崩溃内核（访问内存必须边界检查、不允许无界循环、不能调用任意内核函数）；通过后被
JIT 为本机指令，挂到选定的钩子上；通过 **Maps** 与用户态进程交换数据（配置、统计）。

特点：**安全**（验证器）、**高性能**（JIT、内核态运行）、**可编程**（热加载，无需重启）。除网络外还用于**可观测性**（bpftrace、BCC）、**安全**（Falco、Tetragon）、**调度**。

## 网络相关的钩子

| 钩子                                          | 位置                               | 能力                            | 典型用途                |
| ------------------------------------------- | -------------------------------- | ----------------------------- | ------------------- |
| **XDP**                                     | **网卡驱动收包最早处**（`sk_buff` 分配之前）    | 丢弃、放行、改写、重定向、`XDP_TX` 弹回      | DDoS 过滤、四层负载均衡、高速转发 |
| **tc（traffic control）eBPF**                 | qdisc 的 ingress / egress（已有 skb） | 修改、重定向、打标记、限速、监控              | 容器网络、策略、可观测（Cilium） |
| **socket 过滤 / `SO_ATTACH_BPF`**             | socket                           | 过滤该 socket 收到的包               | tcpdump、应用级过滤       |
| **sockops / sk\_msg / sk\_lookup**          | socket 层                         | 连接建立事件、消息重定向、自定义监听选择          | 同机服务加速、服务网格         |
| **cgroup（`cgroup/sock_addr`、`cgroup/skb`）** | 进程组                              | 控制某容器 / cgroup 的 connect / 流量 | 策略、负载均衡 Service 转换  |
| **kprobe / tracepoint / fentry**            | 内核函数 / 事件                        | 观测，不改变行为                      | 排错、性能分析             |

表中四列：钩子、位置、能力、典型用途。

## XDP：在驱动入口处理

XDP 程序对每个包返回一个**动作**：

| 动作             | 含义                                          |
| -------------- | ------------------------------------------- |
| `XDP_PASS`     | 放行，继续进入内核协议栈                                |
| `XDP_DROP`     | **立刻丢弃**——最快的丢包方式（不分配 skb，不进协议栈）            |
| `XDP_TX`       | 从**同一个网卡**发回去（如负载均衡器 / 反射）                  |
| `XDP_REDIRECT` | 重定向到另一个网卡、CPU，或 **AF\_XDP** socket（用户态高速收包） |
| `XDP_ABORTED`  | 出错，丢弃并触发 tracepoint                         |

表中两列：动作、含义。

三种运行模式：

| 模式               | 说明                                                  | 性能         |
| ---------------- | --------------------------------------------------- | ---------- |
| **native（驱动模式）** | 驱动直接支持（`mlx5`、`i40e`、`ixgbe`、`virtio_net`、`veth` 等） | 高          |
| **offload**      | 程序卸载到 **SmartNIC** 上执行（Netronome 等）                 | 最高         |
| **generic**      | 内核通用实现，在 skb 创建之后                                   | 较低，只适合开发测试 |

### 性能数量级

单核 XDP\_DROP 可达**约 2000 万–2500 万 pps**，比走完整协议栈再被 iptables 丢弃快一个数量级以上，所以
XDP 非常适合抵御**高 PPS 的 DDoS**。

## 一个最小的 XDP 程序

``` c
// xdp_drop_icmp.c：丢弃所有 ICMP，其余放行
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

SEC("xdp")
int drop_icmp(struct xdp_md *ctx) {
    void *data = (void *)(long)ctx->data, *end = (void *)(long)ctx->data_end;
    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > end) return XDP_PASS;                    // 必须做边界检查，否则验证器拒绝
    if (eth->h_proto != bpf_htons(ETH_P_IP)) return XDP_PASS;
    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > end) return XDP_PASS;
    if (ip->protocol == IPPROTO_ICMP) return XDP_DROP;
    return XDP_PASS;
}
char _license[] SEC("license") = "GPL";
```

``` bash
clang -O2 -g -target bpf -c xdp_drop_icmp.c -o xdp_drop_icmp.o
sudo ip link set dev eth0 xdp obj xdp_drop_icmp.o sec xdp      # 加载（默认自动选择 native / generic）
sudo ip link set dev eth0 xdpgeneric obj xdp_drop_icmp.o sec xdp   # 强制 generic 模式
ip -d link show eth0 | grep -i xdp                              # 查看是否挂载
ping 10.0.0.2                                                   # 对端 ping 应该不通
sudo ip link set dev eth0 xdp off                               # 卸载
sudo bpftool prog show; sudo bpftool net                         # 已加载的程序与挂载点
sudo bpftool map dump id 3                                       # 查看 map
```

用户态开发更常用
**libbpf（CO-RE）**、`xdp-tools`（`xdp-loader`、`xdp-filter`）、**Go（cilium/ebpf）**、**Rust（aya）**、**Python（BCC）**。

## AF\_XDP：把包直送用户态

`XDP_REDIRECT` 到 **AF\_XDP socket**，包通过\*\*共享内存环（UMEM +
RX/TX/Fill/Completion 环）\*\*直接到用户态，**零拷贝**（驱动支持时），既保留内核（可选择性接管）又获得类似
DPDK 的性能；见 [XDP 与
AF\_XDP](https://junxnone.github.io/xwiki/#/0697_Network_XDP_AF_XDP)。

## 典型应用

  - **Cilium / Hubble**：Kubernetes 的 CNI，用 eBPF 实现服务负载均衡（取代 kube-proxy /
    iptables）、网络策略、可观测性，避免 iptables 规则线性遍历；
  - **Katran**（Meta）、**Cloudflare**：基于 XDP 的四层负载均衡与 DDoS
    缓解（`Gatebot`、`l4drop`）；
  - **Calico eBPF 数据面**、**Istio ambient** 的节点代理加速；
  - **Falco / Tetragon**：运行时安全，系统调用与网络事件监控；
  - **bpftrace / BCC**：排错——如
    `tcpconnect`、`tcpaccept`、`tcpretrans`、`tcplife`、`tcpdrop`、`sslsniff`、`biosnoop`；
  - **流量采样与遥测**：高效的流统计，见
    [网络遥测](https://junxnone.github.io/xwiki/#/0707_Network_Telemetry)。

<!-- end list -->

``` bash
sudo apt install bpfcc-tools bpftrace linux-headers-$(uname -r)
sudo tcpconnect-bpfcc                   # 实时显示谁在发起 TCP 连接
sudo tcpretrans-bpfcc                   # 实时显示 TCP 重传事件
sudo tcplife-bpfcc                      # 每个 TCP 会话的生命周期、字节数
sudo tcpdrop-bpfcc                      # 内核丢弃 TCP 包的堆栈
sudo bpftrace -e 'kprobe:tcp_v4_connect { printf("%s connect\n", comm); }'
sudo bpftrace -e 'tracepoint:skb:kfree_skb { @[args->location] = count(); }'     # 统计丢包位置
```

## 与 iptables、DPDK 的对比

| 维度    | iptables / nftables | **eBPF / XDP**     | DPDK           |
| ----- | ------------------- | ------------------ | -------------- |
| 位置    | 协议栈中（netfilter）     | 驱动入口 / tc / socket | 完全绕过内核，用户态轮询驱动 |
| 灵活性   | 规则语言有限              | **可编程**（任意逻辑）      | 完全自定义协议栈       |
| 性能    | 规则多时线性下降            | 很高（百万–千万 pps / 核）  | 最高，但独占核与网卡     |
| 与内核集成 | **好**               | **好**（可 PASS 回内核）  | 差（需自建协议栈）      |
| 运维    | 成熟                  | 学习曲线陡，需较新内核        | 复杂，占用硬件        |
| 适用    | 通用防火墙 / NAT         | DDoS、LB、可观测、容器网络   | 电信、高频交易、专用转发   |

表中四列：维度、iptables / nftables、eBPF / XDP、DPDK。详见
[DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)。

## 局限与注意

  - **内核版本**：XDP（4.8+）、BTF/CO-RE（5.2+）、较完整特性（5.10+/6.x）；
  - 验证器限制：程序大小、栈 512 B、不能任意循环（有界循环）、复杂逻辑需拆分（tail call）；
  - **XDP 只能看到入向包**（出向由 tc egress 处理）；XDP 无法处理由 GRO 合并的包前的聚合（在 GRO
    之前运行）；
  - **调试不易**：用
    `bpf_printk`（`/sys/kernel/debug/tracing/trace_pipe`）、`bpftool
    prog tracelog`、map 统计；
  - **安全**：加载 BPF 需要 `CAP_BPF`/`CAP_NET_ADMIN`；非特权 BPF
    默认受限（`kernel.unprivileged_bpf_disabled`）；
  - 与网卡的兼容性：驱动 native 支持不全，虚拟机里常用 `generic` 或 virtio-net。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [BPF
    过滤表达式](https://junxnone.github.io/xwiki/#/0660_Network_BPF_Filter)
  - [XDP 与
    AF\_XDP](https://junxnone.github.io/xwiki/#/0697_Network_XDP_AF_XDP)
  - [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)
  - [容器网络 CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)

## Reference

  - [ebpf.io - What is eBPF?](https://ebpf.io/what-is-ebpf/)
  - [XDP Tutorial
    (xdp-project)](https://github.com/xdp-project/xdp-tutorial)
  - [BPF Performance Tools - Brendan
    Gregg](https://www.brendangregg.com/bpf-performance-tools-book.html)
  - [Cilium Documentation](https://docs.cilium.io/)
  - [Linux kernel - BPF
    documentation](https://www.kernel.org/doc/html/latest/bpf/index.html)
