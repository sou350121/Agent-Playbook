---
auto_generated: true
generated_at: "2026-12-09T05:45:40Z"
source_url: "https://huggingface.co/blog/qwen4"
signal_type: "significant_update"
---
# Qwen4-35B-A3B 开源：把 1M 上下文的原生多模态塞进本地机器 (Welcome Qwen 4: Cutting-edge intelligence on-device)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-09
>
> **项目/工具**: Qwen4-35B-A3B（Alibaba Qwen Team，Apache-2.0）
> **链接**: https://huggingface.co/blog/qwen4
> **核心定位**: 一个原生文本/图像/视频输入、32K 级显存就能跑的 ~35B MoE 模型，把 1M token 上下文从"云端旗舰专属"拉到"单机可自托管"。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Qwen 下一代混合架构的生产化落地——~35B 总参数、每 token 仅激活 ~3.8B，外加 ~20.5B 层内 n-gram 嵌入（合计约 56B），原生多模态 + 1M 上下文，Apache-2.0。
- **現在值得用嗎**：看場景。需要本地跑长上下文多模态 agent、且能接受 MoE 的显存/带宽门槛，值得立刻试；只是做普通文本 RAG 或纯 API 调用，没有换的理由。
- **適合場景**：本地/私有部署的多模态 agent 底座、长视频/长文档一次性理解、Apple Silicon 上的端侧推理、需要 reasoning_effort 细粒度调节的推理型应用。
- **不適合場景**：显存 < 32GB 的消费级设备（BF16 需要单张 H200 141GB）；依赖 LMCache 等外部 KV 缓存的部署；对 MTP 投机解码尚未适配的后端。
- **與 Qwen3.8-Flash-Next 的核心差異**：同一套混合架构从"架构预览"变成"生产版本"，并补齐 day-0 全生态支持（transformers / llama.cpp / vLLM / SGLang / MLX / TRL）。

## 是什么 / 解决什么问题

Qwen 上一代把"混合注意力 + MoE"作为架构预览塞进 Qwen3.8-Flash-Next，但真正的痛点是：这类模型通常只在云端旗舰上跑得起，开源社区拿到的往往是阉割版或延迟数周才有的推理支持。Qwen4-35B-A3B 解决的正是这个落差——把整套下一代设计一次性产品化，并在发布首日就跟进所有主流推理框架。

这不是"又一个大模型"，而是"本地 agent 底座换挡"。它的参数结构设计得像是在回答一个具体问题：如何在单机能承载的激活开销下，同时塞进 (1) 1M 上下文、(2) 原生图像与视频输入、(3) 可控的推理强度。

值得注意的取舍：模型名义上是 "35B"，但 20.5B 的 PLE 嵌入让总权重接近 56B。这意味着下载体积和存储压力不小，但推理时的算力开销被锁在 3.8B 激活量级——这是一个"用磁盘/内存换算力"的设计。

## 技术架构拆解

### 核心设计决策

- **四层循环 × 10 的文本解码器**：前 3 层用 Gated DeltaNet，在读取每个 token 时更新一个固定大小的记忆；第 4 层用 Qwen Sparse Attention（QSA），允许当前 token 回溯上下文中任意位置的个别 token。
- **QSA 的索引器分组**：小索引器把 token 按 4 个一组分组并对其 key 求平均，每个 query 最多挑选 512 组；随后注意力层在这些组内读取具体 token，加上最后一个未完成分组里的 token，最终最多选中 2,048 个 token（末尾再加最多 3 个）。
- **四条残差流 + 学习门控**：每个 token 以 2,048 维嵌入的 4 份副本起步，形成 4 条残差流；每个注意力/MoE 块之前用学习门控把 4 条流混成单一输入，8 个选中专家 + 共享专家处理后再按每条流各自的门控比例回流。
- **PLE 层（第二解码层）**：20.5B 参数的逐层嵌入表，每个 token 只读 16 行——8 次查询编码最近 2 个 token，另 8 次编码最近 3 个 token；16 个嵌入拼接后再用短卷积混入邻近模式。
- **视觉编码**：ViT 读入 16×16 patch，将 2×2 空间 patch 合并成一个视觉 token；视频按 2 fps 采样，相邻采样帧成对处理，帧对内 patch 可全互注意力。
- **MTP 投机解码内置**：GGUF 与 OMLX 都带多 token 预测草稿器，官方实测 3 个草稿 token 在 Apple M5 + Q4 量化下生成速度提升 22%。

### 与前版/竞品的关键差异

| 维度 | Qwen3.8-Flash-Next | Qwen4-35B-A3B |
|------|-------------------|---------------|
| 发布状态 | 架构预览 | 生产版本 + 开源权重 |
| 参数结构 | 预览级 | 256 路由专家，~35B 总 / ~3.8B 激活 / ~20.5B PLE |
| 上下文 | 未在产品化形态验证 | 1M token 原生上下文 |
| 多模态 | 待明确 | 原生文本 + 图像 + 视频 → 文本 |
| 推理生态 | 部分 | day-0：transformers / llama.cpp / vLLM / SGLang / MLX / TRL / Inference Endpoints |
| 许可 | — | Apache-2.0 |
| 部署门槛 | — | BF16 单张 H200 141GB；FP8 可上 H100 80GB (ml.p5.4xlarge) |

### 架构/信息流图

```
token ──┬──► 4× 残差流 (2048 维副本)
        │
        ▼
  [第 1-3 层: Gated DeltaNet]  ← 固定大小记忆，读取时更新
        │
        ▼
  [第 4 层: QSA]
        │  indexer: 4-token 分组 → 选 ≤512 组 → 展开 ≤2048 token
        ▼
  (以上 4 层模式 × 10 次)
        │
        ├─ 第二解码层: PLE 表 (20.5B) → 每 token 读 16 行 → 拼接 → 短卷积
        │
        ▼
  [MoE 块] 门控混合 4 流 → 8 路由专家 + 1 共享专家 → 按流门控回流
        │
        ▼
      输出 (可选 MTP drafter 加速)

图像/视频 ─► ViT (16×16 patch, 2×2 合并) ─► 视觉 token ─► 文本解码器
```

## 实用评估

### 什么场景值得用

- **本地多模态 agent**：原生图像/视频输入 + 1M 上下文，意味着可以把一整个屏幕录像或长文档一次性喂进去，省掉复杂的检索分段。
- **端侧/Apple Silicon 推理**：oMLX 提供 QSA 与门控残差的自定义 Metal kernel，且支持 PLE offload 到 SSD——这让 56B 总权重在统一内存机型上变得可行。
- **推理强度可调的 agent**：`reasoning_effort` 四档（xhigh/high/low/off），可以直接在 chat template 层切换——低延迟工具调用用 off，复杂规划用 xhigh。
- **需要可微调的底座**：TRL 的 AsyncGRPOTrainer + LoRA 配方完整给出（以网络安全告警分诊为例），可以直接在自己的任务上做 RL 后训练。

### 什么场景不值得用

- **消费级单卡（<32GB）**：官方自托管配方是单张 H200 141GB 跑 BF16，FP8 才降到 H100 80GB。想靠 GGUF 在 Mac 上跑，需要接受量化损失和 PLE offload 的磁盘 IO 开销。
- **依赖 LMCache 的部署**：官方明确说明 SageMaker 配方里需关闭 LMCache，因为混合注意力层不被支持。已有 KV 缓存优化基建的团队要重新评估。
- **纯文本短上下文场景**：35B MoE 的显存/带宽开销对这种任务是纯浪费，同级的小稠密模型更划算。

### 迁移成本

- **从 transformers 迁移**：极低。`AutoModelForMultimodalLM` + `AutoProcessor` 直接加载，`reasoning_effort` 走 chat template 参数。
- **从 Qwen3 系迁移到 vLLM/SGLang**：需要换成 `qwen4` 专用镜像与 `qwen4` 解析器（`--tool-call-parser qwen4 --reasoning-parser qwen4`），并配置 MTP 投机解码参数。属于配置级工作量，不是代码级改造。
- **从纯文本 pipeline 升级**：需要重构 `processor.apply_chat_template` 的调用方式以支持多模态 content 列表，视频还需额外安装 `torchcodec` 与 `ffmpeg`。

## 对你的意义

对 Agent + UI 方向：这把"多模态 agent 的本地底座"从假设变成可验证的选项。特别是 `reasoning_effort` 四档是一个很务实的设计——它把"用哪个模型"的决策降级成"用哪个档位"的决策，对 UI 层意味着可以按交互阶段动态切换推理强度，而不必维护两套模型。

对触觉 + VLA 方向：这不是 VLA 模型，但视频帧对处理（2 fps 采样 + 帧对全注意力）和固定大小记忆层（Gated DeltaNet）的思路，与时序触觉信号的处理有结构上的相似性。值得留意的是它在长时序输入上的效率取舍。

**建议**：如果手上有 H200/H100 可调，立刻跑 vLLM 配方验证工具调用与视频输入质量；如果只有 Apple Silicon，先用 Q4 GGUF + `--spec-type draft-mtp` 做可行性摸底，别直接上生产。

## 关键代码/配置片段

vLLM 单卡 BF16 启动（含 MTP 投机解码 + 工具调用 + 推理解析）：

```bash
docker run --gpus all --shm-size 16g -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN \
  vllm/vllm-openai:qwen4 \
  --model Qwen/Qwen4-35B-A3B \
  --trust-remote-code \
  --max-model-len auto \
  --kv-cache-dtype nvfp4 \
  --attention-config.indexer_kv_dtype fp8 \
  --enable-auto-tool-choice \
  --tool-call-parser qwen4 \
  --reasoning-parser qwen4 \
  --speculative-config '{"method": "mtp", "num_speculative_tokens": 2, "index_share_for_mtp_iteration": true}'
```

官方在该配置下的实测：单请求约 330 tokens/s（首 token 约 90ms），64 并发下服务端约 2,660 output tokens/s。

Apple Silicon 上开启 MTP 投机解码：

```bash
llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M --spec-type draft-mtp --spec-draft-n-max 3
```

transformers 下控制推理强度：

```python
inputs = processor.apply_chat_template(
    messages,
    add_generation_prompt=True,
    tokenize=True,
    return_dict=True,
    return_tensors="pt",
    reasoning_effort="off",  # "xhigh", "high", "low", or "off"
).to(model.device)
```

RL 后训练（TRL AsyncGRPOTrainer）实测结果：同一批 12 个 held-out CyberDefense Bench 任务，基座模型通过 4/12，update-50 适配器通过 6/12，update-100 适配器反而降到 3/12——早期 checkpoint 在样本上表现最好。这说明 RL 训练奖励上行不代表下游泛化同步上行，checkpoint 选择需要用留出集而非训练曲线。

> TODO: 模型卡中的具体 benchmark 数值（对比 Qwen3.8-Flash-Next 的分数）为图片形式，未能提取到文本，需人工核对。

---
[← Back to Deep Dives](./README.md)
