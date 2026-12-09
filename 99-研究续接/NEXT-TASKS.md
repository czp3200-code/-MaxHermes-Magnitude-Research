# NEXT TASKS — 下一轮源码逆向任务

固定上游源码 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`。不得混入后续 main 的实现。

## A. Upload Mirror × CUDA Graph Replay（当前执行任务）

研究链路：
`UploadRegion → NativeGraphFamilyActive → QueuedRun → Graph Replay → CUDA memcpy Node → cuGraphLaunch → DirectSubmission → Completion → Buffer release`

必须回答：
1. Upload Mirror 在哪里、由谁创建并进入 Native Graph？
2. CUDA memcpy Node 在哪里创建？使用何种 CUDA Driver API？
3. Host/Device 地址如何绑定？Replay 是否更新 Node 参数？
4. Host Buffer、Device Mirror 分别由哪些对象持有？地址在多次 Replay 间是否稳定？
5. Upload Region 如何复用？复用前检查哪些状态？
6. Completion 后哪些对象释放，释放顺序是什么？
7. GraphExec 销毁与 Upload Buffer 释放之间是否存在额外保活关系？

优先检查：
- `inference/seismic/runtime/src/native/graph.rs`
- `inference/seismic/runtime/src/native/mod.rs`
- `inference/seismic/runtime/src/native/graph_replays.rs`
- `inference/seismic/runtime/src/native/cuda.rs`
- `inference/seismic/backends/cuda/src/direct.rs`
- `inference/seismic/backends/cuda/src/driver.rs`
- `inference/seismic/backends/cuda/src/executor.rs`

交付：行级源码证据表、完整调用链、Host/Device Buffer 所有权图、跨 Replay 生命周期时序图、未决问题。

## B. 部分提交失败与 Quarantine

追踪 `resolve_encoded_lease()`、`submit_after_transfers_inner()`、`IssuedWork`、`BindingLease::quarantine()`、`commit()`、`commit_no_sync()` 与 Unfenced。

分别覆盖提交前失败、部分工作已提交后失败、无法建立可靠 Completion、普通提交与 Host-Gated 提交。确认 Fence 发布、Allocation Completion 登记、Lease 转移和 Quarantine 回收路径。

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
