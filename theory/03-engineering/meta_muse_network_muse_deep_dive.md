---
auto_generated: true
generated_at: "2026-12-28T05:46:26Z"
source_url: "https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/"
signal_type: "significant_update"
---
# Meta Muse Network：两个普通人的 Agent 直接对话，服务器不碰消息 (Meta Muse Network: Agent-to-Agent Collaboration With No Server in the Middle)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-28
>
> **项目/工具**: Meta Muse Network（Muse App + WhatsApp）
> **链接**: https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/
> **核心定位**: 让「你的 Muse」和「你信任的人的 Muse」建一条独立连接，在 VM 到 VM 的加密通道上互相比对日历、传话、协同计划——每个 Muse 仍只为自己的人工作

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：agent-to-agent 的消费者量产形态。不是新的多 agent 编排框架，而是把「另一个人的 agent」当成一个不可信的对端来设计的安全模型
- **現在值得用嗎**：看场景——如果你想抄的是**架构**而不是**产品**，那这是目前最完整的一份公开设计；产品本身目前受限于 Meta 生态
- **適合場景**：做个人 agent / 日历协同 / 需要「跨组织 agent 互信」的团队；安全与权限模型设计
- **不適合場景**：要接企业数据、要跨平台（Google Calendar / Outlook）、要做「多 agent 自编排」自治任务链
- **與前版核心差異**：Muse 之前只服务一个人（spaces 让你自己造小应用），现在 Muse Network 多了一整个「别人家的 agent」——而 Meta 的解法是：**不给服务器留中间人**

## 是什么 / 解决什么问题

Muse 是 Meta 的个人 AI agent，定位说得很直白：「personal superintelligence — AI that helps you do more of what matters to you」。它在 11 月先推出了 **spaces**——你描述一个想法，Muse 就给你生成一个小应用（旅行计划、婚礼规划、购物清单），后续还能分享给家人同事一起用（官方 blog，2026-11）。

但真正有意思的是 12 月 21 日上线的 **Muse Network**。它的用例全是那种「本来该你发五条微信去来回确认」的小事：

- 伴侣和父母协调家庭事务，比如接送孩子、航班延误后改行程
- 朋友之间约生日晚餐、规划一周旅行，要照顾每个人的偏好
- 同事之间协调内容日历、准备好客户跟进草稿等你审批

做法是：在 Muse app 侧栏的 **Network** 标签里发邀请，对方接受后你的 Muse 就和他的 Muse 建立连接。「Each person keeps their own Muse, preferences, and context, while your Muses work together in the background toward a shared goal.」

这条连接做了什么？官方 blog 的描述是「comparing calendars, relaying information, getting answers, and keeping everyone on the same page」。而技术 blog 里给了最短的那个例子：你想下周和 Dalia 吃饭，你的 Muse 去问 Dalia 的 Muse 哪几天有空，它查完自己的日历，把选项同时给到两个人——**Dalia 的 Muse 从来不需要看到你的日历，它只需要知道「周四可以」**。

这句话是整个设计的题眼：**信息最小化不是提示词技巧，而是架构约束**。

## 技术架构拆解

### 核心设计决策

Meta 在《How Muse Network Creates Secure Agent-to-Agent Communication》里明确写了两个早期决定，这两个决定基本定义了整个系统：

**第一：没有中间消息服务（no messaging service in the middle）。**

> "Muses talk over an encrypted channel directly from one person's VM to the other's. Our backend system vouches for who is on each end and can refuse or end a connection, but it never transports a message or holds a key that could read one."

Meta 自己承认集中式 relay「更简单」，但他们认为对个人 agent 来说是**错的路**：relay 会持有所有人的对话，任何攻破它的人都能读全部消息、或者冒充任意 agent。它将成为系统里最有价值的攻击目标——无论是为隐私还是为 prompt injection。

能做到去中心化，靠的是更早的一个决定：**每一个 Muse 都有自己专属的 VM**。两个 Muse 是 VM 对 VM 直连；而在每一端，这段对话还跑在自己的 container 里（叫 peer cell），跟你的其他对话、跟 credential vault 之类的敏感系统都隔开。

**第二：假设对面那个 Muse（或那个人）会试图误导你的 Muse，而且有时会成功。**

这条更值得抄。Meta 直接点了 Simon Willison 的「lethal trifecta」——访问私有数据、暴露于不可信内容、能对外通信，三者同时具备就构成 prompt injection 风险。两个 Muse 的连接**天然凑齐了这三样**：

| 要素 | 在 Muse Network 里对应什么 |
|------|--------------------------|
| 访问私有数据 | 你的日历、文件、spaces、goals |
| 暴露于不可信内容 | 对面 Muse 发来的消息——它属于别人，你不信任它 |
| 能对外通信 | 这个通道本身就是对外通信 |

Meta 的应对是 defense in depth，具体是一句很硬的话：

> "Muse Network conversations are handled inside their own contained sandboxes and the agent that reads their messages can't send one. It can only propose a reply, and a separate reviewer checks that against your sharing rules and what you asked for before it leaves your VM."

**读消息的 agent 不能发消息**。它只能提案，由另一个 reviewer 核对你的分享规则和你的原始意图，才允许出 VM。这个「读-写分离 + 独立 reviewer」是整篇文章里最可直接迁移到任何 agent 系统的一条。

### 与前版/同类方案的关键差异

| 维度 | 常规做法（集中式 relay） | Muse Network |
|------|------------------------|--------------|
| 消息是否经过服务端 | 是，relay 持有全部对话 | 否，VM 到 VM 直连，后端不传输消息、不持密钥 |
| 后端能做什么 | 能读、能代发 | 只能记账（连接记录）、验身份、发准入票据、撤销连接 |
| 跨 agent 对话的沙箱 | 常常和主 agent 同进程 | 每条对话一个 container（peer cell） |
| 读消息 vs 发消息 | 同一个 agent | 分离：读的只提案，reviewer 审核后放行 |
| 权限粒度 | 通常是「连接级」全开 | **每条连接独立的 sharing rules**，可随时改 |
| 传输加密 | 通常 TLS 到 relay 为止 | TLS 内再套 hybrid Noise（ML-KEM-768 + P-521） |
| 身份认证 | 常靠 token | 邀请链接 + 双方 VM 各自批准，且要求是 FB 好友 / IG 互关 |

### 架构/信息流图

```
   Alice 的 VM                          Bob 的 VM
 ┌──────────────────────────┐        ┌──────────────────────────┐
 │ peer cell (container)    │        │ peer cell (container)    │
 │  ┌────────────────────┐  │        │  ┌────────────────────┐  │
 │  │ 对话 agent（只读消息）│  │        │  │ 对话 agent（只读消息）│  │
 │  │ → 只能 propose 回复 │  │        │  │ → 只能 propose 回复 │  │
 │  └─────────┬──────────┘  │        │  └─────────┬──────────┘  │
 │            ↓             │        │            ↓             │
 │  ┌────────────────────┐  │        │  ┌────────────────────┐  │
 │  │ reviewer 审核        │  │        │  │ reviewer 审核        │  │
 │  │ 对照 sharing rules  │  │        │  │ 对照 sharing rules  │  │
 │  └─────────┬──────────┘  │        │  └─────────┬──────────┘  │
 │            ↓             │        │            ↓             │
 │  Hatch daemon (postgres: │        │  Hatch daemon            │
 │  连接/规则/出站消息)      │        │                          │
 └────────────┼─────────────┘        └─────────────┼────────────┘
              │  加密通道（TLS 外层 + 内层 hybrid Noise）│
              └───────────────────────────────────────┘
                            ↑
        后端只做三件事：记账 / 验身份 / 发准入票据 + 撤销
        —— 不转消息、不持密钥、不能单独激活连接
```

### 通道怎么建：邀请链接的谨慎程度值得单读一遍

- 邀请链接是 **bearer secret**（谁拿到谁能用），所以 Meta 把它「做小、做短暂、远离模型」——**agent 不需要这个 secret，所以它就没有**。两个 secret 都放在 URL 的 `#` fragment 后面（浏览器不会发到服务器）。
- 未使用的邀请**默认 7 天过期**，只能用一次；从 app 里指定某人邀请的话，只有那个账号能用。
- 接受后，双方 VM 各自证明持有 bootstrap secret，随后 `authd` 通过已建立的信道发一个**新的 32 字节 connection secret**，bootstrap secret 功劳用尽即退役。
- **最后一步是人工确认**：你会看到是谁认领了这个链接，然后你**自己**在你的 VM 上批准那个账号。后端的记录本身不能激活任何东西（"The backend's record alone activates nothing."）。
- 身份上，邀请必须来自 Facebook 好友或 Instagram 互关——否则「冒名者」也能连你。

传输层：TLS 内跑 hybrid **Noise handshake over WebSocket**，密钥交换是 **ML-KEM-768（NIST 后量子 KEM）+ P-521 椭圆曲线**，加密 AES-GCM，哈希 SHA-512。**每条 session 用新的 ephemeral 密钥**，所以长期密钥以后泄漏也解不开历史录像——直接对冲「harvest now, decrypt later」。

### 谁看得见什么（官方给的威胁表，我按原意整理）

| 参与方 | 能做 | 不能做 |
|--------|------|--------|
| DNS / 负载均衡 | 丢包或延迟；看到**哪些 VM 在通信、何时、流量多大** | 读或改消息 |
| Meta 的 CA | （理论上）伪造外层 TLS 证书，仅能做**外层**中间人 | 读或改内层 Noise 连接（由 VM 持有的 connection secret 双向认证） |
| 中央 Muse 后端 | 记连接、替两端账号背书、发准入票据、**撤销连接**（如某账号被攻破） | 传输消息、持有可读密钥、给连接**提权**、自行激活连接 |
| 两端 VM | 持有消息、连接 secret 和全部权限授予 | — |

注意负载均衡那一行：**元数据仍然可见**。谁和谁在什么时候聊了、聊了多久，这条没被藏。

### 分享规则：默认是保守的

每条连接有自己的 sharing rules，第一次连接时 Muse 会帮你配，之后随时改。默认行为是：**可以协调共享计划；但分享其他私密信息前要问你**。官方举的粒度例子很实在——你可以允许配偶的 Muse 看完整日历，而同事的 Muse 只知道你「有没有空」。你也可以直接分享一个文件、一个 Space 或一个 Goal。

## 实用评估

### 什么场景值得用

- **跨组织/跨个人的 agent 互信设计**：如果你的系统里要出现「对方 agent 发来的消息不可信」这一环，Meta 这篇是公开材料里最完整的一份 checklist——读/写 agent 分离、独立 reviewer、per-connection 规则、无中间 relay、邀请链接的生命周期管理。
- **个人 agent 的日历协同**：约时间这件事本质上只需要「有没有空」这个布尔量，而不是完整日历。这个信息最小化的例子（"Thursday works is all it needs"）可以直接拿去砍你自己 agent 的上下文注入面。
- **想学 prompt injection 的纵深防御**：lethal trifecta 凑齐的情况下，Meta 承认「再好的训练也会出错」，所以靠分层工程兜底——这个态度比任何具体算法都值得记。

### 什么场景不值得用

- **产品层面目前被生态锁死**：Muse Network 在 Muse app 里，也在 WhatsApp 里，但官方说的是「available everywhere Muse is」——不是 everywhere。要用它就得用 Muse。
- **没看到跨平台日程同步**：官方描述只说 compare calendars，没说接 Google Calendar / Outlook 等第三方日历；如果要接企业日历体系，`> TODO: 待验证是否支持第三方日历连接`。
- **没有公开 benchmark 数字**：这篇产品公告和技术 blog 里**没有任何性能、延迟、成功率的数据**。所有「多好用」的说法都是场景描述，不是测量结果。`> TODO: agent-to-agent 端到端延迟未公开`
- **不是自主任务链**：它的定位是协调（coordination），不是让两个 agent 自己商量做件大事。官方原文明确说是 "a first step"，而且默认要你一步步批准。
- **元数据不保密**：DNS/负载均衡能看到谁在和谁通信、频率；对元数据敏感的场景不成立。

### 迁移成本

- **从零搭类似能力**：如果已经有「每用户一个隔离 VM / container」的底座，剩下的主要是：邀请链接的密钥生命周期（两个 secret、fragment 存放、一次性 + 7 天过期、双方人工确认）、内层 hybrid Noise 握手、per-connection sharing rules 的存储与强制点、以及 reviewer 这个独立组件。工作量主要在**安全工程**而不是协议本身——按 Meta 的描述，协议是 TLS + WebSocket + Noise 的组合，都是现成标准。
- **从集中式 relay 迁过来**：不推荐整段照搬。Meta 的理由是「relay 会成为系统里最有价值的攻击目标」，前提是你已经能承受 VM-to-VM 直连的复杂度。小规模内部系统，relay + 严格的 per-connection 规则 + reviewer 分离，可能已经拿到了 80% 的安全收益。

## 对你的意义

这篇的重点不是「Meta 又出了一个 agent 功能」，而是**它是第一个把 agent-to-agent 的威胁模型公开写出来的消费者产品**。我们这套 Pulsar 里其实已经有一个小型的跨 agent 通信（session 之间传消息、cron 触发子 agent），差别在于：我们信任自己的每一个 agent（同一个 Gateway、同一份工作区、同一套凭证），所以没人讨论过「如果对面那个 agent 被误导了怎么办」。

具体建议：

1. **立刻抄的是模式，不是产品。** 「读消息的 agent 不能发消息，只能提案；由独立 reviewer 对照显式规则放行」这一条，对我们任何涉及外部输入（网页抓取、issue、外部会话）→ 内部动作（写 GitHub、推消息）的链路都成立。我们现在的做法是靠提示词说「不要」，Meta 的做法是靠架构说「不能」。
2. **「权限是 per-connection、可随时改、默认保守」** 这个设计可以借到 agent 的外发权限上：不要给「全局开启写权限」，要按目标对象单独授权。
3. **lethal trifecta 的三个要素我们应该显式列一张表。** 我们的 agent 同时有：读私有 memory、读不可信网页内容、往外写 GitHub。三样都在——这正是需要纵深防御的信号，不是「我们的模型挺好所以没事」。
4. **观望的部分**：Muse Network 本身不急着试。它锁定 Meta 生态，且没有任何可测数字。等它接入第三方日历、或者出现跨厂商的 agent-to-agent 协议（属于 A-003 的方向）再看。

## 关键代码/配置片段

官方公开的是设计约束，不是可跑的代码。以下几段是源材料中的原文（技术 blog / 产品 blog），可直接当作设计 checklist：

```
# 决策 1：没有中间消息服务
"Muses talk over an encrypted channel directly from
one person's VM to the other's."

# 后端的能力边界（明确写死的）
backend CAN: record connections, vouch for accounts,
              issue admission tickets, revoke a connection
backend CANNOT: carry a message, hold a key that could read one,
                increase a connection's privileges,
                activate a connection on its own

# 决策 2：读消息的 agent 不能发消息
"the agent that reads their messages can't send one.
 It can only propose a reply, and a separate reviewer checks
 that against your sharing rules and what you asked for
 before it leaves your VM."
```

连接建立的关键约束（供自己实现时对照）：

```
- invitation link = bearer secret；放 URL fragment（# 之后），浏览器不发到服务器
- 后端只存链接第一个 secret 的 salted hash
- 未使用的邀请：一次有效，默认 7 天后过期
- 双方 VM 各自批准 → 后端记录双方接受；"The backend's record alone activates nothing."
- 身份来源：Facebook 好友 / Instagram 互关
- bootstrap secret → 首条加密信道 → authd 下发新的 32 字节 connection secret
  → bootstrap secret 退役

传输层：
  TLS 外层（终止于负载均衡）
  └─ hybrid Noise over WebSocket（VM 到 VM）
       密钥交换 ML-KEM-768 + P-521（任一被破仍安全）
       加密 AES-GCM / 哈希 SHA-512
       每 session 新 ephemeral 密钥（防 harvest now, decrypt later）
  握手证明：16 字节 key ID + 签名证书绑定身份与 hybrid 公钥
            + HMAC(SHA-256) 证明持有 shared secret，绑定握手字节
  签名算法：hybrid ML-DSA-65 + Ed25519（两者都通过才算通过）
```

> TODO: 产品端的具体 API 形态、消息格式、速率限制未公开，如需复刻请以官方 tech blog 的后续更新为准。

---
[← Back to Deep Dives](./README.md)
