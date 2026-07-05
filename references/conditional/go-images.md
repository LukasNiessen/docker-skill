# Go Images

Use this reference for Go, static binaries, CGO, scratch, and distroless Go images.

## Baseline

- use a builder image for compilation
- copy only the binary and required runtime files
- understand CGO requirements before choosing scratch
- include CA certificates when outbound TLS is needed
- run as non-root where the base image supports it

## Pattern

```dockerfile
FROM golang:1.23-bookworm AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/app /app
USER 65532:65532
ENTRYPOINT ["/app"]
```

## LLM Mistakes

- using `scratch` while the binary needs CA certs, tzdata, or CGO libraries
- copying source into runtime
- no `go.sum`
- building without module download caching

