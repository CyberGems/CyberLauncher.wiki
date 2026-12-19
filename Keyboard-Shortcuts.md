**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

Complete reference for CyberLauncher shortcuts, based on the `src/App.tsx` key handlers and `search_nav_hint`.

General rule: `Ctrl` below also works as `Cmd` where applicable; numpad digits work for number shortcuts.

---

**Window shortcuts use one modifier plus a key.** Two-modifier combinations are reserved for the global hotkeys that work from any app, apart from the ones Windows users already know: **Ctrl+Shift+N** for a new folder or category, and **Ctrl+Shift+C** / **Ctrl+Shift+V** to copy and paste inside the terminal.

## Keyboard shortcuts sheet

The shortcuts sheet lists every CyberLauncher shortcut by group, including the current activation and floating CyberBot hotkeys. Open it with **Ctrl+/** or from **More → Help → Keyboard shortcuts**, and from the tray Help menu.

The sheet supports search, filters entries as you type, and clears the query before closing with **Escape**. Close it with **Escape**, its close button, or a click outside.

![Keyboard shortcuts sheet with grouped shortcuts and search field](images/wiki-shortcuts-modal-en.png)

## Global (Work From Any Application)

| Shortcut | Action | Configurable |
|---|---|---|
| **Alt+Shift+L** | Toggle launcher | Yes (`Settings → GENERAL → TOGGLE ACTIVATION SHORTCUT`) |
| **Alt+Shift+B** | Open or hide floating CyberBot | Yes (`Settings → CyberBot Assistant → Floating CyberBot`) |
| **Per-app hotkey** | Launch that specific app from anywhere | Yes, per shortcut (Add / Edit drawer → hotkey field, registered via `globalShortcut`) |

Examples: `Alt+Shift+C` → Chrome, `Alt+Shift+V` → VS Code, `Alt+Shift+T` → Terminal.

---

## Command Palette & Navigation

| Shortcut | Action |
|---|---|
| **Ctrl+/** | Open the keyboard shortcuts sheet |
| **Ctrl+K** | Open Command Palette (search actions, toggle views, open settings) |
| **Alt+B** | Toggle left sidebar (collapse / expand category icon rail) |
| **Ctrl+B** | Toggle right sidebar (collapse / expand most-used panel) |
| **Ctrl+,** | Open Settings modal |
| **Alt+M** | Open More options menu |
| **Alt+P** | Toggle Always on Top (pin / unpin) |
| **Win+Down** | Minimize the window (Windows gesture) |
| **F1** | Open About dialog |

---

## Search & Results

| Shortcut | Action |
|---|---|
| **Type** | Fuzzy-filter the library instantly |
| **↑ / ↓** | Navigate results |
| **← / →** | Open / move inside the result menu |
| **Ctrl+← / Ctrl+→** | Cycle type filter (`MIXED / PROGRAMS / FOLDERS / FILES`) |
| **Enter** | Launch highlighted result / execute terminal command / confirm open modal |
| **Esc** | Close menu first, then clear search, then hide launcher (priority chain) |
| **Tab** | Enter System search (`Search system-wide...`); press again to return to Launcher |
| **Ctrl+F** | Focus search box and select its contents |
| **Backspace** | Delete character; while Cyber Terminal is open, keys are sent to the shell |

In-search hint: `↑↓ navigate  ·  ←→ menu  ·  Ctrl+←/→ filter  ·  Enter open  ·  Esc closes menu`.

---

## Categories & View

| Shortcut | Action |
|---|---|
| **Alt+1 … Alt+9** | Jump to sidebar category by position |
| **Alt+0** | Jump to Uncategorized |
| **Ctrl+N** or **Alt++** | New shortcut (opens Add drawer) |
| **Ctrl+Shift+N** | New category (opens `New Category` modal) |
| **Ctrl+1** or **Ctrl+G** | Grid view |
| **Ctrl+2** or **Ctrl+L** | List view |

(The `+` shown next to Add-category also hints `Ctrl+Shift+N`.)

---

## HUD & Monitoring Toggles

| Shortcut | Action |
|---|---|
| **Ctrl+H** | Toggle System HUD (CPU, RAM, Disk) |
| **Ctrl+D** | Toggle Storage HUD |
| **Ctrl+T** | Toggle Clock HUD |
| **Ctrl+U** | Open the update panel when an update is pending |

---

## Cyber Terminal (Ctrl+J)

| Shortcut | Action |
|---|---|
| **Ctrl+J** | Open / close Cyber Terminal (also: top-bar terminal button, `More options (⋯) → Cyber Terminal`, or Command Palette) |
| **Enter** | Send the command line to the active shell |
| **↑ / ↓** | Cycle the shell's own command history |
| **Alt+1 / Alt+2** | Switch to PowerShell / CMD |
| **Alt+I** | Interrupt the foreground command (Ctrl+C) |
| **Alt+C / Alt+V** | Copy / paste |
| **Ctrl+Shift+C / Ctrl+Shift+V** | Copy selection / paste |
| **Alt+O** | Open the session folder in Explorer |
| **Alt+E** | Open an external terminal in the current folder |
| **Alt+L** | Clear the screen |
| **Alt+R** | Restart an exited session |
| **Alt+Q** | Close Cyber Terminal |
| **Esc** | Send Escape to the shell |

Everything you type goes to a real PowerShell / CMD session (PTY). See [Launch & Search](Launch-and-Search).

---

## Window & Menus

| Shortcut | Action |
|---|---|
| **Esc** | Close open menu / dialog → deselect → clear search → hide to tray |
| **Enter** (modal open) | Confirm: create category, save category, delete category, reset list, submit app form |
| **Click background** | Hide to tray (if `Hide on Background Click` enabled) |
| **Alt+F4** | Quit CyberLauncher |
| **Click outside** | Minimize (if `Hide on Blur / Focus Loss` enabled) |

---

## Customizing the Toggle Shortcut

### How to Change
1. Go to `Settings → GENERAL → TOGGLE ACTIVATION SHORTCUT`
2. Click the shortcut field (`Press shortcut keys combination...`)
3. Press your desired key combination (saves automatically)
4. Use the reset button to restore **Alt+Shift+L**, or the broom to clear the assignment. An empty field shows **Disabled**.

### Recommendations
- Include at least one modifier (Alt, Ctrl, Shift) to avoid clashing with typing
- Avoid combinations reserved by Windows or other apps (e.g. `Alt+Space` opens the window menu)
- `Ctrl+Space` is a common conflict-free alternative; the default `Alt+Shift+L` rarely conflicts
