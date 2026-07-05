# Registries

Use this reference for Docker Hub, GHCR, ECR, GAR, ACR, registry auth, retention, signing, scanning, and digest promotion.

## Baseline

- use least-privilege push/pull credentials
- prefer OIDC or short-lived registry auth in CI
- push immutable tags tied to commits/releases
- deploy production by digest
- set retention policies for temporary tags
- scan the final pushed image

## Good Pattern

```bash
docker buildx build --push -t ghcr.io/org/app:${GIT_SHA} .
docker buildx imagetools inspect ghcr.io/org/app:${GIT_SHA}
```

## LLM Mistakes

- using one long-lived registry password everywhere
- pushing only `latest`
- scanning before push but deploying a different image
- no retention policy for CI tags
- no registry namespace or visibility check

