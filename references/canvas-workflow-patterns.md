# Node-Based Canvas Workflow Architecture (Obsidian Liquid Glass)

Proven layout geometry, interaction patterns, and resizable floating inspector architecture for DAG / multi-agent / pipeline canvases (n8n / React Flow / Dify best practices styled in Obsidian Liquid Glass).

---

## 1. Zero-Crossing Horizontal Fan-Out Layout

Never stack satellite/dependency nodes vertically in the same column gap where edges cross cards. Instead, use 3 horizontal bands (`UPSTREAM` / `CORE AGENTS` / `DOWNSTREAM`):

```js
const LAYOUT = {
  AGENT_W: 312,    // Core node width
  AGENT_H: 166,    // Core node height (fits 2-tier header + 2-line metric + footer cleanly)
  AGENT_Y: 254,    // Centerline Y
  SAT_W: 248,      // Satellite node width (Event / MCP / Tool / API / LLM / KB / Store)
  SAT_H: 92,       // Satellite node height
  SAT_GAP: 20,     // Horizontal gap between sibling satellites
  UP_Y: 54,        // Upstream satellite row Y
  DOWN_Y: 528,     // Downstream satellite row Y
  COL_GAP: 112,    // Minimum horizontal gap between adjacent expanded columns
  PAD_X: 60,
  STAGE_H: 676,
};
```

**Column width algorithm**:
- For each core node column `i`:
  - `upRowW = isExpanded && upSats.length ? upSats.length * SAT_W + (upSats.length - 1) * SAT_GAP : 0`
  - `downRowW = isExpanded && downSats.length ? downSats.length * SAT_W + (downSats.length - 1) * SAT_GAP : 0`
  - `colW = Math.max(AGENT_W, upRowW, downRowW)`
  - Center the core node and its upstream/downstream rows around `centerX = cursorX + colW / 2`.
  - Distribute top/bottom diamond sub-ports (`7px × 7px`, `rotate(45deg)`) evenly across `18%..82%` of the core card width (`ratio = len === 1 ? 0.5 : 0.18 + (idx / (len - 1)) * 0.64`) so satellite Bezier curves never cross each other.

---

## 2. High-Readability 2-Tier Card Anatomy

**Core Agent Card (`312 × 166px`)**:
- Surface: Smoked Liquid Glass `linear-gradient(180deg, rgba(24,26,33,0.74), rgba(12,13,17,0.68))`, `backdrop-filter: blur(18px) saturate(165%)`, `1px solid rgba(255,255,255,0.14)`, `inset 0 1px 0 rgba(255,255,255,0.22)`.
- Selected state: `border-color: rgba(147,197,253,0.74)`, `0 0 0 1px rgba(147,197,253,0.28)`.
- **Row 1 (Meta)**: `[24px Icon + "#N · Mode" mono chip]` left; `[6px status dot + status text]` right.
- **Row 2 (Title)**: Dedicated full-width title (`15.5px`, `font-weight: 600`, `#f7f8f8`, `letter-spacing: -0.02em`, **NO sharing row with status pill → zero `...` truncation**).
- **Row 3 (Metric)**: 2-line clamped summary (`13px`, `#a6aab8`, `line-height: 1.48`).
- **Hairline divider** (`1px rgba(255,255,255,0.065)`).
- **Footer**: Expand/collapse satellites pill (`展开上下游 (N)`) left; direct evidence link right.

**Satellite Card (`248 × 92px`)**:
- Unified monochrome smoked glass — **NO colored left border bars**.
- Row 1: Monochrome type pill (`EVENT` / `MCP` / `LLM` / `REST API` / `TOOL` / `KB` / `SQLITE`) left; status dot + text right. (`MCP` and `LLM` pills use slightly brighter neutral `#f7f8f8` ink.)
- Row 2: Crisp icon + title (`14px semibold`, `#f7f8f8`).
- Row 3: Mono subtitle/endpoint (`12px`, `#8a8f98`).

---

## 3. Readable Default Zoom, Semantic LOD & Lineage Highlight

- **Default Viewport**: Never call `fitOverview()` on initial render when nodes are expanded — instead call `focusOnNode(defaultNodeId, { scale: 0.92 })` so cards render at near-1:1 readable typography on first paint.
- **Semantic Macro LOD**: Toggle `.lod-macro` on `.wf-stage` when `scale < 0.56` (hides satellite mono subtitles and bumps title sizes `+1px` so bird's-eye view stays scannable).
- **Hover Lineage Highlighting**:
  - Hovered/active node: crisp highlight.
  - Upstream nodes & edges (`.lineage-up`): crisp white `#f7f8f8` stroke/arrow.
  - Downstream nodes & edges (`.lineage-down`): ice-blue `#93c5fd` stroke/arrow.
  - Unrelated nodes & edges (`.dimmed`): `opacity: 0.22`.
- **Navigation Suite**:
  - Top HUD right capsule: quick stage-jump pills (`1. Stage … N. Stage`) + Inspector toggle + Fullscreen toggle.
  - Bottom-left: Interactive SVG `MiniMap` (`156 × 82px`, click/drag to glide viewport).
  - Bottom-center Dock: Primary white `Replay Flow` CTA + Scenario Trigger popover + `Expand All` / `Backbone Only` + `− / % / + / 1:1 / Fit`.

---

## 4. True Edge-to-Edge Fullscreen

```css
.wf-shell.fullscreen {
  position: fixed !important;
  inset: 0 !important;
  width: 100vw !important;
  height: 100vh !important;
  max-width: none !important;
  max-height: none !important;
  margin: 0 !important;
  border-radius: 0 !important;
  border: 0 !important;
  z-index: 9990 !important;
}
```
Pair with `shell.requestFullscreen()` (graceful CSS fallback if denied), `document.body.style.overflow = 'hidden'`, `Escape` key handler, and `fullscreenchange` listener.

---

## 5. Resizable Floating Inspector Drawer (Zero-Overlap Math)

Store width in CSS custom property `--wf-insp-w` on `.wf-shell` (default `356px`, range `280px..min(760px, shellW - 260px)`, persisted to `localStorage`).

### DOM Structure (Resizer Persists Across Content Re-renders)
```html
<aside class="wf-inspector wf-glass-hud" id="wf-inspector">
  <div class="wf-insp-resizer" id="wf-insp-resizer"
       role="separator" aria-orientation="vertical"
       aria-valuemin="280" aria-valuemax="760" aria-valuenow="356"
       tabindex="0" title="拖拽调节面板宽度（双击重置为默认宽度）">
    <span class="wf-insp-width-tip" id="wf-insp-width-tip">356px</span>
  </div>
  <div class="wf-insp-content" id="wf-insp-content"></div>
</aside>
```
Always write dynamic inspector HTML into `#wf-insp-content` (never `#wf-inspector.innerHTML`) so pointer drag is never interrupted by polling or re-renders.

### Zero-Overlap CSS Corridor Formulas
Given `#wf-minimap` (`left: 14px; width: 156px;` → left clear `184px`) and `#wf-inspector` (`right: 12px; width: var(--wf-insp-w)` → right clear `W + 26px`):

```css
.wf-shell { --wf-insp-w: 356px; }
.wf-shell.resizing-inspector { cursor: ew-resize !important; }
.wf-shell.resizing-inspector .wf-inspector,
.wf-shell.resizing-inspector .wf-hud-top,
.wf-shell.resizing-inspector .wf-dock-wrap { transition: none !important; }

.wf-inspector {
  position: absolute; top: 12px; right: 12px; bottom: 12px;
  width: var(--wf-insp-w, 356px);
  min-width: 280px;
  max-width: min(760px, calc(100% - 260px));
  z-index: 60;
}
.wf-inspector.hidden {
  transform: translateX(calc(var(--wf-insp-w, 356px) + 28px));
  opacity: 0; pointer-events: none;
}

/* Top HUD tracks inspector edge + 3 progressive compact tiers */
.wf-hud-top.with-inspector { right: calc(var(--wf-insp-w, 356px) + 24px); }
.wf-hud-top.compact-hud .wf-hud-brand span { display: none; }
.wf-hud-top.mid-hud .wf-llm-chip { display: none; }
.wf-hud-top.tight-hud .wf-stage-jumps,
.wf-hud-top.tight-hud .wf-hud-capsule .wf-dock-sep { display: none; }

/* Bottom Dock centers strictly between MiniMap (184px) and Inspector (W + 26px) */
.wf-dock-wrap.with-inspector {
  left: calc(50% + 79px - var(--wf-insp-w, 356px) / 2);
  max-width: calc(100% - var(--wf-insp-w, 356px) - 210px);
}
.wf-dock { max-width: 100%; overflow-x: auto; scrollbar-width: none; }
```

### JS Synchronization Hooks
1. `applyInspectorWidth(rawW, { persist })`:
   - Clamp `rawW` to `[280, Math.min(760, shell.clientWidth - 260)]`.
   - Update `shell.style.setProperty('--wf-insp-w', nextW + 'px')`, `aria-valuenow`, and `#wf-insp-width-tip`.
   - Toggle top HUD compactness against `availW = shellW - 14 - (inspectorHidden ? 14 : nextW + 24)`:
     - `compact-hud`: `availW < 980`
     - `mid-hud`: `availW < 860`
     - `tight-hud`: `availW < 700`
   - Update `getUsableViewport()` (`rightReserve = inspectorHidden ? 0 : inspectorWidth + 14`) and call `renderMiniMapViewport()`.
2. Bind `pointerdown` / `pointermove` / `pointerup` with `setPointerCapture`, `dblclick` to reset to `356px`, and `keydown` (`ArrowLeft` +24px, `ArrowRight` -24px, `Home` reset).
3. Re-clamp on `window.resize` and `fullscreenchange`.
