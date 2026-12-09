# CURRENT STATE — 当前研究状态

最后整理：2026-12-10

## 研究基线
- 上游仓库：https://github.com/magnitudedev/magnitude
- 固定 Commit：d55e0b301857fac8f44dfac7db367a4d32c02b81
- 当前 MaxHermes 研究硬件：NVIDIA GeForce RTX 3090 Ti（24GB VRAM）、32GB RAM。
- 研究原则：源码结论必须锚定固定 Commit；区分源码事实、推断和实测；不混用后续 main 版本。

## 已归档的 CUDA / HostMapped 研究
1. ResourceAllocator / Blocks / Arena / DeviceLedgers：Block 策略、First Fit、Carved 计费回转、Block 回收与 MemoryGate 职责。
2. HostMapped / Upload Mirror：Host pinned allocation、Host 到 Device 映射地址、Device Mirror 与 idle/等待检查。
3. NativeGraphPool：Workspace、Scratch、Upload、Output、Graph Hold 等资源结构及共享 Allocation 生命周期。
4. Submission / Completion：ReadyNativeGraphRun 到 cuGraphLaunch、Event Record、DirectSubmission、DeviceCompletion、Allocation 使用登记的调用链。
5. BindingLease / Quarantine：提交依赖保活、NativeSubmission Drop 顺序与 Unfenced Quarantine 的安全意图。

## 本轮新增归档：Seismic / Vulkan / Model Loading
1. Magnitude模型加载与ExecutionDomain.md：build_inner() 的 prepare → seal_graphs → import_target → assemble_domain 主阶段。
2. Seismic-ResourceAllocator与Arena.md：ResourceAllocator::allocate()、import_workspace()、NativeExecutionArena 与 ImportWorkspaceLease。
3. ResidencyStore与WeightImport.md：ResidencyStore 字段、普通权重与 Bank 两阶段加载、NativeImportProgram、Host Prepared / Shared Address / Chunk Streaming。
4. Vulkan-Kernel与Pipeline.md：Kernel formation、SPIR-V/Pipeline Cache、AMD Windows 驱动兼容观察与 Import Dense Kernel。

## 当前关键判断
- queue 不等于 GPU 已开始执行。
- Arc 所有权、Completion 完成跟踪、AccessGroup 访问冲突协调、MemoryGate 操作门控、BindingLease 资源保活是不同层次。
- DirectGraph Idle、Slot Lease 可归还、Allocation Idle 是不同状态。
- Host pinned memory、普通 RAM、CUDA VA、Driver allocation、GPU VRAM 必须严格区分。
- 模型加载中的 Graph 准备、资源计划/admission、权重导入和 ExecutionDomain 组装是不同阶段。
- ResidencyStore 中的字段或 Bank 命名本身不足以证明存在完整的运行期 MoE 专家预测预取与淘汰算法。
- 当前分析属于源码逆向阶段性结论，不应写成硬件实测结论。

## 当前未完成
- Upload Mirror 到 CUDA Graph memcpy Node 的绑定/更新/重放/保活链。
- 部分提交失败时 Fence 发布、Allocation 登记与 Quarantine 的精确行为。
- GraphExec / Graph / Event 的完整销毁和 Pool 淘汰链。
- Seismic ResourceAllocator 的 Arena / NativeGraphPool / DeviceLedgers / Charges 逐项映射。
- ResidencyStore 的 Imports 缓存键、ResidentWeightSlot、释放/淘汰机制及专家 Bank 运行期行为。
- Prepare Worker 与 Load Worker 的 Pipeline 交接和 TuningCache 复用。
- RTX 3090 Ti 上的真实内存与生命周期实验。
