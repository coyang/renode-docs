# 描述平台（platforms）

Renode 使用基于文本的格式来描述平台。
平台描述文件通常使用 `.repl` 扩展名，但并非强制要求。

该格式及其语法的总体描述见 [platform-description-format](../advanced/platform_description_format.md) 部分。
此处介绍基础用法及常见场景。

## 定义外设（peripherals）

要添加外设，需要知道其类型、选择名称并指定注册位置。
多数外设将注册到 `sysbus`——该外设始终可用且无需显式定义。

类型名称需指明外设模型的类。
应使用带命名空间的完整名称，但默认命名空间 `Antmicro.Renode.Peripherals` 可省略。

例如，要创建类型为 `Antmicro.Renode.Peripherals.UART.MiV_CoreUART` 的 UART 对象，并将其连接到系统总线地址 `0x80000000`，使用：

```none
uart0: UART.MiV_CoreUART @ sysbus 0x80000000
```

某些外设（如上述 UART）在构造时需要参数。
REPL 格式允许设置外设模型的构造参数与属性。
它们位于声明下方，并以四个空格缩进：

```none
uart0: UART.MiV_CoreUART @ sysbus 0x80000000
    clockFrequency: 66000000
```

构造参数以小写字母开头，属性以大写字母开头。

## 连接外设

在上述示例中，`uart0` 外设连接到了系统总线的特定地址。
也可以将外设连接到其他总线（如 I2C 或 SPI）、GPIO 控制器等。

例如，将温度传感器连接到名为 `i2c0` 的 I2C 控制器的 `0x80` 地址，输入：

```none
sensor: Sensors.SI70xx @ i2c0 0x80
```

外设也可通过 GPIO 或中断连接。
Renode 对这些信号的处理相似，允许使用 `->` 运算符建立连接。

将一个定时器连接到 `plic` 中断控制器的第 31 号中断，运行：

```none
timer: Timers.MiV_CoreTimer @ sysbus 0x1000000
    -> plic @ 31
```

## 引入文件（including files）

可以在平台中使用 `using` 关键字引入现有 REPL 文件。

路径会在 Monitor 的内部 `PATH`（可通过 `path` 命令编辑）所列目录中查找。
默认情况下，`PATH` 包含 Renode 安装目录，因此可以如下引入 Renode 随附的平台文件：

```
using "platforms/cpus/miv.repl"
```

也可以提供绝对路径：

```
using "/tmp/platform.repl"
```

或提供相对于包含 `using` 语句的 REPL 文件的相对路径：

```
using "./platform.repl"
using "../other/platform.repl"
```

:::{note}

在 Windows 上，以上场景均可使用 `/` 作为路径分隔符。
若使用 Windows 风格的 `\` 分隔符，需要进行转义：

```
using "D:\\platforms\\platform1.repl"
```
:::
