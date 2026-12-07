# LottoPulse — Android APK Project (Pixel Material You Edition)

This project wraps the Pixel-themed **LottoPulse** mobile app inside a native Android 15/16 (`targetSdk 35`) edge-to-edge `WebView` container with persistent local storage, live NY Open Data lottery sync (`data.ny.gov`), adaptive Pixel launcher icons, and JSON ticket import/export.

## Option 1: Build the `.apk` in the Cloud (No Local Software Needed)
1. Create a new repository on GitHub and upload the contents of this folder.
2. Open the **Actions** tab in your GitHub repository and run **Build LottoPulse APK** (it also runs automatically on push to `main`).
3. Download `LottoPulse-debug-apk` from the workflow summary, unzip it, and tap `app-debug.apk` on your Pixel / Android phone to install.

## Option 2: Build Locally in Android Studio
1. Extract this archive and open the `LottoPulseAndroid` folder in **Android Studio**.
2. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Copy `app/build/outputs/apk/debug/app-debug.apk` to your phone and open it to install.
