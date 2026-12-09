# Magnitude 模型加载与 ExecutionDomain：阶段性源码逆向

> 上游仓库：magnitudedev/magnitude  
> 固定源码基线：`d55e0b301857fac8f44dfac7db367a4d32c02b81`  
> 本文性质：阶段性源码研究归档；不代表运行时实测。所有结论必须与该 Commit 对应源码核对，不混用 main 最新版本。

## 1. 研究范围

本专题追踪模型加载从 ExecutionManifest / Package / UnpreparedUnits 进入 NativeDomain 的主流程，重点关注 Prepare、Graph sealing、资源准入、权重导入和 ExecutionDomain 组装之间的职责边界。

## 2. 主流程

在 `inference/engine/src/execution.rs` 中，`build_inner()` 的主阶段顺序为：

```text
build_inner()
  ├─ prepare()
  ├─ seal_graphs()
  ├─ import_target()
  └─ assemble_domain()
```

该顺序体现出一个重要设计：图准备和资源规划不是与权重导入混成一个动作。系统先准备执行图，再 sealing 图并完成资源计划/admission，随后才进入目标资源分配与权重导入，最后组装运行域。

## 3. 阶段职责

### 3.1 prepare

准备目标图及相关执行组件。已识别的准备入口包括：

- `prepare_target_graphs()`
- `prepare_target_readout_graphs()`
- `prepare_auxiliary_graphs()`

准备阶段的产物供后续 Graph sealing 和资源计划使用。不要将 Prepared Graph 误认为已经完成设备端执行资源分配。

### 3.2 seal_graphs

此阶段将准备好的图转入可执行/可准入状态。已识别的关键步骤包括：

- 构建资源计划：`ResourcePlanner::plan_with_state()`
- 执行准入：`draft.admit(resources)`
- 处理目标图、Readout 图及辅助图相关资源。
- 释放准备阶段不再需要的临时资源。

因此，资源规划与 admission 是模型加载流程中的显式阶段，而不是 GPU OOM 后才临时处理。

### 3.3 import_target

目标资源分配和权重导入发生在此阶段。其内部已追踪到 `allocate_target_resources()`，并进入 `ResourceAllocator::allocate()` 等执行资源分配逻辑。ResidencyStore 负责导入/驻留层面的状态与资源组织。

### 3.4 assemble_domain

最终组装 NativeDomain 所需的可选组件 Loader、状态和服务执行域。它位于资源准入及目标导入之后。

## 4. 已证实的架构判断

1. 模型加载是多阶段流程，不是“读取文件后直接拷贝到显存”。
2. Graph 准备、资源计划/admission、目标资源分配、权重导入、运行域组装具有明确的阶段边界。
3. 资源规划在目标权重导入之前发生，为提前发现资源需求和执行准入提供了结构基础。
4. Prepared Graph、已准入资源计划、已导入权重和最终 NativeDomain 是不同生命周期阶段的对象，不应混称为“模型已加载”。

## 5. 对 MaxHermes 的设计启示

建议 MaxHermes 将本地模型生命周期拆分为：

```text
Model Manifest
  → Graph / Kernel Preparation
  → Resource Preview
  → Resource Admission
  → Weight Import
  → Residency Setup
  → Execution Domain Assembly
  → Ready for Requests
```

UI 应分别呈现“准备中、资源评估、权重导入、可运行”等状态；不要只用一个模糊的 Loading 状态。资源评估应能解释显存、主存、上传暂存区和运行时工作区的预算来源。

## 6. 源码入口

- [execution.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/src/execution.rs)
- [executor resources.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/resources.rs)
- [executor residency.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/residency.rs)

## 7. 待补证问题

- 将 `build_inner()` 各阶段的完整参数、返回类型和错误路径补齐。
- 追踪 ResourcePlanner 计划中的每类资源如何映射到实际分配。
- 补齐 Prepare Worker 与 Load Worker 的交接及 Pipeline 复用链。
- 逐项确认可选组件 Loader 的加载时机和失败隔离策略。

## 8. 证据边界

本文只记录当前研究已识别的函数和调用顺序。未列出精确行号的内容应在后续复核源码时补齐；不能从函数名推断未读取的内部行为，也不能将阶段性架构分析当作性能或硬件实测结论。
