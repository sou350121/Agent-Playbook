---
auto_generated: true
generated_at: "2026-12-18T11:01:57Z"
source_url: "https://github.com/phil65/agentpool/releases/tag/v2.33.0"
signal_type: "significant_update"
---
# AgentPool v2.33/v2.34：AG-UI 1.0 服务端 + 非回环地址强制 Bearer Token (AgentPool v2.33/v2.34: AG-UI 1.0 Server and Mandatory Bearer Auth Off-Loopback)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-18
>
> **项目/工具**: AgentPool (phil65/agentpool)
> **链接**: https://github.com/phil65/agentpool/releases/tag/v2.34.0
> **核心定位**: 用一份 YAML 统一编排异构 agent（native / Claude Code / Codex / ACP / AG-UI）的 Python 编排枢纽；v2.33 把 AG-UI 服务端升到协议 1.0，v2.34 把「谁能远程调用你的 agent」这道门锁上——不设 token 就别想绑到非回环地址。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：AgentPool 是一个 YAML 驱动的异构 agent 编排池，对外用 ACP / AG-UI / MCP / OpenAI API 等标准协议暴露；v2.33 重写了 AG-UI 服务端的会话与事件层（protocol 1.0），v2.34 给 AG-UI 与 A2A 服务端加了强制 bearer token，非回环地址不带 token 直接拒绝启动。
- **現在值得用嗎**：看場景。如果你已经在用 AG-UI 前端（如 CopilotKit）接 AgentPool，或者打算把 Claude Code / Codex 这类 CLI agent 统一接到一个 Web 前端后面，这次升级必须处理；只是本地 CLI 单跑，可以不动。
- **適合場景**：多 agent 平台编排（一个 coordinator 委派给 Claude Code / Codex / Goose）、IDE 集成（ACP → Zed/Toad）、AG-UI 前端接入、需要把 agent pool 暴露给局域网/容器的内网服务。
- **不適合場景**：只想调一个模型做单次问答（过度设计）；期待开箱即用的多租户 RBAC（目前只有一个全局 token，无用户体系）；需要 Windows 原生直跑（官方产物以 wheel/sdist 为主，桌面端另有打包，但核心面向 Linux/mac）。
- **與前版核心差異**：v2.33 之前 AG-UI 服务端是「一层适配器」的薄封装，文档里还挂着 `!!! warning "No authentication"`；v2.34 之后没有 token 就连 `0.0.0.0` 都绑不上。

## 是什么 / 解决什么问题

AgentPool 的出发点很直白：你手上同时有 Claude Code（擅长重构）、Codex（长于带推理的代码编辑）、Goose 之类的 ACP agent、以及自己写的 PydanticAI native agent。它们的 API、协议、会话模型各不相同，想串起来就得给每一种组合写一份胶水代码。AgentPool 的解法是「协议桥」——所有 agent 都在一份 `agents.yml` 里声明，然后通过 ACP / AG-UI / MCP / OpenAI API 等统一协议对外暴露，agent 之间可以互相委派、共享上下文、组成 team 或 chain。

这次两个版本的核心是**对外服务面的可用性与安全性**，而不是新增 agent 类型。

**v2.33.0（2026-12-13）** 干了两件事：一是 `AG-UI 1.0 for the agent and the server (#95)`——这是自 v2.0 以来 AG-UI 链路最大的一次重构，commit 摘要写得很清楚：客户端要「验证事件流、只在 run 正常结束后才执行工具、跨轮次保留 thread（ids、state、encrypted reasoning）、通过 input provider 应答 interrupts」；服务端则是「每个 thread 一个 session、整个请求（history、tools、context、state）都进到 agent、所有 agent 类型都能被 serve、审批和前端工具会暂停 run 等客户端下一次 run」。同一 commit 还把 OpenAI API server 里那套「比请求活得久的长时 turn」机制抽出来，搬到了公共的 `agentpool_server.served_turns`，两个服务端共用。二是 `conversion: pdf_layout converter, docler-rs 0.7.0`。

**v2.34.0（2026-12-13，同一天深夜）** 是一条 **⚠ Breaking changes**：`http-servers: bearer token for the AG-UI and A2A servers, required off loopback (#81)`。任何可被别的进程或机器的网络请求直接命中的 agent pool，都是一台「远程执行器」——v2.33 之前文档自己写着 "No authentication: whoever reaches its address runs the agents and their tools"；v2.34 之后，不带 token 的服务端**拒绝绑定到非回环 host**，带了 token 的则对所有 HTTP / WebSocket 请求校验 `Authorization: Bearer <token>`。

## 技术架构拆解

### 核心设计决策

- **「没 token 就只准 loopback」而不是「默认开 auth」**：`HTTPServer.__init__` 里先判 `token == ""` 抛 `ValueError`，再判 `token is None and not is_loopback_host(host)` 直接抛错。`is_loopback_host` 认 `localhost`、`127.0.0.1`、`::1` 以及 `ipaddress.ip_address(host).is_loopback`——域名（如 `myhost.local`）不算回环，必须显式给 token。这是「安全默认」而非「可选加固」：想暴露就必须显式声明密钥。
- **Token 只走 header，不走 query**：`RequireBearerToken` 的 docstring 明说 —— "The token travels only in the header: query parameters end up in logs and browser history."。校验用 `hmac.compare_digest` 做常量时间比较，防时序侧信道。
- **跨站页面单独挡一层**：`RefuseCrossSite` 早于这次版本就已存在（`Origin` 与 `Host` 不同、或 `Sec-Fetch-Site: cross-site/same-site` + `Sec-Fetch-Mode: navigate` → 403）。注释解释得很清楚：无 auth 的 loopback 服务端「browsers 仍然会发 no-cors POST，且不需要 preflight」，所以即使用户浏览器里携带了 token，也要拦下来源不对的页面。v2.34 只是把 `RequireBearerToken` 叠在它后面。
- **AG-UI 1.0 的会话是「全量重放 + 分支」模型**：AG-UI 客户端每次请求都把完整对话送上来，服务端用 `_atoms()` 把消息哈希成「原子」（user 文本的 sha256、assistant 文本的 sha256 + 各个 tool call id，**刻意忽略 message id 与分组方式**，因为不同客户端分组不一样）。请求和上一个被回答的 turn 一致 → 续上同一个 session；客户端回退到历史某点（编辑/重新生成消息）→ 从那里 fork 出新 session；对不上的（重启后、换了服务器）→ 新开 session 并把对话以文本喂给 agent。`MAX_THREADS = 1024`，超出就忘掉最旧的。
- **没有反向通道，所以用 interrupt 暂停**：AG-UI 协议本身没有「向运行中的 run 回推消息」的通道，所以当 agent 要人审批工具调用或追问时，run 直接以 `RUN_FINISHED` 收尾并带上 `interrupts`，turn 在服务端挂着等客户端下一次 run 把答案带回来（`interrupt-resume` 模式）。`_Approval` 的 schema 里带了 `approved`、`editedArgs`、`reason`、`scope` 四个字段，`scope` 复用了全 agent 类型统一的 `DecisionScope = Literal["once", "session"]`。
- **事件层做了 1.0 向后兼容**：`_is_version_1(declared)` 只看 major 是否 ≥ 1；不声明 `protocol_version` 的老客户端走降级路径——比如 `RUN_FINISHED` 的 cancelled outcome 对老客户端发 `None`，`pending_tool_call_ids` 只在 1.0 客户端才发。文档原话：「server speaks AG-UI 1.0 and works with 0.x clients」。
- **审批语义统一成一套词表**：`agentpool/tools/decisions.py` 用 `Approve(scope, args)` / `Deny(scope, message, stop)` 统一映射到 ACP 的 `allow_once`、Claude Code 的 `Allow/Deny`、Codex 的 `accept/decline`、OpenCode 的 `once/reject`、MCP elicitation 的 `accept/decline`。`scope="session"` 让 session 记住「这个工具以后不用再问」，跨 agent 类型通用。

### 与前版/竞品的关键差异

| 维度 | AgentPool ≤ v2.32 | AgentPool v2.33 + v2.34 |
|------|------------------|-------------------------|
| AG-UI 服务端认证 | 无（文档挂 `No authentication` 警告） | `--token` / `AGENTPOOL_AGUI_TOKEN`；非回环 host 无 token 直接 `ValueError` |
| 请求未认证 | 谁连上谁跑 agent | HTTP/WS 全部 `401` + `WWW-Authenticate: Bearer`；WS 关闭码 `4401` |
| 非回环绑定 | 允许，只是「建议放反代」 | 拒绝启动，报错 `AGUIServer on non-loopback host '0.0.0.0' requires a token` |
| AG-UI 协议版本 | 0.x 适配器层（`base_agent_adapter.py`，177 行） | 协议 1.0，拆为 `events.py` / `inputs.py` / `interrupts.py` / `runs.py` / `threads.py` |
| 会话模型 | 适配器薄封装 | 每 thread 独立 session + 历史分支（fork），最多 1024 条 |
| 前端工具与审批 | 不透传 / 阻塞在服务端 stdin | 以 interrupt 暂停 run，客户端下一次 run 带回 `editedArgs` / `reason` / `scope` |
| 长时 turn 机制 | 只在 OpenAI API server 内部 | 抽出到 `agentpool_server.served_turns`，OpenAI / AG-UI 共用 |
| 公网组网 | 需要自己套 nginx + auth_base | 需要自己套 nginx + auth_base |

> 注：最后两行是同一个事实——AgentPool 只提供单个共享 token，没有用户体系/多租户 key 轮换（MCP server 那边才有 per-client 的 `tokens: {"zed": ..., "ci": ...}` 或 JWT/JWKS）。要面向公网多用户，还得靠反代。

### 架构/信息流图

```
                  ┌─────────── agents.yml (YAML) ───────────┐
                  │  native (PydanticAI)                    │
                  │  claude_code  |  codex                  │
                  │  acp (Goose)  |  agui (remote)          │
                  │  teams (parallel) | chains (sequential) │
                  └───────────────┬─────────────────────────┘
                                  │
                        AgentPool (runtime)
                                  │
        ┌─────────────┬───────────┼─────────────┬──────────────┐
        │             │           │             │              │
   ACP server   OpenCode server  MCP server   AG-UI server   OpenAI API server
  (IDE: Zed)   (TUI/Desktop)   (tool expose)  (port 8002)    (drop-in /v1)
                                                    │
                            ┌───────────────────────┴────────────────────────┐
                            │  Middleware: RefuseCrossSite → RequireBearerToken │
                            │  (401 / WS 4401, hmac.compare_digest)             │
                            └───────────────────────┬────────────────────────┘
                                                    │
                      POST /{agent_name}  ──▶  AGUIAdapter.build_run_input
                                                    │
                             ThreadRuns ──▶ ThreadLogs (sha256 atoms → fork/continue/new)
                                                    │
                         events.py: _is_version_1(protocol_version)
                                                    │
                 RUN_STARTED ─▶ … ─▶ RUN_FINISHED{success|cancelled|interrupts}
                                                    │
                              turn 挂起（LiveTurn，等客户端下一次 run 带 answers）
```

## 实用评估

### 什么场景值得用

- **把 CLI agent 接到 Web 前端**：Claude Code / Codex 都是「进程内 agent」，想让人在浏览器里点审批、改参数，必须有一个协议层把 interrupt、client tool、diff 转成前端可渲染的事件。v2.33 之后 AG-UI 服务端正是这个角色，并且「所有 agent 类型都能被 serve」。
- **内网/容器内暴露 agent pool**：v2.34 之后你可以放心地 `--host 0.0.0.0 --token $AGENTPOOL_AGUI_TOKEN` 放进 docker compose，而不用担心同网段任何人直接跑你的 agent 和它的 shell 工具。
- **多 agent 委派平台**：`coordinator` 用 `type: subagent` 把活派给 Claude Code / Codex / Goose，团队用 `mode: parallel` 或 `sequential` 组合——YAML 里就能写完，不需要为每个组合写胶水。
- **需要「审批可回溯」的 agent 产品**：session 级 `Deny`/`Approve` 记忆 + `editedArgs` 覆盖参数，比「全自动 yolo 模式」更贴近真实企业流程。

### 什么场景不值得用

- **只要一个模型单次问答**：装 AgentPool、写 YAML、跑 AG-UI 服务端，纯属增加运维面；直接用 pydantic-ai 或 SDK 就行。
- **需要多用户/多租户鉴权**：AG-UI / A2A 只有一个共享 bearer token。想要 per-client key 或 OAuth 2.1，得走 `serve-mcp` 的 `MCPTokenAuthConfig` / `MCPJWTAuthConfig`，或者在前面加一层网关。
- **需要强一致性会话存储**：`ThreadLogs` 是进程内 dict，`MAX_THREADS = 1024`；进程重启后客户端的对话会被当作「不认识的历史」重新开 session（文档明说：新的 session，agent 会把过往对话当文本吃进去）。要持久化得自己在上层补。
- **Python 3.13 及以下**：pyproject 要求 `requires-python = ">=3.14"`（PyPI 上 2.40.0 的元数据一致）。旧环境要先升解释器。
- **想开箱即用接复杂多轮 UI**：AG-UI 协议本身是「整段历史重放」模型，`_atoms()` 的哈希匹配对客户端改动 message 分组很宽容，但你若在客户端裁剪/改写历史，就会退化成「每次新 session」，上下文会掉。

### 迁移成本

| 事项 | 需要做什么 | 估算 |
|------|-----------|------|
| 认证 | 给 `serve-agui` / `serve-a2a` 加 `--token` 或 `AGENTPOOL_AGUI_TOKEN`；或改回 `localhost` 绑定 | 5–15 分钟 |
| 客户端 | 所有 AG-UI 客户端（CopilotKit 等）请求加 `Authorization: Bearer <token>`；不声明 `protocol_version` 的老客户端仍可工作 | 10–30 分钟 |
| 审批流 | 如果以前依赖服务端 stdin 审批，现在要改走 interrupt-resume，客户端要处理 `RUN_FINISHED.interrupts` 并回传 `approved/editedArgs/reason/scope` | 半天到 2 天（取决于前端） |
| 会话 | 如果依赖「重启后接着聊」，需要自己加持久化（`ThreadLogs` 默认进程内） | 0.5–1 天 |
| Python 版本 | 升级到 3.14 | 视环境而定 |

## 对你的意义

对 Ken 的 AI App 线，这一对版本的价值不在「又出了个功能」，而在**它把 agent 产品化最难的两块——前端协议对接和运行期安全——用标准协议各自解决掉了**。

具体建议：**观望但记一笔**。理由有三：

1. AgentPool 不是你要重写的轮子，但它是**一个很好的参考实现**。`threads.py` 里的 `_atoms()` 哈希（忽略 message id、只看文本+tool call id）是个干净解——你之后要给 Agent-Playbook 写「多轮会话如何续」的章节，可以直接引这段设计。
2. **「没 token 就拒绝非回环绑定」这个默认值**值得抄。很多团队的项目都是「默认开 0.0.0.0，文档里写句请加反代」，AgentPool 直接把错误前置到构造函数里。做自己的 agent 服务时值得沿用这个 pattern：*不安全配置 = 启动即失败*。
3. `agentpool_server.served_turns` 被 OpenAI API server 和 AG-UI server 共用的重构，是「多协议共用同一套长时 turn 机制」的一个示例。如果你两条线的 agent 服务要同时对外提供多种协议入口，这是降低重复实现的思路——不过 AgentPool 的写法是「把 OpenAI 的跑 turn 机制搬出来」，前提是两个协议都要处理「run 期间等客户端」。

若你正好要搭一个「浏览器里审批 Claude Code」的内部工具，可以立刻试：`pip install agentpool`（要求 Python ≥ 3.14），或者 `uv tool install agentpool`，写一份 YAML，`AGENTPOOL_AGUI_TOKEN=xxx agentpool serve-agui agents.yml --host 0.0.0.0` 就能起来。不搭的话，先把它列进「协议层参考」的清单里。

## 关键代码/配置片段

**1) 安全默认：无 token 时拒绝非回环 host**（`src/agentpool_server/http_server.py`，v2.34）

```python
if token == "":
    raise ValueError("The token must not be empty")
if token is None and not is_loopback_host(host):
    msg = f"{type(self).__name__} on non-loopback host {host!r} requires a token"
    raise ValueError(msg)
```

**2) Bearer 校验中间件**（`src/agentpool_server/cross_site.py`，v2.34）

```python
class RequireBearerToken:
    """ASGI middleware: requests without ``Authorization: Bearer <token>`` get ``401``.

    The comparison takes constant time. The token travels only in the header: query
    parameters end up in logs and browser history.
    """

    def __init__(self, app: ASGIApp, *, token: str) -> None:
        self.app = app
        self.expected = f"Bearer {token}".encode()

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] in {"http", "websocket"}:
            from starlette.datastructures import Headers

            given = Headers(scope=scope).get("authorization", "").encode()
            if not hmac.compare_digest(given, self.expected):
                if scope["type"] == "websocket":
                    await send({"type": "websocket.close", "code": 4401})
                    return
                headers = {"WWW-Authenticate": "Bearer"}
                error = {"error": "Missing or invalid bearer token"}
                await JSONResponse(error, status_code=401, headers=headers)(scope, receive, send)
                return
        await self.app(scope, receive, send)
```

**3) CLI 启动时的显式失败**（`src/agentpool_cli/serve_agui.py`，v2.34）

```python
token: Annotated[
    str | None,
    t.Option(
        "--token",
        envvar="AGENTPOOL_AGUI_TOKEN",
        help="Require 'Authorization: Bearer <token>' (needed for a non-loopback --host)",
    ),
] = None,
```

```python
if not token and not is_loopback_host(host):
    msg = f"Serving on {host!r} requires --token (or AGENTPOOL_AGUI_TOKEN)"
    raise t.BadParameter(msg)
```

**4) 协议 1.0 的向后兼容判断**（`src/agentpool_server/agui_server/events.py`，v2.33）

```python
def _is_version_1(declared: str | None) -> bool:
    """Whether the client declared AG-UI 1.0 or newer (none: it is from before versions)."""
    if declared is None:
        return False
    major, _, minor = declared.partition(".")
    readable = all(part.isascii() and part.isdigit() for part in (major, minor))
    return not readable or int(major) >= 1  # One we can't read is treated as a newer one
```

**5) 线程会话的原子哈希**（`src/agentpool_server/agui_server/threads.py`，v2.33）

```python
def _atoms(message: Message) -> list[Atom]:
    """What identifies a message: what was said, and the calls made.

    Not its id, nor how the agent's words and calls are grouped into messages: clients
    differ there. Reasoning, results and instructions may be left out or differ as well.
    """
    match message:
        case UserMessage(content=str(text)):
            return [("user", _digest(text))]
        ...
        case AssistantMessage(subagent_run_id=None, content=content, tool_calls=calls):
            said = [("assistant", _digest(content))] if content else []
            return [*said, *(("call", call.id) for call in calls or [])]
        case _:
            return []
```

**6) 最小 YAML**（README，v2.33 时代同款）

```yaml
agents:
  coordinator:
    type: native
    model: openai:gpt-4o
    tools:
      - type: subagent
    system_prompt: "Coordinate tasks between available agents."

  claude:
    type: claude_code

  codex:
    type: codex
    model: gpt-5.1-codex-max
    reasoning_effort: medium

  goose:
    type: acp
    provider: goose
```

> TODO: AgentPool 的版本发布节奏是每天十几个 release（v2.33 到 v2.40 都在 12/13–12/16 之间），文档链接和内部 API 变动频繁；本文核实的是 v2.33.0 与 v2.34.0 两个 tag 的源码快照（`v2.33.0.tar.gz` / `v2.34.0.tar.gz`）。v2.35 起还有 Claude Code / Codex 的 MCP 工具过滤、rewind/fork 等改动，未在本文展开。
>
> TODO: 「AG-UI 1.0 全量 1.0 一致性」官方称 "Tested against the spec's conformance streams and, in CI, the reference TypeScript client"，但未见公开的 benchmark 或第三方一致性报告，属于官方自述（可信度：中）。

---
[← Back to Deep Dives](./README.md)
