# Seismic ResourceAllocator 与 Arena：阶段性源码逆向

> 上游仓库：magnitudedev/magnitude  
> 固定源码基线：`d55e0b301857fac8f44dfac7db367a4d32c02b81`  
> 本文与仓库中 CUDA Blocks / MemoryGate 专题区分：本文件聚焦 Seismic Engine Executor 的资源分配入口。

## 1. 源码入口与调用链

主要文件：`inference/engine/executor/src/resources.rs`

已识别的关键符号：

- `ResourceAllocator`
- `ResourceAllocator::allocate()`
- `ResourceAllocator::import_workspace()`
- `allocate_target_resources()`
- `Held::allocate()`
- `seismic::NativeExecutionArena::new()`

目标资源分配的阶段性调用链：

```text
build_inner()
  → import_target()
    → allocate_target_resources()
      → Held::allocate()
        → ResourceAllocator::allocate()
          → NativeExecutionArena::new(...)
```

其中 `ResourceAllocator` 是无状态入口类型（源码定义为 unit struct）；真正分配依赖 ExecutionPlan、Charges、设备账本及各类 Prepared Graph 信息。

## 2. allocate() 的输入职责

已读取的入口签名涉及：

- ExecutionPlan
- Seismic Charges
- ResourceDomainId
- PreparedTargetGraphs
- PreparedTargetReadoutGraphs
- PreparedDrafterGraphs
- PreparedVisionGraphs
- PreparedStateCopyGraphs
- DeviceLedgers

入口会检查打开的设备集合与 ExecutionPlan 中设备计划的一致性，并创建：

`seismic::NativeExecutionArena::new(charges, plan.arena_bytes())`

因此不能把它简化为单纯的 `malloc(arena_bytes)`。它处于执行计划、设备资源账本和 Seismic Arena 的协调边界。

## 3. import_workspace()

`ResourceAllocator::import_workspace()` 为权重导入创建暂存 Source Tensor，并验证上传对象与计划中的 WeightPlan 相符。已识别的检查维度包括：

- 权重是否存在于 ExecutionPlan。
- 形状（shape）。
- 数据类型（dtype）。
- 设备（device）。
- `byte_len()`。
- `storage_bytes()`。

该函数返回 `ImportWorkspaceLease`。Lease 的意义是让暂存 Tensor 在导入执行所需的生命周期内保持有效；不能仅因 CPU 侧已提交上传请求，就提前释放其底层缓冲区。

## 4. 资源概念必须分层

| 概念 | 当前理解 | 不应误解为 |
|---|---|---|
| ExecutionPlan | 执行与资源计划 | 实际分配本身 |
| Charges | Seismic 资源需求/额度描述 | 物理显存实时占用读数 |
| DeviceLedgers | 设备资源账本 | GPU 驱动的完整物理内存统计 |
| NativeExecutionArena | 执行期资源组织/分配对象 | 单一模型权重缓冲区 |
| Prepared Graphs | 图准备产物 | 已经完成全部运行时资源绑定 |
| ImportWorkspaceLease | 导入暂存资源的生命周期持有者 | 永久驻留权重 |

## 5. 当前已确认与未闭合部分

### 已确认

1. ResourceAllocator 入口在权重导入路径中被调用。
2. `allocate()` 结合 ExecutionPlan、Charges、Prepared Graphs 和 DeviceLedgers 工作。
3. 它创建 NativeExecutionArena，并使用计划中的 arena byte 数。
4. `import_workspace()` 创建并验证导入暂存 Tensor，并返回 Lease。
5. 上传暂存区的生命周期需要与实际导入执行协调。

### 待继续源码追踪

- `plan.arena_bytes()` 的计算来源及组成。
- NativeExecutionArena 内部如何组织各类子资源。
- NativeGraphPool、Workspace、Scratch、Upload、Output 与 Graph Hold 的准确分配关系。
- DeviceLedgers 中每种 Claim/Charge 的创建、扣减、释放和回滚路径。
- 分配失败时各阶段资源如何回滚。
- ImportWorkspaceLease 在同步/异步导入结束后的 Drop 与回收路径。

## 6. 对 MaxHermes 的启示

MaxHermes 应将资源规划与资源实际分配分开：

1. 由模型/图元数据生成 ResourcePlan。
2. 按 GPU、RAM、SSD 与上传暂存区分别计算预算。
3. Admission 阶段检查并预留资源。
4. 分配运行时 Arena / Graph Pool。
5. 通过 Lease 或等价所有权对象保护异步导入期间的暂存资源。
6. 在 Completion 确认工作结束后归还资源。

不要仅以“显存总量减去模型权重大小”估算可运行性；图工作区、KV Cache、上传暂存区、输出区和并发请求都可能影响峰值资源需求。

## 7. 源码链接

- [resources.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/resources.rs)
- [execution.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/src/execution.rs)

## 8. 研究限制

本文不声称已经完成 NativeExecutionArena 的全部内部结构分析，也不将账本额度等同于驱动层物理显存实测。后续需要结合 Arena、Graph Pool 和 DeviceLedgers 的具体实现补齐逐项映射与生命周期证据。
