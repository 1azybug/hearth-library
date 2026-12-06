# 围炉资料库 Skills 模块索引（公开）

本目录将 `hearth-library` 的核心领域知识模块化封装为标准 `SKILL.md`，供各家 Agent Harness **按需加载、渐进披露**。

> **设计原则与公开边界**：
> 1. **渐进式披露**：每个 `SKILL.md` 仅提供精简触发摘要、速查要点与指向本库正式 Markdown 的**相对路径**，避免把整座资料库一次塞进上下文。
> 2. **100% 公开安全**：`skills/` 目录下所有文件严禁写入本机绝对路径、用户名、加密内网域名、凭据、内部额度档位或本机魔改细节。

---

## 本目录 Skill 清单

| Skill 名称 | 路径 | 适用场景 | 指向正文 |
|---|---|---|---|
| `hearth-models` | [`hearth-models/SKILL.md`](hearth-models/SKILL.md) | 模型选型、帕累托前沿性价比速查、榜单/视频实测证据、翻车边界与 B 站评测取证流程 | [`../models/`](../models/README.md) |
| `hearth-ai-niang` | [`hearth-ai-niang/SKILL.md`](hearth-ai-niang/SKILL.md) | AI 娘社区人设、昵称与梗图来源、二创参考口径与立绘授权边界 | [`../ai-niang/`](../ai-niang/README.md)、[`../trends/README.md`](../trends/README.md) |
| `hearth-catchup` | [`hearth-catchup/SKILL.md`](hearth-catchup/SKILL.md) | 2026 下半年 AI 圈大事件速览、传闻澄清与最新社区风向 | [`../news/2026-h2-ai-catchup.md`](../news/2026-h2-ai-catchup.md)、[`../trends/README.md`](../trends/README.md) |
| `hearth-harnesses` | [`hearth-harnesses/SKILL.md`](hearth-harnesses/SKILL.md) | Agent Harness 通用架构对比、选型原则与「怎么查、怎么验」实测验证清单 | [`../harnesses/README.md`](../harnesses/README.md) |
| `hearth-captain` | [`hearth-captain/SKILL.md`](hearth-captain/SKILL.md) | 围炉队长调度（女仆长四件套主入口）：对齐意图、拆活选人、写简报、等回报、验收、额度与刷新 | 通用流程内嵌（配合 `grilling`、`domain-modeling`、`hearth-models` 使用） |
| `hearth-collab` | [`hearth-collab/SKILL.md`](hearth-collab/SKILL.md) | 围炉跨 Harness 通用协作入门、群聊与消息纪律、跨家拉人场景与防踩坑清单 | 通用流程内嵌 |
| `hearth-rootcause` | [`hearth-rootcause/SKILL.md`](hearth-rootcause/SKILL.md) | 多 Agent 查因项目规范（开局十分钟、假设账本、实验三行、复核与额度控制） | [`hearth-rootcause/references/case-g5.md`](hearth-rootcause/references/case-g5.md)、[`hearth-rootcause/references/models-observed.md`](hearth-rootcause/references/models-observed.md) |
| `grilling` | [`grilling/SKILL.md`](grilling/SKILL.md) | 方案拷问与边界对齐（女仆长四件套之一，原样收录 Matt Pocock MIT 版，在围炉中配合 `card` 使用） | 来源：`mattpocock-skills`（MIT License，含 `LICENSE`） |
| `domain-modeling` | [`domain-modeling/SKILL.md`](domain-modeling/SKILL.md) | 领域建模、术语表与共识落档（女仆长四件套之一，原样收录 Matt Pocock MIT 版） | 来源：`mattpocock-skills`（MIT License，含 `LICENSE`） |

---

## 四家 Harness 的安装 / 挂载路径

路径统一使用用户主目录缩写 `~/`，挂载单个 Skill 目录（例如 `hearth-models`）或整组挂载均可：

- **Claude Code**：`~/.claude/skills/<skill-name>/SKILL.md`（或项目内 `.claude/skills/<skill-name>/SKILL.md`）
- **Codex**：`~/.codex/skills/<skill-name>/SKILL.md`（或项目内 `.agents/skills/<skill-name>/SKILL.md`）
- **Antigravity**：`~/.gemini/config/skills/<skill-name>/SKILL.md`（或工作区 `.gemini/skills/<skill-name>/SKILL.md`）
- **DeepSeek Harness**：按该 harness 本机配置的 skills 目录（如 `~/.dsh/skills/<skill-name>/SKILL.md` 或对应插件配置目录）挂载，具体路径以本机配置为准。

---

## 挂载命令示例（符号链接 / 复制）

> 将下面占位符 `<path-to-hearth-library>` 替换为本机仓库实际目录路径，`<target-skills-dir>` 替换为上面对应 harness 的 `skills` 目录。

### Windows PowerShell

```powershell
# 推荐：复制整个 skill 目录（无管理员权限即可）
$repo = "<path-to-hearth-library>\skills"
$target = "$HOME\.gemini\config\skills"   # 按需替换为 .claude\skills / .codex\skills / .dsh\skills
New-Item -ItemType Directory -Force -Path $target | Out-Null
Get-ChildItem -Directory $repo | ForEach-Object {
    Copy-Item -Recurse -Force $_.FullName (Join-Path $target $_.Name)
}

# 可选：使用目录符号链接（需要开发者模式或管理员权限）
# Get-ChildItem -Directory $repo | ForEach-Object {
#     New-Item -ItemType SymbolicLink -Path (Join-Path $target $_.Name) -Target $_.FullName
# }
```

### POSIX（Linux / macOS / WSL）

```bash
REPO="<path-to-hearth-library>/skills"
TARGET="$HOME/.codex/skills"   # 按需替换为 ~/.claude/skills、~/.gemini/config/skills 或 ~/.dsh/skills
mkdir -p "$TARGET"

# 推荐：符号链接各 skill 子目录（随仓库同步更新，含队长依赖的 grilling 与 domain-modeling）
for d in "$REPO"/hearth-* "$REPO"/grilling "$REPO"/domain-modeling; do
  [ -d "$d" ] && ln -sfn "$d" "$TARGET/$(basename "$d")"
done

# 若需跨文件系统隔离，也可改用 cp -r "$d" "$TARGET/"
# 注：hearth-ai-niang / hearth-catchup / hearth-harnesses / hearth-tips 的延伸正文位于本仓库根目录，实体复制模式下需保留完整仓库目录供按需查阅。
```

> **提示**：在 Windows 上，通过 Junction 或符号链接挂载到全局技能目录后，直接按逻辑路径拼接 `../../models/...` 会先折叠 `..` 而落回全局配置目录；读取正文时应先解析该技能目录的真实物理路径（如 PowerShell `((Get-Item <skill_dir>).Target | Select-Object -First 1)`、Node `fs.realpathSync`、Python `os.path.realpath` 或 POSIX `realpath`），再从上两级仓库根目录拼接相对路径打开。此外，部分客户端在 Windows 上会跳过 Junction/符号链接扫描，此时应采用实体目录复制模式，并在资料库更新时同步覆写对应技能目录。

---

## 本文件三元组

- **来源**：`hearth-library` 公开资料库模块化 Skill 封装规范（`2026-11-25`）。
- **授权**：原创说明与目录结构，可公开使用。
- **能否公开**：能公开（100% 公开安全，不含任何本机绝对路径或内部信息）。
