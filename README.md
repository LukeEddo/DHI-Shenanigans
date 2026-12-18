# DHI-Shenanigans

An absolutely pointless app for nothing but shits and giggle

## DHI Shenanigans v0.1
Standalone Android nonsense simulator. Offline, no Android permissions, no accounts or analytics. All effects are simulated. Sound toggle, persistent incident count and bubble best score. Zipper sequence ends in a comic classified incident screen.

## Build
Open the Actions tab and select Build DHI Shenanigans APK. The workflow builds a debug-signed APK on push or manual dispatch. Download the APK artifact from a successful run, extract it, and install app-debug.apk. Artifact retention is three days. Debug signing is for local testing; configure a persistent signing key before release to support upgrades.

## Local build
JDK 17, Gradle 8.10.2, Android SDK platform 35 and build tools 35.0.0. Run gradle :app:assembleDebug. Output: app/build/outputs/apk/debug/app-debug.apk.

## Preview
Open app/src/main/assets/index.html in a modern browser. Audio begins after user interaction. Android device installation and native compile require verification.
