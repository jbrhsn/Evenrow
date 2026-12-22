---
title: "Modelling With Enums And Errors"
section: "Rust Foundations"
module: "First Programs"
chapter: "Modelling With Enums And Errors"
position: "3 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U03 of the development plan."
builds_on: ["Ownership And Borrowing"]
enables: []
prev: "Ownership And Borrowing"
next: "Traits For Swappable Drivers"
status: "todo"
tier_reached: "none"
tags: []
---

# Modelling With Enums And Errors

> Rust Foundations › First Programs · chapter 3 of 3
>
> **Section arc:** Learn just enough Rust for each unit, by building the tool the unit needs.
>
> **Module arc:** From an empty folder to a tool that fails politely.
>
> **This chapter serves:** Unit U03 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** A wrong state that cannot be written down cannot happen.

**Depth required:** Enums, matching, Option, Result and one error type per module.

**Assumes you already have:** Ownership And Borrowing

**Completion check:** Model the five run states so that a failed run cannot hold a match %, and return errors without unwrap.

**Estimated effort:** about 5 hours, before U03

**Topics to cover:**

1. **Structs and enums**
2. **Exhaustive matching**
3. **Option and Result**
4. **The ? operator and error types**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Ownership And Borrowing](../ownership-and-borrowing/learning.md)

**Next:** [Traits For Swappable Drivers](../../02-bigger-programs/traits-for-swappable-drivers/learning.md)
