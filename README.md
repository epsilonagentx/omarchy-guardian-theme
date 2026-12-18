# Guardian

A dark Omarchy theme: phosphor green on void black, with three original
painted wallpapers. Besides the usual palette it sets `color8`, a visible
dim-text colour for open terminals (see below).

![Guardian desktop preview](preview.webp)

## Install

```bash
omarchy theme install https://github.com/epsilonagentx/omarchy-guardian-theme.git
```

Cycle through the three wallpapers with `omarchy theme bg next`. Update all
Git-installed themes with `omarchy theme update`, or remove this one with
`omarchy theme remove guardian`.

Omarchy starts a newly installed theme on its first wallpaper by file name, so
Guardian opens on the gate. If you reinstall or re-select Guardian while it is
already active, Omarchy moves on to the next wallpaper, the forest. To get the
gate back, pick it in `omarchy theme bg-switcher`, or run
`omarchy theme bg set ~/.config/omarchy/themes/guardian/backgrounds/1-gate.webp`.

The boot splash, its disk-unlock prompt and the login screen take their colours
from the theme on their own, so nothing extra is needed for them.

Developed and tested with Omarchy 4.6.1.

## Palette

| Role       | Hex       |
| ---------- | --------- |
| Accent     | `#00FF41` |
| Background | `#000000` |
| Foreground | `#00FF41` |
| Orange     | `#8AFF5C` |
| Cyan       | `#5CFFB0` |
| Magenta    | `#A0FFCF` |
| Blue       | `#7DE8A0` |
| Green      | `#00FF41` |
| Red        | `#FF5555` |
| Yellow     | `#CAFF70` |

`colors.toml` has the full set. Active window borders fade from `#00FF41` to
`#008F23`.

## Included

- Complete dark palette in `colors.toml`. Omarchy generates the terminal,
  Hyprland, bar, btop, Neovim, VS Code and other app colours from it. `muted`
  is a dim green (`#1F6B34`, 3.2:1 on black) rather than a dark grey, so
  Neovim comments and line numbers, btop dividers and similar faint text can
  still be read
- `vscode-theme.json` — Omarchy's own VS Code colour theme for this palette,
  with one change: dim text and icons (inactive activity-bar icons, tab names,
  line numbers, comments, placeholders, breadcrumbs and the like) use `#008F23`
  instead of `muted`, which is a little dim for text in an editor. Borders and
  backgrounds keep a very dark grey (`#2A2A2A`) so they stay faint. It is
  built from Omarchy's template, so it has to be rebuilt after any change to
  `colors.toml`
- `shell.toml` — Omarchy's own shell surface file for this palette (bar,
  menus, popups, lock screen), with one change: the selected row in the Apps
  window (`Super + Alt + Space`), the Omarchy menu, the clipboard and the emoji
  picker is a solid `#008F23` pill with black text. The stock highlight is
  `#00FF41` at 8% opacity with `#00FF41` text, which cannot be seen on black
- `color8 = "#008F23"` in `colors.toml` — the terminal's dim "bright black"
  (shell autosuggestions and the like). Omarchy pushes it into terminals that
  are already open when the theme is applied. Omarchy does not let an installed
  theme ship a terminal config, so a terminal window opened afterwards still
  gets `muted` from Omarchy's own template until the theme is applied again
- Three original 4K wallpapers in `backgrounds/`, painted in code and graded
  into the theme's green palette
  - **Gate** — a glowing ring gate at the top of a mossy stone stair (the
    default wallpaper)
  - **Forest** — an ancient forest wrapped in mist, with sunlight pouring
    through the canopy onto a flowering meadow
  - **Blossom** — a flowering cherry branch against a green aurora over a lake
- `unlock.webp` — a transparent emblem that spells OMARCHY in Norse runes
  (see [The artwork](#the-artwork))
- `Yaru-prussiangreen-dark` icon set
- `keyboard.rgb` (`00FF00`) — the colour Omarchy uses for keyboard RGB sync

## The artwork

<img src="unlock.webp" alt="The word OMARCHY written in Elder Futhark runes in three greens" width="720">

The wallpapers and the emblem are original images painted in code (numpy and
Pillow, plus `rsvg-convert` for the emblem), with no screenshots or third-party
assets, and none of it is AI-generated. The generator is not part of this
repository; see [WALLPAPERS.md](WALLPAPERS.md) for how they were made.

The emblem (`unlock.webp`) writes OMARCHY in Elder Futhark, the oldest Norse rune
row: ᛟ (othala) for O, ᛗ (mannaz) for M, ᚨ (ansuz) for A, ᚱ (raidho) for R,
ᚲ (kenaz) for C, ᚺ (hagalaz) for H and ᛉ (algiz) for Y. The runes are drawn as
thick straight strokes in three greens from the theme palette (`#00FF41`,
`#008F23` and `#6BFF9E`), mirrored around the R. It was originally meant for the
boot-time disk-unlock screen. Omarchy 4.6.1 does not load a theme's emblem
there, so here it is artwork only.

## License

Released under the [MIT License](LICENSE). This covers the theme
configuration and the generated artwork.
