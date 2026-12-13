**English** · [Español](System-Tray-es)

# System Tray

CyberLauncher is a launcher that lives in the tray. The icon is both the fastest way to summon the launcher and the access point to its own menu.

![CyberLauncher system tray menu with floating CyberBot toggle, open shortcuts, Quick Launch flyout, Settings, About and Exit](images/tray-menu-en.png)

*Custom themed system tray menu with the floating CyberBot toggle, quick launch flyout, hotkey visibility and direct settings access.*

---

## Tray Icon

- **Left click** toggles the launcher: shows it when it is hidden, hides it when it is on screen.
- **Right click** opens CyberLauncher's own acrylic-styled popup menu. It is a custom suite-standard window, not the native Windows menu, and it follows the app theme.
- The icon is a native multi-size ICO, so it stays sharp on HiDPI displays.

---

## Menu

It is an HTML window, not a native menu: submenus open as side flyouts with dwell hover or a click, follow the monitor edge and accept keyboard arrows.

| Item | Action |
|---|---|
| **Brand header** | App icon and version. Clicking it opens **About CyberLauncher**. |
| **Status line** | `On screen · Visible` or `In tray · Hidden`. |
| **Show Launcher / Hide Launcher** | Toggles the launcher. The activation shortcut is shown next to it. |
| **New shortcut...** | Opens the new shortcut form. |
| **Settings...** | Opens CyberLauncher settings. |
| **Open floating CyberBot / Hide floating CyberBot** | Shows or hides desktop shortcut search when the floating widget is enabled. Its current shortcut appears next to the command if assigned. |
| **Recent Shortcuts** | The four most recent launches. Selecting one launches it again. |
| **View all recent (n)** | Appears only when more than four recents exist. Opens a flyout with up to ten recent entries. |
| **Help** | Opens the help flyout. |
| **More from CyberGems** | Opens the suite flyout. |
| **Exit** | Closes CyberLauncher. |

### Help flyout

| Item | Action |
|---|---|
| **Pin icon to taskbar...** | Runs the bundled helper that opens the Windows taskbar-icon settings. |
| **FAQ** | Opens the wiki FAQ. |
| **Changelog** | Opens the release list. |
| **Official Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **About CyberLauncher** | Opens the About dialog. |
| **Check for updates** | Looks for a new release on demand. |

---

## Keeping the Icon Visible

Windows hides new tray icons behind the overflow (`^`). CyberLauncher shows a one-time tip on first run with **Got it**, **Don't show again** and **Open Windows Settings**, and the same action is always available from **Help → Pin icon to taskbar...** and from **Settings → SYSTEM → Pin icon in Windows system tray**.

---

## Related Behaviour

- **Single instance**: a second launch focuses the existing window instead of starting another copy.
- **Focus-loss hide** and **Hide on Background Click** send the launcher to the tray; modal dialogs (Add / Edit, Settings, tray-pin tip) temporarily block hide-on-blur.
- The hide button sends the launcher to the tray. **Alt+F4** quits CyberLauncher.
- **Start minimized** opens sign-in launches straight to the tray. See [Activation](Activation), [Settings](Settings) and [Keyboard Shortcuts](Keyboard-Shortcuts).
