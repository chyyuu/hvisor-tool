# zone shutdown 命令

<cite>
**Referenced Files in This Document**   
- [tools/hvisor.c](file://tools/hvisor.c)
- [include/hvisor.h](file://include/hvisor.h)
- [include/zone_config.h](file://include/zone_config.h)
- [tools/include/log.h](file://tools/include/log.h)
</cite>

## 目录
1. [简介](#简介)
2. [命令语法与参数解析](#命令语法与参数解析)
3. [核心函数分析](#核心函数分析)
4. [与内核模块的通信机制](#与内核模块的通信机制)
5. [操作示例](#操作示例)
6. [错误处理与程序行为](#错误处理与程序行为)
7. [在虚拟机生命周期管理中的作用](#在虚拟机生命周期管理中的作用)

## 简介
`hvisor zone shutdown` 是一个用于终止指定虚拟机（隔离区）的管理命令。该命令是 `hvisor-tool` 工具的一部分，通过与内核中的 `hvisor` 模块进行交互，实现对虚拟机生命周期的控制。本文档将深入解析该命令的技术实现，特别是 `zone_shutdown` 函数的工作原理，阐明其如何接收虚拟机ID、调用内核接口以及处理执行结果。

## 命令语法与参数解析
`hvisor zone shutdown` 命令的正确语法格式如下：
```
hvisor zone shutdown -id <zone_id>
```

该命令要求提供 `-id` 选项和一个整数形式的 `<zone_id>` 参数。参数解析逻辑在 `zone_shutdown` 函数中实现：
1.  **参数数量与格式校验**：函数首先检查 `argc` 是否等于2，并验证 `argv[0]` 是否为字符串 `"-id"`。如果校验失败，将调用 `help(1)` 函数输出帮助信息并退出。
2.  **字符串到整数的转换**：使用 `sscanf` 函数将 `argv[1]`（即 `<zone_id>` 字符串）转换为无符号64位整数 (`__u64`) 并存储在 `zone_id` 变量中。`sscanf` 的格式化字符串 `"%llu"` 确保了字符串能被正确解析为长整型。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L622-L634)

## 核心函数分析
`zone_shutdown` 函数是实现该命令的核心逻辑，其定义位于 `tools/hvisor.c` 文件中。

```mermaid
flowchart TD
A[函数入口] --> B{参数校验<br>argc == 2 && argv[0] == "-id"?}
B --> |否| C[调用 help(1) 退出]
B --> |是| D[sscanf(argv[1], "%llu", &zone_id)]
D --> E[open_dev() 打开 /dev/hvisor]
E --> F[ioctl(fd, HVISOR_ZONE_SHUTDOWN, zone_id)]
F --> G{ioctl 返回值 err == 0?}
G --> |否| H[perror 输出错误信息]
G --> |是| I[无错误输出]
H --> J[close(fd)]
I --> J
J --> K[返回 err]
```

**Diagram sources**
- [tools/hvisor.c](file://tools/hvisor.c#L622-L634)

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L622-L634)

## 与内核模块的通信机制
`zone_shutdown` 命令通过 Linux 的 `ioctl` 系统调用与内核空间的 `hvisor` 模块进行通信。其通信机制如下：

1.  **设备文件打开**：函数调用 `open_dev()` 辅助函数，以读写模式 (`O_RDWR`) 打开 `/dev/hvisor` 设备文件。这会返回一个文件描述符 (`fd`)，作为后续 `ioctl` 调用的句柄。
2.  **ioctl 系统调用**：通过 `ioctl(fd, HVISOR_ZONE_SHUTDOWN, zone_id)` 发起系统调用。
    *   `fd`：上一步打开的设备文件描述符。
    *   `HVISOR_ZONE_SHUTDOWN`：这是一个预定义的 ioctl 命令码，用于标识“关闭虚拟机”的操作。该宏定义在 `include/hvisor.h` 中，其值为 `_IOW(1, 4, __u64)`，表示这是一个向内核写入数据的命令，命令组为1，序号为4，数据类型为 `__u64`。
    *   `zone_id`：通过 `sscanf` 解析得到的虚拟机ID，作为命令的参数传递给内核。
3.  **内核处理**：内核中的 `hvisor` 驱动模块接收到此 `ioctl` 请求后，会根据命令码 `HVISOR_ZONE_SHUTDOWN` 执行相应的处理逻辑，即查找并终止指定 `zone_id` 的虚拟机。

```mermaid
sequenceDiagram
participant CLI as 命令行
participant User as 用户空间 (hvisor-tool)
participant Kernel as 内核空间 (hvisor.ko)
CLI->>User : hvisor zone shutdown -id 1
User->>User : 解析参数，zone_id = 1
User->>User : open_dev() -> fd
User->>Kernel : ioctl(fd, HVISOR_ZONE_SHUTDOWN, 1)
Kernel->>Kernel : 执行虚拟机关闭逻辑
alt 成功
Kernel-->>User : ioctl 返回 0
User->>User : close(fd)
User-->>CLI : 命令成功退出
else 失败
Kernel-->>User : ioctl 返回非0错误码
User->>User : perror("zone_shutdown : ioctl failed")
User->>User : close(fd)
User-->>CLI : 命令失败退出
end
```

**Diagram sources**
- [tools/hvisor.c](file://tools/hvisor.c#L622-L634)
- [include/hvisor.h](file://include/hvisor.h#L68)

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L88-L95)
- [include/hvisor.h](file://include/hvisor.h#L68)

## 操作示例
以下是一个关闭ID为1的虚拟机的操作示例：

```bash
hvisor zone shutdown -id 1
```

执行此命令后，`hvisor-tool` 将尝试终止ID为1的虚拟机。如果操作成功，命令将静默退出（返回码为0）。如果操作失败，例如ID为1的虚拟机不存在，将输出错误信息。

## 错误处理与程序行为
`zone_shutdown` 函数实现了基本的错误处理机制：

*   **参数错误**：如果命令行参数不符合要求（如缺少 `-id` 或未提供ID），程序会调用 `help(1)` 函数，打印完整的使用帮助信息，然后以退出码1终止。
*   **ioctl 调用失败**：如果 `ioctl` 系统调用返回非零值（`err`），表明内核操作失败。此时，函数会调用 `perror("zone_shutdown: ioctl failed")`，将系统错误信息（如 "No such file or directory" 或 "Invalid argument"）输出到标准错误流。常见的失败原因包括提供的 `zone_id` 无效或目标虚拟机已不存在。
*   **程序返回值**：函数最终返回 `ioctl` 调用的返回值 `err`。在 `main` 函数中，这个返回值会被检查，非零值将导致整个程序以退出码1结束，符合Unix工具的惯例。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L622-L634)

## 在虚拟机生命周期管理中的作用
`zone shutdown` 命令是虚拟机生命周期管理中的关键一环，与 `zone start` 和 `zone list` 命令共同构成了对虚拟机的基本控制能力。

*   **资源释放**：当一个虚拟机被成功关闭后，`hvisor` 内核模块会释放该虚拟机占用的所有系统资源。这包括其分配的CPU核心、内存区域、中断号以及相关的数据结构。这确保了系统资源不会被已终止的虚拟机持续占用，从而可以被重新分配给其他虚拟机或宿主机使用。
*   **生命周期完整性**：该命令提供了优雅地终止虚拟机的能力，是实现虚拟机完整生命周期（创建、运行、暂停、恢复、终止）不可或缺的部分。它允许管理员或自动化脚本按需清理不再需要的虚拟机实例，维持系统的稳定和高效。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L622-L634)
- [include/zone_config.h](file://include/zone_config.h#L161)