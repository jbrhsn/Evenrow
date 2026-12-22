# Development plan: Evenrow

Built from [PRD](../PRD.md), [UI/UX](../uiux.md) (when the product has a UI) and [SPEC](../SPEC.md). Source code goes under `development/`. One file per phase; each phase holds units of work with dependencies, steps, tests and a verify command.

**How to work this plan:** take a unit from "Ready now", set it `in-progress`, implement it, run its Verify, tick its tests, set it `done`, run `check_plan.py --write`, commit as `U##: <title>`. Never start a unit whose dependencies aren't `done`. Requirement changes go PRD → UI/UX → SPEC → plan before code.

<!-- plan-status:start -->
**Progress:** 0/38 units done (0%)

### Ready now

- **U01** · Web app, checks and preview (phase 1)
- **U02** · Read one table from each database (phase 1)

### Status

#### Phase 1: Foundation and parity spike ([phase-01-ui-foundation.md](phase-01-ui-foundation.md))

| Unit | Title | Status | Depends on | Covers |
|---|---|---|---|---|
| U01 | Web app, checks and preview | todo | — | NFR-009 |
| U02 | Read one table from each database | todo | — | FR-002, FR-003 |
| U03 | Same value, same hash | todo | U02 | NFR-001 |
| U04 | Find the changed rows in a million | todo | U03 | NFR-001, NFR-005 |
| U05 | Tokens, shell and the even row | todo | U01 | NFR-007, SCR-03 |
| U06 | Sample data, demo routes and landing page | todo | U05 | FR-016, SCR-01 |

#### Phase 2: Core screens on sample data ([phase-02-core-screens.md](phase-02-core-screens.md))

| Unit | Title | Status | Depends on | Covers |
|---|---|---|---|---|
| U07 | Home page | todo | U06 | FR-015, SCR-03 |
| U08 | Run result | todo | U06 | FR-009, FR-010, FR-011, SCR-09 |
| U09 | Rows behind a total, and one row compared | todo | U08 | FR-012, FR-013, FR-016, SCR-10, SCR-11 |
| U10 | Connection screens | todo | U06 | FR-002, FR-003, FR-004, SCR-04, SCR-05 |
| U11 | New flow screens | todo | U06 | FR-005, FR-006, FR-007, FR-008, FR-014, SCR-06, SCR-07 |
| U12 | Flow history and login screens | todo | U06 | FR-001, FR-010, FR-017, SCR-02, SCR-08 |
| U13 | Five people try the demo | todo | U07, U09 | FR-016, NFR-007 |

#### Phase 3: Backend foundation ([phase-03-backend-foundation.md](phase-03-backend-foundation.md))

| Unit | Title | Status | Depends on | Covers |
|---|---|---|---|---|
| U14 | A service that deploys itself | todo | U02 | NFR-009 |
| U15 | Accounts and private data | todo | U12, U14 | FR-001, NFR-004 |
| U16 | SQL Server connection, encrypted | todo | U10, U15 | FR-002, FR-004, NFR-003, NFR-008 |
| U17 | Databricks connection | todo | U16 | FR-003, FR-004 |
| U18 | Browse tables and columns | todo | U17 | FR-002, FR-003 |

#### Phase 4: Make it real ([phase-04-make-it-real.md](phase-04-make-it-real.md))

| Unit | Title | Status | Depends on | Covers |
|---|---|---|---|---|
| U19 | Save and version flows | todo | U11, U18 | FR-005, FR-006, FR-007, FR-008, FR-014, NFR-008 |
| U20 | Rules become safe SQL | todo | U03, U19 | FR-007, FR-008, NFR-001, NFR-003 |
| U21 | Runs that never lie | todo | U19 | FR-010, NFR-002, NFR-008 |
| U22 | Compare rows with a total | todo | U20, U21 | FR-006, FR-008, FR-009, FR-011 |
| U23 | Compare row by row | todo | U04, U20, U21 | FR-005, FR-009, FR-011 |
| U24 | Real results and export | todo | U09, U22, U23 | FR-011, FR-012 |
| U25 | Drill through to real rows | todo | U22, U24 | FR-013 |
| U26 | Stored samples, if chosen | todo | U24 | FR-014, NFR-003 |
| U27 | Home, history and delete, for real | todo | U07, U22 | FR-015, FR-017 |

#### Phase 5: Harden and launch release 1 ([phase-05-harden-and-launch.md](phase-05-harden-and-launch.md))

| Unit | Title | Status | Depends on | Covers |
|---|---|---|---|---|
| U28 | Nightly proof on both databases | todo | U22, U23 | NFR-001 |
| U29 | Measure time and memory | todo | U23 | NFR-005 |
| U30 | Security review | todo | U25, U26 | FR-004, NFR-003, NFR-004 |
| U31 | Accessibility and phone pass | todo | U24, U25 | NFR-007 |
| U32 | Launch | todo | U13, U27, U28, U29, U30, U31 | FR-016, NFR-009 |

#### Phase 6: Release 2: unattended and shared limits ([phase-06-release-2.md](phase-06-release-2.md))

| Unit | Title | Status | Depends on | Covers |
|---|---|---|---|---|
| U33 | Plan limits | todo | U19, U21 | FR-020 |
| U34 | Choose how much history to keep | todo | U27, U33 | FR-018 |
| U35 | Schedules | todo | U33 | FR-019 |
| U36 | Service principals | todo | U16, U17 | FR-021, FR-022 |
| U37 | Email alerts | todo | U35 | FR-023 |
| U38 | Trends | todo | U27 | FR-024 |

### Dependency graph

```mermaid
flowchart LR
  subgraph P1["Phase 1: Foundation and parity spike"]
    U01["U01 · Web app, checks and preview"]
    U02["U02 · Read one table from each database"]
    U03["U03 · Same value, same hash"]
    U04["U04 · Find the changed rows in a million"]
    U05["U05 · Tokens, shell and the even row"]
    U06["U06 · Sample data, demo routes and landing page"]
  end
  subgraph P2["Phase 2: Core screens on sample data"]
    U07["U07 · Home page"]
    U08["U08 · Run result"]
    U09["U09 · Rows behind a total, and one row compared"]
    U10["U10 · Connection screens"]
    U11["U11 · New flow screens"]
    U12["U12 · Flow history and login screens"]
    U13["U13 · Five people try the demo"]
  end
  subgraph P3["Phase 3: Backend foundation"]
    U14["U14 · A service that deploys itself"]
    U15["U15 · Accounts and private data"]
    U16["U16 · SQL Server connection, encrypted"]
    U17["U17 · Databricks connection"]
    U18["U18 · Browse tables and columns"]
  end
  subgraph P4["Phase 4: Make it real"]
    U19["U19 · Save and version flows"]
    U20["U20 · Rules become safe SQL"]
    U21["U21 · Runs that never lie"]
    U22["U22 · Compare rows with a total"]
    U23["U23 · Compare row by row"]
    U24["U24 · Real results and export"]
    U25["U25 · Drill through to real rows"]
    U26["U26 · Stored samples, if chosen"]
    U27["U27 · Home, history and delete, for real"]
  end
  subgraph P5["Phase 5: Harden and launch release 1"]
    U28["U28 · Nightly proof on both databases"]
    U29["U29 · Measure time and memory"]
    U30["U30 · Security review"]
    U31["U31 · Accessibility and phone pass"]
    U32["U32 · Launch"]
  end
  subgraph P6["Phase 6: Release 2: unattended and shared limits"]
    U33["U33 · Plan limits"]
    U34["U34 · Choose how much history to keep"]
    U35["U35 · Schedules"]
    U36["U36 · Service principals"]
    U37["U37 · Email alerts"]
    U38["U38 · Trends"]
  end
  U02 --> U03
  U03 --> U04
  U01 --> U05
  U05 --> U06
  U06 --> U07
  U06 --> U08
  U08 --> U09
  U06 --> U10
  U06 --> U11
  U06 --> U12
  U07 --> U13
  U09 --> U13
  U02 --> U14
  U12 --> U15
  U14 --> U15
  U10 --> U16
  U15 --> U16
  U16 --> U17
  U17 --> U18
  U11 --> U19
  U18 --> U19
  U03 --> U20
  U19 --> U20
  U19 --> U21
  U20 --> U22
  U21 --> U22
  U04 --> U23
  U20 --> U23
  U21 --> U23
  U09 --> U24
  U22 --> U24
  U23 --> U24
  U22 --> U25
  U24 --> U25
  U24 --> U26
  U07 --> U27
  U22 --> U27
  U22 --> U28
  U23 --> U28
  U23 --> U29
  U25 --> U30
  U26 --> U30
  U24 --> U31
  U25 --> U31
  U13 --> U32
  U27 --> U32
  U28 --> U32
  U29 --> U32
  U30 --> U32
  U31 --> U32
  U19 --> U33
  U21 --> U33
  U27 --> U34
  U33 --> U34
  U33 --> U35
  U16 --> U36
  U17 --> U36
  U35 --> U37
  U27 --> U38
  classDef done fill:#dcfce7,stroke:#16a34a,color:#14532d
  classDef active fill:#fef9c3,stroke:#ca8a04,color:#713f12
  classDef blocked fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
  classDef dropped fill:#f3f4f6,stroke:#9ca3af,color:#6b7280,stroke-dasharray:4 3
```
<!-- plan-status:end -->

## Dates

At about 14 hours a week for learning and building. Release 1 is about 446 hours, or 32 weeks, which leaves roughly four weeks of slack before 31 August. Compare real hours with the estimates at the end of each phase and move the dates if they are wrong.

| Phase | Build | Learn | Target |
|---|---|---|---|
| [1. Foundation and parity spike](phase-01-ui-foundation.md) | 74 h | 48 h | 28 February 2027 |
| [2. Core screens on sample data](phase-02-core-screens.md) | 66 h | 13 h | 15 April 2027 |
| [3. Backend foundation](phase-03-backend-foundation.md) | 52 h | 26 h | 31 May 2027 |
| [4. Make it real](phase-04-make-it-real.md) | 104 h | 13 h | 31 July 2027 |
| [5. Harden and launch release 1](phase-05-harden-and-launch.md) | 38 h | 12 h | 31 August 2027 |
| [6. Release 2: unattended and shared limits](phase-06-release-2.md) | 60 h | 0 h | 31 October 2027 |

Phase 6 is planned lightly on purpose; review it after launch. Release 3 (FR-025 to FR-028) has no units yet.
