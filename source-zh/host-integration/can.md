# CAN 集成（CAN integration）

```{note}
该功能仅在 Linux 上可用。
```

Renode 可通过内部 SocketCAN 桥接连接主机上的虚拟 CAN 接口。
该集成依赖 [SocketCAN](https://www.kernel.org/doc/html/latest/networking/can.html) 在主机与内部 CAN 网络之间进行通信。

采用标准化通信方式使 Renode 能传输 Classical 与 FD CAN 帧。XL CAN 帧由桥接处理，但不会转发至内部网络，因为 Renode 尚不支持该帧类型。

想要查看 CAN 主机集成的实际效果，可尝试 [SocketCAN 桥接演示](https://github.com/renode/renode/tree/master/scripts/complex/socketcan_bridge)。

## 主机要求（Host requirements）

该桥接依赖 SocketCAN 连接 CAN 接口，涵盖原生、虚拟与基于 SLCAN 的接口。
以下示例假设使用虚拟 CAN 接口，其驱动由 `vcan` 内核模块实现。
为确保主机具备该模块，加载：

```text
$ sudo modprobe vcan
```

创建并设置名为 `vcan0` 的虚拟网络接口，运行：

```text
$ sudo ip link add dev vcan0 type vcan
$ sudo ip link set up vcan0
```

```{note}
根据 Linux 发行版不同，`vcan` 模块可能未包含，或不支持 FD 与/或 XL CAN 帧。
```

## 创建 SocketCAN 桥接

SocketCAN 桥接连接到已存在的 CAN 接口，其名称可通过 `canInterfaceName` 参数提供。
若未提供，Renode 会尝试连接名为 `vcan0` 的接口。

在仿真中，该桥接可按 {ref}`基于 CAN 的连接 <can-based-connections>` 描述连接到内部网络。

默认情况下，Renode 将尝试启用 FD 与 XL CAN 帧的处理，但不作强制要求。
如需强制使用特定类型，将可选参数 `ensureFdFrames` 与 `ensureXlFrames` 设为 `true`。
如此设置后，无论创建方式如何，若无法启用所确保的帧类型，命令或平台构建将失败。

```{warning}
谨防在 CAN 网络拓扑中形成环路。

通过公共 vcan 接口，从一个桥接发送的帧可被另一个桥接接收。
若两者属于同一网络，可能形成无限循环的数据包。
```

### 在 Monitor 中

如上所述，有两种方式创建 `SocketCANBridge`。
其一是使用 `CreateSocketCANBridge` 命令。

例如，以下命令将创建名为 `socketcan` 的 `SocketCANBridge`，连接到 `vcan1` 接口；若无法处理 FD 帧则失败：

```text
(machine-0) machine CreateSocketCANBridge "socketcan" "vcan1" ensureFdFrames=true
```

该桥接可按 {ref}`基于 CAN 的连接 <can-based-connections>` 描述连接到 CAN 总线。

### 在平台描述中

另一种方式是在 `repl` 文件中添加 SocketCAN 桥接声明。
以下示例展示为 `SocketCANBridge` 的 `socketcan` 实例设置所有参数为默认值的片段：

```text
socketcan: CAN.SocketCANBridge @ sysbus
    canInterfaceName: "vcan0"
    ensureFdFrames: false
    ensureXlFrames: false
```

该桥接可按 {ref}`基于 CAN 的连接 <can-based-connections>` 描述连接到 CAN 总线。
