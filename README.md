# Crystal Saga — Android build

This folder is a complete Android app that opens **https://crystalsaga.base44.app/** full screen in a
WebView. The GitHub Actions workflow in `.github/workflows/android.yml` builds an
installable APK and publishes it to this repository's **latest** release — the
same setup the Dexronic launcher uses.

## Publish it (no Android Studio needed)

1. Create a new repository on GitHub (public or private).
2. Upload every file in this folder to the repository root and commit
   (`git push`, or "Add file → Upload files" on github.com).
3. Open the **Actions** tab → **Build Android app**. It starts on its own; press
   **Run workflow** if it does not.
4. When the run is green, open **Releases** → **Latest build** and download
   `app-release.apk`.
5. Install it on the phone (allow installing from unknown sources).

Your permanent download link (put it on your store page):

```
https://github.com/<your-account>/<your-repository>/releases/latest/download/app-release.apk
```

## How the app behaves

- **Fullscreen** — the game starts with the system bars hidden and the window
  edge to edge, and the bars stay hidden when the game regains focus.
- **Notch safe** — the window runs under the display cutout, but the game surface
  is padded by the cutout inset, so no part of the game hides behind a notch or
  a punch hole.
- **Screen fit** — the WebView fills the screen, uses the wide viewport and never
  zooms, so the game keeps its own aspect ratio on any phone.
- **Splash** — the logo splash stays on screen until the game's first page has
  loaded, so there is no white flash.
- **Icon & splash** — both are rendered from `assets/logo.png` by the workflow.

## Change something

- **Start address** — `app/src/main/res/values/strings.xml` → `start_url`.
- **App name** — same file → `app_name`.
- **Logo** — replace `assets/logo.png`; the icon and splash are rebuilt on the next run.
- **Orientation** — `app/src/main/AndroidManifest.xml` (`screenOrientation`).
- **Package name** — `app/build.gradle.kts` (`namespace` and `applicationId`).

## Before you publish to Google Play

The workflow signs the APK with the default debug key so it installs straight
away. Google Play needs your own signing key: add it as a repository secret and
reference it from the `release` build type in `app/build.gradle.kts`.
