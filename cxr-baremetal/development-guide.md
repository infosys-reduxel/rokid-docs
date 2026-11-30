# Rokid Glasses Bare-Metal Development Guide

> Source: the "简介" (Introduction) and "快速开始" (Quick Start) chapters of the bare-metal documentation at <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html> (Chinese, fetched 2026-11-30; chapter deep links: `?documentId=201f7e36b17b4a4389ea4c38a4f23381` and `?documentId=4644028a76f54fd08b05d4ff7b1ea3b2`). Official changelog: <https://developerdoc.rokid.com/sdk?lang=zh> ("眼镜端裸机开发" card).
>
> **Doc version: v1.0.0 (2026-06-05)**. One section is retained from doc v0.0.1 (2026-03-01) and is marked as such.

This guide describes how to write and debug ordinary Android apps that run directly on **Rokid Glasses** (system: **YodaOS-Sprite**, based on **Android 12 (API 31)** / Android Go) using standard Android APIs, **without depending on** any mobile-side companion SDK. For apps that integrate with the on-device Rokid AI app or the mobile companion, see the [CXR-L](../cxr-l/), [CXR-S](../cxr-s/), and [CXR-M](../cxr-m/) SDK docs instead.

Typical scenarios: launchers, system tools, on-device audio recording / photo capture / video recording, listening for button and wearing-state events, IMU demos, and so on.

## Version history

Per the official changelog on the developer portal:

| Version | Date | Changes |
|---------|------|---------|
| v1.0.0 | 2026-06-05 | Documentation restructured; sample project source code added |
| v0.0.1 | 2026-03-01 | Added the bare-metal development guide, the button development guide, and the audio development guide |

## Runtime environment

| Item | Description |
|------|-------------|
| Glasses system | YodaOS-Sprite, **Android 12 (API 31)** / Android Go |
| App minSdk | **31** (same as GlassesBareDevSample) |
| Sample targetSdk | **36** (same as the sample project) |
| Recommended IDE | Android Studio |
| On-device debugging | Dedicated developer cable + enabling the glasses' ADB from the Rokid AI app on the phone (see [Quick start](#quick-start)) |

## System and constraints

- You must follow the [Android Go development constraints](https://developer.android.com/guide/topics/androidgo?hl=zh-cn).
- Screen: **480 × 640** px. For the UI rules see the [Glasses UI Design Spec](./ui-design-spec.md).
- Product visual design: [Rokid glasses design guidelines](https://t.rokid.com/0w0opp8x).

## Device capability overview

| Capability | How to access it | Chapter |
|------------|------------------|---------|
| 480×640 monochrome green display | Compose / standard View | [Glasses UI Design Spec](./ui-design-spec.md) |
| Temple function button + right touchpad (TouchPad) | System broadcasts + `KeyEvent` | [Buttons, Wearing, and Folding](./key-broadcasts.md) |
| 8-channel raw audio | `AudioRecord` | [Audio Recording](./audio-recording.md) |
| Photo capture / video recording | CameraX | [Photo Capture](./photo-capture.md) / [Video Recording](./video-recording.md) |
| Six-axis IMU | `SensorManager` | [IMU and Sensors](./imu-sensors.md) |

## Suggested reading order

1. This guide (introduction and quick start)
2. [Glasses UI Design Spec](./ui-design-spec.md)
3. [GlassesBareDevSample: Project and Page Guide](./sample-project.md)
4. [Buttons, Wearing, and Folding](./key-broadcasts.md)
5. [Audio Recording](./audio-recording.md) → [Photo Capture](./photo-capture.md) → [Video Recording](./video-recording.md) → [IMU and Sensors](./imu-sensors.md)

The upstream documentation set additionally contains a [Camera Preview Outlining](./camera-preview-outlining.md) chapter, which is not listed in the upstream introduction's own index.

## Sample project

The documentation is accompanied by **GlassesBareDevSample** (package name `com.rokid.glassesbaredevsample`). The archive and build steps are in [Getting the sample project](#getting-the-sample-project) below; its structure is described in [GlassesBareDevSample: Project and Page Guide](./sample-project.md).

## Quick start

### Prerequisites

- Android Studio, Gradle Kotlin DSL.
- Glasses system: **Android 12 (API 31)** / YodaOS-Sprite.
- App **minSdk 31** and sample **targetSdk 36**, matching `GlassesBareDevSample`.
- A real Rokid Glasses device + a **developer cable**. The retail box mostly ships a charging cable; debugging requires the dedicated developer cable, which can be obtained through the [Rokid developer forum](https://forum.rokid.com/index) or the official developer-support channels.
- The **Rokid AI app** installed on a phone, used to turn on ADB on the glasses.

### Getting the sample project

- **Project name**: GlassesBareDevSample (package name `com.rokid.glassesbaredevsample`)
- **Archive**: [`GlassesBareDevSample.zip`](https://rokid-ota.oss-cn-hangzhou.aliyuncs.com/toB/Document/CXR_Bare/GlassesBareDevSample.zip)

1. Download and extract the archive.
2. Android Studio → Open → select the extracted project root directory.
3. Sync Gradle (the standard Android dependency repositories are sufficient).
4. Build the debug APK:

   ```bash
   cd <project root>
   ./gradlew :app:assembleDebug
   ```

   On Windows, use `gradlew.bat`.

5. Install:

   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

### Enabling ADB on the glasses

1. Connect the glasses to the computer's USB port with the developer cable.
2. Turn on the glasses' **ADB** from within the Rokid AI app on the phone (upstream illustrates the steps with four screenshots):

   - ![ADB step 1](https://ota.rokidcdn.com/toB/Document/CXR/1.0.1/0.jpg)
   - ![ADB step 2](https://ota.rokidcdn.com/toB/Document/CXR/1.0.1/1.jpg)
   - ![ADB step 3](https://ota.rokidcdn.com/toB/Document/CXR/1.0.1/2.jpg)
   - ![ADB step 4](https://ota.rokidcdn.com/toB/Document/CXR/1.0.1/3.jpg)
3. `adb devices` should list the glasses.
4. You can use **scrcpy** to mirror the 480×640 picture.

### Minimal verification path

The quoted Chinese strings below are the sample's literal on-screen texts.

1. Install `GlassesBareDevSample`.
2. Launch the app → the Hub menu should show: buttons and wearing / folding, raw audio, photo, video, IMU.
3. Enter **IMU** → during verification, watch the gyro slider bars. After entering the demo, single tap to turn pages: head-pose ball, six-axis meter, accelerometer spirit level (touchpad long press calibrates — see [IMU and Sensors](./imu-sensors.md)).
4. Enter **buttons and wearing / folding** → on screen 2, view the key / broadcast log (including "已拦截" — intercepted). Operate the touchpad and the temple button to verify.
5. **Photo / video** → there is no viewfinder preview. Double tap in the Hub to enter the sub-page; once ready, operate with a touchpad **single tap**:

   - **Photo**: the main title goes `拍摄中` (capturing) → `已保存` (saved). Example output path: `/sdcard/Pictures/bare_photo/yyyyMMdd_HHmmss.jpg`
   - **Video**: single tap to start / stop; after stopping, `已保存` (saved). Example output path: `/sdcard/Video/bare_video/yyyyMMdd_HHmmss.mp4`
   - On the computer: `adb pull <path shown on the page>` to verify the file

## Reserved system interactions (from doc v0.0.1)

> This section is retained from the earlier upstream doc **v0.0.1 (2026-03-01, fetched 2026-05-29)**. The v1.0.0 documentation no longer contains this list, and some of it is superseded: v1.0.0 documents the temple-button long press as entering the power-off flow by default and as interceptable with `abortBroadcast`, and describes the touchpad long press (`ACTION_AI_START`) as consumable by apps (see [Buttons, Wearing, and Folding](./key-broadcasts.md)). The v1.0.0 photo and video chapters still note that a single click / long press on the top of the temple may trigger the system photo / video capture.

Doc v0.0.1 stated that YodaOS-Sprite defines several interactions with the Rokid Glasses mobile companion app that bare-metal apps **cannot** override:

- Long-press the touchpad on the side of the right temple to enter the on-device Rokid AI module.
- Double-click the button on the right temple to trigger the back action.
- Click the top button on the right temple to take a photo.
- Long-press the top button on the right temple to record video.
- Certain wake words activate dedicated functions (specific functions will be documented in future revisions).

Doc v0.0.1 also described the charging contacts on the side of the left temple as dual-purpose (power and data), with data requiring the dedicated developer cable.

## Related docs

- [GlassesBareDevSample: Project and Page Guide](./sample-project.md) — sample structure, input model, routes.
- [Glasses UI Design Spec](./ui-design-spec.md) — resolution, safe area, wireframe UI.
- [Buttons, Wearing, and Folding](./key-broadcasts.md) — buttons, touchpad, wearing and folding (broadcasts + `KeyEvent`).
- [Audio Recording](./audio-recording.md) — 8-channel microphone capture (`ChannelMask = 0x6000FC`, 16 kHz, 16-bit PCM).
- [Photo Capture](./photo-capture.md) / [Video Recording](./video-recording.md) — CameraX.
- [Camera Preview Outlining](./camera-preview-outlining.md) — real-time edge-detection preview.
- [IMU and Sensors](./imu-sensors.md) — `SensorManager`.

<!-- TODO: Source (doc v0.0.1) mentions "specific functions [for wake words] will be documented in future revisions" but does not list any. The v1.0.0 documentation (fetched 2026-11-30) still does not list them. Refresh when upstream publishes the list. -->
