-----

| Title     | Tools Git Remote                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:18Z`                               |
| Updated @ | `2026-12-15T09:59:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/786) |

-----

# 远程仓库 remote 与 push pull fetch

远程仓库（remote）是托管在别处的同一个项目的副本。remote 是本地为它起的**简称加
URL**，`fetch`、`pull`、`push` 则负责在本地与远程之间同步提交。

## 管理 remote

``` bash
git remote -v                               # 查看
git remote add origin git@github.com:me/repo.git
git remote add upstream https://github.com/org/repo.git
git remote rename origin github
git remote set-url origin git@github.com:me/new.git
git remote remove upstream
git remote show origin                      # 详细信息与分支跟踪关系
```

`origin` 只是 `git clone` 时的默认名字，没有特殊含义。fork 工作流中常再加一个 `upstream` 指向原仓库。

## fetch、pull、push

| 命令          | 作用                           | 是否改动工作区 |
| ----------- | ---------------------------- | ------- |
| `git fetch` | 下载远程新提交，更新 `origin/*` 远程跟踪分支 | 否       |
| `git pull`  | `fetch` + 合并（或 rebase）到当前分支  | 是       |
| `git push`  | 把本地提交上传并更新远程分支               | 否       |

``` bash
git fetch origin
git fetch --all --prune         # 所有远程，并清理远端已删除的跟踪分支
git pull --rebase               # 拉取后变基，避免多余合并提交
git push origin main
git push -u origin feature      # 首次推送并建立跟踪关系
git push origin --delete feature
```

## 一次典型的同步

    本地 main:   A──B──C
    origin/main: A──B──D        (别人推送了 D)
    
    git fetch    → 得到 origin/main = D，本地 main 不变
    git pull     → 合并/变基后：A──B──D──C'  或带合并提交
    git push     → 把 C' 推送出去

`pull` 前先 `fetch` 并用 `git log main..origin/main` 查看别人改了什么，是更稳妥的做法。

## 推送被拒绝

远程分支包含本地没有的提交时，普通 push 会被拒绝（non-fast-forward），需要先整合再推送，见 [拒绝推送
non-fast-forward](0843_Tools_Git_RejectedPush.md)。强制推送优先使用
`--force-with-lease`：

``` bash
git push --force-with-lease
```

它只在远程分支仍是你上次看到的状态时才覆盖，避免冲掉别人的提交。

## 配置默认行为

``` bash
git config --global pull.rebase true
git config --global push.autoSetupRemote true
git config --global fetch.prune true
```

## Reference

  - [Pro Git - Working with
    Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
  - [git-push](https://git-scm.com/docs/git-push)
