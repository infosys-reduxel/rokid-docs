# GlassesBareDevSample: Project and Page Guide (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=1c988a8c817c4b3785398b5bb70a4a62> ("Sample工程与页面说明", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)**

`GlassesBareDevSample` is the official sample app that accompanies the bare-metal documentation. This page describes its structure, its simplified input model, and what each page does. For build and install steps see the [Bare-Metal Development Guide](./development-guide.md#getting-the-sample-project).

## Project information

| Item | Value |
|------|-------|
| Project name | GlassesBareDevSample |
| Package name | `com.rokid.glassesbaredevsample` |
| minSdk | 31 (Android 12) |
| targetSdk | 36 |
| UI | Jetpack Compose, green wireframe on a black background |
| Architecture | Single Activity + NavHost + one ViewModel per capability |
| Download | [`GlassesBareDevSample.zip`](https://rokid-ota.oss-cn-hangzhou.aliyuncs.com/toB/Document/CXR_Bare/GlassesBareDevSample.zip) |

## Module structure

```text
app/src/main/java/com/rokid/glassesbaredevsample/
  app/CONSTANT.kt
  camera/CameraBind.kt                 # Asynchronous CameraX binding (rememberCameraBound)
  input/BareGlassesInputDispatcher.kt  # KeyEvent + broadcasts (two-finger gestures are only aborted)
  navigation/BareSceneRoutes.kt
  ui/design/BareDesign.kt
  ui/design/BareSavedPathBlock.kt      # Displays the saved-file path
  ui/theme/
  ui/imu/ImuBallScreen.kt
  ui/imu/ImuAxisMeterScreen.kt
  ui/imu/ImuAccelLevelScreen.kt
  utils/BareMediaStorage.kt            # Chooses the output directory for photos / videos
  activities/main/MainActivity.kt      # NavHost + Hub
  activities/keys/                     # Buttons and wearing / folding
  activities/audio/
  activities/photo/
  activities/video/
  activities/imu/
  sensor/                              # IMU demo and axis mapping
```

## Sample input model (simplified)

To keep things easy to follow, the sample **navigates with touchpad one-finger single tap, double tap, and long press** only. The system broadcasts for the temple-button long press and the two-finger gestures are registered in `BareGlassesInputDispatcher` and consumed with `abortBroadcast()`; they play no part in the UI. Product apps can use the full set of two-finger actions described in [Buttons, Wearing, and Folding](./key-broadcasts.md).

| Semantic | Source |
|----------|--------|
| Single tap / Enter | Touchpad `KEYCODE_ENTER`, temple button `ACTION_SPRITE_BUTTON_CLICK` |
| Double tap / Back | Touchpad `KEYCODE_BACK` |
| Long press | Touchpad `ACTION_AI_START` |

## Hub and routes

| Route | Page | Single tap / Enter | Double tap | Long press |
|-------|------|--------------------|------------|------------|
| `hub` | Capability 1/5 | Next item (wraps around) | Enter | — |
| `keys_wear` | Wearing / key log | Next screen (wraps around) | Back | — |
| `audio` | Audio recording | Start / stop | Back | — |
| `photo` | Photo capture | Capture | Back | — |
| `video` | Video recording | Start / stop | Back | — |
| `imu` | Verification (gyro bars) / 5-screen demo | See [IMU and Sensors](./imu-sensors.md) | Back | See [IMU and Sensors](./imu-sensors.md) |

### Notes on the photo and video pages

- There is **no viewfinder preview**. Once the camera is ready, a touchpad **single tap** triggers the action (there is no wireframe button to press).
- After binding completes, the subtitle reads "相机就绪 · 单击拍照" (camera ready · tap to capture) or "待机 · 单击开始" (standby · tap to start).
- On success, the **saved-file path** block shows the full `.jpg` / `.mp4` path; on failure, the status area shows the error message.
- Default output directories: `/sdcard/Pictures/bare_photo/` and `/sdcard/Video/bare_video/`. If these are not writable the sample falls back to the app-specific directory — see [Photo Capture](./photo-capture.md) and [Video Recording](./video-recording.md).
- For roughly 400 ms after entering a sub-page, repeated double taps are ignored (`rememberSubPageEnterDebounce`) so that the double tap used to enter from the Hub does not immediately navigate back.

## Build and install

See the [Bare-Metal Development Guide](./development-guide.md#getting-the-sample-project).

## Related docs

- [Glasses UI Design Spec](./ui-design-spec.md) — resolution, safe area, wireframe UI.
- [Buttons, Wearing, and Folding](./key-broadcasts.md) — the full input event reference.
