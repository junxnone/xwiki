-----

| Title     | Tools Jupyter ipywidgets                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-17T09:52:25Z`                               |
| Updated @ | `2026-12-17T09:52:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/890) |

-----

# ipywidgets

ipywidgets 为 Notebook 提供交互控件（滑块、下拉框、按钮等），通过 Python
对象与浏览器前端双向同步，适合做参数调节、数据探索和轻量演示。运行环境见
[JupyterLab](0065_Tools_Jupyter_JupyterLab.md)。

## 安装

``` bash
pip install ipywidgets
# JupyterLab 3+ 和 Notebook 7 通常无需额外启用扩展
```

## 快速交互：interact

`interact` 根据参数类型自动生成控件，并在控件变化时重新调用函数：

``` python
from ipywidgets import interact

@interact(x=(0, 10), name="world")
def show(x=5, name="world"):
    print(f"{name}: {x ** 2}")
```

| 参数写法              | 生成的控件       |
| ----------------- | ----------- |
| `(0, 10)`         | 整数滑块        |
| `(0.0, 1.0, 0.1)` | 浮点滑块，步长 0.1 |
| `["a", "b"]`      | 下拉框         |
| `True` / `False`  | 复选框         |
| `"text"`          | 文本框         |

## 常用控件

``` python
import ipywidgets as w

slider = w.IntSlider(value=5, min=0, max=10, description="n")
drop = w.Dropdown(options=["mean", "sum", "max"], description="agg")
button = w.Button(description="Run")
out = w.Output()

display(slider, drop, button, out)
```

| 类别 | 控件                                                         |
| -- | ---------------------------------------------------------- |
| 数值 | `IntSlider`、`FloatSlider`、`IntText`、`FloatRangeSlider`     |
| 选择 | `Dropdown`、`RadioButtons`、`SelectMultiple`、`ToggleButtons` |
| 布尔 | `Checkbox`、`ToggleButton`                                  |
| 文本 | `Text`、`Textarea`、`HTML`                                   |
| 其他 | `DatePicker`、`ColorPicker`、`FileUpload`、`Button`           |

## 事件与联动

用 `observe` 监听值变化，用 `on_click` 处理按钮事件，结果通过 `Output` 控件显示：

``` python
def on_change(change):
    with out:
        out.clear_output()
        print("new value:", change["new"])

slider.observe(on_change, names="value")

def on_click(_):
    with out:
        print("clicked")

button.on_click(on_click)
```

用 `jslink` / `link` 可以把两个控件的值直接绑定，不必写回调：

``` python
a = w.IntSlider(); b = w.IntText()
w.jslink((a, "value"), (b, "value"))
```

## 布局

``` python
w.VBox([slider, w.HBox([drop, button]), out])
```

`HBox` 水平排列、`VBox` 垂直排列，`Tab`、`Accordion` 用于分组；样式用
`layout=w.Layout(width="50%")`。

## 与 pandas 结合

用滑块动态筛选 DataFrame：

``` python
import pandas as pd
df = pd.DataFrame({"x": range(100), "y": range(100)})

@interact(n=(5, 50, 5))
def head(n=10):
    display(df.head(n))
```

绘图类的动态刷新可参考 [动态显示图片](0072_Tools_Jupyter_ShowImageDynamic.md)。

## 注意

  - 控件状态保存在 Kernel 中，Kernel 重启后控件失效；导出为静态 HTML 时控件默认不可交互（见
    [nbconvert](0891_Tools_Jupyter_nbconvert.md)）。
  - 需要脱离 Notebook 部署成 Web 应用时，可选
    Voilà、[Streamlit](0294_Programing_Python_Tools_Streamlit.md) 等。

## Reference

  - [ipywidgets Documentation](https://ipywidgets.readthedocs.io/)
  - [Voilà](https://voila.readthedocs.io/)
