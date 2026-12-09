# NEXT TASKS — 下一步研究任务

按优先级推进，保持固定 Commit 不变。

## A. Upload Mirror 与 CUDA Graph Replay（最高优先级）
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

## B. resolve_encoded_lease 与异常提交路径
追踪 resolve_encoded_lease()、submit_after_transfers_inner()、IssuedWork、BindingLease::quarantine()、commit()、commit_no_sync() 与 Unfenced。回答部分 GPU 工作已提交但随后报错时，哪些 Allocation 已登记 Completion？已发布 Fence 如何处理？普通提交与 Host-Gated 提交同步策略有何差异？Quarantine 是否永久保留，是否存在回收路径？

## C. CUDA Graph 完整销毁链
追踪 DirectGraph、GraphExecOwner、driver::GraphExec、driver::Graph、cuGraphExecDestroy、cuGraphDestroy、EventPool 与 Graph Pool 淘汰机制。回答 Slot 回收时 Exec 是否立即销毁？Submission 如何阻止提前销毁？Pool 淘汰与 Replay 并发如何协调？Event 是否可能过早回池？Exec 销毁与底层 Allocation 释放顺序如何保证？

## D. RTX 3090 Ti 实测方案
完成 A/B/C 后设计实验，覆盖 NVML / nvidia-smi、CUDA Driver 内存计数、Host RAM 与锁页内存、Upload 双份存储增长和释放、Graph Pool 分配/释放、异步执行期间资源存活、Completion 后释放时序及异常 Quarantine。实验报告记录环境、步骤、原始观测和限制，严格区分 CUDA VA、Driver allocation、GPU 实际显存、Host pinned memory 与普通 RAM。