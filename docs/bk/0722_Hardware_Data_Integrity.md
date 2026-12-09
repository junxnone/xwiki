-----

| Title     | Hardware Data Integrity                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:13Z`                               |
| Updated @ | `2026-12-09T10:55:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/722) |

-----

# 校验纠错 哈希与压缩编码

数据在存储、传输、处理过程中可能出错（比特翻转），也经常需要**快速判断是否相同**或**用更少字节表示**。本文把三类相关技术放在一起：校验与纠错（CRC、Hamming），哈希与指纹，变长整数与压缩编码。内存层面的纠错见《[内存
ECC 与
RAS](/0414_Hardware_Memory_ECC)》，密码学哈希见《[哈希与签名](/0640_Network_Hash_Signature)》。

## 校验与纠错 CRC 与 Hamming

**检错**只发现错误，**纠错**还能恢复。基本思想是加入冗余位。

| 方法               | 能力                           | 典型应用                                                 |
| ---------------- | ---------------------------- | ---------------------------------------------------- |
| 奇偶校验             | 检出奇数个比特错误，不能纠错               | 早期内存、串口                                              |
| 校验和（checksum）    | 对数据求和，检出多数随机错误，弱             | IP、TCP、UDP 头部，见《[IPv4 头](/0586_Network_IPv4_Header)》 |
| **CRC**          | 检出突发错误，硬件实现简单                | 以太网帧、SATA、PCIe、ZIP、NVMe 数据保护                         |
| **Hamming 码**    | 纠正 1 位错误，检出 2 位错误（SECDED 扩展） | ECC 内存的基础                                            |
| BCH、Reed-Solomon | 纠正多个符号错误                     | SSD 控制器、光盘、QR 码、纠删码存储                                |
| LDPC             | 逼近信道容量                       | SSD、5G、WiFi 的现代纠错                                    |

表中三列：「方法」是名称，「能力」是检错或纠错范围，「典型应用」是使用场景。

**CRC 的原理**：把数据当作 GF(2) 上的多项式，除以固定的**生成多项式** $G(x)$，余数就是 CRC：

$$ \\text{CRC}(M) = (M(x) \\cdot x^{r}) \\bmod G(x) $$

其中：$M(x)$ 为消息多项式，$r$ 为 $G(x)$ 的次数（也是 CRC 的位数），$\\bmod$ 是 GF(2)
上的多项式取余（即异或移位）。常见 CRC-32 用
$r=32$。优点：硬件仅需移位寄存器与异或；能检出所有长度不超过
$r$ 的突发错误。**软件加速**：查表按字节处理，或用 x86 `CRC32` 指令（SSE4.2，注意它计算的是 CRC-32C，即
Castagnoli 多项式）与 `PCLMULQDQ`（无进位乘法）并行折叠，见《[专用指令 AES-NI CLMUL SHA
BMI](/0727_Hardware_CPU_Evolution)》。CRC 不是密码学安全的，攻击者可以构造冲突，不能用于防篡改。

**Hamming 码**：用 $r$ 个校验位保护 $m$ 个数据位，要求 $2^r \\ge m + r + 1$。校验位放在 2
的幂次位置，每个校验位负责覆盖一个位集合，接收端计算校验子（syndrome），**校验子的值就是出错位的位置**。加一位总奇偶得到
SECDED（单错纠正、双错检测）。64 位数据加 8 位校验即典型的 ECC DIMM 的 72 位总线，见《[内存 ECC 与
RAS](/0414_Hardware_Memory_ECC)》。

## 哈希与指纹

| 类型          | 目标          | 代表                                | 性质                              |
| ----------- | ----------- | --------------------------------- | ------------------------------- |
| 哈希表用哈希      | 快速、分布均匀     | MurmurHash、xxHash、CityHash、wyhash | 非密码学，速度达 GB/s 量级                |
| 校验型哈希       | 快速检出变化      | CRC32C、Adler-32                   | 简单，抗碰撞弱                         |
| 密码学哈希       | 抗原像与抗碰撞     | SHA-2、SHA-3、BLAKE3                | 慢于非密码学哈希，可用硬件 SHA 指令加速          |
| 局部敏感哈希（LSH） | 相似的输入映射到相同桶 | SimHash、MinHash                   | 去重、近似最近邻                        |
| 感知哈希        | 内容相似则哈希相近   | pHash、dHash                       | 图像近似去重                          |
| 滚动哈希        | 窗口滑动时增量更新   | Rabin 指纹、Buzhash                  | 内容定义分块、rsync、`rabin-karp` 字符串搜索 |

表中三列：「类型」是用途，「代表」是常用算法，「性质」是特点。**选择原则**：只在内部用的哈希表选 xxHash
一类；需要对抗恶意输入（哈希洪水攻击）选带随机种子的
SipHash；做完整性校验与去重选 SHA-256 或 BLAKE3，BLAKE3 可并行、可用
SIMD。**指纹**（fingerprint）指把大对象压缩成固定长度的短标识，用来做相等判断，**要估算碰撞概率**：$n$
个对象、$b$ 位哈希的生日碰撞概率约为 $n^2 / 2^{b+1}$，所以 64
位哈希在上亿对象时碰撞已不可忽略，大规模去重用 128
位以上。

## 变长整数与压缩编码

小整数占用定长 32/64 位很浪费，**变长编码**让小值用更少字节。

| 编码                            | 规则                                                      | 应用                            |
| ----------------------------- | ------------------------------------------------------- | ----------------------------- |
| **LEB128 / Varint**           | 每字节 7 位数据加 1 位延续标志，低位在前                                 | Protobuf、WebAssembly、DWARF    |
| ZigZag                        | 把有符号数映射成无符号：$(n \\ll 1) \\oplus (n \\gg 63)$，使小绝对值得到小编码 | Protobuf 的 sint               |
| Elias gamma/delta、Golomb-Rice | 位级的前缀码                                                  | 视频与图像码流、压缩索引                  |
| 增量编码（delta）                   | 存相邻值的差，差值小                                              | 有序 ID 列表、时间戳                  |
| Frame-of-Reference、PFOR       | 按块减去最小值后用固定位宽存储                                         | 倒排索引、列式存储                     |
| StreamVByte、SIMD-BP128        | 用 SIMD 并行解码变长或位压缩整数                                     | 搜索引擎、列存引擎                     |
| Huffman、算术编码、ANS              | 熵编码，按符号概率分配码长                                           | zlib（deflate）、zstd 的 FSE、JPEG |
| LZ 系（LZ4、zstd、Snappy）         | 重复串引用，速度优先                                              | 日志、存储、网络传输                    |

表中三列：「编码」是名称，「规则」是要点，「应用」是使用场景。**硬件视角**：变长编码的解码有数据依赖（要先读头才知道下一项位置），难以向量化，所以现代库用
SIMD 特化（shuffle 表加
`PSHUFB`，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》）；压缩节省的存储与带宽往往大于解压消耗的
CPU，在带宽受限（内存、网络、存储）的场景值得，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》。

## 相关文章

  - 位运算基础见《[多维数组布局与位运算](/0721_Hardware_Data_Layout)》；数据表示总览见《[数据表示](/0345_Hardware_Data)》。

## Reference

  - [Cyclic redundancy check -
    Wikipedia](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)
  - [Hamming code -
    Wikipedia](https://en.wikipedia.org/wiki/Hamming_code)
  - [Protocol Buffers:
    Encoding](https://protobuf.dev/programming-guides/encoding/)
  - [xxHash](https://xxhash.com/)；[BLAKE3](https://github.com/BLAKE3-team/BLAKE3)
