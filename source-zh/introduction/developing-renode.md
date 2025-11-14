# 开发 Renode

Renode 具备众多用于调试嵌入式软件的内置功能，例如 [使用 GDB 调试](../debugging/gdb.md)；但有时你可能希望调试 Renode 本身，尤其当你参与其开发时。

:::{note}
本章的部分内容特定于传统的 `mono` 运行时。
:::

## 使用 GDB 调试

要使用 [GDB](https://www.sourceware.org/gdb/) 调试 Renode 及其组件，请按以下步骤进行：

1. 在调试（Debug）配置下构建 Renode。

    ```bash
    ./build.sh --mono -d
    ```

1. 使用 Mono 启动 Renode 并启用调试器。

    ```bash
    ./renode -d
    ```

1. 通过 Mono 调试器连接到 Renode，例如 [使用 VS Code](#vs-code-configurations)。

1. 将 GDB 附加到正在运行的 Renode 进程，以调试内核实现（通过 GDB 调试 C 代码）。
    由于 Mono 使用信号进行流控制，GDB 需要特定命令。
    最重要的命令是：

    ```
    handle SIGXCPU SIG33 SIG35 SIG36 SIG37 SIGPWR nostop noprint
    ```
(vs-code-configurations)=

## VS Code 配置

Visual Studio Code 丰富的插件生态为开发 Renode 代码库提供了良好的开发体验。
你可以选择使用微软官方的 [VS Code](https://code.visualstudio.com/) 应用，也可以使用 OSS 发行版如 [VSCodium](https://github.com/VSCodium/vscodium) 或 [code-server](https://github.com/coder/code-server)。
官方版与 OSS 版的主要差异在于扩展市场不同，因此部分扩展在某些版本上可能不可用。

在 VS Code 中启动 Renode 时，可以使用若干开箱即用的配置（定义见 [`launch.json` 文件](https://github.com/renode/renode/blob/master/.vscode/launch.json)）：

* `Mono Launch - Release` - 等价于在控制台运行 `./build.sh --mono` 与 `./renode`。
* `Mono Launch - Debug` - 以 `Debug` 配置构建 Renode（`./build.sh --mono -d`），并在 Mono 调试器下启动。
* `(gdb) Tlib Attach` - 用于通过 GDB 连接到之前已启动的 Renode 实例，以调试翻译库（被仿真内核的实现）。

上述配置需要以下 VS Code 扩展：

* [ms-dotnettools.csdevkit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)
* [ms-vscode.mono-debug](https://marketplace.visualstudio.com/items?itemName=ms-vscode.mono-debug)
* [ms-vscode.cpptools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

### 启动 Renode 并进行调试

按照下述步骤，你可以在 Renode 中对 C# 与 C 代码设置常规断点。

1. 使用 `Mono Launch - Debug` 配置。
该过程可能耗时较长，因为它会以调试配置构建 Renode。

1. 当 Renode 启动后，加载包含你希望调试之 CPU 的平台。

1. 使用 `(gdb) Tlib Attach` 配置以连接 GDB。

1. 启动后会出现弹窗；在弹窗中输入 `mono`。

1. 在下拉列表中选择以 `/usr/bin/mono --debug --debuger-agent=...` 开头的选项，参见下方截图中高亮部分。

:::{figure-md}
![VSCode Mono drop-down list](img/mono.png)

VSCode Mono drop-down list
:::

### 实用的 VS Code 扩展

以下列出在使用 Renode 时可能有用的 VS Code 扩展：

* Description
    * [Open VSX Registry](https://open-vsx.org/)
    * [Visual Studio Marketplace](https://marketplace.visualstudio.com/)
* C# 支持（代码补全与调试）
    * [muhammad-sammy.csharp](https://open-vsx.org/extension/muhammad-sammy/csharp)
    * [ms-dotnettools.csdevkit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit)
* Mono 调试器
    * [ms-vscode.mono-debug on Open VSX](https://open-vsx.org/extension/ms-vscode/mono-debug)
    * [ms-vscode.mono-debug on VS Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-vscode.mono-debug)
* C 支持（代码补全与调试）
    * [llvm-vs-code-extensions.vscode-clangd](https://open-vsx.org/extension/llvm-vs-code-extensions/vscode-clangd) and [vadimcn.vscode-lldb](https://open-vsx.org/extension/vadimcn/vscode-lldb)
    * [ms-vscode.cpptools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
* CMake 支持（用于独立构建 Tlib）
    * [ms-vscode.cmake-tools on Open VSX](https://open-vsx.org/extension/ms-vscode/cmake-tools)
    * [ms-vscode.cmake-tools on VS Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
* Python 支持
    * [ms-python.python on Open VSX](https://open-vsx.org/extension/ms-python/python)
    * [ms-python.python on VS Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
* Robot Framework 语言服务器
    * [robocorp.robotframework-lsp on Open VSX](https://open-vsx.org/extension/robocorp/robotframework-lsp)
    * [robocorp.robotframework-lsp on VS Marketplace](https://marketplace.visualstudio.com/items?itemName=robocorp.robotframework-lsp)
* 使用 Renode 的 GDB 服务器调试嵌入式目标
    * [marus25.cortex-debug on Open VSX](https://open-vsx.org/extension/marus25/cortex-debug) and [webfreak.debug on Open VSX](https://open-vsx.org/extension/webfreak/debug)
    * [marus25.cortex-debug on VS Marketplace](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug) and [webfreak.debug on VS Marketplace](https://marketplace.visualstudio.com/items?itemName=webfreak.debug)

:::{note}

部分扩展可能需要根据你的机器环境进行额外配置。
应首先使用 CMake 构建 [Tlib](https://github.com/antmicro/tlib/blob/master/CMakeLists.txt)，以为 `clangd` 语言服务生成 `compile_commands.json` 文件。

:::
