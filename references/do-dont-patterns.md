# Do and Do Not Patterns

## Do

- Use explicit base image versions.
- Use multi-stage builds when build and runtime dependencies differ.
- Use BuildKit secrets for private package access.
- Run production containers as non-root.
- Keep `.dockerignore` strict.
- Honor lockfiles and deterministic install modes.
- Scan the final image.
- Promote production images by digest.
- Document any privilege or mutability tradeoff.

## Do Not

- Do not put secrets in `ARG`, `ENV`, labels, or copied files.
- Do not rely on deleting secrets in later layers.
- Do not use `latest` for production base or deployment images.
- Do not copy the whole repository before dependency install unless context is controlled.
- Do not ship compilers, package managers, and test files in runtime unless justified.
- Do not claim supply-chain security without scan/SBOM/signing/provenance evidence.

