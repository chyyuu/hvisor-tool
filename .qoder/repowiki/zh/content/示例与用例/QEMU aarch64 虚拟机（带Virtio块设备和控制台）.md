# QEMU aarch64 虚拟机（带Virtio块设备和控制台）

<cite>
**本文档引用文件**  
- [zone1_linux.json](file://examples/qemu-aarch64/with_virtio_blk_console/zone1_linux.json)
- [virtio_cfg.json](file://examples/qemu-aarch64/with_virtio_blk_console/virtio_cfg.json)
- [qemu_aarch64.rs](file://examples/qemu-aarch64/with_virtio_blk_console/qemu_aarch64.rs)
- [virtio_blk.c](file://tools/virtio_blk.c)
- [virtio_console.c](file://tools/virtio_console.c)
- [README-zh.md](file://README-zh.md)
- [Makefile](file://Makefile)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [虚拟机配置解析](#虚拟机配置解析)
4. [Virtio设备配置详解](#virtio设备配置详解)
5. [QEMU平台硬件抽象定制](#qemu平台硬件抽象定制)
6. [完整构建与启动流程](#完整构建与启动流程)
7. [功能验证与调试](#功能验证与调试)
8. [性能瓶颈分析与优化建议](#性能瓶颈分析与优化建议)
9. [结论](#结论)

## 简介
本文档详细介绍了在QEMU模拟的aarch64平台上运行Linux虚拟机，并启用Virtio-blk和Virtio-console设备的完整用例。通过分析`zone1_linux.json`和`virtio_cfg.json`配置文件，结合`qemu_aarch64.rs`中的平台定义，全面阐述了从工具链编译到虚拟机启动、功能验证的全过程。重点解析了Virtio设备的后端实现机制，并提供了性能优化建议。

**Section sources**
- [README-zh.md](file://README-zh.md#L0-L147)

## 项目结构
`hvisor-tool`项目包含命令行工具、内核模块和多个平台的配置示例。核心目录包括：
- `driver/`：hvisor内核模块源码
- `examples/`：不同平台的配置文件示例，本文重点关注`qemu-aarch64/with_virtio_blk_console/`
- `tools/`：命令行工具及Virtio守护进程实现
- `include/` 和 `tools/include/`：公共头文件

**Section sources**
- [README-zh.md](file://README-zh.md#L0-L147)

## 虚拟机配置解析
`zone1_linux.json`文件定义了ID为1的Linux虚拟机的完整配置。

### 基本信息
- **名称**: `linux2`
- **区域ID**: `1`
- **CPU核心**: `[2, 3]`，表示虚拟机将使用物理CPU 2和3

### 内存配置
虚拟机拥有两块内存区域：
1. **RAM区域**:
   - 物理起始地址: `0x50000000`
   - 虚拟起始地址: `0x50000000`
   - 大小: `0x30000000` (约768MB)
2. **Virtio MMIO区域**:
   - 物理起始地址: `0xa000000`
   - 虚拟起始地址: `0xa000000`
   - 大小: `0x4000` (16KB)

### 中断配置
虚拟机使用的中断号为`[76, 78]`，分别用于Virtio-console和Virtio-blk设备。

### 镜像与启动参数
- **内核镜像路径**: `./Image`
- **设备树镜像路径**: `./linux2.dtb`
- **内核加载物理地址**: `0x50400000`
- **设备树加载物理地址**: `0x50000000`
- **入口点**: `0x50400000`

### 架构特定配置
配置了GICv3中断控制器的基地址和大小，包括GICD、GICR和GITS组件，并明确指定为AArch64模式。

**Section sources**
- [zone1_linux.json](file://examples/qemu-aarch64/with_virtio_blk_console/zone1_linux.json#L0-L35)

## Virtio设备配置详解
`virtio_cfg.json`文件定义了为虚拟机提供的Virtio设备。

### 区域与内存映射
- **区域ID**: `1`，与`zone1_linux.json`中的ID对应
- **内存映射**: 将虚拟机的IPA（内部物理地址）`0x50000000`映射到宿主机的相同地址，大小为`0x30000000`

### Virtio-blk设备
- **类型**: `blk`
- **MMIO地址**: `0xa003c00`
- **长度**: `0x200` (512字节)
- **中断号**: `78`
- **镜像文件**: `rootfs2.ext4`
- **状态**: `enable`

该配置指示Virtio守护进程创建一个块设备，其后端存储为`rootfs2.ext4`磁盘镜像文件。

### Virtio-console设备
- **类型**: `console`
- **MMIO地址**: `0xa003800`
- **长度**: `0x200` (512字节)
- **中断号**: `76`
- **状态**: `enable`

该配置创建一个虚拟串口控制台，其后端通过PTY（伪终端）实现。

**Section sources**
- [virtio_cfg.json](file://examples/qemu-aarch64/with_virtio_blk_console/virtio_cfg.json#L0-L30)

## QEMU平台硬件抽象定制
`qemu_aarch64.rs`文件为QEMU aarch64平台定义了硬件抽象层。

### 根区域配置
- **DTB加载地址**: `0xa0000000`
- **内核加载地址**: `0xa0400000`
- **入口点**: `0xa0400000`
- **CPU掩码**: `(1 << 0) | (1 << 1)`，表示使用CPU 0和1

### 内存区域定义
定义了三个内存区域：
1. **主RAM**: `0x50000000` 开始，大小 `0x70000000` (1.75GB)
2. **串口IO**: `0x9000000` 开始，大小 `0x1000`
3. **Virtio IO**: `0xa000000` 开始，大小 `0x4000`

### 中断配置
定义了根区域使用的9个中断号，包括用于Virtio唤醒的中断。

### GIC配置
详细配置了GICv3控制器的各个组件基地址和大小，如GICD、GICR、GICC、GICH、GICV和GITS。

### PCI配置
定义了PCIe配置空间（ECAM）、IO空间和内存空间的基地址和大小。

**Section sources**
- [qemu_aarch64.rs](file://examples/qemu-aarch64/with_virtio_blk_console/qemu_aarch64.rs#L0-L66)

## 完整构建与启动流程
本节提供从编译到启动的完整步骤。

### 编译工具链
在x86主机上执行以下命令进行交叉编译：
```bash
make all ARCH=arm64 LOG=LOG_WARN KDIR=/path/to/linux/source
```
此命令将编译`hvisor`命令行工具和`hvisor.ko`内核模块。

### 启动步骤
1. **加载内核模块**:
   ```bash
   insmod hvisor.ko
   ```
2. **挂载必要文件系统**:
   ```bash
   mount -t proc proc /proc
   mount -t sysfs sysfs /sys
   mkdir -p /dev/pts
   mount -t devpts devpts /dev/pts
   ```
3. **启动Virtio守护进程**:
   ```bash
   nohup ./hvisor virtio start virtio_cfg.json &
   ```
4. **启动虚拟机**:
   ```bash
   ./hvisor zone start zone1_linux.json
   ```

**Section sources**
- [README-zh.md](file://README-zh.md#L0-L147)
- [Makefile](file://Makefile#L0-L89)

## 功能验证与调试
### 控制台登录验证
启动后，通过以下命令查看Virtio-console的PTY终端：
```bash
cat nohup.out | grep "char device"
```
输出将显示类似`char device redirected to /dev/pts/x`的信息。使用`screen /dev/pts/x`即可连接到虚拟机的控制台。

### 块设备挂载验证
在虚拟机内部，可以使用`dmesg | grep virtio`检查Virtio-blk设备是否被识别。通常设备名为`/dev/vda`。使用以下命令挂载：
```bash
mount /dev/vda1 /mnt
```
确认`/mnt`目录下存在预期的文件系统内容。

### 调试信息
- `nohup.out`文件记录了Virtio守护进程的详细日志。
- `log_info`和`log_error`等宏在`virtio_blk.c`和`virtio_console.c`中提供了丰富的调试信息。

**Section sources**
- [README-zh.md](file://README-zh.md#L0-L147)
- [virtio_blk.c](file://tools/virtio_blk.c#L0-L260)
- [virtio_console.c](file://tools/virtio_console.c#L0-L219)

## 性能瓶颈分析与优化建议
### 可能的I/O性能瓶颈
1. **同步I/O操作**: `virtio_blk.c`中的`preadv`和`pwritev`是同步调用，可能阻塞处理线程。
2. **单线程处理**: `blkproc_thread`为每个块设备创建一个线程，但多个请求仍由单个线程串行处理。
3. **文件系统开销**: 使用`ext4`镜像文件会引入宿主机文件系统的额外开销。

### 优化方案
1. **使用`cache=none`选项**: 在QEMU或类似环境中，直接使用`cache=none`可以绕过宿主机页缓存，减少数据复制，提高性能。
2. **异步I/O**: 将`preadv`/`pwritev`替换为异步I/O（如`io_uring`），可以显著提升并发性能。
3. **多队列支持**: 实现Virtio多队列（multiqueue）以利用多核CPU并行处理I/O请求。
4. **直接访问原始设备**: 使用原始块设备（如`/dev/sdb`）代替镜像文件，可以消除文件系统层的开销。

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L140-L163)

## 结论
本文档详细阐述了在QEMU aarch64平台上使用hvisor运行带Virtio设备的Linux虚拟机的完整流程。通过分析`zone1_linux.json`和`virtio_cfg.json`配置文件，明确了虚拟机的硬件资源分配和Virtio设备的后端实现。`qemu_aarch64.rs`文件展示了如何为特定平台定制硬件抽象。完整的构建和启动步骤确保了用例的可复现性。最后，指出了潜在的I/O性能瓶颈并提出了有效的优化建议，为生产环境部署提供了指导。