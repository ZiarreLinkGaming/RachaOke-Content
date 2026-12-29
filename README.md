# RACHA-😄KE downloads

This is the official public runtime repository for app updates and authorized library releases. The app reads `manifest.json` on `main`; the GitHub Contents API is its fallback.

## App updates
1. Build and test an APK with the same application ID and signing certificate.
2. Upload it to a tagged GitHub release.
3. Update `manifest.json` with `appUpdate.versionCode`, `versionName`, `apkUrl`, `changelog`, and `forceUpdate`. Increase the build number for each release. Do not enable forced updates before testing the APK and download.

## Library files
Publish only compatible media and catalog files authorized for distribution. Place the matched index and blob in the same release. In `manifest.json`, list each file with `folder`, `fileName`, `url`, exact `size` in bytes and a SHA-256 hash. The app uses `idx/rachaidx` and `idx/rachablob`.

The live empty `files` array is intentionally inactive pending catalog verification. The app must be able to download and verify both files before replacing an existing library.

Keep this repository public for anonymous Android downloads; do not put tokens or signing keys in it.
