-----

| Title     | Build MSBuild                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:04:46Z`                               |
| Updated @ | `2026-11-30T20:04:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/516) |

-----

# MSBuild

**MSBuild（Microsoft Build Engine）**是 Windows 与 .NET 生态的**官方构建引擎**，是
[Visual Studio](0144_Tools_VisualStudio.md)
项目文件（`.vcxproj`、`.csproj`、`.sln`）背后的构建工具。在 Visual Studio
里点"生成"时，实际调用的就是 MSBuild；它也能在没有 IDE 的**命令行与 CI** 中独立运行。对 C++ 来说，它驱动
[MSVC](0501_Programing_Compiler_MSVC.md) 编译器与链接器；对 .NET 来说，`dotnet
build` 内部也使用 MSBuild。

## 核心概念

``` mermaid
flowchart TD
    S["解决方案 .sln 多个项目与配置"] --> P["项目文件 .vcxproj .csproj XML"]
    P --> PR["属性 Property 变量 如 Configuration Platform"]
    P --> I["项 Item 文件集合 如 ClCompile 源文件"]
    P --> T["目标 Target 步骤 如 Build Clean"]
    T --> K["任务 Task 具体动作 如 CL Link Copy Exec"]
    P --> IM["导入 Import props 与 targets 文件 提供默认行为"]
```

图中：MSBuild 项目是 **XML
文件**，包含**属性**（键值变量）、**项**（文件集合）、**目标**（有序的构建步骤）和**任务**（实际执行的程序，如调用
`cl.exe`）；通过 **Import** 引入 `.props`/`.targets` 提供标准构建流程，这就是为什么一个
`.vcxproj` 看起来很短却能完成完整构建。

| 概念                    | 说明                                                               |
| --------------------- | ---------------------------------------------------------------- |
| **Property**          | `<Configuration>Release</Configuration>`，用 `$(Configuration)` 引用 |
| **Item**              | `<ClCompile Include="src\*.cpp" />`，文件列表，用 `@(ClCompile)` 引用     |
| **Target**            | `<Target Name="Build" DependsOnTargets="...">`，包含任务；有依赖和条件       |
| **Task**              | `Csc`、`Cl`、`Link`、`Copy`、`Exec`、`MakeDir`…                       |
| **Condition**         | `Condition="'$(Configuration)'=='Debug'"`                        |
| **.props / .targets** | 属性与目标的共享定义（`Directory.Build.props` 为整个目录树统一设置）                   |

## 命令行使用

``` bat
:: 在 "Developer Command Prompt / PowerShell for VS" 中（已设置 PATH）
msbuild MyApp.sln /p:Configuration=Release /p:Platform=x64 /m
msbuild MyApp.vcxproj /t:Rebuild /p:Configuration=Debug
msbuild MyApp.sln /t:Clean;Build /v:minimal /nologo
msbuild /?                          :: 帮助
msbuild MyApp.vcxproj /t:ClCompile /p:SelectedFiles=src\a.cpp     :: 只编译某个文件
msbuild MyApp.sln /bl               :: 生成二进制日志 msbuild.binlog（用 Structured Log Viewer 分析，排查慢与错）
msbuild MyApp.sln /p:RestorePackagesConfig=true /t:Restore         :: NuGet 还原
```

| 选项                           | 含义                                                  |
| ---------------------------- | --------------------------------------------------- |
| `/p:Name=Value`（`/property`） | 设置属性（如 `Configuration`、`Platform`、`OutDir`）         |
| `/t:Target`（`/target`）       | 指定目标（`Build`、`Rebuild`、`Clean`、`Restore`、`Publish`） |
| `/m[:N]`                     | 并行构建（多进程），默认核数                                      |
| `/v:级别`                      | 日志详细程度：quiet、minimal、normal、detailed、diagnostic     |
| `/bl`                        | 二进制日志，**最强的诊断手段**                                   |
| `/clp:ErrorsOnly;Summary`    | 控制台日志选项                                             |
| `/restore`                   | 先还原再构建                                              |
| `/graph`                     | 图形构建（项目级并行）                                         |

## vcxproj 片段

``` xml
<Project DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <ItemGroup Label="ProjectConfigurations">
    <ProjectConfiguration Include="Release|x64"><Configuration>Release</Configuration><Platform>x64</Platform></ProjectConfiguration>
  </ItemGroup>
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.Default.props" />
  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|x64'" Label="Configuration">
    <ConfigurationType>Application</ConfigurationType>
    <PlatformToolset>v143</PlatformToolset>        <!-- VS 2022 工具集 -->
  </PropertyGroup>
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.props" />
  <ItemDefinitionGroup Condition="'$(Configuration)|$(Platform)'=='Release|x64'">
    <ClCompile>
      <WarningLevel>Level4</WarningLevel>
      <Optimization>MaxSpeed</Optimization>          <!-- 对应 /O2，见 MSVC -->
      <LanguageStandard>stdcpp20</LanguageStandard>
      <RuntimeLibrary>MultiThreadedDLL</RuntimeLibrary>   <!-- /MD -->
    </ClCompile>
  </ItemDefinitionGroup>
  <ItemGroup>
    <ClCompile Include="main.cpp" />
    <ClInclude Include="util.h" />
  </ItemGroup>
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.targets" />
</Project>
```

`ClCompile` 项上的元数据（`WarningLevel`、`Optimization`）对应
[MSVC](0501_Programing_Compiler_MSVC.md)
的命令行选项（`/W4`、`/O2`）；修改项目属性页最终改写这些
XML。

## 统一设置：Directory.Build.props

在解决方案根放置，自动导入到下面所有项目，避免每个项目重复：

``` xml
<!-- Directory.Build.props -->
<Project>
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>   <!-- 对应 -Werror，见 警告选项 -->
    <OutDir>$(MSBuildThisFileDirectory)bin\$(Configuration)\</OutDir>
  </PropertyGroup>
</Project>
```

对应概念：`Directory.Packages.props`（集中管理 NuGet
版本）、`Directory.Build.targets`。

## 与其他构建系统的关系

| 场景                 | 做法                                                                                                                                                                                                                           |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 纯 Visual Studio 项目 | 直接 MSBuild，IDE 与 CI 共用 `.sln`                                                                                                                                                                                                |
| **CMake 项目**       | `cmake -G "Visual Studio 17 2022"` 生成 `.sln/.vcxproj`，再 `cmake --build` 调用 MSBuild；或使用 Ninja（更快），见 [Generators](0156_Build_Cmake_Generators.md)、[CMake on Windows](0061_Build_Cmake_Windows.md)、[Ninja](0508_Build_Ninja.md) |
| .NET               | `dotnet build/publish` 内部使用 MSBuild                                                                                                                                                                                          |
| 跨平台                | .NET SDK 样式项目可在 Linux/macOS 用 MSBuild；C++ `.vcxproj` 仅 Windows                                                                                                                                                               |
| 与 Make 对比          | Make 基于文件时间戳与规则；MSBuild 基于 XML 声明、增量通过 inputs/outputs 判断，见 [Makefile 规则](0505_Build_Make_Rules.md)                                                                                                                           |

## CI 示例

``` yaml
# GitHub Actions：Windows 构建 .sln
jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: microsoft/setup-msbuild@v2              # 将 msbuild 加入 PATH
      - run: nuget restore MyApp.sln
      - run: msbuild MyApp.sln /p:Configuration=Release /p:Platform=x64 /m /bl
      - uses: actions/upload-artifact@v4
        with: { name: msbuild-binlog, path: msbuild.binlog }
```

工作流见 [workflow
语法](0483_Tools_Github_actions_Syntax.md)、[构建产物与发布](0486_Tools_Github_actions_Artifacts.md)；Windows
运行器已预装 Visual Studio。

## 排错

1.  **`MSB8020: The build tools for v143 cannot be
    found`**：缺对应的工具集，安装相应工作负载或设置
    `PlatformToolset`。
2.  **`LNK2038` / 运行库不一致**：项目间 `RuntimeLibrary` 不同，见
    [MSVC](0501_Programing_Compiler_MSVC.md)。
3.  **构建慢**：`/m` 并行、`/graph`、排除杀毒扫描、启用增量链接；用 `/bl` 找最慢的目标。
4.  **找不到 `msbuild`**：未在开发者命令提示符中；用 `vswhere -latest -requires
    Microsoft.Component.MSBuild -find MSBuild\**\Bin\MSBuild.exe` 定位。
5.  **想查看某个属性的最终值**：`msbuild /pp:preprocessed.xml`（输出展开后的项目），`/v:diag`。

## 相关文章

  - [MSVC cl](0501_Programing_Compiler_MSVC.md)
  - [Visual Studio](0144_Tools_VisualStudio.md)
  - [CMake on Windows](0061_Build_Cmake_Windows.md)
  - [构建工具概览](0190_Build.md)
