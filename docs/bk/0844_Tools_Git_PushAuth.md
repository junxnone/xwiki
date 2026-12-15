-----

| Title     | Tools Git PushAuth                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:54Z`                               |
| Updated @ | `2026-12-15T10:01:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/844) |

-----

# 推送失败与认证问题

推送或拉取失败，很多时候是**认证或权限**问题，而不是 Git 本身的问题。根据错误信息可以快速定位。

## HTTPS 认证失败

    remote: Support for password authentication was removed on August 13, 2021.
    fatal: Authentication failed for 'https://github.com/org/repo.git/'

  - GitHub 不再接受账号密码，需使用 [Personal Access
    Token](0307_Tools_Github_Token.md) 作为密码，或使用浏览器 OAuth（Git Credential
    Manager）。
  - 令牌没有 `repo`（或细粒度权限中的 Contents: write）范围。
  - 组织启用了 SAML SSO，令牌需要单独授权给该组织。
  - 令牌过期或被撤销。
  - 本地缓存了**旧的凭据**：

<!-- end list -->

``` bash
git credential reject <<EOF
protocol=https
host=github.com
EOF
```

Windows 可在“凭据管理器”中删除 `git:https://github.com`，见
[凭据管理](0783_Tools_Git_Credential.md)。

## SSH 认证失败

    git@github.com: Permission denied (publickey).
    fatal: Could not read from remote repository.

排查步骤：

``` bash
ssh -T git@github.com            # 测试连接；成功会显示 "Hi <user>!"
ssh -vT git@github.com           # 详细日志，看使用了哪个密钥
ssh-add -l                       # 查看 ssh-agent 中已加载的密钥
ssh-add ~/.ssh/id_ed25519        # 加载密钥
```

常见原因：

| 原因            | 处理                                                                                 |
| ------------- | ---------------------------------------------------------------------------------- |
| 公钥没有添加到账号     | 在 GitHub 设置中添加，见 [SSH Key](0123_Tools_Github_SSHKey.md)                            |
| 使用了错误的密钥（多账号） | 在 `~/.ssh/config` 为不同 Host 指定 `IdentityFile`，见 [多账号切换](0329_Tools_Github_多账号切换.md) |
| 私钥权限过宽        | `chmod 600 ~/.ssh/id_ed25519`                                                      |
| ssh-agent 未运行 | `eval "$(ssh-agent -s)"`                                                           |
| 公司防火墙封了 22 端口 | 使用 `ssh.github.com:443`，见下                                                         |

22 端口不可用时，改用 443：

    # ~/.ssh/config
    Host github.com
      Hostname ssh.github.com
      Port 443
      User git

## 权限问题

    remote: Permission to org/repo.git denied to someuser.
    fatal: unable to access ... The requested URL returned error: 403

  - 账号对仓库没有**写权限**：联系管理员，或 fork 后提 PR，见 [Fork 与 Pull Request
    模型](0811_Tools_Git_ForkPR.md)。
  - 登录了错误的账号：`git remote -v` 与 `ssh -T` 检查当前身份。
  - 分支保护禁止直接推送：见 [拒绝推送](0843_Tools_Git_RejectedPush.md)。

## 网络与代理

    fatal: unable to access '...': Failed to connect to github.com port 443
    fatal: unable to access '...': SSL certificate problem
    OpenSSL SSL_read: Connection was reset

  - 配置代理：见 [Git 代理](0113_Tools_Git_config_proxy.md)。
  - 公司网络做 HTTPS 中间人检查，导致证书校验失败：把公司根证书加入信任：`git config --global
    http.sslCAInfo <ca.pem>`（不要关闭 `http.sslVerify`）。
  - 大仓库超时：`git config --global http.postBuffer 524288000`，或改用 SSH。

## 其他常见错误

| 错误                                                | 说明                                      |
| ------------------------------------------------- | --------------------------------------- |
| `repository not found`                            | URL 错误，或无权访问私有仓库（GitHub 为避免泄露仓库存在也这样提示） |
| `src refspec main does not match any`             | 本地没有该分支，或还没有任何提交                        |
| `The remote end hung up unexpectedly`             | 推送过大或网络断开                               |
| `file exceeds GitHub's file size limit of 100 MB` | 见 [清理大文件](0838_Tools_Git_LargeFiles.md) |

## 调试技巧

``` bash
GIT_TRACE=1 GIT_CURL_VERBOSE=1 git push        # HTTPS 详细日志
GIT_SSH_COMMAND="ssh -v" git push              # SSH 详细日志
```

协议层面的说明见 [传输协议](0834_Tools_Git_Protocol.md)。

## Reference

  - [GitHub - Troubleshooting
    SSH](https://docs.github.com/en/authentication/troubleshooting-ssh)
  - [GitHub - Authenticating with the command
    line](https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories)
