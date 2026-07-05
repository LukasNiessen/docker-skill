# Runtime Hardening

Use this guide for production runtime images.

## Baseline

- run as non-root
- minimize runtime packages
- expose only expected ports
- avoid writable root assumptions
- keep entrypoint signal-safe
- prefer explicit versioned base images
- document any privilege deviations

## User Pattern

```dockerfile
RUN addgroup --system app && adduser --system --ingroup app app
USER app
```

For numeric-user environments:

```dockerfile
USER 10001:10001
```

## Healthcheck Guidance

Use healthchecks for local Docker workflows when useful. In orchestrators, align image healthchecks with platform probes. A healthcheck should not depend on external services unless the user explicitly wants readiness-style behavior.

## LLM Mistakes

- adding root-only paths then switching user too late
- using shell wrappers that do not forward signals
- adding `curl` just for healthchecks in minimal images
- claiming read-only compatibility without writable temp/cache paths

