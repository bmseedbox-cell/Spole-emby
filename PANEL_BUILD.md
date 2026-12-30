# Spole access-code build

This folder is Spole **1.1.0** changed for the Spole Control panel in `spole-panel.zip`.
It is a native Android app built from the upstream `oyvhov/spole-android` source at tag
`v1.1.0`, not a new player and not a WebView wrapper.

## What changed

- First run is one screen: **Enter Access Code from your provider**.
- The app normalizes the code to `SPOLE-XXXX-XXXX` and posts it with a stable
  per-install `deviceId` to `{PANEL_URL}/api/gate/redeem`.
- Panel error messages are shown as written, including invalid, revoked, expired,
  server removed, not ready, and too many screens.
- On success, the returned `provider`, `serverUrl`, `username`, and `password`
  go through Spole's existing Emby or Jellyfin sign-in, account verification,
  encrypted token storage, libraries, and playback. The panel is not in the
  playback path.
- A media-server address returned by the panel may be HTTP or HTTPS, matching
  Spole Control's own rules. Only the host the panel just returned is approved
  for HTTP; the panel address itself must be HTTPS.
- The panel session token is not stored. The access code is not stored as a
  media-server credential.
- The stock server-address, username, password, Quick Connect, and setup-link
  first-run prompts are bypassed.
- The stock GitHub updater is disabled so an upstream Spole release cannot
  replace the panel sign-in screen.
- The application id is `app.reelstack.panel`, separate from stock Spole
  (`app.reelstack`). It can be installed beside stock Spole and does not need
  the upstream author's signing key.

## Build in GitHub Actions

The included workflow is `.github/workflows/panel-apk.yml`.
The upstream workflow, whose first-run assertions were written for stock Spole, is kept
inactive under `.github/upstream/`; the panel workflow runs the JVM unit tests and
builds the APK instead.

1. Put this folder in a GitHub repository (private is fine).
2. Pushing to `main` or `master` builds the test APK automatically. You can
   also open **Actions → Build Spole access APK → Run workflow**.
3. The panel base address is prefilled with
   `https://gmapps.info/panels/spole/gmedia`. A path is allowed; do not include
   `/api/gate/redeem`, a query string, or a trailing slash.
4. For a manual run, choose `debug` for an installable test APK.
5. Download **Spole-panel-test-apk** from the finished run. The APK inside is
   `app-debug.apk`.

The test APK is signed by the runner's temporary debug key. It is fine for
testing on a phone, but a later build will not install over it. Use the signed
release path in the next section before handing APKs to customers.

## One-time signing setup for customer APKs

Create one release key and keep it somewhere safe. Losing it means customers
must uninstall before installing a newer build.

```bash
keytool -genkeypair -v \
  -keystore panel-release.jks \
  -alias spole-panel \
  -keyalg RSA -keysize 4096 -validity 10000 \
  -storepass 'CHOOSE-A-LONG-PASSWORD' \
  -keypass 'CHOOSE-A-LONG-PASSWORD' \
  -dname 'CN=Spole Access, O=Your Name, C=US'
```

Add these four GitHub repository secrets under **Settings → Secrets and
variables → Actions**:

| Secret | Value |
| --- | --- |
| `PANEL_KEYSTORE_BASE64` | base64 output of `panel-release.jks` |
| `PANEL_STORE_PASSWORD` | the keystore password you chose |
| `PANEL_KEY_ALIAS` | `spole-panel` |
| `PANEL_KEY_PASSWORD` | the key password you chose |

On macOS or Linux, make the base64 value with:

```bash
base64 < panel-release.jks | tr -d '\n'
```

Run the workflow with `build_kind = release`. Download
**Spole-panel-release-apk** and give customers `app-release.apk`. Keep
`panel-release.jks` and its passwords outside the repository.

Do not reuse the original Spole signing key for this build. It is not included
in the supplied archive, and this app has its own application id.

## Build locally

Requirements: JDK 21, Android SDK with API 36, and a network connection for
Gradle dependencies.

```bash
export SPOLE_PANEL_URL="https://gmapps.info/panels/spole/gmedia"
./gradlew --no-daemon testDebugUnitTest assembleDebug
```

The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`.

For a release build, create an untracked `signing.properties` in this folder:

```properties
storeFile=/absolute/path/to/panel-release.jks
storePassword=...
keyAlias=spole-panel
keyPassword=...
```

Then run:

```bash
./gradlew --no-daemon assembleRelease -Pspole.panelUrl="$SPOLE_PANEL_URL"
```

The release APK is at `app/build/outputs/apk/release/app-release.apk`.

The panel URL must be the public HTTPS base address, including any path. It is
compiled into `BuildConfig.PANEL_URL`. This project defaults to the provider's
address above; `-Pspole.panelUrl=...` or `SPOLE_PANEL_URL` overrides it for a
different deployment.

## Test the live path

1. In Spole Control, add the Emby or Jellyfin server and generate a code for a
   real account.
2. Install the APK on a phone that can reach both the panel and the media
   server.
3. Enter the code and confirm the library loads and a title starts playing.
4. Revoke the code in the panel and try from a fresh install or after signing
   out. The app should show the panel's own error and stay on the code screen.
5. Confirm the same install can reuse its allotted screen slot: sign out of
   Spole locally and redeem the same code again. `DeviceIdentity` keeps the
   same random installation id, so it should not consume a second slot.

The panel accepts 8–80 characters from `A-Za-z0-9._:-` for `deviceId`.
This build reuses Spole's existing `DeviceIdentity`, a random UUID stored in
app-private preferences. A reinstall creates a new installation id.

## Licensing and distribution

The upstream repository at `oyvhov/spole-android` did not include a `LICENSE`
file when this build was prepared (the GitHub repository API also reported no
license). Public source availability alone is not permission to redistribute a
modified APK. Get the upstream author's written permission or a suitable
license before handing this app to customers or publishing it.
