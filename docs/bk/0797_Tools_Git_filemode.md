-----

| Title     | Tools Git filemode                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:39:08Z`                               |
| Updated @ | `2026-12-15T10:00:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/797) |

-----

# 文件权限与 filemode

Git 只记录文件的**可执行位**，不记录完整的 Unix 权限。在 Windows
或挂载盘上，权限位常常不可靠，会导致大量文件显示为“已修改”。

## Git 记录的模式

tree 对象里每个条目带一个模式（mode）：

| 模式       | 含义           |
| -------- | ------------ |
| `100644` | 普通文件         |
| `100755` | 可执行文件        |
| `120000` | 符号链接         |
| `040000` | 目录           |
| `160000` | 子模块（gitlink） |

查看：

``` bash
git ls-files -s            # 暂存区中的模式
git ls-tree HEAD
git diff                   # 显示 "old mode 100644 / new mode 100755"
```

## core.fileMode

该配置决定是否把工作区权限变化当作改动：

``` bash
git config core.fileMode          # true / false
git config core.fileMode false    # 忽略权限变化
```

  - Linux/macOS 默认 `true`。
  - 在 Windows 或 FAT/NTFS 挂载盘、WSL 访问 Windows 文件时常为 `false`。

出现 “整个仓库所有文件都变成 mode change” 的问题，多半是文件系统权限不一致，把 `core.fileMode` 设为
`false` 即可，但要弄清根源。

## 正确修改可执行位

在不能 `chmod` 的环境，直接修改索引：

``` bash
git update-index --chmod=+x scripts/run.sh
git add --chmod=+x scripts/run.sh
git commit -m "Make run.sh executable"
```

查看某个文件在仓库里是否可执行：`git ls-files -s scripts/run.sh`，显示 `100755` 即可执行。

## 典型场景

  - 在 Windows 上新增的 `.sh` 脚本，推到 Linux 后无法执行：需要 `--chmod=+x`。
  - CI 中脚本没有执行权限：检查仓库里的模式而不是本地权限。
  - Docker 构建时挂载目录，权限位全部是 `755`：属于环境问题，不要提交这些改动。

## 与其他假改动的关系

权限、换行符都是常见的“幻影改动”，见 [换行符与权限造成的假改动](0848_Tools_Git_FalseDiff.md)。

## Reference

  - [Pro Git - Git Internals: Tree
    Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)
  - [git-update-index
    --chmod](https://git-scm.com/docs/git-update-index)
