# MFlashKV：设备主动 NVMe I/O、MSA2 协同与昇腾适配评估

> 2026-12-07。基于 MiniMax-AI/MFlashKV main README、DESIGN、API 与 MiniMax M4 官方介绍；未固定上游 commit，未在目标硬件复现。此前对话的二手性能数据单独标注；不将模型与底层 I/O 代码的公开范围混同。

## 1. 核心结论

MFlashKV（MIT）是 GPU/NPU 主动发起的 4 KiB 原始 NVMe block I/O 引擎，而非完整分布式 KV Pool。MiniMax M4 的 MSA2 将冷 KV 下沉 SSD、热块与压缩索引保留在 HBM，并借助 lookahead 使冷块读取进入当前 Decode 的逐层流水线。与通常在请求恢复时搬运 KV 的方案不同，其关键目标是隐藏运行时实时 SSD 访问。通用稀疏模型能否复用，需要独立验证访问分布、KV layout、预取预测与尾延迟。

[Relationship 项目节点](https://github.com/MarsChan8293/ai_infra_relationship/blob/main/community/MiniMax-AI/MFlashKV/MFlashKV.md)

## 2. 架构与接口

![MFlashKV 双后端架构](../assets/mflashkv-architecture-and-storage-comparison/architecture.svg)

| 层次 | 职责 |
|---|---|
| MSA2 / 推理运行时 | 索引预测、热冷管理、块映射、分配与生命周期 |
| IoLink | 一条连接对应一个 NVMe queue pair，应用为请求选择 link |
| IoBatch | device-side count、请求数组、每请求状态、应用所有的 payload 地址 |
| submit_batches | 发起首波 I/O |
| finish_batches | 收割首波，继续提交并完成余下波次；成功后消费数据 |
| CUDA 后端 | Warp 驱动 GPUNetIO verbs，RoCEv2 RC，远端 SSD host |
| Ascend 后端 | AIV 驱动 UDMA，连接同机 CPU URMA endpoint |
| Linux target | 独占 NVMe controller，导出队列、doorbell、data slots |
| SSD | 4 KiB 原始块，非普通文件 API |

请求描述符由设备内存中的计数和地址驱动；同一 graph replay 可使用不同工作负载。每请求状态需检查，完成事件之前不能复用缓冲区；重复写入和重叠目的地址由应用正确排序。CUDA 与 Ascend 共用描述符语义但不是跨设备 KV ABI。CUDA 示例采用 DRAM-backed target，另有 HBM-backed target；Ascend 公开示例是同机 DRAM-backed target。设备主动发起不等于不经过 CPU DRAM，也不是 NPU 直接操作物理 SSD PCIe doorbell 的保证。

## 3. MSA2 与 Decode 流水线

![前缀恢复与逐层 SSD 读取](../assets/mflashkv-architecture-and-storage-comparison/decode-pipeline.svg)

MiniMax 官方 M4 介绍：68 个 Attention 层使用 MSA2，采用 KV-sharing MQA、细粒度 block-sparse attention、压缩多头索引及两层 lookahead index prediction；官方称每 token KV 需求为上一代的 1/4、prefill 和 decode throughput 分别提升 4.48×、8×。这些是模型/系统协同结果，不是 MFlashKV 独立性能或任意模型收益。官方点名 950DT 与真武 M890 超节点用于 M4；不据此推断 MFlashKV 公开代码已覆盖全部平台。

传统 prefix cache recovery 一般先恢复 KV 再计算；Tutti 等方案也可逐层预取和 overlap，因此不是绝对二分。MFlashKV 需要上层预测未来层访问集合，提前 submit，利用前层计算窗口隐藏 I/O；finish 后消费成功的读取。预测不足、尾延迟、SSD GC、队列饱和、读写干扰都会进入 TPOT。

工程估算：设每步每请求冷读块数为 B（跨所有层），并发 C，TPOT 为 T 秒，则需求 IOPS = C×B/T，数据率 = 4096×C×B/T bytes/s（未计重复读、写及协议开销）。例如 C=64、B=100、T=0.02 时，需 320k 读 IOPS、约 1.31 GB/s；若 B=1000 则 3.2M IOPS、13.1 GB/s。此为假设示例，不是官方测量。必须统计每层实际 miss、读放大与 P99/P999 完成时间，不能仅按 SSD 顺序带宽选型。

## 4. 性能与成本

| 指标 | 数值 | 证据与边界 |
|---|---:|---|
| M4 per-token KV | 1/4 | 官方 M4 介绍，相对上一代 |
| M4 Prefill throughput | 4.48× | 官方模型/系统披露，不是单一存储 A/B |
| M4 Decode throughput | 8× | 同上 |
| Replay sessions | 768 | 前次对话转载记录，本次未复核原始实验 |
| Median TPOT | 14.2 ms | 前次对话转载记录；与全 HBM 持平的说法未复核，不作选型依据 |

![介质容量成本假设](../assets/mflashkv-architecture-and-storage-comparison/capacity-cost.svg)

前次对话使用 HBM $220/GB、DRAM $10–34/GB、SSD $1.25/GB 的示意假设；未核实市场报价。220/1.25=176× 为单位容量成本比，不是整机成本节省。实际 TCO 还包括 SSD/NIC/Host、额外电力、读写寿命、冗余、设备占用、TPOT 与可服务并发。数据及标注见 [CSV](../assets/mflashkv-architecture-and-storage-comparison/data.csv)。

## 5. 横向比较

| 特性 | MFlashKV | Tutti | Phoenix | Mooncake |
|---|---|---|---|---|
| 主要定位 | NVMe block I/O | GPU-centric KV object store | 通用直通存储 | 分布式 KV Pool |
| 提交控制 | GPU Warp / AIV | GPU I/O kernel（host 发起 launch） | Host-driven I/O | Transfer Engine / Store |
| 数据路径 | RoCEv2 / UDMA，按 target 类型 | GPU NVMe path | direct DMA，依赖 mapping | 异构网络及存储后端 |
| 实时 Decode 冷块 | MSA2 协同核心 | 可作为底层，需模型适配 | 可作为底层，需上层调度 | 非主要设计目标 |
| 访问粒度 | 4 KiB raw block | KV object / 小块 I/O | 文件/通用 I/O | KV object / transfer |
| 文件系统 | target 独占控制器、绕开文件系统 | 固定 segment file / snvme，按版本 | 通用文件系统与 io_uring | 依后端 |
| 逐层 overlap | submit/finish graph replay | 逐层异步，v0.2.0 graph 限制见前报告 | 上层调度 | 上层调度 |
| KV 生命周期 | 应用负责 | KV connector/object store | 上层 LMCache 等 | 分布式 store |
| 跨节点 | CUDA remote SSD transport；非 KV pool | 跨节点 KV 能力待核实 | 依文件/存储协议 | 核心能力 |
| 昇腾 | 950 AIV 公开实现 | 910B 私有可行性披露，不等于公开代码 | NPU 研究阶段 | Ascend 生态适配，按环境 |
| 模型 | M4/MSA2 协同；公开 API 通用 | M3 特定布局等 | 通用路径，上层决定 | 通用 pool，上层决定 |
| 推理框架 | 未核实正式 connector | vLLM connector | LMCache / vLLM loader | vLLM/SGLang 等，按版本 |
| 许可证 | MIT | Apache-2.0 | Apache-2.0 | 以当前上游许可证为准 |

MFlashKV 与 Tutti 技术路线接近，但前者是裸块 I/O，后者更上层；Phoenix 偏通用存储数据面，Mooncake 偏分布式 KV 对象与跨节点管理。可能组合为 MFlashKV data plane + 上层 KV mapping/admission/metadata/ownership，或 Mooncake pool + 本地 SSD backend；均为设计建议，不是现有集成。参见 [Phoenix vs Tutti](phoenix-vs-tutti-storage-and-model-support-2026-12-02.md) 与 [Tutti/Gandalf/V4.1](tutti-gandalf-deepseek-v41-flash-ssd-kv-lifecycle.md)。对比项目细项沿用该报告的版本与验证边界，未开展同机 A/B。

## 6. 硬件与软件依赖

| 项目 | NVIDIA | Ascend |
|---|---|---|
| Host | Linux x86-64 | Linux AArch64 |
| 加速器 | Hopper 或更新 | Ascend 950 AIV |
| SDK | CUDA Toolkit、C++17、DOCA 3.4 | CANN/Bisheng、ACLSHMEM |
| 通信 | RoCEv2 NIC、GPUNetIO verbs、libibverbs、libmlx5、GPUDirect RDMA peer memory | UDMA、URMA、HCCP、libRA、liburma |
| target kernel | 对应运行内核 build tree、OFED | 对应运行内核 build tree、UBCORE |
| 公开构建基线 | sm_90 默认，depth 256/512/1024/2048 | CANN 9.2.0、hcomm 9.2.2 headers；公开示例 depth 256 |
| SSD host | 4 KiB host pages，专用 controller；默认 DRAM target，另有 HBM target | 4 KiB host pages，专用 controller；同机 DRAM target |

| 平台 | 判断 |
|---|---|
| 950DT | M4 官方点名；优先验证公开 I/O 示例 |
| 950PR 84GB 4/8 卡 | 950 家族不等于认证，核实 AArch64、UDMA/URMA/UBCORE、CANN、设备 EID、SSD/NUMA 拓扑 |
| 910B / 910C | 当前未见公开支持，不能将 950 AIV 实现外推；尤其 910C x86/5.10 不符合当前 Ascend host 基线 |
| H800 / H20 | Hopper 架构匹配；DOCA NIC、GPUDirect peer memory、驱动与网络待验证 |
| RTX PRO 5000/6000 | Blackwell 架构条件不是 GPUNetIO/GPUDirect RDMA 认证；核实卡、NIC、驱动、PCIe ACS/IOMMU |
| DGX Spark | ARM host 不匹配公开 CUDA x86-64 基线，需移植评估 |

安全边界：target 独占整个 NVMe controller。解绑前应停止所有 namespace I/O、卸载文件系统、关闭 swap，核对 BDF/序列号，使用专用可覆盖 SSD。原始写可能损毁文件系统或分区元数据，重新绑定驱动不能恢复已覆盖的数据。endpoint 文件含访问凭据，应私有保存；STOP 失败不得卸载仍有活跃 I/O 的模块。禁止对生产系统盘运行写测试。

## 7. 自研推理芯片启示

| 方向 | 建议 |
|---|---|
| Device DMA | 设备端提交、队列管理与完成通知；避免 CPU 每请求介入 |
| Vector/AIV | 低占用小块 I/O orchestration，实测对 attention/FFN 的资源争用 |
| Memory hierarchy | HBM/DRAM/SSD 统一地址与异步请求抽象，仍保留显式所有权 |
| Attention | 稀疏访问、压缩索引、lookahead 与可预测 block layout |
| Graph runtime | 动态 device-side count、稳定 descriptor、异步 completion/error |
| PCIe / UB / NIC | P2P/registration、IOPS、tail latency、NUMA 与错误隔离 |
| Storage | 4 KiB random read QD/P99/P999、混合读写、SSD GC、DWPD/TBW |
| 软件栈 | 统一 submit/finish API、上层 KV mapping、租户隔离、checkpoint/恢复 |

芯片设计不能只追求 HBM 容量与峰值带宽；应联合评估设备主动 I/O 及 sparse workload 的访存效率。不要把通用 SSD 直接当 HBM；建立低延迟访问的预算和失败回退。

## 8. PoC 与引擎集成建议

1. 先选 950DT 或符合依赖的 950PR/AArch64 测试机，CUDA 选有明确 DOCA NIC 与 peer-memory 支持的 Hopper/更新卡。固定 commit、SDK、驱动、内核、拓扑、SSD 型号，验证 read-only 和专用盘写回。
2. Microbenchmark：4 KiB 随机读/写、混合读写、QD 及 link 数、IOPS、GB/s、P50/P99/P999、AIV/SM 占用、CPU DRAM/NIC 流量、graph replay；对照 fio、host path、HBM-only。区分远端 verbs 与本地 URMA。
3. Trace replay：采集 per-layer selected blocks、实际 cold miss、lookahead coverage 与 SSD completion，测 B/TPOT、读放大、写入量及 TBW；确认 deadline miss。
4. 模型适配：vLLM/vLLM-Ascend/SGLang 需要 block allocator、layout/quantization 元数据、prefetch/finish hook、graph 生命周期、错误 fallback、共享/淘汰策略。DeepSeek V4.1 Flash 的 Global KV/SWA/Indexer 恢复闭包与 MSA2 不同；不能直接照搬。
5. E2E 验收：相同模型/输入/并发/量化/并行、TTFT/TPOT P50/P99、output throughput、HBM/DRAM/SSD 使用率、SSD 寿命与服务 SLO。无损路径检查 KV 字节一致、logits 容差或逐位一致（按既定验收约束）、输出一致及故障回滚；注入超时、坏块、进程退出、SSD reset，确认不会消费失败数据。

## 9. 参考资料

- [MFlashKV README / license / build](https://github.com/MiniMax-AI/MFlashKV)
- [Transport design](https://github.com/MiniMax-AI/MFlashKV/blob/main/DESIGN.md)
- [IoLink / IoBatch API](https://github.com/MiniMax-AI/MFlashKV/blob/main/API_IOLINK.md)
- [MiniMax M4 官方介绍](https://www.minimax.io/blog/m4)
- [Tutti](https://github.com/xPU-IO/Tutti)
- [Phoenix](https://github.com/xPU-IO/Phoenix)
- [Mooncake](https://github.com/kvcache-ai/Mooncake)

> 本文仅复核上游 HTML 文档，未复核 PDF 实验原文、未做硬件 benchmark。历史转载指标及介质价格假设不得用于正式商业测算。
