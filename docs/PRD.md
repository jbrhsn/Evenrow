# PRD: Evenrow

- **Status:** Approved (scope), 2026-12-22
- **Version:** 0.2
- **Updated:** 2026-12-22
- **Owner:** Project owner (solo builder)

Source: [idea.md](idea.md). Where the two differ, this document wins; §15 lists the differences. Evidence: [research.md](research.md).

## 1. Summary

Evenrow is a web app that checks whether a table in Azure SQL Server and a table in Databricks Unity Catalog agree. It shows what matches, what does not, and which source rows sit behind a wrong total, without the user writing SQL. It serves data engineers who move data between the two and the business users who depend on the resulting reports. It is a learning and portfolio project first, started on 25 December 2026, with a possible product later.

## 2. Problem

When data is copied or summarised from one system into another, totals drift apart: rows arrive late, load twice, get rounded or land in the wrong week. People find out when a report looks wrong. The usual check is a hand-written query on each side, compared in a spreadsheet, which is slow, is rarely repeated and stops at "the totals differ" without showing why.

Comparison tools exist ([idea.md §4](idea.md)), so comparison alone is not the pitch. Evenrow's claim is the path from a failing weekly total to the rows behind it. No users have been interviewed yet; SC-005 tests the demand.

## 3. Users

| Role | Goal | Main pain | Frequency |
|---|---|---|---|
| Data engineer | Prove a load or migration is right; fix it when it is not | Writes and maintains one-off comparison queries | Daily to weekly |
| Business user (finance, operations) | Trust a weekly or monthly figure | Cannot see why two figures differ | Weekly |
| Portfolio visitor (recruiter, engineer) | Judge the work quickly | Will not sign up or connect a database | Once, for about 2 minutes |

In releases 1 and 2 one account does both the engineer's and the business user's work.

## 4. Goals and non-goals

**Goals**
- Learn Rust, TypeScript and SQL engineering by hand-writing all of the code (SC-001).
- Have a public demo that shows the drill-through in under two minutes (SC-002, SC-003).
- Produce correct results: no false matches and no false mismatches on supported data types (SC-004).
- Find out whether anyone outside the project wants it (SC-005).

**Non-goals**
- Data sources other than Azure SQL Server and Databricks Unity Catalog.
- Multi-table joins and fuzzy matching.
- Changing or repairing data in either database.
- Approval workflows, single sign-on, SOC 2, an in-network agent, real payments.

## 5. Success metrics

| ID | Metric | Target | Measured by | By when |
|---|---|---|---|---|
| SC-001 | Code written by the owner, each unit explained in their own words | 100% of units | Unit note in the learning track | Each unit |
| SC-002 | Public demo live, with README and 2-minute video | Yes | Public URL | 31 August 2027 |
| SC-003 | First-time visitor gets from the demo's home page to the source rows of a failing week | 4 of 5 testers, under 2 minutes, unaided | Watched sessions | 31 August 2027 |
| SC-004 | Planted errors classified correctly in the test data | 100%, with 0 false mismatches | Automated suite | Every change |
| SC-005 | People outside the project who run it on their own data | At least 3 | Accounts with a completed run | 30 November 2027 |

## 6. Scope

- **MVP (release 1, August 2027):** FR-001 to FR-017. Connect both databases, set up a row-level or roll-up flow, run it, read the result, drill to source rows, and a no-login demo.
- **Later (release 2, October 2027):** FR-018 to FR-024. Schedules, plan limits, history retention, service principals, alerts, trends.
- **Later (release 3, January 2028):** FR-025 to FR-028. AI-assisted setup, likely-cause labels, sharing.
- **Out:** everything under non-goals.

## 7. Functional requirements

Priority maps to release: Must = release 1, Should = release 2, Could = release 3. The code in brackets is the ID in idea.md.

### FR-001 · Account and private workspace

- **Priority:** Must
- **Story:** As a user, I want my own account, so that only I can see my connections and results.
- **Acceptance criteria:**
  - AC1: Given a new email and a password of at least 12 characters, when I sign up and confirm the email, then I reach an empty home page.
  - AC2: Given a wrong password or an unknown email, when I log in, then I see the same error in both cases.
  - AC3: Given two accounts, when one requests a connection, flow or run belonging to the other, then the response is "not found".
- **Notes:** [A1]

### FR-002 · Connect Azure SQL Server

- **Priority:** Must
- **Story:** As a data engineer, I want to connect with a SQL login, so that Evenrow can read my source table.
- **Acceptance criteria:**
  - AC1: Given valid server, database and login details, when I save the connection, then it appears in my list and I can browse its schemas, tables and columns.
  - AC2: Given a wrong password, unreachable server or blocked firewall, when I test the connection, then I see which of the three it was, within 30 seconds.
  - AC3: Given a connection used by a flow, when I delete it, then I am told which flows use it and nothing is deleted.
- **Notes:** [A2] Service principal login is FR-021.

### FR-003 · Connect Databricks

- **Priority:** Must
- **Story:** As a data engineer, I want to connect with an access token, so that Evenrow can read my Unity Catalog table.
- **Acceptance criteria:**
  - AC1: Given a valid workspace address, warehouse and token, when I save the connection, then I can browse its catalogs, schemas, tables and columns.
  - AC2: Given an expired token or a warehouse I may not use, when I test the connection, then I see which it was.
  - AC3: Given a stopped warehouse, when I test the connection, then I see "warehouse starting" and the test waits up to 5 minutes before it fails.
- **Notes:** [A3] OAuth service principal is FR-022.

### FR-004 · Protected credentials

- **Priority:** Must
- **Story:** As a data engineer, I want my credentials hidden after saving, so that a leak of the app's pages does not leak my database.
- **Acceptance criteria:**
  - AC1: Given a saved connection, when I open or edit it, then the secret is shown only as "saved" and can be replaced but not read.
  - AC2: Given any response, log line or error message, when it is inspected, then it contains no secret.
  - AC3: Given a login that can write to the database, when I test the connection, then I see a warning that recommends read-only access.
- **Notes:** [A4] See NFR-003.

### FR-005 · Row-level flow

- **Priority:** Must
- **Story:** As a data engineer, I want to match two tables on key columns, so that I can prove a copy is exact.
- **Acceptance criteria:**
  - AC1: Given a source and a target table, when I pick 1 to 5 key columns and at least one compare column, then I can save the flow.
  - AC2: Given columns with the same name ignoring case, when I pick the tables, then they are paired for me and I can change any pair.
  - AC3: Given a pair of incompatible or unsupported types, when I try to save, then the pair is marked with the reason and saving is blocked.
  - AC4: Given a flow with past runs, when I edit it, then a new version is saved and past runs still show the version they used.
- **Notes:** [F1]

### FR-006 · Roll-up flow

- **Priority:** Must
- **Story:** As a business user, I want to compare daily rows with a weekly total, so that I can trust the summary.
- **Acceptance criteria:**
  - AC1: Given a source with a date and an amount, when I choose sum, count, min, max or average, a day, week or month period and a target column, then I can save the flow.
  - AC2: Given a weekly period ending on Saturday, when a source row is dated Sunday, then it counts towards the next Saturday's total.
  - AC3: Given optional grouping columns such as region, when I add them, then each period and group pair is compared separately.
  - AC4: Given source rows with an empty date, when the flow runs, then they are counted and shown as "not in any period", and the run does not pass.
- **Notes:** [F2] Example: `sales(order_id, order_date, amount)` against `weekly_sales(week_ending, total_amount)`.

### FR-007 · Comparison rules

- **Priority:** Must
- **Story:** As a data engineer, I want to say which differences do not matter, so that results show only real ones.
- **Acceptance criteria:**
  - AC1: Given a tolerance of 0.01, when values differ by exactly 0.01, then they match; at 0.02 they differ.
  - AC2: Given the text rules "ignore case" and "ignore outer spaces", when the values are "ABC " and "abc", then they match; with the rules off they differ.
  - AC3: Given the default empty-value rule, when both sides are empty they match and when one is empty they differ; "treat empty as zero" or "as blank text" can be chosen per column.
  - AC4: Given rounding to 2 decimals, when values are 1.005 and 1.01, then both round half away from zero and match.
- **Notes:** [F5] Rules are set per column pair. Key columns take text rules but no tolerance.

### FR-008 · Filters, date window and time zone

- **Priority:** Must
- **Story:** As a data engineer, I want to limit what is compared, so that late or irrelevant rows do not cause noise.
- **Acceptance criteria:**
  - AC1: Given a filter on either side (column, operator, value), when the flow runs, then only rows that pass it are compared.
  - AC2: Given a window of "last 30 days", when the flow runs, then the exact start and end used are shown in the result.
  - AC3: Given a time zone on a timestamp column, when a row is at 23:30 UTC and the zone is UTC+5:30, then it counts on the next calendar day.
  - AC4: Given a filter value containing SQL text, when the flow runs, then it is treated as plain data.
- **Notes:** [F5]

### FR-009 · Duplicate keys stop the comparison

- **Priority:** Must
- **Story:** As a data engineer, I want duplicate keys reported, so that I never read a result built on a wrong key.
- **Acceptance criteria:**
  - AC1: Given a repeated key on either side, when the flow runs, then the run ends as "failed: duplicate keys" with no match %.
  - AC2: Given such a run, when I open it, then I see how many keys repeat and the first 100 of them, with the side and count of each.
  - AC3: Given a roll-up flow, when several source rows share a period, then that is not a duplicate; a repeated period in the target is.
- **Notes:** [F6]

### FR-010 · Run on demand

- **Priority:** Must
- **Story:** As a user, I want to run a flow and follow it, so that I know when the answer is ready.
- **Acceptance criteria:**
  - AC1: Given a saved flow, when I press Run, then I see its state (queued, running with the current step, finished, failed) updated at least every 5 seconds.
  - AC2: Given a run in progress, when I press Run again, then no second run of that flow starts.
  - AC3: Given a lost connection or a restart of the app during a run, when I look again, then the run is "failed" with the reason and a Retry button.
  - AC4: Given a table over the row limit (1 million rows per side), when the run starts, then it stops before comparing and names the limit.
  - AC5: Given a running run, when I cancel it, then it ends as "cancelled" within 30 seconds.
- **Notes:** [R1] See NFR-002.

### FR-011 · Result summary

- **Priority:** Must
- **Story:** As a business user, I want one plain answer, so that I know whether to trust the report.
- **Acceptance criteria:**
  - AC1: Given a finished run, when I open it, then every key or period is exactly one of: matched, different, missing in target, missing in source, and the four counts add up to all distinct keys.
  - AC2: Given 98 matched keys of 100 distinct keys across both sides, when I open the run, then match % is 98.0%, and it never rounds up to 100%.
  - AC3: Given amount columns, when I open the run, then I see the net difference and the absolute difference.
  - AC4: Given no rows on either side, when the run ends, then it shows "no data", not a pass.
  - AC5: Given a pass threshold (default 100%), when match % is below it, then the result is "needs attention".
- **Notes:** [R3, R4] Match % = matched keys ÷ all distinct keys on either side.

### FR-012 · Result detail and export

- **Priority:** Must
- **Story:** As a data engineer, I want to see each difference side by side, so that I can fix it.
- **Acceptance criteria:**
  - AC1: Given a finished run, when I filter by different, missing in target, missing in source or by differing column, then only those keys are listed, 50 per page.
  - AC2: Given a different key, when I open it, then source and target values are side by side with the differing ones marked.
  - AC3: Given a keys-only flow, when I open a key, then its values are read from the databases at that moment and labelled with the read time and "may have changed since the run".
  - AC4: Given a filtered list, when I export it, then I get a CSV of that list in which text starting with `=`, `+`, `-` or `@` cannot run as a formula.
- **Notes:** [R5] In row-level flows matched keys are counted, not listed. At most 10,000 keys are listed per run; the counts are always complete.

### FR-013 · Drill through to source rows

- **Priority:** Must
- **Story:** As a business user, I want to open a wrong weekly total and see its rows, so that I can find the cause.
- **Acceptance criteria:**
  - AC1: Given a differing period, when I open it, then I see the source rows that make up its total, 50 per page, and their total equals the source figure or a notice says the data changed since the run.
  - AC2: Given the open period, when rows are listed, then I also see the difference, and rows whose amount equals it are highlighted as "worth checking".
  - AC3: Given a period missing in the target, when I open it, then I see its source rows; missing in the source, then I see that no source rows exist.
  - AC4: Given a connection that no longer works, when I open a period, then I see the reason and the stored totals stay visible.
- **Notes:** [R8] The standout feature. The target holds only a total, so the screen says these rows make up the source figure; it never claims a row is wrong.

### FR-014 · Choose what is stored

- **Priority:** Must
- **Story:** As a data engineer, I want to control what Evenrow keeps, so that sensitive values stay in my databases.
- **Acceptance criteria:**
  - AC1: Given a new flow, when I change nothing, then only keys, states and totals are stored.
  - AC2: Given "store a sample", when a run ends, then at most 1,000 mismatched keys keep their values, encrypted.
  - AC3: Given a flow switched back to keys only, when I confirm, then its stored samples are deleted.
- **Notes:** [R11] Keys can be sensitive themselves; the setting says so.

### FR-015 · Home page

- **Priority:** Must
- **Story:** As a user, I want all my flows on one page, so that I see problems first.
- **Acceptance criteria:**
  - AC1: Given several flows, when I open the home page, then each shows its last result, match % and last run time, with those needing attention first.
  - AC2: Given no flows, when I open the home page, then I see the next step to take and a link to the demo.
- **Notes:** [R6] Trends are FR-024.

### FR-016 · Demo without login

- **Priority:** Must
- **Story:** As a portfolio visitor, I want to try it without an account, so that I can judge it in two minutes.
- **Acceptance criteria:**
  - AC1: Given the public address, when I press "Try the demo", then I see sample flows and results without logging in.
  - AC2: Given the demo, when I open the failing week, then I reach the source rows with the planted error highlighted.
  - AC3: Given the demo, when I try to add a connection or change a flow, then I am told it is read-only and invited to sign up.
  - AC4: Given the backend is asleep or down, when I open the demo, then it still works.
- **Notes:** [idea.md §5.5] Planted errors: a late row, a duplicate, a rounding difference, a time zone shift, a missing load. All data is invented.

### FR-017 · Run history

- **Priority:** Must
- **Story:** As a data engineer, I want past runs, so that I can show when a problem began.
- **Acceptance criteria:**
  - AC1: Given a flow with runs, when I open its history, then I see each run's time, result, match %, duration and flow version, newest first.
  - AC2: Given a flow I delete, when I confirm, then its runs and stored values are deleted too.
- **Notes:** [R7] Release 1 keeps the last 20 runs per flow.

### FR-018 · History retention

- **Priority:** Should
- **Story:** As a user, I want to choose how many reports to keep, so that I control what is stored.
- **Acceptance criteria:**
  - AC1: Given a limit of 10, when an 11th run ends, then the oldest is deleted with its stored values.
  - AC2: Given a limit above my plan's, when I save, then I see the plan's maximum and nothing changes.
- **Notes:** [R7] Free keeps 8 reports (about 2 months of weekly runs) instead of 7 days; see Q-003.

### FR-019 · Scheduled runs

- **Priority:** Should
- **Story:** As a data engineer, I want flows to run by themselves, so that problems surface without me.
- **Acceptance criteria:**
  - AC1: Given a daily schedule at 07:00 in my time zone, when that time passes, then a run starts within 60 minutes and is marked "scheduled".
  - AC2: Given a missed start, when the scheduler next wakes, then exactly one catch-up run starts.
  - AC3: Given a schedule faster than my plan allows, when I save, then it is refused with the fastest allowed option.
  - AC4: Given 3 failed scheduled runs in a row, when the third ends, then the schedule pauses and the home page says so.
- **Notes:** [R2] Weekly and daily first; hourly needs hosting that stays awake (Q-002).

### FR-020 · Plan limits

- **Priority:** Should
- **Story:** As the owner, I want limits per plan, so that free use stays affordable.
- **Acceptance criteria:**
  - AC1: Given the Free plan with 5 flows, when I create a sixth, then I see the limit and nothing is created.
  - AC2: Given 3 manual runs of a flow this week on Free, when I press Run, then I see when the next one is available.
  - AC3: Given a changed limit in configuration, when a user next acts, then the new limit applies without a release.
- **Notes:** [idea.md §5.4] Free, Starter and Team as in idea.md. No billing.

### FR-021 · Azure SQL service principal

- **Priority:** Should
- **Story:** As a data engineer, I want to connect with an Entra service principal, so that I need no database password.
- **Acceptance criteria:**
  - AC1: Given a valid tenant, client and secret, when I test the connection, then it succeeds.
  - AC2: Given an expired secret, when a run starts, then it fails with "credential expired" and a link to the connection.
- **Notes:** [A2]

### FR-022 · Databricks service principal

- **Priority:** Should
- **Story:** As a data engineer, I want to connect with an OAuth service principal, so that runs do not depend on my personal token.
- **Acceptance criteria:**
  - AC1: Given a valid client and secret, when I test the connection, then it succeeds.
  - AC2: Given a run longer than the token's life, when the token expires, then it is renewed and the run continues.
- **Notes:** [A3]

### FR-023 · Email alerts

- **Priority:** Should
- **Story:** As a business user, I want an email when a check fails, so that I hear before my readers do.
- **Acceptance criteria:**
  - AC1: Given alerts on, when a scheduled run fails or falls below its threshold, then one email arrives within 10 minutes with the flow, result and link, and no data values.
  - AC2: Given a flow that keeps failing, when the next run fails too, then no further email is sent until it has passed once.
- **Notes:** [R10]

### FR-024 · Trends

- **Priority:** Should
- **Story:** As a business user, I want match % over time, so that I can see whether things are getting worse.
- **Acceptance criteria:**
  - AC1: Given at least 2 finished runs, when I open the flow or home page, then match % is charted over time.
  - AC2: Given failed runs, when the chart is drawn, then they appear as gaps with a marker, not as 0%.
- **Notes:** [R6]

### FR-025 · AI-assisted setup

- **Priority:** Could
- **Story:** As a business user, I want to describe the check in words, so that I need not know the columns.
- **Acceptance criteria:**
  - AC1: Given two tables and a sentence, when I ask for a suggestion, then I get proposed keys, column pairs, filters and period, each with a reason.
  - AC2: Given a suggestion that names a column that does not exist, when it is received, then it is rejected and never shown as valid.
  - AC3: Given the AI service is down, when I ask, then I am told and can continue by hand.
- **Notes:** [F3] See NFR-006.

### FR-026 · Suggestions are proven first

- **Priority:** Could
- **Story:** As a data engineer, I want suggestions tested on my data, so that I approve evidence and not a guess.
- **Acceptance criteria:**
  - AC1: Given a suggestion, when it is shown, then key uniqueness, share of unmatched keys and a trial result are shown with it.
  - AC2: Given an unapproved suggestion, when a schedule or Run is requested, then it does not run.
- **Notes:** [F4]

### FR-027 · Likely cause labels

- **Priority:** Could
- **Story:** As a business user, I want a likely cause, so that I know whom to ask.
- **Acceptance criteria:**
  - AC1: Given the five planted errors, when the run ends, then each gets the right label: late rows, duplicates, rounding, time zone shift, missing load.
  - AC2: Given a difference that fits no rule, when it is shown, then it says "no likely cause found".
- **Notes:** [R9] Fixed rules decide. "Duplicates" here means repeated source rows inside a period, not the repeated keys of FR-009.

### FR-028 · Share a flow

- **Priority:** Could
- **Story:** As a data engineer, I want to share a flow with a colleague, so that they read results without my credentials.
- **Acceptance criteria:**
  - AC1: Given an invited viewer, when they open the flow, then they see results but no connection details and cannot edit.
  - AC2: Given removed access, when they next load the page, then they see "not found".

## 8. Non-functional requirements

### NFR-001 · Correct comparison across databases

- **Category:** Correctness
- **Requirement:** For every supported type (integers, decimal, float, text, date, timestamp, true/false), equal values on both sides compare as equal and different ones as different, including empty values, negative numbers, non-Latin text, emoji and trailing spaces.
- **Verification:** Automated type suite against both real databases; its fixed cases run on every change.

### NFR-002 · No false pass

- **Category:** Reliability
- **Requirement:** A run that did not finish every step is never shown as a pass and never shows a match %.
- **Verification:** A test that interrupts a run at each step.

### NFR-003 · Protected secrets and read-only access

- **Category:** Security
- **Requirement:** Credentials and stored samples are encrypted at rest with a key kept outside the database. The app issues only read statements to user databases.
- **Verification:** Test on the stored bytes; test that every generated statement is a single SELECT; security review before release 1.

### NFR-004 · Tenant isolation

- **Category:** Security
- **Requirement:** No request can read or change another account's data.
- **Verification:** One cross-account test per endpoint, on every change.

### NFR-005 · Run time and memory

- **Category:** Performance
- **Requirement:** A run on 1 million rows per side with 0.1% differences ends in under 5 minutes and uses under 400 MB in the app.
- **Verification:** Benchmark on the hosted demo setup before each release. Time spent starting a stopped warehouse or paused database is excluded.

### NFR-006 · AI privacy

- **Category:** Privacy
- **Requirement:** Only table and column names, types, comments and the user's sentence go to the AI service, never row values. On an unpaid tier, only invented data is used.
- **Verification:** Test on the outgoing request; release 3 checklist.

### NFR-007 · Accessible and responsive

- **Category:** Accessibility
- **Requirement:** WCAG 2.2 AA; full keyboard use; state is never shown by colour alone. Reading results works from 375 px wide; editing flows from 1024 px.
- **Verification:** Automated check on every screen, plus a keyboard walk-through per release.

### NFR-008 · Audit log

- **Category:** Security
- **Requirement:** Every run and every change to a connection, flow or schedule is recorded with who, what and when, without secrets or data values.
- **Verification:** One test per recorded action.

### NFR-009 · Running cost

- **Category:** Cost
- **Requirement:** Release 1 runs at USD 0 per month outside active development; any paid service needs the owner's decision.
- **Verification:** Monthly check of each provider's usage page.

## 9. User flows

1. **Visitor sees the point (FR-016, FR-013).** Open site → Try the demo → home shows one flow needing attention → open it → open the failing week → see the source rows with the late one highlighted. If the backend is down, the demo still works.
2. **First check (FR-001 to FR-011).** Sign up → add the SQL Server connection → test (fails: the reason is shown, fix, retry) → add Databricks → new flow → choose type, tables, columns, rules → save → run → read the summary.
3. **Investigate a wrong week (FR-011 to FR-013).** Open the run → filter to "different" → open the week → review rows → export CSV. If the data has changed since the run, a notice says so; run again.
4. **Recover a failed run (FR-009, FR-010).** Open the failed run → read the reason → fix the connection or key → Retry.

## 10. Data and integrations

- **Data:** account email; connection details with secrets (encrypted); flow definitions; run results, which hold keys and totals by default and value samples only if chosen. Keys may be personal data. Deleting a flow or an account deletes everything under it.
- **Integrations:** Azure SQL Server and Databricks Unity Catalog (read only); an email service (release 2); an AI service (release 3).

## 11. Constraints and assumptions

- **Constraint:** solo builder, 15 to 20 hours a week, who writes all the code. AI may explain and review.
- **Constraint:** the owner chose the technology in idea.md §7: Rust backend, React and TypeScript frontend, free hosting tiers.
- **Constraint:** Databricks Free Edition does not allow commercial use, so charging anyone needs a paid workspace.
- **Constraint:** content has no deadline; about 100 articles and 200 posts are planned, and each is published only when the build gives it a real story.
- **Assumption:** about 14 of the weekly hours go to learning and building and about 3 to writing.
- **Assumption:** the owner is comfortable with SQL and new to Rust, TypeScript and React (the last two confirmed).
- **Assumption:** the interface is English only and light theme only in release 1.

## 12. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| The two databases hash the same value differently | H | H | Prove it in phase 1, before any backend is built on it |
| Tolerances weaken hashing, because values within tolerance can still hash differently | M | M | Hash the tolerance-sized step a value falls in, then check the rest by value (SPEC §8.2); measure in the same spike |
| Learning Rust slows delivery | H | M | Rust starts in week 1 through the spike; one service; re-plan at each phase end |
| Rust drivers fail on login or data types | M | H | Same spike; keep the driver replaceable |
| Free tiers sleep, pause or run out | H | M | The demo runs without the backend |
| Writing crowds out building | M | M | Writing capped at about 3 hours a week |
| Nobody trusts a new service with database access | M | H | Ask 5 possible users before release 2 |

## 13. Release plan

| Milestone | Contents (FR IDs) | Target date |
|---|---|---|
| Clickable demo on sample data | FR-016, with the screens of FR-005 to FR-015 | 15 April 2027 |
| Release 1 (MVP) | FR-001 to FR-017 | 31 August 2027 |
| Release 2 | FR-018 to FR-024 | 31 October 2027 |
| Release 3 | FR-025 to FR-028 | 31 January 2028 |

Dates are estimates at 14 build hours a week and are reviewed at the end of each phase.

## 14. Open questions

| ID | Question | Blocking? | Default assumed | Owner | Status |
|---|---|---|---|---|---|
| Q-001 | Can a Databricks Free Edition workspace issue a service principal secret? | No (release 2) | Access token only | Owner | Open |
| Q-002 | Pay for hosting that stays awake in release 2? | No (release 2) | No; weekly and daily schedules only | Owner | Open |
| Q-003 | Free history: count of reports or days? idea.md's 7 days keeps about one weekly report | No (release 2) | Count: 8 reports | Owner | Open |
| Q-004 | Is the name "Evenrow" free to use (domain, trademark)? | No | Yes | Owner | Open |
| Q-005 | Will the repository be public from day one? | No | Yes, for the portfolio and free CI | Owner | Answered: yes, 2026-12-22 |

## 15. Changelog

| Date | Version | Change | Why |
|---|---|---|---|
| 2026-12-22 | 0.1 | Initial draft from idea.md | — |
| 2026-12-22 | 0.1 | Moved from first release to release 2: schedules, plan limits, retention setting, both service principals, trends | Part-time hours, not 6 full-time months |
| 2026-12-22 | 0.1 | Demo mode moved ahead of AI setup | It was P0 but planned after a P1 feature |
| 2026-12-22 | 0.1 | Settled: live re-reading for keys-only flows, duplicate keys against duplicate rows, what drill-through may claim, "no data" is not a pass | Gaps in idea.md |
| 2026-12-22 | 0.2 | Release 1 moved from 30 June to 31 August 2027; matched row-level keys counted, not listed; list capped at 10,000 keys | Owner is new to TypeScript and React; units and learning add up to about 446 hours, plus about four weeks of slack; storage limit |
