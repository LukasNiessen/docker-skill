# Validation and Scanning

Use this guide when finalizing Dockerfile or image changes.

## Validation Layers

1. Static review: Dockerfile syntax, `.dockerignore`, hardening checklist.
2. Build: clean build and optionally no-cache build.
3. Inspect: user, entrypoint, labels, env, history, size.
4. Scan: vulnerabilities, secrets, SBOM.
5. Runtime smoke test: container starts, handles signals, exposes expected port.

## Baseline Commands

```bash
docker build -t app:test .
docker run --rm app:test --help || true
docker inspect app:test
docker history --no-trunc app:test
```

## Optional Tools

```bash
hadolint Dockerfile
trivy image app:test
grype app:test
syft app:test -o table
dive app:test
```

## Done Criteria

- no secrets in history or build logs
- runtime user is non-root unless justified
- base image is explicit
- image size and dependencies are intentional
- final image has a validation and rollback path

