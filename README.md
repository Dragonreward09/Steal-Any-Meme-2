# Steal Any Meme 2

Current release: **2.4.0**. This release fixes the APK archive layout: Android now finds the launcher code at the expected `classes.dex` path. The companion page remains bundled at `assets/index.html`.

Version 2.4.0 is signed with a new release key. Uninstall older versions before installing it; Android will reject an APK signed with a different key as an in-place update. Keep the 2.4.0 keystore private and use it for future releases.

## Publishing an app update

1. Update `Steal_Any_Meme_2.html` as needed and set the new `MAJOR.MINOR.PATCH` version and notes in `app-update.json`.
2. Build the Android wrapper with its launcher DEX at the APK root as `classes.dex`, and increment `versionCode` and `versionName`.
3. Sign with the private 2.4.0 release key, then replace `Steal_Any_Meme_2.apk` and add a versioned APK copy.

Keep the release signing key private and backed up. A signing key cannot be recovered from an APK.