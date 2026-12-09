-----

| Title     | Hardware Data Layout                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:05Z`                               |
| Updated @ | `2026-12-09T10:55:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/721) |

-----

# 多维数组布局与位运算

高性能代码的两个基础：知道多维数组在内存里**怎么摆**（决定缓存与向量化是否友好），知道常用**位运算技巧**（让标志、掩码、计数在一条指令内完成）。本文讲行主序与
stride，位运算技巧与
popcount。内存对齐见《[数据对齐与填充](/0429_Hardware_Data_Alignment)》，缓存行为见《[Cache
Line](/0369_Hardware_CPU_Cache_Line)》。

## 多维数组内存布局 行主序与 stride

内存是一维的，多维数组必须**线性化**。对形状 $(d\_0, d\_1, \\dots, d\_{n-1})$ 的数组，元素 $(i\_0,
\\dots, i\_{n-1})$ 的偏移是：

$$ \\text{offset} = \\sum\_{k=0}^{n-1} i\_k \\cdot s\_k $$

其中：$i\_k$ 为第 $k$ 维的下标，$s\_k$ 为第 $k$ 维的 **stride**（步长，以元素或字节为单位）。

| 布局                          | 含义                                             | 语言与库                            |
| --------------------------- | ---------------------------------------------- | ------------------------------- |
| 行主序（row-major，C 序）          | 最后一维连续，$s\_{n-1}=1$，$s\_{k}=s\_{k+1} d\_{k+1}$ | C/C++、NumPy 默认、PyTorch          |
| 列主序（column-major，Fortran 序） | 第一维连续                                          | Fortran、MATLAB、Eigen 默认、BLAS 接口 |
| 分块/平铺（tiled）                | 按小块存放，块内连续                                     | GPU 纹理、AMX 的 tile、部分 GEMM 打包格式  |

表中三列：「布局」是名称，「含义」是 stride
规则，「语言与库」是常见使用者。**遍历的最内层循环应该走连续维**：对行主序数组，按行遍历的访问是顺序的，利于缓存预取与
SIMD；按列遍历则每次跨一个 stride，命中率低，若 stride 恰为 2
的大幂次还会引发缓存冲突，见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》。

**stride 的灵活性**：用 stride 可以**不拷贝**地表达转置（交换 stride）、切片（修改起点与形状）、广播（stride
为 0）、翻转（负 stride）。NumPy 的 `ndarray.strides`、PyTorch 的 `tensor.stride()`
就是这个。代价是结果可能**不连续**，传给要求连续内存的库（如 BLAS、很多算子）时会触发隐式拷贝。图像场景的常见布局：

| 布局         | 顺序        | 特点                                              |
| ---------- | --------- | ----------------------------------------------- |
| HWC / NHWC | 通道最内      | 逐像素处理方便，OpenCV 默认，GPU 上 Tensor Core 卷积偏好 NHWC   |
| CHW / NCHW | 通道在空间维之前  | 按通道的向量化友好，PyTorch 默认，见 `torch.channels_last` 切换 |
| 带行填充的图像    | 每行补齐到对齐字节 | `stride > width × 像素字节数`，处理时要用 stride 而不是宽度     |

表中三列：「布局」是名称，「顺序」是维度排列，「特点」是适用场景。

## 位运算技巧与 popcount

| 操作          | 表达式                                      | 用途                                               |
| ----------- | ---------------------------------------- | ------------------------------------------------ |
| 取最低位的 1     | `x & -x`                                 | 位集合迭代、Fenwick 树                                  |
| 清除最低位的 1    | `x & (x - 1)`                            | 判断是否 2 的幂：`x && !(x & (x-1))`                    |
| 置位、清位、翻转    | `x \| (1<<k)`、`x & ~(1<<k)`、`x ^ (1<<k)` | 标志位                                              |
| 向上取 2 的幂    | 对 `x-1` 做右移或运算后加 1                       | 哈希表容量、对齐                                         |
| 对齐到 $2^k$   | `(x + a - 1) & ~(a - 1)`                 | 内存对齐，见《[数据对齐与填充](/0429_Hardware_Data_Alignment)》 |
| 交换两数不用临时变量  | `a ^= b; b ^= a; a ^= b`                 | 学习用，实际编译器优化更好                                    |
| 绝对值与符号      | 用算术右移得到掩码                                | 无分支实现                                            |
| 计数前导零 / 末尾零 | `clz`、`ctz`                              | 找最高或最低位、浮点规格化                                    |

表中三列：「操作」是目的，「表达式」是 C 风格写法，「用途」是场景。\*\*无分支（branchless）\*\*写法用掩码代替
`if`，避免分支预测失败，见《[分支预测](/0219_Hardware_CPU_BP)》，但可读性与可移植性要权衡，编译器常能自动生成
`cmov`。

**popcount（人口计数）**：统计一个整数里 1 的位数。硬件指令：x86 `POPCNT`（SSE4.2 起）、Arm
`CNT`（NEON，向量按字节）、AVX-512 VPOPCNT 家族；C++20 提供
`std::popcount`，GCC/Clang 有 `__builtin_popcountll`。应用：

| 场景                 | 说明                                                     |
| ------------------ | ------------------------------------------------------ |
| 汉明距离               | 两个位串异或后 popcount，用于图像哈希、二进制描述子（如 ORB）匹配、近似最近邻          |
| 位图集合运算             | 位图交并后统计大小，倒排索引与数据库位图索引                                 |
| Bloom filter 与稀疏掩码 | 统计已设置位数                                                |
| 编码与纠错              | 校验权重，见《[校验与纠错 哈希 压缩编码](/0722_Hardware_Data_Integrity)》 |

表中三列：「场景」是应用，「说明」是做法。没有硬件指令的平台，编译器会用位并行算法（逐步合并相邻位计数）做软件实现，速度慢数倍，编译时要给
`-mpopcnt` 或 `-march=native` 才会生成 `POPCNT`，见《[编译选项与
-march](/0750_Hardware_Lib_Compiler)》。`clz`/`ctz` 对应
`LZCNT`/`TZCNT`（BMI），见《[专用指令 AES-NI CLMUL SHA
BMI](/0727_Hardware_CPU_Evolution)》。

## 相关文章

  - 数据表示总览见《[数据表示](/0345_Hardware_Data)》；字节序见《[字节序](/0348_Hardware_Data_Endian)》；SIMD
    中的位操作见《[SIMD 概览](/0007_Hardware_SIMD)》。

## Reference

  - [Bit Twiddling Hacks (Sean Eron
    Anderson)](https://graphics.stanford.edu/~seander/bithacks.html)
  - [NumPy: The N-dimensional array -
    strides](https://numpy.org/doc/stable/reference/arrays.ndarray.html#internal-memory-layout-of-an-ndarray)
  - *Hacker's Delight*, Henry S. Warren Jr.
