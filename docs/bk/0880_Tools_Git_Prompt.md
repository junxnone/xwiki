-----

| Title     | Tools Git Prompt                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:09Z`                               |
| Updated @ | `2026-12-15T10:02:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/880) |

-----

# 终端提示符显示 Git 状态

在命令行提示符里直接显示**当前分支和仓库状态**，能避免“在错误的分支上提交”这类失误，也省去反复敲 `git status`。

## 目标效果

    ~/project (main ✓) $                 干净
    ~/project (main *+ ↑2) $             有未暂存改动 *、已暂存 +、领先远程 2 个提交
    ~/project (feature/x|MERGING) $      处于合并中
    ~/project (a1b2c3d...) $             detached HEAD

## 方案一：git-prompt.sh（官方，Bash / Zsh）

Git 自带 `git-prompt.sh`，提供 `__git_ps1` 函数。

``` bash
# 获取脚本（若未随 Git 安装）
curl -o ~/.git-prompt.sh https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh
```

`~/.bashrc`：

``` bash
source ~/.git-prompt.sh
export GIT_PS1_SHOWDIRTYSTATE=1          # * 未暂存，+ 已暂存
export GIT_PS1_SHOWUNTRACKEDFILES=1      # % 有未跟踪文件
export GIT_PS1_SHOWSTASHSTATE=1          # $ 有 stash
export GIT_PS1_SHOWUPSTREAM="auto"       # < 落后，> 领先，= 一致，<> 分叉
export PS1='\w$(__git_ps1 " (%s)") \$ '
```

Windows 的 Git Bash 默认已经配置好类似的提示符，见 [Git Bash](0256_Tools_Git_Bash.md)。

同一个包里还有 **补全脚本** `git-completion.bash`（Zsh 对应
`git-completion.zsh`），提供命令、分支名、远程名的 Tab 补全，一并启用很有价值。

## 方案二：oh-my-zsh / oh-my-bash

使用内置主题与 `git` 插件，在主题里自动显示分支与脏标记，也提供一批别名（`gst`、`gco`、`gcmsg` 等）。

## 方案三：Starship（跨 shell，推荐）

Starship 是用 Rust 写的跨平台提示符，支持 Bash、Zsh、Fish、PowerShell。

``` bash
# 安装
winget install Starship.Starship          # 或 brew install starship
# ~/.bashrc
eval "$(starship init bash)"
# PowerShell $PROFILE
Invoke-Expression (&starship init powershell)
```

`~/.config/starship.toml`：

``` toml
[git_branch]
symbol = " "
format = "[$symbol$branch]($style) "

[git_status]
format = '([\[$all_status$ahead_behind\]]($style) )'
ahead = "⇡${count}"
behind = "⇣${count}"
modified = "*"
staged = "+"
untracked = "?"
```

## 方案四：PowerShell 的 posh-git

``` powershell
Install-Module posh-git -Scope CurrentUser
Import-Module posh-git
# 加入 $PROFILE 以便每次启动加载
Add-Content $PROFILE 'Import-Module posh-git'
```

posh-git 同时提供 Tab 补全，并在提示符里显示分支、领先/落后、各类变更的计数。也可使用 Oh My Posh 获得更多主题。

## 性能问题

大型仓库中，每次显示提示符都执行 `git status` 会很慢，导致输入卡顿：

| 做法           | 说明                                                                         |
| ------------ | -------------------------------------------------------------------------- |
| 关闭详细状态       | 取消 `GIT_PS1_SHOWDIRTYSTATE`、`SHOWUNTRACKEDFILES`                           |
| 启用 fsmonitor | 见 [fsmonitor 与 untracked cache](0851_Tools_Git_FSMonitor.md)               |
| 按仓库禁用        | `git config --local oh-my-zsh.hide-status 1` 或 `bash.showDirtyState false` |
| 设置超时         | Starship 的 `command_timeout`                                               |

整体优化见 [大仓库性能优化](0850_Tools_Git_Performance.md)。

## 小技巧

  - 把**状态符号含义**记清，或在配置里改成容易理解的文字。
  - 在 detached HEAD 时提示符通常显示短哈希，提醒你当前不在分支上，见 [detached HEAD
    状态](0845_Tools_Git_DetachedHEAD.md)。
  - 合并、变基、二分进行中，提示符会显示
    `|MERGING`、`|REBASE-i 2/5`、`|BISECTING`，是判断状态的好线索。

## Reference

  - [git-prompt.sh](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh)
  - [Starship](https://starship.rs/)
  - [posh-git](https://github.com/dahlbyk/posh-git)
