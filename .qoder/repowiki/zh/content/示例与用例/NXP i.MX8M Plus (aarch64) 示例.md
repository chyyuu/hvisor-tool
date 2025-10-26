# NXP i.MX8M Plus (aarch64) 示例

<cite>
**本文档引用的文件**  
- [gpu_on_root/README.md](file://examples/nxp-aarch64/gpu_on_root/README.md)
- [rpmsg/README.md](file://examples/nxp-aarch64/rpmsg/README.md)
- [zone1_linux.json](file://examples/nxp-aarch64/zone1_linux.json)
- [virtio_cfg.json](file://examples/nxp-aarch64/virtio_cfg.json)
- [gpu_on_root/linux2.json](file://examples/nxp-aarch64/gpu_on_root/linux2.json)
- [gpu_on_root/con_virtio.json](file://examples/nxp-aarch64/gpu_on_root/con_virtio.json)
- [gpu_on_root/imx8mp_aarch64.rs](file://examples/nxp-aarch64/gpu_on_root/imx8mp_aarch64.rs)
- [rpmsg/imx8mp_aarch64.rs](file://examples/nxp-aarch64/rpmsg/imx8mp_aarch64.rs)
- [driver/hvisor.c](file://driver/hvisor.c)
- [tools/rpmsg_demo.c](file://tools/rpmsg_demo.c)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心子用例分析](#核心子用例分析)
4. [虚拟机配置详解](#虚拟机配置详解)
5. [Virtio设备配置](#virtio设备配置)
6. [硬件抽象层适配](#硬件抽象层适配)
7. [完整启动流程](#完整启动流程)
8. [常见问题与调试建议](#常见问题与调试建议)

## 简介
本文档详细介绍了在NXP i.MX8M Plus平台上运行hvisor的两个核心示例：`gpu_on_root`和`rpmsg`。前者展示了如何在Root Linux中启用GPU并为虚拟机提供显示输出，后者演示了通过RPMSG机制实现A核与M核之间的通信。文档深入分析了相关配置文件、硬件抽象层代码及启动流程，并提供了常见问题的解决方案。

## 项目结构
`examples/nxp-aarch64`目录包含针对NXP i.MX8M Plus平台的示例配置，主要分为`gpu_on_root`和`rpmsg`两个子目录，分别对应GPU显示和RPMSG通信功能。公共配置文件如`zone1_linux.json`和`virtio_cfg.json`被多个示例共享。

```mermaid
graph TD
A[examples/nxp-aarch64] --> B[gpu_on_root]
A --> C[rpmsg]
A --> D[zone1_linux.json]
A --> E[virtio_cfg.json]
B --> F[linux2.json]
B --> G[con_virtio.json]
B --> H[imx8mp_aarch64.rs]
C --> I[imx8mp_aarch64.rs]
```

**图示来源**  
- [zone1_linux.json](file://examples/nxp-aarch64/zone1_linux.json)
- [virtio_cfg.json](file://examples/nxp-aarch64/virtio_cfg.json)

**本节来源**  
- [examples/nxp-aarch64](file://examples/nxp-aarch64)

## 核心子用例分析

### gpu_on_root 子用例
该用例的目标是在Root Linux中启用GPU，并通过Virtio-GPU设备为非Root Linux虚拟机提供显示输出能力。Root Linux使用`linux1.dts`设备树，其中包含HDMI和GPU等显示相关节点。非Root Linux虚拟机通过加载`linux2.json`配置启动，并利用Virtio机制访问图形资源。

**本节来源**  
- [gpu_on_root/README.md](file://examples/nxp-aarch64/gpu_on_root/README.md)

### rpmsg 子用例
该用例旨在演示Root Linux与M核（Cortex-M7）之间通过RPMSG（Remote Processor Messaging）机制进行通信。通过运行`rpmsg_demo`程序，A核（Cortex-A53）可以向M核发送消息并接收响应，实现跨核协同工作。

**本节来源**  
- [rpmsg/README.md](file://examples/nxp-aarch64/rpmsg/README.md)

## 虚拟机配置详解

### zone1_linux.json 配置
该文件定义了虚拟机的基本资源分配：
- **CPU拓扑**：分配CPU 2和3给虚拟机
- **内存映射**：
  - RAM区域：物理/虚拟地址 `0x50000000`，大小 `0x30000000`（768MB）
  - I/O区域：GPU寄存器映射 `0x30a60000`
  - Virtio设备MMIO：`0xa003c00` 和 `0xa003800`
- **中断分配**：使用中断号61（IPI）、75（网络）、76（控制台）、78（块设备）
- **GIC配置**：指定GICv3控制器基地址 `0x38800000`

**本节来源**  
- [zone1_linux.json](file://examples/nxp-aarch64/zone1_linux.json)

### linux2.json 配置
此配置文件为`gpu_on_root`用例定制，与`zone1_linux.json`基本一致，但增加了第三个Virtio设备（网络设备）的MMIO地址 `0xa003600`。

**本节来源**  
- [gpu_on_root/linux2.json](file://examples/nxp-aarch64/gpu_on_root/linux2.json)

## Virtio设备配置

### virtio_cfg.json 配置
该文件定义了Virtio设备的虚拟化配置：
- **块设备**：MMIO地址 `0xa003c00`，中断号78，镜像文件`rootfs2.ext4`
- **控制台设备**：MMIO地址 `0xa003800`，中断号76
- **网络设备**：MMIO地址 `0xa003600`，中断号75，TAP接口`tap0`
- **内存共享**：虚拟机间共享内存区域 `0x50000000` ~ `0x80000000`

**本节来源**  
- [virtio_cfg.json](file://examples/nxp-aarch64/virtio_cfg.json)

### con_virtio.json 配置
该文件是`virtio_cfg.json`的简化版本，仅启用块设备和控制台设备，用于基础通信场景。

**本节来源**  
- [gpu_on_root/con_virtio.json](file://examples/nxp-aarch64/gpu_on_root/con_virtio.json)

## 硬件抽象层适配

### imx8mp_aarch64.rs 文件分析
该Rust源文件为i.MX8M Plus平台提供了硬件抽象层配置：
- **Root Linux内存布局**：定义了8个内存区域，包括RAM、多个I/O总线及HDMI控制器
- **中断向量表**：`gpu_on_root`版本包含28个中断，`rpmsg`版本为20个，均包含GIC和外设中断
- **GIC配置**：统一设置GICD基地址 `0x38800000` 和GICR基地址 `0x38880000`
- **CPU亲和性**：Root Linux运行在CPU 0和1上，虚拟机运行在CPU 2和3上

两个子用例的`imx8mp_aarch64.rs`文件内容相似，但`rpmsg`版本注释掉了部分I/O区域以简化配置。

**本节来源**  
- [gpu_on_root/imx8mp_aarch64.rs](file://examples/nxp-aarch64/gpu_on_root/imx8mp_aarch64.rs)
- [rpmsg/imx8mp_aarch64.rs](file://examples/nxp-aarch64/rpmsg/imx8mp_aarch64.rs)

## 完整启动流程

### 内核模块加载
```bash
insmod hvisor.ko
```
此命令加载hvisor内核模块，模块初始化时会查找设备树中的`hvisor_virtio_device`节点以获取中断号。

**本节来源**  
- [driver/hvisor.c](file://driver/hvisor.c#L317-L358)

### Virtio守护进程启动
```bash
nohup ./hvisor virtio start con_virtio.json &
```
启动Virtio守护进程，根据配置文件初始化Virtio设备。

### 虚拟机启动
```bash
./hvisor zone start linux2.json && \
cat nohup.out | grep "char device" && \
script /dev/null && \
screen /dev/pts/0
```
启动虚拟机后，通过`screen`连接其控制台终端。

**本节来源**  
- [gpu_on_root/README.md](file://examples/nxp-aarch64/gpu_on_root/README.md)

### RPMSG通信测试
运行`rpmsg_demo`程序，创建端点并发送"hello, I am a53!"消息至M核。

```mermaid
sequenceDiagram
participant A53 as Cortex-A53
participant M7 as Cortex-M7
participant RPMSG as RPMSG总线
A53->>RPMSG : 创建端点(rpmsg-remote-m7)
RPMSG->>M7 : 通知远程处理器
A53->>RPMSG : 发送消息"hello, I am a53!"
RPMSG->>M7 : 传递消息
M7->>RPMSG : 回复响应
RPMSG->>A53 : 接收响应
```

**图示来源**  
- [tools/rpmsg_demo.c](file://tools/rpmsg_demo.c#L112-L157)

**本节来源**  
- [tools/rpmsg_demo.c](file://tools/rpmsg_demo.c)

## 常见问题与调试建议

### 设备树节点缺失
若未在设备树中添加`hvisor_virtio_device`节点，模块加载将失败并提示：
```
Critical: Missing device tree node!
   Please add the following to your device tree:
   hvisor_virtio_device {
       compatible = "hvisor";
       interrupts = <0x00 0x20 0x01>;
   };
```

**解决方案**：在设备树中添加上述节点。

**本节来源**  
- [driver/hvisor.c](file://driver/hvisor.c#L317-L358)

### 中断冲突
虚拟机配置中使用的中断号（如75、76、78）必须确保未被其他设备占用。可通过`cat /proc/interrupts`检查中断使用情况。

**调试建议**：修改`zone1_linux.json`中的中断号，并同步更新`virtio_cfg.json`。

### 内存映射错误
确保虚拟机内存区域`0x50000000`未被Linux内核过度占用。可通过`mem=1G`等参数限制Root Linux内存使用。

**本节来源**  
- [zone1_linux.json](file://examples/nxp-aarch64/zone1_linux.json)
- [virtio_cfg.json](file://examples/nxp-aarch64/virtio_cfg.json)