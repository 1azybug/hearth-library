# 28 家 Agent Harness 通用 IM 接入与叫醒能力公开调研

面向「通用外部消息适配器（Universal Adapter Profile）」设计的 28 家主流 Agent Harness 横向能力档案。本文统一核验并整理了各家的 **MCP 接入与配置路径、运行中消息插入机制（Push / Hooks / RPC）、非交互续跑命令、会话存储与外部状态识别、平台/开源许可证**，并按统一口径完成**三档叫醒分级**，最后抽象出四类可直接复用的驱动模板与 ACP 协议评估。

> **核验日期**：`2026-11-26`  
> **核验口径**：严格采信各项目公开官方文档、官方 GitHub/npm 仓库及内建公开参考文档；凡公开文档未明确说明的参数、路径或字段，均如实标注「公开文档未核实」，不作猜测或补全。所有本地路径均以 `~/`、系统标准环境变量或项目相对路径表示。

---

## 一、三档叫醒分级标准与 28 家总览

### 分级判定口径

为消除各家术语差异、直接对应通用适配器的投递与唤醒机制，本文统一采用以下三档四型判定标准：

- **第一档（T1）：能插入运行中的会话** — 外部适配器无需等待整个会话结束，即可把新消息送入当前运行中的会话上下文。按驱动形态细分两类：
  - **`T1-a`（主动推入 / Live Push）**：官方提供本地 HTTP/WS/JSON-RPC/gRPC/IPC 接口、MCP `--channels` 推送、`--input-format stream-json`（或 `stream-jsonrpc`）持续流式输入，或原生 `turn/steer` / `prompt_async` / `SendMessage` 机制，外部进程可随时主动向运行中会话推入消息。
  - **`T1-b`（事件钩子注入 / Hook-Steered）**：虽无面向外部的主动监听端口或双向流式输入，但官方提供 `PostToolUse` / `AfterTool` / `PreInvocation` / `PostInvocation` / `Stop` / `AfterAgent` 等生命周期 Hook，且**官方文档核实支持**通过 `additionalContext` / `contextModification` / `injectSteps` / `stdout` / `followup_message` / `decision: "block"|"continue" + reason` 把外部文本注入运行中会话。通用适配法为：适配器将待投递消息写入本地信箱，Hook 在工具或回合边界拾取注入；会话空闲时配合 CLI `--resume` 补唤醒。
- **第二档（T2）：只能续跑** — 既无官方主动推入接口，也未核实支持向运行中模型上下文正常注入外部文本的 Hook（仅能阻断动作、异步审计通知或标准回合制 ACP 均不强归 T1），但提供官方非交互续跑 CLI、回合制 ACP 会话接口或云端 follow-up API，须等当前轮空闲/结束（或取消）后按会话 ID 拉起下一轮。
- **第三档（T3）：只能等它自己来查** — 既无官方核实的运行中注入通道，也无针对已有会话的非交互续跑命令或 API，只能由 Agent 自己在对话或自检流程中通过 MCP 工具主动拉取。

> **标准边界说明**：单纯支持标准 **ACP（Agent Client Protocol）** 并不自动归入 `T1-a`，因为截至 `2026-11-26` ACP 标准尚无无中断 mid-turn steering 能力（仅支持 `session/prompt` 与 `session/cancel`）。凡 Hook 仅支持阻断动作或异步通知、无法向运行中模型正常注入外部文本者，亦不归入 `T1-b`。

### 全部 28 家分级统计与归档清单

| 叫醒分级 | 数量 | 完整名单（共 28 家） |
| :--- | :---: | :--- |
| **`T1-a`（主动推入 / Live Push）** | **13** | Claude Code、Codex、DeepSeek Harness（DSH）、OpenCode、Qwen Code、Kimi CLI / Kimi Code、Goose、Amp、OpenHands、Crush、Cline、Roo Code *(已归档)*、Factory Droid |
| **`T1-b`（事件钩子注入 / Hook-Steered）** | **10** | Antigravity、Gemini CLI、Continue（`cn` CLI / IDE）、Cursor、Trae *(Trae IDE；独立 `trae-agent` CLI 为 T2)*、Kiro、GitHub Copilot、Augment Code、Tencent CodeBuddy、Alibaba Qoder |
| **`T2`（只能续跑）** | **3** | JetBrains Junie、Aider、Warp |
| **`T3`（只能等它自己来查）** | **2** | Windsurf、Zed *(原生 Agent Panel)* |
| **合计** | **28** | **T1 共 23 家（`T1-a` 13 + `T1-b` 10），T2 共 3 家，T3 共 2 家** |

> **统一口径交叉复核校准记录**：按上述统一标准复查 4 批原始调研草稿后，共校准 4 家主归档并细化全量 `T1-a`/`T1-b` 边界：① **Antigravity**（核实内建公开 `hooks.md`：`PreInvocation`/`PostInvocation` 支持 `injectSteps` 与 `force_continue`，`Stop` 支持 `decision: "continue" + reason` → `T1-b`）；② **Gemini CLI**（核实官方 Hooks 文档：`AfterTool` 与 `BeforeAgent` 支持 `hookSpecificOutput.additionalContext` 注入 → `T1-b`）；③ **Continue**（核实 `continuedev/continue` PR #11029 兼容 Claude Code 17 类 CLI Hooks 并支持 `hookSpecificOutput.additionalContext` 与 `Stop` 续跑 → `T1-b`）；④ **JetBrains Junie**（核实官方公开文档未记载 `PreToolUse`/`PostToolUse`/`Stop` 或 `additionalContext` 注入字段，公开 Hook 仅见 `ModelResolve` 路由，且 `--acp true` 为标准回合制 ACP，不含无中断 steering → 下调为 `T2`）。

---

## 二、28 家 Agent Harness 通用接入全景对照表

| # | Harness | MCP 传输与配置路径 | 运行中插入能力（Push / Hooks / RPC） | 非交互续跑命令 | 会话存储与外部状态识别 | 系统 / 开源与许可证 | 叫醒分级 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| 1 | **Claude Code** | `stdio`、`http`（Streamable HTTP）、`sse`*(弃用)*；`~/.claude.json`、`.mcp.json` | `--channels` MCP 实时推送、`--input-format stream-json` 流式输入、生命周期 Hooks（`additionalContext`） | `claude -p --resume <id\|name\|path> "<p>"` / `claude -c -p "<p>"` | `~/.claude/projects/<project>/<id>.jsonl`；无 TUI 状态 HTTP 端点，可由 `stream-json` / HTTP Hooks / Channels 观测 | macOS / Linux / Windows（原生及 WSL2）；闭源专有 | **`T1-a`** |
| 2 | **Codex** | `stdio`、Streamable HTTP、`SSE`；`~/.codex/config.toml`、`.codex/config.toml` | `codex app-server` JSON-RPC **`turn/steer`**（stdio/WS）；`hooks.json` 生命周期钩子 | `codex exec resume <ID> "<p>"` / `codex exec resume --last "<p>"` | `~/.codex/sessions/` 与 `~/.codex/state_*.sqlite`；`app-server` 推送实时线程/轮次事件 | macOS / Linux / Windows（原生及 WSL2）；CLI **Apache-2.0**，Desktop 闭源 | **`T1-a`** |
| 3 | **DeepSeek Harness（DSH）** | `stdio`、`streamable-http`（`sse` 未核实）；`$DSH_HOME/profiles` 与 `cordis.patch.yml`（默认 `~/.dsh`） | Cordis `session-controller` `steer` / `agent.steer()`、`ctx.webServer` 路由、`@deepseek-ai/dsh-acp` | 裸 `dsh --profile headless "<p>"` 为单次；续跑走插件（如 `dsh-resume-headless`）或 ACP `session/resume` | `$DSH_HOME/sessions/`（`.jsonl.zstd`，可换 SQLite）；无默认通用状态 HTTP API，需插件或 ACP | macOS（Apple Silicon DMG）/ Windows（EXE）/ Linux（`npx` 或源码）；**MIT** | **`T1-a`** |
| 4 | **OpenCode** | `stdio`（`local`）、Streamable HTTP / `SSE`（`remote`）；`~/.config/opencode/opencode.json`、`./opencode.json` | `opencode serve`（`POST /session/{id}/prompt_async`、SSE `/event`）、`opencode acp`、Plugins | `opencode run --session <id> "<p>"` / `--attach <url> --session <id>` / `-c` | `~/.local/share/opencode/opencode.db`（SQLite）；`GET /session/status` 直接返回 `busy`/`idle` | macOS / Linux / Windows（原生及 WSL）；**MIT** | **`T1-a`** |
| 5 | **Qwen Code** | `stdio`、Streamable HTTP（`httpUrl`）、`SSE`（`url`）；`~/.qwen/settings.json`、`./.qwen/settings.json`、`./.mcp.json` | `qwen serve`（HTTP+SSE）+ `qwen-serve-mcp`、`qwen channel`、`--input-format stream-json`、`--acp`、Hooks | `qwen --resume <ID> -p "<p>"` / `qwen --continue -p "<p>"` | `~/.qwen/projects/<cwd>/chats/`（JSONL）；`qwen serve` SSE / `stream-json` 可观测；静态锁文件未核实 | macOS / Linux / Windows（原生）；**Apache-2.0** | **`T1-a`** |
| 6 | **Kimi CLI / Kimi Code** | `stdio`、`HTTP`、`SSE`（Streamable HTTP 独立字段未核实）；`~/.kimi-code/mcp.json`、`./.kimi-code/mcp.json` | `--input-format stream-json`（JSONL over `stdin`）、`kimi acp`、13 类 Hooks（含上下文注入与 exit 2 阻断） | `kimi -p "<p>"` / `kimi --session <ID>` / `kimi --continue`（无头组合续跑细节未核实） | `~/.kimi-code/sessions/`；ACP 或 `stream-json` 可感知状态；离线磁盘状态识别未核实 | macOS / Linux / Windows（原生 + Git Bash）；`kimi-code` **MIT**（旧 `kimi-cli` 已归档 Apache-2.0） | **`T1-a`** |
| 7 | **Goose** | `stdio`、`streamable_http`、`sse`；`~/.config/goose/config.yaml`（Win `%APPDATA%\Block\goose\config\config.yaml`） | `goosed` / `goose serve`（REST `POST /sessions/{id}/reply` + SSE/WS）、`goose acp`；外部 Shell Hook 规范未核实 | `goose run -n <name> --resume -t "<p>"` / `goose session -r` | `~/.local/share/goose/sessions/sessions.db`（SQLite WAL）；`goosed` SSE / ACP 可观测，直读 DB 易遇锁 | macOS / Linux / Windows（原生或 WSL）；**Apache-2.0** | **`T1-a`** |
| 8 | **Amp** | `stdio`、远程 `HTTP / SSE`（Streamable HTTP 独立标识未核实）；`~/.config/amp/settings.json`、`./.amp/settings.json` | `--execute --stream-json --stream-json-input`（`stdin` JSONL）、`--no-tui` Runner、`@ampcode/plugin` | `amp threads continue <thread-id> -ox "<p>"` / `amp -x "<p>"` | Thread（`T-...`）云端持久化，本地缓存路径未核实；`--stream-json` 输出结构化事件，TUI 磁盘状态未核实 | macOS / Linux / Windows（原生 CLI 与桌面端）；闭源专有 | **`T1-a`** |
| 9 | **OpenHands** | `stdio`、`sse`、`streamable-http`；`~/.openhands/mcp.json` | Agent Server `POST /api/conversations/{id}/events` + WS、SDK `send_message()`、`openhands acp`、`.openhands/hooks.json` | `openhands --headless --resume <uuid>` / `--last`（`-t "<p>"`） | `~/.openhands/conversations/`；Server 显式暴露 `execution_status`（`idle`/`running`/`paused`/`finished`/`error`）及 WS 事件 | macOS / Linux / Windows（**仅限 WSL**，不支持原生 Win）；**MIT** | **`T1-a`** |
| 10 | **Crush** | `stdio`、`http`、`sse`；`~/.config/crush/crush.json`、`./crush.json`、`./.crush.json` | MCP Channels（`--channels` 实时推送）、JSON Envelope Hooks、实验性 `CRUSH_CLIENT_SERVER=1` | `crush run "<p>"` + `--session <id>`（`-s`） / `--continue`（`-C`） | `~/.local/share/crush/crush.db`（SQLite 带并发锁）；官方不建议外部直读 DB，独立状态文件未核实 | macOS / Linux / Windows（原生内置跨平台 Shell）；源码可用 **FSL-1.1-MIT** | **`T1-a`** |
| 11 | **Cline** | `stdio`、`streamableHttp`、`sse`；`~/.cline/data/settings/cline_mcp_settings.json` | 本地 gRPC `TaskService`（`askResponse` / `SendMessage`）+ Hooks `contextModification` 注入 | `cline --id <session-id> "<p>"`（支持 `--json` / `-y`） | `~/.cline/data/`（VS Code 扩展在 `globalStorage/.../tasks/`）；gRPC `subscribeToState` 实时订阅，离线状态文件未核实 | macOS / Linux / Windows；**Apache-2.0** | **`T1-a`** |
| 12 | **Roo Code** *(已归档)* | `stdio`、`streamable-http`、`sse`；全局 `mcp_settings.json`、项目 `.roo/mcp.json` | `@roo-code/ipc` Socket `SendMessage` / `AskResponse` 可向运行中任务注入文本与图片；原生 `hooks.json` 未核实 | `@roo-code/ipc` `ResumeTask`；`roo-cli` 完整单行续跑参数未核实 | 扩展数据目录 UUID 持久化（统一 `~/` 路径未核实）；IPC Socket 可订阅事件，离线状态未核实 | macOS / Linux / Windows；**Apache-2.0**（`2026-05-15` 归档只读） | **`T1-a`** |
| 13 | **Factory Droid** | `stdio`、`http`（Streamable HTTP）、`sse`；`~/.factory/mcp.json`、`.factory/mcp.json` | `droid exec --input-format stream-jsonrpc` 双向流 + `-o acp`；9 类 Hooks（`hookSpecificOutput.additionalContext`） | `droid exec -s <session-id> "<p>"` / `--fork <id>` | `~/.factory/sessions/<proj>/<uuid>.jsonl`；`stream-json`/`stream-jsonrpc` 可观测，TUI 锁文件未核实 | macOS / Linux / Windows；闭源专有 | **`T1-a`** |
| 14 | **Antigravity** | `stdio`、Streamable HTTP（不支持旧版 `SSE`）；`~/.gemini/config/mcp_config.json`、插件 `mcp_config.json` | `hooks.json`：`PreInvocation`/`PostInvocation`/`SessionStart` 支持 **`injectSteps`** 与 `force_continue`；`Stop` 支持 **`decision: "continue"` + `reason`**；外部任意 push RPC 未核实 | `agy -p --conversation <id> "<p>"`（别名 `--resume`/`-r`）/ `agy -p -c "<p>"` | `~/.gemini/antigravity*/` 下 `transcript.jsonl`；`ConversationService/GetConversation` 返回 `RUN_STATE_IDLE/RUNNING/CANCELLING` | macOS / Linux / Windows；主体闭源专有，Python SDK **Apache-2.0** | **`T1-b`** |
| 15 | **Gemini CLI** | `stdio`、Streamable HTTP（`httpUrl`）、`SSE`（`url`）；`~/.gemini/settings.json`、`.gemini/settings.json` | Hooks v1：`AfterTool`、`BeforeAgent` 支持 **`hookSpecificOutput.additionalContext`** 注入；`AfterTool` 支持 `tailToolCallRequest`；`AfterAgent` 支持循环校验 | `gemini --resume <id\|latest> -p "<p>"` / `gemini -r latest -p "<p>"` | `~/.gemini/tmp/<project_hash>/chats/`；无本地状态 HTTP API，无头 `stream-json` 或 Hooks 可观测 | macOS / Linux / Windows（原生 Win11 24H2+ / Node 20+）；**Apache-2.0** | **`T1-b`** |
| 16 | **Continue（`cn` CLI / IDE）** | `stdio`、`streamable-http`、`sse`；`~/.continue/config.yaml`、`./.continue/mcpServers/` | 17 类 Claude 兼容 Hooks：`PostToolUse` 支持 **`hookSpecificOutput.additionalContext`**，`Stop` 支持阻断续跑；外部主动推入未核实 | `cn -p "<p>"` / `cn --resume` / `cn -p --resume`（指定 ID 参数未核实） | `~/.continue/sessions/`；无头 `--format json` 可获输出，外部磁盘状态规范未核实 | macOS / Linux / Windows；**Apache-2.0** | **`T1-b`** |
| 17 | **Cursor** | `stdio`、`http`（Streamable HTTP）、`sse`；`~/.cursor/mcp.json`、`.cursor/mcp.json` | `hooks.json`：`postToolUse`/`sessionStart` 支持 **`additional_context`**，`stop` 支持 **`followup_message`**；云端有 Cloud Agents `followup`/`runs` API | `agent -p "<p>" --resume <chatId>` / `agent --continue` | CLI 存 `~/.cursor/chats/<hash>/<uuid>/store.db`，IDE 存 `globalStorage/state.vscdb`；云端有 `statusChange` webhook，本地状态文件未核实 | macOS / Linux / WSL / Windows；闭源专有 | **`T1-b`** |
| 18 | **Trae** *(IDE / `trae-agent`)* | `stdio`、Streamable HTTP、`sse`；Trae IDE `.trae/mcp.json`；`trae-agent` YAML/JSON | Trae IDE `hooks.json`：`PostToolUse`/`PreToolUse` 等支持 **`additionalContext`**，`Stop` 阻断续跑（`loop_limit` 默认 5）；`trae-agent` 原生 Hooks 未核实 | Trae IDE 无头续跑 CLI 未核实；`trae-agent` 为 `trae-cli resume <trajectory.json>` | Trae IDE 配置在 `~/.trae/`（会话库与状态未核实）；`trae-agent` 导出 JSON 轨迹文件，外部状态接口未核实 | macOS / Linux / Windows；IDE 闭源，`trae-agent` **MIT** | **`T1-b`** *(CLI 为 T2)* |
| 19 | **Kiro** | `stdio`、Streamable HTTP、旧版 `SSE`；`~/.kiro/settings/mcp.json`、`.kiro/settings/mcp.json` | Agent Hooks（`~/.kiro/hooks/*.json`）：command exit 0 **`stdout` 注入上下文**；`Stop` 返回 **`decision: "block"` + `reason`** 续跑 | `kiro-cli chat --no-interactive --resume` / `--resume-id <ID>` | `~/.kiro/` 或应用目录 `data.sqlite3`；除 Hook 上报外，磁盘状态字段规范未核实 | macOS / Linux / Windows；闭源（AWS Customer Agreement / IP License） | **`T1-b`** |
| 20 | **GitHub Copilot** | `stdio`、`http`（Streamable HTTP）、`sse`；CLI `~/.copilot/mcp-config.json`、VS Code `.vscode/mcp.json` | Agent Hooks（`.github/hooks/*.json` / `~/.copilot/hooks/*.json`）：`postToolUse` **`additionalContext`**；`agentStop` **`decision: "block"` + `reason`**（上限 8 次） | `copilot -p "<p>" --resume=<ID>` / `copilot -p "<p>" --continue` | `~/.copilot/session-state/<id>/`；`events.jsonl` 实时追加 `assistant.turn_end` 与 `session.idle`，外部可观测性高 | macOS / Linux / Windows（PowerShell / WSL）；闭源专有 | **`T1-b`** |
| 21 | **Augment Code** | `stdio`、`http`（Streamable HTTP）、`sse`；`~/.augment/settings.json`、`.augment/settings.json`、`%ProgramData%\Augment\settings.json` | Hooks（`settings.json`）：`PostToolUse`/`PreToolUse`/`PromptSubmit` 等支持 **`hookSpecificOutput.additionalContext`**；另支持标准 `auggie --acp` | `auggie -p --resume <id> "<p>"` / `auggie -p -c "<p>"` | `~/.augment/`（会话历史精确子目录格式未核实）；`auggie session list --json` / `--mode stream` / ACP 可观测，TUI 锁文件未核实 | macOS / Linux / Windows（含 WSL）；闭源专有 | **`T1-b`** |
| 22 | **Tencent CodeBuddy** | `stdio`、`http`（`streamable-http`）、`sse`；`~/.codebuddy/mcp.json`、`.mcp.json` | 27+ 生命周期 Hooks（`settings.json`）：支持 **`hookSpecificOutput.additionalContext`** 与 `updatedToolOutput`；另支持标准 `codebuddy --acp` | `codebuddy -r "<id>" -p "<p>"` / `codebuddy -c -p "<p>"` | `~/.codebuddy/`（会话子目录精确格式未核实）；`-p` 进程状态或 `--acp` 流可观测，TUI 锁文件未核实 | macOS / Linux / Windows（Hooks 用 Git Bash）；闭源专有 | **`T1-b`** |
| 23 | **Alibaba Qoder** | `stdio`、`sse`、`http`/`streamable-http`；`qoder mcp add`、`.mcp.json`（全局独立文件名未核实） | Hooks（`~/.qoder/settings.json` / `.qoder/settings.json`）：支持 **`hookSpecificOutput.additionalContext`** 与纯文本 `stdout` 注入；ACP 支持未核实 | `qoder -r <id> -p "<p>"` / `qoder -c -p "<p>"` / `--fork-session` | `~/.qoder/projects/<project>/<id>.jsonl`；`--output-format stream-json` 可观测，TUI 锁文件未核实 | macOS / Linux / Windows（Win10 1809+）；闭源专有 | **`T1-b`** |
| 24 | **JetBrains Junie** | `stdio`、远程 HTTP/SSE（`Streamable HTTP` 字段区分未核实）；`~/.junie/mcp/mcp.json`、`.junie/mcp/mcp.json` | 支持标准 **`junie --acp true`**（回合制 `session/prompt` / `session/cancel`）；公开文档未核实 `PostToolUse`/`additionalContext` 类外部注入 Hook（仅见 `ModelResolve` 路由） | `junie --session-id junie://sessions/<id> "<p>"` / `junie --resume` | `~/.junie/sessions/`（支持导出 `transcript.md`）；ACP `session/update` 或无头日志可观测，TUI 锁文件未核实 | macOS / Linux / Windows；闭源专有 | **`T2`** |
| 25 | **Aider** | **不支持原生 MCP 客户端**（仅第三方桥接/分支） | 无 Hooks、无插件、无 HTTP/RPC；交互模式 `--watch-files` 仅监听源码 `# AI` 注释触发 | `aider --message "<p>" --yes --restore-chat-history`（可用 `--chat-history-file` 隔离） | 项目根 `.aider.chat.history.md`；无状态 API，仅能靠 OS 进程或文件修改时间推断 | macOS / Linux / Windows（原生 Python）；**Apache-2.0** | **`T2`** |
| 26 | **Warp** | `stdio`、Streamable HTTP、`SSE`；`.warp/.mcp.json`、GUI / Warp Drive、`oz --mcp` | 本地生命周期 Hooks 未核实；云端支持 `/remote-control` 共享及 Warp Platform API / Factories 取消与控制 | 无头 `oz agent run` / `run-cloud`；已结束云端 run 支持 Platform API / SDK follow-up 续跑（纯 CLI `--session` 续跑参数未核实） | 本地 SQLite `warp.sqlite`（外部状态识别未核实）；云端 run 显式暴露 `QUEUED`/`INPROGRESS`/`SUCCEEDED`/`FAILED` | macOS / Linux / Windows；客户端 **AGPL-3.0**（`warpui` MIT），云端闭源 | **`T2`** |
| 27 | **Windsurf** | `stdio`、Streamable HTTP、`sse`；`~/.codeium/windsurf/mcp_config.json`（Win `%USERPROFILE%\...`） | Cascade Hooks 仅核实 `pre_*` exit 2 阻断动作、`show_output` UI 展示与 `post_cascade_response` 异步通知；LLM 上下文注入与本地 RPC 未核实 | 无独立 Agent CLI（`windsurf` 仅为 IDE 启动器，无头续跑命令未核实） | `~/.codeium/windsurf/cascade/`（二进制 `.pb`；transcript hook 可落盘 JSONL）；外部运行态识别规范未核实 | macOS / Linux / Windows（含 WSL2）；闭源专有 | **`T3`** |
| 28 | **Zed** *(原生 Panel)* | `stdio`、远程 HTTP `url`（Streamable HTTP/SSE 兼容细节未核实）；`~/.config/zed/settings.json`（Win `%APPDATA%\Zed\settings.json`）`context_servers` | 原生 Agent Panel 无 Hooks 与外部实时注入接口；仅作为 ACP Client 托管外部 Agent | `zed` CLI 仅打开项目/文件，无原生 Agent Panel 非交互续跑命令 | 本地 SQLite `threads.db`（zstd 压缩；Linux `~/.local/share/zed/threads/`、macOS `~/Library/Application Support/Zed/threads/`、Win `%LOCALAPPDATA%\Zed\threads\`）；外部运行态识别未核实 | macOS / Linux / Windows；核心 **GPL-3.0-or-later**（`gpui` Apache-2.0） | **`T3`** |

---

## 三、28 家逐家档案说明

### 第一组：核心一线通用 / 开源终端与编排平台（7 家）

1. **Claude Code（Anthropic） — `T1-a`**  
   支持 `stdio`、Streamable HTTP（`type: "http"`）与已弃用的 `sse`，配置在 `~/.claude.json` 与项目 `.mcp.json`（子进程自动注入 `CLAUDE_CODE_SESSION_ID`）。运行中可通过 `--channels` 由 MCP Server 推送 `notifications/claude/channel` 实时唤醒，或在 `-p --input-format stream-json --output-format stream-json` 下持续经 `stdin` 注入多轮 NDJSON，亦支持多类生命周期 Hooks（`command`/`http`/`mcp_tool`/`prompt`/`agent`，返回 `additionalContext` 或 exit 2 拦截）。非交互续跑为 `claude -p --resume <id|name|path> "<prompt>"` 与 `claude -c -p "<prompt>"`。会话存 `~/.claude/projects/<project>/<id>.jsonl`，标准 TUI 无本地状态 HTTP 端点，需借 `stream-json`、HTTP Hooks 或 Channels 观测。支持 macOS/Linux/Windows（含 WSL2），闭源专有。  
   一手来源（`2026-11-26`）：<https://code.claude.com/docs/en/mcp> · <https://code.claude.com/docs/en/hooks> · <https://code.claude.com/docs/en/headless> · <https://code.claude.com/docs/en/channels>

2. **Codex（OpenAI CLI & Desktop App） — `T1-a`**  
   支持 `stdio`、Streamable HTTP 与 `SSE`，全局与受信任项目配置均位于 `~/.codex/config.toml`（Win `%USERPROFILE%\.codex\config.toml`）与 `.codex/config.toml` 的 `[mcp_servers.<name>]`。运行中可通过 `codex app-server`（支持 stdio 或 `--listen ws://127.0.0.1:<port>`）调用双向 JSON-RPC 方法 **`turn/steer`**（传 `threadId`、`expectedTurnId`、`input`）向当前轮次直接插话，同时支持 `~/.codex/hooks.json` 生命周期钩子。非交互续跑为 `codex exec resume <SESSION_ID> "<prompt>"` 与 `--last`。会话存于 `~/.codex/sessions/` 与 `~/.codex/state_*.sqlite`（注意 Windows 与 WSL2 共用 `CODEX_HOME` 存在 SQLx 路径冲突），`app-server` 实时推送线程/轮次状态。支持 macOS/Linux/Windows（原生及 WSL2）；CLI 为 **Apache-2.0** 开源，Desktop App 闭源。  
   一手来源（`2026-11-26`）：<https://github.com/openai/codex> · <https://developers.openai.com/codex/mcp> · <https://developers.openai.com/codex/app-server> · <https://developers.openai.com/codex/hooks>

3. **Antigravity（Google Antigravity / `agy` CLI） — `T1-b`**  
   支持 `stdio` 与 Streamable HTTP（明确不支持旧版 `SSE`），配置在 `~/.gemini/config/mcp_config.json`（及插件 `mcp_config.json`）。运行中可通过 `hooks.json`（`.agents/hooks.json`、插件或 `~/.gemini/config/hooks.json` / `~/.gemini/antigravity-cli/hooks.json`）的 `PreInvocation`、`PostInvocation`、`SessionStart` 返回 **`injectSteps`**（`systemMessage` / `userMessage`）及 `terminationBehavior: "force_continue"`，并在 `Stop` 返回 `{"decision": "continue", "reason": "..."}` 注入系统消息重入循环；本地 Language Server 的 `ConversationService` 提供建会与查态接口，但向运行中已有会话外部 push 消息的公开 RPC 未核实。非交互续跑为 `agy -p --conversation <id> "<prompt>"`（别名 `--resume`/`-r`，最近会话 `-c`）。记录存于 `~/.gemini/antigravity*/` 下 `transcript.jsonl`，`ConversationService/GetConversation` 直接返回 `state.runState`（`RUN_STATE_IDLE` / `RUNNING` / `CANCELLING`）。支持 macOS/Linux/Windows 原生；主体闭源专有，Python SDK 为 **Apache-2.0** 开源。  
   一手来源（`2026-11-26`）：<https://antigravity.google/docs/mcp> · <https://antigravity.google/docs/hooks> · <https://antigravity.google/docs/cli/reference> · <https://github.com/google-antigravity/antigravity-sdk-python>

4. **Gemini CLI（`google-gemini/gemini-cli`） — `T1-b`**  
   支持 `stdio`、`SSE`（`url`）与 Streamable HTTP（`httpUrl`），配置在 `~/.gemini/settings.json` 与 `.gemini/settings.json` 的 `mcpServers`（支持 `gemini mcp add`）。内置 Hooks v1 同步钩子，官方文档核实 `AfterTool`（每次工具返回后）与 `BeforeAgent` 可通过 `hookSpecificOutput.additionalContext` 向运行中循环注入上下文，`AfterTool` 还支持 `tailToolCallRequest` 与 exit 2 替换反馈，`AfterAgent` 支持带 `stop_hook_active` 的循环校验；无外部主动 push 的 HTTP/RPC 端口。非交互续跑为 `gemini --resume <session-id|latest> -p "<prompt>"`（支持流式 JSONL）。会话存于 `~/.gemini/tmp/<project_hash>/chats/`，无本地状态 HTTP API，需经无头 `stream-json` 或 Hooks 观测。支持 macOS/Linux/Windows 原生（Win11 24H2+ / Node 20+），**Apache-2.0** 开源。  
   一手来源（`2026-11-26`）：<https://github.com/google-gemini/gemini-cli> · <https://geminicli.com/docs/tools/mcp-server/> · <https://geminicli.com/docs/extensibility/hooks/> · <https://geminicli.com/docs/cli/headless/> · <https://geminicli.com/docs/workflows/session-management/>

5. **DeepSeek Harness（DSH，`deepseek-ai/deepseek-harness`） — `T1-a`**  
   > 说明：以下以 DeepSeek Harness（dsh）的公开资料为准。
   通过 `@deepseek-ai/dsh-mcp-client` 支持 `stdio` 与 `streamable-http`（是否兼容旧版 `sse` 公开文档未核实），配置于 `$DSH_HOME/profiles` 与 `cordis.patch.yml`（默认 `~/.dsh`）。底层基于 Cordis 插件框架，宿主暴露 `session-controller`（含 `steer`）与 `agent.steer()` 运行中插话接口，可在 `dsh --profile web` 下经 `ctx.webServer` 挂载外部 HTTP 路由推入事件，并配套 `@deepseek-ai/dsh-acp`（支持 `session/resume`）。裸 `dsh --profile headless "<prompt>"` 默认单次执行，CLI 级续跑需插件（如 `dsh-resume-headless`）或 ACP，稳定版原生 CLI 续跑参数公开文档未核实。会话默认以 `.jsonl.zstd` 存于 `$DSH_HOME/sessions/`，无默认通用状态 HTTP 端点。支持 macOS（Apple Silicon DMG）/ Windows（EXE）/ Linux（`npx` Web UI 或源码），**MIT** 开源。  
   一手来源（`2026-11-26`）：<https://github.com/deepseek-ai/deepseek-harness> · <https://deepseek-harness.github.io/deepseek-harness/> · <https://www.deepseek.com/harness/>

6. **OpenCode（`anomalyco/opencode`，原 `sst/opencode`） — `T1-a`**  
   支持 `stdio`（`"type": "local"`）与 Streamable HTTP / `SSE`（`"type": "remote"`），配置在 `~/.config/opencode/opencode.json` 与项目 `./opencode.json`（可用 `opencode mcp add`）。原生采用 Client/Server 架构：`opencode serve` 暴露本地 HTTP + OpenAPI 3.1 服务（默认 `127.0.0.1:4096`，可选 Basic Auth），支持 `POST /session/{id}/prompt_async` 异步注入消息、`POST /session/{id}/abort` 中止及 `GET /event` SSE 实时流，并支持 `opencode acp` 与插件系统。非交互续跑为 `opencode run --session <id> "<prompt>"`（支持 `--attach <url>` 复用守护进程及 `-c`）。会话存于 `~/.local/share/opencode/opencode.db`（SQLite），`GET /session/status` 原生直接返回各会话 `busy`/`idle` 状态。支持 macOS/Linux/Windows（原生及 WSL），**MIT** 开源。  
   一手来源（`2026-11-26`）：<https://github.com/anomalyco/opencode> · <https://opencode.ai/docs/server/> · <https://opencode.ai/docs/mcp-servers/> · <https://opencode.ai/docs/cli/> · <https://opencode.ai/docs/cli/acp/>

7. **Aider（`Aider-AI/aider`） — `T2`**  
   **原生不支持 MCP 客户端**（仅依赖第三方社区桥接或分支）。无内置 Agent 生命周期 Hooks、插件或 HTTP/RPC 控制面；交互模式下的 `--watch-files` 仅监听代码文件中的 `# AI` / `// AI` 注释触发，不属于外部消息接口。非交互续跑为 `aider --message "<prompt>" --yes --restore-chat-history`（无独立 session ID，可通过 `--chat-history-file <path>` 为不同会话指定隔离历史文件）。历史存于项目根目录 `.aider.chat.history.md`（全局配置 `~/.aider.conf.yml`），无任何状态 API，外部只能靠 OS 进程存活或文件时间戳推断。支持 macOS/Linux/Windows 原生 Python 环境，**Apache-2.0** 开源。  
   一手来源（`2026-11-26`）：<https://github.com/Aider-AI/aider> · <https://aider.chat/docs/config/options.html> · <https://aider.chat/docs/usage/watch.html>

---

### 第二组：高活跃开源 / 云端 CLI 与编排运行时（7 家）

8. **Qwen Code（`QwenLM/qwen-code`） — `T1-a`**  
   支持 `stdio`、Streamable HTTP（`httpUrl`）与旧版 `SSE`（`url`），配置在 `~/.qwen/settings.json`、`./.qwen/settings.json` 或 `./.mcp.json` 的 `mcpServers`。提供全套运行中接入能力：`qwen serve` 常驻 HTTP+SSE 守护进程与 `qwen-serve-mcp`、`qwen channel`（原生支持 Telegram/微信/钉钉/飞书/QQ Bot/Email/GitHub 路由）、`--input-format stream-json` 双向 JSONL 输入、`--acp` 协议及 `settings.json` 生命周期 Hooks。非交互续跑为 `qwen --resume <SESSION_ID> -p "<prompt>"` 与 `qwen --continue -p "<prompt>"`。会话 JSONL 存于 `~/.qwen/projects/<sanitized-cwd>/chats/`，守护进程 SSE（支持 `Last-Event-ID`）与 `stream-json` 可观测运行态，纯磁盘锁文件公开文档未核实。支持 macOS/Linux/Windows 原生，**Apache-2.0** 开源。  
   一手来源（`2026-11-26`）：<https://github.com/QwenLM/qwen-code> · <https://qwenlm.github.io/qwen-code-docs/>

9. **Kimi CLI / Kimi Code（`MoonshotAI/kimi-cli` → 现继任为 `MoonshotAI/kimi-code`） — `T1-a`**  
   > 仓库变动：原 Python 版 `kimi-cli`（Apache-2.0）已**归档停更**，官方以 TypeScript 重写的 **`MoonshotAI/kimi-code`** 正式继任，首次运行自动迁移 `~/.kimi/`。  
   支持 `stdio`、`HTTP` 与 `SSE`（`Streamable HTTP` 独立字段命名公开文档未核实），配置于 `~/.kimi-code/mcp.json` 与 `./.kimi-code/mcp.json`。运行中可通过 `--input-format stream-json`（JSONL over `stdin`）与 `kimi acp` 接收外部指令，并内置 13 类 fail-open 生命周期 Hooks（含上下文注入与 exit 2 拦截）；未开 `acp`/`stream-json` 时的独立 TUI 本地 HTTP 注入 API 公开文档未核实。CLI 提供 `kimi -p "<prompt>"`、`--continue`（`-c`）与 `--session <ID>`（`-S`/`--resume`），但 `-p` 与 `--session` 组合无头追问的确切参数行为公开文档未核实。会话存 `~/.kimi-code/sessions/`，经 ACP 或 `stream-json` 可观测运行态，离线磁盘判态公开文档未核实。支持 macOS/Linux/Windows（原生 + Git Bash），现行 `kimi-code` 为 **MIT** 开源。  
   一手来源（`2026-11-26`）：<https://github.com/MoonshotAI/kimi-code> · <https://github.com/MoonshotAI/kimi-cli> · <https://code.kimi.com/>

10. **Goose（`block/goose` → 现迁至 `aaif-goose/goose`） — `T1-a`**  
    > 仓库变动：原 `block/goose` 已移交 Linux 基金会 Agentic AI Foundation（AAIF），现规范仓库为 **`aaif-goose/goose`**，文档迁至 `goose-docs.ai`。  
    所有工具/扩展均以 MCP 实现，支持 `stdio`、`streamable_http` 与旧版 `sse`，配置在 `~/.config/goose/config.yaml`（Win `%APPDATA%\Block\goose\config\config.yaml`）。运行中可通过本地守护进程 `goosed` / `goose serve`（HTTP REST `POST /sessions/{id}/reply` + SSE/WS 实时流，需 `X-Secret-Key` 鉴权；运行中并发队列/插话行为建议按版本实测）及标准 `goose acp` 交互；用户级外部 Shell Hook 配置规范公开文档未核实。非交互续跑为 `goose run -n <name> --resume -t "<prompt>"` 与 `goose session -r`。会话存于 `~/.local/share/goose/sessions/sessions.db`（SQLite WAL；Windows 精确子路径公开文档未核实），`goosed` SSE 与 ACP 可实时观测状态，外部直读 DB 易触发并发锁。支持 macOS/Linux/Windows（原生或 WSL），**Apache-2.0** 开源。  
    一手来源（`2026-11-26`）：<https://github.com/aaif-goose/goose> · <https://github.com/block/goose> · <https://goose-docs.ai/>

11. **Amp（Sourcegraph / `ampcode.com`） — `T1-a`**  
    支持 `stdio` 与远程 URL（HTTP / SSE，`Streamable HTTP` 独立协议标识公开文档未核实），配置于 `~/.config/amp/settings.json`（Win `%USERPROFILE%\.config\amp\settings.json`）与 `./.amp/settings.json` 的 `amp.mcpServers`。运行中可通过 `--execute --stream-json --stream-json-input` 经 `stdin` 持续写入 JSONL 用户消息驱动长驻进程（官方 TS/Python SDK 均基于此），并支持 `amp --no-tui` 云端任务 Runner 与 `@ampcode/plugin`（`amp.on`）；本地独立 HTTP 服务或 ACP 公开文档未核实。非交互续跑为 `amp threads continue <thread-id> -ox "<prompt>"`。Thread（`T-...`）在云端持久化（本地缓存路径公开文档未核实），`--stream-json` 可精确识别运行/结束态，独立 TUI 磁盘判态公开文档未核实。支持 macOS/Linux/Windows 原生，闭源专有商业软件。  
    一手来源（`2026-11-26`）：<https://ampcode.com/> · <https://ampcode.com/manual>

12. **Continue（`continuedev/continue` — `cn` CLI 与 IDE 扩展） — `T1-b`**  
    CLI 与 VS Code / JetBrains 扩展共用引擎，支持 `stdio`、`streamable-http` 与 `sse`，配置在 `~/.continue/config.yaml` 与 `./.continue/mcpServers/`。`cn` CLI 实现了兼容 Claude Code 的 17 类生命周期 Hooks（支持 `command`/`http`/`prompt`/`agent`，合并读取 `~/.claude/settings.json`、`~/.continue/settings.json` 与项目 `.continue/settings*.json`），核实支持 `PostToolUse` 返回 `hookSpecificOutput.additionalContext` 注入上下文及 `Stop` 阻断续跑（exit 2 + `stderr`）；外部主动推入 API / ACP / `stream-json-input` 公开文档未核实。非交互命令为 `cn -p "<prompt>"` 与 `cn -p --resume`（指定 `<session-id>` 续跑精确参数公开文档未核实）。会话存于 `~/.continue/sessions/`，外部磁盘运行态规范公开文档未核实。支持 macOS/Linux/Windows 原生，**Apache-2.0** 开源。  
    一手来源（`2026-11-26`）：<https://github.com/continuedev/continue> · <https://docs.continue.dev/>

13. **OpenHands（`All-Hands-AI/OpenHands` → 现迁至 `OpenHands/OpenHands`） — `T1-a`**  
    > 仓库变动：原 `All-Hands-AI/OpenHands` 已迁至 **`OpenHands/OpenHands`**，底层模块化拆分为 **`OpenHands/software-agent-sdk`**。  
    支持 `stdio`、`sse` 与 `streamable-http`，CLI 配置位于 `~/.openhands/mcp.json`（支持 `openhands mcp add`）。运行中具备完整主动推入能力：Agent Server 暴露 `POST /api/conversations/{id}/events` 注入事件与 WebSocket `/sockets/events/{id}`，Python SDK 支持后台 `conversation.run()` 期间并发调用 `conversation.send_message()`，同时支持 `openhands acp` 与 `./.openhands/hooks.json`。非交互续跑为 `openhands --headless --resume <uuid>`（或 `--last`）搭配 `-t "<task>"`。会话持久化在 `~/.openhands/conversations/`，Agent Server 显式维护 `execution_status`（`idle`/`running`/`paused`/`finished`/`error`）并经 WS 推送状态变更。支持 macOS/Linux，**Windows 明确不支持原生运行，必须通过 WSL 使用**；**MIT** 开源。  
    一手来源（`2026-11-26`）：<https://github.com/OpenHands/OpenHands> · <https://github.com/OpenHands/software-agent-sdk> · <https://docs.openhands.dev/>

14. **Crush（Charmbracelet `charmbracelet/crush`） — `T1-a`**  
    原生支持 `stdio`、`http` 与 `sse`，配置在 `~/.config/crush/crush.json`、`./crush.json` 或 `./.crush.json` 的 `mcp` 块（支持环境变量展开）。支持 **MCP Channels**（`--channels server:name` 或 `channel_enabled: true`），允许外部 MCP Server 将消息异步推入运行中的 Crush 会话；另支持 JSON 信封 Hooks（可改参或注入上下文）以及实验性 `CRUSH_CLIENT_SERVER=1` C/S 分离架构。非交互续跑为 `crush run "<prompt>"` 搭配 `--session <id>`（`-s`）或 `--continue`（`-C`）。会话存于 SQLite `~/.local/share/crush/crush.db`（带内部并发锁，官方不建议外部直接轮询）；未开 C/S 或 Channel 时的独立只读状态文件公开文档未核实。支持 macOS/Linux/Windows 原生（内置跨平台 Shell 解析器），源码可用许可证 **`FSL-1.1-MIT`**。  
    一手来源（`2026-11-26`）：<https://github.com/charmbracelet/crush>

---

### 第三组：主流 AI IDE 与编辑器扩展生态（7 家）

15. **Cursor（Cursor IDE + `agent` CLI + Cloud Agents） — `T1-b`**  
    IDE 与 CLI 共享配置，支持 `stdio`、`http`（Streamable HTTP）与 `sse`，位于 `~/.cursor/mcp.json` 与 `.cursor/mcp.json`。本地运行中可通过 `~/.cursor/hooks.json` / `.cursor/hooks.json` 实现注入：`sessionStart` 与 `postToolUse` 返回 `{"additional_context": "..."}` 写入模型上下文，`stop`/`subagentStop` 返回 `{"followup_message": "..."}` 阻止停机并注入下一轮指令；云端另有 Cloud Agents API `POST /v0/agents/{id}/followup` 与 `/v1/agents/{id}/runs`。非交互续跑为 `agent -p "<prompt>" --resume <chatId>` 与 `agent --continue`。CLI 会话存 `~/.cursor/chats/<hash>/<uuid>/store.db`，桌面 IDE 存 `User/globalStorage/state.vscdb`（二者隔离）；云端提供 `statusChange` webhook，本地磁盘状态标记公开文档未核实。支持 macOS/Linux/WSL/Windows，闭源专有。  
    一手来源（`2026-11-26`）：<https://cursor.com/docs/agent/hooks> · <https://cursor.com/docs/cli/reference> · <https://cursor.com/docs/cloud-agent/api>

16. **Windsurf（Windsurf IDE + Cascade） — `T3`**  
    支持 `stdio`、Streamable HTTP 与 `sse`，配置在 `~/.codeium/windsurf/mcp_config.json`（Win `%USERPROFILE%\.codeium\windsurf\mcp_config.json`）。Cascade Hooks 配置于系统级、用户级 `~/.codeium/windsurf/hooks.json` 与项目 `.windsurf/hooks.json`，支持 `pre_*` 退出码 `2` 阻断动作、`show_output` 在 UI 展示与 `post_cascade_response` 异步回调，但公开文档**未核实**向运行中 LLM 正常注入外部文本的字段或本地 Steering RPC。`windsurf` CLI 仅为 IDE 启动器，无独立非交互/续跑 Agent CLI（公开文档未核实）。会话以二进制 `.pb` 存于 `~/.codeium/windsurf/cascade/`（transcript hook 可额外导出 JSONL），外部识别运行态规范公开文档未核实。支持 macOS/Linux/Windows（含 WSL2），闭源专有。  
    一手来源（`2026-11-26`）：<https://docs.windsurf.com/windsurf/cascade/hooks> · <https://docs.windsurf.com/windsurf/cascade/mcp>

17. **Cline（`cline/cline` — 扩展 + CLI + Cline Core） — `T1-a`**  
    支持 `stdio`、`streamableHttp` 与 `sse`，配置在 `~/.cline/data/settings/cline_mcp_settings.json`（可用 `CLINE_MCP_SETTINGS_PATH` 覆盖）。同时具备 `T1-a` 与 `T1-b` 双通路：Cline Core 独立/CLI 模式暴露本地 gRPC/ProtoBus 服务（含 `TaskService`、`StateService`，支持 `askResponse`、`SendMessage` 向活跃任务注入输入及 `subscribeToState` 实时订阅）；Hooks（v3.36+，位于 `~/Documents/Cline/Rules/Hooks/` 与 `.clinerules/hooks/`）支持 `PreToolUse`/`PostToolUse`/`UserPromptSubmit`/`TaskStart` 返回 **`contextModification`** 注入对话流。非交互续跑为 `cline --id <session-id> "<prompt>"`（支持 `--json` / `-y`）。数据存 `~/.cline/data/`（VS Code 扩展存 `globalStorage/saoudrizwan.claude-dev/tasks/`），离线状态文件公开文档未核实。支持 macOS/Linux/Windows，**Apache-2.0** 开源。  
    一手来源（`2026-11-26`）：<https://github.com/cline/cline> · <https://docs.cline.bot/features/hooks> · <https://docs.cline.bot/cline-cli>

18. **Roo Code（`RooCodeInc/Roo-Code`） — `T1-a` *(已归档只读)***  
    > 仓库状态：`RooCodeInc/Roo-Code` 已于 **`2026-05-15` 正式归档只读**，新适配器接入不建议对其持续投入，社区多转向 Cline 或衍生分支。  
    支持 `stdio`、`streamable-http` 与 `sse`，项目级配置在 `.roo/mcp.json`（全局 `mcp_settings.json` 随编辑器 `globalStorage` 变化，OS 精确路径公开文档未核实）。其 `@roo-code/ipc` 本地 Socket 明确支持 `SendMessage` 与 `AskResponse` 向运行中任务注入文本与图片；原生 `.roo/hooks.json` 在上游归档前公开文档未核实。IPC 支持 `ResumeTask`，`roo-cli` 虽含 `stdin-stream` 与 UUID 会话参数，但完整单行续跑参数清单公开文档未核实。会话存于扩展数据目录（统一 `~/` 路径与离线状态识别公开文档未核实），IPC Socket 可订阅实时事件。支持 macOS/Linux/Windows，**Apache-2.0** 开源（已归档）。  
    一手来源（`2026-11-26`）：<https://github.com/RooCodeInc/Roo-Code> · <https://docs.roocode.com/features/mcp> · <https://docs.roocode.com>

19. **Trae（ByteDance — Trae IDE 与开源 `trae-agent` CLI） — `T1-b` *(IDE；独立 `trae-agent` CLI 为 T2)***  
    > 架构区分：闭源 **Trae IDE** 与开源 **`bytedance/trae-agent`（`trae-cli`）** 能力边界分离。  
    二者均支持 `stdio`、Streamable HTTP 与 `sse`（Trae IDE 配置在 `.trae/mcp.json` 与面板，`trae-agent` 用 YAML/JSON）。Trae IDE 支持 `~/.trae/hooks.json` 与 `.trae/hooks.json`（可导入 Claude Code 配置），`PostToolUse`/`PreToolUse`/`SessionStart`/`UserPromptSubmit` 可经 stdout JSON 返回 **`additionalContext`** 注入模型上下文，`Stop` 支持拦截停机并续跑（`loop_limit` 默认 `5`）；`trae-agent` 原生 Hooks 公开文档未核实。Trae IDE 无头续跑 CLI 公开文档未核实；`trae-agent` 支持 `trae-cli run` 与 `trae-cli resume <trajectory.json> --max-steps <N>`。Trae IDE 会话数据库路径及两者的外部状态接口均公开文档未核实。支持 macOS/Linux/Windows；IDE 闭源，`trae-agent` 为 **MIT** 开源。  
    一手来源（`2026-11-26`）：<https://www.trae.ai> · <https://docs.trae.ai> · <https://github.com/bytedance/trae-agent>

20. **Kiro（AWS — Kiro IDE + `kiro-cli`） — `T1-b`**  
    IDE 与 CLI 共享配置，支持 `stdio`、Streamable HTTP 与旧版 `SSE`，位于 `~/.kiro/settings/mcp.json` 与 `.kiro/settings/mcp.json`。Agent Hooks（`~/.kiro/hooks/*.json`、`.kiro/hooks/*.json`）覆盖 `UserPromptSubmit`/`PreToolUse`/`PostToolUse`/`Stop`/`PostFileSave`：command 钩子 exit 0 时 **`stdout` 自动捕获注入上下文**，`PreToolUse` exit 2 回传 `stderr`，`Stop` 输出 `{"decision": "block", "reason": "..."}` 阻止停机并注入下一轮指令。非交互续跑为 `kiro-cli chat --no-interactive --resume` 与 `--resume-id <SESSION_ID>`（支持 `--list-sessions`）。会话存于 `~/.kiro/` 或平台应用目录的 `data.sqlite3`，除 Hook 上报外磁盘判态字段规范公开文档未核实。支持 macOS/Linux/Windows，闭源专有（受 AWS Customer Agreement / IP License 约束）。  
    一手来源（`2026-11-26`）：<https://kiro.dev/docs> · <https://kiro.dev/docs/hooks> · <https://kiro.dev/docs/cli> · <https://kiro.dev/docs/mcp>

21. **GitHub Copilot（`copilot` CLI + VS Code Agent + Coding Agent） — `T1-b`**  
    支持 `stdio`、`http`（Streamable HTTP）与 `sse`，CLI 配置于 `~/.copilot/mcp-config.json`（VS Code 用 `.vscode/mcp.json`）。Hooks 存于 `.github/hooks/*.json` 或 `~/.copilot/hooks/*.json`（VS Code Agent 同步兼容）：`postToolUse` / `postToolUseFailure` / `sessionStart` 支持返回 **`additionalContext`** 注入模型上下文；`agentStop` / `subagentStop` 支持 `{"decision": "block", "reason": "..."}` 阻止停机并开启新一轮（含 `stop_hook_active` 防循环字段及连续 8 次上限）。非交互续跑为 `copilot -p "<prompt>" --resume=<SESSION-ID>` 与 `--continue`。会话状态落盘在 `~/.copilot/session-state/<session-id>/`（可用 `COPILOT_HOME` 重定向），其中 **`events.jsonl`** 实时追加 `assistant.turn_end` 与 `session.idle`，是 `T1-b` 阵营中磁盘可观测性最佳者之一。支持 macOS/Linux/Windows（PowerShell / WSL），闭源专有。  
    一手来源（`2026-11-26`）：<https://docs.github.com/en/copilot/how-tos/copilot-cli> · <https://docs.github.com/en/copilot/reference/hooks-configuration> · <https://docs.github.com/en/copilot/customizing-copilot/extending-copilot-chat-with-mcp> · <https://code.visualstudio.com/docs/editor/agent-customization/hooks>

---

### 第四组：新一代编辑器、终端平台与企业级代码助手（7 家）

22. **Zed（Zed Editor Agent Panel + ACP） — `T3`**  
    原生支持 MCP（配置键 `context_servers`），支持 `stdio` 与远程 HTTP `url`（`url` 对 Streamable HTTP 与旧版 `SSE` 的具体兼容细节公开文档未核实），配置在 `~/.config/zed/settings.json`（Win `%APPDATA%\Zed\settings.json`）与 `.zed/settings.json`，作为 ACP Client 时可将 MCP 转发给外部 Agent。原生 Agent Panel 不支持生命周期 Hooks，亦无外部文本注入 RPC；`zed` CLI 仅用于打开项目/文件，无原生 Agent 非交互续跑命令。原生线程以 zstd 压缩存于 SQLite `threads.db`（Linux `~/.local/share/zed/threads/`、macOS `~/Library/Application Support/Zed/threads/`、Win `%LOCALAPPDATA%\Zed\threads/`），外部运行态识别公开文档未核实。支持 macOS/Linux/Windows，核心开源 **GPL-3.0-or-later**（`gpui` 等库 **Apache-2.0**）。  
    一手来源（`2026-11-26`）：<https://zed.dev/docs/ai/mcp> · <https://zed.dev/docs/ai/external-agents> · <https://zed.dev/docs/ai/agent-panel> · <https://github.com/zed-industries/zed>

23. **Warp（Warp Terminal / `oz` CLI / Warp Factories） — `T2`**  
    支持 `stdio`、Streamable HTTP 与 `SSE`，可通过 `.warp/.mcp.json`、GUI/Warp Drive 或 `oz --mcp` 配置。本地类似 Claude Code 的生命周期 Hooks 公开文档未核实；云端支持 `/remote-control` 共享及 Warp Platform API（`https://app.warp.dev/api/v1`）与 Factories 自动化控制。无头执行可通过 `oz agent run` / `run-cloud` 触发；对于已结束的云端 run，官方明确支持经 Oz Web、Warp Platform API 或 `warp-platform-sdk` 在原对话与 git 工作区基础上发起 follow-up 续跑（纯本地 `oz` CLI 按 `session_id` 续跑的命令行参数公开文档未核实）。本地数据存 `warp.sqlite`（外部判态未核实），云端 run 显式暴露 `QUEUED`/`INPROGRESS`/`SUCCEEDED`/`FAILED` 与 `session_id`。支持 macOS/Linux/Windows；客户端开源 **AGPL-3.0**（`warpui` MIT），云端闭源。  
    一手来源（`2026-11-26`）：<https://docs.warp.dev/agents/oz-cli/mcp-servers> · <https://docs.warp.dev/features/warp-agent/mcp> · <https://docs.warp.dev/factories/infrastructure/connecting-mcp-servers> · <https://github.com/warpdotdev/warp>

24. **Factory Droid（Factory `droid` CLI） — `T1-a`**  
    支持 `stdio`、`http`（Streamable HTTP）与 `sse`，配置在 `~/.factory/mcp.json`（Win `%USERPROFILE%\.factory\mcp.json`）与 `.factory/mcp.json`（支持 `droid mcp add`）。同时具备双向流与 Hook 双通道：`droid exec` 原生支持 `--input-format stream-jsonrpc --output-format stream-jsonrpc` 双向 JSON-RPC 流与 `-o acp`；`~/.factory/hooks.json` / `.factory/hooks.json` 覆盖 9 类事件，支持通过 **`hookSpecificOutput.additionalContext`** 注入运行期文本（exit 2 阻断）。非交互续跑为 `droid exec -s <session-id> "<prompt>"`（支持 `--fork <id>`）。会话存于 `~/.factory/sessions/<encoded-project-path>/<uuid>.jsonl`，`stream-json`/`stream-jsonrpc` 可实时判态，独立 TUI 锁文件公开文档未核实。支持 macOS/Linux/Windows，闭源专有。  
    一手来源（`2026-11-26`）：<https://docs.factory.ai/platform-capabilities/mcp> · <https://docs.factory.ai/platform-capabilities/customize-the-harness/hooks> · <https://docs.factory.ai/cli/droid-exec>

25. **Augment Code（Augment IDE + `auggie` CLI） — `T1-b`**  
    支持 `stdio`、`http`（Streamable HTTP）与 `sse`（亦可 `auggie --mcp` 对外暴露为 Server），配置于 `~/.augment/settings.json`（Win `%USERPROFILE%\.augment\settings.json`）、`.augment/settings*.json` 与系统级 `/etc/augment/settings.json`（Win `%ProgramData%\Augment\settings.json`）。`settings.json` 内置生命周期 Hooks（`SessionStart`/`PromptSubmit`/`PreToolUse`/`PostToolUse`/`Stop`），核实支持 **`hookSpecificOutput.additionalContext`** 向模型注入运行期上下文；同时提供标准 `auggie --acp`（回合制，不含无中断 mid-turn steering）。非交互续跑为 `auggie -p --resume <sessionId> "<prompt>"`（或 `-c`、`--fork`）。默认用户目录为 `~/.augment/`（会话精确子目录结构与 TUI 锁文件公开文档未核实），可用 `auggie session list --json` / `--mode stream` / ACP 观测。支持 macOS/Linux/Windows（含 WSL），闭源专有。  
    一手来源（`2026-11-26`）：<https://docs.augmentcode.com/integrations-and-mcp> · <https://docs.augmentcode.com/hooks> · <https://docs.augmentcode.com/cli/reference/cli-flags> · <https://docs.augmentcode.com/acp-mode> · <https://docs.augmentcode.com/sessions>

26. **JetBrains Junie（Junie IDE + Junie CLI + ACP） — `T2`**  
    支持本地 `stdio` 与远程 HTTP/SSE（`Streamable HTTP` 与旧版 `SSE` 字段细则公开文档未完全逐项明确），配置在 `~/.junie/mcp/mcp.json` 与 `.junie/mcp/mcp.json`（项目级需 trust 确认）。核心外部协议为标准 **`junie --acp true`**（支持 `session/prompt`、`session/cancel` 及启动期附加 system prompt）；公开文档 `junie.jetbrains.com/docs` 仅核实 `config.json` 中的 `ModelResolve` 模型阶段路由规则，**未核实**类似 `PostToolUse` / `additionalContext` 的外部脚本运行期上下文注入字段，故统一归入 `T2`。非交互续跑为 `junie --session-id junie://sessions/<id> "<prompt>"` 与 `junie --resume`（首次无头需 `--auth` 与 `--trust-project`）。数据存 `~/.junie/sessions/`（支持导出 `transcript.md`），ACP `session/update` 与 `--log-prompt-usage` 可判态，TUI 锁文件公开文档未核实。支持 macOS/Linux/Windows，闭源专有。  
    一手来源（`2026-11-26`）：<https://junie.jetbrains.com/docs/mcp.html> · <https://junie.jetbrains.com/docs/junie-for-acp-clients.html> · <https://junie.jetbrains.com/docs/junie-cli.html> · <https://junie.jetbrains.com/docs/parallel-sessions-and-worktrees.html>

27. **Tencent CodeBuddy（CodeBuddy IDE / CodeBuddy Code CLI / WorkBuddy） — `T1-b`**  
    支持 `stdio`、`http`（别名 `streamable-http`）与 `sse`，配置在 `~/.codebuddy/mcp.json`（Win `%USERPROFILE%\.codebuddy\mcp.json`）与 `.mcp.json`（支持 `codebuddy mcp add` 与 `--mcp-config`）。v1.16.0+ 高度兼容 Claude Code Hooks（27+ 事件），配置于 `~/.codebuddy/settings.json` 与 `.codebuddy/settings*.json`，明确支持 **`hookSpecificOutput.additionalContext`** 追加上下文及 `updatedToolOutput`（注意 `-p` 模式下不触发 `UserPromptSubmit` 与 `SessionEnd`，仅运行至 `Stop`）；同时支持标准 `codebuddy --acp`（不含无中断 steering）。非交互续跑为 `codebuddy -r "<session-id>" -p "<prompt>"` 与 `codebuddy -c -p "<prompt>"`。数据存于 `~/.codebuddy/`（精确会话子目录与 TUI 锁文件公开文档未核实），可经 `-p` 进程或 `--acp` 判态。支持 macOS/Linux/Windows（Hooks 在 Windows 使用 Git Bash），闭源专有。  
    一手来源（`2026-11-26`）：<https://cloud.tencent.com/document/product/1749/117961> · <https://cloud.tencent.com/document/product/1749/117963> · <https://copilot.tencent.com> · <https://www.codebuddy.ai> · <https://www.npmjs.com/package/@tencent-ai/codebuddy-code>

28. **Alibaba Qoder（Qoder IDE / Qoder CLI） — `T1-b`**  
    支持 `stdio`、`sse` 与 `http`/`streamable-http`，可通过 `qoder mcp add`、`.mcp.json` 或 `--mcp-config` 管理并支持 `/mcp reload`（全局 `user` scope 独立落盘文件名公开文档未核实）。Hooks 配置于 `~/.qoder/settings.json` 与 `.qoder/settings.json`，支持 `command`/`http`/`prompt`/`agent` 四种处理器，exit 0 时可通过 **`hookSpecificOutput.additionalContext`** 或纯文本 `stdout` 将内容注入模型上下文，exit 2 阻断并回传 `stderr`；原生 ACP 支持公开文档未核实。非交互续跑为 `qoder -r <session-id> -p "<prompt>"`、`qoder -c -p "<prompt>"` 与 `--fork-session`，另提供 TS/Python/Java SDK。会话保存在 `~/.qoder/projects/<project>/<session-id>.jsonl`，无头 `--output-format stream-json` 可观测，TUI 锁文件公开文档未核实。支持 macOS/Linux/Windows（Win10 1809+），闭源专有。  
    一手来源（`2026-11-26`）：<https://docs.qoder.com/cli/mcp-reference> · <https://docs.qoder.com/cli/hooks-reference> · <https://docs.qoder.com/cli/hooks> · <https://docs.qoder.com/cli/sessions>

---

## 四、通用适配器架构：四类可复用驱动模板与 ACP 专题

将全部 28 家 Harness 收敛后，通用消息适配器**无需为 28 家各自硬编码一套独立驱动**，只需实现 **4 套可复用的驱动模板（Driver Templates）**，每家 Harness 仅以一份声明式 Profile（YAML/JSON）填入关键字段即可完成接入。

### 四类可复用驱动模板

| 驱动模板 | 适用分级 | 覆盖 Harness | 核心投递与状态闭环 | 关键工程注意 |
| :--- | :---: | :--- | :--- | :--- |
| **① 主动推入 / Channels / Daemon 驱动** | **`T1-a`** | Claude Code、Codex、DSH、OpenCode、Qwen Code、Kimi Code、Goose、Amp、OpenHands、Crush、Cline、Roo Code *(已归档)*、Factory Droid | 适配器直连长驻通道（HTTP/WS/gRPC/IPC/MCP Channel/JSONL `stdin`），收到外部消息立即异步推入；通过协议事件流或状态端点直接区分 `running`/`idle`/`ended`。 | 需细分三种传输适配器：`http_rpc`（OpenCode/OpenHands/Goose/Qwen）、`stdio_stream`（Claude/Amp/Kimi/Droid/Codex app-server）、`mcp_channel`（Claude/Crush）；进程离线时自动降级到模板 ③ `resume` 冷拉起。 |
| **② Hook 信箱注入 + Resume 混合驱动** | **`T1-b`** *(亦作 T1-a 轻量备选)* | Antigravity、Gemini CLI、Continue、Cursor、Trae IDE、Kiro、GitHub Copilot、Augment Code、CodeBuddy、Qoder | **双态协同**：外部消息统一写入本地原子信箱（按 `session_id` 索引）。<br>• **运行中**：`PostToolUse`/`AfterTool`/`PreInvocation` 钩子读取未读信箱并经 `additionalContext`/`injectSteps`/`stdout` 注入；回合欲结束时由 `Stop`/`agentStop`/`AfterAgent` 钩子拦截续跑。<br>• **空闲态**：若信箱投递超过静默阈值且无 Hook 消费，则按 Profile 触发 CLI `--resume` 补唤醒。 | 1. 必须处理防无限循环守卫（检查 `stop_hook_active` / `continuationActive`，避开 Copilot 8 次 / Trae 5 次上限）；<br>2. Hook 消费信箱须原子加锁防重复投递；<br>3. 无可靠状态 API 时，用 `SessionStart`/`PostToolUse`/`Stop` Hook 心跳自建本地状态表，替代不可靠的磁盘文件轮询。 |
| **③ 纯 CLI / API Resume 驱动** | **`T2`** | JetBrains Junie、Aider、Warp *(及 `trae-agent`)* | 适配器维护每会话待发队列与单飞互斥锁（single-flight lock）：等待当前进程/云端 run 结束（或 ACP 回合完成）后，合并积压消息，调用非交互续跑命令或云端 follow-up API 拉起下一轮。 | 1. 绝不可并发对同一 `session_id` 连发两个 `--resume` 进程（极易触发 SQLite 锁或 JSONL 写坏）；<br>2. 无头拉起必须显式配置非交互权限参数，防止卡死在审批弹窗。 |
| **④ 纯 MCP 轮询驱动** | **`T3`** | Windsurf、Zed *(原生 Agent Panel)* | 适配器仅将消息留在 MCP 服务端未读队列中，无法外部主动唤醒；通过各家常驻规则文件引导 Agent 在长任务节点或响应前主动调用 MCP 工具检查新消息。 | 需向调用方显式暴露「被动等待（passive）」能力标签，避免上游编排器误以为消息会立即触发响应或误判超时。 |

### 通用 Harness Profile 最小声明字段清单

每接入一家新 Harness，只需编写如下一份声明式 Profile（省略不适用块）：

```yaml
id: example-harness                  # 唯一标识
tier: T1-b                           # T1-a | T1-b | T2 | T3
driver: hook_mailbox_resume          # live_push | hook_mailbox_resume | cli_resume | mcp_poll

mcp:
  transports: [stdio, streamable_http]   # 支持的 MCP 传输协议
  config_paths: ["~/.example/mcp.json", "./.mcp.json"]

push:                                # 仅 T1-a 填写
  transport: http_sse                # http_sse | ws_jsonrpc | grpc | unix_ipc | stdio_jsonl | mcp_channel
  endpoint_or_cmd: "http://127.0.0.1:4096/session/{id}/prompt_async"
  status_endpoint: "http://127.0.0.1:4096/session/status"

hooks:                               # 仅 T1-b（及需心跳的 T1-a）填写
  config_path: "~/.example/hooks.json"
  mid_turn_event: PostToolUse        # PostToolUse | AfterTool | PreInvocation
  stop_event: Stop                   # Stop | agentStop | AfterAgent
  inject_contract: additionalContext # additionalContext | injectSteps | contextModification | stdout | followup_message
  stop_continue_contract: block_reason # block_reason | continue_reason | followup_message
  loop_guard_field: stop_hook_active # 防死循环输入标志名（若无则自建计数）

resume:                              # T1-a 兜底 / T1-b 空闲唤醒 / T2 主驱动
  cmd_template: ["example", "-p", "--resume", "{session_id}", "{prompt}"]
  auto_approve_flags: ["--yolo"]     # 无人值守非交互必备权限参数
  concurrency_lock: true             # 强制同 session_id 串行续跑

state:                               # 外部状态识别（working / idle / ended）
  strategy: hook_heartbeat           # api_status | stream_events | events_jsonl | hook_heartbeat | process_only
  transcript_glob: "~/.example/sessions/{session_id}.jsonl"

platform:
  os: [macos, linux, windows]        # 如 OpenHands 标明 windows_wsl_only: true
  archived: false                    # 如 Roo Code 标 true 阻止新接入
```

### ACP（Agent Client Protocol）协议专题：生态覆盖与能力边界

由 Zed 与 JetBrains 联合推动的 **ACP**（<https://agentclientprotocol.com>，基于 JSON-RPC 2.0，主传输为 `stdio`）在 2026 年已形成跨编辑器与 CLI 的事实互操作标准：

- **生态覆盖现状**：
  - **ACP Clients**：覆盖 Zed、JetBrains IDEs / Air、Neovim 及多款独立编排桥接器。
  - **ACP Agents / Registry**：已收录或原生提供 `acp` 模式的 Harness 包括 **Claude Code、Codex、Gemini CLI、OpenCode、Qwen Code、Kimi Code、Goose、OpenHands、DeepSeek Harness（`dsh-acp`）、Factory Droid、Augment Code（`auggie --acp`）、JetBrains Junie（`junie --acp true`）、Tencent CodeBuddy（`codebuddy --acp`）、Cline、Cursor agent** 等。
- **已成熟的标准能力**：
  - `session/new`：创建会话并由宿主统一透传 `cwd` 与 `mcpServers`；
  - `session/load`：受 `loadSession` 能力位控制，可按 `sessionId` 重载历史；
  - `session/prompt`、`session/update`、`session/request_permission`、`session/cancel`：形成标准化的**回合驱动、流式观测、权限回调与中断取消**闭环。
- **当前核心局限**：
  - `session/resume` 仍处于协议演进扩展中，各家支持程度不一；
  - **运行中无中断插话（mid-turn steering / `session/inject`）尚不属于 ACP 核心稳定规范**，仅以社区提案或各家私有扩展存在。若宿主强行在运行中插话，只能先 `session/cancel` 杀掉当前思考与工具链，再发新 `session/prompt`，代价比原生 `turn/steer` 或 `PostToolUse` 注入高得多。
- **给通用适配器的选型建议**：
  - **何时可直接用 ACP 当统一底座**：① 需要一套协议统一拉起多个外部 CLI、托管进程生命周期、接收 `session/update` 精准感知 `working`/`idle`/`ended`，并集中转发 `mcpServers` 配置时，ACP 是极佳的 **T2 统一会话控制面与状态观测底座**；
  - **何时必须叠加原生驱动**：若业务强依赖「运行中不打断工具链、即时纠偏或热投递群聊消息」，不能只靠标准 ACP——对 `T1-a` 应优先走各家原生推入接口（如 `turn/steer`、`prompt_async`、`--channels`、`stream-json`），对 `T1-b`（如 Augment、CodeBuddy）则可采用 **ACP 管会话启停与状态 + Hook 信箱做运行中热注入** 的混合架构，兼得标准观测与无中断插话。

---

## 资料库归档声明

- **来源**：28 家 Agent Harness 官方文档、官方 GitHub/npm 仓库与 ACP 官方协议规范（全部一线来源 URL 见正文各条目，统一核验日期 `2026-11-26`）
- **授权**：公开技术事实核验汇总与自研架构抽象，不转载受版权保护原文，可公开引用官方链接
- **能否公开**：能公开（不含任何本机路径、用户名、私有端点、凭据或内部定制细节）
