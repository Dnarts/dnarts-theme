# Dnarts Theme for Obsidian

**Built-in Hebrew fonts & live Hebrew scaling (`0.5`–`1.5`)** in a minimalist Swiss / Bauhaus Obsidian theme — complete with **6 color palettes** (12 Light/Dark combinations), **3 typography presets**, and **Obsidian Canvas support**.

Control every option directly from the status bar and settings with the companion plugin **[Dnarts Theme Control](https://community.obsidian.md/plugins/dnarts-theme-control)** (or via [Style Settings](https://github.com/mgmeyers/obsidian-style-settings)).

![Dnarts Theme — Light (Braun) & Dark (Bauhaus)](screenshot.png)

<details>
<summary>Full Light & Dark Previews</summary>

![Dnarts Theme — Light Mode (Braun)](screenshot-light.png)
![Dnarts Theme — Dark Mode (Bauhaus)](screenshot-dark.png)

</details>

## Features

- **Independent Hebrew Font Selector & Live Scale (`0.5` – `1.5`)**
  - Pick **Auto**, **Open Sans**, **Heebo**, or **IBM Plex Sans Hebrew** independently of your main typography preset in Style Settings.
  - Self-contained embedded `@font-face` subsets with `size-adjust` — scales **only** Hebrew glyphs (`U+0590–05FF`) across Live Preview, Reading Mode, Canvas, tables, and headings, without needing `[lang="he"]` or JavaScript. Works fully offline on desktop and mobile.
  - Default scale is `1.1` (`110%`).
- **6 Color Palettes (Light & Dark modes = 12 combinations)**
  - `01 · Bauhaus (Dark) / Braun (Light)` *(default)*
  - `02 · Braun (Dark) / Bauhaus (Light)`
  - `03 · Mono (Swiss Monochrome)`
  - `04 · Blueprint (Isotype Atlas)`
  - `05 · Cream (Archival Ivory)`
  - `06 · Coffee (Espresso & Terracotta)`
- **3 Typography Modes**
  - `Aa Grotesk` *(default — embedded **Open Sans** for Hebrew)*
  - `Aa Open Sans Flex` *(embedded **Heebo** for Hebrew)*
  - `01 Mono` *(embedded **Heebo** for Hebrew; **IBM Plex Sans Hebrew** for code blocks)*
- **Swiss Geometry & Reading Controls**
  - Sharp corners (`0px`) by default, toggleable to rounded corners.
  - Optional hide toggle for heading underlines (`inline-title`, `H1`, `H2`).
  - Reading line width slider (`600–1100px`).
  - Lighter heading weights (with softer anti-halation weights in Dark mode).
- **Obsidian Canvas & High-Contrast UI**
  - Full Canvas palette and font support.
  - High-contrast warning/delete buttons, menus, notices, and modals.

## Installation

1. Download `manifest.json` and `theme.css` into your vault's `.obsidian/themes/Dnarts/` folder.
2. In Obsidian: **Settings → Appearance → Themes → Dnarts**.
3. Install **[Dnarts Theme Control](https://community.obsidian.md/plugins/dnarts-theme-control)** (recommended — includes a status bar text-only brightness slider `30%–100%`, quick palette menu, HTML viewer & Agent Client sync) or **Style Settings**.
