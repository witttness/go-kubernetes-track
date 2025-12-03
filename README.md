# Go Kubernetes Track

A practical Go learning track aimed at experienced developers who want to
contribute to Kubernetes, OAuth2-Proxy, and related cloud-native OSS.

## Audience

This material targets developers who are already comfortable with:

- C# or JavaScript/TypeScript
- Docker and Kubernetes basics
- General distributed systems concepts

The goal is to move you from **Go beginner** to **intermediate with a
Kubernetes/OAuth2-Proxy focus**.

## Structure

The track is organized into phases:

1. **Foundations** – Go syntax, types, errors, value semantics
2. **Concurrency** – Goroutines, channels, context
3. **Testing & Tooling** – Tests, benchmarks, profiling, linting
4. **HTTP & IO** – `net/http`, JSON/YAML, streaming
5. **Kubernetes-Style Go** – Apimachinery, informers, controllers, CLI tools
6. **OSS & Capstone** – Reading big codebases, contributing PRs, capstone project

Each phase contains:

- A **phase README** with overview and goals
- **Lessons**, each with:
  - `README.md` explaining concepts and exercises
  - An `examples/` folder for sample Go code
- An **end-of-phase project** to solidify learning

## How to Use This Repo

1. Start with `phase1-foundations`, then progress in order.
2. For each lesson:
   - Read the lesson `README.md`
   - Implement the exercises in that lesson’s `examples/` folder
3. Complete the project for the phase before moving to the next one.
4. From Phase 5 onward, apply what you learn by browsing and contributing
   to real OSS (Kubernetes, OAuth2-Proxy, etc.).

## Requirements

- Go (latest stable)
- Git
- A code editor (VS Code, GoLand, etc.)
- Docker & Kubernetes (for later phases)

