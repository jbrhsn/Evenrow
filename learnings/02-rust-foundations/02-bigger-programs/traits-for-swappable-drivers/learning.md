---
title: "Traits For Swappable Drivers"
section: "Rust Foundations"
module: "Bigger Programs"
chapter: "Traits For Swappable Drivers"
position: "1 of 2"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U16 of the development plan."
builds_on: ["Modelling With Enums And Errors"]
enables: []
prev: "Modelling With Enums And Errors"
next: "Async Without Surprises"
status: "todo"
tier_reached: "none"
tags: []
---

# Traits For Swappable Drivers

> Rust Foundations › Bigger Programs · chapter 1 of 2
>
> **Section arc:** Learn just enough Rust for each unit, by building the tool the unit needs.
>
> **Module arc:** From one tool to code that waits, swaps parts and stays readable.
>
> **This chapter serves:** Unit U16 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Two databases and a test fake must look the same to the engine.

**Depth required:** Trait design and dynamic dispatch; generics only as far as needed.

**Assumes you already have:** Modelling With Enums And Errors

**Completion check:** Define a trait with three implementations, one a fake, and test code that uses it without a database.

**Estimated effort:** about 4 hours, before U16

**Topics to cover:**

1. **Traits and implementations**
2. **Generics or dyn**
3. **Async in traits**
4. **Fakes for tests**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Modelling With Enums And Errors](../../01-first-programs/modelling-with-enums-and-errors/learning.md)

**Next:** [Async Without Surprises](../async-without-surprises/learning.md)
