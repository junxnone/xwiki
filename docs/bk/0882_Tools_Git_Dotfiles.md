-----

| Title     | Tools Git Dotfiles                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:59:13Z`                               |
| Updated @ | `2026-12-15T10:03:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/882) |

-----

# Git 管理配置文件 dotfiles

**dotfiles** 指家目录下以 `.` 开头的配置文件，如
`.bashrc`、`.vimrc`、`.gitconfig`、`.tmux.conf`。把它们放进 Git
仓库，就能在多台机器间**同步配置、版本化并随时恢复**。

## 方案一：独立仓库 + 符号链接（最常用）

``` bash
mkdir ~/dotfiles && cd ~/dotfiles
git init
mv ~/.bashrc ~/.vimrc ~/.gitconfig .          # 把文件放进仓库
ln -s ~/dotfiles/.bashrc  ~/.bashrc           # 在原位置创建符号链接
ln -s ~/dotfiles/.vimrc   ~/.vimrc
ln -s ~/dotfiles/.gitconfig ~/.gitconfig
git add . && git commit -m "Initial dotfiles"
```

在新机器上：

``` bash
git clone git@github.com:me/dotfiles.git ~/dotfiles
~/dotfiles/install.sh              # 脚本里批量创建链接
```

**GNU Stow** 可以自动完成链接：

``` bash
cd ~/dotfiles
stow bash vim git                  # 每个子目录对应一个“包”，其内部结构与 $HOME 一致
```

目录结构：

    dotfiles/
    ├── bash/.bashrc
    ├── vim/.vimrc
    └── git/.gitconfig

Windows 上符号链接需要开发者模式或管理员权限，也可使用 `New-Item -ItemType SymbolicLink`。

## 方案二：裸仓库（bare repository）

不需要符号链接，直接把家目录作为工作区，把 Git 目录放在别处：

``` bash
git init --bare $HOME/.dotfiles
alias dot='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'
dot config --local status.showUntrackedFiles no     # 不显示家目录里的无数未跟踪文件
dot add ~/.vimrc ~/.bashrc
dot commit -m "Add vim and bash config"
dot remote add origin git@github.com:me/dotfiles.git
dot push -u origin main
```

新机器恢复：

``` bash
git clone --bare git@github.com:me/dotfiles.git $HOME/.dotfiles
alias dot='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'
dot checkout            # 若有冲突，先备份已存在的文件
dot config --local status.showUntrackedFiles no
```

优点：无需链接、结构透明；缺点：命令要通过别名，容易误用。

## 方案三：专用工具

| 工具                   | 特点                                 |
| -------------------- | ---------------------------------- |
| **chezmoi**          | 支持模板（按机器 / 操作系统差异化）、加密、密码管理器集成，跨平台 |
| **yadm**             | 封装了裸仓库方式，支持备用文件与加密                 |
| **GNU Stow**         | 只负责符号链接，简单可靠                       |
| **Nix Home Manager** | 声明式管理整套环境                          |

机器间差异大（Windows / macOS / Linux、工作 / 个人）时，chezmoi 的模板最省事：

``` bash
chezmoi init git@github.com:me/dotfiles.git
chezmoi apply
```

## 安全：不要提交敏感信息

dotfiles 仓库经常是公开的，务必排除：

  - SSH 私钥、`~/.ssh/config` 中的敏感主机、`.netrc`、`.npmrc` 中的令牌、云凭据、`.env`。
  - 浏览器、IDE 的本地状态与缓存。

做法：

  - 用 `.gitignore` 白名单模式，只追踪明确列出的文件。
  - 敏感值通过环境变量或密码管理器引入，不写进文件。
  - 加密（chezmoi / yadm 内置，或 git-crypt、age）。
  - 提交前扫描，见 [提交前检查](0827_Tools_Git_PreCommitChecks.md)；已泄露的处理见
    [清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)。

## 常见内容

| 类别    | 文件                                                                                                                                           |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Shell | `.bashrc`、`.zshrc`、`.profile`、别名与函数                                                                                                          |
| Git   | `.gitconfig`、`.gitignore_global`，见 [Git 配置](0112_Tools_Git_config.md)、[别名](0781_Tools_Git_Alias.md)、[includeIf](0784_Tools_Git_IncludeIf.md) |
| 编辑器   | `.vimrc`、VS Code 的 `settings.json` 与 `keybindings.json`                                                                                      |
| 终端    | `.tmux.conf`、Starship 配置，见 [终端提示符显示 Git 状态](0880_Tools_Git_Prompt.md)                                                                        |
| 工具链   | 包列表（Brewfile、`apt` 列表）、安装脚本                                                                                                                  |

## 与云开发环境结合

GitHub Codespaces 会自动克隆名为 `dotfiles` 的仓库并执行 `install.sh`
等脚本，使每个云环境都带上你的个人配置，见
[Codespaces](0859_Tools_Github_Codespaces.md)。

## 使用建议

1.  从少量文件开始，逐步增加。
2.  写**幂等**的安装脚本，重复运行也安全。
3.  在新虚拟机或容器中验证“从零恢复”的流程。
4.  为不同机器使用分支或模板区分，不要让配置越来越分叉。

## Reference

  - [GitHub does dotfiles](https://dotfiles.github.io/)
  - [chezmoi](https://www.chezmoi.io/)
  - [Atlassian - The best way to store your dotfiles: a bare Git
    repository](https://www.atlassian.com/git/tutorials/dotfiles)
