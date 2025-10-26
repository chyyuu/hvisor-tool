# zone list 命令

<cite>
**Referenced Files in This Document**   
- [tools/hvisor.c](file://tools/hvisor.c)
- [include/hvisor.h](file://include/hvisor.h)
- [include/zone_config.h](file://include/zone_config.h)
</cite>

## Table of Contents
1. [命令概述](#命令概述)
2. [工作原理](#工作原理)
3. [输出格式](#输出格式)
4. [辅助函数分析](#辅助函数分析)
5. [典型输出示例](#典型输出示例)
6. [系统监控用途](#系统监控用途)

## 命令概述

`hvisor zone list` 命令用于列出系统中所有活动的虚拟机（隔离区）的详细信息。该命令无需任何参数，通过调用 `zone_list` 函数实现，能够查询并展示当前运行的虚拟机状态，是系统监控和管理的重要工具。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L657-L684)

## 工作原理

`zone_list` 函数通过向 `/dev/hvisor` 设备文件发送 `HVISOR_ZONE_LIST` ioctl 命令来获取所有活动虚拟机的信息。函数首先检查参数数量，确保无额外参数传入。然后，它分配内存用于存储 `zone_info_t` 结构体数组，并通过 `open_dev()` 打开 hvisor 设备。核心操作是调用 `ioctl(fd, HVISOR_ZONE_LIST, &args)`，其中 `args` 是包含计数和缓冲区指针的 `zone_list_args_t` 结构体。ioctl 调用成功后，函数遍历返回的虚拟机信息数组，格式化并打印每个虚拟机的详细信息。

```mermaid
flowchart TD
Start([命令执行]) --> CheckArgs["检查参数数量"]
CheckArgs --> Validate{"参数数量为0?"}
Validate --> |否| ShowHelp["显示帮助信息"]
Validate --> |是| AllocMem["分配内存缓冲区"]
AllocMem --> OpenDev["打开 /dev/hvisor 设备"]
OpenDev --> CallIoctl["调用 ioctl(HVISOR_ZONE_LIST)"]
CallIoctl --> CheckResult{"调用成功?"}
CheckResult --> |否| PrintError["打印错误信息"]
CheckResult --> |是| PrintHeader["打印表格头部"]
PrintHeader --> LoopStart["开始遍历虚拟机数组"]
LoopStart --> FormatCPU["调用 print_cpu_list 格式化CPU列表"]
FormatCPU --> PrintRow["打印虚拟机信息行"]
PrintRow --> LoopCheck{"是否遍历完成?"}
LoopCheck --> |否| LoopStart
LoopCheck --> |是| Cleanup["释放内存并关闭设备"]
Cleanup --> End([命令结束])
ShowHelp --> End
PrintError --> Cleanup
```

**Diagram sources **
- [tools/hvisor.c](file://tools/hvisor.c#L657-L684)
- [include/hvisor.h](file://include/hvisor.h#L61-L62)

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L657-L684)
- [include/hvisor.h](file://include/hvisor.h#L61-L62)

## 输出格式

命令的输出采用表格形式，包含以下四列信息：

| 字段 | 说明 |
|------|------|
| zone_id | 虚拟机的唯一标识符，为无符号整数 |
| cpus | 分配给该虚拟机的CPU核心列表，以逗号分隔的可读格式显示 |
| name | 虚拟机的名称，最大长度为32个字符 |
| status | 虚拟机的当前状态，可能值为 "running" 或 "error" |

状态字段的含义如下：
- **running**: 表示虚拟机正在正常运行。
- **error**: 表示虚拟机处于错误状态，可能由于启动失败或运行时异常导致。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L670-L678)

## 辅助函数分析

`print_cpu_list` 是一个辅助函数，用于将CPU掩码（`__u64` 类型的位图）转换为人类可读的CPU列表字符串。该函数遍历CPU掩码的每一位，如果某位被置位（表示该CPU被分配），则将其CPU编号添加到输出缓冲区中。多个CPU编号之间用逗号和空格分隔。如果没有任何CPU被分配，则输出 "none"。该函数确保了CPU列表的清晰可读性。

```mermaid
flowchart TD
Start([函数入口]) --> Init["初始化变量<br/>found_cpu=0, buf=输出缓冲区"]
Init --> LoopStart["循环遍历CPU索引 i=0 到 MAX_CPUS-1"]
LoopStart --> CheckBit["检查 cpu_mask 第i位是否为1"]
CheckBit --> |否| NextCPU["i++"]
CheckBit --> |是| HasCPU{"是否已有CPU?"}
HasCPU --> |是| AddComma["添加逗号和空格"]
HasCPU --> |否| NoComma["不添加分隔符"]
AddComma --> WriteCPU
NoComma --> WriteCPU
WriteCPU["将CPU编号i写入缓冲区"]
WriteCPU --> UpdateBuf["更新缓冲区指针"]
UpdateBuf --> SetFound["设置 found_cpu=1"]
SetFound --> NextCPU
NextCPU --> LoopCheck{"i < MAX_CPUS 且<br/>缓冲区未满?"}
LoopCheck --> |是| LoopStart
LoopCheck --> |否| CheckFound{"found_cpu为0?"}
CheckFound --> |是| WriteNone["写入 'none'"]
CheckFound --> |否| EndBuf["确保字符串以\\0结尾"]
WriteNone --> EndBuf
EndBuf --> End([函数返回])
```

**Diagram sources **
- [tools/hvisor.c](file://tools/hvisor.c#L636-L654)

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L636-L654)

## 典型输出示例

执行 `hvisor zone list` 命令后，典型的输出如下所示：

```
|     zone_id     |       cpus        |       name        |     status     |
|               0 |                 0 |           root    |     running    |
|               1 |           1, 2    |        linux_vm   |     running    |
|               2 |                 3 |        ruxos_vm   |      error     |
```

此输出显示了三个虚拟机：
- ID为0的root虚拟机，运行在CPU 0上，状态正常。
- ID为1的linux_vm虚拟机，运行在CPU 1和2上，状态正常。
- ID为2的ruxos_vm虚拟机，运行在CPU 3上，但处于错误状态。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L670-L678)

## 系统监控用途

`hvisor zone list` 命令在系统监控和管理中具有重要用途。系统管理员可以使用该命令快速检查所有虚拟机的运行状态，识别处于错误状态的虚拟机以便进行故障排查。通过查看CPU分配情况，可以评估资源使用效率和负载均衡。此外，该命令的输出可以作为自动化脚本的基础，用于实现虚拟机状态的定期监控、告警和自动恢复。在多虚拟机环境中，该命令是日常运维不可或缺的工具。

**Section sources**
- [tools/hvisor.c](file://tools/hvisor.c#L657-L684)
- [include/zone_config.h](file://include/zone_config.h#L159-L164)