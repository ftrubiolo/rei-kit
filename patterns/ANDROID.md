# Android Patterns

Shared UI architecture, dimensions, chrome, and conventions for personal Android apps—extracted from **Koma** and **Kiro** and aligned with `rei-kit` tokens.

## 1. Stack & Project Baseline

- **UI:** Jetpack Compose + Material 3 + `material-icons-extended`
- **Icons:** Always use **Rounded** icons (`Icons.Rounded.*` and `Icons.AutoMirrored.Rounded.*`).
- **Edge-to-Edge:** Call `enableEdgeToEdge()` in `MainActivity`. Handle insets explicitly (`statusBarsPadding()` on top bar, `navigationBarsPadding()` on bottom bar and full-screen scrollables, `imePadding()` on screens with text inputs).
- **Local-First Data:** Room + KSP (`room.generateKotlin = true`), DataStore Preferences, `kotlinx.serialization.json`, Coil 3 for images.
- **Toolchain:** Kotlin + JVM 17, `minSdk` 26–29, `targetSdk` 35–36+.
- **Personal Release Builds:** Sign `release` with `signingConfigs.getByName("debug")` for effortless in-place local device installs until public distribution.

## 2. Theming, Surfaces & Typography

- **Token Layer:** Define an `@Immutable` app color object provided via `staticCompositionLocalOf` (`LocalReiColors` / `Local*Colors`), and bridge it into `MaterialTheme(colorScheme = ...)` for Material 3 widgets.
- **Default Theme & Multi-Theme Picker:** Keep the multi-theme picker in Settings, with `rei-kit`'s **Graphite** (dark) and **Rose Paper** (light) palette from [tokens/tokens.json](../tokens/tokens.json) as the **first and default** entry—named **`{AppName}`** (e.g., `Koma`, `Kiro`) rather than `"Rei"`, following system dark mode automatically. Standard optional secondary themes below it: `AMOLED`, `Material You`, `Nord`, `Catppuccin`, `Gruvbox`.
- **Flat Surface Hierarchy:** Prefer `0.dp` elevation + `1.dp` hairline borders over drop shadows:
  - Canvas: `bg`
  - Bars, cards, sheets: `bgSubtle` / `surface` + `1.dp` `border`
  - Inputs, pills, secondary buttons: `bg` or elevated `surface` + `1.dp` `border`
  - Hairline dividers: `1.dp` `HorizontalDivider` in subtle border (`border` at ~35% alpha or `borderSubtle`)
- **Semantic Soft Tints:** Derive soft fill (`alpha = 0.14f–0.18f`) and border (`alpha = 0.45f`) tints from `accent`, `green`, `yellow`, and `red` for status pills, active nav pills, banners, and danger buttons.
- **Typography:**
  - UI & controls: `Instrument Sans` (with `Zen Kaku Gothic New` for Japanese)
  - Editorial / reading headings (optional): `Fraunces` (with `Zen Old Mincho` for Japanese)
  - Timers, counters, stats, code: `JetBrains Mono` (`FontFamily.Monospace`)
- **Radius Scale:**
  - `6.dp` — badges, small chips
  - `10.dp` — buttons, text fields, compact icon buttons
  - `12.dp` — inner boxes, snackbars, primary CTA buttons
  - `14.dp` — bottom nav active indicator pill
  - `16.dp` — grouped cards, empty state cards, FAB, bottom sheets
  - `999.dp` — option pills, segmented pill tabs, status tags

## 3. Brand Mark Signature (Optional)

Both **Koma** (`コマ`) and **Kiro** (`キロ`) share a geometric two-panel `Canvas` mark (`64×64` coordinate space) drawn in live theme colors:

- **Top-left panel:** stroked rounded square (`foreground` 88% stroke + 12% fill) containing the first katakana glyph.
- **Bottom-right panel:** filled rounded square with diagonal gradient (`cyan → accent`) containing the second katakana glyph in `bgDeep`/`bg`.
- **Corner crop marks:** top-right (`accent`) and bottom-left (`cyan`) rounded L-brackets.
- **Standard sizes:** `28.dp` in the root Top Bar, `20.dp` in the Settings quiet footer.

## 4. Top Bar

Clean, flat **`54.dp`** header on `surface` with `statusBarsPadding()` and a `1.dp` bottom `HorizontalDivider` (no elevation/shadow).

- **Root screens:**
  - Padding: `start = 16.dp, end = 6.dp` (or `horizontal = 16.dp` when trailing icons have built-in touch padding).
  - Leading: `28.dp` brand icon + `10.dp` spacer + title (`17.sp`, `FontWeight.SemiBold`, `letterSpacing = -0.3.sp`, `maxLines = 1`).
  - Optional title extras: muted single-line subtitle below (e.g., sync status) or a `999.dp` count pill next to section titles.
- **Sub-screens (Settings, Detail, Analytics):**
  - Padding: `horizontal = 6.dp`.
  - Leading: `42.dp` `IconButton` with `Icons.AutoMirrored.Rounded.ArrowBack` (`21.dp`) + `4.dp` spacer + screen title (`17.sp`, `SemiBold`, `-0.3.sp`).
- **Trailing actions:**
  - `42.dp` `IconButton` touch targets with `21.dp`–`22.dp` Rounded icons.
  - Keep `Icons.Rounded.Settings` as the **rightmost** icon on top-level screens (hidden once inside Settings).

## 5. Bottom Navigation Bar

Flat **`64.dp`** bar on `surface` with a top `1.dp` `HorizontalDivider` and `navigationBarsPadding()`.

- **Layout:** `horizontal = 16.dp`, `Arrangement.SpaceEvenly`, 3–4 top-level tabs (`Modifier.weight(1f)` each).
- **Tab item anatomy:**
  - Vertical `Column` (`padding(vertical = 6.dp)`, `spacedBy(3.dp)`), custom `clickable` with `indication = null` and `90ms` `animateColorAsState` transitions.
  - **Active pill around icon:** `RoundedCornerShape(14.dp)`, `padding(horizontal = 18.dp, vertical = 4.dp)`, background = `accent.copy(alpha = 0.18f)` when active, `Color.Transparent` when inactive.
  - **Icon:** `22.dp` Rounded icon (`accent` when active, `muted` when inactive).
  - **Label:** `11.sp`, `FontWeight.SemiBold` in primary text when active, `FontWeight.Medium` in `muted` when inactive, `maxLines = 1`.
- **Navigation & Visibility Rules:**
  - Hide the bottom bar on Settings, Detail, and fullscreen screens (player/reader).
  - Hardware Back from a non-default tab returns to the start tab before exiting; Back from Settings returns to the previous tab.
  - For heavy list/grid tabs, prefer keeping visited tabs alive in composition (`KeepAliveTabHost` pattern) so switching tabs preserves scroll state with zero flicker.
  - **Contextual Docked Bar:** Active live sessions (timers, playback, active workout) dock directly *above* the bottom nav divider with `AnimatedVisibility(expandVertically + fadeIn)` and a subtle horizontal accent gradient (`accent/success 15–22% → surface`).

## 6. Settings View

Full sub-screen with the `54.dp` Back + `"Settings"` top bar and no bottom nav bar.

- **Scroll container:** `padding(horizontal = 14.dp, vertical = 12.dp)`, `spacedBy(14.dp)` between sections.
- **Section labels:** Uppercase `11.sp`, `FontWeight.Bold`, `letterSpacing = 0.8.sp`, `muted` color (optional trailing status pill or `Reset` action).
- **Grouped cards (`SettingsCard`):** `RoundedCornerShape(16.dp)`, `surface` background, `1.dp` hairline `border`. Separate internal items with `1.dp` subtle `HorizontalDivider`.
- **Row typography & padding:**
  - Title: `14.sp`, `FontWeight.SemiBold`, primary text.
  - Subtitle/description: `12.sp`, `muted` text.
  - Padding: `14.dp` (or `horizontal = 14.dp, vertical = 12.dp` for clickable/switch rows).
- **Standard Settings sections & controls:**
  1. **`APPEARANCE & THEMES` (always first):** Multi-theme picker where the first/default option is named **`{AppName}`** (backed by `rei-kit` Graphite dark & Rose Paper light), followed by optional extras (`AMOLED`, `Material You`, `Nord`, `Catppuccin`, `Gruvbox`). Each clickable row shows theme name + short subtitle on the left, and a row of `14.dp` circular color preview swatches (`4.dp` gap, `1.dp` border) + `8.dp` spacer + `18.dp` accent `Icons.Rounded.Check` on the right.
  2. **Option pills (`FlowRow`, `6.dp` spacing):** `999.dp` pill chips (`horizontal = 11.dp, vertical = 6.dp`, `12.sp SemiBold`); active = `accent` fill + `bg` text, inactive = `bg` fill + secondary text.
  3. **Switches (`SettingsSwitchRow`):** Whole row clickable + Material 3 `Switch` (`accent` checked track, `bg` checked thumb, `bg` unchecked track, `muted` unchecked thumb).
  4. **Sliders:** Title + trailing `SettingsValuePill` (`999.dp`, `bg` fill, `accent` text) above the `Slider`.
  5. **Action buttons:** `RoundedCornerShape(10.dp)`, `0.dp` elevation:
     - **Primary:** `accent` fill, `bg` text, no border.
     - **Secondary:** elevated `surface` fill, primary text, `1.dp` `border`.
     - **Danger:** `red` 14% fill, `red` text, `1.dp` `red` 45% border.
  6. **`DATA & BACKUP` (for offline-first apps):** JSON Export (`CreateDocument("application/json")`), JSON Import (`OpenDocument`), and Clear All Data (danger button + confirmation `AlertDialog`).
- **Quiet Footer:** Centered row at the bottom of Settings with `20.dp` brand icon + `8.dp` spacer + `"AppName · Short Tagline"` in `labelSmall` (`muted`), followed by `12–16.dp` bottom space.

## 7. Secondary Components & Feedback

- **Empty States:** `16.dp` rounded card (`surface` + `1.dp` border) with a subtle rotated oversized watermark icon tucked into the bottom-right corner (`8–10%` opacity), a `40.dp` soft-accent icon badge (`12.dp` radius), `15.sp Bold` title, `13.sp` muted message, and optional `12.dp` primary CTA button.
- **Segmented Pill Tabs (in-screen):** `999.dp` outer pill (`surface` + `1.dp` border + `4.dp` padding) with equal-width items and elevated `surface` active pill.
- **Bottom Sheets & Dialogs:** Use `ModalBottomSheet` on `surface` for pickers/editors/details. Confirm all destructive actions with a Material 3 `AlertDialog` (`surface` container, `danger` bold confirm text).
- **Loading & Status Feedback:**
  - Prefer shape-matched skeleton placeholders with a quick `Crossfade` (`160–180ms`) into content over full-screen loading spinners.
  - Use a themed `Snackbar` (`surfaceElevated`, `12.dp` radius) or floating status pill (`3.2s` auto-dismiss) for confirmations and sync results.
