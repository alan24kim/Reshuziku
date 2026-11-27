# ResShizuku (rebuilt)

Android utility to adjust display resolution and density through Shizuku. It offers 85%, 75%, 66%, and 50% presets and a 15-second confirmation/revert prompt. Shell service allow-list is limited to `wm size` and `wm density` commands.

## Build on GitHub (phone-friendly)
1. Create a GitHub repository and upload the contents of this folder (including `.github`).
2. Open **Actions** and run **Build APK** (or push files to trigger it).
3. Download the `ResShizuku-debug-apk` artifact from the successful run and extract the APK.

## Build locally
Open in Android Studio and run `assembleDebug` with JDK 17, Android SDK 34 and Gradle 8.7.
