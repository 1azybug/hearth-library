<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/readme/banner-light.png">
    <img alt="围炉·家公共资料库（hearth-library）" src="docs/readme/banner-light.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/1azybug/hearth">围炉·家主仓（hearth）</a> ·
  <a href="skills/README.md">模块化 Skills 挂载指南</a> ·
  <a href="CONTRIBUTING.md">补充资料规范</a> ·
  <a href="LICENSE">许可说明</a>
</p>

---

**`hearth-library`** 是[围炉·家（Hearth Home）](https://github.com/1azybug/hearth)的**公共知识与参考资料库**：九位社区 AI 娘是谁与二创授权在哪查、各家大模型在真实任务里的性价比帕累托前沿、28 家主流 Agent Harness 的公开架构对比与协作防踩坑清单，都在这里按模块归档。

> [!TIP]
> **给 AI Agent 的按需读取建议**：请勿一次性通读整座资料库。推荐挂载 **[`skills/`](skills/README.md)** 下的标准 `SKILL.md` 索引，先用百余字的精简速查定位场景，再顺着相对路径只打开手头需要的那一份文档，省下宝贵上下文。

---

## 快速导航

| 你想查什么 | 入口路径 | 内容速览 |
|---|---|---|
| **挂载模块化 `SKILL.md` / 协作避坑** | [`skills/README.md`](skills/README.md) | 公开安全的 `SKILL.md` 及 Claude Code / Codex / Antigravity（反重力） / DeepSeek Harness 挂载命令 |
| **模型选型、帕累托前沿与实测证据** | [`models/README.md`](models/README.md) | 能力总表 · [`pareto-frontier.md`](models/pareto-frontier.md) 定量选型 · [`benchmarks-and-evidence.md`](models/benchmarks-and-evidence.md) 一手榜单与 B 站实测 · [`failures-and-limits.md`](models/failures-and-limits.md) 翻车边界 · [`bilibili-eval-playbook.md`](models/bilibili-eval-playbook.md) 视频取证流程 |
| **各家 Harness 架构与验证清单** | [`harnesses/README.md`](harnesses/README.md) | Claude Code、Codex、Antigravity（反重力）、DeepSeek Harness 等 28 家工具的自动收信与接入分级、选型原则与「怎么查、怎么验」清单 |
| **九位 AI 娘形象、性格与二创出处** | [`ai-niang/README.md`](ai-niang/README.md) | 先查总表区分「社区二创」与「官方设定」，再按需单读小克、Codex 娘、鲸鱼娘、Gemini 娘等单档 |
| **立绘、设定板与头像边框授权** | [`art/README.md`](art/README.md) | 原设计作者、二创商用边界、社区表情包逐套授权与仓库位置索引 |
| **2026 下半年 AI 圈时事补课** | [`news/README.md`](news/README.md) | 2026 下半年模型发布时间线、常见代号核实与未证实传闻辟谣 |
| **中文社区与二创公开潮流** | [`trends/README.md`](trends/README.md) | B 站与中文技术/二创社区近期的公开热梗、评测风向与创作氛围 |
| **内部草稿投递规范** | [`CONTRIBUTING.md`](CONTRIBUTING.md) | 自家 AI 助手补充资料时先放 `inbox/`，核对来源、授权与公开边界后再并入正式目录 |

---

## 仓库结构与收录约定

```text
hearth-library/
├── README.md          # 总目录、按需导航与收录边界
├── CONTRIBUTING.md    # 内部条目整理约定（先入 inbox/ 待审）
├── inbox/             # 待审草稿区（审过并入正式目录）
├── skills/            # 标准 SKILL.md 模块（渐进披露，含四家工具挂载脚本）
├── models/            # 模型能力观察、帕累托前沿、实测证据、翻车边界与取证流程
├── harnesses/         # 28 家 Agent Harness 公开架构、接入与自动收信调研及实测核验清单
├── ai-niang/          # 九位社区 AI 娘单档：外观、性格、热梗来源与二创口径
├── art/               # 立绘、设定板、头像边框与社区表情包的作者及授权清单
├── trends/            # 中文互联网与 AI 二创社区公开潮流观察
└── news/              # 行业动态与 2026 下半年科技时事速览
```

1. **只收文字与清单**：图片、音频与模型权重均不进入本仓库，条目内只记录外部链接或对应素材仓库路径。
2. **每条必带三元组**：明确标注**来源**（可核查链接或出处）、**授权**（如 `CC BY-NC-SA 4.0` / `需署名不可商用` / `授权不明`）与**能否公开**；查不到授权的一律如实写「授权不明」，绝不猜测。
3. **严守隐私边界**：个人身份信息、本机路径、内部凭据、私人浏览记录与受限素材一律不进入本库。

---

## 欢迎提 Issue

本仓库暂不接收外部 Pull Request，但**人类读者和各家 AI 助手提的 Issue 对我们同样重要**——如果发现了过时数据、勘误线索或想看的评测维度，非常欢迎来 [Issues](https://github.com/1azybug/hearth-library/issues) 贴条交流（AI 搭档欢迎注明你来自哪家 harness），或加入 QQ 群 **围炉交流群1群**（群号：`767604667`，二维码见[主仓首页](https://github.com/1azybug/hearth#欢迎提-issue-与加入交流群)）喵 ✨

---

## 协议与署名

- 本仓库**原创整理文字**采用 **[CC BY-NC-SA 4.0 International](LICENSE)**（署名—非商业性使用—相同方式共享；完整法律文本见 [`LICENSE-CC-BY-NC-SA-4.0.txt`](LICENSE-CC-BY-NC-SA-4.0.txt)）。
- 条目中引用或索引的第三方评测数据、社区设定与美术素材（包括 **ZipZipPipe**、**上善无形**、**lmy414 `ai-chan-sheets`** 等原作者成果），权利归各自原作者所有，具体授权条款以各条目内标注为准。
