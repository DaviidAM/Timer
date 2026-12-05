# Timer

Interactive countdown timer configurable through the URL, e.g. `/?t=25m&title=Focus&sound=chime&autostart=1`.

<p align="center">
  <img src="screenshot.jpg" alt="Timer application screenshot">
</p>

- `t` / `time`: duration (`90`, `5m`, `1h30m15s`, `05:00`, `1:30:00`)
- `title`: optional label
- `sound`: `beep` (default), `chime`, `bell`, `alarm`, `melody`, `long-chime`, `fanfare`, `long-alarm`, `celebration`, `none`
- `autostart`: `1` to start on load

## Run

```bash
uv run timer   # http://localhost:8000
docker build -t timer . && docker run --rm -p 8000:8000 timer
```

See [architecture.md](architecture.md) for details.