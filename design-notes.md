# WENWEN STUDIO: Visual Refinement Notes

Suggestions for richer visuals and a more appealing palette on 雯雯雯的虹彩插画宇宙, written December 11, 2026.

## What this is based on

I read the live page at wenwen-studio.wenwen-art.workers.dev. I could see its structure, copy and features: a 3D comic carousel, a 3D "planet" of 28 works, holographic flash cards with five depth layers, a rainbow thin-film coating over every image, four series (绮梦萌趣, 甜蜜双人, 星愿典藏, 先期典藏), and a bilingual Chinese and English interface. I could not see the rendered colors, fonts or spacing, so the color values below are starting points chosen to suit your concept. Send a screenshot or two and I'll tune them against your real artwork.

## What already works

- **A strong concept.** Iridescent coating, glass sheen and holographic cards give the site a point of view that most portfolios lack.
- **Interaction that rewards curiosity.** Drag to rotate, scroll to switch, tap to flip a card. The loading line (正在装裱 3D 全息闪卡…, "mounting your holo card") has real personality.
- **Clear structure.** Four series, 28 works, one author. Visitors know what they are looking at.

The goal is not to add more effects. It is to let the holographic art be the one loud thing and make everything around it work harder to support it.

## The central idea: quiet stage, loud art

Iridescence only reads as magical against a calm background. If the page chrome (buttons, labels, panels) also glows, shimmers or gradients, the coating on the artwork stops standing out. So:

1. Keep the interface colors few and low in saturation.
2. Let the spectrum live inside the artwork and its coating, plus one or two deliberate light moments in the page itself.
3. Let the page background respond to the artwork on screen (see "Series-tinted stage" below).

## 1. Color

### Option A: Midnight Prism (dark, most dramatic for holographic work)

Holographic foil looks best on deep, cool darks because the rainbow shows up as light rather than paint.

| Role | Name | Hex |
|---|---|---|
| Base | Deep indigo ink | #17142B |
| Surface (panels, drawers) | Dusk violet | #241F42 |
| Text | Moon white | #F3EFFA |
| Secondary text | Lilac mist | #B7AFD1 |
| Accent 1 | Holo pink | #FF8FC7 |
| Accent 2 | Prism cyan | #7FE3F0 |

Use the two accents sparingly: pink for primary actions and active states, cyan for hover glints and focus rings. Avoid using both in the same component.

### Option B: Pearl Studio (light, soft, closer to the "萌趣" mood)

A pale, slightly pearly stage makes the work feel like prints on a gallery wall, and the coating reads as a sheen.

| Role | Name | Hex |
|---|---|---|
| Base | Pearl lilac | #EFEAF5 |
| Surface | Soft white | #FBF9FE |
| Text | Plum ink | #2A2340 |
| Secondary text | Dusty violet | #6F6688 |
| Accent 1 | Sakura | #F0A3C4 |
| Accent 2 | Mint glass | #9FE0CF |

This avoids the warm cream and terracotta look that many generated portfolios share, and it keeps the page clearly yours.

### Option C (recommended): Series-tinted stage

Give each of your four series its own hue, and let the page background, glow and accent slowly shift to match the series of the artwork currently centered. This is the single biggest upgrade to "richer visuals" because the whole page feels alive and every series gets its own mood.

How to choose the hues: sample the dominant color of the key artworks in each series (the red outfit in 红衣小冠 is an obvious anchor for the first series), then pull the background to a very dark or very pale version of that hue. Aim for the same lightness across all four so that switching series feels like a change of lighting, not a change of site.

Implementation note: set a CSS variable such as `--series-hue` on the body when the active work changes, and transition it over about 600ms. Compute the hues once ahead of time and store them with each series so nothing is calculated at runtime.

### Color rules to keep it harmonious

- Limit the interface to one base, one surface, one text color and two accents. Everything else should come from the artwork.
- Keep the rainbow effect in the coating, not in buttons, borders and text.
- Check text contrast: body text at least 4.5:1 against its background, and large text at least 3:1. Pastel text on pastel panels is the most common failure.
- Avoid pure black (#000) and pure white backgrounds; tint them toward your base hue so they sit together.

## 2. Richer visuals

### Open with the art, live

The first screen should be the most characteristic thing on the site: one holographic card, large, already catching light and responding to the cursor, with the title small beside it. A big centered title over a plain field is the generic hero; your hero is the coating, so show it moving immediately. Keep WENWEN STUDIO as a modest wordmark rather than the dominant element.

### Light that follows the viewer

- Drive the card's sheen from pointer position on desktop and from device tilt on phones (with a permission prompt where the platform requires one). A highlight that tracks the viewer's hand feels like holding a real foil card.
- Add one soft, large light source behind the active artwork (a blurred radial glow in the series color) so the card appears to emit light onto the stage.
- Keep specular highlights directional and consistent: one imagined light source across the whole page, not one per element.

### Depth and materials around the art

- Give each work a mat or frame treatment that matches its series, such as a thin glass edge, a soft beveled border or a faint paper texture. This makes the art feel presented rather than pasted.
- Add a very fine film-grain overlay (2 to 4 percent opacity) to the stage. It stops large gradients from banding and gives the dark or pearl field a tactile quality.
- On the 3D planet, fade or blur the far hemisphere slightly and brighten the face nearest the viewer. Depth cues make the sphere read as a sphere.
- Cast a soft shadow or colored reflection under the carousel's center card so it sits on a surface.

### Backgrounds with substance

Instead of a flat field, use a slow, low-contrast gradient mesh in the series hue, plus a few large, blurred, out-of-focus shapes pulled from the artwork (a color blob, a star, a ribbon). Keep it at about 10 to 15 percent visibility so it never competes with the work.

### Card backs and details

Since every card flips, the back is a free canvas. Use it for the title, series, year, a short note, and a small holographic emblem or signature mark. Make the back as designed as the front.

## 3. Typography

Type carries personality, and in a bilingual interface it needs two decisions: a Chinese face and a Latin face that feel like they belong together.

- **Chinese titles and series names:** a hand-lettered or kai-style face suits illustration far better than a plain sans. LXGW WenKai (霞鹜文楷) is free, warm and widely used. For something more playful, ZCOOL XiaoWei is another free option.
- **Latin and numerals:** pair with a distinctive but clean family, for example Bricolage Grotesque, Syne or DM Serif Display, rather than a system default.
- **Body and interface text:** Noto Sans SC with a restrained Latin sans, at a comfortable size and generous line height. Keep line length under about 40 Chinese characters.
- Use size, weight and spacing to create hierarchy. Give the wordmark one treatment and keep it consistent everywhere.

### Small things that read as template chrome

A few patterns on the page are common in generated designs, and removing them will make the site feel more personal:

- **Spaced all-caps labels** such as ENTER PORTFOLIO, ALL 28 and CHAPTERS. Use normal case, with bilingual pairs set in two sizes rather than the same line.
- **Arrows added to every link** (→ on 观看作品集, 关于雯雯雯 and the catalog link). Keep them only where something truly moves forward.
- **Dot-joined meta strings** like "28 幅角色原画 · 虹彩玻璃镀膜 · …". Break these into a short sentence and a tidy list.
- **Emoji as icons** (🎡, 🪐, 🌈, ✦). They render differently on every device. Replace them with a small custom icon set drawn in your own line style.

## 4. Motion

- Spend motion in one place: the holographic card and the carousel/planet interactions. They are the star.
- Add one orchestrated entrance on first load (the card rising into place as its coating catches light) rather than fade-ins on every section.
- Keep transitions between series slow and smooth (the color shift above), and make interface hovers quick and small.
- Respect reduced motion: when the visitor prefers it, turn off auto-rotation and tilt effects and show a static, still-shimmering image.

## 5. Copy and interface text

- Your voice is already charming. Keep the loading line and similar moments.
- Make actions say what happens: "Open portfolio", "Flip card", "Show all works". Use the same words in buttons, tooltips and confirmations.
- Shorten the intro panel. The four feature descriptions (carousel, planet, coating, cards) can become four short lines or small icons with one line each, so visitors reach the art sooner.

## 6. Quality floor

- **Performance:** thin-film and 5-layer depth effects are heavy. Lazy-load the 28 images, generate smaller image sizes for the planet, and pause effects for off-screen cards.
- **Mobile:** test the planet and carousel with touch, and keep controls reachable with one thumb.
- **Keyboard and focus:** keep arrow-key navigation, and give every control a clearly visible focus ring in the cyan or pink accent.
- **Alt text:** write a short description for each artwork so the site works for screen readers and shows well when shared.

## 7. Suggested order of work

| Priority | Change | Effort | Impact |
|---|---|---|---|
| 1 | Pick a palette (Option A, B or C) and apply the one-base, two-accent rule | Low | High |
| 2 | Replace emoji and arrow chrome with custom icons and plain links | Low | Medium |
| 3 | Pair a Chinese kai-style face with a distinct Latin face | Low | High |
| 4 | Add the series-tinted stage (background hue shifts per series) | Medium | High |
| 5 | Redesign the hero around one live holographic card | Medium | High |
| 6 | Add pointer and tilt-driven sheen, glow behind the active card | Medium | High |
| 7 | Add grain, framing and depth cues on the sphere | Medium | Medium |
| 8 | Design card backs and tighten intro copy | Medium | Medium |
| 9 | Performance, reduced-motion and contrast pass | Medium | Required |

## What would help me go further

- A screenshot of the home page, the carousel and the planet (dark and light mode if both exist), so I can set exact hues against your real artwork.
- Which direction appeals most: dark Midnight Prism, light Pearl Studio, or the series-tinted stage.
- Whether you want me to build a revised version of the page next.
