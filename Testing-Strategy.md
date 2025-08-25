### Telemetry and abuse resistance

You can tune observability and abuse resistance at runtime:

- Set slow query threshold (ms): `nexuslite telemetry-set-slow <ms>`
- Enable/disable audit logging: `nexuslite telemetry-set-audit <true|false>`
- Configure query log path and options: `nexuslite telemetry-set-query-log <path> [--slow-ms N] [--structured true|false]`
- Max results: global `nexuslite telemetry-set-max-global <N>`; per-collection `nexuslite telemetry-set-max-for <collection> <N>`
- Basic per-collection rate limiting (token bucket):
  - Configure: `nexuslite telemetry-rate-limit <collection> <capacity> <refill_per_sec>`
  - Remove: `nexuslite telemetry-rate-remove <collection>`

Programmatic API mirrors these via `nexus_lite::api::*` functions:

- `telemetry_set_db_name`, `telemetry_set_query_log`, `telemetry_set_audit_enabled`
- `telemetry_set_max_results_global`, `telemetry_set_max_results_for`
- `telemetry_configure_rate_limit`, `telemetry_remove_rate_limit`

### Encrypted open (PBE) and signature verification

If your `.db`/`.wasp` are password-based encrypted (PBE), NexusLite will decrypt on open.

- Interactive (TTY): prompts for username and a masked password

```powershell
# Prompts for Username and Password (masked) if DB is PBE-encrypted
nexuslite open-db .\\mydb.db
```

- Non-interactive (CI/scripts): provide credentials via environment variables

```powershell
$env:NEXUSLITE_USERNAME = 'alice'; $env:NEXUSLITE_PASSWORD = 's3cr3t'; nexuslite open-db .\\mydb.db
```

- Optional signature verification on open (default policy is config-driven; use --sig-warn to warn instead of fail)

```powershell
# Hard-fail on bad/missing signatures by default
nexuslite open-db .\\mydb.db --verify-sig --pubkey .\\pub.pem

# Warn-only
nexuslite open-db .\\mydb.db --verify-sig --pubkey .\\pub.pem --sig-warn
```

- Cache (TTL/LRU/LFU, metrics, sweeper): `tests/integration_tests/cache/mod_cache.rs`
- Collections CRUD + index create/drop: `tests/integration_tests/collection/mod_collection.rs`, `tests/integration_tests/database/mod_index.rs`
- Query (filters, projection, sort, pagination): `tests/integration_tests/query/mod_query.rs`
- Query extras: regex and timeout (enable with `--features regex`)
- Import/Export NDJSON/CSV and options: `tests/integration_tests/import/mod_import.rs`
- Import/Export BSON roundtrip: see import tests in `tests/integration_tests/import/`

Benchmark-only WAL example lives in `benchmarks/wal.rs`.

- WASP internals: CoW tree, segments, tiny WAL, checksum, torn-write: `tests/integration_tests/recovery/wasp/mod_wasp.rs`
- Snapshot/Checkpoint with index descriptors: `tests/integration_tests/database/mod_snapshot.rs`
- Paths, logging folders, DB/WASP files: `tests/integration_tests/database/mod_paths.rs`

Run core suite:

```powershell
cargo test -- --nocapture
```

Run with regex feature enabled for regex tests:

```powershell
cargo test --features regex -- --nocapture
```

### Interactive tests (manual)

Some tests require a real terminal to interact with prompts (for PBE-encrypted DB open). These tests are ignored by default and must be run explicitly from a terminal/PowerShell window (not an IDE’s test panel):

```powershell
# Open a separate terminal window and run the interactive suite
cargo test --test interactive -- --ignored --nocapture

# You will be prompted for credentials:
#   - Correct creds test: Username: admin, Password: password (should succeed)
#   - Incorrect creds test: a random username/password will be printed; enter those (should fail)
```

If stdin is not a TTY (e.g., when run under some IDE runners), the interactive tests will skip to avoid hanging.

### Test suites and cargo aliases

This repo uses three test suites:

- Integration tests: `tests/integration_tests/`
- Property tests: `tests/prop_tests/`
- Interactive tests (manual): `tests/interactive/` (ignored by default)

Convenience cargo aliases are defined in `.cargo/config.toml`:

- Unit tests (colocated in src via `#[cfg(test)]`):

```bash
cargo unit-tests
```

- Integration tests:

```bash
cargo integration-tests
```

- Property tests:

```bash
cargo prop-tests
```