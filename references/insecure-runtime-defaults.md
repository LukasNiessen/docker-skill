# Insecure Runtime Defaults

Use this guide when generating or reviewing a runtime image, entrypoint, healthcheck, user permissions, or container hardening controls.

## Symptoms

- container runs as root
- runtime image includes shells, compilers, package managers, or debug tools unnecessarily
- writable paths are broad or created with `chmod 777`
- no healthcheck or signal-safe entrypoint
- application needs elevated capabilities without justification

## Root Causes

- copying tutorial Dockerfiles into production
- confusing build-stage needs with runtime needs
- not creating an application user
- assuming orchestrators will fix image-level defaults
- using broad filesystem permissions to make the app run

## Prevention Baseline

- run as a non-root user
- keep runtime images minimal
- give the app only the writable paths it needs
- set deterministic entrypoint/CMD behavior
- document any required elevated privileges

## Good Pattern

```dockerfile
FROM gcr.io/distroless/nodejs22-debian12 AS runtime
WORKDIR /app
COPY --from=build --chown=10001:10001 /app/dist ./dist
USER 10001:10001
CMD ["dist/server.js"]
```

## Bad Pattern

```dockerfile
FROM node:latest
WORKDIR /app
COPY . .
RUN chmod -R 777 /app
CMD ["npm", "start"]
```

## LLM Mistake Checklist

- [ ] Runtime image does not run as root
- [ ] No broad `chmod 777`
- [ ] Build tools are absent from runtime unless justified
- [ ] Exposed ports, entrypoint, and CMD match the application
- [ ] Healthcheck is included when appropriate and does not check external dependencies

## Verification Commands

```bash
docker run --rm IMAGE id
docker inspect IMAGE --format '{{.Config.User}}'
docker run --rm IMAGE sh -lc 'which gcc make curl bash' || true
```

