# evenrow-learnings

Learn Rust, TypeScript, React and cross-database SQL well enough to hand-write Evenrow release 1 and explain every part of it.

- **Target:** Evenrow release 1, 31 August 2027
- **Level:** Comfortable with SQL; new to Rust, TypeScript and React
- **Horizon:** 25 December 2026 to 31 August 2027, part-time

## How this repo is organised

```
section/            numbered, broad area
  module/           numbered within its section
    chapter/        a coherent unit of study - selected chapter files
  learning.md             Tiered explanation of every topic in the chapter.
  examples.md             Worked examples or specimens to study, with sources or original-example labels.
  practice.md             Tasks you do, not read. Each one should be small enough to finish in a sitting.
```

Every generated file starts as a **stub**. Its brief guides the content and depth. Adapt the prompts to your goal, and fill the material yourself or with an agent; keep model answers separate from your own attempts.

## The ladder — `technical` profile

**Junior** → **Senior**

- **Junior** — You use it correctly when someone tells you to.
- **Senior** — You choose it under real constraints and know what it costs.

Start with the linked roadmap in `PLAN.md`, then follow [study-order.md](study-order.md), which lists chapters by the build unit that needs them. Each `learning.md` brief lists the rungs the chapter should carry you through; the chapter itself is one article, not a section per rung. Keep your own notes under its `My notes` heading. Use each chapter's completion check to decide when to move on; filled headings and activity slots alone do not demonstrate the capability. Where an older plan lacks a check, define one from its goal and depth before studying.

## Tracking

Every file carries the same frontmatter: `status` (`todo` → `learning` → `drafted` → `mastered`) and `tier_reached` (`none` → the top rung you can defend). `builds_on`, `enables`, `prev`, and `next` say how the chapter connects to the rest — follow them rather than reading the tree top to bottom.

## Files

- `PLAN.md` — linked roadmap with chapter assignments and completion checks. Generated from the input plan.json or plan.yaml: to change scope, edit that file and rerun the scaffolder with `--update`, which keeps learner work and progress. `--force` replaces every file and resets progress. Removed chapters and deselected files are never deleted.
- `progress.md` — tracker.

## Out of scope

- Python and .NET
- Kubernetes and microservices
- Machine learning and AI features (release 3)
- Rust macros, unsafe code and executor internals

## Structure

```
learnings/
├── 01-sql-across-two-engines/
│   ├── 01-agreeing-on-values/
│   │   ├── same-text-from-both-engines/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── hashes-that-agree/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── finding-differences-with-buckets/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-agreeing-on-periods/
│   │   ├── period-totals-in-two-dialects/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 02-rust-foundations/
│   ├── 01-first-programs/
│   │   ├── a-small-command-line-tool/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── ownership-and-borrowing/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── modelling-with-enums-and-errors/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-bigger-programs/
│   │   ├── traits-for-swappable-drivers/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── async-without-surprises/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 03-typescript-and-react/
│   ├── 01-the-language/
│   │   ├── javascript-and-typescript-basics/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── types-that-describe-states/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-the-screens/
│   │   ├── react-components-and-state/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── styling-from-tokens/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── loading-data-behind-an-interface/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── forms-and-validation/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── testing-what-users-see/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 04-a-rust-service/
│   ├── 01-requests-and-data/
│   │   ├── http-endpoints-with-axum/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── postgresql-with-sqlx/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── login-checks-and-ownership/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-handling-danger/
│   │   ├── keeping-secrets/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── building-sql-safely/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── background-runs-that-recover/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
├── 05-proving-and-shipping/
│   ├── 01-evidence/
│   │   ├── tests-across-two-databases/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── measuring-time-and-memory/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   ├── 02-release/
│   │   ├── deploying-and-watching/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
│   │   ├── explaining-the-project/
│   │   │   ├── learning.md
│   │   │   ├── examples.md
│   │   │   ├── practice.md
```
