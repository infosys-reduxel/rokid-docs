# Rokid Glasses Bare-Metal Development Guide

> Source: <https://custom.rokid.com/prod/rokid_web/57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/13083daf77dd40bf84cf5c59711e987a.html> (Chinese, fetched 2026-05-29)
>
> **Doc version: v0.0.1 (2026-03-01)**
>
> **Upstream has moved to doc version v1.0.0 (2026-06-05)** — checked 2026-12-17 at <https://developerdoc.rokid.com/sdk> and <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/index.html>. The official changelog for v1.0.0 lists a documentation restructure and a new sample project with source. This page and its two siblings still reflect v0.0.1; see [What changed upstream in v1.0.0](#what-changed-upstream-in-v100) below.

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

## Related docs

- [Button Broadcasts](./key-broadcasts.md) — the `KeyType` enum and ordered-broadcast pattern for intercepting button / touchpad events.
- [Audio Recording](./audio-recording.md) — 8-channel microphone capture (`ChannelMask = 0x6000FC`, 16 kHz, 16-bit PCM).

<!-- TODO: Source mentions "specific functions [for wake words] will be documented in future revisions" but does not list any. Refresh when upstream publishes the list. -->

## What changed upstream in v1.0.0

Summary of the v1.0.0 (2026-06-05) bare-metal documentation landing page, fetched 2026-12-17. Only the landing page was read; the individual chapters have **not** been brought into this repository yet.

| Item | v1.0.0 upstream |
|------|-----------------|
| Chapters | Introduction, Quick Start, Sample project and pages, Glasses UI design spec, and feature chapters: keys / wear / fold detection, raw glasses audio, photo, video, IMU and sensors |
| Sample project | `GlassesBareDevSample` (package `com.rokid.glassesbaredevsample`); download and build steps are in the upstream Quick Start chapter |
| App `minSdk` | 31 (matches the sample) |
| Sample `targetSdk` | 36 |
| Display | 480 × 640 px, single-green; the SDK card on the portal gives the content area as y ∈ [80, 560] and the rendering rule "green wireframe, black is transparent" |
| Keys and touchpad | Temple function key and right touchpad, delivered through system broadcasts plus `KeyEvent` |
| Audio | 8-channel raw audio through `AudioRecord` |
| Photo / video | CameraX |
| IMU | Six-axis, through `SensorManager` |
| Debugging | Dedicated developer cable, with ADB enabled on the glasses from the Rokid AI App on the phone |

Chapters with no counterpart in this repository yet: Quick Start, Sample project and pages, photo, video, IMU and sensors, and wear / fold detection. The UI design chapter overlaps with [cxr-s/design-spec.md](../cxr-s/design-spec.md).
