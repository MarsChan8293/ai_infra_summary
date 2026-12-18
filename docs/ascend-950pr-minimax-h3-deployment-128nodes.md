# MiniMax H3：昇腾 950PR 128 台高性能视频生成部署方案

日期：2026-12-18｜V1.0｜架构设计与公开实测归档，非 128 台生产验收报告。

## 1. 目标与硬件假设

单台 8×950PR 84GB、128 台共 1024 卡、86.016 TB 十进制名义显存。若实际单台 4 卡则为 512 卡、43.008 TB，实例数量减半。假设每台有两个独立四卡 UB 高速域，跨域拓扑、端口、带宽和 HCCL 支持必须由 OEM 实测确认。公开部分 950PR 测试为 128GB 版本，不可混用。目标为同等质量下最大化视频秒/NPU小时，同时满足端到端 P99 SLO；不是最大化单实例并行度。

![H3 物理组网及实例部署](../assets/ascend-950pr-video-inference/h3-topology.svg)

## 2. 组网与资源部署

| 项目 | 建议 |
|---|---|
| 集群 | 一个 K8s 集群，4 个 32 台逻辑资源池；每池按机柜和实际交换域细分 |
| 机内 | 四卡 UB 域内优先 USP4；跨域 USP8/TP8 必须实测 |
| 业务网络 | 双100GE，冗余 Leaf-Spine；不把双链路冗余误认为单流带宽翻倍 |
| 存储 | 100/200GE，权重本地 NVMe，视频对象存储；容量按素材与输出码率测算 |
| 管理 | 独立10/25GE |
| 跨机计算 | H3 默认不跨机；仅预留验证端口，不为全部节点采购无阻塞400GE |
| 扩展 | 独立副本/任务级 DP；K8s 拓扑感知，原子分配4/8卡 |

独占128台的候选方案：96台采用4+4，32台采用8卡，合计224个实例；若四卡性能或质量不达标则回退128个八卡实例。若两个模型共享128台，初期 H3 48台4+4、16台8卡，共112实例；MAGI-2 32台 Preview、16台高速验证、16台公共弹性。流量比例未知，这只是启动规划，不是固定配额。

## 3. 引擎与配置

vLLM-Omni + vLLM-Ascend 平台插件 + torch-npu + CANN/HCCL + MindIE-SD 算子库。MindIE-SD 是加速库/适配层，不是必须再启动一个独立服务。镜像、驱动、固件、checkpoint、LoRA、采样配置及编译缓存全部锁版本。

| 参数 | 四卡吞吐候选 | 八卡时延候选 |
|---|---|---|
| DiT 并行 | USP4 或 TP4 | USP8 或 TP8 |
| Ring | 1 | 1 |
| 文本编码器 TP | 4（按版本核实） | 8（按版本核实） |
| VAE | tile4 | tile8 |
| CFG | 1 | 1 |
| DiT 量化 | MXFP8 | MXFP8；原生 C7 W4A4 实验 |
| 注意力 | EQBSA/RainFusion/SLA 按兼容矩阵选择 | RainFusion/SLA |
| 蒸馏 | FlashGen 4步，先验证 | FlashGen 4步，已有 T2VA 代表性测试 |
| Offload | 尽量权重驻留；显存不足时 DLO 对照 | 同左 |

USP 不切分普通 Dense 权重；84GB 的 BF16 USP4 特别是 Ref2VA 有 OOM 风险，优先 TP4 或 MXFP8 USP4。TP 和 USP 不是直接叠加的配置。T2VA/FL2VA 与 Ref2VA 使用不同 DiT，独立常驻实例；当前每个 diffusion batch 单请求。4步 T2VA 数据不能外推到 FL2VA/Ref2VA。

### 启动参考（8卡50步基线；参数来自 MindIE-SD 指南）

```bash
export VLLM_WORKER_MULTIPROC_METHOD=spawn
export VLLM_OMNI_VIDEO_SYNC_TIMEOUT=4000
export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1
export PYTORCH_NPU_ALLOC_CONF=expandable_segments:True
export HCCL_NPU_SOCKET_PORT_RANGE=auto
vllm serve "${MODEL}" --omni --host 0.0.0.0 --port 9098 \
  --trust-remote-code --task-type fl2va --num-gpus 8 \
  --usp 8 --ring 1 --vae-parallel-mode tile --vae-use-tiling \
  --vae-patch-parallel-size 8 \
  --diffusion-offload-config '{"mode":"layer","components":["text_encoder"]}' \
  --enable-diffusion-pipeline-profiler \
  --diffusion-attention-config '{"default":{"backend":"RAINFUSION_ATTN","block_sparse":{"sparsity":0.8,"precision":"mix","start_step":8,"end_step":12}}}' \
  --diffusion-quantization-config '{"transformer":{"method":"mxfp8"}}'
```

FlashGen 四步需使用对应任务的 LoRA/离线合并 checkpoint 和采样调度；不能只把50改成4。完整请求与启动参数以固定版本的上游指南为准；使用前在84GB真机验证。

## 4. 公开性能证据

Atlas 850 风冷超节点、8卡、1344×768、24fps、50步、不使用 LoRA，MindIE-SD 3.2.0/nightly-20261122-df1bd5c-a5。下表单位秒：

| 任务 | 时长 | BF16 | MXFP8+80%稀疏 |
|---|---:|---:|---:|
| T2VA |5|69.019|49.900|
| T2VA |10|206.263|128.071|
| T2VA |15|409.882|239.449|
| FL2VA |5|75.977|54.901|
| FL2VA |10|214.249|135.798|
| FL2VA |15|424.105|243.950|
| Ref2VA |5|220.272|140.521|
| Ref2VA |10|755.578|430.815|
| Ref2VA |15|1578.622|857.189|

另一组为 Atlas 150 双四卡域8卡，vLLM-Omni v0.33.0rc1-a5 镜像，MindIE-SD 3.2.0。每行一次成功运行，非质量等价对照：

| T2VA | BF16 50步 | FlashGen4+RainFusion+MXFP8 | 单卡峰值(MB) |
|---|---:|---:|---:|
| 5s/124帧 |137.625|8.218|57958|
| 15s/362帧 |761.321|23.732|58825|

![八卡公开性能](../assets/ascend-950pr-video-inference/h3-performance.svg)

原始数据：[CSV](../assets/ascend-950pr-video-inference/h3-benchmark.csv)。另有4卡128GB、v0.28.0 的50步近似测试：5/15秒 T2VA lossy 113.86/762.17 秒；lossless DLO 203.95/1489.17 秒（实际49步）；与上述8卡4步数据不可直接比较。2026年12月另有媒体披露4.379/13.859秒的更快结果，本次未在上游同一基准表复核，暂不纳入产能承诺。

## 5. 四卡与八卡决策

四卡胜出条件 T4 < 2T8（两实例同时跑时实测 T4）。5秒阈值16.436秒，15秒阈值47.464秒；必须同样画质、步数、分辨率和稳定负载。以75%有效产能利用率估算，64台全8卡：5秒视频约504648条/日，15秒约174751条/日；128台则约1009297及349503条/日（四舍五入，理论线性外推）。4卡若 T4=1.7T8，吞吐约比8卡高17.6%，仅为假设。公式：N实例×86400×利用率/T；成本用 NPU小时/合格视频秒计算。实际须计入队列、重试、失败、冷启动、I/O 和编码瓶颈。

## 6. 软件与调度

![共同控制面](../assets/ascend-950pr-video-inference/control-plane.svg)

API Gateway → 持久任务队列 → Task Router → 模型/时长/分辨率/条件类型/SLO 分类 → 拓扑调度 → NPU实例 → 对象存储。任务成本按 latent token、去噪步数、历史 DiT/VAE 时间估算；禁止长短任务 FIFO 相互阻塞。实例按预计积压 NPU秒扩缩，保留热副本；故障后重试有幂等任务ID、输出原子提交、最大重试和隔离。支持租户配额、版本灰度、监控 HBM、HCCL、DiT/VAE/编码、队列时延、失败率。复用 MindCluster/Ascend device plugin，不能假定 MindIE-Motor/llm-d 原生拥有该视频任务调度能力。常规 LLM PD/KV pool 非第一期重点。

## 7. 验收与实施

| 阶段 | 范围 | 退出条件 |
|---|---|---|
| P0 | 单机硬件 | npu-smi 拓扑、HCCL 4/8卡 AllToAll/AllReduce，测同域/跨域有效带宽 |
| P0 | BF16 基线 | 5/10/15s、T2VA/FL2VA/Ref2VA，固定种子、相同请求集，预热后多次测量 |
| P0 | MXFP8/FlashGen/稀疏 | 逐项消融，质量门槛（画质、运动一致性、音视频同步）先冻结；记录P50/P95/P99、OOM |
| P0 | 4+4 vs 8 | 真实双实例同时运行；合格视频秒/NPU小时比较 |
| P1 | 8→32→128台 | 扩展效率、满载吞吐、存储/网络/CPU编码、故障注入及恢复 |
| P1 | C7 W4A4 / SLA | 固定权重和原生算子，质量及稳定性验证后灰度 |
| P2 | Encoder/DiT/VAE 分离 | 仅在分析确认瓶颈和传输收益后引入 |

性能目标由业务 SLO 定义。建议128台采购前确认供电散热、NUMA、NPU直连、HCCL 拓扑与84GB版本。未做真机和画质验收。

## 8. 来源

- [vLLM-Omni 950PR/950DT recipe](https://github.com/vllm-project/vllm-omni/blob/main/recipes/MiniMaxAI/MiniMax-H3-NPU-950PR.md)
- [MindIE-SD H3 部署和 benchmark](https://github.com/Ascend/MindIE-SD/blob/dev/examples/minimax-h3/infer.md)
- [FlashGen、SLA 与 QAT](https://github.com/Ascend/MindIE-SD/blob/dev/examples/minimax-h3/flashgen-sla-qat.md)
- [MiniMax H3 NPU recipe](https://github.com/vllm-project/vllm-omni/blob/main/recipes/MiniMaxAI/MiniMax-H3-NPU.md)
- [MAGI-2 独立方案](ascend-950pr-magi-2-deployment-128nodes.md)
