# Visual QA Checklist & Anti-Patterns

Every pitfall below was caught and resolved in real browser E2E inspections. Audit all of them before completing any UI built with this skill.

---

## Common Pitfalls & Mandatory Fixes

| Pitfall | Symptom | Mandatory Fix |
|---|---|---|
| **Legacy `tbody tr:hover` white flash** | Base light-theme rule `tbody tr:hover { background: #f8fafc }` bleeds through translucent `td` (`rgba(255,255,255,0.025)`), turning hovered rows blinding white with unreadable pale text. | Explicitly set `table tbody tr:hover { background: rgba(255,255,255,0.055) !important; }` AND `table tbody tr:hover td { background: transparent !important; color: #f7f8f8 !important; }`. Never hover-highlight `thead tr` or empty-state rows (`tbody tr:has(.empty):hover`). |
| **Transparent `thead th` scroll bleed** | Scrolling a long table lets body rows bleed awkwardly under a 2.5% alpha `<th>`. | Give `table th` `position: sticky; top: 0; z-index: 2; background: rgba(13, 15, 20, 0.94);`. |
| **AI Dashboard "Rainbow Soup"** | Purple/cyan radial aurora gradients, 8-color KPI top stripes, multi-colored action buttons, glowing badges. | Strip all decorative color gradients. Use `#000000` + whisper silver/ice sheen, 1 white primary CTA, monochrome smoked-glass secondary buttons, single `#93c5fd` accent, and flat `6px` semantic dots. |
| **Glass-on-Glass Muddiness** | Putting blurred translucent sub-cards inside a blurred inspector drawer causes milky low-contrast text. | Apply `backdrop-filter` ONLY to outer shell containers. Inside drawers/cards, separate sections with `1px solid rgba(255,255,255,0.065)` hairlines and `.lg-kv-table` key-value rows. |
| **Unreadable 40% Default Canvas Zoom** | Calling `fitOverview()` on mount shrinks cards so text becomes unreadable blobs. | Default to `~92%` native zoom centered on the active stage; expose `1:1`, `Fit Overview`, stage-jump pills, and an interactive MiniMap. |
| **Agent Title Ellipsis Truncation** | Sharing one flex row between `.wf-agent-title` and `.wf-st` status pill truncates Chinese/long titles (`5. 自动复测门禁 ...`). | Use a 2-tier header: Row 1 = icon/step + status pill; Row 2 = dedicated full-width title (`white-space: nowrap`, zero clipping). |
| **HUD / MiniMap / Dock / Inspector Overlap** | Top HUD wraps into 2 rows covering upstream cards, or bottom Dock collides with MiniMap/Inspector, or rightmost `全屏画布` button clips when Inspector widens. | Enforce single-row `#wf-hud-top` (`height <= 42px`), compute `--wf-insp-w` corridor offsets for both HUD and Dock, and trigger progressive `compact-hud` (`<980px`) → `mid-hud` (`<860px`) → `tight-hud` (`<700px`) classes. |
| **Fake Fullscreen (`inset: 12px`)** | Canvas fullscreen mode leaves visible borders/margins instead of edge-to-edge viewport. | Use `position: fixed !important; inset: 0 !important; width: 100vw !important; height: 100vh !important; border-radius: 0 !important;` plus Fullscreen API and `Esc` exit. |
| **Re-render Destroys Resizer Handle** | Writing `inspector.innerHTML = ...` kills the drag handle mid-drag or during polling. | Mount `#wf-insp-resizer` as a persistent sibling of `#wf-insp-content`; only mutate `#wf-insp-content.innerHTML`. |
| **Internal Traceability Leaking to UI** | Rendering internal doc-audit / prompt-trace sections in user-facing cards/drawers clutters the UI. | Keep doc/spec verification strictly as internal self-checks unless the user explicitly asks to display citations in the UI. |

---

## 10-Point Browser E2E Verification Rubric (`1440×900`)

Run this verification before reporting completion:

1. **Zero Runtime Errors**: HTTP `200`, `0` JS console errors, `0` failed network requests.
2. **Typography & Contrast**: Inspect screenshots directly — verify primary `#f7f8f8` headings, `#d0d6e0` body, `#8a8f98` secondary labels, and `tabular-nums` alignment are sharp against `#000000`.
3. **Liquid Glass Optics**: Confirm frosted translucency + subtle top specular rim on header, HUD capsules, cards, and drawer, with flat hairline-separated interior sections (no glass-on-glass).
4. **Table Hover Check**: Hover data rows in every table view — verify subtle dark highlight (`rgba(255,255,255,0.055)`), zero white flash, legible text, and sticky dark header.
5. **Single-Row HUD**: Measure `#wf-hud-top` height `<= 42px` with zero clipped buttons.
6. **Zero Bounding-Box Overlaps**: Verify `0` overlap between `HUD ↔ Inspector`, `MiniMap ↔ Dock`, `Dock ↔ Inspector`, and `Card ↔ Card`.
7. **Untruncated Card Titles**: Verify every primary card title renders completely with zero `...` ellipsis clipping.
8. **Resizable Inspector**: Drag `#wf-insp-resizer` wider (`>500px`) and narrower (`~300px`), reload to confirm `localStorage` persistence, double-click to verify reset to `356px`, and confirm zero HUD/Dock overlap at widened widths.
9. **True Fullscreen & Controls**: Verify `1440×900` (`x=0, y=0`), test expand-all / collapse-all / `1:1` / `Fit` / stage jumps / hover lineage highlighting, and verify `Escape` cleanly exits back to embedded view.
10. **Accessibility Media Queries**: Confirm stylesheet includes `prefers-reduced-transparency`, `prefers-contrast`, `prefers-reduced-motion`, and `:focus-visible` outlines.
