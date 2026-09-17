# POC Inductance Keyboard PROJECT-FILE.md feedback

Date: 2026-09-17
Project ID: `POC_Inductance_KB`
Feedback status: accepted into ProjectSchema v0.2

## Problem observed

After OM6627 vendor material was classified according to ProjectSchema, files became easier to govern but harder for humans to remember. Datasheets, development board files, manuals, tool notes, original archive packages and extracted documents can be distributed across `docs/source/`, canonical `docs/`, `artifacts-index/` and ignored artifact storage.

The folder structure is correct for governance, but day-to-day users still need a direct, memorable entry point for frequently opened files.

## Accepted guidance

Each project should maintain a root-level `PROJECT-FILE.md` as a human-facing file index.

Minimum columns:

1. File or entry name.
2. One-line purpose or content title.
3. Project-relative clickable link.

Optional columns:

1. Source.
2. Version.
3. Date.
4. Status.
5. Checksum or artifact storage note.

`PROJECT-FILE.md` should prioritize specifications, datasheets, manuals, development board documents, tool instructions, important archive packages and other frequently used entry points. It should not mechanically list all source code files.

## Vendor archive guidance

When vendor delivery includes both archive packages and extracted contents:

1. Preserve the original archive for provenance and checksum verification.
2. Store non-Git archives in artifact storage, ignored `local-artifacts/` or a Project Owner approved location.
3. File extracted documents by type under ProjectSchema locations.
4. Add both important extracted documents and retained archive entries to `PROJECT-FILE.md`.

## ProjectSchema impact

This feedback is incorporated into `ProjectSchema-v0.2.md`, `templates/project-file.md`, `templates/project-intake-checklist.md` and `schema-sync/ProjectSchema-v0.2-sync-notice.md`.
