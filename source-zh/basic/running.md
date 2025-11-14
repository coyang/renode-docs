# 以不同模式运行 Renode


默认情况下，Renode 以 GUI 模式运行。
启动后，它会打开 [Monitor](#monitor) 的新窗口，以及用于不同分析器（例如 UART）的附加窗口。

当然，也可以以其他模式启动 Renode。
下文介绍与 Renode 交互与运行的替代方式。

## Telnet 模式

Renode 可以通过网络套接字提供 Monitor 接口，而非窗口。
在这种模式下，它仍会在本地打开其他窗口，但可远程控制仿真。

使用 `-P` 开关以 Telnet 模式启动 Renode：

```
$ renode -P 1234
17:01:20.6362 [INFO] Loaded monitor commands from: /home/antmicro/renode/scripts/monitor.py
17:01:20.6800 [INFO] Monitor available in telnet mode on port 1234
17:02:17.2373 [INFO] Script: hello
```

之后可通过以下方式连接：

```
$ telnet 127.0.0.1 1234
Trying 127.0.0.1...
Connected to 127.0.0.1.
Escape character is '^]'.
Renode, version 1.12.0.33182 (0cd6e174-202108311750)

(monitor) log "hello"
(monitor)
```

可以断开 telnet 会话，Renode 实例会继续在后台运行。

要关闭以 Telnet 模式运行的 Renode，需要连接并发出 `quit` 命令。

## 无界面（Headless）模式

Renode 可在无界面模式下构建/运行，此模式不需要系统存在图形环境（如 X11）。
该模式在 CI 环境运行仿真时尤为有用。

### 为无界面使用进行构建

在无界面环境下构建 Renode，请使用 `--no-gui` 开关：

```sh
$ ./build.sh --no-gui
```

### 在无界面环境中运行

即使你的 Renode 以默认配置编译了 GUI 支持，也可以使用以下方式以无界面模式启动：

```sh
$ renode --disable-gui
```

它与 Telnet 模式类似：Monitor 默认在端口 1234 提供服务（可使用 `-P` 开关修改端口）。
区别在于无界面模式不会为分析器创建图形窗口——例如，UART 分析器默认输出到日志。

## 控制台模式

可以在启动 Renode 的同一个控制台窗口中启动 Monitor。
在此模式下，提示符与日志消息交织显示：

```
$ renode --console
16:54:37.2215 [INFO] Loaded monitor commands from: /home/antmicro/renode/scripts/monitor.py
Renode, version 1.12.0.33182 (0cd6e174-202108311750)

(monitor) log "hello"
16:54:41.0966 [INFO] Script: hello
(monitor)
```

:::{note}
控制台模式可与无界面模式结合使用，同时传入 `--console` 与 `--disable-gui`。
:::

## 在 Monitor 中进行 UART 交互

通过 `uart_connect` 命令，可以在 Monitor 与交互式 UART 会话之间切换：

```
[...]
(machine-0) uart_connect sysbus.uart0
Redirecting the input to sysbus.uart0, press <ESC> to quit...

Welcome to buildroot!
master login: root
# ls
# ls /
bin      etc      lib      media    opt      root     sbin     tmp      var
dev      home     linuxrc  mnt      proc     run      sys      usr
# Disconnected from sysbus.uart0
(machine-0)
```

在此模式下，用户的所有输入会转向 UART，UART 的所有输出会显示在 Monitor 提示符位置。
该功能适用于所有 Monitor 模式（窗口、telnet、控制台）。
