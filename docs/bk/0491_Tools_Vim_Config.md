-----

| Title     | Tools Vim Config                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:48Z`                               |
| Updated @ | `2026-11-30T19:38:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/491) |

-----

# Vim 配置与插件

Vim 开箱即用的体验较朴素：没有行号、没有语法高亮默认配置、没有补全。通过 **`~/.vimrc`**（配置文件）和**插件**，Vim
可以变成功能完整的 IDE。基础操作见 [Vim 基础](0490_Tools_Vim_Basic.md)。

## 配置文件与加载

``` bash
vim --version | grep -E 'clipboard|python3|lua'     # 查看编译特性（+clipboard、+python3 等）
vim --startuptime /tmp/start.log                    # 分析启动时间
ls ~/.vimrc ~/.vim/                                 # 用户配置：.vimrc；插件与脚本在 ~/.vim/
```

| 位置                     | 内容                                                 |
| ---------------------- | -------------------------------------------------- |
| `~/.vimrc`             | 主配置（Neovim：`~/.config/nvim/init.vim` 或 `init.lua`） |
| `~/.vim/plugin/`       | 启动时自动加载的脚本                                         |
| `~/.vim/ftplugin/`     | 按文件类型加载（如 `python.vim`）                            |
| `~/.vim/colors/`       | 配色方案                                               |
| `~/.vim/pack/*/start/` | 原生插件包（Vim 8+），无需插件管理器                              |

## 一份实用的 `.vimrc`

``` vim
set nocompatible              " 不兼容 vi 模式
syntax on                     " 语法高亮
filetype plugin indent on     " 按文件类型启用插件与缩进

set number relativenumber     " 行号 + 相对行号
set cursorline                " 高亮当前行
set ruler showcmd             " 状态信息
set scrolloff=5               " 光标上下保留 5 行
set wildmenu                  " 命令行补全菜单

set tabstop=4 shiftwidth=4 softtabstop=4 expandtab   " 缩进：4 空格；写 Makefile 要用 Tab
set autoindent smartindent
set encoding=utf-8 fileencodings=utf-8,gbk
set fileformats=unix,dos

set hlsearch incsearch        " 高亮搜索、边输入边搜
set ignorecase smartcase      " 搜索忽略大小写，含大写时区分
set hidden                    " 允许切换未保存的缓冲区
set mouse=a                   " 鼠标可用
set clipboard=unnamedplus     " 与系统剪贴板共享（需 +clipboard）
set undofile undodir=~/.vim/undo      " 持久化撤销
set nobackup nowritebackup noswapfile " 视需要关闭备份/swap
set updatetime=300
set colorcolumn=100           " 100 列参考线

let mapleader = " "           " 领导键设为空格
nnoremap <leader>w :w<CR>
nnoremap <leader>q :q<CR>
nnoremap <leader>/ :nohlsearch<CR>
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l
inoremap jk <Esc>             " jk 代替 Esc
vnoremap < <gv                " 缩进后保持选区
vnoremap > >gv

autocmd FileType make setlocal noexpandtab        " Makefile 必须 Tab
autocmd FileType yaml,json,html setlocal tabstop=2 shiftwidth=2
autocmd BufWritePre * :%s/\s\+$//e                " 保存时删除行尾空白
```

要点：`nnoremap` 是"非递归的普通模式映射"（`n`=normal，`i`=insert，`v`=visual）；`<leader>`
是自定义快捷键前缀；`autocmd` 按事件/文件类型执行配置。空白与行尾可与
[EditorConfig](0552_Programing_Format_EditorConfig.md) 统一，换行符见 [CRLF 与
LF](0145_X_CRLF.md)。

## 插件管理器

``` mermaid
flowchart LR
    V[".vimrc 声明插件列表"] --> M["插件管理器 vim-plug 或 Vundle 或 packer lazy.nvim"]
    M -->|"从 GitHub 克隆"| P["插件仓库 .vim 目录"]
    P --> L["Vim 启动时加载"]
```

图中：在 `.vimrc` 里**声明**要用的插件，管理器负责从 GitHub **下载安装与更新**；这与包管理器的思路一致，见 [Git
概览](0111_Tools_Git.md)。

**vim-plug**（轻量、最流行）：

``` bash
curl -fLo ~/.vim/autoload/plug.vim --create-dirs https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

``` vim
call plug#begin('~/.vim/plugged')
Plug 'tpope/vim-sensible'                " 合理的默认值
Plug 'tpope/vim-surround'                " cs"' 修改包围符号
Plug 'tpope/vim-commentary'              " gcc 注释/取消注释
Plug 'tpope/vim-fugitive'                " 在 Vim 里使用 Git
Plug 'airblade/vim-gitgutter'            " 行号旁显示 Git 改动
Plug 'preservim/nerdtree'                " 文件树
Plug 'junegunn/fzf', { 'do': { -> fzf#install() } }
Plug 'junegunn/fzf.vim'                  " 模糊查找文件/内容
Plug 'vim-airline/vim-airline'           " 状态栏
Plug 'dense-analysis/ale'                " 异步 lint 与格式化
Plug 'neoclide/coc.nvim', {'branch': 'release'}   " LSP 补全，见 clangd 与 LSP
Plug 'morhetz/gruvbox'                   " 配色
call plug#end()
colorscheme gruvbox
```

``` vim
:PlugInstall      " 安装
:PlugUpdate       " 更新
:PlugClean        " 移除未声明的插件
```

Vim 8+ 也有**原生插件包**：把插件仓库 `git clone` 到 `~/.vim/pack/plugins/start/`
即可，无需管理器；Neovim 常用 **lazy.nvim**，用 Lua 配置。

## 常用插件分类

| 类别       | 插件                                                 | 说明                                                                                                                                              |
| -------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 通用增强     | vim-surround、vim-commentary、vim-repeat、targets.vim | 编辑效率，作者 tpope 的系列最受推荐                                                                                                                           |
| 文件与搜索    | NERDTree、**fzf.vim**、ctrlp、ripgrep（`:Rg`）          | 导航与查找，见 [ctags](https://junxnone.github.io/linux/#/0003_Tools_ctags)                                                                            |
| Git      | vim-fugitive、vim-gitgutter                         | 提交、blame、diff，见 [git diff](0277_Tools_Git_diff.md)                                                                                              |
| 代码补全/LSP | coc.nvim、vim-lsp、YouCompleteMe；Neovim 内置 LSP       | 见 [clangd 与 LSP](0494_Tools_clangd.md)                                                                                                          |
| Lint/格式化 | ALE                                                | 集成 [ruff](0550_Programing_Lint_ruff.md)、[clang-format](0551_Programing_Format_clangformat.md)、[markdownlint](0557_Doc_Markdown_markdownlint.md) |
| 外观       | airline/lightline、gruvbox、solarized                | 状态栏与配色                                                                                                                                          |
| 语言       | vim-go、rust.vim、vim-cpp-enhanced-highlight         | 语言特定支持                                                                                                                                          |
| tags     | vim-gutentags                                      | 自动维护 ctags                                                                                                                                      |

## 从 Vim 到 Neovim

**Neovim** 是 Vim 的现代分支：内置 **LSP**、Tree-sitter（精确语法高亮）、Lua 配置、异步
API。社区发行版（LazyVim、NvChad、AstroNvim）提供开箱即用的 IDE 配置。迁移时
`.vimrc` 大部分可直接使用。

``` lua
-- ~/.config/nvim/init.lua（lazy.nvim 示例片段）
vim.g.mapleader = " "
vim.opt.number = true
require("lazy").setup({ { "neovim/nvim-lspconfig" }, { "nvim-treesitter/nvim-treesitter" } })
```

## 实践建议

1.  **从小配置开始**，理解每一行，不要整个复制别人的 1000 行配置。
2.  **按需添加插件**，插件越多启动越慢；`--startuptime` 分析。
3.  把 `.vimrc` 放进 **dotfiles 仓库**，多机同步，见 [VS Code
    扩展与设置同步](0488_Tools_VSCode_Extensions.md) 中的 dotfiles。
4.  在服务器上用 `scp` 带上 `.vimrc`，或使用最小配置，见 [Vim
    基础](0490_Tools_Vim_Basic.md)。
5.  远程开发另有 [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)。

## 常见问题

1.  **`:PlugInstall` 失败**：网络/代理，见 [Git
    代理](0113_Tools_Git_config_proxy.md)；使用镜像。
2.  **复制到系统剪贴板无效**：`vim --version` 无 `+clipboard`，安装 `vim-gtk3` 或
    `vim-gnome`，或用 Neovim。
3.  **配置不生效**：`:source ~/.vimrc`；`:verbose set tabstop?` 查看是哪个文件设置的。
4.  **插件冲突/卡顿**：二分禁用；`:profile` 分析。
5.  **Makefile 缩进错误 `missing separator`**：`autocmd FileType make
    setlocal noexpandtab`，见 [Makefile 规则](0505_Build_Make_Rules.md)。

## 相关文章

  - [Vim 基础](0490_Tools_Vim_Basic.md)
  - [clangd 与 LSP](0494_Tools_clangd.md)
  - [EditorConfig](0552_Programing_Format_EditorConfig.md)
  - [VS Code](0299_Windows_VSCode.md)
