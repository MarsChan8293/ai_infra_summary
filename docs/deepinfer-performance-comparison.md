# DeepInfer vs SGLang / vLLM / vLLM-Ascend：性能对比

> 2026-12-02 · 公开数据归档与工程选型。未进行自有硬件实测；10 月 GPU 结果不能代表 12 月昇腾更新后的引擎性能。关联：[DeepSeek 开源推理技术栈引入评审](deepseek-inference-stack-adoption.md)。

## 1. 结论与证据等级

| 对照 | 平台 | 公开结果 | 证据 |
|---|---|---|---|
| SGLang vs DeepInfer | 4×GB300 / B300 | Prefill 最多 +4% | A：框架方同机基准 |
| SGLang vs DeepInfer | 64×GB300 | Decode step 缩短 1.1–7.4%，batch 8 持平 | A |
| vLLM vs DeepInfer | GB200 | Decode 吞吐差距在 6% 内 | B：实测与已发布曲线对照 |
| vLLM vs DeepInfer | GB300 | Prefill 曲线接近，配置不一致 | B |
| 三引擎 | 8×B200，4卡/实例 | 低并发 DeepInfer 落后；高并发吞吐约 +2%，TTFT 代价明显 | B：社区补丁、合成接受长度 |
| DeepInfer 生产系统 vs 未公开竞品 | 950DT UBL128 | Decode 7409 tok/s/card；单流 137.9 tok/s | C：公告转载、不同硬件/未知引擎 |
| DeepInfer vs vLLM-Ascend | 950DT / 950PR / 910B/C | 未找到同机同精度同 SLO 对测 | 待验证 |

A/B/C 仅表示本文证据的可比性与来源层级，不是独立复现实验认证。11-28 README 更新，12-01 生产代码提交 [70081482](https://github.com/deepseek-ai/DeepInfer/commit/70081482)；与 10 月版本区分。

## 2. SGLang 官方同机对照（2026-10-24）

来源：[SGLang 官方报告](https://www.lmsys.org/blog/2026-10-24-dsv41-deepinfer/)。

| 条件 | Prefill | Decode |
|---|---|---|
| 模型 | DeepSeek V4.1 Flash | 同左 |
| 版本 | SGLang 7d996300b9 / DeepInfer 774ce24 | SGLang 3b95120f00 / DeepInfer 774ce24 |
| 硬件 | 4×GB300 或 4×B300 | 64×GB300 |
| 并行 | DP4/EP4 | DEP64 |
| 上下文 | 128K，单请求新增 4K | 128K 级 |
| 批量 | 每卡每步新增 4K–64K tokens | 每卡 8–256 requests |
| 投机解码 | 不适用 | 3 draft tokens（报告配置） |
| 控制项 | 同权重、balanced routing、EPLB off、32 冗余专家 | 具体 Engram placement、冗余专家及参数见原报告附录 |

![SGLang 与 DeepInfer 相对性能](../assets/deepinfer-performance-comparison/sglang-relative.svg)

Prefill 最大相对收益约 4%；Decode batch 8 基本持平，16–256 时 step latency 减少 1.1–7.4%。若有效输出 token/step 相同，则逆时延换算为 1.1–8.0% 理论吞吐增益，不能替代实际服务吞吐。SGLang 复用 Mega 系列、FlashMLA、DeepGEMM、DeepEP、DeepSelect、TileLang，减少中间访存和 launch，另有 API、KV、PD 和 replica routing 能力。引擎间精确量化格式和 Engram 配置以原文和启动脚本为准，本文未复跑。

## 3. vLLM 官方报告（2026-10-23）

来源：[vLLM 官方报告](https://vllm.ai/blog/2026-10-23-deepseek-v41-flash-pd-wide-ep)。

| 指标 | 结果 |
|---|---:|
| GB200 DEP32 Decode context | 131K |
| Batch / draft | 8–256 / 3 |
| Decode 单卡输出吞吐差距 | ≤6% |
| GB300 Prefill | 曲线接近 |
| GB300 NVL72 AgentX 总吞吐/卡 | 954K tok/s |
| P90 用户输出速度 | 196 tok/s |
| 专用低延迟路径单用户输出速度 | 826 tok/s |
| 模拟闲时收入 | $38.96/card/hour |

对照采用 DeepInfer 发布曲线，并非同一节点复跑。Prefill 对照中 vLLM 使用 DEP2、128 token replay、无冗余专家、自有 prompt；DeepInfer 使用 EP4DP4、140 token replay、32 冗余专家且该图未注明硬件，因此不能推导引擎加速比。954K 计缓存命中输入、未命中输入及输出，不能当作纯 Decode 吞吐。

## 4. B200 社区同机 AgentX（2026-10-24）

来源：[仓库](https://github.com/whn09/deepinfer_sglang_vllm_bench)、[v3 结果](https://github.com/whn09/deepinfer_sglang_vllm_bench/blob/main/results/20261024_agentx_v3/summary.md)。

8×B200 服务器，每实例 4 卡，V4.1-Flash-1017，同权重与 trace，agentx-harness 1.0.12，每点 3600s，每个并发重新启动；DeepInfer 基于 774ce24 和社区补丁（#144、#147 等），合成接受长度 3.51。基准为每点 SGLang 实测及 InferenceX vLLM/SGLang 公布数据中的较优值，不是单一引擎固定曲线。

| 并发 | DeepInfer 总 tok/s/card | 相对最佳吞吐 | P50 用户 tok/s | 相对最佳用户速度 | TTFT P50 (ms) |
|---:|---:|---:|---:|---:|---:|
| 1 | 6186 | 79% | 391 | 59% | 130 |
| 4 | 8967 | 87% | 382 | 60% | 100 |
| 8 | 15399 | 91% | 356 | 59% | 100 |
| 16 | 28864 | 98% | 327 | 65% | 100 |
| 32 | 60355 | 97% | 292 | 93% | 820 |
| 64 | 116178 | 99% | 223 | 94% | 1080 |
| 128 | 175862 | 102% | 171 | 115% | 1530 |
| 256 | 310586 | 102% | 121 | 145% | 2510 |

![B200 AgentX 相对性能曲线](../assets/deepinfer-performance-comparison/agentx-relative.svg)

总吞吐含缓存命中输入。低并发 TP4 对照约 5.6ms/step，DeepInfer EP-only MoE 约 13ms/step 下限；仅适用于该版本和拓扑，不能泛化为全部 EP/TP 性能。高并发将 prefill-any-interval 从 2 调到 100，c=256 短配对试验吞吐约 +21%，但 TTFT 约 2.5s（SGLang 1.5s）。c=32 来自单独运行；c=128/256 复测波动 0.2–1%。4P+4D 实验提高用户速度但每卡总吞吐约减半。默认 EPLB、tokenizer 和冷 JIT/host pinning 等问题修复后方可对照。高并发 2% 吞吐差距不应被解读为稳健的普遍领先，尤其需控制 SLO、真实接受长度和质量。

### 4.1 Mooncake 社区实验

| 项目 | 实验或开发证据 |
|---|---|
| API / Host Prefix | PR #147 / #144 与社区补丁 |
| PD transfer | [DeepInfer #214](https://github.com/deepseek-ai/DeepInfer/pull/214) |
| L3 Store | [DeepInfer #216](https://github.com/deepseek-ai/DeepInfer/pull/216) |
| L3 hit | 约 7ms |
| 重启后前缀恢复 | TTFT 172ms vs 1574ms |
| 路由相关性 | README 报告 least-loaded 1.36×、sticky +0.6%（特定实验） |

上述为 B200 社区报告，不是昇腾已交付功能；PR 合入/Release 状态未逐项重新审计。

## 5. 昇腾 950DT 生产数据（2026-12-01）

来源：[IT之家公告报道](https://www.ithome.com/1/035/314.htm)、[公告表格英文转载](https://deepseekv4pro.com/news/deepseek-open-source-ascend-deepinfer-inference-code)；后者为独立社区站点。原公告图片未直接获取，数值按转载复核，证据 C。官方代码及部署资料：[DeepInfer README](https://github.com/deepseek-ai/DeepInfer)、[部署 Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)。

| 指标 | 950DT-PC16 UBL128 | 未公开竞品 | 950DT/竞品 |
|---|---:|---:|---:|
| Prefill 不含缓存 tok/s/card | 26030 | 77740 | 33.5% |
| Prefill 含缓存 tok/s/card | 929600 | 2776000 | 33.5% |
| Decode 输出 tok/s/card | 7409 | 17840 | 41.5% |
| 单流 tok/s | 137.9 | 238.9 | 57.7% |
| 等效 TPOT (ms，1000/单流速度) | 7.25 | 4.19 | 1.73× |
| TTFT P50 (ms) | 277 | 205 | 1.35× |
| TTFT P90 (ms) | 459 | 380 | 1.21× |
| 平均输入长度 | 98440 | 98440 | 共用指标 |
| 输入缓存命中率 | 97.2% | 97.2% | 共用指标 |
| KV 闲置保留 | >72h | >72h | 共用指标 |
| 收入 CNY/card/hour | 117.9 | 318.1 | 37.1% |
| P:D 卡数 | 1.24:1 | 1:1 | — |

![950DT 生产数据相对比值](../assets/deepinfer-performance-comparison/ascend-production-relative.svg)

观测时间 12-01 16:00–18:00 北京时间；Prefill 满载吞吐与收入按 80% Prefill 负载折算，闲时价格每百万 token 命中 ¥0.02、未命中 ¥1、输出 ¥4，收入并非利润或实付成本。高缓存命中率下 TTFT 不能代表 98K 冷 Prefill。竞品芯片、软件引擎未公开，不能归为 vLLM/SGLang 或据此计算纯引擎收益。

## 6. vLLM-Ascend 对照与选型

[官方 V4.1 Flash 指南](https://docs.vllm.ai/projects/ascend/en/latest/tutorials/models/DeepSeek-V4.1-Flash.html) 第 8 节明确暂无该配置生产性能基线；A2/A3 文档有 W4A8 配置与验证限制，不能推断所有 W8A8 组合均可运行。现有报告记录具体 PR 的局部性能及原生算子集成证据，见[技术栈引入报告第 5 页](deepseek-inference-stack-adoption.md)。

| 指标 / 平台 | DeepInfer | vLLM-Ascend |
|---|---|---|
| 950DT MXFP | 官方路径 | 有部署指南 |
| 950DT EP64 | 官方离线数据 | 同条件未查到 |
| 950DT Decode 生产吞吐 | 7409 tok/s/card | 同条件未查到 |
| 950DT 等效 TPOT | 7.25ms | 同条件未查到 |
| 950PR 4/8 卡 | 待适配验证 | 有相关部署路径；组合待测 |
| 910B/A2、910C/A3 | 未见官方适配 | 有官方部署路径及限制 |
| KV Pool / PD | 完整生产系统未开源；社区实验 | 既有 Mooncake/MemCache 等配置；具体硬件/混合 KV 待验证 |

| 场景 | 建议 |
|---|---|
| 950PR 4/8卡低并发 | vLLM-Ascend 为基线，验证 TP/EP 延迟与内存容量 |
| 950PR 4/8卡高并发 | 先确认 DeepInfer 能运行，随后同机对测 |
| 950DT 64/128卡 | 重点验证 DeepInfer 原生 fused attention / Mega 系列 / DeepSelect / UDMA EPLB |
| 多模型企业交付 | 继续 vLLM-Ascend 主线 |
| DeepSeek 专用引擎 | DeepInfer 专项 PoC |
| 分布式 KV Pool | 优先验证既有 vLLM-Ascend 集成；DeepInfer 社区 PR 单独评估 |

## 7. PoC 验收矩阵

- 950PR 4/8卡：先核对 ARM/x86 Host、CANN、HBM、Engram 驻留、MXFP checkpoint、UB 拓扑和通信库；原生引擎不支持的组合标为 blocked，不伪造跑分。
- 输入 1/8/32/64/128/256K、输出 1K；并发 1/4/8/16/32/64/128/256，按容量停止；冷、50%、90%、97.2% 缓存命中分别报告；真实 Agent trace 单独测。
- 固定模型 hash、引擎 commit、CANN/驱动、权重与 KV 精度、draft/实际 acceptance、并行拓扑、Engram 内存放置和卡数；对比同 SLA 与资源预算。分开统计纯输出吞吐、输入冷吞吐、含缓存吞吐、P50/P90/P99 TTFT/TPOT、SLO goodput、HBM/host 使用和故障恢复。
- 算子 → 通信 → Model Runner → Scheduler 四层逐步消融；同路径逐位一致、跨实现按预先约定精度容差与任务质量验收。异构硬件及跨引擎 KV 不假定直接兼容。
- 优先保留 vLLM-Ascend 生产线并移植高价值优化；950DT 与 950PR 直接性能差距未实测，不推荐整体替换。

## 8. 图表数据与局限

[资产说明及 CSV](../assets/deepinfer-performance-comparison/README.md)。数据来自公开报告而非本地测量，GPU 对照日期早于 12 月更新；量化与精确启动参数未逐项复跑。SVG 为重绘的比值图，不是原报告截图；未使用浏览器进行视觉渲染验收。
