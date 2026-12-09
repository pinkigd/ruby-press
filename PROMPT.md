# Ruby Press "Cold-Pressed" (concept): full recreation prompt

> Paste everything below this box into Claude (or another AI) and ask it to build the page. All images and videos are already online, so you do not need to upload anything. Ruby Press is a fictional brand made for the Pinki AI Studio YouTube channel.


Build a single-file, full-screen, scroll-driven landing page for Ruby Press, a fictional cold-pressed juice brand. This is a **concept portfolio piece**, and the page must say the brand is fictional. Use one `index.html` with inline CSS and vanilla JS: no frameworks, no build step, no 3D library.

The page has five states that play one after another on a fixed stage. Nothing scrolls natively.

1. **Hero:** a scroll-scrubbed video of a pomegranate splitting, then juice pouring into a bottle. A giant "COLD-PRESSED" headline is squeezed narrower by the scroll.
2. **Lid:** the labelled bottle takes over from the video on a cold white stage, and its cap drops on.
3. **Inside:** the bottle tilts inside a dotted orbit of fruit pieces with dot-matrix callouts.
4. **Flavour carousel:** four bottles on a deep wine stage, with giant outlined flavour names sliding behind them.
5. **Story:** a looping pour video with editorial text and stats.

Sections change with square-pixel dissolves. The pomegranate bottle is one shared element that never swaps. Match the specification below exactly.

---

## 1. Assets (use these exact URLs)

| Asset | URL | Use |
|---|---|---|
| Hero poster | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/cut/hero-poster.webp` | Full-screen `<img>`, object-fit cover, under the hero canvas. Preload it. |
| Clip A | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/hero-a.mp4` | H.264, 1280×720, ~96 frames: a whole pomegranate floats, then splits open. Scroll-scrubbed. |
| Clip B | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/ruby/hero-b.mp4` | H.264, 1280×720, ~96 frames: juice pours into a clear bottle. Last frame: the bottle stands centred. Scroll-scrubbed. |
| Story loop | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/ruby/story.mp4` | 1280×720. A hand pours the Life bottle into a glass on a wooden board, next to a split pomegranate; plain cream background (#E7DAC9), with the subject in the left half and empty cream on the right. Muted, loop, playsinline, object-fit cover, object-position 30% 50%. |
| Pomegranate bottle | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/ruby/cut/bottle-pomegranate.webp` | Transparent, 362×714. The cap is the top 9.94% of the image. |
| Life bottle | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/ruby/cut/bottle-life.webp` | Transparent, 321×961. The cap is the top 9.89%. |
| Valencia Orange bottle | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/ruby/cut/bottle-orange.webp` | Transparent, 493×1619. White cap; the cap is the top 8.0%. |
| Alphonso Mango bottle | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/ruby/cut/bottle-mango.webp` | Transparent, 595×1738. Black cap; the cap is the top 8.75%. |
| Fruit 1 | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/cut/pom-quarter.webp` | 498×441 |
| Fruit 2 | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/cut/strawberry.webp` | 451×472 |
| Fruit 3 | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/cut/blueberries.webp` | 428×392 |
| Fruit 4 | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/cut/arils.webp` | 598×406 |
| Fruit 5 | `https://cdn.jsdelivr.net/gh/pinkigd/ruby-press@main/raw/cut/banana.webp` | 443×431 |

In clip B's last frame (1280×720) the bottle is centred at x = 640.5, its base is at y = 665, and its body is 192 px wide. Clip B has a small ✦ generator watermark at x = 1160, y = 600. Clip A is clean. The story clip has a very faint ghost of the same mark at the same spot (radius 30).

## 2. Fonts (Google Fonts)

| Family | Axes | Use |
|---|---|---|
| **Archivo** | `wdth,wght@62..125,100..900` | All headlines (uppercase, line-height .84, letter-spacing −.01em), body, buttons. Width is animated, so it is the signature. |
| **Doto** | `wght@500..900` | Every small label: weight 800, uppercase, letter-spacing .08em, line-height 1, like inkjet batch codes printed on a bottle. |

Fallbacks: system-ui and ui-monospace. No other fonts.

## 3. Colour tokens and scaling

| Token | Hex | Where |
|---|---|---|
| pulp | #E8DCC8 | Hero stage (matches the footage) |
| chill | #EEF1F0 | Lid stage (the white dissolve), light text on dark |
| seed | #F2D9D6 | Inside stage |
| wine | #1C0609 | Carousel stage (the dark dissolve) |
| story | #E7DAC9 | Story stage (the cream dissolve; matches the story video) |
| juice | #C8102E | The only accent: live text, callout dots, focus ring, button hover |
| ink | #2B0A10 | All dark text and the ring stroke |
| ink2 | #5B2A33 | Secondary text |

Per flavour:

| Flavour | Glow | Name ink | Description |
|---|---|---|---|
| Pomegranate | #C8102E | #FF8A97 | "Pure pomegranate, cold-pressed. Nothing added, never from concentrate." |
| Life | #A3286A | #F7A8C8 | "Strawberry, blueberry and banana in a fruit and vegetable smoothie." |
| Valencia Orange | #F08A1C | #FFB45C | "Valencia oranges, pressed for a bright, sweet, sunny glass." |
| Alphonso Mango | #E8A317 | #FFD166 | "Thick, golden Alphonso mango in an easy fruit drink." |

Keep this order. The carousel code must work for any N read from this list.

**Scaling.** The design is drawn on a 1440×900 canvas.

- `U = min(VW/1440, VH/900)`, exposed as the CSS variable `--u`. Write every desktop size as `calc(N * var(--u))` with a px minimum.
- "Mobile" means VW < 820 and portrait. It uses a second unit, `uM = min(VW/390, VH/844)`, and adds the class `html.m`.

**Shell.**

- `html`, `body`: overflow hidden, overscroll-behavior none, touch-action none, background pulp, antialiased.
- One `#stage` is fixed with inset 0. Every layer is absolute, inset 0, pointer-events none.
- Absolutely positioned text uses the class `.abs`: `position:absolute; left:0; top:0; margin:0; white-space:nowrap`. The `margin:0` matters, because h1 and h2 default margins push text off screen.

## 4. Layer stack (bottom to top)

| # | Layer | What it is |
|---|---|---|
| 1 | `#bg` | Solid stage colour, set every frame by state. |
| 2 | `#heroImg` | Poster image. Always visible while T < .45, so a canvas reset never flashes blank. |
| 3 | `#heroCv` | Canvas showing the cached hero frame. |
| 4 | `#heroText` | Hero headline and its Doto line. |
| 5 | `#story` | Contains `#storyVid` and `#wmPatch`, a blurred circle in #E7DAC9 that covers the faint watermark. |
| 6 | `#dissA` | Canvas for the dissolves *under* the bottle (chill, wine). |
| 7 | `#big` | Track of giant outlined flavour names. |
| 8 | `#glow` | Coloured pool under the centre bottle: border-radius 50%, blur(18u), mix-blend-mode screen. |
| 9 | `#orbitBack` | SVG dotted ring: stroke ink at opacity .35, width 1.3, dasharray "1.2 6.5", round caps. |
| 10 | `#bottles` | The two DOM bottles. |
| 11 | `#orbit` | Orbit title, subline and callouts. |
| 12 | `#chunks` | The 5 fruit pieces. |
| 13 | `#dissB` | Canvas for the exit dissolve *over* the bottles (story colour). |
| 14 | `#car` | Carousel text and controls. |
| 15 | `#storyUI` | Story text. |
| 16 | `#nav` | Top navigation. |
| 17 | `#sec` | Section indicator. |

Outside the stage are `#menuBtn` (fixed, z-index 30) and `#menu` (fixed overlay, z-index 20).

Hide every canvas and layer with `visibility` (and the bottles with `display:none`) whenever it isn't in use. Cache style writes and skip writes when the value is unchanged.

## 5. DOM and exact copy

**Nav** (fades as `1 − seg(T, 0, .3)`):

- Left (top 36u, left 42u): Doto "EN / HI", size max(11px, 12u).
- Centre (top 30u): "RUBY PRESS" in Archivo weight 800, wdth 125, size max(14px, 19u), letter-spacing .06em.

**Menu button** (fixed at top 26u, right 30u, always visible):

- Doto "MENU" plus an `<i>` icon: width 20u (min 16px), height 7u (min 6px), 1.6px top and bottom borders in currentColor. Gap 12u.
- Colour is ink. It turns chill on the dark stage and while the menu is open. When open, the label reads "CLOSE" and the icon squeezes to scaleY(.25).

**Hero text:**

- `#hTitle` (h1): "COLD-PRESSED", Archivo weight 760, wdth 125, ink, transform-origin 50% 100%.
- `#hLine`: Doto, size max(11px, 13u): "POMEGRANATE · NOTHING ADDED · " followed by a juice-coloured `<span id="hLive">`.

**Orbit:**

- Title (h2): "POMEGRANATE.", weight 900, wdth 62, size max(40px, 92u).
- Subline: "One fruit, pressed, bottled and chilled.", Archivo 400, size max(14px, 17u), ink2.
- 5 Doto callouts, size max(11px, 13u). Each has a juice dot `<b>`: a .5em circle with margin 0 .6em, on the side facing the bottle.

| Callout | Dot | Desktop anchor (ring radii) | Mobile anchor |
|---|---|---|---|
| ANTIOXIDANT POWERHOUSE | after (text right-aligned to the anchor) | (−1.14, −.5) | (−.48, −1.32) |
| NOT FROM CONCENTRATE | before (left-aligned) | (1.05, −.78) | (.52, −1.16) |
| NO ADDED SUGAR | after | (−1.12, .5) | (−.5, 1.2) |
| NO ARTIFICIAL COLOURS | before | (1.13, .42) | (.5, 1.36) |
| COLD-PRESSED | before | (.5, 1.02) | (0, 1.56) |

On mobile, centre each callout on its anchor, clamped 8 px inside the screen. Each callout is translateY(−50%).

**Carousel** (colour chill, every element centred with translateX(−50%)):

- Title: "PICK YOUR PRESS", Archivo weight 800, wdth 125, size max(13px, 15u), letter-spacing .14em.
- Counter: Doto "FLAVOUR 01 OF 04", size max(11px, 13u), rgba(238,241,240,.6).
- Name: Archivo 900, wdth 100, size max(26px, 40u), uppercase, in the flavour's ink.
- Description: size max(13px, 15u), line-height 1.4, rgba(238,241,240,.78), centred.
- Control row (flex, gap 80u, pointer-events auto):
  - Left arrow: 44u circle (min 36px), 1.2px border rgba(238,241,240,.6), chevron path "M10 3 5 8l5 5". On hover the background is rgba(238,241,240,.12). It gets `aria-label`.
  - Button "ADD TO BASKET".
  - Right arrow: same, with path "m6 3 5 5-5 5". Disable each arrow at its end.
- **Buttons** (`.btn`): Archivo 700, wdth 112, size max(12px, 13u), letter-spacing .1em, uppercase, padding 16u 30u, min-height 40px, radius 2px.
  - Light variant: chill background with wine text.
  - Ink variant: ink background with chill text.
  - Both turn juice on hover.
- **Big track:** for each flavour, a `<span>` with the name in Archivo 900, wdth 62, uppercase, line-height .8, transparent fill and `-webkit-text-stroke: 1.4px rgba(238,241,240,.2)`, centred with translate(−50%, −50%).
  - Font size is min(.4·VH, .22·VW); on mobile, .3·VW.
  - Spacing gap = max(VW, widest word + .25·VW). Word i sits at left = i·gap.
  - The track is at top = carousel bottle y, with translateX(VW/2 − pos·gap).

**Story** (`#storyText` at left 55.5%, top 20%, width min(38vw, 540u), ink):

1. Doto eyebrow "PRESSED · BOTTLED · CHILLED", juice, size max(11px, 13u).
2. h2 "PRESSED,<br>NOT PROCESSED", Archivo 900, wdth 62, size max(44px, 104u), margin-top 16u.
3. Paragraph, size max(14px, 17u), line-height 1.55, ink2, max-width 430u, margin-top 24u: "Fresh fruit, cold-pressed soon after it arrives. No heat, no added sugar and nothing from concentrate, so every bottle tastes the way the fruit did."
4. Stats: a 3-column grid, column-gap 44u, margin-top 34u, padding-top 24u, border-top 1px rgba(43,10,16,.18).
   - Numbers in Archivo 800, wdth 125, size max(30px, 54u).
   - Labels in Doto, size max(10px, 11u), ink2, margin-top 8u.
   - The stats are "0g / ADDED SUGAR", "0 / ARTIFICIAL COLOURS" and "0 / CONCENTRATE".
5. Ink button "SHOP THE RANGE", margin-top 36u.
6. Doto fine print "CONCEPT PROJECT · RUBY PRESS IS A FICTIONAL BRAND", size max(9px, 10u), ink2, opacity .75, margin-top 26u.

**Section indicator** (`#sec`, bottom-left at 42u / 30u):

- Four bars, each 18u × 2px (min 14px wide), gap 4px, currentColor at opacity .25; the active bar is at 1.
- Beside the bars, the Doto name of the section: THE PRESS, INSIDE, FLAVOURS or STORY.

**Menu overlay** (`#menu`, ink background, chill text, padding 0 120u, vertically centred):

- An ordered list of 4 buttons. Each holds:
  - a big label: Archivo 900, wdth 62, size max(48px, 120u), uppercase, line-height .9;
  - a small Doto subtitle at opacity .6: "WATCH IT PRESSED", "WHAT'S IN THE BOTTLE", "PICK YOUR PRESS" or "PRESSED, NOT PROCESSED".
- On hover or focus-visible, the label animates to wdth 125 and turns juice (transition .35s).
- The Doto disclaimer sits at bottom-left.
- It fades in and out over .35s with visibility.

## 6. State machine and input

The page is a pure function of `heroP` (0–1) and a continuous `T`, which moves toward a target `Tt`. With N = 4 flavours, the last carousel state E = 3 + N − 1 = 6, and TMAX = 7.

| T | State |
|---|---|
| 0 | Hero |
| 1 | Lid |
| 2 | Inside |
| 3 | Pomegranate |
| 4 | Life |
| 5 | Valencia Orange |
| 6 | Alphonso Mango |
| 7 | Story |

Segment durations in seconds are [1.2, 1.8, 1.6, .75 per carousel step, 2.0]. T never crosses an integer in one frame. dt is capped at .1. With reduced motion each segment is .25 s. During a menu jump, divide the durations by 3.5.

**Hero scrub.**

- While T = Tt = 0, the wheel adds deltaY/2400 to heroTarget, clamped. Line-mode deltas ×40, page-mode deltas ×VH.
- Each frame, `heroP += (heroTarget − heroP)·(1 − e^(−7·dt))`.
- The first 60% (SPLIT = .6) maps to clip A's frames and the rest to clip B's.
- Hand-off: when heroTarget ≥ 1, heroP > .985 and the last direction was down, set Tt = 1 and flag hero momentum, so the same trackpad fling cannot step again.

**Stepped states.**

- A gesture is any of these:
  - more than 180 ms since the last wheel event;
  - a spike, |d| > max(14, 1.8·peak), where the peak decays ×.9 per event;
  - sustained scrolling: |d| > 8, more than 1.5 s after the last step, and no hero momentum.
- A step needs T = Tt and enough time since the last step: 350 ms normally, 1100 ms between carousel states.
- Otherwise queue one step. It fires when allowed and expires after 1.6 s.
- Stepping back to 0 sets heroTarget = .97, so the video visibly rewinds.

**Other input.**

- **Touch:** in the hero, drag delta×2.4/2400; after the hero, 70 px is one step per touch.
- **Keys:** ↓, PageDown and Space go forward; ↑ and PageUp go back. Ignore Space on a focused button. In the hero each key press moves .16.
- **Arrow buttons:** step only inside 3..E while idle.
- **Menu:** while it is open, ignore the wheel and touch. Esc closes it. Focus moves to the first item on open and back to the button on close.

**Menu jump.**

| Link | Target |
|---|---|
| THE PRESS | heroTarget = 0, Tt = 0 |
| INSIDE | Tt = 2 |
| FLAVOURS | Tt = 3 |
| STORY | Tt = TMAX |

When jumping from the hero, set heroP = heroTarget = 1 first.

**Easing.**

- easeOutCubic, easeOutQuart and easeInOutCubic.
- easeOutBack(t, s) = 1 + (s+1)(t−1)³ + s(t−1)².
- seg(t, a, b) = clamp((t − a)/(b − a)).

**Stage colour.**

| T | Colour |
|---|---|
| ≤ .45 | pulp |
| ≤ 1 | chill |
| ≤ 2.35 | mix(chill → seed, easeOutCubic(seg(T, 1, 1.15))) |
| ≤ E + .45 | wine |
| otherwise | story |

## 7. The DOM bottle

Each bottle is a `div` 1000 px tall and 1000·aspect wide, scaled with transform. It has two children using the same image with `background-size: 100% 100%`:

- the **body**, `clip-path: inset(cap% 0 0 0)`;
- the **cap** inside a wrapper, `clip-path: inset(0 0 (100−cap)% 0)`. The wrapper is translated by −lift·1000 px.

The transform is `translate(x − w/2, y − 500) rotate(rz) scale(sc·sx, sc)` with sc = h/1000. Dim a bottle with `filter: brightness(b)`.

**Poses** (x, y are centres in px; h is height):

| Pose | Desktop | Mobile |
|---|---|---|
| Hero | w = (192/1280)·frameW, h = w/aspect, x = frameX + (640.5/1280)·frameW, y = frameY + (665/720)·frameH − h/2, rz 0 | Same, using the mobile frame fit |
| Orbit | VW/2, .44·VH, h 420U, rz −15° | VW/2, .4·VH, h 260·uM |
| Carousel | VW/2, .45·VH, h 360U, rz 0 | VW/2, .42·VH, h 270·uM |

**Motion by T.**

- **0 < T ≤ 1:** the hero pose. Opacity is easeOutCubic(seg(T, 0, .3)), so it crossfades in under the chill dissolve. The cap is hidden until T = .45. Then lp = seg(T, .45, .85) and lift = (1 − easeOutBack(lp, 1.15))·((y + h)/h + .2), so the cap falls from above the screen and seats with a bounce.
- **1 < T ≤ 2:** lerp(hero → orbit, easeInOutCubic(seg(T, 1, 1.4))).
- **2 < T < 3:**
  - Bottle 0 moves with lerp(orbit → carousel, easeInOutCubic(seg(T, 2.2, 2.8))).
  - Bottle i > 0 enters with e = easeOutQuart(clamp(seg(T, 2.3, 3)·1.3 − .06i)). It is shifted right by (1 − e)·.75·VW with sx = 1 − .5·sin(π(1 − e)), a 2D stand-in for a turn.
- **T ≥ 3, carousel:**
  - k = min(floor(T − 3), N − 2), frac = clamp(T − 3 − k), pos = k + easeOutQuart(frac). When T ≥ E, pos = N − 1.
  - For bottle i, d = i − pos.

  | Property | Value for bottle i |
  |---|---|
  | x | carX + sign(d)·interp(slots, \|d\|)·VW. Slots are [0, .2, .34, .45, .53, .6] on desktop and [0, .62, 1.05, 1.4, 1.7, 2.0]·.55 on mobile. |
  | Scale | interp([1, .66, .62, .58, .55, .52], \|d\|); y = carY − (1 − scale)·h·.06 |
  | rz | −sign(d)·(12·min(\|d\|, 1) + 2·max(\|d\| − 1, 0)). When \|d\| < .5 and the row is gliding, add sin(2π·frac)·(1 − frac)·5. |
  | Brightness | max(.18, lerp(1, .38, clamp(\|d\|)) − .04·max(\|d\| − 1, 0)) |
  | sx | 1 − .3·sin(π·frac) while gliding (the fake turn) |
- **Exit:** the bottle layer opacity is 1 − seg(T, E + .25, E + .45). Hide the bottles when T > E + .45.

## 8. Orbit details

- **Ring.** Radius r = orbit h·.64 (mobile .62). It's an SVG sized 2r + 4, centred on the bottle. Opacity is easeOutCubic(seg(T, 1.1, 1.4)) × the layer fade.
- **Fruit pieces.** Display width is 88U (mobile 58·uM); height keeps each image's aspect. Centres (in ring radii) and base rotations:

  | Piece | Position | Rotation |
  |---|---|---|
  | Pomegranate quarter | (−.62, −.6) | 14° |
  | Strawberry | (.6, −.62) | −22° |
  | Blueberries | (.98, .1) | 8° |
  | Arils | (.66, .66) | −12° |
  | Banana | (−.7, .62) | 18° |

  - Pop-in: p = seg(T, 1.12 + .05i, 1.35 + .05i). Scale = lerp(.6, 1, easeOutBack(p, 1.6)); opacity = easeOutCubic(p).
  - Idle bob, using wall-clock seconds t: y += sin(2.1t + 1.7i)·4·max(U, .6); rotation = base + sin(1.6t + i)·4°. With reduced motion there is no bob.
- **Title.**
  - Top = bottle y + r + 44U (mobile + .66r). The subline sits 10·max(U, .6) below the title.
  - tp = easeOutCubic(seg(T, 1.05, 1.55)). Opacity follows tp, and **wdth animates from 125 to 62**: the press releasing.
- **Subline:** reveal(seg(T, 1.2, 1.6), dy 12).
- **Callouts:** reveal(seg(T, 1.22 + .12i, 1.48 + .12i), dy 0, blur 4).
- The layer fades as 1 − seg(T, 2, 2.2) and is visible only when 1 < T < 2.35.
- `reveal(el, p, dy, blur)` sets opacity = e = easeOutCubic(p), translateY = (1 − e)·dy·max(U, .6) and blur = (1 − e)·blur.

## 9. Pixel dissolves

**Cells.**

- Square cells of side cs = max(9, round(.012·VW)).
- Each cell has a fixed random value from Park–Miller, seed 7 (s = s·16807 mod 2147483647).
- A cell fills, drawn at cs + 1 to avoid seams, when `.6·dist/maxCornerDist + .4·rand < p`.
- Redraw only when p, colour or centre changes. Hide the canvas when p = 0.

**Uses.**

| Dissolve | Canvas | Progress | Colour | Centre |
|---|---|---|---|---|
| Chill | dissA | easeInOutCubic(seg(T, 0, .45)) | chill | hero bottle |
| Wine | dissA | easeInOutCubic(seg(T, 2, 2.35)) | wine | orbit bottle |
| Story | dissB | easeInOutCubic(seg(T, E, E + .45)) | story | carousel bottle |

With reduced motion, a dissolve snaps at p = .5.

## 10. Hero video pipeline

Generated clips have very few keyframes, so seeking `currentTime` stutters. Decode each clip once into frames.

**Primary method: a Web Worker built from a Blob URL.**

- Fetch the whole MP4. Do **not** rely on Range requests, because simple local servers ignore them.
- Run a minimal MP4 demuxer: walk the boxes moov/trak/mdia/minf/stbl and read stsd (avcC or hvcC, for the codec string and description), stsz, stsc, stco/co64, stts, ctts and stss.
- WebCodecs `VideoDecoder` decodes the frames, at most 12 in flight.
- Each frame becomes `createImageBitmap(frame, {resizeWidth: 1280, resizeHeight: 720})`.
- Send it round-robin to 3 nested encoder workers. Each draws it on an OffscreenCanvas and returns a JPEG blob at quality .88.
- **Clip B only:** before encoding, cover the watermark by copying the 64×64 block at (1048, 568) onto (1128, 568) on the same canvas. Do not do this to clip A: it is clean, and the copy would smear its shadow. Apply the same rule in the fallback path.
- Post `{type: 'meta', clip, count}` and `{type: 'frame', clip, idx, blob}`. Decode clip A first, then B.
- **Fallback** (no WebCodecs or OffscreenCanvas, or a decode error): a hidden `<video>` plays at 2× with `requestVideoFrameCallback`, each frame is drawn to a 1280×720 canvas and stored with `toBlob`. Fill any gaps by seeking at 24 fps.

**Display.**

- Global frame index: p < SPLIT maps to A, otherwise to B.
- Decode the frames between the current and target index with `createImageBitmap`: up to 28 ahead and 2 behind, at most 10 at once. Keep about 40 bitmaps and evict the far ones.
- Draw the closest ready bitmap only when it changes.

**Fit.**

- Desktop: cover.
- Mobile: s = min(1.9·VW, 1.15·VH)/1280, centred horizontally, frame centre at .44·VH, filled with pulp. Add 90 px linear fades into pulp at the frame's top and bottom.

**Loader.** Every 120 ms, set `#hLive` to "PRESSING FRAMES 087/192" (the real ready count over the total, padded to 3 digits). When every frame is ready, set it to "SCROLL TO PRESS ↓".

## 11. Signature headline

- **Layout.** Set the title to wdth 125 at 100 px, measure its width, then set its font size to min(100·.92·VW/width, .24·VH).
  - top = VH − fs·.84 − max(18, 30U); on mobile, min(that, frameBottom + 26).
  - left = VW/2 with translateX(−50%).
- **Doto line.** Centred, sitting max(12, 18U) above the title.
- **Every frame while T ≤ 0:**
  - sq = easeInOutCubic(seg(heroP, 0, .38)).
  - fontVariationSettings = 'wdth' lerp(125, 62, sq), 'wght' lerp(760, 900, sq).
  - transform = translateX(−50%) scaleY(1 − .08·sq).
  - Title opacity = 1 − seg(heroP, .34, .46). Line opacity = 1 − seg(heroP, .02, .12).

## 12. Carousel timing

- The layer is visible when 2.3 < T < E + .5. out = 1 − seg(T, E, E + .25).
- **Title:** reveal(seg(T, 2.55, 2.95)·out, dy 14). It sits at top .085·VH (mobile .08).
- **Counter, name and description:**
  - Opacity = seg(T, 2.65, 3)·out·(1 − sin(π·frac)) while gliding, so they dip mid-glide. translateY = (1 − opacity)·10.
  - The text swaps to round(pos).
  - The counter sits at the bottle bottom + 40·max(U, .55) (mobile 28). The name is 10·mu below the counter, the description 12·mu below the name, and the controls 24·mu below the description, with mu = max(U, .6).
- **Controls:** reveal(seg(T, 2.7, 3.05)·out, dy 14). They are clickable only when 3 ≤ T ≤ E.
- **Glow:** 1.1h wide and .28h tall, centred at carY + .47h. `radial-gradient(closest-side, colour, transparent)`, with the colour mixed between the floor(pos) and ceil(pos) flavours. Opacity = seg(T, 2.5, 3)·(1 − seg(T, E, E + .3)).
- **Big track:** opacity is the same as the glow.

## 13. Story timing

- Visible when T > E + .4. Set the video src on first entry, play it on entry and pause it on exit.
- Video and watermark-patch opacity: easeOutCubic(seg(T, E + .45, E + .7)).
- **Patch position:** the clip is drawn with cover at position 30% 50%. Compute its rectangle and place a 2r circle at (1160, 600).
- **Reveals:**
  - Eyebrow: reveal(seg(T, E + .52, E + .75), dy 10).
  - Title: opacity follows st = easeOutCubic(seg(T, E + .55, E + .85)), with **wdth animating from 125 to 62**.
  - Each later item i (paragraph, stat 1, stat 2, stat 3, button, fine print): reveal(seg(T, E + .6 + .035i, E + .8 + .03i), dy 16).

## 14. Persistent UI

- **Section index:** T < 1.5 → 0; T < 2.5 → 1; T < E + .5 → 2; otherwise 3.
- **Indicator visibility:** opacity seg(T, .3, .6). On mobile, multiply by (1 − seg(T, E + .4, E + .6)).
- **Indicator colour:** chill on the wine stage. Ink elsewhere.
- **Menu button colour:** chill while 2.35 < T ≤ E + .45.

## 15. Mobile (portrait, < 820 px)

- **Story:** the video is the top 54% of the screen. Text runs from left 7vw to right 7vw, at top 56%. Title 13vw; tighter margins (8, 12, 16, 18 and 12 px).
- **Carousel:** control gap 12vw. The description wraps at 84vw.
- **Menu:** padding 0 8vw.

## 16. Quality floor

- `:focus-visible` outline: 2px juice, offset 3px.
- `aria-label` on the arrow buttons. `aria-expanded` and `aria-controls` on the menu button. The decorative layers are `aria-hidden`.
- `prefers-reduced-motion`: no CSS transitions, .25 s segments, snapping dissolves, no bob.
- Recompute the layout on resize and when `document.fonts.ready` resolves.
- Animate only transform, opacity and filter. No console errors.

## 17. Acceptance checklist

1. The first screen shows the pomegranate poster, a full-width "COLD-PRESSED" headline and a live frame counter.
2. Scrolling scrubs the video smoothly forward and back. The headline visibly squeezes narrower, then fades. Clip A cuts to clip B at 60%.
3. At the end of the scrub, a chill pixel dissolve grows from the bottle. The labelled bottle sits exactly over the video bottle, and its cap drops from above the screen with a bounce.
4. Next gesture: the stage turns seed pink. The bottle tilts to −15° inside the dotted ring, the fruit pops in and bobs, "POMEGRANATE." widens into place, and the callouts appear one by one.
5. Next gesture: a wine dissolve. Life, Valencia Orange and Alphonso Mango slide in from the right one after another, the glow and the giant outlined name appear, and the counter reads 01 OF 04.
6. Next gesture or the arrow: the row glides with a squeeze "turn". The giant name, glow colour and text change.
7. Next gesture: the bottles break into story-coloured pixels, the pour video fades in, the title widens, and the stats and disclaimer appear.
8. MENU jumps to any section. Esc closes the menu. Scrolling up reverses everything back to the whole pomegranate.
9. Trackpad momentum never skips or locks a step.
10. It works at 1280×800 and 390×844, with every element on screen.
