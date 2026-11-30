-----

| Title     | Programing Package apt                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:05:07Z`                               |
| Updated @ | `2026-11-30T20:05:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/520) |

-----

# 系统包管理 apt

对 C/C++ 开发者而言，最直接的依赖来源就是**发行版的包管理器**：`apt install
libssl-dev`，几秒钟得到头文件与库，**由发行版维护安全更新，多个程序共享同一份库**。缺点是**版本由发行版决定**，并且只针对本机架构。本文聚焦"开发用途"的
apt 使用：安装 `-dev` 包、构建依赖、pkg-config、多架构交叉编译。apt 本身的完整用法见 [APT
包管理](https://junxnone.github.io/linux/#/0015_Ubuntu_APT)（或
[dpkg](https://junxnone.github.io/linux/#/0206_Tools_OS_dpkg)）。

## 运行库与开发包

Debian/Ubuntu 把一个库拆成多个包：

| 包                        | 内容                                                               | 谁需要                                                    |
| ------------------------ | ---------------------------------------------------------------- | ------------------------------------------------------ |
| `libfoo1`（运行库）           | `.so.1` 共享库                                                      | **运行**程序的用户                                            |
| **`libfoo-dev`**（开发包）    | **头文件** `/usr/include/foo/`、`libfoo.so` 符号链接、`.a`、`.pc`、CMake 配置 | **编译**程序的开发者                                           |
| `libfoo-dbg` / `-dbgsym` | 调试符号                                                             | 调试，见 [调试符号 -g 与 PDB](0526_Programing_Debug_Symbols.md) |
| `libfoo-doc`             | 文档                                                               | —                                                      |

``` bash
sudo apt update
sudo apt install build-essential cmake ninja-build pkg-config gdb       # 基本工具链
sudo apt install libssl-dev libcurl4-openssl-dev zlib1g-dev libfmt-dev nlohmann-json3-dev
apt search libboost | head
apt show libfmt-dev                 # 版本、依赖、描述
apt-file search openssl/ssl.h       # 哪个包提供这个头文件（需 apt install apt-file; apt-file update）
dpkg -L libssl-dev                  # 包含哪些文件
dpkg -S /usr/include/openssl/ssl.h  # 该文件属于哪个包
apt policy libfmt-dev               # 可用版本与来源
```

RedHat 系：`-devel` 后缀（`openssl-devel`），`dnf install`、`dnf provides
*/ssl.h`，见 [yum 与
dnf](https://junxnone.github.io/linux/#/0207_Tools_OS_yum_dnf)。

## 查找头文件与库

``` mermaid
flowchart LR
    A["编译器需要头文件与库"] --> B["pkg-config 查询 .pc 文件"]
    A --> C["CMake find_package 读取 Config 或 Find 模块"]
    A --> D["默认搜索路径 usr include usr lib 与 multiarch"]
    B --> P["usr lib x86_64-linux-gnu pkgconfig"]
    C --> Q["usr lib x86_64-linux-gnu cmake"]
```

图中：apt 安装的开发包把 `.pc`（给 pkg-config）与 CMake
配置文件放到标准位置，所以构建系统能**自动找到**；Debian
的 **multiarch** 把库放在 `/usr/lib/<三元组>/`（如 `x86_64-linux-gnu`）。

``` bash
pkg-config --cflags --libs openssl              # -I/usr/include ... -lssl -lcrypto
pkg-config --modversion fmt
gcc main.c $(pkg-config --cflags --libs libcurl) -o app
dpkg-architecture -qDEB_HOST_MULTIARCH          # x86_64-linux-gnu
```

构建系统用法见 [pkg-config](0064_Build_pkgconfig.md)、[find\_package 与 Config
文件](0510_Build_Cmake_FindPackage.md)、[Meson](0514_Build_Meson.md) 的
`dependency()`。

## 为某个软件安装全部构建依赖

``` bash
# 需要 /etc/apt/sources.list 启用 deb-src 源
sudo apt build-dep nginx                  # 安装编译 nginx 所需的全部依赖
sudo apt source nginx                     # 下载源码包（含 Debian 补丁）
apt-get source --compile hello            # 下载并编译
sudo apt install devscripts equivs
mk-build-deps -i debian/control           # 根据 debian/control 创建并安装虚拟的构建依赖包
```

对从源码编译软件（`./configure && make`）极其有用，见 [源码编译 configure
make](https://junxnone.github.io/linux/#/0208_Linux_Build_Source)。

## 多架构与交叉编译

``` bash
sudo dpkg --add-architecture arm64
# Ubuntu 需调整 /etc/apt/sources.list.d：为 arm64 指定 ports.ubuntu.com 源（amd64 源加 [arch=amd64]）
sudo apt update
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
sudo apt install libssl-dev:arm64 libfmt-dev:arm64            # 目标架构的开发包
aarch64-linux-gnu-gcc main.c -o app $(PKG_CONFIG_PATH=/usr/lib/aarch64-linux-gnu/pkgconfig pkg-config --cflags --libs openssl)
```

CMake 需配合 [工具链文件](0513_Build_Cmake_Toolchain.md) 设置 sysroot 与
`PKG_CONFIG_LIBDIR`；概念见
[交叉编译](0497_Programing_Compiler_CrossCompile.md)。也可用
**`debootstrap`/`mmdebstrap`** 创建 arm64 的 chroot 作为 sysroot，在 QEMU 里构建。

## 版本问题与对策

发行版的库版本常常**落后**于项目需要：

| 方案                                               | 说明                                                                                                                                                   |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 使用较新的发行版/Backports                               | `apt -t bookworm-backports install ...`                                                                                                              |
| PPA（Ubuntu）/第三方仓库                                | `add-apt-repository ppa:...`（注意可信度）                                                                                                                  |
| **vcpkg / Conan**                                | 项目自己管理版本，见 [vcpkg](0518_Programing_Package_vcpkg.md)、[Conan](0519_Programing_Package_Conan.md)                                                       |
| [FetchContent](0511_Build_Cmake_FetchContent.md) | 源码拉取到项目里                                                                                                                                             |
| 容器                                               | 用指定发行版的镜像做构建环境，见 [Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker)、[Remote SSH 与 Dev Containers](0489_Tools_VSCode_Remote.md) |
| 从源码安装到 `/opt` 或 `~/.local`                       | 设置 `CMAKE_PREFIX_PATH`、`PKG_CONFIG_PATH`、`LD_LIBRARY_PATH`                                                                                           |
| 发行版打包                                            | 构建自己的 `.deb`，见 [dpkg](https://junxnone.github.io/linux/#/0206_Tools_OS_dpkg)                                                                         |

## 系统包与语言包的取舍

| 方式                              | 优点              | 缺点                     |
| ------------------------------- | --------------- | ---------------------- |
| apt 系统包                         | **快、共享、自动安全更新** | 版本固定，跨平台不一致            |
| 项目内依赖（vcpkg/Conan/FetchContent） | 版本精确可复现，跨平台一致   | 需要编译/下载，占用空间，安全更新需自己跟进 |

团队常见做法：**开发工具链**（编译器、CMake、Ninja、ccache、gdb）用 apt；**项目依赖**用 vcpkg/Conan
锁定版本；CI 使用同一镜像保证一致。

## 常见问题

1.  **`fatal error: xxx.h: No such file or directory`**：没装 `-dev`
    包，`apt-file search` 找提供者。
2.  **`cannot find -lxxx`**：缺少 `libxxx-dev`（`libxxx.so` 符号链接在 dev 包中）。
3.  **`undefined reference` 但库已安装**：链接顺序或缺 `-l`，见 [链接器 ld
    lld](0503_Programing_Compiler_Linker.md)。
4.  **多个版本冲突**：`apt policy`、`update-alternatives`（切换默认 gcc/clang 版本），见
    [GCC 安装](0166_Programing_Compiler_GCC_UbuntuInstall.md)。
5.  **运行时 `libxxx.so.N: cannot open shared object file`**：缺运行库，`apt-file
    search libxxx.so.N`，见
    [ldd](https://junxnone.github.io/linux/#/0124_Tools_ldd)。
6.  **想知道一个二进制依赖哪些包**：`ldd` + `dpkg -S`。

## 相关文章

  - [vcpkg](0518_Programing_Package_vcpkg.md)
  - [Conan](0519_Programing_Package_Conan.md)
  - [pkg-config](0064_Build_pkgconfig.md)
  - [GCC 安装](0166_Programing_Compiler_GCC_UbuntuInstall.md)
