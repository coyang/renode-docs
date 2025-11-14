# Monitor 与脚本语法（Monitor and script syntax）

Monitor 是 Renode 的命令行界面（CLI）。
它允许你通过大量内置功能与 Renode 交互并控制仿真。
这些功能可访问仿真对象，如外设（peripherals）、machines 与外部连接器。

```{note}
如需了解 Monitor 与其基础用法，请参阅 {doc}`../introduction/using` 章节。
```

通常，Renode 中的命令逐行执行，参数需以空格分隔。
你可以通过 Python 进一步扩展可用功能（示例见 [monitor.py](https://github.com/renode/renode/blob/master/scripts/monitor.py)，如何使用 Python 扩展 Renode 见 {doc}`using-python`）。

## 使用内置命令

Renode 提供数十个内置命令。
在 Monitor 中使用 `help` 命令可查看带说明的完整命令列表。
如需某个命令的详细信息，使用 `help <command>`，例如：

```
help start
```

## 访问仿真对象

要访问 machine 的仿真对象（例如外设）可用的命令，你可以输入对象名称并按两次 Tab 激活自动补全。

仿真对象组织为层级结构，其中 `sysbus` 是 machine 上所有外设的根。
如果要访问名为 `uart` 的 UART 外设，需要使用 `sysbus.uart`。
可以使用 `using` 命令设置默认前缀，例如 `using sysbus` 允许直接引用 UART：

```
uart
```

你会发现 `using sysbus` 在多数随 Renode 提供的脚本中都有使用。

将仿真对象名称作为命令输入，会返回其可用方法、属性与字段的完整列表。
列表中包含方法是否返回值、接受的数据类型以及用法说明：

```none
(machine-0) uart
The following methods are available:
 - Void AddLineHook (String contains, String pythonScript)
 - Void CloseFileBackend (String path)
 - Void CreateFileBackend (String path, Boolean immediateFlush = False)
 - Void DebugLog (String message)
 - String DumpHistoryBuffer (Int32 limit = 0)
 - Endianess GetEndianness (Endianess? defaultEndianness = null)
 - IEnumerable<tuple<string,< span="">IGPIO>> GetGPIOs ()</tuple<string,<>
...
Usage:
 sysbus.uart MethodName param1 param2 ...
The following properties are available:
 - UInt32 BaudRate
     available for 'get'
 - Parity ParityBit
     available for 'get'
 - Int64 Size
     available for 'get'
 - Bits StopBits
     available for 'get'
Usage:
 - get: sysbus.uart PropertyName
 - set: sysbus.uart PropertyName Value
```

如需查看对象的某个方法的参数，只需提供对象与方法名称：

```none
(machine-0) uart WriteWordUsingByte
The following methods are available:
 - Void WriteWordUsingByte (Int64 address, UInt16 value)
Usage:
 sysbus.uart MethodName param1 param2 ...
```

请注意，如果某方法不需要参数，提供其名称即会调用它：

```none
(machine-0) machine GetTimeSourceInfo
Elapsed Virtual Time: 00:00:00.000000
Elapsed Host Time: 00:00:00.000000
Current load: NaN
...
```

许多命令在使用时需要在命令后指定参数：

```none
using sysbus
```

## 访问对象的属性

Renode 中的对象可根据类型访问不同的方法、属性、字段与索引器（indexers）。
要访问外设的参数，需要遵循以下语法：

```none
(machine) registrationPoint.peripheral MethodName param1 param2
```

要从注册在 `sysbus` 上的 `uart` 外设读取偏移 0 的字节值，输入：

```none
(machine-0) sysbus.uart ReadByte 0
```

Renode 允许读取与设置对象的属性值。
如果未在命令末尾指定值，则返回当前值。
如需设置值，需要在末尾提供正确的命令与值。

例如，将 `CyclesPerInstruction` 属性设为 `0x000002`，使用：

```none
(machine-0) cpu CyclesPerInstruction 0x000002
```

要读取该新设置的属性值，使用：

```none
(Mi-V) cpu CyclesPerInstruction
0x00000002
```

设置索引器与设置属性类似，主要区别是参数需放在方括号中：

```none
(machine-0) machine IndexerName [param1 param2 ...] Value
```

要获取索引器的值，使用：

```none
(machine-0) machine IndexerName [param1 param2 ...]
```

仿真对象的最后一种属性类型是字段（field）。
其值的访问方式与属性相同：

```none
(machine-0) machine SystemBusName
sysbus
```

## 使用反引号进行命令替换

Monitor 允许将一个命令的输出作为另一个命令的参数。
可通过将命令置于反引号（`` ` ``）中实现，类似于类 Unix shell 的做法。

反引号内的命令会先执行，其输出随后作为外部命令的参数使用。
例如，可通过以下命令根据 CPU 当前的程序计数器（`PC`）查找符号：

```none
(machine-0) sysbus FindSymbolAt `cpu PC`
```

此处会先执行 `cpu PC`，其输出（当前程序计数器值）随后传给 `sysbus FindSymbolAt` 命令。

## 操作可枚举属性

部分外设和属性是可枚举的，即它们可以包含多个元素。
典型例子是由多个核心组成的 CPU 集群。
可以使用 `ForEach` 与 `Select` 命令一次性对集合中的所有元素进行操作。

`ForEach` 命令允许对集合中的每个元素执行某个操作。
例如，暂停 `cluster0` 中的所有核心：

```none
(machine-0) cluster0 ForEach IsHalted true
```

另一方面，`Select` 命令允许对集合中的每个元素进行变换。
例如，获取集群中每个核心的 X0 寄存器值：

```none
(machine-0) cluster0 Select GetRegister "X0"
[
0xaaaac4db0770, 0xffff795b42148000, 0x5, 0x5,
]
```

或者，以十进制字符串列表形式获取某闪存的 `SFDPSignature`：

```none
(machine-0) qspi.spiFlash SFDPSignature Select ToString "d"
[
83, 70, 68, 80, 6, 1, 0, 255, 255, 255,
255, 255, 255, 255, 255, 255,
]
```

## 支持的数据类型

Monitor 支持多种数据类型：

```{list-table} Monitor 支持的数据类型
:header-rows: 1
:widths: 50 50
* - 数据类型名称
  - 示例
* - comment
  - #comment 或 :comment
* - integer
  - 1
* - float
  - 1.1
* - hexadecimal
  - 0xfffff000
* - strings
  - "string"
* - range
  - <0xdefg, 0xefgh>
* - relative range
  - <0x6 0x2>
* - index
  - [0]
* - path
  - @path/to/file 或 @path\ with\ spaces
* - logical values
  - true 或 false（不区分大小写）
* - variables and macros
  - $var
* - enum
  - Literal
```

```{note}
你可以将 `path` 参数传给接受 `strings` 的函数，它会被转换为 `string`。
请注意，额外的文件名自动补全仅在 `@` 符号之后可用。
```

## Monitor 变量类型

在 Monitor 中创建单行变量有三种方式：

* `$var="hello"`,
* `$var?="hello"`,
* `set var "hello"`.

`$var=` 与 `$var?=` 的区别在于后者在变量未设置时表示默认值。
Monitor 也支持以下语法创建多行变量：

```none
set var """
"hello"
"""
```

````{note}
在加载脚本时，多行变量的语法略有不同，`"""` 标记置于首行之后：

```none
set var
"""
"hello"
"""
```
````

Renode 中的变量具有上下文性，即各 machine 可以拥有同名但不同的变量。
你可以通过完整路径访问它们。
在 `machine-0` 的 machine 上下文中创建变量，使用：

```none
(machine-0) $machine_0.var
```

也可以使用 `global` 前缀创建全局变量：

```none
(monitor) $global.CWD
```

多数情况下，变量的短名称（不带上下文前缀）即可访问。

Monitor 提供两个特殊变量：`$ORIGIN` 与 `$CWD`。

Renode 还提供宏（macro）作为另一类变量，它们允许封装脚本片段并便捷执行。
使用 `macro` 命令可定义新宏，指定名称与要执行的命令：

```none
macro newMacro
> sysbus LoadELF $bin
```

可使用 Monitor 的多行语法创建多行宏。
随后使用 `runMacro` 命令执行新创建的宏：

```none
runMacro $newMacro
```

许多 Renode 示例脚本中都定义了 `$reset` 宏。
该宏会在用户或仿真逻辑调用 `machine Reset` 方法时使用。

## 文件路径

每个 Renode 项目通常需要提供组件的文件路径。
绝大多数场景使用 `@` 符号，它表示文件路径并激活自动补全：

```none
include @/path/to/platform.repl
```

在解析路径时，Renode 会根据内部 `path` 配置在若干位置查找。
默认：

* 首先检查 Renode 根目录；
* 若根目录未找到，则检查当前工作目录。

可在 Monitor 中使用 `path` 命令查看并修改路径配置。

也可以将路径作为 `"string"` 传入，但此时自动补全不可用。

```{note}
Renode 中可使用绝对路径或相对当前目录的路径。
```

### 相对路径

如果要表达相对于当前执行的 Renode 脚本（.resc）的路径，可使用 `$ORIGIN` 变量：

```none
include $ORIGIN/my_subscript.resc
```

用法示例参见 [fomu 脚本](https://github.com/renode/renode/blob/8ae7fdfc6cbe7b01952a8b2d4517d14aff7a297e/scripts/complex/fomu/renode_etherbone_fomu.resc#L5)。

```{note}
不要在基于 `$ORIGIN` 的路径开头使用 `@`。
```

请注意，`$ORIGIN` 变量仅在脚本中可用——在 Monitor 的交互式环境中不可用。

在 Monitor 中，可以使用特殊的 `$CWD` 变量来提供相对于当前工作目录的路径：

```none
(machine-0) include $CWD/my_script.resc
```

```{note}
基于 `$CWD` 的路径开头不使用 `@`。
```

```{note}
在 Robot 文件中，还可以使用另一个变量：`${CURDIR}`。
它由 Robot Framework 层处理与解析，与 Renode 无关。
以 `${CURDIR}` 开头的路径相对于 Robot 文件所在位置。

用法示例参见 [LSM9DS1 测试](https://github.com/renode/renode/blob/8ae7fdfc6cbe7b01952a8b2d4517d14aff7a297e/tests/peripherals/LSM9DS1.robot#L24)。

基于 ``${CURDIR}`` 的路径需要加上 ``@`` 前缀。
由于其在 Robot Framework 层解析，对于 Renode 来说，它与用户提供的任意路径并无区别。

关于使用 Renode 进行测试的更多信息，参阅 [相关章节](../introduction/testing.md)。
```

(renode-script-syntax)=
## Renode 脚本语法

许多 Renode 项目会多次使用相同的平台与命令。
通过使用 `.resc` 文件（Renode 脚本）可显著加速该流程。
`.resc` 文件的语法与 Monitor 相同。

加载 Renode 脚本，请使用 `include` 或 `i` 命令：

```none
include @/path/to/script.resc
```

```{note}
可以使用 `start` 替代 `include` 来立即启动仿真。
```

`.resc` 文件的语法可通过 Renode 的众多内置脚本之一来说明，例如 [Nordic Semiconductor NRF52840 脚本](https://github.com/renode/renode/blob/master/scripts/single-node/nrf52840.resc)；我们将逐行进行讲解：

```none
:name: nRF52840
:description: This script runs Zephyr Shell demo on NRF52840.

using sysbus

mach create
machine LoadPlatformDescription @platforms/cpus/nrf52840.repl

$bin?=@https://dl.antmicro.com/projects/renode/renode-nrf52840-zephyr_shell_module.elf-gf8d05cf-s_1310072-c00fbffd6b65c6238877c4fe52e8228c2a38bf1f

showAnalyzer uart0

macro reset
"""
    sysbus LoadELF $bin
"""
runMacro $reset
```

前两行是注释，不会被 Monitor 解析：

```none
:name: nRF52840
:description: This script runs Zephyr Shell demo on NRF52840.
```

接下来使用 `using` 命令以在引用外设时省略前缀。
`using sysbus` 使你可以用 `cpu` 来引用 CPU 设备，而不是 `sysbus.cpu`：

```none
using sysbus
```

然后，创建一台新机器：

```none
mach create
```

从 `.repl` 文件加载平台描述：

```none
machine LoadPlatformDescription @platforms/cpus/nrf52840.repl
```

现在，加载一个示例 shell 二进制：

```none
$bin?=@https://dl.antmicro.com/projects/renode/renode-nrf52840-zephyr_shell_module.elf-gf8d05cf-s_1310072-c00fbffd6b65c6238877c4fe52e8228c2a38bf1f
```

接着，为 `uart0` 设置 UART 分析器：

```none
showAnalyzer uart0
```

脚本的下一个元素是宏，它会在每次机器复位时执行。

在 `.resc` 中创建宏需要用 `"""`（三重双引号）包裹宏代码。
宏内容不必缩进四个空格，但我们常这样做以增强可读性。

下方的宏会加载之前指定的 ELF 文件：

```none
    sysbus LoadELF $bin
```

最后，调用该宏以运行它，因为它只有在被显式调用后才会执行：

```none
runMacro $reset
```
