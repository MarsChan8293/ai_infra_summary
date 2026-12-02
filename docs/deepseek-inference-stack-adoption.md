# DeepSeek 开源推理技术栈引入可行性分析

> 2026-12-02 · V0.2 评审稿 · 7 个逻辑页，无独立附件。日期及 PR 状态为本次查询快照；未进行实机对照。

---

## 第 1 页｜决策结论

**建议启动小范围技术验证，暂不正式生产引入。** 评估对象为 DeepSeek 整体开源推理技术栈，而非单一引擎。

| 判断维度 | 当前结论 |
|---|---|
| 开源完整性 | 从模型、算子、通信、编译器到引擎已形成协同体系，但完整 KV Cache、VE/PD 分离服务、DP 负载均衡仍未完整开源 |
| 引入必要性 | vLLM-Ascend 已合入 SWA bounded replay、DSpark adaptive verification、A5 TileLang；DeepGEMM-Ascend 的 MegaMoE、MegaGate、MegaMHC 已有直接集成 PR，尚未合入 |
| 性能收益 | DeepSeek 有公开生产与离线数据，但缺少与 vLLM-Ascend 同硬件、同精度、同 SLO 的直接对照 |
| 产品覆盖 | 官方 DeepInfer 支持 950 ARM Host、SM100；950PR 4/8 卡与 910B/C 不能直接外推 |
| 工程缺口 | 重点验证 KV Pool、PD、路由、可观测性、故障恢复和离线交付 |

**决定是否引入的关键：** 扣除 vLLM-Ascend 已经具备或正在集成的技术后，DeepInfer 剩余的引擎级性能优势是否足够大，且能在目标硬件上复现。尚无足够实测证据作正式 Go / No-Go 决策。

---

## 第 2 页｜开源历程（2026 年 10 月起）

日期以 GitHub commit/merge 时间为依据；README 自述更新日期与实际仓库提交日期单列。9 月及以前组件只作为既有基础，不展开历史。

| 日期 | 开源事件 | 具体内容及证据 |
|---|---|---|
| 10-14 | DeepGEMM-Ascend 10 月公开版 | Public Release 2026/10，[418cc3c4](https://github.com/deepseek-ai/DeepGEMM-Ascend/commit/418cc3c4)；[PR #12](https://github.com/deepseek-ai/DeepGEMM-Ascend/pull/12) |
| 10-14 | TileKernels v2.1.0 | [4d5ad0f5](https://github.com/deepseek-ai/TileKernels/commit/4d5ad0f5)；[PR #38](https://github.com/deepseek-ai/TileKernels/pull/38) |
| 10-19 | DeepSeek Recipe v0.2.0 | [93b0fd22](https://github.com/deepseek-ai/deepseek-recipe/commit/93b0fd22)；原仓库 9 月已有提交，非首次建仓 |
| 10-20 | DeepInfer 首次公开提交 | [d585e6542c0571176272d703f03c4807ae901284](https://github.com/deepseek-ai/DeepInfer/commit/d585e6542c0571176272d703f03c4807ae901284)；支持 V4.1 Flash 离线推理 |
| 10-20 | 生产部署架构 Q&A | [774ce244b87cc0eb8d4b94ab9f5de2ab22049f01](https://github.com/deepseek-ai/DeepInfer/commit/774ce244b87cc0eb8d4b94ab9f5de2ab22049f01)；介绍 E/P/D、Wide-EP、KV 存储和负载均衡设计 |
| 10-21 | DeepEP 依赖修订 | [9bd9cf24](https://github.com/deepseek-ai/DeepInfer/commit/9bd9cf24)；更新 DeepEP 依赖及构建路径 |
| 11-03 | Q&A v0.2 | [a679bb86](https://github.com/deepseek-ai/DeepInfer/commit/a679bb86)；更新部署技术说明 |
| 11-26 | DeepGEMM-Ascend 11 月公开版 | [2575154f](https://github.com/deepseek-ai/DeepGEMM-Ascend/commit/2575154f)；[PR #35](https://github.com/deepseek-ai/DeepGEMM-Ascend/pull/35) |
| 11-26 | FlashMLA 昇腾优化 | 融合 norm/RoPE/attention/RoPE/cast、head128、稀疏算子优化；[PR #255](https://github.com/deepseek-ai/FlashMLA/pull/255) |
| 11-26 | DeepSelect 昇腾 FP32 TopK | [PR #37](https://github.com/deepseek-ai/DeepSelect/pull/37)，[e90f1130](https://github.com/deepseek-ai/DeepSelect/commit/e90f1130) |
| 11-27 | DeepEP-Ascend v1.1 | [PR #32](https://github.com/deepseek-ai/DeepEP-Ascend/pull/32)，[a161447b](https://github.com/deepseek-ai/DeepEP-Ascend/commit/a161447b) |
| 11-27 | TileKernels v2.2.0 | [PR #51](https://github.com/deepseek-ai/TileKernels/pull/51)，[9121bb91](https://github.com/deepseek-ai/TileKernels/commit/9121bb91) |
| 11-28 | DeepInfer README 标记性能更新 | 950DT fused attention、Mega Gate、Mega-MHC、FP8 einsum output、原生 DeepSelect、确定性推理、UDMA EPLB、hugepages、图捕获与异步优化；见 [DeepInfer README](https://github.com/deepseek-ai/DeepInfer/blob/main/README.md) |
| 12-01 | DeepInfer 生产级代码更新实际提交 | [70081482](https://github.com/deepseek-ai/DeepInfer/commit/70081482)，inference runtime、dependencies、docs。与 11-28 README 新闻日期区别对待 |
| 12-02 | NPU 初始化修复 | [68f0edbe](https://github.com/deepseek-ai/DeepInfer/commit/68f0edbe)，初始化期间禁用 NPU task queue |

**本轮开源的重点：** 10 月公开引擎与协议，11 月更新基础库，12 月 1 日更新引擎、依赖及文档，形成新一轮昇腾全栈协同优化；完整生产服务仍未随之开源。

---

## 第 3 页｜整体开源架构

![DeepSeek 开源推理技术栈：模型、协议、分布式服务、推理引擎、并列计算与缓存路径](../assets/deepseek-inference-stack-adoption/architecture.svg)

| 层级 | 已公开 | 未完整公开 / 边界 |
|---|---|---|
| 模型及协议 | V4.1 Flash、Recipe | 完整 API 服务、鉴权及运营 |
| 分布式服务 | 引擎具备多数 VE/PD 所需基础能力 | VE/P/D 编排、请求路由、DP 副本负载均衡 |
| 推理引擎 | DeepInfer 离线核心，DP/CP、EP/EPLB、DSpark、SWA、异步调度 | 完整在线服务 |
| 计算与通信 | DeepGEMM-Ascend、DeepEP-Ascend、FlashMLA、DeepSelect、TileKernels、TileLang | 具体硬件及算子适用范围 |
| KV Cache Pool | 引擎本地 KV 管理；公开生产设计 | 完整 kvcache-store、索引目录、跨机复用、传输与生命周期 |
| 存储资源 | 3FS 已开源 | 3FS 不等于完整 KV Pool；Block KV→3FS，SWA→Host DRAM，活跃 KV→HBM |

官方生产 E/P/D 分离：P EP2–8 / DP2–8，D EP64–128 / DP64–128；推荐高效部署单元 64 张 P + 64 张 D。1P1D 可部署不代表相同性能。图为逻辑分层，非源码调用图；活跃 HBM 不必经过远端缓存池。来源：[DeepInfer README](https://github.com/deepseek-ai/DeepInfer/blob/main/README.md)、[DeepInfer 部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)。

---

## 第 4 页｜基础软件组件与 vLLM-Ascend 集成证据

截至 2026-12-02。**Merged** 指已合入对应分支（不等于已随正式 Release 发布）；**Open / Draft** 指开发中；等效指实现类似功能而不是调用 DeepSeek 原库。以下 PR 的标题、状态、描述已逐项读取；尚未逐个审计完整 diff 或所有依赖锁。

| DeepSeek 基础组件 | 功能 | vLLM-Ascend 集成情况 | 具体 PR / Issue 证据 |
|---|---|---|---|
| [DeepGEMM-Ascend](https://github.com/deepseek-ai/DeepGEMM-Ascend) | GEMM、MegaMoE、MegaMHC、MegaGate | **直接集成开发中**；A5 原生库及 JIT headers；已有 CANN MegaMoE 等效路径 | [#20299](https://github.com/vllm-project/vllm-ascend/pull/20299) Open 10-30：mode 3；[#24151](https://github.com/vllm-project/vllm-ascend/pull/24151) Open 12-01：v0.1.6 + MegaMHC；[#24148](https://github.com/vllm-project/vllm-ascend/pull/24148) Draft 12-01：新版 MegaMoE/MegaGate；[#23450](https://github.com/vllm-project/vllm-ascend/pull/23450) Open：动态 EPLB；[#24290](https://github.com/vllm-project/vllm-ascend/pull/24290) Open：CANN 路径 |
| [DeepEP-Ascend](https://github.com/deepseek-ai/DeepEP-Ascend) | MoE dispatch/combine | **直接集成实验中**；HT 单机 eager TP1/DP8/EP8，默认关闭；HCCL/MC2 为既有等效通信 | [Issue #8550](https://github.com/vllm-project/vllm-ascend/issues/8550)；[#21178](https://github.com/vllm-project/vllm-ascend/pull/21178) Draft 11-06，不等于 Wide-EP 低延迟后端已具备 |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | Attention / sparse kernels | 有同名后端及原生算子；DeepSeek 11-26 新融合库直接依赖尚未证实 | [#23913](https://github.com/vllm-project/vllm-ascend/pull/23913) Draft 后端拆分；[#23594](https://github.com/vllm-project/vllm-ascend/pull/23594) Open A3 BF16 dense MLA（Bailing V3，非 V4.1 稀疏）；[#24028](https://github.com/vllm-project/vllm-ascend/pull/24028) Open 950DT CATLASS FP8 sparse 等效后端；[#23046](https://github.com/vllm-project/vllm-ascend/pull/23046) Open A5 C8 KV NZ 布局 |
| [DeepSelect](https://github.com/deepseek-ai/DeepSelect) | Indexer / TopK | 原生 DeepSelect 直接集成未查到；存在等效 Indexer/TopK 路径 | [#22328](https://github.com/vllm-project/vllm-ascend/pull/22328) Open TopK 长度优化；[#21625](https://github.com/vllm-project/vllm-ascend/pull/21625) Open Indexer K 写入融合；两者不是 DeepSelect 集成 PR |
| [TileKernels](https://github.com/deepseek-ai/TileKernels) | mHC、量化、融合算子 | 未查到直接依赖 PR；存在自研 Ascend C/Triton 等效融合 | [#23403](https://github.com/vllm-project/vllm-ascend/pull/23403) Open A2/A3 HcPostPreNorm；[#22142](https://github.com/vllm-project/vllm-ascend/pull/22142) Open mHC 边界融合；[#24163](https://github.com/vllm-project/vllm-ascend/pull/24163) Open A3 post-attention HC |
| [TileLang-Ascend](https://github.com/tile-ai/tilelang-ascend) | DSL、JIT、算子编译 | **基础设施已合入**，950PR/950DT，锁定 wheel、JIT、ACL Graph 检查；不代表 TileKernels 全库迁移 | [#23525](https://github.com/vllm-project/vllm-ascend/pull/23525) Merged 12-01；[#24281](https://github.com/vllm-project/vllm-ascend/pull/24281) Draft 文档/CI；[#23966](https://github.com/vllm-project/vllm-ascend/pull/23966) Open A3 RecoverSSM（Qwen，非 V4.1） |
| [DeepSeek Recipe](https://github.com/deepseek-ai/deepseek-recipe) | Token 编解码、API 协议 | vLLM 有协议与 tokenizer 功能；未找到 Recipe 原库直接调用证据 | [#22234](https://github.com/vllm-project/vllm-ascend/pull/22234) Draft 为部署 recipe overlay，**并非** deepseek-recipe 库集成；[V4.1 Flash 部署指南](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md) |
| KV Cache Pool | 跨实例缓存、PD 传输 | Mooncake 等生态已提供配置；具体混合 KV / offload 在演进 | [V4.1 Flash 部署指南](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md)；[#22886](https://github.com/vllm-project/vllm-ascend/pull/22886) Draft V4 Flash layerwise offload；[#20488](https://github.com/vllm-project/vllm-ascend/pull/20488) Open MooncakeHybrid 接收异常处理 |
| [3FS](https://github.com/deepseek-ai/3FS) | 分布式文件系统 | 多级缓存框架已合入；不等于 V4.1 生产 3FS KV Store 直接集成 | [#10575](https://github.com/vllm-project/vllm-ascend/pull/10575) Merged 09-08 DRAM/SSD 多级框架；3FS 生产集成及 V4.1 路径待确认 |

**结论：** DeepGEMM-Ascend 的直接集成已从概念变为明确 PR；TileLang 基础设施已进入 main；不能将 FlashMLA 同名后端、TopK 或 mHC 等效优化误判为 DeepSeek 原库已直接集成。LOC 和依赖锁统计仍待补充，不能用仓库总行数替代维护工作量。

---

## 第 5 页｜性能收益及核心技术归因（DeepInfer vs vLLM-Ascend）

扩展专题：[DeepInfer 与 SGLang、vLLM、vLLM-Ascend 的完整公开性能对比及 SVG/CSV](deepinfer-performance-comparison.md)。

### 5.1 同类核心特性对照

| 核心特性 | DeepInfer | vLLM-Ascend（证据与状态） | 增量价值判断 / 验证指标 |
|---|---|---|---|
| MegaMoE | 原厂 fused dispatch + expert compute + combine，11 月库优化 | CANN MegaMoE 等效路径；DeepGEMM 直接集成 [#20299](https://github.com/vllm-project/vllm-ascend/pull/20299) Open / [#24148](https://github.com/vllm-project/vllm-ascend/pull/24148) Draft | 已有替代；比较 EP8/64、不同 batch 的单步延迟、HBM/通信 |
| MegaGate | 950DT 融合 Gate，减少中间数据搬运 | [#24148](https://github.com/vllm-project/vllm-ascend/pull/24148) Draft，MXFP8 对称缓冲与 zero-copy routing | 原厂领先窗口存在，待 PR 合入后实测 |
| MegaMHC | 950DT 融合 mHC 边界，支持 FP8 路径 | [#24151](https://github.com/vllm-project/vllm-ascend/pull/24151) Open 直接库集成 BF16；[#23403](https://github.com/vllm-project/vllm-ascend/pull/23403) Open A2/A3 Ascend C 等效融合 | 需对比 BF16/FP8 handoff、kernel launch 与 GM 流量 |
| DeepEP / Wide-EP | D EP64–128；大规模通信优化 | [#21178](https://github.com/vllm-project/vllm-ascend/pull/21178) Draft HT eager DP8/EP8；既有 HCCL/MC2；非同规模验证 | EP64/128 下 all-to-all tail、通信计算重叠及有效吞吐 |
| 动态 EPLB | 热专家冗余、950DT UDMA expert shuffle | 原有 EPLB；[#23450](https://github.com/vllm-project/vllm-ascend/pull/23450) Open 对接 DeepGEMM 模式 | 比较热点、迁移耗时、精度及稳定性；非必然正收益 |
| 融合 Attention / FP8 einsum | 11-28 更新 fused attention、FP8 output | [#24028](https://github.com/vllm-project/vllm-ascend/pull/24028) Open CATLASS FP8 sparse；[#21259](https://github.com/vllm-project/vllm-ascend/pull/21259) Open 图内 metadata；直接融合等价性待核实 | 长上下文 kernel、TTFT、TPOT、精度、缓存精度 |
| Indexer / DeepSelect | 原生 NPU FP32 TopK | [#22328](https://github.com/vllm-project/vllm-ascend/pull/22328) Open TopK 长度优化；[#21625](https://github.com/vllm-project/vllm-ascend/pull/21625) Open Indexer K 发布融合 | 比较 indexer TopK p99、稀疏选择正确性；直接集成仍未证实 |
| SWA bounded replay | 有界后缀重放，默认保留约 140 tokens | [#20210](https://github.com/vllm-project/vllm-ascend/pull/20210) Merged 10-29 MRV2 PCP+DP；[#20266](https://github.com/vllm-project/vllm-ascend/pull/20266) Open SP；[#24205](https://github.com/vllm-project/vllm-ascend/pull/24205) Open PCP 尾部均衡 | **基础能力已具备**；比较长前缀命中时 TTFT 和尾延迟 |
| DSpark confidence / variable verification | 置信度驱动动态验证，默认最大 draft 5 | [#21137](https://github.com/vllm-project/vllm-ascend/pull/21137) Merged 11-19 MRV2 adaptive verification；[#22261](https://github.com/vllm-project/vllm-ascend/pull/22261) Open PCP 扩展；[#21937](https://github.com/vllm-project/vllm-ascend/pull/21937) Open budget 调整 | **基础能力已具备**；对比 accept length、verified tokens、图模式收益 |
| 异步调度 / device graph | CPU schedule/postprocess 与设备重叠，图捕获采样/验证 | [V4.1 Flash 部署指南](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md) 提供 async scheduling 和 FULL_DECODE_ONLY；[#21259](https://github.com/vllm-project/vllm-ascend/pull/21259) Open metadata 图捕获 | 比较设备空泡、D2H 同步、请求取消及多流竞争 |
| Batch invariant / 确定性采样 | 官方支持 batch-invariant；固定 seed、关闭动态 MTP 路径 | [#21736](https://github.com/vllm-project/vllm-ascend/pull/21736) Draft CI；[#21494](https://github.com/vllm-project/vllm-ascend/pull/21494) Open SFA batch invariant 边界修复；V4.1 全路径逐位一致待测 | 同输入跨 Batch、KV 恢复与采样输出正确性 |
| Engram | 官方 Q&A：NPU 当前不支持 CPU offload | [#23117](https://github.com/vllm-project/vllm-ascend/pull/23117) Open MemFabric Host DRAM 跨机；[#22528](https://github.com/vllm-project/vllm-ascend/pull/22528) Open，RC 分支 A5 MXFP8 本地共享 | 普通服务器容量可能是现有生态优势；查 HBM、Host DRAM、查表延迟 |
| KV / PD / 路由 | 引擎核心公开，完整生产组件未提供 | [V4.1 Flash 部署指南](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md) 有 Mooncake PD 配置；[#23034](https://github.com/vllm-project/vllm-ascend/pull/23034) Open V4.1 HiSparse selective offload | 服务级工程差异，不计作单引擎 kernel 收益 |

### 5.2 已公开的具体性能证据（不能跨硬件直接比较）

| 来源 | 测试条件 | 数据 | 解释 |
|---|---|---|---|
| DeepInfer [DeepInfer 部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md) | EP64/DP64，Open-PerfectBlend；60 seq/rank | 动态验证较 fixed-5 估算 +5.4%（72 seq/rank +6.7%） | 局部 DSpark 优化，非两引擎差值 |
| vLLM-Ascend [#21137](https://github.com/vllm-project/vllm-ascend/pull/21137) | A3 TP4/DP4+EP，PD-mix，Sonnet，C10；三轮 | Eager adaptive 275–279 tok/s，固定验证 252–254 tok/s；Graph adaptive 246–249 tok/s，固定 259–260 tok/s | Eager 有收益，Graph 在此 PR 测试中反而下降；不能只看支持状态 |
| vLLM-Ascend [#20299](https://github.com/vllm-project/vllm-ascend/pull/20299) | r148，950 8P+8D，TP1/EP8，C32，13 in/32 out | 1,077.45 output tok/s（动态 EPLB 关闭） | PR 实验，不是生产长上下文基准 |
| vLLM-Ascend [#23450](https://github.com/vllm-project/vllm-ascend/pull/23450) | 同上述短请求测试，开启动态 EPLB | 995.72 output tok/s；首次测试 pinned host allocation 异常，重启 P 后完成 | EPLB 在该场景未带来吞吐提升；需更真实的热点负载 |
| DeepInfer README | Ascend 950 P8/D64，SM100 P4/D64；单 scale-up domain | [Prefill Pareto](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/images/prefill_pareto_ascend.png) / [Decode Pareto](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/images/decode_pareto_ascend.png) | 官方离线基准，缺少同条件 vLLM-Ascend 曲线 |
| DeepInfer [DeepInfer 部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md) | 950DT-PC16 UBL128，官方闲时价格 | US$17.6 / accelerator-hour（SM100 US$47.5） | 收入折算，不是利润或引擎直接对比 |

![核心技术归因与集成状态](../assets/deepseek-inference-stack-adoption/performance-attribution.svg)

### 5.3 需要补齐的直接对比

| 指标 | vLLM-Ascend | DeepInfer | 控制变量 |
|---|---|---|---|
| Prefill throughput、P50/P99 TTFT | 待测 | 待测 | 同卡数、权重、精度、缓存命中率 |
| Decode per-card throughput、TPOT | 待测 | 待测 | 同 EP 拓扑、并发、draft 策略 |
| 64K/128K 最大并发、HBM/Host | 待测 | 待测 | 同 KV 精度及 Engram 驻留策略 |
| SLO Goodput、百万 Token 成本 | 待测 | 待测 | 同业务到达分布与服务质量 |

测试建议覆盖输入 1K/8K/32K/64K/128K/256K，输出约 1K，按容量选择并发，命中率 0/50/90%，真实 Agent 与长短请求混合。重点进行特性开关消融、profile 归因；官方离线数据不外推实际客户收益。**核心结论：** SWA、DSpark、TileLang 已具备明确集成证据，Mega 系列原生库正在追赶；需重点量化原生 Attention、Wide-EP 通信、全栈协同与调度的剩余差距。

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

> 证据边界：本次核对具体 commit 与 PR 元数据、描述及官方部署指南；尚未逐项验证完整 diff、发布包含关系及目标硬件实测。第 8–10 页已按要求移除。
