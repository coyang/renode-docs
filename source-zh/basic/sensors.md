# 传感器与虚拟环境

Renode 允许你为仿真中的传感器操控虚拟环境条件，如 `Temperature` 与 `Humidity`。
传感器既可单独控制（直接设置其值，适用于简单用例），也可通过 `Environment` 介质进行全局控制（适用于多个传感器读取一致的虚拟环境条件的场景）。

## 单独控制传感器

要在 Renode 中控制单个传感器，需要访问该传感器提供的相应属性。
要更改传感器的 `Temperature` 属性，使用：

```none
(machine-0) spi0.temperatureSensor Temperature 36.6
```

随后可通过访问同一属性读取该值：

```none
(machine-0) spi0.temperatureSensor Temperature
36.6
```
    
## 全局控制传感器

针对更高级用例，Renode 提供 `Environment` 对象，它是表示具有物理属性空间的抽象介质。
它允许你将应观察相同环境条件的传感器进行分组与管理。

### 创建环境

创建名为 `env` 的环境，执行：

```none
(monitor) emulation CreateEnvironment "env"
```

可按需创建多个环境。
当前 `Environment` 支持两个参数：温度与压力。

通过如下命令设置环境温度：

```none
(monitor) env Temperature 36.6
```

检查当前设置：

```none
(monitor) env Temperature
36.6
```

### 将传感器加入环境

将传感器加入环境有两种方式：

* 从机器中添加单个传感器；
* 将整台机器加入环境。

执行以下命令需处于 {ref}`machine context <machine-context>`。

#### 添加单个传感器

将通过 `i2c` 总线连接的 `temperatureSensor` 外设加入环境，运行：

```none
(machine-0) i2c.temperatureSensor SetEnvironment env
```

仅指定的传感器会加入 `env` 环境，并观察该环境的温度值。

#### 添加机器

将当前机器加入环境，运行：

```none
(machine-0) machine SetEnvironment env
```

该命令会将机器及其所有传感器连接到环境 `env`。
它们将与环境保持相同的温度值。

```{note}
When connecting a machine to an environment, all its sensors that were previously connected to other environments will be reconnected as well.
```

加入环境的传感器会在环境变化时被更新。
但你仍可为某一传感器设置自定义值，该值不会传播到其他传感器（除非环境发生变化将其覆盖）。
