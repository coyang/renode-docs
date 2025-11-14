# 运行你的第一个演示（demo）

你的 Renode 安装中包含若干示例脚本，位于 [scripts/ 目录](https://github.com/renode/renode/tree/master/scripts)（例如，若你通过 Linux 包安装，它通常在你电脑的 `/opt/renode/scripts`）。

你可以使用 `include` 或 `start` 命令（分别有简写 `i` 与 `s`），并以脚本路径作为参数来运行这些演示（路径默认相对于 Renode 安装目录和你当前的工作目录）。
例如，运行单节点的 STM32F4 Discovery 演示：

```none
s @scripts/single-node/stm32f4_discovery.resc
```

别忘了使用 `Tab` 自动补全，它会提示可用的演示脚本。

演示所用的二进制文件托管在我们的服务器上；在加载脚本前设置 `$bin` 变量（或在脚本内修改其值）即可替换为你自己的二进制文件。

你可以自由地将提供的演示脚本复制到你偏好的目录并按需修改；它们通常仅使用相对于 Renode 安装目录的路径，因此即使在不同位置也能正常工作。

你也可以通过将脚本路径传给 `renode` 命令来运行脚本——这等价于启动 Renode 并执行 `include @/path/to/script.resc`（注意你需要手动启动仿真）。
