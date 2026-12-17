# DeepSeek-V4.1-Flash：PCIe 多卡并行通信与 128K / 50 并发 TTFT 预算

日期：2026-12-17。性质：理论估算与 PoC 方案，不是实测。适用于原生 MXFP4 专家 / MXFP8 dense 权重，4/8 张 RTX PRO 5000 72GB，8 卡为两组四卡 PCIe Switch、无 NVLink。用户既有约 100 并发容量观测不代表 50 个冷请求在 20s 内完成 Prefill。

## 1. 模型与统计口径

| 参数 | 值 |
|---|---|
| H / mHC | 5120 / 4 |
| 层数 | 40（Encoder 20、Decoder 20） |
| Routed experts / Top-K / Shared experts | 384 / 6 / 1 |
| 激活参数 | Prefill 8B、Decode 16B（模型卡） |
| 输入 | 64K=65536、128K=131072 |
| 单卡显存 / 理论显存带宽 | 72 GB / 1344 GB/s |
| PCIe | Gen5 x16，理论约 63 GB/s 单向，假设有效 50 GB/s |
| Native checkpoint | 约 510 GB 文件量（此前估算，不等同于实际显存占用） |

无缓存命中、无投机解码、BF16 主干激活，理想 CED：全部输入走 20 层 Encoder，后 20 层只处理最后 128 tokens；额外 Global KV 投影、Indexer、跨层 KV Relay 另计。令 S=N×5120×2 bytes，L=20+20×128/N。64K S=0.625 GiB，128K S=1.25 GiB。PP mHC 残差流为 4S。总通信量是 GPU 发送量之和，不重复累计接收；GiB=2^30 bytes，GB/s=10^9 bytes/s。FP4 权重并不意味着 FP4 卡间激活。

## 2. 通信模型

- TP：Ring AllReduce 每次每 rank 发送 2(p−1)/p × S，假设每层两次，因此系统总量 4(p−1)SL。注意官方参考代码的 FP32 归约、Indexer 分数归约可能增加流量；须以目标实现 trace 为准。
- EP：DP+EP、Attention TP1，均匀路由，远端专家数 k(1−1/p)。BF16 Dispatch+Combine 总量 2SLk(1−1/p)；MXFP8 Dispatch（每32元素一个 scale）+BF16 Combine 为 SLk(1−1/p)×(1+(1+1/32)/2)。Rank 去重 + 远端局部合并将远端专家数替换为 (p−1)[1−(1−1/p)^6]，独立均匀近似，不保证通信后端支持。单请求集中在一个 DP rank 时源端不均衡；50 请求分配也不保证完全均衡。Attention 若采用 TP/CP 则须加算其通信。
- PP：均匀分层时前 p/2 个边界传全量 4S，后 p/2−1 个边界仅传 128-token 激活。总量 4S[p/2+(p/2−1)×128/N]。跨 Stage KV source/Indexer 状态未计入。混合 PP×TP 的边界假设分片发送一份，不是每 rank 复制一份。

## 3. 四卡 64K Prefill

| 策略 | 单请求系统发送 GiB | 平均每卡发送 GiB |
|---|---:|---:|
| TP4 | 150.29 | 37.57 |
| EP4 BF16 | 112.72 | 28.18 |
| EP4 MXFP8 | 85.42 | 21.36 |
| EP4 BF16 dedup | 61.77 | 15.44 |
| EP4 MXFP8 dedup | 46.81 | 11.70 |
| PP2×TP2 | 52.60 | 非均衡 |
| PP4 | 5.00 | 非均衡 |

PP4 依次传 2.5 GiB、2.5 GiB、4.88 MiB。TP4 1次 AR 单卡 960 MiB，2次/层约 1.875 GiB。EP4 单请求源 rank BF16 单向约 56.36 GiB，MXFP8 情况下接收 BF16 结果仍为 56.36 GiB。50 GB/s 下 TP4 单卡发送约 0.81s，EP4 源端较大方向约 1.21s，PP4 串行主干约 0.107s（均为带宽模型，非 TTFT）。

## 4. 八卡 128K：总量、单卡、卡对及跨 Switch

![八卡拓扑与主要通信路径](../assets/deepseek-v41-flash-pcie-parallelism/topology.svg)

TP8 环形按 GPU0→1→…→7→0 顺序；跨 Switch 双向各一条 ring 边，单向发送量为系统总量 /8。EP8 均衡全互联逻辑流量按56个有向卡对平均，其中跨 Switch 每个方向有16对。PP2×TP4 将所有 AR 留在组内；PP4×TP2 假设每个 Switch 两个 Stage；PP8 按连续层排列。以下跨 Switch 列为**一个方向的需求**，TP/EP 反向同时有对应流量；PP 主要向前。PP8 单卡/卡对列为最大值，非平均。

| 策略 | 单请求总 GiB | 单卡 GiB | 卡对 GiB | 50请求系统 GB/s | 单卡 GB/s | 卡对 GB/s | 跨Switch单向 GB/s |
|---|---:|---:|---:|---:|---:|---:|---:|
| TP8 | 700.68 | 87.59 | 87.59 | 1880.88 | 235.11 | 235.11 | 235.11 |
| EP8 BF16 | 262.76 | 32.84 | 4.69 | 705.33 | 88.17 | 12.60 | 201.52 |
| EP8 MXFP8 | 199.12 | 24.89 | 3.56 | 534.51 | 66.81 | 9.54 | 152.72 |
| EP8 MXFP8 dedup | 146.34 | 18.29 | 2.61 | 392.83 | 49.10 | 7.01 | 112.24 |
| PP2 x TP4 | 305.29 | 见下文 | 见下文 | 819.51 | 见下文 | 见下文 | 13.42 |
| PP4 x TP2 | 110.10 | 见下文 | 见下文 | 295.55 | 见下文 | 见下文 | 13.42 |
| PP8 | 20.01 | 5.00 | 5.00 | 53.73 | 13.42 | 13.42 | 13.42 |

TP8 的卡对为 ring 邻居，不是任意 56 对均分。EP 卡对为逻辑均匀流，实际路由有偏斜。PP2×TP4 Encoder stage 内 TP4 每 rank 约 75 GiB/请求（约 201.33 GB/s @50/20s）；PP4×TP2 前两个 stage 各 rank 约 25 GiB/请求（67.11 GB/s），另有 PP 边界。PP2×TP4 跨 Switch 单份 5 GiB/请求，若4个 rank 各发完整副本则20 GiB/请求，对应 13.42–53.69 GB/s；PP4×TP2 对应 13.42–26.84 GB/s。PP8 四个全量边界各需 13.42 GB/s，三个末尾边界约 0.013 GB/s。PP2×EP4 可将 EP 限于组内，但 CED Encoder 组内单卡量约为 EP4 总量/4（128K 约 42.6 GiB/请求，50/20s 约114 GB/s），仍须优化；不应仅看跨 Switch。

![跨 Switch 单向带宽预算](../assets/deepseek-v41-flash-pcie-parallelism/bandwidth.svg)

### EP8 50 并发详细计算

50 个冷请求同时到达，20秒内每个完成 TTFT。总 Token=6,553,600，要求 327,680 input tokens/s。EP8 MXFP8 普通发送：
- 系统 9956.00 GiB / 9.72 TiB；每卡 1244.50 GiB；每对单向 177.79 GiB。
- 每对单向 9.54 GB/s，双向合计 19.09 GB/s；每卡发/收各 66.81 GB/s，同 Switch 3 对共 28.63 GB/s，跨 Switch 4 对共 38.18 GB/s。
- 跨 Switch 单向 152.72 GB/s，若上行为 50 GB/s，纯通信链路占用下限 61.09s。去重后 112.24 GB/s，44.90s。

| 跨 Switch 单向有效带宽 | 普通 EP8 链路占用下限 |
|---:|---:|
| 25 GB/s | 122.17 s |
| 50 GB/s | 61.09 s |
| 100 GB/s | 30.54 s |
| 150 GB/s | 20.36 s |
| 200 GB/s | 15.27 s |
| 400 GB/s | 7.64 s |

| Prefix 命中率（近似） | 普通 EP8 @50 GB/s | 去重 EP8 @50 GB/s |
|---:|---:|---:|
| 0% | 61.09 s | 44.90 s |
| 50% | 30.54 s | 22.45 s |
| 80% | 12.22 s | 8.98 s |
| 90% | 6.11 s | 4.49 s |

缓存命中表按未命中 token 比例粗略缩放，不计缓存加载与 replay 固定开销；实际 SLO 需实测。各链路占用时间不简单相加，也不能把所有20s都当成独占通信预算；计算可与通信重叠，必要条件不是充分条件。持续50个 Decode 会话与50个同时冷 Prefill 是不同负载。50 GB/s 跨 Switch 下，普通 EP8 纯通信最大冷并发约 16，去重约 22，未扣计算。

## 5. Decode 延迟（单并发）

完整40层。单 token BF16 hidden 10 KiB；PP 边界 40 KiB。TP4 总发送 4.688 MiB/token，TP8 10.938 MiB/token；EP4 BF16/MXFP8 3.516/2.664 MiB，EP8 BF16/MXFP8 4.102/3.108 MiB；PP4/PP8 120/280 KiB。PP2×TP4 约 4.727 MiB、PP4×TP2 约 1.680 MiB。TP>1 路径仍约80次主干 AR；PP 1/3/7次 P2P，加采样结果回传及调度另计。PP4 3次 P2P 在58 GB/s 时纯传输约2.12 μs，启动开销假设15–60 μs。

单 token 读取权重 W=10 GB（假设，不含 offload），有效单卡显存带宽 B，TP degree t：权重访存时间 W/(tB)。假设 TP8/4/2 单次 AR 25/15/10 μs，PP 每边界10 μs（四卡 PP4 表沿用约0.05 ms），其他算子/Attention/调度3ms。64K 与128K 的实际 Attention 耗时不同，3ms仅用于比较。

| 四卡 / B=800 GB/s | 权重 ms | 通信 ms | TPOT ms |
|---|---:|---:|---:|
| TP4 | 3.125 | 1.20 | 7.325 |
| PP2×TP2 | 6.25 | 0.81 | 10.06 |
| PP4 | 12.50 | 0.05 | 15.55 |

修订：混合并行沿单个请求关键路径仍经过全部40层，因此之前四卡 PP2×TP2 的40次 AR 假设不严谨，统一用80次 TP2 AR。PP4 相对 TP4 增加约8.23ms（假设条件）；多并发能填充空泡但不能消除单请求串行依赖。

| 八卡 | 权重读取 ms @1344 | 通信 ms | TPOT ms @1344 | TPOT ms @800 |
|---|---:|---:|---:|---:|
| TP8 | 0.93 | 2.00 | 5.93 | 6.56 |
| PP2×TP4 | 1.86 | 1.21 | 6.07 | 7.33 |
| PP4×TP2 | 3.72 | 0.83 | 7.55 | 10.08 |
| PP8 | 7.44 | 0.07 | 10.51 | 15.57 |

PP2×TP4 相比 TP8 的临界条件 80(tAR8−tAR4)> W/(8B)+tPP，B=1344时约11.75 μs/次；B=800时约19.66 μs/次。实际小包延迟、KV/Indexer、Engram、专家复用、有效访存和 batch size 会改变结果，不能将单并发 TPOT 外推为50并发实测吞吐。

## 6. 计算与容量约束

8B active ×2 FLOPs/parameter ×327680 tokens/s≈5.24 PFLOPS（仅主干近似）。以 RTX PRO 5000 2064 AI TOPS（稀疏 FP4 峰值口径）为示意，8卡稀疏 FP4 16.51 P、dense FP4 8.26 P、dense FP8 4.13 P，所需 dense FP4 利用率约63.5%。混合精度应分算子计算，若展开 FP8 则上述简化算力不足；不含长上下文 Indexer/Attention、Engram、排队。显存也要单独核算 KV、临时 buffer、CUDA Graph、权重与 offload；官方 vLLM recipe 对8×80GB也有内存优化要求，不能保证8×72GB原生权重直接驻留，更不能保证50×128K KV 全驻留。

## 7. PP 工程限制与选型

20+20 层切分时 Encoder 组承担近乎全部 Prefill 主干计算，Decoder 组约0.1%主干工作量加 Global KV；流水化仅减少空泡，不能修复固有失衡。14+26 对应70:30 Prefill、35:65 Decode；8+32 对应40:60、20:80；10+30 对应50:50、25:75。须同时核查显存与 KV source 边界（此前识别2/8/14/20，层索引语义需按引擎复核）。先前调研的 [#72508](https://github.com/vllm-project/vllm/issues/72508)、[#72986](https://github.com/vllm-project/vllm/pull/72986)、[#63106](https://github.com/vllm-project/vllm/pull/63106)、[#74457](https://github.com/vllm-project/vllm/issues/74457) 表明 PP 分区、KV Relay、bounded replay 和 DBO 尚需版本级核验；本次仅复核 RFC 内容，不声明其余 PR 当前合入状态。若禁用 bounded replay 导致全40层执行，128K TP8 1400 GiB、EP8 BF16 525 GiB、MXFP8 397.85 GiB、PP2×TP4 605 GiB、PP4×TP2 215 GiB、PP8 35 GiB。禁用 replay 是否一定退化全层取决于具体实现。

优先测试 TP8 基线 → PP2×TP4 组内通信 → PP2×EP4/TP8+EP8（Attention TP 与 MoE EP 混合须另算）→ Prefix Cache / 独立 Prefill 池。纯冷50并发20s 不应承诺；PP 降跨 Switch 压力不等于本地 TP/EP 带宽或算力已达标。

## 8. PoC 验收

```bash
nvidia-smi topo -m
nvidia-smi topo -p2p p
CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7 ./build/all_reduce_perf -b 8K -e 1G -f 2 -g 8
CUDA_VISIBLE_DEVICES=0,1,2,3 ./build/all_reduce_perf -b 8K -e 1G -f 2 -g 4
CUDA_VISIBLE_DEVICES=0,4 ./build/all_reduce_perf -b 8K -e 1G -f 2 -g 2
```

额外执行 P2P bandwidth latency、all-to-all、4×4 跨 Switch 同时传输，记录发送/接收方向、有效聚合带宽与 Root/NUMA/ACS/IOMMU、PCIe 计数。关注 10 KiB / 40 KiB decode、40 MiB /160 MiB chunk 消息。固定模型 checkpoint、引擎 commit、量化后端、KV dtype、chunk size、prefix 缓存、offload。测并发1/8/16/32/50、64K/128K，分别冷突发与稳态，记录 TTFT P50/P95/P99/max、TPOT、prefill throughput、HBM、PCIe、路由偏斜、KV Relay 与每 Stage 利用率。验收为50个请求全部 TTFT≤20s，另报分位数；先验证 logits/KV 正确性再比较性能。

## 9. 来源与复算

- [官方模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)、[config](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/main/config.json)、[1214 config](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/blob/main/config.json)
- [NVIDIA RTX PRO 5000](https://www.nvidia.com/en-us/products/workstations/professional-desktop-gpus/rtx-pro-5000/)、[PNY 72GB规格](https://www.pny.com/nvidia-rtx-pro-5000-72gb-blackwell)
- [vLLM recipes](https://github.com/vllm-project/vllm/blob/main/recipes/models/deepseek-ai/DeepSeek-V4.1-Flash.yaml)、[Ascend CED 模型指南](https://docs.vllm.ai/projects/ascend/en/v0.32.0rc/tutorials/models/DeepSeek-V4.1-Flash.html)
- [原始复算数据 CSV](../assets/deepseek-v41-flash-pcie-parallelism/bandwidth.csv)。所有通信值由本文公式生成，非 profiler 实测；实际拓扑和引擎版本待用户环境确认。
