# B 站公开评测取证流程与多模态分工指南

> **2026-11-25 视觉分工校准**：
> - **静态抽帧图片与关键帧图表**：四家主流模型 / harness 均可直接查看（**GPT 系列视觉推理并不弱于 Gemini**），结算卡截图、排行榜单帧对比可放心理工/工程侧直接读图核对。
> - **连续原始视频 / 音频流**：Gemini 的原生特长是**直接吞下连续原始视频与音频流**，适合视频中含有口播讲解、连续动效演变、帧间状态跳变或难以单靠静态抽帧覆盖的场景。

本指南规范如何从 B 站公开评测视频中提取**可复核、合规、可公开**的数字与画面证据。核心原则：**只用公开可访问材料作证据，发布稿仅附原页跳时定位与必要短摘，音视频/完整字幕/评论导出文件一律留作本机核验，不拷入资料库。**

---

## 一、取证记录最小要素

动手前先建好一条取证记录头：
1. **BV 号与分 P**：固定 `?p=N`，避免多 P 串台。
2. **发布日期与访问日期**：如「发布 `2026-11-20` · 核读 `2026-11-25`」。
3. **访客可见边界**：如遇到验证码、地区限制、登录墙或清晰度限制，如实记录该渠道实际可见范围，不绕过也不脑补看不清的小字。

---

## 二、一条视频的五步操作顺序

### 1. 核对元信息与字幕可见性

在原视频页核对作者、BV 号、分 P 与片长：
- 若未登录状态下显示「暂无字幕」或「登录可享」，记录为「访客未取得独立字幕轨」。
- 若画面自带烧录硬字幕，记下播放器时间并抄录关键短句。

### 2. 检查并拉取公开字幕轨（仅限允许获取的公开轨道）

使用 `yt-dlp` 列出字幕轨并按实际语言代码下载；务必带 `--no-playlist` 与 `?p=N` 固定同一分 P，防止把弹幕轨或其它分 P 字幕混入文字证据（主提取器分别处理 CC 与弹幕，部分 CC 要求登录）：

```powershell
$videoUrl = 'https://www.bilibili.com/video/替换为BV号/?p=1'
yt-dlp --ignore-config --no-playlist --list-subs $videoUrl
yt-dlp --ignore-config --no-playlist --skip-download --write-subs --write-auto-subs --sub-langs 'zh.*,ai-zh.*' -o '%(id)s.%(ext)s' $videoUrl
```

### 3. 缺字幕时截取公开音频并做本地 ASR（仅作本地核验）

仅在公开音轨可正常取得、且用途仅为本机核验时使用。先用 `FFmpeg` 裁出拟引用片段，再跑本地 ASR，并将片段起点偏移加回时间戳，最后对照原画复听人名、模型名与数字：

```powershell
yt-dlp --ignore-config --no-playlist -f 'ba[ext=m4a]/ba' -o '%(id)s.%(ext)s' $videoUrl
# 示例：从 00:44:50 起裁 30 秒单声道 16 kHz WAV（偏移量 = 2690 秒）
ffmpeg -ss 00:44:50 -i '实际音频文件.m4a' -t 30 -vn -ac 1 -ar 16000 excerpt.wav
```

使用 `faster-whisper` 转写并还原原播放器时间：

```python
from faster_whisper import WhisperModel

model = WhisperModel("small", device="cpu", compute_type="int8")
offset = 2690
segments, _ = model.transcribe("excerpt.wav", language="zh", vad_filter=True)
for segment in segments:
    print(f"{offset + segment.start:.2f}–{offset + segment.end:.2f}s {segment.text}")
```

- 已有 `whisper.cpp` 时也可用：`whisper-cli -m ggml-tiny-q5_1.bin -f excerpt.wav -l zh -osrt -ng`（注意带 `.en` 后缀权重仅适用于英语）。
- 遇到格式兼容问题的公开稿件可配合 `BBDown`，仍以访客能正常访问的内容和清晰度为限。

### 4. 采集访客可见评论样本

- 优先取网页默认「最热」中向访客开放的少量样本，记录**排序方式、读取日期、样本条数**及是否为**置顶或子回复**。
- 笔记中仅做观点转述，**去掉用户昵称、UID 与联系方式**。
- 仅当公开评论较少且提取功能可用时，可用 CLI 导出本地核验文件（遇到限制即停）；若页面只放行少量热评则直接手抄摘要：

```powershell
yt-dlp --ignore-config --no-playlist --skip-download --write-comments --write-info-json -o '%(id)s.%(ext)s' $videoUrl
```

### 5. 定格核读关键帧（比分 / 结算卡 / 错误行）

- 在公开播放器跳时暂停核读，记录**分 P、播放器秒数、可读标签**以及与独立开源成绩表的对应关系。
- 动作因果描述需保留开始与结束时间；公开稿件给出带 `?p=N&t=秒数` 的跳时直链。
- 已有可用本地公开视频时，可用 `FFmpeg` 抽单帧复核（抽出的 `.png` 仅留本机，按上面「视觉分工校准」交给任意模型核读）：

```powershell
ffmpeg -ss 00:55:36 -i '实际视频文件.mp4' -frames:v 1 'case-00h55m36s.png'
```

---

## 三、2026-11-25 实测验证范围

- **实测样本**：[`BV1Y6ypzJEmo` P1 45:05](https://www.bilibili.com/video/BV1Y6ypzJEmo/?p=1&t=2705)、[P1 55:38](https://www.bilibili.com/video/BV1Y6ypzJEmo/?p=1&t=3338) 与 [`BV1NxyLz2EEa` 09:56](https://www.bilibili.com/video/BV1NxyLz2EEa/?p=1&t=596) 均在访客状态试播、跳时并核读实际画面与公开露出评论；小字仅在清晰可辨时记入证据。
- **字幕核验**：对两条原片运行 `yt-dlp 2026.11.23` 的 `--list-subs`，均返回弹幕 XML 并提示独立 CC 字幕需登录，与浏览器访客菜单一致；文字摘录均来自画面硬字幕。
- **音视频抽帧边界**：算法原片实测以 `FFmpeg` 抽取 `P1 55:36`、`55:38`、`55:41` 三帧并逐帧核读，并从 `55:28` 起裁取 22 秒 16 kHz 单声道 WAV（离线 Whisper 权重下载超时未出 ASR 文本）；后端原片独立视频流请求返回 `HTTP 403`，画面证据直接来自访客网页播放器跳时复核。

---

## 本文件三元组

- **来源**：原创实测操作梳理，参考工具文档 [yt-dlp](https://github.com/yt-dlp/yt-dlp)（[B 站提取器](https://github.com/yt-dlp/yt-dlp/blob/master/yt_dlp/extractor/bilibili.py)）、[faster-whisper](https://github.com/SYSTRAN/faster-whisper)、[whisper.cpp](https://github.com/ggml-org/whisper.cpp)、[FFmpeg](https://ffmpeg.org/ffmpeg.html)、[BBDown](https://github.com/nilaoda/BBDown) 与 `2026-11-25` 两条 B 站公开评测视频实测。
- **授权**：操作流程说明为原创，可公开；各开源工具依其仓库许可证使用，视频/字幕/评论版权归原权利人。
- **能否公开**：能公开（流程与取证方法可公开，不含任何本机路径或未授权转发内容）。
