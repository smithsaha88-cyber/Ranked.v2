# RANKED Android APK build project

This project packages the existing RANKED web app into a basic Android application with a launcher icon and an offline local WebView.

## Build on GitHub (no PC required)

1. Upload the contents of this folder into the root of the existing `Ranked.v2` GitHub repository. Keep the `.github/workflows/build-apk.yml` file in that exact path.
2. In GitHub, open the repository's **Actions** tab.
3. Select **Build RANKED Android APK** and tap **Run workflow** (or wait for the upload-triggered build).
4. Open the completed workflow run. Under **Artifacts**, download `RANKED-Android-APK`.
5. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
6. Open the APK on your Android phone and follow Android's install prompt. Only install APKs you built from your own repository.

The debug APK is suitable for personal testing. A Play Store release would need a separately signed release build.
