# 在 Renode 中使用 Python

Renode 提供多种 Python 集成方式，可在内部或外部进行扩展。
为避免混淆，需区分如下：

* 内置 IronPython 集成（Python 2 在 Renode 内运行），本章重点
* 外部 [pyrenode](https://github.com/antmicro/pyrenode) 集成（Python 3 包装器，使用 RPC 调用 Renode/执行 Robot 关键字）
* 外部（NEW!）[pyrenode3](https://github.com/antmicro/pyrenode3) 集成（新的原生 CLR 绑定，本质为针对整个 Renode 的 Python 3 包装器，稳定后将替代较旧的 pyrenode）

本章聚焦内置 IronPython 集成，即在 Renode 内使用 Python，因此你将看到 Python 2 语法与旧式 `print` 语句。
后续内部（Iron）Python 集成将迁移至 IronPython3，或改用 `pyrenode3` 的同类机制。

同时将补充 `pyrenode3` 的配套文档。

借助 IronPython 集成，你可在运行时使用 Python 完成：对 UART 行的响应、用户状态变化、外设访问、内存中出现某值等。

Python 提供真实的编程语言语法，包括流程控制结构、循环等。

Python 还可通过上下文特定的变量名访问仿真组件。
相关变量在对应小节中说明。
它们充当脚本与 Renode 其余部分之间的 API。

## 在 Monitor 中直接执行 Python

可在 Renode Monitor 中使用 `python` 命令直接执行 Python 代码：

```none
(monitor) python [ py ]
```

也可使用 `include` 命令加载现有 `.py` 文件：

```none
(monitor) include @path/to/file.py
```

### 扩展上下文（Extended context）

以此方式运行的脚本可访问以下附加变量：

```{list-table} Custom variables in Monitor
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - `monitor`, `self`
  - The Monitor instance, e.g. allows for getting current machine with `monitor.Machine`
* - `externals`
  - Accessor object for external emulation elements 
* - `variables`
  - Accessor object for Monitor variables
```

Monitor 实例是 C# 对象，提供当前选择机器等上下文，因此可用表达式 `monitor.Machine['sysbus.uart0']` 访问机器中的 `uart0` 外设。

访问器对象既可作为对象使用，也可类似字典进行索引，即 `variables.foo` 与 `variables['foo']` 等价，且索引语法可接受任意字符串。

此外，作用域在不同执行间共享，因而对作用域的任何修改（如定义的函数或变量）都会在后续 Python 脚本执行中保留。

### 在 Monitor 中提供多行脚本

要在 Monitor 或 `.resc` 文件中提供多行 Python 脚本，使用如下写法：

```none
(monitor) set my_script """
> print "Hello"
> print "This is a multiline Python script"
> if 0 > 1:
>    print "This will not be printed"
> """
(monitor) python $my_script
```

使用 Python 的 `print` 命令会在 Monitor 输出文本：

```none
(monitor) python "print 'Hello'"
Hello
```

### 用 Python 创建 Monitor 命令

在 Monitor 中运行 `python` 命令会立即执行提供的代码。
也可以用这些 Python 脚本定义供后续使用的函数。

这些函数可在后续 `python` 调用中执行；遵循特定命名约定，还可直接向 Monitor 暴露。

若定义的函数名以 `mc_` 前缀开头，它将作为新的 Monitor 命令可用，并去掉该前缀。

例如，考虑以下 Python 定义：

```python
def mc_sleep(time):
    sleep(float(time))
```

在 Renode 中执行后，该定义会在 Monitor 中提供 `sleep` 命令：

```none
(monitor) sleep 5
```

少量预定义的 Python 命令可参见 [monitor.py](https://github.com/renode/renode/blob/master/scripts/monitor.py)。

## 在平台描述中使用 Python 外设

可在平台描述的 `.repl` 文件中使用 Python。
Renode 中的若干平台（如 [Zynq 7000](https://github.com/renode/renode/blob/master/platforms/cpus/zynq-7000.repl#L71-L124)）使用 Python 外设实现简易逻辑。
Python 外设最常见的用途是模拟软件所需但尚未完整实现的某些模块。

要创建 Python 外设，需要指定若干变量：

```none
variableName: Python.PythonPeripheral @ sysbus 0x7000F410
    size: 0x4
    initable: false
    script: "request.value = 0x60000"
```

定义 Python 外设时，可指定以下变量：

```{list-table} Request variable fields
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - size
  - Size of the peripheral as a hexadecimal value
* - initable
  - If `true` the peripheral can be initialized and executes code from the ``isInit`` section
* - script
  - Python script you want to execute (exclusive with ``filename``)
* - filename
  - Path to a Python script file implementing the peripheral's logic (exclusive with ``script``)
```

在编写 Python 外设时，可访问描述当前事务的 `request` 变量。

Renode 中的 `request` 变量提供以下字段：

```{list-table} Request variable fields
:header-rows: 1

* - Field name
  - Description
* - isInit
  - Is `true` during construction of the peripheral if it's marked as "initable"
* - isRead
  - Is `true` when the CPU is trying to read from a peripheral
* - isWrite
  - Is `true` when the CPU is trying to write to a peripheral
* - value
  - When `isWrite == true`, this is the value to be written, when `isRead == true` this is the return value
* - offset
  - Offset within the peripheral
* - type
  - Width of the access (8bit, 16bit, 32bit)
```

```{note}
当外设标记为可初始化且正被初始化时，变量 `isInit` 为 `true`。它有助于初始化外设的内部状态。
```

主线 Renode 中的 Python 外设示例见 [repeater.py](https://github.com/renode/renode/blob/master/scripts/pydev/repeater.py)，其返回软件写入的相同值：

```python
if request.isInit:
    lastVal = 0
elif request.isRead:
    request.value = lastVal
elif request.isWrite:
    lastVal = request.value

self.NoisyLog("%s on REPEATER at 0x%x, value 0x%x" % (str(request.type), request.offset, request.value))
```

Python 外设中还可使用其他变量：

```{list-table} Other Python peripherals variables
:header-rows: 1
:widths: 25 75

* - Field name
  - Description
* - self
  - The peripheral itself
* - size
  - Size of the peripheral as a hexadecimal value
```

## Renode 中的 Python 钩子（hooks）

Renode 中有多种类型的钩子，可在满足指定条件时执行代码（如 Python 脚本）。
不同钩子提供不同功能，单个项目中可混用多种钩子。
钩子类型包括：

- {ref}`UART hooks,<uart-hooks>`
- {ref}`CPU hooks.<cpu-hooks>`
- {ref}`system bus hooks,<system-bus-hooks>`
- {ref}`watchpoint hooks,<watchpoint-hooks>`
- {ref}`packet interception hooks,<packet-interception-hooks>`
- {ref}`user state hooks,<user-state-hooks>`

(uart-hooks)=

### UART 钩子

UART 钩子允许你在特定字符或子串出现在 UART 上时编写响应逻辑。

Renode 中的 UART 钩子可访问以下变量：

```{list-table} UART hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - line
  - Current line matching the searched string
* - uart
  - UART object that produced the line
* - self
  - Alias for `uart`
```

你需要指定要在 UART 输出中搜索的字符串，以及当该子串出现时将执行的 Python 脚本：

```none
(machine) uart AddLineHook "searched value" "print 'Found the %s string' % line"
```

```{note}
需使用与你用例匹配的 UART 名称。
```

(cpu-hooks)=

### CPU 钩子

CPU 钩子允许你在代码执行达到特定阶段时编写响应逻辑。
钩子可在执行块的开始、结束或程序中任意指定位置触发。
CPU 钩子也可响应中断，在中断开始或结束时触发，或当 CPU 进入/退出 WFI（“Wait-For-Interrupt”）状态时触发。

Renode 中的所有 CPU 钩子可访问以下变量：

```{list-table} CPU hooks common variables:
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - machine
  - Current machine, allows you to access other components and peripherals
* - self
  - CPU executing the current block
```

特定钩子可拥有附加变量：

```{list-table} CPU block hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - pc
  - Program counter of the current block
* - size
  - Size of the block as the number of instructions
* - cpu
  - Alias for `self`
```

```{list-table} CPU interrupt hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - exceptionIndex
  - Exception index delivered to the CPU
```

```{list-table} CPU Wait-For-Interrupt hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - isInWfi
  - Whether the CPU is in WFI when executing the hook
```

使用 CPU 钩子时，需要指定要附加钩子的 `cpu` 并选定方法。
创建在中断开始时触发的钩子：

```none
(machine) cpu AddHookAtInterruptBegin "print 'Interrupt has started'"
```

创建在中断结束时触发的钩子：

```none
(machine) cpu AddHookAtInterruptEnd "print 'Interrupt has ended'"
```

创建在 CPU 进入或退出 “Wait-For-Interrupt” 状态时触发的钩子：

```none
(machine) cpu AddHookAtWfiStateChange "print 'Entered/Exited WFI'"
```

```{note}
WFI 状态可由多种 CPU 指令触发，具体取决于架构。例如在 Arm 上，`WFI` 与 `WFE` 指令均可进入该状态。
```

创建在执行块开始时触发的钩子：

```none
(machine) cpu SetHookAtBlockBegin "print 'Execution of a code block has started'"
```

创建在执行块结束时触发的钩子：

```none
(machine) cpu SetHookAtBlockEnd "print 'Execution of a code block has ended'"
```

还可为程序中任意指定位置创建钩子：

```none
cpu AddHook 0x60000000 "print 'You have reached a hook'"
```

甚至可将前述命令组合，给某符号添加钩子：

```none
cpu AddHook `sysbus GetSymbolAddress "main"` "print 'You have reached the main function'"
```

或者你可以使用：

```none
cpu AddSymbolHook "main" "print 'You have reached the main function'"
```

用于设置“跟随”符号的钩子，并在符号加载到不同地址时设置附加钩子。该特性适用于运行时自重定位的软件。

(os-aware-modes)=

### 操作系统感知模式（OS-aware modes）

操作系统感知模式利用特定 OS 行为提升仿真性能并改善使用体验。

```{list-table} OS-aware modes
:header-rows: 1
:widths: 10 45 45

* - Mode
  - U-Boot mode
  - Zephyr mode
* - Features
  - Skips busy loop in `_udelay`, automatically reloads symbols after U-Boot relocates.
  - Skips busy loop in `z_impl_k_busy_wait`
* - How to enable?
  - `cpu EnableUbootMode`
  - `cpu EnableZephyrMode`
```

(system-bus-hooks)=

### 系统总线钩子（System bus hooks）

系统总线钩子允许你在外设发生读写访问事件时编写响应逻辑。
该钩子可访问外设，并可限定仅对特定外设生效。

Renode 中的系统总线钩子可访问以下变量：

```{list-table} System bus hooks value to write variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - self
  - The target peripheral
* - sysbus
  - System bus of the current machine
* - machine
  - Current machine, allows you to access other components and peripherals
* - value
  - Value that will be written to the given `offset`
* - offset
  - An offset, to which the `value` will be written
```

```{list-table} System bus hooks value to read variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - self
  - The target peripheral
* - sysbus
  - System bus of the current machine
* - machine
  - Current machine, allows you to access other components and peripherals
* - value
  - Value read from the `offset`
* - offset
  - An offset, from which the `value` will be read
```

创建在特定外设被读取后执行 Python 脚本的系统总线钩子：

```none
(machine) sysbus SetHookAfterPeripheralRead peripheral "print '%s peripheral has been accessed to read'"
```

创建在特定外设被写入前执行 Python 脚本的系统总线钩子：

```none
(machine) sysbus SetHookBeforePeripheralWrite peripheral "print '%s peripheral has been accessed to write'"
```

(watchpoint-hooks)=

### 观察点钩子（Watchpoint hooks）

观察点钩子允许你在特定内存地址出现特定值时编写响应逻辑。

Renode 中的观察点钩子可访问以下变量：

```{list-table} Watchpoint hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - cpu
  - CPU issuing the memory access
* - address
  - Address of the access triggering the hook
* - width
  - Width of the access in bits: Byte = 1, Word = 2, DoubleWord = 4, QuadWord = 8
* - value
  - Value written to the address or read from it.
* - self
  - Sysbus of the current machine
```

创建当 `address` 0x70001000 出现宽度为 32 位（DoubleWord）的 `Read` 访问时执行 Python 脚本的观察点钩子，运行：

```none
(machine) sysbus AddWatchpointHook 0x70001000 DoubleWord Read "print '32 bit value appeared at the address 0x70001000'"
```

```{note}
在 `width` 中可使用文字（DoubleWord）或数字（4）表示法，如上表所示。
```

(packet-interception-hooks)=

### 数据包拦截钩子（Packet interception hooks）

数据包拦截钩子允许你在无线电介质上出现数据包时编写响应逻辑。

Renode 中的数据包拦截钩子可访问以下变量：

```{list-table} Packet interception hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - packet
  - Byte array with the contents of a packet
* - self
  - Radio that is about to receive the packet
* - machine
  - Your current machine
```

```{note}
请注意，钩子针对接收方执行，而非发送方。
```

要使数据包拦截钩子正常工作，你的机器需具备无线介质。
创建数据包拦截钩子，运行：

```none
(machine) wireless SetPacketHookFromScript sysbus.radio "if packet[5] == 0x4: print('I\'m interested in packets with 0x4 as their sixth byte')"
```

也可从文件执行脚本：

```none
(machine) wireless SetPacketHookFromFile sysbus.radio @path/to/file.py
```

(user-state-hooks)=

### 用户状态钩子（User state hooks）

用户状态钩子允许你在机器的 “UserState” 字符串发生变化时编写响应逻辑。

Renode 中的用户状态钩子可访问以下变量：

```{list-table} User states hooks variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - state
  - A new string set as user state
* - self
  - A current machine
```

创建在设置特定 `state` 时执行 Python 脚本的用户状态钩子：

```none
(machine) machine AddUserStateHook "state" "print 'User state has changed to: %s state '"
```

## 支持 Python 的类

前述钩子使用特殊方法为你的 Python 脚本设置执行环境，
此外 IronPython 还允许你将 Python 函数附加到 C# 事件上。

例如，创建一个简单的以太网嗅探器：

```none
(machine-0) emulation CreateSwitch "switch"
(machine-0) python "externals.switch.FrameProcessed += lambda switch, sender, data: sender.LogDebug(str(data))"
```

有关网络设置的详细说明参见 {doc}`Setting up a wired network <../networking/wired>` 章节。

### Dummy I2C Slave

`Mocks.DummyI2CSlave` 外设提供一组方法与事件，允许你实现一个简单的 I2C 外设。

```{list-table} DummyI2CSlave events
:header-rows: 1
:widths: 10 45 45

* - Event name
  - Description
  - Argument
* - DataReceived
  - Invoked when the peripheral is written to
  - byte array containing the received data
* - ReadRequested
  - Invoked when a read is requested from the peripheral
  - The number of bytes requested to be read
* - TransmissionFinished
  - Invoked when the controller finishes transmission
  - n/a
```

`DataReceived` 事件不要求提供任何数据，但你可使用下列方法排队响应字节。
默认情况下，当内部缓冲区为空时，外设返回 0；当缓冲区字节不足时，会用 0 对入队数据进行填充。

```{list-table} DummyI2CSlave methods
:header-rows: 1
:widths: 10 45 45

* - Method name
  - Description
  - Argument
* - Reset
  - Clears the internal buffer, but doesn't remove added events
  - n/a
* - EnqueueResponseByte
  - Enqueues a single byte to the internal buffer
  - A byte
* - EnqueueResponseBytes
  - Enqueues a collection of bytes
  - A byte enumerable, e.g. an array of bytes
```

借助以上能力，可将 dummy I2C 外设改造成简单的 I2C echo 外设：

```python
dummy = monitor.Machine["sysbus.i2c.dummy"]
dummy.DataReceived += lambda data: dummy.EnqueueResponseBytes(data)
```

(virtual-console)=

### 虚拟控制台（Virtual Console）

`VirtualConsole` 旨在为 Python 脚本提供辅助能力，并由同一基础设施支持；
例如可在 Robot Framework 测试中配合 UART 关键字使用，并创建 analyzer 与控制台交互。
其为接收数据提供内部缓冲区，并提供下列方法与事件以便从 Python 脚本进行控制。

可通过 Monitor 命令创建控制台实例：

```none
(machine-0) machine CreateVirtualConsole "vconsole"
(machine-0) showAnalyzer vconsole
```

或在 `repl` 文件中：

```none
vserial: UART.VirtualConsole @ sysbus
```

```{list-table} VirtualConsole methods
:header-rows: 1
:widths: 10 30 30 30

* - Method name
  - Description
  - Returns
  - Arguments
* - Clear
  - Removes all data from the buffer
  - n/a
  - n/a
* - IsEmpty
  - Tests for data in the buffer
  - True if no data is in the buffer, false otherwise
  - n/a
* - Contains
  - Checks whether a byte is in the buffer
  - True if provided byte is in the buffer, false otherwise
  - The byte to check against
* - WriteChar
  - Writes a byte to be received
  - n/a
  - The byte to receive
* - ReadBuffer
  - Retrieves data from the buffer and removes it
  - The retrieved data
  - optional limit to number of bytes returned, defaults to 1
* - GetBuffer
  - Retrieves the buffer without consuming the data
  - A copy of the buffer
  - n/a
* - WriteBufferToMemory
  - Writes some or all of the bytes from the buffer to the memory at a specified address
  - Number of bytes written
  - Address to which the data should be written, limit of the number of bytes to write, optional CPU context (defaults to global)
* - DisplayChar
  - Transmits a byte
  - n/a
  - The byte to be transmitted
```

结合上述方法与其他访问钩子，你可以实现基于轮询的外设，
例如 [Segger RTT](https://github.com/renode/renode/blob/master/scripts/single-node/segger-rtt.py)，
它用于演示（如 [scripts/single-node/ek-ra2e1.resc](https://github.com/renode/renode/blob/master/scripts/single-node/ek-ra2e1.resc)）的交互式控制台，
以及在 Robot Framework 测试中配合 UART 关键字使用（如 [tests/platforms/EK-RA2E1.robot](https://github.com/renode/renode/blob/master/tests/platforms/EK-RA2E1.robot)）。

```{list-table} VirtualConsole events
:header-rows: 1
:widths: 10 45 45

* - Event name
  - Description
  - Argument
* - CharReceived
  - Invoked when the peripheral transmits a byte
  - The byte transmitted
* - CharWritten
  - Invoked when a byte is pushed to the receive buffer
  - The byte received by the peripheral
```

`VirtualConsole` 还提供 `Echo` 属性，用于启用或禁用接收字符的显示。

(python-uart-resd-feeder)=

### UART RESD Feeder

`UARTRESDFeeder` 在 `VirtualConsole` 的基础上扩展 RESD 支持，用于向仿真注入 UART 数据。
更多信息请参阅 [RESD 章节](uart-resd-feeder)。

(python-riscv)=

## RISC-V 扩展（extensions）

Renode 对 RISC-V 架构提供广泛支持，并允许你用 Python 编写扩展。
你可以编写控制/状态寄存器与自定义指令的逻辑，并以文件或字符串形式安装。
这些指令可以是 16 位、32 位或 64 位。

Python 实现的 RISC-V 自定义指令可访问以下变量：

```{list-table} RISC-V custom instructions variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - cpu
  - CPU that executes the instruction
* - machine
  - Current machine
* - state
  - Current user state of a CPU
* - instruction
  - Current opcode
```

```{note}
变量 `state` 提供额外 CPU 状态，将用户定义字符串映射到任意对象；在不同指令间共享状态时很有用。
```

通过字符串安装自定义指令：

```none
(machine) sysbus.cpu InstallCustomInstructionHandlerFromString "10110011100011110000111110000010" "cpu.DebugLog('custom instruction executed!')"
```

若要从文件安装自定义指令，使用：

```none
(machine) sysbus.cpu InstallCustomInstructionHandlerFromFile "10110011100011110000111110000010" "path/to/file.py"
```

Renode 中的 RISC-V 自定义指令扩展可访问以下变量：

```{list-table} RISC-V custom CSR variables
:header-rows: 1
:widths: 25 75

* - Variable name
  - Description
* - cpu
  - CPU that accesses the custom CSR
* - machine
  - Current machine
* - request
  - Structure of this variable is described below
```

自定义指令可访问 `request` 对象，其类似于总线访问。
该对象包含多种属性：

```{list-table} The request structure
:header-rows: 1
:widths: 25 75

* - Property name
  - Description
* - CSR number
  - Number of the register as a hexadecimal value
* - Value
  - Read of written value
* - Type
  - Type of request: READ, WRITE, INIT
* - isInit
  - Is `true` during construction of the CPU if it's marked as "initable"
* - isRead
  - Is `true` when the CPU is trying to read from the register
* - isWrite
  - Is `true` when the CPU is trying to write to the register
```

通过字符串安装自定义控制/状态寄存器（CSR），使用：

```none
(machine) sysbus.cpu RegisterCSRHandlerFromString 0xf0d "print 'CSR has been accessed'"
```

要从文件提供自定义 CSR，使用：

```none
(machine) sysbus.cpu RegisterCSRHandlerFromString 0xf0d "path/to/file.py"
```

```{note}
应根据需要调整 CSR 编号（示例为 `0xf0d`）。
```

自定义 CSR 与自定义指令的示例见 [Renode 的自定义指令测试](https://github.com/renode/renode/blob/master/tests/unit-tests/riscv-custom-instructions.robot#L178)。
