-----

| Title     | Network Serialization                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:34Z`                               |
| Updated @ | `2026-12-01T14:55:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/692) |

-----

# 序列化 JSON Protobuf

网络上传输的是**字节**，而程序里是对象、结构体。**序列化**（serialization /
marshalling）把内存中的数据结构编码为字节流，**反序列化**则相反。选择什么格式，决定了**可读性、体积、速度、兼容性与安全性**。分帧见
[字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)，Protobuf
在 RPC 中的应用见 [gRPC 与
Protobuf](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf)。

## 常见格式一览

| 格式                            | 类型    | 特点                                     | 典型使用                |
| ----------------------------- | ----- | -------------------------------------- | ------------------- |
| **JSON**                      | 文本    | 人类可读、无需 schema、到处都支持；体积大、无二进制类型、数字精度问题 | Web API、配置、日志       |
| XML                           | 文本    | 结构严格、有 Schema / 命名空间；冗长                | SOAP、旧系统、Office 文档  |
| YAML / TOML                   | 文本    | 为人写配置设计                                | 配置文件（不适合网络传输）       |
| **Protocol Buffers**          | 二进制   | **schema 驱动**、紧凑、快、良好的向前 / 向后兼容        | gRPC、内部微服务、存储       |
| **MessagePack**               | 二进制   | "二进制 JSON"，无需 schema，比 JSON 小快         | Redis 脚本、RPC、游戏     |
| **CBOR**                      | 二进制   | IETF 标准的二进制 JSON，面向受限设备                | IoT、COSE / WebAuthn |
| **Avro**                      | 二进制   | schema 随数据携带或注册中心，行式，擅长 schema 演进      | Kafka、Hadoop        |
| **Thrift**                    | 二进制   | 类似 Protobuf，含 RPC                      | Facebook 系、HBase    |
| **FlatBuffers / Cap'n Proto** | 二进制   | **零拷贝**：无需解析，直接访问缓冲                    | 游戏、低延迟、嵌入式          |
| **BSON**                      | 二进制   | MongoDB 使用，含更多类型（日期、二进制）               | MongoDB             |
| Parquet / ORC                 | 列式二进制 | 分析型存储，不是传输格式                           | 大数据                 |

表中四列：格式、类型、特点、典型使用。

## JSON

``` json
{ "id": 1, "name": "alice", "roles": ["admin", "dev"], "active": true, "score": 9.5, "manager": null }
```

优点：几乎所有语言原生支持，调试用 `curl` / 浏览器即可看。局限：

  - **体积**：字段名重复、数字用文本；
  - **类型**：只有 string / number / boolean / null / array / object，**没有
    int64、二进制、日期、decimal**：
      - 大整数（\> 2⁵³）在 JavaScript 里会**丢失精度**——64 位 ID 常用字符串传输；
      - 二进制通常 Base64（体积增加约 33%）；
      - 日期用 ISO 8601 字符串，时区要明确；
      - 金额不要用浮点数，用整数分或字符串；
  - **没有 schema**：靠约定和文档，字段拼错只能运行时发现（可用 **JSON Schema / OpenAPI** 校验）；
  - **解析成本**：文本解析比二进制慢，大文档占内存；
  - 非标准扩展：JSON Lines（每行一个 JSON，适合流和日志）、JSON5、`NaN` / `Infinity` 不合法。

## Protocol Buffers

在 `.proto` 里定义消息，用 `protoc` 生成各语言代码：

``` protobuf
syntax = "proto3";
message User {
  int64  id    = 1;                 // 字段编号（tag）才是线上标识，不是名字
  string name  = 2;
  repeated string roles = 3;
  optional int32 age = 4;
  Status status = 5;
  reserved 6, 7; reserved "old_field";       // 已删除字段的编号与名字保留，防止误复用
}
enum Status { STATUS_UNSPECIFIED = 0; ACTIVE = 1; DISABLED = 2; }
```

### 编码原理

每个字段编码为 `key + value`，`key = (field_number << 3) | wire_type`。整数用
**varint**（小数值占更少字节，每字节 7 位有效 + 1 位继续标志）；字符串、嵌套消息用**长度前缀**。同样内容：

``` text
JSON:      {"id":1,"name":"ab"}                     → 20 字节
Protobuf:  08 01  12 02 61 62                        → 6 字节
```

负数 `int32/int64` 用 varint 会占 10 字节，应使用 **`sint32/sint64`**（ZigZag
编码）；固定宽度用 `fixed32/64`。

$$ \\text{zigzag}(n) = (n \\ll 1) \\oplus (n \\gg 31) $$

其中：$n$ 是 32 位有符号整数；$\\ll$、$\\gg$ 是左 / 算术右移；$\\oplus$
是异或。它把绝对值小的正负数都映射成小的无符号数（0→0，−1→1，1→2，−2→3……），使负数也能高效地用
varint 编码。

### 兼容性规则（Protobuf 最重要的实践）

  - **新增字段**：用新的编号，旧代码忽略未知字段（向后 / 向前兼容）；
  - **不要修改已有字段的编号和类型**；
  - **删除字段**：`reserved` 其编号与名字；
  - 枚举要有 0 值（`UNSPECIFIED`）；
  - proto3 的标量字段**没有"是否设置"的概念**（默认值与未设置无法区分），需要时用 `optional` 或包装类型；
  - 字段名改动不破坏二进制兼容，但会破坏 JSON 映射。

## 格式对比

| 维度        | JSON              | Protobuf                  | MessagePack | FlatBuffers  |
| --------- | ----------------- | ------------------------- | ----------- | ------------ |
| 可读性       | **好**             | 差（需工具解码）                  | 差           | 差            |
| Schema    | 无（可选 JSON Schema） | **必需**                    | 无           | 必需           |
| 体积        | 大                 | **小**                     | 较小          | 较大（对齐）       |
| 编码 / 解码速度 | 慢                 | **快**                     | 较快          | **零拷贝，访问最快** |
| 类型        | 少                 | 丰富（int32/64、bytes、枚举、map） | 较丰富         | 丰富           |
| 演进能力      | 靠约定               | **强**                     | 靠约定         | 强            |
| 跨语言       | 极广                | 广                         | 广           | 较广           |
| 调试        | `curl`、浏览器        | `protoc --decode`、grpcurl | 需工具         | 需工具          |

表中五列：维度、JSON、Protobuf、MessagePack、FlatBuffers。

## 体积与速度的粗略比较

同一数据在不同格式的大小（示意）：JSON 100% → MessagePack 约 60–70% → Protobuf 约
30–50%（字符串多时差距小，数字 / 枚举多时差距大）。再经 gzip / zstd 压缩后差距缩小，因为 JSON
的冗余高度可压缩。**网络开销** = 体积 / 带宽 + 编解码 CPU 时间，选择要看瓶颈在哪：移动弱网重体积，高 QPS 微服务重
CPU，对外开放重可读性与易用性。

## 在代码中使用

``` python
import json, msgpack
obj = {"id": 1, "name": "alice", "roles": ["admin"]}
j = json.dumps(obj, separators=(",", ":"), ensure_ascii=False).encode()        # 紧凑 JSON
m = msgpack.packb(obj)                                                          # MessagePack
print(len(j), len(m))

# Protobuf（user_pb2 由 protoc 生成）
import user_pb2
u = user_pb2.User(id=1, name="alice", roles=["admin"])
b = u.SerializeToString()
u2 = user_pb2.User(); u2.ParseFromString(b)
```

``` go
b, _ := json.Marshal(user)                       // encoding/json
_ = json.Unmarshal(b, &u)
b, _ = proto.Marshal(&pb.User{Id: 1, Name: "alice"})     // google.golang.org/protobuf
```

``` bash
echo '{"a":1}' | jq .                                    # 命令行处理 JSON
protoc --decode=User user.proto < msg.bin                # 解码二进制 Protobuf
protoc --decode_raw < msg.bin                            # 没有 .proto 时按原始结构解码
```

## 安全与健壮性

1.  **永远不要反序列化不可信数据到任意类型**：Python `pickle`、Java `ObjectInputStream`、PHP
    `unserialize`、YAML `load`（可执行代码）都是**远程代码执行**高危；网络上只用 JSON / Protobuf
    等**数据格式**；
2.  **限制大小与深度**：超大 / 深度嵌套的输入会耗尽内存或栈（JSON 炸弹、"billion laughs" XML 实体展开）；
3.  **输入校验**：类型、范围、长度、枚举，不信任客户端；
4.  **整数溢出与精度**：JSON 大整数、浮点比较；
5.  **版本兼容**：未知字段的处理策略（忽略 or 拒绝），不要因为多一个字段就崩溃；
6.  **编码**：统一 UTF-8；字符串长度按字节还是字符要区分。

## 如何选择

| 场景                      | 推荐                                   |
| ----------------------- | ------------------------------------ |
| 对外公开 REST API、前端调用      | **JSON**（配 OpenAPI），必要时 gzip / br    |
| 微服务内部高频 RPC             | **Protobuf + gRPC**                  |
| 需要二进制但不想维护 schema       | MessagePack / CBOR                   |
| IoT / 受限设备              | CBOR、Protobuf（nanopb）                |
| 超低延迟、避免解析开销             | FlatBuffers / Cap'n Proto / SBE      |
| 流数据管道、需要 schema 演进与注册中心 | Avro + Schema Registry               |
| 日志与事件                   | JSON Lines（可读）或 Protobuf / Avro（高吞吐） |
| 配置文件                    | YAML / TOML / JSON                   |

表中两列：场景、推荐。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)
  - [gRPC 与
    Protobuf](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf)
  - [REST 与 API
    设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API)

## Reference

  - [RFC 8259 - JSON](https://www.rfc-editor.org/rfc/rfc8259)
  - [Protocol Buffers -
    Encoding](https://protobuf.dev/programming-guides/encoding/)
  - [MessagePack](https://msgpack.org/)
  - [RFC 8949 - CBOR](https://www.rfc-editor.org/rfc/rfc8949)
  - [FlatBuffers](https://flatbuffers.dev/)
