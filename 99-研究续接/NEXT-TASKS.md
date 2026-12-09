# NEXT TASKS — 下一轮源码逆向任务

固定上游源码 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`。不得混入后续 main 的实现。

## A. Upload Mirror × CUDA Graph Replay（进行中）

已初步确认两条不同路径：
- `NativeGraphFamilySlot::upload()`：Host 写入后调用 `submit_upload_mirror()`，通过 Compute Stream 异步 H2D copy；不是该次 Graph 内 memcpy Node。
- 每个 owned-input Graph Run：record 时插入前置 H2D memcpy Node；Replay 绑定变化时调用 `cuGraphExecMemcpyNodeSetParams` 更新 Node 参数。

本任务尚未完成。继续追踪 `NativeGraphSlot::attach()` → `ReadyNativeGraphRun` → `QueuedRun` → `BindingLease` → `DirectSubmission` → Completion → UploadRegion release 的所有权转移，并闭合异常/销毁路径。

必须回答：
1. Upload Region Host/Device 两侧 Arc 在哪个时点进入 Completion-owned BindingLease？
2. GraphExec 仅存活但没有在途 Submission 时，Graph memcpy Node 的指针如何保证仍然有效？
3. DirectGraph / GraphExecOwner / DirectSubmission 与 UploadRegion 的 Drop 顺序？
4. 独立 `submit_upload_mirror()` 的失败、Unfenced 与重试行为？
5. CUDA Graph 参数更新与 Graph idle / completion 之间的精确关系？

源码专题：`02-源码逆向/UploadMirror-CUDA-Graph-Replay.md`。

## B. 部分提交失败与 Quarantine

追踪 `resolve_encoded_lease()`、`submit_after_transfers_inner()`、`IssuedWork`、`BindingLease::quarantine()`、`commit()`、`commit_no_sync()` 与 Unfenced。覆盖提交前失败、部分工作已提交后失败、无法建立可靠 Completion、普通提交与 Host-Gated 提交。

## C. Graph / GraphExec / Event 完整销毁链

追踪 DirectGraph、GraphExecOwner、driver::GraphExec、driver::Graph、`cuGraphExecDestroy`、`cuGraphDestroy`、EventPool 和 Graph Pool 淘汰。证明在途 Submission 如何阻止 Exec/Event/底层 Allocation 过早释放。

## D. Seismic ResourceAllocator 资源映射

补齐 `plan.arena_bytes()` 来源；将 ExecutionPlan、Charges、Claim、DeviceLedgers、NativeExecutionArena、Workspace、Scratch、Upload、Output、Graph Hold、ImportWorkspaceLease 逐项映射。覆盖分配失败回滚与 Drop。

## E. ResidencyStore / Bank 运行期行为

查清 Imports 缓存键、ResidentWeightSlot、ResidentWeight/Tensor 所有权、host_backing/upload/pools、`release_upload()` 语义、Bank 打开/驻留/关闭/淘汰调用点。没有明确调用点，不推断专家预测、预取或淘汰算法。

## F. Kernel Preparation / Pipeline 交接

追踪 Prepare Worker / Load Worker、形成后的 Pipeline 交接、TuningCache 键与复用、Pipeline Cache 持久化/失效，以及 Prepared Graph → Pipeline → Direct Dispatch 的调用链。

## G. RTX 3090 Ti 实测

在 A-C 生命周期链完成后设计并执行实验。记录 GPU、驱动、CUDA、系统版本、测试程序、原始日志；结合 NVML/nvidia-smi 与 Driver API 观测。严格区分 CUDA VA、Driver allocation、物理显存、Host pinned memory 和普通 RAM。

## 每个专题的完成门槛
- 固定 Commit + 源码路径 + 行号/permalink。
- 关键类型、函数、字段及调用者/被调用者。
- 正常、异常、释放路径。
- 资源所有权与生命周期图。
- 证据等级明确；实测附原始数据。
- MaxHermes 可借鉴点与不可照搬点。
- 同步更新 CURRENT-STATE.md。
