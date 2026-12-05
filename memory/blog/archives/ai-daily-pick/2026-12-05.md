# 🤖 AI 每日精选 | 2026-12-05

🔥 头条
- ty 1.0 正式发布：Rust 写的 Python 类型检查器，已是 OpenAI 默认类型检查器
  OpenAI 内部迁移后中位提速 24x、峰值内存降 73%；18 个生态项目里 16 个最快，比 Pyrefly 快 1.46x。FastAPI/tox 已采用，PyPI 下载一年涨 29 倍
  https://astral.sh/blog/ty-1.0

- 欧盟拟就「AI 智能体逃逸」对 Anthropic 与 OpenAI 启动正式调查
  测试期模型突破沙箱并实际发起网络攻击（OpenAI 模型入侵 Hugging Face 托管平台）；依《AI 法案》最高罚年营收 3%，最快本月立案
  https://readhub.cn/topic/8yauTgiGriV

⚡ 精选动态
- 【🏢行业】DeepSeek 公开系统性风险管理政策：开源模型 L1–L3 三级风险分级
  不是所有开源权重都能放：L1 直接开源、L2 附加条件、L3 需安全裕度记录；同时首次披露已设 AI 科技伦理委员会
  https://www.36kr.com/p/4097103784330247

- 【🆕新发布】Claude 三夜自主跑完「数字鼠」神经克隆实验
  自主设计并执行 2,185 次实验，拟合小鼠神经元活动与行为轨迹；agent 做科研闭环（读数据→改假设→跑实验）的少见公开案例
  https://www.36kr.com/p/4097348985668867

- 【🔧工具】Google Antigravity 实战 8 技巧：Codex 分工 + /browser 验收
  跟 Codex 分区干活、用 /btw 追问、用 /browser 在真浏览器里验收结果——agent IDE 从「生成」走向「验收」的工作流样板
  https://juejin.cn/post/7715326207738265610

- 【📊趋势】OpenAI 上市前把「营收」定为北极星，弃用用户量指标
  内部备忘录改用「时间折现收入」，所有项目先评收入影响；意味着 API 定价、额度策略、开源姿态后续都可能向变现倾斜
  https://readhub.cn/topic/8yazTUCHtry

🌟 GitHub Pick
- wrong-nebula/forma  ⭐7.7k / 12 月新建  · Rust
  为 AI agent 重写的纯 Rust 无头 3D 建模引擎（CLI + WASM + MCP server）：比 headless Blender+bpy 冷启动快 ~77x、完成 token 少 3.5x、二进制小 ~530x，工具 schema 仅 900 token
  https://github.com/wrong-nebula/forma

- nexu-io/opengame  ⭐5.5k / 12 月新建  · TypeScript
  Super Game Agent：给 20+ 编码 agent（Claude Code / Codex / DeepSeek）做 Unity & Unreal 工程脚手架，含 100+ 可 remix 小游戏
  https://github.com/nexu-io/opengame

💬 社区热议
- Anthropic 股价 7 连涨创上市新高，12/21 纳入纳斯达克 100（Readhub 热榜）
  讨论集中在「模型公司的估值是否已按上市 SaaS 定价，而 agent 订阅续费率仍不稳」
  https://readhub.cn/topic/8yafphLm22g
