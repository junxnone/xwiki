-----

| Title     | Tools Gradio                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T10:17:21Z`                               |
| Updated @ | `2026-12-17T10:17:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/960) |

-----

# Gradio

Gradio 用几行 Python
把一个函数包装成**网页界面**：输入框、图片上传、麦克风、滑块……运行后得到一个本地网页（可生成公开临时链接分享）。最初为机器学习模型演示而生，也很适合给数据处理脚本、分析函数做一个简单的界面。同类工具见
[Streamlit](0294_Programing_Python_Tools_Streamlit.md)、[Dash](0961_Tools_Dash.md)。

## 安装与最小示例

``` bash
pip install gradio
```

``` python
import gradio as gr

def greet(name, times):
    return ("Hello, " + name + "! ") * int(times)

demo = gr.Interface(
    fn=greet,
    inputs=[gr.Textbox(label="姓名"), gr.Slider(1, 5, value=1, step=1, label="次数")],
    outputs=gr.Textbox(label="结果"),
    title="Greeter",
)

demo.launch()                    # 默认 http://127.0.0.1:7860
```

三要素：**函数 + 输入组件 + 输出组件**，组件的值顺序对应函数的参数和返回值。

## 常用组件

| 组件                                                 | 用途        | 函数收到的类型                                        |
| -------------------------------------------------- | --------- | ---------------------------------------------- |
| `Textbox` / `Number`                               | 文本 / 数字   | `str` / `float`                                |
| `Slider` / `Checkbox` / `Dropdown` / `Radio`       | 选择类       | 对应值                                            |
| `Image`                                            | 图片上传 / 展示 | `numpy.ndarray`（可 `type="pil"` / `"filepath"`） |
| `Audio` / `Video`                                  | 音视频       | 路径或数组                                          |
| `File` / `UploadButton`                            | 文件        | 文件路径                                           |
| `Dataframe`                                        | 表格        | `pandas.DataFrame`                             |
| `Plot` / `LinePlot` / `BarPlot`                    | 图表        | Matplotlib / Plotly 的 Figure                   |
| `Gallery` / `Label` / `JSON` / `HTML` / `Markdown` | 展示        |                                                |

`Image` 组件传入函数的数组形状是 `(H, W, 3)`，数组的处理见 [shape 与
reshape](0896_Tools_Numpy_Reshape.md)。

## 数据分析工具的例子

上传 csv，输出概览与图表：

``` python
import gradio as gr
import pandas as pd
import matplotlib.pyplot as plt

def analyze(file, column):
    df = pd.read_csv(file.name)                    # 新版本 file 是路径字符串时直接 pd.read_csv(file)
    fig, ax = plt.subplots()
    df[column].plot.hist(ax=ax, bins=20)
    return df.describe().reset_index(), fig        # 返回 DataFrame 和 Figure

demo = gr.Interface(
    analyze,
    inputs=[gr.File(label="CSV"), gr.Textbox(label="列名")],
    outputs=[gr.Dataframe(), gr.Plot()],
)
demo.launch()
```

概要统计与画图方法见 [head tail info
describe](0915_Pandas_UseCase_HeadInfoDescribe.md)、[plot 折线 柱状
散点](0951_Pandas_Visualization_plot.md)。

## Blocks：自由布局与交互

`Interface` 适合「输入 → 输出」的简单场景；复杂界面用 `Blocks`：

``` python
with gr.Blocks(title="Demo") as demo:
    gr.Markdown("# 数据查看器")
    with gr.Row():
        with gr.Column(scale=1):
            f = gr.File(label="CSV")
            n = gr.Slider(1, 100, value=10, label="行数")
            btn = gr.Button("显示", variant="primary")
        with gr.Column(scale=3):
            out = gr.Dataframe()

    btn.click(fn=lambda f, n: pd.read_csv(f).head(int(n)), inputs=[f, n], outputs=out)

demo.launch()
```

事件：`click`、`change`、`submit`、`select`、`upload`。`gr.State`
保存会话状态，`gr.Tab` 做多页。

## 聊天界面

``` python
def reply(message, history):
    return "你说：" + message

gr.ChatInterface(reply).launch()
```

流式输出时让函数 `yield` 逐步返回。

## 部署与分享

``` python
demo.launch(share=True)                  # 生成 72 小时有效的 *.gradio.live 公网链接
demo.launch(server_name="0.0.0.0", server_port=7860, auth=("user", "pwd"))     # 局域网 / 服务器，加简单口令
demo.queue(max_size=20).launch()         # 排队，防止并发过多
```

| 方式                  | 说明                                                                                                   |
| ------------------- | ---------------------------------------------------------------------------------------------------- |
| `share=True`        | 临时公网隧道，适合演示；**数据经过第三方中转，不要用于敏感数据**                                                                   |
| 自己的服务器              | `server_name="0.0.0.0"` + 反向代理，参考 [远程访问 Jupyter](0893_Tools_Jupyter_RemoteAccess.md) 的 SSH 转发 / 代理做法 |
| Hugging Face Spaces | 免费托管 Gradio 应用                                                                                       |
| Docker              | 与其他服务一样容器化，见 [Docker](0044_Hypervisor_Docker.md)                                                     |

## 与 Jupyter 配合

``` python
demo.launch(inline=True)                 # 在 Notebook 单元格里内嵌
```

控件级别的简单交互用 [ipywidgets](0890_Tools_Jupyter_ipywidgets.md) 更轻；要做成独立网页再用
Gradio。

## 对比

|      | Gradio            | Streamlit       | Dash              |
| ---- | ----------------- | --------------- | ----------------- |
| 核心模型 | 函数 + 组件           | 脚本自上而下重跑        | 回调函数              |
| 上手   | 极快                | 很快              | 较慢（需要 HTML 组件、回调） |
| 擅长   | ML 模型演示、输入输出明确的工具 | 数据看板            | 企业级定制仪表盘          |
| 状态管理 | `gr.State`        | `session_state` | `dcc.Store`       |

## 常见问题

| 现象                 | 处理                                                |
| ------------------ | ------------------------------------------------- |
| 端口被占用              | `launch(server_port=7861)` 或 `GRADIO_SERVER_PORT` |
| 上传大文件失败            | 检查 `max_file_size` 与代理的请求体限制                      |
| 函数返回的 numpy 图像颜色不对 | RGB / BGR 顺序（OpenCV 是 BGR）                        |
| 界面卡住               | 长任务加 `queue()`，并在函数里用 `gr.Progress` 报告进度          |
| 版本升级后组件参数变了        | Gradio 迭代很快，3 → 4 → 5 有较多破坏性变更，固定版本               |

## Reference

  - [Gradio documentation](https://www.gradio.app/docs)
  - [Gradio Guides](https://www.gradio.app/guides)
