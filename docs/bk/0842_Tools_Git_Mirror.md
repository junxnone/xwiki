-----

| Title     | Tools Git Mirror                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:50Z`                               |
| Updated @ | `2026-12-15T10:01:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/842) |

-----

# 备份与镜像

仓库的备份不能只靠“远程有一份”。误删、被强制推送覆盖、平台故障、账号被封，都可能让远程数据丢失。\*\*镜像（mirror）\*\*是最直接的备份与同步手段。

## 镜像克隆

``` bash
git clone --mirror git@github.com:org/repo.git repo.git
```

和普通 clone 的区别：

|     | `git clone`             | `git clone --mirror` |
| --- | ----------------------- | -------------------- |
| 工作区 | 有                       | 无（裸仓库）               |
| 分支  | 只创建默认分支，其余成为 `origin/*` | 所有分支直接作为本地分支         |
| 引用  | 仅 heads 与 tags          | **全部** `refs/*`      |
| 用途  | 日常开发                    | 备份、迁移、镜像站            |

## 定期更新备份

``` bash
cd repo.git
git remote update --prune        # 或 git fetch --all --prune
```

用 cron 或计划任务定时执行：

``` cron
0 3 * * *  cd /backup/repo.git && git remote update --prune
```

镜像默认 fetch 引用规格是
`+refs/*:refs/*`，所以远程被强制推送、分支被删除，**备份也会同步变化**。想保留历史快照，应当：

  - 每次备份后打包成带日期的 bundle：

<!-- end list -->

``` bash
git bundle create /backup/repo-$(date +%F).bundle --all
```

  - 或使用文件系统快照（ZFS、Btrfs、云盘快照）与异地存储。

bundle 的细节见 [git bundle](0825_Tools_Git_bundle.md)。

## 推送镜像：双向托管

把代码同时托管到两个平台，作为灾备或国内访问加速：

``` bash
git remote add backup git@gitee.com:me/repo.git
git push backup --all
git push backup --tags
```

或让一个远程拥有多个推送地址：

``` bash
git remote set-url --add --push origin git@github.com:me/repo.git
git remote set-url --add --push origin git@gitee.com:me/repo.git
git push                    # 一次推送到两个地址
```

注意：设置了 `--push` 地址后，原来的 URL 不再用于推送，需要同时加上。

## 平台自带的镜像

  - **GitLab**：Settings → Repository → Mirroring repositories，支持 push /
    pull 两种方向的镜像。
  - **GitHub**：没有原生镜像设置，可用 GitHub Actions 定时同步：

<!-- end list -->

``` yaml
on:
  schedule: [{ cron: "0 3 * * *" }]
  push: { branches: [main] }
jobs:
  mirror:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - run: |
          git remote add mirror https://oauth2:${{ secrets.MIRROR_TOKEN }}@gitlab.com/me/repo.git
          git push --mirror mirror
```

另见 [仓库备份](0121_Tools_Github_backup.md) 与
[镜像](0128_Tools_Github_Pages_Mirror.md)。

## 备份要涵盖哪些内容

Git 仓库之外别忘了：

  - Wiki（`repo.wiki.git`）、Issues 与 PR、Releases、Actions Secrets 与配置。
  - Git LFS 对象：`git lfs fetch --all`。
  - 定期**演练恢复**：从备份克隆并构建，确认真的可用。

## Reference

  - [git-clone
    --mirror](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---mirror)
  - [GitLab - Repository
    mirroring](https://docs.gitlab.com/ee/user/project/repository/mirror/)
