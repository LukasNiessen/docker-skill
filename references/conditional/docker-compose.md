# Docker Compose Build Concerns

Use this reference when Compose is used for local/dev/test orchestration and image build settings are central.

## Baseline

- separate dev conveniences from production image guidance
- avoid putting secrets in Compose files
- use `.env` carefully and do not commit it
- define build context narrowly
- avoid bind-mount patterns in production examples

## Pattern

```yaml
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      target: runtime
    image: app:local
    ports:
      - "8080:8080"
```

## LLM Mistakes

- treating Compose as production deployment by default
- committing `.env`
- mounting the whole repo over runtime artifacts and masking image behavior
- using Compose secrets while still passing secrets as env vars

