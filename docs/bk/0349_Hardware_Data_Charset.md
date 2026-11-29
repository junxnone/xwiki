-----

| Title     | Hardware Data Charset                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:23:26Z`                               |
| Updated @ | `2026-11-29T11:23:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/349) |

-----

# 字符编码

计算机只认识数字，**字符编码**规定了"哪个字符对应哪个数字，以及这个数字如何变成字节"。把这两步分清楚，就能理解绝大多数乱码问题。

## 两个层次

  - **字符集（Character Set）**：给每个字符分配一个编号，称为**码点（code point）**。例如 Unicode 中
    `A` 是 `U+0041`，`中` 是 `U+4E2D`。
  - **编码方式（Encoding）**：规定码点如何存成字节序列，如 UTF-8、UTF-16。

<!-- end list -->

``` mermaid
flowchart LR
    C["字符 中"] -->|字符集 Unicode| P["码点 U+4E2D"]
    P -->|UTF-8| B1["E4 B8 AD<br/>3 字节"]
    P -->|UTF-16| B2["4E 2D<br/>2 字节"]
    P -->|GBK| B3["D6 D0<br/>2 字节<br/>(GBK 有自己的字符集)"]
```

图中：

  - 最左是人眼看到的字符，经过字符集映射得到码点 `U+4E2D`。
  - 同一个码点用不同编码方式存放，得到不同的字节序列，长度也不同。
  - GBK 是特例：它既定义字符集也定义编码，所以它的字节不是从 Unicode 码点算出来的，而是自己的编号。
  - 要正确显示文本，**写入和读取必须使用同一种编码**。

## 常见编码

| 编码                     | 字节数       | 特点                          | 常见场景                           |
| ---------------------- | --------- | --------------------------- | ------------------------------ |
| ASCII                  | 1（实际 7 位） | 128 个字符：字母、数字、标点、控制符        | 协议头、源代码                        |
| ISO-8859-1 (Latin-1)   | 1         | 扩展到 256 个字符，覆盖西欧语言          | 旧网页、HTTP 头                     |
| GB2312 / GBK / GB18030 | 1\~4      | 中文编码，GB18030 兼容 Unicode 全字符 | 国内旧系统、Windows 中文版              |
| UTF-8                  | 1\~4      | 兼容 ASCII，变长，无字节序问题          | Web、Linux、源代码、JSON，**首选**      |
| UTF-16                 | 2 或 4     | 常用字符 2 字节，辅助平面用代理对          | Windows 内部、Java/JavaScript 字符串 |
| UTF-32                 | 4         | 定长，占空间大                     | 内部处理少用                         |

表中各列：「编码」是名称，「字节数」是每个字符占用的字节，「特点」是核心性质，「常见场景」是典型使用位置。

## UTF-8 的编码规则

UTF-8 根据码点大小用 1 到 4 个字节表示，字节前缀指明长度：

| 码点范围                | 字节数 | 位模式                                   |
| ------------------- | --- | ------------------------------------- |
| U+0000 \~ U+007F    | 1   | `0xxxxxxx`                            |
| U+0080 \~ U+07FF    | 2   | `110xxxxx 10xxxxxx`                   |
| U+0800 \~ U+FFFF    | 3   | `1110xxxx 10xxxxxx 10xxxxxx`          |
| U+10000 \~ U+10FFFF | 4   | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

表中三列：「码点范围」是 Unicode 码点区间，「字节数」是 UTF-8 占用的字节数，「位模式」中 `x` 位填入码点的二进制位。例如
`中`（`U+4E2D`，二进制 `0100 1110 0010 1101`）落在 3 字节区间，填入后得到
`1110 0100 1011 1000 1010 1101`，即 `E4 B8 AD`。

UTF-8 的设计优点：

  - **兼容 ASCII**：纯英文文本的 UTF-8 与 ASCII 字节完全相同。
  - **自同步**：以 `10` 开头的字节一定是后续字节，可以从任意位置找到字符边界。
  - **没有字节序问题**，按字节处理。

## UTF-16 与代理对

BMP（基本多文种平面，`U+0000 ~ U+FFFF`）内的字符用 2 字节；BMP 以外（如 emoji）用两个 16
位单元组成**代理对**：

$$ \\begin{aligned} c' &= c - \\texttt{0x10000} \\ H &= \\texttt{0xD800}
+ (c' \\gg 10) \\ L &= \\texttt{0xDC00} + (c' ,&, \\texttt{0x3FF})
\\end{aligned} $$

其中：

  - $c$：要编码的码点，范围 $\\texttt{0x10000} \\sim \\texttt{0x10FFFF}$
  - $c'$：减去基数后的 20 位数值
  - $H$：高代理（high surrogate），范围 $\\texttt{0xD800} \\sim
    \\texttt{0xDBFF}$，取 $c'$ 的高 10 位
  - $L$：低代理（low surrogate），范围 $\\texttt{0xDC00} \\sim
    \\texttt{0xDFFF}$，取 $c'$ 的低 10 位
  - $\\gg$ 为右移，$&$ 为按位与

例如
`😀`（`U+1F600`）：$c'=\\texttt{0xF600}$，$H=\\texttt{0xD83D}$，$L=\\texttt{0xDE00}$。

## BOM 与字节序

UTF-16 和 UTF-32
的每个单元占多个字节，因此有大小端之分，见《[字节序](/0348_Hardware_Data_Endian)》。**BOM（Byte
Order Mark，`U+FEFF`）** 放在文件开头，用来标识字节序：

| 编码        | BOM 字节             |
| --------- | ------------------ |
| UTF-8     | `EF BB BF`（可选，不推荐） |
| UTF-16 LE | `FF FE`            |
| UTF-16 BE | `FE FF`            |

表中两列：「编码」和它对应的文件头标记字节。UTF-8 不需要 BOM，带 BOM 的 UTF-8 文件会让部分脚本或解析器出错。

## 乱码的成因

| 现象                    | 原因                               |
| --------------------- | -------------------------------- |
| `å\x93\x88` 之类的拉丁字母乱码 | UTF-8 字节被当成 Latin-1/GBK 解码       |
| `锟斤拷`                 | 无法解码的字符被替换为 `U+FFFD`，再被当作 GBK 解码 |
| `?` 或空白方框             | 目标编码里没有这个字符，或字体缺字                |
| 文件开头多了 `锘�`           | 带 BOM 的 UTF-8 被当作 GBK 读取         |

表中两列：「现象」是看到的错误，「原因」是常见根源。

## 实用命令

``` bash
# 查看文件编码
file -i data.txt

# 转换编码
iconv -f GBK -t UTF-8 in.txt -o out.txt

# 以十六进制查看字节
xxd data.txt | head
```

``` python
s = "中"
print(s.encode("utf-8"))      # b'\xe4\xb8\xad'
print(s.encode("utf-16-le"))  # b'-N'
print(ord(s), hex(ord(s)))    # 20013 0x4e2d
```

## Reference

  - [Unicode - Wikipedia](https://en.wikipedia.org/wiki/Unicode)
  - [UTF-8 - Wikipedia](https://en.wikipedia.org/wiki/UTF-8)
  - [The Absolute Minimum Every Software Developer Must Know About
    Unicode (Joel
    Spolsky)](https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/)
