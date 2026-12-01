-----

| Title     | Network Curl Wget                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:27Z`                               |
| Updated @ | `2026-12-01T14:36:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/656) |

-----

# curl 与 wget

`curl` 和 `wget` 是 Linux 命令行下最常用的**网络请求 / 下载工具**。区别：`wget`
擅长**下载**（递归、断点续传、镜像）；`curl` 擅长**与各种协议交互**（HTTP
调试、API 调用、上传），是排查 HTTP / TLS / 代理问题的首选。HTTP 协议本身见
[HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)。

## 选择

| 需求                         | curl                               | wget                  |
| -------------------------- | ---------------------------------- | --------------------- |
| 调试 HTTP 请求与响应头             | **强**（`-v`、`-i`、`-w`）              | 一般                    |
| 调用 REST API（POST/PUT/JSON） | **强**                              | 可以（`--post-data`），不方便 |
| 下载大文件、断点续传                 | 可以（`-C -`）                         | **强**（`-c`）           |
| 递归抓取 / 镜像站点                | 不支持                                | **强**（`-r`、`-m`）      |
| 协议数量                       | 20+（HTTP、FTP、SFTP、SMTP、IMAP、MQTT…） | HTTP / HTTPS / FTP    |
| 库                          | `libcurl` 被各语言广泛使用                 | 无                     |
| 默认输出                       | 标准输出                               | 保存成文件                 |

表中三列：需求、curl、wget。

## curl 常用选项

``` bash
curl https://example.com                       # GET，输出到屏幕
curl -o out.html https://example.com           # 保存为指定文件；-O 使用远程文件名
curl -L https://example.com                    # 跟随重定向
curl -I https://example.com                    # 只取响应头（HEAD）
curl -i https://example.com                    # 响应头 + 正文
curl -v https://example.com                    # 详细：请求/响应头、TLS 握手、连接信息（> 发出，< 收到，* 说明）
curl -s -S https://example.com                 # -s 安静不显示进度，-S 出错时仍显示错误
curl -f https://example.com/x                  # -f：HTTP 4xx/5xx 时失败退出（脚本里常用，返回码 22）
curl --fail-with-body ...                      # 失败时仍打印响应体
```

### 发送数据

``` bash
curl -X POST https://api.example.com/users -H 'Content-Type: application/json' -d '{"name":"alice"}'
curl --json '{"name":"alice"}' https://api.example.com/users            # 新版本：自动加 JSON 头
curl -d 'a=1&b=2' https://example.com/form                               # application/x-www-form-urlencoded
curl --data-urlencode 'q=hello world' https://example.com/search
curl -F 'file=@photo.jpg' -F 'title=hi' https://example.com/upload       # multipart/form-data 上传
curl -T backup.tar.gz https://example.com/upload/                        # PUT 上传
curl -H 'Authorization: Bearer TOKEN' https://api.example.com/me
curl -u user:pass https://example.com/               # Basic 认证（密码会进 shell 历史，更安全用 --netrc 或 -K）
curl -b 'sid=abc' -c jar.txt https://example.com/    # 发送 / 保存 Cookie
curl -A 'MyAgent/1.0' -e 'https://ref.example/' https://example.com/
```

### 下载与进度

``` bash
curl -C - -O https://example.com/big.iso            # 断点续传
curl --limit-rate 1m -O https://example.com/big.iso
curl --retry 5 --retry-delay 2 --retry-connrefused -O https://...
curl -Z -O https://a/1 -O https://a/2               # 并行下载
curl --compressed https://example.com/              # 请求并自动解压 gzip/br
```

## 测量各阶段耗时

`-w`（write-out）可以输出详细的计时变量，排查"慢在哪一步"：

``` bash
curl -o /dev/null -s -w '\
dns:      %{time_namelookup}\n\
connect:  %{time_connect}\n\
tls:      %{time_appconnect}\n\
pretransfer: %{time_pretransfer}\n\
ttfb:     %{time_starttransfer}\n\
total:    %{time_total}\n\
http:     %{http_code}  version: %{http_version}  size: %{size_download}  speed: %{speed_download}\n\
ip:       %{remote_ip}:%{remote_port}\n' https://example.com
```

字段含义（均为从开始累计的秒数）：

| 字段                   | 含义             | 偏大说明       |
| -------------------- | -------------- | ---------- |
| `time_namelookup`    | DNS 解析完成       | DNS 慢      |
| `time_connect`       | TCP 连接建立       | 网络往返慢、握手丢包 |
| `time_appconnect`    | TLS 握手完成       | 证书 / TLS 慢 |
| `time_starttransfer` | 收到第一个字节 (TTFB) | **服务端处理慢** |
| `time_total`         | 全部完成           | 下载带宽 / 内容大 |

表中三列：字段、含义、偏大说明。各阶段相减得到每个阶段的耗时。

## 调试 TLS、代理与 DNS

``` bash
curl -v https://example.com 2>&1 | grep -E "TLS|SSL|subject|issuer|expire|ALPN|HTTP/"
curl --tlsv1.2 --tls-max 1.2 https://example.com        # 限定 TLS 版本
curl --http1.1 / --http2 / --http3 https://example.com   # 指定 HTTP 版本
curl --cacert ca.pem --cert client.crt --key client.key https://mtls.example.com     # mTLS
curl -k https://self-signed.example.com                  # 跳过证书验证（仅测试，不要用于生产）
curl --resolve example.com:443:203.0.113.10 https://example.com/     # 绕过 DNS，直接指定 IP（测试某台后端 / CDN 节点）
curl --connect-to example.com:443:backend.internal:8443 https://example.com/
curl -x http://proxy:8080 https://example.com            # HTTP 代理；--socks5-hostname 127.0.0.1:1080 走 SOCKS5
curl --noproxy '*' https://example.com                   # 忽略环境变量中的代理
curl --interface eth1 https://example.com                # 指定出口网卡 / 源 IP
curl --doh-url https://cloudflare-dns.com/dns-query https://example.com
```

`--resolve` 是最实用的技巧之一：上线前直连新机器、测试 SNI/虚拟主机、对比不同 CDN 节点，而不用改 hosts。

## 退出码与脚本

``` bash
curl -fsS --max-time 10 --retry 3 https://api.example.com/health || echo "健康检查失败，退出码 $?"
# 常见退出码：6 无法解析域名；7 连接失败；22 HTTP 错误（-f）；28 超时；35 TLS 握手错误；51/60 证书验证失败
```

`--connect-timeout`（连接超时）与 `--max-time`（总时间上限）要分别设置；脚本里始终加超时。

## wget

``` bash
wget https://example.com/file.zip                     # 下载到当前目录
wget -O out.zip https://example.com/file.zip          # 指定文件名
wget -c https://example.com/big.iso                   # 断点续传
wget -q -O - https://example.com/ | head               # 静默并输出到标准输出
wget --spider https://example.com/                     # 只检查 URL 是否存在，不下载
wget -r -np -k -p https://example.com/docs/            # 递归下载：-np 不上溯，-k 转换链接，-p 下载页面所需资源
wget -m https://example.com/                           # 镜像站点
wget --limit-rate=1m -t 5 -T 15 https://...            # 限速、重试次数、超时
wget -i urls.txt                                       # 批量
wget --header='Authorization: Bearer X' --user-agent='MyAgent' https://...
wget --no-check-certificate https://...                # 跳过证书验证（慎用）
wget --post-data='a=1&b=2' https://example.com/form
wget -b https://example.com/big.iso                    # 后台下载，日志在 wget-log
```

## 常见问题

1.  **`curl: (60) SSL certificate problem`**：证书链不完整 / 根证书缺失 / 企业 TLS
    检查，见
    [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)；
2.  **curl 能通、浏览器不能**（或反过来）：Cookie、User-Agent、HTTP/2、SNI、代理设置差异；
3.  **下载不完整**：用 `-C -` / `wget -c`；校验哈希（见
    [哈希与数字签名](https://junxnone.github.io/xwiki/#/0640_Network_Hash_Signature)）；
4.  **重定向循环**：`curl -L --max-redirs 5 -v` 看每一跳；
5.  **密码泄露**：不要在命令行写密码（`ps` 和 history 可见），用 `--netrc`、环境变量、`-K config`；
6.  **IPv6 慢**：`-4` / `-6` 对比。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [HTTP 方法 状态码
    报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)
  - [nc 与
    socat](https://junxnone.github.io/xwiki/#/0657_Network_Nc_Socat)
  - [HTTP
    客户端库](https://junxnone.github.io/xwiki/#/0691_Network_HTTP_Client)

## Reference

  - [curl - everything curl](https://everything.curl.dev/)
  - [curl manpage](https://curl.se/docs/manpage.html)
  - [GNU Wget
    Manual](https://www.gnu.org/software/wget/manual/wget.html)
