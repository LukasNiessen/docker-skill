# BuildKit and buildx

Use this reference for BuildKit secrets, SSH mounts, cache mounts, multi-platform builds, and buildx.

## BuildKit Secrets

```dockerfile
# syntax=docker/dockerfile:1.7
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
```

## Cache Mounts

Cache mounts improve speed but should not cross trust boundaries carelessly.

```dockerfile
RUN --mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt
```

## Multi-Platform

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/org/app:sha --push .
```

## LLM Mistakes

- using `ARG` instead of secret mounts
- sharing caches between untrusted and release builds
- enabling multi-platform builds without checking native dependencies
- forgetting to push or load buildx outputs intentionally

