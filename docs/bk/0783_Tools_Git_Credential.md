-----

| Title     | Tools Git Credential                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:11Z`                               |
| Updated @ | `2026-12-15T09:59:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/783) |

-----

# 凭据管理 credential helper

通过 HTTPS 访问远程仓库需要用户名和密码（现在多为访问令牌）。credential helper
负责**缓存或安全存储**这些凭据，避免每次 push/pull 都输入。

## 工作原理

当 Git 需要凭据时，依次询问配置的 helper：

    git push ──> credential helper ──有──> 直接使用
                         │
                        无 ──> 提示输入 ──> 成功后让 helper 保存

helper 支持三个动作：`get`（取）、`store`（存）、`erase`（认证失败时删除）。

## 常见 helper

| helper         | 平台                      | 行为                                        |
| -------------- | ----------------------- | ----------------------------------------- |
| `cache`        | Linux / macOS           | 内存缓存，默认 15 分钟                             |
| `store`        | 全平台                     | **明文**保存到 `~/.git-credentials`            |
| `osxkeychain`  | macOS                   | 钥匙串                                       |
| `manager`（GCM） | Windows / macOS / Linux | Git Credential Manager，系统安全存储，支持浏览器 OAuth |
| `libsecret`    | Linux                   | GNOME 密钥环                                 |

## 配置

``` bash
# Windows / 跨平台推荐
git config --global credential.helper manager

# 内存缓存一小时
git config --global credential.helper 'cache --timeout=3600'

# 明文存储（不推荐）
git config --global credential.helper store
```

按主机区分：

``` bash
git config --global credential.https://github.com.username your-name
git config --global credential.https://gitlab.company.com.helper manager
```

## 清除错误凭据

密码或令牌更换后，保存的旧凭据会导致认证失败，需要清除：

``` bash
printf "protocol=https\nhost=github.com\n\n" | git credential reject
```

Windows 也可以在“控制面板 → 凭据管理器 → Windows 凭据”中删除 `git:https://github.com` 条目。

## 与令牌、SSH 的关系

  - GitHub 已不再接受账号密码，HTTPS 需使用 [Personal Access
    Token](0307_Tools_Github_Token.md)。
  - 使用 SSH 则不需要 credential helper，见 [SSH
    Key](0123_Tools_Github_SSHKey.md)。

## Reference

  - [Pro Git - Credential
    Storage](https://git-scm.com/book/en/v2/Git-Tools-Credential-Storage)
  - [Git Credential
    Manager](https://github.com/git-ecosystem/git-credential-manager)
