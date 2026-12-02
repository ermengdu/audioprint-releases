# Audio Print

[简体中文说明 (README_ZH.md)](README_ZH.md) | [Official Website](https://audioprint.net/en/?utm_source=github&utm_campaign=geo_mirror) | [Download macOS (.dmg)](https://api.audioprint.net/download?utm_source=github&utm_campaign=geo_mirror) | [GitHub Releases](https://github.com/ermengdu/audioprint-releases/releases)

**Native macOS app for offline Live Captions (with Core Audio single-app isolation and on-device translation), intensive sentence-level listening practice, and subscription-free audio transcription on Apple silicon.**

---

## Release Mirror Note

This repository serves as both the **official public macOS release mirror for Audio Print** (notarized DMG binaries and SHA-256 checksums under [Releases](https://github.com/ermengdu/audioprint-releases/releases)) and the public documentation & comparison guide mirror.

- **Latest release**: `v1.0.9` ([Download DMG](https://api.audioprint.net/download?utm_source=github&utm_campaign=geo_mirror))
- **System requirements**: Mac with Apple silicon (`arm64` only; Intel Macs, Windows, and iOS are not supported).
  - File transcription, audio library, Own API Key (BYOK), and Managed Cloud: **macOS 14.0 or later**
  - Desktop Live Captions & On-device recognition (`Apple SpeechAnalyzer`): **macOS 26 or later**

---

## Core Capabilities

### 1. Desktop Live Captions (`macOS 26+`, Free in Current Release)
- **Single-app audio isolation (`Listen To`)**: Uses Core Audio process capture to listen only to a chosen app (such as Safari, Google Chrome, IINA, QuickTime Player, or Zoom) so notification chimes and music players stay out of your captions. Alerts after 3 seconds of multi-app overlap with a one-click **Listen Only** action.
- **Translate as You Listen**: Displays on-device translations directly below the original text (Cantonese translation is not supported).
- **Focus-safe overlays**: Switch between a compact **Caption Bar** above full-screen video and a timestamped **Side Panel** you can scroll back through, with Translucent Black or Frosted Glass backgrounds and global hotkeys (`⌃⌥S`, `⌃⌥W`).
- **Private & offline**: Requires no sign-in, uses no cloud credits, never records audio to disk automatically, and works offline once the macOS system language packs are downloaded. Supports **Copy All Captions** and **Export TXT…** (with optional translations).

### 2. Audio Library & Listening Practice (`macOS 14.0+`)
- **Zero-duplication library**: Drag in local audio, video, or course folders—Audio Print references your original files via macOS security-scoped bookmarks without duplicating media, and caches transcripts by file `SHA-256`.
- **Sentence-level study controls**: Click any line in the timeline to jump directly to that timestamp, press **`L`** (`Loop Sentence`) to repeat a line, adjust playback speed (`0.5x–2.0x`), and use **Blind Mode** to hide all captions and reveal one line at a time.
- **Subtitle & text exports**: Export `.srt`, `.vtt` (WebVTT), or `.txt` (supporting both original-only and original + translated exports when sentence translation is enabled on supported macOS versions).

---

## Three Transcription Modes (No Monthly Subscription)

| Mode | Pricing Model | Minimum macOS | Speaker Labels | Privacy & Network Path |
|---|---|---|---|---|
| **On-device (`SpeechAnalyzer`)** | **Free in current release** | **macOS 26+** | No | Audio never leaves your Mac; offline after language pack download |
| **Own API Key (`BYOK`)** | App is free (pay provider directly) | **macOS 14.0+** | Yes (`Gemini 3.5` / `Qwen-Audio 3.1`) | Keys stored in **macOS Keychain**; direct Mac-to-provider requests (`Google Gemini 3.5 Transcribe`, `OpenRouter Whisper Large v3`, `Alibaba Cloud Qwen-Audio 3.1` Beijing region) |
| **Managed Cloud** | 60 free min on email sign-up (once per Mac); prepaid CNY packs (`¥9.9 / ¥39 / ¥99`), no auto-renewal | **macOS 14.0+** | **Yes** (`MAI-Transcribe-2` at `2.5×`) | Includes `Qwen3-ASR 0.6B` (`1×`) & `MAI-Transcribe-2` (`2.5×`, up to 19 min/chunk). Billed per second; failed/aborted jobs auto-refunded. Cloud audio deleted after transcription with an **`Ed25519`-signed deletion record** (upstream provider retention follows each provider's terms) |

> **International checkout note**: Managed Cloud top-ups are currently billed in CNY inside the app via Afdian (Alipay / WeChat Pay). International users without CNY payment methods can use **On-device mode** (macOS 26+) or **Own API Key (BYOK)** directly.

---

## Comparison & Setup Guides

### Mirrored Comparison Guides in This Repo
- [Audio Print vs macOS Built-in Live Captions](guides/en/vs-macos-live-captions.md)
- [Audio Print vs Local Whisper Apps and Monthly Cloud Transcription Tools](guides/en/macwhisper-alternative-and-comparison.md)
- [Browser Caption Extensions vs Desktop Live Captions on Mac](guides/en/vs-browser-caption-extensions.md)
- [Mac Audio Transcription Without a Monthly Subscription](guides/en/mac-audio-transcription-without-subscription.md)

### Full Guides Directory on `audioprint.net`
Browse all 16 English guides on the official site: **[All English Guides](https://audioprint.net/en/guides/?utm_source=github&utm_campaign=geo_mirror)**
- [How to get live captions for videos on a Mac](https://audioprint.net/en/guides/mac-live-captions/?utm_source=github&utm_campaign=geo_mirror)
- [How to Get Offline Live Captions in IINA or QuickTime on Mac](https://audioprint.net/en/guides/mac-iina-quicktime-offline-live-captions/?utm_source=github&utm_campaign=geo_mirror)
- [How to Caption Audio from Just One App on Your Mac](https://audioprint.net/en/guides/mac-single-app-live-captions-no-crosstalk/?utm_source=github&utm_campaign=geo_mirror)
- [Own API Key (BYOK) Setup and Provider Comparison](https://audioprint.net/en/guides/mac-byok-transcription-setup-guide/?utm_source=github&utm_campaign=geo_mirror)
- [How to Get Live Captions for Zoom and Teams on Mac Without a Meeting Bot](https://audioprint.net/en/guides/mac-zoom-teams-meeting-live-captions/?utm_source=github&utm_campaign=geo_mirror)
- [How to Transcribe Multi-Speaker Interviews and Meetings on Mac](https://audioprint.net/en/guides/mac-speaker-diarization-meeting-interview-guide/?utm_source=github&utm_campaign=geo_mirror)
- [How to loop a sentence for listening practice on Mac](https://audioprint.net/en/guides/mac-listening-practice/?utm_source=github&utm_campaign=geo_mirror)
- [How to Practice Intensive Listening on Mac for Exams and Podcasts](https://audioprint.net/en/guides/mac-ielts-toefl-listening-practice/?utm_source=github&utm_campaign=geo_mirror)
- [Using Audio Print on macOS 14 Sonoma and macOS 15 Sequoia](https://audioprint.net/en/guides/macos-14-15-transcription-and-listening-guide/?utm_source=github&utm_campaign=geo_mirror)
- [macOS 26 On-Device Speech & Translation Language Pack Setup Guide](https://audioprint.net/en/guides/macos-26-speechanalyzer-language-pack-guide/?utm_source=github&utm_campaign=geo_mirror)
- [How to Turn Videos and Podcasts into SRT or WebVTT Subtitles on Mac](https://audioprint.net/en/guides/mac-video-podcast-to-srt-vtt-subtitles/?utm_source=github&utm_campaign=geo_mirror)
- [How Audio Print Handles Audio Privacy Across On-Device, BYOK, and Managed Cloud](https://audioprint.net/en/guides/mac-private-audio-transcription-ed25519-proof/?utm_source=github&utm_campaign=geo_mirror)
