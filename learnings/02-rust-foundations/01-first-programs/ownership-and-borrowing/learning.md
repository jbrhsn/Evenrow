---
title: "Ownership And Borrowing"
section: "Rust Foundations"
module: "First Programs"
chapter: "Ownership And Borrowing"
position: "2 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U02 of the development plan."
builds_on: ["A Small Command-Line Tool"]
enables: []
prev: "A Small Command-Line Tool"
next: "Modelling With Enums And Errors"
status: "todo"
tier_reached: "none"
tags: []
---

# Ownership And Borrowing

> Rust Foundations › First Programs · chapter 2 of 3
>
> **Section arc:** Learn just enough Rust for each unit, by building the tool the unit needs.
>
> **Module arc:** From an empty folder to a tool that fails politely.
>
> **This chapter serves:** Unit U02 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** Most early compiler errors come from this one idea.

**Depth required:** Moves, borrows, slices and simple lifetimes; no self-referential types.

**Assumes you already have:** A Small Command-Line Tool

**Completion check:** Fix five failing snippets, and say for each what would have gone wrong at run time in another language.

**Estimated effort:** about 6 hours, before U02

**Topics to cover:**

1. **Moves and copies**
2. **Shared and mutable borrows**
3. **String and &str**
4. **When to clone**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [A Small Command-Line Tool](../a-small-command-line-tool/learning.md)

**Next:** [Modelling With Enums And Errors](../modelling-with-enums-and-errors/learning.md)
