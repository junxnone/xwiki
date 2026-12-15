-----

| Title     | Tools Git Refspec                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:28Z`                               |
| Updated @ | `2026-12-15T10:01:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/835) |

-----

# fetch refspec 详解

refspec（引用规格）描述**远程引用与本地引用之间的映射关系**。`fetch` 和 `push`
都使用它，决定“下载哪些引用、放到哪里”。理解它就能明白
`origin/main` 是怎么来的，也能定制更灵活的同步方式。

## 语法

    [+]<源>:<目的>

  - `+` 前缀：即使不是快进（non-fast-forward）也强制更新。
  - 源、目的：引用的完整名字，可用 `*` 通配。

## 默认 fetch refspec

`git clone` 后，`.git/config` 中会有：

``` ini
[remote "origin"]
    url = git@github.com:org/repo.git
    fetch = +refs/heads/*:refs/remotes/origin/*
```

含义：把远程的 `refs/heads/*`（所有分支）取回，并存放到本地 `refs/remotes/origin/*`。所以远程的
`main` 在本地就变成 `origin/main`。

    远程  refs/heads/main      ──fetch──>  本地  refs/remotes/origin/main
    远程  refs/heads/feature/x ──fetch──>  本地  refs/remotes/origin/feature/x

## 命令行中使用

``` bash
git fetch origin main:refs/remotes/origin/main      # 显式指定
git fetch origin feature:tmp                         # 把远程 feature 取成本地分支 tmp
git fetch origin 'refs/heads/release/*:refs/remotes/origin/release/*'
git fetch origin refs/pull/123/head:pr-123           # 拉取 GitHub 的 PR
```

GitHub 把每个 PR 暴露为 `refs/pull/<n>/head`，用最后一条就能在本地检出任意 PR。

## 配置额外的 refspec

默认情况下不会取回 PR、标签之外的引用。可以在配置中追加：

``` bash
git config --add remote.origin.fetch '+refs/pull/*/head:refs/remotes/origin/pr/*'
git fetch origin
git switch pr/123
```

只跟踪少数分支以节省时间：

``` bash
git config remote.origin.fetch '+refs/heads/main:refs/remotes/origin/main'
```

## push refspec

``` bash
git push origin main:main               # 本地 main → 远程 main
git push origin local:remote            # 本地与远程分支不同名
git push origin HEAD:refs/heads/review  # 把当前分支推成远程的 review
git push origin :old                    # 空源 = 删除远程分支
git push origin +main                   # 强制（慎用）
git push origin refs/tags/v1.0:refs/tags/v1.0
```

默认推送行为受 `push.default` 与 `remote.<name>.push` 控制。

## 删除引用

``` bash
git push origin :feature/old        # 等同于 git push origin --delete feature/old
git fetch --prune                   # 删除本地已过时的远程跟踪引用
```

`--prune` 会依据 refspec 判断哪些本地引用对应的远程引用已不存在，见
[远程分支与跟踪分支](0800_Tools_Git_RemoteBranch.md)。

## 标签的处理

标签不在默认 refspec 范围内，是由单独的规则处理：

  - `fetch` 默认下载**指向已下载提交的标签**。
  - `--tags` 下载所有标签；`--no-tags` 一个都不下载。

## Reference

  - [Pro Git - The
    Refspec](https://git-scm.com/book/en/v2/Git-Internals-The-Refspec)
  - [git-fetch](https://git-scm.com/docs/git-fetch)
