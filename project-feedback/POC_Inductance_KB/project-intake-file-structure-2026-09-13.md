# POC Inductance Keyboard Project Intake file-structure feedback

Date: 2026-09-13
Project ID: `POC_Inductance_KB`
Integration repository: `C:\Project\POC_Inductance_KB`
ProjectSchema baseline: v0.0
Feedback status: accepted into ProjectSchema v0.1; partially validated by the active project intake and first archival batch

Note: this record was originally captured during a read-only review of the replaced induction keyboard workspace. The active follow-up project is `POC_Inductance_KB`; do not use the replaced workspace as a ProjectSchema adoption target.

## Problem observed

This project started with a typical incomplete intake package: a short correspondence note, a customer proposal, an image, vendor datasheets, password-protected vendor material, Altium schematic/PCB sources, pin-mux material, manufacturing guidance, and both archive packages and expanded directories.

ProjectSchema v0.0 provides sound general rules for inventory, canonical documentation, artifact boundaries, conservative migration and verification. However, the following intake-stage decisions remain ambiguous:

1. The absolute project root is not a mandatory recorded field before audit or file movement. In this case, an empty similarly named workspace was initially mistaken for the replaced induction keyboard workspace; the erroneous changes were fully rolled back.
2. Original supplied documents are not explicitly separated from project-authored canonical documents.
3. Vendor EVB hardware files can plausibly be classified as vendor material, hardware truth, or artifacts.
4. Email exports and short correspondence notes have no standard intake location.
5. An archive and its expanded directory can coexist without a rule identifying the delivery original, working copy and canonical copy.
6. Document readability states such as protected, partial, corrupt and unsupported are not part of the required inventory.
7. Confidentiality and Git eligibility are not required before files are placed under the repository root.

## Existing guidance that worked

- Keep the repository root as an entry point rather than a general storage area.
- Inventory and classify before moving files.
- Preserve active source paths until they are validated.
- Keep canonical project documents under `docs/`.
- Treat large packages, releases and vendor downloads as artifacts with an index and checksum.
- Move conservatively and verify counts, sizes, checksums, links and readability afterward.
- Keep ProjectSchema free of project assets; record only rules, decisions and integration results here.

## Proposed Project Intake file structure

The following folders should be optional and created only when corresponding material exists:

```text
project-root/
|-- README.md
|-- PROJECT.md
|-- docs/
|   |-- index.md
|   |-- source/
|   |   |-- correspondence/
|   |   |-- customer/
|   |   |-- vendor/<vendor>/<part>/
|   |   `-- hardware/<board>/
|   |-- project/
|   |-- requirements/
|   |-- architecture/
|   |-- hardware/
|   |-- firmware/
|   |-- manufacturing/
|   `-- verification/
`-- artifacts-index/
```

`docs/source/` preserves supplied evidence. The other `docs/` categories contain project-authored, canonical interpretations and specifications. A source document may support several canonical documents, but should not be duplicated across categories.

## Classification precedence

Classify incoming files first by source and ownership, then by subject:

| Incoming material | Proposed location or handling |
| --- | --- |
| Customer proposal, requirement or drawing | `docs/source/customer/` |
| Vendor datasheet, application note or EVB reference | `docs/source/vendor/<vendor>/<part>/` |
| Project-specific POC schematic, PCB or hardware source | `docs/source/hardware/<board>/` until ownership and canonical status are confirmed |
| Email export, mail attachment context or short correspondence note | `docs/source/correspondence/` |
| Project-authored requirement, architecture, hardware, firmware, manufacturing or verification document | The matching canonical `docs/` category |
| Large, binary, redistributability-restricted or unsuitable-for-Git package | External/local artifact storage plus `artifacts-index/` record |

Vendor EVB files should remain vendor source evidence unless the project formally adopts and controls them as its own hardware baseline.

## Minimum intake metadata

Each incoming item should record:

- original name and current path;
- file type, source/owner, version and date when known;
- SHA-256 checksum;
- readability: `readable`, `partial`, `protected`, `corrupt`, or `unsupported`;
- confidentiality and redistribution constraints;
- Git eligibility;
- canonical role: `source evidence`, `working copy`, `canonical`, `superseded`, or `artifact`;
- archive/expanded relationship when applicable.

## Archive and expanded-directory rule

When both a delivery archive and an expanded directory exist:

1. inventory both before moving either;
2. compare file names, sizes and archive CRC or extracted hashes where available;
3. record missing, extra or changed files;
4. retain the delivery archive only when provenance, reproducibility or contractual delivery requires it;
5. put a retained non-Git package in artifact storage and index it;
6. identify one working or canonical copy;
7. do not delete either representation without owner approval.

## Proposed compact Project Intake workflow

Add a short Project Intake stage before the current audit and remediation flow:

1. Confirm and record the absolute project root.
2. Inventory every supplied file and directory before creating or moving project content.
3. Classify supplied evidence separately from project-authored canonical documents.
4. Record readability, confidentiality, Git eligibility and archive relationships.
5. Prepare a source-to-destination move map for review.
6. Perform conservative, recoverable moves.
7. Verify file counts, byte totals, checksums, document readability and links.
8. Update `docs/index.md`, `PROJECT.md` and artifact indexes with the resulting ownership and locations.

If the selected root is empty, lacks expected intake files, or is only a similarly named workspace, stop before mutation and confirm the root against the recorded integration repository.

## Validation status

This proposal originated from a read-only inventory of the replaced induction keyboard workspace and comparison with ProjectSchema v0.0. The active `POC_Inductance_KB` project subsequently completed initial intake, checksum recording, source-evidence/canonical/artifact separation and a first formal archival batch. Those results validate the core intake guidance and supported its acceptance into ProjectSchema v0.1.

Validation remains partial: the active project still requires a complete audit and v0.2 `PROJECT-FILE.md` verification. Final exceptions and verification results should be recorded when those activities are complete.

This feedback contains no customer, vendor or product asset from the induction keyboard project.
