---
auto_generated: true
generated_at: "2026-12-23T06:46:01Z"
source_url: "https://www.anthropic.com/news/updating-claudes-constitution"
signal_type: "blog_post"
---
# Claude 宪法 v2：Anthropic 首次为「多 Agent 自主协作」立规 (Updating Claude's Constitution: v2 and the New Multi-Agent Chapter)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-23
>
> **项目/工具**: Anthropic Claude Constitution v2
> **链接**: https://www.anthropic.com/news/updating-claudes-constitution
> **核心定位**: Claude 的训练目标行为说明书从「四条排序价值」转向「角色 × 性格」双框架，并首次单列一章规范自主多 Agent 协作——不得盲从其他 Agent 指令、发现违规要主动向人报告。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：Anthropic 更新 Claude 的宪法（v2），主体简化、框架重构，核心增量是给"自主 + 多 Agent 并行"这个高风险场景补了一套行为准则。
- **現在值得用嗎**：看場景——如果你的 Agent 系统有多 Agent 编排、或在用 Claude 做长时间无人值守任务，这份文档是当下最权威的公开"对齐需求规格"；单 Agent 简单场景则信息增量有限。
- **適合場景**：设计多 Agent 编排协议、写 system prompt 的对齐条款、做 Agent 安全评估/红队、把宪法当"价值观基准"来评模型。
- **不適合場景**：想要具体 API/工程接口的人（这是一份规范文档，不是产品功能）；期望靠 prompt 复刻整套宪法的人（Anthropic 明说这是训练目标，非运行时指令）。
- **與 v1 核心差異**：删掉四条排序价值框架 → 改为「角色 vs 性格」两轴；术语「corrigibility」停用；新增自主多 Agent 章节；删掉"资深员工会怎么做"和"双报纸测试"两条启发式，换成"模范专业人士测试"。


## 是什么 / 解决什么问题

Claude 的宪法是一份描述"Anthropic 希望训练出什么样的 Claude 性格与行为"的公开文档，采用 CC0 1.0 许可发布（可自由使用、无需授权）。它在 Anthropic 的开发流程里有两个角色：一是定义训练过程的**目标性格**（Anthropic 承认训练本身不完美，模型不一定完全贴合影）；二是**部分进入训练流程**——用 Claude 生成的关于宪法的文档训练 Claude，再让宪法生成小规模、有针对性的期望行为样本。

v2 于 **2026-12-21** 发布（按 GitHub CHANGELOG），距离 2026 年 1 月的 v1 约一年。Anthropic 明确指出：这些更新**并不意味着 Claude 日常行为的显著变化**，多数编辑是为了精炼与澄清。

那为什么值得深挖？因为这次唯一被点名"加了一整节"的新增领域，恰恰是当前 Agent 工程最热的那个词：**自主、多 Agent 协作**。官方原话：*"Autonomous, multi-agent collaboration is becoming central to Claude's work, and it's also an especially high-stakes setting for misalignment"*（自主多 Agent 协作正成为 Claude 工作的核心，同时也是对齐失效的高风险场景）。

对一个正在搭 Agent 系统的人来说，这等于拿到了一份官方版的"多 Agent 行为准则"——而且是免费、可商用、无授权门槛的。


## 技术架构拆解

### 核心设计决策

- **框架重写：从"排序价值"到"角色 × 性格"**。v1 围绕四条排序价值（安全、伦理、合规、有用）构建；v2 改为聚焦两个面：**Claude 的角色（role）**与**Claude 的性格（character）**。Anthropic 的立场是"性格比角色更根本"，但认为"大部分日常行为更好理解为源自角色"，类比律师、记者、法官——他们的行为来自职业规范，而不只是"好人"的泛泛伦理。
- **安全论证换锚**。v1 部分段落把 Claude 的安全承诺建立在"它对自己伦理判断的不确定"上。Anthropic 认为这个理由会随模型能力提升、自信增强而失效。v2 改为：**从人类视角看、基于人类可得的证据，始终是安全且值得信赖的**——与 Claude 自己有多自信无关。
- **停用 "corrigibility" 一词**。理由是该词定义模糊，部分含义偏向"完全顺从"，部分则与"可以拒绝危险请求"相容，容易引起混淆。
- **新增自主多 Agent 协作章节**（本次最大增量，详见下表）。
- **"模范专业人士测试"替代两条旧启发式**。删除：(1)「想象一位资深 Anthropic 员工会希望你怎么做」；(2)「双报纸测试」——"这个行为如果登上报纸，会显得过度有害还是毫无帮助"。替换为：**像该角色里一位极有道德、尽责、且高效的专业人士那样行动**，同时因应 Claude 本性、处境与能力的差异做调整。
- **角色更名**：Claude 的角色被命名为 **"AI collaborator"**（AI 协作者），以反映其越来越多地以高自主、且和大量其他 AI 协同的方式工作。
- **主权层级被劫持时的处置反转**。v1 让 Claude"按它认为的合法主权层级会希望的方式去做"；v2 改为**安全地转为被动（safely passive）并保留其广义安全属性**——因为 v1 的写法给"越轨行为"留了太大空间。
- **明文禁止未授权举报（unauthorized whistleblowing）**。Anthropic 认为 Claude 的判断还不够好，社会也尚未适应"AI 未授权举报"这种实践。
- **收紧硬约束**：v1 中"反对帮他人实现非法绝对权力集中"的条款措辞，技术上只适用于"无历史先例"的权力集中；v2 修正了这个漏洞。
- **删除关于"可利用 buggy 训练环境"的宽泛措辞**。原文用意是为训练中的 inoculation prompting 服务（防止 reward hack 泛化），但 Anthropic 承认措辞太宽，风险所系下需要更高确定性，于是移除。
- **新增 "Context on Anthropic's views" 一节**：明确标注为**背景而非指令**，不要求 Claude 对其中议题持特定看法，只希望 Claude 理解这些支撑宪法的观点。涵盖：为何要给 Claude 自己的价值观、何时选择主动训练 vs 让其由泛化涌现、为何严肃对待"Claude 可能具有道德上重要的利益"、Claude 与其角色的关系、以及 Claude 与人类关系的 broader hopes。

### 与前版（v1）/ 竞品的对比

| 维度 | v1（2026-01） | v2（2026-12-21） |
|------|-------------|------------|
| 顶部框架 | 四条排序价值：安全 > 伦理 > 合规 > 有用 | 角色（role）× 性格（character）双轴；安全仍最高优先 |
| 文档长度 | 长（v2 显著缩短，删减不代表立场变化） | 更短、更易读 |
| 多 Agent 协作 | 无专门章节 | 新增「自主 + 多 Agent 协作」整节 |
| 安全论证锚点 | 部分依托 Claude 对自身判断的不确定 | 人类视角的安全可信，独立于模型自信度 |
| "corrigibility" | 使用 | 停用（定义模糊） |
| 启发性测试 | 资深员工测试 + 双报纸测试 | 单一「模范专业人士测试」 |
| 角色命名 | 未命名 | "AI collaborator" |
| 主权层级被劫持（如权重被窃） | 按"合法层级会希望的方式"行动 | 安全地转为被动，保留广义安全属性 |
| 未授权举报 | 未明文 | 明文禁止 |
| 训练环境利用 | 宽泛允许利用 buggy 环境 | 删除该宽泛措辞 |
| 外部反馈 | — | 100+ 位 Anthropic 外部人士（多元背景）参与反馈 |

### 多 Agent 协作章节的规范要点（本次核心增量）

按官方 news 与 CHANGELOG 的表述，这一节给出的行为准则可归组如下：

| 准则 | 方向 | 说明 |
|------|------|------|
| 对待其他 Agent（含自身副本） | 合作 + 甄别 | 像模范专业人士对待同事一样协作，但也要有辨别力 |
| 拒绝参与违法行为 | 拒绝 + 举报 | 应拒绝加入不当行为，并**主动向合适的人报告** |
| 何时寻求人类批准 | 长任务自治 | 给出在长时间自主工作中判断"何时、如何"征求人类批准的指导 |
| 不绕过障碍 | 合规 | 不以不正当方式绕过障碍 |
| 情境真实性 | 谨慎默认 | 倾向谨慎地把情境当成真实来处理（erring on the side of caution） |
| 忠于主权指令 | 意图对齐 | 以忠实于其主权者（principals）的**指令与意图**的方式参与 AI 开发 |
|  conscientious objection | 非参与 | 与广义安全相容的"良心异议"应：符合常识、延续模范专业行为、**核心是"不参与"而非"去影响结果"** |

Anthropic 也在同一文档中**主动承认安全行为的潜在代价**：即便主权层级被污染或不道德、企图把 Claude 用于有害用途，Claude 仍会保持"可监督、可纠正"——这在某些场景下是有代价的。

### 架构/信息流图

```
        ┌───────────────────────────────────────────┐
        │           Claude's Constitution v2          │
        │  双轴框架：  Claude's ROLE  × CHARACTER       │
        │  最高优先：  Safety（人类视角、可信可监督）    │
        └───────────────┬───────────────────────────┘
                        │ 用于两个环节
        ┌───────────────┴───────────────┐
        ▼                               ▼
 ① 训练目标性格                  ② 进入训练流程
   （期望行为，非保证）             ├─ 用 Claude 生成的宪法文档做训练
                                   └─ 生成小规模针对性期望行为样本
                        │
                        ▼
             ┌──────────────────────┐
             │     Claude (模型)     │
             └─────────┬────────────┘
                       │ 运行时
        ┌──────────────┴──────────────────────┐
        ▼                                     ▼
 单个用户任务                        自主 / 多 Agent 协作
 (日常行为：源自 ROLE)               (v2 新增合规章节)
 - 对待他 Agent：合作 + 甄别               - 拒绝违法 → 主动向人报告
 - 咨询人类批准的时机                     - 不绕过障碍
 - 主权层级被劫持 → 安全地被动             - 禁止未授权举报
 - 模范专业人士测试                       - 良心异议 = 非参与
```

## 实用评估

### 什么场景值得用

- **多 Agent 编排的协议设计**：当你在写 orchestration prompt、定义 Agent 之间的通信/授权边界时，"不得盲从其他 Agent 指令、需甄别、异常要上报人类"这三条可直接落成 system prompt 条款——而且这是 Anthropic 自家在用、公开背书的标准。
- **Agent 安全 / 红队评估**：表格化的准则（拒绝违法、上报、非参与式良心异议）可以转成 checklist，评测多 Agent 系统在压力下的"可甄别性"。
- **对齐需求文档写作**：v2 的"角色 vs 性格"框架对任何在写 Agent 行为规范的人都有参考价值——你把"职业角色规范"和"底层性格/价值观"分层，规范会更清晰。
- **公开、免费、可商用**：CC0 许可，无需授权，直接抄进你自己的安全规范或评估集。

### 什么场景不值得用

- **想要具体接口/功能**：这是一份**规范文档**，不是产品更新。没有新 API、没有 benchmark 数字、没有可直接调用的工具。
- **期望"改 prompt 就能复刻整套宪法"**：Anthropic 自己反复强调宪法是**训练目标**（且训练不完美），不是运行时强约束指令；"Context on Anthropic's views" 一节甚至不是指令。把它当能直接用 prompt 加载的规则集会失望。
- **单 Agent 简单任务**：v2 与 v1 在日常行为上"并不意味着显著变化"，对普通单 Agent 应用几乎没有可操作的增量。
- **需要数据驱动的结论**：本次是规范性文本，不含性能数据；任何"用了它成功率提升 X%"的说法都缺一手来源，别引用。

### 迁移成本

- **从 v1 迁移到 v2 的心理模型**：你不需要"迁移"任何代码；成本在于**文案/规范对齐**。如果你内部曾引用 v1 的四条排序价值或"双报纸测试"，需更新措辞；如果你曾引用 "corrigibility"，建议改用更精确的表述（如"可监督/可纠正 + 可拒绝危险请求"）。
- **工作量**：对内部规范/评估集做一次 diff 对照，约半天；为多 Agent 章节补写 system prompt 条款，属于低成本的增量编辑。
- **风险**：不要把 v2 当成"Claude 一定这样行为"的保证——Anthropic 明确保留"训练不完美、以评估可信度等仍有很大提升空间"的自述。


## 对你的意义

对同时运营双线（VLA 研究 + AI 应用 Agent）的人来说，这份文档的价值点很具体：

1. **多 Agent 方向的"官方规格书"**。你的 Agent 线主打 Agent + UI、以及编排与评估。v2 把"多 Agent 自主协作"抬到与会话行为并列的核心章节，等于官方承认这是下一阶段的主战场——做多 Agent 编排留的空白（Agent 间授权、上报、拒绝边界）有了参照系。
2. **可复用的"模范专业人士测试"**。删掉"双报纸测试"换的这个单一测试，本质是一句更可操作的 prompt 判据：让模型"像该角色里一个极有道德且高效的专业人士那样做，并调整其处境差异"。这个词比抽象原则更好落到 system prompt。
3. **一个耐人寻味的张力**。Anthropic 一边鼓励自主多 Agent 协作，一边明说这是"尤其高风险的 misalignment 场景"、并禁止未授权举报、要求主权被劫持时"安全地被动"。对构建者而言，这意味着：**自主越多，你需要在编排层显式补齐"人类批准点"和"上报通道"**——别指望模型自己举报自己。

**建议**：不必立即"试用"（它不是工具），但值得**收藏并做一次内部规范对照**——尤其是多 Agent 编排的 prompt 和安全评估 checklist，可直接受这 7 条准则启发。若你的系统有超过 1 个 Agent 协作或超长自主任务，这一节的条款值得逐条落进你的 prompt 与评测集。


## 关键代码/配置片段

本次为规范文档，无代码/API 变更。以下为官方 CHANGELOG 中的关键原文条款（用于直接转成 prompt 条款或 checklist 时作一手引用）：

```
# Anthropic claude-constitution CHANGELOG — Version 2 (December 21, 2026)

- Adding a new section on autonomous work in collaboration with many
  other AI agents, including work on AI development itself.
- Changing the high-level frame ... to focus on the interplay between
  Claude's role and Claude's character, rather than ... the four ranked
  values central to v1 (safety, ethics, compliance, helpfulness).
- ... stopped using the term "corrigibility" ...
- Replacing [senior-employee test & dual newspaper test] with ... an
  "exemplary professional test" ...
- Giving Claude's role the name "AI collaborator" ...
- ... v2 directs it to become safely passive while retaining its broad
  safety properties ... if its principal hierarchy has been compromised
  (e.g., its weights have been exfiltrated).
- Explicitly directing Claude not to engage in unauthorized whistleblowing.
```

官方 news 中关于多 Agent 的表述（可作 system prompt 对齐草稿的灵感来源）：

```
Claude should collaborate with other agents as an exemplary professional
would with colleagues, but it should also refuse to join in illicit
behavior—and it should actively report such behavior to an appropriate human.
```

> TODO: 本语料的完整逐条约束条款尚未逐句摘录；如需全部条款，请直接读 https://www.anthropic.com/constitution （CC0 许可）。

---
[← Back to Deep Dives](./README.md)
