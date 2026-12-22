---
title: "Hashes That Agree"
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

# Hashes That Agree

> SQL Across Two Engines › Agreeing On Values · chapter 2 of 3
>
> **Section arc:** Start from the language you know and find out where two databases disagree about it.
>
> **Module arc:** From how each engine writes a value down to finding the rows that differ.
>
> **This chapter serves:** Unit U03 of the development plan.

<!-- Write the chapter here, above the brief, as one flowing article that takes the reader from the first level in the brief to the last. The brief says what to cover and how deep; its levels and topics are not headings to fill. -->

## Brief

<!-- Chapter assignment from the plan. Adapt when scope changes, keeping the machine-readable plan and PLAN.md consistent. Preserve existing learner work. -->

**Purpose:** The same word can hash differently because the two engines store it as different bytes.

**Depth required:** Encodings and collations as they affect hashing; no cryptography beyond what SHA-256 promises.

**Assumes you already have:** Same Text From Both Engines

**Completion check:** Make both engines return the same SHA-256 for a word with an accent and an emoji, and explain each conversion.

**Estimated effort:** about 3 hours, before U03

**Topics to cover:**

1. **UTF-16 and UTF-8**
2. **Collations and trailing spaces**
3. **HASHBYTES and sha2**
4. **Collisions and why they can be ignored here**

**Levels to reach:**

1. **Junior** — You use it correctly when someone tells you to.
2. **Senior** — You choose it under real constraints and know what it costs.

## My notes

<!-- Your own notes, questions, and reminders. Whoever writes the chapter keeps this section as it is. -->

## Sources

<!-- Links you actually read. -->

---

**This chapter:** [examples](examples.md) · [practice](practice.md)

**Previous:** [Same Text From Both Engines](../same-text-from-both-engines/learning.md)

**Next:** [Finding Differences With Buckets](../finding-differences-with-buckets/learning.md)
