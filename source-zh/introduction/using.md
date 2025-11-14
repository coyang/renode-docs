# 使用 Renode

## 运行与退出 Renode

要启动 Renode，请在操作系统的终端中使用 `renode` 命令。

当前终端将显示 Renode 的日志窗口，并会弹出一个名为“Monitor”的新窗口——这是 Renode 的 CLI。

若要优雅地退出 Renode 并关闭所有相关窗口，可在 Monitor 中随时使用 `quit` 命令。

(monitor)=

## Monitor（Renode CLI）

Monitor 用于与 Renode 交互并控制仿真。
它提供一组基础命令，允许用户访问仿真对象。
通过 Monitor，用户可以执行这些对象提供的操作，并检查或修改其状态。

Monitor 还包含多项内置特性，使其使用体验与常见终端应用接近。

### 使用内置命令

`help` 命令会列出可用的内置命令并给出简要说明：

```none
(monitor) help
Available commands:
Name              | Description
================================================================================
alias             : sets an alias.
allowPrivates     : allow private fields and properties manipulation.
analyzers         : shows available analyzers for peripheral.
commandFromHistory: executes command from history.
createPlatform    : creates a platform.
currentTime       : prints out and logs the current emulation virtual and real time
...
```

你可以在 `help` 后加上某个内置命令作为参数，以获取该命令的更详细信息：

```none
(monitor) help analyzers
Usage:
------
analyzers [peripheral]
 lists ids of available analyzer for [peripheral]
analyzers default [peripheral]
 writes id of default analyzer for [peripheral]
```

对于参数错误或不完整的命令，Monitor 也会打印帮助信息。

为提高易用性，Monitor 支持部分自动补全。
按下 <kbd>Tab</kbd> 一次可补全当前命令，连续按两次可查看所有建议。

对于带文件参数的命令，`@` 表示文件路径；为便于使用，Renode 也支持文件名的自动补全。

```{note}
After a `@` sign, the Monitor will suggest files both in the current working directory from which Renode was run and in the Renode installation directory as a fallback - the former taking precedence in case of ambiguity.
For non existing files the Renode directory takes precedence. If you want to create a file in your local directory, use the ``$CWD`` variable or provide a full path.
```

常用命令（如 `start` 或 `quit`）通常提供简短的（多为单字母）别名（分别为 `s` 与 `q`）。

CLI 提供命令历史（使用方向键 <kbd>↑</kbd>/<kbd>↓</kbd>），并支持交互式搜索 <kbd>Ctrl</kbd>+<kbd>R</kbd>，便于重新执行先前命令。

支持通过 <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> 粘贴，或通过右键菜单粘贴。
如需清除当前命令并返回干净的提示符，请使用：<kbd>Ctrl</kbd>+<kbd>C</kbd>。

## 基本交互式工作流

在交互式运行 Renode 时，用户通常首先通过一系列命令来 {ref}`创建仿真 <working-with-machines>`：构建、配置并连接相关的被仿真（guest）平台（称为“machines”）。

这通常借助嵌套的 {ref}`scripts` 完成，它们有助于封装该过程中的可重复元素（通常用户会在多次运行之间反复创建同一平台，甚至将执行过程完全脚本化）。

当仿真创建完成且所有必要元素（例如待执行的二进制）已加载后，即可启动仿真——在 Monitor 中使用 `start` 命令即可。

此时，你可以在 [日志窗口](../basic/logger.md) 中查看大量关于被仿真环境运行情况的信息，并可通过 Monitor（或诸如 [Wireshark](../networking/wireshark.md) 的插件）提取更多信息或操作正在运行的仿真；同时还可与被仿真设备的外部接口交互，例如 UART 或 [以太网控制器](../networking/wired.md)。

关于在 Monitor 中创建和操作 machines 的常用命令，请参阅 {ref}`working-with-machines` 章节。

关于与仿真交互的更多命令与信息，请参阅 {ref}`basic-control` 章节。

(scripts)=

.resc 脚本
-------------

Renode 脚本（.resc）可以封装项目中的可重复元素（如创建 machine、加载二进制），便于多次执行。
`.resc` 文件所用语法与 Monitor 相同。

Renode 提供了许多内置的 `.resc` 文件，例如这个 [Intel Quark C1000 脚本](https://github.com/renode/renode/blob/master/scripts/single-node/quark_c1000.resc)。

要在 Renode 中加载它，请使用带路径的 ``include`` 命令：

```
include @scripts/single-node/quark_c1000.resc
```

如果在上述命令中用 `start`（或简写 `s`）替代 `include`，仿真会在加载脚本后立即启动。

```{note}
Remember about path autocompletion using the <kbd>Tab</kbd> key after `@`, as described in the {ref}`previous section <monitor>`.
```

脚本可以继续 `include` 其他脚本，这在创建复杂的多节点场景（如 [nRF52840 BLE 演示](https://github.com/renode/renode/blob/master/scripts/multi-node/nrf52840-ble-zephyr.resc)）时非常有用。

[Renode 内置演示脚本](https://github.com/renode/renode/tree/master/scripts) 是很好的入门材料——要运行你的第一个演示，请参阅 {doc}`demo` 章节。

## 配置用户界面

可以通过用户配置文件 `config` 自定义用户界面的外观。
在类 Unix 系统中，该文件位于 `~/.config/renode`；在 Windows 中位于 `AppData\Roaming\renode`。

在 `[termsharp]` 部分，可用的设置包括：

| Name            | Description                                                                                                                                        |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| append-CR-to-LF | 此设置控制是否在每个换行（LF）后附加回车（CR）。<br>可选值为 `true` 与 `false`，默认值为 `true`。 |
| font-face       | 日志窗口与 Monitor 窗口使用的 TrueType 字体名称。<br>默认值为 `Roboto Mono`。                                              |
| font-size       | 字号（pt）。默认值为 Windows 上 12、Linux 上 10。                                                                           |
| window-width    | 日志与 Monitor 窗口的初始宽度（像素）。                                                                                          |
| window-height   | 日志与 Monitor 窗口的初始高度（像素）。                                                                                     |
