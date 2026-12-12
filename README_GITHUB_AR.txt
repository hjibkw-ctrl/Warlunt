# WARFRONT Android 3D prototype

## Build an APK with GitHub Actions (no AndroidIDE required)

1. Create a **public or private** repository on GitHub.
2. Extract this ZIP on your phone.
3. Upload the **contents** of this folder to the repository root (including the hidden `.github` folder).
4. Open the repository's **Actions** tab.
5. Select **Build WARFRONT APK** and press **Run workflow** if it has not started automatically.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, scroll to **Artifacts**, and download `WARFRONT-debug-APK`.
8. Extract the downloaded artifact ZIP; install `app-debug.apk` on your Android phone.

The first build can take several minutes. Keep the repository workflow file at:
`.github/workflows/android.yml`

## Notes
- This is an early prototype, not a finished commercial game.
- The current 3D scene uses Three.js from a CDN, so the game needs internet access when opened.
- The APK is a debug build for testing.
