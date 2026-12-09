# NEXT TASKS — 下一步研究任务

固定上游源码 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`。不要混入后续 main 的实现。

## A. CUDA Upload Mirror 与 CUDA Graph Replay
研究链路：UploadRegion → NativeGraphFamilyActive → QueuedRun → Graph Replay → CUDA memcpy Node → cuGraphLaunch → DirectSubmission → Completion。

必须回答：Upload Mirror 如何进入 Graph Replay？memcpy Node 如何绑定 Host/Device 地址？Replay 是否更新 Node 参数、使用哪类 Driver API？Host Buffer 由谁持有？Host 地址会否变化？Upload Region 如何跨 Replay 复用？Host 与 Device 两份存储何时释放？

优先检查：
- inference/seismic/runtime/src/native/graph.rs
- inference/seismic/runtime/src/native/mod.rs
- inference/seismic/runtime/src/native/graph_replays.rs
- inference/seismic/runtime/src/native/cuda.rs
- inference/seismic/backends/cuda/src/direct.rs
- inference/seismic/backends/cuda/src/driver.rs
- inference/seismic/backends/cuda/src/executor.rs

## B. CUDA 部分提交失败与 Quarantine
追踪 resolve_encoded_lease()、submit_after_transfers_inner()、IssuedWork、BindingLease::quarantine()、commit()、commit_no_sync() 与 Unfenced。回答部分 GPU 工作已提交但随后报错时，哪些 Allocation 已登记 Completion？已发布 Fence 如何处理？普通提交与 Host-Gated 提交同步策略有何差异？Quarantine 是否永久保留，是否存在回收路径？

## C. CUDA Graph 完整销毁链
追踪 DirectGraph、GraphExecOwner、driver::GraphExec、driver::Graph、cuGraphExecDestroy、cuGraphDestroy、EventPool 与 Graph Pool 淘汰机制。回答 Slot 回收时 Exec 是否立即销毁？Submission 如何阻止提前销毁？Pool 淘汰与 Replay 并发如何协调？Event 是否可能过早回池？Exec 销毁与底层 Allocation 释放顺序如何保证？

## D. Seismic ResourceAllocator 资源映射
补齐 NativeExecutionArena、NativeGraphPool、Workspace、Scratch、Upload、Output、Graph Hold、DeviceLedgers、Charges 的逐项关系；追踪 plan.arena_bytes() 来源、Claim/Charge 建立与释放、分配失败回滚和 ImportWorkspaceLease 生命周期。

## E. ResidencyStore 与专家 Bank
查清 Imports 内部结构/缓存键、ResidentWeightSlot、ResidentWeight 与 Resident Tensor 所有权、host_backing/upload/pools 物理映射、release_upload() 语义、专家 Bank 的运行期打开/驻留/淘汰/预取行为。所有结论必须由源码调用点证明。

## F. Kernel Preparation 与 Pipeline 交接
追踪 Prepare Worker / Load Worker、形成后的 Pipeline 交接、TuningCache 键与复用、Pipeline Cache 持久化和失效条件，以及 Prepared Graph → Pipeline → Direct Dispatch 的完整调用链。

## G. 硬件实测
分别建立 CUDA / RTX 3090 Ti 实验与 Windows Vulkan / AMD 设备实验方案。记录驱动、运行时、API 能力、原始观测与限制；不能把 CUDA、ROCm/HIP、Windows Vulkan 的结果混为一谈。
