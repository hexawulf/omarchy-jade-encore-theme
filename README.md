<div align="center">

# Jade Encore — 空凳候場

A dark slate-teal theme for [Omarchy Linux](https://omarchy.org/) 4.6 built from a quiet backstage scene of a Taiwanese opera android. It includes a matched [Ghostty](https://ghostty.org/) theme, a custom [Fastfetch](https://github.com/fastfetch-cli/fastfetch) pixel-art layout, a backstage lights-up intro, and an animated portrait loop.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/jade-encore)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-EA7260?style=flat-square&labelColor=101719)](https://omarchy.org/)
[![Dark Mode](https://img.shields.io/badge/Mode-Dark-2E4347?style=flat-square&labelColor=101719)](#color-palette)
[![WCAG 2.1 AAA body · AA ANSI](https://img.shields.io/badge/WCAG%202.1-AAA%20body%20%C2%B7%20AA%20ANSI-7BC99C?style=flat-square&labelColor=101719)](#color-palette)
[![Ghostty Extra](https://img.shields.io/badge/Ghostty-Extra-689EE0?style=flat-square&labelColor=101719)](#ghostty-theme)
[![Fastfetch Extra](https://img.shields.io/badge/Fastfetch-Extra-DC8CC2?style=flat-square&labelColor=101719)](#fastfetch-layout)
[![Intro and Loop](https://img.shields.io/badge/Wallpaper-Intro%20%26%20Loop-E6C476?style=flat-square&labelColor=101719)](#backstage-intro-and-animated-loop)
[![MIT License](https://img.shields.io/badge/License-MIT-86989B?style=flat-square&labelColor=101719)](LICENSE)

</div>

![Jade Encore live desktop with Fastfetch, Neovim, and btop](screenshots/desktop-hero.png)

## Before the Show

The backstage space stays quiet before the show. A Taiwanese opera android sits against a dark matte wall, fully dressed and ready. She performs gezaixi, a traditional opera stage art from Taiwan. Blue filigree and pearl tassels frame her hair, with a red stone at her forehead and pink pompoms on both sides.

Fine seams trace her smooth white porcelain cheek and jaw. Slim dark mechanical joints show along her neck above the pale inner collar. Gold flowers and pale blue borders decorate her jade-green silk robe. Red eye paint sweeps upward beside her crimson lips, and her expression stays calm and slightly wistful.

Beside her sits a red plastic stool. A second jade costume lies folded across its top. She keeps her gaze lowered toward the quiet dark space and waits for her stage partner. The folded robe stays ready, and we do not learn if that person arrives.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### Backstage intro and animated loop

On login or a theme switch, Omarchy plays `backgrounds/intros/01-jade-encore.mp4` (`2560x1440`, `24 fps`, `8.0 seconds`, `192` frames, `bt709`, no audio, `5.2 MB`). The scene starts in dim cool backstage shadow. Soft studio key light rises across the wall, porcelain face, enamel crown, jade robe, and red stool. She completes one calm blink and lands on the exact still wallpaper (`42.69 dB` final-frame PSNR).

The intro hands off to `backgrounds/loops/01-jade-encore.mp4` (`2560x1440`, `24 fps`, `6.0 seconds`, `144` frames, `bt709`, no audio, `4.4 MB`). She takes one slow breath, completes one quiet blink, and settles back to exact still pixels (`44.2 dB` start and `50.9 dB` restart PSNR). The dark left studio wall, red plastic stool, and folded jade costume stay locked to exact `01-jade-encore.jpeg` pixels. Both previews below run at `16 fps` (`768x432` WebP) to keep page size small. You can [turn the animated wallpaper off or on](#disable-or-enable-the-animated-wallpaper) with one command.

| Backstage lights-up intro (plays once) | Living-portrait loop (plays continuously) |
|---|---|
| <img src="screenshots/intro-preview.webp" width="400" alt="Jade Encore animated WebP preview (16 fps) of the 24 fps backstage lights-up intro"> | <img src="screenshots/loop-preview.webp" width="400" alt="Jade Encore animated WebP preview (16 fps) of the 24 fps living-portrait loop"> |

### Palette card

![Jade Encore palette card](screenshots/palette.png)

## Disable or enable the animated wallpaper

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a GeForce RTX 2080 Ti desktop, the card drew about 90 W with a loop and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

## Color palette

The canvas, bar, and selection wash follow the matte dark charcoal-teal studio wall (`#1C2527` to `#2D3839` raw wall samples). Body text follows her white porcelain face (`#EBE6DF` highlight, `#D6AE9F` shaded cheek). The primary accent follows the red plastic stool (`#951810` body, `#C02E24` lit rim).

The final terminal colors lift or shift several raw artwork pixels for WCAG 2.1 contrast and color-blind separation. They are not raw samples:

- Lacquer red (`#C02E24` / `#951810` stool) lifts to `#EA7260` for primary accent and ANSI red.
- Jade silk (`#5A8C78` / `#719F8F` robe and folded costume) lifts to `#7BC99C` for ANSI green.
- Dusty-pink pompom (`#E4A8B2` / `#C27F80`) shifts toward rose-orchid `#DC8CC2` for ANSI magenta.
- Powder-blue enamel filigree (`#7FAACA`) tunes to `#689EE0` for ANSI blue.
- Cool studio backdrop teal (`#2D3839`) lifts and cools to `#92E3EA` for ANSI cyan.
- Antique gold floral embroidery (`#C8B07C`) lifts to `#E6C476` for ANSI yellow.

Body text (`#E6E2D9`) reaches `12.83:1` and bright foreground (`#F4F1EA`) reaches `14.70:1` on the `#172022` canvas (`OKLCH L=0.236`). Both pass WCAG 2.1 AAA without glare. Selected text (`#F4F1EA`) reaches `9.26:1` on `#2E4347` (`1.59:1` against the canvas). On the `#101719` top bar, body text reaches `14.02:1` (AAA), the `#EA7260` lacquer accent reaches `6.11:1` (AA), and muted icons reach `6.02:1` (AA).

All six normal ANSI colors pass WCAG AA at `5.59:1` or higher (`red` is lowest), and muted text reaches `5.51:1` (AA). Minimum OKLCH hue separation across ANSI 1–6 is `45.1` degrees (`green` and `cyan`). Bright ANSI slots 9–14 reach `7.56:1` or higher (`bright_red` is lowest), while bright black (slot 8) matches muted ink at `5.51:1`.

Under full-strength Machado 2009 deuteranopia simulation, all 15 normal ANSI pairs stay at least `7.25` apart (`green` and `magenta`, OKLab distance times 100). All 15 bright pairs stay at least `7.85` apart (`bright_blue` and `bright_magenta`), and normal ANSI colors stay at least `7.74` from muted ink (`magenta`).

Under full-strength Machado 2009 protanopia simulation, two normal pairs, two bright pairs, and one muted comparison fall below the usual separation targets (OKLab distance times 100). Normal `blue` and `magenta` measure `4.54`, and normal `green` and `yellow` measure `5.69`. Bright `blue` and `magenta` measure `4.33`, and bright `green` and `yellow` measure `4.78`. Normal `magenta` against `muted` measures `5.76` (below the `6.0` reference).

### Surfaces, ink, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#172022` | `oklch(0.236 0.0135 212.8)` | `1.00:1` | `1.09:1` | Matte cyclorama wall (`#1C2527`) |
| `lighter_background` | Cards and tooltips | `#212D30` | `oklch(0.287 0.0172 214.7)` | `1.17:1` | `1.28:1` | Lit backdrop behind crown (`#273234`) |
| `dark_background` | Top bar and Chromium frame | `#101719` | `oklch(0.198 0.0113 217.1)` | `1.09:1` | `1.00:1` | Deep studio vignette (`#131A1B`) |
| `darker_background` | Tracks and recessed wells | `#0B1012` | `oklch(0.169 0.0089 224.1)` | `1.15:1` | `1.06:1` | Vignette corner shadow |
| `selection` | Selected text and menu rows | `#2E4347` | `oklch(0.367 0.0272 210.7)` | `1.59:1` | `1.73:1` | Mid-left studio wall wash (`#2D3839`), lifted |
| `selection_foreground` | Text on a selection | `#F4F1EA` | `oklch(0.959 0.0098 87.5)` | `14.70:1` | `16.07:1` | Hanging pearl tassel highlight |
| `foreground` | Body text | `#E6E2D9` | `oklch(0.913 0.0128 86.8)` | `12.83:1` | `14.02:1` | White porcelain cheek (`#EBE6DF`) |
| `bright_foreground` | Strong text | `#F4F1EA` | `oklch(0.959 0.0098 87.5)` | `14.70:1` | `16.07:1` | Porcelain forehead highlight |
| `light_foreground` | Secondary text | `#AEB8B6` | `oklch(0.774 0.0115 182.8)` | `8.16:1` | `8.92:1` | Pale inner collar shadow |
| `muted` | Comments and dim labels | `#86989B` | `oklch(0.666 0.0210 208.7)` | `5.51:1` | `6.02:1` | Silver filigree shadow, lifted |
| `accent` | Primary accent, focus, and cursor | `#EA7260` | `oklch(0.689 0.1522 30.2)` | `5.59:1` | `6.11:1` | Red plastic stool (`#C02E24`), lifted |
| active border, start | Focused window | `#EA7260` | `oklch(0.689 0.1522 30.2)` | `5.59:1` | `6.11:1` | Red plastic stool, lifted |
| active border, end | Focused window | `#7BC99C` | `oklch(0.773 0.1014 157.6)` | `8.43:1` | `9.22:1` | Jade silk robe (`#5A8C78`), lifted |
| inactive border | Other windows | `#2F3E41` | `oklch(0.352 0.0202 211.2)` | `1.49:1` | `1.63:1` | Mid cyclorama shadow (`#2D3839`) |

### Semantic and ANSI 16 colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Source note |
|---|---|---|---|---|---|---|
| `0` | Black | `#172022` | `oklch(0.236 0.0135 212.8)` | `1.00:1` | `1.09:1` | Main canvas (matches Omarchy Ghostty) |
| `1` | Red | `#EA7260` | `oklch(0.689 0.1522 30.2)` | `5.59:1` | `6.11:1` | Red stool (`#C02E24`), lifted for AA |
| `2` | Green | `#7BC99C` | `oklch(0.773 0.1014 157.6)` | `8.43:1` | `9.22:1` | Jade silk robe (`#5A8C78`), lifted for AA |
| `3` | Yellow | `#E6C476` | `oklch(0.833 0.1046 86.6)` | `9.89:1` | `10.81:1` | Gold floral embroidery (`#C8B07C`), lifted |
| `4` | Blue | `#689EE0` | `oklch(0.689 0.1136 254.1)` | `5.97:1` | `6.52:1` | Powder-blue enamel (`#7FAACA`), tuned |
| `5` | Magenta | `#DC8CC2` | `oklch(0.739 0.1185 339.9)` | `6.77:1` | `7.40:1` | Pink pompom (`#E4A8B2`), shifted to orchid |
| `6` | Cyan | `#92E3EA` | `oklch(0.866 0.0796 202.8)` | `11.37:1` | `12.43:1` | Backdrop slate-teal, lifted and cooled |
| `7` | White | `#E6E2D9` | `oklch(0.913 0.0128 86.8)` | `12.83:1` | `14.02:1` | Porcelain ink (matches Omarchy Ghostty) |
| `8` | Bright black | `#86989B` | `oklch(0.666 0.0210 208.7)` | `5.51:1` | `6.02:1` | Muted silver slate, lifted |
| `9` | Bright red | `#F59684` | `oklch(0.767 0.1182 31.5)` | `7.56:1` | `8.27:1` | Glossy stool rim (`#D95645`), lifted |
| `10` | Bright green | `#A4E0BA` | `oklch(0.855 0.0809 156.5)` | `11.02:1` | `12.04:1` | Lit jade silk fold (`#74A892`), lifted |
| `11` | Bright yellow | `#F5DC9A` | `oklch(0.900 0.0882 89.6)` | `12.31:1` | `13.45:1` | Bright gold embroidery highlight |
| `12` | Bright blue | `#86B4EC` | `oklch(0.758 0.0949 253.8)` | `7.70:1` | `8.42:1` | Bright enamel filigree glint |
| `13` | Bright magenta | `#E6A0CE` | `oklch(0.787 0.1015 340.1)` | `8.12:1` | `8.88:1` | Bright pompom highlight, tuned |
| `14` | Bright cyan | `#B8F2F6` | `oklch(0.923 0.0587 201.5)` | `13.48:1` | `14.73:1` | Pale enamel silver-cyan glint |
| `15` | Bright white | `#F4F1EA` | `oklch(0.959 0.0098 87.5)` | `14.70:1` | `16.07:1` | White pearl highlight |
| `orange` | Orange | `#E29560` | `oklch(0.736 0.1158 54.4)` | `6.87:1` | `7.51:1` | Warm lacquer highlight, tuned |
| `brown` | Brown | `#B89474` | `oklch(0.692 0.0621 63.2)` | `5.94:1` | `6.50:1` | Muted antique gold thread |

## What this theme includes

Jade Encore works completely from `colors.toml` and `shell.toml`. Omarchy generates app configs from `colors.toml` and reads hand-authored `shell.toml` for Omarchy Shell surfaces. This repository contains no executable root configs and no scripts.

The two install paths place different file sets on disk:

- Name-based Marketplace checkout copies files that match the registry's allowed endings across all folders (`*.toml`, `README.md`, `LICENSE`, images, videos, and `*.txt`). That installs 16 of the 22 repository files (`colors.toml`, `shell.toml`, `backgrounds/`, `preview.png`, `screenshots/`, `extras/fastfetch/logo*.txt`, `README.md`, and `LICENSE`) and omits `btop.theme`, `chromium.theme`, `extras/ghostty/jade-encore`, and `*.jsonc`.
- Direct Git URL install (`omarchy theme install <url>`) clones all 22 repository files into `~/.config/omarchy/themes/jade-encore`, with `btop.theme`, `chromium.theme`, and the data-only `extras/` folder.

All helper scripts and theme-set hooks live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). Those scripts download any missing extra files from GitHub after a Marketplace checkout.

| Path | Content |
|---|---|
| `colors.toml` | Core dark palette for Omarchy 4.6 |
| `shell.toml` | Hand-authored Omarchy Shell bar, launcher, menu, notification, tooltip, polkit, and lock colors |
| `btop.theme` | Matching slate-teal, jade, antique gold, and lacquer-red gradients for btop |
| `chromium.theme` | Browser frame color (`16,23,25`) matching `dark_background` |
| `backgrounds/01-jade-encore.jpeg` | Original wallpaper (`2720x1530`, sRGB, preserved without recompression) |
| `backgrounds/intros/01-jade-encore.mp4` | Backstage lights-up intro, `2560x1440`, `24 fps`, `8.0 s`, `bt709`, no audio, `5.2 MB` |
| `backgrounds/loops/01-jade-encore.mp4` | Living-portrait loop, `2560x1440`, `24 fps`, `6.0 s`, `bt709`, no audio, `4.4 MB` |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/jade-encore` | Standalone Ghostty 16-color theme with 1:1 parity to `colors.toml` |
| `extras/fastfetch/` | Full (`86x27`) and compact (`61x18`) pixel-art Fastfetch layouts (data files only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, `16 fps` WebP intro and loop previews, and palette card |

## Install

### Omarchy Linux 4.6

On Omarchy 4.6, install directly from Git with the full repository URL:

```bash
omarchy theme install https://github.com/hexawulf/omarchy-jade-encore-theme
```

You can also open **Install > Style > Theme** in the Omarchy menu and paste the same URL. Omarchy clones the repository into `~/.config/omarchy/themes/jade-encore` and applies the theme right away. To activate it later, run `omarchy theme set jade-encore`.

On systems with name-based Marketplace browsing, select **Jade Encore** in the [Omarchy Theme Marketplace](https://themes.omarchy.org/).

### Extras

Clone the helper scripts repository first:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

Each install script supports `--dry-run` so you can check its actions before it edits any file.

#### Ghostty theme

Install the standalone Ghostty theme and theme-set hook:

```bash
./ghostty-theme.sh install jade-encore --dry-run
./ghostty-theme.sh install jade-encore
```

To use the Ghostty theme without Omarchy, clone this repository and copy `extras/ghostty/jade-encore` to `~/.config/ghostty/themes/jade-encore`:

```bash
git clone https://github.com/hexawulf/omarchy-jade-encore-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-jade-encore-theme/extras/ghostty/jade-encore ~/.config/ghostty/themes/jade-encore
```

Then add `theme = jade-encore` to `~/.config/ghostty/config`.

#### Fastfetch layout

The custom Fastfetch layout draws the opera android bust with enamel crown, pink pompoms, pearl tassels, mechanical neck, and jade collar in 36x32 pixel art. It needs a Nerd Font and a true-color terminal.

```bash
./fastfetch-theme.sh install jade-encore --dry-run
./fastfetch-theme.sh install jade-encore
```

For smaller terminals (`61` columns by `18` rows with a 28-column cropped sprite), add `--compact`:

```bash
./fastfetch-theme.sh install jade-encore --compact
```

The script saves your existing layout as `default.jsonc` and restores it when you switch to another theme.

#### Intro and animated loop

Omarchy plays `backgrounds/intros/01-jade-encore.mp4` on login and theme switches, then hands off to `backgrounds/loops/01-jade-encore.mp4`. You do not need an install step. To disable all Omarchy intros, run `omarchy theme bg intro disable`. To disable animated loops, run `./loop.sh off`.

To render a zoom-only fallback intro instead, run `./render-intro.sh jade-encore`.

#### Remove the extras

```bash
./ghostty-theme.sh uninstall jade-encore
./fastfetch-theme.sh uninstall jade-encore
```

## Credits and license

Artwork: `Jade Encore / 空凳候場` (`backgrounds/01-jade-encore.jpeg`, `2720x1530`, preserved without recompression from the source JPEG). Google Veo 3.1 generated the 1080p motion drafts for the backstage intro and portrait loop. Local scripts enlarged both clips to `2560x1440` with Lanczos scaling and composited static areas against exact wallpaper pixels.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org), [Ghostty](https://ghostty.org), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch). Licensed under the [MIT License](LICENSE).
