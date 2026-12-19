# Public Windows beta release gate

**Status: v1.0.9-beta.4 published as an owner-approved manual-download public pre-release on 19 December 2026 at 16:47 UTC.** This document remains a release checklist. The owner approved the exact signed manifest and manual-download beta, with disclosed outstanding native acceptance tests. This does not approve automatic installation or certify outstanding physical tests.

## Publication contract

Use the exact tag `vVERSION` and matching file names, with the exact approved release version:

- `Ring-Windows-Notifier-Setup-VERSION-x64.exe` — a **real Windows-built NSIS Setup EXE**, not copied Program Files contents and not a source ZIP.
- `RELEASE-MANIFEST-vVERSION.json` — exact version, application identity, installer size, SHA-256 and signing policy.
- `RELEASE-MANIFEST-vVERSION.json.sig` — detached Ed25519 signature over those exact manifest bytes, made using the owner-controlled **private key kept off GitHub**.

The owner public verification key must be independently approved and compiled into the released app before it can authenticate updates. GitHub release metadata, checksums alone, a same-host signature attachment, or synthetic test keys do not establish trust. The Ed25519 manifest signature is **not** Windows Authenticode signing; unsigned installers may trigger Windows SmartScreen.

Additional assets are not approved automatically. The first public beta is an **installer-only** release profile until the exact release builder and verifier approve another profile. Do not upload internal diagnostic archives, logs, credentials, private keys, or unreviewed source snapshots.

## Manual-download beta and automatic-update acceptance

The manual-download beta is explicitly distinct from an automatic-update release. Two sequential in-app update trials are required before automatic public installation is enabled, not before a manual-download pre-release. For the manual beta, outstanding native checks must either pass or be specifically accepted as known limitations by the owner before publication, with accurate release notes. This does not waive security, provenance, exact asset identity, privacy or signing checks. The full native and update acceptance contract remains required for automatic installation and stable release.

## Required independent evidence before publishing (or explicitly deferred native checks for manual beta)

- [ ] Exact source commit/tag, clean working tree and build provenance recorded; no secrets, credentials or private camera data in the release.
- [ ] The Windows x64 NSIS installer is built from that exact candidate, then identified by full SHA-256 and file length.
- [ ] Fixed all-users installation in `C:\Program Files\Ring Windows Notifier` works on a clean Windows machine; program settings remain under AppData as intended.
- [ ] Genuine Installed Apps registration, Start menu entries and **real NSIS uninstall** work. A copied portable/backup-restored app plus a manually created registry entry does **not** satisfy this check.
- [ ] Migration from any older or backup-restored installation is supervised, prevents duplicate uninstall registrations, preserves user settings and supports rollback.
- [ ] A previously cancelled or ambiguous installer handoff is independently reconciled; no deleting an update receipt merely to make a gate pass.
- [x] For v1.0.9-beta.4, the three assets were independently checked against the approved Ed25519 key and exact installer hash and lengths; all three GitHub draft and published SHA-256 digests match.
- [ ] The Windows security/publisher review, file-integrity checks, and installed-app readiness checks pass with the actual binary.
- [ ] End-to-end Windows test demonstrates motion and doorbell events, Live View, camera audio, push-to-talk where supported, tray interactions and monitor selection after install.
- [ ] **Automatic-update enablement only:** First user-approved in-app GitHub update verifies consent, exact download hash, idle/backup handoff, restart, settings preservation and recovery. Repeat with a **second sequential version**. Deferred for the approved manual-download beta; automatic installation remains disabled.
- [x] Release notes identify beta limitations, Windows x64, checksum, unsigned Authenticode status and manual distribution.
- [x] Owner explicitly approved publication of the exact signed binary/manifest pair as a manual public beta on 19 December 2026. No automated push, scheduled job or draft PR implies approval.

## v1.0.9-beta.4 published asset identity

- Setup: `fb92036a7ad042ae128bcd40c5c5a06db70c8abeecec44db7b5962b03a923675` (117162294 bytes)
- Manifest: `119eb18250ab7667915f47315d3816eb4110a8212147a52af827b771677d8956` (734 bytes)
- Signature: `59d7367192d8a7f263e1e52fd405fed0d42468a3bbb086299a5dd5ba4c56f16e` (237 bytes)

The [published pre-release](https://github.com/DanologyUK/Ring-Windows-Notifier/releases/tag/v1.0.9-beta.4) was verified as non-draft, pre-release, with all three server-reported SHA-256 digests matching the exact local assets. The detached signature verifies against the previously independently approved pinned Ed25519 owner public key. The EXE is Authenticode unsigned. The owner installed and exercised the exact candidate; motion/doorbell callbacks and Live View evidence were observed, but the remaining independent native tests are explicitly deferred for this manual beta and disclosed in the release notes. No automatic public installation or stable publication is authorised.

## v1.0.8-beta.5 published asset identity (historical)

- Setup: `8f69f17c4e6d4b7ff621b06b88edc57adaced8cbc59249a47075191fe8d1aa56` (116176603 bytes)
- Manifest: `db9bb7e3716b27a6494988017e3782ba3e019f12d3d7cf860a4d37a7ef11061b` (722 bytes)
- Signature: `8175a03581ff1b4a88fde4bb536d018ac97394bef6d3f9b23f2850dc1a71f5fe` (220 bytes)

The installer is Authenticode unsigned. Independent clean installation, genuine uninstall, rollback, earlier ambiguous update receipt reconciliation and detailed native alert/audio/monitor evidence remain outstanding. The owner reported a successful upgrade, saved settings and physical motion-to-doorbell test. The owner accepted the outstanding native limitations for manual beta publication. GitHub release 480754817 is published, not a draft, and marked pre-release. Published asset names, sizes and GitHub-reported SHA-256 digests match the independently verified local bundle. No automatic updater activation is authorised.

## How to stage a release

1. Keep the Windows installer and manifest **private** until the applicable checks pass and any manual-beta native-test deferrals are explicitly accepted. Draft GitHub Releases are not a substitute for verification.
2. Record the exact planned tag and three asset names and compare them against the source-bound contract.
3. Review, approve and publish to the [official Releases page](https://github.com/DanologyUK/Ring-Windows-Notifier/releases) only after the owner signs off.
4. Independently inspect the published asset bytes and GitHub URLs before marking the public updater operational.

**Current limitations:** v1.0.9-beta.4 is published for manual download only. Public automatic installation has not been approved. Native evidence includes genuine installation and recovery, actual motion and doorbell notification delivery, healthy Live View continuity when a doorbell press follows motion, and correct microphone release when the alert changes. Owner-reported successful upgrade and physical testing are recorded separately from independent diagnostics. A successful simulated test or private build alone is not physical acceptance. The public install path remains disabled until the relevant gates pass.

Ring Windows Notifier is unofficial, unaffiliated with Ring/Amazon, and not suitable as a guaranteed security alarm.
