# 外设建模指南（Peripheral modeling guide）

Renode 允许以多种方式“建模”硬件外设：

* {rsrc}`来自 SVD 文件的自动标签 </platforms/cpus/nrf52840.repl#L115>`，主要用于日志；
* {rsrc}`带返回值的手动标签 </platforms/cpus/vybrid.repl#L106>`，用于日志与简单流程控制；
* {rsrc}`Python 外设 </platforms/cpus/tegra3.repl#L134-L137>`，用于实现非常简单的逻辑；
* C# 模型，用于描述高级外设逻辑与互连——详见下文。

## 系统总线访问如何工作？

CPU 执行的 `read`/`write` 操作（通常在 `tlib` 子模块的 C 实现中）或进入内部内存，或传递至系统总线并由框架在 C# 层处理。

对建模为 {risrc}`MappedMemory </src/Emulator/Main/Peripherals/Memory/MappedMemory.cs>` 的内存访问完全在 C 层处理，其余操作通过
{risrc}`TranslationCPU.Read{Byte,Word,DoubleWord,QuadWord}FromBus </src/Emulator/Peripherals/Peripherals/CPU/TranslationCPU.cs#L609-L674>`/
{risrc}`TranslationCPU.Write{Byte,Word,DoubleWord,QuadWord}ToBus </src/Emulator/Peripherals/Peripherals/CPU/TranslationCPU.cs#L677-L746>` 函数从 C 传递至 C#。

NOTE: 可将 {risrc}`MappedMemory </src/Emulator/Main/Peripherals/Memory/MappedMemory.cs>` 类型更改为
{risrc}`ArrayMemory </src/Emulator/Main/Peripherals/Memory/ArrayMemory.cs>`，以在 C# 层处理所有内存操作。
请注意，这可能导致性能显著下降。


    ┌──────────────┐  C to C   ┌─────────────┐
    │ MappedMemory │ ◀──────── │     CPU     │
    └──────────────┘           └─────────────┘
                                 │
                                 │ C to C#
                                 ▼
    ┌──────────────┐           ┌─────────────┐     ┌─────────────┐
    │ Peripheral1  │ ◀──────── │  SystemBus  │ ──▶ │ Peripheral2 │
    └──────────────┘           └─────────────┘     └─────────────┘
                                 │
                                 │
                                 ▼
                               ┌─────────────┐
                               │ ArrayMemory │
                               └─────────────┘

## 给定偏移处未映射外设会怎样？

写操作将被忽略，并在日志中生成警告消息。

读操作将返回默认值 0，并在日志中生成警告消息。

## 外设未实现给定的访问宽度会怎样？

默认视同该偏移处未映射任何外设。

然而，可在外设层通过 {risrc}`AllowedTranslation </src/Emulator/Main/Peripherals/Bus/AllowedTranslationsAttribute.cs>` 属性启用访问类型的自动转换——参见{risrc}`用例 </src/Emulator/Peripherals/Peripherals/Timers/LiteX_Timer.cs#L18>`。

注意，自动转换可能导致总线上产生更多访问，例如一次双字读被拆分为 4 次字节读，或一次字节写触发一次双字读与一次双字写。
这可能对某些寄存器产生非预期副作用，例如自动递增 FIFO 数据寄存器、触发“读清除（read-to-clear）”行为等，具体取决于寄存器语义。
开发者需确认在给定外设模型中使用自动转换是否安全。

## 用 C# 编写外设模型

实现 {risrc}`IPeripheral </src/Emulator/Main/Peripherals/IPeripheral.cs>` 接口的 C# 类被视为外设模型。

要使外设可附加至系统总线，至少需实现以下接口之一（亦可实现多个）：
{risrc}`IBytePeripheral </src/Emulator/Main/Peripherals/Bus/IBytePeripheral.cs>`、
{risrc}`IWordPeripheral </src/Emulator/Main/Peripherals/Bus/IWordPeripheral.cs>`、
{risrc}`IDoubleWordPeripheral </src/Emulator/Main/Peripherals/Bus/IDoubleWordPeripheral.cs>`、
{risrc}`IQuadWordPeripheral </src/Emulator/Main/Peripherals/Bus/IQuadWordPeripheral.cs>`，分别对应 8、16、32、64 位访问。

双字总线外设至少需实现三种方法：

* 读取（如 {risrc}`ReadDoubleWord </src/Emulator/Main/Peripherals/Bus/IDoubleWordPeripheral.cs#L13>`）：由系统总线调用以从外设读取值；
* 写入（如 {risrc}`WriteDoubleWord </src/Emulator/Main/Peripherals/Bus/IDoubleWordPeripheral.cs#L14>`）：由系统总线调用以向外设写值；
* 重置（{risrc}`Reset </src/Emulator/Main/Peripherals/IPeripheral.cs#L23>`）：由框架调用以将外设状态恢复至初始状态。

尽管从技术上可用任意方式实现读写方法，但推荐使用“寄存器框架”（Register Framework，{risrc}`源码 </src/Emulator/Main/Core/Structure/Registers>`）。
使用示例参见 {risrc}`LiteX UART </src/Emulator/Peripherals/Peripherals/UART/LiteX_UART.cs#L20-L52>`。

你甚至可以使用基类（`Basic{Byte,Word,DoubleWord}Peripheral`）简化代码——参见{risrc}`示例 </src/Emulator/Peripherals/Peripherals/Timers/LiteX_CPUTimer.cs>`。

下一节解释如何使用寄存器框架设计外设。

## 寄存器建模指南

创建一个私有枚举（建议命名为 `Registers`），列出该外设支持的所有寄存器。
遵循枚举命名约定（或标注 {risrc}`RegistersDescription </src/Emulator/Main/Peripherals/Bus/Wrappers/RegisterMapper.cs#L72>` 接口）可使系统总线在 `sysbus LogPeripheralAccess` 日志中包含寄存器名称，从而生成更佳日志。

使用可读性强的 PascalCase 命名（例如用 `InterruptEnable` 替代 `IEN`），即使文档中另有称呼。
枚举字段的值使用外设内存空间起始处的偏移（相对于外设起始而非绝对地址）。
请注意，一个平台可能存在多个同类外设。
保持合理——若外设寄存器过多或形成 {risrc}`可重复模式 </src/Emulator/Cores/RiscV/PlatformLevelInterruptController.cs#L77-L103>`，鼓励采取更具创造性的处理方式。

不要实现所有寄存器——只实现软件实际使用、因而可被测试的寄存器。

对每个寄存器“列出”所有字段，但只“实现”必要字段。
未实现的字段应标注为 tags、reserved 或 ignored，以帮助生成更佳的访问日志。

寄存器框架提供多种字段类型：

* 标志位（flags）：单比特字段（{risrc}`示例 </src/Emulator/Peripherals/Peripherals/Timers/LiteX_Timer.cs#L125>`）；
* 枚举字段（enum fields）：单/多比特字段，位模式编码非数值含义（{risrc}`示例 </src/Emulator/Peripherals/Peripherals/SD/LiteSDCard.cs#L138>`）；
* 值字段（value fields）：单/多比特字段，编码数值（{risrc}`示例 </src/Emulator/Peripherals/Peripherals/SD/LiteSDCard.cs#L133>`）。

每个字段可选择访问模式（默认读写），定义允许的操作及框架处理方式。
可选基本值（可用按位 `|` 组合）包括：

* `Read`,
* `Write`,
* `Set` - writing `1` sets the bit, writing `0` has no effect,
* `Toggle` - writing `1` toggles the current value, writing `0` has no effect [this is most likely usable for flag fields only],
* `WriteOneToClear` - writing `1` clears the bit, writing `0` has no effect [this is most likely usable for fields flag only],
* `WriteZeroToClear` - writing `0` clears the bit, writing `1` has no effect [this is most likely usable for fields flag only],
* `ReadToClear` - the value is set to 0 after read.

向只读字段写入非零值将被忽略并在日志中发出警告。
从只写字段读取将返回默认值 0（不会产生警告，因为无法推断读取的是哪些字段）。

默认每个寄存器提供自动“后备字段”（backing field）。这意味着软件会读到之前写入的值（假设字段可写且可读）。
代码中也可访问后备字段并修改其值；使用 `out` 参数——参见{risrc}`示例 </src/Emulator/Peripherals/Peripherals/UART/LiteX_UART.cs#L42>`。

可使用辅助方法生成寄存器组——参见 {risrc}`DefineMany </src/Emulator/Peripherals/Peripherals/Timers/LiteX_Timer.cs#L60-L68>` 用法示例。

还可为字段的以下情形附加回调：

* written (with any value) ({risrc}`example </src/Emulator/Peripherals/Peripherals/UART/LiteX_UART.cs#L23>`),
* changed (written with a value different than the current one) ({risrc}`example </src/Emulator/Cores/X86/LAPIC.cs#L172>`),
* read (the value is taken from the backing field) ({risrc}`example </src/Emulator/Peripherals/Peripherals/Network/LiteX_Ethernet_CSR32.cs#L321>`),
* read - value provider (the value is generated by the callback itself) ({risrc}`example </src/Emulator/Peripherals/Peripherals/UART/LiteX_UART.cs#L24>`). 

也可针对整个寄存器附加回调——{risrc}`WriteCallback </src/Emulator/Peripherals/Peripherals/I2C/OpenCoresI2C.cs#L64>` 与 {risrc}`ReadCallback </src/Emulator/Peripherals/Peripherals/Timers/EFR32_RTCC.cs#L173>`。当回调逻辑需要多个字段的值时很有用。

## 总线外设尺寸（Bus peripheral size）

在多数情况下，总线上的外设尺寸是明确的，可纳入模型。
为此，类必须实现 {risrc}`IKnownSize </src/Emulator/Main/Peripherals/IKnownSize.cs>` 接口。
`Size` 属性以字节表示尺寸。

注意：未实现 `IKnownSize` 接口的外设也可用于 Renode，但必须在每次 {rsrc}`注册设备 </platforms/cpus/stm32f746.repl#L26>`（在 repl 文件中）时提供其尺寸。

## 测试指南（Testing guidelines）

将外设提交至 Renode 上游仓库需提供测试，至少执行一个二进制。
推荐使用标准测试/示例（如 Zephyr 示例、驱动测试等），或提供自定义专用二进制。
所有测试二进制应可从源代码构建。

测试用例应使用 Robot Framework 描述。
简单测试示例参见 {rsrc}`examples </tests/platforms>`。

## 外设示例（Example peripherals）

以下列出多个 Renode 外设模型，可作为参考：

* {risrc}`UART </src/Emulator/Peripherals/Peripherals/UART/LiteX_UART.cs>`
* {risrc}`Timer </src/Emulator/Peripherals/Peripherals/Timers/LiteX_Timer.cs>`
* {risrc}`GPIO controller </src/Emulator/Peripherals/Peripherals/GPIOPort/MPFS_GPIO.cs>`
* {risrc}`I2C controller </src/Emulator/Peripherals/Peripherals/I2C/MPFS_I2C.cs>`
* {risrc}`SPI controller </src/Emulator/Peripherals/Peripherals/SPI/MPFS_SPI.cs>`
* {risrc}`I2C sensor </src/Emulator/Peripherals/Peripherals/Sensors/SI70xx.cs>`
* {risrc}`SPI sensor </src/Emulator/Peripherals/Peripherals/Sensors/TI_LM74.cs>`

## 外设桩代码的自动生成

为避免手工编写寄存器布局，Renode 提供自动化工具以“脚手架”形式生成通用外设结构，从而让开发者主要专注于行为逻辑的实现。
[peakrdl-renode](https://github.com/renode/renode/tree/master/tools/PeakRDL-renode) 工具通过解析 [SystemRDL](https://www.accellera.org/downloads/standards/systemrdl) 文件中描述的外设内存映射，输出包含 `partial` 类的自动生成文件。

随后需通过编写自定义逻辑补充该类，描述外设行为。
这可简化手工、易错的寄存器编写过程，尤其适用于硬件开发阶段（设备寄存器布局尚不稳定）。
SystemRDL 数据也可作为软件与 RTL 开发的“单一事实来源”，确保项目各部分的一致性。

Renode 仓库提供自动生成外设的示例：
* {risrc}` Caliptra I3C autogenerated part <src/Emulator/Peripherals/Peripherals/I3C/Caliptra_I3C_generated.cs>`
* {risrc}` Caliptra I3C behavioral logic <src/Emulator/Peripherals/Peripherals/I3C/Caliptra_I3C.cs>`

仅行为逻辑由手工编写；自动生成文件不应被修改。

该示例表明，对于包含数十至数百寄存器的大型模型，该工具能显著提升开发效率。

开始使用 `peakrdl-renode` 工具，执行以下命令：
```sh
python3 -m venv .venv
source .venv/bin/activate
pip install peakrdl
pip install git+https://github.com/renode/renode/#subdirectory=tools/PeakRDL-renode
```
运行 `peakrdl renode --help` 验证工具安装正确。

可先用非常基础的模型进行试验，了解工具行为。

创建一个示例 SystemRDL 文件，描述某外设的布局。
```systemrdl
addrmap Peripheral {
    regfile {
        default regwidth = 32;

        reg {
            name = "BitFields";
            field {
                name = "FIRST";
                sw = r;
                hw = w;
            } first [0:0];
            field {
                name = "SECOND";
                sw = rw;
                hw = rw;
                onwrite = wzc;
            } second [1:5];
        } bit_fields @ 0x0;

        reg {
            field {
                name = "FIRST";
                sw = rw;
                hw = rw;
            } first [0:0];
        } also_bit_fields @ 0x10;
    } registers @ 0x100;
};
```
生成 C# 脚手架（假设源文件名为 `peripheral.rdl`），运行：
```sh
peakrdl renode -n MyPeripheral -N Miscellaneous -o MyPeripheral_generated.cs peripheral.rdl
```

输出结果类似如下：
```csharp
// Generated by PeakRDL-renode

using Antmicro.Renode.Core.Structure.Registers;
using Antmicro.Renode.Peripherals.Bus;

namespace Antmicro.Renode.Peripherals.Miscellaneous
{
    public partial class MyPeripheral : IProvidesRegisterCollection<DoubleWordRegisterCollection>, IPeripheral, IDoubleWordPeripheral
    {
        /// <summary> Register "registers.bit_fields" at 0x100 </summary>
        protected Registers_BitFieldsType Registers_BitFields;
        /// <summary> Register "registers.also_bit_fields" at 0x110 </summary>
        protected Registers_AlsoBitFieldsType Registers_AlsoBitFields;

        public DoubleWordRegisterCollection RegistersCollection { get; }

        public MyPeripheral()
        {
            RegistersCollection = new DoubleWordRegisterCollection(this);
            Registers_BitFields = new Registers_BitFieldsType(this);
            Registers_AlsoBitFields = new Registers_AlsoBitFieldsType(this);
            this.Init();
        }

        partial void Init();

        partial void Reset();

        void IPeripheral.Reset()
        {
            this.Reset();
            RegistersCollection.Reset();
        }

        uint IDoubleWordPeripheral.ReadDoubleWord(long offset)
        {
            return RegistersCollection.Read(offset);
        }

        void IDoubleWordPeripheral.WriteDoubleWord(long offset, uint value)
        {
            RegistersCollection.Write(offset, value);
        }

        public struct Registers_BitFieldsType
        {
            /// <summary> Field "first" at 0x0, width: 1 bits </summary>
            public IFlagRegisterField FIRST;
            /// <summary> Field "second" at 0x1, width: 5 bits </summary>
            public IValueRegisterField SECOND;

            public Registers_BitFieldsType(IProvidesRegisterCollection<DoubleWordRegisterCollection> parent)
            {
                parent.RegistersCollection.DefineRegister(0x100, 0x0, true)
                    .WithFlag(0, out FIRST, mode: FieldMode.Read, name: "FIRST")
                    .WithValueField(1, 5, out SECOND, mode: FieldMode.Read | FieldMode.WriteZeroToClear, name: "SECOND");
            }
        }

        public struct Registers_AlsoBitFieldsType
        {
            /// <summary> Field "first" at 0x0, width: 1 bits </summary>
            public IFlagRegisterField FIRST;

            public Registers_AlsoBitFieldsType(IProvidesRegisterCollection<DoubleWordRegisterCollection> parent)
            {
                parent.RegistersCollection.DefineRegister(0x110, 0x0, true)
                    .WithFlag(0, out FIRST, name: "FIRST");
            }
        }
    }
}
```

生成该文件后，可创建第二个文件 `MyPeripheral.cs`，从实现 `Init` 与 `Reset` 方法入手。
随后可引用各寄存器字段，例如在 `AttachCallbacks` 方法中附加回调，如下片段所示。
```csharp
using Antmicro.Renode.Core.Structure.Registers;
using Antmicro.Renode.Peripherals.Bus;
using Antmicro.Renode.Logging;

public partial class MyPeripheral
{
    partial void Init()
    {
        // Add you logic here

        // This is an example of custom logic, achieved by attaching callbacks to registers
        AttachCallbacks();
        this.Reset();
    }

    partial void Reset()
    {
        // Add your logic here

        secondVal = 0;
    }

    private void AttachCallbacks()
    {
        // Example of callbacks attached to a register, implementing behavioral logic
        this.Registers_BitFields.FIRST.ValueProviderCallback += (val) =>
        {
            this.Log(LogLevel.Debug, "Previous FIRST value: {0}", val);
            // Test low bit of "secondVal"
            return (secondVal & 1) == 1;
        };
        this.Registers_BitFields.SECOND.WriteCallback += (old_val, new_val) =>
        {
            secondVal = new_val + 1;
            this.Log(LogLevel.Debug, "second_val: {0} -> {1}", old_val, secondVal);
        };
    }

    private ulong secondVal;
}

```


```{note}
更多信息参见 [`peakrdl-renode` 的 README](https://github.com/renode/renode/blob/master/tools/PeakRDL-renode/README.md)
```
