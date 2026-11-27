# AJ Space Frontier: Android APK project

This folder is a ready-to-build Capacitor project. The game lives in `www/index.html`.

## Option A: Build with GitHub (no installs, works from a phone)

1. Create a free GitHub repository and upload everything in this folder
   (keep the `.github` folder).
2. Open the **Actions** tab, choose **Build Android APK**, then **Run workflow**.
3. When it finishes (about 5 minutes), open the run and download
   **AJ-Space-Frontier-apk**. Unzip it to get `app-debug.apk`.
4. Copy the APK to your Android phone and tap it to install
   (allow "Install unknown apps" when asked).

## Option B: Build on a computer

Requires Node 18+, Java 17 and Android Studio (for the Android SDK).

```
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

The APK appears at `android/app/build/outputs/apk/debug/app-debug.apk`.
Or run `npx cap open android` and use Build > Build APK(s) in Android Studio.

## Notes

- App ID: `com.ajspacefrontier.game`. Change it in `capacitor.config.json`
  before publishing to Google Play.
- The game loads fonts from Google Fonts, so the first launch needs internet.
  Without it, the game falls back to system fonts and still works.
- This builds a debug APK, fine for personal installs. Google Play needs a
  signed release build (AAB).
