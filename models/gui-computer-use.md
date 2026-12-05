# GUI 与 Computer-Use 模型选型与实测对比（截至 2026-11-29）

> **定位与核验口径**：面向「测试虚拟机内机械式看屏、坐标点击、输入与截图（复杂判断与排错仍交由强模型）」场景。所有分数与链接均于 **`2026-11-29`** 核自各厂官方模型卡/文档、BenchLM 榜单及 B 站公开稿件；**无公开统一口径的数据如实标「暂缺」**，不跨协议混比。

---

## 一、实战结论（一句话选型）

1. **首选执行手：`Gemini 4 Hydrogen`（`low`/`medium` 思考档）**，接在 **测试 VM 内轻量化 CUA 驱动（直调 Gemini API `computer_use`）或 Antigravity 外部调度** 中运行——官方与 B 站实测均证实其速度显著快于同档对手、成本低（至 `2026-12-31` 促销 `$0.75/$3.75`），且无繁琐门禁锁死。
2. **备选与高精度兜底**：追求 OpenAI 生态极速选 **`GPT-6.1 Terra`**（`$1/$5`，官方标称任务速度比 GPT-6 Astra / 6.1 Sol 快 `>3×`）或 **`GPT-6.2 Sol`**（`$2/$10`，原生 `computer` 工具）；仅在复杂跨软件兜底且接受人工点授权时再考虑 **`Claude Sonnet 5.5`**。
3. **明确避坑**：**`DeepSeek V4 Pro`** 官方 API **不支持图像输入**，不可用于看屏点 GUI；**`V4.1-Flash`** 缺原生 `computer_use` 协议且实测识图偏弱、耗时偏长；**Claude 家族受桌面/CLI 门禁限制，不适合在 VM 中无人值守点各类客户端弹窗**。

---

## 二、四家模型能力、速度与门禁对照

| 家族 / 型号（定位） | OSWorld 2.1 108 题（全量） | OSWorld 2.1 82 题（离线子集） | 单步耗时（秒/步） | 速度与协议关键特征 |
|---|---|---|---|---|
| **Claude Fable 5.2 / Opus 5.5 / Sonnet 5.5** | **81.8%**（Opus 5.5 #1）<br>**80.1%**（Sonnet 5.5） | **89.3%**（Fable 5.2）<br>**87.2%**（Opus 5.5）<br>**83.9%**（Sonnet 5.5） | **暂缺**（官方提示人机交互偏慢） | 三者均比各自前代快 `30%+`；原生 `computer_toolset_20260801` 支持 `zoom` 与批量动作，但价格高（Sonnet 5.5 `$2/$10`）且延迟偏高。 |
| **OpenAI GPT-6.2 Sol / Astra / 6.1 Terra** | **75.8%**（前代 GPT-6 Astra）<br>6.2 / Terra **暂缺** | **80.9% / 79.5%**（GPT-6 Astra）<br>**74.2%**（GPT-6.1 Terra）<br>6.2 Sol/Astra **暂缺** | **暂缺** | 官方公告 `6.1 Terra` 完成任务比 Astra / 6.1 Sol **快 `3×+`**（`$1/$5`）；`6.2 Sol/Astra` 原生支持 Responses `computer` 工具（Pro 订阅含 `Ultrafast`）。 |
| **Gemini 4 Hydrogen / Neon / Carbon / Argon** | **暂缺** | **81.5%**（Carbon）<br>**77.6%**（Hydrogen）<br>**74.7%**（Argon）<br>Neon **暂缺** | **暂缺** | 官方 `computer-use` 文档主推 `gemini-4-hydrogen`（配 `low`/`medium` 档）；公告较 Carbon 快 `19%`、省 `24%` 额度；B 站同题比 V4.1-Flash 快约 `2.4×`。 |
| **DeepSeek V4.1-Flash / V4 Pro** | **暂缺** | **暂缺** | **暂缺** | `V4 Pro`（`0813`）官方明确 **不支持 Vision**；`V4.1-Flash`（`1017`）支持图像但无专用 `computer_use` 协议，B 站实测多靠脚本且耗时较长。 |

---

## 三、2025–2026 公开榜单与 B 站实测证据

- **OSWorld-Verified（BenchLM `2026-11-27` 核验）**：`Qwen3.8 Max` `86.1%`、`Claude Fable 5 / Mythos 5` `85%`、`Claude Opus 4.8` `83.4%`、`Gemini 3.6 Flash` `83%`、`Claude Sonnet 5` `81.2%`、`GPT-5.5` `78.7%`；2026 秋季新代际均转向 OSWorld 2.1，本榜**暂缺**。
- **ScreenSpot-Pro（1,581 高分屏元素定位，BenchLM `2026-11-27` 核验）**：`GPT-6 Astra` `92.7%` 领跑、`Claude Opus 4.8` `87.9%`、`GPT-5.4` `85.4%`、`Qwen3.8 Max` `84.5%`、`Gemini 3.1 Pro` `84.4%`、`Gemini 3 Pro` `72.7%`；`5.5 / 6.2 / Gemini 4 / DeepSeek V4.1` **暂缺**。
- **WebVoyager（BenchLM `2026-11-27` 核验）**：仅收 `Fara1.5-27B`（`89.3%`）与 `Fara1.5-4B`（`80.8%`），四家现役主力均**暂缺**（Google 改用 `Online-Mind2Web` / OSWorld 评测）。
- **B 站 2026 公开实测（`2026-11-29` 核读公开页）**：
  - [`BV1KSsL6HE72`](https://www.bilibili.com/video/BV1KSsL6HE72)（`2026-11-14`，`返指五嶽和三江`）：Codex Desktop + Computer Use MCP 驱动 **`Gemini 4 Hydrogen`** 连续操作 Photoshop 2026 绘制 3000×2000 分层 PSD，耗时 **34 分 04 秒**、消耗 Google AI Pro `50%` 5 小时额度。
  - [`BV12WsG6rEEM`](https://www.bilibili.com/video/BV12WsG6rEEM)（`2026-11-14`，同 UP 主同题）：Codex Desktop + Computer Use MCP 驱动 **`DeepSeek V4.1-Flash`** 耗时 **1 小时 22 分 25 秒**（等价 API 费 `¥4.3604`），主要依赖 ExtendScript 脚本辅助，评论区实测反馈识图偏弱。
  - [`BV1br1pzkE3c`](https://www.bilibili.com/video/BV1br1pzkE3c)（`2026-11-26`，`AI前沿君`）：Codex + Computer Use 操作 CapCut 实测，拖控件不稳时会自动回退直接改工程 JSON。
  - [`BV1941uzyEL1`](https://www.bilibili.com/video/BV1941uzyEL1)（`2026-11-28`）与 [`BV14uyazaEgP`](https://www.bilibili.com/video/BV14uyazaEgP)（`2026-11-21`）：分别涉及 Antigravity `agy` 远控/Browser Use 与 Google `2026-11-19` 官方 Gemini for macOS 后台隔离窗口 Computer Use（美区先行，不抢占物理键鼠）。

---

## 四、Harness 落地方案与 Claude 门禁边界

1. **推荐运行方式**：在 **测试 VM 内运行轻量化 CUA 驱动（直调 Gemini API `computer_use` 配 `gemini-4-hydrogen` 或 OpenAI Responses API `computer` 配 `gpt-6.1-terra`/`gpt-6.2-sol`）**；若操作网页界面，直接走 **Antigravity 内置 `browser` 子代理（`flash` 档）**，无需折腾桌面坐标。强模型仅在宿主侧做任务拆解与验收，VM 内键鼠截图全程由轻量模型闭环。
2. **Claude 门禁不点自家弹窗等实操边界（必看）**：
   - **CLI 仅限 macOS 且禁无头**：`Claude Code` 内置 `computer-use` MCP 仅支持 macOS（Windows 须用 Claude Desktop），且不支持 `-p` 非交互模式。
   - **门禁与不点自家/子窗口弹窗**：按 Anthropic 官方文档与变更日志，Claude 将终端窗口**强制排除在截图之外**，全局 `Esc` 由安全层拦截；应用权限硬性分为浏览器 **View Only**、终端/IDE **Click Only** 与其余应用 **Full Control**；首次触碰任何应用（含 Finder/桌面/Dock）均弹人工审批，且对跨进程弹窗（Open/Save、系统授权卡）及 **Claude 自身审批弹窗拒绝自动点击**。
   - **单会话互斥锁**：同机同时仅一个 Claude 会话可持有 `computer-use` 锁，须会话退出才释放，不适合多任务并发点按 VM。

---

## 附录：一手出处索引（核验日 `2026-11-29`）

- Anthropic 官方公告与文档：[Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5)（`2026-09-22`） · [Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5)（`2026-09-28`） · [Claude Fable 5.2 / Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)（`2026-11-09`） · [API Computer Use Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) · [Claude Code Computer Use](https://code.claude.com/docs/en/computer-use)
- OpenAI 官方公告与文档：[GPT-6.1 Terra](https://openai.com/index/introducing-gpt-6-1-terra/)（`2026-10-26`） · [GPT-6.2 Astra & Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol/)（`2026-11-17`） · [Responses Computer Use 指南](https://developers.openai.com/api/docs/guides/tools-computer-use.md) · [模型参数页 `gpt-6.2-sol` / `gpt-6.1-terra`](https://developers.openai.com/api/docs/models/gpt-6.1-terra.md)
- Google 官方模型卡与文档：[Gemini 4 Hydrogen 模型卡](https://deepmind.google/models/model-cards/gemini-4-hydrogen/) · [Carbon 模型卡](https://deepmind.google/models/model-cards/gemini-4-carbon/) · [Argon 模型卡](https://deepmind.google/models/model-cards/gemini-4-argon/) · [Gemini API Computer Use 文档](https://ai.google.dev/gemini-api/docs/computer-use)
- DeepSeek 官方文档：[DeepSeek V4.1-Flash 公告](https://www.deepseek.com/en/news/deepseek-v4-1-flash/)（`2026-09-10`） · [API 定价与 Vision 支持表](https://api-docs.deepseek.com/quick_start/pricing)
- 第三方聚合与 B 站实测：[BenchLM OSWorld 2.1](https://benchlm.ai/benchmarks/osworld-2-1) / [OSWorld-Verified](https://benchlm.ai/benchmarks/osworld-verified) / [ScreenSpot-Pro](https://benchlm.ai/benchmarks/screenspot-pro) / [WebVoyager](https://benchlm.ai/benchmarks/webvoyager)（均核验至 `2026-11-27`） · [`BV1KSsL6HE72`](https://www.bilibili.com/video/BV1KSsL6HE72) · [`BV12WsG6rEEM`](https://www.bilibili.com/video/BV12WsG6rEEM) · [`BV1br1pzkE3c`](https://www.bilibili.com/video/BV1br1pzkE3c) · [`BV1941uzyEL1`](https://www.bilibili.com/video/BV1941uzyEL1) · [`BV14uyazaEgP`](https://www.bilibili.com/video/BV14uyazaEgP)

## 本文件三元组

- **来源**：Anthropic / OpenAI / Google DeepMind / DeepSeek 官方模型卡、发布公告与 API/CLI 文档，BenchLM 公开榜单（`2026-11-27`），以及 B 站 2026 年 11 月公开实测视频元信息（均于 `2026-11-29` 核验）。
- **授权**：公开事实数据、分值摘录与原创实操对比；可公开引用。
- **能否公开**：能公开（100% 公开可核验信息，不含任何隐私或内部配置细节）。
