# 配置有线网络（wired）

Renode 允许你使用 Monitor 创建复杂的网络拓扑。

有线与 [无线](./wireless.md) 网络可以共存，但通过不同命令创建。

## 创建交换机（switch）

有线网络接口可以通过交换机连接。
根据所需拓扑，可以创建一个或多个交换机并按需附加接口。

连接到同一交换机的节点数量不会影响网络流量。

创建名为 `switch1` 的交换机，运行：

```
(monitor) emulation CreateSwitch "switch1"
```

## 连接接口

要将接口连接到交换机，需先设置正确的 [machine 上下文](../basic/machines.md#switching-between-machines)。

随后使用 `connector` 机制附加接口：

```none
(machine-0) connector Connect sysbus.ethernet switch1
```

尽管并不常见，每个接口可以同时连接到多个交换机。

## 断开接口

可以通过以下命令将网络接口从交换机断开：

```none
(machine-0) connector Disconnect sysbus.ethernet switch1
```

要从所有已连接的交换机断开，使用：

```none
(machine-0) connector DisconnectFromAll sysbus.ethernet
```

## 启动接口

`Switch` 对象创建时为“暂停”状态。
要通过交换机启用通信，需手动启动，可运行：

```
(monitor) start
```

或在仿真已启动的情况下，使用：

```none
(monitor) switch1 Start
```

## 控制流量

如果数据包包含指定的目标 MAC 地址，交换机会尝试将其投递到相应接口。
若未设置地址或交换机未知该 MAC 所属的接口，则将数据包广播到所有已连接接口。

可以为指定接口启用混杂模式（promiscuous mode）来改变该行为：

```none
(machine-0) switch1 EnablePromiscuousMode sysbus.ethernet
```

执行后，`sysbus.ethernet` 接口会接收 `switch1` 从其他接口转发来的所有数据包。

要禁用混杂模式，运行：

```none
(machine-0) switch1 DisablePromiscuousMode sysbus.ethernet
```
