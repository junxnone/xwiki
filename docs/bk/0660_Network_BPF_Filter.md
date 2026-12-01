-----

| Title     | Network BPF Filter                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:48Z`                               |
| Updated @ | `2026-12-01T14:36:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/660) |

-----

# BPF 过滤表达式

`tcpdump`、Wireshark 的**捕获过滤器**、`tshark -f` 使用的是 **BPF**（Berkeley Packet
Filter）表达式语法。它在**内核里**对每个包做匹配，只把符合条件的包拷贝到用户态，因此能在高流量下高效抓包。写好过滤器，是抓包分析的第一项基本功。基础抓包命令见
[tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)。

## 捕获过滤器 vs 显示过滤器

| 维度   | 捕获过滤器（BPF）                      | 显示过滤器（Wireshark）                        |
| ---- | ------------------------------- | --------------------------------------- |
| 作用时机 | **抓包时**，不匹配的包不进入文件              | 抓完之后，只是不显示                              |
| 语法   | `host 10.0.0.5 and tcp port 80` | `ip.addr == 10.0.0.5 && tcp.port == 80` |
| 能力   | 基础协议字段                          | 可解析上百种协议与字段                             |
| 性能   | **极高**（内核态）                     | 较慢                                      |
| 如果写错 | 漏抓的包**无法找回**                    | 可随时修改                                   |

表中三列：维度、捕获过滤器、显示过滤器。**经验**：抓包阶段用较宽松的 BPF（节约磁盘）；分析阶段用显示过滤器细化。

## 基本构件：限定符

表达式由**原语**（primitive）组成：`[限定符] 值`。

| 类型        | 取值                                          | 示例                                                                    |
| --------- | ------------------------------------------- | --------------------------------------------------------------------- |
| **type**  | `host`、`net`、`port`、`portrange`             | `host 10.0.0.5`、`net 192.168.0.0/16`、`port 443`、`portrange 8000-8100` |
| **dir**   | `src`、`dst`、`src or dst`、`src and dst`      | `src host 10.0.0.5`、`dst port 53`                                     |
| **proto** | `ip`、`ip6`、`arp`、`icmp`、`tcp`、`udp`、`ether` | `tcp port 80`、`icmp`、`arp`                                            |

表中三列：类型、取值、示例。

### 组合运算

``` text
and  &&     且
or   ||     或
not  !      非
( )         分组（在 shell 里要整体加引号）
```

``` bash
sudo tcpdump -ni eth0 'host 10.0.0.5 and tcp port 443'
sudo tcpdump -ni eth0 'src net 192.168.1.0/24 and dst port 22'
sudo tcpdump -ni eth0 'tcp and not port 22'                       # 排除自己的 SSH 会话，避免抓包刷屏
sudo tcpdump -ni eth0 '(port 80 or port 443) and host 10.0.0.5'
sudo tcpdump -ni eth0 'udp port 53 or tcp port 53'
sudo tcpdump -ni eth0 'icmp or arp'
sudo tcpdump -ni eth0 'ip6 and icmp6'
sudo tcpdump -nei eth0 'ether host aa:bb:cc:dd:ee:ff'
sudo tcpdump -nei eth0 'ether broadcast or ether multicast'
sudo tcpdump -ni eth0 'vlan 100 and host 10.0.0.5'               # VLAN 标签，注意 vlan 要写在前面
sudo tcpdump -ni any 'portrange 1024-2048'
```

**常见陷阱**：括号和 `!` 对 Shell 有特殊含义，**整个表达式要用单引号**；`tcp port 80`
同时匹配源和目的端口，要区分方向用 `src port`/`dst port`。

## 按包长度、TCP 标志位过滤

BPF 的强大之处在于可以用**协议头偏移**直接访问字段：`proto[offset:size]`，`proto[offset]`（默认 1
字节）。

``` bash
sudo tcpdump -ni eth0 'greater 1000'                            # 长度 >= 1000 字节
sudo tcpdump -ni eth0 'less 100'
```

### TCP 标志

TCP 头第 13 个字节（偏移 13）是标志位：`CWR ECE URG ACK PSH RST SYN FIN`，tcpdump 提供了名字
`tcp-syn`、`tcp-ack`、`tcp-fin`、`tcp-rst`、`tcp-push`、`tcp-urg`：

``` bash
sudo tcpdump -ni eth0 'tcp[tcpflags] & tcp-syn != 0'                         # 带 SYN 的包（含 SYN+ACK）
sudo tcpdump -ni eth0 'tcp[tcpflags] == tcp-syn'                             # 仅 SYN（连接发起，不含 SYN+ACK）
sudo tcpdump -ni eth0 'tcp[tcpflags] & (tcp-syn|tcp-ack) == (tcp-syn|tcp-ack)'    # SYN+ACK
sudo tcpdump -ni eth0 'tcp[tcpflags] & (tcp-fin|tcp-rst) != 0'               # 连接结束 / 重置
sudo tcpdump -ni eth0 'tcp[tcpflags] & tcp-rst != 0'                         # 抓所有 RST
```

对应位值：FIN=0x01、SYN=0x02、RST=0x04、PSH=0x08、ACK=0x10、URG=0x20，因此 `tcp[13]
& 2 != 0` 等价于判断 SYN。组合操作的意思是**位与**后与 0 或目标值比较。

### IP 与 ICMP 字段

``` bash
sudo tcpdump -ni eth0 'icmp[icmptype] == icmp-echo'                           # ping 请求
sudo tcpdump -ni eth0 'icmp[icmptype] != icmp-echo and icmp[icmptype] != icmp-echoreply'    # 非 ping 的 ICMP（不可达、超时等）
sudo tcpdump -ni eth0 'ip[8] < 5'                                             # TTL 小于 5（IP 头第 9 字节）
sudo tcpdump -ni eth0 'ip[1] & 0xfc == 0xb8'                                  # DSCP = EF (46)
sudo tcpdump -ni eth0 '(ip[6:2] & 0x3fff) != 0'                               # 分片包（MF 位或片偏移非 0）
sudo tcpdump -ni eth0 'ip[2:2] > 1400'                                        # IP 总长 > 1400
sudo tcpdump -ni eth0 'ip6[6] == 6'                                           # IPv6 下一个头为 TCP
```

## 按内容过滤

TCP 载荷的起始偏移取决于 TCP 头长度（数据偏移字段）：`((tcp[12] & 0xf0) >> 2)`，因此可以匹配载荷内容：

``` bash
# HTTP GET 请求（载荷以 "GET " 开头，0x47455420）
sudo tcpdump -ni eth0 -A 'tcp dst port 80 and tcp[((tcp[12] & 0xf0) >> 2):4] = 0x47455420'
# HTTP POST（"POST" = 0x504f5354）
sudo tcpdump -ni eth0 -A 'tcp dst port 80 and tcp[((tcp[12] & 0xf0) >> 2):4] = 0x504f5354'
# TLS ClientHello（载荷第 1 字节 0x16=握手、第 6 字节 0x01=ClientHello）
sudo tcpdump -ni eth0 'tcp dst port 443 and tcp[((tcp[12] & 0xf0) >> 2)] = 0x16 and tcp[((tcp[12] & 0xf0) >> 2)+5] = 0x01'
# DNS 查询（QR 位为 0；DNS 头第 3 字节最高位）
sudo tcpdump -ni eth0 'udp dst port 53 and udp[10] & 0x80 = 0'
# 含有特定字符串（不依赖偏移，用 ngrep 更方便）
sudo ngrep -d eth0 -q 'password' 'tcp port 80'
```

## 与抓包选项配合

``` bash
sudo tcpdump -ni eth0 -s 96 -c 1000 'tcp port 80'                    # -s 截断包长（仅头部），-c 抓满 1000 个停止
sudo tcpdump -ni eth0 -w cap.pcap -C 100 -W 10 'not port 22'          # 按 100 MB 切分，保留 10 个文件循环
sudo tcpdump -ni eth0 -G 3600 -w 'cap_%Y%m%d_%H.pcap' 'host 10.0.0.5'    # 每小时一个文件
sudo tcpdump -ni eth0 -B 4096 ...                                     # 内核缓冲区 4 MB，减少高负载丢包
sudo tcpdump -r cap.pcap 'tcp port 80' -w http_only.pcap              # 对已有文件再次过滤
sudo tcpdump -ni any 'host 10.0.0.5'                                  # any：所有接口（链路层头变成 Linux cooked）
tcpdump -ni eth0 -d 'tcp port 80'                                     # 打印编译后的 BPF 指令（-dd C 数组、-ddd 数字）
```

## 理解 BPF：不只是抓包

`-d` 输出的是 BPF 虚拟机的伪汇编，例如：

``` text
(000) ldh      [12]            # 载入以太网类型
(001) jeq      #0x800   jt 2   jf 12     # 是 IPv4？
(002) ldb      [23]            # 载入 IP 协议字段
(003) jeq      #0x6     jt 4   jf 12     # 是 TCP？
...
```

内核在包到达时，对每个包运行这段小程序：返回 0 丢弃，返回非 0 表示保留多少字节。**现代的 eBPF**
是它的扩展（更多寄存器、map、辅助函数），用于网络（XDP、tc）、跟踪、安全，见
[eBPF 与 XDP
网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)。

## 调试技巧

1.  **先写简单的，逐步加条件**，用 `-c 10` 验证；
2.  **先看接口与方向**：`-i any` 在 NAT/隧道/容器场景中会看到同一个包多次（进入与离开各一次）；
3.  **VLAN、隧道**：封装后的包，过滤器要使用对应的偏移或先剥离，如 `vlan and ...`；
4.  **IPv6 扩展头**：`ip6[6]` 只在没有扩展头时有效；
5.  **网卡卸载**：GRO/TSO 使包长度大于 MTU，`ethtool -K eth0 gro off tso off`
    可在排查时临时关闭；
6.  **表达式写错**：tcpdump 会报语法错误；位置偏移错误则是"无输出"；用 `-d` 检查，或 `-vv`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
  - [Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)
  - [解读抓包
    握手与重传](https://junxnone.github.io/xwiki/#/0661_Network_Capture_Reading)

## Reference

  - [pcap-filter(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/pcap-filter.7.html)
  - [tcpdump - Man
    page](https://www.tcpdump.org/manpages/tcpdump.1.html)
  - [Linux Socket Filtering aka
    BPF](https://www.kernel.org/doc/html/latest/networking/filter.html)
  - [The BSD Packet Filter (McCanne &
    Jacobson)](https://www.tcpdump.org/papers/bpf-usenix93.pdf)
