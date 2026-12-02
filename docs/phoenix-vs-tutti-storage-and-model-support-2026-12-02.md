# Phoenix vs Tutti：直通存储、KV Cache 与模型支持对比

> 更新：2026-12-02。Phoenix main 与 Tutti v0.2.0 公开文档快照；归档前复核官方 README、Tutti Roadmap #16 及 LMCache 官方博客。未固定上游 commit、未在目标硬件实测。具体模型、引擎、硬件及后端组合应独立验收。

## 1. 结论及研究谱系

Phoenix 与 Tutti 同属腾讯 DCPD 发起的 xPU-IO 社区，共享 NICE Lab 存储研究网络，论文共同署名 Jianqin Yan、Shi Qiu、Yifan Hu、Hao Chen、Yiming Zhang。Phoenix 是 SC'25 通用直通 I/O 工作；Tutti 延续 GeminiFS（FAST'25）并面向 SSD-backed KV Cache。共同作者和社区归属不等于直接代码依赖或公司所有权。

- **Phoenix**：CPU/host 发起 I/O，由设备 DMA 在 SSD 与 HBM 之间直接搬运，尽量绕过 host DRAM。可用于 safetensors 权重加载及 LMCache GDS 后端。
- **Tutti**：CPU 发起 GPU I/O kernel，GPU 线程负责 NVMe 提交和完成处理；重点优化碎片化 KV 的批量小块 I/O。
- 对 DeepSeek V4.1 Flash 等混合 KV 模型，优先验证 Phoenix + LMCache，而非默认 Tutti 已支持。Tutti 适合作为 GPU/NPU-centric I/O 技术储备。
- 不将跨厂商硬件适配、KV 数据面直通、跨节点 KV Pool 或跨芯片 KV ABI 兼容混为一谈。

## 2. 整体架构

![Phoenix 与 Tutti 软件栈](../assets/phoenix-vs-tutti/architecture.svg)

Phoenix 的 phxfs（内核模块）、ZONE_DEVICE、libphoenix 和 io_uring 将加速器内存接入 Linux I/O；phxloader（vLLM --load-format phxsafetensors）与 LMCache phxfile 是不同上层适配。Tutti 的 StorageRuntime 提供可替换 resolver/binding/DataPath，snvme 与 libnvm 实现队列管理和 GPU-side submission；daemon 负责设备初始化、队列租赁与回收。直通数据路径成立的前提是目标设备、映射与拓扑满足要求。

## 3. 核心特性矩阵

| 特性 | Phoenix | Tutti |
|---|---|---|
| 定位 | 通用存储 I/O | KV Cache 对象存储 |
| 权重加载 | vLLM phxloader | 非主要功能 |
| SSD KV 卸载 | LMCache GDS phx 后端 | 原生 vLLM Connector |
| Prefix Cache | LMCache 管理 | Connector 管理 |
| HBM ↔ SSD / 绕过 DRAM | direct mapping 成立时支持 | P2P 成立时支持 |
| I/O 提交 | host CPU | GPU kernel |
| GPU SM 执行 I/O | 不需 GPU submission kernel | 需要 |
| Batch / async I/O | io_uring | GPU io_uring；实验性异步完成另有开关 |
| 逐层计算与 I/O 重叠 | 上层调度 | 重点优化 |
| 多 SSD | 并行 I/O | Striping / RAID0 |
| 驱动 | Linux VFS/block 路径 | snvme 与 Linux NVMe 栈共存 |
| 文件系统 | ext4/xfs、NFS、并行文件系统等；具体 direct 路径需验证 | 本地 NVMe，固定 segment file |
| NVMe-oF | README 已列测试环境 | 跨节点远端能力待验证 |
| 分布式 KV Pool | 上层 LMCache / 独立系统 | roadmap |
| 硬件移植 | 相对低：mapping / DMA backend | 相对高：GPU/NPU 内核与队列控制 |
| License | Apache-2.0 | Apache-2.0 |

注意：Phoenix 支持某存储协议不等于所有文件系统/拓扑都能实现零拷贝；Tutti 的 GPU 控制面也不代表 host 完全不参与初始化、元数据和 kernel launch。

## 4. 模型支持矩阵

符号：✓ 公开针对性验证；△ 可能兼容或依赖上层，未完成该组合验证；— 当前文档排除或未发现针对性支持。不是全量模型认证清单。Phoenix 权重加载须满足 safetensors、loader 与模型分片/量化加载语义；LMCache 对模型的支持不自动传递到 phx GDS 后端。

| 模型 | Phoenix 权重加载 | Phoenix + LMCache KV | Tutti v0.2.0 KV |
|---|---|---|---|
| Llama 3 | △ | △ | △ |
| Qwen2.5 / Qwen3 | △ | △ | △ |
| Hy3-FP8 | △ | △ | ✓（前次调研记录，需重查部署文档） |
| MiniMax-M3 | ✓（前次调研记录） | △ | ✓ 主 KV / sparse index |
| DeepSeek V3 / R1 | △ | △ | — |
| DeepSeek V3.2 | △ | △ | — |
| DeepSeek V4 Flash | △ | △ | — |
| DeepSeek V4.1 Flash | △ | △ | — |
| GLM 5.1 / 5.2 | △ | △ | — |
| GLM 5.3 Flash | △ | △ | — |
| Qwen3.5 / 3.6 / 3.8 | △ | △ | — |
| Kimi K2 系列 | △ | △ | — |
| Kimi K3 | △ | △ | — |

前次对话中的 Hy3、MiniMax 权重加载细项未在本次重新逐项定位固定版本的测试文档，保留为历史调研信息，不作为已认证结论。

### 4.1 KV 布局与 Attention

| 架构/缓存特性 | LMCache 上层评估 | Tutti v0.2.0 |
|---|---|---|
| MHA / GQA | 通用路径；按 layout 验证 | 单 group、packed NHD 有条件兼容 |
| MLA | 有模型适配路径 | DeepSeek / 通用 MLA 未支持 |
| Sparse Attention | 依赖模型与 backend | MiniMax M3 特定布局 |
| Indexer Cache | 需对应布局适配 | MiniMax M3 已验证 |
| GDN / KDA | 按模型状态适配核验 | 无通用支持证据 |
| Mamba / SSM | 按 recurrent state 路径核验 | 无通用支持证据 |
| Hybrid KV Cache Manager | 上层具备相关适配，逐组合核验 | 通用 multi-group 不支持 |
| 多 KV Group | 依赖具体引擎/connector | 不支持通用布局 |
| Split K/V / HND | 按上层 ABI 验证 | README 明确未支持 |
| FP8 KV | 依赖格式与 connector | MiniMax M3 等特定路径 |
| Engram offload | 非通用 KV 功能，未确认 | roadmap / 非当前能力 |

Tutti v0.2.0 的关键限制是单 group、layerwise、packed NHD/contiguous pages 与 eager；不能仅凭带宽宣称 DeepSeek V4.1 Flash 的 Global KV / SWA / Indexer 能完整恢复。需要明确持久化闭包、页面布局、模型版本、恢复语义以及是否需要 bounded replay。

## 5. 并行及引擎特性

| 特性 | Phoenix + LMCache | Tutti |
|---|---|---|
| TP | 官方博客 H20 TP8 | 前次调研记录 TP8 |
| EP | 取决于引擎/模型 | MiniMax M3 EP8（历史调研） |
| DCP | 依赖 connector | M3 DCP1/2（历史调研） |
| PD 分离 | 上层存在能力；组合待验 | 跨节点能力规划中 |
| CUDA Graph | 依赖集成路径 | 正式支持按 eager；README 明确 CUDA graphs 未支持 |
| FP8 KV | 依赖 layout | 特定模型验证 |
| 跨节点 KV 共享 | 依赖上层 | 尚未成熟 |
| 投机解码 | 组合验证 | 无完整验证矩阵 |
| Chunked Prefill | 引擎管理 | vLLM 管理，须验证与异步读取重叠 |

前次对话记录 M3 8×H20、MXFP8、TP8/EP8、FP8 主 KV、BF16 index、配置 1M max context；不能据此宣称实际 1M 请求、长期稳定性或数值精度认证。细项需在版本化文档中复核。Tutti v0.2.1 规划跨 rank 读去重与 GPU fanout，不能提前当成 v0.2.0 能力。

## 6. 硬件生态与昇腾

| 硬件 | Phoenix | Tutti |
|---|---|---|
| NVIDIA | 支持 | 支持 |
| H20 | 官方测试 | M3 测试记录 |
| Blackwell | 按卡型与 mapping | 待专项确认 |
| DGX Spark GB10 | P2P 不可用时 host_staging | 未确认 |
| MetaX | 公开验证 | 已有适配 |
| AMD Instinct | MI308X 已验证 | 未确认 |
| 天数智芯 | 适配公告（前次调研） | 未确认 |
| 摩尔线程 | 适配中（前次调研） | MUSA 构建 profile 不等于 E2E 支持 |
| Ascend 910B | NPU research，当前代码未支持 | NICE Lab 可行性验证，未公开实现 |
| Ascend 910C | 未确认 | 未确认 |
| Ascend 950PR | 未确认 | 未确认 |

**重要证据**：[Tutti Roadmap #16](https://github.com/xPU-IO/Tutti/issues/16) 中 FengweiZhang 于 2026-10-13 回复 NICE Lab 已在 Ascend 910B 验证可行性并观察到性能收益；合作方当前无开源计划，可能需要独立 accelerator profile 或 DataPath。未披露性能数值、模型、具体实现或合作方身份；不等同于 910C/950PR、UB 或公开生产支持。

Phoenix README 将 NPU 支持列为研究状态。Ascend PoC 必须从 memory registration、NPU↔NVMe P2P、PCIe ACS/IOMMU、内核版本、DMA 映射窗口和文件系统开始验证；不能由 910B 私有验证外推到 910C Linux 5.10 / 灵衢环境。

## 7. 性能对比与限制

![公开带宽与并发测试](../assets/phoenix-vs-tutti/performance.svg)

| 项目 | 4 SSD 聚合读取 |
|---|---:|
| Phoenix | 约 24 GB/s（前次调研记录） |
| Tutti | 25 GB/s（官方 v0.1.1 数据） |

两套测试不是同机 A/B，24 GB/s 的测试条件未在本次重新核实，不据此判断谁快 4%。Tutti 论文相对其选定 GDS-enabled LMCache 基线报告 TTFT 降低 78.3%、请求率 2×、成本降低 27%，不能将该基线等同于最新 Phoenix GDS 集成。

LMCache 2026-11-09 博客：8×H20 96GB、TP8、256K context、11,596 个生产 Trace 请求；平均输入约 70K（前次调研记录），具体模型未披露。

| 配置 | 平均 TTFT ≤ 5 s 最大并发 |
|---|---:|
| DRAM only (1 TB) | 7 |
| DRAM + SSD (400 GB DRAM + 25 TB SSD) | 13 |
| Phoenix + SSD (25 TB SSD) | 37 |

37/13 = 2.85×，37/7 = 5.29×。最高并发测试时，博客报告 Phoenix 的 TTFT 相对 DRAM-only 为 1/5.6、相对 DRAM+SSD 为 1/2.2。不得外推到 V4.1 Flash 或另一种硬件。原始数据见 [CSV](../assets/phoenix-vs-tutti/performance-data.csv)。

| 场景 | 优先研究路线（工程判断，非实测排名） |
|---|---|
| 大块连续权重加载 | Phoenix |
| 大量小块随机 KV I/O / CPU 调度瓶颈 | Tutti |
| GPU SM 紧张 | Phoenix |
| 多文件系统 / 远端存储 | Phoenix |
| 跨厂商统一适配 | Phoenix |
| 单机极致 KV I/O | Tutti |

## 8. 选型与 PoC

| 目标 | 优先路线 |
|---|---|
| RTX PRO 5000 权重加载 | Phoenix phxloader |
| RTX PRO 5000 SSD KV 容量 | Phoenix + LMCache |
| DeepSeek V4.1 Flash KV 卸载 | Phoenix + LMCache，先验证 hybrid KV ABI |
| Ascend SSD 直通研发 | Phoenix 的通用 mapping / DMA 机制优先 |
| Ascend 950PR NPU-centric I/O | 追踪 Tutti 910B 私有验证及独立 DataPath |
| 多机分布式 KV Pool | LMCache / Mooncake / YuanRong |
| 通用跨硬件存储基础软件 | Phoenix |
| 高性能 KV Store | Tutti |

实施顺序：① 枚举 PCIe/NUMA/NVMe 拓扑与 P2P mapping；② 逐块 byte-exact read/write 验证，含对齐与异常回收；③ 比较 direct 与 host staging 的 IOPS、带宽、CPU/SM 利用率；④ 固定模型、vLLM 版本与 KV ABI，测 prefix hit、TTFT/TPOT、正确性及分层回退；⑤ 逐步增加 32K/64K/128K 长上下文、并发、PD 与跨节点共享。结合 [Tutti × Gandalf × V4.1](tutti-gandalf-deepseek-v41-flash-ssd-kv-lifecycle.md) 的 SSD 写预算、Admission、增量持久化设计。

LMCache 的 Phoenix Stream I/O 需要 FULL mapping，不应以 host/staging 路径代替；GDS L1 与 L2 adapter 的组合须查具体版本与运行模式，不推定与分布式池无缝兼容。对于 V4.1，特别验证 Global KV、SWA、Indexer 恢复闭包及量化格式；对照 baseline 的 logits/KV 正确性，不只测 TTFT。

## 9. 原始资料

- [Phoenix 官方仓库 / README](https://github.com/xPU-IO/Phoenix)
- [Tutti 官方仓库 / v0.2.0 文档入口](https://github.com/xPU-IO/Tutti)
- [Tutti Roadmap #16，含 910B 验证回复](https://github.com/xPU-IO/Tutti/issues/16)
- [LMCache & xPU-IO，2026-11-09](https://blog.lmcache.ai/en/2026/11/09/lmcache-xpu-io-lmcache-meets-gpu-direct-storage/)
- [LMCache](https://github.com/LMCache/LMCache)
- [Tutti paper](https://arxiv.org/abs/2605.03375)
- [GeminiFS](https://github.com/nicexlab/GeminiFS)
- [relationship: Phoenix](https://github.com/MarsChan8293/ai_infra_relationship/blob/main/community/xPU-IO/Phoenix/Phoenix.md)

归档修订：将之前对 CUDA Graph 的描述收紧为 v0.2.0 正式路径不支持；将 LMCache 模型与状态支持收紧为按具体 backend / ABI 验证；未逐项复核的历史数据已明确标注。没有同环境 Phoenix vs Tutti 实测。
