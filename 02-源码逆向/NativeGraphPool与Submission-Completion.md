# NativeGraphPool、Submission 与 Completion：阶段性逆向笔记

> 基线：Magnitude 固定 Commit d55e0b301857fac8f44dfac7db367a4d32c02b81。

## 一、NativeGraphPool 资源结构
- Workspace Arena 可由同设备多个 Graph Slot 共享。
- Workspace Record 是独立 Allocation。
- Sync Scratch 按 Slot 独立。
- Upload Region 由 Slot 管理；Upload Host 与 Upload Mirror Device Allocation 分别管理。
- Output Arena 承载输出资源；Graph Hold 随 Slot 生命周期保留相关资源。
- NativeGraphFamilySlot::release() 处理 Workspace Records、Scratch/Workspace、Sync、Uploads 与 Graph Hold。
- 共享 Allocation 通过 Arc 所有权及 Arc::try_unwrap() 判断最后持有者。

## 二、提交调用链
```text
ReadyNativeGraphRun::submit()
    → NativeGraphSequence::new()
    → ReadyNativeGraphRun::queue()
    → QueuedRun
    → submit_after_transfers_inner()
    → BindingLease
    → Allocation Access Permits
    → encode()
    → issue()
    → plan_segments()
    → Graph Replay
    → DirectBatch::replay()
    → cuGraphLaunch
    → cuEventRecord
    → DirectSubmission
    → DeviceCompletion
    → Allocation::record_device_use()
```
queue() 只表示工作进入排队/提交流程，不代表 GPU 已经开始执行。

## 三、BindingLease
在 inference/seismic/runtime/src/native/graph_replays.rs 中识别到：
```rust
pub(crate) struct BindingLease {
    owned: Vec<OwnedDep>,
}
pub(crate) type OwnedDep = Arc<dyn Any + Send + Sync>;
```
BindingLease 在提交期间持有 Allocation、Timeline、Stamp、Plan 等依赖引用，避免资源在 GPU 工作仍可能使用时提前释放。无法建立可靠完成边界的部分提交路径会涉及 quarantine。

## 四、DirectSubmission 与 Completion
在 inference/seismic/backends/cuda/src/direct.rs 中识别到 DirectSubmission 字段：pool、start/end Event、marks、complete 标记和 replayed GraphExecOwner 集合。completed() 使用 End Event Query 做非阻塞检查；finish() 使用 End Event Synchronize 等待完成。

DirectGraph idle、Slot Lease 归还、Allocation Idle 是不同状态，不应混为一谈。

## 五、GraphExecOwner 与销毁
GraphExecOwner 持有 exec、GraphCensus、Device 和 retained owners。DirectGraph 与每个 Replay 过它的 DirectSubmission 共同持有 GraphExecOwner。Arc 保活使 Graph Pool 的逻辑回收不必然导致仍被 Submission 使用的 Exec 立即销毁。Drop 会先销毁 exec，再通知 Device Graph 统计/账本。

## 六、NativeSubmission Drop 顺序
NativeSubmission 的 Drop 方法体先执行 route.retire()。字段包含 route: Arc<RouteSubmission> 与 _lease: BindingLease。Drop 方法体执行时字段尚未自动销毁；方法体结束后才进行字段析构。因此 route.retire() 先于 BindingLease 字段释放。

## 七、Unfenced Quarantine
识别到全局隔离容器 QUARANTINED_LEASES: Mutex<Vec<OwnedDep>>。当 GPU 工作可能已经提交但系统无法建立可靠 Completion 时，将相关依赖引用转入隔离容器，避免过早释放仍可能被 GPU 使用的资源。这是源码机制，不代表已实测触发；是否存在后续回收路径仍需查证。

## 八、职责分工
- Arc：Rust 对象所有权与引用保活。
- DeviceCompletion：跟踪 GPU 工作是否完成。
- AccessGroup：协调 Host/Device 与 Compute/Fill/Transfer Queue 的访问冲突。
- MemoryGate：协调特定 CUDA 内存操作与 Host-Gated GPU Flight。
- BindingLease：提交期间保留执行依赖。

Host 写入需要等待冲突的 Device 使用结束；Host 读取需要等待冲突的 Device 写入结束。device_idle() 是检查，last_device_uses().retire() 涉及等待/退休操作。

## 九、待继续研究
1. Upload Mirror 与 CUDA Graph memcpy Node 的参数绑定和 Replay 更新。
2. resolve_encoded_lease()、IssuedWork、commit()、commit_no_sync() 的部分提交失败处理。
3. cuGraphExecDestroy、cuGraphDestroy、EventPool 与 Graph Pool 淘汰的完整销毁链。