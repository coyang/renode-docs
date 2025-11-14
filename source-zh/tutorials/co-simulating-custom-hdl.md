# 与自定义 Verilated 模型进行协同仿真

在 Renode 中使用 Verilator 创建 HDL 模型并进行协同仿真是进阶主题；开始前请先阅读 {doc}`../advanced/co-simulating-with-an-hdl-simulator` 章节。
若希望参考示例的 Verilated 模型以构建你自己的模型，请访问 [Antmicro 的 GitHub](https://github.com/antmicro/renode-verilator-integration)。

```{note}
本教程可在 Linux 与 Windows 操作系统上运行。
```

## 创建 Verilated 外设

要构建你自己的 Verilated 外设，需要在模型的主 `cpp` 文件中包含适用于所连接总线的 C++ 头文件。

同时需指定希望与 Renode 集成的外部接口类型，例如 UART 的 rx/tx 信号。

```cpp
// uart.h 与 axilite.h 可在 Renode 的 CoSimulationPlugin 中找到
#include "src/peripherals/uart.h"
#include "src/buses/axilite.h"
```

接着需要定义一个函数调用模型的 eval 函数，并将其作为回调提供给集成库结构，同时传入总线与外设信号。

```cpp
void eval() {
   top->eval();
   #if VM_TRACE
   main_time++;
   tfp->dump(main_time);
   tfp->flush(); // 可选
   #endif
}

void Init() {
AxiLite* bus = new AxiLite();

//==========================================
// 初始化总线信号
//==========================================
bus->clk = &top->clk;
bus->rst = &top->rst;
bus->awaddr = (unsigned long *)&top->awaddr;
bus->awvalid = &top->awvalid;
bus->awready = &top->awready;
bus->wdata = (unsigned long *)&top->wdata;
bus->wstrb = &top->wstrb;
bus->wvalid = &top->wvalid;
bus->wready = &top->wready;
bus->bresp = &top->bresp;
bus->bvalid = &top->bvalid;
bus->bready = &top->bready;
bus->araddr = (unsigned long *)&top->araddr;
bus->arvalid = &top->arvalid;
bus->arready = &top->arready;
bus->rdata = (unsigned long *)&top->rdata;
bus->rresp = &top->rresp;
bus->rvalid = &top->rvalid;
bus->rready = &top->rready;

//==========================================
// 初始化 eval 函数
//==========================================
bus->evaluateModel = &eval;

//==========================================
// 初始化外设
//==========================================
uart = new UART(bus, &top->txd, &top->rxd,
   prescaler);
}
```

最后一步，在 `main` 函数中需调用 `simulate` 并传入两个端口号，Renode 会在这些端口上等待通信。

当 Renode 启动 Verilated 外设时，这两个端口号会作为命令行参数传入。

```cpp
Init();
uart->simulate(atoi(argv[1]), atoi(argv[2]));
```

(building-verilated-peripheral)=

## 构建 Verilated 外设

先决条件包括：

* 本地克隆的 [renode-verilator-integration 仓库](https://github.com/antmicro/renode-verilator-integration)，
* 本地克隆的 [Renode 仓库](https://github.com/renode/renode)，其中包含 [IntegrationLibrary](https://github.com/renode/renode/tree/master/src/Plugins/CoSimulationPlugin/IntegrationLibrary)，
* Verilator >= v4.024。

分别使用 `$RVI_PATH`、`$RENODE_PATH` 与 `$VERILATOR_PATH` 指代上述三个路径。
若 Verilator 已正确安装（`PATH` 中可找到可执行文件，且可按 [CMake 的 find_package 搜索流程](https://cmake.org/cmake/help/latest/command/find_package.html#search-procedure)找到 `verilator-config.cmake`），则无需显式提供其路径。

包含 Verilog 与 C/C++ 源文件的目录路径记为 `$SRC_PATH`。
建议将该目录直接放置在 `renode-verilator-integration` 仓库根目录，以确保指向通用 CMake 逻辑的 [configure-and-verilate.cmake](https://github.com/antmicro/renode-verilator-integration/blob/master/cmake/configure-and-verilate.cmake) 的默认路径正确。

```{note}
若希望直接运行 Shell 命令，无需修改，请在执行前设置所有 ``*_PATH`` 变量。
```

### 准备外设目录

首先将所有 Verilog 与 C/C++ 源文件放入 `$SRC_PATH`。
然后将 `$RVI_PATH/cmake/CMakeLists.txt.template` 复制为 `CMakeLists.txt` 至 `$SRC_PATH`：

```sh
# 在包含外设源文件的目录执行
mkdir "$SRC_PATH"
cp *.v *.c *.cpp "$SRC_PATH"
cp "$RVI_PATH/cmake/CMakeLists.txt.template" "$SRC_PATH/CMakeLists.txt"
```

项目的 `$SRC_PATH/CMakeLists.txt` 需要做少量调整以适配特定外设（仅前两项必需）：

* 将 `<PROJECT_NAME>` 替换为选定名称，
* 将 `<MODULE_FILES>` 与 `<C_SRC_FILES>` 替换为相对于 ``$SRC_PATH`` 的外设文件路径，
* 如需在构建的某阶段始终使用特定参数，去掉注释 `#` 并将 `<ARGS>` 替换为实际参数，以设置 `COMP_ARGS`、`LINK_ARGS` 与 `VERI_ARGS`，
* 若外设源目录不直接位于 `<RVI_PATH>` 下，需在 `include` 命令中调整 `configure-and-verilate.cmake` 的路径。

```{note}
在替换 ``<*_FILES>`` 与 ``<ARGS>`` 占位符时，用空格分隔多个文件或参数。
```

(build-commands)=

### 构建命令

准备好 CMake 源目录后，即可构建 Verilated 外设。
使用 CMake 时，建议将构建文件置于单独的构建目录：

```sh
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DUSER_RENODE_DIR="$RENODE_PATH" ${VERILATOR_PATH:+"-DUSER_VERILATOR_DIR=$VERILATOR_PATH"} "$SRC_PATH"
make
```

若构建成功，`libVtop` 即为构建好的 Verilated 外设。

```{note}
可使用环境变量 `RENODE_ROOT` 与 `VERILATOR_ROOT` 替代 CMake 的 `USER_RENODE_DIR` 与 `USER_VERILATOR_DIR`（分别对应）。若同时指定了环境变量与 CMake 变量，CMake 变量优先。
```

```{note}
使用 `make -j $(nproc)`（在 macOS 上为 `make -j $(sysctl -n hw.logicalcpu)`）以并行任务数等于 CPU 核心数来提升构建速度。
```

### Linux 特定信息

在 Linux 上，建议使用 OpenLibm 以便在旧版 GNU libc 上运行 Verilated 外设。
原因是 GNU libm（GNU libc 的一部分）中的若干常用数学函数近期发生了更新；若外设链接到了这些函数，则运行时需要更新后的函数。

在 `cmake` 命令中附加 `-DLIBOPENLIBM=$RVI_PATH/lib/libopenlibm-Linux-x86_64.a` 以使用 Renode 目前也在使用的 OpenLibm 库。

### Windows 特定信息

在 Windows 上，上述步骤经过少量修改已在 [Cygwin](https://www.cygwin.com/) 与 [MSYS2](https://www.msys2.org/) 环境中验证可成功构建外设。
MSYS2 提供了支持良好的 [mingw-w64-verilator](https://packages.msys2.org/base/mingw-w64-verilator) 包，因此无需自行构建 Verilator。

```{note}
在 Windows 上更需要使用绝对路径，可为 Cygwin/MSYS2 的绝对路径（如 `/home/<...>`）。同时支持 Windows 与 Unix 风格路径。
```

在 Windows 的 Cygwin/MSYS2 与 MinGW 环境下，需为[构建命令](build-commands)中的 CMake 命令添加以下参数：

* `-G "MinGW Makefiles"` —— 为 `MinGW make` 生成 `Makefile`，
* `-DCMAKE_SH=CMAKE_SH-NOTFOUND` —— 让 CMake 在 `PATH` 中存在 `sh.exe` 时仍能在 Windows 上工作。

此外，在最常见的工具链配置中，即便同时存在 `make` 与 `mingw32-make`，也应使用 `mingw32-make`。

因此，在 Windows 上可使用如下命令构建 Verilated 外设：

```sh
cmake -G "MinGW Makefiles" -DCMAKE_SH=CMAKE_SH-NOTFOUND -DCMAKE_BUILD_TYPE=Release -DUSER_RENODE_DIR="$RENODE_PATH" ${VERILATOR_PATH:+"-DUSER_VERILATOR_DIR=$VERILATOR_PATH"} "$SRC_PATH"
mingw32-make
```

## 运行 Verilated 外设

构建出 Verilated 可执行体后，就该将其附加到[Renode 机器](working-with-machines)中以作为外设使用。

首先需要在用于配置机器的 [Renode 平台描述文件（.repl）](../basic/describing_platforms.md)中添加专用外设。
例如，对名为 `myCoSimulatedPeripheral` 的协同仿真 UART 外设，在 `.repl` 文件中加入：

```none
myCoSimulatedPeripheral: CoSimulated.CoSimulatedUART @ sysbus <0x70000000, +0x100>
   frequency: 100000000
```

```{note}
除 UART 外的协同仿真外设应使用 ``CoSimulated.CoSimulatedPeripheral`` 类型，而非 ``CoSimulated.CoSimulatedUART``。
```

```{note}
上述示例使用基于库调用的集成通信。若使用套接字集成，请在 REPL 文件中添加 ``address`` 参数并改用 `Vtop` 二进制。
```

在 Renode 中，可直接在[Monitor](monitor)中或通过[Renode 脚本（.resc）](scripts)加载上述平台描述；随后需要附加 Verilated 可执行体。
假设 `libVtop` 位于 Renode 根目录，可通过以下命令附加：

```none
(machine-0) myCoSimulatedPeripheral SimulationFilePath @libVtop
```

也可用绝对路径或相对于 Renode 根目录的相对路径替代 `libVtop`。

```{note}
路径必须以 `@` 开头，或用双引号 `"` 包裹。
```

## 使用 Renode Verilator 示例外设

要构建并使用 [renode-verilator-integration 仓库](https://github.com/antmicro/renode-verilator-integration)中的某个 Verilated 外设模型，只需用其中一个示例替换你的自定义 HDL，并[按照上述步骤](building-verilated-peripheral)操作。

```{note}
可跳过“准备外设目录”步骤，因为这些目录已备好。
```

## 仿真性能

你可以从两方面控制 Verilated 外设的性能：其相对于主 CPU 的虚拟时间性能，以及执行的实时性能。

如上例所示，需要为每个外设定义时钟频率；`frequency` 参数以 `Hz` 为单位。

该值用于驱动 Verilated 设计的时钟信号，并在虚拟时间域中定义。这意味着 CPU 每执行一条指令（由 `PerformanceInMips` 指定），都会在设计中产生固定数量的时钟 tick。详见[时间框架章节](../advanced/time_framework.md)。

由于在 CPU 每条指令后触发时钟信号并不实际，可对这些事件进行缓冲，并在达到一定阈值时统一发送。可通过可选的构造参数 `limitBuffer` 配置：

```none
myCoSimulatedPeripheral: CoSimulated.CoSimulatedUART @ sysbus <0x70000000, +0x100>
   frequency: 100000000
   limitBuffer: 10000
```

`limitBuffer` 的默认值为 1000000，即 Renode 在累计 100 万个 tick 前不会触发时钟信号。

## Verilator 跟踪

可在对应模型的 `CMakeList.txt` 中设置 `--trace` 或 `--trace-fst` Verilator 选项来启用信号跟踪转储。

按以下指引确保正确初始化并使用 Verilated dump 对象。

首先包含下列定义；它们启用跟踪，并允许通过上述 Verilator 选项在 `fst` 与 `vcd` 文件类型间切换：

```cpp
#if VM_TRACE_VCD
# include <verilated_vcd_c.h>
# define VERILATED_DUMP VerilatedVcdC
# define DEF_TRACE_FILEPATH "simx.vcd"
#elif VM_TRACE_FST
# include <verilated_fst_c.h>
# define VERILATED_DUMP VerilatedFstC
# define DEF_TRACE_FILEPATH "simx.fst"
#endif
```

接着声明 Verilated dump 对象，并在每次模型评估时收集信号数据：

```cpp
#if VM_TRACE
   VERILATED_DUMP *tfp;
#endif
vluint64_t main_time = 0;

void eval() {
top->eval();
#if VM_TRACE
   main_time++;
   tfp->dump(main_time);
   tfp->flush();
#endif
}
```

最后初始化 Verilated dump 并运行跟踪。
若希望从基于套接字的协同仿真中获取 Verilated dump，请将以下部分置于 `main()` 函数中；否则置于 `Init()` 中：

```cpp
#if VM_TRACE
   Verilated::traceEverOn(true);
   tfp = new VERILATED_DUMP;
   top->trace(tfp, 99);
   tfp->open(DEF_TRACE_FILEPATH);
#endif
```

最终跟踪将根据所选选项写入 `vcd` 或 `fst` 文件，可使用 [GTKWave viewer](http://gtkwave.sourceforge.net/) 查看。

![gtkwave-trace](img/gtkwave-trace.png)

## 使用 Verilated UART 的 Core‑v‑mcu “Hello World” 示例

### 准备二进制

SDK 的设置说明见 [pulp-builder 仓库](https://github.com/pulp-platform/pulp-builder/tree/arnold)。配置完成后，将环境变量 `PULPRT_HOME` 设为指向 `pulp-rules` 目录的路径。

还需要编辑 SDK 源码。为向 `txd` UART 寄存器写入一个字符，在 [io.c 文件](https://github.com/pulp-platform/pulp-rt/blob/eaf528a1926b9e12f94e4aa66e3f5768263db678/libs/io/io.c) 的 `__rt_putc_uart` 函数中添加：

```cpp
*((volatile uint32_t*)(0x50000004)) = c;
```

“Hello World” 源码见 [pulp-rt-examples](https://github.com/pulp-platform/pulp-rt-examples/tree/master/hello)。编译：

```sh
make all io=uart
```

生成的二进制位于 `pulp-rt-examples/hello/build/arnold/test` 目录。

### 在 Renode 仿真中运行

要在 core‑v‑mcu 的 hello world 示例中启用 Verilated UART 外设，需要在 [core-v-mcu.repl](https://github.com/renode/renode/blob/master/platforms/cpus/core-v-mcu.repl) 中注册 `CoSimulatedUART`，例如：

```none
verilated_uart: CoSimulated.CoSimulatedUART @ sysbus <0x50000000, +0x100>
   frequency: 100000000
```

然后在 Renode Monitor 中提供二进制并加载平台：

```none
(monitor) using sysbus
(monitor) mach create
(machine-0) machine LoadPlatformDescription @platforms/cpus/core-v-mcu.repl
```

将二进制附加到仿真：

```none
(machine-0) sysbus LoadELF @path_to_your_binary
```

使用你的 Verilated UART 模型：

```none
(machine-0) verilated_uart SimulationFilePath @path_to_verilated_uart_model
```

或使用我们提供的预构建版本：

```none
(machine-0) $uart?=@https://dl.antmicro.com/projects/renode/verilator--uartlite_trace_off-s_252704-c703fe4dec057a9cbc391a0a750fe9f5777d8a74
(machine-0) verilated_uart SimulationFilePath $uart
```

启用 UART 分析器窗口并启动仿真：

```none
(machine-0) showAnalyzer verilated_uart
(machine-0) s
```
