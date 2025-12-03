# Project – Mini OAuth2-Proxy

## Goal

Build a tiny reverse proxy that forwards requests to an upstream service and injects auth headers, with graceful shutdown.

## Requirements

- Use ideas and patterns from this phase.
- Place prototype code in this directory’s `examples/` folder.
- When the design stabilizes, consider promoting it to its own standalone repository.

## Suggested Structure

- `cmd/` for the CLI entrypoint (if applicable)
- `internal/` for internal packages
- `pkg/` for public packages (if you want others to depend on this)

## Exercises

1. Draft a minimal working version with hard-coded values.
2. Gradually add flags/configuration and tests.
3. Refactor toward the patterns you see in real OSS projects (Kubernetes, OAuth2-Proxy, etc.).
