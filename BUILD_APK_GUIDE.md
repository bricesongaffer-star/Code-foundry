# How to Build the Cold Foundry Android APK

This project wraps your `www/index.html` game into a native Android APK using **Capacitor** and **Android Studio**.

## What You Need (One-Time Setup)
1. **Node.js (LTS)** — Download and install from https://nodejs.org
2. **Android Studio** — Download and install from https://developer.android.com/studio
   - During setup, make sure **Android SDK**, **Android SDK Platform**, and **Android SDK Build-Tools** are checked.

---

## Step-by-Step: Build Your APK

1. **Unzip this folder** somewhere easy to find (e.g., `Desktop/cold_foundry_android`).
2. **Open a terminal / Command Prompt** inside that folder.
3. **Install Capacitor & add the Android project:**
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   ```
4. **Open in Android Studio:**
   ```bash
   npx cap open android
   ```
   Wait 1–2 minutes for Gradle to finish syncing on the first open.
5. **(Optional) Lock Landscape Mode:**
   In Android Studio, open `android/app/src/main/AndroidManifest.xml`, find `<activity ... android:name=".MainActivity"`, and add:
   ```xml
   android:screenOrientation="sensorLandscape"
   ```
6. **Build the APK:**
   In Android Studio's top menu:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)**
   When it finishes, click **locate** in the bottom-right notification! Your installable APK will be at:
   `android/app/build/outputs/apk/debug/app-debug.apk`
7. **Install on your phone:**
   - Copy `app-debug.apk` to your Android phone (USB, Google Drive, or email).
   - Tap it on your phone and allow **"Install unknown apps"** when prompted.

---

## Optional: Make It Work 100% Offline
Right now `www/index.html` loads Three.js (`r128`) from Cloudflare's CDN (`cdnjs.cloudflare.com`), so the game needs an internet connection when opening the app. To make it fully offline:
1. Download `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`
2. Save it into `www/three.min.js`
3. In `www/index.html`, change the `<script src="https://cdnjs.cloudflare.com/..."></script>` line to:
   ```html
   <script src="./three.min.js"></script>
   ```
4. Run `npx cap sync android` and rebuild the APK.
