# HostMapped 与 Upload Mirror：阶段性逆向笔记

> 基线：固定 Commit d55e0b301857fac8f44dfac7db367a4d32c02b81。

## 已追踪机制
分析覆盖 Mapped::allocate() / allocate_mapped()、cuMemHostAlloc、cuMemHostGetDevicePointer_v2，以及 Upload Region 的 idle 检查、异步使用保护和 Host/Device Allocation 释放安全。

## 核心机制
1. HostMapped 路径使用 CUDA Driver API 分配或建立锁页 Host 内存。
2. 通过 cuMemHostGetDevicePointer_v2 获取 GPU 可访问的映射地址。
3. Host 地址与 Device 映射地址是两个地址视角，不能误认为数值地址相同。
4. 离散 GPU 路径可以额外存在 VRAM 侧 Mirror；上传可能同时涉及 Host pinned buffer 与 Device allocation。
5. 异步 H2D 传输期间，DMA 源 Host 缓冲区必须保持有效。
6. Host 与 Device Allocation 都纳入访问生命周期管理。

## 重要生命周期检查点
已讨论的方法：is_handle_idle()、is_device_idle()、is_idle()、wait_device_idle()。这些检查分别关联 Host 句柄、Device 访问及等待设备访问结束的语义。当前检查为空闲，不等于后续 GPU 操作已经完成。

## 尚未闭环的问题
1. Upload Mirror 如何进入 Graph Replay？
2. CUDA memcpy Node 如何绑定 Host 与 Device 地址？
3. Replay 时是否更新 memcpy Node 参数？
4. Host Buffer 由 GraphExec、DirectSubmission 还是 BindingLease 保活？
5. Host 地址是否可能在 Graph 重放时变化？
6. Upload Region 如何在多次 Replay 之间复用？
7. Host 与 Device 两份存储在 Graph 生命周期中的真实释放顺序？

HostMapped 基础机制不能等同于 CUDA Graph memcpy Node 的完整绑定机制；本专题仍在进行中。