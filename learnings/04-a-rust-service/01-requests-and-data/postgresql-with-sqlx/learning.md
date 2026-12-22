---
title: "PostgreSQL With SQLx"
section: "A Rust Service"
module: "Requests And Data"
chapter: "PostgreSQL With SQLx"
position: "2 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U14 of the development plan."
builds_on: ["HTTP Endpoints With Axum"]
enables: []
prev: "HTTP Endpoints With Axum"
next: "Login Checks And Ownership"
status: "todo"
tier_reached: "none"
tags: []
---

# PostgreSQL With SQLx

> A Rust Service › Requests And Data · chapter 2 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From a health check to private data.
>
> **This chapter serves:** Unit U14 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Flows, runs and results must survive a restart.

**Depth required:** Queries, transactions, migrations and indexes; no ORM.

**Assumes you already have:** HTTP Endpoints With Axum

**Completion check:** Add a table by migration, write to two tables in one transaction, and show the index a list query uses.

**Estimated effort:** about 5 hours, before U14

**Topics to cover:**

1. **Checked queries**
2. **Migrations**
3. **Transactions**
4. **Indexes and partial unique indexes**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [HTTP Endpoints With Axum](../http-endpoints-with-axum/learning.md)

**Next:** [Login Checks And Ownership](../login-checks-and-ownership/learning.md)
