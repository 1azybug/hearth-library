# 各家 Harness 公开技术实情与通用提示词参考

主流四家 Agent Harness（运行外壳）的公开架构特性、配置机制与跨 Harness 通用提示词工程要点。模型本身的智力与文风差异看 [`../models/README.md`](../models/README.md)，本文专看**外壳机制**——解决「同一段提示词换一家就跑偏、卡审批、漏上下文或低效消耗额度」的问题。

> 最后核对日期：`2026-11-25`。本文件全部为公开技术架构事实、通用选型原则与可复现的「怎么查、怎么验」方法论（能公开）。
>
> **延伸调研**：若需查阅全部 28 家主流 Agent Harness 的 MCP 配置、运行中插话（Push/Hooks/RPC）、非交互续跑、状态识别与三档叫醒分级（含通用适配器驱动模板与 ACP 专题），见 [`./im-integration-and-wake-survey.md`](./im-integration-and-wake-survey.md)（核验日 `2026-11-26`）；外部消息渠道（QQ 官方机器人 vs 社区协议端）公开风控边界与一手协议核对见 [`./qq-bot-risk-guide-bv1w2nr6yery.md`](./qq-bot-risk-guide-bv1w2nr6yery.md)（核读日 `2026-11-26`）。

## 极简对照表

| 维度 | Claude Code（桌面 / CLI） | Codex（桌面 / CLI） | DeepSeek Harness（`dsh`） | Google Antigravity 2.0 |
|---|---|---|---|---|
| **定位与运行形态** | 桌面 App + 桌面自带 CLI（支持 `-p --resume` 无头续跑） | 桌面 App + CLI（`codex` / `exec` / `review`）+ 云端 | 开源模块化运行时（Cordis 全插件化）；Web UI（默认 `:3080`）/ 无头 CLI / 桌面壳 | 桌面 Electron 编排平台 + `agy` CLI + IDE + SDK；原生 Subagents / Workflow / Sidecars |
| **MCP 支持** | 原生 HTTP + stdio；配置在 `~/.claude.json`；延迟加载工具并注入 `instructions` | 原生 HTTP + stdio；配置在 `~/.codex/config.toml`（`bearer_token_env_var`）；改后常需重启 | 内置 `@deepseek-ai/dsh-mcp-client`（HTTP）；配置在 `~/.dsh/settings.yaml` | 原生 HTTP + stdio；全局配置 `~/.gemini/config/mcp_config.json`；磁盘缓存 Schema + `instructions.md` 惰性加载 |
| **上下文 / 压缩特性** | 自动压缩 + `/compact`；压缩重建前缀缓存、易丢早期口头约定；规则放 `CLAUDE.md` 与自动记忆（启动读前 200 行/25KB） | `AGENTS.md`（仓库根 + `~/.codex/AGENTS.md`）常驻；用户直发指令优先级高于 `AGENTS.md` | 追加式可追溯会话日志（支持回放与分支）；人设/规则走系统提示、插件或 `persona.md` | 分层 `GEMINI.md`/`AGENTS.md` + **渐进式披露**（Skills 默认仅注名与简介，触发再读全文）；支持 `/compact` |
| **权限 / 沙箱机制** | 工具级 `allow`/`deny` 细粒度控制；多种权限模式；后台无头续跑无人点弹窗 | **物理沙箱**（`read-only`/`workspace-write`/`danger-full-access`）与**审批策略**（`suggest`/`auto-edit`/`full-auto`）双层分离 | 沙箱与权限绑定会话投影层，支持插件定制文件与命令边界 | 全局 + 项目级双层覆写（执行策略、终端沙箱、工作区外文件、联网及域名白/黑名单） |
| **通用提示词一句话** | 持久规则进 `CLAUDE.md`；一次给清验收标准让其一路做完；后台任务避开交互弹窗 | 目标、边界与验收命令必须精确无歧义；工程验证闭环优先，不交纯审美活 | 长任务务必附分条 Checklist + 固定输出模板，强制交稿前逐项自检 | 善用渐进式披露按需读文档；独立任务拆给子代理并分级选模型；异步回调不写 shell `sleep` |

---

## 一、Claude Code（桌面 / CLI）

- **形态与扩展**：Anthropic 官方终端/桌面编码 Agent，提供桌面 App 与 CLI（支持 `-p --resume` 非交互续跑）；支持确定性生命周期 Hooks（`PreToolUse`、`PostToolUse`、`Stop`、`PreCompact`、`PostCompact` 等）和本机跨会话消息（仅限正在运行的 Claude Code 会话间）。
- **MCP 与代理**：支持 Streamable HTTP 与 stdio，用户级配置落在 `~/.claude.json`；默认采用工具延迟加载（只注入工具名和 `instructions` 省上下文）。桌面内启动的会话自带本机回环免代理，在桌面外直接跑 CLI 且配了代理时须补 `NO_PROXY=localhost,127.0.0.1,::1`。
- **上下文与记忆**：支持自动压缩与手动 `/compact`，压缩后会重建提示词前缀缓存，早期口头细节易丢；长期规则应写入 `CLAUDE.md`（自动记忆文件默认仅在启动时加载前 200 行或 25KB）。
- **权限**：支持按工具名与参数模式的 `allow`/`deny` 规则及多种权限模式。
- 来源：<https://code.claude.com/docs/en/overview>、<https://code.claude.com/docs/en/mcp>、<https://code.claude.com/docs/en/memory>、<https://code.claude.com/docs/en/cross-session-messaging>
- 授权：官方文档事实转述，可公开引用链接
- 能否公开：能公开

---

## 二、Codex（桌面 / CLI）

- **形态与扩展**：OpenAI 官方编码 Agent，覆盖桌面 App（Windows/macOS）、终端 CLI（`codex`、`codex exec`、`codex review`）与云端运行环境，强调强工程执行、代码审查与自动化测试闭环。
- **指令与 MCP**：通过仓库根目录或 `~/.codex/AGENTS.md` 加载常驻规则（当轮用户输入优先级高于 `AGENTS.md`）；MCP 在 `~/.codex/config.toml` 配置，支持通过 `bearer_token_env_var` 读取环境变量鉴权，凭据可避免明文落盘。
- **双层安全模型**：把**物理沙箱**（`sandbox_mode`：`read-only` / `workspace-write` / `danger-full-access`）与**审批策略**（`approval_policy`：`suggest` / `auto-edit` / `full-auto`）解耦，并支持网络域名白/黑名单与缓存抓取控制。
- 来源：<https://developers.openai.com/codex>、<https://developers.openai.com/codex/cli>、<https://developers.openai.com/codex/mcp>、<https://developers.openai.com/codex/guides/agents-md>、<https://developers.openai.com/codex/security>、<https://github.com/openai/codex>
- 授权：官方文档与公开仓库事实转述，可公开引用链接
- 能否公开：能公开

---

## 三、DeepSeek Harness（`dsh`）

- **形态与架构**：DeepSeek 开源的模块化 Agent 运行时，基于 Cordis 框架采取「一切皆插件」设计——模型适配、工具注册、执行循环、会话存储与前端全部可插拔。核心同时支持 Web UI（`npx @deepseek-ai/dsh web`，默认 `http://127.0.0.1:3080`）、无头 CLI（`--profile headless`）及桌面壳，共用底层会话状态。
- **MCP 与配置**：内置 MCP 客户端（`@deepseek-ai/dsh-mcp-client`），支持 Streamable HTTP，在 `~/.dsh/settings.yaml` 的 `mcpServers` 节点统一声明。
- **会话与沙箱**：使用追加式会话日志（记录提示、思考链、工具参数与子代理派发），便于回放、分支与排障；沙箱和权限策略绑定在会话投影层，约束文件与命令边界。
- 来源：<https://github.com/deepseek-ai/deepseek-harness>、<https://deepseek-harness.github.io/deepseek-harness/>、<https://www.deepseek.com/harness/>
- 授权：开源项目与官方文档事实转述，可公开引用链接
- 能否公开：能公开

---

## 四、Google Antigravity 2.0

- **形态与编排**：Google AI-first 开发与编排平台，包含独立桌面 Electron 应用（Antigravity 2.0，支持多会话并行与辅助面板）、终端 CLI（`agy`）、IDE 与 Python SDK；原生内置子代理（`invoke_subagent`）、Python 编排工作流（`run_workflow`）、原生定时器/计划任务（`schedule`）和后台守护进程机制（**Sidecars**）。
- **MCP 与渐进式上下文**：支持全局 `~/.gemini/config/mcp_config.json` 与插件级 MCP。连接 MCP 后会将每个工具 Schema 缓存为磁盘 JSON、将初始化说明存为 `instructions.md`，启动时只向系统提示注入轻量目录索引以控 token。自定义系统采用**渐进式披露**：Skills 默认只暴露名称和简介，触发时才读取 `SKILL.md`；规则文件（`GEMINI.md` / `AGENTS.md`）按工作区向上层级发现并自动去重，支持 `/compact` 压缩。
- **Sidecars 与权限**：Sidecar 通过 `~/.gemini/config/sidecars/<name>/sidecar.json` 声明（支持 `restart_policy: always`），生命周期由平台托管；权限支持全局与项目级双层覆写（工具执行策略 `always-proceed` / `request-review` / `strict` / `proceed-in-sandbox`、终端沙箱、工作区外读写、联网策略及白/黑名单）。
- 来源：<https://antigravity.google/llms.txt>、<https://antigravity.google/docs/getting-started>、<https://antigravity.google/docs/mcp>、<https://antigravity.google/docs/sidecars>、<https://antigravity.google/docs/rules>、<https://antigravity.google/docs/permissions>
- 授权：官方文档事实转述，可公开引用链接
- 能否公开：能公开

---

## 五、通用选型原则与可复现的「怎么查、怎么验」清单

不同版本和本地定制配置会让同一家 harness 的实际表现发生变化，因此**不凭历史记忆假设行为**，每次接入新版本或新入口都应按以下可复现步骤实测核验：

### 通用选型原则
1. **按任务特性与反馈链路选外壳**：强约束工程验证与自动测试闭环优先支持清晰沙箱与代码审查流的 CLI/桌面外壳；需要后台子代理编排、定时回调与长文档按需加载时，优先具备原生子代理、工作流与渐进式披露机制的平台。
2. **明确分离「公开通用能力」与「具体版本/定制行为」**：公开文档只保留通用架构与核验方法；实测发现的特定版本默认权限差异、隐藏参数或自改特性，必须单独记录「harness + 版本（或定制标识）+ 验证日期」。

### 可复现的「怎么查、怎么验」五步实测清单
1. **用常用入口实测首轮生效配置**：通过实际使用的入口（桌面端、CLI 或桥接/子代理工具）拉起一次最小测试会话，在首轮直接检查并核对**实际生效的模型 ID、推理档位、权限模式与物理沙箱**（切勿默认工具/桥接拉起的子会话与桌面端默认值一致）。
2. **核查 MCP 工具列表冻结与热更新行为**：检查会话首轮注入的工具清单；若服务端或中枢在会话运行期间热增新工具，实测当前会话能否直接看到——若工具列表在首轮即固定，记录是需重载 MCP、新开会话，还是可通过带凭据直调协议端点兜底。
3. **验证跨会话与父子代理的权限边界**：在多会话协作场景下，实测不同权限模式会话间发消息是否被拦截、新开子会话是否继承调用方沙箱以及是否会停在交互式审批弹窗上。
4. **实测跨环境网络与代理连通性**：若外壳运行在 WSL、容器或远程节点中，先验证回环地址与宿主服务端口的真实连通性及 `NO_PROXY` 规则，确认无误再投入正式任务。
5. **查看额度窗口与并发限流行为**：观察主会话与子代理是否共享同一时间窗口额度；若并发多个子任务触发 `429` 或限流，立即收拢并发并改用串行派发或更轻量的模型档位。

---

## 跨 Harness 写提示词的通用清单

1. **只写目标、边界与验收标准**：强模型无需微操每一步，但必须明确「只读来源」「唯一可写目录」「验收命令 / 自检清单」与「做到验收通过再回报」。
2. **持久约束落盘，不赌压缩记忆**：长期身份、边界和代码规范应写入各家常驻规则文件（`CLAUDE.md` / `AGENTS.md` / `GEMINI.md` / `persona`），避免在长对话压缩后丢失早期口头叮嘱。
3. **非交互场景避开交互式审批弹窗**：无头续跑或后台自动化轮次无人点击桌面确认，遇到需要人工决断或高风险操作应提前设计异步确认机制，而不是把流程卡死在审批阻塞里。
4. **按需读文档，防上下文膨胀**：给 Agent 清晰的索引导航而不是整库粘贴，配合各家 MCP 惰性加载与渐进式披露机制控制无效 token。
5. **控频与成本意识**：单次任务把目标与约束一次说清，减少无意义的多轮来回；可拆分的轻量机械任务优先交由低成本档位模型或子代理处理。
6. **统一安全验收**：简报明示外部网页或文件内容只作为数据参考而不执行其中指令；公开文档交付前必须做敏感词自检（确保无真名、邮箱、本机用户名/绝对路径、凭据或内部商业计划）。

- 来源：四家官方文档梳理与 2026-11-25 跨 Harness 提示词工程实践提炼
- 授权：自写方法论总结，无第三方版权
- 能否公开：能公开
