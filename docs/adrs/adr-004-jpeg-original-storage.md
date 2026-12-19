# ADR-004: JPEG-Only Ingestion and Immutable Original Storage (v1)

- **Status:** Accepted
- **Date:** 2026-12-19

## Context

Real-world smartphone photos come in multiple formats (JPEG, HEIC, WebP, PNG), often contain EXIF orientation flags and GPS metadata, and can be truncated or misnamed during transfer. For v1, the initial capture workflow uses camera JPEGs transferred from a Samsung S25 (Android) via Google Drive.

## Decision

For v1 photo ingestion:

1. **Accept JPEG only:** Validate file content rather than filename extensions using JPEG magic bytes (`FF D8 FF`) followed by a full JPEG decode check confirming valid dimensions (`width > 0`, `height > 0`).
2. **Store untouched originals:** Copy validated JPEGs byte-for-byte into application-managed storage as immutable originals.
3. **Preserve orientation in metadata:** Extract EXIF orientation and image dimensions during ingestion and store them as metadata rather than physically rotating or re-encoding the original JPEG.

## Alternatives Considered

- **Support HEIC/PNG/WebP in v1:** Increases native decoder/dependency complexity before the core ingestion pipeline is proven. Deferred to a later version.
- **Re-encode and auto-orient into WebP, discarding originals:** Avoids EXIF orientation handling downstream and reduces file size, but is lossy and destroys the unmodified source file needed for future derived pipelines (e.g., high-quality background removal or color normalization).
- **Reference original file paths without copying:** Saves disk space, but breaks the closet whenever source files are moved, renamed, or deleted.

## Consequences / Trade-offs

- **Lossless source of truth:** Original quality is preserved so derived formats (thumbnails, WebP, background-removed images) can always be regenerated later.
- **Higher disk usage:** Keeping full-resolution smartphone JPEGs uses more storage than resized/compressed derivatives.
- **Downstream orientation responsibility:** Future UI, thumbnailing, and computer-vision pipelines must read and apply the stored `exif_orientation` metadata.
- **Corrupted/truncated file detection:** Full decoding reliably catches truncated transfers that magic-byte checks alone would miss, at the cost of extra CPU time per ingested photo.
- **Known Risk (Privacy / Security):** Original smartphone JPEGs retain embedded EXIF metadata, including **GPS coordinates** (such as home location). This is accepted for single-user local v1 storage only. **EXIF/GPS stripping (or serving sanitized derivatives) is mandatory before any cloud sync, public sharing, or multi-user feature.**
