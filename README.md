# Heavy Metal Arenas VR

The Android release is a Trusted Web Activity (TWA) so Android Chrome can provide WebXR while the game launches as a fullscreen app.

## Publishing an APK release

Push a version tag such as `v0.1-beta`. The `Build Android APK` workflow builds and signs the app, then attaches the APK to a GitHub Release in this repository. Releases require the repository Actions token to have **Contents: read and write** permission.

Before the first release, create a private PKCS12 signing key and configure these repository Actions secrets: `ANDROID_KEYSTORE_BASE64` (base64-encoded keystore), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD`. Keep the key backed up securely; future APK updates must use the same signing key.

For example, generate the key with `keytool -genkeypair -storetype PKCS12 -keystore release.p12 -alias heavy-metal-vr-release -keyalg RSA -keysize 2048 -validity 10000`. Set the secrets with `base64 -w0 release.p12 | gh secret set ANDROID_KEYSTORE_BASE64 --repo heavymetalVR/Heavy-Metal-VR-BETA-TESTING`, then use `gh secret set SECRET_NAME --repo heavymetalVR/Heavy-Metal-VR-BETA-TESTING --body 'value'` for the password (both password secrets), and alias. Add the certificate's SHA-256 fingerprint from `keytool -list -v -keystore release.p12 -alias heavy-metal-vr-release` to the hosted `/.well-known/assetlinks.json`.

The workflow publishes a prerelease APK for each pushed `v*` tag. The first release also requires **Actions > General > Workflow permissions > Read and write permissions**.

## Hosting and WebXR

The game is hosted at <https://heavymetalvr.github.io/> by the Pages workflow in the `heavymetalVR.github.io` repository. Enable **Settings > Pages > Build and deployment > Source: GitHub Actions** there. Its `/.well-known/assetlinks.json` file must contain the fingerprint of the release signing certificate. The installed app requires Android Chrome and a device/browser that supports WebXR immersive VR.
