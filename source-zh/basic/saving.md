(state-saving)=

# 状态保存与加载（State saving and loading）

Renode 允许将仿真状态保存到文件。

该文件可分享给他人并加载，以完整重现原始环境。
无需额外的二进制或配置文件。

将仿真状态保存为 `statefile.save`，运行：

```none
(monitor) Save @statefile.save
```

此文件可使用 `Load` 命令加载：

```none
(monitor) Load @statefile.save
```

也可在从 CLI 启动 Renode 时直接加载：

```sh
$ renode statefile.save
```

请注意，由某版本 Renode 创建的状态文件可能与其他版本不兼容。

需注意，加载状态文件会清空当前仿真，其效果等同于：

```none
(monitor) Clear
(monitor) Load @statefile.save
```

````{note}
加载状态后，需手动设置 Monitor 上下文并重新打开 UART 窗口：

```none
(monitor) mach set 0
(machine-0) showAnalyzer sysbus.uart
```
````

## 在测试中的状态保存

在定义复杂的 Robot 测试时，可以使用状态保存与加载机制。
详见 {ref}`测试用例依赖 <robot-dependencies>` 章节。

## 加载 gzip 压缩的保存文件

Renode 也支持加载使用 gzip 压缩的快照。

加载方式与常规保存文件相同：

```none
(monitor) Load @statefile.save.gz
```

或直接从 CLI 加载：

```sh
$ renode statefile.save.gz
```
