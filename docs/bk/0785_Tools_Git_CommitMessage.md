-----

| Title     | Tools Git CommitMessage                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:16Z`                               |
| Updated @ | `2026-12-15T09:59:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/785) |

-----

# 提交信息写法

提交信息是写给未来的人（包括自己）看的。好的提交信息说明**改了什么、为什么改**，让 `git log`、`git blame`、`git
bisect` 的结果可读，评审也更省力。

## 基本结构

    <标题行：不超过 50 字符，祈使语气>
    
    <正文：每行不超过 72 字符，说明动机与做法>
    
    <页脚：关联 issue、破坏性变更等>

  - **标题与正文之间必须空一行**，Git 工具靠它区分标题。
  - 标题用祈使语气：`Fix crash on empty input`，而不是 `Fixed` 或 `Fixes`。
  - 标题不加句号。

## 正文写什么

重点回答三件事：

1.  **为什么改**：遇到什么问题，或为什么需要这个需求。
2.  **怎么改**：方案概述，以及考虑过但放弃的方案。
3.  **影响**：行为变化、兼容性、性能影响。

“怎么改”从代码里能看到，“为什么改”只有提交信息能保存。

## 示例

反例：

    fix bug

正例：

    Fix timeout when uploading large files
    
    The upload client used a fixed 30s timeout, so files over 2GB always
    failed on slow links. Scale the timeout with file size and make the
    base value configurable via UPLOAD_TIMEOUT.
    
    Fixes #482

## 关联 issue

在页脚使用关键字，合并到默认分支时 GitHub 会自动关闭 issue：

    Fixes #123
    Closes #124, #125

## 原子提交

一个提交只做一件事：能用一句话概括，且可以独立回滚。格式调整、重构、功能改动分开提交，见
[小步提交与大型变更拆分](0819_Tools_Git_SmallCommits.md)。

## 提交信息模板

``` bash
git config --global commit.template ~/.gitmessage
```

团队约定格式时可参考 [Conventional
Commits](0469_Tools_Git_ConventionalCommits.md)。

## Reference

  - [Pro Git - Commit
    Guidelines](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#_commit_guidelines)
  - [How to Write a Git Commit Message](https://cbea.ms/git-commit/)
