---
auto_generated: true
generated_at: "2026-12-12T08:03:59Z"
source_url: "https://github.com/MiniMax-AI/MiniMax-M4/releases"
signal_type: "significant_update"
---
# MiniMax M4 开源权重：用 MSA2 + MFlashKV 把 KV Cache 落到 SSD (MiniMax M4: Scaling Model Intelligence Under Compute Constraints — MSA2 & MFlashKV Co-Design)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-12
>
> **项目/工具**: MiniMax-M4（配套开源组件 MFlashKV）
> **链接**: https://github.com/MiniMax-AI/MiniMax-M4 （技术报告：https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf ；MFlashKV 代码：https://github.com/MiniMax-AI/MFlashKV）
> **核心定位**: 一个 2.74T 总参数 / 66B 激活参数的开放权重原生多模态 MoE 模型，主打长程编码与 Agentic 任务，并把"KV Cache 溢出到 SSD"从论文概念做成 MIT 许可的 C++/CUDA 实现

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：M4 是 MiniMax 的第三代旗舰开源权重模型；这次更新的真正主线不是"刷榜"，而是**模型-系统-硬件协同设计**——MSA2 负责把 KV 压小、MFlashKV 负责把冷 KV 放到 SSD，从而在 HBM 只有对手一半的国产加速器上跑出可比的解码吞吐。
- **現在值得用嗎**：看場景。如果你在做**白盒部署 / 私有化推理**，或需要**长上下文多轮 Agent 会话**的低成本并发，现在就值得看；如果只是要一个"最强编码模型"，闭源前沿（Claude Opus 5.5 / GPT-6 Sol / Gemini 4 Neon）仍在前面。
- **適合場景**：Agentic coding（SWE 类长任务）、百万 token 多轮会话、Ascend 950DT / 国产卡集群、需要自托管开权重模型的团队。
- **不適合場景**：追求极限正确率的前沿编码任务；无法运行 kernel module、无法独占 NVMe 控制器的通用云环境；没有内部评测能力、只能看论文榜单下决策的团队。
- **與前版/競品核心差異**：同为 2.7T 级开源模型，M4 是目前唯一把 **SSD 直连 KV offload** 作为一等公民设计并开源实现的；对比 Kimi K3.1 / GLM-5.3 / DeepSeek V4.1，它在 6 个核心 Agentic benchmark 上取开放权重第一，但差距在个位数百分点。

## 是什么 / 解决什么问题

长程 Agent 工作负载有一个结构性矛盾：**每条活跃请求的 KV Cache 会随着轨迹增长而线性膨胀**。技术报告写得很直白——"each active request accumulates a progressively larger KV cache as its trajectory grows, reducing the number of requests that fit in HBM and limiting request concurrency"。模型越大越糟：权重先吃掉一大块 HBM，留给活跃请求的空间更少，吞吐直接被压死。这个瓶颈不只影响线上服务，还影响**训练时的 rollout**。

更麻烦的是硬件多样性。报告明确说，很多加速器的 HBM 容量有限；而 MiniMax 的策略是把训练和部署摊到"heterogeneous compute pools"。论文给出的对比数字很刺眼：华为 Ascend 950DT 相对 GB300 只有 **0.50× HBM 容量（144 vs 288 GB）、0.50× HBM 带宽（4 vs 8 TB/s）、0.20× FP8 峰值、0.13× FP4 峰值（1 vs 5 PF）**。

M4 的应对是两条腿：

1. **MSA2（MiniMax Sparse Attention 2）** 在模型层面把 KV 本身的尺寸砍下来；
2. **MFlashKV** 在系统层面把装不进 HBM 的冷 KV 直接放到本地或远端 NVMe SSD，再由加速器 kernel 直接读写 4 KiB 块。

配套的还有 post-training 的 **scale-out-then-scale-in**：先并行训 28 个领域专精 RL expert（Code & Software Eng.、Reasoning & Science、Design、Computer Use、Agent、Infrastructure 等 7+ 领域），再用 **MOPD（multi-teacher on-policy distillation）** 蒸馏回一个统一模型。报告给的计算配比：mid-training 占预训练算力 20%，RL 占 21%，且 RL 收益"non-saturating"——从 1× 到 100× 相对 RL 算力，Composite Benchmark Index 仍在上升。

## 技术架构拆解

### 核心设计决策

**MSA2 的四个架构改动（对应报告 §2.1）：**

- **Shared-KV MQA + rotary-free values**：主分支用 128 个 query head（Hq=128）共享**单个 KV head**（Hkv=1），每 token 每层只缓存一个 256 维向量 `c_j`，K 和 V 共用。这一步把 per-token KV footprint 相对 MSA **压缩 4×**。
- **Value 不做 RoPE**：`k_j = [R_j c_Rj ; c_Nj]`，但 `v_j = c_Nj`，即 value 只取 192 维非旋转子空间。理由很硬：DeepSeek-V4 用 VO-RoPE 逆旋转来抵消绝对位置信息，但"such cancellation holds only in exact arithmetic"——BF16/FP8 下 rotary pair 里的 outlier 通道会产生不可逆舍入误差，尤其在同位置自注意力（j=i）上。少这 64 维就绕开了整个问题。
- **细粒度 block-sparse**：MSA 用 Bk=128、k=16；MSA2 改成 **Bk=16、k=128**，注意力预算仍是 2,048 token，但选择粒度细了 8×。因为 shared-KV MQA 已经在 query-head 维度上提供了算力密度，块大小不再需要为 kernel 算术强度买单。同时 16-token 块保证了内存段与 HBM / SSD 传输粒度对齐。
- **压缩多头的 indexer + lookahead**：Index Branch 用 16 个 index query head、单 key head（d_I=128），并对每 4 个连续 index key 做 learned pooling 压缩（`k̄_IW`），indexer 计算和 key-cache 存储再降 **4×**。更关键的是 **indexer lookahead**：层 n 的块选择在层 **n−2** 就算好，代价是选择基于 n−2 层的 residual stream。

**MFlashKV 的设计（对应报告 §3.3.2 + MFlashKV 仓库）：**

- **模型-存储协同**：完整历史放 SSD，HBM 只留活跃会话的压缩索引、pinned sink / local blocks 和热 KV。
- **读请求由 lookahead 驱动**：planner 直接吃 MSA2 lookahead 产出的真实块选择，按请求 × 层做去重、cache hit 解析、为缺失块预留 HBM slot；prefill 阶段的选择还会 pre-warm decode cache。
- **GPU 驱动异步 I/O**：提交 kernel 发出读请求后立刻返回，模型计算继续跑；消费 attention 前，另一完成 kernel 校验完成状态并在预留 HBM slot 建立可见性。报告特意强调"**No I/O polling kernel remains resident**"——不常驻轮询。
- **4 KiB 块 + 直连**：MFlashKV 让 CUDA kernel 直接读写 NVMe 上的 4 KiB 块。CUDA 路径由一个 GPU warp 驱动本地 NVMe 队列，或通过 DOCA GPUNetIO 走 RoCEv2 RC 队列对访问远端 SSD host；Ascend 950 AIV 路径走 UDMA 到本地 CPU URMA endpoint。每个 IoLink 独占一个 NVMe I/O 队列对，`submit_batches` / `finish_batches` 两阶段把首波请求在 submit 时发出，finish 时排空。

### 与前版/竞品的关键差异

| 维度 | MSA（M3 及旧方案） | MSA2（M4） |
|------|------------------|------------|
| KV head | 较多 KV head | Hkv=1，128 query head 共享（KV footprint −4×） |
| Value 位置编码 | 需 VO-RoPE 逆旋转抵消 | value 只用 192 维非旋转维度，无需抵消 |
| 块选择粒度 | Bk=128, k=16 | Bk=16, k=128（8× 更细） |
| Index cache | 全量 index key | 4:1 压缩 + FP16 选择分数 |
| 选择时机 | 当前层计算 | 层 n−2 lookahead，腾出 I/O 窗口 |

| 维度 | 常规 serving（HBM only） | M4 + MFlashKV |
|------|------------------------|---------------|
| 冷 KV 存放 | HBM，超限则排队或丢弃 | 本地/远端 NVMe SSD |
| 并发上限 | 受 HBM 容量锁死 | 由 SSD 容量决定 |
| I/O 开销 | 无 | SSD 读，但与计算重叠，靠 lookahead 提前 2 层 |
| 部署风险 | 低 | 需要独占 NVMe 控制器 / 内核模块 |

跨竞品（开放权重，M4 技术报告 Table 2）：

| 基准 | M4 | Kimi K3.1 | GLM-5.3 | DeepSeek V4.1-Flash-1017 |
|------|----|-----------|---------|--------------------------|
| FrontierCode-AA 2.0 | 33.0 | 25.5 | 28.2 | 21.6 |
| SWE-Marathon v1.2 | 44.0 | 39.2 | 29.2 | 32.9 |
| ProgramBench | 40.0 | 31.5 | 29.1 | 19.0 |
| Agent Arena | 1194.0 | 1682.0* | 1108.0 | 1361.0 |
| OSWorld v2.1 | 80.0 | — | — | — |

*注：Agent Arena 一栏的数值量纲在报告排版中与其他项混排，Kimi 1682 与 M4 1194 的对比含义需按报告原文表格核对，此处不作为结论使用。

报告自述：**30 个 benchmark 中 27 个取得开放权重最高分**；FrontierCode-AA 2.0 领先次优开源 **4.8 分**，SWE-Marathon 领先 **4.8 分**，ProgramBench 领先 **8.5 分**；在 Finance 类全部 7 项开源第一，Frontier Finance 64.1，距 Gemini 4 Neon 的 66.6 只差 2.5 分；YC-Bench 净worth 290 万美元，"matching Claude Opus 5.5 at the displayed precision"。

服务效率（报告 Fig.1）：**M4 (2.7T) 在 Ascend 950DT 上 100 tps/user 时达到 1,589 tps/chip**，在同等对比下 match GB300 上的小型 peer 模型，并高于所有 GB200 baseline（GB200/GB300 数据来自 SemiAnalysis InferenceX）。

### 架构/信息流图

```
预训练 (24K) ──► Mid-train Stage1 (192K) ──► Stage2 (1M) ──► SFT 冷启
     │                                                          │
     │        compute 分配：pretrain 100% | mid 20% | RL 21%   │
     └──────────────────────────────────────────────────────────┘
                              │
                    28 个领域 RL Expert（并行，多集群）
                              │
                     MOPD 多教师 on-policy 蒸馏
                              │
                        MiniMax-M4 (2.74T / 66B active)

推理路径（MFlashKV）：
  层 n−2 的 residual ─► Index Branch(lookahead) ─► 选中 16-token 块集合
                                                       │
                              planner: 去重 / cache hit / 预留 HBM slot
                                                       │
                        submit kernel ──► SSD I/O（4 KiB 块，异步）
                                                       │
                        层 n attention 前：completion kernel 校验可见性
                                                       │
                          Main Branch(sparse softmax over 2048 tokens)
```

## 实用评估

### 什么场景值得用

- **长上下文多轮 Agent 服务**：这是 MFlashKV 的唯一目标场景。多轮会话冷历史可以大到超过 HBM，只要 SSD 够快，并发上限就不再由 HBM 决定。报告明确写了这个方法同时缓解线上 serving 和训练 rollout 的瓶颈。
- **国产加速器集群**：953DT 上 0.13× FP4 峰值仍能对齐 GB300 peer，这对被算力约束的部署方是实打实的选项。如果你在 Ascend 生态里，M4 是目前少有认真做了 **Ascend AIV + UDMA** 后端并且开源出代码的 2.7T 级模型。
- **需要开放权重的私有化场景**：2.74T 总参数但只有 66B 激活，MoE 稀疏度高（384 routed experts + 1 shared，top-4），单 token 计算量可控。
- **reasoning effort 可调**：五档 low/medium/high/xhigh/max。报告数据显示 low→max 在 Code++、OSWorld v2.1、Frontier Finance 上分别提升 18.3 / 10.6 / 7.4 个百分点，代价是约 1.5× / 1.9× / 5.7× 的输出 token。这意味着成本可以被真正按任务类型拨。

### 什么场景不值得用

- **追求前沿正确率的编码任务**：报告自己承认"a capability gap relative to frontier proprietary models remains"。SWE-Marathon 上闭源的 Opus 5.5 是 73.3、GPT-6.2 Sol 72.5，M4 是 44.0——这不是可以靠 prompt 抹平的差距。
- **普通云主机 / 托管推理**：MFlashKV 的 target 端是 **kernel module（`mflashkv_target.ko`）**，会拿下 NVMe 控制器的独占权。要"unmount filesystems, disable swap, stop I/O to all its namespaces"，再 unbind 原生 nvme 驱动。托管环境、共享存储、容器里基本做不了。
- **写路径**：`write` 示例**绕过文件系统**，从 namespace 1 起点按 4 KiB 计数块，可能覆盖分区表或文件系统元数据。仓库原文警告："Overwriting metadata can make the entire filesystem unmountable. Rebinding the driver cannot undo a write." 这是离线专用盘的活，不是生产运维该碰的。
- **依赖简单部署的团队**：MFlashKV 的纯读路径要 4096 页大小、CUDA 12.2+、Hopper 或更新 GPU、可选 DOCA 3.4 + GPUDirect RDMA；Ascend 路径要 CANN 9.2.0 + hcomm 9.2.2 头文件 + 匹配的 ACLSHMEM 源码版本。依赖面很宽。
- **看论文榜单下决策**：所有跑分都是 MiniMax 自家 post-training 评测口径，报告里也用了内部基准（Code++ Internal、Banker Tool Bench、YC-Bench）。第三方复现尚未出现。

### 迁移成本

| 从 | 到 | 工作量 |
|----|----|--------|
| 其他开源 2T 级模型 | M4 | 中高。架构差异大（MSA2 需要对应 kernel），新 tokenizer / multimodal 输入管线，reasoning effort 参数要重新调。 |
| 自有 vLLM/SGLang 部署 | M4 + MFlashKV | 高。MFlashKV 不是 serving 框架插件，是自带 target 内核模块 + initiator 库的独立组件，需要独立 SSD、独占控制器、VM/裸机。 |
| GB300 集群 | Ascend 950DT 集群 | 高但收益明确。仓库已提供 Ascend 后端构建路径与 `check-deps` 检查，但"Passing this check does not verify hardware support or version compatibility"——需要硬件级验证。 |

> TODO: M4 权重的具体发布时间、SGLang / vLLM 官方支持状态、以及 MFlashKV 在真实 serving 框架里的吞吐数字，README 尚未给出（"We will release the weights soon"），需在权重实际发布后核实。

## 对你的意义

三个层面：

1. **Agent 架构层面**——"KV 不再被 HBM 锁死"这件事，对 Agent 系统的设计约束影响很大。以前长程 Agent 的记忆策略（摘要、压缩、外挂向量库）本质上都在绕"上下文不能太长"；如果 SSD-backed KV 变成标准做法，**完整轨迹保留**的代价会下降一个数量级。这跟你追的 A-003（多 Agent 协作走向工程实践）是同一个方向的推力。

2. **工程层面**——MFlashKV 的 lookahead 驱动 I/O 是个可复用的模式，不只用于 KV。**"在层 n−2 决定层 n 需要什么，然后用这两层的时间把数据搬进 HBM"** 这个思路,可以直接套用到专家权重 offload、工具结果预取、甚至 RAG 的预检索上。

3. **务实建议**：**观望 + 小规模验证**。不要现在就把它放进生产链路——权重还没正式发（"We will release the weights soon"），MFlashKV 的写路径带明确数据损坏风险，依赖面也宽。但值得做一件事：**clone MFlashKV，在一台有离线 NVMe 的机器上跑通 `read` 路径**。那个仓库（MIT、C++17、CUDA SM90+）是目前理解"加速器直读存储"最直接的教材，比读十篇论文有效。

## 关键代码/配置片段

MFlashKV 的构建与 Ascend 依赖检查（来自仓库 README，原文引用）：

```sh
# 依赖自检（不做硬件验证）
make -C src/ascend check-deps

# CUDA 本地路径构建
make -j cuda-local DEPTH=256

# Ascend 构建
source /path/to/cann/set_env.sh
export SHMEM_SRC=/path/to/shmem
export HCCP_INCLUDE=/path/to/hcomm/src/base_comm/resources/hccp/inc/network
make -j ascend
```

takeover 前的硬性前置（原文警告）：

```sh
# 必须先满足：unmount filesystems, disable swap,
# stop I/O to all namespaces, unbind native nvme driver
sudo insmod target/mflashkv_target.ko \
    bdfs="`SSD_BDF" serials="`SSD_SERIAL" \
    queue_count=1 queue_depth=256
```

架构关键参数（M4 技术报告 §4.2）：hidden 7,168，68 层（前 4 层 dense），所有 attention 层使用 MSA2，前 2 层省略 indexer lookahead；每层 128 query head + 1 KV head，head dim 256；主分支 block 16，每 query 检索 2,048 token；Index Branch 16 query head + 1 key head，head dim 128；MoE 层 384 routed experts + 1 shared，top-4 路由，expert FFN intermediate 5,120。

---
[← Back to Deep Dives](./README.md)
