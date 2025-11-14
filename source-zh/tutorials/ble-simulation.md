# 在 Renode 中进行 BLE 仿真

Bluetooth Low Energy 是广泛使用的无线协议，常见于血压计、可穿戴设备与智能家居等消费电子。
借助其多节点网络能力，Renode 可用于在这些及其他领域中基于 BLE 开发与测试完整产品。

Renode 对 BLE 的支持主要是在 [Zephyr RTOS](https://docs.zephyrproject.org/latest/introduction/index.html) 与 Nordic 的 [nRF52840 SoC](https://www.nordicsemi.com/Products/nRF52840) 背景下开发的。

## 运行预编译示例

你可以从一个预编译示例开始，它会运行两个通过 BLE 通信的节点。在 Monitor 中执行以下命令：

```none
(monitor) include @scripts/multi-node/nrf52840-ble-zephyr.resc
```

你应当能看到两个串口打开并有数据包发送。

## 构建你自己的 Zephyr 示例

Zephyr 的完整示例与演示列表见[Zephyr 文档](https://docs.zephyrproject.org/latest/samples/index.html)，其中更详细描述了如何安装与使用该 RTOS。

这里我们聚焦于本示例特有的一些要点。

在[按常规配置好 Zephyr](https://docs.zephyrproject.org/latest/getting_started/index.html)后，使用以下命令构建相关示例：

```sh
cd ~/zephyrproject/zephyr
west build -b nrf52840dk_nrf52840 -d central samples/bluetooth/central_hr
cp central/zephyr/zephyr.elf ./zephyr-ble-central_hr.elf

west build -b nrf52840dk_nrf52840 -d peripheral samples/bluetooth/peripheral_hr
cp peripheral/zephyr/zephyr.elf ./zephyr-ble-peripheral_hr.elf
```

```{note}
若希望重新构建并清理上次构建的产物，请在命令中加入 `-p auto` 参数。
```

要在 Renode 附带的示例中使用这些二进制，可在加载脚本前覆盖相关变量：

```none
(monitor) $central_bin=@zephyr-ble-central_hr.elf
(monitor) $peripheral_bin=@zephyr-ble-central_hr.elf
(monitor) include scripts/multi-node/nrf52840-ble-zephyr.resc

```

## 脚本解读

下面是一个完整示例，它创建 2 个设备，通过 BLE 生成并读取心率监测数据：

```none
using sysbus

$central_bin?=@zephyr-ble-central_hr.elf
$peripheral_bin?=@zephyr-ble-central_hr.elf

emulation CreateBLEMedium "wireless"

mach create "central"
machine LoadPlatformDescription @platforms/cpus/nrf52840.repl
connector Connect sysbus.radio wireless

showAnalyzer uart0

mach create "peripheral"
machine LoadPlatformDescription @platforms/cpus/nrf52840.repl
connector Connect sysbus.radio wireless

showAnalyzer uart0

emulation SetGlobalQuantum "0.00001"

macro reset
"""
    mach set "central"
    sysbus LoadELF $central_bin

    mach set "peripheral"
    sysbus LoadELF $peripheral_bin
"""
runMacro $reset

echo "Script loaded. Now start with the 'start' command."
echo ""
```

该脚本负责创建两台机器、打开其 UART 分析器、将它们连接到同一网络并加载提供的二进制。

第一台 Renode “机器”（命名为 `central`）运行 [central_hr 示例](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/bluetooth/central_hr)，它会通过 BLE 搜索活动的心率监测设备，并连接到信号最强的设备。
第二台（`peripheral`）运行 [peripheral_hr 示例](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/bluetooth/peripheral_hr)，其作为心率监测设备工作并生成模拟心率值。

建立连接后，`central` 会报告来自 `peripheral` 的数据接收。

关于具体命令的更多信息，参见 {doc}`../basic/machines` 章节及[仓库中的脚本注释](https://github.com/renode/renode/blob/master/scripts/multi-node/nrf52840-ble-zephyr.resc)。


## 使用 BLE 的数据包拦截钩子

你可以让被模拟的机器通过 Python 钩子对无线网络（如 BLE）介质上出现的数据包作出反应。
该钩子可直接在 Monitor 中或从指定文件执行 Python 代码。
要在上述示例的机器上设置数据包拦截钩子，运行：

```none
(peripheral) wireless SetPacketHookFromScript radio "self.DebugLog('Received a packet of {} bytes'.format(len(packet)))"
```
