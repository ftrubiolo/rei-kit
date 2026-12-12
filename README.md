# rei-kit

Personal style guide, favorite fonts, design tokens, and shared UI patterns for personal projects and apps.

## Structure

```text
rei-kit/
├── SKILL.md            # Core taste, favorite fonts, and agent entry point
├── README.md           # This file
├── tokens/
│   ├── tokens.json     # Stack-agnostic design tokens
│   └── tokens.css      # CSS custom properties (also powers index.html)
├── patterns/
│   ├── IDENTITY.md     # 2-katakana naming convention & two-panel icon spec
│   └── ANDROID.md      # Shared Android UI patterns (top bar, navbar, settings, …)
├── index.html          # Zero-dependency visual specimen (served via GitHub Pages)
└── inbox.md            # Scratchpad for ideas, fonts, and references to promote later
```

## Skill Link

This repo doubles as an agent skill via symlink:

```bash
ln -s ~/Projects/rei-kit ~/.agents/skills/rei-kit
```

## Preview

Open `index.html` locally in a browser (or view it on GitHub Pages at `https://ftrubiolo.github.io/rei-kit/`) to inspect changes made to `tokens/tokens.css`.
