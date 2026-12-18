---
title: "What's New"
seoTitle: "What's New in Lazulite"
description: "Discover what's new in Lazulite for Android, including a refreshed Home screen, clearer audio flow, and improved device compatibility."
draft: false
showMetadata: false
motion: changelog
---

<h2 id="2026-12" class="changelog-version"><a href="#2026-12" aria-label="Link to version 2026.12">2026.12</a></h2>

### New

- Lazulite now shows 24-bit, 96 kHz Bluetooth audio when Samsung SSC UHQ is active.

### Improved

- If Shizuku disconnects or can't access diagnostics, Lazulite can retry using ADB permission or root when available. Newly granted ADB permission takes effect without an app restart.
- Diagnostic exports include the logs Lazulite could collect, even if some are unavailable. They also show which access method was used for each log.

### Fixed

- Missing or unrecognized Bluetooth bit-depth values now show as unknown, while other codec details remain visible.

<h2 id="2026-11" class="changelog-version"><a href="#2026-11" aria-label="Link to version 2026.11">2026.11</a></h2>

### New

- Added support for audio playback via Android Auto.
- Playback details are now available when listening through your device speakers, without Bluetooth.
- Added experimental spatial audio and head tracking information for supported Bluetooth devices. Enable it in Settings.

### Improved

- Simplified Settings so playback options, privacy controls, and support are easier to find.
- Audio formats now use familiar names like AAC and FLAC.
- Expandable sections are smoother and easier to tap.
- Clearer explanations of how Bluetooth hardware acceleration affects battery use and sound quality.

### Fixed

- Automatic playback updates now work with more music and media apps.
- More accurate detection of your active Bluetooth device and the audio format being played.
- Refreshing no longer causes unnecessary card movement or disrupts expanded details.
- Supported codec lists no longer show confusing unknown entries.

<h2 id="2026-10" class="changelog-version"><a href="#2026-10" aria-label="Link to version 2026.10">2026.10</a></h2>

### New

- Tablet support! Lazulite now makes better use of larger screens.
- A dedicated Playback health card on Home shows newly observed audio underruns (when an audio buffer runs short of data), dropped outgoing audio buffers, and audio connection problems reported by Android across refreshes during playback.
- Japanese is now available 🇯🇵.

### Improved

- The A2DP hardware offload section now distinguishes "Available" from "Enabled". "Enabled" appears only when the platform's offload setting is on, audio is playing, and the active codec is listed as supported for offload.
- More reliable resolution of the connected device's Bluetooth address improves vendor lookup and device details.
- Device icons now better reflect what you're listening on, with distinct icons for speakers, headphones, watches, car audio systems, and audio receivers.
- Battery-level reporting now supports more connected audio devices.

### Fixed

- Several minor bug fixes.

<h2 id="2026-09" class="changelog-version"><a href="#2026-09" aria-label="Link to version 2026.09">2026.09</a></h2>

- A refreshed Home screen makes your audio path easier to follow.
- See which app is playing, with app icons shown on more Android devices.
- More accurate LDAC decoding on OnePlus devices.
- Share your preferences and feedback through an optional in-app questionnaire.

<h2 id="2026-08" class="changelog-version"><a href="#2026-08" aria-label="Link to version 2026.08">2026.08</a></h2>

- See the complete audio path from the playback app to your Bluetooth device.
- View the playback app's output format, sample rate, bit depth, channels, and routing.
- Spot possible sample-rate conversion.
- Improved Bluetooth and playback detection.
- Better support for Android 10, Android 12, and newer Android versions.
- Fixed compatibility issues on API 29 and some Lenovo devices running API 33.
- View A2DP Hardware Offload status and supported codecs.
- Improved LHDC V5 and AAC bitrate decoding.
- A clearer, redesigned onboarding experience.
- Better guidance for Bluetooth, notification, and system-log access.
- Automatic playback updates remain optional.
- Choose between system, light, and dark themes.
- Italian is now available.
- Added a 5-second auto-refresh option.
- Optionally look up the manufacturer of the connected audio device.
- Share compressed diagnostic logs more easily.

<h2 id="2026-05" class="changelog-version"><a href="#2026-05" aria-label="Link to version 2026.05">2026.05</a></h2>

- Improved Home screen details display.
- Added an auto-refresh option.
- Several decoder fixes, performance improvements, and app size optimizations.

<h2 id="2026-02" class="changelog-version"><a href="#2026-02" aria-label="Link to version 2026.02">2026.02</a></h2>

- Improved app resilience when encountering errors.
- Improved media handling.
- Several bug fixes and other improvements.
