# 使用 Renode 进行测试

## Renode 的测试能力

Renode 非常适合作为自动化测试场景的一部分，例如在 CI 服务器后台运行。

Renode 集成了 [Robot Framework](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#introduction) 测试套件，并提供了用于运行测试的易用脚本。

它内置了多种预制的测试脚本，同时也允许你扩展或新增脚本。

## 运行 Robot 测试脚本

在 Renode 中运行 Robot 测试脚本非常简单，只需执行一条命令：

```
$ renode-test my_test.robot
```

上述命令将：

* 在后台启动一个 Renode 实例，
* 在端口 9999 启用 Renode 内置的 Robot Framework 服务器（为 Robot Framework 与 Renode 提供接口，端口号可由用户更改），
* 启动 Robot Framework 测试引擎并连接到 Renode，
* 运行提供的 `my_test.robot` 测试用例，
* 在控制台打印进度状态，
* 测试结束后生成日志与摘要。

如下是示例输出：

```none
Preparing suites
Started Renode instance on port 9999; pid 2293056
Starting suites
Running tests/platforms/LiteX-VexRiscv.robot
++++ Starting test 'LiteX-VexRiscv.Timer Test'
++++ Finished test 'LiteX-VexRiscv.Timer Test' in 46.79 seconds with status OK
++++ Starting test 'LiteX-VexRiscv.I2C Test'
++++ Finished test 'LiteX-VexRiscv.I2C Test' in 8.10 seconds with status OK
Cleaning up suites
Closing Renode pid 2293056
Aggregating all robot results
Output:  /home/antmicro/renode/output/tests/robot_output.xml
Log:     /home/antmicro/renode/output/tests/log.html
Report:  /home/antmicro/renode/output/tests/report.html
Tests finished successfully :)
```

```{note}
Two entries in the output are associated with a single test case appear - one when the test starts and another when it finishes (useful when running tests in parallel).
The second message contains information about the test's duration and status.
```

运行的详细信息可在以下位置找到：

* `robot_output.xml` 报告（适合自动解析），
* `log.html` 与 `report.html` 文档（适合交互式查看）。

## 创建测试文件

Robot Framework 使用基于自定义语法的文本文件来表达测试用例。
语法细节可在 [官方文档](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html) 中找到。
为了使 robot 文件与 Renode 配合工作，需要进行适当的配置（如下所述）。

下面是一个可与 Renode 配合的简单 robot 测试文件示例：

```
*** Settings ***
Suite Setup     Setup
Suite Teardown  Teardown
Test Teardown   Test Teardown
Resource        ${RENODEKEYWORDS}

*** Test Cases ***
Should Print Help
    ${x}=  Execute Command     help
           Should Contain      ${x}    Available commands:
```

`Should Print Help` 测试用例会在 Renode 的 monitor 中执行 `help` 命令并验证结果。

与 Renode 的集成通过在 Settings 部分添加条目来实现。
`RENODEKEYWORDS` 变量（由 `renode-test` 脚本初始化）包含用于与 Renode 建立连接的 [renode-keywords.robot](https://github.com/renode/renode/blob/master/tests/renode-keywords.robot) 脚本路径。
其他设置用于配置测试套件/测试的准备与清理。

建议将上述 `Settings` 部分复制到每个新的 robot 测试文件中。

### 添加新的测试用例

每个 robot 测试文件可以包含多个测试用例。
关于如何定义测试用例的通用说明，请参阅 [Robot Framework 文档](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html)。
本节将侧重于使用 Robot Framework 与 Renode 的集成。

Robot Framework 与 Renode 的集成层提供了关键字，允许用户直接在 Robot Framework 测试文件中以类似内置关键字的方式控制并检查仿真状态。
[基础关键字](https://github.com/renode/renode/blob/master/src/Renode/RobotFrameworkEngine/RenodeKeywords.cs) 允许：

* 启动仿真（`Start Emulation`），
* 清理仿真（`Reset Emulation`），
* 在 Monitor 中执行命令（`Execute Command`），
* 在 Renode 临时目录中分配文件（`Allocate Temporary File`），
* 下载文件到 Renode 临时目录（`Download File`），

以及更多功能（详见源代码）。

此外，Renode 提供了 [用于与 UART 设备交互的关键字集](https://github.com/renode/renode/blob/master/src/Renode/RobotFrameworkEngine/UartKeywords.cs)。
它们允许：

* 向 UART 写入文本（`Send Key To Uart`、`Write Char On Uart`、`Write Line To Uart`），
* 等待 UART 上出现特定行（`Wait For Line On Uart`、`Wait For Prompt On Uart`），
* 等待 UART 上的任何输出（`Wait For Next Line On Uart`），
* 等待 UART 无输出（`Test If Uart Is Idle`）。

另外还提供了 [用于与网络设备交互的关键字集](https://github.com/renode/renode/blob/master/src/Renode/RobotFrameworkEngine/NetworkInterfaceKeywords.cs)，它们允许：

* 等待下一个发出的网络包（`Wait For Outgoing Packet`），
* 等待特定的发出网络包（`Wait For Outgoing Packet With Bytes At Index`）。

如有需要，可以通过在 C# 中实现更多关键字来扩展 Renode 与 Robot Framework 的接口。

关于如何使用本节提到的关键字，请参考 Renode 附带的 robot 测试文件。

## 高级用法

(robot-dependencies)=

### 测试用例依赖

通常，单个 `.robot` 文件中的测试用例应相互独立。
事实上，默认的测试清理关键字会调用 `Reset Emulation`，以确保一个测试的状态不会影响下一个。

然而，在某些情况下，将耗时较长的测试场景拆分为多个测试用例更为可取。
这有助于更好地报告执行进度，并提升整体性能（相比重复运行测试的公共部分）。

Renode 提供了自定义的 Robot 关键字，以标注测试应从另一个测试提供的状态继续执行的情形：

* `Provides` - 创建仿真状态的命名快照（见 {ref}`状态保存与加载 <state-saving>`），
* `Requires` - 加载命名快照并从该状态恢复测试执行。

使用示例：
```
*** Test Cases ***
Boot Linux
    [...]
    Provides               booted-linux

Write to flash
    Requires               booted-linux
    Write Line To Uart     ...
    [...]

Ping another node
    Requires               booted-linux
    Write Line To Uart     ...
    [...]
```

真实示例参见 [Zedboard.robot](https://github.com/renode/renode/blob/master/tests/platforms/Zedboard.robot#L29)。

````{note}
还提供了一种可选实现：不使用状态快照，而是记录关键字。在该模式下，当使用 `Requires` 关键字时，会重新执行对应 `Provides` 之前的所有关键字。
要启用该模式，在使用 `Provides` 关键字时传入附加参数 `Reexecution`：

```
*** Test Cases ***
Boot Linux
    [...]
    Provides               booted-linux        Reexecution
```
````

### 使用单条命令运行多个测试文件

前一节演示了如何运行单个测试文件（该文件仍可包含多个测试用例）。
也可以运行多个测试文件并将结果汇总为单一报告。
要做到这一点，需要将多个测试文件作为参数传给 `renode-test` 命令：

```
renode-test my_tests.robot additional_tests.robot extra_tests.robot
```

测试将按照参数提供的顺序执行。

另一种方法是准备一个包含待运行测试列表的 `yaml` 文件，例如：

```
- my_tests.robot
- additional_tests.robot
- extra_tests.robot
```

然后使用特殊开关调用 `renode-test`：

```
$ renode-test -t my_tests.yaml
```

```{note}
The `.yaml` notation allows the user to include other `.yaml` files and to group items that should not be executed in parallel (see the next section).
```

### 并行运行测试

单个文件中的测试用例总是串行执行（按文件中定义的顺序），但可以并行运行来自不同文件的测试。
为此，请在运行 `renode-test` 命令时使用特殊开关：

```
$ renode-test -j12 my_tests.yaml
```

这允许你最多运行 12 个 Renode 实例，每个实例运行来自不同文件的测试用例。
使用 `.yaml` 文件可以将不应并行运行的项目分组（例如因为它们共享端口号等资源）：

```
- my_tests.robot
- my_group:
    - my_test2.robot
    - my_test3.robot
```

在上述示例中，`my_test2.robot` 会在 `my_test3.robot` 之前执行，但与 `my_tests.robot` 并行。

你也可以直接将多个测试文件作为参数传入（即不使用 `.yaml` 文件），但无法进行分组：

```
$ renode-test -j3 my_tests.robot my_tests2.robot my_tests3.robot
```

### 出错时停止

默认情况下，`renode-test` 会运行所有提供的测试用例。
但可以在遇到第一个错误时停止执行。
为此，运行 `renode-test` 脚本并使用：

```
renode-test --stop-on-error my_tests.robot
```

### 同时运行多个 renode-test 实例

Renode 通过网络套接字与 Robot Framework 执行器通信。
这意味着同时运行两个 `test-renode` 实例将导致网络端口冲突。

为避免此问题，可以显式指定 Robot Framework 与 Renode 通信所用的端口号：

```
$ renode-test -P 9997 my_test.robot &
$ renode-test -P 9998 my_test2.robot &
```

### 重复运行测试

可以使用以下方式多次运行指定的测试：

```
$ renode-test -n 10 my_test.robot
```

这将把 `my_tests.robot` 中的所有测试用例重复运行 10 次。

### 运行选定的测试项（fixtures）

可以仅运行文件中选定的测试用例：

```
$ renode-test -f "*GDB*" my_tests.robot
```

在上述示例中，仅会执行名称包含 `GDB` 的测试用例。

### 交互式运行测试

默认情况下，`renode-test` 命令在后台运行测试，并仅将结果报告到控制台。
但可以启用日志消息打印到控制台，与运行 `renode` 命令时的行为一致：

```
$ renode-test --show-log my_tests.robot
```

```{note}
This will cause the test progress messages to be mixed in with the log messages.
```

你也可以显示并与 monitor 与 analyzer 窗口交互：

```
$ renode-test --enable-xwt my_tests.robot
```

```{note}
Interacting with the running test may affect the results.
```

### 保存失败测试的状态

Renode 的测试框架允许自动创建失败测试的快照，以便后续加载并检查仿真状态或继续运行。
该特性在非交互式的 CI 环境中尤为有用。

要启用失败测试快照的自动创建，请在运行 `renode-test` 命令前设置 `RENODE_CI_MODE` 环境变量：

```
$ RENODE_CI_MODE=YES renode-test my_test.robot
```

每次创建快照时，都会赋予与失败测试相对应的名称，并在控制台显示包含其路径的信息。
所有快照存储在 `output/tests/snapshots` 目录中。

```{note}
Enabling the CI mode will also influence the way external resources are handled - the binaries cache will be disabled, so each external file will be downloaded every time it's referenced.
```

### 交互式检查失败的测试

借助 Renode，可以在测试套件执行过程中暂停，以使用标准的 Renode 接口（monitor、UART analyzers 等）交互式调试失败的测试用例。

要启用该特性，请使用以下开关运行 `renode-test` 命令：

```
$ renode-test --debug-on-error my_test.robot
```

这将使测试套件在出现错误时停止执行，显示 Renode Monitor 与各外设分析器，并允许用户检查仿真状态。
交互式调试完成后，可在命令提示窗口中按下按钮以恢复测试执行。

```{note}
This feature is not currently available in headless environments.
```
