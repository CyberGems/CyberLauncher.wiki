<p align="center">
  <img src="https://raw.githubusercontent.com/CyberGems/CyberLauncher/main/public/icon.png" width="120" alt="CyberLauncher logo" />
</p>

<h1 align="center">Welcome to the CyberLauncher Wiki!</h1>

**CyberLauncher** (current version: `v1.9.1`) is a Windows application launcher with hot corners, scheduler, system monitor, glassmorphic UI, and integrated terminal, built with Electron + React + TypeScript. It runs alongside Windows without modifying system files, featuring instant fuzzy search, system-wide file indexing, and UWP app support.

Free and open source (GPLv3). No ads, no tracking.

Here you can learn about the functions and detailed usage of CyberLauncher.

> New here? Start with [How do you use CyberLauncher?](How-Do-You-Use) for simple everyday examples.

---

## Key Features at a Glance

| Feature | Description |
|---|---|
| **Launch & Search** | Fuzzy search, system-wide file indexing, UWP / MSIX support (AUMID), Cyber Terminal (`>`) |
| **Organization** | Color-coded categories, favorites, taskbar pins, Most Used / Most Recent history, drag-to-reorder |
| **Activation** | Customizable global shortcut (`Alt+Shift+L` by default), hot corners, multi-monitor (`Follow cursor`), auto-hide on blur |
| **System & Monitoring** | Real-time RAM / CPU / disk HUD, storage-drives HUD, execution history |
| **Scheduler** | Schedule app launches or console commands with a countdown timer (via clock HUD) |
| **Customization** | Background images, gradients, solid colors, backdrop blur, opacity, UI scale, bilingual EN / ES |

---

## What's New in v1.9.0 / v1.9.1

- **Tray parity:** `Most recent` submenu in the tray mirrors the main-panel list.
- **Update notice:** release-notes peek with direct GitHub release link; manual download / install flow.
- **Cyber Terminal:** persistent working directory, dual shell engine, command history (`dir`, `sys`, `help`).
- **WS Scanner:** UWP / MSIX import with clean icons (no shortcut badges) and full-height results log.
- **Icon maintenance:** per-app and mass refresh with on-disk orphan cleanup + silent auto-check on startup.
- **Backup & Data:** new settings tab to export / import the full JSON config (apps, categories, shortcuts, indexer, scheduler tasks).
- **Footer & panels:** right-panel collapse, collapsible sidebar stats, footer context menus (hide uptime / launches / date-time), 24h launch tracker.
- **Tray & HiDPI:** native multi-size ICO tray rendering, brand icon + Help submenu, direct Windows taskbar-icon settings helper.

See [Changelog](https://github.com/CyberGems/CyberLauncher/releases) for full history.

---

## Getting Started

1. Download `CyberLauncher-Setup-1.9.1.exe` (Windows 64-bit) from [Releases](https://github.com/CyberGems/CyberLauncher/releases/latest)
2. Run the installer (NSIS, creates a desktop shortcut)
3. Press `Alt+Shift+L` (default) to open the launcher
4. Start typing to search and launch applications

> New install? See [Installation & Setup](Installation-and-Setup) for auto-start, data location (`%APPDATA%/CyberLauncher/cyber-launcher-config.json`), and build-from-source steps.

---

## Document Index

### Start Here
- [How Do You Use CyberLauncher?](How-Do-You-Use) — Simple everyday examples for new users

### Core Features
- [Launch & Search](Launch-and-Search): Fuzzy search, file indexing, UWP, Cyber Terminal
- [Organization](Organization): Categories, favorites, taskbar, history
- [Activation](Activation): Shortcuts, hot corners, multi-monitor
- [System & Monitoring](System-and-Monitoring): RAM, CPU, storage, scheduler, history

### Configuration
- [Customization](Customization) — Backgrounds, blur, opacity, UI scale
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
