# Android Gradle build test repo

Android Gradle project for build output verification: ABI splits are enabled, so the release build produces multiple per-ABI APKs instead of a single release APK.

- Gradle Wrapper 8.13
- AGP 8.13.x
- compileSdk / targetSdk / minSdk 35
- JDK 17 target

Build:

```bash
./gradlew assembleRelease
```
