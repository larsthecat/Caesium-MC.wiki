# Getting Started with Caesium (NeoForge)

Integrate **Caesium** as a required library dependency in your NeoForge mod, for both **standard Gradle/IDE projects** (IntelliJ IDEA, Eclipse, VS Code) and **MCreator workspaces**.

---

## 1. Compile-Time Dependency (`build.gradle`)

Putting Caesium in `run/mods/` only loads it at **runtime** when Minecraft launches—Java will not see `ToastApi` during compilation. You must also add it to `build.gradle`.

### Standard NeoForge Projects (IntelliJ / Eclipse / VS Code)

1. Create a `libs/` folder in your project root (next to `build.gradle`).
2. Copy the Caesium `.jar` into `libs/`.
3. Add `implementation files(...)` inside `dependencies { ... }` using **forward slashes (`/`)**:

```gradle
dependencies {
    implementation files('libs/caesium-v.v.v-neoforge-1.21.1.jar')
}
```

4. Reload Gradle in your IDE or run `./gradlew build`.

### MCreator Workspaces

MCreator's file tree won't always let you create `libs/` inside the UI, and its `build.gradle` often omits a `dependencies` block by default.

1. Place the Caesium `.jar` in `libs/` (created via File Explorer in your workspace root) or in `run/mods/`.
2. Add a `dependencies` block in `build.gradle` right above `apply from: 'mcreator.gradle'` using **forward slashes (`/`)**:

```gradle
dependencies {
    implementation files('caesium-v.v.v-neoforge-1.21.1')
}

apply from: 'mcreator.gradle'
```

3. Save and run a build/compile in MCreator.

> Replace `caesium-v.v.v-neoforge-1.21.1` with your exact `.jar` filename. Do **not** add `jarJar` if players should download Caesium separately.

---

## 2. Declare Caesium as Required

`build.gradle` only lets **your computer** compile the mod—it does not bundle Caesium inside your exported `.jar`.

Add this to `src/main/resources/META-INF/neoforge.mods.toml` so NeoForge shows a clear missing-dependency message instead of crashing later:

```toml
[[dependencies.yourmodid]]
    modId = "caesium"
    type = "required"
    versionRange = "[1.0.0,)"
    ordering = "AFTER"
    side = "CLIENT"
```

* Replace `yourmodid` with your mod's Mod ID and adjust `versionRange` if needed.
* On **Modrinth** or **CurseForge**, mark **Caesium** as a **Required Dependency** so launchers auto-install it.

---

## 3. Example: Toast on Joining a World

A `public` class name must match its `.java` filename (such as `OnJoin` in `OnJoin.java`), and `@EventBusSubscriber(modid = "...")` must match your Mod ID.

> `ClientPlayerNetworkEvent.LoggingIn` can fire before the HUD/Toast Manager is ready. Waiting ~60 ticks (~3 seconds) helps ensure the toast is seen.

```java
package com.example.yourmod.client; // Use net.mcreator.yourmod for MCreator

import net.mcreator.caesium.toast.ToastApi;
import net.minecraft.client.Minecraft;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.client.event.ClientPlayerNetworkEvent;
import net.neoforged.neoforge.client.event.ClientTickEvent;

@EventBusSubscriber(modid = "yourmodid", value = Dist.CLIENT)
public final class OnJoin {

    private static int delayTicks = -1;

    private OnJoin() {}

    @SubscribeEvent
    public static void onPlayerJoinWorld(ClientPlayerNetworkEvent.LoggingIn event) {
        delayTicks = 60;
    }

    @SubscribeEvent
    public static void onClientTick(ClientTickEvent.Post event) {
        if (delayTicks > 0 && Minecraft.getInstance().player != null) {
            delayTicks--;
            if (delayTicks == 0) {
                delayTicks = -1;
                new ToastApi.Builder()
                        .title("Welcome!")
                        .subtitle("Thanks for playing")
                        .itemIcon(new ItemStack(Items.NETHER_STAR))
                        .style(ToastApi.Style.ADVANCEMENT)
                        .duration(4000L)
                        .colors(0xFFFF55, 0xE8ECEF)
                        .sound(SoundEvents.UI_TOAST_CHALLENGE_COMPLETE, 0.8f, 1.0f)
                        .showTimerBar(0xFF55FF55)
                        .show();
            }
        }
    }
}
```

---

## Troubleshooting

* **`package net.mcreator.caesium.toast does not exist`** — Check that `implementation files('...')` is in `build.gradle`, uses `/`, and matches the `.jar` filename.
* **`class X is public, should be declared in a file named X.java`** — Match the `public class` name (and constructor) to the `.java` filename.
* **Toast doesn't appear** — Verify `modid` in `@EventBusSubscriber`, keep a short tick delay after `LoggingIn`, and check `latest.log`.