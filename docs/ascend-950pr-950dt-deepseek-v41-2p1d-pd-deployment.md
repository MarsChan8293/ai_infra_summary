# DeepSeek-V4.1-Flash：2×950PR + 2×950DT 的 2P1D 异构 PD 部署方案

日期：2026-12-18｜版本：V1.0｜性质：基于 vLLM-Ascend 官方 950DT Recipe 的异构扩展设计，非四机实测报告。

## 1. 方案结论

按 2P1D 重新定义资源角色：

- **P0：950PR，独立 Prefill 服务，DP8 / TP1 / EP8。**
- **P1：950PR，独立 Prefill 服务，DP8 / TP1 / EP8。**
- **D0 + D1：两台 950DT 组成一个逻辑 Decode 服务组，DP16 / TP1 / EP16。**
- **一个 PD Proxy** 同时注册两个 Prefill 后端和一个跨两台 950DT 的 Decode 后端。
- P→D KV Cache 传输使用 MooncakeConnectorV2，数据面使用 UB Super Plane / HIXL。

这里的 2P1D 指两个独立 Prefill 后端和一个逻辑 Decode 后端。P0、P1 各自形成独立的 DP8 组，不组成跨 950PR 的 DP16；D0、D1 则必须组成同一个全局 DP16/EP16 Decode 组。

![2P1D topology](../assets/ascend-950pr-950dt-deepseek-v41-2p1d/topology.svg)

### 1.1 资源分配

| 角色 | 节点 | 每节点 NPU | 并行配置 | API Endpoint |
|---|---|---:|---|---:|
| Prefill P0 | 950PR-0 | 8 | 独立 DP8 / TP1 / EP8 | 8 |
| Prefill P1 | 950PR-1 | 8 | 独立 DP8 / TP1 / EP8 | 8 |
| Decode D0 | 950DT-0 | 8 | 全局 DP16 的 Rank 0–7 | 8 |
| Decode D1 | 950DT-1 | 8 | 全局 DP16 的 Rank 8–15 | 8 |
| **合计** | **4 台** | **32 NPU** | **P 两组 DP8；D 一组 DP16/EP16** | **P 16 + D 16** |

## 2. 官方 Recipe 依据与证据边界

### 2.1 可以直接参考的 DeepSeek-V4.1-Flash 官方配置

vLLM-Ascend 当前模型教程提供以下 950DT 配置：

1. 基础 1P1D：一台 950DT Prefill DP8/TP1/EP8，一台 950DT Decode DP8/TP1/EP8。
2. Wide EP Decode 扩展：Prefill 保持 DP8/TP1/EP8；两台 950DT Decode 组成 DP16/TP1/EP16。
3. Wide EP Decode 的两台机器共用第一台 Decode 节点的 DP Master IP；第二台从 DP Rank 8 开始；Decode API Endpoint 总计 16 个，端口分别为每台主机的 7100–7107。
4. MooncakeConnectorV2 在握手阶段发现 DP16 Decode 拓扑，Decode KV base port 为 27010，全局 Rank 对应 27010–27025。

这部分是本方案 Decode 侧的直接依据。

### 2.2 950PR Prefill 的限制

当前 DeepSeek-V4.1-Flash 官方模型教程和支持矩阵明确列出 950DT 产品，但没有将 950PR 列为该模型已验证硬件。因此：

- 950PR Prefill 是本方案的目标适配项，不应标记为官方已验证。
- 不能仅凭 950PR/950DT 同属 950 产品系列，就推定模型权重格式、CSA2/Indexer、SWA Bounded Replay、MoE、EPLB、DSpark 和 KV Connector 全部兼容。
- 先在一台 950PR 完成单机 Prefill 正确性和性能验证，再扩展到 P0/P1 两个独立 Prefill 服务。
- P0、P1 两个独立 Producer 同时向同一个 DP16 Decode 池提供 KV，是在官方 1P DP8 + D DP16 Wide EP 示例上增加第二个 Prefill 后端的组合；上游没有找到完全相同的 2P1D 950PR+950DT Recipe，必须专项验证多 Producer 握手和请求路由。

## 3. 网络和端口规划

### 3.1 网络平面

| 网络 | 用途 | 要求 |
|---|---|---|
| UB Super Plane | P→D KV Cache、950DT 跨机 EP16 集合通信 | 四台机器互通；按 950PR/950DT 实际 UB 拓扑配置 |
| 管理/API 网络 | Gateway、Proxy、HTTP API、监控、运维 | 四台主机和 Proxy 可达 |
| 主机管理网络 | SSH、镜像/权重分发、日志 | 与数据面隔离更佳 |

950PR/950DT PD 分离默认使用 UB 超平面。自动发现模式要求 HIXL 9.1.0 或更高版本，并在 P、D 两侧设置：

~~~bash
export ASCEND_LOCAL_COMM_RES='{"version":"1.3"}'
~~~

默认 UB 配置下不要擅自设置 HCCL_INTRA_ROCE_ENABLE 或强制 protocol_desc；先使用 HIXL 自动发现。只有在自动发现不符合实际拓扑时，再按 HIXL A5 LocalCommRes 指南配置 endpoint。

### 3.2 端口表

| 节点 | 角色/DP Rank | API 端口 | DP RPC | KV base port |
|---|---|---|---|---|
| P0 | 独立 DP8，Rank 0–7 | 7100–7107 | 12321（P0 自己的 DP 组） | 26010 |
| P1 | 独立 DP8，Rank 0–7 | 7100–7107 | 12321（P1 自己的 DP 组） | 26010 |
| D0 | 全局 DP16，Rank 0–7 | 7100–7107 | 12321（D0 为 Master） | 27010 |
| D1 | 全局 DP16，Rank 8–15 | 7100–7107 | 12321（连接 D0 Master） | 27010 |

注意：

- P0/P1 的 DP Rank 都从 0 开始是有意设计：它们是两个独立 DP 组，DP Master 地址不同。
- D0/D1 必须属于同一个 DP16 组：D1 的 DP Master 地址指向 D0，DP Rank 从 8 开始。
- MooncakeConnectorV2 的 KV base port 在同一角色组内保持一致；Decode DP16 全局 Rank 使用 27010–27025。
- P0、P1 是不同主机，均使用 KV base port 26010 不构成端口冲突。

## 4. 并行和启动方案

所有节点使用同一经过验证的 vLLM-Ascend commit、对应 A5 镜像、兼容的 CANN/HDK/HIXL 版本和相同绝对路径的模型权重。950DT 官方示例使用原生 MXFP checkpoint，并通过 --quantization deepseek_v4_fp8 加载；950PR 是否能使用相同 checkpoint 和量化路径必须单独确认。

建议以 v0.34.0rc1-a5 及其后续经过验证的 A5 构建作为复现起点；不要让四台机器运行不同版本。

### 4.1 Prefill P0 / P1

每台 950PR 独立启动一个 DP8 服务组，使用本机作为自己的 DP Master：

~~~bash
python launch_online_dp.py --dp-size 8 --tp-size 1 --pcp-size 1 --dp-size-local 8 --dp-rank-start 0 --dp-address "$LOCAL_P_IP" --dp-rpc-port 12321 --vllm-start-port 7100
~~~

P0 的 LOCAL_P_IP 指向 P0；P1 指向 P1。两台机器均从 DP Rank 0 开始，各启动 8 个本地 DP Rank，每个 Rank 使用一个 NPU。

Prefill 参数基线参考 950DT 官方教程，迁移到 950PR 时逐项验收：

| 参数 | 建议基线 | 说明 |
|---|---|---|
| DP / TP / EP | 8 / 1 / 8 | 每台 PR 本地 DP8 |
| max-model-len | 1048576 | 1M 上下文目标；先验证显存和 KV 容量 |
| max-num-batched-tokens | 8192 | Prefill 初始预算 |
| max-num-seqs | 16 | 每个 DP Rank 的初始并发 |
| gpu-memory-utilization | 0.90 | 以实际 KV pool 余量校准 |
| SWA | bounded replay | 950DT 官方 Prefill 路径；950PR 待验证 |
| 执行模式 | eager | Prefill 官方参考路径 |
| KV Connector | MooncakeConnectorV2 / kv_producer | P0/P1 均使用 base port 26010 |
| DSpark | 5 speculative tokens，eager draft | 先做开关 A/B，确认 950PR 支持后启用 |
| EPLB | stair | 每个独立 EP8 组内单独做负载均衡 |

Prefill 模板核心参数示意：

~~~bash
vllm serve "$MODEL_PATH" \
  --host "$LOCAL_IP" --port "$API_PORT" \
  --served-model-name dsv41 \
  --data-parallel-size 8 \
  --data-parallel-size-local 1 \
  --data-parallel-rank "$DP_RANK" \
  --data-parallel-address "$LOCAL_IP" \
  --data-parallel-rpc-port 12321 \
  --tensor-parallel-size 1 \
  --enable-expert-parallel \
  --enable-eplb \
  --max-model-len 1048576 \
  --max-num-batched-tokens 8192 \
  --max-num-seqs 16 \
  --gpu-memory-utilization 0.90 \
  --block-size 128 \
  --quantization deepseek_v4_fp8 \
  --engram-config '{"cpu_offload":true,"dp_shared_memory":true}' \
  --tokenizer-mode deepseek_v41 \
  --tool-call-parser deepseek_v41 \
  --reasoning-parser deepseek_v41 \
  --enable-auto-tool-choice \
  --trust-remote-code \
  --renderer-num-workers 4 \
  --enable-prefix-caching \
  --swa-bounded-replay \
  --enforce-eager \
  --kv-transfer-config '{"kv_connector":"MooncakeConnectorV2","kv_role":"kv_producer","kv_port":26010}'
~~~

其中量化加载、Engram CPU offload、SWA、EPLB、DSpark、Fused MC2 均需在 950PR 分别验证；上述是参数迁移基线，不代表这些特性已在 950PR 上全部可用。

### 4.2 Decode D0 / D1：DP16 / TP1 / EP16

D0、D1 组成一个全局 Decode DP16 组。两台机器都使用相同的模型、镜像和启动模板。

D0：

~~~bash
python launch_online_dp.py --dp-size 16 --tp-size 1 --pcp-size 1 --dp-size-local 8 --dp-rank-start 0 --dp-address "$D0_IP" --dp-rpc-port 12321 --vllm-start-port 7100
~~~

D1：

~~~bash
python launch_online_dp.py --dp-size 16 --tp-size 1 --pcp-size 1 --dp-size-local 8 --dp-rank-start 8 --dp-address "$D0_IP" --dp-rpc-port 12321 --vllm-start-port 7100
~~~

两台 Decode 节点都指向 D0_IP 作为 DP Master。D1 的 DP Rank 必须从 8 开始。

Decode 参数基线参考官方 950DT Wide EP：

| 参数 | 建议基线 |
|---|---|
| DP / TP / EP | 16 / 1 / 16 |
| max-model-len | 1048576 |
| max-num-batched-tokens | 1024（先以官方 DP8 值起步，DP16 后重新测量） |
| max-num-seqs | 86（官方 DP8 示例值；DP16 应重新压测确定） |
| gpu-memory-utilization | 0.92 |
| SWA | no-swa-bounded-replay |
| Graph | FULL_DECODE_ONLY |
| Speculative Decoding | DSpark，5 tokens |
| MoE | enable_fused_mc2=3 |
| Quant | combine_quant_mode=4 |
| Scheduler | recompute_scheduler_enable=true |
| KV Connector | MooncakeConnectorV2 / kv_consumer，base port 27010 |

官方 Wide EP 扩展明确要求保留 TP1 和 expert parallelism，通过两台 950DT 的全局 DP16 形成 EP16。DP16 下的 max-num-seqs、batch tokens、图捕获形状必须重新调优，不能把 DP8 的数值当成 DP16 实测最优值。

## 5. 单一 Proxy 汇聚两个 P 和一个 D

Proxy 只部署一个，对外提供统一 OpenAI API。注册：

- P0：7100–7107，共 8 个 Prefill API Endpoint。
- P1：7100–7107，共 8 个 Prefill API Endpoint。
- D0：7100–7107，共 8 个 Decode API Endpoint。
- D1：7100–7107，共 8 个 Decode API Endpoint。

命令示意：

~~~bash
python3 load_balance_proxy_server_example.py \
  --host 0.0.0.0 --port 1999 --workers 4 \
  --prefiller-hosts "$P0_IP" "$P0_IP" "$P0_IP" "$P0_IP" "$P0_IP" "$P0_IP" "$P0_IP" "$P0_IP" "$P1_IP" "$P1_IP" "$P1_IP" "$P1_IP" "$P1_IP" "$P1_IP" "$P1_IP" "$P1_IP" \
  --prefiller-ports 7100 7101 7102 7103 7104 7105 7106 7107 7100 7101 7102 7103 7104 7105 7106 7107 \
  --decoder-hosts "$D0_IP" "$D0_IP" "$D0_IP" "$D0_IP" "$D0_IP" "$D0_IP" "$D0_IP" "$D0_IP" "$D1_IP" "$D1_IP" "$D1_IP" "$D1_IP" "$D1_IP" "$D1_IP" "$D1_IP" "$D1_IP" \
  --decoder-ports 7100 7101 7102 7103 7104 7105 7106 7107 7100 7101 7102 7103 7104 7105 7106 7107
~~~

注意：官方示例 Proxy 可注册多个 Prefill/Decode 后端，但本方案的两个独立 P DP8 组同时连接一个 D DP16 组属于组合扩展。必须验证请求选中的 P endpoint 与 D endpoint 能完成 MooncakeConnectorV2 握手、KV block 元数据交换和正确恢复。Proxy 的 /healthcheck 只表示已配置的后端数量，不代表后端模型健康；必须逐一请求四台机器的所有 /health。

## 6. 启动顺序

1. 四台主机完成驱动、固件、CANN、HDK、HIXL、UB 拓扑和时间同步检查。
2. 四台机器使用相同版本镜像，挂载相同绝对路径模型权重。
3. 先启动 D0，等待 DP Master 就绪。
4. 启动 D1，加入 D0 的 DP16 组，确认 Rank 0–15 均健康。
5. 启动 P0 的独立 DP8 组，确认 8 个 Endpoint 健康。
6. 启动 P1 的独立 DP8 组，确认 8 个 Endpoint 健康。
7. 启动单一 PD Proxy，注册 P0/P1 共 16 个 P Endpoint 和 D0/D1 共 16 个 D Endpoint。
8. 发起短请求，检查 P→D KV transfer 日志和输出正确性；再逐步增加上下文与并发。

## 7. 必须完成的专项验证

| 优先级 | 验证项 | 验收标准 |
|---|---|---|
| P0 | 950PR 单机模型加载 | 1214 MXFP 权重、Model Runner V2、量化路径启动成功 |
| P0 | 950PR Prefill 正确性 | 固定输入下 Prefill 输出/KV 与参考路径一致 |
| P0 | 950PR Mooncake Producer | 950PR 到 950DT 的 UB/HIXL KV 传输成功 |
| P0 | 两个独立 Producer → 一个 DP16 Consumer | P0/P1 交替及并发请求均可完成 KV 握手、传输和 Decode |
| P0 | 950DT DP16/EP16 | 16 个 DP Rank 全部加入，跨节点 EP collective 无错误 |
| P1 | Proxy 负载均衡 | P0/P1 均有请求，P/D 后端故障可摘除 |
| P1 | 多轮 Prefix Cache | 同一会话保持 P 侧亲和，缓存命中符合预期 |
| P1 | 性能平衡 | P 池吞吐能持续供给 D 池，不出现长期 P/D 队列失衡 |
| P1 | 长上下文 | 64K、128K、256K、1M 分阶段测试 KV 容量和 TTFT |
| P2 | 故障恢复 | 单个 P 节点故障时新请求转移；D 节点故障时评估 DP16 组恢复策略 |

建议 Benchmark 阶梯：4K/1K、32K/1K、64K/1K、128K/1K，先并发 1、8、16，再逐步增加至 32、64。记录 TTFT、TPOT、Output TPS、KV Transfer Time、Prefill/Decode Queue、HBM 带宽、EP All-to-All 和缓存命中率。

## 8. 风险、备选与实施建议

### 8.1 最大风险：950PR 模型适配

950PR 是本方案最主要的不确定性。先单机跑通模型、Prefill、KV Producer，再复制到第二台。若 950PR 无法直接执行官方 MXFP checkpoint，应单独确认权重格式和量化 Kernel，不要通过修改 Decode 侧参数掩盖 P 侧不兼容。

### 8.2 第二个风险：多 Producer 到单 DP16 Decode

上游 DeepSeek-V4.1-Flash 950DT Wide EP 示例是单个 DP8 Prefill 组对接 DP16 Decode 组；本方案增加了第二个独立 Prefill 组。需要验证 MooncakeConnectorV2 的双 Producer 拓扑发现和 Proxy 路由。如果此组合失败，备选为：

1. 先将两个 P 节点分别与两个独立 DP8 Decode 服务配对，优先保证功能。
2. 再评估统一 P DP16/EP16 与 D DP16/EP16；但这会引入 950PR 跨节点 EP 通信，风险更高。
3. 不建议未经验证直接把两个 P 的 DP Rank 合并为一个跨机 EP16 组。

### 8.3 最终推荐

目标生产形态保持：

**2×950PR（两个独立 DP8 Prefill） + 2×950DT（一个 DP16/EP16 Decode） + 一个 Proxy + UB/HIXL + MooncakeConnectorV2。**

先完成 950PR Prefill 和双 Producer → 单 DP16 Decode 两个 P0 验收，再做性能优化和 MindIE-Motor 纳管。

## 9. 官方参考资料

1. [DeepSeek-V4.1-Flash 官方模型教程](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/models/DeepSeek-V4.1-Flash.md)：950DT DP8 基线、Wide EP Decode、MooncakeConnectorV2。
2. [DeepSeek-V4.1-Flash A5 PD SIT 配置](https://github.com/vllm-project/vllm-ascend/blob/main/tests/SIT/cases/models/configs/DeepSeek/DeepSeek-V4.1-Flash-A5-PD.yaml)：两节点 DP8 Prefill + DP8 Decode 测试模板。
3. [DeepSeek-V4.1-Flash Recipe Overlay](https://github.com/vllm-project/vllm-ascend/blob/main/recipes/overlays/deepseek-ai/DeepSeek-V4.1-Flash.yaml)：950DT 1P1D、Wide EP 和 KV Pool 配置。
4. [950PR/950DT PD 通信配置](https://github.com/vllm-project/vllm-ascend/blob/main/docs/source/tutorials/features/pd_disaggregation_mooncake_multi_node.md)：UB Super Plane、HIXL 自动发现和 endpoint 配置。
5. [950DT 2P1D 类似架构参考：GLM-5.2 Recipe](https://github.com/vllm-project/vllm-ascend/blob/main/recipes/overlays/zai-org/GLM-5.2.yaml)：950DT 两节点 Prefill Pool + 两节点 DP16 Decode Pool。该 Recipe 是 GLM-5.2 的验证，不代表 DeepSeek-V4.1-Flash 950PR 组合已验证。

> 本文把官方已验证配置、基于官方配置的拓扑扩展、950PR 待适配部分分别标注。性能数字必须由四机实测补充，不从 950DT 结果外推 950PR。
