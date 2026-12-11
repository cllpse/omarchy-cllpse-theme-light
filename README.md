# omarchy-cllpse-theme-light

A macOS-style theme for [Omarchy](https://omarchy.org) 4. Palette read from
macOS 27 `NSColor` under the aqua appearance, converted to sRGB. The hues are
the set macOS 26 (Tahoe) retuned, which 27 keeps.

Colours, shell surfaces, icon theme and wallpapers. Installs and works on its
own. Nothing is shared with `omarchy-cllpse-theme-dark`.

## Install

```bash
omarchy theme install https://github.com/cllpse/omarchy-cllpse-theme-light
```

Omarchy derives the installed name by stripping a leading `omarchy-`, so this
lands as **`cllpse-theme-light`**, not the repo name.

The macOS **window decoration** (rounding, borders, gaps,
blur, window opacity, animations) is not here and cannot be: Omarchy stages no
`.lua` from an installed theme, because it would execute in the compositor
(`omarchy-theme-set:204`). That lives in
[omarchy-cllpse-macos](https://github.com/cllpse/omarchy-cllpse-macos), which
appends it to your own `~/.config/hypr/looknfeel.lua`.

## What is in here

| file | what it does |
|---|---|
| `colors.toml` | the palette and `mode`; drives every generated config |
| `shell.*.toml` | per-section shell surface overrides (opacity, the menu's selected-row colour). `shell.launcher.toml` is read by nothing on Omarchy 4.0.4: its SUPER+SPACE is the menu plugin, styled by `shell.menu.toml`. Kept mirroring it in case Omarchy wires `[launcher]` up; its own comment has the detail |
| `chromium.theme` | Chromium's frame colour |
| `backgrounds/` | wallpapers; the `00` prefix makes `00_HongdaeiMac.webp` the default, which Omarchy 4.5 shows the first time the theme is set on a machine; after that it returns to the theme's last wallpaper. That one is the dark theme's moved onto `#F0EFEF`: opacity from how much lighter each pixel is than its flat `#181A1D`, darkness that opacity cannot explain dropped, lossless. `Instant_Fun_*_blur.webp` are the two Instant Fun renders with their edges blurred and frosted, measured on the part a 3840×2160 screen shows (the centre crop the wallpaper fill leaves): Gaussian σ 60 px at the edge, fading to sharp 240 px in along smoothstep to the 4th power, squircle corners (exponent 4) at the 840 px radius the sharp area allows, and by the same amount up to 60% toward white and +0.1 EV, in linear light; lossless, the sharp centre byte-identical |
| `colors.svg` | generated reference sheet, read by nothing |
| `preview.png` | the picker thumbnail |
| `LICENSE` | MIT for the original work; `backgrounds/` and `preview.png` (Apple's logo) are excluded |

Editing `colors.toml` means regenerating `colors.svg`; it does not stay in sync.

Omarchy 4.6 (2026-12-07) read two files this theme carried until 2026-12-10 no
more: `icons.theme` (4.6 removed the Yaru icons and sets Adwaita on every theme
set) and the boot-splash / login-screen art, `unlock.png` with its
`unlock.svg` source and `preview-unlock.png` (4.6's own splash and greetd
replace Plymouth and SDDM, coloured from `colors.toml`).
