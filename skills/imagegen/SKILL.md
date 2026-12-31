---
name: "imagegen"
description: "Generate or edit raster images via the local OpenAI-compatible image server at http://127.0.0.1:60001/v1 (model gpt-image-2.5-flare only) using scripts/image_gen.py with uv. Use when the user wants AI-created bitmap visuals such as photos, illustrations, textures, sprites, mockups, or transparent-background cutouts, or wants to transform an existing image or derive visual variants from references. Always use this skill's CLI instead of built-in ImageGen or image_gen tools. Do not use when the task is better handled by editing existing SVG/vector/code-native assets, extending an established icon or logo system, or building the visual directly in HTML/CSS/canvas."
---

# Image Generation Skill

Generates or edits images for the current project (for example website assets, game assets, UI mockups, product mockups, wireframes, logo design, photorealistic images, or infographics) through a local OpenAI-compatible image server.

## Top-level mode and non-negotiable rules

This skill has exactly **one** execution mode: the bundled CLI `scripts/image_gen.py`.

The CLI exposes three subcommands:
- `generate`
- `edit`
- `generate-batch`

Hard rules:
- **Never use built-in image tools.** Do not call built-in `ImageGen` or `image_gen` for generation, editing, or transparent images, and do not suggest them as a fallback. Using `ViewImage` to inspect an image file is fine — it only reads files.
- **Model is always `gpt-image-2.5-flare`.** That is the only model supported by this server. Omit `--model` (it defaults to `gpt-image-2.5-flare`); never pass another model name, and never put another `model` in `generate-batch` JSONL jobs (the CLI also rejects any other model). Never suggest switching to any other model.
- **Server base URL:** default `http://127.0.0.1:60001/v1`. Requests go to `<base-url>/images/generations` and `<base-url>/images/edits`, so the `/v1` suffix matters. Only override with `--base-url` or `IMAGEGEN_BASE_URL` if the user says the server address changed.
- **Dummy API key only.** The server only needs a non-empty dummy API key; the script sends `dummy` automatically (or `IMAGEGEN_API_KEY` if that env var is set). `OPENAI_API_KEY` is **not** required. Never ask the user for an API key, never tell them to create an OpenAI API key, and never fail because `OPENAI_API_KEY` is unset.
- **Real backend — be deliberate.** The server on port 60001 is a real image backend, not a toy mock. Non-dry-run calls generate real images and consume real upstream resources and time. Only run live calls for an actual user image request; never fire "just testing" generations unprompted. Use `--dry-run` to verify flags and inspect the exact JSON payload without calling the server.
- **Use the bundled scripts as-is.** Do not create one-off SDK runners or edit `scripts/image_gen.py` / `scripts/remove_chroma_key.py`. If something is missing, ask the user first.

Python environment — `uv` + PEP 723 inline metadata (hygienic, zero setup):
- Both scripts declare their own dependencies in PEP 723 inline metadata at the top of the file (`openai` and `pillow` for `image_gen.py`; `pillow` for `remove_chroma_key.py`).
- Always invoke them with `uv run --no-project --script <absolute-script-path> ...`:
  - `--no-project` stops uv from discovering or syncing whatever `pyproject.toml` exists in the current repo.
  - uv automatically creates (once) and reuses an isolated cached environment per script. It never touches the user's project venv, global Python, or lockfiles, and works from any working directory.
  - Never run `pip`, `pip3`, `python -m pip`, or `uv pip install`, and never create a manual `venv` for this skill.
  - Once dependencies are cached, adding `--offline` to `uv run` avoids any PyPI network check if offline.

Save-path and overwrite policy (CLI):
- Prefer passing an explicit `--out` (or `--out-dir` for batches / multi-image output) so files land where the user wants them. For project assets, write directly into the appropriate folder in the current workspace.
- Default one-off output is `output/imagegen/output.png` relative to cwd; `generate-batch` requires `--out-dir` and writes `001-<slug>.png`, etc. (or `image_1.png` with `--out-dir` on one-off commands).
- Do not overwrite an existing asset unless the user explicitly asked for replacement (the script refuses to overwrite unless `--force` is passed). Otherwise create a sibling versioned filename such as `hero-v2.png` or `item-icon-edited.png`.
- Use `tmp/imagegen/` for temporary JSONL batch inputs and clean up only those temporary files when done.

Supporting docs (read on demand):
- Prompt guidance and recipes: `references/prompting.md` and `references/sample-prompts.md`
- CLI flags and examples: `references/cli.md`
- API/parameter reference: `references/image-api.md`
- Local server and network notes: `references/codex-network.md`

## When to use
- Generate a new image (concept art, product shot, cover, website hero)
- Generate a new image using one or more reference images for style, composition, or mood
- Edit an existing image (inpainting, lighting or weather transformations, background replacement, object removal, compositing, transparent background)
- Produce many assets or variants for one task

## When not to use
- Extending or matching an existing SVG/vector icon set, logo system, or illustration library inside the repo
- Creating simple shapes, diagrams, wireframes, or icons that are better produced directly in SVG, HTML/CSS, or canvas
- Making a small project-local asset edit when the source file already exists in an editable native format
- Any task where the user clearly wants deterministic code-native output instead of a generated bitmap

## Decision tree

Think about two separate questions:

1. **Intent:** is this a new image or an edit of an existing image?
2. **Execution strategy:** is this one asset, variants of one prompt, or many distinct assets?

Intent:
- If the user wants to modify an existing image while preserving parts of it, treat the request as **edit** (`edit` subcommand with `--image`).
- If the user provides images only as references for style, composition, mood, or subject guidance, treat the request as **generate** (you can also pass reference images to `edit` with clear role labels when compositing from references).
- If the user provides no images, treat the request as **generate**.

CLI edit semantics:
- `edit` accepts local filesystem paths directly: repeat `--image <path>` for one or more images (up to 16; order matters).
- Optional region guidance on `edit` (pick at most one — never combine them): either `--mask <mask.png>` (PNG <4MB, same dimensions as image 1, fully transparent alpha=0 pixels mark where to edit) or `--markup <markup.png>` (a GPT Image 2.5 feature: transparent PNG overlaid on image 1 with drawn marks/arrows/highlights that guide the edit visually; must match image 1 dimensions and contain transparent pixels). Prefer `--mask` for precise cutout regions and `--markup` when drawn visual pointers help describe complex areas.
- Use `ViewImage` to look at local input images before editing so you can describe the subject, layout, and invariants accurately. `ViewImage` is only for seeing the image — the edit itself still runs through `scripts/image_gen.py edit`.
- For edits, preserve invariants aggressively and save non-destructively by default.

Execution strategy:
- One asset: one `generate` (or `edit`) call.
- Several variants of the **same** prompt: `--n N` (1-10).
- Many **distinct** assets/prompts: separate `generate` calls or one `generate-batch --input jobs.jsonl --out-dir ...` run. `generate-batch` is a normal first-class option here (no special opt-in needed) and handles concurrency and rate-limit retries for you.
- For many distinct assets, do not use `n` as a substitute for separate prompts. `n` is for variants of one prompt.

Assume the user wants a new image unless they clearly ask to change an existing one.

## Workflow
1. Confirm mode is the local CLI (always) and model is `gpt-image-2.5-flare` (always). Never call built-in `ImageGen` / `image_gen`.
2. Decide the intent: `generate` or `edit`.
3. Decide whether the output is preview-only or meant to be consumed by the current project, and choose explicit `--out` / `--out-dir` paths.
4. Decide the execution strategy: single call, `--n` variants, or `generate-batch`.
5. Collect inputs up front: prompt(s), exact text (verbatim), constraints/avoid list, and input image paths (and optional mask path for edits).
6. For every input image, label its role explicitly in the prompt (by index when multiple, e.g. `Image 1: edit target; Image 2: style reference`):
   - reference image
   - edit target
   - supporting insert/style/compositing input
   Use `ViewImage` on local inputs if you need to see them to write an accurate edit prompt.
7. If the user asked for a photo, illustration, sprite, product image, banner, or other explicitly raster-style asset, use this skill's CLI rather than substituting SVG/HTML/CSS placeholders. If the request is for an icon, logo, or UI graphic that should match existing repo-native SVG/vector/code assets, prefer editing those directly instead.
8. Augment the prompt based on specificity:
   - If the user's prompt is already specific and detailed, normalize it into a clear spec without adding creative requirements.
   - If the user's prompt is generic, add tasteful augmentation only when it materially improves output quality.
9. Build and run the command with uv (see command forms below). If unsure about flags or payload shape, run once with `--dry-run` first (zero server calls), inspect the JSON, then run for real.
10. For transparent-output requests, follow the transparent workflow below (never switch models).
11. Inspect every final output with `ViewImage`: check subject, style, composition, verbatim text accuracy, transparency (if requested), and invariants/avoid items.
12. If something is off, iterate with a single targeted change (write to a new versioned filename unless overwrite was requested), then re-check.
13. For project-bound work, ensure final chosen assets are saved inside the workspace and update any consuming code or references. Keep intermediates out of the way.
14. For batches or multi-asset requests, persist every requested deliverable final in the workspace unless the user explicitly asked to keep outputs preview-only. Discarded variants do not need to be kept unless requested.
15. Always report the final saved path(s), the final prompt (or prompt set), and that the local CLI at `http://127.0.0.1:60001/v1` with model `gpt-image-2.5-flare` was used.

### Command forms

Set the script path (or substitute the absolute path directly):

```bash
IMAGE_GEN=/home/lc615/.codebuddy/skills/imagegen/scripts/image_gen.py
```

Generate (default `--augment` wraps flags into labeled lines):
```bash
uv run --no-project --script "$IMAGE_GEN" generate \
  --prompt "a minimal hero image of a ceramic coffee mug" \
  --use-case product-mockup \
  --style "clean product photography" \
  --composition "wide shot with negative space for copy" \
  --lighting "soft studio lighting" \
  --constraints "no logos, no text, no watermark" \
  --size 1024x1024 --quality medium \
  --out output/imagegen/mug-hero.png
```

Full shared prompt schema control: pass the whole labeled spec via `--prompt-file` (or `--prompt`) and add `--no-augment` so the script does not wrap your spec in `Primary request: ...`.

Edit:
```bash
uv run --no-project --script "$IMAGE_GEN" edit \
  --image input.png \
  --prompt "Replace only the background with a warm sunset gradient; keep the product and its edges unchanged" \
  --quality high \
  --out output/imagegen/product-sunset.png
```

## Transparent image requests

Always stay on model `gpt-image-2.5-flare` and the CLI. Never use a built-in tool and never switch to another model.

1. **Native transparency (officially supported on `gpt-image-2.5-flare`, and improved over 2.0):** pass `--background transparent --output-format png` (or `webp`) on `generate` / `edit`. Inspect the result with `ViewImage` to confirm the background actually has alpha transparency (not a painted checkerboard or solid fill).
2. **Local chroma-key fallback (only if the router/upstream rejects `--background transparent`, drops it, or returned alpha is poor):**
   - Generate on the **same** model with a prompt constraint like: `isolated on a perfectly flat solid #00FF00 background; background is one uniform hex color #00FF00 everywhere with no gradient, vignette, texture, or cast shadow` (pick a key color absent from the subject — e.g. use `#FF00FF` for green subjects).
   - Convert the key color to alpha locally:
     ```bash
     CHROMA=/home/lc615/.codebuddy/skills/imagegen/scripts/remove_chroma_key.py
     uv run --no-project --script "$CHROMA" \
       --input output/imagegen/cutout-raw.png \
       --out output/imagegen/cutout.png \
       --key-color "#00FF00" \
       --soft-matte --despill --edge-contract 1 --edge-feather 0.5
     ```
   - If the model's background color drifted from the requested hex, use `--auto-key corners` instead of `--key-color` to sample the key color from the corners.
   - Output must end in `.png` or `.webp` to preserve alpha. Inspect with `ViewImage`.

## Prompt augmentation

Reformat user prompts into a structured, production-oriented spec. Make the user's goal clearer and more actionable, but do not blindly add detail.

Treat this as prompt-shaping guidance, not a closed schema. Use only the lines that help, and add a short extra labeled line when it materially improves clarity.

### Specificity policy

Use the user's prompt specificity to decide how much augmentation is appropriate:

- If the prompt is already specific and detailed, preserve that specificity and only normalize/structure it.
- If the prompt is generic, you may add tasteful augmentation when it will materially improve the result.

Allowed augmentations:
- composition or framing hints
- polish level or intended-use hints
- practical layout guidance
- reasonable scene concreteness that supports the stated request

Not allowed augmentations:
- extra characters or objects that are not implied by the request
- brand names, slogans, palettes, or narrative beats that are not implied
- arbitrary side-specific placement unless the surrounding layout supports it

## Use-case taxonomy (exact slugs)

Classify each request into one of these buckets and keep the slug consistent across prompts and references.

Generate:
- photorealistic-natural — candid/editorial lifestyle scenes with real texture and natural lighting.
- product-mockup — product/packaging shots, catalog imagery, merch concepts.
- ui-mockup — app/web interface mockups and wireframes; specify the desired fidelity.
- infographic-diagram — diagrams/infographics with structured layout and text.
- scientific-educational — classroom explainers, scientific diagrams, and learning visuals with required labels and accuracy constraints.
- ads-marketing — campaign concepts and ad creatives with audience, brand position, scene, and exact tagline/copy.
- productivity-visual — slide, chart, workflow, and data-heavy business visuals.
- logo-brand — logo/mark exploration, vector-friendly.
- illustration-story — comics, children’s book art, narrative scenes.
- stylized-concept — style-driven concept art, 3D/stylized renders.
- historical-scene — period-accurate/world-knowledge scenes.

Edit:
- text-localization — translate/replace in-image text, preserve layout.
- identity-preserve — try-on, person-in-scene; lock face/body/pose.
- precise-object-edit — remove/replace a specific element (including interior swaps).
- lighting-weather — time-of-day/season/atmosphere changes only.
- background-extraction — transparent background / clean cutout. Follow the Transparent image requests workflow on `gpt-image-2.5-flare` (never built-in tools).
- style-transfer — apply reference style while changing subject/scene.
- compositing — multi-image insert/merge with matched lighting/perspective.
- sketch-to-render — drawing/line art to photoreal render.

## Shared prompt schema

Use the following labeled spec as prompt scaffolding for CLI runs:

```text
Use case: <taxonomy slug>
Asset type: <where the asset will be used>
Primary request: <user's main prompt>
Input images: <Image 1: role; Image 2: role> (optional)
Scene/backdrop: <environment>
Subject: <main subject>
Style/medium: <photo/illustration/3D/etc>
Composition/framing: <wide/close/top-down; placement>
Lighting/mood: <lighting + mood>
Color palette: <palette notes>
Materials/textures: <surface details>
Text (verbatim): "<exact text>"
Constraints: <must keep/must avoid>
Avoid: <negative constraints>
```

Notes:
- `Asset type` and `Input images` are prompt scaffolding, not dedicated CLI flags. Include them inside your `--prompt` / `--prompt-file` text (with `--no-augment` when passing a complete preformatted spec).
- `Scene/backdrop` refers to the visual setting. It is not the same as the CLI `--background` parameter, which controls output transparency behavior (`transparent`/`opaque`/`auto`).
- Execution controls such as `quality` (`--quality`), `--mask` / `--markup`, `--background`, `--output-format`, and `--out` are real CLI flags, not prompt text lines. Do not put `Quality:` or `Output path:` lines into the prompt as a substitute for flags. (`--input-fidelity` must never be passed.)

Augmentation rules:
- Keep it short.
- Add only the details needed to improve the prompt materially.
- For edits, explicitly list invariants (`change only X; keep Y unchanged`).
- If any critical detail is missing and blocks success, ask a question; otherwise proceed.

## Examples

### Generation example (hero image)
```text
Use case: product-mockup
Asset type: landing page hero
Primary request: a minimal hero image of a ceramic coffee mug
Style/medium: clean product photography
Composition/framing: wide composition with usable negative space for page copy if needed
Lighting/mood: soft studio lighting
Constraints: no logos, no text, no watermark
```

### Edit example (invariants)
```text
Use case: precise-object-edit
Asset type: product photo background replacement
Primary request: replace only the background with a warm sunset gradient
Constraints: change only the background; keep the product and its edges unchanged; no text; no watermark
```

## Prompting best practices
- Structure prompt as scene/backdrop -> subject -> details -> constraints.
- Include intended use (ad, UI mock, infographic) to set the mode and polish level.
- Use camera/composition language for photorealism.
- Only use SVG/vector stand-ins when the user explicitly asked for vector output or a non-image placeholder.
- Quote exact text and specify typography + placement.
- For tricky words, spell them letter-by-letter and require verbatim rendering.
- For multi-image inputs, reference images by index and describe how they should be used.
- For edits, repeat invariants every iteration to reduce drift.
- Iterate with single-change follow-ups.
- If the prompt is generic, add only the extra detail that will materially help.
- If the prompt is already detailed, normalize it instead of expanding it.
- See `references/cli.md` and `references/image-api.md` for model, `quality`, masks/markup, output format, and output-path flags.
- For transparent images, follow the Transparent image requests section above (native `--background transparent` first, then local chroma-key removal on the same model).

More prompt principles: `references/prompting.md`.
Copy/paste prompt recipes: `references/sample-prompts.md`.

## Guidance by asset type
Asset-type templates (website assets, game assets, wireframes, logo) are consolidated in `references/sample-prompts.md`.

## Model and parameter guidance (`gpt-image-2.5-flare`)

The only model on this server is `gpt-image-2.5-flare`; the CLI defaults to it and rejects any other model. It is OpenAI's fast everyday tier of GPT Image 2.5 (alongside the slower precision-edit tier, which is not available here).

What Flare is especially good at (per OpenAI's release notes and model docs):
- Up to ~50% lower generation latency than GPT Image 2 (third-party evals reported 2-4x faster) with higher quality — great for everyday assets, rapid iteration, and high-volume batches.
- Strong targeted edits: better at knowing what **not** to change, preserving subject identity, composition, and surrounding details. Still state invariants explicitly (`change only X; keep Y unchanged`).
- Better input/reference fidelity, natural lighting/texture, complex layouts, text rendering, and native transparent backgrounds.
- For multi-step edits, feed the **latest** output file back in as `--image` with one concise change per step (consistency is improved across turns when each edit builds on the previous output rather than restarting from the original).
- Outputs embed C2PA metadata / invisible watermarking per OpenAI's provenance policy. Prompting `no watermark` only suppresses visible watermark text — do not claim outputs are free of provenance metadata.

Exact parameter rules for `gpt-image-2.5-flare`:
- **Quality (`--quality`):** six values — `low`, `medium`, `high`, `xhigh`, `max`, `auto`. CLI default is `medium` (OpenAI's API default when omitted is `auto`). `xhigh` and `max` are new in 2.5 for heavy refinement; reserve them for cases that need them (slower, more tokens). Use `low` for drafts/thumbnails, `medium`/`high` (or `auto`) for most finals, `xhigh`/`max` sparingly for demanding text/complex renders.
- **Size (`--size`):** `auto` (default) or arbitrary `WIDTHxHEIGHT` — standard `1024x1024`, `1536x1024`, `1024x1536` plus custom sizes. Constraints enforced by the script: edges divisible by 16, aspect ratio between 1:3 and 3:1, total pixels between 655,360 and 8,294,400, max edge <= 3840. Official max is `3840x2160`, and **resolutions above `2560x1440` are officially experimental**. Server may enforce additional limits.
- **Never pass `--input-fidelity`.** OpenAI documents `input_fidelity` as a legacy parameter: "Omit this parameter for GPT Image 2 and later" (input images are always processed at high fidelity). Passing it to 2.5 models can cause HTTP 400 — the script rejects it locally to save a failed call.
- **Transparency (`--background`):** `gpt-image-2.5-flare` officially supports `transparent` and `opaque` (and `auto`). Always pair `--background transparent` with `--output-format png` or `webp`.
- **Masks and markup (`edit` only):** `--mask` (PNG <4MB, same dimensions as image 1, alpha=0 marks edit area) and `--markup` (transparent PNG annotation overlay, 2.5 feature) are **mutually exclusive** — the script rejects combining them. Up to 16 `--image` files (script enforces).
- **Moderation (`--moderation`):** only `auto` (server default) or `low` (less restrictive). There is no `strict` value (script rejects other values). Never retry a `moderation_blocked` error with an unchanged prompt — revise the prompt/input instead.
- **Prompt length:** maximum `32,000` characters (script enforces).
- **Formats and compression:** `gpt-image-2.5-flare` uses `png` (script default), `jpeg`, or `webp` (SVG/GIF belong to newer 2.6 generation features — do not use them). `--output-compression` (0-100) only applies to `jpeg`/`webp` (script warns if combined with `png`). GPT Image models always return base64 (`b64_json`); `response_format` is not supported and the script does not send it.
- **Planning complexity (`--complexity`):** optional `low`/`medium`/`high` flag, omitted from requests by default (lets server/model use its configured default). Listed in the Image API reference; OpenAI's detailed complexity guidance currently targets 2.6, so leave it unset on 2.5 unless the user asks for it.

Proxy / parameter-forwarding caveat:
- Port 60001 forwards to GitHub Copilot's image endpoints, which then run the real model. A proxy may forward only core OpenAI parameters and could reject or ignore extras such as `quality=xhigh`/`max`, `--markup`, `--complexity`, or even `--background transparent`.
- If the server returns HTTP 400 naming an optional parameter value you chose (for example rejecting `xhigh` or `markup`), retry once with that optional parameter omitted or simplified (`high` quality instead of `xhigh`/`max`, `--mask` or prompt-only region guidance instead of `--markup`). Never change the model and never fall back to built-in image tools.

Popular sizes:
- `1024x1024` square
- `1536x1024` landscape
- `1024x1536` portrait
- `2048x2048` 2K square
- `2048x1152` 2K landscape
- `3840x2160` 4K landscape (experimental range, above 2560x1440)
- `2160x3840` 4K portrait (experimental range, above 2560x1440)
- `auto`

## CLI execution details

### Temp and output conventions
- Use `tmp/imagegen/` for intermediate files (for example JSONL batches); delete only those temporary files when done.
- Use explicit `--out` or `--out-dir` with stable, descriptive filenames. `output/imagegen/` is the default fallback location for ad-hoc outputs; put project assets directly where the project expects them.

### Dependencies (automatic via PEP 723 + uv)
No manual dependency installation is needed or allowed. Both scripts declare their dependencies in PEP 723 inline script headers, and uv resolves them into an isolated, cached per-script environment:

```bash
# Generation / editing / batch
uv run --no-project --script /home/lc615/.codebuddy/skills/imagegen/scripts/image_gen.py --help

# Local chroma-key removal
uv run --no-project --script /home/lc615/.codebuddy/skills/imagegen/scripts/remove_chroma_key.py --help
```

- The first run downloads `openai` and `pillow` (plus openai's own HTTP transport dependencies) into uv's cache; subsequent runs reuse the cached environment immediately.
- Never run `pip`, `python -m pip`, or `uv pip install`. Never create or modify a project `venv` or `pyproject.toml` for this skill.

### Environment and networking
- API key: not needed from the user. Script passes a dummy key (`dummy`) automatically; `IMAGEGEN_API_KEY` env var can override it if ever required.
- Base URL: defaults to `http://127.0.0.1:60001/v1`. Override with `--base-url` or `IMAGEGEN_BASE_URL` only if the server endpoint changes.
- Proxy handling: for loopback URLs (`127.0.0.1`, `localhost`, `::1`), the script creates OpenAI `DefaultHttpxClient` / `DefaultAsyncHttpxClient` instances with `trust_env=False`, so ambient `HTTP_PROXY`/`HTTPS_PROXY` variables never hijack local requests. Never print or inspect proxy variable values.
- Server availability: if a live call fails with a connection error, tell the user the image server at `127.0.0.1:60001` appears unreachable and ask them to confirm it is running (do not silently fall back to built-in tools).

### Script-mode notes
- CLI commands + examples: `references/cli.md`
- API parameter quick reference: `references/image-api.md`
- Local server / network notes: `references/codex-network.md`

## Reference map
- `references/prompting.md`: prompt structure, specificity, invariants, iteration principles.
- `references/sample-prompts.md`: copy/paste prompt recipes by use-case slug.
- `references/cli.md`: CLI usage via `scripts/image_gen.py`.
- `references/image-api.md`: API/CLI parameter reference.
- `references/codex-network.md`: local server connectivity and uv network notes.
- `scripts/image_gen.py`: image generation/editing CLI (primary and only image-generation path).
- `scripts/remove_chroma_key.py`: local chroma-key to alpha helper for transparent cutouts.