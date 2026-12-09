# MaxHermes × Magnitude 源码研究档案

本仓库记录对 Magnitude 开源本地推理引擎的持续源码逆向研究，为 MaxHermes Local 的架构设计提供可追溯依据。

## 研究基线

- 上游仓库：https://github.com/magnitudedev/magnitude
- 固定源码 Commit：`d55e0b301857fac8f44dfac7db367a4d32c02b81`
- 硬件参考：NVIDIA GeForce RTX 3090 Ti（24GB VRAM）、32GB 系统内存。
- 证据原则：区分源码事实、合理推导、待验证假设和实测结果；未实际运行不声称实测。

## 研究目录

- `00-项目总览/`：研究目标、范围和证据标准
- `02-源码逆向/`：内存分配、HostMapped、Graph、Submission 与 Completion
- `99-研究续接/`：当前进度、已知结论和下一步任务

## 当前状态

优先研究 Upload Mirror 与 CUDA Graph Replay 的绑定和生命周期，随后追踪异常提交隔离、Graph 销毁链，最后制定 RTX 3090 Ti 实测方案。详见 `99-研究续接/CURRENT-STATE.md` 与 `99-研究续接/NEXT-TASKS.md`。
