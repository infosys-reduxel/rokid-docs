# CXR-L SDK Release Notes

_Source: https://developerdoc.rokid.com/sdk (Chinese; official Rokid changelog, CXR-L card, re-fetched 2026-12-17). The v1.1.2, v1.0.4 (official part), v1.0.3, v1.0.2 and v1.0.1 entries follow that changelog. The detailed v1.0.4 API listing is still sourced from a binary diff of the Maven AARs (2026-06-25)._

The CXR-L SDK (Android/iOS) is a developer toolkit for extending the scenarios of the Rokid AI app. The Rokid AI app establishes the connection to Rokid Glasses; developers integrate the CXR-L SDK into their own apps to access the Glasses' I/O capabilities — image, audio, display, and command channels — through the Rokid AI app.

## v1.1.2 — portal changelog dated 2026-09-08

> Source: official Rokid changelog at `https://developerdoc.rokid.com/sdk` (CXR-L card, fetched 2026-12-17), plus the v1.1.2 documentation landing page at `https://custom.rokid.com/prod/rokid_web/84feb39f8ef141b0ad0326f902ab881f/pc/cn/fa92e9303bc848e6b4a20c062f2c792b.html` and the `client-l-1.1.2.pom` on Rokid Maven (both fetched 2026-12-17). Summarized, not a verbatim translation.

**Theme: architecture rewrite — a new session-manager API replaces the 1.0.x `CXRLink` flow.** The rest of this repository's CXR-L material ([intro.md](intro.md), [api-reference.md](api-reference.md)) still documents the 1.0.x API and has **not** yet been refreshed for 1.1.x.

**Official changelog (summary):**

| # | Change |
|---|--------|
| 1 | Android `client-l` moves to 1.1.2. Fixes a link timeout (`LINK_TIMEOUT`) on the first `CUSTOM_VIEW` session connection. |
| 2 | Architecture refactor: the phone app no longer talks to the glasses directly; everything is relayed through the Rokid AI App (authorize → establish link → call capabilities). |
| 3 | Session creation is decoupled from connection. A five-state machine is introduced: Idle / Starting / Started / Paused / Terminating. |
| 4 | Authorization becomes scope-based (`GlassPermission`); the "grant everything" authorization is removed. |
| 5 | `CUSTOM_APP` sessions gain a `glassesApkPath` setting — the glasses-side APK is installed automatically on connect. The default AI intercept mode changes to the foreground mode. |
| 6 | Audio is unified to PCM 16 kHz / mono / 16-bit; photos are unified to WebP encoding. |
| 7 | The sample project is rebuilt as `CxrlSample` (MVVM, single Activity) and offered as an OSS download; iOS moves to `RGCxrClient` 1.1.1.1. |

**API surface named by the official 1.1.2 docs** (names only — signatures have not been verified against the AAR; see the upstream docs before relying on them):

| Area | Identifiers |
|------|-------------|
| Entry point | `CxrSessionManager.getInstance(context)` (singleton), `requestAuthorization`, `create(config)`, `checkRokidAppCompatibility` |
| Session config | `SessionConfig` with `sessionType` (`SessionType.CUSTOM_VIEW` / `CUSTOM_APP`), `aiInterceptMode` (e.g. `AiInterceptMode.ALLOW_WITH_PAUSE`), `timeouts` (`SessionTimeouts`), `viewData`; for `CUSTOM_APP`: `glassesPackageName`, `glassesActivityName`, `glassesApkPath` |
| Session | `connect(token)`, `close()`, `addLifecycleCallback(ISessionLifecycleCbk)` |
| Lifecycle callback | `ISessionLifecycleCbk`: `onSessionStarted`, `onSessionPaused(PausedReason)`, `onSessionResumed`, `onSessionTerminating(TerminatingReason, gracePeriodMs)`, `onSessionClosed(CloseReason)` |
| Capabilities | `startAudioStream` / `stopAudioStream` (`IAudioCallback.onAudioReceived`), `takePhoto(width, height, quality)` (`IImageCallback.onImageReceived`, WebP), `setGlassBrightness` / `setGlassVolume` (0–100), `queryGlassesInfo`, `customViewUpdate(updateJson)`, `sendCustomCmd(cmd, payload, stream)` (`CUSTOM_APP` only) |

**Behavioral notes from the official docs:**

- Capability APIs may only be called in the **Started** state. A successful `connect(token)` does not mean the session is usable — wait for `onSessionStarted`.
- There is no separate error state; failures are reported as enum reasons on the pause / terminate / close callbacks.
- Brightness and volume control are available as soon as the session is Started; audio and photo additionally need the glasses-side scene to be built; custom commands need a `CUSTOM_APP` session with the glasses app open, and are not available under `CUSTOM_VIEW`.
- Rokid AI App compatibility should be taken from `checkRokidAppCompatibility` rather than hard-coded. The docs state the SDK's current check threshold is AI App 1.11.0 (and note that an internal display string still reading 1.9.0 is a known flaw).

**Build requirements (official 1.1.2 docs):** Android `minSdk 28`, `targetSdk 34`, Kotlin 1.9+, AGP 8.2+, Java 17.

**Dependencies (`client-l-1.1.2.pom`):** `cxr-service-bridge:1.0-20260715.121510-107`, `kotlin-stdlib:1.9.0`, `gson:2.10.1`, `kotlinx-coroutines-android:1.9.0`.

**Samples (official 1.1.2 docs):** Android `CxrlSample`, iOS `CXRClientDemo` (CocoaPods / `RGCxr` source module), glasses-side `CXRSWithCXRLSample` (CXR-S, used with `CUSTOM_APP` + custom commands).

**iOS:** `pod 'RGCxrClient', '1.1.1.1'`. The docs describe the same gating as Android (capabilities only after the session is built) and a four-state view (available / started / paused / unavailable); `CxrClient.makeLink(appDisplayName:)` is a class method.

### v1.1.0 and v1.1.1 — Maven only

`client-l:1.1.0` and `client-l:1.1.1` are listed in `maven-metadata.xml` on Rokid Maven (checked 2026-12-17; `<release>` is 1.1.2) but have no entry in the official portal changelog, which goes straight from v1.0.4 to v1.1.2. Their contents have not been analyzed here.

## v1.0.4 — Maven 2026-06-18; portal changelog dated 2026-06-25

> **Official changelog (fetched 2026-12-17):** Rokid has since published a v1.0.4 entry on `https://developerdoc.rokid.com/sdk`. It lists two items only: **volume control added** and **brightness control added**. This matches the `setGlassVolume` / `setGlassBrightness` additions found in the binary diff below.
>
> **Everything else in this section is provisional — reconstructed, not official.** Reconstructed from a binary diff of `client-l:1.0.3` and `client-l:1.0.4` AARs (downloaded 2026-06-25 from `https://maven.rokid.com/repository/maven-public/com/rokid/cxr/client-l/`). At the time of the diff Rokid had not yet published a portal changelog for this release. AAR size: 70,543 bytes vs 65,494 bytes for v1.0.3 (+7.7 %).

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
