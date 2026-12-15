-----

| Title     | Tools Git BranchNaming                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:39Z`                               |
| Updated @ | `2026-12-15T10:00:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/799) |

-----

# 分支命名与管理

分支在 Git
中只是一个指向提交的轻量指针，创建和切换几乎没有成本。因此团队需要的不是“少建分支”，而是一套**易读、易清理**的命名与生命周期约定。

## 命名规范

常见做法是 `类型/简短描述`，用小写字母和连字符：

| 前缀                 | 用途     | 示例                         |
| ------------------ | ------ | -------------------------- |
| `feature/`         | 新功能    | `feature/login-oauth`      |
| `fix/` 或 `bugfix/` | 缺陷修复   | `fix/null-pointer-on-save` |
| `hotfix/`          | 线上紧急修复 | `hotfix/payment-timeout`   |
| `release/`         | 发布准备   | `release/1.4`              |
| `chore/`、`docs/`   | 杂项、文档  | `docs/update-readme`       |

加上 issue 编号便于追溯：`feature/123-oauth-login`。

## Git 对分支名的限制

  - 不能包含空格、`~`、`^`、`:`、`?`、`*`、`[`、`\`。
  - 不能以 `/` 结尾、以 `.` 开头，不能包含 `..` 和 `@{`。
  - `a/b` 与 `a` 不能同时存在，因为分支以文件形式存放在 `refs/heads/` 下，`a` 既不能是文件又是目录。
  - 在不区分大小写的系统上避免仅大小写不同的分支名。

检查名称是否合法：`git check-ref-format --branch <name>`。

## 常用管理命令

``` bash
git branch                       # 本地分支
git branch -a                    # 含远程跟踪分支
git branch -vv                   # 显示跟踪的远程分支及领先/落后数
git branch -m old new            # 重命名
git branch --show-current        # 当前分支
git switch -c feature/foo        # 创建并切换
git branch --contains <sha>      # 哪些分支包含某提交
git branch --merged main         # 已合并到 main 的分支
```

重命名默认分支：

``` bash
git branch -m master main
git push -u origin main
# 之后在托管平台上将默认分支改为 main，并删除远程 master
```

## 分支生命周期

1.  从最新的主干创建分支。
2.  保持**短寿命**，经常同步主干，避免合并时大面积冲突。
3.  合并后立即删除，见 [删除与清理分支](0801_Tools_Git_BranchCleanup.md)。
4.  长期存在的分支（`main`、`develop`、`release/*`）配置保护规则，见
    [分支保护与代码所有者](0813_Tools_Git_Codeowners.md)。

## 与工作流的关系

分支模型选择见 [Git Flow](0467_Tools_Git_Flow.md)、[GitHub
Flow](0810_Tools_Git_GithubFlow.md) 与 [Trunk Based
Development](0468_Tools_Git_TrunkBased.md)。基础命令见
[branch](0115_Tools_Git_branch.md)。

## Reference

  - [Pro Git - Branch
    Management](https://git-scm.com/book/en/v2/Git-Branching-Branch-Management)
  - [git-check-ref-format](https://git-scm.com/docs/git-check-ref-format)
