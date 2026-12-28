# ScreenLog

ScreenLog is an Android screen-time journal that shows when your screen was active, how long your device was unlocked, and which apps you used. Review a day on the timeline, compare usage across dates, or check today's totals from the home-screen widget. Core tracking works offline without an account.

**[Download the latest APK](https://github.com/du-52/ScreenLog-releases/releases/latest)** · [All releases](https://github.com/du-52/ScreenLog-releases/releases) · [Update manifest](version.json)

Requires Android 9 (API 28) or later. Available in English and Simplified Chinese.

## Getting started

1. Open the latest release and download the file named `ScreenLog_v<version>.apk` under **Assets**.
2. Open the APK. If Android prompts you, allow the browser or file manager you used to install apps from this source.
3. Launch ScreenLog, tap **Grant Usage Access**, enable **ScreenLog** in Android settings, and return to the app.

History begins when ScreenLog first detects Usage Access. It does not import earlier activity. You can revisit these controls under **Settings → Permissions** in ScreenLog.

| Android access | Required | What it enables |
| --- | --- | --- |
| Usage Access | Yes | Screen state, unlock intervals, and foreground app sessions |
| Notification Access | No | Detection of media playback and navigation from notification categories. ScreenLog does not store notification text. |
| Phone State | No | Cellular call duration without reading phone numbers or call logs |

## How to interpret the data

ScreenLog uses Android's `UsageStatsManager` to reconstruct sessions from timestamped events. Screen-interactive time can include the lock screen. Media playback and calls can continue while the screen is off. These measurements can overlap, so adding them together can overstate total usage.

Android retains detailed events for a limited time. ScreenLog schedules a collection job through WorkManager every 30 minutes and saves the results in a local Room database. Android may delay jobs under battery restrictions. If updates frequently lag, check the app's battery settings. Media and navigation detection also depends on how other apps categorize their notifications.

## History and backups

- **App history** stays available after you uninstall a tracked app. Reinstalling the same package reconnects it to its history.
- **CSV export** lets you analyze usage in a spreadsheet. Use **JSON backup and restore** to transfer your records or preserve them before uninstalling ScreenLog.
- **Cloud backup** is optional in builds configured with Firebase. Google sign-in enables backup and restore through Cloud Firestore.
- **Deletion** lets you remove a single day or clear the entire local history.

## Distribution and updates

This repository hosts Android release packages and update metadata. The Android package ID is `com.du52.screenlog`.

ScreenLog reads [version.json](https://raw.githubusercontent.com/du-52/ScreenLog-releases/main/version.json) from the main branch. When the manifest's `versionCode` exceeds the installed version code, ScreenLog displays the new `version` and offers to open `apkUrl` in your browser. Android handles installation.

**Signing note** — Current personal-use builds use an Android debug signing key. In-place updates require a compatible signing identity. If Android rejects an update because the signatures differ, export a JSON backup before uninstalling the existing app.
