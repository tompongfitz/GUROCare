# GUROCare for Android

A Trusted Web Activity: the app opens https://tompongfitz.github.io/GUROCare/ full screen in the
phone's browser engine. Updates to the site reach the app without a new APK. It needs Android 7 or newer, a connection,
and Chrome or another browser that supports Trusted Web Activities.

## Build in Android Studio
1. **File > Open** and choose this `android` folder. Let Gradle sync, and install any SDK it asks for.
2. **Test APK:** Build > Build APK(s) (the menu may read "Generate App Bundles or APKs").
   Output: `app/build/outputs/apk/debug/app-debug.apk`.
3. **APK to share:** Build > Generate Signed App Bundle or APK > APK > Create new keystore > release.
   Keep the keystore file and passwords safe and out of Git. Updates must use the same key.

## Hide the address bar
Android shows an address bar until the website confirms it belongs to the app.

1. Get the SHA-256 fingerprint of the key that signed the APK:
   `keytool -list -v -keystore <your-keystore.jks> -alias <your-alias>`
2. Create a public repository named `tompongfitz.github.io` with GitHub Pages enabled.
3. Add an empty file named `.nojekyll` at its root (otherwise `.well-known` is not published).
4. Add `.well-known/assetlinks.json`, with your fingerprint:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "io.github.tompongfitz.gurocare",
    "sha256_cert_fingerprints": ["PASTE_SHA256_HERE"]
  }
}]
```

It must be served at https://tompongfitz.github.io/.well-known/assetlinks.json. Reinstall the app
after publishing it. The debug and release keys differ; list both fingerprints to cover both.
