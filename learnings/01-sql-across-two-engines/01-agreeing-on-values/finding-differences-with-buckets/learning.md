---
title: "Finding Differences With Buckets"
section: "SQL Across Two Engines"
module: "Agreeing On Values"
chapter: "Finding Differences With Buckets"
position: "3 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U04 of the development plan."
builds_on: ["Hashes That Agree"]
enables: []
prev: "Hashes That Agree"
next: "Period Totals In Two Dialects"
status: "todo"
tier_reached: "none"
tags: []
---

# Finding Differences With Buckets

> SQL Across Two Engines › Agreeing On Values · chapter 3 of 3
>
> **Section arc:** Start from the language you know and find out where two databases disagree about it.
>
> **Module arc:** From how each engine writes a value down to finding the rows that differ.
>
> **This chapter serves:** Unit U04 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Fetching a million rows to find a thousand changes wastes the databases' work.

**Depth required:** Enough to choose a bucket count and explain the worst case.

**Assumes you already have:** Hashes That Agree

**Completion check:** Given row counts and a change rate, estimate how many rows are fetched for 256 and 4,096 buckets, then check with a query.

**Estimated effort:** about 4 hours, before U04

**Topics to cover:**

1. **Hash buckets**
2. **Sums that ignore order**
3. **Tolerance steps**
4. **When it stops paying off**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Hashes That Agree](../hashes-that-agree/learning.md)

**Next:** [Period Totals In Two Dialects](../../02-agreeing-on-periods/period-totals-in-two-dialects/learning.md)
