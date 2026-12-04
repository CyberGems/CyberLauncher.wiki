**English** · [Español](Backup-es)

# Backup

CyberLauncher combines a scheduled automatic backup engine with manual JSON export and import, both in **Settings → BACKUP & DATA**.

A restore brings back:

- Apps, categories, favorites, the taskbar, theme, shortcuts, launcher settings, indexer configuration and scheduler tasks.
- Custom icons and wallpapers embedded in the file, so a new PC can look like the old one in one import.

## Automatic backups

| Setting | Options / Default |
|---|---|
| **Enable automatic backups** | Toggle |
| **Backup interval** | 6, 12, 24 or 168 hours (24 hours by default) |
| **Retention copies** | 1, 3, 5 or 7 copies; 3 by default |
| **Destination folder** | Custom folder picker with a quick reset to the default |

- **Location**: snapshots are stored in `%APPDATA%/CyberLauncher/backups`
- **Rotation**: past snapshots are retained up to the limit and the oldest ones are pruned
- **Restore**: point-and-click restoration from any previous automatic snapshot

## Export configuration

1. Go to `Settings → BACKUP & DATA`
2. Under `Export Configuration` (`Save your apps and settings to a JSON file`) press **Export**
3. Choose the save location

## Import configuration

1. Go to `Settings → BACKUP & DATA`
2. Under `Import Configuration` (`Restore a previous settings backup (.json)`) press **Import**
3. Select the export file; all organization is restored

## Language and custom names

Backups retain the selected interface language. Legacy English/Spanish exports remain supported alongside the six current choices. Changing language or restoring a backup preserves custom app/category names, IDs, memberships, paths and favorite/taskbar references.

If a backup has no valid language, the current valid language choice is retained. Without one, the system locale is used, then English. Switching languages does not translate user content. See [Languages and localization](Languages-and-Localization) for review limits.

## Export format

- A single JSON file chosen in a save dialog, with the default name `cyber-launcher-backup-YYYY-MM-DD.json`
- Covers apps (with embedded custom icons), categories, favorites, taskbar pins, theme settings (including custom wallpapers), shortcuts, launcher settings, indexer configuration and scheduler tasks
- Scheduler task countdowns resume on the next launch after a restore
- Human-readable, editable by hand and shareable between machines

The same tab also hosts `CACHE MAINTENANCE` (icon cache) and `STORAGE & DIAGNOSTICS`. See [Settings](Settings) for those, and [Organization](Organization) for what the export restores.

## Related

- [Settings](Settings) — every tab
- [Organization](Organization) — categories, favorites and taskbar
- [System & Monitoring](System-and-Monitoring) — scheduler tasks included in the export
