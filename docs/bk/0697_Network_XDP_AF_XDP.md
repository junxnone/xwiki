-----

| Title     | Network XDP AF\_XDP                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:05:59Z`                               |
| Updated @ | `2026-12-01T15:05:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/697) |

-----

# XDP 与 AF\_XDP

[eBPF 与 XDP
网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP) 介绍了
eBPF 与 XDP 的总体概念。本文聚焦两件事：**XDP 在驱动入口的数据路径细节**，以及
**AF\_XDP**——把包从内核高效、零拷贝地送到**用户态程序**的 socket
类型，它让你在保留内核（和现有网卡驱动）的前提下获得接近
[DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK) 的性能。

## XDP 的位置

``` mermaid
flowchart TB
    NIC[网卡 DMA 包到内存] --> D["驱动 NAPI poll"]
    D --> X{"XDP 程序<br/>(在 skb 分配之前)"}
    X -- XDP_DROP --> DROP[立刻丢弃，最快]
    X -- "XDP_TX / XDP_REDIRECT" --> OUT[从网卡发回 / 转发到另一网卡或 CPU]
    X -- "XDP_REDIRECT → XSKMAP" --> XSK["AF_XDP socket：直送用户态"]
    X -- XDP_PASS --> SKB["分配 skb → 进入内核协议栈（GRO、netfilter、路由、socket）"]
```

图中：XDP 程序在驱动取到包后、内核分配 `sk_buff` **之前**运行，对包的原始数据（`xdp_md` 里的 `data` /
`data_end` 指针）做判断并返回动作：丢弃、发回、重定向（到别的网卡、CPU、或 AF\_XDP
socket）、或放行给协议栈。因为**避开了 skb 分配、GRO、netfilter
等**，开销极小。

### XDP 编程要点

  - 程序类型 `BPF_PROG_TYPE_XDP`，入口 `int prog(struct xdp_md *ctx)`；
  - **直接访问包数据**，每次读取前**必须做边界检查**（验证器强制）；
  - 可修改包头（`bpf_xdp_adjust_head` 添加 /
    删除封装头，如隧道、NAT），重算校验和（`bpf_csum_diff`）；
  - **Maps** 保存状态与配置：
      - `BPF_MAP_TYPE_HASH / LRU_HASH`：黑名单、连接表、限速计数；
      - `PERCPU_ARRAY`：每核统计，无锁；
      - `DEVMAP / CPUMAP`：重定向目标；
      - `XSKMAP`：AF\_XDP socket；
      - `LPM_TRIE`：按前缀匹配（IP 路由 / ACL）；
  - 辅助函数：`bpf_redirect_map`、`bpf_fib_lookup`（用内核路由表转发）、`bpf_ktime_get_ns`；
  - 运行模式：**native（驱动）**、**generic（skb 之后，慢）**、**offload（网卡）**。

<!-- end list -->

``` bash
ip link set dev eth0 xdp obj prog.o sec xdp           # 加载（默认优先 native）
ip link set dev eth0 xdpdrv obj prog.o sec xdp         # 强制 native
ip link set dev eth0 xdpgeneric obj prog.o sec xdp     # 强制 generic
ip -d link show eth0                                   # prog/xdp id、mode
bpftool prog show; bpftool map show; bpftool net list
xdp-loader load -m native eth0 prog.o                  # xdp-tools 提供的加载器（支持多程序链）
xdp-loader status eth0
# 内置示例：xdp-filter（简单包过滤）、xdp-bench、xdpdump（在 XDP 位置抓包）、xdp-monitor
sudo xdp-filter load eth0 && sudo xdp-filter port 22 && sudo xdp-filter status
sudo xdpdump -i eth0 -w xdp.pcap
```

### 典型用例

  - **DDoS 早期丢弃**：黑名单哈希表命中则 `XDP_DROP`，单核千万 pps 级别，比 iptables
    丢包快一个数量级以上；
  - **四层负载均衡**：解析五元组 → 一致性哈希选后端 → `XDP_TX` / IP-in-IP
    封装转发（Katran、Cilium）；
  - **高速路由 / 转发**：`bpf_fib_lookup` + `XDP_REDIRECT`；
  - **包采样 / 遥测**：在驱动入口统计，几乎零开销，见
    [网络遥测](https://junxnone.github.io/xwiki/#/0707_Network_Telemetry)；
  - **NAT / 封装**：`bpf_xdp_adjust_head`。

## AF\_XDP：把包送到用户态

**AF\_XDP** 是一种 socket 地址族（`AF_XDP`）：XDP 程序把选中的包 `XDP_REDIRECT`
到绑定在某个网卡队列上的 AF\_XDP
socket，用户态通过**共享内存环**直接取包，**零拷贝**（驱动支持时）。可以看作"内核原生支持的、更安全的
DPDK 替代方案"。

### 结构：UMEM 与四个环

``` mermaid
flowchart LR
    subgraph U[用户态]
      UM["UMEM：一大块连续内存，切成固定大小的 frame"]
      FQ["Fill Ring：用户 → 内核：'这些 frame 可用来收包'"]
      RX["RX Ring：内核 → 用户：'这些 frame 收到了包'"]
      TX["TX Ring：用户 → 内核：'请发送这些 frame'"]
      CQ["Completion Ring：内核 → 用户：'这些 frame 已发完，可复用'"]
    end
    NIC[网卡队列] -- DMA --> UM
    FQ --> NIC
    NIC --> RX
    TX --> NIC
    NIC --> CQ
```

图中：用户态预先分配一块 **UMEM**（划成许多 frame）；通过 **Fill Ring** 把空闲 frame
的地址交给内核用于接收；网卡把包 DMA 到这些 frame，并在 **RX Ring**
里写入描述符（地址 + 长度）；发送时用户把待发 frame 描述符放进 **TX Ring**，发完后在 **Completion
Ring** 得到通知。四个环都是**单生产者单消费者无锁环**，包数据**不拷贝**（零拷贝模式）。

### 模式

| 模式                            | 说明                                                                  |
| ----------------------------- | ------------------------------------------------------------------- |
| **zero-copy**（`XDP_ZEROCOPY`） | 驱动把 DMA 缓冲直接映射到 UMEM，无拷贝；需要驱动支持（i40e、ice、mlx5、ixgbe、igc、virtio 部分等） |
| **copy**（`XDP_COPY`）          | 内核复制到 UMEM，所有支持 XDP 的驱动可用，较慢但通用                                     |
| **need\_wakeup**              | 用户态 / 内核按需 `poll` / `sendto` 唤醒，避免空转，允许应用与驱动**共用同一个核**              |
| **shared UMEM**               | 多个 socket / 队列共享 UMEM                                               |

### 使用方式（libxdp / libbpf）

``` c
// 骨架（xsk 辅助 API 在 libxdp 的 xsk.h；完整例子见 xdp-tools/xdp-tutorial 的 advanced03-AF_XDP）
void *umem_area = mmap(NULL, NUM_FRAMES * FRAME_SIZE, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS|MAP_HUGETLB, -1, 0);
struct xsk_umem *umem; struct xsk_ring_prod fq; struct xsk_ring_cons cq;
xsk_umem__create(&umem, umem_area, size, &fq, &cq, NULL);

struct xsk_socket *xsk; struct xsk_ring_cons rx; struct xsk_ring_prod tx;
struct xsk_socket_config cfg = { .rx_size = 2048, .tx_size = 2048, .bind_flags = XDP_USE_NEED_WAKEUP };
xsk_socket__create(&xsk, "eth0", /*queue_id*/ 0, umem, &rx, &tx, &cfg);

for (;;) {
    __u32 idx_rx = 0;
    unsigned rcvd = xsk_ring_cons__peek(&rx, 64, &idx_rx);          // 批量取包
    for (unsigned i = 0; i < rcvd; i++) {
        const struct xdp_desc *d = xsk_ring_cons__rx_desc(&rx, idx_rx + i);
        void *pkt = xsk_umem__get_data(umem_area, d->addr);         // 直接访问包数据，没有 copy
        /* 处理 */
    }
    xsk_ring_cons__release(&rx, rcvd);
    /* 把用完的 frame 放回 Fill Ring，需要发送的放入 TX Ring，并在 need_wakeup 时调用 sendto / poll */
}
```

此外 XDP 程序里要把包重定向到 `XSKMAP`：`return bpf_redirect_map(&xsks_map,
ctx->rx_queue_index,
XDP_PASS);`。语言绑定：Rust（`xsk-rs`、aya）、Go（`asavie/xdp`）、DPDK
的 **AF\_XDP PMD**（`net_af_xdp`，让 DPDK 应用跑在普通内核网卡之上）。

## 与 DPDK 对比

| 维度                | DPDK                | AF\_XDP                             |
| ----------------- | ------------------- | ----------------------------------- |
| 网卡驱动              | 用户态 PMD，从内核解绑       | **使用内核驱动**，网卡仍可被内核使用                |
| 与内核共存             | 需要 KNI / TAP 回送控制流量 | **XDP 程序可选择性重定向**，其余走内核（`XDP_PASS`） |
| 工具（tcpdump、ip、ss） | 失效（网卡不可见）           | **可用**（未被重定向的流量）                    |
| 性能                | 最高                  | 接近（零拷贝时约 DPDK 的 70–100%）            |
| 硬件依赖              | PMD 支持列表            | 需要驱动 XDP 支持（zero-copy 需更少的驱动）       |
| 隔离与安全             | 需 IOMMU、vfio        | 内核管理，较安全，BPF 验证器保护                  |
| 学习曲线              | 陡                   | 中等                                  |
| CPU 占用            | 必须轮询                | 可 busy-poll，也可 `need_wakeup` 中断驱动   |

表中三列：维度、DPDK、AF\_XDP。

## 性能调优与观察

``` bash
# 把 IRQ、AF_XDP 线程与队列对应起来：队列数 = 应用线程数
ethtool -L eth0 combined 4
# 为 AF_XDP 的队列隔离流量：只把目标流量导向该队列（ntuple / flow director）
ethtool -K eth0 ntuple on && ethtool -N eth0 flow-type udp4 dst-port 9000 action 2
# busy poll 降延迟
echo 2 | sudo tee /sys/class/net/eth0/napi_defer_hard_irqs
echo 200000 | sudo tee /sys/class/net/eth0/gro_flush_timeout
bpftool prog tracelog
cat /sys/kernel/debug/tracing/trace_pipe
sudo xdp-bench redirect-cpu eth0 -c 0 -c 1                              # xdp-tools 的基准
perf top -C 2
```

要点：**每个队列一个 AF\_XDP socket 一个线程**；frame 大小常取 2048 / 4096；使用 **大页**
UMEM；批量收发（≥ 32–64）；避免跨 NUMA；`need_wakeup` 与 busy-poll 配合；监控
`rx_dropped`、`rx_ring_full`、`rx_fill_ring_empty_descs`（`getsockopt(XDP_STATISTICS)`）。

## 限制与注意

  - 需要 Linux 4.18+（AF\_XDP），zero-copy 与 `need_wakeup` 等特性在 5.x 上更完善；
  - 驱动对 XDP / zero-copy 支持有限，**虚拟机的 virtio-net** 多数只能 generic / copy 模式；
  - XDP 只能处理**入向**；出向要通过 AF\_XDP TX 或 tc；
  - XDP 在 GRO **之前**，包是未合并的原始帧；
  - **巨帧与多缓冲（multi-buffer XDP）**：5.18+ 才支持分片包；
  - 程序受 BPF 验证器限制，复杂逻辑放用户态更合适——AF\_XDP 正是为此：把"简单过滤分流"放内核，"复杂处理"放用户态。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [eBPF 与 XDP
    网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)
  - [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)
  - [一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)

## Reference

  - [AF\_XDP - Linux kernel
    documentation](https://www.kernel.org/doc/html/latest/networking/af_xdp.html)
  - [xdp-project/xdp-tutorial](https://github.com/xdp-project/xdp-tutorial)
  - [xdp-tools](https://github.com/xdp-project/xdp-tools)
  - [The Linux Kernel -
    XDP](https://docs.kernel.org/networking/xdp.html)
