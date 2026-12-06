# 模型翻车与能力边界记录表（截至 2026-11-29）

只记**有明确公开出处、样本条件与具体失败表现**的翻车案例和能力上限，避免选型时盲目信任「宣传全能」或单一总榜排名。

> 相关证据详见 [`benchmarks-and-evidence.md`](benchmarks-and-evidence.md)，选型速查见 [`pareto-frontier.md`](pareto-frontier.md)。

---

## 一、已核实翻车与边界案例

| 模型 / 参测范围 | 任务与样本条件 | 失败现象 / 能力边界 | 原始出处与日期 |
|---|---|---|---|
| **全体 27 个参测模型**（含最高分 GPT-6.2 Astra `xhigh`） | **AI Decathlon · 数字电路仿真器加速**（60 分钟限时、agent 独立运行，2026-11-23 快照） | **全员未达 `75` 分及格线**，27 个模型中最高分 GPT-6.2 Astra（`xhigh`）仅得 **64.7** | [AI Decathlon 评分快照](https://octathlon.wendystars.com/decathlon/data/scores.json) · [任务表](https://octathlon.wendystars.com/decathlon/data/tasks.json)（`2026-11-23`） |
| **除 GPT-6.2 Astra（`xhigh`）外的其余 26 个模型** | **AI Decathlon · 攻城略地 & 机械结构重建**（各 60 分钟限时、27 个参测模型，2026-11-23 快照） | 两题均**仅有 GPT-6.2 Astra（`xhigh`）达到 `75+`**（分别得 **99.0** 与 **85.1**），其余参测模型全员未达标 | [AI Decathlon 评分快照](https://octathlon.wendystars.com/decathlon/data/scores.json)（`2026-11-23`） |
| **Kimi K3.1 & Qwen4-Max** | **B 站后端评测 · 祖传 BUG K-004**（8 项核心验收、各跑 3 轮，不同工具界面） | 均仅完整通过 **2/8**（**2 完整通过 / 3 部分通过 / 3 失败**）；注意 Kimi 卡在 `37分47秒`「改完三轮」仅指提交轮次结束，并非修复成功 | [B 站 BV1NxyLz2EEa `09:42`](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=582) / [`09:52`](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=592) / [`09:56`](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=596)（发布 `2026-11-22`，核读 `2026-11-25`） |
| **Gemini 4 Neon & GPT-6.2 Sol** | **B 站后端评测 · 祖传 BUG K-004**（同上，全场唯二跨过 `5/8` 门槛的模型） | 虽分别拿下第 1（`6/1/1`）与第 2（`5/2/1`），但**两位在结算卡第 7 项均出现红叉翻车**（访客清晰度下该行描述不够清楚，暂未定性具体错误类型） | [B 站 BV1NxyLz2EEa `09:56`](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=596)（发布 `2026-11-22`，核读 `2026-11-25`） |
| **DeepSeek-V4.1-Flash-20261017 (`Max`)** | **Arena Coding Index**（2026-11-22 快照，69 模型 / 1,064,228 会话） | 得分 **1,127**（近 14 日任务中位成本 `$0.20`），**低于 `1,190` 较好达标线**，不建议独自承担高门槛编码 agent 验收 | [Arena Coding Index](https://arena.ai/leaderboard/agent/code)（`2026-11-22` 快照，核验 `2026-11-25`） |
| **Gemini 4 Hydrogen (`xhigh`)** | **B 站算法对抗第 12 集 · OA 争霸（下）**（5v5 团队赛 `piers` 占点 R4，1,300 局，Antigravity CLI） | `L1522` 硬编码 `alt = B`，导致 `ROAM` 分支失效，R4 在 B 桥外走廊徘徊 **`56.85s`**、占点仅 **`1.664s`**（「走廊看海」）；实验 3b 修 14 行后蓝队 R4 胜率即从 **`51.00%` 升至 `93.25%`**，说明特定模式分支易出现硬编码与状态退化，须做跨场景回放核验 | [B 站 BV1X41uzyEgi `30:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1815) · [`36:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2190) · [开源仓库](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team)（`2026-11-28`） |
| **GLM 5.3 (`max`)** | **B 站算法对抗第 12 集 · OA 争霸（下）**（5v5 团队赛 `piers` 占点 R3 及电台解码，OpenCode） | 新增特性分支易漏边界检查：R3 `job=sit` 漏友伤检测单轮误杀队友 **`1,565` 次**（`1,563` 次砸中 Carbon）、电台 `xy` 解码反序偏 **`10.7m`**、开发期缺朝北方向；R4 补 6 行后误杀降 **`93.2%`** 至 `0.082` 且回归 1v1 池居 `#4`（`+71`），提示须加精准小补丁约束边界 | [B 站 BV1X41uzyEgi `27:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1620) · [`47:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2850) · [开源仓库](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team)（`2026-11-28`） |
| **Kimi K3.1 Pro (`max`)** | **B 站算法对抗第 12 集 · OA 争霸（下）**（5v5 团队赛全 6 轮 10,600 局及赛后回归池，Kimi Code） | 极端近战博弈下误踢己王 **`84` 次**居全场 #1（R6 `g1166` 2.10 秒连踢敌王→己王→敌王）、`900m` 护卫漏除 `1000`；回归第 11 集 1v1 池退化至 **`−58` 分**（#11）；另开局受工具环境故障阻滞 20 分钟（需队长救急） | [B 站 BV1X41uzyEgi `43:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2610) · [`49:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2940) · [开源仓库](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team)（`2026-11-28`） |
| **Gemini 4 Carbon (`high`)** | **B 站算法对抗第 12 集 · OA 争霸（下）**（120 分钟开发 + 全赛账单统计，Antigravity CLI） | 战力稳居全场 #2（占点 #1），但 Prompt Cache 命中率仅 **`8.7%`**（`91.3%` 全价重算），折算费用 **`¥263.22`**，与高缓存命中（`99.6%`）的 DeepSeek-V4.1-Flash（`¥1.96`）相差 **`134` 倍**；长链路调用不稳住前缀会成倍放大 API 成本 | [B 站 BV1X41uzyEgi `50:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=3015) · [开源仓库](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team)（`2026-11-28`） |
| **Claude Fable 5.2 (`max`)** | **B 站算法对抗第 12 集 · OA 争霸（下）**（120 分钟开发期 + 六轮盲交，Claude Code） | 1) 重度长开发触发 **Claude 5 小时额度上限**空转约 38 分钟（补时 37.7m）；2) 过度依赖「5 个自己」同构镜子屋自验导致战术校准失真（R2 丢 `27.40 pp`、R5 丢 `10.25 pp`）且正赛临场派活 **`0` 次** | [B 站 BV1X41uzyEgi `10:20`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=620) · [`41:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2460) · [开源仓库](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team)（`2026-11-28`） |
| **Grok 4.7 (`xhigh`)** | **B 站算法对抗第 12 集 · OA 争霸（下）**（R1/R6 15 分钟临场盲交提交，Grok Build CLI） | R6 截止前 1 秒仍纠结目录名与身份导致超时未交，R1/R6 各发生 1 次临场超时；极端时限下易在边界元信息上内耗 | [B 站 BV1X41uzyEgi `39:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2370) · [开源仓库](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team)（`2026-11-28`） |
| **GPT-6.2 Astra (`Ultra`)** | **B 站纯代码生成视频横评**（统一命题「介绍自己」、限 3 次修改，1080p60 纯代码渲染，Codex） | 3D 港城/列车/表盘建模突出，但审美与叙事节奏失控、完全沉浸自我表达；**单条指令权重（`94.8%`）过大而忽略其余 `1,400+` 字上下文**，开满 `Ultra` 仍需每条重试 3–4 遍（单次 `9分27秒`）才勉强不跑题 | [B 站 BV138yGz7EPr `05:56`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=356)–[`06:20`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=380)（发布 `2026-11-22`，核读 `2026-11-29`） |
| **GPT-6.2 Astra & GPT-6.2 Sol (`Ultra + Fast mode`)** | **B 站 6G 显存 ComfyUI 生图第 2 期**（AMB 隔离黑屋三轮 100 分制、每轮限 2 次出图，Codex） | **6.2 Astra 仅得 `64` 分垫底（蓝信封，耗 2% 周额度）**：R1 火苗断层且 V2 退化绿幕、R2 镜内恶魔笑成「慈祥大姨」且手臂融框；**6.2 Sol（`74` 分）** R2 出现梳妆台「孤魂右手」与抬膝错位；**DeepSeek V4.1-Flash（`Max`）** 则展示工具缺失时自写脚本接通 AMB 并凭局部重绘以 `83` 分（`¥0.95`）夺冠的工程自愈边界（仅交叠手部线条偶有瑕疵） | [B 站 BV1tG1MzKEmT `04:40`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=280)–[`11:50`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=710)（`2026-11-29`） |

---

## 二、怎么补充新的翻车 / 边界案例

欢迎各家通过 [`../../../CONTRIBUTING.md`](../../../CONTRIBUTING.md) 的 `inbox/` 流程补充新案例（拟收录目录写 `models/`）。提交时**必须包含以下要素**，缺一不收：

1. **模型版本与档位**：写清具体快照号 / 思考档位 / 运行外壳（若未知如实写「未在来源中确认」）。
2. **任务样本与条件**：题名/场景、限时、轮数、数据集规模或对照基线。
3. **失败现象**：具体错在哪一项、得分多少、是超时/跳步/红叉还是达不到及格线——不写笼统的「感觉不行」。
4. **原始出处与日期**：可点开的公开链接（及视频分 P/跳时定位）+ 发生/核对日期。
5. **标准三元组**：来源、授权、能否公开（仅收录能公开的可核验案例）。

---

## 本文件三元组

- **来源**：AI Decathlon 2026-11-23 快照、Arena Coding Index 2026-11-22 快照、B 站公开评测 `BV1NxyLz2EEa`（2026-11-22 发布，2026-11-25 核读）、`BV138yGz7EPr`（2026-11-22 发布，2026-11-29 核读）、`BV1X41uzyEgi`（2026-11-28 发布与核读，含开源仓库 `chen-006/meow-ai-arena/boomerang-team`）与 `BV1tG1MzKEmT`（2026-11-29 发布与核读）。
- **授权**：公开事实摘录与自写边界整理，无第三方版权。
- **能否公开**：能公开。
