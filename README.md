# Steal Any Meme 2

Current release: **2.1.0**. The app checks `app-update.json` for a newer `MAJOR.MINOR.PATCH` version. **Update now** opens the APK download; Android then asks the user to confirm installation.

## Publishing an app update

1. Update `CURRENT_APP_VERSION` in `Steal_Any_Meme_2.html` and increment the Android `versionCode` and `versionName`.
2. Build the APK and sign it with the same private release key.
3. Replace `Steal_Any_Meme_2.apk`, then update `app-update.json` with the new version and notes.

Keep the release signing key private and backed up. Version 2.0.0 uses a new signing key, so users of releases older than 2.0.0 must uninstall the previous app before installing it.