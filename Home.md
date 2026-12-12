**English** · [Español](Home-es)

<p align="center">
  <img src="https://raw.githubusercontent.com/CyberGems/CyberLauncher/main/public/icon.png" width="120" alt="CyberLauncher logo" />
</p>

<h1 align="center">Welcome to the CyberLauncher Wiki!</h1>

**CyberLauncher** is a Windows application launcher with hot corners, scheduler, system monitor, glassmorphic UI, and integrated terminal, built with Electron + React + TypeScript. It runs alongside Windows without modifying system files, featuring instant fuzzy search, system-wide file indexing, and UWP app support.

Free and open source (GPL-3.0-only). No ads, no tracking.

Here you can learn about the functions and detailed usage of CyberLauncher.

> New here? Start with [How do you use CyberLauncher?](How-Do-You-Use) for simple everyday examples.

![CyberLauncher full-screen workspace showing categories, favorites bar, shortcut grid, most used and recent panels, system telemetry, and CyberBot](images/main-en.png)

*Full-screen workspace with color-coded categories, quick-access dock, usage rankings, system gauges, and CyberBot.*

---

## Key Features at a Glance

| Feature | Description |
|---|---|
| **Launch & Search** | Fuzzy search, system-wide file indexing, UWP / MSIX support (AUMID), Cyber Terminal (`Ctrl+J`), Command Palette (`Ctrl+K`) |
| **Organization** | Color-coded categories, `All Items` view, collapsible sidebar rail (`Alt+B`), collapsible favorites bar, taskbar pins, Most Used / Most Recent history, drag-to-reorder |
| **Activation** | Customizable global shortcut (`Alt+Shift+L` by default), hot corners, multi-monitor (`Follow cursor`), optional auto-hide on blur |
| **System & Monitoring** | Real-time RAM and disk top-bar monitors with a System HUD, storage-drives HUD, system power hub with a confirmation and optional delay, execution history |
| **Companion** | CyberBot's animated messages, launch feedback, system notices, tips, quiet hours, and backup banners |
| **Scheduler** | Schedule app launches or console commands with chronometer and standalone desktop alerts |
| **Customization** | Background images, gradients, solid colors, backdrop blur, opacity, card scale, six interface languages |

### Privacy policy

The full per-app statement, including the list of automatic connections and how to disable them, is in [PRIVACY.md](https://github.com/CyberGems/CyberLauncher/blob/main/PRIVACY.md). The suite-wide statement is at [cybergems.org/privacy](https://cybergems.org/privacy).

---

## Getting Started

1. Download the latest installer (Windows 64-bit) from [Releases](https://github.com/CyberGems/CyberLauncher/releases/latest)
2. Run the installer (NSIS, creates a desktop shortcut)
3. Press `Alt+Shift+L` (default) to open the launcher
4. Start typing to search and launch applications

> New install? See [Installation & Setup](Installation-and-Setup) for auto-start, data location (`%APPDATA%/CyberLauncher/cyber-launcher-config.json`, or the `data` folder next to the executable in portable builds), and build-from-source steps.

---

## Document Index

### Start Here
- [How Do You Use CyberLauncher?](How-Do-You-Use) — Simple everyday examples for new users

### Core Features
- [Launch & Search](Launch-and-Search): Fuzzy search, file indexing, UWP, Cyber Terminal
- [Organization](Organization): Categories, favorites, taskbar, history
- [Activation](Activation): Shortcuts, hot corners, multi-monitor
- [System & Monitoring](System-and-Monitoring): RAM, CPU, storage, scheduler, history
- [Companion](Companion): CyberBot settings, quiet hours, behavior, and notifications

### Configuration
- [Customization](Customization) — Backgrounds, blur, opacity, card scale
- [Settings](Settings) — All configurable options
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Complete shortcut reference
- [Installation & Setup](Installation-and-Setup) — Install, build, auto-start

### Reference
- [FAQ](FAQ) — Frequently asked questions
- [Changelog](https://github.com/CyberGems/CyberLauncher/releases) — Release history

---

## Share

If CyberLauncher is useful to you, help other people discover it:

<p align="center">
  <a href="https://www.reddit.com/submit?url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberlauncher%2F&title=CyberLauncher%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows"><img src="https://img.shields.io/badge/Share_on_Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Share on Reddit" /></a>
  &nbsp;<a href="https://twitter.com/intent/tweet?text=CyberLauncher%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows&url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberlauncher%2F"><img src="https://img.shields.io/badge/Share_on_X-1DA1F2?style=for-the-badge&logo=x&logoColor=white" alt="Share on X" /></a>
  &nbsp;<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberlauncher%2F"><img src="https://img.shields.io/badge/Share_on_Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Share on Facebook" /></a>
  &nbsp;<a href="mailto:?subject=CyberLauncher%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows&body=CyberLauncher%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows%20https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberlauncher%2F"><img src="https://img.shields.io/badge/Share_by_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Share by Email" /></a>
  &nbsp;<a href="https://t.me/share/url?url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberlauncher%2F&text=CyberLauncher%20%E2%80%94%20free%20%26%20open-source%20desktop%20tool%20for%20Windows"><img src="https://img.shields.io/badge/Share_on_Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Share on Telegram" /></a>
  &nbsp;<a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fcybergems.org%2Fapps%2Fcyberlauncher%2F"><img src="https://img.shields.io/badge/Share_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Share on LinkedIn" /></a>
</p>

---

> **Capture maintenance:** the screenshots in this wiki are generated from the real app with `npm run shots` in the CyberLauncher repository. Whenever the interface changes visibly, regenerate them (EN/ES pairs from the same session) and update `images/` here together with `docs/screenshots/` in the app repository, in the same task, so the wiki never shows an outdated interface.
