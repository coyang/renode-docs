(basic-control)=

# 基本执行控制

Renode 允许你精细控制仿真的执行。

## 启动与暂停执行

初始时，仿真处于 *暂停（paused）* 状态，即无 machine 运行且 *虚拟时间（virtual time）* 不推进。

启动仿真，执行：

```none
(machine-0) start
Starting emulation...
```

暂停仿真，输入：

```none
(machine-0) pause
Pausing emulation...
```

## 按指令逐步执行

```{note}
尽管使用 Renode 的原生单步也是可行方案，但我们推荐使用 [GDB](https://www.sourceware.org/gdb/) 进行逐步执行。
将 GDB 与 Renode 的仿真机器结合使用的细节，详见该主题的文档章节（../debugging/gdb.md）。

关于 GDB 中逐步执行的更多信息参见 [GDB 文档](https://sourceware.org/gdb/download/onlinedocs/gdb/Continuing-and-Stepping.html)。
```

当你需要详细分析二进制的执行如何影响硬件状态时，可切换到 *单步（stepping）* 执行模式：

```none
(machine-0) sysbus.cpu ExecutionMode SingleStepBlocking
```

这会在每条指令执行后暂停仿真。要执行下一条指令，输入：

```none
(machine-0) sysbus.cpu Step
```

返回到 *正常（normal）* 执行模式，输入：

```none
(machine-0) sysbus.cpu ExecutionMode Continuous
```

连接外部 GDB 可获得更高级的控制能力。

## 阻塞与非阻塞的单步模式

使用 `SingleStepBlocking` 模式时，仿真在各步之间不会推进。
在多核按指令逐步执行时，这可能导致仿真阻塞，此时更推荐 `SingleStepNonBlocking` 模式。
非阻塞模式的缺点是虚拟时间会在各步之间推进，可能引入不同步与超时相关问题。

在逐指令流程中，`Step` 命令会保留当前模式；否则使用默认值（`SingleStepBlocking`）。
可通过显式选择非阻塞模式来覆盖该行为：

```none
(machine-0) sysbus.cpu Step false
```

## 检查当前位置

Renode 允许你轻松检查应用的当前状态：

```none
(machine-0) sysbus.cpu PC
0xC01890A8
```

输出为当前正在执行的指令的十六进制地址。

如需了解当前正在执行的函数名称（假设你的二进制包含符号），输入：

```none
(machine-0) sysbus FindSymbolAt `sysbus.cpu PC` # equivalent of 0xC01890A8
uart_console_write
```

这将打印该符号名称。
