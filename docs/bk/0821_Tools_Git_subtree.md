-----

| Title     | Tools Git subtree                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:07Z`                               |
| Updated @ | `2026-12-15T10:01:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/821) |

-----

# git subtree

`git subtree` 把**另一个仓库的内容作为子目录合并进当前仓库**，并保留双向同步的能力。与
[submodule](0114_Tools_Git_submodule.md) 不同，子树的代码就是你仓库历史的一部分，克隆时无需额外初始化。

## 与 submodule 的对比

|       | subtree            | submodule                 |
| ----- | ------------------ | ------------------------- |
| 代码存放  | 直接在主仓库历史里          | 只记录指向外部仓库某提交的指针           |
| 克隆    | `git clone` 即得完整代码 | 需要 `--recurse-submodules` |
| 使用者门槛 | 几乎透明               | 需要理解子模块的状态                |
| 仓库体积  | 增大（包含子项目历史或其压缩版）   | 小                         |
| 回推子项目 | 可以，但命令较复杂          | 在子仓库里直接提交推送               |

## 添加

``` bash
git subtree add --prefix=libs/foo https://github.com/org/foo.git main --squash
```

  - `--prefix` 指定放入的子目录。
  - `--squash` 把对方的全部历史压成**一个**提交，避免主仓库历史被污染（推荐）。

## 拉取上游更新

``` bash
git subtree pull --prefix=libs/foo https://github.com/org/foo.git main --squash
```

## 把本地修改推回上游

``` bash
git subtree push --prefix=libs/foo https://github.com/org/foo.git feature-branch
```

Git 会从主仓库历史中提取只触及 `libs/foo/` 的提交，重建成子项目的历史后推送。

## 给远程起别名

``` bash
git remote add foo https://github.com/org/foo.git
git subtree pull --prefix=libs/foo foo main --squash
```

## 拆分子目录为独立仓库

``` bash
git subtree split --prefix=libs/foo -b foo-only
git push git@github.com:org/foo-split.git foo-only:main
```

`split` 只重写需要的历史，适合把主仓库中成长起来的模块独立出去；若要彻底清除历史，见
[filter-repo](0807_Tools_Git_FilterRepo.md)。

## 使用建议

  - 不频繁修改的第三方依赖、只读引用，用 subtree 的 `--squash` 方式最省心。
  - 需要经常向子项目回推改动，或子项目很大，更适合 submodule 或包管理器。
  - 整个团队约定**统一的 prefix 与 squash 选项**，混用会让 `pull` 难以对齐历史。
  - 不要在 prefix 目录中同时做跨目录的混合提交，否则 `push` 时提取的历史会很凌乱。

## Reference

  - [git-subtree](https://github.com/git/git/blob/master/contrib/subtree/git-subtree.adoc)
  - [Atlassian - Git
    Subtree](https://www.atlassian.com/git/tutorials/git-subtree)
