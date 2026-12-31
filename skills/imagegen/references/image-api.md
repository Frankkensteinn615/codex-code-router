# Image API quick reference

This reference covers the local OpenAI-compatible image server and the bundled CLI (`scripts/image_gen.py`).

- **Never use built-in `ImageGen` / `image_gen` tools.** Only this CLI path is allowed.
- **Base URL:** `http://127.0.0.1:60001/v1` by default (`--base-url` or `IMAGEGEN_BASE_URL` override).
- **Auth:** script sends a dummy bearer key (`dummy`, or `IMAGEGEN_API_KEY` if set) via the OpenAI SDK. `OPENAI_API_KEY` is never required.
- **Model:** only `gpt-image-2.5-flare` is supported. The CLI defaults to it and rejects any other model name.

## Model summary

| Model | Quality | Input fidelity | Resolutions | Notes |
| --- | --- | --- | --- | --- |
| `gpt-image-2.5-flare` (only allowed model) | `low`, `medium`, `high`, `xhigh`, `max`, `auto` (CLI default `medium`; API default `auto`) | Always high fidelity — **omit `input_fidelity`** (CLI rejects `--input-fidelity`) | `auto`, standard sizes, or constrained arbitrary `WIDTHxHEIGHT` | Fast everyday GPT Image 2.5 tier; native `background=transparent` supported; supports `markup` upstream |

## gpt-image-2.5-flare sizes

The CLI accepts `auto` or `WIDTHxHEIGHT` if all of these client-side constraints hold:

- Maximum edge length must be less than or equal to `3840px`.
- Both edges must be multiples of `16px`.
- Long edge to short edge ratio must not exceed `3:1`.
- Total pixels must be at least `655,360` and no more than `8,294,400`.

Popular sizes:

| Label | Size | Notes |
| --- | --- | --- |
| Square | `1024x1024` | Typical fast default |
| Landscape | `1536x1024` | Standard landscape |
| Portrait | `1024x1536` | Standard portrait |
| 2K square | `2048x2048` | Larger square output |
| 2K landscape | `2048x1152` | Widescreen output |
| 4K landscape | `3840x2160` | Try for landscape 4K requests (subject to server limits) |
| 4K portrait | `2160x3840` | Try for portrait 4K requests (subject to server limits) |
| Auto | `auto` | Default size |

Square images are typically fastest to generate. Official maximum resolution is `3840x2160`; **resolutions above `2560x1440` are officially experimental**. Higher resolutions and higher quality (`xhigh`, `max`) take longer and use more upstream tokens.

## Endpoints
- Generate: `POST http://127.0.0.1:60001/v1/images/generations` (`client.images.generate(...)`)
- Edit: `POST http://127.0.0.1:60001/v1/images/edits` (`client.images.edit(...)`, multipart file upload)
- Read-only health check (does not generate anything): `GET http://127.0.0.1:60001/health`

## Core parameters for the CLI
- `model`: always `gpt-image-2.5-flare` (locked by `_validate_model`)
- `prompt`: text prompt, max `32,000` characters (enforced). Augmented from flags unless `--no-augment`.
- `n`: number of images per prompt (1-10, default 1; enforced).
- `size`: `auto` by default, or constrained `WIDTHxHEIGHT` as above.
- `quality`: `low`, `medium`, `high`, `xhigh`, `max`, or `auto` (CLI default `medium`; `xhigh`/`max` are 2.5 additions).
- `background`: `transparent`, `opaque`, or `auto` (output transparency behavior — not the visual scene description, which belongs in the prompt). `gpt-image-2.5-flare` supports `transparent` and `opaque` per official docs. `transparent` requires `png` or `webp` format (script enforces).
- `output_format`: `png` (script default), `jpeg`, or `webp` (script validates these three). SVG/GIF output are newer 2.6-only features — do not use them here.
- `output_compression`: 0-100, only applies to `jpeg`/`webp` (API default 100). Script warns if passed with `png`.
- `moderation`: only `auto` (API default) or `low` (less restrictive) — `strict` does not exist and the script rejects it.
- `complexity` (`--complexity`): optional `low`/`medium`/`high`, omitted from requests unless passed. Controls planning computation independently of rendering quality; uses the model's configured default when omitted. Detailed official guidance currently focuses on GPT Image 2.6, so leave unset on 2.5 unless requested.
- Not supported on GPT Image models: `response_format` (images are always returned as base64 `b64_json`; the CLI reads `b64_json`).

## Edit-specific parameters
- `image`: one or more input image paths via repeated `--image` flags (max 16 enforced by script; order matters — label roles by index in prompt).
- `mask`: optional single `--mask` path. Official rules: PNG under **4MB**, same dimensions as the first `image`, fully transparent areas (`alpha = 0`) indicate where to edit. Applied to the first image only when multiple inputs exist. Script warns on local dimension/alpha/size mismatches.
- `markup` (`--markup`, new in GPT Image 2.5): a transparent PNG **overlaid on the first image** to guide the edit with drawn marks/annotations. Official rules: must match first image's dimensions after orientation and contain transparent pixels. **Cannot be combined with `mask`** (script rejects combining `--mask` and `--markup`).
- `input_fidelity`: **never pass it.** Official API reference calls it a *legacy control* and says *"Omit this parameter for GPT Image 2 and later"* — GPT Image 2+ always uses high fidelity on every input image, and passing `input_fidelity` to 2.5 models can return HTTP 400. The script rejects `--input-fidelity` locally.

## Transparent backgrounds

`gpt-image-2.5-flare` **officially supports native transparent backgrounds** (and OpenAI highlights improved transparency quality in 2.5). Always stay on this model and CLI:

1. **Preferred — native transparency:** pass `--background transparent --output-format png` (or `webp`). Inspect the output to verify genuine alpha (not a painted checkerboard or solid fill).
2. **Fallback — local chroma-key post-processing (no model change):** only if the router/upstream rejects `background=transparent`, ignores it, or returns unsatisfactory alpha: generate on a flat solid background color (for example `#00FF00`, chosen not to appear in the subject) on `gpt-image-2.5-flare`, then run `scripts/remove_chroma_key.py` locally via `uv run --no-project --script` to convert the key color to alpha with soft matting, spill cleanup, edge contraction, and feathering. Exact commands are in `SKILL.md` and `references/cli.md`.

## Output
- `data[]` list with `b64_json` per image
- The bundled `scripts/image_gen.py` CLI decodes `b64_json` and writes output files for you.

## Limits and notes
- Keep each input image under 50MB (CLI warns above 50MB); keep masks under 4MB (official API limit, CLI warns at >=4MB).
- Use the `edit` subcommand when modifying an existing image; for iterative edits, pass the latest output image back as `--image`.
- Masks and markup guide the model; exact pixel boundaries are not guaranteed. State invariants explicitly.
- Large sizes and higher quality values (`high`, `xhigh`, `max`) increase latency and upstream token consumption.
- Never auto-retry a `moderation_blocked` rejection without changing the prompt or input image.
- Outputs include C2PA metadata and an invisible watermark per OpenAI's content provenance policy (independent of prompt text constraints like `no watermark`).

## Upstream proxy behavior (this specific deployment)
- Port 60001 forwards image calls to GitHub Copilot's `/v1/images/generations` and `/v1/images/edits` upstreams. Live calls are real and consume upstream quota/credits.
- A proxy may forward only a subset of OpenAI's Image API parameters or reject newer values (such as `xhigh`/`max`, `markup`, `complexity`, or `background=transparent`).
- Recovery rule: if an HTTP 400 blames an optional parameter, retry once with that parameter omitted or downgraded (e.g. `high` quality, no `--complexity`, `--mask` instead of `--markup`, or chroma-key fallback for alpha). Never change the model and never use built-in image tools.

## Important boundary (flags vs prompt text)
- `quality`, `background`, masks/markup, `output_format`, and output paths are **CLI flags**, not prompt text lines. Putting `Quality: high` in the prompt does not set the API `quality` field.
- Always pass execution controls via their CLI flags when invoking `scripts/image_gen.py` through `uv run --no-project --script`.

## Official references (gpt-image-2.5-flare parameter facts)
- Model page: https://developers.openai.com/api/docs/models/gpt-image-2.5-flare
- Create image reference: https://developers.openai.com/api/reference/python/resources/images/methods/generate/
- Create image edit reference: https://developers.openai.com/api/reference/resources/images/methods/edit/
- Image generation guide: https://developers.openai.com/api/docs/guides/image-generation
- Release announcement: https://openai.com/index/introducing-chatgpt-images-2-5/
