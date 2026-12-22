# UI/UX: Evenrow

- **Status:** Approved, 2026-12-22
- **Version:** 0.1
- **Updated:** 2026-12-22
- **Implements:** [PRD](PRD.md) v0.1
- **Mockups:** [wireframes.html](wireframes.html) (open in any browser)

Covers release 1. Screens for schedules, limits, alerts, trends, AI setup and sharing are added when releases 2 and 3 are planned.

## 1. Experience goals

- **Answer first.** A result opens with one figure and one plain sentence; tables come after.
- **One press from a wrong total to its rows.** Nothing sits between them.
- **Say only what is known.** "Worth checking", never "wrong". A failed run shows no percentage.
- **No SQL and no jargon** on any screen a business user reads.
- **Two minutes to the point.** A visitor understands the product from the landing page picture and one click.

## 2. Users, devices and context

| Role (PRD §3) | Main device | Where and when they use it | What they need first |
|---|---|---|---|
| Data engineer | Laptop | At work, after a load | What broke, and the rows |
| Business user | Laptop | Before sending a weekly report | Whether the figure can be trusted |
| Portfolio visitor | Phone or laptop | From a post or CV link | The point, without an account |

Desktop first for setting up. Reading results and the demo must also work on a phone.

## 3. Information architecture

```mermaid
flowchart TD
  s1["SCR-01 Landing"] --> s3["SCR-03 Home"]
  s1 --> s2["SCR-02 Log in"] --> s3
  s3 --> s4["SCR-04 Connections"] --> s5["SCR-05 Add connection"]
  s3 --> s6["SCR-06 New flow: tables"] --> s7["SCR-07 New flow: rules"]
  s7 --> s9["SCR-09 Run result"]
  s3 --> s8["SCR-08 Flow and history"] --> s9
  s9 --> s10["SCR-10 Compare one row"]
  s9 --> s11["SCR-11 Rows behind a total"]
  s3 --> s11
```

- **Navigation:** left card with Home, Connections, New flow; a bottom bar on phones. Breadcrumbs from SCR-08 down.
- **Entry points:** landing page, demo link in posts, direct link to a run.

## 4. Screen inventory

| ID | Screen | Purpose | Roles | Serves |
|---|---|---|---|---|
| SCR-01 | Landing | Show the point; start the demo | Visitor | FR-016 |
| SCR-02 | Sign up and log in | Get a private workspace | All | FR-001 |
| SCR-03 | Home | Show problems first | All | FR-015, FR-016 |
| SCR-04 | Connections | See and manage connections | Engineer | FR-002, FR-003, FR-004 |
| SCR-05 | Add a connection | Connect and test | Engineer | FR-002, FR-003, FR-004 |
| SCR-06 | New flow: what to compare | Choose type and tables | Engineer | FR-005, FR-006 |
| SCR-07 | New flow: rules | Columns, period, rules, storage | Engineer | FR-005, FR-006, FR-007, FR-008, FR-014 |
| SCR-08 | Flow and history | Run, review, delete | All | FR-010, FR-017 |
| SCR-09 | Run result | Read the answer | All | FR-009, FR-010, FR-011, FR-012 |
| SCR-10 | Compare one row | Side-by-side values | Engineer | FR-012 |
| SCR-11 | Rows behind a total | Find the cause | All | FR-013 |

## 5. Interaction flows

### Flow 1: Visitor sees the point (FR-016, FR-013)

1. SCR-01: press **Try the demo**, or press the red week in the picture.
2. SCR-03: the first card names the flow that needs attention. Press the red week.
3. SCR-11: the highlighted row equals the difference.
4. Pressing any change action in the demo opens "The demo is read-only" with **Create an account**.

### Flow 2: First check (FR-001 to FR-011)

1. SCR-02 → SCR-03 empty → **Add a connection** → SCR-05.
2. SCR-05: test. Failure names the cause and fix; the form keeps its values. Repeat for the second database.
3. SCR-06: choose the type and tables. An expired token links back to SCR-05.
4. SCR-07: set rules, check the plain sentence, **Save and run**.
5. SCR-09 running → result.

### Flow 3: Investigate a wrong week (FR-011 to FR-013)

1. SCR-09: read the sentence, press **See the rows** → SCR-11.
2. SCR-11: start with the highlighted row; export if needed.
3. If the source changed since the run, a notice says so and offers **Run again**.

### Flow 4: Recover a failed run (FR-009, FR-010)

1. SCR-09 failed or duplicate keys: read the reason.
2. Fix the connection (SCR-05) or key (SCR-07), then **Retry**.

## 6. Screens

### SCR-01 · Landing

- **Layout:** logo and log in; headline; two actions; the period row as the picture.
- **Content:** "See which rows broke your total." Primary action: **Try the demo**.
- **States:** one state; it is static and needs no server.
- **Interactions:** the red week opens the demo's SCR-11.
- **Small screens:** single column; the period row scrolls sideways.

### SCR-02 · Sign up and log in

- **Layout:** one centred card on the navy band.
- **Content:** email, password. Primary action: **Log in** or **Create account**.
- **States:** log in · sign up · check email · error (same text for both causes) · loading (button shows progress).
- **Interactions:** success goes to SCR-03. Password rule is shown before typing.
- **Small screens:** unchanged.

### SCR-03 · Home

- **Layout:** navy band with four count tiles; card for the most urgent flow with its period row; list of all flows.
- **Content:** source → target under each flow name. Primary action: **New flow**. In the demo, a "Demo data" badge.
- **States:** empty (add a connection, or see the demo) · loading · error with retry · filled.
- **Interactions:** order is failed or needs attention, then passed, newest first. Flow name opens SCR-08; the red week opens SCR-11.
- **Small screens:** tiles two by two; tables scroll sideways inside their card.

### SCR-04 · Connections

- **Layout:** table of connections.
- **Content:** name, type, last test, used by. Primary action: **Add connection**.
- **States:** empty · loading · error · filled · delete blocked (names the flows).
- **Interactions:** Edit opens SCR-05 with the secret shown as "saved".
- **Small screens:** table scrolls sideways.

### SCR-05 · Add a connection

- **Layout:** form card; help card beside it.
- **Content:** type choice, then its fields. Primary action: **Save connection**.
- **States:** default · Databricks · testing · test failed (firewall, password, unreachable, expired token, warehouse) · warehouse starting · login can write (warning).
- **Interactions:** Test never clears the form. Saving after a failed test is allowed and marked.
- **Small screens:** help card moves below.

### SCR-06 · New flow: what to compare

- **Layout:** two type cards; source and target side by side.
- **Content:** "Row by row" and "Rows to a total". Primary action: **Continue**.
- **States:** default · no connection for one side · loading · error with a link to fix.
- **Interactions:** choosing a table lists its columns.
- **Small screens:** editing is meant for 1024 px and wider; it stacks but is not optimised.

### SCR-07 · New flow: rules

- **Layout:** total builder or column pairs; rules card; actions.
- **Content:** one sentence restates the rule in plain words. Primary action: **Save and run**.
- **States:** rows to a total · row by row · error (the pair is marked, saving blocked) · saving.
- **Interactions:** same-name columns are paired in advance. Storage defaults to keys and totals only.
- **Small screens:** as SCR-06.

### SCR-08 · Flow and history

- **Layout:** runs table; rule summary beside it.
- **Content:** result, match %, duration, version. Primary action: **Run now**.
- **States:** empty · loading · error · filled · confirm delete (names what is lost).
- **Interactions:** Run now opens SCR-09. While a run is active the button reads "View run".
- **Small screens:** summary moves below.

### SCR-09 · Run result

- **Layout:** large match %, one sentence, period row (roll-ups), counts; differences; table with filters.
- **Content:** Primary action: **See the rows** (roll-up) or **Compare** (row by row).
- **States:** finished · row by row · running with steps · cancelled · duplicate keys · failed with reason · no data · loading.
- **Interactions:** updates itself while running. Match % is cut, never rounded up.
- **Small screens:** figures stack; tables scroll sideways.

### SCR-10 · Compare one row

- **Layout:** notice with read time; four-column table.
- **Content:** source and target values, differing ones bold and marked. Primary action: **Back to the list**.
- **States:** default · values match now · loading · error (stored result unchanged).
- **Interactions:** **Next difference** moves on without going back.
- **Small screens:** table scrolls sideways.

### SCR-11 · Rows behind a total

- **Layout:** source, target, difference; hint; rows, 50 per page.
- **Content:** the row that equals the difference comes first. Primary action: **Back to result**; Export CSV second.
- **States:** default · source changed since the run · missing in source · loading · error (stored totals stay).
- **Interactions:** if no row equals the difference, the hint is left out, not replaced by a guess.
- **Small screens:** figures stack; table scrolls sideways.

## 7. Visual style

- **Direction:** three reference images from the owner (a shipment manager, a bank account page, an analytics dashboard): white rounded cards on pale grey, a left menu with a filled active item, a deep colour band behind the top of the page, large light numerals, soft shadows, a dotted timeline with one highlighted date. In the owner's choice: "same layout, different accent".
- **Source:** the references for layout and feel; navy instead of their red is the agent's pick, because red must mean failure and green must mean matched.
- **Signature:** the *even row*. Periods that agree sit on a dotted line; one that does not drops below it as a red pill with its difference. It appears on SCR-01, SCR-03 and SCR-09 and nowhere as decoration.
- **Theme:** light only in release 1.
- **Density:** comfortable around figures, compact in tables.

| Token | Value | Use |
|---|---|---|
| `--color-bg` | `#f4f6fa` | page |
| `--color-surface` | `#ffffff` | cards, inputs |
| `--color-border` | `#e1e6ee` | dividers |
| `--color-text` | `#16233a` | text |
| `--color-muted` | `#59667a` | secondary text |
| `--color-primary` | `#1b3a6b` | actions, active menu item, band |
| `--color-primary-deep` | `#122a50` | top of the band |
| `--color-on-primary` | `#ffffff` | text on navy |
| `--color-on-band` | `#cfdbef` | secondary text on navy |
| `--color-match` / `-bg` | `#17724a` / `#e6f4ed` | matched, passed |
| `--color-danger` / `-bg` | `#b3261e` / `#fdecea` | different, needs attention, failed |
| `--color-target` / `-bg` | `#8a5300` / `#fdf1dc` | missing in target, warnings, worth checking |
| `--color-source` / `-bg` | `#6240b0` / `#efeafb` | missing in source, focus ring |
| `--font-body` | Figtree, then system fonts | everything; figures use tabular numbers |
| `--radius` / `--radius-sm` | 14px / 8px | cards / controls |
| `--space` | 4, 8, 12, 16, 24, 32 px | spacing |
| `--shadow` | `0 6px 24px rgb(18 42 80 / 0.08)` | cards |

- **Layout system:** 196 px menu plus fluid content, 1200 px maximum; phone layout below 640 px.
- **Imagery and icons:** no photos or illustrations. States use a sign and a word: ✓ ≠ → ← ✕.

## 8. Components

| Component | Variants and states | Used on |
|---|---|---|
| Button | primary, secondary, on-band, danger; hover, focus, disabled, busy | all |
| State chip | matched, different, missing in target, missing in source, passed, needs attention, failed, no data | SCR-03, 04, 07 to 11 |
| Even row | all matched, one off, several off, missing period (hollow, dashed), 1 to 31 periods | SCR-01, 03, 09 |
| Count tile | number, label | SCR-03 |
| Figure | label, value, negative | SCR-09, 11 |
| Data table | sorted, highlighted row, paged, empty | SCR-03, 04, 07 to 11 |
| Notice | neutral, warning, error | all |
| Choice card | selected, unselected | SCR-05, 06 |
| Run steps | done, current, waiting | SCR-09 |
| Demo badge | – | SCR-03 to 11 in demo |

## 9. Accessibility

- **Target:** WCAG 2.2 AA.
- **Contrast:** every text pair in §7 is between 5.2:1 and 14.5:1.
- **Keyboard:** every action reachable, visible focus, logical order.
- **Even row:** an ordered list with a spoken label per period; the same facts are in the table below it.
- **Forms:** visible labels, errors tied to their field, nothing conveyed by colour alone.
- **Motion:** honours reduced-motion settings.

## 10. Content and microcopy

- **Voice:** plain, short, second person. "Source" and "target" are the only technical words on result screens.
- **Errors:** what happened, whether anything was lost, what to do next.
- **Empty states:** what will appear and the action that fills it.
- **Numbers:** differences are target minus source, with a real minus sign and thousands separators.

## 11. Mock data

A made-up homeware shop, Harbour & Pine. "Today" is 22 December 2026. The mockups, the phase 1 and 2 builds and the public demo all use it.

| Entity | Sample records | Edge cases to show |
|---|---|---|
| Connection | Harbour SQL; Lakehouse | Old staging: password refused |
| Weekly sales report | 12 weeks to 19 Dec, 11 match; week to 12 Dec: 48,210.50 against 46,960.50 | **Late row:** SO-10482, 1,250.00, ordered 12 Dec 23:41, loaded 14 Dec |
| Daily shipments | 30 days, 28 match | **Time zone shift:** two neighbouring days off by equal, opposite amounts |
| Daily payments | 30 days, 29 match | **Missing load:** one day missing in target |
| Monthly refunds | 6 months | **Duplicate:** October twice and November three times in the target; run fails |
| Invoices copy | 18,402 keys: 18,395 matched, 3 different, 4 missing in target | **Rounding:** 219.585 against 219.58; threshold 99.9%, so it passes |
| Customers copy | 24,816 keys, all match | Non-Latin and accented names, such as Östra Kafferosteriet |

## 12. Changelog

| Date | Version | Change | Why |
|---|---|---|---|
| 2026-12-22 | 0.1 | Initial draft | — |
