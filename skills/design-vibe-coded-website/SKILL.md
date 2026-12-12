---
name: design-vibe-coded-website
description: >-
  Use this when building or reviewing a product landing page or official website
  with AI ("vibe coding"), or when an AI-generated site looks generic, stiff, or
  machine-written. Covers setting the visual direction from one reference,
  refining the layout skeleton, adding imagery and restrained motion, and
  rewriting robotic copy.
---
# design-vibe-coded-website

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
