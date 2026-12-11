# nanogen

Zero-dependency Node.js CLI for generating and editing images via
Google's Gemini Nano Banana models. Supports single-turn generation,
multi-image edits (up to 14 references), natural-language region
guidance, and multi-turn continuation with `thoughtSignature`
round-tripping (the Gemini 3 correctness fix).

The folder also includes `SKILL.md` for agent integration, `reference.md` for
usage details, and `styles.json` for the built-in style catalog.

Requires **Node.js >= 20.12** (`process.loadEnvFile` and
`AbortSignal.timeout` are both used).

## Usage

    node build/nanogen/generate.cjs \
        --prompt "a red apple on a marble table" \
        --output apple.png

Before running set your API key:

    export GEMINI_API_KEY=... # get one at https://aistudio.google.com/app/apikey

See [Examples](#examples) below for multi-image edit, region-only edit,
and multi-turn continuation patterns.

## CLI flags

| Flag | Type | Default | Notes |
|------|------|---------|-------|
| `--prompt <str>` | string | — | Required for generation. Optional for edit mode when `--image` and `--region` are supplied. |
| `--output <path>` | string | — | Required. Ext in `{.png,.jpg,.jpeg,.webp}`. Parent dirs auto-created. |
| `--model <id>` | string | `gemini-nano-banana-3` | One of `gemini-nano-banana-3`, `gemini-nano-banana-2.1`, `gemini-3-pro-image`, `gemini-3.1-flash-lite-image`, `gemini-3.1-flash-image` (aliases `nb3` / `flash` / `pro` / `lite`). |
| `--aspect <r>` | string | `1:1` | 14 valid ratios: `1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9, 21:9, 1:4, 4:1, 1:8, 8:1`. |
| `--size <l>` | string | `1K` | One of `512, 1K, 2K, 4K, 8K`. **Uppercase K required.** `512` is `gemini-3.1-flash-image` only; `8K` is `gemini-nano-banana-3` only. |
| `--thinking <lvl>` | string | *(omitted → API default)* | One of `low, medium, high, minimal`; each model takes a subset (3 and 2.1: minimal/medium/high; Lite and 3.1 Flash: minimal/high; Pro: low/medium/high). |
| `--seed <int>` | int | — | Integer seed. |
| `--temperature <f>` | float | — | Finite float. |
| `--style <slug>` | string (repeatable) | — | Preset from `styles.json` (72 presets × 10 categories). |
| `--negative <str>` | string (repeatable) | — | Joined with `; ` and appended as ` Avoid: …`. |
| `--safety <cat=thr>` | string (repeatable) | — | Case-insensitive. Duplicates → last wins + warning. |
| `--image <path>` | string (repeatable, max 14) | — | Ext in `{.png,.jpg,.jpeg,.webp}`, non-empty, <= 15 MB raw, magic bytes match declared extension. |
| `--history-id <str>` | string | auto | Override auto-derived id (see History below). |
| `--history-parent <str>` | string | — | Links this generation to a previous entry. Unknown id → warning (no failure). |
| `--history-continue <id>` | string | — | Continue a prior generation as a multi-turn edit. Round-trips the prior `thoughtSignature`. Mutually exclusive with `--history-parent`. See [Multi-turn continuation](#multi-turn-continuation). |
| `--no-history` | flag | false | Skip `.nanogen-history.jsonl` append. |
| `--dry-run` | flag | false | Print would-be request body as JSON and exit 0. Does NOT require a key. |
| `--help, -h` | flag | — | Print help (including the nanogen version) and exit 0. |
| `--version` | flag | — | Print just the nanogen version and exit 0. |

## Output contract

Every invocation writes **exactly one JSON line** to stdout:

- Success: `{"nanogenVersion":"2026.10.11","success":true,"output":"...","historyId":"...","bytes":N,"model":"...","aspectRatio":"...","imageSize":"...","refusalReason":null}`
- Refusal: `{"nanogenVersion":"2026.10.11","success":false,"code":"E_REFUSED","error":"<reason>","refusalDetails":{...}}`
- Validation / transport error: `{"nanogenVersion":"2026.10.11","success":false,"code":"E_...","error":"..."}`

Every JSON result and error carries `nanogenVersion` (the CLI release, e.g.
`2026.10.11`). `--help` (free-form text) and `--version` (just the version
string) are the exceptions; both exit 0.

When a history-write fails (EACCES/EROFS), the success JSON additionally
carries `historyWarning: "<detail>"` — the invocation still succeeds.

## History

Successful or refused invocations append one line to
`.nanogen-history.jsonl` in the **caller's cwd** unless `--no-history` is
set. The tolerant reader (`readHistory()`) silently skips malformed
lines so concurrent interleaves cannot corrupt the log.

**Signatures live beside the history.** Each image's `thoughtSignature`
(what `--history-continue` sends back to Gemini) is large: 1 to 6 MB
for a 1K image, about 21 MB at 8K. So it is saved in its own file,
`.nanogen-history/<id>.sig`, next to `.nanogen-history.jsonl`, and the
history row just names that file. The history stays a few hundred bytes
per image. Regenerating the same `--output` replaces its file, and only
the newest 20 signature files are kept (older ones are deleted when a
new one is saved), so continue recent images; an older one can still be
edited with `--image`. Set `NANOGEN_HISTORY_SIGNATURES` to a number to
keep more or fewer, or to `all` to keep every one. Move or delete the
history and the folder together. Rows written before v2026.12.11.2 keep
their signature inline and still continue.

Both are local working files; add them to `.gitignore`:

    .nanogen-history.jsonl
    .nanogen-history/

Schema (success):

    {
      "nanogenVersion": "2026.10.11",  // CLI release that wrote the row
      "id": "apple-deadbeef",
      "timestamp": "2026-04-17T14:00:00.000Z",
      "prompt": "<composed prompt — what was actually sent>",
      "output": "apple.png",
      "params": {
        "model": "gemini-3.1-flash-image",
        "aspectRatio": "1:1",
        "imageSize": "1K",
        "thinkingLevel": null,
        "seed": null,
        "temperature": null,
        "styles": []
      },
      "parentId": null,
      "bytes": 12345,
      "outputFormat": "png",          // from actual API MIME, not extension
      "outputExtension": "png",       // from --output path
      "refusalReason": null,
      "thoughtSignatureFile": ".nanogen-history/apple-deadbeef.sig", // or null
      "thoughtSignatureSha256": "<hex>" // checked when continuing; or null
      // "inputImages": [...]         // present only when --image given
    }

Refusal rows have `refusalReason: "finish:SAFETY" | "soft-refusal:no-image" | ...`,
`bytes: 0`, `outputFormat: null`, and NO output file is written.

**ID derivation:** `--history-id` wins verbatim. Otherwise
`slug(output-without-ext) + "-" + sha1(absolutePath(output)).slice(0,8)`.
The sha-8 suffix prevents collisions when two different paths slugify
to the same string.

**Ext-vs-MIME mismatch:** if the API returns a different format than
`--output`'s extension implies, the CLI writes the file with an extension that
matches the actual MIME type and emits a pinned warning to stderr:

    nanogen: API returned image/jpeg; wrote "sprite.jpg" (renamed from ".png" to match actual MIME; pass --output with a matching extension to silence this).

## Environment variables

### Required

| Var | Purpose |
|-----|---------|
| `GEMINI_API_KEY` | **Preferred.** The official Gemini key env var. |
| `GOOGLE_API_KEY` | Fallback. Using it emits a stderr warning. |

**Precedence note (deviates from the Google SDK):** nanogen prefers
`GEMINI_API_KEY` over `GOOGLE_API_KEY`. The Google SDK does the inverse.
Rationale: Gemini is the brand and the official docs tell users to set
`GEMINI_API_KEY`. If both are set, `GEMINI_API_KEY` wins.

Keys may also be written to a `.env` file. Nanogen walks upward from
`cwd` first, then from `__dirname`, and uses the first `.env` it finds
that declares either key. The reader is a hand-rolled parser — we do
NOT call `process.loadEnvFile`, which (a) throws on missing files and
(b) does not overwrite an already-set empty value (common CI failure
mode: `GEMINI_API_KEY=""` blocks `.env` from supplying a real value).

### Optional

| Var | Purpose |
|-----|---------|
| `NANOGEN_HISTORY_SIGNATURES` | How many signature files to keep in `.nanogen-history/` (newest first). Default 20; `all` keeps every one. |

### Testing / env overrides (not in `--help`)

| Var | Purpose |
|-----|---------|
| `NANOGEN_API_BASE` | Override the Gemini API base URL. Tests point at an in-process mock (`http://127.0.0.1:<port>`). |
| `NANOGEN_RETRY_BASE_MS` | Base exponential-backoff delay in ms. Default 1000. Tests set 5 so the full retry ladder completes in ~35 ms. |
| `NANOGEN_FETCH_TIMEOUT_MS` | Per-attempt fetch timeout in ms. Default 300000 (5 minutes; Google says 4K and 8K at high thinking can take several minutes). |
| `NANOGEN_MAX_RETRIES` | Retry count. Default 3 (→ 4 total attempts); `0` makes a single attempt. |
| `NANOGEN_DOTENV_PATH` | Pin `.env` resolution to a specific file; bypass the cwd/`__dirname` walker. Used by tests so hermetic tempdir-based tests don't reach the repo's real `.env` via the `__dirname` walk. Unset in production. Set to a nonexistent path to force the "no `.env` anywhere" path. |
| `NANOGEN_STYLES_PATH` | Alternate path to a `styles.json` catalog. Default: `build/nanogen/styles.json`. |

These are documented here, not in `--help`, so user-facing help text
stays focused.

## Examples

    # Single-turn generate.
    nanogen --prompt "a red apple on a marble table" --output apple.png

    # Multi-image composition (first image = primary subject; order matters).
    nanogen --image subject.png --image style-ref.png \
            --prompt "apply the palette from the second image to the first" \
            --output styled.png

    # Region-only edit — no --prompt needed when --region is given.
    nanogen --image cat.png --region "replace the background with a beach" \
            --output cat-beach.png

    # Multi-turn continuation — round-trips thoughtSignature across two
    # invocations. Each invocation is independent (re-reads history).
    nanogen --prompt "cat" --output cat.png
    # → { "success": true, "historyId": "cat-abc12345", ... }
    nanogen --history-continue cat-abc12345 \
            --prompt "add a hat" \
            --output cat-hat.png

## Limitations

- **No bitmap masks.** `--region` is natural language only; Gemini has
  no mask parameter. `--region "the upper-left quadrant"` usually
  works; `--region "pixels 400-600 on X axis"` does not.
- **No N > 2 turn chains in a single invocation.** `--history-continue`
  is exactly one step deep (one prior turn + one new turn). Longer
  chains happen by running `nanogen` repeatedly, each invocation
  `--history-continue`-ing the prior output.
- **SynthID watermarking is implicit and non-configurable.** All
  Nano Banana outputs carry Google's SynthID watermark. There is no
  flag to disable it, and no detector in this CLI.
- **Workspace-admin lock-out is possible.** Google Workspace
  administrators may disable image generation at the tenant level; API
  calls then 403 regardless of key validity.
- **Default-off safety settings.** nanogen does NOT send
  `safetySettings` unless the user passes `--safety`. This matches the
  API default, but it means policy is controlled by the server-side
  default thresholds, not the CLI.
- **No SDK — raw HTTP only.** Zero-dependency is a design goal; no
  `@google/genai`, no `@google/generative-ai`.
- **No Batch API, no Vertex AI, no async operations.** Every
  invocation is a single synchronous `generateContent` call.

## Tests

From the repo root:

    npm test

Runs all 10 test files (parse_args, styles, request_builder,
response_parser, http_retry, env, history, integration,
edit_multi_image, multi_turn). All tests run offline — the HTTP suites
use an in-process `node:http` mock server on `127.0.0.1`. Zero outbound
requests during `npm test`.

### Integration test coverage

`tests/test_integration.cjs` exercises the full CLI end-to-end against
an in-process mock server: successful generate, retry ladder, refusal
path, multi-turn round-trip, multi-image edit, continuation refused by
SAFETY, and dry-run without HTTP. The two-call round-trip is the
Gemini-3 correctness proof:
invocation 1 persists `thoughtSignature`; invocation 2 reads it back
and the mock server asserts it is present byte-for-byte at
`body.contents[1].parts[1].thoughtSignature`.

## Edit mode

Nanogen accepts up to **14** `--image` references per invocation. The
first `--image` is the primary subject; subsequent images are style or
composition references. Command-line order is preserved in the request
body (`parts[1..N]` of `contents[0].parts`).

    # Single-image edit with an explicit instruction
    nanogen --image orig.png --prompt "add a rainbow" --output rainbow.png

    # Multi-image composition (ordering matters — first is primary subject)
    nanogen --image subject.png --image style-ref.png \
            --prompt "apply the palette from the second image to the first" \
            --output styled.png

### `--region` (natural-language region guidance)

`--region <description>` is repeatable and describes where in the image
the edit should occur. It is **prose only** — Gemini has no bitmap mask
parameter. `--region "the upper-left quadrant"` usually works;
`--region "pixels 400-600 on X axis"` will not.

    # Region edit without an explicit prompt (boilerplate base)
    nanogen --image cat.png --region "replace the background with a beach" \
            --output cat-beach.png

When `--image` is given, `--prompt` becomes optional **if** `--region`
is supplied. In that case the composed base text is the pinned string
`"Edit the provided image(s)."`, followed by ` Region: <joined with "; ">.`.

### Prompt composition order

The composed prompt text is assembled deterministically:

1. **Base.** Either `--prompt` verbatim, or (in edit-mode-no-prompt-with-region)
   the pinned `"Edit the provided image(s)."` boilerplate.
2. **Style** — ` Style: <frags joined by space>.` when `--style` is set.
3. **Region** — ` Region: <regions joined by "; ">.` when `--region` is set.
4. **Avoid** — ` Avoid: <negatives joined by "; ">.` when `--negative` is set.

This order is pinned by golden tests; any refactor that reorders the
suffix composition breaks `tests/test_edit_multi_image.cjs` loudly.

### Edit-mode validation codes

| Code | Meaning |
|------|---------|
| `E_REGION_WITHOUT_IMAGE` | `--region` set but no `--image` given. |
| `E_EDIT_NEEDS_INSTRUCTION` | `--image` set but no `--prompt` and no `--region`. |

`E_MISSING_PROMPT_OR_IMAGE` still fires when BOTH `--prompt` AND
`--image` are absent. The code name covers generation and edit mode, so
no separate edit-specific rename is needed.

### Multi-turn continuation

`--history-continue <id>` re-sends a prior generation as the first turn
of a two-turn conversation, letting the model refine its own previous
output. The flag accepts a history id (exact match — no prefix search,
because an ambiguous continuation would round-trip the wrong
`thoughtSignature` and Gemini would 400 with a confusing message).

    # First, generate a cat.
    nanogen --prompt "cat" --output cat.png
    #  → { "success": true, "historyId": "cat-abc12345", ... }

    # Then refine it, automatically round-tripping the prior thoughtSignature.
    nanogen --history-continue cat-abc12345 \
            --prompt "add a hat" \
            --output cat-hat.png

Under the hood, nanogen assembles a three-turn `contents` array:

1. `role: "user"` — the prior entry's `prompt` text (only; prior user
   images are NOT replayed — the model's output already reflects them).
2. `role: "model"` — the prior output image (base64 inline) **plus** the
   prior `thoughtSignature` verbatim. This is the critical Gemini-3
   gotcha: the signature must be byte-for-byte identical to what the
   API returned, or the next call 400s.
3. `role: "user"` — the current invocation's composed prompt (including
   `--style`/`--region`/`--negative` suffixes) and any current-turn
   `--image` references in order.

Continuation is **exactly one step deep**. Longer chains happen by
running `/nanogen` repeatedly, each invocation `--history-continue`-ing
the prior entry.

### Multi-turn validation codes

| Code | Meaning |
|------|---------|
| `E_CONTINUE_WITH_PARENT` | Both `--history-continue` and `--history-parent` given. `--history-continue` already implies a parent relationship. |
| `E_CONTINUE_UNKNOWN_ID` | The id is not in `.nanogen-history.jsonl` (exact match only). |
| `E_CONTINUE_REFUSED_ENTRY` | The prior entry was refused (`refusalReason` non-null). No image + no signature → not continuable. |
| `E_CONTINUE_NO_SIGNATURE` | The prior entry has no signature (legacy row, or non-Gemini-3 model). |
| `E_CONTINUE_MISSING_SIGNATURE` | The prior entry's signature file in `.nanogen-history/` is missing (folder not moved with the history, or pruned: only the newest 20 are kept) or was replaced. Edit the image with `--image`, or regenerate and continue from the new id. |
| `E_CONTINUE_MISSING_OUTPUT` | The file path in the prior entry's `output` field no longer exists on disk. |
| `E_CONTINUE_UNKNOWN_MIME` | The prior entry's `outputFormat` is missing/unknown AND a magic-byte probe on the bytes cannot identify the format. |

### Model mismatch warning

If the prior entry's model differs from the current `--model`, nanogen
continues but emits a pinned stderr warning:

    nanogen: --history-continue source used model "<A>"; continuing with model "<B>". Gemini may 400 on thoughtSignature format mismatch.

The warning does NOT block the request; model switches mid-conversation
are technically allowed but almost always produce 400 on signature
format mismatch.

`SKILL.md` and `reference.md` cover agent integration; this README is
for direct CLI users. The multi-turn round-trip is covered end-to-end by
`tests/test_integration.cjs`.
