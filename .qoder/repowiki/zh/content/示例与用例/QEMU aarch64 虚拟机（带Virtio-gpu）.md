# QEMU aarch64 虚拟机（带Virtio-gpu）

<cite>
**本文档中引用的文件**
- [zone1_ruxos_display.json](file://examples/qemu-aarch64/with_virtio_gpu/zone1_ruxos_display.json)
- [virtio_cfg_ruxos.json](file://examples/qemu-aarch64/with_virtio_gpu/virtio_cfg_ruxos.json)
- [qemu_aarch64.rs](file://examples/qemu-aarch64/with_virtio_gpu/qemu_aarch64.rs)
- [virtio_gpu.c](file://tools/virtio_gpu/virtio_gpu.c)
- [virtio_gpu.h](file://tools/include/virtio_gpu.h)
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c)
- [virtio.c](file://tools/virtio.c)
- [zone_config.h](file://include/zone_config.h)
</cite>

## 目录
1. [简介](#简介)
2. [GPU配置文件解析](#gpu配置文件解析)
3. [Virtio-gpu设备初始化](#virtio-gpu设备初始化)
4. [图形命令流处理机制](#图形命令流处理机制)
5. [DRM/KMS渲染后端实现](#drm/kms渲染后端实现)
6. [虚拟机图形应用运行与验证](#虚拟机图形应用运行与验证)
7. [性能调优与问题排查](#性能调优与问题排查)

## 简介
本文档详细介绍了在QEMU环境中为aarch64架构虚拟机启用Virtio-gpu支持的高级用例。通过分析`zone1_ruxos_display.json`和`virtio_cfg_ruxos.json`配置文件，深入解析GPU相关参数设置，并结合`qemu_aarch64.rs`和Virtio-gpu驱动代码，阐述平台初始化过程中对GPU设备的支持机制。文档还涵盖了libdrm依赖编译、`virtio_gpu`守护进程启动、图形应用运行验证以及性能优化等内容。

## GPU配置文件解析

### zone1_ruxos_display.json配置分析
该配置文件定义了名为`ruxos_display`的虚拟机区域（zone），其ID为1，分配了CPU 2。内存区域包括32MB的RAM和多个IO区域，其中物理地址`0xa000000`处的`virtio`类型内存区域用于Virtio设备通信。

GIC中断控制器配置为v3版本，基地址为`0x8000000`，大小为`0x10000`，GICR基地址为`0x80a0000`，GITS基地址为`0x8080000`。虚拟机内核镜像和设备树文件的加载地址分别为`0x50080000`和`0x50000000`，入口点为`0x40080000`。

**Section sources**
- [zone1_ruxos_display.json](file://examples/qemu-aarch64/with_virtio_gpu/zone1_ruxos_display.json#L1-L78)

### virtio_cfg_ruxos.json配置分析
该文件配置了ID为1的虚拟机区域的Virtio设备。其中GPU设备的配置包括：
- **物理地址**：`0xa003400`
- **长度**：`0x200`
- **中断号**：74
- **显示模式**：宽度1280像素，高度800像素
- **状态**：启用

此配置将GPU设备映射到虚拟机的指定物理地址，并通过中断74进行通信，定义了1280x800的显示分辨率。

**Section sources**
- [virtio_cfg_ruxos.json](file://examples/qemu-aarch64/with_virtio_gpu/virtio_cfg_ruxos.json#L1-L24)

## Virtio-gpu设备初始化

### 平台初始化过程
`qemu_aarch64.rs`文件定义了aarch64架构下虚拟机的配置常量。根区域的DTB加载地址为`0xa0000000`，内核加载地址为`0xa0400000`，入口点为`0xa0400000`。内存区域包括512MB的RAM、串口IO和Virtio设备IO。

GIC配置与`zone1_ruxos_display.json`一致，PCI配置定义了ECAM、IO和内存映射区域。这些配置在虚拟机启动时被加载，为Virtio-gpu设备提供必要的硬件环境。

```mermaid
graph TD
A[虚拟机启动] --> B[加载qemu_aarch64.rs配置]
B --> C[设置内存区域]
C --> D[配置GIC中断控制器]
D --> E[初始化PCI总线]
E --> F[加载内核和设备树]
F --> G[跳转到入口点]
```

**Diagram sources**
- [qemu_aarch64.rs](file://examples/qemu-aarch64/with_virtio_gpu/qemu_aarch64.rs#L1-L67)

### Virtio-gpu设备创建
在`virtio.c`中，`create_virtio_device`函数根据设备类型创建相应的Virtio设备。对于`VirtioTGPU`类型，调用`init_gpu_dev`初始化GPU设备，并传入从JSON配置解析的`GPURequestedState`参数。

`init_gpu_dev`函数分配`GPUDev`结构体，初始化配置参数，设置扫描输出（scanout）的默认宽度和高度为1280x800，并启用第一个扫描输出。同时初始化资源列表和命令队列，为后续的图形处理做好准备。

```mermaid
sequenceDiagram
participant VM as 虚拟机
participant HV as 虚拟机监控器
participant GPU as Virtio-gpu设备
VM->>HV : 请求创建Virtio-gpu设备
HV->>HV : 调用create_virtio_device
HV->>HV : 调用init_gpu_dev
HV->>HV : 初始化GPUDev结构体
HV->>GPU : 返回设备句柄
GPU->>VM : 设备准备就绪
```

**Diagram sources**
- [virtio.c](file://tools/virtio.c#L290-L350)
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L24-L90)
- [virtio_gpu.h](file://tools/include/virtio_gpu.h#L214)

**Section sources**
- [virtio.c](file://tools/virtio.c#L290-L350)
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L24-L90)
- [virtio_gpu.h](file://tools/include/virtio_gpu.h#L214)

## 图形命令流处理机制

### 命令队列与异步处理
Virtio-gpu设备使用两个virtqueue：控制队列（index 0）和光标队列（index 1）。当控制队列收到请求时，`virtio_gpu_ctrl_notify_handler`被调用，它禁用通知，循环处理队列中的所有请求。

每个请求通过`process_descriptor_chain`函数转换为`iovec`结构，然后封装成`GPUCommand`并加入命令队列。处理完成后，通过条件变量`gpu_cond`唤醒处理线程。

```mermaid
flowchart TD
A[前端发送命令] --> B{控制队列有请求?}
B --> |是| C[禁用通知]
C --> D[处理描述符链]
D --> E[创建GPUCommand]
E --> F[加入命令队列]
F --> G[唤醒处理线程]
G --> H[启用通知]
H --> I[注入中断]
I --> J[前端接收响应]
```

**Diagram sources**
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L186-L212)
- [virtio_gpu_async.c](file://tools/virtio_gpu/virtio_gpu_async.c#L1-L74)

### 命令处理线程
`virtio_gpu_handler`是GPU设备的处理线程，它在一个无限循环中等待命令。当条件变量被信号唤醒时，它从命令队列头部取出一个`GPUCommand`，调用`virtio_gpu_simple_process_cmd`进行处理。

处理完成后，如果处理的请求数达到`VIRTIO_GPU_MAX_REQUEST_BEFORE_KICK`（16个），则向前端注入中断，通知其处理完成。这种批量处理机制减少了中断频率，提高了性能。

**Section sources**
- [virtio_gpu_async.c](file://tools/virtio_gpu/virtio_gpu_async.c#L1-L74)
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L186-L212)

## DRM/KMS渲染后端实现

### DRM设备初始化
`virtio_gpu_init`函数负责初始化DRM/KMS后端。它首先打开`/dev/dri/card0`设备文件，获取DRM资源。然后遍历连接器（connector），找到已连接的显示设备。

接着获取编码器（encoder）和CRTC（阴极射线管控制器），并将这些信息存储在`GPUScanout`结构中。最后创建处理线程、条件变量和互斥锁，完成异步处理框架的初始化。

```mermaid
classDiagram
class GPUDev {
+GPUConfig config
+GPUScanout scanouts[1]
+GPURequestedState requested_states[1]
+TAILQ_HEAD resource_list
+TAILQ_HEAD command_queue
+int scanouts_num
+uint64_t hostmem
+int enabled_scanout_bitmask
+pthread_t gpu_thread
+pthread_cond_t gpu_cond
+pthread_mutex_t queue_mutex
+bool close
}
class GPUScanout {
+uint32_t width, height
+uint32_t x, y
+uint32_t resource_id
+GPUUpdateCursor cursor
+HvCursor* current_cursor
+GPUFrameBuffer frame_buffer
+int card0_fd
+drmModeCrtc* crtc
+drmModeEncoder* encoder
+drmModeConnector* connector
}
class GPUFrameBuffer {
+uint32_t fb_id
+uint32_t format
+uint32_t bytes_pp
+uint32_t width, height
+uint32_t stride
+uint32_t offset
+uint32_t drm_dumb_size
+uint32_t drm_dumb_handle
+void* fb_addr
+bool enabled
}
GPUDev "1" *-- "1..*" GPUScanout
GPUScanout "1" *-- "1" GPUFrameBuffer
```

**Diagram sources**
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L92-L184)
- [virtio_gpu.h](file://tools/include/virtio_gpu.h#L100-L180)

### 帧缓冲区创建与刷新
当虚拟机通过`VIRTIO_GPU_CMD_SET_SCANOUT`命令设置扫描输出时，`virtio_gpu_set_scanout`函数被调用。它检查资源ID的有效性，然后调用`virtio_gpu_do_set_scanout`更新扫描输出参数。

在`virtio_gpu_resource_flush`处理刷新命令时，如果帧缓冲区未创建，则调用`virtio_gpu_create_drm_framebuffer`。该函数使用`DRM_IOCTL_MODE_CREATE_DUMB`创建哑缓冲区，`DRM_IOCTL_MODE_MAP_DUMB`映射内存，最后通过`drmModeAddFB`创建帧缓冲区对象。

刷新时，`virtio_gpu_copy_and_flush`将资源数据复制到帧缓冲区内存，并调用`drmModeSetCrtc`将CRTC连接到连接器，完成画面显示。

**Section sources**
- [virtio_gpu.c](file://tools/virtio_gpu/virtio_gpu.c#L300-L450)
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L92-L184)

## 虚拟机图形应用运行与验证

### 启动virtio_gpu守护进程
要启用Virtio-gpu支持，需要确保编译时启用了`ENABLE_VIRTIO_GPU`宏。这通常通过在编译选项中添加`-DENABLE_VIRTIO_GPU`实现。同时需要链接libdrm库，以提供DRM/KMS API支持。

`virtio_start_from_json`函数从JSON配置文件启动Virtio设备，包括GPU设备。它解析`virtio_cfg_ruxos.json`，创建相应的Virtio设备，并初始化其运行环境。

### 运行图形应用与3D加速验证
在虚拟机内部，可以运行基本的图形应用来验证Virtio-gpu功能。例如，运行一个简单的绘图程序，它会创建2D资源、设置扫描输出、传输图像数据并刷新显示。

要验证3D加速，可以运行支持OpenGL ES的应用或基准测试。虽然当前实现主要支持2D渲染，但Virtio-gpu协议为3D加速预留了扩展空间（如`VIRTIO_GPU_F_VIRGL`特性）。

**Section sources**
- [virtio.c](file://tools/virtio.c#L600-L650)
- [virtio_gpu.h](file://tools/include/virtio_gpu.h#L40)

## 性能调优与问题排查

### 减少缓冲区交换延迟
为了减少缓冲区交换延迟，可以采取以下措施：
1. **批量处理命令**：通过`VIRTIO_GPU_MAX_REQUEST_BEFORE_KICK`参数控制批量处理的请求数量，平衡延迟和吞吐量。
2. **优化内存映射**：`virtio_gpu_create_mapping_iov`函数将虚拟机内存映射到宿主机的`iovec`，应确保映射高效。
3. **双缓冲**：虽然当前实现未启用，但可以通过实现双缓冲机制来避免画面撕裂。

### 常见问题排查
#### 渲染卡顿
- **检查DRM设备**：确保`/dev/dri/card0`存在且可访问。
- **验证资源创建**：检查`virtio_gpu_resource_create_2d`是否成功创建资源。
- **监控命令队列**：如果命令队列积压，可能需要调整处理线程优先级。

#### 驱动兼容性问题
- **确认Virtio特性**：检查虚拟机驱动是否支持`VIRTIO_RING_F_INDIRECT_DESC`等必要特性。
- **验证显示模式**：确保请求的分辨率（1280x800）被物理显示器支持。
- **检查中断配置**：确认中断74正确配置且未被其他设备占用。

**Section sources**
- [virtio_gpu.c](file://tools/virtio_gpu/virtio_gpu.c#L1-L865)
- [virtio_gpu_base.c](file://tools/virtio_gpu/virtio_gpu_base.c#L1-L377)
- [virtio.c](file://tools/virtio.c#L1-L1326)