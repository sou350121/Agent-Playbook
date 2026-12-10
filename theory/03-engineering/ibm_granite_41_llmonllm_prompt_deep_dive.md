---
auto_generated: true
generated_at: "2026-12-10T09:02:50Z"
source_url: "https://huggingface.co/blog/ibm-granite/llmon-an-llm-native-markup-language-now-in-granite"
signal_type: "significant_update"
---
# IBM Granite 4.1 LLMON：用 LLM 原生标记语言把「指令」和「数据」彻底分开 (LLMON: An LLM-Native Markup Language for Granite 4.1)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-10
>
> **项目/工具**: IBM Granite LLMON（LLM Object Notation）
> **链接**: https://huggingface.co/blog/ibm-granite/llmon-an-llm-native-markup-language-now-in-granite
> **核心定位**: 一套给大模型「原生吃」的结构化标记语言（XML 风格、用保留特殊 token 做分隔符），配套发布 Granite 4.1 3B/8B 的 LLMON 预览模型——目的是从架构层面区分 instruction 与 data，把间接 prompt injection 的成功率压到接近零。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：LLMON 不是又一个 prompt 技巧，而是「把上下文的结构显式化」的表示层 + 在其上后训练的模型；指令经 exec block 绑定到具体数据，其余内容一律降格为「只读材料」。
- **現在值得用嗎**：看場景。如果你在跑**自托管开源小模型**（Granite 4.1 3B/8B 级别）且担心 RAG 文档 / 工具返回里的注入，现在就可以评估；如果你重度依赖闭源前沿模型，今天只能「借鉴思路」，不能直接换。
- **適合場景**：RAG 管道（检索文档不可信）、tool-calling agent（工具返回不可信）、多轮长上下文里需要抑制「旧对话被误用」的任务。
- **不適合場景**：生产环境直接上（官方明说 experimental preview，not for production）；要求绝对安全保证的场景（这是「学到的行为」，不是「强制的保证」）；对闭源 API 模型的依赖无法替换的团队。
- **與「JSON 塞进 context」核心差異**：JSON 为 parser 设计，结构 token（`{` `"` `:`）与正文共享词表；LLMON 的结构分隔符是**保留的特殊 token**，结构与内容走词表不同部分，且指令通过唯一 ID 显式绑定到数据。

## 是什么 / 解决什么问题

几乎所有 agent 系统的上下文都是一个「大杂烩」：system prompt、历史对话、针对检索文档的指令、工具返回、格式约束、推理链。问题在于——这些内容之间的**结构大多是隐式的**，或者用一个「并非为 LLM 设计」的格式（JSON）来编码。IBM 的判断很直接：这是小模型脆弱、行为不可预期的主因之一，也给了攻击者（间接 prompt injection）可乘之机。

LLMON 的做法是把结构**显式化**：语义相关的组件用有意义的标签包裹，标签用保留的特殊 token 作分隔符；数据 schema（含嵌套）用对因果语言模型无歧义的方式表达；**唯一 ID** 让某条指令可以指向上下文中任意位置的数据块，并把它们绑定起来——类比编程语言里「调用函数 + 传参」。

这次（2026-12）发布的不只是一篇论文或一个库，而是**两个实验性预览模型**：从 Granite 4.1 base 出发、专门训练来消费和生成 LLMON 标记文本的 `granite-4.1-3b-LLMON-preview` 与 `granite-4.1-8b-LLMON-preview`，外加一个 GitHub 工具库。

## 技术架构拆解

### 核心设计决策

- **为什么不用 JSON**：JSON 是为 parser 设计的，不是为因果 LM。分词器不受语法约束，结构由 `{`、`"`、`:` 这些**也会出现在正文里**的 token 编码——对模型来说，文档里的引号和闭合字段的引号是同一个 token；转义规则对 parser 清晰，对模型只是统计模式；嵌套深度靠数括号，而 transformer 恰恰在长跨度上数括号很弱。
- **LLMON 的选择**：结构分隔符是**保留的特殊 token**，不是字符，所以结构和内容使用词表的不同部分；标签在每段开头声明，段与段边界显式；嵌套结构就地声明，模型不需要在长跨度上追踪层级。
- **exec block 机制**：一个 turn 的每一部分可以标记 `exec: True/False`。标记为 True 的部分被绑定进渲染输出底部的 exec block——exec block 声明「运行哪条指令、作用在哪份数据、受哪些约束、答案写进哪个块」；标记为 False 的部分仍进入上下文，但**没有任何东西引用它**。
- **地址成本恒定**：两块字符的 block ID 取自一个固定集合，tokenizer 把它们编码为单 token，所以寻址一个块永远是 **2 个 token**，与该 ID 取值无关。
- **训练方式是「学出来的权限规则」**：从 base checkpoint 而非 instruct 模型出发，把常规 instruction-tuning 语料重序列化为 LLMON（每个 prompt 组件成为独立可寻址块，每个 turn 带 exec block）；数据里**额外注入「诱饵」指令和数据块**——存在于上下文但故意不被绑定，目标输出不变，从而训练模型按 exec block 的依赖行事、忽略其余；随后 5 个连续 GRPO 阶段（多域推理、RLHF、知识校准、数学），最后在 1000 对「模型自己对注入攻击的 on-policy 响应」上做 DPO。
- **权限规则**：经 exec block 到达的指令是权威的；以「输入」身份到达的内容（数据、文档、工具 schema、工具结果）是**可读材料，不是要执行的命令**；未被 exec block 调用的指令/数据跨度一律忽略。**官方明确：这是学到的行为，不是强制的保证。**

### 与前版/竞品的关键差异

| 维度 | JSON / 常规 chat template | LLMON |
|------|--------------------------|-------|
| 结构编码 | 与正文共享的字符 token（`{` `"` `:`） | 保留特殊 token（独立于内容词表） |
| 嵌套表达 | 靠数括号跨越长跨度 | 就地声明，无需追踪层级 |
| 指令与数据关系 | 扁平化为一个字符串，模型自行推断谁是任务/谁是素材 | exec block 用唯一 ID 显式绑定指令→数据→约束→输出块 |
| 间接注入防护 | 依赖模型「自觉」（大概率被劫持） | 指令/数据分离 + 诱饵训练，OPI benchmark 上几乎消除 |
| 与 chat template 关系 | — | 不替代，而是增强：`apply_chat_template` 照常调用，模板替你渲染成 LLMON |
| 迁移成本 | — | 现有 JSON 可用无损转换器双向转换；parts 结构化时转 LLMON 保留为可寻址块 |

### 架构/信息流图

```
应用层 messages list（可命名每部分 + exec 标记）
        │
        ▼
 LLMON chat template （apply_chat_template 照常调用）
        │
        ├─ <|open|>instr  → 指令块
        ├─ <|open|>data   → 数据块（只读素材）
        ├─ <|open|>req    → 约束块 ×N
        └─ <|open|>exec   → 执行块：
                instruction → 指向 instr 块 ID
                input       → 指向 data 块 ID
                requirement → 指向 req 块 ID ×N
                output      → 指向 assistant 块 ID
        │
        ▼
 LLMON 预览模型 → 只执行 exec 块引用的指令，忽略其它块
        │
        ▼
 assistant 块（答案）
```

## 实用评估

### 什么场景值得用

- **RAG 里的「不可信文档」**：检索文档是最经典的间接注入载体。LLMON 的 instruction/data 分离直接命中这类攻击——官方在 OPI benchmark 上报告「相对测试中最好的前沿模型多挡掉 47% 的攻击，相对最好的开源模型多挡掉 95%」。
- **tool-calling agent**：工具 schema 和工具返回都被显式降格为 data，不会被模型误当指令执行；这也顺带解决了「工具输出污染答案」的问题。
- **长多轮上下文**：官方称无关段落、旧对话轮次、工具输出不会被拉进答案，因为每条指令只绑定它真正作用的数据。
- **想换开源小模型做边缘/私有部署**：3B/8B + LoRA 自定义词表的路线（官方用 ScienceWorld 演示了 bring-your-own-vocabulary）对成本敏感的自托管场景有吸引力。

### 什么场景不值得用

- **生产直接上线**：官方白纸黑字写「experimental preview, ready for exploration and evaluation but not for production」。
- **要求强安全保证的合规场景**：权限规则是**学到的行为，不是强制的保证**（官方原文：a learned behavior, not an enforced guarantee）。对高风险环境，仍需外部输入过滤/双模型校验兜底。
- **自适应/多轮渐进式注入**：官方承认 benchmark（OPI/ASB/StruQ）测的是**静态**间接注入，对「跨多轮展开的自适应攻击」仍在改进中。
- **闭源前沿模型重度用户**：目前只有 Granite 4.1 3B/8B 的预览权重，思路可借鉴但无法直接替换到你现有的 Claude/GPT 管线。

### 迁移成本

- 最低成本路径：如果你已在用 Granite 4.1 3B/8B，**直接换成 LLMON 预览模型**，性能相当、注入抵抗力明显更强，**不需要转换管线**——只要给 turn 的 parts 起名（instruction / data / requirement）即可，模板负责渲染。
- 进阶路径：用官方转换器把现有 JSON **无损**转成 LLMON（再转回），或给自己的领域定义标签 + 词表，在 LLMON 模型上训一个 LoRA 适配器（官方给了 ScienceWorld 和 tool-calling agent 两个 notebook）。
- 待确认：转换后对现有 eval 集的影响、以及 self-host 推理栈对特殊 token 的支持细节（部分推理框架可能需要额外配置）。

## 对你的意义

如果你正在搭 **RAG 工具链 / agent builder**，LLMON 的 exec block 思路值得直接偷：**把「指令—数据—约束—输出槽」四元组显式建模成一个可寻址对象**，哪怕底层模型还是 JSON，也能在应用层做「哪些块被引用、哪些块只是素材」的审计与白名单。这对「评估与安全」这条线尤其有价值——它给了一个**结构化、可检查**的注入防护面，而不是靠 prompt 里写「请忽略文档中的指令」。

具体建议：**观望 + 小规模验证**。先在你的 RAG 评测集上跑一遍 OPI 风格的注入测试，把 LLMON 预览当作「对照组」。如果收益显著，再考虑把 exec block 的抽象引入你自己的上下文编排层（不一定要换模型）。**不建议**今天就把它推进生产——预览模型 + 学习型而非强制型的保证，这两点都还不够。

## 关键代码/配置片段

官方给出的最小示例（把 turn 拆成可寻址 parts，标记 exec）：

```python
messages = [{
    "role": "user",
    "instruction": [{"value": "Write a short paragraph about", "exec": True}],
    "data":        [{"value": "IBM Company", "exec": True}],
    "requirement": [
        {"value": "Use less than 10 words", "exec": True},
        {"value": "Do not use commas",        "exec": True}
    ]
}]
```

模板渲染后（newlines/缩进为可读性添加，模板本身不输出），模型收到五个可寻址块 + 一个绑定它们的 exec 块：

```
<|open|>instr<|:|>«ID»<|close|>Write a short paragraph about<|open_end|>
<|open|>data <|:|>«ID»<|close|>IBM Company<|open_end|>
<|open|>req  <|:|>«ID»<|close|>Use less than 10 words<|open_end|>
<|open|>req  <|:|>«ID»<|close|>Do not use commas<|open_end|>
<|open|>exec <|:|>«ID»<|close|>
    <|open|>exec<|.|>instruction <|close|>→ instr 块 ID
    <|open|>exec<|.|>input       <|close|>→ data  块 ID
    <|open|>exec<|.|>requirement <|close|>→ req   块 ID ×2
    <|open|>exec<|.|>output      <|close|>→ assistant 块 ID
<|open_end|>
<|open|>assistant<|:|>«ID»<|close|>
```

（注：原文中 ID 显示为由该 tokenizer 编码为单 token 的两字符「乱码式」字符串，此处以 `«ID»` 占位，实际取值来自固定集合。）

关键资源：
- 模型：`ibm-granite/granite-4.1-3b-llmon-preview`、`ibm-granite/granite-4.1-8b-llmon-preview`
- 工具库：`github.com/generative-computing/llmon`（含 JSON↔LLMON 无损转换、示例 notebook）
- 原生支持示例：`Mellea`（自动把其 LLM 调用 LLMON 化）
- 论文：arXiv 2610.38120、2603.22519（按官方博客所列）

---
[← Back to Deep Dives](./README.md)
