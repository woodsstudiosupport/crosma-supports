# Migration status and outstanding checks

**Snapshot date:** 2026-11-30

## Completed

- Inspected original Drive hierarchy and identified the newest full-source baseline (0.9.9).
- Inspected top-level archive paths and selected source metadata.
- Imported original decision/handoff/research documents and 0.9.6–0.9.9 release notes.
- Preserved the pre-existing repository LICENSE without modification.

## Not yet completed

- [ ] Import and verify the complete 0.9.9 source tree (currently still in Drive ZIP).
- [ ] Independently scan all source and historical archives for embedded keys, tokens, account records, personal data and insecure credentials.
- [ ] Determine which bundled dependencies are redistributable and require attribution, substitution, or exclusion.
- [ ] Preserve upstream `LICENSE`, `NOTICE` and third-party attribution from source tree.
- [ ] Decide treatment for duplicated historical APK overlays and binary dependencies (do not silently rewrite them).
- [ ] Clean and adapt inherited CI workflows; prevent unexpected public release actions.
- [ ] Build from a clean checkout.
- [ ] Run Android device tests and document actual test outcomes.

## Important concerns found

1. `app/curseforge-debug-apikey.bin` appears in the 0.9.9 ZIP. **Do not commit it**, and determine whether it represents a credential that needs revocation/rotation.
2. The source has numerous bundled native `.so` libraries, historical compiled DEX overlays and a vendor Discord SDK. Obtain redistribution/licensing clarity before publishing binaries on a public repository.
3. The archived `.github/workflows/android.yml` still contains LeviLauncher-specific names, references to existing secret variables and release/upload behavior. Do not enable it unreviewed.
4. The source archive has its own Apache-style upstream licence and notices; the pre-existing Woods Studio repository licence cannot override third-party licence obligations.
5. Older project documents cover contradictory/replaced launch designs. Prefer the most recent release notes for current claims and preserve earlier documents as historical records.

## Safe source import plan

- Import clean project source in a dedicated review branch/PR.
- Apply deny-list rules for credentials, personal data, APKs, signing keys, caches, generated files and large unreviewed SDK dependencies.
- Compare imported files against the extracted ZIP using hashes and publish the exclusions list.
- Preserve original files on Drive as an untouched backup.
- Only after a successful source audit consider a controlled build workflow and binary releases.

This document is a migration ledger, **not a statement that the repository is already fully migrated**.
