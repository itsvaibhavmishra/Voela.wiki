# Releases and Versioning

Voela uses a small, automated release pipeline driven by GitHub Actions.

## Branches

- **main**: the release branch. It is protected, so changes arrive only through pull requests, and the branch cannot be force-pushed or deleted.
- **staging**: the working and integration branch, and a sandbox. Every push builds the app and refreshes a rolling pre-release named `staging`, so any build or pipeline problem shows up here before it reaches main.

## Single source of version truth

The version lives in `version.properties` at the project root:

```
VERSION_NAME=1.1.2
VERSION_CODE=5
```

Gradle reads these at build time, so this file is the only place you change the version.

## Cutting a release

1. On a branch (usually staging), bump `VERSION_NAME` and `VERSION_CODE` in `version.properties`.
2. Open a pull request into main and wait for the staging sandbox build to be green.
3. Merge the pull request.
4. The workflow builds the signed APK and publishes a GitHub Release tagged `v<VERSION_NAME>` with the APK attached.

If the tag for the current version already exists, the publish step is skipped, so ordinary merges that do not change the version never create duplicate releases.

## The sandbox

- Pushing to staging always builds the app and refreshes the rolling `staging` pre-release.
- Treat a green staging build as the go-ahead to merge into main.

## Build concurrency

A concurrency group keeps only one in-flight run per branch. If you push again while a build is still running, the older run is cancelled automatically, so builds never pile up or race on the rolling pre-release.

## Signing in CI

Release builds are signed with a release keystore supplied through repository secrets:

- `KEYSTORE_BASE64`
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

If those secrets are not set, the build falls back to the debug key.

## In-app updates

Each published release is what the app's built-in updater looks for. Voela checks the latest GitHub release, compares it against the installed version, and offers to download and install the new APK from inside the app. This is why `VERSION_NAME` follows normal semantic versioning: the updater compares versions numerically to decide whether a release is newer.

## Downloads

Published builds are on the [Releases](https://github.com/itsvaibhavmishra/Voela/releases) page. Once installed, Voela can also update itself from within the app.
