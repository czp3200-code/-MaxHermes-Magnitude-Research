# ResourceAllocator 与 Blocks：阶段性逆向笔记

> 基线：Magnitude 固定 Commit d55e0b301857fac8f44dfac7db367a4d32c02b81。本文记录阶段性源码分析，不代表所有边界情况均已实测。

## 研究对象
ResourceAllocator、Arena、NativeGraphPool、DeviceLedgers、Claim、Charges、UploadRegion、CUDA Blocks 与 MemoryGate。

## 阶段性结论
1. Block 策略中存在 64 MiB 起始 Block 与 1 GiB 上限相关逻辑。
2. 默认策略下，超过 32 MiB 的请求倾向使用 Dedicated Block。
3. Block 复用受 Entry 归属约束，并非任意空闲 Block 都可跨 Entry 混用。
4. FreeRanges 使用 First Fit 思路选择可用区间。
5. Carved 分配进入相应账本；释放后区间可回收到可复用范围。
6. Block 完全空闲后可从 Blocks 集合移除，最终释放路径可能到达 CUDA Driver 的 cuMemFree_v2。
7. 源码包含与 Ampere 2 MiB 页粒度相关的逻辑；不能据此推断 GDDR 物理页布局。
8. MemoryGate 协调 CUDA 内存操作与 Host-Gated GPU Flight 保护关系，不等于普通任务队列或 Completion。

## 概念区分
Arena 是资源组织层级，不等于物理显存池；Block 不等于单个模型张量；CUDA VA 连续不意味着 GDDR 物理页连续；Driver allocation 逻辑大小不必然说明物理驻留或碎片情况。

## 后续补证
为每条策略补齐固定 Commit 下的源码路径、函数名和行号；追踪 Dedicated Block 阈值来源、Block 最终释放链、DeviceLedgers 的 Claim/Charges 创建与撤销，以及 MemoryGate 的并发约束。