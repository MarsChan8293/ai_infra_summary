# AI Infra Summary

AI 推理基础设施的技术构想、架构评估与可实施方案总结。

归档规范：[AGENTS.md](AGENTS.md)（完整技术分析、可编辑 SVG、原始数据、证据边界）。

### 推理基础设施总体架构

**[阅读架构精简版（6 章，18 张图）](docs/ai-infra-arch-concise.md)** · [PD 角色切换](assets/ai-infra-arch-concise/pd-role-switch.svg) · [云边协同](assets/ai-infra-arch-concise/cloud-edge-prefill.svg) · [异构 2P1D](assets/ai-infra-arch-concise/heterogeneous-2p1d.svg)

**[阅读完整架构：模型路由、分布式推理、KVCache、边缘推理、异构协同与 RSI](docs/AI_Infra_Arch.md)** · [总体架构 SVG](assets/ai-infra-arch/architecture-overview.svg) · [分布式推理框架 SVG](assets/ai-infra-arch/infra-02.svg)

### 昇腾950PR × 128台视频生成集群：MiniMax H3 与 MAGI-2 独立部署方案（2026-12-18）

- **[MiniMax H3：组网、4+4/8卡实例、FlashGen4、吞吐交叉点与验收](docs/ascend-950pr-minimax-h3-deployment-128nodes.md)**。
- **[MAGI-2：114B Preview 与480B正式版、Head Parallel、显存和跨机网络预算](docs/ascend-950pr-magi-2-deployment-128nodes.md)**。
- [H3 组网图](assets/ascend-950pr-video-inference/h3-topology.svg) · [MAGI-2 组网图](assets/ascend-950pr-video-inference/magi-topology.svg) · [统一控制面](assets/ascend-950pr-video-inference/control-plane.svg) · [H3 benchmark CSV](assets/ascend-950pr-video-inference/h3-benchmark.csv)。
- 8×84GB/台、1024卡为规划假设；H3公开数据与集群产能推算分离；MAGI-2正式版权重/适配未确认，跨机配置仅为容量规划。共享资源初始64/32/16/16台，按真实负载调整。

### HCS ModelArts 与 MindIE-Motor 接入评估（2026-12-25）

**[功能对比、三种接入设计、代码入口与验收方案](docs/hcs-modelarts-mindie-motor.md)** · [架构图](assets/hcs-modelarts-mindie-motor/architecture.svg) · [人天估算图](assets/hcs-modelarts-mindie-motor/engineering-effort.svg) · [分项 CSV](assets/hcs-modelarts-mindie-motor/effort-data.csv)

- ModelArts 委托、CCE 执行方案预计 49–81 人天（含 PoC），增加自动伸缩与共享 KV 池后为 61–102 人天。客户接口、权限与版本须先核实。

### GPUWorks：轻量异构推理管理平台调研与三方选型（2026-12-17）

**[阅读完整历史需求映射、M×H×E、单机 KV、PD 调度、MCP 与产品建议](docs/gpuworks-inference-platform-research-2026-12-17.md)**

![统一推理管理平台建议架构](assets/gpuworks-inference-platform-research/architecture.svg)

- 对比原生 vLLM 脚本、GPUWorks、llm-d、MindIE-Motor；区分单机管理、部署调度和运行时调度。
- 重点拆解 Catalog/Starlark、Day0 模板回收、显存账本、dGPU/Sleep、KV Backend、网络权重分发、Benchmark、Trace、MCP。
- v26.12 明确边界：无负载驱动伸缩，MCP 只读，LMCache 单节点实例、PD 仅 P 侧；全局精确 KV 路由和异构 PD 仍需补齐。
- 建议 GPUWorks 作为通用管理面参考，llm-d / Motor 作为集群运行时参考；按已有硬件给出 PoC 验收。[KV 架构图](assets/gpuworks-inference-platform-research/kv-routing.svg) · [能力评分 SVG](assets/gpuworks-inference-platform-research/capability-scores.svg) · [CSV](assets/gpuworks-inference-platform-research/capability-scores.csv)。

> 官方文档和历史讨论归档，未完成逐文件源码审计及目标硬件实测；评分为主观工程评估。

### DeepSeek-V4.1-Flash：2×950PR + 2×950DT 的 2P1D 异构 PD 部署（2026-12-18）

**[阅读完整组网、部署参数、DP16/EP16 Decode、Proxy 汇聚及验证清单](docs/ascend-950pr-950dt-deepseek-v41-2p1d-pd-deployment.md)**

![2P1D topology](assets/ascend-950pr-950dt-deepseek-v41-2p1d/topology.svg)

- 两台 950PR 分别运行独立 Prefill DP8/TP1/EP8；两台 950DT 组成一个 Decode DP16/TP1/EP16 服务组。
- 单一 PD Proxy 汇聚两个 Prefill 后端（共 16 个 API Endpoint）和一个 Decode 后端（共 16 个 API Endpoint）；P→D 使用 MooncakeConnectorV2，数据面走 UB Super Plane/HIXL。
- 方案依据 vLLM-Ascend DeepSeek-V4.1-Flash 950DT Wide EP 扩展；950PR 模型支持及双 Producer → 单 DP16 Decode 组合仍需专项验证，不标记为官方已验证。

> 目标拓扑设计，非四机实测报告；先验收 950PR Prefill 和多 Producer KV 握手，再做性能压测。

### DeepSeek-V4.1-Flash：PCIe 多卡并行通信与 128K / 50 并发 TTFT 预算（2026-12-17）

**[阅读完整通信推导、Decode 延迟与带宽预算](docs/deepseek-v41-flash-pcie-parallelism.md)**

![双 PCIe Switch 拓扑与通信路径](assets/deepseek-v41-flash-pcie-parallelism/topology.svg)

- 覆盖四卡64K与八卡128K的 TP、EP、PP 和混合并行；明确 CED、mHC、MXFP8 Dispatch、Rank 去重、跨 Stage KV Relay 的计算口径。
- 50个128K冷请求同时到达、TTFT≤20s：普通EP8约66.8 GB/s每卡单向、9.54 GB/s每有向卡对、152.7 GB/s跨Switch单向；单个50 GB/s上行链路仅通信约61s。
- PP2×TP4可降低跨Switch流量，但组内TP及CED负载失衡仍可能限制SLO；单并发Decode延迟采用理论权重访存与集合通信模型。
- 给出算力预算、缓存命中敏感性、版本限制及实机验收矩阵。[带宽图](assets/deepseek-v41-flash-pcie-parallelism/bandwidth.svg) · [CSV数据](assets/deepseek-v41-flash-pcie-parallelism/bandwidth.csv)。

> 理论估算，未完成目标机器实测；不将并发显存容量等同于冷启动TTFT达标。

### AI Infra Agent Developer Platform：软件需求规格说明书（2026-12-16）

**[阅读 SRS V1.0：团队协作、飞书入口、共享 Session、Kubernetes Workspace 与异构算力调度](docs/ai-infra-agent-developer-platform-srs-2026-12-16.md)**

![AI Infra Developer Platform 逻辑架构](assets/ai-infra-agent-developer-platform-srs/architecture.svg)

- 定义面向 vLLM、vLLM-Ascend、SGLang、DeepInfer 研发的统一 Agent 开发协作平台；覆盖组织/RBAC、Agent Adapter、Session、Workspace、Task/Run、Runtime/Daemon、资源池和审计。
- 将飞书定义为一级交互入口：私聊/群聊、@Agent、身份绑定、任务创建、Session 续接、状态/产物回传及审批。
- 明确多人 Session 默认采用单写者、多观察者和控制权租约；Workspace 与 Session 分离建模。
- 规划 Ascend、NVIDIA、AMD/PPU 统一资源抽象；区分轻量共享开发与独占性能测试，预留 Volcano/Kueue/HAMi、Device Plugin 和拓扑感知调度。
- 新增团队运营中心：管理者可查看本团队/组织成员的 Session 工作内容、Agent 活动时间线、任务状态，以及机器/容器/GPU/NPU 的占用映射；支持从人员查 Session、从机器反查使用者。\n- 明确只读观察与控制权分离、敏感信息脱敏、管理操作审计；区分设备分配量与实际利用率，避免把已分配误判为正在计算。\n- 提供 V1.0/V1.1/V2.0 范围、需求 ID、数据模型、状态机、API 草案、非功能指标、验收矩阵及 Sprint 计划。
- 技术参考 Orca、Multica、OpenHands、Paperclip、Scion、AgentTeams；明确第三方现有能力、产品需求和待 PoC 验证项之间的边界。

> 本文为研发评审需求基线，尚需架构评审冻结具体协议、调度器职责、目标硬件和飞书权限配置。

### Agentic Inference Optimization：全生态项目对比与 MindIE-Motor 集成选型（2026-12-12）

**[阅读完整生态分层、18 个项目对比、昇腾支持矩阵及 Motor 集成架构](docs/agentic-inference-optimization-ecosystem-comparison-2026-12-12.md)**

![Agentic Inference Optimization 生态架构](assets/agentic-inference-optimization-ecosystem-comparison/architecture.svg)

- 覆盖概念节点 18 个 canonical 项目及 msServiceProfiler、msAgent、CANNBot-DSL、MindIE-Motor 等关联组件；按 Agent、Harness、搜索/仿真、引擎生成、Kernel、执行面分层，不把不同层项目当成同类竞品。
- 重点比较 InferRSI、RedRSI、CANNBot/CANNBot-DSL 与昇腾原生调优工具；区分真机专项、原生工具链、硬件预设和无证据四个等级。[昇腾支持矩阵](assets/agentic-inference-optimization-ecosystem-comparison/hardware-matrix.svg)
- 建议 Motor 保持唯一生产执行权威；InferRSI 做实验与验收，RedRSI/CANNBot 做策略与候选生成，msModeling/msServiceProfiler 做确定性搜索，msAgent 做诊断。
- 明确 910C/950DT 项目方实验、950PR 证据边界、RoofLang 950DT 仅预设、MetaInfer Hygon 不等于 Ascend，以及 EngineTailor / xLLM Workflow 的许可风险。

> 公开项目能力与项目方实验快照，不代表这些组件已相互集成或已形成生产级集群自治产品。

## 专题方案

### DeepInfer KV Cache Offload：LMCache Connector、独立 KV Store 与昇腾适配评估（2026-12-15）

**[阅读完整 GitHub 生态调查、LMCache #6245 代码拆解、官方接口差异与实施路线](docs/deepinfer-kv-cache-offload-ecosystem.md)**

![DeepInfer KV Cache Offload 逻辑架构](assets/deepinfer-kv-cache-offload-architecture.svg)

- **最接近真实适配**：LMCache PR #6245 有 DeepInfer Scheduler/Worker MP Connector Draft（10 个文件、约 2,304 行新增），覆盖 CA/ICA KV、Runtime State Snapshot、异步 Store/Retrieve、Block Pin；仍 Open + Draft、未合入。
- **关键阻塞**：#6245 使用的 State Snapshot 与 Connector 注册接口，在本次核对的 DeepInfer 官方 main 中未找到对应实现；不能直接安装使用。
- **独立原型**：deepinfer-kv-store-mvp 已有 Memory/Filesystem Backend、LRU、事务恢复和 CUDA Tensor Bridge，但没有真实 DeepInfer E2E、RDMA/3FS 或 NPU 集成。
- **生态结论**：本次未找到 Mooncake、MemCache、Phoenix、MFlashKV 的 DeepInfer 专用 Connector；通用存储能力不等于已适配。
- **工程建议**：第一期先做 Prefix KV Persist/Restore；Decode Active KV Swap 与 Ascend CANN/UDMA Backend 单独立项验证。
- **开发工作量**：NVIDIA Prefix KV 单机 PoC 约 11–18 PW；多机 MVP 累计 19–30 PW；生产级累计 25–40 PW；昇腾 CANN Backend 额外 8–14 PW；Decode Active KV Swap 额外 12–20 PW。均为方案估算，另建议预留 20%–30% 风险储备。

> 证据等级：Draft 代码 / 独立原型 / 官方架构资料；未完成目标硬件端到端验证。


### MFlashKV：设备主动 NVMe I/O、MSA2 与昇腾适配（2026-12-07）

**[阅读完整架构、硬件依赖、横向比较及 PoC](docs/mflashkv-architecture-and-storage-comparison.md)**

![MFlashKV CUDA/Ascend I/O 架构](assets/mflashkv-architecture-and-storage-comparison/architecture.svg)

- 4 KiB raw block、IoLink、submit/finish、graph replay；明确 CUDA RoCEv2 与 Ascend 950 UDMA/URMA 的 DRAM target 边界。
- MSA2 lookahead 与实时 Decode SSD 冷读；对比 Tutti、Phoenix、Mooncake；950PR/DT、910B/C、Hopper、RTX PRO 5000 适配矩阵。
- 公开数据与历史转载分级、IOPS 预算、SSD 安全及寿命、引擎集成与芯片设计启示。[SVG/CSV](assets/mflashkv-architecture-and-storage-comparison/README.md)。

### DeepInfer vs SGLang / vLLM / vLLM-Ascend：性能对比（2026-12-02）

**[阅读完整性能对照、证据等级及 950PR/950DT PoC](docs/deepinfer-performance-comparison.md)**

![B200 AgentX 相对性能](assets/deepinfer-performance-comparison/agentx-relative.svg)

- GPU：SGLang 同机测试、vLLM 发布曲线对照及 B200 社区 AgentX 全并发数据；明确 TTFT 与吞吐权衡。
- 昇腾：950DT 生产披露、未公开竞品对照，950PR/910B/C 同条件性能待测；[SVG 与 CSV](assets/deepinfer-performance-comparison/README.md)。

### DeepSeek 开源推理技术栈引入可行性分析（2026-12-02）

**[阅读八页决策评审稿](docs/deepseek-inference-stack-adoption.md)**

![DeepSeek 开源推理技术全景](assets/deepseek-inference-stack-adoption/architecture.svg)

- 从 2026-10-14 起逐项列出开源日期、commit 和 PR；区分 11-28 README 公告与 12-01 实际提交。
- 逐项比较 vLLM-Ascend 基础组件集成及核心性能特性，标注 Merged / Open / Draft；保留实际 PR 测试条件及数据边界。
- KV Cache Pool 位于引擎与 3FS 之间；覆盖昇腾适配及生产功能缺口。[SVG 图表](assets/deepseek-inference-stack-adoption/README.md)。

- 新增第 8 页：自研推理芯片启示，覆盖 TileLang、硬件特化执行、计算通信融合、内存层级、动态 Runtime 与 Day 0 自动化。

> V0.3：共八个逻辑页，保留原七页引入分析；同条件性能仍待实测。

### Phoenix vs Tutti：直通存储、KV Cache 与模型支持对比（2026-12-02）

**[阅读完整特性、模型、硬件对比及 PoC 方案](docs/phoenix-vs-tutti-storage-and-model-support-2026-12-02.md)**

![Phoenix 与 Tutti 软件栈](assets/phoenix-vs-tutti/architecture.svg)

- **架构差异**：Phoenix host-driven direct DMA / LMCache GDS / phxloader；Tutti GPU-driven NVMe / 原生 KV Connector。
- **模型边界**：Tutti v0.2.0 支持 MiniMax M3 特定布局，通用 multi-group、DeepSeek 与 CUDA Graph 不支持；V4.1 Flash 优先验证 Phoenix + LMCache。
- **昇腾**：Tutti Roadmap #16 披露 910B 可行性验证，尚未开源；Phoenix NPU 路径仍处研究阶段。
- **性能**：保留公开带宽、H20 TP8 的 5 秒 TTFT 并发实验与 [SVG/CSV 数据](assets/phoenix-vs-tutti/README.md)；非同环境直接对照。

> 公开资料归档，历史细项未逐项复核处已标注，未进行目标硬件实测。

### MindIE-Motor vs llm-d：分布式推理运行时架构与功能对比（2026-11-27）

**[阅读完整架构对比、能力矩阵、适配工作量与异构推理平台建议](docs/mindie-motor-vs-llm-d-architecture-comparison-2026-11-27.md)**

![Motor 与 llm-d 整体架构](assets/mindie-motor-vs-llm-d/architecture.svg)

- **硬件生态专题（4.5）**：按 nightly E2E、社区 PD、厂商 PoC 与未确认分级；覆盖 NVIDIA/AMD/Intel/TPU、天数、沐曦、壁仞、摩尔线程、海光、Rebellions、昇腾，附 Connector 与适配边界。[硬件生态矩阵](assets/mindie-motor-vs-llm-d/hardware-ecosystem.svg)。
- **跨硬件适配工作量（估算）**：Motor → GPU 100–190 人天；llm-d → NPU 75–155 人天。PD 可能是例外，完整 RAS 对齐另行评估。
- **配图与数据**：[独立 SVG、CSV 资产目录](assets/mindie-motor-vs-llm-d/README.md)。

- **架构差异**：Motor 侧重 Coordinator / Controller / NodeManager 集成式运行时；llm-d 侧重 Gateway / EPP / K8s 控制器的可组合架构。
- **功能对比**：请求调度、PD/EPD、KV 索引与池化、弹性伸缩、硬件级故障恢复、多租户及 MHE 配置。
- **选型建议**：昇腾优先 Motor，NVIDIA 优先 llm-d；异构 MaaS 采用统一控制面与多 Runtime Adapter，避免双重实例选点。
- **验证边界**：跨厂商路由不等于跨芯片 KV 共享；按 KV ABI 兼容域组织缓存，附性能、故障、扩缩容及正确性 PoC 矩阵。

> 架构选型归档，版本细项未重新逐项核验，评分不代表实测性能。

### AI Gateway 选型：Higress / APISIX / LiteLLM / agentgateway / Kinference / ModelSphere（2026-11-06）

**[阅读完整能力矩阵、架构选型与部署 PoC 方案](docs/ai-gateway-comparison-for-mindie-motor-and-heterogeneous-maas-2026-11-06.md)**

- **分层架构**：企业 Gateway 负责鉴权、租户、Token 配额和模型服务级路由；MindIE Motor 保留 PD/EP 与 KV Conductor 内部调度，避免双重选路。
- **生产优先**：910C + DeepSeek V4.1 Flash 推荐 Higress（或 APISIX）+ MindIE Motor；租户账务侧重时评估 LiteLLM。
- **Kinference 定位**：真实 KV 事件 + Token Block + 预测 TTFT + K8s InferencePolicy，有 Prometheus/Grafana；但 Kinference 与 Buoyant Gateway 均为 Alpha，不应直接替换 Motor。
- **监控纠偏**：MindIE Motor 官方已经提供 Prometheus、Grafana、Tempo 等可观测性示例与三套 Dashboard；建议直接复用，并增加 Gateway 和 NPU 指标。
- **能力边界与验收**：区别服务级路由/真实 KV 亲和/跨芯片 KV 数据互通，提供 SSE、配额、故障、TTFT/TPOT 和可观测性的 PoC 测试矩阵。

> 公开源码与文档选型报告，支持矩阵不等于 910C/NVIDIA 目标组合已完成实测。

### ModelSphere vs MindIE Motor：异构 MaaS 控制面与分布式推理运行时（2026-11-06）

**[阅读完整架构对比、能力矩阵与 910C PoC 方案](docs/modelsphere-vs-mindie-motor-control-plane-2026-11-06.md)**

- **选型结论**：ModelSphere 偏多模型、异构资源、SLO 决策与 AutoTune；MindIE Motor 3.2.0 偏昇腾 PD/EPD、KV Conductor、实例编排与故障恢复。
- **KV 路由差异**：ModelSphere CART 是字符前缀/路由历史估计；Motor KV Conductor 依赖真实 KV 事件与 HBM/CPU/Disk 块索引，不能将两者等同于跨芯片共享 KV。
- **支持边界**：Motor 的 KV Pool、请求续推、自动扩缩容受引擎和 K8s/Docker 模式约束；ModelSphere 的 PD/L3 KV 宣称需要按硬件和引擎链路验证。
- **落地建议**：910C 的 DeepSeek V4.1 Flash PD 优先 Motor；跨 NVIDIA/Ascend 的 MaaS 上层可借鉴 ModelSphere 的 Console、Catalog、SLO 与 AutoTune。
- **现场风险**：Linux 5.10 + 灵衢 x86 的 MemCache 地址窗口问题不能通过替换上层控制面解决；附缓存验收、扩缩容、故障恢复的 PoC 步骤。

> 本篇以公开代码和官方文档为依据，明确区分现有特性、受限支持与待端到端验证的跨硬件能力。

### vLLM × vLLM-Ascend：最近三个月 Top 架构新特性（2026-10-30）

**[阅读两社区 Top 10 对比、HiSparse/Elastic EP 深析与硬件 PoC 建议](docs/vllm-vllm-ascend-top-features-2026-07-10.md)**

- **统计窗口**：2026-07-30 至 2026-10-30；排除新增模型支持，重点讨论执行架构、KV、并行、权重及调度。
- **vLLM Top**：HiSparse、Elastic EP、Model Runner V2、Preload/Fast Start、Tiered KV、KV Push/双向传输。
- **vLLM-Ascend Top**：Sparse KV Offload（Hybrid HiSparse 对齐中）、PCP/DCP、KV Pool、TurboQuant/C8、NPU Graph、NetLoader/RFork。
- **状态边界**：严格区分 Released、RC、Merged/Experimental、Draft/RFC；Ascend HiSparse 完整适配尚未合入。
- **实施优先级**：长上下文稀疏 KV、动态 EP、Weight/Engine 解耦；分别提出 RTX PRO 5000、H800、910B、910C（5.10/灵衢）、950PR 的验证矩阵。

> 这是面向技术选型的阶段性盘点，不是所有模型、卡型与并行组合均已正式支持的声明。


### Tutti × Gandalf × DeepSeek V4.1 Flash：寿命感知 SSD KV Cache（2026-10-25）

**[阅读完整架构分析、容量推导与 PoC 方案](docs/tutti-gandalf-deepseek-v41-flash-ssd-kv-lifecycle.md)**

- **架构互补**：DeepSeek V4.1 定义 KV 生命周期，Gandalf 控制 SSD Admission / TBW，Tutti 提供 GPU-centric NVMe I/O 数据面。
- **模型特殊性**：CSA2 Global KV / Indexer 是长期前缀恢复状态，128-token SWA 优先由 Bounded Replay 重建；不能简单把全部 Sparse 状态排除在 SSD 外。
- **寿命边界**：Gandalf 论文的平均 7.3× 来自其他模型与特定 Trace，不是 V4.1 的实测；先验证 Global KV 增量持久化、去重与写预算。
- **适配状态**：Tutti 有 vLLM Connector，但 DeepSeek 专门适配、FP4/Indexer 恢复闭包、特定 GPU↔SSD P2P 路径仍需验证。
- **Engram SSD Offload 性能**：新增 vLLM PR #62238/#56757、B200/Strix Halo 的 Prefill/Decode 实验数据及 Page Cache/Host 同步开销；默认优先 CPU DRAM，SSD mmap 仅作为容量受限时的实验方案。
- **实施顺序**：Trace Replay → Gandalf-inspired Policy 基线 → Tutti V4.1 Adapter → PD 分离跨节点管理。

> 这是**设计和适配评估**，非 Tutti × Gandalf × V4.1 已通过端到端生产验证的声明。

### NVIDIA Flare Local Inference：专用推理引擎架构与 RTX PRO 5000 适配评估（2026-10-24）

**[阅读完整技术评估与 PoC 方案](docs/nvidia-flare-local-inference-architecture-and-rtx-pro-5000-evaluation.md)**

- **架构**：Python Ignition 准备模型与 CUDA Graph，Rust Helios 使用不可变 Runtime Package 进行原生服务。
- **Agent 状态**：将 Attention KV、Recurrent State、分支与推测解码回滚统一纳入缓存恢复语义。
- **适配边界**：仅面向 NVIDIA SM120/SM121；RTX PRO 5000 72GB 架构匹配，但 TP8 和具体模型组合不能推定已验证。
- **决策**：建议先以同机 Qwen TP2、GLM/DeepSeek 支持的 TP4 做正确性和 TTFT/TPOT 对照，不把研究原型直接替代 vLLM 生产服务。

> 原文明确定位为研究原型。文档区分上游实现证据、设计目标和待实测能力。


### Client-Owned KV Cache：客户端主导的推理状态管理

**[阅读完整设计文档](docs/client-owned-kv-cache-design.md)**

针对 Agent / DeepSeek Harness 多轮推理提出的 **Stateful Inference Control Plane**：

- 客户端持有会话语义状态与 KV Cache 生命周期控制权；服务器仅持有可随时替换的计算副本。
- Checkpoint / Export / Import / Restore / Pin / Unpin / Fork / Prefetch / Demote / Delete。
- 不可变 Snapshot DAG、Manifest/Chunk、两阶段提交、Lease + Generation Fence、异步 GC。
- vLLM / vLLM-Ascend / SGLang 引擎适配，以及 LMCache / Mooncake / NVMe 数据后端。
- 混合状态模型（包括 DeepSeek-V4.1-Flash 的 Global KV、SWA、Indexer）与 Bounded Replay。
- 客户端物理存储、同 ABI 直接恢复、跨引擎转换分期实施；兼容性不足时自动恢复到 Prefill。
- 安全、租户隔离、可复算历史、容量和网络成本、PoC、Benchmark、工程里程碑。

> 当前内容为 **设计方案**，不是已经完成或验证的生产实现；方案中的新 API、SDK 与 Protocol 属于待开发部分。上游已有能力与具体参考链接详见文档第 8、18 节。

**维护说明**：创建日期 2026-10-17。工程实现前需固定模型权重、引擎 commit、Attention Backend 与具体硬件，对照测试矩阵验证。

### Linux 5.10 + 灵衢 HCCS：DRAM 物理地址不重叠时的四路线替代方案（2026-10-23）

**[阅读最新实测约束与决策表](docs/ascend-kernel510-hccs-dram-address-mismatch-kv-offload-comparison.md)**

- **现场已确认**：MemFabric `mem_scan.py` 结果为 0 GB，且 x86 DRAM 与所需 HCCS 地址窗口无重叠；原 `device_sdma` 直访 DRAM PoC 暂停。
- **本地 CPU DRAM Offload**：优先评估 LMCache-Ascend MP；同时保留 vLLM-Ascend CPU OffloadingConnector。
- **跨节点 KV Pool**：对照 Mooncake Ascend Direct Buffer Pool 与 YuanRong HIXL/HCCS Buffer Pool；LMCache HCCS P/D 示例是单机双 NPU 的有限验证，跨机仍需测试。
- **内核/BIOS**：不能把标准 UMDK/URMA 的 6.6 公开构建基线推广至所有数据面；BIOS 升级需特定 OEM 补丁号和地址修复证据。

> 本篇结论优先级**覆盖** 2026-10-20 旧调研中尚无现场证据时的 MemCache `device_sdma` 首选建议。

### 灵衢 KV Cache Pool：910C / x86 / Kernel 5.10 可行性与 PoC

**[阅读完整调研与实施方案](docs/ascend-910c-kernel510-kv-cache-pool-feasibility.md)**

- 比较 Mooncake 原生 UB/URMA、Ascend Direct、MemFabric、MemCache 与 YuanRong DataSystem 的职责与兼容性。
- 以昇腾官方 A3 + MemCache + MemFabric + Linux 5.10 参考实践为基线，说明与新版 HDK/CANN 的版本约束。
- 评估 DeepSeek V4.1 Flash 的混合 KV/SWA/Indexer 状态、AscendStore 支持以及尚未验证的组合风险。
- 给出环境检查、device_sdma 数据面、MemCache、模型基线、远端 KV 与 SSD 的五级 PoC 验收流程。
- **明确区分组件级支持和完整组合实机验证**，列出上游参考资料及纠错记录。

> 更新日期：2026-10-20；当前结论为技术评估，并非已在目标服务器完成兼容性认证。
