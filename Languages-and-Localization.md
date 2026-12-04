**English** · [Español](Languages-and-Localization-es)

# Languages and localization in CyberLauncher

CyberLauncher includes English, Spanish, German, French, Italian and Portuguese (Brazil). English is the reference locale and the fallback.

## Change the interface language

1. Open **Settings → General** in CyberLauncher.
2. Under **Interface language**, choose the language you want. The change applies instantly, without restarting.
3. The choice is saved and included in backups. Restoring a backup restores its valid language choice.

A valid disk or backup language takes precedence over the cached choice. Without either, the app uses the system language when supported, otherwise English. Regional variants resolve to the supported language. Portuguese uses Brazilian formatting.

## What translations cover

- Onboarding, menus, buttons, settings, tooltips, accessible names and status messages.
- Tray, native dialogs, alerts, CyberBot and auxiliary windows, with language updates through shared payloads.
- All seven commands in the app's editable-field context menu and terminal help.
- The installer offers the same six languages and shows its selector on reinstalls too. Its choice is independent of the app's saved language.

Switching languages preserves custom app/category names, IDs and relationships. Legacy English/Spanish backups remain supported. File names, paths and user content are not translated.

## Fallback and verification limits

- English is the fallback. CI guards reject missing keys, empty values and incompatible placeholders across all six catalogs.
- Dates, numbers and plural rules use the selected locale. Historical release notes retain their English/Spanish sections; without a translated section, the English source is shown.
- German, French, Italian and Portuguese (Brazil) wording has not yet been reviewed by native speakers.
- Automated locale, restore, menu and window-payload tests pass, along with build and archive checks. Windows review observed the six installer choices, its Brazilian Portuguese welcome page and all six Settings options.
- A complete visual review in all six languages remains pending: live switching, every screen, tray and dialogs, editing menus, accessibility, narrow windows and appearance presets. An actual installation and installed/portable distribution startup were not checked either.
- README and wiki screenshots remain in English and Spanish. They do not establish visual review of every language. The [integrated audit](https://github.com/CyberGems/CyberLauncher/blob/main/docs/i18n-migration-plan.md#stage-6-integrated-audit-and-handoff) records the checks and open work.

Learn more: [How Do You Use CyberLauncher?](How-Do-You-Use)
