---
title: "Building SQL Safely"
section: "A Rust Service"
module: "Handling Danger"
chapter: "Building SQL Safely"
position: "2 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U20 of the development plan."
builds_on: ["Same Text From Both Engines", "Traits For Swappable Drivers"]
enables: []
prev: "Keeping Secrets"
next: "Background Runs That Recover"
status: "todo"
tier_reached: "none"
tags: []
---

# Building SQL Safely

> A Rust Service › Handling Danger · chapter 2 of 3
>
> **Section arc:** Turn the tool into a service that strangers can use safely.
>
> **Module arc:** From secrets and hostile input to runs that stop halfway.
>
> **This chapter serves:** Unit U20 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Evenrow writes SQL from what people type.

**Depth required:** Names, parameters and one statement shape; no general query builder.

**Assumes you already have:** Same Text From Both Engines, Traits For Swappable Drivers

**Completion check:** Given a hostile table name and filter value, show the SQL that is sent and why neither can escape.

**Estimated effort:** about 4 hours, before U20

**Topics to cover:**

1. **Names or values**
2. **Quoting in both dialects**
3. **Parameters**
4. **Testing with random rules**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Keeping Secrets](../keeping-secrets/learning.md)

**Next:** [Background Runs That Recover](../background-runs-that-recover/learning.md)
