# Building the Android APK

The game is a **single self-contained HTML file** with no network calls, so it wraps
into a native app cleanly. Nothing in `pwa/` needs rewriting.

## Route A — Capacitor (recommended)

Produces a real installable APK/AAB you can put on Google Play. It ships a WebView
that loads the bundle from local assets, so the app works entirely offline.

### One-off setup

    npm install
    npm run build          # inlines everything into pwa/index.html
    npx cap add android    # creates the android/ project

### Every build

    npm run apk:debug      # android/app/build/outputs/apk/debug/app-debug.apk
    npm run apk:release    # an .aab for the Play Store

### Requirements
- **JDK 17** — Android Gradle Plugin 8 rejects JDK 11
- Android SDK, platform 34, build-tools 34
- ~4 GB RAM for Gradle. On a constrained machine add to `android/gradle.properties`:

      org.gradle.jvmargs=-Xmx1536m
      org.gradle.daemon=false
      org.gradle.parallel=false

## Route B — GitHub Actions (no local toolchain)

`.github/workflows/android.yml` is ready. Push to `main`, or run it manually, and
download the `bequest-debug-apk` artifact. The workflow **runs the full test
suite and the state audit first and refuses to build if either fails.**

This is the reliable path if your machine cannot host the Android toolchain.

## Route C — Trusted Web Activity

Thinnest possible wrapper, but requires the game to be hosted on HTTPS and a
`.well-known/assetlinks.json` on that domain. Use `bubblewrap init`. Chosen only
if you want the app to auto-update without store releases.

## Making every build install over the last one

Android refuses to upgrade an app when the new APK is signed with a different
key, and it refuses to install an APK whose `versionCode` is not higher than the
one already on the device. CI handles the version automatically, but the
**signing key must be stable**, and a GitHub runner generates a fresh debug key
on every run unless you give it one.

### Stable Debug Keystore

A committed, stable debug keystore is maintained at `resources/bequest-debug.keystore`.
The CI workflow automatically uses this keystore, so every build is signed with the
exact same certificate and updates will install directly over previous builds without
requiring uninstallation.

If you ever wish to override it with your own secret, you can still set `DEBUG_KEYSTORE_B64`
in **Settings → Secrets and variables → Actions**.

### What CI stamps

| | |
|---|---|
| `versionCode` | `1000 + run number` — always increases |
| `versionName` | `1.0.<run number>` |
| Launcher icon | generated from `resources/icon.png` (the amber dot) |
| Adaptive icon | `resources/icon-foreground.png` on `#080c16` |
| Splash | `resources/splash.png` |
| Minimum Android | 8.0 (API 26) |
| Bequest Plus | ships locked; the Shop page has a prototype toggle |

### Release builds

A debug key is fine for testing on your own phone. For Google Play you need a
**separate release keystore**, which must never be committed and must never be
lost — it is the only way to update the app for its entire life. Store it as
`RELEASE_KEYSTORE_B64` plus passwords as secrets, and switch the workflow's
final step to `./gradlew bundleRelease`.

## Before you publish

1. **Signing.** Generate an upload keystore and add it to `android/app/build.gradle`.
   Never commit the keystore or its passwords; use GitHub Secrets in CI.
2. **Application ID** is `app.bequest.game`. It cannot be changed after release.
3. **Icons and splash.** Source art is in `assets/`. Generate the density buckets with
   `npx @capacitor/assets generate --android`.
4. **Billing.** The prices in `viewPlus()` are listed as coming soon and buy nothing. Wire them to Google Play
   Billing and keep the Plus feature gates exactly as they are — the test
   *"no content is ever locked behind payment"* must continue to pass.
5. **Cloud saves.** Marked as coming soon in the app and switched off (`CLOUD_OPEN` in
   `pwa/game.js`). Build the host per `DECISIONS.md` and `LAUNCH_CHECKLIST.md` section 5.
6. **Content rating.** The game includes crime, alcohol, drug references and gambling.
   Expect a 16+ rating; declare these honestly in the Play console questionnaire.
7. **Name.** `LEGAL.md` records why this is called Bequest and not Lifespan. Search
   the registers once more immediately before submission.

## What a release must satisfy

    node pwa/tests/suite.js     # 108 tests, must be green
    node research/audit.js      # must report no impossible states
