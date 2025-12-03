# Capstone – Mini Ingress Controller

## Goal

Design and implement a small ingress controller that watches ingress resources and routes traffic accordingly.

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
