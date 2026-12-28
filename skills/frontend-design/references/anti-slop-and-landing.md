# Anti-AI-slop craft and landing-page design

Part of the `frontend-design` skill. Load this when building, reviewing, or refactoring any web UI, landing page, official website, app screen, or dashboard: to remove the generic AI-generated look (Part A), and to run the four-stage landing-page / website workflow from one visual reference through skeleton, imagery and motion, and human copy (Part B).

---

## Part A. Anti-AI-slop UI audit

Synthesized from the anti-AI-slop and design-craft rules in the GitHub repos listed under Sources. For palette building see `references/color-palettes.md`; the landing-page build stages are in Part B below. This part is the audit layer that sits on top of them.

Use it two ways: while building, so the defaults below never ship, or as a review of an existing screen. When reviewing, list every tell you find with where it lives, fix them in the order of the sections below, then walk the checklist at the end.

**The brief wins.** A pinned brand, reference, font, or palette overrides the defaults here, except honesty rules (no invented proof). A real brand color or font is kept even when it is on a list of defaults; a violet-blue gradient or sparkle in a logo does not count as a brand unless the user says so.

## 1. Core principles and direction
- **Quiet chrome, rich content.** Slop spreads color and effects over backgrounds, buttons, borders, and labels. Keep navigation, buttons, and text in tinted neutrals plus one accent, and put richness into one or two moments that belong to the product: a rendered object, a real product screen, a careful chart, a photograph from its world.
- **Clean is not enough.** A screen that is tidy but could belong to any product is the next template. Removing slop is half the job; the result must be recognizably this product.
- **Template test.** Swap the product name for a competitor's. If the headline, layout, and visual still fit, rewrite the copy with a noun only this product has, and push the direction harder in the visual and one signature detail.
- **Don't swap one trend for another.** Replacing gradients with glass, grain, noise, neon, or a bento grid is not a fix.
- **Keep what works.** Don't change a good screen just to make it different. On light slop, fix only what the audit found and take direction from the existing brand.
- **Essential first, silent defaults.** Keep the primary workflow on the first screen. Infer timezone, language, and appearance, apply them silently, and tuck them into settings. Reveal low-frequency advanced controls only on demand.
- **Conventions and vocabulary.** Follow familiar habits: `⌘K` opens search, `Esc` closes overlays, clicking the logo returns home. Keep internal terms consistent: `Delete` for permanent destruction, `Remove` for unlinking.

Before building, write a short direction from the product itself, never from what is trending:
- **Product:** what it does and for whom, in one plain sentence.
- **Character:** two or three concrete words ("calm, exact, a little warm"). "Clean", "modern", "sleek", "minimal", and "premium" describe every template and are not allowed.
- **World:** the place or material the product belongs to (paper and ink for notes, instruments and night shifts for monitoring). It sets the neutral tint, accent, and visual.
- **Hero of each view:** one focal element and one primary action per screen or key state.
- **Signature:** one small detail only this product would have (keycaps for a developer tool, a route line for delivery), used where it belongs and nowhere else.

## 2. Typography
- **Choose the face.** Inter, Roboto, Open Sans, Poppins, Lato, or a system face as the display, when nobody chose it, is a default. Pick a display face for the character, or keep the project's font when it is a real brand.
- **Few families and weights.** At most two families plus one outlier with a single role (mono for code and figures, a wordmark face). Use a small size scale with role names; adjacent roles must differ clearly.
- **No faux weights.** Load every weight the design uses so the browser never synthesizes one.
- **Weight by surface.** On apps and dashboards, weights 400–500 with 600 for rare emphasis; 800–900 headings are a tell. Landing display type may use strong contrast, but hierarchy should come from size and color first.
- **Sentence case labels.** Avoid uppercase labels, table heads, tags, or nav links with wide tracking. Use the body face, one step smaller, sentence case, untracked. Capitals are fine for a wordmark or a theme whose display voice is uppercase.
- **One style per heading.** Avoid one italic word inside a roman heading, and one word set apart by color, bold, or a highlight band. Emphasize with a line break or a second line at another size.
- **Tracking.** No negative letter spacing on small text; tight tracking only on large display text (about -0.02 to -0.04em), never so tight that letters touch.
- **Measure and size.** Body 16px or more on reading pages (dense tools may go to 14px), line height about 1.5–1.65, measure 45–75ch. Keep every text size at 12px or more, and mobile form inputs at 16px or more so the browser does not auto-zoom. Don't fake refinement with tiny low-contrast captions.
- **Muted text.** Never create secondary or muted text by lowering opacity. Use real contrast-checked neutral color tokens in both light and dark modes.
- **Touch targets.** Keep interactive targets at least 44px.
- **Wrapping.** `text-wrap: balance` on headings, `pretty` on paragraphs. No heading ending on a stub word and no paragraph ending on one word. Put manual `<br>` only between phrases and check it at 375px.
- **Numbers.** `tabular-nums` on figures that change or compare, and one number format across the screen (`$48,210` next to `$124,860.40` is a tell).
- **Mono is not a costume.** Use monospace for code, figures, and measurements, not for labels and meta to look "technical".
- **CJK and RTL.** Load a family drawn for the script, set `lang` and `dir`, use zero letter spacing on Arabic, and don't import Latin uppercase poster leading into Chinese headings.

## 3. Color and surfaces
- **Tokens only.** Every color and font comes from a declared token; no literal colors past the token block.
- **Tinted neutrals.** Avoid pure `#000`/`#fff` surfaces and zero-chroma greys on a page with an anchor hue. Tint neutrals slightly toward the product's world.
- **No stock swatches.** Tailwind's indigo-500, violet-600, slate-900, and similar defaults used as the palette are a tell. Mix colors for this product.
- **Three text roles.** Primary, secondary, and muted from one ramp, not ten near-identical tints.
- **One accent, used rarely.** It marks the primary action, selection, or the one number that matters. As a practical budget, keep about 90% of the viewport a neutral surface, 9% monochrome ink, and at most 1% accent, unless a bold color posture is declared on purpose.
- **Banned effects.** Purple-to-blue, purple-to-pink, or cyan-on-dark gradients anywhere, including text; gradient text; colored glows and zero-offset colored shadows; radial color washes and blurred blobs behind content; neon borders; glass cards with a colored shadow. A gradient is acceptable only as a small tone shift within one neutral.
- **Solid surfaces.** Keep ordinary cards, panels, bars, and dialogs opaque. Reserve light frosted glass (`backdrop-filter`) for small controls overlaid on photos or video.
- **The other generated look.** Cream paper plus a high-contrast serif display plus a terracotta accent is also a machine default when nobody asked for it. Move one axis.
- **Apps stay neutral.** In dashboards and tools, backgrounds and surfaces stay grey; the world shows in the accent, charts, and moments.
- **Contrast.** Body text at least 4.5:1, large text, icons, focus rings, and field edges at least 3:1. No grey secondary text on a colored surface; tint it from that hue.
- **Depth.** Shadows carry an offset and soft blur. On dark themes, use surface steps and hairlines rather than shadows. A surface uses a border or a shadow, not both.
- **Dark mode** is derived, not inverted: lower chroma on bright colors, lighter surfaces for elevation.

## 4. Layout and composition
- **Spacing scale.** Put every margin, padding, and gap on one scale (4px grid or the project's tokens). Replace one-offs like `mt-[13px]`.
- **Group with space.** Space inside a group is smaller than space between groups; between-group gaps at least about 2x within-group. More space above a heading than below it.
- **Align to shared edges.** Icons in one column, labels starting on one line, numbers right-aligned in one column. No stray nudges.
- **Hero.** Avoid title, lede, and actions all stacked on one center line. Prefer an asymmetric split with the visual at least half the width, or a full-bleed scene with the text on its calm empty part. Centered stacking only for a short hero with no visual.
- **Hero fit.** Headline, one sentence, primary action, and the visual's focal point all visible at 1280x800. One primary action and at most one secondary. The first screen is composed as a whole with no dead empty band.
- **Page structure.** Avoid the default run of hero, three features, CTA, footer. Build from what the category's real sites are built around, and never give more than two neighboring sections the same skeleton.
- **Container.** One capped, centered container; at 1920 the gutters grow, the measure does not. No horizontal scroll at any width from 320 to 1920; use `overflow-x: clip`, never `100vw`, and `dvh` rather than `vh`.
- **Section rhythm.** Vary how sections separate (whitespace, hairline, tinted band, card). The same gap and divider at every seam reads as a template.
- **Apps keep app proportions.** A dashboard fills the viewport with a 240–280px sidebar and fluid content; never shrink it into a narrow centered column. Tool screens open on the first row of content, not on a slogan.
- **Overflow safety.** `minmax(0, 1fr)` on grid tracks with text or images, `min-width: 0` on flex children with text, `flex-shrink: 0` on icons and avatars.
- **Grids.** No orphan item alone on a last row; change the count.

## 5. Cards, chrome, and visual restraint
- **No card grids as structure.** Same-size icon-above-heading-above-text card trios, or an icon in a rounded tile above a heading, are a template. Vary widths and content, or use a list, table, or alternating rows.
- **One containment layer.** Never a card inside a card, or a bordered box inside a tinted well.
- **Climb the surface ladder.** Whitespace first, then a hairline, then a tinted block, then a card, and keep cards for content that is independently interactive or of a different kind. Group with blocks more than with boxes.
- **No side stripes.** A colored bar down one side of a rounded box, in any color or state, is a tell. Use a full border, a tint, or a leading icon or label.
- **Radii by level.** Inner radius = outer radius − padding. Controls about 8–10, cards 12–16, panels 14–20. Not everything is a pill.
- **Quiet meta.** Counts, plans, shortcuts, and status become quiet text (often muted) or small keycaps, not glowing pills. Drop `PRO`, `New ✨`, `Beta 🚀` badges unless the product needs them.
- **No template punctuation.** Avoid meta strings joined by middle dots (`A · B · C`), arrows glued to link text (`Learn more →`), and decorative, pulsing, or flashing status dots before labels. Use line breaks, columns, or hairlines.
- **No decoration text.** Rotated vertical labels, scroll cues, version badges, weather or locale strips, and `01 / 02 / 03` section numbers go unless they carry a fact or a real sequence.
- **No eyebrows.** Delete the small label above a heading if removing it loses only a name for what comes next. Let the heading announce itself, or open with a real fact.
- **Navigation is quiet.** Logo, the real links, one button; "Log in" is a text link, not a second button. One primary button style per page, never two filled buttons side by side.
- **Active state** is a small surface step or soft tinted fill with a hairline, not a gradient with a glow.
- **Logo.** The product name in the main family plus a simple flat mark. No gradient wordmark, sparkle tile, or glossy ball.
- **Theme the browser surfaces.** Style `::selection`, caret, scrollbars, focus rings, and underline offset from the palette.

## 6. Motion and interaction
- **Ask first.** Should this animate at all? Actions used hundreds of times a day (keyboard shortcuts, command palettes) get no animation; frequent hovers get little. Motion must explain state, space, feedback, or continuity.
- **One authored moment.** At most one reveal or focal sequence per page, not identical fade-and-rise on every section.
- **Properties.** Never `transition: all`. Animate `transform` and `opacity`; never `width`, `height`, `top`, `left`, `margin`, or `padding`. Don't animate large blur or backdrop-filter surfaces.
- **Easing.** Ease-out for entrances and exits (for example `cubic-bezier(0.23, 1, 0.32, 1)` or `cubic-bezier(0.16, 1, 0.3, 1)`); never `ease-in` for UI; no bounce or elastic on UI state.
- **Duration.** Feedback 100–160ms, tooltips and popovers 125–250ms, dropdowns 150–250ms, modals and drawers 200–500ms. Exits shorter than entrances.
- **Details.** Enter from `scale(0.95)` or higher with opacity, never `scale(0)`. Popovers scale from their trigger; modals stay centered. Press feedback around `scale(0.96–0.97)`.
- **Hover.** One signal per element; no identical lift on every card; no image zooming on hover; nothing non-interactive reacts. The hovered element itself doesn't move, so it can't slide out from under the pointer. Gate hover styles behind `@media (hover: hover)`.
- **No loops.** No pulsing dots, bouncing elements, parallax, custom cursors, mouse followers, starfields, or auto-rotating carousels. Loops pause off-screen and on hover/focus.
- **Reduced motion and no-JS.** Every animation has a `prefers-reduced-motion` fallback that removes movement but may keep a short fade. Content is visible by default; never leave reveal elements at `opacity: 0` waiting for a script.
- **Focus.** Every interactive element has an instant `:focus-visible` ring at 3:1 or better.
- **States.** Design hover, pressed, focus, selected, disabled, loading, error, and empty. Empty states say what is empty and offer one clear next action.
- **Layout stays still.** Lock button width during loading. Top-align tab and accordion content so switches do not jump, alongside tabular figures for live numbers.
- **Undo first.** Execute reversible actions immediately and offer Undo. Reserve confirmation for genuinely irreversible actions, and state the exact consequence.
- **IME Enter guard.** Ignore Enter while `isComposing` is true, so selecting a CJK or IME candidate never submits a form or message.

## 7. Copywriting and microcopy
- **Swap test for headlines.** Say what the product does for whom in plain words, using nouns only this product has. "Software that works for you" fits anyone; "Invoices that chase themselves" fits one.
- **Hero length.** Headline of about seven words or fewer, one sentence, one or two actions. About 80 words per screen.
- **No hype.** Cut supercharge, seamless, unlock, empower, magic, revolutionize, game-changer, reimagine, journey, "Whether you're X or Y", "It's not just X, it's Y", "Say goodbye to", and `AI-powered` on everything.
- **No greeting headlines** like `Welcome back, Damir! 👋`. The title names the page or period, such as `October 2026`.
- **Punctuation.** No exclamation marks in UI text. Headings, labels, and buttons end without a period. Curly quotes and a real ellipsis.
- **Section heads** say what the reader will see or get ("Three loaves a morning"), not category labels ("Features", "Why us").
- **Buttons** start with the verb of the action and name the object ("Save draft", "Book a fitting"). Never "OK!", "Let's go!", or "Click here". Links describe their destination.
- **Short labels.** `Search`, not `Search anything...`.
- **Changes name their baseline.** `+12% vs last month`, not `+12%!!`.
- **Errors** say what happened and how to fix it, next to where it broke. No "Oops", no blame.
- **Never invent proof.** No made-up metrics, testimonials, customer counts, logo walls, or case studies. If a proof slot is empty, leave a visible placeholder like `[clinic count]` for the user to fill.
- **Sample data looks real but is labelled.** Inside a product preview use plausible, uneven values (1,238 users, +1.83%, names of different lengths), never `[X]`, `123,456`, or "Title / Description" placeholders. Keep samples visually marked as samples; sample data is never presented as a claim.
- **Say each fact once.** Don't repeat the same price, count, or date across four sections, and don't end a section by restating its heading.
- **No fake success.** A form never prints "Sent" or "You're on the list" without a real request behind it.

## 8. Icons, imagery, diagrams, and data viz
- **No emoji as icons.** Every emoji used as a nav icon, label decoration, or status (🏠 🚀 ✨ 📈) becomes a line icon or nothing. No sparkle for anything AI.
- **One icon set.** One library per surface, one visual size, one stroke, colored by the text role beside it (`currentColor`), aligned in a fixed-width icon box.
- **Icons are part of the direction.** Lucide or Heroicons at 24px and 2px stroke on every project is itself a default; choose the set, weight, and caps for the character, or use none. Drop icons that add nothing, like one before every section label.
- **Real imagery.** Show the product: real screenshots, a product preview built in code with plausible data, or photographs from its world. Avoid glossy blobs, orbs, nebulas, floating cubes, glowing grids, holographic brains and robots, hand-drawn browser or OS windows, and labelled placeholder boxes.
- **Dashboards rarely need generated images.** Their moments come from a careful chart, well-set figures, and real content.
- **Charts have hierarchy.** One main chart is the biggest thing on the screen; other data views are smaller and different in kind (a ranked list with thin bars, a short table).
- **One accent per chart.** Highlight the series or point that matters; the rest sit in neutral steps. Several hues only when series must be told apart, and one still leads.
- **Chart styling.** Muted grid, muted labels, no rainbow bars within one series, no glowing or pill-shaped bars. Bars start at zero unless a zoomed axis is labelled.
- **Match chart to data.** Trend: line. Comparison: bars. Share: one stacked bar or list with bars. Single goal: progress bar.
- **Stat cards are numbers.** Label, big figure, and change with its baseline. No decorative sparklines, mini bars, or icons added to fill them.
- **Dashboard bar.** Fewer, truer figures: one hero figure, one supporting chart, one table, rather than a KPI wall with six gauges.
- **Diagrams.** Accent on one or two focal elements only; identical boxes for every node erase hierarchy; no shadows on diagram elements; no dark mode with cyan or purple glow to look "technical"; vary summary card widths. Done when nothing more can be removed.

## 9. Pre-ship visual QA and anti-slop audit
Render the page and look at screenshots at desktop (1280–1440) and mobile (375–390), plus the full page. Judge what people see, not only the code. Batch changes, then re-shoot. If you could not verify in a real browser or from screenshots, state plainly that visual and interactive checks were not browser-verified.

- [ ] The direction is written, and the result follows it rather than a default look.
- [ ] Template test passes: the headline and visual would not fit a competitor.
- [ ] Colors and fonts come from tokens; neutrals are tinted; one accent with a small footprint.
- [ ] No purple-blue gradients, gradient text, glows, colored shadows, blobs, neon borders, or cream-serif-terracotta default.
- [ ] Chosen type faces, few sizes and weights, sentence-case untracked labels, no accented or italic word in headings.
- [ ] Tabular figures and one number format; body readable; no orphan words at 375 or 1280.
- [ ] Spacing on the scale, groups tighter inside than between, shared alignment edges.
- [ ] Hero is not four things stacked on the center line, and fits at 1280x800 with its action.
- [ ] No three-up icon card grid, no nested cards, no side stripes, no eyebrows, no tracked caps, no middle-dot meta or glued arrows.
- [ ] No emoji icons; one icon set; the hero visual shows something real.
- [ ] Motion: no `transition: all`, no layout-property animation, no loops or pulsing, reduced-motion fallback present, content visible without JS.
- [ ] Focus rings visible and instant; all control states designed.
- [ ] Touch targets at least 44px; text at least 12px; muted text uses contrast-checked tokens, not lowered opacity.
- [ ] Loading buttons keep their width; Enter during IME composition does not submit; reversible actions offer Undo instead of a confirm.
- [ ] Copy has no hype, exclamation marks, or greeting headlines; buttons name their action.
- [ ] No invented metrics, testimonials, logos, or fake success states; samples labelled.
- [ ] Charts: one main chart, one accent, muted grid; stat cards are numbers.
- [ ] No horizontal scroll from 320 to 1920; nothing clipped or overlapping; mobile keeps the primary action reachable.
- [ ] Squint test: with words blurred, each section still has a shape and the page a rhythm of heavy and light.

Report findings as tell, where it lives, and the concrete fix. Say plainly when a screen has no slop.

## Sources
- [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
- [heydamir/unslop](https://github.com/heydamir/unslop) (CC BY 4.0, by Damir Sokolovsky)
- [Nutlope/hallmark](https://github.com/Nutlope/hallmark)
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
- [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)
- [emilkowalski/skills](https://github.com/emilkowalski/skills)
- [ibelick/skills](https://github.com/ibelick/skills)
- [jakubkrehel/skills](https://github.com/jakubkrehel/skills)
- [abdiraimov-otabek/dashboard-design-skill](https://github.com/abdiraimov-otabek/dashboard-design-skill)
- [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
- [realchendahuang/tonenote](https://github.com/realchendahuang/tonenote) (MIT, Tone UI)


---

## Part B. Landing pages and official websites: the four-stage workflow

Distilled from 🍙饭团儿 (@NiallxYoung), "如何用 AI 真正 Vibe Coding 出一个美观的官网？" (X Article, Nov 29, 2026): https://x.com/NiallxYoung/status/2126904588364333381

## When to use
- Building a product site or landing page with an AI coding or design agent.
- Reviewing an AI-generated site that looks plain, templated, stiff, or full of generic copy.

## Core idea
A single prompt like "build me a premium website" gives poor results, even with strong models. The quality ceiling comes from the human's aesthetic judgment and restraint at key points, not from longer prompts. Don't ask the model to do everything at once. Split the work into four stages and control each one: **start → skeleton → visual tension → copy**. Don't polish every pixel; aim for a site that looks comfortable and reads naturally.

## Workflow

### 1. Start: lock the visual direction before any frontend code
- **Pick one reference site, and only one.** Drop a detailed `design.md` spec and don't hand the model a dozen references. One good reference is enough at the 0-to-1 stage.
- The reference sets the style base: colors, variables, and overall mood. For a dark theme, use a well-made dark site such as Raycast, Linear, or Framer, and pull its background color values and card lightness levels, then adjust for your product.
- Keep a collection of reference sites in different styles (e.g. with Eagle). If you have none, generate a UI screenshot you like with an image model (e.g. GPT image) and use that as the reference.
- Three starting routes:
  - **Figma route** (if you know basic Figma): make Figma the hub. Don't draw every page pixel-perfect. Set up the base variables (primary color, type scale, corner-radius rules) and rough versions of a few core components, so the AI can read your intent. Use a coding agent through the Figma MCP, or the Figma agent. Then have the AI generate a draft from those rules plus the reference, asking it to read the reference's HTML structure and CSS:
    `参考{参考网站链接}，读取它的 HTML 结构以及 CSS 样式代码，帮我在 Figma 绘制一个{官网名称}网站，Figma 链接是{Figma 链接}，使用 Figma 文件中的变量、样式和组件`
    (Reference {reference URL}, read its HTML structure tree and CSS style code, draw a {site name} website in Figma at {Figma link}, using the variables, styles, and components in the Figma file.)
  - **Code route** (no Figma, or for speed): same first step, find the one reference, then generate the first page in code.
  - **Component-library route**: on top of a reference, use a ready-made visual component library (BeUI, Watermelon, CossUI, Mantine). This guarantees a minimum visual level, but the style is less customizable.
- Expect the first draft to be "atmosphere passing, visuals lacking." Without a good start the model tends to produce rigid layouts, default black-and-white colors, and big cards for CTAs. A vague reference can even add wrong information (e.g. pricing on an open-source product's site). That is fine for now: if the overall color direction is right, don't fuss over local styles and move on.

### 2. Skeleton: refine the layout (slow, and can't be skipped)
- **Block libraries:** use modular block libraries such as 21st (free daily quota), ShadcnBlocks (paid), or MagicUI (free, some premium components paid). Copy their code, or screenshot a block and give it to the AI. Always add "use our project's variable styles" so the look stays consistent.
- **Describe the effect you want in plain language.** Iterate. Vague feedback like "make it more premium / it lacks design sense" can work; the author got a satisfying hero after about 2 regenerations.
- **Detail tweaks:** use page-annotation tools (the author's Design Cursor extension, Liaison, or the annotation built into most coding agents). If you don't know the design terms, look them up in Design Vocabulary (Topinspo).
- **Assemble proven modules.** Most sites use similar layouts. Heroes are usually a centered big image with a primary button, or text left and image right. Feature sections are usually bento-box cards or alternating left/right image-and-text blocks. Pick mature modules from different sites and arrange them in a sensible reading order. If the overall proportions are balanced, the skeleton won't go wrong.

### 3. Visual tension: imagery and motion
- **Images and video:** generate them with AI (e.g. Codex or ChatGPT image models, Gemini Nano Banana; video with Minimax H3, 即梦 AI). If you can't prompt precisely, have the coding agent write the image prompt and the image model generate it. Example brief for a card section:
  `我需要在这些卡片之间做成分割线分割的不规则块面布局，里面穿插文字和图片，图片使用黑白色的图片，可以交给 Codex 来生成，图片需要边缘和背景融合`
  (Between these cards, make an irregular block layout divided by lines, mixing text and images; use black-and-white images, which can be generated by Codex; the image edges should blend into the background.)
- You can also let the AI create textured visuals in SVG/HTML without specifying how. Expect several rounds; the author needed about 5–6 rounds for 30+ visuals.
- Video idea: tie playback position to the mouse, e.g. a character's head turns as the mouse moves.
- **Motion: use it with restraint.** It adds polish but can hurt performance. Three kinds:
  - **Element animation** (non-interactive, e.g. a looping glow ring around a tag that felt flat). Use sparingly as an accent; too much looks cheap.
  - **Interaction motion:** hover effects (e.g. a card border that brightens near the cursor); entrance animations (a basic staggered fade-in is nearly free for performance and adds polish); scroll-driven effects (collage text or cards gathering as the user scrolls, not auto-playing). For repetitive layouts like alternating image-and-text rows, use **parallax** (elements scroll at different speeds to create depth) or **pin/sticky scroll** (a pinned section where content swaps or stacks, e.g. text changing color as you scroll). The author also added a cylinder-roller-like scaling and color change to reinforce the scrolling feel.
  - **Shader backgrounds:** can greatly lift a hero or a small module, but easily cause performance problems, so don't use them in bulk. The author found Gemini and Claude tend to optimize shader performance on their own, while Codex's GPT models add shaders without regard for performance. Shader references: Radiant Shaders gallery, React Bits, 21st.
- **Check small details:** do Tab/Segmented switches animate both the content and the switch itself? Do menus open and close smoothly? Do anchor links scroll to the target? Aim for thorough and careful, not perfect.

### 4. Copy: remove the "AI feel"
- Default AI website copy is either stacked empty, grandiose adjectives or cold code logic and stiff translationese. Rewrite it over several versions until it sounds like a real person and fits the product's mood (e.g. a warm desktop assistant for Asky).
- Copy barely changes the visuals, but without natural copy the page loses immersion. The author finds Gemini the most natural-sounding model for this.

## Review checklist
1. Was the visual direction set from one strong reference before coding, and does the overall color direction match it?
2. Are colors, type, and radii driven by shared variables/styles, including blocks borrowed from libraries?
3. Does the layout use proven modules (hero, bento, alternating rows) in a sensible reading order with balanced proportions?
4. Is the layout free of rigid defaults, e.g. plain black-and-white styling or oversized card CTAs everywhere?
5. Is all content accurate, with nothing invented (e.g. pricing that doesn't exist)?
6. Are there real images, video, or textured SVG/HTML visuals instead of plain title-plus-text cards?
7. Is motion restrained: element animations only as accents, useful hover/entrance/scroll effects, no bulk shaders?
8. Are small interactions animated: tabs/segmented controls, menu open/close, anchor scrolling?
9. Does the page stay smooth (no shader or animation performance problems)?
10. Does the copy sound human, without empty adjectives, code-speak, or translationese?

## Common mistakes
- Asking for a "premium website" in one shot and expecting a finished result.
- Writing a long `design.md` or supplying many references at the start.
- Pixel-perfect Figma work up front, which loses the speed of vibe coding.
- Tweaking local styles before the overall color direction is settled.
- Borrowing library blocks without tying them to the project's variables.
- Overusing decorative looping animations, or adding shaders everywhere.
- Skipping the slow skeleton refinement, or leaving small interaction details unanimated.
- Shipping the model's default copy.

## Source
🍙饭团儿 (@NiallxYoung), X Article "如何用 AI 真正 Vibe Coding 出一个美观的官网？": https://x.com/NiallxYoung/status/2126904588364333381
Example sites by the author: https://canvasight.top , https://asky.niallspace.workers.dev/ , https://ghostcook.niallspace.workers.dev/


---

## Where Part A and Part B pull in different directions

Both parts are kept in full above. Where they differ, apply them by context:

- **Detailed `DESIGN.md` at the start.** Part B says to drop a detailed `design.md` spec at the 0-to-1 start and rely on one reference site. The typography/layout reference (`references/typography-layout.md`) asks for a `DESIGN.md` that records the chosen systems and tokens. Do both in sequence: start from one reference, then write `DESIGN.md` once the direction is settled, so later work reads one source of truth.
- **Parallax and looping accents.** Part B lists parallax, pin/sticky scroll, and a sparingly used looping glow ring as polish options; Part A says no loops, pulsing, or parallax. Prefer Part A's restraint unless the brief or reference explicitly calls for that motion, keep it to one authored moment, and always provide the `prefers-reduced-motion` fallback.
- **"Make it more premium."** Part B notes that vague feedback like "make it more premium" can still work as an iteration prompt; Part A rules out "premium" as a character word in the written direction. Keep the written direction concrete; vague feedback during iteration is fine.
- **Hero layout.** Part B names the centered big image with a primary button as a common, proven hero; Part A prefers an asymmetric split or full-bleed scene and allows centered stacking only for a short hero with no visual. Choose by whether the hero has a visual and by the reference.
- **Block libraries.** Part B recommends modular block libraries (21st, ShadcnBlocks, MagicUI) and component libraries (BeUI, Watermelon, CossUI, Mantine) for a minimum visual level; Part A warns that a bento grid is not a fix for slop. Borrowed blocks are fine when tied to the project's variables and arranged so the page does not read as a template.

---

## Part C. Dashboard Unslopping Pattern (6-Step Redesign Pass)

Distilled from Yasir (@yasirahmadnoori), "Unslopping a vibecoded dashboard" (https://x.com/yasirahmadnoori/status/2137165745285153208), shared by @sundyme (https://x.com/sundyme/status/2137266295947317473).

When auditing or refactoring a flat, border-heavy, AI-generated dashboard, apply these six concrete moves in order:

1. **Audit spacing and alignment before restyling.** Measure and normalize gaps (8px / 16px / 24px rhythm) and align sidebar, top bar, and card edges on a consistent grid before touching colors or shadows.
2. **Replace hard structural borders with surface hierarchy.** Remove rigid vertical sidebar dividers, horizontal top-bar rules, and harsh grey card outlines. Shift the page canvas to a subtle warm light-grey (or low-contrast base) and lift active nav items, the top bar, and main cards as crisp white surfaces with soft drop shadows.
3. **Give the sidebar clear scan anchors.** Upgrade weak "bold text + thin left border" active states to a distinct floating white pill container. Add right-aligned count badges to list/status items where helpful, and pair account/category rows with soft tinted rounded-square icon containers to create visual rhythm.
4. **Contain top navigation in a clean pill breadcrumb.** Replace floating plain-text page titles with a compact breadcrumb pill (e.g., `Finance > Overview` with small icons) so hierarchy and location read at a glance.
5. **Declutter primary KPI cards and add visual signal.** Strip clustered secondary sub-figures from the bottom of the hero metric card. Move delta indicators (e.g., `+8.2%`) into a compact top-right bordered badge, keep the main figure dominant, and use the freed space for a minimalist sparkline or two-tone mini bar chart.
6. **Anchor lower section headers and tighten tabs.** Anchor a clear section heading on the left (e.g., `My Finances`) and pull sprawling text tabs into compact button-style tabs aligned to the right, keeping row badges high-signal and scannable.
