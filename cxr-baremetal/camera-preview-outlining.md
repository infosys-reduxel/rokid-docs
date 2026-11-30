# Camera Preview Outlining (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=ca469a8d921f43b9b3c0e63e6dfc5428> ("相机预览描边", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)** — this chapter is part of the v1.0.0 documentation set; upstream does not state when the chapter itself was added.

## Overview

Camera preview outlining shows the **object contours** of the camera image on the glasses display in real time: edge detection is run on every camera frame, high-gradient regions are rendered as green outlines, and everything else is set to black, producing a monochrome "black background + green contours" picture. The effect matches the characteristics of the glasses' monochrome green display — the picture needs only the green channel.

Typical scenarios: framing aid for documents / whiteboards, contour preview, low-power vision demos.

Implementation route: **CameraX frame acquisition (Y plane only) → 5-stage OpenGL ES 2.0 shader pipeline → display in a TextureView**. Everything runs on the glasses; nothing depends on the mobile side.

## How it works

### Data flow

```text
CameraX ImageAnalysis (YUV_420_888, Y plane only)
        │  per-frame callback (single thread)
        ▼
Y plane → GL_LUMINANCE texture (handles rowStride alignment)
        ▼
EGL14 window surface (bound to the TextureView's SurfaceTexture)
        ▼
FBO ping-pong 5-stage pipeline (fixed 480×640 output)
        ▼
TextureView display (green-outlined picture)
```

### The 5-stage pipeline

| Stage | Shader | Purpose |
|-------|--------|---------|
| 1 SAMPLE | `SAMPLE_FRAGMENT` | Rotation correction (270° on a real device) + nearest-neighbor downsampling to the output resolution (used by the sample's full-screen display) |
| 2 BLUR | `BLUR_FRAGMENT` | 3×3 Gaussian blur to suppress noise and reduce false edges |
| 3 SOBEL | `SOBEL_FRAGMENT` | Sobel operator computes the gradient magnitude (edge strength) |
| 4 COLOR | `COLOR_FRAGMENT` | Dual-threshold mapping: weak edges get a green gradient, strong edges get the outline color, everything else is black |
| 5 FLIP | `FLIP_FRAGMENT` | Vertical flip, output to the screen |

Between adjacent stages, two FBOs are used alternately (ping-pong) as intermediate buffers, so the same texture is never read and written at once.

## Key implementation points

### 1. Camera frame input

- Use `ImageAnalysis` with output format `OUTPUT_IMAGE_FORMAT_YUV_420_888`, and take only plane 0 (Y).
- Backpressure strategy `STRATEGY_KEEP_ONLY_LATEST`, single-threaded analyzer, skipping backlogged frames.
- The resolution is specified with `ResolutionSelector` (default 640×480, switchable at runtime).

### 2. Y-plane upload

- Upload the texture as single-channel `GL_LUMINANCE`, with `GL_UNPACK_ALIGNMENT = 1`.
- When `rowStride` differs from the width, copy and pack row by row to eliminate the alignment padding at the end of each row.

### 3. Edge detection (Sobel)

`BLUR` first applies a 3×3 Gaussian blur to the grayscale image (center weight 0.25, the four edge neighbors 0.125, the diagonals 0.0625). The Sobel gradient magnitude is then computed for each pixel over its 3×3 neighborhood:

```glsl
// SOBEL_FRAGMENT (excerpt)
float tl = texture2D(uTexture, vTexCoord + vec2(-uTexelSize.x, -uTexelSize.y)).r * 255.0;
// … tc / tr / ml / mr / bl / bc / br likewise …
float gx = -tl + tr - 2.0 * ml + 2.0 * mr - bl + br;
float gy = -tl - 2.0 * tc - tr + bl + 2.0 * bc + br;
float mag = sqrt(gx * gx + gy * gy);
gl_FragColor = vec4(mag / 1440.0, 0.0, 0.0, 1.0);
```

The magnitude is normalized by dividing by 1440 (with 255 gray levels, the maximum Sobel magnitude is about 4 × 255 × √2 ≈ 1442).

### 4. Dual-threshold outline coloring

```glsl
// COLOR_FRAGMENT (excerpt)
float mag = texture2D(uMagTexture, vTexCoord).r * 1440.0;
if (mag < uLowThreshold) {
    gl_FragColor = vec4(0.0);        // below the low threshold: black
    return;
}
if (mag >= uHighThreshold) {
    gl_FragColor = vec4(               // above the high threshold: pure outline color
        uContourColor.r, uContourColor.g, uContourColor.b, uContourColor.a
    );
    return;
}
float t = (mag - uLowThreshold) / (uHighThreshold - uLowThreshold);
float green = (uWeakGreenMin + t * (255.0 - uWeakGreenMin)) / 255.0;
float alpha = (uWeakAlphaMin + t * (255.0 - uWeakAlphaMin)) / 255.0;
gl_FragColor = vec4(0.0, green, 0.0, alpha);   // in between: gradient of green and alpha
```

### 5. Display and cleanup

- The default buffer of the TextureView's SurfaceTexture is set to 480×640.
- After the preview is turned off, clear the picture to pure black (black emits no light on the glasses display) to avoid ghosting.
- After each frame is rendered, call `makeNotCurrent()` to release the EGL context and avoid conflicts with other threads.

## Parameters and tuning

| Parameter | Default | Description |
|-----------|---------|-------------|
| Output resolution | 480×640 | Same as the screen |
| Rotation angle | 270° | Actual rotation of the Rokid Glasses camera |
| Low threshold `uLowThreshold` | 48 | Gradients below this value are treated as noise |
| High threshold `uHighThreshold` | 96 | Gradients above this value are strong edges |
| Outline color `uContourColor` | (0, 1, 0, 1) | Green |
| Weak-edge starting values | alpha 64 / green 64 | Intermediate gradients fade by strength |

Lowering the low threshold detects more weak edges (and more noise with them). A stronger blur (e.g. a 5×5 kernel) reduces noise further, at the cost of thicker edges.

## Adapting to the picture size

The current sample is a **full-screen portrait** implementation: the render output is fixed at 480×640 (the screen resolution), and the camera frame is rotated by a fixed 270° and mapped by nearest neighbor onto the whole output. This works as-is for:

- Full-screen immersive portrait apps (picture size identical to the glasses display)

However, **the render output does not have to equal the screen resolution**. An app's picture size is determined by its window and View. Common cases where it differs:

| Scenario | Example picture sizes |
|----------|-----------------------|
| The preview occupies only part of the screen (a horizontal strip / a UI control area below / a status bar) | 480×320, 480×480, 300×400 |
| Non-full-screen window | Any size |

Reusing the sample's fixed output directly leads to a **non-uniformly stretched, distorted** picture (output aspect ratio ≠ View aspect ratio) and to unnecessary rendering cost (still computing at full screen when the View is smaller than 480×640).

Adaptation principles (the pipeline structure stays the same):

1. **The output size follows the View.** Use the `width/height` from the `onSurfaceTextureAvailable` callback (or the actual Surface size) as the reference, and derive the FBO textures, `glViewport`, and `surface.setDefaultBufferSize()` from it. 480×640 is only the default for full screen.
2. **Adapt the aspect ratio.** In the SAMPLE stage, center-crop with `scale = min(srcW/outW, srcH/outH)` (cropping away the excess picture), or letterbox proportionally (leaving black bars — black emits no light on the glasses display, so this costs nothing extra), to avoid the stretching caused by direct nearest-neighbor mapping.
3. **Choose the camera resolution by aspect ratio.** Use `ResolutionSelector`'s aspect-ratio strategy (or filter the supported list manually) and prefer a mode whose aspect ratio matches the output, avoiding wasted pixels and bandwidth.

After adapting along these lines, the sample's FBO ping-pong pipeline, shaders, and gesture logic need no changes — only the output size and the coordinate-mapping parameters change.

## Performance and caveats

- The glasses are a low-power Android Go device: keep the output resolution fixed to the target picture size (see "Adapting to the picture size"), process only the Y plane, and use a single thread + `KEEP_ONLY_LATEST` to avoid whole-frame YUV conversion.
- Edge detection alone needs no color information; skipping the UV planes saves about 2/3 of the texture bandwidth.
- The rotation angle is a fixed device value (measured as 270° on a real device). The list of camera-supported resolutions varies by firmware — rely on measurements from a real device.
- To overlay the outlines on the original picture, also output the grayscale image in the SAMPLE stage and alpha-blend it with the outline result; the pipeline structure stays the same.

## Sample project

A complete, runnable implementation is available in the **CameraPreviewOutliningSample** sample project (package name `com.rokid.cameragpushader`):

- Zip: <https://rokid-ota.oss-cn-hangzhou.aliyuncs.com/toB/Document/CXR_Bare/CameraPreviewOutliningSample.zip>

| File | Content |
|------|---------|
| `gl/CameraEdgeView.kt` | TextureView + EGL + CameraX binding, Y-plane upload, and the frame loop |
| `gl/GpuPipeline.kt` | The FBO ping-pong 5-stage pipeline and all parameters |
| `gl/GpuShaders.kt` | Source of all GLSL shaders |
| `gl/ShaderProgram.kt` | Shader compile-and-link wrapper |
| `MainActivity.kt` | Gesture wiring: two-finger single tap switches resolution, one-finger forward swipe turns the preview on, one-finger back swipe turns it off |

For how to listen for these gestures, see [Buttons, Wearing, and Folding](./key-broadcasts.md).
