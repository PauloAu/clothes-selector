# REQ-01: Photo Ingestion via CLI

- **Status:** Accepted
- **Date:** 2026-12-19

## Objective

Allow the user to ingest garment photos into application-managed storage by passing a single file path or a directory path through a command-and-arguments CLI.

## Functional Requirements

### 1. Inputs
- The user invokes the CLI with a target path pointing to either:
  - A **single file**, or
  - A **directory** (scanned at the **top level only**; non-recursive in v1).
- The source files on the user's filesystem must never be modified, moved, or deleted.

### 2. Format & Corruption Validation
- Validate actual file **content**, not just filename extension:
  - Accept valid JPEGs regardless of extension casing or spelling (e.g., `.jpg`, `.JPG`, `.jpeg`).
  - Reject non-JPEG files even if renamed to `.jpg`.
- Validation consists of two checks before storing:
  1. **Magic bytes check:** Confirm the file starts with the JPEG signature (`FF D8 FF`).
  2. **Full decode check:** Decode the JPEG payload completely and verify valid dimensions (`width > 0` and `height > 0`) to detect corrupted or truncated files.
- Invalid or corrupted files must be discarded (never copied or recorded as ingested).

### 3. Deduplication
- Compute a cryptographic content hash (e.g., SHA-256) over the raw file bytes.
- If an identical content hash already exists in managed storage/catalog (whether from a previous run or a duplicate file under a different name within the same batch), **do not store a second copy**; skip the duplicate and report it.

### 4. Storage & Metadata Persistence
- Valid, non-duplicate JPEGs are **copied byte-for-byte** (untouched) into application-managed storage.
- Do **not** physically rotate or re-encode the original JPEG.
- For each ingested photo, persist a metadata record containing:
  - `id` — unique identifier for the photo
  - `content_hash` — cryptographic hash of the raw bytes
  - `original_filename` — base filename from the source input
  - `width` — decoded image width in pixels
  - `height` — decoded image height in pixels
  - `exif_orientation` — EXIF orientation tag value extracted from the image (defaulting to `1` / normal when absent)
  - `ingested_at` — ingestion timestamp
  - `storage_ref` — reference/key locating the stored file inside managed storage
- *Implementation note:* The concrete persistence mechanism is an Infrastructure concern outside this requirement (see [ADR-005](../adrs/adr-005-sidecar-json-catalog.md) for the Phase 1 choice).

### 5. Error Handling & Reporting

| Scenario | Required Behavior |
|---|---|
| Target path does not exist or cannot be read | Fail fast with a clear error message and non-zero exit code. |
| Single file is non-JPEG or corrupted | Do not ingest; fail with a clear error message explaining why and non-zero exit code. |
| Single file is an exact duplicate | Do not create a duplicate; report clearly that the file was already ingested/skipped. |
| Directory contains subdirectories | Ignore subdirectories (top-level files only). |
| Directory contains non-JPEG or corrupted files | Skip those files without aborting valid files; include each rejected file and reason in the summary report. |
| Directory is empty (or contains no valid files) | Complete without crashing and display a clear message (e.g., `0 files ingested`). |
| Directory batch finishes | Print a summary report detailing counts/items for **ingested**, **skipped (duplicate)**, and **rejected (with reason)**. |

## Out of Scope / Known Limitations (v1)

- Non-JPEG formats (HEIC, PNG, WebP, RAW).
- Recursive scanning of subdirectories.
- Visual / near-duplicate detection (two different photos of the same garment).
- Stripping EXIF metadata (including GPS coordinates). See the privacy/security risk documented in [ADR-004](../adrs/adr-004-jpeg-original-storage.md).
- Automatic clothing classification, tagging, or background removal.
- Thumbnail generation or derived/resized image formats.
- Interactive CLI prompts or TUI menus.
- HTTP API or remote/mobile uploads.

## Related ADRs

- [ADR-001: Use Rust as the Implementation Language](../adrs/adr-001-rust-language.md)
- [ADR-002: Clean Architecture with Four Layers in Idiomatic Rust](../adrs/adr-002-clean-architecture.md)
- [ADR-003: Command-and-Arguments CLI as the Phase 1 Driving Adapter](../adrs/adr-003-cli-first-adapter.md)
- [ADR-004: JPEG-Only Ingestion and Immutable Original Storage (v1)](../adrs/adr-004-jpeg-original-storage.md)
- [ADR-005: Sidecar JSON Files for Phase 1 Metadata Catalog](../adrs/adr-005-sidecar-json-catalog.md)
