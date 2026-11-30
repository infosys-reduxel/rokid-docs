# Photo Capture with CameraX (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=49315df6bd0246d5808683836346075a> ("拍照", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)**

## Overview

On YodaOS-Sprite, still photos are captured on the device itself with the **AndroidX CameraX** `ImageCapture` use case, which wraps the standard `android.hardware.camera2` stack.

The monochrome green line display is **not suitable** for a live viewfinder preview. The sample binds **only** `ImageCapture` (no `Preview` is needed); a touchpad **single tap** triggers the shutter. When the capture completes, the status area and the "saved-file path" block show the full `.jpg` path, which you can verify from a computer with `adb pull` or a file manager.

## Prerequisites

- The `CAMERA` permission (requested at runtime).
- `ProcessCameraProvider` bound asynchronously to the page's `LifecycleOwner`. The sample uses `rememberCameraBound`. **Do not** call `ListenableFuture.get()` synchronously on the Compose main thread — entering the sub-page may otherwise cause an ANR.

## Flow

1. Request `CAMERA` → obtain `ProcessCameraProvider` asynchronously.
2. After `unbindAll`, bind only `ImageCapture` to the `LifecycleOwner` (`CameraSelector.DEFAULT_BACK_CAMERA`).
3. Recommended configuration (matches the sample): `CAPTURE_MODE_MAXIMIZE_QUALITY`, `setJpegQuality(100)`.
4. Touchpad single tap / temple-button click broadcast → `ImageCapture.takePicture` writes to the output directory.
5. Update the UI in `OnImageSavedCallback`; on failure, show the `ImageCaptureException` information in `onError`.

## Output path

The sample picks a writable directory through `BareMediaStorage.photoDir`. It **prefers** public storage (convenient for `adb pull` during development) and falls back to the app-specific directory when public storage is not writable:

| Priority | Path |
|----------|------|
| 1 | `/sdcard/Pictures/bare_photo/yyyyMMdd_HHmmss.jpg` |
| 2 | `…/Android/data/com.rokid.glassesbaredevsample/files/Pictures/bare_photo/` |

The manifest declares `READ/WRITE_EXTERNAL_STORAGE` and `MANAGE_EXTERNAL_STORAGE`. If the public directory is not writable, the sample falls back automatically and the path is still shown on the page.

## UI feedback (sample)

The strings below are the sample's literal on-screen (Chinese) texts, with English glosses.

| Area | Content |
|------|---------|
| Main title | `准备中…` (preparing) → `相机就绪` (camera ready) → `拍摄中` (capturing) → `已保存` (saved) / `拍照失败` (capture failed) |
| Subtitle | Synchronized with the ViewModel state (e.g. `相机就绪 · 单击拍照` — camera ready · tap to capture) |
| Saved-file path | `BareSavedPathBlock` shows the full absolute path |

## Relationship to the system photo key

A **single click** on the top of the temple may trigger the system photo capture. In-app capture is an **independent CameraX flow** (touchpad single tap); the two can coexist.

## Sample

`GlassesBareDevSample` → double tap in the Hub to enter "拍照" (Photo) → once ready, **single tap the touchpad** to capture; double tap to return to the Hub.

Related code: `camera/CameraBind.kt`, `activities/photo/`, `utils/BareMediaStorage.kt`.

## Related docs

- [Video Recording](./video-recording.md)
- [GlassesBareDevSample: Project and Page Guide](./sample-project.md)
