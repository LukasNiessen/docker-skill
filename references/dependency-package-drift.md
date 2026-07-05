# Dependency and Package-Manager Drift

Use this guide when package managers, OS packages, lockfiles, private registries, or deterministic installs are in scope.

## Symptoms

- rebuilds produce different dependencies
- lockfiles are ignored
- release image includes dev dependencies
- OS package versions drift unexpectedly
- private registry auth leaks or is baked into the image

## Root Causes

- using install commands that rewrite lockfiles
- no lockfile copy/install order
- mixing build and runtime dependencies
- unpinned package repositories
- private package auth stored as files or env vars

## Prevention Baseline

- use deterministic install modes such as `npm ci`, `pnpm install --frozen-lockfile`, `pip` with constraints or locked tools, Maven/Gradle lock strategies where applicable
- copy lockfiles before source
- separate build-time and runtime dependencies
- use BuildKit secrets for private registry auth
- document OS package update strategy

## Good Pattern

```dockerfile
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
```

## Bad Pattern

```dockerfile
RUN npm install
```

in a production image without lockfile enforcement.

## LLM Mistake Checklist

- [ ] Lockfiles are copied and honored
- [ ] Production install omits dev dependencies where possible
- [ ] Private registry auth uses secrets, not committed files
- [ ] OS packages are installed with minimal recommends and cleanup
- [ ] Runtime dependencies are not mixed with build dependencies

## Verification Commands

```bash
docker run --rm IMAGE npm ls --omit=dev || true
docker run --rm IMAGE python -m pip check || true
docker history --no-trunc IMAGE
```

