---
name: nanogen
description: >-
  Generate or edit images via Google's Nano Banana (Gemini image
  models). Text-to-image, multi-image edit with natural-language
  region guidance, multi-turn iterative editing via
  thoughtSignature continuation. 72 built-in style presets across
  10 categories. Requires GEMINI_API_KEY.
argument-hint: "<prompt> [--style <slug>] [--image <path>] [--region <desc>] [--output <path>] [flags]"
disable-model-invocation: false
allowed-tools: "Bash(node ${CLAUDE_SKILL_DIR}/generate.cjs *), Bash(node */nanogen/generate.cjs *)"
---

# /nanogen — Image generation and editing via Gemini Nano Banana

## 0. Top rule — read this first

**Do NOT invoke the CLI unless `GEMINI_API_KEY` (or `GOOGLE_API_KEY`
as a fallback) is set in the environment. A dry-run (`--dry-run`) is
always safe and requires no API key.**

Before any real invocation, verify:

```bash
node ${CLAUDE_SKILL_DIR}/generate.cjs \
  --prompt preflight --output /tmp/nanogen-preflight.png --dry-run
```

`--dry-run` was already the zero-cost "would this request look
right?" primitive. It now ALSO reports whether a real invocation
would find a key — via `keyResolved`/`keySource`/`keyPrefix`/
`keyLength` fields in its stdout JSON. The full key is never
printed; dry-run never hits HTTP regardless of key presence.

Exit code is always 0 on valid args (dry-run's contract is "safe
preview"). The skill layer inspects the JSON:

- **`keyResolved: true`** → proceed. `keySource` tells you
  where the key came from (`env:GEMINI_API_KEY`, `env:GOOGLE_API_KEY`,
  or a `.env` path).
- **`keyResolved: false`** → STOP. Tell the user how to add a key:
  1. Create a Gemini API key at <https://aistudio.google.com/app/apikey>.
  2. Add `GEMINI_API_KEY=<key>` to a `.env` file at the project root
     (or export `GEMINI_API_KEY` in the shell).
  3. Re-run the request. More detail:
     <https://github.com/zeveck/nanogen/blob/main/reports/nanogen-api-key-setup.md>.

Do NOT use `printenv GEMINI_API_KEY` as the preflight — it ONLY
reads shell-exported env vars and misses the documented setup
workflow (key in `.env`, not exported). The CLI's own resolver
walks `.env` files, so the dry-run probe is the authoritative
check.

If the user gets stuck on `E_MISSING_API_KEY`, do not retry
blindly — the CLI fails fast and gives no interactive prompt.
Point them at the steps above and wait for them to add the key.

## 1. Two modes

The CLI has exactly two modes, selected by whether any `--image`
flag is present:

- **Generate mode** — no `--image`. Text-to-image. `--prompt` is
  required.
- **Edit mode** — one or more `--image` (up to 14). Either
  `--prompt` or `--region` must be supplied (or both).

Decision tree:

- User already has an image they want modified? → **Edit mode**
  (`--image <path>` + describe the change in `--prompt` or
  `--region`).
- User wants a new image from a description alone? → **Generate
  mode** (`--prompt "..." --output out.png`).

Output format is determined by the extension of `--output`:
`.png`, `.jpg`/`.jpeg`, or `.webp`.

## 2. Picking styles

The catalog has **72 preset slugs** across **10 categories**:
`pixel-art`, `flat-vector`, `painterly`, `drawing-ink`,
`photographic`, `animation-cartoon`, `fine-art-historical`,
`game-style`, `design-technical`, `speculative-niche`. See
`${CLAUDE_SKILL_DIR}/reference.md` for the full catalog.

Rules:

1. Skim the 10-category summary in `${CLAUDE_SKILL_DIR}/reference.md`.
2. Match user intent to 1–3 relevant categories.
3. Pick **1–2 style slugs** (rarely more — excessive stacking
   produces muddy output).
4. If the user's request is already highly specified
   ("photorealistic studio shot of X with 85mm f/1.4 lens"), default
   to **no** style — the prompt itself is doing the work.

Pass styles via `--style <slug>` (repeatable). Each resolves to a
preset prompt fragment appended as ` Style: ...` to the base text.

## 3. Asset-type defaults

When the user invokes `/nanogen` without a `--output` path, infer an
**asset type** from the request, then pick defaults for (a) output
path, (b) model, (c) aspect, (d) size, (e) style hints.

### Output path convention

Route outputs into `assets/<category>/<slug>.<ext>` under the caller's
cwd. Mirrors imagegen's layout so repos that use both skills stay
tidy. The CLI's `fs.mkdirSync(..., {recursive: true})` handles
missing subdirectories automatically when you pass a nested
`--output`.

| Asset type | Output path |
|---|---|
| Characters / sprites | `assets/sprites/<slug>.<ext>` |
| Tilesets / terrain | `assets/tiles/<slug>.<ext>` |
| Items / icons | `assets/items/<slug>.<ext>` |
| UI elements | `assets/ui/<slug>.<ext>` |
| Backgrounds / scenes | `assets/backgrounds/<slug>.<ext>` |
| Portraits | `assets/portraits/<slug>.<ext>` |
| Concept art | `assets/concept/<slug>.<ext>` |
| Diagrams / schematics | `assets/diagrams/<slug>.<ext>` |
| Text-heavy images (logos, posters) | `assets/typography/<slug>.<ext>` |
| Effects (VFX / shader stills) | `assets/effects/<slug>.<ext>` |

Rules for `<slug>`:

- Derive from the user's description: lowercase, kebab-case, ≤ 40
  chars. Example: `"a 16-bit warrior with a huge sword"` →
  `warrior-16bit-huge-sword` or `warrior-16bit`.
- If the user already supplied a file path in `--output`, honor it
  verbatim. Do not reroute into `assets/`.
- If the user asked for a specific directory (`"save it in
  /tmp"`), honor that.

Rules for `<ext>` — important for Gemini's real output behavior:

- **Prefer `.jpg` for pixel-art, flat-vector, design-technical,
  animation-cartoon, drawing-ink, photographic, and painterly
  output.** Gemini predominantly returns JPEG bytes for image
  requests regardless of the filename we pass. Naming the output
  `.jpg` up-front means the CLI's ext-vs-returned-MIME warning
  doesn't fire and the file doesn't need renaming after.
- Reserve `.png` for cases where the user explicitly asks for PNG
  (and accept that Gemini may still return JPEG bytes, triggering
  a stderr warning and a follow-up rename).
- `.webp` is available if the user asks; rare.

### Model / aspect / size defaults

Default model is **Nano Banana 3** (`gemini-nano-banana-3`, alias `nb3`),
which Google recommends for new projects (GA 2026-12-08). It costs the same
as 2.1, takes 1K/2K/4K/**8K** (no 512), thinking `minimal`, `medium` (its
default) or `high`, up to 14 reference images, and is the only model that
makes **transparent backgrounds natively** (see below). It is **paid tier
only** (as are 2.1 and Lite): a free-tier key gets a quota error, so check
Google's rate-limit page for what the key's tier allows. `--model flash` is Nano Banana 2.1
(`gemini-nano-banana-2.1`), still served with no shutdown date: same sizes
minus 8K, same thinking levels. Nano Banana 2 (`gemini-3.1-flash-image`) is
deprecated (2026-10-06) but still served; pass it by full name (it's the
only one with 512). `--thinking minimal` roughly halves the time on 3 and
2.1. Pro (`--model pro`)
produces a small visible quality gain on fluffy / vector /
fringe-sensitive subjects; for most use cases the default is fine. `--model lite`
(`gemini-3.1-flash-lite-image`) is the fastest and cheapest, but weaker
with several reference images and multi-turn edits, and its
"solid background" can drift off the requested key color. Users who want Pro everywhere
can set `NANOGEN_MODEL=pro` in their `.env`. When asked "what models do I
have?", run `node ${CLAUDE_SKILL_DIR}/generate.cjs --list-models` and report the approved set.

| Asset type | Default model | Default aspect | Default size | Style category hints |
|---|---|---|---|---|
| Characters / sprites | `nb3` | 2:3 or 3:4 | 1K | `pixel-art`, `animation-cartoon`, `fine-art-historical` |
| Tilesets / terrain | `nb3` | 1:1 | 1K | `pixel-art`, `painterly` |
| Items / icons | `nb3` | 1:1 | 1K | `flat-vector`, `pixel-art` |
| UI elements | `nb3` | varies | 1K | `flat-vector` |
| Backgrounds / scenes | `pro` | 16:9 or 21:9 | 2K | `painterly`, `photographic` |
| Portraits | `pro` | 2:3 or 3:4 | 2K | `painterly`, `photographic` |
| Concept art | `pro` | 16:9 | 2K | `painterly`, `drawing-ink` |
| Diagrams / schematics | `nb3` | 16:9 | 1K | `design-technical` |
| Text-heavy images (logos, posters) | `pro` | varies | **2K minimum** | `design-technical` |
| Effects | `nb3` | 1:1 | 1K | `speculative-niche`, `flat-vector` |

Pass aliases verbatim to `--model`: `--model nb3` / `--model pro` / `--model flash` / `--model lite`.
The CLI resolves the alias to the full model name.
For one-off pinning, full names (`gemini-nano-banana-3` etc.)
also work. Run `node ${CLAUDE_SKILL_DIR}/generate.cjs --list-models` to see all models the key approves
and which alias each maps to.

Text-in-image rendered below 2K is frequently garbled; if the user
wants readable text in the image, default to 2K+ and
`--thinking high`.

## 4. Iteration verbs

Map user intent → CLI action:

| User says | CLI action |
|---|---|
| "try again" / "one more try" | Rerun the same command (new `--seed` or unset). |
| "go back to v1" / "use the first one" | `--history-parent <id-of-v1>` + same prompt; parent links but does not replay. |
| "make it bluer" / "adjust X" | `--history-continue <id>` + short delta prompt. |
| "apply this style to my photo" | Edit mode: `--image <photo> --style <slug>`. |
| "remove the background" / "change the sky" | Edit mode: `--image <src> --region "<description>"`. |
| "I need it with a transparent background" / "sprite with alpha" | Add `--transparent` and `--output …png`. |
| "show me 3 variants" | Run the CLI 3× with different `--seed`. |

### Transparent backgrounds

**Detect transparency intent and engage `--transparent` automatically.**
Users won't say "pass --transparent" — they'll signal it in natural
language. Trigger words / phrases to watch for:

- *transparent, alpha, alpha channel, no background, transparent background*
- *sprite, icon, sticker, cutout, for compositing, for overlay*
- *PNG with alpha, for use as a layer, isolate on transparent*

When any of these appear in the user's request, invoke nanogen with
`--transparent` and pick a `.png` output path. Don't make the user
type the flag.

Output filename must end in `.png`. There are two ways it's made
(`transparentMode` in the JSON says which):

- **`native`** (the default on Nano Banana 3): the model itself returns
  an RGBA PNG (`imageConfig.background: "TRANSPARENT"`). Edges, glows,
  smoke and fur get real soft alpha, with no key-color fringe, in one
  API call; it works with `--image` edits (an RGBA input keeps its
  alpha), `--region`, `--history-continue` and 8K. Don't describe a
  background in the prompt ("white background", "checkerboard"):
  Google says that causes fringes. The JSON's `native` block gives
  `transparentPercent` and `softEdgePercent`. If the model ever returns
  an opaque image, nanogen retries once with chroma-key (stderr says
  so, and `nativeFallback` gives the reason); with `--no-auto-retry`
  or `--history-continue` it fails with `E_NATIVE_ALPHA_MISSING`
  instead.
- **`chroma-key`** (every other model, or `--transparent-mode
  chroma-key`, or whenever `--chroma-key`/`--chroma-tolerance` is
  given): nanogen asks the model to paint a flat key-colored background
  and keys it out locally (decoded, keyed, alpha-bled, re-encoded as
  PNG). The alpha is hard-edged, glows pick up a key-colored fringe,
  and it can't be combined with `--region` or 8K. The rest of this
  section is about this mode.

```bash
node ${CLAUDE_SKILL_DIR}/generate.cjs --prompt "pixel-art sprite of a goblin warrior" \
        --style pixel-16bit --transparent --output goblin.png
```

#### Pick the chroma key based on the subject

The default `#ff00ff` (magenta) is the right answer most of the
time. **Before running, look at the user's subject** and override
when the subject would collide with magenta. Rule of thumb:

| Subject contains a lot of… | Pick `--chroma-key` |
|---|---|
| (anything else) | `#ff00ff` magenta (default) |
| pink, hot pink, fuchsia, deep red-violet | `#00ff00` green |
| pure red dominating the frame | `#00ff00` green |
| bright/saturated orange | `#00ffff` cyan |
| green plants, leaves, foliage | `#ff00ff` magenta (default OK) |
| sky blue, ocean | `#ff00ff` magenta (default OK) |

The selection rule: pick a key color far from every prominent
subject color (Euclidean RGB distance). Magenta works for
everything except pinks/saturated-reds. Green works for everything
except saturated greens and grass scenes. Cyan is the orange-
specific escape hatch.

#### Read the `chroma` block in the JSON to know if it worked

The success JSON includes a `chroma` block with quality signals:

- `qualityClass: "clean"` — ship it.
- `qualityClass: "edge-spill"` — fringe likely from JPEG smear /
  generation variance. **The CLI already auto-retried once** and
  kept the better attempt; if it's still flagged, run the command
  again (different seed) — most edge-spill clears on a second try.
- `qualityClass: "subject-overlap"` — subject's colors overlap the
  key family. Retry won't help. Either pick a different
  `--chroma-key` (using the table above) or, if the subject is
  light/fluffy/anti-aliased (kitten fur, dandelion fluff,
  steam), accept that JPEG chroma-key has a resolution-dependent
  fringe floor. Higher `--size 2K` halves the relative spill ring.
- `retried: true` — a second attempt was made; `retryKept` says
  which was used.

#### Tuning knobs (use sparingly)

- `--chroma-tolerance` (default 60) — empirically tuned against
  Gemini JPEG output (the magenta key smears to ≈40 distance from
  chroma subsampling). Setting this explicitly **disables
  auto-expand** — tuners stay in control. Bump to 80 if you see
  fringing; drop to 30–40 if saturated near-key subject colors
  are being cut.
- `--no-auto-retry` — skip the edge-spill retry. Saves one API
  call when you don't care about cleanest output.
- `E_CHROMA_NO_MATCH` → model painted no key. Retry; persistent →
  raise `--chroma-tolerance` or change `--chroma-key`.
- Not compatible with `--region` (`E_TRANSPARENT_REGION_CONFLICT`);
  native mode is.

History ids come from `.nanogen-history.jsonl` in the caller's cwd
(one JSONL row per successful or refused invocation).
`--history-continue` is exactly one turn deep; longer chains happen
by continuing from the newly-created row. The signatures continuation
needs are kept in `.nanogen-history/` beside it (only the newest 20;
`NANOGEN_HISTORY_SIGNATURES=<n>|all` changes that), so the history and
that folder move or get deleted together, and older images are edited
with `--image` instead. Both are local working files: suggest adding
`.nanogen-history.jsonl` and `.nanogen-history/` to `.gitignore`.

## 5. Refusal recovery

On exit 1 with `code=E_REFUSED` or `code=E_CONTENT_POLICY`:

- **Do NOT retry the same prompt.** The model already declined;
  identical text will decline again.
- **Rephrase away from the flagged concept.** Common triggers:
  named real people, violent subjects, copyrighted characters,
  real public figures, minors in sensitive contexts.
- **Tell the user what you changed and why.** Transparency matters
  — don't silently swap in a watered-down prompt.

Mixed `IMAGE+TEXT` output is sometimes returned as a pure-text
refusal even when the user expects pixels; same recovery applies.

## 6. Error code reference

One-line recovery hints. Longer root-cause paragraphs live in
`${CLAUDE_SKILL_DIR}/reference.md`. Grouped by category.

### Arg validation

| Code | Recovery |
|---|---|
| `E_MISSING_OUTPUT` | Add `--output <path>`. |
| `E_MISSING_PROMPT_OR_IMAGE` | Add `--prompt "..."` or `--image <path>`. |
| `E_EDIT_NEEDS_INSTRUCTION` | With `--image`, add `--prompt` or `--region`. |
| `E_BAD_OUTPUT_EXT` | Use `.png`, `.jpg`, `.jpeg`, or `.webp`. |
| `E_UNKNOWN_MODEL` | Pick `gemini-nano-banana-3`, `gemini-nano-banana-2.1`, `gemini-3-pro-image`, `gemini-3.1-flash-lite-image` or `gemini-3.1-flash-image` (aliases `nb3` / `flash` / `pro` / `lite`). |
| `E_BAD_ASPECT` | Use one of the 14 valid ratios (`1:1`, `16:9`, `4:3`, `3:4`, `2:3`, `3:2`, `4:5`, `5:4`, `9:16`, `21:9`, `1:4`, `4:1`, `1:8`, `8:1`). |
| `E_BAD_SIZE` | Use `512`, `1K`, `2K`, `4K` or `8K` (uppercase `K`). |
| `E_SIZE_MODEL_MISMATCH` | `512` is `gemini-3.1-flash-image` only and `8K` is `gemini-nano-banana-3` only; change `--size` or the model. |
| `E_BAD_THINKING` | Use `low`, `medium`, `high`, or `minimal`. |
| `E_THINKING_MODEL_MISMATCH` | The error lists the levels that model takes (3 and 2.1: minimal/medium/high; Lite and 3.1 Flash: minimal/high; Pro: low/medium/high). |
| `E_BAD_SEED` | `--seed` must be an integer. |
| `E_BAD_TEMP` | `--temperature` must be a finite number. |
| `E_BAD_SAFETY_CAT` | See the valid `HARM_CATEGORY_*` list in `${CLAUDE_SKILL_DIR}/reference.md`. |
| `E_BAD_SAFETY_THRESHOLD` | Use `OFF`, `BLOCK_NONE`, `BLOCK_ONLY_HIGH`, `BLOCK_MEDIUM_AND_ABOVE`, or `BLOCK_LOW_AND_ABOVE`. |
| `E_IMAGE_NOT_FOUND` | Check the `--image` path. |
| `E_BAD_IMAGE_EXT` | Input must be `.png`, `.jpg`, `.jpeg`, or `.webp`. |
| `E_IMAGE_EMPTY` | The image file is zero bytes — replace it. |
| `E_IMAGE_TOO_LARGE` | Max 15 MB per input image. |
| `E_IMAGE_MIME_MISMATCH` | File magic bytes disagree with extension — rename or re-export. |
| `E_TOO_MANY_IMAGES` | Max 14 `--image` references per invocation. |
| `E_UNKNOWN_FLAG` | Check the help output (`--help`) for valid flags. |
| `E_UNKNOWN_STYLE` | Slug not in `${CLAUDE_SKILL_DIR}/styles.json`; see `${CLAUDE_SKILL_DIR}/reference.md` for the 72 slugs. |
| `E_REGION_WITHOUT_IMAGE` | `--region` requires `--image`. |
| `E_TRANSPARENT_REQUIRES_PNG` | `--transparent` requires `--output` ending in `.png`. |
| `E_TRANSPARENT_FLAGS_WITHOUT_TRANSPARENT` | `--chroma-key`/`--chroma-tolerance`/`--transparent-mode` need `--transparent`. |
| `E_TRANSPARENT_REGION_CONFLICT` | Chroma-key mode can't take `--region`; use Nano Banana 3 (native) or drop `--region`. |
| `E_BAD_TRANSPARENT_MODE` | Use `native` or `chroma-key`; `native` needs Nano Banana 3 and no `--chroma-*` flags; chroma-key can't do 8K. |
| `E_NATIVE_ALPHA_MISSING` | Nano Banana 3 returned no transparency and no fallback ran. Re-run, or use `--transparent-mode chroma-key`. |
| `E_BAD_CHROMA_KEY` | Use hex format like `#ff00ff`. |
| `E_BAD_CHROMA_TOLERANCE` | Integer 0–442. |
| `E_CHROMA_NO_MATCH` | Model painted no key color. Raise `--chroma-tolerance` or change `--chroma-key`. |
| `E_CHROMA_BAD_PNG` / `E_CHROMA_BAD_JPEG` | Response bytes failed to decode — retry; persistent → file an issue. |
| `E_CHROMA_TOO_LARGE` | Image exceeds 25M-pixel chroma-key limit. Drop `--size`. |
| `E_CHROMA_UNSUPPORTED_MIME` | API returned a format chroma-key cannot transcode. Retry. |

### Env

| Code | Recovery |
|---|---|
| `E_NODE_TOO_OLD` | Upgrade Node to >= 20.12. |
| `E_MISSING_API_KEY` | `export GEMINI_API_KEY=...` or add it to the project `.env` (see the key steps above). |
| `E_BAD_STYLES_CATALOG` | `${CLAUDE_SKILL_DIR}/styles.json` failed schema validation — reinstall the skill. |
| `E_STYLE_AUTHOR_POLICY` | A preset contains a trademarked-artist token — reinstall a clean catalog. |

### Continuation

| Code | Recovery |
|---|---|
| `E_CONTINUE_UNKNOWN_ID` | Id not in `.nanogen-history.jsonl`; `tail -1` the file for a valid id. |
| `E_CONTINUE_MISSING_SIGNATURE` | The entry's signature file in `.nanogen-history/` is gone (pruned, or the folder wasn't kept with the history) or was replaced. Edit the image with `--image`, or regenerate and continue from the new id. |
| `E_CONTINUE_NO_SIGNATURE` | Prior entry has no `thoughtSignature` (legacy row or non-Gemini-3 model) — re-generate fresh and continue from that. |
| `E_CONTINUE_REFUSED_ENTRY` | The prior entry was refused; there is nothing to continue. Generate a successful turn first. |
| `E_CONTINUE_MISSING_OUTPUT` | Prior output file was deleted; re-run the prior turn, then continue from the fresh id. |
| `E_CONTINUE_UNKNOWN_MIME` | Prior output bytes are unrecognizable; re-generate the prior turn. |
| `E_CONTINUE_WITH_PARENT` | Don't combine `--history-continue` with `--history-parent`; continuation implies a parent already. |

### HTTP

| Code | Recovery |
|---|---|
| `E_CONTENT_POLICY` | Prompt blocked server-side — rephrase away from flagged concepts. |
| `E_BAD_REQUEST` | Malformed request; check the stderr detail. |
| `E_BAD_REQUEST_IMAGE` | Image too big or wrong size for the model; resize. |
| `E_AUTH` | Bad key (401) — regenerate at https://aistudio.google.com/app/apikey. |
| `E_ADMIN_DISABLED` | Google Workspace admin has disabled image gen — ask IT or use a personal Google account. |
| `E_REGION` | API not available in the caller's region. |
| `E_FORBIDDEN` | Generic 403; read the stderr detail. |
| `E_MODEL_NOT_FOUND` | 404 on the model id — check `--model` spelling. |
| `E_RATE_LIMIT` | 429 after retries — wait or upgrade tier. |
| `E_UPSTREAM_5XX` | Google had a 5xx after retries — try again later. |
| `E_UNEXPECTED_HTTP` | Unexpected status or parse failure; see stderr for detail. |
| `E_REFUSED` | Soft refusal from the model — rephrase; do not retry verbatim. |

## 7. Multi-turn editing (`--history-continue`)

Use `--history-continue <id>` to iteratively refine a prior
generation. The CLI round-trips the prior entry's
`thoughtSignature` automatically — **this signature must be
byte-for-byte identical** to what Gemini returned last time, or
the API rejects the follow-up with a 400. nanogen handles this
correctly; do not try to reconstruct the signature by hand.

`--history-continue` vs `--history-parent`:

- `--history-continue <id>` sends a full two-turn conversation
  (prior user prompt + prior model output + your new prompt). The
  model can directly refine its prior image.
- `--history-parent <id>` is a **metadata link only** — the prior
  row is not replayed; it just records that this generation is a
  child of the parent row for history bookkeeping.

Continuation is exactly one step deep. For longer chains, continue
from the newly-created row each turn.

If the prior row was generated with a different `--model`, nanogen
will warn on stderr and continue anyway. Gemini may 400 on format
mismatch — if it does, re-run with the original model.

## 8. Cost awareness

| Model | Size | $/image |
|---|---|---|
| `gemini-nano-banana-3` (default), `gemini-nano-banana-2.1` | 1K | $0.0336 |
| `gemini-nano-banana-3`, `gemini-nano-banana-2.1` | 2K | $0.0504 |
| `gemini-nano-banana-3`, `gemini-nano-banana-2.1` | 4K | $0.113 |
| `gemini-nano-banana-3` | 8K | $0.3402 |
| `gemini-3-pro-image` | 1K / 2K | $0.134 |
| `gemini-3-pro-image` | 4K | $0.24 |
| `gemini-3.1-flash-image` | 512 | $0.022 |
| `gemini-3.1-flash-image` | 1K | $0.034 |
| `gemini-3.1-flash-image` | 2K | $0.050 |
| `gemini-3.1-flash-image` | 4K | $0.076 |

Nano Banana 3 and 2.1 prices are Google's (pricing page, 2026-12-11);
thinking tokens are billed on top at the text rate ($7.50 per million,
a few hundred to ~1,100 tokens at `medium`, none at `minimal`, so well
under a cent). `gemini-3.1-flash-lite-image` is $0.0336 at 1K. A native
transparent sprite is one call; chroma-key often takes two (the
edge-spill retry).

Rule of thumb: 10 images at pro-4K is ≈ $2.40, and one 8K image is
about $0.34. Iterate at 1K; escalate size or model for finals or
text-heavy output.

## 9. SynthID

Every image produced by the Gemini image API carries an invisible
Google **SynthID** watermark embedded in the pixel data. This is
NOT the visible logo overlay that the consumer Gemini app adds —
API outputs have no visible overlay. The watermark identifies
images as Gemini-generated and cannot be disabled through the CLI.
It survives light editing but can be degraded by aggressive
re-encoding. Assume any image produced via this skill is
identifiable as AI-generated.

## 10. Troubleshooting pointers

When things go wrong, consult the matching section in
`${CLAUDE_SKILL_DIR}/reference.md`:

- **Text in the image is garbled.** `${CLAUDE_SKILL_DIR}/reference.md` → "Known
  gotchas" — upgrade to 2K+ with `--thinking high`.
- **Model switching mid-conversation 400s.** `${CLAUDE_SKILL_DIR}/reference.md` →
  "Pinned stderr-warning strings" (the model-mismatch warning) +
  "Known gotchas" (thoughtSignature is per-model).
- **The image has white bars / was centered in a non-square
  canvas.** `${CLAUDE_SKILL_DIR}/reference.md` → "Aspect ratio guidance".
- **Region edit did the wrong part of the image.**
  `${CLAUDE_SKILL_DIR}/reference.md` → Asset templates / region phrasing tips; Gemini
  has no bitmap mask, so prose must be spatially unambiguous.
- **Refusals that feel over-broad.** `${CLAUDE_SKILL_DIR}/reference.md` → "Error code
  reference" (E_REFUSED / E_CONTENT_POLICY root causes).
