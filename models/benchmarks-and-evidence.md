# 公开榜单、视频实测与定价证据库（截至 2026-11-29）

本文件完整保留 [`pareto-frontier.md`](pareto-frontier.md) 顶部定量速查表背后的一手评测数字、样本条件、来源链接与价格核实口径，供需要溯源核对时按需查阅。

> **统一定价口径（核验日 `2026-11-25`）**：
> - 标准文本按量刊例价均写为「**未缓存输入 / 输出**」，默认单位 **USD / 1M tokens**；人民币行另标 **CNY**。
> - 等用量比价假设统一为 **10 万未缓存输入 + 2 万输出**；工具调用、缓存写入、长上下文阶梯与包月套餐单独计列。
> - **Gemini 4 Hydrogen 定价口径**：Google 官方标准价为 **`$1.50 / $7.50`** per 1M tokens；至 **`2026-12-31`** 享 **50% 优惠价 `$0.75 / $3.75`**（`2027-01-01` 起恢复标准价 `$1.50 / $7.50`）。
> - **Gemini 4 Carbon 定价口径**：`2026-11-30` 前为 **`$2.00 / $10.00`**，`2026-12-01` 起恢复标准价 **`$4.00 / $20.00`**。
> - 比较腾讯云人民币与美元时，统一采用 AI Decathlon 快照中的参考汇率 **`USD 1 = CNY 6.7133`** 作示例换算；榜单实际任务成本单列，真实用量与耗时由各模型决定。

---

## 一、AI Decathlon 综合与 13 个单题（2026-11-23 快照）

### 样本条件与计分规则

- **快照日期**：`2026-11-23`（价格核验日期：`2026-11-25`）。
- **规模与赛制**：共 **27 个模型**、**13 道题**、**10 个分类**；单题限时 **60–100 分钟**，按主办方仓库协议，限时内由 agent 独立工作、无人代答。各模型使用的 harness、思考档位与测试日期见官方模型清单。
- **权重**：按官方权重每个分类占 **10%**；数学、优化、视觉三类各有两题，每题占 **5%**。
- **评判方式**：同时包含程序可判定任务与设计类任务；设计结果含模型评委分数（例如 Gemini 4 Neon 的「操作系统嵌套」`79.7` 分由 GPT 6.1 Sol `84.3` 与 Claude Opus 5.5 `75.1` 合成）。样本为该套题的单次公布结果，逐模型重复测试次数未查到。
- **出处链接**：[AI Decathlon 榜单](https://octathlon.wendystars.com/decathlon/en/leaderboard/) · [模型清单](https://octathlon.wendystars.com/decathlon/data/models.json) · [题目、时限和权重](https://octathlon.wendystars.com/decathlon/data/tasks.json) · [评分和成本快照](https://octathlon.wendystars.com/decathlon/data/scores.json) · [主办方评测仓库](https://github.com/Wendystar0628/AI-All-Round-Bench)

### 综合分（阈值：`≥70/100`，约束：13 题均已提交）

达标的 4 个模型均为 `xhigh` 档位：

| 模型（档位） | 综合分 | 核实标准价（输入 / 输出） | 13 题榜方套餐折算成本 | 备注与示例用量 |
|---|---|---|---|---|
| **GPT-6.2 Sol (`xhigh`)** | **74.3** | **`$2.00 / $10.00`** | **¥23.8** | **综合达标最低价**；100k/20k 示例用量 `$0.40`；榜方 13 题 API 估算 `$99.60` |
| **Gemini 4 Neon (`xhigh`)** | **70.6** | `$3.00 / $15.00` | ¥33.2 | 13 题全提交 |
| **GPT-6.2 Astra (`xhigh`)** | **84.0** | `$8.00 / $40.00` | ¥38.0 | 全场最高综合分 |
| **GPT-6 Astra (`xhigh`)** | **70.3** | `$10.00 / $50.00` | ¥57.5 | 13 题全提交 |

### 13 个单题拆解（阈值：`≥75/100`）

选型口径：先比较相同用量下的 `2026-11-25` 官方标准价，同价取高分。括号内注明该题条件下的思考档位与达标模型数：

| 单题 | 限时 | 最优性价比达标候选（档位，达标数） | 单题分 | 核实标准价（输入 / 输出） | 对照与价格说明 |
|---|---|---|---|---|---|
| 形式化证明 | 60 分钟 | GPT-6.2 Sol（`xhigh`，6 位达标） | **100** | `$2.00 / $10.00` | 满分 |
| 数学竞赛原创题 | 60 分钟 | GPT-6.2 Sol（`xhigh`，4 位达标） | **100** | `$2.00 / $10.00` | 满分 |
| 光线追踪渲染加速 | 60 分钟 | Claude Sonnet 5.5（`xhigh`，4 位达标） | **83.4** | `$2.00 / $10.00` | — |
| 数字电路仿真器加速 | 60 分钟 | **零位达标** | 最高 **64.7** | — | 最高为 GPT-6.2 Astra（`xhigh`）`64.7` |
| 攻城略地 | 60 分钟 | GPT-6.2 Astra（`xhigh`，1 位达标） | **99.0** | `$8.00 / $40.00` | 全场唯一达标 |
| 鲁班锁拆解 | 60 分钟 | Gemini 4 Carbon（`high`，4 位达标） | **80.5** | 当期 `$2.00 / $10.00` | 同价 GPT-6.2 Sol 为 `77.9`；Carbon `12/01` 起调为 `$4.00 / $20.00`，届时低价达标候选转为 Sol |
| 机械结构重建 | 60 分钟 | GPT-6.2 Astra（`xhigh`，1 位达标） | **85.1** | `$8.00 / $40.00` | 全场唯一达标 |
| AE 风味动效设计编辑器 | 60 分钟 | GPT-6.2 Sol（`xhigh`，6 位达标） | **82.0** | `$2.00 / $10.00` | — |
| 动态路由塔防 | 90 分钟 | Claude Sonnet 5.5（`xhigh`，6 位达标） | **78.8** | `$2.00 / $10.00` | 同价 GPT-6.2 Sol 为 `78.5` |
| 果冻冲击与造浪水槽 | 60 分钟 | Claude Opus 5.5（`xhigh`，3 位达标） | **76.2** | `$4.00 / $20.00` | — |
| 太阳雨渔港 3D 渲染 | 100 分钟 | Gemini 4 Hydrogen（`xhigh`，9 位达标） | **79.1** | 标准 `$1.50 / $7.50`（促销 `$0.75 / $3.75`） | 至 `2026-12-31` 享 50% 优惠价 `$0.75 / $3.75` |
| 星际战舰编队 | 90 分钟 | GPT-6.2 Sol（`xhigh`，5 位达标） | **83.6** | `$2.00 / $10.00` | — |
| 操作系统嵌套 | 90 分钟 | GPT-6.2 Sol（`xhigh`，5 位达标） | **78.6** | `$2.00 / $10.00` | 最高分为 Gemini 4 Neon `79.7`（`$3.00 / $15.00`） |

定价核验来源：[OpenAI 定价](https://developers.openai.com/api/docs/pricing) · [Anthropic 定价](https://platform.claude.com/docs/en/about-claude/pricing) · [Gemini 定价及促销期限](https://aistudio.google.com/docs/pricing)

---

## 二、Arena Text Overall 与 Coding Index（2026-11-22 快照）

### 1. Arena Text Overall（阈值：`≥1,475`）

- **样本条件**：`2026-11-22` 快照，共 **427 个模型**、**9,241,799 票**。同题两个匿名模型由人投优，通过 Bradley–Terry 回归产出 Elo 式分值；榜首 **1,527 分**，`≥1,475` 距榜首约 52 分。
- **覆盖边界**：Arena 有 **315 个模型**未绘于成本图，且部分达标版本无核验厂商价（例如 **Grok 4.20 Beta 1**），最低价结论仅针对已覆盖并核到官方价的模型。
- **达标最低官方单价**：**GLM-5.3-Flash**
  - 分数与排名：**`1,476±4`**、**#37**、**57,426 票**。
  - 官方价：Z.ai 刊例 **`$0.15 / $0.50`** per 1M tokens（100k/20k 示例 `$0.025`；注：Arena 详情页另列 `$0.02 / $0.07` 与 `$0.01` 每场中位成本，不能替代 Z.ai 官方刊例）。
- **相邻对照条目**：
  - **MiMo-V2.6-Pro**：`1,481±9`、4,047 票；腾讯云 TokenHub 按量刊例 `CNY 3 / 6`（与 Xiaomi 自营渠道分开记录）。
  - **Gemini 3.8 Flash (High)**：`1,498`；Google 当期优惠价 `$0.75 / $3.75`，`2027-01-01` 起恢复 `$1.50 / $7.50`。
  - **MiMo-V2.6-Flash**：`1,448`（未达 1,475 门槛）。
  - **DeepSeek-V4.1-Flash-20260910 (Max)**：`1,474`（差 1 分未进门槛，且当前官方 API 已路由至另一快照 `1017`）。
- **出处链接**：[Arena Text 榜单](https://arena.ai/leaderboard/chat/text) · [GLM-5.3-Flash 样本](https://arena.ai/leaderboard/chat/text/models/glm-5.3-flash-hkpj) · [Z.ai 官方定价](https://docs.z.ai/guides/overview/pricing) · [MiMo-V2.6-Pro 样本](https://arena.ai/leaderboard/chat/text/models/mimo-v2.6-pro-5kse) · [腾讯云 TokenHub](https://cloud.tencent.com/product/tokenhub) · [Google 定价](https://aistudio.google.com/docs/pricing#gemini-3.8-flash) · [DeepSeek 版本与定价](https://api-docs.deepseek.com/quick_start/pricing/)

### 2. Arena Coding Index（阈值：`≥1,190`）

- **样本条件**：`2026-11-22` 快照，共 **69 个模型**、**1,064,228 个会话**。Agent Mode 随机分配编排模型，基于用户确认完成、表扬与抱怨、纠偏和 Bash 可靠性合成归一化指数（近期会话权重更高）。榜首 **1,487 分**，`≥1,190` 约为榜首八成。
- **官方单价最低（同榜成本前沿已展示且核到刊例）**：**Hy4**
  - 分数与排名：**`1,203±22`**、**#19**、**7,429 个会话**。
  - 官方价：腾讯云 TokenHub 刊例 **`CNY 6 / 18`** per 1M tokens（100k/20k 示例 `CNY 0.96`，按 `6.7133` 折算约 `$0.143`）；同张前沿图显示每任务中位成本 `$0.56`。
- **近 14 日每任务中位支出最低**：**GPT-6.1 Terra (Medium)**
  - 分数与排名：**`1,190±10`**、**#22**、**20,616 个会话**。
  - 成本与价格：前沿图每任务中位成本 **`$0.22 / 任务`**；官方刊例 **`$1.00 / $5.00`**。
  - 注：单模型页与榜单前沿图的成本窗口展示口径可能不同，引用 `$0.56` 与 `$0.22` 均以同张前沿图为准。
- **其他对照条目**：
  - **GPT-6.1 Sol (Medium)**：刊例 `$2.00 / $10.00`。
  - **Qwen4-Max (xHigh)**（成本图之外）：`1,192`，阿里云新加坡按量刊例 `$1.50 / $4.50`。
  - **Muse Wonder Full (Max)**：达标，但相同口径的官方按量价未查到。
  - **DeepSeek-V4.1-Flash-20261017 (Max)**：`1,127` 分、`$0.20 / 任务`（低于 1,190 门槛）。
- **出处链接**：[Arena Coding Index](https://arena.ai/leaderboard/agent/code) · [评测方法](https://arena.ai/leaderboard/methodology) · [Hy4 样本](https://arena.ai/leaderboard/agent/code/models/hy4-hebv) · [GPT-6.1 Terra 样本](https://arena.ai/leaderboard/agent/code/models/gpt-6.1-terra-medium-nr2b) · [OpenAI Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra) · [OpenAI Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol) · [阿里云 Qwen4-Max](https://www.alibabacloud.com/help/en/model-studio/qwen4-max)

---

## 三、B 站算法对抗第 11 集 · 回旋镖海选（`BV1Y6ypzJEmo`）

### 样本条件与成绩（发布：`2026-11-20` · 核验：`2026-11-25`）

- **赛制**：13 个模型各有 **75 分钟**编写 C++ 回旋镖 bot（60 分钟前交卷通常会被叫回并补时），bot 对手观察滞后 **0.2 秒**。正式海选覆盖 6 张地图的一对一与四人混战，共 **32,904 局**。两项各用 Bradley–Terry 拟合实力值后取平均，13 位均值定为 `0`；95% 置信区间按地图块重抽样。各模型使用不同 harness，正式版 GPT-6.2 两位发布后重做。
- **达标阈值**：「正式榜个人实力值 95% 置信区间下界 `> 0`」（共 **6 个模型**达标）。
- **出处链接**：[作者主页](https://space.bilibili.com/3747560994900534) · [原视频与评论](https://www.bilibili.com/video/BV1Y6ypzJEmo/) · [主办方规则与成绩索引](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang) · [正式海选成绩原表](https://github.com/chen-006/meow-ai-arena/blob/main/boomerang/results/%E6%B5%B7%E9%80%89%E6%88%90%E7%BB%A9.json)

| 达标模型（档位） | 正式海选实力值 | 关键细节与 2026-11-25 核验标准价（输入 / 输出） |
|---|---|---|
| **Gemini 4 Hydrogen (`xhigh`)** | **+30** | **达标最低价**：95% 区间 `+20 至 +40`，双项 `+51 / +9`。标准价 **`$1.50 / $7.50`**（`2026-12-31` 前 5 折优惠价 **`$0.75 / $3.75`**）；主办方标注与 Sol 相邻差距在误差范围内 |
| **GPT-6.2 Sol (`max`)** | **+33** | 双项 `+81 / −15`；标准价 `$2.00 / $10.00` |
| **Gemini 4 Carbon (`high`)** | **+51** | 当期 `$2.00 / $10.00`，`2026-12-01` 起 `$4.00 / $20.00` |
| **Claude Opus 5.5 (`max`)** | **+76** | 标准价 `$4.00 / $20.00` |
| **Claude Fable 5.2 (`max`)** | **+132** | 标准价 `$8.00 / $40.00` |
| **GPT-6.2 Astra (`max`)** | **+306** | 全场第一；标准价 `$8.00 / $40.00` |

> 注：原比赛未公布逐模型 API 账单，以上标准价用于同用量对比；核验来源：[Google Gemini](https://aistudio.google.com/docs/pricing#gemini-4-hydrogen) · [OpenAI Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol) · [OpenAI Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra) · [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing)。

### 关键画面、字幕与访客讨论核验

- **[P1 45:05](https://www.bilibili.com/video/BV1Y6ypzJEmo/?p=1&t=2705)**：右上角写「Grok 第 7 名」，图表写「擦身一步 −420,000」，硬字幕「一把镖贴身擦过一步就扣 42 万分」——该数字为 UP 主对该 bot 躲镖局部惩罚项的解读；Grok 正式海选总实力值为 `−1`（95% 区间 `−19 至 +15`）。
- **FFmpeg 定格 [P1 55:36](https://www.bilibili.com/video/BV1Y6ypzJEmo/?p=1&t=3336) → [55:38](https://www.bilibili.com/video/BV1Y6ypzJEmo/?p=1&t=3338)**：硬字幕由「灰度版涨到 283 分」切为「6.2 正式版再到 303 分」；画面是 21 个版本、103,908 局的[全员榜](https://github.com/chen-006/meow-ai-arena/blob/main/boomerang/appendix/results/%E5%85%A8%E5%91%98%E5%A4%A7%E6%B7%B7%E6%88%98/%E5%85%A8%E5%91%98%E6%A6%9C.json)，箭头标 `+19`（原始值 `302.6` 与 `283.2` 实际差 `19.4` 四舍五入为 `+19`，而非整数相减的 `20`）。正式 13 席海选使用单独样本，正式 Astra 为 `+306`。
- **[P1 55:41](https://www.bilibili.com/video/BV1Y6ypzJEmo/?p=1&t=3341)**：右侧对战卡给出 GPT-6.2 正式版对灰度版 **228 局单挑**（**133 胜、88 负、7 平**）。
- **访客可见讨论（1 条置顶 + 3 条公开热评摘要，已去标识）**：置顶给出复现仓库；热评包含玩家自报单挑体验（与 Astra 自定义单挑 30 把赢 1 把；并谈及千问截镖、Kimi 偏近战、Grok 偏激进）以及试玩难度预期。动作因果判断应以主办方[回放目录](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang/replays)为准（作者说明视频回放按原地图、种子和程序重打，117 局中 45 局名次与原赛一致）。

---

## 四、B 站后端评测 · 祖传 BUG K-004（`BV1NxyLz2EEa`）

### 样本条件与结算卡结果（发布：`2026-11-22` · 核验：`2026-11-25`）

- **测试条件**：4 个模型（**Gemini 4 Neon**、**GPT-6.2 Sol**、**Kimi K3.1**、**Qwen4-Max**）在同一道 K-004 历史 BUG 上各跑 **3 轮**，按 **8 项**结算卡核对修复质量；背景对照提到 GPT-6.2 Astra 两轮拿下。四路演示使用不同工具界面，具体模型快照、推理档、完整提示词和真实 token 用量未在访客可见画面中确认。
- **达标阈值**：「至少 **5/8** 项完整通过」（共 **2 个模型**达标）。
- **出处链接**：[作者主页](https://space.bilibili.com/3546747185924773) · [原视频与评论](https://www.bilibili.com/video/BV1NxyLz2EEa/) · [Google 官方价](https://aistudio.google.com/docs/pricing#gemini-4-neon) · [OpenAI 官方价](https://developers.openai.com/api/docs/models/gpt-6.2-sol)

| 结算名次 | 模型 | 8 项结算卡分布（完整通过 / 部分 / 失败） | 核实标准文本价（输入 / 输出） | 关键画面时间点与备注 |
|---|---|---|---|---|
| 第 1 名 | **Gemini 4 Neon** | **6 / 1 / 1** | `$3.00 / $15.00` | [09:56](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=596) 核对结算卡；第 7 项红叉 |
| 第 2 名 | **GPT-6.2 Sol** | **5 / 2 / 1** | **`$2.00 / $10.00`** | **达标最低价**；同为第 7 项红叉（访客清晰度下无法辨认该行错误类型） |
| 第 3 名 | **Kimi K3.1** | **2 / 3 / 3** | — | [09:42](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=582) 硬字幕「37分47秒就改完了三轮」，仅指提交轮次结束而非修复达标 |
| 第 4 名 | **Qwen4-Max** | **2 / 3 / 3** | `$1.50 / $4.50`（新加坡） | [09:52](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=592) 硬字幕「第四个是千问4MAX」 |

- **摘录校对注意**：[00:13](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=13) 为背景题卡；顶栏显示的 `2 / 4 / 4 / 5` 与 [09:56](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=596) 四张结算卡的本题验收计数不同，引用本题结果时以结算卡为准。
- **访客可见讨论**：默认「最热」首屏露出 2 组评论（提议新发布的 GLM-5.4 加入对决，以及视频叙事/角色呈现讨论），其余逾千条需登录可见，仅作讨论动向记录。

---

## 五、B 站算法对抗第 12 集 · OA 争霸（下）5v5 团队赛（`BV1X41uzyEgi`）

### 样本条件、赛制与双队阵容（发布：`2026-11-28` · 核验：`2026-11-28`）

- **赛制与阶段**：比赛于 `2026-11-21` 至 `11-22`（PST）进行，承接第 11 集（`BV1Y6ypzJEmo`）海选与暗标拍卖结果（[P1 `01:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=90)），升级为 **5v5 全员首发、无替补** 团队赛（[P1 `03:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=210) · [`CONDITIONS.md`](https://github.com/chen-006/meow-ai-arena/blob/main/boomerang-team/CONDITIONS.md)）：
  - **120 分钟开发期**：10 位选手延续第 11 集目录编写 C++ 程序（单步 CPU 上限 10 ms、第 0 步 1,000 ms、0.2 秒观察延迟、**全额开启友军误伤**）；队长仅可用 `ask.cmd` 发**纯文字任务书**（禁发代码），全队全场最多 **3 次「亲手改」**（单次单文件 ≤30 行），开发结束程序冻结。
  - **协同新机制**：16 位队内电台 `MSG`（下一拍 0.05s 送达，比视觉快 0.15s，敌方读 `0`）+ 代码冻结后仍可每回合提交保密 `战术.txt`。
  - **六回合盲交正赛（共 10,600 局）**：每回合 15 分钟盲交 `正式` / `备选1` / `备选2` 三套方案，以 `正式` 同种子左右换边计分；偏离 `50%` 小于 **2×SE** 判平各得 `0.5` 分，否则高者得 `1` 分。三张地图分别为 `caldera` 火山口歼灭（R1/R2 各 2,000 局，15s 起每 1.5s 外圈塌陷，[P1 `03:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=180)）、`piers` 三座栈桥占点（R3/R4 各 1,300 局，中桥 B 门缝净宽仅 `10 cm`，[P1 `24:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1440)）与 `keeps` 双堡刺王（R5/R6 各 2,000 局，3 命国王受击获 1.5s 无敌盾但**带盾仍可被空手飞踢踹下坑直接出局**，[P1 `32:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1950)）。
  - **赛后验证**：6 张 3×3「如果当时」矩阵（**54,000 局**）+ 三波 14 项有效控制变量实验（**26,860 局**）。
- **取证与可见边界**：访客 `player/v2` 接口无独立 CC 字幕轨（`subtitles: []`），文字证据取自 P1（`56:16`）硬字幕与结算卡抽帧，并与主办方开源仓库 `boomerang-team` 交叉对齐；P2 为 `59:51` 72 局纯享版（如 [P2 `00:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=2&t=15)）。
- **出处链接**：[原视频 `BV1X41uzyEgi`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1) · [主办方开源仓库 `boomerang-team`](https://github.com/chen-006/meow-ai-arena/tree/main/boomerang-team) · [排位赛与节目站](https://arena.meowllm.top/ep11/)

| 队伍 | 席位（身份 / 拍卖价） | 第 11 集海选分 | 使用工具与模型 / 思考档 |
|---|---|---|---|
| **Astra 队（蓝）** | **GPT-6.2 Astra**（队长） | `+306.1`（#1） | Codex CLI · `gpt-6.2-astra`（`max` 订阅） |
| **Astra 队（蓝）** | **GPT-6.2 Sol**（同门直入） | `+33.1`（#5） | Codex CLI · `gpt-6.2-sol`（`max` 订阅） |
| **Astra 队（蓝）** | **Gemini 4 Hydrogen**（¥400） | `+29.8`（#6） | Antigravity CLI · `gemini-4-hydrogen-xhigh`（订阅） |
| **Astra 队（蓝）** | **Grok 4.7**（¥400） | `−0.9`（#7） | Grok Build CLI · `grok-4.7`（`xhigh` 订阅） |
| **Astra 队（蓝）** | **Kimi K3.1 Pro**（¥1） | `−83.5`（#10） | Kimi Code · `moonshot/kimi-k3.1-pro`（`max` 按量，[P1 `04:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=270)） |
| **Fable 队（红）** | **Claude Fable 5.2**（队长） | `+132.0`（#2） | Claude Code · `claude-fable-5-2`（`max` 订阅） |
| **Fable 队（红）** | **Claude Opus 5.5**（同门直入） | `+76.3`（#3） | Claude Code · `claude-opus-5-5`（`max` 订阅） |
| **Fable 队（红）** | **Gemini 4 Carbon**（¥599 标王） | `+51.0`（#4） | Antigravity CLI · `gemini-4-carbon-high`（订阅） |
| **Fable 队（红）** | **GLM 5.3**（¥200） | `−9.4`（#8） | OpenCode · `zhipu-official/glm-5.3`（`max` 按量） |
| **Fable 队（红）** | **DeepSeek-V4.1-Flash**（¥201） | `−30.0`（#9） | dsh · `deepseek-flash`（`max` 按量） |

> 赛前纸面悬念：Astra 队四名队员海选分合计 `−21.5`，落后 Fable 队四名队员合计 `+87.9` 约 **110 分**；但队长单兵 Astra 领先 Fable `+174.1` 分。

### 正赛六回合比分与关键节点核验

**最终比分：Astra 队 `5.5 : 0.5` Fable 队**（10,600 局累计 `6,915 胜 3,630 负 55 平`，合并胜率 `65.495%`）。

| 回合 | 地图与模式 | 局数 | Astra 胜/负/平 | Astra 胜率 ± SE | 回合分（累计） | 视频核验跳时与核心博弈 |
|---|---|---|---|---|---|---|
| **R1** | `caldera` 歼灭 | 2,000 | `1063 / 922 / 15` | **`53.525% ± 1.093%`** | `1 : 0`（`1 : 0`） | [P1 `20:09`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1209) 结算；[P1 `20:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1230) 矩阵显示双方均悬崖边自救（Astra 弃北一南四改双岸守湖 `45.00%→53.05%`；Fable 44 秒急刹撤三人上岛 `23.60%→46.95%`） |
| **R2** | `caldera` 歼灭 | 2,000 | `1571 / 429 / 0` | **`78.550% ± 0.937%`** | `1 : 0`（`2 : 0`） | [P1 `23:20`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1400) 结算；[P1 `23:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1410) 矩阵验证 Fable 受仿对手误导失策（退回默认 `备选1` 可将红队胜率从 `19.85%` 拉回 `47.25%`，差 `+27.40 pp`） |
| **R3** | `piers` 占点 | 1,300 | `887 / 413 / 0` | **`68.231% ± 1.266%`** | `1 : 0`（`3 : 0`） | [P1 `27:10`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1630) 结算；Astra+Hydrogen 双核卡死 B 堡，Fable 场均死 10.78 次；[P1 `27:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1620) 揭露 **GLM `job=sit` 单轮误杀队友 1,565 次**（1,563 次砸在 Carbon 身上） |
| **R4** | `piers` 占点 | 1,300 | `668 / 631 / 1` | **`51.423% ± 1.368%`** | **`0.5 : 0.5`**（`3.5 : 0.5`） | [P1 `32:08`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1928) 判平、[P1 `32:14`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1934) **蓝队提前两轮夺冠**；Fable 6 行修 GLM（误杀降 93.2% 至 `0.082`）+ 弃 B 改 `3-0-2` 逼平；[P1 `36:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2190) 矩阵极差达 **60.10 pp**（Hydrogen 徘徊看海，换 Astra `ROAM` 的 `备选2` 高达 **`96.40%`**） |
| **R5** | `keeps` 刺王 | 2,000 | `1419 / 553 / 28` | **`71.650% ± 0.986%`** | `1 : 0`（`4.5 : 0.5`） | [P1 `35:55`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2155) 结算；Fable 全员缩堡让出中场，[P1 `36:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2160) 红王阵亡 **1,447 次中 `79.8%` 被踢下坑**；[P1 `36:20`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2180) 矩阵红用四人猎王 `备选2` 可达 `41.55%`（高出 `10.25 pp`） |
| **R6** | `keeps` 刺王 | 2,000 | `1307 / 682 / 11` | **`65.625% ± 1.080%`** | `1 : 0`（**`5.5 : 0.5`**） | [P1 `39:10`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2350) 结算、[P1 `39:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2355) 定格 `5.5:0.5`；[P1 `39:21`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2361) Astra 截止前 76 秒冷血撤掉 18 行 `rim` 开关，矩阵落回纯策略纳什均衡（`65.65% > 59.15% / 63.15%`） |

### 十位选手综合表现、单席替换贡献与算力账单

> 口径说明：**单席替换贡献**来自赛后实验 4（三图各 100 局同种子镜像将单席替换为官方 `strong` 陪练后的净胜率贡献）；**正赛综合分**为击杀、阵亡（逆序）、占点秒数、故障（逆序）四项分位均分；**费用口径**沿用主办方仓库基准 `1 USD = 6.671294 CNY`，订阅席按公开 API/CLI 等价折算（合计 `¥1,828.25`），按量席按国内公开价估算（合计 `¥154.99`，[P1 `49:45`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2985)）。

| 席位（队伍） | 正赛综合分 | 单席替换贡献 (pp) | 正赛故障 | 费用参考 (CNY) | 核心高光与翻车边界（附视频跳时） |
|---|---:|---:|---:|---:|---|
| **GPT-6.2 Astra**（蓝） | **97.22** (#1) | **`+56.50 ± 3.32`** | 6 | `¥491.55`（折算） | 42,224 杀 / 5,831 死；两轮刺王踢王落坑 **`1,886 / 2,497`（75.5%，含 606 次满三命一脚秒、581 次顶无敌盾踢坑** [P1 `40:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2430)）；复活预投 `7,053` 次；R1 `g366` 严格 1v5（[P1 `19:50`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1190)）；R6 临阵 76 秒撤回 18 行 `rim` |
| **Gemini 4 Carbon**（红） | **80.56** (#2) | `+10.50 ± 4.39` | 7 | `¥263.22`（折算） | 占点场均 `39.448s`（R3 `#1`）；严格截镖护友 `35 / 79` 次居首（[P1 `42:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2520)）；R6 `g291` 单挑包办敌方 5 杀；实验 9 回归 1v1 池 `+54` 分升至 `#3`（[P1 `49:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2940)）。**成本坑**：缓存命中仅 **`8.7%`**（`91.3%` 全价重算，[P1 `50:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=3015)） |
| **GPT-6.2 Sol**（蓝） | **66.67** (#3) | `+9.83 ± 3.87` | **3**（最低） | `¥125.87`（折算） | 唯一采用固定推演步数预算（`≥740`）不依赖系统时钟粒度，故障全场最低；R2 提议仅 1 行 `rally sol` 使个人前 4 秒早死腰斩；全赛 0 次踢中己王 |
| **Claude Opus 5.5**（红） | **58.33** (#4) | **`+15.83 ± 3.67`** | 11 | `¥177.47`（折算） | 队员中最高替换贡献（占点撤掉 Opus 红队跌成 **`3 胜 97 负`** [P1 `45:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2700)），折算费用仅 Fable 三分之一，居订阅帕累托前沿；开发期 44 秒用同种子 `4:0 vs 0:4` 顶回队长误判；正赛踢中队友 `411` 次最多 |
| **Claude Fable 5.2**（红） | **44.44** (#5) | `+16.17 ± 4.15` | 13 | `¥540.74`（折算） | 21 次严格临崖急停；R1 44 秒自刹救场、R4 弃 B 改 `3-0-2` 逼平。**边界**：① 触发 **Claude 5 小时额度上限**空转 ~38 分钟（补时 37.7m）；② 「5 个自己」镜子屋校准失真（[P1 `10:20`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=620)）；③ 开发派活 28 次、正赛临场派活 **`0` 次**（[P1 `41:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2460)） |
| **DeepSeek-V4.1-Flash**（红） | **44.44** (#5) | `−0.83 ± 4.62` | 14 | **`¥1.96`**（估算） | 凭 **`99.6%`** 缓存命中 + 闲时价仅估算 **`¥1.96`**（与 Carbon 相差 **`134` 倍** [P1 `50:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=3015)），稳居按量前沿；挥砍/格挡双第一。但 12 步空手重罚导致过度保守少出手（[P1 `12:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=720)） |
| **Gemini 4 Hydrogen**（蓝） | **41.67** (#7) | `+10.17 ± 4.22` | 14 | `¥139.41`（折算） | 步均 `0.552ms`、占点预投 `824` 次（#2）；开发期抓出导航锁自己（[P1 `09:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=540)）与时钟跳变。**致命 Bug**：`L1522` 硬编码 `alt = B` 导致 R4 在 B 桥外徘徊 `56.85s` 占点仅 `1.664s`（[P1 `30:15`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1815)）；实验 3b 修 14 行胜率即从 **`51.00% → 93.25%`** |
| **Grok 4.7**（蓝） | **33.33** (#8) | `+9.33 ± 4.32` | 16 | `¥89.98`（折算） | 订阅席帕累托最低价起点；踢中率 `59.9%` #1、护友 `22` 次 #2；**翻车**：R6 截止前 1 秒纠结目录名与身份（[P1 `39:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2370)）超时未交，R1/R6 各 1 次临场超时 |
| **GLM 5.3**（红） | **19.44** (#9) | `−8.00 ± 3.79` | 14 | `¥39.36`（估算） | **边界**：R3 `job=sit` 漏友伤单轮误杀 `1,565` 次（[P1 `27:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=1620)）、电台 `xy` 解码反序偏 `10.7m`（[P1 `47:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2850)）、开发缺朝北方向。**反转**：R4 补 6 行误杀降 93.2%，R6 `g532` 顶盾踹 Astra 下坑（[P1 `44:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2640)），回归 1v1 池 **`+71` 分** 跃居 `#4`（[P1 `49:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2940)） |
| **Kimi K3.1 Pro**（蓝） | **13.89** (#10) | `−5.50 ± 4.39` | 18 | `¥113.67`（估算） | 开局工具故障耽误 20m（队长 30 行救急）；48 局筛出 R5/R6 换命 B 阵；R2 `g202` 2.3 秒三脚踢坑。**短板**：踢己王 `84` 次 #1（R6 `g1166` 2.10 秒敌王→己王→敌王 [P1 `43:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2610)）、900m 护卫漏除 1000、回归 1v1 池 **`−58` 分** 跌至 `#11` |

### 赛后对照实验与多 Agent 调度启示（[P1 `45:30`–`49:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2730)）

1. **团队 vs 单核**：`Astra + 4×weak` 在双堡刺王仍能赢 `66%`（占点仅 `1:99`）；集结 `Fable + Opus + Sol + Carbon + Hydrogen` 接通电台的联队打 `5×Astra` 胜率仅 **`11.4%`**（占点 `4 胜 116 负`）。绝对天花板在关键架构/死磕节点不可替代。
2. **协议与电台底座**：不适配电台时 Astra 带红四将打原装蓝队仅 `42.40%`，接通双向翻译后升至 **`53.12%`**（彻底互换组达 `71.98%`，[P1 `46:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2790)）；静音电台虽对总胜率影响不显著，却使红队场均误击暴增至约 **2.9 倍**。
3. **单点修 Bug 能否翻盘**：关掉全额友伤、R3 提前补 GLM 6 行、修复 GLM `xy` 反序（偏差 `10.7m → 9.6cm`，[P1 `47:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2850)）三项对照均未能改写大局；即便固定蓝正式让红事后在已交三套中重选，红队总分上限也仅 **`1.0 : 5.0`**（[P1 `48:00`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2880)）。唯一显著改变单局走势的是修 Hydrogen 14 行 `ROAM`（蓝队 R4 胜率 `51.00% → 93.25%`）。
4. **工程迭代与调度结构启示**：
   - 给海选原版打最小人数补丁后，终版对旧版得分率红队 `84.31%` > 蓝队 `70.28%`（[P1 `48:30`](https://www.bilibili.com/video/BV1X41uzyEgi/?p=1&t=2910)）；放回单挑池 GLM（`+71`）与 Carbon（`+54`）进化最明显，Kimi（`−58`）出现单挑退化。
   - **调度结构能逆转 110 分纸面差距**：蓝队「协议先行（MSG + 宏观战术单解耦）+ 异质高压混编陪练 + 正赛 28 次临场小验证」压碎红队「同构镜子屋自验 + 正赛 0 派活」；派活严禁让同一模型自己写代码又只拿自己当假想敌验收。
   - **前沿分层与缓存警报**：`GPT-6.2 Astra` 负责核心架构兜底，可搭 `Claude Opus 5.5`（占点核心支柱，仅 Fable 1/3 成本）或 `GPT-6.2 Sol`（0 钟表依赖、最低故障）；`DeepSeek-V4.1-Flash` 在 `99.6%` 缓存命中下仅 **`¥1.96`** 稳居高频执行前沿，而 `Gemini 4 Carbon` 能力居前但缓存命中仅 `8.7%` 导致开销相差 **`134` 倍**，长链路务必稳住前缀。

---

## 六、B 站纯代码生成视频横评（`BV138yGz7EPr`）

- **元信息与测试规则**：UP 主「东方有紫气」，发布 `2026-11-22`（片长 `06:31` / `391s`，核读 `2026-11-29`，访客无独立 CC 字幕轨）；统一命题「做一个视频来介绍自己」（不要旁白，只用画面和声音），每个模型限 **3 次修改机会**，纯代码渲染 `1080p · 60fps` 成片与配乐（[P1 `00:26`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=26)）。[原视频 `BV138yGz7EPr`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1)
- **Claude Opus 5.5（守擂标杆 · `《我是 Claude》`）**：成片 `02:10`（`7,800` 帧 / `2,401` 行代码 / `0` 外部素材，[P1 `00:19`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=19)、[`04:55`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=295)、[`05:40`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=340)）；零旁白七幕自述，起承转合叙事节奏、音画同步与成片完成度稳居全场标杆。
- **Gemini 4 Neon（`Extra High` · `《Antigravity Master PV》`）**：成片 `01:32`（`3D GLSL` 着色器，`3,600` 帧 / `60s` 正片节奏演进见实录面板，[P1 `00:12`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=12)、[`00:34`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=34)）；**表现不错、上限挺高**，3D 质感与爆发片段亮眼，但完整度与叙事节奏距 Opus 5.5 仍差一截，且作者反馈「反重力」载体工具链体验尚有明显打磨空间（[P1 `05:52`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=352)–[`05:54`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=354)）。
- **GPT-6.2 Astra（`Ultra` · `《Codex · 破晓之前》`）**：成片 `01:17`（`76.8 秒 · 1080p60`，[P1 `00:16`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=16)、[`02:10`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=130)）；**严重翻车**——3D 港城大桥、列车与机械表盘建模强，但审美与节奏失控、完全沉浸自我表达；且**单条指令权重（`94.8%`）过大而忽略其余 `1,400+` 字上下文**（[P1 `06:10`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=370)），开满 `Ultra` 仍需每条重试 3–4 遍（单次 `9 分 27 秒`）才勉强不跑题（[P1 `05:56`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=356)–[`06:20`](https://www.bilibili.com/video/BV138yGz7EPr/?p=1&t=380)）。
- **选型启示**（含热评对理工建模思维与指令权重偏差的复议）：纯代码视频/动效与审美叙事首选 **Claude Opus 5.5**，**Gemini 4 Neon (`xhigh`)** 作高视觉上限备选；**避开将 GPT-6.2 Astra 用于审美主导或长篇多约束创意生成**。

---

## 七、B 站 6G 显存 ComfyUI 生图与工具自愈实测 · 第 2 期（`BV1tG1MzKEmT`）

- **元信息与赛制阵容**：UP 主「屑魔女的炼金失败手札」，发布 `2026-11-29`（片长 `14:11` / `851s`，核读 `2026-11-29`，访客无独立 CC 字幕轨）；`RTX 4050 (6GB) + 32GB` 笔记本、四间物理隔离 ComfyUI AMB 黑屋，三轮命题（R1《瓶中火龙》/ R2《魔镜反差》30 分 / R3《万圣节 × 绷带》40 分，总分 100，每轮最多出图 2 次）。**GPT-6.2 Astra / 6.2 Sol / 6.1 Sol** 均开 Codex `Ultra + Fast mode`（Business 限时双倍周额度期间），对照组 **DeepSeek V4.1-Flash（OpenCode `Max`）** 赛前忘配 AMB MCP 接口，**自主写脚本自建客户端接通 AMB 参赛**（[P1 `00:45`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=45)–[`01:06`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=66)）。[原视频 `BV1tG1MzKEmT`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1) · [AMB 开源插件](https://github.com/SilverLoli/Anomalous_Model_Browser)
- **DeepSeek V4.1-Flash（`Max`）**：**83 分（第 1 名 · 金信封夺冠）**（R1 `26` + R2 `24` + R3 `33`，[P1 `11:02`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=662)）；含自配 MCP 接口与全部 4 次出图（`20.5` 分钟、`61` 步）**总计仅花 `¥0.95`**（[P1 `11:50`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=710)）。R2 用 `SolidMask 190×640` 局部重绘锯角并补全红窗帘而不重抽全图（[P1 `07:10`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=430)）、R3 切中《万圣节 × 绷带》硬条件拿金光（[P1 `10:40`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=640)）；放大后交叠手部线条偶有瑕疵。
- **GPT 两代同堂 `Ultra + Fast mode` 内战**（[P1 `11:02`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=662)、[`11:50`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=710)）：**GPT-6.1 Sol 81 分（第 2 名 · 金信封）**（`25+26+30`，`3%` 周额度 / `11.6` 分钟 / `72` 步），R2 全场唯一主动切换 `MiaoMiao Harem` 日漫底模（[P1 `07:40`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=460)），R1 曾戴错工牌；**GPT-6.2 Sol 74 分（第 3 名 · 金信封）**（`25+17+32`，`1%` 周额度 / `12.2` 分钟 / `40` 步），R2 出现梳妆台「孤魂右手」与抬膝错位（[P1 `06:00`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=360)）；**GPT-6.2 Astra 64 分（第 4 名 · 蓝信封垫底）**（`21+16+27`，`2%` 周额度 / `17.3` 分钟 / `52` 步），R1 火苗断层且 V2 退化绿幕（[P1 `04:40`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=280)）、R2 镜内恶魔笑成「慈祥大姨」且手臂融进金镜框（[P1 `05:10`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=310)）、R3 为「黑猫创可贴」。
- **跨期铁尺与选型启示**（[P1 `11:14`](https://www.bilibili.com/video/BV1tG1MzKEmT/?p=1&t=674)）：上期 **Gemini 4 Neon（92 分彩光）** 与 **Claude Opus 5.5（88 分金光）** 仍高于本期全员（因本期全员扎堆欧美绘本/复古厚涂风未翻出 `MOSS` 等日漫王牌底模）；**工具链缺失自愈与极致性价比选 DeepSeek V4.1-Flash（`¥0.95` 完成闭环）**，**生图/审美节点避开 GPT-6.2 Astra**（同门表现反不如 `6.1 Sol` 务实换底模）。

---

## 本文件三元组

- **来源**：AI Decathlon 官方榜单与数据仓库（2026-11-23）、Arena Text & Coding Index（2026-11-22）、B 站视频 `BV1Y6ypzJEmo`（2026-11-20）、`BV1NxyLz2EEa`（2026-11-22）、`BV138yGz7EPr`（2026-11-22，2026-11-29 核读）、`BV1X41uzyEgi`（2026-11-28）与 `BV1tG1MzKEmT`（2026-11-29），以及主办方开源仓库（`chen-006/meow-ai-arena/boomerang-team`、`SilverLoli/Anomalous_Model_Browser`）和各厂商 2026-11-25 官方定价页（均附直连链接）。
- **授权**：公开事实数据、分值摘录、跳时定位与原创算价对比；不转贴未经授权的原视频、完整字幕或评论原文。
- **能否公开**：能公开（100% 公开可核验事实与原创分析）。
