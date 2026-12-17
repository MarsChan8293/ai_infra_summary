# GPUWorks 推理管理平台调研：单机产品化、分布式调度与历史需求映射

- 日期：2026-12-17
- 研究基线：GPUWorks v26.12.0 / release-26.12（少数 stable 文档）；llm-d 当前官方文档；MindIE-Motor v3.2.0 及 latest 文档。
- 范围：对话中 GPUWorks 安装、MCP、M×H×E、单机 KV、PD 路由、弹性、自愈及与脚本/llm-d/Motor 的对比，并映射既有 AI Infra 需求。
- 证据：A = 官方版本说明或明确行为文档；B = ADR/代码地图/部署方案（未逐函数审计）；C = 历史讨论的推断或待核验；D = 建议自研。A/B 均不等于目标硬件的实机验证。不同版本不混为已发布能力。

## 1. 决策摘要

GPUWorks 更接近轻量化异构 MaaS + Model Orchestrator，而非以全局状态为核心的分布式推理 Runtime。与直接运行 vLLM 相比，核心收益是配置资产化、资源账本化、交付与运维标准化；相同引擎、模型、参数和硬件不应预期单实例算子性能自然提升。

**调整选型建议：将 GPUWorks 提升为与 llm-d、MindIE-Motor 同等研究优先级，但按层次分工。** 单机一体机、统一控制面优先 GPUWorks；通用集群路由、SLO 自动伸缩优先 llm-d；昇腾精确缓存亲和与 RAS 优先 Motor。不要直接组合三个独立控制器并让它们同时管理同一实例。

![统一推理平台逻辑架构](../assets/gpuworks-inference-platform-research/architecture.svg)

GPUWorks 官方首发 v26.11.0 公布 390 模型、1,224 Launch Spec（其中 NVIDIA 775、PPU 196、Ascend 173、Hygon 42、Apple 9；分项非完整总数）；v26.12.0 公布 405 模型。模板数不是性能合格数。前序对话记录控制面压缩包约 40 MB；本次未重新下载核验字节数及解压体积，不能将其作为全量离线包大小。镜像、权重、驱动、CANN/CUDA/ROCm、外部缓存服务及运行数据另计。Go Server/Agent、内嵌 UI、SQLite、独立运行时是轻量化的设计思路；HA、大规模数据库写入、监控留存仍需压力测试。离线安装须确保所有依赖本地可得。

## 2. 对历史需求的系统映射

| 既有问题 | GPUWorks 解决机制 | 覆盖 | 证据/剩余工作 |
|---|---|---|---|
| 模型×硬件×引擎配置 | Inference Catalog + Launch Spec | 高 | A；研发端分层继承可自研 |
| Day0 成果快速交付 | 可执行目录包、运行配置反向导出 | 高 | A；精度/性能门禁缺口 |
| 不手填复杂参数 | 模板变量、Starlark、启动来源追踪 | 高 | A；自然语言写操作另评估 |
| 4/8 卡显存与并发估算 | Estimate + Resource Ledger | 高 | A；特殊 KV 布局与真实吞吐校准 |
| 多厂商芯片管理 | 设备、运行时、Agent 能力约束 | 高 | A/B；逐型号验证 |
| 单机多模型共存 | dGPU / Sleep/Wake / Yield | 高 | A；隔离、冷唤醒时延 |
| 单机 KV CPU/SSD | Native / LMCache | 较高 | A/B；活跃 Decode Swap 不等同于 Prefix Offload |
| 私有化离线交付 | 本地导入、镜像权重同步、签名发布 | 高 | A；离线许可自研 |
| 启动前引擎补丁 | assets / pre_start_script | 高 | A；供应链签名与可复现性 |
| 自然语言诊断 | AI Assistant / MCP | 部分 | A；MCP 只读 |
| PD 分离部署 | Role / Unit / Connector | 较高 | A/B；跨厂商 KV 不支持现有标准模式 |
| 低 KV 利用率仍排队 | Request Trace / Metrics | 较高 | A；依赖引擎逐请求指标 |
| 故障重建与迁移 | 生命周期 / Node-loss Rescheduling | 部分 | B；请求续推和 NPU RAS 验证 |
| 权重分发及加载 | 节点同步、本地性、Rank 制品 | 部分 | A/B；不等于 GPU-to-GPU 加载 |
| 实时扩缩容 | 定时/预设规则 | 低 | A；ADR 0058 明确不支持负载驱动 |
| 全局 KV 路由 | Prefix Affinity | 低 | A；未见真实块索引 |
| 分布式 KV 池 | 后端扩展 seam | 低 | B；非已交付全局池 |
| 异构 PD/KV | 同架构计算网络约束 | 缺失 | A；KV ABI 与传输自研 |
| 推理自优化 Agent | 配置、评测、诊断基础 | 部分 | D；实验/验证/回滚闭环 |
| Logits/KV 逐位一致 | API 验证、Benchmark | 缺口 | D；增加专门验收 |
| NPU 卡数离线 License | 资源账本和准入可作切入点 | 缺口 | D；许可签名及节点信任 |
| Client-owned KV | 未发现 Export/Import/Pin 全协议 | 缺口 | D；参照既有设计 |

## 3. 相比直接脚本启动 vLLM

| 能力 | 脚本 + 原生 vLLM | GPUWorks | 工程收益 |
|---|---|---|---|
| 模型/镜像 | 自行下载与版本管理 | 统一引用、分发与本地性 | 可复现、降低交付成本 |
| 设备发现、卡选择 | 手动环境变量 | 硬件识别、资源匹配 | 降低错配 |
| 显存估算 | 独立计算 | 估算联动资源准入 | 部署前解释失败 |
| 启动参数 | Shell/Compose | Catalog、预览、来源分层 | 可复用 |
| KV Offload | 手写配置和挂载 | 后端参数渲染、校验 | 减少错配 |
| PD 分离 | P/D/Proxy 自行编排 | 角色与连接器集成 | 降低运维负担 |
| Sleep/Wake | 原生引擎 API | 平台准入、让渡、账本 | 显存分时复用 |
| dGPU | 自行接第三方 | 平台集成硬件适配层 | 多模型空间复用 |
| 实例故障 | systemd/Docker | 平台生命周期与重调度 | 统一恢复 |
| 请求路由/API Key/用量 | 自行搭网关 | 集中管理 | 服务运营 |
| 指标/日志/Trace | 自行搭监控 | 内置查询、关联与导出 | 定位问题 |
| Benchmark | 命令行 | 平台评测 | 可复用证据 |
| MCP | 自行实现 | 内置只读 | Agent 感知 |
| 算子与单实例吞吐 | 原生引擎 | 同一引擎 | 无直接提升 |
| 自动参数寻优 | 自研 | 未发现完整闭环 | 待开发 |

单机固定模型的收益低；多模型、不同硬件、长上下文、私有化交付收益高。对照实验应锁定权重 Revision、镜像 Digest、引擎参数、路由和硬件，测直连与网关的 TTFT、TPOT、吞吐及额外时延。

## 4. 重点设计与源码入口

### 4.1 M×H×E 配置资产与 Day0

Catalog 以 model.yaml 组织模型与多套 Launch Spec，每套记录 engine、image、weights、gpus、args、env、placement、components、assets、dirs、API 契约及模型/实测 KV 元数据。模板包和结构化记录分开管理，导入时做 Schema、路径、能力及摘要检查。Starlark placement resolver 按候选卡数、显存等受限事实返回准入、内存契约、变量和 prefer；节点、端口、rank 在后续分配，不能在 resolver 提前伪造。

配置分层合并应关注系统注入、模板与用户覆盖、env_unset 和最终生效命令，避免审计仅看 YAML 而忽略实际启动参数。assets 与 pre_start_script 支持引擎补丁；注意这是容器代码执行能力，必须签名、审查、最小权限、固定镜像，不能让普通租户上传任意执行脚本。运行实例通过 API 检查后可导出模板，而非从未生效配置生成。API 正常不等同于精度或 SLO 达标。

![Day0 配置资产流程](../assets/gpuworks-inference-platform-research/day0-flow.svg)

建议研发侧维护 ModelProfile、HardwareProfile、EngineProfile、NetworkProfile、兼容矩阵及差量覆盖；交付侧编译为独立扁平 Spec。补齐自动测试、镜像 SBOM/Digest、离线签名、Logits/KV 一致性、性能基线、灰度回滚。

### 4.2 显存估算与资源账本

官方估算文档列出标准 Attention、MLA、Sliding Window、无 KV、fallback 等模型适配器，估计权重、KV、引擎和图开销。估算结果联动候选节点、设备资源账本与 schedule_explain，保留拒绝原因。官方 stable 描述候选节点初筛后最多对前 8 个进行完整规划，不能据此推断全局最优。

对于自建 llm-mem-calculator，建议把估算变为部署前准入 API：输入模型结构、权重、上下文、TP/EP/PP、KV dtype、目标并发、运行时开销，输出每卡预算、瓶颈、候选布局、置信度及解释。DeepSeek V4.1 的 MLA/YOCO/Indexer/SWA/Engram 特殊状态应结合实际引擎块分配校正。显存并发上限不等于 TTFT/TPOT 满足 SLO。

### 4.3 多模型显存复用

空间复用通过 dGPU 硬配额（官方首发列出 NVIDIA HAMi-core、Ascend vcann-rt、PPU shim、Hygon experimental）；不是 GPUWorks 自研全部隔离能力。时间复用通过 vLLM Sleep/Wake，L1 通常将权重转移到主机内存、释放 KV；L2 丢弃权重与 KV，唤醒需重新加载。休眠后只保留残余显存账本，其他模型可使用释放容量；唤醒需重新准入。人工指定让渡、定时休眠、空闲休眠、等待唤醒需区别于自动抢占。ADR 0058 明确不做抢占及负载驱动伸缩。

示例：72 GB 卡上 A 占 60 GB，A 休眠后假设只剩 2 GB，B 占用 60 GB；要唤醒 A 应先释放 B 或拒绝。数值仅示意，不是实测。必须验证 host DRAM、残余显存、唤醒 P99、prefix 丢失及多租户隔离。

### 4.4 单机 KV Offload

| 能力 | GPUWorks | llm-d | MindIE-Motor |
|---|---|---|---|
| HBM Prefix Cache | 引擎 | 引擎 | 引擎 |
| CPU 卸载 | Native/LMCache 配置 | 原生或外部 Connector | 引擎及 Store |
| SSD | Native 磁盘配置，版本受限 | FS/外部存储 | MemCache 等 |
| LMCache | 内置后端描述 | 第三方 Connector 路径 | 未确认统一官方集成 |
| Mooncake Store | 设计扩展，未证实内置 | 外部 Connector | 共享池方案 |
| MemCache | 未发现内置 | 未确认 | 昇腾集成 |
| YuanRong/UCM | 未确认 | 未确认 | YuanRong 文档；UCM 按版本验证 |
| SGLang HiCache | ADR 预留扩展 | 依引擎/集成方案验证 | 未确认 |
| 全局 KV Index | 未发现 | 事件驱动 EPP Indexer | KV Conductor |
| 多级缓存感知路由 | 未发现 | 取决于事件与 Connector | HBM/CPU/Disk 加权 |
| 单机配置易用性 | GUI/部署配置 | K8s/配置 | 配置文件 |

v26.12.0 发布说明确认 vLLM native（默认）和 LMCache；ADR 0069 的 LMCacheMPConnector 连接节点本地 daemon（tcp://localhost:5555），目标 NVIDIA/Ascend、单节点实例、PD 仅 P 侧。daemon 的独立部署及生命周期仍需验证/运维。其他后端的描述扩展点不等于已集成。Native 的 CPU/磁盘参数及共享内存、磁盘容量、读写线程与实际引擎版本需对应核验。

单机卸载收益应区分历史 Prefix 复用、活跃 Decode KV Swap、权重 offload；后两者不能由 Prefix Offload 推导。KV 后端描述是部署配置抽象，不是数据搬运器或 KV Federation。昇腾 910C x86 Linux 5.10 灵衢 MemCache 扫描 0GB 的物理地址问题不会由 GPUWorks 自动解决。

### 4.5 PD 与网络

GPUWorks ADR 0028：先按部署策略选择 D（默认 least_request），再根据 prefix affinity 选择 P；亲和无效时倾向与 D 同节点。Gateway 编排两阶段，部分 vLLM 版本在无 KV 参数时可本地完成，必须按版本验证。PD 自动放置要求同计算网络、同 GPU 架构，不能推导 NVIDIA→Ascend KV 互通。NIXL、Mooncake、IPC 等需核对具体硬件与模板；同厂商跨型号也须检查 KV ABI。

![三方 KV 与路由](../assets/gpuworks-inference-platform-research/kv-routing.svg)

管理网络、服务网络、同步网络、计算网络的区分与节点间连通性检查值得借鉴；此前讨论的双 200GE Spark、PCIe 双 Switch、HCCL、灵衢需要独立 NetworkProfile、NUMA、P2P 带宽和集合通信测试。网络发现不能替代 P2P/RDMA 真实压测。

### 4.6 权重分发

镜像/模型本地性和节点同步可减少重复下载；v26.12.0 发布记录增加两台及四台 DGX Spark 的 DeepSeek-V4.1-Flash Spec。此前对话记录过按 GPUWORKS_NODE_RANK 选择预切分制品的案例，约 510 GB、每 Rank 约 128 GB 为历史记录，未重新核验原 ADR 和物理显存可行性，不视作实测容量或性能。Rank 制品、分片 Digest、断点续传与节点缓存治理值得研究；GPU-to-GPU 权重直载及极速扩容另立专项。

### 4.7 Benchmark、Trace

将输入 1K/4K/32K/64K/128K、输出 1K、并发 8/16/32/64/128/256/512 作为建议矩阵（35 组，不是实测）；单并发额外测基线。记录模型 Revision、引擎 Commit、量化、并行、硬件、镜像、有效启动配置、请求分布、预热、Cache 冷热状态；报告 TTFT/TPOT P50/P95/P99、ITL、吞吐、成功率。

之前 3P1D 长输入案例出现 KV 16.55% 仍排队：需要区分网关、P 排队、计算、KV Transfer 与 D 排队。vLLM 需 --enable-per-request-metrics 才能获得相应引擎字段；Trace 有采样、引擎和 Connector 限制，KV 传输阶段可能仅有聚合指标。不得将网关计时当作精确 GPU 内核时间。接入 OpenTelemetry 与现有 Prometheus/Grafana，作为优化 Agent 的观测面。

### 4.8 AI Assistant / MCP

v26.12 MCP 默认关闭、HTTP transport、只读；平台 Token 作用域和用户权限叠加。官方明确工具：cluster_overview、search_api、call_api（jq）、search_metrics、get_gpu_topology、compare_with_healthy_replica。最有价值的机制是 API 自发现和健康副本差分诊断，不必为每个 GET 手写一个 Tool。可读 API 要做权限、脱敏、审计、限流，不要让 AI 助手绕过部署 RBAC。

建议自研 L1 状态感知、L2 诊断、L3 Benchmark、L4 受控扩缩容/部署、L5 自动优化/回滚。写接口单独授权、审批、幂等、预算限制、灰度和回滚；不得声称当前 MCP 已可写。

### 4.9 离线交付与扩展

官方首发说明 Ed25519 发布索引签名、离线模型/镜像导入。备份、升级、节点 Agent 管理、维护排空值得研究。升级回滚须验证数据库 Schema 迁移、统计库兼容和不可逆数据；40 MB 不代表全部依赖。License 按卡授权建议放在控制面准入和节点侧租约验签，不只依赖 Web UI，三色区审计及许可离线签发另做威胁建模。

### 4.10 源码研究清单（官方代码地图/ADR入口，尚未逐文件核验）

| 优先级 | 入口/模块 | 目的 |
|---|---|---|
| P0 | internal/server/inferencecatalog/seed；cmd/gpuworks-catalog-model-config | 模板种子与模型结构 |
| P0 | Placement resolver / deploy 配置渲染 | 动态卡数、启动参数、兼容性 |
| P0 | pkg/estimate、internal/server/estimate | 显存计算及准入 |
| P0 | Resource Ledger / Node Agent / Runtime Adapter | 多设备分配和容器管理 |
| P0 | internal/server/kvbackend/、deploy KV 后端相关文件（历史路径待核验） | Native、LMCache、后端扩展 |
| P0 | Benchmark / Request Trace | 标准化验证与诊断 |
| P0 | aihelper、mcp、api/mcp.go | 工具复用和鉴权 |
| P1 | internal/server/proxy | PD 两阶段与路由 |
| P1 | Sleep/Wake / Yield | 显存复用 |
| P1 | Weight Sync / Network / Upgrade | 分发、拓扑与交付 |

## 5. 高级调度与三方对比

| 能力 | GPUWorks | llm-d | MindIE-Motor |
|---|---|---|---|
| 裸机/非 K8s 单机 | 优势 | 非标准 | 有相应部署模式 |
| MaaS UI、模板 | 内置 | 非核心 | 非核心 |
| 显存估算及多模型复用 | 强 | 依赖生态/引擎 | 依赖引擎/硬件 |
| 资源放置 | 自身调度器 | K8s 及生态 | K8s/运行时 |
| 多机 PD | 支持 | 支持 | 支持 |
| 手动 P/D 独立伸缩 | 支持 | 支持 | 支持 |
| 定时伸缩 | 预设规则，自动放置 PD 有条件 | 外部编排 | 外部编排 |
| Queue/KV/TPS 自动伸缩 | 不支持负载驱动 | KEDA/指标 | HPA/指标 |
| SLO 伸缩 | 未实现 | 指南支持、范围受限 | 容量与指标，完整闭环待验 |
| P/D 配比 | 手动/预设 | 策略依部署 | 容量与建议指标 |
| P/D 在线角色转换 | 未确认 | 未确认完整闭环 | 未确认完整闭环 |
| Prefix Affinity | 稳定键/哈希 | 近似及精确模式 | 实际命中索引 |
| KV Event / DP 亲和 | 未发现精确索引 | EPP Indexer | KV Conductor |
| 全局 KV 池 | 未见完整平台级方案 | 共享存储/外部 Connector | 多后端池 |
| 流量控制/优先级 | 基础 | 插件化 EPP | 策略与负载控制 |
| 故障恢复 | 重建、迁移 | K8s/LWS 等 | 昇腾 RAS 更深入 |
| 统一异构管理 | 多厂商 | 多硬件生态、昇腾需验证 | 昇腾优先 |
| 跨厂商 KV 共享 | 未发现 | 未发现通用方案 | 未发现通用方案 |
| 集群自主优化 Agent | 缺少完整闭环 | 缺少完整闭环 | 缺少完整闭环 |

llm-d EPP 支持近似/精确 Prefix Routing、KV Event Indexer 与 Token Load 等组合；KEDA 伸缩可基于队列、Token Backlog、KV 压力等信号，具体策略和 SLO 限制按部署指南。MindIE-Motor HPA 通过 External Metrics Adapter 获取队列、TPS、KV 占用等，容量规划指标提供 P/D 需求供给；配比建议不等同自动转换资源。KV Conductor 订阅事件，返回互斥命中，Coordinator 加权评分，实际传输由 Store/Engine 执行。共享池全局命中需配置；默认本地优先，事件索引也可能滞后。

64K 请求的假设案例：P0 命中 8K、P1 命中 48K、P2 命中 24K；同负载下精确路由可偏向 P1，待计算 Token 从 56K 降到 16K，减少 71.4%。这不是 TTFT 降幅或实测对比。

**注意版本冲突：** v26.12.0 ADR 0058 原始表述定时副本仅单节点；较新的 scheduling-center 指南说明自动放置多机/PD 可按角色定时调整，手工放置不支持。以对应发布包和 API 验证为准；不影响“无负载驱动伸缩”的结论。

## 6. 定性评分与适用场景

以下评分保留历史讨论的主观分值，非第三方性能数据，不按总分简单选型。原始数据见 [CSV](../assets/gpuworks-inference-platform-research/capability-scores.csv)。

![三方能力评分](../assets/gpuworks-inference-platform-research/capability-scores.svg)

| 场景 | 建议 |
|---|---|
| DGX Spark / RTX PRO 5000 单机一体机 | GPUWorks 优先验证 |
| 单机 CPU/SSD KV | GPUWorks 部署管理 + 引擎/Connector |
| NVIDIA 大规模 PD | llm-d |
| 昇腾 A2/A3 大规模 PD | MindIE-Motor |
| 64 台 A3 一个 K8s、多资源池 | Motor 运行时 + 通用控制面；不得双重选路 |
| 跨厂商异构平台 | GPUWorks 管理面设计 + 多 Runtime Adapter；KV ABI 自研 |
| 自优化与 Day0 自动适配 | 复用配置和观测；Agent Harness 自研 |

## 7. 针对已有硬件的 PoC 与验收

| 硬件/场景 | 重点 | 验收 |
|---|---|---|
| DGX Spark（双 200GE） | Rank 权重、本地性、网络、Sleep | 权重 Digest、跨节点带宽、启动与唤醒 |
| RTX PRO 5000 72GB ×8，双 PCIe Switch | 多卡估算、本地 Native/LMCache、拓扑 | 64K/128K、KV 回载、PCIe P2P |
| 910B/A2 | W8A8、模板、CANN | 输入/输出吞吐、TPOT、基线一致 |
| 910C/A3 Linux 5.10 x86 灵衢 | KV 后端兼容、PD、网络 | HCCS 地址窗口、0GB 扫描问题独立验证 |
| 950PR 84GB/950DT | 新设备识别、专有算子/DeepInfer 模板 | W8A8 优先，FP8 KV 及模型布局核验 |
| PPU / AMD 双芯 | 设备抽象、通信与引擎 | P2P、RCCL/专用通信、算子正确性 |
| 64 台 A3 | 控制面规模、HA、P/D 角色管理 | 并发操作、恢复时间、状态一致与 SLO |

建议按门禁实施：① 固定版本与镜像，离线安装、端口与权限；② 同配置脚本 vs GPUWorks 单机性能；③ KV 冷/热/CPU/SSD 四组，强制 HBM 驱逐后验证实际读取、命中和一致性；④ 单机多模型 dGPU、Sleep/Wake、资源不足时拒绝；⑤ PD 同架构，P/D 故障、排空、定时伸缩、Handoff；⑥ 集群调度与 llm-d/Motor 对照；⑦ 接入 Agent 只读诊断再受控写入。建议记录 SSD 写放大、TBW、回载带宽、CPU/NUMA、峰值内存以及路由额外开销。

**建议交付门禁（非现有实测）：** 相同模型与镜像，固定请求集、并行、量化和随机种子，按引擎支持验证 logits/缓存块；评估确定性和允许误差，必要时逐位一致。设置用户业务 SLO，不在无基线情况下虚构性能达标阈值。错误启动/失败扩容不得产生重复资源分配；缓存失效不得返回错误结果；离线包及补丁必须可追溯和签名。按目标硬件出独立证据。

## 8. 产品立项优先级

P0：Catalog/Placement、Estimate/Ledger、Node Agent、KV Backend、Benchmark、MCP、Request Trace。P1：dGPU/Sleep、权重分发、网络配置、升级回滚。建议先形成一个产品的通用管理面和裸机执行模式，再通过 Runtime Adapter 接 llm-d/Motor；控制面拥有 Deployment Intent，底层控制器拥有实例调度执行权；Gateway 做租户/模型级路由，PD Router 负责实例级唯一选点。

重点自研：跨厂商 KV ABI 与兼容域、异构 PD、客户端 KV 生命周期协议、精确 KV 感知路由或复用成熟 Router、SLO 弹性、Day0/集群自优化、正确性验收。不要把推理引擎修改、缓存服务或编译器优化归为 GPUWorks 已实现功能。

## 9. 参考资料与证据边界

- [GPUWorks 源码](https://github.com/flitai-io/gpuworks)；[v26.11.0](https://gpuworks.readthedocs.io/release-26.12/en/releases/v26.11.0/)；[v26.12.0](https://gpuworks.readthedocs.io/v26.12.0/en/releases/v26.12.0/)
- [Catalog Schema](https://gpuworks.readthedocs.io/v26.12.0/en/reference/inference-catalog-spec/)；[Catalog Package](https://gpuworks.readthedocs.io/release-26.12/en/reference/inference-catalog-package/)；[启动参数来源](https://gpuworks.readthedocs.io/stable/en/reference/deployment-launch-sources/)；[运行实例导出](https://gpuworks.readthedocs.io/v26.12.0/en/how-to/save-deployment-as-template/)
- [显存与调度估算](https://gpuworks.readthedocs.io/v26.12.0/en/explanation/scheduling-and-estimation/)；[Sleep/Wake](https://gpuworks.readthedocs.io/v26.12.0/en/how-to/sleep-wake/)；[ADR 0058](https://gpuworks.readthedocs.io/v26.12.0/en/adr/0058-scheduling-center-acts-through-operator-orders/)；[Scheduling Center](https://gpuworks.readthedocs.io/stable/en/how-to/scheduling-center/)
- [KV 后端 ADR 0069](https://gpuworks.readthedocs.io/v26.12.0/en/adr/0069-kv-offload-backends/)；[PD ADR 0028](https://gpuworks.readthedocs.io/v26.12.0/en/adr/0028-pd-disaggregated-deployment/)；[PD 部署](https://gpuworks.readthedocs.io/release-26.12/en/how-to/pd-disaggregation/)；[Gateway](https://gpuworks.readthedocs.io/release-26.12/en/reference/openai-gateway/)
- [MCP](https://gpuworks.readthedocs.io/release-26.12/en/how-to/use-mcp/)；[REST API](https://gpuworks.readthedocs.io/v26.12.0/en/reference/api/)；[代码地图](https://gpuworks.readthedocs.io/v26.12.0/en/dev/code-map/)；[安全](https://gpuworks.readthedocs.io/stable/en/reference/security/)
- [Request Timeline](https://gpuworks.readthedocs.io/v26.12.0/en/reference/request-timeline/)；[OTel](https://gpuworks.readthedocs.io/v26.12.0/en/how-to/export-request-traces/)；[部署拓扑](https://gpuworks.readthedocs.io/stable/en/explanation/topologies/)
- [llm-d 源码](https://github.com/llm-d/llm-d)；[KV Indexer](https://llm-d.ai/docs/architecture/kv-management/kv-indexer)；[Prefix 路由](https://llm-d.ai/docs/architecture/kv-management/prefix-cache-aware-routing)；[Autoscaling](https://llm-d.ai/docs/operations/autoscaling)；[Offloader](https://llm-d.ai/docs/0.10/architecture/advanced/kv-management/kv-offloader)
- [Motor KV Conductor v3.2](https://mindie-motor.readthedocs.io/zh-cn/v3.2.0/design/kv_conductor/)；[KV 亲和 latest](https://mindie-motor.readthedocs.io/zh-cn/latest/user_guide/features/inference_scheduling/kvcache_affinity/)；[HPA](https://mindie-motor.readthedocs.io/zh-cn/latest/user_guide/features/auto_scaling/)；[MemCache](https://mindie-motor.readthedocs.io/zh-cn/latest/user_guide/features/inference_scheduling/kv_cache_store/memcache/)
- 相关历史报告：[Motor vs llm-d](mindie-motor-vs-llm-d-architecture-comparison-2026-11-27.md)、[DeepInfer KV Offload](deepinfer-kv-cache-offload-ecosystem.md)、[客户端 KV 生命周期](client-owned-kv-cache-design.md)、[910C 5.10 HCCS 地址问题](ascend-kernel510-hccs-dram-address-mismatch-kv-offload-comparison.md)、[Agentic 优化生态](agentic-inference-optimization-ecosystem-comparison-2026-12-12.md)。

本次为官方资料与历史讨论的归档重整，不是源码审计、License 法律结论或真机测试。此前讨论中未重新验证的具体模型模板、安装包字节数、Rank 权重容量、完整硬件矩阵、版本敏感参数和第三方集成以待核验处理；“未发现”不等于“不存在”。本报告主动取消对未证实兼容组合的确定性描述，保留明确的负载伸缩与 MCP 限制。SVG 为逻辑示意和主观评分图，不是运行截图。