# Screen Text API (`ScreenTextApi`)

Package: `net.mcreator.caesium.hud.ScreenTextApi`

The **Screen Text API** uses `ScreenTextApi.Builder` to render multi-line HUD text overlays with headings, subheadings, body lines, anchoring, alignment, scaling, colors, shadows, and timings—ending with `.show()`.

## Builder Methods

* **Content:** `heading(String)` / `heading(Component)`, `subheading(String)` / `subheading(Component)`, `line(String)` / `line(Component)`, `lines(List<String>)`
* **Layout & Styling:** `anchor(Anchor)`, `align(Align)`, `offset(int x, int y)`, `scales(float headingScale, float subheadingScale, float bodyScale)`, `colors(int headingColor, int subheadingColor, int bodyColor)`, `shadow(boolean)`
* **Timings & Display:** `timings(long fadeInMs, long holdMs, long fadeOutMs)`, `duration(long totalMs)`, `show()`

## Example Usage

```java
import net.mcreator.caesium.hud.ScreenTextApi;

import java.util.List;

// Example: Show a heading, subheading, and multiple body lines on screen
new ScreenTextApi.Builder()
        .heading("Objective Updated")
        .subheading("Chapter 1")
        .lines(List.of(
                "Gather 8 Oak Logs",
                "Craft a Crafting Table"
        ))
        .anchor(ScreenTextApi.Anchor.TOP_CENTER)
        .offset(0, 24)
        .scales(1.5f, 1.1f, 1.0f)
        .colors(0xFFFFFF, 0xA0E7E5, 0xE8ECEF)
        .shadow(true)
        .duration(4000L)
        .show();