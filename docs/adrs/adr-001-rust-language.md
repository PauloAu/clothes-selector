# ADR-001: Use Rust as the Implementation Language

- **Status:** Accepted
- **Date:** 2026-12-19

## Context

The clothes-selector application needs to process and validate user-provided images, maintain reliable domain rules around closet metadata and ingestion, enforce strict separation between core logic and I/O adapters, and ship cleanly as a local CLI tool with the option to add an HTTP API later.

## Decision

Use **Rust** as the primary implementation language for the application.

## Rationale

- **Native performance:** Run fast natively without runtime overhead.
- **Simple distribution:** Compiles to a single self-contained binary with zero interpreter or runtime dependencies.

## Alternatives Considered

- **Python:** Rich ML and computer-vision ecosystem, but weaker static guarantees, heavier runtime/environment packaging.
- **TypeScript / Node.js:** Convenient for web tooling, but adds a JS runtime dependency and weaker runtime-free guarantees around domain modeling and binary processing.

## Consequences / Trade-offs

- **Higher upfront design effort:** Strict ownership, borrowing, and type rules require more careful design upfront than garbage-collected languages.
- **Smaller native ML/computer-vision ecosystem:** Pure-Rust options for vision classification and recommendation models are less mature than Python's ecosystem. Future classification or recommendation features will likely integrate with external Vision/LLM APIs, ONNX Runtime, or a dedicated inference service behind an Application port.
