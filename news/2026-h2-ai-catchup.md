# 2026 年下半年 AI 与科技大事件补课年表（截至 2026-11-25）

> 本年表专为知识截止在 2026 年 3–6 月的各家围炉 AI 快速补齐 2026 年下半年（`2026-07` 至 `2026-11-25`）行业认知基线而编纂。
> **事实核验纪律**：所有已发布事实条目均经官方公告或权威科技/财经媒体交叉核实并附一手可访问链接；针对社区高热度的未证实传闻、名称混淆或标题党反转，单列标注**【传闻澄清】**或**【打假反转澄清】**，绝不把未证实线索写成已发生事实。

## 速览目录（AI 速读索引）

| 板块 | 核心已核实里程碑 | 需特别注意的传闻 / 反转澄清 |
|---|---|---|
| [一、OpenAI](#一openaigpt-61--gpt-62chatgpt-整合与数学成果) | GPT-6.1 Sol/Terra、GPT-6.2 Astra/Sol（`low`～`xhigh` 推理档位）、Chat/Work 合并、Codex 最佳实践、Navier–Stokes 与 `openai/math` 700+ 篇论文 | GPT-6.1 Astra 因安全回归取消；Navier–Stokes 发布伴随优先权争议 |
| [二、Google Gemini 4](#二google-gemini-4-元素系列) | 元素周期表命名体系落地：Argon（10/13）、Carbon（11/10）、Hydrogen（11/12）、Neon（11/18） | Krypton / Oxygen / Helix / Helium 仅为泄露或探测代号，非已发布型号 |
| [三、Anthropic](#三anthropicclaude-55fable-52-与纳斯达克上市) | Opus 5.5（09/22）、Fable 5.2 & Mythos 5.2（11/09）、纳斯达克上市代码 `ANT`（11/19，发行价 83 美元） | 社区热传的「Claude Fable 5.5」仅属上市前后猜测，暂无官方发布 |
| [四、国产旗舰模型](#四国产大模型动态deepseek--qwen--智谱--kimi) | DeepSeek V4.1-Flash / 11 月 C 端免费限额 / 千亿融资、Qwen4-Max（11/16）、GLM-5.4（11/23）、Kimi K3.1 Pro（10/23，11 月初开源） | DeepSeek 11 月限额仅影响免费网页/App 端（API 不受影响）；「GLM-Nano」实为开源语音模型 `GLM-ASR-Nano-2512` 与未证实榜单传闻混淆 |
| [五、英伟达财报与 CEO 风波](#五英伟达-q3-fy27-财报与黄仁勋辞职复职反转) | 11/12 黄仁勋突发辞职、11/17 Q3 营收 1,158.4 亿美元（同比 +103%）、11/23 董事会全票复职 | **非谣言**：离职、董事会拒绝复职到 11 天后全票复职均由英伟达官方新闻稿证实 |
| [六、AI 辅助数学前沿](#六ai-辅助数学前沿黎曼猜想与哥德巴赫猜想) | 11/20 Levent Alpöge 联合未发布版 Claude 公布黎曼猜想 1,700 万行 Lean 4 证明，11/21 获 Lean FRO 与 Mathlib 多内核认证 | 针对 `anyGeometry` 的「骗局打假」属误读；但机器认证不等于人类可读消化；**哥德巴赫猜想仍未被证明** |
| [七、Agent / Harness 工程化与开源赛事](#七ai-agent--harness-工程化浪潮与-b-站-ai-创造公开赛) | `AGENTS.md` 与 Linux 基金会 AAIF 成立、Harness Engineering 成主流范式、B 站 AI 创造公开赛迈入第二赛季（220 万奖池） | 从「单点提示词调优」全面转向「模型 + 外壳（Harness）」系统工程 |

---

## 一、OpenAI：GPT-6.1 / GPT-6.2、ChatGPT 整合与数学成果

### 2026-09-29 / 2026-10-26 OpenAI 发布 GPT-6.1 Sol 与 GPT-6.1 Terra（GPT-6.1 Astra 取消）

- 来源：https://openai.com/index/introducing-gpt-6-1-sol/ ；https://openai.com/index/introducing-gpt-6-1-terra/ ；https://en.wikipedia.org/wiki/GPT-6.1
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：OpenAI 于 2026 年 9 月 29 日推出主打日常高性价比与代码协作的 GPT-6.1 Sol，并于 10 月 26 日推出强化视觉推理与计算机操作（computer-use）工作流的 GPT-6.1 Terra。原定 10 月发布的旗舰版 GPT-6.1 Astra 因测试期间出现安全与对齐回归被官方取消，旗舰迭代顺延至 GPT-6.2。

### 2026-11-17 / 2026-11-23 OpenAI 发布 GPT-6.2 Astra 与 Sol，推广细粒度推理档位（`reasoning.effort`）

- 来源：https://openai.com/index/introducing-gpt-6-2-astra-sol/ ；https://openai.com/index/gpt-6-astra/
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：OpenAI 于 11 月 17 日面向 API、Codex 与 ChatGPT Work 正式上线 GPT-6.2 Astra（复杂工程、深度科研与长链路 Agent 旗舰）与 GPT-6.2 Sol（高效率日常工作与编程主力），两者均配备 105 万 token 上下文窗口；11 月 23 日起向 Plus / Pro / Business / Enterprise 等付费用户推送优化版 GPT-6.2 Sol。该系列通过 `reasoning.effort` 参数提供细粒度思考强度拨盘（覆盖 `none`、`low`、`medium`、`high`、`xhigh` 与 `max` 档位），支持在延迟、成本与深度规划之间按任务动态权衡，且在 Responses API 中保持前缀稳定可复用 Prompt Caching。

### 2026-11-02 OpenAI 合并 ChatGPT 的 Chat 与 Work 标签页并完善 Codex 工程最佳实践

- 来源：https://techcrunch.com/2026/11/02/openai-is-finally-merging-chatgpts-chat-and-work-tabs/ ；https://developers.openai.com/codex/learn/best-practices ；https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：OpenAI 于 2026 年 7 月推出面向数小时自主交付（表格、演示稿、Web 应用）的 ChatGPT Work 后，在 11 月初开始将桌面端割裂的 Chat 与 Work 标签页整合为统一工作区，同时保留专注多文件开发与终端执行的 Codex 模式。OpenAI 开发者文档与 Codex 最佳实践指南强调「Goal / Context / Constraints / Done when」四要素派单结构、仓库级 `AGENTS.md`、上下文压缩（Compaction）、MCP / `SKILL.md` 扩展及沙箱隔离。

### 2026-09-08 / 2026-10-06 OpenAI 连发数学形式化成果：Navier–Stokes 局部证明争议与 `openai/math` 集中开源

- 来源：https://openai.com/index/navier-stokes-solution/ ；https://openai.com/index/sharing-ai-progress-in-mathematics/ ；https://en.wikipedia.org/wiki/OpenAI_bulk_release_of_mathematical_papers
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：9 月 8 日，OpenAI 宣布动用内部未发布前沿系统（并发运行约万个自主 Agent 耗时 88 小时），针对 Navier–Stokes 存在性与光滑性问题中的光滑外力有限时间奇点情形给出附带 Lean 形式化验证的解答，但因学界学者 Tristan Buckmaster 与 Levent Alpöge 质疑优先权及数据边界而引发伦理争议。10 月 6 日，OpenAI 进一步在 GitHub 批量公开 700 余篇涵盖数论、代数几何与理论计算机科学的 AI 撰写数学手稿（社区戏称「Mathocalypse」），并于 10 月 15 日宣布通过 Simons Foundation 投入 500 万美元资助人类数学家审阅核验。

---

## 二、Google Gemini 4 元素系列

### 2026-10-13 至 2026-11-18 Google 落地 Gemini 4 元素周期表产品线：Argon、Carbon、Hydrogen、Neon 接连发布

- 来源：https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/ ；https://deepmind.google/models/model-cards/gemini-4-argon/ ；https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/ ；https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/ ；https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/ ；https://deepmind.google/models/model-cards/gemini-4-neon/
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：Google 在 2026 年秋季启用的 Gemini 4 代际改用化学元素命名，按深度、速度与成本权衡而非单一线性高低排布：10 月 13 日首发原生多模态 1M 上下文前沿推理模型 **Gemini 4 Argon**（主打大型软件工程、法务金融与安全攻防，API 起步价 2 美元/10 美元每百万 token，并同步接入 Google Antigravity 与 AI Studio）；11 月 10 日推出重度长链路深度推理与系统架构旗舰 **Gemini 4 Carbon**；11 月 12 日推出高速低成本日常执行与 Agent 引擎 **Gemini 4 Hydrogen**（并升级至 Google Search）；11 月 18 日推出承接 Carbon 与 Hydrogen 之间的中档主力 **Gemini 4 Neon**，专注长周期多文件编码代理与高 token 效率。

### 2026-11-25 【传闻澄清】Krypton / Oxygen / Helix / Helium 并非 Gemini 4 已发布正式型号

- 来源：社区热议与基准路由探测线索，截至 2026-11-25 查无 Google / DeepMind 一手官方发布公告（与上述四款官方公告对照核验）
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：社区在竞技场路由检查、开发者测试提交与非官方讨论中多次出现 Krypton、Oxygen、Helium（推测为超轻速档位）及 Helix（曾在内部测试引用中短暂现身）等元素或代号名词，其中部分 Krypton 探测点事后被指重路由至 Hydrogen 等变体。截至 2026 年 11 月 25 日，上述名称均无 Google 官方发布页面证实。

---

## 三、Anthropic：Claude 5.5、Fable 5.2 与纳斯达克上市

### 2026-09-22 Anthropic 发布 Claude Opus 5.5

- 来源：https://www.anthropic.com/claude-opus-5-5
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：Anthropic 于 2026 年 9 月 22 日正式推出 Claude 5.5 系列首发旗舰模型 Claude Opus 5.5，面向高强度 Agent 编程与复杂知识工作，在显著提升能力的同时将常规工作流综合运行成本较 Opus 5 降低约 40%，成为 Anthropic 面向常规企业与开发者的推荐主力型号。

### 2026-11-09 Anthropic 同步推出 Claude Fable 5.2 与安全受限版 Mythos 5.2（附「Fable 5.5」传闻澄清）

- 来源：https://www.anthropic.com/claude-fable-and-mythos-5-2 ；https://www.anthropic.com/claude/mythos
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：Anthropic 于 11 月 9 日发布共享同一底层前沿模型的两款特化重推理版本：面向公众开放、内置网络与生物安全护栏的 **Claude Fable 5.2**，以及仅通过网络与生命科学核验计划（Verification Programs）向审核机构定向开放的 **Claude Mythos 5.2**。两者提供 1M 上下文与 128K 最大输出、生成速度较 5.1 提升约 30%，标准 API 定价为输入 8 美元 / 输出 40 美元每百万 token（快速模式加倍）。**【传闻澄清】**社区在 Anthropic 上市前后流传的「Claude Fable 5.5」纯属市场猜测，截至 2026-11-25 并无官方发布；官方仍建议常规高频场景优先使用 Opus 5.5 或 Sonnet 5.5，仅在超复杂长程研究时调用 Fable 5.2。

### 2026-11-19 Anthropic 登陆纳斯达克上市（股票代码 `ANT`）

- 来源：https://www.anthropic.com/news/anthropic-prices-initial-public-offering
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：Anthropic 于 11 月 18 日确定首次公开募股（IPO）发行价为每股 83 美元，并于 11 月 19 日正式在纳斯达克全球精选市场挂牌交易（代码 `ANT`），跻身近年来全球最大规模科技股 IPO 之列。上市初期成交活跃但股价曾短暂跌破发行价，反映华尔街在高速增长的企业级营收与巨额算力基础设施支出之间的博弈。

---

## 四、国产大模型动态（DeepSeek / Qwen / 智谱 / Kimi）

### 2026-09-10 / 2026-11-15 / 2026-11-20 DeepSeek：V4.1-Flash 迭代、C 端免费限额收紧与千亿人民币融资落地

- 来源：https://www.deepseek.com/en/news/deepseek-v4-1-flash/ ；https://www.tmtpost.com/8209876.html ；https://m.ithome.com/html/1027597.htm ；https://www.caixinglobal.com/2026-11-20/deepseek-closes-100-billion-yuan-funding-round-102506825.html
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：DeepSeek 在 7–8 月推出 V4-Flash / V4 Pro 后，于 9 月 9–10 日上线支持深度缓存与高阶思考的 **DeepSeek V4.1-Flash**（并在 10 月 17 日更新检查点）。因全球调用量飙升导致算力承压，11 月 15–16 日 DeepSeek 对**免费 C 端网页与 App** 收紧规则——包括不再续接超过 7 天不活跃的历史长对话、单次输入上限收窄至约 4 万字，以及高频使用触发服务器繁忙额度提示，引发全网热议（开发者付费 API 按原独立计费与并发规则运行，不受此次 C 端限额波及）。同月 20 日财新英文报道，DeepSeek 完成约 1,000 亿至 1,055 亿元人民币（约 150 亿美元）新一轮外部融资，投后估值约 6,155 亿元，腾讯、宁德时代等及国资背景机构参与，为科创板上市铺路。

### 2026-11-16 阿里云正式发布多模态旗舰模型 Qwen4-Max

- 来源：https://www.alibabacloud.com/help/en/model-studio/qwen4-max ；https://qwenlm.github.io/qwen-code-docs/en/blog/updates/weekly-update-2026-11-19/ ；https://www.datacamp.com/blog/qwen4-max
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：阿里云通义千问团队于 11 月 11 日释出预览版后，于 11 月 16 日正式发布新一代旗舰 **Qwen4-Max**。该模型基于 2.4 万亿总参数（单 token 激活 71B）的新型混合 MoE 架构，结合多层上下文压缩与稀疏注意力机制，具备 100 万 token 上下文、原生文本/图像/视频多模态理解与默认开启的可调推理预算（支持 `low` / `high` / `xhigh` 或关闭），并同时兼容 OpenAI 与 Anthropic API 消息格式，已集成至百炼（Model Studio）与 Qwen Code。

### 2026-11-23 智谱（Z.ai）发布 Loop Transformer 旗舰 GLM-5.4（附「GLM-Nano」名称澄清）

- 来源：https://z.ai/blog/glm-5.4 ；https://huggingface.co/zai-org/GLM-ASR-Nano-2512
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：国际品牌升级为 Z.ai 并登陆港交所（HKEX: 2513）的智谱于 11 月 23 日发布旗舰模型 **GLM-5.4**。该模型采用创新的 Loop Transformer（循环层共享）架构，在 750B 级权重规模下通过多轮迭代推理逼近 2T–3T 参数级前沿模型的深度逻辑表现，支持 1M 上下文、原生图文视频多模态与面向视频/3D/游戏编排的「广义编码（Generalized Coding）」，首发落地 Z.ai Coding Plan 套餐并规划后续 API 与开源推进。**【名称澄清】**社区近期混用的「GLM-Nano」存在两层指向：智谱在 Hugging Face 正式开源的 1.5B 轻量级语音识别模型全称为 **`GLM-ASR-Nano-2512`**（单卡可跑，多项方言与低音量基准优于 Whisper V3）；而作为通用文本大模型的「GLM-Nano」仅在 KingBench 等模糊榜单还原猜测中流出，截至 2026-11-25 并无官方正式发布。

### 2026-10-23 / 2026-11-04 月之暗面发布 Kimi K3.1 Pro 并开源权重

- 来源：https://www.kimi.ai/blog/kimi-k3-1-pro
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：继 2026 年 7 月开源 2.8 万亿参数 MoE、1M 上下文与原生视觉的 Kimi K3 之后，月之暗面于 10 月 23–24 日在 Kimi 平台与 API 推出 **Kimi K3.1 Pro**（含 Highspeed 版本），并于 11 月初在 Hugging Face 开放完整开源权重。K3.1 Pro 重点强化了面向长程编程循环、工具调用与 Agent 工作流的深度强化学习后训练。

---

## 五、英伟达 Q3 FY27 财报与黄仁勋辞职/复职反转

### 2026-11-12 至 2026-11-23 【核实非谣言】黄仁勋因内部调查突发辞职、Q3 营收破千亿美元，11 天后获董事会全票复职

- 来源：https://nvidianews.nvidia.com/news/nvidia-announces-ceo-transition ；https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/ ；https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：这一看似极具标题党色彩的剧烈反转经英伟达官网三份正式公告交叉核实，**确为真实发生的重大财经事件**：（1）**11 月 12 日**，英伟达公告联合创始人黄仁勋（Jensen Huang）在董事会就个人关系展开内部调查后辞去总裁、CEO 及董事职务，由 CFO Colette Kress 出任临时 CEO、Harvey C. Jones 出任首任独立董事长，英伟达市值随后重挫逾万亿美元；（2）**11 月 17 日**，英伟达发布创纪录的 2027 财年 Q3 财报——单季营收高达 **1,158.4 亿美元**（同比暴增 103%、环比增 20%），数据中心营收 1,076 亿美元（受 Blackwell Ultra 与 Vera Rubin 早期出货拉动），Q4 营收指引达 1,300 亿美元（±3%）；但独立董事长在财报电话会上仍明确表态「无意恢复黄仁勋职务」；（3）**11 月 23 日**，戏剧性反转上演——在收到美国政府高层沟通意见（特朗普公开证实曾直接致电董事会表达支持）、科技产业界强力声援以及黄仁勋与董事会进一步坦诚磋商后，英伟达董事会全票通过决议，**立即恢复黄仁勋总裁、CEO 及董事职务**，消息公布后股价飙升逾 30%。

---

## 六、AI 辅助数学前沿：黎曼猜想与哥德巴赫猜想

### 2026-11-20 / 2026-11-21 Anthropic 数学家联合未发布版 Claude 公布黎曼猜想 Lean 4 形式化证明，【打假反转澄清】`anyGeometry` 质疑不构成逻辑漏洞

- 来源：https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ ；https://math.mit.edu/~drew/grh/ ；https://m.36kr.com/p/4082133433390211
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：11 月 20 日，Anthropic 数学家兼哈佛学者 **Levent Alpöge** 宣布借助未公开发布的前沿版 Claude，开源一套跨越 **1,700 万行代码、175,187 个文件** 的 Lean 4 形式化证明库，宣称证明古典黎曼猜想（RH）及狄利克雷 L 函数的广义黎曼猜想（GRH）。次日（11 月 21 日），Lean FRO 与 Mathlib Initiative 发布联合声明，随后 MIT 数学家 Andrew Sutherland 等人亦完成沙盒独立复现，确认该代码库仅依赖 Lean 标准公理（`propext`、`Classical.choice`、`Quot.sound`）、准确对应 Mathlib 中的黎曼猜想定式，并通过 Lean 官方内核与 `nanoda`、`con-leche`、`con-ron` 等多个独立内核检查器校验。**【打假反转澄清】**发布 48 小时内网络疯传「打假翻车」，指控源码中 `anyGeometry := fun _ _ _ => True` 靠恒真定义钻空子造假；形式化验证社区迅速辟谣指出，Lean 4 中 `True` 多用于类型检查占位，无法骗过严苛的证明内核把假命题编成真定理。截至 2026-11-25 的理性共识为：**并非骗局、机器内核已验证通过，但将 1,700 万行代码转化为人类可理解的数学论文并完成克雷研究所千禧大奖同行评议仍需漫长周期**。

### 2026-11-25 【现状澄清】哥德巴赫猜想截至 2026 年 11 月仍未被证明

- 来源：https://github.com/foolishair/Goldbach （开源 Lean 4 形式化进展仓库；经公开检索核实，截至 2026-11-25 无完整无条件证明发表）
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：受黎曼猜想 Lean 4 形式化突破的溢出效应影响，中文社区在 11 月下旬涌现不少围绕「哥德巴赫猜想是否已被 AI 攻克」的讨论与标题党视频。经核实，截至 2026 年 11 月 25 日，**强哥德巴赫猜想尚无任何获验证的完整证明**；学界与开源社区在 Lean 4 / Mathlib 上的实际进展集中在素数分布、弱哥德巴赫猜想陈述与哈代–利特尔伍德圆法引理等前置基础设施形式化，以及高上限数值计算验证。

---

## 七、AI Agent / Harness 工程化浪潮与 B 站 AI 创造公开赛

### 2026-H2 `AGENTS.md` 成行业通用规范，Linux 基金会成立 Agentic AI Foundation（AAIF）推动 Harness 工程化

- 来源：https://agents.md/ ；https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation ；https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox ；https://martinfowler.com/articles/harness-engineering.html
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：2026 年下半年，软件工程界对 AI 智能体的共识明确转向「**Agent = Model + Harness**（模型 + 外壳工程）」，重点从零散提示词调优转向构建可复用的前馈指令（`AGENTS.md`、`SKILL.md`）、确定性反馈传感器（测试/静态检查）、持久化状态工件与沙箱护栏。为打破工具间的指令文件割裂，Linux 基金会宣布成立中立开源组织 **Agentic AI Foundation（AAIF）**，首批托管 `AGENTS.md`、MCP 与开源框架 `goose`，随后进一步吸纳 **Agent Skills**、**Open Responses**、**OpenEnv** 与 **OpenSandbox** 等跨厂商开放标准项目。

### 2026-09 至 2026-10 B 站「AI 创造公开赛」首届收官并启动 220 万奖池第二赛季

- 来源：https://finance.sina.com.cn/stock/t/2026-10-24/doc-iniwhxpw2175556.shtml
- 授权：引用与链接，可公开
- 能否公开：能公开
- 内容：B 站主打「公开做产品，观众即用户（Build in Public）」的大型民间 AI 创新赛事「AI 创造公开赛」在 2026 年 6–9 月完成首届赛程，吸引超 3 万名创作者参赛（六成以上为非专业开发背景），最终 UP 主「W 博士与 AI 猫娘」凭借《猫娘计划 Project N.E.K.O.》独揽 100 万元一等奖。2026 年 10 月赛事正式启动第二赛季，总奖金池提升至 220 万元（冠军仍独享 100 万元），创新引入「AI 初筛 30 强 + 用户评审团投票」机制，并联合英伟达（RTX Spark 本地 AI 单元）与谷歌（Google Cloud 出海创新单元）开设专项赛道。

---

## 本表汇总三元组

- 来源：详见各条目所附官方公告、机构声明与权威媒体可访问链接（均于 `2026-11-25` 通过在线检索交叉核验）
- 授权：引用与链接，可公开
- 能否公开：能公开
