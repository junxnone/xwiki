-----

| Title     | Tools Dash                                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:23Z`                               |
| Updated @ | `2026-12-17T10:17:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/961) |

-----

# Dash

Dash 是 Plotly 出品的 **Python Web 应用框架**，用纯 Python 编写交互式数据仪表盘：布局用 Python
对象描述 HTML 和图表组件，交互用**回调函数**（callback）连接组件的输入与输出。底层是 Flask +
React，部署成普通 Web 服务。图表部分见 [Plotly](0958_Tools_Plotly.md)。

## 安装与最小应用

``` bash
pip install dash pandas
```

``` python
from dash import Dash, html, dcc, Input, Output
import plotly.express as px

df = px.data.gapminder()

app = Dash(__name__)

app.layout = html.Div([
    html.H2("人均 GDP 与预期寿命"),
    dcc.Dropdown(sorted(df["continent"].unique()), "Asia", id="continent"),
    dcc.Slider(int(df.year.min()), int(df.year.max()), step=5, value=2007, id="year",
               marks={int(y): str(y) for y in df.year.unique()}),
    dcc.Graph(id="chart"),
])

@app.callback(Output("chart", "figure"), Input("continent", "value"), Input("year", "value"))
def update(continent, year):
    d = df[(df["continent"] == continent) & (df["year"] == year)]
    return px.scatter(d, x="gdpPercap", y="lifeExp", size="pop", hover_name="country", log_x=True)

if __name__ == "__main__":
    app.run(debug=True)            # http://127.0.0.1:8050
```

## 核心概念

| 概念       | 说明                                                               |
| -------- | ---------------------------------------------------------------- |
| `layout` | 页面的组件树，由 `html.*`（对应 HTML 标签）、`dcc.*`（图表、下拉、滑块）、`dash_table` 等组成 |
| 组件 `id`  | 回调通过 `id` 引用组件                                                   |
| `Input`  | 回调的输入：某个组件的某个属性（如 `value`）                                       |
| `Output` | 回调要更新的组件属性（如 `figure`、`children`）                                |
| `State`  | 读取值但**不触发**回调（如点击按钮时才用文本框内容）                                     |
| 回调       | 输入变化 → 自动调用函数 → 更新输出                                             |

回调是**纯函数**：只依赖参数，不要在其中修改全局变量（多个用户 / 多进程时会出错）。

## 常用组件

``` python
from dash import dash_table, dcc, html

dash_table.DataTable(df.to_dict("records"), page_size=10, sort_action="native", filter_action="native")
dcc.Graph(figure=fig)
dcc.Input(id="name", type="text", debounce=True)
dcc.DatePickerRange(id="dates")
dcc.Tabs([dcc.Tab(label="A", children=...), dcc.Tab(label="B", children=...)])
dcc.Store(id="cache", data={})              # 浏览器端存储
dcc.Download(id="download")                 # 配合回调下载文件
dcc.Interval(id="tick", interval=5000)      # 定时触发（每 5 秒刷新）
```

表格来自 pandas，见 [DataFrame](0182_Pandas_DataFrame.md)；筛选逻辑可复用
[条件筛选](0201_Pandas_UseCase_condition.md)、[query](0918_Pandas_UseCase_query.md)。

## 样式与布局

  - 原生 CSS：`style={"display": "flex", "gap": "1rem"}`，或 `assets/` 目录下的
    css 自动加载；
  - `dash-bootstrap-components`（dbc）提供栅格和主题，更易做出整齐的页面：

<!-- end list -->

``` python
import dash_bootstrap_components as dbc
app = Dash(__name__, external_stylesheets=[dbc.themes.BOOTSTRAP])
dbc.Row([dbc.Col(left, md=3), dbc.Col(right, md=9)])
```

## 回调进阶

``` python
@app.callback(
    Output("table", "data"), Output("summary", "children"),     # 多个输出
    Input("go", "n_clicks"), State("query", "value"),            # 按钮触发，读取文本框
    prevent_initial_call=True,                                   # 页面加载时不执行
)
def search(n, q): ...
```

  - **图表联动**：用 `clickData`、`selectedData` 作为 `Input`，点击一个图过滤另一个图；
  - **模式匹配回调**（`ALL`、`MATCH`）：处理动态生成的组件；
  - **后台回调** / 缓存：耗时计算用 `background=True`，或
    `flask_caching`、`functools.lru_cache`。

## 性能

| 问题          | 做法                                                                                                        |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| 每次回调都重新读大文件 | 启动时加载一次到全局只读变量，或用缓存                                                                                       |
| 数据太大，图卡顿    | 服务端先聚合 / 抽样再绘图，见 [groupby](0938_Pandas_UseCase_groupby.md)、[resample](0944_Pandas_TimeSeries_resample.md) |
| 点数很多        | `render_mode="webgl"`                                                                                     |
| 回调很多，互相触发   | 合并回调、用 `Patch` 做局部更新                                                                                      |

可以把大表先存成 Parquet，加快启动读取，见 [读写
Parquet](0913_Pandas_UseCase_IO_Parquet.md)。

## 部署

``` python
server = app.server          # Flask 实例，供 WSGI 服务器使用
```

``` bash
pip install gunicorn
gunicorn app:server -b 0.0.0.0:8050 --workers 4
```

  - 前面放 Nginx 反向代理，配置 HTTPS；
  - 多进程时每个进程各有一份内存，**不要把用户状态存进全局变量**，放 `dcc.Store` 或外部存储（Redis、数据库，见
    [读写数据库 SQL](0914_Pandas_UseCase_IO_SQL.md)）；
  - 容器化部署见 [Docker](0044_Hypervisor_Docker.md)。

## 与其他框架对比

| 框架                                                     | 特点                     |
| ------------------------------------------------------ | ---------------------- |
| Dash                                                   | 回调式、组件化，定制能力强，适合正式的仪表盘 |
| [Streamlit](0294_Programing_Python_Tools_Streamlit.md) | 脚本式，上手最快，适合快速原型        |
| [Gradio](0960_Tools_Gradio.md)                         | 函数包装成界面，适合模型演示         |
| [Bokeh](0959_Tools_Bokeh.md) Server                    | 与 Bokeh 图表深度集成         |

## 常见问题

| 现象                           | 处理                                                                   |
| ---------------------------- | -------------------------------------------------------------------- |
| `Duplicate callback outputs` | 同一个 Output 不能被两个回调更新，合并或用 `allow_duplicate=True`                     |
| 回调不触发                        | `id` 拼错、组件在回调注册时不在 layout（动态组件需 `suppress_callback_exceptions=True`） |
| 页面刷新后状态丢失                    | 用 `dcc.Store(storage_type="session")`                                |
| `app.run_server` 报错          | Dash 2.x 后改为 `app.run`                                               |
| 不想写 HTML / CSS               | 使用 dbc 或改用 Streamlit / Gradio                                        |

## Reference

  - [Dash documentation](https://dash.plotly.com/)
  - [Dash Bootstrap
    Components](https://dash-bootstrap-components.opensource.faculty.ai/)
  - [Dash deployment](https://dash.plotly.com/deployment)
