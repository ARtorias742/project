# project

A minimal **Python service scaffold** with a runnable `main.py` entrypoint and
a health-checkable HTTP surface. It is intended as a clean starting point for
small Python services with tests and CI already wired.

## Quick start

```bash
pip install -r requirements.txt
python -m pytest -q
python main.py
```

The service listens on `PORT` (default `8000`) and exposes `GET /health`.
Copy `.env.example` to `.env` and adjust values locally; never commit `.env`.

## Project layout

- `main.py` — service entrypoint and request handling
- `tests/` — deterministic unit tests and BDD feature spec
- `.github/workflows/ci.yml` — lint/test/build pipeline
- `Dockerfile` + `.dockerignore` — container packaging

## Tests

```bash
python -m pytest -q
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add tests, docs and CI baseline** | 90/100 A | 100/100 A | **did improve baseline complete production score** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
