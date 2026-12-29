# SHOWDOWN KING

This repository wraps the supplied HTML/Canvas prototype in an Android app using Capacitor.

## Build the APK from GitHub (phone-friendly)

1. Create a new **public or private** GitHub repository named `showdown-king`.
2. Upload all files and folders from this ZIP to the repository root. Make sure `.github/workflows/build-apk.yml` is included.
3. Open the repository's **Actions** tab.
4. If GitHub asks, enable Actions. The workflow runs automatically after a push to `main`; you can also choose **Build SHOWDOWN KING APK** → **Run workflow**.
5. Open the completed workflow run, scroll to **Artifacts**, and download `SHOWDOWN-KING-debug-apk`.
6. Extract the downloaded artifact ZIP to get `app-debug.apk`, then install it on your Android phone. Android may ask you to allow installs from that browser/file manager.

## Important
- This creates a **debug APK** for testing, not a Play Store release.
- The current game is a local prototype with AI/random enemy drafting. It is **not online multiplayer** yet.
- The game title and app label are SHOWDOWN KING.
