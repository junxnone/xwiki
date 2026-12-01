-----

| Title     | Network Suspicious Traffic                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:28Z`                               |
| Updated @ | `2026-12-01T14:28:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/651) |

-----

# 抓包分析可疑流量

当怀疑主机被入侵、出现异常带宽占用，或收到安全告警时，**抓包分析**可以回答：谁在和谁通信？通信了什么？频率如何？本文给出一套**防御与取证视角**的方法，所有操作都应在**有授权**的网络和主机上进行，并注意抓包文件可能含有敏感数据（口令、个人信息），需妥善保管。基础抓包见
[tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
与 [BPF
过滤表达式](https://junxnone.github.io/xwiki/#/0660_Network_BPF_Filter)。

## 工作流程

``` mermaid
flowchart LR
    A[发现异常：告警 / 带宽 / 行为] --> B[确定抓包位置与范围]
    B --> C[抓包并保留原始 pcap]
    C --> D[概览统计：会话 协议 Top]
    D --> E[聚焦可疑主机 / 端口 / 域名]
    E --> F[深入：应用层内容 TLS 指纹]
    F --> G[关联日志与威胁情报，形成结论]
    G --> H[处置：隔离 阻断 取证 修复]
```

图中：先在合适的位置抓取原始数据，再自上而下逐步缩小——先看总体统计找出异常，再聚焦到具体主机与会话，最后与主机日志、威胁情报关联得出结论并处置。

## 1\. 在哪里抓

  - **受影响主机本机**：`tcpdump` 直接抓，但若主机已被控制，攻击者可能隐藏；
  - **网络旁路**：交换机端口镜像（SPAN）、网络分流器（TAP）、网关；更可信，能看到多台主机的流量；
  - **云环境**：VPC 流量镜像、Flow Logs（仅元数据）；
  - 先**只抓头部**降低存储与隐私风险：`-s 128`；需要内容再抓完整包。

<!-- end list -->

``` bash
sudo tcpdump -ni eth0 -s 0 -w /var/tmp/susp_%Y%m%d_%H%M.pcap -G 600 -W 6 'not port 22'      # 分段滚动，保留 1 小时
sha256sum /var/tmp/susp_*.pcap > hashes.txt                                                   # 取证：记录哈希，保持证据完整
```

## 2\. 概览：谁在说话

``` bash
capinfos susp.pcap                                          # 时间范围、包数、速率
tshark -r susp.pcap -q -z conv,ip | head -20                # IP 会话统计：谁和谁、多少字节
tshark -r susp.pcap -q -z endpoints,ip | sort -k3 -nr | head
tshark -r susp.pcap -q -z io,phs                            # 协议层次统计
tshark -r susp.pcap -q -z conv,tcp | head
# Top 目的地址 / 端口
tshark -r susp.pcap -T fields -e ip.dst -e tcp.dstport 'tcp.flags.syn==1 && tcp.flags.ack==0' | sort | uniq -c | sort -rn | head
```

关注点：

  - **未知的外部地址**、不常见的国家 / 云厂商、位于**非常规端口**的出站流量；
  - **流量方向**：服务器向外**大量上传**（数据外泄）；
  - **规律性**：固定间隔的连接（如每 60 秒一次，**信标 beaconing**，C2 回连的典型特征）；
  - **内部横向**：一台主机向很多内网 IP 的 22/445/3389 发起连接（扫描 / 横向移动）。

## 3\. 常见可疑模式与排查方法

### 3.1 端口扫描

``` bash
# 一个源地址向很多不同端口发 SYN，且大多收到 RST 或无应答
tshark -r susp.pcap -Y 'tcp.flags.syn==1 && tcp.flags.ack==0' -T fields -e ip.src -e tcp.dstport | sort | uniq | cut -f1 | uniq -c | sort -rn | head
```

特征：同一源 → 多个目的端口 / 多个目的 IP，包小，持续时间短。

### 3.2 暴力破解

SSH / RDP / 邮件 / Web 登录的大量短连接，目的端口固定、源地址相同或分散。`grep "Failed password"
/var/log/auth.log`，抓包看到大量重复的短 TCP 会话。

### 3.3 DNS 异常

``` bash
tshark -r susp.pcap -Y dns.flags.response==0 -T fields -e ip.src -e dns.qry.name | sort | uniq -c | sort -rn | head -20
tshark -r susp.pcap -Y 'dns.qry.name matches "^[a-z0-9]{20,}\\."' -T fields -e dns.qry.name | head      # 超长随机域名
tshark -r susp.pcap -Y 'dns && frame.len > 300' | head                                                    # 异常大的 DNS（隧道）
```

  - **DNS 隧道**：用 TXT / NULL 记录与超长子域名传数据；
  - **DGA 域名**：大量看似随机、NXDOMAIN 比例高的域名；
  - 查询已知恶意域名。

### 3.4 beaconing（周期性回连）

``` bash
tshark -r susp.pcap -Y 'ip.dst==203.0.113.99 && tcp.flags.syn==1 && tcp.flags.ack==0' -T fields -e frame.time_relative
# 时间间隔近似恒定（带少量抖动）→ 疑似 C2 信标
```

### 3.5 数据外泄

``` bash
tshark -r susp.pcap -q -z conv,tcp | awk '$NF ~ /[0-9]/' | sort -k9 -h -r | head       # 看发出字节最多的会话
```

非工作时间、大体积、向陌生地址上传；内容可能被压缩 / 加密。

### 3.6 明文敏感数据与老旧协议

``` bash
tshark -r susp.pcap -Y 'http.request || ftp || telnet || pop || imap' -T fields -e ip.src -e ip.dst -e http.host -e http.request.uri | head
tshark -r susp.pcap -Y 'ftp.request.command == "PASS" || http.authorization' -V | head
```

出现明文口令说明需要强制加密。

### 3.7 ARP / 局域网异常

``` bash
tshark -r susp.pcap -Y arp.duplicate-address-detected                          # IP 冲突 / ARP 欺骗迹象
tshark -r susp.pcap -Y 'arp.opcode==2' -T fields -e arp.src.proto_ipv4 -e arp.src.hw_mac | sort | uniq -c | sort -rn | head    # 同一 IP 对应多个 MAC
```

## 4\. 加密流量怎么分析

大部分流量是 TLS，看不到内容也有很多线索：

``` bash
tshark -r susp.pcap -Y 'tls.handshake.type==1' -T fields -e ip.dst -e tls.handshake.extensions_server_name | sort | uniq -c | sort -rn | head   # SNI
tshark -r susp.pcap -Y 'tls.handshake.type==11' -T fields -e x509sat.printableString -e x509ce.dNSName | head                                  # 证书主体（TLS 1.2）
tshark -r susp.pcap -Y 'tls.handshake.type==1' -T fields -e tls.handshake.ja3 -e tls.handshake.ja3_full | head                               # JA3 指纹（客户端特征）
```

  - **SNI / 证书**：自签名、刚签发的证书、域名可疑；
  - **JA3 / JA4 指纹**：客户端 TLS 实现的指纹，可识别恶意软件家族或非浏览器的客户端；
  - **流量特征**：包大小分布、时间序列、会话时长；
  - 有授权时可结合终端的 **TLS 密钥日志**解密，见 [TLS
    抓包与解密](https://junxnone.github.io/xwiki/#/0662_Network_TLS_Decrypt)。

## 5\. IDS / NSM 工具辅助

| 工具                     | 作用                                                 |
| ---------------------- | -------------------------------------------------- |
| **Zeek**               | 把 pcap 转成结构化日志（conn、dns、http、ssl、files），适合大批量分析和狩猎 |
| **Suricata / Snort**   | 基于规则的入侵检测，`suricata -r susp.pcap -l out/` 离线跑规则    |
| **Wireshark / tshark** | 细节分析、过滤、导出对象                                       |
| NetworkMiner           | 自动提取主机、文件、凭据                                       |
| RITA                   | 基于 Zeek 日志检测信标和 DNS 隧道                             |
| `ngrep`、`tcpflow`      | 按内容 / 流重组查看                                        |

表中两列：工具、作用。

``` bash
zeek -r susp.pcap && cat conn.log | zeek-cut id.orig_h id.resp_h id.resp_p duration orig_bytes resp_bytes | sort -k5 -nr | head
suricata -r susp.pcap -l ./out && jq 'select(.event_type=="alert")' out/eve.json | head
```

## 6\. 关联与处置

  - **关联主机侧**：可疑连接对应的进程（`ss -tnp`、`lsof -i`）、启动项、计划任务、最近登录；
  - **关联威胁情报**：IP / 域名 / 文件哈希在 VirusTotal、AbuseIPDB、威胁情报平台查询；
  - **处置**：网络隔离受影响主机、阻断恶意 IP / 域名、重置凭据、保存证据（磁盘 / 内存 / pcap）、修复漏洞、复盘；
  - 记录时间线、证据哈希与操作步骤，便于复盘或合规。

<!-- end list -->

``` bash
ss -tnp state established | grep -v '127.0.0.1'        # 当前对外连接及进程
sudo lsof -i -nP | grep -E "ESTABLISHED|LISTEN"
```

## 合规与伦理提醒

只在**授权**范围内抓包与分析；抓包会涉及个人隐私与商业秘密，遵守所在组织的政策和法律；保存期限、访问权限和脱敏要求提前约定；不要在不属于自己的网络上嗅探。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [常见网络攻击 DDoS
    中间人](https://junxnone.github.io/xwiki/#/0647_Network_Attacks_DDoS_MITM)
  - [解读抓包
    握手与重传](https://junxnone.github.io/xwiki/#/0661_Network_Capture_Reading)
  - [Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)

## Reference

  - [Zeek Documentation](https://docs.zeek.org/)
  - [Suricata Documentation](https://docs.suricata.io/)
  - [SANS - Intrusion detection with packet
    analysis](https://www.sans.org/white-papers/)
  - [JA3 - TLS client fingerprinting](https://github.com/salesforce/ja3)
