# ADR-003: Command-and-Arguments CLI as the Phase 1 Driving Adapter

- **Status:** Accepted
- **Date:** 2026-12-19

## Context

Phase 1 focuses on ingesting photos from local files or directories into managed storage before any mobile, web, or remote client exists. The initial interface must remain compatible with future interfaces without introducing unnecessary operational complexity.

## Decision

Implement Phase 1 as a **command-and-arguments CLI** (e.g., `closet ingest <path>`) that invokes Application use cases **in-process** through the Composition layer.

## Alternatives Considered

- **Local HTTP API daemon + CLI client:** Running a background server and having the CLI send HTTP requests adds premature networking, port management, process lifecycle, multipart upload serialization, and cross-process error handling complexity with no Phase 1 product benefit.
- **Interactive menu/TUI CLI:** Better suited for human-in-the-loop review workflows (e.g., confirming future classification tags), but less scriptable, harder to test automatically, and slower for batch path ingestion than command-and-arguments invocation.

## Consequences / Trade-offs

- **Simple execution and testing:** Single compiled binary, zero servers to manage, deterministic exit codes, and straightforward automated integration testing.
- **Future compatibility preserved:** Because Application use cases do not depend on CLI arguments or local paths (per [ADR-002](./adr-002-clean-architecture.md)), an HTTP API driving adapter can be added later calling the same use cases.
- **No remote/direct-phone upload in Phase 1:** Photos must first be accessible on the local machine (e.g., downloaded via Google Drive).
