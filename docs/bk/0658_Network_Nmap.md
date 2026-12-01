-----

| Title     | Network Nmap                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:41Z`                               |
| Updated @ | `2026-12-01T14:36:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/658) |

-----

# nmap 端口扫描

`nmap`（Network
Mapper）是最常用的**主机发现和端口扫描**工具，用来了解"网络上有哪些主机在线、开放了哪些端口、运行什么服务和版本"。它既是**运维排错与资产盘点**的工具，也是**安全评估**的基础。

> **授权声明**：只扫描**你自己拥有或明确获得书面授权**的网络和主机。未经授权的扫描可能违法，也会触发对方的入侵检测与封禁。

## 端口状态

| 状态                              | 含义                                      |
| ------------------------------- | --------------------------------------- |
| **open**                        | 有应用在监听并接受连接                             |
| **closed**                      | 可达，但没有应用监听（回 RST）                       |
| **filtered**                    | 被防火墙/过滤器丢弃，nmap 无法判断是开是关（无响应或 ICMP 不可达） |
| unfiltered                      | 可达，但无法判断开关（ACK 扫描）                      |
| open|filtered / closed|filtered | 无法区分（UDP、FIN 等扫描）                       |

表中两列：状态、含义。

## 基本用法

``` bash
nmap 192.168.1.10                       # 扫描最常用的 1000 个 TCP 端口
nmap -p 22,80,443 192.168.1.10          # 指定端口
nmap -p- 192.168.1.10                   # 全部 65535 个端口
nmap -p 1-1024 -T4 192.168.1.10
nmap 192.168.1.0/24                     # 整个网段
nmap -iL targets.txt                    # 从文件读取目标
nmap --top-ports 100 example.com
nmap -6 2001:db8::10                    # IPv6
```

## 主机发现（Ping 扫描）

``` bash
nmap -sn 192.168.1.0/24                 # 只发现在线主机，不扫端口（同网段用 ARP，最准）
nmap -Pn 10.0.0.5                       # 不做主机发现，假定在线（主机屏蔽 ICMP 时用）
nmap -PS22,80,443 10.0.0.0/24           # 用 TCP SYN 探测
nmap -PA80 -PU53 -PE 10.0.0.0/24        # ACK / UDP / ICMP echo 探测
```

## 扫描类型

| 选项            | 类型                    | 原理                                             | 说明                               |
| ------------- | --------------------- | ---------------------------------------------- | -------------------------------- |
| `-sS`         | **SYN 扫描**（默认，需 root） | 发 SYN：收到 SYN+ACK → open，RST → closed；**不完成握手** | 快、隐蔽性较好，半开放扫描                    |
| `-sT`         | TCP Connect           | 调用系统 `connect()` 完成完整握手                        | 无需 root，但慢、日志多                   |
| `-sU`         | UDP 扫描                | 发 UDP：无响应 → open|filtered，ICMP 端口不可达 → closed  | **很慢**（ICMP 限速），配合 `--top-ports` |
| `-sA`         | ACK 扫描                | 发 ACK，判断防火墙规则是否有状态                             | 不判断开关，只看是否被过滤                    |
| `-sN/-sF/-sX` | NULL/FIN/Xmas         | 异常标志位的包                                        | 绕过无状态过滤，现代系统响应不一致                |
| `-sV`         | 版本探测                  | 与服务交互识别软件及版本                                   | 常配合 `-sC`                        |
| `-O`          | 操作系统指纹                | 分析 TCP/IP 栈行为                                  | 需 root                           |

表中四列：选项、类型、原理、说明。SYN 扫描原理见 [TCP
三次握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)。

``` mermaid
sequenceDiagram
    participant N as nmap
    participant T as 目标
    Note over N,T: SYN 扫描：开放端口
    N->>T: SYN
    T-->>N: SYN+ACK（open）
    N->>T: RST（不完成握手）
    Note over N,T: 关闭端口
    N->>T: SYN
    T-->>N: RST（closed）
    Note over N,T: 被防火墙丢弃
    N->>T: SYN
    Note over N: 无响应，重试后标为 filtered
```

图中：开放端口回 SYN+ACK，nmap 发 RST 结束而不建立连接；关闭端口直接 RST；被过滤的端口没有任何回应。

## 服务、版本与脚本

``` bash
sudo nmap -sV -p 22,80,443 10.0.0.5                    # 服务版本
sudo nmap -sV -sC -O -p- 10.0.0.5                       # -sC 默认脚本、-O 操作系统
sudo nmap -A 10.0.0.5                                   # -A = -sV -sC -O --traceroute
nmap --script ssl-enum-ciphers -p 443 example.com       # TLS 套件与版本评估
nmap --script http-title,http-headers -p 80,443 10.0.0.5
nmap --script vuln 10.0.0.5                             # 已知漏洞检测（仅授权）
nmap --script smb-protocols -p 445 10.0.0.5
nmap --script dns-brute example.com
nmap --script-help ssl-cert
ls /usr/share/nmap/scripts | head
```

**NSE**（Nmap Scripting
Engine）脚本分类：`default`、`safe`、`discovery`、`version`、`vuln`、`auth`、`brute`、`intrusive`
等。`intrusive`/`brute`/`dos` 类可能影响目标，**慎用**。

## 速度、隐蔽与可靠性

时序模板：

| 模板          | 说明                            |
| ----------- | ----------------------------- |
| `-T0 / -T1` | 极慢，避开简单的检测（paranoid / sneaky） |
| `-T2`       | 礼貌，减小带宽占用                     |
| `-T3`       | 默认                            |
| `-T4`       | 快速，局域网 / 良好网络常用               |
| `-T5`       | 极快，可能丢结果                      |

表中两列：模板、说明。更细的控制：`--min-rate 1000`、`--max-retries 2`、`--host-timeout 5m`、`--max-rtt-timeout`。**在不稳定的网络上过快会漏报**（把开放端口当成
filtered）。

``` bash
sudo nmap -p- --min-rate 2000 -T4 10.0.0.5 -oN fast.txt       # 先快速全端口
sudo nmap -sV -sC -p 22,80,443 10.0.0.5 -oA detail            # 再对开放端口深入
```

## 输出与自动化

``` bash
nmap -oN scan.txt host                  # 普通文本
nmap -oG scan.gnmap host                # grep 友好
nmap -oX scan.xml host                  # XML（工具解析、生成报告）
nmap -oA scan host                      # 同时输出三种格式
grep "/open/" scan.gnmap | head
xsltproc scan.xml -o scan.html          # 转 HTML 报告
ndiff old.xml new.xml                   # 对比两次扫描，发现新增开放端口
```

## 在运维与排错中的用法

``` bash
# 验证防火墙规则：该开的开、该关的关
nmap -Pn -p 22,80,443,3306 10.0.0.5
# 找出网段里谁占用了某个 IP / 有哪些设备
sudo nmap -sn 192.168.1.0/24 && ip neigh
# 查看哪些主机开放了不该开放的服务（如 Redis 6379、Docker 2375、数据库）
nmap -p 6379,2375,27017,9200,11211 --open -iL hosts.txt
# 检查证书到期
nmap -p 443 --script ssl-cert example.com | grep -E "Not valid|Subject"
# 与本机视角对比：本机 ss 看到的监听 vs 外部 nmap 看到的开放
ss -tlnp ; nmap -p- localhost
```

本机 `ss`/`netstat` 说明"哪些进程在监听"，外部 `nmap`
说明"从某个位置看实际开放什么"，两者对照能发现防火墙与绑定地址的差异，见
[端口与套接字地址](https://junxnone.github.io/xwiki/#/0607_Network_Port_Socket_Address)。

## 防御者视角：如何发现与应对扫描

  - 日志 / IDS 识别：同一源在短时间内向大量端口发 SYN；
  - **缩小暴露面**：默认拒绝，只开放必要端口，见
    [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)；
  - 对扫描源限速或封禁（`fail2ban`、nftables meter）；
  - 不依赖"隐藏端口 / 改默认端口"，那只是混淆；
  - 使用诱饵（Honeypot）发现内网横向扫描；
  - 定期自己扫描自己，对比基线（`ndiff`）。

## 常见问题

1.  **所有端口都是 filtered**：目标防火墙丢弃，或网络中间设备限速；换 `-Pn`、降低速率、从其他位置测试；
2.  **主机显示 down 但实际在线**：屏蔽了 ICMP，使用 `-Pn` 或 TCP 探测；
3.  **扫描很慢**：UDP 扫描（ICMP 限速）、过多重试，调整 `--max-retries`；
4.  **权限**：SYN、OS 探测、ARP 发现需要 root；
5.  **云环境**：很多云厂商规定扫描需事先申请或只能扫描自己的资产。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [nmap](https://junxnone.github.io/linux/#/0062_Tools_nmap)
  - [常见网络攻击 DDoS
    中间人](https://junxnone.github.io/xwiki/#/0647_Network_Attacks_DDoS_MITM)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [Nmap Reference Guide](https://nmap.org/book/man.html)
  - [Nmap Network Scanning（官方书）](https://nmap.org/book/)
  - [NSE Script Documentation](https://nmap.org/nsedoc/)
