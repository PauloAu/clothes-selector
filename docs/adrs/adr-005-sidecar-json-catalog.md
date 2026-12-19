# ADR-005: Sidecar JSON Files for Phase 1 Metadata Catalog

- **Status:** Accepted
- **Date:** 2026-12-19

## Context

`REQ-01` requires persisting untouched original JPEGs and structured photo metadata behind the Application `PhotoStorage` and `PhotoCatalog` ports, without exposing storage details to the user or core layers.

## Decision

Implement the Phase 1 Infrastructure persistence adapters using **one sidecar `.json` file per photo**, stored alongside the JPEG using **content-addressed filenames** (`<content_hash>.jpg` and `<content_hash>.json`) inside application-managed storage.

## Rationale

- **Limited write scope and blast radius:** Avoids rewriting a single monolithic JSON file on every ingestion; a write issue affects only one item rather than the entire catalog.
- **Self-contained records:** Each photo and its metadata live side by side and remain easy to inspect without external database setup.
- **`O(1)` duplicate detection:** Content-addressed naming (`<content_hash>.jpg` and `<content_hash>.json`) allows exact-duplicate checks via direct file existence instead of scanning every `.json` file.
- **Avoids premature database complexity:** Defers relational schema design and migration tooling until richer garment-attribute querying is actually required.

## Alternatives Considered

- **Single central `catalog.json`:** Requires reading and rewriting the entire catalog file on each write, increasing contention risk and corruption blast radius.
- **SQLite database:** Provides strong ACID transactions and SQL querying, but introduces schema and migration overhead before clothing attributes and outfit-recommendation queries exist. Can replace this adapter later behind the `PhotoCatalog` port.

## Consequences / Trade-offs

- **Simple Phase 1 implementation:** No database engine or migrations required, with fast `O(1)` duplicate checks.
- **Two-file write consistency:** Because `.jpg` and `.json` are separate files, ingestion must use safe write ordering and atomic rename (write `.jpg` first, then atomically write `.json`) so a mid-ingestion crash does not leave a corrupt catalog entry or an unnoticed orphan file.
- **Query scaling:** Multi-attribute searches in later phases (e.g., filtering by color, fabric, or formality) would require scanning all sidecar `.json` files. When that need arises, swap the `PhotoCatalog` adapter to SQLite without modifying the Domain or Application layers.
