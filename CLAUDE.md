# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository shape

Personal workspace (`원자력연구원실습`, "KAERI internship") containing two **self-contained, unrelated artifacts** — there is no shared build system, package manifest, or test suite. Treat each file as its own project.

- `dashboard.html` — single-file weather dashboard (HTML + vanilla JS + Leaflet via CDN). Opens directly from disk; no server required.
- `hf_papers.py` — single-file Python 3 script (stdlib only) that scrapes HuggingFace Daily Papers and emits a styled HTML report.
- `note.md` — the original ideation note that drove `dashboard.html`. Edits to the dashboard should stay aligned with the goals listed there (한 달 단위 야외활동 가능 여부, GPS 매번 재확인, 위성/레이더 활용).
- `papers_*.html` / `papers_*.json` — generated outputs from `hf_papers.py`; not source.

## Running

```bash
# Dashboard — just open in a browser (file:// works)
open dashboard.html

# HF papers collector
python3 hf_papers.py                       # today
python3 hf_papers.py 2026-05-12            # specific date
python3 hf_papers.py --out papers.html     # custom output path
python3 hf_papers.py --json                # also dump raw JSON
```

No lint/test commands exist. Both files use only standard library / CDN — no `pip install` or `npm install` needed.

## dashboard.html — non-obvious design points

The dashboard mixes several external sources with different access constraints. Understanding which trick belongs to which source saves time:

- **Open-Meteo** (`api.open-meteo.com`, `air-quality-api.open-meteo.com`) is the only source called via `fetch()`. Keyless, CORS-open, returns up to **16 days** forecast (so "한 달" in `note.md` is implemented as 16 days — extending beyond that requires a paid/keyed source).
- **RainViewer** radar tiles are fetched as a Leaflet tile layer (no CORS issues for tile images).
- **KMA GK2A satellite** is the tricky one — see below.

### KMA satellite integration

KMA does **not** send CORS headers, so `fetch()` against `weather.go.kr/wnuri-img/rest/sat/images/gk2a.do` will fail from the browser. The dashboard avoids the JSON list entirely and reconstructs the image URL deterministically:

- Image URL pattern: `https://www.weather.go.kr/w/repositary/image/sat/gk2a/KO/gk2a_ami_le1b_rgb-cs_ko005lc_<YYYYMMDDHHMM>.thn.jpg`
- Timestamp is **UTC** in **2-minute** steps; publish lag is ~4–6 minutes.
- KMA returns **HTTP 200 with a ~4 KB placeholder** for non-existent timestamps (not 404), so `img.onerror` cannot detect missing frames. `probeImage()` resolves to truthy only when `img.naturalWidth > 400`. Preserve this check if you refactor.
- `<img>` and `L.imageOverlay` are unaffected by CORS, so display works fine.
- The image is in Lambert Conformal Conic projection but is overlaid onto Web Mercator with rectangular bounds `[[27,114],[47,143]]`. Edges (especially N/S) are slightly distorted — this is intentional trade-off, not a bug. Proper alignment would need Proj4Leaflet.

### Outdoor-activity judgment

Centralized in `judge({tmax,tmin,precip,pop,pm25,pm10,wind,code})` (defines the green/yellow/red dot on every calendar cell and the current-conditions badge). Thresholds live in one place — edit them there, not at each call site.

### Boot order

`boot()` requires geolocation; if denied, the calendar and current-weather panels stay empty, but `refreshSat()` is wired to run independently at script load and every 2 minutes, so the GK2A full-view panel still populates without GPS.

## hf_papers.py — design points

- Pure stdlib (`urllib`, `argparse`, `html`, `json`). No third-party deps; do not introduce `requests`/`jinja2` without reason.
- HTML is assembled by f-strings with `html.escape()` on every user-controlled field. The CSS uses `{{` / `}}` to escape braces inside the f-string — keep this when editing styles.
- Endpoint: `https://huggingface.co/api/daily_papers?date=YYYY-MM-DD`. The JSON shape mixes top-level fields and a nested `paper` object; `render_html` defensively reads from both (`item.get("title") or paper.get("title")`).
- Output filename defaults to `papers_<date>.html` in the current directory.

## Git conventions

Single `main` branch, local-only. Initial commit used Conventional Commits style (`feat: …`) with a `Co-Authored-By: Claude` trailer. Stick to that style for new commits. The `papers_*` generated files were deliberately left untracked — keep them out of commits unless explicitly asked.
