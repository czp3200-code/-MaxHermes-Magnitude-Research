# Vulkan Kernel 与 Pipeline：阶段性源码逆向

> 上游仓库：magnitudedev/magnitude  
> 固定源码基线：`d55e0b301857fac8f44dfac7db367a4d32c02b81`  
> 适用重点：Windows AMD Vulkan 路径。不得将 Linux ROCm/HIP 结论套用于 Windows Vulkan。

## 1. 研究范围

本专题关注 Vulkan Kernel 从源码形成、编译、SPIR-V 处理、Pipeline 创建到设备提交的链路，并记录源码中已发现的 AMD 驱动兼容处理。

主要文件：

- `inference/seismic/backends/vulkan/src/formation.rs`
- `inference/seismic/backends/vulkan/src/seal.rs`
- `inference/seismic/backends/vulkan/src/direct.rs`
- `inference/seismic/backends/vulkan/src/device.rs`
- `inference/engine/kernels/kernels/vulkan/import_dense.comp`

## 2. Kernel Formation 与 Pipeline

已识别的形成/编译入口包括：

- `form()`
- `compile()`
- `compiled()`
- `shipped()`
- `Module::compile()`
- `Module::create()`
- `Module::pipeline()`

当前整理出的概念流程：

```text
GLSL Source
  → compiled()
  → cleaned()
  → Uniformity / Contract Analysis
  → SPIR-V
  → seal / shipped
  → Module::compile()
  → Module::create()
  → Pipeline Cache
  → create_compute_pipelines()
  → Vulkan Compute Pipeline
```

这是一条用于组织后续源码核验的流程图。每个阶段的实际对象类型、调用边界及缓存键仍需逐函数补齐，不能把流程图当成已经证明所有 Kernel 都走完全相同路径。

## 3. Pipeline Cache

源码中已识别 Vulkan Pipeline Cache 相关 Driver 调用：

- `vkCreatePipelineCache`
- `vkGetPipelineCacheData`
- `vkCreateComputePipelines`

代码显式识别 `PIPELINE_COMPILE_REQUIRED`。后续需继续确认 Cache 数据持久化位置、设备/驱动身份约束、缓存失效策略，以及 Prepare 阶段形成的 Pipeline 如何交接给 Load/Execution 阶段。

## 4. AMD Windows 驱动兼容观察

固定 Commit 的 Vulkan 代码包含针对 Windows AMD Proprietary Vulkan Driver 的特殊处理。源码注释记录过 `amdvlk64.dll` 和特定驱动版本环境，并指出某些包含 `MaximallyReconvergesKHR`、early returns 或 dead branches 的 SPIR-V 模块，在特定驱动路径调用 `vkCreateComputePipelines` 时可能触发访问冲突。

代码按 `vk::DriverId::AMD_PROPRIETARY` 做设备相关处理。源码还存在 Mesa RADV 的独立处理路径；RADV 与 Windows AMD Proprietary Driver 不是同一驱动，不能混为一谈。

此外，源码注释记录某项 MergeReturn 优化在 NVIDIA Vulkan 环境中导致特定 attention Kernel 性能退化。因此，Kernel 清理/优化策略需要按设备与驱动能力选择，不能假定单一 SPIR-V 变换对所有 GPU 都有益。

注意：源码注释中的驱动版本和故障记录是项目作者的兼容性证据，不代表当前用户机器正在使用相同驱动，也不代表 RX 7900 XTX 必然触发该问题。

## 5. Import Dense Kernel

文件：`inference/engine/kernels/kernels/vulkan/import_dense.comp`

已观察到的实现特征：

- 向量化读取路径。
- 不满足对齐条件时逐元素回退。
- 单线程处理元素数量有上限（当前研究记录为最多四个元素）。

该 Kernel 体现了导入阶段对对齐与吞吐的兼顾。具体向量宽度、边界条件和线程索引计算应在后续文档中补齐源码行号和测试证据。

## 6. 设备提交

`device.rs` 中已识别 `queue_submit2()` 与 Timeline Semaphore 相关机制。后续应将它们与 Direct Execution、Command Buffer、Pipeline Barrier、资源访问许可和完成跟踪联系起来，不能只凭 queue submit 调用就断言 GPU 已完成工作。

## 7. 硬件环境边界

本文保留对 Windows AMD Vulkan 路径的源码分析，但当前 MaxHermes 研究硬件已更新为 NVIDIA GeForce RTX 3090 Ti（24GB VRAM）与 32GB RAM。此前提及的 Radeon RX 7900 XTX 仅属于历史研究背景，不是当前硬件实验目标。当前设备的实际可用能力仍取决于本机 NVIDIA 驱动、CUDA/Vulkan Runtime、Loader、设备扩展和 Magnitude 编译配置。源码中的 AMD 分支只能说明项目包含相应适配逻辑，不能替代本机能力查询或运行测试。

必须明确区分：

- Windows AMD Vulkan。
- Linux AMD RADV Vulkan。
- Linux ROCm/HIP。

三者驱动栈、编译器、扩展支持和执行路径均可能不同。

## 8. 后续待验证

1. Prepare Worker 与 Load Worker 如何交接已编译 Kernel / Pipeline。
2. Pipeline Cache 的键、持久化和失效条件。
3. SPIR-V 清理/Uniformity/Contract 分析的精确先后关系。
4. AMD proprietary 与 RADV 分支分别修改了哪些模块。
5. Import Dense 的完整 dispatch 配置与对齐回退。
6. Pipeline 与 Direct Dispatch 的完整绑定、同步和生命周期。
7. 在 RX 7900 XTX + Windows 上进行实际 Vulkan 能力与运行验证。

## 9. 源码链接

- [formation.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/vulkan/src/formation.rs)
- [seal.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/vulkan/src/seal.rs)
- [direct.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/vulkan/src/direct.rs)
- [device.rs（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/seismic/backends/vulkan/src/device.rs)
- [import_dense.comp（固定 Commit）](https://github.com/magnitudedev/magnitude/blob/d55e0b301857fac8f44dfac7db367a4d32c02b81/inference/engine/kernels/kernels/vulkan/import_dense.comp)

## 10. 证据边界

本文为阶段性归档，尚未覆盖所有 Kernel 类型和 Pipeline 生命周期。对驱动问题的描述限于源码注释/分支所记录的情况，不构成硬件实测结论或对当前驱动版本的判断。
