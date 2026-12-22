# Technical spec: Evenrow

- **Status:** Approved, 2026-12-22
- **Version:** 0.1
- **Updated:** 2026-12-22
- **Implements:** [PRD](PRD.md) v0.2 · [UI/UX](uiux.md) v0.1

## 1. Context and scope

How release 1 is built, with enough of release 2 to avoid rework. Release 3 (AI setup, cause labels, sharing) gets its own design later. Facts about drivers and free tiers are in [research.md](research.md). Nothing here has been run yet: phase 1 tests §8.1 and §8.2 before a backend depends on them.

## 2. Technical goals and non-goals

**Goals**
- One person can understand, run and deploy all of it.
- Work happens inside the user's databases; Evenrow fetches only what differs.
- Either database driver can be replaced without touching comparison code.
- The public demo needs no server.

**Non-goals**
- Microservices, message queues, more than one server instance.
- Tables over 1 million rows in release 1.

## 3. Architecture

```mermaid
flowchart LR
  V([Visitor]) --> WEB[Web app, static]
  WEB -->|demo| MOCK[Mock adapter and sample data]
  WEB -->|signed in| API[Rust service]
  API --> PG[(PostgreSQL)]
  API --> RUN[Run worker, same process]
  RUN --> ENG[Comparison engine]
  ENG --> SQLS[(Azure SQL Server)]
  ENG --> DBX[(Databricks)]
```

| Component | Responsibility | Serves |
|---|---|---|
| Web app | Screens; talks only to the client data interface (§7) | All FRs |
| Mock adapter | Same interface on sample data; permanent home of the demo and the test fake | FR-016 |
| Rust service | Login check, ownership, connections, flows, results | FR-001 to FR-005, FR-012, FR-014, FR-015, FR-017 |
| Run worker | Queue, steps, cancel, recovery | FR-010, NFR-002 |
| Comparison engine | Rules to SQL, hashing, comparing, drill-through | FR-005 to FR-009, FR-011, FR-013 |

## 4. Tech stack

| Layer | Choice | Version policy | Reason | Source |
|---|---|---|---|---|
| Frontend | React, TypeScript (strict), Vite | Current stable | Owner's choice | User |
| Styling | Tailwind with the uiux.md §7 tokens as its theme; shadcn/ui as a base | Current stable | Owner's choice; restyled to the tokens | User |
| Data and tables | TanStack Query and Table | Current stable | Owner's choice | User |
| Routing, validation | React Router, Zod | Current stable | Deep links; check responses at the edge | Agent default |
| Charts | Recharts | Added in release 2 | Only trends need it; the even row is plain HTML | User, deferred |
| Backend | Rust stable, Axum, Tokio, Serde, tracing | Lock file; update monthly | Owner's choice | User |
| App database | Supabase PostgreSQL through SQLx | – | Owner's choice | User |
| Login | Supabase Auth; the service checks its tokens | – | Owner's choice | User |
| SQL Server driver | `mssql-rs` first, `tiberius-ng` second | Pin exact version | Decided by unit U02 | User |
| Databricks | Statement Execution REST API with `reqwest` | API 2.0 | No driver needed | User |
| Local comparison | Plain Rust, bucket by bucket | – | See D-006 | Agent default, differs from idea.md |
| Hosting | Cloudflare Pages (web), Render with Docker (service) | Free plans | Owner's choice | User |
| Tests | `cargo test`, Vitest, Playwright, GitHub Actions | – | Owner's choice | User |

## 5. Project structure

```
docs/                      PRD, UI/UX, mockups, SPEC, plan, research
development/
  web/
    src/app/               routes, shell, providers
    src/ui/                shared components: EvenRow, StateChip, DataTable, Figure
    src/features/<name>/   screens, api.ts (interface), http.ts, mock.ts
    src/mocks/             Harbour & Pine sample data (uiux.md §11)
    e2e/                   Playwright
  api/
    src/main.rs            start-up and configuration
    src/http/              routes, errors, login check
    src/connections/  flows/  runs/  results/    one module per feature
    src/engine/            canonical.rs, sql/{sqlserver,databricks}.rs, rollup.rs, rows.rs, drill.rs
    src/warehouse/         the Warehouse trait and its two drivers
    src/bin/parity.rs      command-line tool from phase 1, kept as a diagnostic
    migrations/            SQLx migrations
    tests/                 integration tests
  seed/                    scripts that fill both databases with the test data
learnings/                 learning track
content-creation/          articles and posts
.github/workflows/         CI, one job per app
```

## 6. Data model

```mermaid
erDiagram
  USER ||--o{ CONNECTION : owns
  USER ||--o{ FLOW : owns
  FLOW ||--|{ FLOW_VERSION : has
  FLOW_VERSION }o--|| CONNECTION : source
  FLOW_VERSION }o--|| CONNECTION : target
  FLOW ||--o{ RUN : has
  RUN }o--|| FLOW_VERSION : used
  RUN ||--o{ RESULT_KEY : lists
  USER ||--o{ AUDIT_EVENT : caused
```

| Entity | Key fields | Notes |
|---|---|---|
| connection | id, user_id, kind, name, settings (JSON), secret_ciphertext, secret_nonce, key_id, last_test_at, last_test_result | Index on user_id |
| flow | id, user_id, name, current_version, storage_mode, threshold | Index on user_id |
| flow_version | flow_id, version, source and target connection ids, definition (JSON, with a schema version) | Never updated |
| run | id, flow_id, version, state, step, trigger, window_start, window_end, four counts, net and absolute difference, match_ratio, failure_code, failure_detail, heartbeat_at, started_at, ended_at | At most one active run per flow, by partial unique index |
| result_key | run_id, position, key (JSON), state, differing columns, source_total, target_total, sample_ciphertext | Every period in roll-ups; only non-matching keys, up to 10,000, in row-level flows. Index on (run_id, state, position) |
| audit_event | id, user_id, action, object_id, at | No names, values or secrets |
| plan, plan_limit, schedule | – | Release 2 |

Deleting a user or flow cascades. `run.state` is one of queued, running, finished, failed, cancelled. The result (passed, needs attention, no data) is worked out only for `finished`, so an unfinished run cannot look like a pass (NFR-002).

**Migrations:** SQLx files, run by the service at start-up. Forward only; each release must work with the previous schema.

## 7. Interfaces

All paths start with `/api`. All need a login except health. Someone else's id returns 404.

| Method | Path | Purpose (FR) | Request → Response | Errors |
|---|---|---|---|---|
| GET | /health | Deploy check | → status, version | 503 |
| GET | /connections | FR-002, FR-003 | → list, never secrets | – |
| POST, PUT, DELETE | /connections, /connections/{id} | FR-002 to FR-004 | settings + secret → connection | 409 in use, 422 |
| POST | /connections/test, /connections/{id}/test | FR-002 to FR-004 | settings → ok, can_write or failure code | 422 |
| GET | /connections/{id}/tables, /tables/{name}/columns | FR-005, FR-006 | → names, types, supported or reason | 502 |
| GET, POST | /flows | FR-005, FR-006, FR-015 | definition → flow | 422 with column pair |
| GET, PUT, DELETE | /flows/{id} | FR-005, FR-017 | PUT makes a new version | 404 |
| POST | /flows/{id}/runs | FR-010 | → run | 409 already running |
| GET | /flows/{id}/runs | FR-017 | → last 20 | 404 |
| GET | /runs/{id} | FR-010, FR-011 | → state, step, summary | 404 |
| POST | /runs/{id}/cancel | FR-010 | → run | 409 already ended |
| GET | /runs/{id}/keys | FR-012 | state, column, page → keys | 404 |
| GET | /runs/{id}/keys/{position}/values | FR-012 | → both sides, read_at | 502 |
| GET | /runs/{id}/keys/{position}/rows | FR-013 | page → rows, live total, changed or not | 502 |
| GET | /runs/{id}/export.csv | FR-012 | state, column → CSV | 404 |

Error body: `{ "code": "firewall_blocked", "message": "…", "action": "…" }`. The code is stable; the text is plain English and holds no secret.

**Client data interface.** Screens import these functions and nothing else. Types live in each feature's `api.ts`; `mock.ts` and `http.ts` implement them.

| Service | Functions |
|---|---|
| session | `current`, `signUp`, `logIn`, `logOut` |
| connections | `list`, `test`, `save`, `remove`, `tables`, `columns` |
| flows | `list` (with last result), `get`, `save`, `remove` |
| runs | `start`, `get`, `history`, `cancel` |
| results | `keys`, `values`, `rows`, `exportCsv` |

`VITE_LIVE_FEATURES` lists the features that use `http.ts`; the rest use the mock. Routes under `/demo` always use the mock in read-only mode, in production too.

**The `Warehouse` trait:** `test`, `tables`, `columns`, `query(statement, parameters) → rows`, `cancel`. Two implementations. The engine sees only this trait.

**External systems**

| System | Time limits | Retry | On failure |
|---|---|---|---|
| Azure SQL Server | Connect 30 s; statement 4 min | Connect: 3 tries, because a paused database needs time to wake | Run fails with a code |
| Databricks | Request 30 s; statement 4 min; warehouse start 5 min | 429 and 503: back off, 3 tries | Statement cancelled, run fails |
| Supabase Auth keys | 5 s, cached 10 min | 1 | 503 |

## 8. Key flows

### 8.1 One text form per value (NFR-001, FR-007)

Both databases turn each value into the same text before hashing.

| Type | Text form |
|---|---|
| Empty | `N` |
| Any value | `V`, byte length, `:`, text. The length stops `ab`+`c` from equalling `a`+`bc` |
| Integer | Plain digits, `-` if negative |
| Decimal | Fixed at the larger scale of the pair; no `-0` |
| Float | Rounded to a decimal first; default 6 places. Out of range fails the run |
| Text | Text rules applied, then UTF-8 bytes. Unicode forms are not merged (`é` as one or two code points differ) |
| Date | `YYYY-MM-DD` |
| Timestamp | UTC, microseconds |
| True/false | `1` or `0` |

Traps this has to handle, each a case in the type suite:
- SQL Server hashes `nvarchar` as UTF-16, so convert to `varchar` with a UTF-8 collation first.
- SQL Server ignores trailing spaces, and often case, when it compares or groups. Duplicate checks therefore group by the hash of the key, not the key.
- `DATALENGTH` in SQL Server and `octet_length` in Databricks count bytes; `LEN` does not.
- SQL Server's `datetime2` has 100 ns steps and Databricks has 1 µs, so extra digits are cut on both sides.

### 8.2 Row-level run (FR-005, FR-009, FR-010, FR-011)

1. Resolve the date window and store it. Count rows on both sides; stop above the limit.
2. Look for repeated key hashes on both sides. Any found: save the first 100 and fail.
3. On each side, put rows in 4,096 buckets by key hash. Per bucket, return the row count and sums of two 48-bit parts of the row hash. Order does not matter to a sum.
4. Buckets with equal count and sums match. Count their rows as matched.
5. Fetch keys and values of the other buckets, a range at a time, and compare in Rust with the exact rules.
6. Save counts and non-matching keys in one transaction, then mark the run finished.

**Tolerance.** For a column with tolerance *t*, the hash uses `floor(value / t)`, not the value. If both floors are equal the values differ by less than *t*, so they match; no real difference is hidden. If the floors differ, step 5 decides. Data where nearly every value has moved slightly makes most buckets differ and the run slow, but still correct. U04 measures this.

### 8.3 Roll-up run (FR-006, FR-009, FR-011)

1. As 8.2 step 1. Count rows with an empty date.
2. Fail on repeated periods in the target.
3. Aggregate the source to periods and read the target's periods in the same window.
4. Compare in Rust and save every period.

Week ends come from day counts since a fixed Saturday, never from the database's own "first day of week" setting. Average is sum ÷ count, compared after rounding. SQL Server uses Windows time zone names, so a table maps the offered IANA zones to them; Databricks takes IANA names.

### 8.4 Drill-through (FR-013)

```mermaid
sequenceDiagram
  actor U as User
  participant A as Service
  participant S as Source database
  U->>A: open week ending 12 Dec
  A->>A: load run, version, window, stored totals
  A->>S: total and count for the period
  A->>S: rows of the period, 50, rows equal to the difference first
  S-->>A: total, rows
  A-->>U: rows, difference, and whether the total changed since the run
```

The period filter is a date range, so an index on the date column can be used. Average, min and max flows show the rows but no "worth checking" hint.

### 8.5 Run states (FR-010, NFR-002)

One worker task runs one run at a time (queue in PostgreSQL). It updates `step` and `heartbeat_at` every 5 seconds. At start-up, active runs left by the previous process become `failed: interrupted`. Cancel stops the statement in the database, not only in Evenrow.

## 9. Cross-cutting concerns

- **Login and ownership:** the service checks the token's signature, issuer, audience and expiry. Every query takes `user_id`; each endpoint has a cross-account test (NFR-004). Row-level security is on with no policies, so the public Supabase API returns nothing.
- **Secrets (NFR-003):** AES-256-GCM, random nonce, user and connection id bound as extra data, key from the `EVENROW_KEY` host variable, `key_id` for later rotation. A `Secret` type prints as `[hidden]`.
- **Safe SQL (FR-008, NFR-003):** table and column names must exist in the catalog that was just read, and are quoted. Values are always parameters. The builder can produce only one `SELECT`.
- **Outgoing connections:** users choose the host, so only `*.database.windows.net`, `*.azuredatabricks.net`, `*.cloud.databricks.com` and `*.gcp.databricks.com` are allowed. Redirects are not followed.
- **Write warning (FR-004):** SQL Server's permission functions tell reliably. Databricks privileges are checked where the catalog shows them; otherwise the page says "could not check".
- **CSV:** cells starting with `=`, `+`, `-` or `@` that are not numbers get a leading apostrophe.
- **Audit (NFR-008):** written in the same transaction as the change.
- **Logs:** structured, with run id and step. No values, keys or secrets.
- **Performance (NFR-005):** one bucket range in memory at a time; results streamed; memory measured in U29.
- **Accessibility (NFR-007):** axe in Playwright on every screen; keyboard walk-through per release.

## 10. AI components

None in releases 1 and 2. Release 3 needs: a provider behind a Rust trait, structured output checked against the real catalog, names and comments only (NFR-006), and an evaluation set built from the five planted errors.

## 11. Testing strategy

| Level | Tool | Scope | Runs in |
|---|---|---|---|
| Unit | `cargo test`, Vitest | Text forms, SQL builder, rules, components | Every push |
| Service contract | Vitest | One suite run on both the mock and the HTTP adapter | Every push (mock); with the service from phase 4 |
| Integration | `cargo test` with PostgreSQL and SQL Server containers | Endpoints, ownership, SQL Server text forms | Every push |
| Both databases | `cargo test -- --ignored` | Type suite and planted errors against Azure SQL and Databricks | Pushes to main and nightly |
| Browser | Playwright with axe | Demo path, first check, every state | Every push |

Tests that prove an acceptance criterion carry its ID, for example `fr_006_ac2_sunday_counts_to_next_saturday`. Expected hashes are fixed values in the repository, so SQL Server alone can be checked on each push and Databricks against the same values nightly.

Keep the push checks under about 5 minutes: jobs run in parallel and builds are cached.

## 12. Environments and deployment

- **Local setup:** install Rust with rustup and pnpm, then `docker compose -f development/compose.yaml up -d` for PostgreSQL and SQL Server.
- **Environments:** local; preview (web app per branch, mock data); production.
- **Hosting:** Cloudflare Pages, Render, Supabase, all free (NFR-009). The Azure SQL offer is set to pause, not to charge, at its limit.
- **CI/CD:** one workflow. Merge to main runs all checks, then deploys the service, waits for health, then deploys the web app.
- **Rollback:** redeploy the previous image and web build; schema changes stay compatible with one version back.

## 13. Engineering rules for agents

- **Who writes code:** the owner writes all of it. Agents explain, review, ask questions and point to docs. They do not write or edit files under `development/` unless the owner asks for that in the current message.
- **Coding rules:** follow the `lean-code` skill when reviewing. No `unwrap` outside tests. No `any` in TypeScript.
- **Commands** (exist after U01, U02 and U14):
  - web: run `pnpm --dir development/web dev` · verify `pnpm --dir development/web check` (lint, types, tests) · browser `pnpm --dir development/web e2e`
  - api: run `cargo run --manifest-path development/api/Cargo.toml` · verify `cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml`
- **Definition of done:** the unit's tests pass, verify is green, status and docs are updated, the learning note is written, one commit starting with the unit ID.
- **Boundaries:** no real data in the repository, issues or posts. Stop and ask before adding a paid service, changing the schema outside the unit, or weakening a test.
- **Docs protocol:** requirement changes go PRD → UI/UX → SPEC → plan before code.

## 14. Alternatives considered

| Option | Why not |
|---|---|
| Copy both tables and compare locally | Moves up to 2 million rows per run through 512 MB; the point is to leave data where it is |
| One hash per table | Says "different" but not where |
| Backend first | Nothing to show or write about for months; the one risky part is tested in phase 1 anyway |

## 15. Decisions

| ID | Decision | Why | Alternatives rejected | Status | Date |
|---|---|---|---|---|---|
| D-001 | UI first on sample data, with a Rust spike beside it | Early demo; early proof of the risky part | Backend first | Accepted (agent default) | 2026-12-22 |
| D-002 | The demo is the mock adapter, shipped for good | Works when the server sleeps; no second system | Demo account on the server | Accepted (agent default) | 2026-12-22 |
| D-003 | SHA-256 over one text form, summed per bucket | Same function on both sides | `CHECKSUM` and `xxhash64`: not shared | Proposed, tested in U03 and U04 | 2026-12-22 |
| D-004 | Hash the tolerance step, then check exactly | Keeps hashing useful with tolerances | Fetch all rows when a tolerance is set | Proposed, tested in U04 | 2026-12-22 |
| D-005 | One process: service and worker | One free instance is enough | Separate worker | Accepted (agent default) | 2026-12-22 |
| D-006 | No DuckDB in release 1 | Only differing buckets are compared, a job for plain Rust; DuckDB adds build time and memory on a 512 MB host | DuckDB as in idea.md | Accepted by the owner; revisit if U29 misses its target | 2026-12-22 |
| D-007 | Each flow pairs one SQL Server and one Databricks table, in either direction | That is the product | Same-kind pairs | Accepted (agent default) | 2026-12-22 |
| D-008 | Navy accent; red only for problems | Owner chose "same layout, different accent" | Red as in the references | Accepted | 2026-12-22 |
| D-009 | The owner writes all code; agents review | Learning goal | AI-written code | Accepted | 2026-12-22 |

## 16. Risks and open technical questions

- `mssql-rs` reached crates.io in November 2026 and may change; the trait limits the damage.
- Databricks nightly tests use the free daily quota; keep the data small.
- The host allowlist blocks private endpoints and custom domains. Accepted for release 1.
