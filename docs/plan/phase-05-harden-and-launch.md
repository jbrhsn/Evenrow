# Phase 5: Harden and launch release 1

- **Goal:** Strangers can use release 1 and judge it.
- **Exit criteria:** Demo, app, README and video are public; the nightly suite against both databases has been green for 7 nights; no open high-severity security finding.
- **Target date:** 31 August 2027
- **Estimate:** 38 hours of building, 12 hours of learning

---

### U28 · Nightly proof on both databases

- **Status:** todo
- **Depends on:** U22, U23
- **Covers:** NFR-001
- **Goal:** Correctness is checked every night against the real databases.
- **Estimate:** 8 hours
- **Learn first:** [Tests Across Two Databases](../../learnings/05-proving-and-shipping/01-evidence/tests-across-two-databases/learning.md)

**Steps**
1. Collect the type suite and all five planted errors in one job.
2. Run it nightly and on main, away from the top of the hour.
3. Open an issue automatically when it fails.

**Files**
- `.github/workflows/nightly.yml` (new)
- `development/api/tests/`

**Tests**
- [ ] NFR-001: Given the full type suite and planted errors, when run on both databases, then all are classified correctly with 0 false mismatches (SC-004).

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
# needs both real databases
cargo test --manifest-path development/api/Cargo.toml -- --ignored
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U28 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U29 · Measure time and memory

- **Status:** todo
- **Depends on:** U23
- **Covers:** NFR-005
- **Goal:** The performance target is met on the free host, or changed openly.
- **Estimate:** 8 hours
- **Learn first:** [Measuring Time And Memory](../../learnings/05-proving-and-shipping/01-evidence/measuring-time-and-memory/learning.md)

**Steps**
1. Script the 1 million row benchmark against production.
2. Measure time per step and peak memory.
3. Fix the slowest step; measure again.
4. Decide D-006 (DuckDB) with the numbers.

**Files**
- `development/api/benches/` (new)
- `docs/research.md`

**Tests**
- [ ] NFR-005: Given 1 million rows per side with 0.1% differences, when run on the hosted service, then it ends in under 5 minutes and under 400 MB.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U29 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U30 · Security review

- **Status:** todo
- **Depends on:** U25, U26
- **Covers:** FR-004, NFR-003, NFR-004
- **Goal:** Known weaknesses are found before strangers arrive.
- **Estimate:** 6 hours

**Steps**
1. List what an attacker would want and each way in.
2. Search logs and responses for a planted secret.
3. Try injection, foreign ids, hostile host names and CSV formulas.
4. Run `cargo audit` and `pnpm audit` in CI; add rate limits to login and tests.

**Files**
- `docs/research.md`
- `development/api/tests/security.rs` (new)

**Tests**
- [ ] FR-004/AC2: Given any response, log line or error message, when it is inspected, then it contains no secret.
- [ ] NFR-003: Given hostile names and values in every field, when a flow runs, then only the intended SELECT is sent.
- [ ] NFR-004: Given every endpoint in SPEC §7, when called with a foreign id, then each returns 404.

**Verify**
```bash
cargo fmt --manifest-path development/api/Cargo.toml --check && cargo clippy --manifest-path development/api/Cargo.toml --all-targets -- -D warnings && cargo test --manifest-path development/api/Cargo.toml
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U30 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U31 · Accessibility and phone pass

- **Status:** todo
- **Depends on:** U24, U25
- **Covers:** NFR-007
- **Goal:** Everyone can read a result.
- **Estimate:** 6 hours

**Steps**
1. Run axe on every screen and state.
2. Walk the main flows by keyboard and with VoiceOver.
3. Fix the phone layout of results and drill-through.

**Files**
- `development/web/e2e/`

**Tests**
- [ ] NFR-007: Given every screen and state, when axe runs, then it finds no AA problem.
- [ ] NFR-007: Given a 375 px screen, when a result is opened, then nothing but tables scrolls sideways.

**Verify**
```bash
pnpm --dir development/web check && pnpm --dir development/web e2e
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U31 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U32 · Launch

- **Status:** todo
- **Depends on:** U13, U27, U28, U29, U30, U31
- **Covers:** FR-016, NFR-009
- **Goal:** Release 1 is public and explains itself.
- **Estimate:** 10 hours
- **Learn first:** [Deploying And Watching](../../learnings/05-proving-and-shipping/02-release/deploying-and-watching/learning.md), [Explaining The Project](../../learnings/05-proving-and-shipping/02-release/explaining-the-project/learning.md)

**Steps**
1. Write the README: problem, picture, demo link, how it works, honest limits.
2. Record the 2-minute video.
3. Add an uptime check and practise a rollback.
4. Repeat the five-person test on production.
5. Ask at least five possible users for a trial before planning release 2.

**Files**
- `README.md`
- `development/web/`

**Tests**
- [ ] FR-016/AC4: Given the backend is asleep or down, when I open the demo, then it still works.
- [ ] NFR-009: Given the first full month, when provider usage is checked, then the cost is USD 0.
- [ ] manual: 4 of 5 new people reach the source rows in under 2 minutes (SC-003).

**Verify**
```bash
pnpm --dir development/web check && pnpm --dir development/web e2e
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U32 in your own words.
- Status set to `done` and `check_plan.py --write` run.
