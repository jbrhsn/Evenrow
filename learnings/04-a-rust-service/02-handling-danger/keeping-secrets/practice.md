---
title: "Practice — Keeping Secrets"
section: "A Rust Service"
module: "Handling Danger"
chapter: "Keeping Secrets"
position: "1 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U16 of the development plan."
builds_on: ["PostgreSQL With SQLx"]
enables: []
prev: "Login Checks And Ownership"
next: "Building SQL Safely"
status: "todo"
tier_reached: "none"
tags: []
---

# Practice — Keeping Secrets

> A Rust Service › Handling Danger · chapter 1 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From secrets and hostile input to runs that stop halfway.
>
> **This chapter serves:** Unit U16 of the development plan.

**This file's job:** Tasks you do, not read. Each one should be small enough to finish in a sitting.

**Chapter purpose:** Users hand over database passwords.

**Topics in scope:** AES-GCM and nonces, Binding data to its owner, Keys outside the database, Types that hide values

**Depth target:** Correct use of AES-GCM and key handling; no home-made cryptography.

**Completion check:** Encrypt a password so that a copied row cannot be decrypted for another user, and keep it out of the logs.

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

**Previous:** [Login Checks And Ownership](../../01-requests-and-data/login-checks-and-ownership/learning.md)

**Next:** [Building SQL Safely](../building-sql-safely/learning.md)
