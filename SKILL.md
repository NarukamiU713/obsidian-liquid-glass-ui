---
name: obsidian-liquid-glass-ui
description: >-
  Build dark monochrome Apple/Linear-grade web workbenches, dashboards, and
  interactive node-based workflow canvases combining QuotaView pure-black
  minimalism with macOS 26+ Liquid Glass optics. Use whenever the user asks to
  create, design, or refactor a frontend, dashboard, admin console, agent
  workbench, or node canvas in this Obsidian Liquid Glass style (e.g.,
  "同款风格", "暗黑液态玻璃", "QuotaView 风格", "去 AI 味暗黑前端",
  "macOS 26 Liquid Glass workbench").
---

# Obsidian Liquid Glass UI Design System

Build high-contrast, ultra-restrained dark interfaces that pair **QuotaView-style pure-black minimalism** (`#000000` canvas, monochrome grayscale hierarchy, crisp white primary CTA, single quiet ice-blue accent) with **macOS 26+ Liquid Glass optics** (smoked translucent outer shells, `backdrop-filter` blur/saturation, Fresnel specular top rims, zero glass-on-glass nesting).

---

## Core Design Principles (The 5 Non-Negotiables)

1. **Pure Pitch-Black Base + Whisper Monochrome Light Source**
   - Base canvas is `#000000`. Use only ultra-low-opacity silver/ice-mist radial sheen (`rgba(255,255,255,0.055)` and `rgba(147,197,253,0.045)`) so Liquid Glass surfaces have subtle light to refract.
   - **FORBIDDEN**: Purple/cyan/emerald AI aurora blobs, glowing neon borders, rainbow KPI top accent bars, colored left border strips on cards, emoji UI icons.

2. **Restrained Liquid Glass Optics (No Glass-on-Glass)**
   - Apply translucent smoked Liquid Glass (`linear-gradient(180deg, rgba(22..28, 24..30, 30..38, 0.56..0.74), rgba(10..12, 11..13, 15..17, 0.48..0.68))` + `backdrop-filter: blur(18px–30px) saturate(160%–185%)` + `inset 0 1px 0 rgba(255,255,255,0.16–0.28)` top specular rim) **ONLY** to outer containers: sticky headers, tab strips, KPI/panel shells, floating HUD capsules, dock, node cards, and floating drawers.
   - Inside reading panels and drawers, use **flat hairline-separated sections** (`1px solid rgba(255,255,255,0.065)`) and key-value spec tables — never nest blurred cards inside blurred panels.

3. **Extreme Chromatic Restraint**
   - **2-Tier Button System**:
     - *Primary CTA* (max 1 per toolbar/section): Luminous crisp white (`#f5f5f7` → `#eef0f5`, `#0b0c12` text, `font-weight: 600`).
     - *Secondary Buttons*: Unified monochrome smoked glass (`rgba(255,255,255,0.095)` → `rgba(255,255,255,0.04)`, `1px solid rgba(255,255,255,0.15)`, `#e6ebf2` text). Never render rainbow amber/blue/green/purple button walls.
     - *Destructive Actions*: Quiet translucent red tint (`rgba(248,113,113,0.08)` bg, `#fca5a5` text).
   - **Single Technical Accent**: Ice-blue `#93c5fd` exclusively for active focus rings, selected node borders, primary flow/downstream lineage edges, and active resize handles.
   - **Semantic Status**: Tiny `6px` flat dot (`#4ade80` done / `#93c5fd` active / `#eab308` warning / `#f87171` error / `#525866` idle) paired with neutral ink.

4. **Precision Typography & Hairline Spec Rhythm**
   - **Sans**: `"Figtree Variable", "Figtree", -apple-system, BlinkMacSystemFont, "SF Pro Display", "PingFang SC", "Microsoft YaHei", sans-serif`. Headings use `-0.02em` tracking.
   - **Mono**: `"SF Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` with `font-variant-numeric: tabular-nums` on every KPI, latency, token count, ID, and timestamp.
   - **4-Level Ink**: Primary `#f7f8f8`, Body `#d0d6e0`, Secondary `#8a8f98`, Muted `#6b707a`.
   - **Detail Views**: Use hairline key-value spec rows (`.kv-row`: fixed label column + fluid value column separated by `1px solid rgba(255,255,255,0.055)`) and Changelog-style timeline rows instead of multi-badge clutter.

5. **Offline-First & Crisp Inline SVGs**
   - Avoid mandatory external CDN dependencies; inline crisp `1.8px` stroke SVGs (`currentColor`) instead of emojis.
   - Always ship accessibility fallbacks: `@media (prefers-reduced-transparency: reduce)`, `@media (prefers-contrast: more)`, `@media (prefers-reduced-motion: reduce)`, and `:focus-visible` ice-blue outlines.

---

## Implementation Workflow

### Step 1 — Bootstrap Tokens & Base Surfaces
Load the production CSS token sheet and base component primitives from [references/design-tokens.css](./references/design-tokens.css):
- Apply the `#000000` monochrome refraction body background and `--qv-*` CSS variables.
- Build page chrome in clean horizontal bands:
  1. **Sticky Liquid Glass Header**: Brand mark + title/subtitle left; monochrome status pills, switches, and 1 crisp white Primary CTA right.
  2. **Frosted Tab Strip**: Flat tabs with glass elevated active tab (`rgba(255,255,255,0.14→0.07)` + top specular rim).
  3. **Service Health / KPI Row**: Uniform monochrome smoked-glass cards with tabular-nums big figures and muted subtitles (zero rainbow top stripes).
  4. **Data Tables & Master-Detail Panes**: Sticky dark-glass `<thead>` (`rgba(13,15,20,0.94)`), explicit `table tbody tr:hover { background: rgba(255,255,255,0.055) !important; }` with transparent `td` and `#f7f8f8` hover ink (never let legacy light-theme `tr:hover` bleed white).

### Step 2 — Node-Based Canvas & Resizable Inspector (When Applicable)
If the page includes a workflow graph, DAG, pipeline, or node-based canvas, read [references/canvas-workflow-patterns.md](./references/canvas-workflow-patterns.md) before writing layout/JS code. Key defaults to enforce:
- **Zero-Crossing Horizontal Fan-Out**: Core nodes on the horizontal centerline (`left → right`); upstream dependencies fanned horizontally above, downstream fanned horizontally below, connected via dedicated top/bottom diamond sub-ports.
- **2-Tier Untruncated Cards**: Separate top meta/status row from a dedicated full-width title row (`15.5px semibold`, zero `...` ellipsis clipping).
- **Readable Native Zoom (`90%–96%`)**: Center on the active stage on load instead of shrinking the whole graph to an unreadable 40%; provide 6-stage quick-jump pills, `1:1`, `Fit Overview`, and an interactive corner `MiniMap`.
- **True Edge-to-Edge Fullscreen**: `position: fixed; inset: 0; width: 100vw; height: 100vh; border-radius: 0;` paired with `requestFullscreen()` and `Esc` exit.
- **Resizable Floating Inspector Drawer**: Right-anchored Liquid Glass panel driven by `--wf-insp-w` (default `356px`, draggable `280px–760px` via left-edge grip handle `#wf-insp-resizer`, live px badge during drag, `localStorage` persistence, double-click reset, keyboard `ArrowLeft`/`ArrowRight`/`Home`). Synchronize `#wf-hud-top`, `#wf-dock-wrap`, and canvas usable viewport dynamically so zero HUD elements overlap at any width.

### Step 3 — Anti-Pattern Audit & Browser Visual Verification
Before declaring the UI done, check every item in [references/qa-anti-patterns.md](./references/qa-anti-patterns.md) and inspect live `1440×900` screenshots:
1. Confirm `0` JS console errors and `0` failed network requests.
2. Hover table rows in every table tab — verify subtle smoked-glass highlight (`rgba(255,255,255,0.055)`), zero white flash, legible `#f7f8f8` text.
3. Verify `0` bounding-box overlaps across top HUD, MiniMap, bottom Dock, Inspector drawer, and node cards at default width, widened width (`~540px`), and true fullscreen (`1440×900`).
4. Verify every primary card title renders untruncated and readable at default zoom without zooming in.
5. Verify no internal debug/traceability clutter leaked into user-facing drawers unless explicitly requested.

---

## Reference Files
- [references/design-tokens.css](./references/design-tokens.css) — Copy-ready CSS variables, Liquid Glass surfaces, 2-tier buttons, tables, KPI cards, segmented controls, and accessibility rules.
- [references/canvas-workflow-patterns.md](./references/canvas-workflow-patterns.md) — Complete node-canvas layout math, 2-tier cards, hover lineage, true fullscreen, and resizable inspector drawer architecture.
- [references/qa-anti-patterns.md](./references/qa-anti-patterns.md) — Proven regression checklist and visual QA rubric for `1440×900` browser E2E verification.
