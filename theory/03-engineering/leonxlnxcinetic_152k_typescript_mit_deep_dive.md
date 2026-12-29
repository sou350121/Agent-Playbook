---
auto_generated: true
generated_at: "2026-12-29T06:45:42Z"
source_url: "https://github.com/Leonxlnx/cinetic/releases/tag/v3.1.0"
signal_type: "blog_post"
---
# Cinetic Studio 3.1：把「动效设计」做成 coding agent 的 Skill (Cinetic Studio 3.1 — Motion Design as a Coding-Agent Skill)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-29
>
> **项目/工具**: Leonxlnx/cinetic（Cinetic Studio）
> **链接**: https://github.com/Leonxlnx/cinetic/releases/tag/v3.1.0
> **核心定位**: 一个给 coding agent 用的「动效设计 Skill」——agent 写脚本、看画面、按节拍剪片、检查导出，交付的既是成片也是可改代码。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Cinetic Studio 是装进 coding agent（Codex CLI / Claude Code）里的 motion design skill；v3.1 补上了「文字跟人声对拍」「文字里嵌动态画面」「沿路径排字」三块，并大幅扩展本地自检工具。
- **現在值得用嗎**：看场景。你已经在用 coding agent 做产品/launch 视频，值得；只是想要个即时可用的动效编辑器，不值得——它是代码管线，不是 GUI 工具。
- **適合場景**：产品 launch film、feature demo、无声解释视频（solar eclipse、文字变化这类「概念可视化」）。
- **不適合場景**：需要真人出镜/实拍剪辑、需要非技术运营直接上手、没有 Python 3.10+/FFmpeg 环境的机器。
- **與 Cinetic 2 核心差異**：v2 是 Remotion kit（React 写视频）；v3.1 的 Studio 是「skill + 本地 Python 工具链」，多了 timing editor、像素级自检与成片验收闭环，v2 项目仍保留原 Remotion 流程。

## 是什么 / 解决什么问题

以往让 AI 生成视频，卡在两个点上：一是**产出不可验收**——AI 写完代码渲染出来「对不对」没人能自动判断；二是**交付物不可改**——给个 mp4，想改一个词就得重来。

Cinetic Studio 的做法是把一整套动效设计方法拆成 skill 文档 + 本地 Python 工具，塞进 coding agent 的 skills 目录。agent 拿到的不是"帮我生成视频"的黑盒，而是：

- **方法层**：motion-design / launch / type-and-vfx / effects 等参考文档，教 agent 如何围绕一句文案构建场景、决定先动什么、什么在镜头切换时保持不动；
- **工具层**：Skia + uharfbuzz + OpenCV + FFmpeg 组成的本地绘图/音频/审核工具，可算 baseline、字距、轮廓、遮挡、接触点；
- **验收层**：`tempo.py` 找最弱秒、`study.py --region` 对比阅读区内外运动、review player 逐帧看 transition。

v3.1 是 3.x 线上的一次增强版：**Added** 有 9 条大块、**Changed** 有 3 条，重点是「让文字和人声/波形精确对拍」（Phrasing）、「把画面装进文字里」（`footage.clip` / `footage.fill` / `lettering.ink_window`）、「沿曲线/变形插图排字」（`graphic.py`），以及一个用 96 帧可步进、离线可播的 `fx_preview.py --html` 来审 transition。

## 技术架构拆解

### 核心设计决策

- **Skill 而非 app**：核心交付是 `skills/cinetic-studio` 目录，agent 读完 SKILL.md 自己选工具、写脚本。安装方式三条并行：`npx skills add`、ZIP、`.skill` 文件；另有 Codex CLI / Claude Code 插件市场入口。
- **用真像素检查，不靠 LLM 猜**：`graphic.contacts` 找两个填充路径共享像素或过近的接触点；`graphic.visibility` 检查某个词未被遮住的分数；`graphic.seam` 比较剪辑切点两侧同一时刻的差并保存差分图。这些指标交给 agent，让 agent 用「测得的值」自修，而非用感官描述。
- **音频以真实峰值为准**：`stage.finish` 解码 AAC 后检查 true peak，若编码抬高超过设定 ceiling，混音器从原始 PCM 重剪、复制画面、报告实测结果——用测量替代"应该没问题"。
- **一次只盯一个镜头**：review player 循环 approach / contact / result 三段，可查邻帧、对比「意图接触点」和「最大画面变化」，还能按 beat 加 lead 来发现连续涌出同一元素（标题、界面、物体）的段落。
- **向后兼容**：`Changed` 明说现有 Cinetic 2 项目保留原 Remotion 流程；v3.1 新增能力是「新片用 Studio，旧项目继续 cinetic」。

### 与前版/竞品的关键差异

| 维度 | Cinetic 2（Remotion kit） | Cinetic Studio 3.1 |
|------|---------------------------|--------------------|
| 实现路径 | React 组件写视频（Remotion） | agent skill + 本地 Python 工具（Skia/OpenCV/FFmpeg） |
| 文字与人声 | 需手写时间轴 | Phrasing 编辑器拖词对波形，可复制 Python 动画或存 HTML 镜头 |
| 画面嵌字 | 无 | `footage.clip` / `footage.fill` 在词内放动态镜头，按帧裁、按呈现时间寻址 |
| 自检 | 渲染后人工看 | 像素级接触/遮挡/切点差 + 实测真峰值 |
| 交付物 | 代码组件 | 成片 + 可改代码 + 可离线播的 HTML 镜头 |
| 格式 | 默认继承 Remotion 配置 | 默认 1920×1080 @ 60 fps，可在 brief 中指定尺寸/时长 |

### 架构/信息流图

```
brief → agent 读 SKILL.md + references/
         ├── 方法层: motion-design / launch / type-and-vfx / effects
         └── 工具层:
               graphic.py      (排字/沿路径/变形/轮廓 resolve)
               graphic_study.py --font --sheet   (8 秒 color study)
               launch_study.py                   (14 秒 silent launch)
               fx_preview.py --html moves.html   (9 种效果离线预览, 96 帧步进)
               study.py --region --every         (阅读区内外运动对比)
               tempo.py --out pace.json          (找最弱秒)
         → 渲染: canvas_movie.py (still / silent MP4, Playwright 可选)
         → 审核: review player (邻帧/接触点/最大变化/beat lead)
         → stage.finish: 解 AAC → 查 true peak → 超限则从 PCM 重剪
         → 交付: film + code (+ .skill / ZIP / HTML shot)
```

## 实用评估

### 什么场景值得用

- **产品 launch / feature demo 靠代码管线出片**：launch_study.py 就是一个 14 秒静默 launch 的样例，词从两个插图肖像里出来、展开源、再重排成任务——给 coding agent 一个"从一句文案到成片"的可复现范例。
- **需要「有说法」的无声解释片**：官方 brief 示例是"为什么不是每月都有日食——展示月球的影子，无声讲清楚"，这类需要物理关系可视化、不需要人声的场景，Studio 的 sketch→review 闭环比较对味。
- **需要事后改词**：改 `ink = "Cobalt"` → `"Coral"`、渲染单帧验色板，再跑全片——v3 这套「可改代码」设计正好避开了"改一个词重跑一切"。

### 什么场景不值得用

- **有真人/实拍素材的剪辑**：工具围绕 Skia 矢量绘图与排版，不是 NLE；素材主要是 Canvas 绘制和设计好的插图/录屏。
- **需要非技术同事直接操作**：装它有 `npx skills add`、`codex plugin`、`/plugin install` 三种门槛；跑本地工具还要 Python 3.10+、FFmpeg(libx264 + ffprobe)、numpy/scipy/skia-python/uharfbuzz/opencv-python-headless 全套。
- **没有 Node/agent skills 机制的 bare Claude 对话**：你必须把 `skills/cinetic-studio` 整个目录拷进 agent skills 目录（且保持目录名和内容完整），否则 skill 加载不了。
- **画幅与帧率被硬约束的合规交付**：默认 1920×1080@60fps，虽可在 brief 指定，但先确认你的管线能接管。

### 迁移成本

| 起点 | 要做什么 | 工作量估计 |
|------|---------|-----------|
| 全新项目 | `npx skills add Leonxlnx/cinetic --skill cinetic-studio` → 按 brief 说 `$cinetic-studio` | 分钟级 + 依赖安装 |
| Codex CLI | `codex plugin marketplace add Leonxlnx/cinetic` + `codex plugin add cinetic@cinetic` | 两条命令 |
| Claude Code | `/plugin marketplace add Leonxlnx/cinetic` + `/plugin install cinetic@cinetic`（**一次一条**） | 两条命令 |
| 已有 Cinetic 2 项目 | 不动；Studio 与 Remotion kit 并存于插件里，新片再用 Studio | 0（官方明确保留） |

## 对你的意义

Ken 这条线聚焦的是 **AI App 工程**（Agent + UI、RAG、LLMOps），Cinetic 3.1 有两层可借：

1. **「Skill 作为可交付物」的可复用范式**：把领域知识拆成 SKILL.md + references/ + 本地可执行工具 + eval（`python evals/studio.py` 跑隔离副本，覆盖 compositor、lettering、audio 对比、编码与导出审核）。这套「skill + 工具 + eval」的结构可以直接迁移到任何垂直领域 Skill——你现有的 Agent-Playbook 分类里正好缺一个「Skill 打包与验证」的工程条目。
2. **验收闭环的启发**：它用像素接触、遮挡分数、true peak 实测把「好看」翻译成可测指标——这才是 skill 类 agent 从"能生成"走到"能验收"的关键。如果后续要做可视化/Skill 类工具的 deep dive，这套指标设计值得逐条对照。

**建议**：如果你近期要用 coding agent 出任何产品视频/演示片，立刻试（成本也就是三条命令）；否则先在 Playbook 里记一笔，等做 Skill 类评估时当参考样本。

## 关键代码/配置片段

安装（官方 README）：

```
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

本地渲染依赖（官方 README）：

```
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

渲染 color study / 离线预览 transition / 度量节奏（官方 README）：

```
python skills/cinetic-studio/scripts/graphic_study.py --font "fonts/Medium.ttf" --sheet out/Blue.png --movie out/Blue.mp4
python skills/cinetic-studio/scripts/fx_preview.py --html out/moves.html
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

跑 Studio 隔离副本的 eval（官方 README）：

```
python evals/studio.py
```

改一个词看全局（官方 README 的 Jump 示例）：

```
在 examples/jump 里把 ink = "Cobalt" 改为 ink = "Coral"
```

> TODO: 未逐条核实每个工具的源码实现细节（prefetch 只拿到 HTML 页面；release notes 与 README 均为官方原文）。release notes 未给出任何 benchmark 数字或安装量，文中「⭐15.2k」来自监控候选的元数据，非官方宣称。

## 📌 AI Agent 假设追踪

| 假设 | 方向 | 关联说明 |
|------|------|----------|
| A-002: Agentic Coding 在初级任务达 80% 成功率 | 支持 | Cinetic Studio 3.1 把"写动效脚本→渲染→像素级自检→导出"串成 agent 可闭环的流水线，是 agentic coding 向创作类「初级任务」扩张的实证样本；是否达 80% 成功率无公开 benchmark，待验证。 |

---
[← Back to Deep Dives](./README.md)
