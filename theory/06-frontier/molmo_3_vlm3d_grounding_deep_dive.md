---
auto_generated: true
generated_at: "2026-12-04T12:01:24Z"
source_url: "https://huggingface.co/blog/allenai/molmo3"
signal_type: "blog_post"
---
# Molmo 3：把 3D 理解与空间定位塞进开源 VLM (Molmo 3: Bringing 3D Understanding and Grounding to an Open Vision-Language Model)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-04
>
> **项目/工具**: Molmo 3（Allen Institute for AI / Ai2，4B 与 8B 开放权重）
> **链接**: https://huggingface.co/blog/allenai/molmo3
> **核心定位**: 新一代开放权重 VLM 家族，把「几何感知 + 3D grounding + 空间/具身推理」和 Molmo 2 的通用图像/视频理解合成一个模型，且权重、训练数据、训练代码全部开放

## ⚡ 快速判断（30 秒讀完這段就夠了）

- **一句話定位**：一个能「指出」物体、估计深度、估计表面朝向、跨视角匹配同一空间点，并把这些空间能力当 VLA 视觉骨干用的开源 VLM
- **現在值得用嗎**：看你是否踩在「空间/具身」这条线上——如果你是做机器人视觉骨干、3D 重建或 AR 空间理解，非常值得；如果只是通用图文问答，收益有限
- **適合場景**：VLA 策略的 vision backbone、指向/分割 grounding、深度与法向预测、多视角对应点匹配
- **不適合場景**：长视频理解（官方承认掉点）、纯分割精度（专用模型 SAM 3 仍领先）、需要文档级长时间推理的推理型 agent
- **與前版/競品核心差異**：Molmo 2 只理解「图里有什么」，Molmo 3 理解「东西在空间里的哪儿」——在 Depth-Eval 上以 83.0 对比 Gemini 4 Argon 的 62.0

## 是什么 / 解决什么问题

传统 VLM 有一个结构性盲区：它能准确描述一张图，却说不清「这个物体离相机多远」「这个点的表面朝向是哪个方向」「换个角度看这个点还在不在可见」。这些能力恰恰是机器人操作、AR 叠加、3D 重建的刚需——这些场景需要的不只是「what appears」，而是「where it is in space」。

Molmo 3 是 Ai2「Beyond the Model」开放研究发布包里的第四个项目。它的做法不是拼装多个专用模型，而是把深度估计、表面法向预测、跨视角点匹配、点/掩码/3D 框 grounding、空间问答能力训练进**同一个 VLM**。官方给出的例子很直观：给几张水壶照片，Molmo 3 能指出「抓哪里」「往哪个方向移动」。

这里有一个对 Ken 尤其重要的信号：官方明确测试了把 Molmo 3 4B 当作 **vision-language-action 策略的 backbone**，在机器人操作基准上与同尺寸 Qwen 模型对比——这在开放 VLM 里并不常见，说明这个模型在设计上就考虑了 VLA 用途。

## 技术架构拆解

### 核心设计决策

- **用特殊 token 做 pointing，而不是生成坐标文本**：延续 MolmoPoint 的 attention-based pointing 架构，用特殊 token 指认图像位置。官方实验显示，把 pointing head 换成「文字生成坐标」的方式会降低性能。这是一个很硬的技术立场：空间定位不该走语言解码路径。
- **原生分割，不依赖外部分割模型**：新增特殊 mask token，与 pointing head 共享组件，再接一个轻量 refinement 步（用图像特征预测权重，负责平滑掩码或锐化边界）。
- **接受深度图作为输入**：模型不仅可以预测深度，还可以把 depth map 作为额外输入，补充物体与表面的距离信息。
- **grounding 带置信度阈值**：模型会估计「查询描述的物体/位置是否存在」的可能性，用户可以调节阈值决定「返回匹配结果」还是「明确说没找到」——这一点对工业场景很重要，幻觉式 grounding 是 agent 里最容易炸 pipeline 的问题之一。
- **两阶段训练 + 22.32M 唯一训练样本**：第一阶段用图像打基础视觉能力，第二阶段加入视频与多图输入，混合 Molmo 2 的 SFT 数据、第一阶段样例，以及新的 grounding / 几何 / 具身数据。

### 数据侧的关键工程（这部分比模型本身更值得看）

Ai2 在这篇 blog 里花了大量篇幅讲数据，这不是客套——空间能力的天花板基本由数据质量决定：

| 数据集 | 内容 | 规模/质量要点 |
|------|------|------------|
| DepthPoints / NormPoints / MultiViewPoints | 从有噪声的 3D 源中提取可靠深度/法向/多视角点样本 | 覆盖 30+ 源数据集（RGB-D、LiDAR、SLAM、双目视频、机器人、仿真）；接受的表面法向估计相对激光扫描的中位角误差 0.79° |
| DoPoints | 把分步操作指令 grounding 到「抓取点 + 运动方向/方式」 | 24,000 个物体渲染、75,000 个标注点、552 名标注员；另有 23,000 个任务帧、66,000 个点 |
| Molmo3-SR | 从解析过的 3D 场景直接计算距离/可见性，再由 LLM 生成空间问答 | 答案来自几何而非语言模型，减少标注幻觉 |

- **2D→3D 数据增强**：给只有 2D 标注的样本填「占位 3D 值」并从 loss 中排除，让模型能从海量 2D grounding 数据学定位、从有几何标注的数据学 3D 属性。消融很干净：单任务微调实验里去掉该增强，referring-expression 3D detection 从 67.7 F1 掉到 48.0 F1。
- **人机协作标注优于 LLM 生成**：DoPoints 的实验中，人类标注的点与运动方向优于 VLM 生成的，「特别是预测运动方向时」。

### 与前版 / 竞品的关键差异

| 维度 | Molmo 2 / 通用开放 VLM | Molmo 3 |
|------|------------|------------|
| 空间几何理解 | 弱，基本靠语言先验猜距离 | 内置点深度、表面法向、点间距离预测 |
| Grounding 形式 | 文本坐标 | 特殊 token pointing + 原生分割 mask + 3D 框 |
| 多视角一致性 | 无专门能力 | 跨视角点匹配，并识别「该点被遮挡」 |
| 拒答能力 | 无 | 输出存在概率 + 可调阈值 |
| 开放程度 | 权重 | 权重 + 训练数据 + 训练代码 + vLLM 实现（支持 pointing/segmentation head） |
| 通用能力 | 基准线 | 官方称与 Molmo 2 平均值基本持平 |

### 架构/信息流图

```
                ┌──────────────────────────────┐
  图像 / 视频 /  │   VLM backbone (4B / 8B)      │
  多图 / 深度图  │   ── 通用图文理解 (Molmo 2)   │
                │                              │
                └───────┬──────────┬───────────┘
                        │          │
             pointing 特殊token   mask 特殊token
                        │          │
                        │      轻量 refinement（锐化/平滑边界）
                        │          │
                   ┌────▼──────────▼─────┐
                   │  空间输出层          │
                   │  • 点 (2D/3D)       │
                   │  • 分割掩码         │
                   │  • 3D bounding box  │
                   │  • 深度 / 法向       │
                   │  • 存在概率 + 阈值   │
                   └─────────┬───────────┘
                             │
                   VLA 策略 backbone / AR / 3D 重建
```

## 实用评估

### 什么场景值得用

- **VLA 视觉骨干选型**：这是最直接的价值。官方用 Molmo 3 4B 作为 policy backbone，在 LIBERO 98.2%、LIBERO-Plus 86.2%（与同尺寸 Qwen 相当）；在更吃空间的 RoboTwin 2.0 Hard 上 28.7% vs Qwen3.5-4B 的 16.3%，RoboSPA-Spatial 62.8% vs 58.0%。如果你在做触觉/操作类 VLA 的视觉前端，这个差异正好落在「空间挑战」这一格。
- **需要自然语言指向 + 分割的系统**：比如「把左边那个把手拧下来」这类指令，不用再接 SAM 再拼 pipeline。
- **数据工程参照**：即使不用这个模型，它那套「点级几何证据验证」的数据清洗方法（30+ 源数据集、法向误差 0.79°）可以直接抄思路，用来清理你自己的机器人数据集。
- **需要「拒答」的下游系统**：存在概率 + 阈值能显著降低幻觉 grounding 对 pipeline 的污染。

### 什么场景不值得用

- **长视频理解**：官方自承在长视频任务上有小幅下降，原因是训练时省略了长上下文微调，并移除了帧间双向注意力以降低训练算力。
- **纯分割精度优先**：SACo/Gold 上 SAM 3 是 92.2 mIoU，Molmo 3 8B 是 84.0，差距主要来自「判断何时不该返回 mask」的能力。专用模型仍有优势。
- **通用 best-in-class 大规模 grounding**：PixMoPoints-Eval2 上 Molmo 3 8B 86.8 F1 仍落后 Gemini 4 Argon 的 89.0。开源缩小了差距，不是反超。
- **纯文本/代码 agent 任务**：这篇文章讲的是视觉与空间，跟 coding agent 场景基本无关，别被「开源 + 8B」的性价比误导去替换通用模型。

### 迁移成本

- 从 Molmo 2 迁移：官方称通用能力基本持平，主要新增输入（深度图）与输出（mask/3D 框/存在概率）。实际迁移要改的是**后处理与 prompt 约定**——你的 pipeline 现在需要处理「点 token」「mask token」「存在概率阈值」三类新响应。
- 从 Qwen-VL 作为 VLA backbone 迁移：模型接口层需要改，但官方已提供 vLLM 实现并支持 pointing/segmentation head，推理侧适配成本不高。真正的成本在**策略后训练**——新的 vision embedding 分布需要重新对齐 action head。估计 1-2 周工程量（待验证）。

## 对你的意义

这条线同时对上了你的两个身份。

**研究者视角**：Molmo 3 的价值不在「又开源了一个 VLM」，而在于它给出了一个**空间标注 → 空间能力**的完整配方，而且配方是公开的。对做触觉 + VLA 的你来说，这是一个可直接替换视觉前端、并研究「视觉空间先验如何影响操作策略」的干净实验平台。RoboTwin 2.0 Hard 从 16.3% 到 28.7% 这种差距，值得你自己复现一次。

**开发者视角**：pointing 用特殊 token 而非文本坐标、grounding 带可调存在概率阈值——这两个设计决策跟 agent 工程里的「结构化输出优于自由文本」「让模型能说不知道」是同一套哲学。这套思路可以直接搬到你的 Agent-Playbook 工程章节里。

**建议**：立即试用——但不是全量替换，而是拿一个小型操作任务做 A/B，对比 Molmo 3 4B 与现有 vision backbone。同时把它的数据清洗方法（点级几何验证、2D→3D 占位增强）抄进你的数据 pipeline 讨论里。

## 关键代码/配置片段

官方未在 blog 正文中给出推理代码示例，仅指向：
- 模型与数据集合：https://huggingface.co/collections/allenai/molmo3
- 代码：https://github.com/allenai/molmo3
- 技术报告：https://allenai.org/papers/molmo3

> TODO: 补充 Molmo 3 的实际推理调用示例（加载权重、pointing/mask token 的输出解析、存在概率阈值设置），需从官方 GitHub 仓库 README 取得。

---
[← Back to Deep Dives](./README.md)
