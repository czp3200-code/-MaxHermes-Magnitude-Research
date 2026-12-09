# CURRENT STATE — 当前研究状态

最后整理：2026-12-10
上游仓库：magnitudedev/magnitude
固定 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`
当前研究硬件：NVIDIA GeForce RTX 3090 Ti（24GB VRAM）、32GB RAM。

## 研究纪律
- 所有源码结论锚定固定 Commit；未经明确版本对比，不混入后续 main。
- 严格区分源码事实、源码推导、待验证假设和实测。
- 普通 RAM、Host pinned memory、CUDA VA、Driver allocation、物理 VRAM 分开讨论。
- CUDA、Windows Vulkan、Linux RADV、ROCm/HIP 分开讨论。
- 没有原始运行数据，不得称为实测。

## 已归档专题
1. ResourceAllocator / Blocks / Arena / DeviceLedgers。
2. HostMapped / Upload Mirror。
3. NativeGraphPool / Workspace / Scratch / Upload / Output / Graph Hold。
4. Submission / Completion / BindingLease / Quarantine。
5. 模型加载与 ExecutionDomain 主阶段。
6. Seismic ResourceAllocator / import_workspace / ImportWorkspaceLease。
7. ResidencyStore / Weight Import / Bank 两阶段加载。
8. Vulkan Kernel / SPIR-V / Pipeline Cache / AMD 驱动兼容路径。
9. Upload Mirror × CUDA Graph Replay：第一轮源码追踪（进行中）。

## Upload Mirror 第一轮新增确认
- UploadRegion 由 pinned Host Allocation 与可选的独立 Device Allocation 组成；Kernel 在 mirror 存在时绑定 Device Allocation。
- `NativeGraphFamilySlot::upload()` 是一条单独的共享上传路径：写 Host 后调用 `submit_upload_mirror()`，经 Compute Stream 异步 H2D copy 并登记两侧 Allocation 的 Device Use。
- owned-input Graph Run 则在 CUDA Graph 记录阶段插入前置 memcpy Node；Replay 绑定变化时通过 `cuGraphExecMemcpyNodeSetParams` 更新其 Host/Device 地址与长度。
- Upload Region 复用同时检查 Arc holder 和 Host/Device 两侧 Device Use；必要时 retire 未完成使用。
- 禁用 Graph memcpy Node 时先恢复永久有效的 4-byte placeholder，再禁用，避免残留悬空端点。
- 源码内存在 `graph_upload_mirror_copies_mutated_host_bytes_on_every_replay` 测试用例；本轮未执行该测试，不视为实测通过。

## 当前关键判断
- queue 不等于 GPU 已开始执行。
- Arc 所有权、Completion 跟踪、AccessGroup 访问冲突协调、MemoryGate 操作门控、BindingLease 资源保活是不同层次。
- DirectGraph Idle、Slot Lease 可归还、Allocation Idle 是不同状态。
- 模型加载中的 Graph 准备、资源计划/admission、权重导入和 ExecutionDomain 组装是不同阶段。
- ResidencyStore/Bank 的字段和命名不足以证明存在完整的运行期 MoE 专家预测、预取和淘汰算法。
- 当前成果属于阶段性源码逆向，不等于硬件实测，也不代表所有边界路径已独立复核。

## 审计结论（2026-12-10）
- 既有 12 个 Markdown 文件已实际读取确认；新增阶段审计报告与 Upload Mirror 第一轮专题后共 14 个文件。
- 归档结构基本齐备，主要架构域已有阶段性覆盖。
- 核心文档仍普遍缺少行级源码证据与完整异常/释放链。
- Vulkan 文档中的 RX 7900 XTX 旧目标描述已更正：当前研究硬件为 RTX 3090 Ti；RX 7900 XTX 仅作为历史背景，不是当前实验目标。
- 没有 RTX 3090 Ti 实测数据。

## 当前未完成
- Upload Mirror Host/Device Allocation 从 Ready/Queued Run 到 BindingLease/DirectSubmission 的完整所有权转移、GraphExec 在无在途 Submission 时的地址有效性、Drop 顺序和独立异步上传失败路径。
- 部分提交失败时 Fence 发布、Allocation 登记与 Quarantine 的精确行为及回收路径。
- GraphExec / Graph / Event 的完整销毁和 Pool 淘汰链。
- Seismic ResourceAllocator 的 Arena / DeviceLedgers / Charges / Claim 逐项映射与失败回滚。
- ResidencyStore Imports 缓存键、ResidentWeightSlot、释放/淘汰及专家 Bank 运行期行为。
- Prepare Worker 与 Load Worker 的 Pipeline 交接和 TuningCache 复用。
- RTX 3090 Ti 上的真实内存与生命周期实验。

## 下一轮入口
继续完成 Upload Mirror × CUDA Graph Replay 的所有权/Completion/释放闭环。专题文档：`02-源码逆向/UploadMirror-CUDA-Graph-Replay.md`；任务清单见 `99-研究续接/NEXT-TASKS.md`。
