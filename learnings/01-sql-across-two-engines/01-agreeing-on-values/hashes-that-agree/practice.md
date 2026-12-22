---
title: "Practice — Hashes That Agree"
section: "SQL Across Two Engines"
module: "Agreeing On Values"
chapter: "Hashes That Agree"
position: "2 of 3"
profile: "technical"
tiers: ["Junior", "Senior"]
serves: "Unit U03 of the development plan."
builds_on: ["Same Text From Both Engines"]
enables: []
prev: "Same Text From Both Engines"
next: "Finding Differences With Buckets"
status: "todo"
tier_reached: "none"
tags: []
---

# Practice — Hashes That Agree

> SQL Across Two Engines › Agreeing On Values · chapter 2 of 3
>
> **Section arc:** Start from the language you know and find out where two databases disagree about it.
>
> **Module arc:** From how each engine writes a value down to finding the rows that differ.
>
> **This chapter serves:** Unit U03 of the development plan.

**This file's job:** Tasks you do, not read. Each one should be small enough to finish in a sitting.

**Chapter purpose:** The same word can hash differently because the two engines store it as different bytes.

**Topics in scope:** UTF-16 and UTF-8, Collations and trailing spaces, HASHBYTES and sha2, Collisions and why they can be ignored here

**Depth target:** Encodings and collations as they affect hashing; no cryptography beyond what SHA-256 promises.

**Completion check:** Make both engines return the same SHA-256 for a word with an accent and an emoji, and explain each conversion.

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

**Previous:** [Same Text From Both Engines](../same-text-from-both-engines/learning.md)

**Next:** [Finding Differences With Buckets](../finding-differences-with-buckets/learning.md)
