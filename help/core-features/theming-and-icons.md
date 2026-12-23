---
description: Change icon packs, themed icons, colors, and fonts.
icon: palette
---

# Theming and icons

Lawnchair lets you customize icons, colors, and fonts. Use these settings to match your home screen to your style.

### Customize icons

Lawnchair supports two icon systems that can work together.

#### Icon packs

Icon packs provide a set of custom, full-color designs for your app icons.

<details open>

<summary>How to apply icon packs</summary>

1. Go to **Home settings** > **General**.
2. Tap **Icon packs**.
3. Choose the icon pack you want.

</details>

<details>

<summary>Where to find icon packs</summary>

You can find supported icon packs here:

* [Play Store](https://play.google.com/store/search?q=icon+pack\&c=apps)
* [F-Droid](https://f-droid.org/en/categories/icon-pack/)

</details>

#### Themed icons

Themed icons recolors supported icons to match your color scheme. This feature applies on top of your chosen icon pack.

<details open>

<summary>What counts as a supported app?</summary>

An app is supported if the developer provided a custom monochrome icon that third party launchers can use.&#x20;

See the [Android Developers guide regarding adaptive icons](https://developer.android.com/develop/ui/compose/system/icon_design_adaptive) for more information.

</details>

{% include "../.gitbook/includes/turn-on-themed-icons.md" %}

<details>

<summary>Restyle unsupported icons</summary>

Unsupported apps will just show the original app icon.

To keep a consistent look in your home screen, you can choose to turn on either of the following settings:

* **Enforce themed icons**
  * This restyles all unsupported app icons by converting each icon to have a flat monochromatic look, before applying the color scheme.
  * Due to how this system works, some icons make look weird or inconsistent.&#x20;
* **Themed icon pack**
  * Supported icon packs, like [Lawnicons](../integrations/lawnicons.md), can be used to provide alternative monochrome icons for your apps.
  * If a themed icon pack is chosen, Lawnchair does the following to find the right icon:
    1. Check if an app provides its own monochrome icon.
       * If so, use this icon.
       * Otherwise, go to step 2.
    2. Check if the themed icon pack has a monochrome icon for this app.
       1. If so, use this icon.
       2. Otherwise, use the icon pack or normal icon.
  * To adjust this logic:
    * Drag and drop what you wish to apply first to the top of the list.
    * **Example:** If you want themed icon packs to apply first, drag it to be the first item in the list.

</details>

{% include "../.gitbook/includes/icon-pack-vs-themed-icon-pack.md" %}

#### Per-icon customization

You can also change the icon for a specific app on the home screen or in the app drawer.

{% hint style="warning" %}
**Important:** This feature only works for app icons. It does not support shortcuts.
{% endhint %}

To change one icon:

1. Long-press the app icon you want to change.
2. Tap <i class="fa-pencil">:pencil:</i> **Customize** (or the pencil icon).
3. Tap the existing icon to open the icon editor.
   * Choose an icon from your installed icon packs.

### Customize colors and theme

Lawnchair also lets you adjust its color scheme.

<details>

<summary>Adjusting accent color source</summary>

This setting controls how Lawnchair picks its main colors.

1. Go to **Home settings** > **General**.
2. Tap **Accent color**.
3. Choose one of these options:
   1. **System**: Uses the colors provided by your device.
   2. **Wallpaper**: Uses the colors sampled from your wallpaper.
      * If you are using a live wallpaper, Lawnchair may not sample colors reliably.
   3. **Custom**: Lets you choose a preset or set a custom color.

</details>

<details>

<summary>Adjusting color style</summary>

If you use a non-system accent color, you can also change how Lawnchair generates its color scheme.

1. Go to **Home settings** > **General**.
2. Make sure **Accent color** is not set to **System**.
3. Tap **Color style**.
4. Choose a style from the list.

</details>

### Common issues

<details>

<summary>Custom font not applying or reverts</summary>

After changing fonts, you may need to restart Lawnchair.

* Go to **Home settings** > **More** <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i>.
* Tap **Restart Lawnchair**.

</details>

<details>

<summary>Blur is not working</summary>

To use blur on Lawnchair 16 Beta 1 and above, your device must have the following specs:

* Android 12 and above
  * If your device has Android 17 QPR2 and above, blur is guaranteed to be supported, regardless of your OEM.
* Battery saver turned off
* OEM support
  * Most stock Android devices should support it, such as:
    * Pixel 6 and above
    * High-end Nothing phones
    * High-end Motorola phones
  * Chinese OEMs vary in support. Generally, most high-end phones should support it, while budget phones do not.
  * Exceptions include:
    * One UI 8 and below

To check if your device can support blur, follow these steps:

1. [Turn on Developer options](https://developer.android.com/studio/debug/dev-options)
2. Inside Developer options, scroll until you find the **Hardware accelerated rendering** section.
3. Find the option **Allow window-level blurs**, then and turn it on.
   * If you can't find the option under Settings, blur is not supported on your device.

Source: [https://source.android.com/docs/core/display/window-blurs](https://source.android.com/docs/core/display/window-blurs)

</details>
