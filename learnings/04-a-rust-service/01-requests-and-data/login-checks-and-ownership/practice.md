---
title: "Practice — Login Checks And Ownership"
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

# Practice — Login Checks And Ownership

> A Rust Service › Requests And Data · chapter 3 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From a health check to private data.
>
> **This chapter serves:** Unit U15 of the development plan.

**This file's job:** Tasks you do, not read. Each one should be small enough to finish in a sitting.

**Chapter purpose:** The worst bug here is one user reading another's data.

**Topics in scope:** What a token proves, Keys and expiry, Owner in every query, 404 instead of 403

**Depth target:** Checking tokens and ownership; not building a login system.

**Completion check:** Reject an expired, a forged and a foreign token, and show a test that fails if a query forgets its owner.

Before filling this file, read the [full chapter brief](learning.md#brief) for topic coverage, depth, and prerequisites. Keep this activity within that assignment.

## Task 1

**Task:**

**Tier:** <!-- junior | senior -->

**What done looks like:**

**What I actually did:**

**What broke:**

## Task 2

**Task:**

**Tier:** <!-- junior | senior -->

**What done looks like:**

**What I actually did:**

**What broke:**

---

**This chapter:** [learning](learning.md) · [examples](examples.md)

**Previous:** [PostgreSQL With SQLx](../postgresql-with-sqlx/learning.md)

**Next:** [Keeping Secrets](../../02-handling-danger/keeping-secrets/learning.md)
