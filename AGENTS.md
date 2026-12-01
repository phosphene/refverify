---
uri: meta/agents/refverify
owner: platform-team
status: living
updated: 2026-12-01
---

# AGENTS.md — Refverify Repository

## Canonical Packaging & Release Pointers
- **Source of Truth:** This repository (`phosphene/refverify`) is the primary source repository for the Refverify citation verification and relational SQLite ledger engine.
- **Python Wheel Distribution Hub:** Public Python wheel distributions are hosted centrally in **`phosphene/phosphene-py-packages`** under `packages/phosphene-refverify`.
- **Release Ingestion Protocol:** When releasing a new version of Refverify:
  1. Cut an annotated git tag and release (`vX.Y.Z`) on `phosphene/refverify`.
  2. Sync source to `phosphene-py-packages/packages/phosphene-refverify/`.
  3. Ensure `packages.toml` and root `pyproject.toml` are updated.
  4. Tag `phosphene-py-packages` to trigger the unified wheel release.
