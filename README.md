# Evenrow

![Evenrow: see which rows broke your total. Twelve weeks on a dotted line; eleven match and the week ending 12 December drops off it, 1,250 short.](docs/assets/hero.svg)

Two systems hold the same sales figures, and the weekly totals disagree. Most checks stop there. Evenrow compares a table in **Azure SQL Server** with a table in **Databricks Unity Catalog** and opens the rows behind the total that is off.

> [!NOTE]
> **Planning is done; building starts on 25 December 2026.** There is no code to run yet. What follows is the approved design, and the figures in the pictures are sample data. To click through the planned screens, download [`docs/wireframes.html`](docs/wireframes.html) and open it in a browser.

[Why](#why) · [How it is used](#how-it-is-used) · [How it compares](#how-two-large-tables-are-compared) · [Architecture](#architecture) · [Roadmap](#roadmap) · [Find your way around](#find-your-way-around)

## Why

When data is copied or summed from one system into another, rows arrive late, load twice, get rounded or land in the wrong week. "The totals differ" is easy to find. Which row caused it is the slow part.

![The week ending 12 December is 1,250.00 short in the target. Among its 412 source rows, order SO-10482 is exactly 1,250.00 and was loaded two days late.](docs/assets/drill-through.svg)

Evenrow says *worth checking*, never *wrong*: the target holds only a total, so it cannot prove which row is to blame.

## How it is used

![Four steps: connect, set the rule, run, open the rows. A failed run shows its reason and can be retried.](docs/assets/user-flow.svg)

There are two kinds of check:

| Check | Use it when | Example |
|---|---|---|
| **Row by row** | Both tables should hold the same records | Is the invoices copy exact? |
| **Rows to a total** | One table holds detail, the other a summary | Do daily sales add up to the weekly report? |

Every record or period gets exactly one result:

| Result | Meaning |
|---|---|
| ✓ **Matched** | Both sides agree within your rules |
| ≠ **Different** | Both sides have it, but the values differ |
| → **Missing in target** | Only the source has it |
| ← **Missing in source** | Only the target has it |

Some promises the design makes:

- **No false pass.** A run that did not finish shows no percentage, and 99.96% is never rounded up to 100%.
- **Read only.** Evenrow never changes your data.
- **Keeps little.** Only keys and totals are stored unless you choose otherwise.

## How two large tables are compared

![Five steps: count, check keys, hash in buckets, skip the buckets that agree, compare the rest.](docs/assets/comparison.svg)

The work happens inside the databases, so most matching rows never leave them. The hard part is making both databases write the same value the same way: SQL Server hashes `nvarchar` text as UTF-16, while Databricks hashes UTF-8, so one word gives two hashes until it is converted.

This method is **not proven yet**. It gets tested in the first phase ([U03 and U04](docs/plan/phase-01-ui-foundation.md)), before the backend is built on it. Details are in the [technical spec](docs/SPEC.md#8-key-flows).

## Architecture

![The web app uses demo data without a server, or the Rust service when signed in. The service stores settings and results in PostgreSQL and reads Azure SQL Server and Databricks.](docs/assets/architecture.svg)

| Part | Built with |
|---|---|
| Web app | React, TypeScript, Vite, Tailwind, TanStack Query and Table |
| Service | Rust, Axum, Tokio, SQLx |
| Data and login | Supabase (PostgreSQL and Auth) |
| Hosting | Cloudflare Pages and Render |
| Tests | `cargo test`, Vitest, Playwright, GitHub Actions |

The public demo runs entirely in the browser, so it works even when the free server is asleep. The reasons behind each choice are in the [decisions table](docs/SPEC.md#15-decisions).

## Roadmap

![Foundation by 28 February 2027, clickable demo 15 April, backend 31 May, real comparisons 31 July, release 1 on 31 August, release 2 on 31 October, release 3 on 31 January 2028.](docs/assets/roadmap.svg)

Dates are targets for one person working part-time. The [build plan](docs/plan/README.md) shows what is finished and what is next.

| Release | What it adds |
|---|---|
| **1** | Accounts, both connections, both kinds of check, results, drill to source rows, public demo |
| **2** | Schedules, email alerts, trends, plan limits, service principal login |
| **3** | AI-assisted setup, likely causes, sharing |

Not planned: other databases, multi-table joins, fuzzy matching, or repairing data.

## A project built to learn

I am writing all of the code by hand to learn Rust, TypeScript and React. The [learning track](learnings/study-order.md) is ordered by what each step of the build needs, and the [build log](learnings/build-log.md) will record what went wrong as well as what worked.

## Find your way around

| You want to | Start with |
|---|---|
| See the product | [Mockups](docs/wireframes.html) (download, then open in a browser) |
| Know what it must do | [Requirements](docs/PRD.md) |
| Know how it will work | [Technical spec](docs/SPEC.md) |
| Follow progress | [Build plan](docs/plan/README.md) |
| Check the facts behind the choices | [Research notes](docs/research.md) |

<!-- spec-plan:layout -->
<!-- Generated by spec-plan's init_docs.py --layout; edits between these markers are replaced. -->
## Repository layout

- [`docs/`](docs/): planning and documentation.
  - [PRD](docs/PRD.md): what to build and why
  - [UI/UX](docs/uiux.md): screens, flows and visual style
  - [Mockups](docs/wireframes.html): open in a browser to click through the screens
  - [Technical spec](docs/SPEC.md): how it is built
  - [Development plan](docs/plan/README.md): phases, units and what is ready next
- [`development/`](development/): all source code, one folder per app.
- [`learnings/`](learnings/): the learning track for this project.
- [`content-creation/`](content-creation/): posts and articles about the project.
<!-- /spec-plan:layout -->
