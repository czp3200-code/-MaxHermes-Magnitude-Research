# Upload Mirror × CUDA Graph Replay：第一轮源码追踪

> 状态：进行中（已确认主要创建/绑定路径；完整 Lease/Completion/释放闭环尚未完成）  
> 上游：magnitudedev/magnitude  
> 固定 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`  
> 本文所有行号均对应上述固定 Commit。

## 1. 首要发现：存在两种不同的 Upload Mirror 路径

不能把所有 Upload Mirror 都描述成“CUDA Graph memcpy Node”。源码至少区分：

1. **共享 launch-control / `NativeGraphFamilySlot::upload()` 路径**：先把数据写入 pinned Host Upload Region，再调用 `submit_upload_mirror()`，通过普通异步 H2D copy 提交到 Compute Stream；这条路径本身不是将这次 copy 嵌入 CUDA Graph Node。
2. **Owned input / 每个 Graph Run 的路径**：当 CUDA 离散 GPU 需要镜像 `Region::Upload` 时，Graph recording 在每个 run 的开头插入 H2D memcpy Node；后续 Replay 通过更新该 Node 参数绑定当前 Host/Device 地址。

这两条路径的调用方式、同步和生命周期管理不同，后续分析必须分开。

## 2. UploadRegion 的内存布局

源码：`inference/seismic/runtime/src/native/graph.rs`

- `UploadRegion` 定义于 6580-6583 行附近，字段为 `host: Arc<Allocation>` 与 `device: Option<Arc<Allocation>>`。
- `allocate_with_mirror()` 在 6588-6595 行：Host 侧通过 `charges.allocate_mapped(Contract::Upload, ...)` 分配；启用 mirror 时再通过 `charges.allocate(...)` 创建独立 Device Allocation。
- `kernel_allocation()` 在 6600-6603 行：GPU Kernel 使用 Device mirror（若存在），否则使用 Host Allocation。
- `is_handle_idle()` / `is_device_idle()` / `is_idle()` 在 6605-6619 行：分别检查 Arc 引用持有和已提交设备工作。
- `wait_device_idle()` 在 6622-6628 行：对 Host 与 Device 两侧最近的 Device 使用调用 `retire()`。
- `release()` 在 6638-6640 行：分别释放 Host 与 Device Allocation，实际计费回收受 Arc 最后持有者约束。

源码链接：
- [graph.rs：UploadRegion 定义与生命周期（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/graph.rs#L6580-L6640)

## 3. Family Slot 的区域选择与共享上传

源码：`inference/seismic/runtime/src/native/graph.rs`

- `NativeGraphFamilySlot` 保存固定的 `uploads: Vec<UploadRegion>`（约 6760-6770 行）。
- `activate_with_workspace()` 选择能够容纳输入的 idle Upload Region（约 6840-6870 行）。
- `upload()`（约 6890-6910 行）选择 idle region，调用 `write_upload_host()` 写入 pinned Host 内存；存在 Device mirror 时，调用 `submit_upload_mirror()`；最后返回 `upload_views()`。
- `upload_views()`（约 6920-6955 行）让 Tensor view 使用 `kernel_allocation()`，同时在存在 Device mirror 时保留 Host Allocation 的 Arc 引用。
- `idle_upload()`（约 6975-7020 行）先选择最小的、满足容量要求且完全 idle 的区域；若没有完全 idle 但存在 handle-idle 区域，则等待其 Device 使用 retire 后再复用。
- `NativeGraphFamilySlot::release()`（约 6775-6800 行）释放 Upload Regions，并与其他 slot 资源按明确顺序回收。

源码链接：
- [graph.rs：Family Slot 与 upload()（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/graph.rs#L6750-L6960)
- [graph.rs：idle_upload()（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/graph.rs#L6970-L7030)

## 4. 普通异步 H2D Mirror 路径

源码：`inference/seismic/runtime/src/native/mod.rs` 与 `native/cuda.rs`

- `submit_upload_mirror()`（mod.rs 4633-4695 行）对 Host Allocation 获取 Device Read permit、对 Device Allocation 获取 Device Write permit；按 Allocation queue-order 收集前置 Completion；然后调用 `cuda::encode_upload_mirror()`。
- 成功后将同一个 Completion 记录到 Host 与 Device Allocation 的 Device Use 账本中。
- 若提交失败但已有 committed work，会将该 Completion 记录回两侧 Allocation；若失败且 Unfenced，则创建 BindingLease 并 quarantine 两侧 Allocation。
- `encode_upload_mirror()`（cuda.rs 348-376 行）从 Host Storage 取得 pinned Host address，在 Compute Stream 上发出 H2D upload，并以 DirectBatch commit 形成 Completion。
- 这说明共享上传视图的 H2D mirror 是异步 Compute Stream 工作，并非必然在 CPU 写入函数返回前完成；区域复用必须尊重 Host/Device 两侧 Device Use。

源码链接：
- [native/mod.rs：submit_upload_mirror（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/mod.rs#L4633-L4695)
- [native/cuda.rs：encode_upload_mirror（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/cuda.rs#L348-L376)

## 5. 每个 Graph Run 的 memcpy Node 创建

源码：`inference/seismic/runtime/src/native/cuda.rs`

- `DispatchList::upload_mirror()` 在 `native/mod.rs` 4019-4023 行给出默认 None；`graph.rs` 9581-9592 行对具体 SequenceList 实现：仅在 run 的首个 call、该 run 有 Upload Bytes 且存在 Device mirror 时返回 Host Allocation、Device Allocation 和 bytes。
- Graph recording 在 `cuda.rs` 879-900 行处理 `DagNodeSpec::Run`：若 run 需要 mirror，则在该 run 的 kernel nodes 之前调用 `builder.upload_deps()`，并将 Upload Node 作为后续 Kernel DAG 的前置依赖。
- Whole-sequence Graph 路径也会在每个 run 的首个 call 前调用 `builder.upload()`（`cuda.rs` 1069-1086 行）。
- `DirectGraphBuilder::upload_deps()` 在 `backends/cuda/src/direct.rs` 1119-1148 行，转到 Driver Graph 的 `push_upload_deps()`。
- Driver Graph `push_upload_deps()` 在 `backends/cuda/src/driver.rs` 2665-2680 行构造 Host-to-Device `Memcpy3DParams` 并添加 memcpy Node。
- Driver API 动态符号表在 `driver.rs` 305-308 行声明 `cuGraphAddMemcpyNode` 与 `cuGraphExecMemcpyNodeSetParams`。

源码链接：
- [native/cuda.rs：Run 前置 memcpy Node（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/cuda.rs#L879-L900)
- [direct.rs：DirectGraphBuilder::upload_deps（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/cuda/src/direct.rs#L1119-L1148)
- [driver.rs：Graph::push_upload_deps（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/cuda/src/driver.rs#L2665-L2680)
- [driver.rs：CUDA Graph memcpy API 符号（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/cuda/src/driver.rs#L302-L309)

## 6. Replay 时的参数绑定与更新

源码：`inference/seismic/runtime/src/native/cuda.rs`、`backends/cuda/src/direct.rs`、`backends/cuda/src/driver.rs`

- Graph 的 `shaped()` 将 Host/Device Allocation identity、Host pointer、Device pointer、bytes 纳入 `launch_bound`（cuda.rs 1512-1585 行附近）。
- `collect_segment_deps()` 将 Host/Device Allocation 加入 WeakDep 集合（cuda.rs 1590-1605 行附近），供 Graph 绑定变化时收集资源依赖。
- Replay 的 `bind_launches()`（cuda.rs 1367-1394 行）调用 `graph.bind_upload()`，传入当前 Host/Device Allocation identity、地址和 bytes。
- `DirectGraph::bind_upload_at()`（direct.rs 1740-1785 行附近）比较当前绑定 tuple；只有 identity、地址或 bytes 改变才调用 `GraphExec::set_upload()`。
- `GraphExec::set_upload()`（driver.rs 3040-3070 行附近）构造新的 Host-to-Device memcpy 参数，并调用 `cuGraphExecMemcpyNodeSetParams`。
- 若某个 run 不再有 Upload，则 `disable_upload_at()` 会先把 Node 参数重置为永久有效的 4-byte placeholder，再禁用 Node，避免 executable graph 残留已释放的动态地址（direct.rs 1785-1825 行附近）。

CUDA Replay 更新时机：
- `graph_replays.rs` 文件头明确说明 CUDA Graph 只在此前 queued work 已 drain / graph idle 后更新；CUDA 更新一个仍在 flight 的 Graph 会等待其 completion event。
- 因此不能把 memcpy Node 参数更新理解为对已排队 launch 的追溯修改；驱动包装注释说明新参数用于后续 launch，已经排队的 launch 保持旧参数。

源码链接：
- [native/cuda.rs：Replay binding（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/cuda.rs#L1367-L1416)
- [direct.rs：bind_upload_at / disable_upload_at（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/cuda/src/direct.rs#L1740-L1825)
- [driver.rs：GraphExec::set_upload / set_memcpy（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/cuda/src/driver.rs#L3040-L3070)
- [graph_replays.rs：Replay/Graph update contract（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/runtime/src/native/graph_replays.rs#L1-L35)

## 7. 目前可确认的生命周期约束

1. Host 与 Device mirror 是两个独立 Allocation；GPU kernels 在有 mirror 时绑定 Device Allocation。
2. UploadRegion 只有在 Host 和 Device 两侧都没有额外 Arc holder 且两侧都没有未完成 Device Use 时才完全 idle。
3. Host/Device 两侧都纳入 UploadRegion 的释放过程；外部 Tensor view、Run、Submission 的持有者会延后最终回收。
4. 每个 Run 的 Graph memcpy Node 绑定的是固定 pinned Host pointer 与 Device pointer；当 Replay 绑定发生变化时，更新 GraphExec memcpy Node 参数。
5. 禁用 upload node 时先恢复永久有效 placeholder，再禁用节点，避免 GraphExec 保留悬空端点。
6. CUDA Graph 参数更新受 Replay 管理器的 idle/completion 规则约束；不会覆盖已经排队的旧 launch 参数。

## 8. 尚未闭环

- 从 `NativeGraphSlot::attach()`、`ReadyNativeGraphRun`、`QueuedRun` 到 `BindingLease` 的精确所有权转移：Host/Device Arc 在哪个时刻进入 Completion-owned Lease？
- Graph memcpy Node 所引用的 Host/Device Allocation 在 GraphExec 存活但当前无 Submission 时，是否由 Graph/Slot 的其他 owner 保证有效？完整关系需要逐符号证明。
- `DirectGraph`、`GraphExecOwner`、`DirectSubmission` 与 Upload Region 的 Drop 顺序。
- `submit_upload_mirror()` 这条独立异步路径的失败与重试边界。
- 当前仅检查源码和测试代码，未在 RTX 3090 Ti 上执行测试；`graph_upload_mirror_copies_mutated_host_bytes_on_every_replay` 是源码内测试用例，不代表本轮已运行通过。

## 9. 阶段性结论

**已确认：** CUDA Upload Mirror 不只是普通 memcpy；Magnitude 为 run 的 owned input 构造了 Graph 内前置 H2D memcpy Node，并在 Graph Replay 绑定变化时通过 `cuGraphExecMemcpyNodeSetParams` 更新其参数。Host/Device 双 Allocation、Completion/idle 检查与 placeholder reset 共同构成防止悬空地址的安全机制。

**未确认：** 完整资源保活链与所有失败/销毁路径。专题仍保持“进行中”，不得标记完成。
