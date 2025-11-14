# 配置 RISC-V CPU

在 Renode 支持的架构中，RISC-V 是最为重要的之一。
Renode 支持 RISC-V 的 32 位与 64 位版本、多个版本的特权架构（Privileged Architecture）以及广泛的扩展集。

Renode 支持的常见基础 ISA 集包括：

- RV32/64I Base (`I`)
- Integer Multiplication and Division (`M`)
- Atomic Instructions (`A`)
- Single-Precision Floating-Point (`F`)
- Double-Precision Floating-Point (`D`)
- Control and Status Register Instructions (`Zicsr`)
- Instruction-Fetch Fence (`Zifencei`)

以上集合构成 `G` 集。

Renode 还支持多种 ISA 扩展，例如：

- Compressed Instructions (`C`)
- Vector Operations (`V`)
- Bit-manipulation
  - Address generation instructions (`Zba`)
  - Basic bit-manipulation (`Zbb`)
  - Carry-less multiplication (`Zbc`)
  - Single-bit instructions (`Zbs`)
- Half-Precision Floating-Point (`Zfh`)
- Atomic Compare-and-Swap (CAS) (`Zacas`)
- PMP Enhancements for memory access and execution prevention in Machine mode (`Smepmp`)

最后，Renode 也支持自定义的非标准指令集。
其中一些可像其他指令集一样选择（如 `Xandes`），另一些则直接在其对应的核类中定义（如 `CV32E40P`）。

要在仿真中定义 RISC-V 核，需要编辑 Renode 平台文件（.repl），为 CPU 添加一个节点。

## 选择特定 ISA 变体

首先在 .repl 文件中添加 `CPU.RiscV32` 或 `CPU.RiscV64`：
```
cpu: CPU.RiscV32 @ sysbus
```
随后使用 `cpuType` 参数指定 ISA 及所需扩展。

根据架构位宽以 "rv32" 或 "rv64" 开头，后接启用的 ISA 集列表。
名称长度超过一个字符的扩展需使用下划线分隔。

For example:
```
cpu: CPU.RiscV32 @ sysbus
  cpuType: "rv32imaf_zicsr_zifencei"
```
这表示一个 32 位 RISC-V，包含基础指令集（I）、整数乘除（M）、原子指令（A）、单精度浮点（F）、CSR 指令（Zicsr）以及取指栅栏（Zifencei）。

## 自定义 CPU

在 .repl 文件中创建 CPU 时可传递一些额外参数。
这些参数均为可选。

- `timeProvider` - 设置作为 CPU 时间提供者的外设，用于填充 `time` CSR。通常提供 `clint` 中断控制器的实例
- `privilegedArchitecture` - 选择 CPU 遵循的特权架构版本。默认 1.11。可选值：
  - `PrivilegedArchitecture.Priv1_09`
  - `PrivilegedArchitecture.Priv1_10`
  - `PrivilegedArchitecture.Priv1_11`
  - `PrivilegedArchitecture.Priv1_12` - 目前对 v1.12 的支持处于实验阶段，尚未完整实现。
- `endianness` - 指定 CPU 的大小端，默认小端
- `nmiVectorAddress` 和 `nmiVectorLength` - 允许自定义不可屏蔽中断向量（CPU 支持时）
- `allowUnalignedAccesses` - 定义软件进行非对齐内存访问时是否抛出异常。默认 `false`
- `interruptMode` - 允许强制中断处理模式。默认自动。可用模式：
  - Auto (0) - Checks `mtvec`'s LSB to detect the mode
  - Direct (1) - All exceptions set `PC` to `mtvec`'s `BASE` value
  - Vectored (2) - Asynchronous interrupts set `PC` to `mtvec`'s `BASE + 4 * cause`
- `privilegeLevels` - 指定 CPU 实现的特权级。默认包含 Machine、Supervisor 与 User 模式。可选值：
  - `PrivilegeLevels.Machine`
  - `PrivilegeLevels.MachineUser`
  - `PrivilegeLevels.MachineSupervisorUser`

## 添加自定义 RISC-V 指令

RISC-V 的一大特性是可定制性，亦包括非标准指令。

在 Renode 中可通过多种方式向 RISC-V CPU 添加自定义指令。

它们围绕两个参数：
- Pattern - 位模式，指定匹配哪些指令以执行自定义处理器。字符 `1` 与 `0` 表示该位需设定的值，其他任何字符表示“任意值”。模式长度须为 64、32 或 16 个字符。
- Handler - 当模式匹配时执行的代码

### Python

可使用 {ref}`Python 脚本 <python-riscv>` 处理自定义指令，通过 RISC-V CPU 上的 `InstallCustomInstructionHandlerFromString` 或 `InstallCustomInstructionHandlerFromFile` 方法。

For example:
```
sysbus.cpu InstallCustomInstructionHandlerFromString "10110011100011110000111110000010" "cpu.DebugLog('custom instruction executed!')"
```
Python 脚本可访问 `instruction` 变量，其中包含被调用指令的操作码。

### C#

可通过 `InstallCustomInstruction` 方法使用 C# 函数处理自定义指令。其使用相同的模式参数，处理器参数类型为 `Action<UInt64>`。

```csharp
public class MyCustomRiscV : RiscV32
{
    public MyCustomRiscV(IMachine machine, IRiscVTimeProvider timeProvider = null, uint hartId = 0,
                    PrivilegedArchitecture privilegedArchitecture = PrivilegedArchitecture.Priv1_11,
                    Endianess endianness = Endianess.LittleEndian, string cpuType = "rv32imfc_zicsr_zifencei")
      : base(machine, cpuType, timeProvider, hartId, privilegedArchitecture, endianness, allowUnalignedAccesses : true)
    {
      // As mentioned, the pattern arguments takes a 16, 32, or 64 character long string.
      // Characters 0 and 1 specify the bits that should be set,
      // while all other characters mean that given bit can be either 1 or 0.
      // In this case we use F for the Imm field, B for rs1, and D for rD to make the pattern more readable
      //
      // FFFFFFFFFFFFBBBBB100DDDDD0001011
      //      |        |       +-- [ 7:11] - rD
      //      |        +---------- [15:19] - rs1
      //      +------------------- [20:31] - Imm
      //
      // We could've used "-----------------100-----0001011" as the pattern and it'd mean the same thing,
      // but suddenly it's not so clear where the different fields are inside the opcode we're matching.
      InstallCustomInstruction(pattern: "FFFFFFFFFFFFBBBBB100DDDDD0001011", handler: opcode =>
      {
        this.Log(LogLevel.Noisy, "(p.lbu rD, Imm(rs1!)) at PC={0:X}", PC.RawValue);
        // rD = Zext(Mem8(rs1))
        var rD = (int)BitHelper.GetValue(opcode, 7, 5); // Extract value from opcode starting at bit 7 and length of 5
        var rs1 = (int)BitHelper.GetValue(opcode, 15, 5); // Extract value from opcode starting at bit 15 and length of 5
        var rs1Value = (long)GetRegisterUnsafe(rs1).RawValue;
        SetRegisterUnsafe(rD, ReadByteFromBus((ulong)rs1Value));

        // rs1 += Imm[11:0]
        var imm = (int)BitHelper.SignExtend((uint)BitHelper.GetValue(opcode, 20, 12), 12); // Extract value from opcode starting at bit 20 and length of 12
                                                                                           // and sign-extend it to full int
        SetRegisterUnsafe(rs1, (ulong)(rs1Value + imm));
      });
    }
}
```


### Verilated 自定义功能单元（CFU）

在 Renode 中，每个 RISC-V 核最多可连接 4 个 CFU。

使用 Cosimulation Library 编译 CFU（参见 [示例 CFU 项目](https://github.com/antmicro/renode-verilator-integration/blob/master/samples/cfu_mnv2/README.md)）后，可将 CFU 附加到 CPU。

在 .repl 中添加：
```
cfu0: CoSimulated.CoSimulatedCFU @ cpu 0
```
在 .resc 中添加：
```
cpu.cfu0 SimulationFilePathLinux @<PATH_TO_COMPILED_CFU_BINARY>
```

若在 Windows（而非 Linux）上，必须使用 `SimulationFilePathWindows`；在 macOS 上则使用 `SimulationFilePathMacOS`。
引用 CFU 的指令将被转发至 Verilated CFU。

所有 CFU 指令遵循如下模式：`FFFFFFFAAAAABBBBBIIICCCCCNN01011`
- `N` - 指令调用所转发的 CFU 编号
- `C` - 放置结果值的寄存器
- `I`, `F` - 功能 ID。传递给 CFU 的最终 ID 为 `FFFFFFFIII`
- `B` - 源寄存器 1，其值将被读取并传入 CFU
- `A` - 源寄存器 2，同上

## 添加自定义 RISC-V 控制与状态寄存器（CSR）

与自定义指令类似，你也可以定义自定义 CSR。

### Python

使用 {ref}`Python 脚本 <python-riscv>` 处理自定义 CSR，可使用 `RegisterCSRHandlerFromString` 与 `RegisterCSRHandlerFromFile`。
第一个参数为 CSR ID，第二个参数为处理脚本。

脚本将接收 `request` 变量，其中包含 `isRead`、`isWrite` 与 `value` 字段。

```python
if request.isRead: # If the CPU tries to read your CSR, isRead will be True
    cpu.DebugLog('CSR read!')
elif request.isWrite: # Otherwise isWrite will be True and value will contain the value being written
    cpu.DebugLog('CSR written: {}!'.format(hex(request.value)))
```

### C#

使用 C# 函数处理自定义 CSR 可使用 `RegisterCSR` 方法。
同样以 ID 作为第一个参数，随后依次传入读处理器与写处理器。

以下为前述自定义 RISC-V CPU 添加一个自定义 CSR 的示例：每次读取将返回随机值。

```csharp
public class MyCustomRiscV : RiscV32
{
    public MyCustomRiscV(IMachine machine, IRiscVTimeProvider timeProvider = null, uint hartId = 0,
                    PrivilegedArchitecture privilegedArchitecture = PrivilegedArchitecture.Priv1_11,
                    Endianess endianness = Endianess.LittleEndian, string cpuType = "rv32imfc_zicsr_zifencei")
      : base(machine, cpuType, timeProvider, hartId, privilegedArchitecture, endianness, allowUnalignedAccesses : true)
    {
      this.random = EmulationManager.Instance.CurrentEmulation.RandomGenerator;

      InstallCustomInstruction(pattern: "FFFFFFFFFFFFBBBBB100DDDDD0001011", handler: opcode =>
      {
        // Custom Instruction implementation from before
      });

      RegisterCSR(
        (ulong)CustomCSR.Rnd,
        () => (ulong)random.Next(),           // Read handler
        value => { /* Ignore all writes */ }, // Write handler
        name: "RND"                           // Optionally add a name of your CSR
      );
    }

    private readonly PseudorandomNumberGenerator random;

// 创建枚举并非必须，但更清晰，
// 且允许为原本任意的 CSR ID 命名
    private enum CustomCSR : ulong
    {
      Rnd = 0xfc0,
    }
}
```
