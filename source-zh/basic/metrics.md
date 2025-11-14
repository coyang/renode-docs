# 指标分析器（Metrics analyzer）

Renode 支持从仿真中收集执行数据，并可对执行过程进行性能分析（profiling）。
当前支持的执行指标：

-   executed instructions,
-   memory accesses,
-   peripheral accesses,
-   exceptions.

## 性能分析（Profiling）

在 Renode 中启用性能分析，输入：

```
(monitor) machine EnableProfiler "path_to_dump_file"
```

运行仿真后，分析器将开始收集指标数据。步骤完成后关闭 Renode。
最终将获得包含收集指标的转储文件（dump）。

该转储可使用 {rsrc}`metrics_parser Python 库<tools/metrics_analyzer/metrics_parser/__init__.py>` 进行分析，或使用提供的辅助脚本进行可视化。

## 可视化（Visualizing）

使用 Renode 随附的可视化工具显示收集数据的图形表示，步骤如下：

### 额外先决条件

在 Renode 根目录下运行以下命令以安装指标可视化层的依赖：

```sh
python3 -m pip install --user -r tools/metrics_analyzer/metrics_visualizer/requirements.txt
```

### 运行脚本

运行以下脚本：

```sh
python3 tools/metrics_analyzer/metrics_visualizer/metrics-visualizer.py path_to_dump_file
```

随后会出现图形窗口，类似如下示例：

![image](img/metrics.png)
