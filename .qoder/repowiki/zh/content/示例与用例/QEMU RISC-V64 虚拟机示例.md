# QEMU RISC-V64 虚拟机示例

<cite>
**Referenced Files in This Document**   
- [linux2.json](file://examples/qemu-riscv64/linux2.json)
- [linux2-aia.json](file://examples/qemu-riscv64/linux2-aia.json)
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh)
- [README-zh.md](file://README-zh.md)
- [Makefile](file://Makefile)
- [driver/Makefile](file://driver/Makefile)
- [tools/Makefile](file://tools/Makefile)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文档详细介绍了在QEMU模拟的RISC-V64架构上运行虚拟机的配置与流程。重点分析了`linux2.json`和`linux2-aia.json`配置文件，解释了启用高级中断架构（AIA）对中断处理的影响。同时，文档阐述了`non-root.sh`脚本的作用，说明了如何配置宿主机环境以支持非特权用户运行虚拟机。此外，还提供了RISC-V64平台的交叉编译工具链要求和内核镜像准备步骤，演示了完整的虚拟机启动过程，并指出了RISC-V64平台特有的限制。

## 项目结构
本项目`hvisor-tool`是为[hvisor](https://github.com/syswonder/hvisor)超管理器提供命令行工具和内核模块的仓库。其主要结构分为三个部分：`tools`目录包含命令行工具及Virtio守护进程；`driver`目录包含与hvisor交互的内核模块；`examples`目录则提供了针对不同硬件平台（如QEMU、NXP、ZCU102）的虚拟机配置文件示例。本文档重点关注`examples/qemu-riscv64`目录下的RISC-V64平台配置。

**Section sources**
- [README-zh.md](file://README-zh.md#L1-L10)

## 核心组件
本项目的核心组件包括用于启动和管理虚拟机的`hvisor`命令行工具、与内核交互的`hvisor.ko`内核模块，以及用于配置虚拟机的JSON配置文件。对于RISC-V64平台，`examples/qemu-riscv64`目录下的`linux2.json`、`linux2-aia.json`和`non-root.sh`是关键的配置和启动脚本。

**Section sources**
- [README-zh.md](file://README-zh.md#L1-L10)
- [linux2.json](file://examples/qemu-riscv64/linux2.json#L1-L55)
- [linux2-aia.json](file://examples/qemu-riscv64/linux2-aia.json#L1-L55)
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh#L1-L13)

## 架构概述
该系统采用分层架构。在底层，`hvisor.ko`内核模块加载到宿主机（root zone0）的Linux内核中，作为用户态`hvisor`工具与底层hvisor超管理器之间的桥梁。用户通过`hvisor`命令行工具，依据JSON配置文件来定义和启动虚拟机（zones）。`non-root.sh`脚本则提供了一个自动化的启动流程，根据系统中断控制器的类型选择合适的虚拟机配置。

```mermaid
graph TB
subgraph "宿主机 (Zone0)"
direction TB
Kernel["Linux 内核"]
Module["hvisor.ko 内核模块"]
Tool["hvisor 命令行工具"]
Script["non-root.sh 脚本"]
end
subgraph "虚拟机 (Zone1)"
VM["Linux Guest VM"]
end
subgraph "超管理器"
HV["hvisor"]
end
Script --> Tool
Tool --> Module
Module --> HV
VM --> HV
HV --> VM
style Script fill:#f9f,stroke:#333
style Tool fill:#bbf,stroke:#333
style Module fill:#f96,stroke:#333
```

**Diagram sources**
- [README-zh.md](file://README-zh.md#L1-L10)
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh#L1-L13)
- [hvisor.ko](file://driver/hvisor.ko)

## 详细组件分析

### RISC-V64 虚拟机配置分析
RISC-V64虚拟机的配置由两个JSON文件定义：`linux2.json`和`linux2-aia.json`。这两个文件在结构上几乎完全相同，其核心差异在于对中断架构的支持。

#### 高级中断架构 (AIA) 配置对比
通过对比`linux2.json`和`linux2-aia.json`，可以发现两者的主要区别在于设备树文件（DTB）的路径和名称。`linux2.json`使用`./linux2.dtb`，而`linux2-aia.json`使用`./linux2-aia.dtb`。这表明，虚拟机是否启用AIA功能，关键在于其加载的设备树文件。AIA是RISC-V架构中用于支持更复杂中断处理的扩展，它引入了AIA（Advanced Interrupt Architecture）控制器，如APLIC（Advanced Platform-Level Interrupt Controller）。在`arch_config`字段中，两个文件都定义了`aplic_base`和`aplic_size`，这表明底层硬件支持AIA，但最终是否启用取决于内核和设备树的配置。`non-root.sh`脚本通过检查`/proc/interrupts`中是否存在"APLIC"来动态选择配置文件，实现了对AIA的智能支持。

**Section sources**
- [linux2.json](file://examples/qemu-riscv64/linux2.json#L1-L55)
- [linux2-aia.json](file://examples/qemu-riscv64/linux2-aia.json#L1-L55)

### non-root.sh 启动脚本分析
`non-root.sh`脚本是启动RISC-V64虚拟机的入口点。其主要作用是自动化虚拟机的启动流程。

#### 脚本功能与宿主机环境配置
该脚本首先挂载`/proc`文件系统，这对于后续读取`/proc/interrupts`至关重要。然后，它加载`hvisor.ko`内核模块，建立用户态工具与超管理器的通信通道。脚本的核心逻辑是通过`grep -q APLIC /proc/interrupts`检查宿主机内核是否启用了AIA中断控制器。如果检测到APLIC，则启动`linux2-aia.json`配置的虚拟机；否则，启动`linux2.json`配置的虚拟机。这确保了虚拟机配置与宿主机的中断架构相匹配。值得注意的是，此脚本本身需要`sudo`权限来执行`mount`和`insmod`操作，但它最终启动的虚拟机可以在非特权用户环境下运行，这得益于hvisor的权限分离设计。

```mermaid
flowchart TD
Start([开始]) --> MountProc["挂载 /proc 文件系统"]
MountProc --> LoadModule["加载 hvisor.ko 内核模块"]
LoadModule --> CheckAIA["检查 /proc/interrupts 中是否存在 APLIC"]
CheckAIA --> |存在| StartAIA["启动 linux2-aia.json"]
CheckAIA --> |不存在| StartNormal["启动 linux2.json"]
StartAIA --> End([结束])
StartNormal --> End
```

**Diagram sources**
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh#L1-L13)

**Section sources**
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh#L1-L13)
- [README-zh.md](file://README-zh.md#L1-L10)

### 交叉编译与内核镜像准备
要在x86主机上为RISC-V64平台构建工具，必须使用交叉编译工具链。

#### 工具链要求与编译步骤
根据项目`Makefile`，编译`hvisor-tool`需要指定`ARCH=riscv`。这会触发`tools/Makefile`和`driver/Makefile`中相应的规则，使用`riscv64-unknown-linux-gnu-`前缀的交叉编译工具链（如`riscv64-unknown-linux-gnu-gcc`）。编译命令为`make all ARCH=riscv KDIR=/path/to/riscv-linux`，其中`KDIR`指向RISC-V Linux内核的源码目录，用于编译内核模块`hvisor.ko`。编译完成后，`hvisor`可执行文件和`hvisor.ko`模块会被放置在`output/`目录下。内核镜像（如`Image-aia-6.10`）和设备树文件（`.dtb`）需要从RISC-V Linux内核的编译产物中获取，并放置在`non-root.sh`脚本所期望的路径下。

**Section sources**
- [Makefile](file://Makefile#L1-L90)
- [tools/Makefile](file://tools/Makefile#L1-L96)
- [driver/Makefile](file://driver/Makefile#L1-L35)
- [README-zh.md](file://README-zh.md#L1-L10)

## 依赖分析
本项目的主要依赖关系清晰。`hvisor`命令行工具和`hvisor.ko`内核模块都依赖于`KDIR`指定的RISC-V Linux内核源码进行编译。`non-root.sh`脚本依赖于`hvisor`工具、`hvisor.ko`模块以及正确的内核镜像和设备树文件的存在。虚拟机的正常运行依赖于宿主机内核对RISC-V架构和相应中断控制器（PLIC或AIA）的支持。

```mermaid
graph LR
KDIR["RISC-V Linux 内核源码"] --> Driver["driver/Makefile"]
KDIR --> Tools["tools/Makefile"]
Driver --> HvisorKo["hvisor.ko"]
Tools --> Hvisor["hvisor"]
HvisorKo --> NonRoot["non-root.sh"]
Hvisor --> NonRoot
NonRoot --> VM["虚拟机"]
VM --> DTB["linux2.dtb / linux2-aia.dtb"]
VM --> KernelImg["Image-aia-6.10"]
```

**Diagram sources**
- [Makefile](file://Makefile#L1-L90)
- [tools/Makefile](file://tools/Makefile#L1-L96)
- [driver/Makefile](file://driver/Makefile#L1-L35)
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh#L1-L13)

**Section sources**
- [Makefile](file://Makefile#L1-L90)
- [tools/Makefile](file://tools/Makefile#L1-L96)
- [driver/Makefile](file://driver/Makefile#L1-L35)

## 性能考虑
RISC-V64平台的性能受中断架构选择的影响。启用AIA可以提供更高效、可扩展的中断处理能力，尤其在多核和高I/O负载场景下。然而，AIA的配置和兼容性需要宿主机内核和设备树的共同支持。此外，Virtio设备的使用（如virtio-blk, virtio-net）能显著提升I/O性能，但根据`README-zh.md`，某些特性（如virtio-gpu）可能需要额外的编译选项（`VIRTIO_GPU=y`）和库支持（`libdrm`），且在RISC-V64平台上可能尚未完全成熟。

## 故障排除指南
常见问题包括内核模块加载失败、虚拟机启动报错或无法选择正确的配置。应首先检查`KDIR`路径是否正确并包含完整的内核源码。其次，确认交叉编译工具链已正确安装。对于`non-root.sh`脚本，需确保`/proc`已正确挂载，并检查`/proc/interrupts`的输出以验证AIA检测逻辑。如果虚拟机无法启动，应核对`kernel_filepath`和`dtb_filepath`在配置文件中的路径是否与实际文件位置一致。

**Section sources**
- [README-zh.md](file://README-zh.md#L1-L10)
- [non-root.sh](file://examples/qemu-riscv64/non-root.sh#L1-L13)
- [linux2.json](file://examples/qemu-riscv64/linux2.json#L1-L55)

## 结论
本文档详细阐述了在QEMU上运行RISC-V64虚拟机的完整流程。通过分析`linux2.json`和`linux2-aia.json`，明确了AIA对中断处理的影响，并通过`non-root.sh`脚本实现了配置的自动化。项目提供了清晰的交叉编译流程，但用户需注意RISC-V64平台特定的限制，例如某些Virtio特性可能需要额外配置。总体而言，该配置为在RISC-V64架构上进行虚拟化开发和测试提供了一个坚实的基础。