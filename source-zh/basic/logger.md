(using-logger)=

# 使用日志（logger）

启动 Renode 后出现的第一个窗口用于显示日志（logger）。

你可以使用多种日志选项以更好地查看与分析信息。

(log-level)=

## 日志级别（logging level）

可用的日志级别共有五个：

* NOISY (-1),
* DEBUG (0),
* INFO (1),
* WARNING (2),
* ERROR (3).

你可以使用 `logLevel` 命令选择需要记录的消息级别。
每个仿真对象都可独立配置。
每个日志后端（例如 {ref}`日志文件 <log-file>`）也可拥有独立配置。

默认情况下，除 NOISY 级别外的所有消息都会被记录。

将全局日志级别设为 NOISY，输入：

```none
(machine-0) logLevel -1
```

仅更改某个外设的日志级别（此处为 UART 设备），输入：

```none
(machine-0) logLevel -1 sysbus.uart
```

```{note}
增加日志输出可能影响仿真性能。
```

可通过不带参数运行 `logLevel` 来查看当前日志级别。

以下是经过一定配置后该命令的输出：

```none
(machine-0) logLevel
Currently set levels:
Backend           | Emulation element               | Level
=================================================================
console           :                                     : DEBUG
                  : machine-0:sysbus.plic               : ERROR
                  : machine-0:sysbus.uart               : NOISY
-----------------------------------------------------------------
```

(log-file)=

## 输出日志到文件

为分析长时间运行的仿真输出，通常建议将日志重定向至文件。

为此，使用 `logFile` 命令：

```none
(machine-0) logFile @some_file_name
```

这不会禁用控制台日志器，而是新增一个可独立配置的日志输出端。
从性能角度看，视场景而定，提高控制台的最小日志级别、将更详细的数据写入文件可能更为合适。

要为文件后端设置 ERROR 日志级别，输入：

```none
(machine-0) logLevel 2 file
```

外设在不同后端上也可设置不同的日志级别：

```none
(machine-0) logLevel 1 file sysbus.uart
```

## 记录外设访问

除了标准的日志配置外，你可以启用对特定外设访问的记录。
此功能仅对注册在系统总线上的外设有效。

启用它，运行：

```none
(machine-0) sysbus LogPeripheralAccess sysbus.uart
```

之后，每当 CPU 读写该外设，你将看到类似如下的消息：

```none
14:32:28.6083 [INFO] uart: ReadByte from 0x0 (TransmitData), returned 0x0.
```

如需记录对所有外设的访问，运行：

```none
(machine-0) sysbus LogAllPeripheralsAccess true
```

### 创建执行轨迹（trace）

可以创建二进制执行的每个函数的轨迹：

```none
(machine-0) sysbus.cpu LogFunctionNames true
```

这样，函数名将以 `INFO` 级别打印到日志：

```
17:05:23.8834 [INFO] cpu: Entering function kobject_uevent_env at 0xC014CD9C
17:05:23.8834 [INFO] cpu: Entering function dev_uevent_name (entry) at 0xC018FA5C
17:05:23.8834 [INFO] cpu: Entering function dev_uevent_name at 0xC018FA70
17:05:23.8834 [INFO] cpu: Entering function kobject_uevent_env at 0xC014CDA8
17:05:23.8835 [INFO] cpu: Entering function kobject_uevent_env at 0xC014CDB8
17:05:23.8835 [INFO] cpu: Entering function kmem_cache_alloc (entry) at 0xC0085610
17:05:23.8835 [INFO] cpu: Entering function kmem_cache_alloc at 0xC0085630
```

如仅关注某些函数，可通过提供以空格分隔的函数名前缀来限制结果：

```none
(machine-0) sysbus.cpu LogFunctionNames true "dev kobject"
```

也可通过在可选函数名前缀参数之前或之后追加另一个 `true` 参数来避免记录后续重复的函数名：

```none
(machine-0) sysbus.cpu LogFunctionNames true ["dev kobject"] true
```

在上述示例中，同时应用函数名过滤与重复移除后，仅会保留如下三行：

```
17:05:23.8834 [INFO] cpu: Entering function kobject_uevent_env at 0xC014CD9C
17:05:23.8834 [INFO] cpu: Entering function dev_uevent_name (entry) at 0xC018FA5C
17:05:23.8834 [INFO] cpu: Entering function kobject_uevent_env at 0xC014CDA8
```

## 静默过多的未处理访问日志

Renode 默认会告知对未由任何模型覆盖的内存范围的未处理访问。
你可能会看到如下日志：

```
    09:21:8.1960 [WARNING] sysbus: [cpu: 0x08001200] WriteDoubleWord to non existing peripheral at 0x400D0114, value 0xFFFFFFFF.
    09:21:9.4538 [WARNING] sysbus: [cpu: 0x080012E6] ReadDoubleWord from non existing peripheral at 0x400D0118, returning 0x0.
```

这些日志用于提示你的平台描述尚不完整；若仿真出现问题，这可能是原因之一。

在很多情况下，这些未处理区域不会影响执行的关键方面，你可能希望将其静默。

将 {ref}`日志级别 <log-level>` 调至 `ERROR` 以隐藏警告虽可行，但可能过于激进，因为你仍可能希望看到其他警告。

在此情况下，实现细粒度日志控制的最佳方式是使用 `SilenceRange` 功能。
例如，若要禁用 `0x80000` 到 `0x801000` 范围的日志，运行：

```none
    sysbus SilenceRange <0x80000 0x1000>
```

你也可以在 REPL 的 `sysbus` init 段中设置：

```none
    sysbus:
        init:
            SilenceRange <0x80000 0x1000>
```
