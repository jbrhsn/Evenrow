# PRD: Business Reconciliation Platform Name: Evenrow

**Status:** Draft v1 · **Date:** 22 December 2026 · **Type:** learning/portfolio project, with product potential

Items marked *(proposed)* are recommendations that you have not confirmed.

## 1. Summary

A web app that reconciles tables between Azure SQL Server and Databricks Unity Catalog, on demand or on a schedule, and shows what matches, what does not and why.

**Pitch:** "Prove your reports match your source data, without writing SQL."

## 2. Goals

| Goal | Measure *(proposed)* |
| --- | --- |
| Learn Rust, TypeScript and SQL engineering | All backend logic in Rust, tested |
| Strong portfolio piece | Public demo, README, 2-minute video |
| Possible product | At least 3 outside users try it |

**Non-goals for v1:** other data sources, multi-table joins, fuzzy matching, approval workflows, SSO, SOC 2, in-network agent, real payments.

## 3. Users

| User | Needs |
| --- | --- |
| Data engineer | Connect sources, set up flows, fix failures |
| Business user (finance, operations) | Define rules, run, read results in plain language |

## 4. Market and differentiation

Comparison, AI-suggested rules and aggregate checks already exist in [Lakebridge](https://databrickslabs.github.io/lakebridge/docs/reconcile/configuration/), [Genie Migrate Data Validation](https://dateonic.com/databricks-genie-migrate-lakebridge-guide/), [Soda](https://learn.soda.io/data-quality-tools), [Datagaps](https://www.datagaps.com/industries/banking-financial-services/), [iceDQ](https://icedq.com/data-reconciliation-tool), [Datafold](https://dataobservability.ai/datafold-pricing) and [Duco](https://du.co/platform/duco-platform/).

Top 3 differentiators (ways to stand out, not barriers to copying):

1. **AI setup with proof:** suggestions are tested before approval.
2. **Drill-through across grain:** from a failing weekly total to its source rows. *Build this one best.*
3. **Likely cause for each break:** late rows, duplicates, rounding, time zone shift, missing load.

## 5. Functional requirements

Priority: P0 = first release, P1 = next, P2 = later.

### 5.1 Accounts and connections

| ID | Requirement | Priority |
| --- | --- | --- |
| A1 | Sign up and log in; each user sees only their own data | P0 |
| A2 | SQL Server: Entra service principal, SQL login fallback | P0 |
| A3 | Databricks: OAuth service principal, personal access token fallback | P0 |
| A4 | Test a connection; credentials encrypted and never shown again | P0 |

Sharing flows between an engineer and a business user needs teams and roles: **P1**. In P0 one account does both.

### 5.2 Reconciliation flows

All three types share one engine and one configuration format.

| ID | Requirement | Priority |
| --- | --- | --- |
| F1 | **Manual:** pick source and target, key columns, compare columns | P0 |
| F2 | **Business rule:** aggregate (sum, count, min, max, avg) to a day, week or month grain; choose week-ending day | P0 |
| F3 | **AI-assisted:** user describes the goal; AI proposes keys, mappings, filters and grain from schema and comments | P1 |
| F4 | AI output is tested (key uniqueness, unmatched share, trial run) and needs approval | P1 |
| F5 | Tolerances, null, case, space and rounding rules, time zone, date window, filters | P0 |
| F6 | Duplicate keys fail the run and are listed | P0 |

**Example (F2):** source `sales(order_id, order_date, amount)`; target `weekly_sales(week_ending, total_amount)`. The app sums `amount` by week ending Saturday and compares it with `total_amount`.

### 5.3 Runs, results and reports

| ID | Requirement | Priority |
| --- | --- | --- |
| R1 | Run button | P0 |
| R2 | Schedule hourly, daily or weekly, within plan limits | P0 |
| R3 | Each key or period is: matched, different, missing in target, or missing in source | P0 |
| R4 | Summary: match %, counts per state, net and absolute amount difference | P0 |
| R5 | Detail: filter by state and column, side-by-side values, CSV export | P0 |
| R6 | Home page: all flows, pass/fail, last run, trend | P0 |
| R7 | Run history; user sets how many reports to keep, up to the plan limit | P0 |
| R8 | Drill-through from a period to source rows | P0 |
| R9 | Likely cause labels from fixed rules; AI only words them | P1 |
| R10 | Email alert on failure or match below threshold | P1 |
| R11 | Per flow: store keys only (default) or a capped, encrypted sample of mismatched values | P0 |

**Match %** = matched keys ÷ all distinct keys on either side.

### 5.4 Plans

Limits live in a config table. No real billing in v1.

| Plan | USD/month | Flows | Fastest schedule | History | Rows per table |
| --- | --- | --- | --- | --- | --- |
| Free | 0 | 5 | Weekly | 7 days | 1 million |
| Starter *(proposed)* | 49 | 20 | Daily | 30 days | 10 million |
| Team *(proposed)* | 249 | 100 | Hourly | 90 days | 50 million |

Free plan: cap manual runs at 3 per flow per week *(proposed)*, so the run button cannot bypass the weekly limit. Paid row limits need paid hosting.

### 5.5 Demo mode (P0)

Seeded data with planted errors, usable without any database connection.

## 6. Non-functional requirements

- **Security:** read-only database access, encrypted credentials, tenant isolation, audit log of runs and changes.
- **AI privacy:** send schema, comments and description only, never rows. On a free AI tier, use synthetic data only.
- **Correctness:** an automated test for every supported data type across both databases.
- **Performance *(proposed)*:** 1 million rows per side in under 5 minutes on demo infrastructure.
- **Reliability:** a failed run shows its reason and can be retried; it never reports a partial result as a pass.

## 7. Tech stack

**Verdict: possible.** The main cost is that database connectivity in Rust is less mature than in Python or .NET.

| Layer | Choice |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query and Table, Recharts |
| Backend | Rust, Axum, Tokio, Serde |
| SQL | Comparison pushed down as T-SQL and Databricks SQL; PostgreSQL for app data, with SQLx |
| Local comparison | DuckDB (Rust bindings) |
| SQL Server driver | Microsoft [mssql-rs](https://github.com/microsoft/mssql-rs); fallback [tiberius-ng](https://lib.rs/crates/tiberius-ng) |
| Databricks | SQL Statement Execution REST API with `reqwest` |
| Login and database | Supabase (Auth and PostgreSQL) |
| AI | Gemini API behind a Rust interface |
| Scheduler | GitHub Actions cron calling a protected endpoint |
| Secrets | AES-GCM encryption; key in a host environment variable |
| Hosting | Cloudflare Pages (frontend), Render with Docker (backend) |
| Testing | `cargo test`, Vitest, Playwright, GitHub Actions |

Driver notes:
- The original `tiberius` crate is no longer maintained; do not start on it.
- Databricks' Rust kernel (`databricks-sql-kernel`) says its native API is production-ready but may still change. The REST API is the simpler start.
- Put both databases behind one Rust trait so a driver can be swapped.

## 8. Architecture

```mermaid
flowchart LR
  UI[React + TypeScript] --> API[Rust API]
  CRON[GitHub Actions cron] --> API
  API --> APPDB[(Supabase PostgreSQL)]
  API --> W[Rust worker + DuckDB]
  W --> SQL[(Azure SQL Server)]
  W --> DBX[(Databricks Unity Catalog)]
  API --> AI[AI configurator: metadata only]
```

**Comparison method**
1. Row counts and totals in each database.
2. Roll-ups: aggregate in each database, compare grouped results.
3. Row level: hash rows in buckets on both sides; fetch only differing buckets. Normalize dates, decimals and strings first.

**Core tables:** users, connections, flows, flow_versions, schedules, runs, run_summaries, mismatches, plan_limits, audit_log. Each run records the flow version it used.

## 9. Milestones

About 6 months full-time *(estimate; assumes Rust is new to you)*.

| Month | Deliverable | Done when |
| --- | --- | --- |
| 1 | Rust basics; connect to both databases; hashing prototype | Same data hashes identically on both |
| 2 | Login, connections, manual flows, run, results | One flow works end to end |
| 3 | Roll-ups and drill-through | A failing week opens its source rows |
| 4 | Scheduling, history, dashboards | Weekly run happens unattended |
| 5 | AI setup | Suggestion tested and approved in the UI |
| 6 | Cause labels, demo mode, README, video | Public demo is live |

If time runs short, cut AI setup and cause labels before drill-through or demo mode.

## 10. Risks

| Risk | Response |
| --- | --- |
| Learning Rust slows delivery | Keep the design simple; one service, no microservices |
| Rust drivers fail on auth or data types | Prove in month 1; switch driver behind the trait |
| False mismatches | Data type test suite before anything else is polished |
| Free tiers: sleeping API, small memory, pausing database | Demo mode; small datasets; move to paid if it sells |
| [Databricks Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations) is non-commercial and limited | Use a paid workspace before selling |
| Buyers refuse database access to a new SaaS | Ask early; in-network agent later |
