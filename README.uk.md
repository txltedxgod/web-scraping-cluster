# web-scraping-cluster

[English](README.md) · [Українська](README.uk.md)

Синхронний SSRF-безпечний парсер HTML-метаданих та дедуплікований пакетний обхідник URL на **FastAPI** (`scraper_cluster/api.py`).

---

## Швидкий старт

```bash
pip install -r requirements.txt
uvicorn scraper_cluster.api:app --host 0.0.0.0 --port 8000
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування та лінтинг

```bash
pip install -r requirements.txt pytest ruff httpx
ruff check .
pytest -v tests/
```

## Ліцензія

[MIT](LICENSE)
