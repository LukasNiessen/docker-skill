# Alpine, Debian Slim, Distroless, and Scratch

Use this reference when choosing an image family or debugging libc/package behavior.

## Decision Guide

- Alpine: small, musl-based, good when dependencies are compatible.
- Debian/Ubuntu slim: larger, glibc-based, often smoother for native dependencies.
- Distroless: minimal runtime, good for production when debugging shell is not needed.
- Scratch: smallest, only for binaries that include everything they need.

## Common Tradeoffs

- Alpine can break wheels or native modules compiled for glibc.
- Distroless improves runtime surface but makes shell debugging unavailable.
- Scratch often needs CA certs, tzdata, passwd/group files, or static linking.
- Slim images still need cleanup and non-root hardening.

## LLM Mistakes

- choosing Alpine solely because it is small
- using scratch for CGO binaries
- using distroless while depending on shell entrypoints
- forgetting CA certificates for outbound HTTPS

