-----

| Title     | Network Mail SMTP IMAP                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:57Z`                               |
| Updated @ | `2026-12-01T14:19:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/638) |

-----

# SMTP IMAP 邮件协议

电子邮件系统由多个协议协作：**SMTP** 负责发送和中继，**IMAP / POP3** 负责用户从邮箱取信，**DNS** 的
MX/TXT 记录决定邮件投递到哪里及是否可信。

## 整体架构

``` mermaid
flowchart LR
    A[发件人 MUA<br/>Outlook / Thunderbird] -- "SMTP 提交 587/465" --> B[发件服务器 MSA/MTA]
    B -- "查 MX 记录<br/>SMTP 25" --> C[收件服务器 MTA]
    C --> D[(邮箱 MDA/存储)]
    D -- "IMAP 993 / POP3 995" --> E[收件人 MUA]
```

图中：用户的邮件客户端（MUA）通过 SMTP 把邮件提交给发件服务器；发件服务器查询收件域的 **MX 记录**，把邮件通过 SMTP
中继到收件服务器；邮件存入邮箱后，收件人用 IMAP 或 POP3 读取。

角色：**MUA**（邮件用户代理，客户端）、**MSA**（提交代理）、**MTA**（传输代理，Postfix、Exim、Sendmail）、**MDA**（投递代理，Dovecot
LDA）。

## SMTP：发送

端口：

| 端口  | 用途                    | 加密                             |
| --- | --------------------- | ------------------------------ |
| 25  | 服务器之间中继               | STARTTLS（机会性）；很多云厂商/运营商封锁出站 25 |
| 587 | **邮件提交**（客户端→服务器），需认证 | STARTTLS（推荐）                   |
| 465 | 隐式 TLS 提交（SMTPS）      | 连接即 TLS                        |

表中三列：端口、用途、加密。

一次 SMTP 会话（明文可读，便于理解）：

``` text
S: 220 mail.example.com ESMTP
C: EHLO client.example.org
S: 250-mail.example.com
S: 250-STARTTLS
S: 250 AUTH PLAIN LOGIN
C: STARTTLS ... （升级为 TLS 后重新 EHLO）
C: AUTH PLAIN <base64>
S: 235 Authentication successful
C: MAIL FROM:<alice@example.org>
S: 250 OK
C: RCPT TO:<bob@example.com>
S: 250 OK
C: DATA
S: 354 End data with <CR><LF>.<CR><LF>
C: From: Alice <alice@example.org>
C: To: Bob <bob@example.com>
C: Subject: Hello
C:
C: Hi Bob
C: .
S: 250 Queued as 3F4A21
C: QUIT
```

**信封与信头的区别**：`MAIL FROM`/`RCPT TO` 是**信封**（决定投递），邮件正文里的 `From:`/`To:`
是**头部**（显示给用户）。两者可以不同——这也是伪造发件人的原理，因此需要 SPF/DKIM/DMARC。

用命令行手工测试：

``` bash
openssl s_client -starttls smtp -connect smtp.example.com:587 -crlf
openssl s_client -connect smtp.example.com:465 -crlf
swaks --to bob@example.com --from alice@example.org --server smtp.example.com:587 --tls --auth LOGIN --auth-user alice
echo "body" | mail -s "subject" bob@example.com         # 本地 MTA 发信
```

## IMAP 与 POP3：收取

| 协议       | 端口                          | 模型                       | 适用        |
| -------- | --------------------------- | ------------------------ | --------- |
| **IMAP** | 143（STARTTLS）/ **993**（TLS） | 邮件**保留在服务器**，客户端同步文件夹和状态 | 多设备访问（主流） |
| POP3     | 110 / **995**               | 下载到本地（通常随后从服务器删除）        | 单设备、离线存储  |

表中四列：协议、端口、模型、适用。IMAP 支持文件夹、已读标记、服务器端搜索、IDLE（服务器推送新邮件通知）；POP3 简单但多设备同步差。

``` bash
openssl s_client -connect imap.example.com:993 -crlf
# a1 LOGIN alice password
# a2 LIST "" "*"
# a3 SELECT INBOX
# a4 FETCH 1:5 (FLAGS BODY[HEADER.FIELDS (FROM SUBJECT)])
# a5 LOGOUT
```

## DNS 与邮件

  - **MX 记录**：指定收件服务器及优先级（数值越小越优先）：

<!-- end list -->

``` bash
dig example.com MX +short                  # 10 mail1.example.com.  20 mail2.example.com.
dig example.com TXT +short                 # SPF
dig _dmarc.example.com TXT +short
dig selector1._domainkey.example.com TXT +short
dig -x 203.0.113.20 +short                 # PTR（反向解析）
```

  - **PTR**：发件 IP 的反向解析应与 HELO 名称一致，否则易被判为垃圾邮件；
  - 各 **A 记录** 指向邮件主机。

## 反垃圾与反伪造：SPF、DKIM、DMARC

| 机制        | 作用                                                                    | 记录位置                                                                  |
| --------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **SPF**   | 声明哪些 IP / 服务器**有权代表本域发邮件**；收件方检查连接 IP                                 | 域名 TXT：`v=spf1 mx include:_spf.google.com -all`                       |
| **DKIM**  | 发件服务器用**私钥对邮件签名**；收件方用 DNS 里的公钥验证内容未被篡改、确来自该域                         | `selector._domainkey` 的 TXT                                           |
| **DMARC** | 基于 SPF/DKIM 的结果与**发件人对齐**，规定失败时如何处理（none / quarantine / reject），并接收报告 | `_dmarc` 的 TXT：`v=DMARC1; p=quarantine; rua=mailto:dmarc@example.com` |
| ARC       | 转发场景保留认证结果                                                            | 邮件头                                                                   |

表中三列：机制、作用、记录位置。三者配合才能有效防止域名伪造，大型邮箱服务商对没有配置的域会退信或放入垃圾箱。

另外：**STARTTLS / MTA-STS / DANE** 强制服务器间加密传输；**TLS-RPT** 报告失败。

## 邮件格式

邮件由**头部 + 空行 + 正文**组成，正文常用 **MIME** 支持附件、HTML、多语言（`Content-Type:
multipart/mixed`，附件 Base64 编码，非 ASCII 的主题用 `=?UTF-8?B?...?=`）：

``` text
From: Alice <alice@example.org>
To: Bob <bob@example.com>
Subject: =?UTF-8?B?5L2g5aW9?=
Message-ID: <abc@example.org>
Date: Mon, 01 Dec 2026 10:00:00 +0800
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="XXX"
```

收到的邮件头中的多条 `Received:` 从下到上记录了经过的服务器，是**追踪来源与延迟**的关键。

## 自建与排错

``` bash
# Postfix 队列与日志
postqueue -p                                      # 查看队列
sudo tail -f /var/log/mail.log
postfix check; postconf -n
# 常见排错点
dig +short MX example.com; dig +short TXT example.com
nc -zv mx.example.com 25                          # 能否连到对方 25
# 在线检测：mail-tester.com、MXToolbox（黑名单、SPF/DKIM/DMARC 检查）
```

常见问题：

1.  **发信被拒 / 进垃圾箱**：缺 SPF/DKIM/DMARC、IP 在黑名单、无 PTR、无 TLS；
2.  **云服务器发不出邮件**：出站 25 被封，改用 587 的中继服务（SendGrid、SES 等）；
3.  **Connection timed out**：防火墙或对方拒绝；
4.  **认证失败**：多数服务商要求使用**应用专用密码**，而非登录密码；
5.  **邮件延迟**：对方灰名单（greylisting）要求稍后重试，或队列积压；
6.  **开放中继（open relay）**：必须要求认证，否则会被滥用并被拉黑。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [DNS
    解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)
  - [TLS
    握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
  - [哈希与数字签名](https://junxnone.github.io/xwiki/#/0640_Network_Hash_Signature)

## Reference

  - [RFC 5321 - SMTP](https://www.rfc-editor.org/rfc/rfc5321)
  - [RFC 9051 - IMAP4rev2](https://www.rfc-editor.org/rfc/rfc9051)
  - [RFC 7208 - SPF](https://www.rfc-editor.org/rfc/rfc7208) / [RFC 6376
    - DKIM](https://www.rfc-editor.org/rfc/rfc6376) / [RFC 7489 -
    DMARC](https://www.rfc-editor.org/rfc/rfc7489)
  - [Postfix Documentation](https://www.postfix.org/documentation.html)
