# Glasses UI Design Spec (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=04973a21b3d34680974db75e05b5fb8f> ("眼镜UI设计规范", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)**

## Overview

The Rokid Glasses display is **monochrome green**. In Compose / Android, **black is treated as transparent (it emits no light)**, so UI elements should be drawn as **stroked outlines**; avoid large solid fills.

For the CXR-S flavor of the same display constraints, see [cxr-s/design-spec.md](../cxr-s/design-spec.md).

## Resolution and safe area

| Item | Value |
|------|-------|
| Physical resolution | 480 × 640 px |
| Top margin (drawing not recommended) | 80 px |
| Bottom margin (drawing not recommended) | 80 px |
| **Recommended content area** | 480 wide × **480** high (y: 80–560) |

```text
┌──────────────── 480 ────────────────┐  y=0
│░░░░░░░ top no-draw zone 80px ░░░░░░░│
├─────────────────────────────────────┤  y=80
│                                     │
│  recommended UI content area 480×480│
│                                     │
├─────────────────────────────────────┤  y=560
│░░░░░ bottom no-draw zone 80px ░░░░░░│
└─────────────────────────────────────┘  y=640
```

## Compose implementation conventions

- Background: `Color(0xFF000000)` (transparent — pixels are not lit).
- Foreground: a single green, e.g. `Color(0xFF00FF00)`.
- Shapes: prefer `Canvas` with `drawRect` / `drawCircle` / `drawLine` and `style = Stroke(...)`.
- Text: small font sizes, high contrast. Avoid solid Material `Card` color blocks (`GlassesBareDevSample` uses the wireframe component `BareDevScaffold`).
- Full screen: you may hide the system bars and keep the screen on (demo scenarios).

## Interaction (on-device)

The glasses display has **no touch focus**. The sample does not use list scrolling, swipe gestures, or clickable buttons as the only way in.

| Input | Semantic |
|-------|----------|
| **Single tap / Enter** | Touchpad one-finger `KEYCODE_ENTER`, or temple button `ACTION_SPRITE_BUTTON_CLICK` → primary action |
| **Double tap (one finger)** | Touchpad one-finger double tap · `KEYCODE_BACK` → enter from the Hub / go back from a sub-page |
| **Long press** | Touchpad one-finger long press · `ACTION_AI_START` → secondary action (e.g. IMU calibration) |
| **Forward / back swipe (two fingers)** | Two-finger swipe broadcasts → next screen / previous screen (optional for product apps) |
| Physical **Back key** | `KEYCODE_BACK`, equivalent to the one-finger double tap |

Conventions:

- Each screen shows exactly **one screenful** of content (inside the 480 × 480 safe area). Spread larger amounts of information across **pages** (single tap to turn the page) instead of vertical scrolling.
- A **key-hint bar** (`BareKeyHintBar`) is fixed at the bottom; its text matches what the current page does.
- Input is dispatched centrally by `BareGlassesInputDispatcher` (see [Buttons, Wearing, and Folding](./key-broadcasts.md)). After consuming a broadcast you must call `abortBroadcast()`.

## Sample cross-reference

To keep things easy to follow, the Hub and sub-pages of GlassesBareDevSample **navigate with touchpad one-finger single tap, double tap, and long press**. The temple-button long press and the two-finger gestures are only intercepted as system broadcasts in the sample — see [GlassesBareDevSample: Project and Page Guide](./sample-project.md).

| Component | Purpose |
|-----------|---------|
| `BareScreenLayout` | Title inside the safe area + wireframe content panel + bottom key guide |
| `BareKeyLegendBar` | Shows "single tap / double tap / long press" and the current action text on separate lines |
| `BareContentPanel` | Main content wireframe (stroked outline, no solid Card) |
| `BareSavedPathBlock` | Shows the absolute saved-file path after a photo, audio recording, or video recording completes |
| `BarePageDots` | Page indicator (Hub, sub-pages) |
| `SafeAreaFrame` | Reference outline of the safe area (y = 80–560) |
| `ImuBallScreen` | Head-pose ball + crosshair + mini gyro bars at the bottom; touchpad long press calibrates |
| `ImuAxisMeterScreen` | Six-axis bipolar slider bars (acc / gyro) |
| `ImuAccelLevelScreen` | Accelerometer spirit level (circular frame + tilting dot) |

## Related docs

- [Bare-Metal Development Guide](./development-guide.md)
- [GlassesBareDevSample: Project and Page Guide](./sample-project.md)
