# MAGI-2：昇腾 950PR 128 台高性能视频生成部署方案

日期：2026-12-18｜V1.0｜区分 114B Preview 与 480B 正式版。后者为容量与网络规划，尚未确认公开权重或昇腾完整部署路径，不是可直接投产的配置。

## 1. 硬件及模型约束

假设 128 台×8卡×84GB，共1024卡/86.016 TB 十进制名义显存；每台两个四卡 UB 域，必须实测。4卡服务器方案为512卡。目标是同等视频质量、分辨率及任务下的生成时延和每NPU小时产量。

| 模型 | 总参数 | 激活 | 部署状态 |
|---|---:|---:|---|
| MAGI-2 Preview | 114B | 约6B | 有公开权重、vLLM-Omni native pipeline 与 NPU 专用层；目标84GB整机性能未验证 |
| MAGI-2 | 480B | 约28B | Sand.ai 2026年11月旗舰模型披露；自部署权重、接口、量化与完整昇腾链路未确认 |

Preview checkpoint 与旗舰不可互换；Preview 集成主要覆盖272p/540p，1080p Refiner 独立路径需验证。不能将 GPU/摩尔线程结果视为昇腾实测。

## 2. 模型并行逻辑

![Multi-Head Latent MoE](../assets/ascend-950pr-video-inference/magi-head-parallel.svg)

MAGI-2 的 Multi-Head Latent MoE 按 head 分配专家池，先进行固定形状的 head 交换，再在 head owner 内完成动态路由与 grouped GEMM。这仍涉及通信，不等于没有 All-to-All。SP 切序列，TP 切部分权重/计算，head-sharded EP 按专家头划分，CFG Parallel 分配有条件与无条件分支。具体组大小受 head 数、模型代码、rank ownership 和引擎版本限制，不能任意叠加；必须核对 SP/EP 联动、权重复制和 DLO 限制。

### 容量下界

| 模型 | 权重精度 | 主模型GB | 4卡平均GB | 8卡平均GB | 16卡平均GB |
|---|---|---:|---:|---:|---:|
|114B|BF16|228|57|28.5|14.25|
|114B|FP8|114|28.5|14.25|7.125|
|480B|BF16|960|240|120|60|
|480B|FP8|480|120|60|30|
|480B|FP4|240|60|30|15|

仅为理想均匀分片的理论主权重，未计入文本编码器（Preview Qwen3.5-27B）、VAE、Refiner、激活、元数据、碎片和复制。CFG2 可能复制权重：每分支均需容纳独立模型分片。FP8/FP4 芯片能力不代表模型量化路径可用。

## 3. 物理组网

![MAGI-2 组网](../assets/ascend-950pr-video-inference/magi-topology.svg)

| 网络 | 建议 |
|---|---|
| 机内 | 4卡 UB 域，高频 SP/head exchange 尽量局部化 |
| 普通节点 | 双100GE业务，100/200GE存储，10/25GE管理 |
| 跨机验证池 | 双400GE 或更高有效聚合带宽，设备侧 UB scale-out/RDMA 路径需核实 |
| Leaf-Spine | 4个32台逻辑资源池，跨机并行池优先同Leaf，1:1无阻塞设计 |
| 多Rail | 每Rail独立故障域；测流量映射、PFC/ECN（RoCE场景）、拥塞和 HCCL 实际可用带宽 |

不能把网卡线速当作每NPU带宽，整机双400GE理论100GB/s单向，8卡均分12.5GB/s；80%效率仅10GB/s/卡。若服务器只有 PCIe/Host staging，须测其额外瓶颈。双平面冗余是否能同时承载流量由协议决定。最终交换机端口数和上联数量需根据实际OEM端口和交换机radix计算。

## 4. 部署配置

### Preview 114B

优先验证单机8卡 BF16/原生 NPU recipe；对照4卡全驻留以最大化吞吐。vLLM-Omni PR #9006（commit 35ab01c4106be0c5b3b8d9ef1c6c7a02ce7a649e，公开镜像记录）引入 NPU 平台层；实际 recipe、镜像、依赖以及已支持的组合需按目标commit核对。本次未能读取完整 NPU recipe，不提供未经验证的可执行 MAGI 启动命令。

| 候选 | 卡数 | 目标 | 边界 |
|---|---:|---|---|
|SP4|4|吞吐|head/EP分片和显存待核实|
|TP2×SP2|4|权重/序列折中|GPU recipe有先例，NPU待验证|
|TP4|4|对照访存和通信|NPU待验证|
|SP8|8|长序列/基线|真实跨域带宽待测|
|SP4×CFG2|8|分支并行，尽量一分支一个4卡域|每分支容量及 CFG 支持待确认|
|Preview/Refiner 分离|独立池|两阶段流水线|1080p Refiner 适配与中间格式待开发|

MUSA 上游实验指出 8×80GB 中 EP2 加载失败、至少 EP4 才能加载；这是该路径证据，非昇腾保证。SP-only DLO 也可能因各rank拥有不同MoE头而不支持普通 AllGather。

### 480B 正式版

双机16卡 BF16 作为最低容量 PoC（每卡平均60GB）；若权重复制、激活超出余量，扩展至32卡。目标单机8卡 FP8（平均60GB）或单机4卡 FP4（平均60GB），均为适配目标。先取得授权权重和模型结构、确认量化精度、原生 MoE grouped GEMM、head routing、attention、HCCL 与跨机 worker 支持。未取得完整链路前不能采购大量跨机专用设备或发布性能承诺。

| 128台全供MAGI的候选 | 实例数 |
|---|---:|
| Preview 4卡 |256（待实测）|
| Preview 8卡 |128（待实测）|
| 正式版 16卡 |64（容量规划）|
| 正式版 32卡 |32（容量规划）|

共享128台的启动方案：H3 64台；MAGI Preview 32台（32～64实例），MAGI正式版验证16台（规划8个双机实例），公共弹性16台。未确认正式版前可将验证池转作 Preview/H3 或硬件测试，避免闲置。

## 5. 通信预算

简化 Ulysses Attention（Q/K/V 同维）每卡每层发送量：
V=4×S×H×b×(p−1)/p²。S全局latent token数，H hidden size，b通信元素字节，p为SP度；仅统计单向发送（包含QKV和输出交换），不含其他MoE、VAE、TP通信。

示例（非模型真实配置）：S=65536，H=3072，b=2，p=8，40层×50步，跨机比例50%。每卡每层176.16 MB，每卡每请求跨机176.16 GB。以下为不考虑通算重叠的串行时间：

| 每卡独享单向线速 | 80%有效GB/s | 时间s |
|---|---:|---:|
|100G|10|17.616|
|200G|20|8.808|
|400G|40|4.404|
|800G|80|2.202|

![通信预算](../assets/ascend-950pr-video-inference/magi-network-budget.svg)

[可复算CSV](../assets/ascend-950pr-video-inference/magi-network-budget.csv)。若8卡共享双400G，则应使用每卡有效10GB/s，约17.6秒；实际 p=16/32 时应重新计算通信量与跨机比例。不能把上述 SP8 示例当作480B实测或实际跨机拓扑。Head Exchange 另按每层实际 tensor shape、dtype、rank map 及 AllToAll 计数；性能优化重点是规则交换、grouped GEMM 和通信计算重叠。

## 6. 集群调度与研发

![统一控制面](../assets/ascend-950pr-video-inference/control-plane.svg)

任务级 DP，拓扑感知原子分配4/8/16/32卡；跨机作业 Gang Scheduling 和完整rank group故障恢复，模型常驻与权重本地NVMe，异步任务队列、按时长/分辨率/SLO成本路由、幂等重试、存储提交、灰度和弹性。不要直接套用 LLM 的 PD 分离及KV池化。

| 优先级 | 研发与验收 |
|---|---|
|P0|固定NPU recipe/权重版本，BF16 correctness；核对头数与SP/TP/EP/CFG组合|
|P0|单机4/8卡同质量延迟、峰值HBM、专家负载、AllToAll、Grouped GEMM profile|
|P0|四卡域间和跨机 HCCL AllToAll/AllGather，真实tensor尺寸与通信效率|
|P0|量化原生MXFP8/MXFP4算子及精度验证；少步蒸馏/稀疏注意力只在权重支持时采用|
|P1|CFG2分支映射、通信重叠、Cache-DiT；逐项消融|
|P1|正式版授权、容量与双机/四机扩展效率验证|
|P1|Preview/Refiner及VAE分离，验证latent接口与质量|
|P2|8→32→128台压力与故障演练，统计合格视频秒/NPU小时、P99、失败率、I/O及功耗|

没有目标950PR MAGI-2 同条件端到端时延矩阵，因此不填写虚构TPS或日产能。真实吞吐=副本数×有效利用率/单请求生成时间，并按画质合格率修正。

## 7. 证据与参考

- [Sand.ai 480B 正式版](https://sand.ai/blog/magi-2)
- [Preview model card](https://huggingface.co/sand-ai/MAGI-2-preview)
- [vLLM-Omni MAGI-2 Preview RFC #5949](https://github.com/vllm-project/vllm-omni/issues/5949)
- [Ascend NPU 支持 PR #9006](https://github.com/vllm-project/vllm-omni/pull/9006)、[NPU 专用 MoE 层文档](https://docs.vllm.ai/projects/vllm-omni/en/stable/api/vllm_omni/diffusion/models/magi2/layers/npu/mh_moe/)
- [Preview NPU recipe 路径（本次未能完整打开）](https://github.com/vllm-project/vllm-omni/blob/main/recipes/SandAI/MAGI-2-preview-NPU.md)
- [GPU L20X recipe](https://github.com/vllm-project/vllm-omni/blob/main/recipes/SandAI/MAGI-2-preview-L20X.md)
- [MUSA 适配实验](https://vllm.ai/blog/2026-10-12-magi2-preview-musa)
- [H3 独立部署方案](ascend-950pr-minimax-h3-deployment-128nodes.md)

限制：所有资源分配、跨机网络采购建议、正式版显存配置均为工程规划，未完成目标84GB硬件实测、完整源代码审计或画质验收。
