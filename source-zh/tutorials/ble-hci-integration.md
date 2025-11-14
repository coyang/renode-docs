# 在 Renode 中进行 BLE HCI 集成

BLE 标准允许 HCI 协议使用不同的传输（如 UART、USB、SPI）。
Renode 支持通过 [HCI UART](https://github.com/zephyrproject-rtos/zephyr/blob/21f473aaecf087e357df19c78ae2bd60aed345dd/samples/bluetooth/hci_uart/README.rst) 与外部 BLE 控制器集成，并可用于测试 [Zephyr RTOS 中的 BLE 主机栈](https://github.com/zephyrproject-rtos/zephyr/blob/21f473aaecf087e357df19c78ae2bd60aed345dd/doc/connectivity/bluetooth/bluetooth-arch.rst#build-types)。

```{note}
本教程在 [Zephyr 3.4.0](https://github.com/zephyrproject-rtos/zephyr/tree/zephyr-v3.4.0) 与配套的 [Zephyr SDK 0.16.1](https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.16.1) 上测试。
```

## 与 Android 模拟器集成

[Android Emulator](https://developer.android.com/studio/emulator_archive)（[Android Studio IDE](https://developer.android.com/studio/intro) 的一部分，也可单独安装）通过 [netsim 工具](https://cs.android.com/android/_/android/platform/tools/netsim/+/a31d6d4930154cf0f211b645667056520a2a7209:;bpv=0;bpt=0)支持蓝牙通信。
可将运行在 Renode 中的 Zephyr BLE 主机栈连接到 `netsim` 的通道，以测试 Android 设备与被仿真的开发板之间的通信。

### 为 BLE HCI 演示构建 Zephyr 示例

Zephyr 的完整示例与演示列表见[Zephyr 文档](https://docs.zephyrproject.org/latest/samples/index.html)，其中详细介绍了如何安装与使用该 RTOS。

我们选择 [nRF52840 DK](https://docs.zephyrproject.org/latest/boards/arm/nrf52840dk_nrf52840/doc/index.html) 作为示例目标。
要在你的系统上生成 Zephyr 二进制，请先完成[Zephyr 入门指南](https://docs.zephyrproject.org/latest/getting_started/index.html)。
接着在 `zephyr` 目录创建 `nrf52840dk_nrf52840_ble_hci_uart.overlay` 文件，用于将所选 UART 绑定到 BLE HCI 传输；文件内容如下：

```dts
/ {
	chosen {
		zephyr,bt-uart = &arduino_serial;
	};
};

&arduino_serial {
    status = "okay";
};
```

在多数情况下，可为其他不原生支持 BLE 的板子创建类似的 overlay。

现在使用以下命令为 nRF52840 DK 构建 [peripheral_hr](https://docs.zephyrproject.org/latest/samples/bluetooth/peripheral_hr/README.html) 示例；该示例启用了 HCI UART 传输：

```sh
west build -p auto -b nrf52840dk_nrf52840 -d hci_peripheral_hr samples/bluetooth/peripheral_hr -- \
 -DCONFIG_BT_HCI=y -DCONFIG_BT_CTLR=n -DCONFIG_BT_H4=y \
 -DCONFIG_BT_EXT_ADV=n -DCONFIG_BT_HCI_ACL_FLOW_CONTROL=n \
 -DDTC_OVERLAY_FILE=$PWD/nrf52840dk_nrf52840_ble_hci_uart.overlay
```

构建生成的二进制位于 `hci_peripheral_hr/zephyr/zephyr.elf`。

构建时使用的配置选项可能因仿真目标板及用于集成的外部 BLE 控制器不同而异。
可选项详见[Zephyr RTOS 文档](https://docs.zephyrproject.org/latest/kconfig.html#!CONFIG_BT)。

要在 Renode 中使用这些二进制，先加载平台并通过套接字终端对所选 UART 暴露到宿主机，以与外部 BLE 控制器集成：

```none
(machine-0) emulation CreateServerSocketTerminal 3456 "ble_hci_uart" false
(machine-0) connector Connect sysbus.uart1 ble_hci_uart
```

你也可以使用 Renode 随附的 `nrf52840dk_nrf52840` 通用脚本；在加载脚本前需要设置端口号（`$port`）与二进制路径（`$bin`）。
从命令行执行：

```sh
renode -e "$port=3456; $bin=@/home/user/zephyrproject/zephyr/hci_peripheral_hr/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
```

此时若尝试运行仿真，Zephyr RTOS 会因缺少与 BLE 控制器的连接而触发超时断言。
下一步将介绍如何连接 BLE 控制器以运行完整示例。

```{note}
在 Linux 或 macOS 上，也可使用 {doc}`pty 终端 <../host-integration/uart>`。
```

### 配置 Android 模拟器

```{note}
测试蓝牙集成需要 Android Emulator 33.1.14 或更高版本。
```

在命令行配置 Android 模拟器之前，需要在系统中安装 `Java Runtime Environment`。
在基于 Debian 的系统上安装先决条件：

```sh
sudo apt install default-jre unzip wget
```

随后运行以下命令配置 Android Emulator：

```{note}
你可以将 `BASE_PATH` 设为下载 Android SDK 的目标目录。
```

```sh
export BASE_PATH=$HOME

export ANDROID_HOME=$BASE_PATH/android-sdk

export CMDLINE_TOOLS_DIR=$ANDROID_HOME/cmdline-tools
export SDK_LATEST=$CMDLINE_TOOLS_DIR/latest
export EMULATOR_DIR=$ANDROID_HOME/emulator
export PLATFORM_TOOLS_DIR=$ANDROID_HOME/platform-tools

export PATH=$PATH:$EMULATOR_DIR:$PLATFORM_TOOLS_DIR:$SDK_LATEST/bin/
export ANDROID_AVD_HOME=$ANDROID_HOME/system-images

export TEMP_CMDLINE_ZIP=$CMDLINE_TOOLS_DIR/commandlinetools.zip
export TEMP_EMULATOR_ZIP=$ANDROID_HOME/emulator.zip

mkdir -p $CMDLINE_TOOLS_DIR

# https://developer.android.com/studio#command-tools
CMD_DOWNLOAD_URL=https://dl.google.com/android/repository/commandlinetools-linux-9477386_latest.zip

wget -O $TEMP_CMDLINE_ZIP $CMD_DOWNLOAD_URL
unzip $TEMP_CMDLINE_ZIP -d $CMDLINE_TOOLS_DIR
mv $CMDLINE_TOOLS_DIR/cmdline-tools $SDK_LATEST
rm $TEMP_CMDLINE_ZIP

yes | sdkmanager --licenses
sdkmanager --install "platform-tools"
sdkmanager --install "platforms;android-34"

# https://developer.android.com/studio/emulator_archive
EMULATOR_VERSION=33.1.14
EMULATOR_DOWNLOAD_URL=https://redirector.gvt1.com/edgedl/android/repository/emulator-linux_x64-9997245.zip

wget -O $TEMP_EMULATOR_ZIP $EMULATOR_DOWNLOAD_URL
unzip $TEMP_EMULATOR_ZIP -d $ANDROID_HOME
rm $TEMP_EMULATOR_ZIP

sdkmanager --install "system-images;android-34;google_apis;x86_64"

export AVD_NAME_0=Android0
echo "no" | avdmanager --verbose create avd -n $AVD_NAME_0 -k "system-images;android-34;google_apis;x86_64"
```

该脚本会下载并安装最新的 Android SDK 命令行工具与 Android Emulator。
同时创建基于 Android API 34 系统镜像的名为 `Android0` 的 AVD。

### 联合运行 Renode 与 Android Emulator

要将 Renode 中套接字终端的 HCI 数据包传输到 Android 的虚拟控制器，需要使用 [bumble](https://google.github.io/bumble/) 将 Android Emulator 使用的 gRPC 协议消息解码为 HCI 命令。

```{note}
不要在 conda 环境中安装 `bumble`，因为 Anaconda 提供的 `socket` 模块不支持 Bluetooth 套接字。这会在绑定 HCI 套接字时报错：

    AttributeError: module 'socket' has no attribute 'AF_BLUETOOTH'
    Exception: Bluetooth HCI sockets not supported on this platform

你可以使用：

    pipx install git+https://github.com/google/bumble.git@8eeb58e467

在隔离环境中进行安装。
```

安装 `bumble` 模块：

```sh
python -m pip install git+https://github.com/google/bumble.git@8eeb58e467
```

检查 `bumble-hci-bridge` 是否作为全局工具可用：

```sh
bumble-hci-bridge --help
```

运行 Android Emulator：

```sh
emulator -avd Android0 -accel auto -gpu auto
```

现在使用 `bumble-hci-bridge` 建立前一步配置的 Renode 设备与 Android 模拟器之间的连接：

```sh
bumble-hci-bridge tcp-client:127.0.0.1:3456 android-netsim 0x03:0x0031,0x08:0x013,0x08:0x032,0x08:0x016,0x03:0x035
```

将 Renode 与 Android Emulator 连接：

1. 启动 Renode 仿真（你的平台应连接到之前创建的 HCI 桥）。
2. 在被仿真的 Android 设备上打开 Chrome 并访问 https://webbluetoothcg.github.io/demos/heart-rate-sensor/。
3. 点击页面并授予蓝牙访问权限。

你应当能看到并连接到 Renode 仿真的 BLE 外设，如下图所示。

![https://webbluetoothcg.github.io/demos/heart-rate-sensor/](img/ble_hci_chrome_heart_rate_monitor.png) ![Connect BLE peripheral](img/ble_hci_chrome_heart_rate_monitor_connect.png) ![Connected BLE peripheral](img/ble_hci_chrome_heart_rate_monitor_connected.png)

## Bluetooth Mesh 网络

Zephyr 的 BLE 栈支持 BLE Mesh 协议。
你可以创建一个包含多个 Renode 实例的虚拟 Mesh 网络，每个实例仿真独立的 BLE 设备。

### 构建 Zephyr BLE Mesh 示例

为 `nrf52840dk_nrf52840` 平台构建将加载到 Renode 的 [`mesh` 示例](https://github.com/zephyrproject-rtos/zephyr/tree/zephyr-v3.4.0/samples/bluetooth/mesh)：

```sh
west build -p auto -b nrf52840dk_nrf52840 -d hci_mesh samples/bluetooth/mesh -- \
 -DCONFIG_BT_HCI=y -DCONFIG_BT_CTLR=n -DCONFIG_BT_H4=y \
 -DCONFIG_BT_EXT_ADV=n -DCONFIG_BT_HCI_ACL_FLOW_CONTROL=n \
 -DCONFIG_BT_SETTINGS=n -DCONFIG_NVS=n -DCONFIG_SETTINGS=n -DCONFIG_HWINFO=n \
 -DDTC_OVERLAY_FILE=$PWD/nrf52840dk_nrf52840_ble_hci_uart.overlay
```

构建生成的二进制位于 `hci_mesh/zephyr/zephyr.elf`。

### 与外部 BLE 控制器集成

在宿主机侧，你可以使用支持连接物理或虚拟 BLE 控制器的工具：来自 [BlueZ](https://github.com/bluez) 的 `btvirt` 与 `btproxy`，或来自 [bumble](https://github.com/google/bumble) 的 `bumble-hci-bridge` 与 `bumble-link-relay`。

BlueZ 的用法见[在 Zephyr 中使用 BlueZ](https://docs.zephyrproject.org/latest/connectivity/bluetooth/bluetooth-tools.html#using-bluez-with-zephyr)；关于 BLE 集成的各方面在 [bumble 项目](https://google.github.io/bumble/platforms/index.html)中有良好记录，并提供了许多[常见权限问题](https://google.github.io/bumble/platforms/linux.html)的解决方案。

### 创建虚拟控制器

```{note}
该部分依赖 BlueZ 及宿主系统上的 `/dev/vhci` 设备，因此仅限 Linux 宿主机。在其他系统上可在 Linux 虚拟机中测试。
若希望在 Docker 容器中运行这些步骤，需以 `--device=/dev/vhci --net=host --cap-add=CAP_NET_ADMIN` 选项启动容器。
```

`btvirt` 工具在 Ubuntu 的 [`bluez-tests`](https://packages.ubuntu.com/kinetic/amd64/bluez-tests/filelist) 与 Debian 的 [`bluez-test-tools`](https://packages.debian.org/bullseye/amd64/bluez-test-tools/filelist) 包中提供，可通过 `apt` 安装。

在基于 Debian 的系统上从源码构建 `bluez`：

```sh
sudo apt update

sudo apt install -y wget xz-utils git bc libusb-dev libdbus-1-dev libglib2.0-dev libudev-dev libical-dev libreadline-dev autoconf bison flex libssl-dev libncurses-dev libdbus-1-dev python3-docutils cmake udev systemd

wget https://github.com/json-c/json-c/archive/refs/tags/json-c-0.16-20220414.tar.gz
tar xvf json-c-0.16-20220414.tar.gz
cd json-c-json-c-0.16-20220414
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -DBUILD_STATIC_LIBS=OFF ..
make
sudo make install

wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.68.tar.xz
tar -xvf bluez-5.68.tar.xz
cd bluez-5.68
./configure --enable-mesh --enable-testing --enable-tools --enable-deprecated --enable-experimental --prefix=/usr --mandir=/usr/share/man --sysconfdir=/etc --localstatedir=/var
make -j$(nproc)
```

从源码构建后，`btvirt` 位于 `emulator` 目录。

默认情况下，`btvirt` 可创建的虚拟蓝牙控制器数量限制为 16 个。
若希望使用 Renode 模拟包含更多设备的 BLE Mesh 网络，可增大编译期常量 [MAX_BTDEV_ENTRIES](https://github.com/bluez/bluez/blob/5.68/emulator/btdev.c#L251) 并重新构建 BlueZ。
若需要超过 128 个虚拟设备，还需增大另一常量 [MAX_MAINLOOP_ENTRIES](https://github.com/bluez/bluez/blob/5.68/src/shared/mainloop.c#L47)。

```{note}
本教程中的命令假设系统上不存在任何 HCI 接口。可用 `hciconfig` 验证。
若已有 HCI 接口被注册，请在 `hci-socket:<i>` 中使用相应索引。
`btvirt` 命令会为虚拟控制器创建 HCI；可用 `hciconfig` 查看已创建的接口。
```

要创建一个由三台在 Renode 中模拟的设备组成、两两对称通信的 BLE Mesh 网络，请在独立终端中运行以下命令：

```sh
$ sudo btvirt -d -l3
$ renode -e "$port=3456; $bin=@/home/user/zephyrproject/zephyr/hci_mesh/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
$ renode -e "$port=3457; $bin=@/home/user/zephyrproject/zephyr/hci_mesh/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
$ renode -e "$port=3458; $bin=@/home/user/zephyrproject/zephyr/hci_mesh/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
$ sudo capsh --caps="cap_net_admin+eip cap_setpcap,cap_setuid,cap_setgid+ep" --keep=1 --user=\$USER --addamb=cap_net_admin  -- -c "\$(which bumble-hci-bridge) tcp-client:127.0.0.1:3456 hci-socket:0"
$ sudo capsh --caps="cap_net_admin+eip cap_setpcap,cap_setuid,cap_setgid+ep" --keep=1 --user=\$USER --addamb=cap_net_admin  -- -c "\$(which bumble-hci-bridge) tcp-client:127.0.0.1:3457 hci-socket:1"
$ sudo capsh --caps="cap_net_admin+eip cap_setpcap,cap_setuid,cap_setgid+ep" --keep=1 --user=\$USER --addamb=cap_net_admin  -- -c "\$(which bumble-hci-bridge) tcp-client:127.0.0.1:3458 hci-socket:2"
```

可调用 `hciconfig` 确认 `btvirt` 已创建虚拟 HCI。你应能看到属于虚拟总线的 HCI（`Bus: Virtual`）；当 `btvirt` 进程被终止时，这些接口会消失。

```none
hci2:	Type: Primary  Bus: Virtual
	BD Address: 00:AA:01:02:00:02  ACL MTU: 192:1  SCO MTU: 0:0
	DOWN
	RX bytes:0 acl:0 sco:0 events:46 errors:0
	TX bytes:523 acl:0 sco:0 commands:46 errors:0

hci1:	Type: Primary  Bus: Virtual
	BD Address: 00:AA:01:01:00:01  ACL MTU: 192:1  SCO MTU: 0:0
	DOWN
	RX bytes:0 acl:0 sco:0 events:46 errors:0
	TX bytes:523 acl:0 sco:0 commands:46 errors:0

hci0:	Type: Primary  Bus: Virtual
	BD Address: 00:AA:01:00:00:00  ACL MTU: 192:1  SCO MTU: 0:0
	DOWN
	RX bytes:0 acl:0 sco:0 events:46 errors:0
	TX bytes:523 acl:0 sco:0 commands:46 errors:0
```

```{note}
要测试在 Renode 中运行的替代 Zephyr BLE 栈，请确保[禁用蓝牙服务](https://github.com/google/bumble/blob/v0.0.161/docs/mkdocs/src/platforms/linux.md#using-hci-sockets)。
在基于 Debian 的系统上查看蓝牙服务状态：`sudo systemctl status bluetooth`。

在某些情况下，可能需要使用 `sudo rfkill unblock all` 解除蓝牙无线设备的阻止状态。
```

或者，可使用 `socat` 中继工具与 `btproxy`（从源码构建 BlueZ 后可在 `tools` 目录获得）将虚拟 HCI 连接到 Renode。
若不希望为 `bumble-hci-bridge` Python 程序临时分配扩展能力，可以使用以下命令：

```sh
$ sudo btvirt -d -l3
$ renode -e "$port=3456; $bin=@/home/user/zephyrproject/zephyr/hci_mesh/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
$ renode -e "$port=3457; $bin=@/home/user/zephyrproject/zephyr/hci_mesh/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
$ renode -e "$port=3458; $bin=@/home/user/zephyrproject/zephyr/hci_mesh/zephyr/zephyr.elf; i @scripts/complex/hci_uart/hci_uart.resc"
$ sudo ./tools/btproxy -u"/tmp/bt-server-bredr0" -i 0
$ sudo ./tools/btproxy -u"/tmp/bt-server-bredr1" -i 1
$ sudo ./tools/btproxy -u"/tmp/bt-server-bredr2" -i 2
$ socat TCP-CONNECT:127.0.0.1:3456 UNIX-CONNECT:/tmp/bt-server-bredr0
$ socat TCP-CONNECT:127.0.0.1:3457 UNIX-CONNECT:/tmp/bt-server-bredr1
$ socat TCP-CONNECT:127.0.0.1:3458 UNIX-CONNECT:/tmp/bt-server-bredr2
```

```{note}
你也可在 `btproxy` 中使用 TCP 服务器替代 Unix 服务器，对命令略作修改：

    sudo ./tools/btproxy -l127.0.0.1 -p1000 -i 0
    socat TCP-CONNECT:127.0.0.1:3456 TCP-CONNECT:127.0.0.1:1000
```

接下来：

1. 启动 Renode 仿真（你的平台应连接到之前创建的 HCI 桥）。
2. 在每个 Renode 实例的 Monitor 中输入 `gpio0.sw0 PressAndRelease`，将 BLE 设备加入 Mesh 网络。
3. 随后的每次按键（`gpio0.sw0 PressAndRelease`）都会向网络中的其他节点发送消息，并使所有板子的 `led0` 闪烁。
4. 可在 Monitor 中通过 `watch "gpio0.led0 State" 200` 观察 `led0` 状态（每 200ms 打印一次）。

`uart0` 控制台上应打印如下信息：

```none
*** Booting Zephyr OS build zephyr-v3.3.0 ***
Initializing...
[00:00:00.041,351] <inf> bt_hci_core: bt_dev_show_info: Identity: C8:7F:54:3D:8E:49 (public)
[00:00:00.041,442] <inf> bt_hci_core: bt_dev_show_info: HCI: version 5.1 (0x0a) revision 0x09a9, manufacturer 0x005d
[00:00:00.041,442] <inf> bt_hci_core: bt_dev_show_info: LMP: version 5.1 (0x0a) subver 0x8a6b
Bluetooth initialized
[00:00:00.041,534] <inf> bt_mesh_prov_device: bt_mesh_prov_enable: Device UUID: 00000000-0000-0000-0000-00000000dddd
Mesh initialized
Self-provisioning with address 0x1fd8
[00:00:08.152,130] <inf> bt_mesh_main: bt_mesh_provision: Primary Element: 0x1fd8
[00:00:08.152,130] <dbg> bt_mesh_main: bt_mesh_provision: net_idx 0x0000 flags 0x00 iv_index 0x0000
Provisioned and configured!
Sending OnOff Set: on
set: on delay: 0 ms time: 0 ms
set: off delay: 0 ms time: 0 ms
set: on delay: 0 ms time: 0 ms
```

BLE 设备在独立的 Renode 实例中被仿真，并通过 Linux 操作系统拥有的虚拟 HCI 接口在虚拟网络中通信。你可以在 Wireshark 中使用 HCI 协议解析器观察这些接口上的流量。

若拥有多台具备物理 BLE 控制器（USB 适配器或内置模块）的计算机，可在不同计算机上使用 Renode 仿真 BLE 设备，并让它们在 BLE Mesh 网络中通信，从而实现真实的物理布局。

### 与物理 BLE 控制器集成

可使用外部 USB BLE 适配器（可由 [Zephyr HCI USB 示例](https://github.com/zephyrproject-rtos/zephyr/blob/zephyr-v3.4.0/samples/bluetooth/hci_usb/README.rst) 构建）或内置 BLE 模块进行集成。

使用 `bumble-hci-bridge` 在 Renode 与 USB BLE 适配器之间建立连接：

```sh
bumble-hci-bridge tcp-client:127.0.0.1:3456 usb:0
```

```{note}
你可能需要更改该 USB 设备的权限以[普通用户方式访问](https://github.com/google/bumble/blob/v0.0.161/docs/mkdocs/src/platforms/linux.md#using-a-usb-dongle)。
```

若内核已注册了接口，可直接连接到 HCI 套接字：

```sh
sudo capsh --caps="cap_net_admin+eip cap_setpcap,cap_setuid,cap_setgid+ep" --keep=1 --user=\$USER --addamb=cap_net_admin  -- -c "$(which bumble-hci-bridge) tcp-client:127.0.0.1:3456 hci-socket:0"
```

```{note}
在配置好桥接之前不要启动仿真，否则 BLE 主机栈可能因缺少与 BLE 控制器的连接而超时。
```
