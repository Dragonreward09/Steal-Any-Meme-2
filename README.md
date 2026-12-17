# Steal Any Meme 2

Current Android release: **3.6.1**. The app bundles the companion page at
`assets/index.html` and keeps the launcher DEX at the APK root as
`classes.dex`.

[Download the v3.6.1 APK](./Steal-Any-Meme-2-v3.6.1.apk)

The v3.6.1 APK uses the same signing key as v3.6.0 and can update it in place.
Older versions signed with the original key must be uninstalled first. Keep
the v3.6 keystore private and backed up for future updates. The keystore is
not included in this repository.

The bundled page no longer contains a hard-coded offline owner password.
Without an authentication server, accounts are stored locally on this device
and do not sync across devices. The app uses that local account mode when the
host does not implement its `/auth/login` and `/auth/register` routes.

## Publishing an app update

1. Update `Steal_Any_Meme_2.html` and set the app version and notes in
   `app-update.json`.
2. Rebuild the Android wrapper with the updated page and increment
   `versionCode` and `versionName`.
3. Sign with the private v3.6 release key, then replace
   `Steal_Any_Meme_2.apk` and add a versioned APK copy.

Signing keys cannot be recovered from APK files. Never commit the keystore or
its password.
