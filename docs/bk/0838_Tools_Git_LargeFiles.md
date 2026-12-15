-----

| Title     | Tools Git LargeFiles                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:43Z`                               |
| Updated @ | `2026-12-15T10:01:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/838) |

-----

# 清理大文件 BFG filter-repo

大文件一旦提交，**即使后来删除，它仍然留在历史里**，继续占用空间并拖慢克隆。要真正清除，必须重写历史。常用工具是 `git
filter-repo` 与 BFG Repo-Cleaner。

## 流程概览

    1. 备份并通知团队
    2. 找出大文件（见 仓库体积过大的原因与瘦身）
    3. 重写历史，移除这些文件
    4. 回收空间（reflog + gc）
    5. 强制推送，所有人重新克隆
    6. 处理托管平台上的缓存

## 方案一：git filter-repo（推荐）

``` bash
git clone --mirror git@github.com:org/repo.git repo.git
cd repo.git

git filter-repo --strip-blobs-bigger-than 20M       # 删除所有大于 20MB 的文件
# 或指定路径
git filter-repo --path data/dump.sql --path assets/big.zip --invert-paths
```

详细用法见 [filter-repo 改写历史](0807_Tools_Git_FilterRepo.md)。

## 方案二：BFG Repo-Cleaner

BFG 是 Java 程序，用法更简单，速度快：

``` bash
java -jar bfg.jar --strip-blobs-bigger-than 20M repo.git
java -jar bfg.jar --delete-files '*.zip' repo.git
java -jar bfg.jar --delete-folders node_modules repo.git

cd repo.git
git reflog expire --expire=now --all
git gc --prune=now --aggressive
```

BFG 有个重要特性：\*\*默认保护最新提交（HEAD）\*\*的内容。如果大文件仍在当前版本里，需要先从工作区删除并提交，再运行 BFG。

|      | filter-repo              | BFG          |
| ---- | ------------------------ | ------------ |
| 依赖   | Python                   | Java         |
| 灵活度  | 高（路径、重命名、回调、替换文本）        | 只做删除大文件与替换文本 |
| 易用性  | 命令稍多                     | 很简单          |
| 官方态度 | Git 官方推荐替代 filter-branch | 第三方工具        |

## 推送

``` bash
git push --force --all
git push --force --tags
```

## 清理之后要做的事

1.  **通知所有协作者**：丢弃旧克隆，重新 clone。若他们把旧分支再 push 回来，大文件会重新进入仓库。
2.  **GitHub 上的残留**：旧提交可能仍可通过 PR 页面、旧的提交哈希 URL 访问。需要联系 GitHub Support
    清理缓存视图与悬空提交，或删除并重建仓库。
3.  **关闭并重新打开受影响的 PR**（它们引用旧提交）。
4.  敏感文件应当同时**轮换其中的密钥**，见 [清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)。

## 避免再次发生

  - 大文件改用 [Git LFS](0473_Tools_Git_LFS.md) 管理。
  - 在 `pre-commit` 中检查文件大小，见 [提交前检查](0827_Tools_Git_PreCommitChecks.md)。
  - 把构建产物、依赖、数据集加入 [.gitignore](0458_Tools_Git_ignore.md)。

## Reference

  - [BFG Repo-Cleaner](https://rtyley.github.io/bfg-repo-cleaner/)
  - [GitHub - Removing files from a repository's
    history](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github#removing-files-from-a-repositorys-history)
