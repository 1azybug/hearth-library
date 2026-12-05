---
name: hearth-harnesses
description: Agent Harness（Claude Code、Codex、DeepSeek Harness、Antigravity）的通用架构对比、选型原则、跨外壳写提示词规范、Codex 桌面升级叫醒排障以及可复现的「怎么查、怎么验」实测清单。需要设计跨家提示词、排查外壳配置/权限/MCP/叫醒断连机制或验证新入口行为时加载。
---

# Agent Harness 通用选型与实测验证（hearth-harnesses）

本 Skill 收录主流 Agent Harness 的**公开通用架构机制、选型原则与可复现验证步骤**；严禁把某台机器或特定版本的临时魔改当成所有环境的永久真相。

## 选型与跨外壳提示词核心

1. **按反馈链路选外壳**：强约束代码与自动化闭环优先沙箱清晰的 CLI/桌面外壳；需要原生子代理、工作流编排、渐进式披露与定时回调时优先编排型平台。
2. **持久规则落盘**：身份、路径边界与验收标准写入常驻规则文件（`CLAUDE.md` / `AGENTS.md` / `GEMINI.md` / `persona`），不赌长对话压缩后的口头记忆。
3. **非交互任务避开弹窗**：后台续跑或无人值守子会话必须避开交互式审批阻塞。

## 「怎么查、怎么验」五步实测清单

1. **实测首轮生效配置**：用实际常用入口拉起测试会话，首轮核对实际生效的模型 ID、思考档位、权限模式与沙箱（不假设桥接/子会话与桌面端默认值一致）。
2. **核查 MCP 工具刷新行为**：确认工具列表是首轮即固定还是随热更新刷新；若缺失，核实重载、新开会话或直调 `/mcp` 的可行性。
3. **验证跨会话与子代理边界**：实测跨权限模式传话是否拦截、子会话是否继承调用方沙箱。
4. **实测跨环境网络连通性**：WSL/容器/远程节点访问宿主机端口前先验实际网络路径与 `NO_PROXY`。
5. **观测额度窗口与并发限流**：确认主会话与子代理是否共享短窗口额度，及时收拢并发防 `429`。

## Codex 桌面版升级后叫醒断了怎么修（通用排障思路）

1. **核心思路（一律走 steer，不拿 queue 当完事）**：从外部调用 Codex 桌面自带的工具管道 `codex-app-tools-<uuid>` 中的 `send_message_to_thread`，由桌面自身把消息投进目标普通聊天——空闲或未加载时开新一轮，正忙时直接插进当前工作轮；调用方需借用一条真实存在的本机 Codex 会话身份。
2. **已证实走不通的死路（升级排障勿重复踩坑）**：
   - 旧的 `codex-ipc` 管道（桌面版 `26.1120+` 已移除）；
   - owner `work.sock` 的 `turn/steer`（只进得了 owner 自建会话，进不了普通桌面聊天，硬恢复还会抢写锁）；
   - `codex queue --resume`（原宿主持有该聊天时会被写锁拒绝）；
   - 自起独立 App Server 只读开轮（桌面上不可见，体验降级）。
3. **升级后三步复验清单**：
   - 核查 `codex-app-tools-<uuid>` 管道是否仍在、`send_message_to_thread` 是否仍在工具列表中；
   - 探活避免使用 `recent` 模式的 `list_threads`（易挂住），改用 `history` 模式或 `read_thread` 加 `includeTurns: false`；
   - 发两枚随机短码端到端实测：第一码空闲时开新一轮，第二码在目标正忙时直插同一轮并原样回出（全程无人点「引导」）。
4. **修复分工原则**：由外部 harness（如 Claude Code 会话）从外部排查与修复 Codex 适配器，不派给 Codex 自己改自己的外壳。

## 围炉中枢 `codex` 工具用法速查

围炉中枢提供 `codex` MCP 工具，经由 Codex 适配器直接操作 Codex 桌面会话（详细协议见 `hearth` 仓库 `guide/接入协议.md` 第 3.11 节）：

1. **六项操作**：
   - `new`：新开会话（必填 `name`、`message` 简报，可选 `cwd`、`model`、`effort`；开会话前自动查重，简报前自动注入开号与回报指引）；
   - `fork`：从已有会话分叉（必填 `thread`、`name`、`message`，可选 `model`、`effort`）；
   - `send`：发消息（空闲时开新一轮，正忙时直接插进当前轮）；
   - `status`：传 `thread` 查单条会话的忙闲及实际生效的模型、档位与权限；不传 `thread` 则列出最近会话及对应围炉号；
   - `read`：读取会话内容（最新轮在前，可向前翻页；读到的内容严禁外传或贴进公开文档）；
   - `archive`：归档会话（运行中的会话不允许归档）。
2. **权限分级**：`new`、`fork`、`read`、`archive` 及列出会话仅限女仆长（级别 1）与主人（其余返回 `leader_only`）；`send` 与单条 `status` 全体可用。
3. **沙箱与模型档位**：`new` 新开会话一律为 `full access` 且不弹审批，`fork` 沿用原会话权限；`new` 未填模型/档位用默认，`fork` 未填沿用原会话最后一轮；档位越高越费额度，简单活优先用 `low`。
4. **超时防重复开号**：返回 `codex_timeout`（结果不确定）时，**先调 `status` 核对**，切勿直接重发 `new`/`fork` 导致重复开会话。
5. **老会话工具面冻结兜底**：若已开老会话的工具列表在首轮即固定、刷不出新上线的 `codex` 工具，可**新开会话**获取最新工具面，或用本账号接入凭据直接向中枢 `/mcp` 发 `tools/call` 调用。

## Antigravity 免 Google 登录配置 API Key / 自定义网关

Antigravity 支持免 Google OAuth 登录直接配置官方 Gemini API Key 或第三方兼容网关，桌面端与 CLI 分走两套配置：

1. **桌面端（Enterprise / Custom Gateway 模式）**：
   - **配置文件**：Windows 为 `C:\ProgramData\Antigravity\admin_settings.json`（macOS `/Library/Application Support/Antigravity/admin_settings.json`，Linux `/etc/antigravity/admin_settings.json`）；亦可通过环境变量 `AGY_LLM_GATEWAY_URL`、`AGY_LLM_GATEWAY_API_KEY`、`AGY_LLM_GATEWAY_WIRE_PROTOCOL`（`"genai"` 或 `"openai"`）、`AGY_LLM_GATEWAY_MODELS`、`AGY_LLM_GATEWAY_HEADERS` 触发。
   - **官方 Gemini API Key**：`gateway.enabled: true`、`url: "https://generativelanguage.googleapis.com"`（`2.35.x` 末尾**不可带 `/v1beta`**）、`wireProtocol: "genai"`，并通过 `customHeaders: { "x-goog-api-key": "<KEY>" }` 传密钥（官方接口校验该头而非 Bearer）。
   - **第三方兼容中转**：OpenAI 兼容接口设 `wireProtocol: "openai"` + `url` + `apiKey`；Gemini 原生兼容接口设 `wireProtocol: "genai"`（末尾不带 `/v1beta`）。
2. **CLI（`agy`）原生 API Key 模式**：
   - 配置文件 `~/.gemini/antigravity-cli/settings.json` 写 `{"modelProvider": "gemini"}`，配合环境变量 `GEMINI_API_KEY`（注意 `GOOGLE_API_KEY` 与 `.env` 在 CLI 中不生效）；第三方 Gemini 兼容中转可额外设 `GOOGLE_GEMINI_BASE_URL` 或配置 `customModelsConfig`。

## 按需深入阅读（相对路径）

> **跨平台 / Junction / 符号链接打开提示**：若本 Skill 通过 Windows Junction 或符号链接挂载在全局技能目录，直接拼 `../../` 会先按逻辑路径折叠而找不到正文。请先对本 `SKILL.md` 所在技能目录解析真实源目录（PowerShell `((Get-Item <skill_dir>).Target | Select-Object -First 1)`、Node `fs.realpathSync(<skill_dir>)`、Python `os.path.realpath(<skill_dir>)` 或 POSIX `realpath <skill_dir>`），再以源目录上两级（即 `hearth-library` 仓库根）拼接下面的相对路径打开；若为独立复制安装的实体目录，则直接在本机 `hearth-library` 仓库根目录按对应子路径读取。

- **公开架构对比、通用提示词清单与验证步骤完整正文**：[`../../harnesses/README.md`](../../harnesses/README.md)
- **28 家 Agent Harness 通用 IM 接入与叫醒能力调研（三档分级 / 通用适配器驱动模板 / ACP 专题）**：[`../../harnesses/im-integration-and-wake-survey.md`](../../harnesses/im-integration-and-wake-survey.md)
