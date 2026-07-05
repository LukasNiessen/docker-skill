# Bloated or Fragile Images

Use this guide when image size, build speed, dependency separation, or runtime minimalism matters.

## Symptoms

- image contains build tools, caches, tests, docs, or source files not needed at runtime
- rebuilds are slow after small source changes
- image size grows unexpectedly
- dev dependencies appear in production image
- compiled app requires build stage files at runtime

## Root Causes

- single-stage Dockerfiles for compiled or bundled apps
- `COPY . .` before dependency install
- no `.dockerignore`
- installing dev dependencies in runtime stage
- cache cleanup in a later layer instead of the same layer

## Prevention Baseline

- use multi-stage builds when build dependencies differ from runtime dependencies
- copy lockfiles before source to improve dependency caching
- use deterministic production install modes
- copy only runtime artifacts into the final image
- keep `.dockerignore` strict

## Good Pattern

```dockerfile
FROM node:22-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM deps AS build
COPY . .
RUN npm run build

FROM node:22-bookworm-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

## Bad Pattern

```dockerfile
FROM node:latest
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
CMD ["npm", "start"]
```

## LLM Mistake Checklist

- [ ] Uses multi-stage build when useful
- [ ] Dependency install happens before broad source copy
- [ ] Runtime image excludes dev dependencies and build tools
- [ ] `.dockerignore` excludes local/generated files
- [ ] Cache cleanup happens in the same layer as installation when needed

## Verification Commands

```bash
docker images IMAGE
docker history IMAGE
dive IMAGE
```

