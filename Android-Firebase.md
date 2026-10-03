# Personal Firebase on Android

Kubble's personal Android setup now uses a real Firebase project instead of the dummy build configuration. It reuses upstream's Firebase Authentication and Firestore code; no application runtime changes were needed.

The canonical setup guide, including owner-only Firestore rules, is [docs/android-firebase.md](https://github.com/kumekay/kubble/blob/master/docs/android-firebase.md) in the fork.

## Local configuration

- `androidApp/src/google-services.json`: downloaded Android configuration for package `coredevices.coreapp`.
- Root `local.properties`: `googleClientId` set to the project's **Web** OAuth client ID (`client_type: 3`).
- The installed APK's signing-certificate SHA-1 must be registered in Firebase.
- Anonymous and Google authentication providers are enabled, with a default Firestore database and explicitly published rules.

The fork now ignores the personal Android Firebase JSON in `.gitignore`; `local.properties` was already ignored. Neither personal file is committed. CI still builds with the dummy configuration. No service-account key is required.

## User-visible behaviour

Settings → Phone → General → **Sign In – Pebble Account** → **Sign in with Google** signs into the personal Firebase project, despite the inherited Pebble label. The menu then shows **Sign Out – Pebble Account** with the user's email. Rebble login is separate.

Firebase stores the account identity, the watchapp/watchface locker identifiers and optional Timeline tokens, known-watch metadata, and the user document with optional integration tokens. Locker binaries remain in their respective stores. Known-watch metadata is not a Bluetooth-pairing backup, and local settings are not automatically backed up.

The documented rules restrict profile, locker, and watch data to the matching authenticated UID; app reads of `user_config` are allowed only for the owner. Index/Ring cloud collections and other paths remain denied. The setup does not grant access to Core Devices' private backends.

## Verification

- Debug APK `kubble-1.14.0.1+ecd45f86-firebase-debug.apk` built and copied to `~/notes/exchange`.
- All 170 `util` and `pebble` host tests passed.
- APK configuration and signing fingerprint were checked against the downloaded JSON.
- The user published the Firestore rules and confirmed that Google sign-in works on Android.
- Cross-install locker recovery and authorization-isolation tests have not been performed.
