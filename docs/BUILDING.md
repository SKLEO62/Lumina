# Building Lumina Browser

## Requirements

- Android Studio with Kotlin and Android Gradle Plugin support.
- JDK compatible with the Gradle wrapper and Android Gradle Plugin configured in the repository.
- Android SDK platform/build tools matching the project configuration.
- Android emulator or Android device for runtime checks.
- Firebase project/configuration required by the Gemini integration.

## Android configuration

Values from `app/build.gradle.kts`:

- `namespace = "com.example"`
- `applicationId = "com.aistudio.luminabrowser.vxrqt"`
- `minSdk = 24`
- `compileSdk = 36` (minor API level 1)
- `targetSdk = 36`
- `versionCode = 1`
- `versionName = "1.0"`
- Java source/target compatibility: 11

These values describe the current Gradle configuration, not a verified release artifact.

## Open the project

1. Clone or download the repository.
2. Open the project root in Android Studio.
3. Allow Gradle sync to complete.
4. Install SDK components requested by Android Studio.
5. Review Firebase configuration and local environment files.
6. Run a debug build and install it on an emulator/device.

## Gemini configuration

The current source uses Firebase AI Logic and Gemini. Check the Firebase configuration expected by the project before running AI actions.

- Keep private configuration out of Git.
- Do not commit API keys, service-account files, debug tokens or signing keys.
- Use `.env.example` only as a template; never replace it with real credentials.
- Check Firebase App Check configuration for the environment in which the app is being tested.

## Build commands

From the repository root:

- Linux/macOS: `./gradlew assembleDebug`
- Windows: `gradlew.bat assembleDebug`
- Unit tests: `./gradlew test`

These are the expected commands. They are not a claim that the current commit has already built successfully. Record the first actionable Gradle error, JDK version, Android SDK version and operating system when reporting a failure.

## Device verification

After a successful build, verify at least:

1. App launch and first-run screen.
2. URL entry, navigation, reload and back/forward.
3. Regular and incognito tab creation/switching/closing.
4. Bookmarks, history, downloads and clear-data behavior.
5. Reader mode, text zoom, TTS and QR tools.
6. Gemini AI streaming, errors, cancellation and page-context disclosure.
7. Theme and wallpaper settings.
8. No real credentials or secrets are preloaded.

## Signing and release

- Keep keystores and signing passwords outside version control.
- Release signing is separate from local debug signing.
- Do not publish an APK as a release until the build is reproducible and installation/runtime checks pass.
