# Phase 6: Release 2: unattended and shared limits

- **Goal:** Checks run by themselves and say when something is wrong.
- **Exit criteria:** A weekly flow has run unattended for 3 weeks and a planted failure sent one email.
- **Target date:** 31 October 2027
- **Estimate:** 60 hours of building

---

### U33 · Plan limits

- **Status:** todo
- **Depends on:** U19, U21
- **Covers:** FR-020
- **Goal:** Free use has limits that can be changed without a release.
- **Estimate:** 10 hours

**Steps**
1. Add screens for limits to uiux.md and the mockups first.
2. Add plan tables and one place that checks limits.
3. Show the limit and what to do.

**Files**
- `development/api/src/plans/` (new)

**Tests**
- [ ] FR-020/AC1: Given the Free plan with 5 flows, when I create a sixth, then I see the limit and nothing is created.
- [ ] FR-020/AC2: Given 3 manual runs of a flow this week on Free, when I press Run, then I see when the next one is available.
- [ ] FR-020/AC3: Given a changed limit in configuration, when a user next acts, then the new limit applies without a release.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- You have written a note on U33 in your own words (kept outside this repo).
- Status set to `done` and `check_plan.py --write` run.

---

### U34 · Choose how much history to keep

- **Status:** todo
- **Depends on:** U27, U33
- **Covers:** FR-018
- **Goal:** Users set how many reports stay.
- **Estimate:** 6 hours

**Steps**
1. Settle Q-003.
2. Add the setting and the clean-up after each run.

**Files**
- `development/api/src/runs/retention.rs` (new)

**Tests**
- [ ] FR-018/AC1: Given a limit of 10, when an 11th run ends, then the oldest is deleted with its stored values.
- [ ] FR-018/AC2: Given a limit above my plan's, when I save, then I see the plan's maximum and nothing changes.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- You have written a note on U34 in your own words (kept outside this repo).
- Status set to `done` and `check_plan.py --write` run.

---

### U35 · Schedules

- **Status:** todo
- **Depends on:** U33
- **Covers:** FR-019
- **Goal:** Flows run by themselves and survive a late or missed trigger.
- **Estimate:** 14 hours

**Steps**
1. Add the schedule screen to uiux.md and the mockups first.
2. Store next run time; handle summer time.
3. Add a protected endpoint that starts everything due, called by GitHub Actions cron.
4. Add catch-up and pause after 3 failures.

**Files**
- `development/api/src/schedules/` (new)
- `.github/workflows/scheduler.yml` (new)

**Tests**
- [ ] FR-019/AC1: Given a daily schedule at 07:00 in my time zone, when that time passes, then a run starts within 60 minutes and is marked "scheduled".
- [ ] FR-019/AC2: Given a missed start, when the scheduler next wakes, then exactly one catch-up run starts.
- [ ] FR-019/AC3: Given a schedule faster than my plan allows, when I save, then it is refused with the fastest allowed option.
- [ ] FR-019/AC4: Given 3 failed scheduled runs in a row, when the third ends, then the schedule pauses and the home page says so.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml && pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- You have written a note on U35 in your own words (kept outside this repo).
- Status set to `done` and `check_plan.py --write` run.

---

### U36 · Service principals

- **Status:** todo
- **Depends on:** U16, U17
- **Covers:** FR-021, FR-022
- **Goal:** Connections no longer depend on a person.
- **Estimate:** 14 hours

**Steps**
1. Settle Q-001.
2. Get and renew Entra and Databricks tokens.
3. Add both to the connection form.

**Files**
- `development/api/src/warehouse/token.rs` (new)

**Tests**
- [ ] FR-021/AC1: Given a valid tenant, client and secret, when I test the connection, then it succeeds.
- [ ] FR-021/AC2: Given an expired secret, when a run starts, then it fails with "credential expired" and a link to the connection.
- [ ] FR-022/AC1: Given a valid client and secret, when I test the connection, then it succeeds.
- [ ] FR-022/AC2: Given a run longer than the token's life, when the token expires, then it is renewed and the run continues.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- You have written a note on U36 in your own words (kept outside this repo).
- Status set to `done` and `check_plan.py --write` run.

---

### U37 · Email alerts

- **Status:** todo
- **Depends on:** U35
- **Covers:** FR-023
- **Goal:** A failing scheduled check sends one email.
- **Estimate:** 8 hours

**Steps**
1. Choose a free email service.
2. Send on the change from passing to failing.
3. Leave data values out.

**Files**
- `development/api/src/alerts/` (new)

**Tests**
- [ ] FR-023/AC1: Given alerts on, when a scheduled run fails or falls below its threshold, then one email arrives within 10 minutes with the flow, result and link, and no data values.
- [ ] FR-023/AC2: Given a flow that keeps failing, when the next run fails too, then no further email is sent until it has passed once.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- You have written a note on U37 in your own words (kept outside this repo).
- Status set to `done` and `check_plan.py --write` run.

---

### U38 · Trends

- **Status:** todo
- **Depends on:** U27
- **Covers:** FR-024
- **Goal:** Match % over time is visible.
- **Estimate:** 8 hours

**Steps**
1. Add Recharts and the trend to Home and the flow page.
2. Show failed runs as marked gaps.

**Files**
- `development/web/src/ui/Trend.tsx` (new)

**Tests**
- [ ] FR-024/AC1: Given at least 2 finished runs, when I open the flow or home page, then match % is charted over time.
- [ ] FR-024/AC2: Given failed runs, when the chart is drawn, then they appear as gaps with a marker, not as 0%.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- You have written a note on U38 in your own words (kept outside this repo).
- Status set to `done` and `check_plan.py --write` run.
