# Multi-Stage Patterns

Use this guide when build dependencies differ from runtime dependencies.

## Principles

- Keep builder stages flexible and runtime stages minimal.
- Copy only the artifacts required at runtime.
- Put dependency installation before broad source copy.
- Name stages clearly: `deps`, `build`, `test`, `runtime`.
- Do not copy package-manager caches into runtime.

## Generic Shape

```dockerfile
FROM language-build-image AS deps
WORKDIR /app
COPY dependency-files ./
RUN deterministic-install

FROM deps AS build
COPY . .
RUN build-command

FROM minimal-runtime-image AS runtime
WORKDIR /app
COPY --from=build /app/output ./output
USER 10001:10001
CMD ["./output/app"]
```

## Common Mistakes

- copying `/app` wholesale from builder to runtime
- leaving compilers in runtime
- using different dependency install modes locally and in CI
- assuming `scratch` works when the binary needs CA certs, tzdata, libc, or shell scripts

