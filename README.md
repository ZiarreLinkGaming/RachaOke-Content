# RACHA-😄KE downloads

This is the official public runtime repository for app updates and authorized library releases. The app reads `manifest.json` on `main`; the GitHub Contents API is its fallback.

## App updates
1. Build and test an APK with the same application ID and signing certificate.
2. Upload it to a tagged GitHub release in this repository.
3. Update `manifest.json` with `appUpdate.versionCode`, `versionName`, `apkUrl`, `changelog`, and `forceUpdate`. Increase the build number for each release. Do not enable forced updates before testing the APK and download. Preserve the library file entries.

## Library files
The `catalog-001` release is configured in the live `manifest.json` with both catalog files, their exact sizes and SHA-256 digests from GitHub. Android device download and playback testing is still required.

Publish only compatible media and catalog files authorized for distribution. Place the matched index and blob in the same release. In `manifest.json`, list each file with `folder`, `fileName`, `url`, exact `size` in bytes and a SHA-256 hash. The app uses `idx/rachaidx` and `idx/rachablob`. The app must download and verify both files before replacing an existing library.

Keep this repository public for anonymous Android downloads; do not put tokens or signing keys in it.

## Optional library folders
Add compatible authorized files under [assets](assets/), [bgphoto](bgphoto/), [bgv](bgv/), [font](font/), [mp3s](mp3s/), [scoring](scoring/), [songs](songs/), [sound](sound/) or [videos](videos/). The Actions workflow publishes them to the library-sync release and updates manifest.json. The idx folder is reserved; keep the matched catalog in Releases. Check Actions for completion, then sync from Settings. Existing local files are kept; publish a changed optional file under a new name. GitHub Git files have size limits; use Releases manually for large files. Do not upload credentials or private files.
