-----

| Title     | Tools Git ForkPR                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:06Z`                               |
| Updated @ | `2026-12-15T10:00:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/811) |

-----

# Fork 与 Pull Request 模型

当你**没有目标仓库的写权限**时（典型的开源项目），贡献代码的方式是：fork 一份到自己账号下，在 fork 里开发，然后向原仓库提交
Pull Request（PR）。

## 角色与仓库

| 名称         | 含义           |
| ---------- | ------------ |
| `upstream` | 原始仓库（项目维护者的） |
| `origin`   | 你 fork 出来的仓库 |
| 本地克隆       | 你电脑上的副本      |

    upstream (project/repo)
       │ fork
       ▼
    origin (you/repo) <── push ── 本地克隆
       │
       └── Pull Request ──> upstream

## 完整流程

``` bash
# 1. 在网页上 fork，然后克隆自己的 fork
git clone git@github.com:you/repo.git
cd repo
git remote add upstream https://github.com/project/repo.git

# 2. 同步上游最新代码
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main

# 3. 在新分支上开发
git switch -c fix/typo-in-docs
# ... 修改、提交 ...
git push -u origin fix/typo-in-docs

# 4. 在 GitHub 上从该分支向 upstream/main 发起 Pull Request
```

## PR 被要求修改

直接在同一分支上追加提交并推送，PR 会自动更新：

``` bash
git commit -am "Address review comments"
git push
```

维护者要求整理提交时，可以 `rebase -i` 后 `git push --force-with-lease`。

## 保持分支与上游同步

``` bash
git fetch upstream
git rebase upstream/main
git push --force-with-lease
```

GitHub 的 PR 页面也提供 “Update branch” 按钮。

## 贡献前的准备

  - 阅读项目的 `CONTRIBUTING.md`、行为准则与 PR 模板。
  - 先开 issue 讨论较大的改动，避免白做。
  - 保持改动小而聚焦，写清楚变更说明，见 [Pull Request
    最佳实践](0817_Tools_Git_PRPractice.md)。

## 相关内容

  - [Pull Requests](0301_Tools_Github_PullRequests.md) 的基本操作。
  - [fork 别人的 fork](0267_Tools_Github_forkfork.md)。

## Reference

  - [GitHub - Fork a
    repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
  - [Pro Git - Contributing to a
    Project](https://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project)
