# 测试 Zephyr 的 PTP 支持

本教程将指导你如何使用 Renode 运行一组测试，以验证 Zephyr 的 [TSN/PTP 支持](https://en.wikipedia.org/wiki/Precision_Time_Protocol)。

## 准备工作

开始测试前，请按照 {doc}`../advanced/building_from_sources` 下载并构建 Renode。

该测试套件使用 [Robot Framework](https://robotframework.org/)，并可通过单个脚本运行。

要创建你自己的 Zephyr 可执行文件进行测试，请遵循 [Zephyr 入门指南](https://docs.zephyrproject.org/latest/getting_started/index.html)。

测试需要两个从 `zephyr/samples/net/gptp` 示例构建的 Zephyr ELF 文件，目标板为 `sam_e70_xplained`。

要进行构建，请创建两个 overlay 配置文件：一个用于 Grand Master 节点，另一个用于从节点。

Grand Master 配置（gm.conf）：

    CONFIG_NET_GPTP_GM_CAPABLE=y
    CONFIG_ETH_SAM_GMAC_RANDOM_MAC=y

    CONFIG_NET_CONFIG_MY_IPV4_ADDR="192.0.2.1"
    CONFIG_NET_CONFIG_MY_IPV6_ADDR="2001:db8::1"
    CONFIG_NET_GPTP_NEIGHBOR_PROP_DELAY_THR=200000

从节点配置（slave.conf）：

    CONFIG_NET_GPTP_GM_CAPABLE=n
    CONFIG_ETH_SAM_GMAC_RANDOM_MAC=y

    CONFIG_NET_CONFIG_MY_IPV4_ADDR="192.0.2.2"
    CONFIG_NET_CONFIG_MY_IPV6_ADDR="2001:db8::2"
    CONFIG_NET_GPTP_NEIGHBOR_PROP_DELAY_THR=200000

按照 Zephyr 文档构建这些示例。
例如，要构建 Grand Master 应用，运行：

    west build --board sam_e70_xplained -- -DOVERLAY_CONFIG=gm.conf

## 测试套件

该套件在两块通过以太网连接的 SAM E70 节点上执行一组测试。包含如下测试：

* 节点应发送 PDelay 请求数据包
* 从节点应通过调用特定 Zephyr 回调接受 Grand Master 节点
* 主节点应发送具有期望参数的 Announce 数据包
* 主节点应发送格式正确的 Sync 与 Sync Follow Up 数据包
* 主节点应按有效间隔发送 Sync 数据包
* 从节点应将其时钟同步到主节点

### 运行测试

要启动测试，在 Renode 根目录下运行如下命令：

    renode-test tests/platforms/SAME70.robot

这将运行完整的测试套件。
测试结束后，结果保存在 `output/tests/report.html`。

要切换测试中使用的二进制文件，可编辑提供的 `.robot` 文件。
或者，如果不想修改文件，可以使用 `--variable` 开关来指定要使用的文件：

    renode-test --variable ZEPHYR_MASTER_ELF:path/to/zephyr.elf --variable ZEPHYR_SLAVE_ELF:path/to/another/zephyr.elf tests/platforms/SAME70.robot
