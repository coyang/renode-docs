# 从源代码构建 Renode

本文详细说明如何准备构建环境，并构建与测试 Renode。

## 先决条件

### 核心依赖

::::{tab} Linux

以下说明已在 Ubuntu 22.04 上验证；其他发行版（尤其是基于 Debian 的）通常也可适用。

:::{tab} .NET
首先，按照安装说明安装 `.NET SDK`，说明见[官方 .NET 网站](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)。
:::

:::{tab} Mono
首先，按照安装说明安装 `mono-complete` 包；各 Linux 发行版的安装方法见[Mono 项目网站](https://www.mono-project.com/download/stable/#download-lin)。
:::

要安装其余依赖项，执行：

    sudo apt update
    sudo apt install git automake cmake autoconf libtool g++ coreutils policykit-1 \
                  libgtk-3-dev uml-utilities gtk-sharp3 python3 python3-pip

::::

::::{tab} macOS
:::{note}
对于 arm64 macOS（Apple Silicon），官方仅支持 .NET
:::

:::{tab} .NET
首先，按照安装说明安装 `.NET SDK`，说明见[官方 .NET 网站](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)。
确保安装正确的架构：Apple Silicon 选 `Arm64`，Intel 选 `x64`
:::

:::{tab} Mono
在 macOS 上，可通过[Mono 项目网站的下载链接](https://download.mono-project.com/archive/mdk-latest-stable.pkg)获取 Mono 安装包。
:::

要安装其余先决条件，执行：

    brew install binutils gnu-sed coreutils dialog cmake
    xcode-select --install

:::{note}
   以上命令需要系统已安装 [homebrew](https://brew.sh/)。
:::

::::


::::{tab} Windows

在 Windows 上构建 Renode 依赖 MinGW 与 Git Bash，并需要正确配置系统环境。

**Git**

1. 使用默认选项下载并安装 `git`
   安装包见[官方网站](https://git-scm.com/downloads)。
2. 确保安装目录（默认 `C:\Program Files\Git`）已加入系统 `PATH` 变量。

:::{note}
在 Windows 上克隆仓库之前，需要正确配置 git。在 Git Bash 中运行以下命令以设置相关选项：

    git config --global core.autocrlf false
    git config --global core.symlinks true
:::

**Python 3**

1. 从[Python 官网](https://www.python.org/downloads/)下载并安装 Windows 版 Python 3。
2. 将可执行文件路径加入系统 `PATH` 变量（安装程序可自动完成）。

**MinGW**

:::{note}

下载链接来自 `MinGW-W64-builds` 项目，源自[MinGW-W64 官方网站](https://www.mingw-w64.org/downloads/#mingw-w64-builds)

:::

1. 下载 `MinGW-w64 15.1.0`，选择 `x86_64` 架构与 `win32` 线程，[下载地址](https://github.com/niXman/mingw-builds-binaries/releases/download/15.1.0-rt_v12-rev0/x86_64-15.1.0-release-win32-seh-msvcrt-rt_v12-rev0.7z)。
2. 解压后将其中的 `mingw64\bin` 目录（例如 `C:\mingw-w64\mingw64\bin`）加入系统 `PATH` 变量。

**CMake**

1. 从[CMake 官网](https://cmake.org/download/)下载并安装 Windows 版 CMake。
2. 确保安装目录已加入系统 `PATH`（安装程序通常会提供该选项）。

**C# 构建工具**

:::{tab} .NET

参见[官方 .NET 网站](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)安装 `.NET SDK`。

:::

:::{tab} .NET Framework

1. 下载 [VS Build Tools 2019](https://aka.ms/vs/16/release/vs_BuildTools.exe)。
2. 运行安装程序，选择 *Visual Studio Build Tools 2019* 产品并点击 *Install* 或 *Modify*。
3. 切换到 *Individual components* 面板，选择：

   * *.NET Framework 4.6.2 targeting pack*（位于 *.NET* 部分），
   * *NuGet targets and build tasks*（位于 *Code tools* 部分）。

4. 将可执行文件路径（默认 `C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\MSBuild\Current\Bin\amd64`）加入系统 `PATH` 变量。

:::

::::

## 获取源代码

Renode 源代码托管在 GitHub：

    git clone https://github.com/renode/renode.git
    cd renode

在构建过程中会自动初始化并下载子模块，因此此时无需手动处理。

### 额外依赖（用于 Robot 框架测试）

按照上述步骤，系统中应已安装 Python。
安装 `pip` 及一些额外模块，以便使用 Robot 框架编写并运行测试用例：

    python3 -m pip install -r tests/requirements.txt

## 构建 Renode

:::{note}
在 Windows 上，本节所述构建流程仅可在 Git Bash 中执行。
:::

:::{note}
使用 `mono` 构建 Renode 时，请记得使用 `--mono` 开关（`./build.sh --mono`）。
:::

:::{note}
为 aarch64/arm64 主机（仅限 macOS 与 Linux）构建时，请使用 `--host-arch` 指定主机架构（例如 `./build.sh --host-arch aarch64`）。
:::

构建 Renode：

    ./build.sh

可用的可选参数：

    -c                                清理而非构建
    -d                                以 Debug 配置构建
    -v                                输出详细日志
    -p                                构建结束后生成安装包
    -n                                构建结束后生成 nightly 安装包
    -t                                生成可移植包
    -s                                更新子模块
    -b                                指定自定义构建属性文件
    -o                                指定自定义输出目录
    --skip-fetch                      跳过获取子模块与额外资源
    --no-gui                          关闭 GUI 构建
    --force-net-framework-version     使用与解决方案不同版本的 .NET Framework 构建
    --net                             使用 dotnet 构建
    --mono                            使用 mono 构建
    -B                                打包目标运行时（默认：linux-x64，需要 --net、-t）
    -F                                选择 Renode 的目标框架（默认：net8.0）
    --host-arch                       设置 C 组件的主机架构（默认：x86_64）
    --profile-build                   为 tlib profiling 优化的构建
    --tlib-only                       仅构建 tlib
    --tlib-arch                       仅构建单一架构（隐含 --tlib-only）
    --tlib-export-compile-commands    为 tlib 生成 'compile_commands.json'（需要 --tlib-arch）
    --host-arch                       指定 tcg 主机架构（默认：i386）
    --skip-dotnet-target-generation   不生成 'Directory.Build.targets' 文件，便于试验不同构建设置


此外，可在 `--` 之后直接传递将由构建系统接收的参数。
例如要覆盖 `CompilerPath` 属性，可执行：

    ./build.sh -- p:CompilerPath=/path/to/gcc

你也可以在 IDE（如 MonoDevelop 或 Visual Studio）中直接构建 `Renode.sln`，但至少需要先运行一次 `build.sh` 脚本。

## 生成安装包

构建脚本仅能生成原生安装包：在 Windows 上生成 `.exe` 安装程序，在 Linux 上生成 `.deb`、`.rpm` 与 `.pkg.tar.xz` 包，在 macOS 上生成 `.dmg` 镜像。

此外，还可以通过单独流程生成 [Conda](https://docs.conda.io/en/latest/) 安装包，详见[专用 README](https://github.com/renode/renode/tree/master/tools/packaging/conda)。

### 先决条件

根据系统的不同，生成 Renode 安装包可能需要额外的依赖。

:::{tab} Linux

运行：

    sudo apt-get install ruby ruby-dev rpm 'bsdtar|libarchive-tools'
    sudo gem install fpm

:::

:::{tab} macOS

macOS 无需额外依赖。

:::

::::{tab} Windows

:::{note}

本节所述打包流程仅可在 Git Bash 中执行。

:::

:::{note}

Windows 上仅支持可移植的 .NET 安装包。使用 `./build.sh -t` 进行构建。

:::

1. 下载并安装 [Inno Setup](https://jrsoftware.org/isdl.php)，并将其加入 Windows 系统 `PATH` 变量

::::

### 构建

生成二进制安装包：

    ./build.sh -p

生成可移植安装包（将 dotnet 运行时嵌入二进制）：

    ./build.sh -t

安装包版本由 `tools/version` 文件内容决定。

也可以生成 nightly 安装包：

    ./build.sh -pn

这会在输出文件名中附加日期与提交 SHA。

### 安装包位置

构建成功后，脚本会打印生成文件的位置：

:::{tab} Linux

`renode/output/packages/renode_<version>.{deb|rpm|tar.gz}`

:::

:::{tab} macOS

`renode/output/packages/renode_<version>.dmg`

:::

:::{tab} Windows

`renode/output/packages/RenodeSetup-<version>.exe`

:::
