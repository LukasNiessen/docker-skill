# Secret Layer Leakage

Use this guide when secrets, tokens, SSH keys, private package credentials, or cloud credentials appear in or near a Docker build.

## Symptoms

- build logs show token values or private registry URLs with credentials
- `ARG`, `ENV`, or copied files contain secrets
- `.npmrc`, `.pypirc`, SSH keys, or cloud config files enter the build context
- secrets are deleted in a later layer but still exist in image history

## Root Causes

- using `ARG` or `ENV` for sensitive values
- copying the entire repository before `.dockerignore` excludes secrets
- treating later `rm` commands as layer erasure
- using package-manager auth files instead of BuildKit secrets
- printing env values while debugging builds

## Prevention Baseline

- use BuildKit `--secret` or `--ssh` mounts for build-time secrets
- never store secrets in `ARG`, `ENV`, labels, or committed config files
- keep `.dockerignore` strict before using `COPY . .`
- use short-lived package registry tokens where possible
- inspect image history before publishing

## Good Pattern

```dockerfile
# syntax=docker/dockerfile:1.7
FROM node:22-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

Build with:

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t app:local .
```

## Bad Pattern

```dockerfile
ARG NPM_TOKEN
RUN echo "//registry.npmjs.org/:_authToken=${NPM_TOKEN}" > .npmrc
RUN npm install
RUN rm .npmrc
```

The token can remain in image history or cached layers.

## LLM Mistake Checklist

- [ ] No secrets in `ARG`, `ENV`, labels, or `RUN echo`
- [ ] No copied auth files such as `.npmrc`, `.pypirc`, `.aws`, `.ssh`
- [ ] BuildKit secrets are used for private dependency access
- [ ] `.dockerignore` excludes secret-like files and local env files
- [ ] Image history is checked before pushing

## Verification Commands

```bash
docker history --no-trunc IMAGE
docker image inspect IMAGE
grep -RInE 'TOKEN|PASSWORD|SECRET|PRIVATE KEY|AWS_SECRET' .
```

