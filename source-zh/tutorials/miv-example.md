# Microsemi Mi-V 示例

在本教程中，你将学习如何搭建一个由 Microsemi 提供、采用 RISC-V CPU 的单块 Mi-V 开发板的完整仿真环境。
内容涵盖从安装 Renode、基础命令，到[与 Microsemi 的 SoftConsole IDE 集成](#softconsole-integration)的全过程。

虽然本教程聚焦于单一的 Mi-V 平台，Renode 支持在同一仿真中运行多台设备——将该场景扩展为多个互联节点也相当容易。

## 安装

Renode 框架托管在 [GitHub](https://github.com/renode/renode)。
你可以按照 [README](https://github.com/renode/renode/blob/master/README.md) 中的流程下载并安装，但最简单的入门方式是从 <https://github.com/renode/renode/releases> 下载二进制发行版。
预编译包提供为 Linux 的 deb 与 rpm、macOS 的 dmg，以及 Windows 的 zip 压缩包。

## 启动 Renode

与 Renode 交互的方式之一是其命令行界面。

安装完成后，你应能在命令行运行 `renode` 命令。
或者，查找 Renode.exe 可执行文件。
启动 Renode 后，你会看到两个窗口——一个是 Renode 的智能日志器，另一个是称为“Monitor”的 CLI。

在该窗口中，你可以创建并控制整个仿真环境。

## 脚本

虽然可以交互式输入所有命令，但更好的做法是将它们组织成可复用的 Renode 脚本，通常以 “.resc” 为扩展名。
其目的包括加载二进制、设置初始条件、准备环境、将机器连接到网络等。

本文将使用 Renode 安装包中提供的脚本：{script}`scripts/single-node/miv.resc <single-node/miv.resc>`。
关于你将运行的具体脚本详情，请在 Renode 安装目录检查该文件（例如 Linux 的路径为 “/opt/renode/scripts”）。

## 载入我们的配置

该脚本会创建一台机器，并加载一个基于 LiteOS 的示例应用。

要运行脚本，使用 `include` 命令（或简写 `i`），并在待加载脚本路径前加上 `@`，如下：

```none
include @scripts/single-node/miv.resc
```

脚本加载后，你会看到一个新的终端窗口——由 `showAnalyzer` 命令打开的 UART 窗口。

在提供的脚本中，我们使用托管在线的预编译二进制，但你也可以在加载脚本前通过设置 `$bin` 变量来提供自己的二进制：

```none
$bin=@path/to/application.elf
```

仿真此时已加载，但尚未启动。
你可以使用 `start` 与 `pause` 控制它——以及下一节描述的其他命令。

## 简单命令

### 启动与暂停

要控制仿真是否运行，使用 `start` 与 `pause`。

### 机器

在脚本中，我们使用 `mach create` 命令创建机器。
这会切换 Monitor 的上下文。
后续所有命令都针对当前机器执行。

要更换当前机器，使用 `mach set` 命令。
可使用编号或机器名，例如 `mach set 1` 或 `mach set "MI-V"`。

使用 `mach` 命令可列出所有机器。
要清除当前选择使用 `mach clear`。

### 访问外设

所有外设都可在 Monitor 中访问，其大多数方法与属性对用户可见。
使用 `peripherals` 命令可列出所有可用外设。

### 外设的方法与属性

要访问某个外设，你需要提供其完全限定名称。
所有外设均注册在 `sysbus`，因此使用 `sysbus.uart` 访问 UART，或使用 `sysbus.gpioOutputs.led0` 访问某个 LED。

在多数示例中使用了 `using sysbus` 命令，可省略 `sysbus.` 前缀。

输入外设名称会显示其可用方法、字段与属性的列表。
该列表是自动生成的，因此许多可访问成员并非为终端用户设计。

列表会为每类成员展示正确的 Monitor 语法示例。

### 其他命令

要查找内置 Monitor 命令的信息，输入 `help` 并参考文档。
运行 `help builtin_command_name` 会打印给定命令的帮助。

## 调试与检查

Renode 提供多种方式来验证应用行为。
得益于对环境的完全控制，你可以以对被仿真应用 100% 透明的方式添加日志、事件钩子、交互式代码调试等。

这里我们仅展示几种可用的调试选项。

### 函数名日志

当应用卡住或行为异常时，检查函数调用轨迹通常是个好主意。
要在选定机器上启用函数名日志，运行 `cpu LogFunctionNames true`（分别使用 `false` 关闭）。

由于日志数据量可能过大而难以使用，你可以过滤为以指定前缀开头的函数。
例如 `cpu LogFunctionNames true "UART_ LOS_"` 只会记录以 "UART_" 或 "LOS_" 前缀开头的函数。

### 外设访问日志

如果你的驱动行为不正确，建议检查与其控制设备的通信。
要启用记录 CPU 与 UART 外设之间每次交互，运行 `sysbus LogPeripheralAccess uart`。

该特性仅适用于直接注册在系统总线上的外设。

### GDB

流行的调试工具 GDB 可用于分析在 Renode 中运行的应用。
它使用与 OpenOCD 相同的远程协议，因此可以轻松集成到大多数基于 GDB 的 IDE，如 SoftConsole 或 Eclipse。
要在 Renode 中启动 GDB stub，运行 `machine StartGdbServer 3333`（其中 3333 为示例端口号），并在 GDB 中通过 `(gdb) target remote :3333` 进行连接。
要启动仿真，需要同时在 Renode 中运行 `start`，并在 GDB 中运行 `continue`。

你可以使用 GDB 的大多数常规功能：断点、监视点、单步、读/写变量等。
还可以在 GDB 中使用 `monitor` 命令直接向 Renode CLI 发送命令（避免在两个控制台窗口之间切换）。

## SoftConsole 集成

Renode 的主要目标之一是与开发者日常使用的工具轻松集成。
一个很好的例子是 [SoftConsole，Microsemi 的基于 Eclipse 的 IDE](https://www.microsemi.com/product-directory/design-tools/4879-softconsole)。

SoftConsole 提供的调试能力通常用于连接到硬件时。
通过更改项目设置，你可以将其连接到 Renode。

首先在 renode 中运行 GDB 服务器：

```none
(monitor) include @scripts/single-node/miv.resc
(MI-V) machine StartGdbServer 3333 true
```

请注意参数 `true`——这会在 GDB 客户端连接后强制 Renode 自动启动。

接下来需要在 SoftConsole 中配置调试配置。

在 Project Explorer 中右键你的项目名，选择 `Debug As` 与 `Debug Configurations...`。

![image](miv/softconsole-debug.png)

这会打开一个窗口，你需要进入 `Debugger` 选项卡。
在那里，取消勾选 `Start OpenOCD locally`，因为 Renode 将承担与 OpenOCD 相同的职责。

![image](miv/softconsole-openocd.png)

你必须确认 `Remote Target` 部分的远程端口号与 `StartGdbServer` 命令中提供的端口一致。

完成上述更改后，点击 `Debug`。
SoftConsole 会连接到 Renode，仿真将自动启动。

默认情况下，你会看到在 `main` 函数起始处命中一个断点。

在 SoftConsole 中，你可以添加自定义断点、检查和修改变量，并单步你的代码，同时仍可通过 Monitor 以常规方式与 Renode 交互。

![image](miv/softconsole-breakpoint.png)
