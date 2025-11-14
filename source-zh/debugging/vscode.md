# 使用 Visual Studio Code 调试软件

在 Renode 仿真机器上使用 GDB 调试软件，同样适用于 VS Code 用户。

要在 Renode 中启用“一键调试”，需要适当配置 VS Code。

Renode 能运行任意软件，但为便于说明，本章采用一个示例配置：在为 nRF52840 板构建的 Zephyr RTOS 上运行 TFLite Micro 演示。

该配置由 4 个文件组成：
* .vscode/launch.json
* .vscode/tasks.json
* platform.resc
* debug.conf

示例配置文件位于 Renode 仓库的 `/tools/vscode_config/` 目录。

这些文件均包含内联注释以提供额外说明。

```{note}
Please note that JSON format does not support comments, but VSCode handles them without issue.
```

对于这些配置文件，VSCode 工作区根目录指的是运行 "west init" 的目录，即包含 Zephyr、modules、tools 等的目录——所有路径均相对于该位置。

请将配置文件放在工作区根目录，或相应调整脚本中的路径。

```{note}
The .vscode directory might be hidden in some file explorers.
```

## 启动配置（Launch configuration）

`launch.json` 文件描述名为 “Debug application in Renode” 的启动配置。
必要时，调整用于调试的 ELF 文件路径与 GDB 版本。

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug application in Renode",
            "type": "cppdbg",
            "request": "launch",
            "preLaunchTask": "Run Renode",
            "postDebugTask": "Close Renode",
            "miDebuggerServerAddress": "localhost:3333",
            "cwd": "${workspaceRoot}",
            "miDebuggerPath": "arm-zephyr-eabi-gdb",
            "program": "${workspaceRoot}/build/zephyr/zephyr.elf"
        }
    ]
}
```

## 定义任务（tasks）

示例 `tasks.json` 文件定义了三个任务：

1. "Build application" 是针对该场景的示例构建任务。
请按需调整。注意生成的二进制（需为 ELF 文件以便有效调试）会在 "platform.resc" 和 "launch.json" 中被引用。

1. "Run Renode" 在 "Build application" 完成后运行。
它启动 "platform.resc" 脚本并等待 GDB 服务器启动。
需要提供正确的 resc 脚本路径。

1. "Close Renode" 会在你关闭调试会话时触发，用于关闭 Renode；是否使用取决于个人偏好。可以在 "launch.json" 中移除/注释 "postDebugTask" 行以禁用。

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build application",
            "type": "shell",
            "command": "west",
            "args": [
                "build",
                "--pristine",
                "--board",
                "nrf52840dk_nrf52840",
                "zephyr/samples/modules/tflite-micro/hello_world",
                "--",
                "-DEXTRA_CONF_FILE=${workspaceFolder}/debug.conf"
            ],
            "problemMatcher": [
                "$gcc"
            ],
            "group": "build",
            "presentation": {
                "reveal": "always",
                "panel": "dedicated"
            }
        },
        {
            "label": "Run Renode",
            "type": "shell",
            "command": "renode",
            "args": [
                "${workspaceFolder}/platform.resc"
            ],
            "dependsOn": [
                "Build application"
            ],
            "isBackground": true,
            "problemMatcher": {
                "source": "Renode",
                "pattern": {
                    "regexp": ""
                },
                "background": {
                    "activeOnStart": true,
                    "beginsPattern": "Renode, version .*",
                    "endsPattern": ".*GDB server with all CPUs started on port.*"
                }
            },
            "group": "build",
            "presentation": {
                "reveal": "always",
                "panel": "dedicated"
            }
        },
        {
            "label": "Close Renode",
            "command": "echo ${input:terminate}",
            "type": "shell",
            "problemMatcher": []
        }
    ],
    "inputs": [
        {
            "id": "terminate",
            "type": "command",
            "command": "workbench.action.tasks.terminate",
            "args": "terminateAll"
        }
    ]
}
```

## Renode 仿真脚本 

"platform.resc" 是示例 Renode 仿真脚本：

```
$bin ?= $CWD/build/zephyr/zephyr.elf
include @scripts/single-node/nrf52840.resc

machine StartGdbServer 3333
```

它包含两个关键部分：
- 指定 ELF 文件；
- 在脚本末尾启动 GDB。
你需要根据具体需求调整该文件。

你可以使用该脚本设置完整仿真，也可以依赖预定义脚本。
多数 Renode 脚本使用 `bin` 变量来指定运行的可执行文件。
它还应与 `launch.json` 的配置保持一致。

## debug.conf

"debug.conf" 文件是面向 Zephyr 的配置。
用于在编译期间禁用优化，因为某些优化可能阻碍调试过程。
是否保留该文件取决于你选择优化的方式。
