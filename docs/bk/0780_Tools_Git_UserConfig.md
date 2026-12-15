-----

| Title     | Tools Git UserConfig                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:05Z`                               |
| Updated @ | `2026-12-15T09:59:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/780) |

-----

# 用户名与邮箱配置

每个 Git 提交都会记录作者（author）和提交者（committer）的姓名与邮箱。这两项必须在首次提交前配置，否则 Git
会提示或使用不准确的猜测值。

## 三个配置层级

| 层级  | 参数            | 文件               | 作用范围      |
| --- | ------------- | ---------------- | --------- |
| 系统级 | `--system`    | `/etc/gitconfig` | 本机所有用户    |
| 用户级 | `--global`    | `~/.gitconfig`   | 当前用户的所有仓库 |
| 仓库级 | `--local`（默认） | `.git/config`    | 当前仓库      |

优先级：**仓库级 \> 用户级 \> 系统级**，后者被前者覆盖。

## 设置

``` bash
# 全局默认身份
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"

# 只对当前仓库使用公司邮箱
cd work-repo
git config user.email "me@company.com"
```

## 查看

``` bash
git config user.email                 # 当前生效的值
git config --list --show-origin       # 所有配置及其来源文件
git config --global --list
```

`--show-origin` 在排查“为什么用了这个邮箱”时最有用。

## 与 GitHub 的关系

GitHub 按**提交邮箱**把提交归属到账号：

  - 邮箱需在账号设置中已验证，提交才会显示头像并计入贡献图。
  - 不想暴露真实邮箱，可使用 GitHub 提供的 `ID+username@users.noreply.github.com`。

## 常见问题

  - 提交后发现邮箱写错：最近一次提交用 `git commit --amend --reset-author`，批量修正见
    [提交者信息批量修正](0849_Tools_Git_FixAuthor.md)。
  - 一台机器多个身份：用 [includeIf](0784_Tools_Git_IncludeIf.md) 按目录自动切换。

## Reference

  - [git-config](https://git-scm.com/docs/git-config)
  - [Pro Git - First-Time Git
    Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)
