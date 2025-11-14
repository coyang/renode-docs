# 将汇编代码加载至内存（Loading assembly to memory）

Renode 允许通过多种方式加载汇编代码：

* [LLVMAssembler](https://github.com/renode/renode/blob/791eec59cc66650893c0ff5dd3dc2909b7229bd5/tests/unit-tests/arm-ge-flag.robot#L25)，主要用于测试；
* {rsrc}`直接写入十六进制指令 <tests/unit-tests/riscv-custom-instructions.robot#L140>`，可用于自定义指令；
* 直接加载已编译的 ASM 代码（如下所述）。

```{note}
继续之前，建议阅读 [使用 GDB 调试](https://renode.readthedocs.io/en/latest/debugging/gdb.html)
与 [使用 VSCode 调试](https://renode.readthedocs.io/en/latest/debugging/vscode.html) 章节。
```

## 先决条件（Prerequisites）

需要安装目标架构的 GNU 工具链，例如 [RISC-V](https://github.com/riscv-collab/riscv-gnu-toolchain) 或 [ARM](https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain)。本文使用 `riscv64-unknown-elf-*` 工具（ARM 则使用 `arm-none-eabi-*`）。


## 将汇编代码编译为可执行文件

以一段简单的 RISC-V 汇编为例，演示对地址 `0x00064000` 的存取：

```asm
.globl _start
_start:
    li a0, 0x00064000
    li a2, 0x5
    sw zero, (a0)
    lw a4, (a0)
    sw a2, (a0)
    lw a4, (a0)
loop:
    j loop
```

使用 GNU 工具链的 `as` 与 `ld` 编译：

```
riscv64-unknown-elf-as -march=rv64imac_zba_zbb asm.s -o asm.o
riscv64-unknown-elf-ld asm.o -o asm.elf
```

配合如下简单的 `asm.resc` 脚本与平台：
```
using sysbus
machine LoadPlatformDescriptionFromString
"""
cpu: CPU.RiscV64 @ sysbus
    cpuType: "rv64imac_zba_zbb"
    privilegedArchitecture: PrivilegedArchitecture.Priv1_10
    timeProvider: empty

dram: Memory.MappedMemory @ sysbus 0x00
    size: 0x06400000
"""
machine StartGdbServer 3333
sysbus LoadELF @asm.elf
```

注意，平台中的 CPU 类型与型号需与编译的 ASM 代码匹配。此处模型为 `CPU.RiscV64`，`cpuType` 为 `rv64imac_zba_zbb`。
更多详情参见 [配置 RISC-V CPU](https://renode.readthedocs.io/en/latest/basic/configuring-a-risc-v-cpu.html)。

使用该 `.resc` 文件启动 Renode：

```
$ renode asm.resc
(monitor) i $CWD/test.resc
(machine-0) 
```

随后在另一终端使用目标架构的 GDB：

```
$ riscv64-unknown-elf-gdb asm.elf
```

在 GDB 中连接 Renode 的 GDB 服务器：

```
(gdb) target remote :3333
Remote debugging using :3333
0x00000000000100b0 in _start ()
```

建议使用 GDB 的 TUI 显示汇编与寄存器视图：

```
(gdb) tui enable
(gdb) layout asm
(gdb) layout regs
```

现在你可查看寄存器与汇编源码。
逐条执行使用 `si`。

```
┌─Register group: general────────────────────────────────────────────────────────────────────────────────────┐
│zero           0x0      0                             ra             0x0      0x0                           │
│sp             0x0      0x0                           gp             0x0      0x0                           │
│tp             0x0      0x0                           t0             0x0      0                             │
│t1             0x0      0                             t2             0x0      0                             │
│fp             0x0      0x0                           s1             0x0      0                             │
│a0             0x0      0                             a1             0x0      0                             │
│a2             0x0      0                             a3             0x0      0                             │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
│  >0x100b0 <_start>        lui     a0,0x64                                                                  │
│   0x100b4 <_start+4>      li      a2,5                                                                     │
│   0x100b6 <_start+6>      sw      zero,0(a0)                                                               │
│   0x100ba <_start+10>     lw      a4,0(a0)                                                                 │
│   0x100bc <_start+12>     sw      a2,0(a0)                                                                 │
│   0x100be <_start+14>     lw      a4,0(a0)                                                                 │
│   0x100c0 <loop>          j       0x100c0 <loop>                                                           │
│   0x100c2                 unimp                                                                            │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
remote Thread 1 (asm) In: _start                                                            L??   PC: 0x100b0 
(gdb) 
```

注意，部分指令为伪指令（pseudoinstructions），
你编写的源码与 GDB 中的汇编视图可能不完全一致。
LLVMAssembler 与 GNU as 生成的指令也可能存在差异。

## 调试 tlib

```{note}
请确保以调试标志编译并启动 Renode（`build.sh -d`、`renode -d`）！
```

Renode 还提供查看指令翻译过程的选项。这里使用 VSCode：

启动 Renode 并附加 GDB 后，切换至 VSCode，定位到 `src/Infrastructure/src/Emulator/Cores/tlib/arch/riscv/translate.c`，
在 `case OPC_RISC_LUI:` 之前设置断点，并使用提供的 `(gdb) Tlib Attach` 启动脚本。

搜索 Renode 进程（通常为 `mono` 或 `dotnet` 类型），附加到该进程（可能需提升至 root 权限；
无 root 调试可参考 [YAMA 的 ptrace_scope](https://www.kernel.org/doc/html/latest/admin-guide/LSM/Yama.html#ptrace-scope)）。 

随后在 GDB 中执行 `si`，VSCode 应停在之前设置的断点处。
