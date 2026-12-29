---
name: unslop-ui
description: Redesign and polish AI-generated ("vibecoded") dashboards and web app UIs using a crisp, high-craft minimalist design system (warm neutral sidebar, white canvas, strict 4px/8px spacing, restrained semantic color, structured cards, and clean visual hierarchy). Use whenever auditing, refactoring, or unslopping an existing dashboard or private web UI.
---

# Unslop UI — Dashboard & Web App Polish Skill

Use this skill when an AI-generated ("vibecoded") interface works functionally but looks generic, cramped, uneven, or noisy. Apply these rules systematically from layout and spacing down to micro-components.

## 1. Visual System & Design Tokens

Use a restrained, warm-neutral light surface hierarchy so content and semantic accents carry the visual weight.

```css
:root {
  /* Surfaces */
  --bg-canvas: #ffffff;
  --bg-sidebar: #f9f9f6;       /* subtle warm off-white, not sterile grey */
  --bg-tray: #f8f8fa;          /* grouped column / kanban container */
  --bg-active-pill: #ecebee;   /* selected nav item & active pill tab */

  /* Borders & Dividers */
  --border-hairline: #ececef;  /* 1px structural dividers & card borders */
  --border-connector: #e2e2e7; /* nested nav tree lines */

  /* Typography */
  --text-primary: #18181b;
  --text-secondary: #6b7280;
  --text-muted: #9ca3af;

  /* Semantic Accents (use sparingly) */
  --accent-orange: #e65a02;    /* primary brand/data highlight & active chart dots */
  --accent-blue: #1053cf;      /* category squircle */
  --accent-green: #149e46;     /* positive delta arrow & category squircle */
  --accent-charcoal: #222021;  /* neutral dark category squircle */
  --badge-success-bg: #e4f7ec;
  --badge-success-text: #149e46;
  --badge-neutral-bg: #f3f4f6;

  /* Radii */
  --radius-sm: 6px;            /* status pills, small icon buttons */
  --radius-md: 8px;            /* nav active pills, category squircles */
  --radius-lg: 12px;           /* inner cards */
  --radius-xl: 16px;           /* outer hero cards & grouped trays */
}
```

## 2. Layout & Spacing Discipline (Fix the Grid First)

AI-generated UIs almost always fail on inconsistent padding (`8px`, `12px`, `16px`, `24px` mixed randomly). Enforce a strict 4px/8px rhythm:

1. **Two-pane shell:** Fixed-width sidebar (`240px–260px`) in `--bg-sidebar` separated from the `--bg-canvas` main pane by a single `1px solid var(--border-hairline)` divider. No heavy drop shadows between panes.
2. **Consistent outer padding:** Use one horizontal padding value across the main header, hero section, tab bar, and content grid (e.g., `24px` or `32px`) so left edges snap to a single vertical axis.
3. **Top bar separation:** Place breadcrumbs and global actions in a dedicated top bar (`52px–56px` tall) with a full-width `1px` bottom hairline divider.
4. **Breathing room over density:** Give cards `20px–24px` internal padding and `16px–20px` gaps between sections. Never let labels collide with card borders.

## 3. Typography & Copy Hygiene

1. **Sentence case everywhere:** Use `Financial overview`, `Balance overview`, `Transactions`, `Accounts` — not aggressive Title Case or ALL-CAPS section headers in sidebars. Reserve uppercase (`11px`, `tracking-wider`, muted) strictly for tiny category micro-labels inside cards (e.g., `HOUSING`, `GROCERIES`).
2. **Tight heading tracking:** Give page titles (`22px–26px`, weight `600`) slightly tight letter-spacing (`-0.02em`). Pair with a single calm muted subtitle directly beneath without decorative em-dashes or filler punctuation.
3. **Tabular numerals:** Always apply `font-variant-numeric: tabular-nums` to KPIs, currency amounts, dates, and right-aligned counts.
4. **Distinct wordmark:** Use a clean brand mark + understated lowercase wordmark in the sidebar header, paired with a compact bordered collapse button (`«`) on the right.

## 4. Navigation & Sidebar Polish

1. **Collapsible sentence-case groups:** Replace loud all-caps sidebar headers (`TRANSACTIONS`) with sentence-case muted labels plus a subtle downward chevron (`Transactions ⌄`).
2. **Soft pill active state:** Highlight the active route with a subtle `--bg-active-pill` rounded rectangle (`8px` radius) and crisp dark text — no harsh left accent bars or heavy gradients.
3. **Tree-line hierarchy for nested items:** Connect sub-navigation items under a parent using a delicate `1px` curved vertical/L-shaped connector (`--border-connector`) and give each child its own clean `16px` outline icon.
4. **De-clutter counts:** Use plain, muted, right-aligned numerals (`12`, `8`, `5`) on sidebar rows instead of wrapping every single count in a heavy grey pill.
5. **Color-coded category squircles:** For distinct account/workspace/module buckets, replace generic monochrome outline icons with `24px–28px` solid rounded squares (`6px–8px` radius) in restrained semantic hues (`charcoal`, `blue`, `orange`, `green`) with crisp white icons inside.

## 5. Component Unslopping Patterns

### Hero KPI Cards
- **One hero metric per card:** Show the card title (with a small semantic icon), the large tabular figure (`32px–40px`, bold), and a clear muted label (`Total Balance`) directly underneath.
- **Move deltas out of the stack:** Place growth/change indicators (`↑ 8.2%`) in the **top-right corner** as a subtle neutral pill (`--badge-neutral-bg`) with a colored arrow (`--accent-green`) and dark text.
- **Cut competing sub-metrics:** Do not cram 3–4 secondary KPIs (Income / Expenses / Saved) along the bottom edge of the hero card. Replace that clutter with a lightweight visual trend (e.g., a muted dot-matrix or bar sparkline where only the peak/active window uses `--accent-orange`).

### Section Headers & Tabs
- **Inline header + pill tabs:** Combine the section title (`My Finances`) with a subtle vertical hairline divider and icon-led tabs (`Summary`, `Budget Board`, `Transactions`).
- **Pill active tab, not heavy underline:** Highlight the active tab with a soft rounded pill (`--bg-active-pill`) rather than a thick black bottom border.

### Cards & Lists Inside Grouped Trays
- **Nested surface depth:** Group related cards inside a subtle `--bg-tray` container (`16px` radius, `12px–16px` padding) with a clean header (icon + title + bordered count badge + `...` menu).
- **Three-zone card anatomy:** Every inner card (`--bg-canvas`, `1px solid var(--border-hairline)`, `12px` radius) follows one predictable vertical structure:
  1. **Top row:** Category icon + uppercase micro-label (`HOUSING`) on the left; soft tinted status pill (`Paid` in `--badge-success-bg` / `--badge-success-text`) on the right.
  2. **Body:** Clear item title (`Rent of October`) + bold tabular value (`$1,250.00`).
  3. **Footer:** Separated by a hairline `1px` top border, holding muted metadata (icon + due date left, status date right).

## 6. Motion & Micro-Interactions

Motion should clarify state changes and draw attention where restrained color leaves the viewport calm. Keep transitions fast, purposeful, and physics-clean (`180ms–320ms`, `cubic-bezier(0.22, 1, 0.36, 1)`) and always respect `prefers-reduced-motion: reduce`.

### Page & Widget Entrances
- **Staggered slide-up + fade-in:** When switching routes or tabs, enter main widgets with a subtle upward translate (`8px–12px` -> `0`) and opacity fade (`0` -> `1`), staggered by `35ms–50ms` per card so the layout feels snappy without sluggish waits.

### Chart & Data-Viz Choreography
- **Self-drawing strokes & axis growth:** Animate line/area paths left-to-right (`stroke-dashoffset`), grow vertical/diverging bars cleanly from the zero baseline, and layer stacked areas bottom-up.
- **Count-up hero figures & gauges:** Animate circular progress strokes and headline KPIs (`92%`, `$24,580`) with a brief ease-out count-up (`400ms–600ms`) on first view or filter change.
- **Cascading matrix & dot-grid waves:** For dense pill grids, issue heatmaps, or dot-matrix sparklines, populate columns in a quick left-to-right wave (`15ms–25ms` per column).

### High-Craft Hover & Filter Feedback
- **Spotlight on hover:** Hovering a chart bar, matrix square, or waterfall segment darkens/focuses the active mark, gently dims sibling marks (`opacity: 0.35–0.5`), and attaches a crisp floating tooltip with a directional pointer and exact tabular figures.
- **Morphing row actions:** In data tables, keep row actions quiet by default (subtle light-gray button like `Draft fix`) and morph the hovered row's button into a high-contrast primary state (`Fix ready` in `#18181B` with white text) so the table stays visually calm until inspected.
- **Interactive chart scrubbing & live filtering:** Support horizontal hover scrubbing across time-series previews that updates linked KPI numbers and fades contextual items in sync. When a filter changes, re-animate charts in place and dim non-matching series instead of snapping abruptly.

## 7. Unslopping Audit Checklist (Run Before Finishing)

Before finishing any UI refactor, verify every item:
- [ ] All spacing values come from the 4px/8px scale; left edges align across header, hero, and body.
- [ ] Sidebar uses a warm neutral tint (`--bg-sidebar`) and main canvas is crisp white (`--bg-canvas`) with `1px` hairline borders instead of heavy shadows.
- [ ] No loud ALL-CAPS sidebar section headers; headings use sentence case with tight tracking.
- [ ] Hero KPI cards focus on one primary number, with top-right pill deltas and no bottom-crammed stat rows.
- [ ] Nested navigation shows clear visual hierarchy (tree connectors + icons) and plain right-aligned counts.
- [ ] Status badges use soft tinted backgrounds (`6px` radius) rather than harsh saturated pills.
- [ ] All numbers and amounts use `tabular-nums`.
- [ ] Semantic color is reserved for meaning (category squircles, active chart points, status deltas), keeping 90%+ of the viewport calm neutral.
- [ ] Route/tab switches and chart updates use purposeful, staggered micro-motion (180ms–320ms) with prefers-reduced-motion respected.
- [ ] Interactive charts and tables spotlight the hovered element (dimming siblings, morphing quiet row actions into high-contrast buttons) with crisp tabular tooltips.
