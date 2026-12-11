# /nanogen — reference

## Intro

This is the deep reference for the `/nanogen` skill. `SKILL.md` is
the concise top-of-context playbook the agent loads up-front on
every invocation; this file is the long reference consulted on
demand. Jump here when you need the full style catalog, the
asset-prompt templates, the aspect-ratio table, pricing, error
root-causes, environment variables, the verbatim stderr warnings
the CLI emits, or documentation of known Nano Banana gotchas.

Current as of **2026-06-19**. The `gemini-3.x` image models went
GA on 2026-05-28 (the `-preview` ids shut down 2026-06-25); if the
CLI starts logging unknown response parts, this file may be stale.

## Complete style catalog

72 presets across 10 categories. Each preset is identified by its
`slug` (pass via `--style <slug>` — repeatable) and expands to a
descriptive prompt fragment appended to the composed prompt.

**Slug/name identifiers in this catalog are data, not claims of
likeness.** The prose sections of this file avoid naming
trademarked studios or artists; if you see a trademark-adjacent
token in a slug/name line here, it is an identifier referring to a
documented visual aesthetic and not an endorsement or imitation
claim.

### Pixel Art (`pixel-art`)

- **pixel-8bit** — 8-bit Pixel Art
  > 8-bit pixel art with a strictly limited palette of 16 or fewer colors, large visible square pixels, dithered shading, sprite-sheet aesthetic, flat backgrounds, no anti-aliasing, CRT-era home-console look.
- **pixel-16bit** — 16-bit Pixel Art
  > 16-bit pixel art with a 32-to-64 color palette, crisp square pixels, selective dithering, parallax-ready layered backgrounds, cel-style character sprites, saturated yet balanced colors evoking early-1990s cartridge graphics.
- **pixel-32bit** — 32-bit Pixel Art
  > 32-bit pixel art with a large 128-plus color palette, soft anti-aliased edges on select elements, detailed hand-pixeled shading, pre-rendered backdrop feel, painterly sprite highlights, rich late-1990s console aesthetic.
- **pixel-modern-highdetail** — Modern High-Detail Pixel Art
  > Modern high-detail pixel art with hundreds of hand-placed colors, careful sub-pixel shading, animated-looking frames, volumetric lighting suggested through palette choice, intricate micro-detail on characters and props, crisp and readable at 1:1 scale.
- **pixel-isometric-tile** — Isometric Tile Pixel Art
  > Isometric pixel art on a strict 2:1 tile grid, diorama-style scenes, consistent top-left light source, clean stair-stepped diagonals, pastel-to-medium saturated palette, tile-based architecture with readable depth cues.

### Flat / Vector (`flat-vector`)

- **flat-minimalist** — Flat Minimalist
  > Flat minimalist vector illustration with solid color fills, no gradients, no texture, geometric primitives, strong silhouette, generous negative space, confident two-to-four color palette, editorial magazine feel.
- **flat-material-design** — Flat Material Design
  > Flat material-design vector illustration with soft directional drop shadows, elevated card layers suggesting paper depth, bold primary-plus-accent palette, rounded geometry, crisp edges, subtle ink-spill ripple motifs.
- **flat-glassmorphism** — Glassmorphism
  > Glassmorphism aesthetic with frosted translucent panels, subtle backdrop blur, thin white borders, vibrant pastel gradients behind the glass, floating layered UI cards, modern product-landing-page polish.
- **flat-neumorphism** — Neumorphism
  > Neumorphism aesthetic with soft extruded shapes, dual-light inset and outset shadows on a muted monochrome background, matte plastic feel, low contrast, tactile button-like forms, soft shape language throughout.
- **isometric-infographic** — Isometric Infographic
  > Isometric infographic illustration on a 30-degree projection, flat shading with two-tone ambient occlusion, clean vector outlines, saturated corporate palette, exploded miniature cityscape or device cutaway, explanatory diagram feel.

### Painterly (`painterly`)

- **oil-painting** — Oil Painting
  > Traditional oil painting with visible brushwork, layered glazes, warm chiaroscuro lighting, muted earth-tone palette of ochres, umbers and deep greens, canvas weave faintly visible, classical portraiture atmosphere.
- **acrylic-impasto** — Acrylic Impasto
  > Acrylic impasto painting with thick raised paint strokes casting their own micro-shadows, palette-knife textures, saturated modern palette, energetic directional marks, semi-abstract contemporary-gallery mood.
- **gouache** — Gouache
  > Gouache painting with opaque matte color fields, soft paper-grain texture, muted pastel palette with occasional saturated accents, flat layered shapes, picture-book storybook sensibility.
- **watercolor** — Watercolor
  > Watercolor painting with wet-on-wet bleeds, visible paper grain, soft blooming edges, translucent washes over loose pencil underdrawing, limited cool palette with ink accents, delicate botanical-study feel.
- **digital-painting-concept** — Digital Concept Painting
  > Digital concept painting with confident broad brush strokes, cinematic wide-lens composition, atmospheric perspective, moody volumetric light shafts, dramatic rim lighting, rich film-like color grade suitable for pre-production art.

### Drawing / Ink (`drawing-ink`)

- **charcoal** — Charcoal Drawing
  > Charcoal drawing with smudged black-to-grey tonal washes, visible fingertip blending, white-chalk highlights, toothy rag-paper texture, dramatic chiaroscuro, life-drawing studio atmosphere.
- **pencil-sketch** — Pencil Sketch
  > Graphite pencil sketch with layered hatching, soft 2B-to-6B tonal range, visible construction lines kept as part of the finish, light cold-press paper grain, study-book observational feel.
- **pen-ink-crosshatch** — Pen and Ink Crosshatch
  > Pen-and-ink illustration with dense crosshatching, confident contour lines, pure black on off-white paper, varying line weight for depth, no grey tones, nineteenth-century engraving feel.
- **moebius-clear-line** — Clear Line (Moebius-esque)
  > Clear-line comics illustration with uniform black outlines at a single weight, no hatching, flat pastel color fills, wide-open European-bande-dessinee compositions, sun-bleached desert palette, surreal science-fantasy mood.
- **mignola-noir** — Ink Noir (Mignola-esque)
  > High-contrast ink noir comics art with massive solid-black shadow shapes, minimal line detail inside lit areas, blocky geometric silhouettes, limited spot-color palette of sickly greens and dried-blood reds, occult pulp-horror atmosphere.
- **ink-wash-sumi-e** — Ink Wash (Sumi-e)
  > East Asian ink-wash painting with a loaded bamboo brush, swift tonal gradients from jet black to silver grey, abundant negative space, a single focal subject, rice-paper texture, meditative minimalist composition.
- **ukiyo-e** — Ukiyo-e Woodblock
  > Edo-period Japanese woodblock-print aesthetic with flat registered color blocks, confident black keyline, subtle bokashi gradient in the sky, muted indigo and vermilion palette, decorative stylized waves and clouds, kimono-pattern detail.

### Photographic (`photographic`)

- **hyperreal-portrait** — Hyperreal Portrait Photograph
  > Hyperreal studio portrait photograph, 85mm prime lens at f/1.4, soft key light with subtle rim, shallow depth of field, visible skin-pore detail and individual eyelashes, neutral color grade, magazine-cover polish.
- **studio-product** — Studio Product Photograph
  > Commercial studio product photograph with softbox lighting, seamless white or gradient backdrop, subtle contact shadow, crisp reflective highlights, color-accurate neutral grade, centered hero composition.
- **street-photography** — Street Photograph
  > Candid street photograph in 35mm black-and-white with grainy high-ISO film look, decisive-moment composition, deep Zone-System contrast, urban geometry, available-light chiaroscuro, documentary honesty.
- **macro** — Macro Photograph
  > Macro photograph at 1:1 magnification, razor-thin depth of field, jewel-like subject detail, soft diffused ring light, creamy bokeh background, saturated natural colors, nature-journal scientific clarity.
- **astrophotography** — Astrophotography
  > Long-exposure astrophotograph of a star-strewn sky, visible Milky Way core, deep ink-blue and magenta nebular tones, sharp foreground silhouette, subtle star trails, calibrated low-noise color grade.
- **film-grain-35mm** — 35mm Film Grain
  > 35mm color-negative film photograph with organic grain, warm highlights with soft roll-off, slight halation around light sources, gentle magenta-leaning shadows, dated-but-romantic analog snapshot feel.
- **tilt-shift** — Tilt-Shift Miniature
  > Tilt-shift photograph simulating a miniature-model look, extreme depth-of-field falloff at top and bottom, saturated toy-like color boost, high-angle elevated viewpoint, city-street or model-railway composition.
- **polaroid** — Instant Polaroid
  > Instant-film snapshot with white border, square frame, soft vignetting, lifted blacks, warm chemical color shift, mild focus softness, nostalgic pre-digital family-album atmosphere.
- **cyanotype** — Cyanotype
  > Cyanotype print with a signature Prussian-blue and white tonal range, soft tonal gradients from botanical contact-print exposure, fibrous hand-coated paper texture, ghostly silhouette subject, nineteenth-century scientific-illustration feel.
- **infrared** — Infrared Photograph
  > Infrared photograph with surreal white foliage, near-black sky, glowing skin highlights, heightened cloud contrast, soft dreamlike haze, monochrome or false-color swapped-channel palette.

### Animation / Cartoon (`animation-cartoon`)

- **studio-ghibli-esque** — Hand-Drawn Animated Film (Ghibli-esque)
  > Hand-drawn 2D animated-film aesthetic with soft watercolor backgrounds, gentle cel-shaded characters on two tones, pastoral skies with layered painted clouds, warm golden-hour light, whimsical countryside or steampunk-town atmosphere.
- **pixar-cg-esque** — Family-Friendly 3D CG (Pixar-esque)
  > Family-friendly 3D computer-graphics look with slightly stylized proportions, squash-and-stretch-ready forms, soft subsurface-scattered skin, glossy specular highlights, warm cinematic three-point lighting, uplifting feature-film mood.
- **dreamworks-cg-esque** — Adventurous 3D CG (DreamWorks-esque)
  > Adventurous 3D computer-graphics style with slightly angular stylized characters, expressive raised eyebrows, rich detailed textures on fabrics and fur, dynamic wide-lens cinematic camera, saturated action-adventure color grade.
- **cel-shaded-3d** — Cel-Shaded 3D
  > Cel-shaded 3D render with hard-banded two-tone lighting, bold black outlines via inverse-hull, flat textured surfaces with limited gradients, anime-inspired shape language, game-cinematic composition.
- **anime-key-visual** — Anime Key Visual
  > Anime-style promotional key-visual illustration with sharp character linework, soft airbrushed skin shading, detailed hair highlights, painted atmospheric background, slight bloom on light sources, emotional cinematic composition.
- **saturday-morning-retro** — Retro Saturday-Morning Cartoon
  > Retro 1980s Saturday-morning cartoon look with thick black outlines, flat cel-painted colors, slightly registered-off color fills, limited animation held poses, saturated hero-team palette, cheerful action-adventure vibe.
- **bruce-timm-dcau-esque** — Deco Superhero Animation
  > Streamlined deco-influenced superhero animation aesthetic, bold geometric character shapes, strong square jawlines, black-and-limited-color shading, noir-leaning saturated palette against dark skies, mid-1990s animated-series mood.

### Fine Art / Historical (`fine-art-historical`)

- **art-nouveau** — Art Nouveau
  > Art Nouveau decorative illustration with sinuous organic whiplash lines, botanical floral borders, flat muted jewel-tone palette, gold leaf accents, elongated elegant figures, belle-epoque poster-print sensibility.
- **art-deco** — Art Deco
  > Art Deco illustration with symmetrical geometric composition, stepped zigzag motifs, streamlined stylized figures, metallic gold and black palette against deep teal or cream, 1920s-and-1930s luxury-poster sensibility.
- **bauhaus** — Bauhaus
  > Bauhaus composition of primary-color geometric primitives, perfect circles, triangles and rectangles, thick black constructivist lines, grid-based layout, sans-serif typographic mood, early-twentieth-century design-school clarity.
- **impressionism** — Impressionism
  > Impressionist painting with short broken brushstrokes, unblended complementary colors vibrating against each other, plein-air outdoor light, softened edges, emphasis on the impression of shifting daylight over precise detail.
- **cubism** — Cubism
  > Analytical cubist composition with a subject fragmented into overlapping faceted planes, multiple simultaneous viewpoints, muted ochre-and-grey palette, flattened picture-plane depth, early-twentieth-century avant-garde feel.
- **surrealism** — Surrealism
  > Surrealist dreamscape painting with impossible juxtapositions, melting or floating objects, hyper-clear focus across a vast depth of field, muted earth palette under uncanny clear light, tiny distant figures, dream-logic composition.
- **fauvism** — Fauvism
  > Fauvist painting with wildly non-naturalistic saturated color, flat broad brushed planes, bold arbitrary hues for skin and landscape, simplified drawing, joyful early-twentieth-century rebellious palette.
- **expressionism** — Expressionism
  > Expressionist painting with distorted exaggerated forms, jarring clashing colors, swirling turbulent brush strokes, raw emotional charge, thick outlines, early-twentieth-century anxious psychological mood.
- **baroque-chiaroscuro** — Baroque Chiaroscuro
  > Baroque tenebrist painting with a single dramatic warm light source, deep velvety shadow occupying most of the frame, theatrically posed figures, rich ochre-to-crimson palette, seventeenth-century old-master gravitas.

### Game Style (`game-style`)

- **fft-yoshida** — Isometric Tactical RPG (FFT/Yoshida)
  > Isometric tactical RPG aesthetic with chibi 1:2 head-to-body proportions, muted earth-tone palette of aged parchment beiges, warm ambers and olive greens, dark grey outlines, medieval manuscript decorative feel, diorama-quality tiled terrain.
- **tactics-ogre-dark** — Dark Tactical RPG (Tactics Ogre)
  > Dark tactical RPG aesthetic with grounded adult-proportioned character sprites, grim overcast palette of slate blues, oxidized bronzes and blood reds, detailed armored figures, weathered battlefield tiles, somber political-war mood.
- **shining-force-16bit** — 16-bit Tactical RPG (Shining Force)
  > 16-bit tactical RPG sprite aesthetic with cheerful saturated primary-plus-pastel palette, expressive oversized-head character proportions, clean pixel outlines, cartoony hand-painted battlefield tiles, early-1990s console-RPG warmth.
- **fire-emblem-gba** — GBA Tactical RPG (Fire Emblem)
  > Handheld-era tactical RPG aesthetic with compact pixel sprites, vivid jewel-tone palette, expressive map animations, crisp tile-based terrain, anime-styled portrait cut-ins, early-2000s portable-console clarity.
- **disgaea-chibi** — Chibi Strategy RPG (Disgaea)
  > Chibi strategy RPG aesthetic with exaggerated super-deformed proportions, oversized heads, hyper-saturated candy-colored palette, sparkle and flame particle effects, comedic expressive poses, Prinny-plush energy.
- **hd2d-modern-tactics** — HD-2D Modern Tactics
  > HD-2D modern tactics aesthetic combining crisp pixel-art sprites with painterly 3D environments, tilt-shift depth-of-field blur, rich god rays, warm cinematic color grade, diorama-like tilted camera, nostalgic-yet-contemporary mood.
- **metroidvania-painterly** — Painterly Metroidvania
  > Painterly 2D metroidvania aesthetic with hand-painted parallax backgrounds, silhouetted foreground characters, moody cool palette pierced by warm lantern accents, crumbling gothic ruins, melancholy indie-game atmosphere.
- **low-poly-psx** — Low-Poly PSX Era
  > Low-polygon late-1990s console aesthetic with angular untextured-looking meshes, vertex-snapping jitter, warped affine-mapped textures, limited 256-color dithered palette, fog in the distance, raw original-PlayStation rendering charm.
- **ps2-era-character** — PS2-Era Character Rendering
  > Early-2000s sixth-console-generation character rendering with modestly detailed meshes, soft baked-lighting textures, slightly plasticky specular highlights, limited shadow resolution, nostalgic pre-HD action-adventure presentation.
- **modern-indie-platformer** — Modern Indie Platformer
  > Modern indie platformer aesthetic with chunky hand-drawn vector characters, gently animated squash-and-stretch, saturated cheerful palette, layered parallax foliage, subtle post-process bloom, contemporary digital-storefront polish.

### Design / Technical (`design-technical`)

- **blueprint** — Blueprint
  > Technical blueprint drawing with white line work on deep cyan paper, orthographic projections, dimension lines with arrowheads, fine dashed hidden lines, handwritten annotation lettering, early-twentieth-century engineering-office feel.
- **architectural-hyperreal** — Hyperreal Architectural Render
  > Hyperreal architectural rendering with physically-based materials, accurate sun-study lighting, realistic glass reflections, lifestyle people and vegetation at human scale, shallow-to-medium depth of field, high-end property-marketing polish.
- **architectural-sketch** — Architectural Concept Sketch
  > Architectural concept sketch drawn in confident pen outline with loose marker wash, one-or-two-point perspective, soft grey shadow layers, a wash of a single accent color, visible construction guidelines, design-studio charette feel.
- **schematic-diagram** — Schematic Diagram
  > Clean schematic diagram on a neutral-grey grid, standardized electrical-or-mechanical symbols, labeled components, crisp thin black linework, color-coded signal paths, didactic textbook-figure clarity.
- **exploded-view-diagram** — Exploded-View Diagram
  > Exploded-view technical illustration with axonometric projection, components spaced along dashed assembly lines, clean airbrush-style cel shading, neutral muted palette with one accent color, numbered callouts, workshop-manual clarity.

### Speculative / Niche (`speculative-niche`)

- **vaporwave** — Vaporwave
  > Vaporwave aesthetic with a pink-and-cyan neon gradient sky, Roman plaster busts on checkerboard floors, glitching CRT-scanline overlays, Japanese half-width katakana typography, dreamy 1990s-mall nostalgia.
- **synthwave** — Synthwave
  > Synthwave aesthetic with a neon magenta-to-indigo gradient sunset, infinite chrome grid horizon, silhouetted palm trees, chrome wireframe mountains, VHS chromatic aberration, 1980s retro-future arcade mood.
- **solarpunk** — Solarpunk
  > Solarpunk illustration with verdant plant-covered architecture, integrated solar panels and wind turbines, warm optimistic midday light, lush biodiverse palette of greens and sunflower yellows, community rooftop gardens, hopeful ecological-futurism feel.
- **cottagecore** — Cottagecore
  > Cottagecore illustration with a thatched stone cottage amid wildflower meadows, hand-knit textiles, baskets of sourdough and herbs, soft natural daylight, muted sage-and-butter palette, pastoral hand-drawn storybook warmth.
- **dark-academia** — Dark Academia
  > Dark academia illustration with gothic stone university corridors, candlelit leather-bound tomes, wool tartan and tweed textiles, muted ochre-and-oxblood palette, overcast northern-European autumn light, introspective literary mood.
- **cyberpunk-neon** — Cyberpunk Neon
  > Cyberpunk neon-drenched megacity at night, rain-slicked streets reflecting saturated magenta and cyan signage, dense holographic kanji and katakana advertising, volumetric fog, chrome-and-leather cybernetic characters, gritty high-tech-low-life mood.
- **atompunk** — Atompunk
  > Atompunk mid-century-futurist illustration with chrome-finned rockets, atomic orbital logos, pastel turquoise-and-tangerine palette, sweeping googie architecture, starburst accents, 1950s-and-1960s World's Fair optimism.
- **dieselpunk** — Dieselpunk
  > Dieselpunk interwar-futurist illustration with riveted steel hulls, bulbous prop-driven aircraft, smoke-belching exhaust stacks, sepia-and-gunmetal palette, art-deco industrial architecture, 1930s-and-1940s alternate-history mood.
- **brutalist-scifi** — Brutalist Science Fiction
  > Brutalist science-fiction architecture with massive raw concrete megastructures, harsh angular geometry, tiny human figures for scale, overcast diffuse light, desaturated grey-and-rust palette, oppressive retro-future-totalitarian mood.

## Asset-type prompt templates

Templates for common game-dev and illustration assets. Fill in the
bracketed fields. They do **not** use "transparent background"
wording anywhere: for a transparent asset, add `--transparent` and
leave the background out of the prompt (on Nano Banana 3 the model
makes the alpha itself, and background words can fringe the edges;
on other models nanogen adds its own chroma-key sentence).

### Characters / sprites

```
[Style]. [Character description] in [pose]. Facing [direction].
[Outfit / armor / accessories]. [Color palette]. Scene features:
[background context]. For a [genre] game.
```

### Tilesets / terrain

```
[Style]. [Terrain type] tile, seamlessly tileable. Top-down view.
[Lighting direction]. [Color palette]. [Texture details].
```

### Items / icons

```
[Style]. [Item name / type], [key visual details]. Centered on
canvas, small detail zone. [Size context — e.g. "fills 60% of
frame"].
```

### UI elements

```
[Style]. [UI element type] for a [game genre] game. State:
[normal / hover / pressed]. [Color scheme]. [Shape details].
```

### Backgrounds / scenes

```
[Style]. [Scene description]. [Time of day / lighting].
[Mood / atmosphere]. [Perspective]. [Dimensions context — what the
image will be used for].
```

### Portraits

```
[Style]. [Character description], [emotion / expression], [lighting
setup], [background treatment].
```

### Concept art

```
[Style]. [Subject], [environmental context], [mood / theme],
[compositional notes], [lighting].
```

### Transparency workflow (`--transparent`)

`--transparent` picks one of two modes (`--transparent-mode`):

- **`native`** — the default on Nano Banana 3
  (`gemini-nano-banana-3`), the only model that makes a transparent
  background itself (GA 2026-12-08). nanogen adds
  `generationConfig.imageConfig.background: "TRANSPARENT"` to the
  `v1beta` `generateContent` request (Google's docs show the same
  option as `response_format.background` in the Interactions API;
  the values are `AUTO`, `TRANSPARENT` and `OPAQUE`) and nothing to
  the prompt. The model returns an RGBA PNG with real soft alpha, which
  nanogen writes unchanged after checking that some pixels are
  see-through (the JSON's `native` block: `transparentPercent`,
  `softEdgePercent`; images over 25M pixels, i.e. 8K, are not
  decoded, so `checked: false`). It works with `--image` edits (an
  RGBA input keeps its alpha), `--region`, `--history-continue` and
  every size. Google's tips: don't describe a background
  ("checkerboard", "white background") in the prompt, which can
  fringe the edges, and treat pixels with alpha below 16 as empty
  (glows fade out through them). If the result has no transparency,
  nanogen retries once in chroma-key mode (`nativeFallback` in the
  JSON gives the reason); with `--no-auto-retry` or
  `--history-continue` it fails with `E_NATIVE_ALPHA_MISSING`.
  Tested 2026-12-11 on game sprites: the native knight's glowing
  sword kept a clean soft glow on any background, where the
  chroma-key version had a magenta fringe around the glow and a
  purple rim on the armor, and needed its edge-spill retry (two
  calls).
- **`chroma-key`** — every other model (they have no native alpha),
  or on Nano Banana 3 with `--transparent-mode chroma-key` or when
  `--chroma-key`/`--chroma-tolerance` is given. Those models return
  a solid-background image (often JPEG even when PNG is asked for),
  so nanogen synthesizes the transparency. The rest of this section
  describes this mode. The pipeline is:

1. **Prompt augmentation.** A sentence describing the chroma key
   is appended to the composed prompt — coercing the model into
   painting a uniform flat color behind the subject:
   `Solid flat #ff00ff chroma-key background filling the canvas,
   no shadows, no gradients, no background objects.` Edit mode
   (`--image` without `--history-continue`) gets the variant
   `Replace the background with solid flat #ff00ff fill, ...`.

2. **Decode whatever Gemini returned.** PNG goes through a
   built-in PNG codec; JPEG goes through a vendored copy of
   `jpeg-js` (`build/nanogen/vendor/jpeg-decoder.js`). Both paths
   land in the same RGBA buffer.

3. **Key.** Every pixel within Euclidean RGB distance ≤
   `--chroma-tolerance` of `--chroma-key` gets alpha = 0.

4. **Alpha-bleed.** Transparent pixels' RGB is filled from the
   nearest opaque neighbor (BFS). Without this, naive compositors
   show a black or magenta halo around the subject.

5. **Spill suppression.** Visible pixels adjacent to transparent
   ones that look like "almost-key" color (lit by the key, JPEG
   smear) get replaced with the local non-spill average.

6. **Re-encode as PNG with alpha.** Output is always `.png`.

Example:

```bash
nanogen --prompt "pixel-art sprite of a goblin warrior, full body" \
        --style pixel-art \
        --transparent \
        --output goblin.png
```

Flags:

| Flag                    | Default     | Notes                                              |
|-------------------------|-------------|----------------------------------------------------|
| `--transparent`         | off         | Transparent PNG output. Requires `.png`.           |
| `--transparent-mode`    | `native` on Nano Banana 3, else `chroma-key` | `native` or `chroma-key`. |
| `--chroma-key <#hex>`   | `#ff00ff`   | Magenta — rare in natural imagery, fewer false transparents than green.|
| `--chroma-tolerance <n>`| `60`        | Integer 0–442. Higher = more aggressive removal.   |

Output JSON includes a `chroma` block:

```json
{
  "chroma": {
    "chromaKey": "#ff00ff",
    "tolerance": 40,
    "width": 1024,
    "height": 1024,
    "sourceMimeType": "image/jpeg",
    "removedPixels": 543210,
    "retainedVisiblePixels": 505366,
    "alphaBleedPixels": 543210,
    "spillSuppressedPixels": 2104
  }
}
```

#### Known limits (chroma-key mode)

- **Alpha is binary.** Soft edges (smoke, hair fringe, motion
  blur) won't get partial alpha — they'll either be opaque or
  cut. For soft edges use native mode (Nano Banana 3).
- **`--transparent` + `--region` is rejected** (`E_TRANSPARENT_REGION_CONFLICT`).
  The whole-canvas chroma prompt conflicts with regional edits.
  Native mode has no such conflict.
- **`E_CHROMA_NO_MATCH`** if the model ignored the prompt suffix
  and painted no key-colored pixels. Retry with a higher
  `--chroma-tolerance`, or a more contrast-y `--chroma-key` for
  the subject (e.g. `#00ff00` for portraits with lots of red).
- **Max image size:** ~25M pixels (≈ 5000×5000). Hard-limit in
  the codec to prevent runaway memory use.
- **Tolerance tuning.** PNG returns from Gemini are clean and
  tolerance ~20 suffices. JPEG returns smear the key cluster
  and want 50–70 — the magenta key gets compressed to ≈40 RGB
  distance, so anything below 50 leaves a visible spill ring.
  Default is 60 (empirically clean across pixel-art sprites,
  flat icons, and photographic subjects on Gemini 3.1 Flash
  output). Drop to 30–40 only when the subject contains
  saturated near-magenta colors that would otherwise be eaten.

## Aspect ratio guidance

nanogen accepts 14 aspect ratios via `--aspect <r>`. Pick based on
target canvas:

| Ratio | Suggested uses |
|---|---|
| `1:1` | Square avatars, items, icons, tiles, social-media posts. |
| `4:3` | Classic display, illustrated book spreads, older monitors. |
| `3:4` | Portrait illustrations, character portraits, tall items. |
| `3:2` | 35mm-film-style photographs, wide landscape postcards. |
| `2:3` | Portrait photography, book covers, character sheets. |
| `16:9` | Widescreen backgrounds, YouTube thumbnails, cinematic scenes. |
| `9:16` | Phone wallpapers, vertical short-form video, story panels. |
| `21:9` | Ultrawide cinematic backdrops, panoramic scenes. |
| `4:5` | Instagram-portrait native crop, modern magazine portraits. |
| `5:4` | Medium-format-photo look, slightly wider square. |
| `1:4` | Tall banner, vertical sidebar artwork. |
| `4:1` | Wide banner, letterhead, title-card strip. |
| `1:8` | Extreme vertical banner (rare; test first). |
| `8:1` | Extreme horizontal banner (rare; test first). |

For text-heavy output (posters, logos), prefer the widest aspect
that fits the text — narrow aspects tend to produce cramped
typography.

## Pricing

Nano Banana per-image costs (unchanged through the 2026-05-28 GA
transition; verified 2026-06-19) (USD):

| Model | Size | $/image |
|---|---|---|
| `gemini-nano-banana-3` | 1K | $0.0336 |
| `gemini-nano-banana-3` | 2K | $0.0504 |
| `gemini-nano-banana-3` | 4K | $0.113 |
| `gemini-nano-banana-3` | 8K | $0.3402 |
| `gemini-nano-banana-2.1` | 1K / 2K / 4K | $0.0336 / $0.0504 / $0.113 |
| `gemini-3.1-flash-lite-image` | 1K | $0.0336 |
| `gemini-3-pro-image` | 1K | $0.134 |
| `gemini-3-pro-image` | 2K | $0.134 |
| `gemini-3-pro-image` | 4K | $0.24 |
| `gemini-3.1-flash-image` | 512 | $0.022 |
| `gemini-3.1-flash-image` | 1K | $0.034 |
| `gemini-3.1-flash-image` | 2K | $0.050 |
| `gemini-3.1-flash-image` | 4K | $0.076 |

Nano Banana 3, 2.1 and Lite prices are from Google's pricing page
(checked 2026-12-11); thinking tokens are billed on top at the text
output rate ($7.50 per million for 3 and 2.1).

Batch API (not used by this CLI): 50% off output tokens, 24h
turnaround.

Nano Banana 3, 2.1 and Lite have no free tier: a free-tier key
needs `--model gemini-3.1-flash-image` (or another model your
account's limits allow). Free-tier quota specifics change per account. Check
https://aistudio.google.com/rate-limit for your account's limits.

## Error code reference

Each `E_*` code with a root-cause paragraph. Grouped the same as
SKILL.md's table.

### Arg validation

- **E_MISSING_OUTPUT** — `--output <path>` is required on every
  invocation (including `--dry-run`). The CLI refuses to infer a
  default path because silently writing to `nanogen-out.png` in
  the current directory is rarely what the user wanted.
- **E_MISSING_PROMPT_OR_IMAGE** — Neither `--prompt` nor
  `--image` was provided. Generate mode needs `--prompt`; edit
  mode needs at least one `--image` (and an instruction — see
  `E_EDIT_NEEDS_INSTRUCTION`).
- **E_EDIT_NEEDS_INSTRUCTION** — `--image` was supplied but
  neither `--prompt` nor `--region` describes the edit. Gemini
  needs either a full prompt or a region description to know what
  to do with the image.
- **E_BAD_OUTPUT_EXT** — `--output` must end in `.png`, `.jpg`,
  `.jpeg`, or `.webp`. The CLI uses the extension to pick the
  `responseMimeType`.
- **E_UNKNOWN_MODEL** — `--model` is not one of the supported
  ids (or the `nb3` / `flash` / `pro` / `lite` aliases). Model names
  change across GA rollouts; check `--help` output.
- **E_BAD_ASPECT** — Aspect ratio not one of the 14 valid
  strings. Gemini will reject anything else server-side, so the
  CLI guards client-side.
- **E_BAD_SIZE** — `--size` must be `512`, `1K`, `2K`, `4K` or `8K`
  with the literal capital `K`. `"1k"` (lowercase) is rejected
  so config drift doesn't silently fall through to the API.
- **E_SIZE_MODEL_MISMATCH** — `512` is `gemini-3.1-flash-image`
  only (Nano Banana 3, 2.1, Lite and Pro have no 512 option), and
  `8K` is `gemini-nano-banana-3` only.
- **E_BAD_THINKING** — `--thinking` must be `low`, `medium`,
  `high`, or `minimal`.
- **E_THINKING_MODEL_MISMATCH** — each model takes a subset:
  Nano Banana 3 and 2.1 `minimal`/`medium`/`high` (`medium` is
  their default); Lite and 3.1 Flash `minimal`/`high`; Pro
  `low`/`medium`/`high`. Checked against the live API on 2026-11-06
  and, for Nano Banana 3, 2026-12-11.
- **E_BAD_SEED** — `--seed` must parse as an integer. Floats,
  NaN, and empty strings are rejected.
- **E_BAD_TEMP** — `--temperature` must parse as a finite float.
- **E_BAD_SAFETY_CAT** — `--safety <CATEGORY>=<THRESHOLD>` with
  an unrecognized `<CATEGORY>`. The five valid categories are in
  "Env vars" below.
- **E_BAD_SAFETY_THRESHOLD** — Invalid `<THRESHOLD>`. Valid
  values: `OFF`, `BLOCK_NONE`, `BLOCK_ONLY_HIGH`,
  `BLOCK_MEDIUM_AND_ABOVE`, `BLOCK_LOW_AND_ABOVE`.
- **E_IMAGE_NOT_FOUND** — Path passed to `--image` does not exist
  or is unreadable. Check for typos / permissions.
- **E_BAD_IMAGE_EXT** — Input images must be `.png`, `.jpg`,
  `.jpeg`, or `.webp`. HEIC, AVIF, and others are not accepted.
- **E_IMAGE_EMPTY** — The image file is zero bytes. The CLI
  refuses to upload empty bytes even though the API would
  technically accept them.
- **E_IMAGE_TOO_LARGE** — Max 15 MB per input image. Gemini's own
  limits are higher, but this CLI caps at 15 MB for latency and
  base64-overhead reasons.
- **E_IMAGE_MIME_MISMATCH** — The file's magic bytes do not
  match its extension (e.g. a `.png` that's actually a JPEG).
  Rename or re-export the file.
- **E_TOO_MANY_IMAGES** — Max 14 `--image` refs per invocation.
  Every model accepts multi-image composition; 14 is Google's
  documented ceiling (for Nano Banana 3: up to 10 object images and
  4 character images).
- **E_UNKNOWN_FLAG** — The CLI hit a `--flag` it doesn't
  recognize. Run `--help` to see the full surface.
- **E_UNKNOWN_STYLE** — The slug passed to `--style` is not in
  `styles.json`. See the catalog above for the 72 valid slugs.
- **E_REGION_WITHOUT_IMAGE** — `--region` is edit-mode-only. It
  has no effect in generate mode; passing it without `--image`
  is almost certainly a bug.
- **E_TRANSPARENT_REQUIRES_PNG** — `--transparent` synthesizes a
  PNG with alpha. JPEG and WEBP outputs are rejected; pass
  `--output …png`.
- **E_TRANSPARENT_FLAGS_WITHOUT_TRANSPARENT** — `--chroma-key`,
  `--chroma-tolerance`, and `--transparent-mode` are no-ops unless
  `--transparent` is set; rather than silently ignore them, the
  CLI fails fast.
- **E_TRANSPARENT_REGION_CONFLICT** — in chroma-key mode,
  `--transparent` and `--region` cannot be combined. The
  whole-canvas chroma prompt conflicts with regional edit
  instructions. Native mode (Nano Banana 3) allows it.
- **E_BAD_TRANSPARENT_MODE** — `--transparent-mode` must be
  `native` or `chroma-key`. `native` needs a model with native
  transparency (Nano Banana 3) and can't take `--chroma-key` or
  `--chroma-tolerance`; chroma-key can't key an 8K image (past the
  25M-pixel limit).
- **E_NATIVE_ALPHA_MISSING** — native mode got back an image with
  no transparent pixels (or not a PNG) and no chroma-key fallback
  ran (`--no-auto-retry`, `--history-continue`, or the fallback
  request itself failed). Re-run, or use `--transparent-mode
  chroma-key`.
- **E_BAD_CHROMA_KEY** — `--chroma-key` must be a 6-digit hex
  color like `#ff00ff`. Named colors and shorthand `#f0f` are
  not accepted.
- **E_BAD_CHROMA_TOLERANCE** — `--chroma-tolerance` must be an
  integer in `0..442` (inclusive). 442 is `ceil(sqrt(3·255²))`,
  the maximum possible RGB distance.
- **E_CHROMA_NO_MATCH** — Post-processing found no pixels within
  tolerance of the chroma key. The model painted no key-colored
  background. Retry; if it recurs, raise `--chroma-tolerance` or
  pick a chroma color the subject doesn't already contain. The
  error payload includes `chromaKey`, `tolerance`, and
  `retainedVisiblePixels` so you can decide which knob to turn.
- **E_CHROMA_BAD_PNG** — The PNG codec couldn't parse the
  response bytes (missing signature, bad CRC, unsupported color
  type/bit-depth/interlace). Only 8-bit RGB/RGBA non-interlaced
  PNGs are supported.
- **E_CHROMA_BAD_JPEG** — The JPEG decoder rejected the response
  bytes. Most likely Gemini returned a JPEG variant `jpeg-js`
  doesn't handle (progressive, arithmetic-coded). Retry once;
  persistent → file an issue with the bytes attached.
- **E_CHROMA_TOO_LARGE** — Image exceeds the 25M-pixel chroma-key
  cap (in-memory safety guard). Drop `--size`.
- **E_CHROMA_UNSUPPORTED_MIME** — Gemini returned a MIME the
  chroma-key pipeline can't transcode (e.g. WEBP). Retry; if it
  recurs, file an issue.

### Env

- **E_NODE_TOO_OLD** — The CLI requires Node >= 20.12 for
  `process.loadEnvFile` and `AbortSignal.timeout`. Upgrade Node
  or use `nvm`.
- **E_MISSING_API_KEY** — Neither `GEMINI_API_KEY` nor
  `GOOGLE_API_KEY` is set in the environment, and no `.env`
  file containing either was found when walking upward from
  `cwd` or the CLI's own directory. See the setup doc for how
  to fix.
- **E_BAD_STYLES_CATALOG** — `styles.json` failed schema
  validation at startup (missing fields, duplicate slugs, bad
  types, wrong category count). Reinstall the skill or restore
  `styles.json` from the build tree.
- **E_STYLE_AUTHOR_POLICY** — A preset in `styles.json` contains
  a trademarked-studio-or-artist token in a field where it isn't
  allowed. Same fix: reinstall from the canonical tree.

### Continuation

- **E_CONTINUE_UNKNOWN_ID** — `--history-continue <id>` didn't
  match any entry in `.nanogen-history.jsonl` (exact match only,
  no prefix search, because an ambiguous continuation would
  round-trip the wrong `thoughtSignature` and Gemini would 400).
- **E_CONTINUE_MISSING_SIGNATURE** — The prior entry keeps its
  `thoughtSignature` in `.nanogen-history/<id>.sig` beside the
  history, and that file is missing or no longer matches. Either
  the folder wasn't moved or kept along with
  `.nanogen-history.jsonl`, or the signature was pruned (only the
  newest 20 are kept; `NANOGEN_HISTORY_SIGNATURES` changes that),
  or a later generation with the same id replaced it. Edit the
  image with `--image` instead, or regenerate it and continue from
  the new id.
- **E_CONTINUE_NO_SIGNATURE** — The prior entry has no
  `thoughtSignature`. This happens if it was produced by a
  non-Gemini-3 model, a legacy CLI version, or a refusal path.
  Regenerate the prior turn with a Gemini-3 model and continue
  from the fresh row.
- **E_CONTINUE_REFUSED_ENTRY** — The prior entry was a refusal
  (`refusalReason` non-null). There's no image and no
  `thoughtSignature` to continue from. Generate a successful
  turn first, then continue.
- **E_CONTINUE_MISSING_OUTPUT** — The prior entry points at an
  `output` path that no longer exists on disk. The CLI needs the
  actual bytes to re-send; it does not cache them separately.
  Re-run the prior turn, then use the fresh id.
- **E_CONTINUE_UNKNOWN_MIME** — The prior entry's `outputFormat`
  field is missing AND a magic-byte probe on the file couldn't
  identify it. Re-generate the prior turn.
- **E_CONTINUE_WITH_PARENT** — You passed both
  `--history-continue` and `--history-parent`. Continuation
  already implies a parent relationship; providing both is
  nonsensical and almost certainly a mistake.

### HTTP

- **E_CONTENT_POLICY** — Gemini returned a 400 whose body
  indicates a content-policy block. Rephrase the prompt away
  from named real people, violent subjects, copyrighted
  characters, or minors in sensitive contexts. Do not retry
  verbatim.
- **E_BAD_REQUEST** — Generic 400 from Gemini with no image-size
  hint. Read the stderr body for detail — it's often a
  malformed safety category or an unsupported flag combo.
- **E_BAD_REQUEST_IMAGE** — 400 whose body references image
  size or count. Usually an input image is too big, too small,
  or in an unsupported format. Re-export and retry.
- **E_AUTH** — 401. The key is invalid, revoked, or has a typo.
  Regenerate at https://aistudio.google.com/app/apikey.
- **E_ADMIN_DISABLED** — 403 from a Google Workspace account
  whose admin has disabled image generation at the tenant level.
  Ask IT or use a personal Google account.
- **E_REGION** — 403 from a country or region where the Gemini
  image API is not available (sanctioned countries, or
  occasionally new model rollouts that haven't reached
  the caller's region).
- **E_FORBIDDEN** — Generic 403. Read stderr body — could be
  billing disabled, quota not enabled for this project, etc.
- **E_MODEL_NOT_FOUND** — 404 on the model id. Models get
  renamed across GA rollouts; double-check `--model` spelling.
- **E_RATE_LIMIT** — 429 after the retry budget was exhausted.
  Either wait for your quota window to reset, or upgrade tier.
- **E_UPSTREAM_5XX** — Gemini returned 5xx after the retry
  budget. Usually transient; try again in a few minutes.
- **E_UNEXPECTED_HTTP** — Anything else: an unrecognized status
  code, a parse failure on the response body, or a timeout
  before the first byte. Stderr has the detail.
- **E_REFUSED** — The model returned a "soft refusal" — a
  success-shaped response with no image data and an explanatory
  text. Rephrase the prompt; same rules as `E_CONTENT_POLICY`.

## Environment variables

### Required

| Var | Purpose |
|---|---|
| `GEMINI_API_KEY` | **Preferred.** The official Gemini key env var. |
| `GOOGLE_API_KEY` | Fallback. Using it emits a stderr warning. |

**Precedence note (deviates from the Google SDK):** nanogen
prefers `GEMINI_API_KEY` over `GOOGLE_API_KEY`. The Google SDK
does the inverse. Rationale: Gemini is the brand and the official
docs tell users to set `GEMINI_API_KEY`. If both are set,
`GEMINI_API_KEY` wins.

The CLI also reads `.env` files: it walks upward from `cwd` first,
then from `__dirname`, and uses the first `.env` it finds that
declares either key. The reader is a hand-rolled parser; it does
NOT call `process.loadEnvFile`, because that API throws on missing
files and does not overwrite an already-set empty value (common
CI failure mode: `GEMINI_API_KEY=""` silently blocks `.env` from
supplying a real value).

### Optional

| Var | Purpose |
|---|---|
| `NANOGEN_HISTORY_SIGNATURES` | How many signature files to keep in `.nanogen-history/` (newest first). Default 20; `all` keeps every one. |

### Test-only

These are used by the test suite and not intended for end-user
configuration:

| Var | Purpose |
|---|---|
| `NANOGEN_API_BASE` | Override the Gemini API base URL. Tests point at an in-process mock (`http://127.0.0.1:<port>`). |
| `NANOGEN_RETRY_BASE_MS` | Base exponential-backoff delay in ms. Default 1000; tests set 5. |
| `NANOGEN_FETCH_TIMEOUT_MS` | Per-attempt fetch timeout in ms. Default 300000 (5 minutes; Google says 4K and 8K at high thinking can take several minutes). |
| `NANOGEN_MAX_RETRIES` | Retry count. Default 3 (→ 4 total attempts); `0` makes a single attempt. |
| `NANOGEN_DOTENV_PATH` | Pin `.env` resolution to a specific file; bypass the cwd/`__dirname` walker. Unset in production. Tests set it to a tempdir `.env` for hermetic isolation. Set to a nonexistent path to force the "no `.env` anywhere" path. |
| `NANOGEN_STYLES_PATH` | Alternate path to a `styles.json` catalog. |

### Safety categories

Valid `<CATEGORY>` values for `--safety <CATEGORY>=<THRESHOLD>`
(case-insensitive; underscores or friendly aliases both accepted):

- `HARM_CATEGORY_HARASSMENT`
- `HARM_CATEGORY_HATE_SPEECH`
- `HARM_CATEGORY_SEXUALLY_EXPLICIT`
- `HARM_CATEGORY_DANGEROUS_CONTENT`
- `HARM_CATEGORY_CIVIC_INTEGRITY`

Valid `<THRESHOLD>` values: `OFF`, `BLOCK_NONE`,
`BLOCK_ONLY_HIGH`, `BLOCK_MEDIUM_AND_ABOVE`,
`BLOCK_LOW_AND_ABOVE`.

## Pinned stderr-warning strings

The CLI emits the following warnings to stderr verbatim. Tests
assert on them; document them here so agents and users can grep
for root causes.

1. `nanogen: --safety <CATEGORY> specified multiple times; using last value`
2. `nanogen: using GOOGLE_API_KEY. Prefer GEMINI_API_KEY to match Gemini docs.`
3. `nanogen: --history-parent "<value>" not found in .nanogen-history.jsonl; continuing anyway.`
4. `nanogen: API returned image/<x>; wrote "<renamed-path>" (renamed from ".<requested-ext>" to match actual MIME; pass --output with a matching extension to silence this).`
5. `nanogen: --history-continue source used model "<A>"; continuing with model "<B>". Gemini may 400 on thoughtSignature format mismatch.`

`<CATEGORY>`, `<value>`, `<x>`, `<A>`, and `<B>` are placeholder
substitutions — the surrounding text is fixed and matches
byte-for-byte. None of these warnings cause the CLI to exit
non-zero; they're advisory.

## Known gotchas

The Nano Banana / Gemini 3 image API has several footguns worth
flagging:

1. **`thoughtSignature` MUST be preserved verbatim on multi-turn.**
   If you modify, shorten, or re-encode it between turns, Gemini
   400s with a confusing format-mismatch error. The CLI handles
   this automatically via `--history-continue`; do not try to
   build the `contents` array by hand.
2. **Mixed `IMAGE+TEXT` output in one call is unreliable.** If
   you ask the model to return both an image and a text
   explanation in the same response, you often get only one. The
   CLI treats any non-image part as either a refusal (if no
   image was returned) or extra context (logged, then ignored).
3. **Text-in-image below 2K is often garbled.** Logos, posters,
   UI mockups, and anything with readable typography should use
   `--size 2K` (or `4K`) + `--thinking high`. Small sizes
   regularly produce convincing-looking-but-unreadable
   "almost-text".
4. **Model lineups change on a deprecation clock.** The
   `gemini-3.x` image models went GA on 2026-05-28; the older
   `-preview` ids shut down 2026-06-25. Response shape, pricing,
   and availability may change across rollouts. The CLI logs
   unknown response parts rather than crashing, so a new part type
   surfaces as a warning rather than an outage.
5. **Google Workspace admin lockout is possible.** Enterprise
   Google accounts may have image generation disabled at the
   tenant level. If you see `E_ADMIN_DISABLED`, either ask your
   workspace admin or switch to a personal Google account.
6. **Sanctioned-country access returns `E_REGION`.** Some
   countries are entirely blocked from the Gemini image API
   regardless of key validity.
7. **EXIF orientation is NOT auto-applied.** An image exported
   with an EXIF rotation flag is uploaded in its stored
   orientation, not its visually-correct one. Pre-normalize
   inputs if orientation matters: re-save with a tool that bakes
   rotation into pixel data.
8. **Safety defaults are OFF in 2026.** If you want any
   filtering, set the thresholds explicitly via `--safety`.
   Server defaults historically flipped between restrictive and
   permissive; as of April 2026 the defaults are the most
   permissive. Do not rely on the default staying permissive
   forever.

## Version note

This reference is current as of **2026-06-19**. The `gemini-3.x`
image models are GA (the `-preview` ids shut down 2026-06-25); if
`generateContent` starts returning an unexpected schema part, the
CLI will log it to stderr rather than crashing, and this file
should be updated.
