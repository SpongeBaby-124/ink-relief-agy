<div align="center">

<img src="./assets/logo.svg" width="84" height="84" alt="Ink Relief Vermilion Seal" />

# Ink Relief · 墨岚浮山 (Google Antigravity)

**Stark Black-and-White 3D Chinese Ink-Wash × 24-Frame Hand-Painted Ink Cranes × Song-Style Stationery**

[简体中文](./README.md) | English · **Sister Repo (DeepSeek Harness Frosted-Glass Edition)**: [`SpongeBaby-124/ink-relief-dsh`](https://github.com/SpongeBaby-124/ink-relief-dsh)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-B22E28.svg)](./LICENSE)
[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-Theme%20Plugin-14171A.svg)](https://antigravity.google/docs/themes)
[![WCAG AA](https://img.shields.io/badge/Contrast-WCAG%20AA%20Passed-1F6347.svg)](#)

</div>

---

## Live Previews

### Home View
Sculpted 3D monochrome peaks, a hand-painted vermilion sun, and three staggered 24-frame ink cranes gliding across the pale rice-paper sky:

<div align="center">
  <img src="https://github.com/SpongeBaby-124/ink-relief-agy/releases/download/media/agy-home-preview.jpg" alt="Ink Relief Antigravity Home View" width="100%" />
</div>

### Chat View
A lone straw-hat traveler standing on the left ink cliff, an ancient pine tucked neatly outside the reading column, four distant flying cranes, and a 60%-opacity translucent composer over delicate Song-style orchid & plum stationery:

<div align="center">
  <img src="https://github.com/SpongeBaby-124/ink-relief-agy/releases/download/media/agy-chat-preview.jpg" alt="Ink Relief Antigravity Chat View" width="100%" />
</div>

### 24-Frame Hand-Painted Ink Cranes Animation
12 monochrome sumi-e keyframes aligned by head/beak template matching and 2× interpolated via OpenCV DIS optical flow into a **24-frame transparent WebP sprite strip**, driven purely with CSS animations inside secure SVG wallpapers (script-free, `prefers-reduced-motion` aware):

<div align="center">
  <img src="https://github.com/SpongeBaby-124/ink-relief-agy/releases/download/media/ink-cranes-24fps.gif" alt="24-Frame Flying Ink Cranes" width="84%" />
</div>

---

## Highlights

- **Stark Monochrome Contrast & 3D Sculpted Ink**: Crisp cold rice-paper canvas (`#FBFCF7`) paired with deep charcoal cliffs and rich Hui-ink typography (`#101214` / `#14171A`), achieving `18.21:1` primary contrast (WCAG AAA/AA compliant).
- **Three-Layer Responsive Wallpaper Architecture**: `home`, `chat`, and `chatColumn` work together so conversation prose stays cleanly inside the uncluttered center sky at every window width and side-panel layout.
- **24-Frame Pure-CSS Animated SVGs**: Both `ink-relief-home.svg` and `ink-mist-drift.svg` stay well under the `512 KiB` limit and pass strict `agy plugin validate --strict` verification with zero findings.
- **Traditional Mineral-Pigment Syntax Palette**: All 18 Prism syntax tokens draw from classic Chinese painting pigments (azurite, malachite, ochre, cinnabar) and pass WCAG AA readability checks.

---

## Installation

> Requires **Google Antigravity App `v2.42.0+`**.

### Option 1: Install via Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/SpongeBaby-124/ink-relief-agy
```

### Option 2: Manual Installation

Clone this repository (or unpack the `.zip` from [Releases](https://github.com/SpongeBaby-124/ink-relief-agy/releases)) into your global plugins folder:

- **Windows**: `%USERPROFILE%\.gemini\config\plugins\ink-relief\`
- **macOS / Linux**: `~/.gemini/config/plugins/ink-relief/`

### Applying the Theme

1. Open Google Antigravity → **Plugins > Installed** → select **Ink Relief · 墨岚浮山** → click **Apply** under **Themes** (you can switch or revert to `Default` anytime under **Settings > Appearance > Preset**).
2. For the cleanest ink-wash presentation, consider disabling **Settings > Appearance > Seasonal touches**.

---

## Sister Edition (DeepSeek Harness)

Also using **DeepSeek Harness (DSH)**? Check out the companion edition featuring **true Gaussian frosted-glass menus & sidebars, an auto-hiding top bar, dark mode adaptation, and a live vermilion seal tuner**:

- Repository: [`SpongeBaby-124/ink-relief-dsh`](https://github.com/SpongeBaby-124/ink-relief-dsh)
- Install via CLI: `dsh plugin --profile web add ink-relief-dsh`

---

## License & Art Attribution

- Configuration and code are released under [MITNC-1.0](./LICENSE) (`MIT + NO CLAUDE License`, `LicenseRef-MITNC-1.0`).
- The 3D ink-wash landscapes, crane keyframes, and Song-style stationery artwork are AI-assisted illustrations post-processed with manual composition cleanup, pixel-level alpha matting, template registration, and OpenCV DIS optical-flow interpolation.
