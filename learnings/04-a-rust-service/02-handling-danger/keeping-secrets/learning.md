---
title: "Keeping Secrets"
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

# Keeping Secrets

> A Rust Service › Handling Danger · chapter 1 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From secrets and hostile input to runs that stop halfway.
>
> **This chapter serves:** Unit U16 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Users hand over database passwords.

**Depth required:** Correct use of AES-GCM and key handling; no home-made cryptography.

**Assumes you already have:** PostgreSQL With SQLx

**Completion check:** Encrypt a password so that a copied row cannot be decrypted for another user, and keep it out of the logs.

**Estimated effort:** about 3 hours, before U16

**Topics to cover:**

1. **AES-GCM and nonces**
2. **Binding data to its owner**
3. **Keys outside the database**
4. **Types that hide values**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Login Checks And Ownership](../../01-requests-and-data/login-checks-and-ownership/learning.md)

**Next:** [Building SQL Safely](../building-sql-safely/learning.md)
