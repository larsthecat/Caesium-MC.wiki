# Banners API (`BannerApi`)

Package: `net.mcreator.caesium.banner.BannerApi`

The **Banners API** uses `BannerApi.Builder` to create on-screen banners with text, item or texture icons, screen positioning, fade/hold timings, panel colors, and sounds.

## Builder Methods

* **Text:** `title(String)` / `title(Component)`, `subtitle(String)` / `subtitle(Component)`
* **Icons:** `itemIcon(ItemStack)`, `textureIcon(String)`
* **Placement & Timings:** `position(Position)`, `offset(int offsetX, int offsetY)`, `timings(long fadeInMs, long holdMs, long fadeOutMs)`, `duration(long totalMs)`
* **Colors & Background:** `colors(int titleColor, int subtitleColor)`, `panelColors(int backgroundARGB, int borderARGB)`, `noBackground()`
* **Sound:** `sound(SoundEvent, float volume, float pitch)`, `defaultSound()`

## Example Usage

```java
import net.mcreator.caesium.banner.BannerApi;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

// Example: Banner near the top-center with custom panel colors and timing
new BannerApi.Builder()
        .title("New Area Discovered")
        .subtitle("Emerald Highlands")
        .itemIcon(new ItemStack(Items.COMPASS))
        .position(BannerApi.Position.TOP_CENTER)
        .offset(0, 12)
        .duration(3500L)
        .colors(0xFFFFFF, 0xD0D7DE)
        .panelColors(0xB010141C, 0x90FFFFFF)
        .defaultSound();