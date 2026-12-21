**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberLauncher, building from source, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Processor** | Dual-core 1 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~150 MB |
| **Runtime** | None (Electron bundles all dependencies) |
| **Privileges** | Standard user |
---

## Installation Methods

### Installer (Recommended)
1. Download the installer (`CyberLauncher-Setup-{version}.exe`) from [Releases](https://github.com/CyberGems/CyberLauncher/releases/latest) (Windows 64-bit)
2. Run the `.exe` and choose English, Spanish, German, French, Italian or Portuguese (Brazil). The language selector also appears on reinstalls.
3. Choose install directory when prompted (`allowToChangeInstallationDirectory`, elevation allowed)
4. Finish; the app launches automatically (`runAfterFinish`)

### What the Installer Does
- Installs the application + Start Menu shortcuts (NSIS standard)
- Always creates a Desktop shortcut (`createDesktopShortcut: always`)
- Runs the app after setup, it does **not** offer start-with-Windows during install (enable it later in-app)

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberLauncher installer; this is expected until Windows builds enough reputation for the file.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## First run

On the first launch, CyberLauncher opens its initial setup dialog. Choose the interface language, review the five starter categories with their five favorites and five taskbar shortcuts, and optionally enable CyberBot Assistant with the name it should call you. **Skip** or `Esc` closes the dialog early.

The launcher has no dedicated welcome guide button. Reopen the same dialog from the command palette with **Initial setup wizard**; it also opens after a full factory reset that includes apps and data.

After setup, press `Alt+Shift+L` to summon the launcher. In Settings you can enable **LAUNCH AUTO WITH WINDOWS** (with **START MINIMIZED** for tray-only start) and use **Restore shortcuts** under **BACKUP & DATA** to seed Windows utilities.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | 22.12 or newer (CI builds with Node 22) |
| **Git** | Any recent version |
| **Windows** | Required for packaging (NSIS + `open-taskbar-settings.exe`) |

### Setup

```powershell
# Clone the repository
git clone https://github.com/CyberGems/CyberLauncher.git
cd CyberLauncher

# Install dependencies
npm install

# Run in development mode
npm run dev
```

### Build for Production

```powershell
# Build web + package Electron installer (output: release/)
npm run build:electron
```

Releases are cut by pushing a `v*` tag: CI (`Release Installer` workflow) builds on `windows-latest`, uploads `release/*.exe` + `latest.yml`, and publishes GitHub Releases **as drafts first** so notes (template + SHA256 checksum) can be reviewed before going public.

### Checks & Icons

```powershell
npm run lint      # tsc --noEmit, must pass before PRs
npm run icons     # regenerate public/ icons (needs gitignored artifacts/ masters: 1024px PNG + multi-size ICO)
```

---

## Auto-Start

- `Settings → SYSTEM → LAUNCH AUTO WITH WINDOWS` (+ `START MINIMIZED` = open to tray without showing the window)
- Alternative: Windows Settings → Apps → Startup → toggle CyberLauncher

---

## Auto-Update Flow

The launcher checks for updates in the background and keeps the release notes, download progress, and installation controls in one panel. Open a pending update from the top bar or with **Ctrl+U**. Manage automatic notices under **Settings → System → Update notifications**.

1. Review the notes in your app language when a translated section exists; otherwise the English source is shown. Historical releases retain English/Spanish sections. You can also open the full release on GitHub.
2. Choose **Update now** to download the installer. You can cancel or let it finish in the background. In portable mode, **Download portable release** opens the download instead.
3. Choose **Restart to update** when you are ready to install. **Later** hides the panel, while **Skip version** ignores that release until a newer one arrives.

### Manual Update

- Choose **Check for updates** in About or from the tray. You can also download `CyberLauncher-Setup-{version}.exe` from [Releases](https://github.com/CyberGems/CyberLauncher/releases/latest) and install it over the existing copy to keep your configuration.

---

## Data Location (Electron `userData`)

| Data | Location |
|---|---|
| **Config** | `%APPDATA%/CyberLauncher/cyber-launcher-config.json` |
| **Indexer settings** | `%APPDATA%/CyberLauncher/indexer_settings.json` |
| **Window state** | `%APPDATA%/CyberLauncher/window-state.json` |
| **Icon cache** | `%APPDATA%/CyberLauncher/icon-cache/` |

`Settings → BACKUP & DATA → STORAGE & DIAGNOSTICS → Open Data Folder` reveals it in Explorer; `About → Copy diagnostics` copies environment info for bug reports. Close the app before editing JSON by hand.

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberLauncher → **Uninstall** (NSIS uninstaller uses the app ICO)

### What Gets Removed
- Program files
- Start Menu + Desktop shortcuts
- Auto-start entry

### What Is Kept
- `%APPDATA%/CyberLauncher` (config, indexer settings, icon cache)

> To remove all data, manually delete `%APPDATA%/CyberLauncher` after uninstalling.
