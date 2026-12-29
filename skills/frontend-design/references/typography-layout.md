# Typography, layout grids, and spacing systems

Part of the `frontend-design` skill. Load this for typography, visual hierarchy, type scales, font loading, or layout grids and spacing systems (Cuvii's typography principles with 6 official big-tech layout/spacing standards).

Typography principles from Cuvii, "Typography / Notes by Cuvii": https://cuvii.dev/notes/typography/
Layout and spacing systems from Jack (@Jackmudr), "6 official big-tech design guidelines" (X, Dec 25, 2026): https://x.com/Jackmudr/status/2136139188940710142
The six official docs linked in that post: [Apple HIG Layout](https://developer.apple.com/design/human-interface-guidelines/layout) · [Material Design 3 Canonical Layouts](https://m3.material.io/foundations/layout/canonical-examples/overview) · [Fluent 2 Layout](https://fluent2.microsoft.design/layout) · [IBM Carbon Spacing](https://carbondesignsystem.com/building-blocks/foundations/spacing/overview) · [Atlassian Spacing](https://atlassian.design/foundations/spacing/) · [Ant Design Layout](https://ant.design/docs/spec/layout/)

Text carries most of the information in most apps, and people read a page's structure before they read a word of it. This skill covers both halves of that structure: **typography** (hierarchy, measure, leading, type scale, fonts) and **layout** (grids, spacing scales, alignment, responsive behavior).

Use it two ways: to build a new page or design system (start from the rules below, pick one or two layout systems, and write the decisions into `DESIGN.md`), or to review an existing UI. When reviewing, go through the checklist at the end and report each problem with a concrete fix.

---

## Part A. Typography

### 1. Typography and page structure
People can read structure without reading text. Zoom out on an article until no word is legible: you can still pick out the headings and tell where one section ends and the next begins. Open a book in a language you can't read: you can still find the start of a chapter, pick out a quotation, and spot a footnote. Design for that zoomed-out read.

- **The space around a heading.** A heading sits closer to the paragraph below it than to the one above. Reverse the two spaces and the heading starts to look like the last line of the previous paragraph.
- **Space alone can mark a heading.** Set a heading in the same size and weight as the body text: a little more space above it is often enough to show where the next section begins.
- **Margins mark a change of voice.** A long quotation set in smaller type with wider margins shows where it begins and ends even without quotation marks. An extra margin on either side can show that the next few lines belong to a different speaker.
- **Column width follows the content.** A map may need the full width of the page; the paragraphs describing it are easier to follow in a much narrower column. Don't stretch prose to fill a wide layout.
- **Longer lines need more leading.** As lines get longer, it gets easier to lose your place on the way back to the left margin. A little extra space between lines helps you find the right one.
- **The squint test (page in black and white).** Blur the page until the letters disappear and count the shades of gray:
  - A bold heading looks almost black.
  - A long paragraph looks like a gray rectangle.
  - Short lists leave more white showing.
  - A wide gap marks the start of a new section.
  If the blurred page is one uniform gray, the structure isn't visible yet.

### 2. Visual hierarchy
Typography is about getting information across and directing attention. With clear hierarchy, people can tell at a glance where to look and what to skip.

- **Two levers.** Build hierarchy with **styling** (size, weight, color) and **space** (indentation, position, spacing). Both serve structure first, aesthetics second.
- **Don't pull every lever at once.** Pile too many text styles into one place and everything looks important, so nothing stands out. Change one or two things per level.
- **Space can do the whole job.** Headings and body text can share the same size, weight, and color; spacing and indentation alone are enough to set them apart.

| Lever | What it changes | Use it when |
| --- | --- | --- |
| Space (spacing, indentation, position) | Grouping and structure | First. Establish groups and section breaks before styling anything. |
| Weight | Emphasis without changing size | A heading or key phrase must stand out inside dense UI. |
| Color | Emphasis or de-emphasis (primary vs. secondary text) | Supporting text, metadata, labels. |
| Size | Rank between levels | Section and page titles, display text. |

**Worked example (from the notes).** An H4 "Handoff checklist" is 15px / weight 600, the same size as the 15px body and the same weight as a bold phrase in the paragraph below. It still reads as a heading because there is **22px of space above it and 6px below**, so the eye groups it with the paragraph that follows.

**Proximity.** We group things that are close together. Leave less space within a group than between groups.

| Relationship | Example spacing |
| --- | --- |
| Label → its description (within a group) | 4px |
| One setting → the next setting (between groups) | 24px |
| Heading → the content it introduces | 6px |
| Previous content → next heading | 22px |

With a 4px / 24px split, it's clear which lines go together without a single divider. **Prefer spacing over divider lines:** generated UIs tend to put a divider after nearly every row. Group with space instead, and add more space between groups.

### 3. Spacing and rhythm (measure, leading, tracking)
**Measure (line length).**
- Cap the width of text columns, for example `640px` for `16px` text. On wide screens, long lines make it easy to lose your place and read the same line twice.
- **Butterick's rule of thumb:** for comfortable reading, the lowercase alphabet should fit across the column two or three times. In 16px Inter that is roughly **450px to 660px**, or **45ch to 65ch**.
- Tailwind Typography caps its prose column at `65ch`, the upper end of that range.
- Prefer `ch` over `px` for text widths: `1ch` is the width the font reserves for the digit 0 (many letters are narrower, so a line of English at 65ch usually holds more than 65 characters), and the width scales with the type. Raise the font size from 16px to 20px and a full line still holds roughly the same number of characters.
- The wider the column, the more leading it needs.

```css
.prose { max-width: 65ch; }          /* comfortable reading column */
.prose-narrow { max-width: 45ch; }   /* lower end of the comfortable range */
```

**Line height (leading).**
- Line height is the distance from one baseline to the next. The baseline is the invisible line the letters sit on.
- **Use unitless `line-height`.** A fixed value such as `24px` keeps baselines the same distance apart as the font grows, so bigger letters get less white space between lines. A unitless value scales with the font size.
- **Tune leading to size.** `1.5` is comfortable for a paragraph but leaves the two lines of a large headline too far apart. Large headlines want tighter leading (the notes use `1.06` for a 48px headline).
- **Don't clip descenders.** The strokes of `p`, `y`, and `g` dip below the baseline. If a button or label uses `overflow: hidden`, too little line height can cut them off.

**Tracking (letter-spacing) and kerning.**
- Tracking adds or removes the same amount of space between all letters in a stretch of text (`letter-spacing`). Kerning adjusts the space between one particular pair of letters (for example `AY` in `AWAY`, or the `o` under the crossbar of `T` in `Today`).
- At large sizes, even a small gap between letters is easy to spot: tighten headlines (the notes use `letter-spacing: -0.03em` on the 48px headline).
- Small all-caps labels look cramped at default tracking: open them up (the notes use `letter-spacing: 0.09em`).

| Text | Size in example | Line height | Tracking |
| --- | --- | --- | --- |
| Small all-caps label | 11px | 1.5 | +0.09em |
| Large headline | 48px | 1.06 | −0.03em |
| Body paragraph | 15px | 1.5–1.6 | about −0.011em (notes' demo) |

**Typographic color.** Squint at a paragraph and it looks like a patch of gray. More tracking or more line height makes that gray lighter even though the letter color hasn't changed. The weight of the strokes and the space within and between letters both contribute.
- If the spacing is right but the paragraph still looks too dark, try a lighter weight. Sometimes `500` is a touch too heavy and `400` a touch too light.
- With a **variable font** (one file holding a range of weights or widths, often smaller than separate font files), you can pick any weight in between. Linear's body text uses `450`.
- If you keep rereading the same sentence, narrow the column a little, then give the lines more room.

### 4. Paragraph typesetting (rag, justification, line breaks)
- **Rag.** The uneven right edge of a left-aligned paragraph. A little variation in line length looks natural; what stands out is a **deep notch** (one line ends much earlier than its neighbors) or a **staircase** of successively shorter lines.
- **Why rags happen.** Browsers typically break lines greedily (first fit): they fill one line with as many words as fit, then move on, and never go back to reconsider a line already set. Moving one word down from the previous line can make two lines nearly even. A one-pixel change in column width can move a whole word up a line.
- **Justification (`text-align: justify`)** puts the extra space at the end of a line between the words. A line of four words has only three gaps to stretch. If the gaps on a justified line look unusually wide, check where the line above it breaks: packing one more word onto the line above leaves fewer words, and wider gaps, below. Print can fine-tune spacing line by line; the web can't, because the same text must fit many screen sizes.
- **Keep words together** with a nonbreaking space (`&nbsp;`): both words move to the next line if there is only room for one (for example `16&nbsp;px`, a name, or a number and its unit). Use `<br>` only for a deliberate manual break.
- **Runts (widows/orphans).** A single word left alone on the last line of a heading or paragraph. In CSS, `widows` and `orphans` control how many lines of a paragraph stay together at a page or column break.
- **`text-wrap`** lets the browser adjust earlier line breaks as the column changes width:

| Value | Use for | Effect |
| --- | --- | --- |
| `text-wrap: balance` | Headings and other short blocks | Evens out line lengths; a two-line heading gets lines of roughly the same length. |
| `text-wrap: pretty` | Paragraphs | Reconsiders earlier breaks (how far back varies by browser) to keep the last word from sitting on a line of its own. A short last line is otherwise natural. |

- **Landing-page headlines:** where the break falls can matter more than balance. Keep phrases intact and give each sentence its own line, even if one line is much shorter.
- **Tools.** Fixing line breaks by hand gets old fast. For left-aligned text, **Good Rag** looks at the whole paragraph and nudges line breaks, letter spacing, and word spacing until the right edge evens out. **Justif** does something similar for justified text, choosing breaks across the whole paragraph so one line is less likely to end up full of wide gaps.

```css
h1, h2, h3 { text-wrap: balance; }
p, li { text-wrap: pretty; }
.nowrap-pair { white-space: nowrap; } /* or use &nbsp; in the markup */
```

### 5. Choosing a typeface
- **Judge a whole screen, not a specimen.** A typeface can look beautiful on the foundry's site, where a few words fill the page in a layout chosen to show off the letterforms, and feel wrong in a menu. Set an entire screen in it and look at how the letters fit together, how dark the paragraphs look, and how easily you can pick out the headings.
- **Check the smallest labels** in menus and tabs. Can you tell a capital `I`, a lowercase `l`, and the digit `1` apart? In some typefaces `r` and `n` sit so close that "morning" looks like "moming".
- **Monospace** for code, keyboard shortcuts, and version numbers, so characters line up in a column. If you only need digits to line up, use `font-variant-numeric: tabular-nums` in a proportional font that supports it.
- **Between mono and proportional:** iA Writer's three fonts differ mainly in letter widths. In Mono, `i` is as wide as `m`; Duo gives `m` and `w` 50% more room; Quattro keeps those wider letters and halves the width of `i` and `l`. For longer pieces, Quattro is much easier to read than Mono.

| Category | Suggested starting points |
| --- | --- |
| UI sans (good places to start) | Inter, Geist |
| Sans serif | Inter, Geist, Söhne, Allo, PP Neue Montreal, Suisse Int'l |
| Serif | Halant, Lora, Newsreader, Tiempos Text, PP Editorial New, Season Mix, ABC Arizona Serif, Signifier |
| Monospace | Berkeley Mono, Söhne Mono, Paper Mono, Operator Mono, MonoLisa |

### 6. Perceived size (x-height and optical matching)
- `font-size` is the side of the **em square**, not the height of any letter. How much of that square a letter fills is up to the type designer, and some strokes extend beyond it.
- **x-height** is the distance from the baseline to the top of a lowercase `x`. Letters like `a`, `e`, and `o` are about that tall and appear so often that a small x-height difference changes how big a whole paragraph looks.
- Same `16px`, different apparent size: Inter x-height about **8.7px**, Atkinson Hyperlegible Next **7.9px**, Halant **7.3px**, Newsreader **7.1px**. Inter looks noticeably bigger than Halant at 16px; matching x-heights brings them close (Halant at about **19.2px**). Even at the same x-height, lines can end in different places because widths differ.
- **Match by eye across fonts.** When pairing fonts (serif headings with sans body, or inline code), adjust sizes until they *look* the same size, not until the px values match. Example: next to 16px Inter, 16px Paper Mono looks a little too big and heavy; 14px code sits better.

### 7. Type scales
- Dense desktop apps use **fine steps at the small end**. Craft Agents runs from `11px` up to `16px` one pixel at a time; those six sizes cover almost everything from keyboard shortcuts to reply text. Its only larger sizes are `20px` (Settings headings) and `30px` (large serif titles).
- Example roles in Craft Agents: 12px labels and files, 13px tool calls, 14px panel title, 15px reply. Tool calls are easy to skim at **13px / 18px line height**; a multi-paragraph reply is **15px / 24px**. Two pixels of font size, six of line height.
- Default Tailwind goes 12 → 14 → 16px (16px root). Craft Agents fits five sizes into that range.
- Linear's regular size is **15px**, with 13px, 12px, and 11px below it; Tailwind only has 14px and 12px under 15px.
- **Starting point for dense UI:** `11px`, `13px`, `14px`, `15px`, then adjust sizes and line heights once real text is on screen. Even with the same typeface, a little more or less leading changes the feel of the whole app.
- Marketing and editorial pages can use larger, coarser steps; dashboards, dev tools, and collaboration apps usually need the finer small-end steps.

| Context | Suggested scale behavior |
| --- | --- |
| Dense app UI (dashboards, dev tools, issue trackers) | 1px steps between about 11px and 16px; few large sizes (e.g. 20px, 30px) |
| General web UI | Tailwind-like 12 / 14 / 16px may be enough |
| Long-form reading | Comfortable body size, measure 45–65ch, generous leading |

### 8. Font loading
- **FOUT** (flash of unstyled text): with `font-display: swap`, the browser shows a fallback almost immediately, then swaps to the web font. **FOIT** (flash of invisible text): text stays invisible while the web font loads.
- **Layout shift.** The same text can be a few pixels wider or narrower in the web font than in the fallback, which changes where lines wrap and shifts the content below (in the notes' example, a heading drops from two lines to one and the paragraph moves up 24px). Cumulative Layout Shift (CLS) measures these unexpected shifts.
- **Metric-matched fallback.** Adjust the fallback in `@font-face`: `size-adjust` brings its average letter width closer to the web font's; `ascent-override` and `descent-override` adjust the space above and below the baseline. Safari added those two overrides only in version 27.3, so older versions use `size-adjust` alone. Individual letters still differ, but line breaks are more likely to stay put.
- **Smaller files arrive sooner.**
  - **Subsetting:** on a landing page with fixed copy, keep only the characters you use.
  - **`unicode-range`:** when copy changes often, split the font into files and declare which code points each covers. An English article may only need the Latin subset.
  - Watch for stray characters triggering extra downloads: a language menu showing "Ελληνικά" can pull the whole Greek subset. Setting that menu in a system font avoids the extra request.
- Preload only the one or two font files needed for first paint, and use `font-display: swap` together with a metric-matched fallback.

```css
@font-face {
  font-family: "Brand Sans";
  src: url("/fonts/brand-sans-latin.woff2") format("woff2");
  font-display: swap;
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+2000-206F; /* Latin subset */
}
@font-face {
  font-family: "Brand Sans Fallback";
  src: local("Arial");
  size-adjust: 105%;
  ascent-override: 92%;
  descent-override: 24%;
}
body { font-family: "Brand Sans", "Brand Sans Fallback", sans-serif; }
.lang-menu { font-family: system-ui, sans-serif; }
```
(The override percentages are placeholders; compute them for your actual font pair.)

---

## Part B. Layout and spacing systems

### 9. The six official systems

| # | System | Official doc | What it contributes | Spacing / grid characteristics |
| --- | --- | --- | --- | --- |
| 1 | Apple — Human Interface Guidelines (Layout) | https://developer.apple.com/design/human-interface-guidelines/layout | Layout, whitespace, visual hierarchy, and adaptation across devices | No fixed px scale on the layout page. Safe areas, layout guides and standard margins, size classes (compact/regular), Dynamic Type, alignment and indentation for hierarchy. |
| 2 | Google — Material Design 3 (Canonical layouts) | https://m3.material.io/foundations/layout/canonical-examples/overview | Responsive layouts across phone, tablet, and desktop | Canonical layouts (feed, list-detail, supporting pane) for compact, medium, and expanded breakpoints; scaffold regions: bars, rails, panes. |
| 3 | Microsoft — Fluent 2 (Layout) | https://fluent2.microsoft.design/layout | Unified spacing rules that control component relationships and hierarchy | **4px base unit**; global spacing ramp 0–56px including 2, 6, 10 for icon alignment; 12-column grids common; six breakpoint size classes. |
| 4 | IBM — Carbon Design System (Spacing) | https://carbondesignsystem.com/building-blocks/foundations/spacing/overview | Information-dense pages and enterprise apps | **2px to 64px** core spacing scale (tokens continue to 160px); multiples of 2, 4, and 8; complements the 2x Grid; Stack component. |
| 5 | Atlassian — Design System (Spacing) | https://atlassian.design/foundations/spacing/ | Global spacing management for complex projects, so dozens of pages keep one visual style | **8px base unit** (`space.100`); tokens 0–80px with 2/4/6px fractions; negative space tokens −2 to −32px; small / medium / large usage ranges. |
| 6 | Ant Design (Layout) | https://ant.design/docs/spec/layout/ | Admin consoles, data dashboards, SaaS | **24-column grid**; 8px grid base unit; common scales are multiples of 8; 1440 design board; left-right and top-bottom adaptation. |

**Details from the official docs**

*Apple HIG Layout*
- Order content by importance: people read top to bottom and leading to trailing, so put the most important items near the top and leading side. Prefer system components that adapt to right-to-left languages.
- Align elements to make them easier to scan; use indentation to convey hierarchy (indented items read as subordinate).
- Group related items with negative space, container shapes, or separators. Use progressive disclosure to keep layouts clean.
- Respect system safe areas, margins, and layout guides. Layout guides apply standard margins and can restrict text width for readability.
- Decide layout from **size classes** (compact/regular, horizontal and vertical), not device type or orientation. Keep functionality the same as size classes change.
- Support Dynamic Type: adjacent views may need to stack, rows may need to grow, so text isn't cropped.
- Preview on the largest and smallest layouts, multiple localizations, and text sizes.
- Platform notes: on macOS avoid controls or critical info at the bottom of a window; on tvOS inset primary content 60pt top/bottom and 80pt at the sides; in visionOS keep content horizontally centered at very large sizes.

*Material Design 3 Canonical layouts*
- **Feed:** cards in a configurable grid for a quick view of lots of content.
- **List-detail:** an explorable list beside the selected item's details, in two side-by-side panes.
- **Supporting pane:** primary area (typically about two-thirds) plus a secondary supporting panel.
- Each has compact, medium, and expanded configurations. Build custom layouts on top of these or layer scaffold elements; the "levitate" strategy layers panes for focused tasks (cart, comments, creating an event).

*Fluent 2 Layout*
- Proximity signals relationship; space denotes groups without divider lines. Elements with more space around them read as more important; crowded elements can be overlooked.
- Global spacing ramp (base 4px; 2, 6, 10 exist for icon padding; space is measured from bounding boxes):

| Token | px |
| --- | --- |
| sizeNone | 0 |
| size20 | 2 |
| size40 | 4 |
| size60 | 6 |
| size80 | 8 |
| size100 | 10 |
| size120 | 12 |
| size160 | 16 |
| size200 | 20 |
| size240 | 24 |
| size280 | 28 |
| size320 | 32 |
| size360 | 36 |
| size400 | 40 |
| size480 | 48 |
| size520 | 52 |
| size560 | 56 |

- Use spacers for consistency, not blindly: in lists, adjust spacers to left-align text and center-align icons. Leave room for minimum touch targets: **44×44** (iOS and web), **48×48** (Android). Responsive spacing may change with device scale.
- Grid anatomy: columns, gutters (multiples of the base unit, may change at breakpoints), margins (fixed or percentage, may change at breakpoints), regions. Types: baseline, column (usually 12), manuscript (single text column for optimal line length), modular.
- Alignment: align objects centrally and text left when combining icons with content; central alignment concentrates focus.
- Breakpoints: small 320–479, medium 480–639, large 640–1023, x-large 1024–1365, xx-large 1366–1919, xxx-large 1920+.
- Responsive techniques: **reposition** (stack → row), **resize** (element size and page margins), **reflow** (one column → two), show/hide content, **re-architect** (e.g. list beside detail on wide screens).

*IBM Carbon Spacing*
- Scale uses multiples of 2, 4, and 8; small increments for detail inside components, larger ones for density between components.

| Token | px |
| --- | --- |
| $spacing-01 | 2 |
| $spacing-02 | 4 |
| $spacing-03 | 8 |
| $spacing-04 | 12 |
| $spacing-05 | 16 |
| $spacing-06 | 24 |
| $spacing-07 | 32 |
| $spacing-08 | 40 |
| $spacing-09 | 48 |
| $spacing-10 | 64 |
| $spacing-11 | 80 |
| $spacing-12 | 96 |
| $spacing-13 | 160 |

- Non-token options: `center`, `auto` (fluid asymmetric spacing), `gutter` (between the grid's columns). Stack gives equal gaps and lets parents own layout instead of child margins.
- More space around an element raises its perceived importance; higher-level headers get more surrounding space.
- Sections may be dense, but the whole page should not be crowded.
- FAQ: avoid values outside the scale; using the Carbon grid for horizontal spacing is encouraged; percentages (1/2, 1/3) are fine for dividing a page and for max/min widths; tokens don't change with screen size, but at a breakpoint you may jump a step (e.g. 16px padding at 1440px, 8px at 768px).

*Atlassian Spacing*
- 8px base unit; token suffix is the percentage of the base (`space.200` = 16px). Use tokens instead of raw px/rem.

| Token | px | Range |
| --- | --- | --- |
| space.0 | 0 | small |
| space.025 | 2 | small |
| space.050 | 4 | small |
| space.075 | 6 | small |
| space.100 | 8 | small |
| space.150 | 12 | medium |
| space.200 | 16 | medium |
| space.250 | 20 | medium |
| space.300 | 24 | medium |
| space.400 | 32 | large |
| space.500 | 40 | large |
| space.600 | 48 | large |
| space.800 | 64 | large |
| space.1000 | 80 | large |

- Negative tokens `space.negative.025` to `space.negative.400` (−2 to −32px) for breaking out of padding or overlapping; prefer a Bleed primitive first.
- Small (0–8px): icon–text gaps, padding of badges/icon buttons/table cells, gaps in button groups, input padding, title–description inside cards, trigger–menu gap. Medium (12–24px): padding of larger components like buttons, avatar–content gaps, spacing in less dense components. Large (32–80px): space between page content and layout elements (e.g. top of page to header).
- Layout guidelines: group by similarity (consistent spacing for lists/tables), group by proximity, create order and hierarchy with scale and whitespace, introduce visual rhythm (consistent spacing for peers, varied spacing to guide attention), and use **optical adjustment** within the scale to correct visual-weight imbalances.

*Ant Design Layout*
- Five aspects: unified canvas dimension, adaptation, grid unit, raster (grid), common scales.
- Unified design board width, e.g. **1440**. Mainstream widths: 1920, 1440, 1366, some 1280.
- **Left-right layout:** fix the left navigation, let the right work area scale. **Top-bottom layout:** set a minimum side margin; once the side blank reaches it, the center content scales.
- Grid base unit **8**; **24-column** grid. Example: at 1440 in a top-bottom layout, a 1168px content area is divided into 24 columns. Gutters are fixed while column widths flex.
- Handoff rules: define the dynamic layout area clearly; prefer even numbers; deliver the key numbers (gutter, column); define blocks by their beginning and ending columns.
- Common scales: all multiples of 8, a guide rather than a limit.

### 10. Choosing systems by project type
Don't load all six. Pick by project type:

| Project type | Pairing | Why |
| --- | --- | --- |
| Personal websites, mobile apps | **Apple HIG + Material Design 3** | Device adaptation, safe areas, size classes, and canonical responsive layouts across phone, tablet, desktop. |
| SaaS products, data dashboards | **IBM Carbon + Ant Design** | Carbon's 2–64px dense spacing scale plus Ant's 24-column grid for admin and dashboard layouts. |
| Productivity tools, team collaboration software | **Microsoft Fluent 2 + Atlassian** | Fluent's 4px ramp, grids, and breakpoints plus Atlassian's tokenized 8px-based spacing for consistency across many pages. |

### 11. Anti-conflict rules when combining one or two systems
- **One spacing scale per project.** Take the spacing tokens from one system (for the pairings above: Carbon for SaaS/dashboards, Fluent 2 for productivity/collaboration, and for personal/mobile sites pick one scale and record it). Use the second system for what it is best at (grid, canonical layouts, adaptation, safe areas), mapped onto that scale.
- **Map, don't mix.** If the second system suggests a value, snap it to the nearest step of the chosen scale. Never keep two parallel sets of spacing variables.
- **Semantic tokens only.** Components reference role tokens (`--space-inline-sm`, `--pad-page`, `--gap-section`), which point at scale steps. No raw `margin: 13px`, `gap: 7px`, or one-off paddings.
- **Same rule for radius, font size, and component sizes.** Define one radius scale (keep nested radii concentric: outer radius = inner radius + padding), one type scale, and one set of control heights. Don't borrow a button height from one system and a radius from another.
- **One grid.** Choose 12 or 24 columns and one gutter; don't nest conflicting grids.
- **Shared values are safe; odd ones aren't.** 4, 8, 12, 16, 24, 32px exist in nearly every system. Values like 2, 6, 10px exist only in some (Fluent, Atlassian, Carbon) and are for fine detail such as icon alignment.
- **Breakpoints:** pick one set and write it down. Tokens don't change value across breakpoints; jump a step on the scale instead.
- **Record every exception in `DESIGN.md`** with the reason (for example an optical adjustment).

### 12. Workflow: DESIGN.md, tokens, and screenshot verification
1. **Read the sources.** Read the official docs for the chosen one or two systems in full, together with the project's positioning, target users, and tech stack.
2. **Choose the system(s)** using the pairing table, and decide which one owns the spacing scale.
3. **Extract** grid layout, spacing scale, component alignment, visual hierarchy, whitespace principles, and responsive breakpoints.
4. **Write `DESIGN.md`** at the project root: chosen systems and why, grid and gutters, spacing scale and semantic tokens, type scale with line heights and tracking, radii, component sizes, breakpoints, typography rules from Part A, and the verification checklist.
5. **Unify Design Tokens** in code (CSS variables, theme config, or the framework's token layer). Replace arbitrary spacing, radius, font-size, and component-size values.
6. **Package the rules** as a reusable frontend design skill so later work reads `DESIGN.md` first.
7. **On every new or changed page:** read `DESIGN.md` first; after the change, render the page and take screenshots on **desktop and mobile**; check alignment, whitespace, visual hierarchy, and mobile adaptation; fix problems and re-shoot until clean.
8. Deliver the finished files, configuration, and verification, not just suggestions.

```css
:root {
  /* Example: Carbon-owned spacing scale (SaaS / dashboard pairing) */
  --space-01: 2px;  --space-02: 4px;  --space-03: 8px;  --space-04: 12px;
  --space-05: 16px; --space-06: 24px; --space-07: 32px; --space-08: 40px;
  --space-09: 48px; --space-10: 64px;

  /* Semantic roles */
  --gap-label-description: var(--space-02); /* within a group */
  --gap-group: var(--space-06);            /* between groups */
  --space-heading-above: var(--space-06);
  --space-heading-below: var(--space-02);
  --pad-page: var(--space-05);
  --grid-columns: 24;                      /* Ant Design grid */
  --measure-prose: 65ch;
}
@media (max-width: 768px) {
  :root { --pad-page: var(--space-04); }   /* jump a step, don't invent a value */
}
```

---

## Part C. Where typography and layout meet
- **Space builds hierarchy before type does.** Use proximity and heading spacing first; add weight, color, or size only where space isn't enough.
- **Measure belongs to the grid.** Prose columns follow the 45–65ch rule even when the grid is wide; maps, tables, and dashboards can use the full width. Fluent's manuscript grid makes the same point: a single text column keeps the optimal line length.
- **Leading and measure move together.** Wider columns need more line height.
- **Type scale and spacing scale share rhythm.** Dense apps use fine type steps (11–16px) and small spacing steps (2–8px) inside components, with larger spacing steps (24–64px) between sections.
- **Perceived size matters when fonts mix** in one layout (body + code, serif + sans): match x-heights by eye.
- **Font loading is a layout issue.** Unmatched fallbacks shift layout; metric overrides and subsetting keep it stable.

---

## Typography + Layout Review Checklist

**Structure and hierarchy**
1. Does the zoomed-out / squint view show headings, groups, and section breaks as distinct shades of gray?
2. Is each heading closer to the content below it than to the content above?
3. Is space within a group smaller than space between groups (e.g. 4px vs 24px)?
4. Are groups separated by spacing rather than a divider after every row?
5. Does each hierarchy level change only one or two levers (space, weight, color, size)?

**Paragraphs and rhythm**
6. Is prose capped around 45–65ch (about 450–660px at 16px Inter), ideally in `ch`?
7. Is `line-height` unitless, comfortable for body (about 1.5–1.6), and tighter for large headlines?
8. Are descenders unclipped in buttons, labels, and `overflow: hidden` containers?
9. Are large headlines slightly tightened and small all-caps labels opened up?
10. Are rags free of deep notches and staircases? Are headings set with `text-wrap: balance` and paragraphs with `text-wrap: pretty`?
11. Are pairs that must stay together joined with `&nbsp;`?
12. If text is justified, are there lines with unusually wide word gaps?

**Fonts**
13. Was the typeface judged on a full screen, and are `I` / `l` / `1` and `rn` / `m` distinguishable at the smallest label size?
14. Are code, shortcuts, and version numbers monospaced, or digits tabular where they must align?
15. Do mixed fonts look the same size (x-height matched), e.g. inline code slightly smaller than body?
16. Does the type scale have fine enough steps at the small end for dense UI?
17. Is there a metric-matched fallback (`size-adjust`, overrides), `font-display` chosen deliberately, and fonts subset or split with `unicode-range`? Any layout shift on swap?

**Layout and spacing**
18. Is one or two systems chosen for the project type (Apple + M3, Carbon + Ant, Fluent 2 + Atlassian)?
19. Does every spacing, radius, font-size, and component-size value come from the unified tokens in `DESIGN.md`?
20. Is there exactly one spacing scale and one grid, with the second system mapped onto them?
21. Are elements aligned on shared edges, with indentation used deliberately for subordination?
22. Do important elements get more surrounding space, and is the page not crowded overall even if sections are dense?
23. Are touch targets at least 44×44 (iOS/web) or 48×48 (Android)?
24. Are safe areas respected, and does the layout adapt by available space (size classes / breakpoints) rather than device assumptions?
25. Does text resizing (Dynamic Type / zoom) avoid clipping and overlap?

**Verification**
26. Were desktop and mobile screenshots rendered and checked for alignment, whitespace, hierarchy, and mobile adaptation, with fixes re-verified?

## Output when reviewing
List each problem found, the rule it breaks, and a specific fix (which token or scale step to use, which spacing to swap above/below a heading, which `text-wrap` value, which measure). End with the top one or two changes that would help most.

---

## References
- Oliver Reichenstein, *Web Design is 95% Typography*, iA, 2006.
- Matthew Butterick, *Practical Typography* — Line Length & Spacing; Summary of key rules.
- W3C CSS Inline & Text Layout Working Drafts.
- Richard Rutter, *Web Typography*.
- Nikita Prokopov, *Font size is useless; let's fix it*.
- Rasmus Andersson, *Inter*.
- Anmoldeep, *Invisible Work of Typography*.
- Preet Suthar, *How browsers break lines*.
- Jen Simmons, *Better typography with text-wrap pretty*, WebKit.
- Good Rag (left-aligned rag) and Justif (justified text).
- Official layout docs: Apple HIG, Material Design 3, Fluent 2, IBM Carbon, Atlassian, Ant Design (links at the top).

---

## CJK, Micro-Typography & Rendering Increments

Distilled incremental rules from @VaneAILab's 90 typography & grid terms (https://x.com/VaneAILab/status/2137849650187239562), deduplicated against the Cuvii notes and 6 design-system layout standards above:

### 1. CJK & Glyph Micro-Spacing
- **CJK golden measure (中文黄金行长):** Keep Chinese body copy at **25–38 characters per line** (complementing the 45–75ch Latin measure) for effortless scanning.
- **CJK–Latin spacing (中西混排留白):** Preserve a subtle ~1/4-em optical gap between Chinese characters and Latin letters/digits (`text-autospace: normal` where supported, or clean spacing tokens).
- **Full-width punctuation compression (标点挤压):** Compress adjacent full-width CJK punctuation (`font-variant-east-asian` / optical kerning) to eliminate hollow gaps at clause boundaries.
- **Cap-height icon alignment (大写字高对齐):** Align inline icons to uppercase **cap height** rather than the full line box so icons and titles sit visually level.
- **Ligatures & stroke contrast (连字与笔画对比度):** Enable standard ligatures (`fi`, `fl`) in display/editorial headings to prevent colliding strokes; use higher horizontal/vertical stroke contrast intentionally when aiming for editorial luxury.

### 2. Numeric & Table Micro-Typography
- **Micro-scaled currency symbols (货币符号缩微):** Slightly reduce and optically raise `$` / `¥` relative to the figure so the price itself dominates.
- **Oldstyle figures in prose (旧式数字):** Use oldstyle numerals (`font-variant-numeric: oldstyle-nums`) in long-form editorial prose so numbers blend into reading flow; keep `tabular-nums` for tables, KPIs, and live counters.
- **Thousands grouping (千分位微距):** Group large numbers with commas or thin spaces for instant scannability.
- **Multi-line clamping (多行行钳):** Clamp card summaries to a fixed line count (`-webkit-line-clamp: 2`) so sibling cards stay equal height without jagged rows.
- **Overflow & zero-width wrapping (零宽换行控制):** Guard long URLs, hashes, and technical identifiers with `overflow-wrap: anywhere` or `<wbr>` so they never blow out grid tracks.

### 3. Web-Font Rendering & Engineering
- **Trimmed inline metrics (行内指标对齐):** Use `text-box-trim` / `text-box-edge` (where supported) to strip font leading slack so button and pill labels sit truly centered.
- **Antialiased smoothing on macOS (抗锯齿平滑):** Apply `-webkit-font-smoothing: antialiased` on dark surfaces and thin-stroke UI text so macOS rendering stays crisp rather than overly heavy.
- **Retina hairline alignment (高分屏像素对齐):** Render delicate structural hairlines at `0.5px` on high-DPI displays where crisp editorial dividers are desired.
- **CJK font subsetting (字体子集化):** Subset custom CJK web fonts (or use unicode-range chunking) to cut payload size by ~90% instead of shipping multi-megabyte full font files.

### 4. Hierarchy & Grid Discipline
- **Strict size steps (字号断层):** Trim unnecessary intermediate font sizes—limit a page to **4–5 distinct size steps** so hierarchy reads immediately.
- **Card information ceiling (卡片信息减法):** Cap each card at **at most 3 visual hierarchy levels**; strip secondary clutter before adding dividers.
- **Baseline & Swiss grid rigor (基线网格与瑞士国际主义网格):** Lock cross-column text to a shared vertical baseline step and rely on strict alignment plus negative space rather than decorative chrome.
