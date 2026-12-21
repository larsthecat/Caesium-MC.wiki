# Getting Started

## Requirements

* Minecraft **1.21.1**
* **NeoForge** for 1.21.1

## Opening the Settings Screen

1. Launch Minecraft with Caesium installed.
2. Open **Options** from the title screen or pause menu.
3. Click the **Caesium** button in the bottom-left corner.

You can also open the settings screen from the **Mods** menu by selecting **Caesium** and clicking **Config**.

## Using the Perimeter UI

* **Top Strip:** Quick filters (`Toasts Only`, `Banners Only`, `Text Only`), `Main Menu`, and `Reset All`.
* **Tabs:** Switch between **Client**, **Common**, and **Server** config scopes.
* **Left & Right Rails:** Quick utilities including `Compact Row`, `Show Hints`, `Auto Save`, `Reload Spec`, and jump buttons (`Top Jump`, `Mid Jump`, `End Jump`).
* **Corner Buttons:** Micro-buttons (`TL:Top`, `TR:Top`, `BL:End`, `BR:Save`) for fast navigation and saving.
* **Bottom Bar:** Scroll with `Up` / `Down` (or `Page -20` / `Page +20`), reset the current tab with `Reset Tab`, apply changes with `Save`, or exit with `Done`.

## For Developers

If you want to call Caesium's UI APIs from your own mod, import the API classes from their packages:

* `net.mcreator.caesium.toast.ToastApi`
* `net.mcreator.caesium.banner.BannerApi`
* `net.mcreator.caesium.hud.ScreenTextApi`