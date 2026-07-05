# Base Image Drift

Use this guide when choosing or updating base images, image tags, OS families, or runtime versions.

## Symptoms

- builds change without code changes
- production image silently moves to a new runtime or OS patch level
- `latest` tags behave differently across machines
- Alpine libc differences break native dependencies
- base image has no clear patch or lifecycle strategy

## Root Causes

- mutable tags without digest review
- no distinction between build and runtime image needs
- choosing Alpine by habit
- no schedule for base image refreshes
- untrusted or abandoned base images

## Prevention Baseline

- use explicit version tags and consider digest pinning for release artifacts
- choose image family based on dependency behavior, not only size
- document base-image update cadence
- separate builder and runtime bases when possible
- prefer official or well-maintained images

## Good Pattern

```dockerfile
FROM python:3.12.5-slim-bookworm AS runtime
```

For deployment, promote a digest:

```bash
docker pull python:3.12.5-slim-bookworm
docker inspect --format='{{index .RepoDigests 0}}' python:3.12.5-slim-bookworm
```

## Bad Pattern

```dockerfile
FROM python:latest
```

## LLM Mistake Checklist

- [ ] No `latest` base image in production examples
- [ ] Runtime version is explicit
- [ ] Alpine is used only when musl/native dependency tradeoffs are acceptable
- [ ] Digest pinning has an update strategy
- [ ] Builder and runtime image choices are separated when useful

## Verification Commands

```bash
docker build --pull -t app:test .
docker inspect IMAGE --format '{{.Os}}/{{.Architecture}} {{.Config.Image}}'
docker scout cves IMAGE
```

