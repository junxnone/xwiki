-----

| Title     | Tools Git FilterRepo                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:40:56Z`                               |
| Updated @ | `2026-12-15T10:00:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/807) |

-----

# filter-repo 改写历史

`git filter-repo` 是官方推荐的、用于**批量改写整个仓库历史**的工具，取代了老旧且缓慢的 `git
filter-branch`。典型用途：从历史中彻底删除大文件或密钥、拆分子目录为独立仓库、批量改写作者信息、重命名路径。

> 它会**重写所有相关提交的哈希**。改写后的仓库与原仓库历史不再兼容，协作者必须重新克隆。务必先备份。

## 安装

``` bash
pip install git-filter-repo
git filter-repo --version
```

它是一个单文件 Python 脚本，需要 Git 2.22+ 和 Python 3。

## 基本使用前提

filter-repo 要求在**全新克隆**上执行（防止误操作现有工作副本）：

``` bash
git clone --mirror https://github.com/org/repo.git repo-clean.git     # 或普通 clone
cd repo-clean.git
```

## 常见操作

``` bash
# 1. 删除某个文件或目录的全部历史
git filter-repo --path secrets.txt --invert-paths
git filter-repo --path assets/video/ --invert-paths

# 2. 只保留某个子目录，并让它成为仓库根（拆分子仓库）
git filter-repo --subdirectory-filter src/libfoo

# 3. 重命名路径
git filter-repo --path-rename old/dir/:new/dir/

# 4. 删除大于 10MB 的文件
git filter-repo --strip-blobs-bigger-than 10M

# 5. 替换文本（如密钥）
git filter-repo --replace-text replacements.txt

# 6. 批量改写作者邮箱
git filter-repo --mailmap my-mailmap.txt
```

`replacements.txt` 每行一条，如：

    AKIAXXXXXXXXXXXX==>***REMOVED***
    regex:password\s*=\s*\S+==>password=***REMOVED***

## 完成后

filter-repo 默认会**移除 `origin` 远程**，防止误推送旧历史：

``` bash
git remote add origin git@github.com:org/repo.git
git push --force --all
git push --force --tags
```

之后：

1.  通知所有协作者重新克隆，**不要**直接 pull 或把旧分支推回。
2.  在托管平台联系支持清除缓存的悬空对象，或删除并新建仓库。
3.  泄露的凭据无论如何都应**立即作废并重新签发**，见
    [清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)。

## 先分析再处理

``` bash
git filter-repo --analyze
# 在 .git/filter-repo/analysis/ 中查看 path-all-sizes.txt 等报告
```

分析报告列出历史上最大的文件与目录，帮助决定删除对象，见 [清理大文件](0838_Tools_Git_LargeFiles.md)。

## Reference

  - [git-filter-repo](https://github.com/newren/git-filter-repo)
  - [filter-repo
    手册](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html)
