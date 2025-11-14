# Renode、Fomu 与 EtherBone 桥示例

本教程展示如何运行一种混合仿真：平台的一部分在 Renode 中运行，另一部分在 FPGA 硬件上运行。

## 系统架构

该系统架构由三部分组成：

* [FOMU](https://github.com/im-tomu/fomu-hardware) —— 基于 Lattice iCE40UP5K 的开发板，带有 RGB LED，通过 USB 连接到主机；
* EtherBone 桥，用于在 TCP 与 USB 之间转换 Wishbone 数据包；
* Renode 仿真 [LiteX](https://github.com/enjoy-digital/litex) 平台，运行 Zephyr OS 来控制 RGB LED。

## 准备工作

### 仿真

在仿真部分，需在系统中提供最新版本的 Renode。

你可以安装[适用于操作系统的预构建包](https://github.com/renode/renode/releases)，或按照 {doc}`../advanced/building_from_sources` 从源代码进行构建。

### 硬件

在硬件部分，需要准备 [FOMU](https://github.com/im-tomu/fomu-hardware) 开发板。

[FOMU](https://github.com/im-tomu/fomu-hardware) 需要烧录包含 [ValentyUSB](https://github.com/mithro/valentyusb) IP 核及 USB–Wishbone 桥的 [Foboot](https://github.com/im-tomu/foboot) 位流。
量产版 FOMU 已预装该位流，可直接使用。

如果你自行组装了开发板或更改了原始位流，请记得重新烧录 Foboot。
为方便起见，位流的预构建版本由 [Antmicro 托管](https://antmicro.com/projects/renode/foboot-bitstream.bin-s_104250-fc5f419372eb9a3a0baa5556483163bcfccb7d33)。

### EtherBone 桥

要将 Renode 连接到 [FOMU](https://github.com/im-tomu/fomu-hardware)，需要下载 [LiteX](https://github.com/enjoy-digital/litex) 随附的 EtherBone-to-USB 桥。

克隆仓库并初始化环境：

```bash
git clone https://github.com/enjoy-digital/litex
cd litex
./litex_setup.py init  # this will clone the dependencies
export PYTHONPATH=`pwd`:`pwd`/litex:`pwd`/migen
```

`litex_server.py` 还需要在系统中安装 `pyusb` 包：

```bash
pip3 install pyusb
```

## 验证设备

将 [FOMU](https://github.com/im-tomu/fomu-hardware) 插入 USB 端口，并通过检查 `dmesg` 日志确认是否已识别：

```text
[65038.250957] usb 2-1: new full-speed USB device number 16 using xhci_hcd
[65038.409283] usb 2-1: New USB device found, idVendor=1209, idProduct=5bf0, bcdDevice= 1.01
[65038.409286] usb 2-1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[65038.409287] usb 2-1: Product: Fomu DFU Bootloader v1.7.2-3-g9013054
[65038.409288] usb 2-1: Manufacturer: Foosn
```

注意：产品版本可能不同，但从 v1.7.2 起应能正常工作。

如果设备未被检测到，请参阅下文章节。

## 烧录位流（可选）

如果设备被识别为 1.7.2 或更高版本的 DFU Bootloader，则可跳过此步骤。

要向未被识别为 DFU Bootloader 的设备上传位流，需要外部编程板。

:::{note}

为方便起见，你可以使用 [Fomu Programmer](https://github.com/antmicro/fomu-programmer)——Antmicro 为 [FOMU](https://github.com/im-tomu/fomu-hardware) 打造的开源硬件编程板。

:::

下载并编译 [iceprog](https://github.com/cliffordwolf/icestorm/tree/master/iceprog)——用于 Lattice iCE40 的开源编程软件：

:::{note}

构建 `iceprog` 需要系统中提供 `ftdi` 库的头文件。

:::

```bash
git clone https://github.com/cliffordwolf/icestorm
cd icestorm/iceprog
make
```

下载预构建位流：

```bash
wget https://antmicro.com/projects/renode/foboot-bitstream.bin-s_104250-fc5f419372eb9a3a0baa5556483163bcfccb7d33 -O foboot-bitstream.bin
```

:::{note}

也可以按照 [Foboot](https://github.com/im-tomu/foboot) 页面上的说明自行构建位流。

:::

将开发板连接到编程器，并将位流烧录到 FPGA：

```bash
sudo iceprog foboot-bitstream.bin
```

## 运行演示

从 [LiteX](https://github.com/enjoy-digital/litex) 仓库启动 EtherBone 桥：

```bash
cd litex
sudo python3 litex/tools/litex_server.py --usb --usb-vid 0x1209 --usb-pid 0x5bf0
```

使用 Renode 附带的脚本在仿真中运行 Zephyr OS 镜像：

```text
(monitor) start @scripts/complex/fomu/renode_etherbone_fomu.resc
```

现在可以在 Zephyr 的 shell 中使用以下命令控制硬件 LED：

```bash
uart:~$ led_toggle
uart:~$ led_breathe
```

`led_toggle`
    切换绿色 LED

`led_breathe`
    使蓝色 LED 以渐隐/渐显效果闪烁
