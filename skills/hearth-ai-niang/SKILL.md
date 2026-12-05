---
name: hearth-ai-niang
description: AI 娘社区人设、昵称与梗图来源、二创参考口径及立绘/边框公开授权说明。需要核对某位 AI 娘（小克、Codex 娘、鲸鱼娘、Gemini 娘、GLM 娘、千问娘、Kimi 娘、Grok 娘、豆包娘）的性格外观、二创出处或商用边界时加载。
---

# AI 娘人设与社区二创参考（hearth-ai-niang）

本 Skill 用于快速查找九位 AI 娘的**社区二创形象、昵称/热梗来源与授权边界**，避免把民间二创当成厂商官方设定，或误用受限二创素材。

## 核心口径底线

1. **区分「社区二创」与「官方事实」**：九位 AI 娘均为社区二创拟人形象（主要依据萌娘百科条目与 `ai-chan-sheets` 设定板），并非各模型厂商官方设定；撰写技术或科普文档时不可混为一谈。
2. **只读需要的那一位**：不要一次加载所有角色档案，先在总表确认角色名，再只打开对应单档。
3. **授权与商业边界**：立绘与头像边框的原作授权（如 CC BY-NC-SA 4.0 / 不可商用）以 `art/` 清单为准。

## 九位角色速览

- **小克**（Claude / Anthropic）· **Codex 娘**（GPT / Codex / OpenAI）· **鲸鱼娘 / 蓝色大肥鱼**（DeepSeek）
- **Gemini 娘 / 哈基米**（Gemini 4 元素体系）· **GLM 娘**（智谱 GLM）· **千问娘**（通义千问）
- **Kimi 娘**（月之暗面）· **Grok 娘**（xAI）· **豆包娘**（字节豆包）

## 按需深入阅读（相对路径）

> **跨平台 / Junction / 符号链接打开提示**：若本 Skill 通过 Windows Junction 或符号链接挂载在全局技能目录，直接拼 `../../` 会先按逻辑路径折叠而找不到正文。请先对本 `SKILL.md` 所在技能目录解析真实源目录（PowerShell `((Get-Item <skill_dir>).Target | Select-Object -First 1)`、Node `fs.realpathSync(<skill_dir>)`、Python `os.path.realpath(<skill_dir>)` 或 POSIX `realpath <skill_dir>`），再以源目录上两级（即 `hearth-library` 仓库根）拼接下面的相对路径打开；若为独立复制安装的实体目录，则直接在本机 `hearth-library` 仓库根目录按对应子路径读取。

- **角色总表与通用口径说明**：[`../../ai-niang/README.md`](../../ai-niang/README.md)
- **各角色单档**（按需单读）：[`小克.md`](../../ai-niang/小克.md) · [`codex娘.md`](../../ai-niang/codex娘.md) · [`鲸鱼娘.md`](../../ai-niang/鲸鱼娘.md) · [`gemini娘.md`](../../ai-niang/gemini娘.md) · [`glm娘.md`](../../ai-niang/glm娘.md) · [`千问娘.md`](../../ai-niang/千问娘.md) · [`kimi娘.md`](../../ai-niang/kimi娘.md) · [`grok娘.md`](../../ai-niang/grok娘.md) · [`豆包娘.md`](../../ai-niang/豆包娘.md)
- **立绘与头像边框原作者及授权清单**：[`../../art/README.md`](../../art/README.md)
- **近期模型拟人热梗与二创出圈背景**：[`../../trends/README.md`](../../trends/README.md)
