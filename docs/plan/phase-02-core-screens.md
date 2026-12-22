# Phase 2: Core screens on sample data

- **Goal:** The whole product can be clicked through on sample data.
- **Exit criteria:** A visitor goes from landing page to the late row on the public address; every release 1 screen exists with all its states; five people have tried it.
- **Target date:** 15 April 2027
- **Estimate:** 66 hours of building, 13 hours of learning

---

### U07 · Home page

- **Status:** todo
- **Depends on:** U06
- **Covers:** FR-015, SCR-03
- **Goal:** Home shows problems first.
- **Estimate:** 8 hours
- **Learn first:** [Loading Data Behind An Interface](../../learnings/03-typescript-and-react/02-the-screens/loading-data-behind-an-interface/learning.md)

**Steps**
1. Set up TanStack Query over the interface.
2. Build tiles, the urgent flow card and the flow list.
3. Build the empty, loading and error states.

**Files**
- `development/web/src/features/flows/Home.tsx` (new)

**Tests**
- [ ] FR-015/AC1: Given several flows, when I open the home page, then each shows its last result, match % and last run time, with those needing attention first.
- [ ] FR-015/AC2: Given no flows, when I open the home page, then I see the next step to take and a link to the demo.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U07 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U08 · Run result

- **Status:** todo
- **Depends on:** U06
- **Covers:** FR-009, FR-010, FR-011, SCR-09
- **Goal:** One answer first, then the detail, for every way a run can end.
- **Estimate:** 12 hours

**Steps**
1. Build the summary with match %, sentence, even row and counts.
2. Build the running view with steps, updating itself.
3. Build duplicate keys, failed, cancelled and no data.
4. Write match % formatting that never rounds up.

**Files**
- `development/web/src/features/runs/` (new)
- `development/web/src/features/results/` (new)

**Tests**
- [ ] FR-011/AC1: Given a finished run, when I open it, then every key or period is exactly one of: matched, different, missing in target, missing in source, and the four counts add up to all distinct keys.
- [ ] FR-011/AC2: Given 98 matched keys of 100 distinct keys across both sides, when I open the run, then match % is 98.0%, and it never rounds up to 100%.
- [ ] FR-011/AC3: Given amount columns, when I open the run, then I see the net difference and the absolute difference.
- [ ] FR-011/AC4: Given no rows on either side, when the run ends, then it shows "no data", not a pass.
- [ ] FR-011/AC5: Given a pass threshold (default 100%), when match % is below it, then the result is "needs attention".
- [ ] FR-009/AC1: Given a repeated key on either side, when the flow runs, then the run ends as "failed: duplicate keys" with no match %.
- [ ] FR-010/AC1: Given a saved flow, when I press Run, then I see its state (queued, running with the current step, finished, failed) updated at least every 5 seconds.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U08 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U09 · Rows behind a total, and one row compared

- **Status:** todo
- **Depends on:** U08
- **Covers:** FR-012, FR-013, FR-016, SCR-10, SCR-11
- **Goal:** From a red week to its rows in one press.
- **Estimate:** 12 hours
- **Learn first:** [Testing What Users See](../../learnings/03-typescript-and-react/02-the-screens/testing-what-users-see/learning.md)

**Steps**
1. Build the drill-through page with the highlight and its notices.
2. Build the side-by-side page with its read time.
3. Add filters, paging and CSV export in the mock.
4. Write the demo path as a browser test.

**Files**
- `development/web/src/features/results/` (new screens)
- `development/web/e2e/demo.spec.ts` (new)

**Tests**
- [ ] FR-016/AC2: Given the demo, when I open the failing week, then I reach the source rows with the planted error highlighted.
- [ ] FR-013/AC1: Given a differing period, when I open it, then I see the source rows that make up its total, 50 per page, and their total equals the source figure or a notice says the data changed since the run.
- [ ] FR-013/AC2: Given the open period, when rows are listed, then I also see the difference, and rows whose amount equals it are highlighted as "worth checking".
- [ ] FR-013/AC3: Given a period missing in the target, when I open it, then I see its source rows; missing in the source, then I see that no source rows exist.
- [ ] FR-013/AC4: Given a connection that no longer works, when I open a period, then I see the reason and the stored totals stay visible.
- [ ] FR-012/AC2: Given a different key, when I open it, then source and target values are side by side with the differing ones marked.
- [ ] FR-012/AC3: Given a keys-only flow, when I open a key, then its values are read from the databases at that moment and labelled with the read time and "may have changed since the run".

**Verify**
```bash
pnpm --dir development/web check && pnpm --dir development/web e2e
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U09 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U10 · Connection screens

- **Status:** todo
- **Depends on:** U06
- **Covers:** FR-002, FR-003, FR-004, SCR-04, SCR-05
- **Goal:** Adding a connection explains every failure.
- **Estimate:** 8 hours
- **Learn first:** [Forms And Validation](../../learnings/03-typescript-and-react/02-the-screens/forms-and-validation/learning.md)

**Steps**
1. Build the list with the blocked delete.
2. Build both forms with Zod validation.
3. Build testing, each failure, warehouse starting and the write warning.

**Files**
- `development/web/src/features/connections/` (new)

**Tests**
- [ ] FR-002/AC2: Given a wrong password, unreachable server or blocked firewall, when I test the connection, then I see which of the three it was, within 30 seconds.
- [ ] FR-003/AC2: Given an expired token or a warehouse I may not use, when I test the connection, then I see which it was.
- [ ] FR-003/AC3: Given a stopped warehouse, when I test the connection, then I see "warehouse starting" and the test waits up to 5 minutes before it fails.
- [ ] FR-004/AC1: Given a saved connection, when I open or edit it, then the secret is shown only as "saved" and can be replaced but not read.
- [ ] FR-004/AC3: Given a login that can write to the database, when I test the connection, then I see a warning that recommends read-only access.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U10 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U11 · New flow screens

- **Status:** todo
- **Depends on:** U06
- **Covers:** FR-005, FR-006, FR-007, FR-008, FR-014, SCR-06, SCR-07
- **Goal:** Both flow types can be set up without knowing SQL.
- **Estimate:** 14 hours

**Steps**
1. Build step 1: type and tables.
2. Build the total builder with its plain sentence.
3. Build column pairs with automatic pairing and type checks.
4. Build the shared rules card, including filters and storage.

**Files**
- `development/web/src/features/flows/edit/` (new)

**Tests**
- [ ] FR-005/AC1: Given a source and a target table, when I pick 1 to 5 key columns and at least one compare column, then I can save the flow.
- [ ] FR-005/AC2: Given columns with the same name ignoring case, when I pick the tables, then they are paired for me and I can change any pair.
- [ ] FR-005/AC3: Given a pair of incompatible or unsupported types, when I try to save, then the pair is marked with the reason and saving is blocked.
- [ ] FR-006/AC1: Given a source with a date and an amount, when I choose sum, count, min, max or average, a day, week or month period and a target column, then I can save the flow.
- [ ] FR-014/AC1: Given a new flow, when I change nothing, then only keys, states and totals are stored.
- [ ] unit: the plain sentence is right for each aggregate and period.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U11 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U12 · Flow history and login screens

- **Status:** todo
- **Depends on:** U06
- **Covers:** FR-001, FR-010, FR-017, SCR-02, SCR-08
- **Goal:** The remaining release 1 screens exist.
- **Estimate:** 8 hours

**Steps**
1. Build the history table, rule summary and delete confirmation.
2. Build log in, sign up and check email.
3. Connect Run now to the running view.

**Files**
- `development/web/src/features/flows/FlowPage.tsx` (new)
- `development/web/src/features/session/` (new)

**Tests**
- [ ] FR-017/AC1: Given a flow with runs, when I open its history, then I see each run's time, result, match %, duration and flow version, newest first.
- [ ] FR-001/AC2: Given a wrong password or an unknown email, when I log in, then I see the same error in both cases.
- [ ] FR-010/AC2: Given a run in progress, when I press Run again, then no second run of that flow starts.

**Verify**
```bash
pnpm --dir development/web check
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U12 in your own words.
- Status set to `done` and `check_plan.py --write` run.

---

### U13 · Five people try the demo

- **Status:** todo
- **Depends on:** U07, U09
- **Covers:** FR-016, NFR-007
- **Goal:** Real reactions shape the screens before a backend is built.
- **Estimate:** 4 hours

**Steps**
1. Write a short script: one task, no help.
2. Watch five people, at least two who work with data; take notes without names.
3. Ask the data people whether they would let a tool like this read their database.
4. Change uiux.md, the mockups and the plan where three or more got stuck.

**Files**
- `docs/research.md`
- `docs/uiux.md`

**Tests**
- [ ] NFR-007: Given a keyboard only, when the demo path is walked, then every step can be done.
- [ ] manual: 4 of 5 people reach the late row in under 2 minutes (SC-003).

**Verify**
```bash
pnpm --dir development/web check && pnpm --dir development/web e2e
```

**Done when**
- All tests above pass and verify is green.
- `learnings/build-log.md` has an entry for U13 in your own words.
- Status set to `done` and `check_plan.py --write` run.
