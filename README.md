# Ring Windows Notifier

**Windows desktop companion for Ring doorbells and cameras.**

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20Development-FFDD00?logo=buymeacoffee&logoColor=000000&style=for-the-badge)](https://buymeacoffee.com/danologyuk)

## Download the public beta

**[v1.0.9-beta.4 — Windows x64 public pre-release](https://github.com/DanologyUK/Ring-Windows-Notifier/releases/tag/v1.0.9-beta.4)** · Published 19 December 2026.

[Download the Windows Setup EXE](https://github.com/DanologyUK/Ring-Windows-Notifier/releases/download/v1.0.9-beta.4/Ring-Windows-Notifier-Setup-1.0.9-beta.4-x64.exe) (117.16 MB). Read the release notes and [installation guide](INSTALLATION.md) before installing. The release manifest is Ed25519-authenticated; the EXE is not Authenticode signed and Windows may warn about it. Do not bypass security warnings. This is beta software distributed by manual download, not a stable release or an approved automatic update.

## What the application is intended to do

- Show motion and doorbell notifications on a selected Windows monitor and corner.
- Provide Ring camera Live View, camera audio, and press-to-talk when supported by the camera.
- Support multi-monitor setups and a Stream Deck-triggered manual Live View.
- Offer an Update Manager designed to verify new versions and preserve user settings.

Feature support and delivery reliability must still be verified against the released Windows build and actual Ring hardware. Ring account and device capabilities vary; optional cloud history, snapshot and smart-alert functions may depend on a subscription. Subscription-free compatibility has not yet been established. This is an independent, unofficial project and is **not affiliated with, endorsed by, or supported by Ring or Amazon**.

## Releases and updates

The [Releases page](https://github.com/DanologyUK/Ring-Windows-Notifier/releases) contains the published public beta, its versioned installer, manifest, signature and release notes. Public automatic installation remains disabled. Download the explicitly identified beta rather than relying on GitHub's Latest label.

- A Windows installer or update **must not** be trusted solely because it is hosted on GitHub. Check the exact release's integrity, signing status, installation guidance and known limitations.
- Updates must require explicit consent and protect existing Ring sign-in state, camera preferences, monitor layout, and settings.
- Public release downloads will not require end users to log in to a GitHub account.
- Development source and test material remain private until separately reviewed for publication.

See the [installation and checksum guide](INSTALLATION.md) and [public release history](CHANGELOG.md) for publication and verification requirements.

## Release-readiness requirements

The owner approved this exact manual-download beta with documented limitations. Recorded automated regression, packaged-runtime, production dependency audit, malware scan and owner manifest verification passed. The owner installed and exercised this exact candidate; native motion and doorbell callbacks and Live View evidence were observed. Audible alert, click behaviour and event-exact push/phone correlation remain incompletely verified. Independent clean installation, uninstall, rollback, broader hardware and subscription-free compatibility and detailed native acceptance remain outstanding. Automatic installation and stable release remain subject to their separate full acceptance criteria. See the [release gate](PUBLIC-BETA-RELEASE-GATE.md).

**Do not rely on Ring Windows Notifier as a guaranteed security alarm or emergency-monitoring service.** Device notifications and live video depend on third-party services, internet connectivity, authentication, and hardware.

## Support development

If Ring Windows Notifier is useful to you and you would like to support ongoing development, testing and improvements, you can [buy DanologyUK a coffee](https://buymeacoffee.com/danologyuk). Contributions are entirely voluntary and do not unlock features or affect access to the application. Thank you for your support!

## Support and security

Do not post Ring credentials, authentication tokens, raw diagnostics, camera footage, personal addresses, or private logs to public issues. Report non-sensitive bugs via [Issues](https://github.com/DanologyUK/Ring-Windows-Notifier/issues). Do not publish sensitive security details.

Copyright and branding belong to their respective owners; this project makes no claim of ownership of the Ring or Amazon trademarks.
