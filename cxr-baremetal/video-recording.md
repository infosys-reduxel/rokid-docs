# Video Recording with CameraX (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=63b84ebbdbde4523828d9101893723a5> ("录像", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)**

## Overview

On YodaOS-Sprite, **MP4** video is recorded on the device itself with CameraX **VideoCapture** (`Recorder` + `VideoRecordEvent`), a standard Android camera-stack capability.

There is **no** viewfinder preview. `GlassesBareDevSample` records a **video-only track** (it does not enable `withAudioEnabled()` on `VideoCapture`; if you need an audio track you can use `AudioRecord` separately — see [Audio Recording](./audio-recording.md)). A touchpad **single tap** starts / stops recording. **Show the saved-file path only after `VideoRecordEvent.Finalize` succeeds** — at the instant of stopping, the file may not have been fully written yet.

## Prerequisites

- The `CAMERA` permission. The sample's video page requests the camera only; `RECORD_AUDIO` is required if you use CameraX's embedded audio track.
- Declaring `RECORD_VIDEO_OUTPUT` and the storage-related permissions in the manifest is recommended (matches the sample).
- `ProcessCameraProvider` bound asynchronously (see `rememberCameraBound`).

## Flow

1. Obtain `ProcessCameraProvider` asynchronously and bind only `VideoCapture` (no `Preview` is needed).
2. Configure `Recorder` + `QualitySelector` (sample: `HD` / `SD` + `FallbackStrategy`).
3. `VideoCapture.Builder(recorder).build()`.
4. `prepareRecording(context, FileOutputOptions)` → `start`; a second **single tap** calls `Recording.stop()`.
5. In `VideoRecordEvent.Finalize`, check `hasError()`. On success, record the full `.mp4` path; on failure, show `error` / `cause`.
6. When the page is destroyed, call `stop()` and `unbindAll`.

## Output path

| Priority | Path |
|----------|------|
| 1 | `/sdcard/Video/bare_video/yyyyMMdd_HHmmss.mp4` |
| 2 | `…/Android/data/com.rokid.glassesbaredevsample/files/Movies/bare_video/` |

## UI feedback (sample)

The strings below are the sample's literal on-screen (Chinese) texts, with English glosses.

| Stage | Main title / status |
|-------|---------------------|
| Binding | `准备中…` (preparing) |
| Ready | `待机` (standby) · single tap to start |
| Recording | `录制中` (recording) |
| After stop | `停止中…` (stopping) → `已保存` (saved) + saved-file path, or `保存失败(…)` (save failed) |

## Relationship to the system video key

A **long press** on the top of the temple may trigger the system video recording. In-app recording is controlled independently through CameraX (touchpad single tap to start / stop).

## Sample

`GlassesBareDevSample` → double tap in the Hub to enter "录像" (Video) → single tap to start / stop; double tap to return to the Hub.

Related code: `camera/CameraBind.kt`, `activities/video/`, `utils/BareMediaStorage.kt`.

## Related docs

- [Photo Capture](./photo-capture.md)
- [GlassesBareDevSample: Project and Page Guide](./sample-project.md)
