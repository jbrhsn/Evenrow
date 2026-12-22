---
title: "Async Without Surprises"
section: "Rust Foundations"
module: "Bigger Programs"
chapter: "Async Without Surprises"
position: "2 of 2"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U14 of the development plan."
builds_on: ["Ownership And Borrowing"]
enables: []
prev: "Traits For Swappable Drivers"
next: "JavaScript And TypeScript Basics"
status: "todo"
tier_reached: "none"
tags: []
---

# Async Without Surprises

> Rust Foundations › Bigger Programs · chapter 2 of 2
>
> **Section arc:** Learn just enough Rust for each unit, by building the tool the unit needs.
>
> **Module arc:** From one tool to code that waits, swaps parts and stays readable.
>
> **This chapter serves:** Unit U14 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** The service waits on databases far more than it computes.

**Depth required:** Using Tokio well; not how executors work inside.

**Assumes you already have:** Ownership And Borrowing

**Completion check:** Run two slow queries at once with a time limit, cancel both, and show that nothing keeps running.

**Estimated effort:** about 5 hours, before U14

**Topics to cover:**

1. **Futures and await**
2. **Tasks and Send**
3. **Time limits and cancelling**
4. **Blocking by accident**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Traits For Swappable Drivers](../traits-for-swappable-drivers/learning.md)

**Next:** [JavaScript And TypeScript Basics](../../../03-typescript-and-react/01-the-language/javascript-and-typescript-basics/learning.md)
