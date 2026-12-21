# Configuration

Caesium uses NeoForge's `ModConfigSpec` system, split into three configuration scopes that you can switch between directly in `CaesiumSettingsScreen`.

## 1. Client Config (`CaesiumToastConfig`)

Contains the core visual and audio settings for:

* **`[toasts]`** — 21 options controlling toast behavior, style, colors, sounds, timer bars, and blocked IDs.
* **`[banners]`** — 8 options controlling banner visibility, position, offsets, background, and border colors.
* **`[screen_text]`** — 7 options controlling screen text anchor, scaling, shadow, and colors.
* **Mega Settings (`CaesiumMegaSettings`)** — 500 additional generated settings registered via `CaesiumMegaSettings.registerAll(b)` before `SPEC = b.build()`.

## 2. Common Config (`CaesiumCommonConfig`)

* `LOG_TOAST_CALLS` — Logs toast API calls for debugging.
* `ENABLE_TEST_KEYBIND` — Enables the `Z` test keybind.
* `DEFAULT_API_DURATION_MS` — Default toast duration when none is specified.

## 3. Server Config (`CaesiumServerConfig`)

* `ALLOW_SERVER_TOASTS` — Allows servers to send toasts to clients.
* `ALLOW_CUSTOM_SOUNDS_FROM_API` — Allows custom sounds from API calls.
* `ALLOW_TEXTURE_ICONS_FROM_API` — Allows custom texture icons from API calls.
* `MAX_SERVER_ALLOWED_DURATION_MS` — Caps the maximum duration a server can request.

## Resetting & Saving

* **Save** writes all modified values in the visible rows to the active `ModConfigSpec` and saves the file to disk.
* **Reset Tab** restores every option in the active tab (`CLIENT`, `COMMON`, or `SERVER`) to its default value and saves immediately.