# Design System — The Curiosity Index

## Surface Mode & Visual World
- **Primary Mode:** Read + Experience (Editorial Single-Column Index).
- **Visual Direction:** Warm archival paper in light mode and deep matte carbon ink in dark mode, structured by 1px hairline rules (`--border`), generous vertical rhythm, tabular numerals for timelines/metrics, and zero decorative bloat.
- **Layout Spine:** Single centered reading column (`max-w-[46rem]` / `736px`) with `px-5 sm:px-8` horizontal padding.

## Typography
- **Display / Headings (`--font-display`):** `'Geist', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif` — clean neo-grotesque clarity with balanced line wrapping (`text-wrap: balance`) and tight tracking (`-0.02em`).
- **Body / UI (`--font-sans`):** `'Geist', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif` — comfortable `65ch–72ch` measure, `1.65` line height.
- **Technical / Dates / Code (`--font-mono`):** `'JetBrains Mono', ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace` — used strictly for timelines (`2023 · Rebuilt 2026`), stack tags, and code snippets with `font-variant-numeric: tabular-nums`.
- **Craft Rule:** Never place a small uppercase kicker/eyebrow above an `<h1>`/`<h2>` heading; let the heading lead and place subtitles or metadata below it.

## Semantic Color Tokens (WCAG 2.2 AA Verified)

### Light Mode (`prefers-color-scheme: light` default)
- `--bg`: `#FAF8F5` (Warm archival paper)
- `--bg-elevated`: `#F2EFE9` (Warm stone card/panel surface)
- `--fg`: `#141413` (Deep carbon ink — 17.39:1 on `--bg`)
- `--fg-muted`: `#52504C` (Warm graphite — 7.59:1 on `--bg`, 7.01:1 on `--bg-elevated`)
- `--border`: `#D6D1C7` (1px hairline divider)
- `--border-strong`: `#78736A` (Interactive control boundary — 4.44:1 on `--bg`)
- `--accent`: `#9A3412` (Editorial rust-vermilion — 6.89:1 on `--bg`, 6.37:1 on `--bg-elevated`)
- `--accent-soft`: `#FFEDD5` (Selection & subtle highlight tint)
- Status badges (`padding: 0.25rem 0.5rem`):
  - Live: `--badge-live-bg` `#DCFCE7` / `--badge-live-fg` `#14532D` (8.3:1) / `--badge-live-border` `#86EFAC`
  - Open Beta: `--badge-beta-bg` `#DBEAFE` / `--badge-beta-fg` `#1E3A8A` (8.49:1) / `--badge-beta-border` `#93C5FD`
  - In Development: `--badge-dev-bg` `#FEF3C7` / `--badge-dev-fg` `#78350F` (8.15:1) / `--badge-dev-border` `#FCD34D`
  - Archived (`.badge-archived`): `--bg-elevated` / `--fg-muted` / `--border-strong`
- GitHub Contribution Heatmap (`--gh-0`..`--gh-4`):
  - `--gh-0`: `#EAE5DC` / `--gh-1`: `#F3D1BD` / `--gh-2`: `#D99B78` / `--gh-3`: `#BA643B` / `--gh-4`: `#9A3412`

### Dark Mode (`@media (prefers-color-scheme: dark)`)
- `--bg`: `#111110` (Matte carbon canvas)
- `--bg-elevated`: `#1A1917` (Elevated graphite surface)
- `--fg`: `#F3F1EC` (Crisp warm parchment — 16.74:1 on `--bg`)
- `--fg-muted`: `#B5B0A6` (Muted stone — 8.75:1 on `--bg`, 8.14:1 on `--bg-elevated`)
- `--border`: `#2C2A27` (1px dark hairline divider)
- `--border-strong`: `#78736A` (Interactive control boundary — 4.01:1 on `--bg`)
- `--accent`: `#FB923C` (Warm signal amber — 8.35:1 on `--bg`, 7.76:1 on `--bg-elevated`)
- `--accent-soft`: `#3B2106` (Selection & subtle highlight tint)
- Status badges:
  - Live: `--badge-live-bg` `#142E1F` / `--badge-live-fg` `#86EFAC` (10.38:1) / `--badge-live-border` `#166534`
  - Open Beta: `--badge-beta-bg` `#172554` / `--badge-beta-fg` `#93C5FD` (8.15:1) / `--badge-beta-border` `#1E40AF`
  - In Development: `--badge-dev-bg` `#3B2106` / `--badge-dev-fg` `#FCD34D` (10.36:1) / `--badge-dev-border` `#92400E`
  - Archived (`.badge-archived`): `--bg-elevated` / `--fg-muted` / `--border-strong`
- GitHub Contribution Heatmap (`--gh-0`..`--gh-4`):
  - `--gh-0`: `#1F1D1A` / `--gh-1`: `#4A2B16` / `--gh-2`: `#7C441E` / `--gh-3`: `#BA652B` / `--gh-4`: `#FB923C`

## Browser Surfaces, Touch Targets & Motion
- `color-scheme: light dark` set on `:root` and `<meta name="color-scheme" content="light dark">` in `<head>`.
- Custom `::selection`, `accent-color`, `caret-color`, `scrollbar-color`, and link `text-underline-offset: 0.22em`.
- Compact navigation, footer, contact, and card links use the `.tap-target` `::before` pseudo-element helper to expand hit areas to `44×44px` without distorting compact visual density (never applied to stretched-link `ProjectCard` headings so the `<article>` remains the card positioning container).
- Motion is opt-in (`@media (prefers-reduced-motion: no-preference)` for `scroll-behavior: smooth`); hover/focus states use crisp color and border shifts without spatial bounce.

## Ambient Backdrop & Interactive Layering
- **Ambient ASCII Margin Canvas (`#ambient-ascii`):** Fixed `pointer-events-none` full-viewport `<canvas>` (`z-0`) rendering faint monospace glyphs (`JetBrains Mono`) weighted heavily toward wide desktop side margins (`SPINE_HALF = 376px`) with subtle cursor/click accent highlights using live light/dark tokens; renders a calm static frame under `prefers-reduced-motion: reduce` and pauses on hidden tabs.
- **Desktop Pixel Cat (`#meowtys-cat`):** Desktop-only (`>= 1024px`) `32×32` procedural `Meowtys` pixel sprite (`--fg`, `--bg`, `--accent`) that roams freely across the viewport toward the cursor (`pointer-events-none`), persists position and state across page navigations in `sessionStorage` (`curiosity_cat_state`), reacts with rosy cheeks, a bobbing pixel heart, floating `meow~` text, and a synthesized pitch-gliding Web Audio meow (rate-limited by a `1.4s` cooldown to prevent overlap) when clicked without blocking links, naps (`z`/`Z`) after idling, respects `prefers-reduced-motion`, adapts live when `data-theme` switches, and exposes a top-left corner `#cat-toggle` persisted in `localStorage`.
- **Header Theme Switch (`#theme-toggle`) & Sticky Blur Bar:** Sticky translucent `<header>` (`sticky top-0 z-30 bg-surface/85 backdrop-blur-md`) keeps primary navigation and the circular `32×32px` (`tap-target` `44×44px`) `role="switch"` sun/moon theme button reachable across long case studies; toggles `html[data-theme="dark" | "light"]`, persists `curiosity_theme` in `localStorage`, and initializes pre-paint in `BaseHead.astro`.
- **Portrait Avatar, Status Pill & Editorial Scannability:** Framed studio portrait (`src/assets/avatar.jpg`, optimized WebP) paired with a quiet `Open to collaborations · Tanjay City, PH` availability pill and monochrome `SocialIcon.astro` SVGs in the hero, plus tabular monospace section index numbers (`01`–`05`) and `32×32px` organization/school monogram badges (`eG`, `SP`, `rL`, `WT`, `FU`, `SU`) matching the `WD` header monogram.
- **1-Click Email Copy (`#copy-email-btn`):** Minimal monospace clipboard copy button next to email on `/contact/` with `.tap-target` touch area, `copied!` accent confirmation for 2s, `aria-live="polite"` status announcement (`#copy-email-live`), and a `document.execCommand('copy')` textarea fallback when Clipboard API is restricted.
- **Native Case Study Lightbox (`#image-lightbox`):** Zero-dependency `<dialog>` image viewer for project covers and gallery screens; opens via `showModal()`, reads clean `data-alt` text, keeps `#lightbox-close` non-shrinking (`shrink-0`), ignores synthetic keyboard `click` events (`detail === 0`) in its backdrop guard, resets to `PLACEHOLDER_SRC`, and restores trigger focus on every close path including `Esc`.
- **GitHub Contribution Calendar (`#gh-scroll-region`):** Responsive 53-week SVG heatmap that auto-scrolls mobile viewports to the active trailing months and supports both hover and touch-tap inspection via an `aria-live="polite"` readout (`#gh-hover-status`).
