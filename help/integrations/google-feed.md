---
description: Show Google Discover on the left of your home screen.
icon: newspaper
---

# Google Feed

{% hint style="warning" %}
A recent Google update [has broken the Google Feed integration](https://www.androidauthority.com/google-discover-third-party-launchers-3747198/) on third party launchers.

To fix this, read our section regarding the [#recent-google-update-breaking-google-feed](google-feed.md#recent-google-update-breaking-google-feed "mention").
{% endhint %}

The **Google Feed**, also called **Google Discover**, shows personalized news, articles, and updates from Google.

When turned on in Lawnchair, it appears as a dedicated page to the left of your home screen.

### Prerequisites

To use Google Feed, you may need an extra app, also known a feed bridge, depending on your Lawnchair version:

* **Nightly**: Feed support is usually built in.
* **Other versions**: Download and install [Lawnfeed 4](https://lawnchair.app/downloads).
  * If Lawnfeed 4 does not work, try [AIDL Bridge](https://github.com/amirzaidi/AIDLBridge/releases) instead.

### Show the Google Feed in Lawnchair

1. Go to **Home settings** > **Home screen**, then turn on **Show feed**.
2. Make sure **Feed provider** is set to Google. This uses Lawnfeed 4, if installed, or the built-in integration on Nightly.
   * If you installed AIDL Bridge, change the feed provider to use **AIDL Bridge**.
3. Once selected, swipe left to show the feed.

### Common issues

<details>

<summary>Google Feed does not show up</summary>

If Google Feed does not appear or does not work correctly, try these steps:

1. Toggle the **Show feed** setting on and off.
2. Force stop the Google app, then restart Lawnchair.
3. Restart your device.

</details>

<details>

<summary>Google Feed still doesn't work</summary>

On some devices, Lawnfeed may not connect to Google Feed reliably.

If you've tried the above steps and still experience problems, consider using AIDL Bridge as your feed provider instead:

1. Make sure AIDL Bridge is installed.
2. Go to **Home settings** > **Home screen**.
3. Tap **Feed provider**, then select **AIDL Bridge** from the list.

</details>

<details open>

<summary>Recent Google update breaking Google Feed</summary>

A recent Google App update, primarily in versions `17.83.x` and above, has broken how the feed bridge communicates with third-party launchers, including Lawnchair.

To resolve this issue, a temporary workaround can be followed:

1. If you're in the Google app beta, **leave the beta program.**
2. In Play Store, **turn off auto-updates** for the Google app.
3. In Lawnchair, long-press the Google app icon, then tap <i class="fa-circle-info">:circle-info:</i> **App info**.
4. On the screen that is shown, tap <i class="fa-trash-can">:trash-can:</i> **Uninstall updates**, then read the instructions on screen.
   * This button might be hidden under a **More** <i class="fa-ellipsis-vertical">:ellipsis-vertical:</i>  icon in the top app bar.
5. You can keep using this old version for now.
6. Alternatively, update the Google app to the last known safe version.
   * Any version that is `17.82.x`  and below is not affected by this issue.
   * You can download the APK file from a reputable source like [APKMirror](https://www.apkmirror.com/apk/google-inc/google-search/google-app-17-82-22-release/).
   * Make sure that auto-updates are disabled first.

</details>
