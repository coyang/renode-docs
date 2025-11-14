# Renode 传感器数据格式（RESD）

关于仿真传感器的入门与简单操作（例如将常量作为传感器读数），参见 {doc}`../basic/sensors` 章节。

## 什么是 Renode 传感器数据格式？

Renode 传感器数据（RESD）是一种统一且可移植的方式，为 Renode 中实现的传感器模型提供样本数据。
`.resd` 文件中描述的传感器数据为所有数据类型采用标准单位与固定格式，因此适用于任何现有或未来模型。

存储在 `.resd` 文件中的数据被划分为相互独立的通道，每个通道具有特定类型（如温度或加速度）。
这允许单个输入文件用于多个传感器（如 IMU）。
也可包含多个同类型通道（通过唯一通道 ID 识别），例如两个温度读数通道。

每个 `.resd` 文件由一个文件头与若干数据块组成：

```
00000000  52 45 53 44 01 00 00 00  02 01 00 00 00 a8 01 00  |RESD............|
00000010  00 00 00 00 00 00 00 00  00 00 00 00 00 00 70 c9  |..............p.|
00000020  b2 8b 00 00 00 00 00 00  00 00 00 00 00 cc 9b 03  |................|
00000030  00 c4 95 03 00 79 9b 03  00 18 9a 03 00 75 a3 03  |.....y.......u..|
00000040  00 3b a1 03 00 b1 b4 03  00 8d 9d 03 00 41 a5 03  |.;...........A..|
00000050  00 4d 9b 03 00 21 af 03  00 6f 96 03 00 20 ba 03  |.M...!...o... ..|
```

可使用 [CSV - RESD 解析器](csv-resd) 将 CSV 文件轻松转换为如上所示的二进制文件。

文件头由 4 字节 ASCII 编码的魔术字符串 `RESD` 构成，随后是 1 字节的格式版本（上例为 0x1），再后为 3 字节的保留填充（当前定义为全 0）。

## RESD 数据块

每个块头的结构如下：

```{csv-table} Block header structure
:header-rows: 1
:delim: "|"

Bytes | 0          | 1 - 2       | 3 - 4      | 5 - 8
Name  | Block type | Sample type | Channel id | Data size
```

### RESD 块类型（Block Types）

当前可在 `.resd` 文件中使用以下块类型：

```{csv-table} Block types
:header-rows: 1
:delim: "|"

ID  | Block type
0x0 | Reserved
0x1 | [Arbitrary Timestamp Sample Blocks](arbitrary-timestamp-sample-blocks)
0x2 | [Constant Frequency Sample Blocks](constant-frequency-sample-blocks)
```

(arbitrary-timestamp-sample-blocks)=

#### 任意时间戳样本块（Arbitrary timestamp sample blocks）

任意时间戳样本块包含一系列样本，每个样本带有自己的 [timestamp](timestamps)。
该类型样本块不指定样本间周期，而为每个样本提供具体时间戳，以模拟不规则的传感器读数。

(constant-frequency-sample-blocks)=

#### 固定频率样本块（Constant frequency sample blocks）

在固定频率块中，块头比“任意时间戳块”长 16 字节，并附带一个子头，提供该系列首个样本的时间戳与相邻样本的周期。

```{note}
若块包含超过 1 个样本，则周期值 `0` 无效。
```

(timestamps)=

#### 时间戳（Timestamps）

`.resd` 中的时间戳以无符号 8 字节值编码，以虚拟纳秒表示，从文件起始处计数。

```{note}
`.resd` 解析器可选支持对文件内所有样本应用全局时间戳增量（例如允许在不同虚拟时间点两次加载同一输入文件）。
```

### RESD 样本类型（Sample Types）

`.resd` 文件可包含如下样本类型：

```{csv-table} Sample types
:header-rows: 1
:delim: "|"

ID              | Sample Type           | Sample Unit
0x0000          | Reserved              | N/A
0x0001          | Temperature           | signed 4-byte value in millidegrees (10^-3) Celsius
0x0002          | Acceleration          | set of 3 signed 4-byte values in micro g (10^-6)<br> mapped to X, Y, Z dimensions
0x0003          | Angular rate          | set of 3 signed 4-byte values in tens of microradians<br> (10^-5)  per second mapped to X, Y, Z dimensions
0x0004          | Voltage               | unsigned 4-byte value in microvolts (10^-6) 
0x0005          | ECG                   | signed 4-byte value in nanovolts (10^-9) 
0x0006          | Humidity              | unsigned 4-byte value in per cent mille (PCM or 1 thousandth of a percent) of relative humidity
0x0007          | Pressure              | unsigned 8-byte value in milliPascals (10^-3)
0x0008          | Magnetic Flux Density | set of 3 signed 4-byte values in nanoteslas (10^-9) mapped to X, Y, Z dimensions
0x0009          | Binary Data           | binary data of an arbitrary size
0xF000 - 0xFFFF | Custom                | defined by model-specific input
```

请注意，除 Custom 外的样本类型不使用 [metadata](metadata) 字典（元数据大小设为 0）。

```{note}
使用自定义传感器数据类型会使输入数据与特定传感器实现紧密耦合，因此可能不兼容其他传感器。
```

(metadata)=

#### 元数据（Metadata）

元数据是二进制编码的字典，每个条目由键名、键类型和值组成。
前 8 字节表示元数据段的大小，可设为 0 表示该块不包含额外元数据。

键名是以空字符结尾的字符串，仅包含 [a-z0-9_] 字符。
随后是一个字节，描述该键对应值的类型：

```{csv-table} Metadata Types
:header-rows: 1
:delim: "|"

ID   | Metadata type
0x00 | Reserved
0x01 | int8
0x02 | uint8
0x03 | int16
0x04 | uint16
0x05 | int32
0x06 | uint32
0x07 | int64
0x08 | uint64
0x09 | float
0x0A | double
0x0B | string (null-terminated)
0x0C | blob
```

```{note}
在 blob 类型元数据中，前 4 字节编码 blob 内容长度，为无符号整数。
```

例如，包含两个条目的元数据段编码：一个字符串类型的描述与一个 blob 类型的数据，如下：

```{csv-table} Example metadata string and blob
:header-rows: 1
:delim: "|"

Bytes   | Name             | Value 
0 - 7   | Size             | 78
8 - 19  | Key #1 (string)  | Description\0
20      | Type #1 (string) | 0x0B
21 - 59 | Value #1         | This is a very important sample stream\0
60 - 64 | Key #3 (string)  | Data\0
65      | Type #3 (blob)   | 0x0C
66 - 69 | Blob size        | 0x5
70 - 74 | Blob content     | 0xDE 0xAD 0xC0 0xFF 0xEE
```

### 自定义样本数据示例 - MAX86171 AFE

以下说明演示如何基于真实传感器 [MAX86171 AFE](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX86171.pdf) 使用 RESD 构建自定义样本数据示例。

MAX86171 AFE 的测量值取决于通道配置，例如 LED 曝光驱动电流值会直接影响光电二极管输出。
因此，每个 MAX86171 AFE 样本数据块以元数据段开头，其中包含如下信息的字典：

```{csv-table} Metadata string and blob example
:header-rows: 1
:delim: "|"

Key name          | Type   | Description
led_a_exposure    | uint16 | LED A exposure drive current in mA
led_a_source      | uint8  | LED A source
led_b_exposure    | uint16 | LED B exposure drive current in mA
led_b_source      | uint8  | LED B source
led_c_exposure    | uint16 | LED C exposure drive current in mA
led_c_source      | uint8  | LED C source
pd_a_source_flags | uint8  | PD A source/flags
pd_a_adc_range    | uint32 | PD A ADC range
pd_a_dac_offset   | int16  | PD A DAC offset
pd_b_source_flags | uint8  | PD B source/flags
pd_b_adc_range    | uint32 | PD B ADC range
pd_b_dac_offset   | int16  | PD B DAC offset
```

#### MAX86171 AFE 样本数据

单个 MAX86171 AFE 样本由一个无符号字节描述（包含活动通道数），随后是测量帧列表，每个帧以无符号四字节值编码：

```{csv-table} MAX86171 AFE sample data structure
:header-rows: 1
:delim: "|"

Bytes            | 0                | 1 - 4    | 5 - 8    | (8N + 1) - (8N + 4)
Values [raw AFE] | Number of frames | Frame #0 | Frame #1 | Frame #N
```

RESD 中的 AFE 样本对应 MAX86171 AFE 生成的单个帧：每个活动测量需要两个带标签的样本，如其数据手册 FIFO Description 部分所述：

```{csv-table} MAX86171 AFE sample details
:header-rows: 1
:delim: "|"

Bits   | 31..24   | 23..20 | 19..0
Values | Reserved | Tag    | Value
```

标签部分遵循该传感器数据手册 FIFO Description 章节的规范：

```{csv-table} MAX86171 AFE sample details
:header-rows: 1
:delim: "|"

Tag  | Description
0x00 | Reserved
0x01 | Measurement 1 Data
0x02 | Measurement 2 Data
0x03 | Measurement 3 Data
0x04 | Measurement 4 Data
0x05 | Measurement 5 Data
0x06 | Measurement 6 Data
0x07 | Measurement 7 Data
0x08 | Measurement 8 Data
0x09 | Measurement 9 Data
0x0A | Dark Data
0x0B | ALC Overflow Event
0x0C | Exposure Overflow Event
0x0D | Picket Fence Event
0x0E | Invalid Data
0x0F | Reserved
```

通道 1 的两个测量数据示例如下：

```{csv-table} MAX86171 AFE sample details
:header-rows: 1
:delim: "|"

Bytes  | 0          | 1 - 4                   | 5 - 8
Names  | No. frames | Frame 1 (Measurement 1) | Frame 2 (Measurement 1)
Values | 0x2        | 0x00 0x01 0x12 0x34     | 0x00 0x01 0x12 0x34
```

这些帧可按如下方式解码：

```{csv-table} MAX86171 AFE decoded frames
:header-rows: 1
:delim: "|"

Bits   | 31..24   | 23..20            | 19..0
Names  | Reserved | Measurement 1 tag | Measurement value
Values | 0x000    | 0x1               | 0x1234
```

## RESD 工具链

(csv-resd)=

### CSV - RESD 解析器用法

The [CSV - RESD parser](https://github.com/renode/renode/tree/master/tools/csv2resd) is a tool in the Renode repository that allows you to convert CSV files to the RESD file format.

To use the tool, follow this syntax:

```none
./csv2resd.py [GROUP]... OUTPUT
GROUP ::= -i <csv-file> [-m <type>:<field(s)>:<target(s)>*:<channel>*]
          [-s <start-time>] [-f <frequency>] [-t <timestamp>] [-o <offset>] [-c <count>]
```

The syntax allows multiple group specifications, where --input is a separator between groups.
You can specify multiple mappings (`-map`) for each `--input`.

The `*` in `--map` indicates that the given property is optional.
For your `--map` argument to be correct, it must be structured in one of the following ways:

* `--map <type>:<field(s)>`
* `--map <type>:<field(s)>:<target(s)>`
* `--map <type>:<field(s)>:<target(s)>:<channel>`
* `--map <type>:<field>::<channel>`

See `--help` for more information.

If you wanted to extract the columns `temp1` and `temp2` from the file `first.csv` and first 3 samples `temp` from the file `second.csv` and then map them to the temperature channels `0`, `1` and `2` in RESD, respectively, you would run the script with the following parameters:

```none
./csv2resd.py \
    -i first.csv \
        -m temperature:temp1::0 \
        -m temperature:temp2::1 \
        -s 0 \
        -f 1 \
    -i second.csv \
        -m temperature:temp::2 \
        -s 0 \
        -f 1 \
        -c 3 \
    output.resd
```

### RESD introspection

Renode comes with a command for inspecting RESD files without a need to load them to any particular sensor model.

To analyze the content of a RESD file, first load it with:

```none
(monitor) resd load r1 @my_samples.resd
RESD file from 'my_samples.resd' loaded under identifier 'r1'
```

Now, you can print information about sample blocks with:

```none
(monitor) resd list-blocks r1
Blocks in r1:
1. [00:00:00.000000..00:00:02.000000] Acceleration:0
2. [00:00:02.000000..00:01:05.500000] Acceleration:0
(monitor) resd describe-block r1 1
Index: 1
Sample type: Acceleration
Channel ID: 0
Start Time: 00:00:00.000000
End Time: 00:00:02.000000
Duration: 00:00:02.000000
Samples count: 2
Period: 00:00:01.000000
Frequency: 1Hz
```

You can also dump selected samples (e.g., between timestamps of 2.2 and 2.3 seconds) with:
```none
(monitor) resd get-samples-range r1 2 "2.2" "2.3"
00:00:02.203125: [0, 0, 0.1] g
00:00:02.218750: [0, 0, 0.2] g
00:00:02.234375: [0, 0, 0.3] g
00:00:02.250000: [0, 0, 0.2] g
00:00:02.265625: [0, 0, 0.2] g
00:00:02.281250: [0, 0, 0.1] g
00:00:02.296875: [0, 0, 0.0] g
```

For more details, see the command's help output:
```none
(monitor) help resd
resd
introspection for RESD files

You can use the following commands:
'resd load NAME PATH'   loads RESD file under identifier NAME
'resd unload NAME'      unloads RESD file with identifier NAME
'resd list-blocks NAME' list data blocks from RESD file with identifier NAME
'resd describe-block NAME INDEX'        show information about INDEXth block from RESD with identifier NAME
'resd get-samples NAME INDEX "START_TIME" COUNT'        lists COUNT samples starting at START_TIME from INDEXth block of RESD with identifier NAME
'resd get-samples-range NAME INDEX "START_TIME" "DURATION"'     lists DURATION samples starting at START_TIME from INDEXth block of RESD with identifier NAME
'resd get-samples-range NAME INDEX "START_TIME..END_TIME"'      lists samples between START_TIME and END_TIME from INDEXth block of RESD with identifier NAME
'resd get-prop NAME INDEX PROP' read property PROP from INDEXth block of RESD with identifier NAME
  possible values for PROP are: SampleType, ChannelID, StartTime, EndTime, Duration, SamplesCount
```

(uart-resd-feeder)=

### UART RESD Feeder

The `UARTRESDFeeder` is a special peripheral designed for feeding UART data to emulated UART buses.
It's based on [Virtual Console](virtual-console) therefore it inherits and extends the Python scripting capability.

An instance of the feeder can be created with a Monitor command:

```none
(machine-0) machine CreateUARTRESDFeeder "feeder"
```

or in a `.repl` file:

```none
feeder: UART.UARTRESDFeeder @ sysbus
```

#### Usage

This peripheral uses Binary Data samples from `.resd` files as a source of data to be inject into the emulation.
Such file can be loaded using `FeedDataFromRESD` method.

```none
(machine-0) feeder FeedDataFromRESD @hci.resd mode=Normal channelId=1 sampleOffsetTime=2500000000
```

Timing of the data transmission depends on the mode selected while loading a file.
Every block should also specify the intended mode to be used with.
A `feeding_mode` metadata can have one of the string values specified for each mode.
If the metadata is not set to a legal value than a warning will be logged and the block will be used, but if a mismatch with the current mode is detected then the block will be skipped. 

##### Normal mode

Normal mode follows the standard RESD behaviour.

The `feeding_mode` metadata should be set to `normal` with this mode.

##### Trigger mode

Trigger mode relays on the `Trigger` method to be called.
This action can be interactive as the methods can be called from the Monitor, or scripted with Python.
Also, before the sample is enqueued, it can be retrieved to be inspected with `TryGetNextTriggerSample` method and skipped with `SkipTriggerSample` method.

When the `Trigger` is called the next sample will be transmitted after a delay.
The interpretation of the sample's timestamp is changed in this mode and it's used as the delay.

This means that the [arbitrary timestamp type of RESD blocks](arbitrary-timestamp-sample-blocks) is preferred.
With such interpretation the fixed frequency based block type is unlikely to be useful due to the accumulation of the period in the samples' timestamp.
That is, the delay since the trigger would be `(n-1) * period + start_time` for the nth sample. 

The `feeding_mode` metadata should be set to `trigger` with this mode.

#### Scripting

The UART RESD Feeder extends Virtual Console's API and changes the echoing behaviour.
The unchanged parts of the API are not listed here, but rather can be checked in [Virtual Console documentation](virtual-console).

```{csv-table} UARTRESDFeeder properties
:header-rows: 1
:delim: "|"
:width: 100%
:widths: 10 90

Property name   | Description
Echo            | Controls automatic transmission of received data. Forced to false when in `RESDMode` and `AllowUserOutput` is not enabled
AllowUserOutput | Controls user based data transmissions. If false and a RESD file is loaded then `DisplayChar` and echoing won't transmit data.
RESDMode        | Is true when a data transmission from a RESD file is in progress (read-only)
```

```{csv-table} UARTRESDFeeder methods
:header-rows: 1
:delim: "|"
:width: 100%
:widths: 10 30 30 30

Method name             | Description                                                           | Returns                                                                                       | Arguments
FeedDataFromRESD        | Starts data outputting from a RESD file in a given mode               | n/a                                                                                           | RESD file to use, feeding mode, RESD channel id, sample offset type, value of the offset in ns
DisplayChar             | Transmits a byte if not in `RESDMode` or `AllowUserOutput` is enabled | n/a                                                                                           | The byte to be transmitted
Trigger                 | Triggers a scheduled transmission (Trigger mode only)                 | True when data for scheduled transmission exits and action been scheduled, false otherwise    | n/a
TryGetNextTriggerSample | Retrieves next trigger sample (Trigger mode only)                     | True when next trigger sample exists, false otherwise; delay to the next sample; sample data  | n/a
SkipTriggerSample       | Skips use of the next trigger sample (Trigger mode only)              | True when next trigger sample exists, false otherwise                                         | n/a
```

```{csv-table} UARTRESDFeeder events
:header-rows: 1
:delim: "|"
:width: 100%
:widths: 10 45 45

Event name      | Description                                   | Argument
SampleWritten   | Invoked when a sample has been transmitted    | n/a
RESDFileLoaded  | Invoked when RESD file has been loaded        | n/a
```

A more detailed description can be found in the source file: [UARTRESDFeeder.cs](https://github.com/renode/renode-infrastructure/blob/master/src/Emulator/Main/Peripherals/UART/UARTRESDFeeder.cs).
