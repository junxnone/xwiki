-----

| Title     | Programing test mock                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:21:57Z`                               |
| Updated @ | `2026-12-01T01:21:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/544) |

-----

# mock

**Mock（模拟对象）**是测试里的"**替身**"：用受控的假对象代替真实依赖（网络、数据库、文件系统、时钟、第三方
API），让单元测试**快速、确定、可隔离**，并能**验证"是否按预期调用了依赖"**。理解几种替身的区别比记
API 更重要。测试总览见 [测试概览](0231_Programing_test.md)。

## 测试替身的种类

| 类型            | 作用                       | 例子                        |
| ------------- | ------------------------ | ------------------------- |
| **Dummy**     | 只占位、不被使用                 | 传入的空参数                    |
| **Stub（桩）**   | 返回**预设的固定值**，不关心如何被调用    | `get_price()` 恒返回 9.9     |
| **Fake（伪实现）** | 简化但**可工作**的实现            | 内存数据库、内存文件系统              |
| **Spy（间谍）**   | 包装真实对象并**记录调用**          | 记录发了几封邮件                  |
| **Mock（模拟）**  | 预设行为 **+ 验证交互**（调用次数、参数） | 断言 `send()` 被调用 1 次，参数为 x |

``` mermaid
flowchart LR
    T["被测代码 service"] -->|"调用"| D["依赖 真实 邮件服务 数据库 HTTP"]
    T -.->|"测试中替换为"| M["Mock Stub Fake 可控 快速 无副作用"]
    M -->|"测试验证 调用次数与参数 返回值驱动分支"| A["断言"]
```

图中：被测代码通过接口/参数使用依赖；测试时把真实依赖换成替身，既**避免副作用**（真的发邮件、扣款），又能**制造难以复现的场景**（超时、错误码），并验证交互。

## Python：unittest.mock 与 pytest-mock

``` python
# service.py
import requests
def get_user_name(uid):
    r = requests.get(f"https://api.example.com/users/{uid}", timeout=3)
    r.raise_for_status()
    return r.json()["name"]
```

``` python
# test_service.py
from unittest.mock import Mock, patch, MagicMock
import pytest, requests
from service import get_user_name

def test_get_user_name(mocker):                                   # pytest-mock 的 mocker fixture
    resp = Mock()
    resp.json.return_value = {"name": "alice"}                    # stub：设定返回值
    resp.raise_for_status.return_value = None
    get = mocker.patch("service.requests.get", return_value=resp) # 在使用处打补丁

    assert get_user_name(7) == "alice"
    get.assert_called_once_with("https://api.example.com/users/7", timeout=3)   # mock：验证交互

def test_http_error(mocker):
    mocker.patch("service.requests.get", side_effect=requests.Timeout)           # 制造异常
    with pytest.raises(requests.Timeout):
        get_user_name(7)
```

| API                                                                              | 作用                                                   |
| -------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `Mock()` / `MagicMock()`                                                         | 万能对象，任意属性/方法调用都可；`MagicMock` 还支持魔术方法                 |
| `return_value` / `side_effect`                                                   | 固定返回 / 抛异常或按序列返回（`side_effect=[1, 2, Exception()]`）  |
| `patch("模块.名字")`                                                                 | 在**使用处**替换（不是定义处！）                                   |
| `patch.object(obj, "attr")`                                                      | 替换对象属性                                               |
| `patch.dict(os.environ, {...})`                                                  | 临时修改字典                                               |
| `assert_called_once_with()` / `assert_not_called()` / `call_args` / `call_count` | 验证调用                                                 |
| `spec=`/`autospec=True`                                                          | 让 mock **遵循真实对象的接口**，调用不存在的方法/错误参数会报错（防止测试通过而实际失效）   |
| `freezegun`、`monkeypatch`                                                        | 冻结时间、修改环境，见 [pytest](0543_Programing_test_pytest.md) |

**patch 位置的坑**：`from requests import get` 后，应该 patch `service.get` 而不是
`requests.get`——**在被测模块里查找名字的地方打补丁**。

## C++：googlemock 与 Trompeloeil

``` cpp
// 依赖抽象为接口，便于注入
struct Mailer { virtual ~Mailer() = default; virtual bool send(const std::string& to, const std::string& body) = 0; };

class Notifier {
  Mailer& m_;
public:
  explicit Notifier(Mailer& m) : m_(m) {}
  bool notify(const std::string& user) { return m_.send(user + "@x.com", "hello"); }
};
```

``` cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>
struct MockMailer : Mailer { MOCK_METHOD(bool, send, (const std::string&, const std::string&), (override)); };

TEST(Notifier, SendsMail) {
    MockMailer mailer;
    EXPECT_CALL(mailer, send("bob@x.com", testing::_)).Times(1).WillOnce(testing::Return(true));
    Notifier n(mailer);
    EXPECT_TRUE(n.notify("bob"));
}
```

| 工具                           | 说明                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| **googlemock**（随 googletest） | `MOCK_METHOD`、`EXPECT_CALL`、匹配器，见 [googletest](0232_Programing_test_googletest.md) |
| **Trompeloeil**              | 现代头文件 mock，配合 [Catch2](0542_Programing_test_Catch2.md)                             |
| FakeIt / HippoMocks          | 无需宏、可 mock 非虚函数                                                                    |
| 链接期替换                        | 对 C 函数，用链接时替换（`--wrap`、`LD_PRELOAD`、CMock）                                         |

C++ 的关键是**依赖注入**：通过接口/模板/函数对象把依赖传进来，而不是在类里直接 `new`
或调用全局函数——"**可测试性是设计出来的**"。

## JavaScript/其他

``` js
// Jest
jest.mock('./api');
const api = require('./api');
api.fetchUser.mockResolvedValue({ name: 'alice' });
expect(await getName(7)).toBe('alice');
expect(api.fetchUser).toHaveBeenCalledWith(7);
```

Java：Mockito；Go：gomock、接口手写
fake；Rust：mockall；HTTP：`responses`、`nock`、WireMock、`httpx_mock`。

## 何时用 mock

| 适合 mock             | 不适合/谨慎                                                            |
| ------------------- | ----------------------------------------------------------------- |
| 外部系统：网络、支付、邮件、云服务   | 被测单元**自己的**逻辑                                                     |
| **不确定性**：时间、随机数、并发  | 简单的值对象/纯函数（直接用真实的）                                                |
| **慢/昂贵**：数据库、文件 I/O | **过度 mock**：测试只验证 mock 被调用，与实现耦合，重构就崩                             |
| 难制造的故障：超时、磁盘满       | 想验证系统集成时应用真实依赖，见 [集成测试与回归测试](0546_Programing_test_Integration.md) |
| 副作用：发邮件、扣款、删数据      | 数据库查询——优先用 **fake/内存库/容器**，而不是 mock ORM                           |

原则：**mock 边界，不 mock
你自己拥有的内部类**；断言**行为结果**优于断言**调用细节**（除非调用本身就是需求，如"必须发一封邮件"）。

## 常见问题

1.  **patch 不生效**：打在了定义处而非使用处。
2.  **测试通过但线上出错**：mock 与真实接口不一致；使用 `autospec`、契约测试、少量集成测试兜底。
3.  **mock 太多难维护**：重新设计依赖边界，使用 fake。
4.  **测试时间相关逻辑**：注入时钟（`clock` 参数）或用 `freezegun`；见
    [日志调试](0527_Programing_Debug_Logging.md) 的时间戳问题。
5.  **异步代码**：`AsyncMock`（Python 3.8+）、`mockResolvedValue`。

## 相关文章

  - [pytest](0543_Programing_test_pytest.md)
  - [Catch2](0542_Programing_test_Catch2.md)
  - [集成测试与回归测试](0546_Programing_test_Integration.md)
  - [googletest](0232_Programing_test_googletest.md)
