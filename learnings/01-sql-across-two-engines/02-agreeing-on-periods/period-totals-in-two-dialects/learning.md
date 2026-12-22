---
title: "Period Totals In Two Dialects"
section: "SQL Across Two Engines"
module: "Agreeing On Periods"
chapter: "Period Totals In Two Dialects"
position: "1 of 1"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U22 of the development plan."
builds_on: ["Same Text From Both Engines"]
enables: []
prev: "Finding Differences With Buckets"
next: "A Small Command-Line Tool"
status: "todo"
tier_reached: "none"
tags: []
---

# Period Totals In Two Dialects

> SQL Across Two Engines › Agreeing On Periods · chapter 1 of 1
>
> **Section arc:** Start from the language you know and find out where two databases disagree about it.
>
> **Module arc:** From single rows to the totals a business reads.
>
> **This chapter serves:** Unit U22 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** A row in the wrong week makes two correct systems disagree.

**Depth required:** Day, week and month grains with time zones; no fiscal calendars.

**Assumes you already have:** Same Text From Both Engines

**Completion check:** Write both queries for sales by week ending Saturday in Stockholm time, and prove with a 23:30 UTC row that they agree.

**Estimated effort:** about 4 hours, before U22

**Topics to cover:**

1. **Week ends without session settings**
2. **Time zone names and summer time**
3. **Windows time zone names**
4. **Date ranges an index can use**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Finding Differences With Buckets](../../01-agreeing-on-values/finding-differences-with-buckets/learning.md)

**Next:** [A Small Command-Line Tool](../../../02-rust-foundations/01-first-programs/a-small-command-line-tool/learning.md)
