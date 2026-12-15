-----

| Title     | Tools Git RepoSize                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:40Z`                               |
| Updated @ | `2026-12-15T10:01:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/837) |

-----

# 仓库体积过大的原因与瘦身

仓库变大会让 clone、fetch、CI 都变慢。先**查明体积从哪来**，再决定是清理工作区、优化存储，还是重写历史。

## 先量一下

``` bash
du -sh .git                        # .git 目录大小
git count-objects -vH              # 松散对象与 pack 大小
git gc                             # 先整理一遍，数据会更准确
```

## 找出最大的对象

``` bash
git rev-list --objects --all \
 | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
 | awk '$1=="blob"' | sort -k3 -n -r | head -20
```

输出每个大 blob 的大小与路径。还可以用 `git filter-repo --analyze` 生成报告，或使用 `git-sizer`
评估仓库的各种指标（提交数、最大 tree、最大 blob、路径深度等）。

## 常见原因

| 原因             | 说明                              | 处理                                               |
| -------------- | ------------------------------- | ------------------------------------------------ |
| 提交了二进制大文件      | 安装包、视频、数据集、模型文件                 | 历史中清除 + 改用 [Git LFS](0473_Tools_Git_LFS.md)      |
| 提交了构建产物        | `node_modules`、`dist/`、`*.o`、日志 | 加入 [.gitignore](0458_Tools_Git_ignore.md) 并从历史清除 |
| 二进制文件频繁修改      | 每个版本都是一份完整的新对象，delta 对压缩二进制效果差  | LFS 或外部存储                                        |
| 巨大的单个文本文件频繁改动  | 如生成的 JSON、锁文件                   | 避免提交生成文件                                         |
| 长期积累的松散对象与悬空对象 | 未做垃圾回收                          | `git gc`，见 [gc 与 prune](0830_Tools_Git_gc.md)    |
| 历史本身很长         | 十几年的提交                          | 浅克隆、部分克隆，或切分仓库                                   |

## 瘦身的三个层次

### 1\. 仅整理存储（不改历史）

``` bash
git gc --aggressive --prune=now
git repack -a -d -f --depth=250 --window=250
```

对松散对象多、从未整理过的仓库有效，对“真有大文件在历史里”的仓库收益有限。

### 2\. 重写历史，清除大文件

``` bash
git filter-repo --strip-blobs-bigger-than 10M
# 或删除特定路径
git filter-repo --path assets/video/ --invert-paths
```

重写后所有提交的哈希都会改变，协作者必须重新克隆，见 [filter-repo
改写历史](0807_Tools_Git_FilterRepo.md) 与
[清理大文件](0838_Tools_Git_LargeFiles.md)。

### 3\. 不动历史，减少使用者的下载量

  - [浅克隆](0787_Tools_Git_ShallowClone.md)：只要最近的历史。
  - [部分克隆](0822_Tools_Git_PartialClone.md)：不下载大 blob。
  - [稀疏检出](0474_Tools_Git_SparseCheckout.md)：只检出部分目录。

## 预防

  - 在 CI 里检查大文件：`pre-commit` 的 `check-added-large-files`，见
    [提交前检查](0827_Tools_Git_PreCommitChecks.md)。
  - 托管平台设置推送大小限制（GitHub 单文件 100MB 的硬限制）。
  - 为大文件类型提前配置 LFS（`.gitattributes`）。
  - 不要把依赖目录、构建输出、数据集放入仓库。

## 重要：GitHub 仓库的体积限制

GitHub 建议仓库保持在 **5GB 以内**，单个文件超过 50MB 会警告，超过 100MB 被拒绝。

## Reference

  - [GitHub - Repository size
    limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
  - [git-sizer](https://github.com/github/git-sizer)
