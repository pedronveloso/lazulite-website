# Lazulite Website Product Guidance

Use this document when writing or translating website copy. It adapts the shared
[Android product reference](../../android/lazulite-android/PRODUCT.md) for the web
audience and records website-specific decisions. The Android reference remains
the source of truth for shipped app capabilities and shared product identity.
Development workflows belong in [AGENTS.md](AGENTS.md); web visual specifications
belong in [DESIGN.md](DESIGN.md).

## Purpose and audience

Help Android audio enthusiasts understand what happens between their playback
app and their Bluetooth audio device, then give them a useful next step: download
Lazulite, understand a capability, complete setup, or find troubleshooting help.

Write for audiophiles, curious listeners checking their setup, and power users
comparing devices or investigating playback problems. Visitors may recognize
LDAC or AAC without understanding every metric or Android internals. Explain
technical concepts briefly and put deeper explanations in the FAQ.

Use **Lazulite** as the everyday product name and **Bluetooth audio inspector** as
the short descriptor. A suitable product description is:

> Lazulite shows which Bluetooth codecs your phone and audio device support,
> the codec and encoding quality in use, and the audio path from your playback
> app to your Bluetooth audio device.

Include headphones, earbuds, speakers, car audio systems, and Bluetooth audio
receivers in compatibility examples. Use "Bluetooth audio device" when speaking
generally, so visitors do not mistake Lazulite for a headphones-only tool.

Lazulite supports Android phones and tablets, with a layout that adapts to larger
screens. Without a Bluetooth connection, it can still display the playback app's
reported audio output while listeners use wired headphones or the device's
built-in speakers. Available output details depend on Android, the device, and
the playback app. This does not identify or measure the final wired-device or
DAC output. Bluetooth codec and transmission details require Bluetooth playback.

## Product story and claim boundaries

Organize the homepage around what visitors can learn:

- Which codecs their phone and receiving device support, and which codec the
  current connection actually uses.
- The reported encoding quality, sample rate, bit depth, and available bitrate
  or quality-mode information.
- The audio path from playback app output through Android and Bluetooth to the
  receiving device, including reported format changes.
- Recent Android-reported playback issues and useful configuration tips.

Keep these distinctions in homepage copy, FAQs, captions, metadata, and release
notes:

- Lazulite inspects Bluetooth audio and available playback-app output without
  Bluetooth. Detailed wired-output analysis, audio playback, equalization, and
  automatic codec control are outside its functionality. Do not describe wired
  headphones as unsupported: they use the same app-output view as built-in speakers.
- Available details vary by Android version, manufacturer, playback app, codec,
  connected device, and hardware offload. Supported does not mean currently used.
- App output is not proof of an original recording's fidelity or a streaming
  subscription's quality. Technical format ratings do not measure perceived sound.
- Refreshes provide observations. Prefer "current" or "recently observed"; qualify
  "real-time" wording with the actual refresh behavior rather than suggesting
  continuous background monitoring.
- Playback health reports newly observed, attributable diagnostic evidence.
  Missing information is unavailable, not zero or a fault. A partial check must
  not read as a full all-clear.
- Do not claim measured wireless packet loss, detected Wi-Fi interference, a
  proven root cause, guaranteed audible disruption, or guaranteed sound-quality
  improvements. Reported latency is not measured end-to-end Bluetooth latency.
- Hardware offload concerns processing efficiency; a supported-codec list does
  not establish that the current connection uses offload.

For setup guidance, recommend Shizuku for most users. ADB is an alternative for
people comfortable with computer-based setup; root access is for already rooted
phones. Do not suggest that rooting is required. Keep detailed steps in the FAQ.

## Search messaging and discovery

Lead the homepage with "Check your Bluetooth codec and audio path." Follow it
with "See the active codec, encoding quality, and audio formats reported by
Android." Translate the meaning naturally in all five languages. Use "Get it on
Google Play" for the primary English action and natural local equivalents.
Keep setup instructions in the FAQ; do not add a setup note beside the download
button.

Help visitors answer practical questions before they know the product name:
how to check the active codec, whether LDAC is active, how supported codecs differ
from the active codec, and whether Lazulite can change codecs. Keep these answers
aligned across languages, link the homepage codec explanation to the active-codec
answer, and keep FAQ structured data consistent with visible answers.

Web discovery and Google Play discovery serve different search intentions.
Google Trends describes relative Google search interest, not Play search demand
or installation intent. Treat keyword priorities as hypotheses until supported
by channel-specific evidence. Use Search Console for web queries, existing
website download-intent events for outbound interest, and Play Console for
available store search terms and acquisition conversion. A download click is not
an installation. Keep dated research and measurement procedures in
[the discovery research note](docs/research/2026-10-30-search-discovery.md), rather
than copying changing scores into this reference.

Retain "Bluetooth audio inspector" as the descriptor. Use familiar codec names
in examples without promising codec control or support beyond the connected
hardware. Keep LDAC prominent in Japanese examples and the existing LHDC/MIHC
emphasis in Simplified Chinese. Adapt wording to local usage; low-volume Trends
results alone do not justify changing spelling or removing a codec example.

## FAQ organization and readability

Keep the FAQ's section navigation and question order aligned across all five
languages. Group questions into Permissions & Setup, Checking Your Codec,
Devices & Codec Support, Audio Path & Device Details, Privacy & Data, and
Usage & Behavior. Keep `#codecs` for Checking Your Codec, `#compatibility` for
Devices & Codec Support, and `#audio-path` for Audio Path & Device Details.
Preserve established question anchors and analytics identifiers when regrouping.

Use semantic `<strong>` emphasis for short key concepts, contrasting terms,
important actions, and qualifications. In the supported-versus-active answer,
give each definition its own paragraph with its term bolded, followed by the
selection qualification in a third paragraph. Adapt emphasis naturally to each
language; avoid bolding whole paragraphs or every codec in a list. Use short
paragraphs and lists for separate ideas or steps, preserving commands and claims.
Reuse the existing text styling and expandable disclosures.

FAQ structured-data answers remain plain text and match their visible answers,
including paragraph and list boundaries. Keep the existing schema question
subset in reading order and update its text when changing the corresponding
visible content.

## Voice and terminology

Write like someone explaining the app to a curious listener: friendly, clear,
and direct. Use plain words, concrete examples, and short explanations of
technical terms. Say what visitors can see or do and make next steps specific.
Avoid stock marketing phrases, grand claims, exaggerated enthusiasm, repetitive
disclaimers, and language that belittles a user's setup.

Use straight apostrophes (') and quotation marks (") in Latin-script copy.
Avoid em dashes and curly apostrophes. Use natural local punctuation in
translations.

| Term | Website meaning |
| --- | --- |
| Source device | The Android phone or sending device; distinguish it from playback app output. |
| Playback app output | The format the app sends to Android, where reported; not necessarily the original file's format. |
| Bluetooth transport | The codec and configuration used to encode and transmit audio over Bluetooth. |
| Destination | The connected Bluetooth audio device receiving playback. |
| Active codec | The codec selected for the current Bluetooth connection. |
| Supported codecs | Separately reported capabilities of the phone and receiver; not proof of current use. |
| Encoding quality | A reported codec quality mode or bitrate setting, not a measurement of perceived sound. |
| Playback health | Recent, attributable diagnostic evidence evaluated across refreshes. |
| Audio underrun | An audio buffer running short of data; its cause and audible effect are unproven. |
| Outgoing buffer drop | Android discarding outgoing audio data; not measured wireless packet loss. |
| Reported latency | Android-reported track or output-path latency, not measured end-to-end latency. |

Prefer wording such as "Android reported new audio underruns", "No new issues
observed", "No new issues in the checks available", "Rate conversion likely",
and "Unavailable" when it matches the evidence.

## Languages and localization

The website supports English (`en`), Spanish (`es`), Italian (`it`), Simplified
Chinese (`zh`, corresponding to the app's `zh-CN`), and Japanese (`ja`).
Use English as the source for shared meaning and claims, while adapting examples
and emphasis to each audience.

Translate meaning into natural local phrasing rather than copying English
sentence structure. Preserve distinctions between playback app output, Bluetooth
transport, and the receiving device, along with uncertainty in diagnostics.
Do not carry an existing overstatement into a new translation.

Preserve official product and codec spellings, including Lazulite, Shizuku, aptX,
LDAC, LHDC, MIHC, and Opus. Keep commands, technical identifiers, placeholders,
and units such as kbps, kHz, and ms intact. Translate descriptive terms such as
bit depth and channel counts naturally and consistently.

Use short action labels and specific recovery steps. Permission and privacy
copy must distinguish required access, optional choices, and data sharing.
Shared FAQ capabilities and qualifications should remain aligned across all
five languages; homepage examples may differ for a documented audience reason.

### Japanese

Use concise labels and friendly, lightly polite explanations in です・ます form,
rather than formal customer-service language. Keep required permission steps
direct. Avoid slang, forced familiarity, excessive exclamation marks, repeated
あなた, and stiff phrasing such as 「ご確認いただけますと幸いです」.

Use Japanese punctuation, including 「」 for UI labels and 。 for complete
sentences. Labels usually need no final punctuation. Avoid inserting spaces
between every Japanese and Latin word; keep spaces within technical values such
as `990 kbps`. Use familiar audio terminology and explain specialist diagnostics
on first use.

| Concept | Preferred Japanese |
| --- | --- |
| Codec / supported codecs | コーデック / 対応コーデック |
| Sample rate | サンプリング周波数 |
| Bit depth / bitrate | ビット深度 / ビットレート |
| Hi-Res audio | ハイレゾ音源 |
| Source device / destination | 送信元 / 出力先 |
| Playback app output | アプリの音声出力 |
| Audio path / Bluetooth transport | 音声経路 / Bluetooth伝送 |
| Encoding quality | エンコード品質 |
| Playback health | 再生状態の診断 |
| Audio underrun | 音声のアンダーラン; explain the buffer running short of data |
| Outgoing buffer drop | 送信バッファーの音声データを破棄 |
| Reported latency | 報告遅延; explain that Android reports it |
| Hardware offload | ハードウェアオフロード |

Use natural prompts such as 「再生を始めてから更新してみてください。」 and
「Bluetooth設定を開く」. For partial coverage, prefer
「確認できた範囲では新たな問題はありません」. Android setting labels can vary by
version and manufacturer; include recognizable alternatives when necessary.

### Simplified Chinese

Write for listeners in mainland China in short, plain sentences. Use 你, never 您, and drop the
pronoun when it is not needed. Prefer verbs over chains of nouns, and avoid word-for-word
structures such as 「可归属于……」. Use full-width Chinese punctuation, with “ ” around setting
names in running text, and a space between Chinese and Latin text or numbers, such as 「支持 LDAC」.

The Android [Simplified Chinese guidance](../../android/lazulite-android/PRODUCT.md#simplified-chinese)
holds the full term list, the terms to avoid, and how each was chosen against Android, Xiaomi, and
Huawei wording. Change a term there first, then here and in the content.

| Concept | Preferred Chinese |
| --- | --- |
| Codec / supported codecs | 编解码器 / 支持的编解码器 |
| Sample rate / bit depth / bitrate | 采样率 / 位深 / 比特率 |
| High-resolution codec / Hi-Res audio | 高清编解码器 / Hi-Res 音频 |
| Source device / destination | 源设备 / 接收设备 |
| Playback app output | 播放应用输出 |
| Audio path / Bluetooth transport | 音频路径 / 蓝牙传输 |
| Spatial audio / head tracking | 空间音频 / 头部跟踪 |
| Playback health | 播放诊断 |
| Audio underrun | 音频数据不足 |
| Outgoing buffer drop | 输出缓冲区丢弃音频数据 |
| Hardware offload | 硬件分流; the FAQ question also gives 硬件卸载, the name on older phones |
| Manufacturer / vendor | 制造商, never 供应商 |
| Notification access | 通知使用权 |
| Home (app screen) | 首页, never 主屏幕, which means the phone's launcher |

When copy names an app setting, copy its current Chinese label exactly from the app's
`values-zh-rCN/strings.xml`, such as “查询设备制造商” and “崩溃诊断信息”.

## Simplified Chinese codec emphasis

The Simplified Chinese homepage intentionally leads the codec examples in its
"查看当前使用的蓝牙编解码器" feature paragraph with **LHDC and MIHC**, ahead of LDAC, aptX HD,
AAC, and SBC.

LHDC and MIHC are particularly relevant to the Chinese audience and more common
in China than in other markets. Naming them on the homepage helps visitors
recognize that Lazulite supports inspecting the codecs used by their devices,
without needing to open the FAQ first. Preserve this emphasis when revising or
translating homepage copy; the Chinese page need not use the same codec examples
or ordering as the English page.

This is a difference in emphasis, not functionality. Lazulite's codec support is
the same across languages. Keep LHDC, MIHC, and Opus explicitly named in every
language's supported-codecs FAQ. The LHDC-version answer distinguishes testing
with V2, V3, and V5 from theoretical support for all current and future versions.
Keep this distinction without adding a separate disclaimer about untested versions.

Codec support means inspecting the Bluetooth codec and information reported by
Android. It does not mean enabling a codec that the phone or connected Bluetooth
audio device does not support.

## Visual and information style

Carry the app's mineral navy ground, lapis accent, Sora typography, restrained
borders, and deliberate spacing into the website. The website mirrors the app's
dark and light themes, defaults to System appearance, and lets visitors choose
Light or Dark. Authentic app screenshots, cards, and video match the resolved website theme. Use
[DESIGN.md](DESIGN.md) for web tokens, CJK font fallbacks, components, and
responsive behavior.

Keep the homepage scannable and reveal technical depth through FAQ answers.
Make the playback app, phone, Bluetooth transport, and receiving device easy to
distinguish. Use consistent units and readable measurements. Use color by
semantic role with text or icons, never as the only explanation of a status.
Motion should explain an interaction or state change, or express the homepage's
audio-inspection story through restrained engineering illustrations. The centered
hero begins as flat blueprint outlines of the app logo and Sora wordmark, then smoothly
fills into the existing logo and lapis lettering after the desktop headphones finish
descending, or earlier on smaller layouts, followed by a brief pause, a
word-by-word feature heading, another brief pause, and the lower page appearing
together. Matching assembled raster headphone earcups descend slowly on an
independent timeline. Their cushions face the centered content, with upright
partial arches that bend gently higher up and fade into the page. The left opens
gently after landing, accelerates through the middle, holds the
pieces apart for 1.4 seconds, and reassembles with a clean magnetic cushion
seating and no rebound; the right stays assembled. Once assembled, the left
headphone can replay its opening and assembly on click or keyboard activation;
activations during motion are ignored. Scrolling never cancels the
headphones, and page content never waits for them. Keyboard and pointer use can
reveal the content immediately. The earbud is a transparent raster engineering illustration that follows the theme, gently straightening from a 40° leftward tilt as scrolling continues after it becomes fully visible. Reduced motion keeps it upright. A playback
waveform below the analysis copy evolves smoothly with occasional short rests.
Keep the centered content dominant and honor reduced-motion preferences.
The What's New page reveals its release notes with a quiet, one-time rise-and-fade as each item scrolls into view; it is static for reduced motion and direct links.

## Privacy and trust

Core app inspection and decoding happen locally. Optional crash diagnostics,
destination-vendor lookup, and user-initiated log sharing have separate data
flows. Avoid blanket promises that no information ever leaves the phone.

Crash diagnostics can send reports and technical logs to Firebase Crashlytics
after consent, including reports stored locally before opting in. Vendor lookup
sends the first three pairs of the destination MAC address to MACLookup and is on
by default when no preference has been saved; existing choices are preserved.

Describe vendor lookup as identifying the manufacturer associated with the
Bluetooth audio device's MAC address prefix, when available. It may identify the
Bluetooth chipset manufacturer rather than the device's retail brand. Do not
promise headphone-brand identification or a result for every device; randomized
addresses and missing lookup records can prevent identification.

Diagnostic logs may contain device names, addresses, playback details, and other
identifiers, so sharing must be intentional.

Keep website analytics distinct from app diagnostics. Link to the relevant
privacy policy for full details instead of treating this document as a policy.

Website analytics uses Umami without cookies. Google Ads measurement also stays
cookieless: Consent Mode denies advertising storage, analytics storage,
advertising user data, and ad personalization on every page, with ads data
redaction enabled. Google still receives measurement requests; do not describe
these as no data sharing or apply Umami's EU hosting claim to Google. Keep this
disclosure aligned across all five privacy-policy translations. Load the Google
tag only on the production website domains, excluding local and deploy previews.
Skip Google Ads measurement when the browser signals Global Privacy Control or
Do Not Track; Umami keeps its existing DNT behavior. Before enabling consent,
adding a consent banner, or changing cookie behavior, review and update the
disclosures in all five privacy-policy translations together with this guidance.

## Website surfaces and maintenance

The homepage introduces the product and provides a download entry point. The FAQ
covers setup, permissions, compatibility, and usage. What's New records
user-facing releases; the privacy page explains data handling. Use
lazulite@pnvdigital.com as the public support address.

Keep changing prices, ratings, and download counts on their authoritative
surfaces rather than duplicating them in this reference.

Update this document when accepted changes alter website positioning,
terminology, localization, or product claims. Verify capability changes against
the Android product reference and shipped behavior. Keep audience-specific copy
decisions here and engineering procedures in AGENTS.md. These guidelines direct
future edits; documenting them does not imply that all existing website copy has
already been audited or aligned.
