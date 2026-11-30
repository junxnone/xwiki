-----

| Title     | Build Make AutoVar                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:57:47Z`                               |
| Updated @ | `2026-11-30T19:57:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/506) |

-----

# 自动变量 $@ $\<

在 Makefile 的**命令（recipe）**里，Make
会为每条规则自动设置一组**自动变量**，分别代表"当前目标"、"第一个依赖"、"所有依赖"等。它们让规则可以**写一次、适用于许多文件**，与
[模式规则](0507_Build_Make_Pattern.md) 配合是写出简洁 Makefile 的关键。规则基础见 [Makefile
规则](0505_Build_Make_Rules.md)。

## 最常用的几个

``` makefile
app: main.o util.o
    $(CC) $^ -o $@
#   $^ = main.o util.o   所有依赖（去重）
#   $@ = app             目标文件名

%.o: %.c
    $(CC) $(CFLAGS) -c $< -o $@
#   $< = 第一个依赖（如 main.c）
#   $@ = 目标（如 main.o）
```

| 变量                | 含义                               | 常用于                                                 |
| ----------------- | -------------------------------- | --------------------------------------------------- |
| **`$@`**          | 当前规则的**目标**文件名                   | `-o $@`                                             |
| **`$<`**          | **第一个**依赖的文件名                    | `-c $<`（只编译源文件，不含头文件）                               |
| **`$^`**          | **所有**依赖，**去重**，以空格分隔            | 链接：`$(CC) $^ -o $@`                                 |
| `$+`              | 所有依赖，**保留重复**与顺序                 | 库顺序敏感时（见 [链接器](0503_Programing_Compiler_Linker.md)） |
| `$?`              | **比目标新**的所有依赖                    | 增量打包：`ar r lib.a $?`                                |
| `$*`              | 模式规则中**匹配 `%` 的"茎"（stem）**       | 派生文件名：`$*.d`                                        |
| `$(@D)` / `$(@F)` | `$@` 的目录部分 / 文件名部分               | `mkdir -p $(@D)`                                    |
| `$(<D)` / `$(<F)` | `$<` 的目录 / 文件名                   | —                                                   |
| `$\|`             | **仅顺序（order-only）依赖**列表          | 输出目录依赖                                              |
| `$%`              | 归档成员名（`lib.a(foo.o)` 时为 `foo.o`） | 少用                                                  |

表中最常记住的是 `$@`、`$<`、`$^` 三个；`$^` 与 `$+` 的差异：`$^` 会去掉重复项，`$+`
保留（静态库循环依赖需要重复出现）。

## 示例：理解每个变量的值

``` makefile
# 目标 all.txt，依赖 a.txt b.txt a.txt（a 重复），其中 b.txt 比 all.txt 新
all.txt: a.txt b.txt a.txt
    @echo "@ = $@"        # all.txt
    @echo "< = $<"        # a.txt
    @echo "^ = $^"        # a.txt b.txt
    @echo "+ = $+"        # a.txt b.txt a.txt
    @echo "? = $?"        # b.txt   （只列出比目标新的）
    cat $^ > $@
```

``` makefile
build/%.o: src/%.c | build               # | 之后是 order-only 依赖：build 目录只需存在，不触发重建
    $(CC) $(CFLAGS) -MMD -MP -c $< -o $@
    @echo "stem=$* dir=$(@D) file=$(@F)"      # 例如 stem=main dir=build file=main.o
build:
    mkdir -p $@
```

**order-only 依赖**写在 `|`
之后：只要求它们**先存在**，其时间戳变化**不会**导致目标重建——正是"输出目录"的需求（目录的
mtime 会在添加文件时变化，若作为普通依赖会造成每次都重建）。

## 自动变量只能在命令中使用

自动变量在**命令（recipe）**里有值，但**不能在依赖列表**中直接使用（依赖列表在规则解析时展开，此时还没有"当前目标"）。需要在依赖里引用目标名时使用
**二次展开**：

``` makefile
.SECONDEXPANSION:
prog: $$(addsuffix .o,$$(basename $$@))     # 依赖中使用 $$@：通过第二次展开得到 prog.o
```

大多数项目不需要，了解即可。

## 与通配、函数组合

``` makefile
SRCS := $(wildcard src/*.c)
OBJS := $(SRCS:src/%.c=build/%.o)

app: $(OBJS)
    $(CC) $^ $(LDLIBS) -o $@                # 所有 .o 链接

$(OBJS): build/%.o: src/%.c | build         # 静态模式规则：把模式限定在 $(OBJS) 内
    $(CC) $(CFLAGS) -c $< -o $@

.PHONY: clean
clean:
    $(RM) -r build app
```

静态模式规则 `targets: target-pattern: prereq-pattern`
比纯模式规则更精确：只对列出的目标生效，避免意外匹配。

## 调试技巧

``` bash
make -n                           # 预览展开后的命令，检查 $@ $< $^ 的值是否符合预期
make --debug=v                    # 详细：展示依赖检查与"为什么重建"
make -p | grep -A3 '^%.o'         # 查看内置模式规则
```

``` makefile
$(info target=$@ deps=$^)         # 在规则展开期无法使用 $@；放在 recipe 中用 @echo 更可靠
```

## 常见问题

1.  **`$<` 为空**：规则没有依赖，或在不适用的上下文使用（如 `.PHONY` 目标）。
2.  **`$^` 里混进了头文件**：把头文件写进了依赖，链接时不该包含；编译命令用 `$<`，链接用
    `$^`（头文件不会出现在链接规则的依赖里）。
3.  **想在命令里用 shell 变量 `$@`**：Make 的 `$@` 与 shell 的 `$$@`、`$$1` 不同，注意转义，见
    [Makefile 规则](0505_Build_Make_Rules.md)。
4.  **目录创建的最佳方式**：order-only 依赖 + `mkdir -p $(@D)`。
5.  **多个目标共用一个规则**：`a b: dep` 中 `$@` 依次为 a、b；一次生成多个目标需用分组目标（GNU make
    4.3：`a b &: dep`）。

## 相关文章

  - [Makefile 规则 目标 依赖](0505_Build_Make_Rules.md)
  - [模式规则](0507_Build_Make_Pattern.md)
  - [Make](0063_Build_Make.md)
  - [预处理 编译 汇编 链接](0495_Programing_Compiler_Stages.md)
