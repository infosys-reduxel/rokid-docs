# CXR-L SDK Release Notes

_Source: official Rokid changelog at <https://developerdoc.rokid.com/sdk?lang=zh> (CXR-L card, "更新内容" panel) and the CXR-L documentation "版本历史" (Version History) chapter at <https://custom.rokid.com/prod/rokid_web/84feb39f8ef141b0ad0326f902ab881f/pc/cn/fa92e9303bc848e6b4a20c062f2c792b.html?documentId=2b189da5908f4e48b2d1b749a38888a5> (Chinese, both fetched 2026-12-04). Maven facts (version list, POM dependencies) read from `https://maven.rokid.com/repository/maven-public/com/rokid/cxr/client-l/` on 2026-12-04. The v1.0.4 and v1.0.3 "technical findings" subsections are reverse-engineered from binary diffs of the Maven AARs and are marked as such._

The CXR-L SDK (Android/iOS) is a developer toolkit for extending the scenarios of the Rokid AI app. The Rokid AI app establishes the connection to Rokid Glasses; developers integrate the CXR-L SDK into their own apps to access the Glasses' I/O capabilities — image, audio, display, and command channels — through the Rokid AI app.

## Current versions (upstream, as of 2026-12-04)

The Android and iOS release lines are versioned independently and are **not aligned** with each other. Per the upstream Version History chapter, Android `1.1.2` and iOS `1.1.1.1` are each the latest release on their own line; the numbers do not indicate relative recency across platforms.

| Platform | Dependency coordinate | Current version | Upstream doc baseline |
| --- | --- | --- | --- |
| Android | `com.rokid.cxr:client-l` | `1.1.2` (recommended) | `1.1.0` |
| iOS | `RGCxrClient` (CocoaPods) | `1.1.1.1` | `1.1.1.1` |

```kotlin
implementation("com.rokid.cxr:client-l:1.1.2")
```

iOS: `pod 'RGCxrClient', '1.1.1.1'` (requires the Rokid private specs source; see the upstream "iOS: SDK 导入" chapter).

Maven `maven-metadata.xml` for `client-l` (lastUpdated `20261105064636`) lists `<release>1.1.2</release>` with release versions `1.1.0`, `1.1.1`, and `1.1.2` after `1.0.4`.

> **The v1.1.x line is a different API from v1.0.x.** Upstream documents v1.1.x around `CxrSessionManager` / `CxrSession` / `SessionConfig` / `ISessionLifecycleCbk` (package `com.rokid.cxr.session`), not the `CXRLink` / `ExternalAppClient` classes described in [api-reference.md](api-reference.md). The local API reference and [intro.md](intro.md) still describe the v1.0.x API; the v1.1.x documentation set has not yet been translated into this repository.

## v1.1.2 — portal updated 2026-09-08

> Source: official Rokid changelog (portal landing page and Version History chapter, fetched 2026-12-04).

**Portal changelog (V1.1.2, 更新时间 2026.09.08)** — the portal entry summarizes the whole 1.1.x line:

1. Android `client-l` upgraded to 1.1.2; fixes a connection timeout (`LINK_TIMEOUT`) on the first `CUSTOM_VIEW` session.
2. Architecture refactor: the phone no longer connects to the glasses directly; everything is relayed through the Rokid AI App (authorize → establish link → call capabilities).
3. Session creation is decoupled from connection, and a five-state state machine is introduced (Idle / Starting / Started / Paused / Terminating).
4. Authorization is now scope-based (`GlassPermission`); blanket (full) authorization is removed.
5. The `CUSTOM_APP` scene gains a `glassesApkPath` configuration, and the glasses-side APK is installed automatically on connect; the AI intercept mode default changes to foreground mode.
6. Audio is unified to PCM 16 kHz / mono / 16-bit; photo capture is unified to WebP encoding.
7. The sample project is restructured as `CxrlSample` (MVVM, single Activity) with an OSS download; iOS is upgraded to `RGCxrClient` 1.1.1.1.

**Version History chapter — 1.1.2:**

- Fixes a possible `LINK_TIMEOUT` (connection timeout) when a session is first created with the `CUSTOM_VIEW` scene.
- Projects on `1.1.0` / `1.1.1` are advised to upgrade to `1.1.2`. As a temporary workaround without upgrading, complete one connection with the `CUSTOM_APP` scene first and then switch to `CUSTOM_VIEW`.

**Requirements stated by the upstream v1.1.2 docs** (CXR-L "简介" and "Android：SDK 导入" chapters, fetched 2026-12-04):

- Android: `minSdk 28`, `targetSdk 34`, Kotlin 1.9+, AGP 8.2+, Java 17.
- Rokid AI App (mainland China) or Hi Rokid (overseas) must be installed in a compatible version; use the return value of `checkRokidAppCompatibility` rather than hard-coding a version string. Upstream states the SDK's current check threshold is 1.11.0, and that the SDK's internal display string of 1.9.0 is a known implementation flaw.
- The manifest `<queries>` block lists `com.rokid.sprite.aiapp`, `com.rokid.sprite.global.aiapp`, and `com.rokid.uxr`.

**Maven POM dependencies** (read from the published POMs on 2026-12-04):

| Dependency | v1.1.0 | v1.1.1 | v1.1.2 |
|------------|--------|--------|--------|
| `cxr-service-bridge` | not declared | `1.0-20260715.121510-107` (compile) | `1.0-20260715.121510-107` (compile) |
| `kotlin-stdlib` | `1.6.0` | `1.9.0` | `1.9.0` |
| `gson` | `2.10.1` | `2.10.1` | `2.10.1` |
| `kotlinx-coroutines-android` | `1.6.4` | `1.9.0` | `1.9.0` |

## v1.1.1

> Source: official Version History chapter (fetched 2026-12-04). Upstream gives no release date for 1.1.1.

Changes relative to 1.1.0:

- The `CUSTOM_APP` scene configuration gains a `glassesApkPath` field (APK path on the phone side).
- `CUSTOM_VIEW` icon delivery now goes through the viewData data chain; the old icon API is removed.
- The AI intercept mode default changes from "background mode" to "foreground mode".

## v1.1.0

> Source: official Version History chapter (fetched 2026-12-04). The chapter gives the release time as "2026.6.25". Note that the portal landing-page changelog gives the same date (2026.06.25) for V1.0.4; both are reproduced here as published.

Changes relative to v1.0.4.

**Mental-model changes:**

1. **Direct glasses connection removed.** The "app connects directly to the glasses" path is no longer used; everything is relayed through the Rokid AI App (authorize → establish link → call capabilities).
2. **Simplified session creation.** Session creation is decoupled from connection (create first, connect afterwards).
3. **Narrower authorization scope.** Authorization is scope-based (`GlassPermission`); blanket authorization is removed.
4. **Sample project restructured.** Capability pages talk to the SDK session directly instead of going through an intermediate layer; session instances are created and released with the page lifecycle.
5. **Explicit capability gating.** The differences in capability support between `CUSTOM_VIEW` and `CUSTOM_APP` are stated explicitly in each chapter.

**Platform update details** (table reproduced as published; "same" renders upstream's "同左"):

| Dimension | Android | iOS |
| --- | --- | --- |
| State machine | Five states: Idle / Starting / Started / Paused / Terminating | (cell empty upstream) |
| Authorization | `authenticate(scopes:completion:)` scope-based authorization | same |
| `CUSTOM_VIEW` | viewData JSON data chain + icon delivery | same |
| `CUSTOM_APP` | Automatic installation of the glasses-side APK (`glassesApkPath`) | same |
| Audio | Single PCM stream, 16 kHz / mono / 16-bit | same |
| Photo | Returned WebP-encoded | same |
| Keys | Reported through the glasses-side CXR-S (`rk_custom_key`) | same |

> The portal quick-start for iOS describes a four-state model (`available` / `started` / `paused` / `unavailable`) that it calls consistent with Android's, while the Android chapters describe five states. Both statements are upstream's; this repository has not reconciled them.

### Migration notes (v1.0.x → v1.1.0)

- The phone no longer connects to the glasses directly: install and authorize the Rokid AI App first; the app then relays through the SDK.
- `authStatePublisher`'s `authenticated(token:)` carries the token and `expiresAt`; adapt your code to handle expiry.
- App-management APIs (`openApp` / `closeApp` / `startApp` / `stopApp` / `uninstallApp`, etc.) are no longer provided; use "`glassesApkPath` preset + automatic install on connect" instead.
- Photo output changes from JPEG to WebP throughout; decode as WebP when reading and displaying.

### Known implementation flaws (confirmed upstream)

- Audio capture is always PCM 16 kHz / mono / 16-bit (verified on a real device upstream); configuring the sample-rate parameter does not change the actual format.
- Photos are WebP-encoded (verified on a real device upstream); the file-name extension may not match the encoding, so rely on the decoded result.
- With Rokid AI App v1.9.0, the connection state display may falsely report "connected"; trust the SDK state callbacks.
- For `LINK_LOST` recovery, the uniformly recommended and most robust path is to re-authorize.

## v1.0.4 — published 2026-06-18

> **Official changelog (portal, fetched 2026-12-04):** V1.0.4, 更新时间 2026.06.25 — (1) adds volume control; (2) adds brightness control. The Version History chapter additionally notes for v1.0.4 that the glasses-side sample project `CXRSWithCXRLSample` was first released with the documentation. The detail below predates the official entry and is retained as reverse-engineered reference.

> **Provisional — not an official Rokid changelog.** Reconstructed from a binary diff of `client-l:1.0.3` and `client-l:1.0.4` AARs (downloaded 2026-06-25 from `https://maven.rokid.com/repository/maven-public/com/rokid/cxr/client-l/`). Rokid had not published a portal changelog for this release as of 2026-06-25 (one has since been published; see above). AAR size: 70,543 bytes vs 65,494 bytes for v1.0.3 (+7.7 %).

**Theme: structured session lifecycle callbacks and direct device controls.**

**New interfaces:**

- `com.rokid.cxr.link.callbacks.ICXRSessionCbk` — session lifecycle callback interface.

  | Method | Parameter | Description |
  |--------|-----------|-------------|
  | `onSessionAvailable` | `CXRSessionReason` | Session became available (glasses and link ready for use). |
  | `onSessionStart` | `CXRSessionReason` | Session started (app's scene is now active). |
  | `onSessionPause` | `CXRSessionReason` | Session paused (e.g. OS overlay took over; scene suspended). |
  | `onSessionUnavailable` | `CXRSessionReason` | Session became unavailable (link disconnected or glasses idle). |

  > **Breaking change for implementors of `ICXRSessionCbk`.** Any class implementing this interface must provide all four methods.

**New enums:**

- `com.rokid.cxr.link.utils.CxrDefs$CXRSessionReason` — reason code passed to all `ICXRSessionCbk` callbacks.

  | Constant | Description |
  |----------|-------------|
  | `SESSION_GLASS_READY` | Glasses signalled ready state. |
  | `SESSION_GLASS_IDLE` | Glasses entered idle / standby. |
  | `SESSION_LINK_CONNECT` | CXR link connected. |
  | `SESSION_LINK_DISCONNECT` | CXR link disconnected. |
  | `SESSION_SCREEN_OFF` | Glasses display turned off. |
  | `SESSION_AI_START` | On-device AI session started. |
  | `SESSION_AI_STOP` | On-device AI session stopped. |
  | `SESSION_SCENE_TAKEOVER` | Another scene took over the display. |
  | `SESSION_OTHER` | Other / unspecified reason. |

- `com.rokid.cxr.link.utils.CxrDefs$CXRSessionState` — current session state, queryable via `getCXRSessionState()`.

  | Constant | Meaning |
  |----------|---------|
  | `SessionAvailable` | Session is available and ready. |
  | `SessionStart` | Session is active. |
  | `SessionPause` | Session is paused. |
  | `SessionUnavailable` | Session is unavailable. |

**New public methods on `ExternalAppClient` / `CXRLink`:**

- `boolean configCXRSession(CxrDefs.CXRSession, ICXRSessionCbk)` — 2-argument overload of the existing `configCXRSession(CXRSession)`. Registers a session lifecycle callback at the same time as configuring the session type. The 1-argument overload remains available.
- `CxrDefs.CXRSessionState getCXRSessionState()` — query the current session state.
- `boolean setGlassBrightness(int)` — set the glasses display brightness level programmatically.
- `boolean setGlassVolume(int)` — set the glasses speaker volume level programmatically.

**AndroidManifest change:**

`targetSdkVersion` attribute removed from the `<uses-sdk>` element in the AAR manifest (was `"28"`). The `minSdkVersion` remains `"28"`. This is an AAR-level declaration only; host apps are unaffected.

**Dependency changes vs v1.0.3:** None — `cxr-service-bridge:1.0-20260522.063600-105`, `kotlin-stdlib:1.6.0`, and `gson:2.10.1` are unchanged.

## v1.0.3 — published 2026-06-02

> Source: official Rokid changelog at `https://developerdoc.rokid.com/sdk` (CXR-L tab, fetched 2026-06-11).

`com.rokid.cxr:client-l:1.0.3` was uploaded to Maven on 2026-06-02 (AAR size: 65,494 bytes vs 57,145 bytes for 1.0.2, +14.6 %).

**Official changelog:**

1. Android `client-l` upgraded to 1.0.3.
2. Required companion app: when integrating `client-l:1.0.3`, Rokid AI App (China mainland) must be ≥ 1.7.14.
3. Documentation v1.0.3 rewritten from a developer-integration perspective, with unified "session construction" (会话构建) terminology throughout.
4. Android on-device Custom View chapter supplemented with a CustomView JSON Schema (LinearLayout, TextView, ImageView, RelativeLayout).
5. On-device CXR-S integration documentation merged into the CXR-L doc: SDK import, custom app integration, custom commands, key and broadcast chapters.
6. New reference sample apps published with OSS download archive: mobile-side `RenewCXRLSample` (`com.rokid.renewcxrlsample`) and glasses-side `CXRSWithCXRLSample` (`com.rokid.cxrswithcxrl`).
7. iOS documentation and sample remain at v1.0.1 — the version of iOS-specific chapters follows each platform chapter's own timeline.

**Additional technical findings (binary diff of v1.0.2 → v1.0.3 AAR):**

**New class:**

- `com.rokid.cxr.link.utils.GlassInfo` — data class representing a snapshot of connected-glasses state.

  | Field | Type | Description |
  |-------|------|-------------|
  | `deviceName` | `String` | Advertised Bluetooth device name |
  | `batteryLevel` | `int` | Battery level (0–100) |
  | `sound` | `int` | Current speaker volume level |
  | `brightness` | `int` | Display brightness level |
  | `systemVersion` | `String` | Glasses firmware / OS version string |
  | `ischarging` | `boolean` | Whether the glasses are on charge |
  | `sn` | `String` | Device serial number |
  | `wearingStatus` | `String` | Wearing-state descriptor (raw; see `onGlassWearingStatus`) |

**New callbacks on `ICXRLinkCbk`:**

- `void onGlassDeviceInfo(GlassInfo info)` — fired when the SDK receives a device-state update from the glasses. Provides a structured snapshot instead of discrete per-field queries.
- `void onGlassWearingStatus(boolean isWearing)` — fired when the glasses detect a wearing / not-wearing transition (via proximity / IMU sensor).
- `void onGlassAiInterrupt(boolean interrupted)` — fired when an in-progress AI session on the glasses is interrupted (e.g. by a system event or OS overlay).

  > **Breaking change for implementors of `ICXRLinkCbk`.** Any class implementing this interface must now implement the three new methods. Add empty stubs if the behaviour is not needed.

**AndroidManifest change:**

The AAR's `<queries>` block now also declares `com.rokid.sprite.global.aiapp` (in addition to the existing `com.rokid.sprite.aiapp`). This suggests Rokid has introduced or renamed the on-device AI app package for a new hardware variant or region — the SDK will now resolve to either package name when binding the AIDL service.

**Dependency changes vs v1.0.2:**

| Dependency | v1.0.2 | v1.0.3 |
|------------|--------|--------|
| `cxr-service-bridge` | `1.0-20260212.103714-88` | `1.0-20260522.063600-105` |
| `kotlin-stdlib` | `2.1.0` | `1.6.0` |
| `gson` | `2.10.1` | `2.10.1` |

> **Note on kotlin-stdlib downgrade.** The Kotlin stdlib runtime dependency was downgraded from 2.1.0 to 1.6.0. Apps that relied on the transitive Kotlin 2.x stdlib should declare their own `kotlin-stdlib` dependency at the desired version to avoid being silently downgraded by dependency resolution.

## v1.0.2 — published 2026-05-20

> Source: official changelog at `https://developerdoc.rokid.com/sdk` (CXR-L tab, fetched 2026-06-06).

`com.rokid.cxr:client-l:1.0.2` was uploaded to Maven on 2026-05-19. Rokid published the official changelog on 2026-05-20.

**Android changes:**

1. Android `client-l` upgraded to 1.0.2.
2. **Auth API change:** `requestAuthorization` now requires a `GlassPermission` array (e.g. microphone, camera, media). If the user has already authorized, the call can return a `Pair` synchronously — parse the token directly from that.
3. **`sendCustomCmd` enhancement:** now accepts a `Caps` object directly (in addition to the existing form).
4. `CXRLSample` updated to reflect the above API changes.

**iOS changes (RGCxrClient 1.0.2):**

5. iOS `RGCxrClient` upgraded to 1.0.2 via CocoaPods; requires the Rokid specs source to be configured in your `Podfile`.
6. App startup: `CxrClient.initialize(mode:options:)` now explicitly distinguishes `customApp` / `customView` session modes.
7. Auth scopes changed from string constants to SDK permission enums (e.g. `.microphone`).
8. Most capability APIs now return `RGCxrClientError?` synchronously. `sendCustomCmd` sends without a completion callback; subscribe to events via `notifyEventPublisher`.
9. `ios_cxr_l_sample` updated to reflect the above API changes.

## v1.0.1 — 2026-05-07

1. Initial SDK release.
2. Support for obtaining authorization from the Rokid AI app.
3. Support for creating on-device custom View scenes.
4. Support for creating on-device custom app scenes.
5. Support for accessing on-device audio.
6. Support for capturing photos through the glasses.
7. Support for custom-command exchange with on-device custom apps.
