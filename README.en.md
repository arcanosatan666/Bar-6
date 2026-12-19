<div align="center">

<img src="store/icon-512.png" width="128" alt="Status Bar app icon: iOS 27 style status bar with signal, Wi-Fi and battery"/>

# Barra de Status (Status Bar)

**A custom Android status bar styled like iOS 27, HyperOS 4, One UI 9 and Realme UI.**
Clock with seconds and milliseconds, battery, dual-SIM signal, 4G/5G, notification icons, and hiding the original bar with Shizuku. No ads, no internet.

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Shizuku](https://img.shields.io/badge/Shizuku-Android%2011--17-AF52DE)
![Java](https://img.shields.io/badge/Java-no%20dependencies-ED8B00?logo=openjdk&logoColor=white)
![No internet](https://img.shields.io/badge/internet-not%20used-success)
![No ads](https://img.shields.io/badge/ads-zero-success)
![Languages](https://img.shields.io/badge/languages-12-blue)

[Português](README.md) · [Features](#features) · [Install](#install) · [Shizuku](#hide-the-original-bar-with-shizuku) · [FAQ](#faq) · [Privacy](PRIVACY.md)

</div>

---

## What it is

**Barra de Status** is an Android customization app that draws, over the original status bar, a faithful replica of the **iPhone (iOS 27)**, **Xiaomi (HyperOS 4)**, **Samsung (One UI 9)** and **Realme (Realme UI)** bars. It works on any Android phone, needs no root, and reads everything from the system itself.

Looking for an **iOS status bar for Android**, an **iPhone status bar on Android**, a **custom status bar**, **hide status bar with Shizuku**, or **notification icons in the status bar**? This is it.

## Features

**Look**
- 4 styles: iOS 27, HyperOS 4, One UI 9, Realme UI, with icons drawn to match the originals
- Auto, light or dark theme that adapts to the screen behind it
- Solid, **Liquid Glass** or transparent background, with adjustable color and opacity
- Use your own font (import a `.ttf` or `.otf`), including for the battery number
- Per-icon size, position and spacing; adapts to DPI and rotation

**Clock and battery**
- 24h, seconds, **milliseconds**, date, weekday and custom name
- Battery percentage, charging, battery saver (yellow) and temperature

**Network and status**
- **Single or dual SIM** signal, 4G, LTE, 5G, 5G+, H+, network speed
- Wi-Fi, VPN, airplane mode, Do Not Disturb, silent, alarm, Bluetooth, NFC, hotspot
- Camera and microphone privacy dots

**Notification icons**
- Show or hide, **size**, **spacing**, **max count** and extra space
- **Hide icons of specific apps**
- Monochrome icons on Android brand styles

**Original bar**
- **Hide the original bar** with Shizuku (root or ADB) or direct root, with automatic fallback
- Choose what to hide: system icons, clock and notification icons

**General**
- 12 languages, in-app terms and privacy policy
- Pure Java, no external libraries

## Install

1. Download the APK from **Releases** and install it.
2. Open the app and grant the permissions under **Permissions**:

| Permission | Why |
|---|---|
| Display over other apps | draw the bar |
| Notification access | show icons (message content is never read) |
| Phone | signal level, network type and SIM count |
| Accessibility | lock screen, control center and background color |
| Shizuku | hide the original bar (optional) |

3. Tap **Enable bar**.

> **Android 13+, installed from an APK:** if Accessibility or Notification access are blocked, go to *Settings > Apps > Barra de Status*, tap the three dots and choose **Allow restricted settings**.

## Hide the original bar with Shizuku

Without Shizuku, the app's bar covers the original with a solid background (works on any phone). With it, the original disappears for real.

1. Install [Shizuku](https://shizuku.rikka.app/) and start the service (Wireless debugging on Android 11+, or root).
2. In the app, turn on **Hide the original bar (Shizuku or root)** and tap **Allow** on the Shizuku prompt.
3. If you denied it before, tap the status text or **Open Shizuku** and allow the app under *Authorized apps*.

How it works:
- The original bar is hidden **only while the app's bar is on**; turning the bar off brings it back instantly.
- With Shizuku via **root** it re-hides after a reboot. With **ADB**, start Shizuku again after a reboot and the app re-applies by itself.
- Without Shizuku it tries direct root (`su`); without root it falls back to the solid background.
- Turn the option off before uninstalling (or reboot afterwards).

## FAQ

**Does it need root?** No. Root and Shizuku are only for hiding the original bar.

**Which Android versions?** The app runs on Android 8.0+. Hiding via Shizuku targets Android 11 to 17.

**Does it collect data or use the internet?** No. No internet permission, ads or trackers. See the [privacy policy](PRIVACY.md).

**Why Accessibility?** Only to detect the lock screen and control center and adapt color to the background. No screen content is read or stored.

**Is it official from Apple, Xiaomi, Samsung or Realme?** No. It is independent and not affiliated.

## Build

Pure Java, `minSdk 26`, `compileSdk 30`. Open the folder in AIDE or Android Studio, or use `aapt`, `javac -source 8`, `dx`/`d8`, `zipalign` and `apksigner` with the API 30 `android.jar`.

## Licenses and trademarks

iOS, iPhone, HyperOS, Xiaomi, One UI, Samsung, Realme and Realme UI belong to their owners. Independent app, no affiliation.
Includes the [Shizuku API](https://github.com/RikkaApps/Shizuku-API) (Apache 2.0) and the Inter font (SIL OFL 1.1). See [`NOTICE.txt`](NOTICE.txt).

<sub>Keywords: iOS status bar Android, iPhone status bar Android, iOS 27 status bar, HyperOS status bar, One UI status bar, Realme UI status bar, custom status bar, Shizuku hide status bar, notification icons, dual SIM, Liquid Glass, overlay.</sub>
