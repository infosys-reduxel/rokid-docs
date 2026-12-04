# Rokid Glasses Bare-Metal Development Guide

> Source: <https://custom.rokid.com/prod/rokid_web/57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/13083daf77dd40bf84cf5c59711e987a.html> (Chinese, fetched 2026-05-29)
>
> **Doc version: v0.0.1 (2026-03-01)**
>
> **Upstream is now at v1.0.0 (2026-06-05); this page has not yet been re-translated.** See [Upstream v1.0.0 restructure](#upstream-v100-restructure) below.

This guide describes how to build plain Android apps that run directly on Rokid Glasses (YodaOS-Sprite) **without using any CXR SDK**. These are side-loaded standalone apps that handle their own input, audio, and camera. For apps that integrate with the on-device Rokid AI app or the mobile companion, see the [CXR-L](../cxr-l/), [CXR-S](../cxr-s/), and [CXR-M](../cxr-m/) SDK docs instead.

## Overview

Bare-metal development on Rokid Glasses is essentially the same as standard Android app development.

A few things to keep in mind:

- The YodaOS-Sprite system on Rokid Glasses is built on Android Go, so you must follow Android Go's development constraints.
- The Rokid Glasses display is designed for a **480 × 640 pixel** viewport. Follow the design spec when laying out your UI.
- YodaOS-Sprite defines several interactions with the Rokid Glasses mobile companion app that bare-metal apps **cannot** override:
  - Long-press the touchpad on the side of the right temple to enter the on-device Rokid AI module.
  - Double-click the button on the right temple to trigger the back action.
  - Click the top button on the right temple to take a photo.
  - Long-press the top button on the right temple to record video.
  - Certain wake words activate dedicated functions (specific functions will be documented in future revisions).

For everything else — clicks, long presses, two-finger gestures on the touchpad, and the Settings key — see [Button Broadcasts](./key-broadcasts.md).

## Development Environment

Essentially the same as standard Android app development:

- A computer capable of Android development, with a standard USB port.
- An Android IDE such as Android Studio.
- A Rokid Glasses device.

## Device Connection

The charging contacts on the side of the left temple of Rokid Glasses are dual-purpose: they carry both power and data. To use them for data, however, you need the dedicated developer cable.

### Use the dedicated developer cable

ADB and other data flows over USB require the dedicated **developer cable** — the standard charging cable that ships in-box will not work.

> **Tip:** The cable that ships in-box is charge-only. To request a developer cable, contact the Rokid **Developer Assistant**.

### Enable ADB

ADB on Rokid Glasses must be enabled through the **Rokid AI mobile app**, not via the on-device Settings UI.

Once ADB is on, you can mirror the glasses display during development using a screen-mirroring tool such as **SCRCPY**.

## Upstream v1.0.0 restructure

> Source: official changelog at <https://developerdoc.rokid.com/sdk?lang=zh> (眼镜端裸机开发 card) and the v1.0.0 documentation introduction at <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/index.html> (Chinese, both fetched 2026-12-04).

Rokid republished the bare-metal documentation as **v1.0.0** on 2026-06-05, at a new documentation site separate from the v0.0.1 pages this directory was translated from. The official changelog reads:

| Version | Date | Changes |
| --- | --- | --- |
| V1.0.0 | 2026-06-05 | 1. Documentation restructured. 2. Sample project source code added. |
| V0.0.1 | 2026-03-01 | 1. Bare-metal development notes added. 2. Key (button) development notes added. 3. Audio development notes added. |

The v1.0.0 documentation set consists of the following chapters. Only the topics already present in this directory (development guide, key broadcasts, audio recording) are covered locally, and those reflect v0.0.1 content:

| Upstream chapter (v1.0.0) | Topic | Local coverage |
| --- | --- | --- |
| 简介 (Introduction) | Positioning, runtime environment, capability overview | [development-guide.md](./development-guide.md) (v0.0.1 content) |
| 快速开始 (Quick Start) | Environment, ADB, building the sample project | Partly in this page (v0.0.1 content) |
| Sample工程与页面说明 (Sample project and pages) | Structure and capability pages of the sample app | Not yet translated |
| 眼镜UI设计规范 (Glasses UI design spec) | Resolution, safe area, wireframe UI | Not yet translated (see [CXR-S design spec](../cxr-s/design-spec.md) for the earlier spec) |
| 按键与佩戴折叠 (Keys, wear and fold) | Keys, TouchPad, wear and fold state (broadcasts + `KeyEvent`) | [key-broadcasts.md](./key-broadcasts.md) (v0.0.1 content) |
| 原始音频 (Raw audio) | 8-channel `AudioRecord` | [audio-recording.md](./audio-recording.md) (v0.0.1 content) |
| 拍照 (Photo) | CameraX | Not yet translated |
| 录像 (Video) | CameraX | Not yet translated |
| 相机预览描边 (Camera preview outline) | — | Not yet translated |
| IMU与传感器 (IMU and sensors) | `SensorManager` | Not yet translated |

Facts stated by the upstream v1.0.0 introduction:

| Item | Value |
| --- | --- |
| Glasses system | YodaOS-Sprite, Android 12 (API 31) / Android Go |
| App `minSdk` | 31 (matches the sample project) |
| Sample `targetSdk` | 36 |
| Display | 480 × 640 px |
| Sample project | `GlassesBareDevSample` (package `com.rokid.glassesbaredevsample`) |
| Debugging | Dedicated developer cable, with glasses ADB enabled from the Rokid AI App on the phone |

## Related docs

- [Button Broadcasts](./key-broadcasts.md) — the `KeyType` enum and ordered-broadcast pattern for intercepting button / touchpad events.
- [Audio Recording](./audio-recording.md) — 8-channel microphone capture (`ChannelMask = 0x6000FC`, 16 kHz, 16-bit PCM).

<!-- TODO: Source mentions "specific functions [for wake words] will be documented in future revisions" but does not list any. Refresh when upstream publishes the list. -->
