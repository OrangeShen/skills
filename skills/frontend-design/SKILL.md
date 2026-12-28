---
name: frontend-design
description: Use when designing, building, or reviewing web UIs, landing pages, dashboards, or apps—covers visual direction, anti-AI-slop craft, color palettes, typography, 6 big-tech layout/spacing systems, and interaction quality.
---
# frontend-design

One skill for designing, building, and reviewing web UIs: visual direction, color, typography, layout and spacing, anti-AI-slop craft, landing pages, and interaction quality. This file is the router, the shared workflow, the core rules, and a fast review pass. The detailed rules, palettes, scales, term catalogs, and checklists live in `references/` and are loaded only when the task needs them.

Use it two ways: to build a new page, site, app, or design system, or to review an existing one. When reviewing, report each problem with a concrete fix.

## 1. When to load which reference

| Task | Load |
| --- | --- |
| Choosing, building, or reviewing a palette; dark mode colors; contrast; tinted neutrals and shadows; picking a ready-made theme | `references/color-palettes.md` — Isaac's color rules, Volkan's 10 ramps, Tamina's 12 WCAG AAA nature UI palettes, Zahra's 10 nature mood palettes, 12-item color checklist |
| Type hierarchy, measure, leading, tracking, line breaks, typefaces, perceived size, type scales, font loading | `references/typography-layout.md` — Cuvii's typography chapters (Part A) and where type meets layout (Part C) |
| Grids, spacing scales, breakpoints, safe areas, responsive adaptation; choosing and combining official systems; writing `DESIGN.md` and tokens | `references/typography-layout.md` — the 6 official big-tech layout/spacing systems, project-type pairings, anti-conflict rules, `DESIGN.md` + token workflow, 26-item checklist |
| A UI, landing page, site, app screen, or dashboard that looks generic or AI-generated; pre-ship visual QA | `references/anti-slop-and-landing.md` — Part A anti-AI-slop audit: direction, type, color, layout, cards, motion, copy, icons/imagery/data viz, audit checklist |
| Building a product landing page or official website with AI; imagery, motion, and copy for a marketing site | `references/anti-slop-and-landing.md` — Part B four-stage workflow (start → skeleton → visual tension → copy), plus notes on where Parts A and B differ |
| Interaction feel, responsiveness, state continuity, reliability, cognition, navigation, perception, ergonomics, accessibility, AI surfaces, error tolerance, design-system ethics | `references/craft-and-interaction.md` — Part A 130 bilingual UI/UX terms in 13 categories |
| Naming vague polish goals ("smoother", "cleaner", "more intuitive") precisely; checking interaction and system behavior | `references/craft-and-interaction.md` — Part B 12 software craft principles with a 12-item checklist |
| Naming a concrete UI pattern (layout, component, overlay, surface, text, state, or motion) and writing a precise UI prompt | `references/craft-and-interaction.md` — Part C, Isaac's 50 UI pattern words with copy-paste prompts, plus the 5-step prompt order Layout → Components → Surfaces → States → Motion |

Load more than one when the task spans them. For a full new page or a full review, read all four.

## 2. Unified design and build workflow

1. **Understand the product.** Write one plain sentence on what it does and for whom, then a short direction: character (two or three concrete words, never "clean", "modern", or "premium"), world (the place or material it belongs to), the hero of each view, and one signature detail.
2. **Pick one visual direction.** Use one strong reference site (or an existing brand) to set colors, variables, and mood. A pinned brand, reference, font, or palette wins over defaults, except the honesty rules.
3. **Pick 1–2 official layout/spacing systems** by project type:
   - Personal websites and mobile apps: Apple HIG + Material Design 3.
   - SaaS products and data dashboards: IBM Carbon + Ant Design.
   - Productivity and collaboration tools: Fluent 2 + Atlassian.
   One system owns the spacing scale; the other is mapped onto it.
4. **Establish `DESIGN.md` and unified tokens.** Record the direction, palette and semantic color roles, grid and gutters, one spacing scale, type scale with line heights and tracking, radii (nested radii concentric), control sizes, and breakpoints. In code, every color, spacing, radius, font size, and component size comes from those tokens.
5. **Build the skeleton before polishing.** Use proven modules (hero, bento or alternating rows, lists, tables) in a sensible reading order. Settle the overall color direction before tweaking local styles. Borrowed blocks must use the project's variables.
6. **Fill with restrained hierarchy, real palettes, and human copy.** Let space build structure before weight, color, or size. Keep chrome quiet (tinted neutrals, one rare accent) and put richness into one or two product-specific moments: real screenshots, imagery from the product's world, or a careful chart. Rewrite default copy until it sounds like a person. Keep motion restrained and purposeful.
7. **Design every state and interaction.** Hover, pressed, focus, selected, disabled, loading, error, and empty; visible instant focus rings; forgiving targets; Undo for reversible actions. Specify interactions with named craft terms rather than "smooth" or "polished".
8. **Verify with screenshots.** Render desktop (1280–1440) and mobile (375–390), plus the full page. Check alignment, whitespace, hierarchy, overflow, and mobile adaptation; fix and re-shoot until clean. If nothing was checked in a browser or from screenshots, say plainly that visual checks were not browser-verified.
9. **Deliver** the finished files, configuration, and verification, not just suggestions.

## 3. Core non-negotiable rules

**Color**
- One brand color, lots of neutrals; roughly 60% dominant, 30% secondary, 10% accent. Mute most colors; vivid color is for what needs attention.
- Shades come from one scale (50–900), not invented one by one. Name colors by role (`text-secondary`, `error`), not by look.
- One color for clickable things; status colors keep their meaning. Design every interactive state.
- Body text at least 4.5:1; large text, icons, focus rings, and field edges at least 3:1. Never rely on color alone. Hierarchy must still read in greyscale.
- Tint neutrals and shadows toward the brand or background; avoid pure `#000`/`#fff` surfaces. Dark mode is derived, not inverted: dark greys, lighter surfaces for depth, less saturated brights.
- No purple-to-blue or purple-to-pink gradients, gradient text, colored glows, blobs, or neon borders; no stock Tailwind swatches as the palette.
- Judge colors in place, next to their neighbors in the actual design, never as lone swatches.

**Typography and spacing**
- Space builds hierarchy first: a heading is closer to the content below than above; space within a group is smaller than between groups; prefer spacing over a divider after every row.
- Prose measure about 45–65ch, in `ch`; unitless `line-height` (about 1.5–1.6 for body, tighter for large headlines); don't clip descenders.
- Tighten large headlines slightly; open up small all-caps labels. Headings use `text-wrap: balance`, paragraphs `text-wrap: pretty`; join pairs with `&nbsp;`.
- Every text size at least 12px; mobile form inputs at least 16px. Muted text uses contrast-checked tokens, never lowered opacity. `tabular-nums` for figures that change or compare.
- Match mixed fonts by x-height, not px. Load fonts with `font-display: swap` plus a metric-matched fallback; subset or split with `unicode-range`.
- Exactly one spacing scale and one grid; semantic tokens only; no raw one-offs like `margin: 13px`. Align on shared edges; use indentation deliberately for subordination.
- Touch targets at least 44×44 (iOS/web) or 48×48 (Android). Respect safe areas; adapt by available space, not device assumptions; text resizing must not clip or overlap.

**Anti-AI-slop**
- The result must be recognizably this product: run the template test by swapping in a competitor's name.
- Don't swap one trend for another (glass, grain, neon, or a bento grid instead of gradients). Keep what works.
- No default three-up icon card grids, nested cards, side stripes, eyebrows, tracked-caps labels, middle-dot meta, glued arrows, or emoji icons. One icon set.
- Hero: not title, lede, and actions stacked on one center line; headline, one sentence, primary action, and visual focal point visible at 1280x800.
- Motion: never `transition: all` or layout-property animation; no loops, pulsing, or decorative motion; `prefers-reduced-motion` fallback; content visible without JS.
- Copy: no hype words, exclamation marks, or greeting headlines; buttons name their action. Never invent metrics, testimonials, logos, or success states; label samples.
- No horizontal scroll from 320 to 1920; nothing clipped or overlapping; mobile keeps the primary action reachable.

**Interaction craft**
- Name the mechanism instead of asking for "smooth" or "polished": pick the exact terms from the craft reference as acceptance criteria.
- Forgive normal slips (coyote time, hit slop); confirm meaningful actions with a deliberate beat; show structure or progress instead of a blank spinner; update safe actions optimistically with clean rollback.
- Keep the core flow working when a secondary service fails; show essentials first and disclose advanced options on demand; labels use the user's goal words.
- Manage focus: trap it in dialogs and return it on close. Honor `prefers-reduced-motion`, `:focus-visible`, and non-color-only encoding.
- Undo over confirmation for reversible actions; intentional friction only for irreversible ones. Ignore Enter while an IME composition is active.
- Requests, loaders, and jobs must reach a terminal state; critical writes must be read-your-writes; verification must report counts, not vacuous passes.

## 4. Unified review checklist and output format

Fast top-level pass. For each area that applies, then run the detailed checklist in the reference.

1. **Direction:** Is there a written direction from the product, and does the result follow it rather than a default look? Does the template test pass? → `references/anti-slop-and-landing.md`
2. **Color:** One brand color and neutrals, 60-30-10, one scale, role names, one clickable color, all states, derived dark mode, contrast, greyscale test? → `references/color-palettes.md` (12-item checklist)
3. **Typography and layout:** Squint test, heading spacing, proximity, measure, leading, rags, fonts and loading, one spacing scale and grid from `DESIGN.md`, alignment, touch targets, safe areas, text resizing? → `references/typography-layout.md` (26-item checklist)
4. **Anti-slop and landing:** No gradient/glow/card-grid/eyebrow/emoji tells; hero fits at 1280x800; real imagery; restrained motion; human copy; no invented proof; landing page went through start → skeleton → visual tension → copy? → `references/anti-slop-and-landing.md`
5. **Interaction and craft:** States, focus, forgiveness, feedback, latency, resilience, accessibility, and honest verification, diagnosed with the named terms? → `references/craft-and-interaction.md`
6. **Verification:** Desktop and mobile screenshots rendered and checked, fixes re-verified?

**Output when reviewing:** list each problem with where it lives, the rule or named term it breaks, and a concrete fix (which token, scale step, spacing, or state). End with the top one or two changes that would help most. Say plainly when a screen has no problems in an area.

## 5. Quick anchors (details in the references)

**Layout/spacing systems and what each contributes** (`references/typography-layout.md`)
- Apple HIG Layout: safe areas, layout guides, size classes, Dynamic Type, alignment and indentation.
- Material Design 3: canonical layouts (feed, list-detail, supporting pane) across compact, medium, expanded.
- Fluent 2: 4px base unit, global ramp 0–56px, 12-column grids, six breakpoints.
- IBM Carbon: 2–64px core spacing scale (tokens to 160px), 2x Grid, Stack.
- Atlassian: 8px base unit, tokens 0–80px, negative tokens, small/medium/large usage ranges.
- Ant Design: 24-column grid, 8px base unit, 1440 design board, left-right and top-bottom adaptation.

**Palette sources** (`references/color-palettes.md`)
- Volkan: 10 ramps (Paper, Stone, Slate, Graphite, Indigo, Sky, Coral, Amber, Sage, Crimson).
- Tamina: 12 nature UI palettes, 6 light and 6 dark, all WCAG AAA.
- Zahra: 10 nature mood palettes for mood, illustration, charts, and brand exploration; Moon Mist fails text contrast.

**Landing-page stages** (`references/anti-slop-and-landing.md`, Part B)
1. Start: lock the visual direction from one reference before any frontend code.
2. Skeleton: refine the layout slowly; this stage can't be skipped.
3. Visual tension: real imagery and restrained motion.
4. Copy: remove the AI feel until it sounds like a real person.

**Craft vocabulary categories** (`references/craft-and-interaction.md`, Part A)
Feel & interaction precision (16) · Responsiveness & motion (14) · State & continuity (10) · Architecture & reliability (12) · HCI & cognition (14) · Information architecture & navigation (8) · Visual perception & attention (11) · Ergonomics (6) · Visual craft & typography (13) · Accessibility (6) · AI interaction design (8) · Error tolerance & feedback (6) · Design systems & ethics (6).

**Twelve craft principles** (`references/craft-and-interaction.md`, Part B)
Coyote Time · Hitstop · Impact Frame · Perceived Latency · Optimistic UI · Graceful Degradation · Progressive Disclosure · Information Scent · Liveness · Deadlock Freedom · Linearizability · Vacuously True.

**50 UI pattern words** (`references/craft-and-interaction.md`, Part C)
Layout · Components · Overlays · Surfaces · Text · States · Motion. Prompt composition order: Layout → Components → Surfaces → States → Motion.

## 6. Precedence when sources differ

- A pinned brand, reference, font, or palette overrides generic defaults, except honesty rules (no invented proof).
- When the anti-slop audit and the landing-page workflow pull apart (parallax and looping accents, centered heroes, block libraries, vague "premium" feedback), follow the context notes at the end of `references/anti-slop-and-landing.md`.
- Measure: comfortable prose is 45–65ch; the anti-slop audit allows up to 75ch. Prefer 45–65ch unless the design calls for wider.
- Small text: dense app UI may use fine steps from about 11px in its type scale, but no rendered text goes below 12px.
