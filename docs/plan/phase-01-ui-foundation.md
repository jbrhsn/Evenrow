# Phase 1: Foundation and parity spike

- **Goal:** A shareable web address shows the Evenrow landing page and shell, and a command-line tool proves both databases can agree on a value.
- **Exit criteria:** The landing page is live on a preview address; `parity` reports identical hashes for every supported type on both databases; the time to find 1,000 changed rows in 1 million is written down.
- **Target date:** 28 February 2027
- **Estimate:** 74 hours of building, 48 hours of learning

---

### U01 · Web app, checks and preview

- **Status:** todo
- **Depends on:** none
- **Covers:** NFR-009
- **Goal:** A push to the repository checks the web app and publishes it to a preview address.
- **Estimate:** 8 hours
- **Learn first:** [JavaScript And TypeScript Basics](../../learnings/03-typescript-and-react/01-the-language/javascript-and-typescript-basics/learning.md)

**Steps**
1. Install pnpm; create the Vite React TypeScript app in `development/web` with strict types.
2. Add lint, type check and Vitest behind one `check` script.
3. Add the CI workflow with a web job; make the repository public (Q-005).
4. Connect Cloudflare Pages: a preview per branch.

**Files**
- `development/web/` (new)
- `.github/workflows/ci.yml` (new)
- `.gitignore`

**Tests**
- [ ] NFR-009: Given the provider usage pages, when they are checked, then the cost is USD 0.
- [ ] unit: a sample component test runs in CI and a broken one fails the build.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U01 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U02 · Read one table from each database

- **Status:** todo
- **Depends on:** none
- **Covers:** FR-002, FR-003
- **Goal:** A Rust command reads the same small table from Azure SQL and from Databricks.
- **Estimate:** 14 hours
- **Learn first:** [A Small Command-Line Tool](../../learnings/02-rust-foundations/01-first-programs/a-small-command-line-tool/learning.md), [Ownership And Borrowing](../../learnings/02-rust-foundations/01-first-programs/ownership-and-borrowing/learning.md)

**Steps**
1. Install Rust; create the crate in `development/api` with `src/bin/parity.rs`.
2. Create the free Azure SQL database (set to pause at its limit) and the Databricks Free Edition workspace.
3. Write seed scripts for a 20-row table of every supported type.
4. Read it with `mssql-rs`; if login or a type fails, try `tiberius-ng`. Record the choice in SPEC §15.
5. Read it through the Databricks statement API, including waiting for the warehouse.
6. Add the api job to CI.

**Files**
- `development/api/` (new)
- `development/seed/` (new)
- `.github/workflows/ci.yml`

**Tests**
- [ ] integration: the 20 rows read from each database equal the seed values for every type.
- [ ] unit: a missing environment variable gives a clear message and exit code 1.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U02 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U03 · Same value, same hash

- **Status:** todo
- **Depends on:** U02
- **Covers:** NFR-001
- **Goal:** Every supported type gives the same SHA-256 on both databases.
- **Estimate:** 16 hours
- **Learn first:** [Same Text From Both Engines](../../learnings/01-sql-across-two-engines/01-agreeing-on-values/same-text-from-both-engines/learning.md), [Hashes That Agree](../../learnings/01-sql-across-two-engines/01-agreeing-on-values/hashes-that-agree/learning.md), [Modelling With Enums And Errors](../../learnings/02-rust-foundations/01-first-programs/modelling-with-enums-and-errors/learning.md)

**Steps**
1. Write the text form of each type as SQL for both databases (SPEC §8.1).
2. Compute the expected text and hash in Rust as fixed values.
3. Compare three ways: Rust, SQL Server, Databricks.
4. Add the traps: non-Latin text, emoji, trailing spaces, empty, negative zero, 100 ns timestamps.
5. Write down every type that cannot be made to agree and mark it unsupported.

**Files**
- `development/api/src/engine/canonical.rs` (new)
- `development/api/src/bin/parity.rs`

**Tests**
- [ ] NFR-001: Given each supported type and trap value, when hashed on both databases and in Rust, then all three hashes are equal.
- [ ] NFR-001: Given pairs that differ only by case, trailing space or last decimal, when hashed, then the hashes differ.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U03 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U04 · Find the changed rows in a million

- **Status:** todo
- **Depends on:** U03
- **Covers:** NFR-001, NFR-005
- **Goal:** Bucket hashing finds planted changes, with and without a tolerance, and its cost is known.
- **Estimate:** 12 hours
- **Learn first:** [Finding Differences With Buckets](../../learnings/01-sql-across-two-engines/01-agreeing-on-values/finding-differences-with-buckets/learning.md)

**Steps**
1. Seed 1 million rows on each side with 1,000 planted changes.
2. Write the bucket query for both databases (SPEC §8.2).
3. Fetch and compare only the buckets that differ.
4. Repeat with a tolerance of 0.01: once with clean data, once with small changes everywhere.
5. Record times, rows fetched and free quota used in research.md; accept or change D-003 and D-004.

**Files**
- `development/api/src/engine/rows.rs` (new)
- `docs/research.md`

**Tests**
- [ ] NFR-001: Given 1,000 planted changes, when compared, then exactly those keys are reported.
- [ ] unit: two values with the same tolerance step never differ by the tolerance or more (random values).
- [ ] NFR-005: Given 1 million rows per side, when compared from the laptop, then the time and memory are recorded.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U04 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U05 · Tokens, shell and the even row

- **Status:** todo
- **Depends on:** U01
- **Covers:** NFR-007, SCR-03
- **Goal:** The app frame looks like the mockup and the even row works by keyboard and screen reader.
- **Estimate:** 12 hours
- **Learn first:** [React Components And State](../../learnings/03-typescript-and-react/02-the-screens/react-components-and-state/learning.md), [Styling From Tokens](../../learnings/03-typescript-and-react/02-the-screens/styling-from-tokens/learning.md)

**Steps**
1. Put the uiux.md §7 tokens into the Tailwind theme; serve Figtree from the app.
2. Build the shell: band, side menu, phone bottom bar, breadcrumbs.
3. Build EvenRow, StateChip, Figure, Notice and DataTable.
4. Add a page that shows every component in every state.
5. Add Playwright with axe to CI.

**Files**
- `development/web/src/app/` (new)
- `development/web/src/ui/` (new)
- `development/web/e2e/` (new)

**Tests**
- [ ] NFR-007: Given the component page, when axe runs at 375 px and 1200 px, then it finds no AA problem.
- [ ] NFR-007: Given the even row, when used by keyboard, then every period can be reached and its label names state and difference.
- [ ] unit: the even row shows matched, different and missing periods, from 1 to 31.

**Verify**
```bash
pnpm --dir development/web check && pnpm --dir development/web e2e
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U05 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U06 · Sample data, demo routes and landing page

- **Status:** todo
- **Depends on:** U05
- **Covers:** FR-016, SCR-01
- **Goal:** A visitor opens the site and starts the demo, with no server involved.
- **Estimate:** 12 hours
- **Learn first:** [Types That Describe States](../../learnings/03-typescript-and-react/01-the-language/types-that-describe-states/learning.md)

**Steps**
1. Write the types and functions of the client data interface (SPEC §7).
2. Write the Harbour & Pine data (uiux.md §11); a check proves its totals add up.
3. Write the mock adapter with a small delay and failures that can be switched on.
4. Add `/demo` routes in read-only mode with the Demo badge.
5. Build the landing page.

**Files**
- `development/web/src/features/*/api.ts` (new)
- `development/web/src/features/*/mock.ts` (new)
- `development/web/src/mocks/` (new)
- `development/web/src/features/landing/` (new)

**Tests**
- [ ] FR-016/AC1: Given the public address, when I press "Try the demo", then I see sample flows and results without logging in.
- [ ] FR-016/AC3: Given the demo, when I try to add a connection or change a flow, then I am told it is read-only and invited to sign up.
- [ ] FR-016/AC4: Given the backend is asleep or down, when I open the demo, then it still works.
- [ ] unit: the sample week's 412 rows add up to 48,210.50 and every count in the data is consistent.

**Verify**
```bash
pnpm --dir development/web check && pnpm --dir development/web e2e
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U06 in your own words.
- Status set to `done` and `check_plan.py --write` run.
