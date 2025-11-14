(working-with-machines)=

# 使用 machines（设备）

Renode 允许你轻松处理跨越多个 machines 的仿真。

## 创建 machines

初始状态下，仿真是空的，因为没有可运行的 machine。
如需添加一个空的 machine，执行：

```
(monitor) mach create
(machine-0)
```

这将创建第一个 machine；如果未提供自定义名称，则从 0 开始索引（因此名为 `machine-0`）。
该命令也会将 Monitor 的上下文切换到这个新 machine。

再次执行相同命令会创建另一个 machine，名为 `machine-1`：

```none
(machine-0) mach create
(machine-1)
```

你可以通过参数提供自定义名称来创建 machine：

```none
(monitor) mach create "my-machine"
(my-machine)
```

要列出所有已创建的 machines 及其名称与索引，输入：

```none
(my-machine) help mach
```

(machine-context)=

## 在 machines 间切换

当你希望将 Monitor 的上下文切换到另一个 machine 时，输入：

```none
(machine-1) mach set "machine-0"
(machine-0)
```

除了使用 machine 名称，你也可以使用其索引：

```none
(machine-1) mach set 0
(machine-0)
```

(loading-platforms)=

## 加载平台（platforms）

当一个 machine 创建后，它仅包含一个外设——*系统总线*，即 `sysbus`。
此时尚无内存或 CPU，因此 machine 还无法执行任何代码。

如需列出所有外设，执行：

```none
(machine-0) peripherals
Available peripherals:

  sysbus (SystemBus)
```

要加载预定义的平台（此处以 *Microsemi MiV* 为例），输入：

```none
(machine-0) machine LoadPlatformDescription @platforms/cpus/miv.repl
(machine-0) peripherals
Available peripherals:
sysbus (SystemBus)
│
├── clint (CoreLevelInterruptor)
│     <0x44000000, 0x4400FFFF>
│
├── cpu (RiscV)
│     Slot: 0
│
├── ddr (MappedMemory)
│     <0x80000000, 0x83FFFFFF>
│
├── flash (MappedMemory)
│     <0x60000000, 0x6003FFFF>
│
├── gpioInputs (MiV_CoreGPIO)
│     <0x70002000, 0x700020A3>
│
├── gpioOutputs (MiV_CoreGPIO)
│     <0x70005000, 0x700050A3>
│
├── plic (PlatformLevelInterruptController)
│     <0x40000000, 0x43FFFFFF>
│
├── timer0 (MiV_CoreTimer)
│     <0x70003000, 0x7000301B>
│
├── timer1 (MiV_CoreTimer)
│     <0x70004000, 0x7000401B>
│
└── uart (MiV_CoreUART)
      <0x70001000, 0x70001017>
```

`.repl`（Renode 平台）文件的格式详见 [平台描述](./describing_platforms.md) 章节。

(accessing-and-manipulating-peripherals)=
## 访问与操作外设（peripherals）

在 Monitor 的 machine 上下文中，你可以按名称引用外设。
你可以读取/写入外设属性，以及执行其支持的操作。
可用的属性与操作集取决于外设类型。

例如，查看内存大小，执行：

```none
(machine-0) sysbus.ddr Size
```

如需在外设上调用动作，使用相同语法但将 `Size` 替换为动作名称，例如 `ZeroAll`：

```none
(machine-0) sysbus.ddr ZeroAll
```

如需获取可用属性或动作的完整列表，直接输入外设名称：

```none
(machine-0) sysbus.ddr
The following methods are available:
- Void DebugLog (String message)
- Void Dispose ()
[...]
- Void WriteWordUsingDwordBigEndian (Int64 address, UInt16 value)
- Void ZeroAll ()
Usage:
sysbus.ddr MethodName param1 param2 ...
The following properties are available:
- Int32 SegmentCount
    available for 'get'
- Int32 SegmentSize
    available for 'get'
- Int64 Size
    available for 'get'
Usage:
- get: sysbus.ddr PropertyName
- set: sysbus.ddr PropertyName Value
```

`Usage` 部分说明了访问外设特性的正确语法。

## 加载二进制（binaries）

当平台创建并配置完成后，你可以将软件加载到其上。
Renode 允许你运行与真实硬件完全相同的可执行文件，无需修改二进制或重新编译源码。

在 Renode 中，你可以使用本地二进制，或通过 HTTPS 加载。
如暂无可用二进制，可使用此 [适用于 MiV 的 Zephyr Shell 示例](https://dl.antmicro.com/projects/renode/shell-demo-miv.elf-s_803248-ea4ddb074325b2cc1aae56800d099c7cf56e592a)。

将本地 `.elf` 文件加载到内存，执行：

```none
(machine-0) sysbus LoadELF @my-project.elf
```

通过 HTTPS 加载二进制：

```none
(machine-0) sysbus LoadELF @https://remote-server.com/my-project.elf
```

````{note}
如果加载多个 ELF 文件，Renode 将在最后一个 ELF 文件中查找最低的已加载段，以定位初始 PC（在 Cortex-M 上为中断向量表偏移）。
这意味着最后加载的 ELF 会设置 CPU 的起始点。

若要覆盖该行为，可以手动设置初始值：

```none
sysbus.cpu PC 0xYourValue
```

或在 Cortex-M 上：

```none
sysbus.cpu VectorTableOffset 0xYourValue
```
````

Renode 也支持其他可执行格式，如原始二进制、`UImage` 与 `HEX`。
加载它们时分别使用 `LoadBinary`、`LoadUImage` 或 `LoadHEX`。

## 清空仿真

若要切换到另一个项目，可以清空整个仿真：

```none
(machine-0) Clear
```

所有 machines、外设与已加载的二进制将被移除，Renode 将恢复至初始状态。
