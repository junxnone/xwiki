-----

| Title     | Network TLS Decrypt                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:55Z`                               |
| Updated @ | `2026-12-01T14:36:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/662) |

-----

# TLS 抓包与解密

TLS 加密后，抓包只能看到握手元数据和加密的应用数据。排查 HTTPS、gRPC、数据库 TLS
连接的**应用层问题**时，需要**合法地**解密自己的流量。现代 TLS
因**前向保密**无法用服务器私钥被动解密，主流方法是让**客户端（或服务端）导出会话密钥日志**，再交给 Wireshark。

> 仅在**你拥有或获授权**的系统与流量上解密；解密后的 pcap 含明文敏感数据，要妥善保管、用后清理。

## 不解密能看到什么

``` bash
sudo tcpdump -ni eth0 'tcp port 443' -w tls.pcap
tshark -r tls.pcap -Y 'tls.handshake.type==1' -T fields -e ip.dst -e tls.handshake.extensions_server_name -e tls.handshake.version
tshark -r tls.pcap -Y 'tls.handshake.type==2' -T fields -e tls.handshake.ciphersuite -e tls.handshake.extensions.supported_version
tshark -r tls.pcap -Y 'tls.handshake.type==11' -T fields -e x509sat.printableString          # TLS 1.2 证书主体
tshark -r tls.pcap -Y 'tls.alert_message' -T fields -e tls.alert_message.desc                # Alert：失败原因
```

| 信息             | 说明                                                                                |
| -------------- | --------------------------------------------------------------------------------- |
| **SNI**        | 访问的域名（TLS 1.3 的 SNI 仍是明文，除非使用 ECH）                                                |
| TLS 版本、密码套件    | ServerHello 里选定的参数                                                                |
| 证书（TLS 1.2）    | **TLS 1.3 的证书已加密**，抓包看不到                                                          |
| 握手是否成功、`Alert` | 哪一步失败，见 [TLS 握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake) |
| 时序、包大小、流量方向    | 可做行为分析（但看不到内容）                                                                    |

表中两列：信息、说明。

## 为什么不能用私钥解密

  - **旧方式**：RSA 密钥交换时，预主密钥用服务器公钥加密，有私钥就能解（Wireshark 的 RSA keys list）；
  - **现代**：使用 **(EC)DHE**
    的会话，会话密钥由临时密钥协商，**服务器私钥只用于签名**，即使拿到私钥也解不出历史流量——这正是**前向保密**的意义；TLS
    1.3 强制 ECDHE，见
    [TLS 1.3](https://junxnone.github.io/xwiki/#/0644_Network_TLS13)。

因此解密需要**每个会话的密钥材料**。

## 方法一：SSLKEYLOGFILE（推荐）

许多客户端（Chrome、Firefox、curl、Python `requests` 等基于 OpenSSL/NSS/BoringSSL/Go
的程序）在设置环境变量 `SSLKEYLOGFILE` 后，会把握手密钥以 **NSS Key Log 格式**写入文件：

``` bash
export SSLKEYLOGFILE=$HOME/tls-keys.log
curl https://example.com/                      # curl 支持
google-chrome &                                  # 从设置过环境变量的终端启动浏览器
firefox &
python -c "import requests; requests.get('https://example.com')"      # Python 3.8+ 的 ssl 模块支持 SSLKEYLOGFILE；requests 需要 urllib3/ssl 配合
```

``` text
# tls-keys.log 内容（每行一个密钥）
CLIENT_HANDSHAKE_TRAFFIC_SECRET <client_random> <secret>
SERVER_HANDSHAKE_TRAFFIC_SECRET <client_random> <secret>
CLIENT_TRAFFIC_SECRET_0 <client_random> <secret>
SERVER_TRAFFIC_SECRET_0 <client_random> <secret>
EXPORTER_SECRET ...
```

在抓包的同时保留密钥日志，然后在 Wireshark 中加载：

**Edit → Preferences → Protocols → TLS → (Pre)-Master-Secret log
filename** 指向 `tls-keys.log`，打开 pcap 即可看到解密后的 HTTP / HTTP/2 / gRPC：

``` bash
tshark -r tls.pcap -o tls.keylog_file:$HOME/tls-keys.log -Y http2 -T fields -e http2.headers.path -e http2.headers.status
tshark -r tls.pcap -o tls.keylog_file:$HOME/tls-keys.log -Y http -T fields -e http.request.full_uri
tshark -r tls.pcap -o tls.keylog_file:$HOME/tls-keys.log -z follow,tls,ascii,0 -q            # 追踪第 0 条 TLS 流
editcap --inject-secrets tls,$HOME/tls-keys.log tls.pcap tls-with-keys.pcapng                # 把密钥嵌入 pcapng，便于分享（注意敏感）
```

Chrome / Firefox 还可在 Wireshark 里指定后，直接**实时**分析。

## 方法二：服务端导出密钥

服务端应用自己能导出密钥时（调试环境）：

  - **OpenSSL**：`SSL_CTX_set_keylog_callback`；`openssl s_client
    -keylogfile keys.log -connect host:443`；`openssl s_server
    -keylogfile keys.log ...`；
  - **Go**：`tls.Config{KeyLogWriter: f}`；
  - **Java**：JSSE 默认无，可用 `-Djavax.net.debug=ssl:handshake` 或 JSSLKeyLog
    agent；
  - **Node.js**：`--tls-keylog=keys.log`；
  - **Nginx**：新版本 `ssl_key_log`（1.27+），或 `SSLKEYLOGFILE` + OpenSSL 3.5+
    的支持；
  - **curl**：`SSLKEYLOGFILE` 即可。

## 方法三：中间人代理（调试 HTTPS 应用）

在**客户端与服务器之间**放一个能终止并重新发起 TLS 的代理，由它记录明文：

``` bash
mitmproxy -p 8080                                # 启动代理，CA 在 ~/.mitmproxy/
curl --proxy http://127.0.0.1:8080 --cacert ~/.mitmproxy/mitmproxy-ca-cert.pem https://example.com
# 移动 App 调试：设备安装 mitmproxy / Charles / Fiddler 的根证书并配置代理
```

要求：客户端**信任**代理的根 CA（见
[证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)）；采用**证书固定**的
App 会拒绝连接，需要 Frida / 修改 App 绕过（只用于自有应用的调试）。工具：mitmproxy、Burp
Suite、Charles、Fiddler、`ssldump`（旧）。

## 方法四：在加密之外抓取

  - **uprobe / eBPF**：在应用调用 `SSL_read` / `SSL_write`
    时截取明文，无需密钥与中间人：`bpftrace`、**eCapture**、`sslsniff`（bcc）；
    ``` bash
    sudo sslsniff                       # bcc 工具集（Linux，需要 root）
    sudo ecapture tls                   # eCapture：捕获 OpenSSL/GnuTLS/NSS 明文
    ```
  - **应用日志 / `strace -e trace=read,write`**：能看到进入 TLS 库之前的明文；
  - **服务网格**的 Sidecar 访问日志、Envoy 的 `tap` 过滤器。

## 解密流程总结

``` mermaid
flowchart LR
    A[客户端 / 服务端设置 SSLKEYLOGFILE] --> B[执行请求并同时抓包 tls.pcap]
    B --> C[保存密钥日志 tls-keys.log]
    C --> D[Wireshark / tshark 加载密钥日志]
    D --> E[解密出 HTTP/2 gRPC 等应用数据]
```

图中：密钥日志与 pcap 配对使用；同一个会话的 `client_random` 把它们对应起来，Wireshark 据此解密该会话的记录。

## Wireshark 排错要点

1.  **看不到解密**：密钥日志没有记录该会话（程序不支持 / 环境变量没传到进程）；抓包不完整**缺少握手**（要从连接建立开始抓）；
2.  **QUIC / HTTP/3** 同样可以用 `SSLKEYLOGFILE` 解密，过滤 `quic`；若浏览器走 QUIC，可先禁用
    QUIC 让它回退到 HTTP/2 以便分析；
3.  **TLS 会话恢复**：恢复的会话密钥衍生自旧会话，日志中要有对应的记录；
4.  **TCP 重组**：开启 `tcp.desegment_tcp_streams` 与
    `tls.desegment_ssl_records`；
5.  过滤器：`tls.handshake.type==1`、`http2`、`tls.alert_message`、`http.request`；
6.  导出：File → Export Objects → HTTP；Follow → TLS Stream。

## 安全与合规

  - 密钥日志文件等同于**明文密码本**：仅在受控环境使用，用完立即删除，不要共享或提交到仓库；
  - 生产环境不要常开 `SSLKEYLOGFILE`；
  - 企业的 **TLS 检查** / 解密网关属于中间人，需要明确的政策、告知与合规评估；
  - 不要对他人流量解密。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
  - [TLS 1.3](https://junxnone.github.io/xwiki/#/0644_Network_TLS13)
  - [解读抓包
    握手与重传](https://junxnone.github.io/xwiki/#/0661_Network_Capture_Reading)

## Reference

  - [Wireshark - TLS wiki](https://wiki.wireshark.org/TLS)
  - [NSS Key Log
    Format](https://www.ietf.org/archive/id/draft-thomson-tls-keylogfile-00.html)
  - [mitmproxy Documentation](https://docs.mitmproxy.org/stable/)
  - [eCapture](https://github.com/gojue/ecapture)
