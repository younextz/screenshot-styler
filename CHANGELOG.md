# Changelog

All notable changes to Screenshot Styler are documented here.

## [Unreleased] — Sprint ending 2026-09-11

### Features

#### Agent-Friendly Rendering (`agent/`)
- Added a local Node.js helper that lets AI agents render styled screenshots programmatically without an open browser session
- Versioned helper with Chromium-based rendering, 30-second deadline, and 100 MiB asset cache
- Supports PNG and self-contained SVG output at native and 4K sizes
- Accepts a local file path or public image URL as input
- Publishes a machine-readable agent guide and optional skill from the app's static assets
- Validation and reproducible screenshots available via `npm run validate:agent`

#### Background Preset Overhaul (16 new presets)
- **Gradient category (6 presets):** Sunset, Ocean, Aurora, Rose Gold, Midnight, Fresh Mint — linear gradients with multiple color stops and varied directions
- **Mesh category (4 presets):** Cosmic, Tropical, Pastel Dream, Neon Glow — 4-layer overlapping radial gradients producing aurora-like flowing effects
- **Solid category (3 presets):** Slate, Cloud, Subtle — clean minimalist backgrounds with optional faint gradients
- **Pattern category (3 presets):** Dot Matrix, Grid Lines, Grain — SVG-patterned and noise-filtered textured backgrounds
- All new presets use `softOverlays()` for consistent grain/vignette, respond to any color palette, and pass existing build and test suites

#### New Color Palettes
- Added Aurora Nights (deep blue-gray; ideal for Aurora/Cosmic presets)
- Added Rose Quartz (soft pink-mauve; ideal for Rose Gold/Pastel presets)
- Added Tropical Vibes (vibrant cyan-coral-yellow; ideal for Tropical/Neon presets)

---

### Improvements

#### Modern UI Redesign
- Moved design token hues from pure grayscale to blue-tinted neutrals (220 15%) for warmth and depth
- Softer, desaturated accent palette (cyan, pink, amber, violet, orange)
- Multi-layered shadow system for natural depth; added `--radius-sm` and `--radius-lg` variants
- Full viewport-height layout (`h-screen`) — all controls visible without scrolling on desktop
- Fixed-width sidebar (`w-80`) replacing the flexible `max-w-xl` column
- Compact header (`py-3`) with refined logo badge and typography
- Privacy notice integrated into compact footer

#### Component Refinements
- **ImageLoader:** Compact `h-16` button with horizontal icon + text layout; softer border and hover states
- **ExportButtons:** Horizontal flex layout with primary Copy action (filled) and secondary PNG/4K/SVG ghost buttons; visual separator between groups
- **PresetPicker:** Flex-wrap pill-style buttons (`px-2.5 py-1`); filled primary background for selected state
- **PalettePicker:** 3-column compact grid, `h-3` swatches, title tooltip replaces labels, subtle ring on selection
- **ControlPanel:** Inline segmented-toggle layout; pill buttons in `bg-secondary/50` container
- **CanvasPreview:** Dot-grid pattern overlay, softer border (`border-border/50`), reduced drop shadow
- **ThemeToggle:** Simplified to single icon button (`h-8 w-8`) with `aria-label`; removes Switch and text label

#### Palette Ordering
- Reordered palettes to surface the most versatile options first: Sunset Warm, Ocean Blue, Neon Purple, Soft Pastel, Minimal Gray
- Total palette count increased from 17 to 20

---

### Fixes

- Replaced generic preset names ("Gradient Soft", "Gradient Bold") with descriptive, evocative names aligned with industry norms
- ThemeToggle now exposes an accessible `aria-label` ("Switch to dark/light theme"); tests updated to assert on role and label instead of text content
- Removed six outdated background presets (soft gradient, bold gradient, mesh gradient, blob-duo, blob-trio, dot-grid) that lacked depth and variety

---

> Produced by Air Automations. Name: Screenshot styler notes / Run: https://air.stgn.jetbrains.cloud/org/05cf1a7f-6ab5-713b-abd3-29d0c8a05e2d/automations/d3ea72d2-34a2-4fb8-9bc0-116fa0f7d225?run=2d92fe9f-0031-47b3-b4c2-a5b7c713c7f1
