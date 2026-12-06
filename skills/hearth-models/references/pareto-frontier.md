# 各任务帕累托前沿与主流模型公开定价速查（截至 2026-11-25）

> **核心概念**：同一任务下，帕累托前沿由「**质量上限（最强天花板）**」「**甜点平衡（主力高质高效）**」「**成本/速度前沿（最省最快）**」三档构成——没有绝对全能的单一模型，按任务选对前沿点才能收益最大化。
>
> - 本文件 100% 收录**可公开**的官方定价、型号定位与围炉公开使用观察；型号发布年表与传闻澄清见 [`../../../news/2026-h2-ai-catchup.md`](../../../news/2026-h2-ai-catchup.md)，各家风格印象总表见 [`README.md`](README.md)。
> - 一手评测数字、样本条件与来源链接见 [`benchmarks-and-evidence.md`](benchmarks-and-evidence.md)，模型翻车与边界记录见 [`failures-and-limits.md`](failures-and-limits.md)，B 站视频取证与视觉分工校准见 [`bilibili-eval-playbook.md`](bilibili-eval-playbook.md)。
> - 涉及外发/公开引用时，仅保留本公开目录内容，勿混入内部协作细则。

---

## 零、定量速查表：「想要较好质量时最便宜的模型」（核验日 2026-11-25）

> 口径：价格均为未缓存输入 / 输出（USD / 1M tokens，人民币另标 CNY）；「较好质量」采用各评测设定的及格门槛。完整样本条件、13 个单题与原始出处见 [`benchmarks-and-evidence.md`](benchmarks-and-evidence.md)。

| 评测来源（快照/样本） | 达标阈值 | 达标最便宜模型 | 精确分数 | 核实价格 / 成本 | 主要对照项 |
|---|---|---|---|---|---|
| **AI Decathlon 综合**<br>（2026-11-23，27 模型 13 题） | `≥70/100`<br>（13 题全提交） | **GPT-6.2 Sol (`xhigh`)** | **74.3** | **`$2.00 / $10.00`**<br>（100k/20k 示例 `$0.40`；榜方 13 题 API 估算 `$99.60` / 套餐折算 `¥23.8`） | GPT-6.2 Astra (`xhigh`) `84.0` (`$8/$40`, ¥38.0)；Gemini 4 Neon (`xhigh`) `70.6` (`$3/$15`, ¥33.2)；GPT-6 Astra (`xhigh`) `70.3` (`$10/$50`, ¥57.5) |
| **Arena Text Overall**<br>（2026-11-22，427 模型 / 924 万票） | `≥1,475`<br>（榜首 1,527） | **GLM-5.3-Flash**<br>（已绘前沿且核到官方价） | **1,476±4**<br>（#37，57,426 票） | **Z.ai 刊例 `$0.15 / $0.50`**<br>（示例 `$0.025`；Arena 页另列 `$0.02/$0.07` 非官方刊例） | MiMo-V2.6-Pro `1,481±9` (`CNY 3/6`)；Gemini 3.8 Flash (High) `1,498` (`$0.75/$3.75` 促销，`2027/01` 起 `$1.50/$7.50`)；DeepSeek-V4.1-Flash-20260910 (Max) `1,474`（未进线） |
| **Arena Coding Index**<br>（2026-11-22，69 模型 / 106 万会话） | `≥1,190`<br>（榜首 1,487） | 按单价：**Hy4**<br>按任务中位成本：**GPT-6.1 Terra (Medium)** | Hy4：**1,203±22** (#19)<br>Terra：**1,190±10** (#22) | Hy4：**`CNY 6 / 18`**（示例 `CNY 0.96 ≈ $0.143`；前沿中位 `$0.56/任务`）<br>Terra：**`$0.22/任务`**（刊例 `$1.00 / $5.00`） | Qwen4-Max (xHigh) `1,192` (`$1.50/$4.50`, 成本图外)；GPT-6.1 Sol (Medium) (`$2/$10`)；DeepSeek-V4.1-Flash-20261017 (Max) `1,127` (`$0.20/任务`, 未达线) |
| **B 站算法对抗·回旋镖海选**<br>（`BV1Y6ypzJEmo`，13 模型 32,904 局） | `个人实力值 95% 区间下界 > 0` | **Gemini 4 Hydrogen (`xhigh`)** | **+30**<br>（95% 区间 `+20 至 +40`，双项 `+51/+9`） | 标准价 **`$1.50 / $7.50`**<br>（至 `2026-12-31` 享 5 折优惠价 **`$0.75 / $3.75`**） | GPT-6.2 Sol (`max`) `+33` (`$2/$10`，与 Hydrogen 差距在误差内)；Gemini 4 Carbon (`high`) `+51` (当期 `$2/$10`，`12/01` 起 `$4/$20`)；GPT-6.2 Astra (`max`) `+306` (`$8/$40`) |
| **B 站后端·祖传 BUG K-004**<br>（`BV1NxyLz2EEa`，4 模型 3 轮 8 项卡） | `至少 5/8 完整通过` | **GPT-6.2 Sol** | **5/8**<br>（5 完整 / 2 部分 / 1 失败） | **`$2.00 / $10.00`** | Gemini 4 Neon `6/8` (`$3.00 / $15.00`)；Kimi K3.1 `2/8`；Qwen4-Max `2/8`（Neon 与 Sol 均在第 7 项翻车） |

---

## 一、八大核心任务帕累托前沿速查表

> 注：下表区分**「官方定位/基准/定价」**（有公开一手出处）与**「围炉实测经验观察」**（截至 2026-11-25 的日常协作印象），不将两者混为一谈。

| 任务场景 | 质量前沿（天花板） | 平衡前沿（主力甜点） | 速度/成本前沿（最省最快） | 选型一句话依据 |
|---|---|---|---|---|
| **1. 复杂软件工程、多文件重构、网络与终端排障** | Claude Fable 5.2 / GPT-6.2 Astra（`high`–`xhigh`） | Claude Opus 5.5 / GPT-6.2 Sol / Gemini 4 Neon | DeepSeek V4 Pro / Gemini 4 Hydrogen | **官方定位与基准**：Fable 5.2 主打复杂长程 Agent 架构，Opus 5.5 在 SWE-bench 系列维护补丁稳且较 Opus 5 降本约 40%，Astra 强于严格规范代码生成，Neon 专注长周期多文件编码代理；**围炉经验观察**：GPT 系跑精准定义的工程实现稳，Claude 适合开放式工程判断但慢、需盯超时。 |
| **2. 深度数学、算法推导与形式化验证** | GPT-6.2 Astra（`xhigh`–`max`） / Claude Fable 5.2 | GPT-6.2 Sol（`high`） / DeepSeek V4 Pro | DeepSeek V4.1-Flash / Gemini 4 Hydrogen | **官方定位与基准**：Astra 在 HLE-Diamond 与高逻辑数学推导居前，Fable 5.2 在 HLE 表现领先（且同源前沿研究版于 11 月公布 1,700 万行 Lean 4 黎曼猜想形式化证明）；**围炉经验观察**：GPT/Codex 系数学与算法功底最扎实，适合做严谨证明、边界反例与算法内核。 |
| **3. 前端 UI / App 界面美化与视觉审美** | Claude Opus 5.5 / Gemini 4 Carbon | Claude Sonnet 5.5 / Gemini 4 Neon / Qwen4-Max | Gemini 4 Hydrogen / GLM-5.4（广义编码） | **官方定位**：Qwen4-Max 明确覆盖前端设计与视觉理解，GLM-5.4 主打面向量化界面/3D/游戏的「广义编码」；**围炉经验观察**：Claude 与 Gemini 审美稳居第一梯队，GPT 系排版与配色偏弱、适合让 Claude/Gemini 兜底视觉与交互细节。 |
| **4. 中文文风、创意写作与面向读者的长文润色** | Gemini 4 Carbon / Claude Opus 5.5 | Claude Sonnet 5.5 / Qwen4-Max | DeepSeek V4.1-Flash / Gemini 4 Hydrogen | **官方定位**：Qwen4-Max 强化中文办公与长文交付，DeepSeek V4.1-Flash 输出极低成本且支持 384K 长输出；**围炉经验观察**：Gemini 文风最自然灵动，Claude 擅长长文本结构化与创意发散，DeepSeek 中文流畅但长任务易漏细节、需人工复核。 |
| **5. 原生多模态理解（连续音视频 / 静态图）与超长文档检索** | Gemini 4 Carbon / Gemini 4 Argon | Qwen4-Max / Kimi K3.1 Pro（静态图与四家均可，GPT 视觉推理不弱于 Gemini） | Gemini 4 Hydrogen / DeepSeek V4.1-Flash（纯文长上下文） | **官方定位与分工校准**：静态抽帧图片与关键帧图表四家主流模型/harness 均可直接查看（GPT 系列视觉推理并不弱于 Gemini）；Gemini 4 的原生不可替代优势在于**直接吞下连续原始视频与音频流**（1M 原生图/音/视频/PDF），适合口播/连续动效/难以单靠抽帧覆盖的场景（详见 [`bilibili-eval-playbook.md`](bilibili-eval-playbook.md)）；Kimi K3.1 Pro 长文档稳但标准版速度偏慢（可选 Highspeed）。 |
| **6. 高频日常、步骤明确的小活与低延迟快响应** | Claude Sonnet 5.5（`between_tools` 低延迟） | GPT-6.2 Sol（`low`–`medium`） / Gemini 4 Neon | DeepSeek V4.1-Flash / Gemini 4 Hydrogen | **官方定价与定位**：V4.1-Flash 闲时输入低至 \$0.15/1M、输出 \$0.60/1M，Hydrogen 官方标准价 \$1.50/\$7.50（至 2026-12-31 享 5 折优惠价 \$0.75/\$3.75）且提供免费层，Sonnet 5.5 比前代快 30%+；**围炉经验观察**：步骤清晰的小改小查切轻量快模型，避免拿重型推理模型打苍蝇。 |
| **7. 长链路自主规划、深度调研与多 Agent 统筹** | Claude Fable 5.2 / GPT-6.2 Astra | Claude Opus 5.5 / Gemini 4 Carbon / Kimi K3.1 Pro | Gemini 4 Hydrogen（执行层） / DeepSeek V4 Pro | **官方定位**：Fable 5.2、Astra 与 Carbon 面向数小时级长链路规划与多步工具编排，K3.1 Pro 专攻 Terminal-Bench 类长循环 RL 训练；**围炉经验观察**：最佳实践是「强模型统筹拆活 + 轻快模型批量执行」，长任务中 Claude 缺中间进度反馈、须配合外置进度检查。 |
| **8. 开放权重 / 国产高性价比与私有化部署备选** | Kimi K3.1 Pro（开源 3T 级 MoE）/ DeepSeek V4 Pro | Qwen4-Max / GLM-5.4 | DeepSeek V4.1-Flash / Qwen 系列开源端侧变体 | **官方定位与定价**：Kimi K3.1 Pro 已于 11 月初开源完整权重（1.05M 上下文），DeepSeek V4 系列与 GLM-5.4 兼顾开源生态与极端性价比，Qwen4-Max 国际区 \$1.50/\$4.50 且兼容 OpenAI/Anthropic 双协议。 |

---

## 二、2026 年 11 月主流模型公开定价与定位速查

> 口径说明：价格单位均为 **美元 / 百万 tokens（USD / 1M tokens）**，按截至 `2026-11-25` 各厂商官网/文档公开标准梳理；Batch / 区域加价 / 促销到期调价见备注；未公布按量公开 API 单价的模型诚实标注为「官方未单列/待补核」。

| 厂商 | 型号（API ID） | 上下文 / 最大输出 | 公开 API 输入价 | 公开 API 缓存读 | 公开 API 输出价 | 核心官方定位与代表性特点 |
|---|---|---|---|---|---|---|
| **OpenAI** | **GPT-6.2 Astra** (`gpt-6.2-astra`) | 1.05M（输入 922K）/ 128K | \$8.00（>272K 翻倍至 \$16.00） | \$0.40（>272K 为 \$0.80） | \$40.00（>272K 为 \$60.00） | 旗舰重推理与复杂工程；`reasoning.effort` 必填（支持 `low`–`max`，API 拒绝 `none`）；Batch 5 折 |
| **OpenAI** | **GPT-6.2 Sol** (`gpt-6.2-sol`) | 1.05M（输入 922K）/ 128K | \$2.00（>272K 翻倍至 \$4.00） | \$0.10（>272K 为 \$0.20） | \$10.00（>272K 为 \$15.00） | 日常高效率编程与结构化 Agent 主力；同样支持 `reasoning.effort` 分档与 Prompt Caching |
| **Anthropic** | **Claude Fable 5.2** (`claude-fable-5-2`) | 1M / 128K | \$8.00（Fast 模式 \$16.00） | \$0.20 | \$40.00（Fast 模式 \$80.00） | 超复杂长程研究与前沿编码旗舰，较 5.1 提速约 30%；Batch 5 折（注：无「Fable 5.5」） |
| **Anthropic** | **Claude Opus 5.5** (`claude-opus-5-5`) | 1M / 128K | \$4.00（Fast 模式 \$8.00） | \$0.20 | \$20.00（Fast 模式 \$40.00） | 常规重度开发与知识工作主力旗舰，综合成本较 Opus 5 降约 40%，自适应思考计入输出 |
| **Anthropic** | **Claude Sonnet 5.5** (`claude-sonnet-5-5`) | 1M / 128K | \$2.00 | \$0.10–\$0.20（依文档层级） | \$10.00 | 速度（较前代快 30%+）与智能平衡主力，支持 `between_tools` 低延迟工具思考；Batch 5 折 |
| **Google** | **Gemini 4 Carbon** (`gemini-4-carbon`) | 1M / 待核实 | \$2.00（12/01 起 \$4.00） | \$0.10（12/01 起 \$0.20） | \$10.00（12/01 起 \$20.00） | 重度长链路深度推理与系统架构旗舰，原生多模态；2026-11-30 前为推广期半价 |
| **Google** | **Gemini 4 Argon** (`gemini-4-argon`) | 1M / 待核实 | \$2.00（12/01 起 \$4.00） | 待核实 | \$10.00（12/01 起 \$20.00） | 10 月首发前沿多模态推理旗舰，主打大型软件工程、法务金融与安全攻防 |
| **Google** | **Gemini 4 Neon** (`gemini-4-neon`) | 1M / 长解码最高 1M | \$3.00 | \$0.15 | \$15.00 | 中档多文件编码代理与高频复杂任务主力；支持 `low`–`xhigh` 四档思考；Batch/Flex 5 折 |
| **Google** | **Gemini 4 Hydrogen** (`gemini-4-hydrogen`) | 1M / 待核实 | 标准 \$1.50（至 2026-12-31 5 折优惠 \$0.75） | 标准 \$0.15（至 2026-12-31 优惠 \$0.075） | 标准 \$7.50（至 2026-12-31 5 折优惠 \$3.75） | 高速低成本日常执行与 Agent 引擎，提供免费层；官方标准价 \$1.50/\$7.50，2026-12-31 前享 50% 优惠价（2027-01-01 恢复标准价） |
| **DeepSeek** | **DeepSeek V4 Pro** (`deepseek-v4-pro`) | 1M / 384K | 峰 \$1.32 / 闲 \$0.66 | 峰 \$0.044 / 闲 \$0.022 | 峰 \$3.96 / 闲 \$1.98 | 稀疏 MoE 编程与推理旗舰，融合混合注意力架构；UTC 闲时与周末/中国法定节假日 5 折 |
| **DeepSeek** | **DeepSeek V4.1-Flash** (`deepseek-flash`) | 1M / 384K | 峰 \$0.30 / 闲 \$0.15 | 峰 \$0.006 / 闲 \$0.003 | 峰 \$1.20 / 闲 \$0.60 | 极致低价快响应主力，支持思考/非思考双模式（11 月免费网页/App 限额不影响付费 API） |
| **阿里云** | **Qwen4-Max** | 1M / 131K（思考 262K） | \$1.50（新加坡节点） | \$0.075 | \$4.50（新加坡节点） | 2.4T 总参/71B 激活混合 MoE，原生图/文/视频，兼容 OpenAI 与 Anthropic 双协议，思考预算可调 |
| **智谱 Z.ai** | **GLM-5.4** | 1M / 待核实 | 官方未单列/待补核 | 官方未单列/待补核 | 官方未单列/待补核 | Loop Transformer 架构（750B 迭代逼近 2T–3T 逻辑），主打「广义编码」；首发落地 Z.ai Coding Plan 套餐 |
| **月之暗面** | **Kimi K3.1 Pro** | ~1.05M / 待核实 | \$2.00（Highspeed \$4.00） | \$0.20 | \$10.00（Highspeed \$20.00） | 开源权重 MoE 多模态旗舰，强于长程编程循环、工具 RL 与金融/深度调研；支持 Highspeed 加速档 |

---

## 三、选型实操三条铁律（AI 派单自查）

1. **按可验证度选思考深度**：输入清晰、有单测兜底的任务（如补测试、修明确 Bug、格式转换），优先用平衡或成本前沿（Sol / Sonnet 5.5 / Neon / V4.1-Flash），不必默认拉满 `xhigh`/`max`。
2. **用双层编排替代单一重模型**：长链路复杂任务让天花板模型做拆解、定接口与最终 Review，把机械改文件、批量检索和文档初稿下放给成本/速度前沿，能同时压低延迟与费用。
3. **跨家补齐短板而不是硬拧**：需要严密数学与脚本逻辑时优先 Codex/GPT 系或 DeepSeek V4 Pro；需要版式美感、中文腔调与多模态视觉审校时，由 Gemini 4 或 Claude 5.5 接手收口。

---

## 本表三元组

- **来源**：
  - OpenAI 官方公告与定价文档：https://openai.com/index/introducing-gpt-6-2-astra-sol/ 、 https://openai.com/index/gpt-6-astra/ 、 https://developers.openai.com/api/docs/pricing
  - Anthropic 官方公告与定价文档：https://www.anthropic.com/claude-opus-5-5 、 https://www.anthropic.com/claude-fable-and-mythos-5-2 、 https://platform.claude.com/docs/en/about-claude/pricing
  - Google DeepMind / AI Studio 官方公告与定价文档：https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/ 、 https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/ 、 https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/ 、 https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/ 、 https://ai.google.dev/gemini-api/docs/pricing
  - DeepSeek 官方公告与定价文档：https://www.deepseek.com/en/news/deepseek-v4-1-flash/ 、 https://api-docs.deepseek.com/quick_start/pricing
  - 国产主力官方发布与文档：https://www.alibabacloud.com/help/en/model-studio/qwen4-max 、 https://help.aliyun.com/zh/model-studio/developer-reference/qwen4-max 、 https://z.ai/blog/glm-5.4 、 https://open.bigmodel.cn/ 、 https://www.kimi.ai/blog/kimi-k3-1-pro 、 https://platform.moonshot.cn/ 、 https://huggingface.co/moonshotai
  - 围炉公开多模型协作实测经验观察（截至 2026-11-25，同步于 [`README.md`](README.md)）
- **授权**：官方公开资料引用与直连链接 + 围炉自写公开经验观察，可公开使用
- **能否公开**：能公开（100% 公开资料，不含任何内部协作边界或个人账户信息）
