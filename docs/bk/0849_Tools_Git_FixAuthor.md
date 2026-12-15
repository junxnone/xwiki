-----

| Title     | Tools Git FixAuthor                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:50:03Z`                               |
| Updated @ | `2026-12-15T10:01:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/849) |

-----

# 提交者信息批量修正

提交里的作者姓名或邮箱写错了（比如用错了公司邮箱、默认的
`user@localhost`），需要修正。方法取决于要修正**几个提交**，以及**历史是否已共享**。

## 先确认问题

``` bash
git log --format='%h %an <%ae> | %cn <%ce>' | head
git shortlog -sne --all                  # 按作者统计，查找异常的名字/邮箱
```

Git 区分 **author**（写代码的人）和 **committer**（提交到仓库的人），变基、cherry-pick、amend
会改变 committer。

## 只改最近一个提交

``` bash
git commit --amend --reset-author --no-edit
git commit --amend --author="Name <mail@example.com>" --no-edit
```

## 改最近的几个提交

``` bash
git rebase -r <基点> --exec 'git commit --amend --reset-author --no-edit'
```

例如修正最近 5 个：`git rebase -r HEAD~5 --exec 'git commit --amend
--reset-author --no-edit'`。它先配置好正确的 `user.name` 和
`user.email`，再逐个重写这些提交。

## 批量修正整个仓库：git filter-repo + mailmap

建立 `mailmap.txt`，格式：

    正确姓名 <正确邮箱> <旧邮箱>
    正确姓名 <正确邮箱> 旧姓名 <旧邮箱>

例如：

    Alice Wang <alice@company.com> <alice@localhost>
    Alice Wang <alice@company.com> Alice <alice@old-corp.com>

执行：

``` bash
git clone --mirror git@github.com:org/repo.git
cd repo.git
git filter-repo --mailmap ../mailmap.txt
git push --force --all
git push --force --tags
```

`filter-repo` 用法见 [filter-repo 改写历史](0807_Tools_Git_FilterRepo.md)。

## 不改历史的方案：.mailmap

如果只是想在 `git log`、`git shortlog`、`git blame`
的**显示**中合并同一个人的多个身份，**不需要重写历史**，在仓库根目录放一个
`.mailmap` 文件（格式同上）即可：

``` bash
git shortlog -sne        # 自动应用 .mailmap
git log --use-mailmap
```

这是最安全的做法，GitHub 的贡献统计则以邮箱为准，不读取 `.mailmap`。

## 关于已推送的历史

重写历史会改变所有被改动提交及其后代的哈希：

  - 需要强制推送，所有协作者重新克隆或 `reset` 到新的历史。
  - 受保护分支需要临时放宽规则。
  - 已存在的标签、PR 引用会失效，需重新处理。

**团队共享的仓库，优先考虑 `.mailmap`**。

## 预防

  - 为不同仓库配置不同身份：[includeIf 多身份配置](0784_Tools_Git_IncludeIf.md)。
  - 新机器首次使用前先配置 [用户名与邮箱](0780_Tools_Git_UserConfig.md)。
  - 设置 `user.useConfigOnly true`：若没有显式配置姓名邮箱，Git 拒绝提交，而不是猜测：

<!-- end list -->

``` bash
git config --global user.useConfigOnly true
```

## Reference

  - [git-mailmap](https://git-scm.com/docs/gitmailmap)
  - [GitHub - Changing author
    info](https://docs.github.com/en/get-started/getting-started-with-git/setting-your-commit-email-address)
