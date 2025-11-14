# Renode 中的执行跟踪

Renode 对所有被模拟组件的内部状态有完整认知，可利用这些信息在不修改二进制、且不改变仿真行为的情况下跟踪未修改程序的执行。

```{note}
某些日志功能可能显著影响仿真性能，但不会影响执行本身。
```

```{note}
以下命令假设已加载平台、CPU 节点名为 `cpu`，并已执行 `using sysbus`。
更多细节参见 [Renode 脚本语法](renode-script-syntax) 与[访问与操控外设](accessing-and-manipulating-peripherals)。
```

## 记录已执行的函数名

Renode 可记录来宾应用当前正在执行的函数名。
这要求使用 `sysbus LoadELF @path/to/elf` 来[加载应用](../basic/machines.md#loading-binaries)，或在执行二进制/HEX 文件时使用 `sysbus LoadSymbolsFrom @path/to/elf` 以加载符号。
启用函数名日志：

```none
cpu LogFunctionNames true
```

关闭函数名日志：

```none
cpu LogFunctionNames false
```

```{note}
可在命令末尾再添加一个 `true`，以从后续代码块中去除重复函数名，从而提升整体性能。
```

要根据前缀过滤函数名，可在命令末尾添加字符串形式的前缀：

```none
cpu LogFunctionNames true "uart"
```

若需使用多个前缀并记录以任一前缀开头的函数名，用空格分隔：

```none
cpu LogFunctionNames true "uart irq"
```

```{note}
Renode 将尝试去除 C++ 名称修饰；也会使用 ELF 文件中存储的符号名。
```

关于记录函数名的更多信息，参见[日志器章节](../basic/logger.md)。

## 记录外设访问

已执行的函数信息可提供整体执行概况，但通常了解额外上下文并理解应用为何选择特定路径更为有益。

为提供该上下文，Renode 可记录对外设的访问。此功能可帮助你查看程序如何使用或未使用 SoC 的特定部分。

启用该功能：

```none
sysbus LogPeripheralAccess <peripheral-name> true
```

```{note}
多数情况下，外设名称需要 `sysbus` 前缀，如 `sysbus.uart0`。
若脚本中使用了 `using sysbus`，可省略该前缀。
```

日志内容包含：

- 外设名称
- 程序计数器当前值
- 访问类型与位宽
- 访问偏移（相对于外设基地址）及该偏移映射到的寄存器名称
- 写入寄存器的值或从寄存器返回的值

也可记录系统总线上所有外设的访问：

```none
sysbus LogAllPeripheralsAccess true
```

通过将最后一个参数改为 `false` 可以关闭上述外设访问日志：

```none
sysbus LogAllPeripheralsAccess false
```

关于记录外设访问的更多信息，参见[日志器章节](../basic/logger.md)。

## 执行跟踪

在 Renode 中，无需修改代码或使用专用硬件即可查看 CPU 在任意时刻的行为。
启用执行跟踪：

```none
cpu CreateExecutionTracing "tracer_name" @path-to-file <mode>
```

此外，跟踪器可用于记录内存访问：

```none
tracer_name TrackMemoryAccesses
```

同样地，要跟踪 RISC-V 的向量配置：

```none
tracer_name TrackVectorConfiguration
```

`mode` 可取以下值：
- `PC` —— 保存所有程序计数器值。
示例：

```
0x20400000
0x20400004
0x20400008
0x2040000c
0x20401bc4
0x20401bc8
...
```
- `Opcode` —— 保存所有已执行的操作码。
示例：

```
0x0297
0x1028293
0x30529073
0x3B90106F
0x5FC00297
0x88C28293
...
```
- `PCAndOpcode` —— 同时保存程序计数器值及对应已执行的操作码。
示例：

```
0x20400000: 0x0297
0x20400004: 0x1028293
0x20400008: 0x30529073
0x2040000c: 0x3B90106F
0x20401bc4: 0x5FC00297
0x20401bc8: 0x88C28293
...
```
- `Disassembly` —— 在提供程序计数器值与对应操作码的基础上，使用内置的基于 LLVM 的反汇编器将操作码转换为可读的指令名及其参数；输出还包含该条目所属符号名称。
示例：

```
0x20400000:   00000297  auipc t0, 0           [vinit (entry)]
0x20400004:   01028293  addi t0, t0, 16       [vinit+0x4 (guessed)]
0x20400008:   30529073  csrw mtvec, t0        [vinit+0x8 (guessed)]
0x2040000c:   3b90106f  j 7096                [vinit+0xC (guessed)]
0x20401bc4:   5fc00297  auipc t0, 392192      [__start (entry)]
0x20401bc8:   88c28293  addi t0, t0, -1908    [__start+0x4 (guessed)]
...
```

`PC`、`Opcode` 与 `PCAndOpcode` 模式的输出可保存为可选压缩的二进制格式。该格式编码更快、输出文件更小。
保存为二进制文件：

```none
cpu CreateExecutionTracing "tracer_name" @path-to-file <mode> true
```

若还需压缩输出，可再添加一个 `true`：

```none
cpu CreateExecutionTracing "tracer_name" @path-to-file <mode> true true
```

可使用随 Renode 提供的脚本查看二进制文件内容。在 shell 中运行：

```sh
python3 <renode>/tools/execution_tracer/execution_tracer_reader.py inspect path-to-dump-file
```

该命令会以文本形式打印文件内容到标准输出。

关闭执行跟踪：

```none
cpu DisableExecutionTracing
```

## 已收集数据的使用

Renode 随附的某些工具可利用获取到的执行跟踪对程序的执行进行事后分析，包括：
* [覆盖率报告生成器](./coverage-report.md)，用于生成代码覆盖率报告；
* [来宾 CPU 缓存建模工具](./guest-cache-modelling.md)，用于模拟 CPU 缓存并生成使用统计。

## 执行跟踪的专项用法

除通用的程序执行跟踪外，Renode 还提供更为专项的跟踪相关能力，如：
* [统计已执行操作码](./metrics-and-profiling.md#opcode-counting)
* [生成来宾执行跟踪的交互式火焰图](./metrics-and-profiling.md#guest-application-profiling)
* [获取执行度量](../basic/metrics.md)

详见[执行度量、性能剖析与操作码计数](./metrics-and-profiling.md)章节。
