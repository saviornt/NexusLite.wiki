## Database Architecture

```mermaid
flowchart TD
    A[User Data <br> <i>JSON Formatted</i>] --> C[Cache <br> <i>cache.rs</i>]
  B[Imported Data <br> <i>import module</i>] --> C
    C --> D[WASP <br> <i>wasp.rs</i>]
  D --> E[Document <br> <i>document module</i>] --> H[Exported Data <br> <i>export module</i>]
    E --> F[Collection <br> <i>collection.rs</i>] --> H
  F --> G[Database <br> <i>database module</i>] --> H
```

---

## Project Structure

The following is the current project structure, subject to change:

```text
NexusLite
├── src\
│   ├── api\
│   ├── bin\
│   ├── cache\
│   ├── cli\
│   ├── collection\
│   ├── crypto\
│   ├── database\
│   ├── document\
│   ├── export\
│   ├── import\
│   ├── query\
│   ├── recovery\
│   ├── utils\
│   └── lib.rs
├── tests\
│   ├── integration_tests\
│   │   ├── _support\
│   │   ├── api\
│   │   ├── cache\
│   │   ├── collection\
│   │   ├── crypto\
│   │   ├── database\
│   │   ├── document\
│   │   ├── export\
│   │   ├── import\
│   │   ├── query\
│   │   ├── recovery\
│   │   ├── utils\
│   │   ├── mod_lib.rs
│   │   └── mod.rs
│   ├── interactive\
│   ├── prop_tests\
│   │   ├── crypto\
│   │   ├── import\
│   │   ├── query\
│   │   ├── utils\
│   │   └── mod.rs
│   ├── all.rs
│   ├── integration_tests.rs
│   ├── interactive_tests.rs
│   └── prop_tests.rs
├── Cargo.lock
├── Cargo.toml
├── Project_Development.md
└── Project_Roadmap.md
```

---

## Modules

### API Module

- Purpose: Provides a Rust API abstraction for embedding into apps.
- Features:
  - Convenience helpers around core engine operations
  - Find/Count and Updates/Deletes: `find`, `count`, `update_many`, `update_one`, `delete_many`, `delete_one`
  - JSON helpers: `parse_filter_json`, `parse_update_json`
  - Import/Export helpers: `import`, `export`
  - Database/Collections management (FFI-friendly): `db_open`, `db_create_collection`, `db_list_collections`, `db_delete_collection`, `db_rename_collection`
  - Stable surface for embedding while internals evolve

### BIN Module

### Cache Module

- Purpose: In-memory cache with TTL-first plus LRU eviction to keep hot data fast.
- Features:
  - TTL expiration takes priority; lazy expiration on access
  - LRU sampling with configurable max_samples when no TTLs are expired
  - Eviction batching and guard to prevent thundering evictions
  - Background sweeper with configurable interval
  - Per-collection cache configuration and runtime tuning
  - Metrics: hits/misses, eviction counts, memory/latency stats

### CLI Module

- Purpose: Provides CLI support for developers and DB administration.
- Features:
  - Import/Export commands
  - Collection management: `ColCreate`, `ColDelete`, `ColList`, `ColRename`
  - Query commands: `QueryFind`, `QueryCount`, `QueryUpdate`, `QueryDelete`, plus single-doc `QueryUpdateOne`, `QueryDeleteOne`
  - Programmatic entrypoint `cli::run(engine, cmd)` returning reports

### Collection Module

- Purpose: Manage documents with a TTL-first + LRU cache and durable storage append.
- Features:
  - `new` and `new_with_config` to construct with cache capacity or config
  - `insert_document` writes to cache and appends Operation::Insert to storage
  - `find_document` reads from cache by ID
  - `update_document` upserts in cache and appends Operation::Update
  - `delete_document` evicts from cache and appends Operation::Delete
  - `get_all_documents` returns a snapshot Vec&lt;Document&gt; (clones; not streaming)
  - `cache_metrics` exposes cache metrics snapshot
  - Thread-safe via parking_lot::RwLock on storage

### Crypto Module

### Database Module

- Purpose: User-facing database wrapper around Engine with ergonomic helpers.
- Features:
  - `Database::new(name_or_path: Option<&str>)` to create the DB (and `.wasp`) if missing
  - `Database::open(name_or_path: &str)` to open an existing DB (errors `Database Not Found` if missing)
  - `Database::close(name_or_path: Option<&str>)` to close/unregister an open DB handle
  - Collection management: create/get/delete, `list_collection_names`, `rename_collection`
  - Document helpers: insert/update/delete
  - `checkpoint(&Path)` persists snapshot with index descriptors

### Document Module

- Purpose: BSON-backed document with metadata, IDs, and TTL for ephemeral records.
- Features:
  - UUID v4 `DocumentId` assigned on creation
  - `DocumentType` (Persistent or Ephemeral)
  - Metadata: created_at, updated_at, optional TTL
  - `set_ttl`, `get_ttl`, `is_expired` helpers
  - `update` updates data and bumps `updated_at`

### Export Module

- Purpose: Streaming export of collections to CSV, NDJSON, or BSON.
- Features:
  - CSV with optional headers and custom delimiter
  - NDJSON line-by-line output for large files
  - BSON length-prefixed streaming writer
  - Writes to temp file then atomically replaces destination (Windows-safe)
  - Returns ExportReport with written counts

### Import Module

- Purpose: Streaming data ingestion for CSV, NDJSON (JSON Lines), and BSON.
- Features:
  - Auto-detect format with explicit override
  - Per-format options: CSV (delimiter, headers, type inference), JSON (array_mode)
  - skip_errors with sidecar `.errors.jsonl` capturing failures
  - TTL mapping via `ttl_field` for ephemeral documents; persistent toggle
  - Progress logging and basic batching controls

### Query Module

- Purpose: Typed, injection-safe query and update engine.
- Features:
  - Filter DSL: $eq/$gt/$gte/$lt/$lte, $in/$nin, $exists, $and/$or/$not
  - Optional $regex (feature flag "regex") with pattern-length guard
  - Projection, multi-key stable sort, pagination (limit/skip)
  - Update ops: $set, $inc, $unset; UpdateReport/DeleteReport; single-ops `update_one`, `delete_one`
  - FindOptions has optional timeout_ms for best-effort cancellation

### Recovery Module

- Purpose: Default persistence engine using Write-Ahead Shadow-Paging (WASP).
- Features:
  - Copy-on-write page tree with checksums
  - Manifest with atomic pointer flip (double-buffered)
  - Tiny WAL integration for commit ordering
  - Immutable segment store with bloom filters
  - Background compaction and space reclaim (GC)
  - Snapshot/MVCC-friendly read path

### Types Module: types.rs

- Purpose: Shared core types for IDs, operations, and metadata.
- Features:
  - Strongly-typed DocumentId (UUID v4)
  - Operation enums for insert/update/delete
  - Reusable structs/enums for cache and storage coordination

### Utils Module

- Purpose: Miscellaneous utility functions and types.
- Features:
  - Commonly used data structures (e.g., Result, Error)
  - Helper functions for BSON serialization/deserialization
  - Type aliases for improved readability