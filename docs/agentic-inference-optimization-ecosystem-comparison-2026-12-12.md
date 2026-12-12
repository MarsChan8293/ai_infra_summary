# Agentic Inference Optimization 生态全景与 MindIE-Motor 集成选型

> 2026-12-12 · 基于 ai_infra_relationship 的 Agentic Inference Optimization 概念节点及关联项目核验 · 面向 NVIDIA / Ascend 异构分布式推理产品设计。公开项目能力、项目方实验、推断和待实测项分开标注。

## 1. 执行摘要

本报告覆盖概念节点 YAML 中列出的 18 个 canonical 项目，并补充页面正文关联的 MindIE-Motor、msServiceProfiler、msAgent、CANNBot-DSL、RSI-Harness、MindIE Agent 等支撑组件。它们不是 18 个同类竞品，而是覆盖不同优化层次的生态：

1. **Agent / 自进化策略**：RedRSI-Serve、EAT、CANNBot、MindIE-SD、msAgent。
2. **Harness / 正确性与性能验收**：InferRSI、EngineTailor、SEIS、Hyperloom、GEAK、kern-rsi-demo、FlashInfer-Bench、xLLM Workflow。
3. **参数搜索、仿真与诊断**：msModeling、msServiceProfiler、AscendRoad、RoofLang、msAgent。
4. **模型专用推理系统生成**：MetaInfer、VibeSys、Kern。
5. **硬件专用算子与编译**：CANNBot-DSL、GEAK、FlashInfer-Bench。
6. **分布式执行面**：MindIE-Motor。它是集群执行底座，不是 RSI 优化器。

### 结论

- **MindIE-Motor 应继续作为唯一生产执行控制面**：负责服务实例、P/D、NodeManager、部署、扩缩容、健康检查和故障恢复。
- **InferRSI 最适合作为第一阶段的优化 Campaign / Harness / Evidence Plane**：负责 baseline、候选、正确性、性能门禁、实验记录和可复现知识。
- **RedRSI-Serve 最值得吸收的是多 Agent 自进化和 Ascend Runtime Hot-Swap**：但其引擎补丁必须针对当前 vLLM-Ascend / CANN 版本重新 qualification，不能直接照搬旧适配。
- **昇腾原生优化组件不应被 RSI 项目重复实现**：优先复用 msModeling / OptiX 做配置搜索，msServiceProfiler 做采集和确定性寻优，msAgent 做瓶颈归因，CANNBot / CANNBot-DSL 做 NPU Agent 工作流与算子生成。
- **RoofLang 的 Ascend 950DT preset 不是 950DT 真机验证**；MetaInfer 的 Hygon K100AI DCU 也不是 Ascend 支持证据。硬件预设、框架可运行、真机实验、生产级多机验证必须分开统计。
- **目前没有证据表明上述任何 RSI 项目已经与 MindIE-Motor 完成端到端集成**。应通过 Adapter、Candidate Deployment、Worker Control、独立验收和版本晋级逐步建立集成，而不是把多个项目的功能清单拼成“已经具备”的产品能力。

![Agentic Inference Optimization 生态分层](../assets/agentic-inference-optimization-ecosystem-comparison/architecture.svg)

## 2. 评估范围与证据口径

### 2.1 概念节点收录范围

canonical Concept 节点的 projects 字段列出 18 个项目：

- kern-rsi-demo
- MetaInfer
- Kern
- VibeSys
- RoofLang
- GEAK
- Hyperloom
- CANNBot
- FlashInfer-Bench
- EAT
- InferRSI
- SEIS
- msModeling
- xLLM Workflow
- EngineTailor
- AscendRoad
- MindIE-SD
- RedRSI-Serve

概念正文还链接了 MindIE-Motor、msServiceProfiler、msAgent、CANNBot-DSL、RSI-Harness、MindIE Agent、ShinkaEvolve 等支撑项目。它们有些属于优化闭环中的一个子组件，不应因出现在同一概念页就被等同为完整 RSI 系统。

### 2.2 昇腾证据等级

| 等级 | 定义 | 可以得出的结论 |
|---|---|---|
| A — Ascend 真机专项验证 | 有明确 Ascend 型号、实验配置、结果或可核验 PR/Issue | 仅能对该型号、模型、引擎和配置声明已验证 |
| B — Ascend 原生工具/后端 | 有 CANN、torch_npu、AscendC、ACLGraph、NPU Profiler 或官方 Ascend workflow | 可认为有昇腾专用实现；不自动等于特定型号完整 E2E |
| C — 硬件预设/仿真 | 存在 Ascend 硬件描述或分析模型，但未找到对应真机执行证据 | 只能用于设计搜索或分析估算 |
| D — 未发现昇腾证据 | 项目公开支持范围是其他硬件，或未发现 Ascend backend | 不能宣称昇腾支持 |

“支持 vLLM”不等于“支持 vLLM-Ascend”；“支持 NPU”不等于“支持 910B / 910C / 950PR / 950DT 全部型号”；“多机部署”也不等于生产级集群自治。

### 2.3 能力成熟度口径

- **闭环完整性**：是否有 baseline、profile、候选修改、正确性门禁、真实 benchmark、晋级/回滚。
- **优化对象**：参数、算子、引擎源码、模型专用 Runtime、Agent 团队本身或集群架构。
- **执行所有权**：优化器是否自己启动/停止引擎，还是能将执行委托给 Motor 等外部平台。
- **集群能力**：区分单机多卡、多机实验、跨实例联合优化、K8s 资源编排和生产发布治理。
- **商业可用性**：公开仓库不自动等于可商用；许可证不明确时必须单独核实。

## 3. 全生态项目矩阵

| 项目 | 技术定位 / 主要优化对象 | 昇腾证据 | 对 MindIE-Motor 的价值与边界 |
|---|---|---|---|
| **InferRSI** | Harness、Campaign、Box、Benchmark、Knowledge；优化参数与引擎代码候选 | **A/B**：有专用 vLLM-Ascend Box / NPU Backend、ACLGraph、Zygote；950DT 有多 Rank 实验，另有 910B/910C/950PR 相关任务记录，部分结论为实验性或 INCONCLUSIVE | 第一阶段首选验收与实验管理底座；需新增 MotorServiceLab / 远端 Candidate Adapter。现有本地 device lease 不等于跨 Pod / 多机服务所有权 |
| **RedRSI-Serve** | 双层 Multi-Agent、Workflow Evolution、引擎 Hot-Swap；优化算子、Graph、调度、通信和 Serving | **A/B**：公开 16×910C DeepSeek V4.1 Flash、16×950DT Qwen-VL 专项包；未找到同等级 950PR 专项包 | 多 Agent 和 NPU Runtime 热更新的重要来源；必须重做当前 vLLM-Ascend / CANN 版本适配，并将进程生命周期交给 Motor |
| **EngineTailor** | Model × Device × Workload × Precision 的 minimal complete engine；受保护 Judge、Recipe 和跨轮优化 | **D**：公开验证集中于 NVIDIA / Apple Silicon；未确认 Ascend backend | 借鉴隔离 Worker、独立验收、negative control、recipe qualification；许可证 PolyForm Noncommercial 1.0.0，商用前必须取得许可 |
| **SEIS** | Coding Agent 跨轮修改 mini-SGLang 源码；Kernel / Runtime / Scheduler 联合优化 | **D**：CUDA / NVIDIA 研究基线 | 借鉴连续源码演化和冻结 benchmark；CANN、NPU profiler、vLLM-Ascend 构建和数值门禁需重做 |
| **EAT** | Supervisor 自演化 Agent Team；优化对象首先是 Agent 团队角色、提示词、阶段和资源分配 | **D**：公开 GPU kernel 与 Apple M4 Pro 推理任务；未见 Ascend 原生支持 | 借鉴 Supervisor 根据评测轨迹调整 Agent team；不能替代 Serving Harness 或 Motor |
| **kern-rsi-demo** | Kern Manifest 上的多 Agent 单 GPU 优化示例；ABBA、GPU lease、独立晋级 | **D**：NVIDIA Ampere–Blackwell；单 GPU 研究示例 | 借鉴 workload-weighted objective、ABBA、单设备 lease 和独立验收；不代表多机 PD / EP |
| **MetaInfer** | LLM 生成专用 inference framework、模型移植、Kernel 优化和 model-framework-hardware co-adaptation | **D（Ascend）**：公开案例包括 NVIDIA A800、Hygon K100AI DCU；没有 Ascend 实测证据 | 适合研究模型/硬件专用引擎生成和异构适配；Hygon 案例不能外推成 Ascend 支持 |
| **VibeSys / VibeServe** | 从需求、模型、workload、拓扑生成或重构完整 Serving Stack；独立 Judge | **D**：NVIDIA、AMD MI300A、AWS Trainium2；未核实 Ascend/CANN backend | 借鉴 Outer-loop Designer、Inner-loop Implementer、Independent Judge；迁移 Ascend 需重建 compiler / profiler / runtime adapter |
| **Kern** | Manifest + model-agnostic Runtime 的模型专用执行包；Agent 修改执行图、Kernel、并行和 KV 状态 | **D**：当前公开 Runtime 主要绑定 NVIDIA CUDA | 借鉴 typed Manifest、State Ownership 和小范围可验证执行契约；Ascend 需重做 backend、collective、Graph capture 和数值门禁 |
| **RoofLang** | Workload / Hardware Graph、语义保持变换、placement、Roofline + 离散事件仿真；搜索系统架构 | **C**：有 Ascend 950DT hardware preset；正式评估主要为 NVIDIA，公开数字属于 analytical estimates | 可用于 TP/DP/EP/PP、P/D、KV lifecycle 和 placement 的架构搜索前置筛选；不能替代真机 msModeling / benchmark |
| **GEAK** | AMD Agentic Kernel + E2E serving 优化；deterministic workflow 下钻到 Kernel | **D**：AMD ROCm / Instinct | 借鉴 E2E 先定位瓶颈、再下钻 Kernel 的两层工作流；不是 Ascend backend |
| **Hyperloom** | AMD 多 Agent Inference Optimization Harness；Framework、Kernel、Sweep、E2E Validation、Recipe KB | **D**：AMD Instinct / ROCm，公开覆盖 vLLM、SGLang、xDiT | 借鉴多 Agent 分工、KEEP/REVERT、baseline anchor 和跨 Session Recipe；需移植 NPU 工具链 |
| **CANNBot** | Ascend Infra Agent / Plugin / Harness；模型推理、并行、KV、Attention、融合算子、量化和图模式 | **B**：原生面向 Ascend / CANN，提供 model-infer-optimize 等 Agent workflow；生产多机闭环仍需核实 | 昇腾 Agent Skill 和优化角色的重要来源；可与 InferRSI 验收、Motor 部署组合，不能把模型级优化流程当成集群自治 |
| **CANNBot-DSL** | Agent-friendly Kernel DSL / Compiler / AOT / Native Operator Package | **B**：公开配套口径面向 950PR / 950DT（ARCH 3510），覆盖 Attention、Sparse MLA、Indexer、量化 GEMM 等；型号支持声明不等于已完成每种算子的真机验收 | 昇腾算子生成和编译层；它不是独立 RSI Agent，应由 CANNBot / RedRSI 等上层调用 |
| **FlashInfer-Bench** | AI-generated GPU Kernel 的 Trace、Correctness、Benchmark、Best Candidate、apply() 到 Serving Engine | **D**：NVIDIA CUDA；对接 SGLang / vLLM | 借鉴 Kernel Trace、真实 Serving workload 验收和动态替换协议；Ascend 需建立 CANN / Triton-Ascend 的等价执行后端 |
| **msModeling** | Ascend Serving Simulation + OptiX / PSO / Early Rejection；搜索 TP/EP/PP、P/D 和 Batch 参数 | **B**：昇腾原生，覆盖仿真与真实 Serving 参数优化；具体卡型和版本仍需逐项校准 | 配置级搜索的优先复用组件；与 Motor Deployer / Profiling 建 Adapter，不等于任意改写 Scheduler / KV 源码 |
| **msServiceProfiler** | 请求级 Profiling、性能分析、专家建议、Serviceparam Optimizer / PSO | **B**：昇腾工具链；文档覆盖 Motor、vLLM-Ascend、SGLang 的采集/服务化调优场景，并有 multiple deployment policy | 最适合做 Ascend profiling 和确定性参数搜索的基础组件；多机部署不自动意味着全局 PD 自动优化或生产回滚 |
| **msAgent** | MindStudio Agent / Skills；慢 Rank、通信、计算瓶颈诊断 | **B**：Ascend Profiler / 集群诊断技能 | 作为 Motor Profiling 后的诊断专家；诊断本身不负责候选部署、全局搜索、晋级和回滚 |
| **AscendRoad** | Ascend Skills：自动安装、压测、配置寻优、日志采集、PD 仿真 | **B**：面向 Ascend 的部署和优化流程；具体 SKU、跨主机租约和生产回滚尚未核实 | 可复用部署/采集/仿真 Skill；不能将 README 中多机流程等同于在线 Cluster RSI |
| **xLLM Workflow** | Agent-ready NPU 工程工作流：Research → Learn → Code → Review → Validate → Record | **B**：xLLM NPU 主路径；vLLM-Ascend / SGLang 为实验 Adapter / Artifact 分析，不是完整主路径 | 借鉴工程工作流、实验生命周期和技能拆分；主路径绑定 xLLM，且 README 未提供 LICENSE，复用代码前需确认授权 |
| **MindIE-SD** | Ascend Diffusion / DiT 推理优化；多角色 Agent、资源分配、并行和通算重叠 | **B**：Ascend 原生；Agent workflow 面向扩散/多模态任务 | 可借鉴 Agent 角色契约和资源租约；不能直接当作通用 LLM Serving RSI |
| **MindIE-Motor**（概念正文关联） | 分布式 Serving Runtime / Control Plane；P/D、Coordinator、实例管理、扩缩容、故障恢复 | **B/A**：Ascend 执行面 | 生产执行和资源生命周期唯一权威；不负责 Agent 自主生成优化假设，也不等于自带全栈 RSI |

## 4. 昇腾支持的关键结论

![项目昇腾支持证据矩阵](../assets/agentic-inference-optimization-ecosystem-comparison/hardware-matrix.svg)

### 4.1 真正值得优先研究的昇腾项目

**第一梯队：InferRSI、RedRSI-Serve、CANNBot / CANNBot-DSL。**

- InferRSI：重点是 NPU Backend、vLLM-Ascend Box、ACLGraph 重捕获、Worker 事务、Zygote 和实验验收。
- RedRSI-Serve：重点是多 Agent 自进化、vLLM-Ascend Worker Extension、ACLGraph / CANN Runtime 热更新，以及 910C / 950DT 多机案例。
- CANNBot：提供 Ascend 原生 Agent / Plugin / Skill / Harness，能覆盖从模型推理优化到算子开发。
- CANNBot-DSL：提供 Agent 可操作的 Ascend Kernel DSL、Compiler、AOT 和 Native Operator Package，是上层 Agent 修改算子的工具链。

这四者解决的问题并不相同：InferRSI 负责“实验是否可信”，RedRSI 负责“Agent 如何持续进化”，CANNBot 负责“昇腾领域工作流”，CANNBot-DSL 负责“算子如何生成和编译”。

### 4.2 第二梯队：昇腾服务调优与诊断组件

- **msModeling**：参数/并行计划搜索，包含仿真和 OptiX 真机优化；适合生成候选配置。
- **msServiceProfiler**：性能采集和确定性参数搜索；适合形成 baseline、profiling 和参数 sweep。
- **msAgent**：慢 Rank、通信、计算归因；适合解释为什么某一轮性能没有提升。
- **AscendRoad**：部署、压测、数据采集、PD 仿真和调优 Skills；适合把流程编排成可执行步骤。
- **xLLM Workflow**：昇腾 xLLM 主路径的工程优化闭环；可借鉴 Research/Code/Validate/Record，但不能将实验 Adapter 视为 vLLM-Ascend 正式支持。
- **MindIE-SD**：DiT / Diffusion 多卡优化和资源分配的专用经验，不宜直接泛化到 DeepSeek LLM。

这些组件组合起来可以形成 Ascend 原生优化工具链，但目前没有证据证明它们已经自动组成一个带全局资源租约、Candidate Promotion、生产 Canary 和事务回滚的统一产品。

### 4.3 两个容易误判的“昇腾支持”

1. **RoofLang**：有 Ascend 950DT hardware preset，但论文/项目的正式评估以 NVIDIA 为主，数值是 analytical estimates。应标为架构建模能力，不是 950DT 真机支持。
2. **MetaInfer**：有 Hygon K100AI DCU 的异构 accelerator 案例，但 Hygon DCU 与 Ascend NPU 是不同硬件、编译器和运行时栈。不能将其计入昇腾支持矩阵。

## 5. InferRSI 与 RedRSI-Serve 的深入对比

| 维度 | InferRSI | RedRSI-Serve | 对产品的意义 |
|---|---|---|---|
| Agent 组织 | 外部 Coding Agent 驱动为主，Harness 负责约束执行 | 双层 Multi-Agent，能演化 Agent 角色和工作流 | 可让 RedRSI 提案，InferRSI 验收 |
| Knowledge / Skill | 有结构化 Skill Library、来源和实验知识 | 硬件/目标范围的经验记忆和 Workflow Evolution | 统一存储到产品 Knowledge / Recipe |
| 实验管理 | Baseline / Candidate / Campaign、AB/BA、独立评测 | 候选并行、Pareto 晋级和实验轨迹 | 复用 InferRSI 的实验契约 |
| 正确性 | Golden、Token ID、Logprobs、KL 等策略化门禁 | Host / Scheduler / Routing 严格门禁，低精度 Kernel 可用校准容差 | 统一按算子/模型/精度定义验收策略 |
| 昇腾 Runtime | NPU Backend、ACLGraph、Zygote、Worker Box | vLLM-Ascend Hook、ACLGraph、Triton-Ascend / CANN 缓存路径 | 不能只选一个；需按当前 CANN / vLLM-Ascend 版本 qualification |
| 多机 | 本地多卡和可扩展实验机制；远端服务需要 Adapter | 有 16 卡多机优化案例，仍不是完整集群资源管理器 | Motor 负责多机实例和资源 |
| 代码产物 | Patch / Candidate / Evidence | engine.patch、启动配置、实验记录 | 统一打包为 EngineBundle |
| 回滚 | 实验级卸载、恢复和失败隔离 | 热更新事务与版本回退 | 生产回滚应由 Motor / 发布控制面仲裁 |
| 主要短板 | 不是 Serving Engine；本地 device lease 不能替代 K8s lease | 专用热更新路径和引擎版本绑定；不具备通用资源池控制面 | 需要 Motor Adapter 和集群事务 |

### 5.1 已公开昇腾性能证据

**RedRSI-Serve：**

| 场景 | 项目方报告 | 解释 |
|---|---:|---|
| 16×910C，DeepSeek V4.1 Flash 在线 | 85.1 → 228.8 tok/s，2.69× | 指定配置和负载下的在线输出吞吐 |
| 同一 910C 场景 24h 指标 | 3.01× | 长周期报告口径，不应与单次在线吞吐混用 |
| 16×910C Batch | 96.3 → 429.7 tok/s，4.46× | 离线/Batch 负载，不等同在线 Goodput |
| 16×950DT，Qwen-VL，四节点 12P:4D | 0.50 → 9.60 QPS，19.2× | 项目方报告；不同于同卡数、同模型的基线对照 |

**InferRSI：**

- 8×950DT Hy4-Flash-FP8 的一项公开优化记录，TPOT P50 从 11.439ms 降至 3.490ms；Round 50 候选 20/20 请求逐 Token 一致，AIME2026 30/30。最终 3ms/token 目标未完成。
- 950DT 的 Native HTTP Control / ACLGraph 路径有 8 Rank 实机 PR 证据。
- Zygote / NPU IPC 的部分加速数字来自专项 POC，不能将所有 IPC 缓存能力视为已合入稳定主路径。
- 950PR 的专项任务有 INCONCLUSIVE 记录，不应标成已达成生产性能目标。

**比较限制：** 两项目模型、硬件、并行度、请求分布、量化、SLO、统计窗口不同。上述数字用于证明“各自有实机优化工作”，不用于给项目做性能排名，也不代表所有型号可复现。

### 5.2 版本适配风险

RedRSI 的公开 vLLM-Ascend 热更新补丁基于较早的 vLLM-Ascend / CANN 组合。InferRSI 的 NPU Box、ACLGraph 和 Zygote 也存在特定 vLLM / Model Runner 版本约束。产品集成前必须锁定：

- vLLM / vLLM-Ascend / SGLang commit；
- CANN、torch_npu、PyTorch、Python、驱动和固件；
- Model Runner / ACLGraph / Triton-Ascend 版本；
- TP / DP / EP / PP / P-D 组合；
- Worker Extension API 和 Collective RPC 行为；
- 算子精度、KV 布局和 Graph 生命周期。

不能把某一 PR 的 950DT TP8 通过结果外推到 910C、950PR、DP>1 或多实例 P/D 在线更新。

## 6. 对 MindIE-Motor 的集成架构建议

![MindIE-Motor 与 Agentic RSI 生态集成架构](../assets/agentic-inference-optimization-ecosystem-comparison/architecture.svg)

### 6.1 责任边界

| 层 | 推荐组件 | 唯一职责 |
|---|---|---|
| Strategy / Multi-Agent | RedRSI Agent、CANNBot Agent、可选 EAT Supervisor | 生成假设、分解任务、决定下一轮搜索方向 |
| Knowledge / Skills | InferRSI Skill Library、CANNBot Skills、AscendRoad、msAgent Skills | 提供可追溯的硬件、引擎和问题知识 |
| Experiment / Judge | InferRSI Harness / Box | Baseline、Candidate、正确性、性能、证据和晋级判定 |
| Deterministic Search | msModeling OptiX、msServiceProfiler Optimizer | 参数空间搜索、仿真筛选、真实测量 |
| NPU Kernel Toolchain | CANNBot-DSL / AscendC / Triton-Ascend | 算子生成、编译、测试和封装 |
| Runtime Control Plane | MindIE-Motor | 实例、P/D、部署、扩缩容、健康、故障恢复 |
| Resource Plane | Kubernetes + Volcano / Kueue / device plugin | NPU 租约、Candidate 隔离、队列和资源配额 |

### 6.2 建议的优化闭环

1. **Observe**：Motor Coordinator 提供实例、角色、DP Rank、请求和 KV 指标；msServiceProfiler / Profiler 收集 Trace。
2. **Diagnose**：msAgent 分析快慢 Rank、通信、计算和算子热点；Agent 结合 Knowledge 形成瓶颈假设。
3. **Search**：msModeling / OptiX 先对 TP/EP/PP、P/D 配比、Batch 等配置做候选搜索；需要源码或算子优化时再交给 RedRSI / CANNBot。
4. **Candidate**：Motor Deployer 创建隔离 Candidate Service；镜像、源码 Patch、配置和资源拓扑固定版本。
5. **Correctness**：InferRSI Harness 执行 Golden、Token ID、Logprobs / KL、KV 和状态一致性检查。
6. **Benchmark**：在同一模型、权重、输入输出长度、并发、SLO 和硬件拓扑下测 TTFT、TPOT、ITL、Goodput、错误率和资源消耗。
7. **Promote / Rollback**：Judge 给出晋级建议；Motor 执行 Canary / 版本切换和回滚。LLM Agent 不直接持有生产实例的 stop / delete 权限。
8. **Memory**：保存成功和失败的 Recipe，绑定硬件、CANN、引擎 commit、模型、并行度和 workload 条件。

### 6.3 MindIE-Motor 侧必须新增的接口

优先新增独立 RSI Adapter / Service，不直接让 Agent 修改 Controller 状态机：

- **discover_targets(pool, service)**：服务、实例、角色和 Rank 发现。
- **snapshot_service(service)**：获取当前镜像、配置、拓扑和版本快照。
- **collect_metrics(target, window)**：统一指标窗口。
- **start_profiling(target, profile)** / **stop_profiling(target)**：复用 Coordinator Profiling。
- **create_candidate(snapshot, patch, config, resources)**：创建隔离候选服务。
- **wait_ready(candidate)**：检查 Engine 和 P/D 就绪。
- **run_workload(candidate, workload)**：固定工作负载压测。
- **promote(candidate, policy)** / **rollback(candidate)**：由发布控制面执行。

Worker 热更新单独作为后续能力：增加 Generation ID、全 Rank ACK、跨 P/D 实例事务、超时隔离和全局回滚。热更新失败不得影响 Motor 的故障恢复主流程。

### 6.4 不能重复建设的能力

- 已有 msServiceProfiler / msModeling 的参数搜索，不应再让 RedRSI 和 InferRSI 各自实现一套无协调的 PSO / sweep。
- 已有 Motor 的实例管理、扩缩容和 FT，不应让 RedRSI 直接启动、停止生产引擎。
- CANNBot-DSL 是编译/DSL 层，不是 Agent；应由 Agent / Harness 调用。
- msAgent 是诊断层，不是 Candidate 发布控制器。
- RoofLang 仿真结果只能用来缩小候选空间，最终性能必须由真实 NPU benchmark 判定。

## 7. 建议的落地优先级

| 阶段 | 交付内容 | 验收标准 |
|---|---|---|
| P0：Motor × InferRSI | MotorServiceLab、实例发现、配置快照、Profiler Adapter、Candidate Service、Golden / Benchmark | 不改生产实例即可完成一轮 baseline → candidate → judge → rollback |
| P1：接入 Ascend 搜索与诊断 | msModeling / msServiceProfiler / msAgent / AscendRoad Adapter | 能解释瓶颈、生成参数候选、测量并保存完整证据 |
| P2：接入 Agent 与 Kernel 工具链 | RedRSI Multi-Agent、CANNBot Skills、CANNBot-DSL 编译适配 | Agent 能提出算子/框架候选，所有候选进入同一 InferRSI Judge |
| P3：分布式 RSI | P/D 多实例、DP Rank、跨节点 HCCL、全局 Generation / Transaction | 任意 Rank 失败均可一致回滚，不破坏 Motor FT |
| P4：生产自优化 | Canary、SLO Goodput、租约、预算、审批、审计、自动回退 | 可在受控资源池持续优化，故障时暂停 RSI 并由 Motor 恢复服务 |

**优先选择 910C 作为第一个端到端 PoC 平台**，因为 InferRSI / RedRSI 都已有相关昇腾实验或发布证据；之后将 950PR 作为独立 qualification target，不从 950DT 的结果直接外推。若 PoC 目标是验证 CANNBot-DSL 算子链，则 950PR / 950DT 应单独建编译、精度和性能矩阵。

## 8. 商用和复用风险

| 项目 | 已核实的许可证/边界 | 产品化处理 |
|---|---|---|
| RedRSI-Serve | 项目节点记录 Apache-2.0 | 可研究集成，仍需保留 NOTICE 并审查依赖 |
| kern-rsi-demo | 项目节点记录 Apache-2.0 | 可借鉴 Demo 实验编排；依赖许可另查 |
| EngineTailor | PolyForm Noncommercial 1.0.0 | 未获书面许可前，不纳入商用产品代码 |
| xLLM Workflow | README 未提供 LICENSE | 仅研究；复用代码前确认授权 |
| InferRSI、CANNBot、CANNBot-DSL、msModeling 等 | 本次报告未对全部仓库许可证逐一完成法律核验 | 商用前逐仓检查 LICENSE、NOTICE、模型/数据和依赖许可 |

## 9. 最终建议

不要把产品做成“把所有 Agent 项目装进一个容器”。应当做成一个统一的 **Agentic Inference Optimization Control Plane**：

- Motor 负责执行和生产状态；
- InferRSI 负责实验契约、Judge、证据和晋级门禁；
- RedRSI / CANNBot 负责生成优化策略和候选代码；
- msModeling / msServiceProfiler 负责确定性配置搜索和性能测量；
- msAgent 负责 Ascend 诊断；
- CANNBot-DSL 负责 Ascend Kernel 编译与交付；
- Knowledge / Recipe 统一保存可复现经验。

**最优先的工程任务不是接入更多 Agent，而是先定义统一的 OptimizationTask、Candidate、Evidence、EngineBundle、Promotion 和 Rollback 数据契约。** 只要这几个契约稳定，后续无论接入 InferRSI、RedRSI、CANNBot、msModeling 还是其他 Agent，都不会让多个系统争夺推理进程和生产资源。

## 10. 来源

### 概念与项目图谱

- https://marschan8293.github.io/ai_infra_relationship/concept/inference/optimization/agentic-inference-optimization
- https://github.com/MarsChan8293/ai_infra_relationship/blob/main/community/InferMatrixLab/InferRSI/InferRSI.md
- https://github.com/MarsChan8293/ai_infra_relationship/blob/main/community/redai-studio/RedRSI-Serve/RedRSI-Serve.md
- https://github.com/MarsChan8293/ai_infra_relationship/blob/main/community/Ascend/MindIE-Motor/MindIE-Motor.md

### RSI / Agent / Engine Generation

- https://github.com/InferMatrixLab/InferRSI
- https://github.com/redai-studio/RedRSI-Serve
- https://github.com/qhy991/EngineTailor
- https://github.com/smth-fun/self-evolving-inference-system
- https://github.com/caoshiyi/EAT
- https://github.com/pegainfer-project/kern-rsi-demo
- https://github.com/HuangPuStar/MetaInfer
- https://github.com/uw-syfi/vibesys
- https://github.com/pegainfer-project/kern
- https://github.com/yzygitzh/rooflang

### Kernel / Accelerator Agent

- https://github.com/AMD-AGI/GEAK
- https://github.com/AMD-AGI/Hyperloom
- https://gitcode.com/cann/cannbot
- https://gitcode.com/cann/cannbot-dsl
- https://github.com/flashinfer-ai/flashinfer-bench

### Ascend Tuning / Diagnostics / Workflow

- https://github.com/Ascend/msmodeling
- https://github.com/Ascend/msserviceprofiler
- https://github.com/Ascend/msagent
- https://gitcode.com/cxs0507/AscendRoad
- https://github.com/xLLM-AI/xllm-workflow
- https://gitcode.com/Ascend/MindIE-SD
- https://github.com/Ascend/MindIE-Motor

### 关键实验与适配参考

- https://github.com/InferMatrixLab/InferRSI/pull/1212
- https://github.com/InferMatrixLab/InferRSI/pull/1338
- https://github.com/InferMatrixLab/InferRSI/pull/1356
- https://github.com/InferMatrixLab/InferRSI/issues/613
- https://github.com/redai-studio/RedRSI-Serve/tree/main/engines/releases/vllm-ascend-16xAscend910C-DS-V4.1
- https://github.com/redai-studio/RedRSI-Serve/tree/main/engines/releases/vllm-ascend-16xAscend950DT-Qwen-VL
- https://github.com/Ascend/msmodeling/blob/master/docs/zh/user_guide/msmodeling_throughput_optimizer_user_guide.md
- https://github.com/Ascend/msserviceprofiler/blob/master/docs/zh/user_guide/serviceparam_optimizer_instruct.md
- https://github.com/Ascend/MindIE-Motor/blob/master/docs/zh/user_guide/api/profiling_interface.md

---
