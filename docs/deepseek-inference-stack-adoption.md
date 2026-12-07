# DeepSeek 开源推理技术栈引入可行性分析

> 2026-12-07 · V0.4 评审稿（PR 状态复核） · 8 个逻辑页，无独立附件。日期及 PR 状态为本次查询快照；未进行实机对照。

---

## 第 1 页｜决策结论

**建议启动小范围技术验证，暂不正式生产引入。** 评估对象为 DeepSeek 整体开源推理技术栈，而非单一引擎。

| 判断维度 | 当前结论 |
|---|---|
| 开源完整性 | 从模型、算子、通信、编译器到引擎已形成协同体系，但完整 KV Cache、VE/PD 分离服务、DP 负载均衡仍未完整开源 |
| 引入必要性 | vLLM-Ascend 已合入 SWA bounded replay、DSpark adaptive verification、A5 TileLang 基础设施及算子贡献/CI 规范；DeepGEMM-Ascend 的 MegaMoE、MegaGate、MegaMHC 直接集成 PR 尚未合入；DeepEP 实验 PR 已关闭未合入 |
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

截至 2026-12-07（UTC+8）。**Merged** 指已合入对应分支（不等于已随正式 Release 发布）；**Open / Draft** 指开发中；等效指实现类似功能而不是调用 DeepSeek 原库。本次以 GitHub PR 的 merged、state、draft、base、merged_at 字段为准；Closed 且 merged=false 不算合入，Open 即使出现 merge_commit_sha 也不算合入。新增列给出当前状态和工程影响；未逐项审计完整 diff、Release 包含关系或所有依赖锁。

| DeepSeek 基础组件 | 功能 | vLLM-Ascend 集成情况 | 具体 PR / Issue 证据 | 最新合入状态与工程分析（12-07） |
|---|---|---|---|---|
| [DeepGEMM-Ascend](https://github.com/deepseek-ai/DeepGEMM-Ascend) | GEMM、MegaMoE、MegaMHC、MegaGate | **直接集成开发中**；A5 原生库及 JIT headers；已有 CANN MegaMoE 等效路径 | [#20299](https://github.com/vllm-project/vllm-ascend/pull/20299) Open 10-30：mode 3；[#24151](https://github.com/vllm-project/vllm-ascend/pull/24151) Open 12-01：v0.1.6 + MegaMHC；[#24148](https://github.com/vllm-project/vllm-ascend/pull/24148) Draft 12-01：新版 MegaMoE/MegaGate；[#23450](https://github.com/vllm-project/vllm-ascend/pull/23450) Open：动态 EPLB；[#24290](https://github.com/vllm-project/vllm-ascend/pull/24290) Open：CANN 路径 | **0/5 合入；4 Open + 1 Draft。** #24151 Open：A5 v0.1.6 封装及 BF16 MegaMHC；#24148 Draft：明确替代 #20299 的 MegaMoE 变更（后者仍 Open），依赖 #24151 基础设施；#23450 Open：叠加 #20299 的动态 EPLB，需关注后续重基；#24290 Open：A2/A3 CANN decode-only 等效路径，非原库。不能计作已交付，950PR/950DT 仍须分别验证。 |
| [DeepEP-Ascend](https://github.com/deepseek-ai/DeepEP-Ascend) | MoE dispatch/combine | **实验 PR 已关闭，直接集成未证实**；HT 单机 eager TP1/DP8/EP8，默认关闭；HCCL/MC2 为既有等效通信 | [Issue #8550](https://github.com/vllm-project/vllm-ascend/issues/8550)；[#21178](https://github.com/vllm-project/vllm-ascend/pull/21178) Closed（未合入）11-23，不等于 Wide-EP 低延迟后端已具备 | **0/1 合入；Closed（未合入）。** #21178 于 11-23 关闭，评论指出存在合并冲突（[讨论](https://github.com/vllm-project/vllm-ascend/pull/21178#issuecomment-6813651664)）；未证实关闭的最终原因或替代 PR，Issue #8550 仍 Open。原报告 Draft 状态需纠正；HT 单机实验不代表 Wide-EP/LL 生产通信。 |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | Attention / sparse kernels | 有同名后端及原生算子；DeepSeek 11-26 新融合库直接依赖尚未证实 | [#23913](https://github.com/vllm-project/vllm-ascend/pull/23913) Draft 后端拆分；[#23594](https://github.com/vllm-project/vllm-ascend/pull/23594) Open A3 BF16 dense MLA（Bailing V3，非 V4.1 稀疏）；[#24028](https://github.com/vllm-project/vllm-ascend/pull/24028) Open 950DT CATLASS FP8 sparse 等效后端；[#23046](https://github.com/vllm-project/vllm-ascend/pull/23046) Open A5 C8 KV NZ 布局 | **0/4 合入；3 Open + 1 Draft。** #23913 Draft（依赖 #21903，后端拆分）；#23594 Open（A3 BF16 dense）；#24028 Open（950DT CATLASS FP8 sparse，opt-in）；#23046 Open（950DT C8 KV NZ 布局）。均不构成 11-26 DeepSeek 原库直接集成证据。 |
| [DeepSelect](https://github.com/deepseek-ai/DeepSelect) | Indexer / TopK | 原生 DeepSelect 直接集成未查到；存在等效 Indexer/TopK 路径 | [#22328](https://github.com/vllm-project/vllm-ascend/pull/22328) Open TopK 长度优化；[#21625](https://github.com/vllm-project/vllm-ascend/pull/21625) Open Indexer K 写入融合；两者不是 DeepSelect 集成 PR | **0/2 合入；均 Open。** #22328 跳过未使用的 TopK 长度统计，#21625 融合 Indexer K cache 写入与 C2 RMSNorm；属于既有路径优化，不能替代原生 DeepSelect 引入证据。 |
| [TileKernels](https://github.com/deepseek-ai/TileKernels) | mHC、量化、融合算子 | 未查到直接依赖 PR；存在自研 Ascend C/Triton 等效融合 | [#23403](https://github.com/vllm-project/vllm-ascend/pull/23403) Open A2/A3 HcPostPreNorm；[#22142](https://github.com/vllm-project/vllm-ascend/pull/22142) Open mHC 边界融合；[#24163](https://github.com/vllm-project/vllm-ascend/pull/24163) Open A3 post-attention HC | **0/3 合入；均 Open。** #23403、#22142、#24163 为 mHC 边界/系数/Attention 后融合方向；存在重叠优化范围，不应累加收益，也不等同 TileKernels 原库依赖。 |
| [TileLang-Ascend](https://github.com/tile-ai/tilelang-ascend) | DSL、JIT、算子编译 | **基础设施已合入**，950PR/950DT，锁定 wheel、JIT、ACL Graph 检查；不代表 TileKernels 全库迁移 | [#23525](https://github.com/vllm-project/vllm-ascend/pull/23525) Merged 12-01；[#24281](https://github.com/vllm-project/vllm-ascend/pull/24281) Merged 12-07 文档/CI；[#23966](https://github.com/vllm-project/vllm-ascend/pull/23966) Open A3 RecoverSSM（Qwen，非 V4.1） | **2/3 合入 main；1 Open。** #23525 已于 12-01 合入（[72becd91](https://github.com/vllm-project/vllm-ascend/commit/72becd91f1d93b2132eb79ea71da96222259fe6a)）；#24281 于 12-07 14:22（UTC+8）合入（[b75e1fb6](https://github.com/vllm-project/vllm-ascend/commit/b75e1fb686d8e06270a39a0b73e9eb50cbedc719)），补齐 JIT/ACL Graph 验证、算子贡献和 CI 审查规范；#23966 Open（A3 Qwen RecoverSSM，非 V4.1）。基础设施成熟度提升，不代表具体算子已迁移。 |
| [DeepSeek Recipe](https://github.com/deepseek-ai/deepseek-recipe) | Token 编解码、API 协议 | vLLM 有协议与 tokenizer 功能；未找到 Recipe 原库直接调用证据 | [#22234](https://github.com/vllm-project/vllm-ascend/pull/22234) Draft 为部署 recipe overlay，**并非** deepseek-recipe 库集成；[V4.1 Flash 部署指南](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md) | **0/1 合入；Draft。** #22234 仍为 V4.1 部署 YAML overlay，非原库协议/tokenizer 集成；部署指南已存在，两者不能混淆。 |
| KV Cache Pool | 跨实例缓存、PD 传输 | Mooncake 等生态已提供配置；具体混合 KV / offload 在演进 | [V4.1 Flash 部署指南](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md)；[#22886](https://github.com/vllm-project/vllm-ascend/pull/22886) Draft V4 Flash layerwise offload；[#20488](https://github.com/vllm-project/vllm-ascend/pull/20488) Open MooncakeHybrid 接收异常处理 | **0/2 合入；1 Open + 1 Draft。** #22886 Draft：V4 Flash layerwise offload；#20488 Open：MooncakeHybrid 请求级接收失败报告。已有 PD 配置不意味着这些新增能力已上线，须验证混合 KV 与失败回退。 |
| [3FS](https://github.com/deepseek-ai/3FS) | 分布式文件系统 | 多级缓存框架已合入；不等于 V4.1 生产 3FS KV Store 直接集成 | [#10575](https://github.com/vllm-project/vllm-ascend/pull/10575) Merged 09-08 DRAM/SSD 多级框架；3FS 生产集成及 V4.1 路径待确认 | **1/1 已合入 main（存量）。** #10575 于 09-08 合入（[9ccc290b](https://github.com/vllm-project/vllm-ascend/commit/9ccc290b7f4f0c0680f87cdcf1f2f65b9d902575)）；是多级 KV offload 框架，仍无 V4.1 生产 3FS KV Store 直接集成证据。 |

**本次复核统计：** 第 4 页共 22 个不同 PR（不含 Issue/指南），原标 Open/Draft 的 20 个中，1 个新合入（#24281）、1 个已关闭未合入（#21178，关闭日期早于原报告）、14 个非 Draft Open、4 个 Draft Open；新增合入率为 5%。存量已合入 #23525、#10575，当前合计 3/22 已合入 main。各行分母仅统计表中引用 PR，不代表全仓功能完成率。

**结论：** DeepGEMM-Ascend 的直接集成已从概念变为明确 PR，但仍未合入；DeepEP 直接集成的原实验 PR 已关闭，替代实现尚未证实；TileLang 基础设施及贡献/验证规范均已进入 main；不能将 FlashMLA 同名后端、TopK 或 mHC 等效优化误判为 DeepSeek 原库已直接集成。LOC 和依赖锁统计仍待补充，不能用仓库总行数替代维护工作量。

---

## 第 5 页｜性能收益及核心技术归因（DeepInfer vs vLLM-Ascend）

扩展专题：[DeepInfer 与 SGLang、vLLM、vLLM-Ascend 的完整公开性能对比及 SVG/CSV](deepinfer-performance-comparison.md)。

### 5.1 同类核心特性对照

| 核心特性 | DeepInfer | vLLM-Ascend（证据与状态） | 增量价值判断 / 验证指标 |
|---|---|---|---|
| MegaMoE | 原厂 fused dispatch + expert compute + combine，11 月库优化 | CANN MegaMoE 等效路径；DeepGEMM 直接集成 [#20299](https://github.com/vllm-project/vllm-ascend/pull/20299) Open / [#24148](https://github.com/vllm-project/vllm-ascend/pull/24148) Draft | 已有替代；比较 EP8/64、不同 batch 的单步延迟、HBM/通信 |
| MegaGate | 950DT 融合 Gate，减少中间数据搬运 | [#24148](https://github.com/vllm-project/vllm-ascend/pull/24148) Draft，MXFP8 对称缓冲与 zero-copy routing | 原厂领先窗口可能存在，待 PR 合入后实测（#24148 明确替代 #20299 的 MegaMoE 变更） |
| MegaMHC | 950DT 融合 mHC 边界，支持 FP8 路径 | [#24151](https://github.com/vllm-project/vllm-ascend/pull/24151) Open 直接库集成 BF16；[#23403](https://github.com/vllm-project/vllm-ascend/pull/23403) Open A2/A3 Ascend C 等效融合 | 需对比 BF16/FP8 handoff、kernel launch 与 GM 流量 |
| DeepEP / Wide-EP | D EP64–128；大规模通信优化 | [#21178](https://github.com/vllm-project/vllm-ascend/pull/21178) Closed（11-23，未合入）HT eager DP8/EP8；既有 HCCL/MC2；未证实替代 PR，非同规模验证 | EP64/128 下 all-to-all tail、通信计算重叠及有效吞吐 |
| 动态 EPLB | 热专家冗余、950DT UDMA expert shuffle | 原有 EPLB；[#23450](https://github.com/vllm-project/vllm-ascend/pull/23450) Open 对接 DeepGEMM 模式 | 比较热点、迁移耗时、精度及稳定性；非必然正收益 |
| 融合 Attention / FP8 einsum | 11-28 更新 fused attention、FP8 output | [#24028](https://github.com/vllm-project/vllm-ascend/pull/24028) Open CATLASS FP8 sparse；[#21259](https://github.com/vllm-project/vllm-ascend/pull/21259) Open 图内 metadata；直接融合等价性待核实 | 长上下文 kernel、TTFT、TPOT、精度、缓存精度 |
| Indexer / DeepSelect | 原生 NPU FP32 TopK | [#22328](https://github.com/vllm-project/vllm-ascend/pull/22328) Open TopK 长度优化；[#21625](https://github.com/vllm-project/vllm-ascend/pull/21625) Open Indexer K 发布融合 | 比较 indexer TopK p99、稀疏选择正确性；直接集成仍未证实 |
| SWA bounded replay | 有界后缀重放，默认保留约 140 tokens | [#20210](https://github.com/vllm-project/vllm-ascend/pull/20210) Merged 10-29 MRV2 PCP+DP；[#20266](https://github.com/vllm-project/vllm-ascend/pull/20266) Open SP；[#24205](https://github.com/vllm-project/vllm-ascend/pull/24205) Draft PCP 尾部均衡 | **基础能力已具备**；比较长前缀命中时 TTFT 和尾延迟 |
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

> 证据边界：本次核对具体 commit 与 PR 元数据、描述及官方部署指南；尚未逐项验证完整 diff、发布包含关系及目标硬件实测。原 V0.1 的第 8–10 页（引入研发投入、风险与商业价值）已移除；V0.3 新增自研芯片战略启示，不恢复原章节。

---

## 第 8 页｜DeepSeek 开源技术栈对自研推理芯片的启示

**核心判断：推理芯片的竞争正在从峰值算力竞争走向模型、芯片、编译器、算子、通信与运行时的全栈协同竞争。上层接口通用化，底层执行路径专用化。** 以下为面向数据中心推理芯片的架构与研发建议，不是 DeepSeek 官方芯片规划，也不意味着所有推理框架必然硬件专有化。

### 8.1 六项战略启示

| 技术趋势 | DeepSeek 实践 | 自研芯片设计建议 |
|---|---|---|
| 推理框架特化 | DeepInfer 针对模型、硬件及负载优化 | 保留 vLLM/SGLang 生态接口，掌握模型与硬件特化执行路径；不能只以跑通通用引擎为目标 |
| 算子开发 DSL 化 | TileLang、TileKernels、DeepGEMM、FlashMLA | 优先建设 TileLang 后端与高性能算子库，对齐主流算子 API；保留低层手写极限优化能力 |
| 计算通信大融合 | MegaMoE、MegaGate、MegaMHC、DeepEP | 芯片支持矩阵、向量、DMA、通信协同流水，细粒度同步与设备侧通信；通信库作为一级研发项目 |
| 数据移动中心化 | FP4/FP8 KV、稀疏 Attention、Indexer、Engram、YOCO、SWA | 平衡 HBM、片上 SRAM、Host DRAM、互联带宽与矩阵/向量算力；优化随机访存、远端寻址和低精度布局 |
| 动态编译与运行时 | JIT、Device Graph、异步调度、DSpark | 动态 Shape、图捕获及参数更新、设备侧控制、可变长度验证、状态回滚和低开销执行 |
| 自动化模型适配 | 由模型结构驱动算子、并行与执行优化 | 建设 Agent 驱动的 Day 0 适配、算子生成、AutoTune、MHE 配置发布及正确性回归体系（研发建议，非 DeepInfer 已具备的自进化能力） |

![自研推理芯片的软件分层与算子开发体系](../assets/deepseek-inference-stack-adoption/chip-software-stack.svg)

### 8.2 芯片与编译器协同设计

TileLang 建议作为高性能算子主要开发入口之一，而非唯一入口。流片前启动后端研发，利用模拟器和典型算子验证 ISA 的可编程性、资源约束和性能。

| 编译器与 Runtime 能力 | 芯片设计对应要求 |
|---|---|
| Target / ISA / Intrinsic | 矩阵、向量、量化、搬运、同步与通信指令；支持特殊指令的显式表达 |
| Memory Scope / Layout / Tiling | Register、SRAM、HBM、远端内存的布局、资源容量、bank 冲突及核间映射 |
| Pipeline / Synchronization | 异步 DMA、Double Buffer、Multi-stage Pipeline、细粒度 Event/Barrier、计算与通信重叠 |
| JIT / AutoTune / AutoFusion | 动态 Shape、硬件特化、Tiling 搜索、跨算子融合和可控 fallback |
| Device Graph / Dynamic Execution | 图捕获、参数更新、设备侧控制、可变长度投机验证、状态提交/回滚 |
| 通信库 | AllReduce/AllGather/ReduceScatter/AllToAll；MoE Dispatch/Combine、KV Transfer、专家迁移；设备侧异步通信、对称内存、远端读写、完成通知及拓扑感知 |

![MegaMoE 计算通信融合与数据移动](../assets/deepseek-inference-stack-adoption/chip-fusion.svg)

硬件设计不能将矩阵、向量、通信三个子系统仅通过 Host 串行串联。片上流水与融合可减少不必要的 HBM 中间读写、kernel launch 和全局同步，但不意味着完全消除 HBM 缓冲。

| 模型技术 | 主要硬件压力 | 优先优化方向 |
|---|---|---|
| MoE / Wide-EP | 权重带宽、All-to-All、负载不均 | 低延迟互联、设备侧 dispatch/combine、分层拓扑与计算重叠 |
| MLA / 稀疏 Attention / Indexer | 非连续 KV 读取、打分及 TopK | Gather、灵活布局、矩阵与向量协同 |
| Engram | 随机查表、容量及延迟 | Host DRAM 扩展、远端细粒度读取、异步预取 |
| YOCO / SWA | 跨层 KV 复用、环形缓存 | 状态管理、低开销小块访存与恢复 |
| DSpark | 多 Token 动态验证 | 可变长度执行、设备侧采样与回滚 |
| FP4 / FP8 | 量化、Scale、数据布局 | 原生低精度计算、动态量化及多粒度 Scale |

设计目标从峰值 FLOPS 转向 **SLO Goodput / W、SLO Goodput / TCO**，同时观察 TTFT、TPOT、HBM 实效带宽、片上带宽、互联 tail latency、Host 内存延迟和性能随并发/上下文的变化。Prefill 与 Decode 分开建模，最终以实际 Agent、长上下文、MoE 与推测解码负载验收。

### 8.3 软件建设与 Day 0 适配

![模型适配与性能自优化闭环](../assets/deepseek-inference-stack-adoption/chip-day0-loop.svg)

建议按三层开发：PyTorch/通用图编译覆盖功能及 fallback；TileLang DSL 承担大多数高性能算子；低层 C++/Intrinsic/ISA 优化难以表达的通信原语与融合热点。参考资源配比（非官方数据）：通用算子 20%、TileLang 60%、手写优化 20%，实际随编译器成熟度调整。

软件研发资源规划示例（不含硬件、固件及企业交付）：算子及融合 25%、编译器及 TileLang 20%、推理引擎 15%、Runtime/驱动 15%、通信库 10%、测试及性能工具 10%、模型适配及 Agent 5%。[原始数据](../assets/deepseek-inference-stack-adoption/chip-resource-allocation.csv)；不是实测人力或已批准预算。算子、编译器、推理引擎合计 60%，通信与 Runtime 合计 25%。

| 阶段 | 核心验收 |
|---|---|
| 流片前 | ISA 模拟器、TileLang 后端、Roofline/通信模型，跑通 GEMM、稀疏 Attention、MoE dispatch/combine、TopK、Engram 微基准 |
| 首次硬件验证 | 对照模拟结果，跑通低精度、异步 DMA、远端访问、图执行、计算通信融合与模型正确性 |
| 模型 Day 0 | 从模型配置提取算子需求，自动生成/搜索与调优；固定 MHE、权重、精度、KV ABI，正确性与 SLO 回归后发布 |

**结论：** 不把 DeepInfer 直接移植作为芯片架构设计的唯一目标，而应吸收其全栈协同优化方法。采用可扩展的 TileLang/底层算子体系、推理专用通信、动态 Runtime 与模型特化执行路径，并以真实业务 Goodput 和能效反向指导硬件资源配置。

参考：[DeepInfer README](https://github.com/deepseek-ai/DeepInfer/blob/main/README.md)、[生产部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)、[TileLang](https://github.com/tile-ai/tilelang)、[TileLang-Ascend](https://github.com/tile-ai/tilelang-ascend)、[DeepGEMM-Ascend](https://github.com/deepseek-ai/DeepGEMM-Ascend)、[DeepEP-Ascend](https://github.com/deepseek-ai/DeepEP-Ascend)、[vLLM-Ascend TileLang 基础设施 PR #23525](https://github.com/vllm-project/vllm-ascend/pull/23525)。第 8 页为架构推导和规划建议，具体芯片规格、性能目标、软件人力需根据产品定位及模拟/实机证据校准。
