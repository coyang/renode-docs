# 在主机与仿真平台之间共享文件

Renode 在来宾与主机之间提供 4 种主要文件共享方式：

1.  VirtIO 块设备；
2.  目录共享；
3.  内置 TFTP 服务器；
4.  [通过 TAP 接口进行文件传输](../networking/host-network.md)。

关于基于 TAP 的传输教程，参见[主机-来宾网络章节](../networking/host-network.md)。
为获得最佳性能与可移植性，推荐使用 TFTP 或 VirtIO。

## 使用 VirtIO 块设备共享文件

VirtIO 是现代操作系统支持的虚拟化设备通用标准。
在 Renode 中使用 VirtIO 共享文件的优势：

- 针对多种来宾 OS 的驱动普遍可用；
- 支持基于 MMIO 的 VirtIO 块与文件系统设备模型；
- 无需在 Renode 中建模平台特定的网络控制器；
- 相较仿真网络传输更快。

要使用 VirtIO 块设备，需准备文件系统镜像并填充所需资源。
首先准备一个目录，包含你希望放入文件系统的文件。

在 Linux 上可使用以下命令创建文件系统：

```sh
$ truncate drive.img -s 128MB
$ mkfs.ext4 -d your-directory drive.img
```

随后需在仿真的 Linux 与 Renode 的虚拟平台中添加 VirtIO 块设备支持。

:::{note}
Since Linux v2.6.25 VirtIO drivers are supported and should be enabled by default (check the CONFIG_VIRTIO, CONFIG_VIRTIO_MMIO and CONFIG_VIRTIO_BLK configuration options).
:::

要启用 VirtIO，请在设备树中添加条目，描述设备总线位置与中断配置：

```dts
virtio@100d0000 {
    compatible = "virtio,mmio";
    reg = <0x100d0000 0x150>;
    interrupt-parent = <&plic>;
    interrupts = <42>;
};
```

接着在 Renode 平台定义（`.repl` 文件）中添加相应扩展：

```none
virtio: Storage.VirtIOBlockDevice @ sysbus 0x100d0000
    IRQ -> plic@42
```

:::{note}
Addresses and interrupt line number must be consistent across `.repl` and DTS.
:::

为 VirtIO 块设备设置底层镜像，使用：

```none
virtio LoadImage @drive.img
```

默认情况下，Renode 以非持久模式加载镜像。若希望使 VirtIO 块设备持久化，请在命令末尾添加 `true` 参数：

```none
virtio LoadImage @drive.img true
```

可使用诸如 `dd` 的标准工具或挂载该设备进行访问。
默认情况下，VirtIO 设备在仿真的 Linux 中显示为 `/dev/vda`。

## 目录共享

使用 VirtIO 文件系统设备时可启用目录共享功能。

该设备实现主机与来宾之间的目录共享。
使用该功能的优势：

- 主机与来宾间实时文件传输；
- 上传新文件无需重启机器；
- 无需重新打包镜像或文件系统。

### Libfuse

在主机上共享目录需使用 FUSE 文件系统守护进程，由其处理来自 Renode 的目录请求。
共享目录必须是通过 Unix 域套接字连接的 FUSE 文件系统。
我们基于 libfuse 库准备了一个直通（passthrough）文件系统与该设备配合使用。

### 安装

**要求**：

- [Meson](http://mesonbuild.com/)
- [Ninja](https://ninja-build.org/)

安装文件系统守护进程：

```sh
$ git clone https://github.com/antmicro/libfuse --branch passthrough-hp-uds
$ cd renode-filesystem-sharing-libfuse
$ mkdir build; cd build
$ meson setup ..
$ ninja
```

文件系统守护进程二进制位于 `example/passthrough_hp_uds`。
为便于使用，可将其路径导出到 `$PATH`。

### 使用方法

:::{note}
Virtiofs drivers have been supported in Linux since version 5.4 and should be enabled by default (you can check the CONFIG_VIRTIO_FS config option during compilation).
Remember to include the `virtiofs` device under `soc` in the device tree.
:::

添加设备树条目，描述设备总线位置与中断配置：

```dts
virtio@100d0000 {
    compatible = "virtio,mmio";
    reg = <0x100d0000 0x150>;
    interrupt-parent = <&plic>;
    interrupts = <0x2>;
};
```

随后在 Renode 平台定义（`.repl` 文件）中添加相应扩展：

```none
virtio: Storage.VirtIOFSDevice @ sysbus 0x100d0000
    IRQ -> plic@2
```

:::{note}
Addresses and interrupt line number must be consistent across `.repl` and DTS.
:::

启动文件系统守护进程：

```sh
$ passthrough_hp_uds path_to_share
```

默认会在 `/tmp/libfuse-passthrough-hp.sock` 创建一个 UDS 套接字。

在 Renode 中创建 virtiofs 设备：

```none
virtio Create @/tmp/libfuse-passthrough-hp.sock "tag"
```

其中 `tag` 为你自选的名称。

在来宾系统中可挂载共享目录：

```none
# mount -t virtiofs tag /mnt
```

## 使用 TFTP 共享文件

TFTP（Trivial File Transfer Protocol）是一种允许客户端与远程主机之间进行文件传输的协议。在 Renode 中使用 TFTP 共享文件的优势：

- 简单；
- 配置不需要更改机器结构；
- 所有操作可在 Monitor 完成；
- 无需主机集成，适用于所有主机平台。

Renode 内置 TFTP 服务器不仅可用于文件传输，还可在确定性的仿真环境中轻松验证网络栈的正确性。

### 启动 TFTP 服务器

在 Renode 中配置 TFTP，需要先[创建交换机并连接到你的机器](../networking/wired.md)。

随后创建 TFTP 服务器并连接到交换机：

```none
emulation CreateNetworkServer "server" "192.168.100.100"
connector Connect server switch
server StartTFTP 69
```

:::{note}
Port 69 is a default for the TFTP protocol, but you can provide any other number acceptable for your TFTP client.
:::

成功启动服务器后，可在 Monitor 通过 `server.tftp` 访问。

### 使用 TFTP 服务器

可通过 `ServeFile` 命令在 TFTP 服务器上共享单个文件。

`ServeFile` 接受两个参数。
第一个参数为主机文件路径，第二个参数为通过 TFTP 暴露的名称：

```none
server.tftp ServeFile @path/to/file "filename"
```

:::{note}
The second parameter is optional and if it is not specified, the file will be exposed with its original name.
:::

同样，可通过 `ServeDirectory` 在 TFTP 上共享目录：

```none
server.tftp ServeDirectory @path/to/directory
```

:::{note}
Keep in mind that the built-in TFTP server does not handle uploading files from the guest to the host.
:::
