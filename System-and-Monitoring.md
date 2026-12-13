**English** · [Español](System-and-Monitoring-es)

# System & Monitoring

CyberLauncher includes real-time system monitoring, storage information, an execution scheduler, and execution history, all as HUD overlays.

All three HUDs are also reachable from `More options (⋯)`: `System Diagnostics (HUD)`, `Storage Diagnostics`, `Task Scheduler`.

![CyberLauncher System Resources HUD overlay displaying RAM usage, processor model and core count, uptime and shortcut info](images/system-en.png)

*System Resources HUD showing live memory usage, processor topology, uptime and launcher shortcut overview.*

![CyberLauncher Storage HUD drawer displaying disk drives C through H with cyan and amber usage bars, free space and total capacity](images/storage-en.png)

*Storage HUD showing every drive's usage percentage, high-usage alerts, free space, and total capacity in one side drawer.*

---

## System Monitor

### Top Bar
The top bar shows live monitors:
| Element | Description |
|---|---|
| **RAM** | Memory usage (used / total GB) — click opens the HUD |
| **CPU** | Processor utilization + core count — click opens the HUD |
| **Clock** | Optional digital clock (`Settings → SYSTEM → Show digital clock in top bar`); auto-hidden on narrow screens |

### System Resources HUD (`SYSTEM RESOURCES`)
| Section | Contents |
|---|---|
| **PERFORMANCE** | `Memory (RAM)` with `Used: X GB` / `Total: Y GB`, `Processor` with `{n} cores`, `Uptime` (system uptime) |
| **INFO** | `Launches today` (launch counter), `Activation shortcut` (current toggle hotkey), `Platform` (Windows) |

Progress bars are color-coded by load. The launch counter covers the **last 24 hours** (`Launches in the last 24 hours`), mirrored in the footer.

---

## Storage HUD (`STORAGE`)

### Drive Information (`DRIVES`)
Lists detected system drives:
- `Drive {letter}` with `Free: X GB` / `Total: Y GB`
- Usage percentage with progress-bar visualization
- `Scanning drives...` state while enumerating

### Configuration (`CONFIGURATION`)
- `Data folder` — path to `%APPDATA%/CyberLauncher` (config + icon cache)
- `Open folder` button to reveal it in Explorer

---

## Execution Scheduler (`SCHEDULER`)

Opened from the top-bar clock — footer date-time (`System time & date — Click for Task Scheduler`), or `⋯ → Task Scheduler`.

### Scheduling a Task (`NEW SCHEDULED TASK`)
`Run a shortcut or command after a countdown.`
1. Pick the type: **SHORTCUT** (`SELECT SHORTCUT` with inline search box across your shortcuts and categories) or **CONSOLE CMD** (free command text)
2. Set **WAIT TIMEOUT** in Minutes + Seconds
3. Press **SCHEDULE EXECUTION** (`Launch X` / `Console: "cmd..."` queued)

The side **TASKS** view displays a dark-glass analog clock with the CyberLauncher emblem watermark and an integrated digital readout alongside queued countdowns.

### Active Tasks (`ACTIVE SCHEDULED TASKS`)
| Element | Description |
|---|---|
| **Counter** | `{n} ACTIVE` pending executions |
| **Row** | `Local executable` or `Command: ...` + live **Countdown** |
| **Cancel** | `Cancel execution` per task |
| **Status** | `Show / Hide tasks` toggle; `No pending executions in queue` when empty |

Notes:
- Multiple tasks can be queued; while any are pending the renderer stays awake in the tray
- Scheduler tasks are saved in the configuration and included in `Settings → BACKUP & DATA` export / import and in automatic backups; countdowns pause while CyberLauncher is closed and resume on the next launch

### Use Cases
- Launch work apps after a delay
- Run console commands on a timer
- Open meeting apps before calls
- Delayed shell commands or script runs via Cyber Terminal

---

## Execution History (`EXECUTION HISTORY`)

`Open execution history` HUD tracks everything you launch (stored in `cyber_launch_history`):

Each record shows icon, name, **PATH**, relative **TIME** (`Just now`, `{m}m ago`, `{h}h ago`, `{d}d ago`), and type (`Application`, `Win Store App`, `File`, `Folder`).

| Action | Description |
|---|---|
| **Reopen** | Click a record to launch the item again |
| **Remove** | `Remove execution record from history` per item |
| **CLEAR MEMORY** | Wipe the whole history |

> There are no max-items / retention-period settings and no in-history text filter. The curated views live in the main panel: **MOST USED** (by total count, `Reset most used`) and **MOST RECENT** (by last launch, `Remove from recents` / `Reset most recent`); see [Organization](Organization).

---

## System Power Hub

Located in the footer, the Power Hub provides direct access to core system power commands:
- **Shutdown**: Powered off cleanly via system commands
- **Restart**: Safely reboot your computer
- **Sleep**: Put system into low-power standby
- **Sign out**: Close the current Windows session
- **Lock**: Instantly lock Windows workstation

Each action opens a scheduling modal (closable with its corner X) to **apply immediately or after a delay**:

- Presets of `5 / 10 / 15 / 30 minutes` plus a custom minutes field.
- An optional force-close of running apps for shutdown, restart, and sign-out.

Scheduled actions show a floating countdown chip with **Apply now** and **Cancel** buttons.

- The countdown is saved in the configuration, so it pauses while CyberLauncher is closed and resumes on the next launch; expired schedules are cancelled, never fired on startup.
- Hiding the window to the tray with a pending schedule raises a Windows notification reminding you that the countdown keeps running.

---

## Automated Backups

The backup engine, export and restore are documented in [Backup](Backup).

## Standalone Desktop Alerts

Scheduled tasks and imminent countdowns feature dedicated desktop overlay alerts:
- Renders in an independent, lightweight desktop window
- Alerts remain visible and alert you even when the main launcher panel is hidden or minimized to tray
- Visual countdown with progress tracking and direct cancel option

---

## Clock, Uptime & Launch Counter

| Location | Control |
|---|---|
| **Header clock** | `Settings → SYSTEM → Show digital clock in top bar` (`Displays digital time in the header next to CPU and RAM monitors`) |
| **Footer uptime** | `Show system uptime in footer` (`System uptime`, tooltip `System uptime`) |
| **Footer launches** | `Show launch counter in footer` (`Launches in the last 24 hours`) |
| **Footer date-time** | `Show date and time in footer` (`Current date`); click opens the Task Scheduler |

Each footer segment can also be hidden via right-click (`Hide system uptime` / `Hide launch counter` / `Hide date and time`, plus `Footer settings...`).

### Diagnostics
`About → Copy diagnostics` (`Diagnostics copied`) copies environment + version info for bug reports. The System HUD (`Ctrl+H`) shows CPU, RAM and disk usage inline, and the footer can display system uptime.
