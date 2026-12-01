-----

| Title     | Doc PlantUML                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:29:11Z`                               |
| Updated @ | `2026-12-01T01:29:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/560) |

-----

# PlantUML

**PlantUML** 用**纯文本描述**生成 **UML
与其他图**：时序图、类图、用例图、活动图、组件图、状态图、部署图，以及甘特图、思维导图、ER
图、网络图（nwdiag）、线框图等。文本即图，**可版本管理、可 diff、可在评审里改**，比拖拽式画图工具更适合技术文档。相比
[Mermaid](0242_Doc_Mermaid.md)（GitHub 原生渲染、语法简单）PlantUML
的**图种更全、布局与样式更可控**，但需要渲染服务或本地 Java 环境。

## 运行方式

``` mermaid
flowchart LR
    T["文本 puml 文件 或 内嵌代码块"] --> R["PlantUML 引擎 Java 加 Graphviz"]
    R --> O["输出 PNG SVG PDF ASCII"]
    R2["在线服务 plantuml.com 或 自建 Server"] --> O
    E["编辑器 IDE 插件 预览"] --> R
```

图中：PlantUML 引擎（Java 程序）把文本解析并交给 **Graphviz**（见
[Graphviz](0561_Doc_Graphviz.md)）布局，输出图片；可本地运行、使用在线/自建服务，或通过编辑器、文档工具链（Asciidoctor
Diagram、MkDocs 插件）自动渲染。

``` bash
sudo apt install plantuml graphviz default-jre             # 或下载 plantuml.jar
plantuml diagram.puml                                      # → diagram.png
plantuml -tsvg diagram.puml                                # SVG（矢量，推荐文档使用）
plantuml -tpng -o out/ docs/**/*.puml                      # 批量输出到目录
java -jar plantuml.jar -pipe -tsvg < in.puml > out.svg     # 管道方式
docker run -d -p 8080:8080 plantuml/plantuml-server:jetty  # 自建服务：http://localhost:8080
```

VS Code 安装 **PlantUML** 扩展（`jebbs.plantuml`），`Alt+D` 预览；JetBrains
系列有内置/插件，见 [VS Code
扩展与设置同步](0488_Tools_VSCode_Extensions.md)。

## 时序图

``` plantuml
@startuml
actor 用户 as U
participant "Web 前端" as W
participant "API 服务" as A
database "数据库" as D

U -> W : 登录请求
W -> A : POST /login
activate A
A -> D : 查询用户
D --> A : 用户记录
alt 密码正确
    A --> W : 200 + token
else 密码错误
    A --> W : 401
end
deactivate A
W --> U : 显示结果
@enduml
```

| 语法                                       | 含义            |
| ---------------------------------------- | ------------- |
| `->` / `-->`                             | 实线箭头 / 虚线（返回） |
| `activate`/`deactivate`                  | 生命线激活条        |
| `alt/else/end`、`opt`、`loop`、`par`        | 分支、可选、循环、并行片段 |
| `note left/right of X`                   | 注释            |
| `participant`/`actor`/`database`/`queue` | 参与者形状         |
| `== 分隔 ==`、`...延迟...`                    | 分隔线与时间间隔      |

## 类图、组件图、活动图

``` plantuml
@startuml
interface Storage { +save(data) +load(id) }
class FileStorage implements Storage
class S3Storage implements Storage
class Service { -storage: Storage +process() }
Service o--> Storage : uses
Service "1" *-- "many" Task
@enduml
```

``` plantuml
@startuml
start
:读取配置;
if (配置有效?) then (是)
  :初始化服务;
  fork
    :启动 HTTP;
  fork again
    :启动 Worker;
  end fork
else (否)
  :打印错误并退出;
  stop
endif
:运行中;
end
@enduml
```

``` plantuml
@startuml
component "Web" as web
component "API" as api
database "PostgreSQL" as db
queue "Kafka" as mq
web --> api : HTTPS
api --> db : SQL
api --> mq : publish
@enduml
```

| 图类型           | 起止标记 / 关键语法                                                  |
| ------------- | ------------------------------------------------------------ |
| 类图            | `class`、`interface`；关系 `<\|--` 继承、`*--` 组合、`o--` 聚合、`-->` 依赖 |
| 活动图           | `start`、`:动作;`、`if/then/else`、`fork`、`stop`                  |
| 组件/部署图        | `component`、`node`、`cloud`、`database`                        |
| 状态图           | `[*] --> State`、`State --> State2 : 事件`                      |
| 用例图           | `actor`、`usecase` 或 `(用例)`                                   |
| 甘特图           | `@startgantt`、`[任务] lasts 5 days`                            |
| 思维导图          | `@startmindmap`、`* 根` `** 子`                                 |
| ER 图          | `entity`、`\|\|--o{`                                          |
| 网络图           | `@startuml` + `nwdiag { network ... }`                       |
| JSON/YAML 可视化 | `@startjson`、`@startyaml`                                    |

## 样式、复用与组织

``` plantuml
@startuml
!theme plain                      ' 内置主题：plain、blueprint、cerulean ...
skinparam shadowing false
skinparam defaultFontName "Noto Sans CJK SC"      ' 中文字体
!include common.puml              ' 复用公共样式或片段
!define API(x) component x <<api>>
!$color = "#4a90d9"
@enduml
```

| 技巧                         | 说明                                                     |
| -------------------------- | ------------------------------------------------------ |
| `skinparam` / `!theme`     | 统一颜色、字体、线条                                             |
| `!include` / `!includeurl` | 复用库（C4-PlantUML 架构图、AWS/Azure 图标 stdlib）               |
| `!procedure`、变量、循环         | 编程式生成重复结构                                              |
| **C4 模型**                  | `!include <C4/C4_Container>` 画系统/容器/组件图                |
| 布局提示                       | `left to right direction`、`-[hidden]->`、`together { }` |

## 在文档里嵌入

| 环境                    | 做法                                                                                                                                           |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Markdown（GitHub）**  | **不原生支持** PlantUML：预渲染为 SVG 提交；或用在线服务图片链接（`http://www.plantuml.com/plantuml/svg/<编码>`）；GitHub 有 Mermaid 更方便，见 [Mermaid](0242_Doc_Mermaid.md) |
| **MkDocs/VitePress**  | 插件（`plantuml-markdown`、`markdown-it-plantuml`），见 [MkDocs](0565_Doc_Tools_MkDocs.md)、[VitePress](0568_Tools_Github_Pages_VitePress.md)        |
| **AsciiDoc**          | Asciidoctor Diagram 直接写 `[plantuml]` 块，见 [AsciiDoc](0559_Doc_AsciiDoc.md)                                                                    |
| **Sphinx**            | `sphinxcontrib-plantuml` 扩展，见 [Sphinx](0564_Doc_Tools_Sphinx.md)                                                                             |
| **Doxygen**           | 支持 `@startuml`，见 [Doxygen](0563_Doc_Tools_Doxygen.md)                                                                                        |
| **Pandoc**            | 过滤器 `pandoc-plantuml-filter`，见 [Pandoc](0268_Doc_Tools_pandoc.md)                                                                            |
| **Confluence/Notion** | 插件                                                                                                                                           |
| **CI**                | 流水线中批量渲染并上传产物，见 [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)                                                                            |

## 与其他图工具对比

| 工具                               | 特点                                   |
| -------------------------------- | ------------------------------------ |
| **PlantUML**                     | UML 全、样式强、需要 Java/Graphviz           |
| [Mermaid](0242_Doc_Mermaid.md)   | **GitHub/GitLab 原生**、JS 渲染、语法简洁，图种较少 |
| [Graphviz](0561_Doc_Graphviz.md) | 通用**图结构**布局（有向图、依赖图），不限 UML          |
| [draw.io](0562_Doc_drawio.md)    | 图形化拖拽，适合复杂排版与演示                      |
| D2、Structurizr                   | 新兴文本绘图 / C4 专用                       |

## 常见问题

1.  **提示 `Cannot find Graphviz`**：安装 graphviz，设置 `GRAPHVIZ_DOT`；时序图不需要
    Graphviz。
2.  **中文乱码/方块**：`skinparam defaultFontName` 设为已安装的中文字体。
3.  **图太大/布局乱**：拆分图、`left to right direction`、`scale`；隐藏连线
    `-[hidden]->`。
4.  **在线服务泄漏内部架构**：敏感图用**自建 server**或本地渲染。
5.  **版本差异**：旧版本不支持某些语法，使用最新 jar；锁定版本到 CI。
6.  **Git 里存 png 还是 puml**：提交 `.puml` 源文件，CI 渲染产物；至少同时提交 SVG 便于阅读。

## 相关文章

  - [Mermaid](0242_Doc_Mermaid.md)
  - [Graphviz](0561_Doc_Graphviz.md)
  - [draw.io](0562_Doc_drawio.md)
  - [AsciiDoc](0559_Doc_AsciiDoc.md)
