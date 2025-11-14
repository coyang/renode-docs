# UART 集成（UART integration）

Renode 允许将仿真的 UART 设备暴露给主机，并像实际硬件串口一样通过标准流程（工具、脚本等）进行交互。
这使得可以设计混合方案：系统一部分在 Renode 中仿真，另一部分为真实设备或在“现实世界”中运行的软件。

Renode 提供两种独立机制将虚拟 UART 设备暴露给主机：

- 通过 pty 设备（仅 Linux/macOS）；
- 通过网络套接字（所有平台可用）。

也可将 UART 输出重定向到文件，但该方式无法读取用户输入。

## UART pty 终端

:::{note}
该功能仅在 Linux/macOS 上可用。
:::

UART pty 终端集成允许在主机文件系统中创建一个 pty 设备，作为现实世界与仿真之间的桥梁。
在现实世界中运行的软件写入/读取该 pty 设备的数据将自动传输到虚拟 UART 设备（反之亦然）。

要暴露虚拟 UART 设备，可在 Monitor 中通过以下命令创建 UART pty 终端：

```none
(monitor) emulation CreateUartPtyTerminal "term" "/tmp/uart"
```

这将在主机文件系统中创建新文件（`/tmp/uart`），可在仿真中以 `term` 引用。

随后需 [加载平台](#loading-platforms)，并将新建的 UART pty 终端连接到仿真的 UART 设备：

```none
(machine-0) connector Connect sysbus.uart0 term
```

此示例假设 UART 名为 `sysbus.uart0`，你可能需根据平台调整。

最后，在主机上打开终端应用（`screen`/`picocom`/`PuTTY` 等），并附加到 `/tmp/uart` 文件。
即可像使用硬件一样进行交互。

## 套接字终端（Socket terminal）

:::{note}
该功能在所有受支持的主机平台（Linux/macOS/Windows）上可用。
:::

套接字终端集成允许通过网络套接字暴露虚拟 UART 设备，并使其可供网络中的任意设备使用。
现实世界中的软件（本地主机或网络中）向指定端口的套接字发送的数据将自动传输到虚拟 UART 设备（反之亦然）。

要暴露虚拟 UART 设备，可在 Monitor 中通过以下命令创建套接字终端：

```none
(monitor) emulation CreateServerSocketTerminal 12345 "term"
```

这将在主机上打开 tcp 网络端口 `12345`，可在仿真中以 `term` 引用。

随后将新建的套接字终端连接到仿真的 UART 设备：

```none
(machine-0) connector Connect sysbus.uart0 term
```

最后，在主机上打开终端应用（`netcat`/`telnet`/`PuTTy` 等）并连接到端口 12345。
即可像使用硬件一样进行交互。

### 发出配置字节

默认情况下，Server Socket 会发出以下初始配置字节，以便正确配置新连接的终端：

```
0xff, 0xfd, 0x00, // IAC DO    BINARY
0xff, 0xfb, 0x01, // IAC WILL  ECHO
0xff, 0xfb, 0x03, // IAC WILL  SUPPRESS_GO_AHEAD
0xff, 0xfc, 0x22  // IAC WONT  LINEMODE
```

如需避免生成上述字节，在创建套接字终端时传入额外的 `false` 参数：

```none
(monitor) emulation CreateServerSocketTerminal 12345 "term" false
```

## 重定向到文件

Renode 可将 UART 输出重定向到主机上的文件。
启用该功能，调用：

```none
(machine-0) uart CreateFileBackend @uart_file
```

默认情况下，UART 输出会被主机 IO 系统缓存。
若希望输出在发送后立即刷写，使用：

```none
(machine-0) uart CreateFileBackend @uart_file_flush true
```

如需停止输出，使用：

```none
(machine-0) uart CloseFileBackend @uart_file
```

请注意，后续对 `CreateFileBackend` 的调用不会覆盖同名文件，而是复制并在文件名后追加序号。
