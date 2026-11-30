-----

| Title     | Build Make Pattern                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:57:53Z`                               |
| Updated @ | `2026-11-30T19:57:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/507) |

-----

# 模式规则

当一个项目有几十上百个源文件时，为每个 `.o` 写一条规则既冗长又易错。**模式规则（pattern rule）**用 `%`
通配符描述"**任何 `X.c` 可以生成 `X.o`**"这样的**通用转换规则**，Make
会据此自动推导各文件的构建方法。它与
[自动变量](0506_Build_Make_AutoVar.md) 一起构成现代 Makefile 的核心。规则基础见
[Makefile 规则](0505_Build_Make_Rules.md)。

## 语法

``` makefile
%.o: %.c
    $(CC) $(CFLAGS) -c $< -o $@
```

`%` 匹配**一段非空字符串（茎 stem）**，目标与依赖中的 `%` 取相同的值：构建 `main.o` 时 `%=main`，依赖即
`main.c`；`$*` 就是这个茎。

``` mermaid
flowchart LR
    T["需要构建 util.o"] --> M["匹配模式 %.o 茎 util"]
    M --> D["依赖 util.c 存在?"]
    D -->|"存在"| R["执行 recipe CC -c util.c -o util.o"]
    D -->|"不存在"| N["尝试其他模式规则 都不行则报 No rule to make target"]
```

图中：Make 遇到没有显式规则的目标时，在所有模式规则里寻找\*\*目标匹配且依赖存在（或可构建）\*\*的那条，实例化后执行；找不到则报错
`No rule to make target`。

## 完整示例

``` makefile
CC       := gcc
CFLAGS   := -O2 -Wall -Wextra -MMD -MP
BUILD    := build
SRCS     := $(wildcard src/*.c)
OBJS     := $(patsubst src/%.c,$(BUILD)/%.o,$(SRCS))
DEPS     := $(OBJS:.o=.d)

app: $(OBJS)
    $(CC) $^ -o $@

$(BUILD)/%.o: src/%.c | $(BUILD)          # 模式规则：build/X.o 由 src/X.c 生成
    $(CC) $(CFLAGS) -c $< -o $@

$(BUILD):
    mkdir -p $@

-include $(DEPS)                           # 头文件依赖，见 Makefile 规则

.PHONY: clean
clean:
    $(RM) -r $(BUILD) app
```

新增源文件只需放入 `src/`，不用改 Makefile；`$(wildcard ...)` 收集源文件，`$(patsubst ...)`
计算对应目标。

## 内置隐含规则

GNU Make 内置了许多**隐含规则**（implicit rules），所以最简单的情况下甚至不用写规则：

``` makefile
# 只有这个 Makefile，目录里有 hello.c：
CFLAGS = -O2 -Wall
hello: hello.o            # 没写 hello.o 的规则，Make 用内置的 %.o: %.c 推导
```

``` bash
make -p | grep -B1 -A3 '^%.o: %.c'        # 查看内置规则
# %.o: %.c
#   $(COMPILE.c) $(OUTPUT_OPTION) $<
make -r                                    # -r 禁用内置规则（大项目建议显式写规则，加快并避免意外）
```

内置规则使用的变量：`CC`、`CFLAGS`、`CPPFLAGS`、`CXX`、`CXXFLAGS`、`LDFLAGS`、`LDLIBS`、`AR`、`ARFLAGS`，因此设置这些变量就能调整行为。

| 内置转换            | 规则                                  |
| --------------- | ----------------------------------- |
| `.c → .o`       | `$(CC) $(CPPFLAGS) $(CFLAGS) -c`    |
| `.cc/.cpp → .o` | `$(CXX) $(CPPFLAGS) $(CXXFLAGS) -c` |
| `.o → 可执行`      | `$(CC) $(LDFLAGS) $^ $(LDLIBS)`     |
| `.s → .o`       | 汇编                                  |
| `.y/.l → .c`    | yacc/lex                            |

## 静态模式规则

模式规则对**所有**能匹配的目标生效，可能误伤；**静态模式规则**限定在**明确列出的目标**：

``` makefile
$(OBJS): build/%.o: src/%.c | build       # 仅对 $(OBJS) 中的目标，语法：targets: target-pattern: prereq-pattern
    $(CC) $(CFLAGS) -c $< -o $@
```

优点：更精确、可以对不同目标集使用不同规则（如 `$(C_OBJS)` 与 `$(CXX_OBJS)`）。

## 多种语言与多目录

``` makefile
# C 与 C++ 混合
build/%.o: src/%.c   | build ; $(CC)  $(CFLAGS)   -c $< -o $@
build/%.o: src/%.cpp | build ; $(CXX) $(CXXFLAGS) -c $< -o $@

# 同一个目录结构的多级子目录：模式中的 % 可以含 /
build/%.o: src/%.c
    @mkdir -p $(@D)                       # 子目录需要先创建
    $(CC) $(CFLAGS) -c $< -o $@
# src/net/tcp.c  →  build/net/tcp.o（茎为 net/tcp）
```

## 其他常见模式

``` makefile
%.pdf: %.md                              # 文档转换
    pandoc $< -o $@                      # 见 Pandoc 文章
%.png: %.dot                             # Graphviz
    dot -Tpng $< -o $@
%.d: %.c                                 # 旧式依赖生成
    $(CC) -MM $< > $@
lib%.a: %.o                              # 打包
    $(AR) rcs $@ $^
```

## 模式规则的优先与限制

  - **链式规则**：Make 可以通过多个模式规则链式推导（如 `.y → .c → .o`），中间文件在成功后会被删除，想保留用
    `.SECONDARY:` 或 `.PRECIOUS:`。
  - **选择规则的顺序**：优先使用依赖**已存在**的规则；多个匹配时取**茎最短**/先定义的；显式规则优先于隐含规则。
  - **取消内置规则**：`%.o: %.c ;`（空 recipe）或 `.SUFFIXES:` 清空旧式后缀规则。
  - **`%` 只能出现一次**于目标中（`%.o` 可以，`%/%.o` 不行）。
  - **并行构建**（`-j`）要求依赖关系完整，否则模式规则无法保证顺序，见 [Makefile
    规则](0505_Build_Make_Rules.md)。

## 与其他构建系统对比

模式规则是 Make 实现"按文件类型统一处理"的方式；**CMake/Ninja/Meson/Bazel**
则由工具自动展开每个源文件的规则，用户只声明 target 与源文件，见
[CMake
概览](0053_Build_Cmake.md)、[Ninja](0508_Build_Ninja.md)、[Meson](0514_Build_Meson.md)。

## 常见问题

1.  **`make: *** No rule to make target 'x.o'`**：对应的源文件不存在或路径与模式不匹配（如源码在
    `src/` 而模式是 `%.c`）。
2.  **规则被意外匹配**：使用静态模式规则，或把规则放得更具体。
3.  **中间文件被自动删除**：链式推导的产物；`.SECONDARY:` 保留。
4.  **子目录里的对象文件目录不存在**：`mkdir -p $(@D)`，或 order-only 依赖。
5.  **想对某个文件用不同选项**：目标特定变量 `build/special.o: CFLAGS += -O0`。
6.  **新增头文件不触发重编译**：缺 `-MMD -MP` 与 `-include $(DEPS)`。

## 相关文章

  - [Makefile 规则 目标 依赖](0505_Build_Make_Rules.md)
  - [自动变量 $@ $\<](0506_Build_Make_AutoVar.md)
  - [Ninja](0508_Build_Ninja.md)
  - [Make](0063_Build_Make.md)
