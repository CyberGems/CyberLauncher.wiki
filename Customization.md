**English** · [Español](Customization-es)

# Customization

CyberLauncher offers surface, background, glass, scale, language, and animation options (`Settings → APPEARANCE`, `GENERAL`, `SYSTEM`).

![CyberLauncher Appearance settings showing preset background images, a custom image URL field, and glass and opacity sliders](images/settings-presets-en.png)

*Preset background picker in Appearance settings, with custom image URL and glass/opacity sliders below.*

---

## Backgrounds (`Settings → APPEARANCE`)

### Background Types (`BACKGROUND TYPE`)
| Type | Description |
|---|---|
| **Image** | Packaged preset photo or your own upload |
| **Gradient** | Color gradient background |

`Customize the visual background theme of the launcher.`

### Interface Surface (`SURFACE THEME`)
Three surfaces re-skin the panels and text without changing your background or accent:

| Surface | Effect |
|---|---|
| **Default** | The original dark theme |
| **Gray** | Sober gray panels; the accent is neutralized except on branding |
| **Light** | Pale panels and dark text; preset gradients and images get pale variants |

Changes apply instantly to the launcher and the tray menus. CyberBot keeps its own design in every surface.

Accent tints are chosen separately and recolor the interface on every surface; the CyberLauncher wordmark keeps its cyan identity.

### Preset Images (`PRESET BACKGROUND IMAGES`)
`Pick a preset, upload from your PC, or paste an image URL.`
- Packaged presets ship with the app (relative names, survive install on any PC)
- One-click apply with live preview
- Legacy absolute-path backgrounds auto-migrate to current presets

### Custom Slot (4th Thumbnail)
The grid's last slot is your persistent custom image:
- **Browse** your PC or paste a **CUSTOM BACKGROUND (URL)** (`https://example.com/background.jpg`) + **Apply**
- Live thumbnail (local files resolved from disk, `http`/`data:` URLs shown directly)
- Permanent corner **X** clears it (`Remove custom image`); hovering the slot reveals the browse button

### Peeking
While you drag background sliders or change image / colors, blur is temporarily hidden (CyberFeeds pattern) so you can judge the raw artwork, then restored on release.

---

## Glass & Readability (`Settings → APPEARANCE`)

| Setting | Description |
|---|---|
| **BACKDROP BLUR LEVEL** | `Adjust the background blur intensity to improve readability` (slider direction fixed v1.9.x, live preview, 0% = full clarity) |
| **BACKGROUND OPACITY** | `Control the background transparency of the launcher window` |
| **Glass intensity** | Frosted-glass strength of panels (translucent backgrounds + neon accent glows); also drives image dimming |

> There is no separate "dark overlay" slider; the accent tint is chosen in Appearance.

---

## Card scale

| Setting | Location | Effect |
|---|---|---|
| **CARD SIZE GRID SCALE** | `Settings → APPEARANCE` | `Adjust grid scale to view more or fewer shortcuts without scrolling` (card density, 50% to 150%) |

> There is no whole-interface zoom slider and no `0.8× / 1.0× / 1.2× / 1.4×` preset. The only scale control
> is the card grid slider above.

---

## Language

### Six-language UI
CyberLauncher includes English, Spanish, German, French, Italian and Portuguese (Brazil), with instant switching and the choice saved in settings and backups. See [Languages and localization](Languages-and-Localization) for fallback behavior and pending visual and linguistic review.

### Switching Language
1. Go to `Settings → GENERAL → INTERFACE LANGUAGE`
2. `Select the display language for CyberLauncher menus and panels`
3. Choose any of the six languages; changes apply instantly

### Translation Scope
Menus, buttons, settings labels, tooltips, hints (`'>' Terminal  •  [Tab] System`), notifications, confirmations, HUDs, terminal help, and update dialogs are all translated.

---

## Performance Tips
On lower-end systems:
- Lower `BACKDROP BLUR LEVEL` (blur is the costliest effect)
- Prefer **Gradient** backgrounds over large images
