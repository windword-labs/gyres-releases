# Gyres releases

Production packages are built concurrently from one frozen source commit:

| Platform | Downloads |
| --- | --- |
| macOS ARM64 | Signed and notarized app ZIP |
| Windows amd64 / ARM64 | Unsigned installer EXE and portable ZIP |
| Linux amd64 / ARM64 | Unsigned AppImage (Ubuntu 24.04 build baseline) |
| Linux amd64 / ARM64 packages | Unsigned `.deb` (Ubuntu 24.04+, Debian 13+) and `.rpm` (Fedora 40+), using the system GTK 4 / WebKitGTK 6.0 |
| Linux amd64 / ARM64 servers | Standalone Core `gyres-core-linux-<arch>.tar.gz` for machines without a desktop |

Intel Macs are not supported. Dev packages remain macOS ARM64 only.
The Linux `.deb` / `.rpm` files are Release assets only: no APT/YUM repositories,
no GPG signatures, no in-app updates. Install a newer package to update.

Individual successful builds are available as Actions artifacts immediately.
A production release is published only after every platform passes, with a
combined `SHA256SUMS` and `SHA256SUMS.sig`, a raw Ed25519 signature over the
exact bytes of `SHA256SUMS` (`scripts/sign-sha256sums.sh`). Before anything is
published the signature must verify with one of the public keys in
`packages/appdata/releasesig/keys` of the source at the release SHA, the keys
the updaters embed; a missing secret or a mismatch fails the run. Dev
prereleases are signed the same way. From windword-labs/gyres#2069 on, the
desktop app's macOS updater and the standalone Core refuse a release without a valid
`SHA256SUMS.sig` (no override), so never publish one by hand without it.
Gyres Mac and Android Releases are not signed this way (Sparkle has its own
EdDSA signature; neither is `releases/latest`).
Check a download with OpenSSL 3:

```sh
openssl pkeyutl -verify -rawin -pubin -inkey primary.pem -in SHA256SUMS -sigfile SHA256SUMS.sig
```

The manual full-SHA workflow is for packaging acceptance; it checksums and
signs (so it exercises the secret) but never publishes a release. Stable
publication requires a matching lightweight source tag on main.

Windows and Linux desktop packages currently use manual updates; macOS retains
automatic updates. The standalone Linux Core updates with `core update` (checked
against the signed `SHA256SUMS`) and is restarted by its service manager. Browser CLI packaging is verified, but automatic managed Chrome
provisioning is currently macOS-only. Windows ARM64 bundles the upstream x64
browser CLI and requires Windows 11 emulation.

Secrets:

- `PRIVATE_REPO_PAT`: read the private source repository
- `UPDATER_GITHUB_TOKEN`: Contents: Read on this public repository, embedded in macOS and Windows production builds (the platforms with an in-app updater; not Dev, not Linux)
- `RELEASE_ED25519_PRIVATE_KEY`: Ed25519 PEM private key that signs `SHA256SUMS` (set by the owner; its public half is `keys/primary.pem` in the source)
- `SPARKLE_ED_PRIVATE_KEY`: Gyres Mac Sparkle EdDSA private key (set by the owner)
- macOS signing: `CSC_LINK_BASE64`, `CSC_KEY_PASSWORD`, `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID`
- iOS TestFlight (App Store Connect API key): `IOS_ASC_KEY_ID`, `IOS_ASC_ISSUER_ID`, `IOS_ASC_KEY_P8_BASE64`
- `GYRES_BOT_WEBHOOK_KEY`: Grok Bot webhook sender key (notify-stable-release.yml only; never log or paste it)

## Stable release notifications

`notify-stable-release.yml` wakes a Grok Bot routine for **stable** desktop tags `vX.Y.Z` (including patches) and Gyres Mac tags `mac-vX.Y.Z`. Drafts, prereleases, Dev/alpha/beta/rc tags, Android (`android-v*`), and other tags are ignored. Publishing itself is unchanged.

Desktop and Mac Releases are created with `GITHUB_TOKEN` (`github.token`). GitHub will **not** start another `on: release` workflow from those events, so the stable desktop and Mac publish jobs call this reusable workflow after a successful publish and it GETs the real release from the GitHub API. `on: release` (`published` / `released`) remains only for a human/UI (or PAT) publication or a prerelease→stable promotion. There is no cron, polling, or extra token.

Setup:

- Repository Actions secret (already saved): `GYRES_BOT_WEBHOOK_KEY`
- Webhook URL configured in `scripts/notify_stable_release.py` (fixed; never taken from a release payload): `https://api2.cursor.sh/automations/webhook/838531b3-2323-58c4-8bfd-c4fa0525e42f`

After merge, probe once: Actions → **Notify stable release** → Run workflow. That POSTs `{"action":"probe",...}` only. HTTP 200 means the routine woke, not that it finished. The probe is ignored by the receiver and does not tweet. A later real `v*` / `mac-v*` publish should show a **notify** job on that build workflow.

This only drafts a notification. Posting on X needs a separate per-post confirmation and a separately verified independent X account, never the main account.

Local checks (no live webhook): `python3 scripts/test_notify_stable_release.py`

## Gyres Mac

`build-mac-release.yml` builds the native Mac app (`apps/macos` in the source repo) on
the `xcode-27` runner: stable `mac-vX.Y.Z` Releases (never marked latest, so
`releases/latest` stays the desktop's) and Dev prereleases `mac-dev-<sha>.<run>`.
Each is Developer ID signed, notarized and EdDSA-signed for Sparkle; the publish job
adds it to `mac/appcast.xml` or `mac/appcast-dev.xml` on the `appcast` branch
(`scripts/mac-appcast.py`), which www.gyres.app serves under `/mac/`. A manual run
with a SHA is a build check that never publishes.

## Gyres iOS (TestFlight)

`build-ios-testflight.yml` builds and uploads the native iOS app (`apps/ios/gyres-ios`
in the source repo) to TestFlight on the `xcode-27` runner when triggered manually
(`workflow_dispatch`, optionally with a specific `main` SHA and `dry_run` flag) or via
`repository_dispatch` (`build-ios-testflight`). It signs and uploads directly to App
Store Connect using the `IOS_ASC_*` API key secrets and never publishes to GitHub
Releases or uploads build artifacts.
