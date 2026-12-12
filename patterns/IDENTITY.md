# Naming & Icon Identity

Shared naming convention and geometric two-panel katakana icon system for personal apps, modeled after **Koma (`コマ`)** and **Kiro (`キロ`)**.

## 1. App Naming

Personal apps use a short, memorable **2-mora (2-katakana)** Japanese word tied subtly to the app's domain:

| App | Katakana | Root / Meaning | Domain | Package / Slug |
| --- | --- | --- | --- | --- |
| **Koma** | コマ | 駒 / コマ (manga panel, animation frame) | Anime & Manga | `koma` |
| **Kiro** | キロ | 記録 *kiroku* (record/log) · kilo | Workout & Progress | `com.ftrubiolo.kiro` |

### Guidelines for New Names

1. **Exactly 2 katakana characters** — maps 1-to-1 onto the two-panel icon (1st kana top-left, 2nd kana bottom-right).
2. **Short romanization** — ideally 4 letters (`CV-CV`), easy to pronounce and type, Title Case in UI (`Koma`, `Kiro`) and lowercase for repos/slugs/packages (`com.ftrubiolo.<slug>`).
3. **Subtle domain tie-in** — grounded in a Japanese concept related to what the app does rather than generic English utility names.
4. **Quiet tagline format** — `"AppName · Short Domain"` for Settings footers and READMEs (e.g., `"Koma · Anime & Manga"`, `"Kiro · Workout & Progress"`).
5. **Default theme label** — name the default `rei-kit` theme entry `{AppName}` (never `"Rei"`).

## 2. Two-Panel Katakana Mark

Every app icon is built on the same **`64×64` geometric grid** using stroked vector paths with rounded caps and joins (`round` / `round`)—never rasterized system fonts.

### Canonical Geometry (`viewBox="0 0 64 64"`)

1. **Top-left panel (1st katakana)**
   - Rounded square: origin `(7, 7)`, size `26×26` (`7..33`), corner radius `5`
     ```text
     M12,7 H28 A5,5 0 0,1 33,12 V28 A5,5 0 0,1 28,33 H12 A5,5 0 0,1 7,28 V12 A5,5 0 0,1 12,7 Z
     ```
   - Fill: `foreground` at `12%` opacity (`0.12`)
   - Stroke: `foreground` at `88%` opacity (`0.88`), width `2.4`
   - **Glyph 1:** Geometric stroke path centered inside `(12..28, 12..28)`, color `foreground`, stroke width `3.3–3.6`, round cap & join.

2. **Bottom-right panel (2nd katakana)** — intentionally overlaps the top-left corner (`29..33`) in front
   - Rounded square: origin `(29, 29)`, size `28×28` (`29..57`), corner radius `5`
     ```text
     M34,29 H52 A5,5 0 0,1 57,34 V52 A5,5 0 0,1 52,57 H34 A5,5 0 0,1 29,52 V34 A5,5 0 0,1 34,29 Z
     ```
   - Fill: diagonal linear gradient from `(29, 29)` → `(57, 57)` using `cyan → accent`
   - **Glyph 2:** Geometric stroke path centered inside `(35..51, 35..51)`, color `bgDeep` / `bg`, stroke width `3.8`, round cap & join.

3. **Corner frame crop marks**
   - Top-right bracket: `M43,9 H55 V21` — stroke `accent`, width `3.0`, round cap & join.
   - Bottom-left bracket: `M9,43 V55 H21` — stroke `cyan`, width `3.0`, round cap & join.

### Color Mapping

- **In-app dynamic mark (Compose `Canvas` / QML / SVG):** Always reads live theme tokens so it adapts across Graphite, Rose Paper, and any secondary theme:
  - Panel 1 & Glyph 1: `text` (`foreground`)
  - Panel 2 gradient: `cyan` → `accent`
  - Glyph 2 cutout: `bgDeep` (or `bg`)
  - Top-right crop mark: `accent` · Bottom-left crop mark: `cyan`
- **Static launcher / favicon defaults (`rei-kit` Graphite):**
  - Background: `#1b1c1f`
  - Foreground (panel 1 & glyph 1): `#f0e4c8`
  - Gradient (panel 2): `#8ec07c` → `#68a8a3`
  - Glyph 2 cutout: `#121315`
  - Crop marks: `#68a8a3` (top-right) & `#8ec07c` (bottom-left)

## 3. Platform Variants

### In-App Sizes
- **Top Bar:** `28dp` / `28px`
- **Settings Quiet Footer:** `20dp` / `20px`

### Android Adaptive Launcher Icon (`108dp × 108dp`)

Wrap the `64×64` mark inside the exact centered safe-zone transform:

```xml
<group
    android:scaleX="0.88"
    android:scaleY="0.88"
    android:translateX="25.84"
    android:translateY="25.84">
    <!-- 64x64 mark paths here -->
</group>
```

Ship all three adaptive layers:
1. **`ic_launcher_background.xml`** — solid `#1b1c1f` (`108×108`).
2. **`ic_launcher_foreground.xml`** — full-color mark using the transform above.
3. **`ic_launcher_monochrome.xml`** (Android 13+ themed icons) — pure `#000000` single-color version:
   - Top-left panel stroked only (`strokeWidth="2.8"`, no fill) + Glyph 1 (`strokeWidth="3.4–3.6"`).
   - Bottom-right solid `#000000` panel with Glyph 2 **punched out cleanly using `android:fillType="evenOdd"`** (convert Glyph 2's strokes into a closed outline sub-path inside the panel path).
   - Corner crop marks in `#000000` (`strokeWidth="3.2"`).

### Web / Desktop
- Use a direct `viewBox="0 0 64 64"` SVG (`favicon.svg` / `icon.svg`) with the same coordinates, optionally wrapped in a `#1b1c1f` rounded-square background for favicons and desktop `.desktop` icons.
