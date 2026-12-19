# Dnarts Theme for Obsidian

A minimalist Swiss / Bauhaus multi-palette theme for Obsidian with **6 color palettes** (12 Light/Dark combinations), **3 typography presets**, **Obsidian Canvas support**, and **live embedded Hebrew font scaling** via the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin.

![Dnarts Theme — Light (Braun) & Dark (Bauhaus)](screenshot.png)

<details>
<summary>Full Light & Dark Previews</summary>

![Dnarts Theme — Light Mode (Braun)](screenshot-light.png)
![Dnarts Theme — Dark Mode (Bauhaus)](screenshot-dark.png)

</details>

## Features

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
- **Independent Hebrew Font Selector & Live Scale (`0.5` – `1.5`)**
  - Pick **Auto**, **Open Sans**, **Heebo**, or **IBM Plex Sans Hebrew** independently of your main typography preset in Style Settings.
  - Self-contained `@font-face` subsets with `size-adjust` — scales **only** Hebrew glyphs (`U+0590–05FF`) across Live Preview, Reading Mode, Canvas, tables, and headings, without needing `[lang="he"]` or JavaScript.
  - Default is `1.2` (~RU/EN caps height).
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
3. Install and enable **Style Settings** to switch palettes, typography modes, corners, heading underlines, line width, and Hebrew font scale.
