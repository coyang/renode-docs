# 来宾 CPU 缓存建模

Renode 可对内存访问（由执行跟踪子系统生成）进行事后分析，以模拟 CPU 缓存行为并生成使用统计。

要在仿真中生成内存访问跟踪，在 `resc` 文件中添加以下行：

```none
cpu MaximumBlockSize 1
cpu CreateExecutionTracing "tracer" $ORIGIN/trace.log PCAndOpcode
tracer TrackMemoryAccesses
```

```{note}
将 `cpu` 替换为你希望分析的内核名称（来自 `repl` 文件）。
```

随后可将生成的 `trace.log` 文件传递给[Renode 缓存建模分析器](https://github.com/renode/renode/tree/master/tools/guest_cache)。
注意在运行分析器前需安装 `requirements.txt` 中列出的依赖。

分析器可使用内置预设：

```sh
./renode_cache_interface.py trace.log presets 'fu740.u74'
```

预设保存在 [`presets.py`](https://github.com/renode/renode/blob/master/tools/guest_cache/src/presets.py) 文件中。
如需创建新的预设，添加一个条目：

```python
'new_preset': {
    'l1d': Cache(
        name='l1i,name',            # 缓存名称——供 `printd` 调试辅助使用
        cache_width=15,             # 缓存地址位宽（位数）
        block_width=6,              # 缓存块位宽（位数）
        memory_width=64,            # 主存地址位宽（位数）
        lines_per_set=2,            # 两路组相联
        replacement_policy="FIFO"   # 替换策略
        ),
    'flush_opcodes': {
        0x1000: 'd',                # 在执行 `0x1000` 操作码后刷新 `l1d`
    },
    'invalidate_on_io': True        # 进行内存映射 I/O 操作时刷新数据缓存
}
```

这将仅创建数据缓存的预设；你可通过添加 `l1i` 对象增加指令缓存。
关于使用预设配置缓存的更多信息，请参考 [`cache.py`](https://github.com/renode/renode/blob/master/tools/guest_cache/src/cache.py) 文件中的文档。
当前仅支持一级（L1）指令与数据缓存。

也可通过 CLI 参数配置缓存：

```sh
./renode_cache_interface.py trace.log config            \
                          --memory_width 64             \
                          --l1i_cache_width 15          \
                          --l1i_block_width 6           \
                          --l1i_lines_per_set 4         \
                          --l1i_replacement_policy LRU  \
                          --l1d_cache_width 15          \
                          --l1d_block_width 6           \
                          --l1d_lines_per_set 8         \
                          --l1d_replacement_policy LRU
```

关于通过 CLI 配置缓存的更多信息，请查看 `./renode_cache_interface.py trace.log config --help` 的输出。

以下为分析的示例输出：

```none
$ ./renode_cache_interface.py trace.log presets fu740.u74
l1i,u74 configuration:
Cache size:          32768 bytes
Block size:          64 bytes
Number of lines:     512
Number of sets:      128 (4 lines per set)
Replacement policy:  RAND

l1d,u74 configuration:
Cache size:          32768 bytes
Block size:          64 bytes
Number of lines:     512
Number of sets:      64 (8 lines per set)
Replacement policy:  RAND

Instructions read: 174620452
Total memory operations: 68952483 (read: 50861775, write 18090708)
Total I/O operations: 1875 (read: 181, write 1694)

l1i,u74 results:
Misses: 168
Hits: 174620284
Invalidations: 3
Hit ratio: 100.0%

l1d,u74
Misses: 17320212
Hits: 51632271
Invalidations: 17319700
Hit ratio: 74.88%
```

也可通过传入 `--output <filaname>` 标志生成 JSON 输出文件：

```js
{
   "l1i,u74":{
      "hit":174620284,
      "miss":168,
      "invalidations":3
   },
   "l1d,u74":{
      "hit":51632271,
      "miss":17320212,
      "invalidations":17319700
   }
}
```
