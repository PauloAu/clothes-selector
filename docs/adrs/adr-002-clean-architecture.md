# ADR-002: Clean Architecture with Four Layers in Idiomatic Rust

- **Status:** Accepted
- **Date:** 2026-12-19

## Context

The application starts with a local CLI adapter for photo ingestion, but is expected to evolve with additional driving adapters (such as an HTTP API for mobile/web usage) and swappable infrastructure backends (local filesystem today, potentially SQLite or object storage later). Without explicit boundaries, CLI parsing, filesystem paths, and image decoding concerns leak into core business logic.

## Decision

Adopt a **four-layer Clean Architecture** implemented in **idiomatic Rust** (structured as Cargo workspace crates/modules with strictly inward dependencies):

1. **Domain**
   - Pure entities, value objects (e.g., `PhotoId`, `ContentHash`, `ImageDimensions`, `ExifOrientation`, `Photo`), domain rules, and domain errors.
   - Zero dependencies on outer layers, frameworks, or I/O.
2. **Application**
   - Use cases (e.g., `IngestPhoto`, `IngestDirectory`), input/output command and report types, and **port traits** (e.g., `PhotoStorage`, `PhotoCatalog`, `ImageInspector`).
   - Depends only on **Domain**.
   - Decoupled from local filesystem paths: use cases accept streams/bytes and metadata so the CLI and future HTTP API invoke the exact same use cases.
3. **Infrastructure**
   - Driven adapters implementing Application ports (e.g., local filesystem storage, JPEG decoder/EXIF parser, catalog persistence).
   - Driving adapters invoking Application use cases (CLI in Phase 1; HTTP API in a future phase).
   - Depends on **Application** and **Domain**.
4. **Composition**
   - Binary entry point (`main`) responsible solely for wiring concrete Infrastructure adapters into Application use cases and running the selected driving adapter.

## Idiomatic Rust Guidelines

- **Traits only at real boundaries:** Define traits for I/O or swappable external dependencies (ports), not around pure domain logic, helpers, or single-implementation validators.
- **Prefer static dispatch:** Use generics (`struct IngestPhoto<S: PhotoStorage>`) by default; introduce `dyn Trait` / `Arc<dyn Trait>` only when genuine runtime polymorphism is needed.
- **Model with types and `Result`:** Express domain invariants, states, and failure modes using structs, newtypes, enums, and `Result<T, E>` instead of OOP inheritance hierarchies or exceptions.
- **Avoid redundant DTO mapping:** Do not create identical pass-through structs across layers when reusing the Domain/Application type preserves boundary cleanliness.

## Alternatives Considered

- **Textbook OOP Clean Architecture port:** Wrapping every class in an interface, routing everything through `Arc<dyn Trait>`, and copying identical data between multiple DTO layers adds boilerplate and friction with Rust's ownership model without improving modularity.

## Consequences / Trade-offs

- **Clear long-term extensibility:** Adding an HTTP API or changing storage backends requires implementing/wiring adapters without rewriting Domain or Application logic.
- **Compiler-verified boundaries:** Separating layers via workspace crates enforces dependency direction at build time.
- **Moderate boilerplate:** Defining ports, concrete adapters, and composition wiring adds modest upfront structure, which is kept minimal by the idiomatic Rust guidelines above.
