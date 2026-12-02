# DeepSeek 开源推理技术栈引入可行性分析

> 2026-12-02 · V0.1 评审稿 · 共十页逻辑章节，无单独附件。面向昇腾推理产品研发立项。Markdown 非固定纸张排版；本文结论以可公开获得的代码为边界，未进行目标设备实测。

## 第 1 页｜决策结论

**建议批准小范围技术验证；暂不批准正式生产引入。** 最终 Go / No-Go 取决于可复现的增量性能、目标硬件覆盖、生产能力补齐成本及优势持续时间。评估对象为 DeepSeek 整体开源推理技术栈，而非单一引擎。

| 决策维度 | 当前判断 | 决策权重（建议） |
|---|---|---:|
| 实际性能收益 | 官方已有生产与离线基准；同条件对照缺失 | 30% |
| 技术优势及持续性 | 全栈协同有潜力，需扣除现有组件收益 | 15% |
| 硬件及模型覆盖 | 950 ARM、SM100 官方范围；其他待验证 | 15% |
| 工程及研发成本 | 完整服务存在缺口 | 15% |
| 自主维护及生态 | 多仓版本、核心人才、上游依赖待核实 | 10% |
| 商业价值及 ROI | 缺少客户负载、卡数与 TCO 数据 | 15% |

建议首期验证 40–75 人天（编译、性能复现、源码分析三项，非日历工期）；不预先承诺正式引入。建议以 SLO 下单卡 Goodput 提升 30% 为初始商业评估门槛，而非行业标准。硬件不可稳定运行、正确性不通过、依赖无法合法交付、核心缺口无法在预算内补齐任一项均构成 No-Go。评分待验证，不填虚构分数。

---

## 第 2 页｜开源历程与本次新增

| 阶段 | 技术资产 | 评估意义 |
|---|---|---|
| 2025 年基础设施开源 | DeepGEMM、DeepEP、FlashMLA、3FS | 计算、通信、Attention、存储 |
| 后续昇腾生态适配 | TileLang、昇腾计算/通信及融合算子 | 新一代 NPU 全栈优化；各项目首次发布时间待逐仓锁定 |
| DeepInfer 与 Recipe 开源 | 生产引擎的离线可用核心、协议转换 | 从基础组件扩展至模型运行时与协议层 |
| 2026-11-28 官方 README 公告 | 950DT fused attention、Mega Gate、Mega-MHC、FP8 einsum output、原生 DeepSelect、确定性推理；UDMA EPLB、hugepages；图捕获采样验证与调度优化 | 重点审计 NPU 执行路径及可复现性 |

此前讨论以 12 月 1 日为传播/关注时间，本次以官方 README 标记的 **11 月 28 日** 为更新日期；不将所有历史组件算成本次首次开源。DeepInfer 官方说明原本主要构建于 vLLM，并受 SGLang、TensorRT-LLM 启发；后续模型推理代码计划继续公开（上游声明，不是交付保证）。

来源：[DeepInfer README](https://github.com/deepseek-ai/DeepInfer/blob/main/README.md)、[部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)、[DeepSeek GitHub](https://github.com/deepseek-ai)。

---

## 第 3 页｜整体开源架构

![DeepSeek 开源推理技术栈，缓存管理位于引擎与存储之间](../assets/deepseek-inference-stack-adoption/architecture.svg)

| 层级 | 开源与生产边界 |
|---|---|
| 模型与协议 | V4.1 Flash 权重、Recipe 编解码；完整入口服务不随引擎发布 |
| 分布式服务 | VE/P/D 编排、DP 副本负载均衡完整服务未提供；引擎所需多数基础功能已实现 |
| 推理引擎 | DeepInfer 离线推理、DP/CP、EP/EPLB、DSpark、SWA replay、异步调度、结构化输出 |
| 基础计算 | DeepGEMM、DeepEP、FlashMLA、DeepSelect、TileKernels、TileLang 及相应昇腾路径 |
| KV Cache Pool | 完整生产缓存管理系统未公开，需实现数据、元数据、生命周期与传输 |
| 存储 | 3FS 已开源，不等于完整 KV Pool；生产 Block KV→3FS，SWA→本地 Host DRAM，活跃 KV→HBM |

官方生产系统采用 E/P/D 分离，P 使用 EP2–8 / DP2–8，D 使用 EP64–128 / DP64–128；推荐高效部署单元为 64 张 P + 64 张 D，1P+1D 可部署但不代表性能等价。生产架构不等同公开代码的可部署形态。

来源：[部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)。

---

## 第 4 页｜基础软件组件与 vLLM-Ascend 集成情况

状态：直接集成须有依赖、调用链及已合入版本证据；部分集成须明确覆盖的算子；等效实现不等于复用原库；待核实不等于不存在。以下 vLLM-Ascend 细项为历史讨论的**初步判断**，本次只读取其官方 README，未完成调用链和 PR 审计，不应作为正式支持声明。

| 组件 / 仓库 | 技术定位 | 开源状态 | 昇腾相关 LOC | vLLM-Ascend 集成情况（初判） |
|---|---|---|---:|---|
| [DeepInfer](https://github.com/deepseek-ai/DeepInfer) | 引擎、调度、执行 | 已开源离线核心 | 待统计 | 独立引擎；技术同源不等于直接集成 |
| [DeepSeek Recipe](https://github.com/deepseek-ai/deepseek-recipe) | Rust 协议、Tokenizer、流式解析 | 已开源 | 待统计 | 有等效协议能力；Recipe 直接调用待核实 |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) / Ascend 路径 | GEMM、Grouped GEMM、MegaMoE | 官方引擎列为依赖 | 待统计 | CANN GEMM/GMM/MegaMoE 等效路径；原库直接集成待核实 |
| [DeepEP](https://github.com/deepseek-ai/DeepEP) / Ascend 路径 | EP Dispatch/Combine | 同上 | 待统计 | HCCL/MC2/Fused MC2 等效路径；直接集成待核实 |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | 稀疏 Attention | 同上 | 待统计 | 有同类融合 Attention 能力；直接集成待核实 |
| [DeepSelect](https://github.com/deepseek-ai/DeepSelect) | TopK、Indexer | 同上 | 待统计 | 同类 Indexer/TopK；原生 DeepSelect NPU 路径待核实 |
| [TileKernels](https://github.com/deepseek-ai/TileKernels) | 融合计算、量化 | 同上 | 待统计 | 自定义融合算子等效；原库复用待核实 |
| TileLang / Ascend 后端 | 算子 DSL、编译器 | 引擎公开 TileLang kernels | 待统计 | 有接入机制的历史线索；实际后端、调用和版本待核实 |
| KV Cache Pool | 跨实例缓存管理 | 完整系统未公开 | — | Mooncake 等生态方案；具体模型及硬件 ABI 待验 |
| [3FS](https://github.com/deepseek-ai/3FS) | 分布式文件系统 | 已开源 | 待统计 | 二级存储集成历史线索；合入状态待核实 |

**审计任务：** 固定双方 release/commit，检查 build.sh、依赖锁、submodule、import、算子注册、profile 调用链；记录 PR 状态（RFC/Draft/Merged/Released）、硬件、精度和 E2E 证据。LOC 统计排除生成文件、测试与 NVIDIA 专属路径，区分共用、昇腾专属、第三方依赖及需内部维护代码；不得用总行数代替研发难度。

来源：[DeepInfer README](https://github.com/deepseek-ai/DeepInfer/blob/main/README.md)、[vLLM-Ascend 仓库](https://github.com/vllm-project/vllm-ascend)、[官方文档](https://docs.vllm.ai/projects/ascend/en/latest/)、[上游集成 PR 检索入口](https://github.com/vllm-project/vllm-ascend/pulls)。独立 Ascend 仓库的归属和实际版本需在依赖锁中确认。

---

## 第 5 页｜性能收益及核心技术归因

| 官方披露 | 数据及边界 |
|---|---|
| 950DT-PC16 UBL128 单加速器小时收入 | US$17.6，按官方闲时售价折算；不是利润或客户可直接实现的收入 |
| SM100 单加速器小时收入 | US$47.5；不同硬件、非同条件引擎对比 |
| 离线基准 | 950：P8/D64；SM100：P4/D64；各配置在单 scale-up domain |
| 动态 DSpark 验证 | Open-PerfectBlend、EP64/DP64，约 60 seq/rank 时估算吞吐 +5.4%（不是全栈收益） |
| 生产负载均衡 | 官方称达到理想均衡离线基准约 80% |
| 公开算子与内部版本 | 官方称端到端最多约 5% 差异；不能外推至完整开源服务复现率 |

[官方 Prefill Pareto](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/images/prefill_pareto_ascend.png) · [官方 Decode Pareto](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/images/decode_pareto_ascend.png) · [Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)。此前对话的 98K 输入、277ms P50 TTFT、138 tokens/s 等线上数字本次未在已读原文中逐项核实，暂不作为决策数据。

![性能收益归因](../assets/deepseek-inference-stack-adoption/performance-attribution.svg)

| 对比指标 | vLLM-Ascend | DeepInfer |
|---|---|---|
| Prefill/Decode 单卡吞吐 | 待实测 | 待实测 |
| 单流速度、P50/P99 TTFT/TPOT | 待实测 | 待实测 |
| 64K/128K 最大并发、HBM/Host 占用 | 待实测 | 待实测 |
| SLO 下单卡 Goodput、每百万 Token TCO | 待实测 | 待实测 |

同权重、量化、KV 精度、硬件拓扑及卡数；1K/8K/32K/64K/128K/256K 输入，输出约 1K，并发 1–512 按容量选取；缓存命中 0/50/90%，真实 Agent 多轮、突发及长短混合负载。分别测试 DSpark、Wide-EP、MegaMoE、EPLB、SWA replay、异步调度及计算通信重叠；区分可开关特性与无法单独消融的架构差异。

---

## 第 6 页｜模型与硬件适配

| 平台 | 官方支持/验证边界 | 待验证项 |
|---|---|---|
| 950DT 超节点 | 官方 11-28 优化对象，生产披露 | 同环境复现与离线交付 |
| 950PR 4/8 卡 | 950 系列不等于该产品组合已验证 | 算子、量化、HBM、跨板通信、Engram |
| 910C / 910B | 未列入 README 官方支持 | CANN、ISA、精度、Host、通信、移植代价 |
| NVIDIA SM100 | 官方支持 | 作为跨平台参照，非首期重点 |
| H20/H800 SM90、RTX PRO 5000/6000 SM120 | 未列入 README 支持 | 不外推 |

官方要求 Linux、GCC ≥13、Python 3.12、Ascend CANN 9.3、aarch64 Host；模型列出 V4.1 Flash，默认 checkpoint V4.1-Flash-1017。官方 Q&A 称 NPU 目前不支持 Engram CPU offload，需将 Engram 数据留在 NPU 内存。这对普通 4/8 卡服务器容量尤其关键。

验收按 MHE（模型 × 硬件 × 引擎）展开，并固定权重/精度/KV ABI/并行/拓扑/驱动固件。记录是否能跑、是否精度合格、是否达到 SLO、是否可交付四级状态；评估下一代模型 Day 0 适配责任。来源：[README](https://github.com/deepseek-ai/DeepInfer/blob/main/README.md)、[Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)。

---

## 第 7 页｜生产功能缺口与 KV Cache

| 功能 | 开源状态/现有生态 | 首期优先级与补齐方案 |
|---|---|---|
| API / Token 协议 | Recipe 公开，完整在线服务未提供 | P0：服务适配、流式、取消、鉴权及错误码 |
| VE/P/D 与路由 | 引擎基础功能多已实现，完整服务缺 | P0：对接现有分布式运行时，验证 P→D 传输和状态机 |
| DP 副本负载均衡 | 生产实现未完整公开 | P0：请求数、KV 长度、非缓存 token/时间预算 |
| KV Cache Pool | 完整系统未公开 | P0：按业务先验证前缀恢复、跨实例共享、传输；候选 Mooncake/MemCache |
| 3FS 持久化 | 文件系统公开，KV Store glue 缺 | P1：按真实命中与 TTL 决定，不默认首期建设 |
| 监控、高可用、弹性 | 生产设计有描述，开源覆盖待审计 | P0：现有运行时适配、超时、故障注入、回滚 |
| 精度及安全 | 引擎支持确定性模式及结构化输出 | P0：相同计算路径逐位一致；跨实现设容差；租户隔离及离线授权 |

![KV 存储和 PD 数据路径](../assets/deepseek-inference-stack-adoption/kv-cache.svg)

官方生产：Main KV + Indexer K 在专用 3FS；SWA 在本机 Host DRAM，跨机通过目录和 400G VLAN 拉回；活跃 Block/State KV 在 HBM。Decode 不做活跃 KV offload，生成 KV 仍写盘用于复用。官方示例建议存储节点 20×30.73 TB SSD，≥40 GB/s 读和 ≥5 GB/s 写，逻辑容量约 14.4 TB/卡；Agent/Chatbot TTL 分别约 3/7 天，不能照搬到小规模客户。3FS GC 与 KV 元数据/命中逻辑不是同一层。

适配需定义 Block Size、量化格式、SWA replay、版本 Hash、租户、淘汰、恢复、P→D 传输和异步流水；跨引擎或跨芯片不能默认 KV 直接共享。910C x86 Linux 5.10 灵衢既有 MemCache 地址窗口问题须单独验证（详见 [既有现场报告](ascend-kernel510-hccs-dram-address-mismatch-kv-offload-comparison.md)）；[运行时对比](mindie-motor-vs-llm-d-architecture-comparison-2026-11-27.md)；[客户端 KV 设计](client-owned-kv-cache-design.md)。

---

## 第 8 页｜研发投入及自主维护能力

初步规划估算：复用已有交付平台和分布式运行时，优先一个模型与官方支持 NPU，未源码级拆解；不包括 910B/C 算子移植、新模型开发、年度持续维护及采购。

| 工作包 | 人天 |
|---|---:|
| 编译环境适配 | 10–20 |
| 性能复现与对标 | 15–30 |
| 源码架构与依赖分析 | 15–25 |
| API Server | 10–20 |
| 分布式运行时 | 20–40 |
| PD 分离 | 30–60 |
| KV Pool | 40–80 |
| 可观测性 | 10–20 |
| 故障恢复与高可用 | 20–40 |
| 精度、性能及稳定性 | 20–40 |
| 商用部署交付 | 15–30 |
| **合计** | **205–405** |

![研发投入估算，人天区间中值](../assets/deepseek-inference-stack-adoption/engineering-effort.svg)

数据：[CSV](../assets/deepseek-inference-stack-adoption/effort-data.csv)。首期 40–75 人天是前三项之和，已包含在合计内。团队技能结构：算子/编译器、通信、引擎、分布式/KV、模型适配、测试交付。需按模块明确内部 Owner、上游维护边界、故障升级通道与年度维护预算；人天不等于工期。

---

## 第 9 页｜技术演进、依赖与风险

| 风险 | 决策前必须获取的证据 |
|---|---|
| 上游技术收敛 | vLLM-Ascend 直接/等效实现的 PR、Release、实际性能；预估交付时的剩余收益 |
| 模型演进 | DeepSeek 后续模型适配计划、内部 Day 0 支撑与成本 |
| 软件版本绑定 | CANN、驱动固件、GCC、PyTorch/torch-npu、TileLang、算子依赖和补丁的 SBOM |
| 独立维护 | 干净离线环境从公开代码构建；Profile、通信排障、故障恢复和回归测试 |
| License | DeepInfer Apache-2.0；逐依赖检查许可、模型条款、再分发、专利与客户交付 |
| 正确性 | Logits/KV 同路径确定性；不同实现容差、长上下文、投机回滚、批次不变性 |
| 生产稳定性 | 持续压测、内存泄漏、慢卡、网络抖动、节点故障、请求恢复与回滚 |

机会成本：比较同一研发预算投入现有 vLLM-Ascend 优化能够取得的收益；如果正式交付时的性能差距不足以回收投入，则 No-Go。不能假设未来一定收敛；分别测算差距扩大、维持、缩小三种情景。上游公开代码可复现率、关键功能覆盖率与自主维护覆盖率均应给出分母与验收方法，当前不填主观百分比。

---

## 第 10 页｜商业价值、实施与最终决策

同等模型、精度及 SLO 的 Goodput 提升 r 时，理论算力需求减少 r/(1+r)。这是固定业务规模、线性可缩容的上限估算，未计入冗余与离散资源配置。

| Goodput 提升 | 理论算力节省 |
|---:|---:|
| 10% | 9.1% |
| 20% | 16.7% |
| 30% | 23.1% |
| 50% | 33.3% |
| 100% | 50.0% |

![吞吐提升与理论算力节省](../assets/deepseek-inference-stack-adoption/roi.svg)

[可复算数据](../assets/deepseek-inference-stack-adoption/roi-data.csv)。年度净收益 = 可减少的算力年度 TCO − 新增存储、网络、运维与维护成本；回收期 = 一次性研发投入 / 年度净收益（净收益为正时）。需取得客户负载与规模、单位卡 TCO、预计销售价值、长期维护成本；没有这些数据不写回收期。

| 决策阶段 | 验收与材料 |
|---|---|
| G1 可复现 | 锁版本、离线构建、正确性、官方 Pareto 复现 |
| G2 性能价值 | 同条件对照、真实 Agent Goodput、归因、目标硬件矩阵 |
| G3 工程可行性 | PD/KV/运行时 PoC、源码 LOC 与模块 WBS、人天及团队 Owner |
| G4 商业评审 | ROI 敏感性、供应链与 License、客户场景、SLO/HA 验收 |
| 最终决策 | 通过硬门槛且增量收益覆盖成本则 Go，否则 No-Go；证据不足保持预研状态 |

**待补材料（均嵌入对应页，不另设附件）：** 开源仓库/依赖和 11-28 diff（2–4页）；vLLM-Ascend PR/调用链（4页）；实测与消融（5页）；950PR/950DT/910C/910B 适配（6页）；生产缺口与 KV/PD PoC（7页）；源码 WBS（8页）；上游 Roadmap、SBOM、License（9页）；客户 TCO、敏感性及最终决策（10页）。

**证据边界：** 本稿重新读取 DeepInfer README、部署 Q&A 和 vLLM-Ascend README；未进行逐仓库代码统计、全部 PR 审计、实机测试或客户成本调研。官方原文为当前 main 快照，正式评审需固定 commit。本文为公开技术研究与通用规划估算，不披露内部客户/硬件资产数量。
