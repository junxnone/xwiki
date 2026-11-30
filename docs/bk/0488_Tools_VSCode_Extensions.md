-----

| Title     | Tools VSCode Extensions                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:32Z`                               |
| Updated @ | `2026-11-30T19:38:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/488) |

-----

# VS Code 扩展与设置同步

VS Code 本身是一个轻量编辑器，**能力主要来自扩展（Extensions）**：语言支持、调试器、Git
增强、格式化、主题等。合理的扩展组合 +
可复现的设置，是高效开发环境的基础。安装与基本使用见 [VS
Code](0299_Windows_VSCode.md)。

## 扩展管理

``` bash
code --list-extensions --show-versions            # 列出已安装扩展
code --install-extension ms-python.python         # 命令行安装（扩展 ID：发布者.名称）
code --uninstall-extension ms-python.python
code --disable-extension <id>
code --extensions-dir /path/to/dir                # 指定扩展目录（便携/隔离）
```

| 操作     | 方式                                                                    |
| ------ | --------------------------------------------------------------------- |
| 搜索安装   | 侧边栏 Extensions（`Ctrl+Shift+X`），搜索后 Install                            |
| 启用/禁用  | 可**按工作区**启用/禁用，减少资源占用                                                 |
| 推荐扩展   | 项目里 `.vscode/extensions.json` 列出，团队打开项目时提示安装                          |
| 离线安装   | 下载 `.vsix`，`code --install-extension x.vsix`（内网环境），或通过 Marketplace 镜像 |
| 开源替代市场 | VSCodium 使用 Open VSX 注册表                                              |

``` json
// .vscode/extensions.json：项目推荐扩展
{
  "recommendations": ["ms-python.python", "charliermarsh.ruff", "ms-vscode.cpptools", "ms-vscode.cmake-tools", "editorconfig.editorconfig"],
  "unwantedRecommendations": ["ms-vscode.cpptools-extension-pack"]
}
```

## 常用扩展分类

| 类别          | 扩展                                             | 作用                                                                                                                  |
| ----------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| C/C++       | **C/C++**（cpptools）、**clangd**、CMake Tools     | 智能提示、跳转、调试，见 [clangd 与 LSP](0494_Tools_clangd.md)、[CMake 概览](0053_Build_Cmake.md)                                   |
| Python      | Python、Pylance、**Ruff**、Jupyter                | 补全、lint、格式化、笔记本，见 [ruff](0550_Programing_Lint_ruff.md)、[Jupyter](0163_Tools_Jupyter.md)                             |
| 格式化/规范      | Prettier、EditorConfig、clang-format             | 统一风格，见 [EditorConfig](0552_Programing_Format_EditorConfig.md)、[clang-format](0551_Programing_Format_clangformat.md) |
| Git         | **GitLens**、Git Graph、GitHub Pull Requests     | 行级 blame、提交图、PR 评审，见 [Pull Requests](0301_Tools_Github_PullRequests.md)                                             |
| 远程          | Remote - SSH、Dev Containers、WSL                | 见 [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)                                                        |
| Markdown/文档 | Markdown All in One、markdownlint、Mermaid 预览    | 见 [markdownlint](0557_Doc_Markdown_markdownlint.md)、[Mermaid](0242_Doc_Mermaid.md)                                  |
| 效率          | Error Lens（行内显示错误）、Todo Tree、Path Intellisense | 日常增强                                                                                                                |
| AI          | GitHub Copilot、Continue 等                      | 代码补全与对话                                                                                                             |
| 调试          | CodeLLDB、Python Debugger                       | 见 [VS Code 调试配置](0537_Programing_Debug_VSCode.md)                                                                   |

原则：**少而精**，每个扩展都有启动与内存开销；按语言/项目启用。

## 设置的层级

``` mermaid
flowchart TD
    D["默认设置 内置"] --> U["用户设置 User 全局 settings.json"]
    U --> W["工作区设置 Workspace .vscode/settings.json 随项目提交"]
    W --> F["文件夹设置 多根工作区的某个文件夹"]
    W --> L["语言特定设置 languages 块 例如 python"]
```

图中：设置自上而下**逐层覆盖**：工作区设置覆盖用户设置，因此团队可以通过提交 `.vscode/settings.json`
统一格式化行为；语言特定设置只对该语言生效。

``` json
// settings.json（用户或工作区）
{
  "editor.formatOnSave": true,
  "editor.rulers": [100],
  "editor.tabSize": 4,
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "files.eol": "\n",                           // 统一 LF，见 CRLF 与 LF
  "[python]": { "editor.defaultFormatter": "charliermarsh.ruff" },
  "[cpp]": { "editor.defaultFormatter": "ms-vscode.cpptools" },
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "git.autofetch": true,
  "workbench.colorTheme": "Default Dark Modern"
}
```

打开方式：`Ctrl+,` 图形界面，或命令面板 `Preferences: Open User Settings (JSON)`。换行符问题见
[CRLF 与 LF](0145_X_CRLF.md)。

## Profiles（配置文件）

**Profile** 把"设置 + 扩展 + 快捷键 + 代码片段 + UI 状态"打包成可切换的一套：例如
"Python"、"C++"、"Web"、"写作"，各自只装需要的扩展。

``` text
左下角齿轮 → Profiles → Create Profile → 选择包含的内容 → 可导出/导入/ 分享链接
```

## 设置同步（Settings Sync）

内置的 **Settings Sync** 通过微软/GitHub 账号在多台机器同步：设置、快捷键、代码片段、扩展、UI 状态。

``` text
左下角账户图标 → Turn on Settings Sync → 选择同步内容 → 登录 GitHub 或 Microsoft
命令面板：Settings Sync: Show Synced Data / Show Settings Sync Log
```

| 同步内容                                       | 说明                                                                              |
| ------------------------------------------ | ------------------------------------------------------------------------------- |
| Settings、Keyboard Shortcuts、Snippets、Tasks | 配置类                                                                             |
| Extensions                                 | 扩展列表（各机器自动安装）                                                                   |
| UI State、Profiles                          | 界面布局、配置文件                                                                       |
| 排除项                                        | `settingsSync.ignoredSettings`、`settingsSync.ignoredExtensions` 排除机器相关设置（路径、字体） |

**冲突与回滚**：同步数据有版本历史（`Show Synced Data` →
恢复到某个时间点）。机器特有的设置（路径、代理）应放入**工作区设置**或加入忽略列表。

## 不依赖云的方案：dotfiles

把配置放进 Git 仓库管理，在新机器上一键恢复：

``` bash
# dotfiles 仓库中保存 settings.json、keybindings.json、extensions.txt
code --list-extensions > extensions.txt
cat extensions.txt | xargs -L1 code --install-extension      # 在新机器批量安装
ln -s ~/dotfiles/vscode/settings.json ~/.config/Code/User/settings.json     # Linux 路径；Windows %APPDATA%\Code\User
```

配置目录：Windows `%APPDATA%\Code\User`、macOS `~/Library/Application
Support/Code/User`、Linux `~/.config/Code/User`；dotfiles 管理见 [Git
配置](0112_Tools_Git_config.md)。

## 性能与排错

| 问题       | 处理                                                                                       |
| -------- | ---------------------------------------------------------------------------------------- |
| 启动慢/卡顿   | `Developer: Show Running Extensions` 查看各扩展激活耗时；`Developer: Startup Performance`；禁用不用的扩展  |
| 隔离排查问题   | `code --disable-extensions` 或 `Help → Troubleshoot → Start Extension Bisect`（二分定位出问题的扩展） |
| 文件监视占满   | `files.watcherExclude` 排除 `node_modules`、`build`；Linux 调高 `fs.inotify.max_user_watches`  |
| 内网无法安装扩展 | 使用 `.vsix` 离线包或配置代理 `http.proxy`，见 [Git 代理](0113_Tools_Git_config_proxy.md)              |
| 扩展冲突     | 例如 cpptools 与 clangd 同时提供 IntelliSense，需要关闭其一                                            |

## 常见问题

1.  **同步后另一台机器路径错误**：把路径类设置放入工作区或忽略同步。
2.  **团队想统一设置**：提交 `.vscode/settings.json` 与
    `extensions.json`；不要提交个人偏好（主题、字体）。
3.  **扩展自动更新导致行为变化**：设置 `extensions.autoUpdate` 或固定版本。
4.  **想用同一配置于 Remote 环境**：Remote 端扩展单独安装，`remote.SSH.defaultExtensions`
    自动安装，见 [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)。

## 相关文章

  - [VS Code](0299_Windows_VSCode.md)
  - [Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md)
  - [VS Code 调试配置](0537_Programing_Debug_VSCode.md)
  - [EditorConfig](0552_Programing_Format_EditorConfig.md)
