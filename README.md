
<div align="center">

<img src="screenshots/banner.png" alt="E-Bill Estimator: Know your bill before it arrives. The History page and the Calculate page of the web version, with example bills." width="100%" />

<br />

# E-Bill Estimator

**Estimate your monthly electricity bill.**
Enter the units (kWh) you used, apply a rebate, and keep a history of past bills. The tariff is a four-block domestic rate, calculated the same way in the **Android app** and in the **web version**.

<br />

[![Open the web app](https://img.shields.io/badge/Open-Web_app-00b8a3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yutfi.github.io/Electric_Bill_Estimator_Lutfi/)
[![Download APK](https://img.shields.io/badge/Download-Android_APK-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/YutFi/Electric_Bill_Estimator_Lutfi/releases/latest)
[![Platform](https://img.shields.io/badge/Android_7.0+-API_24-3ddc84?style=for-the-badge)](#install-the-android-app)

![Java](https://img.shields.io/badge/Java_17-ed8b00?style=flat-square&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android_SDK_36-3ddc84?style=flat-square&logo=android&logoColor=white)
![Material 3](https://img.shields.io/badge/Material_3-757575?style=flat-square&logo=materialdesign&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003b57?style=flat-square&logo=sqlite&logoColor=white)
![JavaScript](https://img.shields.io/badge/Plain_JS_web_app-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-5a0fc8?style=flat-square&logo=pwa&logoColor=white)

[Features](#features) · [How it works](#how-it-works) · [Tariff](#tariff) · [Install](#install-the-android-app) · [Run](#run-it) · [Structure](#project-structure) · [Known limits](#known-limits)

<sub>The banner shows the web version with example bills typed in for the screenshot. The web link works once GitHub Pages is switched on (Settings → Pages → Source: <b>GitHub Actions</b>).</sub>

</div>

<br />

## Features

| | |
| --- | --- |
| ⚡ **Live calculation** | The bill updates as you type, with animated count-up numbers and a per-block breakdown bar. |
| 🏷️ **Rebate** | A 0 to 5 % rebate applied to the total. |
| 🗓️ **Bill history** | Save a bill for a month, then view, edit or delete it. Totals and averages are shown on the History screen. |
| ✅ **Validation** | Rejects empty, negative, decimal and unrealistic values with clear messages. |
| 🎨 **Modern UI** | Material 3 (Android) and a responsive layout (web), light and dark theme, smooth animations that respect "reduce motion". |
| 🌐 **Web extras** | Installable as a PWA, works offline after the first load, and CSV export of your history. |

| History | Dark mode | Mobile |
| --- | --- | --- |
| ![History](screenshots/web-history.png) | ![Dark](screenshots/web-dark.png) | ![Mobile](screenshots/web-mobile.png) |

## How it works

```mermaid
flowchart LR
  A["Units (kWh)<br/>and rebate"] --> B["Tariff calculation<br/>four blocks"]
  B --> C["Result<br/>total, rebate saved, average per kWh"]
  C --> D[("History<br/>SQLite on Android,<br/>localStorage on the web")]
```

1. You pick a month, enter the kWh used and choose a rebate.
2. The calculation walks through the four tariff blocks and adds up each block's charge. `docs/js/tariff.js` holds the same maths as `BillCalculator.java` in the Android app.
3. The result card shows the final cost, the rebate saved, the average per kWh and a per-block breakdown.
4. Saving a bill puts it in the history: a SQLite database on Android, the browser's local storage on the web.

## Tariff

| Block | kWh | RM / kWh |
| --- | --- | --- |
| 1 | first 200 | 0.218 |
| 2 | next 100 | 0.334 |
| 3 | next 300 | 0.516 |
| 4 | above 600 | 0.546 |

`final = total − total × rebate% / 100`. These rates are the ones used by the original app. Check them against your own utility's current tariff before relying on the figure: this is an estimate, not an official bill.

## Install the Android app

1. Open the [latest release](https://github.com/YutFi/Electric_Bill_Estimator_Lutfi/releases/latest) on your phone and download `E-Bill-Estimator.apk`.
2. Allow "install unknown apps" for your browser when asked, then open the file.
3. If you have an **older version installed from the previous APK, uninstall it first**. This release is signed with a different key, so Android will not update over it (the old history stays in the old app only).

The APK is signed with a fixed, public sideload key stored in the repo so that every release has the same signature. That is fine for sideloading, but it is **not** a Play Store signing key.

## Run it

**Web.** Open `docs/index.html` in a browser, or serve the folder: `cd docs && python3 -m http.server 8000`.

**Android.** Open the project in Android Studio and run, or `./gradlew assembleDebug`. Requires JDK 17 and the Android SDK.

**Tests.** `node tests/tariff.test.js` and `./gradlew testDebugUnitTest`.

### Deployment

- **Web:** every push to `main` that changes `docs/` runs `pages.yml`, which runs the Node test and publishes the site. One-time setup: *Settings → Pages → Build and deployment → Source: GitHub Actions*.
- **APK:** every push builds and uploads the APK as a workflow artifact. To publish a downloadable release run `git tag v2.0 && git push origin v2.0`.

## Project structure

```text
app/                     Android app (Java, Material 3, SQLite)
  src/main/java/…        MainActivity, BillCalculator, BillDatabaseHelper, list, detail, edit and about screens
  src/test/java/…        JUnit tests for the calculator
docs/                    Web version (plain HTML, CSS and JS: no build step, no dependencies)
  js/tariff.js           Same maths as BillCalculator.java
  js/app.js              UI, history (localStorage), animations
tests/tariff.test.js     Node test for the web maths
screenshots/             README images
.github/workflows/
  pages.yml              Tests and deploys /docs to GitHub Pages
  android-apk.yml        Runs unit tests, builds the APK, publishes it on tagged releases
```

## Known limits

- The web tariff was compared against the original Java `BillCalculator` on 12,024 inputs with identical results.
- The web app was exercised in headless Chrome (validation, save, edit and delete, persistence, theme, navigation, mobile layout, no console errors).
- The Android project compiles and its JUnit tests pass in GitHub Actions. The app has **not** been run on a physical device or emulator by the author of that update, so please report anything that looks off.
- The tariff is an estimate, not an official bill.
- Ideas for later: per-month charts, appliance-level estimates, tariff presets for other countries, cloud backup of history.

<div align="center">

<br />

<sub>Built by Ariff Lutfi Bin Shahrim (UiTM). MIT-style, free to learn from.</sub>

<br />

**E-Bill Estimator** · Estimate your monthly electricity bill.

</div>
