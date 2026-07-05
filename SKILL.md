---
name: docker-skill
description: "Prevent Dockerfile and container image failures by diagnosing secret leakage in layers, insecure runtime defaults, mutable base-image drift, bloated or fragile images, build context and cache poisoning, dependency/package drift, and missing SBOM, signing, scanning, and provenance controls. Use when generating, reviewing, hardening, or optimizing Dockerfiles, BuildKit/buildx builds, container images, Docker Compose image workflows, registries, and image supply-chain pipelines."
---

# DockerShark: Failure-Mode Workflow for Dockerfiles and Container Images

Run this workflow top to bottom.

## 1) Capture execution context

Record before writing Dockerfiles or image guidance:

- application/runtime: Node.js, Python, Go, Java/JVM, .NET, Rust, native binary, static site, or multi-service app
- base image and OS family: Alpine, Debian/Ubuntu slim, distroless, scratch, or vendor image
- build tool: Docker, BuildKit, buildx, Compose, CI builder, or registry builder
- registry/deployment target: Docker Hub, GHCR, ECR, GAR, ACR, Kubernetes, serverless containers, or local dev
- environment criticality: local dev, CI, staging, prod, or regulated
- security posture: root/non-root, capabilities, read-only assumptions, scanning, signing, SBOM, provenance
- performance constraints: build speed, image size, cache reuse, reproducibility
- secret handling: build secrets, tokens, private registries, SSH mounts

If unknown, state assumptions explicitly.

## 2) Diagnose likely failure mode(s)

Select one or more based on user intent and risk:

- secret leakage in layers or build logs
- insecure runtime defaults
- mutable or untrusted base-image drift
- bloated or fragile images
- build context and cache poisoning
- dependency and package-manager drift
- SBOM, signing, scanning, and provenance gaps

## 3) Load only the relevant reference file(s)

Primary failure-mode references:

- `references/secret-layer-leakage.md`
- `references/insecure-runtime-defaults.md`
- `references/base-image-drift.md`
- `references/bloated-fragile-images.md`
- `references/build-context-cache-risk.md`
- `references/dependency-package-drift.md`
- `references/sbom-signing-provenance-gaps.md`

Supplemental references:

- `references/validation-and-scanning.md`
- `references/multi-stage-patterns.md`
- `references/runtime-hardening.md`
- `references/examples-good.md`
- `references/examples-bad.md`
- `references/examples-neutral.md`
- `references/do-dont-patterns.md`

Conditional references, loaded only on detected signals:

- `references/conditional/node-images.md` for Node.js, npm, pnpm, yarn, Next.js, Vite, or frontend build images
- `references/conditional/python-images.md` for Python, pip, uv, poetry, wheels, venvs, Django, FastAPI, or data-science images
- `references/conditional/go-images.md` for Go, static binaries, CGO, scratch, or distroless Go images
- `references/conditional/java-jvm-images.md` for Java, JVM, Maven, Gradle, Spring Boot, JRE/JDK split, or layered jars
- `references/conditional/dotnet-images.md` for .NET SDK/runtime, ASP.NET, NuGet, or self-contained publishing
- `references/conditional/alpine-debian-distroless.md` for image-family choice or libc/package debugging
- `references/conditional/buildkit-buildx.md` for BuildKit secrets, SSH mounts, cache mounts, multi-platform builds, or buildx
- `references/conditional/docker-compose.md` for Compose image build settings
- `references/conditional/registries.md` for push/pull, signing, scanning, retention, lifecycle, or registry auth

Do not load multiple conditional references unless the task spans multiple detected languages/tools.

## 4) Propose fix path with explicit risk controls

For each fix, include:

- why this addresses the failure mode
- what could still go wrong at build, scan, push, or runtime
- guardrails: validation commands, scanning, smoke tests, rollback path

## 5) Generate implementation artifacts

When applicable, output:

- Dockerfiles, `.dockerignore`, Compose build sections, or buildx commands
- BuildKit secret and cache mount patterns
- runtime hardening changes: user, permissions, entrypoint, healthcheck
- SBOM, signing, scanning, provenance, and digest-promotion steps
- CI snippets only for image build/release concerns; defer broader pipeline design to a CI/CD skill

## 6) Validate before finalize

Always provide validation steps tailored to risk tier:

- Dockerfile linting or review checklist
- `docker build` or `docker buildx build` command
- image inspection with `docker history` and `docker inspect`
- vulnerability scan where available
- final-image smoke test
- secret-leakage check for layers, build args, and logs

Never recommend deploying a production image without a reviewed digest, scan result, and rollback image.

## 7) Output contract

Return:

- assumptions and Docker/BuildKit version floor
- selected failure mode(s)
- chosen remediation and tradeoffs
- validation/test plan
- rollback/recovery notes for deployment-impacting image changes
