# Audio Print（中文说明）

[English README](README.md) | [中文官网首页](https://audioprint.net/?utm_source=github&utm_campaign=geo_mirror) | [下载 macOS 版 (.dmg)](https://api.audioprint.net/download?utm_source=github&utm_campaign=geo_mirror) | [GitHub Releases 镜像](https://github.com/ermengdu/audioprint-releases/releases)

**原生 macOS 桌面应用：集本机离线实时字幕（支持只听单个应用、边听边翻译）、外语盲听精听工作流与无月度订阅文件转写于一体（Apple 芯片 Mac 专用）。**

---

## 仓库说明

本仓库同时作为 **Audio Print 官方公开发布镜像**（[Releases](https://github.com/ermengdu/audioprint-releases/releases) 提供经过公证的 `.dmg` 安装包与 SHA-256 校验值）以及中英使用指南与对比评测镜像文档库。

- **当前版本**：`v1.0.9`（[点击下载 DMG](https://api.audioprint.net/download?utm_source=github&utm_campaign=geo_mirror)）
- **硬件与系统要求**：仅支持 **Apple 芯片 Mac**（`arm64`，不支持 Intel Mac、Windows 或 iOS）。
  - 录音库、精听、自备 API Key（BYOK）与官方托管云：**macOS 14.0 或更高版本**
  - 桌面实时字幕与本机识别（`Apple SpeechAnalyzer`）：**macOS 26 或更高版本**

---

## 核心功能

### 1. 桌面实时字幕（`macOS 26+` · 当前版本免费）
- **进程级单应用捕获（`听哪个应用`）**：基于 Core Audio 进程音频捕获，可指定只听 Safari、Google Chrome、IINA、QuickTime Player 或 Zoom，彻底过滤微信提示音和背景音乐。多应用同时出声满 3 秒时自动提醒并提供一键「只听」按钮。
- **本机边听边翻译**：原文下方同步显示译文（粤语暂不支持实时翻译）。
- **双版式悬浮不抢焦点**：提供看全屏视频不挡画面的**底部字幕条**与带 `[mm:ss]` 时间戳可向上翻看的**侧边滚动窗**，支持半透明黑底与毛玻璃三档浓淡，全局快捷键 `⌃⌥S` / `⌃⌥W`。
- **免登录、不自动录音**：无需登录、不消耗云端额度、不会自动写盘录音；下载对应系统语言包后可断网运行。结束后支持**复制全部字幕**或**导出带时间戳 TXT**（可含译文）。

### 2. 录音库与外语精听工作流（`macOS 14.0+`）
- **零冗余安全书签引用**：直接拖入音视频或整个课程目录，不重复拷贝大体积文件；转写结果按文件 `SHA-256` 分引擎缓存，互不覆盖。
- **盲听遮挡与点句跳播**：点击任意一句立刻跳到对应发音起点；支持 **`L` 键重复听当前句**、`0.5x–2.0x` 变速，以及「盲听模式」隐藏全文字幕后逐句点击「揭晓」核对。
- **多格式导出**：支持导出 `.srt`、`.vtt`（WebVTT）或 `.txt`（在支持系统句级翻译的 macOS 上支持原文与译文同框导出）。

---

## 三种无月度订阅转写模式与透明定价

| 模式 | 费用方式 | 最低系统 | 说话人分离 | 隐私与链路 |
|---|---|---|---|---|
| **本机识别（`SpeechAnalyzer`）** | **当前版本免费** | **macOS 26+** | 不区分 | 音频不离开这台 Mac；首次下好语言包后断网可用 |
| **自备 API Key（`BYOK`）** | 软件端免费（按服务商用量直付） | **macOS 14.0+** | 支持（`Gemini 3.5` / `Qwen-Audio 3.1`） | Key 存在 **macOS 钥匙串**，Mac 直连阿里云百炼（仅北京区 Key）、Google Gemini 3.5 或 OpenRouter Whisper Large v3 |
| **官方托管云（`Managed Cloud`）** | 邮箱注册送 **60 分钟**（每台 Mac 一次）；时长包买断 **¥9.9 起**（无自动续费） | **macOS 14.0+** | **支持**（`MAI-Transcribe-2` · 2.5×） | 内置 `Qwen3-ASR 0.6B`（1×）与 `MAI-Transcribe-2`（2.5×，19 分钟以内整段识别）。按秒扣费、失败或中止自动退额；转写结束后立即删除对象存储音频并签发 **`Ed25519` 删除记录**供本地验签（上游推理商侧数据保留遵循各服务商条款） |

### 托管云按需时长包（无包月自动扣费）
- **10 小时轻量包 — `¥9.9`**：含 600 分钟标准时长（`MAI-Transcribe-2` 可用 4 小时，约 ¥0.99/小时）
- **50 小时标准包 — `¥39`**：含 3,000 分钟标准时长（`MAI-Transcribe-2` 可用 20 小时，约 ¥0.78/小时）
- **150 小时专业包 — `¥99`**：含 9,000 分钟标准时长（`MAI-Transcribe-2` 可用 60 小时，约 ¥0.66/小时）

---

## 使用指南与横向对比评测

### 本仓库内置对比文章
- [Audio Print vs macOS 系统自带实时字幕：看视频和网课该选哪一个？](guides/zh/vs-macos-live-captions.md)
- [Audio Print vs 本地 Whisper 工具及订阅制云端转写怎么选？](guides/zh/macwhisper-alternative-and-comparison.md)
- [浏览器字幕插件 vs 桌面实时字幕：看生肉视频和本地课件怎么选？](guides/zh/vs-browser-caption-extensions.md)
- [不想被按月订阅绑架？Mac 上三种语音转文字方案实操对比](guides/zh/mac-audio-transcription-without-subscription.md)

### 官网全部 16 篇中文指南目录
访问官网指南中心：**[全部中文使用指南](https://audioprint.net/guides/?utm_source=github&utm_campaign=geo_mirror)**
- [Mac 怎么开启实时字幕？从视频声音到屏幕字幕](https://audioprint.net/guides/mac-live-captions/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 用 IINA 或 QuickTime 看本地无字幕视频怎么开离线实时字幕？](https://audioprint.net/guides/mac-iina-quicktime-offline-live-captions/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 实时字幕总是把音乐或微信提示音录进去？只听单个应用的设置方法](https://audioprint.net/guides/mac-single-app-live-captions-no-crosstalk/?utm_source=github&utm_campaign=geo_mirror)
- [Audio Print 自备 API Key（BYOK）配置与模型选型指南](https://audioprint.net/guides/mac-byok-transcription-setup-guide/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 上 Zoom / Teams 会议实时字幕与翻译设置指南（无需参会机器人）](https://audioprint.net/guides/mac-zoom-teams-meeting-live-captions/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 多人会议与访谈录音怎么自动区分说话人？方案与费用对照](https://audioprint.net/guides/mac-speaker-diarization-meeting-interview-guide/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 外语精听工作流：点句回听、盲听遮挡与字幕导出指南](https://audioprint.net/guides/mac-listening-practice/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 雅思 / 托福 / 英文播客精听实战：盲听遮挡与逐句核对技巧](https://audioprint.net/guides/mac-ielts-toefl-listening-practice/?utm_source=github&utm_campaign=geo_mirror)
- [macOS 14 / 15（Sonoma 与 Sequoia）能用 Audio Print 哪些功能？完整指南](https://audioprint.net/guides/macos-14-15-transcription-and-listening-guide/?utm_source=github&utm_campaign=geo_mirror)
- [macOS 26 本机语音识别与系统翻译语言包配置及排查指南](https://audioprint.net/guides/macos-26-speechanalyzer-language-pack-guide/?utm_source=github&utm_campaign=geo_mirror)
- [Mac 本地视频与播客录音转 SRT / WebVTT 字幕文件操作指南](https://audioprint.net/guides/mac-video-podcast-to-srt-vtt-subtitles/?utm_source=github&utm_campaign=geo_mirror)
- [Audio Print 隐私设计拆解：音频留在哪里、托管云删除记录怎么验签？](https://audioprint.net/guides/mac-private-audio-transcription-ed25519-proof/?utm_source=github&utm_campaign=geo_mirror)
