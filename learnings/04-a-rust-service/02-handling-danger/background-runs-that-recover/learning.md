---
title: "Background Runs That Recover"
section: "A Rust Service"
module: "Handling Danger"
chapter: "Background Runs That Recover"
position: "3 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U21 of the development plan."
builds_on: ["Async Without Surprises", "PostgreSQL With SQLx"]
enables: []
prev: "Building SQL Safely"
next: "Tests Across Two Databases"
status: "todo"
tier_reached: "none"
tags: []
---

# Background Runs That Recover

> A Rust Service › Handling Danger · chapter 3 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From secrets and hostile input to runs that stop halfway.
>
> **This chapter serves:** Unit U21 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** A half-finished run that looks like a pass is the worst result.

**Depth required:** One worker with its queue in PostgreSQL; no message broker.

**Assumes you already have:** Async Without Surprises, PostgreSQL With SQLx

**Completion check:** Stop the program during each step of a run and show that every run ends as failed, none as passed.

**Estimated effort:** about 5 hours, before U21

**Topics to cover:**

1. **States and transitions**
2. **A queue in PostgreSQL**
3. **Heartbeats**
4. **Cancelling in the database**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Building SQL Safely](../building-sql-safely/learning.md)

**Next:** [Tests Across Two Databases](../../../05-proving-and-shipping/01-evidence/tests-across-two-databases/learning.md)
