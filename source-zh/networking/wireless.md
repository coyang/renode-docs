# 配置无线网络（wireless）

在 Renode 中连接无线网络中的节点，与创建 [有线网络](./wired.md) 一样简单。

与 `Switch` 对象类似，你可以创建 `Wireless Medium` 抽象，用于连接无线电接口。

## 创建无线介质（wireless medium）

Renode 允许创建多个相互隔离的虚拟无线介质。
介质之间不会传输交换的数据包，因此你可以将该机制视为物理隔离，有助于调试无线设置。

连接到同一无线介质的节点数量不会影响网络流量。

Renode 支持两种无线介质：`IEEE802_15_4Medium` 与 `BLEMedium`。
它们分别抽象不同类型的无线连接：对应 IEEE802_15_4 标准与 Bluetooth Low Energy。

创建名为 `wireless` 的 IEEE802_15_4 介质，运行：

```none
(monitor) emulation CreateIEEE802_15_4Medium "wireless"
```

创建 BLE 介质同理：

```none
(monitor) emulation CreateBLEMedium "wireless"
```

## 连接接口

要将接口连接到无线介质，需先设置正确的 [machine 上下文](../basic/machines.md#switching-between-machines)。

随后使用 `connector` 机制附加接口：

```none
(machine-0) connector Connect sysbus.radio wireless
```

尽管并不常见，每个接口可以同时连接到多个介质。

## 断开接口

可以通过以下命令将网络接口从无线介质断开：

```none
(machine-0) connector Disconnect sysbus.radio wireless
```

要从所有已连接的无线介质断开，使用：

```none
(machine-0) connector DisconnectFromAll sysbus.radio
```

## 定位节点

无线介质使用三维坐标（未指定距离单位）来定位连接的节点。

将某节点位置设置为 {X = 3, Y = 5, Z = -8.5}，运行：

```none
(machine-0) wireless SetPosition sysbus.radio 3 5 -8.5
```

同样，这些坐标的单位未限定，用户需在仿真中自行保持一致。

## 控制流量

默认情况下，无线介质会将所有数据包投递到所有连接的接口。
不过可根据需要进行配置。

Renode 提供 `Medium Functions` 抽象。
每个介质函数可以接受一组参数，以决定两个节点之间交换的数据包（已知发送者与接收者的位置）是否能成功投递。

Renode 默认提供三种介质函数：

- `SimpleWirelessFunction`

  默认设置，将所有数据包投递到所有连接的节点。

- `RangeWirelessFunction`

  此函数接受一个参数，指示节点之间的最大笛卡尔距离范围。

  若节点在此范围内，所有数据包均可成功投递；若超出范围，则无法通信。

- `RangeLossWirelessFunction`

  此函数引入随节点间距离增大而逐渐增加的概率性丢包。

  该函数接受三个参数：`lossRange`（距离单位）、`txRatio` 与 `rxRatio`（均在 0 到 1.0 间，含边界）；每个数据包会经历两个测试。

  第一个测试决定传输是否成功（概率 `p >> txRatio`）。

  第二个测试根据发送者与接收者的距离，按公式 `1 - ((distance/lossRange) * (1 - rxRatio))` 计算成功率。

:::{note}
请注意，尽管 `RangeLossWirelessFunction` 依赖概率，你仍可通过 `emulation SetSeed` 配置 RNG 种子以保持执行的确定性。
:::
