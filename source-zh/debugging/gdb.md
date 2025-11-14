# 使用 GDB 调试（Debugging with GDB）

Renode 允许使用 [GDB](https://www.gnu.org/software/gdb/) 调试运行在仿真机器上的应用程序。

Renode 使用 GDB 远程协议，支持常见的 GDB 功能，如断点（breakpoints）、观察点（watchpoints）、单步（stepping）、内存访问等。

与在真实硬件上调试最重要的不同在于：当仿真 CPU 被暂停时，虚拟时间不会推进。
这使得调试过程对仿真机器更加透明。

## 连接到 GDB

在端口 3333 上启动 GDB 服务器，运行：

```none
(machine-0) machine StartGdbServer 3333
```

随后可从相应工具链启动 GDB 并连接到远程目标：

```
$ arm-none-eabi-gdb /path/to/application.elf
(gdb) target remote :3333
```


:::{note}
如果存在不同架构的多颗 CPU，则行为可能有所不同。
在复杂的多核平台上启动 GDB 服务器的细节，参见 [复杂场景](#complex-scenarios)。
:::

## 启动仿真

当 GDB 连接到 Renode 后，需要启动仿真。
仅在 GDB 中执行 continue 并不足以启动时间推进，因为这可能破坏更复杂的多节点场景。

启动整个环境有三种方式。

可以在 Renode 的 Monitor 中手动启动仿真，输入：

```none
(machine-0) start
```

随后在 GDB 中运行：

```
(gdb) continue
```

或者，使用 GDB 的 `monitor` 命令向 Renode 的 Monitor 传递命令：

```
(gdb) monitor start
(gdb) continue
```

第三种方式适用于最简单的场景：在 GDB 连接后由 Renode 自动启动整个仿真。
这需要为 `StartGdbServer` 提供额外参数 `autostartEmulation`：

```none
(machine-0) machine StartGdbServer 3333 true
```

(complex-scenarios)=
## 复杂场景（Complex scenarios）

默认情况下，`StartGdbServer` 命令会尝试将 machine 的所有 CPU 添加到新创建的服务器，仅当它们属于相同架构时。
否则需要通过 `cpuCluster="cluster-name"` 指定集群，或通过 `cpu=cpuName` 指定具体 CPU：

```none
(machine-0) machine StartGdbServer 3333 true cpuCluster="cortex-r5f"
```

若提供了无效集群，将打印可用集群列表以供选择。

如果确信调试器可以处理异构 CPU，可使用 `cpuCluster="all"` 将所有可用核心附加到同一个 stub。
也可以逐个添加集群/CPU：

```none
(machine-0) machine StartGdbServer 3333 true cpuCluster="cortex-r5f"
(machine-0) machine StartGdbServer 3333 true cpu=sysbus.apu0
(machine-0) machine StartGdbServer 3333 true cpu=sysbus.apu2
```

这将使得运行在端口 3333 的 GDB 服务器附加 `cortex-r5f` 集群中的 CPU，以及名为 `apu0` 与 `apu2` 的 CPU。

也可以将特定 CPU 添加到现有服务器，或以该 CPU 创建新服务器。
这允许创建更复杂的设置，使多个 GDB 实例分别与不同 CPU 进行调试会话。

要在端口 3333 上以单个 CPU 启动 GDB 服务器，还需两个参数——前述的 `autostartEmulation` 与 `cpu`：

```none
(machine-0) machine StartGdbServer 3333 true sysbus.cpu1
```

向该服务器添加第二个 CPU，运行：

```none
(machine-0) machine StartGdbServer 3333 true sysbus.cpu2
```

在端口 3334 上以另一个 CPU 启动新 GDB 服务器，运行：

```none
(machine-0) machine StartGdbServer 3334 true sysbus.cpu3
```

上述命令将提供由两个 GDB 服务器组成的设置——端口 3333 的服务器含两颗 CPU，端口 3334 的服务器含一颗 CPU。

此外，`StartGdbServer` 命令会禁止将同一 CPU 添加到多个 GDB 服务器。

如果通过提供 `autostartEmulation` 与 `cpu` 参数将某 CPU 添加到了 GDB 服务器，则无法在该 machine 上运行该命令的通用版本。
