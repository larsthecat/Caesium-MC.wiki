# Toasts API (`ToastApi`)

Package: `net.mcreator.caesium.toast.ToastApi`

The **Toasts API** uses a `ToastApi.Builder` chain to configure titles, subtitles, icons, styles, durations, colors, sounds, and timer/progress bars.

## Builder Methods

* **Text:** `title(String)` / `title(Component)`, `subtitle(String)` / `subtitle(Component)`
* **Icons & Style:** `itemIcon(ItemStack)`, `textureIcon(String)`, `style(Style)`, `backgroundSprite(ResourceLocation)`
* **Timing & Colors:** `duration(long)`, `colors(int titleColor, int subtitleColor)`
* **Sound:** `sound(SoundEvent)`, `sound(SoundEvent, float volume, float pitch)`, `defaultSound()`
* **Progress / Timer Bar:** `showTimerBar(int colorARGB)`, `progressBar(float progress, int colorARGB)`

## Example Usage

```java
import net.mcreator.caesium.toast.ToastApi;
import net.minecraft.sounds.SoundEvents;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

// Example: Toast with an item icon, custom duration, sound, and timer bar
new ToastApi.Builder()
        .title("Quest Complete")
        .subtitle("Returned to base")
        .itemIcon(new ItemStack(Items.EMERALD))
        .style(ToastApi.Style.ADVANCEMENT)
        .duration(4000L)
        .colors(0xFFFF55, 0xE8ECEF)
        .sound(SoundEvents.UI_TOAST_CHALLENGE_COMPLETE, 0.8f, 1.0f)
        .showTimerBar(0xFF55FF55);