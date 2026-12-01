-----

| Title     | Programing Socket Function                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-01-12T03:57:20Z`                               |
| Updated @ | `2026-12-01T07:55:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/110) |

-----

# Socket 辅助函数

Socket 编程里，除了 `socket/bind/connect`
这类核心调用，还有一组**字节序转换**与**地址转换**函数，用来在**主机内部表示**和**网络上传输的格式**之间转换。核心
API 见《[Socket](/0109_Programing_Socket)》。

## 字节序：htons / htonl / ntohs / ntohl

网络协议规定多字节整数在线路上按**大端（Big-Endian，高位字节在前）** 传输，称为**网络字节序**；而主机（如
x86）内部通常是**小端**。端口号、IP 地址这类多字节字段在写入 `sockaddr`
或解析报文前后必须转换。字节序的背景见硬件系列《[字节序](/0348_Hardware_Data_Endian)》。

| Function     | Description                        |
| ------------ | ---------------------------------- |
| htons()      | Host to Network Short              |
| htonl()      | Host to Network Long               |
| ntohs()      | Network to Host Short              |
| ntohl()      | Network to Host Long               |
| inet\_pton() | 把点分十进制（或 IPv6 冒号）文本地址转换成二进制网络字节序地址 |
| inet\_ntop() | 把二进制地址转换成文本（`inet_pton` 的逆操作）      |

其中 `Short` 指 16 位（`uint16_t`，如端口），`Long` 指 32 位（`uint32_t`，如 IPv4 地址）。

``` c
#include <arpa/inet.h>
uint16_t port_net  = htons(8080);        // 主机序 → 网络序，写入 sin_port
uint16_t port_host = ntohs(port_net);    // 网络序 → 主机序，打印端口时使用
uint32_t ip_net    = htonl(INADDR_LOOPBACK);
```

示例：端口 `0x1F90`（8080）在小端主机内存里是 `90 1F`，`htons` 之后变成 `1F 90`（大端），线路上先发送
`1F`。在大端主机上 `htons` 什么都不做，但**代码仍应调用**以保证可移植。

要点：

  - 单字节数据（如 `uint8_t`、`char`）不涉及字节序；
  - **自定义协议里的多字节整数字段**（长度、序号）也要显式约定字节序并转换，不要直接把结构体 `memcpy` 到网络；
  - 64 位整数没有标准的 `htonll`，可用 `htobe64()`/`be64toh()`（`<endian.h>`）。

## 地址转换：inet\_pton / inet\_ntop

``` c
struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_port   = htons(8080);
inet_pton(AF_INET, "192.168.1.10", &addr.sin_addr);   // 成功返回 1，格式非法返回 0，失败返回 -1

char buf[INET_ADDRSTRLEN];
inet_ntop(AF_INET, &addr.sin_addr, buf, sizeof buf);  // → "192.168.1.10"
```

| 函数                                        | 说明                                                                                              |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `inet_pton(af, src, dst)`                 | `af` 为 `AF_INET`（IPv4）或 `AF_INET6`（IPv6）；同时支持两种协议，**推荐使用**                                      |
| `inet_ntop(af, src, dst, size)`           | 缓冲区大小用 `INET_ADDRSTRLEN`（16）/ `INET6_ADDRSTRLEN`（46）                                            |
| `inet_addr()`、`inet_aton()`、`inet_ntoa()` | 旧接口，仅 IPv4；`inet_addr` 出错时返回 `INADDR_NONE`（与 255.255.255.255 冲突），`inet_ntoa` 用静态缓冲区不可重入，**不推荐** |

表中两列：「函数」，「说明」。

## 主机名与服务名解析：getaddrinfo

`getaddrinfo()` 一次完成**域名解析 + 服务名转端口**，并支持 IPv4/IPv6，是现代代码里建立连接的推荐入口：

``` c
#include <netdb.h>
struct addrinfo hints = {0}, *res, *p;
hints.ai_family   = AF_UNSPEC;       // IPv4 / IPv6 都可以
hints.ai_socktype = SOCK_STREAM;     // TCP
int rc = getaddrinfo("example.com", "80", &hints, &res);
if (rc) { fprintf(stderr, "%s\n", gai_strerror(rc)); return -1; }
for (p = res; p; p = p->ai_next) {   // 逐个地址尝试，直到连接成功
    int fd = socket(p->ai_family, p->ai_socktype, p->ai_protocol);
    if (fd >= 0 && connect(fd, p->ai_addr, p->ai_addrlen) == 0) { /* 成功 */ break; }
}
freeaddrinfo(res);                   // 必须释放
```

相关：`getnameinfo()`（地址反查为主机名与服务名）、`gethostbyname()`（旧，仅
IPv4、不可重入，不推荐）。DNS
解析本身的流程见《[DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)》。

## 地址结构体

| 结构体                       | 用途                                                  |
| ------------------------- | --------------------------------------------------- |
| `struct sockaddr`         | 通用地址类型，API 参数使用                                     |
| `struct sockaddr_in`      | IPv4 地址：`sin_family`、`sin_port`、`sin_addr`          |
| `struct sockaddr_in6`     | IPv6 地址：`sin6_port`、`sin6_addr`、`sin6_scope_id` 等   |
| `struct sockaddr_un`      | Unix 域套接字，路径名                                       |
| `struct sockaddr_storage` | 足够大的通用存储，可容纳任意地址类型，用来接收 `accept`/`recvfrom` 返回的对端地址 |

表中两列：「结构体」，「用途」。调用 `bind`/`connect` 时把具体结构体**强转为 `struct sockaddr *`**
并传入长度。

## Reference

  - [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
  - `man 3 htons`、`man 3 inet_pton`、`man 3 getaddrinfo`
