# security-app

A small Flask API used to practice DevSecOps on one real pipeline: scan dependencies, run tests, build a hardened image, scan the image, then deploy only if every gate passes.

![Python](https://img.shields.io/badge/Python-3.12-3776ab?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-image-2496ed?logo=docker&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-scan-1904da)

## Endpoints

| Method | Path | Body | Success |
| --- | --- | --- | --- |
| GET | `/health` | none | `200 {"status": "ok"}` |
| POST | `/api/v1/echo` | `{"message": "text"}` | `200 {"echo": "text"}` |

The echo route validates before it answers. It returns `400` when:

- the body is not a JSON object (`JSON object body is required`)
- `message` is not a string (`'message' must be a string`)
- `message` is empty after trimming (`'message' cannot be empty`)
- `message` is longer than 200 characters (`'message' cannot exceed 200 characters`)
- `message` holds a control character, such as a newline (`'message' contains invalid characters`)

The last rule blocks log and terminal injection through the echo.

## Run it locally

```bash
pip install -r requirements.txt
python app/main.py
```

The app listens on `PORT`, default `8080`.

## Run it in Docker

```bash
docker build -t secure-app .
docker run --rm -p 8080:8080 secure-app
```

The image uses `python:3.12.4-slim-bookworm`, installs dependencies with `--no-cache-dir`, copies only `app/`, and runs as the unprivileged `appuser`.

## Tests

```bash
pytest -q
```

`tests/test_main.py` covers the health route and all six echo cases: valid message, non-object body, wrong type, empty, too long, control character.

## Pipeline

`.github/workflows/devsecops-pipeline.yml` runs on every push and pull request to `main`:

| Stage | Job | Tool | Gate |
| --- | --- | --- | --- |
| 1 | `dependency-scan` | `pip-audit -r requirements.txt` | Fails on a known vulnerable package |
| 2 | `unit-tests` | `pytest -q` | Fails on a failing test |
| 3 | `container-build` | `docker build`, saved as an artifact | Fails on a broken image |
| 4 | `container-scan` | Trivy, `CRITICAL,HIGH` | Fails on a fixable high or critical finding |
| 5 | `deploy` | Shell step, `demo` environment | Runs only after stage 4 passes |

The deploy step only prints a message. Replace it with your own release command.

## Layout

```
secure-app/                 hardened image, tests, pipeline
  app/main.py               Flask app factory and routes
  tests/test_main.py        pytest suite
  Dockerfile                non-root, slim base, no pip cache
  .github/workflows/        DevSecOps pipeline
secure-app-good /           earlier Dockerfile variant, not used by the pipeline
```

Two notes on the tree:
- The pipeline only starts when `secure-app/` is the repository root. As it stands, `.github/workflows/` sits inside `secure-app/`, so move the workflow to the top level or make that folder the repo root.
- The folder name `secure-app-good ` ends with a space. Rename it (for example `variant-slim`) so scripts and links do not break.

## Notes on safety

- Non-root user in the image (`USER appuser`), and no shell login for that user.
- Slim base image, pinned Python version, no pip cache, `PYTHONDONTWRITEBYTECODE=1`.
- All input is type checked before use. Nothing is written to disk and no shell command takes input.
- Dependency versions are pinned in `requirements.txt` and audited on every push.

## Known limits

- This is a teaching app, not a product. One route, no storage, no auth.
- `app/__pycache__/` and `tests/__pycache__/` are committed. Add a `.gitignore` for `__pycache__/`, `*.pyc` and `*.tar`.
- No `.dockerignore`, so the image build sends more files than it needs.

<sub>Built by Jofel T. Dadiz · BS Information Technology, Jose Rizal University</sub>
