---
title: "Tests Across Two Databases"
section: "Proving And Shipping"
module: "Evidence"
chapter: "Tests Across Two Databases"
position: "1 of 2"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U28 of the development plan."
builds_on: ["Hashes That Agree"]
enables: []
prev: "Background Runs That Recover"
next: "Measuring Time And Memory"
status: "todo"
tier_reached: "none"
tags: []
---

# Tests Across Two Databases

> Proving And Shipping › Evidence · chapter 1 of 2
>
> **Section arc:** Show that it works, then show it to people.
>
> **Module arc:** From tests to numbers.
>
> **This chapter serves:** Unit U28 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Correctness against real engines cannot be faked.

**Depth required:** Which checks run when; no load testing.

**Assumes you already have:** Hashes That Agree

**Completion check:** Plan which tests run on each push and which at night, and defend it on time, cost and risk.

**Estimated effort:** about 3 hours, before U28

**Topics to cover:**

1. **Fixed expected values**
2. **Containers in CI**
3. **Nightly runs**
4. **Failures nobody notices**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Background Runs That Recover](../../../04-a-rust-service/02-handling-danger/background-runs-that-recover/learning.md)

**Next:** [Measuring Time And Memory](../measuring-time-and-memory/learning.md)
