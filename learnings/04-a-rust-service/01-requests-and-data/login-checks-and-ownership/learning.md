---
title: "Login Checks And Ownership"
section: "A Rust Service"
module: "Requests And Data"
chapter: "Login Checks And Ownership"
position: "3 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U15 of the development plan."
builds_on: ["PostgreSQL With SQLx"]
enables: []
prev: "PostgreSQL With SQLx"
next: "Keeping Secrets"
status: "todo"
tier_reached: "none"
tags: []
---

# Login Checks And Ownership

> A Rust Service › Requests And Data · chapter 3 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From a health check to private data.
>
> **This chapter serves:** Unit U15 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** The worst bug here is one user reading another's data.

**Depth required:** Checking tokens and ownership; not building a login system.

**Assumes you already have:** PostgreSQL With SQLx

**Completion check:** Reject an expired, a forged and a foreign token, and show a test that fails if a query forgets its owner.

**Estimated effort:** about 4 hours, before U15

**Topics to cover:**

1. **What a token proves**
2. **Keys and expiry**
3. **Owner in every query**
4. **404 instead of 403**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [PostgreSQL With SQLx](../postgresql-with-sqlx/learning.md)

**Next:** [Keeping Secrets](../../02-handling-danger/keeping-secrets/learning.md)
