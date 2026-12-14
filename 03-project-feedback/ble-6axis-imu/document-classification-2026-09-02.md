# BLE 6-Axis IMU document-classification feedback

Date: 2026-09-02
Project ID: `ble_6axis_imu`
Integration repository: `C:\Project\BLE-6axis-Imu`
ProjectSchema baseline: v0.0
Feedback status: accepted into ProjectSchema v0.1

## Problem observed

The project accumulated a root-level `product/` directory containing mixed PCBA pin definitions, wiring, dated action records, meeting notes and repeatable regression tests. At the same time, `docs/product/`, `docs/project/` and `docs/protocol/` already existed. The same word, `product`, therefore represented both a document location and a broad subject label, making canonical ownership unclear. A stale wiring document also continued to advertise CS=P1.06 after the implemented pin had moved to P1.09.

## Classification adopted and validated

The repository root is treated as an entry point rather than a general document store. Canonical documents are classified by the contract they own:

| Path | Responsibility |
| --- | --- |
| `docs/product/` | User-visible requirements, use cases and feature behavior |
| `docs/architecture/` | Cross-component system design and state machines |
| `docs/hardware/` | PCBA, pin assignment, wiring, power and electrical truth |
| `docs/protocol/` | Versioned wire contracts, commands, frames and compatibility |
| `docs/verification/` | Repeatable procedures, acceptance criteria and regression patterns |
| `docs/project/` | Delivery, migration, decisions and project governance |
| `docs/engineering-notes/` | Dated investigation, action records and superseded history |

When a document crosses categories, it is placed according to the contract it owns rather than the team that created it or the component it mentions. Each subject has one canonical document. Superseded material is retained only when it has engineering value, is visibly marked historical, and links to the replacement.

## Migration result

- Root `product/` content was classified into hardware, architecture, verification and engineering-note locations.
- The BLE pairing state-machine design moved from `docs/project/` to `docs/architecture/` because it spans device behavior, firmware, bonding, advertising and the PC host.
- PCBA and pin-definition files moved to `docs/hardware/`.
- Repeatable firmware test patterns moved to `docs/verification/`.
- Dated action and meeting records moved to `docs/engineering-notes/`.
- The former CS=P1.06 wiring plan was retained as a superseded engineering note; the canonical hardware wiring now records CS=P1.09.
- `PROJECT.md` now defines directory responsibilities and requires `docs/index.md` updates when canonical documents move.

## Accepted reusable ProjectSchema guidance

ProjectSchema v0.1 adopted guidance that distinguishes product requirements from the broad phrase “product-related files,” recommends `docs/architecture/` and `docs/verification/` as first-class categories when applicable, and states that classification follows the owned contract:

1. product: what the product must do;
2. architecture: how responsibilities and states span components;
3. hardware: electrical and physical truth;
4. protocol: what crosses an interface;
5. verification: how compliance is repeatedly demonstrated;
6. project: how the work is governed and delivered;
7. engineering notes: dated evidence and history.

This feedback records a validated project integration result; it does not store any BLE 6-Axis IMU project asset in ProjectSchema.

## ProjectSchema impact

This feedback is incorporated into `ProjectSchema-v0.1.md` and retained in `ProjectSchema-v0.2.md` through the document responsibility, canonical ownership and engineering-history guidance.
