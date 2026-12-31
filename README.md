# LightningBoard

A modded Gboard built to become the only keyboard you’ll ever need on your phone — the last keyboard you’ll want to keep.

[![Release](https://img.shields.io/github/v/release/Rayet63/Lightning-board?display_name=tag&style=flat-square)](https://github.com/Rayet63/Lightning-board/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://developer.android.com)
[![Status](https://img.shields.io/badge/status-active_development-blue?style=flat-square)](https://github.com/Rayet63/Lightning-board/releases)

## What is LightningBoard?

**LightningBoard** is a modified build of **Google Gboard** (a Gboard mod) — not a keyboard built from scratch.

It starts from Gboard’s solid base (typing engine, language support, familiar layout) and reshapes it into a more personal keyboard experience with UI/behavior tweaks, cleaner settings, and performance-focused polish. The goal is simple: make a keyboard so good you don’t want to switch away from it.

> Independent mod project. Not affiliated with Google or Gboard.

---

## Why LightningBoard

Most keyboards force a tradeoff: powerful but messy, or simple but limited. LightningBoard aims to keep Gboard’s strength while making the day-to-day experience feel faster, cleaner, and more intentional.

- **One keyboard to keep:** built to become your default and stay your default.
- **Gboard foundation:** keeps the familiar Gboard feel instead of reinventing typing from zero.
- **Cleaner control:** settings and tweaks presented in a more organized, grouped style.
- **Practical polish:** small UX and behavior changes that add up in daily use.

---

## Features / Focus Areas

### Gboard-based mod
- Built on top of Gboard (modified Gboard build), not an original IME codebase.
- Preserves the core Gboard typing foundation while changing selected behavior/UI.

### UI & Settings
- **Grouped settings panels:** cleaner, organized settings layout for easier navigation.
- **Refined settings organization:** less clutter, more intentional structure.
- **Visual polish:** ongoing UI tweaks for a more consistent look and feel.

### Typing Experience
- **Performance-focused feel:** responsive, lightweight everyday typing.
- **Haptics/feedback tuning:** adjustments for better typing feedback (release-dependent).
- **Behavior refinements:** practical keyboard tweaks and quality-of-life improvements.

### Release & Maintenance
- **Versioned APK releases:** downloadable builds published on GitHub Releases.
- **Strict version bump policy:** every build gets a new `versionName` and `versionCode` to avoid overwrite/confusion and keep rollback possible.
- **Iterative development:** active releases with stability and UX improvements over time.

> Feature availability may vary by release. See release notes/assets for the exact build.

---

## Download & Install

### Download
- **Latest release:** [v2.5.4](https://github.com/Rayet63/Lightning-board/releases/tag/v2.5.4)
- **All releases:** https://github.com/Rayet63/Lightning-board/releases

### Install (APK)
1. Download the APK from the Releases page.
2. Open it on your Android device.
3. Allow “Install unknown apps” for your browser/file manager if Android asks.
4. Install/update LightningBoard.
5. Enable LightningBoard in Android keyboard/input settings and select it as your keyboard.

### Ready-made config backup (snippets, scripts & automations)
This repo includes [`lightningboard-backup.json`](lightningboard-backup.json) — a backup with preconfigured snippets, scripts, and automations so you can set things up quickly.

1. Download/import the backup JSON from LightningBoard/Gboard patches backup settings.
2. **Important:** add your **AI API key** in the **Automations → API key** section to use all automations properly.

### Update notes
- Because each build is version-bumped, newer builds can be installed as proper updates (when signatures match).
- If you get a signature/install conflict, uninstall the old build first (this may reset keyboard settings).

---

## Project Status

LightningBoard is in **active development**.

This GitHub repository currently serves as:
- the official release/download location,
- project documentation,
- issue/feedback tracking.

The local build workspace may contain decompile/patch artifacts used during development; public repo structure may be cleaned and expanded over time.

---

## Versioning

LightningBoard follows a strict build/version rule:

- Every new build gets a **version bump**.
- Both `versionName` and `versionCode` are incremented for each build.
- Purpose: prevent bad builds from overwriting known-good installs and keep recovery/rollback straightforward.

---

## Privacy & Safety

- LightningBoard is intended as an on-device keyboard mod.
- No telemetry claims are made here beyond what the base app/build contains.
- If you install APKs from releases, always verify you trust the source.

A detailed privacy note can be added as the project documentation matures.

---

## Feedback / Issues

Found a bug or have an idea?

- Open an issue: https://github.com/Rayet63/Lightning-board/issues
- Include: app version, Android version, device model, steps to reproduce, and screenshots/recording if possible.

See also: [CONTRIBUTING.md](CONTRIBUTING.md)

---

## License

License is currently **TBD** (to be confirmed by the repository owner).  
See [LICENSE](LICENSE).

---

## Disclaimer

LightningBoard is an independent project and is **not affiliated with, endorsed by, or sponsored by Google**.  
Gboard and Google are trademarks of their respective owners.
