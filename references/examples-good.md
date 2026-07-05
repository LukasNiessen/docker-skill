# Good Examples

## Non-root Runtime

```dockerfile
FROM node:22-bookworm-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --chown=node:node dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

## BuildKit Secret

```dockerfile
# syntax=docker/dockerfile:1.7
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

## Strict Context

```dockerignore
.git
.env
.env.*
node_modules
dist
coverage
*.pem
*.key
```

