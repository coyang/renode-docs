# 连接到主机网络（host network）

Renode 允许你将主机网络接口连接到 [仿真的有线网络](./wired.md)。

为此需要能够创建 `TAP` 接口。
若权限足够，Renode 会尝试创建该接口。

## 关于时间推进（time flow）

Renode 中的设备运行在 [虚拟时间](../advanced/time_framework.md) 下，通常比真实时间推进更慢。
此外，网络数据包在周期性同步点交付，进一步增加通信延迟。

这意味着主机上尝试连接仿真网络的应用的时间限制（如超时）可能需要调整，以考虑这些延迟。

## 打开 TAP 接口

创建并打开 TAP 接口，使其在主机系统中显示为 `tap0`、在 Renode 中显示为 `host.tap`，运行：

```none
(monitor) emulation CreateTap "tap0" "tap"
```

若希望在 Renode 关闭后保留该接口，请添加 `true` 参数：

```none
(monitor) emulation CreateTap "tap0" "tap" true
```

根据系统配置，打开接口时可能需要输入密码。

:::{note}
新创建的接口需要在主机上启用与配置。

默认情况下，它未分配 IP 地址且处于 `down` 状态。

请参考你的系统文档获取进一步说明。
:::

## 在 Windows 上使用 TAP 接口

要在 Windows 上创建 TAP 设备，需要安装 [OpenVPN 项目](https://openvpn.net/community-downloads/) 的第三方驱动。
如果你的电脑已安装 OpenVPN，Renode 在尝试创建 TAP 接口时应能检测到它。
该功能已在 `OpenVPN 2.5.6` 上进行验证。

:::{note}
在 Windows 上创建 TAP 需要管理员权限。
:::

在 Windows 上创建 TAP 接口，首先使用常规命令在 Renode 中创建新的 TAP 接口：

```none
(monitor) emulation CreateTap "tap0" "tap"
```

随后使用命令提示符为 TAP 分配 IP 地址：

```none
netsh interface ipv4 set address name=tap0 static X.X.X.X
```

:::{note}
也可以使用 OpenVPN 的 `tapctl.exe` 驱动直接创建 TAP 接口：

```none
tapctl.exe create --name tap0
```

然后为其分配 IP 地址：

```none
netsh interface ipv4 set address name=tap0 static X.X.X.X
```

最后，将其连接到 Renode：

```none
(monitor) emulation CreateTap "tap0" "tap"
```
:::

## 将 TAP 接口连接到交换机

假设你已完成 [仿真网络配置](./wired.md)，可以通过以下命令将 TAP 接口连接到 `switch` 设备：

```
(monitor) emulation CreateSwitch "switch"
(monitor) connector Connect host.tap switch
```

## 启动接口

TAP 接口创建时为“暂停”状态。
要启用与主机系统的通信，需手动启动，可运行：

```none
(monitor) start
```

或在仿真已启动的情况下，使用：

```none
(monitor) host.tap Start
```

## 从主机传输文件

若 TAP 接口创建成功，可使用 `wget` 将文件从主机传输到仿真环境。
需使用主机上与 TAP 接口关联的 IP 地址，例如：

```none
wget http://192.168.100.1/home/user/file.txt
```

:::{note}
还有其他文件传输方式：[内置 TFTP 服务器与 Virtio](../host-integration/sharing-files.md)。
若希望避免通过 TAP 进行主机-来宾网络通信的限制，推荐使用这些方法。
:::
