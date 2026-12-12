---
name: rei-kit
description: Personal style guide, favorite fonts, design tokens, and shared UI patterns for rei's personal projects and apps. Use when designing, styling, or building personal apps, or when the user asks to apply rei-kit or their personal style.
---

# rei-kit

Personal design language, favorite fonts, tokens, and shared app patterns for `rei`'s projects.

## Index

- **Tokens:** [tokens/tokens.json](tokens/tokens.json) (source of truth) · [tokens/tokens.css](tokens/tokens.css) (CSS variables)
- **Visual Specimen:** [index.html](index.html) (open in a browser or via GitHub Pages to inspect colors, fonts, and basic controls)
- **Platform Patterns:**
  - [patterns/ANDROID.md](patterns/ANDROID.md) — shared Android UI elements (top bar, navbar, settings view, conventions)
- **Scratchpad:** [inbox.md](inbox.md) — uncurated fonts, palettes, and ideas not yet promoted into the kit

## Theme Palette

- **Dark (`Graphite`):** Neutral crisp charcoal (`#1b1c1f`) lifted off pitch black with zero brown cast, paired with warm Gruvbox cream (`#f0e4c8`) and vibrant high-contrast Gruvbox accents (`#68a8a3` teal primary).
- **Light (`Rose Paper`):** Airy Rosé Pine Dawn paper (`#faf4ed`) with soft warm-stone surfaces (`#f3ece5` / `#e8e0d8`), plum-slate ink (`#433e59`), and lighter, luminous Gruvbox-inspired accents (`#51939e` pine-teal primary).
- See [tokens/tokens.json](tokens/tokens.json) and [tokens/tokens.css](tokens/tokens.css) for exact hex values.

## Taste & Principles

- **Overall feel:** High-contrast Gruvbox character without muddy brown dark surfaces or heavy yellow light parchment; quiet, crafted personal tools.
- **Default theme:** Follow system dark/light mode using **Graphite** (dark) and **Rose Paper** (light). In multi-theme apps, list it first as `{AppName}` (never `"Rei"`).
- **Density & spacing:** Clean, comfortable density on a `4px`/`4dp` grid (`14–16dp` outer margins, `12–14dp` section gaps).
- **Corners & elevation:** Flat `0dp` elevation with crisp `1dp`/`1px` hairline borders; soft rounded corners (`6 / 10 / 12–14 / 16` + `999` pills).
- **Motion:** Fast, unobtrusive micro-transitions (`90–180ms` color fades, crossfades, subtle hover lifts); no sluggish bounces or heavy ripples.
- **Icons:** Rounded icon sets (`Icons.Rounded.*` / clean rounded-cap strokes).
- **Avoid:** Muddy brown dark surfaces, heavy yellow parchment lights, drop-shadow soup, bare full-screen loading spinners when a skeleton works.

## Favorite Fonts

- **UI / Sans:** `Instrument Sans` — default for body copy, controls, and app UI (`system-ui, -apple-system, sans-serif` fallback).
- **Display / Editorial:** `Fraunces` — warm soft-serif voice for hero titles, editorial headings, and reading views (keep UI chrome in `Instrument Sans`).
- **Monospace:** `JetBrains Mono` (`JetBrainsMono Nerd Font` on Linux/Omarchy) — code, terminals, badges, and tabular numbers.
- **Japanese (Primary / UI):** `Zen Kaku Gothic New` — pairs directly after `Instrument Sans` in UI font stacks.
- **Japanese (Alternative / Editorial):** `Zen Old Mincho` — pairs with `Fraunces` for literary, reading, or display Japanese text.

## How to Use

1. Read this file and [tokens/tokens.json](tokens/tokens.json) for baseline colors, typography, spacing, and radii.
2. Check the matching platform guide in `patterns/` (for example, [patterns/ANDROID.md](patterns/ANDROID.md)) before building shared screens or chrome.
3. Prefer copying or adapting tokens into the target project rather than introducing heavy cross-project dependencies.
