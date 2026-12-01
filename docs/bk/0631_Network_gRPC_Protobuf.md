-----

| Title     | Network gRPC Protobuf                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:34Z`                               |
| Updated @ | `2026-12-01T14:19:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/631) |

-----

# gRPC 与 Protobuf

**gRPC** 是 Google 开源的高性能 **RPC（远程过程调用）框架**：用 **Protocol
Buffers（Protobuf）** 定义接口和消息，传输基于 **HTTP/2**，支持多种语言，常用于微服务之间的通信。

## 为什么用 gRPC

  - **强类型契约**：`.proto` 文件即接口定义，自动生成各语言的客户端和服务端代码，避免手写序列化与参数校验；
  - **高效**：Protobuf 二进制编码，体积小、解析快；HTTP/2 多路复用、头部压缩；
  - **流式**：天然支持服务端流、客户端流、双向流；
  - **内置**：截止时间（deadline）、取消、元数据、拦截器、负载均衡、健康检查、认证（TLS）；
  - 缺点：浏览器不能直接调用（需 grpc-web 代理）、可读性差（二进制，调试要工具）、HTTP 代理 / 防火墙需支持 HTTP/2。

## Protobuf 定义

``` protobuf
syntax = "proto3";
package demo.v1;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);                       // 一元调用
  rpc ListUsers (ListUsersRequest) returns (stream User);            // 服务端流
  rpc Upload (stream Chunk) returns (UploadResult);                  // 客户端流
  rpc Chat (stream Message) returns (stream Message);                // 双向流
}

message GetUserRequest { int64 id = 1; }
message User {
  int64  id    = 1;
  string name  = 2;
  string email = 3;
  repeated string roles = 4;
  map<string, string> labels = 5;
  optional int32 age = 6;
}
```

字段后的\*\*数字（标签号）\*\*是编码的关键：线上传输的是"标签号 + 值"，不是字段名。**改名安全，改标签号或类型不兼容**。

## 编码原理

每个字段编码为 `(标签号 << 3 | 线类型)` 的变长整数 + 值：

$$ \\text{key} = (\\text{field\_number} \\ll 3) \\ \\lor\\
\\text{wire\_type} $$

其中：$\\text{field\_number}$ 是 `.proto` 里的字段编号；$\\ll 3$ 表示左移 3 位，低 3
位留给线类型；$\\text{wire\_type}$ 取 0（变长整数）、1（64
位）、2（长度前缀，用于字符串、嵌套消息）、5（32 位）。

整数用 **varint**（小数字占更少字节，每字节 7 位有效数据 + 1 位继续标志）。例：`User{id:1, name:"ab"}`
编码为 `08 01 12 02 61 62`——共 6 字节，同样内容的 JSON `{"id":1,"name":"ab"}` 是 20
字节。

## 四种调用方式

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C,S: 一元：1 个请求 → 1 个响应
    C->>S: GetUser(id=1)
    S-->>C: User
    Note over C,S: 服务端流：1 个请求 → 多个响应
    C->>S: ListUsers
    S-->>C: User, User, User ...
    Note over C,S: 双向流：双方独立持续发送
    C->>S: Message ...
    S-->>C: Message ...
```

图中：一元调用与普通函数调用一样；服务端流适合下发大量数据或订阅推送；客户端流适合上传；双向流适合聊天、实时同步，两个方向互相独立。

## HTTP/2 上的传输

一次 gRPC 调用是一个 HTTP/2 **流**：

``` text
HEADERS  :method POST, :path /demo.v1.UserService/GetUser, content-type: application/grpc, te: trailers, grpc-timeout: 5S
DATA     [1 字节压缩标志][4 字节消息长度][Protobuf 消息]
HEADERS  (trailers) grpc-status: 0, grpc-message: ...
```

  - 请求路径 = `/包名.服务名/方法名`；
  - 状态**放在尾部（trailers）**：`grpc-status`（0 = OK）；所以经过不支持 trailers 的代理会出错；
  - 常见 gRPC
    状态码：`OK 0`、`CANCELLED 1`、`INVALID_ARGUMENT 3`、`DEADLINE_EXCEEDED 4`、`NOT_FOUND 5`、`PERMISSION_DENIED 7`、`RESOURCE_EXHAUSTED 8`、`UNIMPLEMENTED 12`、`INTERNAL 13`、`UNAVAILABLE 14`、`UNAUTHENTICATED 16`。`UNAVAILABLE`
    通常可重试，`INVALID_ARGUMENT` 不应重试。

## 使用示例（Python）

``` bash
pip install grpcio grpcio-tools
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. user.proto
```

``` python
# 服务端
import grpc, user_pb2, user_pb2_grpc
from concurrent import futures

class Svc(user_pb2_grpc.UserServiceServicer):
    def GetUser(self, req, ctx):
        return user_pb2.User(id=req.id, name="alice")

server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
user_pb2_grpc.add_UserServiceServicer_to_server(Svc(), server)
server.add_insecure_port("[::]:50051")
server.start(); server.wait_for_termination()

# 客户端（设置截止时间是良好习惯）
ch = grpc.insecure_channel("localhost:50051")
stub = user_pb2_grpc.UserServiceStub(ch)
print(stub.GetUser(user_pb2.GetUserRequest(id=1), timeout=3))
```

## 调试工具

``` bash
grpcurl -plaintext localhost:50051 list                       # 利用服务端反射列出服务
grpcurl -plaintext -d '{"id":1}' localhost:50051 demo.v1.UserService/GetUser
grpc_cli ls localhost:50051
# 也可用 Postman、BloomRPC、Wireshark（开启 HTTP/2 + Protobuf 解码，需 .proto）
```

## 关键实践

  - **务必设置 deadline**，并向下游传播，防止级联阻塞；
  - **向后兼容**：新增字段用新标签号；删除字段后保留编号与名称（`reserved`），不要复用；
  - **负载均衡**：gRPC 是长连接，L4 负载均衡会让所有请求固定到一个后端；用 L7（Envoy、Nginx
    `grpc_pass`）或客户端负载均衡（xDS / DNS 多记录），见 [4 层与 7
    层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)；
  - **保活**：配置 keepalive 参数，避免 NAT 掐断空闲连接；
  - **安全**：生产使用 TLS / mTLS，见 [mTLS
    双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)；
  - **重试与对冲**：服务配置里设置重试策略；
  - **消息大小**：默认接收上限 4 MB，大数据用流式。

## 与 REST 的对比

| 维度       | gRPC         | REST（JSON）                                                                           |
| -------- | ------------ | ------------------------------------------------------------------------------------ |
| 协议       | HTTP/2       | HTTP/1.1 或 2                                                                         |
| 格式       | Protobuf 二进制 | JSON 文本                                                                              |
| 契约       | 强（`.proto`）  | 弱（OpenAPI 可补）                                                                        |
| 流式       | 原生           | 靠 SSE / WebSocket                                                                    |
| 浏览器      | 需 grpc-web   | 原生支持                                                                                 |
| 可读性 / 调试 | 需要工具         | curl 即可                                                                              |
| 适用       | 内部微服务、低延迟    | 对外公开 API，见 [REST 与 API 设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API) |

表中三列：维度、gRPC、REST。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)
  - [序列化 JSON
    Protobuf](https://junxnone.github.io/xwiki/#/0692_Network_Serialization)
  - [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh)

## Reference

  - [gRPC Documentation](https://grpc.io/docs/)
  - [Protocol Buffers Language
    Guide](https://protobuf.dev/programming-guides/proto3/)
  - [Protobuf
    Encoding](https://protobuf.dev/programming-guides/encoding/)
  - [gRPC over
    HTTP/2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)
