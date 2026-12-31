# CLI reference (`scripts/image_gen.py`)

This is the **only** way this skill generates or edits images. Never use built-in `ImageGen` or `image_gen` tools.

## What this CLI does
- `generate`: generate a new image from a prompt (`POST <base-url>/images/generations`)
- `edit`: edit one or more existing images (`POST <base-url>/images/edits`)
- `generate-batch`: run many generation jobs concurrently from a JSONL file (normal first-class option whenever many distinct prompts are needed)

Fixed environment and model facts:
- Default base URL: `http://127.0.0.1:60001/v1` (override with `--base-url` or `IMAGEGEN_BASE_URL` only if the user says the server address changed).
- Model: `gpt-image-2.5-flare` only (default; any other `--model` value is rejected). Never try another model.
- API key: a dummy key (`dummy`) is sent automatically. `OPENAI_API_KEY` is never needed. Never ask the user for a key.
- Real backend: the server on port 60001 routes to real image generation. Live calls produce real images and consume upstream quota/time. Use `--dry-run` to verify payloads without calling the server.

Python environment (uv + PEP 723):
- Both scripts declare dependencies in PEP 723 inline headers (`openai` and `pillow`; openai pulls its own HTTP transport dependencies).
- Run with `uv run --no-project --script ...`. uv creates/reuses an isolated cached environment per script and ignores any enclosing project's `pyproject.toml`/venv.
- Never run `pip`, `python -m pip`, or `uv pip install`, and never create a manual venv.

## Quick start (works from any directory)
Set stable paths to the bundled scripts:

```bash
export IMAGE_GEN="/home/lc615/.codebuddy/skills/imagegen/scripts/image_gen.py"
export CHROMA="/home/lc615/.codebuddy/skills/imagegen/scripts/remove_chroma_key.py"
```

The first `uv run` downloads and caches the dependencies into uv's cache (network to the package index needed once); later runs reuse the cache immediately (you can add `--offline` to `uv run` when offline).

Dry-run (no server call, no API key needed, no image generated):

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A minimal ceramic coffee mug" \
  --out output/imagegen/test.png \
  --dry-run
```

Notes:
- Dry-runs print the `base_url`, `endpoint`, exact JSON payload, and computed output path(s) without contacting the server or writing image files.
- Default one-off output path is `output/imagegen/output.png`; prefer passing explicit `--out` paths (inside the user's workspace for project assets).

Generate (live call to local server; uses dummy key automatically):

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A cozy alpine cabin at dawn" \
  --size 1024x1024 \
  --out output/imagegen/alpine-cabin.png
```

Edit:

```bash
uv run --no-project --script "$IMAGE_GEN" edit \
  --image input.png \
  --prompt "Replace only the background with a warm sunset" \
  --out output/imagegen/sunset-edit.png
```

## Guardrails
- Always run via `uv run --no-project --script "$IMAGE_GEN" ...` (no manual venv, no pip).
- Do **not** create one-off runners (for example `gen_images.py`) unless the user explicitly asks for a custom wrapper.
- **Never modify** `scripts/image_gen.py` or `scripts/remove_chroma_key.py`. If something is missing, ask the user before doing anything else.
- Only model `gpt-image-2.5-flare` is allowed. Never pass `--model` with another name and never put another `model` in JSONL batch jobs.
- Never fall back to built-in `ImageGen` / `image_gen` tools, even if a request fails. Report the error clearly instead.

## Defaults
- Base URL: `http://127.0.0.1:60001/v1` (`--base-url` or `IMAGEGEN_BASE_URL` overrides)
- API key: `dummy` (`IMAGEGEN_API_KEY` env var overrides; `OPENAI_API_KEY` is never used or required)
- Model: `gpt-image-2.5-flare` (only allowed value)
- Size: `auto`
- Quality: `medium`
- Output format: `png` (unless `--output-format` is passed)
- Default one-off output path: `output/imagegen/output.png`
- Background: unspecified unless `--background` is set

## gpt-image-2.5-flare size and model guidance

`gpt-image-2.5-flare` is the only supported model on this server — OpenAI's fast everyday GPT Image 2.5 tier (up to ~50% lower latency than GPT Image 2, strong subject preservation and targeted-edit accuracy, improved native transparency).

- `--quality` accepts `low`, `medium`, `high`, `xhigh`, `max`, and `auto` (CLI default `medium`; `auto` lets the model choose).
- Use `--quality low` for fast drafts, thumbnails, and quick iterations.
- Use `--quality medium`, `--quality high`, or `--quality auto` for most final assets, text-heavy graphics, and edits.
- `xhigh` and `max` are new 2.5 quality tiers for demanding detail/text rendering — reserve them for when quality really warrants the extra latency/tokens (and note a proxy may not forward them).
- Never pass `--input-fidelity`: it is a legacy parameter omitted for GPT Image 2 and later (inputs always use high fidelity, and passing it on 2.5 can cause HTTP 400). The script rejects it.
- Square images are typically fastest. Use `--size 1024x1024` for quick square drafts.
- If the user asks for 4K-style output, `3840x2160` (landscape) and `2160x3840` (portrait) pass size limits, but **resolutions above `2560x1440` are officially experimental** — warn the user or prefer 2K when reliability matters.

Popular sizes:
- `1024x1024`
- `1536x1024`
- `1024x1536`
- `2048x2048`
- `2048x1152`
- `3840x2160` (experimental, above 2560x1440)
- `2160x3840` (experimental, above 2560x1440)
- `auto`

Client-side size constraints (enforced by the script; match official GPT Image 2.5 rules):
- max edge <= 3840px (official maximum resolution is `3840x2160`)
- both edges multiples of `16px`
- long edge to short edge ratio <= 3:1 (aspect ratio between 1:3 and 3:1)
- total pixels between `655,360` and `8,294,400`
- the server may enforce its own additional limits

Fast draft:

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A product thumbnail of a matte ceramic mug on a stone surface" \
  --quality low \
  --size 1024x1024 \
  --out output/imagegen/mug-draft.png
```

Final 2K landscape:

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A polished landing-page hero image of a matte ceramic mug on a stone surface" \
  --quality high \
  --size 2048x1152 \
  --out output/imagegen/mug-hero.png
```

4K landscape:

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A detailed architectural visualization at golden hour" \
  --size 3840x2160 \
  --quality high \
  --out output/imagegen/architecture-4k.png
```

Transparent output (always stays on `gpt-image-2.5-flare`):

Option 1 — native transparency (officially supported by gpt-image-2.5-flare; preferred):

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A clean product cutout on a transparent background" \
  --background transparent \
  --output-format png \
  --out output/imagegen/product-cutout.png
```

Option 2 — local chroma-key removal (fallback only if the proxy/upstream rejects or ignores --background transparent, or returned alpha is poor):

```bash
# Step 1: generate on a flat key color (same model)
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A clean product cutout isolated on a perfectly flat uniform #00FF00 background, no gradient, no shadow on background, no green tint on product" \
  --constraints "background is solid hex #00FF00 everywhere; no green color spill on subject edges" \
  --output-format png \
  --out output/imagegen/product-cutout-raw.png

# Step 2: convert key color to alpha locally (no server call)
uv run --no-project --script "$CHROMA" \
  --input output/imagegen/product-cutout-raw.png \
  --out output/imagegen/product-cutout.png \
  --key-color "#00FF00" \
  --soft-matte --despill --edge-contract 1 --edge-feather 0.5
```

If the background hex drifted from `#00FF00`, pass `--auto-key corners` instead of `--key-color` to sample the border/corner median color. Never switch to another model for transparency.

## Quality, masks, markup, and parameter notices
These are explicit CLI flags (not prompt text lines).

- `--quality` works for `generate`, `edit`, and `generate-batch`: `low|medium|high|xhigh|max|auto` (default `medium`).
- `--input-fidelity` must **never** be used (the script rejects it). Inputs on `gpt-image-2.5-flare` always use high fidelity.
- `--mask` and `--markup` are **edit-only** and **mutually exclusive** (combining them fails locally).
- `--moderation` accepts only `auto` (server default) or `low` (less restrictive). There is no `strict` option.

Mask edit example (exact area cutout mask — alpha=0 pixels mark where to edit):
```bash
uv run --no-project --script "$IMAGE_GEN" edit \
  --image input.png \
  --mask mask.png \
  --prompt "Replace only the masked region with a sunlit stone courtyard; keep everything outside the mask unchanged" \
  --quality high \
  --out output/imagegen/background-edit.png
```

Markup edit example (drawn marks/arrows on a transparent overlay guiding where to edit — GPT Image 2.5 feature):
```bash
uv run --no-project --script "$IMAGE_GEN" edit \
  --image input.png \
  --markup annotated-arrows.png \
  --prompt "Follow the regions indicated by the overlay arrows: replace the areas marked with red arrows with lush green hedges; remove all drawn arrow marks from the final image and keep everything else unchanged" \
  --out output/imagegen/markup-edit.png
```

Mask notes (`--mask`):
- Must be a valid PNG, **under 4MB** (official API limit), with an alpha channel, and **same dimensions as the first input image**. Fully transparent areas (`alpha = 0`) indicate where `image` should be edited.
- If multiple `--image` files are given (up to 16), the mask applies **only to the first image**. Describe image roles and indices in the prompt.
- The script preflights mask existence, size (<4MB), dimensions, and alpha channel against the first image and prints warnings on mismatches before uploading.
- Masks guide the model but do not guarantee pixel-exact boundary adherence. Repeat invariants (`change only the masked area; keep everything else unchanged`) to reduce drift.

Markup notes (`--markup`, GPT Image 2.5 feature):
- A transparent PNG **overlaid on the first image** to guide the edit visually (drawn arrows, circles, color highlights showing where or what to change). Prompt clearly so drawn marks themselves are not rendered into the final image unless intended.
- Must match image 1's dimensions (after orientation) and contain transparent pixels. The script warns on dimension/alpha mismatches.
- **Cannot be combined with `--mask`**. Supported by GPT Image 2.5 upstream; whether a proxy forwards `markup` depends on the server (see proxy caveat below).

Other parameter notices:
- `n`: 1-10 images per prompt (script enforces; `n` variants of one prompt).
- Prompt length: max `32,000` characters (script enforces).
- `output_format`: `png` (script default), `jpeg`, `webp`. Do not request `svg`/`gif` — those belong to newer model features not applicable here.
- `output_compression` (0-100): only applies to `jpeg` or `webp` (server default is 100); script warns if used with `png`.
- `response_format`: not supported on GPT Image models — responses always contain base64 `b64_json`, which the script decodes to files.
- `--complexity` (`low|medium|high`, works on `generate`, `edit`, `generate-batch`): optional planning-effort control independent of rendering `quality`. **Omitted from requests by default** so the server uses its configured default; OpenAI's detailed complexity docs currently focus on 2.6, so leave it unset on 2.5 unless the user explicitly asks.
- Content moderation blocks (`error.code = "moderation_blocked"`): never auto-retry with an unchanged prompt. Revise the prompt/input content (the script's batch retry logic only retries rate limits/timeouts/connection resets, not moderation rejections).
- Generated images carry OpenAI provenance (C2PA metadata / invisible watermark). Prompt `no text watermark` only controls visible marks.

### Upstream proxy caveat (important for this server)
- Port 60001 is a router whose upstream image endpoints are `api.githubcopilot.com/v1/images/generations` and `/edits`. That means:
  - Every live call is a real paid/quota-consuming generation (billed against upstream token/credit quotas).
  - The proxy may accept a narrower parameter set than native OpenAI's Image API — for example it might reject `xhigh`/`max` quality, `markup`, `complexity`, or `background=transparent` with HTTP 400 or ignore them.
- If a 400 error points to an optional parameter you chose, **retry once with that optional parameter omitted or simplified** (`high` instead of `xhigh`/`max`, drop `--complexity`, use `--mask` or prompt-only guidance instead of `--markup`, or use the chroma-key fallback for transparency).
- If an error is about credentials/network/server availability, report it clearly — **never switch models and never fall back to built-in image tools**.

## Output handling
- Use `tmp/imagegen/` for temporary JSONL inputs or scratch files.
- Use `output/imagegen/` for final outputs.
- Reruns fail if a target file already exists unless you pass `--force`.
- `--out-dir` changes one-off naming to `image_1.<ext>`, `image_2.<ext>`, and so on.
- Downscaled copies use the default suffix `-web` unless you override it.

## Common recipes

Generate with augmentation fields:

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A minimal hero image of a ceramic coffee mug" \
  --use-case "product-mockup" \
  --style "clean product photography" \
  --composition "wide product shot with usable negative space for page copy" \
  --constraints "no logos, no text" \
  --out output/imagegen/mug-hero.png
```

Generate + also write a downscaled copy for fast web loading:

```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "A cozy alpine cabin at dawn" \
  --size 1024x1024 \
  --downscale-max-dim 1024 \
  --out output/imagegen/alpine-cabin.png
```

Generate multiple prompts concurrently (async batch):

```bash
mkdir -p tmp/imagegen output/imagegen/batch
cat > tmp/imagegen/prompts.jsonl << 'EOF'
{"prompt":"Cavernous hangar interior with a compact shuttle parked near the center","use_case":"stylized-concept","composition":"wide-angle, low-angle","lighting":"volumetric light rays through drifting fog","constraints":"no logos or trademarks; no watermark","size":"1536x1024"}
{"prompt":"Gray wolf in profile in a snowy forest","use_case":"photorealistic-natural","composition":"eye-level","constraints":"no logos or trademarks; no watermark","size":"1024x1024"}
EOF

uv run --no-project --script "$IMAGE_GEN" generate-batch \
  --input tmp/imagegen/prompts.jsonl \
  --out-dir output/imagegen/batch \
  --concurrency 5

rm -f tmp/imagegen/prompts.jsonl
```

Notes:
- `generate-batch` requires `--out-dir`.
- Use `--concurrency` to control parallelism (default `5`).
- Per-job overrides are supported in JSONL (for example `size`, `quality`, `background`, `output_format`, `output_compression`, `moderation`, `n`, `out`, and prompt-augmentation fields). Do not override `model` (or set it only to `gpt-image-2.5-flare` — any other value fails validation).
- `--n` generates multiple variants for a single prompt; `generate-batch` is for many different prompts.
- In batch mode, per-job `out` is treated as a filename under `--out-dir`.
- For many requested deliverable assets, provide one prompt/job per distinct asset and use semantic filenames when possible.

## CLI notes
- `--size` accepts `auto` or constrained `WIDTHxHEIGHT` (see size rules above).
- `--background transparent` requires `--output-format png` or `webp` (enforced client-side).
- `--prompt-file` (alternative to `--prompt` for multi-line specs), `--output-compression` (0-100, jpeg/webp only), `--moderation` (`auto` or `low`), `--complexity` (`low|medium|high`, optional), `--max-attempts` (batch retry cap, default 3), `--fail-fast` (batch), `--force`, and `--no-augment` are supported.
- `--base-url` overrides the server base URL; include the `/v1` path prefix (e.g. `http://127.0.0.1:60001/v1`).
- By default `--augment` is on and wraps `--prompt` as `Primary request: ...` plus any augmentation flags. Pass `--no-augment` when your `--prompt` or `--prompt-file` already contains a complete labeled spec.

## See also
- API parameter quick reference: `references/image-api.md`
- Prompt examples: `references/sample-prompts.md`
- Local server and network notes: `references/codex-network.md`
- Transparent image workflow: `SKILL.md`
