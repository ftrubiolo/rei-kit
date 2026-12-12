---
name: rei-kit
description: Personal style guide, Graphite & Rose Paper palettes, favorite fonts, and shared Android/UI patterns for rei's personal apps. Apply when explicitly requested ("rei-kit", "my style/theme/fonts/Android patterns"), when starting a new personal app or tool with no existing design system, or when extending an app already using rei-kit. Do NOT apply to work/client/team repos, open-source contributions, projects with an existing design system, or non-UI edits.
---

# rei-kit

Personal design language, favorite fonts, tokens, and shared app patterns for `rei`'s projects.

## When to Apply

**Apply `rei-kit` when:**
- **Explicitly requested:** The user mentions `rei-kit`, *"my style"*, *"my theme"*, *"my fonts"*, or *"my Android patterns"*.
- **New personal apps or tools (from scratch):** Starting a brand-new personal Android, web, or desktop project with no existing theme or design system.
- **Apps already on `rei-kit`:** Adding screens, settings, navigation, or polish to a personal app that already follows `rei-kit` conventions.
- **Selectively when helpful:** It is fine to apply only the relevant slice (for example, only `tokens` for a small tool, or only [patterns/ANDROID.md](patterns/ANDROID.md) chrome while keeping a project-specific accent).

**Do NOT apply `rei-kit` when:**
- **Work, client, or team repos:** Employer/client codebases, shared team apps, or third-party open-source contributions (unless explicitly asked).
- **Projects with an existing design system or distinct aesthetic:** Never silently override an established palette, font stack, or theme (e.g., a domain-themed project, portfolio, or repo with its own design tokens).
- **Unrelated edits:** Bug fixes, refactors, scripts, or backend tasks where visual styling is out of scope.
- **Pure logic prototypes / quick repros:** Skip custom fonts and full theming when only testing state or behavior.

**When unsure:** Follow the repo's existing style first. For a brand-new UI with no style yet where it's unclear if it's a personal project, ask briefly before applying `rei-kit`.

## Index

- **Tokens:** [tokens/tokens.json](tokens/tokens.json) (source of truth) · [tokens/tokens.css](tokens/tokens.css) (CSS variables)
- **Visual Specimen:** [index.html](index.html) (open in a browser or via GitHub Pages to inspect colors, fonts, and basic controls)
- **Platform & Identity Patterns:**
  - [patterns/IDENTITY.md](patterns/IDENTITY.md) — 2-katakana app naming convention and geometric two-panel icon spec (following Koma & Kiro)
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
- **Corners & elevation:** Flat `0dp` elevation with crisp `1dp`/`1px` hairline borders.
  - **Soft (default):** Soft rounded corners (`6 / 10 / 12–14 / 16` + `999` pills) for apps and everyday tools.
  - **Sharp option (`[data-corners="sharp"]`):** Crisp editorial/technical corners (`1px` micro tracks/indicators, `2px` buttons/badges/inputs, `3px` cards/frames) for portfolios, editorial sites, and instrument-style interfaces.
- **Motion:** Fast, unobtrusive micro-transitions (`90–180ms` color fades, crossfades, subtle hover lifts); no sluggish bounces or heavy ripples.
- **Icons:** Rounded icon sets (`Icons.Rounded.*` / clean rounded-cap strokes).
- **Avoid:** Muddy brown dark surfaces, heavy yellow parchment lights, drop-shadow soup, bare full-screen loading spinners when a skeleton works.

## Favorite Fonts

- **UI & Display (Sans):** `Instrument Sans` — single-family sans for both headings (`600–700`, tight tracking `-0.02em` to `-0.025em`) and body/UI copy (`system-ui, -apple-system, sans-serif` fallback).
- **Monospace:** `JetBrains Mono` (`JetBrainsMono Nerd Font` on Linux/Omarchy) — code, terminals, badges, and tabular numbers.
- **Japanese (Primary / UI):** `Zen Kaku Gothic New` — pairs directly after `Instrument Sans` in UI and display font stacks.
- **Japanese (Alternative / Editorial):** `Zen Old Mincho` — optional literary/editorial Japanese accent for reading views or stylized headings.

## How to Use

1. Read this file and [tokens/tokens.json](tokens/tokens.json) for baseline colors, typography, spacing, and radii.
2. Check the matching guide in `patterns/` ([patterns/IDENTITY.md](patterns/IDENTITY.md) for naming/icons, [patterns/ANDROID.md](patterns/ANDROID.md) for Android chrome & screens) before building new apps or shared UI.
3. Prefer copying or adapting tokens into the target project rather than introducing heavy cross-project dependencies.
