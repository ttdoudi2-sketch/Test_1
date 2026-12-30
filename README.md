# 3:1 Iyd_test (Android)

Build the APK
1. Open this folder in Android Studio (Ladybug or newer). It creates the Gradle wrapper automatically.
2. Wait for the Gradle sync to finish.
3. Menu: Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The APK is at app/build/outputs/apk/debug/app-debug.apk. Rename it to 3-1_Iyd_test.apk.
5. For a release APK: Build > Generate Signed App Bundle / APK > APK, create a keystore, then choose release.

Notes
- Package name is com.iyd.test31 (Android package names cannot contain ":", so the display name is "3:1 Iyd_test").
- Mirror: scans the Wi-Fi for Cast devices and opens the phone's Cast screen to start mirroring.
- Files: send to another phone or tablet running this app by IP address. Receive saves files to Downloads.
- Requires Android 10 (API 29) or newer.
