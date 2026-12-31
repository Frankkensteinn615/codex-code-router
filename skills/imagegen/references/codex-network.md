# Local server and network notes

(Originally `codex-network.md` from the upstream Codex skill; kept under the same filename so links resolve, rewritten for this skill's local server.)

## Connecting to the local image server
- Base URL: `http://127.0.0.1:60001/v1` by default (override with `--base-url` or `IMAGEGEN_BASE_URL`). Include `/v1`.
- This server routes to real upstream image endpoints (GitHub Copilot's `/v1/images/generations` and `/edits`), so live requests produce real images and consume real upstream quota/credits. Do **not** fire test generations just to test connectivity.
- `--dry-run` on `image_gen.py` never contacts the server; it only prints the payload JSON and target paths.
- For a read-only connectivity check when troubleshooting, `GET /health` generates nothing:
  ```bash
  curl --noproxy 127.0.0.1,localhost -sS -m 5 http://127.0.0.1:60001/health
  ```

## Proxy environment variables — never read them
- This machine has HTTP proxy variables that embed credentials. Never read, print, grep, or log `http_proxy`/`HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/`NO_PROXY` values.
- For loopback base URLs (`127.0.0.1`, `localhost`, `::1`), `image_gen.py` passes OpenAI's `DefaultHttpxClient(trust_env=False)` / `DefaultAsyncHttpxClient(trust_env=False)` as `http_client`, so ambient proxy variables never divert localhost requests to a proxy. (Using OpenAI's own client classes also guarantees compatibility with whichever HTTP transport the installed openai SDK version uses.)
- Non-loopback `--base-url` values omit a custom `http_client` so default SDK behavior (inherited proxy env vars, passed through as-is) applies.

## uv dependency fetching vs runtime network
- `uv run --no-project --script ...` resolves the script's PEP 723 inline dependencies (`openai` and `pillow` for `image_gen.py`; `pillow` for `remove_chroma_key.py`) from uv's cache or, on first use, from the package index.
- uv inherits proxy environment variables from the process environment automatically — let uv read them itself (pass them through, never print them).
- Once cached, subsequent runs reuse the isolated per-script environment and can run with `uv run --offline --no-project --script ...` if offline. Both script environments have been pre-warmed on this machine.

## Latency, retries, and upstream errors
- Live generations can take from several seconds up to a couple of minutes depending on size and quality. Synchronous `generate`/`edit` paths make one SDK call with the OpenAI SDK default timeout.
- `generate-batch` uses `AsyncOpenAI` with a concurrency semaphore (`--concurrency`, default 5, max 25) and retries transient errors (HTTP 429 rate limits, timeouts, connection resets) up to `--max-attempts` (default 3), honoring `Retry-After` or exponential backoff capped at 60s.
- `moderation_blocked` errors are not transient and are never retried by the batch retry loop; do not retry them manually with unchanged inputs either.
- If a live call fails with connection refused, tell the user the server on port 60001 seems unreachable and ask them to verify it is running. Never fall back to built-in image tools.
