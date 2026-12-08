# Emmanuel's Optometry — Android project

This project wraps the current phone-friendly HTML study app in a native Android WebView container. The HTML is bundled in `app/src/main/assets/index.html`, so the learning content can open offline.

## Build an APK with Android Studio

1. Install Android Studio on a computer.
2. Open this project folder (`EmmanuelsOptometryAndroid`).
3. Allow Android Studio to sync Gradle and install the Android SDK platform it requests (API 35).
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK will be created at:
   `app/build/outputs/apk/debug/app-debug.apk`
6. Transfer that APK to your Android phone and install it. If Android asks, allow installation from that file manager/browser.

## Notes
- App name: Emmanuel's Optometry
- Package: `com.emmanuelsoptometry.app`
- Minimum Android version: Android 6.0 (API 23)
- App content is stored locally in the APK.
- This is a buildable Android Studio project, not a precompiled APK. A working Android SDK/Gradle build environment is required to produce the APK.
