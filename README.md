# Corner Rounder

A lightweight rounded-corner screen overlay for Debian-based Linux distros
(built and tested for Linux Deepin's X11 session), similar to
[Displaperture](https://manytricks.com/displaperture/) on macOS.

It does not physically alter your monitor - it draws small, transparent,
click-through windows over each corner of each display and paints an
opaque mask on them, so the screen *looks* rounded. Everything underneath
stays fully clickable everywhere else on screen.

## What's new in v1.3.2

- **Light mode is followed correctly**: the app no longer stays dark when
  Deepin is set to Light. It now asks Deepin's Appearance service for the
  current mode (Light, Dark or Auto) instead of relying on the GTK theme
  name, which can be left on `deepin-dark`, and it switches live if you
  change the mode while Settings is open.
- **Readable dark theme**: cards, buttons, switches, sliders and text now
  have their own colors in both modes, so each container and control
  stands out from the window background.

## What's new in v1.3.1

- **Icon transparency in the Deepin launcher**: the icon's corners no
  longer show gray squares outside the rounded border in the app
  launcher. Deepin's launcher draws the SVG icon with Qt, which ignores
  SVG clip paths, so the gray fill is now drawn as a rounded shape
  itself. The icon looks exactly the same everywhere else.

## What's new in v1.3.0

- **Redesigned Settings window**: the app icon and name now sit centered
  at the top, and each section (General, Corners, Appearance) is in its
  own rounded card.
- **Per-corner control**: a picture of the screen's four corners in
  Settings; click a corner to turn its rounded mask on or off. Turn off
  "Same radius for all corners" to give each corner its own radius.
  Settings saved by older versions keep looking exactly the same.
- Spanish translation updated for the new labels.
- **Homepage spelling**: the package's homepage is now
  https://deepinenespañol.org (the ñ had been dropped).

## What's new in v1.2.8

- **Icon fixed in the Deepin dock**: the icon is now properly installed
  into the hicolor icon theme at every standard size, and the app's
  `.desktop` entries reference it by name instead of an absolute file
  path. This fixes the icon showing an opaque backdrop instead of a
  transparent background when pinned to the dock. The icon's artwork
  itself (gray fill, black/blue border, blue dotted-corner badge) is
  unchanged.
- **Packaging fix**: the installer's description text had a missing
  space that showed as "on each ofyour monitors" in some package
  installers - fixed by reflowing the long description.

## What's new in v1.2.7

- **About dialog polish**: the Credits page now has some breathing room
  below "Created by Eli Linares", and the https://realact.net link is
  centered under it instead of sitting flush left.

## What's new in v1.2.6

- **About dialog**: added https://realact.net as a credit link under
  "Eli Linares" in the Credits section.
- The "Created by Eli Linares for Deepin En Español" line is now
  translated on Spanish systems ("Creado por Eli Linares para Deepin
  En Español"), instead of always showing in English.

## What's new in v1.2.5

- **New defaults**: corner radius now defaults to 25px (was 20px); mask
  opacity default remains 100%.
- **Reset to Defaults button**: Settings now has a button that restores
  the enable toggle, corner radius, mask color, mask opacity, and
  autostart to their factory defaults in one click.
- Spanish translation updated for the new button.

## What's new in v1.2.4

- **Icon simplified**: the Deepin logo has been removed from the app
  icon entirely. In its place is a solid gray background (the same
  gray, `#ABACAC`, used in the former logo artwork), with the blue
  `#3ea6ff` "dotted corner" badge sitting on top, unchanged. Border and
  everything else about the app are unchanged.

## What's new in v1.2.3

- **Icon color tweak**: the "dotted corner" badge is now the app's own
  accent blue (`#3ea6ff`) instead of the initial sampled blue
  (`#0013da`), so it matches the corner-rounding border. Nothing else
  in the icon or app changed.

## What's new in v1.2.2

- **Icon polish**: the Deepin logo is back to its original gray tones
  (v1.2.1 had it tinted blue). On top of it there's now a small blue
  "dotted corner" badge — three dots trailing into a solid rounded
  corner, echoing the app's own corner-rounding idea — recreated as
  crisp vector shapes rather than embedding a low-resolution image.

## What's new in v1.2.1

- **Icon reworked**: the Deepin logo was tinted blue to match the
  app's own accent color (instead of its original gray), and sized to
  bleed to the edges — clipped by the same rounded-corner shape as the
  icon's border, so it touches the border on all sides.
- **Tray popup menu corners actually round now.** v1.2.0's CSS-only
  approach could be silently overridden by the desktop theme; popup
  menus now get a real rounded X11 window shape (via the X SHAPE
  extension), which clips the window itself and works regardless of
  the theme's own CSS or whether a compositor is running.

## What's new in v1.1.0

- **Spanish translation**, auto-detected from your system language
  (falls back to English automatically if your system isn't in Spanish).
- **About dialog** — reachable from the Settings window ("Acerca de" /
  "About") and from the tray menu — crediting Eli Linares / Deepin En
  Español, with a link to https://deepinenespañol.org.

## What's new in v1.0.1 (included)

v1.0.0 had a bug where the click-through overlay could fail silently and
leave a full-screen invisible window blocking all mouse and keyboard
input. This was fixed by using small, verified click-through windows
sized to just the corner radius instead of a full-screen window, so this
class of bug can never again affect more than a tiny corner square.
If you're still on v1.0.0, upgrade and remove any
`~/.config/autostart/corner-rounder-autostart.desktop` override you may
have created while recovering from it.

## Install

```bash
sudo apt install ./corner-rounder_1.3.2_all.deb
```

If apt reports missing dependencies, run:

```bash
sudo apt --fix-broken install
```

## Run

- Launch **"Corner Rounder"** from your application menu, or run
  `corner-rounder` from a terminal.
- A settings window opens with:
  - **Enable rounded corners** — on/off toggle
  - **Corner radius** — 0–150 px, live preview (defaults to 25px)
  - **Mask opacity** — for a soft/translucent edge instead of solid black
    (defaults to 100%)
  - **Mask color** — match your bezel (black by default)
  - **Start automatically on login** — installs/removes an autostart entry
  - **Reset to Defaults** — restores all of the above in one click
  - **About** — credits and website
- A tray icon lets you toggle corners on/off, reopen settings, or open
  About without keeping the window open. Closing the settings window just
  hides it — use **Quit** (from the window or tray menu) to fully exit.

## Language

The app follows your desktop's language automatically (via the standard
`LANGUAGE` / `LC_ALL` / `LC_MESSAGES` / `LANG` environment variables).
On a Spanish system, menus and labels appear in Spanish; otherwise they
default to English. No setting to toggle - it just follows your system
locale. Translations live in
`usr/share/locale/<lang>/LC_MESSAGES/corner-rounder.mo`; the Spanish
source text is in `po/es.po` if you'd like to refine the wording or add
another language later.

## Multi-monitor

Each connected monitor gets its own four corner overlays sized to its
geometry. Overlays rebuild automatically when a monitor is added,
removed, or reconfigured.

## Notes / limitations

- Requires a compositor (X11 compositing, which Deepin's WM provides by
  default) so the overlay can be transparent. Without compositing the
  corner windows will simply not appear correctly.
- Like Displaperture, this is a visual effect only — it won't mask an
  exclusive-fullscreen app/game that bypasses the window manager's
  stacking (rare on Linux, but possible with some game engines).
- Config is stored per-user at `~/.config/corner-rounder/config.json`.
- The app icon is a gray badge with a blue dotted-corner motif and the
  app's own rounded-corner border design. Its source lives at
  `usr/share/corner-rounder/corner-rounder.svg` and is also installed
  into the hicolor icon theme (`usr/share/icons/hicolor/*/apps/`) so
  desktop environments, docks, and launchers can find it by name
  (`corner-rounder`).
- If anything ever goes wrong, check
  `~/.config/corner-rounder/corner-rounder.log` for details - failures in
  the click-through setup are logged there rather than failing silently.

## Uninstall

```bash
sudo apt remove corner-rounder
```

## Rebuilding from source / adding another language

The full package source tree (`corner-rounder_1.3.2_all/`) and the
translation source (`po/es.po`, plus the extraction template
`po/corner-rounder.pot`) are included alongside this README.

To add a new language, copy `po/corner-rounder.pot` to e.g. `po/fr.po`,
fill in the `msgstr` lines, then create the target directory and compile:

```bash
mkdir -p corner-rounder_1.3.2_all/usr/share/locale/fr/LC_MESSAGES
msgfmt po/fr.po -o corner-rounder_1.3.2_all/usr/share/locale/fr/LC_MESSAGES/corner-rounder.mo
```

To rebuild the package after any change:

```bash
dpkg-deb --root-owner-group --build corner-rounder_1.3.2_all corner-rounder_1.3.2_all.deb
```
