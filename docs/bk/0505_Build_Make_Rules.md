-----

| Title     | Build Make Rules                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:57:42Z`                               |
| Updated @ | `2026-11-30T19:57:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/505) |

-----

# Makefile 规则 目标 依赖

**Make** 根据 **Makefile** 里描述的"**目标 ← 依赖，如何生成**"关系，只重新构建**过期**的部分，是 C/C++
项目最经典的构建工具。所有 Makefile 的核心都是**规则（rule）**。工具介绍见
[Make](0063_Build_Make.md)，构建工具对比见 [构建工具概览](0190_Build.md)。

## 规则的结构

``` makefile
目标: 依赖1 依赖2 ...
<Tab>命令1
<Tab>命令2
```

``` makefile
app: main.o util.o
    gcc main.o util.o -o app          # 命令行必须以 Tab 开头（不是空格！）

main.o: main.c util.h
    gcc -c main.c -o main.o

util.o: util.c util.h
    gcc -c util.c -o util.o

clean:
    rm -f app *.o
```

| 元素                    | 说明                                               |
| --------------------- | ------------------------------------------------ |
| **目标（target）**        | 要生成的文件，或一个动作名称（`clean`、`all`）                    |
| **依赖（prerequisites）** | 生成目标所需的文件；依赖变了，目标就过期                             |
| **命令（recipe）**        | 生成目标的 shell 命令，**每行必须以 Tab 开头**，每行在独立的 shell 中执行 |
| 第一条规则                 | 默认目标：`make` 不带参数时构建它（惯例命名为 `all`）                |

## 依赖图与增量构建

``` mermaid
flowchart TD
    A["app"] --> M["main.o"]
    A --> U["util.o"]
    M --> MC["main.c"]
    M --> H["util.h"]
    U --> UC["util.c"]
    U --> H
```

图中：Make
把规则组织成**依赖图（DAG）**，从目标向下检查每个依赖的**修改时间**：若依赖比目标新（或目标不存在），就执行命令重新生成。因此修改
`util.h` 会触发 `main.o`、`util.o`、`app` 都重建，而修改只影响 `main.c` 时只重编译 `main.o`
并重新链接。

判断过期的条件：

$$ \\text{rebuild}(T) \\iff \\exists, D \\in \\text{deps}(T):\\
\\text{mtime}(D) \> \\text{mtime}(T)\\ \\lor\\ T\\ \\text{不存在} $$

其中：

  - $T$：目标文件；
  - $D$：目标的某个依赖文件，$\\text{deps}(T)$ 是它们的集合；
  - $\\text{mtime}(\\cdot)$：文件的最后修改时间；
  - 满足公式即重新执行 $T$ 的命令。

<!-- end list -->

``` bash
make                  # 构建默认目标
make app              # 构建指定目标
make -n               # 只打印将执行的命令（dry run）
make -j8              # 并行 8 个任务
make -B               # 强制重建所有
make -C subdir        # 进入目录执行
make VAR=value        # 命令行覆盖变量
make -p | less        # 打印内置规则与变量数据库（调试）
make --debug=b        # 解释为何某目标被重建
```

## 伪目标 .PHONY

`clean`、`all`、`test` 这类**不是文件**的目标，若目录里恰好存在同名文件，Make 会认为"已是最新"而不执行。用
`.PHONY` 声明：

``` makefile
.PHONY: all clean test install

all: app
test: app
    ./app --selftest
clean:
    $(RM) app *.o
install: app
    install -D app $(DESTDIR)/usr/bin/app
```

## 变量

``` makefile
CC      := gcc
CFLAGS  := -O2 -Wall -Wextra -Iinclude
LDFLAGS := -L/opt/lib
LDLIBS  := -lm
SRCS    := main.c util.c
OBJS    := $(SRCS:.c=.o)           # 替换后缀：main.o util.o

app: $(OBJS)
    $(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@
```

| 赋值                  | 含义                         |
| ------------------- | -------------------------- |
| `=`                 | **递归展开**：使用时才求值（可能延迟/重复求值） |
| `:=`                | **立即展开**：赋值时求值（推荐，行为可预测）   |
| `?=`                | 变量未定义时才赋值（允许环境变量/命令行覆盖）    |
| `+=`                | 追加                         |
| `$(VAR)` / `${VAR}` | 引用变量                       |
| `$(shell cmd)`      | 执行命令并取输出                   |

约定变量：`CC`、`CXX`、`CFLAGS`（C 编译选项）、`CXXFLAGS`、`CPPFLAGS`（预处理选项如 `-I
-D`）、`LDFLAGS`、`LDLIBS`、`AR`、`RM`，内置规则会使用它们，见
[警告选项](0498_Programing_Compiler_GCC_Warnings.md)、[优化选项](0499_Programing_Compiler_GCC_Optimize.md)。

## 自动变量与模式规则

重复书写每个 `.o` 规则很繁琐，用**模式规则**与**自动变量**概括，见
[自动变量](0506_Build_Make_AutoVar.md)、[模式规则](0507_Build_Make_Pattern.md)：

``` makefile
%.o: %.c
    $(CC) $(CFLAGS) -c $< -o $@          # $< 第一个依赖，$@ 目标
```

## 自动生成头文件依赖

手写头文件依赖容易遗漏（改了头文件不重编译）。让编译器生成：

``` makefile
CFLAGS += -MMD -MP                       # 生成 .d 依赖文件（-MP 防止头文件被删时报错）
DEPS := $(OBJS:.o=.d)
-include $(DEPS)                         # 包含它们；前面的 - 表示文件不存在时不报错
```

## 条件、函数与包含

``` makefile
ifeq ($(DEBUG),1)
    CFLAGS += -g -O0
else
    CFLAGS += -O2
endif

SRCS := $(wildcard src/*.c)                         # 通配
OBJS := $(patsubst src/%.c,build/%.o,$(SRCS))       # 模式替换
$(info building $(words $(SRCS)) files)             # 打印信息
include config.mk                                   # 包含其他 Makefile
```

## 命令前缀与错误处理

| 前缀/选项                      | 作用                            |
| -------------------------- | ----------------------------- |
| `@cmd`                     | 不回显命令本身（安静）                   |
| `-cmd`                     | 忽略该命令的错误                      |
| `+cmd`                     | 即使 `-n` 也执行（递归 make）          |
| `make -k`                  | 出错后继续构建其他目标                   |
| `.ONESHELL:`               | 一个 recipe 的所有行放在同一个 shell 中执行 |
| `.DELETE_ON_ERROR:`        | 命令失败时删除半成品目标，避免脏文件            |
| `SHELL := /bin/bash`       | 指定 shell                      |
| `.SECONDARY` / `.PRECIOUS` | 保留中间文件                        |

## 常见问题

1.  **`*** missing separator. Stop.`**：命令行缩进用了空格而不是 Tab（编辑器设置，见 [Vim
    配置与插件](0491_Tools_Vim_Config.md)、[EditorConfig](0552_Programing_Format_EditorConfig.md)）。
2.  **改了头文件没有重新编译**：缺少头文件依赖，使用 `-MMD`。
3.  **目标明明存在却总被重建**：目标名与实际生成的文件名不一致；或命令没有真正生成该目标。
4.  **Make 命令里 `cd` 无效**：每行独立 shell，写 `cd dir && cmd` 或 `.ONESHELL`。
5.  **`$` 在命令里**：Make 变量用 `$(X)`，shell 变量要写 `$$X`。
6.  **规模大了该用什么**：[CMake 概览](0053_Build_Cmake.md) 生成 Makefile/Ninja，见
    [Ninja](0508_Build_Ninja.md)；`make` 并行安全需要正确声明依赖。

## 相关文章

  - [自动变量 $@ $\<](0506_Build_Make_AutoVar.md)
  - [模式规则](0507_Build_Make_Pattern.md)
  - [Make](0063_Build_Make.md)
  - [Ninja](0508_Build_Ninja.md)
