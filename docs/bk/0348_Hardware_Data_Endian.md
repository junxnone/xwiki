-----

| Title     | Hardware Data Endian                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:23:23Z`                               |
| Updated @ | `2026-11-29T11:23:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/348) |

-----

# 字节序

内存以**字节**为单位编址，而一个 32 位整数占 4 个字节。**这 4
个字节在内存里按什么顺序排列，就是字节序（Endianness）**。

## 大端与小端

以 32 位整数 `0x12345678` 存放在起始地址 `0x100` 为例：

| 地址                | 0x100 | 0x101 | 0x102 | 0x103 |
| ----------------- | ----- | ----- | ----- | ----- |
| 大端（Big-Endian）    | 12    | 34    | 56    | 78    |
| 小端（Little-Endian） | 78    | 56    | 34    | 12    |

表中第一行是内存地址，后两行是该整数在两种字节序下每个地址存放的字节。

  - **大端**：高位字节放在低地址，和人类书写数字的顺序一致。
  - **小端**：低位字节放在低地址，**x86、x86-64 和大多数 ARM 系统运行在小端模式**。

<!-- end list -->

``` mermaid
flowchart LR
    V["值 0x12345678<br/>最高位字节 12 ... 最低位字节 78"]
    V -->|大端| B["低地址 → 高地址<br/>12 34 56 78"]
    V -->|小端| L["低地址 → 高地址<br/>78 56 34 12"]
```

图中：

  - 左侧是数值本身，写作十六进制时高位字节在最左。
  - 两条箭头分别表示存入内存时的两种排列方式；方框内从左到右依次是低地址到高地址。
  - 大端的存放顺序与书写顺序相同；小端把字节整体反转，但字节内部的位顺序不变。

## 为什么会有小端

  - **小端的好处**：低字节在低地址，将一个数从 32 位截断到 16 位、8
    位时地址不变，类型转换方便；加法等运算可以从低字节开始逐字节进位。
  - **大端的好处**：符合人类阅读习惯，转储内存时容易看出数值，**网络协议使用大端**。

## 字节序的分布

| 场景                                    | 字节序                    |
| ------------------------------------- | ---------------------- |
| x86 / x86-64                          | 小端                     |
| ARM（Linux、Android、iOS、Windows on ARM） | 通常小端（可配置，但极少用大端）       |
| RISC-V                                | 小端                     |
| 网络字节序（TCP/IP）                         | 大端                     |
| 传统 SPARC、PowerPC、IBM 大型机              | 大端（部分可切换）              |
| 文件格式                                  | 视格式而定（PNG 为大端，BMP 为小端） |

表中两列：「场景」是平台或协议，「字节序」是其采用的顺序。**跨平台数据交换必须约定字节序**。

## 判断本机字节序

``` c
#include <stdio.h>
#include <stdint.h>

int main() {
    uint32_t x = 0x12345678;
    uint8_t *p = (uint8_t *)&x;
    printf("first byte = 0x%02x -> %s\n", p[0], p[0] == 0x78 ? "little-endian" : "big-endian");
}
```

在命令行上也可以直接查看：

``` bash
lscpu | grep "Byte Order"
```

## 字节序转换

网络编程中，需要在主机字节序和网络字节序之间转换：

| 函数                  | 含义                          |
| ------------------- | --------------------------- |
| `htons` / `htonl`   | host to network，16 位 / 32 位 |
| `ntohs` / `ntohl`   | network to host，16 位 / 32 位 |
| `__builtin_bswap32` | GCC/Clang 的 32 位字节交换        |
| `std::byteswap`     | C++23 标准库                   |

表中两列：「函数」是名称，「含义」说明功能。在小端机器上它们会翻转字节，在大端机器上则什么都不做。

``` c
uint16_t port = 8080;
uint16_t net  = htons(port);   // 写入网络包之前转换
```

## 容易出错的地方

  - **按字节读写结构体、文件、网络包**：直接 `memcpy` 到结构体会受字节序和对齐/填充的影响，应该逐字段解析。
  - **类型双关（type punning）**：把 `float` 的位模式当作 `uint32_t`
    读取，位模式本身与字节序无关，但转成字节数组时有关。
  - **位域**：C 语言位域的排列顺序由实现定义，跨平台不要依赖。
  - **多字节数据的哈希、校验**：不同字节序会得到不同结果，需要统一序列化格式。

## 与其他主题的关系

  - 字符编码中的 UTF-16、UTF-32 也有大小端之分，用 BOM
    标识，见《[字符编码](/0349_Hardware_Data_Charset)》。
  - 位宽与整数表示参见《[整数与补码](/0347_Hardware_Data_Integer)》。
  - 浮点数在内存里同样以字节形式存放，格式见《[IEEE 754 FP32
    FP64](/0350_Hardware_Precision_IEEE754)》。

## Reference

  - [Endianness - Wikipedia](https://en.wikipedia.org/wiki/Endianness)
  - [On Holy Wars and a Plea for Peace (Danny
    Cohen, 1980)](https://www.rfc-editor.org/ien/ien137.txt)
  - [byte order functions -
    man7.org](https://man7.org/linux/man-pages/man3/byteorder.3.html)
