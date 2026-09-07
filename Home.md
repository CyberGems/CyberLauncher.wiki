# Welcome to the CyberLauncher Wiki!

**CyberLauncher** (current version: `v1.9.1`) is a full-screen, cyberpunk-themed desktop application launcher for Windows, built with Electron + React + TypeScript. It works as a fast, keyboard-driven alternative to the traditional Start Menu — it runs alongside Windows without modifying system files — featuring fuzzy search, system-wide file indexing, and a distinctive glassmorphic aesthetic with neon accents.

Free and open source (GPLv3). No ads, no tracking.

Here you can learn about the functions and detailed usage of CyberLauncher.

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

> New install? See [Installation & Setup](Installation-&-Setup) for auto-start, data location (`%APPDATA%/CyberLauncher/cyber-launcher-config.json`), and build-from-source steps.

---

## Document Index

### Core Features
- [Launch & Search](Launch-&-Search) — Fuzzy search, file indexing, UWP, Cyber Terminal
- [Organization](Organization) — Categories, favorites, taskbar, history
- [Activation](Activation) — Shortcuts, hot corners, multi-monitor
- [System & Monitoring](System-&-Monitoring) — RAM, CPU, storage, scheduler, history

### Configuration
- [Customization](Customization) — Backgrounds, blur, opacity, UI scale
- [Settings](Settings) — All configurable options
- [Keyboard Shortcuts](Keyboard-Shortcuts) — Complete shortcut reference
- [Installation & Setup](Installation-&-Setup) — Install, build, auto-start

### Reference
- [FAQ](FAQ) — Frequently asked questions
- [Changelog](https://github.com/CyberGems/CyberLauncher/releases) — Release history
