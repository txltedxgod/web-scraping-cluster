# web-scraping-cluster

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/web-scraping-cluster/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/web-scraping-cluster/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Synchronous SSRF-safe HTML metadata scraper and deduplicated batch URL crawler exposed via **FastAPI** (`scraper_cluster/api.py`).

## Highlights

- **Focused Python codebase** — structured around `.ruff_cache/ (0.17.5, CACHEDIR.TAG)`.
- **Automated verification** — includes local checks and GitHub Actions CI.
- **HTTP API** — exposes `3` documented route(s) including `GET /health`.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
.ruff_cache/ (0.17.5, CACHEDIR.TAG)
Dockerfile
docker-compose.yml
pyproject.toml
requirements.txt
scraper_cluster/ (__init__.py, api.py, crawler.py)
tests/ (test_scraper.py)
```

## Quick start

```bash
pip install -r requirements.txt
uvicorn scraper_cluster.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## API endpoints

- `GET /health`
- `GET /api/v1/scrape`
- `POST /api/v1/crawl/batch`

## Testing

```bash
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
