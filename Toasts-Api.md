# Toasts API (`ToastApi`)

Package: `net.mcreator.caesium.toast.ToastApi`

The **Toasts API** lets you display and customize client-side toast notifications. Its appearance, duration, and sound behavior automatically respect the user's Caesium configuration.

## Styles (`ToastApi.Style`)

Default style is configured via `CaesiumToastConfig.DEFAULT_STYLE` (default: `ToastApi.Style.ADVANCEMENT`).

## Related Client Config Options (`[toasts]`)

| Config Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `toastsEnabled` | Boolean | `true` | Master toggle for all toasts. |
| `allowToastUpdates` | Boolean | `true` | Allows active toasts to update in place. |
| `durationMultiplier` | Double | `1.0` | Scales toast duration (`0.25` – `5.0`). |
| `minDurationMs` | Int | `500` | Minimum display time in milliseconds (`250` – `10000`). |
| `maxDurationMs` | Int | `15000` | Maximum display time in milliseconds (`1000` – `60000`). |
| `defaultStyle` | Enum | `ADVANCEMENT` | Default `ToastApi.Style`. |
| `forceDefaultStyle` | Boolean | `false` | Overrides custom styles with `defaultStyle`. |
| `showIcons` | Boolean | `true` | Displays toast icons. |
| `showSubtitles` | Boolean | `true` | Displays toast subtitle text. |
| `textShadow` | Boolean | `false` | Enables drop shadows on toast text. |
| `overrideColors` | Boolean | `false` | Forces custom title and subtitle colors. |
| `overrideTitleColor` | Hex Int | `0xFFFF55` | Custom RGB title color. |
| `overrideSubtitleColor` | Hex Int | `0xFFFFFF` | Custom RGB subtitle color. |
| `soundEnabled` | Boolean | `true` | Enables toast sound effects. |
| `soundVolume` | Double | `1.0` | Sound volume (`0.0` – `2.0`). |
| `soundPitchMultiplier` | Double | `1.0` | Sound pitch multiplier (`0.5` – `2.0`). |
| `timerBarsEnabled` | Boolean | `true` | Draws a progress/timer bar on toasts. |
| `overrideBarColor` | Boolean | `false` | Forces a custom timer bar color. |
| `overrideBarColorArgb` | Hex Int | `0xFF55FF55` | Custom ARGB timer bar color. |
| `barHeightPx` | Int | `2` | Timer bar height in pixels (`1` – `6`). |
| `blockedToastIds` | List\<String\> | `[]` | List of toast IDs to suppress. |

## Related Common & Server Options

* **Common (`CaesiumCommonConfig`):** `LOG_TOAST_CALLS`, `ENABLE_TEST_KEYBIND` (Z keybind), `DEFAULT_API_DURATION_MS`.
* **Server (`CaesiumServerConfig`):** `ALLOW_SERVER_TOASTS`, `ALLOW_CUSTOM_SOUNDS_FROM_API`, `ALLOW_TEXTURE_ICONS_FROM_API`, `MAX_SERVER_ALLOWED_DURATION_MS`.

*Tip: Paste your `ToastApi.java` method signatures here whenever you're ready to document specific calls and code examples.*