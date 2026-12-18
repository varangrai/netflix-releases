# Netflix Releases

Distribution repository for prebuilt Netflix client packages across TV, desktop, and tablet platforms. Binary artifacts are attached to [GitHub Releases](https://github.com/varangrai/netflix-releases/releases) rather than committed to git.

## Supported Platforms

| Platform | Target Devices | Artifact Naming Pattern | Notes |
| --- | --- | --- | --- |
| Android TV / Fire TV | Fire TV Stick, Sony Bravia, Google TV, NVIDIA Shield TV | `Netflix-TV-<abi>-vX.Y.Z.apk` | Signed release APK builds |
| macOS | Apple Silicon / Intel Macs running macOS 14.0+ | `Netflix-macOS-vX.Y.Z.zip` | Packaged `Netflix.app` bundle |
| iPad iOS 12+ | Legacy and modern iPads running iOS 12.0+ | `Netflix-iPad-iOS12-vX.Y.Z.ipa` | Signed IPA package |
| LG webOS | LG Smart TVs running webOS | `Netflix-webOS-vX.Y.Z.ipk` | Packaged `.ipk` app bundle |

### LG webOS Default Addons

The public `Netflix-webOS` `.ipk` ships only with unauthenticated public defaults (`https://v3-cinemeta.strem.io/manifest.json` and `https://opensubtitles-v3.strem.io/manifest.json`). Personal addons and provider URLs are not bundled; users configure personal addons directly in-app on the TV.

## Choosing the Right Android TV / Fire TV APK ABI

Pick the APK matching your device architecture:

- `armeabi-v7a`: Use for Amazon Fire TV Stick and other 32-bit Fire OS / 32-bit Android TV devices.
- `arm64-v8a`: Use for 64-bit Android TV / Google TV devices such as Sony Bravia, Google TV Streamer, and NVIDIA Shield TV.
- `universal`: Compatible with any Android TV or Fire TV device if you are unsure of the device CPU architecture (larger download size).

## TV In-App Auto-Updates

Android TV and Fire TV builds include built-in update checks:

1. On app launch or manually via **Settings > About > Check for updates**, the TV client queries `https://api.github.com/repos/varangrai/netflix-releases/releases/latest`.
2. When a newer non-draft, non-prerelease version is published, the app automatically matches the release asset filename containing the device ABI (`armeabi-v7a`, `arm64-v8a`, or `universal` fallback).
3. The update downloads and triggers the in-place APK installer directly on the TV without needing a USB drive or ADB sideload.

## Maintainers

See [RELEASE_GUIDE.md](RELEASE_GUIDE.md) for instructions on bumping versions, building release APKs, sanitizing staged artifacts, and publishing `v2.0.1+` releases.
