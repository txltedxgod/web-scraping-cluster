# web-scraping-cluster

[English](README.md) · [Українська](README.uk.md)

Synchronous SSRF-safe HTML metadata scraper and deduplicated batch URL crawler exposed via **FastAPI** (`scraper_cluster/api.py`).

---

## Quick Start

```bash
pip install -r requirements.txt
uvicorn scraper_cluster.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Testing & Linting

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## License

[MIT](LICENSE)
