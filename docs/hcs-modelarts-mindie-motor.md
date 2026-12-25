# HCS ModelArts 已有 PD 分离，还需要 MindIE-Motor 吗？

2026-12-25 ｜ 私有云推理平台选型与现场验证报告

**建议先复用 ModelArts，按实测缺口决定是否引入 Motor。** 华为《ModelArts 6.8.0-HCS 产品介绍》明确支持多机多卡、PD 分离和基于 CCE 的在线服务伸缩。仅凭客户需要 PD 分离，无法证明还需要另一套调度系统。决定选型的是现网能否按 KV 命中情况分发请求、独立调整 P/D 容量，以及在 Decode 故障时维持业务。[1]

**证据边界**　客户版本、补丁、镜像、权限和推理后端尚未确认。本文对照 HCS 6.8.0 与 Motor v3.1.0、v3.2.0 及滚动文档，未验证这些组件在同一版本组合下可用。未获得客户实测数据。公有云 ModelArts 的多角色部署和 Lite Cluster 权限不直接套用到 HCS。Motor 文档提及 ModelArts 预创建容器，也不能证明 HCS 已内置 Motor。[2][3]

## 1. 功能重叠与差异

“待核实”表示所查 HCS 资料不足以确认对应粒度的能力。Motor 列描述公开机制或职责，实际可用性取决于部署模式、引擎及依赖。[1–6]

| 能力 | HCS ModelArts | MindIE-Motor | 客户现场判断依据 |
|---|---|---|---|
| 模型、镜像管理 | 统一纳管 | 使用模型和镜像 | 复用平台仓库 |
| 租户、配额及算力资源池 | 核对租户可用资源与权限 | 依赖底层资源管理 | 核对资源池归属及可用 NPU |
| 在线服务与多机多卡 | 已公开 | 可编排推理实例 | 谁创建、回收工作负载 |
| PD 混部 | 具体模式待核实 | 提供混部部署 | 确认每个实例承担的角色 |
| PD 分离 | 已公开 | 支持独立 P/D 实例 | 查看角色配置和实际 KV 传输路径 |
| 服务级弹性伸缩 | CCE 支撑 | 可管理推理实例 | 区分整组副本与单个角色 |
| 单独调整 P 或 D | 待核实 | 核对对应版本伸缩接口 | 调整 P 时 D 是否重启 |
| 灰度发布、A/B 测试 | 已公开 | 建议交由平台管理 | 验证流量切换及回退 |
| 请求负载均衡 | 算法待核实 | Coordinator 调度 | 观察各实例队列与选择记录 |
| KV 前缀亲和 | 待核实 | 按相同前缀复用缓存 | 对照冷、热请求及实际命中 token |
| 全局 KV 索引 | 待核实 | 核对 KV Conductor 及索引配置 | 验证位置查询、过期及失效处理 |
| KV 池化 | 待核实 | 依赖引擎、连接器、存储后端 | 跨实例回读后验证命中和时延 |
| 故障请求重调度 | 待核实 | 有对应恢复机制 | 区分未返回首 token 和流式输出中断 |
| 故障实例熔断 | 待核实 | 支持隔离异常实例 | 观察故障后新请求是否绕行 |
| PD 分离降级混部 | 待核实 | 有条件支持 | 验证降级后的吞吐及回切 |
| 释放 P 资源恢复 D | 待核实 | ScaleP2D | 验证硬件故障条件、调度依赖 |
| D2D 权重直传恢复 | 待核实 | 有对应机制 | 验证拓扑、权重来源和恢复耗时 |

ScaleP2D 的动作是按条件停止部分 P 实例，为 D 恢复腾出资源。它不能作为日常负载驱动角色热切换的证据。公开文档要求 MindCluster 26.1.0 及以上，并列出特定故障和隔离条件。[5]

## 2. 集成边界与落地路径

![左侧为平台与运行时能力分工，右侧为 CCE 接入时控制、状态、请求、KV 传输、索引和存储路径](../assets/hcs-modelarts-mindie-motor/architecture.svg)

每组实例只指定一个副本数管理方。若 HCS 管理整组副本，先关闭同一范围内的第二套自动伸缩策略。若由 Motor 管理 P/D，平台只下发资源上限与服务目标，业务网关将请求交给 Coordinator，避免两层重复选择 P/D。以上属于建议设计，需验证平台是否允许委托管理。

| 接入方式 | 适用条件 | 验证重点与限制 |
|---|---|---|
| HCS 在线服务自定义镜像 | 可分别配置管理、P、D 角色的镜像、启动命令和网络 | 先测容器重建后的地址发现、探针及端口。容器内启动不保证具备 K8s 全部恢复功能 |
| 授权 CCE 集群部署 Motor | 客户允许管理指定命名空间，集群管理员已提供必要组件 | 核对 NPU 设备插件、MindCluster、RBAC、调度器和后端所需 CRD。仅在相应后端需要时引入 RBG、Volcano |
| 独立推理集群经网关接入 | 托管集群权限受限，客户可分配独立资源 | 验证网络、鉴权、流式响应、日志和配额。外部服务能否注册到 ModelArts 另行确认 |

以 2P1D 为例，若两个 P 实例各占一台、一个 D 实例跨两台，则共需四台推理节点。p0、p1 各一个容器，d0 的两个容器共享实例名，另配管理容器，启用池化时按后端部署存储服务。此为拓扑示例，不承诺异构设备间 KV 格式兼容。[2]

确需适配时，优先独立实现部署参数转换、资源映射、服务启停与状态同步、角色伸缩、指标采集和网关接入。将平台配置映射至 `user_config.json`、`env.json` 前先锁定 Motor 版本。若现网已使用 Motor 或具备等效能力，优先复用并验证引擎镜像和算子升级。

## 3. 客户现场核验

1. **确认软件基线。** 记录 HCS、ModelArts、CCE、MindCluster、驱动、CANN、推理引擎与镜像摘要，确认实际后端属于 Motor、MindIE MS 或其他实现。对照厂商支持清单、启动命令和配置，组件名只能提供线索。
2. **确认管理权限。** 核对租户命名空间、角色启动命令、Router 替换、控制器安装权限、服务创建与伸缩接口、指标导出及外部服务注册。平台使用 CCE 不代表租户有权操作其底层集群。
3. **确认数据通路。** 核对跨机通信、RDMA、共享内存、设备挂载及网络策略。按需核对主机内存、NVMe 和缓存后端。分别验证请求可达、P 到 D 的 KV 传输、跨实例缓存复用，三者不能互相替代。

在已授权命名空间中执行以下只读检查。若无权限，请平台管理员提供脱敏后的工作负载和组件清单。

```bash
NS=your-inference-namespace
kubectl -n "$NS" get deploy,sts,svc
kubectl -n "$NS" get pods -o custom-columns='POD:.metadata.name,OWNER:.metadata.ownerReferences[*].kind,IMAGES:.spec.containers[*].image'
kubectl api-resources | grep -Ei 'mindie|mindcluster|ascend|volcano|rolebased|roleinstance'
```

## 4. 验证方案与选型门槛

以 4P2D 为示例，在隔离测试环境比较现网和候选方案。固定同型号 NPU、模型权重、量化、引擎版本、并行度及请求回放。若同时更换引擎，应增加仅更换引擎的对照组。先约定客户的 P95 首 token 时延（TTFT）、每 token 时延（TPOT）、成功率和恢复时间目标。

| 场景 | 操作 | 验收证据 |
|---|---|---|
| 多轮 Agent | 回放相同长前缀与随机前缀，分别记录冷启动和预热结果 | 实例去向、命中 token、P95 TTFT、排队时间，排除单纯会话粘性的影响 |
| KV 池化 | 预热后将后续请求转至无本地缓存的实例 | 后端读取字节、命中 token、重算量与 TTFT，核对输出一致性 |
| 单角色伸缩 | 在容量允许时从 4P2D 调至 5P2D 再回退 | D 实例标识是否变化、在途请求失败率、P95 TPOT 和吞吐 |
| D 故障恢复 | 按客户批准的演练流程隔离一个测试 D 实例 | 熔断时间、恢复时间、失败及重复请求、已出首 token 的流式请求结果 |
| 资源受限恢复 | 单独验证符合厂商条件的 ScaleP2D 演练 | P 释放、D 恢复和容量回补事件。普通 Pod 重启不能证明硬件故障恢复有效 |

**决策规则**　现网达标即复用。若仅模型适配或算子性能不足，先优化 vLLM-Ascend 镜像。若瓶颈来自跨实例缓存、P/D 调度或故障恢复，且对照测试证明 Motor 能满足目标，再引入对应能力。若权限不足，优先验证独立集群与网关方案。上线前保留原服务和路由配置，按业务指标灰度切流，异常时回切原服务。

## 5. 官方资料与适用范围

1. [华为《ModelArts 6.8.0-HCS 产品介绍》](https://doc.hcs.huawei.com/zh-cn/modelarts/doc/download/pdf/modelarts-productdesc.pdf)（2025-03-30），见 2.3 模型部署及与云容器引擎的关系。
2. [Motor v3.2.0 容器内 PD 分离](https://mindie-motor.readthedocs.io/zh-cn/v3.2.0/user_guide/deployment/docker/container/pd_disaggregation_deployment/)，核对角色、容器数量和启动方式。
3. [Motor v3.2.0 部署概述](https://mindie-motor.readthedocs.io/zh-cn/v3.2.0/user_guide/deployment/)，核对云平台部署模式。
4. [Motor v3.1.0 K8s PD 分离](https://mindie-motor.readthedocs.io/zh-cn/v3.1.0/user_guide/deployment/k8s/pd_disaggregation_deployment/)，核对前缀亲和调度。
5. [Motor ScaleP2D 故障恢复](https://mindie-motor.readthedocs.io/zh-cn/stable/user_guide/features/fault_tolerance/scale_p2d/)，stable 滚动文档。
6. [Motor PD 分离能力与限制](https://mindie-motor.readthedocs.io/zh-cn/latest/user_guide/features/inference_scheduling/pd_disaggregation/)及 [K8s SGLang 部署依赖](https://mindie-motor.readthedocs.io/zh-cn/latest/user_guide/deployment/k8s/pd_disaggregation_sglang/)，latest 滚动文档，交付时按实际版本复核。
