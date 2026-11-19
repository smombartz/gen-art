# Wave-Bit Change Log

## 2026-10-15 - CLAUDE.md split into general CLAUDE.md + PROJECT.md

**Session:** `f8fad04b-426f-4cf7-8c39-ee01d8036b49`

**What Changed:**
- Moved everything project-specific out of `CLAUDE.md` into a new `PROJECT.md`, verbatim and in its original order: Project Overview, Icon Engine Specification (grid, layer model, background shapes, overlay symbols, combinatorics, generation parameters, rendering, composition heuristics, modification options), Frontend Aesthetics, and Current Project State (File Inventory, Active Features)
- Replaced `CLAUDE.md` with the shared general template (Documentation, Plans, Verification, Logging Requirements), which imports `PROJECT.md` via `@PROJECT.md`
- Dropped the old general sections (Documentation, Plans, Logging Requirements); the new template covers them

**Why:**
- The general working rules are now identical in every project, so they can be updated everywhere by replacing `CLAUDE.md` whole; project-specific content lives in `PROJECT.md`, which wins on conflicts

**Files Modified:**
- `CLAUDE.md` - Replaced with the general template
- `PROJECT.md` - Created (project-specific content moved from `CLAUDE.md`)
- `docs/log.md` - This entry

---

## 2026-04-08 - Theme system with Signal theme

**What Changed:**
- Refactored shape definitions into pluggable theme objects (`THEMES.geometric`, `THEMES.signal`)
- Added **Signal** theme — angular, directional shapes: diamond, hex, chevrons (N/S/E/W), stripes, steps (L-blocks), arrows, fat cross. Overlays: pip, hash, zigzag, rays, grid, wave, asterisk, tick, arrows, notches, brackets, pulse, starburst, crosshair
- Theme switcher buttons in toolbar — switching regenerates all 50 icons with the new theme's shape vocabulary
- Selects repopulate with theme-specific shape/overlay lists on switch
- Render fallbacks (`full`/`none`) if a shape ID doesn't exist in the active theme

**Why:**
- Demonstrates the engine's extensibility — same 2x2 quadrant system, completely different visual character per theme

**Files Modified:**
- `index.html` - Theme system, Signal theme shapes, theme switcher UI
- `docs/log.md` - This entry

---

## 2026-04-08 - Initial icon engine web app

**What Changed:**
- Built complete single-file web app (`index.html`) implementing the icon engine spec
- 18 background shapes: full, circle, 4 half-circles, 4 quarter-circles, 4 leaves, 4 triangles
- 18 overlay symbols: none, dot, ring, dot+ring, concentric, bullseye, crosshair, diag lines, arcs, parallel lines, orbit, lollipop
- SVG rendering with clip paths, per-quadrant composition
- Seeded RNG for deterministic generation
- Controls: seed input, per-quadrant bg/overlay selects, symmetry modes (none/mirror/rotate/diagonal), gap slider, stroke weight slider, invert toggle
- Export to SVG (512px) and PNG (1024px)
- 10 clickable variant icons for exploration
- Teenage Engineering-inspired aesthetic: Space Mono font, tiny all-caps labels, #FF5500 orange accent, 1px hairline borders, no shadows/gradients, warm off-white background

**Why:**
- First implementation of the combinatorial icon engine specified in CLAUDE.md

**Files Modified:**
- `index.html` - Created (complete web app)
- `docs/log.md` - Created (this file)

---
