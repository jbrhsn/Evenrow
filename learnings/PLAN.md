# Plan

## Goal

Learn Rust, TypeScript, React and cross-database SQL well enough to hand-write Evenrow release 1 and explain every part of it.

**Goal check:** Release 1 is live, every line was written by the owner, and in a 30-minute interview the owner can explain and defend any unit of it.

- **Target:** Evenrow release 1, 31 August 2027
- **Level:** Comfortable with SQL; new to Rust, TypeScript and React
- **Horizon:** 25 December 2026 to 31 August 2027, part-time

- **Profile:** technical
- **Ladder:** Junior → Senior

## Out of scope

- Python and .NET
- Kubernetes and microservices
- Machine learning and AI features (release 3)
- Rust macros, unsafe code and executor internals

## Assumptions

- About 14 hours a week go to learning and building together
- Chapters are studied just before the unit that needs them, not in repository order; see learnings/study-order.md

## Roadmap

Read in this order. Completion checks describe evidence of learning; the files start as briefs, not completed lessons. Effort estimates, when supplied, include study and practice and depend on starting knowledge.

| Chapter | Purpose | Coverage and depth | Prerequisites | Completion check | Effort |
|---|---|---|---|---|---|
| [Same Text From Both Engines](01-sql-across-two-engines/01-agreeing-on-values/same-text-from-both-engines/learning.md) | A comparison is only as good as the agreement on what a value looks like as text. | Decimal scale and negative zero; Dates, timestamps and precision; Empty values and length prefixes; Rounding rules. Chapter depth: Far enough to predict the text of any supported type on both engines; skip formats Evenrow does not support. | None specified | Given ten mixed values, write the T-SQL and Databricks SQL that turn them into identical text, and explain two that nearly went wrong. | about 3 hours, before U03 |
| [Hashes That Agree](01-sql-across-two-engines/01-agreeing-on-values/hashes-that-agree/learning.md) | The same word can hash differently because the two engines store it as different bytes. | UTF-16 and UTF-8; Collations and trailing spaces; HASHBYTES and sha2; Collisions and why they can be ignored here. Chapter depth: Encodings and collations as they affect hashing; no cryptography beyond what SHA-256 promises. | Same Text From Both Engines | Make both engines return the same SHA-256 for a word with an accent and an emoji, and explain each conversion. | about 3 hours, before U03 |
| [Finding Differences With Buckets](01-sql-across-two-engines/01-agreeing-on-values/finding-differences-with-buckets/learning.md) | Fetching a million rows to find a thousand changes wastes the databases' work. | Hash buckets; Sums that ignore order; Tolerance steps; When it stops paying off. Chapter depth: Enough to choose a bucket count and explain the worst case. | Hashes That Agree | Given row counts and a change rate, estimate how many rows are fetched for 256 and 4,096 buckets, then check with a query. | about 4 hours, before U04 |
| [Period Totals In Two Dialects](01-sql-across-two-engines/02-agreeing-on-periods/period-totals-in-two-dialects/learning.md) | A row in the wrong week makes two correct systems disagree. | Week ends without session settings; Time zone names and summer time; Windows time zone names; Date ranges an index can use. Chapter depth: Day, week and month grains with time zones; no fiscal calendars. | Same Text From Both Engines | Write both queries for sales by week ending Saturday in Stockholm time, and prove with a 23:30 UTC row that they agree. | about 4 hours, before U22 |
| [A Small Command-Line Tool](02-rust-foundations/01-first-programs/a-small-command-line-tool/learning.md) | The first Rust you write should do a real job in the project. | Cargo and crates; Modules; Reading environment variables; fmt, clippy and test. Chapter depth: Cargo, modules and reading configuration; no publishing. | None specified | From an empty folder, build a tool that reads two settings, prints a result and exits with 1 and a clear message when one is missing. | about 4 hours, before U02 |
| [Ownership And Borrowing](02-rust-foundations/01-first-programs/ownership-and-borrowing/learning.md) | Most early compiler errors come from this one idea. | Moves and copies; Shared and mutable borrows; String and &str; When to clone. Chapter depth: Moves, borrows, slices and simple lifetimes; no self-referential types. | A Small Command-Line Tool | Fix five failing snippets, and say for each what would have gone wrong at run time in another language. | about 6 hours, before U02 |
| [Modelling With Enums And Errors](02-rust-foundations/01-first-programs/modelling-with-enums-and-errors/learning.md) | A wrong state that cannot be written down cannot happen. | Structs and enums; Exhaustive matching; Option and Result; The ? operator and error types. Chapter depth: Enums, matching, Option, Result and one error type per module. | Ownership And Borrowing | Model the five run states so that a failed run cannot hold a match %, and return errors without unwrap. | about 5 hours, before U03 |
| [Traits For Swappable Drivers](02-rust-foundations/02-bigger-programs/traits-for-swappable-drivers/learning.md) | Two databases and a test fake must look the same to the engine. | Traits and implementations; Generics or dyn; Async in traits; Fakes for tests. Chapter depth: Trait design and dynamic dispatch; generics only as far as needed. | Modelling With Enums And Errors | Define a trait with three implementations, one a fake, and test code that uses it without a database. | about 4 hours, before U16 |
| [Async Without Surprises](02-rust-foundations/02-bigger-programs/async-without-surprises/learning.md) | The service waits on databases far more than it computes. | Futures and await; Tasks and Send; Time limits and cancelling; Blocking by accident. Chapter depth: Using Tokio well; not how executors work inside. | Ownership And Borrowing | Run two slow queries at once with a time limit, cancel both, and show that nothing keeps running. | about 5 hours, before U14 |
| [JavaScript And TypeScript Basics](03-typescript-and-react/01-the-language/javascript-and-typescript-basics/learning.md) | React code is unreadable without the language underneath. | Values, functions and modules; Arrays and objects; Promises and async; Basic types and strict mode. Chapter depth: The parts Evenrow uses; no classes, decorators or build internals. | None specified | Write a typed function that groups sales by week, with tests, without using any. | about 8 hours, before U01 |
| [Types That Describe States](03-typescript-and-react/01-the-language/types-that-describe-states/learning.md) | Loading, failed and ready screens get mixed up unless types keep them apart. | Unions and narrowing; Interfaces for services; Checking data with Zod; Avoiding any. Chapter depth: Unions, narrowing and shared interfaces; no type puzzles. | JavaScript And TypeScript Basics | Type a run result so that reading its match % while it is running does not compile. | about 4 hours, before U06 |
| [React Components And State](03-typescript-and-react/02-the-screens/react-components-and-state/learning.md) | Every screen is components, props and a little state. | Components and props; State and events; Lists and keys; Effects, and when not to use them. Chapter depth: Function components and the common hooks; no server components. | JavaScript And TypeScript Basics | Build the even row from a list of periods, with a selected period, and explain what makes it render again. | about 8 hours, before U05 |
| [Styling From Tokens](03-typescript-and-react/02-the-screens/styling-from-tokens/learning.md) | The build should match the approved mockup, not a library's look. | CSS layout; Tailwind theme; Responsive rules; Focus and contrast. Chapter depth: Tailwind theme, layout and focus; no animation. | React Components And State | Rebuild one mockup card from tokens only, at two widths, passing the contrast check. | about 3 hours, before U05 |
| [Loading Data Behind An Interface](03-typescript-and-react/02-the-screens/loading-data-behind-an-interface/learning.md) | The same screen must run on sample data and on the real service. | Adapters; TanStack Query; Polling a run; Errors people can act on. Chapter depth: Queries, mutations and refreshing; no offline mode. | Types That Describe States, React Components And State | Swap a screen from mock to HTTP by one setting, with loading and error states working on both. | about 5 hours, before U07 |
| [Forms And Validation](03-typescript-and-react/02-the-screens/forms-and-validation/learning.md) | Connection forms fail often, and each failure must teach. | Form state; Schemas; Accessible errors; Secrets in forms. Chapter depth: Controlled forms with one schema; no form builders. | Types That Describe States | Build a form that keeps its values after a failed test and ties each error to its field. | about 4 hours, before U10 |
| [Testing What Users See](03-typescript-and-react/02-the-screens/testing-what-users-see/learning.md) | Tests that click like a user survive redesigns. | Component tests; Browser tests; axe checks; Avoiding flaky waits. Chapter depth: Vitest and Playwright for main paths; no snapshot tests. | React Components And State | Write a browser test from landing page to late row that fails when the highlight is missing. | about 4 hours, before U09 |
| [HTTP Endpoints With Axum](04-a-rust-service/01-requests-and-data/http-endpoints-with-axum/learning.md) | The screens need an address to talk to. | Routes and extractors; Shared state; Error responses; Structured logs. Chapter depth: Routing, extractors, errors and shared state; no custom middleware frameworks. | Modelling With Enums And Errors | Build an endpoint with valid, invalid and missing cases, each with a test and a stable error code. | about 5 hours, before U14 |
| [PostgreSQL With SQLx](04-a-rust-service/01-requests-and-data/postgresql-with-sqlx/learning.md) | Flows, runs and results must survive a restart. | Checked queries; Migrations; Transactions; Indexes and partial unique indexes. Chapter depth: Queries, transactions, migrations and indexes; no ORM. | HTTP Endpoints With Axum | Add a table by migration, write to two tables in one transaction, and show the index a list query uses. | about 5 hours, before U14 |
| [Login Checks And Ownership](04-a-rust-service/01-requests-and-data/login-checks-and-ownership/learning.md) | The worst bug here is one user reading another's data. | What a token proves; Keys and expiry; Owner in every query; 404 instead of 403. Chapter depth: Checking tokens and ownership; not building a login system. | PostgreSQL With SQLx | Reject an expired, a forged and a foreign token, and show a test that fails if a query forgets its owner. | about 4 hours, before U15 |
| [Keeping Secrets](04-a-rust-service/02-handling-danger/keeping-secrets/learning.md) | Users hand over database passwords. | AES-GCM and nonces; Binding data to its owner; Keys outside the database; Types that hide values. Chapter depth: Correct use of AES-GCM and key handling; no home-made cryptography. | PostgreSQL With SQLx | Encrypt a password so that a copied row cannot be decrypted for another user, and keep it out of the logs. | about 3 hours, before U16 |
| [Building SQL Safely](04-a-rust-service/02-handling-danger/building-sql-safely/learning.md) | Evenrow writes SQL from what people type. | Names or values; Quoting in both dialects; Parameters; Testing with random rules. Chapter depth: Names, parameters and one statement shape; no general query builder. | Same Text From Both Engines, Traits For Swappable Drivers | Given a hostile table name and filter value, show the SQL that is sent and why neither can escape. | about 4 hours, before U20 |
| [Background Runs That Recover](04-a-rust-service/02-handling-danger/background-runs-that-recover/learning.md) | A half-finished run that looks like a pass is the worst result. | States and transitions; A queue in PostgreSQL; Heartbeats; Cancelling in the database. Chapter depth: One worker with its queue in PostgreSQL; no message broker. | Async Without Surprises, PostgreSQL With SQLx | Stop the program during each step of a run and show that every run ends as failed, none as passed. | about 5 hours, before U21 |
| [Tests Across Two Databases](05-proving-and-shipping/01-evidence/tests-across-two-databases/learning.md) | Correctness against real engines cannot be faked. | Fixed expected values; Containers in CI; Nightly runs; Failures nobody notices. Chapter depth: Which checks run when; no load testing. | Hashes That Agree | Plan which tests run on each push and which at night, and defend it on time, cost and risk. | about 3 hours, before U28 |
| [Measuring Time And Memory](05-proving-and-shipping/01-evidence/measuring-time-and-memory/learning.md) | The free host has 512 MB, and guesses are usually wrong. | Fair benchmarks; Peak memory; Finding the slow step; Reporting honestly. Chapter depth: Timing steps and peak memory; no kernel tools. | Async Without Surprises | Name the slowest step of a run with evidence, change one thing, and show the effect over several runs. | about 3 hours, before U29 |
| [Deploying And Watching](05-proving-and-shipping/02-release/deploying-and-watching/learning.md) | A demo that is down is worse than none. | Container images; Deploy order; Uptime checks; Rolling back. Chapter depth: One container, checks and rollback; no Kubernetes. | None specified | Deploy a bad version on purpose, notice it without looking, and roll back in under 10 minutes. | about 3 hours, before U32 |
| [Explaining The Project](05-proving-and-shipping/02-release/explaining-the-project/learning.md) | The portfolio is judged in two minutes. | A README people finish; A two-minute demo; Trade-offs and limits; Interview questions. Chapter depth: README, video and interview answers; no marketing site. | None specified | Explain the hardest decision in the project in two minutes to someone who has not seen it, and answer three hard questions. | about 3 hours, before U32 |

## Structure

```
learnings/
├── 01-sql-across-two-engines/
│   ├── 01-agreeing-on-values/
│   │   ├── same-text-from-both-engines/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── hashes-that-agree/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── finding-differences-with-buckets/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-agreeing-on-periods/
│   │   ├── period-totals-in-two-dialects/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 02-rust-foundations/
│   ├── 01-first-programs/
│   │   ├── a-small-command-line-tool/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── ownership-and-borrowing/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── modelling-with-enums-and-errors/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-bigger-programs/
│   │   ├── traits-for-swappable-drivers/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── async-without-surprises/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 03-typescript-and-react/
│   ├── 01-the-language/
│   │   ├── javascript-and-typescript-basics/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── types-that-describe-states/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-the-screens/
│   │   ├── react-components-and-state/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── styling-from-tokens/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── loading-data-behind-an-interface/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── forms-and-validation/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── testing-what-users-see/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 04-a-rust-service/
│   ├── 01-requests-and-data/
│   │   ├── http-endpoints-with-axum/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── postgresql-with-sqlx/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── login-checks-and-ownership/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-handling-danger/
│   │   ├── keeping-secrets/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── building-sql-safely/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── background-runs-that-recover/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 05-proving-and-shipping/
│   ├── 01-evidence/
│   │   ├── tests-across-two-databases/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── measuring-time-and-memory/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-release/
│   │   ├── deploying-and-watching/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── explaining-the-project/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
```

<!-- Keep this summary and the input plan.yaml or plan.json consistent when scope changes. The scaffolder reads that input, not PLAN.md. Preserve existing learner work when updating files. -->
