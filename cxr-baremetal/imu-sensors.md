# IMU and Sensors (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=768584b2633a45e7b4a10009683401ff> ("IMU与传感器", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)**

## Overview

Use Android's **`SensorManager`** to read the on-device IMU and draw a wireframe visualization inside the safe area described in the [Glasses UI Design Spec](./ui-design-spec.md).

## Six axes and axis orientation

The sample uses the **gyroscope + accelerometer** (6 axes). The **head-pose ball** is driven purely by gyroscope quaternion integration (no magnetometer, no accelerometer correction); the accelerometer is used for the spirit level and for the six-axis readouts.

The device coordinate system matches that of a standard Android phone held in **portrait with the screen facing the wearer**:

- **+X** points right
- **+Y** points up
- **+Z** points from the screen toward the wearer

The UI shows live `acc` / `gyro` values as **slider-bar meters, a spirit level, and numbers**, which makes on-device verification straightforward.

## Axis verification and keys

Before entering the demo, the sample runs a three-step verification (turn your head / nod / tilt your head). The axis orientation is inferred automatically from the gyroscope and written to `GlassesAxisRemapper`. While verification is in progress, **three gyroscope slider bars** are shown: the expected axis is highlighted with an outline, and during the motion the **axis with the strongest response** is highlighted.

| Stage | Single tap / Enter | Double tap | Long press |
|-------|--------------------|------------|------------|
| Verification intro | Starts automatically | Back to Hub | — |
| Verification in progress | — (driven by head motion) | Cancel | Retry this step |
| Verification complete | Enter the demo | Back to Hub | — |
| Demo | Next screen | Back to Hub | Calibrate; re-verify on the last page |

## Demo pages (5 screens)

| Screen | Content |
|--------|---------|
| 1 | **Head-pose ball** + mini gyro bars at the bottom; yaw / pitch mapped to a dot |
| 2 | **Six-axis meter**: 3 bipolar slider bars each for acc and gyro, plus numeric values |
| 3 | **Accelerometer spirit level**: circular frame + tilting dot; `acc Z` at the bottom |
| 4 | Axis mapping (verification result) |
| 5 | Description of the standard coordinate system |

A single tap cycles through the pages; a long press on the last page restarts verification.

## Calibration and wireframe UI

- On entering the demo, the current pose is automatically taken as "straight ahead" (a touchpad **long press** recalibrates). The ball's pose changes only with gyroscope integration — it stops when your head stops, and does not spring back due to gravity correction.
- Yaw / pitch are computed relative to the reference pose and mapped to a dot inside the safe area: **turning the head left / right → horizontal**, **nodding up / down → vertical**.
- Black background, green outlines, and a crosshair. Slider bars are a wireframe track + dot indicator; on-screen tapping is **not** used.

## Sample

`GlassesBareDevSample` → "IMU": `ImuBallScreen`, `ImuAxisMeterScreen`, `ImuAccelLevelScreen` (the sensor logic lives in the sample project's `sensor` module).

## Related docs

- [Glasses UI Design Spec](./ui-design-spec.md)
- [GlassesBareDevSample: Project and Page Guide](./sample-project.md)
