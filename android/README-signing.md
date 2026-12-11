# Android Release Signing — Connect

The release build is signed with an **upload keystore**. This is a one-time setup
per machine. The keystore and its passwords are secret and are git-ignored — never
commit them, and keep a secure backup (losing the upload key means you must contact
Google Play support to reset it).

## 1. Generate the upload keystore

Run from the `android/app` folder so the file lands next to the module:

```bash
cd android/app
keytool -genkey -v \
  -keystore upload-keystore.jks \
  -storetype JKS \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload
```

You'll be prompted to:
- Create a **keystore password** and a **key password** (you can use the same for both).
- Enter your name / org details (these can be anything reasonable; they're not shown to users).

Keep these passwords safe — you'll need them for every release.

## 2. Create key.properties

Copy the template and fill in the passwords you just chose:

```bash
cd android
cp key.properties.example key.properties
# then edit key.properties
```

```
storePassword=<your keystore password>
keyPassword=<your key password>
keyAlias=upload
storeFile=upload-keystore.jks
```

## 3. Build a signed release

```bash
flutter build appbundle --release   # app-release.aab for Play Store upload
# or
flutter build apk --release         # app-release.apk for direct install / testing
```

Gradle automatically picks up `key.properties` and signs with the upload key.
If `key.properties` is absent (e.g. a fresh clone), the release build falls back to
the debug key so the project still compiles — but such a build CANNOT be uploaded to
Play.

## 4. Verify the signature (optional)

```bash
jarsigner -verify -verbose -certs \
  build/app/outputs/bundle/release/app-release.aab
```

## Play App Signing

On first upload, enroll in **Play App Signing**: you upload with this upload key, and
Google manages the final app-signing key. This lets you reset the upload key via support
if it's ever lost, and is required for new apps.
