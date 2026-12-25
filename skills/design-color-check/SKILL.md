---
name: design-color-check
description: >-
  Use this when choosing, building, or reviewing a color palette for a UI,
  website, dashboard, or brand design, including dark mode, contrast, and small
  color details.
---
# design-color-check

Distilled from Isaac (@isaacdsign), "Color for Designers" (X Article, Dec 8, 2026): https://x.com/isaacdsign/status/2130374365435060500
Nature-inspired UI palettes from Tamina (@tamina_queen_s), "12 nature-inspired UI colour palettes for 2027" (X, Dec 24, 2026): https://x.com/tamina_queen_s/status/2136087580886376887

Use it two ways: to build a palette for a new design, or to review an existing one. When reviewing, go through the checklist at the end and report each problem with a concrete fix.

## 1. Basics: two habits
- **Mute most colors.** Bright colors look great as a small swatch but get tiring across a whole screen. Keep most of the palette muted and save vivid color for what needs attention, like the main button.
- **Greyscale test.** Turn the design black and white. If you can no longer tell what's important, the design relies too much on color and not enough on lightness contrast. Fix the lightness until the hierarchy still reads in grey.

## 2. Building a palette
- **One brand color, lots of neutrals.** Pick one color people will associate with the brand, and build everything else from whites, greys, and near-blacks. Well-designed interfaces use surprisingly little color.
- **60-30-10 split.** About 60% dominant color (usually a neutral, for backgrounds and space), 30% secondary (text and surfaces), 10% accent (buttons and links). Start here when a design feels too flat or too busy. The accent works because it's rare.
- **Build a scale instead of inventing shades.** Make 10 steps of the main color from very light to very dark, usually named 50, 100, 200 ... 900 (around 600 is the base). When you need a lighter background or a darker hover, pick a step.
  - Tip: stack two frames, black on the bottom and the main color on top. Lower the top frame's opacity in 20% steps (80%, 60%, 40% ...), then sample the results with the color picker for consistent shades.
  - Example blue scale from the article: 50 #EEF5FE, 100 #D6E7FC, 200 #ADCFF9, 300 #7AB2F4, 400 #4693EC, 500 #1A7AE8, 600 #0071E3, 700 #005BB8, 800 #00468E, 900 #003166.

## 3. Color in interfaces
- **Name colors by their job.** Use "text-secondary" or "error", not "grey-500" or "red". This makes dark mode, rebrands, and handoff much easier.
- **Keep status colors meaningful.** Keep red for errors and green for success, and don't reuse them for decoration.
- **One color for clickable things.** If blue means clickable, use it only for clickable things, never for decorative headings or random icons.
- **Design every state.** Buttons and inputs need default, hover, pressed, focused, and disabled. Most are the same color one step lighter or darker on the scale; disabled is usually light grey.
- **Don't just flip colors for dark mode.** Use dark greys instead of pure black, slightly lighter surfaces to create depth, and less saturated versions of the brightest colors.

## 4. Contrast and accessibility
- **Check contrast on anything people read.** Light grey text on white can look clean in the design tool but be barely readable elsewhere. Aim for at least 4.5:1 for body text; use a contrast-checker plugin.
- **Never rely on color alone.** A red border alone is easy to miss, and some people can't distinguish it. Add an icon or a short message. Label chart data instead of expecting people to read it from color.

## 5. Fine details
- **Some colors look lighter than their numbers.** At the same lightness value, yellow looks brighter and blue much darker. When building a scale, trust your eyes over the numbers.
- **Tint your greys.** Add a tiny bit of the brand hue to neutrals: warm greys for warm brands, cool greys for cool palettes. It makes the interface feel like one thing.
- **Judge colors in place.** The same grey looks lighter on black than on white, and a color changes next to different neighbors. Never judge a color as a lone swatch; check it next to the colors it sits with in the actual design.
- **Tint your shadows.** Real shadows pick up nearby color. A little of the background color in a shadow (for example, blue on a light blue background) looks more natural than plain black at 25% opacity.

## 6. Nature-inspired UI palettes (Tamina, 2027)
Twelve ready-to-use UI token sets, six light and six dark. Each palette lists background, surface, accent, and text, with AAA contrast for text on background and text on surface. Pick the palette whose use case matches the product, then keep the four tokens as `--bg`, `--surface`, `--accent`, and `--text`.

### Light UI palettes
1. **Glacier Slate** (`glacier-slate` · Docs and analytics dashboards · text/bg 13.7:1, text/surface 12.2:1 AAA)
   - `--bg` `#F2F6F9` · `--surface` `#E1EAF0` · `--accent` `#1F6F8B` · `--text` `#142A36`
2. **Monsoon Moss** (`monsoon-moss` · Calm productivity and notes apps · text/bg 13.6:1, text/surface 12.2:1 AAA)
   - `--bg` `#F3F6EE` · `--surface` `#E4EBDA` · `--accent` `#386C2E` · `--text` `#1C2B1A`
3. **Sahara Dune** (`sahara-dune` · Warm editorial and blog layouts · text/bg 14.4:1, text/surface 12.6:1 AAA)
   - `--bg` `#FBF5EC` · `--surface` `#F2E6D3` · `--accent` `#A34A18` · `--text` `#2E2118`
4. **Birch Paper** (`birch-paper` · Reading apps and long-form content · text/bg 15.2:1, text/surface 13.4:1 AAA)
   - `--bg` `#FAF8F2` · `--surface` `#EFEADC` · `--accent` `#7A5D0F` · `--text` `#23211B`
5. **Lavender Meadow** (`lavender-meadow` · Wellness and onboarding flows · text/bg 15.0:1, text/surface 13.2:1 AAA)
   - `--bg` `#F8F6FC` · `--surface` `#ECE7F6` · `--accent` `#6D4FC2` · `--text` `#241E33`
6. **Coral Lagoon** (`coral-lagoon` · E-commerce and social feeds · text/bg 15.0:1, text/surface 13.2:1 AAA)
   - `--bg` `#FDF6F3` · `--surface` `#F6E6E0` · `--accent` `#B23A34` · `--text` `#2F1D1B`

### Dark UI palettes
7. **Midnight Pine** (`midnight-pine` · Developer tools and terminals · text/bg 15.3:1, text/surface 13.5:1 AAA)
   - `--bg` `#0E1714` · `--surface` `#172420` · `--accent` `#5FC79A` · `--text` `#E3EEE8`
8. **Volcanic Basalt** (`volcanic-basalt` · Monitoring and observability UIs · text/bg 14.9:1, text/surface 13.1:1 AAA)
   - `--bg` `#15171A` · `--surface` `#1F2328` · `--accent` `#F0915A` · `--text` `#E8EAED`
9. **Deep Tide** (`deep-tide` · Fintech and data-heavy tables · text/bg 15.3:1, text/surface 13.3:1 AAA)
   - `--bg` `#0B1622` · `--surface` `#132434` · `--accent` `#4FB3D9` · `--text` `#E2EDF4`
10. **Aurora Night** (`aurora-night` · AI chat and creative tools · text/bg 15.7:1, text/surface 14.1:1 AAA)
    - `--bg` `#0D1020` · `--surface` `#171B31` · `--accent` `#A78BFA` · `--text` `#E8E9F5`
11. **Fern Hollow** (`fern-hollow` · Gaming and media dashboards · text/bg 15.3:1, text/surface 13.5:1 AAA)
    - `--bg` `#10160F` · `--surface` `#1A2317` · `--accent` `#A9D15E` · `--text` `#E6EDDF`
12. **Alpine Dusk** (`alpine-dusk` · Landing pages and portfolios · text/bg 15.3:1, text/surface 13.5:1 AAA)
    - `--bg` `#12151C` · `--surface` `#1C212C` · `--accent` `#E8B15C` · `--text` `#E9EBF0`

## Review checklist
1. One brand color, plenty of neutrals?
2. Roughly 60% dominant, 30% secondary, 10% accent?
3. Shades come from one scale, not invented one by one?
4. Colors named by role, not by look?
5. One color for everything clickable, used for nothing else?
6. Every interactive state designed?
7. Dark mode uses dark greys, lighter surfaces, and less saturated brights?
8. Contrast checked on readable text (body text at least 4.5:1)?
9. Errors and chart data also shown with icons, text, or labels?
10. Hierarchy still reads in greyscale?
11. Greys and shadows tinted toward the brand or background color?
12. Colors judged in place, in the actual design?

## Output when reviewing
List the problems found, each with the rule it breaks and a specific fix (which color to mute, which step of the scale to use, which state is missing). End with the top one or two changes that would help most.
