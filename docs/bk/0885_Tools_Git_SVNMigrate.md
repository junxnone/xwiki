-----

| Title     | Tools Git SVNMigrate                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:18Z`                               |
| Updated @ | `2026-12-15T10:03:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/885) |

-----

# 从 SVN 迁移到 Git

把 SVN 仓库迁移到 Git，目标是：**保留完整的提交历史、作者信息、分支与标签**，并让团队顺利切换工作方式。工具首选 `git
svn`，大型或复杂仓库可借助 `svn2git`、`SubGit` 等。

## 迁移前的准备

1.  **盘点仓库**：目录布局是否标准（`trunk/branches/tags`）、历史规模、是否有巨大文件或二进制、是否有多项目共用一个仓库。
2.  **准备作者映射**：SVN 只有用户名，Git 需要“姓名 + 邮箱”。
3.  **确定迁移范围**：整个历史，还是只迁移近几年（可以只取近期修订）。
4.  **选定冻结时间点**：迁移期间停止向 SVN 提交，避免数据不一致。
5.  评估是否把仓库拆分为多个 Git 仓库，或合并为 [monorepo](0823_Tools_Git_Monorepo.md)。

## 作者映射文件

先导出所有 SVN 提交者：

``` bash
svn log --xml -q https://svn.example.com/repo | grep '<author>' | sort -u | sed -E 's#</?author>##g' > users.txt
```

编辑为 `authors.txt`：

    alice = Alice Wang <alice@company.com>
    bob   = Bob Li <bob@company.com>
    (no author) = Unknown <unknown@company.com>

## 使用 git svn 迁移

``` bash
# 标准布局
git svn clone https://svn.example.com/repo \
    --stdlayout --authors-file=authors.txt --prefix=svn/ migrated

# 非标准布局，分别指定
git svn clone https://svn.example.com/repo \
    --trunk=main --branches=branch --tags=release --authors-file=authors.txt migrated
```

  - `--prefix=svn/` 让 SVN 分支成为 `svn/<branch>` 的远程跟踪分支，避免与本地分支混淆。
  - 大仓库耗时很长（可能数小时至数天），可以断点续传：`git svn fetch`。
  - `-r 1000:HEAD` 可以只迁移指定修订之后的历史。

## 转换分支和标签

`git svn` 把 SVN 分支和标签都变成远程分支。需要把它们转换为 Git 的分支与标签：

``` bash
cd migrated

# 标签：SVN 标签 → Git 附注标签
for t in $(git for-each-ref --format='%(refname:short)' refs/remotes/svn/tags); do
  name=${t#svn/tags/}
  git tag -a "$name" -m "Tag $name" "$t"
  git branch -r -d "$t"
done

# 分支：SVN 分支 → 本地分支
for b in $(git for-each-ref --format='%(refname:short)' refs/remotes/svn | grep -v 'tags/' | grep -v 'trunk'); do
  git branch "${b#svn/}" "$b"
  git branch -r -d "$b"
done

# trunk → main
git branch -m master main
```

也可以使用 `svn2git`（对 `git svn` 的封装，自动处理分支与标签）：

``` bash
svn2git https://svn.example.com/repo --authors authors.txt
```

## 清理与优化

SVN 迁移的仓库经常带有冗余与大文件：

``` bash
git gc --aggressive --prune=now
git filter-repo --strip-blobs-bigger-than 20M      # 清除历史中的大文件，见 filter-repo
```

  - 移除 SVN 遗留的元数据：`git filter-repo` 可以去掉提交信息末尾的 `git-svn-id: ...`
    行（`--message-callback`）。
  - 大文件改用 [Git LFS](0473_Tools_Git_LFS.md)，见
    [清理大文件](0838_Tools_Git_LargeFiles.md)。
  - 用 `.gitignore` 替代 `svn:ignore` 属性，见
    [.gitignore](0458_Tools_Git_ignore.md)。
  - SVN 的 `svn:eol-style`、`svn:executable` 属性对应 `.gitattributes` 与文件权限，见
    [CRLF 与 LF](0145_X_CRLF.md)、[filemode](0797_Tools_Git_filemode.md)。
  - 空目录：Git 不跟踪空目录，需要时放一个 `.gitkeep`。

## 推送到新的远程

``` bash
git remote add origin git@github.com:org/repo.git
git push origin --all
git push origin --tags
```

迁移其他平台的细节见 [迁移仓库与保留历史](0841_Tools_Git_Migrate.md)。

## 验证

  - 对比最新版本的文件：

<!-- end list -->

``` bash
svn export https://svn.example.com/repo/trunk /tmp/svn-trunk
git clone git@github.com:org/repo.git /tmp/git-main
diff -r --exclude=.git /tmp/svn-trunk /tmp/git-main
```

  - 对照分支数、标签数、提交数、作者是否正确，抽查若干历史版本的内容。

## 切换期间的做法

| 步骤     | 说明                                                                                     |
| ------ | -------------------------------------------------------------------------------------- |
| 冻结 SVN | 设置为只读（钩子拒绝提交），在 README 写明迁移说明                                                          |
| 增量同步   | 最终冻结前，`git svn fetch` 取得最后的提交再推送                                                       |
| 培训     | 讲清楚 `commit` 与 `push` 的区别、分支与合并、冲突处理，见 [集中式工作流](0808_Tools_Git_CentralizedWorkflow.md) |
| 选择工作流  | 平滑过渡可以从集中式开始，再演进到 [功能分支工作流](0809_Tools_Git_FeatureBranch.md)                           |
| CI 与工具 | 重新配置构建、钩子、权限，见 [CI 流水线设计原则](0873_Tools_Git_CIDesign.md)                                |
| 保留 SVN | 只读保留一段时间，作为回退与历史查阅                                                                     |

## 目录权限的差异

SVN 支持按目录授权，Git 的权限以**仓库**为单位。需要隔离不同团队的代码时，拆成多个仓库，或使用
[CODEOWNERS](0813_Tools_Git_Codeowners.md) 与评审规则约束。

对两种系统的对比见 [其他版本控制 SVN Mercurial](0884_Tools_Git_OtherVCS.md)。

## Reference

  - [Pro Git - Migrating to
    Git](https://git-scm.com/book/en/v2/Git-and-Other-Systems-Migrating-to-Git)
  - [git-svn](https://git-scm.com/docs/git-svn)
  - [svn2git](https://github.com/nirvdrum/svn2git)
