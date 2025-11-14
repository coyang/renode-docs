# 与 HDL 仿真器协同仿真（Co-simulating with an HDL simulator）

Renode 提供两种 HDL 协同仿真集成方式，允许你将 HDL 外设与中断及外部接口（如 UART Rx/Tx 线）连接：

* 基于 DPI 的 SystemVerilog 方法（适用于支持 DPI 的仿真器，如 Verilator、Questa、VCS）；
* 自定义的仅适用于 [Verilator](https://www.veripool.org/verilator/) 的 C++ 方法。

## 添加协同仿真模块

Renode 端的集成层为名为 CoSimulationPlugin 的插件，由一组 [C# 类](https://github.com/renode/renode/tree/master/src/Plugins/CoSimulationPlugin) 构成，负责发起通信。

通常，`CoSimulatedPeripheral` 类的一个实例对应一个 HDL 模型。
要在平台中添加协同仿真模块，可在你的 [REPL 文件](https://renode.readthedocs.io/en/latest/basic/describing_platforms.html#describing-platforms) 中使用以下片段：

```none
block: CoSimulated.CoSimulatedPeripheral @ sysbus <0x20000000, +0x100000>
```

## 基于 DPI 的集成方法

在该方法下，Renode 与 HDL 仿真器之间的消息通过 TCP 套接字传输，使用许多仿真器（包括 Verilator、VCS、Questa）支持的标准 DPI 接口。

由于 DPI 层依赖 TCP 套接字连接，需要为外设指定 `address` 参数：

```none
block: CoSimulated.CoSimulatedPeripheral @ sysbus <0x20000000, +0x100000>
    address: "127.0.0.1"
```

HDL 端使用 [SystemVerilog 接口](https://github.com/renode/renode/tree/master/src/Plugins/CoSimulationPlugin/IntegrationLibrary/hdl)，以所仿真总线的特定信号直接连接到你的 HDL 仿真。

进行协同仿真时，可通过 `SimulationPath` 属性提供外部仿真器位置，使 Renode 自动启动它。
此时可通过 `SimulationContext` 属性传递自定义命令行参数，例如对 Verilator：

```none
block: CoSimulated.CoSimulatedPeripheral @ sysbus <0x20000000, +0x100000>
    address: "127.0.0.1"
    SimulationPath: build/verilated
    SimulationContext: "--custom_features_enabled +RENODE_RECEIVER_PORT={0} +RENODE_SENDER_PORT={1} +RENODE_ADDRESS={2}"
```

否则，需在连接前先运行 HDL 仿真器。

### 支持的总线

* AHB
* APB3
* AXI4
* AXI4-Lite

### 示例

你可在 [renode-dpi-examples 仓库](https://github.com/antmicro/renode-dpi-examples)中找到各支持总线的示例及其构建说明。
所有示例均已在 [Verilator](https://www.veripool.org/verilator/) 与 [Questa](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/questa-edition.html) 上验证。

## 自定义直接集成方法（仅适用于 Verilator）

在使用 Verilator 时，你也可以将 HDL 仿真编译为动态库，并在运行时与 Renode 进行链接，而非使用 TCP 套接字。
Renode 可自行启动或链接该仿真。

```{note}
作为动态库连接的外设不应指定 `address` 参数。
```

要将 HDL 仿真与 Renode 对接，需要使用 [C++ 接口](https://github.com/renode/renode/tree/master/src/Plugins/CoSimulationPlugin/IntegrationLibrary/src)连接 HDL 设计中的各类信号。

### 支持的总线

* APB3
* AXI4
* AXI4-Lite
* Wishbone
* CFU Custom Function Unit interface

### 示例

在 [renode-verilator-integration 仓库](https://github.com/antmicro/renode-verilator-integration)中可找到诸多已 verilate 的外设模型示例，如 [CFU](https://github.com/antmicro/renode-verilator-integration/tree/master/samples/cfu_basic)、[UART](https://github.com/antmicro/renode-verilator-integration/tree/master/samples/uartlite)、[RAM](https://github.com/antmicro/renode-verilator-integration/tree/master/samples/ram)，甚至 [CPU](https://github.com/antmicro/renode-verilator-integration/tree/master/samples/cpu_ibex)。
关于从仓库构建模型或构建你自己的模型的详细说明，参见 {doc}`../tutorials/co-simulating-custom-hdl`。

## 连接已 verilate 的模型

在使用 Verilator 时，HDL 模型会先被翻译为 C++（即“verilate”），随后编译。

Renode 内置若干 `.resc` 脚本，使用以此方式预编译的 HDL 模型（我们也会称其为 “verilated” 以说明其来源），如 [verilated UART 模型](https://github.com/renode/renode/blob/master/scripts/single-node/riscv_verilated_liteuart.resc) 或 [verilated Ibex](https://github.com/renode/renode/blob/master/scripts/single-node/verilated_ibex.resc)。

用于加载 verilated 模型库的 Monitor 命令依赖于主机 OS。
在 Linux 上，要将预编译的 FastVDMA HDL 模型添加到名为 `dma` 的外设，运行：

```none
dma SimulationFilePathLinux @https://dl.antmicro.com/projects/renode/zynq-fastvdma_libVfastvdma-Linux-x86_64-1246779523.so-s_2057616-93e755f7d67bc4d5ca33cce6c88bbe8ea8b3bd31
```

如需为不同 OS 提供不同载荷，可在同一脚本中使用 `SimulationFilePathLinux`、`SimulationFilePathMacOS` 与 `SimulationFilePathWindows`，从而实现多平台脚本。
Renode 会选择与主机 OS 匹配的那一个。

若仅针对单一操作系统，可直接使用 `SimulationFilePath`，Renode 将其视为与你当前 OS 匹配的模型。

按约定，我们提供两类预编译模型：
* 前缀为 `V` 的模型使用基于套接字的集成；
* 前缀为 `libV` 的模型通过库调用与 Renode 通信。

大多数内置脚本使用前缀为 `libV` 的二进制。
