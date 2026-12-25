# Memland

[简体中文](README.zh-CN.md)

**Memland** is an S3-native, general-purpose vector, full-text, and hybrid retrieval engine written in Rust.

## Core Design Principles

- **Object Storage as the Sole Source of Truth**: Zero external transactional database or consensus cluster required by default. Per-namespace atomic commits use S3 conditional writes (`If-None-Match` / `If-Match`) over Copy-on-Write immutable Segments and versioned Manifests, with micro-batch S3 WAL durability and disposable local NVMe/RAM caches.
- **Custom Immutable Segment Format**: Self-contained binary Segments combining compact scalar column blocks, **IVF + RaBitQ** (~25× compression) + exact full-precision reranking (with flat-scan bypass for small segments), **RoaringBitmap** pre-filtering, and embedded **Tantivy** BM25 full-text indexes (with CJK tokenization).
- **General-Purpose Structured RPC / HTTP API**: Namespace-scoped `upsert`, `delete` (with optional OCC guard), `query`, single-snapshot 1-RTT `multi_query`, and zero-downtime additive attribute schemas—keeping the engine completely decoupled from application-specific domain schemas.

## License

Copyright 2026 Sanderhoff-alt.

This project is licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)** (`PolyForm-Noncommercial-1.0.0`).

- **Noncommercial use** (personal study, research, experimentation, hobby projects, educational/nonprofit/government use) is permitted free of charge under the terms of `LICENSE`.
- **Commercial use** requires a separate commercial license. Please contact the maintainer for commercial licensing inquiries.

> Required Notice: Copyright 2026 Sanderhoff-alt (https://github.com/Sanderhoff-alt/memland)
