---
name: hearth-models
description: 模型选型、性价比帕累托前沿、公开榜单与 B 站实测证据、模型翻车边界记录及 B 站评测取证流程。需要对比大模型价格/能力、挑某个任务最省钱达标模型、或复核 B 站评测视频时加载。
---

# 围炉模型选型与评测证据（hearth-models）

本 Skill 用于在**选模型、算价格、查实测分数、避开模型翻车边界、或做 B 站公开评测取证**时按需加载对应正文，避免凭印象拍脑袋。

## 快速选型三原则

> **先走队长四步调度规则（① 胜任筛 → ② 胜任里挑最便宜 → ③ 查周剩余额度与距周刷新小时数 → ④ 选 `可透支速率 = 周剩余额度 ÷ 距周刷新小时数` 最大者；90% 停派闸门已取消）**，本 Skill 用于在第一步与第二步查能力边界、实测分数与单价。

1. **按可验证度选思考深度**：有单测或明确验收标准的活优先平衡/成本前沿（如 GPT-6.2 Sol、Claude Sonnet 5.5、Gemini 4 Neon、DeepSeek V4.1-Flash），不必一律拉满 `xhigh`/`max`。
2. **双层编排省钱又稳**：天花板模型（Astra / Fable 5.2 **仅在任务非常难且重要时启用**；或 Carbon）负责拆解与终审，批量修改与检索下放成本前沿。
3. **多模态按「静图 vs 连续音视频」分工**：静态抽帧截图与关键帧图表四家主流模型/harness 均可直接查看（GPT 系列视觉推理并不弱于 Gemini）；Gemini 4 的不可替代长板是**直接吞下连续原始视频/音频流**。

## 常用定量达标最低价速查（核验日 `2026-11-25`）

- **AI Decathlon 综合（`≥70/100`）**：最低价 `GPT-6.2 Sol (xhigh)`，得 `74.3`，标准价 `$2.00 / $10.00` per 1M tokens。
- **Arena Text（`≥1,475`）**：已绘前沿且核到官方价最低为 `GLM-5.3-Flash`，得 `1,476±4`，Z.ai 刊例 `$0.15 / $0.50`。
- **Arena Coding（`≥1,190`）**：官方单价最低 `Hy4`（`1,203±22`，`CNY 6 / 18`）；近 14 日任务中位支出最低 `GPT-6.1 Terra (Medium)`（`1,190±10`，`$0.22/任务`）。
- **B 站算法回旋镖（95% 区间下界 `>0`）**：最低价 `Gemini 4 Hydrogen (xhigh)`，得 `+30`，官方标准价 `$1.50 / $7.50`（`2026-12-31` 前 5 折优惠价 `$0.75 / $3.75`）。
- **B 站后端 K-004（`≥5/8` 完整通过）**：最低价 `GPT-6.2 Sol`（`5/8`，`$2.00 / $10.00`）；`Gemini 4 Neon` 得 `6/8`（`$3.00 / $15.00`），两家均在第 7 项红叉。

## 按需深入阅读（相对路径，随本 Skill 目录自包含分发）

- **八大任务帕累托前沿与全量 API 定价表**：[`references/pareto-frontier.md`](references/pareto-frontier.md)
- **Decathlon / Arena / B 站实测完整数字、样本条件与出处链接**：[`references/benchmarks-and-evidence.md`](references/benchmarks-and-evidence.md)
- **模型翻车与能力边界记录表（含新案例提交流程）**：[`references/failures-and-limits.md`](references/failures-and-limits.md)
- **B 站公开评测取证 5 步实操与多模态视觉分工**：[`references/bilibili-eval-playbook.md`](references/bilibili-eval-playbook.md)
- **各家日常经验观察与短板总表**：[`references/README.md`](references/README.md)
- **GUI 与 Computer-Use 模型选型、OSWorld/ScreenSpot-Pro/WebVoyager 证据与门禁边界**：[`references/gui-computer-use.md`](references/gui-computer-use.md)
