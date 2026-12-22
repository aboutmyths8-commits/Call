# Clap & Snap Call Control (Real Native Android App)

A ready-to-compile **Android (Kotlin)** starter project that listens to the microphone during incoming/active calls:
- **Clap** (0.4–1.8 kHz impulse) → `TelecomManager.acceptRingingCall()`
- **Finger Snap** (2.4–5.5 kHz sharp impulse) → `TelecomManager.endCall()`

> Requires **Android 9 (API 28)** or newer.

## Option 1: Build Your `.apk` in the Cloud with GitHub Actions (No PC Needed)
1. Unzip this project.
2. Create a new **Public** repository on GitHub (via browser).
3. Upload all extracted files/folders (keeping the exact folder structure, including `.github/workflows/build.yml`).
4. Open the **Actions** tab on GitHub → click the **Build Android APK** workflow run.
5. When it turns green, download **clap-snap-call-debug-apk**, unzip it, and tap `app-debug.apk` on your Android phone to install!

## Option 2: Build Locally with Android Studio
1. Install Android Studio on a computer.
2. Choose **Open** → select this unzipped folder.
3. Let Gradle sync, connect your Android phone via USB (with USB Debugging on), and click **Run**.

## First-Time Setup on Your Phone
1. Open **Clap & Snap Call** and tap **Grant Required Permissions** (allow Mic, Phone, Answer Calls, and Notifications).
2. Turn **Enable Clap & Snap Call Control** ON.
3. Test sensitivity in a quiet room, and adjust the slider if needed (higher number = less sensitive).
