# Arduino IDE/CLI 集成

Renode 支持与 [Arduino IDE](https://www.arduino.cc/en/software) 集成，可直接在 IDE 中便捷地上传并运行面向 Arm 架构 Arduino 开发板的软件（当前支持 Arduino Nano 33 BLE）。
同一接口也可用于通过控制台使用 [Arduino CLI](https://www.arduino.cc/pro/cli) 上传二进制。

本文以 TensorFlow Lite 的 Hello World 项目示例说明如何使用该集成层，亦适用于任意自定义项目。

:::{note}
Renode-Arduino 集成层仅在 Linux 上可用。
:::

## 安装 TensorFlow 示例

Arduino IDE 默认不预装 TensorFlow Lite 示例。
要添加到系统，选择 `Tools -> Manage Libraries` 并搜索 "Arduino_TensorFlowLite" 库。
选择 2.1.0-ALPHA 版本（不使用预编译版本），点击 `Install`：

![image](img/arduino_ide_libraries.png)

目前 Renode 对 `USBSerial` 的支持仍属实验性质，你需要用以下命令修补该库：

```sh
sed -i'' '/#define DEBUG_SERIAL_OBJECT/s/(Serial)/(Serial1)/' ~/Arduino/libraries/Arduino_TensorFlowLite/src/tensorflow/lite/micro/arduino/debug_log.cpp
```

这将把串口输出从 USBSerial 切换到 UART。

:::{note}
请确保指向已安装 Arduino 库的路径正确。
:::

(ard-configuring-renode)=

## 配置 Renode

Renode 提供用于与 Arduino IDE/CLI 集成的伪设备 [ArduinoLoader](https://github.com/renode/renode/blob/master/src/Renode/Integrations/ArduinoLoader.cs)。
它作为 USB 设备（CDC/ACM 配置文件）工作，并实现 Arduino 引导加载程序协议（SAM-BA）。

要将 Renode 连接到 Arduino IDE/CLI，请按以下步骤进行：

1. 在主机上启用 USB/IP 支持：

   ```sh
   $ sudo modprobe vhci_hcd
   ```

2. 在 Monitor 中创建 Arduino Nano 33 BLE 平台：

   ```none
   (monitor) mach create
   (machine-0) machine LoadPlatformDescription @platforms/boards/arduino_nano_33_ble.repl
   ```

   :::{note}
   `ArduinoLoader` 支持任何基于 Cortex-M CPU 的平台。
   :::

2. 在 Renode 中启动 USB/IP 服务器并将 loader 附加到它：

    ```none
   (machine-0) emulation CreateUSBIPServer
   (machine-0) host.usb CreateArduinoLoader sysbus.cpu 0x10000 0 "arduinoLoader"
    ```

:::{note}
创建 loader 时，你可以指定二进制加载地址（Arduino Nano 33 BLE 的示例为 [0x10000]{.title-ref}）、引导加载程序连接到 [host.usb]{.title-ref} 控制器的端口（如果你已连接其他设备应更改该端口）以及 loader 的名称（本例为 `arduinoLoader`）。

以下为默认值，因此你也可以全部省略，仅保留：

```none
(machine-0) host.usb CreateArduinoLoader sysbus.cpu
```
:::

3. 当你的仿真已完全设置好，并准备好接收与运行二进制时，启动 loader：

    ```none
   (machine-0) arduinoLoader WaitForBinary 120 true
   ```

这将使用 `usbip` 命令自动将 Renode 连接到主机（该命令使用 `sudo`，因此可能会提示输入密码），并等待 Arduino IDE/CLI 在 120 秒内上传二进制。

:::{note}
如果你不希望 Renode 通过 `usbip` 命令自动连接到主机，不要传递最后一个参数（`true`）。
请注意在这种情况下，你必须在上传二进制之前手动执行连接，否则 Arduino IDE/CLI 将无法检测到 Renode，流程会失败。
:::

## 从 Arduino IDE 加载

启动 Arduino IDE 并选择你的 sketchbook（本示例将使用 [TensorFlow Lite Hello World](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/lite/micro/examples/hello_world) 示例）。

![image](img/arduino_ide_examples.png)

:::{note}
Arduino Nano 33 BLE 板卡支持并非默认随 Arduino IDE 提供。
你需要在 `Tools -> Board -> Boards Manager` 中安装 "Arduino Mbed OS Nano Boards" 包。
:::

在 `Tools -> Board -> Arduino Mbed OS Nano Boards` 菜单中选择 `Arduino Nano 33 BLE` 板卡。

点击 `Verify` 按钮编译你的项目。

![image](img/arduino_ide_verify.png)

当所有内容编译正确后，在 Renode 中启动 `ArduinoLoader`（如[上一节](#ard-configuring-renode)所述）。

在 `Tools -> Port` 菜单中选择正确的 `/dev/ttyACMx` 设备作为端口。

![image](img/arduino_ide_port.png)

点击 `Upload` 按钮上传二进制。

![image](img/arduino_ide_upload.png)

## 从 Arduino CLI 加载

你无需使用 IDE 来上传二进制——还可以使用 Arduino CLI 工具直接在命令行编译并上传你的项目。

:::{note}
请确保系统已安装 `arduino-cli`（它并非默认随 Arduino IDE 提供）且已在 PATH 中。
详情参见[项目 GitHub 页面](https://github.com/arduino/arduino-cli)。
:::

首先，使用以下命令编译项目：
```sh
arduino-cli compile -b arduino:mbed:nano33ble hello_world.ino
```

确认编译正常后，在 Renode 中启动 `ArduinoLoader`（如[上一节](#ard-configuring-renode)所述）。

现在，使用以下命令上传二进制：

```sh
arduino-cli upload -b arduino:mbed:nano33ble --port /dev/ttyACM0 hello_world.ino
```

:::{note}
请确保选择正确的 `/dev/ttyACMx` 设备。
:::

## 启动仿真

一旦接收到二进制，你会在 Monitor 中看到如下信息：

```none
(machine-0) arduinoLoader WaitForBinary 120 true
Binary of size 217088 bytes loaded at 0x10000
```

现在可以通过以下命令启动仿真：

```none
(machine-0) showAnalyzer sysbus.uart0
(machine-0) start

```
你将在 UART 上看到如下输出：

```
123
123
128
128
128
128
135
135
135
135
136
136
136
136
141
141
141
141
142
142
142
142
148
148
148
148
153
153
153
153
155
165
165
165
168
168
168
172
172
172
172
173
173
173
173
178
178
178
178
178
178
178
178
178
178
178
178
181
181
181
181
184
184
```
