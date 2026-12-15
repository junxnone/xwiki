-----

| Title     | Tools Git Alias                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:07Z`                               |
| Updated @ | `2026-12-15T09:59:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/781) |

-----

# 别名 alias

别名可以把常用的长命令或组合命令缩写成短命令，既能减少输入，也能固化团队惯用的参数。

## 配置方式

别名写在配置文件的 `[alias]` 段，可用命令添加：

``` bash
git config --global alias.st  status
git config --global alias.co  checkout
git config --global alias.br  branch
git config --global alias.ci  commit
```

等价于在 `~/.gitconfig` 中：

``` ini
[alias]
    st = status -sb
    co = checkout
    sw = switch
    lg = log --graph --oneline --decorate --all
    last = log -1 HEAD --stat
    unstage = restore --staged
```

之后 `git lg` 即等于 `git log --graph --oneline --decorate --all`。

## 实用别名

| 别名        | 展开                                       | 用途        |
| --------- | ---------------------------------------- | --------- |
| `lg`      | `log --graph --oneline --decorate --all` | 一行图形化历史   |
| `unstage` | `restore --staged`                       | 取消暂存      |
| `last`    | `log -1 HEAD --stat`                     | 查看最近一次提交  |
| `amend`   | `commit --amend --no-edit`               | 追加到上一次提交  |
| `undo`    | `reset --soft HEAD~1`                    | 撤销提交但保留改动 |

## 执行外部命令

别名以 `!` 开头时，会被当作 shell 命令执行，可组合多条命令：

``` ini
[alias]
    cleanup = "!git branch --merged main | grep -v '^\\*\\|main' | xargs -r git branch -d"
    root = rev-parse --show-toplevel
    sync = "!git fetch --all --prune && git rebase origin/main"
```

shell 别名在仓库根目录运行；需要引用参数时写 `"!f() { ...; }; f"` 的形式。

## 注意

  - 别名不能覆盖 Git 内置命令。
  - 别名里写的是 git 子命令及其参数，不要再写开头的 `git`（shell 别名除外）。
  - 团队文档里引用别名时，最好同时写出完整命令，避免他人环境不一致。

## Reference

  - [Pro Git - Git
    Aliases](https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases)
  - [git-config
    alias.\*](https://git-scm.com/docs/git-config#Documentation/git-config.txt-alias)
