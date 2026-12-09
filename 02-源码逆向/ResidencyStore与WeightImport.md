# ResidencyStore 与 Weight Import：阶段性源码逆向

> 上游仓库：magnitudedev/magnitude  
> 固定源码基线：`d55e0b301857fac8f44dfac7db367a4d32c02b81`

## 1. 源码入口

主要文件：

- `inference/engine/executor/src/residency.rs`
- `inference/engine/executor/src/programs/native_import.rs`
- `inference/engine/executor/src/native/import.rs`
- `inference/engine/executor/src/native/attestation.rs`

## 2. ResidencyStore 的职责边界

已读取的 `ResidencyStore` 结构包含以下字段：

```rust
pub struct ResidencyStore {
    device: Rc<Device>,
    programs: Rc<AttestedPrograms>,
    execution: ExecutionPlan,
    domain: ResourceDomainId,
    resident: Imports,
    importer: Importer,
    import_report: ImportReport,
    import_progress: Option<ImportProgress>,
    host_backing: Option<Claim>,
    upload: RefCell<Option<Held>>,
    pools: LoadPools,
}
```

从字段可以确认，该对象同时持有设备/执行计划上下文、已导入集合、导入器、导入报告/进度、Host backing、上传资源和加载池。字段存在本身不代表所有资源都常驻 VRAM；必须继续追踪每个字段对应的实际分配和释放。

## 3. 已识别的构造路径

- `for_target()`：普通目标模型导入路径，涉及 Host Tier backing 和加载池组织。
- `for_target_without_bank()`：先处理不属于专家 Bank 的目标权重，为后续 Bank 准备留出阶段边界。
- `for_component()`：可选组件导入路径，不建立自己的专家 Bank。

已识别的两阶段目标加载顺序：

```text
for_target_without_bank()
  → load_target_without_bank()
  → release_upload()
  → prepare_target_bank()
  → open_target_bank()
```

这说明普通目标权重和专家 Bank 的准备/打开被分成不同步骤。不能在没有继续检查 Bank 内部实现前，把它描述为已证实的按 Token 实时 SSD→VRAM 专家换入算法。

## 4. 权重导入与复用

`prepare_gguf()` 路径会检查是否已有匹配的 ResidentWeight；若已有可复用对象则走复用路径，否则根据 WeightPlan 确认源格式、上传格式和驻留格式，创建 Resident Tensor，准备 ImportWorkspace，构建 ValidatedImportLaunch，绑定导入程序并执行导入，最后将结果发布到 Imports。

关键概念：

- WeightPlan：计划中的权重及其存储身份/目标要求。
- Imports：已导入权重的集合（内部缓存键尚待完整确认）。
- ResidentWeight / Resident Tensor：导入后驻留表示（精确所有权关系待补证）。
- ImportWorkspaceLease：导入暂存资源的生命周期保护。
- ValidatedImportLaunch：经过验证的导入执行描述。
- ImportProgram：与权重存储身份相匹配的导入程序。

## 5. NativeImportProgram 与 Kernel 分派

`inference/engine/executor/src/programs/native_import.rs` 中已识别：

```rust
pub struct ImportKernels {
    pub(super) import_dense:
        HashMap<(DType, DType), NativeKernel<import_dense::Entry>>,
    pub(super) repack_weight:
        HashMap<(Element, Element), NativeKernel<repack_weight::Entry>>,
    pub(super) packing_bound:
        HashMap<Element, NativeKernel<packing_bound::Entry>>,
}
```

`AttestedPrograms::bind_import()` 根据 `weight.storage_identity()` 和 `import_entry(weight)` 创建 NativeImportProgram。导入程序随后按 Dense 或 Repack 路径分派；Repack 路径还可能涉及 Packing Bound Kernel。

这表明权重导入并非统一 memcpy：源数据格式、目标存储格式及布局转换会影响所选导入 Kernel。

## 6. 数据进入暂存区的路径

`fill_staged_source()` 已识别三种输入路径：

1. **Host Prepared**：源文件/Artifact 数据先进入 Host RAM，必要时进行 CPU 数值或布局转换，再写入 Upload Tensor。
2. **Shared Address**：使用 Upload Tensor 可共享的 Host 地址路径。此名称不证明 SSD 直接 DMA 到 VRAM，也不证明完全零拷贝。
3. **Chunk Streaming**：通过 FileSource stream 与 Upload Tensor 的分块写入接口传输，避免必须先在 Host RAM 聚合整份权重。

对 Chunk Streaming 的块大小、缓冲数量、背压和具体异步并发关系，必须继续回到固定 Commit 的实现核验，不能只凭常量推断完整调度策略。

## 7. 尚未闭环的关键问题

1. Imports 的内部结构和缓存键是什么？
2. ResidentWeightSlot 何时创建、由谁持有？
3. ResidentWeight 与 Resident Tensor 的所有权/释放关系？
4. host_backing、upload、pools 各自对应什么实际内存？
5. `release_upload()` 释放哪些资源，哪些资源必须保留？
6. 专家 Bank 是一次性导入、按需打开，还是有运行期动态驻留/淘汰？
7. 是否存在专家预取、预测、缓存淘汰和失败回退？必须逐项找到源码证据。

## 8. 对 MaxHermes 的启示

设计时应把权重存储格式、导入格式和执行驻留格式明确分开；导入路径支持直接准备、共享 Host 地址和分块流式等策略，并以 Lease/Completion 保障异步源缓冲区有效。普通模型权重与 MoE 专家权重应分开建模，不能未经证实就把 Magnitude 的 Bank 机制称为完整的 MoE 专家动态调度器。

## 9. 源码链接

- [residency.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/residency.rs)
- [native_import.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/programs/native_import.rs)
- [native/import.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/native/import.rs)
- [native/attestation.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/executor/src/native/attestation.rs)

## 10. 证据边界

本文件是阶段性归档。缓存键、淘汰算法、专家动态换入、预取预测等尚未证实的内容明确保留为待研究项，不可将架构字段或函数名称当作行为证明。
