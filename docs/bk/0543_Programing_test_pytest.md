-----

| Title     | Programing test pytest                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:16:08Z`                               |
| Updated @ | `2026-12-01T01:16:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/543) |

-----

# pytest

**pytest** 是 Python 事实标准的**测试框架**：测试就是普通函数，断言就是 `assert`，**fixture**
管理资源，**参数化**一行生成多组用例，插件生态丰富（覆盖率、并行、mock、异步）。比标准库 `unittest`
简洁得多。测试总览见 [测试概览](0231_Programing_test.md)，Python 调试见 [Python
Debug](0321_Programing_Python_Debug.md)。

## 安装与最小例子

``` bash
pip install pytest pytest-cov pytest-xdist pytest-mock       # 见 pip / uv
uv add --dev pytest                                           # 见 uv
```

``` python
# calc.py
def add(a, b): return a + b
def divide(a, b): return a / b

# test_calc.py（文件名 test_*.py 或 *_test.py，函数名 test_*）
import pytest
from calc import add, divide

def test_add():
    assert add(2, 3) == 5

def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)

def test_float():
    assert 0.1 + 0.2 == pytest.approx(0.3)
```

``` bash
pytest                          # 自动发现并运行
pytest -v                       # 详细
pytest tests/test_calc.py::test_add          # 单个用例
pytest -k "add or divide"       # 按名称表达式
pytest -m "not slow"            # 按标记
pytest -x                       # 首次失败即停
pytest --lf / --ff              # 只跑上次失败的 / 先跑失败的
pytest -s                       # 不捕获输出（看 print）
pytest --pdb                    # 失败时进入 pdb，见 pdb 与 ipdb
```

失败时 pytest 重写断言，显示详细差异：

``` text
>       assert add(2, 3) == 6
E       assert 5 == 6
E        +  where 5 = add(2, 3)
```

## fixture：资源与依赖注入

``` python
# conftest.py（同目录及子目录的测试自动可用）
import pytest

@pytest.fixture
def user():
    return {"name": "alice", "age": 30}

@pytest.fixture(scope="module")                 # 作用域：function(默认) / class / module / package / session
def db():
    conn = connect(":memory:")                  # setup
    yield conn                                  # 测试运行
    conn.close()                                # teardown（无论成功失败都执行）

@pytest.fixture
def tmp_config(tmp_path):                       # 内置 fixture：tmp_path 临时目录
    p = tmp_path / "cfg.toml"
    p.write_text("debug = true")
    return p

def test_user(user, db):                        # 参数名即 fixture 名，自动注入
    assert user["age"] > 18
```

| 内置 fixture                      | 作用                                                       |
| ------------------------------- | -------------------------------------------------------- |
| `tmp_path` / `tmp_path_factory` | 临时目录                                                     |
| `monkeypatch`                   | 修改属性/环境变量/字典，测试后自动还原                                     |
| `capsys` / `caplog`             | 捕获输出 / 日志                                                |
| `request`                       | 访问当前测试信息                                                 |
| `mocker`（pytest-mock）           | unittest.mock 的封装，见 [mock](0544_Programing_test_mock.md) |
| `cache`                         | 跨运行的缓存                                                   |

``` mermaid
flowchart LR
    T["测试函数 声明参数 db user"] --> R["pytest 查找同名 fixture 先 conftest 再模块"]
    R --> S["按作用域创建 setup yield 前"]
    S --> U["运行测试"]
    U --> D["teardown yield 后 逆序执行"]
```

图中：fixture 通过**参数名依赖注入**，创建顺序按依赖自动解析；`yield`
之前是准备、之后是清理，按**作用域**决定复用范围（`session`
整个测试会话只创建一次）。

## 参数化

``` python
@pytest.mark.parametrize("a,b,expected", [(1, 2, 3), (0, 0, 0), (-1, 1, 0)])
def test_add_param(a, b, expected):
    assert add(a, b) == expected

@pytest.mark.parametrize("x", [1, 2], ids=["one", "two"])
@pytest.mark.parametrize("y", ["a", "b"])           # 叠加：笛卡尔积 4 个用例
def test_matrix(x, y): ...

@pytest.fixture(params=["sqlite", "postgres"])      # fixture 参数化：所有使用它的测试跑两遍
def backend(request): return make_backend(request.param)
```

## 标记与跳过

``` python
@pytest.mark.slow
def test_big(): ...

@pytest.mark.skip(reason="未实现")
@pytest.mark.skipif(sys.platform == "win32", reason="Linux only")
@pytest.mark.xfail(reason="已知 bug #123", strict=True)       # 预期失败；strict：意外通过则报错
```

``` ini
# pytest.ini / pyproject.toml
[pytest]
addopts = -ra -q --strict-markers --cov=src --cov-report=term-missing
markers =
    slow: 慢速测试
testpaths = tests
```

``` toml
# pyproject.toml（推荐）
[tool.pytest.ini_options]
addopts = "-ra --strict-markers"
markers = ["slow: slow tests"]
testpaths = ["tests"]
```

配置格式见 [TOML](0558_Doc_TOML.md)。

## 常用插件

| 插件                      | 作用                                                                            |
| ----------------------- | ----------------------------------------------------------------------------- |
| **pytest-cov**          | 覆盖率：`--cov=pkg --cov-report=html`，见 [测试覆盖率](0545_Programing_test_Coverage.md) |
| **pytest-xdist**        | 并行：`pytest -n auto`                                                           |
| **pytest-mock**         | `mocker` fixture，见 [mock](0544_Programing_test_mock.md)                       |
| pytest-asyncio / anyio  | 异步测试                                                                          |
| pytest-timeout          | 超时保护                                                                          |
| pytest-randomly         | 随机顺序，暴露测试间依赖                                                                  |
| pytest-benchmark        | 性能基准                                                                          |
| hypothesis              | **属性测试**，自动生成输入                                                               |
| pytest-django / flask   | 框架集成                                                                          |
| responses / httpx\_mock | HTTP 模拟                                                                       |
| pytest-html / allure    | 报告                                                                            |

## 组织与最佳实践

``` text
project/
├── src/mypkg/...
├── tests/
│   ├── conftest.py            # 共享 fixture
│   ├── unit/test_calc.py
│   └── integration/test_api.py      # 见 集成测试与回归测试
└── pyproject.toml
```

1.  测试**独立**、可任意顺序运行（随机顺序检验）；
2.  一个测试关注一个行为，名称描述预期（`test_divide_by_zero_raises`）；
3.  用 fixture 管理资源，避免全局状态；
4.  外部依赖（网络、数据库、时间）用 [mock](0544_Programing_test_mock.md) 或测试替身隔离；
5.  慢测试打 `slow` 标记，CI 分层运行，见
    [集成测试与回归测试](0546_Programing_test_Integration.md)；
6.  覆盖率是线索不是目标，见 [测试覆盖率](0545_Programing_test_Coverage.md)。

## CI 示例

``` yaml
- uses: actions/setup-python@v5
  with: { python-version: "3.12", cache: pip }
- run: pip install -e .[test]
- run: pytest -n auto --cov=src --cov-report=xml --junitxml=report.xml
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: test-reports, path: "report.xml\ncoverage.xml" }
```

见 [GitHub
Actions](0122_Tools_Github_actions.md)、[矩阵构建](0484_Tools_Github_actions_Matrix.md)（多
Python 版本）、[缓存依赖](0485_Tools_Github_actions_Cache.md)。

## 常见问题

1.  **`fixture 'xxx' not found`**：fixture 不在可见作用域（放进
    `conftest.py`），或拼写错误。
2.  **`ModuleNotFoundError`（导入被测代码）**：用 `pip install -e .` 可编辑安装，或配置
    `pythonpath`。
3.  **测试顺序影响结果**：存在共享状态；`pytest-randomly` 暴露。
4.  **断言没有详情**：不要用 `assert x, y` 之外的 `assertTrue`；pytest 的重写只对 `assert`
    生效。
5.  **想调试失败用例**：`--pdb`、`-x --lf`，或 PyCharm/VS Code 调试，见
    [PyCharm](0493_Tools_IDE_PyCharm.md)、[VS Code
    调试配置](0537_Programing_Debug_VSCode.md)。
6.  **与 unittest 共存**：pytest 可直接运行 `unittest.TestCase`。

## 相关文章

  - [mock](0544_Programing_test_mock.md)
  - [测试覆盖率 gcov lcov](0545_Programing_test_Coverage.md)
  - [ruff](0550_Programing_Lint_ruff.md)
  - [测试概览](0231_Programing_test.md)
