# Buttons, Wearing, and Folding (Bare-Metal)

> Source: <https://custom.rokid.com/prod/rokid_web/ff28c865a9634876be98cbc293588460/pc/cn/a38e99d9ab364a13abd506f6cfed2856.html?documentId=89cdeabac11f493bab24eac21150b984> ("按键与佩戴和折叠", Chinese, fetched 2026-11-30)
>
> **Doc version: v1.0.0 (2026-06-05)**. The [legacy section](#legacy-reference-implementation-doc-v001) at the end of this page is retained from doc v0.0.1 (2026-03-01, fetched 2026-05-29 from <https://custom.rokid.com/prod/rokid_web/57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/13083daf77dd40bf84cf5c59711e987a.html>).

This page covers the input events Rokid Glasses delivers to a bare-metal Android app — temple-button and touchpad events, plus wearing and temple-folding state — and how to receive them. See the [Bare-Metal Development Guide](./development-guide.md) for context.

## Overview

Rokid Glasses provide two kinds of input events to bare-metal apps:

- **System broadcasts**: the temple function button, touchpad (TouchPad) two-finger gestures (double tap, forward swipe, back swipe, long press), and the touchpad one-finger long press. You must register a `BroadcastReceiver` dynamically to receive them.
- **Standard `KeyEvent`s**: touchpad one-finger single tap, one-finger double tap, two-finger single tap, one-finger long press, and one-finger forward / back swipe (a `KeyEvent` sequence of two consecutive keys). Handle these in the Activity's `dispatchKeyEvent` / `onKeyDown` / `onKeyUp`.

The sections below list the **Action / Extra / KeyCode** of each event and how to hook it up.

## Wearing and folding

### Wearing-state change

| Item | Value |
|------|-------|
| Action | `com.rokid.sprite.ACTION_TAKE_STATUS_CHANGED` |
| Extra | `glasses_take_state` (String): `"1"` worn, `"0"` taken off |

### Temple unfold / fold

| Item | Value |
|------|-------|
| Action | `com.rokid.sprite.ACTION_LEG_STATUS_CHANGED` |
| Extra | `glasses_leg_state` (String): `"1"` unfolded, `"0"` folded |

### Example

```kotlin
ContextCompat.registerReceiver(
    context,
    receiver,
    IntentFilter().apply {
        addAction("com.rokid.sprite.ACTION_TAKE_STATUS_CHANGED")
        addAction("com.rokid.sprite.ACTION_LEG_STATUS_CHANGED")
    },
    ContextCompat.RECEIVER_EXPORTED,
)
// onReceive: intent.getStringExtra("glasses_take_state"), etc.
```

## Function button and touchpad (system broadcasts)

The glasses run **Android 12 (API 31)**. When registering broadcasts dynamically, `ContextCompat.registerReceiver(..., ContextCompat.RECEIVER_EXPORTED)` is recommended. When the app's **targetSdk is ≥ 33**, the exported flag must be declared explicitly; `ContextCompat` works correctly on the API 31 glasses.

The broadcasts are sent only to receivers that have been **registered dynamically**.

### Temple function button

| Event | Action | Notes |
|-------|--------|-------|
| Single click | `com.android.action.ACTION_SPRITE_BUTTON_CLICK` | |
| Down | `com.android.action.ACTION_SPRITE_BUTTON_DOWN` | |
| Up | `com.android.action.ACTION_SPRITE_BUTTON_UP` | Not sent if a long press has already been triggered |
| Double click | `com.android.action.ACTION_SPRITE_BUTTON_DOUBLE_CLICK` | |
| Triple click | `com.android.action.ACTION_BOLON_PAIRING` | Triggers Bluetooth pairing |
| Long press | `com.android.action.ACTION_SPRITE_BUTTON_LONG_PRESS` | Enters the power-off flow by default; can be intercepted with `abortBroadcast` |
| Very long press | `com.android.action.ACTION_SPRITE_BUTTON_VERY_VERY_LONG_PRESS` | |

### Touchpad broadcasts (one-finger long press and two-finger gestures)

| Event | Action |
|-------|--------|
| Touchpad one-finger long press | `com.android.action.ACTION_AI_START` |
| Two-finger double tap | `com.android.action.ACTION_TWO_FINGER_DOUBLE_TAP` |
| Two-finger forward swipe | `com.android.action.ACTION_TWO_FINGER_SWIPE_FORWARD` |
| Two-finger back swipe | `com.android.action.ACTION_TWO_FINGER_SWIPE_BACK` |
| Two-finger long press (Settings) | `com.android.action.ACTION_SETTINGS_KEY` |

The two-finger single tap is not delivered as a broadcast: on the glasses firmware it is reported as a **`KeyEvent`** (`KEYCODE_NOTIFICATION`, keyCode 83). See below for how to listen for it.

The touchpad one-finger single tap and double tap are received as **`KeyEvent`s** (`KEYCODE_ENTER` / `KEYCODE_BACK`). The one-finger long press produces both **`KEYCODE_PROG_BLUE`** and the **`ACTION_AI_START`** broadcast; either path can be consumed — see the example below.

### Registration and `KeyEvent` example

```kotlin
ContextCompat.registerReceiver(
    context,
    keyReceiver,
    IntentFilter().apply {
        priority = IntentFilter.SYSTEM_HIGH_PRIORITY
        addAction("com.android.action.ACTION_SPRITE_BUTTON_CLICK")
        addAction("com.android.action.ACTION_SPRITE_BUTTON_LONG_PRESS")
        addAction("com.android.action.ACTION_AI_START")
        addAction("com.android.action.ACTION_TWO_FINGER_SWIPE_FORWARD")
        // … other actions: see the tables above
    },
    ContextCompat.RECEIVER_EXPORTED,
)

override fun onKeyUp(keyCode: Int, event: KeyEvent?): Boolean {
    if (keyCode == KeyEvent.KEYCODE_ENTER && event?.repeatCount == 0) {
        // Touchpad one-finger single tap
        return true
    }
    return super.onKeyUp(keyCode, event)
}

override fun onKeyDown(keyCode: Int, event: KeyEvent?): Boolean {
    when (keyCode) {
        KeyEvent.KEYCODE_BACK -> {
            // Touchpad one-finger double tap / Back
            return true
        }
        KeyEvent.KEYCODE_PROG_BLUE -> {
            // Touchpad one-finger long press (coexists with the ACTION_AI_START broadcast)
            return true
        }
        KeyEvent.KEYCODE_NOTIFICATION -> {
            // Touchpad two-finger single tap (keyCode 83, scanCode 204)
            return true
        }
        KeyEvent.KEYCODE_SETTINGS -> {
            // Touchpad two-finger long press (coexists with the ACTION_SETTINGS_KEY broadcast)
            return true
        }
    }
    return super.onKeyDown(keyCode, event)
}
```

For ordered broadcasts, call `abortBroadcast()` inside `onReceive`, before `goAsync` (it only takes effect for **ordered broadcasts**). This prevents the system default behavior (such as starting the AI or powering off) from being triggered. Non-ordered broadcasts cannot be aborted, but you can still consume the `KeyEvent` path inside your app.

### One-finger forward / back swipe (`KeyEvent` sequence)

The touchpad one-finger forward swipe and back swipe are reported as **two consecutive key-down events (a `KeyEvent` sequence)**; the two keys in a sequence are at most 500 ms apart:

| Gesture | Key sequence (keyCode) | Interval |
|---------|------------------------|----------|
| One-finger forward swipe | `KEYCODE_DPAD_RIGHT` (22) → `KEYCODE_DPAD_DOWN` (20) | ≤ 500 ms |
| One-finger back swipe | `KEYCODE_DPAD_LEFT` (21) → `KEYCODE_DPAD_UP` (19) | ≤ 500 ms |

If the two keys are not consecutive, or the interval times out, the sequence is invalid. It is recommended to also consume the first key of the sequence so that it does not leak into focus navigation. Example:

```kotlin
class SwipeDetector(
    private val onSwipeForward: () -> Unit,
    private val onSwipeBack: () -> Unit,
) {
    private var lastKeyCode = -1
    private var lastEventTime = 0L

    /** Call for every ACTION_DOWN (repeatCount == 0); returns true if consumed. */
    fun onKeyDown(keyCode: Int, eventTime: Long): Boolean {
        val prev = if (eventTime - lastEventTime <= MAX_INTERVAL_MS) lastKeyCode else -1
        lastKeyCode = keyCode
        lastEventTime = eventTime
        return when {
            prev == FORWARD_FIRST && keyCode == FORWARD_SECOND -> {
                onSwipeForward()
                reset()
                true
            }
            prev == BACK_FIRST && keyCode == BACK_SECOND -> {
                onSwipeBack()
                reset()
                true
            }
            // Also consume the first key of a sequence so it does not leak into focus navigation
            keyCode == FORWARD_FIRST || keyCode == BACK_FIRST -> true
            else -> false
        }
    }

    fun reset() {
        lastKeyCode = -1
        lastEventTime = 0L
    }

    companion object {
        private const val FORWARD_FIRST = KeyEvent.KEYCODE_DPAD_RIGHT   // 22
        private const val FORWARD_SECOND = KeyEvent.KEYCODE_DPAD_DOWN   // 20
        private const val BACK_FIRST = KeyEvent.KEYCODE_DPAD_LEFT       // 21
        private const val BACK_SECOND = KeyEvent.KEYCODE_DPAD_UP        // 19
        private const val MAX_INTERVAL_MS = 500L
    }
}

// Wiring it into the Activity:
override fun dispatchKeyEvent(event: KeyEvent): Boolean {
    if (event.action == KeyEvent.ACTION_DOWN && event.repeatCount == 0) {
        if (swipeDetector.onKeyDown(event.keyCode, event.eventTime)) {
            return true
        }
    }
    return super.dispatchKeyEvent(event)
}
```

## Caveats

- Do not rely on actions that are not listed in this document.
- The two-finger single tap is currently ***not supported***.
- The one-finger forward / back swipes are key-sequence events, so you need to maintain the sequence state yourself. If your app uses focus navigation, be sure to consume the first key of the sequence.

> **Upstream inconsistency (reproduced as published).** The second caveat above says the two-finger single tap is currently not supported, while the body of the same upstream page says it is reported as `KEYCODE_NOTIFICATION` (keyCode 83, scanCode 204), and the [Camera Preview Outlining](./camera-preview-outlining.md) sample uses a two-finger single tap to switch resolution. Upstream does not resolve this; verify on your firmware before depending on the gesture.

## Legacy reference implementation (doc v0.0.1)

> Everything in this section is retained from the earlier upstream doc **v0.0.1 (2026-03-01)** and is **not** part of the v1.0.0 page. It is kept because it contains a complete `KeyReceiver` implementation. Where it differs from the v1.0.0 content above, prefer v1.0.0. Known differences: v0.0.1 lists an `ACTION_TWO_FINGER_SINGLE_TAP` broadcast (v1.0.0 says the two-finger single tap is not delivered as a broadcast), registers with `priority = 100` and plain `registerReceiver` (v1.0.0 uses `IntentFilter.SYSTEM_HIGH_PRIORITY` and `ContextCompat.registerReceiver(..., RECEIVER_EXPORTED)`), and does not cover the triple click, very long press, wearing / folding broadcasts, or the `KeyEvent` paths added in v1.0.0. The system interactions that v0.0.1 described as not overridable are listed in the [Bare-Metal Development Guide](./development-guide.md#reserved-system-interactions-from-doc-v001).

### System-function buttons on Rokid Glasses (v0.0.1)

On Rokid Glasses, system button events are delivered as **ordered broadcasts**. Register a `BroadcastReceiver` with `priority = 100` to intercept and consume them; call `abortBroadcast()` so the default system handler does not also fire.

#### Action string reference

The 11 action strings emitted by the Sprite key driver:

| `KeyType` constant | Intent action | Trigger |
|--------------------|---------------|---------|
| `CLICK` | `com.android.action.ACTION_SPRITE_BUTTON_CLICK` | Single click on the right-temple side button |
| `BUTTON_DOWN` | `com.android.action.ACTION_SPRITE_BUTTON_DOWN` | Side button pressed (down edge) |
| `BUTTON_UP` | `com.android.action.ACTION_SPRITE_BUTTON_UP` | Side button released (up edge) |
| `DOUBLE_CLICK` | `com.android.action.ACTION_SPRITE_BUTTON_DOUBLE_CLICK` | Double-click — reserved for **back/exit** (see note below) |
| `AI_START` | `com.android.action.ACTION_AI_START` | Long-press of the right-temple touchpad — launches the on-device Rokid AI module |
| `LONG_PRESS` | `com.android.action.ACTION_SPRITE_BUTTON_LONG_PRESS` | Long press on the side button |
| `ACTION_TWO_FINGER_SINGLE_TAP` | `com.android.action.ACTION_TWO_FINGER_SINGLE_TAP` | Two-finger single tap on the touchpad |
| `ACTION_TWO_FINGER_DOUBLE_TAP` | `com.android.action.ACTION_TWO_FINGER_DOUBLE_TAP` | Two-finger double tap on the touchpad |
| `ACTION_TWO_FINGER_SWIPE_FORWARD` | `com.android.action.ACTION_TWO_FINGER_SWIPE_FORWARD` | Two-finger forward swipe on the touchpad |
| `ACTION_TWO_FINGER_SWIPE_BACK` | `com.android.action.ACTION_TWO_FINGER_SWIPE_BACK` | Two-finger back swipe on the touchpad |
| `ACTION_SETTINGS_KEY` | `com.android.action.ACTION_SETTINGS_KEY` | Settings key (two-finger long-press, per the reference code's log message) |

> **Note on `DOUBLE_CLICK`:** Per the source comment, this event cannot be fully intercepted — the system reserves the double-click on the right-temple button for the global back/exit action. `abortBroadcast()` will stop downstream receivers in your process, but the back semantic is still applied by the platform.

#### 1. Button broadcasts — receiver

The button broadcast definitions are as follows:

```kotlin
package com.rokid.cxrssdksamples.activities.keys

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent

interface KeyReceiverListener {
    fun onReceive(keyType: KeyType)
}

enum class KeyType(val action: String) {
    CLICK("com.android.action.ACTION_SPRITE_BUTTON_CLICK"),
    BUTTON_DOWN("com.android.action.ACTION_SPRITE_BUTTON_DOWN"),
    BUTTON_UP("com.android.action.ACTION_SPRITE_BUTTON_UP"),
    DOUBLE_CLICK("com.android.action.ACTION_SPRITE_BUTTON_DOUBLE_CLICK"),
    AI_START("com.android.action.ACTION_AI_START"),
    LONG_PRESS("com.android.action.ACTION_SPRITE_BUTTON_LONG_PRESS"),
    ACTION_TWO_FINGER_SINGLE_TAP("com.android.action.ACTION_TWO_FINGER_SINGLE_TAP"),
    ACTION_TWO_FINGER_DOUBLE_TAP("com.android.action.ACTION_TWO_FINGER_DOUBLE_TAP"),
    ACTION_TWO_FINGER_SWIPE_FORWARD("com.android.action.ACTION_TWO_FINGER_SWIPE_FORWARD"),
    ACTION_TWO_FINGER_SWIPE_BACK("com.android.action.ACTION_TWO_FINGER_SWIPE_BACK"),
    ACTION_SETTINGS_KEY("com.android.action.ACTION_SETTINGS_KEY")
}

class KeyReceiver : BroadcastReceiver() {

    var listener: KeyReceiverListener? = null

    override fun onReceive(context: Context?, intent: Intent?) {
        intent?.action?.let {
            when (it) {
                KeyType.CLICK.action -> {
                    // Button click received — abort the broadcast
                    listener?.onReceive(KeyType.CLICK)
                    abortBroadcast()
                }
                KeyType.BUTTON_DOWN.action -> {
                    listener?.onReceive(KeyType.BUTTON_DOWN)
                    abortBroadcast()
                }
                KeyType.BUTTON_UP.action -> {
                    listener?.onReceive(KeyType.BUTTON_UP)
                    abortBroadcast()
                }
                KeyType.DOUBLE_CLICK.action -> {
                    // Button double-click — abort the broadcast — NOTE: this event cannot truly be intercepted; the system reserves it for the back/exit action
                    listener?.onReceive(KeyType.DOUBLE_CLICK)
                    abortBroadcast()
                }
                KeyType.AI_START.action -> {
                    listener?.onReceive(KeyType.AI_START)
                    abortBroadcast()
                }
                KeyType.LONG_PRESS.action -> {
                    listener?.onReceive(KeyType.LONG_PRESS)
                    abortBroadcast()
                }
                KeyType.ACTION_TWO_FINGER_SINGLE_TAP.action -> {
                    listener?.onReceive(KeyType.ACTION_TWO_FINGER_SINGLE_TAP)
                    abortBroadcast()
                }
                KeyType.ACTION_TWO_FINGER_DOUBLE_TAP.action -> {
                    listener?.onReceive(KeyType.ACTION_TWO_FINGER_DOUBLE_TAP)
                    abortBroadcast()
                }
                KeyType.ACTION_TWO_FINGER_SWIPE_FORWARD.action -> {
                    listener?.onReceive(KeyType.ACTION_TWO_FINGER_SWIPE_FORWARD)
                    abortBroadcast()
                }
                KeyType.ACTION_TWO_FINGER_SWIPE_BACK.action -> {
                    listener?.onReceive(KeyType.ACTION_TWO_FINGER_SWIPE_BACK)
                    abortBroadcast()
                }
                KeyType.ACTION_SETTINGS_KEY.action -> {
                    listener?.onReceive(KeyType.ACTION_SETTINGS_KEY)
                    abortBroadcast()
                }
            }
        }
    }
}
```

#### 2. Registering and consuming the broadcasts

> **Note on the source's "left leg" log strings:** the log messages below say "button on left leg". This is a typo in the upstream sample — physically, the activated button is on the **right** temple. The string values are preserved verbatim from the source for fidelity; treat them as if they said "right temple".

Sample registration:

```kotlin
private val keyReceiver = KeyReceiver().apply {
    listener = object : KeyReceiverListener {
        override fun onReceive(keyType: KeyType) {
            latestKeyType = keyType
            when (keyType) {
                KeyType.CLICK -> Log.d("KeysActivity", "system event: button on left leg")
                KeyType.BUTTON_DOWN -> Log.d("KeysActivity", "system event: button on left leg down")
                KeyType.BUTTON_UP -> Log.d("KeysActivity", "system event: button on left leg up")
                KeyType.DOUBLE_CLICK -> Log.d("KeysActivity", "system event: button on left leg double click")
                KeyType.AI_START -> Log.d("KeysActivity", "system event: touchpad long pressed")
                KeyType.LONG_PRESS -> Log.d("KeysActivity", "system event: long pressed the button on left leg")
                KeyType.ACTION_TWO_FINGER_SINGLE_TAP -> Log.d("KeysActivity", "system event: two finger single tap")
                KeyType.ACTION_TWO_FINGER_DOUBLE_TAP -> Log.d("KeysActivity", "system event: two finger double tap")
                KeyType.ACTION_TWO_FINGER_SWIPE_FORWARD -> Log.d("KeysActivity", "system event: two finger swipe forward")
                KeyType.ACTION_TWO_FINGER_SWIPE_BACK -> Log.d("KeysActivity", "system event: two finger swipe back")
                KeyType.ACTION_SETTINGS_KEY -> Log.d("KeysActivity", "system event: two finger long pressed")
            }
        }
    }
}

@SuppressLint("UnspecifiedRegisterReceiverFlag")
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    enableEdgeToEdge()
    window.addFlags(android.view.WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
    setContent {
        CXRSSDKSamplesTheme {
            KeysScreen(latestKeyType = latestKeyType?.name ?: "")
        }
    }
    registerReceiver(keyReceiver, IntentFilter().apply {
        addAction(KeyType.CLICK.action)
        addAction(KeyType.BUTTON_DOWN.action)
        addAction(KeyType.BUTTON_UP.action)
        addAction(KeyType.DOUBLE_CLICK.action)
        addAction(KeyType.AI_START.action)
        addAction(KeyType.LONG_PRESS.action)
        addAction(KeyType.ACTION_TWO_FINGER_SINGLE_TAP.action)
        addAction(KeyType.ACTION_TWO_FINGER_DOUBLE_TAP.action)
        addAction(KeyType.ACTION_TWO_FINGER_SWIPE_FORWARD.action)
        addAction(KeyType.ACTION_TWO_FINGER_SWIPE_BACK.action)
        addAction(KeyType.ACTION_SETTINGS_KEY.action)
        priority = 100
    })
}
```

#### Other key events

Any remaining keys not covered by the broadcasts above can be observed through the standard system `KeyEvent` callbacks:

```kotlin
@SuppressLint("GestureBackNavigation")
override fun onKeyDown(keyCode: Int, event: KeyEvent?): Boolean {
    Log.d("KeysActivity", "onKeyDown: $keyCode")
    when (keyCode) {
        KeyEvent.KEYCODE_BACK -> {
            Log.d("KeysActivity", "onKeyDown: back pressed")
            return true
        }
        KeyEvent.KEYCODE_ENTER -> {
            Log.d("KeysActivity", "onKeyUp: touchpad single down")
            return true
        }
        else -> Log.d("KeysActivity", "onKeyUp: $keyCode")
    }
    return super.onKeyDown(keyCode, event)
}

@SuppressLint("GestureBackNavigation")
override fun onKeyUp(keyCode: Int, event: KeyEvent?): Boolean {
    Log.d("KeysActivity", "onKeyUp: $keyCode")
    when (keyCode) {
        KeyEvent.KEYCODE_BACK -> {
            Log.d("KeysActivity", "onKeyUp: back pressed")
            return true
        }
        KeyEvent.KEYCODE_ENTER -> {
            Log.d("KeysActivity", "onKeyUp: touchpad single up")
            return true
        }
        else -> Log.d("KeysActivity", "onKeyUp: $keyCode")
    }
    return super.onKeyUp(keyCode, event)
}
```

## Related docs

- [Bare-Metal Development Guide](./development-guide.md) — overview, dev environment, ADB, sample project.
- [GlassesBareDevSample: Project and Page Guide](./sample-project.md) — the sample's simplified input model.
- [Glasses UI Design Spec](./ui-design-spec.md) — interaction conventions for the no-touch-focus display.
- [Audio Recording](./audio-recording.md) — uses the click broadcast to start / stop recording.
