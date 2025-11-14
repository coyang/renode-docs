# 生成覆盖率报告

Renode 提供了多种执行跟踪功能，详见[执行跟踪](./execution-tracing.md#execution-tracing)章节，并允许将二进制的完整执行过程转储到单个文件。
借助正确构建的二进制及专用脚本，你可以生成代码覆盖率报告。

[该脚本](https://github.com/renode/renode/blob/master/tools/execution_tracer/execution_tracer/execution_tracer_reader.py)将 [DWARF 格式](https://dwarfstd.org/)（ELF 文件中的调试信息，通常用于向 Renode 加载软件）与 Renode 统计的每条指令的执行次数结合起来。
下文的教程将引导你在 Renode 中生成此类报告的步骤。

## 先决条件

要生成报告，需要安装 Renode 及[执行跟踪脚本](https://github.com/renode/renode/tree/master/tools/execution_tracer)。
在 Linux 上，你可按[这些说明](https://github.com/renode/renode/blob/master/README.md#using-the-linux-portable-release)下载可移植包。

以下命令假设在 Renode 仓库根目录执行；否则需自行调整路径。

若将脚本安装为 CLI 工具，可使用 [pipx](https://github.com/pypa/pipx)：

```sh
pipx install tools/execution_tracer/
```
随后可执行：
```sh
renode-retracer --help
```
查看可用命令列表。

或者，也可在 Renode 目录中直接调用脚本。
假定变量 `RENODE_PATH` 指向你的 Renode 安装或克隆的仓库。
首先，初始化虚拟环境并安装依赖：

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r ${RENODE_PATH}/tools/execution_tracer/requirements.txt
```

随后可运行：

```sh
python3 ${RENODE_PATH}/tools/execution_tracer/execution_tracer_reader.py --help
```
以查看可用命令列表。


## 为覆盖率采集构建二进制

Renode 可跟踪以任意方式构建的二进制的执行；但提取覆盖信息需要包含 DWARF 格式调试信息的二进制。
为获得最佳效果，建议在编译（以 GCC 为例）时使用 `-g` 与 `-O0`（或 `-Og`）选项。
注意：不同编译器可能需要不同选项。

`-g` 开关会向二进制加入调试信息，尤其为每条机器指令提供代码行号。
覆盖率功能依赖这些信息；若 ELF 文件缺少该信息，将会报错。
建议使用最高可用的调试级别（当前为 `-g3`）。

强烈建议使用 `-O0` 关闭所有优化。
`-Og` 会关闭大多数优化，旨在简化调试过程。

编译器的任何优化都可能导致冗余代码行不被执行；编译器也可能将同一代码行复制到程序的多个地址，或重排执行流程，从而使得难以获得准确结果。
为生成覆盖率报告（与调试相同），建议在无优化的情况下执行代码；针对已优化的二进制生成报告可能不精确甚至产生意外结果。

## 为示例程序采集覆盖率

为本教程，我们准备了由两个文件组成的示例程序。
教程展示如何在仿真的[Kendryte K210 RISC-V 平台](https://github.com/renode/renode/blob/c5cd6fe6fa33ccbfc2f1f62ff0c87252fd2e5259/platforms/cpus/kendryte_k210.repl)上为该程序收集执行度量。

```{note}
可预先下载示例的二进制与源码[链接](https://dl.antmicro.com/projects/renode/coverage-sample-riscv64.tar)。
```

程序源码如下：

::::{tab} `main.c`
```c
const int buf_size = 100;

void funB(int *buf, int b) {
    for (int i = 0; i < buf_size; i++) {
        buf[i] -= b;
    }
}

void funA(int *buf, int b);
void funC();

void buf_increment_all(int *buf) {
    for (int i = 0; i < buf_size; i++) {
        buf[i] += 1;
    }
}

int main() {
    int buf[buf_size];
    for (int i = 0; i < buf_size; i++) {
        buf[i] = i;
    }

    buf_increment_all(buf);

    for (int i = 0; i < buf_size; i += 1) {
        if (buf[i] % 3 == 0) {
            funA(buf, i);
        }
        if (buf[i] % 5 == 0) {
            funB(buf, i);
        }
    }

    int i = 11;

    if (i < 10) {
        funC();
    }

    buf_increment_all(buf);

    while (1) ; // Don't let the program run-off!

    return 0;
}
```
::::

::::{tab} `additional.c`
```c
extern const int buf_size;

int funC() {
        return 42;
}

void funA(int *buf, int b) {
        for (int i = 0; i < buf_size; i++) {
                buf[i] += b;
        }
}
```
::::

编译前，需获取 `riscv64` 工具链。
可参考操作系统发行版的包仓库，或从[源码](https://github.com/riscv-collab/riscv-gnu-toolchain)自行编译。

```{note}
提示：可使用 [Zephyr SDK](https://docs.zephyrproject.org/latest/develop/toolchains/zephyr_sdk.html#zephyr-sdk-installation) 提供的预构建工具链。
```

然后使用如下命令编译（按需调整编译器名称）：

```sh
riscv64-unknown-elf-gcc -O0 -g3 main.c additional.c --freestanding -nostdlib -Wl,-emain -o coverage-sample.elf
```

附加参数用于告知编译器这是裸机环境，不需要链接标准库；它们不影响覆盖率报告。

### 平台与执行跟踪

要跟踪上一节二进制的执行，可直接使用[预制的 RESC 脚本](https://github.com/renode/renode/blob/b509e7c85265e6d203dc632bcd29319ac758308a/scripts/complex/coverage/kendryte_k210_coverage.resc)。

```{note}
该脚本运行的是为 Kendryte K210 平台预构建的二进制，但跟踪机制本身（`CreateExecutionTracing`）是通用的，适用于所有平台。
```

该脚本在功能上与如下内容类似：
```none
$bin=$CWD/coverage-sample.elf
include @scripts/single-node/kendryte_k210.resc
cpu2 IsHalted true
cpu1 SP 0x1000

cpu1 CreateExecutionTracing "trace" $CWD/trace.bin.gz PC isBinary=True compress=True
```

我们专注于单核并停用另一核；同时为简化软件，手动设置栈指针。

在 Renode 中加载脚本：

```none
include @scripts/complex/coverage/kendryte_k210_coverage.resc

emulation RunFor "0.003" # 运行 300000 条指令（默认性能为 100MIPS）
quit
```

上述命令会采集来宾时间 0.003 秒的跟踪。
执行结束后，使用 `quit` 关闭 Renode；跟踪会以二进制格式保存为 `trace.bin.gz` 文件，并进行压缩以减小大小。

`CreateExecutionTracing` 命令用于初始化执行跟踪。
其配置细节见[执行跟踪](../execution-tracing/execution-tracing.md#execution-tracing)章节。
生成覆盖率报告的脚本至少需要跟踪文件中包含 PC（已执行指令的地址）。

```{note}
跟踪更多类型的数据会增大输出文件体积。
同时建议按上述示例将第 4、5 个参数设为 `True` 以使用二进制格式与压缩。
```

### 生成报告

此时可运行生成报告的脚本：

```sh
renode-retracer coverage trace.bin.gz \
  --binary coverage-sample.elf \
  --sources main.c additional.c \
  --output coverage.zip \
  --export-for-coverview
```

```{note}
若未通过 `--sources` 提供源码，脚本将尝试基于从二进制提取的 DWARF 数据自动发现源码位置。

若源码路径自构建时发生变化（或二进制在另一台机器上构建），可能需要进行路径替换。

可使用 `--sub-source-path` 参数，按 `old_path:new_path` 为需替换的路径对提供值；该参数可多次提供。
```

在命令行添加 `--export-for-coverview` 后，工具会打包出一个可供 [Coverview](#coverview-integration)（覆盖率仪表盘工具）直接处理的归档。
对于 `main.c`，输出类似如下图所示。

![Coverage in Coverview](img/coverview-simple-app.png)

也可使用与 [LCOV](#report-formats) 兼容的（`.info`）格式。虽然对人不够友好，但更便于脚本与工具自动处理。

## 报告格式

脚本通常以与 [LCOV](https://github.com/linux-test-project/lcov) 兼容的（`.info`）格式输出数据。
该格式在 `geninfo` 的手册页（`man geninfo`）中有描述。
`renode-retracer` 支持生成行覆盖信息（`DA`）。
该格式之后可与多种第三方工具（如 `genhtml`）配合显示覆盖数据。

使用 `--export-for-coverview` 开关时，数据会被打包为归档，以便由 [Coverview](#coverview-integration) 处理。

`renode-retracer` 也支持便于结果解读的传统文本报告格式，示例见[最后一节](#legacy-report-mode)。

## Coverview 集成

执行跟踪器可将数据导出为 Coverview 可直接加载的格式。
为此使用 `--export-for-coverview` 开关，并记得通过 `--output filename.zip` 指定输出文件名。

[Coverview](https://github.com/antmicro/coverview) 是生成覆盖率仪表盘的工具。
该工具完全在客户端侧运行；你可以通过 `npm` 在本地构建，或访问[部署在 GitHub Pages 上的页面](https://antmicro.github.io/coverview/index.html)。
你可以上传本章场景获得的归档，并分析行覆盖情况；服务器不存储任何上传数据。

随后即可在仪表盘中加载归档，并按文件逐一浏览。

## 采集 Zephyr 的覆盖率

本示例使用脚本为运行在仿真的 [Nucleo H753ZI](https://docs.zephyrproject.org/latest/boards/st/nucleo_h753zi/doc/index.html) 上的 Zephyr 应用采集覆盖率。
跟随步骤以准备测试场景并查看测试覆盖了多少代码。

首先，按[官方指南](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)下载 Zephyr 并完成环境配置。

在完成 `Getting Started` 章节的步骤后，构建一个 shell 示例只需一条命令：

```sh
west build -b nucleo_h753zi zephyr/samples/subsys/shell/shell_module/ -- -DCONFIG_NO_OPTIMIZATIONS=y
```

注意我们完全禁用了优化，以提升采集到的覆盖信息质量。
或者可以仅启用调试优化（`-DCONFIG_DEBUG_OPTIMIZATIONS=y`）。
运行 `west` 后，可在 `build/zephyr/` 目录找到编译好的 `zephyr.elf` 文件——即我们希望获取覆盖信息的 shell 应用。

下方是一个确定性的 Robot 测试文件，用于测试该场景的覆盖率：

```robotframework
*** Test Cases ***
Should Report Shell Coverage
    Execute Command           include @platforms/boards/nucleo_h753zi.repl
    Execute Command           sysbus LoadELF $CWD/build/zephyr/zephyr.elf
    Execute Command           cpu CreateExecutionTracing "trace" @${CURDIR}/trace.bin.gz PC True True
    Create Terminal Tester    sysbus.usart3  defaultPauseEmulation=True

    Wait For Prompt On Uart   uart:~$
    Write Line To Uart        demo board
    Wait For Line On Uart     nucleo_h753zi
    Wait For Prompt On Uart   uart:~$
```

在该示例中，我们等待提示符以表明 shell 已就绪；随后查询 shell 模块的板卡名称，并在命令结束后再次等待提示符。
一旦在 UART 上收到响应，仿真即停止，并将执行跟踪转储到文件。

运行测试：执行 `renode-test path/to/test.robot`。

跟踪会保存到与 Robot 测试文件同一目录下的 `trace.bin.gz`。

生成覆盖率报告：

```sh
renode-retracer coverage trace.bin.gz \
  --binary build/zephyr/zephyr.elf \
  --output coverage.zip \
  --export-for-coverview
```

此处未提供源码；脚本会自动发现并加载它们（前提是在当前机器上仍然存在且与构建发生在同一机器）。否则需使用 `--sub-source-path` 调整路径。

生成覆盖数据可能需要一定时间，取决于应用代码库大小与程序执行时长（跟踪大小）。

随后即可将归档加载到 [Coverview](#coverview-integration) 并进行交互式浏览。
对于负责打印板卡名称的代码（`samples/subsys/shell/shell_module/src/main.c`），效果可能如下：

![image](img/coverview-main-screen.png)

## 传统报告模式

也可以使用简单的文本模式调查覆盖率；为此传入 `--legacy` 开关。
例如，要获取上述[示例应用](#gathering-coverage-for-a-sample-program)中 `main.c` 的覆盖数据，可执行：

```sh
renode-retracer coverage trace.bin.gz \
  --binary coverage-sample.elf \
  --sources main.c \
  --legacy
```

输出将以如下所示的内容开始；冒号前的数字表示每一行的执行次数。

```c
     0:   const int buf_size = 100;
     0:
    28:   void funB(int *buf, int b) {
  2828:       for (int i = 0; i < buf_size; i++) {
  2800:           buf[i] -= b;
     0:       }
    28:   }
     0:
     0:   void funA(int *buf, int b);
     0:   void funC();
     0:
     2:   void buf_increment_all(int *buf) {
   202:       for (int i = 0; i < buf_size; i++) {
   200:           buf[i] += 1;
     0:       }
     2:   }
...
```
