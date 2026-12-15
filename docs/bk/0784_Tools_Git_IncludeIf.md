-----

| Title     | Tools Git IncludeIf                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:14Z`                               |
| Updated @ | `2026-12-15T09:59:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/784) |

-----

# includeIf 多身份配置

同一台电脑常要在多个身份下工作：个人 GitHub 用个人邮箱，公司 GitLab 用公司邮箱。`includeIf`
可以按条件自动加载不同的配置文件，避免每个仓库手动设置。

## 基本用法

`~/.gitconfig`：

``` ini
[user]
    name = Your Name
    email = personal@example.com

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work

[includeIf "gitdir:~/oss/"]
    path = ~/.gitconfig-oss
```

`~/.gitconfig-work`：

``` ini
[user]
    email = me@company.com
[core]
    sshCommand = ssh -i ~/.ssh/id_work
```

位于 `~/work/` 下的所有仓库自动使用公司身份，其余使用默认个人身份。

## 条件类型

| 条件                        | 含义                       |
| ------------------------- | ------------------------ |
| `gitdir:`                 | 仓库的 `.git` 目录路径匹配（区分大小写） |
| `gitdir/i:`               | 同上，不区分大小写（Windows 推荐）    |
| `onbranch:`               | 当前分支匹配                   |
| `hasconfig:remote.*.url:` | 远程 URL 匹配（Git 2.36+）     |

按远程地址匹配很适合目录结构不规则的情况：

``` ini
[includeIf "hasconfig:remote.*.url:git@github.com:company/**"]
    path = ~/.gitconfig-work
```

## 路径写法要点

  - `gitdir:` 的路径**以 `/` 结尾**表示匹配该目录下所有仓库（等价于追加 `**`）。
  - `~` 会被展开为主目录；Windows 下写 `C:/Users/me/work/`，用正斜杠。
  - `include` 路径若是相对路径，则相对于**包含它的配置文件**。

## 验证

``` bash
cd ~/work/some-repo
git config user.email              # 应为公司邮箱
git config --show-origin --get user.email
```

`--show-origin` 会显示该值来自哪个文件。

## 与 SSH 密钥配合

不同身份通常也用不同的 SSH 密钥，可在 includeIf 的文件中通过 `core.sshCommand` 指定，或在
`~/.ssh/config` 里为不同 Host 别名分配密钥。多账号切换见
[多账号切换](0329_Tools_Github_多账号切换.md)。

## Reference

  - [git-config - Conditional
    includes](https://git-scm.com/docs/git-config#_conditional_includes)
