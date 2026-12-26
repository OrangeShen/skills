---
name: design-color-check
description: >-
  Use this when choosing, building, or reviewing a color palette for a UI,
  website, dashboard, or brand design, including dark mode, contrast, and small
  color details.
---
# design-color-check

Distilled from Isaac (@isaacdsign), "Color for Designers" (X Article, Dec 8, 2026): https://x.com/isaacdsign/status/2130374365435060500
Reference palette system from Volkan (@volkanakielle), "a clean product starts with a clean palette" (X, Nov 29, 2026): https://x.com/volkanakielle/status/2127090722142892328
Nature-inspired UI palettes from Tamina (@tamina_queen_s), "12 nature-inspired UI colour palettes for 2027" (X, Dec 24, 2026): https://x.com/tamina_queen_s/status/2136087580886376887
Nature mood palettes from Zahra (@zahragr8r), GR8R Color Lab — 2027 (X, Dec 25, 2026): https://x.com/zahragr8r/status/2136317118086029462

Use it two ways: to build a palette for a new design (starting from the rules below or adapting the reference palette system), or to review an existing one. When reviewing, go through the checklist at the end and report each problem with a concrete fix.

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

## 6. Reference palette system (Volkan)
A ready-to-use 10-ramp UI token system with warm tinted neutrals (Paper, Stone, Graphite), a cool muted grey (Slate), and six brand/semantic scales (Indigo, Sky, Coral, Amber, Sage, Crimson). A `*` marks each scale's featured default step. Use 50–200 for light surfaces and tinted callouts, and 700–900 for dark surfaces and high-contrast text; for dark mode, pair Graphite 800–900 surfaces with Indigo 300–400 for primary interactive states.

### Neutrals
1. **Paper** (`CANVAS` · `--paper-50` · `#F3F1EC` · OKLCH `95.8% 0.007 89` · dark text 16.3 AAA): Warm off-white page background for calm, editorial, or minimal products.
   - `50` #F3F1EC* · `100` #EDEBE6 · `200` #D9D7D2 · `300` #BFBDB9 · `400` #A3A19D · `500` #888681 · `600` #6D6C67 · `700` #54524E · `800` #3C3A36 · `900` #252420
2. **Stone** (`SURFACE` · `--stone-200` · `#DAD6CD` · OKLCH `87.7% 0.013 87` · dark text 12.7 AAA): Warm greige for cards, panels, and raised surfaces on Paper, plus borders (`300–400`).
   - `50` #FBF6ED · `100` #EFEBE2 · `200` #DAD6CD* · `300` #C1BDB5 · `400` #A5A199 · `500` #89867E · `600` #6F6B63 · `700` #56524B · `800` #3D3A33 · `900` #27241D
3. **Slate** (`MUTED` · `--slate-600` · `#6B6F76` · OKLCH `54.1% 0.012 262` · light text 5.0 AA, dark 3.7 AA large): Cool blue-grey for secondary text, icons, placeholders, and disabled states (`50–200` work as cool surfaces).
   - `50` #F3F7FE · `100` #E7EBF3 · `200` #D3D8E0 · `300` #B9BEC6 · `400` #9DA2A9 · `500` #82868E · `600` #6B6F76* · `700` #4F5359 · `800` #373B41 · `900` #21242A
4. **Graphite** (`INK` · `--graphite-900` · `#1F1E1C` · OKLCH `23.5% 0.004 85` · light text 16.7 AAA): Warm near-black for primary light-mode text and dark-mode backgrounds (`800–900`).
   - `50` #F8F7F4 · `100` #ECEBE8 · `200` #D9D7D4 · `300` #BFBDBB · `400` #A3A19F · `500` #878683 · `600` #6D6C69 · `700` #535250 · `800` #3B3A38 · `900` #1F1E1C*

### Brand and semantic
5. **Indigo** (`PRIMARY` · `--indigo-600` · `#3A4FD1` · OKLCH `49.5% 0.200 270` · light text 6.5 AA): Primary buttons, links, and focus rings (`300–400` for dark mode).
   - `50` #F4F7FF · `100` #E4EBFE · `200` #C9D6FE · `300` #A5BBFF · `400` #7E9AFF · `500` #5B78FA · `600` #3A4FD1* · `700` #3245AC · `800` #202E84 · `900` #10175F
6. **Sky** (`INFO` · `--sky-500` · `#4C93C9` · OKLCH `64.0% 0.108 244` · dark text 5.6 AA, light 3.3 AA large): Info banners and callouts (`50–100` for backgrounds, `700+` for text on light tints).
   - `50` #F0F8FE · `100` #DBEEFE · `200` #B5DDFF · `300` #8EC4F1 · `400` #6BA8D9 · `500` #4C93C9* · `600` #3071A1 · `700` #1E5780 · `800` #0A3E60 · `900` #01263F
7. **Coral** (`ACCENT` · `--coral-500` · `#E2664B` · OKLCH `65.7% 0.161 34` · dark text 5.5 AA, light 3.4 AA large): Warm highlights, tags, and illustrations against the neutral base.
   - `50` #FFF4F1 · `100` #FFE4DE · `200` #FEC9BD · `300` #FFA28C · `400` #EC7E65 · `500` #E2664B* · `600` #B1432C · `700` #8D2E1A · `800` #6A1A08 · `900` #470A01
8. **Amber** (`WARNING` · `--amber-400` · `#E0A23A` · OKLCH `75.4% 0.137 76` · dark text 8.3 AAA): Warning and caution states; pair with dark text on fills and use `600–800` for warning text.
   - `50` #FFF5E8 · `100` #FFE7C7 · `200` #FCD090 · `300` #E5B46C · `400` #E0A23A* · `500` #B27901 · `600` #906102 · `700` #6F4A03 · `800` #503400 · `900` #332001
9. **Sage** (`SUCCESS` · `--sage-500` · `#6E8A6A` · OKLCH `60.3% 0.057 142` · dark text 4.8 AA, light 3.8 AA large): Muted, earthy green for success and confirmation states.
   - `50` #EBFDE8 · `100` #DEF2DB · `200` #CADFC6 · `300` #AEC5AB · `400` #90AA8D · `500` #6E8A6A* · `600` #5B7457 · `700` #445941 · `800` #2E402C · `900` #1A2818
10. **Crimson** (`DANGER` · `--crimson-600` · `#C23B3B` · OKLCH `55.1% 0.172 25` · light text 5.3 AA, dark 3.5 AA large): Errors, destructive actions, and danger alerts (featured `600` takes white text at AA).
   - `50` #FEF4F3 · `100` #FFE4E1 · `200` #FFC8C3 · `300` #FFA099 · `400` #F17771 · `500` #D95450 · `600` #C23B3B* · `700` #912727 · `800` #6D1216 · `900` #4A0107

## 7. Nature-inspired UI palettes (Tamina, 2027)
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

## 8. Nature mood palettes (Zahra / GR8R Color Lab, 2027)
Ten 5-color palettes extracted from nature photographs, from Zahra (@zahragr8r), "GR8R COLOR LAB — 2027". Each swatch is listed in the printed order (generally light to dark) with its share of the source image. These are editorial mood palettes, not pre-assigned UI tokens (`--bg`, `--surface`, `--accent`, `--text`) and not contrast-paired like Section 7. Use them for mood, illustration, charts, and brand exploration. Before using any pair for text, check contrast (body text at least 4.5:1). A practical start is the lightest swatch as a background candidate and the darkest as a text candidate, with the middle swatches as accents or surfaces — except Moon Mist, whose colors are all mid-tone and never reach 4.5:1 against each other. Printed shares can sum to 99–101% because of rounding.

1. **Crimson Hour** (`crimson-hour` · Sunset, open sea, dusk · lightest/darkest `#F36941`/`#1B0B0E` 6.3:1 AA)
   - `#F36941` 11% · `#C56E7B` 28% · `#95373A` 24% · `#582127` 19% · `#1B0B0E` 18%
2. **Still Water** (`still-water` · Sail, calm bay, morning · lightest/darkest `#B4CADF`/`#05141D` 11.1:1 AAA)
   - `#B4CADF` 36% · `#739FD6` 16% · `#496E91` 9% · `#1D3C54` 13% · `#05141D` 25%
3. **Turbine Dusk** (`turbine-dusk` · Offshore wind, sunset · lightest/darkest `#DFC072`/`#3E2D2D` 7.4:1 AAA)
   - `#DFC072` 2% · `#B87C47` 18% · `#8C5E48` 36% · `#604846` 23% · `#3E2D2D` 22%
4. **Cobalt Cumulus** (`cobalt-cumulus` · Sky, summer, midday · lightest/darkest `#D9D7D1`/`#123D88` 7.1:1 AAA)
   - `#D9D7D1` 15% · `#B6BCBA` 17% · `#8699AA` 12% · `#607D9A` 4% · `#123D88` 52%
5. **Coral Swell** (`coral-swell` · Wave, sunrise, pastel · lightest/darkest `#F2C4D4`/`#003E3D` 7.8:1 AAA)
   - `#F2C4D4` 19% · `#ADA5D2` 46% · `#70869D` 11% · `#2B6A7C` 13% · `#003E3D` 11%
6. **Honey Haze** (`honey-haze` · Meadow, golden hour · lightest/darkest `#EBE6D7`/`#2A190E` 13.5:1 AAA)
   - `#EBE6D7` 40% · `#E1BC7C` 10% · `#B57F27` 9% · `#75490D` 10% · `#2A190E` 31%
7. **Moon Mist** (`moon-mist` · Day moon, soft cloud · lightest/darkest `#A2AFBC`/`#427284` 2.4:1, fails text contrast)
   - `#A2AFBC` 17% · `#83A1B4` 50% · `#648A9A` 14% · `#527D8E` 10% · `#427284` 9%
8. **Forest Flare** (`forest-flare` · Woodland, sunburst · lightest/darkest `#BEB493`/`#171A0B` 8.5:1 AAA)
   - `#BEB493` 2% · `#696E5E` 4% · `#8D5E12` 4% · `#453C1A` 13% · `#171A0B` 76%
9. **Alpine Violet** (`alpine-violet` · Mountains, fog, dawn · lightest/darkest `#EFC2FB`/`#131320` 12.1:1 AAA)
   - `#EFC2FB` 14% · `#C1A4ED` 19% · `#907BCC` 48% · `#4A4070` 8% · `#131320` 11%
10. **Star Lake** (`star-lake` · Night, still water, stars · lightest/darkest `#D4D5D6`/`#171A1C` 11.9:1 AAA)
    - `#D4D5D6` 7% · `#9DA0A5` 10% · `#626C75` 13% · `#3C454B` 19% · `#171A1C` 51%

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
