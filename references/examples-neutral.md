# Neutral Examples

Some Docker patterns are context-dependent rather than universally good or bad.

## Alpine

Alpine can be excellent for small images, but musl libc can break native dependencies or introduce debugging cost. Use it when dependencies are compatible and the team understands the tradeoff.

## Digest Pinning

Digest pinning improves reproducibility, but it also freezes security updates. Use it with an update process rather than as a set-and-forget control.

## CPU Architecture Matrix

Multi-platform builds are useful for mixed fleets, but they add build time and cache complexity. Use buildx when deployment targets require it.

## Shell in Runtime

A shell can help operational debugging, but it increases runtime surface area. Prefer minimal runtime images for high-security production workloads and richer images for local/debug variants.

