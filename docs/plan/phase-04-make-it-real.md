# Phase 4: Make it real

- **Goal:** Both kinds of flow work end to end on real databases.
- **Exit criteria:** On the production address, a weekly flow finds the planted late row and opens its source rows; a row-level flow finds the planted rounding differences.
- **Target date:** 31 July 2027
- **Estimate:** 104 hours of building, 13 hours of learning

---

### U19 · Save and version flows

- **Status:** todo
- **Depends on:** U11, U18
- **Covers:** FR-005, FR-006, FR-007, FR-008, FR-014, NFR-008
- **Goal:** Flows are saved and every run can name the version it used.
- **Estimate:** 12 hours

**Steps**
1. Write the definition format as Rust types with a schema version.
2. Validate on the server: keys, type pairs, limits.
3. Save each edit as a new version.
4. Switch the edit screens to live.

**Files**
- `development/api/src/flows/` (new)
- `development/web/src/features/flows/http.ts` (new)

**Tests**
- [ ] FR-005/AC1: Given a source and a target table, when I pick 1 to 5 key columns and at least one compare column, then I can save the flow.
- [ ] FR-005/AC3: Given a pair of incompatible or unsupported types, when I try to save, then the pair is marked with the reason and saving is blocked.
- [ ] FR-005/AC4: Given a flow with past runs, when I edit it, then a new version is saved and past runs still show the version they used.
- [ ] FR-006/AC1: Given a source with a date and an amount, when I choose sum, count, min, max or average, a day, week or month period and a target column, then I can save the flow.
- [ ] FR-014/AC1: Given a new flow, when I change nothing, then only keys, states and totals are stored.
- [ ] NFR-008: Given a flow is added, changed or deleted, when the audit log is read, then the event is there.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U19 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U20 · Rules become safe SQL

- **Status:** todo
- **Depends on:** U03, U19
- **Covers:** FR-007, FR-008, NFR-001, NFR-003
- **Goal:** Every rule gives the same meaning in both SQL dialects, and nothing a user types becomes SQL.
- **Estimate:** 16 hours
- **Learn first:** [Building SQL Safely](../../learnings/04-a-rust-service/02-handling-danger/building-sql-safely/learning.md)

**Steps**
1. Write the builder: quoted names from the catalog, values as parameters, one SELECT.
2. Add text, empty-value, rounding and tolerance rules.
3. Add filters, date windows and time zones, with the zone name map.
4. Test random rule combinations against a simple Rust version of the same rules.

**Files**
- `development/api/src/engine/sql/` (new)

**Tests**
- [ ] FR-007/AC1: Given a tolerance of 0.01, when values differ by exactly 0.01, then they match; at 0.02 they differ.
- [ ] FR-007/AC2: Given the text rules "ignore case" and "ignore outer spaces", when the values are "ABC " and "abc", then they match; with the rules off they differ.
- [ ] FR-007/AC3: Given the default empty-value rule, when both sides are empty they match and when one is empty they differ; "treat empty as zero" or "as blank text" can be chosen per column.
- [ ] FR-007/AC4: Given rounding to 2 decimals, when values are 1.005 and 1.01, then both round half away from zero and match.
- [ ] FR-008/AC1: Given a filter on either side (column, operator, value), when the flow runs, then only rows that pass it are compared.
- [ ] FR-008/AC3: Given a time zone on a timestamp column, when a row is at 23:30 UTC and the zone is UTC+5:30, then it counts on the next calendar day.
- [ ] FR-008/AC4: Given a filter value containing SQL text, when the flow runs, then it is treated as plain data.
- [ ] NFR-003: Given any definition, when SQL is built, then it is one SELECT and holds no user value.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U20 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U21 · Runs that never lie

- **Status:** todo
- **Depends on:** U19
- **Covers:** FR-010, NFR-002, NFR-008
- **Goal:** A run can be started, followed, cancelled and interrupted, and never ends as a false pass.
- **Estimate:** 14 hours
- **Learn first:** [Background Runs That Recover](../../learnings/04-a-rust-service/02-handling-danger/background-runs-that-recover/learning.md)

**Steps**
1. Add the runs table with one active run per flow.
2. Write the worker with steps and heartbeat.
3. Mark interrupted runs at start-up; add Retry.
4. Cancel inside the database too.
5. Stop above the row limit.

**Files**
- `development/api/src/runs/` (new)

**Tests**
- [ ] FR-010/AC1: Given a saved flow, when I press Run, then I see its state (queued, running with the current step, finished, failed) updated at least every 5 seconds.
- [ ] FR-010/AC2: Given a run in progress, when I press Run again, then no second run of that flow starts.
- [ ] FR-010/AC3: Given a lost connection or a restart of the app during a run, when I look again, then the run is "failed" with the reason and a Retry button.
- [ ] FR-010/AC4: Given a table over the row limit (1 million rows per side), when the run starts, then it stops before comparing and names the limit.
- [ ] FR-010/AC5: Given a running run, when I cancel it, then it ends as "cancelled" within 30 seconds.
- [ ] NFR-002: Given a run stopped at each step in turn, when it is read, then it is failed or cancelled and has no match %.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U21 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U22 · Compare rows with a total

- **Status:** todo
- **Depends on:** U20, U21
- **Covers:** FR-006, FR-008, FR-009, FR-011
- **Goal:** Weekly, daily and monthly totals are compared correctly.
- **Estimate:** 12 hours
- **Learn first:** [Period Totals In Two Dialects](../../learnings/01-sql-across-two-engines/02-agreeing-on-periods/period-totals-in-two-dialects/learning.md)

**Steps**
1. Write the period query for both databases.
2. Check for repeated target periods and empty dates.
3. Compare, summarise and save every period.
4. Seed the late row, missing load and time zone cases.

**Files**
- `development/api/src/engine/rollup.rs` (new)
- `development/seed/`

**Tests**
- [ ] FR-006/AC2: Given a weekly period ending on Saturday, when a source row is dated Sunday, then it counts towards the next Saturday's total.
- [ ] FR-006/AC3: Given optional grouping columns such as region, when I add them, then each period and group pair is compared separately.
- [ ] FR-006/AC4: Given source rows with an empty date, when the flow runs, then they are counted and shown as "not in any period", and the run does not pass.
- [ ] FR-008/AC2: Given a window of "last 30 days", when the flow runs, then the exact start and end used are shown in the result.
- [ ] FR-009/AC3: Given a roll-up flow, when several source rows share a period, then that is not a duplicate; a repeated period in the target is.
- [ ] FR-011/AC1: Given a finished run, when I open it, then every key or period is exactly one of: matched, different, missing in target, missing in source, and the four counts add up to all distinct keys.
- [ ] FR-011/AC3: Given amount columns, when I open the run, then I see the net difference and the absolute difference.
- [ ] FR-011/AC4: Given no rows on either side, when the run ends, then it shows "no data", not a pass.
- [ ] FR-011/AC5: Given a pass threshold (default 100%), when match % is below it, then the result is "needs attention".

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U22 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U23 · Compare row by row

- **Status:** todo
- **Depends on:** U04, U20, U21
- **Covers:** FR-005, FR-009, FR-011
- **Goal:** Exact copies are proven and changed rows are found.
- **Estimate:** 14 hours

**Steps**
1. Bring the spike's bucket code into the engine.
2. Add the duplicate check by key hash.
3. Compare fetched buckets with the exact rules, one range at a time.
4. Save at most 10,000 keys and complete counts.

**Files**
- `development/api/src/engine/rows.rs`

**Tests**
- [ ] FR-009/AC1: Given a repeated key on either side, when the flow runs, then the run ends as "failed: duplicate keys" with no match %.
- [ ] FR-009/AC2: Given such a run, when I open it, then I see how many keys repeat and the first 100 of them, with the side and count of each.
- [ ] FR-011/AC1: Given a finished run, when I open it, then every key or period is exactly one of: matched, different, missing in target, missing in source, and the four counts add up to all distinct keys.
- [ ] FR-011/AC2: Given 98 matched keys of 100 distinct keys across both sides, when I open the run, then match % is 98.0%, and it never rounds up to 100%.
- [ ] unit: Given keys that differ only by case or trailing space, when checked, then they are not duplicates.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U23 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U24 · Real results and export

- **Status:** todo
- **Depends on:** U09, U22, U23
- **Covers:** FR-011, FR-012
- **Goal:** Result screens show real runs.
- **Estimate:** 12 hours

**Steps**
1. Add the summary, keys and values endpoints.
2. Read values live, with the read time.
3. Write the CSV export as a stream.
4. Switch runs and results to live.

**Files**
- `development/api/src/results/` (new)
- `development/web/src/features/results/http.ts` (new)
- `development/web/src/features/runs/http.ts` (new)

**Tests**
- [ ] FR-012/AC1: Given a finished run, when I filter by different, missing in target, missing in source or by differing column, then only those keys are listed, 50 per page.
- [ ] FR-012/AC2: Given a different key, when I open it, then source and target values are side by side with the differing ones marked.
- [ ] FR-012/AC3: Given a keys-only flow, when I open a key, then its values are read from the databases at that moment and labelled with the read time and "may have changed since the run".
- [ ] FR-012/AC4: Given a filtered list, when I export it, then I get a CSV of that list in which text starting with `=`, `+`, `-` or `@` cannot run as a formula.
- [ ] contract: the runs and results suites pass on both adapters.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U24 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U25 · Drill through to real rows

- **Status:** todo
- **Depends on:** U22, U24
- **Covers:** FR-013
- **Goal:** The standout feature works on real data.
- **Estimate:** 10 hours

**Steps**
1. Write the period row query, rows equal to the difference first.
2. Compare the live total with the stored one.
3. Handle missing periods, grouped flows and a broken connection.
4. Run the visitor path against production data.

**Files**
- `development/api/src/engine/drill.rs` (new)

**Tests**
- [ ] FR-013/AC1: Given a differing period, when I open it, then I see the source rows that make up its total, 50 per page, and their total equals the source figure or a notice says the data changed since the run.
- [ ] FR-013/AC2: Given the open period, when rows are listed, then I also see the difference, and rows whose amount equals it are highlighted as "worth checking".
- [ ] FR-013/AC3: Given a period missing in the target, when I open it, then I see its source rows; missing in the source, then I see that no source rows exist.
- [ ] FR-013/AC4: Given a connection that no longer works, when I open a period, then I see the reason and the stored totals stay visible.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U25 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U26 · Stored samples, if chosen

- **Status:** todo
- **Depends on:** U24
- **Covers:** FR-014, NFR-003
- **Goal:** Values are stored only on request, encrypted and capped.
- **Estimate:** 6 hours

**Steps**
1. Encrypt and save up to 1,000 samples per run.
2. Delete them when the flow goes back to keys only.

**Files**
- `development/api/src/results/samples.rs` (new)

**Tests**
- [ ] FR-014/AC1: Given a new flow, when I change nothing, then only keys, states and totals are stored.
- [ ] FR-014/AC2: Given "store a sample", when a run ends, then at most 1,000 mismatched keys keep their values, encrypted.
- [ ] FR-014/AC3: Given a flow switched back to keys only, when I confirm, then its stored samples are deleted.
- [ ] NFR-003: Given stored samples, when the bytes are read, then no value is in them.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U26 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U27 · Home, history and delete, for real

- **Status:** todo
- **Depends on:** U07, U22
- **Covers:** FR-015, FR-017
- **Goal:** Home and history show real runs.
- **Estimate:** 8 hours

**Steps**
1. Return each flow with its last result in one query.
2. Keep the last 20 runs per flow.
3. Delete a flow with everything under it.

**Files**
- `development/api/src/flows/list.rs` (new)

**Tests**
- [ ] FR-015/AC1: Given several flows, when I open the home page, then each shows its last result, match % and last run time, with those needing attention first.
- [ ] FR-015/AC2: Given no flows, when I open the home page, then I see the next step to take and a link to the demo.
- [ ] FR-017/AC1: Given a flow with runs, when I open its history, then I see each run's time, result, match %, duration and flow version, newest first.
- [ ] FR-017/AC2: Given a flow I delete, when I confirm, then its runs and stored values are deleted too.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U27 in your own words.
- Status set to `done` and `check_plan.py --write` run.
