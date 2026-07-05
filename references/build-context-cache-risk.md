# Build Context and Cache Risk

Use this guide when `.dockerignore`, cache mounts, CI build caches, remote contexts, or untrusted branch builds are in scope.

## Symptoms

- build context is huge
- secrets, `.git`, `node_modules`, `.venv`, test outputs, or local artifacts are copied
- untrusted branches can populate shared caches
- release builds depend on dirty caches
- cache keys are too broad

## Root Causes

- missing or weak `.dockerignore`
- broad `COPY . .`
- cache mounts used without trust boundaries
- same cache shared across protected and untrusted builds
- no deterministic install mode

## Prevention Baseline

- keep `.dockerignore` strict and project-specific
- copy minimal files for dependency installation
- separate trusted and untrusted caches
- prefer clean release builds or controlled cache mounts
- avoid remote build contexts unless source trust is clear

## Good `.dockerignore`

```dockerignore
.git
.env
.env.*
node_modules
.venv
__pycache__
dist
coverage
*.pem
*.key
```

## Bad Pattern

```dockerfile
COPY . .
```

without any `.dockerignore` or file selection.

## LLM Mistake Checklist

- [ ] `.dockerignore` exists and excludes secrets/local artifacts
- [ ] Broad `COPY . .` is delayed until after dependency setup
- [ ] Untrusted PRs cannot write trusted release caches
- [ ] Cache mounts do not contain credentials
- [ ] Release build can be reproduced from source and lockfiles

## Verification Commands

```bash
docker build --no-cache -t app:nocache .
docker buildx du
docker build --progress=plain .
```

