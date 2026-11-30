# Crosma Client — Woods Studio development repository

> **Migration status (30 November 2026):** Repository setup and original documentation import are underway. The complete Android source tree and release binaries **have not yet been imported**. Do not treat this repository as a complete, reproducible build or as a published 0.9.9 release.

Crosma Client is an Android-based Minecraft Bedrock client/launcher project. This repository is being established as a maintainable development home from the original [Crosma project Drive](https://drive.google.com/drive/folders/144LDSXYofX1J8KfvTr5s6W1wEDQIXUfr).

## Where things belong

| Path | Purpose |
| --- | --- |
| `docs/decisions/` | Project requirements and decisions to preserve |
| `docs/handoffs/` | Earlier technical handoffs and migration notes |
| `docs/research/` | Investigation and technical findings |
| `docs/releases/` | Release notes and documented changes |
| `docs/history/` | Historical notes, not necessarily current |
| `docs/MIGRATION.md` | Source archive status and outstanding import work |
| `docs/DRIVE_INVENTORY.md` | Original Drive collection pointers |

The **newest full source archive found** was `CrosmaClient-0.9.9-full-source.zip`; the same Drive also contains the 0.9.9 incremental update and APK. Previous versions, APKs and original archives remain on Drive pending a full verified migration.

## Preserve during improvements

- Google Play integration, legitimate validation and purchase/licensing checks, and Xbox/Microsoft account features as documented in the original project decisions.
- User data and safe migration paths; never publish account databases, tokens or private worlds.
- Required third-party licence notices and source attribution.
- Existing functionality until changes are planned and tested.

## Work still required

1. Review the full source archive for credentials, bundled third-party code and generated artifacts.
2. Import the clean, reproducible Android source tree, build configuration, resources and scripts without checking in secrets.
3. Review upstream licences and binary distribution rights.
4. Fix/adapt inherited Android workflows before enabling automatic public release workflows.
5. Run actual builds, tests and on-device validation; distinguish tested functionality from design notes.

See [migration notes](docs/MIGRATION.md) and the [Drive inventory](docs/DRIVE_INVENTORY.md).

## Licensing

The repository contains an existing Woods Studio `LICENSE`. The original archive also includes upstream licence and notice files. **Do not remove upstream notices** or assume the repository-level licence alone covers all third-party code and binaries.
