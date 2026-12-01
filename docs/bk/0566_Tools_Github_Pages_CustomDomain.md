-----

| Title     | Tools Github Pages CustomDomain                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:33:20Z`                               |
| Updated @ | `2026-12-01T01:33:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/566) |

-----

# 自定义域名

[GitHub Pages](0126_Tools_Github_Pages.md) 默认地址是
`https://<用户名>.github.io/<仓库>/`。想用自己的域名（如
`docs.example.com`），需要完成**DNS 解析**与**GitHub 仓库设置**，并启用
**HTTPS**。本文说明各类域名的配置、证书与排错。

## 总体流程

``` mermaid
flowchart LR
    U["用户访问 docs example com"] --> D["DNS 解析 CNAME 指向 user github io"]
    D --> G["GitHub Pages 服务器 按 Host 头找到仓库站点"]
    G --> T["自动签发 Let's Encrypt 证书 提供 HTTPS"]
    R["仓库设置 Pages Custom domain 与 CNAME 文件"] --> G
```

图中：用户访问自定义域名，**DNS** 先把域名指向 GitHub Pages 的服务器；GitHub 根据请求里的域名（Host
头）查到对应仓库的站点；仓库里的 **CNAME 文件/设置**声明了"这个域名属于我"，GitHub
随后自动申请证书提供 HTTPS。

## 域名类型与 DNS 记录

| 类型               | 例子                                   | DNS 记录                                                         |
| ---------------- | ------------------------------------ | -------------------------------------------------------------- |
| **子域名**（推荐）      | `docs.example.com`、`www.example.com` | `CNAME` → `<用户名>.github.io`（**不含仓库名**）                         |
| **顶级/根域名（apex）** | `example.com`                        | `A` 记录指向 GitHub 的 4 个 IP，或 `ALIAS`/`ANAME` 到 `<用户名>.github.io` |
| apex IPv6        | `example.com`                        | `AAAA` 记录                                                      |
| **通配**           | `*.example.com`                      | 不支持通配证书；每个子域名单独配置                                              |

``` text
# DNS（以子域名为例）
docs.example.com.   CNAME   alice.github.io.

# DNS（根域名，A 记录；IP 以官方文档为准，目前为 185.199.108.153 / .109.153 / .110.153 / .111.153）
example.com.        A       185.199.108.153
example.com.        A       185.199.109.153
example.com.        A       185.199.110.153
example.com.        A       185.199.111.153
example.com.        AAAA    2606:50c0:8000::153   （另有 8001/8002/8003 三个）
www.example.com.    CNAME   alice.github.io.      # 让 www 也可访问并重定向到根域名
```

``` bash
dig docs.example.com +noall +answer                   # 检查 DNS 解析
dig example.com A +short
nslookup -type=CNAME docs.example.com                 # 见 DNS 配置与 dig
```

DNS 工具见 [DNS 配置与
dig](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)，生效时间取决于
TTL，通常几分钟到 24 小时。

## 仓库设置

**方法 A：网页设置**（GitHub Pages 从分支发布时）：

``` text
仓库 → Settings → Pages → Custom domain → 填 docs.example.com → Save
等待 "DNS check successful"，勾选 "Enforce HTTPS"
```

**方法 B：CNAME 文件**（分支发布方式）：在**发布目录根**放一个名为 `CNAME` 的文件，内容只有一行域名：

``` text
docs.example.com
```

站点生成器要确保构建产物里保留该文件：

| 工具                    | 做法                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **docsify**           | 把 `CNAME` 放在 `docs/` 根目录（发布目录），见 [docsify](0130_Tools_Github_Pages_docsify.md)                                                 |
| **Jekyll**            | 放在站点根，自动复制，见 [jekyll](0129_Tools_Github_Pages_jekyll.md)                                                                       |
| **MkDocs**            | `docs/CNAME` 会被复制到 `site/`，见 [MkDocs](0565_Doc_Tools_MkDocs.md)                                                                |
| **Hugo**              | `static/CNAME`，见 [Hugo](0567_Tools_Github_Pages_Hugo.md)                                                                       |
| **VitePress**         | `docs/public/CNAME`，见 [VitePress](0568_Tools_Github_Pages_VitePress.md)                                                        |
| **GitHub Actions 部署** | 自定义域名在 Settings 里设置，**不依赖 CNAME 文件**；`cname:` 参数用于 peaceiris/actions-gh-pages，见 [GitHub Actions](0122_Tools_Github_actions.md) |

站点生成器把构建产物推到 `gh-pages` 分支时，**每次推送会清空分支**，CNAME
文件必须由构建生成/复制，否则域名设置会丢失（这是常见问题）。

## HTTPS

  - GitHub 为自定义域名**自动签发并续期 Let's Encrypt 证书**；DNS 配置正确后一般 **15 分钟到 1
    小时**内可勾选 **Enforce HTTPS**；
  - 勾选后 HTTP 自动跳转 HTTPS；
  - 如果 *Enforce HTTPS* 灰色不可选：DNS 尚未生效、存在冲突的 `A/AAAA/CNAME` 记录、CAA 记录不允许
    Let's Encrypt（需添加 `0 issue "letsencrypt.org"`）、域名已被他人验证；
  - 使用 **Cloudflare 等 CDN 代理**时，SSL 模式要选 **Full**（不要
    Flexible），否则会重定向循环；仅 DNS 灰云最稳定。

<!-- end list -->

``` bash
curl -I https://docs.example.com                      # 检查证书与响应头
openssl s_client -connect docs.example.com:443 -servername docs.example.com </dev/null | openssl x509 -noout -issuer -dates
```

openssl 与证书相关见 [GitHub 概览](0259_Tools_Github.md) 的安全部分；Pages 调试方法见
[Pages 调试](0266_Tools_Github_Pages_Debug.md)。

## 域名验证（防接管）

为防止他人劫持你的子域名（"悬空 DNS"），GitHub 提供 **域名验证**：

``` text
GitHub 账号/组织 Settings → Pages → Add a domain → 得到 TXT 记录：
_github-pages-challenge-<用户名>.example.com   TXT   "xxxxxxxx"
添加到 DNS，验证后，该域名只能由你的账号使用
```

不再使用 Pages 的域名，应**删除对应 CNAME 记录**，避免被他人在 GitHub 上申请同名域名而接管。

## 项目站点 与 用户站点

| 站点类型                         | 默认地址                           | 使用自定义域名后                                                                               |
| ---------------------------- | ------------------------------ | -------------------------------------------------------------------------------------- |
| 用户/组织站点（仓库 `user.github.io`） | `https://user.github.io/`      | 域名直接指向根 `https://docs.example.com/`                                                    |
| 项目站点（任意仓库）                   | `https://user.github.io/repo/` | 一个域名对应**一个**项目；`https://docs.example.com/`（路径变为根）；原路径 `user.github.io/repo` 会重定向到自定义域名 |

一个账号下多个项目可使用不同子域名（`a.example.com`、`b.example.com`），或把项目放在同一域名的子路径（需反向代理/用户站点承载）。

## 排错

| 现象                                                | 原因与处理                                                                                                                                         |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 访问显示 **404 There isn't a GitHub Pages site here** | DNS 指到 GitHub 但仓库未配置该域名；设置 Custom domain 或检查 CNAME 文件                                                                                         |
| `Domain's DNS record could not be retrieved`      | DNS 未生效、记录错误；`dig` 检查，等待 TTL                                                                                                                  |
| `Domain is already taken`                         | 其他仓库/账号占用了该域名；移除或完成验证                                                                                                                         |
| **Enforce HTTPS 不可用**                             | DNS 冲突、CAA 限制、证书未签发；删除多余记录，等待数小时，取消并重新保存域名触发重新签发                                                                                              |
| 每次部署后域名丢失                                         | 构建产物缺少 CNAME；加入静态资源目录                                                                                                                         |
| 站点样式/资源 404                                       | 自定义域名后站点在根路径，**资源引用使用相对路径**；`baseUrl`/`site_url` 配置要对应，见 [MkDocs](0565_Doc_Tools_MkDocs.md)、[VitePress](0568_Tools_Github_Pages_VitePress.md) |
| `www` 与根域名都要可用                                    | 配 apex A 记录 + `www` CNAME；GitHub 自动重定向到你设置的主域名                                                                                                |
| 邮箱不能用                                             | 根域名的 MX 记录要另外配置，不影响 Pages                                                                                                                     |

## 其他托管的自定义域名

Netlify、Vercel、Cloudflare Pages 同样是 **CNAME/ALIAS + 平台设置 +
自动证书**，流程相同；国内访问可参考 [Pages
镜像](0128_Tools_Github_Pages_Mirror.md)。

## 常见问题

1.  **能用多个域名吗**：一个 Pages 站点只能设置一个自定义域名；其他域名在 DNS/CDN 层做重定向。
2.  **用根域名还是子域名**：**子域名更推荐**（`CNAME` 简单、可享受 GitHub CDN 的 IP 变化与 DDoS
    防护）；根域名需 A 记录（IP 可能变化，关注官方公告）。
3.  **更换仓库/迁移站点**：先在新仓库设置域名，再移除旧的，避免 DNS 与设置不同步造成下线。
4.  **想强制 HTTPS 与 `www`**：设置主域名，另一个自动重定向。
5.  **域名需要备案**：在中国大陆用国内服务器才需备案；GitHub Pages 域名解析到国外服务，一般无需备案但访问速度受限。

## 相关文章

  - [GitHub Pages](0126_Tools_Github_Pages.md)
  - [Pages 调试](0266_Tools_Github_Pages_Debug.md)
  - [Hugo](0567_Tools_Github_Pages_Hugo.md)
  - [MkDocs](0565_Doc_Tools_MkDocs.md)
