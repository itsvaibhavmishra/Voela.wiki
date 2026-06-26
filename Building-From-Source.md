# Building From Source

## Requirements

- JDK 17
- Android SDK 36
- Android NDK 28.2.x (the native components are built with ndk-build)
- A device or emulator running Android 8.0 (API 26) or newer, arm64-v8a

## Clone and build

```bash
git clone https://github.com/itsvaibhavmishra/Voela.git
cd Voela
./gradlew assembleRelease
```

The APK is written to `app/build/outputs/apk/release/`.

## Signing

- **Local builds** fall back to the debug signing key, so the APK is installable for testing.
- **Release builds** are signed with a release keystore. The keystore and its passwords are supplied through environment variables (in CI, from repository secrets) or a local `keystore.properties` file. When neither is present, the build uses the debug key.

The inputs used are:

- `KEYSTORE_FILE` (or `storeFile` in `keystore.properties`)
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

`keystore.properties` and keystore files are git-ignored and must never be committed.

## Version

The app version comes from `version.properties` at the project root (`VERSION_NAME` and `VERSION_CODE`), which Gradle reads at build time. See [Releases and Versioning](Releases-and-Versioning).

## Notes

- The build targets `arm64-v8a` only.
- The DTTNet model ships as an app asset, so no extra download is needed.
