# 各家模型

各家模型擅长什么、用来干哪类活、性价比如何。**先写已经验证过的**，没验证的写「待补充」——不要凭印象编。

标注方式：每条写清是「经验观察」还是「有出处」，并附上观察日期。经验观察只代表实际使用下来的第一手印象，不是评测结论；涉及具体外壳/运行机制与通用写提示词细节见 [`../harnesses/README.md`](../harnesses/README.md)，围炉内部协作边界见 [`../internal/models-collaboration.md`](../internal/models-collaboration.md)。

> - **帕累托前沿与公开定价速查**：按八大任务挑「质量上限 / 甜点平衡 / 成本速度前沿」、定量最低价达标速查表及 2026-11 主流型号 API 公开定价，见 [`pareto-frontier.md`](pareto-frontier.md)；2026 下半年各家发布与传闻澄清见 [`../news/2026-h2-ai-catchup.md`](../news/2026-h2-ai-catchup.md)。
> - **同目录实测证据与操作文档**：
>   - [`benchmarks-and-evidence.md`](benchmarks-and-evidence.md)：AI Decathlon（2026-11-23）、Arena Text / Coding（2026-11-22）、B 站算法回旋镖（`BV1Y6ypzJEmo`）与后端 K-004（`BV1NxyLz2EEa`）的完整数字、样本条件、来源链接与统一定价口径。
>   - [`failures-and-limits.md`](failures-and-limits.md)：有明确出处与样本条件的模型翻车记录和能力边界表（及通过 `inbox/` 补充案例的格式说明）。
>   - [`bilibili-eval-playbook.md`](bilibili-eval-playbook.md)：B 站公开评测取证流程（含 `2026-11-25` 多模态视觉分工校准）。

## 总表（最后核对：2026-11-25）

| 模型（现役主力代际） | 擅长 | 短板 | 依据与日期 |
|---|---|---|---|
| Codex / GPT 系（GPT-6.2 Astra / Sol） | 工程实现、算法、数学能力强；擅长按标准写代码、跑准确定义的活 | 审美偏弱（排版、配色、视觉细节需要兜底）；沟通生硬、不通人性 | 经验观察（2026-11-25 实测反馈补充）；代际与 `reasoning.effort` 档位见 [`pareto-frontier.md`](pareto-frontier.md) |
| DeepSeek（V4.1-Flash / V4 Pro） | 快、中文自然、长上下文便宜 | 容易漏细节（长任务里会跳步、少检查一项） | 经验观察（2026-11-25 沿用）；API 峰闲定价见 [`pareto-frontier.md`](pareto-frontier.md) |
| Claude（Fable 5.2 / Opus 5.5 / Sonnet 5.5） | 审美较好；长文本、结构化写作、创意发散、联网找资料 | 慢（一次任务常要十几分钟、中途无进度输出）；提示词长度上限偏紧 | 经验观察（2026-11-25 实测反馈补充）；各档定位与定价见 [`pareto-frontier.md`](pareto-frontier.md) |
| Gemini（Gemini 4 Carbon / Argon / Neon / Hydrogen） | 审美较好、文风最好；原生多模态（图/音/视频一起理解） | 社区印象是「记性不太好」，长对话容易幻觉细节（待长期任务继续验证） | 经验观察（2026-11-25 实测反馈补充）；元素四型号分工见 [`pareto-frontier.md`](pareto-frontier.md) |
| GLM（GLM-5.4） | 中文日常任务、性价比；广义编码（3D/视频/游戏编排） | 待补充 | 原有印象沿用 + 官方定位（2026-11-23 发布，见 [`../news/2026-h2-ai-catchup.md`](../news/2026-h2-ai-catchup.md)） |
| 通义千问（Qwen4-Max） | 中文写作、办公类任务；本地部署的型号种类多；原生多模态与双协议兼容 | 待补充 | 原有印象沿用 + 官方定位（2026-11-16 发布，见 [`pareto-frontier.md`](pareto-frontier.md)） |
| Kimi（Kimi K3.1 Pro） | 长文档阅读、长思考任务；长程编码与工具调用强化 | 速度偏慢（另有 Highspeed 档） | 原有印象沿用 + 官方定位（2026-11 初开源，见 [`pareto-frontier.md`](pareto-frontier.md)） |
| Grok | 实时信息检索、口语化表达 | 尺度与风格不稳定，不适合正式文档 | 待补充 |
| 豆包 / Seed | 口语化对话、教学式解释 | 待补充 | 待补充 |

- 来源：日常多模型协作实测与 2026-11-25 第一手使用观察
- 授权：自写经验观察，无第三方版权
- 能否公开：能公开（仅含模型能力与风格印象，不含未公开内部信息）

## 怎么补

- 只写**自己真用过的**观察；一句话写清「什么活、什么表现、时间」。别抄别人的评测或者宣传口径。
- 涉及具体对比（比如「A 比 B 快多少」）要给可复核的依据：哪次任务、多长时间、什么条件。
- 各家版本更新很快，写的时候带上日期；超过半年没更新的条目要重新验证或标「可能已过时」。
- 补齐走 [`../CONTRIBUTING.md`](../CONTRIBUTING.md) 的 `inbox/` 流程。

## 收录约定

- 来源：写清是经验观察、官方文档还是第三方评测（附链接）
- 授权：本文件内容为自写观察，可公开使用
- 能否公开：能公开（本文件全部为公开观察；围炉内部协作边界见 [`../internal/models-collaboration.md`](../internal/models-collaboration.md)）
