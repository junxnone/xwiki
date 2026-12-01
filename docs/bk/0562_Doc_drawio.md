-----

| Title     | Doc drawio                                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:29:21Z`                               |
| Updated @ | `2026-12-01T01:29:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/562) |

-----

# draw.io

**draw.io**（现名
**diagrams.net**）是**免费、开源、基于浏览器**的**图形化绘图工具**：拖拽绘制流程图、架构图、UML、网络拓扑、思维导图、电路图等，有桌面版、VS
Code 扩展、Confluence/Notion 集成。与"文本即图"的
[Mermaid](0242_Doc_Mermaid.md)、[PlantUML](0560_Doc_PlantUML.md)、[Graphviz](0561_Doc_Graphviz.md)
互补：**需要精细排版、自定义图标、演示级美观**时用 draw.io；**需要版本管理与自动化**时用文本图。

## 使用方式

| 方式                                      | 说明                                                                                                                               |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **在线** `app.diagrams.net`               | 无需安装，文件可存本地（下载）、Google Drive、OneDrive、GitHub、GitLab、Dropbox；**不会上传到作者服务器**（存储由你选）                                                |
| **桌面版**（Win/macOS/Linux）                | 离线使用，`winget install JGraph.Draw`，见 [winget](0523_Programing_Package_winget.md)；Linux 用 deb/AppImage/snap                        |
| **VS Code 扩展**                          | `hediet.vscode-drawio`：直接编辑 `*.drawio`、`*.drawio.svg`、`*.drawio.png`，在仓库里画图，见 [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md) |
| **JetBrains 插件**                        | Diagrams.net Integration                                                                                                         |
| **Confluence/Jira/Notion/Nextcloud 插件** | 团队 Wiki 内嵌编辑                                                                                                                     |
| **自托管**                                 | `docker run -p 8080:8080 jgraph/drawio`，内网使用                                                                                     |
| **CLI 导出**                              | `drawio -x -f svg -o out.svg in.drawio`（桌面版命令行），用于 CI                                                                            |

## 文件格式与版本管理

| 格式                                | 说明                                                                                                        |
| --------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `.drawio`                         | **XML**（mxGraph 模型），默认压缩的 Base64；可设置**不压缩**以便 `git diff`（文件 → 属性 → 取消 *Compressed*）                       |
| **`.drawio.svg` / `.drawio.png`** | **嵌入了源数据的图片**：既能直接在 README/Markdown 里显示，又能再次用 draw.io 打开编辑——**推荐用于文档**，见 [图像](0139_Doc_Markdown_Image.md) |
| `.xml`                            | 导出 XML                                                                                                    |
| `.vsdx`                           | 导入/导出 Visio                                                                                               |

``` markdown
![系统架构](docs/img/architecture.drawio.svg)      <!-- GitHub 直接渲染，双击源文件可重新编辑 -->
```

提交 `.drawio.svg`/`.drawio` 源文件到 Git，评审者可见图；设置不压缩后 XML 的变化也能在 [git
diff](0277_Tools_Git_diff.md) 中看到（节点位置、文字），虽不如文本图直观；复杂的图建议**图变更必须附截图**，见
[Code Review](0480_Tools_Github_CodeReview.md)。

## 界面与基本操作

``` text
左侧：形状库（General、Flowchart、UML、Entity Relation、Network、AWS、Azure、GCP、Kubernetes、Cisco …，More Shapes 可添加）
中间：画布（Ctrl+滚轮缩放，空格拖动，网格与对齐线）
右侧：Format 面板（样式、文字、排列、Arrange）
```

| 操作       | 方法                                                                                                              |
| -------- | --------------------------------------------------------------------------------------------------------------- |
| 添加形状     | 从左侧拖入；双击空白处弹出快速选择；`Ctrl+Shift+F` 搜索形状                                                                           |
| 连线       | 悬停形状出现蓝色箭头，拖到目标；连线可编辑路由、箭头、虚线                                                                                   |
| 快速复制     | 选中后按住 `Ctrl` 拖动；`Ctrl+D` 复制                                                                                     |
| 对齐/分布    | Arrange → Align / Distribute；开启网格与引导线                                                                           |
| 分组/容器    | `Ctrl+G` 分组；**泳道/容器**（Swimlane、Container）嵌套布局                                                                   |
| 图层       | `Ctrl+Shift+L` 图层面板，分层管理背景、标注                                                                                   |
| **自动布局** | Arrange → Layout：Vertical/Horizontal Flow、Tree、Organic、Circle                                                   |
| 插入       | Arrange → Insert → **Text/Mermaid/PlantUML/CSV/Advanced**（可直接粘贴 Mermaid 文本生成图，见 [Mermaid](0242_Doc_Mermaid.md)） |
| 数学公式     | 勾选 *Formatted Text* 并写 `$$...$$`，见 [数学公式 LaTeX](0555_Doc_Markdown_Math.md)                                      |
| 链接/提示    | 形状可设链接、Tooltip，用于交互式文档                                                                                          |
| 导出       | File → Export as → PNG/SVG/PDF/JPEG/HTML；勾选 *Include a copy of my diagram* 嵌入源数据                                |
| 快捷键      | `Ctrl+Z/Y` 撤销重做；`Ctrl+E` 编辑样式；`F2` 编辑文字                                                                         |

## 常见图的实践

| 图类型      | 要点                                                                                                                |
| -------- | ----------------------------------------------------------------------------------------------------------------- |
| **架构图**  | 用图标库（AWS/K8s）保持语义一致；分层（接入层/服务层/数据层）用容器框；箭头方向表示调用/数据流并标协议                                                          |
| **流程图**  | 统一形状含义（矩形=处理、菱形=判断、圆角=起止）；一个入口一个出口                                                                                |
| **网络拓扑** | Network 形状库；标注 IP/VLAN；见 [Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark) 抓包分析时的位置示意 |
| **UML**  | 类图/时序图可用，但文本版（PlantUML）更易维护                                                                                       |
| **泳道图**  | 跨角色流程，Swimlane 容器                                                                                                 |
| 模板       | File → New from Template：流程、组织、线框图等                                                                               |

## 与文本图的选择

| 维度        | draw.io            | Mermaid / PlantUML / Graphviz |
| --------- | ------------------ | ----------------------------- |
| 上手        | **所见即所得**          | 需学语法                          |
| 版本管理/评审   | diff 困难（XML）       | **文本 diff 清晰**                |
| 自动化/CI 生成 | 可 CLI，但图本身手工维护     | **易于程序生成**                    |
| 排版美观度     | **完全可控**，演示级       | 自动布局，风格受限                     |
| 自定义图标/复杂图 | **强**              | 受限                            |
| 平台原生渲染    | `.drawio.svg` 作为图片 | Mermaid GitHub 原生             |
| 适用        | 架构图、演示、白板讨论        | 随代码更新的流程/时序/依赖图               |

实践：**经常变动且与代码紧耦合的图用文本图**；**对外展示的架构大图**用 draw.io。

## 常见问题

1.  **图片里的文字在 GitHub 上缺失字体/错位**：导出 SVG 时勾选 *Embed fonts* 或"将文字转为路径"；或导出
    PNG。
2.  **`.drawio.svg` 在不同浏览器显示不同**：避免自定义 HTML 文本，使用 *Formatted Text*
    关闭、改用普通文本。
3.  **协作编辑**：在线版配合 Google Drive/OneDrive 实时协作；或 Git 工作流 + 合并前由一人维护。
4.  **文件很大**：压缩、减少嵌入图片，使用图标库而非嵌入位图。
5.  **想把图嵌进 Markdown 文档站点**：见
    [docsify](0130_Tools_Github_Pages_docsify.md)、[MkDocs](0565_Doc_Tools_MkDocs.md)，直接引用
    `.drawio.svg`。
6.  **隐私**：自托管版本或离线桌面版，避免内部架构外泄。

## 相关文章

  - [Mermaid](0242_Doc_Mermaid.md)
  - [PlantUML](0560_Doc_PlantUML.md)
  - [Graphviz](0561_Doc_Graphviz.md)
  - [图像](0139_Doc_Markdown_Image.md)
