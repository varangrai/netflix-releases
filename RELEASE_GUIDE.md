# Release Guide

Follow these steps to build, verify, and publish `v2.0.1+` releases to `varangrai/netflix-releases`.

## 1. Bump Version in Android TV Project

In `nuvio-lite/app/build.gradle.kts`, increment both version fields for the target release `X.Y.Z`:

- `versionCode`: Increment strictly by at least `1` over the previous release.
- `versionName`: Set to `"X.Y.Z"` (for example, `"2.0.1"`).

## 2. Build Release APKs

From the `nuvio-lite` directory, run the Gradle release build:

```bash
./gradlew :app:assembleFullRelease
```

Ensure signing configuration (`local.properties` and keystore files) stays local and is never committed or bundled into release archives.

## 3. Rename Release APKs by ABI

Copy and rename the generated APKs into `staging/` so every asset filename explicitly includes its ABI identifier (`armeabi-v7a`, `arm64-v8a`, or `universal`) and release version `vX.Y.Z`:

- `Netflix-TV-armeabi-v7a-vX.Y.Z.apk` (Fire TV Stick / 32-bit Fire OS)
- `Netflix-TV-arm64-v8a-vX.Y.Z.apk` (Sony Bravia / Google TV / Shield 64-bit)
- `Netflix-TV-universal-vX.Y.Z.apk` (Any Android TV device)

Keeping `armeabi-v7a`, `arm64-v8a`, and `universal` in the exact asset filenames is required so the TV in-app updater selects the matching ABI build automatically.

## 4. Stage and Audit Non-TV Builds (When Updated)

Stage non-TV binaries into `staging/` (gitignored) and audit every archive before upload:

- **macOS**: Package `/Applications/Netflix.app` with `ditto -c -k --sequesterRsrc --keepParent /Applications/Netflix.app staging/Netflix-macOS-vX.Y.Z.zip` and verify contents with `unzip -l`.
- **iPad iOS 12+**: Verify the `.ipa` contents with `unzip -l` and copy to `staging/Netflix-iPad-iOS12-vX.Y.Z.ipa`.
- **LG webOS**: Ensure the public `.ipk` only bundles unauthenticated public defaults (`https://v3-cinemeta.strem.io/manifest.json` and `https://opensubtitles-v3.strem.io/manifest.json`) in `js/config.js` with zero personal addon URLs or API keys, inspect with `ar -t` / `tar -ztvf`, and stage as `staging/Netflix-webOS-vX.Y.Z.ipk`.

Pre-upload checklist for all artifacts:

- Confirm zero `state_v2.json`, `.env`, `local.properties`, `.jks`, `.keystore`, `.p12`, `.key`, or private API keys/tokens are present inside any archive.
- Confirm `git status` in `repo/` stays clean and never tracks `staging/` or binary packages.

## 5. Publish GitHub Release (`vX.Y.Z`)

Create and publish the GitHub Release for tag `vX.Y.Z`:

- Tag name: `vX.Y.Z` (for example, `v2.0.1`).
- Release flags: Must be **non-draft** (`draft: false`) and **non-prerelease** (`prerelease: false`).
- Attached assets: Upload the renamed APK files (`Netflix-TV-armeabi-v7a-vX.Y.Z.apk`, `Netflix-TV-arm64-v8a-vX.Y.Z.apk`, `Netflix-TV-universal-vX.Y.Z.apk`) plus any updated macOS/iPad/webOS packages.

Because the TV app polls `https://api.github.com/repos/varangrai/netflix-releases/releases/latest`, publishing a non-draft, non-prerelease release tag `vX.Y.Z` makes every TV automatically detect and install the update in-place on next launch or via **Settings > About > Check for updates**.
