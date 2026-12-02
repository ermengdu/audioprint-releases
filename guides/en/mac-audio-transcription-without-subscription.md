# Mac Audio Transcription Without a Monthly Subscription

[← Back to README](../../README.md) | [Read on audioprint.net](https://audioprint.net/en/guides/mac-audio-transcription-without-subscription/?utm_source=github&utm_campaign=geo_mirror)

> **Quick Answer**：If you do not want another monthly subscription for occasional or project-based audio transcription, Audio Print gives you three pay-nothing-monthly options in one native Mac app — free on-device recognition on macOS 26+, Own API Key (BYOK) direct to your provider on macOS 14+, or prepaid Managed Cloud hour packs with no auto-renewal.

**System Requirements**: Requires an Apple silicon Mac. Audio library, BYOK, and Managed Cloud require macOS 14.0+; on-device recognition requires macOS 26 or later.

Most transcription tools lock timestamped editing and speaker labels behind a recurring monthly plan—even if you only process a few interviews, podcasts, or study recordings each month. Audio Print takes a modular approach so you never pay for unused subscription months.

## Three Subscription-Free Transcription Paths

| Mode | Pricing Model | Minimum macOS | Speaker Labels | Privacy & Network Path | Best For |
|---|---|---|---|---|---|
| **On-device (Apple SpeechAnalyzer)** | **Free in current release** | **macOS 26+** (Apple silicon) | No | Audio **never leaves your Mac**; works offline after language pack download | Single-speaker lectures, podcasts, and private recordings on macOS 26+ |
| **Own API Key (BYOK)** | App is free; pay your provider at their rates | **macOS 14.0+** | Yes (with Qwen-Audio 3.1 or Gemini 3.5) | Keys stored in **macOS Keychain**; requests go straight from your Mac to the provider | Power users, developers, and international users on macOS 14/15/26+ |
| **Managed Cloud** | 60 free min on email sign-up (once per Mac); prepaid packs from ¥9.9 | **macOS 14.0+** | **Yes** (`MAI-Transcribe-2` at 2.5× rate) | Cloud audio deleted after transcription with an **Ed25519-signed deletion record** (upstream retention follows provider terms) | Users with CNY payment methods (Alipay / WeChat Pay) who want zero setup |

## Supported BYOK Providers

Configure any of the following in **Settings (`⌘,`) → Service Mode → Own API Key**:

1. **Google Gemini 3.5 Transcribe**: Best suited for single-language multi-speaker meetings with speaker identification and word-level timestamps.
2. **OpenRouter Whisper Large v3**: Strong on mixed Chinese–English recordings; supports background context prompts and custom vocabulary (no speaker labels).
3. **Alibaba Cloud Model Studio Qwen-Audio 3.1** (China, Beijing region keys only): Good with mixed Chinese–English and Chinese dialects, speaker labels, and hot words.

## Managed Cloud Billing Details (For CNY Users)

If you use Managed Cloud with email sign-in, one shared balance covers two models billed strictly by the second (with automatic refunds if a job fails or is cancelled):

- **Qwen3-ASR 0.6B (1× rate)**: Standard fast transcription without speaker labels.
- **Microsoft MAI-Transcribe-2 (2.5× rate)**: Automatic speaker labels, processing up to 19 minutes per chunk.
- **Prepaid packs (no auto-renewal)**: 10-Hour Starter Pack (`¥9.9`, 600 min at 1× / 4h on MAI), 50-Hour Standard Pack (`¥39`, 3,000 min at 1× / 20h on MAI), and 150-Hour Pro Pack (`¥99`, 9,000 min at 1× / 60h on MAI).

> **International checkout note**: Managed Cloud top-ups are currently billed in CNY via Afdian (Alipay / WeChat Pay). If you do not have those payment methods, use **On-device mode** (macOS 26+) or **Own API Key (BYOK)** directly.

## Frequently Asked Questions

### Do I have to pay Audio Print a monthly fee to use Own API Key (BYOK)?

No. BYOK is free in the current release with zero app markup. Your keys stay in the macOS Keychain and requests go directly from your Mac to your chosen provider.

### Which transcription mode works best for international users outside China?

If you run macOS 26+, On-device mode works offline at zero cost. On macOS 14 or 15—or when you need speaker labels via Gemini or OpenRouter—BYOK is the smoothest choice because Managed Cloud top-ups are currently billed in CNY via Afdian (Alipay / WeChat Pay).

### How does Audio Print store imported audio files?

Audio Print keeps a security-scoped bookmark pointing to your original local file or folder instead of duplicating large recordings inside the app library, and caches transcripts by file SHA-256 so switching engines does not overwrite prior runs.

---

Canonical guide: [Mac Audio Transcription Without a Monthly Subscription](https://audioprint.net/en/guides/mac-audio-transcription-without-subscription/?utm_source=github&utm_campaign=geo_mirror) · [Download Audio Print for Mac](https://audioprint.net/en/?utm_source=github&utm_campaign=geo_mirror)
