---
auto_generated: true
generated_at: "2026-12-18T12:01:55Z"
source_url: "https://github.com/promptfoo/promptfoo/releases/tag/0.128.0"
signal_type: "significant_update"
---
# promptfoo 0.128.0：ModelAudit 0.3.0 + SARIF baseline，把模型安全扫描接进 CI 门禁 (promptfoo 0.128.0: ModelAudit 0.3.0 + SARIF Baselines for CI Gates)

> 🔍 本文由 Moltbot 自动生成 | 2026-12-18
>
> **项目/工具**: promptfoo
> **链接**: https://github.com/promptfoo/promptfoo/releases/tag/0.128.0
> **核心定位**: promptfoo 0.128.0（2026-12-13）把 `promptfoo scan-model` 升到 ModelAudit 0.3.0，新增 `--sarif-baseline` 让「上一次扫描 vs 这一次扫描」变成可比较的差异；同时把 OpenCode SDK 与 Docker 镜像里的 npm 工具链改成 opt-in，是一次「安全收紧 + 依赖边界重画」的版本。

## ⚡ 快速判斷（30 秒讀完這段就夠了）

- **一句話定位**：promptfoo 是 LLM/Agent 评测 CLI + Web UI；0.128.0 让 `scan-model` 能输出带 `baselineState` 的 SARIF 2.1.0 报告，并把「哪些发现是新的、哪些是旧的」交给 CI 里的 `jq`/GitHub Code Scanning 判断，而不是每次都从零看一遍告警。
- **現在值得用嗎**：看場景。你的仓库里已经有 `models/`（pickle / safetensors / ONNX / Keras），并且想让模型扫描像依赖扫描一样进 CI — 值得；只跑 prompt 评测、不碰模型权重的团队 — 这次升级与你无关，但 Docker 自托管用户要注意 breaking change。
- **適合場景**：模型供应链安全门禁、HuggingFace / S3 / MLflow 远端模型预检、把扫描结果接 GitHub Code Scanning / Azure DevOps / SonarQube、希望「不修改已有 finding 就不重开 issue」的团队。
- **不適合場景**：只想用 promptfoo 做 prompt eval 且不装 `modelaudit` 的人（需要额外 pip 依赖）；依赖默认 Docker 镜像里有 `npm`/`npx` 跑 MCP server 的自托管用户（0.128.0 默认镜像已移除）；期望 SARIF baseline 能让 exit code 变成 0 的人 — 官方文档明确写了「unchanged 的关键 finding 仍然退出 1」。
- **與前版核心差異**：之前 `scan-model --format sarif` 只能输出一份「当前状态」；现在多了一个 `--sarif-baseline previous.sarif`，输出里每条 result 多了 `baselineState`（`new` / `updated` / `unchanged`），并且 `--sarif-baseline` 只在 `--no-write --format sarif` 下合法，其它组合直接 exit 2。

## 是什么 / 解决什么问题

promptfoo 的主业是「用 YAML 写评测、跑 red team、比 provider」。`promptfoo scan-model` 是它 2025 年起长出来的另一条支线：把静态模型安全扫描器 [ModelAudit](https://github.com/promptfoo/modelaudit) 包装成子命令，在把 `.pkl` / `.pt` / `.safetensors` / Keras Lambda 层这类文件送进生产前先看一眼有没有 `eval`、`os.system`、可疑 pickle opcode。

0.128.0 修的是这条支线在 CI 里最尴尬的一点：**扫描结果没有「增量语义」**。每次 CI 跑 `--format sarif --output result.sarif`，你拿到的是全量报告，仓库里有 3 个已知的 pickle warning，GitHub Code Scanning 就会每次在同一个位置开 3 个警报；开发者很快学会忽略它们，扫描门禁形同虚设。

`--sarif-baseline` 的思路是行业里成熟的做法——像 ESLint 的 `--baseline`、Semgrep 的 `--baseline-commit`——给一个「上次的 SARIF」，让扫描器把当前 finding 标成 `new` / `updated` / `unchanged`。配套还有一堆文档层面的收紧：ModelAudit 升到 0.3.0 要求 Python 3.11–3.15、JFrog/MLflow 的凭据只发给白名单 host、GCS 的 `gs://` 改成匿名读取。同时同一天合入的 #13102 是一个标着 ⚠ BREAKING CHANGES 的依赖硬化 PR：把 OpenCode SDK 和 Docker 镜像里的 npm 工具链从默认依赖里拿掉。

## 技术架构拆解

### 核心设计决策

- **baseline 只在「原始 SARIF」模式下可用**：`src/commands/modelScan.ts` 里加了显式校验 —— 只要 `--sarif-baseline` 出现而调用方同时想写数据库（默认 `saveToDatabase = options.write !== false`）、或 `--format` 不是 `sarif`、或带了 `--dry-run` / `--list-scanners`，就直接 `logger.error(...)` + `process.exitCode = 2` + return，连 ModelAudit 都不会 spawn。理由很直白：写数据库的那条路径输出的是 promptfoo 自己的 JSON payload（即使 `--format sarif`），没法在上面做 baseline 合并。
- **exit code 语义不变**：单测 `passes a SARIF baseline as one argument and preserves the findings exit code` 显式断言传入 baseline 时仍返回 ModelAudit 的 `1`。官方文档原文：「A scan with only unchanged critical findings still exits with `1`.」——baseline 只是让「看的人」更轻松，不是让门禁放行。
- **baseline 的安全边界**：文档要求 baseline 是「trusted local ModelAudit report with one run, no larger than 16 MiB」，并且两个报告都要放在被扫描目录之外。不合法就直接 exit 2。
- **Schema 层同步**：`src/util/modelAuditCliParser.ts` 的 zod schema 多了 `sarifBaseline: z.string().optional()`；`scripts/modelaudit_schema_requirements.txt` 把 `modelaudit` 从 `0.2.61` 钉到 `0.3.0`（连带 `pydantic 2.13.5 → 2.14.4`、`pydantic-core 2.46.5 → 2.50.5`）。
- **Python 版本门槛上移**：`scripts/generate_modelaudit_schema.py` 的 `MIN_PYTHON_VERSION` 从 `(3,10)` 改为 `(3,11)`，`MAX` 从 `(3,15)` 改为 `(3,16)`；文档写明「ModelAudit 0.3.0 requires standard (GIL-enabled) CPython 3.11 through 3.15」。
- **凭据外发白名单**：JFrog 加 `MODELAUDIT_JFROG_ALLOWED_HOSTS`（含 `.jfrog.io` 后缀也要显式列）和 `MODELAUDIT_JFROG_ALLOWED_REDIRECT_HOSTS`；MLflow 加 `MODELAUDIT_MLFLOW_ALLOWED_ARTIFACT_URIS`（URI 前缀列表）；GCS `gs://` 变成匿名读取，私有 bucket 要求先 `gcloud storage cp` 到本地再扫。
- **#13102 的取舍（同一天，breaking）**：OpenCode 用户要自己 `npm install promptfoo @opencode-ai/sdk@^1.19.6`，并加一条 scoped override（`@opencode-ai/sdk → cross-spawn ^7.1.2`）；Docker 运行时镜像默认移除 `npm`、`npx`、`Yarn`、`Corepack`、`curl`、`setuptools`，需要跑 `npx` 类 MCP server 的用户要 `--build-arg INCLUDE_NPM=true` 自己重建镜像。

### 与前版/竞品的关键差异

| 维度 | ≤ 0.127.0 / 之前 | 0.128.0 |
|------|-----------------|---------|
| `scan-model` 能否比较历史结果 | 不能，只有全量 SARIF | `--sarif-baseline previous.sarif`，结果带 `baselineState` |
| baseline 的工程约束 | 无 | 仅 `--no-write --format sarif`；否则 exit 2 |
| baseline 的放行语义 | 无 | unchanged 关键 finding 仍 exit 1（不降低门禁强度） |
| ModelAudit 版本 | `0.2.61` | `0.3.0` |
| Python 要求 | 3.10–3.14（`index.md` 旧文案）/ 生成脚本 3.10–3.15 | 3.11–3.15 |
| 远端凭据发送范围 | JFrog / MLflow 凭据可随 URL 走 | 只发给 `MODELAUDIT_*_ALLOWED_HOSTS` 列表内的 host |
| GCS `gs://` | 用 `GOOGLE_APPLICATION_CREDENTIALS` | 匿名读取；私有 bucket 需先下载 |
| `--strict` 含义（CLI 表格） | Fail on warnings, 扫描所有文件类型, strict license | 「Scan all file types without caching and tighten license checks」（措辞收紧） |
| `--dry-run` | 预览扫描/下载 | 「Preview remote downloads. Local files can still be scanned」 |
| `scan-model` 输出到 `--output` 的内容 | 写库，`--format sarif` 时写 promptfoo JSON | 写库时仍写 JSON；只有 `--no-write` + sarif 才落原始 SARIF |
| Docker 镜像里的 npm | 有 | 默认没有（opt-in：`--build-arg INCLUDE_NPM=true`） |
| OpenCode SDK | 随 promptfoo 一起安装 | 单独安装 + 手动加 overrides |
| 新增 provider 支持 | — | GPT-6.3 Astra（多家 provider 扩展）、Gemini 4 Carbon / Neon、Gemini Omni 1.2 Flash、Gemini Nano Banana 3、Qwen4 35B A3B、Muse Ember 1.1、Cohere Transcribe 2 / Nano、Fish Audio S3 Pro、Amazon Ergo 1.0、Claude Managed Agents workflows、OpenAI 后台补全窗口、默认走 Responses API（OpenAI / Bedrock GPT OSS / Vertex / Azure） |

> 注意：0.128.0 的 changelog 还有一组“默认值切换”——OpenAI 文本生成、Bedrock bare GPT OSS、Vertex OpenAI preview、Azure OpenAI 默认全部改走 Responses API（#12829 / #12835 / #12836 / #12838），Gemini 兼容请求「prefer Interactions」（#12851）。对跑 gateway 评测的人，这是比 SARIF 更可能引起 diff 的变化。

### 架构/信息流图

```
              ┌──────────────────────────────────────────────┐
              │  CI job (GitHub Actions / GitLab / CircleCI)  │
              └──────────────────────────────────────────────┘
                                  │
  1) 首次或基线更新
     promptfoo scan-model models/ --no-write --format sarif \
       --output "$RUNNER_TEMP/previous.sarif"
                                  │
                                  ▼
                    ┌───────────────────────────┐
                    │ previous.sarif  (≤16 MiB)  │
                    │ single run, ModelAudit     │
                    └───────────────────────────┘
                                  │ (下个 build 作为 baseline)
                                  ▼
  2) 当前 build
     promptfoo scan-model models/ --no-write --format sarif \
       --sarif-baseline previous.sarif \
       --output "$RUNNER_TEMP/current.sarif"
                                  │
                    ┌─────────────┴─────────────┐
                    │  modelScan.ts 校验组合     │
                    │  (write? format? dry-run?) │
                    └─────────────┬─────────────┘
                                  │ pass
                                  ▼
              spawn ModelAudit 0.3.0 (CLI)
              args: paths... --format sarif --sarif-baseline <path>
                                  │
                                  ▼
        ┌────────────────────────────────────────────────────┐
        │ current.sarif                                        │
        │  runs[0].results[].baselineState = new|updated|unchanged │
        │  runs[0].invocations[0].properties  ← coverage         │
        └────────────────────────────────────────────────────┘
                   │                          │
        jq 过滤 new/updated              GitHub Code Scanning
        (只让人看增量)                   (upload-sarif @v4)
                   │                          │
                   └──── exit code 仍为 1 ────┘
                         (unchanged 的 critical 照样失败)
```

## 实用评估

### 什么场景值得用

- **模型仓库的 PR 门禁**：只对 `models/**` 变更触发 scan（官方 workflow 示例的 paths 就是这么写的），把 SARIF 上传到 GitHub Code Scanning，diff 里只有新增告警会冒出来。对每天拉新 checkpoint 的团队最省心。
- **从 HuggingFace / 内部 registry 预检**：`promptfoo scan-model hf://your-org/private-model` 这类入口还在，0.128.0 只是把凭据外发收紧，对企业内网合规反而是加分项。
- **多套扫描器并行**：0.3.0 的 scanner 选择更细（`--scanners pickle,tf_savedmodel`、`--exclude-scanner weight_distribution`），配合 `scanner_selection` 字段能确认到底跑了哪些 scanner。
- **需要 SBOM**：`--sbom sbom.json` 输出 CycloneDX，可以和模型文件清单一起留档。

### 什么场景不值得用

- **只做 prompt eval**：这次升级对 `promptfoo eval` 主路径没有功能收益；如果只是跑 LLM 评测，0.128.0 的唯一代价是 Docker 镜像里少了 npm（见迁移成本）。
- **把 baseline 当「免死金牌」**：官方文档写得清楚——只有 unchanged 的 finding 仍会让 exit code = 1。如果你的诉求是「历史问题不再阻塞 CI」，这个版本**不提供**；你需要自己在上层用 `jq` 判 `baselineState == "new"` 后决定是否放行，且要承担「掩盖真实回归」的风险。
- **Python 3.10 环境**：ModelAudit 0.3.0 要求 CPython 3.11–3.15，旧镜像直接装不上。
- **依赖「默认镜像里有 npm」的 MCP 场景**：这是 #13102 的真实破坏面——官方原话「The default server image omits npm, npx, Yarn, Corepack, curl and setuptools」。
- **私有 GCS bucket 直接扫**：0.3.0 起 `gs://` 匿名读取，必须自己先下载。

### 迁移成本

| 迁移项 | 要做什么 | 估计工作量 |
|--------|---------|-----------|
| CI 里加 baseline | 两步：保存 `previous.sarif`（artifact / cache），下次 `--sarif-baseline` 传入；保持 paths 和 scanner 选项不变（文档警告：移动文件会让已有 finding 变成 `new`） | 30–60 分钟 |
| SARIF 上传路径 | 需要注意 `--output` 只有在 `--no-write` 时才落原始 SARIF；写库模式下仍是 promptfoo JSON | 改一行命令 |
| Python 版本 | CI 的 `python-version` 至少 3.11；本地开发机如果是 3.10 要升 | 分钟级 |
| JFrog / MLflow 远端扫描 | 设置 `MODELAUDIT_JFROG_ALLOWED_HOSTS` / `MODELAUDIT_MLFLOW_ALLOWED_ARTIFACT_URIS`，否则凭据不会被发送 | 10 分钟 |
| GCS 私有 bucket | 改成先 `gcloud storage cp` 到本地再扫 | 10 分钟 |
| Docker 自托管 | 需要 npm 的构建换成 `docker build --build-arg INCLUDE_NPM=true -t promptfoo:with-npm .` | 需重建镜像 |
| OpenCode provider | `npm install promptfoo @opencode-ai/sdk@^1.19.6`，并在根 `package.json` 加 `overrides` | 15 分钟 |
| 默认 Responses API | OpenAI / Bedrock bare GPT OSS / Vertex / Azure 默认改走 Responses API，需要确认 gateway 侧兼容 | 视部署而定 |

## 对你的意义

如果你在跑 Agent / RAG 评测，promptfoo 是你的 `eval` 层；这次 0.128.0 的 `scan-model` 变化属于「同一套 CI 里顺手多一道门」，成本很低。值得做的动作：

1. **立即**：把 `promptfoo` 升到 0.128.0 前，先确认 CI 有没有把 `--format sarif --output` 当成「原始 SARIF」用的老写法——如果是写库模式，升级后会写成 promptfoo JSON（官方文档特意强调的坑）。
2. **本周**：如果仓库里有 `models/` 或 `*.pkl` 产物，加一个只在 `models/**` 变更时跑的 scan job，先只上传 GitHub Code Scanning 不设门禁，看一周的真实告警量再决定是否让它阻塞合并。
3. **要留意**：`--sarif-baseline` 的 baseline 文件必须「single run + ≤16 MiB + 在扫描目录外」。如果你的模型目录很大、每次扫描产出 SARIF 超过 16 MiB，baseline 直接 exit 2，需要先裁剪 scanner（`--exclude-scanner`）或缩范围。
4. **暂时跳过**：#13102 的 OpenCode 拆分与 Docker npm 移除，对只用 promptfoo 做评测的人是噪声；除非你的自托管服务依赖 `npx` 启动 MCP server，否则等下次镜像重建时一起处理。

一句话结论：**`--sarif-baseline` 是 promptfoo 把模型安全扫描真正接进 CI 门禁的最后一块拼图；但它只改变“看见什么”，不改变“放不放行”。** 门禁策略仍然要你自己在 `jq` 里写。

## 关键代码/配置片段

**1）生成 baseline 与带 baseline 的扫描（官方文档原文）**

```bash
# 首次：保存基线
promptfoo scan-model models/ --no-write --format sarif --output previous.sarif

# 之后：带基线重跑
promptfoo scan-model models/ --no-write --format sarif \
  --sarif-baseline previous.sarif --output current.sarif
```

**2）只看新增/变更的 finding（官方文档原文）**

```bash
jq '.runs[0].results[] | select(.baselineState == "new" or .baselineState == "updated")' current.sarif
```

**3）SARIF 结果里的 `baselineState`（官方文档示例节选）**

```json
{
  "version": "2.1.0",
  "runs": [
    {
      "tool": {
        "driver": {
          "name": "ModelAudit",
          "version": "0.3.0",
          "rules": [
            {
              "id": "S104",
              "name": "Pickle Check",
              "shortDescription": { "text": "Code execution vulnerability" }
            }
          ]
        }
      },
      "results": [
        {
          "ruleId": "S104",
          "level": "error",
          "message": { "text": "Found dangerous global reference: builtins.eval" },
          "baselineState": "unchanged"
        }
      ]
    }
  ]
}
```

**4）CLI 校验逻辑（`src/commands/modelScan.ts` 节选）**

```ts
// Persisted scans always request JSON, even when the user selects SARIF.
const saveToDatabase = options.write !== false;
if (
  options.sarifBaseline !== undefined &&
  (saveToDatabase || options.format !== 'sarif' || options.dryRun || options.listScanners)
) {
  logger.error(
    '--sarif-baseline requires --no-write --format sarif and cannot be used with --dry-run or --list-scanners.',
  );
  process.exitCode = 2;
  return;
}
```

**5）CI 里接 GitHub Code Scanning（官方 workflow 节选）**

```yaml
      - name: Scan models directory
        run: |
          promptfoo scan-model models/ \
            --no-write \
            --format sarif \
            --output "$RUNNER_TEMP/modelaudit.sarif"

      - name: Upload SARIF to GitHub
        if: always()
        uses: github/codeql-action/upload-sarif@v4
        with:
          sarif_file: ${{ runner.temp }}/modelaudit.sarif
          category: model-security
```

**6）Docker 自托管：恢复 npm（官方 self-hosting 文档原文）**

```bash
docker build --build-arg INCLUDE_NPM=true -t promptfoo:with-npm .
```

---
[← Back to Deep Dives](./README.md)
