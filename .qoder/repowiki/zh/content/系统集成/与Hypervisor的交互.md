# 与Hypervisor的交互

<cite>
**本文档引用的文件**   
- [hvisor.h](file://include/hvisor.h)
- [def.h](file://include/def.h)
- [hvisor.c](file://driver/hvisor.c)
- [virtio.c](file://tools/virtio.c)
</cite>

## 目录
1. [简介](#简介)
2. [超级调用实现机制](#超级调用实现机制)
3. [ioctl命令与超级调用码映射](#ioctl命令与超级调用码映射)
4. [跨层通信数据结构](#跨层通信数据结构)
5. [完整调用链分析](#完整调用链分析)
6. [中断与信号处理](#中断与信号处理)

## 简介
本文档深入解析hvisor-tool与底层Hypervisor的交互机制，重点阐述通过`hvisor_call`超级调用进行通信的实现原理。文档详细描述了ARM64、RISC-V和LoongArch平台的特定实现，并解释了ioctl命令与超级调用码的映射关系。

## 超级调用实现机制

### 平台特定实现
`hvisor_call`函数在不同架构平台上有不同的实现方式，通过内联汇编直接触发超级调用指令。

```mermaid
flowchart TD
A["hvisor_call(code, arg0, arg1)"] --> B{平台判断}
B --> |ARM64| C["hvc #0x4856"]
B --> |RISC-V| D["ecall"]
B --> |LoongArch| E[".word 0x002b8000"]
C --> F["返回x0寄存器值"]
D --> G["返回a1寄存器值"]
E --> H["返回a0寄存器值"]
```

**Diagram sources**
- [def.h](file://include/def.h#L47-L54)
- [hvisor.h](file://include/hvisor.h#L86-L94)

**Section sources**
- [def.h](file://include/def.h#L47-L54)
- [hvisor.h](file://include/hvisor.h#L86-L94)

### ARM64平台实现
在ARM64架构中，使用`hvc #0x4856`指令触发超级调用，参数通过x0、x1、x2寄存器传递，返回值从x0寄存器获取。

### RISC-V平台实现
在RISC-V架构中，使用`ecall`指令触发超级调用，参数通过a0、a1、a2寄存器传递，返回值从a1寄存器获取。

### LoongArch平台实现
在LoongArch架构中，使用`.word 0x002b8000`指令触发超级调用，参数通过a0、a1、a2寄存器传递，返回值从a0寄存器获取。

## ioctl命令与超级调用码映射

### 映射关系表
| ioctl命令 | 超级调用码 | 功能描述 |
|---------|---------|--------|
| HVISOR_INIT_VIRTIO | HVISOR_HC_INIT_VIRTIO (0) | 初始化virtio设备 |
| HVISOR_FINISH_REQ | HVISOR_HC_FINISH_REQ (1) | 完成virtio请求 |
| HVISOR_ZONE_START | HVISOR_HC_START_ZONE (2) | 启动区域(zone) |
| HVISOR_ZONE_SHUTDOWN | HVISOR_HC_SHUTDOWN_ZONE (3) | 关闭区域 |
| HVISOR_ZONE_LIST | HVISOR_HC_ZONE_LIST (4) | 获取区域列表 |
| HVISOR_CONFIG_CHECK | HVISOR_HC_CONFIG_CHECK (6) | 检查配置 |

**Section sources**
- [hvisor.h](file://include/hvisor.h#L64-L73)

### 映射机制分析
ioctl命令通过驱动程序的`hvisor_ioctl`函数转换为相应的超级调用码，形成用户空间与Hypervisor之间的桥梁。

```mermaid
sequenceDiagram
participant User as 用户空间
participant Driver as 驱动程序
participant Hypervisor as Hypervisor
User->>Driver : ioctl(HVISOR_ZONE_START)
Driver->>Driver : hvisor_zone_start()
Driver->>Hypervisor : hvisor_call(HVISOR_HC_START_ZONE)
Hypervisor-->>Driver : 返回结果
Driver-->>User : ioctl返回
```

**Diagram sources**
- [hvisor.h](file://include/hvisor.h#L64-L73)
- [hvisor.c](file://driver/hvisor.c#L114-L137)

## 跨层通信数据结构

### device_req结构体
`device_req`结构体用于表示设备请求，包含源CPU、地址、大小、值、源区域等信息。

```c
struct device_req {
    __u64 src_cpu;
    __u64 address; // 区域的IPA
    __u64 size;
    __u64 value;
    __u32 src_zone;
    __u8 is_write;
    __u8 need_interrupt;
    __u16 padding;
};
```

**Section sources**
- [hvisor.h](file://include/hvisor.h#L26-L35)

### virtio_bridge结构体
`virtio_bridge`结构体是virtio通信的核心数据结构，包含请求和响应的环形缓冲区。

```c
struct virtio_bridge {
    __u32 req_front;
    __u32 req_rear;
    __u32 res_front;
    __u32 res_rear;
    struct device_req req_list[MAX_REQ];
    struct device_res res_list[MAX_REQ];
    __u64 cfg_flags[MAX_CPUS];
    __u64 cfg_values[MAX_CPUS];
    __u64 mmio_addrs[MAX_DEVS];
    __u8 mmio_avail;
    __u8 need_wakeup;
};
```

**Section sources**
- [hvisor.h](file://include/hvisor.h#L42-L55)

### 共享内存机制
`virtio_bridge`结构体通过mmap系统调用在用户空间和内核空间之间共享，实现高效的通信。

```mermaid
graph LR
A[用户空间] < --> |共享内存| B[virtio_bridge]
B < --> |超级调用| C[Hypervisor]
D[设备请求] --> B
B --> E[设备响应]
```

**Diagram sources**
- [hvisor.h](file://include/hvisor.h#L42-L55)
- [hvisor.c](file://driver/hvisor.c#L32-L32)
- [virtio.c](file://tools/virtio.c#L38-L38)

## 完整调用链分析

### 启动区域调用链
从用户命令到超级调用执行的完整调用链展示了各组件的协作关系。

```mermaid
sequenceDiagram
participant User as 用户
participant Tool as hvisor-tool
participant Driver as 驱动程序
participant Hypervisor as Hypervisor
User->>Tool : hvisor zone start
Tool->>Driver : ioctl(HVISOR_ZONE_START)
Driver->>Driver : hvisor_zone_start()
Driver->>Driver : copy_from_user()
Driver->>Hypervisor : hvisor_call(HVISOR_HC_START_ZONE)
Hypervisor-->>Driver : 返回结果
Driver-->>Tool : ioctl返回
Tool-->>User : 命令完成
```

**Diagram sources**
- [hvisor.c](file://driver/hvisor.c#L114-L137)
- [virtio.c](file://tools/virtio.c)

**Section sources**
- [hvisor.c](file://driver/hvisor.c#L114-L137)

### 初始化virtio调用链
初始化virtio设备的调用链展示了共享内存的建立过程。

```mermaid
sequenceDiagram
participant User as 用户
participant Tool as hvisor-tool
participant Driver as 驱动程序
participant Hypervisor as Hypervisor
User->>Tool : hvisor virtio init
Tool->>Driver : ioctl(HVISOR_INIT_VIRTIO)
Driver->>Driver : hvisor_init_virtio()
Driver->>Driver : 分配virtio_bridge内存
Driver->>Hypervisor : hvisor_call(HVISOR_HC_INIT_VIRTIO)
Hypervisor-->>Driver : 返回结果
Driver->>Tool : ioctl返回
Tool->>Driver : mmap共享内存
Driver-->>Tool : mmap成功
Tool-->>User : 初始化完成
```

**Diagram sources**
- [hvisor.c](file://driver/hvisor.c#L37-L53)
- [hvisor.c](file://driver/hvisor.c#L210-L243)

## 中断与信号处理

### 中断处理流程
当Hypervisor需要通知用户空间时，通过中断和信号机制实现异步通信。

```mermaid
flowchart TD
A[Hypervisor] --> |触发中断| B[中断处理程序]
B --> C{检查设备ID}
C --> |匹配| D[准备信号信息]
D --> E[发送SIGHVI信号]
E --> F[用户空间进程]
F --> G[处理设备请求]
```

**Section sources**
- [hvisor.c](file://driver/hvisor.c#L250-L280)

### 信号处理机制
驱动程序使用`send_sig_info`函数向用户空间进程发送SIGHVI信号，通知有新的设备请求需要处理。

**Section sources**
- [hvisor.c](file://driver/hvisor.c#L250-L280)