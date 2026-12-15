# DeepInfer KV Cache Offload：GitHub 适配生态与工程可行性

> **研究快照：2026-12-15。** 以 DeepSeek 官方 `deepseek-ai/DeepInfer` 为目标引擎；核对 GitHub 仓库、PR 元数据、公开代码和官方部署 Q&A。本文区分已存在的代码、Draft 设计、独立原型和未找到的集成证据。未在目标硬件上运行模型或复现性能。

## 1. 决策结论

截至本次检索，社区里**最接近真实 DeepInfer KV Cache 适配的是 LMCache PR #6245**，但它仍是 Draft，未合入 LMCache 主线，也没有 DeepInfer 端到端模型测试。另有一个独立的 DeepInfer KV Store MVP，完成了本地存储、事务恢复和 CPU/CUDA Tensor Bridge 原型，但没有接入真实 DeepInfer 引擎。

| 结论 | 证据状态 | 对工程决策的含义 |
|---|---|---|
| LMCache 有 DeepInfer MP Connector 实现 | **Draft 代码**：PR #6245，10 个文件，约 2,304 additions / 6 deletions；base 为 LMCache `dev` | 最值得复用和跟踪，但不能视为已发布或可直接生产使用 |
| LMCache 早期 Snapshot 原型 | **Closed / 未合入**：PR #5909 | 仅作为演进历史；后续方案转向 MP Connector |
| 独立 KV Store MVP | **可运行原型**：项目 README 声称 55 项测试通过，包含本地文件后端和 CUDA 往返 | 适合参考存储契约、事务、校验和故障恢复；不是引擎集成 |
| Mooncake / MemCache / Phoenix / MFlashKV | 本次公开仓库和 PR 检索**未找到可验证的 DeepInfer 专用 Connector / Adapter** | 可复用其存储或 I/O 技术，但不能写成“已经适配 DeepInfer” |
| DeepInfer 官方完整 KV Cache 系统 | 官方 Q&A 明确表示 KV 管理与负载均衡代码和内部基础设施紧耦合，尚未完整开源 | 社区 Connector 需要补齐引擎接口、缓存 ABI、存储后端与调度闭环 |

**总判断：目前有可研究的适配代码，没有可确认的生产级 DeepInfer KV Offload 方案。** 尤其需要区分 Prefix KV 持久化/复用与 Decode 期间的 Active KV 动态换出：本次找到的实现主要解决前者，未证明后者。

## 2. 先明确“KV Cache Offload”的范围

### 2.1 两类不同能力

| 能力 | Prefix KV 持久化与复用 | Active KV Offload |
|---|---|---|
| 目标 | 已完成的 Prefix KV 写入外部介质，后续相同前缀命中后恢复，减少重复 Prefill | Decode 过程中把仍然活跃的 KV Block 从 HBM 换出，后续按需换入 |
| 主要触发 | 请求结束、Prefix Chunk 完成、后台写回 | HBM 压力、容量策略、访问预测或逐层执行窗口 |
| 关键组件 | Prefix Hash、Lookup、Block 映射、异步 Store/Retrieve、版本校验 | 额外需要活跃 Block 所有权、Pin/Unpin、抢占/恢复、Attention 同步、带宽与尾延迟控制 |
| 对引擎侵入 | 需要 Scheduler 与 Worker 的 Cache Connector | 通常更深，需要 Block Allocator、Attention 执行与调度协同 |
| 本次证据 | LMCache #6245 有 Draft 实现 | 未找到真实 DeepInfer 端到端实现 |

如果目标是先提升多轮 Agent / 长上下文 Prefix 复用率，应先做 Prefix KV Persist / Restore；不要把它宣传为已经实现 Decode Active KV Swap。

### 2.2 DeepSeek 官方生产架构提供的参考

官方 [DeepInfer README](https://github.com/deepseek-ai/DeepInfer) 与 [Inference Deployment Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md) 给出了重要边界：

- DeepInfer 公开的是推理引擎；官方说明 KV Cache 管理和负载均衡与内部基础设施紧耦合，相关代码尚未完整开源。
- 官方架构中的 Prefix Check 由 Entrypoint 对本地 `kvcache-store` 执行元数据 Hash-Chain Prefix Match；命中长度需要在路由前确定。
- Fetch KV 在独立进程异步执行，从 3FS 读取到 Host Shared Memory。
- Swap-in 在 Engine 进程内的线程执行，目标是让逐层 H2D 与 Forward 计算重叠；官方描述使用 GDR/RDMA NIC 处理细粒度 KV Block 搬运，以避免占用 SM。
- Decode 持久化采用 Write-Back；官方 Q&A 表示写失败不向 Engine 报告，但读时严格验证数据正确性。
- Cache 复用兼容性由部署配置、模型权重、用户组等条件约束；模型权重、Block 字节布局、Tokenizer 或改变 KV 值的框架变更都会阻止旧 Cache 复用。
- 官方 Q&A 披露 3FS 使用 10+2 Erasure Coding，逻辑容量约 14.4 TB/GPU；这是其生产部署规模信息，不是普通客户部署建议。

因此，社区适配至少要解决 **KV 数据 + Runtime State + Prefix 元数据 + 版本兼容 + 异步传输 + 失败回退**，不能只把若干 GPU Tensor 复制到 CPU。

## 3. 社区项目逐项调查

### 3.1 LMCache PR #6245：当前最有价值的 DeepInfer Connector

**项目与状态**

- 仓库：[LMCache/LMCache](https://github.com/LMCache/LMCache)
- PR：[ #6245 — [Draft][DeepInfer] Support DeepInfer](https://github.com/LMCache/LMCache/pull/6245)
- 作者：`chunxiaozheng`
- 创建：2026-11-02；最后更新：2026-11-09（本次核对时）
- 状态：Open + Draft，`merged=false`；目标分支为 LMCache `dev`
- 变更规模：10 个文件，约 2,304 additions / 6 deletions
- PR 描述明确写明：当前仅为 Draft，后续仍需更新和测试。

**代码范围**

| 文件 | 作用 |
|---|---|
| `docs/design/integration/deepinfer/lmcache-mp-client.md` | 适配边界、架构、配置示例与运行约束 |
| `lmcache/integration/deepinfer/lmcache_mp_connector.py` | DeepInfer Scheduler / Worker 侧 Connector |
| `lmcache/integration/deepinfer/multi_process_adapter.py` | DeepInfer 专用 MP Scheduler / Worker Adapter |
| `lmcache/v1/gpu_connector/kv_format/detectors/deepinfer.py` | DeepInfer KV 格式识别 |
| `lmcache/v1/platform/devices/cuda/ipc_wrapper.py` | 针对 DeepInfer `cuMemAlloc` 的 CUDA IPC 路径 |
| `tests/v1/test_deepinfer_lmcache_mp_connector.py` | Connector 测试 |
| `tests/v1/test_deepinfer_mp_adapter.py` | MP Adapter 测试 |
| `tests/v1/platform/devices/cuda/test_cuda_ipc_wrapper.py` | CUDA IPC Wrapper 测试 |

**实现机制**

1. **Scheduler / Worker 双角色 Connector。** Scheduler 侧负责 Prefix Lookup、命中长度与请求生命周期；Worker 侧注册真实 Cache Tensor，并发起 Store / Retrieve。
2. **CA / ICA Cache 映射。** 将本地拥有的 `ica_cache`、`ca_cache` 注册为完整 Attention Engine Group，共用 DeepInfer Block ID；通过 Tensor Identity 对共享 Layer Alias 去重。
3. **Runtime State 独立分组。** 建立有界 GPU Snapshot Pool，将 Runtime State 注册为 Recurrent Group。历史 Chunk 使用 Null Block ID，只有最后一个 Chunk 指向该次传输持有的不可变 State Snapshot。
4. **完整恢复闭包。** Prefix 只有在完整 CA/ICA 数据和对应 Endpoint State Snapshot 均可恢复时才算有效；不能只恢复 Attention KV 而丢失循环状态。
5. **保存状态的范围。** Draft 文档描述的完整传输格式包含 stored SWA、YoCO consumer SWA 和 canonical boundary compression state；不是简单搬运 ring-buffer 当前行，也不同于更小的持久化磁盘状态格式。
6. **异步 Store。** Worker 先在 Model Stream 上把可变 Runtime State 复制到空闲 GPU Snapshot Slot；Transfer Event 排序 D2H；Store Future 完成前不释放 Slot。这样后续 Decode 可继续更新实时状态。
7. **Block Pin。** 对仍被异步 Store 引用的 CA/ICA Block 执行 Pin；Worker 本地 D2H 队列完成后报告 `finished_sending`，Scheduler 等相关 Context Parallel Rank 全部完成后再释放 Pin。
8. **异步 Retrieve。** Scheduler 先查询最长可恢复、Chunk 对齐的 Prefix；Worker 异步取回 CA/ICA Page 与 Endpoint State Snapshot，完成后调用引擎恢复接口。
9. **失败回退。** Adapter 在服务端不健康时可跳过 Store；Retrieve 未提交或失败时将 Load 标记为失败，由 Scheduler 使用已分配 Block 重新计算，而不是消费不完整缓存。

**Draft 文档给出的配置示例**

以下是 PR 自己的设计示例，不是当前官方 DeepInfer main 已确认支持的配置：

```python
kv_transfer_config = {
    "connector": "LMCacheMPConnector",
    "connector_module_path": (
        "lmcache.integration.deepinfer.lmcache_mp_connector"
    ),
    "server_url": "tcp://127.0.0.1:5555",
    "transfer_mode": "lmcache_driven",
    "isolated_ipc": True,
    "mq_timeout": 300.0,
    "max_inflight_loads": 1,
    "state_snapshot_pool_size": 4,
}
```

配套 MP Server 需要 `--separate-object-groups`；由于 DeepInfer KV Pool 使用 `cuMemAlloc` 而非 PyTorch Caching Allocator，Connector 需要 `isolated_ipc=True`，MP Server 也要使用 `--isolated-ipc`。两端必须一致。文档建议 Server Chunk Size 为正数且是 DeepInfer Block Size 的整数倍；当前模型按 128 Token Block 配置时，可先用 128 Token Chunk。

**关键限制**

- 这是 LMCache 的 MP Connector，不是已经证明的 LMCache SSD / 3FS 生产部署。具体 Storage Backend、容量策略、远端持久化和故障域必须单独验证。
- Draft 依赖 CUDA Raw IPC 与 CUDA Event IPC；不能直接等同于 CANN / Ascend 的跨进程内存共享、Event 和异步拷贝实现。
- PR 中存在 Connector / Adapter 单测，但没有看到 DeepSeek V4.1 Flash 完整 E2E、冷缓存/热缓存正确性、P99 TTFT/TPOT 或吞吐结果。
- PR 未合入且目标为 LMCache `dev`；不能把它当作 LMCache 稳定版已经支持 DeepInfer。

### 3.2 LMCache PR #5909：早期 Snapshot 方案

[PR #5909](https://github.com/LMCache/LMCache/pull/5909) 是更早的 DeepInfer Prefix Snapshot 原型：

- 尝试以 `DeepInferSnapshotCache` 封装 Prefix 与 State Row；
- 借用 LMCache LocalCPUBackend；
- 重点处理物理 Block Table 变化后的恢复映射；
- 没有后续 MP Connector 的 Scheduler / Worker 生命周期和完整异步传输设计。

当前状态为 Closed、Draft、未合入，关闭时间为 2026-11-04。它应作为 #6245 的技术演进记录，而不是可用集成版本。

### 3.3 DeepInfer KV Store Adapter MVP：独立存储层原型

- 仓库：[lihaoran0314/deepinfer-kv-store-mvp](https://github.com/lihaoran0314/deepinfer-kv-store-mvp)
- 定位：面向 DeepInfer 外部 KV Block Store 缺口的独立、可审计参考实现。
- README 声称 `pytest` 覆盖 55 项测试且全部通过；该数字是项目自述，本次没有在本环境重新运行。

已实现内容：

| 能力 | 状态 |
|---|---|
| 稳定 Block Address / Prefix / Layer / Block 隔离 | 已实现 |
| Tensor Envelope：dtype / shape / layout / byte order / token count | 已实现 |
| 数据与封装双层 SHA-256 | 已实现 |
| Memory Backend / Transactional Filesystem Backend | 已实现 |
| 字节容量准入、LRU 淘汰、完整 Prefix Lookup | 已实现 |
| 多块事务、Commit Marker、崩溃恢复、跨进程文件锁 | 已实现 |
| CPU PyTorch Tensor Bridge | 已实现 |
| RTX 3070 Ti CUDA D2H/H2D 往返 | README 报告已验证 |
| DeepInfer 真实 GPU/NPU KV 映射 | 未实现 |
| RDMA / 3FS / 分布式 KV Pool | 未实现 |
| 真实 DeepInfer E2E 推理 | 未实现 |

项目明确声明：合成负载不是真实 DeepSeek KV Tensor；本地文件系统不等于 3FS 或分布式缓存；没有修改 DeepInfer 上游源码。它适合参考 **Block Storage Contract、Envelope、校验、事务和故障恢复**，不能被归类为 DeepInfer Offload 插件。

### 3.4 Mooncake / MemCache / Phoenix / MFlashKV

| 项目 | 主要能力 | 本次是否找到 DeepInfer 专用适配 | 适合借鉴的部分 |
|---|---|---|---|
| [Mooncake](https://github.com/kvcache-ai/Mooncake) | 分布式 KV Pool、Transfer Engine、异构存储 | 未找到可验证的 DeepInfer Connector / PR | 分布式 Store、传输、Buffer 生命周期 |
| [MemCache](https://github.com/ModelEngine-Group/MemCache) | 多级 KV Cache、DRAM / SSD 管理 | 未找到可验证的 DeepInfer Connector / PR | 多级缓存、容量与淘汰策略 |
| [Phoenix](https://github.com/xPU-IO/Phoenix) | xPU 直通存储、通用数据面 | 未找到可验证的 DeepInfer Connector / PR | 数据面、DMA / 存储通道 |
| [MFlashKV](https://github.com/MiniMax-AI/MFlashKV) | 设备主动 NVMe 4 KiB Block I/O | 未找到 DeepInfer 专用 Adapter | GPU/AIV 发起 I/O、异步提交/完成、Decode 冷块流水 |

这里的“未找到”是截至 2026-12-15 对公开仓库代码、PR 和相关检索结果的判断，不代表项目技术上无法适配。通用存储能力存在，不等于已经接入 DeepInfer Scheduler / Worker / Runtime State。

## 4. 关键兼容性问题：LMCache #6245 不能直接套到官方 DeepInfer main

这是本次代码核对中最重要的工程风险。

LMCache #6245 Draft 设计依赖以下 DeepInfer 接口：

- `select_prefix_state_to_store(...)`
- `load_full_state_to_cache(...)`
- `deepinfer.kv_transfer.base_connector` 中的 Connector 接口
- `kv_transfer_config` / `connector_module_path` 这套注册配置

本次读取的 [DeepInfer 官方 main：cache_engine.py](https://github.com/deepseek-ai/DeepInfer/blob/main/deepinfer/worker/cache_engine.py) 中，能确认的 State 辅助接口是：

- `select_state_slice_to_store(...)`
- `load_state_from_store_to_prefill_cache(...)`

没有找到 #6245 使用的 `select_prefix_state_to_store` 和 `load_full_state_to_cache`。在 [DeepInfer 官方 main：llm_engine.py](https://github.com/deepseek-ai/DeepInfer/blob/main/deepinfer/engine/llm_engine.py) 中可以看到 `do_save_kvcache`、`pe_prepare_save_kvcache`、`pe_do_save_kvcache` 等虚函数钩子，但本次没有找到 `kv_transfer_config` / `connector_module_path` 注册路径；按 #6245 使用的 `deepinfer/kv_transfer/base_connector.py` 路径也未能从官方 main 读取到文件。

因此，**#6245 与本次核对的 DeepInfer 官方 main 存在接口版本差异**。可能需要对应上游分支、未公开/未合入的 API 变更，或额外适配补丁；不能只安装 LMCache PR 分支就推定能运行。正式开发前应固定 DeepInfer commit，并对照 PR 所依赖的引擎接口逐项补齐。

## 5. 能力与成熟度对照

| 维度 | LMCache #6245 | DeepInfer KV Store MVP | Mooncake / MemCache 等通用项目 |
|---|---|---|---|
| DeepInfer 专用 Connector | 有 Draft 代码 | 仅 CPU 可测 Hook Contract | 本次未找到 |
| Prefix Lookup | 有 Scheduler Adapter 设计 | 本地 Prefix Lookup 原型 | 需另接引擎 |
| CA / ICA KV 映射 | 有实现代码 | 未映射真实引擎 Block Table | 需开发适配 |
| SWA / YoCO / 压缩边界状态 | 有完整 Snapshot 设计 | 通用 Envelope，不含 DeepInfer 真实状态语义 | 需定义模型状态 ABI |
| GPU 异步 Store / Retrieve | 有 CUDA 路径设计 | 有 CUDA Tensor Bridge，但非引擎异步链路 | 各项目数据面能力不同 |
| CPU DRAM | 通过 LMCache MP 数据面，具体部署需验证 | Memory Backend | 视项目而定 |
| 本地 SSD | 需验证 MP Server Backend 配置与持久化行为 | Filesystem Backend | 视项目而定 |
| 3FS / 分布式 Store | 本次 PR 未证明 E2E | 未实现 | Mooncake 等可作为候选，但未见 DeepInfer 集成 |
| Decode Active KV Swap | 未验证 | 未实现 | 需独立设计与适配 |
| CUDA IPC | PR 专门处理 `cuMemAlloc` | CUDA Bridge 已测 | 依项目实现 |
| Ascend CANN / UDMA / URMA | 未验证 | 未实现 | 需各自检查设备后端 |
| 生产 E2E / 性能 | 未找到 | 未找到 | 未找到 DeepInfer 组合验证 |

## 6. 推荐的 DeepInfer KV Storage 集成架构

![DeepInfer 与 LMCache MP Connector 的 KV Offload 逻辑架构](../assets/deepinfer-kv-cache-offload-architecture.svg)

建议把集成拆成三层，而不是把某一个存储项目直接塞进 Engine：

1. **Engine Adapter（DeepInfer 侧）**：负责 Scheduler Prefix Lookup、Block Table 映射、CA/ICA Tensor 导出、Runtime State Snapshot / Restore、Pin / Unpin、请求完成与失败回退。
2. **Transfer Adapter（设备侧）**：抽象设备内存注册、异步 D2H/H2D、Event/Fence、跨进程/跨节点传输、超时与取消。CUDA IPC 与 Ascend 设备数据面分别实现。
3. **Storage Backend（存储侧）**：先接本地 CPU DRAM / NVMe，后续再评估 LMCache MP、Mooncake、MemCache、3FS 或 MFlashKV。统一处理 Block Key、版本、容量、淘汰、事务、持久化和校验。

**必须保证的恢复闭包：** Prefix Hit 只有在对应 Attention KV（CA/ICA）以及所有会影响后续计算的 Runtime State（SWA / YoCO / Indexer 或压缩边界状态，按模型实际结构确定）均可恢复时才能成立。若某个 State 缺失、版本不匹配或跨 Rank 不完整，应退回 Prefill 重算。

## 7. 对 950PR / 950DT / 910B / 910C 的适配建议

LMCache #6245 的设备路径以 CUDA `cuMemAlloc` 和 Raw CUDA IPC 为前提。**它不能直接视为昇腾适配方案。**

| 目标硬件 | 当前证据 | 需要补充的工作 |
|---|---|---|
| NVIDIA SM100 | DeepInfer / LMCache Draft 目标路径 | 固定 SM100、驱动、CUDA、LMCache commit；验证 Raw IPC、Event、D2H/H2D、E2E |
| Ascend 950PR 84GB | 本次未找到该 Connector 的 CANN 适配 | 设计 ACL/NPU 内存注册与共享、设备 Event、异步拷贝、Rank 间同步和错误恢复；核实实际 SDK 接口 |
| Ascend 950DT | 本次未找到该 Connector 的 CANN 适配 | 与 950PR 分开验证 Runtime / UDMA / 互联 / Host 内存路径，不从型号家族推定兼容 |
| Ascend 910B / 910C | 本次未找到 DeepInfer Connector 适配 | 先确认官方 DeepInfer 本身的模型与芯片支持，再核实内核、CANN、Host 架构、内存地址窗口与 P2P 能力 |

建议不要把 CUDA IPC 直接抽象成一个“通用 IPC 开关”。应把设备数据面定义为可替换接口：`register/export`、`copy_to_host_async`、`copy_to_device_async`、`record_event`、`wait_event`、`release`；不同设备后端分别实现并验证。

## 8. 实施路线与验收

### Phase 0：接口冻结与版本对齐

- 固定 DeepInfer、LMCache、CUDA/CANN、驱动、模型权重和 KV Layout 的 commit / 版本。
- 建立 DeepInfer 官方 main 与 LMCache #6245 所依赖接口的差异清单。
- 明确 Block Size、CA/ICA 分组、State Snapshot 结构、跨 Rank 所有权、KV ABI 与缓存版本键。
- 先确定目标是 Prefix KV 复用，还是同时包含 Decode Active KV Swap；建议第一期只做前者。

### Phase 1：最小 Connector

- 优先复用 LMCache #6245 的 Scheduler / Worker Adapter、MP Lookup、Transfer Future 与 Block Pin 思路。
- 对照官方 DeepInfer 接口补齐 Adapter；若上游没有稳定扩展点，先以最小侵入 Patch 或 Out-of-tree Adapter 验证。
- 在 CPU / CUDA 小规模环境验证 Prefix Lookup、KV + State 完整恢复、请求结束清理和失败重算。
- 明确 Store Future 未完成时不能释放 Snapshot Slot 或被 Pin 的 Cache Block。

### Phase 2：本机 DRAM / SSD

- 先接本地 CPU DRAM，再接 NVMe Backend；单独验证 Backend 的持久化、容量、LRU、事务和崩溃恢复。
- 验证异步写回是否真正与 Decode 重叠，避免 D2H、IPC 或文件写入意外同步 GPU。
- 增加 Cache Version Fence：部署配置、模型权重、Tokenizer、KV Layout、量化和 Runtime State 版本不一致时拒绝命中。

### Phase 3：分布式存储与异构设备

- 在明确的接口层接入 Mooncake / MemCache / 3FS 等后端；对比远端读取、写放大、尾延迟、故障域与运维复杂度。
- NVIDIA 先完成 Raw IPC / GDR 路径；昇腾独立开发 CANN 设备内存与传输 Backend，不复制 CUDA 假设。
- 加入多 Rank / 多节点一致性、重试、取消、背压、SSD 故障、网络抖动与数据校验。

### Phase 4：再评估 Active KV Offload

只有 Prefix Store / Restore 正确性和性能稳定后，再研究 Decode 活跃 KV 换出。需要额外设计 HBM Block 驱逐策略、Attention 访问预测、逐层预取、KV 所有权、Pin/Fence 和 deadline miss 回退；不能直接把 Prefix Store 的结果当作 Active Swap 已实现。

### 验收矩阵

| 类别 | 必测项目 | 通过标准 |
|---|---|---|
| 正确性 | CA/ICA、SWA/YoCO/压缩边界状态恢复；跨 Rank Prefix | 与无 Offload 基线逐位一致或按明确的数值容差一致；输出一致 |
| Prefix | 对齐边界、部分 Chunk、命中长度、不同 Block Table | 只报告完整可恢复 Prefix；不完整状态必须退回 Prefill |
| 传输 | D2H/H2D、Event/Fence、异步重叠 | 无隐式全局同步；Store/Retrieve Future 生命周期正确 |
| 性能 | TTFT、TPOT、P50/P99、输出吞吐、IOPS、GB/s | 同模型、同输入、同并发、同精度、同硬件对照；报告冷/热缓存 |
| 资源 | HBM、Host DRAM、SSD 容量、读写量、GPU/CPU 利用率 | 能解释缓存命中收益与搬运成本；无无界 Snapshot Pool |
| 可靠性 | Store 失败、Retrieve 超时、服务重启、坏块、SSD/网络故障 | 不消费损坏或不完整数据；可安全重算；Pin / Slot 最终释放 |
| 兼容性 | 模型权重、Tokenizer、KV Layout、引擎 commit 变化 | 版本不兼容时拒绝命中，不允许静默恢复错误 KV |
| 异构 | NVIDIA 与 Ascend 分别验证 | 不把服务路由、统一 API 或同名 Backend 当作跨芯片 KV ABI 兼容 |

## 9. 开发工作量评估

> **估算口径：工程人周（PW），1 人周 = 5 个有效工程工作日。** 以下是基于当前公开代码和接口差异的方案级估算，不是项目承诺或供应商报价。考虑到 LMCache #6245 仍为 Draft，且没有真实 DeepInfer E2E 结果，估算置信度为中低；建议按阶段设置技术 Gate。

### 9.1 估算范围与前提

基准估算限定为：

- **引擎与模型**：固定一个 DeepInfer 版本/Commit 和一个目标模型族，优先以 DeepSeek V4.1 Flash 为验证对象。
- **硬件**：先做 NVIDIA CUDA 路径；不把昇腾适配包含在基准工作量中。
- **功能范围**：第一阶段只做 Prefix KV Persist / Restore，即完整 Prefix 命中、外存写回和恢复；**不包含 Decode 期间活跃 KV 的 HBM 驱逐与动态换入**。
- **存储范围**：先打通 CPU DRAM 与单机本地 NVMe；分布式存储、跨机容灾和大规模多租户作为后续阶段。
- **实现策略**：以 LMCache #6245 为代码参考，复用可复用的 MP、Lookup、Transfer Future、Block Pin 思路；但需要先解决它与 DeepInfer 官方 main 的接口差异，不能假设 PR 分支可直接安装运行。
- **质量范围**：估算包含必要单元测试、集成测试、正确性验证和基础性能调优；不包含硬件采购、上游 PR 审核等待、第三方团队排期及 DeepInfer 本身的模型移植。

### 9.2 NVIDIA 单机 Prefix KV PoC 工作分解

| 工作包 | 主要开发内容 | 估算 |
|---|---|---:|
| 1. 接口与版本对齐 | 固定 DeepInfer / LMCache Commit；对照 #6245 与官方 main 的 Connector、State Snapshot、注册入口；确定最小补丁边界 | 1–2 PW |
| 2. Scheduler / Worker Connector | Prefix Lookup、命中长度、Block Table 映射、请求生命周期、Store/Retrieve 调度与失败回退 | 2–3 PW |
| 3. KV 与 Runtime State 映射 | CA/ICA Tensor 分组、SWA/YoCo/压缩边界状态快照、Context Parallel Rank 完整性、恢复闭包 | 2–3 PW |
| 4. CUDA 设备传输 | `cuMemAlloc` Raw IPC、Event IPC、异步 D2H/H2D、Snapshot Slot 生命周期、Block Pin/Unpin | 1.5–2.5 PW |
| 5. 本地存储后端 | 接入并验证 DRAM / 本地 NVMe Backend、容量与淘汰、数据校验、持久化语义 | 1–2 PW |
| 6. E2E 正确性与故障测试 | 冷/热 Prefix、跨 Rank 恢复、部分 Chunk、Store 失败、Retrieve 超时、服务重启与重算回退 | 2–3 PW |
| 7. 基础性能与工程化 | TTFT / TPOT、P50/P99、IOPS、带宽、资源占用；配置、日志、基础指标和部署脚本 | 1–2 PW |
| **合计** | **单机 NVIDIA Prefix KV PoC** | **约 11–18 PW** |

**建议排期：** 3–4 名工程师并行，约 4–7 个自然周。关键路径是接口对齐 → State Snapshot 正确性 → CUDA 异步传输 → E2E 恢复；不能把各工作包简单并行相加。

### 9.3 从 PoC 到可交付产品的增量工作量

| 阶段 | 增量工作 | 累计工作量 | 参考日历周期 |
|---|---|---:|---:|
| PoC | 单机、固定模型、Prefix KV、DRAM/本地 NVMe、基本正确性与性能 | **11–18 PW** | 4–7 周 |
| 多机 MVP | 增加一个分布式存储后端；多节点/多 Rank 协同；重试、背压、超时、取消、元数据一致性；K8s 部署和基础监控；规模化性能测试 | **19–30 PW** | 7–10 周 |
| 生产级 | 高可用与故障域设计；缓存容量/配额/隔离；版本 Fence 与升级兼容；灰度、回滚、运维诊断；长期稳定性与性能回归 | **25–40 PW** | 10–16 周 |

日历周期假设 3–4 名工程师持续投入，生产化阶段增加测试/运维投入。若只安排一名工程师串行开发，周期会明显拉长。

**分布式后端的口径：** 多机 MVP 只估算接入并验证一个后端（例如 Mooncake 或现有分布式存储接口）。若同时要求 Mooncake、MemCache、3FS 等多个后端分别交付，需按每个后端额外增加约 2–4 PW 估算，具体取决于其 API、传输协议、数据一致性和运维接口。

### 9.4 昇腾与 Active KV Swap 的额外工作量

这两项不应混入 NVIDIA Prefix KV 基线：

| 扩展方向 | 额外工作包 | 额外估算 | 前置条件 |
|---|---|---:|---|
| Ascend CANN Transfer Backend | NPU 内存注册/共享、异步拷贝、设备 Event/Fence、跨进程传输、Rank 同步、错误恢复、E2E 与性能验证 | **+8–14 PW** | DeepInfer 引擎本身已能在目标昇腾型号运行，且引擎侧有可扩展接口 |
| Decode Active KV Swap | HBM 活跃 Block 驱逐、访问预测/预取、Attention 执行窗口协同、Block 所有权、Pin/Fence、deadline miss 回退、并发与尾延迟优化 | **+12–20 PW** | Prefix Persist/Restore 已正确、稳定运行 |
| DeepInfer 本身的昇腾移植（若尚未支持） | 模型算子/Kernel、通信、内存管理、运行时与模型正确性适配 | **另行评估，初步预留 12–24+ PW** | 需先做模型和算子差距分析；不包含在 +8–14 PW 的 KV Backend 估算内 |

**昇腾估算的重点不是改一层 API 名称。** CUDA Raw IPC、CUDA Event 和 `cuMemAlloc` 的语义不能直接映射成 CANN 实现。需要独立验证设备内存句柄、进程间可见性、异步拷贝、同步原语、Host 内存路径以及多 Rank 生命周期。

### 9.5 推荐团队配置

| 角色 | 建议投入 | 主要职责 |
|---|---:|---|
| 推理引擎工程师 | 1 人 | DeepInfer Scheduler / Worker 接口、Block Table、Runtime State、请求生命周期 |
| KV Cache / 存储工程师 | 1 人 | LMCache MP、Prefix Index、Storage Backend、缓存版本和容量管理 |
| GPU / 设备运行时工程师 | 0.5–1 人 | CUDA IPC、Event、异步 D2H/H2D；后续负责 CANN Backend |
| 测试与性能工程师 | 0.5–1 人 | KV 正确性、故障注入、性能基线、压力测试和回归 |
| 平台 / DevOps | 需要时投入 0.5 人 | K8s 部署、监控、配置、灰度和运维接入 |

PoC 阶段建议至少保证 3 名核心工程师可持续投入；如果引擎接口和设备传输分别由不同团队负责，应增加接口联调和排期缓冲。

### 9.6 主要不确定性与风险缓冲

1. **接口差异是第一风险。** LMCache #6245 使用的 State Snapshot 和 Connector 注册接口，在本次核对的 DeepInfer 官方 main 中没有找到完全对应实现。基准估算已包含 1–2 PW 的接口对齐；如果需要大幅修改 DeepInfer 核心执行路径，建议额外预留 2–5 PW。
2. **Runtime State 的正确性复杂度高于 Tensor 搬运。** CA/ICA、SWA、YoCo consumer state、压缩边界和 Context Parallel Rank 必须形成完整恢复闭包；只恢复 Attention KV 不代表请求可正确续算。
3. **异步传输容易出现隐式同步。** Snapshot Slot、Event、Future、Block Pin 的生命周期错误可能导致数据竞争、显存复用或请求尾延迟恶化。
4. **性能收益依赖实际工作负载。** Prefix 命中率、SSD 读取带宽、D2H/H2D 开销、请求排队和 Prefill 负载都会改变收益；不能以缓存容量或顺序读带宽代替端到端收益。
5. **跨芯片适配不共享全部实现。** CUDA 与 CANN 的设备内存、IPC、Event 和传输路径要分别开发与验收。

建议在上述估算基础上增加 **20%–30% 项目风险储备**。若 DeepInfer 官方接口仍在快速变化，或必须同步推进昇腾移植，应采用滚动估算，不宜一次性锁定总工期。

### 9.7 立项建议与阶段 Gate

建议先立一个 **11–18 PW 的 NVIDIA Prefix KV PoC**，不要一开始就把分布式后端、昇腾和 Active KV Swap 全部纳入一期。

- **Gate 1：接口可行。** 固定版本，完成 Scheduler / Worker Hook 对接；证明官方引擎可以稳定暴露和恢复必要 KV / Runtime State。
- **Gate 2：正确性闭环。** 冷缓存与热缓存输出一致；跨 Rank、边界 Chunk 和失败回退正确；未完整恢复的 Prefix 必须重算。
- **Gate 3：性能闭环。** 在同模型、同硬件、同输入与并发下，测量 TTFT、TPOT、P99、吞吐、NVMe 读写和 GPU/CPU 占用，证明 Offload 的净收益。
- **Gate 4：产品化。** 再投入多机存储、K8s 部署、故障自愈、可观测性和容量治理。
- **Gate 5：异构与 Active Swap。** 在通用接口稳定后分别立项 CANN Backend 和 Decode Active KV Swap。

**立项判断：** 如果目标只是让 DeepInfer 具备 Prefix KV 外存复用，工作量可控，适合先做 PoC；如果目标是对标 DeepSeek 内部生产系统，覆盖多级存储、跨节点 GDR、Active KV Swap、故障自治和昇腾异构，实际是一个独立的推理缓存子系统，不应按一个 Connector 插件的规模立项。

## 10. 最终建议

1. **优先跟踪并复用 LMCache #6245**：它是当前唯一找到较完整 DeepInfer Scheduler / Worker Connector 的公开实现，但先解决官方 main 接口差异和 PR 未合入问题。
2. **将 deepinfer-kv-store-mvp 作为存储层参考**：借鉴 Envelope、事务、校验、LRU 与崩溃恢复，不直接依赖它承担真实模型数据面。
3. **不要宣称 Mooncake / MemCache / Phoenix / MFlashKV 已经适配 DeepInfer**：它们是可选的存储/传输技术来源，集成工作仍需开发和验证。
4. **第一期做 Prefix KV Persist / Restore**；Active Decode KV Swap 单列为第二阶段研究。
5. **昇腾单独设计 Transfer Backend**：950PR/950DT 的支持不能由 CUDA IPC 代码推导，910B/910C 还要先确认 DeepInfer 引擎本身的适用范围。

## 11. 参考资料与证据入口

### DeepInfer 官方
- [DeepInfer Repository](https://github.com/deepseek-ai/DeepInfer)
- [DeepInfer Inference Deployment Q&A](https://github.com/deepseek-ai/DeepInfer/blob/main/doc/inference_deployment_qa.md)
- [DeepInfer cache_engine.py](https://github.com/deepseek-ai/DeepInfer/blob/main/deepinfer/worker/cache_engine.py)
- [DeepInfer llm_engine.py](https://github.com/deepseek-ai/DeepInfer/blob/main/deepinfer/engine/llm_engine.py)

### LMCache 适配
- [LMCache PR #6245 — Draft DeepInfer MP Connector](https://github.com/LMCache/LMCache/pull/6245)
- [LMCache PR #5909 — Earlier DeepInfer Snapshot Prototype](https://github.com/LMCache/LMCache/pull/5909)
- [LMCache DeepInfer MP Client Design in PR branch](https://github.com/chunxiaozheng/LMCache/blob/deepinfer/dev-1/docs/design/integration/deepinfer/lmcache-mp-client.md)
- [LMCache DeepInfer Connector in PR branch](https://github.com/chunxiaozheng/LMCache/blob/deepinfer/dev-1/lmcache/integration/deepinfer/lmcache_mp_connector.py)
- [LMCache DeepInfer MP Adapter in PR branch](https://github.com/chunxiaozheng/LMCache/blob/deepinfer/dev-1/lmcache/integration/deepinfer/multi_process_adapter.py)

### 独立原型与其他候选
- [DeepInfer KV Store Adapter MVP](https://github.com/lihaoran0314/deepinfer-kv-store-mvp)
- [Mooncake](https://github.com/kvcache-ai/Mooncake)
- [MemCache](https://github.com/ModelEngine-Group/MemCache)
- [Phoenix](https://github.com/xPU-IO/Phoenix)
- [MFlashKV](https://github.com/MiniMax-AI/MFlashKV)

> **证据边界：** 本报告核对了 PR 元数据、PR 文件清单、Draft 设计文档、关键 Connector / Adapter 代码、DeepInfer 官方 main 关键文件及官方部署 Q&A。没有在本环境执行这些仓库的测试，没有目标 GPU/NPU 实机，也没有运行 DeepInfer + LMCache 的端到端服务。任何“可用”“性能提升”或“生产支持”结论均需通过上述验收矩阵后再升级证据等级。
