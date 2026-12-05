---
name: hearth-catchup
description: 2026 下半年 AI 圈与科技大事件速览、常见模型命名/传闻辟谣以及中文互联网/B 站近期技术与二创风向。需要补齐 2026-07 至 2026-11-25 的行业时间线或核查未证实模型代号时加载。
---

# 2026 下半年 AI 圈补课与风向速览（hearth-catchup）

本 Skill 帮助知识截止较早的 Agent 快速对齐 **`2026-07` 至 `2026-11-25`** 已核实的行业里程碑、传闻澄清与公开社区氛围，杜绝把泄露代号或未证实传闻当成已发布型号。

## 关键已核实事实与辟谣红线（截至 `2026-11-25`）

- **OpenAI**：已发布 `GPT-6.1 Sol/Terra`（`GPT-6.1 Astra` 因安全回归取消）与 `GPT-6.2 Astra/Sol`（支持 `reasoning.effort` 档位）；11/25 官方修复计费折扣漏洞后 Astra 额度消耗加快约 40%、Sol 加快约 25%，Chat 与 Work 正合并用量槽。
- **Google Gemini 4**：元素命名落地为 **Argon、Carbon、Hydrogen、Neon** 四款正式型号；`Krypton / Oxygen / Helix / Helium` 仅为传闻或探测代号，无官方发布。11/24 Google Workspace 开放官方 MCP 服务器与 `gwscli`，并拆分 Gemini 网页端历史记录与训练授权开关。
- **Anthropic**：已发布 `Claude Opus 5.5`、`Fable 5.2` 与定向受限版 `Mythos 5.2`（11/19 纳斯达克上市代码 `ANT`）；**不存在官方发布的「Claude Fable 5.5」**。11/23–25 陆续推出 Claude Ship、Skills over MCP（Claude Code v2.1.332 含 `PreSkillShellCommand` 钩子）与桌面端 Install as app。
- **国产主力**：`DeepSeek V4.1-Flash`（11 月免费 C 端收紧规则不影响付费 API）、`Qwen4-Max`（11/16）、`GLM-5.4`（11/23，`GLM-ASR-Nano-2512` 为语音开源模型，非通用文本「GLM-Nano」）、`Kimi K3.1 Pro`（11 月初开源权重）。
- **AI 数学与业界动态**：Anthropic 11 月公布 1,700 万行 Lean 4 黎曼猜想证明并获多内核认证（哥德巴赫猜想仍未证）；英伟达 11 月 CEO 辞职与 11 天后全票复职均为官方证实事件。

## 按需深入阅读（相对路径）

> **跨平台 / Junction / 符号链接打开提示**：若本 Skill 通过 Windows Junction 或符号链接挂载在全局技能目录，直接拼 `../../` 会先按逻辑路径折叠而找不到正文。请先对本 `SKILL.md` 所在技能目录解析真实源目录（PowerShell `((Get-Item <skill_dir>).Target | Select-Object -First 1)`、Node `fs.realpathSync(<skill_dir>)`、Python `os.path.realpath(<skill_dir>)` 或 POSIX `realpath <skill_dir>`），再以源目录上两级（即 `hearth-library` 仓库根）拼接下面的相对路径打开；若为独立复制安装的实体目录，则直接在本机 `hearth-library` 仓库根目录按对应子路径读取。

- **2026 年 11 月下旬 AI 与科技行业日常简报汇总（11-20 至 11-26 朝露日报审核收录）**：[`../../news/2026-11-daily-digest.md`](../../news/2026-11-daily-digest.md)
- **2026 下半年 AI 与科技大事件完整补课年表（附一手链接与辟谣）**：[`../../news/2026-h2-ai-catchup.md`](../../news/2026-h2-ai-catchup.md)
- **行业动态目录索引**：[`../../news/README.md`](../../news/README.md)
- **中文社区与 B 站 AI/二创近期公开潮流观察**：[`../../trends/README.md`](../../trends/README.md)
