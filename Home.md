# Fork Branches Overview

Reference guide for the branches maintained in this fork of [Fabito02/ChromaLeon](https://github.com/Fabito02/ChromaLeon) (upstream base: `v2.5.2`, with `v2.5.3` fixes ported to recent combined branches).

| Branch | Base | Status | Features & Summary |
| :--- | :--- | :--- | :--- |
| [`main`](https://github.com/reystefan/ChromaLeon/tree/main) | `v2.5.2` | Clean fork base | Independent **Accent** and **Window Tint** colors with zero edits to `templates/shell/`, compact `Adw.ToggleGroup` selector (`Accent \| Window Tint`), `tint-color` falling back to active accent by default, `GNOME Colors` scoped to accent only (keeping Window Tint customizable), and fix for black icons with GNOME color names (`resolveColorHex`). |
| [`feat/independent-tint-color`](https://github.com/reystefan/ChromaLeon/tree/feat/independent-tint-color) | `v2.5.2` | Open upstream PR | Original independent Accent & Window Tint PR submitted to `Fabito02/ChromaLeon` (kept untouched for PR review). |
| [`feat/auto-dominant-tint`](https://github.com/reystefan/ChromaLeon/tree/feat/auto-dominant-tint) | `main` | Prototype shared on PR | Adds optional **Automatic Dominant Tint** toggle (*Preferences → Tint GNOME*): extracts hue families using average-RGB buckets, pairs 1st dominant family (Window Tint) with a distinct secondary/vibrant family (`>= 40°`, Accent), snaps both to the 8 main native palette swatches, versions cache automatically, and fixes the `WallpaperPage` vs. `extension.js` wallpaper-change race condition. |
| [`fix/darker-tint-contrast`](https://github.com/reystefan/ChromaLeon/tree/fix/darker-tint-contrast) | `v2.5.2` | Standalone experiment | Recalibrates **Darker Tint** surface contrast across GTK4, GTK3, GNOME Shell, and panel using a constant perceptual OKLab lightness shift (`ΔL = -0.0751`, anchored at `#222226 → #111113`), preserving standard GNOME's visual hierarchy between background, sidebar, and popovers. |
| [`feat/dark-tint-levels`](https://github.com/reystefan/ChromaLeon/tree/feat/dark-tint-levels) | `fix/darker-tint-contrast` | Standalone experiment | Replaces the boolean *Darker Tint* switch with a 3-level **Dark Tint Level** selector (*Default* / *Darker* [OKLab] / *Darkest* [classic `÷ 2`]), generated dynamically at runtime (`utils/darkTintUtils.js`), removing ~3,800 lines of duplicated `*_darker_*` templates and migrating legacy `darker = true` users automatically to *Darkest*. |
| [`feat/auto-dominant-tint-dark-levels`](https://github.com/reystefan/ChromaLeon/tree/feat/auto-dominant-tint-dark-levels) | `feat/auto-dominant-tint` | Combined build (3-level) | Combines `feat/auto-dominant-tint` (independent colors + compact UI + automatic pairing) with `feat/dark-tint-levels` (3-level dynamic Dark Tint), plus OKLab neutral base calibration (`a=0, b=0`), midtone compression (`0.55`), elevated Shell/GTK surface tint boosts (see [[Darker Mode Color Calibration Guide|Darker-Mode-Color-Calibration-Guide]]), and upstream `v2.5.3` fixes (light Shell `color-scheme` sync `#95` and Nautilus wallpaper replacement detection via `Gio.FileMonitor` `#117`). |
| [`feat/dark-tint-slider`](https://github.com/reystefan/ChromaLeon/tree/feat/dark-tint-slider) | `feat/auto-dominant-tint-dark-levels` | Active build (daily testing) | Replaces the 3-level dropdown with a continuous **Dark Tint Intensity** slider (`0–100%`, steps of `5`, 250ms debounced sync) with compact labeled marks at **Default (`0%`)**, **Darker (`40%`)**, **Darkest (`75%`)**, and **OLED (`100%`)**, plus automatic migration from legacy `darker` / `dark-tint-level` keys. Uses a unified piecewise OKLab lightness curve across `0–100%` (reaching near-black OLED surfaces while preserving container separation), neutralizes Adwaita's cool undertone (`a=0, b=0`) across the entire range including `0%`, scales elevated Shell/GTK tint boosts continuously, restores native GTK4 `@accent_bg_color` fallback when `gnome-colors` is active with an empty `tint-color`, isolates `persistent-choices` cache syncing so switching between *Accent* and *Window Tint* tabs does not overwrite saved choices, and improves hover/active item contrast inside Quick Settings submenus (`.quick-toggle-menu .popup-menu-item`) via translucent overrides injected in `utils/themeUtils.js` without editing `templates/shell/`. |

## Branch Tree

```text
v2.5.2 (upstream)
├── feat/independent-tint-color                 (upstream PR)
├── main                                        (clean independent tint base + ToggleGroup UI)
│   └── feat/auto-dominant-tint                 (+ Automatic Dominant Tint prototype)
│       └── feat/auto-dominant-tint-dark-levels (+ 3-level dynamic Dark Tint + upstream v2.5.3 fixes)
│           └── feat/dark-tint-slider           (+ continuous 0–100% OKLab slider + OLED + GTK4/cache/hover fixes)
└── fix/darker-tint-contrast                    (OKLab recalibration on static darker templates)
    └── feat/dark-tint-levels                   (3-level dynamic Dark Tint, removes duplicated templates)
```

## Quick Local Install (any branch)

```bash
git clone -b <branch-name> https://github.com/reystefan/ChromaLeon
rm -rf ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02
mv ChromaLeon ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02
glib-compile-schemas ~/.local/share/gnome-shell/extensions/user-accent-colors@fabito02/schemas/
gnome-extensions enable user-accent-colors@fabito02
```

Then log out and back in (Wayland) or restart GNOME Shell (`Alt + F2` → `r` on X11).

## Guides & Technical Notes

- [[Darker Mode Color Calibration Guide (PT-BR)|Darker-Mode-Color-Calibration-Guide]] — Complete breakdown of the OKLab recalibration, neutral undertone removal, midtone compression, and elevated Shell/GTK tint boosts, with a reimplementation checklist for future ChromaLeon releases.