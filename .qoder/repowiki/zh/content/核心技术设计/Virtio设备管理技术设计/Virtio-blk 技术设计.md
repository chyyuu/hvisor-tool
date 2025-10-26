# Virtio-blk 技术设计

<cite>
**本文档中引用的文件**   
- [virtio_blk.c](file://tools/virtio_blk.c)
- [virtio_blk.h](file://tools/include/virtio_blk.h)
- [virtio.c](file://tools/virtio.c)
- [virtio.h](file://tools/include/virtio.h)
</cite>

## 目录
1. [简介](#简介)
2. [核心组件](#核心组件)
3. [BlkDev 数据结构设计](#blkdev-数据结构设计)
4. [virtio_blk_init 初始化流程](#virtio_blk_init-初始化流程)
5. [virtio_blk_notify_handler 通知处理机制](#virtio_blk_notify_handler-通知处理机制)
6. [块 I/O 请求处理流程](#块-i/o-请求处理流程)
7. [virtio_blk_handle_req 请求处理分析](#virtio_blk_handle_req-请求处理分析)
8. [I/O 完成与中断注入](#i/o-完成与中断注入)
9. [完整读请求时序图](#完整读请求时序图)
10. [性能与线程模型](#性能与线程模型)
11. [错误处理机制](#错误处理机制)

## 简介
Virtio-blk 是一种半虚拟化块设备接口，用于在虚拟机（VM）和宿主机之间高效地传输块级 I/O 请求。本技术设计文档详细阐述了 `virtio_blk_init` 函数如何初始化块设备，包括打开后端镜像文件或块设备，并将其与 VirtIODevice 关联。文档深入解析了 `virtio_blk_handle_req` 函数如何处理来自虚拟机的块 I/O 请求，根据 `VIRTIO_BLK_T_IN`、`VIRTIO_BLK_T_OUT` 等操作类型，使用 `process_descriptor_chain` 解析请求描述符链，并调用 `preadv`/`pwritev` 执行实际的读写操作。同时，文档解释了 `BlkDev` 数据结构的设计，以及 `init_blk_dev` 函数如何为其分配和初始化资源。

## 核心组件
Virtio-blk 的核心组件包括 `BlkDev` 数据结构、`virtio_blk_init` 初始化函数、`virtio_blk_notify_handler` 通知处理器以及 `blkproc_thread` 工作线程。这些组件协同工作，实现了从虚拟机接收 I/O 请求到在宿主机上执行实际 I/O 操作的完整流程。

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L124-L260)
- [virtio_blk.h](file://tools/include/virtio_blk.h#L43-L52)

## BlkDev 数据结构设计
`BlkDev` 结构体是 Virtio-blk 设备的核心数据结构，它封装了设备的配置、状态和运行时资源。

```mermaid
classDiagram
class BlkDev {
+BlkConfig config
+int img_fd
+pthread_t tid
+pthread_mutex_t mtx
+pthread_cond_t cond
+TAILQ_HEAD(, blkp_req) procq
+int close
}
class BlkConfig {
+uint64_t capacity
+uint64_t size_max
+uint32_t seg_max
}
class blkp_req {
+TAILQ_ENTRY(blp_req) link
+struct iovec* iov
+int iovcnt
+uint64_t offset
+uint32_t type
+uint16_t idx
}
BlkDev --> BlkConfig : "包含"
BlkDev --> blkp_req : "包含处理队列"
```

**Diagram sources**
- [virtio_blk.h](file://tools/include/virtio_blk.h#L43-L52)

**Section sources**
- [virtio_blk.h](file://tools/include/virtio_blk.h#L43-L52)

## virtio_blk_init 初始化流程
`virtio_blk_init` 函数负责初始化 Virtio-blk 设备的后端。它接收一个 `VirtIODevice` 指针和一个指向后端镜像文件路径的字符串。

```mermaid
flowchart TD
Start([virtio_blk_init]) --> OpenFile["打开镜像文件<br/>open(img_path, O_RDWR)"]
OpenFile --> CheckFD["检查文件描述符<br/>img_fd == -1?"]
CheckFD --> |失败| LogError1["记录错误并返回"]
CheckFD --> |成功| StatFile["获取文件状态<br/>fstat(img_fd, &st)"]
StatFile --> CheckStat["检查stat结果"]
CheckStat --> |失败| LogError2["记录错误并返回"]
CheckStat --> |成功| CalcSize["计算块大小<br/>blk_size = st.st_size / 512"]
CalcSize --> SetConfig["设置设备配置<br/>dev->config.capacity = blk_size"]
SetConfig --> SetCloseHandler["设置关闭回调<br/>vdev->virtio_close = virtio_blk_close"]
SetCloseHandler --> LogInfo["记录初始化信息"]
LogInfo --> ReturnSuccess["返回 0"]
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L140-L163)

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L140-L163)

## virtio_blk_notify_handler 通知处理机制
当虚拟机向 virtqueue 写入新的请求时，会触发 MMIO 写操作，最终调用 `virtio_blk_notify_handler`。该函数是处理新请求的入口点。

```mermaid
sequenceDiagram
participant VM as 虚拟机
participant VQ as VirtQueue
participant Handler as virtio_blk_notify_handler
participant BlkDev as BlkDev
VM->>VQ : 写入请求描述符链
VQ->>Handler : 触发通知
Handler->>Handler : virtqueue_disable_notify(vq)
loop 处理所有可用请求
Handler->>Handler : virtq_blk_handle_one_request(vq)
Handler->>Handler : 将请求加入临时队列 procq
end
Handler->>Handler : virtqueue_enable_notify(vq)
Handler->>BlkDev : pthread_mutex_lock(&blkDev->mtx)
Handler->>BlkDev : TAILQ_CONCAT(&blkDev->procq, &procq)
Handler->>BlkDev : pthread_cond_signal(&blkDev->cond)
Handler->>BlkDev : pthread_mutex_unlock(&blkDev->mtx)
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L222-L245)

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L222-L245)

## 块 I/O 请求处理流程
Virtio-blk 的 I/O 请求处理流程是一个多阶段的过程，从虚拟机通知开始，到宿主机完成 I/O 并通知虚拟机结束。

```mermaid
flowchart TD
A[虚拟机写入请求] --> B[virtio_blk_notify_handler]
B --> C[解析描述符链]
C --> D[创建 blkp_req]
D --> E[加入 BlkDev procq 队列]
E --> F[唤醒 blkproc_thread]
F --> G[blkproc_thread 从 procq 取出请求]
G --> H[根据 type 调用 preadv/pwritev]
H --> I[执行实际 I/O]
I --> J[complete_block_operation]
J --> K[update_used_ring]
K --> L[virtio_inject_irq]
L --> M[虚拟机收到中断]
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L166-L220)
- [virtio.c](file://tools/virtio.c#L885-L925)

## virtio_blk_handle_req 请求处理分析
`virtq_blk_handle_one_request` 函数负责解析单个请求的描述符链。它使用 `process_descriptor_chain` 函数将分散的描述符转换为一个连续的 `iovec` 数组。

```mermaid
sequenceDiagram
participant VQ as VirtQueue
participant Handler as virtq_blk_handle_one_request
participant Process as process_descriptor_chain
VQ->>Handler : 调用 virtq_blk_handle_one_request
Handler->>Process : 调用 process_descriptor_chain(vq, ...)
Process->>Process : 遍历描述符链
Process->>Process : 检查 VRING_DESC_F_INDIRECT
alt 是间接描述符
Process->>Process : 读取间接表
Process->>Process : 遍历间接表中的描述符
else 直接描述符
Process->>Process : 直接复制描述符
end
Process-->>Handler : 返回 iov 和 flags
Handler->>Handler : 验证描述符数量和标志
Handler->>Handler : 提取 BlkReqHead
Handler->>Handler : 计算偏移量 offset = hdr->sector * 512
Handler->>Handler : 设置 blkp_req 字段
Handler-->>VQ : 返回 blkp_req
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L166-L220)
- [virtio.c](file://tools/virtio.c#L437-L522)

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L166-L220)

## I/O 完成与中断注入
当 I/O 操作完成后，系统需要通过更新 used ring 并注入中断来通知虚拟机。

```mermaid
sequenceDiagram
participant BlkThread as blkproc_thread
participant Complete as complete_block_operation
participant VQ as VirtQueue
participant IRQ as virtio_inject_irq
BlkThread->>Complete : 调用 complete_block_operation
Complete->>Complete : 设置状态字节 *vstatus
Complete->>VQ : 调用 update_used_ring(vq, req->idx, written_len + 1)
Complete->>BlkDev : 检查 procq 是否为空
alt procq 为空
Complete->>IRQ : 调用 virtio_inject_irq(vq)
end
Complete->>Complete : 释放 req 和 iov 内存
IRQ->>IRQ : 检查是否需要中断
IRQ->>IRQ : 将中断请求加入 res_list
IRQ->>Hypervisor : 调用 ioctl(ko_fd, HVISOR_FINISH_REQ)
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L20-L42)
- [virtio.c](file://tools/virtio.c#L885-L925)

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L20-L42)

## 完整读请求时序图
以下时序图展示了从虚拟机发起读请求到宿主机完成读取并返回数据的完整流程。

```mermaid
sequenceDiagram
participant VM as 虚拟机
participant VQ as VirtQueue
participant Notify as virtio_blk_notify_handler
participant BlkDev as BlkDev
participant Thread as blkproc_thread
participant Host as 宿主机文件系统
participant IRQ as virtio_inject_irq
VM->>VQ : 写入 IN 请求描述符链
VQ->>Notify : 触发通知
Notify->>Notify : 禁用通知
loop 处理所有请求
Notify->>Notify : 解析描述符链
Notify->>Notify : 创建 blkp_req
Notify->>BlkDev : 将请求加入 procq
end
Notify->>Notify : 启用通知
Notify->>BlkDev : 发送条件变量信号
Thread->>BlkDev : 等待并获取请求
Thread->>Host : 调用 preadv(dev->img_fd, ...)
Host-->>Thread : 返回读取的数据
Thread->>VQ : 调用 update_used_ring
Thread->>IRQ : 调用 virtio_inject_irq (因为 procq 为空)
IRQ->>VM : 注入中断
VM->>VQ : 处理 used ring 条目
VM->>VM : 读取完成，数据可用
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L140-L245)
- [virtio.c](file://tools/virtio.c#L885-L925)

## 性能与线程模型
Virtio-blk 采用生产者-消费者模式和专用工作线程来处理 I/O 请求，以实现高性能和低延迟。

```mermaid
erDiagram
VIRTIO_QUEUE ||--o{ BLK_REQUEST : "包含"
BLK_REQUEST }|--o{ BLKDEV_PROCQ : "加入"
BLKDEV_PROCQ ||--|| BLKPROC_THREAD : "消费"
BLKDEV_PROCQ {
string TAILQ_HEAD
}
BLK_REQUEST {
string iov
int iovcnt
uint64_t offset
uint32_t type
}
BLKDEV_PROCQ {
string TAILQ_HEAD
}
BLKPROC_THREAD {
string pthread_t
}
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L98-L121)
- [virtio_blk.h](file://tools/include/virtio_blk.h#L43-L52)

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L98-L121)

## 错误处理机制
Virtio-blk 实现了全面的错误处理机制，确保在各种异常情况下系统的稳定性和数据的完整性。

```mermaid
flowchart TD
A[错误发生] --> B{错误类型}
B --> |文件打开失败| C[log_error, 返回 -1]
B --> |fstat 失败| D[log_error, 返回 -1]
B --> |描述符链无效| E[free(flags), free(iov), free(breq), 返回 NULL]
B --> |preadv/pwritev 失败| F[设置 err = errno, 继续]
B --> |操作不支持| G[设置 err = EOPNOTSUPP, 继续]
F --> H[complete_block_operation]
G --> H
H --> I[设置状态字节 *vstatus]
I --> |err == EOPNOTSUPP| J[*vstatus = VIRTIO_BLK_S_UNSUPP]
I --> |err != 0| K[*vstatus = VIRTIO_BLK_S_IOERR]
I --> |无错误| L[*vstatus = VIRTIO_BLK_S_OK]
J --> M[update_used_ring]
K --> M
L --> M
```

**Diagram sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L20-L42)
- [virtio_blk.c](file://tools/virtio_blk.c#L140-L163)
- [virtio_blk.c](file://tools/virtio_blk.c#L166-L220)

**Section sources**
- [virtio_blk.c](file://tools/virtio_blk.c#L20-L42)