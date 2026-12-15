-----

| Title     | Tools Git Protocol                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:26Z`                               |
| Updated @ | `2026-12-15T10:01:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/834) |

-----

# 传输协议 http ssh git

Git 在本地与远程仓库之间传输对象时，可以使用多种协议。协议决定了**认证方式、速度、防火墙友好度**和可用的功能。

## 协议一览

| 协议            | URL 形式                       | 认证               | 特点                      |
| ------------- | ---------------------------- | ---------------- | ----------------------- |
| Smart HTTP(S) | `https://host/org/repo.git`  | 用户名 + 令牌 / OAuth | 穿透防火墙最容易，最常用            |
| SSH           | `git@host:org/repo.git`      | SSH 密钥           | 认证安全，免输入口令              |
| git://        | `git://host/org/repo.git`    | 无                | 速度最快，**无认证、无加密**，只读公共镜像 |
| 本地            | `/path/repo.git` 或 `file://` | 文件权限             | 同机器克隆、备份                |
| Dumb HTTP     | 静态文件服务器                      | 视服务器             | 过时，只能读，功能最少             |

`https://` 与 `ssh://` 是日常使用的两种；GitHub 已关闭未加密的 `git://` 协议。

## Smart 协议的工作方式

Smart 协议下，客户端与服务器上有一对配合的进程：

| 方向                       | 客户端          | 服务器            |
| ------------------------ | ------------ | -------------- |
| 下载（clone / fetch / pull） | `fetch-pack` | `upload-pack`  |
| 上传（push）                 | `send-pack`  | `receive-pack` |

以 fetch 为例，基本过程：

    1. 服务器通告：我有这些引用（分支、标签 + 哈希）
    2. 客户端回复：我想要 A、B；我已经有 X、Y
    3. 服务器计算差集，打包成一个 packfile
    4. 客户端接收并解包到本地对象库

关键点：

  - **按需打包**：服务器只发送客户端缺少的对象（利用“have”协商），所以增量 fetch 很快。
  - 传输的是 packfile，包含 delta 压缩，见 [packfile](0477_Tools_Git_packfile.md)。

## 协议版本

协议 v2（Git 2.26 起默认）改进了引用通告：客户端可以只请求需要的引用，大幅降低大仓库中每次 fetch 的开销，同时支持部分克隆的
filter 等能力。

``` bash
GIT_TRACE_PACKET=1 git ls-remote origin     # 查看协议交互
GIT_CURL_VERBOSE=1 git fetch                # HTTP 细节
```

## 选择与配置

| 场景              | 推荐                                                              |
| --------------- | --------------------------------------------------------------- |
| 公司防火墙只放行 80/443 | HTTPS                                                           |
| 频繁推送、不想每次输入凭据   | SSH，或 HTTPS + [credential helper](0783_Tools_Git_Credential.md) |
| CI 拉取代码         | HTTPS + 令牌 / 部署密钥                                               |
| 内网镜像加速          | 本地协议或 SSH                                                       |

在 URL 间切换：

``` bash
git remote set-url origin git@github.com:org/repo.git
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

最后一行让所有 `https://github.com/` 地址自动改用 SSH。

## 排障

  - 认证失败：见 [推送失败与认证问题](0844_Tools_Git_PushAuth.md)。
  - 速度慢或需要代理：见 [Git 代理](0113_Tools_Git_config_proxy.md)。
  - SSH 密钥配置：见 [SSH Key](0123_Tools_Github_SSHKey.md)。

## Reference

  - [Pro Git - Transfer
    Protocols](https://git-scm.com/book/en/v2/Git-Internals-Transfer-Protocols)
  - [gitprotocol-v2](https://git-scm.com/docs/protocol-v2)
