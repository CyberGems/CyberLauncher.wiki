**English** · [Español](Launch-and-Search-es)

# Launch & Search

CyberLauncher provides instant application launching with fuzzy search, system-wide file indexing, and two search scopes (Cyber / System).

![CyberLauncher embedded Cyber Terminal running PowerShell commands and tests inside the launcher workspace](images/terminal-en.png)

*Integrated Cyber Terminal (`Ctrl+J`) with persistent PowerShell/CMD sessions inside the launcher.*

The search box placeholder reflects the active scope; `Tab` toggles between them:

| Scope | Placeholder | Scope toggle |
|---|---|---|
| Launcher (Cyber) | `Search in CyberLauncher...` | `Tab` switches to System search |
| System | `Search system-wide...` | `Tab` returns to Launcher search |

Navigation: `↑↓ navigate  ·  ←→ menu  ·  Ctrl+←/→ filter  ·  Enter open  ·  Esc closes menu`.

---

## Fuzzy Search

### How It Works
As you type in the search box:
- Results filter instantly with fuzzy matching
- No exact spelling required
- Matches app names, descriptions, and file paths
- Results ranked by relevance and usage frequency

### Search Features
| Feature | Description |
|---|---|
| **Instant filtering** | Results update with each keystroke |
| **Fuzzy matching** | "chr" matches "Chrome", "Chroma", etc. |
| **Usage ranking** | Frequently used apps appear higher (see Most Used / Most Recent) |
| **Multi-field search** | Searches name, description, path |

---

## Application Launch

### Launching Apps
- **Click** — Click any result to launch
- **Enter** — Press Enter to launch the highlighted result
- **Arrow keys** — `↑↓` navigate results, `←→` open the result menu, Enter to launch
- **Esc** — Close open menu / clear search

### Supported App Types
| Type | Description |
|---|---|
| **Executable (.exe)** | Standard Windows applications |
| **Shortcuts (.lnk)** | Windows shortcuts and Start Menu items |
| **UWP / MSIX Apps** | Windows Store apps, launched via AUMID (see below) |
| **URLs** | Web links open in default browser |
| **Files** | Documents open with default program |
| **Scripts** | `.bat`, `.cmd`, `.ps1`, `.msi` can be launched from results |

### Run as Administrator
Launch apps with elevated privileges (executables only):
- Hover an executable result in system search (`.exe`, `.bat`, `.cmd`, `.ps1`, `.msi`, `.lnk`) and click the **shield** button that appears
- Or configure per-app admin mode with the amber switch in the Add / Edit drawer
- UAC prompt appears for confirmation

---

## System-Wide File Search

Press `Tab` in the search box to enter System mode (`Search system-wide...`). Press `Tab` again to return to the Launcher.

### Indexer
CyberLauncher includes a hybrid file indexing engine:
- Crawls Start Menu, Desktop, Downloads, home directory
- Configurable scan depth (deeper = more temp space on first run)
- System drive indexing option
- Authorized folder management
- Engine status (`SYSTEM ONLINE` / `DISABLED`) + indexed-files counter

### Indexer Settings (`Settings → SEARCH ENGINE`)
| Setting | Description |
|---|---|
| **INDEXED SEARCH SERVICE** | Master toggle for file search |
| **SCAN DEPTH LEVEL** | How deep to crawl directories |
| **DETECTED SYSTEM DRIVES** | Drives available for whole-drive indexing |
| **AUTHORIZED DIRECTORIES TO INDEX** | Additional folders to index (`ADD DIRECTORY`) |
| **INCLUDE HIDDEN FOLDERS (DOTFILES)** | Show `.git`, `.codex`, etc. in results |
| **INDEX INSIDE HIDDEN FOLDERS** | Recursively scan inside them (higher resource usage) |

### File Search Results
System results are grouped with type filters and counts: `MIXED / PROGRAMS / FOLDERS / FILES` (`Ctrl+←/→` cycles filter, unified sort button).

Each row shows file name, path, type icon, and folder location. Available actions:
- **Open folder in Explorer** (for folders) vs **Open file location** (for files) — tooltips are differentiated
- **Add to CyberLauncher** — imports the file into your library
- Click opens with the default program

---

## UWP / Windows Store Apps

### Native Support
CyberLauncher scans for installed UWP / MSIX apps and imports them as shortcuts:
- Automatic discovery of installed Store apps (e.g. WhatsApp, Xbox, Terminal)
- App icons extracted from manifests, including `VisualElementsManifest` + companion icons
- Clean icons without shortcut badges or generic-window fallback
- AUMID-based launching

### Import dialog
Open **Import Microsoft Store apps** from any of these entry points:

- The package button in the titlebar.
- `More options (⋯) → Import Microsoft Store apps`.
- The Command Palette (`Ctrl+K`).
- The banner inside the Add drawer (`Add shortcuts to installed apps like WhatsApp and Spotify`).

The dialog lists the apps installed on this PC.

| Element | Description |
|---|---|
| **View installed apps** | Loads the list of installed Store apps |
| **Search box** | `Search installed apps` filters the list |
| **Category selector** | Chooses the destination category; the choice is remembered for the session |
| **Import** | Adds the selected apps and merges duplicates with an existing shortcut |

If a Store package disappears later, the shortcut shows a recovery dialog that opens the Microsoft Store so you can find the app again or delete the shortcut.

> The old `WS SCANNER` settings tab no longer exists. Store import moved to this standalone dialog.

### UWP Features
- Full icon support via manifest extraction
- Launch via Application User Model ID (AUMID)
- MSIX packaged apps supported

---

## Cyber Terminal

Open a real PowerShell / CMD session inside the panel. Open it with `Ctrl+J`, the top-bar terminal button, `More options (⋯) → Cyber Terminal`, or the Command Palette (`Ctrl+K`). Close it with `Ctrl+J` again or `Alt+Q`.

### Sessions
- Persistent PTY sessions with real shells: **PowerShell** / **CMD**, switchable from the toolbar or with `Alt+1` / `Alt+2`
- Everything typed goes to the shell: native commands, arguments, pipes, batch scripts, and interactive programs
- Native shell history with `↑` / `↓`
- `Alt+I` interrupts the foreground command (like `Ctrl+C`)
- `Alt+C` / `Alt+V` copy / paste; `Ctrl+Shift+C` / `Ctrl+Shift+V` copy selection / paste
- `Alt+O` opens the session folder in Explorer; `Alt+E` opens an external terminal in the current folder
- `Alt+L` clears the screen; `Alt+R` restarts an exited session
- `Esc` sends Escape to the shell

### Examples
```
notepad
calc
dir
git status
```

These run exactly as they would in a standalone PowerShell or CMD window.

---

## Search Results

### Result Cards
Each search result displays:
- App icon
- App name
- Description or file path
- Category badge
- Favorite indicator

### Result Actions
| Action | Description |
|---|---|
| **Launch** | Open the app/file |
| **Run as admin** | Executables only, with elevated privileges |
| **Open location** | Show file in Explorer |
| **Add to favorites** | Pin to favorites |
| **Add to taskbar** | Pin to bottom taskbar |

---

## Usage-Based Ranking

### Learning
CyberLauncher learns from your usage:
- Frequently launched apps rank higher (Most Used panel)
- Recent launches get a boost (Most Recent panel)
- Adapts to your workflow over time

### Manual Override
- Pin favorites to always appear at top
- Custom categories for organization
- Drag-to-reorder in taskbar
- Context-menu reset: `Reset most used` / `Reset most recent`, or `Remove from recents` per item
