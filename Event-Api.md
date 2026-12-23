# Caesium Event API Documentation

The **Caesium Event API** allows other mods, add-ons, and internal modules to listen to, read data from, modify, or cancel Caesium's toasts, banners, screen text, settings navigation, and startup diagnostics.

All events are posted on the **NeoForge main event bus** (`NeoForge.EVENT_BUS`) under the package:

```text
net.mcreator.caesium.api.event
```

If no mod listens to an event—or if a listener only reads values without calling setters or `setCanceled(true)`—Caesium continues running with its original default behavior and virtually zero overhead.

---

## Event Reference

### 1. `CaesiumToastEvent`
* **Cancellable:** Yes (`ICancellableEvent`)
* **When it fires:** Right before a toast is displayed.
* **Purpose:** Block a toast or modify its text and duration before rendering.

| Property | Getter | Setter |
| :--- | :--- | :--- |
| Title | `getTitle()` (`String`) | `setTitle(String)` |
| Subtitle | `getSubtitle()` (`String`) | `setSubtitle(String)` |
| Duration (ms) | `getDurationMs()` (`int`) | `setDurationMs(int)` |

---

### 2. `CaesiumBannerEvent`
* **Cancellable:** Yes (`ICancellableEvent`)
* **When it fires:** Right before a banner is drawn on screen.
* **Purpose:** Cancel a banner or adjust its text, position, and ARGB colors.

| Property | Getter | Setter |
| :--- | :--- | :--- |
| Title | `getTitle()` (`String`) | `setTitle(String)` |
| Subtitle | `getSubtitle()` (`String`) | `setSubtitle(String)` |
| Offset X | `getOffsetX()` (`int`) | `setOffsetX(int)` |
| Offset Y | `getOffsetY()` (`int`) | `setOffsetY(int)` |
| Background Color | `getBgColorArgb()` (`int`) | `setBgColorArgb(int)` |
| Border Color | `getBorderColorArgb()` (`int`) | `setBorderColorArgb(int)` |

---

### 3. `CaesiumScreenTextEvent`
* **Cancellable:** Yes (`ICancellableEvent`)
* **When it fires:** Right before screen text renders.
* **Purpose:** Suppress screen text or customize its heading, body, scale, and RGB colors.

| Property | Getter | Setter |
| :--- | :--- | :--- |
| Heading | `getHeading()` (`String`) | `setHeading(String)` |
| Body | `getBody()` (`String`) | `setBody(String)` |
| Heading Scale | `getHeadingScale()` (`double`) | `setHeadingScale(double)` |
| Body Scale | `getBodyScale()` (`double`) | `setBodyScale(double)` |
| Heading Color | `getHeadingColorRgb()` (`int`) | `setHeadingColorRgb(int)` |
| Body Color | `getBodyColorRgb()` (`int`) | `setBodyColorRgb(int)` |

---

### 4. `CaesiumToastDismissedEvent`
* **Cancellable:** No
* **When it fires:** After a toast finishes its duration or is cleared manually.

| Property | Getter | Notes |
| :--- | :--- | :--- |
| Title | `getTitle()` (`String`) | Title of the dismissed toast |
| Manual Dismiss | `isDismissedManually()` (`boolean`) | `true` if cleared early, `false` if expired |

---

### 5. `CaesiumSettingsOpenedEvent`
* **Cancellable:** No
* **When it fires:** When `CaesiumSettingsScreen` is opened.

| Property | Getter | Notes |
| :--- | :--- | :--- |
| Main Page | `isMainPage()` (`boolean`) | `true` if opened to the main config screen |
| Page Number | `getPageNumber()` (`int`) | Active page index |

---

### 6. `CaesiumSettingsPageChangedEvent`
* **Cancellable:** No
* **When it fires:** When the user switches between the main page, an infinite page, or a dev menu page.

| Property | Getter | Notes |
| :--- | :--- | :--- |
| On Main Page | `isOnMainPage()` (`boolean`) | Whether the main config view is active |
| Infinite Page | `getInfinitePage()` (`int`) | Current infinite page index |
| Dev Page | `getDevPage()` (`int`) | Current dev side-drawer page index |

---

### 7. `CaesiumSettingsSavedEvent`
* **Cancellable:** No
* **When it fires:** After the user saves settings in `CaesiumSettingsScreen`.

| Property | Getter | Notes |
| :--- | :--- | :--- |
| Scope | `getScope()` (`String`) | The tab or config scope that was saved |

---

### 8. `CaesiumDiagnosticCheckEvent`
* **Cancellable:** No
* **When it fires:** During the startup check in `CaesiumToastVisibleLogCheck`.
* **Purpose:** Lets other modules mark the overall check as non-operational or append custom `key=value` fields to the visible startup log line.

| Method | Description |
| :--- | :--- |
| `isOperational()` (`boolean`) | Current operational status |
| `setOperational(boolean)` | Override operational status |
| `addField(String key, String value)` | Append a custom `key=value` entry to the log |
| `getExtraFields()` (`Map<String, String>`) | Read all appended diagnostic fields |

---

## Example: Listening to Events

Other mods can subscribe to any Caesium event using `@EventBusSubscriber` on the client:

```java
package com.example.mymod;

import net.mcreator.caesium.api.event.CaesiumDiagnosticCheckEvent;
import net.mcreator.caesium.api.event.CaesiumSettingsSavedEvent;
import net.mcreator.caesium.api.event.CaesiumToastEvent;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;

@EventBusSubscriber(modid = "mymod", value = Dist.CLIENT)
public final class MyCaesiumHooks {

    @SubscribeEvent
    public static void onToast(CaesiumToastEvent event) {
        // Cancel a specific toast
        if ("block-me".equalsIgnoreCase(event.getTitle())) {
            event.setCanceled(true);
            return;
        }
        // Or modify it before it displays
        event.setSubtitle("[Hooked] " + event.getSubtitle());
    }

    @SubscribeEvent
    public static void onSettingsSaved(CaesiumSettingsSavedEvent event) {
        System.out.println("Caesium saved scope: " + event.getScope());
    }

    @SubscribeEvent
    public static void onDiagnosticCheck(CaesiumDiagnosticCheckEvent event) {
        event.addField("mymodHook", "ok");
    }
}
```

---

## Notes for Add-on Developers
* All event classes are client-side UI/config hooks; subscribe with `value = Dist.CLIENT` to avoid loading client classes on a dedicated server.
* Always ensure the `.java` filename matches the `public class` name exactly (e.g., `CaesiumSettingsOpenedEvent.java`) and resides inside `net/mcreator/caesium/api/event/`.