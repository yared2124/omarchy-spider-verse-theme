# Omarchy Spider Verse Theme

<p align="center">
  <img src="https://img.shields.io/badge/Omarchy-Theme-f23d4c?style=for-the-badge" alt="Omarchy Theme" />
  <img src="https://img.shields.io/badge/Mode-Dark-0d111a?style=for-the-badge" alt="Dark Mode" />
  <img src="https://img.shields.io/badge/Contrast-WCAG%20AAA-3cd18a?style=for-the-badge" alt="WCAG AAA Contrast" />
  <img src="https://img.shields.io/badge/Wallpapers-4%20Animated%20(Intros%20%2B%20Loops)-4d94ff?style=for-the-badge" alt="4 Battery-Friendly Animated Wallpapers" />
  <a href="https://github.com/yared2124/omarchy-spider-verse-theme/stargazers"><img src="https://img.shields.io/github/stars/yared2124/omarchy-spider-verse-theme?style=for-the-badge&color=f5c451" alt="GitHub Stars" /></a>
</p>

A high-contrast, dark-and-light **3D Spider-Man** theme crafted for [Omarchy](https://omarchy.org). Built around deep midnight-slate shadows, crisp moonlit typography, bold Spider-Man crimson accents, electric cobalt blues, and a curated collection of 3D wallpapers.

![Omarchy Spider Verse Desktop Preview](preview.png)

---

## Overview

**Spider Verse** pairs dramatic 3D dark-and-light contrast with everyday terminal and editor ergonomics. Rather than shipping fragile app-specific overrides, the theme defines a carefully balanced, WCAG-verified `colors.toml` palette so Omarchy automatically generates consistent colors across your entire desktop environment.

### Key Features

- **Dramatic Dark/Light Contrast** — Deep midnight-navy backgrounds (`#0d111a`) keep focus sharp while moonlit foreground text (`#e6edf7`) delivers over **16:1** contrast for effortless long-session readability.
- **Iconic Spider-Man Palette** — Vivid crimson accents (`#f23d4c`) and electric cobalt blues (`#4d94ff`) paired with luminous cyan, gold, emerald, and Spider-Verse violet syntax highlights.
- **Full Omarchy Integration** — Automatically themes Hyprland borders, the top bar and shell, terminals (Alacritty, Ghostty, Kitty, Foot), Neovim, VS Code, `btop`, boot splash, lock/login screen, and keyboard backlight via Omarchy's template system.
- **Battery-Friendly 3D Animation (`0%` Idle CPU)** — Uses Omarchy's native `still` + `intros/` + `loops/` architecture (`owe`): Spider-Man animates automatically every time the theme starts or boots (`intros/*.mp4`), loops smoothly on an empty desktop (`loops/*.mp4`, lightweight 20 fps H.264 Main for VA-API hardware decode), and immediately parks to the exact matching still frame (`0.0%` CPU) while you work in windows.
- **4 Curated Animated 3D Web Wallpapers** — Every wallpaper includes a lightweight startup intro (~500–600 KB) and seamless 20 fps empty-desktop loop (~900 KB–1.1 MB), each with its own unique spider-web animation (3D wrist-to-screen web shot, electric-cyan Iron Spider corner webs, 3D perspective-tilted lightning-charged storm web with foreground rain-silk parallax, and behind-the-emblem spiral web weaving with crimson-gold shockwave).
- **Safe & Lightweight** — Ships only `colors.toml`, wallpapers, preview, and documentation—zero executable scripts or overrides.

---

## Installation

### Recommended (Omarchy CLI)

Install directly using Omarchy's built-in theme installer:

```bash
omarchy theme install https://github.com/yared2124/omarchy-spider-verse-theme.git
```

Activate the theme:

```bash
omarchy theme set "Spider Verse"
```

### Manual Installation

Clone the repository into your Omarchy themes directory:

```bash
git clone https://github.com/yared2124/omarchy-spider-verse-theme.git ~/.config/omarchy/themes/spider-verse
omarchy theme set "Spider Verse"
```

### Updating

To pull the latest palette or wallpaper updates:

```bash
omarchy theme update
```

### Cycling Wallpapers

Switch between the 4 bundled 3D wallpapers at any time with:

- **Shortcut:** `Super + Ctrl + Space`

---

## Color Palette

All colors are defined in [`colors.toml`](colors.toml) and validated with `omarchy agent look theme` for contrast and completeness.

### Base & UI Surfaces

| Role | Key | Hex | Purpose |
| :--- | :--- | :--- | :--- |
| Accent | `accent` | `#f23d4c` | Focused window borders, active workspace, primary highlights |
| Selection | `selection` | `#233252` | Text selection & highlighted rows |
| Muted | `muted` | `#4d5e80` | Subtle borders, inactive indicators, UI dividers |
| Background | `background` | `#0d111a` | Primary window & terminal canvas |
| Dark Background | `dark_background` | `#080b12` | Recessed panels & sidebars |
| Darker Background | `darker_background` | `#05070c` | Deepest shadow surfaces |
| Lighter Background | `lighter_background` | `#172033` | Elevated cards, popups & hover states |
| Foreground | `foreground` | `#e6edf7` | Primary body & code text (~16.5:1 contrast) |
| Dark Foreground | `dark_foreground` | `#7d8fb3` | Comments, metadata & secondary labels |
| Light Foreground | `light_foreground` | `#f2f6fc` | Emphasized headings & active labels |
| Bright Foreground | `bright_foreground` | `#ffffff` | Pure spider-eye white highlights |
| Splash Accent | `splash_accent` | `#f23d4c` | Boot splash accent glow |
| Splash Foreground | `splash_foreground` | `#e6edf7` | Boot splash text & icons |

### Terminal & Syntax Colors

| Color | Normal Key | Normal Hex | Bright Key | Bright Hex |
| :--- | :--- | :--- | :--- | :--- |
| Red | `red` | `#f23d4c` | `bright_red` | `#ff5c6a` |
| Yellow | `yellow` | `#f5c451` | `bright_yellow` | `#ffdb70` |
| Green | `green` | `#3cd18a` | `bright_green` | `#63eba8` |
| Cyan | `cyan` | `#38d6f5` | `bright_cyan` | `#70e6ff` |
| Blue | `blue` | `#4d94ff` | `bright_blue` | `#75afff` |
| Magenta | `magenta` | `#c270ff` | `bright_magenta` | `#d799ff` |
| Orange | `orange` | `#ff7847` | — | — |
| Brown | `brown` | `#a6644c` | — | — |

---

## Wallpaper Gallery

When the theme starts or boots, Omarchy automatically plays the matching **startup intro** (`backgrounds/intros/*.mp4`), loops smoothly (`backgrounds/loops/*.mp4`, 20 fps H.264 Main) when viewing an empty desktop, and hands off to the matching still (`0.0%` CPU) whenever windows are open to preserve battery life.

| Preview | File | Resolution / Media | Style |
| :---: | :--- | :--- | :--- |
| <img src="backgrounds/1-rooftop-3d.jpg" width="260" alt="Rooftop 3D" /> | `1-rooftop-3d.jpg` | `3840x2160` + 20 fps Intro (597 KB) & Loop (914 KB) | **Default (Animated):** 4K 3D CGI Classic Spider-Man shooting a 3D web from his wrist straight onto the screen, plus wind-rippling rooftop webs and drifting embers |
| <img src="backgrounds/2-spider-man-live.jpg" width="260" alt="Spider-Man Live 3D" /> | `2-spider-man-live.jpg` | `1920x1080` + 20 fps Intro (504 KB) & Loop (1.1 MB) | **Animated:** Iron Spider with glowing cyan eyes, continuous motion, and pulsing electric-cyan corner tech-webs |
| <img src="backgrounds/3-crimson-rain-3d.jpg" width="260" alt="Crimson Rain 3D" /> | `3-crimson-rain-3d.jpg` | `1920x1080` + 20 fps Intro (580 KB) & Loop (1.1 MB) | **Animated:** Dark-and-light backlit crimson 3D Spider-Man with a true 3D perspective-tilted storm web, jagged crimson lightning arcing along the silk, and foreground rain-silk parallax |
| <img src="backgrounds/4-emblem-3d-light.jpg" width="260" alt="Emblem 3D Light" /> | `4-emblem-3d-light.jpg` | `2560x1440` + 20 fps Intro (555 KB) & Loop (933 KB) | **Animated:** Sculpted 3D metallic crimson spider emblem with behind-the-emblem spiral web weaving and radial crimson-gold energy shockwave |

---

## Repository Structure

```text
omarchy-spider-verse-theme/
├── backgrounds/
│   ├── intros/
│   │   ├── 1-rooftop-3d.mp4
│   │   ├── 2-spider-man-live.mp4
│   │   ├── 3-crimson-rain-3d.mp4
│   │   └── 4-emblem-3d-light.mp4
│   ├── loops/
│   │   ├── 1-rooftop-3d.mp4
│   │   ├── 2-spider-man-live.mp4
│   │   ├── 3-crimson-rain-3d.mp4
│   │   └── 4-emblem-3d-light.mp4
│   ├── 1-rooftop-3d.jpg
│   ├── 2-spider-man-live.jpg
│   ├── 3-crimson-rain-3d.jpg
│   └── 4-emblem-3d-light.jpg
├── colors.toml
├── preview.png
└── README.md
```

---

## Customization & Development

Want to tweak colors or test your own wallpapers?

1. Edit [`colors.toml`](colors.toml) or add `>= 1920x1080` landscape images to `backgrounds/` following the `N-<name>.jpg` naming order.
2. Validate palette keys, contrast ratios, and wallpaper dimensions with Omarchy's built-in checker:

   ```bash
   omarchy agent look theme ~/.config/omarchy/themes/spider-verse
   ```

3. Re-apply the theme to regenerate all application configs:

   ```bash
   omarchy theme set "Spider Verse"
   ```

---

## Show Your Support

If you enjoy **Omarchy Spider Verse Theme**, please consider giving this repository a **Star** ⭐ on GitHub — it helps more Omarchy users discover the theme!

---

## Disclaimer & Credits

- Built for [Omarchy](https://omarchy.org).
- Wallpapers curated from [Wallhaven](https://wallhaven.cc).
- *Spider-Man* and *Spider-Verse* are trademarks of Marvel Characters, Inc. and Sony Pictures. This is an unofficial, fan-made desktop theme shared for personal customization.
