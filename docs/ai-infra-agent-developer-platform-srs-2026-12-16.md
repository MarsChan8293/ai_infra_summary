# 团队级 AI Infra Agent 开发协作平台：软件需求规格说明书（SRS）

> 版本：V1.0 | 日期：2026-12-16 | 状态：研发需求基线（待评审）
> 产品暂定名称：AI Infra Developer Platform

## 1. 项目概述

### 1.1 背景与定位

研发团队的 vLLM、vLLM-Ascend、SGLang、DeepInfer 开发、模型适配、算子调优和性能测试工作大量运行在远程机器及容器中。个人 Coding Agent 缺乏团队级机器管理、Session 共享、容器生命周期、异构设备调度、飞书协作和统一审计能力。

本产品建设统一的 Agent 开发与协作平台，管理用户、团队、Agent、Session、Task、Workspace、Runtime、机器和算力资源。研发人员可通过 Web/桌面端或飞书发起任务，在指定或自动分配的机器/容器中执行，支持多人协同、人工接管、结果审查和审计。

本产品不是新的 Coding Agent，不替代 Claude Code、Codex、OpenCode 等 Agent 本体；它提供团队控制面、开发交互层和异构执行基础设施。

### 1.2 产品目标

1. 多人共享 N 台开发机器及 M 个 Agent Session。
2. 统一接入 Claude Code、Codex、OpenCode，预留 DSH 等 Harness Adapter。
3. 以 Docker/Kubernetes Workspace 为主要执行载体，兼容已有物理机和 SSH Runtime。
4. 支持 Ascend NPU、NVIDIA GPU、AMD/PPU 等异构设备登记、申请、隔离、调度和审计。
5. 支持轻量共享开发与性能测试独占两种资源模式。
6. 将飞书作为任务入口、通知和审批入口。
7. 为后续 Agent 自主研发、自动化 Benchmark、集群自优化和故障自愈提供基础。

### 1.3 参考项目及借鉴边界

| 项目 | 借鉴方向 | 不应直接假设 |
|---|---|---|
| Orca | IDE 式交互、远程 Workspace、Terminal、Session、Worktree | 多人并发输入仲裁和企业资源调度仍需验证 |
| Multica | Team、Agent Pool、Runtime/Daemon、Task、权限和飞书 | 机器注册不等于 GPU/NPU 拓扑感知调度 |
| OpenHands | Agent SDK、Runtime、Sandbox、容器化执行 | SDK/Sandbox 不等于完整团队控制面 |
| Paperclip | Agent 组织、Goal、审批、预算、自主任务治理 | 不承担底层开发工作区和设备调度 |
| Google Scion | Hub/Broker、控制面与执行面解耦、多执行后端 | 需按目标版本核验成熟度和许可 |
| AgentTeams | Kubernetes Controller、CRD、Manager/Worker 协作 | 需评估与本产品的职责边界 |

设计原则：借鉴成熟机制，避免整体拼装竞品；平台拥有稳定领域模型和 API，Agent、Runtime、Scheduler、设备资源通过 Adapter/Provider 接入。

## 2. 用户角色与业务场景

### 2.1 用户角色

| 角色 | 职责 | 权限范围 |
|---|---|---|
| 平台管理员 | 组织、用户、机器、集群、资源池、策略、审计 | 全局管理 |
| 团队负责人 | 团队、Agent Pool、任务、团队配额 | 团队管理 |
| 研发工程师 | 创建 Session、申请 Workspace、运行 Agent、提交结果 | 开发和任务操作 |
| 测试/性能工程师 | 申请独占设备、执行 Benchmark、发布报告 | 测试资源和报告 |
| 审核者 | 审查代码、结果、资源申请和高风险操作 | 审批/审核 |
| 观察者 | 查看任务、日志、指标和报告 | 只读 |

一个用户可以属于多个团队。资源、任务、Session、产物和审计数据必须具有明确组织/团队归属。

### 2.2 典型场景

1. 共享开发：多名工程师共享机器资源，各自拥有隔离 Workspace；Session 可授权团队成员查看或协同操作。
2. 指定机器：用户指定机器、资源池、硬件和镜像，平台创建 Workspace。
3. 自动分配：用户声明硬件、设备数量、显存/内存、软件栈和优先级，调度器选择符合约束的资源。
4. 性能测试独占：申请整机或设备组，排队等待；满足拓扑和 gang 条件后独占运行，结束或超时自动释放。
5. 飞书协作：群聊 @研发 Agent 创建任务或继续已有 Session，机器人回传状态、摘要、结果链接并支持审批。
6. 多 Agent 协作：拆解模型适配、算子开发、测试、Review 等子任务，支持并行执行和依赖关系。
7. 故障恢复：Agent、Pod、Daemon 或节点异常时保留可恢复状态和产物，按策略重试、迁移或转人工。
8. 私有化部署：支持企业内网、离线镜像仓库、配置管理和升级回滚。

## 3. 产品范围与版本

### 3.1 V1.0 MVP（必须交付）

- 组织、团队、用户、角色和 RBAC。
- 多机器/多 Runtime 注册、心跳、状态、标签和能力登记。
- Agent Adapter 框架，首批接入 Claude Code、Codex、OpenCode；DSH 优先评估，先确认接口和许可。
- Session 创建、停止、恢复、查看、授权共享；多人实时观察和受控协同输入。
- Workspace 生命周期；Kubernetes 为主执行路径，SSH/物理机为兼容路径。
- Docker 镜像、命令、环境变量、卷、端口、TTL 管理。
- 共享开发和独占测试两种资源模式。
- 指定 Runtime/节点和基础自动调度（硬件标签、空闲容量、队列、配额）。
- 任务队列、优先级、超时、取消、重试和状态跟踪。
- 飞书私聊/群聊、@Agent、任务创建、Session 关联、状态通知、结果链接和审批入口。
- 统一日志、事件、操作审计和基础 Prometheus 指标。
- 私有化部署、备份恢复、配置管理和升级机制。

### 3.2 V1.1 增强

- Kueue/Volcano 队列、配额、gang scheduling、优先级和抢占策略。
- HAMi 或厂商 Device Plugin 的 GPU/NPU 细粒度共享。
- 多机多卡拓扑感知调度、RDMA/NIC/NUMA 约束。
- Workspace 快照、休眠/唤醒、迁移和断点恢复。
- Agent 多角色工作流、任务依赖 DAG、人工审批门禁。
- GitHub/GitLab/CodeHub、PR Review 和 CI 事件触发。
- Token/资源用量统计和团队配额。

### 3.3 V2.0 规划

- 多集群统一管理和跨集群资源池。
- Agent 自主优化闭环：候选生成、正确性校验、Benchmark、结果比较、晋级/回滚。
- 集群资源预测、自动扩缩容、异常诊断与自愈。
- Agent 组织、长期目标、预算和自动化运营。
- 完整离线许可、供应链安全和企业合规能力。

### 3.4 首期非目标

- 不开发基础模型或替代 Coding Agent 本体。
- 不替代 Kubernetes、Volcano、Kueue、HAMi 的底层调度职责。
- 不承诺跨厂商 GPU/NPU 直接共享物理显存或 KV Cache；首期只做资源调度和执行环境管理。
- 不实现跨硬件二进制/算子自动转换。
- 不把普通飞书群聊共享等同于 Session 共享；Session 必须经过平台授权和控制权仲裁。
- 不将 MaaS 推理服务前端列为首期目标。

## 4. 总体逻辑架构

![AI Infra Developer Platform 逻辑架构](../assets/ai-infra-agent-developer-platform-srs/architecture.svg)


| 层级 | 核心模块 | 职责 |
|---|---|---|
| 交互入口 | Web、桌面端、飞书 Bot、CLI/API | 任务发起、Session 操作、通知、审批 |
| 团队控制面 | Organization、Team、RBAC、Agent Pool、Task、Policy、Audit | 身份、任务、权限、策略、审计 |
| Agent 编排层 | Agent Registry、Adapter、Workflow、Task DAG、Session Gateway | Agent 接入、执行编排、会话路由 |
| Workspace 控制层 | Workspace Controller、Runtime Registry、Image/Volume/Network | 开发环境生命周期 |
| 资源调度层 | Scheduler、Queue、Quota、Reservation、Placement | 机器、设备、拓扑和队列调度 |
| 执行层 | SSH Daemon、K8s Controller、Agent Runtime、Sandbox | 启动 Agent 和容器 |
| 基础设施层 | Kubernetes、Volcano/Kueue、HAMi、Device Plugin、Prometheus、对象存储 | 计算、存储、网络和观测 |

### 4.1 控制面与执行面

- 控制面维护组织、任务、Session 元数据、资源池、策略和期望状态，提供 API、Web 和飞书入口。
- 执行面部署在开发机或 Kubernetes 集群，负责创建 Workspace、启动 Agent、PTY/终端转发、日志采集和状态回报。
- 执行端优先主动建立到控制面的安全双向连接（WebSocket/gRPC，协议在架构评审冻结），避免开发节点开放公网入站端口。
- 长生命周期对象采用期望状态/实际状态模型；控制面下发期望状态，执行端回报实际状态，Controller 负责 reconcile。

## 5. 功能需求规格

优先级：P0 首期必须；P1 重要增强；P2 后续规划。

### 5.1 组织、用户与权限

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| IAM-001 | 组织、团队、用户和多团队成员关系 | P0 | 用户可属于多个团队，资源归属明确 |
| IAM-002 | 管理员、负责人、研发、测试、审核、只读角色 | P0 | UI/API 权限一致 |
| IAM-003 | 团队级 Agent、机器、资源池和 Session 授权 | P0 | 未授权用户无法访问 |
| IAM-004 | Session 查看、控制、输入、转让、撤销权限分离 | P0 | 分享可过期、撤销并审计 |
| IAM-005 | SSO/OIDC/LDAP | P1 | 可配置企业身份源 |
| IAM-006 | 飞书身份与平台用户绑定 | P0 | 绑定后仍执行平台 RBAC 校验 |

### 5.2 Agent 管理与 Adapter

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| AGT-001 | Agent Registry：名称、版本、CLI、能力、启动参数、运行要求 | P0 | 可新增、禁用和升级类型 |
| AGT-002 | 统一 Adapter：启动、输入、事件、取消、恢复、健康检查 | P0 | 契约和错误码统一 |
| AGT-003 | Claude Code、Codex、OpenCode | P0 | 在受支持镜像完成 E2E |
| AGT-004 | DSH Adapter | P1 | 先验证接口、Session 生命周期和许可 |
| AGT-005 | 配置模板、环境变量、模型端点、MCP/Skill | P0 | Secret 不进入普通日志和 Git |
| AGT-006 | Agent 并发上限、团队配额和机器限制 | P0 | 超限排队或明确拒绝 |
| AGT-007 | 多 Agent 工作流和任务依赖 | P1 | 可查看 DAG、失败节点和重试 |

### 5.3 Session 与多人协作

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| SES-001 | 创建、列表、搜索、停止、归档 Session | P0 | 生命周期完整 |
| SES-002 | Session 绑定 Team、Workspace、Agent、Runtime、Owner | P0 | 关联可查询 |
| SES-003 | 多用户共享同一 Session | P0 | 授权成员实时查看同一事件流 |
| SES-004 | 控制权仲裁 | P0 | 只读、请求控制、授予/释放；默认单写者 |
| SES-005 | 终端和 Agent 输入输出实时同步 | P0 | 多客户端视图一致 |
| SES-006 | Session 断线恢复 | P0 | 客户端断开不终止远端 Agent |
| SES-007 | 输入历史、事件序号和幂等 ID | P0 | 重连不重复输入，事件可排序 |
| SES-008 | 控制权转让、锁定和超时释放 | P1 | Owner 离线可按策略转让 |
| SES-009 | Session Fork/Clone | P2 | 从现有工作区创建独立分支 |

多人 Session 必须区分共享观察和共享控制。V1 默认单写者、多观察者，避免多个用户同时向同一 PTY/Agent 输入造成命令交错。后续再评估协同编辑或多控制者仲裁。

### 5.4 Workspace 与容器环境

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| WSP-001 | Workspace Create/Start/Stop/Restart/Delete | P0 | 状态机和操作幂等 |
| WSP-002 | 指定机器/Runtime 创建 Workspace | P0 | 可指定节点、资源池和镜像 |
| WSP-003 | Docker 镜像、命令、环境变量、卷、端口 | P0 | 配置可模板化 |
| WSP-004 | Kubernetes Pod/Job Workspace | P0 | 创建、监控、删除和清理 |
| WSP-005 | 持久化工作目录和 Git Worktree | P0 | Pod 重建后代码和产物保留 |
| WSP-006 | TTL、自动回收和闲置策略 | P0 | 到期告警、宽限期、回收可配置 |
| WSP-007 | 开发镜像模板与版本管理 | P0 | vLLM、vLLM-Ascend、SGLang 镜像可配置 |
| WSP-008 | SSH/物理机 Runtime | P0 | 兼容现有裸机开发环境 |
| WSP-009 | 快照、休眠/唤醒 | P1 | 状态和持久卷一致性可验证 |
| WSP-010 | 网络策略、端口代理和文件传输 | P0 | 按团队和 Workspace 隔离 |

Workspace 与 Agent Session 分离建模：一个 Workspace 可承载多个 Session；Session 生命周期不应绑定单一 Web 客户端。

### 5.5 机器、资源池与异构设备

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| RES-001 | Runtime/Node 注册、心跳、健康状态和标签 | P0 | 离线节点不接收新任务 |
| RES-002 | 集群、资源池和节点分组 | P0 | 资源归属清晰 |
| RES-003 | 设备登记：厂商、型号、数量、显存、驱动、Runtime | P0 | 展示可用/已分配/故障 |
| RES-004 | Ascend、NVIDIA、AMD/PPU 资源抽象 | P0 | 厂商插件化，核心调度器不写死厂商名 |
| RES-005 | 按设备数、显存、节点、标签和软件栈申请 | P0 | 约束可表达 |
| RES-006 | 共享开发模式 | P0 | 按策略共享 CPU/GPU/NPU，展示配额和占用 |
| RES-007 | 独占性能测试模式 | P0 | 租约期间禁止冲突分配 |
| RES-008 | 队列、优先级、配额和并发上限 | P0 | 不满足条件时排队 |
| RES-009 | Volcano/Kueue 适配 | P1 | 队列及 gang scheduling |
| RES-010 | HAMi/Device Plugin 适配 | P1 | 共享粒度和厂商限制明确 |
| RES-011 | 拓扑约束：卡间互联、NUMA、NIC/RDMA、机架/节点 | P1 | 约束可表达和验证 |
| RES-012 | 多机多卡 gang placement | P1 | 整体申请，避免半分配 |
| RES-013 | 资源预约、租约、超时回收和强制释放 | P0 | 全程审计、告警 |
| RES-014 | 多集群统一资源目录 | P2 | 集群隔离和跨集群策略 |

平台统一资源描述和调度接口，但不假设所有设备支持相同的共享、切分、P2P、RDMA 或拓扑能力。设备 Provider 必须声明能力和限制。

### 5.6 任务与工作流

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| TSK-001 | 任务描述、负责人、团队、优先级、截止时间 | P0 | 字段完整 |
| TSK-002 | 任务绑定 Agent、Session、Workspace、Runtime | P0 | 全链路追溯 |
| TSK-003 | 任务队列、排队原因和资源条件 | P0 | 用户可理解排队原因 |
| TSK-004 | 取消、超时、重试、暂停和恢复 | P0 | 状态转换合法、幂等 |
| TSK-005 | 子任务、依赖关系、并行 Fan-out | P1 | DAG 可视化 |
| TSK-006 | 人工审批节点 | P1 | 高风险动作未批准不得执行 |
| TSK-007 | 日志、代码 Diff、Benchmark、报告、附件 | P0 | 产物持久化并鉴权 |
| TSK-008 | 模型适配、算子调优、性能测试任务模板 | P1 | 流程可复用 |

### 5.7 飞书集成（一级交互入口）

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| LARK-001 | 飞书企业自建应用 Bot | P0 | 可配置应用凭据 |
| LARK-002 | WebSocket 长连接接收事件 | P0 | 内网无需公网 Webhook，断线重连 |
| LARK-003 | 私聊、群聊和 @Agent | P0 | 可选择 Agent/团队 |
| LARK-004 | 飞书身份与平台用户绑定 | P0 | 未绑定/无权限用户拒绝执行 |
| LARK-005 | 从飞书消息创建任务 | P0 | 可指定任务类型、优先级、资源池 |
| LARK-006 | 继续已有 Session | P0 | 明确关联 Session，避免误建新会话 |
| LARK-007 | 回传状态、摘要、错误、日志和产物链接 | P0 | 消息/线程更新 |
| LARK-008 | 启动、独占资源、删除、发布等审批卡片 | P1 | 审批人、结果、时间可审计 |
| LARK-009 | 图片、文件、代码和报告附件 | P1 | 类型、大小和访问权限限制 |
| LARK-010 | 一个 Bot 路由多个 Agent，或按群配置默认 Agent | P1 | 路由规则可管理 |
| LARK-011 | 飞书群话题/线程与 Session 映射 | P1 | 上下文隔离，避免串话 |
| LARK-012 | 最小权限、凭据轮换 | P0 | Secret 不进入仓库和日志 |

典型交互：
- @模型适配Agent 检查 vLLM-Ascend 最近提交并分析 950PR 适配影响。
- @性能测试Agent 在 Ascend-950PR 资源池申请 8 卡独占并执行 Benchmark。
- @算子优化Agent 继续指定 Session，分析当前 PR 的性能回退。

飞书身份只用于身份映射，最终授权必须由平台 RBAC 决定。群成员身份不能自动获得机器或 Session 权限。

### 5.8 可观测性、审计和安全

| ID | 需求 | 优先级 | 验收要点 |
|---|---|---|---|
| OBS-001 | Agent、Workspace、Daemon、调度事件统一采集 | P0 | 按 Task/Session/Node 查询 |
| OBS-002 | CPU、内存、GPU/NPU、显存、存储、网络指标 | P0 | 按团队、用户、任务聚合 |
| OBS-003 | Token/模型调用量和费用（可获取时） | P1 | 不支持的 Provider 显示未知 |
| AUD-001 | 用户操作、权限变化、资源分配、审批审计 | P0 | 操作人、时间、对象、结果 |
| SEC-001 | Secret 加密存储并按需注入 | P0 | 日志、事件和产物脱敏 |
| SEC-002 | Workspace 网络和文件访问隔离 | P0 | 默认最小权限 |
| SEC-003 | 非特权容器、Capabilities 和镜像来源策略 | P0 | 高权限例外审批 |
| SEC-004 | Session 分享鉴权、有效期和撤销 | P0 | 禁止匿名访问 |
| SEC-005 | 高风险命令、资源删除、生产操作确认 | P1 | 策略可配置 |
| SEC-006 | 离线安装、镜像签名/扫描、SBOM | P1 | 版本和来源可审计 |

## 6. 核心数据模型

| 对象 | 关键字段 | 说明 |
|---|---|---|
| Organization | id、name、policy | 企业组织 |
| Team | id、organization_id、quota | 团队 |
| User | id、identity、status | 用户 |
| Membership | user_id、team_id、role | 团队成员关系 |
| AgentDefinition | id、provider、version、capabilities | Agent 类型定义 |
| AgentInstance | id、team_id、definition_id、config_ref | 可分配 Agent 实例 |
| Runtime | id、type、endpoint、health、capabilities | SSH/Daemon/K8s 执行端 |
| Cluster | id、provider、region、status | K8s 集群 |
| ResourcePool | id、cluster_id、hardware_profile、quota | 资源池 |
| Node | id、runtime_id、labels、capacity、allocatable | 机器节点 |
| Device | id、vendor、model、memory、health、sharing_mode | GPU/NPU |
| Workspace | id、runtime_id、image、volume、resource_request、state | 开发环境 |
| Session | id、workspace_id、agent_instance_id、owner_id、state | Agent 会话 |
| SessionMember | session_id、user_id、permission | Session 共享成员 |
| Task | id、team_id、creator_id、assignee、priority、state | 研发任务 |
| Run | id、task_id、session_id、runtime_id、attempt | 一次执行尝试 |
| Reservation | id、resource_request、lease、state | 资源预约/租约 |
| Artifact | id、run_id、type、uri、checksum | 日志、Diff、报告 |
| AuditEvent | actor、action、resource、timestamp、result | 审计事件 |
| Integration | id、type、secret_ref、config | 飞书/GitHub 等集成 |

关系约束：
- Team 拥有 Agent Pool、任务、配额和资源访问策略。
- Workspace 是计算和文件系统隔离边界。
- Session 绑定 Workspace 和 Agent，但生命周期独立。
- Task 可关联多个 Run；Run 可产生多个 Artifact。
- SessionMember 权限与 Team RBAC 叠加，取更严格者。
- Reservation/Lease 使用唯一租约和 fencing token，避免设备重复分配。

## 7. 状态机和关键流程

### 7.1 Workspace

Pending → Provisioning → Ready → Busy → Idle → Stopping → Stopped。

异常状态：Failed、Lost、Deleting。删除时按策略保留或清理持久卷。

### 7.2 Session

Created → Starting → Running ↔ WaitingInput → Completed。

异常状态：Failed、Interrupted、Recovering、Archived。客户端离线不代表 Session 终止。

### 7.3 Task/Run

Draft → Queued → Scheduled → Running → AwaitingApproval → Succeeded。

异常状态：Failed、Cancelled、TimedOut、Retrying。Task 是业务任务，Run 是一次执行尝试，不能混用同一个状态对象。

### 7.4 独占资源流程

1. 用户声明设备厂商/型号/数量、节点数、拓扑、镜像、软件栈和时长。
2. Scheduler 校验资源池配额、设备能力和拓扑约束。
3. 资源不足则排队并返回明确原因。
4. 满足条件时原子创建 Reservation/Lease。
5. 创建 Workspace/Pod，注入设备、网络和环境。
6. 执行结束、取消或超时后释放租约。
7. 记录资源占用和审计事件。

### 7.5 飞书任务流程

1. Bot 接收私聊/群聊事件并校验来源和租户。
2. 映射飞书身份到平台 User，校验 Team 和 Agent 权限。
3. 解析任务意图；独占资源、删除、发布等高风险动作必须二次确认。
4. Task Service 创建 Task；Scheduler 选择 Runtime/Workspace。
5. Agent Adapter 启动 Session 并推送事件。
6. 飞书线程更新状态；长输出以摘要和受控链接呈现。
7. 完成后保存 Artifact，通知发起人和授权成员。

## 8. API 与协议要求

首期提供版本化 REST API；实时交互采用 WebSocket 或 gRPC Stream，具体协议在架构设计阶段冻结。

建议路径：
- /api/v1/organizations
- /api/v1/teams
- /api/v1/agents
- /api/v1/runtimes
- /api/v1/clusters
- /api/v1/resource-pools
- /api/v1/workspaces
- /api/v1/sessions
- /api/v1/sessions/{id}/members
- /api/v1/tasks
- /api/v1/runs
- /api/v1/reservations
- /api/v1/artifacts
- /api/v1/integrations/feishu

要求：
- 幂等键、分页、过滤、统一错误码和请求追踪 ID。
- 所有写操作校验组织/团队权限。
- 实时事件包含 event_id、sequence、timestamp、session_id/run_id 和 payload version。
- Daemon 命令带过期时间、幂等 ID 和目标 Runtime，拒绝过期或重复命令。
- Secret 只通过 Secret Reference 传递，不在 API 响应中回显。

## 9. 非功能需求

| 类别 | 要求 |
|---|---|
| 可用性 | 控制面故障不应导致已运行 Agent 立即退出；执行端短时断连可继续运行 |
| 可恢复性 | Daemon 重连同步状态；Session 事件从最后确认序号续传 |
| 扩展性 | 控制面无状态服务可水平扩展；Runtime/Daemon 按节点扩展 |
| 多租户 | API、数据库、对象存储、日志和资源分配均校验租户边界 |
| 安全 | TLS、Secret 加密、最小权限、审计、镜像策略 |
| 可观测性 | OpenTelemetry Trace、Prometheus Metrics、结构化日志 |
| 可维护性 | Adapter、Scheduler、Device Provider、Storage 接口化 |
| 可移植性 | 企业内网 Kubernetes 和裸机 Runtime；不依赖单一云厂商 |
| 国际化 | 首期中文界面，API/日志使用稳定英文标识 |
| 离线部署 | 离线镜像包、Chart、配置模板、升级/回滚说明 |

建议首轮性能验收基线（POC 后冻结，非现有系统指标）：
- 普通控制 API P95 < 500 ms，不含外部 Kubernetes 创建耗时。
- 同一内网 Session 事件端到端 P95 < 500 ms，不含模型生成时间。
- Runtime 心跳和控制面状态延迟目标 < 15 秒。
- 控制面支持至少 500 个注册 Runtime、1,000 个并发 Session 元数据对象；活跃 PTY/Agent 并发按硬件压测确定。
- 飞书事件去重、重试和限流，飞书短时不可用不丢失平台任务。

## 10. 测试与验收标准

### 10.1 功能验收

1. 至少 3 名用户、2 个团队，按 RBAC 访问资源。
2. 至少 5 台 Runtime 注册，包含不同硬件标签；离线节点不再接收新任务。
3. 至少 3 种 Agent Adapter 完成启动、交互、取消、事件回传和结果归档。
4. 同一 Session 至少 3 个客户端同时观察；单写者控制权切换正确，重复事件不造成重复输入。
5. 创建 Docker/Kubernetes Workspace，支持卷持久化、端口访问、停止、重启和 TTL 回收。
6. 共享开发任务按资源配额使用设备；独占测试任务可排队、原子申请和释放设备。
7. 飞书群聊 @Agent 创建任务，私聊继续 Session；无权限用户不能创建或控制任务。
8. 飞书回传状态、失败摘要、日志/产物链接；飞书断连恢复后状态一致。
9. 关键操作均有审计记录；Secret 不出现在日志、事件和产物。
10. 控制面重启、Daemon 断连、Pod 删除、节点故障时，状态机可恢复或明确进入人工处理状态。

### 10.2 异构资源验收矩阵

首期至少选择 Ascend、NVIDIA 两类资源完成端到端流程；AMD/PPU 首期完成设备模型和 Provider 扩展设计，硬件到位后验收。

| 场景 | 验收内容 |
|---|---|
| NVIDIA 单机开发 | 申请设备、创建容器、Agent 执行、释放 |
| Ascend 单机开发 | NPU 发现、容器设备注入、CANN 环境和权限 |
| 混合资源池 | 同一控制面展示不同厂商资源，调度不混淆 |
| 共享开发 | 多 Workspace 按配额共享设备，隔离策略有效 |
| 独占测试 | 多卡/多节点资源原子申请、排队、释放 |
| 节点失联 | 停止新分配，已有 Run 标记和恢复策略 |
| 拓扑约束 | 对支持拓扑的设备验证卡间互联和 NIC 选择 |

## 11. 研发实施计划

按 2 周一个 Sprint 规划；实际投入和日历工期由团队规模及 POC 结果确定。

| 阶段 | 工作内容 | 交付物 |
|---|---|---|
| Sprint 0 | 技术选型、Adapter 契约、领域模型、威胁建模 | 架构设计、接口规范、POC 计划 |
| Sprint 1 | IAM、Team、Agent Registry、Runtime Daemon | 用户/团队、机器注册和心跳 |
| Sprint 2 | Session Gateway、事件流、共享控制权 | 多人 Session Demo |
| Sprint 3 | Workspace Controller、Docker/SSH Runtime | 可用开发 Workspace |
| Sprint 4 | K8s Workspace、资源池、基础 Scheduler | K8s 创建与资源申请 |
| Sprint 5 | 飞书 Bot、身份绑定、任务创建和通知 | 飞书闭环 Demo |
| Sprint 6 | 共享/独占策略、审计、监控、故障恢复 | MVP 候选版本 |
| Sprint 7 | Ascend/NVIDIA E2E、安全和压力测试 | V1.0 验收报告 |

### 11.1 技术选型建议

| 领域 | 建议 | 原因/边界 |
|---|---|---|
| 控制面后端 | Go | 控制器、Daemon、并发任务和 K8s 生态 |
| Web 前端 | React/Next.js | 工作台、看板和实时界面 |
| 桌面端 | V1 暂缓，后续 Electron/Tauri | 优先验证 Web + Terminal |
| 主数据库 | PostgreSQL | 组织、任务、Session 元数据、审计 |
| 实时通信 | WebSocket/gRPC Stream | Session 输入输出和事件 |
| 事件/队列 | 初期 PostgreSQL Outbox + Worker；规模增长后评估 NATS | 控制首期复杂度 |
| 执行端 | Go Daemon + Kubernetes Controller | 统一物理机和 K8s |
| Agent 接入 | Adapter + ACP/CLI/API | 避免绑定单一 Agent 协议 |
| 容器执行 | Kubernetes Pod/Job | Docker 作为单机兼容路径 |
| 调度 | 按场景选择 Kueue/Volcano | 不重复实现完整批调度器 |
| 设备资源 | NVIDIA/Ascend Device Plugin、HAMi 等 | 依据设备实际能力 |
| 观测 | Prometheus + OpenTelemetry | 指标、日志和 Trace 关联 |
| 飞书 | 飞书开放平台 Bot + WebSocket 长连接 | 最小权限、身份映射、事件去重 |

## 12. 风险与待决策事项

| 风险/问题 | 影响 | 处理要求 |
|---|---|---|
| Agent CLI 交互协议差异 | Adapter 复杂度和稳定性 | 冻结最小公共接口，保留 Provider 扩展 |
| Session 多人输入竞争 | 命令错乱、误操作 | V1 单写者、多观察者，控制权租约 |
| GPU/NPU 共享能力不一致 | 调度错误或资源超卖 | Device Capability Profile，按厂商声明能力 |
| K8s 调度器职责重叠 | 资源死锁、重复调度 | 明确平台 Scheduler 与 Kueue/Volcano 分工 |
| 飞书事件重复/乱序 | 重复任务、消息串会话 | event_id 去重、线程映射、幂等创建 |
| Agent 任意命令执行 | 代码、凭据和基础设施风险 | Sandbox、网络策略、审批、审计 |
| Runtime 离线 | Session 状态不一致 | 心跳、租约、事件续传、人工恢复 |
| 开源组件许可 | 商业交付风险 | 逐版本核查 License、依赖和插件许可 |
| 多集群与多硬件规模 | 控制面复杂度 | V1 单控制面、有限集群；V2 扩展 |

研发启动前必须确认：
1. V1 是否以 Kubernetes 为主执行环境，SSH 为兼容执行环境。
2. Session 是否采用默认单写者、多观察者（本 SRS 推荐是）。
3. 首期 Agent 具体版本、认证方式及可自动化交互能力。
4. 首期目标硬件与设备插件版本（建议至少 Ascend + NVIDIA）。
5. 飞书应用管理员、权限范围、网络和测试租户。
6. Kueue 与 Volcano 首期选择及 gang scheduling 需求。
7. 独占测试资源粒度：单卡、整机、多机卡组及抢占策略。
8. 代码仓库、镜像仓库、对象存储和密钥管理的企业标准。

## 13. 需求追踪与交付清单

每个需求 ID 必须关联设计文档/API、代码模块、配置项、单元/集成/验收用例、版本记录及未实现限制。

V1.0 交付物：
1. Web 管理与开发工作台。
2. 控制面服务和数据库迁移。
3. Runtime/Daemon 安装包。
4. Claude Code、Codex、OpenCode Agent Adapter。
5. Kubernetes Workspace Controller/部署 Chart。
6. 飞书 Bot 集成。
7. 设备资源适配和共享/独占策略。
8. 监控、日志、审计和备份。
9. 离线安装包、升级/回滚文档。
10. 功能验收报告及 Ascend/NVIDIA POC 记录。

## 附录 A：关键概念

- Agent：执行推理/代码操作的智能体程序或 CLI，不等同于模型。
- Agent Definition：Agent 类型、版本、启动方式、能力和配置模板。
- Agent Instance：可被团队分配和运行的 Agent 配置实例。
- Session：一次连续的人机/Agent 交互上下文。
- Workspace：代码、文件系统、工具链和计算资源组成的隔离开发环境。
- Runtime：执行 Agent/Workspace 的物理机 Daemon、容器或 K8s 后端。
- Task：用户希望完成的业务工作。
- Run：Task 的一次具体执行尝试。
- Resource Pool：一组可按策略分配的机器和设备资源。
- Reservation/Lease：对设备或节点资源的有期限独占占用。
- Feishu Thread Mapping：飞书群/话题/消息与平台 Task/Session 的关联，不直接等同 Session。

## 附录 B：参考项目与资料

- Orca：https://github.com/stablyai/orca
- Multica：https://github.com/multica-ai/multica
- OpenHands：https://github.com/OpenHands/OpenHands
- OpenHands Software Agent SDK：https://github.com/OpenHands/software-agent-sdk
- Kubernetes Agent Sandbox：https://github.com/kubernetes-sigs/agent-sandbox
- Paperclip：https://github.com/paperclipai/paperclip
- Google Scion：https://github.com/GoogleCloudPlatform/scion
- AgentTeams：https://github.com/agentscope-ai/AgentTeams
- Kueue：https://kueue.sigs.k8s.io/
- Volcano：https://volcano.sh/
- HAMi：https://github.com/Project-HAMi/HAMi
- 飞书开放平台：https://open.feishu.cn/

> 本文是研发评审需求基线。参考项目能力仅用于选型，不代表其能力已集成到本产品。依赖第三方版本、企业网络、硬件插件或商业许可的能力，须在技术设计和 PoC 阶段再次确认。
