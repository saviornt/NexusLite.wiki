# NexusLite Threat Model (v0.1)

## Scope

- Assets: user data (documents), keys and passwords, WASP manifest/segments, logs, config.
- Actors: user/admin, local attacker on host, malicious dependency, CI actor, filesystem adversary.
- Trust boundaries: CLI/API ↔ engine ↔ filesystem; human TTY vs non-interactive env; dependency supply chain.

## Assumptions

- Single-process embedded DB on a trusted OS user account.
- No network exposure; all I/O is local files.
- Users can opt-in to PBE encryption and signature verification.

## Key risks and mitigations

- Credential exposure: masked TTY prompts; env-only for non-interactive; redact secrets in logs.
- Tampered DB/WASP: optional signature verification with policy and override; snapshot embeds index descriptors.
- Data-at-rest: PBE AES-256-GCM with Argon2id; authenticated encryption; header format versioned.
- Supply chain: CI runs audit/deny; Dependabot weekly; forbid unsafe; clippy pedantic; license and source policies.
- Logging: logs written next to DB; paths sanitized; secret redaction enforced.

## Out of scope (for now)

- Multi-tenant isolation; remote protocol; hardware enclave; formal crypto proofs.

## Validation

- Tests cover PBE open/restore, tamper detection, and CLI flows; CI enforces lint/security checks.

## Future

- Migrate all lazy statics to std LazyLock (done in core/test paths); extend to any remaining modules.
- Add file permissions hardening on Unix/Windows; explicit secure wipe for temp material; structured logs.

# Security Policy

This project follows a security-first approach for code, dependencies, and release processes.

## Reporting a Vulnerability

If you discover a security vulnerability, please open a private issue or contact the maintainer directly. Avoid including sensitive details in public issues.

## Supply Chain and Code Hygiene

- Dependencies:
  - Use `cargo audit` and `cargo deny` in CI to fail on vulnerable, yanked, or unlicensed crates.
  - Prefer minimal, pinned dependency sets; avoid unnecessary transitive crates.
- Compiler and lints:
  - Build with warnings denied in CI and enable Clippy pedantic/nursery where possible.
  - Forbid `unsafe` in the crate (or gate behind a feature if absolutely required).
- Secrets and configs:
  - Do not store secrets in config files. Prefer environment variables and ensure logs redact secret-like keys.
- Reproducibility:
  - Keep lockfile committed. Avoid network access in build scripts.

## Cryptography

- ECC P-256 for encryption and signatures; Argon2id for password hashing.
- PBE (Argon2id → AES-256-GCM) for DB files, with TTY prompts masked.
- Future: hybrid PQC under feature flags.

## Hardening Roadmap

- CI: `cargo audit`, `cargo deny`, Clippy pedantic/nursery, rustfmt check.
- Forbid `unsafe` (crate-level) or gate behind feature.
- Document threat model and attack surface at a high level.

# Coding Standards


### Export redaction

Mask sensitive fields while exporting:

```powershell
nexuslite export mycoll out.ndjson --redact password,token,ssn
```

### Cryptography commands

Key generation, sign/verify, and file encryption/decryption are available:

```powershell
# Generate a P-256 keypair (PEM files)
nexuslite crypto-keygen --out-priv priv.pem --out-pub pub.pem

# Sign and verify
nexuslite crypto-sign priv.pem input.bin --out-sig sig.der
nexuslite crypto-verify pub.pem input.bin sig.der

# Encrypt/decrypt files (ECDH P-256 + AES-256-GCM)
nexuslite crypto-encrypt pub.pem input.db output.enc
nexuslite crypto-decrypt priv.pem output.enc output.dec

# Encrypted DB checkpoint and restore
nexuslite checkpoint-encrypted mydb.db pub.pem mydb.enc
nexuslite restore-encrypted mydb.db priv.pem mydb.enc
```

## Post-Quantum Cryptography (PQC) roadmap and alignment

NexusLite uses modern ECC (P-256) today for file encryption (via ECDH+HKDF→AES-256-GCM) and ECDSA for signatures. To prepare for PQC:

- Target KEMs: ML-KEM (Kyber) families for hybrid key exchange. Plan: a hybrid ECDH(P-256)+ML-KEM shared secret, HKDF to AES-256-GCM keys.
- Target signatures: SPHINCS+ for long-lived artifact signatures, with optional Ed25519/P-256 fallback during transition.
- Feature flags: `crypto-pqc` to opt-in; hybrid mode default when enabled. Pure-PQC mode is an experimental build.
- Artifacts in scope: encrypted checkpoints, `.db`/`.wasp` at-rest encryption, and `.db.sig`/`.wasp.sig` alongside.
- Validation: interop tests using `pqcrypto-mlkem` and `pqcrypto-sphincsplus` vectors; round-trips and tamper tests.
- Timeline: stage 1 (API stubs and feature-flagged builds), stage 2 (hybrid encryption for checkpoints), stage 3 (optional at-rest PQC), stage 4 (PQC signatures for release artifacts).

Security posture alignment

- Hard-fail vs warn policy for signature checks is configurable (`open-db --verify-sig [--sig-warn]`).
- PBE flow: on open, if `.db`/`.wasp` are PBE-wrapped, NexusLite requires `NEXUSLITE_USERNAME` and `NEXUSLITE_PASSWORD` to decrypt before opening.
- Config secrets hygiene: doctor/info avoid printing credential-like values; prefer environment variables.