# zone start 命令

<cite>
**本文档引用的文件**   
- [hvisor.c](file://tools/hvisor.c)
- [zone_config.h](file://include/zone_config.h)
- [hvisor.c](file://driver/hvisor.c)
- [hvisor.h](file://include/hvisor.h)
- [def.h](file://include/def.h)
</cite>

## 目录
1. [简介](#简介)
2. [命令语法与参数](#命令语法与参数)
3. [核心函数实现分析](#核心函数实现分析)
4. [配置文件解析流程](#配置文件解析流程)
5. [内存镜像加载机制](#内存镜像加载机制)
6. [结构体填充与数据传递](#结构体填充与数据传递)
7. [ioctl 与内核交互](#ioctl-与内核交互)
8. [与 hvisor.ko 驱动的集成](#与-hvisorko-驱动的集成)
9. [系统启动流程中的位置](#系统启动流程中的位置)
10. [使用示例](#使用示例)
11. [返回状态说明](#返回状态说明)

## 简介
`hvisor zone start` 命令是 hvisor 工具的核心功能之一，用于根据 JSON 配置文件启动一个隔离区（Zone），即虚拟机实例。该命令通过解析用户提供的 JSON 配置，加载内核和设备树镜像到指定物理地址，并通过 ioctl 系统调用与内核模块 `hvisor.ko` 交互，最终通过超调用（hypercall）通知 Hypervisor 启动虚拟机。该命令确保了用户空间工具与内核 Hypervisor 之间的配置版本兼容性，是虚拟机生命周期管理的起点。

## 命令语法与参数
`hvisor zone start` 命令的标准语法如下：
```
hvisor zone start <config.json>
```
其中 `<config.json>` 是一个必需的参数，表示包含虚拟机完整配置的 JSON 文件的路径。该路径必须是绝对路径或相对于当前工作目录的相对路径，且文件必须存在并具有可读权限。此命令不接受其他选项，其所有配置信息均从指定的 JSON 文件中读取。

**Section sources**
- [hvisor.c](file://tools/hvisor.c#L587-L619)

## 核心函数实现分析
`zone start` 命令的逻辑主要由两个 C 函数实现：`zone_start` 和 `zone_start_from_json`。这两个函数协同工作，完成了从命令行解析到最终启动虚拟机的全过程。

### zone_start 函数
`zone_start` 函数是命令的入口点。它首先验证命令行参数的数量（必须为4个，包括命令本身）。随后，它会打开 `/dev/hvisor` 设备文件，并通过 `HVISOR_CONFIG_CHECK` ioctl 命令与内核模块进行配置版本检查。这是确保用户空间工具（hvisor-tool）与内核模块（hvisor.ko）兼容的关键步骤。如果版本不匹配（`CONFIG_MAGIC_VERSION` 不一致），命令将立即失败并报错。只有通过版本检查后，才会调用 `zone_start_from_json` 函数来处理具体的配置文件。

### zone_start_from_json 函数
`zone_start_from_json` 函数负责处理 JSON 配置文件的整个生命周期。它接收配置文件路径和一个指向 `zone_config_t` 结构体的指针。函数首先读取并解析 JSON 文件，然后逐项验证和填充 `zone_config_t` 结构体。在填充完成后，它会执行 `load_image_to_memory` 函数来加载内核和设备树镜像。最后，它会再次打开 `/dev/hvisor` 设备，并通过 `HVISOR_ZONE_START` ioctl 命令将填充好的配置结构体传递给内核。

```mermaid
sequenceDiagram
participant CLI as 命令行
participant zone_start as zone_start()
participant zone_start_from_json as zone_start_from_json()
participant Kernel as 内核(hvisor.ko)
CLI->>zone_start : 执行命令
zone_start->>zone_start : 检查参数
zone_start->>Kernel : ioctl(HVISOR_CONFIG_CHECK)
alt 版本匹配
Kernel-->>zone_start : 返回版本号
zone_start->>zone_start : 验证通过
zone_start->>zone_start_from_json : 调用
zone_start_from_json->>zone_start_from_json : 解析JSON
zone_start_from_json->>zone_start_from_json : 加载镜像
zone_start_from_json->>Kernel : ioctl(HVISOR_ZONE_START)
Kernel-->>zone_start_from_json : 返回结果
zone_start_from_json-->>zone_start : 返回结果
zone_start-->>CLI : 命令结束
else 版本不匹配
Kernel-->>zone_start : 返回错误
zone_start-->>CLI : 报错退出
end
```

**Diagram sources**
- [hvisor.c](file://tools/hvisor.c#L587-L619)
- [hvisor.c](file://tools/hvisor.c#L363-L584)
- [hvisor.c](file://driver/hvisor.c#L210-L243)

**Section sources**
- [hvisor.c](file://tools/hvisor.c#L587-L619)
- [hvisor.c](file://tools/hvisor.c#L363-L584)

## 配置文件解析流程
`zone_start_from_json` 函数使用 `cJSON` 库来解析 JSON 配置文件。解析流程严格遵循 `zone_config.h` 中定义的 `zone_config_t` 结构体。

1.  **文件读取与解析**：函数首先使用 `fopen` 和 `fread` 将整个 JSON 文件读入内存缓冲区，然后调用 `SAFE_CJSON_PARSE` 进行解析，生成一个 `cJSON` 对象树。
2.  **必填字段检查**：通过 `CHECK_JSON_NULL_ERR_OUT` 宏，函数检查所有必需的 JSON 字段是否存在，例如 `zone_id`, `cpus`, `name`, `kernel_filepath` 等。如果任何必填字段缺失，函数会记录错误并跳转到 `err_out` 标签进行清理和返回。
3.  **数据填充**：
    *   **基础信息**：`zone_id`, `name` 等直接赋值。
    *   **CPU 位图**：`cpus` 字段是一个数组，函数将其转换为一个位图（bitmask），每一位代表一个 CPU 核心。
    *   **内存区域**：`memory_regions` 数组中的每个对象被解析，并根据 `type` 字段（"ram", "io", "virtio"）映射为相应的 `MEM_TYPE_*` 枚举值，然后填充到 `memory_regions` 数组中。
    *   **中断**：`interrupts` 数组中的中断号被直接复制到 `interrupts` 数组。
    *   **IVC 配置**：`ivc_configs` 数组中的每一项被解析并填充到 `ivc_configs` 数组。
4.  **架构与PCI配置**：对于 ARM64 和 RISCV64 平台，函数会调用 `parse_arch_config` 来解析 GIC 或 PLIC 相关的配置。`parse_pci_config` 函数则用于解析 PCI 相关的地址和大小。

**Section sources**
- [hvisor.c](file://tools/hvisor.c#L363-L584)
- [zone_config.h](file://include/zone_config.h#L0-L164)

## 内存镜像加载机制
在解析完配置后，`zone_start_from_json` 函数会调用 `load_image_to_memory` 函数来加载内核（kernel）和设备树（dtb）镜像。

1.  **文件读取**：`load_image_to_memory` 函数使用 `read_file` 辅助函数将指定路径的镜像文件（如 `Image` 或 `system.dtb`）读取到内存缓冲区中。
2.  **内存映射**：函数打开 `/dev/mem` 设备文件，该文件提供了对物理内存的直接访问。然后，它使用 `mmap` 系统调用将目标物理地址（由 `load_paddr` 指定）映射到当前进程的虚拟地址空间。
3.  **数据拷贝**：使用 `memmove` 函数，将从文件读取的镜像内容拷贝到 `mmap` 映射得到的虚拟地址处。这实际上就是将数据写入了指定的物理内存。
4.  **清理**：拷贝完成后，函数会 `munmap` 释放虚拟内存映射，并关闭文件描述符。`read_file` 分配的缓冲区内存也会被释放。
5.  **返回大小**：函数返回镜像的实际大小，该大小会被记录在 `zone_config_t` 结构体的 `kernel_size` 或 `dtb_size` 字段中，供 Hypervisor 后续使用。

**Section sources**
- [hvisor.c](file://tools/hvisor.c#L109-L151)
- [hvisor.c](file://tools/hvisor.c#L363-L584)

## 结构体填充与数据传递
`zone_config_t` 结构体是用户空间与内核空间通信的核心数据结构。它在 `zone_start_from_json` 函数中被完全填充。

1.  **结构体定义**：该结构体在 `zone_config.h` 中定义，包含了虚拟机的所有配置信息，如ID、CPU位图、内存区域、中断、IVC配置、内核/DTB的加载地址和大小、入口点等。
2.  **填充过程**：如前所述，所有字段都从 JSON 配置文件中解析并填充。
3.  **数据传递**：填充完成后，这个结构体作为一个整体，通过 `ioctl` 系统调用的第三个参数传递给内核。在内核空间，`hvisor_zone_start` 函数会使用 `copy_from_user` 将用户空间的结构体安全地复制到内核空间的内存中。

```mermaid
classDiagram
class zone_config_t {
+__u32 zone_id
+__u64 cpus
+__u32 num_memory_regions
+memory_region_t memory_regions[64]
+__u32 num_interrupts
+__u32 interrupts[32]
+__u32 num_ivc_configs
+ivc_config_t ivc_configs[32]
+__u64 entry_point
+__u64 kernel_load_paddr
+__u64 kernel_size
+__u64 dtb_load_paddr
+__u64 dtb_size
+char name[32]
+arch_zone_config_t arch_config
+pci_config_t pci_config
+__u64 num_pci_devs
+__u64 alloc_pci_devs[32]
}
class memory_region_t {
+__u32 type
+__u64 physical_start
+__u64 virtual_start
+__u64 size
}
class ivc_config_t {
+__u32 ivc_id
+__u32 peer_id
+__u64 shared_mem_ipa
+__u64 control_table_ipa
+__u32 rw_sec_size
+__u32 out_sec_size
+__u32 interrupt_num
+__u32 max_peers
}
class pci_config_t {
+__u64 ecam_base
+__u64 ecam_size
+__u64 io_base
+__u64 io_size
+__u64 pci_io_base
+__u64 mem32_base
+__u64 mem32_size
+__u64 pci_mem32_base
+__u64 mem64_base
+__u64 mem64_size
+__u64 pci_mem64_base
}
zone_config_t --> memory_region_t : "包含"
zone_config_t --> ivc_config_t : "包含"
zone_config_t --> pci_config_t : "包含"
```

**Diagram sources**
- [zone_config.h](file://include/zone_config.h#L0-L164)

**Section sources**
- [zone_config.h](file://include/zone_config.h#L0-L164)
- [hvisor.c](file://tools/hvisor.c#L363-L584)

## ioctl 与内核交互
`ioctl` 系统调用是 `hvisor` 用户工具与 `hvisor.ko` 内核驱动进行通信的桥梁。

1.  **设备文件**：用户工具通过 `open("/dev/hvisor", O_RDWR)` 打开一个由内核驱动注册的字符设备。
2.  **ioctl 命令**：
    *   `HVISOR_CONFIG_CHECK` (0x80080006): 用于检查配置版本。这是一个 `IOR` 类型的 ioctl，表示从内核读取数据（版本号）。
    *   `HVISOR_ZONE_START` (0x40800003): 用于启动虚拟机。这是一个 `IOW` 类型的 ioctl，表示向内核写入数据（`zone_config_t` 结构体）。
3.  **内核处理**：在内核驱动 `hvisor.c` 中，`hvisor_ioctl` 函数根据传入的 `ioctl` 命令码进行分发。当收到 `HVISOR_ZONE_START` 时，它会调用 `hvisor_zone_start` 函数。
4.  **超调用**：`hvisor_zone_start` 函数在内核空间复制了用户配置后，会调用 `hvisor_call` 函数。`hvisor_call` 是一个内联汇编函数，它会根据不同的架构（ARM64, RISCV64, LOONGARCH64）生成相应的超调用指令（如 ARM64 的 `hvc #0x4856`），从而将控制权转交给 Hypervisor 固件层，并传递 `HVISOR_HC_START_ZONE` (2) 作为超调用号和配置结构体的物理地址。

```mermaid
flowchart TD
A["用户空间: hvisor tool"] --> |open| B["/dev/hvisor"]
B --> |ioctl(HVISOR_ZONE_START, &config)| C["内核空间: hvisor.ko"]
C --> D["hvisor_ioctl"]
D --> E["hvisor_zone_start"]
E --> F["copy_from_user(config)"]
F --> G["hvisor_call(HVISOR_HC_START_ZONE, pa(config))"]
G --> H["Hypervisor (EL2/EL3)"]
H --> I["启动虚拟机"]
```

**Diagram sources**
- [hvisor.h](file://include/hvisor.h#L57-L97)
- [hvisor.c](file://driver/hvisor.c#L210-L243)
- [hvisor.c](file://driver/hvisor.c#L133-L137)
- [def.h](file://include/def.h#L0-L56)

**Section sources**
- [hvisor.h](file://include/hvisor.h#L57-L97)
- [hvisor.c](file://driver/hvisor.c#L210-L243)
- [def.h](file://include/def.h#L0-L56)

## 与 hvisor.ko 驱动的集成
`hvisor.ko` 是一个内核模块，它为用户空间的 `hvisor` 工具提供了与 Hypervisor 交互的接口。

1.  **模块初始化**：当模块加载时，`hvisor_init` 函数会注册一个名为 `hvisor` 的杂项（misc）设备，创建 `/dev/hvisor` 文件，并注册一个中断处理程序用于处理来自 Hypervisor 的事件。
2.  **ioctl 接口**：模块通过 `hvisor_fops` 文件操作结构体暴露 `ioctl` 接口。`hvisor_ioctl` 函数是这个接口的核心，它将用户空间的请求分发给相应的内核函数。
3.  **数据通道**：除了 `ioctl`，该模块还实现了 `mmap` 接口，允许用户空间直接映射内核分配的共享内存区域（如 `virtio_bridge`），用于高效的数据交换。
4.  **事件通知**：内核模块可以通过信号（`SIGHVI`）向用户空间进程发送异步事件通知。

`hvisor zone start` 命令正是通过 `/dev/hvisor` 这个接口，利用 `ioctl` 调用，与 `hvisor.ko` 驱动进行紧密集成，最终实现对 Hypervisor 的控制。

**Section sources**
- [hvisor.c](file://driver/hvisor.c#L317-L358)
- [hvisor.c](file://driver/hvisor.c#L284-L315)
- [hvisor.c](file://driver/hvisor.c#L0-L53)

## 系统启动流程中的位置
在典型的系统启动流程中，`hvisor zone start` 命令通常在以下阶段执行：

1.  **内核启动**：宿主 Linux 内核正常启动。
2.  **模块加载**：`hvisor.ko` 内核模块被加载（通常通过 `insmod` 或 `modprobe`）。
3.  **Hypervisor 初始化**：Hypervisor 固件（运行在 EL2/EL3）已经初始化并准备好接收来自 EL1 内核的超调用。
4.  **用户空间准备**：宿主系统上的用户空间服务（如 systemd）启动，`hvisor` 工具可执行文件就绪。
5.  **虚拟机启动**：管理员或自动化脚本执行 `hvisor zone start /path/to/config.json` 命令。该命令触发上述的整个流程，最终导致 Hypervisor 创建并启动一个新的虚拟机实例。

因此，`zone start` 命令是用户空间主动发起虚拟机创建的触发点，位于系统启动流程的后期，即宿主操作系统完全运行之后。

## 使用示例
以下是一个启动 Linux 虚拟机的典型示例：

```bash
# 假设有一个名为 linux2.json 的配置文件
hvisor zone start /home/user/configs/linux2.json
```

该命令会：
1.  读取 `/home/user/configs/linux2.json` 文件。
2.  检查 `hvisor-tool` 与 `hvisor.ko` 的配置版本。
3.  加载配置中指定的 `Image` 内核镜像和 `system.dtb` 设备树镜像到内存。
4.  通过 ioctl 将配置发送给内核驱动。
5.  内核驱动通过超调用通知 Hypervisor 启动 ID 为 1 的虚拟机。

可以在 `examples/qemu-aarch64/with_virtio_blk_console/` 目录下找到类似的 `zone1_linux.json` 配置文件作为参考。

## 返回状态说明
`hvisor zone start` 命令的返回状态反映了命令执行的结果：

*   **成功 (返回 0)**：表示命令成功执行，Hypervisor 已收到启动请求。这并不保证虚拟机已经成功启动，但表示从用户工具到 Hypervisor 的整个调用链路是成功的。
*   **失败 (返回非0)**：表示命令执行失败。失败的原因可能包括：
    *   参数错误（如参数数量不对）。
    *   无法打开 `/dev/hvisor` 设备。
    *   配置版本不匹配。
    *   JSON 配置文件不存在或格式错误。
    *   JSON 文件中缺少必填字段或字段值无效。
    *   无法读取内核或设备树镜像文件。
    *   `ioctl` 系统调用失败（内核模块返回错误）。

当命令失败时，会通过 `log_error` 输出详细的错误信息，帮助用户诊断问题。

**Section sources**
- [hvisor.c](file://tools/hvisor.c#L587-L619)
- [hvisor.c](file://tools/hvisor.c#L363-L584)