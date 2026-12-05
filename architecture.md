# Architecture

## Overview

A single-page countdown timer whose state is fully described by URL query parameters. Opening a link such as `/?t=1h30m&title=Focus&autostart=1` initializes (and optionally starts) the timer. The page also generates such links from its own UI.

## Stack

- **Language:** Python 3.12+ (standard library only, zero runtime dependencies).
- **Package manager:** [uv](https://docs.astral.sh/uv/) (`pyproject.toml`, build backend `hatchling`).
- **Frontend:** one static HTML file with inline CSS and vanilla JavaScript (no build step, no external requests).
- **Container:** Dockerfile based on `ghcr.io/astral-sh/uv:python3.12-bookworm-slim`.

## Layout

```
pyproject.toml            Project metadata, `timer` console script
Dockerfile                Container image (uv)
src/timer/server.py       Static HTTP server + /healthz
src/timer/static/index.html  The whole UI and timer logic
```

## URL contract

| Parameter   | Example              | Meaning |
|-------------|----------------------|---------|
| `t` (alias `time`) | `90`, `5m`, `1h30m15s`, `05:00`, `1:30:00` | Duration. A plain number is seconds; `mm:ss` and `hh:mm:ss` are accepted; `h`/`m`/`s` units can be combined. Capped at 99:59:59. Invalid values fall back to the default (5 min). |
| `title`     | `title=Focus`        | Label shown above the timer (max 80 chars, rendered via `textContent`, so no HTML injection). |
| `sound`     | `sound=long-chime`   | Sound played at zero: `beep` (default, omitted from generated links), `chime`, `bell`, `alarm`, `melody`, `long-chime`, `fanfare`, `long-alarm`, `celebration`, `none`. The longer sequenced sounds last about 3.5–5 seconds. Unknown values fall back to `beep`. |
| `autostart` | `1`, `true`, `yes`   | Start counting as soon as the page loads. Browsers may block the end-of-timer beep until the user interacts with the page. |

The "Configure" panel edits hours/minutes/seconds, title, sound and autostart; the shareable link field and the address bar (`history.replaceState`) are updated on every change. "Copy link" uses the Clipboard API with an `execCommand` fallback.

## Timer logic

- State: `total` (configured seconds), `remaining`, `endAt` (absolute timestamp while running).
- Remaining time is computed from `Date.now()` against `endAt` every 200 ms, so it does not drift when the tab is throttled.
- At zero the timer stops, the display blinks, and the selected sound is synthesized with the Web Audio API (oscillators described in the `SOUNDS` table; no audio files). A Preview button plays the current selection.
- Controls: Start/Pause (also the Space key), Reset (back to `total`). Changing the configuration resets the timer.

## Server

`timer.server` subclasses `http.server.SimpleHTTPRequestHandler` served by `ThreadingHTTPServer`, rooted at `src/timer/static`. It adds:

- `GET /healthz` → `200 ok` (used by the Docker `HEALTHCHECK`).
- Headers: `Cache-Control: no-cache`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`.

Because all logic is client-side, any query string is served the same `index.html`.

Configuration via environment variables: `HOST` (default `0.0.0.0`), `PORT` (default `8000`).

## Running

```bash
uv run timer                      # http://localhost:8000
docker build -t timer .
docker run --rm -p 8000:8000 timer
```

## Docker image

- `uv sync --no-dev` installs the project into `/app/.venv` (no third-party dependencies).
- Runs as a non-root `app` user; `CMD ["uv", "run", "--no-dev", "timer"]`.
- Exposes port 8000 with a `/healthz` health check.

## Security notes

- User-controlled input (`title`, `t`) is only ever written via `textContent`/input values, never `innerHTML`.
- No cookies, storage, or third-party resources.
- The stdlib server is adequate for a small static app; place it behind a reverse proxy for TLS/production hardening.
