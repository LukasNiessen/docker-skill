# SBOM, Signing, Scanning, and Provenance Gaps

Use this guide when publishing or deploying images, especially production images.

## Symptoms

- image is deployed by mutable tag only
- no SBOM exists for the final image
- source is scanned but final image is not
- release image is unsigned
- no provenance links image digest to commit/build
- vulnerability exceptions are informal or untracked

## Root Causes

- treating scanning as optional documentation
- rebuilding images during deploy
- no digest promotion strategy
- no signing or attestation workflow
- no severity policy

## Prevention Baseline

- scan the final image, not just source code
- deploy by digest for production
- generate SBOMs for release images
- sign images or produce attestations where supported
- keep vulnerability exceptions time-bound and reviewed

## Good Pattern

```bash
docker buildx build --push -t ghcr.io/org/app:${GIT_SHA} .
IMAGE_DIGEST=$(docker buildx imagetools inspect ghcr.io/org/app:${GIT_SHA} --format '{{json .Manifest.Digest}}')
trivy image ghcr.io/org/app:${GIT_SHA}
syft ghcr.io/org/app:${GIT_SHA} -o spdx-json > sbom.spdx.json
cosign sign ghcr.io/org/app@${IMAGE_DIGEST}
```

## Bad Pattern

```bash
docker build -t app:latest .
docker push app:latest
```

with no scan, digest, SBOM, or signature.

## LLM Mistake Checklist

- [ ] Final image is scanned
- [ ] Release image has a digest
- [ ] SBOM is generated for release images
- [ ] Signing or provenance is included when production supply-chain controls are requested
- [ ] Exceptions have owner, reason, and expiry

## Verification Commands

```bash
trivy image IMAGE
grype IMAGE
syft IMAGE -o table
cosign verify IMAGE
```

