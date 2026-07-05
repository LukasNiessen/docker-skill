# Python Images

Use this reference for Python, pip, uv, poetry, wheels, venvs, Django, FastAPI, and data-science images.

## Baseline

- use an explicit Python version
- separate build dependencies from runtime
- prefer wheels for compiled dependencies
- use lock/constraints strategy appropriate to the project
- avoid copying local virtualenvs
- run as non-root

## Pattern

```dockerfile
FROM python:3.12-slim-bookworm AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd --create-home --uid 10001 appuser
USER 10001:10001
CMD ["python", "-m", "app"]
```

## LLM Mistakes

- copying `.venv` into the image
- using `pip install` without lock/constraints guidance
- installing build-essential in runtime and never removing it
- forgetting `--no-cache-dir`
- running as root

