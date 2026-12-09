# CURRENT STATE — 当前研究状态

最后整理：2026-12-10

## 研究基线
- 上游仓库：https://github.com/magnitudedev/magnitude
- 固定 Commit：d55e0b301857fac8f44dfac7db367a4d32c02b81
- 硬件参考：NVIDIA GeForce RTX 3090 Ti（24GB VRAM）、32GB RAM。
- 目标：为 MaxHermes Local 理解并借鉴本地推理引擎的资源管理、异步传输和 CUDA Graph 执行机制。

## 已完成的阶段性研究
1. ResourceAllocator / Blocks / Arena / DeviceLedgers：分析 Block 策略、First Fit、Carved 计费回转、Block 回收与 MemoryGate 职责。
2. HostMapped / Upload Mirror：追踪 Host pinned allocation、Host 到 Device 映射地址、Device Mirror 与 idle/等待检查。
3. NativeGraphPool：分析 Workspace、Scratch、Upload、Output、Graph Hold 等资源结构及共享 Allocation 生命周期。
4. Submission / Completion：整理 ReadyNativeGraphRun 到 cuGraphLaunch、Event Record、DirectSubmission、DeviceCompletion、Allocation 使用登记的调用链。
5. BindingLease / Quarantine：分析提交依赖保活、NativeSubmission Drop 顺序与 Unfenced Quarantine 的安全意图。

## 当前关键判断
- queue 不等于 GPU 已开始执行。
- Arc 所有权、Completion 完成跟踪、AccessGroup 访问冲突协调、MemoryGate 操作门控、BindingLease 资源保活是不同层次。
- DirectGraph Idle、Slot Lease 可归还、Allocation Idle 是不同状态。
- Host pinned memory、普通 RAM、CUDA VA、Driver allocation、GPU VRAM 必须严格区分。
- 当前分析属于源码逆向阶段性结论，不应写成硬件实测结论。

## 当前未完成
- Upload Mirror 到 CUDA Graph memcpy Node 的绑定/更新/重放/保活链。
- 部分提交失败时 Fence 发布、Allocation 登记与 Quarantine 的精确行为。
- GraphExec / Graph / Event 的完整销毁和 Pool 淘汰链。
- RTX 3090 Ti 上的真实内存与生命周期实验。