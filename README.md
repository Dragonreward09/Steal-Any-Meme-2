# Steal Any Meme 2

The current Android release is `v2.0.0`. The app checks the latest GitHub release for a newer `vMAJOR.MINOR.PATCH` tag with an APK asset. Tapping **Update now** opens the APK download; Android will ask the user to confirm installation.

## Publishing an app update

1. Update `CURRENT_APP_VERSION` in `Steal_Any_Meme_2.html` and increment the Android `versionCode` and `versionName`.
2. Build the APK and sign it with the same private release key.
3. Create a GitHub release using the matching `vMAJOR.MINOR.PATCH` tag and attach the APK.

Keep the release signing key private and backed up. Version 2.0.0 uses a new signing key, so users of the earlier APK must uninstall it before installing this release.