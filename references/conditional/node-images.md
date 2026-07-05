# Node.js Images

Use this reference for Node.js, npm, pnpm, yarn, Next.js, Vite, and frontend build containers.

## Baseline

- copy `package.json` and lockfile before source
- use `npm ci`, `pnpm install --frozen-lockfile`, or `yarn --immutable`
- omit dev dependencies in runtime
- set `NODE_ENV=production` where appropriate
- run as the `node` user or another non-root user

## Common Pattern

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

## LLM Mistakes

- using `npm install` in production images
- missing lockfile
- copying `node_modules` from host
- running Next.js standalone output incorrectly
- leaving dev dependencies in runtime

