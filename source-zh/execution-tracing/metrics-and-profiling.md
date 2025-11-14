# 执行度量、性能剖析与操作码计数

Renode 允许根据需求定制执行跟踪功能，以实现执行度量、性能剖析与操作码计数。

## 执行度量

Renode 可采集并以图表形式展示度量数据。
开箱即用的度量包括：

* 已执行指令数
* 异常
* 内存访问
* 外设访问

更多信息与演示，参见[度量分析器章节](../basic/metrics.md)。

## 来宾应用剖析

在 Renode 中，你可以以交互式火焰图展示来宾应用的执行跟踪。
这有助于可视化应用流程、分析各函数的相对耗时、并发现已实现功能或其性能中的潜在问题。

```{note}
该功能适用于 RISC-V、Cortex-A、Cortex-R 与 Cortex-M CPU。
```

启用来宾剖析：

```none
cpu EnableProfiler <output-format> @path-to-output-file [<flush-instantly>]
```

Renode 支持两种输出格式：

* `CollapsedStack` —— 文本的折叠栈格式，可使用 [speedscope](https://www.speedscope.app/) 交互查看
* `Perfetto` —— 二进制格式，可使用 [Perfetto](https://ui.perfetto.dev/) 查看

也可使用 `cpu EnableProfilerCollapsedStack` 与 `cpu EnableProfilerPerfetto` 达到同样效果。

默认情况下，Renode 会对文件写入进行缓冲以提升性能；若希望立即写入文件，可将可选参数 `<flush-instantly>` 设为 `true`。
如果不希望即时写入但想手动控制刷新时机，可使用以下命令手动刷新缓冲：

```none
cpu FlushProfiler
```

你可以在 [System Designer](https://designer.antmicro.com/) 平台查看来自 Zephyr 示例生成的跟踪——查看 [RISC-V](https://designer.antmicro.com/hardware/devices/hifive1) 与 [Cortex-M](https://designer.antmicro.com/hardware/devices/stm32f103_mini) 的示例。

## 操作码计数

Renode 可统计特定指令被执行的次数。
这在确认某些特殊指令（如向量指令）是否在程序中被执行时非常有用。

启用操作码计数：

```none
cpu EnableOpcodesCounting true
```

随后需要安装希望跟踪的操作码模式（pattern）。

操作码模式由以下字符构成：

* `1` 匹配置位
* `0` 匹配清零位
* 其他任意字符匹配任意值

该模式类似匹配操作码位的正则。
例如，可使用 [scripts/single-node/versatile.resc](https://github.com/renode/renode/blob/master/scripts/single-node/versatile.resc) 演示来检测 ARM 的分支与带链接的分支指令。
加载该演示：

```none
include @scripts/single-node/versatile.resc
```

安装计数模式的示例命令如下；你也可以搜索任意你需要的模式：

```none
cpu InstallOpcodeCounterPattern "bl" "****1011************************"
cpu InstallOpcodeCounterPattern "b"  "****1010************************"
```

将计数器的值打印到 Monitor 窗口：

```none
cpu GetAllOpcodesCounters
```

第一个参数为计数器名称，第二个为模式。
运行演示后，你可以看到：

```none
----------------
|Opcode|Count  |
----------------
|bl    |376816 |
|b     |9587263|
----------------
```

也可获取指定计数器的值：

```none
cpu GetOpcodeCounter "<counter-name>"
```

### 安装 RISC-V 操作码模式

Renode 为 RISC-V 提供了预定义函数以便安装模式。
要安装 RISC-V 专用操作码模式，使用以下函数：

* `cpu EnableRiscvOpcodesCounting` —— 安装通用指令的模式
* `cpu EnableCustomOpcodesCounting` —— 安装自定义 RISC-V 指令的模式
* `cpu EnableVectorOpcodesCounting` —— 安装 RISC-V 向量指令的模式

这些模式来自 RISC-V 操作码定义[文件](https://github.com/renode/renode-infrastructure/tree/master/src/Emulator/Cores/RiscV/opcodes)。
你可以为 RISC-V 编写包含自定义指令的类似文件，并通过以下命令加载模式：

```none
cpu EnableRiscvOpcodesCounting @path-to-file
```
