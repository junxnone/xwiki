-----

| Title     | Hardware PMUs RAPL                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:10:07Z`                               |
| Updated @ | `2026-11-29T12:10:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/398) |

-----

# RAPL 功耗

**RAPL（Running Average Power Limit，运行平均功率限制）** 是 Intel（以及
AMD）处理器内置的**功耗测量与限制机制**。它通过一组**能量计数器**让软件读取 CPU
封装、核心、集成显卡、内存等各个"功耗域"累计消耗的能量，也可以通过**功率限制寄存器**设定功耗上限（即 PL1 /
PL2）。它是软件测量 CPU 功耗最常用的方式，在节能优化、性能测试和云平台计费中都有使用。性能计数器 PMU
的基础见《[PMUs](/0243_Hardware_PMUs)》，频率与功耗的关系见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》。

## 两个功能

| 功能                        | 说明                                               |
| ------------------------- | ------------------------------------------------ |
| **测量**（Energy Monitoring） | 每个功耗域有一个**累计能量计数器**，软件周期性读取，由差值算出平均功率            |
| **限制**（Power Limiting）    | 可以为功耗域设置功率上限（以及对应的时间窗口），硬件会调节频率/电压使**平均功率**不超过限制 |

表中两列：「功能」是类别，「说明」是做法。名字里的"运行平均"指的是限制针对**一段时间窗口内的平均功率**，而不是瞬时功率。

## 功耗域

``` mermaid
flowchart TB
    PSYS["Platform（PSys）<br/>整个 SoC 平台，部分平台提供"] --- PKG
    PKG["Package（PKG）<br/>整个处理器封装"] --- PP0["PP0 / Core<br/>CPU 核心"]
    PKG --- PP1["PP1 / Uncore<br/>集成显卡（客户端）"]
    PKG --- OTH["其余：缓存、内存控制器、互联等"]
    DRAM["DRAM<br/>内存（服务器 / 部分客户端）"]
```

图中：

  - **Package（PKG）** 是整个处理器封装的功耗，包含核心、缓存、集成显卡、内存控制器等，是最常引用的指标。
  - **PP0（Core）** 是所有 CPU 核心的功耗；**PP1** 在客户端处理器上对应集成显卡（在服务器上通常没有）。
  - **DRAM** 是内存功耗，主要在服务器平台提供。
  - **PSys** 是整个平台（SoC 加外围）的功耗，仅部分平台提供。
  - 各域**能否读取取决于具体处理器型号**，查看系统暴露的域即可知道。

| 功耗域         | 含义              | 说明           |
| ----------- | --------------- | ------------ |
| `package-N` | 第 N 个封装         | 每个 Socket 一个 |
| `core`      | CPU 核心          | 子域           |
| `uncore`    | 非核心部分，客户端常为集成显卡 | 子域           |
| `dram`      | 内存              | 子域，服务器常见     |
| `psys`      | 平台              | 部分平台         |

表中三列：「功耗域」是 Linux 里的名字，「含义」是它覆盖的范围，「说明」补充层级与适用平台。

## 能量计数器与功率的计算

软件读取的是**累计能量**，通过两次读取的差值计算功率：

$$ P = \\frac{(E\_2 - E\_1) \\times u}{\\Delta t}, \\qquad u =
\\frac{1}{2^{\\text{ESU}}}\\ \\text{J} $$

其中：

  - $P$：这段时间内的平均功率，单位 W
  - $E\_1, E\_2$：两次读取的计数器原始值
  - $u$：能量单位，由 `MSR_RAPL_POWER_UNIT` 中的 ESU（Energy Status Units）字段决定，典型值
    ESU = 14，对应 $u = 2^{-14}\\ \\text{J} \\approx 61\\ \\mu\\text{J}$
  - $\\Delta t$：两次读取的时间间隔，单位 s

计数器是 **32 位**，会**回绕**：以 61 μJ 为单位，计数到 $2^{32}$ 约相当于 262 kJ，在 100 W 下约 44
分钟回绕一次。**采样间隔要远小于回绕周期**，并且在读取到的新值小于旧值时，要加上 $2^{32}$ 修正：

$$ \\Delta E = \\begin{cases} E\_2 - E\_1 & E\_2 \\ge E\_1 \\ E\_2 +
2^{32} - E\_1 & E\_2 \< E\_1 \\end{cases} $$

其中符号含义同上；第二种情形对应计数器回绕。

## 在 Linux 里读取

### powercap 接口（推荐）

内核通过 `powercap` 子系统把 RAPL 暴露在 sysfs 里，**单位是微焦（μJ）**，不需要自己处理 MSR：

``` bash
ls /sys/class/powercap/
# intel-rapl:0           ← Package 0
# intel-rapl:0:0         ← Package 0 的 core 子域
# intel-rapl:0:1         ← uncore（集显）子域
# intel-rapl:1           ← Package 1（多路时）

cat /sys/class/powercap/intel-rapl:0/name              # package-0
cat /sys/class/powercap/intel-rapl:0/energy_uj         # 累计能量，μJ
cat /sys/class/powercap/intel-rapl:0/max_energy_range_uj   # 回绕值
cat /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw   # 长时限制 PL1，μW
cat /sys/class/powercap/intel-rapl:0/constraint_1_power_limit_uw   # 短时限制 PL2，μW
```

用脚本算功率：

``` bash
#!/bin/bash
F=/sys/class/powercap/intel-rapl:0/energy_uj
MAX=$(cat /sys/class/powercap/intel-rapl:0/max_energy_range_uj)
while true; do
    e1=$(cat $F); sleep 1; e2=$(cat $F)
    d=$(( e2 >= e1 ? e2 - e1 : e2 + MAX - e1 ))
    echo "package power: $(echo "scale=2; $d / 1000000" | bc) W"
done
```

脚本中 `energy_uj` 的单位是微焦，1 秒内的能量差除以 $10^6$ 直接得到瓦。

### 其他方式

| 方式                                                                                    | 说明                                                                                             |
| ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `perf stat -a -e power/energy-pkg/,power/energy-cores/,power/energy-ram/ -- sleep 10` | 通过 perf 的 `power` PMU 读取，直接输出焦耳，也可以随程序测量，见《[PMUs](/0243_Hardware_PMUs)》                        |
| `turbostat`                                                                           | 在输出里同时给出 `PkgWatt`、`CorWatt`、`RAMWatt`，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》           |
| `powerstat`、Intel PCM（`pcm-power`）                                                    | 命令行功耗监控与统计                                                                                     |
| 直接读 MSR                                                                               | `rdmsr`（`msr-tools`）读取 `0x606`（单位）、`0x611`（Package 能量）、`0x639`（PP0）、`0x641`（PP1）、`0x619`（DRAM） |
| Windows                                                                               | Intel Power Gadget（已停止更新）、HWiNFO、Intel XTU 等，见《[CPU-Z 与 HWiNFO](/0402_Hardware_Info_CPUZ)》     |

表中两列：「方式」是工具，「说明」是做法。

## 功率限制：PL1 与 PL2

RAPL 的限制寄存器就是《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》里提到的 **PL1 / PL2
/ Tau**：

| 寄存器字段                    | 含义                   | 对应 powercap 文件                |
| ------------------------ | -------------------- | ----------------------------- |
| PL1（Power Limit 1）       | 长时平均功率上限，对应 TDP      | `constraint_0_power_limit_uw` |
| 时间窗口 Tau（`time_window1`） | PL1 的平均窗口            | `constraint_0_time_window_us` |
| PL2（Power Limit 2）       | 短时（睿频）功率上限           | `constraint_1_power_limit_uw` |
| `enable_cap` / 锁定位       | 是否启用限制 / 是否被 BIOS 锁定 | `enabled`、锁定后无法修改             |

表中三列：「寄存器字段」是硬件概念，「含义」是作用，「对应 powercap 文件」是 Linux 里的入口。例如临时把 PL1 降到 15
W：

``` bash
echo 15000000 | sudo tee /sys/class/powercap/intel-rapl:0/constraint_0_power_limit_uw
```

如果 BIOS 把这些寄存器**锁定**，写入会失败。这类设置也可以在 BIOS 里修改，见《[BIOS
常用设置](/0344_X_BIOS_Settings)》。

## 精度与局限

| 注意点         | 说明                                                                       |
| ----------- | ------------------------------------------------------------------------ |
| 并非实测功率      | 早期处理器（Sandy Bridge 之前的实现）是基于模型估算；较新的平台部分域（如 Package）加入了电压调节器的实测，不同域的精度不同 |
| 域不全         | 不同平台可用的域不同，PP1、DRAM、PSys 并非都有                                            |
| 只测 SoC，不含整机 | 电源转换损耗、风扇、硬盘、显示器不在其内；整机功耗需要外部功率计                                         |
| 回绕与采样间隔     | 见前文，采样不及时会得到错误值                                                          |
| 开销          | 读取 MSR 本身很轻，但过高的采样频率会引入扰动，通常 100 ms \~ 1 s 足够                            |

表中两列：「注意点」是局限，「说明」是内容。

## 安全：PLATYPUS 与权限

2020 年披露的 **PLATYPUS** 研究表明，通过高精度读取 RAPL 的能量数据，可以推断 CPU
正在处理的数据，甚至提取密钥（包括针对 Intel SGX 的攻击）。因此：

  - Linux 内核**限制了非特权用户读取 `energy_uj`**，通常需要 root 权限。
  - Intel 通过微码更新增加了对敏感操作的过滤等缓解措施。
  - 在多租户环境里，要注意**不要向不可信用户开放精确的功耗读数**。

## 应用场景

| 场景     | 做法                                                                                      |
| ------ | --------------------------------------------------------------------------------------- |
| 程序能耗评估 | 在程序运行前后各读一次能量计数，差值就是这段时间消耗的能量；用 `perf stat -e power/energy-pkg/ ./app` 更方便              |
| 性能测试   | 同时记录性能与功耗，比较每瓦性能；判断是否被功耗墙限制，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》                 |
| 节能优化   | 对比不同调频策略、核数、SIMD 使用对功耗的影响，如 AVX-512 对功耗的影响，见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》 |
| 数据中心   | 监控和限制机架功耗（功率封顶），按能耗计费                                                                   |
| 硬件监测   | 与 PTAT、XTU 等平台工具互相验证，见《[PTAT](/0328_Hardware_PTAT)》                                     |

表中两列：「场景」是用途，「做法」是方法。

## 相关文章

  - 调频、睿频、功耗墙的整体介绍见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》。
  - 综合的频率、C-state、功耗监控工具见《[turbostat](/0399_Hardware_PMUs_Turbostat)》。

## Reference

  - [Power Capping Framework - Linux Kernel
    Documentation](https://docs.kernel.org/power/powercap/powercap.html)
  - [PLATYPUS: Software-based Power Side-Channel Attacks on
    x86](https://platypusattack.com/)
  - Intel 64 and IA-32 Architectures Software Developer's Manual, Volume
    3, Chapter 15 (Power and Thermal Management)
