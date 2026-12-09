# MaxHermes × Magnitude 源码研究档案

本仓库记录对 Magnitude 开源本地推理引擎的持续源码逆向研究，为 MaxHermes Local 的架构设计提供可追溯依据。

## 研究基线

- 上游仓库：https://github.com/magnitudedev/magnitude
- 固定源码 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`
- 当前 MaxHermes 研究硬件：NVIDIA GeForce RTX 3090 Ti（24GB VRAM）、32GB 系统内存。
- 证据原则：区分源码事实、合理推导、待验证假设和实测结果；未实际运行不声称实测。

## 研究目录

### 00-项目总览
- `00-项目总览/研究目标与范围.md`
- `00-项目总览/研究方法与证据标准.md`

### 02-源码逆向
- `02-源码逆向/ResourceAllocator与Blocks.md`
- `02-源码逆向/HostMapped与UploadMirror.md`
- `02-源码逆向/NativeGraphPool与Submission-Completion.md`
- `02-源码逆向/Magnitude模型加载与ExecutionDomain.md`
- `02-源码逆向/Seismic-ResourceAllocator与Arena.md`
- `02-源码逆向/ResidencyStore与WeightImport.md`
- `02-源码逆向/Vulkan-Kernel与Pipeline.md`
- `02-源码逆向/UploadMirror-CUDA-Graph-Replay.md`

### 99-研究续接
- `99-研究续接/CURRENT-STATE.md`
- `99-研究续接/NEXT-TASKS.md`
- `99-研究续接/阶段审计与下一轮计划.md`

## 当前状态

主要架构域已建立阶段性研究档案，但 Upload Mirror Replay、异常提交隔离、Graph 销毁、资源账本映射、Residency/Bank 运行期行为和 Pipeline 交接仍未闭环。当前没有 RTX 3090 Ti 实测结果。

下一轮从 **Upload Mirror 与 CUDA Graph Replay** 开始。每项核心结论必须补齐固定 Commit 下的源码行号、调用链和生命周期证据。详见 `99-研究续接/CURRENT-STATE.md`、`NEXT-TASKS.md` 与 `阶段审计与下一轮计划.md`。
